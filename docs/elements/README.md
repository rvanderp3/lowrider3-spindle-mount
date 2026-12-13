# Element docs — workflow & template

One doc per element selected from the reference design. Element docs are the input record
for the clean-sheet revision: what the current design has, measured exactly, with a
judgment line for the redesign.

## Workflow

1. **Select** — Richard selects element(s) in `lr3-spindle-plate-assembly` in SolidCraft
   (the app keeps the design open; the file is never edited by this workflow).
2. **Read the selection** — through the live SolidCraft MCP bridge:
   `http://127.0.0.1:48000/mcp` (also `:48100/mcp`), bearer token from
   `/tmp/sc-mcp-info.json` / `/tmp/sc-mcp-info2.json` (endpoints answer 401 without it).
3. **Inspect** — pull the geometry/measurement data for the selection (face plane, normal,
   area, centroid; hole diameter/axis/entry/depth/through; feature name/type/timeline
   position) and record exact values — no rounding.
4. **Render** — save a view/screenshot of the selection to `assets/renders/`
   (`<element-slug>.png`).
5. **Document** — fill the template below into `docs/elements/<element-slug>.md`
   (lowercase, hyphenated slug) and commit.

The reference design (`projects/spindle-plate/lr3-spindle-plate-assembly.sc`) is **read-only**
throughout: this workflow documents it, it never modifies it.

## Template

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