This page describes the binary protocols between client and servers: how packets are framed, how the game protocol routes them, and how to read, write and add one. It is for C++ developers who change communication between client and server. The login sequence has its own page, [Authentication](Authentication).

## Two protocols

All connections are TCP. Integers are little-endian.

| | Auth protocol | Game protocol |
| --- | --- | --- |
| Used for | Client to login server, realm to login server, world node to realm server | Client to realm server, client to world node |
| Frame header | `uint8` opcode, `uint32` body size | `uint16` opcode, `uint32` body size |
| Encryption | None | The header is encrypted after authentication |
| Definition | [`auth_protocol.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/auth_protocol/auth_protocol.h) | [`game_protocol.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/game_protocol.h) |

```mermaid
flowchart LR
    subgraph Header["Header (6 bytes, game protocol)"]
        Op["uint16<br/>opcode"]
        Size["uint32<br/>body size"]
    end
    Op --- Size
    Size --- Body["Body<br/>size bytes"]
```

A receiver closes the connection when a packet is larger than the allowed maximum. World nodes also limit the size and rate of the packets that a player sends directly.

## Opcodes

The game protocol has one enum per direction in `game_protocol.h`:

| Enum | Direction |
| --- | --- |
| `game::client_realm_packet` | Client to realm or world node |
| `game::realm_client_packet` | Realm or world node to client |

The values are numbered implicitly. Always add a new opcode at the end, directly before `Count_`. An entry in the middle renumbers everything after it. The comment above each entry describes the payload.

### Routing

A client has a connection to the realm server and usually a second one to a world node. For each client opcode, the table in [`client_opcodes.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/client_opcodes.cpp) states who handles it and which game master level it needs:

```cpp
{ "SortInventory", PacketTarget::Node, gm_level::Player },
```

| Target | Handled by |
| --- | --- |
| `PacketTarget::Realm` | The realm server, for example chat, groups and guilds |
| `PacketTarget::Node` | The world node that simulates the character, for example movement and spells |
| `PacketTarget::Connection` | The connection itself, for example keep-alive packets |

The rows have the same order as the enum. A `static_assert` checks the number of rows, and a unit test compares the names.

```mermaid
flowchart LR
    Send["Client sends a packet"] --> T{"Target in the<br/>opcode table"}
    T -- "Realm" --> R["Realm server"]
    T -- "Node, direct connection" --> W["World node"]
    T -- "Node, no direct connection" --> P["Realm server<br/>forwards the packet"]
    P --> W
```

Client code calls the same send function in all cases. The connector selects the connection. On the world node, direct and forwarded packets reach the same handler.

> [!NOTE]
> Packets from the realm and from the node travel over different connections, so their relative order is not guaranteed. The [end-to-end tests](Testing#end-to-end-tests) can delay one of the connections to find code that relies on an order.

## Write and read packets

Packets are written and read with the helpers from [`src/shared/binary_io`](https://github.com/Kyoril/mmo/tree/develop/src/shared/binary_io).

| Write | Read | Data |
| --- | --- | --- |
| `io::write<T>(value)` | `io::read<T>(value)` | A number of type `T` |
| `io::write_dynamic_range<L>(range)` | `io::read_container<L>(container)` | A length of type `L`, then the elements. Used for strings |
| `io::write_range(range)` | `io::read_range(range)` | Elements without a length, for example a hash |
| `io::write_packed_guid(guid)` | `io::read_packed_guid(guid)` | An object id without its zero bytes |

State the type explicitly in both directions. The type defines the wire format.

### A packet without payload

This function in the client asks the server to sort the inventory:

```cpp
void RealmConnector::SortInventory()
{
	sendSinglePacket([](game::OutgoingPacket& packet) {
		packet.Start(game::client_realm_packet::SortInventory);
		packet.Finish();
	});
}
```

`Start` writes the header, and `Finish` fills in the body size. Everything you write between the two calls is the body.

### A packet with a list

The guild module of the realm server sends the positions of guild members for the world map:

```cpp
player.SendPacket([&positions](game::OutgoingPacket& outPacket)
{
	outPacket.Start(game::realm_client_packet::GuildMemberPositions);
	outPacket << io::write<uint16>(positions.size());
	for (const MemberPosition& entry : positions)
	{
		outPacket
			<< io::write<uint64>(entry.guid)
			<< io::write_dynamic_range<uint8>(*entry.name)
			<< io::write<float>(entry.position.x)
			<< io::write<float>(entry.position.z);
	}
	outPacket.Finish();
});
```

The client reads the same fields in the same order. This is a shortened version of `GuildClient::OnGuildMemberPositions` in [`guild_client.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/mmo_client/systems/guild_client.cpp):

```cpp
uint16 count = 0;
if (!(packet >> io::read<uint16>(count)))
{
	return PacketParseResult::Disconnect;
}

std::vector<GuildMemberPosition> positions(count);
for (GuildMemberPosition& entry : positions)
{
	if (!(packet
		>> io::read<uint64>(entry.guid)
		>> io::read_container<uint8>(entry.name)
		>> io::read<float>(entry.x)
		>> io::read<float>(entry.z)))
	{
		return PacketParseResult::Disconnect;
	}
}
```

Always check the result of a read. A failed read means that the packet does not match the expected format. On a server, also validate every value from the client before you use it: ids, slots, counts, distances and permissions.

## Handle packets

Handlers are registered per opcode, except on the world server.

| Program | Where handlers are registered | Unknown opcode |
| --- | --- | --- |
| Client | `RegisterAutoPacketHandler` on the connector, stored in a handle container | Warning, then disconnect |
| Realm server | `RegisterAutoPacketHandler` in `RealmModule::RegisterPacketHandlers`, or in the `Player` class | Warning, connection stays open |
| World server | `switch` in `Player::HandleProxyPacket` in [`player.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/world_server/player.cpp) | Ignored by the game logic |

A client system registers its handlers like this:

```cpp
m_handlers += m_connector.RegisterAutoPacketHandler(
	game::realm_client_packet::GuildMemberPositions, *this, &GuildClient::OnGuildMemberPositions);
```

The container removes the handlers when it is destroyed. No manual cleanup is needed.

## Add an opcode

### Prerequisites

- A working build of client and servers, see [Building from Source](Building-from-Source).
- A decision on who handles the packet: the realm for social and account features, the node for everything that touches the game world.

### Steps

1. Add the opcode in [`game_protocol.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/game_protocol.h) directly before `Count_`. Describe the payload in the comment.
2. For a client opcode, append a row to the table in [`client_opcodes.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game_protocol/client_opcodes.cpp) with its target and the required game master level.
3. Add the server handler:
   - **Realm:** Register it in a [realm module](Codebase-Overview#realm-modules).
   - **Node:** Declare `OnYourPacket(uint16 opCode, uint32 size, io::Reader& contentReader)` in `src/world_server/player.h`, add a `case` to `Player::HandleProxyPacket`, and implement the function in the matching `player_*_handlers.cpp` file.
4. Add the client part: a send function on the connector or a system in `src/mmo_client/systems`, and a handler for each server packet.
5. Increase `mmo::game::ProtocolVersion` in `game_protocol.h`.
6. Record the new state of the protocol:

   ```powershell
   python tools/protocol_version_check.py --update
   ```

7. Add a row to [`docs/protocol_versions.md`](https://github.com/Kyoril/mmo/blob/develop/docs/protocol_versions.md) that explains the change.
8. Update the tests. The suite `game_protocol_tests` contains a check for the last opcode. To cover the packet end to end, add it to `src/shared/bot_core/bot_realm_connector.cpp` and bind it for Lua in `src/e2e_client/scenario_engine.cpp`.

### Check the result

```powershell
python tools/protocol_version_check.py
cmake --build build --config Debug -t game_protocol_tests
bin/Debug/game_protocol_tests
```

The first command prints no error and exits with code 0. After that, start client and servers from the same build and trigger the packet.

### Troubleshooting

| Symptom | Cause |
| --- | --- |
| Compile error at the `static_assert` in `client_opcodes.cpp` | The enum has a new client opcode, but the table has no row for it |
| `protocol_version_check.py` reports a change | The protocol changed without a new version number, or `--update` was not run after the version change |
| The client is rejected with a version error | Client and login server come from different builds |
| The client disconnects when the packet arrives | No handler is registered, or the read order differs from the write order |

## Protocol versions

Each protocol has a version constant: `mmo::auth::ProtocolVersion` and `mmo::game::ProtocolVersion`. Peers with different versions are rejected. Without a version change, incompatible peers would connect and then misread each other's packets.

| Connection | Compared versions |
| --- | --- |
| Client to login server | Auth and game |
| Realm server to login server | Auth and game |
| World node to realm server | Auth and game |

Increase the version when you:

- add, remove, reorder or renumber an opcode
- change the payload of a packet, or the meaning of a field
- change the framing or the header encryption
- add, remove or move an object field, see below

[`tools/protocol_version_check.py`](https://github.com/Kyoril/mmo/blob/develop/tools/protocol_version_check.py) compares the protocol headers with a recorded fingerprint. It ignores comments and whitespace. The quality gate and CI run it.

> [!WARNING]
> The script cannot see a payload change that is made only inside a handler or a send function. You have to increase the version yourself in this case.

After a version change, all three server tiers and the client have to be updated together.

## Object updates

The state of players, creatures, items and world objects is not sent with one packet per feature. Each object stores its replicated values in a `FieldMap`, and the world node sends the changes.

```mermaid
sequenceDiagram
    participant G as Game logic
    participant F as FieldMap
    participant W as World instance
    participant C as Client
    G->>F: Set(Health, 80)
    F->>F: Mark the field as changed
    G->>W: Queue the object for an update
    Note over W: Next world tick
    W->>C: UpdateObject (changed fields)
    W->>F: Clear the change marks
    Note over C: Applies the fields and updates the object
```

| Packet | Content |
| --- | --- |
| `UpdateObject` | `uint16` number of blocks, then one block per object |
| `CompressedUpdateObject` | `uint32` uncompressed size, then the zlib-compressed body of an `UpdateObject`. Used for larger updates |
| `DestroyObjects` | Objects that the client has to remove, with the reason |

A block starts with the object type and a creation flag:

- **Creation:** The object appears for this client. The block contains all fields, and movement data if the object has any.
- **Change:** The client already knows the object. The block contains its packed id and only the changed fields, preceded by bits that mark which fields follow.

Only players who can see the object receive the update. The client creates or updates the matching object class in `WorldState` and adds it to the `ObjectMgr`.

The field indices are defined in [`object_type_id.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/object_type_id.h). A new field shifts the indices after it, so it requires a new game protocol version.

Use a field for state that every observer needs at any time, such as health or a display id. Use a packet for an event or for data that only one player needs.

## See also

- [Authentication](Authentication)
- [Server Architecture](Server-Architecture)
- [Codebase Overview](Codebase-Overview)
- [Testing](Testing)
- [Contributing](Contributing)
