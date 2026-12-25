The game runs on three server applications. The **login server** knows accounts, the **realm server** knows characters and everything social, and a pool of **world nodes** runs the game world. A client talks to all three.

![Server architecture: the client signs in at the login server, talks to the realm server about its character and the community, and connects directly to a world node for everything that happens in the world.](https://raw.githubusercontent.com/wiki/Kyoril/mmo/images/server-architecture.svg)

The idea behind it: **few realms, many world nodes**. Players should not have to pick one of many servers and watch it empty over the years. They share one realm, and the world grows behind it by adding nodes. Busy maps run several times in parallel, as [shards](#shards).

# The servers

| | Login server | Realm server | World node |
|---|---|---|---|
| **Job** | Accounts, sign-in, realm list | Characters, chat, groups, guilds, friends, mail, shard assignment, login queue | Movement, combat, spells, AI, quests, inventory, trading |
| **How many** | One | One process per realm | As many as the realm needs |
| **Database** | Account DB | Character DB | None |
| **Connects to** | – | Login server | Realm server |
| **Source** | `src/login_server` | `src/realm_server` | `src/world_server` |

## Login server

Signs players in with SRP6a, so passwords never travel over the network (see [Authentication](Authentication)). It sends the client the list of realms and gives the realm servers the session keys of signed-in players. Realm servers never access the account database themselves.

## Realm server

The entry point of a realm and the owner of its characters. It loads and saves them, handles everything that reaches across maps (chat, whispers, groups, guilds, friends, mail), and is the only one that decides which shards exist and which player goes where.

Inside, it consists of two parts that only talk through messages:

- **Sessions** hold one client connection each, with its character. They load, save and answer the client.
- **Services** own what several players share: who is online, groups, guilds, friends, chat channels, shard placement with the login queue, and what concerns the whole realm, such as an announced shutdown.

This separation is what will allow a realm to run as several processes, see [Where this is going](#where-this-is-going). The rules for services and messages are in [docs/realm-services.md](https://github.com/Kyoril/mmo/blob/develop/docs/realm-services.md).

A realm has to be registered at the login server first, see [Running a Local Server](Running-a-Local-Server).

## World node

Runs the actual game: continents, dungeons and everything in them. The node is authoritative, so it checks what the client reports instead of trusting it.

A node connects to one realm, tells it which maps it can run and how many players it can take, and is used from then on. It has no database. It receives a character from the realm, keeps it in memory while the player is there, and sends the changes back to be saved.

# How a player enters the world

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Login server
    participant R as Realm server
    participant N as World node
    C->>L: Sign in (SRP6a)
    L-->>C: Realm list
    C->>R: Connect with the session key
    R->>L: Ask for the session key
    L-->>R: Session key
    R-->>C: Character list
    C->>R: Enter world with a character
    Note over R: Picks a shard, or puts<br/>the player into the queue
    R->>N: Character data and one-time ticket
    N-->>R: Character is prepared
    R-->>C: Address of the node and ticket id
    C->>N: Connect and prove to hold the ticket
    N-->>C: The world
```

From here on the client keeps two connections: one to the realm and one to the node. The realm no longer carries the game traffic, so its load does not depend on what happens in the world.

- The ticket is valid once and for a short time. Its key is derived from the session key on both sides and is never sent to the client.
- Client and node prove to each other that they hold the key. The node then accepts only the packets that are meant for it.
- **There is no order between the two connections.** Code must not expect a packet from the realm to arrive before or after one from the node.
- A node without a public address still works. The realm then forwards its players' packets, and both kinds of nodes can be mixed.

# Shards

A persistent map, such as a continent, can run several times in parallel. Each copy is a shard. Dungeons work as usual: every group gets its own instance.

Players are not told about shards. The realm places them by these rules:

- Whoever logs in goes to the shard of their group, else to their last shard, else to where friends, guild members and players of the same language are.
- Whoever joins a group is moved to the shard of the group, but never in combat. This happens while the character walks on, without a loading screen, if clients can reach both nodes directly.
- When all shards are full and no further one may open, new logins wait in a queue. Players who are already in the game never wait.
- An empty shard closes after a while. One shard per map always stays open.
- Half-empty shards merge on their own, and an operator can close a shard or retire a whole node. Players inside see a countdown (10 minutes by default) and may switch early.

By default a map has one shard. This turns sharding, its player limits and the login queue off.

# Data

| Where | What | Used by |
|---|---|---|
| Account DB (MySQL) | Accounts, sessions, bans, realms | Login server |
| Character DB (MySQL), one per realm | Characters, items, quest progress, guilds, friends, mail | Realm server |
| Game data (files) | Spells, items, creatures, quests, maps | Realm server, world nodes |

The game data is edited in the game editor and read when a server starts. It is not stored in a database. The state of a running map, such as respawn timers, lives only in the memory of its node.

# Ports

| Port | Server | Who connects | Reachable from |
|---|---|---|---|
| 3724 | Login | Clients | Internet |
| 6279 | Login | Realm servers | Private network |
| 8130 | Realm | Clients | Internet |
| 6280 | Realm | World nodes | **Private network only** |
| 8140 | World node | Clients | Internet, if clients connect directly |
| 8090 | Login | [HTTP API](Login-Server-HTTP-API) | Administrators |
| 8092 | Realm | [HTTP API](Realm-Server-HTTP-API) | Administrators |

All ports can be configured. The connection between realm and node carries ticket keys and is not encrypted, so port 6280 must never be open to the internet. Nodes in another data center need a VPN to the realm.

# When something fails

| What stops | What happens |
|---|---|
| A world node | Its players return to character selection and log in again to the remaining nodes, without waiting in the queue. Characters are saved about once a minute, so at most that much progress is lost. Whoever was in a dungeon comes out at its entrance. |
| A client's connection to the node | The player returns to character selection. |
| The realm server | Everybody on this realm is disconnected. |
| The login server | Nobody can sign in. Players already in the game are not affected. |

# Where this is going

| Step | Status |
|---|---|
| Shards, assignment and login queue | Done |
| Direct connection between client and world node | Done |
| Changing shards without a loading screen | Done |
| Merging shards and taking nodes out of service, with a notice to the players | Done |
| Realm server divided into sessions and services that talk through messages | Done |
| Several realm server processes behind one realm | In progress |
| Services in processes of their own | Later |

A realm still runs as one process. The goal is an architecture that can serve about 100,000 players on one realm, given enough hardware. This is what it will look like (**planned**, not available yet):

```mermaid
flowchart LR
    C[Game clients] --> W1[Worker 1<br/>sessions]
    C --> W2[Worker N<br/>sessions]
    L[Login server] --- H[Hub<br/>all services]
    H --- W1
    H --- W2
    W1 --- W2
    H -- shards --- N[World nodes]
    W1 -- characters --- N
    W2 -- characters --- N
    C -- game traffic --> N
    W1 --- D[(Character DB)]
    W2 --- D
    H --- D
```

- A **worker** holds client connections and saves characters. A realm can have any number of them.
- The **hub** runs the services and controls the shards. There is one per realm.
- The same program does both. A small realm keeps running as a single process.

Done so far: the links between hub and workers, and between workers. Next, world nodes learn to serve several workers. The design is in [docs/superpowers/specs](https://github.com/Kyoril/mmo/blob/develop/docs/superpowers/specs/2026-12-23-realm-workers-design.md).

# Further reading

- [World shards](https://github.com/Kyoril/mmo/blob/develop/docs/world-shards.md): settings, adding nodes, operation
- [Services of the realm](https://github.com/Kyoril/mmo/blob/develop/docs/realm-services.md): services, messages, rules
- [Deployment](https://github.com/Kyoril/mmo/blob/develop/docs/deployment.md): Docker and nightly releases
- [Protocol versions](https://github.com/Kyoril/mmo/blob/develop/docs/protocol_versions.md)
