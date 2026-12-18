# SPEC-093. Schedule formatting on sheets

- **Number:** SPEC-093
- **Date:** 2026-12-18
- **Status:** draft, implementation required
- **Source:** Issue #907 (vitorrodriguez, 17.12.2026), item 3: "Schedule formatting: No control over schedule font, border line weights, or suppressing `0` on items without weight"
- **Base version:** BIMCraft 1.0.0-pre.1 (issue was filed against 0.12.0)
- **Task type:** UI + sheet export + schedule commands

## 1. The problem

Native schedules (`schedule`) on sheets cannot be styled to a project standard:

- the font of cells and headings is not configurable (the built-in default is used);
- there is no control over the line weight of table frames/borders;
- an unset parameter is shown as `0` instead of an empty cell.

This makes it hard to lay out sheets in a uniform style with the other annotations (text labels may be Arial while the table uses another font).

In `1.0.0-pre.1` the fix is absent. No relevant work was found.

## 2. Goals

1. Add schedule font control: family, size, style (bold/italic), text color — via a project `text_type` or direct schedule fields.
2. Add control over line weights of frames and schedule cell borders (table projection/grid).
3. Add an option to show an empty cell instead of `0` for items without a weight/parameter (suppress zero / empty cell).
4. Settings apply to the table on the sheet and on PDF export.
5. Old behavior is preserved by default (there must be no regression).

## 3. Non-goals

- Do not add a full table editor as a separate model element.
- Do not change schedule associativity logic (it already works, see the REV01 test in the issue).
- Do not change DWG/DXF export of schedules (PDF/sheet only).

## 4. Data and commands

- The `schedule` command accepts new optional fields:
  - `text_type` — name of the project text type for cells/headings;
  - `border_pen` / `border_weight_mm` — table line weight;
  - `suppress_zero` / `show_zero` — show or hide `0` (empty cell instead of 0).
- When the fields are absent, behavior is as now (default font, standard pen, `0` shown).
- The `schedule` element on the sheet stores the settings in its model; when the table is rebuilt they are used for drawing.
- PDF export takes the font and weights from the schedule settings instead of hard-coded constants.

## 5. Acceptance criteria

| #   | Action                                                       | Expectation                                                |
| --- | ------------------------------------------------------------ | ---------------------------------------------------------- |
| 1   | `schedule {..., "text_type": "Arial 2.5"}`                    | Table headings and cells are printed in Arial 2.5 mm       |
| 2   | `schedule {..., "border_pen": 6}` or `border_weight_mm`       | Frames and cell borders have the given thickness on paper  |
| 3   | Parameter without a value (weight unset), `suppress_zero: true` | The cell is empty, not `0`                                |
| 4   | Schedule without the new fields                               | Behavior as in 0.12/1.0.0-pre.1 (no regression)            |
| 5   | Export of a sheet with a schedule to PDF                      | Font and frame weights in the PDF match the on-screen view |

## 6. Related tasks

- #907 — the original issue
- SPEC-089 (letter spacing) — adjacent typography topic, PR #884 open

## 7. Extended formatting and appearance (iteration 2)

Iteration status: implemented in `BIMCraft-093` (branch `main`, not committed). The iteration covers field formatting in the spirit of Revit and adds table appearance.

### 7.1. Fields (Formatting tab)

A schedule field (`fields` of the `schedule` command) accepts, in addition to the previous ones, optional properties:

- `alignment`: `left` (default) | `center` | `right` — cell alignment and (without a separate setting) heading alignment;
- `heading_alignment`: `left` | `center` | `right` — heading-only alignment;
- `heading_orientation`: `horizontal` (default) | `vertical` — a vertical heading is rotated counter-clockwise on the sheet and in PDF, read bottom-to-top;
- `width_mm`: column width on paper, 1–2000 mm; without a value the column is fitted to its content;
- `hidden`: the column is hidden on the sheet, in PDF and in the on-screen table, but the field still participates in filters, sorting, grouping and formulas; all fields cannot be hidden;
- `format`: `{decimals?: 0..6, show_units?: bool, thousands?: bool, prefix?: string, suffix?: string}` for numeric fields (`number`, `length`, `area`, `volume`);
- `total_format`: the same format separately for the totals row (if it differs from the cell format);
- `varies`: `varies` (the word `<varies>`) | `{custom: "text"}` — what to show in a grouped row where values differ.

`schedule::check` validations: format only on numeric kinds, `decimals` 0–6, `prefix`/`suffix` and `custom` are a single line up to `MAX_TEXT`, column width in range, at least one field not hidden.

### 7.2. Table appearance (`appearance`, Appearance tab)

The `appearance` parameter of the `schedule` command (an object; `null` resets to the default values) and the Appearance tab of the Schedule Properties dialog:

- **Zone styles** `title`, `heading`, `cell`, `total`: `{font?, size?: mm, bold?, italic?, underline?, width_factor?, color?: [r,g,b], background?: [r,g,b]}`. Each zone overrides the base `text_type` (or the built-in single-stroke font) only for its part of the table. `background` is the zone fill on the sheet/in PDF.
- **Layout**: `heading_case`: `as-typed` | `upper` | `lower`; `vertical_alignment`: `top` | `middle` | `bottom`; `wrap`: word wrapping of headings and cells in columns with their own `width_mm`; `stripe`: fill color of every second body row; `title_visible` (default `true`), `title_alignment`: `left` | `center` | `right`.
- **Geometry**: `title_height_mm`, `heading_height_mm`, `row_height_mm`, `total_height_mm` (0.5–500 mm; if the text/wrap is taller, the row grows), `cell_padding_mm` (0–50 mm; horizontal text padding and vertical padding in auto height).
- **Lines** `rules`: `frame` (outer frame), `title` (line under the title), `header` (under column headings), `rows` (between body rows), `columns` (between columns), `totals` (above totals). Each: `{visible?: bool, pen?: 0..16, weight_mm?: 0.01..20, color?: [r,g,b]}`. If a line has no `pen`/`weight_mm`, the previous `border_pen`/`border_weight_mm` are used, then the standard line pen (`HEAVY` frame, `PROJECTION` under the title, `MEDIUM` under the header and above totals, `FINE` rows/columns). `visible: false` disables the line.
- **Totals**: `total_label` — a custom caption for the first empty spot of the totals row (by default the translatable `Total`).

Example:

```json
schedule {
  "name": "Room Areas",
  "appearance": {
    "heading": {"bold": true, "background": [230, 238, 250], "color": [20, 40, 80]},
    "cell": {"size": 2.2},
    "total": {"bold": true, "background": [245, 245, 245]},
    "heading_case": "upper",
    "wrap": true,
    "stripe": [248, 248, 248],
    "row_height_mm": 6,
    "cell_padding_mm": 1.5,
    "rules": {"frame": {"pen": 8}, "rows": {"visible": false}, "totals": {"weight_mm": 0.5}}
  }
}
```

### 7.3. Conditional formatting

`conditional`: an array of rules `{field, op, value, text_color?: [r,g,b], background?: [r,g,b], bold?}` (up to 32 rules). A rule is applied to cells of the specified displayed field if its value satisfies the comparison (operations as in filters: `equals`, `not-equals`, `greater`, `greater-or-equal`, `less`, `less-or-equal`, `contains`, `not-contains`, `begins-with`, `not-begins-with`, `ends-with`, `not-ends-with`, `has-value`, `has-no-value`). On multiple matches, later rules win; colors and boldness combine. Works on the sheet, in PDF and in the on-screen table, including the totals row. In the dialog there is a `Conditional Formatting…` button on the Formatting tab (rules of the selected field).

### 7.4. Named schedule styles

The project (`Model::schedule_styles`) stores named `ScheduleStyle`: `{appearance, conditional, fields: {field name: {alignment, heading_alignment, heading_orientation, width_mm, format, total_format}}}`.

- `schedule {name, save_style: "Style"}` saves the current schedule look (appearance, conditional formats and visual field formatting by name) under the name.
- `schedule {name, style: "Style"}` applies the style: replaces `appearance` and `conditional`, and for fields with matching names copies `alignment`, `heading_alignment`, `heading_orientation`, `width_mm`, `format`, `total_format` (other field properties — formula, heading, visibility, total, `varies` — are preserved).

### 7.5. Schedule Properties dialog

- **Formatting** tab (Revit-style): field list on the left, properties of the selected field on the right (`Heading`, `Heading orientation`, `Alignment`, `Heading alignment`, `Column width (mm)`, `Field formatting…`, `Hidden field`, `Calculation`, `Multiple values indication`). In `Field formatting…` — decimals/units/thousands/prefix/suffix; with totals enabled a separate format for totals can be set (`Separate format for totals`, `Cells`/`Totals` toggle). Below are `Copy formatting to all fields` (copies alignment/orientation/width to all fields, and the numeric format only to numeric ones), `Reset column widths`, the `Conditional Formatting…` section, and the common `Text Type`, `Border Line Weight`, `Border Width`, `Suppress zero`, `Total label`.
- **Appearance** tab: select/apply/save a named style, reset appearance; zone styles `Title`/`Heading`/`Cells`/`Totals` (font, size, bold/italic/underline, width factor, color, background, reset zone); `Table` (show/align title, heading case, vertical alignment, wrap, stripe, heights, padding); `Lines` (choose one of six lines: visible, pen, weight mm, color).
- Fixed window stretching: the vertical `ui.separator()` in a horizontal layout inside the scrollable body occupied the whole screen height; it was replaced with a line the height of the field list. The field list is limited to `max_height(280)`, paddings tightened.

### 7.6. Rendering

- `sheet.rs`: `Table` stores the effective styles of the four zones, widths, row heights (including wrap), padding, vertical alignment, stripe, zone fills/conditional fills, line rules; `table_of`/`table_size`/`table`/`draw_rule`/`draw_lines`/`wrap_text` are rewritten for layout and drawing. PDF gets the same through sheet rendering.
- `ui-egui/src/lib.rs`: the on-screen table applies zone styles (size/color/style/font), fixed column widths, row heights, zone/conditional fills, stripe, heading case, totals format (`total_format`) and `total_label`; hidden fields are already filtered by the core.
- CSV/XLSX/ODS export values as before (visual formatting and fills do not change data; `suppress_zero` keeps clearing zeros).

### 7.7. Acceptance criteria of iteration 2

| # | Action | Expectation |
| - | ------ | ----------- |
| 1 | `schedule` with `appearance.heading.bold=true`, `color`, `background`, `heading_case="upper"` | Headings on the sheet/in PDF are bold, in the required color, with fill, uppercase |
| 2 | `fields: [{name:"Area", width_mm: 30, alignment:"right"}]` | Area column 30 mm wide on paper, text right-aligned |
| 3 | `appearance: {row_height_mm: 8, wrap: true}` | Rows at least 8 mm high; text in fixed-width columns wraps by words |
| 4 | `appearance.rules.rows.visible=false`, `frame.pen=8` | No lines between rows, frame with pen 8 |
| 5 | `conditional: [{field:"Area", op:"greater", value:20, background:[255,0,0]}]` | Area cells > 20 are filled red on the sheet/screen |
| 6 | `save_style: "Std"`, then another `schedule` with `style: "Std"` | Appearance, conditional rules and format of same-named fields are copied |
| 7 | `fields: [{name:"Level", hidden:true}, …]` | The Level column is absent on the sheet/screen, but filters/sorting/formulas work |
| 8 | Schedule without the new fields | Full preservation of the previous look (sizes, lines, fonts) |
| 9 | Formatting tab in Schedule Properties | The window is compact, does not stretch to the full screen; the field list scrolls |

### 7.8. Out of scope of the current iteration

- Splitting a long table into several column blocks on a sheet, fitting the table scale to the sheet width, and hiding the schedule on sheets only.
- Subtotals inside grouped tables and blank rows/lines between groups (currently a group is one row with values and sums).
- Date/time formats (BIMCraft schedules have no date fields) and per-column unit selection (project units apply; `show_units` hides/shows units).
- Deleting/renaming named styles (saving and applying are available).

## 8. Clarifications on columns, tabs and lines (iteration 3)

Status: implemented. Remarks on working with the Formatting window and on the separation of settings are addressed.

### 8.1. Text Type is per column, not per table

- The field now has its own `text_type` (`Field::text_type`): the heading, cells and totals of **that column only** are set in it (on the sheet, in PDF and in the on-screen table). If the field has no `text_type`, the column inherits the schedule's common `text_type` (`Schedule::text_type`), which is set on the **Table** tab as `Default Text Type`.
- The Formatting tab no longer contains a global `Text Type`; in the right panel of the selected field there is `Text Type` with the value "Use schedule text type" and a list of the project text types.
- The answer to "where does the table take its Text Type settings from": text types are stored in the project (`Model::text_types`), the schedule takes them by name: common — `Schedule::text_type`, column — `Field.text_type`, and the zone styles (`appearance.title/heading/cell/total`) override font/size/style/color on top of the chosen type. In the UI, project text types are edited via Edit Type of a text/label (Text Type Properties) or the `text_type` command; there is currently no separate manager for text types in Annotation Settings — Annotation Settings contains line weights, line styles, fill patterns and halftone.

### 8.2. Borders (Border Line Pen / Border Width) are per column

- In Formatting, the selected field has `Border Line Pen` (0–16, "Use table lines" — no borders of its own) and `Border Width (mm)` (0.01–20 mm). They draw **the cell grid of that column only** on top of the table's common rules: the left and right vertical lines, horizontal lines above/below the heading, between rows and under totals — on the sheet, in PDF and in the on-screen table. Other columns stay on the table rules.
- The global `Border Line Pen` and `Border Width` moved from Formatting to the **Lines** tab and act as fallbacks for all lines without their own pen/width. The on-screen table now also draws lines (frame, lines under the heading, between rows, above totals and between columns) honoring pens/widths/colors and rule visibility, so a pen/width change is immediately visible on screen too.

### 8.3. Total Label — tooltip and effect

- `Total label` stays on the Formatting tab; hovering over the label shows a tooltip, and below the grid there is an explanation: the label fills the first empty cell of the totals row, and the totals row itself appears only when some field has `Calculation: Calculate totals` enabled (and the first column has no total of its own).
- The `Reset field` button on the Formatting tab replaces the former `Reset column widths` and fully resets the selected field to defaults (heading, text, format, alignments, orientation, width, Text Type, borders, hidden, total/calculation, `varies`), preserving the name, formula and result kind; the field's conditional formatting rules are deleted.

### 8.4. Heading Orientation: common and per column

- In `Appearance` (zone `Heading`) a common `Heading orientation` is added (`horizontal`/`vertical`, default horizontal). It applies to headings of all columns that have no orientation of their own.
- The field's `heading_orientation` became optional (`Option<HeadingOrientation>`): `None` follows the common Appearance setting, `Some(horizontal|vertical)` overrides it for a specific column (the column value wins). In Formatting the field has "Use schedule setting" + Horizontal/Vertical. Old projects with an explicit `heading_orientation` load unchanged.

### 8.5. Appearance / Table / Lines tabs

Instead of one overloaded Appearance tab there are three:

- **Appearance**: named schedule styles (save/apply), styles of the four text zones (Title / Heading / Cells / Totals: font, size, bold/italic/underline, width factor, color, background), the common `Heading orientation` (in the Heading zone), and at the bottom a `Reset Appearance` button (resets zone styles and the common heading orientation; does not touch Table/Lines settings).
- **Table**: the schedule `Default Text Type`, `Show title`, `Title alignment`, `Heading case`, `Vertical alignment`, `Wrap text`, `Row stripe`, `Title height (mm)`, `Heading height (mm)`, `Row height (mm)`, `Total height (mm)`, `Cell padding (mm)`, and at the bottom `Reset Table` (resets the listed settings and `text_type` to null).
- **Lines**: fallback `Border Line Pen` and `Border Width`, rule selection (Frame / Title / Header / Rows / Columns / Totals) with a short description under the selection and tooltips, `Visible`, `Pen` ("Use all-lines pen"), `Weight (mm)`, `Color`; for the Title rule — `Title border lines`: `Top line`, `Left line`, `Right line` (`rules.title_edges: {top?, left?, right?}`) that disable the top, left and right lines of the title frame (the bottom title line is controlled by the `Title`/`Visible` rule); at the bottom `Reset Lines` (resets all rules, title sides and fallback pen/width).
- The `Totals` rule is captioned with a tooltip and description: it is the horizontal line above the totals row, which appears only when some field has `Calculation: Calculate totals`.
- The `Reset zone` button is removed; resetting is done with the button at the bottom of the current tab.

### 8.6. Acceptance criteria of iteration 3

| # | Action | Expectation |
| - | ------ | ----------- |
| 1 | Select a field in Formatting and change its Text Type | Only that column's font changes (heading/cells/totals), the other columns keep their own/base type |
| 2 | Change Default Text Type on the Table tab | All columns without their own Text Type change |
| 3 | Set Border Line Pen / Border Width on a field | The cell grid of that column only changes pen/thickness on the sheet, in PDF and on screen |
| 4 | Set global Border Line Pen / Width on Lines | All lines without their own pen/width change, including the on-screen table |
| 5 | Hover over Total label | A tooltip shows where the label appears (totals row with Calculate totals), and an explanation is shown under the grid |
| 6 | Press Reset field in Formatting | The selected field is fully reset to defaults, its conditional rules are deleted |
| 7 | Choose Heading orientation = Vertical in Appearance → Heading | All headings without their own orientation are rotated; a column with Horizontal in Formatting stays horizontal |
| 8 | Open the Appearance / Table / Lines tabs | Settings are separated by meaning; each has its own reset button at the bottom |
| 9 | In Lines → Title uncheck Top/Left/Right | The title loses the top/left/right frame lines respectively; the line under the title remains per the Title rule |
| 10 | Select Lines → Totals | A description is shown that this is the line above totals and it is visible only with Calculate totals |
| 11 | Default settings (no new fields) | The look and behavior are the previous ones |

## 9. Appearance sub-tabs, orientations of all zones, prefixes and a stable window (iteration 4)

Status: implemented.

### 9.1. Tabs and dialog appearance

- Top tabs of Schedule Properties: **Fields, Filter, Sorting/Grouping, Formatting, Appearance** (5).
- Inside **Appearance** there are sub-tabs **Styles**, **Table**, **Lines** (side by side, in one row). The "Text Styles" caption is replaced by "Styles".
- The **Table** tab contains only table dimensions: `Title height (mm)`, `Heading height (mm)`, `Row height (mm)`, `Total height (mm)`, `Cell padding (mm)`.
- **Lines** — fallback `Border Line Pen`/`Border Width`, rule selection (Frame/Title/Header/Rows/Columns/Totals) with a description, `Visible`, `Pen`, `Weight (mm)`, `Color`; for `Title` — `Title border lines`: `Top line`, `Left line`, `Right line` (disable the top/left/right lines of the title frame; the line under the title stays with the `Title` rule).
- **Styles**: named styles, `Default Text Type`, zones `Title`/`Heading`/`Cells`/`Totals`; in each zone — `Orientation` (Horizontal/Vertical) and `Alignment` (Left/Center/Right), plus font, size, bold/italic/underline, width factor, color, background. Zone extras: Title — `Show title`; Heading — `Heading case`; Cells — `Vertical alignment`, `Wrap text`, `Row stripe`; Totals — a note that the style applies to the totals row (it appears only with `Calculation: Calculate totals`).
- At the bottom of each sub-tab there is its own reset button: `Reset Styles` (resets zone styles, Default Text Type, title visibility/alignment/case, vertical alignment, wrap, stripe, zone orientations/alignments), `Reset Table` (only the five dimensions/padding), `Reset Lines` (rules, title sides and fallback pen/width).
- The tab body height is fixed (560 px, scroll if needed). Switching top tabs, Appearance sub-tabs and Lines rules does not change the window height and does not shift its top edge.

### 9.2. Orientations and alignments

- `TextStyle` gained `alignment: Option<Alignment>` and `orientation: Option<HeadingOrientation>` for all four zones (Title, Heading, Cells, Totals). Vertical orientation rotates the text 90° counter-clockwise (read bottom-to-top): it works for the schedule title, column headings, cells, totals — on the sheet/in PDF and in the on-screen table (rotated text).
- `Field.alignment` became optional: `None` inherits `appearance.cell.alignment` (default Left); `Field.cell_orientation` (`None` inherits `appearance.cell.orientation`) was added for cells of a specific column; `Field.heading_orientation` (`None` inherits `appearance.heading.orientation`; the old `appearance.heading_orientation` is read as a fallback).
- Heading alignment: `Field.heading_alignment` → `appearance.heading.alignment` → cell alignment. Totals: `appearance.total.alignment`/`orientation` (when absent — cell orientation), `Column.total_alignment`/`total_orientation` are computed per column.
- In Formatting, the field gained a `Cell orientation` control (Use schedule setting / Horizontal / Vertical), and `Alignment` now also has "Use schedule setting".

### 9.3. Formatting: Field formatting, Prefix/Suffix, Multiple values, Units, Total label

- The `Field formatting…` button moved below `Multiple values indication` (after Prefix/Suffix). The collapsible panel is framed with a background and a `↳ Field Formatting for <field>` header arrow, and is visually tied to the button.
- `Prefix` and `Suffix` moved out of `FieldFormat` to the field level (`Field.prefix`, `Field.suffix`) and are shown in Formatting for any field, including text columns; they apply to all non-empty cells of the field (text, numbers, yes/no), including the totals row. The old `format.prefix`/`format.suffix` are still read and migrated into these affixes (for backward compatibility), and `total_format.prefix/suffix` are honored for totals.
- `Multiple values indication` is a drop-down (Use project settings / Display as `<varies>` / Display custom text) instead of radio buttons; choosing Custom text reveals a `Custom text` field. Tooltips are added and a note that the setting applies only in grouped schedules (Sorting/Grouping: Itemize every instance off) where values in a group differ.
- `Separate format for totals` inside the Field formatting panel: when enabled, the `Totals` target is selected immediately (Cells/Totals toggle), the totals format is initialized with the current cell format, and changes apply to the totals row at once; when `Calculate totals` is off, the hint "Set Calculation to Calculate totals…" is shown. If the totals format is cleared to empty, the checkbox is cleared.
- `Units`: a tooltip and explanation are added (Show units writes the unit in the cell and removes it from the heading; Hide units does the opposite, into the heading; Use project settings follows the view setting). The control is shown for Length/Area/Volume.
- `Total label` is shown in Formatting only when the table has a totals row (at least one field with `Calculation: Calculate totals`); the field has a tooltip and an explanation under the grid.
- `Reset field` fully resets the selected field (except name, formula and result kind) and deletes its conditional formatting rules; copy formatting also transfers cell_orientation, prefix/suffix.

### 9.4. Acceptance criteria of iteration 4

| # | Action | Expectation |
| - | ------ | ----------- |
| 1 | Open Appearance | Within one tab there are the Styles / Table / Lines sub-tabs; the "Styles" caption |
| 2 | In Styles select the Title/Heading/Cells/Totals zone | Each has Orientation and Alignment; on the sheet and screen the text rotates/aligns |
| 3 | Table | Only dimensions: Title/Heading/Row/Total heights and Cell padding |
| 4 | Formatting → Multiple values indication | Drop-down; a tooltip about grouped schedules; Custom text appears when Display custom text is chosen |
| 5 | Formatting → Prefix/Suffix | Available for text and numeric fields, affixes visible in cells, including totals |
| 6 | Formatting → Field formatting… | Button below Multiple values indication; panel framed with an arrow; Prefix/Suffix are absent inside it |
| 7 | Calculation = Calculate totals, then Separate format for totals | The toggle switches to Totals at once; the format change is visible in the totals row |
| 8 | Units → Show/Hide units | Tooltip; Hide units moves the unit to the heading, Show units returns it to the cells |
| 9 | Total label | Visible only when a totals row exists; a tooltip and explanation are present |
| 10 | Lines → Totals | Description: the line above the totals row, visible only with Calculate totals |
| 11 | Lines → Title, uncheck Top/Left/Right | The corresponding title frame lines disappear |
| 12 | Switching tabs/rules | The window top does not shift, the height is constant, the content scrolls |
| 13 | Reset Styles / Reset Table / Reset Lines | Reset only the settings of the current sub-tab |

## 10. Vertical alignments, Calculate middle, tooltips and Title without Visible (iteration 5)

Status: implemented.

### 10.1. Heading Alignment = Left

- The cause of the offset is fixed: for a vertical (rotated) heading the rotation center was computed from the text length (`text_w`) instead of the letter height. Now the horizontal position of a rotated heading is computed from the letter height (`text_height`), so `Left` stays left, `Center` centered, `Right` right — both on the sheet/in PDF and in the on-screen table.

### 10.2. Column and heading Vertical Alignment in Formatting

- The field gained `vertical_alignment` (column cells) and `heading_vertical_alignment` (column heading) with the values `Use schedule setting` / `Top` / `Middle` / `Bottom`.
- In Formatting, `Vertical alignment` and `Heading vertical alignment` combo boxes are added; inheritance: `Heading vertical` → Appearance Heading → Appearance Cells → old `Appearance.vertical_alignment` → Middle; `Cells vertical` → Appearance Cells → old `Appearance.vertical_alignment` → Middle. For totals — Appearance Totals → Cells → old value → Middle.
- Works on the sheet/in PDF and in the on-screen table (vertical placement of text in a fixed-height cell).

### 10.3. Calculation: Total and Middle

- `Calculation` gained the **Calculate middle** variant (`Field.middle: bool`): the totals row and grouped rows show the arithmetic mean of the field's numeric values. `Calculate totals` (`Field.total`) sums them. Both cannot be enabled at once (validation error); both are available only for numeric kinds (Number/Length/Area/Volume).
- If the schedule has only `Middle`, the default caption of the first empty spot of the totals row is `Middle`, otherwise `Total` (overridden by `total_label`). The totals/averages row appears when at least one field has `total` or `middle`; `Separate format for totals` is available for both variants; the `Total label` field is shown when such a row exists.
- In the `schedule` command the field accepts `middle?: bool`.

### 10.4. Suppress zero tooltip

- The `Suppress zero` checkbox in Formatting gained a tooltip: an empty cell instead of 0 for numeric fields with value 0 (e.g., a parameter without a value); it applies to the sheet, PDF, the on-screen table and CSV/XLSX export.

### 10.5. Vertical alignment in all Appearance → Styles zones

- `TextStyle` gained `vertical_alignment: Option<VerticalAlignment>` for the `Title`, `Heading`, `Cells`, `Totals` zones. In each zone tab in Styles a `Vertical alignment` combo box (Top/Middle/Bottom) is added. The old Vertical alignment control of the Cells zone on a separate row is removed (it is now common for the zone).

### 10.6. Lines → Title: no Visible, with Bottom line

- For the `Title` rule in Lines the `Visible` item is hidden. In the `Title border lines` block, `Bottom line` is added next to `Top line`; it controls the line under the heading (`rules.title.visible`), while `Top line`, `Left line`, `Right line` control the corresponding title frame lines (`rules.title_edges`). Pen/Weight/Color of the Title rule still configure the line under the title.

### 10.7. Acceptance criteria of iteration 5

| # | Action | Expectation |
| - | ------ | ----------- |
| 1 | Vertical column heading, Heading alignment = Left | Heading at the left edge of the column (not right) |
| 2 | Set Vertical alignment / Heading vertical alignment in Formatting | Cell/heading text aligns Top/Middle/Bottom on the sheet and screen |
| 3 | Calculation = Calculate middle | The totals row and groups show the average; the default caption is Middle; mutually exclusive with Total |
| 4 | Hover over Suppress zero | A tooltip is shown explaining what the option does |
| 5 | Appearance → Styles → any zone | Vertical alignment (Top/Middle/Bottom) is present |
| 6 | Lines → Title | No Visible; Title border lines has Top, Bottom, Left, Right; unchecking Bottom removes the line under the title |
| 7 | Regression | Without the new settings the look and behavior are the previous ones |

## 11. Line styles instead of Pen and a separate color (iteration 6)

Status: implemented.

### 11.1. Formatting → Border Line Style

- In Formatting, the field now has a **Border Line Style** drop-down (`Field.border_line_style`) instead of `Border Line Pen`: `Use table lines` (no borders of its own) or any project line style (`Model::line_styles`). The style defines pen, color and dash pattern (Dash, Dot, Hidden, Dash Dot, etc.).
- `Border Width (mm)` remains as an optional override of the on-paper thickness on top of the style's pen (or of the table rules if no style is set).
- The legacy fields `border_pen`/`FieldStyle.border_line_style` (for old projects and named styles) are kept and read; when a style is present it wins over `border_pen`. Copy formatting and named styles transfer `border_line_style`.

### 11.2. Appearance → Lines → Border Line Style and rule Line Style

- In Lines, instead of the fallback `Border Line Pen` there is **Border Line Style** (`Schedule.border_line_style`): `Standard rule pens` or a project line style; `Border Width` remains as the fallback width.
- Each rule (`Frame`, `Title`, `Header`, `Rows`, `Columns`, `Totals`) now has **Line Style** (`Rule.line_style`) instead of `Pen`: `Use all-lines style` (the fallback style) or a project line style. The separate `Color` choice is removed — color (and dash) come from the Line Style.
- The rule's `Weight (mm)` remains an optional thickness override.
- Priority for a rule: `Rule.line_style` → `Schedule.border_line_style` → legacy `Rule.pen`/`Schedule.border_pen`/the rule's standard pen; color: style → legacy `Rule.color` → INK. If `weight_mm` is set and a style exists, the line is drawn at the exact thickness with the style's color and dash (for complex patterns not reducible to a simple dash — solid).
- `Reset Lines` clears the rules, title sides and the fallback `border_line_style`, `border_pen`, `border_weight_mm`.
- `commands`: `schedule {..., border_line_style?, border_pen?...}`; the field accepts `border_line_style?`, the rule accepts `line_style?`. `schedule::check` validates that the line style name exists in the project.

### 11.3. Rendering

- Sheet/PDF: table lines and column-owned borders are drawn via `Drawing::styled` (full `LineStyle` support: pen by weights, color, simple and complex dash); with `weight_mm` — a `Prim::Line` of the required thickness with the style's color and (simple) dash pattern. Old `pen`/`color` without a style are drawn as before.
- On-screen table: rules and column borders use the color/pen/dash of the chosen `LineStyle` (simple dash patterns via `Shape::dashed_line_with_offset`, complex ones as a solid line); without a style the previous fallback applies.

### 11.4. Acceptance criteria of iteration 6

| # | Action | Expectation |
| - | ------ | ----------- |
| 1 | Formatting → Border Line Style, choose a style (e.g., red Dash) | Cell borders of the selected column on the sheet/PDF and screen are drawn in this color and dash |
| 2 | Appearance → Lines → Border Line Style, choose a style | All rules without their own Line Style are drawn with the chosen style |
| 3 | Lines → rule → Line Style, choose another style | Only this rule changes color/pen/dash |
| 4 | No Color choice in Lines | The line color is set only by Line Style |
| 5 | Weight (mm) > 0 with a style chosen | The thickness is overridden, the color/dash stay from the style |
| 6 | Old project with border_pen/rule.pen/color | Drawn as before |
| 7 | Reset Lines | Resets rules, title sides and fallback style/width |

### 11.5. Fix for column style overlapping table lines

- Previously table lines were drawn across the whole table width, and the column grid with its own style was drawn on top of them separately — so a column's red dash overlapped a black solid line. Now table lines are not drawn in the spans of columns that have their own `border_line_style` (or legacy `border_pen`/`border_weight_mm`): horizontal rules (`title`, `header`, `rows`, `totals`, bottom and top frame lines) are split into segments outside such columns, vertical borders are drawn once (column style, otherwise `columns`/frame), and the column draws its own grid in its own style. This applies both to the sheet/PDF (`sheet.rs`) and to the on-screen table (`lib.rs`). When there are no overridden columns the frame is still drawn as a closed rectangle, so the previous look is preserved.

## 12. Separate Text Types for a column's heading and cells

Status: implemented.

- `Field` gained `heading_text_type` (text type of the column heading) and `cell_text_type` (text type of the column cells and totals). Each of them, when absent, falls back to the old common `text_type`, then to the schedule's common `Default Text Type`. The old `text_type` is kept for backward compatibility.
- In `Formatting`, instead of one `Text Type` there are now two drop-downs: **Heading Text Type** and **Cells Text Type** (`Use schedule text type` or a project text type). On the first change of one of them, the old common `text_type` is moved to the second field so that the other half keeps its previous look, while the chosen field gets the new type.
- `Column` carries `heading_text_type`/`cell_text_type`; `sheet.rs` builds `heading_faces` from the heading type and `cell_faces`/`total_faces` from the cell type; the on-screen table (`lib.rs`) does the same. Appearance zone styles (`appearance.heading/cell/total`) are still applied on top of the chosen type.
- Copy formatting, named styles (`FieldStyle`) and the `schedule` command transfer/accept `heading_text_type?` and `cell_text_type?`; `schedule::check` validates the existence of all three names (`text_type`, `heading_text_type`, `cell_text_type`).
- Criterion: changing Heading Text Type changes only the heading font of the selected column, changing Cells Text Type only its cells and totals; on the sheet/PDF and in the on-screen table; without new fields the behavior is the previous one.

## 13. Separate Border Line Styles for heading and cells

Status: implemented.

- `Field` gained `heading_border_line_style` and `cell_border_line_style`; both, when absent, fall back to the old common `border_line_style` (legacy kept for old projects and named styles). `Column` carries the already resolved `heading_border_line_style`/`cell_border_line_style`.
- `schedule::check` validates the existence in `Model::line_styles` of all three names (`border_line_style`, `heading_border_line_style`, `cell_border_line_style`); `apply_style`/`field_styles` and copy formatting transfer the new fields; the `schedule` command accepts `heading_border_line_style?`/`cell_border_line_style?`.
- In `Formatting`, instead of one `Border Line Style` list there are two: **Heading Border Line Style** and **Cells Border Line Style** (`Use table lines` or a project style). On the first change of one of them, the old common `border_line_style` is moved to the second field so that the other half keeps its previous look.
- Rendering (sheet/PDF `sheet.rs` and on-screen table `lib.rs`): column heading lines (top, left/right in the heading zone, bottom under the heading) are drawn with the heading style, cell lines (left/right below the heading, the bottom under the heading as a shared border, between rows, the totals row and the bottom frame) with the cell style; on the shared line under the heading the heading style has priority, otherwise the cell style. Table rules (`frame`, `title`, `header`, `rows`, `totals`, `columns`) are not drawn in spans where the column has its own style/width/legacy pen, so there is no overlap. Legacy `border_pen`/`border_weight_mm` without a style still override both zones of the column.
- Criterion: changing Heading Border Line Style changes only the heading lines of the selected column, changing Cells Border Line Style only its cell lines (and totals); without new fields the behavior is the previous one (the old `border_line_style` applies to the whole column).

### 13.1. Additional rendering fixes

- On-screen schedule table (`ui-egui/src/lib.rs`): the Title zone heading now draws `appearance.title.background` — a background-colored band across the full width above the table, as on the sheet/PDF; previously the Title background was not drawn on screen.
- Sheet/PDF (`core/src/render.rs`, `draw_label`): underline (`TextType.underline`) is now also drawn for the built-in single-stroke font `BIMCraft Lettering` (the `LETTERING` branch previously drew only `d.text` and lost underlines from `Layout::drawn()`).

## 14. Field Formatting → Units → Show units for lengths

Status: implemented.

- Cause: in `shown_places` (`core/src/schedule.rs`) the `Kind::Length` branch ignored `show_units` (units were added only for Area/Volume via `with_unit`), and `heading_shown` added the unit to the heading only for Area/Volume. So for length fields (Width, Height, etc.) the `Show units` / `Hide units` choice in `Field formatting…` had no visible effect.
- Now for metric units (`mm`/`cm`/`m`) with `show_units = true` the unit name is appended to the length number (`900 mm`); for imperial units (`in`/`ft`/`ft-in`) the unit is already part of the number itself (`9.84'`, `9'-10 1/8"`). With `show_units = false` (Hide units) the heading of a metric length gets the unit in parentheses (`Width (mm)`), as before for Area/Volume (`Area (m²)`). This works on the sheet/PDF (`sheet.rs`), in the on-screen table (`lib.rs`) and in totals (wherever `FieldFormat.show_units` applies).

### 14.1. Show units in values from Project Units in schedules

- `Manage > Project Units` (key `UN`): for each quantity (Length, Area, Volume, etc.) the format button opens the **Format** dialog, which has a **Show units in values** checkbox (`FormatOptions.show_units`, saved in the project via the `units` command, field `format.show_units`), as well as **Unit symbol**, precision, zero suppression, etc.
- Schedules now honor this project setting: `schedule::units_shown` takes `display.options(quantity).show_units` for Length/Area/Volume, otherwise the default applies (the Show units in values user setting / sheet value). Priority order: `FieldFormat.show_units` (Show units / Hide units in Field formatting) → `Project Units → Format → Show units in values` → default value. The column heading gets the unit in parentheses when the cells do not show it (metric lengths — `(mm)` etc.).
- The tooltip in Field formatting is updated: "Use project settings follows Show units in values in Manage > Project Units for the quantity".

### 14.2. Disabling units in Project Units and unit symbol case in the table

- If Manage > Project Units → Format → **Show units in values** is unchecked, then for schedule fields with `Units = Use project settings` (`FieldFormat.show_units = None`) units are now hidden **everywhere**: both in cells and in the heading (previously the unit moved to the heading), on the sheet/PDF and on screen. An explicit `Hide units` (`Some(false)`) in Field formatting still keeps the unit in the heading, and an explicit `Show units` (`Some(true)`) shows it in the cells regardless of the project setting.
- The unit symbol in the heading no longer obeys `Heading case`: the heading is cased (As typed / Uppercase / Lowercase), and the unit is appended afterwards in the project's original form (`mm`, `m²`, `m³`), so `(mm)` is output instead of `(ММ)`.
- New core API: `schedule::UnitShow { Cells, Heading, Hidden }`, `schedule::unit_show(display, fallback, kind, format)`; `heading_shown(units, display, show, case, column)` applies the case to the heading itself and adds the unit only for `UnitShow::Heading`. Tooltips in Field formatting and the documentation (`schedules.md`, `quantities.md`) are updated.

### 15. Field formatting width, font/case in Appearance and Formatting, simplified on-screen table

1. **Field formatting no longer stretches the window to the full screen.** The cause was a long tooltip inside an `egui::Grid` with an infinite maximum cell width: the text did not wrap and widened the modal area. Now the Schedule Properties grids have a limited `max_col_width`, and the long unit tooltip is moved out of the grid into a wrapping `Label::wrap()`.
2. **Case and font in Appearance and Formatting:**
   - `TextStyle` (zones `title`, `heading`, `cell`, `total`) gained a `case: Option<TextCase>` field (`as-typed` / `upper` / `lower`). In Appearance → Styles each zone (Title, Heading, Cells, Totals) has a **Case** drop-down. The old `appearance.heading_case` field is read as a fallback for the Heading zone; `Appearance::zone_case(zone)` returns the effective case of the zone.
   - `Field`/`FieldStyle`/`Column` gained `heading_font`, `cell_font` (font family on top of the text type and zone font) and `heading_case`, `cell_case` (case of the field's heading/cells; with `None` the zone case from Appearance applies). In Formatting the field has **Heading font**, **Heading case**, **Cells font**, **Cells case**; at the top of the Formatting tab there is a **Title** section with **Font** and **Case**, changing the same `appearance.title.font`/`appearance.title.case`.
   - For headings/cells/totals the case is applied on the sheet in `sheet.rs`: headings via `heading_shown(c.heading_case)`, cell and totals text via `in_case` (non-numeric values only, so as not to change the unit symbols `mm`/`m²`), Title via `in_case` of the schedule name (the ready `title` is stored in the sheet table). `heading_font`/`cell_font` are passed to `zone_face` and override the text type/zone font.
   - `check`/`check_field_style` validate font names (1..MAX_TEXT without control characters); `field_styles`/`apply_style`/Copy formatting copy the new fields; the `schedule` command documentation is updated.
3. **The on-screen schedule table is simplified.** The schedule view tab/window shows a simple readable table: title, bold column headings, rows and totals, without fonts/colors/backgrounds/stripes/conditions/lines/widths/text rotations and case from the settings; selection/hover/context menu and row picking are preserved. All visual effects of Appearance, Formatting, conditional formatting and lines are displayed only on the sheet and in PDF. Values (units, decimals, prefix/suffix, suppress_zero) remain readable on screen as data.

### 15.1. Cell case also applies to the unit of measurement

- `cell_case` (and `total_case` for totals) in `sheet.rs` is now applied to the entire cell text after assembling prefix/suffix, value and unit, not only to non-numeric values. So `Uppercase` gives `900 MM`, `As typed` — as in the project, `Lowercase` — `900 mm`.
- Column headings still do not change the case of the unit symbol (it stays in the project case).

### 15.2. Cause of the non-working case for any parameters: the built-in font drew lowercase as uppercase

- Root cause: the built-in single-stroke font `BIMCraft Lettering` (`crates/core/src/font.rs`) converted all text to uppercase (`char::to_uppercase` in `font::strokes`), so with the standard schedule lettering (no text type / with this font) any case settings — `Heading case`, `Cells case`, the Title heading — had no visual effect: `Width`/`width`/`WIDTH` and `mm`/`MM` looked identically uppercase. This affected any field and any parameter, not just `Width`.
- Fixed in the font: own lowercase glyphs were added for Latin (a–z) and Cyrillic (а–я, ё, Ukrainian є, ґ, і, ї) on the same grid: x-height 8, ascenders up to 12, descenders down to -2/-3; `font::strokes` uses them for lowercase letters, and diacritics/tones and Vietnamese tones for lowercase are shifted by the x-height. `has`/`width` and the metrics (character width) did not change. Font tests and the documentation (`docs/areas/views-and-graphics.md`, `docs/areas/schedules.md`) are updated.
- `cell_case` (and `total_case` for totals) applies to the entire cell text: value, prefix/suffix and unit (`Uppercase` → `900 MM`, `As typed` → as in the project, `Lowercase` → `900 mm`). Column headings apply `heading_case` (field priority over `Appearance → Heading → Case`, then legacy `heading_case`), Title — `appearance.title.case`.

### 15.3. Readability of the built-in font's lowercase glyphs

- Fixed the lowercase letter shapes in `font.rs`: `d` got a tall right stem (no longer looks like `o`/`b`), `b` — a left stem and bowl, `e` — a top loop with a crossbar and an open lower right edge (no longer looks like `э`), `f` — a hook and crossbar, `l` — a bottom bend, `r` — a shoulder, `y` — connected diagonals with a descender, `k` — connected beam and leg. The Cyrillic `е`, `э` (mirrored, open to the left), `ъ` (with a top-left protrusion) and `к` were fixed similarly. All 33 Latin and 40 Cyrillic lowercase letters were checked by visual rendering and are distinguishable from each other.

### 15.4. Vertical Title: the outline/cell wraps the rotated text

- In `sheet.rs`, with `appearance.title.orientation = vertical` the title row height (`title_row`) is now computed from the rotated text length (`title_face.measure(title) + 2·pad_y`) and cannot be less than the explicitly set `title_height_mm`; the table width for the title is taken from the letter height (`title_face.text_height() + 2·pad_x`) rather than the line length. So the top/bottom/side frame lines and the line under the title (`rules.frame`, `rules.title`) automatically go around the vertical text, and it stays inside the title cell.
- Drawing of a vertical Title honors the Title zone `vertical_alignment` (Top/Middle/Bottom) along the row; horizontal alignment (`title_alignment`) places the rotated band across the width. `schedule_size`/`framing` use the updated `table_size`, so inserting the schedule on a sheet and its bounds also account for the increased title height.

### 16. Table font only via Text Type (no direct Font/Size/Bold/Italic/Underline/WidthFactor/TextColor)

- `TextStyle` (zones `title`, `heading`, `cell`, `total`) gained a `text_type: Option<String>` field — the name of a project text type; `None` means "Use schedule text type" (`Schedule::text_type`, then the built-in single-stroke). The direct `font`, `size`, `bold`, `italic`, `underline`, `width_factor`, `color` fields in `TextStyle`, as well as `Field.heading_font`/`Field.cell_font`/`FieldStyle.heading_font`/`FieldStyle.cell_font` are kept only for reading old files (`skip_serializing`, ignored); `Column` no longer has font override fields.
- `sheet.rs::zone_face` now takes font, size, bold/italic/underline, width factor and color **only** from the chosen `TextType` (or the built-in font if no type is set); only `background` (fill) is used from the zone. Text Type resolution chain: for the heading — field `heading_text_type`/legacy `text_type` → `appearance.heading.text_type` → `Schedule::text_type`; for cells — field `cell_text_type`/legacy `text_type` → `appearance.cell.text_type` → `Schedule::text_type`; for totals — `appearance.total.text_type` → field → `appearance.cell.text_type` → `Schedule::text_type`; for Title — `appearance.title.text_type` → `Schedule::text_type`.
- UI: in `Appearance → Styles` for the Title/Heading/Cells/Totals zone, instead of Font/Size/Bold/Italic/Underline/Width Factor/Color there is now a **Text Type** choice (Use schedule text type + project types); Orientation, Alignment, Vertical alignment, Case and Background remain. In the `Formatting` tab the Title section has **Text Type** and **Case** instead of Font; the Heading font/Cells font rows are removed, Heading Text Type / Cells Text Type and Heading case / Cells case remain. `Copy formatting` no longer copies legacy fonts.
- `schedule::check` validates the existence of `text_type` of `appearance` zones; validation of legacy font fields is removed. The `schedule` command documentation, `docs/areas/schedules.md` and the tooltips are updated. Conditional formatting (conditional color/bold/fill rules) remains a separate conditional effect.

### 16.1. Fix: the Formatting tab was not clickable from Appearance

- Cause: in `Schedule Properties` the top tabs were inside the outer `popup::body` ScrollArea, while the tab body was in a nested `ScrollArea` with a fixed height of 560; when switching/scrolling Appearance the outer scroll and the nested scroll could move/capture the tab row, so a click on Formatting did not reach the `selectable_label`.
- Fixed in `properties.rs::schedule_window`: the top tabs are moved out of the scrollable area and pinned above it; the scrollable body height is computed from `popup::body_room` (at most 560 and no more than the available window), and clicking a tab requests a repaint (`ctx.request_repaint()`) for software rendering. The body remains scrollable, the tab header is always clickable.

### 16.2. A click on a top Schedule Properties tab is not lost after changing Default Text Type

- Symptom: after setting `Default Text Type = 2.5` in Appearance, a click on the Formatting tab did not switch the tab.
- Cause: switching was done only on `Response::clicked()` (on release), and the click could be intercepted by an open ComboBox popup from Appearance / a layer after the model update; moreover, the tabs used auto IDs.
- Fix: the top tabs have explicit IDs (`push_id(("schedule-properties-tab", i))`), and switching triggers both on `clicked()` and on mouse button press inside the tab rectangle (`primary_pressed` + `interact_pos` in `rect`). When switching a tab in the same frame its content is replaced (the old ComboBox/popup is not drawn and does not keep intercepting clicks), and a repaint is requested.

### 16.3. Reset Styles resets only the current zone

- In `Schedule Properties → Appearance → Styles` the **Reset Styles** button used to clear all four zones (`title`, `heading`, `cell`, `total`), their legacy flags and `Default Text Type` (`text_type = null`, `wrap`, `stripe`, `title_visible`, etc.).
- Now it resets only the style of the selected zone tab (`Title` / `Heading` / `Cells` / `Totals`):
  - Title — `appearance.title`, `title_alignment`, `title_visible`;
  - Heading — `appearance.heading`, legacy `heading_case`, `heading_orientation`;
  - Cells — `appearance.cell`, legacy `vertical_alignment`, `wrap`, `stripe`;
  - Totals — `appearance.total`.
  The other zones and `Default Text Type` are not changed. The button tooltip and `docs/areas/schedules.md` are updated.

### 16.4. Frame: 4 side checkboxes instead of one Visible

- `Rules` gained `frame_edges: FrameEdges { top?, right?, bottom?, left? }` (empty by default; `None` follows `rules.frame.visible`, so old projects with `frame.visible = false` still hide the whole frame). `Rules::is_empty` accounts for `frame_edges`.
- `sheet.rs` draws each of the four frame sides separately: `frame_edges.top/right/bottom/left` (fallback to `frame.visible`), keeping the previous `title_edges` for the top/left/right part of the title and skipping spans occupied by column-owned borders; when all sides are enabled and there are no column overrides, a single closed outline is still drawn.
- In `Schedule Properties → Appearance → Lines` for the **Frame** rule the common `Visible` checkbox is removed; below, 4 checkboxes **Top line / Bottom line / Left line / Right line** are shown (like Title border lines), writing `appearance.rules.frame_edges.*`. `Reset Lines` resets them too. Tooltips, the `schedule` command description, `docs/areas/schedules.md` and translations are updated.

### 16.5. Case for the Total row and moving Totals formatting to Appearance → Styles → Totals

- **The Totals zone Case now also applies to the word `Total` / custom `Total label`**: in `sheet.rs` the totals row caption after substitution (`total_label` or the language word) goes through `schedule::in_case` with `total_case` (from `Appearance → Totals → Case`, then cells/Total zone); previously Case applied only to values in totals cells, and the word `Total` was inserted afterwards and not changed.
- **Totals formatting moved from Formatting to Appearance → Styles → Totals**:
  - `Separate format for totals`, the Cells/Totals toggle and the Calculation tooltip are removed from the `Field formatting…` panel in the Formatting tab; the panel now edits only the cell format (`Field.format`) via the shared helper `format_controls`.
  - The `Total label` field and its tooltip are removed from the Formatting tab (only `Suppress zero` remains).
  - In `Appearance → Styles → Totals` a "Totals formatting" block is added: the `Total label` field, `Field` selection among fields with `total`/`middle`, `Separate format for totals` (`Field.total_format`) and a Decimal places / Units / Thousands separator editor for the selected field; changes go into the payload together with `fields`/`total_label`. When there are no fields with totals, a hint is shown that the totals row appears with Calculation `Calculate totals`/`Calculate middle`.
  - `docs/areas/schedules.md` and translations are updated; the duplicated UI of cell and totals format is moved into `format_controls(...)`.
