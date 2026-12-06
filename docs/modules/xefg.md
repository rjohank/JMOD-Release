# XeSS Frame Generation (`xefg`)

## What it does

This module makes the frames between two real frames with Intel's XeSS Frame Generation (XeFG) instead of DLSS Frame Generation. The game keeps using DLSS Frame Generation as usual: its pacing, Reflex, the multiplier and Dynamic MFG stay the same, and only the generated pixels come from XeFG. It can generate up to 6x (five generated frames per real frame), because NVIDIA Streamline still does the pacing and presenting. It runs on the tensor cores of your RTX card and works in DirectX 12 and, with [Vulkan support](../install.md#vulkan-games) turned on, in Vulkan games.

It offers two methods, which you pick on the overlay's Frame Generation page:

| Method (overlay name) | What it is |
|---|---|
| XeMFG | Intel's 2x model. |
| XeMFG XMX | Intel's multi-frame model. Lower GPU cost at high multipliers. |

You can switch between these methods and DLSS Frame Generation while the game runs.

## Where to find it

Overlay, **Frame Generation** page. Choose XeMFG or XeMFG XMX as the method, and the options below appear. Less common options are under **Advanced**. Without the Frame Generation page, the module has its own **XeSS Frame Generation** page with the same options.

| Option | What it does |
|---|---|
| HUD | One choice: **Off**, **Composition** (keeps the HUD crisp in generated frames; needs HUD data from the game or from the UI Layer) or **Interpolate** (moving HUD elements also move in the generated frames). |
| HUD interpolation preset (under Interpolate) | **Light** (lowest GPU cost), **Quality** (smoothest, most GPU time), **Performance** (close to Quality for less GPU time). |
| Efficient (Quality and Performance presets) | Much less GPU time. Very fast HUD movement, or a HUD that covers much of the screen (maps, menus), can step instead of moving smoothly. |
| Generated frames (Advanced) | **Auto** (default): one at a time with the multi-frame model, all together with the 2x model. **All together**: the least GPU time with the 2x model, roughly half at 4x. **One at a time**: lower latency with the multi-frame model, because the first generated frame is ready sooner (about 5 ms lower PC latency at 4x, same frame rate). |
| Write the first generated frame straight to the output (Advanced) | Saves one full-size copy per real frame when frames are made one at a time, for a little lower latency. Not used with HUD interpolation. Turn it off if generated frames look wrong. |
| Use tensor cores (Advanced) | Speeds up XeSS Frame Generation on NVIDIA GPUs. |
| Game's HUD data (Advanced) | Manual overrides for the game's HUD-less image and UI layer (`XeFGHudlessCheck`, `XeFGHudUiLayer`), plus the learned status per output (SDR and HDR) and a **Learn again** button to forget what was learned and check again. |
| HUD debug view, Save diagnostics, Log options (Advanced) | For bug reports. See below. |

The **Status** section shows whether the XeSS library is ready (and its version), which method is running, the HUD interpolation state, and any problem. If the library could not be loaded, **Retry loading the library** tries again. If HUD interpolation could not start, **Retry the HUD preset** tries again.

## Settings

All settings are in the `[xefg]` section of `jmod\jmod.ini`. Most are also in the overlay. Settings marked "live" apply while the game runs.

| Key | Default | Values | What it does | Applies |
|---|---|---|---|---|
| `XeFGReplaceDlssg` | `0` | `0`, `1` | `1` makes XeFG produce the generated frames. Set by choosing XeMFG or XeMFG XMX in the overlay. | When the game next creates frame generation. Set it before launching the game. |
| `XeFGModel` | `0` | `0`, `1` | `0` = 2x model (XeMFG). `1` = multi-frame model (XeMFG XMX). If the multi-frame model cannot start, the 2x model is used and `jmod.log` says why. | Next XeFG start |
| `XeFGMaxGeneratedFrames` | `5` | `1` to `5` | The most frames generated per real frame (the multiplier is this plus 1, so `5` = 6x). The multiplier you use is chosen on the Frame Generation page. | Next XeFG start |
| `XeFGUiComposition` | `1` | `0`, `1` | UI Compose: keeps the HUD crisp in generated frames. Starts once two real frames with HUD data were captured. | Live |
| `XeFGHudInterpolation` | `0` | `0`, `1`, `2` to `8` | `1` = interpolate the HUD (replaces `XeFGUiComposition`). `2` to `8` = HUD debug views 1 to 7. | Live, from the next frame |
| `XeFGHudPreset` | `0` | `0`, `1`, `2` | `0` = Light, `1` = Quality, `2` = Performance. Quality and Performance start right away, at any image size. When they cannot run, Light is used and `jmod.log` says why. | Live |
| `XeFGExecuteMode` | `0` | `0`, `1`, `2` | How the generated frames of a real frame are made. `0` = auto: one at a time for the multi-frame model, all together for the 2x model. `1` = all together (least GPU time with the 2x model). `2` = one at a time (lower latency with the multi-frame model). In the overlay: **Generated frames**. | Live, from the next frame |
| `XeFGDirectOutput` | `1` | `0`, `1` | `1` = when frames are made one at a time, the first generated frame of each real frame is written straight to the output, which saves one full-size copy per real frame. Not used with HUD interpolation. `0` = always copy. | Live, from the next frame |
| `XeFGTensorCores` | `1` | `0`, `1` | `1` = use the tensor cores of the GPU to speed up XeFG. `0` = off. | Next XeFG start |
| `XeFGReuseGenerator` | `1` | `0`, `1` | `1` = when the game releases frame generation and creates it again right away (a menu, a window resize), XeFG is kept and reused instead of started again. This skips the ramp back to the full multiplier. A changed resolution, frame count or method still starts it again. `0` = always start again. | Live |
| `XeFGLibraryPath` | empty | a path | Use this `libxess_fg.dll` instead of the one in `jmod\xefg`. Empty = the `jmod\xefg` folder. | Next library load |
| `XeFGHudEfficient` | `0` | `0`, `1` | `1` = Efficient, with `XeFGHudPreset` `1` or `2`: much less GPU time. Very fast HUD movement, or a HUD that covers much of the screen, can step instead of moving smoothly. | Live |
| `XeFGHudlessCheck` | `0` | `0` to `2` | How to handle the game's HUD-less image. `0` = automatic: used once it matches the frame, learned per output (SDR and HDR) in `jmod.ini` (`LearnedHudlessSdr` / `Hdr`, `LearnedFor`) so later launches skip the check. `1` = used without the check. `2` = not used. | Live |
| `XeFGHudUiLayer` | `0` | `0` to `2` | How to handle the game's UI layer for HUD interpolation. `0` = automatic: a layer that covers nearly the whole frame is not used, learned per output (`LearnedUiLayerSdr` / `Hdr`). `1` = its alpha is always used. `2` = never used (the HUD is estimated from the HUD-less image). | Live |
| `XeFGHudDiagHotkey` | `0` | a key code | A key that saves diagnostic data of the next 6 real frames to `jmod\hud-diag` (HUD interpolation must be on). `0` = none. Set it on the Controls page. | Live |
| `XeFGHudTiming` | `0` | `0`, `1` | Logs how long HUD interpolation takes every 10 seconds, and shows the time per real and per generated frame on the page. | Live |
| `XeFGProfile` | `0` | `0`, `1` | Measures where the GPU time goes, writes a summary to `jmod.log` every 10 seconds and shows the top steps on the page. Costs a little GPU time. Set it before launching the game, or toggle the game's frame generation. | Live |

## Hotkeys

- **Save HUD diagnostics (6 frames)**: set on the Controls page (`XeFGHudDiagHotkey`). Does the same as the **Save diagnostics (6 frames)** button under Advanced. Attach the saved folder to a bug report.

The multiplier hotkeys are part of the Frame Generation page, not this module.

## Needs

- An NVIDIA GeForce RTX 40 series GPU.
- Intel's `libxess_fg.dll` in `jmod\xefg`. Version 1.3.4.95 is included in the zip. The versions 1.3.1.78 and 1.3.1.68 are also supported. You can use a different copy with `XeFGLibraryPath`.
- A game that uses DLSS Frame Generation through Streamline.
- Vulkan games: `VulkanBridge=1` in `[vk-bridge]`, see [install.md](../install.md#vulkan-games). Until then DLSS Frame Generation is used.

## Known limits

- Changes to `XeFGReplaceDlssg` apply when the game creates frame generation, so set it before launching, or toggle frame generation in the game's options.
- HUD interpolation needs HUD data from the game or from the UI Layer. The Status section shows "Waiting for HUD data" until it has some. If it stays on "Waiting for HUD data" or the HUD looks wrong after the first launch, press **Learn again** under **Advanced > Game's HUD data** during normal gameplay with the HUD visible.
- With `XeFGReuseGenerator` on, XeFG stays in memory until you switch to DLSS Frame Generation or close the game, even if you turn frame generation off in the game's own options.
- A live switch to XeFG waits until XeFG is ready, at most a couple of seconds. The Frame Generation page shows "cannot take over yet" meanwhile.
- Upgrading from 1.6.0.0 or older: `XeFGBatchExecute` is replaced by `XeFGExecuteMode` and is no longer read. `XeFGBatchExecute=0` is now `XeFGExecuteMode=2`.

## Log lines

In `jmod\jmod.log`:

| Line | Meaning |
|---|---|
| `[HI:q] ...; Light is used for the rest of the session` | The Quality or Performance HUD preset could not run; the reason is in front. HUD interpolation goes on with Light. **Retry the HUD preset** on the page tries again. |
| `[HI:q] pack: ...` | Details on the start of the Quality and Performance presets, for bug reports. |

The Status section of the page shows the same problems in words, and the library version and method in use.
