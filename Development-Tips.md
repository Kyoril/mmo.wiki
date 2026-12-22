This page collects shortcuts for daily work with the client and the servers. It assumes a working setup as described in [Running a Local Server](Running-a-Local-Server).

## Log in automatically

The client runs the console script `Config/RunOnce.cfg` on every start, as soon as the login screen is ready. Create the file in the `Config` folder of the client's working directory:

```text
# Local development login
set realmlist 127.0.0.1
login DEVELOPER choose-an-account-password
enterworld
```

- Each line is a console command. Lines that start with `#` are ignored.
- `login` starts the login. The client then connects to the realm you used last, or to the only realm in the list.
- `enterworld` enters the world with the selected character as soon as the character list is available. Leave the line out if you want to choose a character.

> [!WARNING]
> The file contains the password in plain text. Use it only with a development account.

To keep several scripts, pass them on the command line. `-exec` can be repeated, and the scripts run after `RunOnce.cfg`:

```powershell
./mmo_client.exe -exec Config/local.cfg -exec Config/test-character.cfg
```

```mermaid
flowchart LR
    Config["Config/Config.cfg"] --> Screen["Login screen"]
    Screen --> RunOnce["Config/RunOnce.cfg"]
    RunOnce --> Exec["-exec scripts"]
    Exec --> World["World"]
```

## Keep settings

Console variables are loaded from `Config/Config.cfg`. Change one in the console and write the file with `saveconfig`:

```text
set realmlist 127.0.0.1
saveconfig
```

| Command | Effect |
|---|---|
| `cvarlist` | Lists all console variables |
| `set <name> <value>` | Changes a variable |
| `reset <name>` | Restores the default value |
| `list` | Lists all console commands |
| `run <file>` | Runs a console script |

See [Console Variables](Console-Variables) and [Console Commands](Console-Commands).

## Use the repository data directly

Point `dataPath` at the submodule instead of copying the data:

```text
set dataPath C:/dev/mmo/data/client
```

The client then uses files that you change in `data/client`, such as UI scripts, after a restart.

## Use game master commands

The commands need two things:

1. The client and the servers are built with `MMO_WITH_DEV_COMMANDS=ON`.
2. The account has a game master level. Set it with [POST /gm-level](Login-Server-HTTP-API#post-gm-level) and log in again.

| Level | Name | Adds |
|---|---|---|
| 0 | Player | No commands |
| 1 | Game master | Movement, teleport, inspection |
| 2 | Senior game master | Commands that change characters, such as items, levels and spells |
| 3 | Operator | Realm administration, such as a scheduled shutdown |

Useful commands while developing:

| Command | Level | Purpose |
|---|---|---|
| `worldport` | 1 | Teleports to a position on a map |
| `speed` | 1 | Changes the movement speed |
| `settime` | 1 | Changes the time of day |
| `additem` | 2 | Adds an item to the inventory |
| `level` | 2 | Raises the level |
| `learnspell` | 2 | Teaches a spell |
| `createmonster` | 2 | Spawns a creature |

[Console Commands](Console-Commands) has the full list with parameters.

## Iterate on the user interface

`ui_test` renders the login and in-game UI without a server and reloads it when a file changes. It is available on Windows.

```powershell
cmake --build build --config Release -t ui_test
powershell -File tools/ui_test/ui_test.ps1 start -Scenario friends
```

It writes a screenshot to `artifacts/ui_test/latest.png` and errors to `status.json` after every load. See [tools/ui_test/README.md](https://github.com/Kyoril/mmo/blob/develop/tools/ui_test/README.md) and [Frame UI](Frame-UI).

## Test gameplay without the graphical client

`e2e_client` is a headless client that runs Lua scenarios against a separate server stack. The stack has its own ports and databases, so it can run next to your development servers.

```powershell
$env:MMO_E2E_MYSQL_PASSWORD = "<mysql password>"
cmake --build build -t e2e_client login_server realm_server world_server --config Debug
powershell -File tools/e2e/e2e_run.ps1
```

The `mysql` client must be on `PATH`, and the build needs `MMO_WITH_DEV_COMMANDS=ON`. To keep the stack running for several attempts, use `-KeepStack`, then `-NoStack` for the next runs. [Testing](Testing) and [e2e/README.md](https://github.com/Kyoril/mmo/blob/develop/e2e/README.md) describe the scenarios.

## Measure performance

The console commands `perfdump` and `benchmark` record performance data in the client. A script starts the client, logs in, runs the benchmark and prints a summary:

```powershell
powershell -File tools/perf/run_benchmark.ps1 -Label baseline
powershell -File tools/perf/run_benchmark.ps1 -Label ssao -Compare "on=gxSsao:1","off=gxSsao:0"
```

The script needs a `RunOnce.cfg` that logs in and a realm you have used before. Prefer `-Compare` for small differences, because it measures both variants in one session.

## Useful checks

| Command | Purpose |
|---|---|
| `python tools/protocol_version_check.py` | Checks that a protocol change comes with a version bump |
| `python tools/shutdown_check.py` | Checks that the servers stop cleanly |
| `powershell -File tools/gate/verify.ps1 -Tier fast` | Runs the checks that a branch must pass before it is merged |

## Find the logs

| Program | Folder, relative to the working directory |
|---|---|
| Client | `Logs/Client.log` |
| Servers | `logs/`, one file per start |

## See also

- [Running a Local Server](Running-a-Local-Server)
- [Console Commands](Console-Commands)
- [Console Variables](Console-Variables)
- [Testing](Testing)
- [Command-Line Tools](Command-Line-Tools)
