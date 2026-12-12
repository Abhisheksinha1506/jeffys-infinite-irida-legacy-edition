# Jeffy's Infinite Irida: Legacy Edition — Tribute

![Concept art: Two felt puppets duel on stage as glowing arrows stream between them in a violet storm of sound.](docs/concept-art.svg)

A playable Friday-Night-Funkin'-style rhythm game tribute to **Jeffy's
Infinite Irida: Legacy Edition** — an in-development modpack for the
Codename Engine. The archive preserves the modpack's complete data:
Haxe scripts, real song charts, character/stage XML, GLSL shaders,
and ~566MB of artwork, audio, and video. There is no compiled engine,
so this tribute makes the modpack itself playable using its **actual
Hard charts** — every one of the 132+96 Irida notes and 1589+1447
Execretion notes, converted verbatim.

## Overview

Codename Engine is a FNF-family rhythm engine: arrows scroll toward
receptors while music plays, and you press matching keys. This mod's
free-play list contains exactly two songs — **Irida** (124 BPM, ~91
seconds, puppet-Jeffy vs dark-Marvin) and **Execretion** (190 BPM,
~7 minutes, poop-warrior vs Rose-execretion) — each with a single
Hard difficulty. Both are fully charted, including a long scripted
intro on Irida where the player strumline doesn't even appear until
30 seconds in.

The tribute's core loop is faithful to what the docs could verify:
you hit notes for score and combo, misses drain a health bar, the
opponent's strumline is CPU-auto-hit (there is no adaptive AI in this
mod — the opponent literally cannot miss), and the song ends in a
ranked result or a game-over screen.

## Features

- **Real charts, not approximations** — `charts.js` is generated
  directly from `songs/irida/charts/Hard.json` and
  `songs/execretion/charts/hard.json`; note times, lanes, sustain
  lengths, and the 30-second Irida intro are all preserved
- **Two songs** matching the modpack's free-play list: Irida
  (124 BPM, ~91s) and Execretion (190 BPM, ~7min)
- **Authentic note resolution** — PERFECT within ±50ms, GOOD within
  ±140ms, auto-MISS past the window; combo multiplier on score;
  health rises on hits and drains on misses
- **CPU opponent strumline** — opponent notes scroll on the top
  receptors and auto-resolve as song time passes, exactly matching
  the documented Codename Engine CPU behavior
- **Health fail state** — the bar hits zero and the run ends; this
  is the mod's lose condition (health + combo are the only meters
  the engine exposes)
- **Ranked results** — S/A/B/C by weighted accuracy (perfect=1.0,
  good=0.6), max combo and judgment counts shown
- **Per-song staging** — Irida gets a purple stage, Execretion a
  brown one; opponent/player character colors follow the
  characters' XML color fields (#FFA000/#CD0000 family for Irida,
  #6E3800/#00B4E4 for Execretion)
- **Procedural audio clock** — WebAudio kick/hat/bassline scheduled
  at each song's real BPM drives the note highway (the modpack's
  music files are not redistributed)

## How to Play / Controls

- **Song select** — click a song on the menu, or press **1** (Irida)
  / **2** (Execretion); ENTER defaults to Irida
- **A / S / W / D** or **arrow keys** — hit notes (Left/Down/Up/Right
  lanes, matching the engine's default bindings)
- Notes scroll down to the bottom receptors; press the matching
  direction as each note arrives — timing windows are generous but
  the Execretion chart is dense
- **ENTER** — results/fail screen: back to menu; **1/2** — instant
  replay of either song

There is no pause in the tribute (the original's results/menu code
didn't survive). If health reaches zero you fail immediately.

## Getting Started / Run

No build step, no dependencies.

```sh
open game/index.html            # macOS
# or
python3 -m http.server 8000     # then http://localhost:8000/game/
```

## Verification

```sh
node game/tests/smoke.js        # 24 headless sim checks
node --check game/js/*.js       # syntax lint (includes charts.js)
```

The smoke suite verifies chart integrity against the source counts
(132/96 and 1589/1447), menu→play flow, perfect/good judgments,
auto-miss on window expiry, combo/health effects, wrong-lane
handling, health-depletion fail, CPU auto-hit, a flawless full-song
run producing rank S, and Execretion loading.

## Game Content

- **Irida** — 124 BPM, scrollSpeed 2.2, ~91s; 132 player notes
  (73 sustains), 96 opponent notes; player notes begin at ~30s after
  the scripted intro, matching `songs/irida/scripts/events.hx`
- **Execretion** — 190 BPM, scrollSpeed 3.0, ~416s; 1589 player
  notes (454 sustains, 5 type-1 alt-anim notes ~228s), 1447
  opponent notes; bookmarks (Poop Transition, Phase 3, Palace) fall
  inside the chart's event list
- **Judgment model** — perfect ±50ms, good ±140ms, miss beyond;
  score = base + combo bonus; health start 50, +2.2/+1.6 per hit,
  −4.5 per miss
- **Excluded source content** — Shucks (dev-menu stub, no song
  data), aaa/v3 (empty 0-byte chart), Irida vocals (needsVoices but
  absent), warning/devmenu screens, all video/shader events

## Project Structure

```
game/
  index.html          canvas shell
  js/charts.js        REAL charts (generated from source JSON)
  js/data.js          song meta, timing windows, health, directions
  js/sim.js           judgment, combo, health, CPU, end states
  js/render.js        strumlines, notes, characters, HUD, results
  js/game.js          input, menu, WebAudio clock
  tests/smoke.js      24-check headless suite
wiki/                 source-evidence wiki
docs/                 build plan, known issues, playtest notes
```

## Roadmap / Known Issues

Known gaps:

- **Sustain notes are tap-only** — notes with `sLen>0` (43 on Irida,
  ~450 on Execretion) render their tails but don't require holding;
  full sustain mechanics are future work
- **Timing/health formulas are tribute values** — the engine's exact
  hit windows and health math were not supplied; PERFECT/GOOD
  windows and gain/loss rates are documented reconstructions
- **No scripted events** — Irida's video clips, camera moves, HUD
  hides, stage-prefix switches, and Execretion's phase transitions
  (poop → rose → palace) are not reproduced; charts play straight
  through
- **No original media** — songs' Inst/Voices audio, all images,
  videos, and shaders exist in the archive but are not redistributed;
  procedural chiptune and geometric characters stand in
- **Execretion is long** — ~7 minutes is faithful to the source
  chart; expect a marathon on Hard

Possible extensions: sustain hold mechanics, the warning/devmenu
flow, mid-song character swaps per the Change Character events,
bookmark-driven stage transitions, and free-play listing parity.

## Background

The archive is a preservation oddity: a nearly-complete rhythm-game
modpack whose engine was never shipped. The generated docs did
impressive archaeology — decoding the numeric chart format, the
CPU-vs-player strumline split, the warning→devmenu→play flow, and
the character/phase roster (Puppet_Jeffy, darkPuppet_Marvin, three
poop phases, four Rose phases). This tribute leverages the best part
of that survival: the charts themselves are intact JSON, so the game
plays the mod's actual Hard diffs rather than invented ones.

## Credits

- Game design and code: generated tribute for the game-factory batch
- Charts: original `songs/*/charts/*.json` from the modpack (data,
  not redistributed media)
- Mod credits per `credits.xml`: Betasheep28, Kanesucks, Whisper,
  Bit, coquers_

## Disclaimer

This is an unofficial fan tribute for preservation and educational
purposes, not affiliated with the mod's authors or Codename Engine.
No original artwork, audio, video, shaders, or the 566MB asset pack
are included or redistributed; the tribute code is original work.
Chart data is used as factual game data under the same preservation
rationale as the rest of the batch.

## License

MIT — see [LICENSE](LICENSE).
