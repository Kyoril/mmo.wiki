This page takes you from an empty MySQL server to a character in the world. It is for developers who run the login, realm and world server and the client on one machine. To run released images instead, see [Docker Deployment](Docker-Deployment).

## Prerequisites

- The three servers and the client, built from the same commit: [Building from Source](Building-from-Source).
- The submodules `data/client` and `data/editor`.
- A MySQL server and the `mysql` command-line client.
- `curl`. Windows includes it as `curl.exe`.

The examples use the realm name `LOCAL`, the world node name `WorldNode01` and placeholder passwords. Replace the passwords with your own.

## Overview

```mermaid
sequenceDiagram
    actor You
    participant L as Login server
    participant R as Realm server
    participant W as World server
    participant C as Client
    You->>L: Start
    You->>L: POST /create-realm
    You->>L: POST /create-account
    You->>R: Start
    R->>L: Authenticate as realm (port 6279)
    You->>R: POST /create-world
    You->>W: Start
    W->>R: Authenticate as world node (port 6280)
    C->>L: Log in (port 3724)
    L-->>C: Realm list
    C->>R: Connect (port 8129)
    R-->>C: Character list
    C->>R: Enter world
```

[Server Architecture](Server-Architecture) explains the roles of the servers. The world server keeps no data in MySQL, so you create two databases.

| Port | Used by | Open to |
|---|---|---|
| 3724 | Client to login server | Players |
| 8129 | Client to realm server | Players |
| 6279 | Realm server to login server | Private network |
| 6280 | World server to realm server | Private network |
| 8090 | HTTP API of the login server | Administrators |
| 8092 | HTTP API of the realm server, as configured below | Administrators |

## 1. Create the databases

Run these statements as a MySQL administrator:

```sql
CREATE DATABASE mmo_login CHARACTER SET utf8mb4;
CREATE DATABASE mmo_realm_01 CHARACTER SET utf8mb4;
CREATE USER 'mmo'@'localhost' IDENTIFIED BY 'choose-a-database-password';
GRANT ALL PRIVILEGES ON mmo_login.* TO 'mmo'@'localhost';
GRANT ALL PRIVILEGES ON mmo_realm_01.* TO 'mmo'@'localhost';
```

Import the schemas from the root of the repository. In PowerShell, run the two lines through `cmd /c "..."`, because PowerShell has no `<` redirection.

```bash
mysql -u mmo -p mmo_login < data/login/login_db_schema_full.sql
mysql -u mmo -p mmo_realm_01 < data/realm/realm_db_schema_full.sql
```

At start, the login and realm servers apply the migrations from their update folder that are still missing. Each database records the applied ones in its `history` table.

## 2. Create the config files

Every server reads a config file relative to its working directory. If the file does not exist, the server writes one with default values and exits. Start each server once from the folder with the programs:

```powershell
cd bin/Release
./login_server.exe
./realm_server.exe
./world_server.exe
```

| Server | Default file | Defaults defined in |
|---|---|---|
| Login | `config/login_server.cfg` | [login_server/configuration.cpp](https://github.com/Kyoril/mmo/blob/develop/src/login_server/configuration.cpp) |
| Realm | `config/realm_server.cfg` | [realm_server/configuration.cpp](https://github.com/Kyoril/mmo/blob/develop/src/realm_server/configuration.cpp) |
| World | `config/world_server.cfg` | [world_server/configuration.cpp](https://github.com/Kyoril/mmo/blob/develop/src/world_server/configuration.cpp) |

Use `-c <file>` to load another file. The excerpts below contain only the values to change. Keep the rest of the generated files. Replace `C:/dev/mmo` with your checkout and use forward slashes.

### Login server

```text
mysqlDatabase = (
	user = "mmo"
	password = "choose-a-database-password"
	database = "mmo_login"
	updatePath = "C:/dev/mmo/data/login/updates"
)

webServer = (
	port = 8090
	user = "admin"
	password = "choose-an-api-password"
)

crashReport = (
	enabled = 0
)
```

### Realm server

```text
mysqlDatabase = (
	user = "mmo"
	password = "choose-a-database-password"
	database = "mmo_realm_01"
	updatePath = "C:/dev/mmo/data/realm/updates"
)

realmConfig = (
	realmName = "LOCAL"
	realmPasswordHash = "<hash from step 3>"
)

webServer = (
	port = 8092
	ssl_port = 8093
	user = "admin"
	password = "choose-an-api-password"
)

folders = (
	data = "C:/dev/mmo/data/editor/data"
)

crashReport = (
	enabled = 0
)
```

> [!WARNING]
> The generated realm config uses HTTP port 8090, the same as the login server. Change it to 8092 when both servers run on one machine.

### World server

```text
worldConfig = (
	realmServerAuthName = "WorldNode01"
	realmServerPassword = "<hash from step 3>"
	hostedMaps = {0, 1}
)

folders = (
	data = "C:/dev/mmo/data/editor/data"
	maps = "C:/dev/mmo/data/editor/nav"
	worldData = "C:/dev/mmo/data/client"
	scripts = "C:/dev/mmo/data/scripts"
)

crashReport = (
	enabled = 0
)
```

| Setting | Meaning |
|---|---|
| `hostedMaps` | Ids of the maps this world node runs |
| `maps` | Folder with the navigation meshes |
| `worldData` | Client data for line-of-sight checks against world geometry. If it is empty, the server logs a warning and skips these checks |
| `crashReport.enabled` | By default, a server sends crash reports to the project's service. `0` turns this off |

## 3. Calculate the password hashes

The realm server and the world server do not store their password. They store the SHA-1 hash of `NAME:PASSWORD`, both in upper case, as 40 hexadecimal characters.

PowerShell:

```powershell
function Get-AuthHash([string]$Name, [string]$Password)
{
    $bytes = [Text.Encoding]::ASCII.GetBytes("${Name}:${Password}".ToUpperInvariant())
    $sha1 = [Security.Cryptography.SHA1]::Create()
    -join ($sha1.ComputeHash($bytes) | ForEach-Object { $_.ToString("X2") })
}

Get-AuthHash "LOCAL" "choose-a-realm-password"
Get-AuthHash "WorldNode01" "choose-a-node-password"
```

Bash:

```bash
printf '%s' "LOCAL:choose-a-realm-password" | tr '[:lower:]' '[:upper:]' | sha1sum
```

Enter the first hash as `realmPasswordHash` in the realm config. Enter the second as `realmServerPassword` in the world config.

## 4. Start the login server and register the realm

1. Start `login_server` and leave it running.
2. Register the realm. `address` and `port` are what the client connects to.

   ```powershell
   curl.exe -i -u "admin:choose-an-api-password" http://localhost:8090/create-realm `
     -d "id=LOCAL" -d "password=choose-a-realm-password" -d "address=127.0.0.1" -d "port=8129"
   ```

3. Create an account. The name has 3 to 16 letters and digits.

   ```powershell
   curl.exe -i -u "admin:choose-an-api-password" http://localhost:8090/create-account `
     -d "id=DEVELOPER" -d "password=choose-an-account-password"
   ```

4. Optional: make the account a game master with the highest level.

   ```powershell
   curl.exe -i -u "admin:choose-an-api-password" http://localhost:8090/gm-level `
     -d "account_name=DEVELOPER" -d "gm_level=3"
   ```

A successful request returns status 200. All endpoints are listed in [Login Server HTTP API](Login-Server-HTTP-API). The Bruno collection in [bruno/mmo-dev](https://github.com/Kyoril/mmo/tree/develop/bruno/mmo-dev) contains ready-made requests.

## 5. Start the realm server and register the world node

1. Start `realm_server`. Its log reports `Successfully authenticated at the login server!`.
2. Register the world node:

   ```powershell
   curl.exe -i -u "admin:choose-an-api-password" http://localhost:8092/create-world `
     -d "id=WorldNode01" -d "password=choose-a-node-password"
   ```

3. Start `world_server`. Its log reports `Successfully authenticated at the realm server!`.

You register a realm and a world node once. Afterwards, start the servers in the order login, realm, world. A realm or world server that cannot reach its upstream server tries again every five seconds.

## 6. Connect the client

The client reads its data from the folder `Data` in its working directory and connects to the login server in the console variable `realmlist`. Set both in `Config/Config.cfg` next to `mmo_client.exe`:

```text
set dataPath C:/dev/mmo/data/client
set realmlist 127.0.0.1
```

1. Start `mmo_client` with `bin/Release` as working directory.
2. Log in with the account from step 4. If the login server offers one realm, the client connects to it directly.
3. Create a character and enter the world.

![Login screen of the client](images/ui-login.jpg)
*The login screen.*

[Development Tips](Development-Tips) shows how to skip the login screen.

## Check the result

| Check | Expected |
|---|---|
| `GET http://localhost:8090/realms` | The realm is listed with `is_online` set to `true` |
| `GET http://localhost:8092/shards` | Lists the running shards of the persistent maps |
| Client | Your character stands in the world and can move |

Stop the servers with Ctrl+C. The realm server saves all online characters before it exits.

## Troubleshooting

| Symptom | Cause and solution |
|---|---|
| A server exits at once on the first start | It has written its default config file. Edit the file and start again |
| A server exits after an update and there is a file ending in `.updated` | The `version` in the config is missing or outdated. Merge your values into the new file |
| `Could not bind on tcp port ...` | Another process uses the port. Check for a second instance and for the HTTP port of the realm server |
| `Invalid realm password hash string provided!` | The hash is not a valid hexadecimal string. Calculate it again |
| `Could not authenticate realm at login server` or `Could not authenticate world at realm server` | Name or password differ from the registration. Calculate the hash again and compare the names |
| The realm or world server keeps reconnecting | The upstream server is not running, the name is not registered, or the hash is wrong |
| The world server reports a rejected protocol version | The servers were built from different commits. Rebuild all of them |
| `Failed to load project from folder` | `folders.data` does not point to `data/editor/data`, or the submodule is missing |
| The client shows "Game data not found" | `dataPath` does not point to `data/client` |

## See also

- [Server Architecture](Server-Architecture)
- [Development Tips](Development-Tips)
- [Login Server HTTP API](Login-Server-HTTP-API)
- [Realm Server HTTP API](Realm-Server-HTTP-API)
- [Docker Deployment](Docker-Deployment)
- [Authentication](Authentication)
