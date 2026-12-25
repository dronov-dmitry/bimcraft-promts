# SPEC-087. Parallel and axonometric 3D views on sheets

- **Number:** SPEC-087
- **Date:** 2026-12-15
- **Status:** draft, implementation required
- **Base:** `BIMCraft-085` (`FORMAT 23`)
- **Source:** Issue #809 (`davedacrack`, 2026-12-11), item 2 and the author's clarifying comment of the same day:
  parallel mode formally exists but ignores the camera/direction, section box and sheet framing
- **Related:** Issue #809 (other items — SPEC-086, SPEC-088, SPEC-089), `docs/areas/views-and-graphics.md`,
  SPEC-076 (drafting views), BCF (`crates/core/src/bcf.rs`, `export/formats/coordination.rs`)
- **Task type:** 3D camera/projection + sheets/PDF + UI; the `View3D` schema is extended with one optional field
  (`oblique`), `FORMAT` is bumped 23 → 24 (in this branch; when merged sequentially with SPEC-088/089 — the next free
  number, with an empty migration step).

> **In brief.** Fix the parallel (orthographic) mode of a 3D view and provide full axonometry:
>
> 1. **A parallel camera respects the camera.** If `View3D` has a `camera` (`eye` → `target`) and
>    `perspective.on == false`, the view direction comes from `eye` → `target`, not from the fixed
>    `azimuth`/`elevation`. Currently `view3d::placed_camera` has no branch for `(camera = Some, lens = None)` and
>    returns `None`, and `camera_of` substitutes a fitted camera by `azimuth/elevation` (default −45°/30°), so the
>    camera position/target are ignored.
> 2. **Section box/crop is honored everywhere.** View framing (sheet, PNG, PDF, UI GPU, BCF) computes bounds from
>    the actually visible geometry: `Look::shows` + clipping by `section_box`/`scope_box`/`crop`; in parallel mode
>    the section box cuts exactly like in perspective, and the **viewport size on a sheet follows the cropped
>    content**, not the whole model. Currently `sheet::framing_in` for `View3D` calls
>    `camera_in(v.azimuth, v.elevation, …, …)` and ignores `camera`, `parallel_frame` and the section box — hence the
>    huge viewport 0.82 × 0.77 m for a 0.10 m building at 1:200.
> 3. **Chosen axonometric direction.** A new `axonometric` command (and an extension of `camera`): `isometric`
>    (isometric direction, axes with equal foreshortening), `free` (arbitrary `azimuth`/`elevation`), `military` and
>    `cavalier` (oblique military and cavalier projections with explicit formulas below). Presets are stored in the
>    view and survive reopening.
> 4. **A camera is parallel right away.** `camera {…, parallel: true}` creates/updates a camera with
>    `perspective.on = false`; `perspective {on: false}` after `camera` keeps the camera direction (currently the
>    direction is lost).
> 5. **Sheet and PDF.** An axonometric view is placed on a sheet (`place {sheet, view, scale}`) at scale 1 : n (the
>    viewport size = projection of the cropped content × k + the existing `ROOM` margins), exported to PDF (vector/bitmap
>    picture of the view as now, but at the right size) and PNG/SVG.
> 6. **Compatibility.** Perspective views, the default orthographic `{3D}`, BCF perspective and existing sheets without
>    axonometry do not change; `FORMAT` 24 with an empty migration.

## 0. General rules of work

1. Communication language is Russian; code, code comments, command names/JSON keys and core diagnostics are English;
   UI strings go through `t`/`tf`/`tc`/`msg!`/`ui_msg!` and `translations/` catalogs.
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** in this task without the user's direct request
   (`~/.config/opencode/rust-rules.md`). Allowed checks: `cargo fmt --check`, `cargo check`, `cargo clippy` (without
   `--all-targets`), `cargo i18n check`. CI runs the tests.
3. No new dependencies; no `unsafe`; the renderer (`tiny-skia`, GPU shaders) is reused.
4. Repository documentation (`docs/`, `README.md`) is English; this SPEC is a personal document.
5. Atomic commits: core camera/projection, framing/sheets/PDF, commands/format, UI, documentation; every commit leaves
   the workspace buildable.

## 1. Actual state on `BIMCraft-085`

### 1.1. What exists today

| Layer | Where | Current state |
|---|---|---|
| 3D view model | `crates/core/src/model.rs` (`View3D`, `ViewCamera`, `Perspective`, `ParallelFrame`) | Fields: `name`, `azimuth`, `elevation`, `graphics`, `section_box`, `perspective: Option<{lens, on}>`, `camera: Option<{eye, target}>`, `parallel_frame: Option<{target, height}>`, `display`, `work_plane`, `background`, `scope_box`. Default `{3D}`: `azimuth = -45`, `elevation = 30`, `perspective = None`, `camera = None`, `parallel_frame = None`. |
| Perspective | `Perspective::lens()` | `None` if `perspective` is absent or `on == false`; otherwise `Some(lens)`. `lens: Option` in `view3d::Camera`: `None` = parallel view, `Some` = perspective. |
| `view3d::Camera` | `crates/core/src/view3d.rs` | `axes()` builds `back/right/up` from `azimuth/elevation`; `Projector::at()` supports both modes (`eye: None` — parallel, `Some` — perspective); `Camera::at(eye, target, lens, w, h)` builds perspective (converts the direction to `azimuth/elevation`, computes `scale = f/d`). |
| Stored camera/parallel frame | `view3d::placed_camera(v, w, h)` | `match (v.camera, v.lens(), v.parallel_frame)`: `(Some(cam), Some(lens), _)` → `Camera::at`; `(_, None, Some(frame))` → parallel camera by `azimuth/elevation` with `scale = height / frame.height`, `target = frame.target`; otherwise `None`. **There is no branch for `(Some(cam), None, _)`.** |
| View camera for drawing | `view3d::camera_of(m, v, scale, room, look)` | First `camera_in(m, v.azimuth, v.elevation, scale, room, look)` (fit over the whole model), then `placed_camera(v, fitted.width, fitted.height).unwrap_or(fitted)`. In parallel mode with a camera `placed_camera` → `None`, and the fitted camera by fixed `azimuth/elevation` is returned. |
| Camera fit | `view3d::camera_in(m, azimuth, elevation, scale, room, look)` | Takes `solids(m)` filtered by `look.shows(owner)`, projects **all** their corners and computes `extent`; **does not take `look.section_box()` into account** (nor scope box/crop clipping), so the viewport on a sheet equals the bounding box of the whole model. |
| 3D commands | `crates/core/src/commands.rs`: `camera`, `perspective`, `section_box`, `orient_to_view`, `graphic_display_options`, `background` | `camera {view?, eye, target, lens?, name?}` **always** sets `perspective = Some({lens, on: true})` and returns `"perspective": true`. `perspective {view?, on?, lens?}` turns perspective on/off; with `on: false` `camera` is kept, but ignored in parallel mode. `section_box` turns on/sets the box; `orient_to_view` turns a 3D view to a plan/section/elevation/another 3D and may turn the section box on. |
| Sheet, viewport, PDF | `crates/core/src/sheet.rs` (`framing_in`, `size`, `frame_in`, `draw_view`, `draw_sheet`…), `crates/core/src/export/formats/document.rs`, `crates/core/src/pdf.rs` | For `Element::View3D` in `framing_in` (a line inside `match`): `camera_in(m, v.azimuth, v.elevation, k, ROOM * DENSITY, &Look::of(m, view))` → viewport width/height **without** `camera`/`parallel_frame`/section box. `draw_sheet`/`draw_view` draw `View3D` via `camera_of(m, v, view.scale, ROOM * DENSITY, &look)` (also loses the parallel camera). `size`/`corners`/`place`/sheet/PDF use `framing_in`. |
| Section box in rendering | `view3d::Scene::picture` (`Boxed::new`/`keeps`), `Look::section_box()` | In the core `Boxed` clips triangles/points by the box in both modes (`eye: None` — parallel, `Some` — perspective). But the fit/frame/UI camera may not apply the box to bounds, and the GPU path (`crates/ui-egui/src/gpu.rs`) and the UI camera (`orbit.rs`, `placed_camera`) must receive the same parallel section box and axonometry. |
| BCF | `crates/core/src/bcf.rs`, `export/formats/coordination.rs` | `model_view()` imports a BCF orthographic camera via `parallel_frame`; `write_view` exports via `camera_of(…, &look)` (currently the parallel camera is lost). |
| UI | `crates/ui-egui/src/orbit.rs`, `view_house.rs`, `camera.rs`, `gpu.rs` | ViewCube/menu can do Perspective/Parallel (`perspective {"on": …}`), Orient to View; the view camera is set by `camera`; GPU draws the mesh with a section box uniform. There are no axonometry presets. |

### 1.2. What is missing

1. A parallel view with `camera` does not use the camera direction (`placed_camera` does not know
   `(Some(cam), None, _)`).
2. `sheet::framing_in` for `View3D` does not call `camera_of` and does not take `camera`/`parallel_frame`/section
   box/crop into account — the viewport on a sheet is sized by the whole model (author: 0.82 × 0.77 m for a 0.10 m
   building at 1:200).
3. There are no commands/fields to choose an axonometric direction: isometric, military/cavalier, free.
4. There are no oblique projections (military/cavalier): `Camera::axes()`/`Projector` only support orthonormal axes.
5. `camera` cannot be parallel right away (`parallel: true`); only `camera` and then `perspective {on:false}`, and
   that still loses the direction.
6. There are no tests that a parallel view with a section box gives a sheet viewport based on the cropped content and
   matches in PNG/PDF/BCF.

## 2. Goals

1. **Parallel camera.** With `perspective.on == false` and `camera = Some(eye, target)`:
   - the view direction is the unit vector from `eye` to `target` (like `Camera::at`, but without perspective scale);
   - `target` and zoom/scale are preserved across Perspective ↔ Parallel switches;
   - `perspective {on: false}` after `camera` **does not** reset the direction to the default `azimuth/elevation`;
     `camera {…, parallel: true}` creates a parallel camera immediately.
2. **Section box/crop in parallel mode.** For a parallel view (camera, axonometry or the default `{3D}`), just like for
   perspective:
   - `section_box` (including `scope_box`/`crop` when they define bounds) clips both the drawn geometry and the
     **framing bounds**;
   - the viewport on a sheet (`sheet::framing`/`size`/`corners`) is computed from the projection of the visible
     cropped geometry (`Look::shows` + section box), plus the existing `ROOM` margins; paper size = width/height in px
     / `DENSITY` at scale 1 : n, where `k = DENSITY / n`;
   - when the section box / hidden elements / scale change, the viewport size and its content are recomputed (a
     fixed-size viewport is not left behind).
3. **Axonometry.** The `axonometric` command (and the `camera` extension) supports:
   - `isometric` — orthographic isometric (direction from the centre to a cube corner, all three axes with equal
     foreshortening; `azimuth = -45°`, `elevation = atan(1/√2) ≈ 35.2643897°`);
   - `free` — orthographic parallel view with arbitrary `azimuth`/`elevation` (in degrees, as in `view3d`; the default
     is taken from the current view);
   - `military` — oblique military projection: the plan (x, y) in true size rotated by 45° (x and y axes at ±45° to
     the horizontal on paper), height z vertical in true size (formulas §4.3);
   - `cavalier` — oblique cavalier projection: the front x–z plane in true size, the depth axis y at 45° up-right with
     coefficient 1.0 (full length; formulas §4.3).
   The preset and parameters are stored in the view (`View3D.oblique: Option<Oblique>`), survive save/open, and apply
   to sheets, PNG/PDF/SVG, the UI and BCF (BCF orthographic axonometry — as a parallel camera; oblique views are
   exported as the nearest orthographic parallel view, or BCF export returns a clear warning for them — see §10).
4. **Sheet and PDF.** `place {sheet, view, scale}` for a parallel/axonometric view places the viewport at scale 1 : n;
   `export` to PDF/SVG/PNG produces the same view and size; the PDF page preserves the sheet scale; the automatic scale
   selection `sheet::default_scale`/`free_spot` takes the new (smaller) viewport size into account.
5. **Compatibility.** Old projects (≤ 23) are read; a `View3D` without `oblique` behaves as before for perspective and
   the default parallel view; BCF perspective and the orthographic BCF camera work; `FORMAT` 24 with an empty
   migration.
6. **Documentation and tests.** Descriptions of `camera`/`perspective`/`section_box`/`axonometric` in `commands.rs`
   and `docs/areas/views-and-graphics.md` are updated; tests §9 are added.

## 3. Non-goals

- Do not change the perspective math (`Camera::at`, lens, near plane, eye distance) except for the parallel camera
  branch and shared axes/projector.
- Do not add new export formats; DXF/IFC are unchanged (axonometry for them only if a 3D view is already exported;
  no separate requirements).
- Do not implement arbitrary oblique angles/coefficients in the UI beyond `military` (45°, k) and `cavalier` (45°,
  1.0); stored `oblique` fields are an enum without user parameters (extensible later if needed).
- Do not add new visual styles, shadows, section caps in parallel mode beyond what already works; `Scene::picture`
  and caps are used as is.
- Do not change `orient_to_view` (except that it must not break `oblique`: when orienting to a plan/section/3D,
  `oblique` is cleared if the orientation does not define it; see §4.4).
- Do not change sheet/PDF behavior for plans, sections, elevations, schedules and perspective 3D views without a
  section box/camera (except where fixing bounds by the section box also improves perspective — this is allowed and
  covered by regressions).
- Do not change the BCF schema and do not add dependencies.

## 4. Key decisions

### 4.1. Parallel camera and `placed_camera`/`camera_of`

In `crates/core/src/view3d.rs`:

1. Add a constructor for a parallel camera from two points without a lens, reusing the direction calculation from
   `Camera::at`:
   ```rust
   /// Parallel camera from `eye` toward `target`: same direction as Camera::at, no lens, explicit scale and size.
   pub fn parallel_at(eye: P3, target: P3, scale: f64, width: u32, height: u32) -> Camera
   ```
   `azimuth`/`elevation` are computed from `back = normalize(eye - target)` exactly as in `Camera::at`
   (`elevation` clamped to ±89°, `azimuth = atan2(back.y, back.x)`), `lens: None`.
2. Add a branch in `placed_camera`:
   ```rust
   (Some(cam), None, frame) => { // parallel camera
       // target: frame.target, if parallel_frame exists? — no: the stored camera target cam.target
       // scale: height / frame.height, if parallel_frame exists, else by the size passed below
   }
   ```
   Exact semantics:
   - `(Some(cam), Some(lens), _)` — as now `Camera::at(cam.eye, cam.target, lens, w, h)` (perspective).
   - `(Some(cam), None, _)` — parallel: direction `cam.eye → cam.target`, `target = cam.target`; if
     `parallel_frame = Some(f)` — `scale = h / f.height` (zoom from the parallel frame), otherwise the scale is
     computed by the caller (for a sheet — `k = DENSITY / n`, for UI/BCF — fit over visible content with `room`);
     `lens: None`.
   - `(_, None, Some(frame))` — the existing BCF/parframe branch without `camera`: view `azimuth/elevation`,
     `target = frame.target`, `scale = h / frame.height` (keep it so BCF tests are not broken).
   - `None` — no stored camera/frame.
   For `camera + parallel_frame`: the camera direction has priority, `parallel_frame.target` is ignored in favor of
   `camera.target`, or (on a sheet, see §4.2) the cropped content is centred — choose one rule and cover it with a
   test. Recommended rule: **on a sheet a parallel view is centred on the bbox of the cropped content** so the
   viewport does not drift when the section box changes; `camera.target` sets only the direction (and the target in
   the UI until the user frames again).
3. `camera_of(m, v, scale, room, look)`:
   - with `v.oblique.is_some()` — builds an oblique camera (see §4.3) with fit over the visible cropped bounds;
   - in parallel mode with `camera` — takes the direction from `camera`, target/scale per §4.2;
   - in parallel mode without a camera — as now by `azimuth/elevation`, but with fit over the cropped bounds;
   - in perspective — as now (preserve the lens and behavior; if camera exists, `Camera::at` is used).
4. `camera` command: add an optional `parallel?: bool` (default `false` — perspective as now). With `parallel: true`
   `Perspective { lens, on: false }` is set; the reply contains `"parallel": true` and `"perspective": false`; with
   `parallel: false` — as now (`on: true`, `"perspective": true`, `"parallel": false`). `camera` with
   `parallel: true` and no `lens` keeps the existing `lens`/`LENS` for switching back, but the view is drawn parallel.
5. `perspective {view?, on: false}` does not change `camera`/`azimuth/elevation`; after it the parallel view uses the
   camera direction. `perspective {on: true}` restores perspective with the stored camera and lens. When perspective
   is turned on, `oblique` is cleared (`None`), since an oblique projection is parallel-only.
6. `orient_to_view`: when rotating a view, clear `oblique = None` (a plan/section/elevation/another 3D is an
   orthographic/perspective view); when orienting to another 3D view with `oblique` — copy/clear per `orient_to_view`
   logic (recommendation: clear `oblique` and use the target's `azimuth/elevation`).

### 4.2. Cropped content bounds and sheets

Introduce one helper for visible bounds/projection (in `view3d.rs` or `sheet.rs`, available to both):

```rust
/// Bounds of what `look` shows of the model, clipped to its section box (and scope box/crop, which `Look` carries),
/// in model mm, or projected onto the camera's axes.
pub fn visible_extent(m: &Model, cam: &Camera, look: &Look) -> Option<(P3, P3)>;
```

- The geometry source is the same `solids(m)`/scene as in `camera_in`; filter `look.shows(owner)`.
- Clip by `look.section_box()`: for each `Solid`, either clip its triangles against the six planes (preferably, exact)
  or intersect its bbox with the box and project the corners (acceptable if tests confirm the accuracy is enough on a
  typical model; the SPEC recommends clipping triangles by planes, reusing/repeating `Boxed`).
- Project corners/vertices: for an orthographic/oblique projection — `cam.project(p).0/.1` (or dot with
  `right`/`up`); for perspective — like `camera_in` (via `cam.project`). Consider only finite points (`NaN`/behind the
  camera — skip).
- If nothing is visible (empty section box, everything hidden) — fallback like `camera_in` (zero/minimal extent with
  `room`, or the whole bbox so the viewport does not become 0-sized); document and cover with a test.
- For a sheet: `sheet::framing_in` for `Element::View3D(v)` calls `view3d::camera_of(m, v, k, ROOM * DENSITY,
  &Look::of(m, view))` (not `camera_in(v.azimuth, v.elevation, …)`), where `k = DENSITY / scale`; viewport dimensions
  come from the resulting camera: `width = cam.width`, `height = cam.height` (in `DENSITY` pixels per paper mm) with
  `ROOM` around, like other views. Note that `camera_of` for a parallel view must use scale `k` (px per model mm) and
  centre the cropped content.
- `sheet::draw_sheet`/`draw_view` already call `camera_of(m, v, view.scale, ROOM * DENSITY, &look)` — after fixing
  `camera_of`/`framing_in` the picture size and its position on the sheet match. Verify that `view.scale` in `draw_*`
  is indeed `k = DENSITY / n` (as in `framing_in`) and that the picture is rendered at `cam.width × cam.height`
  without cropping/stretching.
- `Look::of(m, view)` must carry section box/scope box/crop; if a scope box is not turned into a `section_box` in
  `Look`, add it to `Look::section_box()`/`Model::section_box` for a 3D view (verify with tests).
- `sheet::default_scale`/`free_spot` automatically use the new `size`; verify that automatic scale selection on a
  sheet picks an appropriate scale and the viewport does not overflow the sheet/title block.
- UI GPU/processor path (`orbit.rs`, `gpu.rs`): the camera that `Orbit` receives for a 3D view must be built from
  `camera_of`/`placed_camera` taking the parallel camera, `oblique` and section box into account; `gpu.rs` must pass
  the section box uniform for parallel projection too (as for perspective now), and the projection matrix must
  support oblique axes (see §4.3). Add/extend tests in `ui-egui/src/gpu.rs` for a parallel camera + section box.

### 4.3. Axonometry and oblique projections

Model:

```rust
// crates/core/src/model.rs
#[derive(Clone, Copy, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Oblique {
    Military,
    Cavalier,
}

pub struct View3D {
    // … existing fields …
    /// Oblique parallel projection of the view; None — ordinary orthographic/perspective.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub oblique: Option<Oblique>,
}
```

- `View3D::default_view()`: `oblique: None`.
- `Model::check`/file parsing: `oblique` with `perspective.on == false`? It is allowed to store it with
  `perspective: Some(on:true)`, but it is drawn as perspective and cleared by commands; better validate/ignore:
  with `on == true` `oblique` has no effect (like `lens` when `on == false`). Document it.
- Projection formulas (model axes: x — east, y — north, z — up; screen: x right, y up before the flip in
  `Projector::at`):

  **Isometric / free (orthographic):** as now `Camera::axes()` from `azimuth`, `elevation`.
  `isometric`: `azimuth = -45°`, `elevation = 35.2643897°` (`asin(1/√3)`), `oblique = None`, `camera = None`.
  `free`: `azimuth = p.azimuth ?? current`, `elevation = p.elevation ?? current`, `oblique = None`, `camera = None`.

  **Cavalier (front oblique):** front x–z in true size, depth y at 45° up-right with coefficient 1.0. Equivalent
  (non-orthonormal) axes for `Projector`:
  ```
  back  = (0, -1, 0)          // looking from south to north; depth — +y
  right = (1,  cos45, 0)      // screen_x = x + cos45 * y
  up    = (0,  sin45, 1)      // screen_y(up) = z + sin45 * y
  ```
  Check: point (x,y,z) → screen (x + 0.7071·y, z + 0.7071·y); x and z edges are true length, y edge is at 45° of
  length 1.

  **Military (plan oblique):** plan x–y in true size rotated by 45° (x and y axes at ±45° to the horizontal), z
  vertical in true size:
  ```
  back  = (0, 0, -1)          // looking down from above; or the opposite sign for depth ordering
  right = (a,  a, 0)          // a = √2/2: screen_x = a·(x + y)
  up    = (a, -a, 1)          // screen_y(up) = a·(x - y) + z
  ```
  Check: e_x → (a, a) (up-right at 45°), e_y → (a, -a) (down-right at 45°), e_z → (0, 1) (up); all three edges have
  unit length. Choose the signs/orientation so the view reads as a plan opened upward; fix reference projection
  coordinates in a test.

- Extend `Camera::axes()`: with `oblique: Option<Oblique>` return the axes by the formulas above (non-orthonormal).
  `Camera` is `Copy`; add an `oblique: Option<Oblique>` field; update all `Camera { … }` literals in code and tests
  (`oblique: None` by default) — or store `oblique` in `Projector`/the camera so existing literals need minimal
  changes; the compiler will list all places.
- `Projector::at` for a parallel projection already uses `dot(d, self.right)`/`dot(d, self.up)`/`dot(d, self.back)` —
  for non-orthonormal axes this gives the desired oblique projection. Check depth/sorting: `z = dot(d, back)` for
  military/cavalier must give the correct “closer to viewer” order (choose the sign of `back` so nearer has a larger
  `z`, as in the existing `Projector::at`: `at()` returns `z`, and depth treats larger `z` as nearer; verify).
- **Inverse transform** (`Camera::point_at`/`unproject`, `Boxed::keeps`, picking `pick`/`hit`/`edge_near`, `dims3d`):
  for oblique axes the `(right, up, back)` matrix is not orthogonal; replace the point recovery formula with solving
  a linear system (a 3×3 inverse matrix computed once in `Projector`/`Boxed`) or explicit formulas. Add a unit test:
  `project(point_at(px, py, z)) ≈ (px, py)` and `point_at(project(p)) ≈ p` for all three projections (orthographic,
  military, cavalier), including section box `keeps` and picking.
- In `Scene::picture`/`Boxed::new`: recompute `o/dx/dy/dz` for non-orthonormal axes via the inverse matrix; in
  parallel mode `Boxed::keeps` uses `holds(world_point)`. Verify that the section box in an oblique projection clips
  geometry and caps (`CapSource`) correctly (test: a cube/wall with a box, geometry outside the box is not drawn).

Command `axonometric`:

```json
axonometric {
  "view": "Axonometric" | 100010?,     // 3D view name or id; without view — {3D} (created when needed)
  "kind": "isometric" | "free" | "military" | "cavalier",
  "azimuth": -45, "elevation": 35.2643897 // only for kind=free (or ignored/error for presets)
}
→ {"view": 100010, "kind": "isometric", "azimuth": -45.0, "elevation": 35.264..., "oblique": null,
   "perspective": false, "parallel": true}
```

- Without `kind` and without parameters — read the view's current axonometry (do not change the model): return
  `view`, `kind` (`isometric|free|military|cavalier`; if there is no `oblique` — `free` with the current
  `azimuth/elevation`), `azimuth`, `elevation`, `oblique`, `perspective`, `parallel`.
- `kind = isometric|military|cavalier`: sets `perspective = Some(Perspective { lens: current/35, on: false })`,
  `camera = None`, `parallel_frame = None` (or keep, but do not use), `oblique` by kind (None for isometric),
  `azimuth/elevation` for isometric; preserves `lens` for switching back to perspective.
- `kind = free`: requires/takes `azimuth` and `elevation` (numbers, degrees; `azimuth` any finite, `elevation`
  clamped −89..89 or error out of range — like `camera`/`orient_to_view`); `perspective.on = false`, `camera = None`,
  `oblique = None`, `parallel_frame = None`; if an angle is absent — the view's current `azimuth`/`elevation`.
- `camera {…, parallel: true}`: sets `camera`, `perspective.on = false`; `oblique` is cleared (the camera defines the
  direction); `azimuth/elevation` are not important (updating them from the direction for display is optional, but
  `placed_camera` uses `camera`).
- `perspective {on: true, …}`: clears `oblique = None`; `on: false` leaves `camera`/`azimuth/elevation` and
  `oblique` (if it existed) as is.
- `camera` with `parallel: true` reply: `{"view", "id", "name", "eye", "target", "lens", "perspective": false,
  "parallel": true}` (preserve existing keys for `parallel:false`/absent).
- Validation: `oblique` is not combined with `kind=free/isometric` (the command sets it itself); a file with `oblique`
  and `perspective.on=true` is not rejected (`Model::read` accepts it), but rendering is perspective; preferably do not
  treat it as an error in `Model::check` (compatibility/simplicity).
- Update descriptions of `axonometric`, `camera`, `perspective` in `commands.rs`.

### 4.4. UI and BCF

- `crates/ui-egui/src/view_house.rs` (ViewCube menu): add **Isometric**, **Military**, **Cavalier**, **Free
  Axonometric** items (or an Axonometric submenu) calling `axonometric {view, kind}`; **Perspective / Parallel** keeps
  calling `perspective {view, on}` and now preserves the camera in parallel mode.
- `crates/ui-egui/src/orbit.rs`: the 3D view camera (including `installed_camera` from `placed_camera`) takes `oblique`
  and the parallel camera into account; when the section box/scale changes the UI recomputes the display via
  `camera_of`/`placed_camera` (or its own fit synchronised with the core). Wheel/panning in parallel mode changes
  `parallel_frame` (target/height) as now for a parallel view; the direction remains from `camera`/`oblique`.
- `crates/ui-egui/src/camera.rs`/`fly.rs`: if the camera is created by the Camera tool, add a Parallel option/toggle
  (or create perspective as now; switching is via ViewCube). Minimum: the `camera` command and ViewCube.
- `crates/ui-egui/src/editor/views.rs`/3D view Properties: if properties show perspective/scale — show the current
  projection type (Parallel/Axonometric: Isometric/Military/Cavalier/Free) without mandating a new editor; strings go
  through `t`/`msg!`.
- GPU (`crates/ui-egui/src/gpu.rs`): the projection matrix is built from `Camera` axes; for oblique axes use the same
  `right/up/back` (view/projection matrix, orthographic projection by `dot`), section box in parallel mode — the same
  uniform/clip as in perspective; verify on the card and the processor.
- BCF import (`bcf.rs::model_view`): a BCF orthographic camera still sets `parallel_frame` (and is now actually
  honored by sheets/framing); when the project has `oblique`, export (`coordination.rs`) uses `camera_of` — for
  oblique views either the nearest orthographic parallel view by `azimuth/elevation` (record in §10) or a clear
  error; do not break existing BCF tests.

## 5. Implementation stages

### 5.1. Stage A. Camera and projection (core)

Files `crates/core/src/view3d.rs`, `crates/core/src/model.rs`:

1. Add `Camera::parallel_at` / the `(Some(cam), None, …)` branch in `placed_camera`; update `camera_of`.
2. Add `visible_extent` with clipping by `look.section_box()`; reuse it in `camera_in`/`camera_of`/fit.
3. Add `Oblique`, `View3D.oblique`, `View3D::default_view`; extend `Camera::axes`/`Projector`/`Boxed`/`unproject` for
   non-orthonormal axes; update `Camera` literals in code/tests.
4. `FORMAT = 24` + empty migration and comments (§6.1), update hard-coded `FORMAT` checks.

### 5.2. Stage B. Sheets, PDF, export

Files `crates/core/src/sheet.rs`, `crates/core/src/export/formats/document.rs` (verification), `crates/core/src/export/mod.rs`,
`crates/core/src/view3d.rs`:

1. `sheet::framing_in`: `Element::View3D` → `camera_of(m, v, k, ROOM * DENSITY, &Look::of(m, view))`; dimensions from
   the camera; remove/keep the `camera_in` branch only for views without a 3D camera if needed (it is inside now).
2. `sheet::draw_sheet`/`draw_view` — align scale/size with `framing_in`; check `Image`/`camera` in `sheet`.
3. Verify `sheet::default_scale`/`free_spot`/`place` on a parallel view; update sheet tests.
4. PDF/SVG/PNG: verify that the `Sheet` Drawing contains the view picture/vector at the right size and scale; add a
   PDF sheet export test with axonometry (page, image/scale size, no cropping).

### 5.3. Stage C. Commands, format, UI, BCF

1. `crates/core/src/commands.rs`: `axonometric`, `camera {parallel?}`, update `perspective`/`orient_to_view` (clear
   `oblique`), command descriptions, `FORMAT`/tests.
2. `crates/ui-egui/src/view_house.rs`, `orbit.rs`, `gpu.rs`, if needed `camera.rs`/Properties — axonometry menu, UI
   camera/projection, parallel section box.
3. `crates/core/src/bcf.rs`/`export/formats/coordination.rs`: ensure BCF export/import is not broken and uses the new
   parallel camera/framing.
4. Documentation `docs/areas/views-and-graphics.md` (and if needed `docs/areas/desktop.md`/`ROADMAP.md`).

## 6. Data model, commands, files

### 6.1. Data model and format

```rust
// crates/core/src/model.rs
pub enum Oblique { Military, Cavalier }

pub struct View3D {
    // name, azimuth, elevation, graphics, section_box, perspective, camera, parallel_frame,
    // display, work_plane, background, scope_box …
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub oblique: Option<Oblique>,
}
```

- `FORMAT` 23 → 24: in the `model.rs` doc comment next to `23` add a paragraph:
  `24: a 3D view may be an oblique parallel projection (military or cavalier); nothing in a file of 23 changes, and
  Model::migrate has no step for 24.`
- In `Model::migrate`: comment `// 23 to 24 (axial/oblique projection) has no step: a file of 23 holds none.`
- Update `assert_eq!(FORMAT, 23)` in `crates/core/src/tests.rs` (and other hard `FORMAT` checks found by grep) → `24`;
  old files are read unchanged.
- `Model::check` validates finiteness of `azimuth/elevation` (already), `oblique` — valid serde enum;
  `perspective`/`camera` — as now.

### 6.2. Commands (examples)

```json
axonometric {"view": "Axo Iso", "kind": "isometric"}
→ {"view": 100030, "kind": "isometric", "azimuth": -45.0, "elevation": 35.2643897,
   "oblique": null, "perspective": false, "parallel": true}

axonometric {"view": 100030, "kind": "military"}
→ {"view": 100030, "kind": "military", "azimuth": -45.0, "elevation": 35.2643897,
   "oblique": "military", "perspective": false, "parallel": true}

axonometric {"view": 100030, "kind": "free", "azimuth": 30.0, "elevation": 20.0}
→ {"view": 100030, "kind": "free", "azimuth": 30.0, "elevation": 20.0,
   "oblique": null, "perspective": false, "parallel": true}

camera {"view": 100031, "name": "Axo Camera", "eye": [12000, -10000, 8000], "target": [0, 0, 1500], "parallel": true}
→ {"view": 100031, "id": 100031, "name": "Axo Camera", "eye": [...], "target": [...], "lens": 35.0,
   "perspective": false, "parallel": true}

place {"sheet": "A101", "view": 100030, "at": [100, 120], "scale": 200}
→ viewport sized by the cropped content at 1 : 200 + ROOM margins
```

### 6.3. Change map

| File | What to do |
|---|---|
| `crates/core/src/view3d.rs` | `Camera::parallel_at`, the `placed_camera` branch for a parallel camera, `visible_extent`, `camera_of`, `Camera::axes`/`Projector`/`Boxed`/`unproject` for `Oblique`, fit by cropped bounds, tests |
| `crates/core/src/model.rs` | `Oblique`, `View3D.oblique`, `default_view`, `FORMAT = 24`, docs/migrate, `Model::check` if needed |
| `crates/core/src/commands.rs` | `axonometric`, `camera {parallel?}`, `perspective`/`orient_to_view` clearing `oblique`, descriptions, tests |
| `crates/core/src/sheet.rs` | `framing_in` → `camera_of`/`visible_extent`; dimensions/viewport; sheet tests |
| `crates/core/src/export/formats/document.rs`, `export/mod.rs` | verification/test of PDF/SVG/PNG of a sheet with axonometry |
| `crates/core/src/bcf.rs`, `export/formats/coordination.rs` | BCF with parallel camera/cropped fit; do not break tests |
| `crates/ui-egui/src/view_house.rs` | Isometric/Military/Cavalier/Free Axonometric menu items |
| `crates/ui-egui/src/orbit.rs`, `gpu.rs`, `camera.rs` | parallel camera/axonometry/section box in UI and GPU |
| `crates/ui-egui/src/tests/*`, `tests/view_house.rs`, `tests/perspective.rs` | UI tests §9.2 |
| `docs/areas/views-and-graphics.md` | parallel/axonometric views, section box/sheets/PDF |
| `translations/ui/*.po` | new UI strings via `cargo i18n update` (user/CI) |

## 7. Behavior (acceptance cases)

| # | Action | Expected |
|---|---|---|
| 1 | `camera {view, eye, target}` then `perspective {view, on:false}` | The view is parallel, but the direction = `eye→target`, not the default −45°/30°; camera pan/zoom are not lost |
| 2 | `camera {view, eye, target, parallel:true}` | Immediately a parallel camera with the stored direction; reply `perspective:false, parallel:true`; PNG/sheet match the direction |
| 3 | `section_box {view, on:true, min, max}` on a parallel view | In PNG/sheet/PDF/UI only the part inside the box is visible; the sheet viewport shrinks to the cropped content (+ROOM), not the whole model |
| 4 | Parallel view without a section box, `place {sheet, scale: 200}` | Viewport size ≈ projection of the model / 200 + ROOM margins; for a ~10 m building at 1:200 — about 0.05 m + margins, not 0.82 × 0.77 m |
| 5 | Enlarge/shrink the section box or hide a category | `sheet::size`/`corners`/PDF recompute the size; `place`/`default_scale` automatic scale selection takes the new size into account |
| 6 | `axonometric {view, kind:"isometric"}` | Orthographic view, x/y/z axes visually at equal angles/with equal foreshortening; sheet/PDF at scale; survives save/open |
| 7 | `axonometric {kind:"military"}` / `"cavalier"` | Oblique projection per §4.3 formulas: cavalier — front undistorted, depth at 45° full length; military — plan at ±45° and z vertical undistorted; section box and picking work |
| 8 | `axonometric {kind:"free", azimuth, elevation}` | Arbitrary orthographic direction; preserved after reload |
| 9 | `perspective {view, on:true}` on a view with `oblique` | The view is perspective again, `oblique` cleared; `on:false` returns a parallel orthographic (non-oblique) view |
| 10 | `orient_to_view` to a plan/section/elevation/3D from an axonometric view | The view orients to the target, `oblique` cleared; result is correct |
| 11 | Perspective view without a section box and the default `{3D}` | Behaves as before the changes (regression) |
| 12 | BCF export/import of an orthographic camera | `parallel_frame`/direction are preserved; existing BCF tests are green |
| 13 | A `FORMAT 23` file opens in the new build; a 24 file — in the new build; the old build on 24 gets “saved by a newer BIMCraft” | Compatibility per §6.1 |

## 8. Examples (reference for tests)

```text
Model: wall 8000×6000×3000 at (0,0)…(8000,6000), section_box from (0,0,0) to (4000,3000,1500).
View: parallel, isometric, sheet 1 : 100.
Expected: projection of the clipped part (exactly 4×3×1.5 m) gives a viewport noticeably smaller than the projection
of the whole model; the upper/right part of the building outside the section box is not drawn; PDF page A3, viewport
at 1 : 100 (projection width 4000 mm of the model = 40 mm of paper ± tolerance for DENSITY rounding), ROOM = 12 mm
margins on each side.
```

## 9. Test plan

Tests are not run in this task; implementation writes them and CI/the user runs them.

### 9.1. Core (`cargo test -p bimcraft-core`)

1. `parallel_camera_keeps_direction_from_eye_target`: a `View3D` with `camera` and `perspective.on=false`;
   `placed_camera`/`camera_of` return a `Camera` with `lens == None`, the projection direction `Camera::axes().back`
   equals `normalize(eye - target)`; `perspective {on:false}` after `camera` keeps the direction.
2. `parallel_camera_obeys_section_box_in_sheet_framing`: a house with a section box; `sheet::size`/`framing` for a
   parallel view with the box are smaller than without the box and match the projection of the clipped geometry +
   2*ROOM; `sheet::corners`/viewport on the sheet do not overflow the sheet at a reasonable scale.
3. `parallel_camera_without_section_box_fits_visible_geometry`: hidden categories/elements do not inflate the
   viewport size; an empty/hidden result gives the documented fallback.
4. `axonometric_isometric_military_cavalier_have_expected_projection`: reference points `(1,0,0),(0,1,0),(0,0,1)` →
   for isometric equal lengths (within 1e-6), for cavalier `(1,0,0)→(1,0)`, `(0,0,1)→(0,1)`,
   `(0,1,0)→(√2/2, √2/2)` (taking screen y down into account), for military `e_x→(√2/2, √2/2)` (up),
   `e_y→(√2/2,-√2/2)`, `e_z→(0,1)`; verify that `Camera::project`/`unproject` are mutually inverse and that
   `Boxed::keeps`/picking work in an oblique projection.
5. `oblique_view_renders_clipped_by_section_box`: `Scene::render_in` with a cavalier/military camera and a section
   box: geometry outside the box is absent (compare pixels/pixel areas), inside — as expected; caps are drawn.
6. `axonometric_and_camera_commands`: `axonometric` all 4 kinds, reading without parameters, validation of
   `azimuth/elevation`, `camera {parallel:true}`, `perspective` on/off and clearing `oblique`; save/open
   (`to_json`/`Model::read`) preserve `oblique`/camera; `FORMAT == 24`; a 23 file is read; a `FORMAT + 1` file is
   rejected as newer mentioning “reads up to 24”.
7. `sheet_and_pdf_place_axonometric_at_scale`: `place {sheet, view: axonometric, scale}` → `sheet::size`/`corners`,
   `render`/`draw_sheet` non-empty; `Pdf.write`/`export` PDF non-empty, page of the right format, the view picture has
   the expected size/scale (by inspecting the Drawing/PDF stream or `place` geometry); old sheet tests
   (`sheet`/`document.rs`) pass.
8. `parallel_bcf_camera_roundtrip`: BCF orthographic import → `parallel_frame`; BCF export → a parallel camera with
   the expected direction; perspective BCF — as before.

### 9.2. UI egui (`cargo test -p bimcraft-ui-egui`)

1. `view_house_menu_axonometric_presets_call_commands`: Isometric/Military/Cavalier/Free items call `axonometric` and
   change the view; status/menu are not broken.
2. `parallel_perspective_toggle_keeps_camera_direction`: a view camera is created, ViewCube Persp/Parallel back and
   forth — direction is preserved, `perspective.on` toggles.
3. `gpu_parallel_section_box_matches_processor`: extend existing `gpu.rs`/`orbit.rs` tests for a parallel camera and a
   camera with `camera`+section box; the card and processor produce the same frame/clipping if the environment allows,
   otherwise — a matrix/camera test without a GPU.
4. UI strings — `cargo i18n check`; new strings added via `msg!`/`t` and catalogs (templates updated by the user/CI).

### 9.3. Checks

`cargo fmt --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui` (without
`--all-targets`), `cargo i18n check`; full tests run on CI. Visual check: Sample House, a parallel view with a section
box on an A3 sheet 1 : 100/1 : 200, PDF export — the building large and centred, without an empty half-sheet frame.

## 10. Risks and open questions

| Risk / question | Resolution in the SPEC |
|---|---|
| Oblique projections break assumptions of orthonormal axes (picking, `Boxed`, `dims3d`, GPU) | Points are explicitly listed (§4.3): inverse axis matrix, tests project/unproject/pick/keeps/render for all projections; stages A/B/C |
| `military` and `cavalier` are named differently in the literature | Formulas are fixed in §4.3 and by tests: cavalier — front x–z undistorted, depth y 45° full length; military — plan x–y at ±45°, z vertical at full length. If swapped — decide before implementation, update tests |
| Sheet centring: `camera.target` vs centre of the cropped bbox | On a sheet centre on the cropped bbox (viewport does not drift when the section box changes); `camera` defines the direction. In the UI the camera target is respected until reframing; fix with a test |
| A perspective camera view on a sheet could also frame by the section box | In scope — shared `visible_extent` with section box for 3D viewports; if existing perspective tests expect otherwise, keep perspective and apply the rule only to parallel/axonometric views, noting the difference in the report |
| BCF cannot represent an oblique projection | Orthographic/parallel cameras go as is; for `military`/`cavalier` BCF export — nearest parallel camera by `azimuth/elevation` plus a warning/field in the report (not an error), or an error with a clear text — choose during implementation, cover with a test |
| `oblique` + `perspective.on=true` in one file | Read, but has no effect (perspective takes priority); commands clear `oblique` when turning perspective on |
| `FORMAT` 24 conflicts with SPEC-088/089 | Each SPEC has an empty step; when merged sequentially each next one bumps the version by 1 and updates `tests.rs`; no migration needed |
| The GPU path may not support oblique axes | First the core/PNG/PDF/sheets (the main issue task); GPU is updated in stage C and covered by a camera/matrix test; if no GPU is available in the environment — code/matrix unit test |
| `orient_to_view` and `section_box` already change `azimuth/elevation`/the box | `orient_to_view` also clears `oblique`; verify that orienting to another 3D with a camera does not break parallelism |
| `cargo i18n update` is forbidden by the `cargo build/run` rule | The user/CI runs it; `cargo i18n check` is the gate |

## 11. Acceptance criteria

- [ ] A parallel view with `camera` uses the `eye → target` direction; `perspective {on:false}` after `camera` and
      `camera {parallel:true}` work; `perspective {on:true}` restores perspective and clears `oblique`.
- [ ] `placed_camera`/`camera_of`/`sheet::framing_in` no longer lose the parallel camera and take
      `camera`/`parallel_frame`/`section_box`/visibility into account; `sheet::size`/`corners`/PDF compute the size
      from the cropped content + ROOM.
- [ ] `axonometric` supports `isometric`, `free`, `military`, `cavalier`; projections match §4.3 formulas, are stored
      in `View3D.oblique`/`azimuth`/`elevation` and survive save/open.
- [ ] Section box (and scope box/crop) works in parallel and oblique modes in the core (PNG/sheet/PDF) and in UI GPU;
      picking/`project`/`unproject` are mutually inverse.
- [ ] A sheet with an axonometric view at 1 : n exports to PDF/PNG/SVG with the same scale and without a huge empty
      frame; automatic scale selection takes the size into account.
- [ ] UI ViewCube/menu offers axonometry presets; Persp/Parallel preserves the camera; strings are translated/checked
      with `cargo i18n check`.
- [ ] `FORMAT = 24` with an empty migration and updated checks; old files ≤ 23 are read; BCF tests are green.
- [ ] Descriptions in `commands.rs`, `docs/areas/views-and-graphics.md` (and if needed `desktop.md`/`ROADMAP.md`) are
      updated.
- [ ] Tests §9 are added; `cargo fmt --check`, `cargo check`, `cargo clippy` (without `--all-targets`) are green; full
      tests run on CI (not run locally per project rules).

## 12. Definition of Done

- [ ] Stages A–C (§5) are implemented: camera/projection, sheets/PDF, commands/format/UI/BCF/documentation.
- [ ] Tests §9 are added and pass on CI; old sheet/camera/BCF/GPU/processor tests are not broken.
- [ ] Manual check on Sample House: create a camera, switch Parallel — direction preserved; enable the section box —
      clipped in 3D and on the sheet; place on an A3 sheet 1 : 100/1 : 200 — the building is large, viewport fits the
      content; PDF export — the same on the page; `axonometric` Isometric/Military/Cavalier/Free look correct, survive
      save/open; the perspective view and old sheets are unchanged.
- [ ] `cargo i18n check` is clean (if strings were added — templates updated by the user/CI).
