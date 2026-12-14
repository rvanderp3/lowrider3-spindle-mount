# Reference hardware & braces — machine-side placement constraints

- **Documented:** 2026-12-13
- **Source:** lr3-spindle-plate-assembly (SolidCraft), measured live 2026-12-13 (`inspect.measure`); placement intent stated by Richard, 2026-12-13
- **Type:** body set — six mesh-imported reference bodies (2 brace occurrences, 2 XZ plates, X drive mount, X tensioner)
- **Geometry / Measurements:** tables below; all values measured, none paraphrased
- **Role in the design:** machine-side reference — where the real machine's end plates, drive and tensioner sit relative to the glide system; the spindle mount must fit and travel inside this envelope
- **Render:** whole scene: ![reference hardware and braces around the glide system](../../assets/renders/reference-hardware-and-braces.png) · near-end brace cluster: ![brace and XZ plate at the near rail end](../../assets/renders/reference-brace-end.png)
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

## Role in the design

This is the machine-side interface record: the fixed hardware the moving spindle mount lives
between. Everything the mount does — travel limits, brace spacing, clearances at the drive and
tensioner — is bounded by these placements, which is why Richard calls them critical.

## Clean-sheet notes

- **Model the braces parametrically, plural.** The two in the file are end placeholders; a real
  build has several along the conduit run. Count and spacing come from the real build — record
  them when known. Cradle geometry derives from the Ø23.4 tube (see
  [emt-rails-608-bearings](emt-rails-608-bearings.md)) **and** the carriage swept solid at once.
- **Verify clearance with a true sweep test**, mesh-vs-swept-solid, not bbox reasoning: the
  carriage sweep overlaps all four placeholder bboxes today; the clean sheet must show either
  cleared pockets or travel limits that stop short.
- **Keep the rail-end datum:** 400 mm rail = XZ-plate face to XZ-plate face, flush butt contact,
  unless the redesign deliberately changes it.
- **Preserve the drive-mount and tensioner stations** (y-bands and −x side offsets) as fixed
  constraints; decide explicitly whether the mount routes around them (pockets/bypasses) or the
  travel limits stop short of them.
- The braces' z-extent (−122.721…+7.965) reaches above the top rail centreline and below the
  bottom rail centreline — they interact with both tubes; expect two cradles per brace, not one.

## Provenance

Measured live through the SolidCraft control channel on 2026-12-13 (`inspect.measure`, world
placement). Renders are headless `solidcraft-cli snapshot --camera` jobs from the on-disk design,
which was verified to carry the same geometry as the live session (same limitation and
verification as the [rails element doc](emt-rails-608-bearings.md): the live render pipeline
captures the viewport camera and `render.camera.set` registers no override).