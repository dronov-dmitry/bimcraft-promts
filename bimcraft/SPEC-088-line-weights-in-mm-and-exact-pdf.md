# SPEC-088. Line weights in mm in Object Styles and exact PDF printing

- **Number:** SPEC-088
- **Date:** 2026-12-15
- **Status:** draft, implementation required
- **Base:** `BIMCraft-085` (`FORMAT 23`)
- **Source:** Issue #809 (`davedacrack`, 2026-12-11), item 3: “Line weights” — set the weight directly in mm per
  category/object style and per scale, print it exactly in PDF instead of approximating through pens
- **Related:** Issue #809 (other items — SPEC-086, SPEC-087, SPEC-089), `docs/areas/views-and-graphics.md`,
  `crates/core/src/pen.rs`, `crates/core/src/styles.rs`, `crates/core/src/standards.rs`,
  `docs/areas/pen-and-lineweights.md` (if it exists — check `docs/areas`)
- **Task type:** Object Styles model + renderer + PDF/export + UI; optional fields are added to `ObjectStyle`
  (`projection_mm`, `cut_mm`, `by_scale`), `FORMAT` is bumped 23 → 24 (in this branch; when merged sequentially with
  SPEC-087/089 — the next free number, with an empty migration).

> **In brief.** Remove the “mm through a pen number” dependency for Object Styles while keeping pens as a compatible
> fallback:
>
> 1. `ObjectStyle` (`crates/core/src/styles.rs`) gets direct paper weights in mm:
>    `projection_mm: Option<f64>`, `cut_mm: Option<f64>` (base for all scales) and
>    `by_scale: Vec<ScaleStyle>` (`{scale, projection?, cut?}` — overrides for the view's nearest scale).
>    The old `projection: Pen`/`cut: Pen` remain and are used when no direct mm is set (old projects and built-in
>    standards draw as before).
> 2. The `object_styles` command accepts `projection_mm`/`cut_mm`/`by_scale` (number in mm on paper, 0.01…20 mm;
>    `null` clears direct mm and returns to the pen), and still accepts legacy `projection`/`cut` (pen 0…16).
>    The command reply shows both pens and direct mm/by_scale.
> 3. The core resolves a category's line weight at view scale `n`: nearest `by_scale` row → base
>    `projection_mm`/`cut_mm` → pen via `Model::line_weights().at(n)`; subcategories and `component` inherit the
>    category style (as now).
> 4. The paper width in mm goes through `Drawing`/`Prim::Line` without quantizing to a pen; **PDF writes the stroke
>    width exactly**: `mm * page_scale * 72 / 25.4` pt (without rounding to the nearest pen/pixel), taking
>    `Scale::Fit`/tiles into account; PNG/SVG get the same width; a view at 1 : n uses mm of the assigned scale.
> 5. The Object Styles UI shows weights in mm (with a scale selector “All scales” or a specific project scale) and
>    writes `projection_mm`/`cut_mm`/`by_scale`; Line Weights (pens) and `graphics` weight overrides remain for
>    compatibility/annotations.
> 6. `FORMAT` 24 with an empty migration; old files ≤ 23 are read without behavior changes.

## 0. General rules of work

1. Communication language is Russian; code, code comments, command names/JSON keys and core diagnostics are English;
   UI strings go through `t`/`tf`/`tc`/`msg!`/`ui_msg!`; translations — via `translations/` (`cargo i18n update` is
   run by the user/CI; do not edit `.pot` files by hand).
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** in this task without the user's direct request
   (`~/.config/opencode/rust-rules.md`). Allowed checks: `cargo fmt --check`, `cargo check`, `cargo clippy` (without
   `--all-targets`), `cargo i18n check`. CI runs the tests.
3. No new dependencies; no `unsafe`; existing JSON formats are extended additively; old commands and files keep
   working.
4. Repository documentation (`docs/`, `README.md`) is English; this SPEC is a personal document.
5. Atomic commits: ObjectStyle model/validation + format, renderer/primitive width, PDF, commands/standards, UI/
   translations, documentation; every commit leaves the workspace buildable.

## 1. Actual state on `BIMCraft-085`

### 1.1. What exists today

| Layer | Where | Current state |
|---|---|---|
| Pens | `crates/core/src/pen.rs` (`Pen`, `MAX_PEN = 16`, `LineWeights`, `ScalePens`, `Weights`) | `Pen(0..=16)`: 0 — hairline; 1–16 — indices into the width table. `LineWeights { model: Vec<ScalePens>, annotation: Row }`: `model` — columns `{scale, widths: [16 mm]}` (1–32 scales, 6 default columns: 10/20/50/100/200/500 or imperial); `annotation` — 16 widths in mm. `LineWeights::at(n)` takes the nearest scale column (`ln(scale/n).abs()`, on a tie — the finer scale) and returns `Weights { model: [17], annotation: [17] }`; `Weights::mm(pen, annotation)`. |
| Object Styles | `crates/core/src/styles.rs` (`ObjectStyle`, `default_of`, `inherited`, `Model::object_style`, `Model::object_style_of`) | `ObjectStyle { projection: Pen, cut: Pen }` — a pen number for the category's visible and cut lines. `default_of`: mostly `projection = Pen::PROJECTION(4)`, `cut = Pen::CUT(10)`; doors/windows — cut `MEDIUM(6)`; mass — both `PROJECTION(4)`; railing — its own; `curtainpanel` — both `PROJECTION(4)`. `inherited`: a subcategory takes the parent's style; a family category without its own row — `component`; otherwise `default_of`. `Model::object_style(cat)` returns `self.object_styles.get(cat).copied().unwrap_or_else(inherited)`. |
| `object_styles` command | `crates/core/src/commands.rs` | `{categories?: {category: {projection?: pen, cut?: pen}, …}, reset?: true}`. Accepts only `Pen` (deserialization: whole number 0..=16). When equal to `inherited`, the row is removed; `reset` clears `object_styles`. Reply: `{"categories": [{"category", "projection": pen, "cut": pen, "own": bool}, …]}`. Under a built-in standard the standard's categories are read-only. |
| `line_weights` command | `crates/core/src/commands.rs` (`line_weights`) | `{model?: [{scale, widths: [16 mm]}, …], annotation?: [16 mm], reset?: true}` — still a table of **pen** widths; read-only under a standard. |
| Object Style rendering | `crates/core/src/render.rs` (`BY_CATEGORY`, `Drawing::by_category`, `style_of`, `Drawing::weigh`, `Drawing::width`, `Drawing::stroke`) | Category primitives are marked with `Pen = BY_CATEGORY`; `by_category(style)` replaces it with `st.cut` for `Part::Cut` and `st.projection` otherwise. `weigh(annotation)` sets `Prim::Line { width }` = `weights.mm(pen, annotation?) * sheet::DENSITY * paper` (f32, drawing pixels; `DENSITY = 5` px per paper mm) for each primitive with a pen. `Drawing::width(pen)` — for early lines/patterns. `Visibility/Graphics` masks/overrides (`Look`) store `weight: Option<Pen>` and substitute the pen. |
| Primitive width | `crates/core/src/render.rs` (`Prim::Line { pts, width: f32, color, dash, closed }`) | Width is a single `f32` in drawing units (pixels at `DENSITY`), obtained from the pen's mm via f32 multiplication; there is no separate exact paper mm width per primitive. `Prim::Text`/lettering carry their own stroke widths (`drawn.strokes`); they are not from Object Styles. |
| PDF export | `crates/core/src/pdf.rs` (`draw`, `Place`, `PT = 72/25.4`), `crates/core/src/export/formats/document.rs`, `export/mod.rs` (`Place { k, at, clip }`) | `draw(surface, d, place, …)`: transform `s = k * PT`, then for `Prim::Line` sets `Stroke { width: *width, … }` in path coordinates; the resulting PDF thickness = `width * k * PT`, where `k` is the scale of placing the drawing on the sheet/page (`Place`). With `Scale::Fit`/tiles `k` scales the width too. The width came from `f32` drawing pixels, i.e. from the pen table with rounding. |
| SVG/PNG/DXF | `crates/core/src/export/formats/picture.rs`, `line.rs` | SVG/PNG draw the `Drawing` (primitive widths in pixels/mm); DXF converts `width / DENSITY` into a DXF weight. |
| Standards | `crates/core/src/standards.rs`, `standards/ua.rs` | `StandardDefinition` stores `line_weights: LineWeights` and `object_styles: BTreeMap<String, ObjectStyle>`; built-in NBR/ISO/UA and `custom_standard` use `ObjectStyle { projection: Pen, cut: Pen }`; `TechnicalStandard::object_styles()` returns `BTreeMap<&'static str, ObjectStyle>`. |
| UI | `crates/ui-egui/src/objectstyles.rs`, `lineweights.rs`, `graphics.rs` (`pen_name`), `standards.rs` | Object Styles — a “Category / Projection(pen) / Cut(pen)” table with pen drop-downs 0..16; Line Weights — a table of mm widths per pen/scale; standards — their own pen tables. |
| Format | `crates/core/src/model.rs` | `FORMAT = 23`; `Model.object_styles: BTreeMap<String, ObjectStyle>` (`#[serde(default, skip_serializing_if…)]` inside `ObjectStyle`'s deny_unknown_fields). |

### 1.2. What is missing

1. `ObjectStyle` cannot set a thickness in mm: only a whole pen number 0..16.
2. A category cannot specify different mm at different scales (except by picking a pen in the `line_weights` table,
   where the width belongs to the pen, not to the category).
3. `Prim::Line` does not store an exact mm width: the PDF result depends on `f32` rounding and the nearest pen choice.
4. The Object Styles UI neither shows nor edits mm/scale; Line Weights is still about pens.
5. Validation/standards/`custom_standard` do not know the new fields and do not validate the mm/by_scale range.

## 2. Goals

1. **Direct mm in Object Style.** For every category/subcategory/curtain-wall part and `component`, it is possible
   to set:
   - `projection_mm` and/or `cut_mm` — mm on paper (0.01…20.0, finite) for all scales without a `by_scale` row;
   - `by_scale`: up to `MAX_SCALES` (32) rows `{scale, projection?, cut?}` — mm for scale 1 : `scale`; for a view of
     scale `n` the row with the nearest `scale` by `ln(scale/n).abs()` is taken (on a tie — the finer scale, as in
     `LineWeights`); a row may set only projection or only cut, the other field inherits from the base (mm or pen).
2. **Pen compatibility.** If `projection_mm`/`cut_mm` and the corresponding `by_scale` row are not set, the old
   `projection: Pen`/`cut: Pen` are used via `Model::line_weights().at(n).mm(pen, false)` — old projects, standards
   and tests produce the same millimeters as before. Mixing is allowed: e.g. `cut_mm` is set while `projection`
   stays a pen.
3. **`object_styles` command.** Accepts and returns the new fields, legacy pens keep working; `null` clears direct mm
   (and returns to the pen); `by_scale` is replaced as a whole (or `null` clears it) and sorted by scale; errors are
   clear and occur before changing the model. New fields are read-only under a built-in standard just like the old
   ones.
4. **Exact paper width.** An allowed mm weight of a category reaches rendering without quantizing to a pen:
   `Drawing`/`Prim::Line` stores the exact paper width in mm (or an equivalent from which it is derived without
   rounding to a pen); `weigh`/`width` produce the correct pixel width for raster/UI (`mm * DENSITY * paper`) and
   the exact mm for vector/PDF.
5. **Exact PDF.** For a `Prim::Line` with an mm width, the effective stroke thickness on the PDF page equals
   `mm * page_scale * 72 / 25.4` pt, where `page_scale` is the scale of placing the sheet/drawing on the page
   (`Scale::Fit`, tiles, 100% — 1.0). No rounding to the nearest pen, no “hairline” substitution (except the explicit
   `hairlines` option), no loss of precision via `f32` pixels beyond ≤ 0.001 mm. Pen widths (legacy/annotations/
   overrides) are printed as before, but through the same exact path (the `LineWeights` table is already in mm).
6. **View/scale.** Plans/sections/elevations/3D/sheets/viewports with their own scale use `ObjectStyle` at their scale
   `n` (1 : n); a viewport whose scale differs from the view's — at the viewport scale (as `weights =
   m.line_weights().at(n)` now).
7. **Standards, format, UI, documentation, tests.** `StandardDefinition`/`custom_standard` serialize and validate
   the new fields; `FORMAT = 24` with an empty migration; Object Styles UI edits mm and scale; tests §9; command
   descriptions and `docs/areas/views-and-graphics.md` are updated.

## 3. Non-goals

- Do not remove or break the pen system (`Pen`, `LineWeights`, `line_weights`, `graphics` `weight: Pen`): it stays
  for compatibility, annotations (which already have mm in `line_weights.annotation`) and existing projects/standards.
- Do not change the format or behavior of `line_weights` (pen width table by scale/annotations) except documentation.
- Do not add mm weights to `Visibility/Graphics`/filters/`Line Styles` (they keep pens; they still resolve through
  `LineWeights` to mm). If desired, that is a separate task.
- Do not change font/lettering stroke widths (`Prim::Text`, `drawn.strokes`/`underline_width`) — they are defined by
  the font, not Object Styles; text tracking is SPEC-089.
- Do not change DXF/IFC export (DXF still maps to the nearest allowed DXF weight; PDF accuracy is the issue goal).
- Do not change masks/hatches (drafting/model patterns), transparency, colors/overrides, except line weights.
- Do not forcibly migrate existing `ObjectStyle` entries from pens to mm: the pen table/values remain; an old build
  on a 24 file gets a clear “saved by a newer BIMCraft” instead of a serde error.

## 4. Key decisions

### 4.1. `ObjectStyle` and `ScaleStyle` model

```rust
// crates/core/src/styles.rs
#[derive(Clone, Copy, Debug, PartialEq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct ScaleStyle {
    pub scale: f64,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub projection: Option<f64>, // mm on paper
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub cut: Option<f64>,        // mm on paper
}

#[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct ObjectStyle {
    pub projection: Pen,
    pub cut: Pen,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub projection_mm: Option<f64>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub cut_mm: Option<f64>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub by_scale: Vec<ScaleStyle>,
}
```

- `ObjectStyle` is no longer `Copy` (it contains a `Vec`); fix places using `styles.get(cat).copied()`/`ObjectStyle`
  by value in `styles.rs`, `commands.rs`, `render.rs`, `graphics.rs`, `standards.rs`, tests — to `clone()`/references.
  This is mechanical; the compiler lists all places.
- `Default`/constructor for `ObjectStyle` (if needed): keep `default_of`, add `..Default::default()` (implement
  `Default` with `Pen::HAIRLINE`/`PROJECTION`? — better an explicit `ObjectStyle::pens(projection, cut)` so as not to
  confuse the default pen with hairline; tests and standards use `pens(...)`).
- `ObjectStyle::check(&self, category)` validation:
  - old `projection`/`cut` — as now (`is_valid()`, 0..=16);
  - `projection_mm`/`cut_mm` when `Some(w)`: `w.is_finite() && WIDTH_RANGE.contains(&w)` (0.01…=20.0 mm — the same
    `pen::WIDTH_RANGE`);
  - `by_scale.len() <= MAX_SCALES (32)`; every `scale` is finite and within `graphics::SCALES` (as in
    `LineWeights::check`); scales are unique (or sorted/deduplicated by the command, but in the model — no duplicates:
    a duplicate → error); `projection`/`cut` in `Some` — within `WIDTH_RANGE`; a row without both fields
    (`None`/`None`) — error (meaningless row); `by_scale` is stored sorted ascending by `scale`.
  - Errors name the category and field: `object style \`wall\` cut_mm: ...`.
- `inherited`/`default_of` return `ObjectStyle` with `projection_mm: None, cut_mm: None, by_scale: vec![]`;
  `Model::object_style(category)` returns `&ObjectStyle`? It currently returns a copy; a clone or a `Cow`/owned
  reference is fine — what matters is that new fields are inherited (a subcategory/`component` takes the whole
  style).
- Equality/removal of “own” as now: if the style equals `inherited(&styles, cat)` (including the new fields) — do not
  store its own row; `own` in the reply — presence of a key in the map.

### 4.2. Resolving weights at a scale

```rust
// crates/core/src/styles.rs
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct ObjectWeights {
    pub projection: f64, // mm on paper
    pub cut: f64,        // mm on paper
}

impl Model {
    /// Object style weights of `category` in a view at 1 : `scale_n`, mm on paper.
    pub fn object_weights(&self, category: &str, scale_n: f64) -> ObjectWeights;
}
```

Algorithm for category `category`:
1. Take `style = self.object_style(category)` (already accounts for `inherited`: subcategories/`component`/`default_of`).
2. For each of `projection`/`cut`:
   - find the nearest `style.by_scale` row by `ln(row.scale / scale_n).abs()` (on a tie — the smaller `row.scale`, as
     in `LineWeights::at`); if the row exists and its field is `Some(w)` → `w`;
   - otherwise if `style.projection_mm`/`cut_mm` is `Some(w)` → `w`;
   - otherwise take the pen `style.projection`/`cut` and `self.line_weights().at(scale_n).mm(pen, false)` (the pen
     table, as now; `false` — model, not annotation).
3. `scale_n` must be finite and positive; callers always pass the scale of the view/viewport.
4. Old projects without new fields give exactly `line_weights.at(n).mm(pen, false)` — zero regression.

For `render.rs::style_of`/`Drawing::by_category`: instead of returning a pair of pens, call
`m.object_weights(category, scale_n)`; for a subcategory/family — `m.object_weights(sub_or_category, scale_n)` (or
`m.object_style(...)` + the same resolve). Take `scale_n` from the same place where `d.weights =
m.line_weights().at(n)` is computed (`render::draw`/`plan`/`section`/`detail`/`sheet::draw`/`sketch` — add a
`scale_n: f64` field to `Drawing` next to `weights`, fill it on creation/scale change, including sheet viewports with
their own `vp.scale`).

### 4.3. Exact primitive width and override handling

So that PDF prints “exactly in mm”, the paper line width must travel through the drawing separately from the pixel
`f32`:

- Extend `Prim::Line` with an exact paper width field, for example:
  ```rust
  Line {
      pts: Vec<(f32, f32)>,
      width: f32,              // drawing px for raster/UI (as now)
      width_mm: Option<f32>,   // paper mm at 1:1 (exact line width) — or f64
      color: Rgb, dash: Option<Vec<f32>>, closed: bool,
  }
  ```
  or store mm in a parallel `Drawing` array (`widths_mm: Vec<Option<f64>>`) in sync with `prims` (then fewer edits to
  `Prim::Line` literals, but it must be maintained in `crop.rs`, `again.rs`, `restyled`, `moved`, sheet stitching,
  etc. — choose one approach during implementation; **invariant**: mm is not lost before PDF and is not recomputed
  from a rounded pixel). Recommended option — a `width_mm` field in `Prim::Line` with `Option<f64>` (or `f32` with a
  precision test ≤ 0.001 mm); update literals/patterns (`..`), `crop`, `restyled` (copy), `same_as`, DXF/lines (use
  `width` as before).
- `Drawing::weigh`:
  - for every primitive with a pen (`pens[i] = Some(pen)`) the width in mm = `weights.mm(pen, annotation)` — as now,
    but write `width_mm = Some(mm)` as an exact `f64`/`f32` without first rounding to pixels;
  - for Object Style direct mm, the weight channel must carry either `Pen` or `Mm(f64)` (e.g. extend the
    `pens`/add a `weights: Vec<Option<Weight>>`, where `Weight { Pen(Pen), Mm(f64) }`); `by_category` fills
    `Mm(weight_mm)` for direct mm and `Pen(...)` for legacy pens; `Look`/`graphics` overrides with a pen replace the
    weight with `Pen(pen)` (an override has priority, as now); `weigh` resolves `Pen` via `Weights`, `Mm` directly;
    `width = (mm * sheet::DENSITY) as f32 * paper`, `width_mm = Some(mm)`.
  - For annotation/lettering (`Prim::Text` fallback) — the previous path; set `width_mm` from the same mm if PDF
    needs it for text strokes (otherwise PDF keeps computing `width * k * PT`, which for old pens/text is already
    precise within f32; tests must not get worse).
- Check all places where `Prim::Line` is created directly (`render/dimensions.rs`, `render/regions.rs`,
  `render.rs::lettering_fallback`, `sheet.rs`, etc.): for lines with their own width (e.g. hatch/text strokes)
  `width_mm` is either `Some(width / DENSITY)` (if width is in px at `DENSITY`) or `None` (PDF uses the old
  calculation); the important thing is not to lose precision for Object Style lines.

### 4.4. PDF

`crates/core/src/pdf.rs` (`draw`) and `crates/core/src/export/mod.rs` (`Place`):

- For a `Prim::Line` with `width_mm: Some(mm)`, set the stroke thickness so that the final thickness on the page is
  **exactly** `mm` paper millimeters taking the page scale into account:
  - in `draw` the path is drawn in drawing coordinates, transform `s = k * PT` (`k` from `Place`), where `k` includes
    the placement scale (`Scale::Fit`, tiles). If `width_mm` is paper mm at 1:1, the width in path coordinates must
    be `mm * DENSITY / (paper_factor)`? — simpler: compute `effective_mm = mm` and set
    `Stroke.width = (mm / page_mm_per_drawing_unit) * ...`; in practice, for a sheet drawn at `DENSITY` px/mm,
    `width_mm * DENSITY` is the width in path units when `Place.k = 1/DENSITY*m`; **mandatory test**: for
    `Scale::Custom(100)`/`Scale::Fit` and an A3/A4 page the final PDF thickness (pt → mm) equals the specified mm ×
    page_scale with tolerance 1e-4 mm. In `pdf.rs::draw` the final `Stroke.width` in path units = `mm * DENSITY`
    (multiplied by `k * PT` gives `mm * PT` if `Place.k` converts `DENSITY` px into paper mm; verify the existing
    `Place.k` formula and do not break a 1:1 sheet).
  - `Scale::Fit`/tiles: `Place.k` already scales the drawing; the width must scale by the same factor (paper mm of
    the sheet × fit factor) — this is natural when `width` is in path coordinates.
  - the `hairlines: true` option (recoloring/thin lines) keeps setting `width=0.0` (as in
    `export/formats/mod.rs::restyled` now), regardless of `width_mm`.
  - rounding: do not quantize to `0.01`/pen; write a float with enough precision (krilla takes f32; the result
    `0.35 mm → 0.99212598 pt`, etc., test tolerance 1e-4 mm).
- If `width_mm: None` (old paths/text/hatching) — use the existing `width` with no regression.
- Check the PDF `raster` mode (`options.pdf.raster`) — it draws an image from the `Drawing` (pixels), the width will
  be pixel-based from `width`; this is expected; mm accuracy is for vector PDF.
- SVG/PNG (`picture.rs`, `render`): SVG export uses Drawing widths (mm/px); verify that direct mm gives the expected
  width on a sheet too; test pixel line thickness/width in `Drawing`.

### 4.5. `object_styles` command

Extend the input structure (in `crates/core/src/commands.rs::object_styles`):

```jsonc
object_styles {
  "categories": {
    "wall": {
      "projection": 4,                 // legacy pen (optional)
      "cut": 10,                       // legacy pen (optional)
      "projection_mm": 0.18,           // optional | null (clear direct mm)
      "cut_mm": 0.35,                  // optional | null
      "by_scale": [                    // optional | null (clear all rows); replaces the list wholly
        {"scale": 50, "projection": 0.25, "cut": 0.5},
        {"scale": 200, "cut": 0.25}    // projection inherits base/pen at 1:200
      ]
    },
    "door": {"cut_mm": null}           // clear direct mm, use pen again
  },
  "reset": true                        // clear all object_styles (existing)
}
```

- Merge semantics (as now for `projection`/`cut`):
  - absent field — leave as was; `null` in `projection_mm`/`cut_mm` — set `None`; a number — check
    `WIDTH_RANGE` (0.01…=20.0) and set `Some`;
  - `projection`/`cut` (legacy) — as now, update the pen; validation `Pen` (whole 0..=16);
  - `by_scale`: `null` → clear; array → replace wholly (do not merge with old rows); each row
    `{scale, projection?, cut?}`, values mm or `null` (clear the field in the row), scale valid/unique, the row must
    have at least one non-None field; after parsing validate `ObjectStyle::check` and sort by `scale`; errors mention
    the category and row.
  - After merging/validation: if the style equals `inherited(&styles, &cat)` (including all fields) — remove the
    category row from `object_styles`, otherwise insert it; if changed — update `standard_object_style_changed` for
    touched categories (as now). One call is one undo step.
- Under a built-in standard: if a category belongs to `standard_definition().object_styles` and the request changes any
  fields (including mm/by_scale) — error `the built-in standard ... owns the object style of ...` (as now). `reset` —
  as now.
- Reply (list of all categories `MODEL` + `model_subs()` + `CURTAIN_PARTS`):
  ```json
  {"categories": [
    {"category": "wall", "projection": 4, "cut": 10,
     "projection_mm": 0.18, "cut_mm": 0.35,
     "by_scale": [{"scale": 50.0, "projection": 0.25, "cut": 0.5}],
     "own": true}, …
  ]}
  ```
  For absent fields — `projection_mm: null`, `cut_mm: null`, `by_scale: []` (or omit? — better always return
  explicitly `null`/`[]` for deterministic tests/UI; fix in the SPEC and update existing expected JSON test objects by
  adding these keys). `own` — whether there is an own entry in `Model.object_styles`.
- The `object_styles` doc string in `commands.rs` is updated: mm fields, by_scale, nearest scale, mm-over-pen
  priority, `null` clearing, read-only under a standard.
- `StandardDefinition`/`TechnicalStandard::check` already calls `ObjectStyle::check` for every category; update
  signatures (clone/reference) and `by_scale` validation; built-in standards `standards.rs`/`standards/ua.rs` —
  `ObjectStyle { projection: Pen…, cut: Pen…, ..Default::default() }` or `ObjectStyle::pens(...)`.
- `custom_standard`/`custom_standard_export`/`import`: JSON `object_styles` automatically includes the new fields;
  verify roundtrip/`from_project`/`like`/`adapt`/diff (`differs` in `standard`/`custom_standard`) and standard tests.

### 4.6. Object Styles UI

`crates/ui-egui/src/objectstyles.rs`:

- Add a scale selector (ComboBox): **All scales** (base `projection_mm`/`cut_mm`) and project scales
  (`units.scales()`/`m.line_weights().model` scales, plus possibly custom scale input as in Line Weights — minimum: a
  list of project scales). The selected scale determines which row is read/written:
  - “All scales” → fields write `projection_mm`/`cut_mm` (or, if a field is not set, show the resolved value at the
    project's base scale/1:100 with a note that a pen is in effect; entering a number sets direct mm);
  - a specific scale → fields show the resolved `object_weights(cat, scale)` (taking pen/base into account);
    entering a number writes a `by_scale` row for that scale; `null`/clearing the field (context menu/a “Use
    pen/default” button/clear) removes the override.
- Table: `Category | Projection (mm) | Cut (mm)`; fields — `DragValue` with range `0.01..=20.0`, `speed(0.01)`,
  `max_decimals(2)`, `suffix(" mm")`; add a hint/line that without mm a pen and the Line Weights table are used; for a
  locked standard fields are disabled (as now).
- `edited_params`/draft → the `object_styles` command builds only changed categories with `projection_mm`/`cut_mm`/
  `by_scale` (and legacy pens if they changed); the draft stores the whole `ObjectStyle` (no longer `Copy` — clone it
  / use `BTreeMap<&'static str, ObjectStyle>` as now).
- Update UI translation strings (`Category`, `Projection`, `Cut` already exist; new ones — `All scales`, hints) via
  `msg!`/`t` and `cargo i18n update` (user/CI); do not change the meaning of `lineweights.rs` (pens remain); you may
  update the explanatory text that Object Styles can set mm directly.
- `standards.rs`/`objectstyles` for families (FE-19) — keep behavior (family category style; new fields work the same).

## 5. Implementation stages

### 5.1. Stage A. Model, validation, format

Files `crates/core/src/styles.rs`, `crates/core/src/model.rs`, `crates/core/src/standards.rs`,
`crates/core/src/standards/ua.rs`:

1. `ScaleStyle`, new `ObjectStyle` fields, `ObjectStyle::check`, `ObjectStyle::pens`/`Default`, `object_weights`; fix
   `Copy`→`Clone`/references across the workspace (compiler).
2. `FORMAT = 24` + comment in `model.rs` and `Model::migrate`; update hard `FORMAT` checks
   (`crates/core/src/tests.rs:7316` and all found by `FORMAT`).
3. Built-in standards and `custom_standard`/diff/check — constructors with new fields; standard tests.

### 5.2. Stage B. Renderer and exact width

Files `crates/core/src/render.rs` (and `render/*`), `crates/core/src/pen.rs` if needed:

1. Introduce a weight channel `Pen | Mm(f64)` in `Drawing` (`pens`/a new array) or an equivalent;
   `style_of`/`by_category` return/apply `m.object_weights(category, scale_n)`; fill `Drawing.scale_n` everywhere
   `weights = m.line_weights().at(n)` is set (draw/plan/section/detail/sheet/sketch/viewport with its own scale).
2. `Prim::Line` with exact `width_mm` (or a parallel array), update constructors/patterns/`crop`/`again`/`restyled`/
   `same_as`; `weigh`/`width` set both the pixel width and mm.
3. Check `Look`/`graphics` weight overrides: an override pen has priority (as now), but its mm is also computed
   exactly via `Weights`; `line_weights` for annotations does not change in meaning.
4. Renderer tests: direct mm at different scales, inheritance/subcategories/component, legacy pens with no regression.

### 5.3. Stage C. PDF and export

Files `crates/core/src/pdf.rs`, `crates/core/src/export/mod.rs`, `crates/core/src/export/formats/document.rs`,
`crates/core/src/export/formats/line.rs`/`picture.rs` (verification):

1. `pdf.rs::draw` uses `width_mm` for `Stroke.width` taking `Place.k`/`PT` into account so the final page width is
   exact (`mm * page_scale * PT`), without quantization; `hairlines` — as now.
2. Check PDF `Zoom`/`Fit`/tiles/`render`; if needed pass the `paper` factor into `Place`/`draw` and use it in the
   calculation.
3. Tests: a helper converting mm to PDF points; an integration PDF sheet test with an mm object style;
   `Scale::Fit`/tile; regression of old pens.

### 5.4. Stage D. Commands, standards, UI

1. `commands.rs::object_styles` — new fields/merging/`null`/reply/doc; update tests `styles.rs`, `commands.rs`,
   `standards.rs`, UI tests `tests/objectstyles.rs` (if any).
2. `objectstyles.rs` — scale, mm fields, writing/clearing; new translation strings; `standards.rs` — if it edits
   standard rows, show/accept the new fields (at minimum do not fail and preserve them).
3. Documentation `docs/areas/views-and-graphics.md` (Object Styles mm/scale, PDF accuracy, pen compatibility), if
   needed `docs/areas/pen-and-lineweights.md` and `ROADMAP.md`.

## 6. Data model, commands, files

### 6.1. Data model

See §4.1 (`ScaleStyle`, `ObjectStyle`) and §4.2 (`ObjectWeights`, `Model::object_weights`). `FORMAT` 23 → 24 with an
empty migration step; old `ObjectStyle` without new fields are read as before (`projection_mm: None, cut_mm: None,
by_scale: []`).

### 6.2. Commands (examples)

```json
object_styles {"categories": {"wall": {"cut_mm": 0.5}}}
→ {"categories": [{"category": "wall", "projection": 4, "cut": 10,
    "projection_mm": null, "cut_mm": 0.5, "by_scale": [], "own": true}, …]}

object_styles {"categories": {"wall": {
  "projection_mm": 0.18, "cut_mm": 0.35,
  "by_scale": [{"scale": 50, "projection": 0.25, "cut": 0.5}, {"scale": 200, "cut": 0.25}]
}}}
→ … "by_scale": [{"scale": 50, "projection": 0.25, "cut": 0.5}, {"scale": 200, "cut": 0.25}], …

object_styles {"categories": {"wall": {"cut_mm": null}}}
→ … "cut_mm": null, pen cut is in effect again …

object_styles {"categories": {"wall": {"cut_mm": 25}}}
→ error: object style `wall` cut_mm: ... (0.01..=20 mm)

object_styles {"categories": {"wall": {"by_scale": [{"scale": 50, "cut": 0.5}, {"scale": 50, "cut": 0.4}]}}}
→ error: ... scale 50 given twice
```

### 6.3. Change map

| File | What to do |
|---|---|
| `crates/core/src/styles.rs` | `ScaleStyle`, `ObjectStyle` fields, `check`, `pens`/`Default`, `ObjectWeights`, `Model::object_weights`; update tests/constructors |
| `crates/core/src/model.rs` | `FORMAT = 24`, docs/migrate; `Model::object_style` (type/clone) if needed; `Model::check` validates styles |
| `crates/core/src/pen.rs` | if needed, weight type `Weight` (`Pen`/`Mm`) and/or helpers; pen tables keep behavior |
| `crates/core/src/render.rs` (+ `render/*`) | `Drawing.scale_n`, weight channel `Pen`/`Mm`, `style_of`/`by_category` via `object_weights`, `Prim::Line` exact mm width, `weigh`/`width`, `crop`/`again`/`restyled`/`same_as` |
| `crates/core/src/pdf.rs` | `draw`: exact `width_mm` → `Stroke.width` with `Place`/`PT`; tests |
| `crates/core/src/export/formats/document.rs`, `export/mod.rs`, `formats/mod.rs`, `formats/line.rs`, `formats/picture.rs` | preserve/pass `width_mm`/`Place`, `restyled`/hairlines, verify SVG/PNG/DXF |
| `crates/core/src/standards.rs`, `standards/ua.rs` | `ObjectStyle` constructors, standard checks/diffs, `custom_standard` |
| `crates/core/src/commands.rs` | `object_styles` new fields/merging/`null`/reply/doc; tests |
| `crates/ui-egui/src/objectstyles.rs` | scale selector, mm fields, writing `projection_mm`/`cut_mm`/`by_scale`, clearing |
| `crates/ui-egui/src/standards.rs`, `lineweights.rs` | compatibility with new fields/strings, translations |
| `crates/core/src/tests.rs` and other hard `FORMAT` checks | `23` → `24` |
| `translations/ui/*.po` | new UI strings via `cargo i18n update` (user/CI) |
| `docs/areas/views-and-graphics.md` (and if needed `pen-and-lineweights`, `ROADMAP.md`) | documentation |

## 7. Behavior (acceptance cases)

| # | Action | Expected |
|---|---|---|
| 1 | `object_styles {"categories": {"wall": {"cut_mm": 0.5}}}`; plan/section 1 : 100 | Cut walls draw a 0.5 mm line on paper; `object_styles` shows `cut_mm: 0.5`, `projection`/`cut` pens are kept; PDF prints 0.5 mm (0.5 mm × page scale) |
| 2 | Same style, view 1 : 50, `by_scale: [{"scale": 50, "cut": 0.75}]` | At 1 : 50 — 0.75 mm; at 1 : 200 (nearest row to 200? — nearest row by `ln`; if only scale 50 rows exist, it applies) — by the nearest-row rule; with multiple rows — nearest scale, on a tie the finer one |
| 3 | `projection_mm: 0.13` + `cut` remains pen 10 | Visible lines of the category 0.13 mm; cut lines — by the Line Weights table for pen 10 at the view scale |
| 4 | Old project/standard with pens only | Thicknesses and PDF unchanged (pixels/mm match previous within f32 tolerance; regression tests green) |
| 5 | `object_styles` with `cut_mm: null` after `cut_mm: 0.5` | `cut_mm` cleared, the pen/default line applies again; `own`/inheritance as when matching the default |
| 6 | `by_scale` with a duplicate scale / value 0 / 25 / a row without fields | Clear error, model unchanged; `null` in a row clears that field |
| 7 | PDF of an A3 sheet with a 1 : 100 view: a 0.35 mm line | PDF stroke thickness = 0.35 mm × page placement scale (100% → `0.992126` pt), tolerance 1e-4 mm; with `Scale::Fit` on A4 — proportionally reduced; the `hairlines` option still gives thin lines |
| 8 | `Scale::Fit`/tiles/different page formats | Line thickness scales with the drawing and does not fall back to a pen/pixel |
| 9 | A 1 : 50 view on a sheet with a 1 : 100 viewport (its own scale) | The weight is taken at the viewport scale (1 : 100), like `weights` now; when at the view's scale — by the view |
| 10 | Subcategory `dooropening`/`component`/family category | Inherits the parent/`component` style with new fields; own mm override |
| 11 | Built-in standard (ISO/NBR/UA) | `object_styles`/`line_weights` under it are read-only for owned categories, as before; `custom_standard from_project` copies the new fields too |
| 12 | Save/open | A `FORMAT 24` file stores the new fields and reads; a 23 file is read; the old build on 24 gets “saved by a newer BIMCraft” |
| 13 | Object Styles UI | Scale selection switches the displayed mm; entering mm saves via the command; “All scales” writes the base; clearing returns to pen/default; a locked standard is read-only |

## 8. Examples (reference for tests)

```text
Units: house in mm, plan 1 : 100, A3 sheet, sheet scale 1 : 100, PDF 100%.
object_styles {"categories": {"wall": {"cut_mm": 0.35}}}
Plan Drawing: the wall line has width = 0.35 * DENSITY * paper, width_mm = 0.35.
PDF page: stroke width in pt = 0.35 * 72 / 25.4 = 0.99212598 pt (±1e-4 mm).
With Scale::Fit on A4 (e.g. 0.7): width = 0.35 * 0.7 * 72/25.4 pt.
```

## 9. Test plan

Tests are not run in this task; implementation writes them and CI/the user runs them.

### 9.1. Core (`cargo test -p bimcraft-core`)

1. `styles.rs` — `object_style_mm_and_by_scale_resolve_per_view_scale`: base `projection_mm`/`cut_mm`; nearest
   `by_scale` row (test tie -> finer scale); a row with only projection → cut from the base; a mix of mm + pen;
   subcategory/`component` inheritance; `object_weights` matches `line_weights.at(n).mm(pen,false)` for old styles.
2. `styles.rs` — `object_styles` command: accepting `projection_mm`/`cut_mm`/`by_scale`, `null` clearing, replacing
   `by_scale`, sorting, errors (range, duplicate, empty row, non-number), `own`/removal when matching `inherited`,
   undo/redo, save/load (`to_json`/`Model::read`), `FORMAT == 24`, a 23 file is read.
3. `styles.rs`/`render.rs` — `direct_mm_object_style_draws_its_width_in_plan_section_at_scale`: `widest`/width of
   `Prim::Line` (and `width_mm`) for a wall/floor at 1 : 50/100/200 with `by_scale`; an old pen style gives the same
   previous numbers; the `graphics {"weight": pen}` override has priority; annotations are unchanged.
4. `styles.rs`/`standards.rs` — standards: built-in ISO/NBR/UA are valid after the new fields; `custom_standard`
   `from_project`, edit, export/import roundtrip with mm/by_scale; a locked standard rejects mm changes.
5. `pdf.rs`/`document.rs` — `pdf_line_width_mm_is_exact`: a unit test for mm→pt conversion (`mm * PT` with `Place`)
   and an integration PDF test of a sheet/view with `cut_mm: 0.35` (PDF thickness = 0.9921 pt ±1e-4 mm; with
   `Scale::Fit` — ×scale; tiles/pages; `hairlines` — 0). If the PDF stream is compressed — test via a helper/decoder/
   `Drawing` structure.
6. Regression SVG/PNG/DXF: SVG/PNG get the correct width; DXF does not crash and uses the previous weight.
7. `tests.rs` — `FORMAT == 24`, rejection of a `FORMAT + 1` file as newer mentioning “reads up to 24”.

### 9.2. UI egui (`cargo test -p bimcraft-ui-egui`)

1. `objectstyles.rs`/`tests/objectstyles.rs` (create/extend): open Object Styles, select a scale, enter
   `wall cut_mm = 0.5`, OK/Apply → `object_styles` command with `cut_mm`, model/history updated; switching the scale
   shows the resolved mm; clearing the field/“All scales” returns the pen; Cancel does not change the project.
2. Locked standard: fields disabled, Duplicate button as now.
3. `standards.rs` UI (if it edits object styles/text/line weights in a standard) — preserves the new fields without
   loss; new strings `cargo i18n check`.
4. Regression of Line Weights/Visibility Graphics dialogs: pens still edit/apply.

### 9.3. Checks

`cargo fmt --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui` (without
`--all-targets`), `cargo i18n check`; full tests run on CI. Visual check: Sample House, Object Styles wall cut
0.35/projection 0.13 at 1 : 50 and 1 : 100, A3 sheet, PDF export — thicknesses differ as specified, 100% printing
gives the specified mm (check with a ruler in a PDF viewer/utility).

## 10. Risks and open questions

| Risk / question | Resolution in the SPEC |
|---|---|
| `ObjectStyle` is no longer `Copy` — many copy sites | Mechanical fix via the compiler (`clone()`/references), tests updated; command/JSON API unchanged |
| Precision via `f32` drawing pixels | Introduce exact `width_mm` (f64/f32) in `Prim::Line` or a parallel array; PDF takes mm directly; test tolerance ≤1e-3 mm/1e-4 mm by formula `mm*PT` |
| Different scales: a 1 : 50 view on a 1 : 100 sheet / a viewport with its own scale | The weight is taken at the scale of whoever draws (`n` of the view or `vp.scale`), like `line_weights().at(n)` now; `Drawing.scale_n` is filled on every path |
| Nearest scale `by_scale` vs `line_weights` | The same rule (`ln(scale/n).abs()`, tie — smaller scale), document/test; `by_scale` rows need not match `LineWeights` columns |
| Old tests expect the exact `object_styles` JSON reply without new keys | Update expectations (add `projection_mm: null, cut_mm: null, by_scale: []`), tests are part of the PR; external clients get additive fields |
| `graphics` override `weight` is a pen, not mm | Out of scope (non-goals); an override pen resolves through `LineWeights` to mm, direct mm cannot be overridden in mm in an override — a separate task if desired |
| Built-in standards/`standards/ua.rs` create `ObjectStyle` | Update constructors `..Default::default()`/`ObjectStyle::pens`; UA uses `Pen::nearest` — keep as is (or move UA to mm if desired, not required) |
| PDF library krilla rounds the width/stores f32 | Verify actual accuracy with a test (`±1e-4 mm`); if krilla limits it, record the minimum achievable accuracy and do not quantize on our side |
| `FORMAT` 24 conflicts with SPEC-087/089 | Empty steps; when merged sequentially the version grows by 1, `tests.rs` is updated; no migration needed |
| `cargo i18n update` is forbidden by the `cargo build/run` rule | The user/CI runs it; `cargo i18n check` is the gate |

## 11. Acceptance criteria

- [ ] `ObjectStyle` stores `projection_mm`, `cut_mm`, `by_scale`; `ObjectStyle::check` validates mm 0.01…20 and
      scales/uniqueness of `by_scale`; `Model::object_weights(category, scale_n)` resolves the weight by
      `by_scale` → mm base → pen via `LineWeights`; subcategory/`component` inheritance works.
- [ ] The `object_styles` command accepts/returns the new fields, supports `null` clearing, legacy pens and read-only
      standards; reply/documentation updated; undo/redo/save work.
- [ ] Rendering uses direct mm at the view/viewport scale without quantizing to a pen; `Prim::Line` carries the exact
      paper width; old pen styles produce previous results.
- [ ] PDF prints mm widths exactly: final thickness = `mm × page_scale × 72/25.4` pt (tolerance ≤1e-3 mm), including
      `Scale::Fit`/tiles; `hairlines` works; old pens/annotations did not get worse; PNG/SVG/DXF are not broken.
- [ ] Standards (`ISO/NBR/UA`, `custom_standard`, export/import) serialize/validate the new fields; `FORMAT = 24`
      with an empty migration; old files are read.
- [ ] The Object Styles UI lets you select a scale and set/clear mm for projection/cut; changes are applied by one
      command; strings are translated/checked with `cargo i18n check`.
- [ ] `commands.rs`, `docs/areas/views-and-graphics.md` (and if needed `pen-and-lineweights.md`, `ROADMAP.md`) are
      updated.
- [ ] Tests §9 are added; `cargo fmt --check`, `cargo check`, `cargo clippy` (without `--all-targets`) are green; full
      tests run on CI (not run locally per project rules).

## 12. Definition of Done

- [ ] Stages A–D (§5) are implemented: model/format/standards, renderer, PDF/export, commands/UI, documentation.
- [ ] Tests §9 are added and pass on CI; existing tests of styles/render/sheets/PDF/standards/UI are updated and green.
- [ ] Manual check on Sample House: Object Styles → wall cut 0.35 mm, projection 0.13 mm at 1 : 100; create
      `by_scale` 1 : 50 cut 0.5 mm; plan/section/sheet show the difference; PDF A3 export — thicknesses match mm
      (check in a PDF viewer/utility and 100% printing); `line_weights`/pens of old projects work as before;
      save/reopen keeps mm; switching to a built-in standard is read-only as before.
- [ ] `cargo i18n check` is clean (if strings were added — templates updated by the user/CI).
