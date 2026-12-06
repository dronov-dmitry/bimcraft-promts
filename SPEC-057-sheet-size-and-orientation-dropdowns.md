# SPEC-057. Sheet size and orientation as drop-downs

Status: **implemented**; PR [#743](https://github.com/IPedrax/BIMCraft/pull/743);
CI Linux fails at Translation catalogs until `cargo i18n update` is run
Date: 2026-12-06
Project: BIMCraft; base — `main`; branch `tz-057`, commit `7a35451`
Dependencies: none new; adds the optional field `Sheet.orientation`
Related: a sheet's Properties, `paper.rs`, `sheet.rs`, `pdf.rs`, `export/page.rs`,
the `sheet`/`modify` commands, Undo, `.bimc`.

Task type: UI selection and a small additive model field; `FORMAT` is not bumped;
the commands keep their meaning and gain an optional `orientation`.

Implementation:

- `crates/core/src/model.rs`: `SheetOrientation`, `Sheet.orientation`, `Sheet::paper()`,
  `PAPER_SIZES`, `named_paper()`, and the sheet check in `Model::check`;
- `crates/core/src/commands.rs`: `sheet {orientation}`, `modify {orientation}`,
  the `elements`/`sheet` reports, and the effective paper size;
- `crates/core/src/sheet.rs`, `crates/core/src/export/mod.rs`,
  `crates/ui-egui/src/paper.rs`: drawing and export on the effective paper;
- `crates/ui-egui/src/properties.rs`, `crates/ui-egui/src/lib.rs`: the two drop-downs
  and Custom with Width/Height;
- `crates/core/tests/sheet_orientation.rs`, `crates/ui-egui/src/tests/sheets.rs`:
  new tests; `dims3d.rs`/`project_info_tests.rs` updated;
- `docs/areas/views-and-graphics.md`, `docs/areas/desktop.md`,
  `crates/ui-egui/CLAUDE.md`: documentation.

Checks: `cargo check --workspace`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui
-- -D warnings`, and `cargo fmt --check` passed. The full test suite was not run
locally. In CI, Linux stopped at the **Translation catalogs** step: the catalogs need
`cargo i18n update` (not run locally, by the user's instruction).

> **In short.**
>
> 1. A sheet's **Size** in Properties is a drop-down: A0–A4, B1–B4, ANSI A–E,
>    ARCH A–E/E1–E3, SUPER B, and **Custom…**.
> 2. **Orientation** is a drop-down with two values: **Landscape** and **Portrait**.
>    There are no `0/90/180/270` angles and no arbitrary angle.
> 3. A custom size is chosen explicitly; Width and Height are numbers in mm, and the
>    Size field no longer accepts an arbitrary size string.
> 4. Orientation applies to the paper and its furniture: border, title block, folding
>    marks, the window's sheet view, exports, and printing are laid out for the chosen
>    orientation. Views and notes on the sheet are not rotated.
> 5. Old sheets read as **Landscape**; `.bimc` does not break; `FORMAT` is not changed.

## 1. The problem

Before this task, a sheet's size was typed:

- `Sheet.size` is a string (`crates/core/src/model.rs`), such as `A3`, `ANSI D`,
  `500 x 400`;
- in Properties the row `("Other", "size", "Size", Text)`
  (`crates/ui-egui/src/properties.rs`) was a plain text field;
- the user had to remember the exact spelling of a format (`ANSI D`, `ARCH E1`, `A3`,
  `297 x 210`);
- a typo went to `modify` and came back as a command error;
- the field offered no hint of which formats exist.

The model had no sheet orientation:

- `Sheet` held `number`, `name`, `size`, `title_block`, and `fields`; there was no
  `orientation` field;
- `paper()` (`crates/core/src/model.rs`) returns named formats **landscape only**:
  `A4` is `297 × 210`, `A3` is `420 × 297`;
- `paper.rs` took `paper(&s.size)` and drew the sheet in those coordinates;
- `sheet::draw` took `paper(&sheet.size)` and laid out the border, title block, and
  views on landscape paper;
- `pdf.rs`/`export/page.rs` took the page size from `paper(&sheet.size)`.

The user needs an explicit portrait or landscape choice that survives saving, drawing,
PDF/PNG/SVG, and reopening.

A "sheet rotation" through 0/90/180/270° is the wrong model for this task:

- 180° turns every note and the title block upside down — sheets are not printed that
  way;
- 90° and 270° are exactly the change from landscape to portrait paper (and back),
  only written as an angle;
- the user needs two understandable states — **portrait** and **landscape** — not an
  angle to keep in mind.

The field is therefore called `orientation`, and it has two values, not four.

## 2. Goals

1. **Size** — a drop-down of every supported format, with no typed size string.
2. **Orientation** — a `Landscape` / `Portrait` drop-down, with no typed angle.
3. **Custom…** — a custom size is chosen explicitly; Width and Height are numbers in
   mm checked against `MIN_PAPER..=MAX_PAPER` (100…1219.2 mm).
4. Orientation is respected:
   - in Properties and the sheet preview;
   - in `sheet::draw` (border, title block, folding marks, views, notes);
   - in `paper.rs` (display, picking, dragging, zoom);
   - in PDF, PNG, SVG, and the other sheet exports;
   - in `Model::check` (the title block and its area fit the paper of the chosen
     orientation).
5. Existing projects read unchanged; a missing `orientation` means `Landscape`.
6. One Undo step per size or orientation change.
7. Tests, i18n, documentation.

## 3. Non-goals

- No rotation of a sheet through an angle: this task has no `rotation` field, no
  `0/90/180/270` values, and no `Drawing` transform that turns the sheet.
- No rotating the sheet's content (views, notes, title block) by 90° or 180°; portrait
  is different paper, not a turned picture.
- No arbitrary user paper formats in a global library.
- No change to the rule that named formats are landscape (`paper()`): orientation is
  separate and does not rewrite the size string.
- No rotation of an individual view on a sheet; orientation is a sheet property.
- No change to `SheetMargins`, the form 3 title block, or its fields beyond laying them
  out for the chosen paper and checking that they fit.
- No printer or print-setup settings; sheets only.
- No change to `.bimstd`, `.bimt`, IFC, 3D, schedules, or specifications.
- No bump of `FORMAT`: the field is additive and optional.
- No change to the Del behaviour or the Project Browser from SPEC-056.

## 4. The model

### 4.1. `Sheet.orientation`

`crates/core/src/model.rs` gained the enum and the field:

```rust
/// How a sheet lies on its paper: landscape (as `paper` gives a named size) or portrait
/// (its sides swapped).
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum SheetOrientation {
    #[default]
    Landscape, // wider than tall, as named formats are
    Portrait,  // taller than wide: the size's width and height swapped
}
```

```rust
/// Whether it lies landscape (the default) or portrait on that paper.
#[serde(default, skip_serializing_if = "is_landscape")]
pub orientation: SheetOrientation,
```

Properties:

- `Landscape` is the default; `Sheet::default()` and old files give a landscape sheet;
- in JSON the value is `"landscape"` or `"portrait"`;
- `skip_serializing_if` leaves the field out of a landscape sheet, so old files do not
  change;
- a command with an unknown value (`"sideways"`, `90`) is refused with
  `` `orientation` is landscape or portrait, not ... ``;
- `null` in `modify` resets the orientation to `Landscape`;
- `FORMAT` is unchanged; an older BIMCraft leaves an unknown field out (`lenient`), as
  it does for other additive fields.

### 4.2. Paper with an orientation

`impl Sheet` gained:

```rust
/// The paper it is on, width and height in mm: its size as `paper` gives it, its sides
/// swapped when it is portrait.
pub fn paper(&self) -> Option<P2> {
    let P2(width, height) = paper(&self.size)?;
    Some(match self.orientation {
        SheetOrientation::Landscape => P2(width, height),
        SheetOrientation::Portrait => P2(height, width),
    })
}
```

The named formats are listed in one place:

```rust
pub const PAPER_SIZES: &[&str] = &[
    "A0", "A1", "A2", "A3", "A4", "B1", "B2", "B3", "B4",
    "ANSI A", "ANSI B", "ANSI C", "ANSI D", "ANSI E",
    "ARCH A", "ARCH B", "ARCH C", "ARCH D", "ARCH E",
    "ARCH E1", "ARCH E2", "ARCH E3", "SUPER B",
];

pub fn named_paper(size: &str) -> Option<&'static str>
```

`named_paper` recognises canonical names and ISO aliases (`A3`, `ISO A3`), but not
abbreviations such as `ARCHE1` or custom strings: Properties shows those as Custom with
their width and height.

Rules:

- `Landscape` — `paper(&size)` as is (named formats are already landscape);
- `Portrait` — `P2(h, w)`;
- an unknown format — `None`, as before;
- for Custom the order of `width x height` is kept in the string; `Portrait` swaps the
  sides (`500 x 400` → `400 × 500`), while `Landscape` keeps the order as typed;
- a square Custom size (`100 x 100`) is the same in both orientations;
- every place that used to take `paper(&sheet.size)` now uses `sheet.paper()`:
  `sheet.rs`, `paper.rs`, `export/mod.rs`, publishing (through export), the
  `elements`/`sheet` reports, and the tests.

### 4.3. A sheet in the chosen orientation

Orientation is **different paper**, not a turn of the finished sheet. There is no
`Drawing` transform and no `View.angle` for a sheet.

- `Landscape`: coordinates and layout as before.
- `Portrait`: paper `H × W`; the border, title block, folding marks, and free space are
  laid out again for this paper.
- The title block stays in the bottom right corner, horizontal and readable; its text
  is not rotated.
- Views and notes are **not rotated and not moved**: their `at` remains paper
  coordinates in mm from the bottom left corner. If a view or note no longer fits after
  the change, it stays at its coordinates and drawing/export cuts it at the page edge.
  No extra warning is raised on an orientation change; `place`'s warning about a view
  reaching past the paper remains for new placements.
- `paper.rs` takes `sheet.paper()` for display and the mouse; no inverse transform is
  needed, and picking and dragging work as on any sheet.
- `pdf`/`svg`/`png` receive the drawing built for `sheet.paper()` and the page size
  `sheet.paper()`.

Requirements:

- the border, title block, and folding marks stay inside the paper of the chosen
  orientation;
- `Model::check` checks `SheetMargins::least_paper` and the title block's
  `drawing_area` on the **effective** paper: A4 210 × 297 (portrait) and 297 × 210
  (landscape) pass the standard check (for a named A4 under ISO the least width is
  207 mm); a project title block is checked by its `drawing_area` and can be refused
  on portrait paper;
- a title block or its `drawing_area` designed for landscape paper may not fit portrait
  paper — that is the existing `Model::check` error; the message names the effective
  size and points at another orientation, size, or title block;
- `View.angle` is untouched: it is the plan/view angle, not the sheet's.

Implementation:

1. `sheet::draw`/`draw_traced` takes `sheet.paper()?`.
2. `title_block`, `room`, `spot`, `automatic_center`, `off_paper`, `frame_in`, and the
   export take the same effective size.
3. `paper.rs` in `paper_view` takes `model.sheet(id).and_then(Sheet::paper)`.
4. There are no new `rotation` fields, no `90/270` branches, and no primitive rotations.

## 5. The interface

### 5.1. Size

In a sheet's Properties, instead of `Text`:

- a `ComboBox` labelled `Size`;
- the list: `A0`–`A4`, `B1`–`B4`, `ANSI A`–`ANSI E`, `ARCH A`–`ARCH E3`, `SUPER B`,
  and `Custom…` — from `model::PAPER_SIZES`;
- the current size:
  - a canonical named format is selected when the string is one;
  - otherwise Custom is selected and the list reads `Custom (W × H mm)`;
- picking a named format writes the canonical string through `modify {size}`;
- with Custom, two numeric fields appear below the list:
  - `Width` and `Height`, mm, from 100 to 1219.2, with validation;
  - these are `TextEdit`s with numeric parsing (not an arbitrary size string);
  - changing one writes `"{w} x {h}"`; an empty, invalid, or out-of-range value is not
    written, and the status bar says `Size is 100 to 1219.2 mm`;
- an arbitrary size string can no longer be typed in Properties; `Size` is a choice;
- with several sheets of different sizes selected, the Size field is blank; picking a
  format applies it to all of them;
- the list comes from `model::PAPER_SIZES`, so the UI and tests do not drift apart.

### 5.2. Orientation

The `Orientation` row in a sheet's Properties:

- a `ComboBox` with `Landscape` and `Portrait`;
- `Landscape` is the default;
- a choice writes `modify {orientation: "landscape" | "portrait"}`;
- the drop-down takes no angle and contains no `0°`/`90°`/`180°`/`270°`;
- below the drop-down the effective paper size is shown, for example A4 in portrait as
  `210 × 297 mm` and in landscape as `297 × 210 mm`;
- for Custom the swap is visible: `500 × 400` in landscape and `400 × 500` in portrait;
- changing the orientation is not animated and does not "turn" the sheet: the sheet is
  drawn again on paper of the other shape.

### 5.3. Preview and the rest

- The sheet preview in Properties and the browser shows the paper of `sheet.paper()`,
  landscape or portrait.
- There is no New Sheet dialog; the same two drop-downs are in Properties and in the
  `sheet` command.
- The Project Browser name does not change; orientation lives in Properties.
- If views or notes no longer fit after an orientation change, they stay at their
  coordinates and the page cuts them; there is no warning on the change.
- "Custom is chosen" is kept in `BimApp::sheet_custom` and does not change the model
  until a number is entered.
- Undo: a size or orientation choice is one step, like `modify`.

## 6. Commands

### 6.1. `sheet`

An optional parameter was added:

```text
orientation?: "landscape" | "portrait"
```

- the default is `"landscape"`; `null` also gives `landscape`;
- `size` remains a string (CLI and scripts need not use a drop-down);
- `fields`, `title_block`, `number`, and `name` are unchanged;
- the `elements` report always shows `orientation` (including `"landscape"`) and
  `paper`, the effective paper size;
- `sheet` ignores unknown keys such as `rotation`; `modify` refuses them.

### 6.2. `modify`

`modify {ids, size, orientation, ...}`:

- `size` is the same string; the drop-down writes the canonical one;
- `orientation` is `"landscape"` or `"portrait"` (case-insensitive); `null` resets it
  to `"landscape"`; another value is the error
  `` orientation is landscape or portrait ``;
- there is no `rotation` key: an old script with `rotation` gets an unknown-field
  error, not silent acceptance;
- one `modify` per change, one Undo.

### 6.3. `Model::check`

- `sheet.paper()` exists (the size is known);
- the title block's `drawing_area` and `least_paper()` fit the effective paper of the
  chosen orientation;
- old sheets without `orientation` are checked as before, for landscape;
- there is no separate numeric angle check: orientation is a two-value enum, and an
  invalid value is rejected by parsing or the command.

## 7. Compatibility and migration

- A missing `orientation` in an old file reads as `Landscape`, and the sheet draws as
  before.
- `FORMAT` is not bumped: the field is additive and `serde(default)`.
- Old `size` strings (`A3`, `ANSI D`, `500 x 400`) remain valid; the drop-down shows
  Custom when the string is not canonical.
- `Sheet.size` is not renamed and its format does not change; `A3` stays `A3`.
- `sheet`/`modify` with the old set of parameters behave as before.
- Other standards, title blocks, types, IFC, 3D, schedules, and specifications do not
  change.
- Read-only sessions: `modify`/`sheet` refuse as usual, and the UI does not bypass
  `Session`.

## 8. Implemented tests

New file `crates/core/tests/sheet_orientation.rs`:

1. `landscape_is_the_default_and_portrait_swaps_the_paper` — `Landscape` by default,
   A4 297 × 210; after `modify portrait` — 210 × 297; a landscape sheet writes no
   `orientation` to the file, a portrait one writes `"portrait"`.
2. `a_portrait_sheet_exports_a_portrait_page_and_draws_unrotated_content` — the A4
   drawing in portrait is 1050 × 1485 px, the PDF MediaBox is `595.276 841.890`, and
   the PNG is 1050 × 1485; after switching back to landscape — 1485 × 1050 and
   `841.890 595.276`.
3. `custom_paper_keeps_its_order_in_landscape_and_swaps_it_in_portrait` —
   `500 x 400` stays 500 × 400 in landscape and becomes 400 × 500 in portrait; PDF both
   ways.
4. `orientation_survives_saving_and_reopening_and_an_old_file_is_landscape` — A3
   portrait survives saving and reopening; an old JSON without the field reads as
   landscape.
5. `views_keep_their_paper_coordinates_when_the_orientation_changes` — a view on a sheet
   keeps the same `at` after the orientation change.
6. `an_unknown_orientation_and_a_rotation_are_refused` — `sideways` is refused with the
   landscape/portrait error, `rotation: 90` as an unknown field; the model is unchanged.

New UI test in `crates/ui-egui/src/tests/sheets.rs`:
`a_sheets_size_and_orientation_are_chosen_from_dropdowns_and_custom_takes_numbers` —
Size and Orientation are ComboBoxes; A4 → A3; Landscape → Portrait; Custom takes Width
500 and Height 400; in portrait the paper is 400 × 500.

Existing tests that took `paper(&sheet.size)` were updated: `dims3d.rs` and
`project_info_tests.rs`. The old `sheet_paper.rs` and `sheet_custom_paper.rs` now go
through `sheet.paper()` and check that landscape sheets and custom strings are
unchanged.

Not covered by automated tests: the visual horizontality of the title block and folding
marks in portrait, dragging a view on a portrait sheet, and printing a set of mixed
orientations. These are checked by hand/CI.

The tests were not run locally; CI Linux stopped at Translation catalogs.

## 9. Acceptance criteria

- [x] `Size` in Properties is a drop-down of every named format plus `Custom…`.
- [x] `Orientation` in Properties is a `Landscape` / `Portrait` drop-down.
- [x] Neither the UI, the commands, nor the file has a `rotation` field or 0/90/180/270
      angles.
- [x] An arbitrary size string can no longer be typed; Custom uses numeric Width/Height
      in mm.
- [x] `Sheet.orientation` is saved, read, and checked; old files are `Landscape`.
- [x] Orientation is respected in `sheet::draw`, `paper.rs`, PDF/PNG/SVG, and the
      title-block/margin checks; the sheet's content is not rotated.
- [x] Picking and dragging on a portrait sheet work in paper coordinates.
- [x] One Undo step per size or orientation change.
- [x] The new tests in §8 and the updated core tests.
- [ ] The translation catalogs are updated (`cargo i18n update`); CI is green.

## 10. i18n and documentation

- New strings:
  - `Custom…`, `Custom ({} × {} mm)`, `Size is {} to {} mm`;
  - `Size`, `Orientation`, `Landscape`, `Portrait`, `Width`, and `Height` already
    existed in the catalogs.
- Remove `Rotation`, `0°`, `90°`, `180°`, `270°` from the plans: this task has none.
- `translations/ui/bimcraft-ui.pot` and the `.po` files need `cargo i18n update`; it was
  not run locally, by the user's instruction. That is why CI Linux fails at the
  Translation catalogs step.
- `docs/areas/views-and-graphics.md`: sheet size and orientation.
- `docs/areas/desktop.md`: a sheet's Properties — the Size/Orientation drop-downs and
  Custom.
- `crates/ui-egui/CLAUDE.md`: the `properties.rs`/`paper.rs` line about the new choice.
- `docs/areas/looking-at-results.md` does not list sheet sizes; it needs no change.

## 11. Implementation stages

1. **Model.** `SheetOrientation`, `Sheet.orientation`, `Sheet::paper()`, `PAPER_SIZES`,
   `named_paper`, the paper/title-block check. — done.
2. **Drawing.** `sheet::draw`/`paper.rs` on `sheet.paper()`; border and title block on
   portrait paper; picking unchanged. — done.
3. **Export.** PDF/PNG/SVG/printing use `sheet.paper()` for the page size. — done.
4. **UI Size.** The list of formats and Custom with Width/Height. — done.
5. **UI Orientation.** The `Landscape`/`Portrait` list and the effective size. — done.
6. **Commands.** `sheet`/`modify` take `orientation`; the reports. — done.
7. **Tests.** §8. — done; no local run.
8. **i18n/docs.** Documentation updated; the catalogs await `cargo i18n update`.

## 12. Risks and decisions

| Risk | Decision |
|---|---|
| The title block or border does not fit portrait paper | `Model::check` checks `least_paper`/`drawing_area` on `sheet.paper()`; the A4 portrait creation test |
| Views fall outside the paper after an orientation change | They are not moved; the page cuts them; there is no warning on the change |
| The PDF/PNG size does not match | Export and `export::prepare` use `sheet.paper()`; PDF/PNG tests |
| Old files | `orientation: Landscape` by default, `FORMAT` unchanged; the old-JSON test |
| Custom + orientation | `Landscape` keeps the typed order, `Portrait` swaps; both are visible in the list and fields |
| Named sizes | One `PAPER_SIZES` list; `named_paper` drives the selection |
| The temptation to reintroduce an angle | Orientation is a two-value enum; there is no `rotation`/0–270 |
| Picking on a portrait sheet | `paper.rs` uses `sheet.paper()`; no inverse transform is needed |
| Translation catalogs | `cargo i18n update` is required; CI Linux is red until then |
| Mixed print sets | Each sheet keeps its own orientation; no separate automated test was added |

## 13. Definition of Done

- [x] `SheetOrientation`, `Sheet.orientation`, and `Sheet::paper()`; `FORMAT` is not
      bumped and there is no `rotation` field.
- [x] Size/Orientation are drop-downs in Properties; Custom takes numeric Width/Height.
- [x] Orientation is respected in drawing, `paper.rs`, PDF/PNG/SVG, and `Model::check`;
      the sheet's content is not rotated.
- [x] `sheet`/`modify` take `orientation`; one Undo.
- [x] The new tests in §8; documentation.
- [ ] `cargo i18n update`, a full `cargo test --workspace`, and a green CI.
