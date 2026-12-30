# Double Dash 3DS guide

[0.1.5 Alpha](https://github.com/BryanKAdams/DoubleDash3DS/releases/tag/v0.1.5) runs on New 3DS, New 3DS XL and New 2DS XL with homebrew support. Download and extract the [Windows Setup ZIP](https://github.com/BryanKAdams/DoubleDash3DS/releases/download/v0.1.5/DoubleDash3DS-Setup-0.1.5-win64.zip). The optional HOME artwork uses your disc. Try the standard artwork first.

## Updating

> [!WARNING]
> **Cancel any prompt to replace Melee.** Earlier Double Dash builds through 0.1.2 used `000400000F4D4500`, the same ID as Melee. Leave Melee installed. The Double Dash 0.1.5 CIA must show `000400000F6DDA00`.

Back up your card and keep the existing `/3ds/mkdd/` folder. Setup preserves race records, ghosts and settings. The player reads the same folder with both launch methods.

- **From 0.1.0 or 0.1.1**, the new ID installs a separate HOME Menu entry. An older icon may remain. Check the ID before launching. You do not need to remove another title.
- **From 0.1.3 or 0.1.4**, the new CIA updates the Double Dash entry in place.
- **For the new sounds**, run 0.1.5 Setup again and use its player. Install the new CIA before starting from HOME. Players from 0.1.3 and 0.1.4 reject the new sound bank.
- **To keep an older data pack**, install the [standalone CIA](https://github.com/BryanKAdams/DoubleDash3DS/releases/download/v0.1.5/DoubleDash3DS-0.1.5.cia) on your already prepared card. Horns and rollover audio need the new pack. For Homebrew Launcher or personalized artwork, run Setup.

## Preparing a card

1. Back up your SD card and existing save data.
2. Launch Double Dash Setup on Windows. Choose an unmodified USA disc image (`GM4E01`) as ISO or GCM, or a supported archive containing that image.
3. Select the root of your SD card (or an empty staging folder). Allow at least 400 MiB on the card and about 1.5 GB of additional temporary computer space if preparing an archive.
4. Run preparation and wait for verification. The prepared card has a `3ds/mkdd/` folder with the game's private `data.mkdd` bundle, and `cias/mkdd.cia` for HOME Menu installation. Do not share these prepared files.
5. Safely eject the card. Launch the homebrew executable through the Homebrew Launcher or install the CIA with your existing title manager.

## Choosing a team

Choose your driver, partner and a compatible kart. Tap a portrait or use the D-pad and A. B returns one step. Select cycles engine classes where available. Earn gold in the 150cc Special Cup to unlock the All-Cup Tour, then press Select on the Grand Prix cup screen to choose it.

## Controls

| Action | Default input |
|---|---|
| Menus | D-pad selects, A confirms, B returns |
| Settings | Select at the title screen |
| Steer | Circle Pad or Left/Right |
| Accelerate | A |
| Brake or reverse | B |
| Drift | Hold R while turning sharply |
| Use an item | L or X. Hold D-pad Up or Down to aim. |
| Honk | Tap L or X with an empty rear slot and no active roulette |
| Swap drivers | Y |
| Rear view | Tap and release D-pad Up without using an item |
| Pause or resume | Start |
| Close app | Start + Select |

ZL duplicates the item button and ZR swaps drivers. Neither is required. Saved button assignments take priority. Open Settings to remap controls.

**Mini-turbo** — Hold A and R while steering into a turn. Keep R held and steer out of the turn and back in twice. Release R at the blue sparks. You can also begin a drift when the tires touch down.

## Display

Standard is 400 × 240. Wide is 800 × 240 for a sharper flat image. On a stereo-capable New 3DS, raise the physical slider to change to two 400 × 240 views, and lower it to return to the selected 2D mode. New 2DS XL uses flat modes. Automatic pacing may reduce presentation rate under load without intentionally slowing simulation. Use Standard when performance matters most.

## Troubleshooting

- If audio stops working after Setup, confirm you launched the updated player. The old icon may still be present after an update from 0.1.1.
- If startup fails, check the disc region and card folder, then verify that Setup completed successfully.
- If performance drops, switch to Standard and record the course, mode, display and 3D slider position.
- If a record or ghost looks wrong, back it up and report the version and steps. Keep save files private.
- If Windows reports a security warning, leave protection enabled and keep quarantined files closed. Report the detection and package version.

Use [GitHub issues](https://github.com/BryanKAdams/DoubleDash3DS/issues/new/choose) for reproducible problems.
