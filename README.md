# GOLDWAKE: The Banda Run — in full 3D

[![make.fun · best-pirate-game-20261130-1000](https://make.fun/badge/best-pirate-game-20261130-1000.svg)](https://make.fun/bounty/best-pirate-game-20261130-1000?utm_source=github&utm_medium=readme&utm_campaign=best-pirate-game-20261130-1000)
[![rank](https://make.fun/badge/best-pirate-game-20261130-1000/septiadini1996-sudo/goldwake-v7/rank.svg)](https://make.fun/bounty/best-pirate-game-20261130-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-pirate-game-20261130-1000)
[![reward](https://make.fun/badge/best-pirate-game-20261130-1000/septiadini1996-sudo/goldwake-v7/reward.svg)](https://make.fun/bounty/best-pirate-game-20261130-1000?utm_source=github&utm_medium=readme&utm_campaign=best-pirate-game-20261130-1000)

A **real-time 3D WebGL** pirate game that runs entirely in the browser, offline,
from its own files. You sail a pinisi through a three-dimensional Banda Sea in
1667 — volcanic islands, trading ports, enemy sails on the horizon — carrying
40 bars of gold that are both your cargo and your ballast. Chase camera,
arcing broadsides with smoke and splashes, grapple-and-board actions fought
over three rounds on the rail, refits at the trading posts, and a storm clock
that never stops.

## The run — v7, the whole sea widened

- **28 named ports** across **9 living waters**, from Ambon to Banda Neira —
  and **144 isles** scattered deterministically between them in an ocean of
  9,600 × 2,600 yards: isle radii 35–96 (avg 64.7), centres never closer than
  135, never within 240 of a port, and a 45-yard shore-gap floor so every
  channel stays sailable (v7.3, see REPORT-v73.md; v7.2's detailing and
  v7.1's sealed hulls sail on)
- **12 named captains** with bounties (500–1,200 doubloons), then **6 sea lords**
  (2,200–3,500) once the captains are spent
- **12 ship classes**, from a 44-hull perahu mayang to the sea lords' war jong
- **6 shot types** with distinct mechanics — round, chain (sails), grape (crew),
  swivel (fast), fire pots (burning), long guns (range) — chosen with **T**,
  timed to the **roll timer**: fire on the up-roll for ×1.25. Every broadside
  paints its flight in the air as a bold dotted arc — linked golden rings for
  chain shot, dark iron for round shot — ending at a red target marker where
  the shot falls
- **78 commissions**: 14 letters of commission, then 64 procedural orders,
  each with a deadline in days
- **6 treasures** raised by their bearings (**X** when the chart sings near)
- **The Golden Galleon of Tidore** sails her route the whole run — a 2,500 prize
- **4 officers** sign aboard as you make ports: master gunner, sailing master,
  carpenter, surgeon — each with a written effect that is real in the code
- **4 powers** keep score of you — the Company, the Free Ports, the Sea
  Brotherhood, the Harbour Masters — and every sinking, bribe and prize moves them
- **Boarding actions** on a dedicated screen: grape softens her crew before the
  grapples (and the count is written), then RUSH THE QUARTERDECK / HOLD THE
  WAIST / CUT THE RIGGING, each beating one and losing to another
- Win, and the **PRIZE TAKEN** screen asks her fate: **PLUNDER** her,
  **TAKE HER** in, **SINK HER**, or keep her as **CONSORT** — a consort sails
  astern of you and fires with your broadsides
- Every water has a temper that is a mechanic, not a label: fog banks shorten
  sight, tide races push your hull, squall lines gust, ash scorches sails,
  long swells slow the roll, gun law quickens enemy reloads
- The chart counts what you have explored: **64 squares**, inked as you sail them
- **7 trade goods**, **9 refits**, **12 feats**, **7 ranks of notoriety** — and
  the v4 economy holds: **bribe** a pirate off (6 gold), or **jettison** gold
  to ride lighter and faster

## Controls

| Key | Action |
|---|---|
| W/S | Step the sails up / down: FULL → HALF → FURLED (speed follows the canvas set) |
| Mouse wheel | Zoom the chase camera |
| Left-drag | Orbit the camera around the ship (melts back to chase view after ~3.5 s sailing straight) |
| A/D | Rudder |
| Q/E | Fire port / starboard broadside |
| T | Change shot type |
| F | Grapple & board (when alongside) |
| X | Raise treasure (when the bearing closes) |
| B | Bribe 6 gold |
| G | Jettison 3 gold |
| 1/2/3 | Boarding moves / refit cards / crew roles |
| Enter/T/K/O | Prize fates: plunder / take her / sink her / consort |

## Play

Open `game/index.html` in a browser — or serve the folder (`node serve.ts`)
and sail. No build step, no dependencies, no network.

## License

MIT — see `LICENSE`.
