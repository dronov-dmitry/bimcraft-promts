# SPEC-CivCraft-001. CivilCraft: Editing Topographic Surface Points Following the Autodesk Civil 3D Approach

- **ID:** SPEC-CivCraft-001
- **Date:** 2026-12-24 (rewritten for CivilCraft 0.16: 2026-12-25)
- **Status:** draft, implementation required
- **Task type:** surface core + UI + AI assistant tools (MCP) (new point-editing operations)
- **Baseline version:** CivilCraft 0.16, sources: `civilcraft-001/app/` (local shell `civilcraft-001/devshell/`)
- **Behavior reference:** Autodesk Civil 3D — *Surface Editing Operations* (`Add points`, `Delete points`, `Modify points`, `Move point`, `Add/Delete line`, `Swap edge`, `Delete triangle`) and "Prospector › Surface › Definition › Edits"
- **Related specification:** `ТЗ-002-редактирование-модели-плагинами-CivilCraft.md` (for style and acceptance criteria)
- **Related CivilCraft sources:** `app/tin.js`, `app/surface-edit.js`, `app/surface-edit-ui.js`, `app/project.js`, `app/pick-ui.js`, `app/pointer-ui.js`, `app/props-ui.js`, `app/civil-agent.js`, `app/host.js`, `app/points.js`, `app/landxml.js`, `app/dxf.js`, `app/help/build-surface.md`, `app/help/edit-surface.md`

## 1. Request summary and current state

CivilCraft already has a topographic surface as a derived TIN: `app/tin.js` builds a constrained Delaunay triangulation from survey points, breaklines, an outer boundary, and the `Longest outside edge` parameter; `app/project.js` (method `eg()`) automatically rebuilds it on any input change; `app/surface-edit.js` stores an **edit log** `state.surface.edits` and reapplies it on every rebuild, while `app/surface-edit-ui.js` provides the "Edit surface" panel, edit markers, and Undo.

What is **already implemented** (verified against the 0.16 sources):

- TIN inputs: survey points with `n, x, y, z, d`, point/breakline groups, drawn breaklines, one outer boundary, `maxEdge`, build method (`tin` / grid), contours (`display.interval`), triangle display (`display.triangles`).
- Edit log `state.surface.edits` in the `.civilcraft` file (an entry is written only when edits exist; old files are unchanged): `tri` (delete triangle), `line` (delete triangles along a line), `add` (add a surface point), `rm` (exclude a survey point from the build without deleting it from the project), `flip` (swap the diagonal of a triangle pair). Edits are bound to planar coordinates rather than point numbers, are reapplied after retriangulation, and inapplicable ones are marked `dormant` and drawn with a dashed line.
- UI: `Delete triangle`, `Add point`, `Remove point`, `Flip edge`, `Delete by line`, `Remove edits`, `Retriangulate`, boundary editing (drag/Properties/add/remove vertices), `Extract boundary`, `Remove boundary`; one edit = one Undo step.
- AI assistant tools (`app/civil-agent.js`, dispatcher `app/host.js`): `site_describe`, `points_list`, `surface_elevation`, `surface_volume`, `points_add`, `landxml_export`, `project_save`, `dwg_export`, and others; `preview: true` support (rollback via `civilRollback`), `read|suggest|edit|save|export` permission levels, invocation through the dispatcher and `batch`.
- Import/export: CSV/PNEZD/PENZD and others (`app/points.js`), LandXML 1.2 with points and TIN (`app/landxml.js`), plan DXF with contours (`app/dxf.js`), PNEZD export of point groups.

**Problem:** the CivilCraft edit model has **no point edit for changing an elevation or moving a TIN vertex**. The `topo_point_elevation` and `topo_point_move` operations from the specification cannot be expressed: `add` creates a new point, `rm` only excludes an existing one, and `flip`/`tri`/`line` do not change vertex coordinates. Consequently:

1. There are no `modify_elevation` and `move_point` operations in the `Definition › Edits` log: one cannot raise/lower or shift a terrain vertex while keeping the original survey intact, undo a single edit, and reapply it after adding new points.
2. There is no mouse selection of a TIN vertex, no `+` vertex markers, no grip drag of a vertex, and no editable `X, Y, Z` fields in Properties for a surface point: `sfUi.pick` knows only the boundary, and `sfUi.grip` only boundary corners.
3. There are no assistant tools for editing the surface by coordinates: `civil-agent.js` can only read elevations (`surface_elevation`) and add survey points (`points_add`), but cannot manage `state.surface.edits`, the boundary, breaklines, or resetting edits.
4. There is no edit log inspection (`topo_edits_list`), no surface description (`toposurface_describe`), and no controlled `topo_reset` via MCP.

What is required is to add precisely this missing layer **to the existing CivilCraft model**, without replacing or breaking `tin.js`, `buildSurface`, `surface-edit.js`, `project.js`, and the `.civilcraft` format.

## 2. Goals

1. **Two new edit log entries** in `app/surface-edit.js` (`state.surface.edits`) that do not mutate the original survey points:
   - `{ k: 'elev', x, y, z, oldZ? }` — change only the Z elevation of a surface vertex at planar point `(x, y)`;
   - `{ k: 'move', from: {x, y}, to: {x, y}, z?, oldZ? }` — move a vertex in plan view and, when `z` is specified, also in Z; when `z === undefined`, the elevation is preserved.
   Both entries: are validated in `cleanEdits`, are reapplied in `buildEdited` / `editTin` after every TIN rebuild, create **exactly one** Undo step, are saved in `.civilcraft`, are marked `dormant` when no suitable vertex exists, and take effect again if the geometry returns. `oldZ` is for the log/Properties only and does not affect the rebuild.
2. **Edit log reapapplication order** (deterministic, to be documented in the header of `surface-edit.js`): `rm` → `move` → `elev` → `add` → triangulation (`buildSurface` with breaklines/boundary/maxEdge) → `flip` → `tri` and `line` deletions. `move`/`elev` operations that cannot be applied to a breakline or boundary vertex are rejected with a clear reason (edit the line instead).
3. **Direct mouse editing in the CivilCraft window:**
   - TIN vertex selection (`sel.kind = 'spoint'`) when `display.points` is enabled: `+` markers at vertices, hover highlighting, click selects the vertex;
   - Properties of the selected vertex: `X`, `Y`, `Z` fields (editing any field creates one edit entry and rebuilds the TIN), source description (survey / manually added / edited);
   - grip drag of a vertex: by default changes X/Y (one drag = one Undo step), with `Alt` held changes only Z; a repeated drag creates a second edit entry;
   - new "Edit surface" panel tools: `Move point` (`sf-move`), `Elevation point` (`sf-elev`), each remaining active until `Esc` or selection of another tool; `Backspace` in a chain, `Esc` cancels the command.
4. **AI assistant tools (MCP-like `host.js` contract)** in `app/civil-agent.js` (or a separate module wired into `civilTools`), with coordinates in project units:
   - read: `toposurface_describe`, `topo_elevation`, `topo_volume`, `topo_edits_list`;
   - edit (each with `rollbackPreview: true`, one undo step, `preview: true` changes nothing): `toposurface_create`, `topo_point_add`, `topo_point_delete`, `topo_point_move`, `topo_point_elevation`, `topo_edge_swap`, `topo_triangle_delete`, `topo_delete_by_line`, `topo_boundary_set`, `topo_boundary_remove`, `topo_breakline_add`, `topo_reset` (with `confirm: true`);
   - `topo_contours_export` (contour DXF) and compatibility with existing `landxml_export` / `points_add` / `surface_elevation`.
   All mutating commands work through `createDispatcher`/`batch` and do not break `points_add`, `site_describe`, `surface_volume`, or autosave.
5. **Verification and import/export:** contours are recomputed on every edit; `surface_volume` computes cut/fill from the updated terrain; CSV/PNEZD and LandXML 1.2 are read/written with coordinates and descriptions preserved; the contour DXF is exported from the updated contours.
6. **Documentation and tests:** update `app/help/edit-surface.md`, `app/help/build-surface.md`, `app/lang/en.json`; add a DOM-free test `tests/bin/test-civilcraft-topo-surface.mjs` with the mandatory checks from Section 7.

## 3. Non-goals

- Do not create a second surface type / new `TopoSurface` element alongside the existing existing ground: CivilCraft has one primary surface (`state.surface`); a new type would duplicate `tin.js` and break project compatibility.
- Do not change the behavior of `tin.js`, `surface.loft` analogues, grid methods, `pointcloud.*`, `grading.js`, `extra-surfaces.js`, `terrain-own.js`.
- Do not build a full civil suite (alignments, corridors, pipe networks, parking lots, earthwork balances) and do not build freeform B-spline surface sculpting.
- Do not change the `.civilcraft` format for files without the new edits: `state.surface.edits` is still written only when edits exist; the new entries are a natural extension of the `edits` array.
- Do not abandon coordinate-bound edits in favor of point GUIDs: the existing coordinate-based edit model already survives survey renumbering.
- Do not change the common shell (`devshell/site/assets/js/*`): all changes are within `app/`, `tests/`, `devshell/` of this repository.

## 4. User scenario and behavior

### 4.1. Creation and display

1. The user loads points (CSV/PNEZD/LandXML/paste) or adds them via `points_add`; existing ground is triangulated immediately. The surfaces panel shows the number of points, triangles, Z min/max, area, breaklines, boundary, contour interval, and the number of manual edits.
2. When `display.points` is enabled, TIN vertices are shown on the plan as `+` markers; hover highlights a vertex, click selects it (`sel.kind = 'spoint'`), and Properties displays `x, y, z`, the source, and allows editing coordinates.
3. Minimum requirements: at least 3 points with elevations, not collinear; otherwise a message is reported in the build report (`report.errors`) and the document is not corrupted.

### 4.2. Editing with the mouse and in Properties

- **Move point (`sf-move`):** click a `+` marker → click the new position (the second click **applies** the move immediately, with no separate "OK"), or drag from that vertex in one gesture, or enter coordinates via the command line / station-offset. A `{ k: 'move', from, to }` entry is added to the log; the original survey point is unchanged.
- **Elevation point (`sf-elev`):** click a `+` marker → the panel field is populated with the current elevation (selected for replacement), the user enters a new Z and presses `Enter` (or sets the elevation via Civil input). A `{ k: 'elev', x, y, z }` entry is added to the log.
- **Grip drag:** dragging a selected vertex changes X/Y; with `Alt`, only Z. One drag = one entry and one Undo step.
- **Properties:** editing `X`, `Y`, or `Z` of the selected vertex is equivalent to `move`/`elev` and creates one edit entry.
- All edits immediately rebuild the TIN, contours, profiles, and volumes (for large surfaces, the existing "Changes waiting" / `Apply` mechanism applies to build settings).

### 4.3. Edit log and undo

- The log is visible in the "Edit surface" panel and via `topo_edits_list`: order, type, coordinates, old/new value, and `applied`/`dormant` state. Red markers on the plan show edits that are **already applied and saved** (not a draft, no "OK" required); the "Show edits on plan / Hide edits on plan" button at the bottom of the panel toggles this highlighting on demand (enabled by default).
- `Remove edits` highlights edits in red and deletes the selected entry one at a time (X in the row or a click on the plan).
- `Retriangulate` / `topo_reset` delete all edits after confirmation and are undone with a single `Ctrl+Z`.
- When new points are added or the boundary/breakline changes, all saved edits are reapplied to the new TIN. An edit that becomes inapplicable (vertex disappeared, edge gone) stays in the log as `dormant` (dashed) and becomes active again when the geometry returns.

### 4.4. Editing through assistant tools

Example coordinate-based call (project units, as in `surface_elevation`):

```json
{"name": "topo_point_elevation", "arguments": {"at": [160000, 0], "z": 26000}}
```

`preview: true` returns a forecast (which vertex was found, old/new value, number of triangles and Z min/max, list of edits) and changes neither the document nor the Undo stack. A real call creates exactly one Undo step; a `batch` of calls through the dispatcher produces one step per command, while `host.control.step(label, fn)` serves to group several edits into one step.

### 4.5. Edge cases

- Fewer than 3 points or all collinear → surface is not built, clear message in the status/report, document is not corrupted.
- Two points with identical X/Y but different Z → elevation conflict in the report; precedence "breakline > first point" (already implemented in `tin.js`).
- `move`/`elev`/`delete` on a breakline or boundary vertex → refusal with the hint "edit the line"; `add` outside the boundary does not enter the TIN, and the edit is marked `dormant`.
- `flip` on an exterior edge, breakline, boundary, or non-convex pair → refusal with a reason (`border`/`fixed`/`concave`), model is unchanged.
- A breakline that cannot be forced into the triangulation → report "N breakline piece(s) could not be forced into the surface".
- A boundary that does not intersect points, is self-intersecting, or is too small → refusal with a reason, previous surface is preserved.
- Re-importing points / changing units does not alter saved edits: they are stored in project coordinates bound to the plan and reapplied on rebuild.
- Large point counts (>= 100,000): vertex lookup goes through the spatial index `Surface.locate` (triangulation grid in `tin.js`), without scanning all points; for heavy rebuilds the existing `Apply` / "Changes waiting" mechanism applies.

## 5. Proposed solution and alternatives

### 5.1. Recommended solution

1. **Extend `app/surface-edit.js`:**
   - `cleanEdits`: accept `elev` and `move` (finite coordinates, reasonable bounds, finite `z` for `elev`).
   - Shared function `pointEditsOnInput(input, edits)` returns a copy of `points` with `rm`, `move`, `elev`, `add` applied and an array of states for those edits; called from `buildEdited` before `buildSurface`.
   - `buildEdited` keeps the current order: point edits → `buildSurface` → `flip` → deletions; `report.edits` is extended with the states of the new edits; `editTin` (TIN from LandXML) applies only edits applicable to TIN vertices.
   - Export `vertexAt(S, x, y, tol)` and `vertexOnLine(p, breaklines, boundary, tol)` for uniform validation in the UI and agent tools.
2. **Extend the UI (`app/surface-edit-ui.js`, `app/pick-ui.js`, `app/pointer-ui.js`, `app/civilcraft.js`):**
   - `TOOLS`/`WORD`/`ICON` + two buttons and tooltips in the panel, strings in `app/lang/en.json`, edit descriptions in the list, red markers and `dormant` dashes.
   - `pick` returns `{ kind: 'spoint', x, y, z }` when hitting a TIN vertex; `grip` returns a drag specification for a single vertex; `props` shows editable X/Y/Z. `+` markers are drawn when the "Points" checkbox in the "Display" section of the left panel ("Site" tab) is enabled and the "Edit surface" panel is open or a point-editing tool is active.
   - `pointer-ui.js` passes the `Alt` modifier to `g.apply(i, x, y, e)` to switch between X/Y ↔ Z.
   - TIN vertex `+` markers are drawn in the overlay when `display.points` is on (and when point-editing tools are active).
3. **Add assistant tools** in `app/civil-agent.js` (or `app/topo-agent.js` wired into `civilTools`): a shared coordinate/point validator, a shared function for adding a single edit entry via `p.change(label, fn)` and `app.changed?.()`, `rollbackPreview: true` for `preview: true`, clear error messages instead of exceptions.
4. **Import/export and verification:** reuse `points.js` (PNEZD/CSV), `landxml.js` (LandXML 1.2), `dxf.js` (contours), `gridVolume` / `surface_volume`, and the `pointcloud.deviation` analogue for verification when a point cloud is present; add the new export commands to the agent layer.
5. **Tests:** `tests/bin/test-civilcraft-topo-surface.mjs` (DOM-free, via `createDispatcher`, like `test-civilcraft-agent.mjs`) + extend `test-civilcraft-surface-1209.mjs` with checks for the new entries, Undo/Redo, Save/reopen, and dormant state.

### 5.2. Why not the other options

- **New `TopoSurface` element on top of `tin.js`:** duplicates the TIN, breaklines, and boundary, splits the project into two inconsistent surfaces, breaks `graded()`, profiles, and volumes.
- **Direct mutation of survey points (`movePoint` from `points.js`):** alters the original survey, cannot disable/delete an individual edit and reapply it after retriangulation; diverges from Civil 3D `Definition › Edits`.
- **Editing the finished TIN as static geometry (`state.surface.tin`):** loses the definition (points, breaklines, boundary) and automatic rebuild.

## 6. Where to look in the code and entry points

- `app/tin.js` — `buildSurface`, `Surface.locate`, `Surface.elevationAt`, `Surface.contours`, `Surface.stats`, `Surface.constrainedEdges`.
- `app/surface-edit.js` — `cleanEdits`, `buildEdited`, `editTin`, `flipAt`, `triangleAt`, `nearestVertex`, `isSimple`, `extractBoundary`; header describing the edit format and application order.
- `app/surface-edit-ui.js` — `TOOLS`, `click`, `pick`, `grip`, `props`, `overlay`, `render`, `addEdit`, `removeEdit`, `resetAll`.
- `app/project.js` — `state.surface` (in `defaultState`), `eg()`, `surfaceDeps()`, `change()`, `undo()`/`redo()`, `toJSON()` (`cleanEdits` on save).
- `app/pick-ui.js` and `app/pointer-ui.js` — object selection, grip drag (`gripAt`, `endPointer`), modifier propagation.
- `app/civil-agent.js` and `app/host.js` — `civilTools`, `civilRollback`, `createDispatcher`, `preview`, `batch`, `read|suggest|edit|save|export` permission levels.
- `app/lang/en.json` — `sb.*` keys (boundary) and `se.*` (surface edits); choose a separate prefix for new strings that does not overlap with `se.*` superelevation.
- `app/help/edit-surface.md`, `app/help/build-surface.md` — state descriptions and user scenarios in English.
- `tests/bin/test-civilcraft-surface-1209.mjs`, `tests/bin/test-civilcraft-agent.mjs` — DOM-free test templates; run with `pnpm test -- --offline -- --only test-....mjs`.

## 7. Acceptance criteria

1. **Build and rebuild:** a TIN is built from 5 points with distinct Z; adding a 6th point with an elevation different from the interpolated value changes the triangle count and the elevation in its vicinity; `toposurface_describe` shows updated counters and Z min/max, `topo_elevation` returns the expected height.
2. **Elevation edit (`topo_point_elevation`):** a new Z is set for a vertex; the original survey point is unchanged, an `elev` entry appears in `topo_edits_list`, the TIN and contours are rebuilt, one `undo` restores the previous geometry; `preview: true` changes nothing.
3. **Point move (`topo_point_move` / grip drag):** changing X/Y and, separately, Z rebuilds the TIN; one drag = one Undo step; a repeated drag on the same vertex creates a second edit entry.
4. **Mouse selection and Properties:** with `display.points` enabled, clicking `+` selects the vertex, Properties shows `x, y, z`; editing the Z field is equivalent to `topo_point_elevation`.
5. **Edit log and rebuild:** after `elev` + `flip`, a new survey point is added: both edits remain in `topo_edits_list` and are applied to the new TIN; deleting an individual entry works one at a time; `topo_reset` clears all edits after confirmation and is undone with a single `Ctrl+Z`.
6. **Topology operations:** `topo_point_delete` keeps the point in the survey list but excludes it from the TIN; `topo_triangle_delete`, `topo_delete_by_line`, `topo_edge_swap` produce predictable results and refuse with a reason on invalid objects (exterior edge, breakline, non-convex pair).
7. **Breaklines and boundary:** adding a 3-point breakline forces triangles to follow it; setting a boundary trims exterior triangles; `topo_boundary_remove` restores the full triangulation; a self-intersecting boundary is rejected.
8. **Contours and volumes:** `interval` sets the contour step (`0` disables); `topo_volume` computes cut/fill between the original and design terrain and agrees with an independent grid calculation.
9. **Import/export:** CSV/PNEZD and LandXML 1.2 (points + TIN) are read with elevations and descriptions preserved; exported LandXML/CSV re-imports without losing points; the contour DXF is built from the updated contours.
10. **MCP and history:** all commands are available through `createDispatcher`/`batch` with `preview: true`, create one undo step per operation, and do not break `site_describe`, `surface_elevation`, `surface_volume`, `points_add`, `project_save`; `preview: true` changes nothing in the document.
11. **Performance and edge cases:** with 100,000 points, build, vertex selection, and editing a single point stay within budget; all refusals from 4.5 return a clear message without panicking or corrupting the model; a `.civilcraft` file with the new edits saves and reopens without loss, and old files open as before.

### Mandatory tests

- `topo_surface_builds_tin_and_rebuilds_on_point_add`
- `topo_point_elevation_stores_edit_and_undoes_in_one_step`
- `topo_point_move_updates_xy_and_z_and_properties`
- `topo_edits_persist_across_retriangulation_and_remove_edits`
- `topo_edge_swap_and_triangle_delete_refuse_invalid_picks`
- `topo_breakline_constrains_triangles_and_boundary_trims_surface`
- `topo_import_export_csv_pnezd_and_landxml_roundtrip`
- `topo_mcp_commands_preview_batch_and_undo`
- `topo_surface_large_point_count_pick_performance`

## 8. Open questions

1. **Units:** all tool coordinates are in project units (`state.units`: ft or m), as in `surface_elevation` and `points_add`; there is no internal conversion to millimetres.
2. **Grip drag mode:** by default dragging changes X/Y; `Alt` switches to changing Z (vertical mouse movement is scaled by the contour interval / view scale).
3. **Deferred `Apply`:** point edits use immediate rebuild, as in Civil 3D; the existing "Changes waiting" remains only for heavy build settings (`maxEdge`, method, `gridStep`).
4. **Edit binding:** coordinate-based (as in the current `surface-edit.js`), with tolerance `5e-4` project units; point GUIDs are not required.
5. **Format in `.civilcraft`:** extend the existing `state.surface.edits` array with `elev`/`move` entries without changing the file schema; older CivilCraft versions ignore unknown `k` values when reading (`cleanEdits` discards them on open), which preserves forward compatibility.
