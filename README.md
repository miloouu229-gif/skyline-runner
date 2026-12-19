# Skyline Runner — 1 plane · 64 rings · 3 biomes · 90 seconds

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/miloouu229-gif/skyline-runner/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/miloouu229-gif/skyline-runner/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A chase-view ring-racing flight game for the make.fun bounty
["Make the best flight game"](https://make.fun/bounty/best-flight-game-20261219-1200).
Original idea, art (Canvas 2D), sounds (WebAudio synth) and names — no
commercial game copied.

![Mid-run over Ember Canyon](screenshots/1-cover.jpg)
![Threading a ring on the Azure Coast](screenshots/2-ring.jpg)
![Aurora Peaks at night](screenshots/3-aurora.jpg)
![Results and pilot grade](screenshots/4-results.jpg)

## Play

Open `game/index.html` in a desktop browser. It plays fully offline from its
own files — no network requests, no build step, no libraries.

One plane, **64 glowing rings**, **3 biomes** (Ember Canyon → Azure Coast →
Aurora Peaks), **90 seconds** on the clock:

- Thread the gold ring ahead; the HUD always shows altitude, speed, heading,
  score, time, rings and combo, plus a course map across all three biomes.
- Chain rings without missing to raise the combo multiplier (up to +500 a
  ring, +50 more while boosting).
- Grazing a rim costs **2 seconds**; clipping the terrain ends the run.
- Finish all 64 rings for a time bonus, or beat the clock for the best
  pilot grade (S/A/B/C/D) on the results screen.

Controls: **WASD / arrow keys / mouse** to steer, **Space** (or mouse hold)
to boost, **Shift** to brake, **P** pause, **R** restart.

## Layout

- `game/index.html` — the whole game (static, offline, single file)
- `screenshots/` — 4 real renders: mid-run cover, ring threading, aurora
  night biome, results screen
- `main.ts` — Node 22 entry builder; copies `game/` + `screenshots/` to
  `out/` and writes `out/dossier.json`
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
