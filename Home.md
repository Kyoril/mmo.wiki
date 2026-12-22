**MMO** is an open-source engine and server ecosystem for building a massively multiplayer online role-playing game from scratch in C++. It contains the servers, a native 3D client, a game editor, the tools to distribute and update a game, and a playable sample game. No third-party game engine is involved.

![View over the town of Haven](images/world-haven.jpg)
*The town of Haven in the sample game, rendered with the project's own engine.*

> [!NOTE]
> The project aims at a vertical slice of an MMORPG: one complete, polished part of a game that shows every system working together. It is not a finished commercial game. [Design Goals](Design-Goals) explains the scope.

## Where do you want to start?

| I want to … | Start here |
|---|---|
| … see what the project offers | [Gameplay Systems](Gameplay-Systems) and [Getting Started](Getting-Started) |
| … play the sample game | [Play the sample game](Getting-Started#play-the-sample-game) |
| … compile the project | [Building from Source](Building-from-Source) |
| … run my own server | [Running a Local Server](Running-a-Local-Server), then [Docker Deployment](Docker-Deployment) |
| … understand the design | [Codebase Overview](Codebase-Overview) and [Server Architecture](Server-Architecture) |
| … create spells, NPCs or quests | [Game Editor](Game-Editor) and [Game Data](Game-Data) |
| … change the user interface | [Frame UI](Frame-UI) and [UI Lua API](UI-Lua-API) |
| … contribute | [Contributing](Contributing) |

## The project at a glance

```mermaid
flowchart LR
    subgraph Create["Create"]
        Editor["Game editor"]
        Data["Game data<br/>and assets"]
    end
    subgraph Run["Run"]
        Login["Login server"]
        Realm["Realm server"]
        World["World nodes"]
    end
    subgraph Play["Play"]
        Launcher["Launcher"]
        Client["Game client"]
    end
    Editor --> Data
    Data --> Realm
    Data --> World
    Data --> Client
    Launcher -- "installs and updates" --> Client
    Client --> Login
    Client --> Realm
    Client --> World
```

- The **servers** authenticate players, store characters and simulate the world. They run on Linux and Windows. Details: [Server Architecture](Server-Architecture).
- The **client** renders the world with a deferred renderer on Direct3D 11 or Metal and draws a user interface that is scripted in Lua. Details: [Client Architecture](Client-Architecture).
- The **editor** creates worlds, materials, spells, creatures and quests. Servers and client load what it saves. Details: [Game Editor](Game-Editor).

| | |
|---|---|
| ![World editor with a road through a valley](images/editor-world.jpg) | ![Material graph of a brick wall](images/editor-material.jpg) |
| *World editor* | *Material graph* |
| ![Tree of talents](images/ui-talents.jpg) | ![Interior of an inn at night](images/world-night.jpg) |
| *Talents in the game* | *The inn of Oakenshire at night* |

## All pages

| Area | Pages |
|---|---|
| Getting started | [Getting Started](Getting-Started) · [Building from Source](Building-from-Source) · [Running a Local Server](Running-a-Local-Server) · [Development Tips](Development-Tips) · [FAQ](Frequently-Asked-Questions) |
| Architecture | [Codebase Overview](Codebase-Overview) · [Server Architecture](Server-Architecture) · [Authentication](Authentication) · [Network Protocol](Network-Protocol) · [Threading Model](Threading-Model) |
| Client | [Client Architecture](Client-Architecture) · [Rendering Pipeline](Rendering-Pipeline) · [Frame UI](Frame-UI) · [UI Lua API](UI-Lua-API) · [UI Events](UI-Events) · [Input Bindings](Input-Bindings) · [Console Variables](Console-Variables) · [Console Commands](Console-Commands) |
| Content creation | [Gameplay Systems](Gameplay-Systems) · [Game Editor](Game-Editor) · [Game Data](Game-Data) · [Creating a Spell](Creating-a-Spell) · [Creating an NPC](Creating-an-NPC) · [Creating a Quest](Creating-a-Quest) · [Server Scripting](Server-Scripting) · [Procedural Content](Procedural-Content) |
| Operations | [Docker Deployment](Docker-Deployment) · [Release Pipeline](Release-Pipeline) · [Login Server HTTP API](Login-Server-HTTP-API) · [Realm Server HTTP API](Realm-Server-HTTP-API) · [Command Line Tools](Command-Line-Tools) |
| Project | [Contributing](Contributing) · [Testing](Testing) · [Design Goals](Design-Goals) |

## Repositories and community

| Link | Content |
|---|---|
| [Kyoril/mmo](https://github.com/Kyoril/mmo) | Source code of servers, client, editor and tools |
| [Kyoril/mmo-data](https://github.com/Kyoril/mmo-data) | Client assets: models, textures, sounds, worlds, user interface |
| [Kyoril/mmo-editor-data](https://github.com/Kyoril/mmo-editor-data) | Static game data: spells, items, creatures, quests |
| [Releases](https://github.com/Kyoril/mmo/releases) | Installers and nightly builds |
| [Issues](https://github.com/Kyoril/mmo/issues) | Bug reports and feature requests |
| [Discord](https://discord.gg/WQEbswvMZG) | Questions, news and contact with the developers |

The source code is licensed under the [GNU AGPL v3.0](https://github.com/Kyoril/mmo/blob/develop/LICENSE).
