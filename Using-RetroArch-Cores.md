# Using RetroArch Cores

OpenEmu Silicon can use cores you've already installed through [RetroArch](https://www.retroarch.com/) on your Mac — no manual setup required. If RetroArch is installed, OpenEmu automatically discovers its cores and surfaces them in **Preferences → Cores**.

---

## How it works

OpenEmu scans `~/Library/Application Support/RetroArch/cores/` for installed libretro `.dylib` files. For each one it finds a matching `.info` file in `~/Library/Application Support/RetroArch/info/` and reads the core name and supported systems.

Discovered cores appear in the **Select Core** dropdown alongside official OpenEmu cores. When you select one for the first time, OpenEmu automatically creates a plugin wrapper (`.oecoreplugin`) in `~/Library/Application Support/OpenEmu/Cores/` that points at the RetroArch dylib.

---

## Requirements

- **RetroArch installed** at `/Applications/RetroArch.app` or with its data at `~/Library/Application Support/RetroArch/`
- **Cores downloaded** inside RetroArch (Main Menu → Online Updater → Core Downloader)
- **Core info files** present at `~/Library/Application Support/RetroArch/info/` (download via RetroArch → Online Updater → Update Core Info Files)

---

## Selecting a RetroArch core

1. Open **Preferences → Cores**
2. Find the system you want (e.g. Game Boy Advance)
3. Click the **Select Core** dropdown
4. Choose the RetroArch variant — it's listed with **(RetroArch)** in the name
5. Close Preferences — the selection is saved immediately

The next game you launch for that system will use the RetroArch core.

---

## Switching back to an official core

Open **Preferences → Cores**, find the system, and select the official core from the dropdown. The change takes effect immediately.

---

## Which cores work

Not every RetroArch core works yet — here's why, and how to tell at a glance which ones do.

### Why some cores don't work

Every emulator has to draw frames to the screen. Most older-console emulators do this entirely in software — the CPU does the work and hands OpenEmu a finished image. Those work fine through the bridge.

A handful of cores — mostly for systems that had 3D graphics (Nintendo 64, Dreamcast, GameCube/Wii) and some DS emulators — draw frames directly using the Mac's GPU via OpenGL or Vulkan. The bridge doesn't yet have a way to set up that GPU connection for a third-party core, so those cores crash on launch.

**How to tell before you try:** cores that require GPU rendering show **"— not yet supported"** next to their name in the Select Core dropdown. You can still select and install them, but launching a game will fail until GPU support lands in the bridge (tracked in [issue #221](https://github.com/nickybmon/OpenEmu-Silicon/issues/221)).

### Core compatibility table

| Status | Core (system) |
|--------|--------------|
| ✅ Works | Gambatte (Game Boy / GBC) |
| ✅ Works | mGBA (GBA / GB / GBC) |
| ✅ Works | Nestopia (NES / Famicom Disk System) |
| ✅ Works | Snes9x (SNES) |
| ✅ Works | Beetle PSX (PlayStation) |
| ✅ Works | PPSSPP (PSP) — uses an internal software fallback |
| ✅ Works | VICE x64 (Commodore 64) |
| ✅ Works | FB Alpha 2012 CPS-2 (Arcade) |
| ❌ GPU required | Mupen64Plus-Next (Nintendo 64) |
| ❌ GPU required | Flycast (Dreamcast) |
| ❌ GPU required | Dolphin (GameCube / Wii) |
| ❌ GPU required | melonDS (Nintendo DS) — has a software renderer, but the RetroArch port requests a GPU context at startup before that option can take effect |

If a core you want isn't in the list above, it's likely because it isn't installed in RetroArch yet, or its `.info` file maps it to a system OpenEmu doesn't recognise. See Troubleshooting below.

> **Arcade now has a native core.** OpenEmu Silicon ships a native [MAME](https://www.mamedev.org) 0.250 core — prefer it for arcade games (**Preferences → Cores → Arcade**) rather than a RetroArch core. The FB Alpha 2012 entry above remains available as an alternative. See [[Supported-Systems]].

---

## Troubleshooting

**The core I want isn't listed**

- Make sure the core is installed in RetroArch (it should appear in `~/Library/Application Support/RetroArch/cores/` as a `.dylib` file)
- Make sure core info files are up to date (RetroArch → Online Updater → Update Core Info Files)
- Restart OpenEmu — the scanner runs at startup

**Game launches but shows a black screen or crashes**

The core likely requires hardware rendering, which is not yet supported. Switch back to an official core for that system via Preferences → Cores.

**Nothing launches after trying a hardware-rendered core**

A crash can leave a background process running that blocks new launches. Quit OpenEmu fully (Cmd+Q) and reopen it.

---

## Technical details

When you select an uninstalled RetroArch core, OpenEmu creates a `.oecoreplugin` bundle in `~/Library/Application Support/OpenEmu/Cores/` with an `Info.plist` pointing at the RetroArch dylib via the `OELibretroCorePath` key. The plugin uses the libretro bridge (`OELibretroCoreTranslator`) rather than a native core class. The dylib itself is never copied — OpenEmu reads it in place from the RetroArch directory.
