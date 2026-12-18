# SPEC-097. Text type editor in Annotation Settings

- **Number:** SPEC-097
- **Date:** 2026-12-18
- **Status:** draft, requires implementation (rewritten against current `main`)
- **Source:** user request: `Manage > Annotation Settings` has no management of fonts and text types; an editor of project text types is needed in that section.
- **Base version:** BIMCraft 1.0.0-pre.1, branch `main` (snapshot `BIMCraft-097`, HEAD `2165e6f`)
- **Task type:** UI + core improvements (usage accounting, deleting/renaming references) + translations + documentation

## 1. Current state (only `main`)

### 1.1. Annotation Settings

1. The **Manage > Annotation Settings** button (`crates/ui-egui/src/lib.rs`, Manage panel, `big_button` block + `ribbon::choices`) opens a list of six items:
   - Line Weights (`lineweights::LineWeightsDialog`);
   - Line Styles (`linestyles::LineStylesDialog::new`);
   - Line Patterns (`linestyles::LineStylesDialog::patterns`);
   - Fill Patterns (`fillpatterns::FillPatternsDialog::new`);
   - Halftone/Underlay (`halftone::HalftoneDialog`);
   - Asset Manager (`asset_manager`).
2. The list is drawn in `ribbon::choices` with `ui.set_width(200.0)`; the button tooltip is currently: "Annotation Settings: line weights, line styles, line patterns and fill patterns, halftone, and the Asset Manager".
3. Highlighting of the open button (`open`) accounts for `line_weights_dialog`, `line_styles_dialog`, `fill_patterns_dialog`, `asset_manager`, `halftone_dialog`. There are no text type fields in `BimApp` state.

### 1.2. Project text types

1. Project text types are stored in `Model::text_types: BTreeMap<String, crate::text::TextType>` (`crates/core/src/model.rs`).
2. `TextType` (`crates/core/src/text.rs`) contains:
   - `font: String` — font family (`Arial` by default, bundled `IBM Plex Sans`, `IBM Plex Mono`, `BIMCraft Lettering`, or a system font; a font missing on the system is substituted);
   - `size: f64` — cap height on paper, mm (default `DEFAULT_SIZE = 2.5`);
   - `bold`, `italic`, `underline: bool`;
   - `width_factor: f64` (1.0 by default);
   - `color: [u8; 3]` (black by default);
   - `border: bool`, `border_offset: f64` (mm from the text, default 1.0), `border_pen: crate::pen::Pen` (0..`MAX_PEN`, default `Pen::FINE`).
3. `TextType::check` validates: font name is non-empty, no longer than `MAX_TEXT` (256 characters) and contains no control characters; `size > 0.0 && size <= 100.0`; `width_factor` within `0.1..=10.0`; `border_offset` within `0.0..=50.0`. `TextType::check` does not validate the type's own name.
4. A new project (`Model::new_in`) receives `crate::text::types(language)` — three types: `2.5mm`, `3.5mm`, `5mm`, all in Arial.
5. Text types are `Kind::TextType` library entries: they have an id and a GUID; in the `.bimc` file a note references the type by GUID; `Model::lib_refs_mut`/`rename_entry` handle `Kind::TextType`. No file format change is required.
6. The `text_type` command (`crates/core/src/commands.rs`):
   - without `name`, returns `{types, fonts, drawn_with, owned}`: all types, the `text::families()` list, the actually selected family for each type (`text::resolve(&t.font, false, false).family()`), and the list of types belonging to the technical standard definition (`standard_definition().text_types`);
   - with `name`, creates/modifies a type: parameters `name`, `like`, `font`, `size`, `bold`, `italic`, `underline`, `width_factor`, `color`, `border`, `border_offset`, `border_pen`; `like` sets the base for a new type; `font` accepts only a font known to the system/bundled, unless the type is not yet named with exactly that font; `color` — `"#rrggbb"` or `[r, g, b]`;
   - `rename` renames the type (checks whether the name is taken, calls `rename_entry(m, &LibKind::TextType, &name, &to)`, updates `BimApp::types["text"]` in the existing dialog);
   - `delete: true` deletes the type if it is not used by notes (currently only `Element::Text` is checked);
   - when `Model::standard_locked()` holds (the project follows the built-in standard `StandardRef::Builtin(_)`), writing and deletion are forbidden with the text `standard_types_lock`; with a custom standard (`StandardRef::Custom`), changes are synchronized into its `text_types` via `standard_text_type_changed`.
7. Validation errors from `TextType::check`, a duplicate name on `rename` and a foreign font are returned as clear English text (core diagnostics remain in English).

### 1.3. Existing single-type editor — Text Type Properties

1. `notes::TextTypeDialog` (`crates/ui-egui/src/notes.rs`) and the `BimApp::text_type_window` window (`text_type_dialog: Option<notes::TextTypeDialog>`) open **Text Type Properties** for one type.
2. For a note, it is opened by `Properties → Edit Type` (`crates/ui-egui/src/properties.rs::edit_type` → `TextTypeDialog::new(&self.session.model, name, elements)`); for a tool/element of the `text` category — also through Edit Type.
3. The dialog has a header `typeprops::head` (family, type dropdown, Duplicate…, Rename…), a table `typeprops::table` and a footer OK / Cancel / Apply. Fields:
   - Graphics: `Color` (shared `colour::srgb`), `Border Line Weight` (`0..=MAX_PEN`), `Show Border`, `Leader/Border Offset` (`0.0..=50.0`, step 0.1, 2 decimal places, `mm`);
   - Text: `Text Font` (ComboBox with substring search `Search fonts`, list `text::families()`), when substituted — `Not on this system: drawn with <family>`, `Text Size` (`0.1..=100.0`, step 0.1, `mm`), `Bold`, `Italic`, `Underline`, `Width Factor` (`0.1..=10.0`, step 0.01);
   - under `standard_locked()` the label `Built-in — read-only` and an explanation are shown, fields are locked, and in the footer, instead of Duplicate, the `Duplicate Standard…` button is available, calling `standards::duplicate_params` and the `custom_standard` command.
4. For an annotation family, the same dialog is opened as `TextTypeDialog::family(doc, types, name, symbols)` (`crates/ui-egui/src/editor/text_types.rs`) and edits the family's own types (the family document draft), not project types.
5. There is no separate list of all project types and no separate "Text Types" window in `main`.

### 1.4. Where project `TextType` are actually used

1. **Notes** — `Element::Text(Note)` with `Note.type_name`. This is the only branch in `Element::lib_refs_mut` that passes `&Kind::TextType`: `Element::Text(n) => f(&Kind::TextType, &mut n.type_name)`. Therefore `rename_entry` already updates note references, and `Model::check` requires every note's type to exist in `Model::text_types`.
2. **Annotation family labels** — symbol `Symbol.text: Option<Label>` with `Label.text_type: Option<String>` (`crates/core/src/family.rs`). `Family::text_type(project, name)` (`crates/core/src/family/annotation.rs`) first looks up the type in the family's own map `Family::text_types`, and if absent — in the project `Model::text_types`. That is, a label of a family that has no own type with that name uses the project type by name. Currently:
   - `Model::lib_refs_mut` does not traverse `Family::symbols[*].text.text_type`;
   - `text_type delete` checks only notes;
   - `rename_entry` does not update such family labels.
3. **Technical standard** — `StandardDefinition.text_types`: the built-in standard under `standard_locked()` forbids any writing/deletion of project types; a custom standard stores its types in the definition (updated by `standard_text_type_changed`, keys are renamed via `rekey_names` in `lib_refs_mut`). The `owned` mark in the `text_type {}` response shows which types exist in the current standard's definition.
4. **The following do not reference project `TextType`:**
   - schedules: `Schedule` (`crates/core/src/model.rs`) and `Field` (`crates/core/src/schedule.rs`) have only `name`, `formula`, `kind`, `heading`, `total`, `filters`, `sort`, `grouped`, `takeoff` — there are no `text_type`, `heading_text_type`, `cell_text_type` fields; in Schedule Properties (`crates/ui-egui/src/properties.rs`, `SCHEDULE_TABS`) there are only the Fields / Filter / Sorting/Grouping tabs;
   - tables and title blocks: `TableStyle` defines its own `text_height`/`title_height`/`heading_pen`, `TitleBlock` has its own `font` and text sizes;
   - dimensions, coordinates, levels, sections, elevations, grids: their types build their own `TextType` through `lettering()` or use the heading family, not `Model::text_types`.
5. Therefore, in this task there are **no** requirements for Schedule Properties (Default/Heading/Cells Text Type) and quick links from them: such fields and tabs do not exist in `main`. They must not be added.

### 1.5. Defects and gaps in `main` to close

1. `text_type delete` currently removes the type from `text_types` **before** checking references and checks only the first note. All usages must be collected before deletion, the command must refuse with a clear message and not modify the model on refusal.
2. Annotation family labels that resolve to a project type by name (`Family::text_type`) must be accounted for, both in `delete` and in `rename` (rename only references that really point to the project type, not to the family's own type).
3. The `text_type {}` response lacks information about type usage. It must be returned by the core so that the dialog and the command see the same picture.
4. Type name validation (non-empty, not longer than `MAX_TEXT`, no control characters, no duplicates) must be in the dialog; it is also useful to reject such names in the `text_type` command itself for creation/renaming, without breaking the previous call without `name` (listing).

## 2. Goals

1. Add a **Text Types** item to `Manage > Annotation Settings` that opens a modal **Text Types** dialog — a unified manager of all project text types.
2. In the left part of the dialog, show a list of all `Model::text_types` types with the actual font (`drawn_with`), size and usage, with a mark for standard types (`owned`) and a read-only mode when the built-in standard is locked.
3. In the right part, allow editing the selected type in all properties: colour, border (`Show Border`, `Border Line Weight`, `Leader/Border Offset`), font with search, size, `Bold`, `Italic`, `Underline`, `Width Factor`.
4. Add **New… / Duplicate… / Rename… / Delete** operations through the `text_type` command, with name validation, updating/checking all model references, Undo/Redo support and standard behaviour.
5. Show a sample text preview in the selected/edited type: Latin and Cyrillic in both upper and lower case, digits, `mm`/`m²` units, taking into account bold/italic/underline, width factor, colour, font, size and border (`border`, `border_pen`, `border_offset`). For `BIMCraft Lettering`, lowercase letters must be displayed.
6. Preserve the existing `Properties → Edit Type → Text Type Properties` path for notes and annotation families and its behaviour; reuse a shared field form/validation so the dialogs do not diverge.

## 3. Non-goals

- Do not change the `TextType` model or the `.bimc` format (apart from necessary fixes to reference checking/updating, without changing the serialization format).
- Do not add text types to schedules, tables, title blocks, dimensions, grids, levels, sections, elevations — in `main` they have their own font/height settings.
- Do not change Schedule Properties or add buttons/tabs there: in `main` there are no text type settings there.
- Do not move annotation families' own text types into the manager (they stay in the family editor's `Text Type Properties`).
- Do not change built-in standard behaviour: its types are read-only until the standard is duplicated.
- Do not change export formats (PDF/sheet/DXF) — they already read `TextType`.
- Do not do automatic type replacement when deleting a used type — in the first iteration, only a refusal indicating usages.

## 4. UI requirements

### 4.1. Item in Annotation Settings

In `ribbon::choices` of the **Annotation Settings** button (`crates/ui-egui/src/lib.rs`), add a list row:

- label **Text Types** (via `bimcraft_i18n::msg!`/`lang::t`; Russian translation — «Текстовые типы» / «Шрифты»);
- icon from existing ones: `Icon::Text` (available in `icons.rs`);
- tooltip: `Text Types: the project's fonts and text types — family, size, bold/italic/underline, width factor, colour and border; used by notes and annotation family labels`;
- clicking opens the modal **Text Types** dialog via a new `BimApp` state, e.g. `text_types_dialog: Option<texttypes::TextTypesDialog>`;
- the open button `Annotation Settings` (`open`) must account for `self.text_types_dialog.is_some()`;
- add the new module (e.g. `crates/ui-egui/src/texttypes.rs`) as a line in the module map `crates/ui-egui/CLAUDE.md`;
- the dialog closes on Esc, the close button (`Modal::should_close()`), the Cancel/Close button; width is fixed via `Modal::width(...)` (recommended 760.0, less than `window::MIN_SIZE[0] = 900.0`), the window does not stretch wider than the set width with long names/tooltips; the body scrolls in `style::dialog_room`, footer buttons remain within the `MIN_SIZE` window (900×560);
- after any command — `ctx.request_repaint()`, so that updates happen on the software renderer too.

### 4.2. Text Types dialog: composition

#### Left part — list of project types

- All keys of `Model::text_types` in a stable order: built-in `2.5mm`, `3.5mm`, `5mm` (among those present) are pinned at the top in that order, the rest — alphabetically (e.g. `lang::sort_key`).
- In list rows/columns:
  - `Name` — type name;
  - `Font` — the actually selected family (`drawn_with`/`text::resolve(&t.font, false, false).family()`); if it differs from `t.font`, show a mark `Drawn with: <family>` or an explanation for the selected type;
  - `Size (mm)` — size;
  - `Used by` — number of usages (notes + family labels); detailed list — in the Delete message and/or tooltip;
  - mark for types from the standard definition's `owned` (e.g. `(standard)`), if the standard contains them; under `standard_locked()`, a common banner `Built-in — read-only` is additionally shown.
- The list scrolls; a click selects the row and loads it into the right part; a double click on a row also selects it and moves focus to the properties field (or opens editing — the right part always shows the selected properties anyway).
- If there are no types, the list is empty, the right part shows an empty state; the New… button is available if the standard is not locked.

#### Right part — properties of the selected type

The field set, labels and constraints are the same as in `TextTypeDialog` (`notes.rs`). It is recommended to extract a shared form drawing/validation function from `TextTypeDialog` and use it in both dialogs so that the fields do not diverge.

- `Color` — existing colour picker (`colour::srgb`);
- `Border Line Weight` — `DragValue` 0..=`MAX_PEN` (0..16);
- `Show Border` — checkbox;
- `Leader/Border Offset` — `DragValue` 0..=50 mm, step 0.1, `max_decimals(2)`, suffix ` mm`;
- `Text Font` — `ComboBox` with substring search (`Search fonts`, field `find`, filtering `text::families()` case-insensitively); the selected value is `t.font`;
- substitution hint: `Not on this system: drawn with <family>` (when `text::resolve(&t.font, false, false).family()` does not match `t.font` case-insensitively);
- `Text Size` — `DragValue` 0.1..=100 mm, step 0.1, `max_decimals(2)`, suffix ` mm`;
- `Bold`, `Italic`, `Underline` — checkboxes;
- `Width Factor` — `DragValue` 0.1..=10.0, step 0.01, `max_decimals(2)`;
- under `standard_locked()` the fields are locked, `Built-in — read-only` and an explanation about the standard are shown; for a custom standard the fields are available, and changes via `text_type` update its definition.

Fields in the right part edit a draft of the selected type. Applying happens on Apply/OK; Cancel/Esc/close discard unsaved edits and close the dialog. While the fields contain unsaved changes, switching to another row and the New…/Duplicate…/Rename…/Delete buttons are disabled with the tooltip "Apply or Cancel your changes first" (or equivalent), so that unsaved edits are neither lost nor applied silently. A validation error is shown in the dialog (not in the status bar, which may be covered by the modal window), and the entered values are preserved.

#### Preview (Sample)

- The **Sample** area under the properties (or above them) draws a sample line in the selected font, size, bold/italic/underline, width factor, colour and, if `Show Border`, a border with `border_offset` and `border_pen`.
- The sample text contains Latin and Cyrillic in both upper and lower case, digits and units; for example: `Aa Bb 2.5 mm — Living / Кухня 48.0 m²`.
- The sample updates immediately when the field draft changes (without Apply) and when the selected type changes.
- Draw the sample using core facilities (`text::layout`/`render` or equivalent drawing with the same font), not the default egui font; verify that lowercase letters of `BIMCraft Lettering` are visible and that Cyrillic/Latin/digits/`mm`/`m²` are rendered.
- With `Show Border`, the border is drawn around the text with the offset `border_offset` mm and pen `border_pen` (scaled for the on-screen sample); text colour is `t.color`.

#### Action buttons

Located in a toolbar above the list or above the right part; all changes go only through `Session::execute` commands (`self.exec`/`self.run`), not through direct `Model` mutation:

- **New…** — asks for a name (default a free name based on the selected type, e.g. `2.5mm 2`, or `New Text Type`; `2.5mm 2` is recommended when `2.5mm` is selected). Confirmation sends `text_type {"name": <new>, "like": <selected>}`; if nothing is selected — without `like` (the core takes `TextType::default()`: Arial 2.5 mm). After success, the new type is selected.
- **Duplicate…** — asks for a name (default `<name> 2`, the next free one) and sends `text_type {"name": <new>, "like": <selected>}`. After success, the copy is selected.
- **Rename…** — asks for a new name (default the current one), sends `text_type {"name": <old>, "rename": <new>}`; on success the renamed type is selected, and if the active Text tool used the old name (`self.types["text"]`), update it to the new one (as in `TextTypeDialog`).
- **Delete** — sends `text_type {"name": <selected>, "delete": true}`. On refusal (the type is used), show the core message in the dialog, do not change the selection or the model. On success, select the adjacent type: the next one in the list if it exists, otherwise the previous one; if no types remain — clear the selection. Undo restores the type.
- **Edit…** is not required if properties are edited inline in the right part; the existing `Text Type Properties` remains a separate dialog for notes/families.
- For the built-in standard (`standard_locked()`): New…/Duplicate…/Rename…/Delete are unavailable; in the footer/header there is a `Duplicate Standard…` button that, via `standards::duplicate_params(&self.session.model)` and the `custom_standard` command, creates the project's custom standard (`from_project: true`, `set: true`), after which the dialog re-reads the model and becomes editable (show an error in the dialog).

#### Name validation

Before sending New…/Duplicate…/Rename…, validate the entered name in the dialog:

- empty or whitespace-only — error in the dialog;
- longer than `MAX_TEXT` (256 characters) — error;
- contains control characters (`char::is_control`) — error;
- on New/Duplicate the name is already taken; on Rename the name is taken by another type — error (text like `There is a text type ... already` / core message about the taken name);
- on error, the input field remains open with the entered text, the model is not changed; the error is not lost;
- the `text_type` command must also reject invalid names on creation/renaming (control characters, too long a name — already rejected by `string()` via `MAX_TEXT`, an empty name for `rename` — an explicit error), while the `text_type {}` call without `name` still returns the list, and previous valid calls work as before.

#### Footer

- For an editable project/custom standard — buttons **OK**, **Cancel**, **Apply** (as in `typeprops::foot`):
  - Apply applies the selected type's draft with a single `text_type` command without closing; validation/command errors are shown in the dialog, edits are not lost;
  - OK applies and closes only on success; on error the dialog stays open with a message;
  - Cancel/Esc/close discard unsaved fields and close.
- Sending field changes is one `text_type` call with the full set of parameters (as `TextTypeDialog::params`), so that Undo cancels the property change in one step.
- For the locked built-in standard, fields and structural operations are unavailable; `Built-in — read-only`, an explanation, and the `Duplicate Standard…` button are shown; OK/Cancel close without writing.

### 4.3. Existing Text Type Properties

- Do not remove or break `Properties → Edit Type → Text Type Properties` for notes (`TextTypeDialog::new`) and for annotation families (`TextTypeDialog::family`, `editor/text_types.rs`).
- Preserve Duplicate…/Rename…/OK/Cancel/Apply, the behaviour of Duplicate Standard…, moving the type to the selected notes on OK, the tests `tests/notes.rs` and `tests/family_text_types.rs` (their logic must not break).
- Extract the shared properties form/validation into a helper used by `TextTypeDialog` and the new `TextTypesDialog`, so that the field set and constraints match.

## 5. Core and model

1. **References to `TextType` in the model.** Account for all real references in `main`:
   - notes: `Element::Text(Note { type_name, .. })`;
   - annotation family labels: for each `family` in `Model::families`, each `Symbol` with `sym.text = Some(label)` and `label.text_type = Some(name)`: if `!family.text_types.contains_key(name)`, the label resolves to the project type `name` via `Family::text_type(project, name)`. If the family has its own type with the same name, the reference to the project type is not counted (the label uses the family type).
   - the standard definition (`StandardDefinition.text_types`) is already synchronized by `standard_text_type_changed`/`rekey_names`; no need to change this, except for correct behaviour on rename/delete.
2. **Shared function for type usage in the core.** Add a helper in `bimcraft-core` (e.g. `Model::text_type_usage`/a function in `text.rs`) returning, for a type name, the list of usages:
   - notes: id (`Element::Text` with `type_name == name`);
   - family labels: pairs `{family, symbol}` (family name and symbol index in `symbols`), only for fallback references to the project type.
   Use it both in the `text_type` command and in the UI (so that the `Used by` counter matches the checks).
3. **`text_type` (list, without `name`).** Keep the keys `types`, `fonts`, `drawn_with`, `owned` and add `usage` (or `used_by`; one stable key, `usage` recommended): an object per type name with usage lists, for example:
   ```json
   "usage": {
     "2.5mm": {"notes": [100000], "families": [{"family": "Tag", "symbol": 0}]},
     "5mm": {"notes": [], "families": []}
   }
   ```
   For unused types — empty arrays; all `types` keys must also be present in `usage`. The old response keys and their format must not change (adding a field is backward compatible).
4. **`text_type delete`.**
   - First (before `text_types.remove`), check usage via the helper from item 2; if used — return an error and do not modify the model.
   - The refusal message must name what uses the type: note ids (e.g. `note 100000 is of \`2.5mm\`; give it another type first` — keep the recognisable form for notes) and/or families/symbols (`annotation family \`Tag\` symbol 1 uses \`2.5mm\``). If there are several usages — list them (or the first few with a total count, but necessarily both notes and families if present).
   - Only when there are no usages, delete the type and call `standard_text_type_changed(&name, None)`; return `{"deleted": name}`.
   - After a refusal, the model and all references are unchanged (including on `Session` rollback).
5. **`text_type rename`.**
   - Update `Note.type_name` via the existing `rename_entry(m, &LibKind::TextType, &name, &to)` (or equivalent).
   - Additionally update fallback references of annotation family labels: if the family has no own type `old` and the label `label.text_type == Some(old)`, replace the name with `to`; do not touch families' own types and labels that reference the family's own type `old`.
   - Do not change the serialization format of family labels and `.bimc`: for this, update family labels inside the rename operation (e.g. in `rename_entry` for `LibKind::TextType` or a separate helper called from `text_type rename`), rather than extending `lib_refs_mut` in a way that changes GUID serialization of family labels. Also account for the `rename_entry(..., TextType, ...)` call during standard migration (`commands.rs`), so that references do not remain on the old name.
   - After renaming, no references to the old name must remain; `Model::check` must pass; a taken name — an error without modifying the model; `standard_text_type_changed`/`rekey_names` for a custom standard keep consistency.
6. **`text_type` create/update.** The API does not change: `name`, `like`, `font`, `size`, `bold`, `italic`, `underline`, `width_factor`, `color`, `border`, `border_offset`, `border_pen`. `color` — `#rrggbb` or `[r, g, b]`; `font` — only a font known to the system/bundled (or already set on this type, so an old file can be opened); validation errors — clear English core messages suitable for the dialog. Type name validation: non-empty after `trim`, not longer than `MAX_TEXT`, no control characters (for `rename` — an error instead of silently ignoring an empty name).
7. **Standard.** Do not change `Model::standard_locked()` behaviour: with the built-in standard, `text_type` rejects writing/creation/renaming/deletion with `standard_types_lock`; the manager shows read-only and `Duplicate Standard…` via `custom_standard`. With a custom standard, types are editable, and `standard_text_type_changed` updates its `text_types`.
8. **Compatibility.** Old `.bimc` files are read unchanged; the file format does not change; `FORMAT` is not bumped; the `text_type` command with previous parameters works as before; old projects where family labels reference project types are read and drawn as before.

## 6. Acceptance criteria

| #   | Action | Expectation |
| --- | --- | --- |
| 1 | `Manage > Annotation Settings` | The list has **Text Types**; a click opens the modal **Text Types** dialog; the window does not stretch wider than the set width; Esc/close/Cancel close it |
| 2 | Open the **Text Types** dialog in a new project | `2.5mm`, `3.5mm`, `5mm` are visible (Arial, 2.5/3.5/5 mm), `Used by` counters; selecting a row shows all properties and Sample |
| 3 | Change `2.5mm`: font → `IBM Plex Sans`, size → `3.0`, Bold, colour → red; OK/Apply | The `TextType` model is changed; all notes of this type are redrawn with the new parameters; the change is undone by one Undo |
| 4 | New… or Duplicate… with name `2.5` | New type `2.5` created; it appears in the list, in the Type Selector of the Text tool/note properties and applies to the new/selected note; Undo removes the creation |
| 5 | Rename `2.5` → `Arial 2.5` | The name changes in the list and in all references: `Element::Text.type_name`, as well as fallback labels of annotation families (`Label.text_type` when the family has no own type with that name); no old references to `2.5` remain; Undo restores |
| 6 | Delete a type used by a note or a family fallback label | Refusal with a message naming which note (id) or family/symbol uses the type; type and references unchanged, error shown in the dialog |
| 7 | Delete an unused user type | Type deleted; selection moves to the adjacent item in the list (or previous/cleared if the list is empty); Undo restores the type |
| 8 | Empty/taken/too long/with control characters name on New…/Duplicate…/Rename… | Error in the dialog; entered values are not lost; model unchanged; on Rename a name taken by another type is rejected |
| 9 | Project with built-in standard (`standard_locked()`, e.g. UA or selected ISO/NBR) | Fields and New…/Duplicate…/Rename…/Delete are unavailable; `Built-in — read-only` is shown; `Duplicate Standard…` creates a custom standard, after which editing is available |
| 10 | Click `Edit Type` on a note / change type via Properties | Existing **Text Type Properties** still opens and works (fields, Duplicate…, Rename…, OK/Cancel/Apply); an annotation family still edits its own types in its own `Text Type Properties` |
| 11 | Sample preview | Immediately reflects font/size/bold/italic/underline/width factor/colour and border (`Show Border`, `border_pen`, `border_offset`); contains Latin and Cyrillic in both cases, digits, `mm`, `m²`; `BIMCraft Lettering` shows lowercase letters |
| 12 | Software renderer; long names/tooltips; `MIN_SIZE` | After changing fields/list, the frame updates (`ctx.request_repaint()`), without freezing; long names/tooltips do not stretch the window; with 40 types and `MIN_SIZE` (900×560) the dialog and buttons stay within the window, lists scroll; Esc closes |
| 13 | Repeated call `text_type {}` | The response contains the previous `types`, `fonts`, `drawn_with`, `owned` and the new `usage` with correct notes and family fallback labels |
| 14 | Direct call `text_type {"name": "X", "delete": true}` for a used type | The error lists usages; model unchanged; for an unused type `{"deleted": "X"}`; under `standard_locked()` — writing/deletion refused |

## 7. Tests and checks

- **Core unit tests** (`crates/core/src/text_tests.rs` or the corresponding module):
  - `text_type {}` contains `types`, `fonts`, `drawn_with`, `owned`, `usage`; `usage` reflects notes and fallback labels of annotation families, but does not count references to the family's own type;
  - `rename` updates `Element::Text.type_name` and the family fallback label; the family's own type and its label are not renamed; `Model::check` passes; no old references remain;
  - `delete` refuses for a type used by a note; for a type used only by a family fallback label; on refusal the model is unchanged; an unused type is deleted; the message names the note id / family and symbol;
  - `text_type` under `standard_locked()` does not write, rename or delete; `owned` / `standard_text_type_changed` for a custom standard are still consistent;
  - invalid names (control characters, too long, empty `rename`) are rejected; old `text_type` calls work as before; colour in both formats and font substitution are checked.
- **UI tests** (`crates/ui-egui/src/tests/`, a new `text_types.rs` with `mod text_types;` in `tests.rs` or an addition to `notes.rs`/`lineweights.rs` under egui_kittest):
  - `Annotation Settings` contains `Text Types`, a click opens the dialog, `2.5mm`, `3.5mm`, `5mm` are visible in the list; the selected type shows fields and Sample; Esc/close/Cancel close;
  - changing `2.5mm` (font/size/bold/colour/border) through the dialog fields changes `session.model` and is undone by one Undo; the preview updates;
  - New/Duplicate/Rename/Delete work through the dialog; an empty/taken/long name shows an error, preserves input and does not change the model; deleting a used type shows the core error; deleting an unused one selects the adjacent type; Undo restores;
  - a project with the built-in standard: fields and Delete/Rename/New/Duplicate are unavailable, `Built-in — read-only`, `Duplicate Standard…` unlocks editing;
  - the existing `tests/notes.rs` (Edit Type on a note opens Text Type Properties and works) and `tests/family_text_types.rs` (the family dialog edits its own types) stay green;
  - in `tests/smallest.rs`, add a scenario with 40 text types and long names at `MIN_SIZE`, checking that the dialog and its buttons stay within the window.
- **Translations:** new UI strings (`Text Types`, tooltips, `New…`, `Duplicate…`, `Rename…`, `Delete`, `Sample`, `Used by`, `Size (mm)`, `Built-in — read-only`, validation messages, etc.) — via `bimcraft_i18n::msg!`/`lang::t` and updating catalogs with the `cargo i18n update` and `cargo i18n check` commands from the repository root (alias in `.cargo/config.toml`).
- **Documentation:** update `docs/areas/views-and-graphics.md` (the section about text types and Annotation Settings), `docs/areas/desktop.md` (Annotation Settings / the `texttypes.rs` module and dialog description), and, if needed, `docs/areas/annotation-families.md` (updating fallback references to project types on rename/delete), and the module map `crates/ui-egui/CLAUDE.md`.
- **Checks:** per project/user rules — `cargo fmt --check`, `cargo clippy` (without `--all-targets`), tests are not run without an explicit user request; verification is up to the user.

## 8. Code landmarks

- `crates/ui-egui/src/lib.rs` — the **Annotation Settings** button and the `ribbon::choices` list, modal window state of `BimApp` (`line_weights_dialog`, `line_styles_dialog`, `fill_patterns_dialog`, `asset_manager`, `halftone_dialog`; add `text_types_dialog` here).
- `crates/ui-egui/src/notes.rs` — `TextTypeDialog`, `text_type_window`, `text_type_dialog`, fields/validation of colour, border, font, size, style; `TextTypeDialog::params`.
- `crates/ui-egui/src/typeprops.rs` — shared `head`, `table`, `foot`, `foot_height`, `error`, `Naming`, `Head::{Switch, Duplicate, Rename}`, `WIDTH`, `run_for_type`.
- `crates/ui-egui/src/properties.rs` — `edit_type` (opening Text Type Properties for a note/tool); Schedule Properties (`schedule_window`, `SCHEDULE_TABS`) — do not touch.
- `crates/ui-egui/src/editor/text_types.rs` — Text Type Properties of an annotation family (`TextTypeDialog::family`).
- `crates/ui-egui/src/colour.rs` — `colour::srgb` for text colour; `style::dialog_room`/`popup.rs` — width/scrolling of the modal dialog; `window.rs` — `MIN_SIZE`.
- `crates/core/src/commands.rs` — the `text_type` command, `rename_entry`, `standard_types_lock`, `string`/`name_param`, `colour`.
- `crates/core/src/text.rs` — `TextType`, `TextType::check`, `types`, `default_type`, `families`, `resolve`, `known`, `DEFAULT_SIZE`.
- `crates/core/src/model.rs` — `Model::text_types`, `Model::standard_locked`, `standard_definition`, `standard_text_type_changed`, `Model::check` (`annotation_ok` for notes), `Model::lib_refs_mut` and `Element::lib_refs_mut`.
- `crates/core/src/library.rs` — `Kind::TextType`, `rekey_names`, `lib_refs_mut` (GUID serialization).
- `crates/core/src/family.rs`, `crates/core/src/family/annotation.rs` — `Family::text_types`, `Family::text_type(project, name)`, `Symbol.text: Option<Label>`, `Label.text_type`, `check_text_types`.
- `crates/core/src/standards.rs` — `StandardDefinition.text_types`, `adopted_text_type`, `MAX_TEXT_TYPES`; `crates/ui-egui/src/standards.rs` — `duplicate_params`.
- `crates/ui-egui/src/icons.rs` — `Icon::Text`, `Icon::AnnotationSettings`.
- `translations/ui/bimcraft-ui.pot` / `.po`, `translations/project/bimcraft-project.pot` / `.po`; `crates/i18n/CLAUDE.md`, `docs/areas/translations.md`.
