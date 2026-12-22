Console variables (*cvars*) are named settings of the game client. This page explains how to change and save them, how to register one in C++, and lists the variables that matter to players and developers.

## Use console variables

Open the console with the key left of `1` (the tilde key on a US keyboard). It does not open while a text field has the focus.

| Command | Effect |
|---|---|
| `cvarlist` | Lists all registered variables |
| `set <name> <value>` | Sets a variable. Creates it if the name is unknown |
| `reset <name>` | Restores the default value |
| `unset <name>` | Unregisters a variable |
| `saveconfig` | Writes all variables to `Config/Config.cfg` |

Names are case-insensitive. Put values with spaces in quotes:

```text
set gxMaxFpsEnabled 1
set gxMaxFps 120
saveconfig
```

> [!NOTE]
> The client does not save changes when it closes. Use `saveconfig`, or confirm the options dialog, which saves as well.

Interface scripts use `GetCVar(name)` and `SetCVar(name, value)`, see [UI Lua API](UI-Lua-API).

## Configuration files

All files contain console commands, one per line. Empty lines and lines that start with `#` are ignored. Paths are relative to the client's working directory, except for `DefaultBindings.cfg`, which is part of the client data.

| File | Runs | Written by |
|---|---|---|
| `Config/Config.cfg` | At startup, before the graphics device exists | `saveconfig` and the options dialog |
| `Config/RunOnce.cfg` | At every start, after the login screen opened | You |
| `Config/DefaultBindings.cfg` | When the character enters the world | The project |
| `Config/Bindings.cfg` | After the default bindings | The key bindings page, see [Input Bindings](Input-Bindings) |

`Config.cfg` is a list of `set` commands:

```text
set dataPath "Data"
set locale "enUS"
set gxWindow "1"
set gxResolution "1920x1080"
```

If you type the name of a `.cfg` file without its extension, the console runs that file. A file `benchmark_low.cfg` in the data directory becomes the command `benchmark_low`.

## Use a variable in C++

Include [`console/console_var.h`](https://github.com/Kyoril/mmo/blob/develop/src/mmo_client/console/console_var.h).

```cpp
ConsoleVar* s_exampleVar = ConsoleVarMgr::RegisterConsoleVar(
	"ExampleDistance", "Distance in metres at which the example fades out.", "40");

m_connections += s_exampleVar->Changed.connect([this](ConsoleVar& var, const std::string& oldValue)
{
	SetExampleDistance(var.GetFloatValue());
});
```

| Function | Purpose |
|---|---|
| `ConsoleVarMgr::RegisterConsoleVar(name, description, defaultValue)` | Registers a variable, or returns the existing one |
| `ConsoleVarMgr::FindConsoleVar(name)` | Returns the variable or `nullptr` |
| `ConsoleVarMgr::UnregisterConsoleVar(name)` | Removes the variable from use |
| `GetStringValue()`, `GetIntValue()`, `GetFloatValue()`, `GetBoolValue()` | Read the value |
| `Set(value)`, `Reset()` | Change the value and raise `Changed` |

Rules:

- A value from `Config.cfg` survives registration. Read the current value after you register the variable, because `Changed` does not fire for it.
- Keep the returned pointer and use it in hot code. Do not look up the name every frame.
- Unregister a variable when its owner goes away. Many variables below exist only in the game world.
- Write a description that states the unit and the valid range. `cvarlist` is the first place where others look.

## Reference

Default values come from the code. The first launch also selects a quality preset, so your graphics values can differ. The columns *Low* to *Ultra* are in [Rendering Pipeline](Rendering-Pipeline#quality-settings).

### General

| Variable | Default | Description |
|---|---|---|
| `dataPath` | `Data` | Path of the client data directory |
| `locale` | `enUS` | Language of texts and voices. Needs a restart |
| `realmlist` | | Host name of the login server. Point it at your own server for local development, see [Running a Local Server](Running-a-Local-Server) |
| `lastRealm` | `-1` | Realm selected last |
| `lastCharacters` | | Character selected last, per realm |
| `rememberAccountName` | `0` | Keep the account name for the next login |
| `accountName` | | The remembered account name |

### Display and frame rate

| Variable | Default | Description |
|---|---|---|
| `gxApi` | | Graphics API: `d3d11` or `metal`. Empty selects the default of the platform |
| `gxWindow` | `0` | `1` window, `0` borderless fullscreen |
| `gxResolution` | | Size of the window in windowed mode, for example `1920x1080` |
| `gxMonitor` | `0` | Monitor index. `0` is the primary monitor |
| `gxVSync` | `1` | Vertical synchronization |
| `gxMaxFpsEnabled` | `0` | Enable the frame rate limit |
| `gxMaxFps` | `144` | Frame rate limit |
| `gxMaxFpsBkEnabled` | `1` | Enable the limit while the game is in the background |
| `gxMaxFpsBk` | `30` | Frame rate limit in the background |
| `gxTargetFpsEnabled` | `0` | Lower the 3D resolution while the frame rate is below the target |
| `gxTargetFps` | `60` | Target frame rate |
| `gxRenderScale` | `1.0` | Resolution of the 3D scene relative to the window, 0.25 to 1 |
| `gxUpscaleFilter` | `3` | `0` point, `1` bilinear, `2` bicubic, `3` FSR 1.0 |
| `gxUpscaleSharpness` | `0.2` | FSR sharpening in stops, 0 (strongest) to 2 |

### General graphics quality

| Variable | Default | Description |
|---|---|---|
| `gxQuality` | `custom` | Preset: `0` Low, `1` Medium, `2` High, `3` Ultra |
| `gxAnisotropy` | `8` | Anisotropic texture filter: 1, 2, 4, 8 or 16 |
| `gxDepthPrepass` | `1` | Draw the depth of the scene first, so hidden pixels are not shaded |
| `gxExposure` | `1.0` | Brightness of the image |
| `gxBloomQuality` | `2` | `0` off, `1` low, `2` high |

### Shadows

| Variable | Default | Description |
|---|---|---|
| `RenderShadows` | `1` | Enable shadows |
| `ShadowTextureSize` | `2` | Shadow map size per cascade: `0` 512, `1` 1024, `2` 2048, `3` 4096 |
| `ShadowQuality` | `2` | Number of cascades and filter size, 0 to 2 |
| `gxShadowDistance` | `250` | Shadow distance in metres, 50 to 1000 |
| `ShadowTemporal` | `1` | Update distant cascades less often |
| `ShadowLightStep` | `0.35` | Step in degrees in which the sun direction of the shadows changes |
| `gxShadowAlphaTest` | `1` | Cut out transparent texture parts in shadows, for example leaves |
| `ShadowDepthBias`, `ShadowSlopeBias`, `ShadowClampBias` | `138.6`, `0.1`, `0.0` | Rasterizer bias for shadow maps |
| `gxContactShadows` | `1` | Short screen-space shadows next to objects |
| `gxContactShadowQuality` | `1` | 0 to 2: 4, 8 or 16 steps per ray |
| `gxContactShadowLength` | `0.3` | Ray length in metres |
| `gxContactShadowThickness` | `0.2` | Assumed thickness of objects in metres |
| `gxContactShadowIntensity` | `1.0` | Strength |
| `gxContactShadowFade` | `35` | Distance in metres at which the effect has faded out |
| `gxContactShadowBias` | `0.02` | Offset of the ray start along the surface normal |

### Ambient occlusion

| Variable | Default | Description |
|---|---|---|
| `gxSsao` | `1` | Enable ambient occlusion |
| `gxSsaoQuality` | `2` | 0 to 2 |
| `gxSsaoHalfRes` | `1` | Compute at half resolution |
| `gxSsaoRadius` | `0.75` | Radius in metres |
| `gxSsaoIntensity` | `1.0` | Strength |
| `gxSsaoThickness` | `0.25` | Assumed depth of objects in metres |

### Atmosphere and water

| Variable | Default | Description |
|---|---|---|
| `gxAtmosphereQuality` | `3` | Volumetric fog: `0` off (simple fog only) to `4` ultra |
| `gxVolumetricFogRange` | `200` | Range of the volumetric fog in metres, 50 to 300 |
| `gxVolumetricFogHistory` | `0` | Weight of the previous frames, 0 to 0.95 |
| `gxFogSunMode` | `0` | Filter of sun shafts: `0` box filter, `1` and `2` temporal |
| `gxUnderwaterGodRays` | `1` | Sun shafts under water |

### World detail and streaming

| Variable | Default | Description |
|---|---|---|
| `ViewDistance` | `600` | View distance of detailed objects in metres |
| `TerrainFarRadius` | `4` | Radius of the distant terrain in pages of 533 m. `0` disables it |
| `TerrainLodEnabled` | `1` | Reduce terrain detail with distance |
| `TerrainOcclusionCulling` | `1` | Skip objects hidden by terrain |
| `FoliageEnabled` | `1` | Draw ground foliage |
| `FoliageDensity` | `1.0` | Foliage density, 0.1 to 1 |
| `StreamingBudgetMs` | `4` | Time per frame for finishing streamed content, in milliseconds |
| `gxTerrainBatching` | `1` | Merge terrain tiles. Applies when a page loads |
| `gxWorldModelBatching` | `1` | Instance repeated parts of world models loaded afterwards |
| `gxWorldModelMerging` | `1` | Merge static parts of world models loaded afterwards |
| `gxFoliageInstanceCulling` | `1` | Cull single foliage instances per view |

### Camera and controls

| Variable | Default | Description |
|---|---|---|
| `MouseSensitivity` | `0.25` | Mouse sensitivity of the camera |
| `InvertVMouse` | `1` | Invert the vertical mouse axis |
| `CameraZoom` | `8` | Current camera distance |
| `MaxCameraZoom` | `8` | Largest camera distance, 2 to 15 |
| `ResetCameraHorizontally` | `1` | Turn the camera behind the character while moving |
| `ResetCameraVertically` | `1` | Reset the camera pitch while moving |
| `CameraShakeIntensity` | `1` | Strength of camera shake |

### Interface and combat feedback

| Variable | Default | Description |
|---|---|---|
| `NameplateShowEnemyNpcs`, `NameplateShowEnemyPlayers` | `1` | Nameplates of enemies |
| `NameplateShowFriendlyNpcs`, `NameplateShowFriendlyPlayers` | `0` | Nameplates of friends |
| `NameplateShowEnemyPets`, `NameplateShowFriendlyPets` | `0` | Nameplates of pets |
| `NameplateShowCastBars` | `1` | Cast bars on nameplates |
| `NameplateDistance` | `40` | Range of nameplates in metres, at most 60 |
| `ChatBubblesSay`, `ChatBubblesYell`, `ChatBubblesParty` | `1` | Speech bubbles per chat type |
| `CombatCameraShake` | `0` | Shake the camera when you take damage |
| `CombatVignette` | `1` | Red screen edge at low health |
| `FastLoot` | `0` | Loot everything at once. Holding Shift inverts it |

### Audio

| Variable | Default | Description |
|---|---|---|
| `SoundEnabled`, `MasterVolume` | `1`, `1.0` | All sound |
| `MusicEnabled`, `MusicVolume` | `1`, `0.6` | Music |
| `AmbienceEnabled`, `AmbienceVolume` | `1`, `0.8` | Ambience |
| `EffectsEnabled`, `EffectsVolume` | `1`, `1.0` | Sound effects |
| `InterfaceEnabled`, `InterfaceVolume` | `1`, `1.0` | Interface sounds |
| `VoiceEnabled`, `VoiceVolume` | `1`, `1.0` | Voices |
| `SoundInBackground` | `1` | Keep playing while the window is in the background |

### Debugging

| Variable | Default | Description |
|---|---|---|
| `perf` | `0` | Performance overlay |
| `perfHitchMs` | `0` | Log the most expensive scopes of frames slower than this many milliseconds. Needs `perf 1` |
| `gxSsaoDebug`, `gxContactShadowDebug` | `0` | Show the raw effect |
| `gxAtmosphereDebug` | `0` | `1` scattered light, `2` transmittance, `3` density, `4` lights per fog block |
| `gxDebugHideViewTypes`, `gxDebugHideShadowTypes` | | Object types to leave out of the view or the shadow passes, for example `Tile`, `TerrainBatch`, `Entity`, `FoliageChunk`, `WorldModelBatch` |
| `ShowPlayerCollision` | `0` | Draw the collision shape of the player |
| `DebugTargetPath` | `0` | Draw the movement path of the target |
| `LogMovement` | `0` | Write movement data to `Logs/Movement.log` |
| `debugMovementPackets` | `0` | Log movement packets |

![Graphics page of the options dialog](images/ui-options.jpg)
*The options dialog changes the same variables.*

## See also

- [Console Commands](Console-Commands)
- [Rendering Pipeline](Rendering-Pipeline)
- [Input Bindings](Input-Bindings)
- [Client Architecture](Client-Architecture)
