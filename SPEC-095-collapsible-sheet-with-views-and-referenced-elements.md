# SPEC-095. Collapsible sheet entry with all its views and referenced elements

- **Number:** SPEC-095
- **Date:** 2026-12-18
- **Status:** draft, implementation required
- **Task type:** UI (Project Browser) + model queries
- **Base version:** BIMCraft 1.0.0-pre.1 (`BIMCraft-093`)

## 1. The problem

Currently in the Project Browser sheets (`Sheets (all)`) are a flat list: a row `A101 - Ground Floor`, `A102 - …`, with no
expansion. The sheet contents — viewports (plans, reflected ceiling plans, sections, elevations, callouts, 3D views),
schedules and panel schedules, rebar details, as well as referenced 2D elements (tables, legends, notes,
filled regions, details) — are not visible anywhere in the browser as sheet contents. From the browser the user cannot:

- see which views and schedules are placed on a particular sheet;
- go to a view from the sheet (including a schedule/table) without searching the whole browser;
- understand on which sheet a schedule/table/legend lies.

The core already has the data for this: `Model::on_sheet(sheet)` returns all elements referencing the sheet (viewports and 2D),
`sheet::draw` itself walks `on_sheet` and distinguishes views (`Viewport`) and 2D annotations (`Text`, `Annotation`,
`FilledRegion`, `Table`, `DetailLine`, `RepeatingDetail`). Only the browser representation is missing.

## 2. Goals

1. Each sheet row in the Project Browser becomes expandable (a tree): under the sheet — nested rows of its
   contents.
2. An expanded sheet lists **all** views and referenced elements of the sheet:
   - viewports: floor plan, ceiling plan, section, elevation, callout, 3D view — by the view name;
   - schedules (the standard 7 and custom ones), panel schedules, rebar details — by name;
   - 2D elements and tables on the sheet: `Table` (legend/table/note block), `Text` (note), `Annotation`
     (annotation symbol), `FilledRegion` (filled region), `DetailLine` (detail line), `RepeatingDetail`
     (repeating detail) — by name/type, with a short label.
3. Sheet content rows are full browser rows: clicking a viewport/schedule opens that view
   (the same as opening it from its own group); clicking a 2D element selects that element in the model; the screen highlights the
   selected/open one.
4. The sheet expansion state persists between browser rebuilds and between tab switches (analogous to
   `folded` for groups), but a sheet is collapsed by default.
5. Search (`find`) and tabs (`All`, `Views`, `Schedules`, `Sheets`) account for nested rows: a search finds
   a view/schedule/element and shows its parent sheet expanded.
6. The behaviour of the sheet as a single row (opening the sheet, renaming, deleting, selecting for printing, context menu)
   is preserved.

## 3. Non-goals

- Do not change the model or the project format: no new persisted fields in `Sheet`/`Viewport`; the sheet content composition
  is computed from `Model::on_sheet`/`refs`.
- Do not add editing of the sheet composition from the browser (moving/deleting a view from a sheet).
- Do not change sheet drawing (`sheet::draw`) or sheet PDF export.
- Do not rework the browser groups for views and schedules (views remain in their own groups as well).

## 4. Data and model

- The source of sheet contents is the existing `Model::on_sheet(sheet)`; for each element the type is determined by
  `Element`:
  - `Element::Viewport(v)` → the view `v.view` (name via `views::name` / similar to `viewport_title`; for a schedule on a sheet
    the schedule name first, not the owning view);
  - `Element::Schedule | PanelSchedule | RebarDetail` without a viewport (if such lie on a sheet directly) → by name;
  - `Element::Table`, `Text`, `Annotation`, `FilledRegion`, `DetailLine`, `RepeatingDetail` → a label by the element
    type (name/type/short label).
- Order of nested rows: first viewports (in placement order — by `id`, like `sheet::draw`), then schedules and
  tables, then the other 2D elements.
- Row action (`Pick`/`ViewKind`):
  - a view viewport → the same `ViewKind` as the view in its own group (`Plan`, `Ceiling`, `Section`, `View3D`, `Schedule`,
    `Table`);
  - a 2D element / table → `Pick::Select(id)` (selecting the element in the model);
  - a sheet → `ViewKind::Sheet(id)` (as now).
- Unique row keys (for tests/clicks/access): `sheet-<id>` for the sheet, `sheet-<id>-viewport-<vid>` for a viewport,
  `sheet-<id>-elem-<eid>` for an element.
- Expansion state: `Views` gets a set of expanded sheets (by `ViewKind::Sheet(id)` or `Id`), empty by default. When a
  sheet/element is deleted it is cleaned from the set (`retain` by `exists`), like `picked`/`anchor`.

## 5. UI behaviour

- The sheet row has an expansion marker (▸/▾); clicking the marker expands/collapses the nested list without changing
  the view open on the screen. Clicking the sheet row itself opens the sheet, as now.
- Nested rows are indented and have their own key; the tab on which the sheet is visible shows its contents too.
- With the sheet collapsed, nested rows are not drawn and do not participate in the `Shift` selection range; when expanded they
  participate in traversal order (`order`) as rows immediately following the sheet (for Ctrl/Shift selection into the print set).
- Search: if a nested row matches the search, the group/sheet is shown with its parent expanded; empty branches
  are hidden, as for groups now. Tabs: `Sheets` contains sheets with nesting; `Views`/`Schedules` as now
  (their own groups), while on the `All` tab the nesting is visible under sheets.
- A nested view row shown in several places (both under the sheet and in its own group) carries the same
  `ViewKind`, so the highlight of the open view works in both places.
- Keyboard/accessibility: the sheet has an `expanded` state; nested rows are ordinary browser rows.

## 6. Acceptance criteria

| #   | Action                                                                   | Expectation                                                                                  |
| --- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| 1   | Open the browser, tab/group `Sheets (all)`                               | Each sheet is a row with an expansion marker, collapsed by default                           |
| 2   | Expand a sheet with a plan and a section                                 | Nested rows are visible under the sheet: plan, section — by view names                       |
| 3   | A sheet with a schedule placed on it                                     | The expanded sheet shows the schedule row by its name                                        |
| 4   | A sheet with a table/legend/note/region/detail line                      | Each 2D element is visible as a separate nested row with a label by type                     |
| 5   | Click a nested view (plan/section/3D)                                    | That view opens; the sheet stays in place, its expansion is preserved                         |
| 6   | Click a nested schedule/table                                           | The schedule/table opens (or the element is selected — per item 4)                            |
| 7   | Click the sheet row                                                     | The sheet opens as before; expanding/collapsing does not break opening                       |
| 8   | Search by the name of a view lying on a sheet                           | The sheet is shown expanded with the found nested row; empty branches are hidden             |
| 9   | Collapse/expand, switch the tab and come back                           | The sheet expansion state is preserved                                                        |
| 10  | Delete a view/element from the sheet (or the sheet) and rebuild the browser | The nested row disappears, the expansion state is cleaned of non-existent items          |
| 11  | Ctrl/Shift row selection with an expanded sheet                          | The range and print set account for the visible rows in browser order                        |
| 12  | The project file and the existing browser tests                          | No format changes, existing browser scenarios are not broken                                 |

## 7. Implementation (guidance)

- `crates/ui-rune/src/views.rs`: `Entry`/`Group` (or a new tree structure) get nested children and an expansion flag;
  `sheets(m)`/`tree(m)` build the sheet children; `order`, `rows`, `pick` account for nesting and expansion;
  `Views` stores the set of expanded sheets and `toggle_sheet`; `exists`/`retain` clean the set.
- `crates/ui-rune/src/ui/browser.rs` and `app/browser.rs`: drawing the expansion marker and indented nested rows,
  handling clicks on the marker/row.
- `crates/ui-egui/src/browser.rs`: `Node` already supports nesting (`Node::group` with children) — add sheet children in
  `browser_tree` (`sheets_node`/`Sheets (all)`), with per-row expansion state (`Node` is already expandable).
- Tests: `views/tests.rs` (the sheet tree, order, search, `exists`), `app/browser/tests.rs`, `ui/browser/tests.rs`
  (clicking the marker/nested row), `ui-egui` browser tests (expanding a sheet, clicking a nested view).
- Words: new labels (2D element types, tooltips) — via `msg!`/`t()` with entries in `translations/ui/*.po`
  and `cargo i18n update`.

## 8. Related tasks

- SPEC-093 — schedule formatting on sheets (adjacent: a schedule as sheet content).
- `docs/areas/rune-ui-views.md` §1, §7 — the browser description and its remaining work.
- `docs/areas/views-and-graphics.md` — sheets and views.
