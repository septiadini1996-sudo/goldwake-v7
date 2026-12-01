# GOLDWAKE v7.3 — Report

Built additively on v7.2 (HEAD d8ea0ca). Five work items from Cio's orders of
1 Dec 2026, 14:12–14:23 WIB: world geometry rescale to the reference scale,
banded raisable sails, mouse camera, reference-matching broadside fx + water
impact, and a full dossier/UI restyle toward the INKWAKE frame language.
All v7.2 systems, counts and features stand (28 ports, 144 isles, 9 waters,
12 captains, 6 sea lords, 78 commissions, 12 ship classes, 6 shot types,
6 treasures, sealed hulls, tracer arcs).

## 1. World geometry rescale (Order 1)

- World box is now **9,600 × 2,600 units (1 unit = 1 yd)**, from 4,620 × 2,730.
  Everything in the world was rescaled with it: 28 ports, 12 named isles,
  6 treasures, the galleon route, both trading posts, the sea mesh
  (−350..9,950 × −350..2,950), the chart camera, the title orbit, all four
  staged dossier scenes and the self-test hook.
- New procedural scatter (seed 987123, shrink-to-fit): candidate radius
  35 + rng×61; a candidate is rejected if it would sit < 240 from any port,
  < 135 centre-to-centre from any isle, or too close to the start, the home
  port or a treasure; otherwise its radius shrinks so the shore gap to its
  tightest neighbour is exactly ≥ 45 — the reference's own numbers can pinch
  two big isles to a near-zero gap at 135 centres, and that flaw was NOT
  imported: our floor keeps every channel sailable for the 31-unit beam.
- **Verified by executing the shipped scatter code itself** (the game's first
  script block, run in node): **ISLES = 144, avg radius 64.7, radius range
  35.1–95.2, min centre distance 140.8 (law ≥ 135), min shore gap 45.0,
  min navigable gap 62.2 (2.0× beam), procedural isles ≥ 243.1 from every
  port.** (Three named isles — Hatta, Pulau Ai, Pulau Run — sit ~106–126 from
  their same-name ports by design as port islets; the renderer already skips
  isles within 170 of a port and grounding is exempt there.)
- Speed: player base speed **231 → 462** (crossing the 9,600-wide ocean takes
  about the same real time as v7.2's 4,620 at 231). Ship-class speeds doubled,
  consort 390, galleon 52; knots display, voyage-chart speed axis, grounding /
  wake / foam thresholds and the treasure dig radius (130 → 200, so a pass at
  doubled speed stays in reach) rescaled to match.

## 2. Sails like the reference: banded squares + raise/lower (Order 2)

- The lateen rig is gone. Each of the two masts now carries **square sails
  built from horizontal canvas strips: white canvas with two bold red bands**
  (depth fractions 0.30–0.46 and 0.70–0.86), plus a sliced fore (jib) sail
  with its own red band — the reference look, readable at dossier distance
  (see the cover and boarding frames).
- **Raise/lower in steps**: W steps up, S steps down through
  **FULL (factor 1.00) → HALF (0.55) → FURLED (0.05, drift only)**; the touch
  SAIL button cycles down. The set eases over ~1 s. Visually the cloth
  shrinks up toward its yards and a canvas roll appears on the yard (thicker
  when furled); the fore sail shrinks to the masthead and vanishes when
  furled. Speed follows the set through the existing sail factor.
- The player carries three prebuilt rigs (full / half / furled) and the
  renderer swaps by sail state; enemies and the consort keep static full
  banded sails. HUD ship panel gained a **SAILS SET · W/S** row
  (FULL / HALF / FURLED), every step toasts (SAILS FULL / HALF / FURLED), and
  the help line and title card name the stepping.
- Verified live in a browser with real key presses: HALF shows the shortened
  banded rig under way; FURLED shows bare yards with rolls, ship at drift.
  The boarding and prize frames are staged at HALF sail, so a lowered state
  is also visible inside the dossier itself.

## 3. Mouse camera (Order 3)

- **Wheel** zooms the chase camera smoothly (zoom 0.45–2.2, dolly ≈ 76–370
  units). **Left-drag** orbits: yaw follows horizontal drag, pitch (clamped
  −16..+55) follows vertical drag. Drags that start on a button, panel or
  overlay are ignored, so the UI never fights the camera.
- Return behaviour (the picked one, also in the help line): after **~3.5 s of
  sailing straight with no drag and no rudder input**, the orbit offset melts
  back to plain chase alignment; turning or dragging holds the offset.
- Keyboard play is untouched and fully playable; the staged dossier render
  path (`?shot=n`) is unchanged and re-verified.

## 4. Broadside fx — match the reference crop (Order 4)

- The volley is staged and drawn from the **player's own gun line**. Chain
  shot now flies as **18 large linked golden rings (radius 9, dark link
  segments)** along the whole trajectory; round/long shot as bold dark iron
  balls (r 6.2/7) on the same path. Muzzle velocity was already raised in
  v7.2 so the arc carries ~240 units and fills the upper frame.
- A **dark dotted shadow/fall path** is projected on the water under every
  arc point, converging to the same fall point, where the **red pill marker
  with white cross** sits (outer ring + filled red ellipse + cross, more
  prominent than v7.2's double ring).
- **Water impact (new)**: when the volley's flight time elapses, the fall
  point blooms for ~1 s — a radial pale-gold glow, **three expanding
  pale-golden splash rings, four dark splash ovals**, and in live play a real
  spray burst from the existing splash system. It plays for every shot type
  (chain links included) in real gameplay, and the fx lifetime was extended
  (T+0.55 → T+1.05) so the bloom completes.
- **Cover re-stage**: the duel moved to a scanned clear-water site
  (player shore clearance 395, backdrop "loom" minimised — no tall cone
  behind the duel), camera closer and lower (offset −155/+182, height 64):
  the player ship is large in three-quarter profile with banded sails, the
  chain arc mid-flight across the upper frame, splash rings blooming at the
  fall point beside the enemy, RANGE 315 YD badge present. **The splash is
  visible in frame 1 (1-broadside.jpg)** at the enemy's hull.

## 5. Dossier / UI restyle — the INKWAKE frame language (Order 5)

- **Fonts**: serif is gone from the UI. Headlines use a heavy condensed
  display stack ('Arial Black'/'Archivo Black'/Impact) with cream or
  orange-yellow fill, a 3 px dark-navy outline and a hard navy offset shadow;
  all body/label text is bold sans in dark navy (#16283f).
- **Panels**: every panel, tile and wanted chip is now flat parchment
  (#f2e3c2), thin 2 px navy border, small gold square corner ticks, no
  gradients, no drop shadows, no rounded glass. Bars are flat teal (player)
  / red (enemy); primary buttons are filled orange, the rest cream with navy
  borders; strips are solid navy with cream text.
- **Sea tint**: the 3D water moved to a calmer flat teal family
  (deep #0d5a6e / base #177d8f / lite #2399ab) with the faint chart grid kept,
  so scene and UI read as one design. The 3D scene itself is untouched.
- **Cover (frame 1)**: headline in the new face over the duel; panels,
  tiles, gun tags and the feats strip all in the new chrome.
- **Chart (frame 2)**: navy display title; the right column is now the
  waters ledger panel over a 2×3 grid of big-number tiles (28 PORTS /
  144 ISLES / 78 COMMISSIONS / 12 SHIP CLASSES / 18 HUNTERS WANTED /
  6 SHOT TYPES); the bottom navy strip carries the full quantified line with
  our true numbers; wanted chips repositioned off the panels.
- **Boarding (frame 3)**: restructured to his composition — giant outlined
  title top-centre, orange subtitle, OUR BOARDERS bar top-left vs HER
  DEFENDERS bar top-right floating over the sea with hand counts, the grape
  line under our bar, the round-by-round log in a parchment sheet across the
  bottom, three big choice buttons (first filled orange).
- **Prize (frame 4)**: orange outlined PRIZE TAKEN! headline, navy subtitle
  pill, plunder table left, factions + voyage-in-numbers centre, notoriety
  ladder right with the current rank highlighted orange, grade stamp,
  navy voyage strip, four fate buttons (PLUNDER filled orange).

## Verification

- Headless self-test (`?test=1`): **12/12 PASS, 0 errors** (round, chain,
  grape, fire pots, procedural commission, treasure by bearings, boarding
  opens, grape line, boarding→prize, prize opens, consort, prize closes).
- `node main.ts` run twice with different output dirs: **byte-identical**.
- Scatter executed from the shipped code: numbers in §1.
- Furling verified in live play via real W/S key input (see §2).
- Dossier frames re-rendered and inspected against the reference frames:
  sizes **242,489 / 221,799 / 180,785 / 192,648 bytes**, all ≤ 262,144.
  (The chart frame is rendered at JPEG quality 85 — at 90 it intermittently
  exceeded the cap by a few KB depending on animated details.)
- Build commit: **8524693e95ee2c661b5757e104ae8640e054401e** (on top of v7.2's d8ea0ca).
- Play: https://septiadini1996-sudo.github.io/goldwake-v7/game/
