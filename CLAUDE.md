# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

ZMK firmware configuration for a Kinesis Advantage 360 Pro split wireless keyboard (nRF52840). Uses a custom ZMK fork (`refil/zmk`, branch `adv360-z3.5-2`) via `config/west.yml`.

## Build Commands

**Local build** (requires Docker or Podman + Make):
```bash
make          # Build both left and right .uf2 firmware
make left     # Build left side only
make clean    # Remove firmware artifacts and Docker image
```

**CI build**: Push to GitHub triggers Actions workflow producing two artifact sets (with and without Clique/Studio support). Download .uf2 files from the Actions run.

**Flashing**: Copy .uf2 to the keyboard's USB drive after entering bootloader mode (Mod+Macro1 for left, Mod+Macro3 for right).

There are no tests or linters for this project.

## Architecture

The build compiles separate firmware for left and right halves (`adv360_left` / `adv360_right` boards). The local build runs inside a Docker container that does `west init` → `west update` → `west build` for each side. The CI workflow (`.github/workflows/build.yml`) does the same with caching.

### Key Files

- **`config/adv360.keymap`** — Main keymap: 5 layers (default, keypad, fn, mod, restricted/training), custom behaviors (`hm` homerow mods, `gqt` global-quick-tap)
- **`config/macros.dtsi`** — Macro definitions (bracket pairs, OS shortcuts, Studio macros at bottom)
- **`config/west.yml`** — ZMK manifest pointing to the Kinesis fork
- **`config/boards/arm/adv360/`** — Board definitions, pin configs, defconfigs for left/right
- **`bin/get_version.sh`** / **`bin/get_version_local.sh`** — Generate `config/version.dtsi` at build time (date+branch+commit as keycode macro)

### Keymap Structure

Layers are numbered 0-4. Layer 4 (`restricted`) is a training mode toggled from layers 0/1 (`tog 4`) that blocks shortcut keys. Three additional reserved layers (`extra1`-`extra3`) exist for ZMK Studio.

The mod layer (3) contains: Bluetooth profile selection, bootloader entry, `&studio_unlock`, `&stp STP_BAT`, backlight/RGB controls, and the version macro.

`config/keymap.json` is a secondary JSON representation for the Keymap Editor — it must be manually kept in sync with the `.keymap` file.

## Git Setup

- **origin** → `sortega/Adv360-Pro-ZMK` (personal fork)
- **upstream** → `KinesisCorporation/Adv360-Pro-ZMK` (official Kinesis repo)
- Main development branch: `V3.0`
- `config/version.dtsi` is generated at build time and gitignored
