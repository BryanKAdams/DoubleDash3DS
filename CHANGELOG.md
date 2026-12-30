# Changelog

## [0.1.5 Alpha](https://github.com/BryanKAdams/DoubleDash3DS/releases/tag/v0.1.5)

**Cancel any prompt to replace Melee.** The Double Dash title ID is now `000400000F6DDA00`. Keep your existing SD folder and follow the [update guide](docs/GUIDE.md#updating).

- Improved Circle Pad steering at full diagonal, drift entry on landing and two-stage mini-turbos.
- Changed how karts and wheels follow hills and banked roads. Corrected recovery from lava.
- L or X uses an item or honks. R drifts and Y swaps seats. ZL and ZR are optional helpers.
- Added kart horns, rollover audio and a separate lava splash. Shore ambience follows the tide. Run 0.1.5 Setup to refresh the sounds and use the updated player.
- Corrected old Time Trial ghost playback on steep sections.

## Earlier builds

Versions through 0.1.2 share a title ID with Melee. Use the current download for new installs and updates.

### 0.1.1 Alpha - December 29, 2026

- Restored original trophy-based unlocks for characters, karts, cups, Mirror and battle arenas.
- Guided player driver, partner, and weight-compatible kart selection.
- Added the complete All-Cup Tour route and distinct Tour medal records. Regular cups begin at the first course.
- Migrates prior records without discarding times or trophies. Existing ghosts and compatible data.mkdd remain unchanged.
- Standalone asset-free CIA for existing installations, and updated Setup ZIP for new installations.

Host unlock and migration tests passed. Stock Azahar player smoke test passed. Accelerated QA exercised all 16 Tour courses and the awards transition. Full organic Tour completion and exact physical hardware testing remain pending.


### 0.1.0 Alpha — December 29, 2026

- Native rendering and versioned SDK integration under development.
- Racing and Time Trial courses, Grand Prix cups and battle arenas available for testing.
- Disc-authored selection screens, race artwork and award screens.
- Wide output, slider-controlled stereo, pacing settings, remapping and gyro controls.
- Prepared data bundle and SD-update workflow.

First public pre-release for early testing. The exact package is not yet fully validated on physical hardware. The optional HOME artwork has a known preview discrepancy.

## Known limitations

- Single-player only. Split-screen, link and online play are unavailable.
- Some game behaviors are reimplemented and need parity testing.
- Heavy courses can reduce display frame rate, particularly in wide or stereo modes.
- Current installation and HOME Menu behavior require final physical testing.
