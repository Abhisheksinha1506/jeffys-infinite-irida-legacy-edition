# Build Plan — JII: Legacy Edition Tribute

Source: Jeffy's Infinite Irida: Legacy Edition — IN-DEV Codename
Engine (FNF-like) modpack. No compiled build; data/scripts/charts/
assets only. Docs decode: 2 songs (Irida 124BPM/~91s, Execretion
190BPM/~416s), Hard-only charts, strumline0=opponent CPU auto-hit,
strumline1=player, warning->devmenu->play flow, health/combo
rhythm rules per engine defaults.

Tribute: playable rhythm game using the REAL chart JSON (converted
to charts.js). Player hits notes with A/S/W/D or arrows inside timing
windows; misses drain health -> fail; song end -> S/A/B/C rank.
Opponent notes auto-resolve (CPU). Procedural WebAudio replaces the
missing music (assets not redistributed). Characters/stages as
geometric stand-ins tinted per song.

Files: js/charts.js (real data), data.js (meta/timing), sim.js
(rules), render.js (FNF-style UI), game.js (input+audio clock),
tests/smoke.js (24 checks).
