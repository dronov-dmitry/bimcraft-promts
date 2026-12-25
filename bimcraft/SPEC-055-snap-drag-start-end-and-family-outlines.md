# SPEC-055. Snap on move: the start and end points, and a family's outline and corners

Status: **implemented**, PR [#739](https://github.com/IPedrax/BIMCraft/pull/739), branch `tz-055`
Date: 2026-12-06 (updated after implementation)
Project: BIMCraft; implemented in `BIMCraft-055`, base `main` `f902289`; commit `0f8c81f`
Related: SPEC-017 (highlight and selection), SPEC-052 (tangent chain), SPEC-053 (instant hover highlight), TZ-006 (rotate about an anchor), TZ-017 (Tab highlight)
Task type: snap behaviour in the UI and the core; the file format is unchanged and `FORMAT` is not bumped

> **In short.** Fix two snap defects.
>
> 1. **Moving elements.** Dragging a selection with the mouse in a plan did not snap: neither the
>    press point nor the release point was attracted to geometry, and the displacement was merely
>    rounded to 10 mm. Both points must go through the same snap pipeline as the Move/Copy tool:
>    the start at the press, the end while moving and on release, with the move computed as
>    `snapped_end - snapped_start`.
> 2. **Families.** In a project plan a placed family (`Element::Component`) lent snap only its
>    insertion point (`Kind::Centre`). The family's outlines, corners, edge midpoints and holes
>    were not snap targets. In the family editor the Modify tools likewise saw only reference
>    planes and reference lines, not form outlines. Family geometry must become snap targets:
>    corners, midpoints, edges, outlines and holes, as the view draws them.

## 0. General working rules

1. Language: Russian for personal notes; code, identifiers, JSON keys and source strings are
   English; interface strings go through `msg!`/`t()`/`tf()`.
2. Tests are run only on request; CI is separate. `cargo check`, `cargo clippy` (without
   `--all-targets`), `cargo fmt --check` and `cargo i18n check` are allowed. `cargo build`,
   `cargo test` and `cargo nextest` are not run without an explicit request.
3. **Commits are atomic.** One commit is one logically complete change.
4. Before a commit, check `git diff` and `git status`; do not capture build artefacts or other
   people's changes.
5. After a push, wait for green CI; a failure is fixed in a separate commit.
6. No new dependencies; no `unsafe`; no `unwrap`/`expect`/`panic!` outside tests.
7. **The file format does not change.** No fields are added to `.bimc`, and `FORMAT` is not
   bumped. Everything needed is already in the model or is derived from it.
8. **One snap engine.** The plan, the family editor and the Move/Copy tool use the shared
   `bimcraft_core::snap` and the same priority rules. A second "magnet" in the UI is forbidden.
9. **The UI is thin.** `crates/ui-egui` reads the model and changes it only through commands.
   Snap targets and point selection live in the core; the UI passes the pointer position, the
   exclusion set and the settings.

## 0.1. Implementation result (PR #739)

Implemented in `BIMCraft-055`, branch `tz-055`, commit `0f8c81f`, PR
[#739](https://github.com/IPedrax/BIMCraft/pull/739). CI run:
[47659418578](https://github.com/IPedrax/BIMCraft/actions/runs/47659418578) (the first run; its
translation-catalog failure was fixed by `cargo i18n update` in commit `85934cc`).

**What went into the code.**

1. `bimcraft_core::snap`:
   - `snap_without(m, level, p, reach, from, square, o, under, avoid)` — the common entry point
     with a set of excluded `Id`s; `snap` and `snap_with` are wrappers with an empty `avoid`;
   - `Scene::of` and `outlines` take `avoid` and lend no points, lines, curves or outlines to an
     excluded element;
   - `Element::Component` contributes `plan_rings` (corners, midpoints, edges, holes), its symbol
     lines/dots and its insertion point; candidates are gated by `Components::envelope`, sorted
     by distance and capped at `MAX_COMPONENTS = 64`.
2. `component_geometry::Components::plan_rings(&mut self, c) -> Vec<Vec<P2>>` — outline and hole
   rings in plan coordinates without triangulation; a tilted component gives each piece's hull;
   the cache is keyed by `shape_key` and lives for one snap call.
3. Plan (`canvas.rs`):
   - `Drag::Move { base }` stores only the snapped base;
   - `BimApp::snap_without` and `snap_point_without` repeat the `snap_point` rules with `avoid`;
   - `dragged()` computes `snapped_end - snapped_start`, without `round(...)`; preview and commit
     share one delta;
   - for a move `avoid = self.selection`; for a copy (Ctrl during the drag) `avoid` is empty.
4. Family editor:
   - `FamilyEditor::snap_in_view` and the free `snap_targets` collect planes, reference lines,
     symbol lines and **visible form edges** (`family::views::outline_edges`);
   - `MoveDrag` stores `base`; `move_drag` takes `base`; a drag and a two-click Move use the
     snapped points;
   - moving forms/planes/lines are excluded through `avoid`;
   - a free point (`Kind::Free`) in a family stays the pointer's point instead of rounding to
     10 mm.
5. `editor/modify.rs`: the local `snap_to` was removed; Modify and Measure use `snap::among`
   with targets built from forms.

**Tests added in the PR.**

- `snap::tests::points_snap_to_a_components_plan_corners_edges_and_midpoints` — a component's
  corner, midpoint and edge.
- `snap::tests::snapping_avoids_the_elements_a_move_carries` — `avoid` removes a column from the
  targets; without `avoid` it is caught again.
- `tests::dragging_a_wall_corner_snaps_to_another_wall_corner` — dragging one wall corner to
  another wall corner with an exact result.

The tests were not run locally (project rule); CI runs them.

**Deliberate differences from the first draft.**

- `Drag::Move` stores only `base`, not `raw`: the raw press point is not needed for the delta or
  the preview.
- The family editor uses `outline_edges` (visible edges), without the hull outline and without
  `plan_cut`: the hull gives a false edge across a notch, and a cut line is a separate task.
- Sections and elevations are out of scope: a family's outline there depends on the cut plane.
- `MAX_COMPONENTS = 64` and the envelope gate are a performance compromise; the number can be
  raised after measurements.

**Local checks.** `cargo check -p bimcraft-ui-egui`,
`cargo clippy -p bimcraft-ui-egui -- -D warnings`, `cargo fmt --check` and `git diff --check`
pass.

## 1. The problem

### 1.1. Moving: the start and end points do not snap

In a plan there are two different paths for moving.

| Path | Where | What happens |
|---|---|---|
| Dragging a selection (Modify) | `crates/ui-egui/src/canvas.rs` | on press `Drag::Move(view.mm(o))` keeps the raw point; on move and release `dragged()` computes `round(to - from)`, rounding the **whole delta** to 10 mm. `snap_point()` is not called for the start or the end. |
| Move / Copy by two clicks | `crates/ui-egui/src/canvas.rs`, the `Tool::Move`/`Tool::Copy` branch | both points pass through `snap_point()`, then `shift_selection(from, to)`. This path works and must not regress. |
| Dragging in the family editor | `crates/ui-egui/src/editor/drag_move.rs`, `editor/views.rs` | `MoveDrag::from` is the raw press point; `delta()` returns `to - from` without snap. The editor's snap targets (`snap::among`) for an ordinary Modify were built only from planes and reference lines. |
| Moving in a section/elevation | `crates/ui-egui/src/section/tools.rs` | `cursor` snaps to drawing-plane references and to 10 mm, but not to the general model snap. |

The observable defects:

1. Pressing near a wall, column or family corner does not "stick" to the corner: the start point
   stays where the pixel was.
2. Releasing near a corner or edge does not "stick" to the target: the end point remains rounded
   to 10 mm, so corners do not meet exactly.
3. The same happens in the family editor: pressing and releasing do not snap to form outlines,
   reference lines and planes, although the two-click Move tool has targets.

### 1.2. Families do not lend snap targets

In the core `crates/core/src/snap.rs`, `Scene::of`, a placed family had only one line:

```rust
Element::Component(c) if c.level == level && near(&[c.at]) => {
    s.points.push((c.at, Kind::Centre, of));
}
```

So a family participated only through its insertion point. Yet:

- the plan draws every piece's outline (`Model::component_pieces`, `render::component`), and those
  outlines have corners, edges, midpoints and holes;
- `Model::component_marks` returns the family's symbol lines in plan coordinates;
- `Model::component_reference_lines` returns the reference lines dimensions measure to;
- the family editor already included form outlines for symbol drawing (`FamilyEditor` in
  `editor/views.rs`, `fv::outline`), but an ordinary Modify and a drag did not.

Consequently:

1. A wall, beam, dimension or moving element cannot be attached to a family corner.
2. A family outline's edge or edge midpoint cannot be snapped to.
3. A hole's outline in a family cannot be snapped to.
4. In the family editor, Move and a drag do not snap to form outlines although the forms are
   visible.

## 2. Goals

1. Snap the start point of a plan drag: the press point goes through `snap_point()` with the same
   settings as the Move/Copy tool.
2. Snap the end point of a plan drag: the current pointer position goes through `snap_point()`,
   and the displacement is `snapped_end - snapped_start`.
3. Do not "jump" on press: a zero displacement must produce a zero delta.
4. Exclude the moving selection from the **end** point's targets so an element does not attract
   itself; for a copy the originals remain targets.
5. Add project-plan snap targets from placed families: corners, edge midpoints, edges, outlines,
   holes, symbol lines and the insertion point.
6. Add family-editor snap targets from form outlines: visible edges, corners, midpoints and cut
   lines; use them in Modify and in dragging.
7. Preserve the existing behaviour of two-click Move/Copy, door/window wall-centre snapping,
   dimension lines, elevation marks, Shift/Constrain and typed input.
8. Keep markers and snap labels consistent for the new targets.
9. Do not regress performance on a plan with many families: a cheap envelope gate and a cache
   within one scene build.

## 3. Non-goals

- Do not change the `.bimc` format, `FORMAT`, IFC, schedules or takeoffs.
- Do not change the priority algorithm of existing `Kind`s (`Endpoint`, `Midpoint`,
  `Intersection`, `Centre`, `Perpendicular`, `Nearest`, etc.).
- Do not add new switches to Manage > Snaps: family outlines use the existing `Endpoint`,
  `Midpoint`, `Intersection`, `Centre`, `Perpendicular` and `Nearest`.
- Do not implement family snapping in sections and elevations in this task; a family outline
  there depends on the section plane and needs a separate decision. The current behaviour may
  remain, but it must be recorded as a known limitation.
- Do not change snap to walls, floors, ceilings, columns, beams, stairs, grids, point clouds,
  CAD imports, underlays and annotations, except for adding the moving-selection exclusion.
- Do not add a grid or step "magnet" when the user has turned those snaps off.
- Do not change 3D view or work-plane picking, except through shared code if it is affected.

## 4. Terms

- **Start point (base)** — the point a move is measured from; taken from the press point.
- **End point (end)** — the current pointer position while moving/releasing.
- **Delta** — `end - base`, passed to the `move`/`copy` command.
- **Snap target** — a point, line or curve the pointer can be attracted to.
- **Avoid** — the set of `Id`s that must not be snap targets in a given pass.
- **Family outline** — the flat `outline`/`holes` rings of a `Piece` in plan coordinates.
- **Symbol lines** — `family::Mark::Line` that a family draws in plan.

## 5. Functional requirements

### 5.1. Common snap contract

Every move path uses the same core call:

```rust
// Core: where a point lands, with elements to skip.
pub fn snap_without(
    m: &Model,
    level: Id,
    p: P2,
    reach: Reach,
    from: &[P2],
    square: bool,
    o: &Snaps,
    under: &[(P2, P2)],
    avoid: &BTreeSet<Id>,
) -> Found
```

Requirements:

1. `snap_without` is `snap`/`snap_with` plus an `avoid` filter.
2. `snap` and `snap_with` stay compatible wrappers with an empty `avoid`.
3. `Scene::of` and `outlines` receive the same filter; an element in `avoid` lends no points,
   lines, outlines or annotations.
4. `Reach` is unchanged: `point = SNAP / scale`, `line = PICK / scale`.
5. `square` (Shift/Constrain) applies to `from.last()` and `p`, as before.
6. `Found.source` for a family target is `Some(id)`; `Found.face` is `None`.
7. The `Kind` priority is unchanged: new points use existing `Kind`s.

### 5.2. Dragging a selection in a plan

#### 5.2.1. Start point

1. On `drag_started_by(Primary)`, `canvas.rs` computes:

   ```rust
   let base = self.snap_point(&model, level, &view, o, &[], false);
   self.canvas.drag = Some(Drag::Move { base });
   ```

   The final implementation stores only `base`; the raw press point is not needed.

2. `base` uses the current `snaps_now()`, including visibility, level, underlay, `Tab` wall face
   and `preferred_face`.
3. The start point **includes** the moving selection in its targets: the user must be able to
   "take" an element by its own corner, midpoint or edge.
4. If there is no target, `base` is the nearest 10 mm (`Kind::Free`), as with Move/Copy.
5. If snap is off (`Snaps::none()`), `base` is also the nearest 10 mm; this is the existing plan
   behaviour. The family editor has its own rule (see 5.5).

#### 5.2.2. End point

1. On every move and on release:

   ```rust
   let to = self.snap_point_without(&model, level, &view, q, &[base], square, avoid);
   let by = to - base;
   ```

2. `avoid` for a **move** is every `Id` in the moving selection (the same ids passed to `move`).
   The moving element must not be a target for itself.
3. `avoid` for a **copy** (Ctrl) is empty: the originals stay and are legitimate targets for
   aligning copies.
4. `from = &[base]` enables angular guides and the perpendicular from the start point.
5. `square` is `Shift` **or** Constrain, as with the Move/Copy tool.
6. If `to == base`, the delta is zero; the element does not move and no command runs.

#### 5.2.3. No jump on press

The delta is only the difference of two snapped points. Therefore:

- with a still pointer, `to` equals `base` (same position, same targets), so `by = 0`;
- the preview is built as "the original element + `by`", not "the element at `base`";
- the element does not shift by `base - raw` on press.

If the pointer moves by one pixel, `by` may jump to a target; that is the expected magnet
behaviour.

#### 5.2.4. Preview

1. The preview line is drawn from `base` to `base + by`, not from the raw press point.
2. The snap marker is drawn at `base` on press (when there is a target) and at `base + by` while
   moving.
3. The selection ghost is offset by `by` and matches the point that will be committed.
4. A distance/angle label, if present, reads `base` and `base + by`.
5. Preview and commit use the same `Found`; one point must not be drawn and another committed
   (`landed`/`on_guide` are the single source).

#### 5.2.5. Shift and Constrain

1. `Shift` keeps the move horizontal or vertical from `base` through
   `bimcraft_core::snap::orthogonal_step`, as with Move/Copy.
2. Constrain (when on in the plan) behaves like `Shift`.
3. With `square`, the end point need not be `Kind::Free`; it is chosen among targets on the
   allowed axis, with the usual `solve` priority.
4. Angular guides (`from = &[base]`) must not pull the point off the axis under `square`.

#### 5.2.6. Special move cases

Preserve the current `dragged()` logic after obtaining `by`:

1. **Dimension.** The dimension line moves only perpendicular to itself; the along-line component
   is dropped. Start/end snap applies before this restriction.
2. **Door/window.** A single door or window is additionally attracted to the middle of its wall
   stretch within `SNAP` px. This remains on top of `by`.
3. **Elevation mark.** A single elevation taken by its mark moves through `elevation::dragged`;
   `by` is already computed from snapped points.
4. **Multiple elements.** The start point uses the pressed element; the end point excludes the
   whole moving selection.
5. **Locked/computed parameters.** A command refusal leaves the model unchanged and shows the
   reason, as now; snap must not mask a refusal.

#### 5.2.7. Copy by dragging

1. Ctrl decides copy/move at release, as now.
2. For a copy, `avoid` is empty; start and end may snap to the originals.
3. After a copy, the selection is the copies; a further drag computes `avoid` from the current
   selection.

#### 5.2.8. Cancellation

1. Escape, Undo, Redo and a view/tab change cancel the drag, as now.
2. Cancellation restores both the model and the snap markers.
3. If the drag never started (a quick click), `Drag::Move` must leave no marker and run no
   command.

### 5.3. Move / Copy by two clicks

1. Both points continue to go through `snap_point()`.
2. The start point shows a marker and the target kind.
3. After the first click, `from = &[base]`; `square` is Shift/Constrain.
4. `avoid` for the second point is the moving selection for Move; empty for Copy.
5. Typed input (`typed_end`, `place_typed`) takes priority over snap: a typed length or coordinate
   fixes the point, as now.
6. `shift_selection` receives already snapped points; no second rounding of the delta.

### 5.4. Family outlines in a project plan

#### 5.4.1. Targets added

For every visible `Element::Component` on the plan's level:

1. **Insertion point** — `Kind::Centre`, as before.
2. **Outer outline** of each piece (`Piece::outline`) — a closed ring:
   - every corner — `Kind::Endpoint`;
   - every edge midpoint — `Kind::Midpoint`;
   - every edge — a line for `Nearest`, `Perpendicular`, `Intersection`.
3. **Holes** of each piece (`Piece::holes`) — the same rings: corners, midpoints, edges.
4. **Symbol lines** `family::Mark::Line` — `Endpoint` at the ends, `Midpoint` in the middle, plus
   the line.
5. **`Mark::Dot`** — `Kind::Centre`; **`Mark::Label`** — `Kind::Anchor` (as annotation).
6. **Dimension reference lines** (`component_reference_lines`) are not added to the general snap:
   they belong to dimensions, not to a free pointer.

#### 5.4.2. Where the outline comes from

Use the outline the plan actually draws:

- `Model::component_pieces(c)` / `Model::component_local_pieces(c)` — the family pieces;
- `Piece::outline`, `Piece::holes` — flat rings in plan coordinates;
- `Model::component_marks(c)` / `component_marks_in(c, detail)` — symbol lines.

Do not build an outline from a bounding rectangle: a rotated or L-shaped family's corners do not
coincide with the rectangle's.

#### 5.4.3. Orientation, mirroring, nesting

1. The outline is taken already placed: `Model::component_pieces` applies
   `component_placement` (rotation, mirroring, tilt, adaptive points).
2. For a tilted family (`!placed.upright`) the plan draws a projection; snap uses the same
   piece projection/hull as `Components::outlines`.
3. Nested families are part of the parent's pieces and are not walked separately.
4. Adaptive families: the outline is built from placed pieces; if the geometry does not build,
   only the insertion point remains.

#### 5.4.4. Visibility, level, cut

1. A family participates only if `look.shows(id)`.
2. A family participates on its own level (`c.level == level`) and in that level's plan.
3. In a project plan components are not cut by the cut plane, as in drawing
   (`project plans never cut a component`); all pieces the plan draws are taken.
4. The family plan (`family_plan`) additionally uses `plan_draws` and a cut line; that belongs to
   the family editor (5.5), not to a project plan.
5. Temporarily hidden (Temporary Hide) and Visibility/Graphics-hidden families lend no targets.
6. Families on other levels lend no targets even if their envelope crosses the cursor.

#### 5.4.5. Performance and cache

1. Before building rings, test the cheap placed envelope:
   `conservative_bounds`/`Components::envelope`/`bounds::place_component`.
2. If the envelope is farther than `reach.point.max(reach.line) + margin`, do not build rings.
3. Within one `Scene::of` build, use a local `component_geometry::Components` cache (or
   equivalent), so repeated types build once.
4. The cache method returns rings without triangulation:

   ```rust
   // component_geometry.rs
   impl Components<'_> {
       /// Placed plan rings (outline and holes) of `c`, no triangles.
       pub(crate) fn plan_rings(&mut self, c: &Component) -> Vec<Vec<P2>>;
   }
   ```

5. `plan_rings` for an upright family: `placed.place` of each `outline` and `holes` point. For a
   tilted family: the hull of the placed piece corners; holes are omitted because no single
   projection can be trusted.
6. The cache lives only for one snap call; there is no global state and no `static mut`.
7. Cap the number of rings/pieces per family and the number of families in a scene (like
   `MAX_OUTLINES`) so a plan with hundreds of families does not slow the pointer.
8. If the cap is reached, the nearest families by envelope have priority.

#### 5.4.6. Symbol lines and Detail Level

1. Symbol lines are added if the plan draws them at the current `Detail`.
2. At Coarse a family may not draw some symbols; snap must not offer something invisible.
3. `component_marks` returns lines in world coordinates; use them directly.
4. `Mark::Label` must not override geometric corners: at equal distance `Endpoint`/`Midpoint`
   win; `Anchor` behaves as annotation.

### 5.5. Family editor

#### 5.5.1. Snap targets for Modify

Previously `editor/views.rs` built `traces` only from planes and reference lines. Now:

1. For each form `f.forms[i]`, add its visible edges:
   - `family::views::outline_edges(f, &values, staged, which, i)` — silhouette and crease edges.
2. Add edges as `segments` to `snap::among`; ends and midpoints appear automatically.
3. Planes and reference lines remain `traces`.
4. Symbol lines (`Mark::Line`) remain segments.
5. The editor keeps its settings; a free point stays the pointer's point instead of being
   rounded to the project's 10 mm.

#### 5.5.2. Dragging

1. `MoveDrag` stores `base`; `base` is the snapped press point.
2. While moving:

   ```rust
   let to = self.snap_in_view(&c.staged, which, &then, raw, &[base], shift, avoid);
   let d = delta(base, to, shift);
   ```

3. `avoid` — the selected forms, planes and lines that move, so an element does not attract
   itself; for a copy `avoid` is empty.
4. `snap_in_view` is the editor's common method: it builds targets from planes, lines, symbols
   and form outlines and calls `snap::among`.
5. `delta` keeps `orthogonal_step` under Shift.
6. Preview and commit use the same delta; a zero move gives a zero delta.
7. A constraints/formula refusal leaves everything as it was and shows the reason, as now.

#### 5.5.3. Two clicks

1. Move/Copy in the editor (`modify::shift_taken`) continues through `drag_move_to`.
2. Because `drag_move_to` now receives a snapped delta, both points become magnetic.
3. Typed input and constraints are unchanged.

### 5.6. Feedback and markers

1. New targets use the existing `canvas::snap_mark` and `Kind::name()` labels.
2. A family corner is an `Endpoint` marker; a midpoint is `Midpoint`; an edge is
   `Nearest`/`Perpendicular`; the insertion point is `Centre`; a symbol point is
   `Centre`/`Anchor`.
3. During a drag, the start marker is shown while the button is down.
4. The end marker is shown while moving and fixed on release at the last `Found`.
5. A target on the moving element itself is allowed only for the start point; for the end it is
   impossible because of `avoid`.
6. A status-bar label, if present, names the target kind and element.

### 5.7. Snap settings

1. New targets obey the existing Manage > Snaps switches: `endpoint`, `midpoint`,
   `intersection`, `centre`, `perpendicular`, `nearest`, `annotation`, `angle`.
2. `alignment_guides` and `alignment_tolerance` work as before.
3. `guides_from_grids`, `mark_on_hover`, `guides_from_whole_model` are unchanged.
4. If all geometric switches are off, drag start/end behave as `Kind::Free` (10 mm in a plan; a
   free point in a family).
5. `preferred_face` (Tab) still applies; it must not cancel family snap when the pointer is not
   on a wall.

### 5.8. Typed input and other paths

1. Typed input in Move/Copy takes priority over the end snapped point.
2. Typed input in the family editor takes priority over snap.
3. Moving in a section/elevation is not in the mandatory scope; if touched, it goes through the
   shared `snap_without` with the same rules, as a separate task.
4. Rotate, mirror, scale and Offset are unchanged, apart from the general improvement of snap
   targets if they use `snap_point`.

## 6. API and data

### 6.1. Core

1. `crates/core/src/snap.rs`:
   - `snap_without(...)` with `avoid: &BTreeSet<Id>`;
   - `snap`/`snap_with` — wrappers with an empty `avoid`;
   - `Scene::of` takes the `avoid` filter;
   - `outlines` takes the `avoid` filter;
   - the `Element::Component` branch adds rings, symbol lines and points;
   - a helper for component rings.
2. `crates/core/src/component_geometry.rs`:
   - `Components::plan_rings(&mut self, c: &Component) -> Vec<Vec<P2>>`;
   - a cheap bounds query when needed.
3. `crates/core/src/model.rs`:
   - no public changes; existing `component_pieces`, `component_marks`,
     `component_marks_in` are used.
4. No new `Kind`s. No new model fields. The format is unchanged.

### 6.2. UI

1. `crates/ui-egui/src/canvas.rs`:
   - `Drag::Move { base: P2 }` instead of `Drag::Move(P2)`;
   - `moving_from()` returns `base`;
   - `dragged()` takes `base` and returns the snapped delta;
   - `snap_point_without` is called with `avoid`;
   - preview and commit use one delta.
2. `crates/ui-egui/src/editor/drag_move.rs`:
   - `MoveDrag { base, .. }`;
   - `delta(base, to, shift)`;
   - `avoid` in `move_drag`.
3. `crates/ui-egui/src/editor/views.rs`:
   - `snap_in_view(...)` — the common target builder and `snap::among` call;
   - form outlines included in `traces`/`segments`;
   - dragging uses `snap_in_view` for start and end.
4. `crates/ui-egui/src/tests.rs`, `tests/family_drag_move.rs`,
   `tests/family_handle_snap.rs` — tests.

### 6.3. File format

Unchanged. `FORMAT` is not bumped. `.bimc`, `.bimf` and `.bimt` read and write as before.

## 7. Algorithms

### 7.1. Plan drag delta

```text
on press:
    base = snap_point(model, level, view, press, [], false)
    drag = Move { base }

on move:
    square = shift || constrain
    to     = snap_point_without(model, level, view, cursor, [base], square, avoid)
    by     = to - base
    by     = door_window_adjust(by)      // existing
    by     = dimension_axis_adjust(by)   // existing

on release:
    reuse the last by
    if by == 0: nothing
    else: run move/copy
```

`avoid`:

```text
move: ids of the moving selection (same ids the command gets)
copy: empty
```

### 7.2. Exclusion filter

```text
Scene::of(..., avoid):
    for (id, e) in elements:
        if avoid.contains(id): continue
        ...
outlines(..., avoid):
    for (d, id) in near:
        if avoid.contains(id): continue
        ...
```

`in_sketch`/`editing` continues to exclude the edited element; `avoid` and `editing` combine
with OR.

### 7.3. Family rings

```text
plan_rings(c):
    if envelope(c) is outside window: return []
    rings = []
    for piece in local(c):
        if placed.upright:
            rings.push(placed.place_ring(piece.outline))
            for hole in piece.holes:
                rings.push(placed.place_ring(hole))
        else:
            rings.push(hull(placed.place_each(piece corners)))
    return rings
```

For each ring:

```text
Scene::polyline(ring, closed = true, of = Some(id))
```

`polyline` already adds `Endpoint` at corners, `Midpoint` at midpoints and `lines` at edges.

### 7.4. Priority

1. The existing `solve` rules first.
2. New targets use the same `Kind`s, so their priority is determined by type and distance.
3. At equal distance and type, prefer the actual nearest, then the lower `Id` (stability).
4. An annotation `Anchor` must not override a geometric `Endpoint` at equal distance.

## 8. Edge cases

1. **Press on empty space.** No drag starts (a selection box starts instead), so start snap does
   not apply.
2. **Press on an element with no target near.** `base` is 10 mm; the delta behaves as before, but
   the end may hit a target.
3. **Press and release without moving.** It is a click; no Move command, the marker disappears.
4. **Dragging by an element corner.** The start snaps to its own corner; this is legitimate.
5. **End point near the moving element.** Because of `avoid` the element does not attract
   itself; the nearest external target or 10 mm wins.
6. **Copy.** The originals are targets; a copy can land exactly on an original's corner.
7. **Multi-selection.** The start uses the pressed element; the end excludes the whole
   selection.
8. **Rotated/mirrored family.** The outline is taken after placement; corners match what is
   drawn.
9. **Family with a hole.** The hole gives a ring; a pointer inside the hole is attracted only to
   its edges/corners.
10. **Family that does not build.** Only the insertion point remains; no errors or crashes.
11. **Tilted family.** The outline is a projection; if holes cannot be projected correctly they
    are omitted.
12. **Temporarily hidden family.** Lends no targets.
13. **Family on another level.** Lends no targets.
14. **Several overlapping targets.** The nearest by `solve` rules wins.
15. **Snap off.** Start/end are 10 mm in a plan; a free point in a family.
16. **Shift.** The end stays on the axis from `base`; angular guides do not pull it off.
17. **Door/window.** Wall-centre attraction works after the snapped delta.
18. **Dimension.** Only perpendicular movement; snap does not override the restriction.
19. **Command refusal.** The model is unchanged; the refusal is shown; markers are cleared.
20. **Very large family.** Rings are capped; the pointer must not hang.

## 9. Performance

1. `Scene::of` runs on every pointer move; adding families must not make it quadratic.
2. Cheap gate: the placed envelope, not triangle building.
3. Cache by `shape_key` within one call: repeated types build once.
4. Cap rings/pieces and families in a scene; nearest is more important than farthest.
5. No unbounded global caches.
6. A performance test follows
   `a_sketch_in_a_big_plan_snaps_as_quickly_as_it_has_walls_near_it`: compare a plan with many
   families at two sizes, not absolute time.
7. Never call `Model::component_pieces` for every family on every frame without an envelope
   gate.

## 10. i18n

1. No new user-facing strings in the mandatory scope: existing `Kind::name()` and labels are
   used.
2. If a status message is added ("Snapped to a family corner"), it goes through `t()`/`tf()` and
   `bimcraft_i18n::msg!`, then `cargo i18n update`.
3. The core still returns English diagnostic strings; the UI translates.
4. No Russian strings in `.rs`.
5. The line-number shifts in `translations/ui/*` require `cargo i18n update`; the PR includes
   that update.

## 11. Tests

Tests are written and run by CI; locally they are run only on request.

### 11.1. Core (`crates/core/src/snap.rs`)

Implemented:

1. `points_snap_to_a_components_plan_corners_edges_and_midpoints` — a rectangular component:
   corner → `Endpoint`, edge midpoint → `Midpoint`, edge → `Nearest`, insertion point →
   `Centre`.
2. `snapping_avoids_the_elements_a_move_carries` — `avoid` removes a column's points; without
   `avoid` the same point lands on its centre.

Remaining for later:

3. `a_rotated_and_mirrored_component_snaps_at_its_turned_outline`.
4. `a_component_with_a_hole_snaps_at_the_holes_edges_and_corners`.
5. `a_component_far_off_its_insertion_point_still_snaps_at_its_edge`.
6. `a_hidden_component_lends_no_snaps`.
7. `an_off_level_component_lends_no_snaps`.
8. `a_family_symbol_line_snaps_at_its_ends_and_middle`.
9. `a_component_respects_each_snap_switch`.
10. `a_plan_with_many_components_snaps_as_quickly_as_it_has_families_near_it`.

### 11.2. Plan (`crates/ui-egui/src/tests.rs`)

Implemented:

11. `dragging_a_wall_corner_snaps_to_another_wall_corner` — press 17 mm/13 mm off a wall corner,
    release 15 mm/10 mm off another corner; the wall lands exactly on the target corner.

Remaining for later:

12. `a_drag_start_snaps_before_the_element_moves` — no jump on press.
13. `a_drag_end_snaps_to_a_family_corner`.
14. `the_moved_element_is_not_a_snap_target_of_itself`.
15. `a_copy_drag_may_snap_to_the_originals`.
16. `shift_keeps_the_drag_square_from_the_snapped_base`.
17. `move_and_copy_by_two_clicks_still_snap_both_points` (regression).
18. `a_typed_distance_wins_over_the_end_snap`.
19. `a_door_drag_still_snaps_to_the_middle_of_its_wall`.
20. `escape_during_a_snapped_drag_restores_the_model`.

### 11.3. Family editor (`tests/family_drag_move.rs`, `tests/family_handle_snap.rs`)

Remaining for later:

21. `a_selected_form_dragged_to_another_forms_corner_lands_exactly`.
22. `the_move_tool_in_a_family_snaps_to_a_form_edge`.
23. `a_moving_form_is_not_a_snap_target_of_itself`.
24. `shift_keeps_a_family_drag_square_from_the_snapped_base`.
25. `a_family_drag_with_snapping_off_keeps_its_free_point`.

### 11.4. Pixels/screenshots

26. Start and end markers are visible in the preview and match the committed points.
27. Markers are readable in the three looks (Light, Dark, Dark UI with a Light Canvas).

## 12. Acceptance criteria

1. Dragging a wall/column/family by a corner to another corner gives an exact match, not a
   remainder up to 10 mm.
2. The drag start shows a target marker and does not shift the element before the pointer moves.
3. The drag end snaps to corners, midpoints and edges, including families.
4. The moving element is not a target for its own end point; a copy may snap to the original.
5. In a plan, a placed family's snap finds:
   - outer-outline corners;
   - edge midpoints;
   - edges (Nearest/Perpendicular);
   - hole corners and edges;
   - symbol lines and their ends;
   - the insertion point.
6. In the family editor, Modify and dragging find form outlines, their corners, midpoints and
   edges.
7. Two-click Move/Copy, typed input, Shift/Constrain, door/window and dimension behaviour are
   unchanged.
8. Turning snap switches off removes the corresponding targets.
9. Hidden families and families on other levels lend no targets.
10. A plan with many families does not slow down noticeably.
11. `FORMAT` is unchanged; old files are read.
12. `cargo fmt --check`, `cargo clippy` (without `--all-targets`) and `cargo check` pass; tests
    run in CI.

## 13. File map

| File | Change |
|---|---|
| `crates/core/src/snap.rs` | `snap_without`, `avoid` in `Scene::of`/`outlines`, `Element::Component` branch, rings and symbol lines |
| `crates/core/src/component_geometry.rs` | `Components::plan_rings`, cheap bounds |
| `crates/ui-egui/src/canvas.rs` | `Drag::Move { base }`, snapped start, snapped end, `avoid`, preview |
| `crates/ui-egui/src/editor/drag_move.rs` | `MoveDrag { base }`, `delta(base, to, shift)`, `avoid` |
| `crates/ui-egui/src/editor/views.rs` | `snap_in_view`, form outlines in Modify targets, snapped drag start/end |
| `crates/ui-egui/src/editor/modify.rs` | removed the local `snap_to`; Modify/Measure use `snap::among` |
| `crates/ui-egui/src/tests.rs` | plan drag-corner test |
| `translations/ui/*` | `cargo i18n update` after the line shifts |
| `docs/areas/desktop.md` or `docs/areas/families.md` | a short snap-behaviour note, per project rules |

## 14. Work order and commits

The implementation landed as one feature commit plus one catalog fix:

1. `0f8c81f` — `Snap: a drag's start and end, and a family's plan outline` (core + UI + tests).
2. `85934cc` — `i18n: update the UI catalog after the snap changes`.

A stricter split would be: core `avoid`, core family rings, plan drag, family editor, docs/i18n.
The feature is one logical change; the catalog is a separate necessary fix.

## 15. Risks and mitigation

| Risk | Mitigation |
|---|---|
| The moving element attracts itself | `avoid` for Move; a test |
| Jump on press | delta is only `snapped_end - snapped_start`; zero when still |
| Slower plan with families | envelope gate, `shape_key` cache, caps, a two-size test |
| Duplicated target code in the editor | one `snap_in_view`/`snap_targets` for Modify and dragging |
| Outline differs from the drawing | use `component_pieces`, not a bounding box; a rotated/mirrored test remains |
| Holes of tilted families | omit when projection is unreliable; documented |
| Hidden families | `look.shows`, as for walls |
| Move/Copy regression | a separate regression test for both points remains to be added |
| Typed input overridden by snap | typed input keeps priority |
| Different rules in plan and family | shared `bimcraft_core::snap` and the same `Kind` order |

## 16. Open questions

1. Should family snapping in sections/elevations be included later? Default: no; it is a separate
   spec because of the cut plane and cut geometry.
2. Should `component_reference_lines` be added to the general snap? Default: no, dimensions only.
3. Should a separate "Family corner" label be shown instead of `Endpoint`? Default: no; use the
   existing `Kind::Endpoint`.
4. Should the number of rings per family be capped? Default: yes, like `MAX_OUTLINES`; choose the
   number by measurement.
5. Should `avoid` apply to the start point in a multi-selection? Default: no; the start must allow
   taking any selected element by its own corner.
6. Should the family editor include `plan_cut` rings? Deferred; `outline_edges` covers visible
   edges and corners without a false hull chord.

## 17. Summary

- Both issues are solved in one `bimcraft_core::snap` pipeline, with no second magnet in the UI.
- Drag start and end are as magnetic as Move/Copy points.
- Families are no longer just an insertion point: they lend a full outline — corners,
  midpoints, edges, holes and symbol lines.
- The family editor gets the same targets for Modify and dragging.
- The file format and existing Move/Copy, typed input, Shift and special-case behaviour are
  unchanged.
