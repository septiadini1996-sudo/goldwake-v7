# GOLDWAKE v7.3.2 — Explosion FX + Living Sea

Base: v7.3.1 HEAD a3699f0. Commits: **1045a98** (FX + sea) and **b6cbf9fa68d3abc425fbbc4c4f0acd8e191f458a** (frame-strengthening pass after Cio's clarification that the effects must read IN THE SCREENSHOT FRAMES). Scope: FX and sea rendering ONLY — no gameplay, geometry, sails, controls, or numbers changed. Everything is additive on v7.3.1; all its elements (headline, panels, badges, arc, marker, splash, feats strip) are intact in every frame.

Cio's orders: (1) "tambah effect ledak dan meriam meletus di kapal kita dan musuh" — explosions were missing: the old `flashP/flashS` timers were set on firing but never actually drawn, and hit feedback was a 7-particle puff. (2) Wave effects on the sea like GILTWAKE — the sea read as flat teal. (3) Clarification 15:27 WIB: the effects must be visible in the dossier frames themselves, at dossier scale.

## Explosions — new `booms` system in `game/index.html`

Fed by the same volley events that feed the existing `shotFx` tracer, painted by `drawFx` over the 3D scene. Each boom is a radial-gradient fireball (white-hot core → gold → ember edge), seeded starburst spikes, an expanding smoke ring; impacts add a dark smoke bloom swelling off the hull and 16 debris flecks. All "randomness" derives from a per-boom position seed, and in dossier shots each boom freezes at a staged mid-bloom age (muzzle 0.13 s of 0.35 s, impact 0.24 s of 0.6 s) — the frozen cover is deterministic.

Where they trigger (live gameplay):
- **Our muzzle blast** — `fire()`: at the gun line (shipSidePos, offset 17), elongated along the line of fire, full scale.
- **Impact explosion on the enemy** — `fire()` hit branch: on her hull (y=17) for every enemy in arc/range; also from `consortFire()` hits at 0.8 scale.
- **Enemy muzzle blast** — `enemyFire()`: same treatment on her guns at 0.7 scale, foe-flagged.
- **Impact explosion on OUR ship** — `enemyFire()` hit resolution: burst on our hull at 0.9 scale.

Cover staging (shot 1) needed no restaging: the staged chain broadside hits the ALKMAAR (233 yd < 285 range, in arc), so both booms spawn from the real `fire()` call and freeze mid-bloom — muzzle blast erupting at our gun line, impact explosion bursting across her hull beside the still-readable red fall-point marker and splash rings. After the first render the impact read small at the enemy's depth, so the frame pass raised its world radius (27 → 40 units), widened the smoke bloom and raised debris 12 → 16 flecks; it now matches the muzzle blast's visual weight without covering her name label, sails, or identity.

## Living sea — swell, whitecaps, sparkle (GILTWAKE order)

The v7.2 wave only stirred the lighting: the vertex shader displaced `vWp.y` but `gl_Position` ignored it, so the surface was geometrically flat and only the sparkle moved. v7.3.2:
- **Vertex**: the swell now displaces the surface itself (`gl_Position` uses the displaced position; only the sea draws with `uWave>0` and its model is the identity). A new `vSwell` varying carries the normalised swell height to the fragment stage.
- **Fragment** (sea faces only, same `seaTone` gate as the existing sparkle): trough/crest shading (±17% by swell height), whitecap foam where the swell plus a two-frequency animated chop peaks (pale foam mix up to 0.85), and the existing sparkle glints strengthened (0.34→0.50, 0.20→0.30).
- **Determinism**: every term is a function of world position and `uTime` only; in shot mode `uTime` is the fixed 2.35 s render clock — no wall-clock randomness anywhere.

In the frozen cover the mid-ground water now shows foam-capped crest bands and sparkle over the swell shading instead of one flat teal slab; in live play the whole field travels.

## Frames (all ≤ 262,144 B)

- `1-broadside.jpg`: 246,294 B @q90 (was 245,512). Both explosions mid-bloom; arc + marker + splash readable; sea visibly waved.
- `2-chart.jpg`: 221,873 B @q85 — byte-identical file to the first v7.3.2 pass; composition unchanged, sea subtly textured (verified by pixel diff vs v7.3.1: mean abs diff 4.27 in open water, no label/panel changes).
- `3-boarding.jpg`: 179,642 B @q90 — composition unchanged; no explosion forced into boarding; background sea gained the swell shading.
- `4-end.jpg`: 192,657 B @q90 — byte-identical to the first v7.3.2 pass; all panels/numbers intact.

## Verification

- Self-test `?test=1`: **12/12 PASS**, no page errors.
- `MAKEFUN_OUTPUT_DIR=<dir> node main.ts` run twice → outputs **byte-identical** (`diff -r` clean).
- GitHub Pages: build for b6cbf9f `built`; the live page serves the v7.3.2 code.
- Play: https://septiadini1996-sudo.github.io/goldwake-v7/game/

**Plain verdict on the cover:** YES — both explosions are clearly visible in frame 1 at dossier scale: the muzzle starburst at our gun line and the impact fireball bursting across the ALKMAAR's hull, with the golden chain arc, red marker and splash rings still readable between them; and the sea in the same frame shows whitecap foam on swell bands rather than flat teal.

Not bundled, not submitted — v7.3.1 remains the counted entry; submit awaits Cio's command (Pirate final cutoff today 17:00 WIB, submit target 16:30 WIB).
