# Design history — LR3 spindle plate

Adapted from the SolidCraft working log (`projects/spindle-plate/NOTES.md`, through 2026-12-12)
for readers of this repo. All measurements are exact as recorded; tool-level ids are omitted.

## Origin

`base-spindle-plate.step` (AP242, written by SolidCraft) is an export of the body named
**Base Spindle Plate** inside `projects/cnc/spindle mount.sc` — verified identical: volume
454,993.20185458637 mm³ and bbox x[−55.124, 27.931] y[−162.500, −7.500] z[−151.641, 38.139]
match the body in that design exactly.

## Review findings

- **Integrity:** single closed manifold solid, 1 shell, 168 faces (122 planar / 38 cylindrical /
  8 B-spline), 422 edges, 272 vertices. No free edges, no import errors/warnings.
- **Shape:** bracket ≈ 83 (X) × 155 (Y) × 190 (Z) mm — bottom foot, slanted web, top flange;
  symmetric about the mid-length plane (y = −85) and about a 10°-tilted mid-plane (z ≈ −57.4).
- **Hole families:** 12 × Ø8.2 slanted (35°/55° axes; 8 through, 4 blind 19.35 deep) with Ø12.2
  sleeve rings; 8 × Ø8.35 along X (Ø10 by the December assembly; reduced to Ø9 on 2026-12-12);
  2 × Ø40.4 and 4 × Ø8.0 along Y; hex pockets + round holes/slots on the head flange.
- **Issues:**
  1. 8 B-spline faces — non-analytic blend surfaces; not editable downstream and fragile as
     face-projection references.
  2. Facetization — 54 planes at 35°/55°, 12 at 10°, 32 chamfer planes: many small coplanar
     facets left by mirror/combine chaining.
  3. Fragile provenance — the body is the product of chained features including mirror/combine
     and face projections; downstream features in `spindle mount.sc` project faces off it and
     were broken (a back-pad sketch with 2 lost projected references).
  4. Placement — body sat at an arbitrary world pose (y −162.5…−7.5, z −151.6…38.1).

## The rebuild

`base-spindle-plate-rebuilt.sc` — new, plate-only, parametric SolidCraft design generated from
the saved feature definitions of the source design, then cleaned in place:

- 33 features in 4 timeline folders: Block & slanted sleeves/holes; Bosses, seat & pockets;
  Tilt & symmetry mirrors; Web, cross holes, pads, back pad.
- Features renamed from opaque codes to functional names (`BlockSlab`, `WebPlate`,
  `CrossHoles`, `Tilt10deg`, `BackPadRecess`, …); body renamed `SpindlePlate`.
- The missing final cut was recovered by re-anchoring its sketch to the world plane read back
  from the kernel (its original plane was anchored to a component body a plate-only design
  doesn't have).

### Verification (rebuilt vs the STEP)

| check | original | rebuilt |
|---|---|---|
| volume mm³ | 454993.201855 | 454993.201873 (Δ 2e-5, kernel noise) |
| faces | 168 | 168 |
| face types | 122 plane / 38 cyl / 8 bspline | identical |
| bbox | x[−55.124, 27.931] y[−162.5, −7.5] z[−151.641, 38.139] | identical |
| hole table | 20 holes, 5 groups | identical |

Caveats kept from the rebuild: projected sketch links are **driving constraints** (they place
sleeve rings, web wires and pad profiles — deleting them silently misplaces geometry);
parameters still carry the legacy `dNN` names; the 8 B-spline blends are reproduced 1:1; the
body keeps the original world placement so it matches the STEP face-for-face.

## Feature history

### 2026-12-11

- **WebFacePad — +10 mm on the selected web face.** The 10°-tilted outer web face (created by
  `WebPlate`) extruded outward 10 mm, keeping the slanted bores that cross it on their original
  axes. Volume 454,993 → 714,576 mm³ (+259,585); bbox x-min −64.278 (was −55.124).
  `SlantThroughReopenA/B`: the pad plugs bores crossing it at ~45°, so shallow slant cuts
  (−20 mm; the sign matters — +20 misses the material) re-open them along their original axes,
  cutting only the pad layer. Side effect: 2 of the 4 originally-blind Ø8.2 bores then read
  through (depth 25.76) — the oblique re-open connected them.
- **NutPullThroughA/B — the two blind bores pulled through.** Now through-holes on their
  original slant axes. Cut as **16-gon prisms** (16 sides, inscribed r 4.05) on planes normal to
  each bore family, started 2 mm outboard of the pad face — prisms, not cylinders, because the
  kernel's booleans fail on cuts whose lateral face is coaxial/tangent with an existing Ø8.2
  void wall; a slightly inscribed prism avoids tangency. Cost: the newly cut band is ~Ø7.9–8.1
  instead of exactly 8.2 where it crosses previously-solid material (clearance side). Result:
  all 12 slanted bores through (8 through sleeve walls at 1.75 + 4 pad-layer at 25.76), axes
  unchanged; volume 714,461.6 mm³.
- **8 × 608 bearings seated on the ring bosses.** Built-in ISO 15 envelope (bore 8 / OD 22 /
  wd 7), one per rim point on the 8 exposed Ø12.2 sleeve-ring bosses (4 top + 4 bottom on the
  two main slanted web faces). Excluded: 2 rings buried under `WebFacePad` and the 2 rings on
  the foot slant at z ≈ −124.7. Bearings seat ON the boss faces (Ø22 overhangs the Ø12.2 ring);
  no Ø22 seat pocket cut. A McMaster STEP (57155K513) was downloaded and import-verified but
  **not used** — decision of 2026-12-11.
- **2 × 400 mm EMT rails (Ø23.5), tangent to the 608s.** Solid Ø23.5 × 400 rods along Y,
  y −285…+115 (122.5 mm overhang each end), grounded. Top rail axis through (x=0, z=0) in XZ;
  bottom rail through (−20.23, −114.73). Each axis sits 3.75 mm outboard of its two seat-face
  planes and is exactly tangent (axis distance 22.75 = 11 + 11.75) to all four bearing ODs on
  that face — deviation 0.00 mm, verified numerically before placement. Consequence: each tube
  is buried 8 mm under its face plane — the groove decision is open (mill a Ø23.5 seat along
  the rail path, or leave as-is). A Y-parallel rail tangent to BOTH tracks exactly was proven
  to force that 3.75 mm height (offset-line intersection); free-direction rails either
  interfere (top: −2.0/−2.7 mm on two bearings) or leave ~8 mm gaps, so the face-hugging
  tangent pair is the only perfect-tangency solution.

### 2026-12-12

- **WebFacePad2 — selected web face +6 mm (assembly level).** The selected face was the outer
  face of `WebFacePad` (verified two ways: its plane sits exactly 10 mm outboard of the web
  sketch's plane with the same normal (−0.9848, 0, 0.1736); area 27,005.34 mm²). Face extrude,
  join, 6 mm outward. Volume 683,702.03 → 845,734.05 mm³ (+162,032.02 = 27,005.34 × 6 exactly
  → solid prism, zero cavity overlap); bbox x-min −64.972 → −70.881 (−6·cos10° ✓), z-max 39.875
  → 40.917 (+6·sin10° ✓); pad face moved exactly 6·n̂ (d 39.52 → 45.52); all 26 holes unchanged
  (the pad face is entirely solid — no bore exits).
  Context: the assembly's `SpindlePlate` body already differed from the plate file by two
  assembly-level cuts — a 20 mm pocket from the y=−7.5 end face and 2 × Ø2.7 × 6.5 traps at
  y≈−14.8 — so the +6 mm went in at the assembly level. (A later correction established there
  is **no sync backlog**: assembly `SpindlePlate` = plate-file body + assembly-level features.)
- **8 × hex nut insets (11.2 AF × 6 deep) on the Ø10 cross-hole mouths.** 11.2 = across-flats
  (stated assumption; it's the `hexAF` parameter, with `hexDepth` = 6 mm — all 8 pockets
  follow). Each pocket: sketch on a plane ⊥ X at the mouth, circumscribed 6-gon, extrude cut
  into the material; hex centres on the hole axes. The 8 mouths sat at sketch planes x = −40.20
  (×2, on the Ø40.4 Y-cyl wall), −32.32 (×2, tilted plane), −32.23 (inner-web/spline wall),
  −40.09 (pocket cut face), −20.26 (×2, end region). Volume 845,734.05 → 844,376.71
  (−1,357.34; the pilot pocket alone removed exactly −180.51 = hex ring (108.63−78.54)×6);
  all 8 pocket floors found as planar ±X faces at plane−6 with area exactly 30.09 mm²
  (⇒ AF = 11.2 back-computed ✓); all 8 Ø10 holes still through.
- **Hex insets extended over the top of the mouths.** The first build started each pocket at
  the mouth's **mean** x, leaving a lip of face material at the top of the tilted mouths. Fix:
  each sketch plane moved to the mouth's **max x** (outermost point of the mouth circle):
  −40.20→−40.18 (×2) · −32.32→−31.87 (×2) · −32.23→−31.79 · −40.09→−39.87 · −20.26→−20.11
  (×2); `hexDepth` unchanged. The whole mouth circle is now inside the hex counterbore. Depth
  reference: exactly **6 mm at the top of each mouth**; on tilted mouths it tapers to ~5.1–5.9
  mm at the lower azimuth (the floor is one flat plane — inherent to a slanted face). Volume
  844,376.71 → 844,417.45 (net +40.7: floors moved outboard while the top lips were removed).
  Residual: a ~0.1 mm face sliver can remain at the very top rim — below practical relevance.
- **Cross-holes Ø10 → Ø9 (edit-in-place).** The 8 X-direction cross holes live in the plate
  design: sketch `CrossHoleProfile` — 8 circles r=5.0 at (y,z) = (−37.65/−133 × −8.45/−43.45/
  −78.45/−113.45), cut through-all. Radii set to 4.5 via edit-in-place on the plate component,
  plate file saved (Ø9). Plate volume 704,999.95 → 707,205.87 mm³ (+2,205.9 =
  8·π·(5²−4.5²)·L ✓); 244 faces, closed. Assembly after reload: 844,417.45 → 846,700.56 mm³
  (+2,283 — the ~77 beyond the plate delta is the hole shrink inside assembly-only material);
  hex-pocket floors now 45.02 mm² (hex 11.2 − Ø9 ring ✓); the pad-face exit arcs shrank to Ø9
  automatically. Undoing this would mean re-editing the profile radii (or the file's .bak).

## Current state

- Plate file `base-spindle-plate-rebuilt.sc`: **saved** (Ø9 cross-holes).
- Assembly `lr3-spindle-plate-assembly.sc`: **dirty/unsaved** in the app (WebFacePad2 + hex
  insets + the Ø9 reload). Volume 846,700.56 mm³.
- Hole inventory: 26 holes = 8×Ø9 (X cross-holes) + 12×Ø8.2 (slanted, all through) + 4×Ø5.2 +
  2×Ø2.7 (the trap pair).
- Assembly `SpindlePlate` = plate-file body + assembly-level features (WebFacePad2, the 8 hex
  insets, the 20 mm pocket + Ø2.7 trap cuts).

## Backlog / caveats

- The bore-reopen cuts (`SlantThroughReopenA/B`, `NutPullThroughA/B`) sit on **fixed world
  planes** sized for the 10 mm pad ("2 mm outboard of the pad face"). If `WebFacePad` is ever
  deepened inside the plate design, those planes/cut depths must be reworked and the hole
  inspection re-run — a deeper pad can strangle the bores at its new outer face.
- The 8 B-spline blend faces reproduce the original 1:1; replacing them with analytic fillets
  is future cleanup.
- Parameters still carry legacy `dNN` names (referenced by sketch dimensions and feature
  extents); renaming is a cosmetic pass with references following.
- `Extrude2` island warning is pre-existing.
- EMT rail groove decision open (mill a Ø23.5 seat along the rail path vs leave buried 8 mm).
- Regenerate the rebuild: `python3 build_rebuild.py <spindle-mount-document.json> /tmp/build.json`
  then `solidcraft-cli run /tmp/build.json`; the source `document.json` can be re-extracted from
  any `.sc` with `unzip -p "spindle mount.sc" document.json`.