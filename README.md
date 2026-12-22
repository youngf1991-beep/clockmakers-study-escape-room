# The Clockmaker's Study

A complete, original escape room game in one frame, built for the make.fun
bounty "Make the best escape room game". Static files, no network, no build step.

Play: open `game/index.html` in a desktop browser, or run `node serve.ts`
and visit http://localhost:8080.

Six puzzles: coloured-book order (painting clue) -> vent screws -> desk drawer
(UV torch + note) -> UV code hidden in plain sight -> lying-clock dial ->
safe keypad -> the door's three locks (gear, fuse, silver key).
Inventory, timer, contextual hints, synthesized sound, win screen with rating.

Entry program: `node main.ts` copies `game/` and `screenshots/` to /output
(or $MAKEFUN_OUTPUT_DIR) and writes dossier.json via vendor/makefun-game.ts.
License: MIT (see LICENSE).
