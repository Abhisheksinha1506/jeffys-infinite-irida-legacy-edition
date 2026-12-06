# The Tribute

A playable rhythm game built on the modpack's REAL Hard charts
(converted verbatim to `charts.js` — 43KB, every note preserved):

- **Song select**: Irida (124 BPM, ~91s) and Execretion (190 BPM,
  ~7min) — the modpack's entire free-play list
- **Gameplay**: notes scroll to 4 receptors; A/S/W/D or arrows hit
  them; PERFECT (±50ms) / GOOD (±140ms) / MISS windows; combo and
  score; health bar — hits restore, misses drain, zero = game over
- **CPU opponent**: top strumline auto-hits exactly as the docs
  describe (Codename Engine StrumLine CPU path)
- **End states**: results screen with S/A/B/C rank by accuracy,
  or fail screen; ENTER returns to menu, 1/2 replays
- **Presentation**: FNF-style strumlines, direction-colored notes,
  sustain tails, bouncing character stand-ins, per-song stage
  palettes (purple irida / brown poop), procedural chiptune audio
  clocked to each song's real BPM

Deliberately not reproduced: video clips, GLSL shaders, character
sprite swaps, the warning/devmenu flow, and all original media
(license — nothing from the 566MB asset pack is redistributed).
