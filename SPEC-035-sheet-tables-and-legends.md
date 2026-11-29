# SPEC-035. Tables, legends and text blocks on sheets

Status: **implemented** (PR #683, CI)
Date: 2026-11-22; implementation: 2026-11-29
Project: BIMCraft 028 (Rust; `crates/core/src/schedule.rs` — `fields` :725, `standard` :163,
`Material` :191; `crates/core/src/sheet.rs` — `place`, `title_block` :373;
`crates/core/src/render.rs`; `crates/core/src/commands.rs`)
Source: task 2026-11-20: specification sheets (lumber, fasteners, fire protection, installation,
loads) and general data had to be made in CADCraft — sheets have no arbitrary tables.
Related: ТЗ-П-029.1 (section viewport cards), ТЗ-029 (depth clipping), ТЗ-032 (material
takeoffs), ТЗ-028 (details).
Task type: a new kind of annotation on a sheet; the model and the file are extended additively.

> **In short.** In BIMCraft, specifications are schedules, and they can only do what the model's
> categories have. General data, a fastener table, installation requirements, foundation loads —
> these are arbitrary tables and text blocks, which sheets do not have. Because of that, half of
> the construction drawing sheets end up in CAD. Sheets need `table`, `legend` and `note_block`,
> with data from the model, from parameters and from schedules.

## 0. General working rules

1. Language — Russian; code and strings — English; window strings — through `msg!`/`t()`.
2. Tests — only on request; CI separately. Allowed: `check`, `build`, `clippy` (without
   `--all-targets`), `fmt --check`, `i18n check`.
3. Commits: the table model and the file → rendering → the command → editing → legends → i18n/docs.
4. No new dependencies; no `unsafe` is added.
5. Old projects are read as they are; tables are a new element, with no migration.

## 1. The essence of the problem

| Capability | Command in 028 | Limitation |
|---|---|---|
| Specification | `schedule {category, fields, …}` | only a category's fields and formulas |
| Sheet | `sheet`, `place` | places views and schedules |
| Heading | `title_block`, `title_values` | the title block's fields, not a table |
| Text | `text {view, at}` | paragraphs, without columns and frames |
| 2D | `detail_line`, `filled_region` | a table can be "drawn" with lines, but it is not a table |

What is done by hand: a fastener table (12 rows), the contents of a set, installation requirements,
foundation loads. In CAD that is 6 sheets; in BIMCraft there is nothing to assemble them with,
except drawing lines.

## 2. Goals

1. `table` on a sheet (and in a view): columns, rows, headings, merged cells, alignment,
   column widths, style (frames, font, row height).
2. Data sources: literal values, project parameters (`{Parameter}`), schedule totals,
   CSV/XLSX, formulas (`{Total} * 1.05`).
3. `legend` — a table of a category's types: sample/symbol + name + parameters (walls, doors,
   details).
4. `note_block` — a numbered text block with one common style (general data, requirements).
5. Editing on the sheet (add/delete a row, change a cell), refreshing data from the model.
6. PDF/SVG printing, moving between sheets, copying.

## 3. Non-goals

- No full spreadsheet editor (Excel-like formulas, pivot tables).
- No arbitrary graphics inside cells (apart from the sample in a legend).
- No collaborative table editing (Co-Work — separately).
- No importing a whole .docx/.xlsx — data only.

## 4. Key decision

**A table is an annotation element of a sheet (or of a view) with cells, not a set of lines.**

| Option | Consequence |
|---|---|
| Draw with lines + text | not editable, not refreshed, breaks on edits |
| Schedules only | does not cover arbitrary data |
| **`table` with cells and sources** | editable, refreshed from the model, printable |

Model: `Table { view: SheetId|ViewId, at: P2 (paper mm), columns: [{width, align, heading}],
rows: [[Cell]], merges: [{row, col, span}], style: TableStyle }`. `Cell` = text + source
(`literal`, `parameter`, `schedule`, `formula`).

## 5. Stage A. Model and file

- `Table`, `TableStyle` (font, row height, line weight, heading fill).
- Serialization with `default`; old files without tables.
- `elements` returns `kind: "table"`, `at`, `size`, `rows`, `columns`.
- In the Project Browser — under the sheet.

## 6. Stage B. Rendering

- Grid, merges, text wrapping to the width, alignment (L/C/R, top/middle/bottom).
- Row height by content or fixed; automatic column width.
- Printing: lines by weight (0—16), text by type; PDF/SVG.
- Clipping/moving onto another sheet when moved.

## 7. Stage C. The `table` command

```json
{"sheet": "KD-14", "at": [20, 200],
 "columns": [{"heading":"No","width":10},{"heading":"Name","width":110},
             {"heading":"Qty","width":30,"align":"right"}],
 "rows": [["1","Screw 8×220","900"],["2","Nail 3.1×90","4 500"]],
 "style": "KD"}
```

- `view` — a sheet (number) or a view; coordinates are paper mm (sheet) or view mm.
- `rows` — literals or `{value, source}`; sources: `{"parameter": "Mark"}`,
  `{"schedule": "Wall panels", "field": "Area m2", "total": true}`, `{"formula": "{Area}*1.05"}`.
- `merges` — [{row, col, span}] horizontally (vertical ones — in v2).
- `modify {id, rows, columns, at}`; `edit_boundary` is not needed.
- Returns: `{id, rows, columns, size}`.

## 8. Stage D. Editing on the sheet

- Double click — edit a cell; Tab/Enter — move on; insert/delete a row.
- Refreshing data: `refresh_table {id}` — read parameters/schedules again.
- Copying a table between sheets (`copy`/`paste`).
- Undo — one step per operation.

## 9. Stage E. Legends and text blocks

- `legend {sheet, at, category: "walls", types: [...], columns: ["Type","Thickness"]}` —
  a type's sample (hatch/symbol) + a caption.
- `note_block {sheet, at, width, items: ["1. …","2. …"], style}` — numbering, line wrapping,
  one common style; text edited as with `text`.
- Both print and are part of `elements` (`kind: "legend" | "notes"`).

## 10. Test plan

1. A 12×5 table: sizes, text wrapping, alignment, printing to PDF.
2. Merged cells: a heading over 2 columns, the frame is not doubled.
3. Sources: parameter, schedule total, formula — values match the model.
4. `refresh_table` after a model change refreshes the numbers.
5. A legend: 5 wall types, samples and captions.
6. `note_block`: 9 items, wrapping, numbering.
7. Save/open: tables and sources are kept.
8. Regression: sheets without tables are unchanged.

## 11. i18n and documentation

- "Table", "Legend", "Notes", "Column", "Row", "Merge", "Refresh".
- `docs/areas/schedules.md` — tables vs schedules; `docs/areas/export.md` — printing.

## 12. Acceptance criteria

- [ ] `table` creates and prints a table on a sheet.
- [ ] Merges and text wrapping work.
- [ ] Sources (parameter/schedule/formula) and `refresh_table`.
- [ ] Editing on the sheet and copying.
- [ ] `legend` and `note_block`.
- [ ] Save/open, regression, the tests of §10, i18n, documentation.

## 13. Risks and questions

| Risk | Answer |
|---|---|
| A table drifts from the model | `refresh_table`, sources rather than a copy of numbers |
| A complicated editor | v1: a cell, a row, horizontal merges |
| Fonts and Cyrillic | a text type with a system font (see ТЗ-022) |
| Many tables on a sheet | paper mm, a check that it stays on the sheet |

1. Are vertical merges needed in v1?
2. Is importing a whole CSV into a table needed?
3. Is linking a table to a particular schedule needed (one "refresh" button)?

## 14. Definition of Done

- [ ] The model of a table/legend/notes in the file and in `elements`.
- [ ] Rendering and printing.
- [ ] `table` with sources and `refresh_table`.
- [ ] Editing on the sheet.
- [ ] `legend`, `note_block`.
- [ ] Tests, i18n, documentation.

## 15. Actual implementation (2026-11-29)

Below is what was done beyond/otherwise than the original design. This is an addition, not a
replacement of sections 1–14: the old wording remains the history of the task, the actual
behaviour is here.

### 15.1. Names and model

| What | How it is done |
|---|---|
| UI name | **TextTable** (Annotate → Text → TextTable button, dialog, Project Browser, command label). The command id stayed `table` for compatibility |
| Element | `Element::Table(crate::table::Table)`, the category in a file — `"table"` |
| Kinds | `TableKind`: `table` (TextTable), `legend`, `notes` |
| Fields | `view`, `at`, `kind`, `columns`, `rows`, `merges`, `style`, `title`, `of`, `types`, `items`, `width` |
| Legend | the category is stored in **`of`**, not `category`: `category` is the `Element` tag, and a field with the same name broke reading a file (`legend` was read as a wall). This matters for compatibility |
| File format | `FORMAT` raised to **22**; older versions do not know `table` and will refuse to open the file rather than read it wrongly. No migration is needed: a 21 file has no tables |
| Lenient | `lenient::element` knows `"table"` |
| `elements` | returns `kind`, `size`, `columns`, `rows` (already resolved sources), `level: null` |

### 15.2. Commands

Implemented:

- `table {id?, sheet?, view?, at, columns?, rows?, merges?, style?, title?, width?}`;
- `legend {id?, sheet?, view?, at, category, types?, columns?, title?, width?, style?, merges?}`;
- `note_block {id?, sheet?, view?, at, width?, items, title?, style?}`;
- `refresh_table {id | ids}`.

`table`/`legend`/`note_block` with an `id` edit the existing element; `modify` also changes
`at`, `columns`, `rows`, `title`, `width`. A cell is a string or `{value, source}`.

### 15.3. Cell sources

| Source | Actual behaviour |
|---|---|
| `literal` | the text as it is |
| `{"parameter": name}` | a value from Project Information (`params`) or a built-in field (`Project Name`, `Client Name`, `Project Number`…). A parameter of an arbitrary model element cannot be chosen |
| `{"schedule": name, "field": field, "total": true}` | the sum of a numeric schedule column; without `total` — the first row's value. The field is found by heading, including without `(m²)` |
| `{"formula": "..."}` | numbers, `+ - * /`, parentheses, `{Heading}` = the TextTable column's total. No Excel functions, no references to other tables and no percentages |

Sources are recomputed on every drawing; `refresh_table` returns the already resolved rows and
rebuilds a legend's/note block's rows. The TextTable editor does not introduce new sources:
cells are edited as text, and an unchanged cell keeps its source. A source can be created with
the `table` command, MCP or Run Script.

### 15.4. The TextTable editor

- Opened by clicking the TextTable tool on a sheet or by double-clicking a table.
- One **Markdown** field:
  ```markdown
  | 10 | 80 | 30 |
  | No | Item | Quantity |
  | --- | --- | --- |
  | 1 | Screw 8×220 | 900 |
  ```
  The first line is the column widths in mm (`0` — automatic). The second — the headings. `---`
  is skipped. The old format without a widths line is read: then the widths are automatic.
- The **Title**, **Header**, **Rows** fields set the least heights: the table's title row, the
  column heading row and every data row. `0` — by the text. The text is centred both horizontally
  and vertically; if it does not fit, the row grows.
- **Width** sets the overall width; when `> 0` and there are several columns, it scales the
  columns proportionally. For exact widths from the first line, leave `Width = 0`.
- **Esc**, **Close** and a successful **Apply** close the editor and switch the tool to
  **Modify**. An Apply error keeps the editor open.
- The editor has no alignment fields: every cell is centred. The `Column.align` field is kept in
  the model for compatibility, but rendering ignores it.

### 15.5. Rendering

- Sheets, plans, sections, elevations and detail views; PDF/SVG printing together with the sheet.
- Grid, horizontal merges, wrapping to the width, automatic width, the table title, the heading
  fill (if the style enables it), line weights.
- No vertical merges — only `span` to the right.
- A legend's sample is a small frame with a diagonal, not a real hatch/symbol of the type.
  This is a v1 simplification.
- `first_row_height` remains in `TableStyle` for reading old files, but is **not used**: all data
  rows take `row_height`.
- `TableStyle`: `text_height`, `title_height`, `title_row_height`, `heading_height`,
  `first_row_height` (legacy), `row_height`, `heading_pen`, `heading_fill`.

### 15.6. Selection, copying, browser

- A table is an annotation: it is selected, moved, copied/pasted, is part of a detail group, and
  prints.
- Project Browser → **Legends** lists TextTables, legends and note blocks; it opens the sheet
  they stand on. Under the sheet in the tree they are not listed — this differs from the original
  wish in §5.
- Dragging schedules from the Project Browser onto a sheet is a separate task, ТЗ-050; this
  implementation does not have it.

### 15.7. v1 limitations

- No vertical merges and no arbitrary graphics in cells.
- No importing a whole CSV/XLSX and no Excel formulas.
- No separate source editor: a formula/parameter/schedule is set by a command.
- The legend sample is schematic.
- No drag-and-drop of schedules onto a sheet (ТЗ-050).
- `TableStyle.first_row_height` — for compatibility only.

### 15.8. Tests and checks

Added:

- `crates/core/src/table_tests.rs`: a formula over a column, a legend of types, a note block,
  save/open;
- unit tests of the Markdown editor: widths on the first line, an escaped `|`, the old tab
  format;
- checks `fmt --check`, `check`, `clippy` (without `--all-targets`), `i18n check`.

Tests were not run locally (per the project rule); CI — PR #683.

### 15.9. Documentation

- `docs/areas/schedules.md` — TextTable, Markdown, widths, heights, sources;
- `docs/areas/export.md` — tables and legends in printing;
- `CLAUDE.md` — the `table.rs` module line;
- i18n catalogs updated (`cargo i18n update`).

## 16. What is not covered (a check against the code, 2026-11-29)

Sections 1–15 describe the task and the actual implementation. Below is what they do not have:
the exact rules found in the code (`table.rs`, `commands.rs`, `model.rs`, `render.rs`,
`sheet.rs`, `ui-egui/src/table_edit.rs`, `ui-egui/src/browser.rs`, `ui-egui/src/paper.rs`), and
the divergences from the tasks of §7–§10 that have to be decided separately.

### 16.1. Command parameters: what each one takes

| Command | Takes | Does not take |
|---|---|---|
| `table` | `id`, `sheet`, `view`, `at`, `columns`, `rows`, `merges`, `style`, `title`, `width` | `category`, `types`, `items` |
| `legend` | `id`, `sheet`, `view`, `at`, `category`, `types`, `columns`, `title`, `width`, `style`, `merges` | `rows`, `items` |
| `note_block` | `id`, `sheet`, `view`, `at`, `width`, `items`, `title`, `style`, `columns`, `rows` | `category`, `types`, `merges` |
| `refresh_table` | `id` or `ids` | the rest |

- An extra key is an error (`only` in `commands.rs`): parameters are validated strictly.
- `legend` takes `merges`, but rebuilds its rows from the types; `note_block` takes `columns`
  and `rows`, but `rows` are always rebuilt from `items`, while `columns` stay (by default one
  empty column).
- `sheet` — a number, name or id; the value must be a sheet. If neither `sheet` nor `view` is
  given, a new table goes into the level's view (the first plan), not an error: `at` is then in
  view mm.
- `style` — a `TableStyle` object or the string `"KD"` (that is `heading_fill: true`,
  `row_height: 6`).
- `modify` merges any field of the table's JSON: `at`, `columns`, `rows`, `merges`, `style`,
  `title`, `of`, `types`, `items`, `width` and even `kind`. But it does not rebuild the rows:
  after a `modify` with new `of`/`types`/`items` a legend or note block shows the old ones until
  `refresh_table` is called (or `legend`/`note_block` with an `id`).

### 16.2. What is created when parameters are few

| Case | Result |
|---|---|
| `table` without `columns` | two empty columns |
| `table` without `rows` | one empty row |
| `columns: []` | one empty column |
| `legend` without `columns` | `Type`, `Thickness` |
| `note_block` without `columns` | one empty column, no heading row |
| The TextTable tool | columns `Item`, `Quantity`, one empty row |
| The Legend tool | `category: wall`, columns `Type`, `Thickness` |
| The Note Block tool | `width: 90`, `items: ["Note"]` |

### 16.3. How sources are actually resolved

| Source | Rule | When not found |
|---|---|---|
| `parameter` | a key in Project Information (`params`) — **case-sensitive**; built-in fields (`FIELDS`) and `Project Name` — case-insensitive | empty string |
| `schedule` + `total` | the schedule by name, then the field by an exact heading or a heading without the `" (…)"` suffix; only numeric values are summed | empty string |
| `schedule` without `total` | the field's value in the first row | empty string |
| `formula` | see below | empty cell |

- Schedule values are printed with the project's units and precision (`shown_to`): `12.35 m²`,
  not a "raw" number; a formula, however, always gives a number without units.
- A `parameter` value is taken as it is: `true/false` → `Yes/No`, `null` → empty, a number — as
  JSON.
- A formula: numbers, `+ - * /`, parentheses, unary minus; `x` and `X` are multiplication too.
  `{Heading}` — the column's total by heading (case-insensitive); an unknown column = `0`. A
  column's total is computed from the cells' text: spaces and non-breaking spaces are dropped,
  a comma is read as a decimal point. Division by zero and a non-numeric result give an **empty
  cell**, not an error. The result is an integer without a point or two decimal places; `-0` is
  printed as `0`. A formula that is not parsed to the end — an empty cell.

### 16.4. Geometry, drawing and style

- Units: a sheet — paper mm, a view — view mm; `at` is the top-left corner.
- A table's title is centred over the whole width; its band is `title_row_height`, otherwise
  `1.9 × title_height`; under the title a `MEDIUM` rule.
- A text line's height is `max(1.45 × text_height, 3)`, the cell's padding is
  `max(0.5 × text_height, 1)`, every row's least height is 4 mm. `heading_height`,
  `row_height` and `title_row_height` are minimums, not exact heights: a row grows to fit the
  wrapping.
- Automatic column width — the widest line plus two paddings, but not less than 12 mm.
- `width > 0`: with one column the width is exact; with several, the columns are scaled
  proportionally, but each is at least 8 mm, so the sum may exceed the given `width`.
- Wrapping — on spaces only: a word longer than the column overflows it, there is no
  character-by-character breaking. A `\n` in a cell is a forced line break.
- Pens: the frame — `HEAVY`, the rule under the heading — `heading_pen` (default `MEDIUM`),
  inner rules — `FINE`, the legend sample — `FINE` plus a `HAIRLINE` diagonal. The heading fill
  is grey `RGB(238, 238, 238)`.
- A TextTable always draws a heading row, even if all headings are empty; a note block has no
  heading row.
- A legend: the sample is a 7 × 4.9 mm rectangle with a diagonal in the first column of every
  data row; the first column is always 9 mm wider (even when its width is set); the name is
  centred in the remaining room.
- A note block: an item is printed as `N. text`, one column; existing numbering in the text is
  not recognised and is doubled (`1. 1. …`).
- A legend: the first column is always the type's name, its heading does not affect the data;
  for the rest the field is chosen **by the heading text** — `name`/`type` → the type's name,
  `thick` → thickness (walls, floors, roofs, ceilings, toposolids), `width`/`height`/`size` →
  dimensions (doors, windows, columns, footings, runs), `material` → the material (runs only),
  otherwise empty. A `Size` row is printed as `w × h`.
- A legend without `types` lists every type of the category in alphabetical order; `types`
  filters them and keeps the given order.
- All cells are centred both horizontally and vertically; `Column.align` has no effect (see
  15.4).

### 16.5. Merged cells: the actual boundaries

- Only **data rows** can be merged, and only **to the right**; the heading cannot be merged:
  `merges` address rows of `rows`, while the heading is drawn separately. Item §10.2 "a heading
  over 2 columns" is not met by this implementation.
- Overlapping merges are not checked: `check` looks only at the bounds (`row`, `col`,
  `span > 0`, `col + span ≤ columns`).
- A merged cell's height is computed from the first column's width (`merge_width` ignores
  `span`), so the row comes out taller than needed; the text is drawn across the summed width.

### 16.6. The editor: what it does not have (in addition to 15.4)

- The window is 640 px wide; fields: **Title**, **Width** (0–1000 mm), the **Title / Header /
  Rows** heights (0–500 mm), then by kind: Legend — **Category** and **Types** comma-separated,
  Notes — **Items** one per line, TextTable — **Markdown**, for Legend — headings separated
  by `|`.
- Markdown: `\|` is an escaped bar; on saving `\` is written as `\\`, a line break in a cell
  becomes a space. The widths line is optional (it is recognised when every cell is a number or
  empty), so the old format without it is read. The `---` / `:---:` separator is skipped only
  between the headings and the first row. A line without `|` is read as TSV (a paste from a
  table). A short row is padded with empty cells; a cell with unchanged text keeps its source.
- There are no fields for: alignment, merges, `text_height`, `title_height`, `heading_pen`,
  `heading_fill`, removing/changing a source, choosing a category from a list (the category is
  free text).
- Apply with an error keeps the window open and prints the error text inside; Close and Esc
  cancel what was not saved. Apply, Close and Esc switch the tool to **Modify**.

### 16.7. Placement, selection, browser, export

- The TextTable, Legend and Note Block tools work only on a **sheet**: a click places a table in
  0.5 mm steps and opens the editor at once. On a plan, section or elevation a table cannot be
  placed with the tools — only by a command (`table` without `sheet` goes into the level's view);
  a click on a plan silently does nothing (the empty `Tool::Table | Tool::Legend | Tool::NoteBlock`
  arm in `canvas.rs`), although the status hint correctly asks for a sheet.
- Double-clicking a table on a sheet opens the editor; a single click selects it; a table moves
  with Move/dragging, is part of a detail group, obeys annotation visibility, and is deleted with
  Delete or from the browser's menu.
- Project Browser → **Legends** lists all three kinds: the label `TextTable`, `Legend` or
  `Note Block`, with `: title` when a title is set; sorted by label; an item opens the sheet,
  plan or section where the table stands; the context menu has Delete. Under a sheet in the tree
  there are no tables.
- Tables are part of PDF/SVG together with the sheet (through `render::draw`), but do **not**
  reach IFC and the formats that walk elements rather than a drawing: `Element::Table` is not
  handled there.
- `Table::is_blank` is declared but never called — dead code.

### 16.8. Divergences and defects found

| No. | What | Why | What to do |
|---|---|---|---|
| 1 | A sheet (or view) with a table **cannot be deleted** | The `delete` cascade (`commands.rs`, `delete_indexed`) has no `Element::Table`, while `Model::check` refuses a dangling `view` reference: the command rolls back with "table … points at …, which no element of the project is" | Add `Element::Table(t) => gone.contains(&t.view)` to the cascade and a test "deleting a sheet deletes its tables" |
| 2 | The heading cannot be merged across columns | `merges` address data rows, the heading is drawn with `model_row = usize::MAX` | Either allow `row: -1` for the heading, or drop the item from §10.2 and record the limitation |
| 3 | A merged cell gives an extra row height | `merge_width` returns one column's width instead of the `span` sum | Compute the width with `span` |
| 4 | Alignment does not work | `draw` centres everything, `Column.align` is not read | Implement L/C/R and top/middle/bottom, or remove the field from the model |
| 5 | `first_row_height` has no effect | The field is read but not used (15.5) | Remove it from the model or apply it to the first data row |
| 6 | A table can fall outside the view's bounds when fitted | Only `at` goes into the extents, not `at + size` (`render.rs:1587`) | Add the table's size to the extents |
| 7 | Nothing checks that a table fits on a sheet | §13 calls it a risk; there is no check | Warn in `check` or in the UI |
| 8 | `Material` in a legend is empty for walls, doors, windows | `type_value` looks for the material only in `types.runs`; `WallType` has no material field at all | Look for the material in the types of every category that has one (or in the layers) |
| 9 | Unknown names in a legend's `types` are silently dropped | `legend_rows` filters by existing types; if none is left, the error is "a table needs at least one column and one row" | A separate error "no type named … of category …" |
| 10 | `width` may be exceeded | When scaling, each column is at least 8 mm | Compute the limit or warn |
| 11 | Formula errors are invisible | An unknown column = 0, division by zero = an empty cell | Return diagnostics from `refresh_table` |
| 12 | On a plan the table tools silently do nothing | In `canvas.rs` `Tool::Table`, `Tool::Legend` and `Tool::NoteBlock` have an empty arm; the status hint is correct, though ("Click a sheet…") | Show "tables are placed on a sheet" when clicked on a plan |

### 16.9. Limits and checks (summary)

| What | Limit |
|---|---|
| Columns | 64 |
| Rows | 1000 |
| Merges | 1000 |
| Characters in a cell | 1024 |
| Items of a note block | 500 |
| A column heading | `MAX_TEXT` = 256 characters |
| `text_height`, `title_height` | 1–50 mm |
| `heading_height`, `first_row_height`, `row_height`, `width` | 0 … `MAX_COORD` mm |
| `heading_pen` | pen 0–16 |
| A table/legend | at least 1 column and 1 row |
| A legend | a non-empty category that has types |
| A note block | at least one item (or row) |
| A merge | `row`, `col` within bounds, `span > 0`, `col + span ≤ columns` |

### 16.10. Tests: what is covered and what is not

- There are three tests in `crates/core/src/table_tests.rs`: a formula over a column and
  `refresh_table`, a legend of types and a note block, save/open. Plus three unit tests of the
  Markdown editor (widths, an escaped `|`, TSV).
- Not covered: merges and their heights; the `parameter` and `schedule` sources; wrapping a long
  word; the limits of `check`; deleting a sheet with a table; copy/paste; PDF printing; the
  browser; the editor dialog (there are no UI tests).

### 16.11. i18n and documentation: the actual strings

- Interface: `TextTable`, `Legend`, `Note Block`, `Place TextTable`, `Place Legend`,
  `Place Note Block`, `Refresh Table`, `Title:`, `Width:`, `Row heights (0: automatic):`,
  `Header:`, `Rows:`, `Category:`, `Types, separated by commas (blank: all):`,
  `Items, one in a line:`, `Column headings, separated by |:`, `0: as wide as the cells need`,
  `Apply`, `Close`.
- Documentation: `docs/areas/schedules.md` (the "Tables, legends and note blocks" section),
  `docs/areas/export.md`, the `table.rs` module line in `CLAUDE.md`.
