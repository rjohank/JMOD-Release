# Changelog

## 1.9.2.1

### Added
- **Frame generation injection for Vulkan games:** Games on Vulkan that ship DLSS Super Resolution without frame generation can now use injected frame generation (`[fg-inject] InjectFrameGen=1`), including Reflex frame-rate capping. Needs `jmod\streamline` with NVIDIA's Streamline DLLs and a restart.
- **Learned settings per game:** The UI Layer and XeFG check a game the first time it runs in SDR and the first time it runs in HDR (the game's own HUD-less image, the game's own UI layer, the UI Layer's HUD-less image, and for DirectX 11 games through the bridge, the inputs used to separate the HUD). What they settle on is saved in `jmod.ini` (`Learned...` keys with `LearnedFor`, the game's build) so later launches skip the checks: the UI layer is ready sooner and the checks add no ongoing cost. Switching between SDR and HDR in the game learns the other output in the same session, and a game update is noticed and checked again.
- **Restart detection / Learn again:** The UI Layer page shows what was learned per output with a **Restart detection** button (works across DirectX 12, DirectX 11 and Vulkan), and the XeFG page (Advanced, "Game's HUD data") shows its learned status with a **Learn again** button.
- **Manual settings for the checks** (for pinning known working values per game): `[ui-layer] UiLayerGameLayer`, `[xefg] XeFGHudlessCheck` and `[xefg] XeFGHudUiLayer`. Any manual value other than `0` skips the automatic check.
- **Post-frame-generation sharpening placement** (`[sharpen] SharpenPlacement=1`, or **Placement > After frame generation** on the Sharpening page; applies live): runs sharpening on every presented frame after frame generation (DirectX 12 swapchains). Avoids sharpening flicker with frame generation; also sharpens the HUD and ignores motion. Default remains `0` (**After DLSS**).
- **VRR cap calculator** (Frame Generation page, Pacing card): reads the game monitor's refresh rate and shows a recommended VRR frame-rate cap along with the matching base rate for the current multiplier. **Use as cap** applies it to the Reflex FPS cap.

### Changed
- **Opaque game UI layers replaced automatically:** When a game supplies a colour UI layer that covers the whole frame (a full picture rather than a HUD), the UI Layer replaces it with its own layer built from the HUD-less image, for DLSS-G, XeFG and the detected-UI view.
- **XeFG HUD data settings:** The HUD-less image and UI layer options and their learned status rows moved to the Advanced section ("Game's HUD data") on the XeFG page.
- **Lower steady-state overhead:** When frame generation, the UI Layer, OSD, Window features, or XeFG checks are idle or already settled, they skip unnecessary per-frame work and release unused GPU memory on stand-down.

### Fixed
- **Vulkan UI Layer across split rendering:** Games that separate scene rendering and HUD work across different passes or buffers now keep a clean UI layer in Vulkan.
- **Vulkan bridge compatibility:** Improved compatibility with Vulkan games that use extended device or submission options.
- **DirectX 12 HUD Assist in HDR and parallel rendering:** Improved HUD-less capture when games split drawing across parallel work or run an HDR output pass on an intermediate target.
- **DirectX 11 HUD Assist startup:** Improved stability on early frames and unobserved/menu frames through the DirectX 11 bridge.
- **HDR output in some games:** Fixed cases where frame generation stayed at the base rate (the whole picture was treated as HUD), shimmered in DLSS-G, or crashed at startup with HDR enabled.
- **Detected-UI view:** Fixed cases where the debug view did not paint when a game submitted its frame late relative to the present marker.
- **XeFG "Waiting for HUD data":** If the first check of the HUD-less image lands on a loading screen, transition or menu, it is checked again without counting blank/unrelated screens as rejections.
- **HDR back to SDR switches:** A switch back from HDR to SDR is now noticed even when the game creates a new swapchain without setting a color space.
- **Swapchain resize and overlay stability:** Replaced swapchains and stale backbuffers are cleaned up on resize, and the overlay keeps a valid command queue across transitions.
- **Neural Rendering, OSD, XeFG and Window hardening:** Fixed bridged DirectX 12 initialization for Neural Rendering, clean backdrop shutdown in the Window module, and resource/handle lifetime leaks across OSD, XeFG and Window.

### Known limits
- **If something looks wrong after the first launch** (the HUD smears or doubles in generated frames, the UI layer stays off, or XeFG stays on "Waiting for HUD data"), the first check may have caught a menu or transition. Press **Restart detection** on the UI Layer page and **Learn again** on the XeFG page during normal gameplay with the HUD visible, in the output mode (SDR or HDR) you play in.
- Pressing **Restart detection** on the UI Layer page clears only the UI Layer's learned values; if you change the UI Layer's game-layer setting by hand, press **Learn again** on the XeFG page as well.
- An output mode (SDR or HDR) the game has never run in shows as "not learned yet"; that is expected.
- **Render size "Follow the game's resolution"** (`[window] WindowRenderAuto=1`) can still follow the monitor's size instead of the in-game resolution in some DirectX 11 games through the bridge; set `WindowRenderWidth` / `WindowRenderHeight` manually if that happens.
- **Post-frame-generation sharpening** (`SharpenPlacement=1`) is for DirectX 12 swapchains only and sharpens the HUD along with the scene.

### Upgrade notes
- No required settings changes. Learned keys (`Learned...`) are written automatically; deleting them or pressing **Restart detection** / **Learn again** checks the game again.
- Replace `winmm.dll` (or the name you use) and the whole `jmod\modules` folder together.

## 1.8.2.0

### Added
- **DLSS upscaling for DirectX 11 games without DLSS:** Injection now also upscales, from Quality to Ultra Performance, not only DLAA. Set the game below your screen's resolution: the game's resolution list also offers the render sizes of each DLSS mode. Pick one in exclusive fullscreen, or in a window that fills the screen (`[window] Borderless=1`, `WindowFill=1`). On by default with Injection (`[sr-inject] SrInjectUpscale=1`; `0` keeps DLAA only). Needs `[dx11-bridge] D3D11Bridge=1`.
- **HUD-less frame for DirectX 11 games without DLSS:** DLSS runs before the game draws its HUD, and the HUD is drawn over the upscaled picture at full size. Frame generation and the UI Layer get a HUD-less image, so the HUD stays sharp in generated frames.
- **Camera jitter for injected DLSS** (`SrInjectJitter`, off by default, applies live): the game's 3D picture is shifted by a fraction of a pixel each frame, so DLSS gathers more detail and edges shimmer less. Set the game's own anti-aliasing to off or its lowest setting. `2` is for a game whose picture shakes with `1`.
- **Game camera for injected DLSS** (`SrInjectCameraModel=3`): the game's own camera is found and used for exact motion of the still world, with the true field of view. It works like model 2 until it has found the camera.
- **Scene cuts and still pictures** (`SrInjectCutCheck=1`, on by default): injected DLSS resets its history across a scene cut and treats menus and other still pictures as still.
- **Render size for windowed games** (`[window] WindowRenderWidth` / `WindowRenderHeight`, or `WindowRenderAuto=1` to take the resolution chosen in the game): the game renders smaller and is upscaled to the window. `WindowBackdrop=1` paints the rest of the monitor black when the window does not cover it.
- **HDR output:**
  - Overlay brightness for HDR10 output (`[core] OverlayHdrNits`, 80 to 500, default 200, applies live; ignored in SDR).
  - Frame generation with a 16-bit float HDR swapchain in DirectX 12, shown as HDR10.
  - The UI Layer builds its HUD-less image with HDR output, in DirectX 12 and Vulkan, and follows switches between HDR and SDR. The detected-UI and HUD-less debug views also work in HDR.
  - Vulkan: `[fg-inject] InjectVkHdr10=1` runs a game's float HDR swapchain as HDR10, so frame generation works in its HDR mode (needs `InjectGameStreamline=2`). `InjectGameDlssg=1` keeps frame generation on in a game that turns its own frame generation off in a mode such as HDR. Both need a restart.
- **Compatibility with other upscaler mods** such as OptiScaler: a **System > Compatibility** page shows what was detected, and the arch unlock also works when such a mod starts NGX early (`[unlock] EarlyInit`, default 2 = only when such a mod is loaded; restart to apply).
- **Lower XeFG latency:**
  - `[xefg] XeFGExecuteMode` (default 0 = auto) makes the frames of the multi-frame model one at a time, so the first generated frame is ready sooner (about 5 ms lower PC latency at 4x, same fps). `1` = all in one, `2` = one at a time. Applies live.
  - `XeFGDirectOutput=1` (default) writes the first generated frame straight to the output, which saves a full-size copy per real frame. Not used with HUD interpolation.

### Changed
- **XeFG HUD interpolation presets** (Quality and Performance): improved VRAM use and quality.
- **A live switch to XeFG** waits until XeFG is ready, so it works on the first try instead of needing Retry. Frame Generation says "cannot take over yet" while it waits.

### Fixed
- **Sharpening and Neural Rendering** could use a wrong output size (the render size) in some games. The output size now comes from the output image.
- **Sharpening with HDR output:** bright fine detail (for example bright foliage) was sharpened much harder than the rest, which showed as brightness flicker, most of all with frame generation. Sharpening now acts the same at any brightness, and the debug maps show HDR correctly.
- **The output size after DLSS was created again** without a quality mode kept the first sizes.
- **Overlay crash** in Vulkan games after a resolution or HDR change.
- **UI Layer** lost track of the frame generation swapchain after a window resize.
- **XeFG with other upscaler mods:** a black menu with XeFG on.
- **DirectX 11 games through the bridge:** the Performance page could freeze the game, and a resize while XeFG was generating could hang it.

### Known limits
- **DLSS upscaling for DirectX 11** needs a game without its own DLSS, `D3D11Bridge=1` and `nvngx_dlss.dll` in `jmod\streamline`. Upscaling sizes apply at the game's next resolution change.
- **Camera jitter** can make the picture shake in some games; try `SrInjectJitter=2`, or turn it off.

### Upgrade notes
- No required settings changes. New settings take their defaults; DLSS upscaling for DirectX 11 is on only when Injection is on.
- Replace `winmm.dll` (or the name you use) and the whole `jmod\modules` folder together.

## 1.6.0.0

### Added
- **Sharpening (new `sharpen` module):** a small neural network sharpens the image right after DLSS, on every frame DLSS upscales, before frame generation reads it. Only brightness is sharpened; colour stays. Two models (standard and edge-enhanced), strength 0 to 2, edge response, optional extra strength on moving pixels, and two debug maps. Off by default. Turn it on from the **Sharpening** page (`[sharpen] Sharpen=1`); every setting applies at once. Works in DirectX 12, in DirectX 11 with `D3D11Bridge=1` and in Vulkan with `VulkanBridge=1`.
- **Overlay styles:** `OverlayStyle` Classic, Modern (new default) or Compact, with animated switches, sidebar icons and softer surfaces. **Follow Windows** takes light/dark mode and the accent colour from Windows.
- **Notifications:** short click-through notices in a corner of the screen for hotkey changes (multiplier, VSync, Neural Rendering toggle, on-screen display preset, Interpolation A/B) and for the first-launch hint. `Notifications`, `NotificationPosition` and `NotificationDuration` in `[core]`, on the Controls page. They are hidden while the panel is open.
- **Performance page:** the game's frame pipeline (CPU and GPU busy, frame times, GPU time per pass) from the driver's latency report, in DirectX 11, DirectX 12 and Vulkan. Nothing runs while the page is closed.
- **PC latency (experimental)** on the Performance page and as a row in the on-screen display (`OsdPcLatency`). DirectX only.
- **More system DLL names:** the core also runs as `d3d12.dll`, `dbghelp.dll` or `dinput8.dll`, for games where `winmm.dll`, `version.dll` and `dxgi.dll` are taken.
- **XeFG HUD interpolation, Efficient option:** with the Quality or Performance preset, only the parts of the HUD that moved are processed. It lowers the cost of those presets.
- **Neural Rendering:** saved presets on the page (a look is kept as `jmod\dlssnr\presets\<name>.ini`). Custom models: supply your own model files in `jmod\dlssnr\models`; the page shows a **Model** choice only when that folder exists.

### Changed
- **XeFG HUD choice:** the two HUD checkboxes are one choice, Off / Composition / Interpolate. The preset shows under Interpolate. The ini keys are unchanged.
- **Frame Generation page** regrouped: a card for the multiplier and method, a panel for the chosen method's options, and a "For every method" section with live summaries.
- **A module whose required module failed to start is skipped** with the reason in the log, and a module whose start failed no longer leaves its services behind.
- Less per-frame work in several modules; unused state removed.

### Fixed
- **XeFG: game hang with HUD interpolation** in games that run frame generation on a compute queue (a hang when the HUD appeared on a scene change or a letter opened). The HUD step now runs on every frame pair.
- **XeFG: shader pipelines created from a stream** were not recorded because of a wrong table index.
- **Borderless window:** a game that keeps its own window size no longer fights the layout. While the mode is on, the layout holds even if the game restyles or moves its window.

### Known limits
- **Sharpening** works on frames DLSS upscales. It does nothing in a game with no DLSS unless Injection is on.
- **PC latency** is experimental and needs a game that reports latency markers.

### Upgrade notes
- No required settings changes. Sharpening is off until you turn it on. The overlay opens in the new Modern style; set `OverlayStyle=0` for the old look.
- Replace `winmm.dll` (or the name you use) and the whole `jmod\modules` folder together. `sharpen.jmod` is new.

## 1.5.2.0

### Added
- **`[core] SkipProcesses` setting:** list other programs (comma-separated, for example `SkipProcesses=Reporter.exe,Updater.exe`) that should not load JMOD. Known crash reporters and helper programs are recognized already. Read once at launch.

### Changed
- **One Diagnostic page:** the overlay's Status and Diagnostics pages are now one page, **System > Diagnostic**, with a collapsible section per category. The bridge sections start collapsed.
- **Less work while a feature is off:** DLSS injection, Neural Rendering and the other optional features no longer do work every frame while they are turned off.

### Fixed
- **XeFG: the game could lose its graphics device and close** with UI Composition or HUD Interpolation on, when it changed the format of its HUD-less image (for example when leaving a dialogue or a menu).
- **Crash reporters and other helper programs a game starts from its folder** no longer run a second copy of JMOD, which doubled log lines and could clear the game's `jmod.log`.

### Known limits
- A HUD-less image that differs too much from the game image is not used; HUD interpolation then works without it.
- Vulkan support needs a game that uses DLSS Frame Generation, and NVIDIA GPUs. A change to `VulkanBridge` needs a restart.

### Upgrade notes
- No required settings changes.
- The overlay's Status page is now part of **System > Diagnostic**.
- Replace `winmm.dll` and the `jmod\modules` folder together.

## 1.4.0.0

### Added
- **XeSS Frame Generation in Vulkan games:** XeMFG and XeMFG XMX (up to 6x), HUD interpolation with its presets, and live switching between XeMFG, XeMFG XMX and DLSS Frame Generation while the game runs. The HUD interpolation setup runs in the background on first use, so it starts a moment after frame generation.
- **DLSS Neural Rendering in Vulkan games**, before and after Super Resolution, with the on/off toggle.
- **UI Layer in Vulkan games:** the HUD-less image is handed to frame generation for HUD interpolation, and the "Show detected UI" and HUD-less debug views now work in Vulkan games.
- **Vulkan support setting:** `[vk-bridge] VulkanBridge=1` (default 0), then restart the game. It works for Vulkan games that use DLSS Frame Generation through Streamline, on NVIDIA GPUs. If it cannot work, the game keeps running on its own path and `jmod.log` has one line saying why. The Status page of the overlay has a "Vulkan bridge" section. DirectX 11 and DirectX 12 games are not affected by the setting.

### Changed
- XeFG accepts a HUD-less image in another colour format, after a quick content check. An image that differs too much from the back buffer is not used.
- Frame generation live switching also works in Vulkan games. A switch that cannot start logs one line per reason.
- Performance graphs measure each graphics API separately.
- Less idle work while DLSS injection is off.

### Known limits
- Vulkan support needs a game that uses DLSS Frame Generation, and NVIDIA GPUs. A change to `VulkanBridge` needs a restart.
- Vulkan support uses extra VRAM (freed when idle) and a small per-frame cost while a feature uses it.
- The HUD-less debug view on Vulkan shows only once the UI Layer is active for the game.
- The overlay runs in layered mode in Vulkan games.

### Upgrade notes
- No required settings changes. Vulkan support does nothing unless you set `VulkanBridge=1`.
- Replace `winmm.dll` and the `jmod\modules` folder together.

## 1.3.0.0

### Added
- **DLSS for DirectX 11 games that ship without DLSS** (DLAA, at native resolution). Frame generation and Neural Rendering then work in those games too. Turn on **Injection** on the Upscaler page of the overlay, and restart the game. Needs `nvngx_dlss.dll` in `jmod\streamline`, and for frame generation NVIDIA's Streamline files in the same folder. Use it only in games without their own DLSS: if the game starts its own DLSS, JMOD steps aside.
- The depth buffer is found automatically. Motion vectors are built from the image, with a camera model for static scenery. The field of view is measured and remembered for the next launch.
- `LogLevel=4` for debug output. The default log is now quieter.
- A **Retry** button for the XeFG HUD preset when it could not start.

### Fixed
- A hang and error storm after resizing the window with the overlay open.
- Rare hangs and HUD preset fallbacks while the game was starting up.
- The overlay's bottom strip flickering when the overlay runs off-screen.

### Changed
- XeFG uses less CPU, and its first flow layer runs on tensor cores.

### Known limits
- DLSS injection is DirectX 11 only.
- Very fast camera turns can show more ghosting than native DLSS, because the motion comes from the image itself.

### Upgrade notes
- No required settings changes. DLSS injection is off unless you turn it on in a game without DLSS.
- If you rely on the periodic statistics in `jmod.log`, set `LogLevel=4`.
- Replace `winmm.dll` and the `jmod\modules` folder together.
