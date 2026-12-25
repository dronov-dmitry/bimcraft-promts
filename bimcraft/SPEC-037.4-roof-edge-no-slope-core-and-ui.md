# SPEC-037.4. Roof edge without a slope: the `no_slope` core and the #745 UI

Status: **implemented** in PR #752 (`tz-037.1-main`, fork `dronov-dmitry/BIMCraft`).
Date: 2026-12-07; updated 2026-12-08 after porting the UI from #745.
Base: `main` with #489 ("Select roof edges clearly and edit their pitches") already merged.
Supersedes: SPEC-037.1 for the current `main`; SPEC-037.1 remains historical.
Related: #489 (gables, `defines_slope`, pitch editing), #745 (UI: triangles, `No Slope`,
drop-down), SPEC-037.2 (UI, absorbed by the #745 port), SPEC-037.3 (removing `gables`, deferred).
Russian original: `ТЗ-037.4-roof-edge-no-slope-core-current-main.md`.

> **In short.** A roof gains edges that **do not define a slope** (`Roof.no_slope`): no slope
> plane rises from them, the surface ends at them, and the neighbouring slopes give their height.
> The `.bimc` format is 22. The `roof` and `modify` commands take `no_slope`, `edit_boundary` keeps
> the state, and IFC writes a shed roof as `SHED_ROOF`. Since 2026-12-08 PR #752 also carries the
> UI from #745: slope triangles, `No Slope` / `Defines Slope`, the Properties drop-down,
> multi-edge picking and temporary dimensions. #489 is not reverted: `gables`/`gable` remain in the
> core, but `Gable Edge` is gone from the UI.
>
> **Scope.** Removing `gables` and `roof_type` is SPEC-037.3, separately. Format 22 only adds a
> field. The `ui-rune` UI is not touched: the port targets the egui desktop, which is the main one
> now.

## 0. General working rules

1. Language — English for this spec; code and strings — English.
2. Tests — only on request; CI separately. `check`, `clippy` (without `--all-targets`),
   `fmt --check`, `i18n check` are allowed.
3. Atomic commits; every commit builds and does not break existing behaviour.
4. No new dependencies and no `unsafe`.
5. Tests were not run locally (project rule); CI of PR #752 is the check.

## 1. Why this is needed

Today an edge has two states: normal (defines a slope) and gable (`gables`, stands vertically).
There is no way to make an edge simply **not define a slope**: `slopes[i] = 0` means "use the
overall `slope`", and a gable is a vertical edge, not a level one.

`no_slope` adds a third state: the edge raises no slope of its own, but does not have to be
vertical. Typical cases:

- a shed roof: only one side slopes, the other three edges are `no_slope`, and the high edge is
  level;
- a junction to a wall or a parapet: the edge stays level instead of becoming a gable;
- a hip roof with one edge without a slope.

## 2. Why Gable Edge and No Slope are the same

In the straight skeleton `gables` and `no_slope` behave identically:

- the edge's speed is 0;
- no slope plane of its own rises;
- the neighbouring slopes reach the edge the same way.

The only difference is the model field (`gables` versus `no_slope`), the label and the IFC class.
Therefore:

- the shape of the end is decided by the **neighbouring slopes**: two slopes meeting there make a
  gable, a slope running along it a level edge, a slope crossing it an inclined edge;
- a UI with one state, `Defines Slope / No Slope`, is more correct than two identical items;
- the core keeps both fields until SPEC-037.3; an edge may be **a gable or without a slope, but not
  both**;
- the UI removes `Gable Edge`, as in the final #745: an old gable edge is shown and finished as
  `No Slope`;
- removing `gables` entirely is SPEC-037.3, a separate PR with format 23 and a migration.

## 3. Model

`Roof` gains an additive field:

```rust
#[serde(default, skip_serializing_if = "Vec::is_empty")]
pub no_slope: Vec<usize>,
```

- The indices are the same as for `gables`: the outline's edges, then each courtyard's.
- Empty means every edge defines a slope, as before.
- An edge in `no_slope` is level: its height follows the neighbouring slopes; it has no slope
  plane of its own.
- `gables` and `no_slope` do not intersect.
- `slopes[i]` of a `no_slope` edge is 0 or absent.

`Model::roof_no_slope` returns a boolean vector over all edges and checks the range and duplicates.

For the UI, a draft state on a sketch line is added:

```rust
pub enum RoofEdge { NoSlope, Gable }

pub struct SketchLine {
    // …
    pub slope: Option<f64>,
    pub defines_slope: Option<bool>, // kept for commands and old data
    pub edge: Option<RoofEdge>,      // window and draft only, not in the file
}
```

`edge` is not serialized into `.bimc` and is not a command field: the window sends it on Finish as
`no_slope_lines` / `gable_lines` (line numbers), and the roof stores `no_slope` / `gables`.

## 4. Geometry

- `Model::roof_faces` / `roof_faces_indexed`: `no_slope` edges move at speed 0, as gables do;
  they have no face of their own.
- `roof_faces_by_edge`, `roof_pitch_summary` and `roof_with_pitch` exclude `no_slope` from the
  "defining a slope" set: changing the overall slope does not change their `slopes`.
- `roof_prisms`, areas, volumes, sections, 3D and IFC read the same geometry; there are no separate
  rules for `no_slope`.
- The overhang of a level edge is the same as an ordinary edge's.
- Slope triangles are sketch graphics only: they never reach a plan, a sheet, a PNG, a PDF or IFC.

## 5. `Model::check` validations

Errors naming the edge:

- `no_slope` on an extrusion roof;
- an index out of range;
- an edge named twice;
- an edge both in `gables` (or among the automatic `gable` ends) and in `no_slope`;
- `slopes[i] > 0` on a `no_slope` edge.

This PR has no separate "all edges without a slope" error; such a roof is not made by the standard
commands, and the geometry/skeleton reports an impossible surface.

## 6. Commands

- `roof {…, no_slope?: [edge, …]}` — create a roof with level edges.
- `modify {id, no_slope: [edge, …]}` — replace the list; an empty list gives every edge its slope
  back.
- `edit_boundary` keeps `no_slope` by geometry (`sketch::along`), including when an edge is cut in
  two.
- `roof` and `edit_boundary` also take `no_slope_lines` and `gable_lines` — sketch line numbers
  (0-based). This is the window's path: a line cut in two gives the state to both edges, and an
  explicit `slopes[i]` of such an edge is set to 0.
- `dormer` makes its ends as before, with an empty `no_slope`; #489 behaviour is unchanged.
- `gables`/`gable` stay as they were; adding an edge to `no_slope` does not remove them
  automatically, and the conflict is rejected by validation.

## 7. Compatibility and format

- `FORMAT` is raised from 21 to 22.
- A file of 21 has no `no_slope`: it reads as "every edge defines a slope", with no migration step.
- A file of 22 is refused by older builds by format number, as any newer file is.
- Computed geometry is not stored in `.bimc` — only `no_slope`; `RoofEdge`/`edge` is window state
  only.

## 8. Import and IFC

- IFC/Revit import: new `Roof`s are created with an empty `no_slope`; the imported roof's shape
  does not change.
- IFC export: a roof with one slope is still `SHED_ROOF`; the check
  `r.gable || !r.gables.is_empty()` remains for gables. The other classes do not change.
- Roof-level classification (`roof_type`) is not in this PR; it is SPEC-037.3.

## 9. Files changed

Core:

- `crates/core/src/model.rs` — the `no_slope` field, `roof_no_slope`, geometry, checks, format 22.
- `crates/core/src/commands.rs` — `roof`, `edit_boundary`, `dormer`, `no_slope_lines` /
  `gable_lines`, `edges_along`, `clear_slopes`, command documentation.
- `crates/core/src/sketch.rs` — `RoofEdge`, `SketchLine.edge` (not in the file and not in a
  command), `defines_slope` kept for compatibility.
- `crates/core/src/ifc.rs` — `SHED_ROOF` for a shed roof.
- `crates/core/src/import.rs` — an empty `no_slope` in roofs it creates.
- `crates/core/src/roof_slopes_tests.rs` — tests for a level edge, conflicts and save/open.
- `crates/core/src/tests.rs` — format 22.

UI (egui):

- `crates/ui-egui/src/canvas.rs` — edge picking in Modify, Ctrl/Cmd/Shift, temporary dimensions of
  a picked line/edge, selection drawing.
- `crates/ui-egui/src/properties.rs` — the `Slope` drop-down (`Defines Slope` / `No Slope`), the
  `Degrees` field, the shared state of several edges, Mixed.
- `crates/ui-egui/src/sketch.rs` — `RoofEdge` in the sketch, slope triangles, `No Slope` /
  `Defines Slope` on the sketch ribbon, `Edit Boundary` opening in Modify.
- `crates/ui-egui/src/contour.rs` — `no_slope_lines` / `gable_lines` for new roofs, courtyards and
  islands on Finish.
- `crates/ui-egui/src/lib.rs` — the `NoSlope` / `DefinesSlope` tools, multi-edge picking, the old
  `Edit roof pitches` mode removed.
- `crates/ui-egui/src/icons.rs`, `draw.rs`, `orbit.rs` — support for the new UI.
- `crates/ui-egui/src/roof_edges.rs` — **deleted**: the old `Edit roof pitches` mode is replaced
  by the #745 UI.

Documentation and translations:

- `docs/areas/levels-walls-roofs.md`, `docs/areas/quantities.md` — `no_slope` and the new UI.
- `translations/*` — regenerated after the new UI strings.

## 10. UI from #745 (ported 2026-12-08)

- A slope triangle on every sketch line that defines a slope; no triangle on `No Slope` or a gable.
- `No Slope` and `Defines Slope` in Shape Editing and in the sketch's `Roof Edges` panel.
- A click on a roof edge in Modify picks it; Ctrl/Cmd adds or removes, Shift adds the range.
- Properties shows `Slope` (Defines Slope / No Slope) and `Degrees` for the picked edge or several
  edges; Mixed when the values differ.
- Temporary dimensions of the picked line: its length and its distances to parallel edges; typing
  a number changes the line, and the neighbouring lines follow so the loop stays closed.
- `Edit Boundary` on a roof opens in Modify; the edges are ready to pick and drag.
- `Gable Edge` is gone from the UI; old `gables` are read and finished as `No Slope`.
- The old `Edit roof pitches` mode and `roof_edges.rs` are removed.

## 11. Test plan

1. An ordinary roof without `no_slope` keeps its shape, areas and volumes.
2. A `no_slope` edge: its height is constant; it has no plane of its own; the neighbouring slopes
   meet it.
3. A shed roof: the south edge slopes, the other three are in `no_slope`; the high edge is level;
   IFC is `SHED_ROOF`.
4. Turning `no_slope` on and off restores the previous shape.
5. A courtyard edge in `no_slope` stays a courtyard edge.
6. `gables` + `no_slope` on one edge is an error naming the edge.
7. `slopes[i] != 0` on a `no_slope` edge is an error.
8. An index out of range and a duplicate are errors naming the edge count.
9. `edit_boundary` keeps `no_slope`, including on one half of a split edge.
10. Save/open: an old file of 21; a new file of 22 with `no_slope`.
11. Undo/redo of toggling `no_slope`.
12. 3D, plan, section, IFC and areas agree with an ordinary roof.
13. UI: triangles, `No Slope` / `Defines Slope`, multi-edge picking, the drop-down, `Degrees`,
    temporary dimensions, `Edit Boundary` in Modify.

PR #752 adds tests for items 2, 3, 6–8 and 10. For the UI:

- the picked-sketch-line test uses the `Degrees` field;
- `tests.rs` and `tests/shape3d.rs` use `No Slope` / `Defines Slope` instead of `Gable Edge`;
- tests of the old `Edit roof pitches` mode and the old checkboxes are removed;
- the three `no_slope` tests that the merge duplicated from #745 are removed.

Tests were not run locally (project rule); CI is the check.

## 12. Local checks

Run:

- `cargo check -p bimcraft-core -p bimcraft-ui-egui`;
- `cargo check -p bimcraft -p bimcraft-cli`;
- `cargo clippy -p bimcraft-core -p bimcraft-ui-egui` (without `--all-targets`);
- `cargo fmt --check`;
- `bimcraft-i18n check .`.

Not run:

- `cargo test` — project rule;
- `cargo build` and the window — project rule;
- `scripts/debug.sh` — absent from the session root (`BIMCraft-037.4/scripts/debug.sh`).

## 13. Not in this PR

- Removing `gables`/`gable`, format 23, the migration and `roof_type` — SPEC-037.3.
- A parapet, a wall under a gable, separate end geometry.
- Changing `slope: 0` behaviour (a flat roof).
- The `ui-rune` UI; the port targets the egui desktop.

## 14. Acceptance criteria

- [x] `Roof.no_slope` and format 22.
- [x] Level-edge geometry; ordinary and gable edges did not change.
- [x] `roof`/`modify`/`edit_boundary` with `no_slope`.
- [x] `no_slope_lines` / `gable_lines` for the window.
- [x] Checks for the range, duplicates, the `gables` conflict and an edge's own slope.
- [x] IFC `SHED_ROOF`; import does not change the shape.
- [x] Save/open: 21 reads, 22 saves.
- [x] UI from #745: triangles, `No Slope` / `Defines Slope`, the drop-down, `Degrees`,
      multi-edge picking, temporary dimensions.
- [x] The old `Edit roof pitches` mode is removed; `Gable Edge` is gone from the UI.
- [x] Translations regenerated.
- [ ] CI for PR #752 is green: **not run yet** on the new commit; the PR shows `CONFLICTING`, and
      the branch is 195 commits behind `main`. A merge of current `main` is needed.

## 15. PR #752 state (2026-12-08)

- Branch: `tz-037.1-main`, fork `dronov-dmitry/BIMCraft`.
- Pushed commits: `aca5047b` (the UI port), `9437eb05` (removing the duplicate tests).
- GitHub reports `mergeable: CONFLICTING` / `mergeStateStatus: DIRTY`: the base `main`
  (`a5be1c29`) has moved on and the PR branch is 195 commits behind. This state existed before the
  UI port; the port neither created nor fixed it.
- No new CI run was created for `9437eb05` (there are no checks on the commit). After merging the
  current `main` and resolving the conflicts, the branch must be pushed again and CI awaited.

## 16. Risks

| Risk | Answer |
|---|---|
| `no_slope` and `gables` duplicate each other | Both remain until SPEC-037.3; a conflict on one edge is forbidden; `Gable Edge` is gone from the UI |
| All edges `no_slope` | There is no separate check; it is not made by the standard commands, and the geometry reports it |
| Old builds and format 22 | Refused by format number, with no silent loss |
| UI in Rune | Not included; the port targets the egui desktop |
| IFC classification | By geometry and `gables` for now; `roof_type` is in 037.3 |
| The PR branch is behind `main` | A merge of current `main` and conflict resolution are needed before CI |
