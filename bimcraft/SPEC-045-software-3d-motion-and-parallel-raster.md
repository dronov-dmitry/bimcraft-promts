# SPEC-045. Software 3D: half resolution while moving and a parallel rasterizer

Status: **draft**, implementation required
Date: 2026-11-28
Project: BIMCraft 033.1 (Rust; `crates/core/src/view3d.rs`, `crates/ui-egui/src/orbit.rs`,
`crates/ui-egui/src/gpu.rs`, `crates/ui-egui/src/bench.rs`)
Source: on the machine where wgpu picked OpenGL, the BIMCraft 3D view is unavailable: `Gpu::new`
explicitly refuses GL (`gpu.rs` :792–797). So 3D is always drawn by the software rasterizer
(`Scene::picture_cancellable`). An empty project is 16.6 ms/frame; the sample house under orbit is
156.7 ms/frame (the window's CPU pass ~154 ms). The software path itself must be sped up without
changing the idle result.
Related: SPEC-044 (shared roof contour), PR #667, #670–#675 (performance cache: scene update after
an edit, not every frame), PR #631 (window on the CPU, not the 3D scene).
Task type: performance of software 3D. The model, `.bimc`, `FORMAT`, commands, IFC and the GPU path
do not change.

> **In short.** Make two changes at once:
> 1) while the 3D camera moves, draw the picture at **half resolution** and stretch it to the screen;
>    when movement stops, draw full resolution once;
> 2) extend the **parallelism** of `Scene::picture_cancellable` to all the passes that are still
>    computed by a single thread, keeping the same frame bit for bit.
>
> The goal is not "prettier", but 30+ FPS under orbit on the sample house on the current machine
> without hardware 3D.

## 0. General working rules

1. Language — Russian; code, comments and strings — English; window strings — `msg!`/`t()`/`tf()`.
2. Tests — only on request; CI separately. `check`, `build`, `clippy` (without
   `--all-targets`), `fmt --check`, `i18n check` are allowed.
3. **Commits are atomic.** One commit — one logically complete change:
   (a) picture scale and `Image`/`Picker`; (b) choosing half while moving; (c) parallel passes;
   (d) tests; (e) documentation. Do not mix unrelated changes.
4. Before a commit — `git diff` and `git status`; do not capture build artifacts or temporary files.
5. After a push — wait for green CI; on failure fix it with a separate atomic commit.
6. No new dependencies; no `unsafe` is added.
7. The project format and the model do not change.

## 1. The essence of the problem

### 1.1. Where 3D is drawn

| Layer | File | What it does |
|---|---|---|
| 3D scene | `crates/core/src/view3d.rs` | triangles, camera, `Scene::render_in`, `Scene::picture_cancellable`, `Image` |
| 3D window | `crates/ui-egui/src/orbit.rs` | `Orbit::paint`, `Shown`, `Picker`, choosing the card/CPU |
| Card | `crates/ui-egui/src/gpu.rs` | `Gpu::new`; refuses immediately on `Backend::Gl` |
| Benchmark | `crates/ui-egui/src/bench.rs` | real window, `view 3d` steps, `orbit`, frame timings |

### 1.2. Measurements on the current machine

`./target/debug/bimcraft --bench` (930×972, GL `NVC1`):

| Scene | Orbit median | CPU median |
|---|---:|---:|
| Empty project | 16.6 ms | ~16 ms |
| Sample house | **156.7 ms** | **154 ms** |

callgrind on the sample house:

- `bimcraft_core::view3d::Scene::picture_cancellable` — the main hot path;
- `view3d::paint_mark`, `Camera::project`, `edge_at`;
- `__sincos_sse2`, `memcpy`.

This is the **CPU rasterizer**, not the card. On an empty scene it keeps up; on a model with geometry
it does not.

### 1.3. Why the card does not help

```rust
if state.adapter.get_info().backend == wgpu::Backend::Gl {
    return Err("needs Vulkan, Metal or DirectX 12, and the window is on OpenGL");
}
```

Log: `window up: NVC1 (Gl, ...)`. A test with `WGPU_BACKEND=vulkan` gave 170.8 ms, that is, even there
it is not a hardware Vulkan but a software adapter that is available. So on this machine only the
software path remains; that is what we speed up.

### 1.4. What is already parallel

`Scene::raster_cancellable` already splits the frame into 32-row bands and distributes triangles into
buckets; the final `rgba` fill is also split into 8192-pixel chunks. But:

- `wireframe` — a separate path, not banded;
- `ambient`, `outlines`, `dots`, `section_paint`, `level_marks` and some of the final passes
  (`edge_at`, `paint_mark`, `Camera::project`) are not computed in parallel everywhere;
- the pool activation threshold (`w*h >= 256*256 && tris >= 128`) disables parallelism on small windows
  or small scenes where it is still needed;
- `render_pool` already exists — use it.

## 2. Goals

1. While the 3D camera moves, draw the picture at **half resolution** (0.5 on each axis),
   stretch it to the screen; at rest — full resolution.
2. Treat as movement: orbit/pan (drag), wheel, pinch, 3D mouse (`Input::motion`), dragging the
   section box and any other camera change in this frame.
3. Remove redundant full redraws: during movement — only half, after stopping — one full.
4. Parallelize the remaining passes of `picture_cancellable` by bands/chunks through `render_pool`.
5. Keep the **same frame bit for bit** at rest: the full resolution after stopping equals the current one.
6. Do not change picking: during movement picking is not needed; after stopping — full `Image`/`Picker`.
7. Keep the GPU path unchanged: if the card is available, low-res is not enabled.
8. Achieve 30+ FPS under orbit on the sample house on the current machine.

## 3. Non-goals

- Do not add Vulkan/Metal/DX12 and do not fix the card's GL path.
- Do not change geometry, materials, ambient shadows, edges and the section box.
- Do not change `Scene::raster_cancellable` where it is already correct, except to spread the scheme.
- Do not change models, commands, `.bimc`, IFC, GLB.
- Do not do geometry LOD (triangle simplification) — only picture resolution.
- Do not change the idle view or `--bench`/`render` screenshots.

## 4. Key decision

### 4.1. Picture scale

Introduce `PictureScale` (or `RenderScale`) in `view3d`:

```rust
pub enum PictureScale {
    Full,
    Half,       // 0.5 on x and y: four times fewer pixels
}
```

`Scene::render_in(cam, tints, look)` stays full and is used at rest.
Add:

```rust
Scene::render_in_scaled(cam, tints, look, PictureScale) -> Image
Scene::picture_cancellable_scaled(cam, clip, tints, look, scale, cancelled) -> Image
```

- `Half` creates the camera `cam.sized(w / 2, h / 2, lens)` with the same target/scale/angle;
- `Image` gets the actual `width`/`height` (half) and **logical** `view_width`/
  `view_height` (full);
- `Image::pick`, `face`, `covered`, `index` map view coordinates to picture pixels:
  `x * width / view_width`, `y * height / view_height`;
- `Scene::surface_in` uses the same map;
- `Image::draw_marks`/`draw_plane` on a half picture are either not called or map coordinates;
  simpler: the half picture is for display only, marks/planes are drawn on top on the full screen, as
  `plane_marks` does now.

`Picker::Image` stores an `Image` with the logical size; `Picker::at` gets view coordinates and passes
them to `Image::pick`, which scales itself. During a drag picking is not used; after stopping a full
`Image` and a full-resolution `Picker` arrive.

### 4.2. When half

In `Orbit::paint` compute:

```rust
let moving = o.drag.is_some()
    || wheel != 0.0
    || pinch != 1.0
    || input.motion.is_some()
    || reboxed.is_some()
    || o.select.is_some();
```

- `moving` → `PictureScale::Half`;
- otherwise → `PictureScale::Full`.

`Shown` (the frame cache in `orbit.rs` :330) gets a `scale` field (or `moving`), so that:

- during movement full is not redrawn every frame;
- after release, redraw full once and call `ctx.request_repaint()`;
- do not consider half an "exact" frame: `exact = scale == Full`;
- do not change `Picker` to half while movement is in progress.

Additionally:

- the half texture is set with `TextureOptions::LINEAR` so that stretching is not stepped;
- if the full frame after stopping is not ready yet, half stays on screen, then is replaced;
- in `bench` the `orbit` step must show an FPS increase, and `idle` after it — a full frame.

The half threshold can be made adaptive: start at 0.5; if the idle full frame is still > 50 ms,
allow 0.33. In the first implementation — fixed 0.5, to avoid multiplying states.

### 4.3. Parallelism

Bring `Scene::picture_cancellable` to a single scheme: **row bands, disjoint slices, no locks**.

- `raster_cancellable` already splits into 32 rows — do not break it; lower the pool threshold so it
  works on small pictures/scenes too.
- `wireframe` split into bands the same way: each band writes only its own pixels/depth.
- `ambient` and `outlines` computed by bands: the result depends only on `depth`/`plane`, bands are
  independent.
- `dots` (scan dots) — by bands; keep the order within a band.
- `section_paint` (base/edges) — by bands; for base without tint use the same `pixel`.
- `level_marks`/`outline` — draw by bands or at least split by rows; keep the order of strokes.
- Preliminary triangle passes (`light`, `shade`, `corner_light`) — `par_iter` over triangles; each
  element writes only its own slot.
- Keep the final `rgba` fill as `par_chunks_mut`, but check that it does not become a bottleneck:
  with half it is four times smaller.
- Check `cancelled()` in every band; on cancellation return `Image::empty`.
- Use the existing `render_pool`; do not create a pool per frame.

Requirement for the result: **the parallel frame equals the sequential one bit for bit**. For this:

- triangles are processed in a stable order;
- on equal depth the same triangle wins as now (do not change the `>`/`>=` comparison);
- transparent surfaces and dots are processed in the same order;
- each grain writes only its own pixels; there are no shared `Vec`s with `push`.

### 4.4. GPU path

`Orbit::paint` first tries the card, as now. Half is enabled **only** in the CPU branch
(`!self.on_card` / `Picker::Image`). If the card works, the frame is drawn as before, full, and there
are no half textures.

## 5. Expected result

On the current machine (GPU path unavailable, GL `NVC1`, 930×972 window, sample house):

| Metric | Now | Target |
|---|---:|---:|
| Orbit median | 156.7 ms | **≤ 40 ms** |
| Orbit p95 | 164 ms | ≤ 60 ms |
| Idle full frame | ~156 ms | unchanged in quality |
| Empty project | 16.6 ms | no worse |

On a machine with 4+ cores and no hardware 3D the minimum is **30 FPS under orbit**; on 8 cores —
better. The exact numbers depend on the CPU; the main point is that half gives four times fewer
pixels, and parallelism gives several more times.

## 6. Tests (describe; run only on request)

1. **The full frame did not change.** `render_in` and `render_in_scaled(Full)` give an identical
   `Image` (`same_as`).
2. **Half frame.** `render_in_scaled(Half)` has `width/height` half as large, `view_width/height`
   full; `pick` in view coordinates finds the same element as full (on a stationary camera).
3. **Half during movement.** In a UI test with drag the camera draws half; after release — full;
   `Shown`/`Picker` are updated, `request_repaint` does not spin endlessly.
4. **Parallel == sequential.** For the sample house and a set of scenes: `picture_cancellable` with a
   pool and with `render_pool=None` give identical `rgba`, `hit`, `depth`, `owners`, `faces`.
5. **Bands do not overlap.** Each band writes only its own rows; there are no races (safe Rust,
   disjoint `par_chunks_mut`).
6. **Wireframe.** Parallel wireframe equals sequential; the half version is correct.
7. **Cancellation.** `cancelled()` in any band returns `Image::empty`, not half a frame.
8. **Bench.** `--bench` on the sample house: `orbit` median ≤ 40 ms, `idle` after it — a full frame;
   the idle screenshot matches the current one.

## 7. Compatibility

- The model, `.bimc`, `FORMAT`, commands, IFC/GLB do not change.
- At rest the picture and picking are the previous ones, bit for bit.
- The GPU path does not change; half is only the CPU fallback.
- `--bench`/`render` at rest give the previous result.
- No new dependencies.

## 8. Definition of done

- [ ] `PictureScale::{Full, Half}` and `render_in_scaled`/`picture_cancellable_scaled`.
- [ ] `Image` stores the logical size and scales `pick/face/covered/index`.
- [ ] `Orbit::paint` chooses half on drag/wheel/pinch/3D mouse/section box, full at rest.
- [ ] `Shown` accounts for the scale; after stopping one full frame and `request_repaint`.
- [ ] All passes of `picture_cancellable` not yet parallel go by bands through `render_pool`.
- [ ] The parallel and sequential frames are equal bit for bit.
- [ ] The GPU path is untouched.
- [ ] Bench sample house: orbit median ≤ 40 ms; idle full unchanged.
- [ ] `cargo check --workspace` and `cargo fmt --check` pass; tests — on a separate request.

## 9. Change map

| File | What changes |
|---|---|
| `crates/core/src/view3d.rs` | `PictureScale`, `render_in_scaled`, `picture_cancellable_scaled`, `Image` with logical size, parallel `wireframe`/`ambient`/`outlines`/`dots`/`section_paint`/`level_marks` |
| `crates/ui-egui/src/orbit.rs` | `Orbit::paint`: choosing half while moving, `Shown` with scale, `Picker::Image` with logical size, full after stopping |
| `crates/ui-egui/src/bench.rs` | no API change; used to verify orbit/idle |
| `crates/core/src/view3d.rs` tests | equality of full/half, parallel/sequential, cancellation |
| `crates/ui-egui/src/tests/` | half on drag, full after, pick after stopping |
| `docs/areas/views-and-graphics.md` | software 3D: half while moving and parallel bands |
| `docs/performance.md` | measurements and thresholds |

## 10. Risks

| Risk | How we mitigate it |
|---|---|
| The half frame "floats" in pixels when stretched | `TextureOptions::LINEAR`; full after stopping |
| Picking on half finds the wrong element | picking is not used during movement; after — full `Image` |
| Parallel bands change the order at equal depth | stable triangle order and the same `>` comparison |
| Transparency/dots are drawn in the wrong order | a second pass over the same bands, order within a band |
| The pool is disabled on small scenes | lower the threshold; one pool per process |
| Half is enabled while the card works | half only in the `Picker::Image`/`!on_card` branch |
| Idle screenshots changed | full frame after stopping and the `same_as` test |

## 11. References

- `crates/ui-egui/src/gpu.rs` :792–797 — refusal of GL for the 3D card.
- `crates/core/src/view3d.rs` :3762 `render_in`, :4139 `picture_cancellable`, :5260 `Image`,
  :5437 `pick`, :5685 `surface_in`.
- `crates/ui-egui/src/orbit.rs` :201 `Picker`, :330 `Shown`, :1391 `paint`.
- `crates/ui-egui/src/bench.rs` — scenario and frame timings.
- Open PRs #667, #670–#675 — scene update after an edit, not every frame; #631 — window on the CPU,
  not the 3D scene.
