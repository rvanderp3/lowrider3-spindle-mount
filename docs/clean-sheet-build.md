# Clean-sheet spindle mount — build notes

Build-side companion to `constraints/spindle-plate.md`: frame declarations, the locked parameter
register, milestone gates, and toolchain rulings. The constraint register says *what* must hold;
this file says *how the model gets built and checked*.

## Toolchain (verified 2026-12-13 with throwaway prism)

- **Headless per-milestone generation:** `solidcraft-cli run <script>.json --save
  projects/spindle-plate/spindle-mount-v2.sc`, then `solidcraft-cli eval --in … --json-out …`
  for measurements; no milestone advances without its gate passing.
- Checkpoints: versioned `.sc.bakN` copies beside the design in `projects/spindle-plate/`
  (same convention as the existing rebuild backups). Binaries never enter this repo.
- Verified facts used by scripts: `solid.box` maps length→X, width→Y, height→Z; parameter
  expressions evaluate at run time (`"w_across / 2"` worked end-to-end).
- **Ruling (deviation from the kickoff proposal, stated here):** builds run headless, not live in
  the app window. The live document (`cnc/spindle mount.sc`) carries the owner's unsaved edits and
  bridged writes risk entangling with them; the new file opens in-app on demand for watching.
- **Neither existing design file is ever written by this build** — the assembly stays reference,
  `cnc/spindle mount.sc` stays origin.

## Frame declaration (confirmed 2026-12-14, F1 closed)

- **X = travel axis**, parallel to the EMT conduits (Richard, 2026-12-14: "it travels along the
  parallel to the EMT, which I believe is X"). The preservation table's station offsets carry
  over unchanged as *distances*; only the axis letter moves (was Y in the reference frame).
- **Z = vertical**; spindle axis ∥ Z (C2: perpendicular to XY); the **spindle-flange mating pad
  is the horizontal top face**, parallel to XY.
- **Y = width across travel**, carrying C1's 110. F1 closed by arithmetic, not preference: the
  interface grid's four-row span (3 × 35.000 = 105.0) fits the flange's 148 side with 21.5 mm
  margins but leaves (110 − 105)/2 = **2.5 mm across the 110 width — under C6's 5 mm minimum
  wall**. Therefore rows run along X (travel) on the 148 side; columns (95.352) run across Y on
  the 110 side with 7.32 mm margins. Both above C6; the opposite mapping is illegal.
- The seat/web interface keeps the 10° family: the **wedge tilt is about X** (travel axis) —
  rotation about travel takes the seat-plane normal 10° off horizontal-across, mirroring the
  reference geometry under the relabelled frame.
- Origin: travel-mid at x = 0, width-centred at y = 0; pad face at z = 0 with the body hanging
  below (negative z) until M3 fixes the real stack depth.

## Locked parameter register

| parameter | value | source |
|---|---|---|
| `width_across` | 110.0 mm | C1 (+orientation answer) |
| `wall_min` | 5.0 mm | C6(a),(b) |
| `tilt_deg` | 10.0 | C2 wedge / glide family |
| flange bore grid | Ø6.35, Δ 95.352 × 35.000 | spindle-model-interface doc |
| `conduit_d` / skew invariant | 23.4 / 22.70 (= 11 + 11.7) | rails-doc correction + preservation |
| station offsets (provisional) | ±61, ±22 from travel mid | preservation table; free until M3 spindle-envelope check |
| fastener classes | M3 striker · M5 brace/tensioner · ¼″ flange | roles distinct, never consolidated |
| spindle envelope ref | 116.48 × 110.00 × 233.00 (cnc-frame axes) | spindle-model-interface doc |
| switch pattern ref | 2 × Ø2.7 @ 9.50 + Ø10 window (non-coplanar, flagged) | limit-switch mounting pattern note |
| tensioner refs | Ø3.2 / M3 striker; attach rect 2.20 × 11.95; anchor slot 2.85 × 11.0 | belt-loop notes |
| PROVISIONAL | `length_along_travel` (M1: 155 reference footprint), body height `H` | M3 stations / M2-M3 stack fix these |

## Milestones & gates

- **M1 skeleton** *(as built 2026-12-14, amended from "box minus wedge cut": the wedge material
  cut defers to M3, when seat solids exist to justify its offsets; M1 declares the attitude via a
  named reference plane instead)* — box(`length_along_travel` × `width_across` × `body_height`)
  centred on the declared origin, pad top at z = 0; named construction plane `SeatPlaneRef`
  carrying the 10° seat attitude (normal (0, −cos10°, sin10°)); parameters `width_across`,
  `length_along_travel`, `body_height`, `tilt_deg`. Gate: bbox equals declared extents; solid
  closed; parameters and `SeatPlaneRef` present. Angle audit happens numerically at M3 seat
  placement, where the invariant actually binds.
- **M2 interface** — flange pad + eight-bore grid on it. Gate: hole table reproduces the grid
  dimensions exactly; register/spigot decision remains open hardware.
- **M3 seats** — bearing bosses per the preservation invariants (skew 22.70, direction quadrants,
  one-radial-rule); stations checked against spindle-body clearance. Gate: numeric audit of seat
  origins/directions against the preservation table; contact check once bearing proxies exist.
- **M4 pathways** — belt channel/guard, both switch patterns, tensioner recess incl. actuator
  stroke. Gate: C3 pairwise intersections zero for these solids; recess depth ≥ stroke.
- **M5 feature pass** — every bore/inset through C3–C6 gates: pairwise intersections, nut
  containment booleans, squareness angles, thickness-analysis minima ≥ 5.0.
- **M6 sweep suite** — cap heads, belt run/channel, switch envelopes, spindle body against the
  swept solid over full travel incl. both tensioner range ends; per-object minimum clearances
  reported.

## OPEN

**F1 — width-across mapping.** Does the flange's 110 side run *across* travel (X, recommended:
"width" reads as the traverse dimension and matches C1's wording) or *along* travel (Y)? Only the
skeleton block's X-vs-Y extents swap; every other declaration stands either way. The answer fires
M1.