# MMO Client Console Commands

This document lists all console commands available in the MMO client, organized by category. Some commands are only available when developer commands are enabled (`MMO_WITH_DEV_COMMANDS` preprocessor flag).

## Default Commands

| Command | Parameters | Description |
|---------|------------|-------------|
| `ver` | None | Displays the client version. |
| `run` | `<filename>` | Executes a console script file (used for config files). |
| `quit` | None | Shuts down the game client immediately. |
| `list` | None | Shows all available console commands. |
| `clear` | None | Clears the console text. |
| `set` | `<cvar_name> <value>` | Sets a console variable to a given value. |
| `reset` | `<cvar_name>` | Resets a console variable to its default value. |
| `unset` | `<cvar_name>` | Removes a console variable. |
| `cvarlist` | None | Lists all registered console variables. |
| `saveconfig` | None | Saves all console variables into a config file. |

## Debugging Commands

| Command | Parameters | Description |
|---------|------------|-------------|
| `ToggleAxis` | None | Toggles visibility of the axis display. |
| `ToggleGrid` | None | Toggles visibility of the world grid display. |
| `ToggleWire` | None | Toggles wireframe render mode. |
| `ToggleCullingFreeze` | None | Toggles culling (freezes rendering in place). |
| `reload` | None | Reloads the user interface. |

## Game Commands

| Command | Parameters | Description |
|---------|------------|-------------|
| `bind` | `<key_name> <command>` | Binds an input action to a key. |
| `login` | `<username> <password>` | Connects to the login server and attempts to log in. |

## Game Master Commands

These commands are available when `MMO_WITH_DEV_COMMANDS` is defined:

| Command | Parameters | Description |
|---------|------------|-------------|
| `followme` | None | Makes the selected creature follow you. |
| `faceme` | None | Makes the selected creature face towards you. |
| `level` | `[<levels>]` | Increases the target's level. Default is 1 level. |
| `money` | `<amount>` | Increases the target's money. |
| `createmonster` | `<entry>` | Creates a monster with the specified entry ID. |
| `destroymonster` | `[<guid>]` | Destroys the selected monster or a monster with the given GUID. |
| `additem` | `<item_id> [<count>]` | Adds an item to your inventory. Default count is 1. |
| `worldport` | `<mapid> <x> <y> <z>` | Teleports you to the specified coordinates on the given map. |
| `speed` | `<value>` | Changes your movement speed. |
| `summon` | `<playername>` | Summons the specified player to your location. |
| `port` | `<playername>` | Teleports you to the specified player's location. |
| `guildcreate` | `<guild_name>` | Creates a new guild with yourself as the leader. |

## Console Variables

In addition to commands, the system also uses console variables (CVars) that control various aspects of the game:

### Graphics CVars
- `gxApi` - Which graphics API should be used
- `gxResolution` - The resolution of the primary output window (default: 1280x720)
- `gxWindow` - Whether the application will run in windowed mode (default: 1)
- `gxVSync` - Whether the application will run with vsync enabled (default: 1)
- `perf` - Toggles whether performance counters are visible (default: 0)

### Game Settings CVars
- `dataPath` - The path of the client data directory
- `lastRealm` - ID of the last realm connected to (default: -1)
- `locale` - The locale of the game client (default: enUS)
- `realmlist` - Server address for the realm list (default: "mmo-dev.net")

### Debug CVars
- `DebugTargetPath` - Debug setting for path display
- `RenderShadows` - Determines whether shadows should be rendered (default: 1)
- `ShadowDepthBias` - Shadow depth bias setting (default: 50)
- `ShadowSlopeBias` - Shadow slope bias setting (default: 0.25)
- `ShadowClampBias` - Shadow clamp bias setting (default: 0.005)

## Notes

1. Console commands can be executed by pressing the tilde (~) or backslash (\) key to open the console.
2. Commands are executed by typing the command name followed by any required parameters.
3. Console variables can be viewed with `cvarlist` and modified with the `set` command.
4. Developer commands are only available when the `MMO_WITH_DEV_COMMANDS` preprocessor flag is defined.

Commands are registered in the system with `Console::RegisterCommand()`, which takes the command name, handler function, category, and help text.