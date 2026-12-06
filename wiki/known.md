# What's Known

From the generated docs + direct file inspection:

- **Two songs**: Irida (124 BPM, scrollSpeed 2.2, ~91s of notes,
  chart 96 opp / 132 player notes, player notes start ~30s after a
  scripted intro) and Execretion (190 BPM, scrollSpeed 3.0, ~416s,
  1447 opp / 1589 player notes, 5 type-1 "Alt Anim" notes ~228s)
- **No adaptive AI**: opponent strumline is CPU auto-hit when
  songPosition passes each note; nothing makes it miss on purpose
- **Note resolution**: player notes scroll to receptors; key press
  inside engine hit window = hit rating; miss affects health+combo.
  Exact windows/formulas Unknown (engine defaults not supplied)
- **Flow**: warning (3 pages, ENTER) -> devmenu (mouse) ->
  PlayState.loadSong("irida"|"execretion", "hard")
- **Controls** (engine defaults): arrows = Left/Down/Up/Right notes,
  ENTER accept, BACKSPACE back, R restart, TAB/7 mod switch
- **Presentation**: character XMLs define sprite/icon/color/player
  flag/anim offsets; Change Character events swap mid-song; stages
  irida/poop with heavy video+shader direction (Dubswitcher Fast
  Static, fisheye, bloom, black palette)
- **Missing**: compiled engine, Irida vocals (needsVoices=true but
  only Inst.ogg), results/menu code, Shucks song data, aaa chart

Chart counts verified directly: irida 132/96, execretion 1589/1447.
