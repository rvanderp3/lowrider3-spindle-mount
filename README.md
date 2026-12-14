# LowRider 3 — Spindle Mount / Plate

The next revision of the spindle plate for the LowRider 3 CNC will be a **clean-sheet design** in SolidCraft — a fresh parametric model, not an edit of the current assembly. This repo holds the documentation and assets for that revision: design history, documented elements of the reference design, and the renders and exports that back them.

## Status

**Documentation phase.** Elements of the reference design are being documented as inputs to the clean sheet. No clean-sheet CAD exists yet — when the redesign starts, it gets its own design doc in `docs/superpowers/specs/`.

## Reference design

The current design is `lr3-spindle-plate-assembly` (SolidCraft, local file `projects/spindle-plate/lr3-spindle-plate-assembly.sc` — not versioned in this repo). Its full working history — the original spindle-mount body, the parametric rebuild, the web-face pads, bearing seats, EMT rails, hex nut insets, and hole-size changes — is summarized in [docs/design-history.md](docs/design-history.md).

## Repo map

- `docs/design-history.md` — history and measurements of the reference design
- `docs/constraints/` — living register of clean-sheet design constraints (`spindle-plate.md`)
- `docs/elements/` — one doc per documented element of the reference design (see its [README](docs/elements/README.md) for the workflow and template)
- `docs/superpowers/` — design specs (`specs/`) and implementation plans (`plans/`)
- `assets/renders/` — renders and screenshots of documented elements
- `assets/exports/` — STEP/STL exports as needed

## License

Apache-2.0 — see [LICENSE](LICENSE).