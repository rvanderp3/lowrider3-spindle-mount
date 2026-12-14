# Spindle model — mounting interface (flange + 8 bores)

- **Documented:** 2026-12-13 (later pass; app had moved documents — see Provenance)
- **Source:** selection = whole occurrence `spindle model:1` (component id 39) in **`projects/cnc/spindle mount.sc`, revision 2082, dirty** — the original source design, now carrying the spindle under study. Body measured: `spindle mount` (the single body inside the spindle-model component; inner component id 41).
- **Type:** body — the spindle candidate the clean sheet will be designed around
- **Role in the design:** its **flange and 8 bore holes are the mounting interface** of the
  spindle mount (Richard, 2026-12-13); every downstream dimension of the clean sheet keys off
  this body and that interface.
- **Measurements:** below
- **Render:** not captured yet — add with the first clean-sheet views
- **Clean-sheet notes:** see end

## Body envelope

| quantity | value |
|---|---|
| bounding box (mm) | x [−185.24, −68.76], y [−140.50, −30.50], z [−193.26, 39.74] |
| extents | 116.48 (x) × 110.00 (y) × 233.00 (z) — long axis **Z** |
| volume | 1,445,951.1 mm³ |

## The interface: flange face + 8 bores

Flange face = the max-X plane **x = −68.76** (a bbox face; normal +X outward). Eight through
bores, all **Ø6.35** (¼″ class), axes parallel to X, entering that face:

| | col 1 (y = −133.0) | col 2 (y = −37.648) |
|---|---|---|
| row 1 | z = −107.452 | z = −107.452 |
| row 2 | z = −72.452 | z = −72.452 |
| row 3 | z = −37.452 | z = −37.452 |
| row 4 | z = −2.452 | z = −2.452 |

- Column spacing Δy = **95.352**; row spacing Δz = **35.000** uniform.
- Pattern centre (y, z) = **(−85.324, −54.952)** — note y-centre sits within 0.33 mm of the
  plate mid-plane y = −85 carried from the reference assembly; treat as coincidence until the
  clean sheet places it deliberately.
- Reported through-state true with depth field 6.35 (mesh/kernel quirk); treat as through unless
  the real spindle drawing says otherwise.
- **No counterbores, no pilot/spigot feature modelled** on these eight: register/centre fit is
  open — decide with the real spindle (pilot diameter and flange OD come from its drawing).

## Second hole group (purpose unstated)

4 × Ø6.35 **blind, 15.0 deep**, axes +Z, entries on plane **z = −153.26**, rectangular pattern
35.686 × 70.000 centred (−114.935, −85.5). Not described by Richard as part of the interface —
recorded so the clean sheet doesn't lose it; likely strap/motor features. Confirm before reuse.

## Clean-sheet notes

- This body and the 8-bore pattern are the root constraint: web height/width, pad faces, and the
  bearing-station freedom ("along-conduit positions scale with the chosen spindle size", see
  [emt-rails-608-bearings](emt-rails-608-bearings.md)) all key off it. Station lower bound:
  bearings cannot sit closer than the spindle body between them.
- The swept-solid tests accumulate objects: brace cap heads, belt run/channel, limit switch at
  the tensioner, and now the spindle envelope itself. One test, all four.
- Fastener classes are **hardware-dictated and serve distinct purposes — do not consolidate**
  (Richard, 2026-12-13): **M3** limit-switch striker screw; **M5** brace bores + tensioner
  hold-down; **¼″ (6.35)** spindle-flange interface bores. The clean sheet inherits all three.
- Flange face OD, flatness and any register step are not resolved by the hole table; capture
  them when the flange is modelled parametrically from the real spindle drawing.

## Provenance

Measured live through the SolidCraft control channel (`inspect.holes`, `inspect.measure`) on the
document then active in the app: **`projects/cnc/spindle mount.sc`, revision 2082, unsaved
changes**. Earlier element docs in this folder were measured against
`lr3-spindle-plate-assembly` (rev 2032-era state); numbers across the two documents are **not**
interchangeable — placements differ (e.g. the pipes here span y −200…+200 at Ø23.5, versus
−285…+115 in the assembly). When moving findings between documents, re-measure, don't copy.