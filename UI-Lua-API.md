This page lists every function, class and method that the game client exposes to the Lua scripts of its interface. It is for contributors who write or change UI scripts under `data/client/Interface`. For the events that tell a script when to refresh, see [UI Events](UI-Events). For the XML side, see [Frame UI](Frame-UI).

Server scripts use a different API. See [Server Scripting](Server-Scripting).

## Contents

**Basics**

- [Conventions](#conventions)
- [Access frames from Lua](#access-frames-from-lua)
- [Localized text](#localized-text)
- [Unit names](#unit-names)
- [Example: a target health line](#example-a-target-health-line)

**Frames**

- [Frame classes](#frame-classes)
- [Frame script handlers](#frame-script-handlers)

**Data classes**

- [Units and auras](#units-and-auras)
- [Items and spells](#items-and-spells)

**Functions**

- [System, input and settings](#system-input-and-settings)
- [Key bindings](#key-bindings)
- [Login, realm and character screens](#login-realm-and-character-screens)
- [Units, attributes and progress](#units-attributes-and-progress)
- [Movement and targeting](#movement-and-targeting)
- [Mouse-over objects](#mouse-over-objects)
- [Spells, cooldowns and action bar](#spells-cooldowns-and-action-bar)
- [Talents](#talents)
- [Professions](#professions)
- [Inventory, bank and cursor](#inventory-bank-and-cursor)
- [Loot](#loot)
- [Vendor and trainer](#vendor-and-trainer)
- [Trade](#trade)
- [Mail](#mail)
- [Quests and gossip](#quests-and-gossip)
- [Chat, channels and emotes](#chat-channels-and-emotes)
- [Party](#party)
- [Friends](#friends)
- [Guild](#guild)
- [Pets](#pets)
- [World, map and minimap](#world-map-and-minimap)
- [Cutscenes](#cutscenes)
- [Bug reports and subsystems](#bug-reports-and-subsystems)

## Conventions

The client binds C++ to Lua with luabind. The login and character screens (the *glue* screens, `GlueUI`) and the in-game interface (`GameUI`) use the same registrations.

| Topic | Rule |
|---|---|
| Availability | Each section says where its functions return useful data: *glue*, *game* or *both*. Unless noted, a function also exists on the other screens but returns an empty default there. |
| Arguments | Every parameter is required. luabind matches the exact argument count and types, and default values of the C++ code do not carry over. Pass `nil` only where the tables allow it. |
| Several return values | `a, b` in the Returns column means that the function returns more than one value. |
| `T or nil` | The function returns `nil` when there is no such object. Check before you use it. |
| Indices | The API mixes 0-based and 1-based indices. The tables name the base of every index. |
| Money | Amounts are plain numbers in the smallest unit, copper. |
| Time | Milliseconds unless the table says seconds. |
| Object ids (GUIDs) | A GUID is a 64-bit value that a Lua number cannot always represent exactly. Use the string variants, such as `GetGuidString`, to store or compare one. |
| Dash | `-` in the Returns column means no return value. |

The standard Lua libraries are loaded. Errors in handlers do not stop the client. They are written to the log.

## Access frames from Lua

Every named frame becomes a global variable with the name of the frame when it is created. `PlayerHealthBar:SetProgress(0.5)` works in every script that runs after the frame exists. Frame names must therefore be unique.

You reach a frame in one of these ways:

| Way | Use |
|---|---|
| `PlayerHealthBar` | The global of the frame |
| `getglobal("ActionButton" .. i)` | A frame whose name is built at run time |
| `this` or `self` | The first argument of each handler |
| `frame:GetChild(index)`, `frame:GetParent()` | Relative access, useful in templates and clones |

Scripts are loaded with `<Script file="MyFrame.lua" />` in a layout file. Handlers inside `<Scripts>` are chunks that **return** a function:

```xml
<Scripts>
	<OnLoad>
		return function(self)
			PlayerFrame_OnLoad(self);
		end
	</OnLoad>
</Scripts>
```

> [!WARNING]
> Do not store your own fields on a frame (`self.count = 1`). A handler call can receive a new Lua wrapper for the same frame, and the field is lost. Keep state in a local table of the script, or use the frame properties `userData` and `id`.

## Localized text

UI scripts and layouts contain no visible text. They contain keys, and `Localization.txt` of each locale under `data/client/Locales` maps a key to its text.

| Place | How the key is resolved |
|---|---|
| `Text` property in XML | Automatically, when the layout is loaded |
| Lua | `Localize("KEY")` |
| Lua, global | Each key is also exported as a global string variable when the interface starts |

`Localize` returns the key itself when the current locale has no such entry. `SetText` shows a string as it is, so call `Localize` first. Add a new key to every locale.

```lua
ChatFrame:AddMessage(string.format(Localize("CHANNEL_NOTIFY_LEFT"), channelName), 1.0, 1.0, 0.0);
```

## Unit names

Functions that take a `unit` accept one of these strings.

| Unit name | Meaning | `GetUnit` | `Unit…` functions, `GetInventorySlotItem` |
|---|---|---|---|
| `"player"` | Your own character | yes | yes |
| `"target"` | The selected target | yes | yes |
| `"pet"` | Your active pet | yes | yes |
| `"mouseover"` | The unit under the mouse cursor | yes | no |
| `"party1"` to `"party4"` | A party member, without yourself | yes | no |

`GetUnit` serves party members who are out of sight from the party data that the server sends. Such a handle knows the name, health, power and level, but not equipment or attributes. For any other string `GetUnit` returns `nil`.

`UnitVigor` and `UnitVigorMax` have values for your own character only.

## Example: a target health line

This example shows the name and health of the current target. Put both files into `data/client/Interface/GameUI` and add `TargetHealthLine.xml` to `GameUI.toc` after `GameParent.xml`.

`TargetHealthLine.xml`:

```xml
<?xml version="1.0" ?>
<UiLayout>
	<Script file="TargetHealthLine.lua" />

	<Frame name="TargetHealthLine" inherits="TextSmall" parent="GameParent">
		<Property name="MousePassThrough" value="true" />
		<Property name="Visible" value="false" />

		<Area>
			<Size><AbsDimension x="800" y="64" /></Size>
			<Anchor point="H_CENTER" />
			<Anchor point="TOP" offset="200" />
		</Area>

		<Scripts>
			<OnLoad>
				return function(self)
					TargetHealthLine_OnLoad(self);
				end
			</OnLoad>
		</Scripts>
	</Frame>
</UiLayout>
```

`TargetHealthLine.lua`:

```lua
function TargetHealthLine_Refresh(self)
	local target = GetUnit("target");
	if target == nil then
		self:Hide();
		return;
	end

	-- TARGET_HEALTH_LINE = "%s: %d / %d" in every Localization.txt
	self:SetText(string.format(Localize("TARGET_HEALTH_LINE"),
		target:GetName(), target:GetHealth(), target:GetMaxHealth()));
	self:Show();
end

function TargetHealthLine_OnLoad(self)
	self:RegisterEvent("PLAYER_TARGET_CHANGED", TargetHealthLine_Refresh);
	self:RegisterEvent("UNIT_HEALTH_UPDATED", function(self, unit)
		if unit == "target" then
			TargetHealthLine_Refresh(self);
		end
	end);
end
```

> [!TIP]
> The `ui_test` tool renders the interface without the game client and reloads it when a file changes. See [tools/ui_test](https://github.com/Kyoril/mmo/tree/develop/tools/ui_test).

## Frame classes

Availability: both. A frame created with a `type` in XML has the matching class in Lua. Frame types without a class of their own, such as `Minimap`, `WorldMap`, `CharacterPreview` and line frames, appear as `Frame`.

```mermaid
classDiagram
    Frame <|-- Button
    Button <|-- Thumb
    Frame <|-- TextField
    Frame <|-- ProgressBar
    ProgressBar <|-- MaterialProgressBar
    Frame <|-- ScrollBar
    Frame <|-- ScrollingMessageFrame
    Frame <|-- ComboBox
    Frame <|-- CooldownFrame
    Frame <|-- ModelFrame
    ModelFrame <|-- UnitModelFrame
```

### Class Frame

The base class of all frames. Sizes and offsets are in units of the native UI resolution of 3840 x 2160. The client scales them to the window.

**Text and state**

| Method | Returns | Description |
|---|---|---|
| `SetText(text: string)` | - | Sets the text. The string is not localized. |
| `SetTruncatedText(text: string)` | - | Sets the text on one line and shortens it with `...` when it does not fit. |
| `GetText()` | string | The current text. |
| `Show()` | - | Makes the frame visible. |
| `Hide()` | - | Hides the frame and its children. |
| `IsVisible()` | boolean | `true` when the frame and all its parents are visible. |
| `SetEnabled(enabled: boolean)` | - | Enables or disables the frame. |
| `Enable()` | - | Enables the frame. |
| `Disable()` | - | Disables the frame. |
| `IsEnabled(localOnly: boolean)` | boolean | Whether the frame is enabled. `true` ignores the state of the parents. |
| `SetOpacity(opacity: number)` | - | Sets the opacity, 0 to 1. |
| `GetOpacity(inherit: boolean)` | number | The opacity. `true` includes the opacity of the parents. |
| `GetName()` | string | The name of the frame. |
| `IsHovered()` | boolean | Whether the mouse is over this frame. |
| `IsMouseClickTarget()` | boolean | Whether a click at the current mouse position would go to this frame. |

**Tree**

| Method | Returns | Description |
|---|---|---|
| `AddChild(frame: Frame)` | - | Adds a child and runs its `OnLoad`. |
| `RemoveAllChildren()` | - | Removes all children. |
| `GetChildCount()` | number | The number of direct children. |
| `GetChild(index: number)` | Frame or nil | A direct child, 0-based. |
| `GetParent()` | Frame or nil | The parent frame. |
| `Clone()` | Frame | A copy with visuals, properties, handlers and children. It gets a generated unique name and has no parent. Add it with `AddChild`. |
| `CopyVisuals(other: Frame)` | - | Replaces the imagery of `other` with the imagery of this frame. Nothing else is copied. |

**Position and size**

| Method | Returns | Description |
|---|---|---|
| `SetAnchor(point: number, relativePoint: number, relativeTo: Frame or nil, offset: number)` | - | Attaches one edge to an edge of `relativeTo`, or of the parent for `nil`. The points are `AnchorPoint` values. |
| `ClearAnchor(point: number)` | - | Removes one anchor. |
| `ClearAnchors()` | - | Removes all anchors. |
| `SetSize(width: number, height: number)` | - | Sets both dimensions. |
| `SetWidth(width: number)` | - | Sets the width. |
| `SetHeight(height: number)` | - | Sets the height. |
| `GetWidth()` | number | The width that was set. When anchors on both sides define the width, the result is in screen pixels. |
| `GetHeight()` | number | The height that was set. When anchors on both sides define the height, the result is in screen pixels. |
| `GetX()` | number | Absolute left edge in screen pixels. |
| `GetY()` | number | Absolute top edge in screen pixels. |
| `GetRect()` | Rect | The absolute rectangle in screen pixels. |
| `GetTextWidth()` | number | The width of the text, without UI scale. |
| `GetTextHeight()` | number | The height of the wrapped text. |
| `BringToFront()` | - | Moves the frame above its siblings of the same frame level. |
| `SendToBack()` | - | Moves the frame below its siblings of the same frame level. |
| `SetFrameLevel(level: number)` | - | Sets the frame level. Higher levels are drawn on top. |
| `GetFrameLevel()` | number | The frame level. |

**Input, properties and events**

| Method | Returns | Description |
|---|---|---|
| `CaptureInput()` | - | Gives the frame the keyboard input. The frame must be enabled, focusable and visible. |
| `HasInputCaptured()` | boolean | Whether the frame has the keyboard input. |
| `ReleaseInput()` | - | Gives up the keyboard input. |
| `SetProperty(name: string, value: string)` | - | Sets a property as in XML. Does nothing when the frame has no such property. |
| `GetProperty(name: string)` | string or nil | The value of a property, or `nil` when the frame has no such property. |
| `RegisterEvent(event: string, handler: function)` | - | Registers a handler for a client event. A second call for the same event replaces the handler. See [UI Events](UI-Events). |
| `SetOnEnterHandler(handler: function)` | - | Sets the `OnEnter` handler. |
| `SetOnLeaveHandler(handler: function)` | - | Sets the `OnLeave` handler. |
| `SetOnTextChangedHandler(handler: function)` | - | Sets the `OnTextChanged` handler. |
| `SetOnDragHandler(handler: function)` | - | Sets the `OnDrag` handler and enables dragging. |
| `SetOnDropHandler(handler: function)` | - | Sets the `OnDrop` handler. |
| `SetOnMouseDownHandler(handler: function)` | - | Sets the `OnMouseDown` handler. |
| `SetOnMouseUpHandler(handler: function)` | - | Sets the `OnMouseUp` handler. |
| `SetOnMouseMoveHandler(handler: function)` | - | Sets the `OnMouseMove` handler. |
| `SetOnMouseWheelHandler(handler: function)` | - | Sets the `OnMouseWheel` handler. |

**Animations**

| Method | Returns | Description |
|---|---|---|
| `PlayAnimation(name: string)` | - | Plays an animation that the layout defines. An unknown name is logged. |
| `StopAnimation(name: string)` | - | Stops an animation. |
| `HasAnimation(name: string)` | boolean | Whether the frame defines the animation. |
| `IsAnimationPlaying(name: string)` | boolean | Whether the animation is playing. |
| `GetAnimation(name: string)` | FrameAnimation or nil | The animation object. |

**Fields**

| Field | Type | Description |
|---|---|---|
| `userData` | any | A free slot for one value of your script. |
| `id` | number | A free number. XML sets it with the `id` attribute. |

Two frame variables compare equal with `==` when they refer to the same frame.

These properties exist on every frame. Their names are case-insensitive: `Text`, `Font`, `Color`, `Visible`, `Enabled`, `Focusable`, `Clickable`, `MousePassThrough`, `ClippedByParent`, `VisibleWhileUiHidden`, `DragEnabled`, `DropEnabled`. Colours are strings in the form `AARRGGBB`.

### Class FrameAnimation

| Method | Returns | Description |
|---|---|---|
| `GetName()` | string | The name of the animation. |
| `GetDuration()` | number | The length in seconds. |
| `GetCurrentTime()` | number | The current position in seconds. |
| `IsLooping()` | boolean | Whether the animation repeats. |
| `IsPlaying()` | boolean | Whether it is playing. |
| `SetOnStart(handler: function)` | - | Called with the animation when it starts. |
| `SetOnFinish(handler: function)` | - | Called when an animation that does not loop reaches its end. |
| `SetOnStop(handler: function)` | - | Called when it is stopped. |
| `SetOnLoop(handler: function)` | - | Called each time it repeats. |

### Class Button

| Method | Returns | Description |
|---|---|---|
| `SetClickedHandler(handler: function)` | - | Sets the click handler, called as `handler(self, buttonName)`. |
| `IsCheckable()` | boolean | Whether a left click toggles the button. |
| `SetCheckable(checkable: boolean)` | - | Makes the button a toggle button. The state changes before the click handler runs. |
| `IsChecked()` | boolean | The toggle state. |
| `SetChecked(checked: boolean)` | - | Sets the toggle state. |
| `GetButtonState()` | number | A `ButtonState` value. |
| `SetButtonState(state: number)` | - | Sets the visual state. |

### Class Thumb

The movable part of a scroll bar. It has the methods of `Button` and none of its own.

### Class TextField

| Method | Returns | Description |
|---|---|---|
| `SetAcceptsTab(accept: boolean)` | - | Whether the Tab key is typed into the field. |
| `AcceptsTab()` | boolean | The current setting. |
| `SetTextMasked(masked: boolean)` | - | Hides the characters, for passwords. |
| `SetTextAreaOffset(offset: Rect)` | - | Sets the inner margins of the text area. |
| `GetTextAreaOffset()` | Rect | The inner margins. |

### Class ProgressBar

| Method | Returns | Description |
|---|---|---|
| `SetProgress(progress: number)` | - | Sets the value, 0 to 1. The bar moves smoothly when its `SmoothSpeed` property is above 0. |
| `SetProgressInstant(progress: number)` | - | Sets the value without animation. |
| `GetProgress()` | number | The value that was set last. |

### Class MaterialProgressBar

A progress bar whose fill is drawn with a material (`FillMaterial` and `FillMaterialTint` properties). In the game client, frames of type `ProgressBar` are of this class. It has the methods of `ProgressBar` and none of its own.

### Class ScrollBar

| Method | Returns | Description |
|---|---|---|
| `SetMinimum(value: number)` | - | Sets the lowest value. |
| `GetMinimum()` | number | The lowest value. |
| `SetMaximum(value: number)` | - | Sets the highest value. |
| `GetMaximum()` | number | The highest value. |
| `SetValue(value: number)` | - | Sets the value within the limits and calls the change handler. |
| `GetValue()` | number | The current value. |
| `SetStep(step: number)` | - | Sets the distance of one scroll step. Must be above 0. |
| `GetStep()` | number | The step. |
| `SetOnValueChangedHandler(handler: function)` | - | Called as `handler(self, value)`. |

### Class ScrollingMessageFrame

| Method | Returns | Description |
|---|---|---|
| `AddMessage(text: string, r: number, g: number, b: number)` | - | Appends a message with a colour, each part 0 to 1, and scrolls to the end. Old messages are dropped. |
| `Clear()` | - | Removes all messages. |
| `ScrollUp()` | - | Scrolls up by one line. |
| `ScrollDown()` | - | Scrolls down by one line. |
| `ScrollToTop()` | - | Scrolls to the oldest message. |
| `ScrollToBottom()` | - | Scrolls to the newest message. |
| `IsAtTop()` | boolean | Whether the oldest message is in view. |
| `IsAtBottom()` | boolean | Whether the newest message is in view. |

### Class ComboBox

Item indices are 1-based.

| Method | Returns | Description |
|---|---|---|
| `AddItem(text: string, userData: string)` | - | Adds an entry with a hidden string value. |
| `ClearItems()` | - | Removes all entries. |
| `GetItemCount()` | number | The number of entries. |
| `GetItemText(index: number)` | string | The text of an entry. |
| `GetItemUserData(index: number)` | string | The hidden value of an entry. |
| `SetItemColor(index: number, color: string)` | - | Sets the text colour of an entry, `AARRGGBB`. |
| `GetSelectedIndex()` | number | The selected entry, or -1 when nothing was selected yet. |
| `SetSelectedIndex(index: number)` | - | Selects an entry and calls the selection handler. 0 selects nothing. |
| `GetSelectedText()` | string | The text of the selected entry. |
| `GetSelectedUserData()` | string | The hidden value of the selected entry. |
| `Open()` | - | Opens the list. |
| `Close()` | - | Closes the list. |
| `Toggle()` | - | Opens or closes the list. |
| `IsOpen()` | boolean | Whether the list is open. |
| `SetMaxDropHeight(height: number)` | - | Sets the maximum height of the list. Longer lists scroll. |
| `GetMaxDropHeight()` | number | The maximum height. |
| `SetPopupFrame(frame: Frame)` | - | Sets the frame that is used as the list. |
| `SetOnClickedHandler(handler: function)` | - | Called as `handler(self)` when the box is clicked. |
| `SetOnSelectionChanged(handler: function)` | - | Called as `handler(self, index, text, userData)`. |
| `SetOnDismissHandler(handler: function)` | - | Called as `handler(self)` when the list closes because of a selection or a click outside. |

### Class CooldownFrame

| Method | Returns | Description |
|---|---|---|
| `SetProgress(progress: number)` | - | Sets the overlay: 0 means the cooldown has started, 1 means ready. |
| `GetProgress()` | number | The current value. |

### Class ModelFrame

Shows a 3D model.

| Method | Returns | Description |
|---|---|---|
| `SetModelFile(file: string)` | - | Loads a mesh file. |
| `Yaw(degrees: number)` | - | Turns the model by an angle. |
| `GetYaw()` | number | The current angle in degrees. |
| `ResetYaw()` | - | Sets the angle to 0. |
| `SetZoom(zoom: number)` | - | Sets the camera distance. |
| `GetZoom()` | number | The camera distance. |
| `SetAutoRender(enabled: boolean)` | - | With `false`, the model is only drawn again after `InvalidateModel`. |
| `InvalidateModel()` | - | Requests a new drawing of the model. |

### Class UnitModelFrame

| Method | Returns | Description |
|---|---|---|
| `SetUnit(unit: string)` | - | Shows a unit with its customization and equipment. The frame follows equipment changes. See [Unit names](#unit-names). |

### Class Point

Create one with `Point()`, `Point(x, y)` or `Point(otherPoint)`. Points can be compared with `==`.

| Field | Type | Description |
|---|---|---|
| `x` | number | Horizontal value |
| `y` | number | Vertical value |

### Class Rect

Create one with `Rect()` or `Rect(left, top, right, bottom)`.

| Field | Type | Description |
|---|---|---|
| `left` | number | Left edge |
| `top` | number | Top edge |
| `right` | number | Right edge |
| `bottom` | number | Bottom edge |

### Constants

| Table | Values |
|---|---|
| `AnchorPoint` | `NONE`, `TOP`, `RIGHT`, `BOTTOM`, `LEFT`, `H_CENTER`, `V_CENTER` |
| `ButtonState` | `NORMAL`, `HOVERED`, `PUSHED` |

## Frame script handlers

These elements are allowed inside `<Scripts>`. `this` is always the frame.

| Element | Arguments | When it runs |
|---|---|---|
| `OnLoad` | `this` | After the frame was loaded. It can run again when a frame is added with `AddChild`, so it must be safe to repeat. |
| `OnUpdate` | `this, elapsed` | Every frame while visible. `elapsed` is in seconds. |
| `OnShow` | `this` | The frame becomes visible. |
| `OnHide` | `this` | The frame becomes hidden. |
| `OnEnter` | `this` | The mouse enters the frame. |
| `OnLeave` | `this` | The mouse leaves the frame. |
| `OnClick` | `this, button` | A click. `button` is `"LEFT"`, `"RIGHT"`, `"MIDDLE"`, `"BUTTON4"` or `"BUTTON5"`. Return `false` to pass the click on. |
| `OnMouseDown` | `this, buttonFlag` | A mouse button is pressed: 1 left, 2 right, 4 middle, 8 and 16 the side buttons. The return value says whether the event was used. |
| `OnDrag` | `this, button, position` | The mouse is dragged. `position` is the `Point` where the drag started. |
| `OnDrop` | `this, button, position` | Something is dropped on this frame. Needs the `DropEnabled` property. |
| `OnTextChanged` | `this` | The text changes. |
| `OnTabPressed` | `this` | Tab, while the frame has the keyboard input. |
| `OnEnterPressed` | `this` | Enter, while the frame has the keyboard input. |
| `OnSpacePressed` | `this` | Space, while the frame has the keyboard input. |
| `OnEscapePressed` | `this` | Escape, while the frame has the keyboard input. |

Three handlers can only be set from Lua, with the `Set…Handler` methods of the frame:

| Handler | Arguments |
|---|---|
| Mouse up | `this, buttonFlag` |
| Mouse move | `this, x, y, deltaX, deltaY` |
| Mouse wheel | `this, delta`, positive when the wheel moves up |

## Units and auras

Availability: game.

### Class UnitHandle

`GetUnit(unit)` returns a unit handle. A handle can outlive its unit. Its methods then return 0, `nil` or `false`, so request a new handle in each refresh instead of storing one. Handles compare equal with `==` when they refer to the same unit.

**Identity**

| Method | Returns | Description |
|---|---|---|
| `GetName()` | string | The name. |
| `GetSubtitle()` | string | The title of an NPC in angle brackets, or an empty string. |
| `GetType()` | string | `"PLAYER"` or `"CREATURE"`. |
| `GetGuid()` | number | The object id. Can lose precision. |
| `GetGuidString()` | string | The object id as decimal text. |
| `GetEntry()` | number | The creature entry id, 0 for players. |
| `GetLevel()` | number | The level. |
| `GetClass()` | string or nil | The localized class name of a player. |
| `GetGuildName()` | string or nil | The guild name, empty without a guild, `nil` when the unit is not a player. |
| `IsFriendly()` | boolean | Whether the unit is friendly to you. |
| `IsHostile()` | boolean | Whether the unit is hostile to you. |
| `IsElite()` | boolean | Whether the unit is shown with the elite emblem. |
| `IsAlive()` | boolean | Whether the unit is alive. |
| `IsInCutscene()` | boolean | Whether the unit is watching a cutscene. |

**Health, power and casting**

| Method | Returns | Description |
|---|---|---|
| `GetHealth()` | number | Current health. |
| `GetMaxHealth()` | number | Maximum health. |
| `GetPowerType()` | number | 0 mana, 1 rage, 2 energy, -1 when unknown. |
| `GetPower(powerType: number)` | number | Current amount of a power type. |
| `GetMaxPower(powerType: number)` | number | Maximum amount of a power type. |
| `GetCastSpellName()` | string or nil | The spell that the unit is casting. |
| `GetCastProgress()` | number | 0 to 1 for casts, 1 to 0 for channelled spells. |
| `IsCastInterrupted()` | boolean | Whether the last cast was interrupted a moment ago. |
| `GetAuraCount()` | number | The number of auras. |
| `GetAura(index: number)` | AuraHandle or nil | An aura, 0-based. |

**Attributes and combat values**

Attribute ids are game data. Get them with `GetAttributeInfo`.

| Method | Returns | Description |
|---|---|---|
| `GetStat(attributeId: number)` | number | The value of an attribute. |
| `GetPosStat(attributeId: number)` | number | The part that comes from positive effects. |
| `GetNegStat(attributeId: number)` | number | The part that comes from negative effects. |
| `GetAttackPowerFromStat(attributeId: number)` | number | Attack power gained from the attribute. |
| `GetHealthFromStat(attributeId: number)` | number | Health gained from the attribute. |
| `GetManaFromStat(attributeId: number)` | number | Mana gained from the attribute. |
| `GetAttributeCost(attributeId: number)` | number | The points that the next increase costs. |
| `GetAvailableAttributePoints()` | number | Unspent attribute points. |
| `GetTalentPoints()` | number | Unspent talent points. |
| `GetArmor()` | number | Armor. |
| `GetArmorReductionFactor()` | number | The damage reduction from armor as a factor. |
| `GetMinDamage()` | number | Minimum weapon damage. |
| `GetMaxDamage()` | number | Maximum weapon damage. |
| `GetAttackTime()` | number | Time between two attacks. |
| `GetAttackPower()` | number | Attack power. |
| `GetSpellDamage()` | number | Bonus spell damage. |
| `GetSpellHealing()` | number | Bonus healing. |
| `GetSpellCritChance()` | number | Critical chance of spells. |
| `GetMeleeCritChance()` | number | Critical chance of melee attacks. |
| `GetManaRegen()` | number | Mana regeneration outside of casting. |
| `GetManaRegenCasting()` | number | Mana regeneration while casting. |
| `HasProficiency(proficiencyId: number)` | boolean | Whether the unit can use this weapon or armor type. 0 always returns `true`. |

**Classes of a player**

A character can know several classes, with one active at a time. `index` is 0-based.

| Method | Returns | Description |
|---|---|---|
| `GetKnownClassCount()` | number | The number of classes in the list. |
| `GetKnownClassName(index: number)` | string | The class name. |
| `GetKnownClassLevel(index: number)` | number | The class level. |
| `GetKnownClassMaxLevel(index: number)` | number | The highest class level. |
| `GetKnownClassXp(index: number)` | number | Class experience in the current level. |
| `GetKnownClassXpToNextLevel(index: number)` | number | Class experience that the next level needs. |
| `IsKnownClassUnlocked(index: number)` | boolean | Whether the character has unlocked the class. |
| `IsKnownClassActive(index: number)` | boolean | Whether the class is active. |
| `GetKnownClassChangeSpell(index: number)` | number | The spell that switches to the class, 0 if none. |
| `GetActiveClassLevel()` | number | The level of the active class. |

### Class AuraHandle

| Method | Returns | Description |
|---|---|---|
| `GetSpell()` | Spell or nil | The spell of the aura. |
| `GetDuration()` | number | Remaining time in milliseconds, 0 when it does not expire. |
| `CanExpire()` | boolean | Whether the aura has a duration. |
| `IsExpired()` | boolean | Whether the duration is over. |
| `IsNegative()` | boolean | Whether the aura is harmful. |
| `GetStackCount()` | number | The number of stacks. |
| `GetCasterId()` | number | The object id of the caster. |

## Items and spells

Availability: game.

### Class ItemHandle

One item that a character owns, returned by `GetInventorySlotItem`. Stat and spell indices are 0-based.

| Method | Returns | Description |
|---|---|---|
| `GetId()` | number | The item entry id. |
| `GetEntry()` | Item or nil | The static item data. |
| `GetName()` | string | The name. |
| `GetDescription()` | string | The description. |
| `GetIcon()` | string | The icon file. |
| `GetQuality()` | number | 0 poor, 1 common, 2 uncommon, 3 rare, 4 epic, 5 legendary. |
| `GetClass()` | string | The item class. |
| `GetSubClass()` | string | The item subclass. |
| `GetClassId()` | number | The id of the item class. |
| `GetSubClassId()` | number | The id of the item subclass. |
| `GetInventoryType()` | string | Where the item is worn. |
| `GetProficiency()` | number | The proficiency that is needed, 0 if none. |
| `GetRequiredLevel()` | number | The level that is needed. |
| `GetStackCount()` | number | Items in this stack. |
| `GetBagSlots()` | number | Slots of a bag, 0 for other items. |
| `GetMinDamage()` | number | Minimum weapon damage, rounded down. |
| `GetMaxDamage()` | number | Maximum weapon damage, rounded down. |
| `GetAttackSpeed()` | number | Attack speed in seconds. |
| `GetDps()` | number | Damage per second. |
| `GetArmor()` | number | Armor. |
| `GetBlock()` | number | Block value. |
| `GetDurability()` | number | Current durability. |
| `GetMaxDurability()` | number | Maximum durability. |
| `GetSellPrice()` | number | The price that a vendor pays. |
| `GetStatType(index: number)` | string or nil | The localization key of a stat that is not an attribute, such as `MANA`. `nil` for attributes and unused slots. |
| `GetStatAttribute(index: number)` | number | The attribute id of the stat, or -1. |
| `GetStatValue(index: number)` | number | The value of the stat. |
| `GetSpell(index: number)` | Spell or nil | A spell of the item. |
| `GetSpellTriggerType(index: number)` | string or nil | `"ON_USE"`, `"ON_EQUIP"` or `"HIT_CHANCE"`. |
| `GetBonding()` | number | 0 none, 1 when picked up, 2 when equipped, 3 when used. |
| `IsBound()` | boolean | Whether the item is bound to the character. |
| `IsUsable()` | boolean | `false` when the item is equipped but disabled for the active class. |
| `GetStartQuestId()` | number | The quest that the item starts, 0 if none. |
| `IsSameItem(other: ItemHandle)` | boolean | Whether both handles refer to the same item object. |

### Class Item

The static data of an item, without an owner. Returned by `GetCachedItemInfo`, vendor, loot and mail functions. Item data is requested from the server when it is not cached, so functions can return `nil` at first.

| Member | Type or returns | Description |
|---|---|---|
| `id` | number | The item entry id |
| `name` | string | Name |
| `description` | string | Description |
| `quality` | number | Quality, as in `ItemHandle` |
| `class` | string | Item class |
| `subClass` | string | Item subclass |
| `classId` | number | Id of the item class |
| `subClassId` | number | Id of the item subclass |
| `inventoryType` | string | Where the item is worn |
| `proficiency` | number | Required proficiency |
| `minDamage` | number | Minimum damage |
| `maxDamage` | number | Maximum damage |
| `attackTime` | number | Attack time in milliseconds |
| `attackSpeed` | number | Attack speed in seconds |
| `dps` | number | Damage per second |
| `armor` | number | Armor |
| `block` | number | Block value |
| `maxDurability` | number | Maximum durability |
| `bagSlots` | number | Slots of a bag |
| `sellPrice` | number | The price that a vendor pays |
| `startQuestId` | number | The quest that the item starts |
| `GetIcon()` | string | Always the default icon. Use the icon that the vendor and loot functions return, or `GetItemDisplayIcon`. |
| `GetStatType(index: number)` | string or nil | As in `ItemHandle` |
| `GetStatAttribute(index: number)` | number | As in `ItemHandle` |
| `GetStatValue(index: number)` | number | As in `ItemHandle` |
| `GetSpellId(index: number)` | number | The id of a spell of the item, 0 if none |
| `GetSpellTriggerType(index: number)` | string or nil | As in `ItemHandle` |

### Class Spell

| Member | Type or returns | Description |
|---|---|---|
| `id` | number | Spell id |
| `name` | string | Localized name |
| `rank` | number | Rank, 0 for spells without ranks |
| `level` | number | Spell level |
| `cost` | number | Base power cost |
| `powertype` | number | The power type of the cost |
| `casttime` | number | Base cast time in milliseconds |
| `cooldown` | number | Base cooldown in milliseconds |
| `icon` | string | Icon file |
| `IsAbility()` | boolean | Whether the spell is marked as an ability |
| `IsSkill()` | boolean | Whether the spell grants a proficiency |
| `GetCreatedItem()` | number, number | Item id and count that the spell creates, `0, 0` if none |
| `GetNumReagents()` | number | The number of reagents |
| `GetReagent(index: number)` | number, number | Item id and count of a reagent, 0-based |
| `GetRequiredSkill()` | number, number, string | Profession id, required value and name, `0, 0, ""` if none |

### The gameData object

The global `gameData` (class `Project`) gives read access to static client data.

#### Class Project

| Field | Type | Description |
|---|---|---|
| `spells` | SpellManager | Spells |
| `proficiencies` | ProficiencyManager | Weapon and armor proficiencies |
| `itemClasses` | ItemClassManager | Item classes |
| `itemSubclasses` | ItemSubclassManager | Item subclasses |
| `models` | - | Registered, but its type has no Lua binding. Do not use it. |

#### Class SpellManager

| Method | Returns | Description |
|---|---|---|
| `GetById(id: number)` | Spell or nil | A spell |

#### Class ProficiencyManager

| Method | Returns | Description |
|---|---|---|
| `GetById(id: number)` | Proficiency or nil | A proficiency |

#### Class ItemClassManager

| Method | Returns | Description |
|---|---|---|
| `GetById(id: number)` | ItemClass or nil | An item class |

#### Class ItemSubclassManager

| Method | Returns | Description |
|---|---|---|
| `GetById(id: number)` | ItemSubclass or nil | An item subclass |

#### Class Proficiency

| Field | Type | Description |
|---|---|---|
| `id` | number | Id |
| `name` | string | Name |

#### Class ItemClass

| Field | Type | Description |
|---|---|---|
| `id` | number | Id |
| `name` | string | Name |

#### Class ItemSubclass

| Field | Type | Description |
|---|---|---|
| `id` | number | Id |
| `name` | string | Name |
| `itemclass` | number | The id of its item class |
| `requiredproficiency` | number | The id of the proficiency that it needs |

```lua
local spell = gameData.spells:GetById(spellId);
if spell ~= nil then
	SpellName:SetText(spell.name);
end
```

## System, input and settings

Availability: both, except `Logout`.

| Function | Returns | Description |
|---|---|---|
| `Localize(key: string)` | string | The text for a localization key, or the key itself. |
| `getglobal(name: string)` | any | The global variable with this name, or `nil`. |
| `print(text: string)` | - | Writes a line to the client log. Takes exactly one string. |
| `GetTime()` | number | The client clock in milliseconds. |
| `Quit()` | - | Closes the client. |
| `Logout()` | - | Requests a logout to the character screen. Game only. |
| `RunConsoleCommand(command: string)` | - | Runs a [console command](Console-Commands). |
| `GetCVar(name: string)` | string or nil | The value of a [console variable](Console-Variables). |
| `SetCVar(name: string, value: string)` | - | Sets a console variable. An unknown one is created. |
| `PlaySound(file: string)` | - | Plays a sound file as an interface sound. |
| `PlaySoundEntry(soundId: number)` | - | Plays a sound entry of the game data. |
| `IsShiftKeyDown()` | boolean | Whether Shift is held. |
| `IsAltKeyDown()` | boolean | Whether Alt is held. |
| `GetCursorPosition()` | Point | The mouse position in UI units. The values can be used as anchor offsets. |
| `GetUIScale()` | Point | Screen pixels per UI unit, for both axes. |
| `GetDisplayMonitors()` | table | Array of `{ name, width, height, primary }`. |
| `GetScreenResolutions(monitorIndex: number)` | table | Array of `{ width, height, label }` for a monitor, 0-based. |
| `GetGraphicsHardwareInfo()` | table | `{ gpu, videoMemoryMB, integrated, recommendedQuality }`. |
| `GetGraphicsPresetValues(preset: number)` | table | The console variables of a quality preset, 0 to 3, as `name = value`. |

## Key bindings

Availability: both. See [Input Bindings](Input-Bindings) for the binding system.

| Function | Returns | Description |
|---|---|---|
| `GetBindings()` | table or nil | Array of `{ name, description, category }` for all actions. |
| `GetKeyBindings()` | table or nil | A map from key name to action name. |
| `GetKeysForBinding(action: string)` | table or nil | Array of the keys that are bound to an action. |
| `GetBindingForKey(key: string)` | string or nil | The action of a key. |
| `SetBinding(key: string, action: string)` | string or nil | Binds a key and returns the action that the key had before. |
| `UnbindKey(key: string)` | - | Removes the binding of a key. |
| `RegisterBinding(name: string, description: string, category: string, handler: function, defaultKey: string)` | - | Adds an action from a script. |
| `SaveBindings()` | - | Saves the bindings. |
| `StartKeyCapture(callback: function)` | - | Sends the next key press to `callback(keyName)` instead of its action. |
| `StopKeyCapture()` | - | Ends the capture. |

## Login, realm and character screens

Availability: glue.

### Class LoginConnector

The global `loginConnector`.

| Method | Returns | Description |
|---|---|---|
| `GetRealms()` | iterator | Iterates over `RealmData` objects. |
| `IsConnected()` | boolean | Whether the login server connection is open. |
| `CancelConnect()` | - | Stops a pending connection attempt. |

```lua
for realm in loginConnector:GetRealms() do
	print(realm.name);
end
```

### Class RealmData

| Field | Type | Description |
|---|---|---|
| `id` | number | Realm id |
| `name` | string | Realm name |
| `population` | number | Population value of the realm |
| `playerCount` | number | Players on the realm |

### Class RealmConnector

The global `realmConnector`.

| Method | Returns | Description |
|---|---|---|
| `ConnectToRealm(realm: RealmData)` | - | Connects to a realm. |
| `CancelConnect()` | - | Stops a pending connection attempt. |
| `IsConnected()` | boolean | Whether the realm connection is open. |
| `GetRealmName()` | string | The name of the current realm. |
| `DeleteCharacter(character: CharacterView)` | - | Deletes a character. |
| `LeaveLoginQueue()` | - | Gives up the place in the login queue. |

### Class CharacterView

| Field | Type | Description |
|---|---|---|
| `guid` | number | Character id |
| `name` | string | Name |
| `level` | number | Level |
| `dead` | boolean | Whether the character is dead |
| `raceId` | number | Race id |
| `classId` | number | Class id |
| `map` | number | Map id |

### Character selection

`index` is 0-based.

| Function | Returns | Description |
|---|---|---|
| `GetNumCharacters()` | number | Characters on this realm. |
| `GetCharacterInfo(index: number)` | CharacterView or nil | A character. |
| `SelectCharacter(index: number)` | - | Selects a character. |
| `GetSelectedCharacterIndex()` | number | The selected character. |
| `GetInitialCharacterIndex()` | number | The character that was played last on this realm. |
| `SetLastCharacter(index: number)` | - | Remembers a character as played last. |
| `IsCharacterDisabled(index: number)` | boolean | Whether the character cannot be played because its race or class is disabled. |
| `GetCharacterZoneName(index: number)` | string | The zone of the character. |
| `MoveCharacterInOrder(from: number, to: number)` | - | Moves a character in the local list. |
| `SaveCharacterOrder()` | - | Sends a changed order to the realm. |
| `SetCharacterPreview(frame: Frame, index: number)` | - | Shows a character in a frame of type `CharacterPreview`. |
| `RotateCharacter(degrees: number)` | - | Turns the character in the frame `CharSelectPreview`. |
| `EnterWorld()` | - | Enters the world with the selected character. |

### Character creation

| Function | Returns | Description |
|---|---|---|
| `IsCharacterCreationAvailable()` | boolean | Whether at least one race and class can be created. |
| `SetCharCustomizeFrame(frame: Frame)` | - | Sets the model frame that shows the new character. |
| `ResetCharCustomize()` | - | Starts again with a random gender, race and class. |
| `CreateCharacter(name: string)` | - | Creates the character with the current choices. |
| `GetNumRaces()` | number | The number of races. |
| `GetRaceId(index: number)` | number | A race id, 0-based, -1 when out of range. |
| `GetRaceName(index: number)` | string or nil | A race name, 0-based. |
| `GetRaceNameById(raceId: number)` | string or nil | The name of a race. |
| `IsRaceAvailable(raceId: number)` | boolean | Whether the race can be created. |
| `GetNumClasses()` | number | The number of classes. |
| `GetClassId(index: number)` | number | A class id, 0-based, -1 when out of range. |
| `GetClassName(index: number)` | string or nil | A class name, 0-based. |
| `GetClassNameById(classId: number)` | string or nil | The name of a class. |
| `IsClassAvailable(classId: number)` | boolean | Whether the class can be created. |
| `GetCharacterRace()` | number | The chosen race. |
| `SetCharacterRace(raceId: number)` | - | Chooses a race. |
| `GetCharacterClass()` | number | The chosen class. |
| `SetCharacterClass(classId: number)` | - | Chooses a class. |
| `GetCharacterGender()` | number | 0 male, 1 female. |
| `SetCharacterGender(gender: number)` | - | Chooses the gender. |
| `GetNumCustomizationProperties()` | number | The number of appearance options. |
| `GetCustomizationProperty(index: number)` | string or nil | The name of an option, 0-based. |
| `GetCustomizationValue(property: string)` | string or nil | The current value of an option. |
| `CycleCustomizationProperty(property: string, forward: boolean)` | - | Selects the next or previous value. |
| `GetCharacterHeight()` | number | The body height in percent. |
| `SetCharacterHeight(percent: number)` | - | Sets the height within the limits of the race. |
| `GetMinCharacterHeight()` | number | The lower limit. |
| `GetMaxCharacterHeight()` | number | The upper limit. |
| `SetCharCreateOutfitVisible(visible: boolean)` | - | Shows or hides the starting outfit. |
| `IsCharCreateOutfitVisible()` | boolean | Whether the outfit is shown. |

![Character selection screen](images/ui-character-select.jpg)
*The character selection screen is built from these functions.*

## Units, attributes and progress

Availability: game. See [Unit names](#unit-names) for the `unit` parameter.

| Function | Returns | Description |
|---|---|---|
| `GetUnit(unit: string)` | UnitHandle or nil | A handle to a unit. |
| `UnitExists(unit: string)` | boolean | Whether the unit exists. |
| `UnitStat(unit: string, attributeId: number)` | number, number | Base value and modifier of an attribute, `-1, -1` without a unit. |
| `UnitArmor(unit: string)` | number, number | Base armor and modifier, `-1, -1` without a unit. |
| `UnitAttributeCost(unit: string, attributeId: number)` | number | The points that the next increase costs. |
| `UnitMoney(unit: string)` | number | Money. |
| `UnitDisplayId(unit: string)` | number | The model display id, or -1. |
| `UnitAura(unit: string, index: number)` | nil, number | Not implemented: always returns `nil, -1`. Use `GetUnit(unit):GetAura(index)`. |
| `UnitVigor(unit: string)` | number | Current vigor of your own character. |
| `UnitVigorMax(unit: string)` | number | Maximum vigor of your own character. |
| `PlayerXp()` | number | Experience in the current level. |
| `PlayerNextLevelXp()` | number | Experience that the next level needs, 0 at the highest level. |
| `GetNumAttributes()` | number | The number of attributes in the game data. |
| `GetAttributeInfo(index: number)` | number, string, string | Id, localized name and description of an attribute, 0-based. |
| `GetAttributeName(attributeId: number)` | string | The localized name. |
| `GetAttributeLevelUpText(attributeId: number)` | string | The localized level-up line, with `%d` for the amount. |
| `GetLevelUpAttributeGain(attributeId: number)` | number | The gain from the last level-up. Read it in `PLAYER_LEVEL_UP`. |
| `AddAttributePoint(attributeId: number)` | - | Spends attribute points on an attribute. |
| `RequestTimePlayed()` | - | Requests the played time. The answer is `TIME_PLAYED_UPDATED`. |

## Movement and targeting

Availability: game. The movement functions are the handlers behind the key bindings.

| Function | Returns | Description |
|---|---|---|
| `MoveForwardStart()`, `MoveForwardStop()` | - | Start and stop running forward. |
| `MoveBackwardStart()`, `MoveBackwardStop()` | - | Start and stop moving backward. |
| `StrafeLeftStart()`, `StrafeLeftStop()` | - | Start and stop moving to the left. |
| `StrafeRightStart()`, `StrafeRightStop()` | - | Start and stop moving to the right. |
| `TurnLeftStart()`, `TurnLeftStop()` | - | Start and stop turning left. |
| `TurnRightStart()`, `TurnRightStop()` | - | Start and stop turning right. |
| `Jump()`, `StopJump()` | - | Press and release the jump key. |
| `ToggleAutoRun()` | - | Switches automatic running. |
| `ToggleWalkRun()` | - | Switches between walking and running. |
| `ToggleDash()` | - | Starts or ends the dash. |
| `TargetUnit(unit: string)` | - | Selects a unit as the target. |
| `TargetNearestEnemy()` | - | Selects the next enemy, by distance. |
| `ClearTarget()` | boolean | Clears the target. `true` when there was one. |

## Mouse-over objects

Availability: game. These functions describe the world object, such as a chest or a door, under the mouse.

| Function | Returns | Description |
|---|---|---|
| `IsMouseoverWorldObject()` | boolean | Whether a world object is under the mouse. |
| `GetMouseoverWorldObjectName()` | string or nil | Its name. |
| `GetMouseoverWorldObjectEntry()` | number | Its entry id, or 0. |
| `GetMouseoverWorldObjectGuid()` | string | Its object id as text, or `"0"`. |
| `GetMouseoverWorldObjectScreenPosition()` | boolean, number, number | Whether it is on screen, and its x and y in UI units. Only for objects that you can interact with. |

## Spells, cooldowns and action bar

Availability: game. Spell book indices and action bar slots are 0-based.

| Function | Returns | Description |
|---|---|---|
| `GetSpell(index: number)` | Spell or nil | A spell of your spell book. |
| `CastSpell(index: number)` | - | Casts a spell of your spell book. |
| `CastSpellById(spellId: number)` | - | Casts a spell. |
| `SpellStopCasting()` | boolean | Stops the current cast. `true` when there was one. |
| `CancelAura(spellId: number)` | - | Removes one of your own auras. |
| `GetSpellDescription(spell: Spell)` | string | The description with all placeholders filled in. |
| `GetSpellAuraText(spell: Spell)` | string | The aura text with all placeholders filled in. |
| `IsPassiveSpell(spell: Spell)` | boolean | Whether the spell is passive. |
| `IsChanneledSpell(spell: Spell)` | boolean | Whether the spell is channelled. |
| `IsRacialSpell(spell: Spell)` | boolean | Whether the spell belongs to a race. |
| `GetSpellWeaponRequirement(spellId: number)` | string or nil, boolean | The text of the weapon requirement, and whether it is met. |
| `GetSpellEffectiveCost(spellId: number)` | number | Cost including modifiers. |
| `GetSpellEffectiveCastTime(spellId: number)` | number | Cast time including modifiers. |
| `GetSpellEffectiveCooldown(spellId: number)` | number | Cooldown including modifiers. |
| `GetSpellEffectiveDuration(spellId: number)` | number | Duration including modifiers. |
| `GetSpellModFlat(spellId: number, modOp: number)` | number | The sum of flat modifiers for a `spell_mod_op` value. |
| `GetSpellModPct(spellId: number, modOp: number)` | number | The sum of percentage modifiers for a `spell_mod_op` value. |
| `GetSpellCooldownProgress(spellId: number)` | number | 0 when the cooldown has started, 1 when ready. Includes the global cooldown. |
| `GetSpellCooldownRemaining(spellId: number)` | number | Remaining seconds. Includes the global cooldown. |
| `IsSpellOnCooldown(spellId: number)` | boolean | Whether the spell is not ready. |
| `PickupSpell(spellId: number)` | - | Puts a spell on the cursor. |

The values of `spell_mod_op` are in [spell.h](https://github.com/Kyoril/mmo/blob/develop/src/shared/game/spell.h).

| Function | Returns | Description |
|---|---|---|
| `UseActionButton(slot: number)` | - | Uses the button. |
| `PickupActionButton(slot: number)` | - | Moves the button between the action bar and the cursor. |
| `IsActionButtonUsable(slot: number)` | boolean | Whether you can use it now: known, enough power, item in the bags. |
| `IsActionButtonActive(slot: number)` | boolean | Whether it holds a toggle spell, such as stealth, whose effect is active on you. |
| `IsActionButtonSpell(slot: number)` | boolean | Whether it holds a spell. |
| `IsActionButtonItem(slot: number)` | boolean | Whether it holds an item. |
| `IsActionButtonEmote(slot: number)` | boolean | Whether it holds an emote. |
| `GetActionButtonSpell(slot: number)` | Spell or nil | Its spell. |
| `GetActionButtonItem(slot: number)` | Item or nil | Its item. |
| `GetActionButtonEmote(slot: number)` | table or nil | `{ id, name, command, icon }`. |

## Talents

Availability: game. All indices are 0-based and refer to the active class.

| Function | Returns | Description |
|---|---|---|
| `GetNumTalentTabs()` | number | The number of talent trees. |
| `GetTalentTabName(tab: number)` | string | The name of a tree. |
| `GetTalentTabInfo(tab: number)` | TalentTabInfo or nil | The layout data of a tree. |
| `GetNumTalentTabLabels(tab: number)` | number | The number of text labels in a tree. |
| `GetTalentTabLabelInfo(tab: number, label: number)` | TalentTabLabelInfo or nil | A text label. |
| `GetNumTalents(tab: number)` | number | The number of talents. |
| `GetTalentInfo(tab: number, talent: number)` | TalentInfo or nil | A talent. |
| `GetNumTalentPrerequisites(tab: number, talent: number)` | number | The number of required talents. |
| `GetTalentPrerequisiteInfo(tab: number, talent: number, index: number)` | TalentPrerequisiteInfo or nil | A required talent. |
| `GetTalentPointsSpentInTab(tab: number)` | number | Points spent in a tree. |
| `LearnTalent(tab: number, talent: number)` | boolean | Requests the next rank. `false` when the client rejects it. |

### Class TalentTabInfo

| Field | Type | Description |
|---|---|---|
| `id` | number | Tree id |
| `name` | string | Name |
| `icon` | string | Icon file |
| `background` | string | Background file |
| `canvasWidth` | number | Width of the drawing area |
| `canvasHeight` | number | Height of the drawing area |
| `initialZoom` | number | Zoom when the tree is opened |
| `hasHub` | boolean | Whether the tree has a centre node |
| `hubX` | number | Horizontal position of the centre node |
| `hubY` | number | Vertical position of the centre node |

### Class TalentTabLabelInfo

| Field | Type | Description |
|---|---|---|
| `text` | string | Localization key |
| `x` | number | Horizontal position |
| `y` | number | Vertical position |
| `color` | string | Colour, `AARRGGBB` |

### Class TalentInfo

| Field | Type | Description |
|---|---|---|
| `id` | number | Talent id |
| `tabId` | number | Tree id |
| `name` | string | Name |
| `icon` | string | Icon file |
| `rank` | number | Learned rank |
| `maxRank` | number | Highest rank |
| `spellId` | number | The spell of the shown rank |
| `spell` | Spell or nil | The spell of the shown rank |
| `nextRankSpell` | Spell or nil | The spell of the next rank |
| `tier` | number | Row |
| `column` | number | Column |
| `positionX` | number | Horizontal position in the drawing area |
| `positionY` | number | Vertical position in the drawing area |
| `nodeScale` | number | Size of the node |
| `accentColor` | string | Colour of the node, `AARRGGBB`, or an empty string |
| `requiredPoints` | number | Points in the tree that are needed first |
| `canLearn` | boolean | Whether you can learn it now |
| `placeholder` | boolean | Whether the talent is a placeholder without a function |

### Class TalentPrerequisiteInfo

| Field | Type | Description |
|---|---|---|
| `talentId` | number | The required talent |
| `requiredRank` | number | The required rank |
| `currentRank` | number | Your rank |
| `met` | boolean | Whether the requirement is met |

## Professions

Availability: game.

| Function | Returns | Description |
|---|---|---|
| `HasProfessions()` | boolean | Whether you know a profession. |
| `GetProfessions()` | table | Array of `{ skillId, name, icon, value, max }`, sorted by name. |
| `GetProfessionCategories(skillId: number)` | table | Array of `{ id, name }`. |
| `GetRecipes(skillId: number)` | table | Array of the known recipes, see below. |
| `GetTradeSkillValue(skillId: number)` | number, number | Current and maximum skill. |

Each recipe is a table with `spellId`, `name`, `icon`, `category`, `difficulty`, `resultItemId`, `resultCount` and `reagents`. `difficulty` is `"orange"`, `"yellow"`, `"green"`, `"grey"` or `"impossible"`. `reagents` is an array of `{ itemId, count }`.

## Inventory, bank and cursor

Availability: game.

An inventory slot is one number: `bag * 256 + slot`. Bag 255 is the character itself. Do not build the number for bags yourself. Use `GetBackpackSlot` and `GetBagSlot`.

| Slots of the character | Content |
|---|---|
| 0 to 18 | Equipment |
| 19 to 22 | Equipped bags |
| 23 to 38 | Backpack |
| 39 to 66 | Bank |
| 67 to 73 | Bank bags |
| 74 to 85 | Vendor buyback |
| 86 | Glider |

| Function | Returns | Description |
|---|---|---|
| `GetBackpackSlot(index: number)` | number | The inventory slot of a backpack place, 0 to 15, or -1. |
| `IsBackpackSlot(slot: number)` | boolean | Whether the slot is in the backpack. |
| `GetBagSlot(bag: number, index: number)` | number | The inventory slot of a place in a bag, or -1. `bag` starts at 1, `index` at 0. |
| `GetContainerNumSlots(bag: number)` | number | The size of an equipped bag, 0-based. |
| `GetInventorySlotItem(unit: string, slot: number)` | ItemHandle or nil | The item in a slot. |
| `GetComparisonInventorySlot(inventoryType: string, index: number)` | number | The equipment slot to compare an item with. `index` is 0 or 1 for the second ring, trinket or weapon. -1 if none. |
| `GetItemCount(itemId: number)` | number | How many of an item you carry. |
| `UseContainerItem(slot: number)` | - | Uses or equips the item. Sells it while a vendor is open. |
| `PickupContainerItem(slot: number)` | - | Takes the item on the cursor, or puts the cursor item there. |
| `SplitContainerItem(slot: number, count: number, destSlot: number)` | - | Moves a part of a stack to an empty slot. |
| `DestroyItem(slot: number, count: number)` | - | Destroys items. |
| `SortInventory()` | - | Asks the server to sort the bags. |
| `CursorHasItem()` | boolean | Whether an inventory item is on the cursor. |
| `GetCursorItemSlot()` | number | The slot that the cursor item came from. |
| `SetCursorItem(slot: number)` | - | Puts an item on the cursor. |
| `ClearCursorItem()` | - | Empties the cursor. |
| `GetCachedItemInfo(itemId: number)` | Item or nil | Item data. Requests it when it is not cached yet. |
| `GetItemDisplayIcon(displayId: number)` | string | The icon of an item display, or an empty string. |
| `GetItemSpell(item: Item, index: number)` | Spell or nil | A spell of an item, 0-based. |
| `GetItemSpellTriggerType(item: Item, index: number)` | string or nil | `"ON_USE"`, `"ON_EQUIP"` or `"HIT_CHANCE"`. |
| `GetNumBankBagSlots()` | number | The bank bag slots that you own. |
| `GetNextBankBagSlotPrice()` | number | The price of the next one. |
| `BuyBankBagSlot()` | - | Buys the next bank bag slot. |
| `GetBankBagNumSlots(bag: number)` | number | The size of a bank bag, 0-based. |
| `CloseBank()` | - | Closes the bank. |

## Loot

Availability: game. Loot slots are 1-based. Slot 1 is the money when the loot has money.

| Function | Returns | Description |
|---|---|---|
| `GetNumLootItems()` | number | The number of loot slots. |
| `GetLootSlotInfo(slot: number)` | string, string, number | Icon, text and count. |
| `GetLootSlotItem(slot: number)` | Item or nil | The item data. |
| `GetLootSlotType(slot: number)` | number | 0 can be looted, 1 roll is running, 2 master looter decides, 3 locked, 4 owner. |
| `LootSlotIsCoin(slot: number)` | boolean | Whether the slot is the money. |
| `LootSlotIsItem(slot: number)` | boolean | Whether the slot is an item. |
| `LootSlot(slot: number, force: boolean)` | - | Takes the content. `force` has no effect at the moment. |
| `CloseLoot()` | - | Ends looting. |
| `ConfirmLootRoll(rollId: number, vote: number)` | - | Votes on a roll: 0 pass, 1 need, 2 greed. |
| `RandomRoll(min: number, max: number)` | - | Rolls a random number for the group. |
| `GetLootMethod()` | number | 0 free for all, 1 round robin, 2 master loot, 3 group loot. |
| `GetLootThreshold()` | number | The item quality from which the method applies. |
| `SetLootMethod(method: number, masterName: string)` | - | Changes the method. `masterName` is ignored: the party leader becomes the master looter. |
| `SetLootSettings(method: number, masterName: string, threshold: number)` | - | Changes method, master looter and threshold. |
| `GetLootMasterIndex()` | number | The party index of the master looter, 1-based, or -1. |
| `IsLootMaster()` | boolean | Whether you are the master looter. |
| `GiveMasterLoot(slot: number, candidate: number)` | - | Gives an item to a party member. 0 is yourself. |

## Vendor and trainer

Availability: game. `index` is 0-based.

| Function | Returns | Description |
|---|---|---|
| `GetVendorNumItems()` | number | The number of goods. |
| `GetVendorItemInfo(index: number)` | Item or nil, string, number, number, number, boolean | Item, icon, price, stack size, available amount, usable. The last value is always `false` at the moment. |
| `BuyVendorItem(index: number)` | - | Buys an item. |
| `GetVendorNumBuybackItems()` | number | The number of items that you can buy back. |
| `GetVendorBuybackItemInfo(index: number)` | Item or nil, string, number, number | Item, icon, price and count. |
| `BuybackVendorItem(index: number)` | - | Buys an item back. |
| `CloseVendor()` | - | Closes the vendor. |
| `GetTrainerTitle()` | string | The title of the trainer window. |
| `IsTrainerClassTrainer()` | boolean | Whether this is a class trainer. |
| `GetNumTrainerSpells()` | number | The number of offered spells. |
| `GetTrainerSpellInfo(index: number)` | number, string, string, number, boolean | Spell id, name, icon, price and whether you know it. The id is -1 when out of range. |
| `GetTrainerSpellReqLevel(index: number)` | number | The required level. |
| `GetTrainerSpellReqSkill(index: number)` | number, number, string | The required profession: id, value and name. |
| `GetTrainerSpellRequiredTalent(index: number)` | string, boolean | The required talent and whether you have it. |
| `BuyTrainerSpell(index: number)` | - | Learns a spell. |
| `CloseTrainer()` | - | Closes the trainer. |

## Trade

Availability: game. Trade slots are 0-based.

| Function | Returns | Description |
|---|---|---|
| `InitiateTrade(targetGuid: number)` | - | Asks a player to trade. |
| `AcceptTradeInvite()` | - | Accepts a request. |
| `DeclineTradeInvite()` | - | Declines a request. |
| `CancelTrade()` | - | Ends the trade. |
| `IsTrading()` | boolean | Whether a trade is open. |
| `TradeAddItem(tradeSlot: number, inventorySlot: number)` | - | Offers an item. |
| `ClearTradeItem(tradeSlot: number)` | - | Takes an item back. |
| `SetTradeMoney(amount: number)` | - | Offers money. |
| `AcceptTrade()` | - | Accepts the current offers. |
| `GetTradeItemEntry(tradeSlot: number, isMine: boolean)` | number | The item id in a slot of your or the other offer. |
| `GetTradeItemCount(tradeSlot: number, isMine: boolean)` | number | The count in a slot. |
| `GetTradeMoney(isMine: boolean)` | number | The offered money. |

## Mail

Availability: game. Mail and attachment indices are 0-based.

| Function | Returns | Description |
|---|---|---|
| `RequestMailList()` | - | Requests the mails. The answer is `MAIL_LIST_UPDATED`. |
| `GetNumMails()` | number | The number of mails. |
| `GetMailInfo(index: number)` | MailInfo or nil | A mail. |
| `GetUnreadMailCount()` | number | The number of unread mails. |
| `MarkMailRead(index: number)` | - | Marks a mail as read. |
| `DeleteMail(index: number)` | - | Deletes a mail. |
| `GetMailNumAttachments(index: number)` | number | The number of attachments. |
| `GetMailAttachmentItem(mail: number, attachment: number)` | Item or nil | An attached item. |
| `GetMailAttachmentCount(mail: number, attachment: number)` | number | The count of an attached item. |
| `TakeMailItem(mail: number, attachment: number)` | - | Takes an attached item. |
| `TakeMailMoney(index: number)` | - | Takes the attached money. |
| `SendMail(recipient: string, subject: string, body: string, money: number, itemSlot: number)` | - | Sends a mail. `itemSlot` is an inventory slot, or -1 without an item. |
| `CloseMailbox()` | - | Closes the mailbox. |

### Class MailInfo

| Field | Type | Description |
|---|---|---|
| `senderName` | string | Sender |
| `subject` | string | Subject |
| `body` | string | Text |
| `money` | number | Attached money |
| `read` | boolean | Whether the mail was read |

## Quests and gossip

Availability: game. Indices are 0-based. Check the count before you pass an index to `GetAvailableQuest`.

**NPC dialog**

| Function | Returns | Description |
|---|---|---|
| `GetGreetingText()` | string | The greeting of the NPC. |
| `GetNumAvailableQuests()` | number | The number of quests in the dialog. |
| `GetAvailableQuest(index: number)` | QuestListEntry | A quest in the dialog. |
| `QueryQuestDetails(questId: number)` | - | Opens a quest. A quest that is in the quest log opens its completion page. |
| `GetQuestDetails()` | QuestDetails or nil | The quest that is open in the dialog. |
| `AcceptQuest(questId: number)` | - | Accepts a quest. |
| `GetQuestReward(choice: number)` | - | Completes the open quest with a chosen reward. |
| `GetQuestRewardItemCount()` | number | Fixed reward items of the open quest. |
| `GetQuestRewardItem(index: number)` | QuestRewardItemDisplay or nil | A fixed reward item. |
| `GetQuestRewardChoiceItemCount()` | number | Reward items to choose from. |
| `GetQuestRewardChoiceItem(index: number)` | QuestRewardItemDisplay or nil | A reward item to choose. |
| `GetQuestRewardEmote()` | table or nil | The emote that the open quest teaches: `{ id, name, command, icon }`. |
| `GetNumGossipActions()` | number | The number of menu options. |
| `GetGossipAction(index: number)` | GossipMenuAction or nil | A menu option. |
| `GossipAction(index: number)` | - | Chooses a menu option. |
| `NotifyQuestDialogClosed()` | - | Tells the client that the window was closed. |

**Quest log**

| Function | Returns | Description |
|---|---|---|
| `GetNumQuestLogEntries()` | number | The number of quests in the log. |
| `GetQuestLogEntry(index: number)` | QuestLogEntry or nil | A quest in the log. |
| `GetQuestLogTimeLeft(questId: number)` | number | Remaining seconds of a timed quest, or 0. |
| `QuestLogSelectQuest(questId: number)` | - | Selects a quest for the objective functions. |
| `GetQuestLogSelection()` | number | The id of the selected quest. |
| `GetQuestObjectiveCount()` | number | Objectives of the selected quest. |
| `GetQuestObjectiveText(index: number)` | string or nil | An objective with its progress. |
| `AbandonQuest(questId: number)` | - | Removes a quest from the log. |
| `GetQuestDetailsText(quest: Quest)` | string | The quest text with name, class and race filled in. |
| `GetQuestObjectivesText(quest: Quest)` | string | The objective text with name, class and race filled in. |
| `IsQuestAllowedForClass(quest: Quest)` | boolean | Whether the active class can work on the quest. |
| `IsClassUnlockQuest(quest: Quest)` | boolean | Whether the quest unlocks a class. |
| `GetQuestInfoRewardItemCount(quest: Quest)` | number | Fixed reward items. |
| `GetQuestInfoRewardItem(quest: Quest, index: number)` | QuestRewardItem or nil | A fixed reward item. |
| `GetQuestInfoChoiceItemCount(quest: Quest)` | number | Reward items to choose from. |
| `GetQuestInfoChoiceItem(quest: Quest, index: number)` | QuestRewardItem or nil | A reward item to choose. |
| `GetQuestInfoRewardSpell(quest: Quest)` | Spell or nil | The reward spell. |
| `GetQuestInfoRewardEmote(quest: Quest)` | table or nil | The reward emote: `{ id, name, command, icon }`. |

### Class QuestListEntry

| Field | Type | Description |
|---|---|---|
| `id` | number | Quest id |
| `title` | string | Title |
| `icon` | string | Icon that shows the state |
| `isActive` | boolean | Whether the quest is in your log |

### Class QuestDetails

| Field | Type | Description |
|---|---|---|
| `id` | number | Quest id |
| `title` | string | Title |
| `details` | string | Quest text |
| `objectives` | string | Objective text |
| `offerReward` | string | Text when the quest is completed |
| `requestItems` | string | Text while the quest is not complete |
| `rewardedXp` | number | Experience |
| `rewardedClassXp` | number | Class experience |
| `rewardedMoney` | number | Money |
| `rewardedSpell` | Spell or nil | Reward spell |

### Class QuestLogEntry

| Field | Type | Description |
|---|---|---|
| `id` | number | Quest id |
| `quest` | Quest or nil | Quest data, `nil` until the server has sent it |
| `status` | number | 1 complete, 3 incomplete, 5 failed |

### Class Quest

| Field | Type | Description |
|---|---|---|
| `id` | number | Quest id |
| `title` | string | Title |
| `rewardMoney` | number | Money |
| `rewardXp` | number | Experience |
| `rewardClassXp` | number | Class experience |
| `rewardSpellId` | number | Reward spell, 0 if none |
| `rewardEmoteId` | number | Reward emote, 0 if none |
| `requiredClasses` | number | Bit mask of allowed classes, 0 for all |
| `flags` | number | Bit mask of quest flags |

### Class QuestRewardItem

| Field | Type | Description |
|---|---|---|
| `itemId` | number | Item id |
| `count` | number | Amount |

### Class QuestRewardItemDisplay

| Field | Type | Description |
|---|---|---|
| `itemId` | number | Item id |
| `count` | number | Amount |
| `displayId` | number | Display id for `GetItemDisplayIcon` |

### Class GossipMenuAction

| Field | Type | Description |
|---|---|---|
| `id` | number | Option id |
| `text` | string | Text |
| `icon` | string | Icon |

## Chat, channels and emotes

Availability: game.

| Function | Returns | Description |
|---|---|---|
| `SendChatMessage(message: string, type: string)` | - | Sends a message. Types: `"SAY"`, `"YELL"`, `"EMOTE"`, `"PARTY"`, `"GUILD"`, `"RAID"`, `"WHISPER"`, `"CHANNEL"`. |
| `SendChatMessage(message: string, type: string, target: string)` | - | The same with a player name for `"WHISPER"`, or a channel for `"CHANNEL"`. |
| `GetKnownPlayerNames()` | table | Array of the player names that the client has cached, for auto-completion. |
| `JoinChannel(name: string)` | - | Joins a channel. |
| `LeaveChannel(localId: number)` | - | Leaves a channel. |
| `GetNumChannels()` | number | The number of joined channels. |
| `GetChannelInfo(localId: number)` | ChannelInfo or nil | A joined channel, 1-based. |
| `GetChannelName(globalId: number)` | string | The name of a channel. |
| `GetChannelLocalId(globalId: number)` | number | Your number for a channel, or 0. |
| `GetChannelGlobalId(localId: number)` | number | The server id of a channel, or 0. |
| `DoEmote(emoteId: number)` | - | Performs an emote. |
| `CyclePose()` | - | Changes the current idle or sitting pose. |
| `GetEmoteFromCommand(command: string)` | number | The emote id of a chat command, or 0. |
| `HasEmote(emoteId: number)` | boolean | Whether you know the emote. |
| `GetNumEmotes()` | number | The number of known emotes. |
| `GetEmoteInfo(index: number)` | table or nil | `{ id, name, command, icon }`, 1-based. |
| `PickupEmote(emoteId: number)` | - | Puts an emote on the cursor. |

### Class ChannelInfo

| Field | Type | Description |
|---|---|---|
| `id` | number | Server id |
| `name` | string | Name |
| `flags` | number | Bit mask of channel flags |

## Party

Availability: game. Party indices are 1-based and do not include yourself.

| Function | Returns | Description |
|---|---|---|
| `GetPartySize()` | number | The number of other members. |
| `HasPartyMember(index: number)` | boolean | Whether there is a member. |
| `GetPartyMemberName(index: number)` | string | The name, or an empty string. |
| `GetPartyLeaderIndex()` | number | The index of the leader. 0 when you lead or have no party. |
| `IsPartyLeader()` | boolean | Whether you lead the party. |
| `InviteByName(name: string)` | - | Invites a player. |
| `UninviteByName(name: string)` | - | Removes a member. |
| `AcceptGroup()` | - | Accepts an invitation. |
| `DeclineGroup()` | - | Declines an invitation. |
| `LeaveParty()` | - | Leaves the party. |
| `DisbandParty()` | - | Dissolves the party. |
| `ResetInstances()` | - | Asks the server to reset your dungeon instances. |
| `SendPing()` | - | Pings the unit or the ground under the mouse for the party. Exists only after the first world entry. |

## Friends

Availability: game. `index` is 0-based.

| Function | Returns | Description |
|---|---|---|
| `RequestFriendList()` | - | Requests the list. The answer is `FRIEND_LIST_UPDATE`. |
| `GetNumFriends()` | number | The number of friends. |
| `GetFriendInfo(index: number)` | FriendInfo or nil | A friend. |
| `IsFriend(name: string)` | boolean | Whether a player is your friend. |
| `FriendInviteByName(name: string)` | - | Sends a friend request. |
| `GetPendingInviter()` | string | The player whose request is open. |
| `AcceptFriend()` | - | Accepts the open request. |
| `DeclineFriend()` | - | Declines the open request. |
| `RemoveFriendByName(name: string)` | - | Removes a friend. |

### Class FriendInfo

| Field | Type | Description |
|---|---|---|
| `name` | string | Name |
| `level` | number | Level |
| `className` | string | Class name from the game data, not localized |
| `raceName` | string | Race name from the game data, not localized |
| `online` | boolean | Whether the friend is online |

## Guild

Availability: game. `index` is 0-based.

| Function | Returns | Description |
|---|---|---|
| `IsInGuild()` | boolean | Whether you are in a guild. |
| `GetGuildName()` | string | The guild name. |
| `GetGuildMOTD()` | string | The message of the day. |
| `GuildSetMOTD(text: string)` | - | Changes the message of the day. |
| `GuildRoster()` | - | Requests the member list. The answer is `GUILD_ROSTER_UPDATE`. |
| `GetNumGuildMembers()` | number | The number of members. |
| `GetNumRanks()` | number | The number of ranks. |
| `GetGuildMemberInfo(index: number)` | GuildMemberInfo or nil | A member. |
| `IsGuildLeader()` | boolean | Whether you lead the guild. |
| `CanGuildInvite()` | boolean | Whether you can invite. Currently only the leader. |
| `CanGuildRemove()` | boolean | Whether you can remove members. Currently only the leader. |
| `CanGuildPromote()` | boolean | Whether you can promote. Currently only the leader. |
| `CanGuildDemote()` | boolean | Whether you can demote. Currently only the leader. |
| `CanGuildSetMOTD()` | boolean | Whether your rank can change the message of the day. |
| `GuildInviteByName(name: string)` | - | Invites a player. |
| `GuildUninviteByName(name: string)` | - | Removes a member. |
| `GuildPromoteByName(name: string)` | - | Promotes a member. |
| `GuildDemoteByName(name: string)` | - | Demotes a member. |
| `GuildSetLeaderByName(name: string)` | - | Makes a member the leader. |
| `AcceptGuild()` | - | Accepts an invitation. |
| `DeclineGuild()` | - | Declines an invitation. |
| `GuildLeave()` | - | Leaves the guild. |
| `GuildDisband()` | - | Dissolves the guild. |

### Class GuildMemberInfo

| Field | Type | Description |
|---|---|---|
| `name` | string | Name |
| `rank` | string | Rank name |
| `rankIndex` | number | Rank index |
| `level` | number | Level |
| `className` | string | Class name |
| `raceName` | string | Race name |
| `online` | boolean | Whether the member is online |

## Pets

Availability: game. A *persistent* pet is stored with the character. *Temporary* pets are short-lived summons.

| Function | Returns | Description |
|---|---|---|
| `HasPetUI()` | boolean | Whether you have any pet. |
| `HasPersistentPet()` | boolean | Whether you have a persistent pet. |
| `HasTemporaryPets()` | boolean | Whether you have temporary pets. |
| `PetAttack()` | - | Orders an attack on your target. |
| `PetFollow()` | - | Orders the pet to follow. |
| `PetStay()` | - | Orders the pet to stay. |
| `PetSetStrategy(strategy: number)` | - | 0 assist, 1 passive. |
| `GetPetStrategy()` | number | The current strategy. |
| `GetNumPetSpells()` | number | The number of pet spells. |
| `GetPetSpell(index: number)` | Spell or nil | A pet spell, 0-based. |
| `PetCastSpell(index: number)` | - | Orders the pet to cast a spell, 0-based. |
| `GetPetSpellCooldown(index: number)` | number | Remaining cooldown in seconds. |
| `GetPetSpellCooldownDuration(index: number)` | number | Whole cooldown in seconds. |
| `GetPetLevelMode()` | number | 0 the pet has its own level, 1 it uses your level. |
| `GetPetXp()` | number, number | Experience of the pet, and what the next level needs. |
| `CanRenamePet()` | boolean | Whether you can rename the pet. |
| `PetRename(name: string)` | - | Renames the pet. |
| `PetDismiss()` | - | Dismisses the pet. |

## World, map and minimap

Availability: game.

| Function | Returns | Description |
|---|---|---|
| `GetZoneText()` | string | The current zone. |
| `GetSubZoneText()` | string or nil | The current sub-zone. |
| `GetGameTime()` | number, number | Hour and minute of the game world. |
| `ReviveMe()` | - | Releases your dead character and revives it at its bind location. |
| `AcceptRevive()` | - | Accepts a revival by another player. |
| `DeclineRevive()` | - | Declines it. |
| `GetMinimapZoomLevel()` | number | The zoom level. Higher is closer. |
| `GetMinimapMinZoomLevel()` | number | The lowest level. |
| `GetMinimapMaxZoomLevel()` | number | The highest level. |
| `SetMinimapZoomLevel(level: number)` | - | Sets the level within the limits. |
| `GetMinimapObjectsAt(u: number, v: number)` | table | Array of `{ type, name }` at a position of the minimap, 0 to 1. Types: `"party"`, `"guild"`, `"questgiver"`, `"questarea"`. |
| `WorldMapHasMap()` | boolean | Whether there is a map of the current world. |
| `WorldMapGetMapName()` | string | The name of the map. |
| `WorldMapOnOpened()` | - | Call it when the window opens. Centres the map on you. |
| `WorldMapCenterOnPlayer()` | - | Centres the map on you. |
| `WorldMapShowWholeMap()` | - | Zooms out to the whole map. |
| `WorldMapZoomIn()` | - | Zooms in one step. |
| `WorldMapZoomOut()` | - | Zooms out one step. |
| `WorldMapGetHoverInfo()` | table or nil | `{ zone, subZone, level, x, y, members }` under the mouse. `x` and `y` are percentages. `members` is an array of `{ name, type }`. |
| `WorldMapGetPlayerInfo()` | table or nil | `{ zone, x, y }` of your character. |

## Cutscenes

Availability: game. These functions are registered when the client enters the world for the first time. They do not exist on the login screen before that.

| Function | Returns | Description |
|---|---|---|
| `IsCutscenePlaying()` | boolean | Whether a cutscene is running. |
| `GetCutsceneFade()` | number | The strength of the black fade, 0 to 1. |
| `GetCutsceneSubtitle()` | string | The current subtitle, or an empty string. |
| `IsCutsceneSkipHintVisible()` | boolean | Whether to show how to skip. |

## Bug reports and subsystems

Availability: game. A subsystem is a feature that the server can switch off at run time.

| Function | Returns | Description |
|---|---|---|
| `IsSubsystemAvailable(name: string)` | boolean | Whether a subsystem is on. Names: `"BUG_REPORT"`, `"FRIENDS"`, `"GUILD"`, `"PETS"`. |
| `GetSubsystemStatus(name: string)` | string | `"AVAILABLE"` or `"UNAVAILABLE"`. |
| `SubmitBugReport(subjectType: string, subjectId: number, subjectGuid: string, subjectName: string, comment: string)` | boolean | Sends a bug report. `false` when the client rejects the input. The answer is `BUG_REPORT_RESULT`. |

`subjectType` is `"generic"`, `"item"`, `"spell"`, `"creature"`, `"quest"`, `"aura"` or `"object"`.

## See also

- [UI Events](UI-Events): the events that scripts react to
- [Frame UI](Frame-UI): layouts, templates, styles and frame types
- [Input Bindings](Input-Bindings): keys and actions
- [Console Variables](Console-Variables): settings for `GetCVar` and `SetCVar`
- [game_script.cpp](https://github.com/Kyoril/mmo/blob/develop/src/mmo_client/game_script.cpp) and [frame_mgr.cpp](https://github.com/Kyoril/mmo/blob/develop/src/shared/frame_ui/frame_mgr.cpp): the main registrations
