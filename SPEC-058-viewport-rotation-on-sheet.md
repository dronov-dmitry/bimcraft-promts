# SPEC-058. Turning a viewport on a sheet by a given or arbitrary angle

Status: **implemented** in `BIMCraft-058`; branch `tz-058`, PR #744
Date: 2026-12-06
Project: BIMCraft; branch `tz-058` from `main` (`f902289`), working copy `BIMCraft-058`
PR: https://github.com/IPedrax/BIMCraft/pull/744
Dependencies: none new; adds the optional field `Viewport.angle`
Related: `crates/core/src/sheet.rs`, `crates/core/src/render.rs`, `crates/core/src/model.rs`,
`crates/core/src/pdf.rs`, `crates/core/src/commands.rs`, `crates/ui-egui/src/paper.rs`,
`crates/ui-egui/src/properties.rs`, `crates/ui-egui/src/lib.rs`, SPEC-057 (sheet rotation).

Task type: additive model field + drawing + UI; `FORMAT` goes from 21 to 22; existing
commands gain an optional `angle`, and only a viewport changes meaning.

> **In short.**
>
> 1. `Viewport` gains `angle`: degrees counter-clockwise, default `0`, any finite angle
>    accepted, stored in `[0, 360)`.
> 2. The turn is about the viewport's middle (`at`): its contents and frame turn as one
>    rigid body. The view title (name, rule, scale) stays **horizontal** and sits under
>    the turned frame's bounding box.
> 3. `rotate {ids, about, angle}` for a viewport **adds** an angle (and, when `about` is
>    not its middle, moves `at` like any element); `modify {ids, angle}` sets an absolute
>    angle; `place {..., angle}` places a view already turned.
> 4. The turn is honoured by the sheet drawing, frame, paper fill, picking, dragging,
>    previews, `spot`/`off_paper`, PNG/SVG/PDF and printing. Raster views (sections, 3D)
>    are turned by a paint transform, without resampling or extra memory.
> 5. Properties offers `Rotation` (any angle) and quick buttons `0°`, `90°`, `180°`,
>    `270°`; the Rotate tool (`RO`) works on a sheet, and Space/Shift+Space adds ±90°.
> 6. Old files read as `0°`; `.bimc` files do not break; sheet rotation from SPEC-057
>    composes with a viewport's own turn.

## 1. The problem

A viewport on a sheet is currently only a view reference, a place and a scale:

```rust
pub struct Viewport {
    pub sheet: Guid,
    pub view: Guid,
    pub at: P2,
    pub scale: f64,
    pub follow_scale: bool,
}
```

- `sheet::frame_in` computes the view's frame through `framing_in` and puts it in paper
  coordinates without a turn: `(ox, oy)` is the top-left corner of the plain frame,
  `(w, h)` its size on paper.
- `sheet::draw_traced` draws a `PAPER` fill under the view as a rectangle, then
  `view_into` puts the contents at `(ox, oy)`, and the title sits under the frame's
  bottom-left corner.
- `rotate` in `commands.rs` only does `v.at = f(v.at)` for `Element::Viewport`: neither
  the contents nor the frame turn.
- `mirror` would technically work for a viewport (through `turned`), but a mirrored view
  on a sheet is meaningless: its text would be mirrored.
- `rows("viewport")` in Properties has `View Scale`, `Follow View Scale` and `Location`,
  but no `Rotation`.
- The Rotate tool (`Tool::Rotate`) works only in a plan: `paper.rs` handles
  `Tool::Modify`, `Tool::Text`, `Tool::Paste` and `Tool::ExportRegion`, not Rotate;
  `BimApp::middle()` does not know `Viewport`, so the centre remains `(0, 0)`.
- `footprint`, `spot`, `free_spot`, `automatic_center`, `off_paper` and `placed` treat
  a footprint as strictly axis-aligned.

In CAD/Revit, turning a view on a sheet is routine: a long section or plan is rotated by
90° to fit the sheet, and sometimes by an arbitrary angle to align with a frame or a
view direction. Without it the user has to turn the whole sheet (SPEC-057), which also
turns the title block and every other view.

SPEC-057 deliberately left the turn of an individual view outside **that** task ("the
turn is a property of the sheet"). SPEC-058 introduces exactly the viewport's turn.
The two are independent and compose: first the viewport in paper coordinates, then,
when `Sheet.rotation` is on, the whole sheet.

## 2. Goals

1. **Model.** `Viewport.angle`: degrees counter-clockwise, default `0`, any finite angle;
   commands normalise it to `[0, 360)`.
2. **Geometry.** Turn about `at` on paper; a view's contents and frame turn as one rigid
   body; the view's internal scale and geometry do not change.
3. **Title.** The view name, rule and scale stay horizontal and are placed under the
   bounding box of the turned frame; at `0°` exactly as today.
4. **Drawing.** `sheet::draw`/`draw_traced` turn:
   - the paper fill under the view (a polygon, not a `Rect`);
   - vectors (lines, fills, text) by rotating their points about the frame centre;
   - raster pictures (sections, 3D) through `Prim::Image.angle`;
   - they do **not** turn the title.
5. **Picking and mouse.** Picking, hover, box selection, dragging and previews work in
   the turned geometry; dragging moves `at` in sheet coordinates.
6. **Layout.** `footprint`, `spot`, `free_spot`, `automatic_center` and `off_paper` use
   the bounding box of the turned frame and of the horizontal title.
7. **Commands.** `place` accepts `angle`; `modify` sets an absolute `angle`; `rotate`
   adds an angle; `copy`/`mirror` of a viewport are refused with a clear message.
8. **UI.** Properties: a `Rotation` field (any angle) and `0°/90°/180°/270°` buttons;
   Rotate (`RO`) on a sheet: click-click, typed angle, Place Centre, Space/Shift+Space
   ±90°.
9. **Compatibility.** Old files read as `0°`; `FORMAT` 21 → 22; one Undo per change;
   tests, i18n, documentation.
10. **SPEC-057 compatibility.** When sheet rotation lands, it applies after the
    viewport's turn; `Prim::Image.angle` also serves it.

## 3. Non-goals

- Do not change a view's scale (`scale`, `follow_scale`) or its geometry.
- Do not turn individual model elements inside a view.
- Do not change the sheet rotation from SPEC-057 or its UI.
- Do not turn a view's title with its frame: the title stays horizontal.
- Do not turn notes, lines or regions drawn **on the sheet itself** (outside a viewport);
  they have their own rules. Rotate on a note turns it through `Note.angle`, as before.
- Do not add view cropping/clipping; the frame keeps its size and only its orientation
  changes.
- Do not change `Sheet`, `TitleBlock`, the title stamp, margins, printing or print sets.
- Do not change IFC, the 3D scene, schedules as data, schedules/tables or materials.
- Do not change the `.bimstd`, `.bimt`, `.bimf`, `.dxf` or `.ifc` formats.
- Do not add a `rotate_viewport` command: `rotate`/`modify`/`place` are enough.
- Do not add a "turn the title" setting: the behaviour is fixed.

## 4. Model

### 4.1. `Viewport.angle`

In `crates/core/src/model.rs`:

```rust
/// A view on a sheet: a level's plan, a section, an elevation, a schedule or a 3D view, its middle
/// `at` mm from the paper's bottom left corner, at 1 : `scale` (a schedule keeps its own size),
/// turned `angle` degrees counter-clockwise about `at`; `0`, as it is placed.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct Viewport {
    pub sheet: Guid,
    pub view: Guid,
    pub at: P2,
    pub scale: f64,
    /// Written only when it isn't 0.
    #[serde(default, skip_serializing_if = "is_zero")]
    pub angle: f64,
    #[serde(default = "yes", skip_serializing_if = "is_yes")]
    pub follow_scale: bool,
}
```

Requirements:

- `angle` is degrees counter-clockwise on paper (y up), like the model's other angles;
  `90.0` turns the view a quarter turn counter-clockwise.
- Any finite angle is accepted. Commands (`place`, `modify`, `rotate`) normalise it to
  `[0, 360)`:
  `fn normalize_angle(a: f64) -> f64 { a.rem_euclid(360.0) }` (and `-0.0` → `0.0`).
  A public function in `model.rs` (`pub fn normalize_angle`) keeps commands and UI in
  agreement.
- `serde(default, skip_serializing_if = "is_zero")`: an old file without the field reads
  as `0`; a new file without a turn does not change.
- `Model::check` accepts only a finite angle in `[0, 360)`; otherwise:
  `viewport {id}: rotation {angle}° isn't between 0° and 360°`.
- `FORMAT` goes **21 → 22** (see §9), because an older build would otherwise read the
  viewport without its angle (through `lenient` it would drop `angle`) and draw the view
  straight.

### 4.2. Meaning of the angle

- `at` is the middle of the **plain** frame and remains its middle after the turn.
- The turn is rigid, about `at`. The frame's paper size `w × h` does not change; only its
  orientation does.
- `angle = 0` gives exactly today's picture.
- `angle = 90` is a quarter turn counter-clockwise; `270` is clockwise.
- The view's own angle (true north, `View.angle` inside `framing`/`draw_at`) is already
  accounted for in the contents; `Viewport.angle` is added on top and does not replace
  it.
- The sheet angle (SPEC-057, `Sheet.rotation`) is another, outer turn of the whole sheet;
  it composes with `Viewport.angle`.
- The view title **does not turn**: it stays horizontal.

### 4.3. Geometry

Let `at = (cx, cy)`, the frame `w × h` (paper mm), the angle `a` (radians, CCW).
Matrix `R(a) = [[cos a, -sin a], [sin a, cos a]]`.

Corners of the turned frame:

```text
c(σx, σy) = at + R(a) · (σx · w/2, σy · h/2),   σx, σy ∈ {-1, +1}
```

Axis-aligned bounding box (AABB):

```text
W2 = (w · |cos a| + h · |sin a|) / 2
H2 = (w · |sin a| + h · |cos a|) / 2
box = [cx - W2, cy - H2, cx + W2, cy + H2]
```

Title (horizontal, as now: 5 mm to the name, 8 mm to the rule, 11 mm to the scale):

```text
title_left   = cx - W2 + ROOM
title_bottom = cy - H2
name   at (title_left, title_bottom - 5)
rule   from (title_left, title_bottom - 8), length ROOM + width(name) + 10
scale  at (title_left, title_bottom - 11)
```

`ROOM` and `UNDER` are the existing `sheet.rs` constants (10 and 15 mm).

Layout footprint (includes the title and its possible width):

```text
title_w = ROOM + max(width(name.to_uppercase), width(name) + 10, width(scale))
footprint = [
    cx - W2,
    cy - H2 - UNDER,
    max(cx + W2, cx - W2 + title_w),
    cy + H2,
]
```

For a schedule (`Schedule`/`PanelSchedule`) the title is the table's first row, so the
footprint is just `box`, as before.

Requirements:

- `sheet::frame`/`frame_in` remain the **plain** contents frame `(View, (ox, oy))`:
  `graphics.rs`, tests and drawing rely on them.
- Add `sheet::corners(m, id) -> Option<[P2; 4]>`: the four corners of the turned frame in
  paper mm, starting at the plain frame's top-left corner, clockwise in paper
  coordinates.
- Add (or keep private) `sheet::box_on_paper` / `footprint` with the angle.
- `sheet::size` does not change: it is the size of the view's paper, not its orientation.

## 5. Drawing

### 5.1. `sheet::draw_traced` overview

Today, for each viewport:

1. `frame_in` gives `(view, (ox, oy))`;
2. a `Prim::Fill` with the four corners `(ox,oy)..(ox+w,oy+h)` is put under the view;
3. `view_into` puts the contents at `(ox, oy)` and records indices in `drawn`;
4. the title is drawn under the frame.

The new scheme:

```rust
let (view, (ox, oy)) = frame_in(m, &work, vid)?;
let (w, h) = (view.width as f32, view.height as f32);
let center = (ox + w / 2.0, oy + h / 2.0);
let start = d.prims.len();

// 1. Paper under the view: an axis-aligned rectangle; step 3 turns it.
d.push(Prim::Fill {
    rings: vec![vec![(ox, oy), (ox + w, oy), (ox + w, oy + h), (ox, oy + h)]],
    color: PAPER,
});

// 2. Contents in plain coordinates.
let titled = view_into(&mut d, m, &work, &mut scene, vp.view, view, (ox, oy), &mut drawn);

// 3. Turn everything put down: the fill and the contents.
//    `rotate_from` takes the paper angle in degrees and converts it to the screen itself.
d.rotate_from(start, center, vp.angle);

// 4. Title: horizontal, under the turned frame's AABB.
//    A schedule and a panel schedule have none (`titled != Some(true)`), as now:
//    their title is the first row of the table, which is turned already.
if titled == Some(true) {
    draw_view_title(&mut d, m, vp, (ox, oy), (w, h));
}
```

Key points:

- `drawn` indices do not change: `rotate_from` transforms primitives **in place**, so
  `owners`, `parts`, `pens` and `subs` stay aligned with `prims`.
- The title and its rule are drawn **after** the turn and are not touched.
- `d.own(Some(vid))` is set before the fill, as now: a click anywhere over the turned
  frame picks the viewport.
- `d.part(Part::Projection)` and `d.weigh` are unchanged.
- `draw_view` (a view on its own, without a sheet) does **not** apply
  `Viewport.angle`: that is the view, not its instance on a sheet.

### 5.2. Turning primitives

Drawing coordinates are pixels with `y` down; paper is mm with `y` up. A turn on paper by
`a` degrees CCW is therefore a screen turn by `θ = -a.to_radians()` (radians, positive
looks clockwise on screen).

Add in `render.rs`:

```rust
impl Prim {
    /// This primitive turned `angle` radians about `about`, in the drawing's pixels
    /// (y down; a positive angle looks clockwise). Text carries its frame's angle;
    /// a picture carries its own (`angle`), so painters turn it exactly.
    pub(crate) fn rotated(self, about: (f32, f32), angle: f32) -> Prim { ... }
}
```

and

```rust
impl Drawing {
    /// Turns every primitive from `start` on about `about` (drawing px) by `paper_angle`
    /// degrees counter-clockwise on the paper; the drawing's y is down, so the screen angle
    /// is its negative. Owners, parts, pens and subcategories stay aligned with the primitives.
    pub(crate) fn rotate_from(&mut self, start: usize, about: (f32, f32), paper_angle: f64) { ... }
}
```

Precision requirements:

- with `paper_angle == 0`, `rotate_from` returns immediately and touches no primitive:
  `angle = 0` must match the previous picture pixel for pixel;
- for angles that are multiples of 90° (within `1e-12`), sine and cosine are snapped to
  `0`/`±1`, so 90°/180°/270° have no `6.1e-17` wobble and give exact coordinates; the
  same rule is used by `sheet::corners` and the AABB.

Rules by variant:

- `Fill`: every point of every ring turns.
- `Line`: every point; width, colour, dash and closed do not change.
- `Text`: `frame.at` turns, `frame.angle += angle`; `layout` and `k` do not change;
  `fallback` is turned recursively with the same `rotated`.
- `Image`: the picture's middle `(at + (w/2, h/2))` turns about `about`; `at` becomes the
  new middle minus `(w/2, h/2)`; `angle += angle`; `rgba`, `width`, `height` and `ink`
  do not change.
- `Prim::Text` already expands to its fallback in `points()`/`in_box`; after the turn the
  fallback makes those work without changes.

Sign test: a plan with an element that is above the centre on paper must end up **left**
of the centre after `angle = 90`, and **right** after `270`.

### 5.3. `Prim::Image.angle`

`Prim::Image` is currently only an axis-aligned rectangle:

```rust
Prim::Image { at: (f32, f32), width: u32, height: u32, rgba: Vec<u8>, ink: bool }
```

Add:

```rust
Prim::Image {
    at: (f32, f32),
    width: u32,
    height: u32,
    rgba: Vec<u8>,
    ink: bool,
    /// Radians about the picture's centre, as `NoteFrame::angle`: positive looks clockwise
    /// on the drawing (y down). 0 for a picture made unrotated.
    angle: f32,
}
```

Why not turn the pixels:

- a section or a 3D view on a sheet is already a raster; turning pixels at an arbitrary
  angle would need resampling and a copy up to 2× on each side (A2 at 600 dpi easily
  reaches hundreds of megabytes);
- a paint transform is exact, costs no memory and works the same in canvas, PNG, SVG and
  PDF;
- 90°/180°/270° produce no new pixels at all.

Required changes:

- every `Prim::Image` constructor gets `angle: 0.0` (in `render.rs`, `pdf.rs`, tests and
  `export/formats/mod.rs`);
- `Prim::moved` preserves `angle`;
- `Prim::points`/`corners` return the **turned** corners about the picture's middle;
- `Drawing::pick_all_of` for an `Image` inverse-turns the point about the picture's
  middle before `drawn_near` (see §5.5);
- `render::crop` preserves `angle`; on a sheet cropping already happens before the
  viewport's turn, so in practice it is `0`; if a crop ever meets a turned picture it
  must either refuse or work in the picture's local axes (see §14);
- `export/formats/mod.rs` (`restyled`/recolour) preserves `angle`;
- `render::svg` writes `<image ... transform="rotate({deg} {cx} {cy})"/>`;
- `render::raster` and `pdf.rs` add the turn about the picture's middle to the transform
  before `draw_pixmap`/`draw_image`;
- the canvas (`crates/ui-egui/src/canvas.rs`) draws a picture as a four-vertex textured
  `Mesh` with UV (0,0)…(1,1), `texture_id` and the tint colour, not as a `Shape::image`
  with an axis-aligned `Rect`; `retained.rs` uses the same `paint_prim`, so it needs no
  separate branch.

Checks:

- PNG/SVG/PDF: a picture turned by 90° covers exactly the same pixels as the turned
  rectangle and does not move neighbouring primitives;
- picking lands on the opaque part of a turned picture and not in the transparent corner
  of its AABB;
- `Prim::Image.angle = 0` changes no existing pixel.

### 5.4. Title

`draw_view_title` (or the code in place) replaces the current block:

- at `angle = 0` the coordinates match today's:
  `x = at.x - w/2 + ROOM`, `y = at.y - h/2`, name at `(x, y - 5)`, rule at `y - 8`,
  scale at `y - 11` (the same points as `d.view.mm((ox, oy + h))`, but directly in paper
  mm and without going through pixels);
- at `angle != 0` take `box` from §4.3: `x = cx - W2 + ROOM`, `y = cy - H2` (both paper
  mm), then the same 5/8/11 mm;
- name, rule and scale are **horizontal** (text angle 0);
- the title belongs to the viewport (`d.own(Some(vid))`), as now;
- a schedule's title is the table's first row; it turns with the contents because it is
  part of the table.

### 5.5. Picking, hover and box selection

- The `Prim::Fill` under the view becomes a turned polygon; `Drawing::pick` tests
  containment in it, so a click inside the turned frame picks the viewport and a click in
  an empty corner of the AABB does not.
- `Drawing::in_box`/`crossing` use `Prim::points`; after §5.2–5.3 they see the turned
  vertices.
- In `drawn_near` for a picture, the point must be turned by `-angle` about the picture's
  middle before sampling a pixel; otherwise a turned section/3D view is picked by its old
  coordinates.
- Hover/selection highlighting (`canvas::paint`) works on the same primitives, so it
  needs no separate code.
- A double click on a turned view opens it, as before.

### 5.6. Dragging and preview

`crates/ui-egui/src/paper.rs`:

- dragging a viewport still changes only `at` (`move {by}`); the angle is preserved;
- the drag preview currently draws an axis-aligned `Rect` (`sheet::frame` + `at.pos`).
  Replace it with the polygon from `sheet::corners`, shifted by `by` and mapped to the
  screen through `view.px`;
- the Rotate preview (when the tool is active) shows the frame turned by the current/typed
  angle; the title need not be drawn;
- `papers.drag` and `now` stay in paper mm, so the turn does not affect them.

## 6. Sheet layout

### 6.1. `footprint`

Change the signature to `footprint(m, view, scale, angle)` (or pass `&Viewport`) so it
accounts for the angle and the title width:

- for an ordinary view use the formula in §4.3;
- for a schedule use `box` without `UNDER` and without extending for a title;
- `placed(m, sheet)` passes each viewport's `v.angle`;
- `free_spot` receives the new view's angle; so do `spot`/`automatic_center`;
- `default_scale` for a 3D view also receives the angle and passes it to `free_spot`:
  `place {view: "{3D}", angle: 45}` without `scale` must choose a scale at which the
  turned AABB fits, not the axis-aligned one.

### 6.2. `off_paper`

`off_paper(m, sheet, view, scale, at, angle)` computes the footprint with the angle and
reports when the frame **or the title** reaches past the paper. The error/warning wording
keeps its meaning; it is useful to name the turn and the AABB size.

### 6.3. Behaviour

- `place` without `angle` is `0`, as now.
- `place {angle}` places an already turned view; free space is searched by the AABB.
- `modify {angle}` does not move the viewport; if it reaches past the paper after the
  turn, return a `warning`, not an error (as `place` does).
- The turn does **not** reflow neighbouring views automatically: the user moves them if the
  AABB grows.
- At `angle = 0` the footprint matches today's to the pixel/mm.

## 7. Commands

### 7.1. `place`

Add an optional parameter:

```text
angle?: number   // degrees, CCW, default 0
```

- normalise to `[0, 360)`; a non-finite number is an error, not `NaN` in the model (the
  same check as `num`/`point_req` elsewhere);
- `angle` is parsed **before** `default_scale` and `automatic_center`, so the scale and
  the free place are computed with the turned AABB already known;
- the default `at` is searched with the angle (AABB);
- `off_paper` is called with the angle;
- reply: `{id, at, scale, angle}`, with `warning` when needed;
- `azimuth`/`elevation` for 3D are unchanged.

### 7.2. `modify`

`modify {ids, angle}`:

- `angle` is an **absolute** angle in degrees; it is normalised;
- one `modify` is one Undo;
- for a pinned viewport `angle` is in `PLACED_BY`, so `unpin` is required first (existing
  behaviour, no change needed);
- if the viewport reaches past the paper, the reply carries a `warning`;
- `follow_scale` and `scale` are handled as before and do not conflict with `angle`.

### 7.3. `rotate`

`rotate {ids, about?, angle, copy?}`:

- `angle` is an **increment** in degrees CCW, as for every element;
- for `Element::Viewport`:
  - `let (at, angle) = turned(f, v.at, v.angle); v.at = at; v.angle = normalize_angle(angle);`
    `turned` already returns the absolute angle after the transform; with `about = at` the
    point stays in place;
  - when `about` is not the viewport's middle, the viewport turns about its own middle
    while its middle also orbits `about` — a rigid turn.
- if `about` is absent and `ids` holds exactly one viewport, `about = v.at` by default;
  otherwise `about` is required (as now);
- `copy: true` with a viewport is an error:
  `a viewport isn't copied: place the view again or rotate it`;
- `mirror` with a viewport is an error:
  `a viewport is turned, not mirrored: use rotate`;
- `rotate` with a mixed selection (a viewport and model elements not drawn on the sheet)
  is an error:
  `a viewport turns on its sheet, apart from model elements; rotate them separately`;
  this prevents turning the model about a paper point. A viewport and the sheet's own
  notes/lines can turn together: they share paper coordinates;
- `duplicate` (through `rotate copy`) must not reach `Model::check` with "view on one
  sheet already": the refusal must be explicit and clear;
- if the viewport (or its title) reaches past the paper after the turn, the reply carries
  a `warning`, as `place`/`modify` do;
- one call is one Undo;
- reply: `{rotated: ids}` (as now), plus `warning` when present.

### 7.4. `elements` and reports

- `elements` shows `angle` when it is not `0` (through `skip_serializing_if`);
- `sheet::size` and the viewport's other fields do not change;
- the `place`/`modify` reply includes the angle explicitly so an agent sees the result.

### 7.5. `Model::check`

- `angle` is finite and in `[0, 360)`; otherwise an error naming the number;
- `at`, `scale`, `sheet` and `view` are checked as before;
- the turn adds no new prohibition about being past the paper: that is a
  `place`/`modify` warning, not a model error.

### 7.6. Command documentation (`ALL`)

Update the descriptions:

- `place`: `angle?`, "its middle `at` … turned `angle` degrees counter-clockwise";
- `modify`: `angle` is the viewport's absolute angle;
- `rotate`: a viewport turns, `copy`/`mirror` are refused, `about` may be omitted for one
  viewport;
- `mirror`: a viewport is not mirrored.

## 8. Interface

### 8.1. Properties

Add to `rows("viewport")`:

```rust
("Graphics", "angle", msg!("Rotation"), Angle),
```

Behaviour:

- the field accepts any finite angle in degrees; `Enter`/focus loss sends
  `modify {angle}`; the value is normalised;
- show the angle to 0.001°, without trailing zeros (for example `45°`, `22.5°`, `270°`);
- beside (or right under) the row, quick buttons `0°`, `90°`, `180°`, `270°`; each sends
  `modify {angle: 0|90|180|270}` as one Undo; if the angle already matches, the button
  sends nothing (no empty Undo step);
- with several viewports selected, the field shows their common angle when it is the
  same; otherwise it is empty/`—`, and typing sets all of them;
- the buttons and field exist only for viewports (other categories have their own rows);
- a read-only session and a pinned viewport are handled by `Session` as usual.

Recommended implementation: a separate `viewport_rotation(ui, model, ids)` in
`properties.rs`, called next to `sheet_title_block`, plus the row in `rows("viewport")`.
Do not duplicate angle parsing: use the same `parse(Angle, …)`.

### 8.2. The Rotate tool on a sheet

`Modify > Rotate` (`RO`) must work when a sheet is active and the selection holds a
viewport (and/or sheet notes):

- when `Tool::Rotate { centre, start, place }` starts, the default centre is the `at` of
  the single viewport; with several, the AABB centre of their `at`s; for a note, its
  `at`. `BimApp::middle()` is extended with `Element::Viewport(v)` and
  `Element::Text(n)` under `matches!(self.sheet, Sheet::Paper(_))`, and only for
  viewports of the **active sheet** (`model.same(v.sheet, id)`);
- if the sheet's selection holds anything other than the sheet's viewports and notes,
  Rotate refuses with the existing message
  `select what to move, copy, rotate or mirror first`;
- the Options Bar (existing `rotate_options`): `Angle` (a number and Enter),
  `Place Centre`, `Copy` (disabled/refused for a viewport);
- interactively: the first click on paper sets the ray's start, the second its end;
  the angle is `atan2` in **paper mm** (y up) and is applied through `rotate` with
  `about = centre`;
- while choosing the angle, show a line from the centre to the cursor and a preview of
  the turned frame;
- `Esc` cancels, as in the other tools;
- **Space** with Rotate active on a sheet adds `+90°` and **stays** in the tool (it may be
  pressed repeatedly); **Shift+Space** adds `−90°`; each step is a separate Undo. Handle
  it only when focus is not in the Angle field and only for `Tool::Rotate` on a sheet,
  before the general Space handlers (otherwise Space acts as repeat/pan);
- after applying with the mouse or the typed angle, return to Modify; the selection is
  kept;
- in a plan Rotate works as before (regression).

### 8.3. Context menu (optional)

For a selected viewport one may add "Rotate 90° Counter-clockwise" and "Rotate 90°
Clockwise", calling `rotate` with `about = at`. This is convenience, not an acceptance
requirement; if added, use the existing `context.rs`.

### 8.4. Other

- Project Browser: name, number and tab do not change; the turn is an instance property.
- A double click on a viewport opens the view, as before.
- Dragging moves `at`; the angle is preserved.
- Status bar and hints use ordinary text; no new panel.
- `Sheet::Paper` caches nothing per angle separately: `papers.drawn` is already keyed by
  `(Arc<Model>, Id)` and redraws after `modify`.

## 9. Compatibility and migration

- `angle` is absent from an old file — it reads as `0`, and the sheet draws as before.
- `FORMAT` **21 → 22**:
  - update `FORMAT` in `model.rs`;
  - add a paragraph about 22 to the large `FORMAT` comment: a viewport may be turned
    (`angle`); an older build would refuse the file rather than draw the view straight;
  - add a comment in `Model::migrate` that there is no step: a file of 21 has no field,
    so it is `0`.
- An older build reading a 22 file must say "saved by a newer BIMCraft", not silently
  lose `angle`.
- If SPEC-057 has already landed and its `Sheet.rotation` adds a field without a
  `FORMAT` bump, this bump to 22 covers it too; if the branch already has another number,
  use the next free one and one bump for both fields.
- `.bimc`, autosaves and backups need no separate migration.
- IFC, 3D, schedules, specifications, print sets, `Sheet` and `TitleBlock` do not change.
- Read-only session: `place`/`modify`/`rotate` refuse through `Session`; the UI does not
  bypass it.
- Co-Work: `angle` enters the model delta automatically.

### 9.1. Composition with sheet rotation (SPEC-057)

When `Sheet.rotation` is on:

1. `sheet::draw` builds the sheet in unrotated paper coordinates;
2. every viewport is already turned by `Viewport.angle`;
3. then the whole `Drawing` is turned by `Sheet.rotation` (SPEC-057 §4.3).

`Prim::Image.angle` composes: `image.angle += sheet_screen_angle`. A viewport's title
turns with the sheet — expected, because the sheet itself is physically turned; at
`Sheet.rotation = 0` it is horizontal. `sheet::corners` stays in **unrotated** paper
coordinates: a front end or export applying `Sheet.rotation` must turn those corners too
(or take them from the already turned `Drawing`). In that case `room`/`off_paper` take
the paper size from `sheet.paper()` (SPEC-057), not from `paper(&sheet.size)`, so the AABB
is checked against the real page.

## 10. Test plan

### 10.1. Model and commands

1. A new viewport: `angle == 0`, no field in the JSON.
2. `modify {angle: 90}` — `angle == 90`; one Undo returns `0`.
3. `modify {angle: -90}` — `angle == 270`.
4. `modify {angle: 450}` — `angle == 90`; `angle: 360` — `0`.
5. `rotate {ids: [vp], about: vp.at, angle: 45}` — `angle == 45`, `at` unchanged.
6. `rotate {angle: 45}` again — `90`; `rotate {angle: -135}` — `315`.
7. `rotate` with `about` away from the middle — `at` orbits the point; `angle` grows by
   the same angle.
8. `rotate` without `about` for one viewport — centre is `at`; for several without
   `about` — an error (if that is not supported).
9. `rotate {copy: true}` with a viewport — a copy error.
10. `mirror` with a viewport — a mirror error.
11. `place {angle: 30}` — the viewport is `30` at once; `at` and `warning` use the AABB.
12. `place` without `angle` — `0`, the picture as before.
13. A broken file with `angle: 360`, `-1` or `inf` — `Model::check` refuses; the
    commands `modify {angle: 360}` and `{angle: -1}` normalise to `0` and `359`.
14. A pinned viewport: `modify {angle}` and `rotate` require `unpin`.
15. Saving `.bimc`: `angle: 45` is written and read back; `0` is not written.
16. A file without `angle` reads as `0`; `FORMAT` 22; an older build does not pretend it
    understood.
17. `move` preserves a viewport's `angle`; `scale_elements`/`clipboard` still refuse.
18. `rotate` with a mixed selection (viewport + wall/another model element) — an error;
    viewport + sheet note — allowed.
19. `rotate`/`modify`/`place` with an angle return a `warning` when the turned AABB or
    title reaches past the paper.

### 10.2. Drawing

20. `angle = 0`: `sheet::draw` matches the reference pixel for pixel.
21. `angle = 90`: an element that was above the centre is now left; the PNG pixel at the
    expected point is the view colour, at the old point `PAPER`.
22. `angle = -90`/`270`: the element is left/right by the sign rule.
23. `angle = 180`: the contents are upside down; paper dimensions are the same.
24. `angle = 45`: the frame's corners match `R(a)`, the AABB matches §4.3; the contents
    stay inside the turned quadrilateral.
25. The paper fill under the view is a turned polygon, not an axis-aligned `Rect`; the
    corner of the AABB is paper-free (the sheet background shows there).
26. The title is horizontal at `0/45/90/180/270`: its baseline/rule/scale are not
    slanted; at `0` it matches the previous title.
27. The title sits under the AABB: at `90` its `x/y` follow §4.3.
28. A long view name at `90` extends the footprint to the right and is not clipped.
29. PNG/PDF/SVG page width and height do not change with the viewport's angle.
30. A neighbouring viewport does not move or change pixels because the first one turned.

### 10.3. Raster: sections and 3D

31. `Prim::Image.angle = 0` changes no pixel.
32. A synthetic 2×1 picture, `angle = π/2`: pixels are transposed; the drawn size matches
    the turned rectangle, without resampling.
33. A section/3D view on a sheet at `90°` looks turned and is not shifted against its
    frame.
34. `Drawing::pick` on the opaque part of a turned picture returns its owner; on a
    transparent corner of the AABB it does not.
35. SVG contains `transform="rotate(...)"` for a turned picture; PDF/PNG show the same
    visible pixels.
36. `Prim::moved`/`restyled` preserve `Image.angle`.

### 10.4. Picking, mouse, preview

37. A click inside the turned frame picks the viewport; a click in an empty AABB corner
    does not.
38. Hover and highlighting match the visible turned frame and contents.
39. Dragging a turned viewport moves it on paper; the angle does not change; the preview
    is a turned polygon.
40. A double click on a turned view opens it.
41. `in_box` selects a turned viewport when the selection box covers it.

### 10.5. Layout

42. `place` of a new view at `angle = 45` searches by the AABB and does not overlap
    neighbouring views or the title block.
43. `off_paper` at `angle = 90` warns when the AABB or the title reaches past the paper;
    at `0` as before.
44. `modify {angle}` returns a `warning` when it goes past the paper, not an error.
45. `spot`/`free_spot` do not put a new view where a turned viewport's AABB already is.

### 10.6. UI

46. Properties of a viewport: `Rotation` exists; typing `45` + Enter gives `angle == 45`
    and one Undo; the `0/90/180/270` buttons work.
47. Several viewports: a common angle; typing sets all.
48. Rotate on a sheet: select a viewport, `RO`, type `30` + Enter — `30`.
49. Rotate on a sheet: two clicks on paper give an arbitrary angle.
50. Place Centre: turning about the picked point moves the viewport and changes its
    angle.
51. Space is `+90°`, Shift+Space is `−90°`; the tool stays active; each step is Undo.
52. Copy in Rotate is disabled/refused for a viewport with a clear message.
53. In a plan Rotate, Mirror and Move work as before (regression).
54. Dark/light theme and both profiles (BIMCraft/Rev): highlighting and preview are
    readable.

### 10.7. Export and regression

55. A sheet PDF with a turned viewport: the page keeps its size and the contents are
    turned; text/lines stay sharp (vector), raster is a transform.
56. Sheet PNG/SVG: paper dimensions stay the same; the turn is visible.
57. Printing a set with different angles: each sheet keeps its own angle.
58. A `.bimc` with angles opens; autosave/recovery keep the angle.
59. Old projects and sheets without angles look as before.
60. Del/Project Browser, Properties of other categories, 3D, IFC, schedules and
    specifications do not change.
61. `cargo fmt --check`, `cargo check --workspace`,
    `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`
    and `cargo i18n check` are green.
62. `hostile_params_never_panic_or_break_the_model` covers `place`/`modify`/`rotate`
    with `1e308`, `-1e308`, NaN-like strings and garbage.

## 11. Acceptance criteria

- [ ] `Viewport.angle` exists, serialises only when `!= 0`, and old files give `0`.
- [ ] `FORMAT` 21 → 22; migration has no step; an old build does not silently lose the
      angle.
- [ ] `Model::check` accepts `[0, 360)` and refuses the rest.
- [ ] `place {angle}`, `modify {angle}` and `rotate {angle}` work; one Undo per step.
- [ ] `copy`/`mirror` of a viewport are refused with clear errors.
- [ ] `sheet::draw`/`draw_traced` turn the frame, fill and contents about `at`.
- [ ] The title is horizontal under the AABB; at `0°` it matches the previous title.
- [ ] Raster views turn through `Prim::Image.angle`, without resampling.
- [ ] Picking, hover, `in_box`, dragging and preview work in the turned geometry.
- [ ] `footprint`/`spot`/`free_spot`/`automatic_center`/`off_paper` account for the angle
      and the title.
- [ ] Properties: `Rotation` field and `0/90/180/270` buttons.
- [ ] Rotate on a sheet: click-click, typed angle, Place Centre, Space/Shift+Space.
- [ ] PNG/SVG/PDF/printing show the turn; page dimensions do not change.
- [ ] Tests in §10; i18n; documentation; `check`, `clippy`, `fmt --check`, `i18n check`
      green.

## 12. i18n and documentation

### 12.1. Strings

- `Rotation` already exists in `translations/ui/*.po` (the component row); reuse it.
- `Angle:` already exists for Rotate; reuse it.
- The wrong-selection status on a sheet reuses the existing
  `select what to move, copy, rotate or mirror first`; no new msgid is needed.
- The quick buttons `0°`, `90°`, `180°`, `270°` are data, not msgids.
- Core errors (`a viewport is turned, not mirrored…`) are English, as core diagnostics
  are.
- If a separate hint "select a viewport or a sheet note to rotate" is wanted later, add
  it together with `cargo i18n update`.

### 12.2. Documentation

- `docs/areas/views-and-graphics.md`, the sheet/view section:
  - `Viewport.angle`, its sign and range;
  - turning about `at`, the horizontal title;
  - `Prim::Image.angle` and the lack of resampling;
  - `place`/`modify`/`rotate`;
  - composition with `Sheet.rotation` (SPEC-057).
- `docs/areas/desktop.md`:
  - viewport Properties: `Rotation`, buttons;
  - Rotate on a sheet, Space/Shift+Space, preview.
- `crates/ui-egui/CLAUDE.md`, the `paper.rs` line: viewport turn, preview and
  `sheet::corners`.
- If needed, `crates/core/CLAUDE.md` (the `sheet.rs`/`render.rs` line), without moving
  detail into the root `CLAUDE.md`.
- `README.md`/`ROADMAP.md`: the "viewports as windows onto their views" line may be
  refined, but it is not an acceptance requirement.

## 13. Implementation stages

1. **Model.** `Viewport.angle`, `normalize_angle`, `Model::check`, `FORMAT` 22 and the
   comment in `migrate`.
2. **Primitives.** `Prim::Image.angle`, `Prim::rotated`, `Drawing::rotate_from`,
   `points`/`pick`/`drawn_near`; primitive tests.
3. **Sheet drawing.** `draw_traced`: turned fill, contents turn, `draw_view_title` by
   AABB; `corners`.
4. **Layout.** `footprint`/`spot`/`free_spot`/`automatic_center`/`off_paper`/`placed`.
5. **Commands.** `place`/`modify`/`rotate`, refusals for `copy`/`mirror`/`duplicate`,
   `ALL` documentation.
6. **Export.** SVG/PDF/raster/canvas for `Image.angle`; PNG/SVG/PDF tests.
7. **UI.** Properties `Rotation` + buttons; `middle()`; `paper.rs` Rotate, preview,
   Space; tests.
8. **i18n/docs/final.** Strings, catalogs, documentation, full check run.

## 14. Risks and questions

| Risk | Answer |
|---|---|
| The title "should" turn with the view | SPEC decision: the title is horizontal and readable without turning the sheet; at `0°` it matches the previous title. Document it. |
| Turning a 3D/section view resamples pixels | `Prim::Image.angle` and the paint transform; pixels are not copied. |
| PNG/PDF/SVG diverge | One `Prim` and one angle; tests §10.2–10.3 cover all three outputs. |
| Picking does not match the picture | `drawn_near` inverse-turns the angle; test §10.3.34. |
| The AABB grows and views overlap | `footprint` by AABB + title; `spot`/`off_paper` and the `modify` warning. |
| The title is clipped at `90°` | The title width is part of the footprint by the formula in §4.3. |
| An old build silently loses the angle | `FORMAT` 22; an old build refuses the file instead of drawing it straight. |
| SPEC-057 and SPEC-058 conflict | Different levels: viewport inside paper, sheet outside; they compose; §9.1. |
| A too-large/negative angle | Normalise to `[0, 360)`; `check` refuses the rest. |
| Copying/mirroring a viewport | Explicit errors in `rotate`/`mirror`/`duplicate`; `clipboard` already refuses. |
| Pin/read-only | `angle` is in `PLACED_BY`; `Session` already refuses. |
| Cropping a turned picture | Cropping happens before the viewport's turn; `crop` preserves `angle` and is not called on a turned sheet. |
| Sheet performance | The turn is O(primitives), without rasterisation; `papers.drawn` is already keyed by the model. |
| Several viewports selected | The AABB centre by default; `Place Centre` sets its own; each gets the same delta. |
| Text inside the view | Turns with the contents (fallback and frame.angle); the title does not. |
| A schedule on a sheet | The table and its title turn as contents; there is no separate title. |

## 15. Definition of Done

- [ ] `Viewport.angle` and `normalize_angle`; `FORMAT` 22; `Model::check`.
- [ ] `sheet::corners`; the frame, fill and contents turn in `draw_traced`.
- [ ] Horizontal title by AABB; `0°` is byte-for-byte the previous picture.
- [ ] `Prim::Image.angle`; canvas/PNG/SVG/PDF; picking turned pictures.
- [ ] `footprint`/`spot`/`free_spot`/`automatic_center`/`off_paper`/`placed` with the
      angle.
- [ ] `place`/`modify`/`rotate`; refusals for `copy`/`mirror`/`duplicate`.
- [ ] Properties `Rotation` + `0/90/180/270`; Rotate on a sheet; Space/Shift+Space.
- [ ] Drag and Rotate previews use a turned polygon.
- [ ] Tests in §10; i18n; documentation; `check`, `clippy`, `fmt --check`, `i18n check`
      green.

## 16. Implementation in `BIMCraft-058`

Implemented on 2026-12-06 in branch `tz-058` (commits `7e3aaa7` — feature, `8949105` —
i18n catalogs), PR #744.

### 16.1. What was done

- `Viewport.angle` (`[0, 360)`, CCW), `normalize_angle`, the `Model::check` rule,
  `FORMAT` 21 → 22 and a `migrate` comment (no step).
- `Prim::Image.angle`, `Prim::rotated`, `Drawing::rotate_from`,
  `Prim::points`/`Image::corners`, `drawn_near` picking, PNG/raster, SVG, PDF and the
  canvas (textured mesh) — turning without resampling.
- `sheet::corners`; the fill and contents turn in `draw_traced`; the title is horizontal
  by AABB; `footprint`/`spot`/`free_spot`/`automatic_center`/`off_paper`/`placed`/
  `default_scale` receive the angle.
- `place {angle}`, `modify {angle}` (normalisation, `warning`), `rotate` (adds an angle,
  `about` may be omitted for one viewport), refusals for `copy`/`mirror`/`duplicate` and
  for a selection mixed with the model.
- Properties: the `Rotation` row and `0°/90°/180°/270°` buttons; Rotate on a sheet
  (click-click, Options Bar, Place Centre, Space/Shift+Space), a preview of the turned
  frame; `BimApp::middle` knows a viewport and a sheet note.
- Documentation: `views-and-graphics.md`, `desktop.md`, `crates/ui-egui/CLAUDE.md`;
  `README.md` updated to `FORMAT` 22.
- Tests: `sheet.rs` — `a_viewport_turns_about_its_middle` (a turned plan's pixel) and
  `a_viewport_angle_is_normalized`; `render.rs` —
  `a_turned_picture_keeps_its_middle`; `tests/sheets.rs` —
  `a_viewport_turns_in_properties_and_by_rotate`.
- No new msgid was needed: the wrong-selection status reuses
  `select what to move, copy, rotate or mirror first`; `Rotation`/`Angle:` are already
  translated.

### 16.2. Deviations and limitations

- The view title stays horizontal — as fixed by this SPEC.
- The `Copy` button in the Options Bar is disabled on a sheet; the command refuses anyway.
- `Sheet.rotation` from SPEC-057 is **not implemented** in this branch: §9.1 describes the
  composition for the future, but it cannot be verified in `BIMCraft-058`.
- The full §10 test plan is not implemented in full; the targeted tests in §16.1 were
  added. The remaining §10 items stay as the acceptance plan.
- `copy`/`mirror` of a viewport are refused in the UI and in the commands; `clipboard`/
  `scale_elements` already refused before.

### 16.3. Checks

- `cargo fmt --all --check` — passed.
- `cargo check -p bimcraft-core -p bimcraft-ui-egui --tests` — passed (tests were
  compiled, not run).
- `cargo clippy -p bimcraft-core -p bimcraft-ui-egui -- -D warnings` — passed (without
  `--all-targets`, by the project rule).
- `bimcraft-i18n check` — passes after the catalog update (`8949105`); the first CI run
  failed exactly on stale `#:` references in `bimcraft-project.pot`/`bimcraft-ui.pot`
  after lines moved.
- Tests were not run (project rule).
- `scripts/debug.sh --non-interactive` with `BIMCRAFT_DIR=BIMCraft-058` started but failed
  writing `target/debug/deps/libbimcraft_core-*.rmeta` (`No such file or directory`).
  That is an infrastructure error of the `target` directory/cache, not a compile error:
  `cargo check` and `cargo clippy` pass.
- CI PR #744: the first run `47692402086` had `Linux` fail on `cargo i18n check`;
  `Scripts and workflows` passed. Fix `8949105` was pushed. The new run had not been
  registered by GitHub at the time of writing (`no checks reported`).
