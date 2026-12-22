# SPEC-098. The Select by ID and IDs of Selection buttons in the Manage panel

- **Number:** SPEC-098
- **Date:** 2026-12-20
- **Amended:** 2026-12-22 — added the project `IDs of Selection` button/dialog in Rune
- **Updated:** 2026-12-22 — in egui the buttons were moved to the `Settings` panel (small, one below the other); the `Inquiry` panel remains only for the `Team` scale
- **Status:** implemented (the Rune project interface; in egui the behaviour already exists and serves as the reference)
- **Task type:** UI (Manage > Inquiry), selecting elements and viewing their IDs, frontend parity
- **Base version:** BIMCraft 1.0.0-pre.1 (`BIMCraft-097`, branch `tz-097-text-types-editor`)

## 1. The request and the current state

BIMCraft's **Manage** panel needs a button that opens element ID input: the user enters an ID (one or several),
confirms — and the element is selected in the model (highlighted as selected, shown in the properties and in the browser;
with display enabled — the right plan opens and zooms to the element).

What already exists in the code:

- **Core** (`crates/core/src/inquiry.rs`, `crates/core/src/commands.rs`):
  - the `select_by_id` command (menu `Manage > Select by ID`) accepts `{text: "…" | [id | GUID, …]}` and returns
    `ids`, `library`, `missing`, `plan`, `extent`; it does **not** change the selection itself — the frontend does that;
  - `inquiry::find` looks up elements by numeric ID, GUID (with/without dashes or braces, in any case) and IFC
    GlobalId (22 characters); separators are space, comma, semicolon, newline; duplicates are removed,
    the order of found items is preserved; limits `MAX_LIST` / `MAX_NAMES`;
  - `inquiry::shown` finds the level plan where the elements are visible and their extent `[[x, y], [x, y]]` in mm;
  - `inquiry::names` gives the name, category, GUID and IFC GlobalId of a record (for messages that an ID belongs to
    the library — a type, a material, etc. — rather than to a model element).
- **The egui window (the main application)** — the requested feature is **already implemented**:
  - `crates/ui-egui/src/lib.rs`: the `Manage` tab → `Settings` panel, small `Select by ID` and
    `IDs of Selection` buttons one below the other (icons `Icon::SelectById` and `Icon::IdsOfSelection`), available at any
    project scale; the `Inquiry` panel remains for `Coordination` and is shown only at the `Team` scale
    (hidden for `Studio`/`Sketch`, as before);
  - `crates/ui-egui/src/inquiry.rs`: the modal `Select by ID` dialog (440 px), a multiline field, a live summary
    "Finds N…", checkboxes `Add to the selection` and `Show: open the plan they are in, zoomed to them`, `OK`/`Cancel`,
    `BimApp::select_named` (replacing/adding to the selection, opening the plan and `canvas.show(level, lo, hi)`, status);
  - the test `select_by_id_finds_elements_by_id_guid_or_ifc_globalid_says_what_it_missed_and_shows_them`
    (`crates/ui-egui/src/tests.rs`);
  - interface strings and translations already exist in `translations/ui/*.po`.
- **The Rune project interface** (`crates/ui-rune`, not shipped yet, but kept in parity) — **the feature is absent**:
  - the top `Manage` button (`crates/ui-rune/src/ui/topbar.rs`) calls `App::open_manage()`, which opens
    Find with the word `manage` (`crates/ui-rune/src/app/dialogs.rs`);
  - Find does show the `select_by_id` command row (from `engine::commands()`, menu `Manage > Select by ID`), but it
    opens a **generic command form** (`Form::named("select_by_id")`, `app/dialogs.rs::open_command`);
    after `Run` it only shows the JSON response (`ids`, `missing`, `plan`, `extent`) and **selects and shows
    nothing**;
  - there is no separate select-by-ID dialog for the project; the `ById` dialog exists only in the family editor
    (`crates/ui-rune/src/family/dialogs/selection.rs`, `Kind::ById`) and works with a `Family`, not with a `Model`.
  - there is no separate project `IDs of Selection` dialog either: the `ids_of` command is available only as a
    generic form, and the `Ids` dialog exists only in the family editor
    (`crates/ui-rune/src/family/dialogs/selection.rs`, `Kind::Ids`) and works with a `Family`.

- **`IDs of Selection` in egui (already exists):**
  - `crates/ui-egui/src/lib.rs`: the small `IDs of Selection` button in the `Settings` panel of the `Manage` tab (together with
    `Select by ID`, one below the other; icon `Icon::IdsOfSelection`, disabled with an empty selection; tooltip
    `selection_ids_tip`: "IDs of Selection: select elements first" / "IDs of Selection: the ID, GUID and IFC
    GlobalId of …");
  - `crates/ui-egui/src/inquiry.rs`: the modal `IDs of Selection` dialog (760 px), a `Category / Name / ID /
    GUID / IFC GlobalId` table with a `Copy` button in each row, bottom buttons `Copy IDs`, `Copy GUIDs`,
    `Copy IFC GlobalIds`, `Copy All`, `Close`, the line `N selected.` and a message about the last copy;
  - the test `ids_of_selection_shows_each_ones_id_guid_and_ifc_globalid_and_copies_them`
    (`crates/ui-egui/src/tests.rs`);
  - interface strings and translations already exist in `translations/ui/*.po`.

Bottom line: in egui the work is regression-only (do not duplicate anything); **the main scope of this spec is to add
to the Rune project interface the selection by ID (`Select by ID`) and the viewing/copying of selected elements' IDs
(`IDs of Selection`)**, keeping the behaviour identical to egui and without changing the model, the project format
or the Undo history.

## 2. Goals

1. **A `Select by ID` button/row in Manage**: in egui — a small button in the `Settings` panel of the `Manage` tab
   (one below the other with `IDs of Selection`, available at any project scale); in Rune — a `Select by ID` row in
   the list that `Manage` opens (Find by the word `manage`), and in Find by name; selecting the row opens
   a dedicated dialog, not the generic command form.
2. **Entering IDs and selecting in the model**: the user enters element IDs (or several IDs / GUIDs / IFC GlobalIds), presses
   `OK` (or Enter) — the found elements become the model selection (`App::selection` / `BimApp::selection`):
   - without the `Add to the selection` checkbox the selection is **replaced** with the found elements;
   - with the checkbox the found elements are **added** to the current selection without duplicates.
3. **Live check**: as you type it shows how many elements were found and what was not; `OK` is enabled only
   when at least one model element was found.
4. **Showing the element**: with the `Show: open the plan they are in, zoomed to them` checkbox enabled (on by default)
   the plan of the level where the elements are visible opens and the camera zooms to their extent with a small margin; if the plan
   does not draw them, the selection is still applied and the current view does not change.
5. **Feedback**: after `OK` the status line shows "Selected N." and, if part of the input was not found, the list
   of not found items; for empty/invalid input a clear message and the selection does not change.
6. **Compatibility and consistency**: the same parsing rules, messages and behaviour in egui and Rune; without changing the
   model, the project format or the Undo history.
7. **The `IDs of Selection` button/dialog**: in egui — a small button in the `Settings` panel of the `Manage` tab (one below
   the other with `Select by ID`, available at any project scale); in Rune — a separate `IDs of Selection` row in
   the `Manage` list and in Find (a dialog, not the generic form of the `ids_of` command). The dialog shows
   the selected elements as a `Category / Name / ID / GUID / IFC GlobalId` table and allows copying the ID, GUID, IFC
   GlobalId, the whole table or one row; the selection, model, Undo and project modified state do not change.

## 3. Non-goals

- Do not change the semantics or format of the core commands `select_by_id`, `ids_of` and the `inquiry` module (except for an
  explicitly found bug confirmed by a test).
- Do not change the model, do not create an Undo step: the selection and open dialogs are window state, not written to the
  project/history/autosave.
- Do not add new keyboard shortcuts: the commands are already in the registry of `crates/ui-egui/src/shortcuts.rs` (Edit category,
  without an assigned key); no special shortcuts are required.
- Do not make library records (types, materials, families, parameters, filters, etc.) selectable as model
  elements: they get an explanation that this is the library, not elements to select. `IDs of Selection` shows
  only model elements from the selection.
- Do not rework the family editor's `Select by ID` and `IDs of Selection` dialogs (`family/dialogs/selection.rs`):
  they work with a `Family`, not a `Model`; the shared code is naturally reused, but the project `Select by
  ID` and `IDs of Selection` dialogs in Rune are in scope (see 4.2–4.5).
- Do not build a new ribbon/Manage tab in Rune for this task: the existing entry points `Manage`
  (Find by the word `manage`) and `Ctrl+K` / Find by name are used; if the Manage ribbon with the `Inquiry` panel appears as a separate
  task, the `Select by ID` and `IDs of Selection` buttons are placed there next to each other (as in egui). In egui the `Inquiry` panel
  is left as is: it is visible only at the `Team` scale and contains `Coordination`; the two working buttons live in
  the `Settings` panel.

## 4. User scenario and UI

### 4.1. Entry point

- **egui (already exists):** the `Manage` tab → `Settings` panel → small `Select by ID` buttons (icon
  `Icon::SelectById`, tooltip "Select by ID: select elements by their IDs, GUIDs or IFC GlobalIds, as many as you
  paste, and show them") and `IDs of Selection` (icon `Icon::IdsOfSelection`), placed one below the other. The buttons
  are available at any project scale, including `Studio` and `Sketch`. The `IDs of Selection` button is disabled with an empty
  selection; the button/panel is highlighted while the dialog is open. The `Inquiry` panel of the `Manage` tab remains only for
  `Coordination` and is visible only at the `Team` scale.
- **Rune (to implement):** `Manage` on the top bar opens Find with the word `manage`; the list must contain
  separate rows `Select by ID` and `IDs of Selection` (dialogs), not rows of generic command forms. Both rows
  are found via `Ctrl+K` / Find by name (`Select by ID`, `IDs of Selection`) and by command id (`select_by_id`,
  `ids_of`). Selecting a row opens the corresponding dialog (see 4.2 and 4.5).

### 4.2. The `Select by ID` dialog

A modal dialog (egui — `popup::Modal` 440 px wide; Rune — a `Discipline` dialog 440 px wide in the common frame):

- title: `Select by ID`;
- field label: `IDs, GUIDs or IFC GlobalIds, as many as you like:`;
- a multiline input field (4 rows), hint `100005, 3f2a…`, autofocus on opening (text goes straight into
  the field);
- a **live summary** under the field (updated as you type):
  - empty — empty;
  - found `N > 0`, nothing missing — `Finds N.`;
  - found `N > 0` and something missing — `Finds N; nothing has these: <list>`;
  - found 0, but the IDs belong to the library — `Finds K in the library, not elements.`;
  - found 0 and something missing — `Finds 0; nothing has these: <list>`;
- the `Add to the selection` checkbox — off by default;
- the `Show: open the plan they are in, zoomed to them` checkbox — on by default;
- the bottom panel: `Cancel` and `OK` (primary); `OK` is **disabled** if no model element was found (including
  empty input, only library IDs or only missing ones);
- `Esc`, the X and `Cancel` close the dialog without changing the selection or the view;
- `Enter` in the field (in egui — `Ctrl/Cmd+Enter`, as now in the modal window) confirms the selection if `OK` is available;
  in Rune — `Enter` from the input field, if the field is not multiline by the kit rules; otherwise keep `Ctrl/Cmd+Enter`.
  The main thing: keys in an open dialog do not reach the plan (Delete, Tab, tool shortcuts) — modality is already
  ensured by `Dialogs::any()`/`ctx.text_edit_focused()`.

### 4.3. Applying the selection

After `OK`:

1. Take the found **model elements** (`ids`); library (`library`) and missing (`missing`) ones are not selected.
2. If `Add to the selection` is off — replace the selection with `ids`; if on — add `ids` to the current
   selection, preserving order and avoiding duplicates.
3. If `Show` is on and there is a `plan` and `extent` for what was found (`inquiry::shown`):
   - open the plan of that level (`Sheet::Plan(level)` in egui; `ViewKind::Plan(level)` in Rune);
   - fit the `extent` with a margin (as `canvas.show(level, lo, hi)` in egui; in Rune — a new `App` method
     that fits a rectangle in mm onto the screen with a margin, e.g. via `zoom_region` by screen corners with an inset or
     computing `camera` by centre and scale).
   - If the plan is already open on this level, do not reopen the view, only move the camera to the extent.
4. Status/message:
   - all found: `Selected N.`;
   - part missing: `Selected N; nothing has these: <list>` (not an error, the selection was applied);
   - only library IDs found: `In the library, not elements to select: <category name (id), …>`, the selection
     does not change, no error is set (as in egui);
   - nothing found (e.g. on a direct call): `Nothing has that ID or GUID: <list>` (an error), and for
     empty input — `Type or paste an ID, a GUID or an IFC GlobalId.`.
5. The Undo history does not change; the model does not change.

### 4.4. Input parsing details

The rules fully match `bimcraft_core::inquiry`:

- element ID — an integer (the six-digit ID issued from 100000; its string equivalent is also accepted);
- GUID — canonical `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`, upper/lower case, in `{}` or without, without
  dashes (32 hex characters);
- IFC GlobalId — 22 IFC characters (a compressed GUID);
- several values are separated by spaces, commas, `;` or newlines; quotes around a value
  are allowed;
- a too long list is truncated by `MAX_LIST` (1 MiB) and `MAX_NAMES` (10 000) — without a panic or hang;
- a library ID (type, material, family, parameter, filter, view template, phase, etc.) is not selected as an element,
  but named in the explanation; elements hidden in the current view are still selected, but the plan does not zoom to them if
  `inquiry::shown` does not find them in the plan drawing.

### 4.5. The `IDs of Selection` dialog

- **Entry point:** in egui — the small `IDs of Selection` button in the `Settings` panel of the `Manage` tab (one below
  the other with `Select by ID`; disabled with an empty selection; available at any project scale); in Rune — the
  `IDs of Selection` row in the `Manage` list and in Find (a separate `Kind::Ids` dialog, not the generic `ids_of` form).
- **Empty selection:** in Rune, when the row is selected without a selection, the dialog does not open and the status line shows
  `Select something to see its IDs.` (as in the Rune family dialog).
- **The modal dialog** (`Discipline`, 860 px wide):
  - title `IDs of Selection`;
  - a table with the columns `Category`, `Name`, `ID`, `GUID`, `IFC GlobalId` and a `Copy` button in each row;
  - rows are the selected elements in selection order; data come from `inquiry::names(model, id)`:
    - `Category` — the translated category name (`props::names::category`), `Name` — the element name, `ID` —
      the numeric id, `GUID` — the canonical GUID, `IFC GlobalId` — 22 characters;
  - under the table — `N selected.` and a message about the last copy.
- **Bottom panel:** `Copy IDs`, `Copy GUIDs`, `Copy IFC GlobalIds`, `Copy All`, `Close`; the copy buttons
  are enabled when there are rows.
- **What is copied:**
  - `Copy IDs` — the id of each element separated by newlines; message `Copied N IDs.`;
  - `Copy GUIDs` — the GUID of each element separated by newlines; message `Copied N GUIDs.`;
  - `Copy IFC GlobalIds` — the IFC GlobalId of each element separated by newlines; message `Copied N IFC GlobalIds.`;
  - `Copy All` — TSV with the first row `Category\tName\tID\tGUID\tIFC GlobalId` and rows
    `<raw category key>\t<name>\t<id>\t<guid>\t<ifc>`; message `Copied N rows, tab-separated.`;
  - `Copy` in a row — `id\tguid\tifc`; message `Copied the names of <Category> <id>.`.
- **Clipboard:** in egui — the system clipboard; in Rune — `Host::copy_text` / the system clipboard via `ui::poll`.
- **Compatibility:** `Close`, `Cancel`, `Esc` and the X close the dialog; the selection, model, Undo history and
  project modified state do not change; keys in an open dialog do not reach the plan.

## 5. Implementation

### 5.1. egui (the reference, no changes required)

- `crates/ui-egui/src/lib.rs`: in the `Settings` panel of the `Manage` tab — small `Select by ID` and
  `IDs of Selection` buttons one below the other (`stacked_button`), moved from the `Inquiry` panel so they are available
  at `Studio`/`Sketch`; the `select_by_id` field, the `select_by_id_window` call; `Inquiry` keeps only `Coordination`.
- `crates/ui-egui/src/inquiry.rs`: `SelectById` (text, `add`, `show`, focus), `select_by_id_window`,
  `select_named`; use of `inquiry::find`, `inquiry::names`, `inquiry::shown`, `canvas.show`,
  `open_sheet(Sheet::Plan(level))`, `Status`; also `IdsOfSelection`, `ids_of_selection_window`,
  `selection_ids_tip`, `open_ids_of_selection` (the table and copying of ID/GUID/IFC GlobalId).
- When editing nearby (i18n, styles, sizes) do not break the existing `select_by_id_…` and `ids_of_selection_…` tests and do not
  duplicate logic.

### 5.2. Rune: the project select-by-ID dialog (the main work)

1. **`crates/ui-rune/src/discipline/select_by_id.rs`** (a new module; the name must not conflict with `family/dialogs/`):
   - a `SelectById` structure implementing `Discipline`:
     - fields: `edit: TextEdit` (autofocus), `add: bool` (default `false`), `show: bool` (default `true`),
       a cache of the last search result (`found: inquiry::Found` or the parsed command response), `last_text`;
     - `title()` → `t("Select by ID")`, `width()` → `440.0`;
     - `sections()` — the label, `Cell::Area { rows: 4, hint: "100005, 3f2a…" }`, the live summary, two `Cell::Check`
       (`add`, `show`);
     - `opened(&mut self, host)` — the initial computation on empty text;
     - `tick(&mut self, host) -> bool` — when the text changes, recompute the search result (via
       `host.execute("select_by_id", &json!({"text": text}))` or `inquiry::find(host.model(), &text)`), update
       the summary; do not clone the model in the dialog;
     - `press`:
       - `add` / `show` — toggle the checkbox;
       - `ok` — re-obtain the result for the current text; if `ids` is empty — stay open; otherwise:
         - `add == false` → `host.keep_selected(ids)`;
         - `add == true` → read `host.selection()`, append `ids` without duplicates, `host.keep_selected(all)`;
         - library IDs — collect the labels via `inquiry::names(host.model(), id)` and say them in the status;
         - `show == true` and there is `plan`/`extent` — ask the window to show the plan and fit the extent (see item 3);
         - the status "Selected N." / "Selected N; nothing has these: …" via `host.say`;
         - return `Outcome::Close` (close the dialog after a successful selection);
       - `cancel` / `escape` → `Outcome::Close` without changes;
     - `foot()` — `Cancel` and `OK` (`Foot::new("ok", t("OK"), true)`), `OK.on = !found.ids.is_empty()`.
   - Take the messages from the existing English egui strings (`Finds {}.`, `Finds {}; nothing has these: {}`, etc.)
     via `t`/`tf`; avoid introducing new strings where possible.
2. **`crates/ui-rune/src/discipline.rs`**:
   - add `Kind::ById` (doc comment `Manage > Inquiry > Select by ID`) to `enum Kind` and `Kind::ALL`;
   - `label()` → `"Select by ID"`, `shortcut()` → `""`, `command()` → `Some("select_by_id")`, so that
     `Kind::of_command("select_by_id")` finds the dialog and Find does not show the generic form row next to it;
   - in `Kind::open` — `select_by_id::SelectById::open()`.
3. **`crates/ui-rune/src/discipline.rs` / `Host` and `app/discipline.rs`**:
   - to show what was found, add to `Host` a method like
     `fn show_plan_extent(&mut self, level: Id, extent: [[f64; 2]; 2])` (the name follows the trait style), empty by
     default; the implementation in `impl Host for App`: open `ViewKind::Plan(level)` (if not open yet —
     `open_view`), then fit the `extent` rectangle (mm) onto the canvas with a margin; note that `open_view` for an already
     open view returns `false` — in that case still set the camera;
   - `keep_selected` already replaces the selection via `App::select` and `refresh`; for adding use
     `host.selection()` + `host.keep_selected(...)`;
   - verify that `App::select` does not leave stale ids and updates Properties/highlighting (as after a click).
4. **`crates/ui-rune/src/finder.rs`**: `Kind::ById` and `Kind::Ids` got into `Kind::ALL` — Find outputs their rows with
   a `Dialog` note; in the `manage` list both dialogs go next to the managers (before `Manage Links` and the commands),
   `MOST` increased to 18 so both rows and `Manage Links` fit. The command rows `select_by_id` and `ids_of`
   are no longer duplicated; Find finds the dialogs by name and by command id.
5. **i18n**: new strings (if any) — via `t`/`tf` and `cargo i18n update`; the existing egui strings already
   exist in `translations/ui/*.po` and must be shown translated. For `IDs of Selection` all strings (column headers,
   copy buttons and messages) already exist in the egui catalogs.
6. **Documentation**: update `crates/ui-rune/CLAUDE.md` (modules in the map), `docs/areas/rune-ui-dialogs.md`
   (the Manage dialogs section) and, if needed, `docs/areas/desktop.md`/`rune-ui.md`.

### 5.3. Rune: the project `IDs of Selection` dialog

1. **`crates/ui-rune/src/discipline/ids_of_selection.rs`** (a new module):
   - an `Ids` structure implementing `Discipline`:
     - fields: `rows: Vec<inquiry::Names>` and `said: Option<String>` (the last copy message);
     - `Ids::open(model, selection) -> Result<Ids, String>`: with an empty selection (or if no id gave a name) —
       the error `Select something to see its IDs.`; otherwise rows in `selection` order via `inquiry::names`;
     - `title()` → `t("IDs of Selection")`, `width()` → `860.0`;
     - `sections()` — one table: headers `Category`, `Name`, `ID`, `GUID`, `IFC GlobalId` and an empty header
       for the `Copy` button; in each row the category via `props::names::category`, the name, id, GUID, IFC GlobalId and
       `Cell::Button { action: "copy_row", arg: row, label: t("Copy"), on: true }`;
     - `edit`/`edit_mut` → `None`; `opened` is not needed;
     - `press`:
       - `copy_ids` / `copy_guids` / `copy_ifc` — copy the column separated by newlines and record in `said`
         `Copied N IDs.` / `Copied N GUIDs.` / `Copied N IFC GlobalIds.`;
       - `copy_all` — TSV (`Category\tName\tID\tGUID\tIFC GlobalId` + rows with the raw category key) and
         `Copied N rows, tab-separated.`;
       - `copy_row` (arg — the row number) — `id\tguid\tifc` and `Copied the names of <Category> <id>.`; an invalid
         arg does nothing;
       - `close` / `cancel` / `escape` → `Outcome::Close`;
     - `foot()` — `Copy IDs`, `Copy GUIDs`, `Copy IFC GlobalIds`, `Copy All` (enabled with non-empty rows) and
       `Close` (primary);
     - `notes()` — `N selected.` and, if present, the last `said` message.
2. **`crates/ui-rune/src/discipline.rs`**:
   - add `Kind::Ids` (doc comment `Manage > Inquiry > IDs of Selection`) to `enum Kind` and `Kind::ALL`
     (`Kind::ALL` — 26 variants);
   - `label()` → `"IDs of Selection"`, `shortcut()` → `""`, `command()` → `Some("ids_of")`, so that
     `Kind::of_command("ids_of")` finds the dialog and Find does not show the generic form row;
   - in `Kind::open` — `ids_of_selection::Ids::open(m, selection)`.
3. **Copying and documentation**: the existing `Host::copy_text` is used (`App::clip_out` → the system clipboard in
   `ui::poll`); no new `Host` methods are required. Update the module map and `docs/areas/rune-ui-dialogs.md`.

## 6. Acceptance criteria

| # | Action | Expectation |
| --- | --- | --- |
| 1 | egui: `Manage` → `Settings` panel | The small `Select by ID` and `IDs of Selection` buttons stand one below the other and are available at any project scale, including `Studio` and `Sketch`; the `Inquiry` panel remains only for `Team` (`Coordination`) |
| 2 | Rune: press `Manage` on the top bar | The list contains a `Select by ID` row (a dialog), selecting it opens the dialog, not the generic command form |
| 3 | Rune/egui: open the dialog | Title `Select by ID`, the field focused, `OK` disabled with empty input, `Cancel`/`Esc` close without changes |
| 4 | Enter an existing numeric ID of one element | Summary `Finds 1.`, `OK` enabled; after `OK` exactly that element is selected, status `Selected 1.`, the selection is visible in Properties/browser/plan |
| 5 | Enter a non-existent ID (`999999`) | Summary `Finds 0; nothing has these: 999999`, `OK` disabled; the selection does not change; `Cancel` closes |
| 6 | Enter several IDs / GUIDs (with dashes, without dashes, in `{}`, upper case) / IFC GlobalIds separated by space, comma, `;` and newline | All existing elements are found, each once, in input order; missing ones are listed in the summary and in the status after `OK` |
| 7 | `Add to the selection` off / on | Off — the selection is replaced with the found ones; on — the found ones are added to the current selection without duplicates and without losing the previous ones |
| 8 | `Show: open the plan they are in, zoomed to them` enabled | The plan of the level where the elements are visible opens, the camera fits their extent with a margin; the elements are selected and visible on screen |
| 9 | `Show` disabled | The selection is applied, the current view and camera do not change |
| 10 | Enter the ID of a library record (material, type, etc.) | Summary `Finds K in the library, not elements.`, `OK` disabled; on attempting to confirm — a message that it is the library, the selection does not change |
| 11 | The dialog is open, Delete/Tab/a tool shortcut is pressed | The keys do not reach the plan; the dialog stays modal |
| 12 | Confirm the selection | The model did not change, no Undo step was added, the project file is not marked modified; the selection is not saved to the project |
| 13 | Family editor: `Manage > Inquiry > Select by ID` | Works as before (selecting family parts), no regression |
| 14 | Interface in another language (`translations/ui/*.po` catalogs) | Dialog strings and messages are translated (existing egui strings are used; new ones after `cargo i18n update`) |
| 15 | Rune: `Manage` / Find → `IDs of Selection` | The list contains a separate `IDs of Selection` row (a dialog); selecting it opens the dialog, the generic `ids_of` form row is not duplicated |
| 16 | Rune/egui: open `IDs of Selection` with an empty selection | egui: the button is disabled; Rune: the dialog does not open, status `Select something to see its IDs.` |
| 17 | Rune/egui: open `IDs of Selection` with several selected elements | The table shows `Category`, `Name`, `ID`, `GUID`, `IFC GlobalId` for each element in selection order; `N selected.` |
| 18 | Press `Copy IDs` / `Copy GUIDs` / `Copy IFC GlobalIds` | The clipboard contains each element's values separated by newlines; message `Copied N IDs.` / `Copied N GUIDs.` / `Copied N IFC GlobalIds.` |
| 19 | Press `Copy All` | The clipboard contains TSV with the header `Category\tName\tID\tGUID\tIFC GlobalId` and the element rows; message `Copied N rows, tab-separated.` |
| 20 | Press `Copy` in a row | The clipboard contains `id\tguid\tifc`; message `Copied the names of <Category> <id>.` |
| 21 | Close `IDs of Selection` via `Close` / `Cancel` / `Esc` / the X | The dialog is closed; the selection, model, Undo history and project modified state did not change; the keys did not reach the plan |
| 22 | Family editor: `Manage > Inquiry > IDs of Selection` | Works as before (family parts), no regression |

## 7. Tests

- **egui:** the existing `select_by_id_finds_elements_by_id_guid_or_ifc_globalid_says_what_it_missed_and_shows_them`
  (`crates/ui-egui/src/tests.rs`) covers items 4–10; the existing
  `ids_of_selection_shows_each_ones_id_guid_and_ifc_globalid_and_copies_them` covers items 15–21; when shared places change,
  run it and the adjacent `family_selection.rs` tests.
- **Rune (new ones are mandatory):**
  - headless (a state test, modelled on `discipline/purge.rs` / `discipline/snapset.rs`):
    - `App::open_discipline(Kind::ById)` opens the dialog; empty input — `OK.on == false`;
    - entering an existing ID (via the dialog's `TextEdit`) → `found` and `OK.on == true`; `press("ok")` replaces
      `App::selection`, returns `Outcome::Close`, writes a message into `App::message`, does not change the Undo history;
    - `add` adds to the existing selection without duplicates;
    - a mixed list of IDs/GUIDs/IFC GlobalIds with a gap finds the existing ones and lists `missing`;
    - a library ID is not selected and gives a library message;
    - `cancel`/`escape` close without changes;
    - `show` opens `ViewKind::Plan(level)` and moves the camera to the extent; with `show` off the view/camera
      stay as before;
  - headless for `IDs of Selection` (`discipline/ids_of_selection.rs`):
    - empty selection → `Kind::Ids` does not open, message `Select something to see its IDs.`;
    - for the selected elements the table shows category, name, ID, GUID, IFC GlobalId;
    - `copy_ids` / `copy_guids` / `copy_ifc` / `copy_all` / `copy_row` put the expected text into `App::clip_out` and
      write a message into `notes()`;
    - an invalid `copy_row` index is safe and copies nothing;
    - `close` / `cancel` / `escape` close without changing the selection, model, Undo history and project modified state;
  - window (`ui/dialog_tests.rs`):
    - `Manage`/Find shows the `Select by ID` row, pressing opens the dialog, input and `Enter`/`OK` select
      the element; the generic `select_by_id` form row is not duplicated;
    - `Manage`/Find shows the `IDs of Selection` row, pressing opens the table, the `Copy IDs` and `Copy` buttons
      put the expected text into the clipboard, `Close` closes; the generic `ids_of` form row is not duplicated;
  - the existing `finder.rs` (Manage list) and `discipline` tests do not break; when adding a `Kind`, update the
    expected lists that enumerate all `Kind::ALL`.

## 8. Related documents and files

- `crates/core/src/inquiry.rs`, `crates/core/src/commands.rs` (`select_by_id`, `ids_of`)
- `crates/ui-egui/src/inquiry.rs`, `crates/ui-egui/src/lib.rs` (`Inquiry` panel, `Manage`), `crates/ui-egui/src/tests.rs`
- `crates/ui-rune/src/discipline.rs`, `crates/ui-rune/src/app/discipline.rs`, `crates/ui-rune/src/app/dialogs.rs`,
  `crates/ui-rune/src/finder.rs`, `crates/ui-rune/src/discipline/select_by_id.rs`,
  `crates/ui-rune/src/discipline/ids_of_selection.rs`, `crates/ui-rune/src/family/dialogs/selection.rs` (the reference
  for the family `ById`/`Ids`)
- `docs/areas/desktop.md`, `docs/areas/rune-ui-dialogs.md`, `docs/areas/rune-ui.md`, `crates/ui-rune/CLAUDE.md`
- SPEC-075 (selecting a view by click), SPEC-078.8 (selection for plugins), SPEC-096 (Project Browser by Enter) — do not change their
  behaviour.
