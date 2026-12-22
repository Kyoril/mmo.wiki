This page lists the commands of the client console and the slash commands of the chat. It covers commands for everyone, for developers and for game masters.

## Use the console

Open the console with the key left of `1` (the tilde key on a US keyboard).

| Key | Effect |
|---|---|
| `Enter` | Runs the command |
| `Up`, `Down` | Walks through earlier commands |
| `Page Up`, `Page Down` | Scrolls the output |
| `Escape` | Clears the input or closes the console |

Command names are case-insensitive. `list` shows the commands that are available right now, because some exist only in the game world.

Arguments in `<angle brackets>` are required, those in `[square brackets]` are optional.

## General commands

These commands are available in every build.

| Command | Description |
|---|---|
| `list` | Shows all available commands |
| `ver` | Shows the client version |
| `clear` | Clears the console |
| `run <file>` | Runs a console script |
| `quit` | Closes the client |
| `set <name> <value>`, `reset <name>`, `unset <name>` | Change [console variables](Console-Variables) |
| `cvarlist` | Lists all console variables |
| `saveconfig` | Saves all console variables |
| `bind <key> <action>` | Assigns a key, only in the game world. See [Input Bindings](Input-Bindings) |

### Scripts

A console script contains one command per line. Lines that start with `#` are comments. If you type an unknown command `name`, the console looks for `name.cfg` and runs it.

The client runs `Config/RunOnce.cfg` at every start and any script passed with `-exec`:

```powershell
.\mmo_client.exe -exec Config/quick_login.cfg
```

`login <user> <password>` logs in from a script or the console. `enterworld` enters the world with the selected character as soon as the character list is there. Both exist on the login screens only.

> [!WARNING]
> A script with a `login` line stores a password in plain text. Use it with test accounts on a local server only.

## Debugging commands

These commands are available in the game world.

| Command | Description |
|---|---|
| `reload` | Reloads the game interface |
| `ToggleWire` | Wireframe rendering |
| `ToggleGrid`, `ToggleAxis` | World grid and axis display |
| `ToggleTerrainLOD`, `ToggleTerrainDebug` | Terrain debugging views |
| `ToggleCullingFreeze` | Freezes culling, so you can look at the result from outside |
| `AmbientSounds`, `waterSounds` | List the active ambient and water sounds |

`script <lua>` runs Lua code. It needs a client built with `MMO_WITH_DEV_COMMANDS`.

## Profiling

| Command | Description |
|---|---|
| `perfdump [file]` | Writes the current profiler averages and settings as JSON |
| `benchmark [options]` | Records frame times in the world and writes a JSON report |
| `inworld [delaySeconds] <command>` | Runs a command once the world has loaded |

| Option of `benchmark` | Default | Meaning |
|---|---|---|
| `duration` | `20` | Length of the measurement in seconds |
| `warmup` | `5` | Time before the measurement in seconds |
| `orbit` | `360` | Degrees that the camera turns |
| `segments` | `8` | Number of camera segments |
| `label`, `out` | | Label and file of the report |
| `quit` | | `1` closes the client afterwards |
| `v0`, `v1`, ... | | Variants to compare, as `cvar:value;cvar:value` |
| `n0`, `n1`, ... | | Names of the variants |
| `dwell`, `settle` | `2`, `0.75` | Measuring and settling time per variant and view in seconds |

A comparison measures all variants at every view in turn:

```text
benchmark label=shadows v0=ShadowQuality:1 v1=ShadowQuality:2 n0=medium n1=high
```

With `inworld`, a start script can run a benchmark without input:

```text
inworld 10 benchmark duration=30 quit=1
```

## Game master commands

Game master commands send a request to the server. The server checks the GM level of the account and ignores or rejects requests that are not allowed.

| Level | Name | Typical use |
|---|---|---|
| 0 | Player | No GM commands |
| 1 | GM | Movement, support, observation |
| 2 | Senior GM | Changes characters and spawns creatures |
| 3 | Operator | Realm operation |

The login server stores the level, see [Login Server HTTP API](Login-Server-HTTP-API).

Most commands exist only if both the client and the servers are built with `MMO_WITH_DEV_COMMANDS=ON`, see [Building from Source](Building-from-Source). The exceptions are listed under [Realm operation](#realm-operation).

### Movement and observation

| Command | Level | Description |
|---|---|---|
| `worldport <map_id> [x] [y] [z] [facing degree]` | 1 | Teleports to a map and position |
| `port <player>` | 1 | Teleports to a player |
| `summon <player>` | 2 | Teleports a player to you |
| `speed <value>` | 1 | Sets your movement speed in metres per second, at most 50 |
| `invis [0\|1]` | 1 | Hides you from everybody except game masters. Survives map changes and relogs |
| `ghost [player]` | 1 | Follows a player into every instance without joining the group. No name stops it |
| `checklos` | 1 | Checks the line of sight to the target on the server and draws it |
| `pos` | | Shows your position |
| `targetinfo` | | Shows information about the target |

`pos` and `targetinfo` work on the client alone and need no level.

### Creatures

| Command | Level | Description |
|---|---|---|
| `createmonster <entry>` | 2 | Spawns a creature next to you |
| `destroymonster [guid]` | 2 | Removes the target or the given creature |
| `followme` | 1 | Makes the target follow you |
| `faceme` | 1 | Makes the target face you |
| `kill` | 1 | Kills the target, or yourself without a target |
| `revive` | 1 | Revives the target where it is, or yourself |
| `damage <amount>` | 2 | Deals raw damage to the target, for example to reach the next boss phase |
| `morph <displayId>` | 1 | Changes the display model of the target or yourself |

### Characters

| Command | Level | Description |
|---|---|---|
| `level [count]` | 2 | Adds character levels to the target, 1 by default |
| `classlevel [count]` | 2 | Adds levels to the target's active class, 1 by default |
| `money <amount>` | 2 | Gives money to the target |
| `additem <item> [count]` | 2 | Gives an item to the target |
| `learnspell <entry>` | 2 | Teaches a spell to the selected player |
| `learnemote <entry>` | 2 | Unlocks an emote for the selected player |
| `heal`, `restorepower` | 2 | Restores health, or all kinds of power, of the target or yourself |
| `resetcooldowns` | 2 | Clears all spell cooldowns of the target or yourself |
| `godmode [0\|1]` | 2 | Toggles damage immunity |
| `guildcreate <name>` | 0 | Creates a guild |

### Pets

| Command | Level | Description |
|---|---|---|
| `petadd <petEntry>` | 2 | Gives the selected player or yourself a stored pet |
| `petremove <petEntry>` | 2 | Removes a stored pet |
| `pettame` | 2 | Tames the target without a level check |
| `petmake` | 2 | Makes the target your temporary pet without a time limit |

The [pet guide](https://github.com/Kyoril/mmo/blob/develop/docs/pets.md) explains pet entries.

### World

| Command | Level | Description |
|---|---|---|
| `settime <HH:MM[:SS]> [transition seconds]` | 1 | Changes the time of day for the whole realm |
| `settime reset [transition seconds]` | 1 | Returns to the system time of the server |
| `cutscene <id>` | 2 | Plays a cutscene for yourself |
| `subsystem <name> on\|off` | 1 | Switches a realm feature on or off at run time |

### Realm operation

These commands exist in every build.

| Command | Level | Description |
|---|---|---|
| `shutdown <seconds \| m:ss \| h:mm:ss>` | 3 | Shuts the realm down after a countdown |
| `shutdown cancel` | 3 | Cancels the countdown |
| `shards` | 2 | Lists the running shards |
| `shardgoto <id or prefix>` | 2 | Moves you to a shard |

See [World shards](https://github.com/Kyoril/mmo/blob/develop/docs/world-shards.md) for the meaning of a shard.

## Chat commands

Players type these commands into the chat. Lua defines them in the [interface files](https://github.com/Kyoril/mmo-data/tree/master/Interface/GameUI), not in the console. If a command needs a name and you leave it out, it uses your target.

### Channels

| Command | Channel |
|---|---|
| `/s`, `/say` | Nearby players |
| `/y`, `/yell`, `/sh`, `/shout` | A wider area |
| `/p`, `/party` | Party |
| `/ra`, `/raid` | Raid |
| `/g`, `/gc`, `/gu`, `/guild` | Guild |
| `/w`, `/whisper`, `/t`, `/tell`, `/send` `<name> <text>` | One player |
| `/r`, `/reply` | The last player who whispered to you |
| `/e`, `/emote` | Free emote text |
| `/1`, `/2`, ... | Joined channel with this number |
| `/join`, `/channel`, `/chan` | Join a channel |
| `/leave`, `/chatleave` `<id>` | Leave a channel |
| `/chatlist`, `/chatwho` | List the joined channels |

### Party, guild and friends

| Command | Effect |
|---|---|
| `/i`, `/inv`, `/invite` | Invite to the party |
| `/u`, `/un`, `/kick`, `/uninvite` | Remove from the party |
| `/lootmethod`, `/lm` `<method>` | Set the loot method: `freeforall`, `roundrobin`, `masterloot` or `grouploot` |
| `/resetinstance`, `/resetinstances` | Reset instances |
| `/ginvite`, `/gremove`, `/gpromote`, `/gdemote`, `/gleader` | Manage guild members |
| `/gmotd` | Set the guild message of the day |
| `/gquit`, `/gdisband` | Leave or disband the guild |
| `/friendinvite`, `/finvite`, `/fi` | Add a friend |
| `/friendremove`, `/fremove`, `/fr` | Remove a friend |
| `/friendlist`, `/friends` | Open the friend list |
| `/trade`, `/tr` | Trade with a player |

### Character and interface

| Command | Effect |
|---|---|
| `/logout`, `/camp` | Return to the character selection |
| `/quit`, `/exit` | Close the game |
| `/time` | Show the time |
| `/played`, `/playtime` | Show the time played |
| `/random`, `/rnd`, `/rand` `[max]` or `[min] [max]` | Roll a number, 1 to 100 by default |
| `/emotes`, `/em` | Open the emote list |
| `/pose` | Cycle through the poses for standing, sitting or lying |
| `/wave`, `/bow`, `/dance`, ... | Play an emote |
| `/sort` | Sort the inventory |
| `/professions`, `/craft`, `/crafting` | Open the professions window |
| `/dm`, `/dps`, `/damagemeter` | Damage meter |
| `/help`, `/commands` | List the most important chat commands |

### Add a chat command

Define a handler and at least one alias in Lua. The handler receives the text after the command.

```lua
SLASH_HELLOFRAME1 = "/helloframe";
SlashCmdList["HELLOFRAME"] = function(msg)
	HelloFrame_Toggle();
end
```

## Add a console command

Register the command in C++ and unregister it when its owner goes away:

```cpp
Console::RegisterCommand("example", [this](const std::string& cmd, const std::string& args)
{
	RunExample(args);
}, ConsoleCommandCategory::Debug, "Runs the example. Usage: example <text>");

Console::UnregisterCommand("example");
```

Categories are `Default`, `Graphics`, `Debug`, `Game`, `Gm` and `Sound`. If a name exists already, the first registration stays.

A command that changes the game world must send a request to the server, and the server must check the permission. Never rely on the client for this. New opcodes also need a [protocol version](Network-Protocol) change.

## See also

- [Console Variables](Console-Variables)
- [Input Bindings](Input-Bindings)
- [Running a Local Server](Running-a-Local-Server)
- [Login Server HTTP API](Login-Server-HTTP-API)
- [UI Lua API](UI-Lua-API)
