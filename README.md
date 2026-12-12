<p align="center"><img src="assets/icon.png" width="112" alt="Indie Player Pro icon"></p>

<h1 align="center">Indie Player Pro</h1>
<p align="center"><b>Android games on your Mac, light and free.</b><br>
Android 12 on Apple Silicon with GPU acceleration, per-game keymapping and a 3 MB download.</p>

<p align="center">
  <a href="https://github.com/aakashpadhiyar/Indie-Player/releases/latest/download/IndiePlayerPro.dmg"><b>⬇ Download for Mac (3.3 MB)</b></a> ·
  <a href="https://aakashpadhiyar.github.io/Indie-Player">Website</a> ·
  <a href="https://github.com/aakashpadhiyar/Indie-Player/releases/latest">Release notes</a>
</p>

> [!IMPORTANT]
> **The source code is not public.** This repository holds only the website (GitHub Pages) and the release downloads. Indie Player Pro is free to use, but closed source.

---

## Features

- 🎮 **A visual Controls editor.** Drag tiles onto the game: tap, repeated tap, WASD pad, aim and shoot, free look, MOBA skill pad, click-to-walk, zoom, scroll, swipe and macro. Bind keys, combos like Ctrl+1, mouse buttons and the wheel. Each game keeps its own layouts (**F1** switches); import and export them as files.
- ⚡ **GPU acceleration.** Indie OS, our own build of Android 12, runs on the Android Emulator with Apple's Hypervisor and host-GPU graphics.
- 🏠 **A home screen of just your apps.** Indie Home shows the Play Store (if added), a System apps folder and your apps. Open apps get tabs in the title bar (**⌘1–9** to switch).
- 🚀 **Apps as Mac apps.** Every app you install gets its own icon in Applications. Open it and only that app appears; close it and the player quits.
- 🪶 **Indie OS 3.** Our own lean Android 12 by Aakash Padhiyar, with Indie Home built in and about 30 bundled apps removed. It boots in about 20 seconds.
- 🎙️ **You control the mic and camera.** One click to block or allow each, a green chip while an app uses them, and the Mac only opens them when an app asks.
- ▶️ **Google Play, optional.** Add the real Play Store after Android starts; the app fetches only what it needs from Google onto your Mac (about 185 MB kept). Nothing of Google's is hosted here.
- ⚙️ **Settings in clear pages**: Performance, Display, Graphics, Game controls, Apps & Google Play, Storage, Preferences, Automation, Advanced, About.
- ⌨️ **Keyboard, mouse and trackpad.** Type into Android, paste with ⌘V, right-click to go back, and use two-finger scroll, pinch and rotate.
- 📦 **Drag-and-drop APK install.** Aurora Store, F-Droid and AdAway come preinstalled.
- 🔄 **Portrait and landscape** with a window that reshapes to fit.
- 🎛️ **Hardware presets** for CPU, RAM, disk, resolution, DPI and frame rate, saved as your defaults.
- 🤖 **Built-in MCP server (25 tools).** AI tools such as Claude Code can see the screen, tap, type, manage apps and edit keymaps. Local only and token protected. [Details below](#control-it-with-ai-built-in-mcp-server).
- 🔒 **No analytics and no ads.**

## Control it with AI: built-in MCP server

Indie Player Pro includes a local **Model Context Protocol (MCP)** server, so Claude Code or any MCP client can see the screen and control Android like a person would. Install an APK, open it, look at the screen, tap a button, fix a keymap.

**25 tools**

| Group | Tools |
|---|---|
| See | `screenshot`, `ui_elements`, `status`, `recents`, `wait` |
| Touch | `tap`, `swipe`, `long_press`, `pinch` |
| Type and keys | `type_text`, `press_key`, `key_down`, `key_up`, `hold_keys` (these go through your game keymap) |
| Apps | `list_apps`, `launch_app`, `stop_app`, `install_apk` |
| Screen | `rotate`, `set_orientation` |
| Keymaps | `get_keymaps`, `set_keymap`, `add_binding`, `clear_keymap`, `switch_layout` |

**Connect**

1. Open **Settings → Automation** and switch on **Enable automation server**. It is off by default.
2. Click **Copy Claude Code command** (or **Copy JSON config** for other clients) and run it. It looks like this:
   ```sh
   claude mcp add --transport http indie-player-pro http://127.0.0.1:19502/mcp --header "Authorization: Bearer <your token>"
   ```
3. Ask your AI to use the `indie-player-pro` tools, for example *"install this APK, open it and tell me what's on screen"*.

**Safe by default:** it listens on `127.0.0.1` only, every request needs your access token, and requests from web pages are rejected. You can change the port or regenerate the token in Settings. Anyone with the token can control the emulator, so keep it private.

## Install

1. Download **[IndiePlayerPro.dmg](https://github.com/aakashpadhiyar/Indie-Player/releases/latest/download/IndiePlayerPro.dmg)** (3.3 MB) and drag the app to **Applications**.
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
