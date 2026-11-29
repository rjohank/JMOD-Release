# DLSS for games without DLSS (`sr-inject`)

## What it does

This module runs DLSS in a DirectX 11 game that ships no DLSS. JMOD finds the game's depth buffer itself and builds motion vectors from the image, with a camera model for static scenery. DLSS can run as DLAA (at the game's own resolution, anti-aliasing with no frame rate gain) or upscale a lower game resolution to the screen, from Quality to Ultra Performance. DLSS runs before the game draws its HUD, so the HUD is drawn over the finished picture at full size and stays sharp. It also lets frame generation ([fg-inject](fg-inject.md)) and DLSS Neural Rendering ([neural-rendering.md](../neural-rendering.md)) run in a game that has no DLSS.

It is off by default. Turn it on per game, and only for a game **without** its own DLSS. If the game starts its own DLSS anyway, JMOD steps aside.

## Where to find it

- Overlay, **Upscaler** page, **Injection: DLSS for games without DLSS** section. It has the on/off switch, the state, the number of frames processed, the DLSS preset in use, the **Upscaling** part (the render size of each DLSS mode and the size in use now), and the options below. The preset is the Super Resolution preset of the [presets](presets.md) module.
- Overlay, **Diagnostics** page, **Upscaler**, **Injection**: whether DLSS runs before the HUD, timings, statistics, the state of each stage (depth, motion vectors, game camera, scene cuts, DLSS).
- Overlay, **Status**: the state of the injection.

**Debug views**, on the Diagnostic page (none is saved):

| View | Shows |
|---|---|
| Show the chosen depth | The depth over the game image, in grey. Near is bright. |
| Show motion vectors | The vectors over the game image. The hue is the direction, the brightness the length, dark grey is no motion. |
| Show camera model classes | Needs the camera model on. Green: follows the camera model. Yellow: still on screen, and the model explains it as well as zero motion. Red: moving, keeps its own motion. Cyan: unreliable in the background. |

## Upscaling

With `SrInjectUpscale=1` (the default), set the game below the screen's resolution and DLSS brings each frame up to the window's size. The game's resolution list also offers the render size of each DLSS mode (Quality, Balanced, Performance, Ultra Performance; the ratios follow the upscale ratio override of the [presets](presets.md) module). Pick one:

- in exclusive fullscreen, or
- in a window that fills the screen: on the **Window** page, borderless and fill the monitor (`[window] Borderless=1`, `WindowFill=1`; see [window](window.md)). The window module can also set the render size for you (`WindowRenderAuto=1`).

The DLSS mode follows the chosen size. A change applies at the game's next resolution change; some games read their list only when they build their menu.

## Settings

All settings are in the `[sr-inject]` section of `jmod\jmod.ini`. The overlay shows most of them.

| Key | Default | Values | What it does | Applies |
|---|---|---|---|---|
| `SrInject` | `0` | `0`, `1` | `1` = run DLSS in a game that has none. In the overlay: **Run DLSS (DLAA) in a game that has none**. Use it only for a game without native DLSS. | Restart the game (**Save to ini**, then restart) |
| `SrInjectUpscale` | `1` | `0`, `1` | **Upscale a lower game resolution to the screen** (see Upscaling above). `0` = DLAA at the game's resolution only. Needs `D3D11Bridge=1`. | At the game's next resolution change |
| `SrInjectJitter` | `0` | `0` to `2` | **Camera jitter.** Shifts the game's 3D picture by a different fraction of a pixel each frame and tells DLSS by how much, so DLSS gathers more detail and edges shimmer less. `0` = off, `1` = on, `2` = on with the opposite offset, for a game whose picture shakes with `1`. Set the game's own anti-aliasing to off or its lowest setting. | Live |
| `SrInjectMvClean` | `1` | `0` to `2` | **Vector cleanup.** Frame generation warps with the motion vectors, so a wrong one smears. `0` = raw vectors. `1` = check, dilate and smooth: vectors that fail a consistency check are dropped, edges of moving objects take the object's motion, and vectors are smoothed inside one depth layer. `2` = the same without the check. Screen-static pixels such as the HUD are kept at zero motion. | Live |
| `SrInjectMvTolerance` | `2` | `0.5` to `8` | How strict the check is, in pixels. A lower value drops more vectors. | Live |
| `SrInjectCameraModel` | `2` | `0` to `3` | **Camera motion model.** `0` = off (the cleaned vectors). `1` = camera rotation. `2` = rotation and translation, using the depth (falls back to `1` without depth). `3` = **game camera**: JMOD finds the game's own camera and uses it for exact motion of static scenery, with the true field of view; it works like `2` until it has found the camera, and the camera it found is remembered for the next launch. Static scenery gets exact camera vectors, and moving objects keep their own. A frame the model explains poorly keeps the cleaned vectors. | Live |
| `SrInjectCameraFov` | `0` | `0` to `170` | Vertical field of view in degrees, for camera model `2`. `0` = measure it automatically. The measured value is remembered for the next launch. With the game camera found (model `3`), its own field of view is used unless this is set. The overlay slider goes to 120. | Live |
| `SrInjectCutCheck` | `1` | `0`, `1` | **Detect scene cuts and still pictures.** DLSS resets its history across a scene cut, and menus and other still pictures get zero motion. | Live |
| `SrInjectFlowPerf` | `2` | `0` to `2` | **Flow quality** of the motion estimation: `0` = slow, `1` = medium, `2` = fast. | Live |
| `SrInjectFlowGrid` | `2` | `1`, `2`, `4` | **Flow grid:** pixels per vector. A coarser grid costs less. `4` is the only one supported on RTX 20 series GPUs. An unsupported value falls back to the next one that works. | Live |

## Hotkeys

None.

## Needs

- A DirectX 11 game **without** its own DLSS. Other graphics APIs are not supported yet.
- NVIDIA's `nvngx_dlss.dll` in `jmod\streamline` (create the folder next to the game `.exe`). It is not included.
- For upscaling: `D3D11Bridge=1` in `[dx11-bridge]`, which presents the game through JMOD's own swap chain.
- For DLSS before the HUD (a sharp HUD and a HUD-less image for frame generation): `D3D11Bridge=1`, and the UI Layer left on its default automatic mode (`[ui-layer] UiLayer=1`). Without them DLSS runs on the finished frame, HUD included.
- For frame generation in such a game, also NVIDIA's Streamline files in `jmod\streamline`, and `InjectFrameGen=1` in `[fg-inject]` (see [fg-inject](fg-inject.md)).
- For Neural Rendering in such a game: `D3D11Bridge=1` and `nvngx_dlssnr.dll` ([neural-rendering.md](../neural-rendering.md)).

The overlay's Injection section shows whether `InjectFrameGen` and `D3D11Bridge` are on. All of these are read at launch.

## Known limits

- DirectX 11 only.
- The game renders without camera jitter unless `SrInjectJitter` is on, so DLSS recovers less detail than in a game made for it. Jitter can make the picture shake in some games: try `2`, or turn it off.
- Very fast camera turns can show more ghosting than native DLSS, because the motion comes from the image itself.
- The motion estimation costs some CPU while the camera moves.
- DLAA alone gives no frame rate gain; upscaling does.

## Log lines

In `jmod\jmod.log`:

| Line | Meaning |
|---|---|
| `sr-inject: starting: SrInject is on and the game is presenting` | The injection started on the game's swap chain. |
| `sr-inject: the game created a DLSS super resolution feature of its own; standing aside` | The game has its own DLSS; JMOD leaves it alone. Turn `SrInject` off for this game. |
| `sr-inject: ... is not supported yet; sr-inject stays off.` | The game does not use DirectX 11. |
| `sr-inject: upscale: the game's resolution list also offers the upscaling render sizes.` | Upscaling is ready; pick a render size in the game. |
| `sr-inject: upscale: ... the game's resolution list stays as it is.` / `DLSS stays at the game's resolution.` | Upscaling could not be set up; DLSS runs as DLAA. |
| `sr-inject: game camera: locked (...)` / `switched to` | Camera model `3` found the game's camera (with its field of view and how much of the motion it explains). |
| `sr-inject: game camera: unlocked (...); scanning again.` | The found camera stopped matching; model `2` runs until a new one is found. |
| `sr-inject: the scene-cut check could not be set up; it stays off on this device.` | Scene-cut detection is not available; everything else runs. |
