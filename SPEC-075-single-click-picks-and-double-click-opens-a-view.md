# SPEC-075: a single click picks a view and a double click opens it

- **Status:** implemented in `BIMCraft-075`; tests were not run (project rule), verification is yours
- **Date:** 2026-12-08
- **Base branch:** `main` @ `4582f76`
- **Implementation:** `BIMCraft-075`, working tree, no commit
- **Files actually changed:**
  - `crates/ui-egui/src/browser.rs` — click behaviour and highlighting;
  - `crates/ui-egui/src/tests.rs` — helpers `browse`, `browse_entry`, `browser_row`, `double_click_at`;
  - `crates/ui-egui/src/tests/browser.rs` — new tests;
  - `crates/ui-egui/src/tests/browser_delete.rs`, `family_exit.rs`, `planviews.rs`, `printsets.rs`, `sheets.rs` — updated tests.
- **Related PR:** [#664](https://github.com/IPedrax/BIMCraft/pull/664), branch `feat/project-browser-rename-f2`, head `8ac38a9`

## 1. Problem

In PR #664 the Project Browser was meant to work like this: a single click on a row only picks it, and a view opens on a double click. That behaviour was described in the PR and implemented in the branch head, but it never reached `main`.

During the merge, in commit `d96a1d17` ("Join #664"), `browser.rs` was assembled by hand: the `rename` command, F2 and in-place name editing survived, while the click-handling block was taken from `main` — the old one, where a single click opens a view immediately. Therefore current `main` has:

- `crates/ui-egui/src/browser.rs`, `browser_node`, the `row_clicked` block (lines ~833–875): a row click performs `node.act`, and for a view that is `Act::Open` / `Act::Open3D`, so it opens the view at once;
- `double_clicked()` is not used in `browser.rs` at all.

The files in the local `BIMCraft-075` folder are byte-identical to current `main`; the problem is not the download but the loss of the UI part during the merge.

The behaviour has been restored in `BIMCraft-075` with a targeted change to `browser.rs` and the tests. The requirements are preserved below, and section 5 onwards reflects the actual implementation.

## 2. Goal

Restore Project Browser behaviour where:

1. **A single click** on a view, sheet or schedule only picks the row and does not change the open view.
2. **A double click** on the same row opens the view, sheet or schedule — what a single click does today.
3. Selection, `Ctrl`/`Shift`, F2, deletion, the context menu and schedule dragging keep working as before.
4. Rows that do not open a view (types, families, links) keep their current single-click behaviour.

## 3. Terms

- **View row** — a leaf row in the Project Browser for which `Node::pick()` returns `Some(_)`, i.e. `act` is `Act::Open(Sheet)` or `Act::Open3D(_)`. It includes:
  - floor plans and ceiling plans;
  - plan views and dependent views;
  - 3D views, including `{3D}`;
  - sections, elevations and detail views;
  - schedules, including built-in ones;
  - sheets;
  - Legends rows that open the table's host view.
- **Non-view row** — every other leaf row: category types, family types, families, links, etc.
- **Row selection** — the `browser_sel`, `browser_anchor` and `browser_ren` state; it highlights the row and serves F2, Delete and print sets.
- **Opening** — calling `open_sheet(sheet)` or `open_3d(id)`, which changes the active view (`self.sheet`).

## 4. Requirements

### 4.1. A single click on a view row

A primary single click on a view row:

- makes the row the **only selected row**: `browser_sel = vec![sel]`, `browser_anchor = Some(sel)`, then `sync_browser_picked()`;
- makes the row the F2 target: `browser_ren = node.rename`;
- sets `browser_focus = true`;
- **does not call** `open_sheet` or `open_3d` and **does not change** `self.sheet`;
- performs no other row action (`Duplicate`, `Underlay`, `Place`, `Pick`, `Select`, etc.).

If a row has no `sel` (for example, a row with no selectable element), the click must not panic and must not open a view; only setting `browser_ren` and the focus, as today, is allowed.

### 4.2. A double click on a view row

A primary double click on a view row:

- performs the same selection as a single click (the row becomes the only selected one, the anchor and F2 target are updated);
- then **opens** the view: `*act = Some(node.act.clone())`, which leads to `open_sheet` / `open_3d`;
- works both for an already selected row and for a row that is already the active view (reopening is allowed and idempotent);
- does not depend on whether the first click of the pair was the first click on the row.

A double click with `Ctrl` or `Shift` held:

- opens the view;
- performs the same selection as a plain single click without modifiers, i.e. leaves only that row selected. Modifiers must not turn a double click into `Act::Choose`.

### 4.3. Non-view rows

For non-view rows the single-click behaviour **does not change**:

- a family type — `Act::Place`: picks the type and switches to the Component tool;
- a system-category type — `Act::Pick`: sets the type for the next placement;
- a link — `Act::Select`: selects the element;
- framing rows — `Act::EditFraming` / `Act::PlaceFraming`;
- other actions — as today.

A double click on a non-view row does not have to produce a new effect. It is acceptable for the action to run once (as on a single click); running the same idempotent action twice (for example, setting the same type again) is not an error.

### 4.4. Groups and headers

Clicking a group (`CollapsingHeader`: `Floor Plans`, `3D Views`, `Families`, etc.) only collapses or expands it, as today. A group is not selected, does not become an F2 target and does not open a view. A double click on a group must not open a view.

### 4.5. Empty space

Clicking empty space in the tree outside rows, as today:

- clears `browser_sel`, `browser_picked`, `browser_anchor` and `browser_ren`;
- does not open a view.

### 4.6. `Ctrl`, `Shift`, `Delete` and the context menu

- A `Ctrl`-click on a view row adds or removes it from the selection; the view does not open.
- A `Shift`-click takes a range of rows; the view does not open.
- A plain click replaces the selection with one row.
- `Delete` and `Backspace`, with the Project Browser focused, delete the selected rows, as today.
- A right click on an unselected row first selects it, then opens the context menu; the view does not open. A right click on a selected row keeps the multiple selection.
- The `Rename` / F2 item in the context menu acts on the row the menu was opened on.

### 4.7. F2 and name editing

- A single click on a view row makes it the F2 target.
- F2 with a selected row opens that row's name editor, as today.
- F2 with no selected row still falls through to the global shortcut (Floor Plan by default) and is not swallowed by the browser.
- F2 while a name is being edited selects the whole name, as today.
- `Enter` saves the name, `Esc` cancels, and an error stays in the row.
- A double click on a row must not open the name editor.

### 4.8. Dragging a schedule onto a sheet

Dragging a schedule row onto a sheet must keep working:

- pressing and moving the mouse starts a drag, not a selection or an opening;
- releasing over a sheet places the schedule;
- releasing after a drag must not count as a click or a double click and must not open the schedule;
- a plain click without movement only picks the schedule;
- a double click without movement opens the schedule.

For rows with `drag`, the double-click check must use the same "drag in progress" flag as the existing `row_clicked` check.

### 4.9. Selection and active-view appearance

- Selected rows are filled with the selection colour, as today.
- The active (open) view must be visually distinct from the selected row, so that after a single click on another view it does not look as if two rows were selected.
- With a non-empty `browser_sel`, only the selected rows are filled; the active view, if it is not selected, is marked differently. In the implementation this is a small `pal().accent` dot at the row's right edge. With an empty `browser_sel`, the active view is highlighted as before.
- For type rows, `node.on` (the type the Component tool places) is preserved: the type "in hand" remains visible.

### 4.10. Accessibility

- A single activation of a row through accesskit (`click_accesskit()` in tests) counts as a single click: selection only, no opening.
- Tests open views with the pointer: two clicks with a short interval (a double click).
- This spec introduces no new keyboard shortcuts. If a view later needs to be opened from the keyboard, that is a separate spec (for example, `Enter` on a selected row).

### 4.11. `Properties`

Properties is out of scope for this spec: it keeps showing the active view, not a selected but unopened row. Showing the selected view's properties is a separate task.

## 5. Implementation

The main change is in `crates/ui-egui/src/browser.rs`, in `browser_node` (lines ~805–900). The actual logic:

1. `view_row` is computed as `node.pick().is_some()`; this makes every `Act::Open` / `Act::Open3D` a view row, including sheets, schedules and Legends rows.
2. `on` for a view row:
   - with a non-empty `browser_sel` — only `browser_sel.contains(s)`;
   - with an empty one — `node.on`, as before.

   The formula for non-view rows is unchanged, so the type "in hand" (`node.on`) remains visible.
3. When a view row is active but not selected, a small `pal().accent` dot is painted at its right edge, so the open view is not confused with the selected row.
4. Click and double click are computed together:
   - rows with `drag` — `r.clicked() && !dragging` and `r.double_clicked() && !dragging`;
   - all others — `r.clicked()` and `r.double_clicked()`.
5. `row_double` is checked first. On it, `*click`, `browser_focus`, `browser_sel`, `browser_anchor` and `sync_browser_picked()` are set, then `*act = Some(node.act.clone())` — this opens the view.
6. On `row_clicked` (and not `row_double`):
   - `Ctrl`/`Shift` — `Act::Choose`, as before;
   - otherwise the row is selected (`browser_sel`, `browser_anchor`, `sync_browser_picked`);
   - `*act` is set only for non-view rows; for a view row it stays `None`.
7. No `Act::Picked` variant was added: `None` is enough, and `browser()` already ignores a missing action.

Fragment (abridged):

```rust
let view_row = node.pick().is_some();
let on = match &sel { /* see item 2 */ };

let (row_clicked, row_double) = if node.drag.is_some() {
    // ... the existing dragging check ...
    (r.clicked() && !dragging, r.double_clicked() && !dragging)
} else {
    (r.clicked(), r.double_clicked())
};

if row_double {
    *click = Some(node.rename.clone());
    self.browser_focus = true;
    if let Some(s) = sel.clone() {
        self.browser_sel = vec![s.clone()];
        self.browser_anchor = Some(s);
        self.sync_browser_picked();
    }
    *act = Some(node.act.clone());
} else if row_clicked {
    *click = Some(node.rename.clone());
    self.browser_focus = true;
    let mods = ui.input(|i| i.modifiers);
    if let Some(s) = sel.clone().filter(|_| mods.command || mods.shift) {
        *act = Some(Act::Choose(s, mods.shift, mods.command));
    } else {
        if let Some(s) = sel.clone() {
            self.browser_sel = vec![s.clone()];
            self.browser_anchor = Some(s);
            self.sync_browser_picked();
        }
        if !view_row {
            *act = Some(node.act.clone());
        }
    }
}
```

In `browser()`, `let clicked_row = click.is_some();` is saved before `if let Some(ren) = click`, and `browser_reveal` is cleared when `act.is_some() || clicked_row`. This matters because `if let Some(ren) = click` moves `click`, so calling `click.is_some()` afterwards does not compile.

`Node::pick()` and `sync_browser_picked()` were not changed.

## 6. Tests

### 6.1. Helpers

In `crates/ui-egui/src/tests.rs`:

- `browser_row(h, label) -> Pos2` was added — the centre of a browser row, not of a view tab;
- `double_click_at(h, pos)` was added — two press/release pairs in one frame; callers first "age" earlier clicks with `run_steps(15)`;
- `browse(h, label)` was switched to a double click: it scrolls the row into view, then calls `double_click_at`;
- `pick_browser_row(h, label)` remains a single click: it only selects;
- `browse_entry(h, label)` was switched to a double click.

`double_click_at` is implemented as follows:

```rust
fn double_click_at(h: &mut Harness<BimApp>, pos: Pos2) {
    h.input_mut().events.push(Event::PointerMoved(pos));
    for pressed in [true, false, true, false] {
        h.input_mut().events.push(Event::PointerButton {
            pos,
            button: PointerButton::Primary,
            pressed,
            modifiers: Modifiers::NONE,
        });
    }
    h.run();
}
```

### 6.2. Tests actually added and updated

Added in `crates/ui-egui/src/tests/browser.rs`:

1. `a_single_click_picks_a_view_without_opening_it` — a single click on Level 2 leaves Level 1 open, selects the row, sets `browser_focus` and makes it the F2 target.
2. `a_double_click_picks_and_opens_a_view` — a double click opens Level 2 and leaves the row selected.
3. `a_single_click_picks_a_sheet_and_a_double_click_opens_it` — a sheet is picked by a single click and opened by a double click.
4. `a_single_click_picks_a_schedule_and_a_double_click_opens_it` — the same for the built-in `Door Schedule`.
5. `a_ctrl_click_picks_a_second_view_without_opening_it` — `Ctrl` adds a second view to the selection and the active view does not change.

Updated:

- `tests.rs`: `browse` and `browse_entry` open with a double click; `pick_browser_row` stays a single click. `browser_row` and `double_click_at` were added. Direct clicks on a sheet, a schedule, a ceiling plan and Level 2 were switched to `browse` / `double_click_at`.
- `browser_delete.rs`: after a single click a schedule is only selected; `browse` was added to open it.
- `planviews.rs`: the `open_in_browser` helper opens with a double click.
- `printsets.rs`: the comment became "picks one, without opening it"; an assertion that Shift does not open a view was added.
- `sheets.rs`: the test was renamed to `a_schedule_row_is_picked_by_a_click_and_opened_by_a_double_click_now_that_it_can_be_dragged`; a single click checks selection, a double click checks opening.
- `family_exit.rs`: `browser_entry` opens with a double click.

The remaining criteria are covered by existing tests:

- family type and Component — `tests/browser.rs::the_tabs_keep_the_browser_to_one_kind_and_legends_list_their_own`;
- a group only folds, empty space clears the selection — `tests/browser_delete.rs`;
- schedule dragging — the existing tests in `tests/sheets.rs`;
- F2 with no selected row — `tests/browser.rs::f2_with_no_row_picked_is_the_shortcuts_floor_plan`.

## 7. Acceptance criteria

1. In the running application, a single click on a view row in the Project Browser:
   - highlights the row;
   - does not switch the active view;
   - makes the row the F2 target (F2 opens the editor for exactly that name).
2. A double click on the same row opens the view; the active view switches and the view tab appears or becomes active.
3. A single click on a sheet or a schedule does not open it; a double click does.
4. `Ctrl`/`Shift` clicks still build a multiple selection without opening views.
5. Dragging a schedule onto a sheet works; after a drag nothing opens by itself.
6. F2 with no selected row still runs Floor Plan.
7. A single click on a family type still selects the type and switches to Component.
8. The added and updated Project Browser tests pass when run. In this task the tests were not run, per the project rule.
9. No new i18n strings appear (unless the implementer adds a hint, in which case the catalogues are updated and `cargo i18n check` passes).

## 8. Out of scope

- Showing the properties of a selected but unopened view in Properties.
- New keyboard shortcuts (including `Enter` to open).
- Changing double-click behaviour on the canvas, in ribbon tabs or in other palettes.
- Restoring other lost parts of PR #664: the `rename` command, F2 and the name editor already exist in `main`.
- Changing the selection model (`BrowserSel`, `browser_picked`, `browser_anchor`) or the Delete/print-set logic.

## 9. Checks

Performed in `BIMCraft-075`:

| Check | Result |
|---|---|
| `cargo fmt --check` | clean |
| `cargo check -p bimcraft-ui-egui` | passed |
| `cargo clippy -p bimcraft-ui-egui -- -D warnings` | fails on two **pre-existing** errors in `crates/ui-egui/src/editor/modify.rs:893–894` (`needless_borrows_for_generic_args`), unrelated to this spec |
| `cargo clippy -p bimcraft-ui-egui -- -D warnings -A clippy::needless_borrows_for_generic_args` | passed |
| tests | not run (project rule) |
| `scripts/debug.sh --non-interactive --ui egui` with `BIMCRAFT_DIR=BIMCraft-075` | run separately to check the window; its output is in the run report |

No new i18n strings were added; `cargo i18n check` was not run separately.

When the user runs the tests, at least:

```bash
cargo test -p bimcraft-ui-egui browser
cargo test -p bimcraft-ui-egui printsets
cargo test -p bimcraft-ui-egui sheets
```

## 10. Addressed risks and known limitations

- **Order of checks in egui.** Done: `row_double` is checked before `row_clicked`, because on the second click of a pair both can be true.
- **Schedule dragging.** Done: `row_double` for rows with `drag` uses the same `dragging` flag as `row_clicked`; releasing after a drag does not open the schedule.
- **Empty click.** Done: a single click on a view leaves `act == None`, but `click` is set, so `empty` does not fire and the selection is not cleared as on a click in empty space.
- **Moving `click`.** Handled: `browser()` keeps `clicked_row` before `if let Some(ren) = click`; using `click` directly after that block does not compile.
- **Highlighting.** Done: with a non-empty `browser_sel`, only the selected rows are filled and the active view is marked with a dot on the right. The `node.on` behaviour for type rows is preserved.
- **Tests.** The added and updated tests were not run, per the project rule; their compilation and passing are left to the user.
- **Clippy.** The two errors in `editor/modify.rs` existed before this task and were not fixed here.
- **`Properties`.** It still shows the active view, not the selected row; this is out of scope.
- **Accessibility.** A single accesskit activation only selects; opening with the mouse is a double click. No keyboard equivalent (`Enter`) was added.
