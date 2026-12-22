This page explains how keys and mouse buttons are mapped to game actions, which defaults the client ships, and how to add an action. It is for players who edit bindings by hand and for developers who add new ones.

## How it works

A *binding* is a named action, for example `JUMP`. A *key assignment* connects one key or key combination to one action. Both parts are separate:

- [`Interface/Bindings.xml`](https://github.com/Kyoril/mmo-data/blob/master/Interface/Bindings.xml) defines the actions and their Lua code.
- `Config/DefaultBindings.cfg` assigns the default keys.
- `Config/Bindings.cfg` stores the player's own assignments.

```mermaid
flowchart LR
    Xml["Bindings.xml<br/>actions"] --> Set["Bindings"]
    Lua["RegisterBinding()<br/>runtime actions"] --> Set
    Def["DefaultBindings.cfg"] --> Set
    User["Bindings.cfg"] --> Set
    Input["Key or mouse button"] --> Set
    Set --> Script["Lua handler<br/>function(key, keystate)"]
    Options["Options dialog"] -->|"SaveBindings()"| User
```

Bindings work in the game world only. The login screens do not use them. The class is [`Bindings`](https://github.com/Kyoril/mmo/blob/develop/src/mmo_client/ui/binding.h).

### Load order

The client loads bindings when the character enters the world:

1. Actions from `Interface/Bindings.xml`.
2. Actions that interface modules registered with `RegisterBinding`.
3. Key assignments from `Config/DefaultBindings.cfg`.
4. Key assignments from `Config/Bindings.cfg`, if the file exists. They override the defaults.
5. Default keys of runtime actions, but only where the key is free and the action has no key yet.

## Change a key

### In the game

1. Open the game menu and choose the options.
2. Open the key bindings page.
3. Select a slot of an action and press the new key or key combination.
4. Confirm with **Okay**. **Cancel** restores the previous assignments.

![Options dialog of the client](images/ui-options.jpg)
*The options dialog on the login screen. In the game, it also has a page for key bindings.*

An action can have several keys. The dialog shows two of them. A key has one action at most.

**Okay** writes the assignments to `Config/Bindings.cfg` in the client's working directory. The file is local to the machine and not stored with the account.

### In the console

`bind <key> <action>` assigns a key for the current stay in the world. **Okay** in the key bindings page also saves it:

```text
bind F7 TOGGLEWORLDMAP
bind CTRL-T TARGETNEARESTENEMY
```

The command exists in the game world only. It reports an error if the action is unknown.

> [!NOTE]
> `Bindings.cfg` lists assignments, not removals. If you only remove a default key, the default applies again after the next start. Assign the key to another action to replace it permanently.

## Key names

| Group | Names |
|---|---|
| Letters and digits | `A` to `Z`, `0` to `9` |
| Function keys | `F1` to `F24` |
| Numpad | `NUM-0` to `NUM-9`, `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE` |
| Main keyboard | `MINUS`, `PLUS` |
| Navigation | `LEFT`, `RIGHT`, `UP`, `DOWN`, `PAGEUP`, `PAGEDOWN`, `HOME`, `END` |
| Editing | `SPACE`, `ENTER`, `ESCAPE`, `BACKSPACE`, `TAB`, `INSERT`, `DEL` |
| Other | `PRINTSCREEN`, `SCROLLLOCK`, `PAUSE` |
| Mouse | `LMB`, `RMB`, `MMB` |
| Modifiers | `ALT`, `CTRL` and `SHIFT` as prefixes; `CONTROL` and `SHIFT` as keys of their own |

Prefixes always use the order `ALT-CTRL-SHIFT-`, for example `CTRL-SHIFT-F`. If a combination has no assignment, the client uses the assignment of the plain key.

If you bind a modifier key itself to an action, it no longer forms combinations.

## Default keys

### Movement

| Key | Action | Effect |
|---|---|---|
| `W`, `UP` | `MOVEFORWARD` | Move forward |
| `S`, `DOWN` | `MOVEBACKWARD` | Move backward |
| `A`, `LEFT` | `TURNLEFT` | Turn left |
| `D`, `RIGHT` | `TURNRIGHT` | Turn right |
| `Q` | `STRAFELEFT` | Strafe left |
| `E` | `STRAFERIGHT` | Strafe right |
| `SPACE`, `NUM-0` | `JUMP` | Jump |
| `R` | `TOGGLEAUTORUN` | Toggle autorun |
| `DIVIDE` | `TOGGLEWALKRUN` | Toggle walking and running |

### Action bar

| Key | Action | Effect |
|---|---|---|
| `1` to `9`, `0` | `ACTIONBUTTON1` to `ACTIONBUTTON10` | Use action buttons 1 to 10 |
| `MINUS`, `PLUS` | `ACTIONBUTTON11`, `ACTIONBUTTON12` | Use action buttons 11 and 12 |
| `CTRL-1` to `CTRL-0` | `ACTIONBUTTON13` to `ACTIONBUTTON22` | Use action buttons 13 to 22 |
| `CTRL-MINUS`, `CTRL-PLUS` | `ACTIONBUTTON23`, `ACTIONBUTTON24` | Use action buttons 23 and 24 |
| `SHIFT-1`, `SHIFT-2` | `ACTIONBARPAGE1`, `ACTIONBARPAGE2` | Switch the action bar page |

### Targeting

| Key | Action | Effect |
|---|---|---|
| `TAB` | `TARGETNEARESTENEMY` | Target the nearest enemy |
| `F1` | `TARGETSELF` | Target yourself |
| `F2` to `F5` | `TARGETPARTYMEMBER1` to `TARGETPARTYMEMBER4` | Target a party member |

### Interface

| Key | Action | Effect |
|---|---|---|
| `ESCAPE` | `TOGGLEGAMEMENU` | Close windows or open the game menu |
| `C` | `TOGGLECHARACTERWINDOW` | Character window |
| `P` | `TOGGLESPELLBOOK` | Spell book |
| `K` | `TOGGLEPROFESSIONS` | Professions |
| `I` | `TOGGLEINVENTORY` | Inventory |
| `L` | `TOGGLEQUESTLOG` | Quest log |
| `N` | `TOGGLETALENTS` | Talents |
| `G` | `TOGGLEGUILD` | Guild |
| `O` | `TOGGLEFRIENDS` | Friends |
| `M` | `TOGGLEWORLDMAP` | World map |
| `SHIFT-M` | `TOGGLEMINIMAP` | Minimap |
| `ADD`, `SUBTRACT` | `MINIMAPZOOMIN`, `MINIMAPZOOMOUT` | Zoom the minimap |
| `V` | `TOGGLENAMEPLATES` | Enemy nameplates |
| `Y` | `PING` | Place a ping marker at your location for the party |
| `ENTER` | `OPENCHAT` | Open the chat input |
| `PAGEUP`, `PAGEDOWN` | `CHATPAGEUP`, `CHATPAGEDOWN` | Scroll the chat |
| `F6` | Registered by the bug reporter module | Open the bug report window |

`DASH`, `CHATBOTTOM` and `ACTIONBARPAGE2HOLD` have no default key. You can assign one in the options.

## Add an action

### Prerequisites

- A checkout with the `data/client` submodule, see [Getting Started](Getting-Started).
- A Lua function that performs the action, see [Frame UI](Frame-UI).

### In Bindings.xml

1. Add a `Binding` element to `Interface/Bindings.xml`. Its text is Lua code that returns a function.

   ```xml
   <Binding name="TOGGLEHELLO" description="Toggle the hello window." category="INTERFACE">
       return function(key, keystate)
           if keystate == "DOWN" then
               HelloFrame_Toggle();
           end
       end
   </Binding>
   ```

2. Add a default key to `Config/DefaultBindings.cfg`:

   ```text
   bind H TOGGLEHELLO
   ```

3. Add the display name to `Localization.txt` of every locale. The key is `BINDING_` followed by the action name:

   ```text
   (key = "BINDING_TOGGLEHELLO", string = "Toggle hello window")
   ```

| Attribute | Meaning |
|---|---|
| `name` | Unique action name. If a name appears twice, the first one wins |
| `description` | Shown when no localized name exists |
| `category` | Group in the options dialog. Existing groups: `MOVEMENT`, `CHAT`, `INTERFACE`, `ACTIONBAR`, `TARGET`. The heading uses the string `KEYBINDING_CAT_<CATEGORY>` |

The handler receives the key name and one of these states:

| `keystate` | Raised |
|---|---|
| `DOWN` | Once when the key goes down |
| `REPEAT` | Repeatedly while the key is held |
| `UP` | When the key is released |

React to `DOWN` for one-time actions, and to `DOWN` and `UP` for actions that last while the key is held.

### From Lua

An optional interface module can register its action at load time. The action then disappears together with the module.

```lua
RegisterBinding("TOGGLEHELLO", "Toggle the hello window.", "INTERFACE", function(key, keystate)
	if (keystate == "DOWN") then
		HelloFrame_Toggle();
	end
end, "H");
```

The last argument is the default key.

### Check the result

1. Enter the world and press the key.
2. Open the key bindings page and check that the action appears in its category.
3. Look for errors in the [console](Console-Commands) or in `Logs/Client.log`.

## Lua functions

| Function | Purpose |
|---|---|
| `GetKeyBindings()` | Returns the actions |
| `GetKeysForBinding(name)` | Returns the keys of an action |
| `GetBindingForKey(key)` | Returns the action of a key |
| `SetBinding(key, name)` | Assigns a key and returns the action it had before |
| `UnbindKey(key)` | Removes the assignment of a key |
| `RegisterBinding(name, description, category, handler, defaultKey)` | Registers an action |
| `SaveBindings()` | Writes `Config/Bindings.cfg` |
| `StartKeyCapture(callback)`, `StopKeyCapture()` | Captures the next key press, used by the options dialog |

## See also

- [Console Commands](Console-Commands)
- [Frame UI](Frame-UI)
- [UI Lua API](UI-Lua-API)
- [Client Architecture](Client-Architecture)
