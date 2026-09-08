# Using RetroArch Cores

> **This feature was removed in OpenEmu-Silicon 1.3.1.**
>
> OpenEmu no longer loads libretro cores from a RetroArch installation, and the
> RetroArch section is gone from **Preferences → Cores**. This page is kept so
> older links still lead somewhere.

## What changed

Every system except Commodore 64 already had a native core, and native cores are
faster, better supported, and the only ones that receive RetroAchievements, cheats,
and save-state work. Keeping a second, less capable path running alongside them cost
more than it returned, so it was removed in favour of fewer cores that are fully
supported.

Commodore 64 was the only system that depended on RetroArch, and that path was
already broken — keyboard input crashed games. C64 now has no core: the system, its
artwork, and its controller settings all remain, the same as PlayStation 2 and
Sega VMU. A native VICE core is planned in
[#546](https://github.com/OpenEmu-Silicon/OpenEmu-Silicon/issues/546).

## What you need to do

Nothing. The first time you launch 1.3.1, any RetroArch cores you installed are
removed automatically, and any system set to use one falls back to its native core.

Your RetroArch installation itself is untouched — OpenEmu only ever read from it,
and it will keep working normally in RetroArch.

## Save states

A save state only works in the core that wrote it, so **save states created with a
RetroArch core cannot be restored.**

Picking one asks *"This save state was created with a different core. Do you want to
switch to that core now?"*

- **Cancel** starts the game on the native core from the beginning, without restoring.
- **Change Core** reports that the core cannot be found — it no longer exists in any
  version of OpenEmu, so there is nothing to switch to.

Either way the state cannot be restored, and nothing crashes.

**Battery saves are not affected.** In-game saves — the ones the game itself writes
to its cartridge or memory card — are independent of the core and survive. Only save
states are lost.

Affected states can be deleted from the **Save States** section of the library
sidebar. Note that auto save states do not appear in a game's right-click
"Play Save State" menu; that menu only lists states you saved manually.

## These are unaffected

Three features share the "Libretro" name and are **not** part of this removal:

- **Libretro cheat database** — browsing and applying online cheat codes.
- **Libretro box art** — cover art lookups.
- **RetroAchievements** — unrelated despite also being called a "bridge" internally.

All three work exactly as before.

## Shaders

Shader support is also unaffected. OpenEmu uses the same upstream
[slang-shaders](https://github.com/libretro/slang-shaders) library RetroArch does,
and you do not need RetroArch installed for it. See [[Shaders]].
