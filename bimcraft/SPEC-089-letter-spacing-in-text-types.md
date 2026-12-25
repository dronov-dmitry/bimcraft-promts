# SPEC-089. Letter spacing (tracking) in text types

- **Number:** SPEC-089
- **Date:** 2026-12-15
- **Status:** draft, implementation required
- **Base:** `BIMCraft-085` (`FORMAT 23`)
- **Source:** Issue #809 (`davedacrack`, 2026-12-11), item 4: “Letter spacing (tracking) — text types have no
  letter-spacing setting, so spaced-out titles are not possible”
- **Related:** Issue #809 (other items — SPEC-086, SPEC-087, SPEC-088), `crates/core/src/text.rs`,
  `crates/core/src/titleblock.rs` (compatibility only), Text Type Properties UI
- **Task type:** a field in `TextType` + layout/rendering/export + UI; the file schema is extended with one optional
  field `letter_spacing` (mm on paper), `FORMAT` is bumped 23 → 24 (in this branch; when merged sequentially with
  SPEC-087/088 — the next free number, with an empty migration).

> **In brief.** Add a letter-spacing setting to the text type:
>
> 1. `TextType` (`crates/core/src/text.rs`) gets `letter_spacing: f64` — **mm on paper** added after every character
>    of a line except the last (default `0.0`, allowed from `-2.0` to `20.0` mm, including negative for tightening).
>    The field is saved in `.bimc` but omitted when 0 (`skip_serializing_if`); old files are read unchanged.
> 2. The `text::layout` layout (`Layout`, `Line`, `Placed`) builds character positions taking `letter_spacing` into
>    account: the next character's `x` = `x + advance + letter_spacing`; `Layout.width`/`Line.width`, wrapping/frame/
>    border, centering/anchor, caret/selection/click hit-testing, rendering (stroke font, TTF outlines), PNG/SVG/PDF/
>    DXF — all use this layout and get the spacing automatically.
> 3. The `text_type` command accepts `letter_spacing` (number, mm; default 0), returns it in `type`, and validates the
>    range and finiteness; `family` `text_types` and `custom_standard` `text_types` (they use the same `TextType`) get
>    the field automatically; `text_type` without `name` shows it in the types.
> 4. The Text Type Properties UI (`crates/ui-egui/src/notes.rs`) adds a **Letter Spacing** field (mm, range −2…20,
>    step 0.05/0.01, 2 decimals) to the Text group and passes it to the command; new translation strings go through
>    `msg!`/`t` and catalogs (`cargo i18n update` is run by the user/CI).
> 5. `FORMAT` 24 with an empty migration; a `TextType` without the field is read as 0, behavior of all existing texts
>    is unchanged; built-in standards/document types (`grids`, `dims`, `spots`, `section/elevation types`) do not
>    change their settings (they have their own types/fields; they convert to `TextType` with `letter_spacing: 0`).

## 0. General rules of work

1. Communication language is Russian; code, code comments, command names/JSON keys and core diagnostics are English;
   UI strings go through `t`/`tf`/`tc`/`msg!`/`ui_msg!`; translations — via `translations/`.
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** in this task without the user's direct request
   (`~/.config/opencode/rust-rules.md`). Allowed checks: `cargo fmt --check`, `cargo check`, `cargo clippy` (without
   `--all-targets`), `cargo i18n check`. CI runs the tests.
3. No new dependencies; no `unsafe`; the `text::layout`/`Layout` API is extended additively.
4. Repository documentation (`docs/`, `README.md`) is English; this SPEC is a personal document.
5. Atomic commits: core (`TextType`, `layout`, `FORMAT`, tests), commands/standards, UI/translations, documentation;
   every commit leaves the workspace buildable.

## 1. Actual state on `BIMCraft-085`

### 1.1. What exists today

| Layer | Where | Current state |
|---|---|---|
| Text type | `crates/core/src/text.rs` (`TextType`) | Fields: `font`, `size` (mm on paper, capital height), `bold`, `italic`, `underline`, `width_factor` (0.1…10, default 1), `color: [u8;3]`, `border`, `border_offset` (mm, 0…50), `border_pen: Pen`. `Default`: Arial, `size = 2.5`, `width_factor = 1`, `color = black`, `border_pen = FINE`. `check_who` validates the font, `size` (0…100), `width_factor` (0.1…10), `border_offset` (0…50). `types(language)` makes the starter types `2.5mm`, `3.5mm`, `5mm`. |
| Conversion to `TextType` | `crates/core/src/dims.rs::lettering`, `elevation_types.rs::lettering`, `grids.rs::text_type`, `spots.rs::lettering`, `titleblock.rs::typeset`, `standards/ua.rs::lettering` | Build `TextType { font, size, bold, italic, underline, width_factor, color, ..TextType::default() }` to draw their labels; these types have no tracking fields. |
| Layout | `crates/core/src/text.rs`: `Placed`, `Line`, `Layout`, `layout(t, text, styles)`, `Layout::{caret, line_of, index_at, boxes, frame, drawn}` | `layout` splits the text by `\n`; for each character: `advance = f64::from(shape.advance) * size * width_factor`; `Placed { index, text_range, shape, slant, ch, x, advance, style }`; `x` accumulates += `advance`; `Line { start, end, top, baseline, width: x, chars }`; `Layout { font, size, width_factor, lines, width, height }`. `width` — max of `Line.width`; `height` — last baseline + 0.3*size. |
| Text rendering | `crates/core/src/render.rs`: `note`/`lettering`/`lettering_fallback` (`crate::text::layout`, `Layout::drawn`) | `drawn()` uses `Placed.x` as the glyph's left edge, `advance` — for underlining (`c.x + c.advance`); fills/strokes/underlines are collected into `Prim::Fill`/`Prim::Line`/`Prim::Text`. Text is drawn as strokes (BIMCraft Lettering) or outlines (TTF) at the same `Placed.x`. |
| Editor/selection | `text::Layout::{caret, line_of, index_at, boxes, frame}`; `crates/ui-egui/src/editor/...` | Caret/selection/click read `Placed.x`/`advance`/`Line.width`; frame/border — `Layout::frame`; centering/anchor in rendering — `Layout.width`. |
| `text_type` command | `crates/core/src/commands.rs` (`text_type`) | Keys: `name`, `like`, `rename`, `delete`, `font`, `size`, `bold`, `italic`, `underline`, `width_factor`, `color`, `border`, `border_offset`, `border_pen`. `keys`/`only` list allowed fields; numbers are read with `num(c,p,key)`; `t.check(&name)`; reply `{"name": name, "type": t, "owned": bool}`; without `name` — a list of types/fonts/`drawn_with`/`owned`. |
| Families/standards | `family` (`text_types` of an annotation family), `standards.rs` (`StandardDefinition.text_types: BTreeMap<String, TextType>`, `custom_standard`), `titleblock` | Use `TextType` (serde), so the new field with `#[serde(default)]` is read/written automatically; validation — `TextType::check*`. `titleblock::Text` has its own `font,size,width_factor` and converts to `TextType` (default `letter_spacing = 0`). |
| UI | `crates/ui-egui/src/notes.rs` (`TextTypeDialog`, `params`, `text_type_window`), `editor/text_types.rs` | Type Properties dialog for text types (project and family document): Graphics group (Color, Border Line Weight, Show Border, Leader/Border Offset), Text group (Text Font, Text Size, Bold, Italic, Underline, Width Factor). `params` builds JSON for `text_type`; the family path goes via `family_text_type`/Family `text_types`. |
| Format | `crates/core/src/model.rs` | `FORMAT = 23`; `Model.text_types: BTreeMap<String, TextType>`; `TextType` has `#[serde(deny_unknown_fields)]`. Hard check `assert_eq!(FORMAT, 23)` in `crates/core/src/tests.rs:7316`. |

### 1.2. What is missing

1. `TextType` has no letter-spacing field — a spaced-out title is not possible (manual space characters
   `"T I T L E"` are not the same).
2. `text::layout` does not add spacing between characters; width/frame/selection/rendering/PDF/SVG/DXF cannot take it
   into account.
3. The `text_type` command rejects an unknown key (`only`) — spacing cannot be set; the UI does not show the field.
4. A `TextType` with the new field in a file cannot be read by an old build (deny_unknown_fields) without bumping
   `FORMAT`.

## 2. Goals

1. **Type field.** `TextType.letter_spacing: f64` — mm on paper, default `0.0`, allowed `-2.0…=20.0` (finite). It
   does not depend on `size`/`width_factor` (it is an absolute addition to each character's advance on paper). Saved
   in `.bimc` only when non-zero (`skip_serializing_if = "is_zero"`), old files read as 0; `TextType::check_who`/`check`
   rejects a non-number/infinity/out-of-range value with a clear error naming the type.
2. **Layout.** `layout(t, text, styles)` for every line (between `\n`):
   - the first character's `x` = 0; a character's `advance` = `shape.advance * size * width_factor` (as now);
   - after a character, if it is **not the last character of the line**, the next `x = x + advance + letter_spacing`;
     after the last character of a line the spacing is **not added**;
   - `Line.width` = last character's `x` + last character's `advance` (empty line — 0);
   - `Layout.width` = max of `Line.width`; `height` unchanged;
   - `Layout` gets a `letter_spacing: f64` field (next to `width_factor`) so debugging/tests/editor see the value;
   - spacing applies after spaces/tabs too (like after any character except the last in the line);
   - negative `letter_spacing` is allowed (tightening letters), but `x` still accumulates by the formula; behavior
     is fixed by a test.
3. **All layout consumers take spacing into account automatically:**
   - rendering of notes/annotation families/title blocks/tables/headings, stroke and TTF fonts (`Layout::drawn` uses
     `Placed.x`; `Layout::frame`/border grows by `Layout.width`; alignment/centering/leader anchor — by
     `Layout.width`/`frame`);
   - editor: caret (`caret`), line (`line_of`), click position (`index_at`), selection (`boxes`), frame (`frame`);
     a click in the gap between letters is interpreted by the existing rule `x < c.x + c.advance/2` (the gap does not
     widen a letter's hit zone; document/cover with a test);
   - export PNG/SVG/PDF/DXF: all receive the same primitives/layout (PDF draws strokes/outlines via
     `lettering_fallback`/`Prim::Text` with `Placed.x`), no extra transformations are needed; verify with tests that
     coordinates/image width and PDF change with spacing.
4. **`text_type` command.** Accepts `letter_spacing` (number in mm; if absent — does not change, default 0 for a new
   type; `null`? — not required, reset by value `0`; optionally accept `null` as 0 — see §4.3); `keys`/`only`, doc
   string, validation `t.check(&name)`; reply `type` contains the field when non-zero (serde `skip_serializing_if`)
   or always? — see §4.3 (recommendation: like `width_factor`/`border_offset` use `skip_serializing_if` for defaults?
   `width_factor` has `skip_serializing_if = "is_one"`; so for 0 the field is omitted — fix it in tests; when
   `letter_spacing: 0` the reply may omit the key; for clarity the command reply may return the full `type` — decide
   during implementation, but file JSON uses skip).
5. **Families/standards/templates.** `family text_types`, `custom_standard text_types`, `StandardDefinition.check`
   (validation via `TextType::check`), `from_project`/`like`/`differs`/export/import — preserve/validate
   `letter_spacing`; `TextType::default`/starter `2.5mm/3.5mm/5mm` have 0; conversions of `grids/dims/spots/section/
   elevation/titleblock` give 0 (their own types are not extended — non-goals).
6. **UI.** Text Type Properties → Text: a **Letter Spacing** field (DragValue, `-2.0..=20.0`, `speed(0.05)`,
   `max_decimals(2)`, `suffix(" mm")`), with a hint below/in tooltip that it is an addition between letters; `params()`
   includes `letter_spacing`; works for project and family types; a locked standard — the field is disabled like the
   others. Strings go through `t`/`msg!`; translations — via catalogs (`cargo i18n update` user/CI).
7. **Compatibility and format.** `FORMAT` 24 with an empty migration; update `tests.rs` (hard `23` → `24` and any
   other checks); old projects/standards/families without the field are read with `letter_spacing = 0`; all existing
   texts render pixel-for-pixel as before (regression).
8. **Documentation and tests.** Update the `text_type` description in `commands.rs` and text documentation (find the
   relevant `docs/areas/*` — `views-and-graphics.md`/`annotations`/`text`, do not duplicate), tests §9.

## 3. Non-goals

- Do not add tracking to separate grid/level/dimension/spot/section/elevation/heading/title-block types
  (`GridType`, `DimensionType`, `SpotElevationType`, `SectionType`, `ElevationType`, `HeadingType`,
  `titleblock::Text`): they have their own `font/text_size/bold/...` fields; they convert to `TextType` with
  `letter_spacing: 0`. If desired — a separate task.
- Do not change `width_factor` or its meaning; do not scale `letter_spacing` by `size`/`width_factor` (it is mm on
  paper); do not introduce kerning/pairs, word spacing, `word_spacing`, `line_spacing` (line height stays
  `LINE_PITCH * size`).
- Do not change fonts, glyphs, the stroke font, `Shape::advance` metrics, the font/fallback system.
- Do not add rich-text `letter_spacing` attributes to `Format`/`Run` (whole text type only); do not change the note
  format.
- Do not rework the note editor/UI beyond adding one field; do not change tables/schedules (they use their own text
  types/layout — the field is picked up only where a `TextType` with a non-zero value is used; default 0).
- Do not change PDF rasterization/vector pipeline; tracking works through character layout, not PDF `Tc`/`Tw`
  operators (text is drawn as strokes/outlines).
- Do not change `titleblock::Text` and standard `TextType`s, except automatic serialization of the new field.

## 4. Key decisions

### 4.1. Model

```rust
// crates/core/src/text.rs
/// Range of a text type's letter spacing, mm on paper.
pub const LETTER_SPACING_RANGE: std::ops::RangeInclusive<f64> = -2.0..=20.0;

#[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct TextType {
    #[serde(default = "sans")] pub font: String,
    #[serde(default = "default_size")] pub size: f64,
    #[serde(default, skip_serializing_if = "std::ops::Not::not")] pub bold: bool,
    #[serde(default, skip_serializing_if = "std::ops::Not::not")] pub italic: bool,
    #[serde(default, skip_serializing_if = "std::ops::Not::not")] pub underline: bool,
    #[serde(default = "one", skip_serializing_if = "is_one")] pub width_factor: f64,
    /// Extra advance after every character but the last on a line, mm on paper.
    #[serde(default, skip_serializing_if = "is_zero")] pub letter_spacing: f64,
    #[serde(default)] pub color: [u8; 3],
    #[serde(default, skip_serializing_if = "std::ops::Not::not")] pub border: bool,
    #[serde(default = "default_offset")] pub border_offset: f64,
    #[serde(default = "default_pen")] pub border_pen: crate::pen::Pen,
}

fn is_zero(x: &f64) -> bool { *x == 0.0 }
```

- `Default for TextType`: add `letter_spacing: 0.0`.
- `TextType::check_who`:
  ```rust
  if !(self.letter_spacing.is_finite() && LETTER_SPACING_RANGE.contains(&self.letter_spacing)) {
      return Err(format!(
          "{who}: its letter spacing, {} mm, isn't from {} to {} mm",
          self.letter_spacing, LETTER_SPACING_RANGE.start(), LETTER_SPACING_RANGE.end()
      ));
  }
  ```
  (message in the style of the existing `width_factor`/`border_offset` checks; exact numbers −2 and 20).
- `TextType::types(_language)`/`default_types` — `TextType { size, ..Default::default() }`, `letter_spacing: 0` —
  starter types do not change.
- `titleblock::Text::typeset`, `dims/elevation_types/grids/spots/ua` — constructors with `..Default::default()` get
  0; the compiler checks all `TextType { … }` literals (add the field only where `..Default` is absent).
- `family text_types`/`StandardDefinition.text_types` — serde automatic; `StandardDefinition.check` already calls
  `TextType::check` (or add it if missing) — verify with tests.

### 4.2. Layout and all consumers

`crates/core/src/text.rs`:

- `Layout`:
  ```rust
  pub struct Layout {
      pub font: String,
      pub size: f64,
      pub width_factor: f64,
      pub letter_spacing: f64,
      pub lines: Vec<Line>,
      pub width: f64,
      pub height: f64,
  }
  ```
  Update all places where `Layout` is constructed/compared/pattern-matched (except `layout`), mostly tests.
- `layout(t, text, styles)`:
  ```rust
  let letter = t.letter_spacing;
  for (i, line) in text.split('\n').enumerate() {
      // ...
      let mut chars = Vec::new();
      let mut x = 0.0;
      let count = line.chars().count();
      for (n, (byte, ch)) in line.char_indices().enumerate() {
          // style, face, shape as now
          let advance = f64::from(shape.advance) * size * wf;
          chars.push(Placed { ..., x, advance, ... });
          x += advance;
          if n + 1 < count { x += letter; }
      }
      lines.push(Line { ..., width: x, chars });
  }
  Layout { font, size, width_factor: wf, letter_spacing: letter, lines, width, height }
  ```
  (for an empty line `count == 0`, `x == 0`, `width == 0`).
- `Placed.advance` remains the glyph width (without tracking) — this preserves the meaning of `advance` for caret/
  hit-testing/underline and minimizes edits:
  - `caret(index)` — `c.x` of the next character (the caret before a character sits after the added spacing —
    visually to the right of the gap; acceptable and uniform; fix with a test);
  - `index_at(x,y)` — the previous rule `x < c.x + c.advance/2`; a click in the gap before the next character selects
    the next character (verify with a test);
  - `boxes(from,to)` — uses `c.x`/`l.width` (the next character is already shifted by tracking; the selection
    includes gaps between selected letters, but not the trailing spacing after the last one);
  - `frame(by)` — `Layout.width` already includes spacing (border/frame grow);
  - `Layout::drawn()` — uses `c.x` for glyphs; underline `stretch` from `first.x` to `last.x + last.advance`
    (continuous under selected letters, including gaps between them; for a single letter — the glyph width). No other
    edits in `drawn()` are required.
- Rendering of notes/annotation/title blocks/tables/headings: `render.rs` (`note`, `lettering`, `lettering_fallback`,
  `frame_at`, `note_once`, `annotation_symbol`, `label_layout`, etc.) uses `text::layout`/`Layout.width` — verify
  there are no places computing text width manually/via `font::width` bypassing `Layout` for notes (e.g.
  `render.rs:8504` shoulder/leader, `render.rs:8954` wrap, `table.rs` — if they use `Layout`, all is well; if
  somewhere width is counted manually — update/cover with a test). `titleblock::Text::wrap` uses `self.typeset`
  (`TextType` with `letter_spacing: 0`) — not affected.
- `text_tests.rs`: update/add tests for `layout`/`Placed`/`width`/`caret`/`boxes`/`drawn`.

### 4.3. `text_type` command and file interaction

`crates/core/src/commands.rs::text_type`:

- Add `"letter_spacing"` to `keys`:
  ```rust
  let keys = ["font", "size", "bold", "italic", "underline", "width_factor",
              "letter_spacing", "color", "border", "border_offset", "border_pen"];
  ```
- Add to numeric field parsing:
  ```rust
  for (key, slot) in [("size", &mut t.size), ("width_factor", &mut t.width_factor),
                      ("letter_spacing", &mut t.letter_spacing),
                      ("border_offset", &mut t.border_offset)] { … }
  ```
  (or a separate `num` with a shared message; `null` is not required; if supporting `null` as reset to 0 is desired —
  add `absent`/`Value::Null` → 0.0 and describe it; recommendation: accept a number, absence — keep; for `null`
  return the standard `num` error, or treat it as 0 — fix with a test).
- `t.check(&name)` validates the range/finiteness; the error names the type `name`.
- Reply `{"name": name, "type": t, "owned": owned}` — `t` is serialized with `skip_serializing_if = "is_zero"`: with
  `letter_spacing == 0` the key may be absent in the JSON reply (like `width_factor` at 1.0? verify the actual
  behavior of `skip_serializing_if` in the reply; write tests accordingly; optionally return it always explicitly in
  the command reply, but in the file — skip; the main thing is that `text_type {name}`/`inspect` read the field via
  default 0). Fix in a test: `text_type {"name":"T","letter_spacing":1.2}` → `type.letter_spacing == 1.2` in JSON/
  structure; `text_type {"name":"T","letter_spacing":0}` → the field is absent in the file (or 0, if the
  implementation serializes otherwise — do not break existing `width_factor` tests).
- `text_type` without `name` lists `types` with the new field automatically (serde).
- `text_type` under a built-in standard: writes (including `letter_spacing`) are forbidden like other fields;
  `custom_standard` copies the field on `from_project`/`like`/diffs (`differs` compares the whole `TextType` —
  works automatically); `custom_standard_export/import` — JSON via serde.
- `family text_types` (`commands.rs`/`family`): serde `TextType` accepts/returns the field; verify that `family` with
  `text_types: {"Note": {"letter_spacing": 0.8}}` saves/validates/draws; range errors — from `TextType::check`
  (verify the family path calls `check`).
- `FORMAT` 24:
  - `model.rs`: doc comment next to `23` — paragraph `24: a text type may have letter spacing (letter_spacing,
  mm on paper); a file of 23 needs no step: without it a text type draws as it always did, and Model::migrate has
  no step for 24.`
  - `Model::migrate`: `// 23 to 24 (text letter spacing) has no step: a file of 23 holds none.`
  - `tests.rs:7316`: `assert_eq!(FORMAT, 23)` → `24` (and find other hard `23`/`reads up to 23` in tests/docs).
- `TextType` in `Model::new`/`new_in`/starter libraries: `Default` gives 0; existing projects are read with 0; saving
  a project with non-zero `letter_spacing` requires `FORMAT` 24 and the old build gets “saved by a newer BIMCraft”.

### 4.4. UI

`crates/ui-egui/src/notes.rs`:

- `TextTypeDialog::params(&self, name)` — add `"letter_spacing": t.letter_spacing`.
- In `text_type_window`, Text group, after `Width Factor`:
  ```rust
  tb.drag(
      t("Letter Spacing"),
      DragValue::new(&mut d.t.letter_spacing)
          .range(bimcraft_core::text::LETTER_SPACING_RANGE)
          .speed(0.05)
          .max_decimals(2)
          .suffix(" mm"),
  );
  ```
  (hint/tooltip: optionally `.on_hover_text(t("Extra space after each letter, mm on paper; negative tightens it."))`
  — new strings through `t(...)`, English msgid, translations in `translations/ui/*.po` via `cargo i18n update`).
- The dialog loads the type from `model.text_types`/family `text_types` — the field is picked up via `TextType`
  clone; OK/Apply send the `text_type`/family path command with the new field; Cancel/range errors — like other
  fields (disabled/error from the core).
- `crates/ui-egui/src/editor/text_types.rs` (creating a new type) uses `TextType { size, ..Default }` — 0
  automatically.
- `crates/ui-egui/src/standards.rs`: if the standard dialog shows/edits `TextType` (text types of a custom standard)
  — add the field/saving; if it only displays/copies — verify serde does not lose the field; the standards UI is not
  required to provide a new editor, but must not crash/overwrite the field.
- `translations/ui/bimcraft-ui.pot`/`*.po`: new strings (`Letter Spacing`, hint) — via `cargo i18n update`
  (user/CI), `cargo i18n check` clean; existing catalogs English fallback.

## 5. Implementation stages

### 5.1. Stage A. Core: `TextType`, `layout`, format

Files `crates/core/src/text.rs`, `crates/core/src/model.rs`, `crates/core/src/tests.rs` (+ find all `TextType`
literals):

1. Add `LETTER_SPACING_RANGE`, `letter_spacing`, `is_zero`, `Default`, `check_who`; update constructors/tests where
   `TextType` is created without `..Default`.
2. `Layout.letter_spacing`; `layout()` — add spacing between characters; update layout tests.
3. `FORMAT = 24`, docs/migrate, `tests.rs` hard checks.
4. `text_tests.rs` tests: layout/width/caret/boxes/drawn/negative spacing/empty lines/`Layout.width`/border/
   centering.

### 5.2. Stage B. Commands, family, standards, rendering

Files `crates/core/src/commands.rs`, `family`, `standards.rs`, `render.rs`:

1. `text_type`: `keys`, parsing `letter_spacing`, doc string, errors; tests of command/file/standard/family.
2. Verify `family text_types`/`custom_standard`/`custom_standard_export/import`/diff/check; update
   `standard_definition`/`standards.rs` if needed (validation of `TextType`).
3. Verify rendering of notes/annotation/title blocks/tables/headings/PDF/PNG/SVG/DXF uses `text::layout`; fix manual
   width calculations if found; add a rendering/export test with spacing.

### 5.3. Stage C. UI, translations, documentation

1. `notes.rs`: input field, `params`, hint; dialog tests (project and family type, apply/cancel, range errors).
2. `standards.rs` — compatibility of custom-standard text types.
3. New translation strings (`cargo i18n update` — user/CI), `cargo i18n check`.
4. Documentation: update the `text_type` description in `commands.rs`; find and update the `docs/areas/*` section
   about text/text types/annotations (if there is no separate file — `docs/areas/views-and-graphics.md` or the
   relevant `docs/areas`; do not create duplicate documentation); `ROADMAP.md` if needed.

## 6. Data model, commands, files

### 6.1. Data model

See §4.1 (`TextType.letter_spacing`, `LETTER_SPACING_RANGE`, `is_zero`) and §4.2 (`Layout.letter_spacing`).
`FORMAT` 23 → 24, empty migration. A `.bimc` with `letter_spacing: 0` does not contain the key (if the value is empty
— `skip_serializing_if`), old files are read with 0.

### 6.2. Commands (examples)

```json
text_type {"name": "Title 5mm", "like": "5mm", "letter_spacing": 1.2}
→ {"name": "Title 5mm", "type": {"font": "Arial", "size": 5.0, "letter_spacing": 1.2, …}, "owned": false}

text_type {"name": "Title 5mm"}
→ {"types": {"Title 5mm": {"font": "Arial", "size": 5.0, "letter_spacing": 1.2, …}, …}, …}

text_type {"name": "Tight", "size": 3.0, "letter_spacing": -0.4}
→ ok

text_type {"name": "Bad", "letter_spacing": 25}
→ error: text type `Bad`: its letter spacing, 25 mm, isn't from -2 to 20 mm

text_type {"name": "Bad", "letter_spacing": 0.5}
# then a text with this type:
text {"text": "ЗАГОЛОВОК", "at": [0, 0], "type": "Title 5mm"}
→ in the Drawing the line width is larger than without letter_spacing by 1.2 * (9 - 1) mm (for 9 characters without spaces)
```

### 6.3. Change map

| File | What to do |
|---|---|
| `crates/core/src/text.rs` | `LETTER_SPACING_RANGE`, `TextType.letter_spacing` + serde/default/check; `Layout.letter_spacing`; `layout()`; doc comments; tests |
| `crates/core/src/model.rs` | `FORMAT = 24`, docs/migrate; verify `Model::check`/`TextType::check` for `text_types` |
| `crates/core/src/tests.rs` (and other hard `FORMAT` checks) | `23` → `24`; save/format/old-file tests |
| `crates/core/src/commands.rs` | `text_type`: `letter_spacing` key, parsing, doc string; tests; `family`/`custom_standard` if needed |
| `crates/core/src/standards.rs`, `standards/ua.rs`, `family/*` | compatibility/validation of `TextType` with the new field (serde); `TextType` constructors if needed |
| `crates/core/src/render.rs` (+ `render/*`, `table.rs`, `titleblock.rs`) | verify `text::layout`/`Layout.width` usage; update manual width calculations; rendering/PDF/PNG/SVG tests |
| `crates/core/src/text_tests.rs` | layout/editor/rendering tests with tracking |
| `crates/ui-egui/src/notes.rs` | `Letter Spacing` field in Text Type Properties, `params()`; dialog tests |
| `crates/ui-egui/src/standards.rs` | saving/displaying the field in custom-standard text types (if applicable) |
| `crates/ui-egui/src/tests/*` (notes/text types) | UI tests §9.2 |
| `translations/ui/*.po` | new UI strings via `cargo i18n update` (user/CI) |
| `docs/areas/...` (text/annotations section) | field and behavior documentation; `commands.rs` docs |

## 7. Behavior (acceptance cases)

| # | Action | Expected |
|---|---|---|
| 1 | `text_type {"name":"T","letter_spacing":1.2}`; a text in type `T` | Every character of a line except the last is shifted right by +1.2 mm paper; line width/frame/border/centering/underline account for it; the last character has no trailing spacing |
| 2 | `letter_spacing: -0.3` | Letters are tightened by 0.3 mm; width/frame/selection/click are consistent; a negative value within −2…20 is accepted |
| 3 | `letter_spacing: 0` or the field absent in an old file | Layout/rendering identical to before (pixels/PDF/width unchanged) |
| 4 | `letter_spacing: 25` / `-3` / `NaN`/`inf` | Error naming the type and range; model unchanged |
| 5 | Multi-line text (`"A\nBC"`) | Spacing applies within each line; after the last character of each line it is not added; an empty line has width 0; `Layout.height`/line pitch unchanged |
| 6 | Space/tab in the middle of a line | Spacing is added after them too (like after any character except the last); after the last space of a line — not |
| 7 | Editor: caret/selection/click in the gap between letters | The caret before the next character is at its `x`; the selection covers gaps between selected letters; a click in the gap selects the next letter by the rule `x < c.x + c.advance/2`; tests |
| 8 | Rendering with the stroke font (BIMCraft Lettering) and TTF (Arial/Plex) | Both get the same `x` from `Layout`; PNG/SVG/PDF/DXF contain the same expanded spacing; no warnings/errors |
| 9 | Family annotation type/`custom_standard`/standard export-import | `letter_spacing` is saved/copied/validated; family text draws with spacing; `from_project`/diff see the difference |
| 10 | Text Type Properties UI (project and family) | The Letter Spacing field shows the value, edits via DragValue in −2…20 mm; OK/Apply sends `letter_spacing`; Cancel does not change; standard lock — disabled |
| 11 | Save/open | A `FORMAT 24` file saves a non-zero field; at 0 the key may be absent; an old 23 file is read with 0; the old build on 24 gets “saved by a newer BIMCraft” |
| 12 | Old width calculations/wrapping/tables/headings | Not affected (they use `TextType` without tracking = 0); regressions green |

## 8. Examples (reference for tests)

```text
Type T: Arial, size = 5 mm, width_factor = 1, letter_spacing = 1.0 mm; text "AB" (two characters).
layout.width == shape('A').advance * 5 + 1.0 + shape('B').advance * 5  (spacing after A, not after B).
For "A\nB": both lines are one glyph wide with no spacing.
For letter_spacing = 0: width == previous.
```

## 9. Test plan

Tests are not run in this task; implementation writes them and CI/the user runs them.

### 9.1. Core (`cargo test -p bimcraft-core`)

1. `text_tests.rs` — `letter_spacing_adds_advance_between_characters_only`: `layout` with BIMCraft Lettering/Arial,
   `letter_spacing = 0/1.2/-0.3`; check `Placed.x` of every character, `Line.width`, `Layout.width`, absence of
   trailing spacing on the last character; multi-line and empty lines; space/tab; `Layout.letter_spacing`.
2. `text_tests.rs` — `letter_spacing_affects_caret_boxes_frame_and_drawn`: `caret`, `index_at` (click in the gap),
   `boxes`, `frame(by)` (border/margins), `Layout::drawn()` — strokes/outlines shifted, underline continuous over the
   selected fragment; `letter_spacing = 0` gives previous results.
3. `text.rs` — `text_type_checks_letter_spacing_range`: `check` accepts −2/0/20, rejects −2.01/20.01/NaN/inf with a
   message naming the type; `TextType::default()` and starter `types()` have 0; serde roundtrip and absence of the
   key at 0; reading JSON without the field → 0.
4. `commands.rs`/`tests.rs` — `text_type_command_sets_letter_spacing_and_persists`:
   `text_type {"name":"T","letter_spacing":1.2}` → reply/model/`text_type` list; `0`/reset; range errors;
   `rename`/`like`/`delete`; `family` `text_types` with the field; `custom_standard` `from_project`/edit/export/
   import preserve the field; `FORMAT == 24`, an old file is read.
5. `render.rs`/`drawing_lettering` test — `note_rendered_with_letter_spacing_is_wider_and_keeps_last_glyph`: render a
   plan/sheet/PDF/PNG/SVG with a note/heading of a type with `letter_spacing`: primitive bounds/width/frame are
   larger than expected by `(len-1)*spacing` (at the view scale), the last character is not shifted relative to
   non-spacing; text is not clipped; PDF export does not fail / has no `notes`.
6. Regression: old tests `text_tests.rs`, `titleblock`, `dims`, `grids`, `spots`, `elevation_types`,
   `family_text_type_tests` pass without changing expectations (there `letter_spacing` is 0).

### 9.2. UI egui (`cargo test -p bimcraft-ui-egui`)

1. `notes.rs`/`tests` — `text_type_properties_sets_letter_spacing`: open Text Type Properties, change Letter
   Spacing, OK → `text_type` with the field, model updated, history; Cancel — unchanged; out-of-range value is
   blocked/errors.
2. Family document: the family text type dialog sends `letter_spacing` to `family` `text_types`; after OK the family
   type contains the value.
3. Locked standard: the field is disabled like the others; Duplicate works.
4. New UI strings are translated/checked with `cargo i18n check` (templates updated by the user/CI).

### 9.3. Checks

`cargo fmt --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui` (without
`--all-targets`), `cargo i18n check`; full tests run on CI. Visual check: Sample House, create type `Title 5mm` with
`letter_spacing: 1.5`, place a note/heading, open Properties/Ribbon/sheet/PDF — letters are spaced; negative spacing —
tightened; old notes unchanged.

## 10. Risks and open questions

| Risk / question | Resolution in the SPEC |
|---|---|
| Where spacing applies: after spaces/tabs and the last character | Formula §4.2: after every character except the last in the line, including spaces/tabs; no trailing spacing; tests |
| `Placed.advance` with or without tracking | Keep `advance` = glyph width; tracking only in the next character's `x`. This preserves hit-testing/caret/underline and does not break existing tests |
| Click in the gap between letters | Existing rule `x < c.x + c.advance/2` selects the next letter; fix with a test (if UX wants otherwise — separately) |
| Negative spacing and overlap/negative width | Range −2…20; `x` accumulates arithmetically; with very narrow glyphs visual overlap is possible — the user's choice; test at −0.3/the −2 boundary |
| Unit: mm on paper, not em/% | Simpler for drawings and consistent with `size`/`border_offset` (mm); UI/docs explicitly `mm`; default 0 keeps all old texts |
| Other Lettering types (grid/dim/spot/section/elevation/titleblock) do not get tracking | Non-goals: they have their own fields/types; they convert to `TextType` with 0. If needed later — add fields to their types separately |
| Places computing text width manually bypassing `Layout` | §4.2/§5.2: find and fix/cover with tests; `Layout.width` is the single source |
| `TextType` is not `Copy`/`PartialEq` — no new issues | `TextType` is already `Clone, PartialEq`, not `Copy`; the new f64 field is fine |
| `serde(skip_serializing_if)` may omit `letter_spacing` in the command reply at 0 | Write tests with the actual behavior; in the file 0 is not written; optionally return 0 explicitly in the command reply, but this is not required |
| `FORMAT` 24 conflicts with SPEC-087/088 | Empty steps; when merged sequentially the version grows by 1, `tests.rs` is updated; no migration needed |
| `cargo i18n update` is forbidden by the `cargo build/run` rule | The user/CI runs it; `cargo i18n check` is the gate |

## 11. Acceptance criteria

- [ ] `TextType.letter_spacing` (mm on paper, −2…20, default 0, serde default/skip) with validation and a clear
      error; `LETTER_SPACING_RANGE`; starter types/default — 0; old files are read with 0.
- [ ] `text::layout` adds `letter_spacing` between characters of a line (no trailing), `Line.width`/`Layout.width`/
      `Layout.letter_spacing` account for it; empty lines/spaces/tabs/negative value per §4.2.
- [ ] All layout consumers (caret/selection/click/frame/border/rendering with stroke and TTF/PNG/SVG/PDF/DXF) use
      the updated `Layout`; `letter_spacing = 0` — pixel-for-pixel as before.
- [ ] The `text_type` command accepts/returns `letter_spacing`, updates `keys`/doc/errors; `family` `text_types` and
      `custom_standard` `text_types` preserve/validate the field.
- [ ] The Text Type Properties UI contains **Letter Spacing** (mm, range/step) and sends the field to the command for
      project and family types; locked standard is read-only; translations `cargo i18n check` clean.
- [ ] `FORMAT = 24` with an empty migration and updated checks; an old 23 file is read; a 24 file is rejected by an
      old build as newer.
- [ ] `text_type` description in `commands.rs` and the text/annotations documentation are updated.
- [ ] Tests §9 are added; `cargo fmt --check`, `cargo check`, `cargo clippy` (without `--all-targets`) are green; full
      tests run on CI (not run locally per project rules).

## 12. Definition of Done

- [ ] Stages A–C (§5) are implemented: core/layout/format, commands/family/standards/rendering, UI/translations/
      documentation.
- [ ] Tests §9 are added and pass on CI; old tests of text/annotations/families/standards/PDF are not broken.
- [ ] Manual check on Sample House: Text Types → `5mm` create `Title` with `letter_spacing = 1.5`; place the note
      «ЗАГОЛОВОК» — letters are spaced, frame and centering account for it; negative spacing tightens; Properties/
      sheet/PDF/PNG/SVG look correct; old notes without tracking are unchanged; a family text type keeps tracking;
      save/reopen keeps the field; an old project opens.
- [ ] `cargo i18n check` is clean (if strings were added — templates updated by the user/CI).
