# SPEC-050. Dragging model schedules onto a sheet, with corner snapping

Status: **implemented**, PR #724
Date: 2026-11-29; updated: 2026-12-04
Project: BIMCraft 050 (Rust; `crates/ui-egui/src/browser.rs`, `crates/ui-egui/src/paper.rs`,
`crates/ui-egui/src/lib.rs`, `crates/core/src/sheet.rs`; the `place` command is unchanged)
Source: 2026-11-29. Model schedules (Schedules/Quantities) open from the Project Browser, but the
only way to put one on a sheet is the `place` command; the browser does not drag them with the mouse.
Related: SPEC-035 (TextTable — a sheet annotation), SPEC-047 (`RS`), SPEC-049 (the file dialog).
Task type: drag-and-drop in the window. The model, `.bimc`, `FORMAT`, core commands and MCP are
unchanged; the existing `place` is used. Only read-only sheet-geometry helpers were added to the core.

> **In short.** Let a schedule row be dragged from **Project Browser → Schedules/Quantities** onto an
> open sheet. Releasing it creates a viewport at the pointer through the same `place` as before; one
> undo step; the schedule becomes the selection. While it moves over the sheet, the schedule's corners
> snap to the corners of the sheet border, the title block and the schedules already on the sheet.
> Dragging a TextTable (SPEC-035) or a panel schedule is outside this spec.

## 0. General working rules

1. The conversation is in Russian; code, comments and error strings are English; window strings use
   `msg!`/`t()`.
2. Tests run only when asked; CI runs them separately. `check`, `build`, `clippy` (without
   `--all-targets`), `fmt --check` and `i18n check` are allowed.
3. Commits are atomic: (a) payload and drag source; (b) drop target on the sheet; (c) selection and
   status; (d) tests; (e) documentation.
4. No new dependencies; no `unsafe` is added.
5. The core `place` command is unchanged; the window only passes it `sheet`, `view` and `at`.
6. Clicking a schedule row still opens its tab.
7. Corner Snap respects Object Snap (`Snaps::endpoint`), including one-point overrides (`SE`, `SO`);
   snapping is on by default.

## 1. Terms

| Term | What it is |
|---|---|
| **Model schedule** | A schedule view: `Element::Schedule`, including the seven built-in ones (`schedule::VIEWS`) |
| **TextTable** | A sheet annotation from SPEC-035 (`Element::Table`, `kind: "table"`), not a view |
| **Panel schedule** | `Element::PanelSchedule`; outside this spec |
| **Sheet** | `Element::Sheet`, open as `Sheet::Paper(id)` |

A model schedule is a view with its own size (`sheet::size`) and its own viewport. A TextTable is an
annotation created by a click on a sheet and is not a Project Browser row.

## 2. What it was before implementation

- The Project Browser's **Schedules** tab (`schedules_node`) lists:
  - the seven built-in schedules (`SCHEDULES`, `schedule::standard`);
  - the project's schedules (`Sheet::Table(id)` for `Element::Schedule`);
  - panel schedules and reinforcement details as separate groups.
- Clicking a row opens the schedule as a tab (`Act::Open(Sheet::Schedule(cat))` or
  `Sheet::Table(id)`).
- A schedule was placed on a sheet only with the command:
  ```text
  place {"sheet": "A101", "view": "Room Schedule", "at": [100, 220]}
  ```
- There was no drag-and-drop from the browser onto a sheet. The window had DnD for docks and palettes
  and for classification codes (`codes.rs`), but not for views.

After implementation schedule rows are drag sources, the sheet accepts them through
`dnd_release_payload` and runs `place`; clicking a row is unchanged.

## 3. Goals

1. Take a model-schedule row in the Project Browser and drag it onto an open sheet.
2. On release over the paper, create a viewport at the release point.
3. A built-in schedule becomes the project's, as `place` does; a project schedule is placed as it is.
4. One undo step (`place`); the new viewport is selected.
5. If the schedule is already on this sheet, do not duplicate it: say so.
6. Cancelling (Esc, releasing off the sheet) changes nothing.
7. Clicking a row still opens the schedule; dragging does not break the click.
8. While dragging, the schedule's corners snap to the corners of the sheet border, the title block
   and the schedules already on the sheet; the preview and the final `place` use the snapped position.

## 4. Non-goals

- Do not drag TextTables: they are created by a click on a sheet, not from the browser.
- Do not drag panel schedules or reinforcement details (the same mechanism can come later).
- Do not drag views to another sheet or tab; do not change existing viewports.
- Do not add multi-drag (Ctrl/Shift) — one table at a time.
- Do not change `place`, `schedule`, `sheet` or the project format.

## 5. UX

### 5.1. Source

- A row in **Project Browser → Schedules/Quantities (all)** or on the **Schedules** tab.
- Only rows that open as `Sheet::Schedule(cat)` or `Sheet::Table(id)` with `Element::Schedule` can
  be dragged.
- Panel schedules and reinforcement details are **not** drag sources.
- The pointer over a row is `Grab` (what `dnd_drag_source` does); while dragging it is `Grabbing`.
- While dragging, show the schedule's name at the pointer (ghost/label).

### 5.2. Target

- The open sheet (`Sheet::Paper(id)`).
- Hovering over the paper shows the future viewport's frame at the pointer, sized
  `sheet::size(model, schedule, scale)` (a schedule keeps its own size; no scale is needed).
- The point is the **centre** of the viewport, in paper mm; without snapping it is rounded to 1 mm;
  `place` receives `at`.
- **Snap.** If one of the schedule's four corners comes within `SNAP` (10 screen px) of a corner of
  the sheet border, the title block or a schedule already on this sheet, the schedule moves so that
  those corners coincide. The nearest candidate wins. When it fires, a marker is drawn at the corner
  taken, and the preview frame already stands at the snapped position.
- Snap respects Object Snap (`Snaps::endpoint`, the one-point `SE`/`SO` overrides). It is checked
  both while moving and on release.
- If the frame reaches past the paper, the same check and warning as `place` applies
  (`sheet::off_paper`): it is still created, and the status warns.
- With no sheet open, the drop is not accepted; the status is
  `open a sheet to drop a schedule on it`.
- Over another sheet, a palette or the ribbon, the drop is not accepted.

### 5.3. Release

1. Determine the sheet `id` and the paper point `at`.
2. Run:
   ```text
   place {"sheet": id, "view": <name or id>, "at": [x, y]}
   ```
   - built-in: `view` is the name, as in `schedule::standard`;
   - project: `view` is the id (or the name).
3. Success: the viewport `id` from the reply → `self.selection = vec![id]`; status
   `Placed <name> on <sheet>`.
4. A `place` error (already on the sheet, view not found): the status carries its text; nothing
   changes.
5. One undo step — the one `place` makes.

### 5.4. Cancel

- `Esc` during a drag cancels it; nothing is created.
- Releasing off the paper does the same.
- After a cancel, clicking the row opens the schedule again.

### 5.5. Click and drag

- Pressing and releasing without movement is a normal click and opens the schedule.
- Moving past the threshold (`DRAG_THRESHOLD`, for example 4 px) is a drag and no click fires.
- A double click on a row is as before.

## 6. Implementation

### 6.1. Payload

A new type in `browser.rs`:

```rust
#[derive(Clone, Debug, PartialEq)]
pub(crate) enum DragSchedule {
    /// One of the seven every project has, by its category.
    Builtin(&'static str),
    /// A schedule of the project's, by id.
    Schedule(Id),
}
```

`Node` gains a field:

```rust
drag: Option<DragSchedule>,
```

`Node::leaf`/`group` fill it with `None`; `view_leaf` sets `Some`:

- `Sheet::Schedule(cat)` → `Builtin(cat)`;
- `Sheet::Table(id)` only when `m.elements.get(id)` is `Element::Schedule(_)` → `Schedule(id)`;
- every other `Sheet` → `None`.

`browser_node` for a leaf with `drag`:

```rust
let id = egui::Id::new(("schedule-drag", path, &node.label));
let r = ui.dnd_drag_source(id, drag.clone(), |ui| ui.selectable_label(on, text)).response;
if r.clicked() { /* Act::Open, as before */ }
```

`path` is the tree path of the group, so identical names in different groups do not share one id.
Importantly, `dnd_drag_source` must not swallow the click; a click test covers this.

### 6.2. Drop

In `paper.rs`, in `paper_view`, after `let response = ...`:

```rust
if let Some(drag) = response.dnd_release_payload::<DragSchedule>() {
    if let Some(q) = ui.input(|i| i.pointer.latest_pos()).filter(|q| rect.contains(*q)) {
        let p = view.mm((q.x - rect.min.x, q.y - rect.min.y));
        if (0.0..=size.0).contains(&p.0) && (0.0..=size.1).contains(&p.1) {
            let (at, _) = schedule_target(&model, id, &drag, p, view.scale, snap);
            self.drop_schedule(id, drag.as_ref().clone(), at);
        }
    }
    return;
}
```

`schedule_target` returns the viewport's centre: the rounded pointer position, or the position where
a schedule corner coincides with a border, title-block or other-schedule corner.

`drop_schedule`:

```rust
fn drop_schedule(&mut self, sheet: Id, drag: DragSchedule, at: P2) {
    let (view, name) = match drag {
        DragSchedule::Builtin(cat) => {
            let name = schedule::standard(&self.session.model, cat).1.name;
            (json!(name), name)
        }
        DragSchedule::Schedule(id) => {
            let name = self.session.model.view_name(id).unwrap_or_default().to_string();
            (json!(id), name)
        }
    };
    if let Some(reply) = self.run("place", json!({"sheet": sheet, "view": view, "at": [at.0, at.1]})) {
        if let Some(id) = reply["id"].as_u64() {
            self.selection = vec![id];
        }
        // Status: "Placed <name> on <sheet>", with the warning text when there is one.
    }
}
```

- `place` already returns `id`, `at`, `scale` and `warning`; the warning goes into the status.
- Do not open the schedule after a drop; the viewport on the sheet is selected.
- Do not call `run` for a TextTable; it is another type.

### 6.3. Preview and Snap

- `paper.rs` already draws the frame of a viewport being moved; for a drag it draws a separate
  `sheet::size` frame at the (snapped) pointer, in `pal().accent`, only while the payload exists and
  the pointer is over the paper.
- The size does not change with the wheel: a schedule keeps its own size.
- Snap is computed by `schedule_target` from the schedule's four corners and the frames' corners:
  - the sheet border — `sheet::border_frame`;
  - the title block — `sheet::title_frame`;
  - schedules already placed — `placed_schedule_frames` (viewports on this sheet whose view is
    `Element::Schedule`; their `at ± size / 2`).
- The tolerance is `SNAP / view.scale` (10 screen px in paper mm); the nearest candidate wins.
- When Snap fires, a small square is drawn at the corner taken.

### 6.4. Core helpers

`crates/core/src/sheet.rs` gained read-only functions; the model, format and commands are unchanged:

- `sheet::schedule_size(m, &Schedule)` — the table size of a schedule, including a built-in one that
  has not become the project's yet;
- `sheet::title_frame(m, sheet)` — the title block's rectangle on the paper;
- `sheet::border_frame(m, sheet)` — the sheet border.

`room()` (the automatic view layout) uses the same `title_frame_of` as Snap, so the geometry cannot
drift from the drawing.

### 6.5. Sheet cache

- After `place`, `BimApp` already drops the sheet cache (as after any command). Check that
  `paper.drawn` does not show the old sheet.
- `self.paper.drag` (moving a viewport) must not be confused with DnD: DnD is an external payload,
  `papers.drag` is internal. Leave `papers.drag` alone during DnD.

## 7. Test plan

### 7.1. Drag source

1. On the Project Browser's Schedules tab, the `Room Schedule` row is a drag source
   `Builtin("room")`.
2. The project schedule `My Schedule` is `Schedule(id)`.
3. A panel schedule is **not** a drag source.
4. A reinforcement detail is **not** a drag source.
5. A click on a row without movement opens the tab, as before.
6. A double click is as before.

### 7.2. Drop

1. Sheet A101 is open; dragging `Room Schedule` onto the paper creates a viewport and an
   `Element::Schedule` appears in the model (the built-in one became the project's).
2. A project schedule's viewport points at it; no new `Schedule` is made.
3. Without Snap, `at` matches the pointer (to 1 mm); with Snap, it is the nearest position where the
   corners coincide.
4. The new viewport is selected (`selection`).
5. One undo step; `undo` removes the viewport.
6. A drop off the paper or on a palette creates nothing.
7. A drop with no sheet open gives the status and creates nothing.
8. A schedule already on the sheet gives a `place` error and no duplicate.
9. A drop whose frame reaches past the paper still creates the viewport and warns in the status.
10. Esc during a drag creates nothing.
11. A drop near a title-block corner puts the schedule corner exactly on the title-block corner.
12. A drop near a sheet-border corner puts the schedule corner exactly on the border corner.
13. A drop near a schedule already on the sheet makes the two schedules' corners coincide.
14. With Snap off (`SO`), the schedule lands at the pointer without snapping (manual check).

Automated tests in `tests/sheets.rs`: built-in and project schedules, a row click, a drop off the
paper and with no sheet, a duplicate, Esc, and Snap to the title block, the border and another
schedule.

### 7.3. TextTable

1. A TextTable does not appear in Schedules and is not a drag source.
2. Since SPEC-035 it is still created by a click on the sheet; dragging does not touch it.

### 7.4. Regression

1. `place` from Run Script/MCP works as before.
2. Moving a viewport with the mouse on a sheet still works.
3. Clicking and double-clicking in the Project Browser still work.
4. Copying and deleting a sheet, undo and redo.

## 8. Acceptance criteria

- [x] A model-schedule row can be dragged from the Project Browser onto an open sheet.
- [x] The viewport is created at the release point through `place`.
- [x] A built-in schedule becomes the project's; a project schedule is placed as it is.
- [x] A drop off the sheet or with no sheet creates nothing.
- [x] A schedule already on the sheet is not duplicated.
- [x] One undo step; the new viewport is selected.
- [x] Clicking and double-clicking a row still work.
- [x] TextTables and panel schedules are untouched.
- [x] The schedule's corners snap to the corners of the sheet border, the title block and the
      schedules already placed; the preview and `place` use the snapped position.
- [x] Tests in §7, i18n and documentation.

## 9. Risks and solutions

| Risk | Solution |
|---|---|
| DnD swallows the click | `dnd_drag_source` plus a `response.clicked()` check; a click test |
| Confusion with moving a viewport | separate states: the external payload vs `papers.drag` |
| A viewport that is too large | `place` already gives `warning`/`off_paper`; show it in the status |
| The built-in schedule is already placed | `place` refuses; the status shows the error |
| Another sheet or tab | accept a drop only on an open `Sheet::Paper` |
| Panel schedules want it too | a separate extension; not in this spec |
| Snap jerks a schedule at the edge | a 10 screen px tolerance and the nearest candidate; `SO` and Object Snap off disable it |
| A schedule snaps to its own copy | a second drop is refused by `place` anyway; no duplicate |
| Network or files | not involved |

Open questions:

1. Should a drop open the viewport's Properties automatically? Not in this spec — selection only.
2. Should a drop on a folded sheet tab switch to it? No.
3. Should the same work for panel schedules? A separate spec.
4. Should corners snap to other views on the sheet (plans, sections), not only schedules? Not for now:
   this spec snaps to the border, the title block and schedules.

## 10. Definition of Done

- [x] `DragSchedule` and the drag source in `browser.rs`.
- [x] The drop target in `paper.rs`, the `place` call and viewport selection.
- [x] The preview frame, ghost and status; Esc and releasing off the sheet.
- [x] Corner Snap to the sheet border, the title block and other schedules; the marker.
- [x] `sheet::schedule_size`, `sheet::title_frame`, `sheet::border_frame` in the core.
- [x] Tests in §7; clicking and double-clicking are not broken.
- [x] `docs/areas/desktop.md` — dragging schedules and Snap.
- [x] `cargo fmt --check`, `cargo clippy` (without `--all-targets`), `cargo check`,
      `cargo i18n check`; tests when asked or in CI.

## 11. Actual implementation

- PR: https://github.com/IPedrax/BIMCraft/pull/724, branch `dronov-dmitry:tz-050`.
- Commits:
  1. `Schedules: drag rows from the Project Browser` — `DragSchedule`, `Node::drag`, the drag source
     and a unit test of the classification.
  2. `Schedules: drop onto sheets with corner snapping` — the drop through `place`, status and
     selection, the preview, Snap, the core helpers, UI tests, documentation and translations.
- Locally: `cargo fmt --check`, `cargo check`, `cargo clippy -D warnings`, `cargo i18n check` and
  `scripts/debug.sh --non-interactive` passed. Tests were not run locally (the project rule); CI runs
  them.
