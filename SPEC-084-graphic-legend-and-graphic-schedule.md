# SPEC-084. Graphic Legend in Drafting View and Graphic Schedule in Project Browser

- **Number:** SPEC-084
- **Date:** 2026-12-15
- **Status:** implemented in `BIMCraft-084`; changes committed and pushed to a new PR [#872](https://github.com/IPedrax/BIMCraft/pull/872) (branch `tz-084-graphic-legend-schedule`, based on open PR [#789](https://github.com/IPedrax/BIMCraft/pull/789)). Tests were not run locally (project rule); translation catalogs were updated (`bimcraft-i18n update`) and `cargo i18n check` passes.
- **Basis:** issue [#819](https://github.com/IPedrax/BIMCraft/issues/819) — request for graphic representation of doors/windows
- **Dependency:** PR [#789](https://github.com/IPedrax/BIMCraft/pull/789) (Drafting View, `drafting_view`, `place`, `duplicate_view`, `replace_view`, Reference Callout, tables in drafting views; SPEC-076)

## 0. Summary (current state)

1. **Graphic Legend** — the front elevation of a **single** door or window in a **Drafting View**, not a table: a separate `Element::GraphicLegend` with real view millimetres, a `title_font` field and an optional `title` caption. Command **Annotate → Text → Graphic Legend**; in the Options Bar there are narrow Category (Door/Window) and Type drop-downs. By default the category's family type is chosen (`Single Door` / `Fixed Window`) with the frame, leaf and handles drawn, rather than a project type rectangle. The placed legend's type is changed in Properties via the **Type Selector** (drop-down of door and window types, Door/Window sections). The caption is the **Identity Data → Title** parameter in Properties (`modify` command), where parameters can be inserted in `{}` (`{FamilyName}`, `{FamilyType}`, `{Width}`, `{Height}`, `{Frame}`, etc.); hovering the Title field shows a tooltip listing every available token and its value. The caption font is changed in Properties in **Graphics → Font**. There is no separate Graphic Legend edit button/dialog.
2. **Graphic Schedule** — a schedule of door/window types with an elevation column, created **in the Project Browser** as a schedule view (`Element::Schedule` with `graphic: Option<table::GraphicSchedule>`), not placed directly on a sheet. **View → Schedules → Graphic Schedule…** immediately creates the default schedule (category Door, name/title "Door Graphic Schedule", columns Graphic/Type/Width/Height), opens its tab and shows no settings dialog. In the Project Browser it lives in the **Graphic Schedules** group (Schedules/Quantities) and is dragged onto a sheet like a normal schedule (Viewport), with the same corner snapping; it is also available through `place` and Place View. Deleting a sheet removes only the Viewport; deleting the schedule removes its Viewports.
3. **Editing Graphic Schedule:** the **Edit Graphic Schedule…** button is only in Properties (on the schedule tab, a selected Viewport or a legacy table), not in the table view. Clicking an empty spot in the Graphic Schedule view or its name in the Project Browser switches Properties to that Graphic Schedule. Double-clicking a Graphic Schedule on a sheet or in the Project Browser opens its editor. The editor uses drop-downs (Category, column type) and checkboxes (Types); **Graphic heading** and **Title** each have their own wide row of the same width; every column (graphic, existing and added) has **Heading** (custom `Column.label`) and **Width**; **Row Height** really changes the height of all data rows, including rows with elevations (10, 20 mm, etc.).
4. **Snapping when dragging on a sheet:** any table (`Element::Table`) and placed schedule (Viewport with `Element::Schedule`, including Graphic Schedule) dragged on a sheet snaps by its corners to title-block line ends/corners and to the corners of other tables and schedules — as when dragging a schedule from the Project Browser; the snapped corner is marked and `move` uses the snapped delta.
5. **Shared `TypeGraphic` rendering** builds an elevation from the family's forms (Front/Back + Medium visibility, silhouette/crease edges > 20° without triangulation diagonals, handles and details included); a project type without a family uses a clear-opening rectangle; on failure it falls back to the rectangle.
6. **Additional (ported from PR #847):** if every hardware wgpu adapter is reachable only through OpenGL (`Backend::Gl`), the processor renderer is chosen for the interface, because the OpenGL backend draws menu/panel glyphs wrongly.
7. **Format:** `FORMAT` raised to 23; `TableKind::GraphicSchedule` (serde `"graphicschedule"`, alias `"graphiclelegend"` for files from the previous build) remains an internal table kind for drawing/legacy tables, while new Graphic Schedules are created as `Element::Schedule` with `graphic`; new element `category: "graphiclegend"`. Migration 22→23 is empty.

## 1. Task and iteration history

**Original request (issue #819).** A graphic representation of doors/windows is needed: an image of a type's front elevation.

1. Initially the scheme was understood as a table of types with a graphic column in a Drafting View (following a table/schedule).
2. The customer clarified: **Graphic Legend is the front-elevation drawing of just one door/window, not a table**. A table of types with elevations is a **Graphic Schedule**; it is not in a Drafting View but under **View → Schedules** and in the Project Browser, from where it is dragged onto a sheet (like a schedule).
3. Graphic Legend requirements:
   - it must be changeable after placement; final decision — no separate button/dialog: the type is changed by the **Type Selector** drop-down in Properties, and the caption became the **Title** parameter in Properties;
   - front-elevation details must be visible (handles/frame): by default a family type with forms is chosen, not a project rectangle;
   - the Category/Type drop-downs in the Options Bar must not stretch to full width and reach over the right panel — width exactly according to the widest name;
   - the Title can insert door/window parameters in `{}` (`{FamilyName}`, `{FamilyType}` and other family/type parameters); hovering the Title field shows a tooltip with all available parameters;
   - the Title font can be changed.
4. Graphic Schedule requirements:
   - it must not be created directly on a sheet, but first in the **Project Browser**; then dragged from there onto a sheet like tables/schedules; snapping must work like theirs;
   - it must not be placed in a Drafting View / other views: it goes onto a sheet through a Viewport/`place`;
   - no settings window must appear on creation — the schedule is created immediately with defaults;
   - Properties must have an **Edit Graphic Schedule…** button, but the schedule tab table must not have it;
   - clicking an empty spot of Graphic Schedule or its name in the Project Browser must switch Properties to the selected Graphic Schedule;
   - double-clicking a Graphic Schedule must open its editing (on a sheet and in the Project Browser);
   - the editor should replace as many fields as possible with drop-downs/checkboxes; text remains for Title, Graphic heading and column Headings;
   - the **Graphic heading** field must be a separate row and as wide as Title;
   - **Heading** must be editable for all columns (graphic, existing and added), not only Graphic;
   - every column (existing and added) must have an editable **width**, not only the first one;
   - **Row Height** must really change row heights, including rows with elevations (10, 20 mm, etc.);
   - dragging any table and Graphic Schedule on a sheet must snap by corners the same way as dragging from the Project Browser.
5. Additionally: menu font problems — port the solution from commit `b66f1934` of PR #847 (processor renderer when the card is reachable only through OpenGL).
6. Keep this SPEC current with the actual implementation.

**Result.** The project has two tools on the shared type elevation renderer: **Graphic Legend** — one door/window elevation in a Drafting View with Type Selector, Title tokens/tooltip and font selection; **Graphic Schedule** — a schedule view in the Project Browser (no-dialog creation, browser drag/snap onto a sheet, Edit only in Properties, double-click, editor with lists/checkboxes, Heading and width on every column, working Row Height).

## 2. State on `BIMCraft-084`

| Item | Current state |
|---|---|
| `Element::Table` (`table.rs`) | Tables/legends/notes: `TableKind::{Table, Legend, Notes, GraphicSchedule}`; `TableKind::GraphicSchedule` is an internal table kind for drawing/legacy tables |
| `Element::Schedule` (`model.rs`) | Schedules; field `graphic: Option<table::GraphicSchedule>` makes a schedule a Graphic Schedule (door/window + types, columns, style, title, width, merges); `Schedule::is_graphic()` |
| `Element::GraphicLegend` | Annotation element: `view: Guid` (Drafting View), `at: P2` (middle of the opening bottom / family origin), `of` (door/window), `family?`, `type`, `title?` (template with `{...}`), `title_font?` |
| `Column` (`table.rs`) | `heading`, `label` (custom Heading for a Graphic Schedule column), `width`, `align` |
| `TypeGraphic` | Vector elevation: `bounds: [xmin,zmin,xmax,zmax]`, `lines: Vec<Vec<P2>>`; shared by Legend and Schedule |
| `Family::pieces` + `Visibility` | Source of family forms; filter `along(FrontBack, Medium, false)`; silhouette/crease edges > 20°; no triangulation diagonals; handles/hardware included |
| `Model::types.door/window` | Project types without a family: elevation is a `Width × Height` rectangle |
| Drafting View (#789) | `Element::DraftingView`; `drafting_at`/`drafting_extent`/`drafting_fit`; `place`, `duplicate_view`, `replace_view`, Reference Callout; tables/legends/notes in drafting views; `drafting_extent` for tables includes the full rectangle (`table::size × view.scale`) |
| Sheet and Project Browser | `Element::Sheet`; Schedules/Quantities → **Graphic Schedules** group; Graphic Schedule rows are `view_leaf` with `DragSchedule::Schedule(id)` (drag/snap like schedules); `place` creates `Element::Viewport` |
| Commands | `graphic_legend` (one element), `graphic_schedule` (creates/edits a schedule view in the Project Browser without `sheet`/`at`); placing on a sheet via `place`; `table`/`legend`/`note_block` unchanged |
| UI | Annotate → Text: Text, TextTable, Legend, Graphic Legend, Note Block; View → Schedules: Schedule/Quantities…, Graphic Schedule…, Material Takeoff…, built-in/project/graphic schedules; Properties: Edit Graphic Schedule… (Properties only), Graphic Legend Type Selector/Title/Font; double-click and clicks selecting the schedule; `paper.rs` snap for tables/schedules on a sheet |
| Icon | `Icon::GraphicLegend` (16/32 px SVG + outline geometry) |
| Format | `FORMAT 23`; `TableKind::GraphicSchedule` serde `"graphicschedule"` with alias `"graphiclelegend"`; `Schedule.graphic` and `GraphicLegend.title_font` have serde defaults |
| Renderer | `software::choose` chooses `Renderer::Processor` when every hardware adapter is `Backend::Gl` (port of commit `b66f1934`, PR #847) |
| Branches/PR | branch `tz-084-graphic-legend-schedule`, new PR [#872](https://github.com/IPedrax/BIMCraft/pull/872) (includes open PR #789 commits as its base); PR #789 was not changed |

## 3. Goals and requirements (all iterations)

1. **Graphic Legend — one door/window.** The front elevation of a single door or window type in a Drafting View in real view millimetres; not a table, with no table columns/rows/headers.
2. **Elevation details.** Handles and other family-form details are visible in Graphic Legend; by default the category's family type is chosen (`Single Door` / `Fixed Window`), while project types remain selectable and are drawn as rectangles.
3. **Graphic Legend editing in UI.** The Type Selector in Properties for a selected Graphic Legend is a drop-down of door and window types (Door/Window sections); picking one changes category and type via `graphic_legend {id, category, type}`, keeping `title`. The caption is the **Identity Data → Title** parameter (`modify {"ids":[id], "title": ...}`). There is no **Edit Graphic Legend…** button and no separate dialog.
4. **Narrow Options Bar choices.** The Category/Type drop-downs of the Graphic Legend tool are exactly as wide as their widest name (current/options) + arrow allowance; they do not stretch to `available_width` or overlap the right panel.
5. **Graphic Legend — Title substitutions.** Title can insert door/window parameters in `{}`: `{FamilyName}`, `{FamilyType}`, `{Category}`, `{Width}`, `{Height}`, `{Sill}`, `{Operation}` and family parameters (`{Frame}`, `{Leaf}`, materials, etc.); matching ignores case, spaces and `_`, unknown tokens stay as written. Hovering the Title field shows a tooltip with every token and its value.
6. **Graphic Legend — Title font.** Properties has a **Graphics → Font** row (drop-down of `text::families()`); the value is stored in `title_font` (empty = BIMCraft Lettering) and applied when drawing the caption.
7. **Graphic Schedule — created in the Project Browser.** `graphic_schedule` without `id` creates `Element::Schedule` with `graphic` in the browser, not on a sheet; `sheet`/`view`/`at` are refused. **View → Schedules → Graphic Schedule…** creates the default schedule (category Door, name/title "Door Graphic Schedule", columns Graphic/Type/Width/Height), opens its tab and shows no settings dialog.
8. **Graphic Schedule — dragging to a sheet and browser snapping.** In the Project Browser the schedule is in the **Graphic Schedules** group (Schedules/Quantities), dragged onto a sheet like a normal schedule (Viewport) with the same corner snapping to the frame and other schedules/tables; available in Place View and Ribbon Schedules. Deleting a sheet removes the Viewport but keeps the schedule in the browser; deleting a schedule removes its Viewports.
9. **Graphic Schedule — Edit button in Properties only.** **Edit Graphic Schedule…** is shown in Properties (on the schedule tab, a selected sheet Viewport and a legacy table), but not in the schedule tab table.
10. **Selecting Graphic Schedule by clicking.** Clicking an empty spot in the Graphic Schedule tab or the Graphic Schedule name in the Project Browser switches Properties to that Graphic Schedule (showing its Properties and Edit button).
11. **Double-clicking Graphic Schedule.** Opens the schedule editor on a sheet and in the Project Browser.
12. **Graphic Schedule editor.** Category is a Door/Window drop-down; Types are checkboxes (All types or chosen types); data columns use drop-downs with Add column / Remove; **every** column (graphic, existing, added) has **Heading** (custom `Column.label`; for the graphic column — Graphic heading) and **Width** (`DragValue`, 0 = auto). **Title** and **Graphic heading** each have their own row with the same wide field (360 px). **Row Height** really changes the height of all data rows including rows with elevations (10, 20 mm, etc.).
13. **Snapping when dragging tables and Graphic Schedule on a sheet.** Any table (`Element::Table`) and placed schedule (Viewport `Element::Schedule`, including Graphic Schedule) dragged on a sheet snaps by its corners to title-block line ends/corners and to the corners of other tables/schedules within `SNAP` pixels; the snapped corner is drawn and `move` uses the snapped delta; with Snap disabled movement stays rounded as before.
14. **Menu fonts / OpenGL-only.** If every hardware wgpu adapter is reachable only through OpenGL, the interface uses the processor renderer (`Renderer::Processor`) because the OpenGL backend draws menu/panel glyphs wrongly; an explicit user choice/`BIMCRAFT_RENDERER` keeps priority.
15. **Compatibility and quality.** Existing `table`/`legend`/`note_block`, `schedule`, CSV/XLSX and the rest of the UI are unchanged; shared `TypeGraphic`/`fit_graphic`; Drafting View integration from #789; `FORMAT 23`; i18n markers and documentation.

## 4. Non-goals

- Do not place Graphic Legend directly on a sheet/plan/section/elevation: Drafting View only; it reaches a sheet through the drafting view with `place`.
- Do not create Graphic Schedule directly on a sheet and do not place it in a Drafting View, plan, section, elevation or 3D view: it is created as a schedule view in the Project Browser and reaches a sheet by dragging/`place` (Viewport).
- Do not show plan/3D/section or multiple views of one door in Graphic Legend: front elevation only in v1.
- Do not support Graphic Schedule for categories other than `door`/`window`; no manual type image upload.
- Do not change `legend` (placeholder sample), `table`, `note_block`, `schedule` (schedules/quantities).
- No hidden-line removal in v1: all silhouette/crease edges are drawn.
- Do not change Drafting View rules beyond what is needed (tables/legends/Graphic Legend, full table extent).

## 5. Key decisions

### 5.1. Two objects, two places

| Object | Model | Where it lives | How it is created in UI | How it is edited |
|---|---|---|---|---|
| **Graphic Legend** | `Element::GraphicLegend` (`category: "graphiclegend"`) | Drafting View | Annotate → Text → **Graphic Legend**, then click in the Drafting View; Options Bar: Category/Type | Properties: Type Selector (door/window types, Door/Window sections) changes category/type; Identity Data → Title (`{}` tokens and tooltip) and Graphics → Font (`title_font`) are changed via `modify`; no button/dialog |
| **Graphic Schedule** | `Element::Schedule` with `graphic: Some(GraphicSchedule)`, `of: "door"\|"window"` | Project Browser (schedule view); on a sheet through a Viewport | View → Schedules → **Graphic Schedule…** (immediately, no dialog, creates a schedule view and opens its tab) | Properties → **Edit Graphic Schedule…** (Properties only, not in the tab table); clicking an empty spot/browser name switches Properties; double-click on a sheet/in the browser opens the editor |

- Graphic Legend is an `Element::GraphicLegend` annotation: `view` (Drafting View), `at` (middle of the opening bottom, family origin in the elevation), `of` (`door`/`window`; the JSON field is `of` because `category` is the element tag), `family?`, `type`, `title?` (template with `{...}`), `title_font?`.
- Graphic Schedule is a schedule view: `Element::Schedule { name, of: door|window, graphic: Some(GraphicSchedule { category, types, columns, style, title, width, merges }), .. }`; `schedule::check` validates `graphic` via `table::check_graphic_schedule`; `Model::check` requires a unique view name. It is drawn by `sheet::framing`/`view_into` through `GraphicSchedule::table()` (`TableKind::GraphicSchedule`) and `table::draw_at`; on a sheet it is placed by `place` as a Viewport (`DragSchedule::Schedule`), snapping is shared with schedules (`paper::schedule_target`/`snap_drag`). `Element::Table { kind: GraphicSchedule }` remains a legacy table for old files (host — Sheet).
- `graphic_schedule` creates/edits `Element::Schedule` with `graphic` and refuses `sheet`/`view`/`at` (placement via `place {sheet, view}`); `graphic_legend` requires a Drafting View `view` and refuses `sheet`.

### 5.2. Graphic Legend: model, command, caption, font

```rust
pub struct GraphicLegend {
    pub view: Guid,
    pub at: P2,
    #[serde(rename = "of")]
    pub category: String, // door | window
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub family: Option<String>, // None — a project type
    #[serde(rename = "type")]
    pub type_name: String,
    #[serde(default, skip_serializing_if = "String::is_empty")]
    pub title: String,
    #[serde(default, skip_serializing_if = "String::is_empty")]
    pub title_font: String, // empty = BIMCraft Lettering
}
```

Command `graphic_legend`:

```json
graphic_legend {"view": "Drafting 1", "at": [100, 200], "category": "door", "type": "900 x 2100", "title": "D-1 {FamilyType}", "title_font": "IBM Plex Sans"}
```

- `id` edits an existing legend: changes `at`, `category`, `type`, `title`, `title_font`, `view` (another Drafting View), keeping the type when it is not given and the category did not change.
- `category` is required for a new legend; normalized (`doors`→`door`); `door`/`window` only, otherwise an error.
- `type` is a type name or `Family: Type` when names repeat (as in `select_opening_types`); when omitted it uses `default_graphic_legend_type`: first `Model::default_family` of the category (`Single Door`, `Fixed Window` — the family type with handles/details), else the first family type, else the first available type. For a project type `family: None`.
- Reply: `{id, kind: "graphiclegend", view, category, family, type, at, title, title_font, bounds}`; `bounds: [[xmin,zmin],[xmax,zmax]]` in view coordinates.
- Rendering: `TypeGraphic` in real view millimetres, point `P2(p.x + at.x, p.y + at.y)`; lines `Pen::MEDIUM`; `at` is the middle of the opening bottom (family origin x=0,z=0), so `Single Door 900×2100` gives bounds `at + [-450,0,450,2100]`.
- Caption `title`: when non-empty, centred below the elevation at paper size 2.5 mm with the view annotation scale (`d.px(2.5*DENSITY)`), offset `1.6 * 2.5 * scale_of(view)` view mm; the text is expanded by tokens first.
- `drafting_extent` includes `graphic_legend_bounds` (lo/hi), `drafting_at`/`drafting` draw the lines and caption; `element_json` adds `kind: "graphiclegend"` and `bounds`.
- **Title substitutions:** `table::graphic_legend_parameter_tokens(m, g)` returns an ordered list of `(name, value)` in project units: `FamilyName` (family name, empty for a project type), `FamilyType` (type name), `Category` (Door/Window), `Width`, `Height`, `Sill`, `Operation`, then the family's parameters from `Family::values_in` (`Frame`, `Leaf`, materials, etc., plus computed values such as Opening Area). `table::graphic_legend_title(m, g)` replaces `{token}` (case-, space- and `_`-insensitive; an unknown token stays `{...}`), and `draw_graphic_legend` draws the expanded text. In Properties the Title field (`field_tip`) has a tooltip "Parameters you can insert in braces {}:" with lines `{Name} = value`.
- **Title font:** `GraphicLegend.title_font` (serde default, empty = `BIMCraft Lettering`); `rows("graphiclegend")` has `Graphics → Font` (`Kind::Font`, drop-down of `bimcraft_core::text::families()`, saved via `modify`/`graphic_legend {title_font}`). `draw_graphic_legend` lays out the expanded Title with `text::TextType { font, size: 2.5, ..Default::default() }`, `text::layout` and `render::lettering`, centred below the elevation.
- Properties editing: for a selected Graphic Legend the Type Selector is active and lists both categories in Door/Window sections; picking an item calls `graphic_legend {id, category, type}` for each selected legend (skipped if already that type), keeping `title`/`title_font`. `rows("graphiclegend")`: `Identity Data → Title` (Text, via `modify`, with tooltip), `Graphics → Font` (`title_font`), `Identity Data → Category` (Shown, `of`), `Other → Location` (Point, `at`). There is no Edit Graphic Legend… button, no `GraphicLegendEdit` dialog and no legend double-click editor.
- Options Bar defaults: category `door`, type `default_graphic_legend_type` (family `Single Door`), so the first click places a door with frame/handles, not a project-type rectangle.

### 5.3. Graphic Schedule: model, command, browser, editor

```rust
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct GraphicSchedule {
    #[serde(rename = "of")] pub category: String, // door/window
    #[serde(default)] pub types: Vec<String>,
    pub columns: Vec<Column>, // graphic + data; Column { heading, label, width, align }
    #[serde(default)] pub style: TableStyle,
    #[serde(default)] pub title: String,
    #[serde(default)] pub width: f64,
    #[serde(default)] pub merges: Vec<Merge>,
}
// Element::Schedule { name, of, ..., #[serde(default)] graphic: Option<GraphicSchedule> }
pub enum TableKind { Table, Legend, Notes, #[serde(alias = "graphiclelegend")] GraphicSchedule }
// TableKind::GraphicSchedule — internal kind for drawing/placement and legacy tables
```

- `graphic_schedule` creates/edits a Graphic Schedule: `{id?, name?, category?, types?, columns?, graphic_heading?, graphic_width?, title?, width?, style?, merges?}`. Without `id` it creates `Element::Schedule` with `graphic` in the Project Browser (default name/title "Door Graphic Schedule" / "Window Graphic Schedule"); `sheet`, `view`, `at` are refused with a message about the Project Browser and `place`. With `id` it edits an existing `Element::Schedule` with `graphic` (and supports legacy `Element::Table { kind: GraphicSchedule }`).
- `types` is empty (all types of the category) or a list of names/`Family: Type`; `columns` are the data columns after the graphic one (`Type`, `Family`, `Width`, `Height`, `Sill`, `Operation`; default `Type`, `Width`, `Height`); each column accepts `{heading, label?, width?, align?}`.
- Graphic column `columns[0]`: default heading is localized "Graphic" (`graphic_heading`, free text), width 32 mm (`graphic_width`: 0 = 32 mm default, otherwise 8…500 mm).
- `Table::shown` for `GraphicSchedule` builds rows and `graphics` from the model on every draw/`refresh_table`; the columns are drop-down values; row data: type, family (empty for a project type), width/height/sill in project units, operation in the project's language; `Count` is not included.
- **Width of every column:** `Column.width > 0` (for the graphic column — `graphic_width`) is used as given; 0 means automatic width by content. The editor has a Width field for the graphic column and for every data column (existing and added).
- **Heading of every column:** `Column` has `label` (serde default): when non-empty, `shown` uses it as the data column Heading instead of the localized canonical `heading`; row data still follow `heading`. The graphic column's Heading is `graphic_heading` (`columns[0].heading`). The editor has a Heading field for every column; changing a column's type clears its custom `label`.
- `table::check_graphic_schedule` (for `Schedule.graphic`) and `table::check` (for legacy `TableKind::GraphicSchedule`) require `graphic == Some(Elevation)`, category door/window, non-empty columns (first is the graphic one, the rest from `GRAPHIC_SCHEDULE_COLUMNS`), graphic column width 0 or 8…500, heading/label length within `MAX_TEXT`, and no items; errors name "graphic schedule" and list allowed columns. A legacy table additionally requires an `Element::Sheet` host.
- **Row Height:** in `table::row_heights`, Graphic Schedule data rows use exactly `style.row_height` when > 0 (minimum 4 mm), even when a row contains an elevation (`fit_graphic` fits the elevation into that height); when `row_height == 0` the height is automatic and at least `GRAPHIC_HEIGHT = 40` mm. Values 10 and 20 mm therefore really change rows with components.
- **Project Browser and sheet:** `graphic_schedules()` (UI) returns ids/names of `Element::Schedule` with `graphic`; `browser::schedules_node` lists them in the **Graphic Schedules** group; `view_leaf` gives `DragSchedule::Schedule(id)` (like a normal schedule), so dragging onto a sheet, `paper::schedule_size`/`schedule_target` (snapping to frame corners/ends and other schedules/tables), `drop_schedule` → `place`, Place View and the Ribbon Schedules list all work the same. `place` creates `Element::Viewport { view: id(schedule), at }`; `sheet::framing` computes size from `table::size` × `DENSITY`; `sheet::view_into` draws with `table::draw_at(d, m, &g.table(), (ox, oy))`. `delete` removes the viewport when the schedule is deleted (`Viewport.view`) and keeps the schedule when the sheet is deleted.
- **Snapping when dragging on a sheet:** in `paper.rs`, a single dragged table (`Element::Table`) or schedule (Viewport with `Element::Schedule`, including Graphic Schedule) computes `element_corners` (4 paper-mm corners: for Table from `t.at` and `table::size`, for Viewport from `sheet::corners`), then `snap_drag` finds the nearest corner within `SNAP / scale` to `sheet::title_corners` and `placed_sheet_corners` (corners of all other tables and placed schedules on the sheet, excluding the dragged one). The shift is applied to the preview (frame + square at the snapped corner) and to `move {"by": […]}`; with Snap off the delta is simply rounded. `schedule_target` (dragging from the browser) uses the same `placed_sheet_corners`, so tables also serve as snap targets.
- UI creation: **View → Schedules → Graphic Schedule…** calls `new_graphic_schedule()`: `graphic_schedule {"category": "door", "title": "Door Graphic Schedule"}` without sheet/position, then `open_sheet(Sheet::Table(id))`; status "Graphic Schedule created in the Project Browser: drag it onto a sheet."; the editor window does not open.
- Editor (`table_edit.rs`; `TableEditor::of` works with both `Element::Table` and `Element::Schedule.graphic`):
  - Title is a separate row with a wide text field (`desired_width(360.0)`);
  - Width, Title/Header/Row heights are `DragValue`s;
  - Category is a Door/Window drop-down;
  - Types have an All types checkbox and (when off) a list of checkboxes for the category's concrete types; when "All types" is chosen, the command sends `types: []`;
  - Graphic heading is a separate row like Title (label + field `desired_width(360.0)`); Graphic column width is a `DragValue` beside Category;
  - Columns after the elevation is a list of rows: number, drop-down of `GRAPHIC_SCHEDULE_COLUMNS` (compact `combo_narrow`), **Heading** field (`TextEdit`, writes `Column.label`, hint — current canonical key) for every existing/added column, **Width** field (`DragValue` 0…1000 mm, 0 = auto) for every column, Remove button; below, "Add column:" is a drop-down of unused columns (a new column gets an empty label and width 0); when all are used — "All columns are shown.";
  - Apply sends `graphic_schedule` with `id`, `category`, `types`, `graphic_heading`, `graphic_width`, `columns` (with `heading`, `label`, widths/alignment), `title`, `width`, `style`; errors are shown in the dialog;
  - `Legend`/`TextTable`/`Note Block` keep their previous fields in the same window.
- Properties/tab: **Edit Graphic Schedule…** appears only in Properties — in `schedule_parameters` (for the Graphic Schedule tab), in the general Properties panel for legacy `Element::Table kind GraphicSchedule`, and for `Element::Viewport` whose `view` is `Element::Schedule` with `graphic`. The table view (`graphic_schedule_view`) has no Edit button, only the heading and a table preview of columns/rows. Clicking an empty spot in the Graphic Schedule tab (`ground.clicked()`) clears `selection`/`browser_picked`/`browser_sel`, so `subject()` becomes `Subject::Schedule` and Properties switches to this schedule; a single click on the Graphic Schedule name in the Project Browser opens `Sheet::Table(id)` and clears `selection`, also switching Properties to the schedule. Double-clicking a table on a sheet opens `open_table_editor`; **double-clicking a Graphic Schedule opens the editor** — on a sheet (`paper.rs`: Viewport with `view` = `Element::Schedule` with `graphic`) and in the Project Browser (`browser.rs`: `Act::Open(Sheet::Table(id))` row with `schedule.graphic.is_some()`); a normal Table still opens in `TableEditor`.
- `element_json` for `Element::Schedule` with `graphic`: `kind: "graphicschedule"`, `graphic: "elevation"`, `size`, `columns`, `rows`, `types`; `refresh_table` for such an id returns `kind: "graphicschedule"`, `columns`, `rows`, `size`.

### 5.4. Shared `TypeGraphic` rendering (handles and details)

- For a family type: `Family::values_in(type, {}, DEFAULT_WALL)` → `Family::pieces(&values)`; nested families and void cuts are included.
- Visibility: if `Piece.vis = Some(v)`, the form participates only when `v.along(Class::FrontBack, Detail::Medium, false)`; `only_when_cut`, `front_back: false`, `medium: false` are not drawn.
- Projection to x–z (front view from the exterior +y side): vertices are merged with 1e-3 mm tolerance; edges:
  - boundary edges (one face) — kept;
  - edges shared by two faces — kept when materials differ or the angle between normals is > 20°;
  - coplanar interior edges (triangulation diagonals) — removed.
- All boundary/crease edges of the forms, including the frame, leaf and handles (80×30 mm rectangles in the elevation), are kept; there is no separate hidden-line removal.
- If the lines are empty/error/`MAX_GRAPHIC_SEGMENTS = 20_000` exceeded/degenerate bounds — fallback: `Width × Height` rectangle (`[-W/2,0]..[W/2,H]`).
- A project type without a family uses the same clear-opening rectangle (stored in `Model::types.door/window`); it remains in the type list, but the default is a family type (see 5.2).
- `fit_graphic(g, w, h, pad)` — shared fitting into a table cell (Graphic Schedule: column width × row height — 40 mm by default or `style.row_height`, padding 2 mm).

### 5.5. Drafting View (#789) and sheet

- Graphic Legend: drawn by `render::drafting`/`drafting_at`, included in `drafting_extent` by bounds; `duplicate_view` copies it (in the `annotation_plan` list and the view transfer loop), `replace_view`/Reference Callout/view deletion work; deleting a Drafting View cascades to its GraphicLegend (`delete_indexed`).
- Graphic Schedule: as `Element::Schedule` it lives in the Project Browser; on a sheet it is a Viewport, `sheet::framing` returns `table::size` × DENSITY, `view_into` draws via `table::draw_at` (with no view title under the frame, like a schedule); the viewport rotates/moves/is selected like a schedule; `paper.rs` snapping and dragging are shared with `DragSchedule::Schedule`. `delete_indexed`: deleting the schedule removes its viewports (`Viewport.view`), deleting the sheet removes only the viewport; `GraphicLegend` is deleted with its Drafting View; `drafting_extent` for tables still includes the full rectangle (`table::size × view.scale`). Legacy `Element::Table kind GraphicSchedule` is still drawn on a sheet via `table::draw` and deleted with the sheet.
- `Element::GraphicLegend` is handled in `visit_refs!`/`annotation_plan`/`level_of`/`annotation_ok`/`check_element`/`lenient`/clipboard/align/groups/transform; `Element::Table` is in the host-deletion cascade.

### 5.6. UI: buttons, icons, narrow lists, schedule selection

- Annotate → Text: `Text`, `TextTable`, `Legend`, **Graphic Legend**, `Note Block` (the table Graphic Schedule button is no longer in Annotate).
- View → Schedules: `Schedule/Quantities…`, **Graphic Schedule…**, `Material Takeoff…`, then built-in, project and graphic schedules.
- `Icon::GraphicLegend` — a new icon in the style of the others: 16/32 px SVG (`assets/icons/16/GraphicLegend.svg`, `32/GraphicLegend.svg`) plus outline geometry (a card with a door elevation in the first column and heading rows).
- Graphic Legend Options Bar: `properties::combo_narrow` — width = width of the widest text among current and options + 34 px, minimum 44 px; not `available_width`; the popup is limited to the same width; Category and Type combos stay compact and do not overlap the right panel.
- Properties: **Edit Graphic Schedule…** is in Properties only (schedule tab, selected sheet Viewport, legacy table), not in the tab table; Graphic Legend has no button — Type Selector changes category/type, `Title` is an editable Identity Data parameter with a `{...}` token tooltip, `Font` is a font drop-down (`title_font`). Double-clicking a Table in a Drafting View opens the table editor; on a sheet double-clicking a table or Graphic Schedule opens the editor; double-clicking a Graphic Schedule in the Project Browser also opens the editor.
- Project Browser: **Graphic Schedules** group under Schedules/Quantities; rows are `view_leaf` (single click opens the Sheet::Table(id) tab and switches Properties to the schedule, double-click opens the editor, F2 renames, Delete deletes, drag onto a sheet snaps like schedules). Ribbon Schedules and Place View include `graphic_schedules()`.
- Dialogs use `Modal`/`popup::body`; Escape/Close close them; Apply errors are shown in the dialog.

### 5.7. UI renderer: OpenGL-only card (port from PR #847)

- In `crates/ui-egui/src/software/mod.rs`, `adapters` returns `(Backend, DeviceType, String)`; with `Drawing::Auto`, `choose` returns `Renderer::Processor` when all non-software adapters have `Backend::Gl` (the log message names OpenGL and adapter names).
- Explicit `BIMCRAFT_RENDERER` / `Drawing::Card` still wins; renderer tests were added/updated (`a_card_reached_through_opengl_alone_draws_the_interface_and_vulkan_or_directx_ones_the_card`, etc.).
- In PR [#872](https://github.com/IPedrax/BIMCraft/pull/872) this is a separate commit, `Renderer: use the processor when the card is OpenGL-only`.

### 5.8. File format, i18n, documentation

- `FORMAT 23`: `GraphicLegend` (with `title_font`), `Schedule.graphic: Option<GraphicSchedule>` (with `Column.label`), `TableKind::GraphicSchedule` serde `"graphicschedule"` with `#[serde(alias = "graphiclelegend")]`; migration is empty (a format 22 file reads with `graphic: None`/without the new elements/with empty `title_font`/`label`).
- New UI strings: `Graphic Legend`, `Graphic Legends`, `Graphic Schedule`, `Graphic Schedules`, `Edit Graphic Schedule…`, `Graphic Schedule…`, `All types`, `Add column…`, `Columns after the elevation:`, `Graphic Legend is placed in a drafting view…`, `Graphic Schedule created in the Project Browser: drag it onto a sheet.`, `Graphic column width:`, `Graphic heading:`, `Heading:`, `Width:`, `0: as wide as its cells need`, `Parameters you can insert in braces {}:`, `Door`, `Window`, `Title`, `Font`, tooltips; i18n `msg!`/`ui_msg!` markers are in place; translation catalogs were updated (`bimcraft-i18n update`, commit `Update translation catalogs for Graphic Legend and Graphic Schedule`) and `bimcraft-i18n check` passes.
- Documentation: `docs/areas/schedules.md` (Graphic Schedule section), `docs/areas/views-and-graphics.md` (Drafting View + Graphic Legend + Graphic Schedule in browser/on sheet, Title tokens/font, drag snapping); command descriptions `graphic_legend`/`graphic_schedule` in `commands.rs` for agents.

## 6. Data model and commands summary

- `crates/core/src/table.rs`: `Graphic`, `TypeGraphic`, `GraphicLegend` (`title_font`), `GraphicSchedule`, `Column` (`label`), `TableKind::{..., GraphicSchedule}`, `opening_types`, `select_opening_types`, `default_graphic_legend_type`, `opening_type_entry`, `graphic_legend_graphic/bounds/check_graphic_legend/draw_graphic_legend`, `graphic_legend_parameter_tokens`, `graphic_legend_title`, `type_graphic`, `opening_rectangle`, `family_elevation`, `fit_graphic`, `graphic_schedule_column/heading/data/rows`, `row_heights`, `check`, `check_graphic_schedule`, `shown`, `draw`, `draw_at`.
- `crates/core/src/model.rs`: `Element::GraphicLegend` (`#[serde(rename = "graphiclegend")]`), `Schedule.graphic: Option<GraphicSchedule>` + `Schedule::is_graphic`, category `graphiclegend`, `FORMAT 23`, checks and references.
- `crates/core/src/schedule.rs`: `standard_id`/`named`/`check` account for `graphic` (a Graphic Schedule is not mixed with ordinary schedules).
- `crates/core/src/sheet.rs`: `framing`/`view_into` draw a Graphic Schedule as a schedule view (table with elevations through `table::draw_at`).
- `crates/core/src/commands.rs`: `graphic_legend` (including `title_font`), `graphic_schedule` (+ `graphic_schedule_apply`), `drafting_view_host`; `element_json`, `refresh_table`, `duplicate_view`, `delete_indexed`, `transform`.
- `crates/core/src/render.rs`: `drafting_at`/`drafting_extent` for `GraphicLegend`; full-rectangle `drafting_extent` for `Table`; `lettering`/`NoteFrame` used for the legend Title.
- `crates/core/src/lenient.rs`, `clipboard.rs`, `align.rs`, `groups.rs`: support for `GraphicLegend`, `Schedule.graphic` and tables.
- `crates/ui-egui/src/{lib,drafting,canvas,paper,properties,table_edit,browser,lang,icons,software/mod}.rs`: tool and editors, buttons, icon, labels, narrow combos, Graphic Schedules group in the browser, drag/snap like schedules and sheet tables, Title tooltip/font, column width/Heading and Row Height, OpenGL-only renderer.
- `crates/ui-egui/assets/icons/{16,32}/GraphicLegend.svg`, `crates/core/src/table_tests.rs`, `crates/ui-egui/src/table_edit.rs` (tests), `crates/ui-egui/src/paper.rs` (tests), `crates/ui-egui/src/tests/annotation_views.rs`.
- `docs/areas/schedules.md`, `docs/areas/views-and-graphics.md`.

## 7. Behavior (acceptance cases)

| Action | Expected |
|---|---|
| Annotate → Text → Graphic Legend, Options Bar Category=Door (default), Type=Single Door 900x2100, click in Drafting View | `Element::GraphicLegend` created in the Drafting View, frame/leaf/handles visible; element selected, tool returned to Modify; no table created |
| Options Bar Category/Type drop-down | Combo width = widest name width + 34 px (not full width), does not overlap the right panel |
| Pick project type `Single 900 x 2100` | Elevation is a 900×2100 rectangle, `family: None` |
| Properties → Type Selector on Graphic Legend | Drop-down of door and window types (Door/Window sections); picking changes `category/type` via `graphic_legend {id, category, type}`, preserving `title`/`title_font`; no Edit Graphic Legend button/dialog |
| Properties → Identity Data → Title on Graphic Legend | Text parameter field; edit saved via `modify {"ids":[id], "title": ...}`, caption redrawn under the elevation |
| Properties → Graphics → Font on Graphic Legend | Font drop-down (`text::families()`); choice saved in `title_font` via `modify`, caption drawn in the chosen font (`text::layout`/`render::lettering`) |
| Graphic Legend Title with `{FamilyName} {FamilyType} {Width}x{Height}` | Caption drawn expanded: `Single Door 900 x 2100 900x2100`; hovering the Title field shows a tooltip with all tokens/values (including `{Frame}`, etc.) |
| `graphic_legend {"view": draft, "at": [100,200], "category":"door"}` | Default type is family `Single Door`; bounds `[[-350,200],[550,2300]]` for 900×2100 |
| `graphic_legend` with `sheet`/non-DraftingView | Error "a graphic legend goes in a drafting view" |
| `duplicate_view`/`replace_view`/Reference Callout/Drafting View + Graphic Legend | Copied/kept/works; deleting the view deletes the legend |
| View → Schedules → Graphic Schedule… | `Element::Schedule` with `graphic` created in the Project Browser (category Door, name/title "Door Graphic Schedule", columns Graphic/Type/Width/Height), its tab opens; no settings dialog; nothing appears on a sheet |
| Project Browser → Graphic Schedules, click name | Single click opens the tab and switches Properties to the selected Graphic Schedule (with Edit button); double-click opens the editor; dragging to a sheet creates a Viewport (like a normal schedule) with snapping; `place {"sheet", "view": id, "at"}` does the same |
| `graphic_schedule {"view": ...}` / `{"sheet": ...}` / `{"at": ...}` | Error: created in the Project Browser without `sheet`/`view`/`at`, placed via `place` |
| Graphic Schedule on a sheet | `place` creates a Viewport; `sheet::size` = `table::size`; the sheet draws the table with elevations; deleting the sheet keeps the schedule in the browser; deleting the schedule removes its viewport; double-click on the sheet opens the editor |
| Properties/tab on Graphic Schedule | **Edit Graphic Schedule…** button only in Properties (tab/selected Viewport/legacy table), not in the tab table; clicking an empty spot in the tab or the code name in the Project Browser switches Properties to the selected Graphic Schedule; opens the editor |
| Graphic Schedule editor | Category — Door/Window combo; Types — checkboxes (All types/by type); columns — combo rows + Add column/Remove + Heading (custom `label`) and Width fields for every column (0 = auto); Title and Graphic heading — separate wide rows (360 px); Rows Row Height 10/20 mm really changes rows with elevations; Apply updates the schedule |
| Dragging a table/Graphic Schedule on a sheet | Corners of the dragged table/schedule within `SNAP` px snap to frame ends/corners and other tables/schedules; snapped corner shown; `move` uses the snapped delta; with Snap off normal rounded movement |
| `graphic_schedule` with parameters (CLI/script) | Creates/updates the schedule, `rows`/`types`/`kind: graphicschedule`/`name` in reply, no `sheet` |
| Legend/TextTable/Note Block/normal Schedule | Unchanged |
| File with old `kind: "graphiclelegend"` | Read as legacy `Element::Table` kind GraphicSchedule / Graphic Schedule (serde alias) |
| File with `graphiclegend` from build ≤22 | Clear version error (FORMAT 23) |
| Card with only an OpenGL adapter | `software::choose` selects the processor (`Renderer::Processor`), menu/panel glyphs draw correctly |

## 8. Rendering

- **Graphic Legend:** real view millimetres; lines `Pen::MEDIUM`; `at` = middle of the opening bottom (family origin); bounds from `xmin/xmax/zmin/zmax`; `drafting_extent` = bounds; caption (if any) — 2.5 mm paper with the view annotation scale, centred below the elevation, offset `1.6 × 2.5 × scale` view mm; drawn with `text::layout` + `render::lettering` in the chosen font (`title_font`, empty = BIMCraft Lettering), after expanding `{...}` tokens.
- **Graphic Schedule:** paper millimetres; graphic column 32 mm by default (or `graphic_width`), column widths from `Column.width` or auto; data rows exactly `style.row_height` when > 0 (works for 10/20 mm), otherwise ≥ 40 mm; padding 2 mm; elevation lines `Pen::FINE`; title/header/totals/rules like tables; `table::draw_at` draws the table in the schedule viewport; `sheet::framing`/`view_into` and `table::size` account for the sizes; column Headings use `Column.label` when set, otherwise the localized canonical heading.
- **Shared TypeGraphic:** `fit_graphic` for Graphic Schedule (aspect-preserving fit); for Graphic Legend — no fitting, real view scale.
- Labels/localization: Graphic Schedule column headings are localized (`Type`, `Family`, `Width`, `Height`, `Sill`, `Operation`), the graphic column defaults to "Graphic", custom Headings are shown as entered.

## 9. UI, CLI, MCP

- Annotate → Text: **Graphic Legend** button (`Icon::GraphicLegend`), Options Bar with narrow Category/Type combos; in an unsuitable view — message "Graphic Legend is placed in a drafting view: open one from the Project Browser."
- View → Schedules: **Graphic Schedule…** creates a schedule view in the Project Browser without a dialog; Project Browser → Schedules/Quantities → **Graphic Schedules** (drag to a sheet like a schedule with snapping; single click opens the tab and switches Properties, double-click opens the editor); Ribbon Schedules and Place View include Graphic Schedules.
- Properties/tab: **Edit Graphic Schedule…** only in Properties (schedule tab, selected Viewport, legacy table); Graphic Legend has a Type Selector (door/window type drop-down, Door/Window sections), Title — Identity Data parameter with a tooltip listing all `{...}` tokens/values, Font — font drop-down; palette heading shows **Graphic Schedule**/**Graphic Legend**, not TextTable; context tab/links/snaps use the same names.
- Editors: `table_edit.rs` (Graphic Schedule — lists/checkboxes, Heading and Width on all columns, separate wide Title/Graphic heading rows, working Row Height; Legend/TextTable/NoteBlock unchanged); Graphic Legend has no separate dialog — `properties.rs::type_selector` (Door/Window sections, `graphic_legend` call) and `parameters` (Title via `modify`/`field_tip`, Font via `title_font`). Double-clicking a Graphic Schedule on a sheet/in the browser opens `open_table_editor`.
- CLI/MCP: `graphic_legend` (`title_font`) and `graphic_schedule` commands with descriptions; `elements`/`query_elements` report `kind`/`bounds`; `place`/`duplicate_view`/`replace_view`/`delete`/`refresh_table` work as usual (Graphic Schedule reaches a sheet through a Viewport).

## 10. Export

- Graphic Legend: exported with its Drafting View/sheet to PDF/SVG/PNG/DXF as vector lines and the caption in the chosen font.
- Graphic Schedule: exported with the sheet/print to PDF/SVG/PNG/DXF; elevation lines and the table are included in the Drawing.
- CSV/XLSX schedules are unchanged; Graphic Schedule has no separate table export.

## 11. Test plan (implemented/updated tests)

Core (`crates/core/src/table_tests.rs`):
- `a_graphic_schedule_lists_door_and_window_types_with_elevations` — rows/elevations/bounds/no diagonals for `Single Door`.
- `a_project_owned_type_draws_its_clear_opening_rectangle` — project type = rectangle `[-W/2,0]..[W/2,H]`.
- `forms_hidden_in_the_front_elevation_are_not_drawn` — `front_back:false`, `only_when_cut`, `medium:false`; visible form with details.
- `an_empty_or_degenerate_family_falls_back_safely` — empty family/degenerate graphic → rectangle/empty cell; `fit_graphic` centres.
- `a_graphic_schedule_is_made_in_the_browser_validates_and_is_placed_with_place` — category, columns, `graphic`, `graphic_width`, refusal of `sheet`/`view`/`at`, `Element::Schedule` creation, `place` → Viewport, legacy `table::check`.
- `a_graphic_schedule_types_columns_and_refresh_follow_the_commands` — types/columns with `label` and widths/refresh/`element_json`, widths and custom Headings in `shown`.
- `a_graphic_schedule_is_dragged_from_the_browser_onto_a_sheet_and_draws_its_elevations` — size = `table::size`, lines on the sheet, Viewport.
- `a_table_in_a_drafting_view_extends_its_extent` — full table rectangle in `drafting_extent`.
- `a_graphic_schedule_is_edited_and_deleted_with_its_viewports` — editing, deleting a sheet keeps the schedule, deleting the schedule removes its viewport.
- `a_graphic_schedule_round_trips_and_existing_tables_are_unchanged` — save/open (including column widths), old tables.
- `a_graphic_legend_is_one_doors_front_elevation_in_a_drafting_view` — `Element::GraphicLegend`, point/bounds, family/project/window types, default, handles.
- `a_graphic_legend_validates_its_host_category_type_and_edits` — host/category/type/`graphic_legend {id}` editing, `modify` (including title/title_font), `duplicate_view`, deletion with view.
- `a_graphic_legends_title_inserts_family_and_type_parameters` — `{FamilyName}`, `{FamilyType}`, `{Width}`, `{Frame}` tokens, unknown token, case/spaces; `title_font` via command and `modify`.
- `a_graphic_schedules_row_height_controls_each_row_and_has_its_default` — 10/20 mm change rows with elevations, 0 gives automatic ≥ 40 mm.
- `a_graphic_legend_round_trips_and_a_graphic_schedule_is_a_schedule_view` — save/open of both objects.

UI tests:
- `crates/ui-egui/src/table_edit.rs::a_graphic_schedule_editor_reads_and_writes_its_columns` — Graphic Schedule editor reads/writes columns (including width and custom Heading/label), types, heading, `graphic_schedule` from a browser schedule.
- `crates/ui-egui/src/paper.rs::dragging_a_table_snaps_its_corner_to_another_table` — table drag snapping to another table's corner and Snap off.
- `crates/ui-egui/src/tests/annotation_views.rs::the_graphic_legend_button_places_one_doors_elevation_in_a_drafting_view` — button/tool, one door placement, selection, return to Modify, table editor not opened.
- Existing `crates/ui-egui/src/icons.rs` tests check `Icon::GraphicLegend` (outline and 16/32 SVG).

Not run locally (project rule): `cargo test`/`nextest`; `cargo fmt --check`, `cargo check`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui` passed without errors/warnings. Translation catalogs were updated (`bimcraft-i18n update`), `bimcraft-i18n check` passes; full CI runs in PR #872.

## 12. Acceptance criteria

1. **Graphic Legend — one door/window**, not a table: `Element::GraphicLegend` in a Drafting View, real millimetres, optional caption; project/family/window render correctly; handles/details visible for a family type; default is a family type.
2. **Graphic Legend editing** is available from Properties with no button/dialog: Type Selector — drop-down of door and window types (Door/Window sections) changing category/type via `graphic_legend`; Title — text parameter in Identity Data changing via `modify` and redrawing the caption; Title supports `{FamilyName}`, `{FamilyType}` and other family/type parameters, and hovering the Title field shows a tooltip with all tokens and values; the Title font changes in Graphics → Font (`title_font`).
3. **Options Bar** uses narrow combos sized to the widest name; does not overlap the right panel.
4. **Graphic Schedule is created in the Project Browser** (View → Schedules → Graphic Schedule… without a dialog, `graphic_schedule` without `sheet`/`view`/`at`), appears in the Graphic Schedules group and is dragged onto a sheet like a schedule (or via `place`) with the same snapping; deleting a sheet keeps the schedule, deleting the schedule removes its viewports.
5. **Properties/Graphic Schedule selection:** **Edit Graphic Schedule…** button only in Properties (schedule tab, selected Viewport, legacy table), not in the tab table; clicking an empty spot in the tab or the name in the Project Browser switches Properties to the selected Graphic Schedule; double-clicking a Graphic Schedule on a sheet and in the browser opens the editor.
6. **Graphic Schedule editor** uses drop-downs/checkboxes: Category, Types (All types/by type), columns (combo + Add column/Remove); every column (graphic and added included) has **Heading** (custom `label`) and **Width** (0 = auto); Title and Graphic heading are separate wide rows of the same width (360 px); Row Height really changes rows with elevations (10/20 mm).
7. **Snapping while dragging on a sheet:** any table and a placed Graphic Schedule (Viewport `Element::Schedule`) dragged on a sheet snap by corners to the frame and other tables/schedules within Snap, with a snapped-corner marker; with Snap off normal movement remains.
8. **Menu fonts / OpenGL-only:** with a card exposing only the OpenGL backend, the processor renderer is chosen; explicit user choice keeps priority.
9. **Compatibility:** `legend`/`table`/`note_block`/`schedule` unchanged; old `graphiclelegend` reads as legacy `Element::Table kind GraphicSchedule`; `FORMAT 23`, migration empty; `cargo fmt --check`/`cargo check`/`cargo clippy -p bimcraft-core -p bimcraft-ui-egui` clean, translation catalogs updated and `bimcraft-i18n check` passes. Tests were not run locally (project rule); final verification is CI/user.

## 13. Risks and open questions

- **Stacked on PR #789:** branch `tz-084-graphic-legend-schedule` and new PR [#872](https://github.com/IPedrax/BIMCraft/pull/872) are based on open PR [#789](https://github.com/IPedrax/BIMCraft/pull/789) and include its commits until it is merged; PR #789 was not changed.
- **Old tables:** `graphiclelegend` tables from older builds read as `Element::Table kind GraphicSchedule` (legacy, sheet only); if such a table remained in a Drafting View, the project needs fixing. New Graphic Schedules are created as `Element::Schedule` with `graphic`.
- **Hidden lines:** not removed; complex families may show edges behind near planes.
- **Project types:** still drawn as a rectangle (no family geometry); they stay in the type list, but the default is a family type.
- **Drafting view scale / caption:** the Graphic Legend caption is positioned by the view scale; at extreme scales the 1000 mm slack in `drafting_extent` may not cover a very long caption (normal scales fit).
- **Sheet snapping:** implemented for a single dragged element (one table or one schedule Viewport); with a multi-selection only frame previews are drawn and Snap is not applied.
- **i18n:** new strings are marked; `.pot` templates and `.po` catalogs were updated (`bimcraft-i18n update`) and `bimcraft-i18n check` passes.
- **Format:** files from builds before 23 will not open in the new build and vice versa — a clear version error is shown.

## 14. Definition of Done

- `Element::GraphicLegend` (with Title tokens and `title_font`), `Element::Schedule` with `graphic: GraphicSchedule` (and legacy `Element::Table kind GraphicSchedule`), `Column.label`, `graphic_legend`/`graphic_schedule` commands, checks, drawing in Drafting View/on a sheet, `TypeGraphic` with details, `FORMAT 23` + alias.
- UI: Graphic Legend button/icon in Annotate → Text with narrow Category/Type combos and default family type, `{...}` Title substitutions and token tooltip, Title font selection; View → Schedules → Graphic Schedule… without a dialog creates a schedule in the Project Browser; Graphic Schedules in the browser drag onto sheets with schedule snapping; snapping when dragging tables and Graphic Schedule on a sheet; Properties/tab → Edit Graphic Schedule… in Properties only, clicks on an empty spot/browser name switch Properties, double-click opens the editor; Graphic Legend has Type Selector (door/window types, Door/Window sections) and Identity Data → Title / Graphics → Font parameters, no button/dialog; Graphic Schedule editor on combos/checkboxes with Heading and widths for every column, separate wide Graphic heading row and working Row Height.
- Renderer: OpenGL-only card chooses the processor (port of PR #847).
- Compatibility: old tables/legends/notes/schedules are not broken; host/schedule/sheet deletion cascades as specified; export/print work.
- Documentation updated (`docs/areas/schedules.md`, `docs/areas/views-and-graphics.md`, command descriptions); i18n markers in place; translation catalogs updated.
- Checks: `cargo fmt --check`, `cargo check`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui` clean; translation catalogs updated and `bimcraft-i18n check` passes; tests were not run locally (project rule) — verification is by CI/user.

## 15. Work order and commits

The number of commits is not fixed and depends on code logic; each stage can be split into atomic commits by cohesion.

1. Shared `TypeGraphic`/`fit_graphic`: family forms, visibility, edges without diagonals, fallback, project types.
2. Model/format: `GraphicSchedule` in `Schedule.graphic`, `TableKind::GraphicSchedule` (alias `graphiclelegend`, legacy/drawing), `Element::GraphicLegend`, `Column.label`, `title_font`, `FORMAT 23`, checks/references/drawing in Drafting View, sheet and schedule view.
3. Commands `graphic_schedule` (schedule view in the browser, no sheet/at) + `graphic_legend` (one door/window) + `element_json`/`refresh_table`/cascade deletion/copying, placement via `place` through Viewport.
4. Graphic Legend UI: button/icon, Options Bar with narrow combos, default family type, placement in Drafting View, Type Selector (door/window types, Door/Window sections), Title parameter in Properties with `{...}` substitutions and token tooltip, Title font selection (`title_font`), no edit button/dialog.
5. Graphic Schedule UI: View → Schedules → Graphic Schedule… without a dialog (created in the Project Browser), Graphic Schedules group in the browser with drag/snap like schedules, Edit only in Properties, selection clicks (empty spot/browser name), double-click, editor on combos/checkboxes with Heading and widths for every column, separate wide Graphic heading row and working Row Height; snapping when dragging tables and schedules on a sheet.
6. Additional: port of the OpenGL-only renderer fix from PR #847 (`software/mod.rs`).
7. Labels/localization/icon SVG, documentation, tests (core/UI), final `cargo fmt --check`/`cargo check`/`cargo clippy`.

Actual commits in branch `tz-084-graphic-legend-schedule` (PR #872):
- `Renderer: use the processor when the card is OpenGL-only` — port of the PR #847 fix.
- `Graphic Legend in drafting views and Graphic Schedule in the schedule browser` — SPEC-084 (code, documentation, icons, tests).
- `Update translation catalogs for Graphic Legend and Graphic Schedule` — updated `.pot`/`.po` for `cargo i18n check`.
