This page explains how the game client is put together: what happens at startup, how the event loop drives a frame, which game states exist, and which systems the in-game state owns. It is for C++ developers who want to find their way around [`src/mmo_client`](https://github.com/Kyoril/mmo/tree/develop/src/mmo_client).

## Overview

The client is a native application without a third-party engine. The main thread runs everything that touches the game: input, network handlers, Lua, UI, scene updates and rendering. Worker threads only help inside clearly bounded steps, see [Threading Model](Threading-Model).

```mermaid
flowchart TD
    App["ClientApplication"] --> Ctx["ClientContext<br/>(composition root)"]
    App --> Loop["EventLoop"]
    Ctx --> Runtime["ClientRuntime<br/>login and realm connector"]
    Ctx --> Ui["ClientUiRuntime<br/>frame types, cursors, input"]
    Ctx --> Script["GameScript<br/>Lua state"]
    Ctx --> Systems["Client systems<br/>quests, party, inventory, ..."]
    Ctx --> Audio["IAudio"]
    Loop --> Screen["Screen layers"]
    Loop --> States["GameStateMgr"]
    States --> Login["LoginState"]
    States --> World["WorldState"]
    World --> Scene["Scene and streaming"]
    World --> Obj["ObjectMgr"]
```

## Where things live

| Folder | Content |
|---|---|
| [`src/mmo_client`](https://github.com/Kyoril/mmo/tree/develop/src/mmo_client) | Entry point, application setup, player controller, Lua bindings (`game_script.cpp`) |
| `src/mmo_client/console` | Console, console commands, console variables |
| `src/mmo_client/game_states` | `LoginState` and `WorldState` |
| `src/mmo_client/net` | Login and realm connectors |
| `src/mmo_client/systems` | One class per gameplay feature: inventory, quests, party, guild, trade, talents, pets, cutscenes and more |
| `src/mmo_client/ui` | Frame types that need the game: world, minimap, world map, unit models, nameplates, chat bubbles, key bindings |
| `src/mmo_client/win`, `src/mmo_client/macos` | Platform event loops and entry points |
| [`src/shared/game_client`](https://github.com/Kyoril/mmo/tree/develop/src/shared/game_client) | Client side game objects and `ObjectMgr` |

Engine libraries such as `graphics`, `scene_graph`, `terrain`, `frame_ui` and `audio` live in `src/shared`, see [Codebase Overview](Codebase-Overview).

## Startup

`CommonMain` calls `ClientApplication::Start()`, then `EventLoop::Run()`, then `ClientApplication::Stop()`. `Start()` runs these steps and aborts on the first failure:

| Step | What it does |
|---|---|
| `InitializeCore` | Creates `Logs/` and `Config/`, opens `Logs/Client.log`, starts the task system, initializes the event loop and the console |
| `InitializeRuntimeServices` | Creates the network runtime with the login and realm connectors and the audio backend |
| `LoadProjectAndCache` | Loads the client data project from `ClientDB` and the local client cache |
| `InitializeGameplaySystems` | Creates the gameplay systems and loads the localization |
| `InitializeStatesAndScripts` | Registers the game states and creates the Lua state with its functions |
| `InitializeUiAndEnterState` | Initializes the frame manager, registers client frame types, enters `LoginState`, then runs `Config/RunOnce.cfg` |

`Console::Initialize` does more than its name suggests. It runs `Config/Config.cfg`, validates the data directory, sets up the asset registry, creates the graphics device and the window, and registers the console and loading screen layers.

`ClientContext` holds everything created here. `GetClientContext()` returns it.

You can pass `-exec <script>` on the command line, several times if needed. These console scripts run after `Config/RunOnce.cfg`.

## The event loop

`EventLoop` exposes [signals](https://github.com/Kyoril/mmo/blob/develop/src/shared/base/signal.h): `Idle`, `Paint`, `KeyDown`, `KeyChar`, `KeyUp`, `MouseDown`, `MouseUp`, `MouseMove` and `MouseWheel`. Systems connect to them and keep a `scoped_connection`.

The UI connects to mouse input first. When a frame consumes a click, it aborts the signal emission and the world never sees it.

```mermaid
sequenceDiagram
    participant OS as Operating system
    participant EvLoop as EventLoop
    participant Idle as Idle listeners
    participant Paint as Screen layers
    participant GPU as Graphics device
    OS->>EvLoop: Window and input messages
    EvLoop->>EvLoop: Compute delta time, flush buffered log
    EvLoop->>Idle: Idle(delta, now)
    Note over Idle: Network, timers, game state, UI update
    EvLoop->>GPU: Reset, activate and clear window
    EvLoop->>Paint: Paint()
    Note over Paint: World and UI, console, overlays, loading screen
    EvLoop->>GPU: Present
    EvLoop->>EvLoop: FramePacing::EndFrame
```

`FramePacing` applies the frame rate limits and the dynamic render scale. See the `gxMaxFps` and `gxTargetFps` entries in [Console Variables](Console-Variables#display-and-frame-rate).

### Screen layers

`Screen::AddLayer(paintFunction, priority, flags)` registers a paint function. Layers draw in ascending priority.

| Priority | Layer |
|---|---|
| 1 | Active game state (login screens, or world and game UI) |
| 100 | Console and performance overlay |
| 900 | Debug text overlay, combat vignette |
| 1000 | Loading screen, disabled unless something loads |

## Game states

`GameStateMgr` holds the registered states by name. `SetGameState` stores the request, and the switch happens during the next idle step: the old state's `OnLeave` runs, then the new state's `OnEnter`.

```mermaid
stateDiagram-v2
    [*] --> LoginState
    LoginState --> WorldState : Enter world
    WorldState --> LoginState : Logout
    WorldState --> LoginState : Realm disconnected
    WorldState --> LoginState : Entering the world failed
    WorldState --> LoginState : Placed in the login queue
    WorldState --> [*] : Quit
    LoginState --> [*] : Quit
```

**`LoginState`** covers login, the realm list, character selection and character creation. These screens are one UI tree, loaded from `Interface/GlueUI/GlueUI.toc`.

**`WorldState`** covers everything in the game world. A `LoginReturnReason` tells the login screens why the player came back, so they can show the right message.

![Login screen of the client](images/ui-login.jpg)
*The login screen is part of `LoginState` and its GlueUI frame tree.*

## WorldState and its services

[`WorldState`](https://github.com/Kyoril/mmo/blob/develop/src/mmo_client/game_states/world_state.cpp) builds the world when it is entered and tears it down when it is left. It owns or drives:

| Service | Purpose |
|---|---|
| `OctreeScene`, `SkyComponent`, `WaterVolumeSystem` | Scene graph, sky and time of day, water queries and underwater state |
| `PlayerController` | Movement input, camera, targeting and interaction |
| Page streaming | Splits the world into pages, loads them on a background thread and finishes them on the main thread |
| `FarTerrain`, foliage | Distant terrain and vegetation around the camera |
| `ProjectileManager`, `SpellVisualizationService` | Spell visuals |
| `CutscenePlayer` | Camera flights with sound and subtitles |
| Nameplates, chat bubbles, world text | UI elements anchored to world positions |
| `Bindings` | [Key bindings](Input-Bindings) |

### Entering the world

1. The loading screen appears, and the scene and services are created.
2. The game UI loads from `Interface/GameUI/GameUI.toc`, followed by the key bindings.
3. The client asks the realm server to enter the world with the selected character.
4. The map loads from `Worlds/<directory>/<directory>.hwld`.
5. The client loads the pages directly around the player while the loading screen reports progress.
6. The loading screen closes and `PLAYER_ENTER_WORLD` is raised for the UI.

When a character changes maps, `WorldState` stays active. It drops the old map and its objects, loads the new one and acknowledges the transfer.

### One idle step in the world

`WorldState` updates its services in a fixed order every frame:

1. Finish streamed content within a time budget (`StreamingBudgetMs`).
2. Advance cutscenes, sky, environment and wind.
3. Update sounds, music and ambience.
4. Update water, the player controller and all game objects.
5. Update cooldowns, minimap and world map.
6. Update projectiles and spell visuals.
7. Update foliage, page streaming and distant terrain.
8. Update zone information, world text, chat bubbles and nameplates.
9. Simulate particles and ribbons.

Painting is a single call to `FrameManager::Draw()`. The 3D world is itself a frame: the `World` frame type uses the `WorldRenderer`, which runs the [rendering pipeline](Rendering-Pipeline) and draws the result as part of the UI tree.

![In-game view with action bars, minimap and unit frames](images/ui-hud.jpg)
*The HUD as [`ui_test`](Testing) renders it. In the client, the world frame behind it shows the 3D scene.*

## Objects

[`ObjectMgr`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_client/object_mgr.h) stores every object the server has told the client about, keyed by GUID. Object update packets create and change objects, destroy packets remove them.

Client classes end in `C`: `GameObjectC`, `GameUnitC`, `GamePlayerC`, `GameItemC`, `GameBagC`, `GameWorldObjectC`. The server counterparts end in `S`.

```cpp
if (const std::shared_ptr<GameUnitC> unit = ObjectMgr::Get<GameUnitC>(guid))
{
	// The object may be gone in the next frame: keep the GUID, not the pointer.
}
```

## Assets and archives

[`AssetRegistry`](https://github.com/Kyoril/mmo/tree/develop/src/shared/assets) resolves file names relative to the data directory (`dataPath`). Names are case-insensitive. Sources, from highest to lowest precedence:

1. Loose files in the data directory.
2. The locale archive `Locales/Locale_<locale>.hpak`, then the folder `Locales/Locale_<locale>`.
3. The content archives (`Interface.hpak`, `Textures.hpak`, `Worlds.hpak` and others).

A development checkout therefore works without packed archives. Locale content is referenced without the locale path, for example `Localization.txt`. A name that no source contains is tried as a plain path relative to the working directory.

The interface, models and maps are in the [`mmo-data`](https://github.com/Kyoril/mmo-data) submodule at `data/client`.

## Audio

Game code uses the `IAudio` interface. `FMODAudio` implements it on Windows, and on macOS when the FMOD SDK is available. Other builds use `NullAudio`, which plays nothing.

Every sound belongs to a category: effects, music, ambience, interface or voice. Each category has its own volume and switch, see [Console Variables](Console-Variables#audio).

## Connections

| Class | Connects to | Used for |
|---|---|---|
| `LoginConnector` | Login server | [Authentication](Authentication) and the realm list |
| `RealmConnector` | Realm server, and optionally the world node | Characters, social features and gameplay |

`RealmConnector` can hold a second, direct connection to a world node. The opcode of a packet decides which connection it uses. [World shards](https://github.com/Kyoril/mmo/blob/develop/docs/world-shards.md) and [Server Architecture](Server-Architecture) describe the server side.

Client systems register packet handlers for their opcodes and keep the returned handles, so handlers disappear together with the system. Network events are polled during the idle step, and every handler runs on the main thread.

## Adding a client feature

1. Add a class to `src/mmo_client/systems` that registers its packet handlers.
2. Create it in `ClientApplication::InitializeGameplaySystems` and store it in `ClientContext`.
3. Expose the functions the UI needs to Lua, see [UI Lua API](UI-Lua-API).
4. Raise a UI event with `FrameManager::Get().TriggerLuaEvent(...)` when the state changes, see [UI Events](UI-Events).
5. Build the window in XML and Lua, see [Frame UI](Frame-UI).

If the feature changes what goes over the wire, follow the version rules in [Network Protocol](Network-Protocol).

## See also

- [Rendering Pipeline](Rendering-Pipeline)
- [Frame UI](Frame-UI)
- [Threading Model](Threading-Model)
- [Network Protocol](Network-Protocol)
- [Console Commands](Console-Commands)
