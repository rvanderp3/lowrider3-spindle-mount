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