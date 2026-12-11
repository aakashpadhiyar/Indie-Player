<p align="center"><img src="assets/icon.png" width="112" alt="Indie Player Pro icon"></p>

<h1 align="center">Indie Player Pro</h1>
<p align="center"><b>Android games on your Mac, light and free.</b><br>
Android 12 on Apple Silicon with GPU acceleration, per-game keymapping and a 3 MB download.</p>

<p align="center">
  <a href="https://github.com/aakashpadhiyar/Indie-Player/releases/latest/download/IndiePlayerPro.dmg"><b>⬇ Download for Mac (3.1 MB)</b></a> ·
  <a href="https://aakashpadhiyar.github.io/Indie-Player">Website</a> ·
  <a href="https://github.com/aakashpadhiyar/Indie-Player/releases/latest">Release notes</a>
</p>

> [!IMPORTANT]
> **The source code is not public.** This repository holds only the website (GitHub Pages) and the release downloads. Indie Player Pro is free to use, but closed source.

---

## Features

- 🎮 **Keymapping for every game.** Map keys to taps, a WASD joystick, swipes, mouse-look and macros. Each game keeps its own keymap, active only while that game is open, and **F1** switches between layouts.
- ⚡ **GPU acceleration.** Indie OS, our own build of Android 12, runs on the Android Emulator with Apple's Hypervisor and host-GPU graphics.
- 🪶 **Lite mode** hides the system bars, speeds up animations and turns off Android apps you don't need.
- ⌨️ **Keyboard, mouse and trackpad.** Type into Android, paste with ⌘V, right-click to go back, and use two-finger scroll, pinch and rotate.
- 📦 **Drag-and-drop APK install.** Aurora Store, F-Droid and AdAway come preinstalled.
- 🔄 **Portrait and landscape** with a window that reshapes to fit.
- 🎛️ **Hardware presets** for CPU, RAM, disk, resolution, DPI and frame rate, saved as your defaults.
- 🤖 **Automation for AI tools.** An optional local MCP server, protected by a token, works with Claude Code and other MCP clients.
- 🔒 **No analytics and no ads.**

## Comparison

| | **Indie Player Pro** | BlueStacks Air | MuMu Player Pro |
|---|---|---|---|
| Price | **Free** | Free <sup>1</sup> | Paid subscription, 7-day free trial <sup>3</sup> |
| Apple Silicon Macs | ✓ M1 or newer | ✓ M1 or newer <sup>2</sup> | ✓ Apple Silicon only <sup>4</sup> |
| App download | **3.1 MB** + about 1 GB on first run | see their site | see their site |
| Minimum RAM | 8 GB (tested) | 8 GB, 16 GB recommended <sup>2</sup> | see their site |
| Android engine | Indie OS (our own Android 12) on the Android Emulator | their own | their own |
| Keymapping | ✓ per game, multiple layouts, joystick, mouse-look, macros | ✓ | ✓ |
| Google Play Store built in | ✕ (Aurora Store and F-Droid instead) | ✓ | ✓ |
| Automation server for AI tools (MCP) | ✓ local, token protected | not advertised | not advertised |
| Ads in the app | none | see their site | see their site |
| Apple notarization | not yet (right-click → Open) | see their site | see their site |

<sub>The other two columns come from the vendors' public pages, checked December 2026; we haven't benchmarked them. Sources:
<sup>1</sup> [bluestacks.com/mac](https://www.bluestacks.com/mac) ·
<sup>2</sup> [BlueStacks support](https://support.bluestacks.com/hc/en-us/articles/32272892398093-How-to-install-and-play-games-with-BlueStacks-Air-on-Mac) ·
<sup>3</sup> [MuMu: free trial and membership](https://mumuglobal.com/mac/subscribe/20240319/40270_1144074.html) ·
<sup>4</sup> [mumuglobal.com](https://mumuglobal.com).
BlueStacks and MuMu Player are trademarks of their owners. Indie Player Pro isn't affiliated with them.</sub>

## Install

1. Download **[IndiePlayerPro.dmg](https://github.com/aakashpadhiyar/Indie-Player/releases/latest/download/IndiePlayerPro.dmg)** (3.1 MB) and drag the app to **Applications**.
2. The build isn't notarized yet, so the first time, **right-click the app → Open → Open**.
3. Click **Start**. The first launch downloads Indie OS from this repository's releases and the emulator from Google (about 1 GB in total, verified) and boots it.

**Requirements:** an Apple Silicon Mac (M1 or newer), macOS 13 or later, 8 GB RAM (16 GB for heavy 3D games) and about 10 GB of free disk space.

**SHA-256** of `IndiePlayerPro.dmg` 0.1.0:
`8a3adb7cf9112d0eaa7bca707706ecea9dc7d176844a74ed65b5d35507f457c4`

## What's in this repository

| Path | What |
|---|---|
| `index.html`, `assets/` | The website at [aakashpadhiyar.github.io/Indie-Player](https://aakashpadhiyar.github.io/Indie-Player) |
| [Releases](https://github.com/aakashpadhiyar/Indie-Player/releases) | The compiled app, `IndiePlayerPro.dmg` |

There's no source code here.

## License and credits

Indie Player Pro © 2026 [Aakashpadhiyar](https://aakashpadhiyar.github.io/). Free to use; the source code is proprietary and not published.

Indie OS is built from the Android Open Source Project (tag android-12.0.0_r34), © Google LLC and contributors, under the Apache License 2.0 and other open-source licenses: source.android.com. The Android Emulator and platform tools are © Google LLC and are downloaded from Google under the Android SDK License Agreement; they aren't bundled with Indie Player Pro. Android is a trademark of Google LLC. Default wallpaper photo by Daniel Leone on Unsplash.
