# The Libretro Bridge

> **The libretro bridge was removed in OpenEmu-Silicon 1.3.1.**
>
> This page is kept as a record of what it was and why it is gone. For what the
> removal means in practice, see [[Using-RetroArch-Cores]].

## What it was

The [libretro project](https://www.libretro.com) defines a standard C interface that
RetroArch-compatible emulators implement. The bridge was a piece of code inside
OpenEmu-Silicon that loaded one of those pre-built core files at runtime and
translated between the libretro interface and OpenEmu's own.

The appeal was cost. Every native core in this repo carries a full copy of an
emulator's source, an Xcode project to build it for Apple Silicon, and a hand-written
wrapper. That is weeks of work per system. The bridge promised new systems for a
fraction of that.

## Why it was removed

The trade turned out to be worse than it looked.

- **It underperformed native cores** on compatibility, performance, and save states.
- **It never gained the features that matter.** No RetroAchievements support, no
  `RETRO_ENVIRONMENT_SET_MEMORY_MAPS` handling, no runahead. Each would have been a
  significant project on its own.
- **Half of it was never ours.** The core doing the actual emulation was a `.dylib`
  from someone else's build, so a bug could easily sit somewhere this project could
  not reach, diagnose, or fix.
- **It was unmaintained.** The contributor who designed and built it stopped
  contributing after the work merged, and no maintenance happened afterward.
- **It bought almost nothing in coverage.** Commodore 64 was the only system that
  depended on it, and that path was already broken — keyboard input crashed games.

The decision was to stop maintaining a second-class path and put the effort into
fewer, fully-featured native cores this project actually owns and understands.

## What replaced it

Nothing, for C64 specifically — it now has no core, alongside PlayStation 2 and
Sega VMU. A native VICE port is tracked in
[#546](https://github.com/OpenEmu-Silicon/OpenEmu-Silicon/issues/546), and that is
where working C64 support will come from.

Every other system the bridge could theoretically have covered already had a native
core.

## Not to be confused with

Several things share this vocabulary and are still very much present:

- **Libretro cheat database** — online cheat code browsing.
- **Libretro box art** — cover art lookups.
- **slang-shaders** — the shader library OpenEmu shares with RetroArch. See [[Shaders]].
- **RetroAchievements** — internally called a "bridge" too, but entirely unrelated.
