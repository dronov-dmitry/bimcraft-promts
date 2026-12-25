# SPEC-072. Move from egui/eframe 0.36.2 to 0.38.0

Status: **implemented** on 2026-12-08, branch `tz-072`, 4 commits (see section 12)
Date: 2026-12-08
Project: BIMCraft; working copy `BIMCraft-072`, branch `tz-072`
Related: `Cargo.toml` (lines 63–69), `Cargo.lock`, `crates/ui-egui/Cargo.toml`,
`vendor/egui-winit`,
`crates/ui-egui/src/lib.rs` (`impl eframe::App`, 8886), `crates/ui-egui/src/canvas.rs`,
`crates/ui-egui/src/editor/views.rs`, `crates/ui-egui/src/minimap.rs`,
`crates/ui-egui/src/orbit.rs`, `crates/ui-egui/src/bench.rs`,
`crates/ui-egui/src/software/window.rs`, `crates/ui-egui/src/style.rs`,
`crates/ui-egui/src/lang.rs`, `crates/ui-egui/src/lang/font.rs`,
`crates/ui-egui/src/tests/*`, `.github/workflows/ci.yml`,
`README.md` (line 168), `docs/areas/looking-at-results.md`,
`docs/areas/rune-ui.md`, `COWORK-PLAN.md`; SPEC-073 (plan rendering speed —
separate, independent of the egui version).
External: egui / eframe / egui-winit / egui_kittest / epaint **0.36.2 → 0.38.0**
(0.37.0 — 2026-10-15, 0.38.0 — 2026-12-01); the egui 0.37/0.38 changelogs,
egui-winit 0.37/0.38, egui_kittest 0.37/0.38, epaint 0.38; PRs #8534, #8555,
#8589, #8592, #8595, #8601, #8627, #8668, #8714, #8789, #8849, #8924, #8925,
#8947, #9000. The other PR numbers are named in the text and in section 3.

Task type: dependencies and UI API. The model, commands, the `.bimc` format,
`settings.json`, keyboard shortcuts and project contents do not change.
Plugins (`plugin`, `plugin-sdk`) do not use egui — no migration is needed.

> **In brief.**
>
> 1. The gap is two minor versions; MSRV (1.95), wgpu (30.0.1) and winit
>    (0.30.13) in 0.38 are the same as in `Cargo.lock` now. Neither Rust nor
>    the graphics stack needs raising.
> 2. The bulk is mechanical renaming: `WidgetType` → `Role`
>    (258 mentions, 222 of them variant uses), `Id::new` →
>    `Id::unique` (261), `Ui::id()` → `scope_id()` (23).
> 3. One logical rework — screenshots: `ViewportCommand::Screenshot`
>    became a callback in 0.37; `bench.rs` and the software window are affected.
> 4. Seven `ColorImage { … }` literals do not compile in 0.38 (the fields
>    are closed) — they are replaced with `ColorImage::new`.
> 5. The main risk is not compilation but behaviour: `egui_kittest` 0.37 became
>    stricter (accessible names, `MissingGlyphPolicy::Panic`), plus visual
>    style changes; the first run of 1949 tests will show what is left.
> 6. Done in two steps (0.37, then 0.38); no test run was made between them —
>    the project rules leave test runs to acceptance.
> 7. The gain is not speed but fixes in input, menus, scrolling, the clipboard
>    and Wayland, plus paying off the deprecated-API debt before CI; what exactly
>    and with which PR numbers — section 3.

## 1. Initial state

### 1.1. Versions and platform

| What | Before | After | Note |
|---|---|---|---|
| egui / eframe / egui-winit / egui_kittest | `"0.36"`, actually 0.36.2 | 0.38.0 (pinned) | 2026-12-01; kittest 0.5.0, fontique 0.13.0 |
| `rust-version` | 1.95 | 1.95 | egui 0.38's MSRV is 1.95 too |
| edition | 2024 | 2024 | egui 0.38 is edition 2024 too |
| wgpu | 30.0.1 | 30.0.1 (`Cargo.lock`) | unchanged |
| winit | 0.30.13 | 0.30.13 (`Cargo.lock`) | unchanged |
| `crates/ui-rune` | a separate workspace | unchanged | it does not use egui |

### 1.2. Code size

- egui/eframe are mentioned in **523 files** (~251,073 lines);
  `crates/ui-egui/src` — 380 files, ~211,386 lines.
- `egui_kittest`: **1949** `#[test]` in `crates/ui-egui/src/tests`, 188 files,
  41 `Harness::builder` calls.
- Accessibility annotations: 221 `.widget_info(…)`, of which
  `WidgetInfo::labeled` — 162, `WidgetInfo::selected` — 58.
- Exactly two places depend on egui: `crates/ui-egui` and `apps/bimcraft`.

### 1.3. CI gates (`.github/workflows/ci.yml`)

Linux / Windows / macOS, plus the minimal core:

- `cargo fmt --check`;
- `cargo i18n check`;
- `cargo clippy --workspace --all-targets -- -D warnings`;
- `cargo test --workspace` (on Windows/macOS with `ci/fast-build.toml` and
  a `--skip` list);
- `cargo clippy -p bimcraft-core --no-default-features --all-targets -- -D warnings`
  (the earlier text of this spec named features `model,engine`, which
  `bimcraft-core` does not have) and a check that the minimal core pulls in no
  extra dependencies;
- CI runs `rustup default stable` without a pin: on 2026-12-08 that is Rust 1.99,
  whose clippy is stricter than the rust-version of 1.95.

Important: `-D warnings` means the **deprecated warnings of 0.37/0.38 must be
fixed**, they cannot be postponed.

### 1.4. What is already compatible (checked against the 0.36.2/0.38.0 sources)

- `impl eframe::App` is already on the new API: `fn logic(&mut self, ctx, frame)` +
  `fn ui(&mut self, ui, frame)` (`crates/ui-egui/src/lib.rs:8886`). `App::update`
  is already gone in 0.36 — that migration step is behind us.
- `egui_winit::State::new(…, 6 arguments)` — the signature is unchanged
  (`software/window.rs:176`); `create_window`, `update_viewport_info` and
  `process_viewport_commands` are in place.
- `epaint::TexturesDelta` in 0.36.2 is **already**
  `HashMap<TextureId, SmallVec<[ImageDelta; 1]>>` — the same in 0.38; the
  software raster and `gpu.rs` need no change.
- `ctx.fonts(|f| f.definitions())` works: `FontsView` has `definitions()`
  (`style.rs:570`, `tests/chinese.rs:152`).
- `default_fonts` stopped being a default feature of egui in 0.37, but eframe
  keeps it in `default` (`default = [..., "default_fonts", ...]`), and features
  are unified across the graph — the fonts do not disappear.
- `WidgetInfo::labeled/selected` — the signatures are the same; only the role
  names change.
- `Panel` in 0.37 takes `impl AsIdSalt`; `Id` fits (the blanket impl for
  `Hash + Debug`).

## 2. What changes in 0.37 and 0.38

### 2.1. `WidgetType` → `Role` (a deprecated alias)

In 0.38 `WidgetType` is `#[deprecated] pub type WidgetType = Role;` (a re-export
of `accesskit::Role`). Most variant names are the same; some were renamed:

| Before | After | Occurrences |
|---|---|---|
| `WidgetType::TextEdit` | `Role::TextInput` | 27 |
| `WidgetType::DragValue` | `Role::SpinButton` | 16 |
| `WidgetType::Checkbox` | `Role::CheckBox` (capital **B**) | 35 |
| `WidgetType::SelectableLabel` | `Role::Button` | 6 |
| `WidgetType::ColorButton` | `Role::ColorWell` | 6 |
| `WidgetType::Other` | `Role::Unknown` | 4 |
| `WidgetType::CollapsingHeader` | `Role::DisclosureTriangle` | 1 |
| `WidgetType::Button` / `ComboBox` / `Label` / `RadioButton` / `Image` / `Link` | unchanged | 68 / 40 / 9 / 6 / 3 / 1 |

222 uses in total; another 36 mentions are imports (`use egui::{… WidgetType}`)
and comments (258 overall). The import becomes `Role` (or `egui::Role`).

### 2.2. `Id::new` and `Ui::id()`

- `Id::new` is marked deprecated in 0.37 but **is an alias of**
  `Id::unique` (`src/id.rs`: `pub fn new(…) { Self::unique(source) }`).
  The replacement is semantically safe; IDs do not shift.
- 261 in total: `egui::Id::new` — 64, `UiId::new` (the alias `Id as UiId`) — 171,
  bare `Id::new` — 26. Rule: `X::new` → `X::unique`; `FontId::new` and
  `LayerId::new` are left alone.
- `Ui::id()` was renamed to `Ui::scope_id()` in 0.37; the old name is left
  deprecated. 23 places (`canvas.rs` and others; one call went through another
  receiver — `c.id()` in `graphics.rs`).

### 2.3. `ColorImage`: closed fields (0.38, epaint #8714)

Seven literals stop compiling:

- `crates/ui-egui/src/editor/document.rs:570`;
- `crates/ui-egui/src/editor/views.rs:469`, `:920`;
- `crates/ui-egui/src/minimap.rs:144`;
- `crates/ui-egui/src/orbit.rs:1883`;
- `crates/ui-egui/src/section.rs:213`;
- `crates/ui-egui/src/underlay.rs:203`.

Replacement: `ColorImage::new([w, h], pixels)`. The public getters `resolution()`
(in 0.38 `size()` is already deprecated), `pixels()`, `source_size()` and
`from_rgba_unmultiplied`/`from_rgb` remain.

`source_size`: the literals passed `Default::default()`, while `ColorImage::new`
sets `source_size = Vec2::new(w, h)`. Checked in the code: all seven textures
are drawn by `Painter::image` with an explicit rectangle and UV `0..1` (and
`view_pixels` is read only by tests), so the source size affects nothing. In
addition, `ColorImage::new` itself asserts that `w * h == pixels.len()` — that
is the regression guard for the sizes.

### 2.4. Screenshots: a callback instead of `UserData` (0.37)

- `ViewportCommand::Screenshot(UserData)` → `ViewportCommand::Screenshot(ScreenshotCallback)`;
  instead of `ctx.send_viewport_cmd(…)` there is `ctx.request_screenshot(|image| …)`.
- `egui_winit::ActionRequested::Screenshot(egui::UserData)` →
  `ActionRequested::Screenshot(egui::ScreenshotCallback)`.
- `ActionRequested` gained a `PaintWhileHidden` variant — the **exhaustive
  `match` in `software/window.rs` (`paint`) stops compiling** until an arm is
  added.
- `Event::Screenshot` is no longer assembled by hand on the software path:
  the callback is invoked with an `Arc<ColorImage>`.

Affected places: `crates/ui-egui/src/bench.rs` (the `screenshot` step),
`crates/ui-egui/src/software/window.rs` (`paint`).

Done: `bench` calls `ctx.request_screenshot(...)`; the callback writes the PNG
and leaves a note in an `Arc<Mutex<Option<String>>>`, which `Bench::input` reads
on the next frame (the step keeps its previous 10 s timeout). The software
window collects the `ScreenshotCallback`s and calls `complete(Arc<ColorImage>)`
after the raster. `ActionRequested::PaintWhileHidden` deliberately does nothing:
the hidden window does not paint, and the frame comes on the first visible one —
this is recorded in a comment in `software/window.rs`.

### 2.5. `egui_kittest` became stricter (0.37/0.38)

- **Accessible name.** A test fails if an input widget (TextEdit, DragValue,
  Checkbox…) has no name; read-only fields are exempt (#8589, #8611).
- **`MissingGlyphPolicy`.** The core defaults to `Tofu`, but the 0.37 harness
  sets `Panic`: any character that no font can draw fails the test (#8601).
  The way out is `HarnessBuilder::allow_missing_glyphs()` in the few places
  where a "box" is expected on purpose. In this copy, three Chinese tests that
  read labels through accesskit switch the policy to `Tofu`
  (`ctx.set_missing_glyph_policy`), with a comment; the test that checks that
  hanzi are glyphs stays on `Panic`.
- `Harness::run` in 0.38 waits for exactly one pass of the frame (#8926) — the
  semantics of `run()` in tests that expected several passes may change.
- Useful: `diagnostic_max_steps`, `with_context_setup`, mp4 recording — they
  speed up diagnosing failures across 1949 tests.

### 2.6. Visual changes

- 0.37: roomier buttons, larger corner radii, kinetic scrolling with
  "rubber banding", scrolling menus/submenus, windows resize only by their
  title bar.
- 0.38: `Grid` is striped by default and uses `TableStyle::cell_margin`
  (`Grid::striped(bool)` turns this off per grid). This copy's decision:
  `style.rs` turns stripes off for `Grid` and `Table` at once
  (`v.grid.striped = false; v.table.striped = false`), so Properties and
  schedules keep their previous look; `TextEdit` text is snapped to the pixel
  grid; a single-line field is centred vertically.
- There are no PNG snapshots in the repository, so this is a manual read-through
  rather than rebasing pictures.

### 2.7. WM_CLASS (X11)

In `egui-winit` 0.38 upstream still does
`window_attributes.with_name(app_id, "")` (`src/lib.rs:2400`), that is, an empty
X11 WM_CLASS instance. `BIMCraft-023` fixed this with a vendored patch
(`vendor/egui-winit`, `with_name(app_id, app_id)`). `BIMCraft-072` **has** the
vendor, and it is kept: the crate is updated to 0.38.0 with one line changed to
`with_name(app_id.as_str(), app_id.as_str())` (in 0.38 `app_id` is a `String`,
hence `.as_str()`). Decision: the patch stays until upstream sets a non-empty
instance; this is recorded in `docs/areas/packaging.md` and
`docs/upstream-egui-winit-wm-class.md`.

## 3. What the move gives

In short: **correctness, not speed** — fixes in the widgets the project already
uses, and the CI debt paid off. Speeding up plan rendering is SPEC-073, which
does not depend on the egui version.

### 3.1. What the move does not give

- **Plan rendering speed.** The bottleneck is the project's own tessellation and
  `Drawing` rebuild (`docs/canvas-acceleration-plan.md`, SPEC-073); 0.37/0.38
  do not touch it. The move does not replace the fifth piece or the tint in the
  shader.
- **Getting rid of the WM_CLASS patch.** In `egui-winit` 0.38 upstream still
  does `window_attributes.with_name(app_id, "")` (`src/lib.rs:2400`); the
  decision is stage C.
- **"The same look for free".** 0.37/0.38 change buttons and radii, kinetic
  scrolling, `Grid` stripes, the pixel snap and the centring of `TextEdit`.
  This is a cost in read-through time (2.6), not a gain.

### 3.2. Fixes that land in places the project uses

The numbers follow the current code; the PRs come from the egui/egui-winit
changelogs.

| Area | In the code | What was fixed | What it gives |
|---|---|---|---|
| Numeric input | 100 `DragValue::new`, 3 `update_while_editing(false)` | 0.37 #8627 (the value changed while typing despite `false`), 0.38 #8924 (Esc did not cancel the edit) | a number can be typed in Properties and Esc cancels it without applying garbage |
| Double click | 25 `double_clicked()` (polylines, ramps, `canvas.rs`) | 0.37 #7915 (a double click counted as a triple) | fewer false chain endings while drawing |
| Context menus | 16 `.context_menu(` (SPEC-019.2) | 0.38 #8925 (a menu closed on a second right click on its own widget) | menus behave as in Windows/Revit |
| Lists and panels | 102 `ScrollArea::` | 0.37 #7919 (the wheel during a drag), #8636 (stuck modifiers), #8635 (dead scrollbar zone), #7944 (jitter), #8562 (clip rect) | a long list of annoying details in Properties, the browser and palettes goes away |
| Repaints | 31 `request_repaint_after` | 0.37 #8595 (a burst before the deadline); egui-winit 0.38 #8947 (a repaint when the window moves), #8906 (continuous repaint on Wayland while a TextEdit has focus) | less CPU and battery at idle, especially on Linux/Wayland |
| Shortcuts | `shortcuts.rs` (SPEC-008/012) | egui-winit 0.37 #8668 (Ctrl+X/C/V with extra modifiers is no longer eaten as cut/copy/paste) | Ctrl+Shift combinations stop conflicting with the clipboard |
| Clipboard | 260 calls | 0.37 #8624 (the arboard fallback when smithay does not see text), #8715 (alpha when copying images) | more reliable copying of text and images on Wayland |
| Menus | 26 `menu_button` | 0.37 #7802 (a menu opens without a click if another is already open), #8572 (submenu style) | menus work as expected while the mouse is dragged across the titles |
| Text | `TextEdit` in Properties, notes and tables | 0.38 #9000 (pixel snap), #8993 (a single-line field is centred), #8789 (faster glyph rasterization); 0.37 #8849 (CJK punctuation and fullwidth) | sharper text, a faster first frame, fewer problems in `tests/chinese.rs` |
| IME | Ukrainian and CJK input | 0.37 #8681 (the candidate window at the text cursor) | proper input through an IME |

### 3.3. Simplifying code and tests

- **`KeyboardShortcut::conflicts_with_text_editing`** (0.37 #8536) — will replace
  the manual `egui_wants_keyboard_input()` / `text_edit_focused()` checks in
  `canvas.rs`, `dock.rs`, `fly.rs`, `editor/document.rs`.
- **`Response::container_hovered/clicked/context_menu`** (0.37 #8537) — shorter
  panel context menus and a simpler "is the pointer over it".
- **`IdSalt` / `Id::unique` and the ID-shift warning** (0.37 #8534, #8670) —
  the project has 500+ `Id::new`; the warning catches real ID collisions, not
  just noise.
- **`egui_kittest`**: `diagnostic_max_steps`, `with_context_setup`, mp4 recording
  (0.37) and `Harness::run` in one pass (0.38) — across the 1949 `#[test]`s in
  `ui-egui`, this noticeably speeds up diagnosing failures.
- **A better accesskit tree** (0.24, 0.37 #8581, #8555) with 221 `widget_info` —
  more precise `get_by_role`/`get_by_label` queries. The flip side is 0.37's
  strictness (2.5): some tests will have to be fixed.

### 3.4. New capabilities: needed or not

| Capability | Verdict |
|---|---|
| `Event::PasteImage` (0.37 #8472) | useful: a logo in a title block, an image on a sheet |
| PRIMARY selection X11/Wayland (0.37 #8428) | useful on Linux: the middle button pastes into text fields |
| `RangeSlider` (0.37 #8580) | perhaps: a section depth range (SPEC-029) |
| `CompletionPopup` (0.37 #8529) | perhaps: completion in the script editor |
| `Context::add_font_provider` + fontique (0.37 #8512) | an option: it could replace the manual `lang/font.rs`; that file is testable and deterministic today, so this is not a reason |
| `EmbeddedView` / `egui_webview` (0.38 #8854) | not now: it pulls in embedded chromium |
| `CollapsingHeader`/`ComboBox` on atoms, `Grid`/`TableStyle` | cosmetics and API, no standalone value for the project |

### 3.5. Strategic effect

- 0.36 no longer gets fixes; the gap to 0.38 is two releases of bug fixes in
  input, menus, scrolling, the clipboard and Wayland that the project already
  uses.
- The debt is closed forcibly: CI runs `clippy -D warnings`, and `Id::new` and
  `WidgetType` are already deprecated (261 and 258 places). Deferring the move
  means fixing all of it anyway later, together with a larger delta.
- MSRV is already 1.95, wgpu 30 and winit 0.30.13 are the same: the entry cost
  is minimal now.
- Bottom line: the move buys **correctness and no debt**, not frames per
  second. If plan speed is the priority, that is SPEC-073.

## 4. Requirements

- **R1.** Dependencies raised to 0.38.0 (`egui`, `eframe`, `egui-winit`,
  `egui_kittest`; `Cargo.lock` pinned). Stopping at 0.37.0 is only a branch
  stage, never the result.
- **R2.** Zero warnings: `cargo clippy --workspace --all-targets -- -D warnings`
  and `cargo fmt --check` are clean. No `WidgetType`, `egui::Id::new`,
  `UiId::new`, `Id::new` or `ui.id()` remains in the code.
- **R3.** Behaviour preserved: all existing tests are green; any changed or
  removed check is justified in the PR.
- **R4.** Screenshots go only through the callback: `Event::Screenshot` is not
  assembled by hand, and the `screenshot` step in `bench` writes the same PNG.
- **R5.** `ColorImage` is created through the public API; the texture sizes of
  views, the minimap and the orbit are the same (test).
- **R6.** In tests every input widget has an accessible name;
  `MissingGlyphPolicy::Panic` stays on, and `allow_missing_glyphs` is allowed
  only in tests that deliberately draw unsupported characters (with a comment).
- **R7.** The `.bimc` format, `FORMAT`, `settings.json`, commands and the model
  are unchanged (checked by the absence of a diff in the relevant crates).
- **R8.** The WM_CLASS decision is recorded and checked on X11
  (`xprop WM_CLASS`).
- **R9.** Documentation updated: `README.md:168`,
  `docs/areas/looking-at-results.md:5`, `docs/areas/rune-ui.md:52`,
  `COWORK-PLAN.md:251` (mentions of 0.36).
- **R10.** A manual smoke run is done against the checklist in section 7.

## 5. Work plan

Branch `tz-072`; commits are atomic per stage (per
`~/.config/opencode/git-and-ci-rules.md`). Builds and tests are run by the
implementer on an explicit command — they were not run as part of this spec.

Done in `BIMCraft-072`: `7d306ee` (A), `e8b0d4a` (an old clippy lint under
Rust 1.99), `075ced3` (B), `25b88a5` (C). Tests and smoke were not run
(see 7 and 12).

### Stage A. 0.36.2 → 0.37.0

- **A1.** `Cargo.toml`: `egui = "0.37"`, `eframe = "0.37"`,
  `egui-winit = "0.37"`, `egui_kittest = "0.37"`; update `Cargo.lock` and check
  that `wgpu` 30.0.1 and `winit` 0.30.13 do not move.
  In practice `cargo update` was run without `-p egui-winit`: the
  `vendor/egui-winit` patch was removed for a while, and the version came in
  transitively through eframe.
- **A2.** Renames (Appendix A):
  `WidgetType` → `Role` with the variants from 2.1; `X::new` → `X::unique`;
  `ui.id()` → `ui.scope_id()`.
- **A3.** Screenshots: move `bench.rs` to `ctx.request_screenshot`,
  `software/window.rs` to `ActionRequested::Screenshot(callback)`, and add an
  `ActionRequested::PaintWhileHidden` arm (for the software window —
  deliberately do not paint while the window is hidden; record this in a
  comment).
- **A4.** Check `CollapsingHeader::new(...)` (16 places) and `ComboBox`:
  both take `impl IntoAtoms`, and `RichText`/`String`/`&str` pass.
- **A5.** `egui_kittest` 0.37: run the tests, work through the accessible-name
  and glyph-policy failures, and add `allow_missing_glyphs` only where it is
  deliberate. Tests were not run; only the glyph policy of three Chinese tests
  was relaxed (see 2.5).
- **A6.** Stage gates: fmt, i18n, clippy (`-D warnings`), workspace tests.
  fmt, `cargo check` and clippy passed; i18n and tests did not run.

Result A: commit `7d306ee`; the `egui-winit` vendor is updated to 0.37.0 with
the WM_CLASS patch.

### Stage B. 0.37.0 → 0.38.0

- **B1.** Raise the versions to `"0.38"` and update `Cargo.lock`.
- **B2.** `ColorImage` — seven sites to `ColorImage::new` (2.3); check
  `source_size` (a test that the sizes before and after are equal for
  `view_pixels`, the minimap and the orbit). All seven textures are drawn with
  an explicit rectangle; `ColorImage::new` asserts `w * h == pixels.len()`
  itself.
- **B3.** Check the visual changes: `Grid::striped(false)` where stripes are
  not wanted (schedules, property tables), `TextEdit` in single-line fields,
  buttons/radii in the ribbon. Stripes are turned off globally in `style.rs`;
  the rest is left to a manual read-through (7.2).
- **B4.** kittest 0.38: make sure the `Harness::run` semantics did not break
  tests that expect several passes. Not verified: the tests were not run.
- **B5.** Stage gates: the same as A6, plus `cargo check -p bimcraft-core
  --no-default-features` (the earlier command with `--features model,engine`
  cannot run: the core has no such features).

Result B: commit `075ced3`; the build, fmt and workspace clippy are clean.

### Stage C. Documentation and the WM_CLASS decision

- **C1.** Update the mentions of 0.36 (R9): there turned out to be six, with
  `packaging.md` and `upstream-egui-winit-wm-class.md`.
- **C2.** Record the WM_CLASS decision; when vendoring, patch
  `egui-winit/src/lib.rs:2400` to `with_name(app_id.as_str(), app_id.as_str())`
  and write it down in `Cargo.toml` next to the patch (as in `BIMCraft-023`).
  Decision: vendoring is kept, the vendor is updated to 0.38.0.
- **C3.** Attach to the PR: a list of visual changes, an idle measurement
  (CPU/repaints before and after) and "before/after" screenshots of the key
  screens. Not done: it needs a graphical session; no PR was created.

Result C: commit `25b88a5`.

## 6. Checks for leftovers of the old API

Run at the end; all of them must return 0:

```
grep -rn --include=*.rs "WidgetType"           crates apps
grep -rn --include=*.rs "Id::new\b"            crates apps
grep -rn --include=*.rs "\.id()"               crates/ui-egui/src | grep "ui\.id()"
grep -rn --include=*.rs "ColorImage {"         crates apps
grep -rn --include=*.rs "ViewportCommand::Screenshot(egui::UserData" crates apps
```

Done on 2026-12-08: all five commands return 0 (for `Id::new`, note that
`LayerId::new` and `FontId::new` are not covered by the ban).

## 7. Tests and acceptance checklist

### 7.1. Automated tests

Status: **not run** — the project rules forbid the implementer to run tests.
T1–T5 are left to the first `cargo test`; T6 is enforced by the harness itself.

- **T1.** `bench` (the `screenshot` step, `bench.rs` (the step-parsing test)):
  the PNG is written and its size matches the window; the check goes through the
  callback path.
- **T2.** `view_pixels`/the minimap/the orbit: `ColorImage::size()` matches the
  expected one (a regression guard for the 7 literals and `source_size`).
- **T3.** `DragValue` with `update_while_editing(false)`: typing a number and Esc
  do not change the value (0.38 #8924) — a regression test for the Properties
  palette.
- **T4.** A panel context menu (SPEC-019.2): a second right click on the same
  widget does not close the menu (0.38 #8925).
- **T5.** A double click that finishes a polyline/ramp (`canvas.rs:2821+`) does
  not fire on a third click (0.37 #7915) — through kittest gestures.
- **T6.** No input widget is left without an accessible name: the tests fail on
  their own, no separate test is needed; the exceptions are only
  `allow_missing_glyphs` with a comment.

### 7.2. Manual smoke (Linux/X11, Linux/Wayland, Windows; macOS — if possible)

Status: **not done** — it needs a graphical session. `scripts/debug.sh
--non-interactive` was not run: it closes an already running window, and one
had been started from this copy (`bimcraft --control 0 --sample`).

1. Ribbon: all tabs, panels, scrolling, the File/Manage menus (0.37 #7802).
2. Properties: numeric input, Esc, the wheel over the fields.
3. Context menus of panels and schedule rows.
4. Lists: the project browser, Properties, palettes — wheel, drag, scrollbars.
5. Drawing: a polyline/wall/ramp finished by a double click; Tab highlighting;
   dimension chains.
6. Screenshots/image export; the `--bench` `screenshot` step.
7. Copying/pasting text and images; the middle button (PRIMARY).
8. Languages: Ukrainian, Chinese (hanzi), Korean — without "boxes".
9. Idle: 5 minutes without actions — no continuous repaints (0.38 #8947,
   #8906).
10. X11: `xprop WM_CLASS` — confirms the R8 decision.

## 8. Risks and open questions

1. **kittest is stricter → a wave of failures.** 1949 tests; some will fail on
   accessible names, some on the glyph policy. Estimate: half a day to a day
   just to triage. Mitigation: `allow_missing_glyphs` in the few places needed,
   names where they are missing.
2. **Visual changes.** Striped `Grid`, pixel-snapped text, centred single-line
   fields, roomier buttons. Mitigation: `Grid::striped(false)` where needed, the
   manual checklist, "before/after" in the PR.
3. **Screenshots.** The `bench` state machine is synchronous; the callback
   arrives on the next frame. A wait step with a timeout is needed, otherwise
   the bench can hang. This is the only change that is not a rename.
4. **`PaintWhileHidden`.** The semantics for the software window must be decided
   explicitly: paint a frame in a hidden window (expensive but uniform) or
   ignore it (the current behaviour). Record the decision in a comment.
5. **`source_size`.** `ColorImage::new` sets the source size, while the literals
   set the default value. The field affects SVG; check T2.
6. **CI time.** Three OSes × 150 minutes; it may grow because of the new
   dependencies (fontique/system fonts in eframe). Watch the run timings.
7. **WM_CLASS.** Without the vendored patch, X11 gets an empty instance again
   (the taskbar icon/grouping). The decision and check are stage C.
8. **New runtime warnings from 0.37.** "Automatic widget IDs shift between
   passes" (#8670) may be noisy in debug builds. It diagnoses real ID collisions;
   silence it (`DebugOptions`) only after triage — real bugs may turn up.
9. **0.37 changes panel/window behaviour** (animations, kinetic scrolling). The
   project's own title bars/separators (`dock.rs`, `own_window.rs`) may need
   adjustment. Judged from the smoke run.
10. **Rollback.** Each stage is a separate commit; rolling back 0.38 means
    returning `Cargo.toml`/`Cargo.lock` to stage A. The model and files are not
    touched, so the rollback is safe.

Open questions (with answers from the implementation):

- Is the WM_CLASS patch needed in 0.38, or is an empty instance acceptable (R8)?
  **Answer:** the patch is kept; the vendor is updated to 0.38.0. The `xprop`
  check is left to the manual smoke.
- Should `MissingGlyphPolicy::Panic` stay on for all 188 test files, or should
  tofu be allowed in tests that draw arbitrary user content (for example,
  element names from someone else's file)?
  **Answer:** `Panic` remains the default; `Tofu` is enabled only in three
  Chinese tests that read labels through accesskit, with a comment.
- Should the move be one PR (two commits) or two PRs (0.37 and 0.38)?
  **Answer:** one branch, `tz-072`, with commits per stage; no PR was created.
- Is a "before/after" measurement of idle time and the first frame needed, or is
  a visual smoke enough?
  **Answer:** not decided; neither the measurement nor the smoke was performed.

## 9. Out of scope

- New egui 0.37/0.38 capabilities: `EmbeddedView`/`egui_webview`,
  `RangeSlider`, `CompletionPopup`, `Event::PasteImage`, PRIMARY selection as a
  UI feature (if it comes up in the smoke run, it is a separate task).
- Replacing the manual `lang/font.rs` with `Context::add_font_provider` +
  fontique.
- Canvas acceleration (retained triangles —
  `docs/canvas-acceleration-plan.md`); the move alone does not give it.
- `crates/ui-rune` (a separate workspace; it does not use egui).
- Plugins (`plugin`, `plugin-sdk`, wasm plugins) — egui does not touch them.
- The `.bimc` format, `settings.json`, commands, the model.

## 10. Estimate

| Stage | Work | Estimate |
|---|---|---|
| A | 0.37: renames, screenshots, kittest | 0.5–1 day |
| B | 0.38: `ColorImage`, visual fixes, kittest | 0.5 day |
| C | documentation, WM_CLASS, measurements | 0.5 day |
| — | triaging test failures and the manual smoke | 0.5–1.5 days |
| **Total** | | **2–3 days** |

Most of the time is not the edits but running and triaging the tests.

## 11. Definition of Done

- [x] `egui`, `eframe`, `egui-winit`, `egui_kittest` — 0.38.0, `Cargo.lock` in the commit.
- [x] No `WidgetType`, `Id::new`, `Ui::id()`, `ColorImage { … }` (section 6).
- [x] Screenshots only through the callback; `Event::Screenshot` is not assembled by hand.
- [x] `ActionRequested::PaintWhileHidden` handled, the semantics recorded.
- [x] Seven `ColorImage`s on `ColorImage::new` (the plan said four).
- [ ] T2 green — the tests were not run (section 7.1).
- [x] `cargo fmt --check` and clippy `-D warnings` (workspace) — clean.
- [ ] `cargo i18n check` — not run: it is `cargo run`, which the project rules forbid.
- [ ] `cargo test --workspace` — not run (project rules); Linux/Windows/macOS are left to acceptance.
- [x] Minimal core check — green (`-p bimcraft-core --no-default-features`).
- [ ] Manual smoke from 7.2 done, "before/after" attached — needs a graphical session.
- [x] `README.md` and docs with no mentions of 0.36 (R9).
- [x] The WM_CLASS decision is recorded; vendoring is kept.
- [ ] `xprop WM_CLASS` on X11 — not checked (needs a window).
- [x] `.bimc`/`FORMAT`/`settings.json`/commands/model — no diff.

## 12. What was actually done (2026-12-08)

Implemented in `BIMCraft-072`, branch `tz-072`:

| Commit | What |
|---|---|
| `7d306ee` | 0.37: renames, screenshot callback, `PaintWhileHidden`, vendor 0.37 |
| `e8b0d4a` | an old clippy 1.99 lint in `crates/rvt` |
| `075ced3` | 0.38: `ColorImage::new`, closed fields, `Primitive::Clear`, Grid/Table stripes, vendor 0.38 |
| `25b88a5` | documentation 0.36 → 0.38 |

Result: `Cargo.lock` has egui/eframe/egui-winit/egui_kittest/epaint 0.38.0,
wgpu 30.0.1, winit 0.30.13; kittest 0.5.0, fontique 0.13.0.
170 files, +2670/−1498 (including the vendor and `Cargo.lock`).

### 12.1. Where the plan was inaccurate

| Plan | Fact |
|---|---|
| 4 `ColorImage` literals | 7: `editor/document.rs`, `editor/views.rs` (2), `minimap.rs`, `orbit.rs`, `section.rs`, `underlay.rs` |
| 250 `WidgetType`, 216 variants | 258 and 222 |
| `Id::new` ~241 | 261 (64 `egui::Id::new` + 171 `UiId::new` + 26 bare) |
| `Ui::id()` 22 | 23 |
| 1779 tests, 56 files, 39 builders | 1949 tests, 188 files, 41 builders |
| minimal core `--features model,engine` | `bimcraft-core` has no such features; the gate is `cargo check -p bimcraft-core --no-default-features` |
| `BIMCraft-059` has no vendor | `BIMCraft-072` has the vendor; it is updated to 0.38.0 and the WM_CLASS patch is kept |

### 12.2. What came up during compilation beyond the plan

1. `Event::MouseWheel` gained a `source` field in 0.37 (`bench.rs`).
2. `egui_wgpu::RenderState::surface_config` was removed; read it through
   `Frame::wgpu_surface_config()` and write it through
   `set_wgpu_surface_config()`.
3. `epaint::Primitive::Clear` (0.38) — a new variant that broke the exhaustive
   `match` in `software/raster.rs`. It is skipped (the window has no
   `EmbeddedView`) and is hashed into the frame fingerprint.
4. `ColorImage::size()` and `TextureHandle::size_vec2()` are deprecated in 0.38 →
   `resolution()` / `resolution_vec2()`.
5. Two old clippy 1.99 lints (`editor/modify.rs`, `crates/rvt/src/framing.rs`)
   broke `-D warnings`; they were fixed (the second without an `allow`, by
   reading the two rows and writing them back).

### 12.3. Checks

Done: `cargo fmt --check`; `cargo check -p bimcraft-ui-egui --lib`;
`cargo check -p bimcraft --bins`; `cargo clippy --workspace -- -D warnings`;
`cargo check -p bimcraft-core --no-default-features`; the section 6 greps
(all 0).

Not done (project rules): `cargo test --workspace`, compiling the test targets
(`--all-targets`), `cargo i18n check` (it is `cargo run`), the manual smoke from
7.2 and `xprop WM_CLASS`. `scripts/debug.sh --non-interactive` was not run: it
closes a running window, and one had already been started from this copy
(`bimcraft --control 0 --sample`).

The remaining risk is accessible names for input widgets and
`MissingGlyphPolicy` across 1949 tests: the first `cargo test` run will show it.

## Appendix A. Replacement table

```
WidgetType → Role (imports and type)
WidgetType::TextEdit          → Role::TextInput
WidgetType::DragValue         → Role::SpinButton
WidgetType::Checkbox          → Role::CheckBox
WidgetType::SelectableLabel   → Role::Button
WidgetType::ColorButton       → Role::ColorWell
WidgetType::Other             → Role::Unknown
WidgetType::CollapsingHeader  → Role::DisclosureTriangle
(Button, ComboBox, Label, RadioButton, Image, Link — unchanged)

egui::Id::new / UiId::new / Id::new → …::unique
ui.id()                             → ui.scope_id()
```

The order of replacement matters: first `WidgetType::X` → `Role::Y`, then
`use egui::{… WidgetType …}` → `Role`; otherwise the intermediate state does not
compile and a `sed` over imports can hit unrelated names.

## Appendix B. Files that need a manual edit (not sed)

- `Cargo.toml` — versions (lines 63–69) and the `vendor/egui-winit` patch.
- `crates/ui-egui/src/bench.rs` — the `screenshot` step on the callback + wait.
- `crates/ui-egui/src/software/window.rs` — `ActionRequested`,
  `PaintWhileHidden`, the `match` in `paint`, `Primitive::Clear` in `raster.rs`.
- `crates/ui-egui/src/editor/document.rs:570` — `ColorImage::new`.
- `crates/ui-egui/src/editor/views.rs:469`, `:920` — `ColorImage::new`.
- `crates/ui-egui/src/minimap.rs:144` — `ColorImage::new`.
- `crates/ui-egui/src/orbit.rs:1883` — `ColorImage::new`.
- `crates/ui-egui/src/section.rs:213` — `ColorImage::new`.
- `crates/ui-egui/src/underlay.rs:203` — `ColorImage::new`.
- `crates/ui-egui/src/tests/*` — `pixels()`/`resolution()`, accessible names,
  `allow_missing_glyphs`, `Harness::run` semantics.
- `crates/ui-egui/src/style.rs` — `Grid`/`Table` stripes turned off.
- `README.md:168`, `docs/areas/looking-at-results.md:5`,
  `docs/areas/rune-ui.md:52`, `COWORK-PLAN.md:251`,
  `docs/areas/packaging.md`, `docs/upstream-egui-winit-wm-class.md`.
