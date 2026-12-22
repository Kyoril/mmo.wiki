This page is a reference for the command-line programs in the repository and for the custom file formats they work with. It is for content creators and developers. The tests have their own page, [Testing](Testing).

## Overview

| Tool | Purpose | Build option | Platform |
| --- | --- | --- | --- |
| [`hpak_tool`](#hpak_tool) | Packs and unpacks `.hpak` archives | `MMO_BUILD_TOOLS` | All |
| [`nav_builder`](#nav_builder) | Builds navigation data for a world | `MMO_BUILD_TOOLS` | All |
| [`nav_query`](#nav_query) | Answers path queries on navigation data | `MMO_BUILD_TOOLS` | All |
| [`terrain_tool`](#terrain_tool) | Imports, exports and previews terrain heightmaps | `MMO_BUILD_TOOLS` | All |
| [`update_compiler`](#update_compiler) | Prepares files for the launcher's updater | `MMO_BUILD_TOOLS` | All |
| [`mmo_cook`](#mmo_cook) | Compiles material shaders for a release | `MMO_BUILD_TOOLS` or `MMO_BUILD_CLIENT` | D3D11 shaders on Windows, Metal shaders on macOS |
| [`hlsl2msl`](#hlsl2msl) | Converts built-in shaders for Metal | Client or editor build | macOS |
| [`mmo_edit`](#mmo_edit-jobs) | Runs editor jobs without a visible window | `MMO_BUILD_EDITOR` | Windows |
| [`ui_test`](#ui_test) | Renders the UI outside the client | `MMO_BUILD_CLIENT` | Windows |
| [`e2e_client`](#e2e_client) | Runs Lua test scenarios against real servers | `MMO_BUILD_BOTS` | All |
| [`graphics_test`](#graphics_test) | Test window for the renderer | `MMO_BUILD_CLIENT` | Windows |

Build one tool with its target name. The programs are written to `bin/`, or to `bin/<configuration>/` with Visual Studio.

```powershell
cmake -S . -B build -DMMO_BUILD_TOOLS=ON
cmake --build build --config Release -t nav_builder
```

The examples on this page run from the repository root.

```mermaid
flowchart LR
    Ed["mmo_edit"] --> World["Worlds, meshes,<br/>textures, materials"]
    TT["terrain_tool"] --> World
    World --> Nav["nav_builder"]
    Nav --> NavData["Navigation data<br/>for the world server"]
    NavData --> NQ["nav_query"]
    World --> Cook["mmo_cook"]
    Cook --> Pack["hpak_tool"]
    Pack --> Upd["update_compiler"]
    Upd --> Launch["Files for the launcher"]
```

## hpak_tool

Packs a folder into an archive, extracts an archive, or prints its content.

| Option | Meaning |
| --- | --- |
| `-f`, `--file` | Archive file |
| `-d`, `--dir` | Folder to pack, or target folder for extraction |
| `-p`, `--pack` | Pack the folder into the archive |
| `-e`, `--extract` | Extract the archive into the folder |
| `-r`, `--raw` | Do not compress the files when packing |
| `--describe` | Print a description of the archive |

```powershell
bin/Release/hpak_tool -p -f Interface.hpak -d data/client/Interface
bin/Release/hpak_tool --describe -f Interface.hpak
bin/Release/hpak_tool -e -f Interface.hpak -d extracted
```

## nav_builder

Builds the navigation data that creatures use for pathfinding on the world server. Run it after you change terrain, buildings or collision of a world.

| Option | Meaning |
| --- | --- |
| `-d`, `--data` | Client data folder with the worlds |
| `-w`, `--world` | Name of the world. The tool reads `Worlds/<name>/<name>.hwld` |
| `-o`, `--out` | Output folder. The tool writes to its subfolder `nav` |
| `-p`, `--project` | Folder with the editor data. The tool reads the doors of the world from it |
| `--no-doors` | Build without doors. Only for experiments |
| `-j`, `--concurrency` | Number of threads |
| `-l`, `--log-level` | `error`, `warning`, `info` (default) or `debug` |

```powershell
bin/Release/nav_builder -d data/client -w Development -o data/editor -p data/editor/data
```

You have to pass either `--project` or `--no-doors`. Without door information, closed doors would not block creatures. If a build fails, the tool does not write the `.map` file. Fix the reported error and build again.

## nav_query

Loads navigation data and answers questions about it. Use it in scripts, for example to check that a patrol route is walkable.

| Option | Meaning |
| --- | --- |
| `-n`, `--nav` | Folder with the navigation data |
| `-w`, `--world` | Name of the world |

```powershell
bin/Release/nav_query -n data/editor/nav -w Development
```

After loading, the tool prints a line with `"ready":true`. It then reads one JSON request per line from standard input and answers with one JSON line each:

```json
{"op":"path","from":[10.0,5.0,20.0],"to":[40.0,5.0,25.0]}
```

| Operation | Question |
| --- | --- |
| `path` | Is there a path from `from` to `to`? |
| `on_mesh` | Is the point `at` on the navigation mesh, within `radius`? |

## terrain_tool

Converts between terrain pages and heightmap images. The images are 16-bit grayscale PNG files. A JSON file next to the image describes the position and the height range.

```text
terrain_tool import  --data <dir> --heightmap <png> --meta <json> [--world <name>] [--material <asset>]
                     [--splat <rgba.png>] [--water-level <height>] [--water-material <asset>]
terrain_tool export  --data <dir> --world <name> --pages x0,z0,x1,z1 --out <png> [--meta-out <json>]
terrain_tool preview --data <dir> --world <name> --pages x0,z0,x1,z1 --out <png> [--contours <units>] [--scale <n>]
```

| Command | Effect |
| --- | --- |
| `import` | Writes terrain pages from a heightmap. `--splat` adds the weights of the four texture layers |
| `export` | Writes the height of the given pages into an image and its description |
| `preview` | Renders a shaded relief image, optionally with contour lines |

> [!WARNING]
> `import` can overwrite existing terrain pages. Commit or back up the world first.

The Python scripts in [`tools/terrain_gen`](https://github.com/Kyoril/mmo/tree/develop/tools/terrain_gen) generate heightmaps for this tool. To shape terrain by hand, use the [Game Editor](Game-Editor).

## update_compiler

Creates the files that the updater of the launcher downloads.

| Option | Meaning |
| --- | --- |
| `-s`, `--source` | Folder that contains the file `source.txt` |
| `-o`, `--output` | Output folder |
| `-c`, `--compression` | `zlib` to compress the files |
| `-j`, `--threads` | Number of threads. `0` uses all hardware threads |

```powershell
bin/Release/update_compiler -s patch -o patch-output -c zlib -j 0
```

## mmo_cook

Compiles the shaders of all materials, so that a released client does not compile them itself. The [Release Pipeline](Release-Pipeline) runs this tool. For local work you do not need it.

| Command | Effect |
| --- | --- |
| `shaders --data <dir> --platform <D3D11 or METAL> --out <dir>` | Compiles the shaders for one platform into shader packs |
| `assemble --data <dir> --packs <dir>... --out <dir>` | Merges the packs of all platforms into the materials |
| `all --data <dir> --out <dir>` | Compiles for the current platform and writes a complete copy of the data |

`--github` formats messages for GitHub Actions. The exit code is 0 even if there are warnings, and 1 on errors.

## hlsl2msl

Converts one HLSL shader into a C++ header with Metal shader code. The macOS build calls it for the built-in shaders. You do not have to start it yourself.

```text
hlsl2msl <input.hlsl> <vs|ps|cs> <output.h> <symbol> [entry point]
```

## mmo_edit jobs

The [Game Editor](Game-Editor) can run single jobs from the command line. It opens no visible window, does the job and exits. The exit code is 1 if the job failed. Add `--show-window` to watch it.

### Import and assets

| Option | Effect |
| --- | --- |
| `--import-fbx <asset folder> <model>...` | Imports models. Accepts `--scale`, `--rotate`, `--offset`, `--tangents` and `--color-from-uv` |
| `--import-fbx-animations <skeleton.skel> <model>` | Adds animations to a skeleton. `--clip <take>=<name>` selects and renames single animations |
| `--import-texture <asset folder> <image>...` | Imports textures. Accepts `--normal` or `--grayscale`, `--compress`, `--height-map` and `--mipmaps` |
| `--rebuild-material <asset>` | Compiles a material again |
| `--resave-mesh <asset>` | Loads and saves a mesh in the current format |
| `--set-submesh-material <asset> <submesh> <material>` | Assigns a material to a part of a mesh |
| `--rebake-collision <asset>` | Bakes the collision of a mesh again |

### Worlds

| Option | Effect |
| --- | --- |
| `--capture-view <world.hwld> --view <x,y,z,yaw,pitch> --out <file.png>` | Renders an image of a world. Accepts more `--view` and `--out` pairs, `--size`, `--grass`, `--fog` and others |
| `--bake-minimaps <world.hwld>` | Creates the minimap images. `--only-stale` skips pages without changes, `--region minX,minZ,maxX,maxZ` limits the area |
| `--bake-worldmap <world.hwld>` | Creates the images and data of the world map |
| `--bake-terrain-lod <world.hwld>` | Creates the simplified terrain for large distances |

### Procedural content

| Option | Effect |
| --- | --- |
| `--pcg-rebuild <world.hwld>` | Generates the content of all procedural controls again, or of one with `--id <id>` |
| `--pcg-new-path <world.hwld> --points x,z;x,z --section <asset>` | Adds a path that repeats a section, such as a wall |
| `--pcg-new-control <world.hwld> --type <asset> --points x,z` | Places a control of the given type |
| `--pcg-delete <world.hwld> --id <id>` | Removes a control and everything it generated |
| `--new-section <name>`, `--bake-section <world.hwld>` | Creates and bakes a section |

These jobs save the world. See [Procedural Content](Procedural-Content) for the concepts.

```powershell
bin/Release/mmo_edit --import-texture Textures/Example C:/art/stone.png --compress --mipmaps
```

> [!TIP]
> `mmo_edit` is a program with a window, so PowerShell does not wait for it. Use `Start-Process -Wait -PassThru` if your script needs the exit code.

All options and their arguments are described in comments in [`mmo_edit.cpp`](https://github.com/Kyoril/mmo/blob/develop/src/mmo_edit/mmo_edit.cpp).

## ui_test

Renders the login UI or the in-game UI without the client and reloads it when a file changes. The script `tools/ui_test/ui_test.ps1` wraps the most common calls, see [Testing](Testing#ui-tests).

| Option | Meaning |
| --- | --- |
| `--game`, `--glue`, `--toc <file>` | The UI to load: in-game (default), login, or a file of your choice |
| `--scenario <name>` | Lua script from `tools/ui_test/scenarios` that prepares a window |
| `--size <width>x<height>` | Size of the window and the screenshot |
| `--locale <locale>` | Language of the UI |
| `--screenshot <file>` | Writes a screenshot and exits |
| `--no-watch` | Does not reload on file changes |

## e2e_client

Logs in to a realm with a character and runs a Lua scenario. The runner script `tools/e2e/e2e_run.ps1` normally starts it. Direct use helps when you debug a scenario against running servers.

| Option | Meaning |
| --- | --- |
| `-s`, `--script` | Lua scenario |
| `-c`, `--config` | Connection settings. Default: `e2e/runtime/e2e_client.json`, which the test scripts create |
| `--character`, `--class` | Character to use |
| `-t`, `--timeout` | Time limit in seconds |
| `--transcript` | File for the event log |
| `--smoke` | Stays connected for a while without a scenario |

## graphics_test

Opens a window with a test scene that uses the renderer of the engine. Use it to check changes to the renderer without servers. It loads models and textures from the client data. See [Rendering Pipeline](Rendering-Pipeline).

## Script tools

Many tools for content and checks are Python scripts in [`tools`](https://github.com/Kyoril/mmo/tree/develop/tools). Some useful ones:

| Script | Purpose |
| --- | --- |
| `tools/protocol_version_check.py` | Finds protocol changes without a new version, see [Network Protocol](Network-Protocol#protocol-versions) |
| `tools/shutdown_check.py` | Checks that the servers stop cleanly |
| `tools/gate/verify.ps1` | Runs the [quality gate](Testing#quality-gate) |

## File formats

Most content uses formats of its own. The editor creates and changes these files, so you rarely edit them by hand.

### Models, textures and effects

| Extension | Content | Code |
| --- | --- | --- |
| `.hmsh` | Mesh with submeshes, bone weights and collision | `src/shared/scene_graph/mesh_serializer.h` |
| `.skel` | Skeleton and animations | `src/shared/scene_graph/skeleton_serializer.h` |
| `.htex` | Texture | `src/shared/tex` |
| `.hmat` | Material: node graph, parameters and compiled shaders | `src/shared/graphics/material_serializer.h` |
| `.hmi` | Material instance: a material with changed parameters | `src/shared/scene_graph/material_instance_serializer.h` |
| `.hmf` | Material function, reusable in material graphs | `src/shared/material_graph` |
| `.hpar` | Particle system | `src/shared/scene_graph/particle_emitter_serializer.h` |
| `.hccv` | Color curve | `src/shared/graphics/color_curve.h` |
| `.char` | Appearance options of a character model | `src/shared/game/character_customization` |
| `.hgsp` | Global shader parameters | `src/shared/graphics/global_shader_parameters_serializer.h` |

### Worlds

A world is a file with a folder of the same name next to it. The folder contains the data of the terrain pages.

| Extension | Content | Code |
| --- | --- | --- |
| `.hwld` | World file | `src/mmo_client/world_deserializer.h` |
| `.tile` | Height, textures, holes and water of one terrain page | `src/shared/terrain_io` |
| `.tlod` | Simplified terrain page for large distances | `src/shared/terrain/far_terrain.h` |
| `.wobj` | One object placed in the world | `src/shared/game_common/world_entity_loader.h` |
| `.hfol` | Placed foliage of one page | `src/shared/game_common/world_foliage.h` |
| `.hfog` | Local fog volumes | `src/shared/game_common/world_fog_volumes.h` |
| `.hwmo` | World model, such as a building with rooms | `src/shared/scene_graph/world_model_serializer.h` |
| `.hkit` | Furniture and lights for a world model | `src/shared/scene_graph/prop_kit_serializer.h` |
| `.wmap` | Description of the zones on the world map | `src/shared/game/world_map.h` |
| `.map`, `.nav` | Navigation data: overview of a world, and one file per page | `src/shared/nav_mesh` |

### Procedural content

| Extension | Content |
| --- | --- |
| `.hpcgg` | Procedural graph |
| `.hctl` | Control type |
| `.hsec`, `.hsecdef` | Baked section and its definition |
| `.hpcg`, `.hpcgc` | Procedural controls placed in a world |

### Other files

| Extension | Content |
| --- | --- |
| `.hpak` | Archive with client files |
| `.data` | Static game data as Protocol Buffers, see [Game Data](Game-Data) |
| `.toc` | List of the files that belong to a UI, see [Frame UI](Frame-UI) |

## See also

- [Building from Source](Building-from-Source)
- [Game Editor](Game-Editor)
- [Testing](Testing)
- [Release Pipeline](Release-Pipeline)
- [Codebase Overview](Codebase-Overview)
