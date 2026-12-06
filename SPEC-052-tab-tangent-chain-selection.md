# SPEC-052. Tab: selecting a tangent chain of lines (shared ends, contours and guides)

Status: **implemented** (plans, sections/elevations, sketches, the family editor in 2D and 3D, the project's 3D view, 3D sketch)
Date: 2026-12-03, updated 2026-12-06
Project: BIMCraft (Rust, `crates/core`, `crates/ui-egui`, egui 0.36)
Implementation: branch `tz-052`, PR [#735](https://github.com/IPedrax/BIMCraft/pull/735)
Source: the user's request of 2026-12-03: "when hovering over any line and pressing Tab, cycling should select every line joined to the current line by tangency; this must work for drawn lines as well as for the lines that make up contours or guides."
Related documents: `ТЗ-017-tab-подсветка-и-выбор-элементов.md` (the base Tab behaviour; this spec extends it), `ТЗ-008-горячие-клавиши.md`, `ТЗ-009-освобождение-ctrl-d-и-f8.md`, `ТЗ-011-скоупы-действий-и-family-ключи.md`, `SPEC-030-annotation-families.md`.
Task type: UX selection, extending Tab in plans, sections, sketches, the family editor and 3D; the model, the file format and `Model::check` do not change.

> **In brief.** Today Tab cycles the **individual** elements under the cursor: in a plan `Canvas.under`/`cycle`, in a sketch selection goes through `Sketch::line_at` (one line), and in the family editor Tab only cycles reference planes. A "chain" candidate must be added: hovering over a line and pressing Tab highlights **the whole chain of lines joined at a shared end**, corners of contours included; a click or Enter selects every line of the chain as one set. A chain does not branch: at a node of three or more lines it continues only along the smoothest (tangent) continuation, otherwise it stops. It works for detail lines, sketch lines and contours, reference lines and reference planes, as well as walls, grid lines and linear runs; in 3D, within the selection that is actually supported there.

**Decisions agreed with the user on 2026-12-03:**

1. Tab **highlights the whole chain** but does not change the selection; choosing is a click or Enter. Pressing Tab again cycles the next candidates.
2. A connection is a **shared end**, including the corners of contours; strict smoothness (G1) applies only when choosing a continuation at a branch.
3. The scope is **every linear element**: detail lines, sketch lines and contours, reference lines and reference planes, grid lines, axial walls and runs. A chain never mixes categories (a detail line does not join a wall, and so on). A `RefPlane` chain is offered when a line is also under the pointer; with planes alone the existing `planes_under` cycling remains.

> **State on 2026-12-06.** Implemented and published in the PR: the pure core in `crates/core/src/chain.rs`; `Tab` in plans, sections/elevations (detail lines, walls and runs), sketches, family plans/elevations and 3D, the project's 3D view and the 3D sketch; click/Enter, Ctrl/Shift, `Esc`, a right click, the status line and truncation at `CHAIN_MAX`. The full mapping to the requirements, the differences and the limitations are in §11. The only remaining limitation is a `RefPlane` chain when only planes are under the pointer (the old `planes_under` cycling is kept, as F8 allows).

## 0. General working rules

1. Communication with the user is in Russian; code, comments, strings in code and console messages are in English. Project documentation is in English; this file is Russian.
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** for this task without the user's direct request (the rule in `~/.config/opencode/rust-rules.md`). `cargo build` is likewise not run without a direct request; building is left to CI/the user.
3. Permitted checks: `cargo check`, `cargo clippy` (without `--all-targets`), `cargo fmt --check`, `cargo i18n check`. Tests are written but run on CI or by the user.
4. Commits are atomic: one commit is one logically complete change; each commit does not break existing behaviour.
5. User-facing strings go through `msg!`, `ui_msg!`, `t()`; the `translations/` catalogs are updated with `cargo i18n update`.
6. Selection is a UI rule, not a model check: `Model::check` does not change, no model errors are added, geometry is not recomputed.
7. Existing keys must not break: Tab in text fields, Tab between dimension fields, Tab in dialogs, egui accessibility, Shift+Tab for a wall's faces while drawing.
8. The rules of an ordinary click without Tab do not change: clicking a line without an active highlight selects one line, as before.

## 1. The task

### 1.1. What exists today (by code)

**Plan and ceiling plan**

- `crates/ui-egui/src/canvas.rs`, plan drawing: in `Tool::Modify`, `under` is collected from `d.pick_all(q, PICK)`; `c.cycle` is reset when the set changes.
- `Tab` increments `c.cycle` modulo `c.under.len()`; `hovered` is **one** element, `c.under[c.cycle]`.
- A click in `Tool::Modify` calls `pick_up(hovered.into_iter().collect(), mods)`: the one highlighted element is selected.
- The candidate is highlighted in the hover colour; the selected element in the accent colour.
- Specialised Tab branches already exist: dimension fields, wall faces while drawing (`face_cycle`), curtain-wall parts (`curtain_part`), framing members (`framing_member`), stairs (`stair_offer`). They must not break.

**Sketch**

- `crates/ui-egui/src/sketch.rs`, `Sketch::line_at` returns **one** nearest line.
- `Sketch.picked: BTreeSet<usize>` already holds several lines (a box, Ctrl/Shift), but the `sketch_click` click selects or deselects one line.
- Sketch lines are `SketchLine` with an index in `Sketch.lines`, not separate `Element`s. They make up the boundaries of floors, roofs, ceilings, shafts, ramps, filled regions, form profiles and so on.
- A finished element (a floor, a roof) keeps its sketch, but outside edit mode the individual boundary lines are not selected: the whole element is selected.

**Family editor**

- `crates/ui-egui/src/editor/select_box.rs`: `Selection` holds several `Picked` (`Picked::Line(Guid)`, `Picked::Plane(Guid)`, forms, dimensions and so on).
- `Tab` in `editor/views.rs` currently cycles only `planes_under`: reference planes lying on one another; lines are not cycled.
- Reference lines are `RefLine` (`Guid`), reference planes are `RefPlane` (`Guid`); in the user's terms both may be "guides".
- Temporary alignment guides (`bimcraft_core::alignment::GuideLine`, `GuideSource`) are not selectable elements and are outside this task.

**Core**

- `crates/core/src/curves.rs`: `Curve::start()`, `Curve::end()`, `Curve::tangent(t)`, `Curve::segments()`, `Curve::handles()`: ready geometry for ends and tangents.
- `crates/core/src/model.rs`: `pub const TOL: f64 = 1.0` (mm).
- There is no ready chain builder; `pick_all` returns the elements under the cursor, not a connected chain.
- When detail lines are drawn one at a time (`Shape::Line`), each segment becomes a separate `Element::DetailLine`, so a chain of them is a set of separate `Id`s.
- The project's reference lines and planes are `Element::RefPlane`, and `RefLine` in a family; grid lines are `Element::Grid`; walls are `Element::Wall`; linear runs are `Element::Beam`, `Pipe`, `Duct`, `Conduit`, `CableTray` and the like.

**Problems with the current behaviour**

1. Tab cannot select a chain: only one element under the cursor.
2. In a sketch even individual lines are not cycled: `line_at` returns one.
3. In the family editor Tab never reaches reference lines.
4. There is no common rule for what counts as a "joined" line: a shared end, tangency, a corner, a T junction, a crossing.
5. There is no status saying "how many lines are in the chain" and no hint that Tab extends the selection to a chain.
6. There is no single behaviour for contours, reference lines and ordinary detail lines.

### 1.2. Target behaviour (in brief)

1. The cursor over a line: one line is highlighted, as now.
2. The first Tab press: if the line belongs to a chain of two or more lines, **the whole chain** is highlighted; if the chain is only the line itself, the highlight does not change.
3. Further Tab and Shift+Tab presses cycle the candidates: the nearest line's chain, the nearest single line, the next line's chain, its single line, and so on, round. If the nearest element is not a line (a door, a window, a group), Tab steps to the next element beneath it and the hovered one closes the cycle, as in ТЗ-017 §1.3.
4. A click or Enter selects **all** highlighted lines as one set; Ctrl adds, Shift removes.
5. Esc removes the highlight and resets the cycle without changing the selection.
6. A chain is built from shared ends; the corners of a contour continue it. At a node of three or more lines the chain follows the smoothest continuation (tangency), it does not branch.
7. It works in plans, sections/elevations, sketches, the family editor and, in the supported part, in 3D.

## 2. Terms

| Term | Meaning |
|---|---|
| Line | A selectable linear element or a sketch line: `Element::DetailLine`, `Element::Grid`, `Element::RefPlane`, `Element::Wall` (its axis), a linear run, `SketchLine`, `RefLine`, a `RefPlane` trace in the family editor. |
| Chain (tangent chain) | An ordered path of lines, each joined to the previous one at a shared end. A chain is a path, not the whole connected graph. |
| Link | One line of a chain. |
| Shared end | An end of line A and an end of line B coincide within `CHAIN_JOIN_TOL` (by default `TOL = 1 mm`). |
| Corner | A joint of two lines at a shared end where the direction changes; it is allowed in a chain when the node has exactly two lines. |
| Smooth continuation (tangency) | At a node of three or more lines, a continuation where the line's direction changes hardly at all (within `CHAIN_ANGLE_TOL = 5°`). |
| Branching | A node where three or more lines meet. A chain does not branch: it takes one continuation or stops. |
| Candidate | What Tab may highlight: a single line or a chain. |
| Pre-selection highlight | Showing a candidate before choosing; it changes neither `selection`/`picked` nor Undo. |
| Selection | Replacing, adding or removing the selection with a click or Enter. |
| Contour | Sketch lines forming the boundary of a floor, roof, ceiling, shaft, ramp, filled region, form profile and so on. |
| Guide | In this spec, a selectable reference line (`RefLine`) or reference-plane line (`RefPlane`). Temporary alignment guides are not selectable and are outside the task. |
| `CHAIN_JOIN_TOL` | Tolerance for coincident ends, mm. `TOL` by default. |
| `CHAIN_ANGLE_TOL` | Tolerance for a smooth continuation at a branch, degrees. 5° by default. |
| `CHAIN_MAX` | Limit on the number of links in one chain. 512 by default. |

## 3. Functional requirements

### 3.1. F1. Core: a pure chain builder

Add a separate module `chain.rs` (working name) to `crates/core` with a pure function independent of the UI, the model and the view:

```rust
pub const CHAIN_JOIN_TOL: f64 = crate::model::TOL; // 1.0 mm
pub const CHAIN_ANGLE_TOL: f64 = 5.0;              // degrees
pub const CHAIN_MAX: usize = 512;

/// One line's two ends and the directions its geometry leaves each end by.
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct ChainEnds {
    pub a: P2,
    pub b: P2,
    /// Direction from `a` into the line.
    pub ta: P2,
    /// Direction from `b` into the line.
    pub tb: P2,
    /// A circle, an ellipse or a closed polyline: no free ends.
    pub closed: bool,
}

#[derive(Clone, Debug)]
pub struct ChainLine<K> {
    pub key: K,
    pub ends: ChainEnds,
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Chain<K> {
    pub members: Vec<K>,
    pub closed: bool,
    pub truncated: bool,
}

pub fn tangent_chain<K: Copy + Ord>(
    lines: &[ChainLine<K>],
    seed: usize,
    join_tol: f64,
    angle_tol_deg: f64,
    cap: usize,
) -> Chain<K>;
```

The directions in `ChainEnds` are normalized and point **from the node into the line**:

- `ta = Curve::tangent(domain().0)`: from the start into the line;
- `tb = -Curve::tangent(domain().1)`: from the end into the line (the minus sign is required: `tangent` at the end points towards the end, not away from it);
- for a straight line these are opposite vectors; for an arc they are the tangents at its ends.

Requirements for the function:

- Its input is only the lines that have already passed the visibility/selectability filter; the function knows nothing about `Element`, `Sketch` or `View`.
- `seed` is the index of the line under the cursor.
- It returns the chain in traversal order; `seed` may end up in the middle (for example `reverse(left) + seed + right`), each line exactly once. Order does not matter for selection, but it is deterministic for tests.
- `closed = true` if the walk returned to a line already visited, or the line itself is closed (a circle, an ellipse, a closed polyline).
- `truncated = true` if `cap` is reached; the first `cap` lines are in the chain and the status says it was limited.
- The function is deterministic: the same input and `seed` give the same result and order.
- Complexity is no worse than `O(n log n + k log n)`, where `n` is the number of lines and `k` the chain length; every Tab must not scan every line of the model.

Recommended implementation:

1. Build an end index: a spatial hash with cells of `max(join_tol, 1.0)`; each cell holds a list of `(line_index, End)`.
2. For every end find its neighbours within `join_tol` (check the neighbouring cells, not only its own).
3. Walk from `seed` in both directions:
   - from the current end find all **neighbours**: lines with an end at that point (other than the current line);
   - 0 neighbours: stop;
   - 1 neighbour: continue along it (any angle: this is a contour corner);
   - 2 or more neighbours: choose the continuation with the greatest "tangency": the directions of both lines must leave the node almost oppositely; the threshold is `cos(angle_tol_deg)`; if none passes, stop;
   - if the continuation is already in the chain, close it and stop;
   - do not add lines beyond `cap`.
4. Merge the walks from `a` and from `b`, keeping the order and removing duplicates.
5. A closed line (`ends.closed`) is returned as a chain of itself.

Invariants:

- a chain contains no duplicates;
- a chain does not branch;
- a chain does not "jump" a gap larger than `join_tol`;
- a chain never joins lines of different categories/contexts (see F3).

### 3.2. F2. Connection rules

1. **Shared end.** Lines A and B are connected if one end of A coincides with one end of B within `CHAIN_JOIN_TOL` (1 mm).
2. **Corner.** If the current line has exactly one neighbour at the node (two lines in all), the chain continues regardless of the angle: a rectangular contour, an L-shaped chain and the like must be selected whole.
3. **Branching.** If the current line has two or more neighbours at the node (three or more lines in all), the chain continues only along the line that continues the current one most smoothly:
   - `u` is the direction from the node into the current line, `v` is the direction from the node into the candidate;
   - `score = -(u · v)`; for a smooth continuation `score ≈ 1`, for a U-turn `score ≈ -1`;
   - a continuation is allowed when `score >= cos(CHAIN_ANGLE_TOL)` (5°);
   - the greatest `score` is chosen; on a tie, the smaller `Id`/`Guid`/index;
   - if none passes the threshold the chain stops; the branch is not chosen.
4. **T junction.** An end of one line lying in the middle of another is **not** a connection.
5. **Crossing.** Two lines crossing in the middle (neither ends at the point) are **not** connected.
6. **Closed contour.** If the chain returns to its starting node it closes: every line of the contour is selected once, with no repeats.
7. **Duplicates.** Lines with identical geometry are not added twice; when choosing a continuation at a node duplicates are told apart by key, but only the chosen one enters the chain.
8. **Zero length.** Lines with `start.dist(end) <= TOL` are ignored.
9. **Arcs and polylines.** For an arc the tangent is taken at the arc's end; a polyline is one line, its inner vertices are not chain nodes (a chain connects only at its two ends). A closed polyline is a chain of itself.
10. **Circles and ellipses.** A closed line with no free ends: the chain is the line itself; it does not join other lines.
11. **Limit.** No more than `CHAIN_MAX = 512` links; past that, `truncated` and the status warns.

Diagram for checking:

```text
A────────B────────C        chain A-B-C: two lines at B, any angle

A────────B
         │                  chain A-B-C: two lines at B, a 90° angle
         C

A────────B────────C
         │                  chain A-B-C: three lines at B,
         D                  D is not included (T junction)

A────────B
         ╲                  three lines at B; the chain follows
          C                 the smoothest continuation,
         ╱                  not an arbitrary branch
        D
```

### 3.3. F3. Line sources (adapters)

A chain is built only from lines of **one context and one category**. A detail line cannot join a wall, a sketch line cannot join the model behind the sketch, a reference line cannot join a form.

| Context | Source | Key | Geometry |
|---|---|---|---|
| Project plan/section/elevation | `Element::DetailLine` | `Id` | `l.curve`; only when `l.view` is the current view |
| Project plan/section/elevation | `Element::Grid` | `Id` | the grid line visible in the view |
| Project plan/section/elevation | `Element::RefPlane` | `Id` | the reference plane's trace in the view |
| Project plan/section/3D | `Element::Wall` | `Id` | the axis line (`walls::centre_line`); a wall's faces are not separate lines |
| Project plan/section/3D | `Element::Beam`, `Pipe`, `Duct`, `Conduit`, `CableTray`, `RoomSeparator` | `Id` | the axis/linear geometry of the run or separator |
| Sketch | `SketchLine` in `Sketch.lines` | `usize` index | `l.curve`; only the current sketch's lines |
| Family editor | `RefLine` | `Guid` | `start`/`end` in 3D |
| Family editor | `RefPlane` (trace) | `Guid` | the trace in the current view's plane (chain with a line under the pointer) |
| Family editor, form sketch | `SketchLine` | `usize` index | `l.curve` in the form sketch |
| Family editor, 3D | `RefLine` | `Guid` | `start`/`end` in 3D |
| Project 3D | walls, grid lines, runs, separators | `Id` | axis geometry |

Rules:

- Only **visible** and **selectable** lines are taken: hidden categories, hidden elements and elements outside the current view/level/sketch are excluded.
- Linked (`Link`) elements do not enter the current project's chain.
- Locked/non-editable lines may be highlighted but are selected by the usual rules; if an ordinary click does not select them, they do not enter the chain either.
- Groups: if a line belongs to a group, the chain must not silently pull it out of the group; the behaviour is that of ordinary group selection. If that is expensive, in the first stage lines in groups take part only as single candidates (see §9).
- A finished floor/roof/ceiling: individual contour lines are not selected outside edit mode; the chain works in `Edit Boundary`/a sketch, not on the finished element.
- Detail lines from `CADImport` are not model lines if an ordinary click does not select them.
- Temporary alignment guides (`alignment::GuideLine`) do not take part: they are not selectable geometry.
- Wall faces, form edges and other sub-elements are not separate chain lines; for a wall the chain follows the axis. A chain of faces is a separate task.

### 3.4. F4. Tab candidates

Introduce one cycle state (per place, not necessarily one for the whole application):

```rust
enum Candidate<K> {
    Single { line: K },
    Chain { seed: K, members: Vec<K> },
}

struct TabCycle<K> {
    under: Vec<K>,          // lines under the cursor, in pick_all order
    candidates: Vec<Candidate<K>>,
    index: usize,
    pointer_key: (i32, i32), // cursor/PICK cell, for resetting
}
```

Requirements:

1. `under` is collected from `pick_all`/`line_at` and filtered per F3; the order is the existing selection order (nearness, category, id).
2. For every line `seed` in `under` a chain is built with `tangent_chain`.
3. The candidates list:
   - if `seed`'s chain contains 2+ lines and that chain has not appeared yet: `Chain { seed, members }`;
   - then `Single { line: seed }`;
   - then the next line in `under` and its chain/single line;
   - if the nearest element is not a line, the other lines offer their single candidate first and their chain after it (see item 11);
   - chains are deduplicated by their members; single lines by key.
4. The first Tab press after hovering:
   - if the nearest line's chain contains 2+ lines, highlight the **chain** (candidate 0);
   - otherwise the single line (candidate 0).
5. The next Tab is the next candidate; Shift+Tab the previous; after the end it wraps round.
6. If there is only one candidate (a line with no connections), Tab highlights it but does not select it; another Tab stays on it.
7. Cycle reset:
   - the cursor has moved further than `PICK` from every line in `under`;
   - the `under` set changed so that no line under the cursor is in the currently highlighted chain (the pointer moved to another chain/other lines);
   - the view, level, sketch, family, tool or model changed;
   - Esc;
   - a selection was made with a click/Enter.
8. If the cursor moves **within the same chain** (from one line of the chain to another), the cycle is not reset: the chain stays highlighted.
9. If there are no candidates, Tab is not captured: the ordinary egui/field behaviour applies.
10. The list is limited to 64 candidates; with more, the nearest are taken and the rest do not take part.
11. If the nearest element under the cursor is not a line (a door, a window, a group, a dimension and so on), Tab steps to the next element beneath it as before, and the hovered one closes the cycle. The chains of the lines beneath follow their single candidates, so Tab cycles both the chains and the elements underneath (ТЗ-017). The first element is never reordered: a plain click takes it.

Tab priorities (top to bottom; the first matching one takes the key):

1. a text field, the Options Bar, a dialog, a note editor, a dimension field: behaviour as before;
2. cycling dimension references/segments (the existing `dimension_*`/`reference_tabbed`/`segment_tabbed`);
3. cycling a wall's faces while a drawing tool is active (`face_cycle`);
4. cycling curtain-wall/framing/stairs parts (the existing branches);
5. cycling a chain/single lines in `Tool::Modify` (new);
6. the ordinary egui Tab.

Important: the existing `c.cycle` in `Canvas` indexes `under`; it must not be reused as the candidate index, or a click would start selecting the wrong element. A separate `TabCycle` (or equivalent) is needed.

### 3.5. F5. Highlight

- **All** lines of the chain are highlighted, not only `seed`.
- The colour is the existing pre-selection/hover colour, different from the selection colour.
- The width is the current hover width, but at least 2 px; the highlight must not hide the line.
- A sketch line highlights its curve; a wall its axis; a reference plane its trace; a `RefLine` the line itself.
- The highlight changes neither `selection`, `picked`, `Selection`, Properties, palettes nor Undo.
- If a line is already selected, the chain highlight must not visually "get lost": selected lines stay in the selection colour and the highlight adds the candidates.
- The status line for a chain: `Chain: 4 lines` (the string through `msg!`; translations are updated). For one line, the existing status.
- A hint on first hovering a place with a chain: `Tab: select the chain, Shift+Tab: previous`.
- In sketches and the family editor the same rules apply; in the family editor several `Picked::Line`s are highlighted at once, and `Picked::Plane`s are chained when a line is also under the pointer (the existing `planes_under` cycling otherwise).
- A screen reader receives the candidate's name and the number of lines through the existing `WidgetInfo`/status; no separate accessibility tree is introduced.

### 3.6. F6. Selection

- Clicking a highlighted chain selects **all** its lines:
  - project: `pick_up(members, mods)` (already takes a `Vec<Id>`);
  - sketch: `picked` is replaced/extended/reduced with the set of indices;
  - family editor: `Selection::apply(&members, How)`.
- Enter with an active highlight does what a click does; in a text field Enter works as before.
- Ctrl+click adds all lines of the chain; Shift+click removes all; the rules match ordinary `pick_up`/`Selection::apply`.
- A click without an active highlight selects one line, as before.
- Double click:
  - on a single line: the existing action;
  - on a chain: selects the chain; a special action (opening the contour editor and the like) does not start until the chain becomes a single element. This is a deliberate first-stage limitation.
- After selecting, the highlight goes; the selection shows the chosen lines. The next Tab starts its cycle from the current hover.
- Esc removes the highlight and resets the cycle without changing the selection.
- Properties for several selected lines shows `Multi-Select (N)` (the existing multi-select behaviour); editing one line's parameters is unavailable while several are selected.
- Undo: the selection itself is not an Undo step; a later delete/move of all selected lines is one step, as with ordinary multi-select.

### 3.7. F7. Sketches and contours

- In an open sketch Tab cycles the sketch's lines, not the model elements behind it.
- The chain is built from the current sketch's `Sketch.lines`; every `Of::*` (floor/roof/ceiling contour, shaft, ramp, filled region, profile, roof profile, form) uses the same mechanism.
- Contour corners (a rectangle, an L-shaped boundary) continue the chain; a closed contour is selected whole.
- Clicking a highlight replaces `picked` with the set of lines; Ctrl adds, Shift removes.
- Tab does not change `picked` before a click/Enter.
- `Sketch::line_at` remains for hover/single click; the chain is computed from its result, it does not replace it.
- `Walls' Outline` and lines taken with Pick Walls: the chain follows their geometry; the wall link (`picks`) is not lost.
- Lines with an error (`wrong`) may be highlighted; the error colour has priority, but the pre-selection outline remains visible.
- In a family's form sketch the behaviour is the same; form lines and reference lines are not mixed.
- A finished contour outside a sketch: individual lines are not selected; the chain is available only in edit mode.

### 3.8. F8. Family editor and guides

- `RefLine` (reference line): a chain by 3D ends and 3D tangents; only lines that really coincide in 3D within the tolerance are joined.
- `RefPlane` (reference plane): in a 2D view, a chain by the traces in the current view's plane when a line is also under the pointer; two planes whose traces coincide in plan but stand at different heights must not be considered joined in the 3D view. In a 2D view this is visually one line: treating them as joined by the trace is acceptable, but only in that view. With planes alone the existing `planes_under` cycling is kept.
- Form sketch lines (`SketchLine`): per F7.
- Selecting several `Picked`s is supported by `Selection`; the contextual tab `Modify | Multi-Select` and Properties `Multi-Select (N)` already exist.
- The existing Tab over `planes_under` (several planes on one another) is kept:
  - if a reference line is under the cursor, the line's chain has priority;
  - if only planes are there, the old plane cycling works;
  - if both a line and planes are there, first the line/chain, then the planes (or the other way round, but deterministically; a line first is recommended).
- Temporary alignment guides (`GuideLine`) are not selectable and do not enter the chain.
- In the family editor's 3D view, a `RefLine` chain; forms and their faces are a separate task.

### 3.9. F9. 3D

- Project, 3D view: a chain for walls, grid lines, runs and separators; detail lines are not visible in 3D and do not take part.
- Family editor, 3D: a `RefLine` chain.
- Sketch in 3D (`sketch3d.rs`): a chain of sketch lines by their 3D ends.
- Hover/hit is in screen pixels (`PICK`); connection geometry is in the model (mm).
- If a category's 3D selection is not supported yet, no chain is offered for it: do not pretend the element is selectable.
- 3D may be left to a second stage (see §10), but the 2D behaviour must not regress.

### 3.10. F10. Performance

**The candidate list is kept in `Canvas.chain_candidates` and rebuilt only when the cycle resets; the end index is built on the first Tab of the cycle.**

- The end index is built over the visible set of lines, not the whole model; it is cached.
- The cache is reset when the model, view, level, sketch, family, visibility filter or the `under` set changes.
- The chain is built through the index; every Tab must not be `O(n²)` and must not rebuild the whole scene.
- `CHAIN_MAX = 512`, candidates 64.
- Target: on a typical view Tab causes no noticeable lag; in a sketch of 10,000 lines the first calculation takes no more than one or two frames, later Tabs come from the cache.
- If a chain is truncated, the status says `Chain truncated at 512 lines`; silent truncation is forbidden.

### 3.11. F11. i18n, status, documentation, accessibility

- New strings only through `msg!`/`t()`; `cargo i18n update`, update `translations/ui/bimcraft-ui.pot`.
- Status: the number of lines in the chain (`Chain: 4 lines`); for a single candidate, its category and `id` (`Wall 100019`). The element's type is not shown in stage 1.
- Hint: `Tab: select the chain, Shift+Tab: previous`.
- On truncation, a separate string.
- Documentation: `docs/areas/desktop.md`, `docs/areas/views-and-graphics.md`: the Tab and chain behaviour; `README.md`'s keys section if needed.
- Accessibility: do not break egui focus; do not capture Tab in input fields; the status is announced by the existing means.
- Context menu: a right click on a highlighted chain selects it first, then opens the ordinary menu; there is no separate chain menu.

## 4. Behaviour by scenario (acceptance)

### S1. A rectangle of four detail lines

Given: 4 separate `DetailLine`s forming a closed rectangle.
The cursor on one line, Tab.
Expectation: all 4 are highlighted; the status is `Chain: 4 lines`; `selection` is empty/unchanged before the click; a click selects all 4; Properties shows a multi-selection.

### S2. An L-shaped chain of three lines

Given: three lines, two at a right angle, the third continuing one of them.
Expectation: Tab highlights all three (at a node of two lines the angle is allowed); Shift+Tab returns to the previous candidate; a click selects three.

### S3. A T junction

Given: a horizontal line with a vertical line ending in its middle.
Expectation: the horizontal line's chain does not include the vertical one; a click selects only the horizontal line (or its chain along its ends). The vertical line remains a separate candidate on the next Tab.

### S4. Branching of three lines

Given: three lines meeting at one point, two forming an almost straight line, the third at 90°.
Expectation: the chain follows the almost straight pair; the third is not included. If there is no smooth continuation, the chain stops on the current line; no branch is selected arbitrarily.

### S5. A floor contour in a sketch

Given: a floor's `Edit Boundary` with 4 contour lines.
The cursor on a line, Tab.
Expectation: all 4 are highlighted; `picked` does not change before the click; the click adds all 4 to `picked`; Finish builds the floor as before.

### S6. A closed contour drawn as one polyline

Given: the contour is one closed polyline.
Expectation: Tab highlights it alone; the click selects it; no segments are added again.

### S7. Family reference lines

Given: three `RefLine`s forming a triangle.
The cursor on one, Tab.
Expectation: all three are highlighted; the click selects three `Picked::Line`s; the tab is `Modify | Multi-Select`; Properties shows `Multi-Select (3)`.

### S8. Two chains crossing in the middle

Given: two independent chains crossing in the middle of their lines (not at their ends).
Expectation: one chain does not include the other's lines; Tab cycles the chains separately.

### S9. Hidden and locked lines

Given: a chain where some lines are hidden or locked.
Expectation: hidden lines do not take part; locked ones follow the ordinary selection rules; visible neighbours keep being cycled; no errors.

### S10. A text field

The cursor in an Offset/Width field, Tab.
Expectation: Tab switches the field/focus as before; no chain starts.

### S11. The cursor leaves

A chain is highlighted; the cursor moves further than `PICK`.
Expectation: the highlight and cycle are reset; `selection` is unchanged; on returning the first candidate is offered again.

### S12. Enter, Ctrl and Shift

A chain is highlighted; Enter selects all; Ctrl+click adds all; Shift+click removes all; Undo behaves as with ordinary multi-select.

### S13. Esc

A chain is highlighted; Esc.
Expectation: the highlight is removed, the cycle reset, `selection`/`picked` unchanged.

### S14. A wall and a wall chain

Given: three walls meeting at corners.
The cursor on a wall in `Modify`, Tab.
Expectation: the chain of walls by their axes is highlighted; a click selects all three. With a drawing tool active, Shift+Tab still cycles the wall's three face lines, not the chain.

### S15. A grid line and a detail line

Given: a grid line and a detail line along the same line, with coincident ends.
Expectation: they are different categories; a chain does not mix them. Tab cycles the grid line and the detail line as separate candidates, as in ТЗ-017.

### S16. The family editor's 3D view

Given: two `RefLine`s with a shared 3D end.
Expectation: Tab in 3D highlights both; a click selects both. If 3D selection does not support this type yet, no candidate is offered and the status does not lie.

### S17. A large sketch

Given: 10,000 lines, a chain of 200.
Expectation: the first Tab does not hang; later Tabs use the kept candidate list; the chain is not truncated; at 1,000 lines it is `Chain truncated at 512 lines`.

### S18. Selecting one line without Tab

The cursor on a line in a chain, a click without Tab.
Expectation: one line is selected, as before; a Tab afterwards can extend to the chain from the current hover.

## 5. Out of scope

- Changing geometry, the model, `Model::check`, IFC/RVT export or the file format.
- New core commands for selection; selection remains a UI operation.
- Selecting the **whole connected graph** with branches: a chain is a path, not a network. If the user needs the whole connected component, that is a separate mode/spec.
- T junctions and middle crossings as connections.
- Chains of wall faces, form edges and sub-elements; for a wall, only its axis.
- Temporary alignment guides (`alignment::GuideLine`): they are not selectable.
- Finished contours outside edit mode: individual lines are not selected.
- A complete rework of hover highlighting for every element.
- Automatic geometry healing, trim/extend, duplicate removal, healing imported-line gaps.
- Special double-click actions on a chain (opening the contour editor and the like): the first stage selects the chain, it does not open the editor.
- Group, link, workset and collaboration specifics beyond the ordinary selection rules.

## 6. Code map (landmarks)

| File / function | What was done |
|---|---|
| `crates/core/src/chain.rs` (new) | `ChainPoint`, `ChainEnds<P>`, `ChainLine<K, P>`, `Chain<K>`, `tangent_chain`, `tangent_chain3d`; the end index, duplicates, `closed`/`truncated`, unit tests. It knows nothing about the UI or the model. |
| `crates/core/src/curves.rs` | The semantics of `start`/`end`/`tangent` are unchanged; the chain adapter takes tangents through `tangent(domain().0/1)`. |
| `crates/core/src/model.rs` | `TOL` is used as `CHAIN_JOIN_TOL`; there are no new model fields. |
| `crates/core/src/lines.rs` | `DetailLine.curve` is the chain geometry; the structure is unchanged. |
| `crates/core/src/sketch.rs` | `SketchLine`/`Curve` are the sketch chain geometry; the structure is unchanged. |
| `crates/core/src/family/select.rs` | `Picked::Line(Guid)`/`Picked::Plane(Guid)` are the family chain keys; the structure is unchanged. |
| `crates/core/src/family/views.rs` | Added `Staged::lines_at`: every reference line under the cursor, nearest first. |
| `crates/core/src/render.rs` | `Drawing::pick_all` is unchanged; chain visibility is filtered by the set of owners of the drawn primitives. |
| `crates/ui-egui/src/chain.rs` (new) | `Kind`, `Candidate`, `plan_candidates`, `candidates`, `candidates3d`, `status`: Tab candidates by category and the status strings. |
| `crates/ui-egui/src/canvas.rs` | `Canvas.chain_candidates/chain_index/chain_active/chain_view`, `chain_members/chain_seed/chain_clear/chain_start/chain_advance/chain_track/chain_truncated`; Tab/Shift+Tab in `Modify`, highlight, click, `Enter`, `Esc`, status. |
| `crates/ui-egui/src/section.rs` | The chain of detail lines of the current section/elevation; Tab, highlight through `hover_lit`, click, `Enter`, `Esc`. |
| `crates/ui-egui/src/sketch.rs` | `lines_at`, `chain_lines`, `chain_*`, `chain_click`/`chain_enter`; `paint` takes the chain highlight; `picked` does not change before a click. |
| `crates/ui-egui/src/sketch3d.rs` | `paint` takes the chain highlight; `chain_tab`/`chain_track`/`chain_click` cycle and select the 3D sketch's lines. |
| `crates/ui-egui/src/editor/views.rs` | `chain_candidates/chain_index/chain_active/chain_view`, `chain_members/chain_clear`; the `RefLine` chain by 3D ends, `PRESELECT`, a line's priority over planes, the old `planes_under` cycling. |
| `crates/ui-egui/src/editor/select_box.rs` | `Selection` is structurally unchanged; `select_only`/`click_select` clear the highlight; a set of `Picked::Line`s is selected through `apply`. |
| `crates/ui-egui/src/editor/lit3d.rs` | The `RefLine` chain is highlighted in the family's 3D view; selection goes through `Selection`. |
| `crates/ui-egui/src/orbit.rs` | 3D chains of walls, grid lines, runs and separators by projected axes; Tab/Shift+Tab, highlight, click, Enter, Esc and a right click. |
| `crates/ui-egui/src/lib.rs` | `Enter` selects the plan/sketch/family chain; `Esc` clears it; the Tab priorities in fields, dimensions, faces, curtain walls and framing are preserved. |
| `crates/ui-egui/src/chain.rs` / status | `Chain: {n} lines`, `Chain truncated at {n} lines`, `Tab: select the chain, Shift+Tab: previous`; multi-select is the existing one. |
| `crates/ui-egui/src/tests/chain.rs` (new) | UI tests: plan, click, Esc, the pointer leaving, a single line, walls, categories, a sketch, family reference lines. |
| `translations/ui/*.po`, `translations/ui/bimcraft-ui.pot` | Updated with `cargo i18n update`; `cargo i18n check` passes. |
| `docs/areas/desktop.md`, `docs/areas/views-and-graphics.md`, `CLAUDE.md` | The Tab/chain description and the module maps; English. |

## 7. Tests (to add; run by CI/the user)

Core unit tests (`chain.rs` or `chain_tests.rs`):

1. `chain_of_four_lines_around_a_rectangle_is_all_four`
2. `chain_stops_at_a_t_junction_and_does_not_take_the_branch`
3. `chain_follows_the_straightest_line_at_a_three_way_joint`
4. `chain_ignores_a_line_crossing_in_the_middle`
5. `chain_includes_an_arc_tangent_at_its_end`
6. `chain_of_a_closed_polyline_is_itself`
7. `chain_dedupes_coincident_endpoints`
8. `chain_respects_the_cap_and_reports_truncated`
9. `chain_uses_the_join_tolerance`
10. `chain_of_a_disconnected_line_is_itself`
11. `chain_is_deterministic_for_the_same_input`
12. `chain_does_not_cross_categories` (at the adapter/filter level)

UI tests:

13. `tab_highlights_the_whole_detail_line_chain`
14. `click_on_a_highlighted_chain_selects_every_line`
15. `shift_tab_returns_to_the_previous_candidate`
16. `tab_in_a_sketch_picks_the_whole_contour`
17. `tab_in_a_family_selects_reference_lines_as_one_set`
18. `tab_in_a_text_field_is_not_swallowed`
19. `escape_clears_the_chain_without_changing_selection`
20. `moving_the_pointer_away_resets_the_chain`
21. `hidden_and_locked_lines_are_not_in_the_chain`
22. `status_names_the_chain_length`
23. `ctrl_click_adds_and_shift_click_removes_the_chain`
24. `chain_highlight_does_not_change_selection_or_undo`
25. `tab_on_a_single_line_still_works`
26. `tab_on_a_wall_keeps_the_face_cycle_while_drawing`
27. `tab_in_3d_family_chains_reference_lines` (if 3D supports it; otherwise a stated limitation)
28. `chain_of_walls_at_corners_selects_the_wall_run`

## 8. Definition of done

- In plans, sections/elevations, sketches and the family editor, Tab/Shift+Tab cycle candidates, and the first Tab highlights the chain of connected lines.
- A chain is built from shared ends; contour corners continue it; T junctions and middle crossings do not connect.
- At a node of three or more lines the chain does not branch: it follows the smoothest continuation or stops.
- Click/Enter select every line of the chain; Ctrl adds, Shift removes; before selecting, `selection`/`picked` do not change.
- A single click without Tab selects one line, as before.
- The chain highlight changes neither the selection, Properties nor Undo; the status shows the number of lines.
- Tab in text fields and dialogs is not captured; the existing Tab branches (wall faces, dimensions, curtain walls, framing, stairs) are not broken.
- Hidden, linked and unselectable lines do not enter the chain; locked ones follow the ordinary rules.
- The chain works for detail lines, sketch lines/contours, reference lines and planes (with a line under the pointer), walls/grid lines/runs, the project's and family's 3D views and the 3D sketch.
- `cargo check`, `cargo clippy` (without `--all-targets`), `cargo fmt --check`, `cargo i18n check` pass; tests are for CI/the user.
- Documentation and translations are updated.

## 9. Open questions / risks

1. **The term "tangent".** In this spec "tangency" means a shared end, and contour corners are allowed; strict smoothness (G1) applies only when choosing a continuation at a branch. If the user meant only G1 (corners break the chain), the rule F2.2 must change: it is one constant/branch.
2. **Branches.** A chain is a path; if the user expects "the whole connected component" (all branches), that is a separate mode. The current solution is safer for large plans.
3. **Guides.** If "guides" meant temporary alignment guides rather than `RefLine`/`RefPlane`, they are not selectable and are outside the task; this needs clarification.
4. **Walls and faces.** A wall chain follows the axes; a chain of faces/edges is a separate task. While drawing, the existing face cycling has priority.
5. **Groups.** If a line is in a group, a chain may conflict with group selection. First stage: groups are not broken, lines in groups are only single candidates; otherwise a separate decision.
6. **Imported geometry.** Gaps larger than 1 mm are not healed; a tolerance setting would be an extension if needed.
7. **3D.** Full parity in 3D may be expensive; the 2D behaviour must not regress.
8. **Performance.** An end index and a cache are required; on large sketches check that the first Tab does not rebuild the scene.
9. **Multi-select.** Check that Properties, the contextual tab, Delete and Undo work correctly with a set of lines, not one.
10. **Compatibility with ТЗ-017.** ТЗ-017 describes cycling individual elements; this spec adds a chain candidate. Do not duplicate candidate collection when implementing: extend the existing one while keeping the order and the specialised branches.

## 10. Implementation order (proposed)

1. **Core.** `chain.rs`: `ChainEnds`, `tangent_chain`, tests 1–11. No UI.
2. **Plan/section: detail lines.** The `Element::DetailLine` adapter, the category filter (test 12), `TabCycle`, the chain highlight, click/Enter, Ctrl/Shift, status, Esc. Tests 12–15, 18–25.
3. **Sketch and contours.** `SketchLine`, `picked` as a set, every `Of::*`, `Walls' Outline`, test 16.
4. **Family editor and guides.** `RefLine`, `Selection`, priority with `planes_under`, test 17; a `RefPlane` chain with a line under the pointer.
5. **Walls, grid lines, runs.** Axis chains, priority with `face_cycle`, test 28.
6. **3D.** `sketch3d`, `orbit`, family 3D; test 27.
7. **Documentation, i18n, final checks.** `docs/areas/*`, `translations/*`, `cargo i18n update`, `cargo check`, `cargo clippy`, `cargo fmt --check`.

## 11. Implementation state on 2026-12-06

### 11.1. What was done

- **Core.** `crates/core/src/chain.rs`: `ChainPoint`, `ChainEnds<P = P2>`, `ChainLine<K, P = P2>`, `Chain<K>`, `tangent_chain` (2D) and `tangent_chain3d` (3D points). The end index uses a cell-keyed `BTreeMap`, `closed`, `truncated`, deduplication of coincident lines, and a deterministic choice on a tie by key. Unit tests 1–11 from §7 are added.
- **Plan.** `Tab` in `Modify` builds candidates: the nearest line's chain, then the line alone, then the next line and its chain; non-linear elements underneath (a door, a window, a group, a dimension) remain candidates too and are cycled together with the chains. The chain works for `DetailLine`, `Grid`, `RefPlane` (its trace in plan), `Wall` (the axis, arcs included), `Beam`, `Pipe`, `Duct`, `Conduit`, `CableTray`, `RoomSeparator`. Categories are not mixed; only elements actually drawn in the view are considered (visibility/hidden categories), and linked elements do not take part.
- **Section/elevation.** The chain of detail lines, walls and runs of the current view (their axes through the section camera): `Tab`, highlight, click, `Enter`, `Esc`, status.
- **Sketch.** `Tab` cycles the sketch's lines and highlights a contour whole (a rectangle, an L-shape, a closed contour); `picked` does not change before a click/`Enter`; click/`Enter` select the set, Ctrl adds, Shift removes.
- **Family editor (plan/elevation/3D).** A chain of reference lines (`RefLine`) is built from their real 3D ends, so lines that coincide only in projection do not join. The highlight is `PRESELECT`; the selection goes through `Selection::apply` (`Multi-Select`). In 2D, `RefPlane` traces join the candidates when a line is under the pointer; the old cycling of reference planes lying on one another is preserved.
- **3D.** Project: walls, grid lines, runs and separators by their axes projected on screen. Family: a `RefLine` chain. 3D sketch: a chain of sketch lines. Tab/Shift+Tab, highlight, click, Enter, Esc and a right click work as in a plan.
- **Selection and state.** Click/`Enter` select all lines of the candidate; Ctrl/Shift work as in ordinary multi-select; `Esc` and the pointer leaving remove the highlight without changing `selection`/`picked`/Undo. Status: `Chain: N lines`, on truncation `Chain truncated at 512 lines`, with the hint `Tab: select the chain, Shift+Tab: previous`.
- **i18n and documentation.** The strings were added with `cargo i18n update`; `translations/ui/bimcraft-ui.pot` and `*.po`, `docs/areas/desktop.md`, `docs/areas/views-and-graphics.md` and the module maps are updated.

### 11.2. Conformance to F1–F11

| Item | State |
|---|---|
| F1. Pure builder | Fully implemented (`chain.rs`, `O(n log n + k log n)` per call). The index is built on the first Tab of a cycle; the candidate list is kept until the cycle resets. |
| F2. Connection rules | Implemented: a shared end, corners with two lines, a smooth continuation at 3+, T junctions and middle crossings do not connect, arcs/polylines/circles, the limit. Duplicates are suppressed by coincident ends and directions. |
| F3. Adapters | Plan: all the listed categories; section/elevation: detail lines, walls and runs; sketch: `SketchLine`; family: `RefLine` in 2D and 3D, `RefPlane` traces with a line under the pointer; 3D project: walls, grid lines, runs, separators; 3D sketch: its lines. |
| F4. Tab candidates | Implemented, separate from `Canvas.cycle`. Reset on a view change, the pointer/`under` set leaving, `Esc` or a selection. No more than 64 candidates. Line chains and the non-linear elements beneath them are cycled together: if the nearest is a line its chain comes first; if the nearest is a door/window/group Tab steps to the next element and the hovered one closes the cycle; the chains follow the single candidates (ТЗ-017). |
| F5. Highlight | Implemented: every line of the chain in the hover colour, selected lines stay in the accent colour; the status shows the number of lines and the hint. |
| F6. Selection | Click/`Enter` select the whole chain; Ctrl adds, Shift removes; an ordinary click without Tab selects one line. No special double-click action on a chain was added. A right click takes the chain before the menu opens. |
| F7. Sketch and contours | Implemented for the current sketch's lines; `line_at` is kept for hover/single click. `Walls' Outline` takes part as ordinary sketch lines. |
| F8. Family editor | `RefLine`: by 3D ends in plan/elevation and in 3D; `RefPlane`: a chain with a line under the pointer, the old `planes_under` cycling otherwise; temporary guides do not take part. |
| F9. 3D | Implemented: the project's 3D (`orbit.rs`), the family's 3D (`lit3d.rs`) and the 3D sketch. |
| F10. Performance | The limits `CHAIN_MAX = 512` and 64 candidates are respected; the candidate list is kept in `Canvas.chain_candidates` and is not rebuilt on every Tab, the end index is built on the first Tab of the cycle. There is no 10,000-line measurement. |
| F11. i18n, status, documentation | Strings go through `tf`/`t`, the status (category, type and id) and hint exist, the documentation and catalogs are updated. A right click on a chain takes it before the menu opens. Accessibility/egui focus are not captured: the Tab priorities in fields, dimensions, faces, curtain walls, framing and stairs are preserved. |

### 11.3. Acceptance scenarios S1–S18

| Scenario | State |
|---|---|
| S1. A rectangle of 4 `DetailLine`s | Implemented; a UI test covers highlighting and selecting all four. |
| S2. An L-shaped chain | Implemented by the rule "two lines: any angle"; no separate UI test. |
| S3. A T junction | Implemented; the core unit test `chain_stops_at_a_t_junction_and_does_not_take_the_branch`. |
| S4. Branching of three lines | Implemented; the unit test `chain_follows_the_straightest_line_at_a_three_way_joint`. |
| S5. A floor contour in a sketch | Implemented; a UI test covers `Edit Boundary` and selecting the contour. |
| S6. A closed polyline | Implemented; the unit test `chain_of_a_closed_polyline_is_itself`. |
| S7. Family reference lines | Implemented for plan/elevation; a UI test covers a triangle of three `RefLine`s. 3D: no. |
| S8. Two chains crossing in the middle | Implemented; the unit test `chain_ignores_a_line_crossing_in_the_middle`. |
| S9. Hidden and locked lines | Hidden lines do not take part (filtered by the drawn owners); locked ones follow the ordinary selection rules. No separate test. |
| S10. A text field | Tab is not captured in fields: the chain branch works only in `Modify` and after the specialised branches. |
| S11. The pointer leaves | Implemented; a UI test is added. |
| S12. Enter, Ctrl and Shift | `Enter`/click select the chain, Ctrl/Shift are passed to `pick_up`/`Selection::apply`; Undo is ordinary multi-select. No separate Ctrl/Shift UI test. |
| S13. Esc | Implemented; a UI test is added. |
| S14. A wall and a wall chain | Implemented for axes in plan; a UI test covers a rectangle of walls. While drawing, `Shift+Tab` still cycles the faces. |
| S15. A grid line and a detail line | Categories are not mixed; a UI test checks that the chain does not join the grid line and the detail line. |
| S16. The family editor's 3D | Implemented: a `RefLine` chain in the family's 3D view, selected by Tab/click. |
| S17. A large sketch | The algorithm is not quadratic and the limits are respected; the candidate list is cached for the cycle, with no separate index cache or 10,000-line measurement. |
| S18. Selecting one line without Tab | Preserved: without an active highlight a click selects one line. A UI test for a single line is added. |

### 11.4. Tests and checks

Added:

- core unit tests in `crates/core/src/chain.rs`: 11 from §7, including an arc, the tolerance, the limit, determinism and deduplication;
- UI tests in `crates/ui-egui/src/tests/chain.rs`: chain highlighting, click, `Esc`, the pointer leaving, a single line, a chain of walls, category separation, a sketch contour, family reference lines, a chain cycled together with the element beneath it, Enter on the highlighted candidate, a wall chain in 3D, Ctrl/Shift, a right click and a hidden line.

By the project rule the tests were **not run locally**; the test targets were checked for compilation (`cargo check --tests`), and the run is left to CI. The following passed locally:

```sh
cargo fmt --all -- --check
cargo check -p bimcraft-core --tests
cargo check -p bimcraft-ui-egui --tests
cargo clippy --workspace -- -D warnings
cargo i18n check
```

### 11.5. What remains (optional)

1. A 10,000-line performance measurement (F10); the candidate list is already cached for the cycle.
2. Additional UI tests for the family 3D view and the 3D sketch; the project's 3D view is covered by `tab_in_3d_chains_the_walls`, and Ctrl/Shift, a right click and a hidden line have their own tests.
3. A `RefPlane` chain when only planes are under the pointer stays the old `planes_under` cycling, which F8 allows; with a line under the pointer the chain works.
