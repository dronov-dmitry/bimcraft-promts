# SPEC-078.19. BIMCraft: material preview and expanded-row control in a plugin dialog

- **Status:** task (design; implementation on a separate request)
- **Date:** 2026-12-24
- **Host repository:** BIMCraft `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (the `BIMCraft/` symlink in the plugin working folder is read-only).
- **Consumer:** the `bimcraft-scripts` 1.4.8+ plugin, the `LuxCore materials` window of script 12
  (`ТЗ-079.19-плагин-предпросмотр-материалов-в-окне-LuxCore.md`).
- **Related documents and code:**
  - `ТЗ-078.7-BIMCraft-модальный-диалог-плагина-со-списком.md` — the current `dialog` contract;
  - `ТЗ-078.17-BIMCraft-расширение-диалога-плагина-ссылкой-и-тоном.md` — a model of extending
    `dialog` without changing the ABI;
  - `ТЗ-078.18-BIMCraft-гибридный-рендер-LuxCore-команда-хоста.md` — `luxcore_materials`,
    `luxcore_render`, the description of materials and textures in `crates/core/src/luxcore/scene.rs`;
  - `crates/plugin/src/answer.rs` (`DialogAnswer`, `MAX_LIST_ROWS`, `MAX_ROW_PREVIEW`),
    `crates/ui-egui/src/plugins.rs` (`PluginDialog`, `plugin_dialog_window`),
    `crates/core/src/commands.rs`, `crates/plugin/src/runtime.rs` (`host_info`, `needs_files`);
  - `crates/core/src/luxcore/scene.rs` (`rgb_text`, `define_material`, `resolve_texture`),
    `crates/ui-egui/src/retained.rs` / `crates/core/src/render.rs` — existing software
    drawing via `tiny_skia`.
- **Task type:** a host extension: a fast material preview command, a large image inside
  an expanded dialog row, and preserving the expanded row when the dialog is redrawn.
  The ABI stays 5, no new imports or plugin permissions are introduced.

---

## 0. Working rules

- Code, comments, error messages and logs are **English**; this spec is Russian.
- **Do not run `cargo build`, `cargo test`, `cargo nextest` or test code** without a
  direct request from the user. `cargo fmt --check`, `cargo check`,
  `cargo clippy` (without `--all-targets`) are allowed. Build and tests are run by the user.
- Do not break ABI 1–5, `host_info`, `files`/`net`/`update` permissions, existing commands,
  the plugin form/dialog, scripts 01–12 or the Markdown report window.
- The preview **does not change the model, the Undo history, the active view, the camera or the selection**;
  it does not launch `luxcoreconsole`; it writes no files to disk and does not require the `files` permission.
- The existing row `preview` (a small 24 pt icon to the left of the name, a PNG data URI
  up to 128 KiB and 128×128 px) is preserved unchanged.

---

## 1. Why a host change is unavoidable

1. A `dialog` row today can only have `preview` — a small 24 pt picture next to the row icon. Row
   `fields` support only primitive types (`string`, `integer`, `number`, `boolean`, `enum`, `path`,
   `level`, `view3d`, `library:*`, `selection`); there is no "preview window" widget inside an expanded row.
2. The plugin receives no notifications about form field changes until an action button is pressed:
   the values live in `PluginDialog.forms` in the host and reach the plugin only with
   `{"row": ..., ...values}` when an action is pressed. So a "live" preview on every
   field change would require the host either to add a new form-change subscription or to redraw
   the dialog while preserving unsaved values.
3. The plugin VM has no access to files (`read_text` gives `PermissionError`) and cannot encode PNG.
   The `luxcore_render` command returns a PNG path, not a data URI; the host's built-in Markdown renderer
   (`crates/ui-egui/src/markdown.rs`) does not display images (it leaves `![...](...)` as text).
   Therefore the image generator and its delivery to the window must be on the host side.

---

## 2. A fast material preview command

A new core command (registered in `crates/core/src/commands.rs`, implemented in
`crates/core/src/luxcore/`), with no file permissions (`Files::None`):

`luxcore_material_preview {name?, color?, transparency?, glass_preset?, glass_ior?, glass_roughness?, use_texture?, width?, height?}`

- `name` — the name of a material in `m.materials`; when given, the other parameters are
  render-only overrides and are **not** written into the model. If `name` is not given,
  the explicit parameters are used with reasonable defaults.
- `color` — `#rrggbb`; `transparency` — 0…100; `glass_preset` —
  `auto|matte|clear|frosted`; `glass_ior` — 1…3; `glass_roughness` — 0…1;
  `use_texture` — boolean. The same keys and ranges as in `luxcore_render.materials`.
- `width`/`height` — 32…512, default **256×256** (a square, larger than the previous 128×128).
- Response: `{"image": "data:image/png;base64,…", "width": 256, "height": 256, "warnings": [...]}`.
  PNG size ≤256 KiB (if larger — reduce to 128×128 or return
  `preview_too_large` without breaking the dialog).

### Drawing

- A software sample (not a path tracer): a sphere in a **procedural studio environment**
  with a floor, walls, a ceiling and rectangular softboxes; the ray reflected from the sphere
  samples this environment, so the sphere shows highlights and environment reflections like in
  Blender. The colour comes from `color` (sRGB linearization as in `scene.rs`), transparency
  follows the `define_material` rule (matte / mix diffuse+glass / glass / roughglass),
  IOR and roughness affect reflection/blur, and the material's texture (when
  `use_texture != false`) is applied as a repeating pattern or the average colour of the
  loaded image from `m.images`; a soft contact shadow is drawn under the sphere.
- Draw with `tiny_skia`, already available in the project (no new dependencies),
  with a target time <50 ms per sample and a hard limit of 200 ms. A texture decoding error
  gives a warning and a neutral colour, not a command failure.
- Add the flag `"material_preview": true` to `host_info()` (an ABI 5 extension, like
  `"luxcore_render": true`): the plugin checks it before calling; an old host simply
  does not show the button.
- Cache: keep up to 64 most recent images in the window/session keyed by the hash of
  `(name, color, transparency, glass_preset, glass_ior, glass_roughness, use_texture, width, height)`;
  a repeated request does not redraw.

---

## 3. Extending `dialog` for the preview window

In `crates/plugin/src/answer.rs` (`DialogAnswer`) and `crates/ui-egui/src/plugins.rs`
(`PluginDialog`, `plugin_dialog_window`), without breaking existing fields:

1. **A large preview in the expanded row** — a new row key
   `"preview_large"` (optional, `null`/absent as now): a PNG data URI
   up to 256 KiB and 512×512 px. It is drawn in the expanded row below the form in a
   160×160 pt square box with the caption **Rendered preview**, without replacing the small 24 pt
   `preview` in the header. Next to it one can enable `"swatch": true` — an instant graphical swatch
   that the host draws from the current form field values in the same frame, without calling
   the plugin or rendering (changing a field immediately changes the picture).
   An unknown/broken data URI writes one line to the plugin log, the row stays without
   a picture, and the rest of the dialog is unaffected (the same policy as for `preview`).
2. **The window does not close during Preview** — the key `"keep_open_actions": ["preview_luxcore_material"]`
   (up to 32 function names): when such a button is pressed, the host keeps the open `PluginDialog` in place
   while the function executes through the panel's background path, and the response with a `dialog` replaces it in place.
   Other actions (Save, Render) still close the window for the duration of the call.
3. **Preserving state when the dialog is redrawn** — a new response key
   `"focus_row": "<row id>"` (optional): when the open dialog is replaced by a new
   `dialog` from the same plugin, the host:
   - keeps the row with this `id` expanded (instead of collapsing all rows);
   - transfers the entered but not yet saved field values of this row into the
     new `default` values of the corresponding fields, if the new `dialog` did not set them explicitly;
   - preserves the search text (`search_text`) if the new `dialog` also includes
     `"search": true`.
   Without this, pressing **Preview** would collapse the row and reset uncommitted
   form values.
3. **A native filter for used materials** (implemented): the key
   `"filter": {"used_only": true|false}` in the `dialog` response draws a **Used only**
   checkbox in the header next to the search; each dialog row carries an optional boolean
   `"used"` (the plugin sets `uses > 0` from `luxcore_materials`). Toggling the checkbox
   filters the rows **locally in the already open `PluginDialog`** — without calling the plugin,
   without changing `serial`, and while preserving expanded rows, unsaved field values,
   the search text and the scroll position. When the dialog is replaced by one from the same plugin,
   the checkbox state is carried over. Panel `list` rows do not accept `used`.

All new keys are ABI 5 extensions: they require no new imports, manifest or permissions,
and are checked by the same validation schema as the existing `dialog`/`panel.list`.

---

## 4. Out of scope

- **A photorealistic preview via `luxcoreconsole`** (e.g. `quality: "path"` for
  `luxcore_material_preview`) — a separate task: one sample takes seconds and requires
  a background job, progress and cancel, like `luxcore_render`.
  For fast material tuning the software swatch from section 2 is enough.
- **Automatic recomputation on every field change** — not included in this task:
  the form does not notify the plugin of input until an action is pressed; even with `focus_row`,
  redrawing happens only on an explicit **Preview** or **Save** button.
- **Previews in a Markdown report** — do not work without updating
  `crates/ui-egui/src/markdown.rs` (currently images remain text).

---

## 5. Acceptance checks

- `cargo fmt --check`, `cargo check --workspace`, `cargo clippy --workspace -- -D warnings`
  (without `--all-targets`) — clean; tests are not run without a direct request from the user.
- Old plugin dialogs (08, 12) without the new keys open and behave as before.
- `luxcore_material_preview` on a material with colour `#b25c46`, transparency 0 and on
  the same material with `glass_preset: "clear"` returns different PNGs ≤128 KiB;
  with `color: "#00ff00"` the sample's hue changes; with `use_texture: false` the texture is removed.
- The command does not change the model and creates no Undo step; `host_info().material_preview == true`.
- When the dialog is redrawn with `"focus_row"` the expanded row stays open,
  its uncommitted field values and the search text are preserved.

---

## 6. Documentation

Update `docs/areas/plugins.md` (the "Dialog answers" and "LuxCoreRender: hybrid
render commands" sections) and `docs/areas/desktop.md` if the dialog window behaviour changes.
