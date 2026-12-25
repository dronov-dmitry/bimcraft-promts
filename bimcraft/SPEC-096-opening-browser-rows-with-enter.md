# SPEC-096. Opening Project Browser views and elements with Enter after selecting with the mouse or the cursor

- **Number:** SPEC-096
- **Date:** 2026-12-18
- **Status:** draft, implementation required
- **Task type:** UI (Project Browser), keyboard navigation
- **Base version:** BIMCraft 1.0.0-pre.1 (`BIMCraft-093`)

## 1. The problem

In the Project Browser a row can be selected with the mouse (or the keyboard cursor), but pressing **Enter** does not open
the selected view or element:

- in the egui application (`crates/ui-egui/src/browser.rs`, `lib.rs`) a single click on a view row only selects it
  (`browser_sel`), and the view is opened only by a double click or a separate click on an already selected row; there is no
  keyboard movement of the cursor across rows and no opening with Enter;
- in Rune (`crates/ui-rune/src/ui/browser.rs`, `ui/mod.rs`) clicking a row opens the view immediately, but there is no keyboard
  cursor across rows, and `Key::Enter` in `ui::on_key` unconditionally goes to `App::finish_tool()` (finishing
  the tool), so pressing Enter on a selected browser row cannot open it.

Result: a user working from the keyboard (or having selected a row with a single click, as in the lists/tree of
Windows and Revit) cannot open a view, table, family type or linked model by pressing Enter.

## 2. Goals

1. **Enter opens the selected Project Browser row** — regardless of how the row was selected: with the mouse or the
   keyboard cursor.
2. Opening by Enter repeats the row's ordinary action (`Pick`):
   - a view (`Pick::Open` with `ViewKind`: plan, ceiling, section/elevation, 3D, sheet, schedule, table) — it opens
     (`App::open_view`, like a click/double click);
   - a family type (`Pick::Type`) — it opens the Type Properties window;
   - a linked model / element (`Pick::Select(id)`) — it is selected in the model (and shown if applicable);
   - groups and sheets (if they are expandable, see SPEC-095) — Enter on a group/sheet expands/collapses it (or
     opens the sheet if it is a sheet row; clarify by the mouse behaviour: the marker expands, the row opens).
3. **The keyboard cursor** over the visible browser rows: `ArrowDown`/`ArrowUp` move the selection (highlight) across
   rows in the order the browser shows them (accounting for the tab, search and collapsed groups/sheets), without
   necessarily opening the view; `Home`/`End` — the first/last row; `Enter` opens the selected one.
4. Mouse selection and cursor selection are the same selection (`browser_sel`/`picked`): after a mouse click Enter opens
   exactly that row; after moving with the cursor the highlight matches the selected row.
5. The behaviour does not break what exists:
   - a double click still opens the row;
   - Ctrl/Shift selection of several rows and the print set work as before;
   - Enter with the search/rename field focused, with a dialog open, in a manual tool (wall, dimension and
     the like) and in other contexts where Enter is already taken is **not** intercepted by the browser;
   - renaming via F2 and Delete on selected rows are preserved.

## 3. Non-goals

- Do not change the model or the project format.
- Do not change the rules for opening views from other places (view tabs, Find, clicking a viewport on a sheet).
- Do not introduce new keyboard shortcuts beyond arrows/Home/End/Enter for the browser, unless stated here.
- Do not change sheet nesting (that is SPEC-095), but the keyboard cursor and Enter must work on nested rows too,
  once they appear.

## 4. State and logic

- The browser keeps a "row focus/cursor" (e.g. `browser_cursor: Option<usize>` or a row key) and a flag that the
  keyboard is currently in the browser (`browser_focus` already exists in egui; in Rune — focus on the row/in the browser panel).
- The visible row order comes from the same source as drawing (`views.rows(find)` in Rune, traversal of
  `browser_tree()` in egui), accounting for the tab, search, collapsed groups and sheets. Arrows move only over rows
  that are actually visible.
- `ArrowUp`/`ArrowDown` move the cursor, update the row selection and scroll the list so the row is visible;
  they do not collapse or expand groups/sheets (expansion is Enter/Space/a click on the marker; `ArrowRight`/`ArrowLeft`
  for expanding/collapsing can be supported if it does not conflict with existing keys).
- `Enter` on the selected row invokes the same action as a click (`App::press_row(pick, kind, false, false)` in Rune;
  the `node.act` action/opening `BrowserSel` in egui), and "consumes" the key so that it does not reach `finish_tool` or
  other handlers.
- In Rune `ui::on_key` must pass Enter to the browser **before** the `finish_tool` branch, if the focus/selection belongs to
  the browser and no manual tool is active; otherwise the behaviour is the previous one.
- In egui Enter is handled where F2/Delete for `browser_focus` are handled now (`lib.rs`), before the general shortcuts
  and when `!ctx.text_edit_focused()`.

## 5. Acceptance criteria

| #   | Action                                                                   | Expectation                                                                                |
| --- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| 1   | A single click on a view row in the browser, then Enter                   | The view opens on screen; the row highlight remains                                        |
| 2   | A single click on a schedule/table/sheet row, then Enter                  | The corresponding schedule/table/sheet opens                                                |
| 3   | A single click on a family type row, then Enter                           | The Type Properties window of that type opens                                              |
| 4   | A single click on a linked model/element, then Enter                      | The element is selected in the model (the row action `Pick::Select`)                       |
| 5   | `ArrowDown`/`ArrowUp` with focus in the browser                           | The selection moves across visible rows, the list scrolls to the selected one; no view opens |
| 6   | A row selected with the cursor, Enter pressed                             | The row opens (as in items 1–4)                                                            |
| 7   | Tab/search/collapsed group                                                | Arrows and Enter work only over visible rows; hidden ones are skipped                       |
| 8   | The search field focused, Enter pressed                                   | Enter does not open a row; behaves as before (search/nothing)                               |
| 9   | A row rename is in progress (F2), Enter pressed                           | Enter saves the name as now and does not open the view                                      |
| 10  | A dialog is open / a manual tool is active, Enter pressed                 | Enter plays its previous role (dialog/finishing the tool), the browser does not intercept   |
| 11  | A double click on a row                                                  | Opens the row as before (no regression)                                                    |
| 12  | Ctrl/Shift selection of several rows, then Delete                         | The print set and deletion behaviour are unchanged                                         |
| 13  | Sheet rows are nested (SPEC-095), the cursor on a nested row, Enter       | The nested view/element opens; on the sheet itself Enter opens the sheet                    |

## 6. Implementation (guidance)

- `crates/ui-rune/src/views.rs`: expose a visible linear list of rows (`order` already exists for Ctrl/Shift; a variant
  with groups/sheets or an explicit mapping is needed), add/reuse the cursor state.
- `crates/ui-rune/src/app/browser.rs`: a method to open the selected/given row via `press_row(..., false, false)`;
  handlers for arrows/Home/End/Enter.
- `crates/ui-rune/src/ui/browser.rs`: focus on rows and the panel, key passing to `App`; visual highlighting
  of the row under the cursor.
- `crates/ui-rune/src/ui/mod.rs`: in `on_key` give the browser Enter/arrows before `finish_tool` when the focus is in the browser.
- `crates/ui-egui/src/browser.rs` and `lib.rs`: in the `browser_focus` branch handle `Key::Enter` (open
  `browser_sel` by the row action), `ArrowUp`/`ArrowDown` (move `browser_sel`/`anchor` across visible rows with
  scrolling), without touching the search field, renaming, dialogs and active tools.
- Tests: `crates/ui-rune/src/ui/browser/tests.rs` (click + Enter, arrows + Enter, search/editing are not
  intercepted), `crates/ui-rune/src/app/browser/tests.rs`, `crates/ui-egui/src/tests.rs` (Enter on a selected
  row opens the view, cursor with arrows, conflicts with F2/search/tool).
- New words/tooltips — via `msg!`/`t()` and `translations/ui/*.po` (`cargo i18n update`).

## 7. Related tasks

- SPEC-095 — a collapsible sheet entry with views and referenced elements (nested browser rows).
- `docs/areas/rune-ui-views.md` §1, §7 — the Rune browser and its keyboard/menu.
- `docs/areas/desktop.md` — the egui browser behaviour.
