This page describes how a client logs in, how it reaches a realm, and how it connects to a world node. It is for developers who work on the login code or on a client. For the server tiers themselves, see [Server Architecture](Server-Architecture).

## Overview

A player passes three stages. Each stage proves knowledge of a secret from the previous one, so the password is needed only once.

| Stage | Connection | Proof is based on |
| --- | --- | --- |
| 1. Login | Client to login server | The account password, through SRP6a |
| 2. Realm session | Client to realm server | The session key from stage 1 |
| 3. Node connection | Client to world node | A short-lived ticket derived from the session key |

```mermaid
flowchart LR
    C["Client"]
    L["Login server"]
    R["Realm server"]
    W["World node"]
    C -- "1. SRP6a login, realm list" --> L
    C -- "2. Session proof, characters" --> R
    C -- "3. Ticket proof, gameplay" --> W
    R -- "Verify session" --> L
    R -- "Announce character and ticket" --> W
```

Stages 1 and 2 use different protocols. The connection to the login server uses the auth protocol. The connections to the realm and the node use the game protocol. [Network Protocol](Network-Protocol) describes both formats.

## Login with SRP6a

SRP6a lets the server check a password without receiving it. The login server stores a salt `s` and a verifier `v` for each account. It never needs the password itself.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Login server
    C->>L: LogonChallenge (versions, locale, account)
    L->>C: LogonChallenge (result, B, g, N, s)
    Note over C: Computes A, session key K, proof M1
    C->>L: LogonProof (A, M1)
    Note over L: Computes K, checks M1, stores K
    L->>C: LogonProof (result, M2)
    Note over C: Checks M2
    L->>C: AccountFeatures
    L->>C: RealmList
```

### Packet contents

| Packet | Direction | Body |
| --- | --- | --- |
| `LogonChallenge` | Client to login | `uint8` major, `uint8` minor, `uint8` build, `uint16` revision, `uint32` auth protocol version, `uint32` game protocol version, `uint32` locale code, account name with `uint8` length |
| `LogonChallenge` | Login to client | `uint8` result. On success: `B` (32 bytes), `uint8` `g`, `N` (32 bytes), `s` (32 bytes) |
| `LogonProof` | Client to login | `A` (32 bytes), `M1` (20 bytes) |
| `LogonProof` | Login to client | `uint8` result. On success: `M2` (20 bytes) |
| `AccountFeatures` | Login to client | `uint8` count, then each feature key with `uint8` length |
| `RealmList` | Login to client | `uint16` count, then the realms, see [Realm list](#realm-list) |

### Computation

`H` is SHA-1 and `|` joins byte strings. The account name and the password are converted to upper case first.

| Value | Formula |
| --- | --- |
| Private key | `x = H(s \| H(ACCOUNT:PASSWORD))` |
| Verifier (stored by the server) | `v = g^x mod N` |
| Server public value | `B = 3v + g^b mod N` |
| Client public value | `A = g^a mod N` |
| Scrambler | `u = H(A \| B)` |
| Shared secret (client side) | `S = (B - 3 * g^x)^(a + u * x) mod N` |
| Session key | `K` = 40 bytes, two interleaved SHA-1 hashes of the halves of `S` |
| Client proof | `M1 = H((H(N) xor H(g)) \| H(ACCOUNT) \| s \| A \| B \| K)` |
| Server proof | `M2 = H(A \| M1 \| K)` |

The server part is in [`srp_server.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/shared/auth_protocol/srp_server.cpp). The client part is `LoginConnector::DoSRP6ACalculation` in [`login_connector.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/mmo_client/net/login_connector.cpp).

### Results

The result codes are defined in the auth protocol header, [`auth_protocol.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/auth_protocol/auth_protocol.h). The most common failures:

| Result | Cause |
| --- | --- |
| `FailWrongCredentials` | The account does not exist or the password is wrong |
| `FailVersionUpdate` | The client uses an older protocol version than the server |
| `FailVersionInvalid` | The client uses a newer protocol version than the server |
| `FailBanned`, `FailSuspended` | The account is banned permanently or for a time |
| `FailDbBusy` | The login server could not store or read the session |

### One session per account

When a login succeeds, the login server closes other login sessions of the same account and tells the realms to do the same. The displaced client receives `AccountKicked` with a reason. The newest login wins.

### Reconnect

The auth protocol reserves the opcodes `ReconnectChallenge` and `ReconnectProof`, but the feature is not implemented. After a lost connection the client performs a complete login.

## Realm list

The login server sends the realm list after a successful login. The client can request it again with an empty `RealmList` packet. Each entry contains:

| Field | Type |
| --- | --- |
| Realm id | `uint32` |
| Name | String with `uint8` length |
| Address | String with `uint8` length |
| Port | `uint16` |
| Population | `uint8`: low, medium, high or full |
| Player count | `uint32`, exact only for game master accounts |

The list contains only realms that are connected to the login server. A realm can require account features. Accounts without them do not see the realm.

## Realm session

The client connects to the address from the realm list. Both sides then prove that they know the same session key. The key itself is not part of the exchange between client and realm.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Realm server
    participant L as Login server
    C->>R: Connect
    R->>C: AuthChallenge (server seed)
    C->>R: AuthSession (build, account, client seed, hash, locale)
    R->>L: ClientAuthSession (account, seeds, hash)
    Note over L: Recomputes the hash with the stored K
    L->>R: ClientAuthSessionResponse (account id, GM level, K, features)
    R->>C: AuthSessionResponse (result)
    Note over C,R: Both sides enable header encryption
    R->>C: RealmConfig
    C->>R: CharEnum
```

| Packet | Body |
| --- | --- |
| `AuthChallenge` | `uint32` server seed |
| `AuthSession` | `uint32` build number, account name with `uint8` length, `uint32` client seed, SHA-1 hash (20 bytes), `uint32` locale code |
| `AuthSessionResponse` | `uint8` result |

The hash is `H(ACCOUNT | client seed | server seed | K)`. The realm server cannot check it alone, because only the login server stores `K`. It forwards the values and receives the session key in the answer. If the realm has no connection to the login server, it closes the client connection.

## Node connection

After character selection the client asks the realm to enter the world with `EnterWorld`. The realm chooses a world node and answers with `EnterNode`. That packet selects one of two paths:

- **Direct:** The node has a public address. The client opens a second connection to it. Gameplay packets use this connection, while the realm connection stays open for chat, groups, guilds and other realm features.
- **Through the realm:** The node has no public address. The realm forwards the gameplay packets in both directions.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Realm server
    participant W as World node
    C->>R: EnterWorld (character id)
    Note over R: Creates ticket id and derives ticket key
    R->>W: PlayerCharacterJoin (character, ticket id, ticket key)
    W->>R: PlayerCharacterPrepared
    R->>C: EnterNode (address, port, ticket id, character id)
    Note over C: Derives the same ticket key
    C->>W: Connect
    W->>C: NodeChallenge (node nonce)
    C->>W: NodeProof (ticket id, client nonce, proof)
    W->>C: NodeProof (proof)
    Note over C,W: Both sides enable header encryption
    W->>R: PlayerCharacterJoined
```

The ticket key is an HMAC-SHA256 of the ticket id and the character id, keyed with the session key. The client can compute it, so the realm does not send it to the client. A ticket is valid for a few seconds and for one connection. The proofs work in both directions: the node checks the client, and the client checks the node.

| Packet | Body |
| --- | --- |
| `EnterNode` | `uint8` direct flag. If set: address with `uint8` length, `uint16` port, `uint64` ticket id, `uint64` character id |
| `NodeChallenge` | Node nonce (32 bytes) |
| `NodeProof` (client) | `uint64` ticket id, client nonce (32 bytes), proof (32 bytes) |
| `NodeProof` (node) | Proof (32 bytes) |

If the node connection is lost while the character is in the world, the client reports this to the realm and returns to character selection. A planned end of the connection, for example a map change to another node, is announced with `NodeFarewell`.

The code is in [`node_ticket.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/node_ticket.h), [`player_server.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/world_server/player_server.cpp) and [`prepared_characters.h`](https://github.com/Kyoril/mmo/blob/develop/src/world_server/prepared_characters.h). To configure a public address for a node, see [Server Architecture](Server-Architecture).

> [!NOTE]
> The realm connection and the node connection are independent TCP connections. There is no guaranteed order between packets that arrive on different connections. Client code must not rely on one.

## Server-to-server authentication

Realm servers log in to the login server, and world nodes log in to the realm server. Both use the same SRP6a exchange as a player, with the name of the realm or node in place of the account name. You register them once through the HTTP APIs, see [Running a Local Server](Running-a-Local-Server).

## What is encrypted

| Connection | Protection |
| --- | --- |
| Client to login server | No transport encryption. SRP6a ensures that neither the password nor the session key is transmitted |
| Client to realm server | After `AuthSessionResponse`, packet headers (opcode and size) are encrypted with a key derived from the session key. Packet bodies are not encrypted |
| Client to world node | After the ticket proof, packet headers are encrypted with a key derived from the ticket key and both nonces. Packet bodies are not encrypted |
| Server to server | No transport encryption. These links belong on a private network |

> [!WARNING]
> Never expose the ports for realm and node registration, or the HTTP APIs, to the internet. Only the player ports must be reachable from outside.

## Protocol versions

The login server compares both protocol versions of the client with its own and rejects a mismatch. Realms and world nodes are checked in the same way when they connect. If you change a packet, increase the version as described in [Network Protocol](Network-Protocol#protocol-versions).

## See also

- [Server Architecture](Server-Architecture)
- [Network Protocol](Network-Protocol)
- [Login Server HTTP API](Login-Server-HTTP-API)
- [Realm Server HTTP API](Realm-Server-HTTP-API)
- [Running a Local Server](Running-a-Local-Server)
