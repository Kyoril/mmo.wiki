This page shows what the repository contains and helps you choose a starting point. It is for anyone who meets the project for the first time: players, C++ developers, content creators and people who want to host a realm.

## What is in the box

| Part | Folder | What it does |
|---|---|---|
| Login server | [src/login_server](https://github.com/Kyoril/mmo/tree/develop/src/login_server) | Authenticates accounts and keeps the list of realms |
| Realm server | [src/realm_server](https://github.com/Kyoril/mmo/tree/develop/src/realm_server) | Manages characters and routes players to world nodes |
| World server | [src/world_server](https://github.com/Kyoril/mmo/tree/develop/src/world_server) | Simulates the game: movement, combat, spells, AI, quests |
| Game client | [src/mmo_client](https://github.com/Kyoril/mmo/tree/develop/src/mmo_client) | Native 3D client, D3D11 on Windows and Metal on macOS |
| Editor | [src/mmo_edit](https://github.com/Kyoril/mmo/tree/develop/src/mmo_edit) | Edits worlds, materials, spells, creatures, quests and other data (Windows) |
| Shared libraries | [src/shared](https://github.com/Kyoril/mmo/tree/develop/src/shared) | Engine and game code that the programs above are built from |
| Server scripts | [data/scripts](https://github.com/Kyoril/mmo/tree/develop/data/scripts) | Lua scripts that the world server loads |
| Tools | [tools](https://github.com/Kyoril/mmo/tree/develop/tools) | Tests, the quality gate, performance and content tools |

[Codebase Overview](Codebase-Overview) describes the source tree in detail. [Server Architecture](Server-Architecture) explains how the servers work together.

![View over the town of Haven](images/world-haven.jpg)
*The town of Haven in the sample game.*

## Choose your path

```mermaid
flowchart TD
    Start["What do you want to do?"]
    Start --> Play["Play the sample game"]
    Start --> Code["Work on the code"]
    Start --> Content["Create content"]
    Start --> Host["Host servers"]
    Play --> Installer["Install the released client"]
    Code --> Build["Building from Source"]
    Content --> BuildEd["Building from Source<br/>with the editor"]
    Host --> Docker["Docker Deployment"]
    Build --> Local["Running a Local Server"]
    BuildEd --> Editor["Game Editor"]
    Editor --> Local
```

| Goal | You need | Start with |
|---|---|---|
| Play | A Windows PC or an Apple Silicon Mac | [Play the sample game](#play-the-sample-game) |
| Work on servers only | Windows, Linux or macOS, and MySQL | [Building from Source](Building-from-Source) |
| Work on the client | Windows or macOS, and the data submodules | [Building from Source](Building-from-Source) |
| Create content | Windows and the data submodules | [Game Editor](Game-Editor) |
| Host a realm | Docker and MySQL | [Docker Deployment](Docker-Deployment) |

## Play the sample game

The sample game runs on public servers. You do not need the source code to play.

1. Create an account at [mmo-dev.net](https://mmo-dev.net).
2. Download the installer: [Windows setup](https://github.com/Kyoril/mmo/releases/latest/download/AlestiaOnline-Setup.exe) or [macOS disk image](https://github.com/Kyoril/mmo/releases/latest/download/AlestiaOnline.dmg).
3. Start the launcher. It downloads the game and keeps it up to date.

## Repositories and submodules

The main repository holds code, server scripts, database schemas and tools. Game assets live in their own repositories and are included as submodules.

| Submodule | Repository | Content | Needed for |
|---|---|---|---|
| `data/client` | [Kyoril/mmo-data](https://github.com/Kyoril/mmo-data) | Models, textures, sounds, worlds, UI | Client, editor, server line-of-sight checks |
| `data/editor` | [Kyoril/mmo-editor-data](https://github.com/Kyoril/mmo-editor-data) | Game data and navigation meshes | Realm server, world server, editor |
| `deps/asio` | [chriskohlhoff/asio](https://github.com/chriskohlhoff/asio) | Networking library | Every build |
| `deps/imgui` | [Kyoril/imgui](https://github.com/Kyoril/imgui) | UI library of the editor, with project patches | Editor |
| `deps/recastnavigation` | [Kyoril/recastnavigation](https://github.com/Kyoril/recastnavigation) | Navigation meshes | Every build |
| `deps/glfw`, `deps/json` | See [.gitmodules](https://github.com/Kyoril/mmo/blob/develop/.gitmodules) | Windowing and JSON libraries | Initialise them for every build, as CI does |

> [!NOTE]
> `data/client` is several gigabytes in size. If you only want to compile the servers, initialise the `deps` submodules alone. [Building from Source](Building-from-Source#get-the-source) shows both variants.

Development happens on the `develop` branch, which is the default branch.

## First-day checklist

1. Clone the repository with its submodules.
2. Build the servers and the client: [Building from Source](Building-from-Source).
3. Run the unit tests: [Testing](Testing).
4. Create the databases, start the servers and register an account: [Running a Local Server](Running-a-Local-Server).
5. Log in with your own client and create a character.
6. Set up automatic login so that the next start is faster: [Development Tips](Development-Tips).
7. Read [Contributing](Contributing) before you change something.

```mermaid
flowchart LR
    Clone["Clone"] --> Build["Build"] --> Test["Run tests"] --> DB["Create databases"]
    DB --> Servers["Start servers"] --> Login["Log in"] --> Change["Make a change"]
```

## Where to go next

- **Gameplay code:** [Gameplay Systems](Gameplay-Systems), then the libraries `game` and `game_server` under [src/shared](https://github.com/Kyoril/mmo/tree/develop/src/shared).
- **Rendering:** [Rendering Pipeline](Rendering-Pipeline).
- **User interface:** [Frame UI](Frame-UI) and [UI Lua API](UI-Lua-API).
- **Content:** [Game Data](Game-Data), [Creating a Quest](Creating-a-Quest) and [Creating an NPC](Creating-an-NPC).
- **Networking:** [Network Protocol](Network-Protocol) and [Authentication](Authentication).

## See also

- [Building from Source](Building-from-Source)
- [Running a Local Server](Running-a-Local-Server)
- [Codebase Overview](Codebase-Overview)
- [Frequently Asked Questions](Frequently-Asked-Questions)
- [Contributing](Contributing)
