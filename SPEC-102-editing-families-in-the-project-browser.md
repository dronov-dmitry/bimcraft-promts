# SPEC-102. BIMCraft: right click on a family in the Project Browser — `Edit Family` and `Save Family As…`

- **Number:** SPEC-102
- **Date:** 2026-12-21
- **Status:** draft, implementation required
- **Task type:** UI / Project Browser (egui, Rev profile)
- **Base version:** BIMCraft 1.0.0-pre.1 (`BIMCraft-092.1`, `main` after `fe3753f`)
- **Related files:** `crates/ui-egui/src/browser.rs`, `crates/ui-egui/src/editor.rs`, `crates/ui-egui/src/editor/tabs.rs`, `crates/ui-egui/src/editor/document.rs`, `crates/ui-egui/src/editor/nested.rs`, `crates/ui-egui/src/dialog.rs`, `crates/core/src/commands.rs` (`family`), `crates/core/src/files.rs`, `crates/ui-egui/src/tests/browser*.rs`, `crates/ui-egui/src/tests/family_tabs.rs`, `crates/ui-egui/src/tests/family_tabs_async.rs`, `crates/ui-egui/src/tests/family_open.rs`, `crates/ui-egui/src/tests/file_extensions.rs`, `translations/ui/*`, `docs/areas/desktop.md`, `docs/areas/families.md`

## 1. The request and the current state

In the **Project Browser** it must be possible to right-click a **family** and:
1. **edit** it — open it in the Family Editor (as already works for a selected instance, a placed component and nested families);
2. **save it to disk** — choose a file and write the project's family definition there (as a separate family file suitable for `Load Family`/`Open Family`).

What already exists in the code:

- **The Project Browser tree** is built in `crates/ui-egui/src/browser.rs`:
  - `families_node` (~1821–1895) assembles the `Families` node: system categories (`SYSTEM_FAMILIES` + `RUN_CATEGORIES`), curtain panel/mullion groups, annotation families in the `Generic Annotation` group and component families of the project.
  - `family_node(name, f)` (~1870–1881) creates, for a project family, a group node `Node::group(name, false, types)` with type leaves. It has:
    - `Ren::Family(name)` — renaming via F2 / the `Rename` item;
    - `node.menu` with `Delete Family` (`Act::Do("delete_type", {"family": name})`);
    - there are **no** `Edit Family` and `Save Family As…` items for a project family.
  - Family types are `Node::leaf` leaves with `Act::Place(family, type)` and the `Select All Instances` menu (`type_menu`); for system types the existing `Pick` / `EditType` / `Select All Instances` / `New Type` / `Delete Type`. Their menus do not need changes in this task.
  - `browser_node` (~748–1000) builds the popup menu of a row/group: `Rename` (if there is `node.rename`), `Delete`/`Delete Type`/`Delete Family`, the own items `node.menu` via `browser_menu`, then the common items (`Create Print Set…`, `Publisher…`, `Expand All`, `Collapse All`). Actions are returned as `Act` and executed in `browser` (~650–760).
- **Opening the Family Editor is already implemented**:
  - `BimApp::edit_family(&mut self, name: &str)` in `crates/ui-egui/src/editor.rs` (~1955–1976):
    - if a document of this family is already open (`doc_of_family(name)`), it activates its tab and does not open it a second time;
    - otherwise it takes `self.session.model.families.get(name)`, creates `FamilyEditor::of(name, f)` and opens the document via `open_family_document` (a new tab next to the project);
    - if an instance of this adaptive family is selected in the project, it remembers it for `Replay Instance`.
  - The same `edit_family` is called from the contextual tab/menu `Action::EditFamily` (`context.rs`, ~109, ~256–257, ~367–370) and from the nested families browser of a family document (`editor/nested.rs::nested_browser`, ~385–415, where the family already has an `Edit Family` right click).
- **Saving a family is already implemented in two places**:
  - The core command `family` (`crates/core/src/commands.rs`, ~24367–24379): `family {name, save: path}` serializes `Family` from `Model::families[name]` into pretty JSON (`.bimf`, plain JSON), adds `"name": name` and writes to `path`; it returns `{"saved": name, "path": path}`. The same is read by `Load Family`/`Open Family` (`read_family_file`, `files::FAMILIES = ["bimf", "json"]`).
  - The Family Editor: `Save Family`/`Save Family As…` (`editor/document.rs::family_save`, ~2612–2621; `editor.rs::family_asked`, save branch ~2207–2270): `ask_file` with the `BIMCraft family` filter (`files::FAMILY` = `bimf`), the default file name `files::file_name(&name, files::FAMILY)`; saving goes through a private `Session` with `family {name, save}` (the project is not touched).
- **What is missing:** in the project Project Browser, the project family rows (`family_node`) have neither an `Edit Family` item with an action calling `BimApp::edit_family(name)` nor a `Save Family As…` item that opens the save dialog and writes the family file. Now, to edit or export a family, one has to open its instance/editor and use the contextual tab or the family's File menu; a family without instances is not reachable from the Project Browser at all.

## 2. Goals

1. **`Edit Family` on right click on a family in the Project Browser** (the Families tab and the All tab, with and without search/filter) opens that family in the existing Family Editor via `BimApp::edit_family(name)`:
   - a new family opens in a separate family document tab (`FamilyEditor::of` + `open_family_document`);
   - an already open document of this family is not duplicated — its tab is brought forward, the draft/unsaved changes are preserved;
   - the project does not change before `Load into Project`, and no Undo history record is created.
2. **`Save Family As…` on right click on a family in the Project Browser** opens the system file save dialog and writes **the project's family definition** to the local disk in the existing family file format (`.bimf`, plain JSON — like `family {name, save}` / `Save Family As…` in the Family Editor):
   - it always asks for a path; it suggests the name `<FamilyName>.bimf`; the filter is `BIMCraft family` (`.bimf`), and without an extension `.bimf` is added;
   - the saved file is suitable for `Load Family` / `Open Family` and contains the project family name;
   - choosing `Save Family As…` **does not open** the Family Editor, does not switch tabs, does not change the project model, its Undo history, the dirty flag, the selection or the active tool;
   - if the family has an open draft in the Family Editor with unsaved edits, the Project Browser saves the **definition from the project**, not the unloaded draft (the draft is saved by its own `Save`/`Save Family As…` tab);
   - the family snapshot is taken at the moment the menu item is chosen (before the dialog); a dialog response that arrives later (after a tab/project switch or a family change) writes exactly that snapshot and does not touch the current project/tabs.
3. It works for **all project families** listed in the `Families` tree from `Model::families`:
   - component families (including placed and **unplaced** ones in the model — instances are not required);
   - annotation families (in the `Generic Annotation` group);
   - titleblock/profile families and other `Model::families` entries if they are present in the tree.
4. **Menu order and labels:** the first two items of the family context menu are **`Edit Family`**, then **`Save Family As…`** (before `Rename` and `Delete Family`). Both labels come from the existing msgids (`Edit Family`, `Save Family As…`) via `msg!`/`t`; no new msgids are required unless tooltips are added.
5. **Nothing breaks:** the existing `Rename` (F2), `Delete Family`, `Delete Type`, `Select All Instances`, `Edit Type`, `New Type`, the context menus of views/types/system categories, multi-row selection, group collapsing, search and browser tabs stay as they were; saving from the Family Editor, `Load Family`, `Open Family`, `Load into Project` and the `.bimf` format do not change.

## 3. Non-goals

- Do not add `Edit Family`/`Save Family As…` to system families/categories (`Walls`, `Doors`, `Floors`, `Schedules`, etc.): they are not `Family` documents and are edited via Type Properties / the existing `Edit Type` and `New Type`. The menu of system types does not change.
- Do not add `Edit Family`/`Save Family As…` to the menu of family **type** rows (`2000 x 1000`, etc.) in the project Project Browser: the task is about family rows; the type menu (`Select All Instances`, `Delete Type`, `Edit Type` where present) is preserved.
- Do not change `BimApp::edit_family`, `FamilyEditor`, `FamilyDoc`, the tab logic, `Load into Project`, `Family Already Exists`, `Save Family`/`Save Family As…` in the Family Editor, or the nested families behaviour in a family document (except shared helpers if they are extracted without behaviour change).
- Do not change the existing `family` command (its parameters/format/behaviour) and do not add a new core command or a new project format field (`FORMAT` does not change); writing a file from the browser is a local UI action, not a session command.
- Do not save the open Family Editor draft from the Project Browser and do not load it into the project; do not add "Add to Favorites" to the browser menu (only saving to disk).
- Do not change the double-click/Enter behaviour, keyboard shortcuts, F2 inline renaming or the row selection rules in the browser.
- Do not open several documents/save several files with one action on a multi-selection: both items belong to the family row on which the menu was opened.

## 4. User scenario and behaviour

### 4.1. Where the items are available

- In the Project Browser tree on the **Families** and **All** tabs, in any search state (a family row is visible if it passed the filter) and with collapsed/expanded groups.
- On the header row of a project family (`Node::group` from `family_node`): component, annotation (in `Generic Annotation`), titleblock/profile — for all listed in the `Families` tree.
- On system categories (`Walls`, `Doors`, `Curtain Panels`, `Mullions`, `Grids`, `Framing Types`, etc.) and on type rows there are no `Edit Family` and `Save Family As…` items.

### 4.2. Menu

- A right click on a family row opens the row's context menu.
- The first two menu items are **`Edit Family`** and **`Save Family As…`** (in that order, before `Rename`). Then in the existing order: `Rename` (F2), `Delete Family`, common items (`Publisher…`, `Expand All`/`Collapse All`, etc.).
- The items are active for every existing project family.
- The right click does not change the element selection in the model, the active tool, the selected browser rows (views/types) and does not trigger a repaint/tree rebuild beyond the ordinary frame; after choosing, the menu closes (`ui.close()`).

### 4.3. `Edit Family`

1. Close the menu, call the existing `BimApp::edit_family(&name)` for the family name of this row (not a core command, without `Session::execute` and without Undo).
2. The result:
   - **The document is not open yet:** `FamilyEditor::of(name, f)` is created from the current `session.model.families[name]` and a new family document tab opens; the family tab becomes active (its usual view: `{3D}` or plan for paper/annotation families — as `edit_family`/`FamilyEditor::of`/`open_family_document` already do).
   - **The document is already open:** `doc_of_family(name)` returns its tab, which is activated; no second document is created, the draft and unsaved changes remain.
   - **An adaptive family:** if an instance of exactly this family was selected in the project before opening, `edit_family` remembers it as the source for `Replay Instance` (existing behaviour); if no instance is selected, the family opens without a source.
   - **The project:** the model, its Undo/Redo history, the project dirty flag, the selection in the frame and the open project tabs do not change until `Load into Project`/`Load into Project and Close`. Loading the changes back into the project goes through the existing path (`Load into Project`, `Family Already Exists`, `Family::problems`, etc.).
   - **The family is not in the model** (a stale row): `edit_family` safely does nothing/opens nothing, without a panic and without changing the project.

### 4.4. `Save Family As…`

1. **Snapshot.** At the moment of choosing the item (before the dialog opens) the family definition is taken from the active project: `self.session.model.families[name]` (name + `Family`, a cloned/serialized snapshot). If the family is already gone — an error in the status (or a safe no-op), the dialog does not open, the model does not change.
2. **Dialog.** The system save dialog opens via the existing `ask_file(ctx, dialog, true, …)`:
   - the filter `BIMCraft family` (`crates/core/src/files.rs::FAMILY` = `bimf`);
   - the default file name is `files::file_name(&name, files::FAMILY)`, e.g. `Table.bimf`;
   - if the user entered a path without an extension — add `.bimf` (`files::named(path, &[files::FAMILY])`);
   - cancelling/closing the dialog writes nothing and changes no status/model.
   - If another file dialog is already open — the existing `ask_file` behaviour (the message "A file dialog is already open…"), the second dialog does not open.
3. **Writing the file.** At the chosen path the family file is written locally in the existing format: plain JSON `.bimf` — the serialized `Family` from the snapshot plus the `"name"` field with the project family name (as `family {name, save}` does). The family name in the project is not renamed or changed; the `"name"` inside the file is the project family name even if the file is named differently. The file must be readable by the existing `Load Family` / `Open Family` (`read_family_file`, the `bimf`/`json` filter).
   - The write is done **locally**, without sending a command to the session/Co-Work host: via a private `Session` (like `family_save` in `editor.rs` — `Session::new()` with a copy/snapshot of the model and a local `family {name, save}`) or by directly using the same serialization format; in a Co-Work guest the file is saved on the local disk, the project/host do not change.
   - An existing file at the chosen path is overwritten (overwriting as in the existing `Save Family As…`: system dialog/write; no additional confirmation in the application).
4. **Independence from the state after the dialog.** The response of the asynchronous `ask_file` may arrive after a tab/project switch, a family rename/deletion or a model change: the snapshot taken in item 1 is written to the chosen path; the active project/tab/selection/history and open drafts do not change. If the file/folder is unavailable by then — an error in the status.
5. **What stays untouched.** `Save Family As…` from the Project Browser:
   - does not open the Family Editor and does not switch the active tab;
   - does not change `Model`, `session.history()` (no Undo step), the project dirty flag, the selection, the tool or `BrowserSel`;
   - does not save the unloaded draft of an open family document (and does not mark it "saved"); the draft is still saved by `Save`/`Save Family As…` on its tab;
   - on a write error (no permissions, no directory, the path points to a directory, etc.) shows the error text in the status with the path/reason, the model and history do not change, no panic.
6. **Success.** The file is created/overwritten; `status` without an error (it is acceptable not to output a separate success message, as with the existing `family_save`; an error must be in the status). A repeated `Save Family As…` asks for the path again (a project family has no "own" file that could be silently written to).

### 4.5. Edge cases (common to both items)

- **A family with no instances in the model** (loaded/defined but not placed): the row is in Families; `Edit Family` opens the editor, `Save Family As…` saves the project definition.
- **An annotation family** (in `Generic Annotation`, paper millimetres): `Edit Family` opens the annotation family document via the existing path; `Save Family As…` writes its family file in the same format.
- **A titleblock/profile**, if listed in `Model::families` and the tree: both items work through the shared `edit_family`/family serialization, without special branches in the browser.
- **A family with validation errors (`Family::problems`):** `Edit Family` opens the editor as usual (the refusal/load is still controlled by the `family`/`Load into Project` commands); `Save Family As…` writes the serialized definition just like `family {name, save}` (no validity check is added when saving the file).
- **A family renamed/deleted** between frames: `Edit Family` safely opens nothing; `Save Family As…` either does not open the dialog with an error in the status or (if the snapshot was already taken before the dialog) still writes exactly the snapshot; no panic/model corruption.
- **Browser search:** a family row found by search and expanded to its types has both items; clearing the search/switching tabs does not change the behaviour.
- **A collapsed group:** right click on the family header works both collapsed and expanded.
- **Several open projects/Co-Work:** `Edit Family` uses the active project (`self.session.model`), like the existing `edit_family`; `Save Family As…` takes the snapshot from the active project at the moment of choosing and writes it locally (not via a host command); no new bypasses or restrictions are introduced.

## 5. Proposed solution and considered options

### 5.1. Recommended solution

1. In `crates/ui-egui/src/browser.rs`:
   - add browser actions, e.g. `Act::EditFamily(String)` and `Act::SaveFamilyAs(String)` (variant names are at the implementation's discretion; they must not get into `BrowserSel::of`, i.e. they do not change row selection/deletion);
   - in `browser`/the `match act` handler:
     - `Act::EditFamily(family) => self.edit_family(&family)`;
     - `Act::SaveFamilyAs(family) => self.save_family_as(ui.ctx(), &family)` (or a similar `BimApp` method that is passed a `Context` for `ask_file`);
   - in `family_node` add the items `Edit Family` (`msg!("Edit Family")`) and `Save Family As…` (`msg!("Save Family As…")`) for the family node;
   - ensure the order: the first two items of the family menu are `Edit Family`, `Save Family As…`, then the existing `Rename`, `Delete Family`, common items. In the current `browser_node` `Rename` is drawn before `node.menu`; to do this, add to `Node`/the menu a notion of leading items (or a separate lead/primary actions field drawn before `Rename`) and use it only for families, without changing the order of the other rows; or carefully insert both items before `Rename` in the common `.context_menu` closure for the family node. Do not break the `ui.separator()` logic and `browser_menu`.
   - a right click on a family row must not add the family to `browser_sel`/`BrowserSel`: groups have `sel: None`, as now.
2. The family save method from the Project Browser (in `editor.rs` next to `edit_family`/`family_asked` or in `browser.rs`; the name is at the implementation's discretion, e.g. `BimApp::save_family_as(&mut self, ctx: &Context, name: &str)`):
   - finds the `Family` in the active `self.session.model.families` by `name`; if absent — a status with an error and return;
   - takes a snapshot (a clone of `Family` + the name) and prepares the serialization in the same form as `family {name, save}` (pretty JSON, the `"name"` field = the project family name);
   - opens `ask_file(ctx, rfd::AsyncFileDialog::new().add_filter(t("BIMCraft family"), &[bimcraft_core::files::FAMILY]).set_file_name(bimcraft_core::files::file_name(&name, bimcraft_core::files::FAMILY)), true, move |app, path| { … })`;
   - in the callback normalizes the path (`files::named(path, &[bimcraft_core::files::FAMILY])`) and writes the snapshot locally (via a private `Session` with a copy/snapshot of the model and `family {name, save}` — as done in the save branch of `family_asked` — or with the same serializer so the format does not diverge), on an error sets `app.status` with the error text; the project model, history and tabs do not change; do not use `BimApp::run`/the Co-Work network path to write the file.
   - If convenient, extract a small shared helper that writes a family file from `Family` + name, used both by the `family_save` path and the new method (without changing the behaviour of the existing saving).
3. `BimApp::edit_family` already exists and is covered by tests; no change to `editor.rs`/`tabs.rs` is needed for editing, unless the tests reveal a particularity (then a minimal fix in the existing `edit_family`, without new logic in the browser).
4. Neither action calls `self.run(...)` or creates a history record; on success `Save Family As…` is not obliged to change the status, on an error it is obliged to write the error text.

### 5.2. Why not the other options

- **A separate core command `edit_family`/`save_family`:** not needed — opening the editor is application UI state (`BimApp::edit_family`), and saving the file is a local write outside the model; the core already has `family {save}`, and changing its API/format is not required.
- **Saving via `self.run("family", {"name", "save"})`:** in a Co-Work guest `run`/`exec` sends the command to the host, and the file would be written to the host's disk, not the user's; so the write must be local (a private `Session`/direct serialization), as in `family_save`.
- **Saving the unloaded draft of the open Family Editor from the Project Browser:** the Project Browser shows project families (`Model::families`), not tab drafts; mixing them would make the result depend on whether the document is open and what is unsaved in it. The draft is saved on its tab (`Save`/`Save Family As…`), and the browser saves the project definition. This is explicitly fixed in the criteria.
- **Only a double click/Enter on a family:** the user asked specifically for a right click; a double click on a group row already collapses/expands it, and that behaviour does not need changing.
- **Items on all type rows:** expands the scope and conflicts with the existing type menus (`Select All Instances`/`Delete Type`/`Edit Type`); family rows are enough for the task.
- **System families in the Family Editor:** architecturally impossible without a separate large task (system types are not `Family`); the existing `Edit Type`/Type Properties remain their editing method.
- **A `Save` menu (without As…) in the browser:** a project family has no "own" file that could be silently written to; a path choice is always needed, so the existing label/scenario `Save Family As…` is used (as in the Family Editor File menu).

## 6. Where to look in the code

- `crates/ui-egui/src/browser.rs`:
  - `Act` (~240–300), `Node` (~310–325), `browser_node` and the context menu layout (~748–1000), `act` handling (~650–760);
  - `families_node` (~1821–1895), `family_node` (~1870–1881), `type_menu`/`delete`, `browser_menu` (~1896–1910);
  - `BrowserSel::of`/`delete` (~196–232) — the new actions must not get into the selectable/deletable rows;
  - a neighbouring example: `editor/nested.rs::nested_browser` (~385–415) — the `Edit Family`/`Delete` menu of a nested family.
- `crates/ui-egui/src/editor.rs`: `FamilyEditor::of` (~851), `edit_family` (~1955–1976), `open_family_file` (~2026), `read_family_file` (~1943), `family_asked` save branch (~2207–2270), `family_in_hand` (~2083).
- `crates/ui-egui/src/editor/tabs.rs`: `doc_of_family` (~208), `open_family_document` (~160), `activate_doc` (~179), `family_saved_to` (~191).
- `crates/ui-egui/src/editor/document.rs`: `family_save` (~2612–2621).
- `crates/ui-egui/src/dialog.rs`: `ask_file` (~87), `Ask::File`, `BEGUN`/`answer` in tests.
- `crates/ui-egui/src/lib.rs`: the File menu `Save Family`/`Save Family As…` (~6300–6305) — existing labels and modals; `BimApp::run`/`exec` (~2774–2825) — why not to use `run` for a local write.
- `crates/core/src/commands.rs`: the `family` save branch (~24367–24379); `crates/core/src/files.rs`: `FAMILY`, `FAMILIES`, `file_name`, `named`; `crates/ui-egui/src/tests/file_extensions.rs` — the `.bimf`/`.json` format.
- Tests: `crates/ui-egui/src/tests/browser_delete.rs` (`in_browser`, `click_in`, `click_secondary`), `crates/ui-egui/src/tests/browser.rs`, `crates/ui-egui/src/tests/family_tabs.rs`, `crates/ui-egui/src/tests/family_tabs_async.rs` (`BEGUN`/`answer`, asynchronous dialog behaviour), `crates/ui-egui/src/tests/family_open.rs` (`Edit Family` from the contextual tab, `stool`/`read_family_file`), `crates/ui-egui/src/tests/nested_families.rs`.
- Translations: `translations/ui/bimcraft-ui.pot` and `translations/ui/*.po` — the msgids `Edit Family` and `Save Family As…` already exist; when adding `msg!("Edit Family")` and `msg!("Save Family As…")` in `browser.rs`, the references must be recounted (no new msgids unless new strings/tooltips are added); for new strings — add them to the `.pot`/all `*.po` and keep the obsolete blocks.
- Documentation: `docs/areas/desktop.md` (Project Browser: context menus, `Edit Family` and `Save Family As…`), `docs/areas/families.md` (Edit Family and saving a family file from the Project Browser, the difference from the document's Save Family As…).

## 7. Acceptance criteria

1. **A component project family.** `List Families` (and `List All`) → right click on a family row (e.g. `Table`/`Box`) → the menu starts with `Edit Family`, `Save Family As…`, then the existing `Rename`, `Delete Family` and common items. `Edit Family` opens the document tab of this family; the project tab remains, the project model and Undo history did not change; the Family Editor tab shows its usual content (`Load into Project`, etc.).
2. **Reopening.** If the family document is already open, a repeated `Edit Family` from the Project Browser (after returning to the project tab) does not create a second document/tab but activates the existing one; unsaved draft edits are preserved (as in `family_tabs`).
3. **A family without instances.** A family loaded into the project but not placed by any element opens and saves from the Project Browser row.
4. **An annotation family.** A family in `Generic Annotation` (e.g. `Tag`) opens via `Edit Family` as an annotation family document and saves via `Save Family As…`; the menu items are the same.
5. **A titleblock/profile (if present in the tree).** The row opens/saves by the same actions without special browser branches.
6. **System families and types.** The system family categories (`Walls`, `Doors`, `Curtain Panels`, `Mullions`, `Grids`, `Framing Types`, etc.) and type rows have neither `Edit Family` nor `Save Family As…`; their existing menus (`Edit Type`, `New Type`, `Select All Instances`, `Delete Type`, `Delete`, `Pick`) and behaviour are unchanged. The `Select All Instances`/`Delete Type` menu of component family types is unchanged.
7. **The existing family menu.** `Rename` (including F2 and the inline editor) and `Delete Family` work as before; `Delete Family` on a family in use is still refused; `Publisher…`/`Expand All`/`Collapse All` are in place; a right click on a row does not reset the selected view/type rows and does not change the element selection in the model.
8. **`Save Family As…` — a successful save.** The click opens the dialog with the `BIMCraft family` filter and the suggested name `<Family>.bimf`; after choosing a path the file is created, is plain JSON of the family with `"name"` = the project family name and is read by the existing `Load Family`/`Open Family` (or `read_family_file`); the project model, `session.history()`, the dirty flag, the selection, the tool, the active tab and `BrowserSel` did not change; the Family Editor did not open. A repeated `Save Family As…` asks for the path again; a path without an extension gets `.bimf`; an existing file is overwritten as in the existing saving.
9. **`Save Family As…` — snapshot and asynchrony.** The snapshot is taken when the item is chosen; if the dialog response arrives after a tab/project switch, a family rename/deletion or a model change, exactly the snapshot is written to the chosen path, and the active project/tabs/history do not change. If the family has a Family Editor open with unsaved edits, the Project Browser saves the project definition, and the draft remains unsaved (its `Save`/`Save Family As…` works as before).
10. **`Save Family As…` — cancel and errors.** Cancelling the dialog writes nothing and changes no state; a write error (an unavailable path/directory/permissions) gives error text in the status, does not change the model/history and does not crash the application; with another file dialog already open the second one does not open (the existing message).
11. **Search/tabs/groups.** On the Families and All tabs, with an active search, in a collapsed and expanded `Generic Annotation`/component family group, both items are available on the visible family row; clicking an empty area/another row behaves as before.
12. **Errors/stale rows.** If the family is already gone from the model, `Edit Family` safely changes nothing; `Save Family As…` does not open the dialog with an error in the status (or writes the already taken snapshot); there is no panic/model corruption.
13. **An adaptive family.** With an adaptive family instance selected, `Edit Family` from the Project Browser behaves like the existing `edit_family`: the document opens (or is activated if open), `Replay Instance` is available in its existing form; without a selected instance — ordinary opening.
14. **Locality and Co-Work.** `Save Family As…` writes the file locally without sending a save command over the network/to the host (in a Co-Work guest the file is saved on the local disk, the project/host do not change).
15. **Translations and documentation.** The `Edit Family` and `Save Family As…` strings are localized by the existing translations; the references in `translations/ui/bimcraft-ui.pot` and all `*.po` are recounted and match in the active records (the obsolete blocks are kept); `docs/areas/desktop.md` and `docs/areas/families.md` describe `Edit Family` and `Save Family As…` on a family row in the Project Browser.

### Tests (mandatory)

Add UI tests in `crates/ui-egui/src/tests/` (e.g. a new `browser_edit_family.rs` or in `browser.rs`/`browser_delete.rs`; if a new module is added, register it in `tests.rs`):

- **`edit_family_on_a_browser_family_opens_the_family_document_and_leaves_the_project_untouched`**: a project with the `Box` family (and, for example, `Table`), `List Families`, right click on the `Box` row; check the order: `Edit Family`, `Save Family As…`, then `Rename`/`Delete Family`; press `Edit Family`; `active_family().title() == "Box"`, the family tab is open, the project model and `session.history().len()` did not change, `Load into Project` is available; return to the project tab and repeat — no second document is created, the same tab is active.
- **`save_family_as_on_a_browser_family_writes_the_family_file_and_leaves_the_project_untouched`**: `List Families`, right click on `Box`, `Save Family As…`; check that the file dialog is raised (`BEGUN`), answer with the path `dir/Box.bimf`; the file exists, the JSON contains `"name": "Box"` and the shapes/types of `Box`, and is read by `read_family_file`/`open_family_file`; the `Model`/history/selection/active tab did not change, the Family Editor did not open. Separately check a path without an extension → `.bimf`.
- **`save_family_as_from_the_browser_saves_the_projects_definition_not_an_open_draft_and_survives_a_tab_switch`**: open `Box` in the Family Editor, modify the draft (without loading it into the project), return to the project tab, run `Save Family As…` for `Box`, switch the tab/project before the dialog response, answer with the path; the file contains the original project definition (not the draft edits), tabs/project did not change, the draft remains unsaved; or (if the family was changed/deleted after the dialog opened) the snapshot at the moment of choosing is written.
- **`save_family_as_from_the_browser_can_be_cancelled_and_reports_write_errors`**: cancelling/closing the dialog — no file, the state did not change; an unavailable path — `status.error` with text, the model/history did not change; an already open file dialog — the second one does not open.
- **`edit_family_and_save_family_as_work_for_an_annotation_and_an_unplaced_family`**: an annotation family in `Generic Annotation` and an unplaced component family open and save from their rows; check the file format.
- **`browser_family_menu_has_edit_family_and_save_family_as_first_and_system_families_do_not`**: for a project family the order of the first items (`Edit Family`, `Save Family As…`), `Delete Family`/`Rename` work as before; for a system category (`Walls`/`Doors`) and for system/component type rows neither item exists; `Select All Instances` on types is in place.
- **`edit_family_from_the_browser_keeps_the_selected_adaptive_instance`** (or extend the existing `family_open`/`adaptive` test): with an adaptive family instance selected, right click on the family → `Edit Family` opens the document and keeps `Replay Instance`; with no selection — ordinary opening.
- **Regression of the existing tests:** `browser_delete.rs`, `browser.rs`, `family_tabs.rs`, `family_tabs_async.rs`, `family_open.rs`, `nested_families.rs`, `file_extensions.rs` stay green (accounting for the new first menu items in the tests that enumerate the menu composition).

Manual verification (if there is a GUI): open a project with several families (component, annotation, without instances) → Project Browser → Families → right click on a family:
- `Edit Family` → edit a parameter/shape in the Family Editor → `Load into Project` → the project changes only after loading, one Undo reverts the load;
- `Save Family As…` → choose a `.bimf` file → check that the file opens via `Open Family`/`Load Family`, the project did not change or switch; repeat on the All tab, with an active search and for a family in `Generic Annotation`; make sure system families have no items.

## 8. Limitations, compatibility and notes

- Changes only in `crates/ui-egui` (Project Browser, and if needed a shared save helper next to `family_save`/`edit_family`), tests, documentation and translation catalogs; Core/commands/project format do not change (`FORMAT` unchanged; `family {name, save}` already writes the needed `.bimf` JSON).
- No new msgids are required: the existing `Edit Family` and `Save Family As…` are used; if tooltips/new labels appear — update the `.pot`/all `*.po` according to the project's accepted rule (active references match, obsolete blocks are kept).
- `BimApp::edit_family` already accounts for family tabs, reopening, `doc_of_family`, `open_family_document`, the adaptive `source`/`picked` for `Replay Instance`; `family_save`/`family {name, save}` already define the file format and the locality of the write.
- The items must not be turned into core commands or write to the model on simply opening the editor/saving the file; `Load into Project` remains the only way to transfer editor edits into the project, and saving from the Project Browser does not touch Family Editor drafts.
- Checks after implementation: `cargo fmt --all -- --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui -- -D warnings` (without `--all-targets`); tests are not run if the user's/project's rules restrict that — then state it in the report; `cargo i18n check` is not run if the alias requires `cargo run` — refer to catalog verification by script.

## 9. Addition of 2026-12-22: all families inside their categories

In the Families tree of the Project Browser, families from `Model::families` must not go as separate top-level rows: each family has `Family::category`, and it must be displayed inside its category group. This concerns **absolutely all** `Model::families` entries of the project.

### 9.1. Requirement

1. Each `Model::families` family is shown as a nested node inside its category group:
   - hosted families `Category::Door` and `Category::Window` — in the same `Doors` and `Windows` groups where the system types of these categories are listed (system types stay leaves, families are nodes with their types and the `Edit Family` / `Save Family As…` / `Rename` / `Delete Family` menu);
   - `Category::Annotation` — in the `Generic Annotation` group (as before);
   - the other categories (`Furniture`, `Casework`, `Plumbing`, `Drain`, `PipeFitting`, `PipeAccessory`, `Equipment`, `Outlet`, `Switch`, `AirTerminal`, `Earthing`, `InspectionBox`, `Lighting`, `Generic`, `DataOutlet`, `VoiceOutlet`, `PatchPanel`, `Rack`, `Planting`, `Site`, `TitleBlock`, `Profile`) — separate category groups with names taken from the existing category labels (`lang::category` / existing msgids); empty groups without a single type or family are not shown;
   - `TitleBlock` and `Profile` also do not go as top-level rows but fall into their `Title Blocks` and `Profiles` groups.
2. All category groups (system and family ones) go in the Families tree as one flat group, sorted by name case-insensitively; inside a group families are sorted by name the same way. On the `All` tab the tree stays under the expandable `Families` node.
3. Search, `Expand All` / `Collapse All`, `reveal_family` (scrolling to and highlighting a loaded family) keep working with the new nesting: the path to a family expands both its category group and the family, and highlights the family row.
4. Right click and menu items on a family row (`Edit Family`, `Save Family As…`, `Rename`, `Delete Family`) and on system type/category rows do not change, except for their new position inside the category; `Delete Family` still refuses for a family in use, `Delete Type`/`Select All Instances` work on types.
5. No new msgids are added if the existing category labels are used (`Generic Annotation`, `Profiles`, `lang::category`). When changing `browser.rs`, recount the `#:` references in `translations/ui/bimcraft-ui.pot` and all `*.po`.

### 9.2. Acceptance criteria of the addition

- In a project with component/annotation/hosted families, on the Families tab no family from `Model::families` is a top-level row: all of them are inside their category groups.
- In the `Windows` group, next to the system types, all hosted window families of the project are displayed (`Casement Window`, `Fixed Window`, `Sliding Window`, etc.) with their types; in the `Doors` group — all hosted door families (`Single Door`, etc.); their rows have `Edit Family` and `Save Family As…`.
- The `Table`, `Chair` and other families are inside `Furniture`; `WC`, `Washbasin` inside `Plumbing Fixtures`; `Base Cabinet`, `Wardrobe` inside `Casework`; `Tag` inside `Generic Annotation`; `TitleBlock`/`Profile` in `Title Blocks`/`Profiles`.
- Search finds a family and its category; expanding a category (clicking its header) shows the families and their types; `Expand All`/`Collapse All` work for category groups too.
- The existing Families tree tests and the new `Edit Family`/`Save Family As…` tests are updated for the category group and stay green.
- `docs/areas/desktop.md` and `docs/areas/families.md` are updated (a description of grouping families by category).
