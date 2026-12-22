This page is the reference for the HTTP API of the login server. Administrators and tools use it to manage accounts, realms and account features and to read statistics. The routes are registered in [web_client.cpp](https://github.com/Kyoril/mmo/blob/develop/src/login_server/web_client.cpp) and implemented in [login_http_handlers.cpp](https://github.com/Kyoril/mmo/blob/develop/src/login_server/login_http_handlers.cpp).

## Connection

| Property | Value |
|---|---|
| Address | `http://<host>:8090`, set by `webServer.port` in the [login server config](Running-a-Local-Server#2-create-the-config-files) |
| Protocol | HTTP without TLS |
| Authentication | HTTP Basic on every endpoint, with `webServer.user` and `webServer.password` |

> [!WARNING]
> The API is an administration interface and does not encrypt traffic. Keep the port on a private network, and set your own password.

## Requests and responses

- `GET` endpoints read parameters from the query string. The server does not decode percent-encoded characters there.
- `POST` endpoints read parameters from a body of type `application/x-www-form-urlencoded`. `curl -d` and `curl --data-urlencode` produce it.
- Responses are JSON unless stated otherwise.
- Dates in parameters use the format `YYYY-MM-DD HH:MM:SS`. Dates in responses use `YYYY-MM-DDTHH:MM:SSZ`.

An error has an HTTP status and this body. `message` can be missing for internal errors.

```json
{
  "status": "INVALID_PARAMETER",
  "message": "Account name may only contain letters and digits"
}
```

| HTTP status | `status` | Meaning |
|---|---|---|
| 400 | `MISSING_PARAMETER`, `INVALID_PARAMETER` | A parameter is missing or not valid |
| 401 | No body | Missing or wrong credentials |
| 404 | `..._DOES_NOT_EXIST`, `NO_VALID_ACCOUNTS` | The named object does not exist |
| 404 | HTML text | Unknown endpoint |
| 409 | `..._ALREADY_IN_USE`, `ACCOUNT_ALREADY_BANNED` | Conflict with existing data |
| 500 | `INTERNAL_SERVER_ERROR` | For example a database error. See the server log |

The tables below list only the errors that are specific to an endpoint.

### Example

```bash
curl -i -u "admin:choose-an-api-password" http://localhost:8090/create-account \
  -d "id=DEVELOPER" -d "password=choose-an-account-password"
```

```powershell
curl.exe -s -u "admin:choose-an-api-password" "http://localhost:8090/accounts?search=DEV&limit=20"
```

## Endpoint overview

| Method | Path | Purpose |
|---|---|---|
| GET | [/uptime](#get-uptime) | Uptime of the server |
| POST | [/shutdown](#post-shutdown) | Stops the server |
| POST | [/create-account](#post-create-account) | Creates an account |
| GET | [/accounts](#get-accounts) | Searches accounts |
| POST | [/ban-account](#post-ban-account) | Bans an account |
| POST | [/unban-account](#post-unban-account) | Removes a ban |
| GET | [/gm-level](#get-gm-level) | Reads the game master level |
| POST | [/gm-level](#post-gm-level) | Sets the game master level |
| POST | [/create-realm](#post-create-realm) | Registers a realm |
| GET | [/realms](#get-realms) | Lists realms |
| POST | [/realm-capacity](#post-realm-capacity) | Sets the capacity of a realm |
| GET | [/features](#get-features) | Lists account features |
| POST | [/create-feature](#post-create-feature) | Creates a feature |
| POST | [/delete-feature](#post-delete-feature) | Deletes a feature |
| POST | [/grant-feature](#post-grant-feature) | Grants a feature to accounts |
| POST | [/revoke-feature](#post-revoke-feature) | Revokes a feature |
| GET | [/account-features](#get-account-features) | Lists the features of an account |
| POST | [/realm-feature-requirement](#post-realm-feature-requirement) | Restricts a realm to a feature |
| POST | [/remove-realm-feature-requirement](#post-remove-realm-feature-requirement) | Removes the restriction |
| GET | [/realm-feature-requirements](#get-realm-feature-requirements) | Lists the restrictions of a realm |
| GET | [/stats/summary](#get-statssummary) | Totals |
| GET | [/stats/timeseries](#get-statstimeseries) | Logins, registrations or players over time |
| GET | [/stats/recent-activity](#get-statsrecent-activity) | Latest logins and registrations |

## Server

### GET /uptime

Returns the uptime in seconds.

```json
{ "uptime": 3600 }
```

### POST /shutdown

Stops the login server immediately. Returns 200 without a body.

## Accounts

### POST /create-account

| Parameter | Required | Description |
|---|---|---|
| `id` | Yes | Account name, 3 to 16 letters and digits with at least one letter |
| `password` | Yes | Password of the account |

Returns 200 with the body `null`. Error: 409 `ACCOUNT_NAME_ALREADY_IN_USE`.

### GET /accounts

| Parameter | Default | Description |
|---|---|---|
| `search` | Empty | Search text |
| `search_field` | `name` | `name`, `email` or `id` |
| `sort_by` | `id` | `id`, `username`, `last_login` or `created_at` |
| `sort_order` | `asc` | `asc` or `desc` |
| `banned_only` | Off | `1` returns only banned accounts |
| `page` | `1` | Page number |
| `limit` | `100` | Accounts per page, 1 to 500 |

```json
{
  "accounts": [
    {
      "id": "1",
      "username": "DEVELOPER",
      "email": null,
      "created_at": "2026-01-10T12:00:00Z",
      "last_login": null,
      "last_ip": null,
      "gm_level": 0,
      "ban_state": 0,
      "ban_expiration": null
    }
  ],
  "total": 1,
  "page": 1,
  "limit": 100
}
```

`id` is a string. `ban_state` is 0 for no ban, 1 for a temporary and 2 for a permanent ban.

### POST /ban-account

Bans an account and disconnects the player if they are online.

| Parameter | Required | Description |
|---|---|---|
| `account_name` | Yes | Account name |
| `expiration` | No | End of the ban. Without it, the ban is permanent |
| `reason` | No | At most 256 characters |

Returns `{"status": "SUCCESS"}`. Errors: 404 `ACCOUNT_DOES_NOT_EXIST`, 409 `ACCOUNT_ALREADY_BANNED`.

### POST /unban-account

| Parameter | Required | Description |
|---|---|---|
| `account_name` | Yes | Account name |
| `reason` | No | At most 256 characters |

Returns `{"status": "SUCCESS"}`. An unknown account name is not reported as an error.

### GET /gm-level

| Parameter | Required | Description |
|---|---|---|
| `account_name` | Yes | Account name |

```json
{ "status": "SUCCESS", "account_name": "DEVELOPER", "gm_level": 3 }
```

Error: 404 `ACCOUNT_DOES_NOT_EXIST`.

### POST /gm-level

| Parameter | Required | Description |
|---|---|---|
| `account_name` | Yes | Account name |
| `gm_level` | Yes | 0 to 255. The game uses 0 to 3, see [Development Tips](Development-Tips#use-game-master-commands) |

Returns the same body as `GET /gm-level`. The new level applies from the next login. Error: 404 `ACCOUNT_DOES_NOT_EXIST`.

> [!NOTE]
> Setting the level that the account already has returns 500, because no database row changes.

## Realms

### POST /create-realm

Registers a realm, so that a realm server can authenticate with this name and password.

| Parameter | Required | Description |
|---|---|---|
| `id` | Yes | Name of the realm |
| `password` | Yes | Password. The realm server config contains [its hash](Running-a-Local-Server#3-calculate-the-password-hashes) |
| `address` | Yes | Host name or IP address that clients connect to |
| `port` | Yes | Port that clients connect to |

Returns 200 with the body `null`. Error: 409 `REALM_NAME_ALREADY_IN_USE`.

### GET /realms

```json
{
  "realms": [
    {
      "id": 1,
      "name": "LOCAL",
      "address": "127.0.0.1",
      "port": 8129,
      "last_login": "2026-01-10T12:00:00Z",
      "last_ip": "127.0.0.1",
      "last_build": null,
      "is_online": true,
      "capacity": 1000,
      "player_count": 12,
      "population": 0
    }
  ],
  "total": 1
}
```

`population` compares the player count with the capacity: 0 is low (below 25 %), 1 medium (below 60 %), 2 high (below 90 %) and 3 full.

### POST /realm-capacity

Sets the number of players that counts as full. The change applies immediately.

| Parameter | Required | Description |
|---|---|---|
| `realm` | Yes | Name or id of the realm |
| `capacity` | Yes | 1 to 1000000. New realms start with 1000 |

```json
{ "status": "SUCCESS", "realm_id": 1, "capacity": 500 }
```

Error: 404 `REALM_DOES_NOT_EXIST`.

## Account features

A feature is a named flag that you grant to accounts, for example access to a test realm. A realm can require features to be visible in the realm list or to be joined.

```mermaid
flowchart LR
    Create["POST /create-feature"] --> Grant["POST /grant-feature<br/>for accounts"]
    Create --> Require["POST /realm-feature-requirement<br/>for a realm"]
    Grant --> Check{"Account has<br/>the feature?"}
    Require --> Check
    Check -->|Yes| Access["Realm is visible<br/>or can be joined"]
    Check -->|No| Blocked["Realm is hidden<br/>or login is refused"]
```

`feature` and `realm` parameters accept a name or an id. An unknown one returns 404 `FEATURE_DOES_NOT_EXIST` or `REALM_DOES_NOT_EXIST`.

### GET /features

```json
{
  "features": [
    { "id": 1, "name": "test_realm", "description": null, "created_at": "2026-01-10T12:00:00Z" }
  ],
  "total": 1
}
```

### POST /create-feature

| Parameter | Required | Description |
|---|---|---|
| `name` | Yes | At most 64 characters |
| `description` | No | Free text |

Returns `{"status": "SUCCESS", "id": 1, "name": "test_realm"}`. Error: 409 `FEATURE_NAME_ALREADY_IN_USE`.

### POST /delete-feature

| Parameter | Required | Description |
|---|---|---|
| `feature` | Yes | Name or id |

Returns `{"status": "SUCCESS"}`.

### POST /grant-feature

| Parameter | Required | Description |
|---|---|---|
| `feature` | Yes | Name or id |
| `account_names` | Yes | Account names, separated by commas |
| `expiration` | No | End of the grant. Without it, the grant does not expire |

```json
{ "status": "SUCCESS", "granted": 2, "unknown_accounts": ["NOBODY"] }
```

If none of the accounts exists, the response is 404 `NO_VALID_ACCOUNTS` with the list `unknown_accounts`.

### POST /revoke-feature

| Parameter | Required | Description |
|---|---|---|
| `feature` | Yes | Name or id |
| `account_names` | Yes | Account names, separated by commas |

```json
{ "status": "SUCCESS", "revoked": 1, "unknown_accounts": [] }
```

### GET /account-features

Lists the active features of the account in the parameter `account_name`.

```json
{
  "status": "SUCCESS",
  "account_name": "DEVELOPER",
  "features": [ { "id": 1, "name": "test_realm", "expiration": null } ]
}
```

Error: 404 `ACCOUNT_DOES_NOT_EXIST`.

### POST /realm-feature-requirement

| Parameter | Required | Description |
|---|---|---|
| `realm` | Yes | Name or id |
| `feature` | Yes | Name or id |
| `require_visibility` | One of the two | `1` or `true`: only accounts with the feature see the realm |
| `require_login` | One of the two | `1` or `true`: only accounts with the feature can join the realm |

Returns `{"status": "SUCCESS"}`. The change applies immediately.

### POST /remove-realm-feature-requirement

| Parameter | Required | Description |
|---|---|---|
| `realm` | Yes | Name or id |
| `feature` | Yes | Name or id |

Returns `{"status": "SUCCESS"}`.

### GET /realm-feature-requirements

Lists the requirements of the realm in the parameter `realm`.

```json
{
  "status": "SUCCESS",
  "realm_id": 1,
  "requirements": [
    { "feature_id": 1, "feature_name": "test_realm", "require_visibility": true, "require_login": true }
  ]
}
```

## Statistics

### GET /stats/summary

```json
{
  "status": "SUCCESS",
  "total_accounts": 100,
  "banned_accounts": 1,
  "online_players": 12,
  "realms_total": 1,
  "realms_online": 1
}
```

### GET /stats/timeseries

| Parameter | Default | Description |
|---|---|---|
| `metric` | None, required | `logins`, `registrations` or `players` |
| `range` | `week` | `day`, `week` or `month` |
| `realm` | All realms | Numeric realm id, only for `players` |

```json
{
  "status": "SUCCESS",
  "metric": "players",
  "granularity": "day",
  "buckets": [ { "key": "2026-01-10", "value": 12 } ]
}
```

`granularity` is `hour` for the range `day`, otherwise `day`. For `players`, a bucket contains the highest count. The server samples player counts once per minute.

### GET /stats/recent-activity

| Parameter | Default | Description |
|---|---|---|
| `limit` | `20` | Number of events, 1 to 100 |

```json
{
  "status": "SUCCESS",
  "events": [
    { "type": "login", "detail": "DEVELOPER", "timestamp": "2026-01-10T12:00:00Z" }
  ]
}
```

`type` is `login` or `register`. `detail` is the account name.

## See also

- [Realm Server HTTP API](Realm-Server-HTTP-API)
- [Running a Local Server](Running-a-Local-Server)
- [Authentication](Authentication)
- [Server Architecture](Server-Architecture)
- [Bruno request collection](https://github.com/Kyoril/mmo/tree/develop/bruno/mmo-dev)
