# SPEC-037.2. Roof edge: an interface of "defines a slope / does not"

Status: **implemented** in PR #745 (`tz-037.2`, fork `dronov-dmitry/BIMCraft`), on top of
SPEC-037.1 / PR #688. SPEC-037.3 is deferred.
Date: 2026-11-30; updated 2026-12-06.
Base: `main` after SPEC-037.1 (`.bimc` format 22); PR #489 is not used and not required.
Split from: SPEC-037; core — SPEC-037.1; continuation — SPEC-037.3 (deferred).
Project: BIMCraft 031 (Rust): `crates/core/src/model.rs`, `crates/core/src/sketch.rs`,
`crates/core/src/commands.rs`; UI — `crates/ui-egui/src/{sketch.rs,canvas.rs,properties.rs,lib.rs,draw.rs}`.
Related: SPEC-037.1 (the `no_slope` core), SPEC-037.3 (model simplification, deferred), SPEC-031 (areas).

> **In short.** A roof edge asks one question for the user: does it define a slope or not? The
> interface offers **Defines Slope / No Slope**, and each edge has its own degrees. In the footprint
> sketch, edges that define a slope carry a triangle; Edit Boundary starts in **Modify**; a picked
> edge shows temporary dimensions. Several edges picked at once (`Ctrl`/`Cmd`, `Shift`) take one
> change together.
>
> **Important.** Gable Edge is gone from the interface: geometrically it was the same as No Slope.
> A gable end is no longer a separate state — it comes from two slopes meeting at an edge without
> one. The core still keeps `gables`/`gable` for old files and IFC; the UI never creates them.
> Removing them is SPEC-037.3, a separate task.

## 0. Ground rules

1. Language — Russian for the spec; code and strings — English; window strings — `msg!`/`t()`.
2. Tests — only on request; CI separately. `check`, `build`, `clippy` (without
   `--all-targets`), `fmt --check`, `i18n check` are allowed.
3. **Atomic commits.** One commit — one logically complete change; unrelated changes are not mixed.
   Every commit builds and does not break existing behaviour.
4. Before a commit — `git diff` and `git status`; no build artefacts, temporary files or other
   people's changes.
5. After a push — wait for a green CI; on failure find the cause, fix it in a separate atomic
   commit and repeat until a successful run.
6. No new dependencies; no `unsafe`.
7. Tests were not run locally in this task (the project rule); CI of PR #745 is the check.

## 1. What the base gives

From SPEC-037.1 / PR #688:

| Capability | Where |
|---|---|
| `Roof.no_slope: Vec<usize>`; `.bimc` format 22 | `crates/core/src/model.rs` |
| Geometry of a level edge; errors for a conflict with `gables` and a non-zero `slopes[i]` | `roof_faces`, `Model::check` |
| `roof {no_slope}` and `modify {id, no_slope}` | `crates/core/src/commands.rs` |
| Keeping the state through `edit_boundary` | `edit_boundary` |

Already in `main` and reused:

- roof edge picking in plan (`Model::roof_edge`) and the **Defines Slope** tool;
- `SketchLine.slope` — a sketch line's own slope, carried to `Roof.slopes`;
- sketch mode, Modify, grips, `Sketch::move_end`, sketch history, `dimension_number`.

What `main` did not have and this spec adds:

- one UI state for an edge, "defines a slope / does not", without Gable Edge;
- a drop-down for that state and degrees for each edge;
- slope triangles in sketch mode;
- Modify by default when editing an existing roof's boundary;
- temporary dimensions of a picked edge, edited by numbers;
- multi-select of edges with shared properties and Mixed;
- passing sketch states into `no_slope` on Finish.

## 2. Semantic decision

An edge has **one** user-facing state:

- **Defines Slope** — the edge defines a slope (ordinary);
- **No Slope** — the edge defines none; its height follows the neighbouring slopes.

A gable end is not a state but a shape: when two slopes meet at an edge without one, the end is
gable-shaped; when a slope runs along the edge, it is level; when a slope crosses it at an angle,
the edge is sloped.

`Gable Edge` was removed from the UI because in the skeleton it produced the same geometry as
`no_slope` (speed 0, no plane of its own). The only difference was the model field and the IFC class.

Until SPEC-037.3:

- `gables`/`gable` remain in the core as legacy;
- the UI never creates them;
- an old gable edge is read and shown as **No Slope**; on Finish of the sketch it is kept as
  `no_slope`;
- shape, areas and volumes do not change.

Removing `gables`/`gable`, format 23 migration, `roof_type` and IFC type inference are SPEC-037.3,
separately.

## 3. Dependencies

Only on SPEC-037.1:

- `Roof.no_slope` and its checks;
- geometry of a level edge;
- `roof {no_slope}` and `modify {id, no_slope}`.

PR #489 is not needed: `roof_edges.rs` is absent from `main`; edge picking is built on the existing
`Model::roof_edge`, `Sketch::line_at` and the `SketchLine.edge` state.

## 4. Files changed

- `crates/core/src/sketch.rs` — `RoofEdge` (`NoSlope`; `Gable` stays for reading old roofs), the draft
  field `SketchLine.edge`, which never reaches a file or a command.
- `crates/core/src/commands.rs` — `roof` and `edit_boundary` take `no_slope_lines`/`gable_lines`
  (sketch line numbers) and carry them into `Roof.no_slope`/`Roof.gables`; helpers `edges_along` and
  `clear_slopes`.
- `crates/ui-egui/src/sketch.rs` — line states, triangles, No Slope/Defines Slope buttons, Modify
  when entering Edit Boundary, Finish of the states.
- `crates/ui-egui/src/properties.rs` — properties of the picked edge/edges: Slope, Degrees, Mixed;
  with sketch lines picked, only edge properties.
- `crates/ui-egui/src/canvas.rs` — picking one and several edges, Defines Slope/No Slope, highlight,
  temporary edge dimensions, numeric editing.
- `crates/ui-egui/src/lib.rs` — `DefinesSlope`/`NoSlope` tools, Shape Editing and Roof Edges panels.
- `crates/ui-egui/src/draw.rs` — an edge's state survives Split and Offset.
- `crates/ui-egui/src/icons.rs` — the Gable Edge icon removed.
- Tests: `crates/ui-egui/src/tests.rs`, `crates/ui-egui/src/tests/shape3d.rs`.
- Translations: `translations/ui/*`; documentation: `docs/areas/levels-walls-roofs.md`,
  `docs/areas/quantities.md`.

The `.bimc` format does not change: it stays 22.

## 5. Interface outside the sketch

- With one roof selected, **Shape Editing** has two buttons: **No Slope** and **Defines Slope**.
- **No Slope**: a click on an edge removes its slope, leaving it level.
- **Defines Slope**: a click on an edge gives it its slope again.
- One click — one Undo step; the roof stays selected.
- A click with **Modify** near an edge picks that edge:
  - `Ctrl`/`Cmd` adds or takes off an edge;
  - `Shift` adds a range from the last picked edge.
- In **Properties**:
  - the heading **Roof Edge** or **N Roof Edges**;
  - the **Slope** drop-down: `Defines Slope` / `No Slope`;
  - **Mixed** when the picked edges differ;
  - the **Degrees** field — each picked edge's own slope (blank — the roof's);
  - a change applies to every picked edge in one Undo step.
- An old gable edge is shown as **No Slope**; choosing `Defines Slope` drops the legacy gable.

## 6. Sketch mode

- A **slope triangle** — at every edge that defines a slope, at the middle of the line, its base along
  the line, its apex into the roof. An edge without a slope has none. It is the sketch's mark, not a
  model element: it never reaches a plan, a sheet, PNG, PDF, IFC or `.bimc`.
- **Roof Edges buttons**: **No Slope** and **Defines Slope**; a click on a line sets its state rather
  than toggling it. There is no Gable Edge in the sketch.
- **State in the sketch**: `SketchLine.edge` (`None` — defines a slope, `Some(NoSlope)` — does not).
  On entering Edit Boundary, the state is read from `Roof.no_slope` and matched to lines by geometry
  (`sketch::along`); legacy `gables` are read as No Slope. New lines define a slope by default.
- **Finish** carries `no_slope_lines`/`gable_lines` into `Roof.no_slope`/`Roof.gables`; for old
  gables `gable_lines` is empty, so they are kept as `no_slope`. One Finish press — one step of the
  model's Undo.
- **Ctrl+Z in the sketch** returns the lines, their states and the triangles.
- **Modify by default**: Edit Boundary on an existing roof (`Of::Edit`) opens in Modify; a new
  footprint (`Of::Roof`) still starts with Boundary Line. Edit Roof Profile already opened in Modify.
- Outside the sketch no triangles are drawn.

## 7. Temporary edge dimensions

- In Edit Boundary/Modify, a click picks one line; beside it temporary dimensions appear:
  1. the edge's length (for an arc, along the arc);
  2. distances to the nearest parallel edges of the outline/courtyards on either side.
- If there are no parallel edges — only the length. An edge shorter than about 24 px shows none.
- A click on a number starts typing; `Enter` applies, `Esc` cancels.
- **Length**: the far end moves along the line and the joined lines follow; a negative length or a
  break in the loop is refused, with the error shown.
- **Distance to a parallel edge**: the edge moves square to itself and the joined lines extend or
  trim.
- After applying, the edge stays picked, the numbers are recalculated and the triangle moves at once.
- Each applied number — one step of the sketch's Ctrl+Z; the model does not change before Finish.
- An edit that breaks the loop or makes it self-intersect is rolled back, the sketch error is shown,
  and later edits are not blocked.
- For an arc, the length is shown, but typing a number says that an arc's length is changed by its
  grips.
- With several lines picked there are no numbers — the highlight and edge properties remain.
- Temporary dimensions exist only in roof-sketch mode; the ordinary plan, a sheet, PNG/PDF/IFC have
  none, and `.bimc` never stores them.

## 8. Test plans

1. In sketch mode a triangle is on every edge that defines a slope; an edge without one has none.
2. A **No Slope** click removes the triangle; a **Defines Slope** click brings it back.
3. Finish carries the state into `Roof.no_slope`; entering Edit Boundary again shows the same states
   and triangles.
4. Adding, trimming, moving a line and Undo recalculate the triangles.
5. Triangles never reach a plan, PNG, PDF, IFC or `.bimc`.
6. Edit Boundary opens in Modify; a line is drawn after Boundary Line is enabled.
7. A picked edge shows its length and distances to parallel edges.
8. Typing a length moves the end, the joined lines follow, the loop stays closed, the triangle moves.
9. Typing a distance moves the edge square to itself, the loop stays closed.
10. Esc cancels typing; every number is one Undo step; a broken loop changes no model.
11. Multi-select with `Ctrl`/`Cmd`/`Shift`: Properties shows the edges, Mixed, and applies changes to
    all of them; one Undo step.
12. An old roof with `gables`: gable ends show as No Slope and become `no_slope` on Finish; the shape
    does not change.
13. Degrees per edge: **Degrees** in Properties changes only that edge's `slopes[i]`; after
    Finish/another Edit Boundary the value is kept.
14. SPEC-037.1 core regressions: areas, volumes, Undo/Redo, save/open.

Tests were not run locally; CI of PR #745 is the check.

## 9. i18n and documentation

- Strings: `Defines Slope`, `No Slope`, `Degrees`, `Mixed`, `Roof Edge`, `N Roof Edges`, tool tips.
- `docs/areas/levels-walls-roofs.md` — one edge state, how a gable end comes about, triangles,
  Modify by default, edge dimensions, multi-select, degrees per edge.
- `docs/areas/quantities.md` — a level edge counts like any other.
- Translation catalogs regenerated only for the affected strings; `cargo i18n check` passes.

## 10. Acceptance criteria

- [x] Gable Edge removed from Shape Editing, Roof Edges and the drop-down.
- [x] Defines Slope / No Slope on the panels and in Properties; Mixed for several edges.
- [x] Each edge's own degrees.
- [x] Slope triangles in sketch mode, and a click turning the state.
- [x] Edit Boundary opens in Modify by default.
- [x] Temporary edge dimensions and numeric editing, one sketch Undo step.
- [x] Multi-select of edges with `Ctrl`/`Cmd`/`Shift`, one change for all.
- [x] Triangles and dimensions never reach 3D/plan/section/IFC or `.bimc`.
- [x] Old gables are read as No Slope and kept as `no_slope` when edited.
- [x] i18n and documentation.
- [ ] Tests of §8 — written/updated; not run locally, CI separately.

## 11. Resolved questions

1. A separate Roof Edge tool is not needed: there are two buttons (No Slope/Defines Slope) and a
   list in Properties.
2. The triangle is an outline, its base along the edge, its apex into the roof.
3. Length and distances to the nearest parallel edges are enough; angles and end coordinates can
   come later if needed.
4. Gable Edge is not kept as a state of its own: it duplicated No Slope.
5. `gables`/`gable` stay in the core as legacy until SPEC-037.3; the UI never creates them.
6. SPEC-037.3 is deferred: it gives model cleanup, format 23 and `roof_type`, but does not change
   geometry.

## 12. Definition of Done

- [x] UI, sketch mode, Modify by default, temporary dimensions and degrees per edge.
- [x] One user-facing state, Defines Slope / No Slope.
- [x] Multi-select and Mixed.
- [x] i18n and documentation.
- [ ] CI of PR #745 is green (checked separately).
- [ ] SPEC-037.3 is a separate task, not part of this PR.

## 13. Relation to SPEC-037.3

SPEC-037.3 removes `gables`/`gable` from the model, raises the format to 23, adds `roof_type` and
moves the IFC class to the roof level. The current UI does not depend on it: it already works with a
single state. Until 037.3, old files with gables are supported through the legacy fields.
