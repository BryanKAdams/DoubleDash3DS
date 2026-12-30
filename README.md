<div align="center">

# Mario Kart: Double Dash!! 3DS

**An unofficial native New Nintendo 3DS port by BryanKAdamsTV.**  
Bring your own USA GameCube disc.

[![New 3DS / New 2DS XL](https://img.shields.io/badge/console-New%203DS%20%7C%20New%202DS%20XL-0A84FF?style=for-the-badge)](#what-you-need)
[![Development alpha](https://img.shields.io/badge/status-development%20alpha-FFB000?style=for-the-badge)](#development-status)
[![Bring your own disc](https://img.shields.io/badge/game%20data-Bring%20your%20own%20disc-FF453A?style=for-the-badge)](#what-you-need)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/WD84X5wzyX)

[**Download 0.1.1 Alpha**](https://github.com/BryanKAdams/DoubleDash3DS/releases/tag/v0.1.1) · [Installation guide](docs/GUIDE.md) · [Controls](docs/GUIDE.md#controls) · [Testing](docs/TESTING.md) · [Changes](CHANGELOG.md) · [Issues](https://github.com/BryanKAdams/DoubleDash3DS/issues)

</div>

> [!IMPORTANT]
> This project is currently in public alpha. It is not a finished 1.0.0 release. The game player is not open source, and this repository does not include a game image, extracted game files, saves or a prepared SD card.

## Highlights

- Native PICA200 graphics, with standard, wide and stereoscopic 3D display modes.
- Single-player racing, Grand Prix, Time Trial and three battle modes.
- Original disc-derived menus and race artwork, adapted for two screens.
- Remappable controls, optional gyro steering and saved race records.
- A PC setup utility that prepares data from your own disc.

## What you need

| | |
|---|---|
| Console | **New** Nintendo 3DS, New 3DS XL or New 2DS XL with homebrew support. Original 3DS models are not supported. |
| Game | Your own unmodified USA GameCube disc (`GM4E01`), dumped as an ISO or GCM. |
| Computer | Windows 10 or 11 for Setup. |
| SD card | At least 400 MiB free; keep a backup of your saves. |

## Development status

The current public alpha is version 0.1.1. Original trophy-based unlock progression is restored, including Special Cup, the 16-race All-Cup Tour, Mirror Mode, characters, karts and battle arenas. The driver/partner/kart selection flow is now sequential. Local split-screen, link play and online multiplayer are not implemented.

Automated gameplay and physical diagnostic tests are encouraging, but original-game behavior, demanding scenes, manual playtesting and installation details remain under review. See [testing and limitations](docs/TESTING.md). A finished link or emulator test is not a promise of full game parity.

## Downloads

Download the **[Windows Setup ZIP](https://github.com/BryanKAdams/DoubleDash3DS/releases/download/v0.1.1/DoubleDash3DS-Setup-0.1.1-win64.zip)** (25.6 MB), extract the archive, and run `Double Dash Setup.exe`. See the [release notes and checksum](https://github.com/BryanKAdams/DoubleDash3DS/releases/tag/v0.1.1). Existing 0.1.0 players with a compatible prepared data pack can update using the **[standalone CIA](https://github.com/BryanKAdams/DoubleDash3DS/releases/download/v0.1.1/DoubleDash3DS-0.1.1.cia)**. Back up your SD, install over the existing title and keep `3ds/mkdd/` intact. The CIA alone cannot run without locally prepared game data. Do not download or share prepared disc data or personalized CIA files.

## Getting help

Join the [Discord community](https://discord.gg/WD84X5wzyX) for testing feedback, support and development updates.

Read the [guide](docs/GUIDE.md) and [known limitations](CHANGELOG.md#known-limitations) first. Search existing issues before opening a report. Include the version, console model, course, game mode, display settings and steps to reproduce. Never attach game dumps, extracted data, saves, keys or personal information.

---

This unofficial fan project is independent of Nintendo. Mario Kart and related game content and trademarks belong to their respective owners. This repository is intended for documentation, support and approved releases, not the private game source. [Rights and distribution](RIGHTS.md).
