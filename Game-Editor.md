The game editor (`mmo_edit`) is the tool for all content work: worlds, spawns, materials, meshes, particles, spells, creatures, quests and other game data. This page explains how to build, configure and start it, and what each part does. It is for content creators and for developers who need test content.

![World editor showing a road through a valley](images/editor-world.jpg)
*The world editor with a road in the sample game and the World Settings panel.*

## Prerequisites

- A Windows build environment, see [Building from Source](Building-from-Source).
- The `data/client` and `data/editor` submodules.
- ASSIMP. The editor uses it to import models.

## Build and start the editor

1. Configure the build with the editor enabled:

   ```powershell
   cmake -S . -B build -DMMO_BUILD_CLIENT=ON -DMMO_BUILD_EDITOR=ON
   ```

2. Build the target:

   ```powershell
   cmake --build build --config Release -t mmo_edit
   ```

3. Start `mmo_edit.exe` from the folder that contains your `config` folder, for example `bin/Release`. The editor resolves its configuration file and all configured paths relative to the working directory.

## Configure the paths

The editor reads `config/model_editor.cfg`. If the file does not exist, the editor writes one with default values. The defaults do not match the layout of the repository, so set the three paths once.

This example works when the editor runs in `bin/Release`:

```text
version = 1

data = (
	assetRegistryPath = "../../data/client"
	projectPath = "../../data/editor/data"
	clientDataPath = "../../data/client/ClientDB"
)
```

| Key | Meaning |
|---|---|
| `assetRegistryPath` | Root folder of the assets shown in the asset browser |
| `projectPath` | Folder with the game data project (`project.txt` and the `.data` files) |
| `clientDataPath` | Target folder of **Export to Client** |
| `itemDisplayPreviewCharacter` | Optional character asset (`.char`) that wears items in the item display preview |

## Main window

The toolbar has three buttons:

| Button | Effect |
|---|---|
| **Save All** | Saves the game data project and every open asset editor |
| **Export to Client** | Copies the data files that the client needs to `clientDataPath` |
| **Data Navigator** | Opens the list of all data editors |

The menus are:

| Menu | Content |
|---|---|
| **File** | Exit |
| **View** | Opens and closes every window, including those without a toolbar button |
| **Localization** | Exports all translatable texts of the game data to a JSON file and imports them again |
| **Tools** | Batch operations, for example **Rebuild All Materials** |

> [!WARNING]
> Changes to game data stay in memory until you select **Save All**. Importing translations saves the project at once.

## Asset browser

![Asset browser below the world editor](images/editor-asset-browser.jpg)
*The asset browser below a world in Spawn Editor mode.*

The asset browser shows the content of the asset folder with thumbnails.

- Filter the folder tree with **Filter folders...** and the current folder with **Search assets...**.
- Click an asset to open its editor.
- Drag an asset into a viewport to place it, or onto an asset field to assign it.
- Right-click an asset to add it to the favorites, to delete it, or to run an action such as **Create Material Instance**.
- Right-click an empty area to create a new asset.

### Import files

1. Select the target folder in the asset browser.
2. Drag the files from the Windows Explorer onto the editor window.

| Kind | Formats |
|---|---|
| Textures | `.png`, `.jpg`, `.psd`, `.tga`, `.bmp` |
| Models | `.fbx`, `.gltf`, `.glb` |

## Asset editors

| Editor | File type | Use it to |
|---|---|---|
| World | `.hwld` | Build terrain, place objects, spawns, water, fog and area triggers |
| World model | `.hwmo` | Build buildings and caves from meshes, rooms, portals and lights |
| Prop kit | `.hkit` | Furnish the inside of a building, see [prop kits](https://github.com/Kyoril/mmo/blob/develop/docs/world-model-prop-kits.md) |
| Mesh | `.hmsh` | Assign materials, edit collision and attached sounds, import animations |
| Character | `.char` | Define a customizable character model |
| Texture | `.htex` | Inspect a texture and change its settings |
| Material, material function | `.hmat`, `.hmf` | Build shaders as node graphs |
| Material instance | `.hmi` | Change the parameters of a material without a new shader |
| Particle system | `.hpar` | Build effects, see [the particle system](https://github.com/Kyoril/mmo/blob/develop/docs/particle_system.md) |
| Color curve | `.hccv` | Edit colors over time |
| Global shader parameters | `.hgsp` | Edit values that several materials share |
| PCG graph, PCG control type | `.hpcgg`, `.hctl` | Generate content, see [Procedural Content](Procedural-Content) |

![The material editor](images/editor-material.jpg)
*A material as a node graph.*

## Data editors

The **Data Navigator** lists the data editors by category. Use its search box to find one quickly.

| Category | Editors |
|---|---|
| Gameplay | Spells, Quests, Items, Item Classes, Item Subclasses, Spell Range Types, Aura Stacking Categories, Lock Types, Triggers, Conditions |
| Characters | Creatures, Classes, Unit Classes, Attributes, Races, Proficiencies, Skills, Pets, Talents, Factions, Faction Templates |
| Visuals | Animations, Animation Profiles, Spell Visualizations, Models, Item Displays, Object Displays |
| World | Maps, Objects, Zones |
| Miscellaneous | Sounds, Unit Loot, Trainers, Vendors, Gossip, Combat Settings, Variables, Chat Channels, Emotes |

The editors for surface types, water profiles, environment profiles, loading tips and cutscenes are in the **View** menu only.

Most data editors have the same layout. The list on the left shows ID and name and has a search box. The details are on the right. **+ Add New** creates an entry, a **Duplicate** button copies one where the editor supports it, and **Remove Selected** deletes it.

## World editor

Click a `.hwld` file in the asset browser to open a world. The viewport is in the center. The **Details** panel on the side has the **Mode** list, the **Save** button and the properties of the selection.

### Edit modes

| Mode | Use it to |
|---|---|
| None | Look around without editing |
| Static Map Entities | Place, move and delete meshes and world models |
| Terrain | Sculpt, smooth, flatten and paint; assign zones; vertex shading; holes; water; copy and move regions |
| Spawn Editor | Place creatures and objects, see [Creating an NPC](Creating-an-NPC) |
| Sky | Preview the time of day and shadow settings |
| Area Triggers | Place volumes that run triggers, hurt players or lift gliders |
| Fog Volumes | Place local fog |
| Atlas | Edit the places and roads of the world atlas |
| Procedural | Place controls and graph instances, see [Procedural Content](Procedural-Content) |
| Foliage | Paint and erase foliage |
| Navigation | Display the navigation mesh of a map |

Terrain mode has its own tools list. Water painting is one of those tools, and `F3` and `F6` need a world with terrain.

### Camera and shortcuts

| Input | Action |
|---|---|
| Hold a mouse button + `W` `A` `S` `D` | Move the camera |
| Hold a mouse button + `Q` / `E` | Move down / up |
| Mouse wheel | Change the camera speed |
| `Shift` or `Ctrl` + mouse wheel | Change the brush of the active mode |
| `F` | Focus the selection |
| `1` / `2` / `3` | Translate / rotate / scale |
| `4` | Switch between local and world space |
| `G` | Toggle the terrain wireframe |
| `Delete` | Delete the selection |
| Hold `Alt` while you use the gizmo | Duplicate the selected object |
| `F1` | No mode |
| `F2` | Static Map Entities |
| `F3` | Terrain |
| `F4` | Spawn Editor |
| `F5` | Sky |
| `F6` | Terrain, water painting |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo region and stamp operations in Terrain mode |

> [!NOTE]
> `Z` moves the last selected object to the world origin, also while `Ctrl` is held. Clear the selection before you undo a terrain operation.

### Bakes

The viewport toolbar has two bakes. Run them after you change terrain:

- **Generate Minimaps** renders the minimap tiles and then the [world map](https://github.com/Kyoril/mmo/blob/develop/docs/world-map.md) art.
- **Generate Terrain LOD** bakes the simplified terrain that the client draws in the distance.

The navigation mesh is built outside the editor with `nav_builder`, see [Command-Line Tools](Command-Line-Tools). Rebuild it when you change terrain, buildings or other solid objects.

## Unattended jobs

Started with an option, `mmo_edit` runs one job with a hidden window and exits. Add `--show-window` to see the window. Close a running editor first.

| Option | Job |
|---|---|
| `--import-texture <folder> <image>...` | Imports textures |
| `--import-fbx <folder> <model>...` | Imports models |
| `--bake-terrain-lod <world.hwld>` | Bakes distant terrain |
| `--bake-worldmap <world.hwld>` | Bakes the world map art |
| `--apply-prop-kit <job.json>` | Writes and assigns prop kits |
| `--bake-section <world.hwld>` | Bakes a PCG section |
| `--pcg-rebuild <world.hwld>` | Rebuilds procedural content |

The full list is at the top of [mmo_edit.cpp](https://github.com/Kyoril/mmo/blob/develop/src/mmo_edit/mmo_edit.cpp).

## Check the result

1. Start the editor. The asset browser shows the folders of `data/client`.
2. Open **Data Navigator > Creatures**. The list contains entries.

## Troubleshooting

| Problem | Cause and solution |
|---|---|
| The editor shows "Failed to load project" and exits | `projectPath` does not point to the folder that contains `project.txt`. Correct the path and check that the `data/editor` submodule is present. |
| The asset browser is empty | `assetRegistryPath` is wrong, or the `data/client` submodule is missing. |
| A new configuration file appears in an unexpected folder | You started the editor from a different working directory. |

## See also

- [Game Data](Game-Data)
- [Creating a Spell](Creating-a-Spell)
- [Creating an NPC](Creating-an-NPC)
- [Procedural Content](Procedural-Content)
- [Command-Line Tools](Command-Line-Tools)
