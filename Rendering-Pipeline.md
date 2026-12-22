This page describes how the client and the editor turn a scene into an image: the graphics abstraction, the deferred renderer and its passes, and the systems that feed it. It is for developers who work on rendering, materials or performance.

## Overview

| Library | Responsibility |
|---|---|
| [`graphics`](https://github.com/Kyoril/mmo/tree/develop/src/shared/graphics) | API-independent device, textures, buffers, shaders, materials |
| `graphics_d3d11`, `graphics_metal`, `graphics_null` | Backends |
| [`scene_graph`](https://github.com/Kyoril/mmo/tree/develop/src/shared/scene_graph) | Scene, nodes, cameras, lights, entities, particles, foliage, world models |
| [`terrain`](https://github.com/Kyoril/mmo/tree/develop/src/shared/terrain) | Terrain pages, tiles, batches and distant terrain |
| [`deferred_shading`](https://github.com/Kyoril/mmo/tree/develop/src/shared/deferred_shading) | `DeferredRenderer` and its passes with their shaders |
| [`material_graph`](https://github.com/Kyoril/mmo/tree/develop/src/shared/material_graph) | Node graph, material functions, shader builds and caches |

## Graphics backends

`GraphicsDevice` is an abstract singleton. Engine code never calls a graphics API directly.

| Backend | Used by |
|---|---|
| D3D11 | Client and editor on Windows |
| Metal | Client and editor on macOS |
| Null | Headless tools and tests, and platforms without a backend. It draws nothing |

The `gxApi` console variable overrides the choice in the client. An OpenGL value exists in the enumeration, but there is no OpenGL backend.

## Scene and render queue

`OctreeScene` stores nodes in an octree and collects everything visible to a camera. Visible objects put their renderables into the `RenderQueue`. The queue is divided into groups that are drawn in ascending order:

| Group | Value | Content |
|---|---|---|
| `Background` | 0 | Drawn before everything else |
| `SkiesEarly`, `SkiesClouds` | 5, 6 | Sky and clouds |
| `WorldGeometry1` | 25 | World geometry |
| `Main` | 50 | Default group |
| `TerrainGeometry` | 55 | Terrain |
| `Transparent` | 60 | First group of the forward pass |
| `SkiesLate` | 95 | Late sky objects |
| `Overlay` | 100 | Overlays |

Solid renderables are sorted by material when a collection is large enough, which reduces state changes. Transparent objects keep their own order.

## Frame order

`DeferredRenderer::Render` ([source](https://github.com/Kyoril/mmo/blob/develop/src/shared/deferred_shading/deferred_renderer.cpp)) runs the passes below. Lighting happens in linear HDR, and tone mapping is one of the last steps.

```mermaid
flowchart TD
    Update["Update scene graph, find lights"] --> Shadow["Shadow maps<br/>(cascades and fog map)"]
    Shadow --> Geo["Depth pre-pass and G-Buffer"]
    Geo --> Ao["SSAO"]
    Ao --> Contact["Contact shadows"]
    Contact --> Light["Deferred lighting<br/>(linear HDR)"]
    Light --> Fog["Volumetric fog"]
    Fog --> Copy["Scene colour copy"]
    Copy --> Ocean["Ocean"]
    Ocean --> Forward["Forward pass<br/>(transparent, particles, unlit)"]
    Forward --> Bloom["Bloom"]
    Bloom --> Tone["Tone mapping and colour grading"]
    Tone --> Under["Underwater effect<br/>(only when submerged)"]
    Under --> Up["Upscale to frame size"]
```

Upscaling is not part of `DeferredRenderer`. The client's `WorldRenderer` runs it on the finished image, then draws the result into the world frame.

> [!NOTE]
> Nothing before the tone mapping pass may tone map or gamma-encode its output. Materials in the forward pass write linear HDR when they run inside `DeferredRenderer`. Material previews and model frames in the UI run outside it and tone map in the material.

### G-Buffer

| Target | Content |
|---|---|
| Albedo | Base colour |
| Normal | World normal, linear depth in alpha |
| Material | Metallic, roughness, specular, ambient occlusion |
| Emissive | Emitted light |
| Depth | Hardware depth and stencil |

With `gxDepthPrepass 1` the scene is first drawn depth-only, so the G-Buffer pass shades each pixel only once.

### Shadows

The sun uses cascaded shadow maps. A pass runs only when the scene has a directional light that casts shadows.

| `ShadowQuality` | Cascades | Filter taps | Cascades at full resolution |
|---|---|---|---|
| 0 | 2 | 4 | 1 |
| 1 | 3 | 9 | 1 |
| 2 | 4 | 16 | 2 |

Cascades snap to their own texel grid, and the light direction moves in small steps (`ShadowLightStep`). Both keep shadow edges still while the camera and the sun move. The fog has its own small shadow map.

### SSAO and contact shadows

- **SSAO** darkens creases. It reads normal and depth from the G-Buffer and can run at half resolution.
- **Contact shadows** march a short ray toward the sun and fill the gap next to objects that shadow maps cannot resolve.

Both passes return a white texture when disabled, so the lighting shader needs no variants.

### Volumetric fog

`VolumetricFogPass` fills a camera-aligned 3D grid with fog density and scattered light in compute shaders. It accumulates the grid front to back and composites it over the scene. Beyond the grid, closed-form height fog continues. The pass covers sun shafts, point and spot lights, and fog volumes placed in the world editor.

The look comes from *environment profiles*, which zones reference. [Atmosphere rendering](https://github.com/Kyoril/mmo/blob/develop/docs/rendering-atmosphere.md) documents the grid, the fog model, the profile fields and the debug views.

### Bloom, tone mapping and grading

`BloomPass` builds a downsample and upsample chain from the HDR image. `TonemapPass` combines scene and bloom, then applies in this order:

1. Exposure (zone profile times `gxExposure`)
2. ACES tone curve and gamma
3. Colour filter, saturation and contrast of the zone
4. The zone's lookup table, cross-faded at zone borders
5. Dithering

[Colour grading](https://github.com/Kyoril/mmo/blob/develop/docs/color-grading.md) explains how to author a lookup table.

### Upscaling

`gxRenderScale` renders the 3D scene at a lower resolution. The UI always stays at native resolution. `gxUpscaleFilter` selects point, bilinear, bicubic or AMD FSR 1.0 upscaling. With `gxTargetFpsEnabled 1`, the client lowers the scale further while the frame rate is below its target.

## Scene content

### Terrain

A terrain page consists of 16 × 16 tiles and is about 533 m wide. Tiles have several levels of detail and stitch their edges to their neighbours. `TerrainBatch` merges tiles of a quarter page that share a base material into one draw call.

`FarTerrain` draws pages beyond the streamed area from baked low-resolution grids (`.tlod` files). `TerrainFarRadius` sets how many pages it covers.

![Forest landscape rendered by the engine](images/world-forest.jpg)
*Terrain, instanced trees, grass and fog in one scene.*

### Foliage

| System | Content | Placement |
|---|---|---|
| `Foliage` | Grass and ground cover | Generated per chunk from layer settings and the terrain material |
| `InstancedFoliage` | Trees and other large plants | Placed by an author, stored per page |

Both draw through hardware instancing. See the [foliage documentation](https://github.com/Kyoril/mmo/blob/develop/docs/foliage_system.md) for the layer settings.

### World models

![Forest clearing with a house and grass](images/world-oakenshire.jpg)
*Oakenshire: buildings, trees and grass under shadow maps and fog.*

Buildings, caves and dungeons are *world models* made of rooms and portals. Portal culling skips rooms that cannot be seen. `WorldModelBatch` draws repeated modules of a room as instances, and small static pieces can be merged into larger meshes at load time.

### Water

- **Ocean:** `OceanPass` simulates the surface on the GPU and draws it to the horizon. It needs D3D11. Other backends use meshed water with a material.
- **Rivers and lakes:** translucent water meshes in the forward pass. Their materials can read the scene colour and depth for refraction.
- **Underwater:** `WaterVolumeSystem` detects a submerged camera. The volumetric fog and bloom passes are then skipped and a screen effect runs after tone mapping.

### Particles and trails

A `.hpar` file describes a particle system with one or more emitters. Emitters render billboards, velocity-aligned or stretched quads, flat ground quads or meshes. `RibbonTrail` draws weapon and projectile trails. See the [particle system documentation](https://github.com/Kyoril/mmo/blob/develop/docs/particle_system.md).

## Materials

| File | Content |
|---|---|
| `.hmat` | Material: settings, the node graph and compiled shaders per platform |
| `.hmi` | Material instance: a base material with overridden parameters |
| `.hmf` | Material function: a reusable part of a graph |

Material types are `Opaque`, `Masked`, `Translucent`, `Unlit` and `UserInterface`. You author graphs in the [Game Editor](Game-Editor).

![Material editor with a node graph](images/editor-material.jpg)
*A material graph in the editor.*

### From graph to shader

```mermaid
flowchart LR
    Graph["Material graph"] --> Compiler["MaterialCompilerHlsl"]
    Functions["Material functions"] --> Compiler
    Compiler --> Hlsl["HLSL per variant"]
    Hlsl --> D3D["D3D11 bytecode"]
    Hlsl --> Msl["Metal<br/>(cross-compiled)"]
    D3D --> File["Shaders in .hmat<br/>or shader cache"]
    Msl --> File
```

The compiler generates one shader per variant. Vertex variants cover static, skinned and instanced meshes. Pixel variants are `Forward`, `GBuffer`, `ShadowMap` and `UI`.

Each set of shaders stores what it was built from: the graph hash, the function hashes, the generator version and the backend version.

- **Development clients** (`MMO_MATERIAL_RUNTIME_COMPILE`, on by default) compare this information when a material loads. They compile stale or missing shaders and cache them under `Cache/Shaders` in the data directory.
- **Release clients** never compile. [`mmo_cook`](Command-Line-Tools) builds the shaders for a release. A missing variant stops the client with an error that names the material.

> [!WARNING]
> If you change the shader code that the compiler generates, bump `material_compiler_version::Generator` in [`shader_build_info.h`](https://github.com/Kyoril/mmo/blob/develop/src/shared/graphics/shader_build_info.h). If you change only one platform backend, bump its version in `GetBackendVersion`. Otherwise development clients keep using stale cached shaders.

## Draw call reduction

| Technique | Where | Switch |
|---|---|---|
| Material sorting | `RenderQueue::SortByMaterial` | always on |
| Terrain batches | `TerrainBatch` | `gxTerrainBatching` |
| World model instancing | `WorldModelBatch` | `gxWorldModelBatching` |
| World model merging | Merged static meshes | `gxWorldModelMerging` |
| Foliage instancing | `FoliageChunk` | per-view culling with `gxFoliageInstanceCulling` |

## Quality settings

`gxQuality` applies a preset (0 Low, 1 Medium, 2 High, 3 Ultra) to a group of variables. The first launch picks a preset for the machine. The render scale is not part of a preset.

| Variable | Low | Medium | High | Ultra |
|---|---|---|---|---|
| `ShadowTextureSize` | 1 | 1 | 2 | 2 |
| `ShadowQuality` | 0 | 1 | 2 | 2 |
| `gxShadowDistance` | 100 | 150 | 250 | 400 |
| `gxContactShadows` | 0 | 1 | 1 | 1 |
| `gxContactShadowQuality` | 0 | 0 | 1 | 2 |
| `gxSsaoQuality` | 0 | 1 | 2 | 2 |
| `gxAtmosphereQuality` | 1 | 2 | 3 | 4 |
| `gxBloomQuality` | 1 | 1 | 2 | 2 |
| `ViewDistance` | 250 | 400 | 600 | 100000 |
| `FoliageDensity` | 0.25 | 0.5 | 0.75 | 1.0 |
| `TerrainFarRadius` | 2 | 3 | 4 | 6 |
| `gxAnisotropy` | 2 | 4 | 8 | 16 |

[Console Variables](Console-Variables#shadows) explains each variable.

## Debugging and profiling

- `perf 1` shows the performance overlay: frame rate, frame time, CPU time, time spent waiting for the GPU, batch count and timings per scope. On Windows it adds GPU times per pass.
- `perfdump` and `benchmark` write measurements to files, see [Console Commands](Console-Commands#profiling).
- `gxSsaoDebug`, `gxContactShadowDebug` and `gxAtmosphereDebug` show intermediate results.
- `gxDebugHideViewTypes` and `gxDebugHideShadowTypes` hide object types, which shows what each type costs.
- `ToggleWire`, `ToggleTerrainLOD` and `ToggleCullingFreeze` help with geometry and culling problems.

## See also

- [Client Architecture](Client-Architecture)
- [Console Variables](Console-Variables)
- [Game Editor](Game-Editor)
- [Threading Model](Threading-Model)
- [Atmosphere rendering](https://github.com/Kyoril/mmo/blob/develop/docs/rendering-atmosphere.md)
