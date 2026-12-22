This page is the reference for the HTTP API of the realm server. Administrators and tools use it to register world nodes, schedule a shutdown, set the message of the day and control the running realm. The endpoints are implemented in [web_client.cpp](https://github.com/Kyoril/mmo/blob/develop/src/realm_server/web_client.cpp).

## Connection

| Property | Value |
|---|---|
| Address | `http://<host>:<port>`, set by `webServer.port` in the [realm server config](Running-a-Local-Server#2-create-the-config-files) |
| Port | 8092 in the Docker images and in the examples. The generated default config contains 8090 |
| Protocol | HTTP without TLS |
| Authentication | HTTP Basic on every endpoint, with `webServer.user` and `webServer.password` |

> [!WARNING]
> The API is an administration interface and does not encrypt traffic. Keep the port on a private network, and set your own password.

## Requests and responses

`GET` endpoints take no parameters. `POST` endpoints read parameters from a body of type `application/x-www-form-urlencoded`. Responses are JSON.

An error has an HTTP status and this body:

```json
{
  "status": "MISSING_PARAMETER",
  "message": "Missing parameter 'id'"
}
```

| HTTP status | `status` | Meaning |
|---|---|---|
| 400 | `MISSING_PARAMETER`, `INVALID_PARAMETER`, `UNKNOWN_SUBSYSTEM` | A parameter is missing or not valid |
| 401 | No body | Missing or wrong credentials |
| 404 | `UNKNOWN_SHARD` | The shard does not exist |
| 404 | HTML text | Unknown endpoint |
| 409 | `WORLD_NAME_ALREADY_IN_USE`, `NOT_PENDING`, `SHUTTING_DOWN` | Not possible in the current state |
| 500 | `INTERNAL_SERVER_ERROR` | For example a database error. See the server log |
| 503 | `UNAVAILABLE` | The shutdown service is not available |

### Example

```bash
curl -i -u "admin:choose-an-api-password" http://localhost:8092/motd \
  --data-urlencode "message=Welcome to the realm!"
```

On Windows PowerShell, use `curl.exe` and write the command on one line.

## Endpoint overview

| Method | Path | Purpose |
|---|---|---|
| GET | [/uptime](#get-uptime) | Uptime of the server |
| POST | [/create-world](#post-create-world) | Registers a world node |
| GET | [/shutdown](#get-shutdown) | State of a scheduled shutdown |
| POST | [/shutdown](#post-shutdown) | Schedules a shutdown |
| POST | [/shutdown/cancel](#post-shutdowncancel) | Cancels it |
| GET | [/motd](#get-motd) | Reads the message of the day |
| POST | [/motd](#post-motd) | Sets the message of the day |
| GET | [/time-of-day](#get-time-of-day) | Reads the game time |
| POST | [/time-of-day](#post-time-of-day) | Changes the game time |
| POST | [/subsystem](#post-subsystem) | Turns a gameplay subsystem on or off |
| GET | [/shards](#get-shards) | Lists shards and login queues |
| POST | [/shards/drain](#post-shardsdrain) | Drains a shard |

## Server and world nodes

### GET /uptime

Returns the uptime in seconds.

```json
{ "uptime": 3600 }
```

### POST /create-world

Registers a world node, so that a world server can authenticate with this name and password.

| Parameter | Required | Description |
|---|---|---|
| `id` | Yes | Name of the world node |
| `password` | Yes | Password. The world server config contains [its hash](Running-a-Local-Server#3-calculate-the-password-hashes) |

Returns 200 with the body `null`. Error: 409 `WORLD_NAME_ALREADY_IN_USE`.

## Shutdown

A shutdown announces the remaining time to the players. When the time is over, the realm logs all players out, saves their characters, stops its world nodes and exits with code 0.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Pending: POST /shutdown
    Pending --> Pending: POST /shutdown replaces the delay
    Pending --> Running: POST /shutdown/cancel
    Pending --> ShuttingDown: Delay is over
    ShuttingDown --> [*]: Characters saved
```

### GET /shutdown

```json
{ "pending": true, "shuttingDown": false, "remaining": 840 }
```

`remaining` is the time in seconds.

### POST /shutdown

| Parameter | Required | Description |
|---|---|---|
| `delay` | No | Seconds until the shutdown, 0 to 604800. Default: 0 |

```json
{ "status": "SUCCESS", "delay": 900 }
```

Errors: 400 `INVALID_PARAMETER`, 409 `SHUTTING_DOWN`, 503 `UNAVAILABLE`.

> [!NOTE]
> With the restart policy of the sample `compose.yml`, the containers stay stopped after a scheduled shutdown. See [Docker Deployment](Docker-Deployment#stop-and-restart).

### POST /shutdown/cancel

Returns `{"status": "SUCCESS"}`. Errors: 409 `NOT_PENDING` if no shutdown is scheduled, 409 `SHUTTING_DOWN` if it has already begun.

## Message of the day

### GET /motd

```json
{ "message": "Welcome to the realm!" }
```

### POST /motd

Saves the message and sends it to all players in the world.

| Parameter | Required | Description |
|---|---|---|
| `message` | Yes | The new text. It can be empty |

```json
{ "status": "SUCCESS", "message": "MOTD updated successfully" }
```

## Time of day

The game time follows the system time of the server unless you change it.

### GET /time-of-day

```json
{
  "time": "21:30:00",
  "timeOfDayMs": 77400000,
  "systemTime": "14:30:00",
  "offsetMs": 25200000,
  "overridden": true
}
```

### POST /time-of-day

| Parameter | Required | Description |
|---|---|---|
| `time` | Unless `reset` is set | 24-hour time as `HH:MM` or `HH:MM:SS` |
| `reset` | No | `1` or `true` returns to the system time |
| `transition` | No | Length of the transition in seconds, 0 to 60. Default: 8 |

Returns the same fields as `GET /time-of-day` and `"status": "SUCCESS"`.

## Subsystems

### POST /subsystem

Turns a gameplay subsystem on or off while the realm runs.

| Parameter | Required | Description |
|---|---|---|
| `name` | Yes | `BUG_REPORT`, `FRIENDS`, `GUILD` or `PETS` |
| `enabled` | Yes | `1` or `true` turns it on, any other value turns it off |

```json
{ "status": "SUCCESS", "subsystem": "GUILD", "enabled": false }
```

Error: 400 `UNKNOWN_SUBSYSTEM`. The list of subsystems is in [subsystem.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/subsystem.h).

## Shards

A shard is one running instance of a persistent map. [docs/world-shards.md](https://github.com/Kyoril/mmo/blob/develop/docs/world-shards.md) and [Server Architecture](Server-Architecture) explain the concept.

### GET /shards

```json
{
  "shards": [
    {
      "id": "3f2b8c1e-5d4a-4c6b-9e7f-0a1b2c3d4e5f",
      "map": 0,
      "node": 1,
      "state": "open",
      "players": 12,
      "direct": false,
      "languages": { "enUS": 9, "deDE": 3 }
    }
  ],
  "queues": [ { "map": 0, "length": 2 } ]
}
```

| Field | Meaning |
|---|---|
| `node` | Id of the world node's current connection |
| `state` | `creating`, `open` or `draining` |
| `direct` | `true` if clients connect to the world node directly, `false` if their packets go through the realm |
| `languages` | Players per client language |
| `queues` | Login queue length per map |

### POST /shards/drain

A draining shard accepts no new players and closes when it is empty.

| Parameter | Required | Description |
|---|---|---|
| `id` | Yes | Id of the shard from `GET /shards` |

Returns `{"status": "SUCCESS"}`. Error: 404 `UNKNOWN_SHARD`.

## See also

- [Login Server HTTP API](Login-Server-HTTP-API)
- [Running a Local Server](Running-a-Local-Server)
- [Server Architecture](Server-Architecture)
- [Docker Deployment](Docker-Deployment)
- [Bruno request collection](https://github.com/Kyoril/mmo/tree/develop/bruno/mmo-dev)
