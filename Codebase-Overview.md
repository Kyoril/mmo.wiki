This page is a map of the repository for developers who open it for the first time. It explains the folders, the programs, the shared libraries and the abstractions you meet in almost every file. It ends with a table that tells you where to start reading for typical tasks.

## Repository layout

| Path | Content |
| --- | --- |
| [`src/`](https://github.com/Kyoril/mmo/tree/develop/src) | All C++ code: one folder per program, plus `shared/` (libraries) and `tests/` |
| [`cmake/`](https://github.com/Kyoril/mmo/tree/develop/cmake) | Build options, helper macros and the lookup of external dependencies |
| [`deps/`](https://github.com/Kyoril/mmo/tree/develop/deps) | Third-party code, partly as git submodules |
| [`data/client`](https://github.com/Kyoril/mmo-data) | Submodule with the client content: models, textures, worlds, UI, localization |
| [`data/editor`](https://github.com/Kyoril/mmo-editor-data) | Submodule with the game data the servers and the editor load, and the navigation data |
| `data/login`, `data/realm` | Database schemas and migrations |
| `data/scripts` | Example Lua scripts for the world server |
| [`e2e/`](https://github.com/Kyoril/mmo/tree/develop/e2e) | End-to-end test scenarios written in Lua |
| [`tools/`](https://github.com/Kyoril/mmo/tree/develop/tools) | Scripts for testing, quality checks, releases and content work |
| [`deploy/`](https://github.com/Kyoril/mmo/tree/develop/deploy), `compose.yml`, `Dockerfile.*` | Container images and deployment |
| [`docs/`](https://github.com/Kyoril/mmo/tree/develop/docs) | Technical notes on single systems. Some describe older states, so compare them with the code |

The build writes programs to `bin/` and libraries to `lib/`.

## Programs

Each program is one folder below `src/`. [Building from Source](Building-from-Source) explains the build options.

| Folder | Program | Built when |
| --- | --- | --- |
| `login_server`, `realm_server`, `world_server` | The three server tiers, see [Server Architecture](Server-Architecture) | Always |
| `mmo_client` | The game client | `MMO_BUILD_CLIENT` |
| `mmo_edit` | The [game editor](Game-Editor) | `MMO_BUILD_EDITOR` |
| `launcher` | Launcher that updates and starts the client | `MMO_BUILD_LAUNCHER` |
| `e2e_client` | Client without a window that runs Lua test scenarios | `MMO_BUILD_BOTS` |
| `hpak_tool`, `nav_builder`, `nav_query`, `terrain_tool`, `update_compiler` | Content tools, see [Command-Line Tools](Command-Line-Tools) | `MMO_BUILD_TOOLS` |
| `mmo_cook` | Compiles material shaders for a release | `MMO_BUILD_TOOLS` or `MMO_BUILD_CLIENT` |
| `ui_test`, `graphics_test` | Test programs for the UI and the renderer | `MMO_BUILD_CLIENT` on Windows |
| `mmo_error` | Dialog that the client opens after a crash | `MMO_BUILD_TOOLS` on Windows |
| `hlsl2msl` | Shader converter used by the macOS build | Client or editor on macOS |
| `tests/<library>_tests` | Unit test suites, see [Testing](Testing) | `MMO_BUILD_TESTS` |

## Shared libraries

Most of the engine lives in [`src/shared`](https://github.com/Kyoril/mmo/tree/develop/src/shared) as static libraries. The programs are comparatively thin and combine the libraries they need.

```mermaid
flowchart TD
    Servers["login, realm and world server"]
    Client["mmo_client"]
    Editor["mmo_edit"]
    Net["Networking<br/>network, auth_protocol, game_protocol"]
    GS["game_server"]
    GC["game_client"]
    Data["Data<br/>proto_data, client_data, assets"]
    Render["Rendering and UI<br/>graphics, scene_graph, terrain, frame_ui"]
    Nav["Navigation<br/>nav_mesh, nav_build"]
    Game["game, game_common"]
    Found["Foundation<br/>base, log, math, binary_io"]
    Servers --> Net
    Servers --> GS
    Client --> Net
    Client --> GC
    Client --> Render
    Editor --> Render
    Editor --> Data
    GS --> Game
    GS --> Data
    GS --> Nav
    GC --> Game
    GC --> Render
    Net --> Found
    Game --> Found
```

The diagram shows the main dependencies, not every link. The exact list is in the `CMakeLists.txt` of each library.

| Area | Libraries |
| --- | --- |
| Foundation | `base` (types, signals, timers, hashes), `log`, `math`, `binary_io`, `base64`, `simple_file_format`, `xml_handler` |
| Networking | `network`, `auth_protocol`, `game_protocol`, `http`, `http_client`, `https_client`, `web_services` |
| Database | `sql_wrapper`, `mysql_wrapper` |
| Files and content | `virtual_dir`, `assets`, `hpak`, `tex`, `content_cook`, `update_compilation`, `updater` |
| Static data | `proto_data` (server and editor data), `client_data` (data the client reads) |
| Game logic | `game` (shared by client and server), `game_common`, `game_server`, `game_client` |
| Rendering | `graphics`, `graphics_d3d11`, `graphics_metal`, `graphics_null`, `scene_graph`, `deferred_shading`, `material_graph`, `msl_cross` |
| World | `terrain`, `terrain_io`, `paging`, `nav_mesh`, `nav_build`, `pcg` |
| UI | `frame_ui` |
| Audio | `audio` (interface), `fmod_audio`, `null_audio` |
| Tests and diagnostics | `bot_core` (client logic without a window), `crash_upload` |

Three rules follow from this structure:

- Code that client and server both need belongs in `game`. It must not depend on `game_server` or `game_client`.
- The servers must build on Linux without a graphics device. Server code never includes rendering libraries.
- Rendering code talks to `graphics`. Only the backends `graphics_d3d11` and `graphics_metal` know the platform API.

## Key abstractions

### Signals

[`signal<>`](https://github.com/Kyoril/mmo/blob/develop/src/shared/base/signal.h) implements the observer pattern. `connect` returns a connection. Store it in a `scoped_connection`, which disconnects when it is destroyed. This prevents callbacks into objects that no longer exist. Signals are not thread-safe, see [Threading Model](Threading-Model).

### Game objects and field maps

Server-side classes end in `S`, client-side classes in `C`. Their files end in `_s` and `_c`.

| Object | Server (`game_server/objects`) | Client (`game_client`) |
| --- | --- | --- |
| Base | `GameObjectS` | `GameObjectC` |
| Creature or player base | `GameUnitS` | `GameUnitC` |
| Player | `GamePlayerS` | `GamePlayerC` |
| Item | `GameItemS` | `GameItemC` |
| World object | `GameWorldObjectS` | `GameWorldObjectC` |

Every object stores its replicated properties in a [`FieldMap`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/field_map.h), an array of 32-bit fields addressed by index. The indices are defined in [`object_type_id.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/object_type_id.h). Writing a field marks it as changed, and the world server sends only changed fields to the clients. [Network Protocol](Network-Protocol#object-updates) describes the transfer.

### Connections

[`AbstractConnection<Protocol>`](https://github.com/Kyoril/mmo/blob/develop/src/shared/network/connection.h) is a template on top of ASIO. It frames packets, buffers output and hands incoming packets to an `IConnectionListener`. The listener returns a `PacketParseResult`:

| Result | Meaning |
| --- | --- |
| `Pass` | The packet was handled, continue |
| `Block` | Stop parsing for now |
| `Disconnect` | The packet is invalid, close the connection |

### Realm modules

A [`RealmModule`](https://github.com/Kyoril/mmo/blob/develop/src/realm_server/modules/realm_module.h) is a self-contained feature of the realm server, for example guilds or the friend list. A module registers its own packet handlers and overrides hooks such as `OnEnteredWorld`, `OnLeftWorld` or `OnCharacterDeleting`. New realm features belong in a module and not in the `Player` class. To add one:

1. Create the module in a folder below `src/realm_server/modules`.
2. Register it in `src/realm_server/program.cpp`.
3. If operators must be able to switch it off at runtime, add a value and a table row in [`subsystem.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/subsystem.h) and return it from `GetSubsystem`.

### Static data

Spells, items, units, quests and maps are Protocol Buffers messages. The schemas are in [`src/shared/proto_data`](https://github.com/Kyoril/mmo/tree/develop/src/shared/proto_data) for servers and editor, and in [`src/shared/client_data`](https://github.com/Kyoril/mmo/tree/develop/src/shared/client_data) for the client. See [Game Data](Game-Data).

### Asset access

`AssetRegistry` in [`src/shared/assets`](https://github.com/Kyoril/mmo/tree/develop/src/shared/assets) opens files by their asset path, for example `Models/Cube/Cube.hmsh`. The caller does not see whether a file comes from a folder or from an `.hpak` archive.

## Where to start reading

| Task | Start here |
| --- | --- |
| Follow a login | `src/mmo_client/net/login_connector.cpp`, `src/login_server/player.cpp`, [Authentication](Authentication) |
| Add a packet | `src/shared/game_protocol/game_protocol.h`, [Network Protocol](Network-Protocol#add-an-opcode) |
| Change how spells work | `src/shared/game_server/spells` |
| Change creature behaviour | `src/shared/game_server/ai` |
| Change items and inventory rules | `src/shared/game_server/inventory.h` and the inventory command files next to it |
| Handle a player request on the world server | `src/world_server/player.cpp` and the `player_*_handlers.cpp` files |
| Add a realm feature such as a social system | `src/realm_server/modules` |
| Add a client system | `src/mmo_client/systems` |
| Change what happens in the world on the client | `src/mmo_client/game_states/world_state.cpp` |
| Change the user interface | `data/client/Interface`, [Frame UI](Frame-UI) |
| Change rendering | `src/shared/scene_graph`, `src/shared/deferred_shading`, [Rendering Pipeline](Rendering-Pipeline) |
| Extend the editor | `src/mmo_edit/editors`, `src/mmo_edit/editor_windows` |

> [!TIP]
> The unit tests in `src/tests` are a good second source. They show how a class is meant to be used in small, isolated examples.

## See also

- [Server Architecture](Server-Architecture)
- [Client Architecture](Client-Architecture)
- [Network Protocol](Network-Protocol)
- [Building from Source](Building-from-Source)
- [Contributing](Contributing)
