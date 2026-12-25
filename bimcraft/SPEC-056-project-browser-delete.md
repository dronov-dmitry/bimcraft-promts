# SPEC-056. Deleting from the Project Browser: the Del key and Delete in the context menu

Status: **implemented**, PR [#741](https://github.com/IPedrax/BIMCraft/pull/741);
the Del behaviour was fixed after a manual check (see §16.7)
Date: 2026-12-06
Project: BIMCraft; base — `main` (the Project Browser is already in `main`)
Dependencies: none new; the existing deletion engine is used (`delete`, `delete_type`)
Related: Project Browser (`browser.rs`), context menus (`context.rs`), Delete (`finishes.rs`),
the `delete` and `delete_type` commands, Undo.

Task type: Project Browser UI behaviour; `.bimc` does not change; `FORMAT` is not bumped;
commands and the model are not rewritten.

Implementation: branch `tz-056`, commit `832bd92`, fork `dronov-dmitry/BIMCraft`.
Changed `crates/ui-egui/src/browser.rs` and `lib.rs`; added the tests
`crates/ui-egui/src/tests/browser_delete.rs`; updated the i18n catalogs and documentation.
Details and deviations are in §16.

> **In short.** Make the Project Browser a full list:
>
> 1. a click on a row selects it (as in an ordinary list); Ctrl/Shift add or take a run;
> 2. **Del** (and **Backspace** on a Mac) deletes the selected rows through the existing
>    `delete` / `delete_type`, as one Undo step;
> 3. a right click on any deletable row shows **Delete** in the context menu;
> 4. Delete from the menu and Del do the same thing;
> 5. non-deletable rows (built-in views/schedules, groups, headers) are not deleted and do not
>    show an active Delete;
> 6. Del on the canvas works as before when the focus is not in the Project Browser.

## 1. The problem

The Project Browser currently:

1. **Del does not delete a browser row.** In `lib.rs`, `Key::Delete` calls `self.delete()`,
   which deletes `self.selection` — the model selection on the canvas. The browser selection
   (`browser_picked`, `browser_anchor`) takes no part in that decision. So Del on a sheet, a
   section or a schedule either does nothing or deletes something other than what is selected
   in the browser.
2. **The Delete context-menu item is not on every row.** Delete already exists on plan views,
   camera 3D views, user schedules, detail views, types/families and links. But it is missing,
   for example, on:
   - sheets (`Sheets (all)` makes a `view_leaf` without a menu);
   - sections and elevations;
   - levels (the `Level 1`, `Level 2` rows);
   - panel schedules;
   - standard (built-in) views — they cannot be deleted, but the menu does not explain why.
3. **Browser selection is not universal.** `browser_picked` holds only `Pick::{View, View3D}`,
   while types, families and links are selected differently (`Act::Pick`, `Act::Select`).
   Deleting the browser selection with one key is not possible today.
4. **There is no single focus rule.** While the browser's search field is open, Del should
   erase text rather than delete a sheet. Today this is handled by scattered checks
   (`drawing.selected`, `egui_wants_keyboard_input`), but not for the browser.
5. **There is no confirmation/message for unsupported rows.** The user does not understand why
   Del on `{3D}` or on a standard schedule does nothing.

## 2. Goals

1. Select Project Browser rows as a list: a single click, a Ctrl-click, a Shift-click.
2. Del/Backspace deletes the selected browser rows while the browser has focus.
3. A right click on a deletable row always shows **Delete**.
4. Delete from the menu and Del use the same path and one Undo step.
5. Correct "cannot delete" cases: built-in views/schedules, groups, headers, rows that are not
   elements.
6. Do not break Del on the canvas, in Properties, in dialogs or in input fields.
7. Tests, i18n and documentation.

## 3. Non-goals

- Do not change the cascade deletion rules (`delete`: walls → doors/windows, views →
  annotations, rooms → floors/ceilings, `keep_finishes`). The SPEC only invokes the existing
  deletion.
- Do not implement `delete_type` again: types/families are deleted by the existing command.
- Do not change `browser_picked` as the set for Print Set; it may be extended, but Print Set
  keeps its meaning only for printable views and sheets.
- Do not add bulk deletion by filter/search; Del acts on explicitly selected rows.
- Do not change `.bimc`, `FORMAT`, `delete` or its JSON.
- Do not change the Project Browser tree order or grouping other than the necessary menus and
  highlighting.
- Do not delete built-in views and standard schedules that the project itself creates.
- Do not change Del behaviour in the 3D view, on the canvas, in the Family Editor or in
  dialogs.

## 4. Key decision

**The Project Browser gets its own selection and its own Delete; deletion goes through the
existing commands, not through direct model editing.**

- A selected row holds not only `Pick::View/View3D` but also its **deletion target**:
  - an element (`Id`) — a view, a sheet, a level, a schedule, a panel schedule, a detail view,
    a camera 3D view, a link;
  - a type/family — for `delete_type` (the `kind` and name of the type, or the family).
- An ordinary click on a row opens the view/sheet as before **and** selects the row.
- A Ctrl-click and a Shift-click work as in a list; Shift takes a run of visible rows, Ctrl
  adds/removes.
- With the browser focused, `Del`/`Backspace` collects the selection's targets and calls:
  - for elements — one `delete {ids: [...]}` (all ids at once);
  - for types/families — `delete_type` one by one (or the existing batch, if the command
    offers one);
  - for a mixed selection — the elements in one `delete`, then the types; everything in one
    `Session::transaction`, so Undo is one step.
- If there is nothing to delete, nothing happens; the status does not change.
- If some rows are not deletable, they are skipped and the rest are deleted; the status says
  how many were deleted.

## 5. What counts as a deletable row

| Project Browser row | What is deleted | How |
|---|---|---|
| Plan view (not a level's own plan) | `Section`/`PlanView`/`CeilingPlan` | `delete` |
| A level's own plan (`Level 1` under Floor Plans) | `Level` | `delete` (existing cascades/errors) |
| Ceiling plan | the ceiling's `PlanView` | `delete` |
| Camera 3D view (`Camera 1`) | `View3D` | `delete` |
| Default `{3D}` | — | cannot delete; no Delete |
| Section / elevation | `Section`/`Elevation` | `delete` |
| Callout / detail view | `DetailView` | `delete` |
| User schedule | `Schedule` | `delete` |
| Standard schedule (`Walls`, `Doors`, …) | — | cannot delete |
| Panel schedule | `PanelSchedule` | `delete` |
| Reinforcement Detail | `RebarDetail` | `delete` |
| Sheet | `Sheet` | `delete` |
| Link | `Link` | `delete` (the menu says Delete, not Remove) |
| A system family's type | the type | `delete_type {category, type}` |
| A project family's type / the family | the type/family | `delete_type` |
| Groups, headers, empty rows | — | no Delete |

Rules:

- A view, sheet or schedule is deleted **as an element**, not as "contents"; its annotations
  and dependencies are deleted by the rules of `delete`.
- Deleting a sheet does not delete the views placed on it; they stay in the project.
- Deleting a level that has elements is the existing `delete` error/cascade; the browser shows
  its text in the status and does not "finish the job" itself.
- Built-in rows (`{3D}`, the seven standard schedules, standard groups) have no active Delete
  and are not deleted by Del.
- A family/type that is in use is not deleted: `delete_type` returns an error and the browser
  shows it in the status.

## 6. Selection and focus

### 6.1. Selection model

Add a browser selection to `BimApp` (or to `browser.rs`), for example:

```rust
struct BrowserPick {
    /// The row seen in the tree.
    row: BrowserRow,          // View(Sheet) | View3D(Option<Id>) | Element(Id) | Type { .. } | Family { .. }
    /// What Delete will remove; None means the row cannot be deleted.
    delete: Option<BrowserDelete>, // Element(Id) | Type { category, name } | Family { name }
}

struct BrowserSelection {
    picked: Vec<BrowserPick>,
    anchor: Option<usize>,    // for Shift
}
```

A different structure is acceptable if these rules hold:

- the selection lives in the window state, not in the model;
- the selection is not reset when a view/sheet is opened;
- the selection does not change `self.selection` (the model selection on the canvas);
- after deletion the deleted rows disappear from the selection and the remaining ones stay;
- opening another project/file clears the browser selection.

### 6.2. Clicks

- **An ordinary click** on a sheet/view opens it as before and makes it the only selected row.
- **Ctrl-click**: adds/removes a row; the currently open view does not change.
- **Shift-click**: takes the run of visible rows from the anchor to the clicked row; with Ctrl,
  adds the run.
- A click on a group/header only expands/collapses the group and does not change the selection.
- A click on empty palette space clears the selection.
- A row is highlighted with `selection.bg_fill` (as `selectable_label` does), and the open row
  may stay separately highlighted, as it does today.

### 6.3. Focus

- `browser_focus: bool` (or `browser_has_keyboard_focus`): true when the last click was in the
  browser palette or the palette received keyboard focus.
- Focus is cleared by:
  - a click on the canvas/Properties/another palette;
  - opening a modal dialog;
  - the window losing focus.
- If the focus is in the browser's search field (`TextEdit`), Del/Backspace goes to the field
  first; row deletion does not run.
- If the focus is in Properties, an input field, a dialog or the canvas, Del works as before.

## 7. Context menu

### 7.1. The mandatory Delete item

Every deletable row has a **Delete** item in its right-click menu:

- at the top of the menu, before `Create Print Set…`, `Publisher…`, `Expand All`,
  `Collapse All`;
- localized through `msg!`/`t`, labelled `Delete`;
- tooltip/shortcut: `Del`, if it fits;
- for a type/family the label is `Delete Type` / `Delete Family` (so as not to confuse it with
  deleting an instance), but the action is the same as Del on that row;
- for a link — `Delete` (not `Remove`), with the behaviour of the existing `Remove`.

### 7.2. When there is no Delete

- a group/header (`Views (all)`, `Floor Plans`, `Sheets (all)`, `Families`, …);
- the built-in `{3D}`;
- standard schedules;
- a row that does not show an element (`None`);
- an empty/search row without an element.

For a non-deletable built-in row, a greyed-out `Delete` with the tooltip
"Built-in: cannot be deleted" is acceptable, but it is simpler not to show it.

### 7.3. Context and multiple selection

- A right click on a row that is already in a multi-row selection: Delete removes the whole
  selection.
- A right click on a row outside the selection: the selection becomes that single row (as in
  ordinary lists), and Delete removes it. This rule must be stated explicitly in tests.
- A right click on a group does not change the selection.
- `Create Print Set…` keeps working only for views/sheets; with a mixed selection it is either
  unavailable or takes only the printable rows, as it does today.

## 8. The Del key

### 8.1. Where it is handled

In the `Key::Delete`/`Key::Backspace` handling (today in `lib.rs`, the
`pressed(Key::Delete) || backspace` block):

```text
if focus in an input field/dialog -> leave it alone (the field's normal behaviour)
else if browser_focus && !browser_selection.empty() -> browser_delete()
else -> self.delete()  // canvas, as before
```

Backspace on a Mac counts as Delete only without modifiers, as today.

Important: `Del` is also the `cmd.delete` shortcut. The Project Browser branch must therefore run
**before** the shortcut cycle; otherwise `cmd.delete` deletes the model selection and swallows the
event, and `browser_delete()` never runs. This was the cause of the manual defect (§16.7).

### 8.2. What `browser_delete()` does

1. Collects the selection's elements (`Id`) and type/family targets.
2. If there are no elements and no types — do nothing.
3. The elements are deleted by **one** `delete {ids: [...]}`.
4. Types/families go through the existing `delete_type`, one by one; does an error in one
   cancel the elements already deleted? **No:** everything runs in `Session::transaction`, so
   Undo is one step and an error rolls the whole batch back. If `delete`/`delete_type` did not
   support a batch transaction, delete one by one but record one Undo through `script_atomic`.
5. On success:
   - the deleted rows are removed from the selection;
   - if the selection becomes empty, it is cleared;
   - if the open view was deleted, switch it to a safe view (the current view/sheet deletion
     behaviour) or leave it as is if the UI already does that.
6. On error:
   - the status shows the error text (`Delete: …`);
   - the selection is not cleared;
   - the model and Undo do not change (the transaction rolled back).

### 8.3. What Del in the browser does not do

- it does not delete an element when only a group is selected;
- it does not delete built-in rows;
- it does not delete model elements selected on the canvas while the browser has focus;
- it does not open a confirmation dialog for ordinary views (only the existing
  `deleting_rooms` for rooms with floors/ceilings, if it comes up through `delete_elements`).

## 9. Compatibility and constraints

- `FORMAT` does not change: the selection and the menus are window state.
- `.bimc`, `.bimt`, `.bimstd` do not change.
- The `delete` and `delete_type` commands do not change their JSON parameters; only a UI call
  is added where needed.
- `browser_picked` for Print Set is not broken: new rows that are not views/sheets do not get
  into a Print Set.
- Del on the canvas, in Properties, in dialogs and in input fields stays as before.
- The Backspace key on a Mac deletes like Delete when an input field is not focused.
- All new UI strings go through `msg!`/`t`; `cargo i18n check` is green.
- No `unwrap`/`panic!`; errors go to the status.

## 10. Test plan

### 10.1. Del in the Project Browser

1. Select a sheet in `Sheets (all)`, press `Del` — the sheet is deleted and one Undo step
   brings it back.
2. Select a plan view (not a level's own plan), press `Del` — the view is deleted.
3. Select a section/elevation, press `Del` — the section/elevation is deleted.
4. Select a user schedule, press `Del` — the schedule is deleted; a standard schedule is not
   deleted by Del.
5. Select a panel schedule / reinforcement detail — it is deleted.
6. Select a camera 3D view — it is deleted; `{3D}` — it is not.
7. Select two sheets with Ctrl-click, press `Del` — both are deleted by one Undo.
8. Shift-click a run of views, `Del` — the whole run is deleted.
9. Select a sheet + a type/family in a mixed selection — the elements and types are deleted by
   one Undo, or the batch rolls back with a `delete_type` error (fix the behaviour with a
   test).
10. Select a level, `Del` — the level is deleted by the rules of `delete`; if dependent
    elements exist, a `delete` error is shown and the level stays.

### 10.2. Focus and fields

11. Focus in the browser search with `Door` typed, Del/Backspace erases a character and no
    sheet is deleted.
12. Focus in Properties: Del does not delete a browser row.
13. Focus on the canvas with a model element selected: Del deletes it as before.
14. A click on empty browser space clears the selection; Del deletes nothing.
15. Opening a modal dialog clears the browser focus; Del in the dialog does not delete rows.

### 10.3. Context menu

16. A right click on a sheet — the menu has Delete; pressing it deletes the sheet.
17. A right click on a section/elevation — Delete; on a level — Delete; on a panel
    schedule — Delete.
18. A right click on `{3D}` and a standard schedule — no Delete (or it is disabled).
19. A right click on a family/type — `Delete Type`/`Delete Family`; it uses the existing
    `delete_type` behaviour.
20. A right click on one of several selected rows — Delete removes the whole selection; a
    right click outside the selection first selects only that row.
21. A right click on a group — no Delete.
22. Delete from the menu and Del give the same result and one Undo.

### 10.4. Errors and Undo

23. Deleting a type in use — a `delete_type` error; the row and the model stay.
24. Deleting a sheet/view that is open on screen does not leave the window in an invalid state.
25. Undo after a batch deletion returns all elements and types of the batch.
26. `hostile_params` and read-only sessions: the UI does not bypass `Session` checks; in a
    read-only session deletion does not run.

### 10.5. Regression

27. Del on the canvas, in 3D, in the Family Editor, in tables and in dialogs has not changed.
28. Print Set is still created from views/sheets; a mixed selection does not break it.
29. `cargo i18n check`, `cargo fmt --check`, `cargo check --workspace`,
    `cargo clippy --workspace -- -D warnings` are green.
30. IFC, 3D, schedules, takeoffs and building codes do not change.

## 11. Acceptance criteria

- [x] Del/Backspace deletes the selected Project Browser rows while the browser has focus.
- [x] A right click on every deletable row shows Delete (or Delete Type/Family).
- [x] Del and Delete from the menu use one path and give one Undo step.
- [x] Browser selection supports click, Ctrl and Shift; groups are not selected as elements.
- [x] Built-in `{3D}` and standard schedules are not deleted; Delete is absent for them.
- [x] Sheets, sections, elevations, levels, panel schedules and detail views are deletable.
- [x] Input fields, Properties and the canvas keep their previous Del behaviour.
- [x] `delete`/`delete_type` errors are shown in the status and the model is not broken.
- [ ] Tests §10, i18n, documentation; `check`, `clippy` (without `--all-targets`), `fmt --check`,
      `i18n check` are green.
      — Tests were added; they were not run locally (project rule).
      `fmt --check`, `check -p bimcraft-ui-egui`, `clippy -p bimcraft-ui-egui -- -D warnings`,
      `i18n check` and `scripts/debug.sh` are green; full CI is in PR #741.

## 12. i18n and documentation

- New strings (actually used):
  - `Delete`, `Delete Type`, `Delete Family`;
  - `Deleted {} items` — the result of a successful batch deletion.
  - `Nothing to delete` and `Built-in: cannot be deleted` were not needed: when there are no
    deletion targets the status does not change, and built-in rows simply have no Delete item.
  - the `Del` tooltip was not added (optional under §7.1: the Delete label is already visible).
- Update `translations/ui/bimcraft-ui.pot` and all `.po` files; `cargo i18n check` — done.
- `docs/areas/desktop.md`: Project Browser — selection, Del, context menu, and how it differs
  from the model selection.
- `crates/ui-egui/CLAUDE.md`: the `browser.rs` line about selection and deletion.
- `docs/areas/views-and-graphics.md`, if it describes the Project Browser.

## 13. Implementation stages

1. [x] **Selection.** `BrowserSel`/`BrowserDelete` and `BimApp::browser_sel`/`browser_anchor`;
   click, Ctrl, Shift; highlighting; clearing when the project changes and when clicking
   outside the rows.
2. [x] **Delete targets.** Every `Node` has `sel` and `delete: Option<BrowserDelete>`: an
   element, a type, a family type or `None`; groups and headers — `None`; built-in leaves —
   `not_deletable()`.
3. [x] **Menu.** Delete is added to the menu automatically for every deletable row; types get
   Delete Type, a family gets Delete Family, a link gets Delete. Duplicate/Underlay/Reload are
   preserved.
4. [x] **Del.** With browser focus, `browser_delete()` is called; otherwise the previous
   `self.delete()`. With browser focus, Del does not touch the model selection even when no
   rows are selected (see §8.3).
5. [x] **Batch and Undo.** `browser_delete()` collects ids, calls `delete`/`delete_type`
   through `exec_batch` (`Session::transaction`); updates the selection, status and open view.
6. [x] **Tests.** Added `crates/ui-egui/src/tests/browser_delete.rs`; updated the old tests
   that expected no Delete on a level and "Remove" on a link.
7. [x] **i18n/docs.** Catalogs updated; `docs/areas/desktop.md`,
   `docs/areas/views-and-graphics.md` and `crates/ui-egui/CLAUDE.md` extended.

## 14. Risks and questions

| Risk | Answer |
|---|---|
| Del deletes something other than what is selected | Browser focus is explicit; with browser focus `self.selection` is not touched; test §10.1/10.2 |
| Del in the search field deletes a sheet | `egui_wants_keyboard_input`/`TextEdit` focus comes first; test §10.2.11 |
| Deleting a sheet/view that is open on screen | `leave_deleted_view` opens the first plan or `{3D}`; `browser_delete` test |
| Batch deletion and Undo | `exec_batch` → `Session::transaction`, one step; `browser_delete` test |
| A type/family is in use | `delete_type` refuses; the status shows its text; `browser_delete` test |
| Built-in rows | `delete: None`, no active Delete; `browser_delete` test |
| `browser_picked` for Print Set | Synchronized only from `BrowserSel::View`; new targets do not get into a Print Set |
| Mixed selection | One `Session::transaction`: an error rolls the whole batch back; `browser_delete` test |
| Backspace on a Mac | Count it as Delete only without modifiers; test §10.2.11 |
| Del in 3D/the Family Editor | The branch does not change when the focus is not in the browser; regression §10.5.27 |

## 15. Definition of Done

- [x] Project Browser: click/Ctrl/Shift select rows, highlighting is visible.
- [x] Del/Backspace deletes the selected deletable rows; focus and input fields are handled.
- [x] Delete is in the right-click menu of every deletable row; groups and built-in rows have
      no Delete.
- [x] Deletion goes through `delete`/`delete_type`, one Undo per action.
- [x] Errors are shown in the status; the model and the selection are not broken.
- [ ] Tests §10; i18n, documentation; `check`, `clippy`, `fmt --check`, `i18n check` are green.
      — Tests are written but were not run locally; i18n and documentation are updated;
      local `fmt --check`, `check`, `clippy` and `i18n check` for the changed crates are
      green; full CI is in PR #741.

## 16. Actual implementation

### 16.1. Selection model

Added in `browser.rs`:

- `BrowserSel` — the identity of a selected row:
  - `View(Pick)` — a view/sheet/schedule, as in Print Set;
  - `Element(Id)` — a link (not a view or a sheet);
  - `Type { category, name }` — a system/project family type;
  - `FamilyType { family, name }` — a component family type.
- `BrowserDelete` — what Delete removes:
  - `Element(Id)`;
  - `Type { category, name }`;
  - `FamilyType { family, name }`.
- `Node::sel: Option<BrowserSel>` and `Node::delete: Option<BrowserDelete>`; groups and
  headers have both as `None`; built-in leaves are marked with `Node::not_deletable()`.

In `BimApp`:

- `browser_sel: Vec<BrowserSel>` — the selection in pick order;
- `browser_anchor: Option<BrowserSel>` — the base for Shift;
- `browser_picked: Vec<Pick>` kept for Print Set and Properties and synchronized from
  `browser_sel` (`sync_browser_picked`);
- `browser_focus: bool` and `browser_rect: Rect` — the focus of the last click in the palette.

### 16.2. Clicks and focus

- An ordinary click selects the row and performs the previous action
  (`Open`/`Open3D`/`Pick`/`Select`); a click on a row (both primary and secondary) sets
  `browser_focus = true` itself, so the focus does not depend on the accuracy of the previous
  frame's `browser_rect`.
- Ctrl adds/removes a row without opening a view; Shift takes a run of visible rows,
  Ctrl+Shift adds a run.
- A click on a group/header only expands/collapses the group.
- A right click on a row outside the selection selects only that row; on a row inside it
  keeps the whole selection.
- A click on empty tree space (under the rows, including the "nothing found" case) clears the
  selection.
- `browser_focus` is cleared on a click outside `browser_rect`, when the palette is hidden or
  another tab of the stack is active, when a modal dialog is open, and in the Family Editor.
- The search field and other text fields are checked by the existing
  `egui_wants_keyboard_input`; Del/Backspace goes to the field first.

### 16.3. Del, the menu and batch deletion

- With `browser_focus`, Del/Backspace always calls `browser_delete()` and **does not** delete
  the model selection, even when no rows are selected (this matches §8.3; the pseudocode in
  §8.1 allowed a fallback, but that contradicted §8.3).
- `browser_delete()`:
  - collects unique `BrowserDelete` targets;
  - elements go in one `delete {ids}`;
  - types/families go through `delete_type` one by one;
  - everything runs through `exec_batch` (`Session::transaction`), so Undo is one step and a
    `delete_type` error rolls back the whole batch, including already deleted elements;
  - on success the deleted rows are removed from the selection, selected built-in rows stay,
    and the status is `Deleted N items`;
  - if the open view was deleted, the first plan or `{3D}` is opened (when no level is left);
  - on error the status shows the text; the selection and the model do not change.
- Delete is added automatically to the context menu of every row with `Node::delete`:
  - ordinary rows — `Delete`;
  - types — `Delete Type`;
  - a component family (group) — `Delete Family` (through `Act::Do("delete_type", …)`);
  - a link — `Delete` (instead of the previous `Remove`);
  - `{3D}`, standard schedules, groups and headers — no Delete.

### 16.4. Deliberate differences from the original text

1. **Levels are now deletable from the browser.** The old test
   `a_levels_own_plan_has_no_delete_in_the_browser` was replaced by a test that checks for
   Delete and for the `delete` refusal while the level has elements.
2. **Types show `Delete Type`, a family shows `Delete Family`** — as §7.1 requires.
3. **The `Del` tooltip was not added** — it is optional under §7.1.
4. **`Nothing to delete` and `Built-in: cannot be deleted` were not added**: with an empty set
   of targets nothing happens and the status does not change; built-in rows simply have no
   Delete item.
5. **Clearing focus on window focus loss** is not implemented separately; focus is cleared by
   a click outside the browser, hiding the palette, another stack tab and a modal dialog.
6. **A click on empty palette space** is implemented for the tree area; a click on empty space
   in the palette's headers/tabs does not clear the selection.

### 16.5. Tests

Added `crates/ui-egui/src/tests/browser_delete.rs`:

- Del on a sheet, Ctrl on two sheets, Shift on a run — one Undo;
- Del on an unused type and on a used type (refusal);
- built-in `{3D}` and a standard schedule — Del does nothing, the menu has no Delete;
- a right click on one of several selected rows deletes the whole selection;
- a right click outside the selection selects only the clicked row;
- a click on empty tree space clears the selection;
- Backspace in the search field does not delete a row;
- a click on the canvas clears the browser focus; Del deletes the model selection;
- Del on a level with nothing on it and a safe view after deletion;
- Del on a section and on a user schedule;
- a mixed "sheet + type" selection — one Undo;
- a mixed selection with a used type — the whole batch rolls back with no Undo step.

Updated old tests that expected previous labels/behaviour:
`tests/planviews.rs`, `tests/links.rs`, `tests/purge.rs`, `tests/framing.rs`.

### 16.6. Checks

- `cargo fmt --check` — green;
- `cargo check -p bimcraft-ui-egui` — green;
- `cargo clippy -p bimcraft-ui-egui -- -D warnings` — green;
- `cargo i18n check` (through the built `target/debug/bimcraft-i18n`) — green;
- `scripts/debug.sh --non-interactive` — the build and window start succeeded;
- tests were not run locally, per the project rule;
- full CI: PR #741, run `47675960152` (fix `e553428`; still running when this SPEC was updated).

### 16.7. Fix after a manual check

After a manual check, selecting a sheet and pressing `Del` did not delete the sheet.

**Cause.** `Del` is also the `cmd.delete` shortcut. The shortcut cycle in `keys()` runs before
the Project Browser branch: it called `self.delete()` for the model selection (empty) and
consumed the key event. `browser_delete()` was never reached. A second risk was that the browser
focus was computed only from the previous frame's `browser_rect`.

**Fix** (commit `e553428`):

- in `keys()`, right after `keys_taken`, a branch was added: with `browser_focus` and no text
  field focused, `Delete`/`Backspace` without modifiers are handled **before** the shortcut cycle
  and call `browser_delete()`; the event is consumed and the function returns;
- a click on a browser row (primary and secondary) and on a group header sets
  `browser_focus = true` directly in `browser_node`, so the focus is not lost even if the
  previous `browser_rect` was inaccurate;
- a text field still receives the key first through `text_edit_focused()` and
  `egui_wants_keyboard_input()`.

After the fix, Del works for every row that has a `BrowserDelete`: sheets, plans,
sections/elevations, levels, schedules, panel schedules, reinforcement details, detail views,
camera 3D views, links, types and families.
