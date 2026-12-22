Procedural content generation (PCG) builds parts of a world from a few hand-placed shapes: forests, roads, rivers, fields and cliffs. This page explains the concepts and the workflow in the world editor. It is for world builders and for developers who extend the node library.

![A procedurally generated oasis](images/pcg-oasis.jpg)
*An oasis generated from one control.*

## Concepts

| Concept | File | Meaning |
|---|---|---|
| Control type | `.hctl` | Describes a kind of shape and its properties, for example *Road* with a width |
| Control | `.hpcgc` | A placed shape in a world. It builds nothing by itself. |
| Graph | `.hpcgg` | Rules that turn controls into terrain, water, paint and objects |
| Graph instance | `.hpcg` | An area of a world that runs a graph over the controls inside it |
| Section | `.hsec` | A hand-built piece of road, cliff or fence that is repeated along a path |
| Biome | a folder | Control types, graphs and sections that belong together |

```mermaid
flowchart LR
    Type["Control type"] --> Control["Placed controls"]
    SectionWorld["Section world"] -->|"Bake"| Section["Section"]
    Control --> Instance["Graph instance"]
    Graph["Graph"] --> Instance
    Section --> Instance
    Instance -->|"Rebuild"| Terrain["Terrain height<br/>and paint"]
    Instance -->|"Rebuild"| Water["Water"]
    Instance -->|"Rebuild"| Props["Meshes"]
```

All PCG files are in `data/client/Editor/Pcg` and are used by the editor only. The result of a rebuild is normal world data, so the game client and the servers do not know about PCG. The same input and the same seed always produce the same result.

A graph instance owns what it generates. A rebuild replaces its own content and does not touch objects that you placed by hand.

## Generate a landscape

1. Open a world in the [game editor](Game-Editor) and select the mode **Procedural**.
2. Choose a biome in the **Biome** list. The repository contains `FalwynForest`.
3. Select **New Control** and choose a type. The control appears in the center of the viewport.
4. Move the points of the shape. Click the diamond in its center, or select **Transform whole control**, to move, rotate or scale it as a whole.
5. Edit its properties in the details panel.
6. Select **New Graph Instance** and choose a **Graph**. Edit the border of its area so that it contains the controls. Graph instances must not overlap.
7. Select **Rebuild**.
8. Save the world.

Enable **Live Rebuild** to rebuild in the background after every edit.

![A generated forest with a stream](images/pcg-stream.jpg)
*A generated stream with its banks.*

![Dense forest with a clear path in the middle](images/pcg-forest.jpg)
*A generated forest that leaves a path free.*

### Control types of the sample biome

| Shape | Types |
|---|---|
| Closed loop | ForestArea, Lake, Exclusion, TowerForest, TowerLake |
| Open spline | Road, River, CliffEdge, ValleyWall, RuinLine |
| Rectangle | Field, WheatField |
| Point | Island |

An *Exclusion* keeps an area free of generated objects. Fields and their gates have their own [authoring guide](https://github.com/Kyoril/mmo/blob/develop/docs/pcg-fields.md).

![A generated field with a fence](images/pcg-field.jpg)
*A field with an edge section as its fence.*

### Options of a graph instance

| Option | Meaning |
|---|---|
| Seed, **Randomize** | Changes all random decisions |
| Parameters | Values that the graph offers for adjustment. **Reset** returns to the default. |
| Border fade | Distance over which terrain changes fade out towards the border |
| Point limit | Most points that one node may create |

## Edit a graph

Click a `.hpcgg` file to open the graph editor. Right-click the canvas or use the palette to add nodes. Drag from pin to pin to connect them.

| Category | Nodes |
|---|---|
| Input | Get Controls, Graph Parameters, Get Region |
| Sampler | Sample Spline, Sample Area, Sample Terrain Surface |
| Point | Transform Points, Density Noise, Attribute Math, Copy Attributes from Control |
| Filter | Filter by Tag, Filter by Attribute, Filter by Terrain, Density Filter, Self Prune |
| Spatial | Difference, Intersection, Distance To |
| Terrain | Terrain Noise, Raise Along Spline, Carve Along Spline, Paint Splat, Water Area, River |
| Sections | Lay Section Along Spline, Lay Section Along Loop |
| Spawners | Spawn Meshes, Stamp Section at Points |

A typical chain gets controls by tag, samples points inside them, filters the points and spawns meshes:

```mermaid
flowchart LR
    Get["Get Controls<br/>tag: forest"] --> Sample["Sample Area"]
    Sample --> Slope["Filter by Terrain"]
    Slope --> Diff["Difference"]
    Excl["Get Controls<br/>tag: exclusion"] --> Diff
    Diff --> Prune["Self Prune"]
    Prune --> Spawn["Spawn Meshes"]
```

- To make a setting adjustable per instance, declare a graph parameter and enter its name with a dollar sign as the value of the setting, for example `$density`.
- The eye on a node shows its output in the open world.
- After a rebuild, every node shows its run time and whether its result came from the cache.
- The editor marks nodes with problems, such as an unknown parameter or a missing input.
- **Rebuild** in the world always uses the saved graph. Save the graph first.

## Build a section

A section is a small world with one or more variants of a piece, side by side.

1. In the asset browser, select **New Section...** in the context menu and enter a name.
2. Build the piece in the new world with terrain, paint and meshes.
3. In the panel **Section**, use **Add Variant** for more variations. Variants are chosen at random when the section is laid. Corner variants are used at sharp turns.
4. Add rules for props if some of them should appear only sometimes or be swapped with others.
5. Select **Bake**. This writes the `.hsec` file.

You can lay a baked section without a graph. Choose it in the **Procedural** mode and select **New Section Path** or **New Section Loop**.

After you change a section, bake it again and rebuild the graph instances that use it.

## Unattended builds

| Command | Effect |
|---|---|
| `mmo_edit --bake-section <world.hwld>` | Bakes the section of a section world |
| `mmo_edit --pcg-rebuild <world.hwld>` | Rebuilds the procedural content of a world |
| `mmo_edit --pcg-rebuild <world.hwld> --id <id>` | Rebuilds one control. The ID is shown in the control list. |

## For developers

The library is in [src/shared/pcg](https://github.com/Kyoril/mmo/tree/develop/src/shared/pcg). It does not depend on the editor. To add a node:

1. Fill a `NodeTypeDef` with type name, category, pins, settings and an execute function in one of the `nodes_*.cpp` files in [src/shared/pcg/graph](https://github.com/Kyoril/mmo/tree/develop/src/shared/pcg/graph).
2. Register it in the matching `Register...Nodes` function.
3. Declare in `contextDeps` every part of the context that the node reads. Otherwise the cache returns old results.
4. Keep the function deterministic. Use the seed that the node receives.

## Check the result

1. Rebuild and look for warnings in the details panel of the graph instance.
2. Rebuild again without a change. The result has to be identical.
3. Rebuild the navigation mesh and the minimaps before you play on the changed area, see [Game Editor](Game-Editor#bakes).

## Troubleshooting

| Problem | Solution |
|---|---|
| **New Control** is disabled | No biome is active. Choose one in the **Biome** list. |
| A new graph instance is refused | Its area overlaps another graph instance. |
| A control has no effect | It is outside the area of the graph instance, or the graph does not use its tags. |
| A control is listed in red | Its control type is missing or invalid. |
| Changes of a graph have no effect | Save the graph, then rebuild. |

## See also

- [Game Editor](Game-Editor)
- [Rendering Pipeline](Rendering-Pipeline)
- [Command-Line Tools](Command-Line-Tools)
- [PCG fields: authoring guide](https://github.com/Kyoril/mmo/blob/develop/docs/pcg-fields.md)
