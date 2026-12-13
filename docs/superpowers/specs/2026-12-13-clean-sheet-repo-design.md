# Clean-sheet spindle plate repo — design

**Date:** 2026-12-13
**Status:** approved (Richard, 2026-12-13 — approach C)
**Size:** small change (short design per superpowers:brainstorming)

## Intent & why

The next revision of the LowRider 3 spindle plate will be a **clean-sheet design** in
SolidCraft, not an edit of the existing `lr3-spindle-plate-assembly`. The existing GitHub
repo `lowrider3-spindle-mount` (public, Apache-2.0, untouched since 2026-09-24) becomes
the home for that project's **docs and assets**.

The old assembly design (`projects/spindle-plate/lr3-spindle-plate-assembly.sc`, open in
SolidCraft) remains the **reference**: Richard selects elements of it in the app, and each
selected element is documented in this repo as input to the clean sheet.

## Goals

- Restructure the repo for the clean-sheet project: `docs/` + `assets/` skeleton, README
  stating intent, status, and the element-documentation workflow.
- Seed `docs/design-history.md` from the working log
  `projects/spindle-plate/NOTES.md` (history, measurements, decisions — adapted, not copied).
- Provide an element-doc template (`docs/elements/README.md`) so each documented selection
  lands consistently: geometry, dimensions, role in the design, render.

## Non-goals

- No clean-sheet CAD work in this change (separate effort, own brainstorm when started).
- No edits to `lr3-spindle-plate-assembly.sc` or `base-spindle-plate-rebuilt.sc`.
- `.sc` source files stay out of the repo (21 MB binary ZIP packages, not docs).

## Constraints

- Repo stays **public**, license stays **Apache-2.0** (unchanged file).
- Work directly on `main` (docs repo, 2-commit stub).
- `LR Core.stl` is removed from the working tree (approach C); git history preserves it.
- Local clone: `projects/lowrider3-spindle-mount/`.

## Approaches

- **A. Restructure in place, keep `LR Core.stl` under `legacy/`** — the September iteration
  of the same part, kept as a visible reference. Considered first; Richard chose C.
- **B. Fresh repo, archive the old one** — rejected: start with the existing project.
- **C. Restructure in place, delete `LR Core.stl` outright** — **chosen**. History preserves
  it; the clean-sheet docs reference the old design by name, not by the old STL.

## Decided parts (Richard)

- Approach C (wipe contents, clean sheet).
- Existing repo, public + Apache-2.0 retained.

## Builder's calls (mine, stated in the proposal)

- Clone location `projects/lowrider3-spindle-mount/`, next to `spindle-plate/`.
- Repo description: "Clean-sheet spindle plate for the LowRider 3 — docs & assets".
- `design-history.md` is an adapted narrative of NOTES.md (all numbers and decisions kept;
  tool-level ids dropped), not a verbatim copy.

## What's left (outside this change)

- Element docs accumulate as Richard selects elements in SolidCraft (ongoing workflow,
  documented in `docs/elements/README.md`, driven by the live MCP bridge).
- The clean-sheet design itself: new `.sc` in `projects/spindle-plate/` when built.