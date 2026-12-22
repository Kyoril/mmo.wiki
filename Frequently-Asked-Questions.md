Short answers to common questions, with links to the pages that explain the details.

## General

### Is this a finished game?

No. It is an engine with a playable sample game. The sample game grows with the engine. [Design Goals](Design-Goals) describes the scope.

### Can I play the sample game without compiling anything?

Yes. See [Play the sample game](Getting-Started#play-the-sample-game).

### Can I use the project for my own game?

The source code is licensed under the [GNU AGPL v3.0](https://github.com/Kyoril/mmo/blob/develop/LICENSE). The licence allows you to use, change and distribute the code under its conditions. One of them concerns online games in particular: if users interact with your modified version over a network, you must offer them its source code. Read the licence text for the exact terms. The assets live in separate repositories, so check the terms there as well.

### Will you build a feature or a game for me?

No, but questions about the project are welcome on [Discord](https://discord.gg/WQEbswvMZG), and contributions are described in [Contributing](Contributing).

## Building and running

### Which platforms are supported?

Servers run on Windows, Linux and macOS. The client runs on Windows and on Macs with Apple Silicon. The editor runs on Windows. See [Platforms](Design-Goals#platforms).

### Why is there no client or editor after the build?

They are separate CMake options. Set `MMO_BUILD_CLIENT` and `MMO_BUILD_EDITOR`, see [Building from Source](Building-from-Source).

### Which database do I need?

MySQL or MariaDB. The login server and the realm server each use their own database. [Running a Local Server](Running-a-Local-Server) shows the setup.

### How do I create an account on my own server?

Through the HTTP API of the login server. See [Running a Local Server](Running-a-Local-Server) and [Login Server HTTP API](Login-Server-HTTP-API).

### How do I become a game master?

Set the game master level of your account through the [Login Server HTTP API](Login-Server-HTTP-API). [Console Commands](Console-Commands) lists the commands and the level each one needs.

### The client or a server rejects the connection because of a version mismatch. Why?

Client and servers must be built from compatible sources. Update and rebuild all of them. [Network Protocol](Network-Protocol) explains the version check.

## Content

### Do I need to program to add content?

No. Creatures, spells, items and quests are created in the [Game Editor](Game-Editor). Reactions such as "open the gate when the boss dies" are built with triggers, see [Server Scripting](Server-Scripting).

### Why does my new content not appear in the game?

Save it in the editor, export it for the client, and restart the servers and the client. [Game Data](Game-Data) describes which program loads which files.

### Can players customise the interface?

The interface consists of XML and Lua files, see [Frame UI](Frame-UI). Released clients load them from archives.

## Contributing

### Where do I report a bug?

Open an [issue](https://github.com/Kyoril/mmo/issues). [Contributing](Contributing#ways-to-help) says what a good report contains.

### Where do I start reading the code?

[Codebase Overview](Codebase-Overview) lists good entry points for typical tasks.

## See also

- [Getting Started](Getting-Started)
- [Development Tips](Development-Tips)
- [Design Goals](Design-Goals)
- [Contributing](Contributing)
