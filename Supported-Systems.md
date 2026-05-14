# Supported Systems

All systems run natively on Apple Silicon (ARM64). No Rosetta required.

## Status key

| Symbol | Meaning |
|--------|---------|
| ✅ Working | Builds, installs, and plays games |
| ⚠️ Partial | Installs but has known issues |
| 🔧 In progress | Active development — not ready for general use |
| ❌ No core | System plugin exists in the UI; no emulator core yet |
| 🏆 | [RetroAchievements](https://retroachievements.org) supported — see [[RetroAchievements]] for setup |

---

## Working systems

| System | Core | File Extensions | BIOS Required | Status |
|--------|------|----------------|---------------|--------|
| Atari 2600 | [Stella](https://stella-emu.github.io) 3.9.3 | `.a26`, `.bin` | No | ✅ |
| Atari 5200 | [Atari800](https://atari800.github.io) 3.1.0 | `.a52`, `.bin` | Yes — `5200.rom` | ⚠️ Games load and audio plays, but the screen is blank on some hardware. ([#432](https://github.com/nickybmon/OpenEmu-Silicon/issues/432)) |
| Atari 7800 | [ProSystem](https://gitlab.com/jgemu/prosystem) 1.5.2 | `.a78` | No | ✅ |
| Atari 8-bit | [Atari800](https://atari800.github.io) 3.1.0 | `.atr`, `.xex` | No | ✅ |
| Atari Jaguar | [VirtualJaguar](https://github.com/OpenEmu/VirtualJaguar-Core) | `.j64`, `.jag` | No | ⚠️ Core is available in Preferences → Cores but must be downloaded and installed first. If it doesn't appear, open Preferences → Cores and click the download button. ([#172](https://github.com/nickybmon/OpenEmu-Silicon/issues/172)) |
| Atari Lynx | [Mednafen](https://mednafen.github.io) | `.lnx` | Yes — `lynxboot.img` | ✅ |
| ColecoVision | [JollyCV](https://github.com/OpenEmu/JollyCV-Core) 1.0.1 / [blueMSX](https://github.com/OpenEmu/blueMSX-Core) 2.8.3 | `.col`, `.rom` | No | ✅ |
| Famicom Disk System | [Nestopia](https://gitlab.com/jgemu/nestopia) | `.fds` | Yes — `disksys.rom` | ✅ |
| Game Boy | [Gambatte](https://gitlab.com/jgemu/gambatte) 0.5.2 | `.gb` | No | ✅ 🏆 |
| Game Boy Advance | [mGBA](https://mgba.io) 0.10.6 | `.gba` | No | ✅ 🏆 |
| Game Boy Color | [Gambatte](https://gitlab.com/jgemu/gambatte) / [mGBA](https://mgba.io) | `.gbc` | No | ✅ 🏆 |
| Game Gear | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX) / [CrabEmu](https://github.com/OpenEmu/CrabEmu-Core) | `.gg` | No | ✅ 🏆 |
| Intellivision | [Bliss](https://github.com/jeremiah-sypult/BlissEmu) | `.bin`, `.int`, `.intv`, `.rom` | Yes — `exec.bin`, `grom.bin` | ✅ |
| MSX | [blueMSX](https://github.com/OpenEmu/blueMSX-Core) 2.8.3 | `.rom`, `.mx1`, `.mx2` | No | ⚠️ Core is available in Preferences → Cores but must be downloaded and installed first. If it doesn't appear, open Preferences → Cores and click the download button. ([#172](https://github.com/nickybmon/OpenEmu-Silicon/issues/172)) |
| Neo Geo Pocket | [Mednafen](https://mednafen.github.io) | `.ngp`, `.ngc` | No | ✅ |
| Nintendo (NES) / Famicom | [Nestopia](https://gitlab.com/jgemu/nestopia) 1.52.1 / [FCEU](https://github.com/TASEmulators/fceux) 2.6.7 | `.nes` | No | ✅ 🏆 |
| Nintendo 64 | [Mupen64Plus](https://mupen64plus.org) 2.5.11 | `.n64`, `.v64`, `.z64` | No | ✅ Upgrades in progress: mupen64plus-core 2.5.9 → 2.6.0 ([#486](https://github.com/nickybmon/OpenEmu-Silicon/issues/486)), GLideN64 2.0 → 4.0 ([#487](https://github.com/nickybmon/OpenEmu-Silicon/issues/487)) |
| Odyssey² / Videopac+ | [O2EM](https://sourceforge.net/projects/o2em/) 1.16 | `.bin` | Yes — `o2rom.bin` | ✅ |
| PC Engine / TurboGrafx-16 | [Mednafen](https://mednafen.github.io) | `.pce` | No | ✅ |
| PC Engine CD / TurboGrafx-CD | [Mednafen](https://mednafen.github.io) | `.cue`, `.ccd`, `.m3u` | Yes — `syscard3.pce` | ✅ |
| PC-FX | [Mednafen](https://mednafen.github.io) | `.cue` | Yes — regional BIOS | ✅ |
| Pokémon Mini | [PokeMini](https://github.com/pokerazor/pokemini) 0.6.0 | `.min` | No | ✅ |
| GameCube | [Dolphin](https://dolphin-emu.org) | `.iso`, `.gcm`, `.gcz`, `.rvz`, `.ciso` | No | ✅ Available in Preferences → Cores. Save states from original OpenEmu (x86) are not compatible. |
| Sega 32X | [picodrive](https://github.com/notaz/picodrive) 1.93 | `.bin`, `.32x` | No | ✅ |
| Sega CD / Mega-CD | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX) / [picodrive](https://github.com/notaz/picodrive) | `.cue` | Yes — regional BIOS | ✅ 🏆 |
| Sega Dreamcast | [Flycast](https://github.com/flyinghead/flycast) v2024.09.30 | `.gdi`, `.cdi` | Yes — `dc_boot.bin`, `dc_flash.bin` | ✅ If a game shows a black screen on first launch, close and relaunch — it will work. |
| Sega Genesis / Mega Drive | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX) 1.7.5.2 | `.bin`, `.gen`, `.md`, `.smd` | No | ✅ 🏆 |
| Sega Master System | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX) / [CrabEmu](https://github.com/OpenEmu/CrabEmu-Core) | `.sms` | No | ✅ 🏆 |
| Sega Saturn | [Mednafen](https://mednafen.github.io) | `.cue`, `.ccd`, `.m3u` | Yes — regional BIOS | ⚠️ Core works but Saturn is not registered in oecores.xml — won't appear in Settings → Cores ([issue](https://github.com/nickybmon/OpenEmu-Silicon/issues)) |
| SG-1000 | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX) | `.sg` | No | ✅ 🏆 |
| Sony PlayStation | [Mednafen](https://mednafen.github.io) 1.26.2 | `.cue`, `.ccd`, `.m3u` | Yes — regional BIOS | ✅ |
| Sony PSP | [PPSSPP](https://github.com/hrydgard/ppsspp) | `.iso`, `.cso` | No | ⚠️ Black screen on launch — core needs rework ([#131](https://github.com/nickybmon/OpenEmu-Silicon/issues/131)) |
| Super Nintendo (SNES) | [Snes9x](https://github.com/snes9xgit/snes9x) 1.63.1 / [BSNES](https://github.com/bsnes-emu/bsnes) | `.sfc`, `.smc` | No* | ✅ 🏆 |
| Vectrex | [VecXGL](https://github.com/james7780/VecXGL) | `.bin`, `.gam`, `.vec` | No | ✅ |
| Virtual Boy | [Mednafen](https://mednafen.github.io) | `.vb` | No | ✅ Rendering improvement in progress: red-viper VIP render-time emulation ([#439](https://github.com/nickybmon/OpenEmu-Silicon/issues/439)) |
| Watara Supervision | [Potator](https://github.com/alekmaul/potator) | `.sv` | No | ✅ |
| Wii | [Dolphin](https://dolphin-emu.org) | `.iso`, `.wbfs`, `.ciso`, `.wad` | No | ⚠️ Included with the Dolphin core — experimental, not fully tested. ([#142](https://github.com/nickybmon/OpenEmu-Silicon/issues/142)) |
| WonderSwan | [Mednafen](https://mednafen.github.io) | `.ws`, `.wsc` | No | ✅ |
| 3DO | [4DO](https://github.com/fourdo/fourdo) 2.3.1 | `.iso`, `.cue` | Yes — `panafz10.bin` | ✅ |

\* SNES only needs BIOS for 3 specific games (SD Gundam GX, Hayazashi Nidan Morita Shogi 1 & 2). See [[BIOS Files]].

---

## In progress

| System | Core | Status |
|--------|------|--------|
| Nintendo DS | [DeSmuME](https://desmume.org) | 🔧 No ARM64 build has shipped. DeSmuME integration from the TASEmulators upstream is tracked in [#484](https://github.com/nickybmon/OpenEmu-Silicon/issues/484). NDS cannot be played yet. |
| Sony PSP | [PPSSPP](https://github.com/hrydgard/ppsspp) | 🔧 Integrated but broken — black screen on launch. Needs Metal renderer and core update. ([#131](https://github.com/nickybmon/OpenEmu-Silicon/issues/131), [#137](https://github.com/nickybmon/OpenEmu-Silicon/issues/137)) |

---

## No core (system plugin only)

These systems appear in the app UI but there is no emulation core — games cannot be played.

| System | Situation |
|--------|-----------|
| Arcade / MAME | ⚠️ No native core. MAME 2010 (v0.139) is playable via the RetroArch local core picker — see [[Using-RetroArch-Cores]]. Known issue: vertically-oriented (TATE-mode) games appear rotated 90°. ([#482](https://github.com/nickybmon/OpenEmu-Silicon/issues/482)) |
| Commodore 64 | ⚠️ No native core. VICE x64 is playable via the RetroArch local core picker — see [[Using-RetroArch-Cores]]. Known issue: keyboard input causes crashes. ([#390](https://github.com/nickybmon/OpenEmu-Silicon/issues/390)) |
| PlayStation 2 | ❌ System plugin exists. No PS2 emulator has ever had a working OpenEmu wrapper. Very high complexity — not planned. |
| Sega VMU | ❌ System plugin exists. The VMU is a Dreamcast memory card peripheral, not a standalone console — no emulator is expected here. |

---

## Out of scope

Not planned for this fork:

| System | Reason |
|--------|--------|
| Nintendo 3DS | [Azahar](https://github.com/azahar-emu/azahar) (Citra fork) ships native ARM64 macOS builds and has a libretro core that exposes a clean C API — the most viable path to an OpenEmu wrapper. High complexity, not currently planned, but no longer "no suitable emulator". Tracked in [#176](https://github.com/nickybmon/OpenEmu-Silicon/issues/176). |
| PlayStation Vita | No suitable emulator with a clean embedding API. |
| Nintendo Switch | Yuzu/Ryujinx are not suitable for plugin embedding. |

---

## BIOS details

For MD5 checksums and installation instructions for every system that requires a BIOS, see [[BIOS Files]].
