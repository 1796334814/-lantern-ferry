[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/1796334814/-lantern-ferry/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/1796334814/-lantern-ferry/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

# Lantern Ferry — A Tiny Open World on One River

You are the night ferryman of a flooded valley where the roads drowned years
ago and only the lanterns remember the way. Before the dusk bell rings,
deliver three parcels: medicine to the shrine keeper, a love letter that
must not get wet, and a parcel that ticks. Walk the boardwalks and rooftops
of the stilt villages, or pole your flat-bottomed ferry up the river —
every delivery lights a landmark lantern and opens a shortcut, so the world
literally opens up as you play. A cat supervises everything.

![Market Town at dusk](screenshots/1-market-town.jpg)

## How to play

Open `game/index.html` in any desktop browser. That's it — the game is a
single self-contained static file: no build step, no server, no network
requests, no external assets. Every pixel and sound is generated in code,
so it runs fully offline from the file system.

| Input | Action |
|---|---|
| `W` `A` `S` `D` / arrow keys | Walk / pole the ferry |
| `E` | Board · alight · deliver (context prompt shows at the bottom) |
| `Shift` | Hurry — run, or pole faster (but splashes the love letter) |
| `M` | Full map of the flooded valley |
| Mouse click | Photograph a nearby river spirit |

## The world

One seamless 2400 × 2400 map threaded by a winding river and a dotted
**lantern route** connecting five docks — Home Dock, Reed Gate, Market
Steps, Clock Tower Pier and Shrine Landing. Landmarks include a market town
on stilts with striped awnings, a hilltop shrine with a torii gate, a
half-sunken clock tower whose hands track the dusk-bell countdown, a bamboo
forest, flooded rice terraces and two stilt villages. The minimap starts
dark and fills in as you explore; dock lanterns light permanently when you
reach them.

![Poling past the half-sunken clock tower](screenshots/2-ferry-clock-tower.jpg)

## The deliveries

1. **💊 Medicine → Shrine Keeper.** Unlocks a rope bridge across the river
   to the shrine hill.
2. **💌 Love letter → Market noticeboard.** Keep it dry: poling in a hurry
   splashes it, and brushing floating debris soaks it faster. If it gets
   soaked through, Grandma Fen at Home Dock will rewrite it — once you've
   rowed all the way back. Delivering it drains the old canal into a
   walkable shortcut through the terraces.
3. **⏰ Ticking parcel → Clock Tower Pier.** It is only a clock. Probably.

Optional: photograph the five **river spirits** (firefly swarms) for the
market noticeboard — click one when you're close. Finish before the dusk
bell (8 minutes) for a time bonus; the settlement screen shows your time,
spirits and score.

![Delivering medicine at the hilltop shrine](screenshots/3-shrine-delivery.jpg)

![The lantern route map](screenshots/4-lantern-route-map.jpg)

## Repository layout

- `game/index.html` — the complete playable game (inline CSS/JS, Canvas).
- `main.ts` — the hand-in program (Node 22, standard library only): copies
  `game/` and `screenshots/` to `/output` (`MAKEFUN_OUTPUT_DIR` outside the
  grader) and writes `/output/dossier.json` via `buildDossier`. Run it with
  `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged;
  the gate rebuilds the dossier with it and compares byte for byte.
- `screenshots/` — four real screenshots captured from the running game
  (market town cover, ferry by the clock tower, shrine delivery, route map),
  1280 × 800 JPEG, each under 256 KiB.
- `LICENSE` — MIT.

## Tech notes

Vanilla JavaScript + Canvas 2D, deterministic seeded world generation
(Catmull-Rom river spline, procedural villages, bamboo, reeds, fireflies and
fog), WebAudio plucked-string sound effects synthesized on the fly, and a
fog-of-war minimap. Keyboard + mouse, desktop browser, fully offline.
