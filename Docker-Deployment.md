This page explains how to run the login, realm and world server with Docker Compose. It is for people who host their own realm. The starting point is the sample file [compose.yml](https://github.com/Kyoril/mmo/blob/develop/compose.yml) in the repository.

## What the sample contains

```mermaid
flowchart LR
    Client["Game client"] -->|3724| Login["login_server"]
    Client -->|8130| Realm["realm_server_01"]
    Realm -->|6279| Login
    World["world_node_01"] -->|6280| Realm
    Data["data-service"] --> Volume[("mmo-shared-data")]
    Volume --> Realm
    Volume --> World
    Login --> MySQL[("MySQL<br/>not included")]
    Realm --> MySQL
```

| Service | Image | Role |
|---|---|---|
| `data-service` | `kyoril/mmo_data` | Copies game data and navigation meshes into a shared volume, then exits |
| `login_server` | `kyoril/mmo_login_server` | Login server |
| `realm_server_01` | `kyoril/mmo_realm_server` | Realm server |
| `world_node_01` | `kyoril/mmo_world_server` | World node |

[Server Architecture](Server-Architecture) explains what the servers do.

## Prerequisites

- A Linux host with Docker and the Compose plugin.
- A MySQL server that the containers can reach. The sample expects it on the Docker host.
- A checkout of the repository, for the database schemas and `compose.yml`.

## Set up a realm

1. Create the databases `mmo_login` and `mmo_realm_01` and import the schemas as described in [Running a Local Server](Running-a-Local-Server#1-create-the-databases). The database user must be allowed to connect from the Docker network, not only from `localhost`. The images contain the migrations, and the servers apply them at start.

2. Choose a name and a password for the realm and for the world node, and [calculate both hashes](Running-a-Local-Server#3-calculate-the-password-hashes).

3. Edit `compose.yml`. Replace these placeholder values:

   | Variable | Value |
   |---|---|
   | `MYSQL_USER_NAME`, `MYSQL_PASSWORD`, `MYSQL_HOST_NAME` | Your database server and user |
   | `LOGIN_WEB_API_USER`, `LOGIN_WEB_API_PASSWORD` | Your credentials for the HTTP API of the login server |
   | `WEB_API_USER`, `WEB_API_PASSWORD` | Your credentials for the HTTP API of the realm server |
   | `LOGIN_REALM_NAME`, `LOGIN_REALM_PASSWORD_HASH` | Name and hash of the realm |
   | `REALM_WORLD_NAME`, `REALM_WORLD_PASSWORD_HASH` | Name and hash of the world node |
   | `CRASH_REPORT_ENABLED` | Add it with the value `0` to every server if you do not want to send crash reports to the project |

4. Start the containers:

   ```bash
   docker compose up -d
   ```

5. Register the realm, the world node and an account. `address` is the public host name or IP address of your server.

   ```bash
   curl -i -u "admin:choose-an-api-password" http://127.0.0.1:8090/create-realm \
     -d "id=MYREALM" -d "password=choose-a-realm-password" \
     -d "address=realm.example.com" -d "port=8130"

   curl -i -u "admin:choose-an-api-password" http://127.0.0.1:8092/create-world \
     -d "id=WorldNode01" -d "password=choose-a-node-password"

   curl -i -u "admin:choose-an-api-password" http://127.0.0.1:8090/create-account \
     -d "id=PLAYERONE" -d "password=choose-an-account-password"
   ```

The realm and the world node retry their connection every five seconds, so they connect shortly after the registration.

> [!WARNING]
> The sample publishes port 8092, the HTTP API of the realm server, on all interfaces. Change the entry to `127.0.0.1:8092:8092` unless a firewall protects the port.

## Check the result

| Check | Expected |
|---|---|
| `docker compose ps -a` | The three servers run. `data-service` has exited with code 0 |
| `docker compose logs world_node_01` | `Successfully authenticated at the realm server!` |
| [GET /realms](Login-Server-HTTP-API#get-realms) | `is_online` is `true` |
| [GET /shards](Realm-Server-HTTP-API#get-shards) | Lists the running shards |

## Ports

| Port | Service | Who needs access |
|---|---|---|
| 3724 | Login server, clients | Players |
| 8130 | Realm server, clients | Players |
| 8140 | World node, clients | Players, only with `NODE_PUBLIC_ADDRESS` |
| 6279 | Login server, realms | Realm servers on other hosts |
| 6280 | Realm server, world nodes | World nodes only. Never publish this port to the internet |
| 8090, 8092 | HTTP APIs | Administrators |

The sample also publishes 6279. Remove the entry if all realms run in the same Compose network.

## Image tags

`MMO_TAG` selects the tag of all images. Without it, Compose uses `latest`.

| Tag | Content |
|---|---|
| `latest` | Newest build of the `develop` branch |
| `<commit SHA>` | Build of one commit. Use it to pin a release |

```bash
MMO_TAG=<commit SHA> docker compose up -d
```

Use the same tag for all services, because servers with different protocol versions reject each other.

## Environment variables

Each image has a start script in [docker/](https://github.com/Kyoril/mmo/tree/develop/docker) that writes the server's config file from these variables and then starts the server.

### Login server

| Variable | Default | Purpose |
|---|---|---|
| `LOGIN_WEB_API_USER`, `LOGIN_WEB_API_PASSWORD` | None | Credentials of the HTTP API |
| `MYSQL_HOST_NAME`, `MYSQL_USER_NAME`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` | None | Database connection, port 3306 |

### Realm server

| Variable | Default | Purpose |
|---|---|---|
| `LOGIN_HOST_NAME` | None | Host name of the login server |
| `LOGIN_REALM_NAME`, `LOGIN_REALM_PASSWORD_HASH` | None | Identity of the realm |
| `WEB_API_USER`, `WEB_API_PASSWORD` | None | Credentials of the HTTP API |
| `MYSQL_HOST_NAME`, `MYSQL_USER_NAME`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` | None | Database connection, port 3306 |
| `DATA_DIR` | None | Folder with the game data |
| `REALM_MAX_PLAYERS` | `4000` | Maximum number of connections |
| `SHARDS_MAX_PER_MAP` | `1` | Maximum number of shards per persistent map |
| `SHARDS_SOFT_LIMIT` | `150` | Soft player limit per shard |
| `SHARDS_HARD_LIMIT` | `200` | Hard player limit per shard |

The two limits apply only when more than one shard per map is allowed. See [docs/world-shards.md](https://github.com/Kyoril/mmo/blob/develop/docs/world-shards.md).

### World server

| Variable | Default | Purpose |
|---|---|---|
| `REALM_HOST_NAME`, `REALM_WORLD_PORT` | None | Address of the realm server. The port is 6280 |
| `REALM_WORLD_NAME`, `REALM_WORLD_PASSWORD_HASH` | None | Identity of the world node |
| `HOSTED_MAP_IDS` | None | Ids of the maps to run, separated by commas. The sample uses `0,1` |
| `WORLD_MAX_PLAYERS` | `400` | Capacity that the node reports to the realm |
| `NODE_PUBLIC_ADDRESS` | Empty | Address for direct client connections. If it is empty, packets go through the realm |
| `NODE_PLAYER_PORT` | `8140` | Port for direct client connections |
| `NODE_PUBLIC_PORT` | `0` | Public port if it differs from `NODE_PLAYER_PORT`. `0` means the same |
| `DATA_DIR`, `NAV_DIR`, `WORLD_DATA_DIR` | None | Folders with game data, navigation meshes and client world data |
| `BUG_REPORT_ENABLED` | `0` | Forwards in-game bug reports to an HTTP service |
| `BUG_REPORT_API_URL`, `BUG_REPORT_API_KEY` | Project service, none | Address and key of that service |

The sample also sets the `MYSQL_*` variables for the world node. The world server does not use a database at present.

### All servers

| Variable | Default | Purpose |
|---|---|---|
| `CRASH_REPORT_ENABLED` | `1` | Uploads crash reports at the next start |
| `CRASH_REPORT_API_URL` | Project service | Address of the crash report service |

> [!NOTE]
> The world server image contains the Lua scripts from `data/scripts`. To use your own [server scripts](Server-Scripting) without building an image, mount a folder to `/app/data/scripts`.

## Add a world node

1. Register the node with [POST /create-world](Realm-Server-HTTP-API#post-create-world).
2. Copy the service `world_node_01` under a new name. Give it its own `hostname`, log volume, `REALM_WORLD_NAME` and `REALM_WORLD_PASSWORD_HASH`.
3. Set `HOSTED_MAP_IDS` and `WORLD_MAX_PLAYERS`.
4. Optional: let clients connect to the node directly. Set `NODE_PUBLIC_ADDRESS` and publish the port. Nodes on the same host need different ports.
5. Start the service and check `GET /shards`. The field `direct` shows how clients reach the node.

A node on another host needs access to port 6280 of the realm server. Use a private network for this connection.

## Stop and restart

The realm server saves all online characters when it stops. For this reason, the sample sets a grace period of five minutes for the realm and the world node.

| Action | Result |
|---|---|
| `docker compose stop` | The servers save and exit |
| [POST /shutdown](Realm-Server-HTTP-API#post-shutdown) with a delay | Players see a countdown, then the realm and its world nodes exit with code 0 |
| A crash | The server exits with an error, and `restart: on-failure` starts it again |

After a scheduled shutdown, the containers stay stopped because of the exit code 0. Start them with `docker compose up -d`.

## Build your own images

Initialise all submodules first, because the data image copies files from `data/`. Then build from the root of the repository:

```bash
docker build -f Dockerfile.login_server -t my/mmo_login_server .
docker build -f Dockerfile.realm_server -t my/mmo_realm_server .
docker build -f Dockerfile.world_server -t my/mmo_world_server .
docker build -f Dockerfile.data -t my/mmo_data .
```

The server images are built with `MMO_WITH_DEV_COMMANDS=ON`. The commands still require an account with a [game master level](Development-Tips#use-game-master-commands).

## See also

- [Running a Local Server](Running-a-Local-Server)
- [Server Architecture](Server-Architecture)
- [Login Server HTTP API](Login-Server-HTTP-API)
- [Realm Server HTTP API](Realm-Server-HTTP-API)
- [Release Pipeline](Release-Pipeline)
