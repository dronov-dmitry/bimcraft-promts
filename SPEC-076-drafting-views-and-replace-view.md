# SPEC-076. Drafting Views and Replace View: a free drawing view and replacing it with a callout

Status: **implemented** (2026-12-09, PR #789): the core and the egui front end, including the follow-ups from the
discussion; the Rune UI and a separate Replace View dialog are out of this iteration
Date: 2026-12-09
Project: BIMCraft 076 (a clone of `main`; the implementation and the PR are in `BIMCraft-076`)
Core: `crates/core/src/model.rs` (`Element`, `Model::view_name`, `Model::views`, `Model::view_named`,
`Model::plan_level`), `crates/core/src/commands.rs` (`detail_view` :20882, `place` :21839 (registration
:2020), `modify` :21357, `crop` :20972),
`crates/core/src/render.rs` (`detail_extent` :4482, `plan_extent`, `section_extent`, `view_angle` :1838),
`crates/core/src/sheet.rs` (`framing_in` :58, `size` :104, `footprint` :233),
`crates/core/src/drawing_plane.rs` (`DrawingPlane::of` :23), `crates/core/src/lines.rs` (`DetailLine` :259),
`crates/core/src/rebar_detail.rs` (the model of a view that draws itself)
UI: `crates/ui-egui/src/browser.rs` (:1571, :1603), `lib.rs` (`enum Sheet` :184, tabs :1977),
`paper.rs` (:178), `properties.rs`, `section.rs`; `crates/ui-rune/src/views.rs` (:364, :498), `discipline/`
Source: the task of 2026-12-09 — drawing a roof/parapet detail in BIMCraft (a section from a screenshot) without a model.
SPEC-028 deliberately excluded free 2D ("not a 2D editor: annotation over the model only"), so details that the model
does not have yet, or cannot express, go back to CAD.
DoD prerequisites: `ROADMAP.md:122` "Drafting views, detail components (2D families), legends — L";
`docs/section-views-plan.md:88,112` — "a drafting view is 2D only, culled by the lookup's tiles".
Related: SPEC-028 (Callout), SPEC-030 (annotation), SPEC-035 (sheets and tables), SPEC-058 (viewport rotation),
SPEC-075 (double-click opens a view), SPEC-028.
Task type: a new element, an extension of the `.bimc` format, new commands, two UIs.
Old projects are read without migration: `drafting` is a new serde tag, and no field is newly required.

> **In short.** BIMCraft has `detail_line`, `filled_region`, `text`, `dimension`, `repeating_detail`,
> `detail_group` and the Callout — but **all** annotation lives only in a view that looks at the model: a plan, a
> section, an elevation, or a fragment of one of them. There is nowhere to draw a detail "from scratch", without a
> model: the drawing has to be made in CADCraft, and the link "detail ↔ sheet ↔ model" is lost. What is needed is a
> **Drafting View** — a drawing view with its own 2D coordinate system that goes on a sheet, prints, and is later
> **replaced by a callout**, as in Revit's *Replace View / Replace View on Sheet*; plus a **Reference Callout**
> whose mark opens an existing drafting view (Revit's *Reference Other View*).

## 0. General working rules

1. The language of discussion is Russian; code, comments and interface strings are English. Window strings go through
   `msg!`/`t()`; catalogs through `cargo i18n update` and `cargo i18n check`.
2. Tests (`cargo test`, `nextest`, doctest) only when the user asks directly; CI runs them.
   Locally allowed: `cargo check`, `cargo clippy` (without `--all-targets`), `cargo fmt --check`,
   `cargo i18n check`. `cargo build` only when the user asks or through `scripts/debug.sh`.
3. Commits are atomic, per stages §5–§13; each leaves the workspace green.
4. No new dependencies; no `unsafe`.
5. Old projects open as they are; `deny_unknown_fields` on the new element, as on `RebarDetail`.

## 1. What exists today and what is missing

| Capability | Command (075) | Limitation |
| --- | --- | --- |
| Lines, fills, text, dimensions, repeating details | `detail_line`, `filled_region`, `text`, `dimension`, `repeating_detail`, `detail_group` | only in a view that shows the model |
| Section / elevation | `section`, `elevation` | cuts the model; an empty model gives an empty view |
| Callout | `detail_view` (Callout) | `parent` is required — a plan, a section or an elevation |
| View crop | `crop {view, region}` | plans, sections and elevations have it; there is no view of its own without a parent |
| A view that draws itself | `Element::RebarDetail`, `rebar_detail` | the picture is **computed** from the reinforcement; it is not drawn by hand |
| Sheet | `place`, `Viewport` | the view must be a plan, a section, an elevation, a schedule, a 3D view or a detail |
| Replacing a view on a sheet | — | none; delete the viewport and place another by hand, and its position is lost |

The result: to draw a detail that the model does not have (or cannot express — a membrane, gravel, a flashing,
pedestals under paving), the user goes to an external CAD. A drawing view living in the project is needed.

## 2. Goals

1. `Element::DraftingView` — a drawing view with its own 2D coordinate system (mm, 1 : 1), no parent and no model.
2. The `drafting_view` command: create, rename, change the scale/crop, duplicate, delete.
3. The existing annotation (`detail_line`, `filled_region`, `text`, `dimension`, `repeating_detail`,
   `detail_group`) works in a drafting view without changing how it is stored.
4. The view goes on a sheet (`place`), prints (PDF/SVG/PNG) and exports as an ordinary view.
5. **Replace View**: `replace_view {sheet, view, with}` changes the view in a given viewport, keeping its place,
   turn, scale policy and number; the replaced view stays in the project (as in Revit).
6. **Reference Callout**: a callout mark on a plan, a section or an elevation that opens an existing drafting view.
7. The Project Browser: a **Drafting Views** group; Properties, double-click, context menu.
8. Compatibility: old `.bimc` files open; plans, sections, elevations, Callouts and tables are unchanged.

## 3. Non-goals (v1)

- Not a general 2D editor "like AutoCAD": only BIMCraft's existing annotation tools.
- No Detail Components (2D families) or legends — those are separate tasks (`ROADMAP.md:122`).
- No parametric details and no "layer follows layer" rules.
- No automatic transfer of annotation from a Drafting View to a Callout on replacement (Revit does not transfer it either).
- No 3D geometry from a drawing, and no DWG import as a drawing (the existing `link`/`import` stays).
- No nested drafting views and no drafting view referencing another one (except a Reference Callout).

## 4. Key decision

**A Drafting View is an element of its own with its own 2D plane, not a "view without a model".**

| Option | Consequence |
| --- | --- |
| A sheet with 2D lines | no view in the browser, no scale, no replacement, cannot be reused |
| `DetailView` with `parent = None` | breaks the Callout invariant (a parent always exists); dimensions and `drawing_plane` expect a parent |
| **A separate `Element::DraftingView`** | its own extent, plane and scale; annotation already stores `view: Guid` and works as it is |

The view's coordinates are **mm at 1 : 1**: `p_paper = p_view / scale`, as in other views
(`sheet::framing_in`: `k = DENSITY / scale`). The view has no level, no `parent` and no north orientation:
`Model::plan_level(view) == None`, `render::view_angle(view) == 0`.
`drawing_plane::DrawingPlane::of` returns the **identity plane** for it:
`origin = [0,0,0]`, `right = [1,0,0]`, `up = [0,1,0]` — so `detail_line`, `filled_region`, `text` and
`dimension` work without a special case (today `of` returns `None` when there is neither a section nor a plan).

Annotation stays where it already lies: `DetailLine { view: Guid, .. }`, `FilledRegion { view, .. }`,
`Text { view, .. }`, `Dimension { view, .. }` — `view` points at the new element. The file format for annotation
does not change.

## 5. Stage A. Model and file

`crates/core/src/model.rs`:

```rust
/// A drafting view: a sheet of drawing of the project's own, in its own 2D coordinates, showing no model.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct DraftingView {
    pub name: String,
    /// The paper it stands for, 1 : `scale`; its coordinates are mm at 1 : 1.
    pub scale: f64,
    /// What it shows, mm in its own coordinates: south-west and north-east corners. None: everything drawn,
    /// with a margin (`render::drafting_extent`).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub crop: Option<[P2; 2]>,
    /// Its number for reference callouts and its title (`DR-01`), kept apart from its name.
    #[serde(default, skip_serializing_if = "String::is_empty")]
    pub number: String,
    /// What it hides and how it draws the rest.
    #[serde(default, skip_serializing_if = "Graphics::is_default")]
    pub graphics: Graphics,
}
```

- `Element::DraftingView(DraftingView)` — serde tag `"drafting"`, category `"drafting"`
  (`Element::category`, :4134; `category()` :4823 already turns `draftings` into `drafting`).
- `Model::view_name` (:10147) — the branch `Some(Element::DraftingView(v)) => Some(&v.name)`.
- `Model::views` (:10164) — add `"drafting"` to the category list
  (`["planview", "section", "elevation", "detail", "schedule", "panelschedule", "rebardetail", "view3d"]`).
- `Model::view_named` (:10196) — works through `views()` and `view_name`; no change.
- `plan_level` (:8351) — no branch; a drafting view does not belong to a level.
- `Model::check` — rules: the name is not empty and not longer than `MAX_TEXT`; `scale` is finite, 1…100,000
  (`graphics::SCALES`; a Callout of a fragment is 1…50); `crop` is two finite corners, `lo < hi`, within
  `MAX_COORD`; the number is at most 32 characters.
- Every exhaustive `match` on `Element` that lists `RebarDetail`/`DetailView` must know the new variant:
  `model.rs` (:3309, :3406, :3874, :4096, :4134, :8420, :8435, :9010, :12826), `commands.rs`, `render.rs`,
  `render/again.rs`, `sheet.rs`, `graphics.rs`, `drawing_plane.rs`, `align.rs`, `link.rs`, `export/mod.rs` (:100),
  both UIs. This is mechanical but a mandatory part of the stage.

Stage result: a project with a drafting view saves and opens; `elements` gives `kind: "drafting"`,
`category: "drafting"`, `name`, `scale`, `crop`, `number`.

## 6. Stage B. Rendering and extent

The new view does not project the model and does not build a scene: it draws annotation only.

- `render::drafting_extent(m, view) -> Option<[P2; 2]>` — two corners, like `render::detail_extent` (:4482):
  - with `crop: Some([lo, hi])` — the rectangle `[lo, hi]`;
  - with `crop: None` — the bounds of the view's annotation (`detail_line`, `filled_region`, `text`, `dimension`,
    `repeating_detail`, `detail_group` members) plus a 1000 mm margin;
  - an empty view — `[P2(-5000,-5000), P2(5000,5000)]` around the origin (so there is room to draw).
- `sheet::framing_in` (:58) — the branch
  `Element::DraftingView(_) => render::drafting_extent(m, view)?.into_iter().map(|p| turn(p, angle)).collect()`,
  as for `DetailView` (:68). This makes `sheet::size` (:104), `footprint` (:233), the free spot on a sheet and the
  "does it fit the paper" check work automatically.
- Rendering the view (`render`): annotation only, in the order "fills → lines → text → dimensions", by the same
  functions that draw annotation over the model; the background is paper. No model elements, no default material
  hatching.
- Crop: annotation outside `crop` is not drawn (as for a Callout); with `crop: None` everything is drawn.
- Cache: `render/again.rs` — a drafting view is invalidated by changes to its own annotation and its `crop`/
  `graphics`; model changes do not touch it (and vice versa). The "cache = full computation" oracle in CI.
- `view_angle` is 0; turning is possible only for a viewport on a sheet (`Viewport.angle`), as for all views.
- Printing/PNG/SVG through the existing sheet pipeline; a separate view (`render {view}`) also works.

## 7. Stage C. The `drafting_view` command

```json
{"command": "drafting_view", "params": {"name": "D-03 Roof edge — parapet", "scale": 5}}
```

- Parameters: `{name?, scale?, crop?, number?}`.
  - `name` — defaults to `Drafting 1`, `Drafting 2`… in the project's language (`msg!("Drafting")`), with no
    collision with existing view names (` 2`, ` 3`…).
  - `scale` — 1…100,000 (`graphics::SCALES`), **1** by default (the drawing is in mm at 1 : 1, and goes on paper at
    1 : 1 until a scale is given); a drafting view's scale is not limited to 1 : 50 — it is the view's scale, not a
    Callout's.
  - `crop` — `[[x,y],[x,y]]` or `null` (automatic).
  - `number` — defaults to `DR-01`, `DR-02`…; a view always has a number, because a Reference Callout shows it.
- Returns `{id, name, scale, crop, number}`.
- `modify {id, name?, scale?, crop?, number?}` — one undo step; changing `scale` moves viewports with
  `follow_scale: true` (the existing `sheet::follow_scale`); the others get a warning, as for a Callout.
- `duplicate {id, name?}` — a copy of the view **with its annotation**: every `detail_line`, `filled_region`,
  `text`, `dimension`, `repeating_detail`, `detail_group` whose `view` points at the source is recreated with the
  copy's `view`, in one undo step; names and numbers are new.
- Deletion — the ordinary `delete`: removes the view, its annotation and its viewports; Reference Callouts that
  point at it are removed with it (with a warning in the reply).
- `place {sheet, view: "D-03 Roof edge — parapet", at?}` — unchanged: the view goes on as an ordinary one, titled
  `<name>` and `1 : <scale>`.

## 8. Stage D. Annotation in a drafting view

Nothing changes in annotation — what changes is the context in which it is allowed.

| Command | What it does in a Drafting View | Limitation |
| --- | --- | --- |
| `detail_line` | point/polyline/arc/circle/ellipse/spline, `insulation`, `centre_mark`, `cloud` | coordinates are the view's mm |
| `filled_region` | closed loops, `type`, `line_style: null` | a model pattern is tied to the view's `pattern_origin` |
| `text` | a note with a `leader`, `type`, `angle` | `at` is the view's mm |
| `dimension` | between `detail_line`s of this view; `point` references | **only** detail lines and points: no levels, grids or model faces |
| `repeating_detail` | a detail group repeated along a line | groups of this view only |
| `detail_group` | a group of the view's 2D elements | placement outside a plan already works (SPEC-030) |

Checks:

- `view_param` already accepts any view by name/id; add a clear error "this is a drafting view, the model cannot be
  selected in it".
- `dimension` in a drafting view: `{id}` references are detail lines of this view; `point` and `endpoint` are points
  in the view's mm; an attempt to reference a wall/level/grid is refused, listing what is allowed.
- Picking: a click on the model in a drafting view selects nothing; selection is annotation only.
- Scale: `drafting` patterns are read on paper (as now), `model` patterns in the view's mm; text and dimensions scale
  with the view, as in a Callout.

## 9. Stage E. Sheets, printing, export

- `place` accepts a drafting view; `Viewport` does not change.
- The viewport title: the view's name and `1 : n` (the existing `viewport_title`).
- PDF/SVG/PNG of a sheet through the existing pipeline; a drafting view prints as it is drawn.
- `export {view}`/`{views}` works; IFC/GLB **skip** drafting views (there is no geometry).
- `schedule`s: drafting views do not appear in a sheet list or a view schedule (unlike sheets) — as in Revit.
- `link`: in a linked project, drafting views are neither drawn nor listed.
- `query_elements`/`elements`: `kind: "drafting"`, `category: "drafting"`, a count in `counts`.

## 10. Stage F. Replace View

```json
{"command": "replace_view",
 "params": {"sheet": "A3-01", "view": "D-03 Roof edge — parapet", "with": "D-01 Roof edge — parapet"}}
```

Semantics (as Revit's *Replace View* / *Replace View on Sheet*):

1. `view` must be on sheet `sheet` (or, without `sheet`, the single sheet it is on).
2. `with` is any project view except a Reference Callout; it must not already be on that sheet.
3. **The viewport is not recreated**: only `Viewport.view` changes. `at`, `angle`, `follow_scale` and
   `detail_number` are kept (if `with` is a section and the number is taken, the next free one is used).
4. If the replaced viewport has `follow_scale: false`, its scale is kept; if `true`, the new view's scale is taken
   (the existing `sheet::follow_scale` logic).
5. The source view **stays in the project** and becomes unplaced (as in Revit); its annotation is not touched.
6. `delete_source: true` deletes the source view with its annotation, but only if it is placed nowhere else (in
   BIMCraft a view is on one sheet, so after the replacement — nowhere) and no Reference Callout points at it;
   otherwise it is refused. Everything is one undo step.
7. Reply: `{sheet, from, to, at, scale, angle, warning?}`. Warnings (not refusals): the views' paper sizes differ by
   more than twice; the new view reaches past the paper; the new view has no scale (a 3D view, a schedule).
8. Undo is one step: it restores the previous `Viewport.view` (and the deleted source view with its annotation, if
   `delete_source`).

BIMCraft's limitation: a view is on **one** sheet (`place`), so a separate *Replace View* mode (on all sheets) is not
needed — this is *Replace on Sheet*. If a view is later allowed on several sheets, the command gets
`all_sheets: true`.

The reverse direction works with the same command: `replace_view {view: "D-01 …", with: "D-03 …"}` — the callout is
removed from the sheet and the drafting view takes its place (useful while the detail's model is not ready).

## 11. Stage G. Reference Callout

```json
{"command": "detail_view",
 "params": {"parent": "Level 1", "region": [[12000, 8000], [13500, 9500]],
            "drafting": "D-03 Roof edge — parapet"}}
```

- `detail_view` gets an optional `drafting` parameter (a drafting view's name/id). When it is given, a **reference
  mark** is created instead of a new view:
  - `DetailView` gets the field
    `#[serde(default, skip_serializing_if = "Option::is_none")] target: Option<Guid>`;
  - `parent`, `region`, `mark` are as for an ordinary Callout; the boundary and the mark are drawn by the same
    `render::detail_boundary`;
  - the mark's label is **this Callout's Number** (`D-03`), not the view's name; a reference callout's number is its
    own and is set, while its name comes from the target view and follows a rename of it;
  - such a mark has no window and no scene of its own: a double-click, a browser row and `View → Open` open the
    target drafting view;
  - `place` **refuses** to place such a mark on a sheet: the target view is placed instead;
  - deleting the mark does not touch the drafting view; deleting the drafting view removes its marks (all in one undo
    step);
  - `modify {region/mark}` works as for an ordinary Callout.
- `name` together with `drafting` is refused: the mark's name is the target view's. `number` is allowed and is
  **its own** (`D-…` is issued when not given); `scale` is not copied: a reference callout draws no fragment, so the
  target DraftingView may be at any scale (1 : 100, 1 : 200…), while the Callout keeps its own (1…50).
- With an existing Callout: `detail_view {id, drafting, number?, name?, scale?, region?}` — `drafting` switches it to
  another DraftingView (or `null` — a Callout of a fragment again); with `null` the name is made unique if a
  DraftingView holds it, and the scale is normalized to 1…50.
- If the project has no DraftingView, Properties shows a red notification when switching to **Drafting View** and
  does not change the mode.
- v1 limitation: `drafting` is a `DraftingView` only; a reference to a section/elevation/plan comes later (Revit's
  *Reference Other View* can do that too; the `target` field is ready for it).

## 12. Stage H. Interface

Implemented in egui (`crates/ui-egui`); Rune (`crates/ui-rune`) did not change in this iteration.

- **Creation**: `View → Create → Drafting View` (next to `Callout`), with the DraftingView icon. Options Bar:
  `Name`, `Scale 1:`; the scale is any of the project's (1…100,000).
- **Browser**: the **Drafting Views** group (next to `Callouts`), sorted by name; the view's tab is
  `Sheet::Drafting(Id)`. Context menu: `Duplicate`, `Delete`; **Place View** on a sheet lists drafting views too;
  `Duplicate View` opens the copy as a DraftingView.
- **Properties** of a selected drafting view: `View Name`, `Number`, `Scale 1 :`, `Crop View`; `Graphics`
  (hiding/overrides/template). No `Parent View`/`Region`.
- **Working in the view**: the tab opens on a double-click; the canvas uses the plan's tool machinery: a preview
  under the cursor, snapping to the view's detail lines, Enter and typed numbers, a double-click finishes a
  polyline, selection, a selection box, **Move/Copy/Rotate** and dragging the selection. Detail Line (line,
  polyline, arcs/circles through Draw), Text, Dimension (aligned/linear/angular/radial/diameter/arc length), Detail
  Group and Repeating Detail work.
- **Regions**: Filled Region and Masking Region are sketched in the drafting view (Sketch::paint/preview) and finish
  in `filled_region {view}`. **TextTable**, **Legend** and **Note Block** are placed in the view
  (`place_table_in_view`, commands with `view`).
- **Annotation Symbol**: on the Annotate tab, the **Annotation** panel with the **Annotation Symbol** button; the
  Options Bar chooses the family (category `annotation`) and its type; a click in a plan, a ceiling plan or a
  DraftingView places `annotation {family, type, view, at}`, with a preview of the family's symbol.
- **Reference Callout**: in the Callout tool's Options Bar — the **Reference a drafting view** checkbox, a list of
  drafting views and a **Number** field (the mark's own number). For a selected Callout, Properties has a
  **Reference** group with the **Shows: Callout / Drafting View** dropdown: in Callout mode — name, number and
  scale; in Drafting View mode — a second list of views, the name from the view, and **Number** editable. If there
  are no views — a red notification, and the mode does not change. Switching back to Callout makes the name unique;
  the "another view is already named" error no longer appears.
- **Unavailable tools**: the model tabs (Architecture, Structure, Plumbing, Electrical, Lightning, Data, Insert,
  Massing), Tag and the Spot tools are greyed in a DraftingView; a tool reached by a shortcut does nothing on a
  click and says that a plan/section/3D view is needed.
- **Replacing a view**: the `replace_view` command (Run Script/Find/MCP); there is no separate **Replace View…**
  dialog in the UI yet — see §19.3.
- Cursor and statuses: the same as in a Callout; an attempt to place a Reference Callout on a sheet says
  "place <view name> instead".

## 13. Stage I. i18n, documentation, tests

- Strings: **Drafting View**, **Drafting Views**, **Replace View…**, **Replace View on Sheet** (if it appears),
  **Reference Callout**, **Reference an existing drafting view**, **Delete the replaced view if it is on no other
  sheet**, **Crop**. `cargo i18n update`, `cargo i18n check` — green.
- Documentation: `docs/areas/views-and-graphics.md` — a "Drafting Views" section (coordinates, scale, sheet,
  replacement, Reference Callout); `docs/areas/looking-at-results.md` — how to check with commands; update
  `ROADMAP.md:122` (Drafting views → done; detail components/legends remain).
- Tests: a new `crates/core/src/drafting_tests.rs` (see §14), plus UI tests for the Replace View dialog
  (`crates/ui-egui/src/tests/`, `crates/ui-rune/.../tests.rs`), as for `rebar_detail`.

## 14. Test plan

1. `drafting_view` creates a view: `elements` — `kind: "drafting"`, `category: "drafting"`, name, scale 1,
   number `DR-01`; the second — `DR-02`.
2. Drawing: `detail_line` (including `insulation`), `filled_region`, `text`, `dimension` between two detail lines,
   `repeating_detail`, `detail_group` — all accepted; `render` is not empty.
3. `dimension` to a wall/level/grid from a drafting view — refused with a clear message.
4. Extent: an empty view — 10 × 10 m; after drawing — the drawing's bounds plus a margin; `crop` overrides.
5. `place` on a sheet: the title `<name>` and `1 : 5`; `footprint` = `crop / scale`; PDF/SVG/PNG are written.
6. Save/open: annotation, `crop`, `scale`, `number` and the viewport match; an old project without `drafting`
   opens, and saving it again adds no new fields.
7. `replace_view`: `Viewport.view` changes; `at`/`angle`/`follow_scale`/`detail_number` are kept; the source view is
   in the browser, not on the sheet; undo restores everything.
8. `replace_view` with `delete_source: true`: the view and its annotation are deleted; with a Reference Callout —
   refused; undo restores both.
9. `replace_view` onto a sheet where `with` already stands — refused; onto a nonexistent viewport — refused.
10. Reference Callout: the mark and the boundary on a plan; a double-click opens the drafting view; renaming the
    view changes the mark's label; `place` of the mark — refused; deleting the mark keeps the view; deleting the
    view removes the mark.
11. Scale: `modify {scale: 10}` changes the title and moves a viewport with `follow_scale: true`; a viewport with its
    own scale — a warning, not a change.
12. Regressions: plans, sections, elevations, Callouts, tables, 3D and schedules are unchanged; GLB/IFC contain no
    drafting views.
13. Performance: 1000 detail lines in one view — the first and the repeated (cached) render within the current plan
    profile; editing one line does not redraw the other views.
14. i18n: `cargo i18n check`; the Replace View dialog's strings are translated.
15. UI scenarios from §20 (Callout ↔ Drafting View switch, no drafting views, Annotation Symbol,
    Region/TextTable/Legend/NoteBlock in a DraftingView, Move/Copy/Rotate and drag, any scale) were checked by hand;
    there are no automated tests for them yet.

## 15. Acceptance criteria

- [ ] `drafting_view` creates a view, and it is visible in the browser in the **Drafting Views** group.
- [ ] `detail_line` (with `insulation`), `filled_region`, `text`, `dimension`, `repeating_detail` and
      `detail_group` work in it.
- [ ] The view goes on a sheet, prints to PDF/SVG and exports to PNG with its title and scale.
- [ ] `replace_view` changes the view on a sheet, keeping place/turn/number; the source view stays in the project.
- [ ] `delete_source` deletes the source view with its annotation when it is placed nowhere else.
- [ ] A Reference Callout opens the drafting view from a plan/section/elevation; deletions do not cascade
      needlessly.
- [ ] Old projects open without migration. The reverse is not true: an old build will not open a project with
      `drafting` elements (an unknown category is refused, the current format policy; the `min_reader` envelope is
      SPEC-065). The refusal must be clear, with no "silent" loss of the view.
- [ ] Tests §14, i18n, documentation. Tests are not run locally (project rule); CI is the check.

## 16. Risks and open questions

| Risk | Answer |
| --- | --- |
| "Why has the view no level/north?" | the drawing is not tied to the model; it is Revit's Drafting View |
| Two coordinate systems on replacement (view mm vs model mm) | annotation is not transferred; in v1 a replacement only changes viewport references |
| Many drawings → a heavy file | only annotation is stored; a cache per view revision |
| Someone expects Detail Components | §3, a separate task (`ROADMAP.md:122`) |
| A view on several sheets | today `place` puts a view on one sheet; when extended, add `all_sheets` |
| A Reference Callout to a section/elevation/plan | the `target` field is ready; the extension comes later |
| Default scale 1 : 1 vs 1 : 5 | 1 : 1: the drawing is in real mm; the scale is only for paper |
| An old build cannot open a project with drafting views | current policy: a new category is read by a new version; a clear refusal comes with the SPEC-065 envelope |

Open questions to the user:

1. Numbering drafting views: automatic `DR-01` (needed for a Reference Callout) or no number until a callout refers
   to the view?
2. Should annotation be transferred on `replace_view` (the default is no, as in Revit)?
3. Are Detail Components (2D families) and legends needed in this iteration or as separate SPECs?

   Answer: 2D families already exist in the project and must be placeable on a DraftingView; prepare a new SPEC for
   legends.
4. Should a drafting view appear in a view/sheet list? (I suggest: no, as in Revit.)
5. Allow a view on several sheets? (This decides whether an *all-sheets* Replace View mode is needed.) Answer: yes,
   make it possible for a DraftingView to be placed on different sheets.

> The answers to 3 and 5 are follow-ups: multi-sheet placement is **not** part of PR #789 (a view still goes on one
> sheet), and legends get a separate SPEC. The Annotation Symbol tool already places annotation families in a
> DraftingView.

## 17. Definition of Done

- [ ] `Element::DraftingView` in the model, the file, `elements`, and both UIs' browsers.
- [ ] `drafting_view` + `modify` + `duplicate`; cascade deletion.
- [ ] Rendering, extent, `drawing_plane`, sheet, printing, export.
- [ ] Annotation of all six commands works and is validated in a drafting view.
- [ ] `replace_view` keeps the viewport and follows the `delete_source` rules.
- [ ] Reference Callout (`DetailView.target`).
- [ ] UI: creation, properties, context menu, Replace View dialog, Reference switch.
- [ ] i18n, documentation, `ROADMAP.md`, tests §14 (CI).
- [ ] Old projects open without migration.

## 18. Order of work (atomic commits)

1. `model.rs`: `DraftingView`, the `drafting` tag, category, `view_name`, `views`, `check`, every `match`.
2. `render`: `drafting_extent`, the "annotation only" scene, the `again` cache; `drawing_plane` — the identity
   plane; `sheet::framing_in`/`size`/`footprint`.
3. `commands`: `drafting_view`, `modify`, `duplicate`, the deletion cascade, `elements`.
4. Annotation: `dimension` in a drafting view (references only detail lines/points), checks and error messages.
5. Sheet and printing: `place`, title, PDF/SVG/PNG, `export`.
6. `replace_view` + warnings + undo.
7. Reference Callout: `DetailView.target`, `detail_view {drafting}`, opening, deletions.
8. egui UI: group, `Sheet::Drafting`, properties, creation, Replace View dialog, Reference.
9. Rune UI: the same.
10. i18n, documentation, `ROADMAP.md`, tests, final `cargo fmt --check`/`clippy`/`i18n check`.

## 19. What was actually implemented (2026-12-09, `BIMCraft-076`)

The work was done in `BIMCraft-076` (a clone of `main`; `crates/core/src` matches 075). It builds:
`cargo check -p bimcraft-core -p bimcraft-ui-egui`, `--tests` for both; `cargo fmt --check` is clean;
`cargo clippy` — only the two pre-existing warnings in `editor/modify.rs`. Tests were not run locally (project rule);
CI — PR #789.

### 19.1. Core

- `model::DraftingView` (tag `drafting`, category `drafting`): `name`, `scale` (1…100,000), `crop`, `number`
  (`DR-01`…), `graphics`; `Middle`; checks in `Model::check` (name, scale, crop, number, name uniqueness).
- `Element::DraftingView` is carried through every `match`: `category`, `refs`, `view_name`, `views`,
  `level_of` (=None), `groups::kind_of`, `align`, `link`, `lenient::element`, `derived::RARE` and `DRAWING_SET`,
  `graphics` (the view's scale and graphics).
- `render::drafting_extent` (crop, else the annotation's bounds + 1 m; an empty view — 10 × 10 m around 0),
  `render::drafting_fit`, `render::drafting`, `render::drafting_at` — annotation only, no model.
  `sheet::framing_in` and `view_into` know the new view; `drawing_plane::of` — the identity plane.
- `commands`:
  - `drafting_view {id?, name?, scale?, crop?, number?}` — create/change (changing the scale moves viewports with
    `follow_scale`);
  - `duplicate_view` for a drafting view copies the view and **all** its annotation (lines, fills, text, dimensions,
    groups, repeating details, tables, symbols) and gives it a new `DR-…`;
  - `crop` knows a drafting view; `scale` too (any of the project's, 1…100,000);
  - `place` accepts it; `render {view}` draws it (`kind: "drafting view"`);
  - `delete` cascades to the annotation, viewports and reference callouts;
  - `replace_view {sheet?, view, with, delete_source?}`: changes `Viewport::view`, keeps `at`, `angle`,
    `follow_scale`, `detail_number`; warns about sizes/reaching past the paper; the source stays unless
    `delete_source` and nothing else holds it; one undo step (the engine rolls back on an error);
  - `detail_view {…, drafting}` — a reference callout (`DetailView::target`): a mark only, no view of its own;
    `place` of such a mark is refused; the name comes from the target view (following a rename), **Number** and
    scale are its own; `detail_view {id, drafting}` switches an existing Callout, `drafting: null` turns it back into
    a Callout of its fragment (with a unique name and a scale of 1…50). Deleting the view removes its marks.
- `render::detail_mark` writes the Callout's **Number** in the circle (a reference callout's own), not the view's
  name.
- `element_json`: `kind: "drafting"`, `crop`; for a reference callout — `target`, `target_id`, `target_name`.
- `export`: `Kind::Drafting`; IFC/GLB skip drafting views (there is no geometry).
- Dimensions in a drafting view: `dimension` with the drafting view's `view`, references only its detail lines or
  points; an attempt to reference the model is refused.

### 19.2. egui interface

- `Sheet::Drafting(Id)`: opening, tab, title, Properties, Graphics, export, zoom/fit, `open_sheet`, `shown`, the
  control port (`"drafting"`).
- `drafting.rs`: the view's canvas — pan/zoom and drawing; the tools, selection and preview are **the plan's**
  (`canvas::BimApp::click`, `preview_in`, `finish_detail_line`, `place_typed`): snapping, markers, the rubber line and
  dimensions show under the cursor as in a plan. Text, Detail Line (line, polyline, arcs/circles through Draw),
  Dimension (including angular/radial), Detail Group and Repeating Detail work; Enter finishes a chain and accepts
  typed numbers, a double-click finishes a polyline/spline. The view acts as a "flat level": snapping goes to its
  detail lines, and dimension commands get `view`. **Move/Copy/Rotate** work as in a plan: the tools (`MV`/`CO`/`RO`)
  through the same `click`/`place` (`move`, `copy`, `rotate` by `ids`/`by`/`about`), and dragging the selection
  through `flat_drag` (the move ghost, a selection box on empty paper, the move on release), as in a plan.
- Browser: the **Drafting Views** group (sorted by name, Duplicate, Delete).
- Ribbon: **View → Create → Drafting View** (next to Callout).
- **Place View** on a sheet lists drafting views too; `duplicate_view_of` opens the copy as `Sheet::Drafting`.
- Properties of a drafting view: `View Name`, `Number`, `Scale 1 :`, `Crop View`.
- `lang::category`: "Drafting View / Drafting Views".

### 19.3. What remains

- The **Replace View…** dialog in the UI (the `replace_view` command is available through Run Script/Find/MCP; there
  is no separate view-picking window).
- Rune UI: `crates/ui-rune` did not change (its own workspace, not part of the root build).
- Transferring annotation on `replace_view` is still out of v1.
- The tests in `crates/core/src/drafting_tests.rs` follow §14 and compile, but were not run locally; CI — PR #789.
- `cargo i18n update` was run and `cargo i18n check` is green; translations of the new strings were added to the
  catalogs.
- **Reference Callout** in the Options Bar and Properties is implemented (see §19.5–19.6); its earlier listing in
  §19.3 as remaining is obsolete.

### 19.4. Differences from the SPEC project

| SPEC project | Actually |
| --- | --- |
| `duplicate {id, name?}` | the existing `duplicate_view` was extended (it copies the annotation too) |
| `all_sheets` on `replace_view` | none: `place` puts a view on one sheet — this is Replace on Sheet |
| `sheet?` by default | the single sheet the view is on; otherwise a refusal asking for `sheet` |
| `Region` handles in Properties | `Crop View` (a checkbox/rectangle) in Properties; handles like a Callout's were not made in the egui canvas |

### 19.5. Follow-ups from the review (2026-12-09)

1. **Clicks.** The canvas now takes clicks through `BimApp::clicked_at` (as a plan: a quick click "on the move"
   counts too), and a "stuck" drag from a release outside the view is reset — a click on a selected line/Insulation
   is no longer lost.
2. **Scale.** `graphics_for`/`graphics_shown_for` return `DraftingView::scale`, so the bottom bar and Properties show
   and change the view's scale, not the project's.
3. **Tables and regions.** `TextTable`, `Legend` and `NoteBlock` are placed in a drafting view
   (`place_table_in_view`, commands with `view`); `annotation_view()` knows a DraftingView, so Filled/Masking Region
   start a sketch, are drawn on the canvas (`Sketch::paint`, `sketch_preview`) and finish in `filled_region {view}`.
4. **Unavailable tools.** The model tabs (Architecture, Structure, Plumbing, Electrical, Lightning, Data, Insert,
   Massing) are greyed in a DraftingView; Tag is greyed (it needs a plan); tools reached by a shortcut do nothing on a
   click and say "a plan/section/3D view is needed".
5. **Reference Callout in the UI.** In the Callout tool's Options Bar — the **Reference a drafting view** checkbox, a
   list of drafting views and a **Number** field (the mark's own number); the mark is created through
   `detail_view {drafting}` (it has no view of its own). For a selected Callout, Properties has a **Reference** group
   with the **Shows: Callout / Drafting View** dropdown: in Callout mode — name, number and scale as before; in
   Drafting View mode — a second list to pick the drafting view, the name from the view, and **Number** still
   editable (`detail_view {id, drafting}`). A double-click on the mark on a plan/section/elevation and a browser row
   open the Drafting View; the mark's name follows a rename of the view.

### 19.6. Follow-ups from the review (2026-12-09, second iteration)

1. **No drafting views.** When switching a Callout to **Drafting View** in Properties while the project has no
   DraftingView, a red notification "There are no drafting views: make one with View > Create > Drafting View first."
   is shown and the mode does not change. On the reverse switch (DraftingView → Callout) the name is made unique
   (with a suffix) if a DraftingView holds it — even when the Callout was created before the view; the "another view
   is already named" error no longer appears.
2. **The Callout circle shows Number.** `render::detail_mark` writes `number` in the circle (a reference callout's
   own number); the view's name is no longer drawn there. An empty number falls back to the view's name. A reference
   callout's scale is independent of the target view: linking to a DraftingView at 1 : 100 does not copy the scale
   and does not fail (a Callout of a fragment is still 1…50; on switching back the scale is normalized to that
   range).
3. **Any DraftingView scale.** The checks in `Model::check`, `drafting_view` and `scale` use the project's
   `graphics::SCALES` (1…100,000), not 1…50; the `Scale Value 1:` field accepts any value in the range.
4. **Annotation families.** On the Annotate tab, the **Annotation** panel with the **Annotation Symbol** button: the
   Options Bar chooses a family (category `annotation`) and its type; a click in a plan, a ceiling plan or a
   DraftingView places `annotation {family, type, view, at}`; the symbol is previewed from the family. The
   `annotation` command accepts both DetailView and DraftingView.

## 20. Functionality from the discussion, added to the SPEC

Below is what was requested in the chat after the first version of the SPEC and was not in it originally. Everything
listed (except what is marked "out of iteration") is implemented in PR #789.

| Requested | How it is done | Status |
| --- | --- | --- |
| A preview under the cursor and "the drawing mechanism of a plan" | The DraftingView canvas uses the plan's machinery: `BimApp::click`, `preview_in`, `found`/`snap`, `finish_detail_line`, `place_typed`; snapping, markers, the rubber line and dimensions show; Enter finishes a chain and accepts typed numbers, a double-click finishes a polyline/spline | done |
| Clicks must not be lost (including on a selected line/Insulation) | Clicks through `clicked_at` (a quick click "on the move"), and a "stuck" drag is reset when the button is released outside the view | done |
| Move/Copy/Rotate | The `MV`/`CO`/`RO` tools through the same `click`/`place` (`move`, `copy`, `rotate` by `ids`/`by`/`about`); a ghost, a selection box, and dragging the selection (`flat_drag`) | done |
| Switching a DraftingView's scale | `graphics_for`/`graphics_shown_for` return `DraftingView::scale`; the Scale bar and Properties show and change the view's scale | done |
| Any DraftingView scale | `Model::check`, `drafting_view`, `scale` — the project's `graphics::SCALES` (1…100,000), not 1…50 | done |
| Filled Region, Masking Region | `annotation_view()` knows a DraftingView; the region is sketched (`Sketch::paint`, `sketch_preview`) and finishes in `filled_region {view}` | done |
| TextTable, Legend, NoteBlock | `place_table_in_view` places them in the view (`table`/`legend`/`note_block` with `view`), and their editor opens | done |
| Unavailable tools greyed and not clickable | The model tabs, Tag and the Spot tools are greyed in a DraftingView; a tool reached by a shortcut does nothing on a click and says that a plan/section/3D view is needed | done |
| A Callout/DraftingView switch for a selected Callout | Properties → **Reference** → **Shows: Callout / Drafting View**; in Drafting View mode — a list of views, the name from the view, **Number** its own; `detail_view {id, drafting}` / `drafting: null` | done |
| No DraftingView — a notification | A red status "There are no drafting views: make one with View > Create > Drafting View first."; the mode does not change | done |
| DraftingView → Callout without a name error | The name is made unique (`free_view_name`), checking every view except the Callout itself; the "another view is already named" error is gone | done |
| The Callout circle shows Number, not the name | `render::detail_mark` writes `number` (a reference callout's own) | done |
| A Callout's DraftingView may be at any scale | The scale is not copied into the Callout; a reference callout draws only a mark, its scale is its own (1…50), the target view may be any | done |
| An annotation-family button on Annotate | The **Annotation** panel → **Annotation Symbol**; Family/Type in the Options Bar, a click places `annotation`, with a preview | done |
| The DraftingView icon | An L-shaped section with diagonal hatching and break lines, 16 and 32 px; the outline in the icon catalog | done |
| The "mojibake" UI problem | The icon texture cache is now permanent (ids are not reused by the font atlas). If the GPU backend still loses the font atlas, the window can be run on the processor: `BIMCRAFT_RENDERER=software` (Settings → Performance → Drawing = Processor) | done (a workaround for the GPU) |
| DraftingView in the browser/on a sheet | The **Drafting Views** group; **Place View** lists them; `Duplicate View` opens the copy as a DraftingView | done |
| i18n, documentation, tests | `cargo i18n update`, `cargo i18n check` green; `docs/areas/views-and-graphics.md`, `ROADMAP.md`; `crates/core/src/drafting_tests.rs` | done (tests not run locally) |
| A separate Replace View… dialog | The `replace_view` command exists; there is no view-picking window in the UI | out of iteration |
| Rune UI | `crates/ui-rune` did not change | out of iteration |

PR: https://github.com/IPedrax/BIMCraft/pull/789 (branch `dronov-dmitry:tz-076-drafting-view`). CI — Linux,
Windows, macOS, IFC and scripts.
