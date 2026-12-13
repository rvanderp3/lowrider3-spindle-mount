# Clean-sheet spindle plate repo — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Restructure `lowrider3-spindle-mount` from its September stub into the docs-and-assets home for the clean-sheet LR3 spindle plate revision.

**Architecture:** Pure git/markdown work in the existing public repo. Remove the legacy STL, add a `docs/` + `assets/` skeleton, a README stating intent and status, an adapted design-history narrative seeded from the SolidCraft working log, and an element-doc template + workflow. No CAD changes, no binaries beyond placeholders.

**Tech Stack:** git, GitHub CLI (`gh`), markdown. Repo: `rvanderp3/lowrider3-spindle-mount`, clone at `/Users/rvanderp/Documents/vanderlab/projects/lowrider3-spindle-mount`.

**Spec:** `docs/superpowers/specs/2026-12-13-clean-sheet-repo-design.md`

## Global Constraints

- Repo stays public; `LICENSE` (Apache-2.0) unchanged.
- Work directly on `main`; commits authored by existing git config (Richard Vanderpool / noreply).
- `LR Core.stl` leaves the working tree (approach C); never re-add it.
- No `.sc`, `.step`, `.stl` (except none) or other CAD binaries committed; `assets/` holds only renders/exports added later by the element workflow.
- Source for history: `/Users/rvanderp/Documents/vanderlab/projects/spindle-plate/NOTES.md` (304 lines). Read-only.
- Element workflow reference points: live SolidCraft MCP bridges `http://127.0.0.1:48000/mcp` and `:48100/mcp`, tokens in `/tmp/sc-mcp-info.json` / `sc-mcp-info2.json`; reference design `lr3-spindle-plate-assembly.sc` stays untouched.

## Review Focus

- README must not claim a clean-sheet design exists — status is documentation phase (pinned: Task 1, step 4).
- Design history must keep every key measurement/decision from NOTES.md, not paraphrase them away (pinned: Task 2, step 3).
- Element template fields must be ones the SolidCraft MCP bridge can actually fill (pinned: Task 3, step 2).
- A stray large binary or `.sc` must never enter the tree (pinned: Tasks 1 & 4 verification).
- Remote must actually reflect the change: push + description update verified, not assumed (pinned: Task 4, step 3).

---

### Task 1: Skeleton + README (removes legacy STL)

**Files:**
- Delete: `LR Core.stl`
- Create: `README.md`, `assets/renders/.gitkeep`, `assets/exports/.gitkeep`
- Already exists (uncommitted): `docs/superpowers/specs/2026-12-13-clean-sheet-repo-design.md`, `docs/superpowers/plans/2026-12-13-clean-sheet-repo.md`

**Interfaces:**
- Produces: repo layout that Tasks 2–3 fill (`docs/design-history.md`, `docs/elements/README.md`), and the README "Repo map" section that must match the final layout.

- [ ] **Step 1: Remove the legacy STL and create directories**

```bash
cd /Users/rvanderp/Documents/vanderlab/projects/lowrider3-spindle-mount
git rm "LR Core.stl"
mkdir -p assets/renders assets/exports docs/elements
touch assets/renders/.gitkeep assets/exports/.gitkeep
```

- [ ] **Step 2: Write `README.md`**

Required content, in this order: title (`LowRider 3 — Spindle Mount / Plate`); one-paragraph intent (next revision is a clean-sheet design in SolidCraft; this repo holds its docs and assets); **Status** section stating plainly: documentation phase — elements of the reference design are being documented; no clean-sheet CAD exists yet; **Reference design** section naming `lr3-spindle-plate-assembly` (SolidCraft, local, not in this repo) and linking to `docs/design-history.md`; **Repo map** listing `docs/`, `docs/elements/` (workflow in its README), `docs/superpowers/` (specs + plans), `assets/renders/`, `assets/exports/`; **License** line pointing at `LICENSE` (Apache-2.0).

- [ ] **Step 3: Commit skeleton + docs so far**

```bash
git add -A
git commit -m "docs: restructure repo for clean-sheet spindle plate project

Remove September LR Core.stl (history preserves it); add docs/assets
skeleton, README, design doc and implementation plan."
```

- [ ] **Step 4: Verify**

Run: `git status --short && ls && find . -path ./.git -prune -o -type f -print | sort`
Expected: clean status; no `LR Core.stl`; files = `LICENSE`, `README.md`, design doc, plan, 2 `.gitkeep`s. No `.sc`/`.stl`/`.step` anywhere.

### Task 2: Design-history doc

**Files:**
- Create: `docs/design-history.md`
- Read (never modify): `/Users/rvanderp/Documents/vanderlab/projects/spindle-plate/NOTES.md`

**Interfaces:**
- Consumes: NOTES.md content.
- Produces: the history doc the README links to; later element docs cite it as background.

- [ ] **Step 1: Read NOTES.md in full** (304 lines).

- [ ] **Step 2: Write `docs/design-history.md`** as an adapted narrative with these sections, keeping every number and decision from NOTES.md but dropping tool-level ids (checkpoint numbers, feature UUIDs, MCP call logs):

1. **Origin** — `base-spindle-plate.step` = export of the "Base Spindle Plate" body in `cnc/spindle mount.sc`; verified identical (volume 454,993.20 mm³; bbox x[−55.124, 27.931] y[−162.5, −7.5] z[−151.641, 38.139]).
2. **Review findings** — integrity (1 shell, 168 faces: 122 plane / 38 cyl / 8 bspline); shape (~83×155×190 mm bracket); hole families (12×Ø8.2 slanted, 8×Ø8.35→later Ø10→Ø9 X, 2×Ø40.4, 4×Ø8.0 Y); four issues (B-spline faces, facetization, fragile provenance, arbitrary placement).
3. **Rebuild** — `base-spindle-plate-rebuilt.sc`; 33 features in 4 folders; verification table vs STEP (volume Δ 2e-5 mm³, identical faces/bbox/hole table).
4. **Feature history (chronological)** — 2026-12-11: `WebFacePad` +10 mm (volume 454,993→714,576 mm³), `SlantThroughReopenA/B`, `NutPullThroughA/B` (16-gon prisms, inscribed r 4.05, why not cylinders); 8× 608 bearings on Ø12.2 boss rims (bore 8/OD 22/wd 7), 2× 400 mm EMT rails Ø23.5 tangent (axis offset 3.75 mm, tangency 22.75 = 11+11.75 exact); 2026-12-12: `WebFacePad2` +6 mm at assembly level (683,702→845,734 mm³; face area 27,005.34 mm²), 8× hex nut insets 11.2 AF × 6 deep (`hexAF`/`hexDepth` parameters; volumes 845,734→844,376.71→844,417.45), hex insets extended over mouth tops (planes moved to mouth max-x), cross-holes Ø10→Ø9 via edit-in-place (plate 704,999.95→707,205.87 mm³; assembly 844,417.45→846,700.56 mm³).
5. **Current state** — plate file saved (Ø9); assembly dirty/unsaved in app; 26 holes = 8×Ø9 + 12×8.2 + 4×5.2 + 2×2.7; assembly `SpindlePlate` = plate body + assembly-level features (WebFacePad2, hex insets, Extrude3/Extrude4).
6. **Backlog / caveats** — bore-reopen planes fixed for the 10 mm pad (deeper pad strangles bores); 8 B-spline blends reproduce the original (analytic-fillet cleanup is future); legacy `dNN` parameter names; `Extrude2` island warning pre-existing.

- [ ] **Step 3: Verify key figures survived**

Run: `grep -c -E "454,993|714,576|845,734|844,417|846,700|11\.2|Ø9|454993" docs/design-history.md`
Expected: ≥ 6 matching lines (every landmark number present). Then read the doc once end-to-end for narrative coherence.

- [ ] **Step 4: Commit**

```bash
git add docs/design-history.md
git commit -m "docs: seed design history from SolidCraft working log (NOTES.md)"
```

### Task 3: Element-doc template + workflow

**Files:**
- Create: `docs/elements/README.md`

**Interfaces:**
- Consumes: Task 1 layout (`assets/renders/`, `assets/exports/`); SolidCraft MCP bridge facts (global constraints).
- Produces: the template + workflow that every future element doc follows; filenames `docs/elements/<element-slug>.md`.

- [ ] **Step 1: Write `docs/elements/README.md`** with two parts:

**Workflow** — (1) Richard selects element(s) in `lr3-spindle-plate-assembly` in SolidCraft; (2) the selection is read through the live MCP bridge (endpoint + token location per Global Constraints); (3) geometry/measurement inspected; (4) a render/view is saved to `assets/renders/`; (5) this template is filled into `docs/elements/<slug>.md` and committed. Note: the reference design is never modified by this workflow.

**Template** — markdown skeleton with exactly these fields (all fillable from MCP inspection data seen in NOTES.md: face planes/normals/areas/centroids, `inspect.holes` entries with diameter/axis/entry/depth/through, feature names/types):

```markdown
# <Element name>

- **Documented:** <date>
- **Source:** lr3-spindle-plate-assembly (SolidCraft), selection of <date>
- **Type:** face | feature | body | edge-set | hole-group
- **Geometry:** <planes, normals, axes, positions — measured>
- **Measurements:** <table of exact values: dims, areas, volumes, counts>
- **Role in the design:** <what it does; which features/hole groups reference it>
- **Render:** ![<name>](../../assets/renders/<file>.png)
- **Clean-sheet notes:** <carry over / change / reconsider for the revision>
```

- [ ] **Step 2: Verify template fields are bridge-fillable** — each template field maps to data NOTES.md shows the MCP tools returning (face plane+normal+area; hole diameter/axis/entry/depth/through; feature name+type+timeline position). No field may require something outside that data.

- [ ] **Step 3: Commit**

```bash
git add docs/elements/README.md
git commit -m "docs: element-doc template and selection-documentation workflow"
```

### Task 4: Publish + verify remote

**Files:** none (git/GitHub state only)

**Interfaces:**
- Consumes: Tasks 1–3 commits on `main`.

- [ ] **Step 1: Push**

```bash
git push origin main
```

- [ ] **Step 2: Update repo description**

```bash
gh repo edit rvanderp3/lowrider3-spindle-mount --description "Clean-sheet spindle plate for the LowRider 3 — docs & assets"
```

- [ ] **Step 3: Verify remote matches local**

Run: `gh api repos/rvanderp3/lowrider3-spindle-mount/contents --jq '.[] | "\(.type)\t\(.name)"' | sort && gh repo view rvanderp3/lowrider3-spindle-mount --json description,visibility --jq '.description + " | " + .visibility' && git status --short && git log --oneline origin/main..HEAD`
Expected: remote listing = `LICENSE`, `README.md`, `assets/` (renders+exports with .gitkeep), `docs/` (design-history.md, elements/README.md, superpowers/ specs+plans); description updated; visibility `PUBLIC`; local clean; no unpushed commits.