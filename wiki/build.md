# The Source Material

A Codename Engine modpack (FNF-family conventions):

- `data/config/modpack.ini` — name, IN-DEV banner, API_VERSION=1,
  state redirects (warning, devmenu), credits.xml
- `data/states/warning.hx` — three-page WARNING/NOTICE/REMINDER
  intro advanced with ENTER
- `data/states/devmenu.hx` — mouse-driven song menu: Irida,
  Execretion, Shucks (stub: "Not implemented yet!"), Options
- `songs/irida/` — meta.json (124 BPM, Hard, needsVoices, icon jimmy,
  color #FFA000) + charts/Hard.json + scripts/events.hx (12 events:
  videos, Dubswitcher Fast Static, fisheye, HUD/character summons)
- `songs/execretion/` — meta.json (190 BPM, Hard, icon poop,
  color #6E3800) + charts/hard.json (89 events, bookmarks: Poop
  Transition ~141s, Phase 3 ~278s, picture thingy ~314s, Palace
  ~339s) + scripts (titlecard, events)
- `data/characters/*.xml` — 15+ character variants: Puppet_Jeffy,
  darkPuppet_Marvin, Puppet_Marvin, Jimmy, poop phases 1-3,
  poop_palace, Rose phases (Scream/Ew/Scared/Palace), sprite atlas
  + icon + color + player flag + animation offsets
- `data/stages/` — irida.xml, poop.xml (+ unused optimized variants)
- `shaders/` — GLSL: Color-Black Pallete, Dubswitcher Fast Static,
  bloom, fisheye
- `aaa/v3/` — orphan audio + EMPTY chart.json (0 bytes)

Charts are Codename Engine JSON: strumLines[0]=opponent (CPU),
strumLines[1]=player; notes {time ms, id 0-3, sLen, type}.
