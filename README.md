# Claude Desktop Background

<p align="center"><img src="docs/hero.png" width="100%" alt="Illustration of a desktop chat window with a picture behind it"></p>

<div align="center">

![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6) ![Unofficial](https://img.shields.io/badge/status-unofficial-C15CFF) ![Fork](https://img.shields.io/badge/fork%20of-NQK923-8957e5) ![MIT license](https://img.shields.io/badge/license-MIT-2ea44f)

</div>

Puts your own image behind the Claude desktop app window on Windows and makes the window semi-transparent, so the image shows through.

> **This is a fork** of [NQK923/claude-desktop-background](https://github.com/NQK923/claude-desktop-background), the original work of NQK923. All credit for the app goes there.
>
> **What this fork changes:** the image returns almost at once when you reopen a minimized Claude window, about **70 ms instead of about 510 ms** (measured on a test window). To do that, it turns off Windows' open, minimize, restore and maximize animations for Claude's window while it runs, and reads Claude's theme a moment later instead of right as you switch back.

## What it does

<img src="docs/guide.png" width="100%" alt="Illustration: the window before, the window after, and Ctrl+Alt+B to switch it off">

<sub>The pictures are illustrations. The app does not modify Claude: it draws its own window under Claude's and changes that window's opacity through standard Windows APIs. Not affiliated with or endorsed by Anthropic.</sub>

## Install

1. Download this repository into a folder of its own and [build `ClaudeBg.exe`](#build-it-yourself). This fork has no ready-made download; the [original project's releases](https://github.com/NQK923/claude-desktop-background/releases/latest) do, without the change above.
2. Put a background image next to it named `bg.jpg`, or pick one later from the tray menu.
3. Run `ClaudeBg.exe`. A "Claude background" icon appears in the tray. Tick **Start with Windows** in its menu to keep it.

The exe is not code-signed, so Windows SmartScreen may warn on first run ("More info", then "Run anyway"). The original project's releases list each file's SHA256 so you can check the download.

### Build it yourself

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

To build and run the tests too (no Claude window needed; CI runs them on every push):

```powershell
powershell -ExecutionPolicy Bypass -File tests\run-tests.ps1
```

Without building, `claude-bg.ps1` compiles and runs the same code:

```powershell
powershell -STA -WindowStyle Hidden -ExecutionPolicy Bypass -File claude-bg.ps1
```

## More

<details>
<summary><b>All features</b></summary>

- Background image follows each Claude window as it moves, resizes, minimizes, closes or changes virtual desktop (event-driven)
- Works with several Claude windows at once
- Smooth: attaches the moment Claude opens and eases opacity instead of jumping. When Claude's window returns from minimized, the image is there at once, without Windows' animation. If Windows refuses to turn its animations off for the window, Claude stays opaque and the image waits while opening or restoring animates; while maximizing, restoring down or snapping animates, the image covers only what the old and new window share, so it never shows around the animating window and nothing flashes when it lands. Plain moves follow at once. Respects Windows' animation settings, waiting for nothing when they are off
- Matches Windows 11's rounded corners (square when maximized or snapped), so no corner of the image shows outside Claude's
- Option to keep the image out of screenshots and screen sharing (Teams, Zoom, Snipping Tool)
- Start with Windows from the tray menu
- Loads JPEG, PNG, BMP, GIF and TIFF; WebP, HEIC, AVIF and JPEG XL when Windows has their codec (free "... Image Extensions" in the Microsoft Store). Large photos are shrunk to your screen size on load, and phone photos are turned the right way up (EXIF orientation)
- Separate opacity while you use Claude and while you are in another app
- `Ctrl+Alt+B` (or double-click the tray icon) turns it on and off, for screen sharing or reading closely
- Blur, dim and tint (black, dark red, dark blue or any color)
- Separate dim for Claude's light and dark theme, detected from Claude's own window
- Image position: left/center/right and top/middle/bottom
- Slideshow from a folder, every 5/15/30/60 minutes: shuffled, every image once before any repeats, decoded in the background so nothing stutters, and paused while Claude is out of sight
- Change or reload the image while it runs; the tray icon is cut from the image
- Restores Claude's window when it exits, crashes or Windows signs out. Until an image is chosen, Claude stays fully opaque
- Command line `--toggle`, `--next` and `--restore` for other hotkey tools or a Stream Deck

</details>

<details>
<summary><b>Settings and commands</b></summary>

Everything is set from the tray icon's menu and saved in `settings.ini` next to the program. If that folder cannot be written (for example under Program Files), settings, the log and the chosen image go to `%LOCALAPPDATA%\ClaudeBg` instead; **Open settings folder** shows which. Paths in `settings.ini` may be relative to it. Choose **Exit (restore Claude window)** to quit. Starting the program again while it runs points you to its tray icon.

| Command | Does |
| --- | --- |
| `ClaudeBg.exe --toggle` | Turns the background on or off, like `Ctrl+Alt+B` |
| `ClaudeBg.exe --next` | Shows the next slideshow image |
| `ClaudeBg.exe --restore` | Exits and restores Claude's window; if the program was killed, makes Claude's window opaque again |

Errors are written to `claude-bg.log` in the settings folder; it trims itself past 1 MB.

</details>

<details>
<summary><b>Requirements</b></summary>

Windows 10/11 with .NET Framework 4.x (built in). No other dependencies.

</details>

<details>
<summary><b>Limitation: text gets transparent too</b></summary>

Windows applies opacity to a whole window, so Claude's text becomes as transparent as its background. Use a higher "Opacity while using Claude", more dim or blur, or `Ctrl+Alt+B` when you need the text crisp.

Color-key transparency (only the background color see-through) was tested and does not work: Claude draws with the GPU, and Windows ignores a color key for such windows.

</details>

## License

[MIT](LICENSE)
