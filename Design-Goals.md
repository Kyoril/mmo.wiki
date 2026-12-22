This page explains why the project exists, what it wants to be, and what it leaves out on purpose. Read it before you propose a larger change.

## Goal

The goal is a vertical slice of an MMORPG. A player can create a character, quest and level in a zone with different classes, form a party, clear a dungeon and receive loot. Everything needed to build, operate and extend that game belongs to the project:

- servers that can be hosted by anyone,
- a native client,
- an editor for all game content,
- tools to distribute the game and keep it up to date.

Every part can then be extended step by step.

## Why a custom engine

General-purpose engines offer a strong start for many kinds of games. An MMORPG has needs that lie outside their focus: account and realm services, an authoritative simulation for many players, persistent characters, and content that changes without a new build of the server.

The project implements these parts itself to have full control over them. The cost is more work. The benefit is code that contains only what the game needs, and that everybody can read and change from the login packet to the pixel shader.

## Principles

| Principle | What it means in practice |
|---|---|
| The server decides | Clients request actions. The server validates and executes them. See [Contributing](Contributing). |
| Content is data | Spells, creatures and quests are [game data](Game-Data), not code. Designers can add content without a compiler. |
| Features follow the game | A feature is built when the sample game needs it, not in advance. |
| Own code at the core | Rendering, UI, networking and game logic are part of the repository. Libraries are used for well-defined tasks such as audio, navigation meshes or cryptography. |
| Automated checks | [Tests](Testing) from unit level to a scripted client against real servers protect every release. |

## Non-goals

- **A finished commercial game.** The sample game shows what the engine can do. It does not aim for the amount of content of a commercial title.
- **A general-purpose engine.** Features that an online role-playing game does not need are out of scope.
- **Browser and mobile versions.** The client is a native desktop application.
- **Custom development on request.** Questions are welcome, but the maintainers do not build games for others.

## Platforms

| Platform | Servers | Client | Editor |
|---|---|---|---|
| Windows | Yes | Yes (Direct3D 11) | Yes |
| Linux | Yes, the platform for deployments | No | No |
| macOS | For development | Yes (Metal, Apple Silicon) | No |

[Building from Source](Building-from-Source) lists the requirements for each platform.

## Inspiration

World of Warcraft is the main inspiration, both for the game design and for technical ideas such as the split into login, realm and world servers, the replicated object fields and the Lua-scripted interface.

## See also

- [Getting Started](Getting-Started)
- [Gameplay Systems](Gameplay-Systems)
- [Server Architecture](Server-Architecture)
- [Contributing](Contributing)
- [Frequently Asked Questions](Frequently-Asked-Questions)
