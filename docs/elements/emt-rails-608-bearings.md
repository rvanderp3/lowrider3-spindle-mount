# EMT rails & 608 bearings — the spindle glide system

- **Documented:** 2026-12-13
- **Source:** lr3-spindle-plate-assembly (SolidCraft), selection of 2026-12-13 (both EMT rail cylinder faces), plus full-set measurement of the 8 bearing seats
- **Type:** body set — 2 rail bodies + 8 bearing occurrences, one glide mechanism
- **Geometry:** see Measurements below; all values measured live, not from the working log
- **Measurements:** table below
- **Role in the design:** the motion system — the plate rides on the bearings, the bearing ODs roll on the rails, the whole carriage translates along Y
- **Render:** whole assembly (live app render): ![EMT rails and 608 bearings on the spindle plate](../../assets/renders/emt-rails-608-bearings.png) · top bearing group: ![top bearings on the top rail](../../assets/renders/emt-rails-608-bearings-top.png) · bottom bearing group: ![bottom bearings on the bottom rail](../../assets/renders/emt-rails-608-bearings-bottom.png)
- **Clean-sheet notes:** see end

## What was measured

Two Ø23.5 rails and eight 608 bearings, measured from the live app (control channel,
revision 2032, scene_generation 2032) on 2026-12-13 via `selection.get`, `joint.list`,
`inspect.measure`, `inspect.clearance`, and a `render.start` job. The design was **dirty/unsaved**
in the app at measurement time — these numbers describe the live state, which is ahead of the
on-disk file.

Render provenance: the wide view is a live `render.start` job (scene_generation 2032). The two
close-ups are headless `solidcraft-cli snapshot --camera` jobs from the on-disk design — the
live app's render pipeline captures the viewport camera and `render.camera.set` registered no
override (three param shapes probed), so the close-ups were rendered headlessly instead. The
on-disk file was first verified to carry the same element geometry as live revision 2032: all
eight seat translations, the eight `Bearing 608 seat` joints, both rail bodies, and the latest
timeline feature (`OffsetFace6`) are all present in its `document.json`.

## The rails

| | EMT rail top | EMT rail bottom |
|---|---|---|
| axis direction | Y | Y |
| axis position (x, z) | (0.0, 0.0) — on the y-axis, **in the xy plane** | (−20.23, −114.73) |
| diameter (measured) | **Ø23.5** (r 11.75) | **Ø23.5** (r 11.75) |
| length / span | 400 mm, y −285 … +115 | 400 mm, y −285 … +115 |
| mid-span y | −85.0 (= plate mid-plane) | −85.0 |
| volume | 173,494.454 mm³ (= π·11.75²·400 exactly — solid rod) | 173,494.454 mm³ |
| placement | grounded | grounded |

**Correction (Richard, 2026-12-13):** the design's **Ø23.5 is wrong — the real conduit is
Ø23.4** (r 11.7). The table above records what the design measures, not what is correct; the
clean sheet models 23.4. Consistent with the design's own "Brace 23p4" component naming.
Consequence for tangency: see Clean-sheet notes (22.70 vs the 22.75 the current seat set is
built to).

**Rail-to-rail:** axis-to-axis distance **116.4999 mm** (≈ 116.50); the line joining the two axes
is tilted **10.0000° from vertical** (the z axis), and is **exactly perpendicular** to the
web-face normal (−cos10°, 0, sin10°) — dot product 0.000000. Both rails run parallel to Y with
the same span, so the carriage plane containing both axes is the y-z plane rotated exactly 10°
about Y.

## The bearings

Eight 608s (bore 8 / OD 22 / width 7), steel model: 2,221.420 mm³ and 17.438 g each, 16 faces
(6 plane / 6 cylinder / 4 cone). Each is held by one rigid `Bearing 608 seat` joint (ids 15–22)
to the plate occurrence; the seat origin sits on the bearing's seat face — the center of mass is
exactly 3.5000 mm (= half the width) from the seat origin along the bearing axis, for all eight.

| bearing | seat | center (x, y, z) | axis (x, z) | axis angle | rolls on |
|---|---|---|---|---|---|
| 608:1 | 15 | (−16.1207, −146.0, 16.4848) | (0.8192, 0.5736) | +35.00° | top |
| 608:2 | 16 | (−16.1207, −24.0, 16.4848) | (0.8192, 0.5736) | +35.00° | top |
| 608:3 | 17 | (16.4848, −63.0, 16.1207) | (0.5736, −0.8192) | −55.00° | top |
| 608:4 | 18 | (16.4848, −107.0, 16.1207) | (0.5736, −0.8192) | −55.00° | top |
| 608:5 | 19 | (−36.7148, −146.0, −130.8508) | (−0.5736, 0.8192) | −55.00° (line) | bottom |
| 608:6 | 20 | (−10.2530, −107.0, −135.5167) | (0.8192, 0.5736) | +35.00° | bottom |
| 608:7 | 21 | (−10.2530, −63.0, −135.5167) | (0.8192, 0.5736) | +35.00° | bottom |
| 608:8 | 22 | (−36.7148, −24.0, −130.8508) | (−0.5736, 0.8192) | −55.00° (line) | bottom |

**Positions relative to each other:**

- **Y stations:** −146, −107, −63, −24 — i.e. y = −85 ∓ 61 and −85 ∓ 22: symmetric about the
  plate mid-plane y = −85; gaps between stations 39 / 44 / 39 mm. Along-conduit positions are
  **not critical** and will change with spindle size (Richard, 2026-12-13) — recorded here as
  the current design's values, not as a preservation item.
- **Axis families:** four bearings on +35° axes (608:1, 2, 6, 7), four on −55° axes
  (608:3, 4, 5, 8) — the plate's two slanted Ø8.2 bore families. The families **swap between the
  two rails**: outer stations (−146, −24) carry +35° on the top rail and −55° on the bottom;
  inner stations (−107, −63) the reverse — the mirror symmetry of the two web faces.
- **Bearing-to-rail:** every bearing center sits **22.7500–22.7501 mm** from its own rail axis —
  the exact tangency sum r_bearing + r_rail = 11 + 11.75 = **22.75** (deviation ≤ 0.1 µm).
  Kernel clearance check (`inspect.clearance`, 8 pairs): all eight within **0.0039–0.0040 mm**
  of their rail, **zero overlaps** — the bearing ODs touch the rail ODs: that is the rolling
  contact the spindle glides on. Example contact point (608:1): (−6.491, −146.0, 9.799).

**Positions relative to the planes:**

- The **top rail axis lies in the xy plane** (z = 0, on the y-axis); the bottom rail axis is
  114.73 mm below it.
- The **web-face normal** recorded for the plate's tilted face is (−cos10°, 0, sin10°) —
  **10.00° from the xy plane**. The rail-to-rail line is exactly perpendicular to it, and the
  rail-to-rail line is exactly 10.0000° from vertical: the carriage's 10° tilt family is exact
  in three independent directions.
- **Stated design fact (Richard, 2026-12-13): the spindle sits at a 10° angle to the xy plane.**
  The design carries no spindle body, so this is recorded as given; it is consistent with a
  spindle mounted perpendicular to the tilted web face (whose normal is exactly 10.00° from the
  xy plane).
- The eight seat origins are **not coplanar** in a web-parallel plane: projected on the web-face
  normal they sit at +18.7383 (608:1, 2), −13.4350 (608:3, 4, 6, 7) and +13.4350 (608:5, 8) —
  the ±13.435 set is symmetric about the plane through the top rail axis perpendicular to the
  web normal. Two boss families on the two web faces, as expected.

## Bearing positions relative to the conduits — preserve in next design

Recorded at Richard's instruction 2026-12-13: these positions must survive into the clean
sheet. Expressed relative to each conduit axis so they stay valid when the modeled Ø23.5 is
corrected to the real Ø23.4 conduit.

The y column records the current design only — along-conduit positions are outside the
preservation set (rule below).

| bearing | conduit | y (offset from mid −85) | axis family | skew axis-dist now | radial dist | unit dir, conduit axis → center (x, z) |
|---|---|---|---|---|---|---|
| 608:1 | top | −146 (−61) | +35° | 22.7500 | 23.0570 | (−0.69917, +0.71496) |
| 608:2 | top | −24 (+61) | +35° | 22.7500 | 23.0570 | (−0.69917, +0.71496) |
| 608:3 | top | −63 (+22) | −55° | 22.7500 | 23.0570 | (+0.71496, +0.69917) |
| 608:4 | top | −107 (−22) | −55° | 22.7500 | 23.0570 | (+0.71496, +0.69917) |
| 608:5 | bottom | −146 (−61) | −55° | 22.7501 | 23.0571 | (−0.71496, −0.69917) |
| 608:6 | bottom | −107 (−22) | +35° | 22.7501 | 23.0571 | (+0.43271, −0.90153) |
| 608:7 | bottom | −63 (+22) | +35° | 22.7501 | 23.0571 | (+0.43271, −0.90153) |
| 608:8 | bottom | −24 (+61) | −55° | 22.7501 | 23.0571 | (−0.71496, −0.69917) |

Observations that make the set compressible:

- **One construction rule:** all eight radial distances are identical (23.057 mm), and all eight
  skew distances equal 11 + 11.75 — every seat is derived the same way from its conduit axis.
- The direction vectors take only three distinct values across the four station/rail groups;
  families follow the plate's bore families (outer-top & inner-bottom at +35°, the rest −55°).

**Preservation rule for the clean sheet** (as refined by Richard, 2026-12-13):

- *Preserve — transverse seating:* skew axis distance = r_bearing + r_conduit = 11 + **11.7** =
  **22.70** for the Ø23.4 conduit (was 22.75 at Ø23.5); each group's direction quadrant;
  identical radial offset across all seats (one construction rule). Axis family per station/
rail is re-derived with the plate web, since the bores cut through it.
- *Free — along-conduit positions:* y-stations and their gaps (now mid ∓61 / ∓22, gaps 39/44/39)
  are **not critical** and scale with the chosen spindle size. The table's y column and the
  symmetry statement above describe the current spindle envelope only; the spindle candidate is
  now recorded in [spindle-model-interface](spindle-model-interface.md).
- Re-derive the center placements along each seat's common-perpendicular direction — do **not**
  copy the world coordinates above; they belong to the Ø23.5 model and will shift ≈0.05 mm
  inward per side once corrected. That shift is expected geometry, not drift. Verify the rebuilt
  seating with the kernel contact/clearance check (model-diameter contact read 0.0039–0.0040 mm,
  zero overlaps), and re-check station spacing against the new spindle envelope when known.

## Role in the design

The rails are grounded (fixed to the machine side); the plate + spindle carriage hangs on the
eight bearings seated on the Ø12.2 boss rims of the two slanted web faces; the bearing ODs roll
on the rail ODs. Translation is free along Y — that is the glide. Everything else about the
carriage (the 10° tilt, the ±35/55° seat axes, the four symmetric stations) is inherited from
the plate's web geometry.

## Clean-sheet notes

- **Conduit diameter resolved: Ø23.4 (Richard, 2026-12-13).** The design's Ø23.5 rails are a
  modeling error. Consequence: the tangent axis distance is 11 + 11.7 = **22.70**, not the
  **22.75** the current seat set is built to — the eight seats as measured sit 0.05 mm off
  tangency against a real 23.4 tube. The clean sheet re-derives the rail axis positions for
  r 11.7 with the same construction (a Y-parallel rail tangent to both tracks forces the
  recorded 3.75 mm seat offset — offset-line intersection, 2026-12-11); do not reuse the 22.75
  placements. The reference assembly is left as-is (documented error); correcting it in place
  would need the seats re-derived with it, not just the diameter.
- **The model's rails are solid rods** (volume = full cylinder, placeholder material 1.29 g/cm³).
  Real EMT is hollow tube — mass, stiffness and the groove/clamp decision all change with the
  real section.
- **Tangency is exact by construction** (22.75 = 11 + 11.75). Keep the rail-axis placement
  parametric: a Y-parallel rail tangent to both bearing tracks was proven to force the recorded
  3.75 mm seat offset (offset-line intersection, 2026-12-11) — re-derive, don't hard-code.
  Bearing-vs-conduit positions to preserve: see the preservation table in "Bearing positions
  relative to the conduits" above.
- **The 10° is a defining dimension** of this mechanism (three exact directions above). Carry it
  into the clean sheet as a parameter, and keep the spindle's 10°-to-xy attitude tied to it.
- **Carry the seat set as a set:** two slanted bore families (±35/55°), four y-stations symmetric
  about the plate mid-plane with 39/44/39 gaps, seat faces 3.5 mm off the joint origins. Changing
  one changes the plate's web.
- The groove decision (mill a Ø-seat along the rail path vs leave the tube proud) is still open
  from 2026-12-11 and now interacts with the 23.4/23.5 question.
- Brace support and the machine-side hardware are documented separately: see
  [reference-hardware-and-braces](reference-hardware-and-braces.md) — the spindle mount travels
  over the braces, and the rail ends are datums against the XZ plates.