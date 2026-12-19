# Freightline handoff

For the next coding agent picking this up. Updated 2026-12-19 after a full rewrite.

## What this is

Freightline is a phone-first factory-building survival game in this folder, separate from the Driftworks game at the repo root. It is one file, `index.html`: plain JS, canvas 2D, HTML for the HUD and menus. No build step, no libraries.

- Branch: `claude/stoic-ptolemy-tmf4uj`. Pull request into `main`: https://github.com/Revamping-lab/Driftworks/pull/1 (not merged; the owner merges).
- After merge: `https://revamping-lab.github.io/driftworks/freightline/`.
- Also published as a private Claude artifact from these same files; the owner has the link.

## What the owner wants

A deep automation game in the style of the factory-builder genre, "more like a survival base game", themed on their three images (automated warehouse, sunset container port, high-tech distribution center) and a design document they pasted (working title "LogiForge"). They play on a phone in portrait. It must stay an original game: genre mechanics are fine, copying a specific game's names, art or levels is not.

History: sorting game (rejected) -> tap-to-haul supply chain with fixed buildings -> three facilities with trucks, drones and research -> this rewrite. The previous version is in git history (commit `a1c2f86`) if anything from it is wanted back, such as the facility art, trucks or the network map.

## What is built now

- 64x64 tile map, pan with the Hand tool or two fingers, pinch or buttons to zoom. Ore patches are generated from a saved seed.
- Buildings are placed anywhere and paid for with items in the hub: Belt, Splitter (round-robin to outgoing belts), Arm (loader), Drill, Furnace, Assembler (4 recipes, tap with Hand to cycle), Chest, Solar, Turret, Wall, Lab.
- Belts only carry. Arms move one item from the tile behind to the tile in front. Drills push ore into the tile they face.
- The 3x3 Hub is the global inventory, has a slow built-in smelter for hand-mined ore and a light gun, and losing it ends the game.
- Tunnel (underground belt): two facing the same way, 2 to 5 tiles apart, pair up (`partner`).
- Rail, Station and Train: trains live in `S.trains`, follow track tiles, reverse at dead ends, and swap cargo with a station (Load or Unload, toggled with Hand) while stopped. See `updateTrain`. Trains do not collide.
- Global power: solar adds supply, short supply slows machines.
- Raids of scrap bots on a timer from a shown direction; they walk at the hub and attack whatever blocks them. Turrets need ammo.
- Six research projects paid in science packs through Labs; "Orbital uplink" wins.
- Seven tutorial goals. Save key `freightline-base-1` in `localStorage`.

## Code map (`index.html`, sections marked `// ----------`)

`data` (ITEMS, RECIPES, BT building types, TECH, OBJ) · `state` (fresh, buildWorld, place, remove) · `item handling` (canPut, put, takeOut) · `simulation` (update, shoot, endGame) · `drawing` (drawB, drawHub, draw) · `UI` · `touch` (act, handTap, pointer handlers) · `boot`.

Test hook `window.__fl`: `speed(n)`, `state()`, `place(type, x, y, dir)`, `grid()`, `ore()`, `enemies()`, `cam`.

## How to test

Serve the repo root (`python3 -m http.server`) and open `/freightline/`. Playwright with Chromium at 390x844 was used: build a chain with `__fl.place`, speed up, read state; touch placement by dragging on the canvas.

## Known gaps

- Never tested on a real phone. Sound and offline install are unverified.
- Balance is a first guess: raid sizes, costs and research prices have not been played through. Winning and losing were not exercised.
- Enemies vanish on reload. Raiders walk in a straight line (no pathfinding).
- The map ground is the owner's three images: soft full-width bands (port north, warehouse middle, distribution center south) built once in `buildBg`, plus three crisp framed floor displays (`MURALS`). All of it is ground art you can build over.
- `art/port-strip.jpg` and `art/hub-strip.jpg` are unused and can be deleted (and removed from the artifact).
- The root `sw.js` was changed in one line so it only clears `driftworks-*` caches.

## Ideas not built

Multi-tile machines, priority splitters, train signals and multi-car trains, blueprints, more recipes and ore types, power poles, enemy variety and nests, the port and distribution center as placeable facilities.

## Rules of this environment

- Push only to `claude/stoic-ptolemy-tmf4uj`.
- The artifact page runs in a sandbox: no remote images, no `alert`, service-worker registration must stay guarded.
- Bump the cache name in `sw.js` whenever files change.
