# The Libretro Bridge

OpenEmu-Silicon ships with around 25 emulation cores. Most of them are built from source as part of this repo — every core has its own copy of an emulator's C/C++ codebase, an Xcode project to compile it for Apple Silicon, and a hand-written wrapper that connects it to OpenEmu's internals.

That model works, but it's expensive. Every new system means weeks or months of porting and wrapper writing. Every core update means manually merging upstream changes against the ARM64 patches that already live in the source. And the repo itself carries hundreds of megabytes of third-party code.

The libretro bridge is a different way to load some cores — one that trades a bit of debugging depth for a dramatically lower cost to add and maintain them. This page explains what it is, what it changes for you as a player, and why this fork is using it.

---

## What it is

The [libretro project](https://www.libretro.com) defines a standard C interface that every RetroArch-compatible emulator implements. There are over a hundred libretro cores covering nearly every system you can think of, and the libretro project publishes pre-built versions of those cores for Apple Silicon every night.

The bridge is a small piece of code inside OpenEmu-Silicon that knows how to load one of those pre-built core files at runtime and translate between the libretro interface and OpenEmu's own internal interface. To OpenEmu, a bridge-loaded core looks and behaves exactly like a native one — same library UI, same controller mapping, same save states, same update notifications. The only difference is how the core got into the app.

## What changes for you

Nothing visible. The bridge is an internal implementation detail. You'll see:

- The same library, the same cover art, the same import flow
- The same controller configuration in preferences
- The same save state and screenshot management
- The same "Open With" menu when a system has multiple cores
- The same update notifications

This is not a launcher and it's not RetroArch-in-disguise. The core still runs inside OpenEmu's process, OpenEmu still draws every pixel of UI, and the experience is the same one you've always had with this app. The bridge is just plumbing.

## Why this fork is using it

Some systems have sat at "no core available" for a long time — Commodore 64, Arcade/MAME, and others — because the cost of bringing them in the traditional way is too high for a project maintained by one person. The bridge makes those systems realistic to add. A working version of a new system can come together in hours instead of weeks.

It also gives this fork a sustainable way to keep up with upstream emulator improvements. When a libretro core gets a fix for a bug or improves compatibility with a game, picking up that fix is a matter of curating and shipping a new version of the binary, not merging weeks of source changes by hand.

## How this fork uses it (the short version)

The bridge isn't a wholesale replacement for the way cores work today. Each core in OpenEmu-Silicon is one of two types, picked on a case-by-case basis:

- **Native cores** — built from source, with custom wrappers and ARM64 patches. Used for cores that already work well, that have significant custom work invested in them (like Flycast and Mupen64Plus), or where source-level access matters for debugging.
- **Bridge cores** — pre-built libretro binaries loaded through the translator. Used for new systems that don't have a native core yet, and for cases where source-level maintenance has become unsustainable.

A native core is never replaced by a bridge core unless the bridge version is proven equal or better. The two types coexist indefinitely.

## How updates work

Bridge cores are not updated live from the libretro buildbot. Every shipped bridge core is curated: a specific upstream build is tested, frozen, hosted on the project's own GitHub Releases, and delivered through Sparkle. The version is pinned in the appcast — your app only updates when this fork ships an update, the same way native cores are updated today.

This matters because the buildbot only publishes a "latest" build with no version history and no rollback path. Curating gives this fork a QA gate and the ability to hold back a bad update. The full process is documented in [`docs/core-update-process.md`](https://github.com/nickybmon/OpenEmu-Silicon/blob/main/docs/core-update-process.md).

## Trade-offs

- **Less direct control over a core's internals.** Native cores can be patched at the source level to fix a specific bug or quirk. Bridge cores are binaries — fixes have to come from upstream first.
- **Harder debugging.** A crash inside a bridge core's binary doesn't have the source-level context you get with a native core. For stable cores this rarely matters; for cores with active issues it's a real limitation.
- **Dependence on upstream builds.** If the libretro buildbot is down or a build is broken, you wait. With native cores everything builds locally.

These are the reasons the answer isn't "just use the bridge for everything."

## Why this is different from RetroArch or other launchers

RetroArch and EmulationStation are launchers — they orchestrate separate emulator processes and present a frontend over them. OpenEmu has always been different: cores are embedded inside the app, the UI is fully native macOS, and the player never leaves OpenEmu to play a game.

The bridge does not change any of that. The core still runs inside OpenEmu's process. Save states are still OpenEmu's. The library is still OpenEmu's. The reason for the bridge isn't to become RetroArch — it's to give a one-person project a realistic way to support more systems without cutting any of the things that make OpenEmu what it is.

---

_Want to help work on the bridge? See [`CONTRIBUTING.md`](https://github.com/nickybmon/OpenEmu-Silicon/blob/main/CONTRIBUTING.md) and the [project board](https://github.com/users/nickybmon/projects/5)._
