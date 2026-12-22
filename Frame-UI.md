Frame UI is the library that draws and runs the user interface: windows, buttons, text, tooltips and the frame that contains the 3D world. This page explains its concepts and file formats and builds a small window step by step. It is for everyone who changes the interface or extends the library.

The code is in [`src/shared/frame_ui`](https://github.com/Kyoril/mmo/tree/develop/src/shared/frame_ui). The interface files are in the [`mmo-data`](https://github.com/Kyoril/mmo-data/tree/master/Interface) repository, checked out at `data/client/Interface`.

## Concepts

- A **frame** is a node in a tree. It has a name, a size, anchors, properties, event handlers and children.
- A frame's **imagery** describes how it looks, separately for each *state* (for example `Normal` and `Hovered`).
- A **renderer** decides which state is active and draws its imagery.
- **XML** files define frames, layout and imagery. **Lua** files contain behaviour. **TOC** files list what to load.

```mermaid
classDiagram
    FrameManager --> Frame : owns the tree
    Frame o-- Frame : children
    Frame *-- Property
    Frame *-- StateImagery
    Frame *-- ImagerySection
    Frame --> FrameRenderer
    StateImagery *-- FrameLayer
    FrameLayer --> ImagerySection
    ImagerySection *-- FrameComponent
    FrameComponent <|-- TextComponent
    FrameComponent <|-- ImageComponent
    FrameComponent <|-- BorderComponent
    FrameRenderer <|-- DefaultRenderer
```

Drawing a frame selects a `StateImagery`, walks its layers in order, and renders the components of each referenced `ImagerySection`.

### Coordinates

Sizes and offsets use a virtual resolution of 3840 × 2160. The library scales them to the window. A width of 1920 therefore covers half the screen on any monitor.

## Files and load order

| File | Purpose |
|---|---|
| `Interface/GameUI/GameUI.toc` | In-game interface |
| `Interface/GlueUI/GlueUI.toc` | Login, realm list, character selection and creation |
| `Interface/SharedUI` | Options dialog and dropdown, used by both |
| `Interface/GameUI/GameTemplates.xml` | Shared templates: buttons, labels, title bar, side panel |
| `Interface/GameUI/GameParent.xml`, `GameParent.lua` | Root of the HUD and the window manager |
| `Interface/GameUI/Themes` | Theme files, see the [theme guide](https://github.com/Kyoril/mmo-data/blob/master/Interface/GameUI/Themes/README.md) |

### TOC files

A TOC file lists one file per line, relative to its own folder. Empty lines and lines starting with `#` are ignored. Entries can be `.xml`, `.lua` or another `.toc`. Each file loads only once.

### What happens when a file loads

1. The XML parser creates each frame as soon as it reads its element.
2. After the file is parsed, the Lua files from its `<Script>` elements run.
3. The inline `<Scripts>` handlers compile, so they can use functions from those Lua files.
4. When the whole TOC has loaded, `OnLoad` runs from the root frame down to the children.

A frame that you reference in `inherits`, `parent` or `relativeTo` must therefore exist before the reference. The order in the TOC file matters.

## Frame types

Set the type with the `type` attribute. The default is `Frame`.

| Type | Purpose | Available in |
|---|---|---|
| `Frame` | Container, label, image | Library |
| `Button` | Clickable, optionally checkable (`Checkable`, `Checked`) | Library |
| `TextField` | Text input (`Masked`, `MultiLine`, `AcceptsTab`) | Library |
| `ProgressBar` | Bar with `Progress` from 0 to 1, smoothing and a loss trail | Library |
| `ScrollBar`, `Thumb` | Scroll bar and its handle | Library |
| `ScrollingMessageFrame` | Message list, used by the chat | Library |
| `ComboBox` | Dropdown selection | Library |
| `Line` | Line between two points | Library |
| `StageBackdrop` | Painted backdrop that follows the camera of a model frame | Library |
| `Model`, `UnitModel` | 3D model, or the model of a unit | Client |
| `Minimap`, `WorldMap` | Map views | Client |
| `Cooldown` | Cooldown sweep | Client |
| `World` | The 3D world | Client, in game |

The client replaces `ProgressBar` with a version that can fill the bar with a material (`FillMaterial`).

## Renderers

| Renderer | States | Fallback |
|---|---|---|
| `DefaultRenderer` | `Enabled`, `Disabled` | `Enabled` |
| `ButtonRenderer` | `Normal`, `Hovered`, `Pushed`, `Disabled` | `Normal` |
| `CheckboxRenderer` | Button states, plus the same names with the suffix `Checked` | `Normal` or `NormalChecked` |
| `TextFieldRenderer` | `Enabled`, `Disabled`, and `Caret` for the cursor | `Enabled` |
| `ComboBoxRenderer` | `Normal`, `Hovered`, `Disabled` | `Normal` |

The client adds `ModelRenderer` for models and `WorldRenderer` for the world. A `ProgressBar` draws itself and uses the states `Enabled`, `Disabled`, `Progress`, `Trail`, `Overlay` and `OverlayDisabled`.

A frame without a renderer draws nothing itself, but its children still appear.

## XML reference

The root element is `UiLayout`.

### Frame attributes

| Attribute | Meaning |
|---|---|
| `name` | Unique name. The frame becomes a global Lua variable with this name |
| `type` | Frame type. Ignored if the frame inherits from another one |
| `inherits` | Template to copy |
| `parent` | Parent frame. Nested frames use the enclosing frame |
| `renderer` | Renderer name |
| `setAllPoints` | `true` anchors all four edges to the parent |
| `id` | Number that scripts read as `frame.id` |
| `frameLevel` | Draw order among siblings. Higher levels draw later |

### Layout

`Area` contains the size and the anchors:

```xml
<Area>
	<Size><AbsDimension x="800" y="420" /></Size>
	<Anchor point="H_CENTER" />
	<Anchor point="TOP" relativeTo="OtherFrame" relativePoint="BOTTOM" offset="16" />
</Area>
```

An anchor ties one edge or centre line of the frame to an edge of another frame.

- Points: `TOP`, `RIGHT`, `BOTTOM`, `LEFT`, `H_CENTER`, `V_CENTER`.
- Without `relativeTo` the anchor uses the parent. Without `relativePoint` it uses the same point.
- Positive offsets move right and down.
- Two opposite anchors stretch the frame, so you can leave out that dimension.

### Properties

`<Property name="..." value="..." />` sets a property. Common ones exist on every frame:

| Property | Meaning |
|---|---|
| `Text`, `Font`, `Color` | Content and text appearance |
| `Visible`, `Enabled` | State |
| `Clickable`, `MousePassThrough`, `Focusable` | Mouse and keyboard handling |
| `DragEnabled`, `DropEnabled` | Drag and drop |
| `ClippedByParent` | Clip the frame to its parent |
| `VisibleWhileUiHidden` | Stay visible while the interface is hidden |

You can also declare your own properties and bind imagery to them. Write `$Name` as a colour or alignment, or use `<PropertyValue property="Name" />` for the texture of an image. When Lua calls `frame:SetProperty("Name", value)`, the look changes. Declare a property before the `Visual` element that uses it.

Colours are hexadecimal `AARRGGBB` values.

### Imagery

```xml
<Visual>
	<ImagerySection name="Background">
		<BorderComponent texture="Interface/Example/Panel.htex" borderSize="32" />
	</ImagerySection>
	<ImagerySection name="Caption">
		<TextComponent horzAlign="CENTER" vertAlign="CENTER" color="$TextColor">
			<Area><Inset all="12" /></Area>
		</TextComponent>
	</ImagerySection>
	<StateImagery name="Enabled">
		<Layer>
			<Section section="Background" />
			<Section section="Caption" />
		</Layer>
	</StateImagery>
</Visual>
```

| Component | Attributes |
|---|---|
| `TextComponent` | `horzAlign` (`LEFT`, `CENTER`, `RIGHT`), `vertAlign` (`TOP`, `CENTER`, `BOTTOM`), `color`, `wrap` |
| `ImageComponent` | `texture`, `tint`, `tiling` (`HORZ`, `VERT`, `BOTH`) |
| `BorderComponent` | `texture`, `borderSize`, `tint`, and optionally the source corner sizes `leftSize`, `topSize`, `rightSize`, `bottomSize` |

Define a section before a `StateImagery` refers to it.

`<Visual inherits="Name" />` copies only the look of another frame. The game UI uses it for themes: windows refer to prototypes named `Theme...Visual`, and the active theme defines them.

### Fonts and animations

A top-level `<Font name="..." file="..." size="..." outline="..." shadowX="..." shadowY="..." />` element defines a named font.

`Animations` contains named animations that Lua starts with `frame:PlayAnimation("Name")`. A track animates `Opacity`, `PositionX`, `PositionY`, `Width`, `Height`, `ColorR`, `ColorG`, `ColorB` or `ColorA`, on the frame or on a child named in `target`.

```xml
<Animations>
	<Animation name="FadeIn" duration="0.3" loop="false">
		<Track property="Opacity">
			<Keyframe time="0" value="0" />
			<Keyframe time="0.3" value="1" />
		</Track>
	</Animation>
</Animations>
```

## Templates and inheritance

There is no separate template type. A frame without a parent is not part of the tree and never draws, so it can serve as a template.

`inherits` copies type, renderer, size, properties, imagery, handlers, animations and all children. It does not copy the anchors of the template itself. You can then override what you need.

- Copied children are renamed to `<NewFrame>_<Child>`. In the example below, the title bar is `HelloFrame_SidePanelTitleBar`.
- A handler that you declare replaces the inherited one. Call the template's Lua function yourself if you still need it.
- Lua does the same at run time with `Template:Clone()` and `parent:AddChild(clone)`. Lists and menus use this.

## Handlers and events

### Script handlers

Handlers sit inside `<Scripts>`. Each one is Lua code that returns a function.

| Handler | Arguments | Raised |
|---|---|---|
| `OnLoad` | `self` | Once, after the TOC has loaded |
| `OnUpdate` | `self, elapsed` | Every frame |
| `OnShow`, `OnHide` | `self` | Visibility changes |
| `OnClick` | `self, button` | Click. Return `false` to let the click pass through |
| `OnMouseDown` | `self, button` | Mouse button pressed |
| `OnEnter`, `OnLeave` | `self` | Mouse enters or leaves |
| `OnDrag`, `OnDrop` | `self, button, position` | Drag and drop |
| `OnTextChanged` | `self` | Text changed |
| `OnEnterPressed`, `OnTabPressed`, `OnSpacePressed`, `OnEscapePressed` | `self` | Key pressed in a focused frame |

The `<Events>` element is not supported.

### Game events

The client raises named events when game state changes. Register for them in `OnLoad`:

```lua
self:RegisterEvent("PLAYER_LEVEL_CHANGED", HelloFrame_Update);
```

The handler receives the frame, followed by the arguments of the event. In C++, `FrameManager::Get().TriggerLuaEvent("NAME", ...)` raises one. See [UI Events](UI-Events) for the list.

## Localization

Interface files contain keys instead of texts. The strings are in `Locales/Locale_<locale>/Localization.txt`:

```text
(key = "HELLO_TITLE", string = "Hello")
```

- The XML loader translates the value of the `Text` property. Other properties are not translated.
- Lua calls `Localize("KEY")`.
- `SetText` does not translate, because text can come from players.
- A missing key appears as the key itself.

Add every new key to all locales, at least as a placeholder.

## Example: a small window

The example adds a window that greets the player. It uses the side panel template, a game event, localized texts and a slash command.

### Prerequisites

- A checkout with the `data/client` submodule, see [Getting Started](Getting-Started).
- Optional: the `ui_test` tool, see [below](#preview-with-ui_test).

### Steps

1. Create `Interface/GameUI/HelloFrame.xml`:

   ```xml
   <?xml version="1.0" ?>
   <UiLayout>
   	<Script file="HelloFrame.lua" />

   	<Frame name="HelloFrame" inherits="SidePanelTemplate" parent="GameParent">
   		<Property name="Visible" value="false" />

   		<Area>
   			<Size><AbsDimension x="800" y="420" /></Size>
   			<Anchor point="LEFT" offset="16" />
   			<Anchor point="TOP" offset="300" />
   		</Area>

   		<Frame name="HelloFrameText" inherits="TextSmall">
   			<Property name="HorzAlign" value="CENTER" />
   			<Area>
   				<Anchor point="LEFT" offset="48" />
   				<Anchor point="RIGHT" offset="-48" />
   				<Anchor point="TOP" offset="150" />
   			</Area>
   		</Frame>

   		<Frame name="HelloFrameCloseButton" inherits="GlueButton">
   			<Property name="Text" value="OKAY" />
   			<Area>
   				<Anchor point="H_CENTER" />
   				<Anchor point="BOTTOM" offset="-40" />
   				<Size><AbsDimension x="320" y="88" /></Size>
   			</Area>
   			<Scripts>
   				<OnClick>
   					return function(self, button)
   						HideUIPanel(HelloFrame);
   					end
   				</OnClick>
   			</Scripts>
   		</Frame>

   		<Scripts>
   			<OnLoad>
   				return function(self)
   					HelloFrame_OnLoad(self);
   				end
   			</OnLoad>
   			<OnShow>
   				return function(self)
   					HelloFrame_Update(self);
   				end
   			</OnShow>
   		</Scripts>
   	</Frame>
   </UiLayout>
   ```

2. Create `Interface/GameUI/HelloFrame.lua`:

   ```lua
   UIPanelWindows["HelloFrame"] = { area = "left", pushable = 0 };

   SLASH_HELLOFRAME1 = "/helloframe";
   SlashCmdList["HELLOFRAME"] = function(msg)
   	HelloFrame_Toggle();
   end

   function HelloFrame_Toggle()
   	if (HelloFrame:IsVisible()) then
   		HideUIPanel(HelloFrame);
   	else
   		ShowUIPanel(HelloFrame);
   	end
   end

   function HelloFrame_OnLoad(self)
   	-- Connects the close button of the inherited title bar.
   	SidePanel_OnLoad(self);
   	self:GetChild(0):SetText(Localize("HELLO_TITLE"));

   	self:RegisterEvent("PLAYER_LEVEL_CHANGED", HelloFrame_Update);
   end

   function HelloFrame_Update(self)
   	local player = GetUnit("player");
   	if (not player) then
   		return;
   	end

   	HelloFrameText:SetText(string.format(Localize("HELLO_MESSAGE"), player:GetName(), player:GetLevel()));
   end
   ```

3. Add `HelloFrame.xml` to `Interface/GameUI/GameUI.toc`, before `ThemeLayout.lua`.

4. Add the texts to `Localization.txt` of every locale:

   ```text
   (key = "HELLO_TITLE", string = "Hello")
   (key = "HELLO_MESSAGE", string = "Welcome, %s. You are level %d.")
   ```

`ShowUIPanel` and `HideUIPanel` manage real windows. They place a window according to its entry in `UIPanelWindows` and move or close others. Use plain `Show()` and `Hide()` only for elements such as tooltips and overlays.

### Check the result

1. Start the client and enter the world, or run the `reload` [console command](Console-Commands) if you are in the world already.
2. Type `/helloframe` in the chat. The window appears on the left with your name and level.
3. Click **Okay** or the close button. The window disappears.

Localized texts load at startup. Restart the client after you change `Localization.txt`.

### Troubleshooting

| Symptom | Cause |
|---|---|
| Log: `Unable to find template frame` | The template loads later than your file, or its name is wrong |
| Log: `Failed to create Frame named` | Another frame already uses the name. Names are global |
| The window shows a key such as `HELLO_TITLE` | The key is missing in the current locale |
| A frame stays invisible | The renderer does not find a state it knows, or no renderer is set |

The messages appear in the console and in `Logs/Client.log`.

## Preview with ui_test

`ui_test` renders the interface outside the client with the same library. It replaces the game functions with mock data, reloads after each save, and writes a screenshot and a status file. It is available on Windows builds with the client enabled.

```powershell
cmake --build build --config Release -t ui_test
powershell -File tools/ui_test/ui_test.ps1 start -Scenario world
powershell -File tools/ui_test/ui_test.ps1 cmd "lua ShowUIPanel(HelloFrame)" "screenshot hello.png"
powershell -File tools/ui_test/ui_test.ps1 stop
```

Results are in `artifacts/ui_test`. `status.json` lists errors, undefined globals and game functions without a mock. The [`ui_test` README](https://github.com/Kyoril/mmo/blob/develop/tools/ui_test/README.md) explains scenarios, mocks and commands.

![Character window of the game interface](images/ui-character.jpg)
*The character window uses the same templates, properties and events.*

## Extend the library

| Goal | Where |
|---|---|
| New Lua function | `game_script.cpp`, or `FrameManager::Initialize` for frame methods. See [UI Lua API](UI-Lua-API) |
| New frame type | Derive from `Frame` and register it with `FrameManager::RegisterFrameFactory` |
| New renderer | Derive from `FrameRenderer` and register it with `FrameManager::RegisterFrameRenderer` |

Types that need the game belong into the client and are registered in `ClientUiRuntime`.

## See also

- [UI Lua API](UI-Lua-API)
- [UI Events](UI-Events)
- [Input Bindings](Input-Bindings)
- [Client Architecture](Client-Architecture)
- [`ui_test` README](https://github.com/Kyoril/mmo/blob/develop/tools/ui_test/README.md)
