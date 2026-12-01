# GOLDWAKE v7.2 — wide sea, tracer broadsides, visual lift

Built on v7.1 (repo goldwake-v7 @ d83716d) from Cio's verbatim order of
1 Dec 2026, 13:44 WIB: *"Buat seperti detailing visual seperti itu dan
pulanya 144 harus banyak tapi jangan rapat perluas kotak pulaunya,
visualnya tingkat kan lagi"* — make the broadside visual like the INKWAKE
cover crop she sent (a broadside frozen mid-flight, chain-shot trajectory
drawn as a dotted arc to a red target marker with a white cross, beside a
RANGE badge), restore the isles to 144 but uncrowded by enlarging the
world box, and raise the visuals another notch. **Not bundled, not
submitted** — the parent submits only after Cio's playtest. Everything
from v7/v7.1 sails on intact (additive rule): sealed hulls, the v7.1
detailing pass, 28 ports, 9 waters, 78 commissions, 12 ship classes,
12 captains, 6 sea lords, 6 shot types, BOARDING / PRIZE / CHART screens,
roll timer, range badge, all HUD panels.

## 1 — 144 isles again, in a sea widened ×1.4

- **World box: 3,300 × 1,950 → 4,620 × 2,730.** Every placed coordinate
  scaled ×1.4 with it: 28 ports, 12 named isles (radii too), 6 treasures,
  start, destination, trading posts, the Golden Galleon's route. The sea
  mesh, chart camera, title orbit, port-dock orientation and all dossier
  staging coordinates were scaled to match.
- **Scatter restored to exactly 144** (12 named + 132 procedural, same
  mulberry seed 987123, radii 22–48) under the v7.1 spacing law verbatim:
  every pair of isles keeps **≥72 units of open water between shores**;
  exclusion zones around start/destination/ports/treasures scaled ×1.4
  with the world.
- **Verified by executing the shipped scatter code** (the game's own first
  script block, run verbatim): **ISLANDS.length = 144 exactly**; minimum
  shore-to-shore gap **72.2** (Gosong Sawa Gita ↔ Pulau Gita Raja);
  minimum navigable gap between grounding discs (0.82 r) **83.4 units =
  2.69× the ship's 31-unit beam** — a ship can sail between any two
  neighbouring isles anywhere on the chart.
- **Travel times kept sane:** base sailing speed raised ×1.3 (target
  speed constant 178 → 231; consort pace 150 → 195) against the ×1.4
  distances, so crossings take about the same time as in v7.1. The
  voyage-chart speed axis was rescaled to match (÷185 → ÷240).
- Every advertised number is back to 144: cover strip, mission text,
  THE SEA panel, chart big-numbers (frame 2 reads 144 ISLES), shots.json,
  README, REPORT.md. Repo-wide grep leaves no stale "92 isles" claim.

## 2 — the broadside visual, INKWAKE-style

- **Tracer arcs in live gameplay.** Every volley now records its mean
  trajectory (`recordShot`, called by `fire`, `consortFire`, `enemyFire`
  — consuming no extra RNG, so the game's determinism is untouched), and
  the fx overlay paints the flight as a **bold dotted arc** for the whole
  flight, fading as the shot falls:
  - **chain shot:** linked golden rings on a dark chain line;
  - **round / long shot:** dark iron balls with a lit crown;
  - **grape:** clusters of small shot; **fire pots:** orange orbs with a
    yellow core; **swivel:** small grey dots; enemy fire the same grammar
    at 70% strength.
- **Target marker at the fall point** — computed from the volley's real
  ballistics (gravity 62, muzzle height 11): a red double ring with a
  **white cross** and red centre dot, pulsing in live play, exactly where
  the shot will land. The pre-fire aim preview was dimmed so the fired
  arc is the one that reads.
- **Muzzle velocity raised** (vy 30+14r → 44+12r) so the arc soars and
  carries ~240 units — matching the guns' own stated 285-yard class
  range instead of falling visibly short.
- **Cover re-staged to freeze that moment.** The duel was moved into open
  water (the ×1.4 scaling had left the staged enemy inside Hatta isle's
  disc) and the cover camera rebuilt: pulled back, raised and offset to
  the port quarter, so the pinisi reads in **three-quarter profile**
  (the v7.1 cover's dark sail-wedge is gone), the dotted arc crosses open
  water mid-frame, the red marker sits at the enemy's waterline, and the
  VOC brig stands beyond it under the RANGE 304 YD badge. Read at a
  glance: **our ship → arc → target marker → enemy.**

## 3 — general visual lift

- **Sun glow in the sky** (fragment shader, sky pass only): a hot core
  and a warm halo around the sun's azimuth over the existing gradient
  bands.
- **Water sparkle:** two crossing animated glint fields in the fragment
  shader, restricted to up-facing sea-toned faces, so the sea glitters
  toward the sun without touching sails or sand.
- **Shore shallows:** a pale teal shelf (1.38 r, 1.55 r for sandbars and
  reefs) under every isle, so the water lightens as it shoals — depth
  shading you can steer by.
- **Softer sails:** the sail `plane()` gained a two-tone gradient —
  sunlit heads over shaded feet — on both square sails of every ship.
- **Hull foam:** at speed the bow spray is now joined by foam curling
  along both waterlines.
- **Distant haze:** fog colour warmed to the sunset (0.80, 0.67, 0.50)
  and chase-camera density raised a touch (0.00042 → 0.00046), so far
  isles melt into the evening instead of a grey-green.

One bug found and fixed on the way: the first shader pass failed to link
("precisions of uniform 'uTime' differ between shaders" — the vertex
stage defaults to highp, the fragment stage is mediump), which silently
blanked every mesh in SwiftShader. `uTime` is now declared `highp` in
the fragment stage; link verified and all frames re-rendered after.

## Verification performed

- All 5 `<script>` blocks extracted and `node --check` — **syntax OK**.
- Headless Chromium self-test (`?test=1`, zero page exceptions) —
  **12/12 PASS** (round/chain/grape/fire shots, procedural commission,
  treasure by bearings, boarding opens, grape line, boarding resolves,
  prize screen opens, consort sails, prize closes).
- `node main.ts` run twice — **exit 0 both times, output trees
  byte-identical** (game/index.html md5 c06c4be529dd1a156e08e4430b36d85c),
  dossier accepted under the kit caps.
- Isle count and spacing verified by executing the shipped scatter code
  (numbers in §1).
- All 4 dossier frames re-rendered at 1280×800 and **visually inspected**:
  cover (ship in profile, arc mid-flight, red marker at the enemy's
  waterline, brig beyond, RANGE badge — no sail-wedge), chart (the full
  widened sea, 144 ISLES big number, wanted posters, nine waters),
  boarding (both sealed ships grappled in open water, **no island peak
  occludes either ship**, crew rows, bars, round log), prize (manifest,
  four powers, voyage tiles, ladder, grade S, 30,408). Each frame is
  under the 262,144-byte dossier cap: 144,852 / 138,413 / 106,377 /
  120,756 bytes.

## Files changed

- `game/index.html` — world ×1.4 (data, sea, cameras, staging), scatter
  to 144 under the spacing law, tracer arcs + target markers, muzzle
  velocity, shader sun-glow/sparkle + highp fix, warm fog, shoal shelves,
  sail gradient, hull foam, speed ×1.3, all "92 isles" text → 144.
- `screenshots/1-broadside.jpg`, `2-chart.jpg`, `3-boarding.jpg`,
  `4-end.jpg` — re-rendered.
- `shots.json`, `README.md`, `REPORT.md` — counts and descriptions
  corrected to 144 and the new broadside visual.
- `REPORT-v72.md` — this file.

Play: https://septiadini1996-sudo.github.io/goldwake-v7/game/

Commit: **caca46d31c8cd028885fa99b0fa2ec797078d3e8** (on top of d83716d).
