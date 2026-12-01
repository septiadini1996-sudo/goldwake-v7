# GOLDWAKE v7 — build report

Competition: **best-pirate-game-20261130-1000** (make.fun). Built additively on
GOLDWAKE v6 (repo goldwake-v6 @ 4319834) under Cio's approval to process the
goldwake-v6 folder for this build. **Not bundled, not submitted** — submit is
Cio's call via the parent agent.

## What v7 is

v6's complete game (true-3D WebGL Banda Sea, 40-bar gold run to Banda Neira,
storm clock, trading posts, refits, feats, notoriety) with every system widened
to the INKWAKE-v4 bar and the four INKWAKE-model screens built in GOLDWAKE's
own content: the dedicated BOARDING ACTION screen, the PRIZE TAKEN screen with
four hull fates, the full chart with per-water mechanics, and combat
micro-detail (RANGE badge in yards, animated ROLL TIMER gauge with a marked
fire window, dotted shot arc, grid coordinates on the water and the mini-chart).

## Counts — every advertised number verified in code

| Claim | Verification |
|---|---|
| 28 ports | grep `{name:"…",x:…,y:…,region:…}` in game/index.html = **28** |
| 9 waters | REGIONS entries = **9** |
| 144 isles | 12 named + procedural scatter to `ISLANDS.length<144` in the v7.2 widened sea (world ×1.4: 4,620 × 2,730; scatter r 22–48, ≥72 units of open water between every pair of shores; verified by running the game's own scatter code — exactly **144**, min shore gap 72.2, min navigable gap between grounding discs 83.4 = 2.69× the ship's beam). v7.1 sailed 92 in the old box; see REPORT-v71.md and REPORT-v72.md |
| 12 captains | CAPTAINS entries = **12** (grep bounty+cls = 18 incl. lords; lords counted separately) |
| 6 sea lords | SEALORDS entries / `cls:11` = **6** |
| 12 ship classes | SHIPCLASSES array entries = **12** |
| 6 shot types | SHOTTYPES ids round/chain/grape/swivel/fire/long = **6**, each with distinct mechanics in `fire()` |
| 78 commissions | 14 letters (grep = 14) + procedural loop `i<64` = **78**, each with `days` deadline |
| 6 treasures | TREASURES entries = **6**, raised by bearings (prompt + compass/mini-chart bearing, X to raise) |
| 4 officers | OFFICERS entries = **4**, hired on port-making, effects applied (reload ×0.84, speed +8%, pumps ×1.5, surgeon halves boarding losses) |
| 4 factions | FACTIONS entries = **4**, standing −100..+100 moved by sinkings, bribes, ports, prize fates |
| 64 squares inked | 8×8 grid over the world, `G.inked` filled as you sail; counted on mini-chart, prize screen, end strip |

## The 12 feature systems (brief §1–12) — all live

Faction standings panel (prize + end screens) · prize disposition
PLUNDER / TAKE HER / SINK HER / CONSORT (consort follows astern and fires in
`consortFire()`) · squares-inked exploration counter · per-water sells/buys +
sea character as real mechanics (fog density + enemy range, tide drift, squall
gusts, ash sail scorch, long-swell roll period, gun-law/company-law enemy
reload multipliers, trade-wind speed, sandbar groundings) · officers · grape
pre-boarding softening with the cut written on the boarding screen · roll-timed
broadsides (up-roll window ×1.25, gauge animated in `syncHUD`) with separate
port/starboard batteries and per-shot WARM state · wind in knots + falling
glass in numbers · commission deadlines in days (letters lapse) · crew by role
with rates (reload seconds, pumps T/MIN) · WANTED posters (chart) · PRIZE TAKEN
end-of-capture frame (manifest, factions, ladder, stat tiles, four fates).

Boarding was rebuilt as its own screen per Cio's added spec: two 3D ships
alongside, crew-figure rows on both decks, boarders/defenders bars with live
numbers, the grape result written, per-round RUSH / HOLD / CUT with a real
counter matrix (`beats()` in `boardChoice`), narrative round log. v6's
3-round structure, bounty and prize flow live inside it.

3D sharpening over v6: rigging lines, stern lantern, figurehead, deck cargo,
railing posts, 21 crew figures per ship (16 deck + 5 stern castle), beach
rings and more palms on isles, dock crane + barrels at ports, a lighthouse at
Banda Neira, animated gulls, stern wake foam, class-scaled enemy hulls.

## v6 elements carried (additive check)

Everything in v6 is present: the 40-bar gold run, storm clock, wind system,
heel/load physics, flooding and pumps, grounding, bribe (6 gold), jettison,
enemy AI and broadsides, boarding (inside the new screen), trading posts and
the 9-card refit pool, the 14 letters (now the head of 78), 12 feats, 7 ranks,
the voyage chart and end report — including the staged **final score 30,408,
grade S**, now carried on the PRIZE TAKEN frame (frame 4) per Cio's model
order; the live end report still exists in play with a factions block added.
One staging note: frame 4's dossier image is the prize screen (INKWAKE
grammar), not the end report — a deliberate staging change ordered by Cio,
with all end-report elements (manifest, legs, ladder, tiles, 30,408 S) on it.

## Verification performed

- All 5 `<script>` blocks extracted and `node --check` — **syntax OK**.
- `node main.ts` — **exit 0** (kit dossier validation passes; dossier.json is
  written by the kit to /output at grading time). Run twice: game/index.html
  **byte-identical** (md5 fed34522ea3de930e4aeb5e8eb77623c at that point).
- Headless Chromium self-test (`?test=1`, zero page exceptions) — **12/12 PASS**:
  round shot fires · chain shot cuts sails · grape shot cuts crew · fire pots
  set her burning · procedural commission answers · treasure raised by
  bearings · boarding opens · grape line written · boarding resolves to a
  prize · prize screen opens · consort chosen and sails · prize screen closes.
- All 4 dossier frames rendered from the game's own engine at 1280×800 and
  visually inspected by the builder (cover broadside with RANGE badge and
  up-roll floater; chart with 9 waters, wind arrows, wanted posters, galleon
  tag; boarding screen; prize screen).

## ⚠️ Two follow-ups for the parent (execution-risk gate)

1. **Re-render the 4 frames.** After the visual pass, a replica check proved
   the first scatter constants jammed at 87 isles, so the scatter constants
   were fixed in code (isle radius 28–64, spacing +12, port exclusion 185,
   start exclusion 210 → replica reaches exactly 144; v7 record — the scatter
   was replaced again in v7.1, see REPORT-v71.md). The frames currently in
   `screenshots/` predate that one fix. Re-render with the same recipe
   (serve the folder, headless Chromium, `?shot=1..4`, wait for
   `window.__shotReady`, save as screenshots/1-broadside.jpg, 2-chart.jpg,
   3-boarding.jpg, 4-end.jpg), re-run `node main.ts` twice, and re-run the
   `?test=1` self-test (expected 12/12, 0 exceptions — the fix touches only
   the four scatter constants).
2. **Git/GitHub step not performed by the builder** (flagged content gate):
   create repo **goldwake-v7**, commit everything in this folder, push;
   README badges already point at goldwake-v7 (byte-exact badge pattern,
   rank → /leaderboard, full utm); About = the bounty URL
   https://make.fun/bounty/best-pirate-game-20261130-1000 + topic `makefun`;
   enable Pages and verify
   https://septiadini1996-sudo.github.io/goldwake-v7/game/ returns HTTP 200.
   Commit sha: **e9c7980c6f38e9229fc3d58c8aaa38bb3a38030e** (initial commit; pushed by the parent 2026-12-01).
