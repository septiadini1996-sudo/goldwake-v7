# GOLDWAKE v7.1 — playtest fix report

Built on v7 (repo goldwake-v7 @ b97c34d) from Cio's own playtest verdict of
1 Dec 2026, 13:22 WIB: *"Pulau pulau terlalu rapat, dan susah untuk kapal
berlayar, dan kapal masih bug bug bolong bolong, perbaiki dan tingkatkan
detailing nya"* — islands too dense to sail, ship hulls showing holes, fix
and raise the detailing. **Not bundled, not submitted** — the parent submits
only after Cio's next playtest. Everything else from v7 is carried intact
(additive rule): 28 ports, 9 waters, 78 commissions, 12 ship classes,
12 captains, 6 sea lords, 6 shot types, BOARDING screen, PRIZE screen, full
CHART screen, roll timer, range badge, all HUD panels.

## Fix 1 — the sea opened up: 144 → 92 isles, with a spacing law

The v7 scatter packed isles of r 28–64 with only **12 units** of water
between neighbouring shores — narrower than the ship's own 31-unit beam, so
whole stretches of sea were effectively walled off.

v7.1 scatter (same deterministic mulberry seed 987123, same code path):

- **92 isles total** — the 12 named isles unchanged, 80 scattered (was 132).
- Scattered isle radius **22–48** (was 28–64).
- **Spacing law: every pair of isles keeps at least 72 units of open water
  between their shores** (`dist ≥ r1 + r2 + 72`, was `+ 12`).
- Start and destination exclusion widened 210 → **260**; a new **170**
  exclusion keeps every treasure spot reachable; the port exclusion stays
  185 (port approaches are further protected by the game's own rule: no
  grounding within 170 of a port, and isles that close to a port are not
  drawn).

Verified by executing the game's own scatter code from the shipped file:
**ISLANDS.length = 92 exactly** (reached in 2,108 of 8,000 guard attempts);
**minimum edge-to-edge gap 72.0** (Pulau Tala Weda ↔ Pulau Piru Uma);
**minimum navigable gap between grounding discs (0.82 r) = 82.4 units** —
2.6× the ship's beam, so a ship can sail between any two neighbouring
isles anywhere on the map. Category mix: 20 ISLAND · 19 ROCK · 18 SANDBAR ·
18 CORAL REEF · 17 ISLET.

Every advertised number updated to match: cover strip, help text, chart
big-numbers (frame 2 now reads 92 ISLES), shots.json, README, and the
counts table in REPORT.md. A repo-wide grep for "144" leaves only the
historical note in the scatter comment and v7's process record.

## Fix 2 — the holes ("bolong-bolong") sealed

**Cause.** The hull is lofted from five cross-sections, and the loft only
ever drew the two sides, the deck and the bottom *between* sections — it
never capped the ends. The stern section is 21 wide × 7.5 tall and stood
wide open (the sterncastle box covered only its middle), and the bow
section left a 2.4-wide vertical slot. With backface culling off, looking
at the ship from astern or ahead you saw straight through the hull into
its hollow inside — worst from the chase camera, which sits behind the
player ship all game.

**Seal** (in `buildShipMesh`, so the player ship, VOC and pirate meshes
all get it):

- A solid **transom** across the full stern section and a **bow cap**
  across the bow slot, both in hull colour with outward normals.
- The transom is dressed, not just plugged: gold trim frame on all four
  edges, a row of **five lit gallery windows**, a dark name board, and a
  **rudder** hung below it into the water with its rudder head.
- Verified by rendering the ship headlessly from six angles (stern,
  stern close-up, stern quarter, bow, broadside, top) and inspecting the
  frames: no see-through gap remains from any angle; the deck is
  continuous from above; the bow closes to a clean stem.

## Fix 3 — detailing raised (all visible in the rendered frames)

Ships:

- **Cannon-port lids** swung up above all 8 gunports, with the **cannon
  muzzles** poking out of the ports.
- **Sail seams**: dark stitching bands that follow the belly of every
  square sail (3 on each course, 3 on each topsail).
- **Shrouds**: true 3D rigging lines from each masthead down to both
  rails, plus stays to the bow rail (the flat in-plane rigging stays).
- **Two extra stern lanterns** at the transom quarters (three lanterns
  across the stern now, with the castle's centre lantern).
- **Denser railing**: 14 posts a side (was 10), a new **mid rail**, and a
  **taffrail** across the stern.
- **Bow foam**: at speed (>85) the bow now throws white spray puffs,
  alongside the existing stern wake.

Islands:

- Palms increased (9–13 per isle, scaled to isle size), **grass tufts**,
  and **shore boulders** on ISLAND/ISLET; **boulders strewn on ROCK
  isles**; **driftwood and coral heads on SANDBARs**; reefs get 9 coral
  heads (was 6) in two colours.

Ports:

- **Second crane**, **crates stacked by the barrels** (barrels 3 → 5),
  **lantern posts along the dock**, a **moored boat** at the dock end,
  and two-tone rooftops across the houses.

## Verification performed

- All 5 `<script>` blocks extracted and `node --check` — **syntax OK**.
- Headless Chromium self-test (`?test=1`, zero page exceptions) —
  **12/12 PASS** (same suite as v7: round/chain/grape/fire shots,
  procedural commission, treasure by bearings, boarding opens, grape line,
  boarding resolves, prize screen opens, consort sails, prize closes).
- `node main.ts` run twice — **exit 0 both times, output trees
  byte-identical** (game/index.html md5 ff4b7b9e51814fe2d4568163987fefd3).
- Island count and spacing verified by executing the shipped scatter code
  (numbers above).
- All 4 dossier frames re-rendered from the fixed game at 1280×800 and
  visually inspected: cover broadside (RANGE badge, roll timer, feats
  strip), chart (92 ISLES big number, visibly sparser sea, wanted
  posters, nine waters), boarding (both sealed ships grappled, crew
  rows, grape line, bars, round log — and the v7 nit of the enemy ship
  hiding behind an island peak is gone), prize (manifest, four powers,
  voyage tiles, ladder, 30,408 S, four fates). Each frame is under the
  262,144-byte dossier cap: 144,084 / 139,854 / 111,469 / 120,376 bytes.
- Ship close-ups from six angles inspected for the hole fix (see Fix 2).

## Files changed

- `game/index.html` — scatter, hull sealing + ship/isle/port detail,
  bow foam, all "144 isles" text → 92.
- `screenshots/1-broadside.jpg`, `2-chart.jpg`, `3-boarding.jpg`,
  `4-end.jpg` — re-rendered.
- `shots.json`, `README.md`, `REPORT.md` — counts corrected to 92.
- `REPORT-v71.md` — this file.

Commit: **7fbafcda35c0c30a33d1d28454fa59929eab4d82** (on top of b97c34d).
Play: https://septiadini1996-sudo.github.io/goldwake-v7/game/
