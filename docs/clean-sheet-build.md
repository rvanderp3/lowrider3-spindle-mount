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

## Frame declaration (pending F1 confirmation)

- **Y = travel axis** (conduits and the bearing preservation y-stations key off it).
- **Z = vertical**; spindle axis ∥ Z (C2: perpendicular to XY); the **spindle-flange mating pad
  is the horizontal top face**, parallel to XY.
- **X = width across travel**, carrying C1's 110 — pending F1 (which flange side runs across vs
  along travel).
- The seat/web interface keeps the 10° family: the **wedge tilt is about Y** between pad plane
  and seat plane (C2 compensation wedge).
- Origin: travel-mid at y = 0 (preservation stations are mid-relative ±61 / ±22); pad face at
  z = 0 with the body hanging below (negative z) until M3 fixes the real stack depth.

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

- **M1 skeleton** — box(`width_across` × `length_along_travel` × `H`) minus one wedge cut fixing
  the 10° attitude about Y. Gate: bbox equals declared extents; face-angle audit (pad face normal
  ∥ Z; seat-plane normal 10° off Z within the XZ plane); parameters present in the design.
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