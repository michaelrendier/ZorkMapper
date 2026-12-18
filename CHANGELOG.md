# Changelog

Generated from the git history of ZorkMapper by `tools/joss_check.py --scaffold` on 2026-12-17; every entry is a commit's date and first line. There are no tagged releases yet: everything below is unreleased.


## 2026-12

- 2026-12-02 Merge remote-tracking branch 'origin/main'
- 2026-12-02 venv docs: INSTALL.md, requirements.txt; .gitignore ignores .venv

## 2026-11

- 2026-11-28 ACA-001: the retracted 'Yang-Mills mass gap / BAO spectral residue' wording replaced (originals in ContextPlease/INFRACTIONS.md), retraction banners, standard w
- 2026-11-18 duhmap: up/down follow the game's exit table (all vertical exits reachable; was 33/44, 4/10, 12/27), --navtest self-test; zork-map reinstalled
- 2026-11-18 duhmap: numbered exits in the side panel with an exit picker (1-9 or e, Up/Down, Enter) following the game's own exit table; zork-map reinstalled
- 2026-11-18 duhmap: Shift-Tab is a shift-mode lock that switches the key mockup and the arrows (previous room moves to p); zork-map reinstalled
- 2026-11-18 duhmap: keyboard mockup (PgUp Up PgDn / Left Down Right) in the legend, switching to the shifted up/down mapping after a Shift-arrow; zork-map reinstalled
- 2026-11-18 Teleports (t: TELEPORT? Y/n notice, waits for input) and before/after versions of rooms changed by irreversible events (* marks them, * key switches), extracted
- 2026-11-18 duhmap: navigation follows the drawn pathways (one-way arrows refused backwards, nothing guessed from the exit table); pathways only / \ | = with labels beyond 
- 2026-11-18 duhmap: resize-aware dynamic layout, automatic map zoom, explicit contrast colours, red brackets around the selected room (number kept), boxed panels and dialog
- 2026-11-18 Explorers: refuse a non-existent direction (beep and INVALID DIRECTION banner at the centre, no guessing), selected room drawn as a blue [ ] outline without its
- 2026-11-18 ~/.zorkmapper: shared config and data directory (maps, images, sources) for every version; mapper, explorer and zork-map read it at run time; seed command; test
- 2026-11-18 duhmap: make install as /usr/bin/zork-map with the maps folder baked in; uninstall target
- 2026-11-18 Layer view (F7/l) and level jump (PgUp/PgDn) in duhmap and the Python explorer; shifted arrows UPW/UPE/DW/DE in both; input scheme recorded (mouse and scroll ba
- 2026-11-18 duhmap: the console explorer as a modification of Duh DRAW (GPL v2 kept): ncursesw, percent layout, elevation legend, shifted-arrow UPW/UPE/DW/DE, ESC menu bar,
- 2026-11-18 docs: TheDraw 4.63 interface model for the curses explorer
- 2026-11-18 ZorkMapper README: explorer and mapping function
- 2026-11-18 ZorkMapper: curses explorer (percent layout, centred room, elevation legend, sidebar, status box, F-key strip), Z-machine story-file reader validated against ZI
- 2026-11-18 ZorkMapper: elevation palette (white ground, bright rainbow up, dark rainbow down), canvas refactor, .map.json map files for the explorer
- 2026-11-17 ZorkMapper: reference/ (third-party downloads) is local only
- 2026-11-17 ASCIIArt: buffer space around every square (two spaces between neighbours, a blank row between rows, passages join); Zork I-III regenerated
- 2026-11-17 ASCIIArt: pipes (||) and equals (==), // and \\ diagonals, a space between rooms and passages; Zork I-III regenerated
- 2026-11-17 ZorkMapper: ASCII/Unicode maps (ASCIIArt/) for Zork I-III, per-game start rooms; regenerated sheets
- 2026-11-17 ZorkMapper: maps for Zork I, II, III in images/ (SVG and PNG), room descriptions in descriptions/
- 2026-11-17 ZorkMapper: a straight link replaces an earlier connector for the same pair; regenerated sheets
- 2026-11-17 ZorkMapper: fix the up/down diagonal test (either end of the link may be the one drawn)
- 2026-11-17 ZorkMapper: graph-paper lattice layout (3x3 per room, mazes/puzzle left out), sheet SVG for Zork 1-3, room name + description files
- 2026-11-17 ZorkMapper: ZIL reader, room/exit dataclasses, 3-D grid layout, SVG graph-paper map (Zork I first); tests; fetch script
- 2026-11-17 Initial commit
