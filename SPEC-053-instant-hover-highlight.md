# SPEC-053. Instant element highlighting on hover

Status: **implemented** (2026-12-06), PR #738; release measurements and a green CI are still in progress
PR: https://github.com/IPedrax/BIMCraft/pull/738 (branch `tz-053` in the `dronov-dmitry/BIMCraft` fork)
Date: 2026-12-03 (implemented 2026-12-06)
Project: BIMCraft 053 (Rust; `crates/core/src/view3d.rs`, `crates/core/src/view3d/{caps,gpu}.rs`,
`crates/ui-egui/src/orbit.rs`, `crates/ui-egui/src/gpu.rs`, `crates/ui-egui/src/retained.rs`,
`crates/ui-egui/src/canvas.rs`, `crates/ui-egui/src/tests.rs`, `crates/ui-egui/examples/redraw.rs`)
Source: user request of 2026-12-03: "now when I hover I have to wait for the hovered element to light up as hovered".
Related documents: `docs/performance.md` ("Recorded baseline" section: "3D hover's p95 is
129 ms … because crossing into another element invalidates the tinted image"),
`docs/3d-acceleration-plan.md` ("Hover and selection. A tint is still a write to an owner,
never a redraw of geometry"), `ТЗ-045-софтверный-3d-движение-и-параллельный-рендер.md`,
`SPEC-045-software-3d-motion-and-parallel-raster.md`, `ТЗ-017-tab-подсветка-и-выбор-элементов.md`,
`ТЗ-042-выделение-строки-ведомости-на-всех-видах.md`.
Task type: UI highlight performance. The model, `.bimc`, `FORMAT`, commands, IFC and saved data do
not change; only the hover/selection drawing path changes.

> **Summary.** Before the change, moving the hover from one element to another in 3D changed only
> the tint, but the software rasterizer treated it as a new picture and drew the whole view again.
> On the target project this is p95 ≈ 129 ms (maximum ≈ 139 ms), so the user sees the highlight
> "chasing" the cursor. The fix, like the card already does, keeps the picture's unchanged base and
> repaints only the pixels of the affected elements when the tint changes: no geometry is
> rasterized again, and the result is bit-for-bit the same as a full render. The goal is a
> highlight in the frame after the pointer event: p95 ≤ 16.7 ms, maximum ≤ 33 ms on the same stand.

> **Implemented 2026-12-06.** The processor picture keeps a base (`TintPaint`), and a change of
> tint alone goes through `Image::retint` without `Scene::render_in`. `3d_hover_change_*` numbers
> are added to the `redraw` example, but the release run on the target stand has not been recorded
> yet: the old 129/139 ms in `docs/performance.md` describe the previous behaviour. The
> `BIMCraft-053` snapshot differs from the text written for 045: it has no
> `Scene::render_in_scaled` or `PictureScale::Half` (only `Scene::render_in`), so the half-picture
> section below is marked inapplicable to 053; the repaint works with the full picture.

## 0. Working rules

1. Communication with the user is in Russian; code, comments, in-code strings and console messages
   are English; this file is the English translation of the Russian spec. User-visible strings are
   `msg!`, `ui_msg!`, `t()` and `tf()`; `translations/` is updated with `cargo i18n update`.
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** in this task without a direct
   request from the user (`~/.config/opencode/rust-rules.md`). `cargo build` is not run either
   without a direct request; the build is done by CI or the user.
3. Allowed checks: `cargo check`, `cargo clippy` (without `--all-targets`), `cargo fmt --check`,
   `cargo i18n check`. Tests are written but run on CI or by the user.
4. Commits are atomic: one commit is one logically complete change. Every commit keeps the
   existing behaviour working and does not mix unrelated changes.
5. No new dependencies; no `unsafe` is added.
6. The model, `.bimc`, `FORMAT`, commands, IFC, PNG/PDF/sheet export and the CLI do not change.
7. Do not add an artificial delay or a hover "debounce". The task is the opposite: remove the wait.
   The highlight must appear in the first frame after the pointer enters a new element.
8. Do not change the selection rules: click, Tab, box selection, Ctrl/Shift and drag work as
   before; `Model::check` is untouched.
9. Measurements are release-only, on an idle machine; do not compare debug with release and do not
   measure during a build or tests. Record the machine, resolution, thread count and fixture.

## 0.1. Implementation status (2026-12-06)

**Done in the code**

- Core: `Image` gained `tint_paint: Option<Arc<TintPaint>>`; `TintPaint` stores a `Base` per pixel
  (owner, colour before tints, whole-or-half flag), the sparse `Through` (glass), the level marks
  (`LevelPaint`/`MarkLine`) and the camera. `Base` is packed into 8 bytes per pixel
  (u32 + `Rgb` + bool), so the 128 MiB budget is reached before the 16 Mpixel limit; at
  1280 × 800 the base takes ≈8 MB, at 4K ≈66 MB.
- `Image::retint(&tints) -> Option<Vec<u8>>` repaints without rasterizing and replays `pixel`
  bit for bit: `mix`/`blend`, `max(0.35)` for tinted glass, whole edges/outlines, point-cloud
  dots, level lines; a level's head ring is not painted.
- The base is built in the same `picture_cancellable` pass; only when `clip.is_none()`,
  `cut.is_none()` (no section box) and not in wireframe, within the budget.
- `Orbit`: `picture: Option<Arc<Image>>`; `same_base` (model, camera, ground, painter, box, caps)
  is compared separately from `same_tints`; when only the tints change, the path is
  `picture.retint`, then the texture, `unmarked` and the work-plane marks; `Scene::render_in` is
  not called. A camera, model, visibility, style, section-box or scale change still draws the
  whole picture.
- `Picker::Image` stores `Arc<Image>` instead of a copy; `Image` is immutable, so a repaint does
  not deep-clone `rgba`. Picking, faces and surfaces stay as they were.
- `capped`, `draw_marks` and `draw_line` clear `tint_paint`: once the picture changes, the base is
  not reused.
- Plan: the synchronous `prims / 4 + 16` fallback in `retained::retint` was removed; hover and
  selection repaint the affected elements' primitives instead of rebuilding the drawing.
- `examples/redraw.rs`: added `3d_hover_change_*` and `plan_hover_change_*`; the JSON also records
  the thread count.
- For small tint sets (1–8 elements), `Image::retint` does not build `by_slot`: it looks the tint
  up by slot linearly over the small slice; `by_slot` remains only for large selections. The base
  budget is 128 MiB / 16 Mpixels (covers 4K and 5K).

**Verification and build**

- The first manual run after implementation used a **debug build** (`target/debug/bimcraft`; there
  was no release binary in `target/`). In debug, the per-pixel `retint`, the conversion and the
  texture upload are tens of times slower, so the perceived lag there does not mean the fast path
  is not used. The 16.7 ms target and all measurements are release-only.
- Locally `cargo fmt --check`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui -- -D warnings`,
  `cargo check` and `cargo i18n check` pass; tests and `cargo build` were not run locally (project
  rule).

**Deviations from the original plan**

- The 053 snapshot has no `Scene::render_in_scaled` or `PictureScale::Half`; it uses
  `Scene::render_in`, so there is no separate half-picture branch.
- `TintPaint.base` is a single `Vec<Base>` (8 bytes per pixel) rather than three
  `base`/`whole`/`owner` arrays: fewer passes and the same memory estimate.
- Level marks: `LevelMarks.lines` now always contains all four plane edges with a
  `MarkLine.selected_only` flag; the two nearer edges are drawn only for a tinted level. This
  makes it possible to repaint a level for any tint set without changing the line set.
- `Picker` is not split into a separate `Picking` structure: `Arc<Image>` is enough, because
  `retint` does not mutate `Image` and does not clone `rgba`.
- Partial owner writes in `Gpu::encode` (the card path) were not done: the card path is unchanged
  and not degraded; this remains a separate task.

**Commits, PR, CI**

- Branch `tz-053` in the `dronov-dmitry/BIMCraft` fork; PR #738 in `IPedrax/BIMCraft` (base `main`).
- Commits:
  1. `3d: repaint tints without rasterizing the scene`
  2. `3d: retint the hovered element in the next frame`
  3. `plan: no full rebuild on hover`
  4. `perf: measure the hover retint path`
  5. `i18n: refresh catalog line references` — after CI failed on `cargo i18n check`; only the
     line references in `.pot`/`.po` changed, translation texts did not.
- The first CI run (`47637965593`) failed on Linux at "Translation catalogs": stale line references
  after the code moved. Fixed by the fifth commit; `cargo i18n check` passes locally.
- The second run (`47638185788`): `Scripts and workflows` — pass; `Linux`, `Windows`, `macOS` and
  `IFC (IfcOpenShell)` were still running when this was written. The work is not complete until the
  run is green.

**Remaining**

- Release measurements on the stand (`redraw`, highrise, 1280 × 800, software path) and the new
  numbers in `docs/performance.md`/`docs/performance/baseline.json`; the manual run must be
  release, not debug.
- Manual checks from §6.4 on the target OpenGL machine (glass, levels, section, section box,
  wireframe/hidden line, family editor, sheet/PNG/PDF).
- Wait for a green CI on PR #738; on failure, add a separate fix commit.
- If needed, a separate spec for partial card owner writes (improving the 157 ms on the large
  tower) and for a plan worker rebuild, if a measurement shows it is needed.

## 1. The task

### 1.1. How hover works (before and after)

| View | Where it is computed | What highlights it | Cost of a hover change |
|---|---|---|---|
| Plan, section, elevation | `crates/ui-egui/src/canvas.rs`, `hovered` from `Canvas.under` / `cycle` | `retained::paint` → `retint` | Proportional to the primitives of the hovered element |
| Project 3D | `crates/ui-egui/src/editor/document.rs:2562` → `orbit.hit` | `tints` in `orbit.paint` | **Before:** a full `Scene::render_in`. **Now:** `Image::retint` when only the tint changed |
| Family-editor 3D | `crates/ui-egui/src/editor/lit3d.rs:73` → the same `tints` | the same `orbit.paint` | The same: the same `Orbit` and path |
| Sheets, PNG, PDF | the same `Scene::render_in` | no interactive hover | out of scope |

The 3D chain before the change:

1. `FamilyEditor`/`BimApp` reads the pointer position and calls `CoordinateSpace::hit`
   (`orbit.rs`): `Picker::at` → `Image::pick` (O(1) over `hit`/`owners`) or `Mesh::pick_cut`
   (BVH). Hitting an element is cheap by itself.
2. `lit_3d` (`lit3d.rs:73`) adds the hovered part to the `tints` set.
3. `document.rs:2562` collects `tints` and passes them to `Orbit::paint`.
4. `Orbit::paint` checked the cache and, if the tint changed, called `scene.render_in(...)`.
5. `Scene::picture_cancellable` (`view3d.rs:3999`) rasterized every triangle again and recomputed
   every pixel through the `pixel` closure (`view3d.rs:4131`).
6. The finished picture was converted to `Color32` and uploaded to the texture.

**Now.** Step 4 is split: `Orbit::paint` (`orbit.rs:1408`) compares `same_base` (model, camera,
ground, painter, box, caps) and `same_tints`. If only the tints change, it calls `Image::retint`
(`view3d.rs:5298`), which repaints the base without `picture_cancellable`, then updates `unmarked`,
the texture and `Picker` (the same `Arc<Image>`). A full `Scene::render_in` remains for a camera,
model, visibility, style, section-box or scale change and for the fallback cases. The 053 snapshot
has no `Scene::render_in_scaled`/`PictureScale::Half`; the repaint works with the full picture.

### 1.2. Why it is especially visible on the user's machine

`Gpu::new` explicitly refuses the OpenGL backend (`crates/ui-egui/src/gpu.rs:795–797`):

```rust
if state.adapter.get_info().backend == wgpu::Backend::Gl {
    return Err("needs Vulkan, Metal or DirectX 12, and the window is on OpenGL".into());
}
```

On a machine where wgpu chose OpenGL, no card is created, `card.gpu` is `None`, and 3D always uses
the software rasterizer (`docs/3d-acceleration-plan.md`, `docs/performance.md`). On the target
machine, a tint change was therefore always a full CPU render, never a cheap card redraw.

### 1.3. Measurements (already recorded in the project)

`docs/performance/baseline.json`, `ui_after`, `synthetic-highrise`, 1280 × 800:

| Metric | Value |
|---|---:|
| `plan_hover_median` | 2.26 ms |
| `plan_hover_p95` | 2.79 ms |
| `plan_hover_max` | 3.26 ms |
| `3d_idle_median` | 1.43 ms |
| `3d_hover_median` | 1.91 ms |
| `3d_hover_p95` | **129.35 ms** |
| `3d_hover_max` | **139.12 ms** |

`docs/performance.md` names the cause directly: "3D hover's p95 is 129 ms (maximum 139 ms) because
crossing into another element invalidates the tinted image. On the processor that stall remains;
on the card a changed tint is a 1.3 ms draw … which is the retained GPU highlighting it needed".

> The numbers in this table are a **historical record from before the implementation**
> (2026-10-22). After SPEC-053, a tint-change frame on the processor goes through
> `Image::retint`; the new `3d_hover_change_*` values have not been taken on the target stand yet.
> Do not compare these 129/139 ms with the current code as "before/after" without a new release
> run.

So the 1.9 ms median is the frames where the pointer moves inside the same element or is not over
an element; the 129 ms p95 is the frames where the hover moved to another element and the tint
changed. Those are the frames the user perceives as a wait.

`docs/3d-acceleration-plan.md` adds that on the card "a frame with a new tint" on a 10-storey tower
is still 157 ms and "not looked into"; on the baseline highrise fixture the card fits in 1.3 ms.
The primary target of this spec is the processor path; the card path must not get worse.

### 1.4. Why the plan is already fast

The plan does not redraw the whole canvas on hover. `Retained::paint` (`retained.rs:367`) sees that
only `selected`/`hovered` changed and calls `retint` (`retained.rs:559`), which retessellates
**only the changed elements' primitives** and writes their vertices back to their old places with
`write_buffer`. That is why `plan_hover_p95` is ≈2.8 ms.

The plan used to have a hidden cliff: `retint` gave up when the number of affected primitives was
larger than `d.prims.len() / 4 + 16`, and `Retained::paint` then did a full synchronous `build` on
the UI thread. Hovering a large floor/roof/group could therefore stall noticeably. SPEC-053 removed
the threshold: `retint` repaints as many primitives as are affected, and hover/selection no longer
rebuild the drawing on the UI thread. A rebuild is possible only when a primitive's tessellation
comes out different (then `retint` returns `false`).

### 1.5. What was already there and what to reuse

1. **The section already does exactly what 3D needs.** `Image::retint_section` (`view3d.rs:5281`)
   keeps `SectionPaint { base, edges }` and repaints only the tinted elements' pixels without
   rebuilding geometry. The comment in `picture_cancellable` says: "Sections are opaque
   hidden-line pictures … Retain only their untinted paint and edge mask; picking already retains
   ownership. No scene is held". An ordinary 3D picture had no such `base` — `TintPaint` became it.
2. **The card already makes a tint cheap.** When `tints` change, `Gpu::encode` (`gpu.rs:1272`)
   writes only the owners' buffer (`gpu.rs:1360–1390`) and does not redraw the surfaces:
   `Frame::Picture` means "nothing where they are drawn already for this camera (a tint changes
   only the picture)". That is "retained GPU highlighting".
3. **The 053 snapshot has no half resolution while the camera moves:** `PictureScale::Half` and
   `Scene::render_in_scaled` from SPEC-045 are not in this code; only `Scene::render_in` exists.
   The repaint works with the full picture; there is no separate half branch.
4. **Picking is already separate from colour.** `Image` keeps `hit`, `depth`, `owners` and `faces`
   (`view3d.rs:5194`); a tint does not affect them in shaded/hidden-line. This lets the repaint
   avoid recomputing picking.

### 1.6. Problems of the old behaviour (before implementation) and their status

1. **Fixed:** a tint change in 3D was a full CPU render; on highrise the p95 was 129 ms. Now it is
   `Image::retint` without rasterization.
2. **Fixed:** an ordinary 3D picture had no base; now `Image::tint_paint` stores the untinted
   colour, the owner, the whole-or-half flag, glass and the level marks.
3. **Fixed:** `Orbit::paint` cached the picture together with the tints. The key is now split into
   `same_base` and `same_tints`.
4. **Out of scope / remaining:** on the card, a tint change rewrites the whole owner buffer; on
   the large tower this is 157 ms. SPEC-053 does not change the card path; partial writes are a
   separate task.
5. **Fixed:** the plan had a synchronous fallback to a full `build` for a large element. The
   `prims / 4 + 16` threshold was removed.
6. **Fixed for 3D:** `examples/redraw.rs` now reports `3d_hover_change_*` and
   `plan_hover_change_*`, crossing two elements and separating a tint change from movement inside
   one element. `retints`/`drawn` counters were added to `Orbit` under `cfg(test)` only; the
   example still has no counters for full renders, texture uploads or fallbacks.

## 2. Goal and criteria

### 2.1. Goal

When the pointer moves onto another element of a 3D view, the highlight appears in the next frame
without a full rasterization of the scene. The result is bit-for-bit identical to a full render.
The behaviour is the same for project 3D, family-editor 3D, shaded and hidden-line; for the
unsupported cases (see §4.7) the previous full render is allowed, but it must not run for an
ordinary hover in shaded/hidden-line.

### 2.2. Measurable criteria (mandatory)

Stand: `cargo run --release -p bimcraft-ui-egui --example redraw`, fixture `synthetic-highrise`,
1280 × 800, software path (no card), the user's machine or equivalent. Measurements are
median/p95/max over frames, as in `examples/redraw.rs`.

| Metric | Before implementation | Target / status |
|---|---:|---|
| `3d_hover_change_median` (a frame where the hovered id changed) | ≈129 ms (p95 tail) | ≤4 ms — awaiting a release measurement |
| `3d_hover_change_p95` | ≈129 ms | ≤16.7 ms — awaiting a release measurement |
| `3d_hover_change_max` | ≈139 ms | ≤33 ms — awaiting a release measurement |
| `3d_hover_median` (all hover frames) | 1.91 ms | ≤2.5 ms — awaiting a release measurement |
| `3d_idle_median` | 1.43 ms | no worse than +10% — awaiting a release measurement |
| `plan_hover_p95` | 2.79 ms | ≤4 ms — awaiting a release measurement |
| Extra memory at 1280 × 800 | 0 | ≤16 MB — fits by estimate: `Base` is 8 B/pixel ≈8.2 MB at 1.02 Mpixels |
| Equality with a full render | — | bit-for-bit, 100% of tint sets — **implemented**, tests run on CI PR #738 |

Additionally: the time from `hover_at(new_pos)` to new pixels in the texture is at most one
`step()` in a test and at most one frame in the application (≤16.7 ms at 60 Hz). This is checked by
the UI test `a_change_of_hover_repaints_the_3d_picture_from_its_base`: a tint change increases
`retints` and does not increase `drawn`.

### 2.3. Non-goals

- Do not speed up orbit/pan/zoom beyond what SPEC-045 already did.
- Do not change the look of the highlight: the same colours, the same half fill, the same whole
  edges.
- Do not change selection rules, Tab, box selection, handles or dimensions.
- Do not rewrite the rasterizer and do not change `Scene::new`, geometry or triangle order.
- Do not optimize scene construction, model loading, IFC or export.
- Do not add a GPU dependency: everything must work on the processor under OpenGL.

## 3. Functional requirements

### 3.1. Hover in 3D

**Status:** implemented through the shared `Orbit`; the project and the family editor use one path.
Points 2–6 were not changed in hover detection: a repaint starts only when the tint set changed.

1. The pointer enters a new element → in the next frame the element is highlighted in the hover
   colour; the previous element returns to its normal colour.
2. The pointer moves inside the same element → no render, no repaint and no texture upload (the
   tint cache did not change).
3. The pointer leaves an element → the highlight is cleared in the next frame.
4. Hovering an already selected element does not add a hover tint (as before: `lit_3d` filters
   `!selected.contains(h)`), but leaving it restores the selection tint without a full render.
5. A selection change (click, Tab, box, cancel) uses the same cheap path as hover when only the
   tint set changes.
6. Hover does not appear during drag/orbit or while a tool is drawing — as before
   (`document.rs:2508–2524`). Do not change this behaviour.
7. Family-editor 3D (`lit3d.rs`) gets the same acceleration: form parts, nested instances,
   reference planes and lines.

### 3.2. Picture correctness

1. For any `tints` set (empty, one id, selection + hover, two elements, a level, a face, a
   transparent element, a point-cloud dot, skinned/curve), the repainted picture must be
   **bit-for-bit equal** to `Scene::render_in` with the same `tints`, `cam` and `look`. The 053
   snapshot has no `render_in_scaled`/`scale`.
2. The edges of tinted elements are drawn whole in the tint colour; the fill is `mix(base, tint)`,
   as in `pixel` (`view3d.rs:4131`).
3. Transparent elements: the tint is applied before compositing with what is behind them, not
   after. Mixing an already composited pixel with a tint would give a different colour.
4. Level marks: a selected level's lines take the tint colour; a level's head ring, which is only
   picked but not painted, must not be painted by the repaint. Implemented: `MarkLine.selected_only`;
   the ring changes only `hit`.
5. Ambient shadows, textures, smoothed normals, silhouette and outline do not change.
6. Half picture while the camera moves: **not applicable to 053** — there is no `PictureScale::Half`
   in this snapshot; the repaint works with the full picture.
7. Picking does not change after a repaint: the same element, the same face, the same surface
   point. `retint` returns only `rgba` and does not touch `hit`/`depth`/`owners`.
8. A camera, model, visibility, style, section-box or scale change still draws the whole picture;
   the repaint must not "stick" to a stale base. `same_base` ensures this.

### 3.3. Compatibility

**Status:** the card path is unchanged; `Picker::Image(Arc<Image>)` does not clone `rgba`; old model
snapshots are not retained, and `picture` is cleared when the view is reset.

1. `Gpu::draw_capped`/`encode` and the card path must not get slower; on the card a tint change must
   stay a "write to owner", not a full render.
2. Sheets, PNG, PDF, CLI and `Scene::render` are unaffected: they keep receiving the full picture.
3. The section (`retint_section`), the plan (`Retained::retint`) and their tests are not broken.
   The section does not build `TintPaint` (`clip.is_some()`); the plan only lost the fallback
   threshold.
4. Memory: the base is kept only for the current view's picture; on a camera/model change the old
   base is released (`Orbit::picture = None` in `show_view` and the resets). `Arc<Model>` is not
   held longer than before.
5. The cache must not retain old model snapshots: the weak/Arc rules are the same as `PlanCache`'s.

### 3.4. Plan: close the synchronous fallback (secondary but mandatory)

**Status:** implemented as "repaint anyway": the `prims / 4 + 16` threshold was removed. There is
no synchronous full `build` on hover/selection; `build` remains only when a primitive's
tessellation comes out different.

1. A hover/selection change in the plan must not cause a synchronous full `build` on the UI thread.
2. If too many primitives are affected, two options are acceptable:
   - repaint anyway (the cost is proportional to the affected elements, not the whole drawing), or
   - put the rebuild on the `view_worker` and leave the previous tints until it is ready (the
     picture is briefly a little stale, but there is no stall).
3. The `d.prims.len() / 4 + 16` threshold must not trigger when hovering one large element. It was
   removed entirely; a worker rebuild was not needed.
4. Acceptance: hovering the fixture's largest floor/roof/group does not make a frame >16.7 ms.
   Awaiting a release measurement; the code no longer does a synchronous rebuild.

## 4. Technical solution

### 4.1. General idea

Give an ordinary 3D picture what the section already has: an immutable "base" (untinted pixels + a
whole-tint mask + transparency data) and a repaint function that replays the final `pixel` formula
without rasterizing. `Image` stays immutable and is shared with the picker; the repaint returns a
new pixel buffer.

This matches the rule in `docs/3d-acceleration-plan.md`: "Hover and selection. A tint is still a
write to an owner, never a redraw of geometry".

### 4.2. Repaint data in `Image`

`Image` (`view3d.rs:5194`) gained an optional field:

```rust
/// What a change of tint needs to repaint this picture without rasterizing it again.
/// None where the picture can't be repainted exactly (a section, a wireframe,
/// a section box, or a picture past the memory budget).
tint_paint: Option<Arc<TintPaint>>,

struct TintPaint {
    /// Each pixel's untinted part, after shading, shadows and textures:
    /// the `c` `pixel` returns before a surface seen through is blended over it.
    base: Vec<Base>,
    /// The surfaces seen through, sparse: only where one shows.
    through: Vec<Through>,
    /// The levels' marks, in the order they were drawn over the picture.
    marks: Vec<LevelPaint>,
    /// The camera the picture was taken through: a line's marks are found again with its slack.
    cam: Camera,
}

/// One pixel of a picture before tints.
#[derive(Clone, Copy)]
struct Base {
    /// Its element's slot in the picture's owners (`u32::MAX` where there is none).
    /// Kept apart from picking's `hit`, which a level's head overwrites.
    owner: u32,
    /// Its colour before any tint.
    rgb: Rgb,
    /// Whether a tint draws it whole (an edge or an outline), not halfway.
    whole: bool,
}

struct Through {
    k: u32,
    shade: Rgb,
    alpha: u8,
    owner: Id,
}

struct LevelPaint {
    /// The level's slot in the picture's owners.
    owner: u32,
    /// Its edge colour before a tint.
    edge: Rgb,
    /// Its lines, in the order the picture drew them.
    lines: Vec<MarkLine>,
}
```

`Base` is one structure per pixel (8 bytes: u32 + `Rgb` + bool) instead of three arrays; that is
fewer passes and the same memory estimate. `MarkLine` (`view3d.rs:4344`) now carries
`ends/wide/selected_only`; `LevelMarks` also carries `selected`.

Data requirements (all met in practice):

1. `base` is exactly the untinted result of `pixel`, not `rgba` with a previous tint. For a pixel
   with transparency, `base` is `c` **before** `blend(c, s, w)`.
2. `whole` is true for edges (`edge` in `pixel`) and outlines; false for fills, point-cloud dots
   and seen-through surfaces. Level lines are not in `base`: they are stored in `marks` and
   redrawn separately.
3. `owner` is the owner slot of the opaque part in `owners`; a level's ring is only picked and does
   not touch the base.
4. `through` only exists where `seen(k)` is not `u32::MAX`; for an ordinary model without glass
   the vector is empty and takes almost no memory.
5. For `clip.is_some()` (a section), `TintPaint` is not built: `SectionPaint` already exists. It is
   also not built for `cut.is_some()` (section box) or `VisualStyle::Wireframe`.
6. `capped`, `draw_marks` and `draw_line` clear `tint_paint`, so the base does not lag behind a
   changed picture.

Memory estimate: `Base` is 8 B/pixel; at 1280 × 800 that is ≈8.2 MB plus the sparse `through` and
the marks. Limits: `TINT_PAINT_MAX_PIXELS = 16 Mpixels` and `TINT_PAINT_BUDGET = 128 MiB`
(`view3d.rs:42–44`); at 4K (8.3 Mpixels) the base is ≈66 MB, at 5K (14.75 Mpixels) ≈118 MB. The
spec's ≤16 MB target applies to the 1280 × 800 frame and still holds; larger windows are covered
by the same mechanism while the frame is ≤16 Mpixels. The `retint_is_none_past_the_budget` test
covers the limit.

### 4.3. `Image::retint`

Implemented next to `retint_section` (`view3d.rs:5298`):

```rust
/// The picture repainted with `tints`, replaying the colour each pixel was made with,
/// without rasterizing the scene. None where this picture has no TintPaint.
pub fn retint(&self, tints: &[(Id, Rgb)]) -> Option<Vec<u8>>;
```

Algorithm (replays `pixel`, `view3d.rs:4131`):

1. `rgba` = `base` expanded to RGBA with alpha 255.
2. For every pixel:
   ```
   let owner = tint_paint.base[k].owner -> owners[owner]
   let c = match (owner, tints.get(owner)) {
       (_, None) => base[k].rgb,
       (_, Some(t)) if base[k].whole => *t,
       (_, Some(t)) => mix(base[k].rgb, *t),
   };
   ```
3. For every `Through { k, shade, alpha, owner }`:
   ```
   let weight = 1.0 - f64::from(alpha) / 100.0;
   let (s, w) = match tints.get(&owner) {
       None => (shade, weight),
       Some(t) => (mix(shade, *t), weight.max(0.35)),
   };
   let c = blend(c, s, w);
   ```
4. For every `LevelPaint`: a tinted level draws all four edges, an untinted one only the
   `!selected_only` lines; the colour is the tint or `edge`. This replays `outline` with the saved
   `ends`, `wide`, camera and `self.depth`; the ring is not drawn.
5. Write `c` to `rgba[k]`.

These are exactly the `mix`/`blend` formulas and the `pixel` branches for `dot`, `edge`, `surface`,
`through` and level marks. There are no "whatever comes out" roundings: only the same `u8` and
`f64` as in the render.

Verification (tests written): `retint(empty)` equals `picture_cancellable(..., &[])`, and
`retint(tints)` equals `picture_cancellable(..., tints)` bit for bit. `retint` does not touch
`hit`/`depth`/`owners`, so picking stays the same.

### 4.4. Building the data in `picture_cancellable`

Implemented in `picture_cancellable` (`view3d.rs:3999`), in the same pass that computes `rgba`:

1. `pixel` (`view3d.rs:4131`) returns `(Rgb, Base)`: the colour with tints and the base (colour
   before tints, `whole`, owner slot). `rgba` and `Base` are filled in one parallel pass
   (`par_chunks_mut`, `Base` is 8 bytes/pixel); without `paint_tints` the old `fill_plain` is used.
2. `Base` is written before the level marks: level lines are not part of the base; `level_marks`
   collects all four plane edges with `MarkLine.selected_only`. `level_paints` (slot, edge colour,
   lines) is collected in the same loop; the level's ring still changes only `hit`.
3. `through` is filled after the pass in which `pixel` reads `seen(k)`: `shade`, `alpha`
   (`Tri::alpha`) and `owner` (`self.tris[t].owner`) are kept.
4. `section_paint` for sections is unchanged; `TintPaint` is built only when `clip.is_none()`,
   `cut.is_none()` and `style != Wireframe`.
5. `Image::empty`, `wireframe`, the test constructor and `picture_cancellable` initialise
   `tint_paint: None` or the finished base.

Cost: one pass over the pixels that almost already exists. A full render only grows by writing
`Base` (8 B/pixel) and collecting `through`; the +5% goal for `3d_idle`/the first render still needs
a release measurement.

### 4.5. `Orbit`: cache and repaint path

Implemented in `Orbit::paint` (`orbit.rs:1408`). `self.shown` is still a tuple, but the comparison
is split:

```
same_base:  Arc<Model>, Camera, dark (ground), mesh.is_some() (painter), reboxed, caps
same_tints: Vec<(Id, Rgb)>
```

There is no `PictureScale` in the 053 snapshot, so it is not in the key.

The actual order in `paint`:

1. If `same_base`, `!same_tints`, the picture is on the processor (`!on_card`) and `self.picture`
   (`Option<Arc<Image>>`) exists:
   - `picture.retint(&tints)`; `None` means a full render;
   - convert `rgba` to screen bytes (`screen`) and lay the work-plane marks over it with
     `Image::mark` (if any);
   - upload the new buffer to the texture;
   - `self.picker = Picker::Image(Arc::clone(&picture))`, `self.unmarked = Some(bytes)`,
     `self.marked = Some(plane_marks.to_vec())`, update `self.shown.tints`;
   - return without calling `scene.render_in`.
2. Otherwise draw the whole picture (card or processor), as before; afterwards keep the `Arc<Image>`
   in `self.picture` and the `tints` in `self.shown`.
3. A `same_base` change (camera, model, visibility, style, section box, scale) means a full render.
   `picture` is cleared in `show_view` and the view resets.
4. There is no half picture; there is no separate camera-stop branch.
5. If `tints` did not change, the texture is not redrawn.

The `rgba` → `Color32` conversion is done once per repaint. Partial texture upload (egui did not
expose it publicly at the time the plan was written) was not done: measure first; if the upload is
above 5 ms, cache the `ColorImage` and patch only the changed pixels.

### 4.6. Picking: separate from repainting

Implemented differently, with the same result: `Picker::Image` (`orbit.rs:201`) stores
`Arc<Image>` rather than a copy. `Image` stays immutable, `retint` returns a new `Vec<u8>` and does
not touch `Image`; there is therefore no deep clone of `rgba` on a repaint. A separate `Picking`
structure was not needed.

Checked by `retint_keeps_picking`: `pick`, `face` and `point` on a pixel grid match the ordinary
picture and a full render with the same tints; the repaint returns `Some` and does not change
`Image`. A tint in shaded/hidden-line does not change `hit`/`depth`. Wireframe stays on the full
render, so the picker does not need the current `tints`.

### 4.7. Overlays: marks, caps, wireframe

| Case | Actual solution |
|---|---|
| Level marks (lines and ring) | `MarkLine.selected_only`: the two nearer edges are drawn only for a tinted level; the ring is picking only, the base does not change |
| Section box and its caps (`Image::capped`) | **Fallback** to a full render: `tint_paint` is not built for `cut.is_some()`, and `capped` clears the base |
| `VisualStyle::Wireframe` | **Fallback** to a full render: `tint_paint` is not built |
| `VisualStyle::HiddenLine` | The fast path works: the same formula, `flat = true`, the same `edge`/outline |
| `VisualStyle::Shaded` (default) | The fast path works, including transparency |
| `clip.is_some()` (section) | Already handled by `retint_section`; `TintPaint` is not built |
| A picture with an image/texture | The base stores the already rendered pixels; the fast path works |
| Half picture | **Not applicable to 053**: there is no `PictureScale::Half`/`render_in_scaled` in the snapshot |
| No `tint_paint` (frame too large) | **Fallback** to a full render, as before |
| `Look::plain` | The fast path works: `base` already accounts for `plain` |
| Point-cloud dots (`Scan`) | `whole = false`, `mix(base, tint)`, as in `pixel` |
| Skinned/curve | `base` already contains the smoothed colour; `mix` as usual |

### 4.8. Card path (do not regress)

SPEC-053 does not change the card path; `Gpu::encode` already makes a tint cheap: when `tints`
change it rewrites the owner buffer and does not redraw the surfaces (`Frame::Picture`).
Requirements:

1. Do not break this: with an unchanged camera/model and only other `tints`, do not call a full
   `prepare`/mesh upload. Met: `Orbit` does not interfere with this path.
2. Do not rewrite the whole owner buffer when 1–2 elements changed. **Not done**; deferred to a
   separate task to avoid touching `Frame::Picture`. The card code did not change; the 1.3 ms
   figure was not measured after this change.
3. On the card, `Frame::Picture` must stay selected when only the tint changes. Unchanged.

### 4.9. Order of application

Done in one working tree, in the order below; atomic commits are already split:

1. Core: `TintPaint`/`Base`, `Image::retint`, construction in `picture_cancellable`, bit-exact
   tests.
2. `Orbit`: `same_base`/`same_tints`, `picture: Arc<Image>`, repaint, texture, `unmarked`,
   `Picker::Image(Arc<Image>)`.
3. Plan: the synchronous fallback was removed (`retained.rs`).
4. Partial card owner writes — not done (a separate task).
5. Measurements and documentation: `redraw` extended, `docs/performance.md` and
   `docs/3d-acceleration-plan.md` updated; the new `baseline.json` numbers are not recorded yet.

## 5. Files and functions

| File | What was done |
|---|---|
| `crates/core/src/view3d.rs` | `Image` (+`tint_paint`), `TintPaint`/`Base`/`Through`/`LevelPaint`/`MarkLine`, `Image::retint`, `picture_cancellable`/`pixel`, level marks, `Image` constructors, `draw_marks`/`draw_line` |
| `crates/core/src/view3d/caps.rs` | `capped` clears `tint_paint` (fallback) |
| `crates/core/src/view3d/gpu.rs` | `MarkLine.selected_only` in the card's level picking |
| `crates/ui-egui/src/orbit.rs` | `Picker::Image(Arc<Image>)`, `picture`, `same_base`/`same_tints`, repaint branch, texture, `unmarked`; `retints`/`drawn` counters under `cfg(test)` |
| `crates/ui-egui/src/gpu.rs` | `MarkLine.selected_only` when drawing marks |
| `crates/ui-egui/src/editor/document.rs` | Unchanged; checked that `hover3d`/`tints` do not force an extra render — no changes were needed |
| `crates/ui-egui/src/editor/lit3d.rs` | Unchanged; the same `Orbit` gives the family editor the same path |
| `crates/ui-egui/src/retained.rs` | Removed the synchronous fallback threshold in `retint` |
| `crates/ui-egui/src/tests.rs` | UI test for crossing elements and moving inside one element |
| `crates/ui-egui/examples/redraw.rs` | `*_hover_change_*`, thread count |
| `docs/performance.md` | Hover section: implementation, new metrics, old numbers marked historical |
| `docs/3d-acceleration-plan.md` | "Hover and selection" is done for the processor too |
| `docs/performance/baseline.json` | Added a `hover_retint` block with status `pending`; numbers after a release run |
| `translations/{project,ui}/*.po`, `*.pot` | `cargo i18n update`: only line references after the code moved; texts unchanged |

Pointers (as of 2026-12-06):

- `orbit.rs:1408` `paint`; `orbit.rs:1426` `same_base`; `orbit.rs:1427` `same_tints`;
  `orbit.rs:1447` the `retint` branch; `orbit.rs:371` `picture`; `orbit.rs:201` `Picker::Image`.
- `view3d.rs:3999` `picture_cancellable`; `view3d.rs:4131` `pixel`; `view3d.rs:5194` `Image`;
  `view3d.rs:5298` `retint`; `view3d.rs:5281` `retint_section`; `view3d.rs:4344` `MarkLine`;
  `view3d.rs:4364` `level_marks`; `view3d.rs:5217` `TintPaint`.
- `retained.rs:367` `Retained::paint`; `retained.rs:559` `retint` (threshold removed).
- `gpu.rs:1272` `encode`; `gpu.rs:1360` owner buffer; `gpu.rs:795` OpenGL refusal — unchanged.

## 6. Tests and measurements

Tests are written and run on CI PR #738; they were not run locally (see §0, item 2).
Locally checked: `cargo check` (core + ui-egui + the example), `cargo clippy -- -D warnings`,
`cargo fmt --check`.

### 6.1. Core: bit-exact equality

Actually added in `view3d::tests`:

1. `retint_matches_a_full_render` — sample house, orthographic and perspective, tint sets: empty;
   a wall; selection + hover; the floor; a level; glass. `retint(tints)` is compared with
   `picture_cancellable(..., tints)` byte for byte. `retint_restores_the_plain_picture` is covered
   there as well (an empty set returns the original `rgba`) and is not a separate test.
2. `retint_matches_a_full_render_in_hidden_line` — the same sets in `HiddenLine`.
3. `retint_keeps_picking` — `pick`, `face` and `point` on a pixel grid match the ordinary picture
   and a full render with the same tints; the repaint returns `Some` and does not change `Image`.
4. `retint_does_not_paint_a_level_head_ring` — the ring is picking only; the level lines take the
   tint.
5. `retint_uses_the_same_mix_and_blend` — an edge, a fill and glass are checked against
   `mix`/`blend`.
6. `retint_is_none_past_the_budget` — a frame past the budget and a picture without a base return
   `None`.
7. `picture_still_matches_its_old_self` — the base does not change `rgba`, picking, faces or
   coverage.

Not covered by tests (left for CI/an extension): highrise and tower, point-cloud dots (`Scan`),
skinned/curve, a separate `surface` check after a repaint.

### 6.2. UI: cache and one frame

One test was added in `crates/ui-egui/src/tests.rs`:
`a_change_of_hover_repaints_the_3d_picture_from_its_base`. It checks that moving the pointer inside
the same wall leaves `retints`/`drawn` unchanged, while moving to another wall increases `retints`
and does not increase `drawn`.

The `retints` and `drawn` counters are added to `Orbit` under `#[cfg(test)]` only. The other
scenarios (camera, section box/wireframe fallback, card path) are not covered by tests; their
behaviour is ensured by the code (`same_base`, `tint_paint: None`) but was not exercised by this
change.

### 6.3. Benchmark

`crates/ui-egui/examples/redraw.rs` was extended:

1. The current `idle`/`hover` scenarios are kept.
2. A "change element" scenario was added: the pointer alternates between two points; the example
   reports `3d_hover_change_{median,p95,max}` and `plan_hover_change_*`.
3. The JSON includes the thread count; the resolution and fixture are as before.
4. Counters for full renders, repaints, uploads or fallbacks were not added to the example (only
   `retints`/`drawn` in `Orbit` under `cfg(test)`).
5. The new numbers in `docs/performance/baseline.json` and `docs/performance.md` are not recorded
   yet: the `hover_retint` block has status `pending`.
6. **Measure release only.** The first manual run after implementation used a debug build
   (`target/debug/bimcraft`); its lag is not representative. The command below runs release; for a
   1280 × 800 window and highrise, `3d_hover_change_p95` is expected to be within 16.7 ms.

Command:

```sh
cargo run --release -p bimcraft-ui-egui --example redraw
```

### 6.4. Manual checks

**Not performed yet** (the target OpenGL machine is needed). These remain for acceptance:

1. Open the sample house / highrise in 3D on an OpenGL machine (software path) and move the cursor
   over walls, windows, floors and furniture: the highlight must not "chase" it.
2. Select an element and move over others: selection and hover do not conflict, and leaving an
   element clears the hover instantly.
3. Glass windows: the highlight of the wall behind the glass and of the glass itself looks like a
   full render.
4. Level marks: the level highlight colours the lines but does not paint the "head".
5. Section, section box, wireframe, hidden line: behave as before (a full render where a fallback
   is declared).
6. Family editor: forms, nested instances, reference planes and lines.
7. A sheet with a 3D view, PNG/PDF: the picture has no hover highlight, as it should.

## 7. Acceptance

Status as of 2026-12-06: the code and tests are ready; the measurable items await a release run and
CI.

1. **Awaiting a measurement.** On the `redraw` stand (highrise, 1280 × 800, software path)
   `3d_hover_change_p95` ≤16.7 ms, `max` ≤33 ms, `median` ≤4 ms; `3d_idle` no worse than +10%;
   `plan_hover_p95` ≤4 ms. The first manual run was on a debug build and does not count.
2. **Tests written, running on CI.** Bit-exact equality of `retint` with the full render on the
   tint sets, including transparency, edges, marks, shaded and hidden-line. A green run of PR #738
   is a mandatory condition.
3. **Implemented and covered by a test.** Picking, faces and points after a repaint are unchanged
   (`retint` does not touch `hit`/`depth`/`owners`; `retint_keeps_picking`).
4. **Unchanged.** Click, Tab, box selection, handles, dimensions, drag and orbit: no changes in
   these paths.
5. **Not measured.** The card path is unchanged; on highrise a tint change should remain ~1.3 ms.
6. **Implemented.** Plan: the synchronous fallback threshold was removed; a build remains only for
   a different tessellation. The large-element measurement is up to the user.
7. **Fits by estimate.** The `Base` is 8 B/pixel, ≈8.2 MB at 1280 × 800; `picture` is cleared when
   the view is reset, and `Arc<Model>` is not held longer than before.
8. **Partial.** `docs/performance.md` and `docs/3d-acceleration-plan.md` are updated with the
   explanation; `baseline.json` has the `hover_retint` block with status `pending` — the new
   numbers are not recorded yet.
9. **Checked locally and in CI.** Locally `cargo fmt --check`,
   `cargo clippy -p bimcraft-core -p bimcraft-ui-egui -- -D warnings`, `cargo check` and
   `cargo i18n check` pass. `cargo test`/`cargo build` were not run locally (project rule); the
   tests run on CI PR #738. The first CI run failed on stale catalog references; fixed by
   `i18n: refresh catalog line references`, and the second run is in progress.

## 8. Risks and mitigations

| Risk | Actual mitigation |
|---|---|
| The repaint does not match the render on transparency | `Through` keeps `shade`/`alpha`/`owner`; `retint` replays `blend`/`max(0.35)`; a glass test |
| Level marks paint the "head" | `MarkLine.selected_only`; the ring changes only `hit`, the base is the surface owner; a test |
| The cache sticks to an old camera/model | `same_base` is separate from `same_tints`; `picture` is cleared in `show_view` and the resets; a change means a full render |
| `Arc::make_mut` clones `rgba` because of the picker | `Image` is immutable; `retint` returns a new buffer; `Picker::Image(Arc<Image>)` |
| Memory in large windows | `TINT_PAINT_BUDGET` 128 MiB and a 16 Mpixel limit; past them, a full render |
| The full render got slower because of building the base | The base is built in the same pass; the `3d_idle`/first-render measurement is not taken yet — check on release |
| The measurement or manual check was done on a debug build | Count release only: the per-pixel `retint` is tens of times slower in debug; the first such run already happened and did not count |
| Half picture and camera stop | **Not applicable to 053**: there is no half picture |
| The card path degrades | `Frame::Picture`/`encode` are unchanged; the 1.3 ms figure was not measured |
| The plan fallback remains | The threshold was removed; a worker rebuild is not needed by the code; the large-element measurement is up to the user |

## 9. Work plan and atomic commits

Done and pushed in PR #738; the split came out as follows:

1. `3d: repaint tints without rasterizing the scene` — core: `TintPaint`/`Base`/`Through`/
   `LevelPaint`/`MarkLine`, the field in `Image`, `Image::retint`, construction in
   `picture_cancellable`, level marks, the section-box/wireframe fallbacks, bit-exact tests.
2. `3d: retint the hovered element in the next frame` — `Orbit`: `same_base`/`same_tints`,
   `picture`, the repaint branch, texture, `unmarked`; `Picker::Image(Arc<Image>)`; UI test.
3. `plan: no full rebuild on hover` — removed the synchronous `retained::retint` fallback.
4. `perf: measure the hover retint path` — `redraw`, `docs/performance.md`,
   `docs/performance/baseline.json` (`pending` block), `docs/3d-acceleration-plan.md`.
5. `i18n: refresh catalog line references` — CI fix: only line references in `.pot`/`.po` changed.

The family editor did not get a separate commit: it uses the same `Orbit` and the same path. The
card did not change (partial owner writes are a separate task). The release baseline is not
recorded yet: it needs a release run; the tests run on the current PR's CI.

Commit rules are from `~/.config/opencode/git-and-ci-rules.md`: atomic commits, `git diff`/
`git status` before a commit, and after a push wait for green CI and fix failures with separate
commits. Do not change the PR title or description without a direct user request.

## 10. Open questions

1. **Base size.** Decided: `Base` is 8 B/pixel, `TINT_PAINT_MAX_PIXELS = 16 Mpixels`,
   `TINT_PAINT_BUDGET = 128 MiB`. This covers 1280 × 800 (≈8 MB), 4K (≈66 MB) and 5K (≈118 MB);
   frames larger than 16 Mpixels (6K+) use the full render.
2. **Wireframe.** Decided: fallback to a full render; a fast path is a separate task if needed.
3. **Section box.** Decided: fallback; `TintPaint` is not built and `capped` clears it.
4. **Card.** Decided: do not change it in this spec; partial owner writes are a separate spec.
5. **Plan.** Decided: unconditional repaint, the threshold removed; a worker rebuild only if a
   measurement of the largest element shows it is necessary.
