# SPEC-042. Picking model elements by a schedule row in all open views

Status: **draft**, implementation required
Date: 2026-11-26
Project: BIMCraft 036 (Rust; branch `feat/project-units-formats`, `40ddbf55`).
Key locations: `crates/ui-egui/src/lib.rs` — `schedule()` :7726, row highlighting :7770,
the `Label` cell with `Sense::click` :7793, `picked` :7796–7798, `pick_up` :7814, `shown_schedule()` :7713,
`view_body` → `self.schedule(ui)` :2788; `crates/ui-egui/src/canvas.rs` — `pick_up` :3326
(Shift removes :3331, Ctrl adds :3333, otherwise replaces :3340), `clicked_at` :1803
(returns `None` in a passive view), `lit` :2921; `crates/ui-egui/src/dock.rs` — `view_pane` :1330,
`passive = true` :1342, `ui.disable()` :1344, activation by click :1350, `arrange_views` :1017,
`Arrange::Tile` :1053, floating window :1247; `crates/core/src/schedule.rs` — `Table` :108,
`Table::ids` :112, `table()` :1389, merging of grouped rows :1435–1468;
`crates/ui-egui/src/section.rs` — `tints: self.lit_selection()` :242, `tinted_selection` :350;
`crates/ui-egui/src/orbit.rs` — `lit_ids` :1743, `tinted_selection` :2124, rooms :2261;
`crates/ui-egui/src/groups.rs` — `lit_selection` :177; `crates/ui-egui/src/retained.rs` —
`Tinted.selected` :329, repaint on selection change :387; test :890 in `crates/ui-egui/src/tests.rs`;
layout helper :390 in `crates/ui-egui/src/tests/dock.rs`.
Related: SPEC-041 (schedules and their categories), SPEC-027 (tiling, splitting and floating view windows),
SPEC-017 (element selection and `Tab`), SPEC-019.2 (panel context menu), SPEC-040 (interface rules).
Task type: interface behaviour. The core, the model, `.bimc`, `FORMAT`, commands, CLI/MCP and exports do not change.

> **In short.** A click **anywhere on a schedule row** — on text, a number, an empty cell, the gap
> between columns and the strip on the right — picks **all elements of that row** (a grouped row
> has several). The selection is model-wide: **every open view** shows it — plan, ceiling plan,
> section, elevation, 3D — including neighbouring windows in Split/Tile and freely floating ones.
> In Split/Tile **one** click on a row in an inactive schedule both activates it and immediately
> picks the elements (now the first click only activates the view). The highlight appears in all
> views in the same frame: the pick is applied after all view windows are drawn and before the
> panels, and then a repaint is requested. The semantics are the same as on the canvas: a plain
> click replaces, **Ctrl** adds, **Shift** removes. No zoom, no automatic view switch and no
> picking of elements hidden in a view. The core is untouched: `schedule::Table::ids` already
> returns the elements of each row, including several for a grouped one.

## 0. General working rules

1. The language is Russian; code, comments and strings are English; window strings go through `msg!`/`t()`.
2. Tests only on request; CI separately. `check`, `build`, `clippy` (without
   `--all-targets`), `fmt --check`, `i18n check` are allowed. The tests below are described but are
   not run without a separate request.
3. **Commits are atomic.** One commit — one logically complete change: (a) the row click area and
   its behaviour, (b) one click in an inactive Split/Tile window, (c) the shared frame and repaint,
   (d) tests, (e) documentation. Do not mix unrelated changes.
4. Before a commit — `git diff` and `git status`; do not capture build artefacts, temporary files
   or other people's changes.
5. After a push — wait for a green CI; on failure find the cause, fix it in a separate atomic
   commit and repeat until the run succeeds.
6. No new dependencies; no `unsafe` is added.
7. **`FORMAT` is not bumped.** The selection is window state, not model state; it is not written to
   the file.
8. `.md` files in the project follow the project language; this specification is a personal
   document, so it is written in Russian.

## 1. The problem

### 1.1. What already works (do not redo)

| What | Where | Behaviour |
|---|---|---|
| Click on cell text | `lib.rs:7793–7798` | `picked = Some((ids.clone(), modifiers))`, then `self.pick_up(ids, mods)` :7814 |
| The selection is model-wide | `BimApp::selection` | shared by all views; `open_sheet` does not reset it |
| Semantics | `canvas.rs:3326` | a plain click replaces, Ctrl adds, Shift removes |
| The row is highlighted | `lib.rs:7770` | `selected` = "at least one id of the row is in the selection", the `row_color` strip :7773 |
| Row elements | `schedule::Table::ids` :112 | one id for a regular row, several for a grouped one (`table()` :1435–1468) |
| Plans show the selection | `canvas.rs:2921` | `lit` = hover + selection; rooms by outline |
| Sections and elevations | `section.rs:242`, `:350` | `lit_selection`/`tinted_selection` in the tints |
| 3D | `orbit.rs:1743`, `:2124`, `:2261` | tint, rooms as transparent bodies |
| Groups | `groups.rs:177` | `lit_selection` also lights group members |
| Plan cache | `retained.rs:329`, `:387` | changing `selected` recolours vertices without rebuilding |
| The selection survives a view change | test `tests.rs:890` | plan → 3D → schedule → plan |

So "a click on a row picks an element" **already exists**, and open views draw `self.selection`.
The task is to close the gaps below, not to build the mechanism from scratch.

### 1.2. Gaps

| What | Now | Consequence |
|---|---|---|
| Click area | only the `egui::Label` of each cell is clickable (:7793) | a click on a number still works, but **an empty cell, the 28 px gap between columns and the strip on the right are not clickable**, even though the row is highlighted as a whole |
| Inactive Split/Tile window | `view_pane` draws a view with `ui.disable()` and `passive = true` (:1342–1346); `clicked_at` returns `None` in a passive view (:1803) | in a tile **the first click on a row only activates the schedule**; no pick happens, a second click is needed — it looks like "the click does not work" |
| Activation instead of action | `dock.rs:1350` | a click on empty space and a click on a row are indistinguishable: both merely open the view |
| Neighbouring view in the same frame | `pick_up` is called **mid-frame**, inside the schedule drawing (:7814) | windows drawn before the schedule show the old selection, those drawn after show the new one: the frame is inconsistent |
| A row with several elements | a grouped row already carries several ids | the behaviour is not specified and not covered by a test; easy to break when editing the click |
| Several rows | Ctrl/Shift work through `pick_up` | not covered by a test for a click on an empty spot of a row |
| Clickability hint | no cursor and no hover highlight on a row | a striped row looks static, the user does not know it can be clicked |
| Context menu | bound to each cell (:7799) | a right click on a gap/an empty cell does not open the menu |

### 1.3. What is out of scope

A view on a sheet (`Sheet::Paper`) draws the placed view as a raster image (`paper.rs:94`), so
a row click on a schedule **on a sheet** is not part of this spec: a double click on it, as now,
opens the schedule itself. Plans, sections and 3D placed as viewports do not show the selection
inside the picture — that is a separate task, if needed.

## 2. Goals

1. **The whole row is the click target.** A click anywhere on the visible strip of a row (text,
   number, empty cell, the gap between columns, the strip to the right of the last column within
   the table) picks all elements of the row. The heading row and the totals row are not clickable.
2. **Several elements.** A grouped schedule row picks **all** its elements; a Ctrl-click on another
   row adds its elements to the selection (union), a Shift-click removes them. A plain click
   replaces the selection with the elements of this row — as on the canvas (`pick_up`).
3. **All open views.** After the click every open view shows the selection: plan, ceiling plan,
   section, elevation, 3D — in tab mode, in Split, in Tile and in freely floating windows;
   active and inactive (passive) windows alike.
4. **One click in a tile.** In Split/Tile a click on a row of an inactive schedule **both activates**
   the schedule **and immediately picks** the row elements. No second click is needed.
5. **One frame.** A pick made by a schedule row is applied once after all view windows are drawn
   and before the panels; no view is left in the frame with an old selection while another has
   a new one. After applying, `request_repaint()` is called so that the frame is redrawn.
6. **Hint.** Over a clickable row — a `PointingHand` cursor and a faint hover highlight;
   the selected row is highlighted as now. The striping (odd/even) is preserved.
7. **Feedback.** A schedule row is highlighted when its elements are selected (including when
   selected by a click in the plan, section or 3D) — this already exists and is preserved.
8. **Context menu.** A right click anywhere on a row opens the same menu as on cell text;
   the selection does not change (as now: only the chosen menu item changes it).
9. **No unsolicited navigation.** No zoom, `Zoom to Fit`, opening a new view, camera movement or
   auto-reveal. An element hidden in a view (V/G, crop, View Range, filter, phase) stays selected
   in the model but is not drawn in that view — this is normal, not an error.
10. **The core does not change.** `schedule::Table::ids`, `table()`, `table_kept()` and the table
    cache stay as they are; the selection is `BimApp` state.
11. **Accessibility does not regress.** Each cell still exposes its text and selected state to the
    accessibility tree; the row does not add a second node with the same name (otherwise
    `press("Den")` and similar tests would start failing on duplicates).
12. **No new dependencies, no `unsafe`, no changes to `FORMAT` or the project file.**

## 3. Non-goals

- Do not change the schedule table: fields, filters, sorting, grouping, totals, widths, font,
  monospaced numbers, striping and the `table_kept` cache.
- Do not add cell value editing, column resizing, row dragging or sorting by a heading click.
- Do not make schedule rows **on a sheet** clickable: a sheet stays a sheet, a double click opens
  the schedule.
- Do not change the selection semantics of the canvas, groups and Edit Group; do not expand the
  selection to the group instance if a row lists a group member (the member is lit, the group frame —
  as now through `lit_selection`).
- Do not add Shift-click range selection of rows: Shift stays "remove", as on the canvas and in
  Revit tables. Dragging across rows does not create a selection.
- Do not add "Show in view", "Zoom to element", flashing or temporary isolation.
- Do not highlight elements a view does not show, and do not open a view where the element would
  be visible.
- Do not change the behaviour of the first click in a passive **plan/section/3D**: there a click
  still only activates the view. (A click that also picks in an inactive view is a possible next
  spec, see §12.)
- Do not change commands, JSON, CLI/MCP, exports, schedule properties or the output of `elements`
  of the `schedule` command.
- Do not store the selection in the project, do not add it to undo/redo.
- Do not add an "all rows" choice, row navigation hotkeys or Enter.

## 4. Key decision

**One rectangular target per row, one `pick_up` per frame after all views are drawn.**

| Option | Consequence |
|---|---|
| Make each cell wider (a clickable `Label` over the whole cell) | gaps between columns and empty cells are still not clickable; the row remains a set of nodes, not a row |
| **One target per row over the cells** | covers text, numbers, empty cells and gaps; one row — one action; cells remain text nodes for accessibility |
| Click across the whole panel width rather than the table | a click far to the right, where there is no strip, would pick a row "out of thin air"; we take the width of the drawn strip |
| Apply `pick_up` immediately in `schedule()` | the frame is inconsistent: some windows are already drawn with the old selection |
| **Accumulate `pending_pick` and apply it after `view_windows`** | all views in the frame see either the old or the new selection; one `request_repaint` |
| Remember row rectangles in an inactive window | one click = activation + pick; no need to synthesise a click and no need to make the passive view interactive |
| Draw the passive schedule without `ui.disable()` | scrolling and the context menu would start working in an inactive window, and menu commands would change the model from an inactive view — wider than the task |

### 4.1. The row click target

In the `Grid` loop (`lib.rs:7788–7802`) the cells remain text `Label`s with the same
`WidgetInfo::selected(...)`. `Sense::click` on them can be removed or kept: if kept,
a click on text and a click on the row produce the same id set, and writing `pending_pick`
twice with the same ids is harmless; if removed, a click on text still lands in the row target.
After `ui.end_row()` for each row:

1. Collect the `union` of the rectangles of all cells of the row and expand it by half of
   `Grid::spacing` (`vec2(28.0, 6.0)`) so that the gaps fall inside the target.
2. Take the right border no less than the right border of the drawn strip (the table width), so
   that a click on the strip to the right of the last column works; the left one is the left border
   of the first cell.
3. Top and bottom — along the top and bottom borders of the row cells (they are aligned).
4. `ui.interact(rect, ui.id().with(("schedule row", index)), Sense::click())` — one node per row;
   **do not give it a name** (an empty name, no `Button`/`SelectableLabel` role with text) so as not
   to multiply duplicate names in the accessibility tree.
5. If `response.clicked()` — write `pending_pick = Some((ids.clone(), click_modifiers(ui)))`.
6. `response.hovered()` — `ui.ctx().set_cursor_icon(CursorIcon::PointingHand)` and a semi-transparent
   fill over the row (`accent` with a small alpha), the text stays readable.
7. `context::menu(&response, &groups, &mut chosen)` — once per row instead of per cell.

The heading (the first `end_row`) and the totals row get no target. If the row's `ids` is empty
(it should not be, but grouping and filters can produce an empty row), the click does nothing and
produces no error.

### 4.2. One click in an inactive Split/Tile window

`view_pane` (`dock.rs:1330`) for a passive view currently does `ui.disable()` and `passive = true`,
and after drawing creates `ui.interact(rect, "activate", Sense::click())` :1350, which only opens
the view. Added:

1. While the schedule is drawn (active or passive), it stores in `BimApp` a list of
   `(Sheet, Rect, Vec<Id>)` — the rectangle and elements of each row in screen coordinates
   **of this frame**. The list is cleared at the start of the frame so that scrolling and layout
   changes do not leave stale rectangles.
2. In `view_pane`, in the activation branch, if `sheet` is a schedule (`Sheet::Schedule`/`Sheet::Table`)
   and the click point falls inside the recorded rectangle of a row of this view:
   - `open_sheet(sheet)` (activation, as now);
   - `pending_pick = Some((ids, click_modifiers(ui)))` — the pick in the same frame.
3. A click outside rows (heading, totals, empty space) only activates the view, as now.
4. Ctrl/Shift on this first click are read the same way as on an active schedule.

Rectangles are stored only per frame and only for the view that is actually drawn; a hidden tab
cannot be clicked. The cost is one entry per row per frame, with no model traversal.

### 4.3. One frame

1. A pick **by a schedule row** is accumulated in `pending_pick` instead of a direct `pick_up`
   (line :7814). Other views keep their behaviour: their click is handled in the active view, and
   this spec does not change it.
2. After `self.view_windows(&ctx)` and before `self.palette_windows(&ctx)` in `update()`,
   `self.apply_pending_pick()` is called: if there is a pick, `self.pick_up(ids, mods)`, then
   `ctx.request_repaint()`.
3. `pick_up` still clears/extends `selection`, calls `group_pick_up` (only in Edit Group) and
   `raise_context()`. `raise_context` switches the ribbon's contextual tab — it will be redrawn in
   the next frame, which is fine.
4. The order of application is after the views, so the Properties panel, drawn later, shows the new
   selection already; the ribbon and the title update in the next frame.

## 5. Behaviour by view

| View | What happens after picking a row | Where |
|---|---|---|
| Plan, ceiling plan | elements in `lit`, room outlines; the selection is visible in the neighbouring window too | `canvas.rs:2921`, `retained.rs:387` |
| Section, elevation | `lit_selection` in the tints, including what is visible beyond the section plane | `section.rs:242`, `:350` |
| 3D | elements tinted, rooms as transparent bodies, group frames | `orbit.rs:1743`, `:2124`, `:2261` |
| Tabs | one view is visible; the others are not drawn, but the model selection is one — on switching it is there | test `tests.rs:890` |
| Split/Tile | each window draws the same `selection`; passive windows too (`ui.disable` does not hide the tint) | `dock.rs:1201–1218`, `:1330–1353` |
| Floating view window | the same as in a tile | `dock.rs:1247` |
| Sheet | the viewport/label selection — as now; the viewport contents are raster and are not tinted | `paper.rs:94` |
| Schedule | rows with any selected id are highlighted | `lib.rs:7770` |
| Project Browser | the element is highlighted in the tree if it shows the selection (unchanged) | — |
| An element hidden in a view | not drawn in that view; in others — by their rules | — |

Separately:

- **Sheet List** lists sheets, **Level Schedule** — levels. Their rows are picked in the same way
  (they are model elements and have an id), but they are not drawn in the plan/3D because they are
  not there. This is not an error; the selection is visible in the properties and the browser.
- A row of a multi-category schedule can carry elements of different categories: all are picked,
  each view shows the ones it can see.
- If a row lists a group member, the member is picked; the group frame is lit through
  `lit_selection`; in Edit Group `pick_up` works as before.

## 6. Click semantics

Mirrors the canvas (`canvas.rs:3326`) and Revit tables:

| Input | Action |
|---|---|
| Plain click on a row | `selection = row ids`; the previous selection is replaced |
| Ctrl + click | the row ids are added to the selection if not already there; already selected ones stay |
| Shift + click | the row ids are removed from the selection |
| Ctrl + click on an already selected row | nothing changes (Ctrl does not toggle, as on the canvas) |
| Click on the heading or the totals | nothing |
| Right click on a row | the context menu; the selection does not change |
| Double click on a row | the same as one click (the second click replaces with the same set) |
| Drag across rows | the selection does not change; the table does not start dragging model elements |

`click_modifiers(ui)` (`canvas.rs:1784`) reads the modifiers of the last button release — we use it
so that Ctrl/Shift on the first click in a tile are read the same way as everywhere.

## 7. Accessibility, i18n, performance

- **Accessibility.** Cells remain `Label`s with `WidgetInfo::selected(WidgetType::SelectableLabel,
  true, selected, &text)`: the `get_by_label("Den")` test and reading `toggled()` keep working.
  The new row node is only a pointer, without a name and without a button role with text, so that
  a second `"Den"` node does not appear (otherwise `press("Den")` fails on a duplicate).
  `h.get_by_label("Den").click()` clicks the centre of the cell, lands in the row target and picks
  it — the test remains valid.
- **Keyboard.** The row receives focus by a click, but arrows/Enter are not added (§3).
- **i18n.** No new strings: the row is not given a name, no tooltips or statuses are added. If a
  tooltip appears — only through `msg!`/`t()` and `cargo i18n update`.
- **Performance.** Per frame one `ui.interact` and a rectangle union per row are added — O(rows),
  with no model traversal and no table rebuild. `table_kept` is untouched; the pick changes only
  the tints (`retained.rs:387`), not the geometry. A large schedule (thousands of rows) behaves
  as now: rows outside the `ScrollArea` are not created, there are no targets for them, and that
  is normal — an invisible row cannot be clicked.

## 8. What changes in the code

| File | Change |
|---|---|
| `crates/ui-egui/src/lib.rs` | `schedule()`: cells without `Sense::click`, `WidgetInfo` stays; after `end_row` — the row target, cursor, hover, one context menu, `pending_pick`; the totals row and the heading get no target. Field `pending_pick: Option<(Vec<Id>, Modifiers)>` and `schedule_rows: Vec<(Sheet, Rect, Vec<Id>)>`; `apply_pending_pick()`; a call after `view_windows` in `update()`; clearing `schedule_rows` at the start of the frame |
| `crates/ui-egui/src/dock.rs` | `view_pane`: record row rectangles while drawing the schedule (active and passive); in the activation `ui.interact` :1350 — a hit on a row gives `open_sheet` + `pending_pick` |
| `crates/ui-egui/src/canvas.rs` | `pick_up` does not change; if needed — a shared `apply_pending_pick` helper next to it |
| `crates/core/src/schedule.rs` | **does not change** |
| `crates/ui-egui/src/tests.rs`, `tests/dock.rs` | new tests of §10, adjusting the existing :890 if needed |

Constraints:

- `schedule_rows` — only rectangles of rows drawn in this frame; if the schedule was scrolled
  (in the active window or, if scrolling is available, in the passive one), it records new
  rectangles in the same frame, so no stale coordinates remain.
- `pending_pick` holds at most one pick per frame: two clicks in one frame are impossible
  (one mouse), and Ctrl/Shift are part of one click.
- `open_sheet` on activation must not reset `pending_pick`; `tidy()` clears only ids that are no
  longer in the model (`lib.rs:2841`), and that stays.

## 9. Errors and edge cases

| Case | Behaviour |
|---|---|
| The row is empty or its `ids` is empty | the click does nothing, no error |
| A row element is deleted between the frame and the click | `pick_up` inserts the id, `tidy()` removes it in the next frame; no panic |
| A schedule without rows | no targets; a click on empty space does nothing |
| Heading/totals | no target |
| A click on a row in an inactive window outside a row | activation only |
| A click on a row with a modal dialog open | the dialog takes the input (`keys_taken`), there is no click on the views |
| A click in Edit Group | `pick_up` goes through `group_pick_up` as before; a schedule row in this mode behaves like a click on an element |
| A selection in the model while the schedule is closed | nothing happens; when it is opened the rows are highlighted |
| Scrolling the table with the button held on a row | the selection does not change until there is a click (a release without movement) |
| DPI/window scale changes between frames | rectangles are recomputed every frame |

## 10. Test plan

All tests — in `crates/ui-egui/src/tests.rs` (schedule behaviour) and `crates/ui-egui/src/tests/dock.rs`
(tiling), next to the existing ones. They are written before the code (project rule), but run only on
request. Helpers: `ids`, `find`, `browse`, `topmost`, `press`, `click_at` (a click at a screen point,
`tests.rs:220`), `click` (a click at a model point), `h.get_by_label(..).rect()`, `cells()` in
`tests/dock.rs:390`.

### 10.1. A click anywhere on a row

```rust
#[test]
fn a_click_anywhere_on_a_schedule_row_picks_what_the_row_lists() {
    let mut h = app(&format!(
        "{BOX}\nwall {{\"points\": [[4000,0],[4000,6000]]}}\nroom {{\"point\": [2000, 3000], \"name\": \"Hall\"}}\nroom {{\"point\": [6000, 3000], \"name\": \"Den\"}}"
    ));
    let den = find(&h, |e| matches!(e, Element::Room(r) if r.name == "Den"));
    browse(&mut h, "Room Schedule");
    let row = h.get_by_label("Den").rect();
    // The gap between two columns, the empty area to the right, and a blank cell all pick.
    for at in [pos2(row.right() + 12.0, row.center().y), pos2(row.left() + 1.0, row.center().y)] {
        click_at(&mut h, at);
        assert_eq!(h.state().selection, [den], "{at:?}");
    }
    // A blank cell (a multi-category schedule's Width for a room) is inside the row's union:
    // the click at the row's right edge above already covers it.
    // The heading and the totals are not rows: the first column's heading is "Number" in a room schedule.
    // If that label also appears elsewhere in the window, take the node above the table's first row.
    let heading = h.get_by_label("Number").rect().center();
    click_at(&mut h, heading);
    assert_eq!(h.state().selection, [den], "the heading changes nothing");
}
```

Exact coordinates are taken from cell rectangles; the test does not depend on the pixel layout of
a particular font. An empty cell — for example `Width` in a multi-category schedule for a room —
is part of the row's rectangle union and is checked by a click on the right part of the row.

### 10.2. A row with several elements

```rust
#[test]
fn a_grouped_schedule_row_picks_every_element_it_lists() {
    let mut h = app(&format!(
        "{BOX}\ndoor {{\"at\": [2000, 0]}}\ndoor {{\"at\": [6000, 0]}}"
    ));
    h.state_mut().session.execute("schedule", &json!({
        "name": "Doors by type", "category": "door", "grouped": true,
        "fields": ["Type", "Count"], "sort": ["Type"]
    })).unwrap();
    h.run();
    browse(&mut h, "Doors by type");
    let doors: Vec<Id> = ids(&h, "door");
    // The one grouped row's Type cell is the door's type, the same for both doors.
    let ty = match h.state().session.model.elements.get(doors[0]) {
        Some(Element::Door(o)) => o.type_name.clone(),
        _ => panic!("no door"),
    };
    let at = h.get_by_label(&ty).rect().center();
    click_at(&mut h, at);
    assert_eq!(h.state().selection, doors, "both doors of the group are picked");
}
```

### 10.3. Ctrl and Shift on rows

Extending the existing `the_selection_stays_as_views_change_and_a_schedule_shows_and_picks_it`
(:890): a plain click on an empty spot of the second row replaces the selection; Ctrl adds the third;
Shift removes. Check `h.state().selection` as a set, not by order, if `pick_up` changes it
(now — insertion order).

### 10.4. One click in a tile

```rust
#[test]
fn one_click_on_a_schedule_row_in_a_tiled_window_picks_and_activates() {
    let mut h = app(SAMPLE);
    browse(&mut h, "Room Schedule");
    topmost(&mut h, "Level 1");       // the plan is the active view
    press(&mut h, "View");
    from_list(&mut h, "Windows", "Tile Views"); // as tests/dock.rs:499
    let room = find(&h, |e| matches!(e, Element::Room(r) if r.name == "Kitchen"));
    let at = h.get_by_label("Kitchen").rect().center();
    click_at(&mut h, at);
    assert_eq!(h.state().sheet, Sheet::Schedule("room"), "the window is active");
    assert_eq!(h.state().selection, [room], "and the row is picked in the same click");
}
```

Check that `h.get_by_label("Kitchen")` exists after `Tile Views` (a passive window also draws the
accessibility tree) and that the cursor/hover are not required for the test.

### 10.5. All views show the pick

```rust
#[test]
fn a_schedule_pick_is_shown_in_the_plan_the_section_and_the_3d_view() {
    let mut h = app(&format!(
        "{BOX}\nwall {{\"points\": [[4000,0],[4000,6000]]}}\nroom {{\"point\": [2000, 3000], \"name\": \"Hall\"}}"
    ));
    let hall = find(&h, |e| matches!(e, Element::Room(r) if r.name == "Hall"));
    browse(&mut h, "Room Schedule");
    let at = h.get_by_label("Hall").rect().center();
    click_at(&mut h, at);
    assert_eq!(h.state().selection, [hall]);
    // Every open view of the project keeps it and lights it; a section is checked when the project has one.
    let mut sheets = vec![Sheet::View3D];
    sheets.extend(h.state().views.iter().copied().filter(|s| matches!(s, Sheet::Section(_))));
    for sheet in sheets {
        h.state_mut().open_sheet(sheet);
        h.run();
        assert_eq!(h.state().selection, [hall], "{sheet:?} keeps it");
        assert!(h.state().lit_selection().contains(&hall), "{sheet:?} lights it");
    }
    topmost(&mut h, "Level 1");
    assert_eq!(h.state().selection, [hall], "and back in the plan");
}
```

Plus one pixel test on the plan and one on 3D (like `retained.rs:860` and the section pixel tests):
after a click on a row an accent tint appears at the element's point; before the click — it does
not. A test for "one frame": after `h.run()` in a tile the plan and the schedule have the same
`selection` and `lit_selection()` contains the row elements; with a deferred pick the frame does
not flash the old one.

### 10.6. Right menu and edge cases

- A right click on a row gap opens the menu; an item that changes the selection works.
- A click on the heading and the totals changes nothing.
- A row with empty `ids` (if it can be constructed) does not crash.
- An element hidden in the plan (the category's V/G is off) is picked but not drawn in the plan;
  no error and no status.

### 10.7. What to run (on a separate request)

```sh
cargo test -p bimcraft-ui-egui schedule_row
cargo test -p bimcraft-ui-egui one_click
cargo test -p bimcraft-ui-egui the_selection_stays_as_views_change
cargo test -p bimcraft-ui-egui tile
```

Plus the usual project gates: `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`,
`cargo test --workspace` — per the repository rules and only on request.

## 11. Documentation and acceptance criteria

### 11.1. Documentation

- `docs/areas/schedules.md`: a paragraph — "A click anywhere on a row picks every element the row lists
  (a grouped row lists several); the selection is the model's, so every open view — plan, section,
  elevation, 3D, in tabs, split, tile or floating — shows it, and in tile one click both activates
  the schedule and picks the row. Ctrl adds, Shift removes. A schedule placed on a sheet is a
  picture and is opened by a double click, as before."
- `docs/areas/desktop.md` (the Split/Tile section): a sentence that a click on a schedule row in an
  inactive window activates it and picks immediately.
- `crates/ui-egui/CLAUDE.md`: do not change the module map — the change is in `lib.rs` and `dock.rs`,
  there are no new modules.
- `crates/core/CLAUDE.md`: unchanged.

### 11.2. Acceptance criteria

- [ ] A click on text, a number, an empty cell, the gap between columns and the strip on the right
      within the table picks all elements of the row.
- [ ] The heading and the totals row are not clickable.
- [ ] A grouped schedule row picks all its elements; Ctrl adds a row, Shift removes; a plain click
      replaces — as on the canvas.
- [ ] After the click the selection is shown by the plan, ceiling plan, section, elevation and 3D;
      in Split, Tile and floating windows — all windows, both active and passive.
- [ ] In Split/Tile **one** click on a row of an inactive schedule activates it and picks the
      elements; no second click is needed; Ctrl/Shift work on this click.
- [ ] A row pick is applied once after all view windows are drawn and before the panels; in a frame
      no view shows the old selection while another shows the new one; after applying —
      `request_repaint`.
- [ ] Over the row — a pointer cursor and a faint hover highlight; striping and the selected-row
      highlight are preserved.
- [ ] A right click anywhere on a row opens the same context menu; the selection does not change on
      a right click.
- [ ] A click on a row in the plan, section and 3D still highlights schedule rows (the reverse
      direction is not broken).
- [ ] Sheet List and Level Schedule rows are picked but draw nothing in the plan/3D — without errors
      and statuses.
- [ ] No zoom, auto-switch or view opening; elements hidden in a view are not highlighted.
- [ ] Cells still expose text and `selected` to accessibility; there is no new node with the same
      name; the existing test :890 passes (if needed — with a click on the row rectangle).
- [ ] `crates/core/src/schedule.rs`, `table_kept`, `Table::ids`, commands, JSON, CLI/MCP and exports
      are unchanged; `FORMAT` is not bumped; nothing is added to the file.
- [ ] No new dependencies and no `unsafe`; no new interface strings (or they are translated through
      `msg!`/`t()` and `cargo i18n update`).
- [ ] The tests of §10 are written (run on a separate request); `check`, `build`, `clippy`,
      `fmt --check`, `i18n check` are green.
- [ ] The documentation of §11.1 is updated.

## 12. Risks and questions

| Risk / question | Answer |
|---|---|
| The row target overlaps the `ScrollArea` and interferes with scrolling | the wheel and scrollbars are unaffected: the target is `Sense::click`, without drag; dragging across a row does nothing |
| The row target interferes with selecting text with the mouse | text in the table is not selectable with the mouse now either; behaviour does not change |
| Too wide a target on the right "eats" clicks on the panel's empty space | the right border is limited to the table width, not the panel width; behind the table a click only activates the window |
| Two schedule windows with the same row ids in one frame | `schedule_rows` stores `Sheet` together with the rectangle; the row of the view that was clicked is taken |
| `ui.interact` after the cells may "lose" to the cells | cells can be left clickable or switched to `Sense::hover()`; in both cases a click in the centre of a cell lands in the row target, and if both fire, `pending_pick` gets the same id set |
| The first click in a tile on the **plan** should also pick | out of scope: this is the general behaviour of inactive views, not of schedules; a separate spec if needed. Now the plan is activated by the first click, as before |
| Selection in a schedule on a sheet | the sheet draws the view as a picture; rows on the sheet are not clickable, a double click opens the schedule — as now (§3) |
| A row lists an element hidden in all open views | the selection exists, there is no highlight; this is expected, without messages |
| A grouped row and Edit Group | `pick_up` in Edit Group goes through `group_pick_up`; row behaviour matches a click on an element, no change needed |
| Performance on thousands of rows | there are as many targets as drawn rows; there are no rows outside the `ScrollArea` — as now |
| Should Shift be a row range | no: Shift is "remove", as on the canvas and in Revit tables; a range is a possible separate spec |

## Appendix A. What the user sees

1. The Level 1 plan and the room schedule are open — in tabs or tiled.
2. A click on the "Kitchen" row in the schedule (in a tile — on the inactive schedule window, once).
3. The row is highlighted; on the plan the room is outlined with an accent line; in 3D (if open
   in a neighbouring window) — as a transparent body; in a section — with a tint.
4. A Ctrl-click on the second row adds the second room; a Shift-click removes it.
5. A click on the heading, the totals or empty space behind the table does not change the selection.
