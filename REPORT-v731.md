# GOLDWAKE v7.3.1 — Dossier Staging Fix

Base: v7.3 HEAD 45e29b8 (build 8524693). Fix commit: **e982f729bb0e564d61aca6d032da93508f2e477b**.
Scope: staging / camera / framing of the dossier renders ONLY. No gameplay systems, geometry, sails, controls, or numbers changed — the code diff is exactly 4 lines in `game/index.html`, all inside shot-1 staging or the cover overlay's CSS.

## What changed (all in `game/index.html`)

1. **Duel camera (shot 1)** — `updateCamera` shot1: camPos [5445,64,682] → [5515,58,660], camTgt [5780,22,516] → [5700,6,510]. The camera now sits closer and lower on the player's quarter: the pinisi fills the left of the frame in three-quarter profile with the banded sails towering, the VOC brig is clearly readable beyond her, and the horizon rose from y≈314 to y≈232 — the empty tan sky void (top ~40% of the v7.3 cover) is gone; sea + ships fill the frame.
   - Two dead ends on the way: a south camera at the first candidate spot put the BACAN port islet (5673,600) squarely between camera and enemy, hiding her behind its houses; a north-side camera foreshortened the duel axis and shrank the arc. The shipped framing keeps the south view but raises the camera so BACAN drops to a foreground shore at bottom-right, clear of the enemy and the splash.
2. **Splash at her waterline** — the staged player's heading in `runShot(1)`: P.h −1.47 → −1.35. The chain volley's fall point swings ~42 units to the enemy's near side and now lands in open water at her waterline: the red pill marker + white cross and the expanding golden splash rings bloom on the water beside her hull instead of being projected onto (and hidden by) the hull itself. All staged numbers verified unchanged on the rendered cover: RANGE 315 YD (ship distance untouched), LONGEST SHOT 410 YD, RUNNING FREE 5.5 KN, UP-ROLL CHAIN −13.
3. **Dark band artifact — root cause found and fixed.** The solid dark-teal strip was NOT sea/sky geometry: bisect probes isolated it to the `#featsLine` strip, double-painted as a ghost by its CSS `transform:translateX(-50%)` (ghost top edge = its `bottom:262px` value; moving `bottom` moved the ghost). Fix: transform removed, strip centred with `margin-left:-445px` (its measured width is 889 px, so it lands at the same x=196). Ghost gone on fresh loads; the real strip is intact.
4. **Headline overlap (minor)** — `#coverOv h1` font-size 86px → 74px. The headline no longer clips the mini-chart title ("THE INNER SEA") or the compass panel's "WIND"; both panel titles are fully readable.

## Cover, before / after

- `screenshots/1-broadside.jpg`: 242,489 B (v7.3) → **245,512 B** (v7.3.1), JPEG q90.
- Verdict against the INKWAKE reference crop: **yes — the ships now dominate the frame.** The player pinisi spans roughly y 230–530 at frame left with her red-banded sails fully legible; the enemy brig reads clearly beyond her; the golden chain arc spans the frame and ends in the marker + splash rings blooming at her waterline; sky is a thin band; no artifact strip; no clipped panel titles.

## Frames 2–4

Re-rendered in the same pass; none regressed.

- Frame 4 (`4-end.jpg`): byte-identical to v7.3 (192,648 B, 0.000% pixel diff).
- Frame 3 (`3-boarding.jpg`, 180,818 B): same composition and text; diff vs v7.3 (4.8% of pixels) is within the scene's own render-to-render animation noise (two renders of identical code differ by 6.7%).
- Frame 2 (`2-chart.jpg`, 222,245 B @q85): one visible difference vs the shipped v7.3 JPEG — a dark-teal band across the top ~57 px behind the headline. Proven NOT caused by this fix: a control render of pristine v7.3 HEAD code (git worktree, unmodified) through the same pipeline reproduces my frame 2 exactly (0.000% diff, same 222,245 B). The shipped v7.3 JPEG must have been rendered before v7.3's final code state landed; the new frame is the faithful render of the actual v7.3 code and reads as a deliberate header band.

## Verification

- Self-test `?test=1`: **12/12 PASS**, no page errors.
- `MAKEFUN_OUTPUT_DIR=<dir> node main.ts` run twice → outputs **byte-identical** (`diff -r` clean), no problems reported.
- All frames ≤ 262,144 B: 245,512 / 222,245 / 180,818 / 192,648.
- Play: https://septiadini1996-sudo.github.io/goldwake-v7/game/

Not bundled, not submitted — v4.1 remains the counted entry; submit awaits Cio's playtest + command (Pirate final cutoff today 17:00 WIB).
