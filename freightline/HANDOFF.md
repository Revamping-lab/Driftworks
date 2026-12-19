# Freightline handoff

For the next coding agent picking this up. Written 2026-12-19.

## What this is

Freightline is a phone-first logistics game in this folder (`freightline/`), separate from the Driftworks game at the repo root. It is one file, `index.html`: plain JS, canvas 2D for the yard, HTML for menus. No build step, no libraries.

- Branch: `claude/stoic-ptolemy-tmf4uj`. Pull request into `main`: https://github.com/Revamping-lab/Driftworks/pull/1 (not merged).
- After merge it is served by GitHub Pages at `https://revamping-lab.github.io/driftworks/freightline/`.
- It is also published as a private Claude artifact from these same files; the owner has that link.

## What the owner wants

The owner pasted a design document for a deep Factorio-style logistics sim (working title "LogiForge") built around their three images: an automated warehouse, a container port at sunset, and a high-tech distribution center. They said "this is kind of the idea". The game is being built toward that in stages. They play on a phone, so everything must work with touch in portrait.

Their feedback so far, in order: wanted a haul-resources-through-bins-and-factories chain (not a sorting game); wanted the yard to look like their images; wanted splitters and placeable conveyors; then chose "a larger map with several connected facilities"; then "research and working drones".

## What is built

- **Three facilities** on one highway: Port, Warehouse, Distribution. Tabs switch the view; a Network tab shows all three with stock and truck dots.
- **Player truck:** tap a building to drive there and load or unload automatically.
- **Chain:** ships unload timber and ore at Port docks on a timer; Sawmill makes planks, Smelter makes steel, Assembly makes tools from planks and steel; orders are filled at the Order docks in Distribution.
- **Hired drivers** per route, including long-haul highway routes.
- **Build mode:** conveyors, splitters, priority splitters, erase with refund, and drone routes once researched. Conveyors only work inside one facility.
- **Systems:** solar power budget that slows everything when exceeded, order deadlines, reputation that scales pay, upgrades, six research projects, goals leading to "Ship 20 tools".
- **Save:** `localStorage` key `freightline-chain-1`; older saves load with defaults for new fields.

## Code map (`index.html`, sections marked `// ----------`)

- `data`: `ITEMS`, `DIST` (facilities, each with a world x offset `ox` of -1000, 0, 1000), `BLD` (buildings; local coordinates shifted by `ox`), `ROUTES`, `UPS`, `OBJ`.
- `road graph`: the same street grid per facility, plus highway links; `findPath` is Dijkstra.
- `state`: `fresh()`, `load`, `save`, and the shared stock helpers `avail`, `take`, `space`, `give`, `deliver`.
- `trucks`: `send`, `move` (highway edges are 3x speed), `arrive` (player), `updateHelper` (drivers).
- `conveyors and splitters`: 20 px grid, cells keyed `"c,r"` in world cells; `updateBelts`, `applyCell`.
- `research and drones`: `TECH`, `updateDrone`, `droneTap`.
- `simulation`: `update(dt)`.
- `drawing`: `drawGround`, `drawRoads`, `drawBuilding`, `drawBelts`, `drawNet`, `draw`.
- `UI` and `boot`.

`window.__fl` is a test hook: `__fl.speed(n)` runs n simulation steps per frame and `__fl.state()` returns the live state.

## How to test

Serve the repo root (`python3 -m http.server`) and open `/freightline/`. Playwright with Chromium was used at 390x844 with scripted taps; map a yard coordinate to the page with the canvas rect and `scale = min(width / 360, height / 575)`.

## Known gaps

- Never tested on a real phone. Sound and offline install are unverified.
- Balance is rough: with many drivers, power runs over budget and deadlines get missed. The tools goal has not been played to the end.
- Missed deadlines, low power and the win screen were not exercised in tests.
- `art/port-strip.jpg` and `art/hub-strip.jpg` are unused and can be deleted (also drop them from the artifact).
- The PR description does not mention research or drones.
- The root `sw.js` was changed in one line so it only clears `driftworks-*` caches.

## Not built yet from the design document

Trains, blueprints, maintenance, more facilities beyond three, per-facility power, weather and tide delays, multiple berths, fluctuating demand beyond random orders, and the late-game and orbital layers.

## Rules the owner's environment imposes

- Push only to `claude/stoic-ptolemy-tmf4uj`. Do not merge the PR; the owner does.
- The artifact page runs in a sandbox: no remote images, no `alert`, service-worker registration must stay guarded.
- Bump the cache name in `sw.js` whenever files change.
