# Why Native ARM64 Matters (and What Happens to Rosetta 2)

## The short version

The original OpenEmu hasn't had a release since 2022. On Apple Silicon Macs, it runs through Rosetta 2 — Apple's x86-to-ARM translation layer. Rosetta is good enough that most people never notice. But Rosetta 2 has a confirmed end of life, and this build exists so OpenEmu doesn't go with it.

---

## What Rosetta 2 actually is

When Apple transitioned from Intel to Apple Silicon in 2020, they included Rosetta 2 as a compatibility bridge. It translates x86 instructions into ARM64 instructions at runtime, letting Intel apps run on M-series chips without modification.

For most apps this is seamless. Emulators are a heavier case — they're already doing CPU translation themselves (running game code meant for a SNES, N64, or PlayStation CPU on your Mac's chip). Running an emulator through Rosetta means you're translating twice: the emulation core translates game CPU instructions into x86, then Rosetta translates those x86 instructions into ARM64. Native ARM64 cuts out the middle step entirely.

---

## The confirmed end-of-life timeline

This isn't speculation. Apple has announced a specific deprecation path:

| macOS version | Expected | Rosetta 2 status |
|---------------|----------|-----------------|
| macOS 26 (Tahoe) | 2025 | Fully supported — last version to support Intel Macs |
| macOS 26.4+ | 2026 | **Adds a notification warning** when you launch any Rosetta app, directing you to find a native alternative |
| macOS 27 | Fall 2026 | Supported |
| macOS 28 | Fall 2027 | **Largely discontinued.** Apple will keep a narrow subset for unmaintained legacy gaming titles, but general Rosetta 2 support ends |

When macOS 28 ships, the original OpenEmu will not launch. This build will be unaffected.

The macOS 26.4 notification is worth paying attention to — if you're still on the original OpenEmu, you'll start seeing an alert every time you open it telling you to find a native version.

---

## What this build does differently

**Native ARM64 cores**
Every emulation core in this build — 30+ systems — has been ported to ARM64 and compiles natively for Apple Silicon. No Rosetta translation at any layer.

**Metal renderer**
The original OpenEmu used OpenGL, which Apple deprecated in 2018. This build uses Metal, Apple's native graphics API. Beyond being the supported path, Metal gives the renderer direct access to GPU features on Apple Silicon chips.

**Active maintenance**
The original project hasn't had a release since 2022. This fork has been actively developed: new cores added (PSP via PPSSPP, N64 revived via Mupen64Plus, Dreamcast migrated to Flycast), core versions updated (SNES9x 1.63.1, mGBA 0.10.6), [RetroAchievements](https://retroachievements.org) integrated across 9 cores, and full macOS 26 (Tahoe) compatibility verified.

---

## Where you'll actually notice a performance difference

For lightweight systems, native vs. Rosetta probably won't feel different:
- NES, SNES, Game Boy, GBA, Sega Genesis — these are well within the headroom of both approaches

For heavier systems, native execution makes a real difference:
- **Nintendo 64** — Mupen64Plus with its dynarec (dynamic recompiler) runs noticeably better native
- **PlayStation** — reduced CPU overhead on the Mednafen core
- **Dreamcast / PSP** — Flycast and PPSSPP are both computationally demanding; native ARM64 + Metal means lower CPU load and less fan activity during long sessions

Battery life and thermals are also meaningfully better — Rosetta adds overhead that keeps the chip working harder even when the emulation itself is light.

---

## Migrating from original OpenEmu

Your game library, save files, and save states are all stored in `~/Library/Application Support/OpenEmu/` and are fully compatible. You don't need to reimport anything.

1. Download the latest DMG from the [Releases](https://github.com/OpenEmu-Silicon/OpenEmu-Silicon/releases) page
2. Open it and drag OpenEmu-Silicon to Applications
3. Launch it — your library will appear exactly as you left it

If you had BIOS files set up for systems like Sega CD, Saturn, or Dreamcast, those carry over automatically since they live in the same support directory.
