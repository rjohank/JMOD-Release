# Borderless window (`window`)

## What it does

This module removes the game window's frame and places the window on its monitor: centered, snapped to an edge or a corner, sized to the whole monitor, or sized and offset by hand. It can also give the game a smaller **render size** than its window: the game renders at that size and, with [sr-inject](sr-inject.md) DLSS, the picture is upscaled to the real window. The rest of the monitor around a smaller window can be painted black.

Without a render size it changes only the window. Whether the game resizes its picture to the new window is up to the game.

It is off by default. It is not for exclusive fullscreen. Turning it off restores the window as the game had it.

## Where to find it

- Overlay, **Window** page, with the **Position**, **Size and offset** and **Render size** sections. Use **Reset to defaults** for the page to go back to the default settings.
- Overlay, **Home** page: a **Borderless window** switch.

## Settings

All settings are in the `[window]` section of `jmod\jmod.ini`. They apply live.

| Key | Default | Values | What it does |
|---|---|---|---|
| `Borderless` | `0` | `0`, `1` | `1` = remove the window frame and place the window from the settings below. In the overlay: **Borderless window**. |
| `WindowSnap` | `0` | `0` to `8` | Where the window sits on its monitor. `0` = center, `1` = left, `2` = right, `3` = top, `4` = bottom, `5` = top-left, `6` = top-right, `7` = bottom-left, `8` = bottom-right. Snapping moves the window only. It keeps the size the game gave it. |
| `WindowFill` | `0` | `0`, `1` | `1` = size the window to the whole monitor. `WindowWidth` and `WindowHeight` are then ignored, and the snap makes no visible difference. With both render size values set, the window keeps their shape instead: the largest such window on the monitor, placed by the snap. In the overlay: **Fill monitor**. |
| `WindowWidth` | `0` | `0` or above | Window width in pixels. `0` = the game's own width. The window stays anchored to the snap position at the new size. |
| `WindowHeight` | `0` | `0` or above | Window height in pixels. `0` = the game's own height. |
| `WindowOffsetX` | `0` | any number | Offset from the snapped position, in pixels. A negative value moves the window left. |
| `WindowOffsetY` | `0` | any number | The same, vertically. A negative value moves the window up. |
| `WindowBackdrop` | `0` | `0`, `1` | `1` = when the window does not cover its monitor (a size override, or Fill monitor keeping the render size's shape), the rest of the monitor is black instead of showing the desktop. In the overlay: **Black around a smaller window**. |
| `WindowRenderWidth` | `0` | `0` to `16384` | **Render size**, width in pixels. The game is told its window is this size while the window keeps its real size, so a game that renders at its window's size renders smaller. The mouse is scaled to match. Must be smaller than the window. `0` = off. Set it to the game's own resolution, and use it with Fill monitor. |
| `WindowRenderHeight` | `0` | `0` to `16384` | Render height in pixels. `0` = follow the window's shape. |
| `WindowRenderAuto` | `0` | `0`, `1` | `1` = the render size is the resolution chosen in the game's own settings (`WindowRenderWidth` and `WindowRenderHeight` are used only until the game has named it): pick a lower one there and it is upscaled to the window, the DLSS mode following the choice. For a DirectX 11 game through `[dx11-bridge] D3D11Bridge=1` that sets its resolution itself. In the overlay: **Follow the game's resolution**, which also shows the resolution the game uses. |

In the overlay, **Ctrl+click** a value to type it. **Reset size and offset** sets the width, height and offsets back to `0`.

## Upscaling a windowed game

1. Turn on DLSS for games without DLSS ([sr-inject](sr-inject.md), `SrInject=1`) and the DirectX 11 bridge (`[dx11-bridge] D3D11Bridge=1`), then restart the game.
2. On the Window page, turn on **Borderless window** and **Fill monitor**.
3. Set the render size to a lower resolution, or turn on **Follow the game's resolution** and pick a lower resolution in the game.

## Hotkeys

None.

## Needs

- A windowed or borderless game. It does not work with exclusive fullscreen.
- For an upscaled render size: [sr-inject](sr-inject.md) and `D3D11Bridge=1` (DirectX 11 games without their own DLSS). Without them, a smaller render size only makes the game render smaller.

## Known limits

- Without a render size, only the window changes. A game that does not resize its render buffers to the new window size shows a stretched or cropped picture.
- A render size works only in a game that renders at its window's size.
- If the game has its own window mode setting, set it to windowed first.
- While the mode is on, the layout holds: if the game restyles or moves its window, it is put back. Minimising works as usual.
- `WindowRenderAuto=1` can still follow the monitor's size instead of the resolution chosen in the game in some DirectX 11 games through the bridge; set `WindowRenderWidth` / `WindowRenderHeight` manually if that happens.

## Log lines

In `jmod\jmod.log`:

| Line | Meaning |
|---|---|
| `window mode placed the game window at ...` | The window was placed with the position and size shown. |
| `window mode tells the game its window is ...` | The render size is in use. |
| `window mode: the render size could not be set up; the game sees its real window.` | The render size is not available in this game; the window settings still work. |
| `window mode: the black backdrop could not be made.` | `WindowBackdrop` does not work here; the desktop shows around the window. |
| `window mode restored the game's window.` | The mode was turned off and the window is back as the game had it. |
