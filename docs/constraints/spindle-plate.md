# Spindle plate — clean-sheet design constraints

Living register of constraints for the next revision's spindle plate. Every entry carries its
source, date, and the measured basis behind it. Constraints accumulate here as Richard states
them or selections pin them; element docs in `../elements/` hold the measurements they draw on.

## C1 — Plate width = spindle flange width

**Statement (Richard, 2026-12-13):** the width of the plate is to be the width of the spindle
flange.

**Reference selection:** the back of the spindle flange — face `F43:face:52` on body
`spindle mount` (component `spindle model:1`) in `projects/cnc/spindle mount.sc`, rev 2082
(dirty). Plane x = −68.76, normal +X: the bolt-on mating face that carries the eight Ø6.35
interface bores (see [spindle-model-interface](../elements/spindle-model-interface.md)).

Measured / derived:

| quantity | value |
|---|---|
| face area | 16,026.65 mm² |
| outer perimeter | 516.0 mm (exact) |
| inner perimeter | 159.59 mm = 8 × π × 6.35 ✓ (the eight interface bores) |
| flange outline, solved | **148.0 × 110.0 mm** rectangle |

Derivation: rectangle with W + H = 516.0 / 2 = 258.0 and W·H = area + 8 bore areas =
16,026.65 + 253.35 = 16,280.0; the quadratic's discriminant is 1444 = 38², giving the exact
integer pair {148.0, 110.0}. Cross-check: 110.0 equals the body bbox y-extent exactly
(y −140.50…−30.50), so the 110 side is the flange's Y dimension; the 148 side lies along Z.

**Orientation resolved (Richard, 2026-12-13): the Y side is the width, Z is the height.**
So **C1 numbers: plate width = 110.0 mm** (flange Y dimension); the 148.0 (Z-side) flange
dimension is the height reference, not the width.

**Consequences noted now:** plate width keys the web/pad lateral geometry; the transverse
bearing-to-conduit preservation rules (rails doc) stay independent of width; the accumulated
swept-solid test objects (brace cap heads, belt run, limit switch, spindle envelope) are
unchanged by this constraint.

## C2 — Spindle plate face perpendicular to the XY plane; plate compensates the 10° tilt

**Statement (Richard, 2026-12-13, verbatim):** "the face of the spindle plate should be 90
degrees perpendicular to the XY plane. this will mean that the spindle plate will compensate for
the 10 degree tilt so that the spindle is perpendicular to the XY plane"

**Derived geometry matrix (interpretation — flagged for confirmation):**

- The **spindle-flange mating pad lies parallel to the XY plane**, so the spindle axis is
  perpendicular to it (vertical). This follows from "the spindle is perpendicular to the XY
  plane": a pad could not be perpendicular to XY *and* carry a perpendicular spindle at once.
- The plate's **principal face stands perpendicular to the XY plane** (vertical) — the recorded
  intent of "90 degrees perpendicular to the XY plane"; which physical face the words name
  (broad/spine face expected) is the confirmation item below.
- The **bearing-seat / web interface keeps the 10° family** inherited from the glide geometry
  (rails-doc preservation rules). The plate therefore carries a **10° wedge between the seat
  interface and the mating pad** — that wedge *is* the compensation.
- Attitude change versus the reference record is **intended, not drift**: the reference-era
  spindle attitude was 10° to the XY plane (see rails doc); the clean-sheet target is 0°.

**Open:** (a) confirm which physical face "the face" names; (b) frame labelling — map Richard's
"XY plane" onto the clean-sheet file's axes at first layout (the working file
`cnc/spindle mount.sc` is not the machine frame).

**Consequences:** the height chain splits into two attitudes (seat side tilted 10°, pad side
vertical) — every height dimension must say which side it measures from; C1's 110 width is
unaffected (Y-side in both readings); swept-solid test object list unchanged.

## C3 — No bore or nut inset may interfere with the belt or with any other bore / nut inset

**Statement (Richard, 2026-12-13, verbatim):** "no bore hole or nut inset may interfere with
the belt or any other bore or nut inset"

**Scope:** every cut feature on the spindle plate in the clean sheet — slanted bores,
cross-bores, interface-related bores, hex nut insets and any successor inset geometry. The
prohibited pairs close symmetrically: bore ↔ belt, bore ↔ bore, bore ↔ inset, inset ↔ inset.

**Definitions adopted (interpretation — correct me if wrong):**

- *Interfere* = unintended breakout, merge, or wall breach between two cut solids (one cut
  breaking into another's void where material was meant to separate them), or a cut breaching
  the belt's swept envelope (run + channel/guard across travel, including both tensioner
  range ends).
- **Intentional concentric function is not interference:** a bolt bore with its hex nut inset
  coaxial around it (the reference design's cross-hole + inset pattern: pocket floor exactly
  hex-minus-bore ring) stays legal by definition — the nut seats against the inset floor while
  the bolt passes the bore. Re-adjudicate only if a specific pair looks otherwise.
- **Functional topology changes need declaring:** the reference log records oblique re-open cuts
  joining formerly-blind bores (NutPullThrough family) and pad layers thinning bore walls — the
  exact failure family this rule guards against (strangled bores). In the clean sheet, any join
  or wall change of that kind must be a named, deliberate feature, never a side effect.

**Verification plan:** once modelled, run pairwise boolean-intersection volumes between every
bore/inset tool solid and every other tool solid plus the belt envelope: zero except declared
intentional pairs. Until modelled, this stands as a design rule checked at review.

**Context:** the reference design's own caveats are the precedent — deeper pads strangled
bores at their new outer face, reopen planes sat fixed for one pad depth. C3 makes that class
of accident structurally impossible instead of documented-and-forgotten.

## C4 — Every nut fully contained within the spindle mount body

**Statement (Richard, 2026-12-13, verbatim):** "all nuts shall be inset to be fully contained
within the body of the spindle mount"

**Meaning adopted (interpretation — correct me if wrong):** for every nut in the spindle mount
assembly — structural nuts **and** spindle-interface fastener nuts, unless explicitly excluded —
the nut solid lies entirely inside the body's outer envelope: pocket depth ≥ nut height at
every azimuth, no proud nut above any face. On tilted faces this is stricter than the reference
behavior: its hex insets tapered ~5.1–5.9 mm against a 6 mm reference depth on slanted mouths,
leaving part of the nut proud at the shallow azimuth plus a ~0.1 mm face sliver — under C4 that
residual class is forbidden; containment is checked at worst-case azimuth, not at the mouth
plane.

**Interactions logged now:**

- **Against C3:** inset depth is bounded by the nearest feature on the pocket's far side — a nut
  deep enough to contain may breach a bore or another inset, which C3 forbids. Where the two
  collide, the geometry moves (boss added, angle changed), not the rule pair.
- **Against C2:** the plate wedge means "within the body" must be evaluated in the final
  mounted orientation, not in the seat-side local frame.
- **Sweep/test list:** contained nuts remove proud-hardware objects from the swept envelope;
  the sweep test still carries cap heads, belt, switch, spindle envelope — those are bolted or
  moving hardware, not inset nuts.

**Verification plan:** per nut, place the real hardware solid coaxial in its pocket and check
`nut − body = ∅` (kernel boolean); report worst-azimuth proudness per inset alongside. Pairs
check folds into C3's pairwise intersection run.

## C5 — Nut insets perpendicular to their bolt bore

**Statement (Richard, 2026-12-13, verbatim):** "additionally, the nut inset should be
perpendicular to the bolt bore"

**Meaning adopted (interpretation — correct me if wrong):** each nut inset is cut square to its
bolt bore: hex-prism axis parallel to and concentric with the bore axis; pocket mouth and floor
planes perpendicular to the bore axis. No slanted or face-following pockets. Where a bore exits
an inclined or curved surface (including the reference's spline-deformed walls), the exit gets a
spotface or boss so the pocket mouth plane stands perpendicular to the bore.

**Why it holds the register together:**

- **Makes C4 decidable:** a skewed pocket puts the nut (which sits along the *bolt* axis) off
  the pocket axis, reintroducing azimuth-dependent proudness no depth rule can catch. With C5,
  containment collapses to `depth ≥ nut height`, checked once per inset.
- **Formalises C3's coaxial clause:** C3 declares bolt-bore-with-coaxial-inset legal; C5 makes
  coaxial-and-square mandatory rather than incidental.
- **Frame note under C2:** "perpendicular" is local to each bolt axis, not global — a seat boss
  on the 10°-tilted web carries a pocket normal to *its* bore, not to the mounted orientation.
- **Reference precedent retired:** the old build moved sketch planes to mouth extremes on tilted
  faces and recorded tapered depths (~5.1–5.9 mm vs 6) plus a ~0.1 mm sliver — the face-following
  approach C5 replaces with spotfacing.

**Verification plan:** per inset, measure pocket-axis-vs-bore-axis angle (must be 0 within
tolerance) and mouth/floor plane normals against the bore axis; then C4's boolean check runs on
a guaranteed-aligned pair.

## C6 — Minimum material: 5 mm walls, and 5 mm under every nut inset

**Statement (Richard, 2026-12-13, verbatim):** "the minimum body thickness between a inside
face nut inset and the opposing face on the outside of the body is 5mm. additionally, the minimum
body thickness at any point on spindle mount is 5mm"

**(a) Inset-floor rule.** Material between the nut inset's pocket floor (the seating face, on
the inside) and the opposing outside face of the body, measured **along the bolt axis** (consistent
with C5's square cut), ≥ **5.0 mm**. Consequence: usable stock along each bolt axis must be
≥ nut height + 5.0 for every fastener class in play (M3, M5, ¼″) — an arithmetic gate that runs
*before* C4's containment check can ever pass.

**(b) Global minimum wall.** The thinnest cross-section anywhere on the spindle mount ≥ **5.0 mm**
— webs, pad edges, wedge tips, and the ligaments left between cut features included. Ligaments
between distinct cuts must be ≥ 5.0 **and** non-intersecting: C3 forbids merges, C6(b) forbids
knife edges between surviving features.

**Interpretations flagged:** (a) measures along the bolt axis normal to the pocket floor,
against the next outside face on that axis; (b) applies to the final mounted geometry, wedge
region included.

**Interactions logged now:**

- **C6(a) × C4:** containment needs pocket depth ≥ nut height; C6(a) caps depth at
  (face separation − 5.0). Feasible band = [nut height, separation − 5.0]; if the band is empty,
  add a boss or reroute the fastener — never shrink the wall.
- **C6(b) × C3:** ligaments ≥ 5.0 and disjoint — two independent gates, both checked.

**Verification plan:** after modelling, kernel thickness analysis (`inspect.thickness`) reports
global minima against 5.0; per-inset floor-to-opposite-face distances tabulate beside C4's
proudness report. Any reading under 5.0 is a stop-and-fix item, not a footnote.