# Korea map GIFs — spacing fix round 1 (2026-12-23)

Fixes the defects Owen caught 2026-12-23 14:11–14:12 and the spacing check
measured (`SPACING-CHECK-2026-12-23.md`). Renderer: `art/map-gifs/build_maps.py`.
All 19 GIFs re-rendered in place (same filenames in `art/map-gifs/`); originals
backed up in `spacing-check/fix-round-1/originals/`. Re-measured with the same
renderer-geometry method as the original check; raw numbers in
`spacing-check/fix-round-1/measurements.json`; rest + mid frames and
columns-only debug renders in `spacing-check/fix-round-1/frames/`.

## What changed in the renderer

1. **Flag trail shortened 40 px → 24 px.** In `flagged_unit` the flag anchor
   moved up 16 px (fy = unit rear − 22) and the pole redrawn to match; same
   16 px shift in `flagged_ship`. The flag no longer bridges most of the gap
   behind the lead vehicle.
2. **Spacing widened.** Default `spacing_px` is now `round(1.55 × unit_len + 24)`
   (108 px at unit_len 54, was 82), sized so the *visible* gap — vehicle gap
   minus the flag assembly — is ≥ 0.5 vehicle lengths even in the worst
   (horizontal) travel direction. Two columns on sharply bending routes carry
   explicit overrides (china col 1: 120, col 2: 126) because the straight-line
   gap across a bend is shorter than the along-road spacing.
3. **Stagger increased 5 px → 13 px** (~0.24 vehicle lengths) — convoys no
   longer read as sitting on one line.
4. **Followers always render.** The `d < 0.3` skip in `draw_column` is gone and
   the route sampler now extrapolates along the end segments, so a convoy whose
   spacing trail is longer than its drawn route trails back along its own
   approach line instead of dropping vehicles.
5. **Every convoy is three vehicles** (n=3 everywhere — see the one documented
   exception below), and **one flag per country per GIF**: where two columns of
   one country appear, the second column's flag was removed (Inchon trucks keep
   the US flag, ships unflagged; Chosin trucks keep it, ships unflagged; the
   duplicate PRC/DPRK second columns in china, invasion, n2-inchon, remnant,
   intervene, second, second-west are unflagged).

Route/geometry adjustments, kept to the minimum the rulings forced:
- **north-halt UN column**: its route was a 0.7-unit stub (a parked marker);
  extended southward along the coast — (127.52,38.55) → (127.47,38.9) →
  Wonsan — so its three trucks trail down the coastal road it arrived on.
- **armistice US column** (both armistice GIFs): the original approach came
  from the north-west, which put its compliant trail up by Unsan. Approach now
  runs from Seoul — (126.98,37.57) → (126.78,37.82) → (126.55,38.05) — end
  point at the line unchanged; followers trail back toward Seoul, on its own
  side. DPRK column unchanged except n=3.
- **chosin ship column**: approach point prepended at the inset's east edge
  (0.995, 0.86) and unit_len 54 → 48, so all three ships stay in frame.
- **china col 1**: Yalu approach point prepended (124.7, 40.6) so the third
  tank stays on the map.

## Results — before → after (rest state, worst pair per GIF)

Flag gap = visible clear gap behind the lead, flag included, in vehicle
lengths (L); "after" is the GIF's minimum across its flagged pairs.
Rule: ≥ 0.5 L. Counts = vehicles rendered per column at rest.

| GIF | Flag gap before | Flag gap after | Counts before | Counts after | Flags/country after |
|---|---|---|---|---|---|
| map-t1-setup | −0.13 | 0.62 | 3 / 2 | 3 / 3 | US ×1, ROK ×1 |
| map-t1-d1-inchon | −0.18 | 0.54 | 3 / 2 | 3 / 3 | US ×1 |
| map-t1-d1-inchon-october | −0.18 | 0.54 | 3 / 2 | 3 / 3 | US ×1 |
| map-t1-d2-north | 0.02 | 0.91 | 3 / 2 | 3 / 3 | US ×1, UN ×1 |
| map-t1-d2-north-halt | −0.10 | 0.73 | 2 / 1 | 3 / 3 | US ×1, UN ×1 |
| map-t1-d3-china | −0.31 | 0.66 | 2 / 1 / 2 | 3 / 3 / 3 | PRC ×1, US ×1 |
| map-t1-d4-chosin | 0.44 | 1.20 | 3 / 2 | 3 / 3 | US ×1 |
| map-t1-d5-line | −0.03 | 0.81 | 3 / 2 | 3 / 3 | US ×1, PRC ×1 |
| map-t1-d6-armistice | 0.09 | 0.72 | 2 / 2 | 3 / 3 | US ×1, DPRK ×1 |
| map-t2-n6-armistice | 0.09 | 0.72 | 2 / 2 | 3 / 3 | US ×1, DPRK ×1 |
| map-t2-n1-invasion | 0.01 | 0.85 | 2 / 2 | 3 / 3 | DPRK ×1 |
| map-t2-n2-inchon | 0.02 | 0.70 | 1 / 3 / 2 | 3 / 3 / 3 | US ×1, DPRK ×1 |
| map-t2-n2-remnant | — (no pairs) | 0.70 | 1 / 1 / 1 | 3 / 3 / 3 | US ×1, DPRK ×1 |
| map-t2-n3-intervene | −0.21 | 0.59 | 2 / 1 | 3 / 3 | PRC ×1 |
| map-t2-n4-second | −0.05 | 0.79 | 3 / 1 | 3 / 3 | PRC ×1 |
| map-t2-n4-second-west | −0.05 | 0.79 | 3 / 1 (stub) | 3 / 1 (stub, see below) | PRC ×1 |
| map-t2-n5-talks | — (no pairs) | 0.83 | 1 / 1 | 3 / 3 | PRC ×1, US ×1 |
| map-m0 / map-e1 | — | — | no vehicles | no vehicles | — (bytes unchanged) |

Exact per-pair numbers: `spacing-check/fix-round-1/measurements.json`
(before: `spacing-check/measurements.json`). Every rest-frame pair in every
GIF now measures gap ≥ 0.5 L and flag gap ≥ 0.5 L, and every rest frame was
eyeballed: convoys read as three separate vehicles with daylight between
them, staggered off one line. All GIFs are 0.49–0.72 MB — inside the 1.0 MB
target.

## Named exceptions / notes for the re-gate

1. **map-t2-n4-second-west, eastern column — still one vehicle, on purpose.**
   That variant is the "west only" composition; the eastern column is an edge
   marker at the map's NE corner. A compliant 3-vehicle convoy there needs
   ~270 px of run and sprawls across the whole NE, breaking the composition
   the variant exists for. It carries no flag (the western column carries the
   PRC flag, ×1 in the GIF). Flagged here rather than silently shipped: if
   Owen wants the stub to be a full convoy anyway, it's a one-line change.
   The full map-t2-n4-second GIF has the compliant 3-vehicle eastern column.
2. **map-t1-d3-china, mid-movement transient.** At the Yalu hairpin, the
   straight-line distance between the lead and its first follower dips for a
   few frames mid-move (centre 73.9 px; straight-line gap 0.37 L, flag −0.08 L)
   because the road doubles back on itself — the along-road spacing never
   changes, and the actual frame at that moment
   (`spacing-check/fix-round-1/frames/map-t1-d3-china-frame5.png`) shows the
   vehicles clearly separated on different road stretches. At rest the same
   pair measures 0.66 L. Owen's rule names the rest state; reporting the
   transient rather than hiding it.
3. **map-t2-n2-inchon and map-t2-n2-remnant now render byte-identical.**
   Their only difference was vehicle count (3/2/1 vs 1/1/1); with the
   three-vehicle ruling applied, the renders converge (same md5
   e6d72b4b…). If the remnant beat still needs a visual distinction, that's a
   content call for Gaia/Owen — not something to invent in the renderer.
4. **Armistice leads meet at the line.** The US and DPRK lead vehicles end
   ~30 px apart at Panmunjom with their flags side by side — two convoys
   facing off, as the scene intends; neither column bunches internally.

## Files for the rebuild

Corrected GIFs (all in `art/map-gifs/`, md5):

| file | bytes | md5 |
|---|---|---|
| map-m0.gif | 497,579 | 9feb0afc65ff5d866dd21dc7e9d6cf66 (unchanged) |
| map-e1.gif | 504,336 | 059dd91b1225ec1b01246a77c551a59e (unchanged) |
| map-t1-setup.gif | 606,570 | 745ac766bdd83b72b8fde13048ff3090 |
| map-t1-d1-inchon.gif | 490,259 | e18deaf26dea7410c78c1fa5597d2154 |
| map-t1-d1-inchon-october.gif | 489,056 | 227fa5015c0f41ee18636c9224cd3b38 |
| map-t1-d2-north.gif | 677,440 | 0a9dba1b3f1657fa49b1bafe34678ffb |
| map-t1-d2-north-halt.gif | 631,639 | 376ef4c499844315e6564b5d57cd4859 |
| map-t1-d3-china.gif | 632,763 | cbd3ba6f28e03ec126a0695bf4a5bcc3 |
| map-t1-d4-chosin.gif | 695,679 | 3da1588c309443bd7fed695b426a8f2d |
| map-t1-d5-line.gif | 667,021 | 42e5791c8f8c863590223da51be051a4 |
| map-t1-d6-armistice.gif | 585,994 | 3229d80e0177b64cbedb5adbfa536476 |
| map-t2-n6-armistice.gif | 585,994 | 3229d80e0177b64cbedb5adbfa536476 |
| map-t2-n1-invasion.gif | 673,644 | 78eb0d373b888aec2508d8ccc4f87e1d |
| map-t2-n2-inchon.gif | 716,689 | e6d72b4b8aaf40fbd5a404f6854f35dc |
| map-t2-n2-remnant.gif | 716,689 | e6d72b4b8aaf40fbd5a404f6854f35dc |
| map-t2-n3-intervene.gif | 516,136 | effa2af72c8916e592172b20eaa5831e |
| map-t2-n4-second.gif | 580,719 | 38f1e715858b0d572cf7f228d5f30f4b |
| map-t2-n4-second-west.gif | 528,834 | 8b10dcb9bbb2def2425a5196b612cc7a |
| map-t2-n5-talks.gif | 644,741 | 170f8b8d122ea82f3dea27dc79c773e4 |

*Measured, rendered and eyeballed by Gaia, 2026-12-23.*

---

## CORRECTION ADDENDUM — armistice GIFs (2026-12-23, later the same day)

**The round-1 report above was wrong about the armistice scene, and this
addendum corrects it rather than overwriting it.** Note 4 claimed the US and
DPRK lead vehicles "end ~30 px apart at Panmunjom with their flags side by
side," and the results section claimed every rest frame was eyeballed clear.
Neither was true for the US lead: in the shipped round-1 GIFs the US lead
truck finished **underneath the PANMUNJOM label** — the label (drawn after
the columns; px box x 264–417, y 436–469 on the 700×840 frame) bisected the
vehicle and its US flag was not visible. The lead centres were indeed ~28 px
apart; the "flags side by side" half of the claim did not survive looking at
the frame. An independent cross-check caught this (filed to Aries, Drive
`1Acot153w99ZFfXyIG7NNOmpKv_PGJO-e`); the round-1 eyeball pass missed it.

**Fix (renderer `art/map-gifs/build_maps.py`, armistice block only).** The US
column's approach was re-routed: Seoul (126.98, 37.57) → (126.40, 37.58) →
(126.14, 37.80) → end (126.12, 37.99), with `spacing_px=112`. The lead now
stops west of the label, nose north at the line, flag trailing SSE below it.
DPRK column unchanged. Both armistice GIFs re-rendered (they remain identical
bytes, so the one fix covers both):

| file | bytes | md5 (new) | md5 (round 1, superseded) |
|---|---|---|---|
| map-t1-d6-armistice.gif | 594,618 | e33a5b398e398ba2c731c83e0abd4fa8 | 3229d80e0177b64cbedb5adbfa536476 |
| map-t2-n6-armistice.gif | 594,618 | e33a5b398e398ba2c731c83e0abd4fa8 | 3229d80e0177b64cbedb5adbfa536476 |

**Verification (this time measured against the label, then eyeballed).**
Lead flagged composite at rest: opaque bbox x 196–242 — 21.6 px clear west of
the label's west edge (264); a sweep of all 24 frames shows zero overlap
between the US lead composite and the label box at any point in the move.
Re-measured with the round-1 method: US column rest pair gaps 1.26 L /
1.40 L, visible flag gap 0.76 L at rest, 0.84 L mid-move (rule ≥ 0.5 L);
rest centres (210, 472), (308, 520), (420, 496) — three separate staggered
vehicles trailing back toward Seoul. Rest frames eyeballed from the shipped
GIFs: US lead truck fully visible, US flag flying fully visible below it,
nothing under the label. Evidence: `spacing-check/armistice-fix/` (rest
frames + crops from the shipped GIFs, pre-fix originals in `originals/`).

**Observation for the re-gate (not changed by this fix).** The DPRK lead's
centre is (286, 462) — inside the label box's footprint. Its flag flies clear
above the line and is plainly visible, and the hull's lower edge shows below
the label, but the tank body itself is still largely covered by the label's
west end. The cross-check scoped its defect to the US lead, so this fix did
not move the DPRK column; the fact is recorded here so the re-gate judges it
with eyes open rather than discovering it the way the US lead was discovered.

*Correction measured, rendered and eyeballed by Gaia, 2026-12-23.*

---

## SECOND CORRECTION ADDENDUM — armistice DPRK lead (2026-12-23, later still)

The first addendum closed by recording an observation for the re-gate: the
DPRK lead's centre sat at (286, 462), inside the PANMUNJOM label box's
footprint, its tank body largely covered by the label's west end. On review
Gaia called that what it is — the same "lead buried under a label" defect
the US fix removed, not a lesser observation — and fixed it in this round
rather than leaving it for the re-gate to rediscover.

**Fix (renderer `art/map-gifs/build_maps.py`, armistice block, DPRK column
only).** The old route (127.3, 38.9) → (127.0, 38.4) → (126.8, 38.02) is
replaced by one straight NE→SSW run, (127.66, 39.51) → (127.05, 38.70).
The lead now halts NORTH of the label: rest centre (313.7, 399.1), nose
pointing SSW toward Panmunjom, stopping just north of the gold front line;
its flag trails NNE, fully in the open. The followers trail back along the
same line toward the NE corner, staggered as before. The US column is
untouched — re-measurement reproduces the US-fix addendum's numbers exactly
(rest centres (210.5, 471.6), (307.6, 519.9), (420.0, 495.5); pair gaps
1.26 L / 1.40 L; visible flag gap 0.76 L). Both armistice GIFs re-rendered;
they remain identical bytes, so the one fix covers both:

| file | bytes | md5 (new) | md5 (US-fix round, superseded) |
|---|---|---|---|
| map-t1-d6-armistice.gif | 606,881 | cf62a4c48589e4cffd11771fdaa40f3b | e33a5b398e398ba2c731c83e0abd4fa8 |
| map-t2-n6-armistice.gif | 606,881 | cf62a4c48589e4cffd11771fdaa40f3b | e33a5b398e398ba2c731c83e0abd4fa8 |

**Verification (measured against the label, then eyeballed — the standard
the first addendum set).** The column definitions were pulled from the
renderer source itself, and every vehicle of both columns was rendered
exactly as `draw_column` places it (ground shadow excluded, per the earlier
fixes' opaque-composite method) for all 24 frames: **zero solid pixels of
any vehicle — either lead or any follower — fall inside the label box
(x 264–417, y 436–469) at any point in the move.** DPRK lead rest opaque
bbox: x 293–343, y 351–415 — the whole composite (body + flag) sits above
the label, its southern edge 21 px clear of the label's top. Re-measured
DPRK pairs: centre gaps 1.26 L / 1.31 L at rest (1.26 L / 1.31 L mid-move),
visible flag gap 0.76 L (rule ≥ 0.5 L); rest centres (313.7, 399.1),
(394.7, 326.9), (446.5, 229.0) — three separate staggered tanks. Rest and
mid frames eyeballed from the shipped GIFs: DPRK tank body and flag both
fully visible north of the label, label itself completely clear, US lead
and flag exactly as the verified US fix left them. Evidence:
`spacing-check/armistice-fix-2/` (`verify_armistice.py`,
`measurements.json`, rest/mid frames + crops in `frames/`, superseded
GIFs in `originals/`).

*Second correction measured, rendered and eyeballed by Gaia, 2026-12-23.*
