# Reference hardware & braces — machine-side placement constraints

- **Documented:** 2026-12-13
- **Source:** lr3-spindle-plate-assembly (SolidCraft), measured live 2026-12-13 (`inspect.measure`); placement intent stated by Richard, 2026-12-13
- **Type:** body set — six mesh-imported reference bodies (2 brace occurrences, 2 XZ plates, X drive mount, X tensioner)
- **Geometry / Measurements:** tables below; all values measured, none paraphrased
- **Role in the design:** machine-side reference — where the real machine's end plates, drive and tensioner sit relative to the glide system; the spindle mount must fit and travel inside this envelope
- **Render:** whole scene: ![reference hardware and braces around the glide system](../../assets/renders/reference-hardware-and-braces.png) · near-end brace cluster: ![brace and XZ plate at the near rail end](../../assets/renders/reference-brace-end.png) · recess target face and tensioner zone: ![plate end face facing the tensioner station](../../assets/renders/tensioner-recess-target.png)
- **Clean-sheet notes:** see end

## What was measured

All six are **mesh imports** — reference placeholders with no parametric features and no mass
intent; volumes and face counts are recorded for reference only. Measured live on 2026-12-13 via
the control channel (`inspect.measure`, world placement). Stated with the selection: the XZ
plates, tensioner and X motor mount are **placed for reference and their placement is critical
to the spindle mount design**; the model carries **two braces**, but a real build will have
**multiple braces**, and **the spindle mount travels over them**.

| part | occ | world bbox (mm) | volume mm³ | faces | occurrence translation |
|---|---|---|---|---|---|
| Brace 23p4 (near) | 1 of 2 | x −38.069…+88.133, y −285.000…−269.800, z −122.721…+7.965 | 64,455.206 | 4448 | (125.032, −285.0, −157.378) |
| Brace 23p4 (far) | 2 of 2 | x −38.069…+88.133, y +99.800…+115.000, z −122.721…+7.965 | 64,455.206 | 4448 | (125.032, +99.8, −157.378) |
| XZ Plate Right | 1 | x −113.880…+37.447, y −343.787…−285.020, z −136.847…−10.920 | 154,951.382 | 6166 | (−0.088, +3.269, −0.420) |
| XZ Plate Left | 1 | x −112.588…+38.432, y +114.996…+173.296, z −138.357…−11.659 | 153,990.590 | 6248 | (−0.263, +0.300, +0.027) |
| X Drive Mount | 1 | x −83.192…−23.242, y −208.661…−165.298, z −71.903…−10.687 | 40,305.370 | 6144 | identity |
| X Tensioner | 1 | x −40.230…−24.238, y +64.330…+127.830, z −60.288…−28.489 | 14,968.341 | 1157 | identity |

## Position relative to the glide system

- **The XZ plates cap the rail ends flush.** Right plate's y-max −285.020 meets the rail start
  −285.000 (gap 0.020 mm); Left plate's y-min +114.996 meets the rail end +115.000 (flush within
  0.004 mm). **Rail length = distance between the plate faces = 400 mm** — the plates are the
  travel-limit datums.
- **Braces sit in 15.2 mm bands at the two rail ends** (near brace flush with the rail start,
  far brace flush with the rail end), spanning x −38.069…+88.133 and z −122.721…+7.965 — they
  straddle both rail lines in x/z. Cradle/saddle shape is not resolvable from the bbox; the
  braces hold the conduits at their ends in this model.
- **X Drive Mount** is a mid-travel station on the −x side: y −208.661…−165.298,
  x −83.192…−23.242, z −71.903…−10.687.
- **X Tensioner** is a far-end station on the same −x side: y +64.330…+127.830 (straddling the
  rail end +115), x −40.230…−24.238, z −60.288…−28.489.
- **Swept-envelope fact (the constraint):** the carriage (plate + bearings, currently at
  y ≈ −162.5…−7.5) translates the full rail length, so its swept y-band covers **both brace
  bands and both the drive-mount and tensioner y-bands**. In x/z the carriage sweep spans
  ≈ −70.9…+27.9 and ≈ −151…+41, which **overlaps all four placeholders' bboxes**. Bbox overlap
  is not solid collision — the mesh shapes may pocket or clear around the carriage — but this
  overlap region is exactly the constraint surface the clean sheet must resolve.

## Tensioner recess intent (selection 2026-12-13)

Richard selected the plate's **+Y end face** (`F3:link:514ac51dde9a1104`; plane y = −7.500,
normal (0, 1, 0); remaining area 5,441.51 mm², perimeter 655.92 mm) and stated the intent:
**the X tensioner should fit into a recess in the spindle mount, which maximizes X travel.**
The selection marks the target face; a tensioner-sized recess is **not yet modeled**.

Already on that face (related cuts, measured):

- `Extrude3` — 20.00 mm pocket cut from this face (sketch 71, loop l6/l12/l10/l25/l24);
  opening ≈ x −43.1…−28.8 × z −102.6…−55.2 (≈ 14.3 × 47.4).
- `Extrude4` — on the pocket's side wall: 2 × Ø2.7 × 6.5 traps plus a Ø10 circle (sketch 73, on
  a plane tilted 5.0°, y_dir (0.0872, 0, 0.9962)); trap centres world (−41.79, −14.80, −60.44)
  and (−42.62, −14.80, −69.91); Ø10 centre (−42.20, −21.58, −65.18).

Sizing facts for the recess:

- Tensioner engagement section (from its bbox): **16.008 (x) × 31.799 (z)**, body 63.500 long
  along y. The existing pocket (≈ 14.3 × 47.4) is narrower in x and taller in z than the
  tensioner section — it cannot swallow it as modeled.
- Travel arithmetic (bbox-level): the carriage's leading edge (plate face at y = −7.5 at t = 0)
  meets the tensioner front face (+64.33) at travel **+71.83**; the geometric stop is the XZ
  Left plate face at **+122.50**. A recess that swallows the tensioner's protrusion extends
  forward travel by up to **≈ +50.7 mm** — that is what the recess buys.
- Rearward, the drive-mount band (y −208.66…−165.30) already sits only ≈ 2.8 mm behind the
  carriage's rear face at t = 0 (bbox-level): the back end of the travel window is a separate
  question — clear or recess that side too, or accept the limit.

Caveats: bbox-level arithmetic, not swept-solid clearance; recess profile and depth are TBD from
the real tensioner geometry (its protrusion toward −y and mounting plane are unknown from the
mesh placeholder).

## Brace bores & M5 cap-head clearance (selection 2026-12-13)

Richard selected four mesh vertices on the circumference of a bore in the **far brace**
(occurrence path [36], body `Brace 23p4`) and stated: **an M5 cap head bolt runs through the
bore**, so **there must be clearance between those cap heads and the back of the spindle
mount**. He also stated: **there are two such bores per brace** (the near brace carries the
same pair — both occurrences share one mesh body).

Measured / derived:

- The four selected vertices sit on the far brace at region centroid ≈ (−25.96, +107.51,
  −89.08), point-cloud extent ≤ 5.20 mm — matching the resolved bore wall, head seat around it.
- **Bore diameter resolved: Ø5.2** (Richard, 2026-12-13). Consistent with the selection: vertex
  radii about the region centroid average Ø5.20 (the ±0.11 mm scatter is chamfer/countersink
  ring or tessellation noise, not wall error). On an M5 bolt that is 0.2 mm diametral clearance
  — tighter than ISO 273 close fit (Ø5.3); recorded as given. What the four vertices do *not*
  resolve is the mouth faces (which planes the bores open on, chamfer rings included) — those
  stay deferred to the clean sheet (real brace drawing, or a cleaner edge re-selection).
- Bolt/head envelope, ISO 4762 M5 socket head cap screw: **head Ø8.5 × 5.0 high** (+ Ø10 × 1.0
  washer if fitted). Two heads per brace ⇒ two protruding envelopes per brace position.
- Which side the heads sit on is given: the side facing the spindle mount back (that is the
  clearance requirement). Head tops protrude into the carriage's swept envelope — the brace
  bands lie inside that swept y-band (see Position relative to the glide system).
- Context distance at the current pose: plate ↔ either brace = **107.32 / 107.31 mm**
  (`inspect.clearance`, zero overlaps). All of the clearance action therefore happens *during
  travel*, when the carriage passes over a brace — exactly the case a static check misses.

Constraint for the clean sheet: across the full travel range, every cap-head envelope (two per
brace, plus washers if used) clears the spindle mount back by ≥ the chosen margin; verify with
the swept-solid test already required for the placeholders, once the brace cradles and the
tensioner recess exist. Bore count/diameter per brace: two at Ø5.2, symmetric as modeled —
record their axes and mouth faces when the clean sheet models the braces parametrically.

## GT2 belt run & idler bosses (selection 2026-12-13)

Richard selected bosses on the **X Drive Mount** and stated the mechanism: the selected features
are **bosses for 10 mm GT2 idler pulleys**; a **10 mm GT2 belt runs along the back of the
spindle mount and through those pulleys to a stepper motor**.

Measured from the selection (mesh facets, not resolved cylinders):

- Four planar facets on two orientations. Orientations A: normal (0.1726, −0.0227, 0.9847) —
  **10.0° from +Z**; areas 14.80 and 12.82 mm². B: normal (0.1836, −0.0028, 0.9830) — **10.6°
  from +Z**; areas 5.13 and 10.71 mm². The ~10° tilt matches the design's 10° web family — the
  boss seats/reliefs are oriented to it.
- One edge at (−32.590, −178.519, −51.369), inside the drive-mount bbox
  (x −83.192…−23.242, y −208.661…−165.298, z −71.903…−10.687).
- The X Drive Mount is a mesh import: these facets are tessellation patches, **not** the boss
  cylinders. Boss axes, ODs and seat depths are deferred to the clean sheet, modeled from the
  selected idler hardware (10 mm GT2 class); do not infer them from the facet normals.

Constraint for the clean sheet — the belt loop is **one closed system**: stepper → idler bosses
on the drive mount → belt run along the moving mount's back → back to the drive end. Three
documented facts bind it:

1. The run lives on the **mount back**, the same region where the brace cap heads protrude into
   the swept band — belt channel and head clearances share one face; solve together.
2. The mount **travels** (full rail length) while the drive mount is fixed, so the belt loop must
   absorb the travel — that is the job of the take-up at the far end (the tensioner whose recess
   in the mount the last selection described).
3. The 10 mm-wide belt needs a guided channel or guard along the mount back across the whole
   sweep, not just at the idlers.

Verify in the clean sheet with the swept-solid test plus a belt-path check at both travel
extremes (slack side vs tension side).

**Attachment end (selection 2026-12-13, on X Tensioner):** four line edges form a closed
rectangular outline **2.20 × 11.95 mm** on the tensioner's front-face plane **y = +64.3297**
(its bbox y-min, facing −y toward the approaching mount), centred ≈ (−29.34, +64.33, −45.47):
this is where **the belt attaches for tensioning** — the belt end lands in this feature and the
take-up acts along it. Two consequences recorded:

- The same face is the one the carriage leading edge meets at travel **+71.83** (Tensioner
  recess intent above): the recess must let the mount pass this face — belt included — while
  leaving the attachment accessible for belt setup.
**Anchor end & actuation (selection 2026-12-13, on XZ Plate Right):** four line edges form a
closed rectangular outline **2.85 × 11.0 mm** in the plate's inner-face region (edges at
y ≈ −285.51…−285.53, centred ≈ (−29.6, −285.5, −44.4)); the belt is **pulled through this slot
and clamped** — the fixed anchor end of the run. (The mouth sits ≈ 0.5 mm inside the plate's
inner bbox face — mesh faceting or a recessed mouth; exact mouth face deferred.)

Actuation, as stated by Richard 2026-12-13 (supersedes the earlier deferral):

- The modeled tensioner position is **as far left as it can go** — an adjustment extreme, not
  the working midpoint.
- In practice the tensioner is **offset from the XZ plate and held with an M5 cap head bolt**;
  **tightening the bolt pulls the tensioner, and that is what tensions the belt**.
- Consequence for the clean sheet: model the tensioner across its adjustment range, not at the
  modeled extreme; check belt path, sweep clearances and the mount-back channel at both range
  ends; keep the M5 bolt head (Ø8.5 × 5.0 envelope, fourth M5 head in this mechanism) reachable
  for setup. Fastener classes here are hardware-dictated with distinct purposes — M5 brace
  bores + hold-down, M3 switch striker, ¼″ spindle flange (see
  [spindle-model-interface](spindle-model-interface.md)) — and are not consolidated.

Loop ends, fully anchored: **clamp end** = XZ Plate Right belt slot (2.85 × 11.0); **take-up
end** = belt attachment rect on the tensioner front face (2.20 × 11.95), displaced by the M5
bolt pull; the run itself: stepper → idler bosses (drive mount) → along the mount back → through
the pulleys.

## Limit-switch target at the M3 bore (selection 2026-12-13)

Selection: one face on the X Tensioner (`F67:mesh:…:face:1828`) — plane **y = +108.330**,
normal (0, −1, 0); area 46.92 mm², outer perimeter 30.19 mm, **inner perimeter 10.046 mm ⇒
bore Ø3.198 ≈ 3.2**: the selected face carries the **M3 / Ø3.2 bore** as its inner wire.
Face anchor point (−33.63, +108.33, −57.89); bore axis parallel to Y. Depth / through-state /
exact centre are mesh-unresolved — deferred to modeling.

Stated by Richard: an **M3 screw** sits in that bore and the **limit switch actuates against
that M3** — the screw is the striker for the switch's plunger/lever.

Consequences recorded:

- The switch body plus actuator stroke live inside the tensioner envelope: they consume the
  **recess volume budget** (the recess must clear switch + actuator travel *and* the tensioner's
  adjustment stroke).
- Trip point depends on which member is fixed during travel versus adjustment — left open,
  both readings consistent with what's modeled so far; resolve when the switch hardware is picked.
- Fastener class extends: **M3 joins M5** (brace bores, tensioner hold-down bolt).
- Geometry context: this face sits 44.00 mm behind the belt-attachment face (y 108.330 vs
  64.330) on the same −Y-facing side — switch and belt attachments share a hemisphere of the
  tensioner; keep their envelopes apart in the clean sheet.
- Sweep test: the switch envelope joins the brace cap heads as another object inside the
  carriage's swept band at the tensioner end.

**Limit-switch mounting pattern (selection 2026-12-13):** three sketch circles of Sketch6
(id 73; the Extrude4 lineage that cuts the two small ones −6.50 mm into the plate pocket wall):

| circle | dia | center (x, y, z) |
|---|---|---|
| c1 | 2.7 | (−41.790, −14.800, −60.444) |
| c2 | 2.7 | (−42.618, −14.800, −69.908) |
| c3 | 10.0 | (−42.204, −21.576, −65.176) |

All axes (0.99619, 0, −0.08716) — 5.0° off +X toward −Z. c1–c2 spacing **9.50**; c3 sits at
their x/z midpoint but **6.78 mm away in y** — not coplanar with the screw pair: read as an
access/actuator window at a different depth than the screw holes, consistent with a switch body
behind the screw face and its actuator crossing the window. Confirm against the chosen switch.

**Stated purpose (Richard): these bores mount the limit switch.** Note the size variance he
carries: his message says **2.5 mm bores**; the model measures **Ø2.7** (and a Ø10 window).
Recorded both; which governs is open until the switch hardware is picked (2.5 is the M3 tapping
drill; 2.7 sits between tapping and clearance).

This pattern is distinct from the tensioner's Ø3.2 / M3 striker bore above — two switch-related
feature families, both recorded; do not merge them when modeling.

## Role in the design

This is the machine-side interface record: the fixed hardware the moving spindle mount lives
between. Everything the mount does — travel limits, brace spacing, clearances at the drive and
tensioner — is bounded by these placements, which is why Richard calls them critical.

## Clean-sheet notes

- **Model the braces parametrically, plural.** The two in the file are end placeholders; a real
  build has several along the conduit run. Count and spacing come from the real build — record
  them when known. Each brace carries **two M5 cap-head bores**; their head envelopes are part
  of the swept-clearance problem (see Brace bores & M5 cap-head clearance). Cradle geometry derives from the Ø23.4 tube (see
  [emt-rails-608-bearings](emt-rails-608-bearings.md)) **and** the carriage swept solid at once.
- **Verify clearance with a true sweep test**, mesh-vs-swept-solid, not bbox reasoning: the
  carriage sweep overlaps all four placeholder bboxes today; the clean sheet must show either
  cleared pockets or travel limits that stop short.
- **Keep the rail-end datum:** 400 mm rail = XZ-plate face to XZ-plate face, flush butt contact,
  unless the redesign deliberately changes it.
- **Tensioner: resolved as recess-in-mount** (Richard, 2026-12-13) — model the recess on the
  plate's +Y end face, section ≥ 16.0 × 31.8, depth ≥ the tensioner's protrusion toward −y;
  verify with the swept-solid test that the carriage clears the tensioner over full travel
  (expected gain ≈ +50.7 mm forward versus face-to-face contact).
- **Drive-mount station remains open:** route-around versus travel-limit decision pending; its
  bbox band is only ≈ 2.8 mm behind the carriage rear face at t = 0.
- The braces' z-extent (−122.721…+7.965) reaches above the top rail centreline and below the
  bottom rail centreline — they interact with both tubes; expect two cradles per brace, not one.

## Provenance

Measured live through the SolidCraft control channel on 2026-12-13 (`inspect.measure`, world
placement). Renders are headless `solidcraft-cli snapshot --camera` jobs from the on-disk design,
which was verified to carry the same geometry as the live session (same limitation and
verification as the [rails element doc](emt-rails-608-bearings.md): the live render pipeline
captures the viewport camera and `render.camera.set` registers no override).