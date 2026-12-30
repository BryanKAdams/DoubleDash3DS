# Verification and limitations

## Development evidence (December 29, 2026)

The private diagnostic matrix completed 66 cases across 98 emulator launches, with zero failed groups. The matrix uses deterministic input and game updates and may skip drawing; it is not a hardware performance or manual playthrough claim. Separate installed-player input tests also passed. The latest player package and diagnostic builds are distinct artifacts.

The following averages were recorded on a physical New 3DS in earlier December 29 diagnostic builds, across short race segments. They are not measurements of the latest packaging revision.

| Course | Standard | Wide | Stereo |
|---|---:|---:|---:|
| Luigi Circuit | 59.83 | 59.83 | 58.82 |
| Peach Beach | 59.82 | 53.00 | 35.46 |
| Baby Park | 59.83 | 59.83 | 43.85 |
| Dino Dino Jungle | 59.84 | 59.81 | 52.45 |
| Bowser's Castle | 59.83 | 59.83 | 49.69 |
| Rainbow Road | 58.82 | 39.67 | 30.83 |

Values are displayed frames per second; simulation maintained approximately 60 Hz in these sampled legs. Later hardware verification is needed before making claims for a new release. In particular, busy scenes may fall to half-rate presentation.

## Outstanding work

- Original physics, rival behavior, item and visual effects, camera, and sound fidelity.
- Longer manual races, all modes, and save/reload on the intended hardware.
- Performance of heavy courses, especially wide and stereo.
- Physical HOME Menu behavior and audible output.
- Multiplayer is outside the present single-player implementation.

Report bugs with exact build version, model, region, course, mode, settings and a short reproduction. Do not include private disc data, saves or keys.


## 0.1.1 progression validation

- Portable tests cover all original gold/second-place unlock requirements and prior-record migration.
- Fresh-save Azahar QA validated locked entries, mixed-weight partner selection, kart compatibility and eight unlocked teams.
- Accelerated QA used 90-frame race checkpoints across each of 16 distinct All-Cup Tour courses, continued beyond round four and reached awards after round sixteen. Checkpoint tests are not full human-played finishes.
- Exact stock player smoke test started Luigi Circuit twice and exited cleanly; no exact 0.1.1 physical console result is claimed.
