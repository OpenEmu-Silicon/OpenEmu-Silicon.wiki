# Compiling From Source

These instructions are for contributors who want to build OpenEmu-Silicon from source.

## Requirements

- Apple Silicon Mac (M1 / M2 / M3 / M4)
- macOS 11.0 or later (macOS 14 Sonoma or later recommended for development)
- Xcode 15 or later (Xcode 26 used for active development)
- Git

## Clone the Repository

```bash
git clone https://github.com/OpenEmu-Silicon/OpenEmu-Silicon.git
cd OpenEmu-Silicon
```

> Note: Core directories in this repo are flattened regular directories, not active git submodules. Do not run `git submodule init`.

## Open in Xcode

```bash
open OpenEmu-metal.xcworkspace
```

Use **`OpenEmu-metal.xcworkspace`** — not `OpenEmu.xcworkspace`, which is the legacy OpenGL workspace.

## Build from the Command Line

```bash
xcodebuild \
  -workspace OpenEmu-metal.xcworkspace \
  -scheme OpenEmu \
  -configuration Debug \
  -destination 'platform=macOS,arch=arm64' \
  build
```

A successful build will produce `OpenEmu.app` in:
```
~/Library/Developer/Xcode/DerivedData/OpenEmu-metal-*/Build/Products/Debug/
```

Launch it directly:
```bash
open ~/Library/Developer/Xcode/DerivedData/OpenEmu-metal-*/Build/Products/Debug/OpenEmu.app
```

## Building Individual Cores

The main `OpenEmu` scheme does not build core plugins. Each core has its own scheme. Use the scheme name shown in the table below:

| Core | Scheme name |
|------|-------------|
| 3DO (4DO) | `OpenEmu + 4DO` |
| GameCube / Wii | `Dolphin` |
| Dreamcast | `OpenEmu + Flycast` |
| Nintendo 64 | `OpenEmu + Mupen64Plus` |
| Atari 2600 | `OpenEmu + Stella` |
| SNES (BSNES) | `OpenEmu + BSNES` |

Example — build the 3DO core:

```bash
xcodebuild \
  -workspace OpenEmu-metal.xcworkspace \
  -scheme "OpenEmu + 4DO" \
  -configuration Debug \
  -destination 'platform=macOS,arch=arm64' \
  build 2>&1 | tail -10
```

> **Note:** The 4DO scheme was previously listed as "not configured for the build action" when using `-scheme 4DO`. The correct scheme is `OpenEmu + 4DO`. This was confirmed fixed in [PR #175](https://github.com/OpenEmu-Silicon/OpenEmu-Silicon/pull/175).

After building a core, install it with the helper script:

```bash
./Scripts/install-core.sh 4DO
```

---

## Important: Core Plugins

Building the `OpenEmu` scheme does **not** update the emulation cores installed in:
```
~/Library/Application Support/OpenEmu/Cores/
```

Cores are loaded from that folder at runtime and will **silently shadow any changes** you make to core code in DerivedData. After modifying a core, you must manually reinstall it:

```bash
# Replace "Flycast" with the name of the core you changed
DERIVED=$(find ~/Library/Developer/Xcode/DerivedData/OpenEmu-metal-*/Build/Products/Debug/Flycast.oecoreplugin -maxdepth 0 | head -1)
DEST=~/Library/Application\ Support/OpenEmu/Cores/Flycast.oecoreplugin
rm -rf "$DEST"
cp -R "$DERIVED" "$DEST"
codesign --force --sign - "$DEST"
```

## Contributing

See [CONTRIBUTING.md](https://github.com/OpenEmu-Silicon/OpenEmu-Silicon/blob/main/.github/CONTRIBUTING.md) in the repository for the contribution workflow.
