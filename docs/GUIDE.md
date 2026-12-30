# Double Dash 3DS guide

This guide applies to [0.1.1 Alpha](https://github.com/BryanKAdams/DoubleDash3DS/releases/tag/v0.1.1). Download and extract the [Windows Setup ZIP](https://github.com/BryanKAdams/DoubleDash3DS/releases/download/v0.1.1/DoubleDash3DS-Setup-0.1.1-win64.zip). The optional disc-derived HOME artwork is experimental; use the standard artwork first.

## Preparing a card

1. Back up your SD card and existing save data.
2. Launch Double Dash Setup on Windows. Choose an unmodified USA disc image (`GM4E01`) as ISO or GCM, or a supported archive containing that image.
3. Select the root of your SD card (or an empty staging folder). Allow at least 400 MiB on the card and about 1.5 GB of additional temporary computer space if preparing an archive.
4. Run preparation and wait for verification. The prepared card has a `3ds/mkdd/` folder with the game's private `data.mkdd` bundle, and `cias/mkdd.cia` for HOME Menu installation. Do not share these prepared files.
5. Safely eject the card. Launch the homebrew executable through the Homebrew Launcher or install the CIA with your existing title manager.

For updates, preserve the existing `3ds/mkdd/` folder and backups. Setup retains race records, ghosts and settings. If updating from 0.1.0, the compatible resource pack is unchanged: download the [standalone 0.1.1 CIA](https://github.com/BryanKAdams/DoubleDash3DS/releases/download/v0.1.1/DoubleDash3DS-0.1.1.cia), install over the existing title and keep `data.mkdd`. Use Setup to update Homebrew Launcher builds or locally personalized HOME artwork. Existing gold medals grant the associated unlocks; prior unlocked menu access alone does not.

Driver selection is now three steps: choose your first driver, then partner, then compatible unlocked kart. Tap a portrait or use directional controls and A. B returns one step; SELECT cycles available engine classes. On the Grand Prix cup screen, SELECT chooses All-Cup Tour after unlocking it.

## Controls

| Action | Default input |
|---|---|
| Title and menu | D-pad selects, A confirms, B returns; Select opens settings |
| Steering | Circle Pad or Left/Right |
| Accelerate | A |
| Brake/reverse | B |
| Drift | Hold L or R |
| Use item | X or ZL |
| Swap drivers | Y or ZR |
| Pause / resume | Start |
| Close app | Start + Select |

Menu, roster and touch controls are adapted to the 3DS hardware. Controls can be remapped in Settings.

## Display

Standard is 400 × 240. Wide is 800 × 240 for a sharper flat image. On a stereo-capable New 3DS, raise the physical slider to change to two 400 × 240 views, and lower it to return to the selected 2D mode. New 2DS XL uses flat modes. Automatic pacing may reduce presentation rate under load without intentionally slowing simulation. Use Standard when performance matters most.

## Troubleshooting

- No startup or missing data: verify disc region, the SD directory and that Setup completed successfully.
- Lower frame rate: switch to Standard and report course, mode, display and whether the 3D slider was raised.
- Save or ghost problem: copy the existing data to a safe location before updating; report the version and steps without attaching the save.
- Windows security warning: leave protection enabled and do not run a quarantined file. Report the exact detection and package version.

Use [GitHub issues](https://github.com/BryanKAdams/DoubleDash3DS/issues/new/choose) for reproducible problems.
