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
  Observed 2026-12-14: when the owner holds `spindle-mount-v2.sc` open in the app during a
  headless rebuild, the save lands on disk but the open window keeps showing the older revision —
  reopen (or reload) the file after any milestone rerun.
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
| `length_along_travel` | 120 (chosen, D1) | station re-fit bounds M3 |
| `body_height` | 155 (chosen, D1) | M2/M3 stack work may refine upward only via declared change |
| PROVISIONAL | bearing station offsets within 120 (reference ±61/±22 no longer fit) | M3 fixes |

## Milestones & gates

- **M1 skeleton** *(as built 2026-12-14, amended from "box minus wedge cut": the wedge material
  cut defers to M3, when seat solids exist to justify its offsets; M1 declares the attitude via a
  named reference plane instead)* — box(`length_along_travel` × `width_across` × `body_height`)
  centred on the declared origin, pad top at z = 0; named construction plane `SeatPlaneRef`
  carrying the 10° seat attitude (normal (0, −cos10°, sin10°)); parameters `width_across`,
  `length_along_travel`, `body_height`, `tilt_deg`. Gate: bbox equals declared extents; solid
  closed; parameters and `SeatPlaneRef` present. Angle audit happens numerically at M3 seat
  placement, where the invariant actually binds.
- **M2 interface** *(as built 2026-12-14)* — eight Ø6.35 through-bores cut from the top-face pad
  (`bore_d`, `grid_dy`=95.352 columns across Y, `grid_dx`=35 rows along X, all parametric);
  gate PASSED by arithmetic: volume 2,006,730.17 mm³ (= block − 8·π·3.175²·155, Δ 0.01), faces
  14 = 6 + 8 walls, bbox unchanged, closed. Checkpoint `.bak3`. Exact-position audit rides with
  M5's hole table; register/pilot stays open hardware.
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

## Decision log

- **D1 (2026-12-14): M1 extents = reading A — travel 120 × height 155.** Chosen by Richard from
  a to-scale A/B schematic comparison (plan + side views, both readings drawn at one scale).
  Accepted consequences, recorded rather than re-litigated:
  - Outer bearing stations at ±61 no longer fit inside a 120 body: **M3 must re-fit the station
    offsets** (|station| + boss radius ≤ 60; ±48 leaves 1 mm end clearance pre-boss-sizing).
  - Interface-grid row margins shrink to 7.5 mm along travel — above C6's 5, legal.
  - The vertical spindle stack (~233) hangs below the 155 body unwrapped: accepted; any cowl or
    wrap is an M4+ idea, never assumed.
- M1 rebuilt headless against D1 and re-gated: bbox [−60, −55, −155]…[60, 55, 0], closed solid,
  volume 2,046,000 mm³ = 120·110·155 exactly; checkpoint `spindle-mount-v2.sc.bak2`.
- **D2 (2026-12-14, builder calls, stated):** the eight-bore interface grid is centred on the
  block origin on both axes (symmetric carriage start; margins 7.5 along travel, 7.324 across
  width — both above C6's 5). The bores are cut **through** as placeholders: the bolt/nut
  termination scheme (tapped plate vs contained-nut insets vs through-bolts) is an M5 decision
  under C3–C6 gates, not smuggled in early. Gate substitution, also stated: M2 verified by
  arithmetic (volume to 0.01 mm³, face count 6+8, bbox, closed) because the kernel hole table
  needs the file opened in-app or a headless exec path; the exact-position audit moves to M5
  with the hole table.

## OPEN

Nothing blocking M1→M2. Queue of open hardware/design decisions stays in the constraint register
(register/pilot fit; switch size variance 2.5 vs 2.7; tensioner actuation member).