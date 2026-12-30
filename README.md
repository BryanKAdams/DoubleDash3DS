<div align="center">

# Mario Kart: Double Dash!! 3DS

**An unofficial native New Nintendo 3DS port by BryanKAdamsTV.**

Bring your own USA GameCube disc.

[![New 3DS / New 2DS XL](https://img.shields.io/badge/console-New%203DS%20%7C%20New%202DS%20XL-0A84FF?style=for-the-badge)](#what-you-need)
[![Development alpha](https://img.shields.io/badge/status-development%20alpha-FFB000?style=for-the-badge)](#development-status)
[![Bring your own disc](https://img.shields.io/badge/game%20data-Bring%20your%20own%20disc-FF453A?style=for-the-badge)](#what-you-need)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/WD84X5wzyX)

[**Download 0.1.5 Alpha**](https://github.com/BryanKAdams/DoubleDash3DS/releases/tag/v0.1.5) · [Installation guide](docs/GUIDE.md) · [Controls](docs/GUIDE.md#controls) · [Testing](docs/TESTING.md) · [Changes](CHANGELOG.md) · [Issues](https://github.com/BryanKAdams/DoubleDash3DS/issues)

</div>

> [!WARNING]
> **Cancel any prompt to replace Melee.** Early Double Dash releases shared Melee’s title ID. The 0.1.5 player uses `000400000F6DDA00`. Leave Melee installed and preserve `/3ds/mkdd/`.

This public alpha requires your own USA disc. This repository contains documentation and releases. The game source, disc data, prepared cards and saves stay private.

## Highlights

- Native PICA200 graphics, with standard, wide and stereoscopic 3D display modes.
- Single-player racing, Grand Prix, Time Trial and three battle modes.
- Original disc-derived menus and race artwork, adapted for two screens.
- Remappable controls, optional gyro steering and saved race records.
- A PC setup utility that prepares data from your own disc.

## What you need

| | |
|---|---|
| Console | **New** Nintendo 3DS, New 3DS XL or New 2DS XL with homebrew support. Original 3DS models are unsupported. |
| Game | Your own unmodified USA GameCube disc (`GM4E01`), dumped as an ISO or GCM. |
| Computer | Windows 10 or 11 for Setup. |
| SD card | At least 400 MiB free. Keep a backup of your saves. |

## Development status

Version 0.1.5 improves drifting, landings, kart alignment on hills and sound effects. It also fixes older Time Trial ghosts on steep roads. Trophy-based progression includes Special Cup, the 16-race All-Cup Tour, Mirror Mode, characters, karts and battle arenas.

This is a single-player alpha. Handling, camera, sound and performance on hardware still need testing. See [testing and limitations](docs/TESTING.md).

## Downloads

- **[Windows Setup ZIP](https://github.com/BryanKAdams/DoubleDash3DS/releases/download/v0.1.5/DoubleDash3DS-Setup-0.1.5-win64.zip)** prepares your card from your disc. Run Setup again for the new sounds, Homebrew Launcher files or personalized artwork.
- **[Standalone CIA](https://github.com/BryanKAdams/DoubleDash3DS/releases/download/v0.1.5/DoubleDash3DS-0.1.5.cia)** updates the HOME Menu player on a prepared card. Older packs load without the new sounds.
- [SHA-256 checksums](https://github.com/BryanKAdams/DoubleDash3DS/releases/download/v0.1.5/SHA256SUMS-0.1.5.txt) cover both downloads. The ZIP includes third-party notices.

Back up the card first. After Setup, install the newly prepared `/cias/mkdd.cia` before playing from HOME. Older players can reject the new sound bank. Read the [update guide](docs/GUIDE.md#updating) if you used an earlier version.

## Getting help

Join the [Discord community](https://discord.gg/WD84X5wzyX) for testing feedback, support and development updates.

Read the [guide](docs/GUIDE.md) and [known limitations](CHANGELOG.md#known-limitations) first. Search existing issues before opening a report. Include the version, console model, course, game mode, display settings and steps to reproduce. Never attach game dumps, extracted data, saves, keys or personal information.

---

This unofficial fan project is independent of Nintendo. Mario Kart and related game content and trademarks belong to their respective owners. This repository hosts documentation, support and approved releases. [Rights and distribution](RIGHTS.md).
