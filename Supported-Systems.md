# Supported Systems

All systems run natively on Apple Silicon (ARM64). No Rosetta required.

| System | Core | File Extensions | BIOS Required |
|--------|------|----------------|---------------|
| Atari 2600 | [Stella](https://stella-emu.github.io) | `.a26`, `.bin` | No |
| Atari 5200 | [Atari800](https://atari800.github.io) | `.a52`, `.bin` | Yes — `5200.rom` |
| Atari 7800 | [ProSystem](https://gitlab.com/jgemu/prosystem) | `.a78` | No |
| Atari Jaguar | [VirtualJaguar](https://github.com/OpenEmu/VirtualJaguar-Core) | `.j64`, `.jag` | No |
| Atari Lynx | [Mednafen](https://mednafen.github.io) | `.lnx` | Yes — `lynxboot.img` |
| ColecoVision | [JollyCV](https://github.com/OpenEmu/JollyCV-Core) | `.col`, `.rom` | No |
| Famicom Disk System | [Nestopia](https://gitlab.com/jgemu/nestopia) | `.fds` | Yes — `disksys.rom` |
| Game Boy / GBC | [Gambatte](https://gitlab.com/jgemu/gambatte) | `.gb`, `.gbc` | No |
| Game Boy Advance | [mGBA](https://mgba.io) 0.10.5 | `.gba` | No |
| Game Gear | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX) | `.gg` | No |
| Intellivision | [Bliss](https://github.com/jeremiah-sypult/BlissEmu) | `.bin`, `.int`, `.intv`, `.rom` | Yes — `exec.bin`, `grom.bin` |
| MSX | [blueMSX](https://github.com/OpenEmu/blueMSX-Core) | `.rom`, `.mx1`, `.mx2` | No |
| Nintendo (NES) / Famicom | [Nestopia](https://gitlab.com/jgemu/nestopia), [FCEU](https://github.com/TASEmulators/fceux) | `.nes` | No |
| Nintendo 64 | [Mupen64Plus](https://mupen64plus.org) | `.n64`, `.v64`, `.z64` | No |
| Odyssey² / Videopac+ | [O2EM](https://sourceforge.net/projects/o2em/) | `.bin` | Yes — `o2rom.bin` |
| PC Engine / TurboGrafx-16 | [Mednafen](https://mednafen.github.io) | `.pce` | No |
| PC Engine CD / TurboGrafx-CD | [Mednafen](https://mednafen.github.io) | `.cue`, `.ccd`, `.m3u` | Yes — `syscard3.pce` |
| Pokémon Mini | [PokeMini](https://github.com/pokerazor/pokemini) | `.min` | No |
| Sega 32X | [picodrive](https://github.com/notaz/picodrive) | `.bin`, `.32x` | No |
| Sega CD / Mega-CD | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX) | `.cue` | Yes — regional BIOS |
| Sega Dreamcast | [Flycast](https://github.com/flyinghead/flycast) | `.gdi`, `.cdi` | Yes — `dc_boot.bin`, `dc_flash.bin` |
| Sega Genesis / Mega Drive | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX) | `.bin`, `.gen`, `.md`, `.smd` | No |
| Sega Master System | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX) | `.sms` | No |
| Sega Saturn | [Mednafen](https://mednafen.github.io) | `.cue`, `.ccd`, `.m3u` | Yes — regional BIOS |
| Sony PlayStation | [Mednafen](https://mednafen.github.io) | `.cue`, `.ccd`, `.m3u` | Yes — regional BIOS |
| Sony PSP | [PPSSPP](https://github.com/hrydgard/ppsspp) | `.iso`, `.cso` | No |
| Super Nintendo (SNES) | [Snes9x](https://github.com/snes9xgit/snes9x) 1.63 | `.sfc`, `.smc` | No* |
| Vectrex | [VecXGL](https://github.com/james7780/VecXGL) | `.bin`, `.gam`, `.vec` | No |
| Watara Supervision | [Potator](https://github.com/alekmaul/potator) | `.sv` | No |
| WonderSwan | [Mednafen](https://mednafen.github.io) | `.ws`, `.wsc` | No |
| 3DO | [4DO](https://github.com/fourdo/fourdo) | `.iso`, `.cue` | No |

\* SNES only needs BIOS for 3 specific games (SD Gundam GX, Hayazashi Nidan Morita Shogi 1 & 2). See [[BIOS Files]].

---

## Planned / In Progress

| System | Status |
|--------|--------|
| Nintendo DS | In progress — melonDS integration |
| Arcade / MAME | Planned — system plugin ready, core integration pending |
| Nintendo GameCube | Planned — high complexity, community work ongoing |

See [docs/roadmap.md](https://github.com/nickybmon/OpenEmu-Silicon/blob/main/docs/roadmap.md) in the repository for full details.

---

## BIOS Details

For MD5 checksums and installation instructions for every system that requires a BIOS, see [[BIOS Files]].
