# SPEC-051. Heading types and annotation families for sections, elevations, levels, spot elevations and grids

Status: **published** — PR [#733](https://github.com/IPedrax/BIMCraft/pull/733) from branch
`tz-051.2` (fork `dronov-dmitry/BIMCraft`) into `IPedrax/BIMCraft:main`; CI is running.
Tests were not run locally by the project rule; verification is the customer's.
Date: 2026-12-01; edition 2 — 2026-12-05, after PR #703; edition 3 — 2026-12-05, following the
implementation, the UI/family fixes and the publication of PR #733.
Project: BIMCraft; base — `main` + PR #646 + PR #703; #600 is merged into branch 051.2.
Dependencies:

- **051.1 (mandatory base):** #646 (units and signs), #703 (`tz-039`: level and spot types, units,
  markers, the rectangular spot frame, lettering).
- **051.2 (families):** #600 (2D annotation families). Edition 3: #600 is merged into `tz-051.2`;
  translation conflicts were resolved in favour of this branch.
- **Coordination:** #693 (sheet reference on a section head), #649 (section depth/crop),
  #636/#645 (view duplication), #723 (section annotations and dimensions).
- **Standards:** SPEC-040 (user standards) and SPEC-054 (Ukrainian standard) may lock 051's types
  without changing their format.

Related: SPEC-039 (implemented in PR #703), SPEC-040, SPEC-054, SPEC-030.1, SPEC-039.

Task type: annotation format and view types; `.bimc` extends additively, `FORMAT` unchanged.

> **In short.** #703 already provides level and spot types, units, markers and the rectangular spot
> frame. 051 does not repeat that. 051 adds:
>
> 1. head types for **sections and elevations** (`SectionType`, `ElevationType`);
> 2. **numbering** `1—1` / `А—А`;
> 3. a shared **`Heading`** layer — a reference to a #600 2D family, offsets and a label template —
>    for sections, elevations, **levels** and spot elevations; on `LevelType` it is the same
>    reference to an `annotation` family as on a section or elevation. `Heading` also passes the
>    owner's values into the family's instance parameters (`bindings`), so a section's name or a
>    level's elevation is printed by the family's `Label`;
> 4. the finished head text (`heading_text`) in commands and `elements`;
> 5. UI dialogs and the Type Selector;
> 6. **a family as a marker/symbol**: separate families for a section's start and end
>    (`start_family`/`end_family`), for an elevation (`marker: annotation_family`), and
>    **`Symbol: Annotation Family`** on Spot Elevation and Level and **`GridSymbol::AnnotationFamily`**
>    on grids (`GridType.heading`);
> 7. **the family's text rotation mode**: `Upright`, `Rotate with Family` (a half-turn is flipped
>    back) and `Follow Family` — as the **Text Rotation** drop-down;
> 8. **`Number` in a section's/elevation's Properties** and `{number}` in the label.
>
> The Ukrainian standard and its types are SPEC-054; 051 only provides the types and heads the
> standard relies on. The built-in head stays the fallback. The default `heading` and `label: None`
> change no old drawing. The spot frame, units, markers and lettering stay in #703.

## 0. General working rules

1. Language — English for this document; code, JSON keys and strings — English; window strings —
   `msg!`/`t()`.
2. Tests — only on request; CI separately. `check`, `clippy` (without `--all-targets`),
   `fmt --check`, `i18n check` are allowed.
3. **Commits are atomic.** One commit — one logically finished change; unrelated changes are not
   mixed.
4. Before a commit — `git diff` and `git status`; do not capture build artefacts or someone else's
   changes.
5. After a push — wait for green CI; on failure fix with a separate commit.
6. No new dependencies; no `unsafe`.
7. **This SPEC does not raise `FORMAT`.** All new fields are additive (`serde(default)`); old files
   are read.
8. `.md` files in the project follow the project's language; this SPEC is English.
9. **No second 2D family engine.** Families, their symbols, types, parameters and drawing come from
   #600 (`family::annotation::{marks, bounds}`, `Category::Annotation`). 051 only stores a family
   reference in the head type and draws it at the right point.
10. **No second source for the spot frame, units or markers.** That is #703. 051 does not add
    `symbol: rectangle`, `units`, `decimals`, `font`/`text_size` for levels or spots, and does not
    change their defaults.

## 0.1. Base: what PR #703 already does and what 051 does not touch

PR #703 — open, `mergeable: true`, branch `tz-039`, head `1ff5ac4`, based on #646.

### 0.1.1. What #703 already does

- `crates/core/src/elevation_types.rs`: `LevelType`, `SpotElevationType`, `ElevationFormat`,
  `SpotElevationSymbol`, `LevelSymbol`, `ElevationLettering`.
- `Model::level_types` and `Model::spot_elevation_types`; defaults `Level Head` and
  `Spot Elevation`; `MAX_TYPES`.
- `units`, `decimals`; signs through #646 (`Model::signs`).
- Font, size, bold, italic, underline, width factor and colour — built into the type, without
  `text_type`.
- Markers: spot — `none`, `triangle`, **`rectangle`**; level — `none`, `triangle`, `circle`.
- `show_name` on a level.
- `Model::elevation_text` and `Model::level_elevation_text`.
- `Spot::type_name`, `Level::type_name`.
- Commands `spot_elevation_type` and `level_type`.
- UI `crates/ui-egui/src/leveltypes.rs`, Edit Type, Type Selector.
- `Kind::SpotElevationType` / `Kind::LevelType` in the library, `insert.rs`, `lib_refs_mut`.
- Drawing of `spot_mark` with the rectangular frame and of `level_names`/`section_base` with the
  level label.

### 0.1.2. What #703 does not do

- does not add `Heading` (family, family type, offsets, template);
- does not link levels and spots to #600 2D families — it only prepares that;
- does not touch sections and elevations: they have no type, their heads are hard-drawn in
  `section_mark` / `elevation_mark`;
- does not do `1—1` / `А—А` numbering;
- does not do the technical standard: that is SPEC-054;
- does not give `heading_text` in commands and `elements`.

### 0.1.3. What 051 changes in #703

Edition 3 widened the list:

1. `LevelType` and `SpotElevationType` gain one field:
   `#[serde(default)] pub heading: Heading`.
2. Their `check` calls `heading.check(...)`, and `render` gains the family branch; the built-in
   #703 drawing stays the fallback and is not rewritten.
3. `SpotElevationSymbol` gains the `AnnotationFamily` variant, and so does `LevelSymbol`; with it
   the #703 marker is not drawn and the head is drawn by `heading.family`.
4. `GridType` gains `symbol: GridSymbol` (`Bubble` | `AnnotationFamily` | `None`) and
   `heading: Heading`; `Model::check` checks the grid's family. The bubble is drawn only for
   `Bubble`.
5. `Family` (annotation) gains the `text_upright` and `text_rotates` options — see §6.5 and §8.

All other #703 fields (`units`, `decimals`, `symbol`, `symbol_size`, `show_name`, `font`,
`text_size`, `bold`, `italic`, `underline`, `width_factor`, `text_color`) stay as they are.

## 1. The problem

| Where | As it is now | What is unsolved |
|---|---|---|
| Section/elevation | `Section` (`model.rs:2697` on `main`) stores `name`, `start`, `end`, but not a type | a view has no type, so its head cannot be changed |
| Section head | `render::section_mark` (`render.rs:6996` on #703) hard-draws the flag and the name | its shape, text and offset can be neither saved nor overridden |
| Elevation head | `render::elevation_mark` (`render.rs:7086` on #703) hard-draws the circle, flag and name | the same; the head's shape is not configurable |
| Level label | #703 already gives `LevelType` with units, marker and text | no family, offset or template; `show_name` decides only the name |
| Spot elevation | #703 already gives `SpotElevationType` and the `rectangle` frame | no family, offset or template; the frame and text are tied to the type |
| Section/elevation numbering | the name is a free string | no `1—1`, `А—А` numbers, order or uniqueness check |
| 2D families | #600 gives a family and `annotation`, but does not link it to view heads | a head cannot be a family |
| Ukrainian standard | the head shape is hard-coded; #703 has only the frame and units | handled by the Ukrainian standard SPEC-054; 051 gives head types, not the standard itself |

Reasons:

1. `Section` is one type for both a section and an elevation, without `type_name`;
   `section`/`elevation` do not take `type`.
2. The head is a drawing branch, not a library entry: it cannot be reused, copied, moved with a
   template or locked by a standard.
3. #703 closed units, markers, lettering and the frame, but did not decide where the family lives,
   which parameters to substitute, and what to draw when there is no family. That is 051's task.
4. #600 gives 2D families, but does not decide how a view head refers to one and how to fall back
   when the family is missing. That is also 051's task.

## 2. Goals

1. New project types: `SectionType` and `ElevationType`, in the library (`Kind`), like
   `GridType`/`SpotElevationType`.
2. A shared `Heading` structure for the views: section, elevation, level, spot elevation; edition 3
   adds grids (`GridType.heading`).
3. `Heading` can:
   - refer to a family of category `annotation` from #600 (`family`, `type_name`);
   - set the family's offset and the built-in text's offset in paper millimetres;
   - set a label template (`label`) with substitutions;
   - link the family's instance parameters to the owner's values (`bindings`), so a section's name,
     number, a level's elevation and so on reach the family's `Label` text;
   - draw the built-in head when there is no family, as now.
4. `Section` and `Elevation` gain `type_name` and a number (`number`); `section`/`elevation` take
   `type` and `number`; responses and `elements` give `type`, `number` and the finished head text.
5. `LevelType` and `SpotElevationType` gain **only** `Heading`: family, its type, offsets and
   template. `LevelType` refers to a 2D family of category `annotation` just as a section and an
   elevation do; this is not a separate field and not `Element::Annotation`. Units, markers and
   lettering already exist in #703 and stay.
6. Heads are drawn where they are now: a section and an elevation — in plan at the ends of the
   line; a level — in a section/elevation at the end of the line; a spot elevation — in plan, in a
   section and on a sheet.
7. Substitutions use ready values: `{number}`, `{name}`, `{level}`, `{elevation}`, `{value}`,
   `{type}`, `{scale}`; after #693 — `{sheet}`, `{reference}`. `{value}` for a level and a spot is
   #703's already-formatted text; the head does not reformat it.
8. Commands `section_type`, `elevation_type`; `level_type` and `spot_elevation_type` take a
   `heading` field; `section`, `elevation`, `level`, `spot`, `modify` — `type`.
9. GUI: Type Properties for sections and elevations; in the level and spot dialogs — a **Heading**
   group; Type Selector; preview.
10. Old projects are read without migration and drawn as before: built-in heads are the default,
    `label: None` is the current text.
11. IFC, schedules, Properties and export do not change; only the heads' drawing changes.
12. Types remain ordinary library entries; under a built-in standard they may be locked by
    SPEC-040/SPEC-054 without changing 051's format.
13. The Ukrainian standard and its types are SPEC-054; 051 creates no standards and sets no letters,
    units or frame of the Ukrainian standard.
14. **A family as a marker/symbol:** on a section — separately on Start and End
    (`SectionMarker::AnnotationFamily` + `start_family`/`end_family`), on an elevation —
    `ElevationMarker::AnnotationFamily`; on Spot Elevation and Level — `symbol: annotation_family`,
    on a grid — `symbol: annotation_family`.
15. **Family text rotation** — three modes (`Upright`, `Rotate with Family`, `Follow Family`), a
    **Text Rotation** drop-down in Family Category and Parameters.
16. **`Number`** in a section's/elevation's Properties and the `{number}` substitution; Numbering
    is already in 051.1.
17. **UI:** a single group order **Marker → Heading Family → Parameter Links**; a section's groups
    are labelled Start/End; `Family Type`/`Family Offset` are hidden until a family is chosen; the
    family fields are grey while the marker is not `Annotation Family`; no red egui diagnostics.

## 3. Non-goals

- Do not implement a 2D family engine inside 051: that is #600. If #600 is not merged, 051.2 waits
  or stands on its branch, but does not copy its code.
- **Do not re-implement level and spot types, units, markers and the `rectangle` frame:** that is
  #703. 051 only extends their `Heading`.
- Do not do the viewport title on a sheet or the sheet frame here: that is a separate task about
  `TitleBlock`/`Viewport`.
- Do not change 3D level labels (`view3d::level_marks`): they still show only the name.
- Do not change dimensions, leaders, tags and Tag: they have their own types. Grids (`Grid`) are an
  **edition-3 exception:** `GridType` gained `symbol`/`heading` so a grid can draw an annotation
  family instead of a bubble.
- Do not change the built-in geometry of family symbols (`marks`) and do not add a second engine:
  the whole family, its symbols and text are #600.
- `Always Vertical` is not redefined for 3D components; on annotation families it is only shown
  grey, because a 2D family has no sloped host.
- Do not add new `TechnicalStandard`s and do not lock types: that is SPEC-040/SPEC-054.
- Do not auto-renumber all sections on delete/add: numbers are set and checked, but mass renumbering
  is a separate task.
- Do not change units/value precision: #703 and #646.
- Do not teach families formulas beyond what #600 already does.
- Do not add a separate family parameter editor: parameters and `Label` are #600; 051 only links
  them to the owner through `bindings`.
- Do not add leaders and shoulders that a head does not have: if needed, that is a family property
  or a separate task.
- Do not change `Section.start/end/depth/crop` and grips: the type affects only the head.

### 3.1. Relationship with #703, #646, #600, #598, #693 and SPEC-040

| Question | #703 | #646 | #600 | #693 | 051 | SPEC-040 |
|---|---|---|---|---|---|---|
| What it gives | level/spot types, units, markers, frame, lettering | project units and signs | Annotation category, symbols, text, labels, `annotation` | sheet reference on a section head | section/elevation types, `Heading`, numbering | standards and type locking |
| Where it is stored | `elevation_types.rs`, `Model` maps | `Model.units`, `Model.signs` | a family in the project | `Section`/`sheet` | `section_types`, `elevation_types`, `Heading` | `Model.standards` |
| What it changes in the file | `level_types`, `spot_elevation_types`, their `annotation_family` symbols | `units`, `signs` | `Category::Annotation`, `Family`, `Element::Annotation` | `Section.reference`/sheet number | `section_types`, `elevation_types`, `Heading` (including `LevelType.heading` and `GridType.heading`), `Section.type_name/number` | `Model.standards` |
| What it draws | built-in markers and frame | does not draw | `family::annotation::marks` | the sheet-reference line on the head | the family or the built-in head | does not draw |
| Lock | — | — | — | — | ordinary types, ready for locking | locks |

**Recommended merge order:**

```text
#646 → #703 → 051.1 (sections/elevations, numbering, built-in heads)
                    ↘ 051.2 (#600 families) — after #600 is reworked
```

The Ukrainian standard goes separately — SPEC-054, after 051 and SPEC-040/PR #707.

Edition 3: #600 is already merged into `tz-051.2`; 051.1 and 051.2 are implemented and committed on
the branch. 051.1 does not depend on #600 and can merge right after #703. 051.2 starts only after
#600 is green.

### 3.2. What exactly #600 gives and what 051 takes

#600 already does:

- `Category::Annotation`, `Family::is_annotation()`, a paper document `Width × Height` and
  `Scale with View`;
- `family::annotation::{marks, marks_indexed, bounds}` — lines, arcs, text, points, fills and
  labels (`PaperMark::Label`) in paper millimetres;
- `annotation {family, type?, sheet? | view?, at, angle?, mirrored?, params?}` — placing an
  annotation instance;
- family parameters and the `{Parameter}` substitution; a missing parameter gives a placeholder and
  a message, not an empty view;
- drawing annotations on plans, sheets, sections and elevations at the view's scale.

051 does not place an `Element::Annotation` for every head: a head belongs to a view/level and is
drawn from its type, as in Revit. 051 calls `family::annotation::marks` and `bounds` with
already-assembled values. If a head later needs to be selectable as a separate element, that is a
separate decision; 051 leaves a point for it.

## 4. Key decision

**A head is a type field; the type stores a reference to a 2D family and offsets, and the built-in
head stays the fallback. One `Heading` contract for a section, an elevation, a level and a spot
elevation.**

`Heading` exists on sections, elevations, levels and spot elevations; edition 3 also adds it to
`GridType` (grids). A level gets a reference to a 2D family on a par with a section and an
elevation: this is not "an extra capability only for views", but the same way to replace a level's
built-in label with an `annotation` family from #600.

```rust
// crates/core/src/headings.rs
pub struct HeadingFamily {
    /// A family of category `annotation` from #600, by its library entry's name.
    pub family: String,
    /// The family type; none — the first/default.
    #[serde(default, rename = "type", skip_serializing_if = "Option::is_none")]
    pub type_name: Option<String>,
    /// The family's offset from the head's anchor, paper millimetres.
    pub offset: [f64; 2],
    /// Constant values of the family's instance parameters.
    #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
    pub params: BTreeMap<String, String>,
    /// Parameter links: a family instance parameter -> a template of the owner's value.
    /// For example, `{"Title": "{name}", "Elevation": "{value}"}`.
    #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
    pub bindings: BTreeMap<String, String>,
}

pub struct Heading {
    /// The head's family; none — the built-in head.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub family: Option<HeadingFamily>,
    /// The built-in text's offset from the anchor, paper millimetres.
    #[serde(default)]
    pub text_offset: [f64; 2],
    /// The built-in label's template; none — the current #703/old behaviour.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub label: Option<String>,
}
```

### 4.1. Default semantics — do not change an old drawing

| Field | `None` | `Some` |
|---|---|---|
| `heading.label` | exactly the current behaviour: section/elevation — `name`; level — name + #703 value; spot — #703 value | the built-in text is replaced by the template |
| `heading.family` | the built-in #703/current head | the #600 family draws the head when the marker/symbol allows it: on a section — `start_family`/`end_family`, on an elevation — `marker: annotation_family`, on spot/level — `symbol: annotation_family`, on a grid — `symbol: annotation_family`; otherwise the built-in shape |
| `heading.text_offset` | zero | moves only the built-in text |
| `heading.family.offset` | zero | moves only the family |

Important: **a number alone does not change the drawing.** If a section gained a `number` but the
type did not set a `label` with `{number}`, `name` is drawn as before. This preserves old projects
and makes `{number}` an explicit choice of the type (for example, as the SPEC-054 standard sets it).

### 4.2. Anchors

| Head | Anchor | What `offset` and `text_offset` move |
|---|---|---|
| Section | both ends of the line, `start` and `end`, in plan | the family — from the end; the text — from the end along/across the line |
| Elevation | `elevation::mark(v)` in plan | the family — from the marker; the text — from the marker |
| Level | the end of the level line in a section/elevation | the family — from the line's end; the text — from the line's end |
| Spot elevation | the point `sp.at` (plan — projection, section — elevation) | the family — from the point; the text — from the point |
| Grid | both ends of the grid line in plan, section and elevation | the family — from the grid's end |

### 4.3. Substitutions

Substitutions are checked per view, not by one shared list:

| View | Allowed substitutions |
|---|---|
| Section/elevation | `{number}`, `{name}`, `{type}`, `{scale}`; after #693 — `{sheet}`, `{reference}` |
| Level | `{name}`, `{level}`, `{value}`, `{elevation}`, `{type}`, `{scale}` |
| Spot elevation | `{value}`, `{elevation}`, `{type}`, `{scale}` |
| Grid | `{name}`, `{type}`, `{scale}` |

Rules:

- `{number}` — a section/elevation number; empty if there is none.
- `{name}` — the view's/level's name.
- `{level}` — the level's name.
- `{elevation}` — the elevation number in project units (for a family — as a string).
- `{value}` — #703's ready text (`elevation_text` / `level_elevation_text`), already with units,
  precision and sign. `Heading` does not reformat numbers.
- `{type}` — the type's name.
- `{scale}` — the view's scale (`1:100`).
- `{sheet}`/`{reference}` — from #693; if #693 is not merged, these substitutions are not declared.
- `{heading_text}` — only in `bindings`, not in `label`: the view's built-in label (for a level —
  the name and the value separated by a line break).
- An unknown substitution does not fail at render time: it is printed as it is. `Model::check`
  refuses to save such a label through a command and lists the allowed ones.

For a #600 family, `marks` is given:

- the computed keys `number`, `name`, `level`, `elevation`, `value`, `type`, `scale`;
- `heading_text` — the assembled built-in label text (handy if a family wants to show the project
  label with one mark);
- the type's `params` over the computed values;
- the type's `bindings` — links of the family's parameters to those values (§4.6).

The same values are the sources of `heading.family.bindings`. In `bindings`, `{heading_text}` is
also available; it is not allowed in `label`, to avoid recursion.

So a family can use `{number}`, `{name}` or `{heading_text}`.

### 4.4. View defaults

| Type | Anchor/shape | Default |
|---|---|---|
| `SectionType` | flag/tick/`annotation_family` on `start` and `end` separately | today's `section_mark` |
| `ElevationType` | circle with a flag, arrow, `annotation_family` or nothing on the mark | today's `elevation_mark` |
| `LevelType` | the line's end; a triangle/circle marker, `none` or `annotation_family` | today's #703 label |
| `SpotElevationType` | the point; triangle, `none`, `rectangle` or `annotation_family` | today's #703 spot |
| `GridType` | both ends of the line; a bubble, `annotation_family` or nothing | a bubble with the name |

### 4.5. Level: a reference to a 2D family

`LevelType` is as much a carrier of `Heading` as `SectionType` and `ElevationType`. A level's
reference to a 2D family is supported and equal to a section's/elevation's reference; it is not a
separate field and not an `Element::Annotation` placed on every level.

```rust
pub struct LevelType {
    // #703 fields: units, decimals, show_name, symbol, symbol_size, font, text_size, ...
    #[serde(default)]
    pub heading: Heading, // family: Some(HeadingFamily { ... }) — as on a section/elevation
}
```

Rules:

- `heading.family` is a `HeadingFamily` object; its `family` field is the name of an `annotation`
  family from #600. `LevelType` stores it just as `SectionType`/`ElevationType` do;
  `heading.family.type_name`, `offset` and `params` work the same way.
- The anchor is the end of the level line in a section/elevation, the same point where #703 draws
  the marker and the text. `heading.family.offset` is the family's offset from that end in paper
  millimetres.
- If `symbol: annotation_family` and a family is set, the family draws **both the level's marker and
  its text**. The level line itself stays the level line; the family draws only the head. The
  built-in `LevelSymbol` (`none`/`triangle`/`circle`) and #703's built-in text are not drawn;
  `show_name` acts only with other `symbol`s.
- `heading.label` and `heading.text_offset` are only for the built-in head. With a family the text
  comes from the family's `Label` and `heading.family.params`; the built-in template is not
  duplicated.
- Values for the family: `{name}` — the level's name, `{level}` — the level's name, `{value}` —
  `Model::level_elevation_text` from #703, `{elevation}` — the number, `{type}`, `{scale}`; plus
  `heading_text`. `heading.family.params` override the computed values.
- The family's `Scale with View` is honoured as in #600: a family may grow with the view's scale,
  like any annotation.
- If `heading.family` is set but the family/type is missing: `Model::check` gives an error with a
  hint; rendering falls back to the built-in #703 label without breaking the file.
- `level_type` takes `heading`; `level` and `elements` give `heading_text`; the UI
  `leveltypes.rs` shows **Heading Family** for a level just as it does for a spot.

An example of a level's reference to a family:

```json
{
  "name": "Custom - Level",
  "heading": {
    "family": {
      "family": "Custom Level Head",
      "type": "Standard",
      "offset": [0, 2],
      "params": {},
      "bindings": {
        "Name": "{name}",
        "Elevation": "{value}"
      }
    }
  }
}
```

The `Custom Level Head` family uses `{name}` and `{value}` in its `Label` (or `{heading_text}`), and
the family's `Symbol` draws the marker. If the project has no such family, `Custom - Level` keeps
the built-in #703 label: metres, 3 decimals, `show_name` and `LevelSymbol` — that is the fallback,
not a second head source.

### 4.6. Parameter links: owner → family → text

A 2D family does not know which section, elevation, level or spot it is attached to. It declares its
parameters, and the head type **links** them to the owner's values. That is the "parameter link":
`Section.name` → the family parameter `Title` → the `Label` `{Title}` → the text on the drawing.

#### The family side (#600)

A family declares an instance text parameter and sets a `Label` that reads it:

```text
family {
  "name": "Section Head",
  "category": "annotation",
  "parameters": [
    {"name": "Title", "kind": "text", "instance": true, "value": ""},
    {"name": "Mark",  "kind": "text", "instance": true, "value": ""},
    {"name": "MarkerSize", "kind": "length", "instance": true, "value": 2.5}
  ],
  "types": {"Standard": {}},
  "symbols": [
    {"line": [[0, 0], ["MarkerSize", 0]]},
    {"text": {"at": [0, 2], "height": 2.5, "value": "{Title}"}},
    {"text": {"at": [0, -2], "height": 2.0, "value": "{Mark}"}}
  ]
}
```

Here `Title` and `Mark` are text instance parameters, and `{Title}`/`{Mark}` are the points where
the text goes. The family stays universal: it contains no name of a particular section.

#### The head type's side (051)

A head type stores the parameter links in `heading.family.bindings`:

```json
{
  "family": "Section Head",
  "type": "Standard",
  "bindings": {
    "Title": "{name}",
    "Mark": "{number}"
  },
  "params": {
    "MarkerSize": "2.5"
  }
}
```

- `Title` ← `{name}` — the section's name;
- `Mark` ← `{number}` — the section's number;
- `MarkerSize` — a constant value, not a link.

`params` are constant values of instance parameters. `bindings` are links to the owner. The keys of
`params` and `bindings` do not overlap; an overlap is a `Model::check` error.

#### The owner's side (values)

The owner gives ready values; they can be used in `bindings`, and most of them also in the `label`
template. `{heading_text}` is available only in `bindings`:

| View | Owner values |
|---|---|
| Section/elevation | `{name}`, `{number}`, `{type}`, `{scale}`, `{sheet}`, `{reference}`, `{heading_text}` |
| Level | `{name}`, `{level}`, `{value}`, `{elevation}`, `{type}`, `{scale}`, `{heading_text}` |
| Spot elevation | `{value}`, `{elevation}`, `{type}`, `{scale}`, `{heading_text}` |

- A `bindings` value is a template, so a string can be assembled: `"Note": "{number} — {name}"`.
- `{value}` — the ready level/spot text from #703; `{elevation}` — the number.
- `{heading_text}` — this view's built-in label (what would be drawn without a family).
- An unknown source is a `Model::check` error listing the allowed ones. An empty value (for example,
  no number) gives an empty string, not an error.
- A linked family parameter must exist, be `instance: true` and have `kind: "text"`. For numbers and
  lengths use constant `params`; dynamic numeric links are not in 051. Parameter names are as in the
  family, case-sensitive.
- If the family has no parameter with that name, `Model::check` lists the family's parameters;
  rendering does not fail and leaves the #600 placeholder.
- In the current model the owner gives the listed fields. Arbitrary user parameters of a
  section/level are a separate task; the `bindings` mechanism does not change: a new source is
  simply added to the value map.
- The service keys `name`, `number`, `level`, `elevation`, `value`, `type`, `scale`, `sheet`,
  `reference`, `heading_text` are reserved: `params`/`bindings` must not use them; a family's
  `Label` reads them directly.

#### Evaluation order at render time

1. Collect the owner's values (`name`, `number`, `value`, `heading_text`, …).
2. Resolve `heading.family.bindings` against those values.
3. Add the constant `heading.family.params`.
4. Pass the merged map to `family::annotation::marks(family, values)`, converting the strings to
   `Val` by the family parameter's `kind` (`text`/number/`length`).
5. The family's `Label` reads `{Title}`, `{Name}`, `{Elevation}` and draws the ready text.

While a family is not attached as a head, its `Label` shows the parameter's default value (usually
empty). Once the family is chosen in the head type and `bindings` are assigned, the text takes the
owner's value — at render time, not at file load. A family can be loaded in advance; until it is
chosen in the head type it does not affect the head.

A family does not store a section's name or a level's elevation in the file. It stores only
parameters and `Label`; the head type stores the link; the actual value is substituted at every
render. Therefore:

- renamed the section — the head text updated without reloading the family;
- changed the level's elevation — `{value}` updated;
- copied the section under another name — the copy has its own `name`, and its head text differs.

#### Level example

The `Level Head` family:

```text
family {
  "name": "Level Head",
  "category": "annotation",
  "parameters": [
    {"name": "Name", "kind": "text", "instance": true, "value": ""},
    {"name": "Elevation", "kind": "text", "instance": true, "value": ""}
  ],
  "types": {"Standard": {}},
  "symbols": [
    {"text": {"at": [0, 2], "height": 2.5, "value": "{Name}"}},
    {"text": {"at": [0, -2], "height": 2.5, "value": "{Elevation}"}}
  ]
}
```

The `Custom - Level` type:

```json
{
  "family": "Level Head",
  "type": "Standard",
  "bindings": {
    "Name": "{name}",
    "Elevation": "{value}"
  }
}
```

Level `Level 1` with elevation `+3.600` gives the family `Name = "Level 1"`,
`Elevation = "+3.600"`; the `Label`s `{Name}` and `{Elevation}` print exactly those strings. If the
level is renamed or raised, the text changes at the next render.

#### Boundaries

- Links act only when the family is used as a **head** through `heading.family`. If the same family
  is placed as an ordinary `Element::Annotation`, its parameters are set through
  `annotation {params}` and the head's links do not apply.
- There is no automatic linking by parameter name: the link is set in the head type. The exception
  is the SPEC-054 standard, which sets links explicitly; 051 has only the manual **Parameter Links**
  table.
- A family may have parameters without links: then its default `value` is used.
- If the family is not found, `bindings` are ignored, the built-in head is drawn; `Model::check`
  reports an error with the family's name.
- If a family renamed a parameter, `Model::check` gives an error; the user reassigns the link in the
  type dialog. There is no automatic guessing by position.
- The #600 family formulas still work: `{Title}` may take part in a `Label`, and numeric parameters
  in geometry; 051 adds no second evaluator.

## 5. Stage A. Model and library

### 5.1. New module `crates/core/src/headings.rs`

- `Heading`, `HeadingFamily`, `Numbering`;
- `SectionType`, `ElevationType`;
- `heading_text(...)` — assemble the label from the template and values;
- `heading_values(...)` — the owner value map and the resolution of `bindings` into the family's
  instance parameters (before `family::annotation::marks`);
- `MAX_TYPES` (like `elevation_types::MAX_TYPES`), `check`;
- defaults `Section Head`, `Elevation Head`.

### 5.2. `SectionType`

```rust
pub struct SectionType {
    pub start_marker: SectionMarker, // Flag | Tick | AnnotationFamily | None
    pub end_marker: SectionMarker,   // Flag | Tick | AnnotationFamily | None
    pub heading: Heading,
    /// The family at the start of the line; used with `start_marker: annotation_family`.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub start_family: Option<HeadingFamily>,
    /// The family at the end of the line; used with `end_marker: annotation_family`.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub end_family: Option<HeadingFamily>,
    pub numbering: Numbering,
    // Lettering is built in, as on GridType and #703:
    pub font: String,
    pub text_size: f64,
    pub bold: bool,
    pub italic: bool,
    pub underline: bool,
    pub width_factor: f64,
    pub text_color: [u8; 3],
}
```

- `start_marker`/`end_marker` — the section's fallback shape; by default a flag at `start` and a
  tick at `end`, as now. `AnnotationFamily` enables that end's own family; a section's `heading`
  is responsible only for the built-in text (the **Heading Text** group), not for the ends' family.
- Lettering is built-in fields, not `text_type: Option<String>`: this matches `GridType`,
  `SpotCoordinateType` and #703. For `SectionType`/`ElevationType` the same `ElevationLettering` is
  implemented (or a common `Lettering` extracted from it), so a third style does not appear.
- **The `Section Head`/`Elevation Head` defaults are calibrated against today's `section_mark`/
  `elevation_mark`:** the old drawing is the reference. One cannot simply set `text_size: 2.0` mm if
  the current code draws text at another size in `render` units; the conversion to paper millimetres
  is checked through `d.grow`/`sheet::DENSITY` so the old view matches.

### 5.3. `ElevationType`

```rust
pub struct ElevationType {
    pub marker: ElevationMarker, // CircleFlag | Arrow | AnnotationFamily | None
    pub heading: Heading,
    pub numbering: Numbering,
    // Lettering is built in, as on SectionType.
    pub font: String,
    pub text_size: f64,
    pub bold: bool,
    pub italic: bool,
    pub underline: bool,
    pub width_factor: f64,
    pub text_color: [u8; 3],
}
```

- With `marker: annotation_family` the family comes from `heading.family` (one per elevation).
- An elevation's family is rotated **along the elevation line's direction**, that is, its long axis
  is perpendicular to the line. This is an edition-3 fix: previously the angle came from
  `looking()`, and the family lay parallel to the line.
- The built-in circle/arrow/text are not drawn with a family.

### 5.4. `Numbering`

```rust
pub struct Numbering {
    pub mode: NumberingMode,   // Manual | Auto
    pub style: NumberStyle,    // Arabic | CyrillicUpper
    pub next: Option<String>,
    pub prefix: String,
    pub suffix: String,
    pub separator: String,     // per the standard `—` or `-`, not hard-coded in render
    pub exclude: Vec<char>,    // letters the standard skips
}
```

- `exclude` — standard data, not code.
- Auto issues a number on creation; existing numbers are not rewritten.
- Mass renumbering is not here.

### 5.5. `LevelType` and `SpotElevationType`

In `crates/core/src/elevation_types.rs` (#703) add:

```rust
#[serde(default)]
pub heading: Heading,
```

and the `SpotElevationSymbol::AnnotationFamily` / `LevelSymbol::AnnotationFamily` variants.

- `units`, `decimals`, `symbol`, `symbol_size`, `show_name`, `font`, `text_size`, `bold`,
  `italic`, `underline`, `width_factor`, `text_color` stay as they are.
- Edition 3 adds the symbol variants: `SpotElevationSymbol::AnnotationFamily` and
  `LevelSymbol::AnnotationFamily`. With them `heading.family` is drawn instead of the built-in
  marker; on a spot — instead of the triangle/`none`/`rectangle`, on a level — instead of the
  triangle/circle/`none`.
- The family is drawn only when `symbol` is `AnnotationFamily` **and** `heading.family` is set. If
  `AnnotationFamily` is chosen but no family is set, the built-in marker is not drawn, the text
  remains; `Model::check` does not treat this as an error, and render does not fail.
- `LevelType` gets the same reference to a 2D family as `SpotElevationType`: `heading.family` is a
  `HeadingFamily` object, its `family` field is the name of a #600 `annotation` family;
  `heading.family.type_name`, `offset`, `params` and `bindings` work. For a level this is the main
  way to replace #703's built-in label; `symbol` and `show_name` remain the fallback.
- A level's `heading.family.bindings` are exactly the transfer of the name and elevation into the
  family text: for example, `Name ← {name}`, `Elevation ← {value}`. Without `bindings` the family
  shows its default values or the #600 placeholder.
- If `symbol: annotation_family` and `heading.family` is set, #703's built-in marker is not drawn;
  `show_name` acts only with other `symbol`s and `label: None`.
- `SpotElevationSymbol::Rectangle` remains the only source of the rectangular frame. With
  `symbol: annotation_family` the #703 frame is not drawn — the family draws the frame.

### 5.6. `Model`

- `#[serde(default = "crate::headings::section_types")] pub section_types:
  BTreeMap<String, SectionType>`;
- `#[serde(default = "crate::headings::elevation_types")] pub elevation_types:
  BTreeMap<String, ElevationType>`;
- initialisation in `Model::new`;
- `type_names`: `"section"` → `section_types`, `"elevation"` → `elevation_types`;
- `default_type`: `"section"` → `Section Head`, `"elevation"` → `Elevation Head`;
- `Model::section_type(&Section)`, `Model::elevation_type(&Section)`;
- `Model::section_heading(&Section)` / `elevation_heading` — the ready label and shape;
- `Model::next_section_number` / `next_elevation_number` — only for Auto; one pass at creation or a
  cache, not a scan of every element on every frame.
- `Model::check` for `grid_types` checks `t.heading` (`check_heading_family`) — edition 3.

The #703 maps (`level_types`, `spot_elevation_types`) are not renamed or duplicated.

### 5.7. `Section`

In `model.rs` (on `main` — `Section` around line 2697) add:

```rust
#[serde(default, rename = "type", skip_serializing_if = "Option::is_none")]
pub type_name: Option<String>,
#[serde(default, skip_serializing_if = "Option::is_none")]
pub number: Option<String>,
```

- Add the fields to every `Section` literal (`section`, `elevation`, samples, detail views).
- A `Section` without `type_name` takes the default type; without `number` — the name, as now.
- `type_name`/`number` do not change `start/end/depth/crop`, `reference`, `mark`, `graphics`,
  `underlay`.

### 5.8. `Model::check`

- Both new maps are no larger than `MAX_TYPES`; each type passes `check`.
- On `Section`/`Elevation`: `type_name` is either `None` or exists in its map.
- On `LevelType`/`SpotElevationType`: first the existing #703 check (`t.check(name)`), then
  `heading.check(...)`.
- `HeadingFamily.family` exists and is `annotation`; `type_name` exists on the family;
  `params` — only the family's parameters.
- `HeadingFamily.bindings`: each key is an existing instance parameter of the family with
  `kind: "text"`; each template uses only sources allowed for that view (§4.6); `params` and
  `bindings` do not overlap; `{heading_text}` is allowed only in `bindings`. An unknown parameter,
  an unknown source, a non-instance parameter or a non-text parameter is an error listing the
  available names. The owner's service keys (`name`, `number`, `value`, ...) in `params`/`bindings`
  are also an error: they are already computed.
- An empty source (for example, no number) gives an empty string, not an error; a missing family
  gives a check error but does not break rendering.
- `number`: non-empty and unique among sections (and separately among elevations), if set.
- `label`: one line, only substitutions known for that view; an unknown one is an error with their
  list.
- `offset`/`text_offset`: finite, within `MAX_COORD`, a reasonable limit of 1000 paper millimetres.
- Lettering: `font` non-empty and known, `text_size` > 0 and ≤ 100 mm, `width_factor` 0.1–10 — as
  `ElevationLettering::check_text` in #703.
- If `family` is set but the family/type is missing, `Model::check` gives an error with a hint;
  rendering falls back to the built-in head without breaking the file.
- If `family` is not `annotation`, it is an error: `"family X is a component's, not an annotation
  family"` (#600's message).
- `GridType.heading` is checked the same way (`check_heading_family`); `family` exists, is
  `annotation`, and `type_name` and `params`/`bindings` are valid.
- `SectionType.start_family`/`end_family` are each checked by their own `Heading::check` (Start/End
  named in the message). `symbol: annotation_family` without a family is not an error (a safe
  fallback).

### 5.9. `library.rs`

- `Kind::SectionType`, `Kind::ElevationType`; name/string pairs; `add`; `copy_definition`.
- `Section`/`Elevation` name their type in `lib_refs_mut`.
- `Kind::Family` already exists; additionally `HeadingFamily.family` is a reference to a family that
  `lib_refs_mut` must see through the type, not through an element.
- #703 already added `Kind::SpotElevationType`/`Kind::LevelType`; do not duplicate them.

### 5.10. `insert.rs` and `lenient.rs`

- `insert.rs`: the new kinds are carried by `.bimt` and Insert from File; family references in head
  types are updated on rename.
- `lenient.rs`: new fields/maps are read by the common walk; unknown keys are discarded.
- No standard-membership field is added: SPEC-040 introduces it. 051's types are ordinary entries
  that a standard can lock and materialise.

## 6. Stage B. Render and placement

### 6.1. `render::section_mark`

On #703's head the function is `section_mark(d, v)`; after #693 — `section_mark(d, m, id, v)` and a
sheet-reference line. 051 must be written against whichever signature is in `main`:

- it takes `m` and the `Section`; it gets `m.section_type(v)`;
- the ends' families are separate: `start_marker == AnnotationFamily` draws `start_family` at
  `start`, `end_marker == AnnotationFamily` draws `end_family` at `end`; a section's shared
  `heading.family` no longer substitutes the marker and is responsible only for the built-in text;
- with a family: `family::annotation::marks(family, values)` at its own point, with `family.offset`
  and rotation **along the line's direction** (the family's long axis is perpendicular to the line);
  `values` is assembled by `heading_values` and includes the allowed `family.bindings` and
  `family.params`; the label is in the family;
- otherwise: today's flag and name, but with `text_offset` and the `heading.label` template;
- `label: None` — exactly today's name; `label: Some("{number}")` — the number;
- number/name: `{number}`/`{name}`; with Auto — the issued number;
- if #693 is merged, `{sheet}`/`{reference}` come from its `section_reference` and do not break
  today's reference line.

### 6.2. `render::elevation_mark`

- Likewise, the anchor is `elevation::mark(v)`, the rotation **along the line's direction**
  `end - start` (the family is perpendicular to the elevation line), not `looking()`;
- the family with `marker == AnnotationFamily`; otherwise today's circle with a flag; `text_offset`;
- `values` — the same, with the allowed `family.bindings`; for example, `Title ← {name}`,
  `Mark ← {number}`.
- `label: None` — today's name; `Some` — the template.

### 6.3. The level label (`section_base`, `level_names`)

- `m.level_type(l)`: if `symbol == AnnotationFamily` and `heading.family` is set — the 2D family at
  the end of the line; otherwise today's #703 marker/text. `level_names` and drawing use the same
  condition, otherwise the layout width diverges from the marker.
- With a family:
  - `family::annotation::marks(family, values)` at the line's end; `heading.family.offset` — from
    the line's end in paper millimetres; `Scale with View` — from #600;
  - the family draws both the marker and the text; the built-in `LevelSymbol`
    (`none`/`triangle`/`circle`) and #703 text are not drawn; `show_name` does not act;
  - values for the family: `{name}`, `{level}`, `{value}` (from `Model::level_elevation_text`),
    `{elevation}`, `{type}`, `{scale}`, plus `heading_text`; `heading.family.bindings` are already
    resolved into these values (for example, `Name ← {name}`, `Elevation ← {value}`);
    `heading.family.params` on top;
  - `family::annotation::bounds` is used for `level_names`, so the layout width matches the drawn
    family, taking `heading.family.offset` into account.
- Without a family:
  - `label: None` — today's two-line #703 label (the name above the line, the value below it);
  - `label: Some` — replaces the built-in label with one line; `show_name` does not act then;
  - `text_offset` moves the whole built-in block (name and value together); separate offsets for
    the name and value are an open question in §14;
  - `level_names` computes the width from the same ready text, so the layout does not diverge.

### 6.4. `spot_mark`

- `m.spot_elevation_type(sp)`: if `symbol == AnnotationFamily` and `heading.family` is set — the
  family at the point; otherwise today's #703 spot.
- With a family:
  - the family draws both the frame and the text;
  - `bindings` are resolved into the values for `marks`; for example, `Value ← {value}`;
  - the built-in `SpotElevationSymbol::Triangle`/`Rectangle` and #703 text are **not** drawn;
  - `symbol: rectangle` remains the fallback without a family.
- Without a family:
  - `symbol: rectangle` draws the built-in #703 frame;
  - `text_offset` moves the built-in text;
  - `family.offset` does not act.
- `label: None` — the #703 value; `Some` — the template.

### 6.5. Common rules

- Families are drawn on plans, sheets, sections and elevations at the view's scale; `Scale with
  View` is honoured. This is #600's behaviour, not 051's.
- Built-in text: the type's lettering (#703), `text_offset` in paper millimetres; size and colour as
  in #703.
- **Today's head geometry is part of the type defaults:** a section's flag/tick, an elevation's
  R=9 circle and flag, the text's offset and its width are preserved. When moved into
  `SectionType`/`ElevationType` they are converted to paper millimetres so the old drawing matches;
  they must not be changed.
- A family missing from the file does not break rendering: the built-in head is drawn;
  `Model::check` reports an error when the project is saved/changed.
- A grid draws the family at **both** ends with `GridSymbol::AnnotationFamily`; a bubble only with
  `Bubble`; `None` draws nothing. The angle is along the grid line's direction.
- 3D level labels do not change.
- A family and the built-in frame/marker are not drawn at the same time: the two sources are not
  combined.
- **Family text rotation** (`Family` options, annotation):
  - `text_upright` — the text is always horizontal (`Upright`);
  - `text_rotates` — the text turns with the family, but a half-turn (`upright(angle)`, the range
    roughly `(-90°, 90°]`) is flipped back so it reads (`Rotate with Family`);
  - neither option — the text fully follows the family's rotation (`Follow Family`);
  - `text_upright` takes precedence over `text_rotates` if both are set in the data; the UI clears
    the second.
- Built-in text rotates as before; only the family text's angle changes, while the mark itself
  (lines/fills/points) is always rotated as it is.

## 7. Stage C. Commands

### 7.1. `section_type` and `elevation_type`

Modelled on `grid_type`/`spot_elevation_type`:

- without `name` — a list `{types, fonts, families}`; `families` — only #600 `annotation` families;
- `{name, like?, …fields}` — create/change;
- `{name, rename}` and `{name, delete}`; deleting a type in use is an error with the view list;
- fields: `marker`/`start_marker`/`end_marker` (including `annotation_family`), `start_family`,
  `end_family`, `heading`, `numbering`, lettering; `start_family`/`end_family` are `HeadingFamily`
  objects like `heading.family`; on an elevation the family is in `heading.family`;
- `heading` is a nested object `{text_offset, label}` for the built-in text; on an elevation it also
  has `family` (a `HeadingFamily` object, not a string). On a section the ends' families are set
  only by `start_family`/`end_family`; a section does not use `heading.family`;
- `bindings` — links of the family's instance text parameters to the owner's values:
  `{"Title": "{name}", "Mark": "{number}"}`; `params` — constant values;
- `section_type` without `name` returns `{types, fonts, families}`; the UI takes the chosen family's
  instance parameters from #600's data (or a separate request) to build the links table;
- flat aliases `family` → `heading.family.family`, `family_type` → `heading.family.type`,
  `family_offset` → `heading.family.offset`, `params` → `heading.family.params`,
  `text_offset`/`label` → `heading.text_offset`/`heading.label`; they are allowed only as explicitly
  handled command keys; do not rely on an automatic merge of the nested `heading`.

### 7.2. `spot_elevation_type` and `level_type`

- #703 already takes arbitrary keys and merges them into the type's JSON. Therefore:
  - the canon is the nested `heading: {...}`;
  - if flat aliases are wanted, handle them explicitly (as `font` in #703), not through
    `serde(flatten)`;
- #703's fields (`units`, `decimals`, `symbol`, `symbol_size`, `show_name`, `font`, `text_size`,
  `bold`, `italic`, `underline`, `width_factor`, `text_color`) remain;
- `heading` defaults to empty; old types are read. `heading: null` and `heading: {}` mean an empty
  head (the built-in fallback); the command must not fail on them.
- `level_type` without `name` returns `{types, fonts, families}`, where `families` are only #600
  `annotation` families; this is needed so the level UI can choose a 2D family, not just a built-in
  marker.
- `level_type {name, heading: {family: {family, type, offset, params, bindings}, label,
  text_offset}}` — a level's reference to a 2D family; example:

```json
{
  "name": "Custom - Level",
  "heading": {
    "family": {
      "family": "Custom Level Head",
      "type": "Standard",
      "offset": [0, 2],
      "params": {},
      "bindings": {
        "Name": "{name}",
        "Elevation": "{value}"
      }
    }
  }
}
```

### 7.3. `section` and `elevation`

- `type?`, `number?`;
- without a number and with `numbering.mode: auto` — issue the next one;
- response: `{"id", "name", "number", "type", "heading_text"}`;
- `type` is checked against the map; an unknown type is an error with the list.

### 7.4. `spot` and `level`

- `type?` already exists;
- responses gain `heading_text`;
- `elements` (`element_json`):
  - section/elevation — `"type"`, `"number"`, `"heading_text"`;
  - level — `"type"`, `"elevation_text"`, `"heading_text"`;
  - spot — `"type"`, `"text"`, `"heading_text"`.

### 7.5. `modify`

- Already changes the fields from `elements`; `type` and `number` in JSON are enough.
- Test `modify {type}` for a section, an elevation, a level and a spot; `modify {number}` — for a
  section/elevation.

### 7.6. The standard is not in 051

- 051 does not create the Ukrainian standard or its types.
- The Ukrainian standard, its types, letters, units and frame are SPEC-054. It relies on
  `SectionType`/`ElevationType`/`Heading` from 051 and on `LevelType`/`SpotElevationType` from #703.
- The standard is applied through SPEC-040/PR #707's mechanism (`standard`, `custom_standard`), not
  by a separate 051 command.

### 7.7. General

- `family`/`annotation` from #600 are not duplicated; `section_type`/`elevation_type` only refer to
  existing families and their types.
- Read-only: changing commands refuse automatically; lists are available.
- In `ALL` — a params doc for agents; the menu as for `grid_type`/`spot_elevation_type`.
- `hostile_params_never_panic_or_break_the_model`: payloads with a family, type, offsets, `params`,
  `bindings`, a template, a number, a missing family, a missing family parameter and a
  recursive/unknown substitution.

## 8. Stage D. Interface

- New `crates/ui-egui/src/sectiontypes.rs`:
  - `SectionTypeDialog` and `ElevationTypeDialog` modelled on `gridtypes.rs`;
  - `new`, `params`, `section_type_for`/`elevation_type_for`, the window;
  - registration where `grid_type_window` is.
- **Single group order (edition 3):** `Marker → Heading Family → Parameter Links` in every dialog —
  section, elevation, level, spot, grids. `Heading Family` comes right after `Marker`.
- `Family Type` and `Family Offset X/Y` are **hidden until a family is chosen** in `Heading Family`
  (`None`); they appear after the choice. This is the same in all five dialogs.
- While the marker/symbol is not `Annotation Family`, the `Heading Family` block stays visible but
  grey and untouchable; with `Annotation Family` it is editable. This remains a requirement (do not
  hide).
- A section's two group pairs are labelled: **Heading Family (Start Marker)** +
  **Parameter Links (Start Marker)** and **Heading Family (End Marker)** +
  **Parameter Links (End Marker)**. Two unlabelled `Parameter Links` groups are not allowed.
- `start_family`/`end_family` are independent: choosing a family in one pair does not change the
  other.
- **No red egui `First use of widget` diagnostics:** row and combo-box IDs include the group and row
  number, so repeated labels in different groups (Start/End, Heading/Text) do not collide; the
  disabled state is grey only.
- The `Symbol` list on Spot Elevation and Level contains `Annotation Family`; a grid's `Marker`
  contains `Bubble`, `Annotation Family`, `None`.
- **Text Rotation** (`Upright` / `Rotate with Family` / `Follow Family`) — a drop-down in Family
  Category and Parameters, not two check boxes; the options are mutually exclusive.
- **Always Vertical** on an annotation family is shown grey with a hint: a 2D family has no sloped
  host.
- `crates/ui-egui/src/leveltypes.rs` (#703) is **extended**, not recreated:
  - in Spot Elevation Type Properties and Level Type Properties — a **Heading** group: family,
    type, offsets, template;
  - **Heading Family** in Level Type Properties — the same #600 `annotation` family list as on a
    spot and a section; a level may choose a 2D family like them;
  - **Parameter Links** — the same table as on a section/elevation; for a level the sources are
    `{name}`, `{value}`, `{elevation}`; for example, `Name ← {name}`, `Elevation ← {value}`;
  - the level preview shows the family at the line's end, not just the #703 marker, with the links
    substituted (example: `Level 1`, `+3.600`);
  - the old Marker/Text groups remain the fallback;
  - with a family chosen, the built-in marker's fields are shown as a fallback but are not drawn.
- `properties.rs::edit_type`:
  - `"section"` → the section dialog, `"elevation"` → the elevation dialog;
  - next to `"spot"`, `"level"`, `"grid"`.
- Section/elevation dialog fields (the groups go `Marker → Heading Family → Parameter Links`):
  - **Marker** — the head's shape: `Flag`, `Tick`, `Circle Flag`, `Arrow`, **`Annotation Family`**,
    `None`; with `Annotation Family` the matching Heading Family/Parameter Links pair is enabled;
  - **Heading Family** — a list of only #600 `annotation` families; the `None` item is the built-in;
  - **Family Type** — the chosen family's types (appears only after a family is chosen);
  - **Family Offset X/Y** — paper millimetres (appears only after a family is chosen);
  - **Parameter Links** — the `Family Parameter | Owner Value` table for each instance text
    parameter of the family: choose `{name}`, `{number}`, `{value}` and so on; a value can be
    assembled from a template (`{number} — {name}`); the parameter list comes from the #600 family;
    on a section the group is labelled `(Start Marker)` or `(End Marker)`;
  - **Text Offset X/Y** — paper millimetres;
  - **Label** — a template with a hint of the substitutions;
  - **Numbering** — Manual/Auto, Arabic/Cyrillic upper, prefix, suffix, separator, next;
  - **Text** — font, size, bold/italic/underline, width factor, colour;
  - preview: the built-in head and, if a family is chosen, its `marks` in a frame with the links
    already substituted (owner example: name `1—1`, elevation `+3.600`).
- The #600 family editor does not change: a parameter appears in the **Parameter Links** table if
  the family has an instance text parameter and a `Label` `{Param}`; 051 only links it to the owner.
- The Type Selector in Properties shows section/elevation types; choosing another type does not
  rewrite the view's geometry, only the head.
- One Undo step per type creation/edit; the selection is not cleared.
- Under a built-in standard the dialogs are read-only and lead to Duplicate — SPEC-040.
- An empty/missing family in the dialog: an error in the dialog, not a crash.

## 9. The Ukrainian standard — SPEC-054

The Ukrainian technical standard (DSTU B A.2.4-4:2009), its types, elevation letters, units, marks
and spot frame are a separate task, SPEC-054.

051 provides only what the standard relies on: `SectionType`, `ElevationType`, `Heading`,
numbering, `bindings` and checks. 051 does not create the standard and does not set Ukrainian
letters, units or head shape.

## 10. Compatibility

- `FORMAT` is not raised; all new fields are additive. An old file without types gets the defaults
  on read.
- An old project draws as today: built-in heads, the current flag/circle/triangle/frame/text.
- `Section`/`Elevation` without `type_name` take the default type; without `number` — the name, as
  now.
- `LevelType`/`SpotElevationType` from #703 are read: `heading` defaults to empty, the old markers,
  `rectangle` and text are drawn.
- `label: None` is a synonym for the current behaviour; a number alone does not change the drawing.
- `heading.family.bindings` default to empty: the family shows its own values/#600 placeholder.
  Links do not store the owner's text but resolve it at render time; renaming a section or changing
  a level's elevation updates the text without reloading the family.
- Families are carried by `.bimt` and Insert from File like other library entries; family references
  in head types and `bindings` are updated when a family is renamed; when a parameter is renamed,
  `Model::check` asks to reassign the link.
- Deleting a family referenced by a head type is an error with the type list; deleting a type is an
  error with the list of views/levels/spots.
- IFC does not change: heads are drawing only.
- Schedules and Properties do not change; a level's `elevation_text` remains #703's number/string.
- A `.bimc` without #600 fields (`Category::Annotation`) is read by the current version; a project
  with #600 annotations is read only by a version with #600 (as now).
- View duplication (#636/#645) carries `type_name` and `number`; this is tested.

## 11. Test plans

### 11.1. Regression #703 — do not break the base

1. `spot`/`level` with a default `heading` give the same drawing as before 051: units, decimals,
   markers, `show_name`, lettering and `rectangle` are unchanged.
2. `SpotElevationSymbol::Rectangle` still draws the rectangular frame without a family.
3. `Model::elevation_text` / `level_elevation_text` return the same strings.
4. `spot_elevation_type` / `level_type` without `heading` work as in #703; old JSON is read.
5. `Kind::SpotElevationType` / `Kind::LevelType` and their `lib_refs_mut` are unchanged.

### 11.2. New in 051

1. `SectionType`/`ElevationType`: create, `like`, rename, delete a type in use — an error with the
   list; an unknown key — an error; `MAX_TYPES`.
2. `section`/`elevation` with `type` and `number`; responses and `elements` give `type`, `number`,
   `heading_text`; `modify {type}` and `modify {number}` change the head.
3. Built-in head: an old project draws the same flag/circle/name; `text_offset` moves the text;
   `label: None` does not change the text.
4. Family: create an annotation family through #600 with a `Label` `{number}`/`{name}`; a head type
   refers to it; a section/elevation draws `marks` at both ends/the marker; the text is from the
   family.
5. Family and built-in shape: with the matching `annotation_family` marker/symbol and
   `heading.family`, #703's flag/circle/triangle/frame and built-in text are not drawn; the frame
   comes only from the family.
6. `Scale with View`: the family grows with the view's scale; built-in text is in paper millimetres.
7. Level and 2D family:
   - `level_type` with `symbol: annotation_family` refers to an `annotation` family; `level` draws
     `marks` at the line's end; the built-in `LevelSymbol` and #703 text are not drawn;
   - `heading.family.offset` moves the family, `text_offset` — only the built-in fallback;
   - the family gets `{name}`, `{level}`, `{value}`, `{elevation}`, `{type}`, `{scale}`,
     `heading_text`; `params` override the computed values;
   - `level_names` computes the width from the family's `bounds`, not the built-in text;
   - without a family: `show_name: false` and `label: "{value}"` give only the elevation;
     `level_names` matches the drawn text;
   - `level_type` without `name` returns `families` with `annotation` families.
8. Spot: `symbol: annotation_family` + `heading.family` replace the #703 marker and frame;
   `symbol: rectangle` without a family draws the frame; `{value}` is #703's string.
9. `Model::check`: a type refers to a component family — an error; a missing family — an error;
   a missing family `type` — an error; a wrong parameter — an error; a non-unique number — an error;
   an unknown substitution — an error; an offset out of range — an error.
10. An old file and a file with #703 types are read, `left_out` is empty, the drawing matches the
    reference.
11. UI: Edit Type on a section/elevation opens its dialog; Type Selector; the level/spot dialog with
    the Heading group; preview; changing the family redraws the view at once.
12. `i18n check`; `hostile_params_never_panic_or_break_the_model` with the new payloads.
13. Deleting a family/type in use — refusal; Insert from File carries types and families.
14. `#693`: if merged, `{sheet}`/`{reference}` do not break a section's head; if not merged, those
    substitutions do not exist and the error does not mention them.
15. Duplicating a section/elevation (#636/#645) carries `type_name` and `number`.
16. IFC, schedules, Properties and 3D level labels are unchanged.

### 11.3. Parameter links (bindings)

1. A `Section Head` family with instance text parameters `Title`/`Mark` and `Label`s
   `{Title}`/`{Mark}`; a head type links `Title ← {name}`, `Mark ← {number}`. A section named `1—1`
   with number `1` prints both values; renaming the section changes the head text without reloading
   the family.
2. A `Level Head` family with `Name`/`Elevation`; links `Name ← {name}`, `Elevation ← {value}`.
   Level `Level 1` with elevation `+3.600` prints the name and elevation; changing the elevation or
   name updates the text.
3. A spot family with `Value`; the link `Value ← {value}` prints #703's string.
4. A link template can be assembled: `"{number} — {name}"` gives `1 — 1—1`.
5. `params` and `bindings` do not overlap; a constant `MarkerSize` works, a key overlap is a
   `Model::check` error.
6. Check errors: a missing family parameter; a parameter not `instance`; a parameter not
   `kind: "text"`; an unknown source (`{foo}`); `{heading_text}` in `label`; a recursive link; a
   service key in `params`/`bindings`. Each error lists the available names/sources.
7. An empty source (a section has no `number`) gives an empty string, not an error.
8. `{heading_text}` in `bindings` gives the same string as the built-in head; changing `label` also
   changes the family's text.
9. A family placed as an ordinary `Element::Annotation` does not use the head's `bindings`; its
   parameters are set through `annotation {params}`.
10. A family renamed a parameter — `Model::check` asks to reassign the link; the UI shows the old
    link as an error and lets a new parameter be chosen.
11. A missing family — rendering draws the built-in head, `bindings` are ignored, no panic.
12. UI: the **Parameter Links** table is filled with the chosen family's instance text parameters;
    the preview shows an owner example; saving/Undo work in one step.
13. `.bimt`/Insert from File carry `bindings`; after a family rename the references and links remain
    valid.
14. `hostile_params_never_panic_or_break_the_model` with `bindings`, unknown parameters and
    recursive templates.

### 11.4. Edition-3 refinements

1. Section: `start_marker: annotation_family` draws `start_family` only at the start, `end_marker` —
   only at the end; changing one marker does not touch the other's family; a section does not
   substitute `heading.family`.
2. Elevation: `marker: annotation_family` draws `heading.family`; the family's long axis is
   perpendicular to the elevation line (south/north — vertical, east/west — horizontal); the text
   reads.
3. Text rotation: `text_upright` — the text is horizontal at any angle; `text_rotates` — at 180°
   the text flips back (0°), at 90° it reads bottom-to-top; neither option — the text follows the
   mark; `text_upright` takes precedence over `text_rotates`; the UI makes them mutually exclusive.
4. Spot Elevation: `symbol: annotation_family` draws the family at the point; the built-in
   triangle/frame/`none` are not drawn; without a family — fallback to the built-in symbol.
5. Level: `symbol: annotation_family` draws the family at the line's end; `level_names` computes the
   width by the same condition; the built-in triangle/circle/`none` are not drawn.
6. Grid: `symbol: annotation_family` draws the family at both ends, the bubble is hidden; `Bubble` —
   only the bubble; `None` — nothing; `Model::check` checks `heading`.
7. UI: the order `Marker → Heading Family → Parameter Links`; on a section both groups are labelled
   Start/End; `Family Type`/`Family Offset` are not visible until a family is chosen; with a
   non-`Annotation Family` marker the block is grey but visible; no red `First use of widget`.
8. Family editor: `Text Rotation` is a list; `Always Vertical` on annotation is grey.
9. `Number` in a section's/elevation's Properties; `{number}` is empty with Manual and no number.

> The tests in this SPEC are described but are not run without a separate request; CI separately.

## 12. i18n and documentation

- New strings only in 051 (edition 3 includes the refinements):
  - `Section Type Properties`, `Elevation Type Properties`;
  - `Heading Family`, `Family Type`, `Parameter Links`, `Family Parameter`, `Owner Value`;
  - `Heading Family (Start Marker)`, `Heading Family (End Marker)`,
    `Parameter Links (Start Marker)`, `Parameter Links (End Marker)`;
  - `Family Offset`, `Text Offset`, `Label`, `Bindings`;
  - `Marker`, `Symbol`, `Flag`, `Tick`, `Circle Flag`, `Arrow`, `Annotation Family`, `Bubble`;
  - `Numbering`, `Manual`, `Automatic`, `Arabic`, `Cyrillic Upper`, `Next Number`, `Number`;
  - `Text Rotation`, `Upright`, `Rotate with Family`, `Follow Family`;
  - `Heading`, `Preview`.
- Dynamic group names (Start/End) are marked with `msg!` so they reach `.pot`/`.po`; otherwise
  `t()` returns the English fallback.
- Do not regenerate #703's strings without reason; update `translations/ui/bimcraft-ui.pot` and all
  `.po`; `i18n check` green.
- `docs/areas/views-and-graphics.md`:
  - section/elevation types, heads in plan, anchors and offsets;
  - levels and spots: the head family, templates, `{value}` from #703;
  - the Ukrainian standard is SPEC-054; 051 describes only the types it relies on;
  - the viewport title on a sheet is a separate task.
- `docs/areas/desktop.md`: Type Properties of sections/elevations, Edit Type, Type Selector, the
  Heading group on levels/spots; families are chosen from the #600 Annotation category.
- `docs/areas/annotation-families.md` (#600): a line saying view heads use these families, pass them
  `bindings` (instance text parameters) and which labels are passed; the example
  `Title ← {name}` / `Elevation ← {value}`; the **Text Rotation** modes; grids and elevations.
- `docs/areas/families.md`: `Always Vertical` is grey on an annotation family (no sloped host).
- `crates/core/CLAUDE.md`: a line for the `headings.rs` module; `crates/ui-egui/CLAUDE.md`: a line
  for `sectiontypes.rs`.
- Do not create `docs/commands.md`: it does not exist; the params doc lives in `ALL`.

## 13. Acceptance criteria

> Edition 3: the code is implemented on `tz-051.2` and published in PR #733; the checkboxes remain
> acceptance criteria. Tests were not run locally by the project rule; verification is the
> customer's; CI runs in the PR.

- [ ] `SectionType` and `ElevationType` exist, are stored in the project and the library, and are
      read/written without migration.
- [ ] `Section`/`Elevation` have `type` and `number`; `section`/`elevation`/`modify` take them;
      responses and `elements` give the finished head text.
- [ ] `Heading` exists on sections, elevations, levels and spot elevations; the built-in head is the
      fallback; the default `heading` and `label: None` do not change an old drawing.
- [ ] A head can be a #600 2D family: family, type, parameters, offset; text with substitutions;
      `Scale with View` is honoured.
- [ ] `HeadingFamily.bindings` passes the owner's values into the family's instance text parameters:
      `Title ← {name}`, `Elevation ← {value}`; the family's `Label` prints a section's name or a
      level's elevation; changing the name/elevation updates the text without reloading the family.
- [ ] `LevelType` refers to an `annotation` 2D family just as a section/elevation does; with a
      family the built-in `LevelSymbol` and #703 text are not drawn; without a family — today's
      #703 label with metres/3 decimals/`show_name`.
- [ ] With a family the built-in marker/frame/text from #703 are not drawn; without a family — they
      are.
- [ ] The built-in text's and the family's offsets work separately; the preview matches.
- [ ] Section numbering (Arabic) and elevation numbering (letters), Auto/Manual, uniqueness;
      `number` is carried by the file.
- [ ] GUI: section/elevation dialogs, the Heading group on levels/spots, Type Selector, Edit Type.
- [ ] Deleting a type/family in use — an error with the list; a missing family — a check error and
      safe rendering.
- [ ] #703 is not broken: units, decimals, markers, `rectangle`, lettering and old files give the
      same drawing.
- [ ] IFC, schedules, Properties and 3D are unchanged.
- [ ] i18n, documentation, tests in §11.
- [ ] `check`, `clippy`, `fmt --check`, `i18n check` green (per the project rules).
- [ ] A family as a symbol: `start_family`/`end_family` on a section; `marker: annotation_family`
      on an elevation; `symbol: annotation_family` on Spot and Level; `symbol`/`heading` on a grid.
- [ ] Elevation: the family is perpendicular to the line; the text reads; `Text Rotation` (Upright /
      Rotate with Family / Follow Family) as a list, mutually exclusive.
- [ ] UI: `Marker → Heading Family → Parameter Links`; Start/End labelled; `Family Type`/`Family
      Offset` hidden until a family is chosen; the block is grey with a non-`Annotation Family`
      marker; no red `First use of widget`.
- [ ] `Always Vertical` on an annotation family is grey; `Number` in Properties gives `{number}`.

## 14. Risks and questions

| Risk | Answer |
|---|---|
| #703 is open and may change | 051.1 stands on #703's head; after merge — rebase; do not copy #703's code |
| #600 is open, `mergeable: false`, based on a closed #598 | **Retired in edition 3:** #600 is merged into `tz-051.2`; 051.1 did not depend on it |
| #693 changes `section_mark(d, v)` to `section_mark(d, m, id, v)` | 051 writes the head for the new signature; `{sheet}`/`{reference}` come from #693 |
| #649/#723 change `Section`/`render.rs` | rebase; do not change `start/end/depth/crop`; the head is a separate render branch |
| #636/#645 change `commands.rs` | check that duplication carries `type_name`/`number` |
| A view (elevation/section) and its head are different things | 051 changes the head; the view remains `Section` |
| The viewport title on a sheet | not in 051; a separate `Viewport`/`TitleBlock` task |
| A family of the wrong category | `Model::check` refuses; the command suggests `annotation` |
| A family was deleted | deleting one in use is refused; in an old file — the built-in head, the check reports it |
| A family parameter is not found | #600 draws `{Parameter}`; `Model::check` lists the available parameters |
| Level and a 2D family | `LevelType.heading.family` is the same contract as a section/elevation; with `symbol: annotation_family`, `LevelSymbol` and `show_name` are only a fallback |
| Parameter links | `bindings` — only the family's instance text parameters; `params` — constant values; a key overlap, an unknown parameter or source — a check error |
| Renaming a family parameter | no automatic guessing; `Model::check` asks to reassign the link, the UI shows the error |
| A family as an ordinary `Annotation` | the head's `bindings` do not apply; parameters are set through `annotation {params}` |
| Offsets in paper or model | paper millimetres only; a #600 family is paper too; do not store in the model |
| Numbering and uniqueness | the number is stored on the element; Auto issues the next one; mass renumbering is not here |
| The Ukrainian standard | letters, units, frame and head shape are SPEC-054 data; 051 only gives types and `Heading` |
| Families in a `.bimt` template | carried as library entries; type references are updated |
| Drawing a family every frame | `marks`/`bounds` are cached as in #600; there are few heads; measure with 1000 sections |
| An old file with `type` but no map | `None` — the default type; a type name that does not exist — an error with a hint |
| `{value}` and units | #703/#646's string; 051 does not format numbers |
| Read-only | changing commands refuse automatically; lists are available |
| Two frame sources | #703's `rectangle` and the family: with a family the built-in frame is not drawn |
| Flat vs nested `heading` fields | the canon is the nested `heading`; flat aliases are only explicitly handled ones |
| Default `label` | `None` = the current text; `{number}` — only an explicit type choice |
| Two level lines (name and value) | `text_offset` moves the whole block; separate offsets are an open question |

1. **Wait for #600 or stand on it?** 051.1 does not wait for #600. 051.2 starts after #600 is green;
   if #600 is delayed, 051.1 still gives section/elevation types and numbering.
2. **A head in plan or a title on a sheet?** 051 is the head in plan/section; the viewport title on
   a sheet (`Viewport` title) is not included.
3. **Does the family draw the text or does the project?** If a family is set, all text is in the
   family through its `Label`/`params`; `label` and `text_offset` act only for the built-in head.
   Otherwise there are two labels.
4. **Is numbering in 051 or separate?** Here, because a number is part of a section/elevation head;
   the specific number rules (Arabic/letters, skips) are set by the SPEC-054 standard.
5. **Elevation letters.** The set and skips are SPEC-054 standard data, not 051.
6. **The spot frame.** `SpotElevationSymbol::Rectangle` is the built-in #703 frame; a family may
   draw its own. Do not draw two frame sources at once.
7. **One `Heading` for all views or separate structures?** One shared (including grids), so commands
   and the GUI match; the differences are in `SectionType`/`ElevationType` fields and fallback
   markers.
8. **One section type or separate section/elevation types?** Separate maps: in Revit they are
   different View Family Types; the shared `Heading` structure does not prevent that.
9. **Standard locking.** In 051 the types are ordinary; SPEC-040/SPEC-054 lock them without changing
   the format.
10. **Families and `Scale with View`.** If a family turned scaling off, the head stays at paper size;
    this is #600's behaviour, not 051's.
11. **Lettering: `text_type` or built-in fields?** Built-in fields, like `GridType`/#703; a reference
    to `Model.text_types` is not introduced.
12. **Separate offsets for a level's name and value?** For now one `text_offset` for the whole block;
    if the standard requires different ones, add `name_offset`/`value_offset` as a separate decision.

## 15. Rollout stages

### 15.1. 051.1 — section/elevation types, numbering, built-in heads (implemented)

Depends on #646 and #703. Does not depend on #600.

- `headings.rs`: `SectionType`, `ElevationType`, `Numbering`, `Heading` without a family;
- `Section.type_name`, `Section.number`;
- `Model::section_types`/`elevation_types`, `type_names`, `default_type`, `check`;
- `render::section_mark`/`elevation_mark` for built-in heads and `text_offset`;
- commands `section_type`, `elevation_type`, `section`, `elevation`, `modify`, `elements`;
- UI `sectiontypes.rs`, `properties.rs`, Type Selector;
- old projects do not change.

### 15.2. 051.2 — #600 families in view heads (implemented; edition 3 added grids)

Depends on #600 being green (merged into the branch).

- `HeadingFamily`, `family`, `type_name`, `offset`, `params`, `bindings`;
- `heading_values` and the resolution of `bindings` into the family's instance text parameters;
- `heading` on `LevelType`/`SpotElevationType`; `LevelType.heading.family` is a reference to a 2D
  family on a par with `SectionType`/`ElevationType`;
- `family::annotation::marks`/`bounds` in `section_mark`, `elevation_mark`, `level_names`,
  `spot_mark`;
- suppression of the built-in markers/frame/text with a family;
- `lib_refs_mut`, `insert.rs`, `Model::check` for family references;
- the Heading group in `leveltypes.rs`, the family preview.

If one PR is wanted, the commit order is 051.1 → 051.2; 051.1 is not blocked on #600.
The Ukrainian standard is a separate SPEC-054, after 051 and SPEC-040/PR #707.

### 15.3. Edition 3 — refinements after live checks (implemented)

- `SectionMarker::AnnotationFamily`, `ElevationMarker::AnnotationFamily`,
  `SectionType.start_family`/`end_family`; each end chooses its own family.
- `SpotElevationSymbol::AnnotationFamily`, `LevelSymbol::AnnotationFamily`;
  `GridSymbol` (`Bubble` | `AnnotationFamily` | `None`) and `GridType.heading`.
- `Family.text_upright`/`Family.text_rotates` and the `upright(angle)` modes; **Text Rotation** as a
  list in Family Category and Parameters.
- `Always Vertical` grey on an annotation family.
- `Family Type`/`Family Offset` in all dialogs; hidden until a family is chosen.
- The group order `Marker → Heading Family → Parameter Links`; Start/End labelled; unique egui IDs;
  a grey disabled state without red diagnostics.
- Elevation: the family is perpendicular to the line (the angle from `end - start`, not
  `looking()`).
- `Number` in a section's/elevation's Properties; `{number}`; documentation and i18n.

Branch commits: `1aa039ff`, `907a6069`, `8b8628da`, `344f3b9f`, `bfd11cb1`, `9a89941f`,
`49249c01`, `f91dba4f`, `2cfcc86d`; published in PR #733.

## 16. Definition of Done

- [ ] `headings.rs`: `Heading`, `HeadingFamily` (including `bindings`), `heading_values`,
      `Numbering`, `SectionType`, `ElevationType`, checks, defaults, tests.
- [ ] `Section`/`Elevation`: `type_name`, `number`; all constructors and JSON.
- [ ] `Model`: type maps, `type_names`, `default_type`, `section_type`/`elevation_type`,
      `heading_text`, `next_*_number`, `Model::check`, `same_settings`.
- [ ] `LevelType`/`SpotElevationType`: only `heading`; #703 fields preserved; `LevelType` checked for
      the reference to an `annotation` family and for the #703 fallback.
- [ ] `HeadingFamily.bindings` + `heading_values`: a section's name, number and a level's elevation
      reach the family's instance text parameters and are printed by its `Label`; changing the owner
      updates the text; unknown/non-instance parameter and source errors are checked.
- [ ] `library.rs`, `insert.rs`, `lib_refs_mut`: the new kinds and family references.
- [ ] `render.rs`: built-in heads and #600 families for sections, elevations, levels and spots;
      `level_names` computes from the fact; #703's `rectangle` is not duplicated.
- [ ] Commands `section_type`, `elevation_type`; extensions to `section`, `elevation`, `level_type`,
      `spot_elevation_type`, `elements`, `modify`.
- [ ] GUI: `sectiontypes.rs`, the Heading group in `leveltypes.rs`, Type Selector, Edit Type,
      preview.
- [ ] A section's end families (`start_family`/`end_family`), `AnnotationFamily` on an elevation,
      `Symbol: Annotation Family` on Spot/Level, `GridSymbol`/`GridType.heading` on grids.
- [ ] `Text Rotation` (Upright / Rotate with Family / Follow Family), `upright(angle)`,
      `Always Vertical` grey on annotation.
- [ ] UI: the order `Marker → Heading Family → Parameter Links`, Start/End labels, `Family
      Type`/`Family Offset` hidden until a family is chosen, the grey disabled state, unique IDs.
- [ ] Elevation: the family is perpendicular to the line; `Number` in Properties and `{number}`.
- [ ] i18n, documentation, module maps.
- [ ] Tests in §11 (including §11.4), #703 regression.
- [ ] `check`, `clippy`, `fmt --check`, `i18n check` green.

## 17. Edition-3 journal — what was done beyond edition 2

| Item | Actual state |
|---|---|
| A section's end families | `SectionMarker::AnnotationFamily`, `SectionType.start_family` / `end_family`; each end is independent; the shared `heading` is built-in text only |
| An elevation's family | `ElevationMarker::AnnotationFamily` + `heading.family` |
| Elevation orientation | the angle from `end - start` (the family's long axis is perpendicular to the line), not `looking()` |
| Spot Elevation | `SpotElevationSymbol::AnnotationFamily`; the family instead of the triangle/frame/`none` |
| Level | `LevelSymbol::AnnotationFamily`; the family instead of the triangle/circle/`none`; `level_names` uses the same condition |
| Grids | `GridSymbol` (`Bubble` / `AnnotationFamily` / `None`) + `GridType.heading`; the family at both ends; `Model::check` checks it |
| Text rotation | `Family.text_upright`, `Family.text_rotates`; `upright(angle)`; the **Text Rotation** list: `Upright`, `Rotate with Family`, `Follow Family` |
| Always Vertical | shown grey on an annotation family with a hint (no sloped host) |
| Family Type / Family Offset | in all five dialogs; hidden while `Heading Family` = `None` |
| Group order | `Marker → Heading Family → Parameter Links` in all dialogs |
| Two `Parameter Links` | on a section labelled `(Start Marker)` / `(End Marker)` |
| Disabled state | the `Heading Family` block is visible but grey while the marker/symbol is not `Annotation Family` |
| egui duplicate-ID | unique `group_no`/`row_no` and a combo salt; no red `First use of widget` |
| Number | `Number` in a section's/elevation's Properties; `{number}` in a template; Numbering — Auto/Manual |
| Grid substitutions | `{name}`, `{type}`, `{scale}` |
| Documentation | `views-and-graphics.md`, `desktop.md`, `annotation-families.md`, `families.md` |
| Translations | `cargo i18n update`; new groups marked with `msg!` |
| Checks | `check`, `clippy` (without `--all-targets`), `fmt` green; tests not run locally; CI PR #733 is running |

Branch `tz-051.2` commits are published in PR [#733](https://github.com/IPedrax/BIMCraft/pull/733):
`1aa039ff`, `907a6069`, `8b8628da`, `344f3b9f`, `bfd11cb1`, `9a89941f`, `49249c01`, `f91dba4f`,
`2cfcc86d`.

CI PR #733 (`47558812013`): `Scripts and workflows` and `IFC (IfcOpenShell)` are green; `Linux`,
`Windows`, `macOS` are running. On failure, the fix goes as a separate commit to the same branch.
