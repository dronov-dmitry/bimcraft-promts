# SPEC-017. Tab: highlighting and selecting touching linear elements (Revit parity)

Status: **implemented** (plan/ceiling plan/sketch/3D), together with the ТЗ-052 extension (chains)
Date: 2026-11-15, updated 2026-12-06
Project: BIMCraft (Rust, `crates/core`, `crates/ui-egui`, egui 0.36)
Implementation: branch `tz-052`, PR [#735](https://github.com/IPedrax/BIMCraft/pull/735)
Source: the user's request of 2026-11-15: "walls and other linear elements that have touching points should first be highlighted by Tab cycling and then selected; that is how Revit works — let BIMCraft work that way too."
Revit documentation the behaviour is checked against: Autodesk "Select Elements", "Use the Tab Key to Cycle Through Selection Candidates", "Selecting Elements"; the behaviour is checked against public documentation and acceptance scenarios, no Autodesk data is copied.
Related documents: `ТЗ-008-горячие-клавиши.md` (key rules), `ТЗ-009-освобождение-ctrl-d-и-f8.md`, `ТЗ-012-импорт-клавиш-revit.md`, `ТЗ-016-стрелки-флипа-двери-и-окна.md` (does not overlap).
Task type: UX parity with Revit, extending selection in plans/ceiling plans/sketches/3D, small UI-logic changes and tests; the file format and the model do not change.

> **In brief.** Today BIMCraft's Tab in a plan cycles the elements under the cursor, but the cycling is incomplete and unpredictable: not every wall/linear element at the touching point is included, the order depends on drawing order, sketches and 3D behave differently, and after highlighting there is no explicit rule that "Enter selects the highlighted one". It must work as in Revit: hovering shows one candidate, Tab (and Shift+Tab) cycles **all** linear elements touching the point or one another, each candidate is **highlighted** first, and selection happens only on a click or Enter; highlighting does not change the selection.

## 0. General working rules

1. Communication with the user is in Russian; code, comments, strings in code and console messages are in English. Documentation is in English; this file is Russian.
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** for this task without the user's direct request (the rule in `~/.config/opencode/rust-rules.md`). Checks: `cargo check`, `cargo build`, `cargo clippy` (without `--all-targets`), `cargo i18n check`; tests run on CI/by the user.
3. Commits are atomic: one commit is one logically complete change; each commit builds and does not break existing behaviour.
4. User-facing strings go through `msg!`, `ui_msg!`, `t()`; the `translations/` catalogs are updated with `cargo i18n update`.
5. The candidate rule is a UI rule, not a model check: `Model::check` does not change, no model errors are added.
6. Existing keys must not break: Tab in text fields, Tab between dimension fields, Tab in dialogs and egui accessibility must work as before.

## 1. The problem

### 1.1. What exists today (by code)

**Plan and ceiling plan**

- `canvas.rs`, the plan drawing function: in `Tool::Modify` with a plan open, `under` is collected:
  - `d.pick_all(q, PICK)` — every element under the cursor within `PICK` pixels;
  - `if under != c.under { (c.under, c.cycle) = (under, 0) }` — the counter resets when the set changes;
  - `Tab` increments `c.cycle` modulo `c.under.len()`;
  - `hovered` for `Tool::Modify` is `c.under.get(c.cycle)`.
- A click in `Tool::Modify` calls `pick_up(hovered.into_iter().collect(), mods)`: the highlighted element is selected.
- The candidate is highlighted in the hover colour; the selected element in the accent colour.
- Tab is also used to move between dimension input fields (`typed_fields`) and for egui accessibility; there is a separate `tabbed` branch that moves the fields.
- In a sketch (`sketch.rs`, `sketch_drag`/`sketch_click`) line selection goes through `Sketch::line_at`: **one** nearest line is returned; there is no Tab candidate cycle.
- In 3D (`orbit.rs`, `sketch3d.rs`) `under` is collected for a click/sketch, but there is no separate Tab candidate cycle; behaviour depends on what the picker returns.

**Problems with the current behaviour**

1. At the joint of two or three walls `pick_all` may not return every wall: some are cut off by the tolerance, by primitive order, or because a wall is represented by several primitives.
2. The candidate order is undefined: it depends on drawing order rather than distance/category, so Tab "jumps" unpredictably.
3. Sketches and 3D have no unified cycling: Tab either does nothing or moves the input field.
4. After highlighting there is no explicit "Enter selects the highlighted one"; in Revit this is expected.
5. There is no status hint naming the highlighted element (category, type, id), so the user does not know what will be selected.
6. There is no reverse cycling (Shift+Tab) and no stable cycle reset when the pointer leaves.

### 1.2. How it works in Revit (acceptance scenarios)

1. The cursor over an element: the element is highlighted (pre-selection highlight) but **not selected**.
2. If several elements are under the cursor (walls at a corner, a wall and a grid, two crossing lines), **Tab** cycles the candidates round; the highlight moves to the next one.
3. **Shift+Tab** cycles backwards.
4. A **click** or **Enter** selects the highlighted element; the selection changes only at that moment.
5. **Esc** removes the highlight/cycle without changing the selection.
6. Cycling covers **all** visible, selectable linear elements touching the point: walls, lines, grids, run edges/axes and so on; hidden categories and locked elements do not take part.
7. If the pointer moves beyond the tolerance, the candidate set and cycle reset; on returning it starts from the nearest.
8. In a sketch Revit likewise cycles the sketch lines touching the point/one another.
9. A status-bar hint names the highlighted element's category/type.

### 1.3. Chains and the elements underneath (ТЗ-052 extension)

ТЗ-052 adds a chain candidate to ТЗ-017's cycling: the path of lines joined at a shared end. Tab cycles **both chains and individual elements**, including the elements underneath a line (a door, a window, a group, a dimension):

1. If the nearest element under the cursor is a line with a chain of 2+ lines, **the whole chain is the first candidate**, then that line alone, then the next element beneath it and its chain.
2. If the nearest element is not a line (a door, a window, a group, a dimension), Tab, as before, moves to the **next** element beneath it; the nearest one closes the cycle. The chains of the lines beneath follow their single candidates, so the familiar ТЗ-017 cycling is not broken.
3. The elements beneath a line are not lost: after the chain, Tab reaches them and their own chains.
4. A chain is built only from lines of one category and one context; details are in ТЗ-052.
5. If there is no chain, the behaviour is exactly what this spec describes.

## 2. Terms

| Term | Meaning |
|---|---|
| Candidate | A visible linear element that can be selected at the current point |
| Tab cycle | An ordered list of candidates and the current position in it |
| Pre-selection | Highlighting a candidate without changing `selection` |
| Linear element | A wall, a detail line, a sketch line, a grid, a run axis/edge (beam/pipe), an edge line if it is selectable |
| Touching point | A point/area within the `PICK` tolerance where the elements' geometry coincides or crosses |
| `pick_all` | `Drawing::pick_all` — every element under the point within the tolerance |
| `under` / `c.cycle` | The current candidate set and cycle index in `Canvas` |
| Hover | Highlighting under the cursor without selection |
| Selection | The model's current selection (`BimApp::selection`) |

## 3. Functional requirements

### 3.1. F1. One candidate collection

Add/extract a candidate-collection function shared by plans, ceiling plans and 3D:

```rust
fn selection_candidates(
    m: &Model,
    view: &View,
    level: Id,
    at: (f32, f32),
    tool: &Tool,
) -> Vec<Id>
```

Requirements:

- only **visible** and selectable elements in the current view are taken (`Look`/`Visibility`, hidden categories and elements excluded);
- only linear elements from the F2 list are taken;
- an element is added if its geometry (axis, contour, edge, sketch line) passes within `PICK` of the point or touches it;
- one element is one candidate, without duplicates, even if it has several primitives;
- linked (`link`) elements are not added to this project's ordinary selection cycle;
- locked/non-editable elements may be highlighted but must not break the cycle; "can it be selected" follows the ordinary click rule;
- the cycle also includes non-linear elements beneath a line (a door, a window, a group, a dimension) as single candidates — the §1.3 extension; no chain is built through them.

### 3.2. F2. What counts as a linear element

The Tab cycle includes:

- `Element::Wall` — the axis line; a wall's faces are not separate chain links, and the face cycle while drawing (`face_cycle`) is preserved;
- `Element::DetailLine` — a line/arc/polyline;
- `Element::Grid` — the axis;
- `Element::ReferencePlane` — the plane's line;
- run axes (`Element::Beam`, `Pipe`, `Duct` and the like from `run_arm!`) — if an ordinary click selects them;
- sketch lines in `Sketch::lines` (in sketch mode);
- edges/contour lines if they already have a selectable id.

Not included: rooms, zones, texts, dimensions, annotations, fills, families, doors/windows and other point/area elements, unless they are linear by the ordinary selection rules. The exception is §1.3: a door, window or group beneath a line stays a single candidate so Tab reaches the elements underneath; no chain is built through them.

### 3.3. F3. Candidate order

The order is deterministic and independent of drawing order:

1. first, elements whose geometry is nearer the point (by distance to the axis/contour line);
2. at equal distance, by category in a fixed order: walls → grids → planes → detail lines → runs → sketch lines;
3. on a tie, by ascending `Id`;
4. elements whose point is at an end/joint node come before elements whose point is in the middle, at equal distance.

The first element under the cursor stays first: a plain click takes it, and reordering would make a click on a door take the wall behind it. The order above applies to the remaining candidates; the hovered non-linear element closes the cycle.

Invariant: while the pointer has not moved beyond the tolerance and the candidate set has not changed, another Tab walks the same list in the same order.

### 3.4. F4. Tab and Shift+Tab

- `Tab` in the view area (not in a text field, not in a dialog) cycles candidates forwards.
- `Shift+Tab` cycles backwards.
- Candidates include line chains (ТЗ-052) and every element in `under`, including non-linear ones beneath a line (a door, a window, a group, a dimension): Tab cycles both chains and the elements underneath. The order is per §1.3.
- On the first Tab after hovering: if a line is hovered, its chain is highlighted (or the line itself when there is no chain); if a non-linear element is hovered, the next element beneath it is highlighted as before and the hovered one closes the cycle; each later Tab is the next one; at the end the cycle wraps.
- If there are no candidates, Tab is not captured (the ordinary behaviour, such as field switching/accessibility, applies).
- If there is one candidate, Tab highlights it (or leaves it highlighted) but does not select it.
- Moving the pointer beyond `PICK` (or a change of the `under` set) resets the cycle to 0.
- `Esc` removes the highlight and resets the cycle without changing `selection`.
- In a text field, the Options Bar, a dialog and a note editor, Tab keeps its former behaviour; the view cycle does not interfere. In the family editor Tab works per ТЗ-052: it cycles reference lines and their chains (the old `planes_under` cycling is preserved).

### 3.5. F5. Highlight

- The highlighted candidate is drawn in the **pre-selection** colour (hover/accent), different from an already selected element's colour.
- For a wall, the chain highlights the axis line; ordinary hover still shows the faces/axis as the plan usually does.
- For a line/grid/axis, the whole line; for a sketch line, the sketch line.
- The highlight width is the current hover width, but at least 2 px; it must not hide the element.
- The highlight changes neither `selection`, Properties, palettes nor the Undo history.
- The status bar shows `Category: id` of the highlighted element; for a chain it shows the number of lines and the hint `Tab: select the chain, Shift+Tab: previous`. The line updates on every Tab and clears when the highlight is removed.

### 3.6. F6. Selecting the highlighted one

- A click on the highlighted element selects **exactly it**, not the first thing from `pick_all`.
- `Enter` with an active highlight selects the highlighted element — the whole chain if a chain is highlighted, otherwise one element; in a plan/ceiling plan this also works without a prior Tab (the nearest candidate), in a sketch and the family editor it works for the highlighted chain; if the focus is in a text field, Enter works as before.
- `Shift`+click adds/removes the highlighted element from the selection; `Ctrl`+click adds; the rules match ordinary `pick_up`.
- `Ctrl`/`Shift` during Tab do not change the cycle direction (only Shift+Tab does).
- A double click on a highlighted single element performs that element's ordinary double-click action (open a view, a note, a dimension and so on). A double click on a chain selects the whole chain and starts no special action — this is a stage-1 limitation (ТЗ-052).
- If there is no highlight, a click follows the current rule (the nearest element).

### 3.7. F7. Sketch

- In an open sketch Tab cycles the **sketch lines** touching the point, not only the nearest one; if a line has a chain, the chain comes first (ТЗ-052), then the line and the following lines.
- Highlighting a sketch line does not change `picked`; selection is a click/Enter, as in F6.
- If Walls' Outline mode is on in the sketch, Tab must not cycle walls instead of lines: sketch lines have priority; walls are selected by a click/box with Ctrl under a separate spec.
- The sketch-line cycle uses the same order (nearness → id), not the array order.

### 3.8. F8. 3D

- In the 3D view with `Tool::Modify`, Tab cycles the same linear elements as in a plan, within the screen tolerance, taking perspective into account.
- Highlight and selection follow F5/F6.
- If 3D selection does not support some categories yet, the cycle must not pretend they are there: the candidate list contains only elements actually selectable in 3D.

### 3.9. F9. Performance

- The candidate list is kept in `Canvas.chain_candidates` and rebuilt only when the cycle resets; a separate spatial `under` cache is a further improvement.
- Candidate collection happens at most once per frame/pointer change; the cache lives in `Canvas`/`BimApp` and resets when the model, view or visibility filter changes.
- The list is limited to 64 candidates; with more, the nearest 64 are taken and the rest do not take part.
- Tab must not rebuild the plan/3D scene; it only changes the index and repaints the highlight.
- For large projects a spatial index (`walls::Index`, derived index) is acceptable; a linear pass over every element on each Tab is not acceptable when an index under the cursor already exists.

### 3.10. F10. Accessibility and hints

- Status bar: when hovering a place with several candidates, a Tab hint; for a chain `Tab: select the chain, Shift+Tab: previous`, for a single candidate its category and `id`.
- The hint is not shown permanently; it goes after a selection or when the pointer leaves.
- A screen reader receives the highlighted element's name through the existing `WidgetInfo`/status, if that is already the project's practice; no separate accessibility tree is introduced.

## 4. Behaviour by scenario (acceptance)

### S1. A corner of two walls

Given: two walls meet at a corner. The cursor at the joint.
Expectation: with the ТЗ-052 extension the first Tab highlights the chain of both walls (shared end); the next Tab — one wall, then the other; Shift+Tab — back; a click selects the highlighted one; `selection` is empty/unchanged before the click. Without chains (plain ТЗ-017) the order would be "one wall → the other".

### S2. Three walls at a node

Three walls meet at one point.
Expectation: the first Tab highlights the chain of all three (ТЗ-052 extension), then Tab walks the walls one by one round, the order is stable; after the third — the chain/first again; the status names the candidate.

### S3. A wall and a grid

A wall and a grid cross/touch.
Expectation: both are in the cycle, categories are not mixed; order: the wall (or its chain) → the grid; a click selects the highlighted one.

### S4. A wall and a detail line

A wall and a detail line run along one line.
Expectation: both are in the cycle, the wall before the detail line; the wall's chain and the detail line's chain are not mixed; Tab does not "stick" on one; selection follows the highlight.

### S5. Sketch

Two sketch lines meet at a corner.
Expectation: Tab cycles the sketch lines and their chain (ТЗ-052); the highlight does not change `picked`; click/Enter selects the highlighted one.

### S6. A text field

The cursor in an Offset/Width field, Tab.
Expectation: Tab switches the field/focus as before; the view cycle does not start.

### S7. No candidates

The cursor over empty space, Tab.
Expectation: Tab is not captured; nothing is highlighted; no errors.

### S8. Hidden/locked

A hidden category or a locked element.
Expectation: they do not enter the cycle; visible neighbours keep being cycled.

### S9. The pointer leaves

The pointer moves beyond `PICK`.
Expectation: the highlight and cycle reset; on returning — the first candidate again.

### S10. Enter and modifiers

A wall is highlighted; Enter selects it (in a plan — also without a prior Tab); Shift+click removes; Ctrl+click adds; `selection` and Undo behave as in ordinary selection.

## 5. Out of scope

- Changing geometry, the model, `Model::check`, IFC/RVT export.
- New core commands for selection; selection remains a UI operation (`pick_up`).
- Cycling non-linear elements (rooms, furniture, annotations) — only if an ordinary click already selects them and this is separately agreed. Exception — §1.3: a door/window/group beneath a line stays a single candidate so Tab reaches the elements underneath.
- Changing Walls' Outline rules (separate specs: Ctrl/box, contours, Offset).
- A complete rework of hover highlighting for every element; here only linear candidates.

## 6. Code map (landmarks)

| File / function | What was done |
|---|---|
| `crates/core/src/render.rs`, `Drawing::pick_all` | Added `pick_all_ranked` with the distance to each element; the semantics of `pick`/`pick_all` are unchanged. |
| `crates/ui-egui/src/chain.rs` (new) | `order_under` (ТЗ-017 order after the hovered one), `plan_candidates` (chains + elements underneath), `element_status`. |
| `crates/core/src/chain.rs` (new) | The ТЗ-052 chain builder (`tangent_chain`, `tangent_chain3d`). |
| `crates/ui-egui/src/canvas.rs` | `under` is ordered, `chain_candidates/chain_index/chain_active`, Tab/Shift+Tab, highlight, click, status, `hover_candidate`. |
| `crates/ui-egui/src/canvas.rs`, `fn click`, the `Tool::Modify` branch | Selects the highlighted candidate (a chain or one element). |
| `crates/ui-egui/src/lib.rs`, keyboard | `Enter` selects the highlighted one in plans/ceiling plans (and a chain in a sketch/family), `Esc` clears the highlight; field/dialog priorities are preserved. |
| `crates/ui-egui/src/sketch.rs` | `lines_at`, `chain_*`, `chain_click`/`chain_enter`: cycles sketch lines and chains without changing `picked` before selection. |
| `crates/ui-egui/src/sketch3d.rs`, `orbit.rs` | The 3D sketch and the project's 3D cycle lines and chains by projected geometry; click/Enter/right click select the highlighted one. |
| `crates/ui-egui/src/properties.rs` / status | Status: `Category: type (id)` for a single candidate, `Chain: N lines` for a chain. |
| `translations/ui/*.po`, `translations/ui/bimcraft-ui.pot` | Updated with `cargo i18n update`; `cargo i18n check` passes. |
| `docs/areas/desktop.md`, `docs/areas/views-and-graphics.md` | The Tab, chain and elements-underneath behaviour. |

## 7. Tests (to add; run by CI/the user)

Tests are written after the pattern of `crates/ui-egui/src/tests.rs` and `tests/*.rs`; they are not run in this task (the project rule).

1. `tab_cycles_two_walls_at_a_corner_and_click_selects_the_highlighted`
   - two walls at a corner; Tab highlights the second; a click selects exactly it; selection is empty before the click.
2. `tab_cycles_three_walls_in_a_node_in_a_stable_order`
   - three walls; two full rounds give the same order; Shift+Tab goes backwards.
3. `tab_includes_a_wall_and_a_grid_touching_it`
4. `tab_includes_a_detail_line_along_a_wall`
5. `tab_in_a_sketch_cycles_touching_sketch_lines_without_changing_picked`
6. `tab_in_a_text_field_keeps_its_field_focus`
7. `tab_over_empty_space_is_not_swallowed`
8. `hidden_and_locked_elements_are_not_candidates`
9. `moving_the_pointer_away_resets_the_tab_cycle`
10. `enter_selects_the_highlighted_candidate`
11. `tab_highlight_does_not_change_selection_or_undo`
12. `tab_status_names_the_highlighted_element`
13. `tab_in_3d_cycles_the_same_linear_candidates`
14. `tab_after_escape_clears_the_highlight_without_selection_change`

## 8. Definition of done

- In plans, ceiling plans, sketches and 3D, Tab/Shift+Tab cycle **all** eligible linear candidates and chains at the touching point, the order is stable.
- Before a click/Enter, `selection` does not change; the highlight is visible and different from the selection.
- Click and Enter select the highlighted element; Shift/Ctrl work as usual.
- Tab in text fields/dialogs is not captured.
- Hidden, locked and non-linear elements do not enter the cycle.
- The status bar names the highlighted element; there is a Tab hint.
- `cargo check`, `cargo clippy`, `cargo fmt --check`, `cargo i18n check` pass; tests are for CI/the user.
- Documentation is updated; translations are updated.

## 9. Open questions / risks

1. **3D selection**: 3D highlighting and `under` are built differently; if full 3D parity is expensive, stage 1 is plan/ceiling/sketch and 3D is a separate commit, but behaviour must not regress.
2. **Candidate order**: the "nearness → category → id" rule may not match the user's expectation; after implementation check corners, T junctions and overlapping lines.
3. **Walls with several primitives**: `pick_all` may return one id several times; deduplication is mandatory.
4. **Links and locked elements**: the "can it be selected" rule must match an ordinary click, or Tab will offer what cannot be selected.
5. **egui accessibility**: Tab is used by egui for focus; capture it only in the view area and only when there is no text input. Check with S6/S7 tests.
6. **Performance**: on large projects collecting candidates on every Tab is unacceptable; a cache and a spatial index are mandatory.

## 10. Implementation order (proposed)

1. Extract candidate collection and ordering into a separate function; cover plans/ceiling plans.
2. Connect Tab/Shift+Tab and the highlight without changing `selection`; Enter/click selects the highlighted one.
3. Add the status and hint, update translations.
4. Connect the sketch (sketch lines).
5. Connect 3D.
6. Add the tests from §7, documentation and final checks.

## 11. Implementation state on 2026-12-06

### 11.1. What was done

- **Plan and ceiling plan.** `under` is collected from `Drawing::pick_all` and ordered per ТЗ-017: nearness → category (walls → grids → planes → detail lines → runs → the rest) → end/middle → `Id`. Added `Drawing::pick_all_ranked` with the distance to each element; groups take the nearest member's distance. ТЗ-052 chains and the non-linear elements underneath are cycled together (§1.3).
- **Enter.** In a plan/ceiling plan Enter selects the highlighted candidate: the whole chain or one element (including when Tab has not been pressed). In a sketch and the family editor Enter selects the highlighted chain.
- **Status.** For a single candidate — `Category: type (id)` (the type when the element has one); for a chain — `Chain: N lines` / `Chain truncated at N lines` with the hint.
- **Sketch.** `lines_at` gives every line under the cursor, `chain_*` cycles the chain and individual lines; `picked` does not change before a click/Enter. The same in the 3D sketch.
- **3D.** Project: chains of walls, grid lines, runs and separators by their axis projected on screen. Family: a `RefLine` chain. 3D sketch: a chain of sketch lines.
- **Sections/elevations and the family editor.** They work per ТЗ-052 (detail lines, walls/runs, `RefLine`, `RefPlane` traces with a line under the pointer); this is an extension, not the base ТЗ-017 cycle.
- **Keys.** Tab in fields/dialogs/dimensions/faces/curtain walls/framing/stairs is not captured; Shift+Tab goes backwards; a right click on a chain selects it before the menu.
- **Tests.** Added `tab_cycles_a_chain_and_the_elements_under_it`, `enter_selects_the_highlighted_candidate`, `tab_highlights_the_whole_detail_line_chain`, `click_on_a_highlighted_chain_selects_every_line`, `escape_clears_the_chain_without_changing_selection`, `moving_the_pointer_away_resets_the_chain`, `tab_on_a_single_line_still_works`, `chain_of_walls_at_corners_selects_the_wall_run`, `tab_in_a_sketch_picks_the_whole_contour`, `tab_in_a_family_selects_reference_lines_as_one_set`, `tab_in_3d_chains_the_walls`, `ctrl_click_adds_and_shift_click_removes_the_chain`, `a_right_click_takes_the_highlighted_chain`, `a_hidden_line_is_not_in_the_chain`.

### 11.2. Limitations

- **RefPlane without a line.** With only planes under the cursor the old `planes_under` cycling is used; a plane chain is built only together with a line.
- **Candidate cache**: the list is kept in `Canvas.chain_candidates` and rebuilt only when the cycle resets, not on every Tab; this is enough for F9, but there is no 10,000-line measurement.
- **Family editor**: ТЗ-017's base "Tab does not interfere" is replaced by the ТЗ-052 extension (reference-line chains).
- **Tests for the family 3D view and the 3D sketch** are not added separately; the project's 3D is covered by `tab_in_3d_chains_the_walls`.

### 11.3. Checks

The following passed locally: `cargo fmt --all -- --check`, `cargo check --tests`, `cargo clippy --workspace -- -D warnings`, `cargo i18n check`. Tests were not run locally (the project rule); the run is on CI.
