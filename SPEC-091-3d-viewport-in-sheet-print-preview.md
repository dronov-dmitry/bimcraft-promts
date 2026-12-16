# SPEC-091. 3D viewport missing in the sheet print/export preview

- **Number:** SPEC-091
- **Date:** 2026-12-16
- **Status:** draft, implementation required
- **Base:** `BIMCraft-087` (working tree after SPEC-087; current `main`); project format, core, commands and the export itself are unchanged
- **Source:** user feedback of 2026-12-16: “on the preview when printing a PDF sheet the 3D viewport is not visible; write a separate spec on this”
- **Related:** `crates/ui-egui/src/export/mod.rs` (`Preview`, `Preview::ask`, `Preview::shown`, `Preview::show`, `Dialog::export_side`), `crates/ui-egui/src/canvas.rs` (`paint`, `paint_to`, `paint_prim`, `PlanCache::pictures`), `crates/ui-egui/src/paper.rs` (loading `Prim::Image` on a sheet), `crates/core/src/sheet.rs::view_into` (`Element::View3D` → `Prim::Image`), `crates/core/src/export/formats/mod.rs::styled`, `crates/core/src/render.rs` (`Prim::Image`, `raster`), `crates/core/src/pdf.rs`, `crates/core/src/export/formats/picture.rs`, `docs/areas/export.md`, `crates/ui-egui/src/tests/export.rs`
- **Task type:** UI export/print preview fix: load and pass textures for `Prim::Image`; no project schema, core, PDF/PNG/SVG writer or output changes.

> **In brief.** Export/Print preview does not draw rasterised pictures of the drawing:
>
> 1. **Root cause found.** `Preview::show` calls `canvas::paint(&painter.with_clip_rect(clip), at, drawing, &[], None, setup.hairlines, &[])` — the last `pictures` argument is empty. In `canvas::paint_prim`, the `Prim::Image` arm draws only `if let Some(texture) = pictures.next()`, so with an empty slice every `Prim::Image` is silently skipped. A sheet's 3D viewport is exactly a `Prim::Image` (`sheet.rs::view_into`, `Element::View3D`: `d.push(Prim::Image { … })`), as are section/elevation/detail background pictures and imported images/scans. The actual export (PDF, raster formats, SVG) handles `Prim::Image`; only the on-screen preview loses it.
> 2. **Fix.** Extract a shared texture loader `load_pictures(ctx, drawing, name, options)` in `canvas.rs` returning `TextureHandle`s in `Prim::Image` order; `Preview` gets a `pictures` cache (textures + display-setup key) and loads them once for the actually drawn `drawing` (`styled` if present, otherwise `paged.drawing`), passing `TextureId`s to `canvas::paint`. The cache is reset/reloaded on source/model change, region, colour mode/hairlines and dialog close; textures are not recreated per frame.
> 3. **Scope.** Preview of all paged formats (PDF including PDF with Content = Pictures, PNG/JPEG/JXL etc.), for both `Destination::File` and `Destination::Printer` (the print button uses the same `Preview::show`). Restores the 3D viewport on a sheet, the standalone 3D view, section/elevation/detail pictures and any other `Prim::Image` in plans/sheets. Output PDF/PNG/print files do not change.
> 4. **Tests.** UI test with a sheet and `place {"view": "{3D}"}`: the preview uploads a `Prim::Image` texture and draws a textured `Shape::Mesh` with it (fails before the fix); cache test (no per-frame uploads), reload on colour/region/model changes, greyscale test; existing preview/export tests stay green. Tests are not run without the user's direct request (CI runs them).

## 0. General rules of work

1. Communication language is Russian; code, comments, function names and diagnostics are English; UI strings go through `t`/`tf`/`msg!`/`ui_msg!`; no new translation strings are needed for this task.
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** in this task without the user's direct request (`~/.config/opencode/rust-rules.md`). Allowed checks: `cargo fmt --check`, `cargo check`, `cargo clippy` (without `--all-targets`), `cargo i18n check`. CI runs the tests.
3. No new dependencies; no `unsafe`; the core (`crates/core`) and `.bimc` format do not change.
4. Repository documentation (`docs/`, `README.md`) is English; this SPEC is a personal document.
5. Atomic commits, each leaving the workspace buildable:
   - UI preview: shared texture loader + `Preview` cache and `pictures` passed to `canvas::paint`;
   - tests and documentation (optionally separate commit).

## 1. Actual state on `BIMCraft-087`

### 1.1. What exists today

| Layer | Where | Current state |
|---|---|---|
| Preview screen | `crates/ui-egui/src/export/mod.rs:~108` (`struct Preview`), `~1043-1105` (`ask`, `shown`), `~1110-1196` (`show`) | `Preview` caches `of` (source + model pointer), `made` (`Arc<Paged>`), `shown` (region crop + `styled` for colour/hairlines). `Preview::show` draws pages, margins and clip on the `painter`, computes `at: Place { origin, k, paper: true, hide: None }`, and calls `crate::canvas::paint(&painter.with_clip_rect(clip), at, drawing, &[], None, setup.hairlines, &[])`. The last argument — **empty `pictures`** — is the only place the preview is painted. |
| Why pictures vanish | `crates/ui-egui/src/canvas.rs:973` (`paint`), `1015` (`paint_to`), `1035` (`paint_prim`) | `paint_to` creates an iterator over `pictures: &[TextureId]` and passes it to `paint_prim`. The `Prim::Image { … }` arm in `paint_prim` (`~1122`) is `if let Some(texture) = pictures.next()` — only then it builds an `egui::Mesh` with `texture_id`; with an empty iterator nothing is drawn. `outside(Prim::Image)` always returns `false`, so the primitive is not culled, but it produces no output. One `TextureId` per `Prim::Image` in `drawing.prims` order. |
| Where a sheet gets `Prim::Image` | `crates/core/src/sheet.rs:654-671` (`view_into`, `Some(Element::View3D(v))`) | For a 3D view on a sheet: `let img = scene.render_in(&cam, &[], &look)` (+ `img.capped(...)` when `section_box`), then `d.push(Prim::Image { at: (ox, oy), width: img.width, height: img.height, rgba: img.rgba, ink: false, angle: 0.0 })`. Other sheet views (sections/elevations/details) can push `Prim::Image` too (`sheet.rs:621`, `636`), and `sheet::draw_view` for a standalone 3D view uses the same `view_into`. |
| Other `Prim::Image` in drawings | `crates/core/src/render.rs` (`4695`, `4768`, `4857`, `6557` etc.), `sheet.rs` | Imported images/PDFs, scans/point clouds, background grids/pictures, section/elevation/detail pictures etc. are all `Prim::Image`, so they disappear in the preview too. |
| How other views do it | `crates/ui-egui/src/paper.rs:69-79`, `canvas.rs:370-385` (`PlanCache::pictures`) | On-screen sheet (`paper.rs`): when the drawing changes, uploads `ColorImage::from_rgba_unmultiplied` as `"sheet picture"` textures with `TextureOptions::LINEAR`, keeps `Vec<TextureHandle>` and passes `Vec<TextureId>` to `paint`. Plans (`PlanCache::pictures`): the same for `"plan picture"` with `TextureOptions::NEAREST`, cached by `Weak<Drawing>`. The preview has no equivalent. |
| The export itself | `crates/core/src/export/formats/document.rs` (PDF), `pdf.rs:~305` (`Prim::Image`), `formats/picture.rs` (`pages` → `render::raster`), `render.rs:9913` (`Prim::Image`), `render.rs::svg` (`Prim::Image` → PNG data URI) | The PDF writer draws `Prim::Image` through `tiny_skia` (both vector and `options.pdf.raster` modes); raster formats use `render::raster`; SVG embeds the picture. The output file already contains the 3D view; only the on-screen preview in `export/mod.rs` is empty. |
| Styling and cropping | `crates/core/src/export/formats/mod.rs:92-151` (`styled`), `crates/core/src/render.rs:336-352` (`Prim::Image::cropped`), `crates/core/src/export/mod.rs:288-320` (`Paged::cropped`), `Preview::shown` | `Preview::shown` crops `Paged` for `setup.region` (including `Prim::Image` pixels), then when `setup.colour != Colour || setup.hairlines` builds `styled = export::formats::styled(&paged.drawing, setup)`: `styled` keeps `Prim::Image`, and for `Grey`/`Black` converts `rgba` to grey by `luma`. `Preview::show` draws `styled.as_deref().unwrap_or(&paged.drawing)`. Textures must therefore be loaded from this `drawing` and reloaded when the setup changes. |
| Tests | `crates/ui-egui/src/tests/export.rs`, `tests/background_grid.rs`, `family_document.rs`, `tests/family_views.rs` | `export.rs` waits for `preview_ready()` and checks texts/pages/export, but never checks pictures in the preview. Other tests contain custom `egui_kittest::TestRenderer` examples collecting `TexturesDelta` by texture name (`"section"`, `"family-preview"`, `"family-view"`) and walking `h.output().shapes`/`h.render()` to assert painting. |
| Documentation | `docs/areas/export.md:~179-183` | Describes `poll_export` writing the status box; says nothing about preview pictures (a sheet's 3D viewport). |

### 1.2. What is missing

1. `Preview` does not store or load textures for the `Prim::Image` primitives of the drawn drawing; `canvas::paint` gets `&[]`.
2. There is no shared helper loading `Prim::Image` textures for a `Drawing`: the same `filter_map` is duplicated in `paper.rs` and `PlanCache::pictures`.
3. No test checks that the preview of a sheet with a 3D viewport (or any `Prim::Image`) actually draws the picture, nor that textures are not recreated every frame.

## 2. Goals

1. **Pictures in the preview.** `Preview::show` passes `canvas::paint` a non-empty `TextureId` list for all `Prim::Image` primitives of the `Drawing` actually drawn (`styled` if present, otherwise `paged.drawing`). The list has exactly one `TextureId` per `Prim::Image` in `drawing.prims` order (as consumed by `paint_to`/`paint_prim`).
2. **3D viewport on a sheet.** In the preview of a sheet with a placed 3D view (`place {"sheet": …, "view": "{3D}", …}`) the 3D viewport is visible inside its frame on the page exactly as in the exported PDF/PNG: shading/colours/background/section from `img.rgba`, at the right position/scale/crop, without UI theme tinting. The same works for a standalone 3D view in the preview and for section/elevation/detail/imported pictures.
3. **Shared loader.** `canvas.rs` gets a helper:
   ```rust
   pub(crate) fn load_pictures(
       ctx: &egui::Context,
       d: &Drawing,
       name: &str,
       options: egui::TextureOptions,
   ) -> Vec<egui::TextureHandle>
   ```
   which for every `Prim::Image` in `d.prims` does `ColorImage::from_rgba_unmultiplied([width, height], rgba)` and `ctx.load_texture(name, pixels, options)`. The preview uses it with a name such as `"export preview picture"` and `TextureOptions::LINEAR` (the page is reduced on screen; `paper.rs` already uses `LINEAR` for `"sheet picture"`). `PlanCache::pictures` and `paper.rs` can be switched to the helper while keeping their existing names (`"plan picture"`, `"sheet picture"`) and `TextureOptions` (`NEAREST`/`LINEAR`), so there is no third `filter_map` copy and on-screen plans/sheets do not change.
4. **Cache and texture ownership.** `Preview` stores the uploaded `TextureHandle`s (e.g. `pictures: Option<(ShownKey, Vec<egui::TextureHandle>)>` alongside `shown`) so that:
   - with an unchanged drawing/setup across frames, textures are not recreated or re-uploaded per frame/repaint;
   - when the source/model changes (`Preview::ask`, when `of` changes), a new `made` arrives, the region/colour/hairlines change (so `shown` is recomputed), or the dialog closes (`Preview`/dialog dropped), old `TextureHandle`s are dropped and new ones are loaded from the current `drawing`;
   - for multi-page/tiled `layout.pages` the same `TextureId` list is passed to every `canvas::paint` call (`paint_to` creates a fresh `pictures` iterator per call).
5. **Do not break anything.** Vector primitives, page layout (margins, page grid, `clip`), paper colour (`at.paper = true`, white page in dark theme), `setup.hairlines`, status texts "Drawing the preview…"/errors, PDF settings and Export/Print behaviour stay unchanged. Output PDF/PNG/SVG/print files and bytes do not change; core and format are untouched.

## 3. Non-goals

- Do not change the core and export: `sheet.rs`, `pdf.rs`, `picture.rs`, `render.rs`, `export/formats/mod.rs`, core `export/mod.rs`, commands, `.bimc` format.
- Do not change the preview layout/size, Export form, buttons, titles, texts, localisation, PDF/print settings, page order or `AllSheets` behaviour (the preview still shows the first target if it did before).
- Do not change `Preview::ask`/background drawing preparation, and do not move texture loading to a background thread/async upload (upload once on the UI thread per state, as in `paper.rs`).
- Do not downscale/re-encode pictures before uploading: textures receive the same pixels and dimensions as `Prim::Image`; on-screen scaling is done by geometry/sampling (`TextureOptions::LINEAR`).
- Do not change other dialog previews (family, editor, etc.) or the live sheet/3D rendering (`paper.rs`, `PlanCache` only if refactored onto the shared helper with no behaviour change).
- Do not fix other possible preview shortcomings unrelated to `Prim::Image`.

## 4. Key decisions

### 4.1. Shared texture loader in `canvas.rs`

```rust
// crates/ui-egui/src/canvas.rs
use egui::{ColorImage, TextureHandle, TextureOptions};

/// Textures for the pictures `d` holds, in the order `paint` consumes them (one per `Prim::Image`).
pub(crate) fn load_pictures(
    ctx: &egui::Context,
    d: &Drawing,
    name: &str,
    options: TextureOptions,
) -> Vec<TextureHandle> {
    d.prims
        .iter()
        .filter_map(|p| match p {
            Prim::Image { width, height, rgba, .. } => {
                let pixels = ColorImage::from_rgba_unmultiplied([*width as usize, *height as usize], rgba);
                Some(ctx.load_texture(name, pixels, options))
            }
            _ => None,
        })
        .collect()
}
```

- This is exactly the order `paint_to`/`paint_prim` consume `pictures.iter().next()`: one `TextureId` per top-level `Prim::Image`. If `Prim::Text { fallback }` could ever contain `Prim::Image` (it cannot today), the helper and `paint_prim` would have to change together; matching `d.prims` is sufficient here.
- `PlanCache::pictures` (`canvas.rs:~370`) switches to `load_pictures(ctx, d, "plan picture", TextureOptions::NEAREST)` keeping its `(Weak<Drawing>, Vec<TextureHandle>)` cache; `paper.rs` (`~69-79`) switches to `load_pictures(ui.ctx(), &d, "sheet picture", TextureOptions::LINEAR)`. Texture names and filtering stay the same (tests/perception rely on them); one loading path remains.
- The preview calls `load_pictures(ui.ctx(), drawing, "export preview picture", TextureOptions::LINEAR)`: `LINEAR` because the preview always shows the page reduced into the fixed `PREVIEW` area (340×300), like the sheet view in `paper.rs`; without filtering the reduced 3D viewport/picture would look jagged.

### 4.2. Texture cache in `Preview`

In `crates/ui-egui/src/export/mod.rs`:

```rust
/// What the preview was styled by: region, colour mode, hairlines.
type PreviewKey = (Option<[f64; 4]>, Colour, bool);

struct Preview {
    of: Option<(Option<Id>, usize)>,
    answer: Option<Receiver<Result<Paged, String>>>,
    made: Option<Result<Arc<Paged>, String>>,
    shown: Option<(Option<[f64; 4]>, Colour, bool, Shown)>,
    /// The pictures of the drawing currently shown, uploaded once for its `PreviewKey`.
    pictures: Option<(PreviewKey, Vec<egui::TextureHandle>)>,
}
```

- `Preview::ask`: when `of` changes (new source/model), reset `made = None; shown = None;` and clear `self.pictures = None` (old `TextureHandle`s are dropped and free their textures). Also clear `pictures` (and `shown` if needed) when a new `made` arrives from the thread, so no old drawing stays.
- `Preview::shown`: when recomputing `shown` for a new `want = (setup.region, setup.colour, setup.hairlines)` (new crop/styling), clear `self.pictures = None`; this guarantees the texture cache never outlives the changed `drawing`.
- `Preview::show`:
  ```rust
  let Some(Ok((paged, styled))) = self.shown(setup) else { return };
  let Ok(layout) = paged.layout(setup) else { return };
  let drawing = styled.as_deref().unwrap_or(&paged.drawing);
  let key: PreviewKey = (setup.region, setup.colour, setup.hairlines);
  let pictures: Vec<egui::TextureId> = match &self.pictures {
      Some((k, textures)) if *k == key => textures.iter().map(egui::TextureHandle::id).collect(),
      _ => {
          let loaded = crate::canvas::load_pictures(
              ui.ctx(),
              drawing,
              "export preview picture",
              egui::TextureOptions::LINEAR,
          );
          let ids = loaded.iter().map(egui::TextureHandle::id).collect();
          self.pictures = Some((key, loaded));
          ids
      }
  };
  ```
  and then in every tile:
  ```rust
  crate::canvas::paint(
      &painter.with_clip_rect(clip),
      at,
      drawing,
      &[],
      None,
      setup.hairlines,
      &pictures,
  );
  ```
- The cache key must include `colour` and `region`, because `styled` converts `Prim::Image` `rgba` to grey for `Grey`/`Black`, and `Paged::cropped` crops image pixels/primitives. Keeping `hairlines` in the key (like `shown`) is fine — an extra reload on a hairline toggle is acceptable and simpler; the important part is never reusing textures from another `drawing`.
- Load textures from `drawing = styled.as_deref().unwrap_or(&paged.drawing)`, not always from `paged.drawing`; otherwise greyscale/black-and-white preview would show a colour picture.
- `at.paper = true` is already set in `Preview::show`; `paint_prim` uses a white `tint` for `Prim::Image` when `paper = true` (it does not dim the picture in dark themes and adds no selection/hover accent). Keep this: the 3D viewport in dark theme looks as printed on white paper.
- Textures are owned by `Preview` (alive while `export_dialog` is open); closing the dialog/replacing `Preview` drops `Vec<TextureHandle>` and egui frees the textures. `TextureId`s must not outlive `TextureHandle`s (after invalidation the next frame always takes fresh `ids`).
- For `layout.pages` with multiple tiles, the same `pictures` is passed to every `canvas::paint` call: `paint_to` creates a new iterator per call, so each tile receives all pictures in order; the visible portion is clipped by `painter.with_clip_rect(clip)`.

### 4.3. Why only the preview

- `Preview::ask` prepares `Content::Drawing(Paged)` through `export::prepare(... Takes::Drawing)`; for a sheet `sheet::draw_traced`/`sheet::draw` already pushes the 3D view's `Prim::Image` into the drawing (core tests `sheet.rs`, `tests/sheet_fit.rs` cover it). The bug is only in `Preview::show`, where the texture list is lost.
- PDF/PNG/SVG/printing use the core/writers, which handle `Prim::Image` (`pdf.rs`, `picture.rs`/`render::raster`, `render::svg`); their code and outputs are untouched.
- `Destination::Printer` in the Export dialog uses the same `export_side` → `Preview::show`, so the fix automatically covers the preview before printing.

## 5. Implementation stages

### 5.1. Stage A. Shared texture loader

- Add `canvas::load_pictures(ctx, d, name, options) -> Vec<TextureHandle>`.
- Switch `PlanCache::pictures` (`"plan picture"`, `NEAREST`) and `paper.rs` (`"sheet picture"`, `LINEAR`) to it without behaviour changes; make sure tests checking texture names/uploads stay green.
- Adjust imports (`TextureHandle`/`TextureOptions`/`ColorImage`) in `canvas.rs` as needed.

### 5.2. Stage B. Cache and pass `pictures` in the preview

- Add the `pictures` field and key type (`PreviewKey` or equivalent) to `Preview` (`crates/ui-egui/src/export/mod.rs`).
- Clear `pictures` in `Preview::ask`/`Preview::shown` on `of` change, new `made`, and `shown` recompute.
- In `Preview::show` load/cache `TextureHandle`s from `drawing = styled.as_deref().unwrap_or(&paged.drawing)` and pass their `TextureId`s to `canvas::paint` instead of `&[]` for every tile.
- Verify textures are not loaded every frame (cache survives frames/repaints) and are released when the dialog closes.

### 5.3. Stage C. Tests and documentation

- Add regression tests in `crates/ui-egui/src/tests/export.rs` (see §9) for a sheet with a 3D viewport, caching, and reload on setup/model changes.
- Update `docs/areas/export.md`: the preview draws the drawing's pictures (a sheet's 3D viewport, section/elevation pictures, inserted images) from the same `Drawing` as the export; textures are uploaded once per display setup.

## 6. Data model, files, change map

### 6.1. Data model

- Project model, commands and `.bimc` files do not change.
- Only the UI `Preview` state gains a cache of uploaded textures (not serialized): setup key `(region, colour, hairlines)` + `Vec<TextureHandle>`. `Preview` already derives `Default`; the field defaults to `None`.

### 6.2. Change map

| File | Change |
|---|---|
| `crates/ui-egui/src/canvas.rs` | `pub(crate) fn load_pictures(ctx, drawing, name, options) -> Vec<TextureHandle>`; `PlanCache::pictures` uses it (`"plan picture"`, `NEAREST`, same behaviour). |
| `crates/ui-egui/src/export/mod.rs` | `Preview` gains `pictures: Option<(key, Vec<TextureHandle>)>`; reset in `ask`/`shown`; load/cache in `show` from `styled`/`paged.drawing`; pass `&pictures` to `canvas::paint` for every tile. Import `TextureHandle`/`TextureOptions`/`ColorImage` as needed. |
| `crates/ui-egui/src/paper.rs` | Switch `"sheet picture"` loading to `canvas::load_pictures` (same name, `TextureOptions::LINEAR`, no behaviour change). |
| `crates/ui-egui/src/tests/export.rs` | New regression tests for preview of a sheet with a 3D viewport, caching and texture reload. |
| `docs/areas/export.md` | Sentence/paragraph: the preview draws pictures (including a sheet's 3D viewport) with the same drawing/textures as the export. |
| `translations/**` | Unchanged: no new UI strings. |

## 7. Behavior (acceptance cases)

1. **Sheet with a 3D viewport, PDF.** The project has a sheet with a placed 3D view (`place {"sheet": "A101", "view": "{3D}", …}`). Open the sheet, File > Export… (PDF) or Ctrl+P: after "Drawing the preview…" the shaded 3D model (faces/colours/background/section) is visible inside the viewport frame on the preview page, as in exported PDF/PNG. Before the fix that area is blank paper.
2. **Printing.** `Destination: Printer` in the same dialog uses the same `Preview::show` — the 3D viewport is visible in the preview before printing too.
3. **Standalone 3D view.** Exporting the active 3D view to PDF/PNG: the preview shows the view's picture instead of a blank page.
4. **Other images.** A section/elevation/detail with a background picture on a sheet, an inserted image/PDF/scan/point cloud in a plan — the preview shows the same `Prim::Image` primitives as the export.
5. **Colour modes.** Colour — colour picture; Greyscale — grey (`r == g == b` in the texture/preview pixels); Black and white — as `styled` (for `Prim::Image` `luma`); Hairlines does not damage the picture. Switching modes reloads textures instead of showing stale ones.
6. **Region/crop.** With `Custom region`, the picture is cropped/scaled with the drawing; after changing the region textures match the cropped `Paged`.
7. **Several pages/tiles.** If the drawing is laid on several pages, pictures are in place on every page/tile; the same texture list serves all tiles.
8. **Model/source change.** If the model changes while the dialog is open (e.g. edit/undo), the preview rebuilds and shows the new picture; no stale textures/overlays.
9. **Cache.** Repainting the window/stepping frames with unchanged state causes no new `"export preview picture"` uploads; loading happens once per shown `drawing`/setup. Closing the dialog releases textures.
10. **Dark theme.** The preview page stays white, the 3D viewport is not dimmed by `canvas_dark()` and gets no selection accent; colours match print.
11. **Regressions.** Vector previews (plan, text, dimensions, tables), page grid, margins, page labels and existing export/preview tests work as before; export/print output files do not change.

## 8. Examples (reference for tests)

```text
Project (test):
  wall {"points": [[0,0],[8000,0],[8000,6000],[0,6000]], "closed": true}
  sheet {"number": "A101", "name": "3D Sheet"}
  place {"sheet": "A101", "view": "{3D}", "at": [100, 100], "scale": 100}

Sheet drawing (sheet::draw):
  ... Prim::Image { at: (ox, oy), width: W, height: H, rgba: [..], ink: false, angle: 0.0 } ...

Before in Preview::show:
  canvas::paint(..., &[]);                    // empty pictures -> Prim::Image skipped

After:
  textures = load_pictures(ui.ctx(), drawing, "export preview picture", LINEAR);
  // textures.len() == drawing.prims.iter().filter(|p| matches!(p, Prim::Image{..})).count()
  canvas::paint(..., &texture_ids);           // every Prim::Image gets its TextureId
```

## 9. Test plan

### 9.1. Core

No core changes. Existing `crates/core/tests/sheet_fit.rs` and `crates/core/src/sheet.rs` tests already verify that `sheet::draw` gives a 3D view a `Prim::Image` with non-empty pixels; they must stay green. No new core tests are required (optionally confirm `export::prepare` for a sheet with a 3D view returns `Content::Drawing` containing `Prim::Image`).

### 9.2. UI egui (`cargo test -p bimcraft-ui-egui` — run by CI/user)

- **3D viewport regression (required):** in `crates/ui-egui/src/tests/export.rs`, a test like `the_export_preview_shows_the_3d_viewport_of_a_sheet`:
  - build a session with a house/wall, sheet `A101` and `place {"sheet": "A101", "view": "{3D}", ...}` (via `app(&script)` or `Session` + existing helpers; open the sheet as the active `Sheet::Paper(id)`/via `open_sheet`/`browse` so `export_source()` is the sheet);
  - open Export… in PDF (`open_export(Some("pdf"))`/Ctrl+P), wait for `preview_ready()` with the existing `until`;
  - with a custom `egui_kittest::TestRenderer` (following `Pictures`/`PreviewUploads` in `tests/background_grid.rs`/`tests/family_document.rs`), collect `TexturesDelta` and assert at least one texture named `"export preview picture"` was uploaded (non-empty `ColorImage`, with opaque/coloured pixels); additionally walk `h.output().shapes` (`Shape::Mesh`/`Shape::Vec`) and assert a textured mesh with that texture's `texture_id` is present (or `h.render()` has non-white pixels in the 3D viewport area of the white page). Before the fix the test fails: no `"export preview picture"` texture, no mesh with it.
- **Cache and reload:** `the_export_preview_keeps_pictures_between_frames_and_reloads_them_for_the_setup`:
  - after the first `preview_ready`/`run`, record the number of `"export preview picture"` uploads; step/run several more frames unchanged — no new uploads;
  - switch colour to Greyscale (form radio or `export_dialog` options) → wait a frame/update; a new `"export preview picture"` upload appears, its `ColorImage` pixels are grey (`r == g == b`), old textures are released/not used;
  - change the model (e.g. `h.state_mut().session.execute("level", ...)` / an edit changing the `Arc<Model>`) or the region — the preview reloads and the texture matches the new drawing (check changed `ColorImage` size/pixels of `Prim::Image`);
  - close/cancel the dialog (Esc/`export_dialog = None`) — textures are released (`TextureHandle` drop / `tex_manager` meta; at least no panic and no stale uploads on reopen).
- **Recommended extras:**
  - preview of a standalone 3D view (no sheet) shows a picture (same texture/mesh check);
  - a sheet with a section/elevation or an inserted image shows `Prim::Image` in the preview;
  - `Destination::Printer` (with `print::Fake`/the existing print test) uses the same preview and has the texture;
  - in dark theme (`Theme::Dark`) texture/mesh pixels/tint are not dimmed (check `ColorImage`/`Shape::Mesh` vertex colours if needed).
- **Existing tests:** `ctrl_p_opens_the_export_dialog…`, `a_cancelled_export…`, `background_grid.rs`/`family_document.rs`/`family_views.rs` texture/shape tests must stay green after switching loaders to `canvas::load_pictures`.

### 9.3. Checks

- Available to the implementer: `cargo fmt --all -- --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-ui-egui -- -D warnings` (without `--all-targets`), i18n check (no new strings, but must be clean); `cargo test`/`nextest`/doctests are not run without the user's direct request.
- In CI: all `cargo test --workspace` tests (including the new ones), `clippy`, i18n check.

## 10. Risks and open questions

1. **Stale textures in the cache:** if the key ignores source/model/region/colour changes or is not cleared when `shown` recomputes, the preview shows an old picture or one from another drawing. Reset `pictures` in `Preview::ask` (`of` change), on new `made`, and in `Preview::shown` on recompute; include `(region, colour, hairlines)` in the key; the greyscale and model-edit tests catch this.
2. **Order and count of `Prim::Image`:** `canvas::paint`/`paint_prim` consume one `TextureId` per `Prim::Image` in `d.prims`. The shared `load_pictures` and `paint_to` must iterate the same `d.prims`; refactoring `paper.rs` and `PlanCache::pictures` onto the helper reduces drift. If `Prim::Text { fallback }` ever contains `Prim::Image`, both must change together (none today).
3. **Styling `Prim::Image`:** `styled` (`Grey`/`Black`) recolours picture pixels, so textures must be loaded from the `styled` drawing, not the original `paged.drawing`; the key includes `colour`; otherwise a greyscale/black-and-white preview would show a colour picture.
4. **Memory/performance:** a sheet's 3D viewport can be a large image (sheets are drawn at `DENSITY` 5 px/mm); uploading the texture once on the UI thread per setup matches the existing `"sheet picture"` upload in `paper.rs` and must not happen every frame. Do not downscale/re-encode — matching the export matters; `TextureOptions::LINEAR` gives smooth reduction on screen.
5. **Several pages/tiles:** the same `Vec<TextureId>` is passed to `canvas::paint` for every tile; `paint_to` creates a fresh `pictures` iterator per call. Passing an iterator/partial list would drop pictures on the second page — add a multi-page/tiled case test if possible.
6. **Dark theme:** `at.paper = true` and `paint_prim` already use a white tint for `Prim::Image`; do not set `paper` to `false` or apply `canvas::color` to the texture colour, otherwise the 3D viewport darkens/recolours in dark theme.
7. **Dialog close:** `Preview` lives in `export_dialog`; closing/replacing the dialog must drop `Vec<TextureHandle>` with it, otherwise textures stay in the texture manager until exit. Ensure `Preview::default()` and derived states hold no stale `TextureId`s.
8. **Other previews:** do not confuse with the family preview (`family_document.rs`) and editor; they have their own texture loaders and are untouched (except the shared `canvas::load_pictures` if `paper.rs`/`PlanCache` are refactored).

## 11. Acceptance criteria

1. In the Export/Print preview of a sheet with a placed 3D view the 3D viewport is visible (shaded model) at its place/scale/crop; before the fix it is blank.
2. The same works for `Destination: Printer`, PDF with Content = Pictures, a standalone 3D view and other `Prim::Image` (section/elevation/detail, inserted images/scans) in the preview.
3. Textures load from the actually drawn `drawing` (`styled` when colour styling/hairlines are on, otherwise `paged.drawing`); greyscale/black-and-white is grey/as `styled`; dark theme keeps the page white and the picture untinted.
4. With unchanged preview state textures are not recreated per frame; source/model/region/colour/hairlines changes reset and reload the cache; closing the dialog releases textures.
5. Vector elements, layout/margins/page grid, texts, errors, settings and Export/Print behaviour are unchanged; output PDF/PNG/SVG/print files and content are unchanged; core and format untouched.
6. A regression UI test for the preview of a sheet with a 3D viewport is added (fails before, passes after), plus cache/reload tests (greyscale/model change) and, if possible, standalone 3D view/print; existing tests adjusted if needed and stay green.
7. `cargo fmt --all -- --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-ui-egui -- -D warnings` (without `--all-targets`), i18n check are clean; `docs/areas/export.md` updated; tests not run without a direct request.

## 12. Definition of Done

- [ ] `canvas::load_pictures` added; `Preview` uses it for `"export preview picture"` with `TextureOptions::LINEAR` (and if desired `PlanCache::pictures`/`paper.rs` use it with no behaviour change).
- [ ] `Preview` caches `pictures` keyed by `(region, colour, hairlines)`; cleared in `ask`/on new `made`/in `shown`; loaded from `styled`/`paged.drawing`; `TextureId`s passed to `canvas::paint` for every tile.
- [ ] Pictures are visible in the preview of a sheet with a 3D viewport (and other `Prim::Image` cases); works for PDF/raster formats, File/Printer, colour/grey/black-and-white, crop/region, dark theme.
- [ ] Regression tests in `tests/export.rs` added (sheet + 3D viewport; cache/reload; optionally print/standalone 3D view); `cargo test` not run in this task unless the user asks.
- [ ] `docs/areas/export.md` updated; no new translation strings needed.
- [ ] `cargo fmt --all -- --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-ui-egui -- -D warnings` (without `--all-targets`), i18n check are clean; commits atomic.
