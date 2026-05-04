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

RetroArch cores that render using software (CPU) work correctly through the bridge. Cores that require a GPU context (OpenGL/Vulkan) crash on launch — they show **"GPU required"** in the core picker as a reminder.

| Status | Examples |
|--------|---------|
| ✅ Works | mGBA (GBA/GB/GBC), Gambatte (GB/GBC), Nestopia (NES), Snes9x (SNES), Beetle PSX (PlayStation), PPSSPP (PSP — has internal software fallback), VICE x64 (C64), FB Alpha 2012 CPS-2 (Arcade) |
| ❌ GPU required — not yet supported | Flycast (Dreamcast), Dolphin (GameCube/Wii), Mupen64Plus-Next (N64), melonDS (DS) |

melonDS has a software renderer in its settings, but the RetroArch port requests a hardware context at startup before the renderer option can be changed — so it crashes under the current bridge. GPU rendering support is tracked in [issue #221](https://github.com/nickybmon/OpenEmu-Silicon/issues/221).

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
