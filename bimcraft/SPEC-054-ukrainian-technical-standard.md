# SPEC-054. Ukrainian technical standard (DSTU B A.2.4-4:2009): built-in standard, head and annotation types

Status: **implemented** on branch `tz-054` / PR [#740](https://github.com/IPedrax/BIMCraft/pull/740);
awaiting CI and merge
Date: 2026-12-05; edition 2 — 2026-12-06, after implementation and the title-block changes
Project: BIMCraft; base — `main` + PR #646 + PR #703 + PR #707 (SPEC-040) + 051 (SPEC-051)
Dependencies:

- **#707 / SPEC-040** — the technical-standards engine: `TechnicalStandard`,
  `StandardDefinition`, built-in standards that are read-only, `custom_standard`, adoption,
  the lock, `.bimstd`.
- **051 / SPEC-051** — `SectionType`, `ElevationType`, `Heading`, `Numbering`, `bindings`,
  section/elevation dialogs, head rendering.
- **#703 / SPEC-039** — `LevelType`, `SpotElevationType`, units, markers, `rectangle`, lettering.
- **#646** — project units and signs.
- **#600** — 2D annotation families; needed only for 054.2 (the Ukrainian head families).
- **#693** — a sheet reference on a section head; coordination, not a mandatory dependency.

Source: the Ukrainian preset moved here from SPEC-051 (`heading_preset`, four `UA - ...` types,
the rules for letters, units and the frame). SPEC-051 no longer holds it; 051 provides only the
types the standard builds on.

Related: SPEC-040, SPEC-051, SPEC-039, SPEC-054, DSTU B A.2.4-4:2009 (SPDB).

Task type: built-in technical standard, view and annotation types; `.bimc` extends additively;
`FORMAT` is unchanged; `.bimstd` stays version 1 with optional fields.

> **In short.** Add `TechnicalStandard::Ua` — a built-in Ukrainian standard,
> “UA — DSTU B A.2.4-4:2009”, read-only. It owns:
>
> 1. sheet formats A0–A4, margins and the title block — DSTU form 3 (185 × 55 mm, 120 + 65 mm)
>    with its boxes and fields;
> 2. line weights, object styles, text types;
> 3. the dimension type `UA – Standard`;
> 4. the section/elevation types `UA – Section` / `UA – Elevation` with numbering;
> 5. the level/spot types `UA – Level Head` / `UA – Spot Elevation` with metres/3/`±0.000`
>    and the `rectangle` frame from #703;
> 6. optionally four annotation families `UA – ... Head` and parameter bindings
>    (`Title ← {name}`, `Elevation ← {value}`) for 054.2.
>
> Applying it materializes the types and settings in the project; adoption moves existing
> sections, elevations, levels and spot elevations to the standard's types; the lock forbids
> changing them under the built-in standard. A project's own copy is edited and exported to
> `.bimstd`.

## 0. General working rules

1. Code, JSON keys and strings are English; interface strings use `msg!`/`t()`. This SPEC is
   English.
2. Tests — only when asked; CI separately. `check`, `clippy` (without `--all-targets`),
   `fmt --check` and `i18n check` are allowed.
3. **Commits are atomic.** One commit — one logically complete change.
4. Before a commit — `git diff` and `git status`; do not capture build artefacts or other
   people's changes.
5. After a push — wait for green CI; on failure, fix with a separate commit.
6. No new dependencies; no `unsafe`.
7. **This SPEC does not bump `FORMAT`.** The new `StandardDefinition` fields are additive
   (`serde(default)`); old projects and old `.bimstd` files are read.
8. Project `.md` files follow the project's language; this SPEC is English.
9. **No second engine.** Standards, the lock, adoption and `.bimstd` are SPEC-040/#707.
   Section/elevation types and `Heading` are 051. Level/spot types and the frame are #703.
   Families are #600. 054 only adds the Ukrainian standard's data and its integration.
10. **A standard is a preset, not a certification.** Numbers, letters and sizes are checked
    against the DSTU during implementation; in the standard's data each group has a `source`.
    SPEC-040 explicitly allows built-in presets to be a starting point, not an attestation of the
    normative document.
11. **Do not change SPEC-051.** 054 uses its fields; if something is missing, that is a separate
    change to 051, not a copy of its structures into `standards.rs`.

## 0.1. What moved from SPEC-051 and where it lives now

| What | Was in | Now |
|---|---|---|
| `heading_preset {"standard":"ua"}` | SPEC-051, §7.6 | removed; the standard is applied with `standard {set:"ua"}` |
| Four types `UA - Section`/`UA - Elevation`/`UA - Level`/`UA - Spot Elevation` | SPEC-051, §9 | `TechnicalStandard::Ua` data in 054 |
| Elevation letters, exclusions, separator | SPEC-051, §9 | `Numbering` in `UA – Elevation` in 054 |
| Metres/3 places/`±0.000`, spot frame | SPEC-051, §9 | `LevelType`/`SpotElevationType` in 054 (the frame — #703) |
| `Title ← {name}`, `Elevation ← {value}` bindings | SPEC-051, §4.6/§9 | `UA – ... Head` families and `bindings` in 054.2 |
| Tests and acceptance of the preset | SPEC-051, §11/§13 | standard tests in 054 |
| UI preset | SPEC-051, §8/§9 | the Technical Standards tab in 054 |

After the move SPEC-051 holds only the boundary: “the Ukrainian standard is SPEC-054”, without
the preset data. The only source of the Ukrainian data is 054; 051 only refers to it.

## 0.2. What 054 does not duplicate

| Layer | Owner | What 054 takes |
|---|---|---|
| Standards engine, `StandardDefinition`, lock, adoption, `.bimstd` | SPEC-040/#707 | uses it and extends it with type fields |
| `SectionType`, `ElevationType`, `Heading`, `Numbering`, `bindings` | SPEC-051 | uses as it is |
| `LevelType`, `SpotElevationType`, units, markers, `rectangle` | #703 | uses as it is |
| Annotation families, `marks`, `bounds`, `Label`, `{Parameter}` | #600 | uses for `UA – ... Head` in 054.2 |
| Ukrainian data, letters, units, marks, sheets, weights, text | 054 | adds |

## 0.3. Actual state (update)

Implemented on branch `tz-054`, PR: <https://github.com/IPedrax/BIMCraft/pull/740>.

| What | Where |
|---|---|
| `TechnicalStandard::Ua`, aliases, sheets/margins, weights, styles, dimensions | `crates/core/src/standards.rs` |
| Ukrainian data, types, families, the form 3 title block | `crates/core/src/standards/ua.rs` |
| `StandardDefinition`: `section_types`, `elevation_types`, `text_types`, `annotation_families`, `title_block_name`, `title_block` | `crates/core/src/standards.rs` |
| Apply, adoption, lock, `standard_differs`, `custom_standard` | `crates/core/src/model.rs`, `crates/core/src/commands.rs` |
| Form 3 title block, sheet fallback and `PAPER` | `crates/core/src/titleblock.rs`, `crates/core/src/sheet.rs`, `ua.rs` |
| UI Technical Standards, the Dimensions & Annotations tab | `crates/ui-egui/src/standards.rs` |
| Every title-block field on a sheet in Properties | `crates/ui-egui/src/properties.rs` |
| Text wrapping inside a cell | `titleblock::Text.wrap` + `ua.rs` |
| Tests | `crates/core/src/standards/ua.rs`, `crates/core/src/tests.rs` |

Changes against the first edition of the SPEC:

- the preset name and `StandardDefinition.name` are **Latin only**:
  `UA — DSTU B A.2.4-4:2009 (Ukraine)` and
  `DSTU B A.2.4-4:2009 — SPDB. Basic requirements for design and working documentation`;
  Ukrainian text remains in `references`, `description` and the governing body;
- the built-in title block is **form 3** (not form 1): 185 × 55, left part 65, right part 120,
  rows 10/15/10/15/5, boxes 1–4, 6–9, 10–13, 14–19, 26–27;
- all 14 form 3 fields have `Scope::Sheet` and are filled on each sheet; the automatic title-block
  parameters (`PROJECT`, `PROJECT_NUMBER`, `BUILDING`, `ORGANIZATION`, `SHEET_NAME`,
  `SHEET_INDEX`, `SHEET_COUNT`, `PAPER`) may be overridden on the sheet, and an empty field
  shows the project/automatic value;
- every title-block label is Ukrainian, including `Копіював` (not `Копировал`);
- texts with fields have `wrap: [width, height]`, wrap their words and shrink until the block
  fits the cell;
- a new automatic field, `PAPER`, was added;
- the UI shows `title_block` in the `standard` report, and every title-block field in sheet
  Properties.

Local checks performed: `cargo fmt --check`, `cargo check --workspace`,
`cargo clippy --workspace -- -D warnings`, `cargo i18n check`. Tests were not run locally by the
project rule; CI runs them on the PR.

## 1. The problem

1. `TechnicalStandard` already has NBR, ISO, ANSI, EU and JIS, but **no Ukrainian standard**.
2. The Ukrainian preset lived in SPEC-051 as `heading_preset`: it created four types, but
   - it was not a standard: it did not lock the types, had no adoption and did not travel in
     `.bimstd`;
   - it did not own sheets, line weights, object styles, text types or the dimension type;
   - it did not move existing sections/elevations/levels/spot elevations to its types;
   - it was not visible in Technical Standards as a preset.
3. Ukrainian construction drawings require consistent:
   - A4–A0 formats, margins and the title block;
   - line weights and object styles;
   - text types and dimensions;
   - section heads (`1—1`), elevation heads (`А—А`), levels (`±0.000`) and spot elevations
     (a frame);
   - units and precision (metres, 3 places) for levels and spot elevations.
4. A **built-in Ukrainian Technical Standard** is needed, one that can be applied, locked,
   copied, edited and exchanged as `.bimstd` — not a set of scattered types.

## 2. Goals

1. Add `TechnicalStandard::Ua` in `standards.rs`: code `ua`, built-in, read-only.
2. Extend `StandardDefinition` with:
   - `section_types`, `elevation_types`, `section_type_name`, `elevation_type_name`;
   - `text_types`, `text_type_name`;
   - `annotation_families` (054.2, after #600).
3. Fill in the Ukrainian data: references, region, governing body, projection, units, sheets,
   margins, title block, line weights, object styles, text types, the dimension type, section/
   elevation types, level/spot types, families and bindings.
4. Applying the standard materializes the types and settings in the project; the built-in form 3
   title block is substituted for a sheet that has not chosen its own; the lock forbids changing
   the types and the title block under the built-in standard.
5. Adoption moves existing sections, elevations, levels and spot elevations to the adopted types;
   new elements without a type receive them.
6. A project's own copy (`custom_standard`) receives unique names `<name> – Section`,
   `<name> – Elevation`, `<name> – Text 2.5`, `<name> – Level Head`, `<name> – Spot Elevation`;
   edits are written to both the project and the definition; `.bimstd` carries everything.
7. UI: the Ukrainian preset in Technical Standards, the **Dimensions & Annotations** tab with
   section/elevation/level/spot/text types, the title block's name and size, previews, Duplicate,
   Apply/OK, adoption.
8. Compatibility: old projects and other standards do not change; `FORMAT` is not bumped.
9. Tests, i18n, documentation, module maps.

## 3. Non-goals

- Do not implement the standards engine, the lock, adoption or `.bimstd`: that is SPEC-040/#707.
- Do not implement section/elevation types, `Heading`, numbering or `bindings`: that is SPEC-051.
- Do not implement level/spot types, units, markers or `rectangle`: that is #703.
- Do not implement annotation families: that is #600. 054.2 only includes the Ukrainian families
  as standard data and binds them.
- Do not certify the standard or attest every number: it is a preset, values are checked against
  the DSTU.
- Do not add a global standards library: exchange only through `.bimstd`.
- Do not change building codes, IFC, 3D, schedules or specifications.
- Do not make a view title on a sheet (`Viewport` title), the additional boxes 20–23 or the change
  table above the title block: 054 defines the form 3 title block itself (185 × 55) and its
  boxes, but not the view title or the complete set of additional boxes; forms 5/6 for text
  documents are a later release.
- Do not make the first release of the standard for MEP symbols, electrical or every discipline:
  the focus is annotations, heads, units, sheets, weights, text, dimensions and the title block.
- Do not renumber existing sections/elevations in bulk: adoption changes the type, not the number.
- Do not change the format of level/spot labels: 039/#703; 054 sets the types' values.
- Do not add new `TechnicalStandard` variants other than `Ua`.

## 3.1. Merge order

```text
#646 → #703 → #707 (SPEC-040) → 051.1 → 054.1 (Ukrainian standard without families)
                                      ↘ 051.2 → #600 → 054.2 (Ukrainian families and bindings)
```

- #707 already sits on #703/#646.
- 051.1 sits on #703; 051.2 on #600.
- 054.1 does not depend on #600: its types use the built-in heads, families are `None`.
- 054.2 includes `annotation_families` and bindings; it does not start without #600.
- If 054 is one PR, commits go 054.1 → 054.2; 054.1 is not blocked on #600.

## 4. Key decision

**The Ukrainian standard is an ordinary `TechnicalStandard::Ua` with a complete
`StandardDefinition`; its types and settings are materialized on apply, locked under the built-in
standard and moved by adoption. Head families are standard data, not a separate preset.**

### 4.1. Extending `StandardDefinition`

```rust
pub struct StandardDefinition {
    // SPEC-040/#707 fields: name, base, region, governing_body, references, description,
    // projection, default_units, sheets, line_weights, object_styles, dimension_style,
    // dimension_type_name, dimension_type, level_type_name, spot_type_name,
    // level_heads, spot_elevations.

    /// Section types the standard owns.
    #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
    pub section_types: BTreeMap<String, crate::headings::SectionType>,
    /// Elevation types the standard owns.
    #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
    pub elevation_types: BTreeMap<String, crate::headings::ElevationType>,
    /// The adopted section type.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub section_type_name: Option<String>,
    /// The adopted elevation type.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub elevation_type_name: Option<String>,

    /// Text types the standard owns.
    #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
    pub text_types: BTreeMap<String, crate::text::TextType>,
    /// The adopted text type for annotations and dimensions.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub text_type_name: Option<String>,

    /// Ukrainian annotation families for the heads: 054.2 only, after #600.
    /// 054.1 has no field, so 054.1 builds without `family::annotation`.
    #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
    pub annotation_families: BTreeMap<String, crate::family::Family>,

    /// The name of the title block the standard owns.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub title_block_name: Option<String>,
    /// The form 3 title block: a 185 × 55 box, its lines, texts and fields.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub title_block: Option<crate::titleblock::TitleBlock>,
}
```

`annotation_families` is the 054.2 field. If 054 is one PR after #600, the field is added at once;
if 054.1 lands earlier, the field and the `family::annotation` code do not appear before 054.2.

- `section_types`/`elevation_types` are the same kind of map as `level_heads`/`spot_elevations`
  in SPEC-040; the standard owns one adopted type of each kind.
- `section_type_name`/`elevation_type_name` are the adopted names; with `None`, the first in the
  map.
- `text_types` are the standard's text types; `text_type_name` is the adopted one for annotations
  and dimensions.
- `annotation_families` are `Category::Annotation` families from #600; the key is the family
  name, the value a `Family`. 054.1 has no field; 054.2 adds and fills it.
- `title_block_name`/`title_block` are the standard's title block; `title_block` is an ordinary
  `crate::titleblock::TitleBlock`, so its boxes, lines and fields are edited with the same
  structures as a project's title blocks.
- `serde(default)` and `skip_serializing_if` keep old `.bimc` and `.bimstd` files readable.

### 4.2. Adopted types and helpers

```rust
impl StandardDefinition {
    pub fn adopted_section_type(&self) -> Option<(&String, &SectionType)>;
    pub fn adopted_elevation_type(&self) -> Option<(&String, &ElevationType)>;
    pub fn adopted_text_type(&self) -> Option<(&String, &TextType)>;
    pub fn adopted_title_block(&self) -> Option<(&str, &TitleBlock)>;
}
```

- By name, else the first in the map; an empty map gives `None`.
- `Model::standard_section_type_name()`, `standard_elevation_type_name()`,
  `standard_text_type_name()` — for the lock, adoption and the UI.

### 4.3. What remains from SPEC-040

- `Model.standards`, `Model.standard`, `Model.adopt_dimension_types`, `standard_locked`,
  `standard_definition`, `standard_margins`, `standard_differs`, `apply_standard`.
- `Kind::Standard`, `MAX_STANDARDS`, `.bimstd` export/import.
- The lock on pens, styles, margins/title block, the dimension type, levels and spot elevations.
- 054 extends the lock and adoption to `section_type`, `elevation_type`, `text_type`.

## 5. Stage A. Model and built-in data

### 5.1. `TechnicalStandard::Ua`

In `crates/core/src/standards.rs`:

- the `Ua` variant with `#[serde(rename = "ua")]`;
- `ALL` — 6 items, `Ua` last; `BUILTIN_DEFINITIONS` — 6; `index()` handles `Ua`;
- `code()` — `"ua"`;
- `from_code()` — `"ua" | "dstu" | "ukraine" | "ukr" | "дсту" | "ДСТУ"`; if the code is lowercased
  with ASCII only, replace it with `to_lowercase()` or add both cases;
- `label()` — `"UA — DSTU B A.2.4-4:2009 (Ukraine)"`;
- `short_name()` — `"UA"`;
- `name()` — `"DSTU B A.2.4-4:2009 — SPDB. Basic requirements for design and working documentation"`;
- `region()` — `"Ukraine"`;
- `governing_body()` — `"Мінрегіон України / ДП «УкрНДІпроект»"` (verify the exact name during
  implementation; a `source` field);
- `reference_standards()` — the list from §9.1;
- `description()` — a short description of the Ukrainian preset;
- `projection_method()` — `ProjectionMethod::FirstAngle`;
- `default_units()` — `Units::Millimetres`;
- `sheet_sizes()` — A0–A4;
- `sheet_margins(size)` — §9.2;
- `line_weights(units)` — §9.3;
- `object_styles()` — §9.4;
- `dimension_style()` — §9.6.

### 5.2. `build_definition`

`TechnicalStandard::Ua::build_definition()` fills:

- common fields: `name`, `region`, `governing_body`, `references`, `description`, `projection`,
  `default_units`, `sheets`, `line_weights`, `object_styles`, `dimension_style`;
- `dimension_type_name: Some("UA – Standard")`, `dimension_type: Some(style.dimension_type())`;
- `level_type_name: Some("UA – Level Head")`, `spot_type_name: Some("UA – Spot Elevation")`;
- `level_heads: BTreeMap::from([("UA – Level Head", ...)])`;
- `spot_elevations: BTreeMap::from([("UA – Spot Elevation", ...)])`;
- `section_types: BTreeMap::from([("UA – Section", ...)])`;
- `elevation_types: BTreeMap::from([("UA – Elevation", ...)])`;
- `section_type_name: Some("UA – Section")`,
  `elevation_type_name: Some("UA – Elevation")`;
- `text_types` and `text_type_name` — §9.5;
- `title_block_name: Some("UA – Title Block")` and `title_block: Some(ua::title_block())` —
  form 3 in §9.2.1;
- `annotation_families` — appears and is filled in 054.2; 054.1 has no field.

### 5.3. `StandardDefinition::check`

In addition to SPEC-040:

- `section_types`/`elevation_types` no more than `crate::headings::MAX_TYPES`; every type passes
  `check`.
- `section_type_name`/`elevation_type_name`, when set, exist in their maps.
- `text_types` no more than `crate::text::MAX_TYPES` (if there is no such limit — `1000`); every
  `TextType` is checked with the existing text check.
- `text_type_name`, when set, exists in `text_types`.
- `annotation_families` (054.2): every family is `Category::Annotation`, passes
  `family::annotation::check`, and its key matches `Family.name`; parameters and `Label` are
  checked by #600; `heading.family` in types refers to an existing family.
- `level_heads`/`spot_elevations` with `Heading` pass the 051 check, including `bindings`.
- `title_block_name` and `title_block` are both set or both absent; `TitleBlock::check` validates
  the 185 × 55 box, lines, texts, fields and automatic keys (`PAPER` was added).
- All texts are one line, without control characters; type names are unique.

### 5.4. `Model` and the library

- `Model.standards` and `Kind::Standard` already exist; no new kinds.
- `Model::check`:
  - the active standard resolves;
  - for an active standard of the project's, the adopted `SectionType`/`ElevationType`/`TextType`
    exist in the project;
  - with adoption, every `Section`/`Elevation` uses the adopted types;
  - with adoption, levels/spots use the adopted types (as in SPEC-040);
  - `annotation_families` and `heading.family` resolve;
  - the active own standard's `title_block` passes `TitleBlock::check`;
  - deleting a standard named by `base.custom` is an error.
- `copy_definition` and `lib_refs_mut` update the names of the new types, families and the title
  block; title-block logos are references to project pictures.

## 6. Stage B. Applying, adoption and the lock

### 6.1. `apply_standard`

Extend the existing `apply_standard`:

- `annotation_types`:
  - insert `level_heads`, `spot_elevations`, `section_types`, `elevation_types`, `text_types`;
  - write the adopted names;
  - do not overwrite another standard's types with the same names without an explicit
    `overwrite`; on a conflict — an error naming the type (see §14).
- `dimension_types` (adoption):
  - write the adopted dimension type;
  - write the adopted `Level Head`/`Spot Elevation` (as SPEC-040);
  - write the adopted `Section`/`Elevation`;
  - move every existing `Section`/`Elevation` to the adopted types;
  - set `adopt_dimension_types: true`.
- `title_block`:
  - the form 3 title block is not copied into `Model.title_blocks`: `Model::title_block_of`
    returns it when the sheet has not named its own title block and the project has no own title
    block for that paper;
  - a project that has its own title block for the paper keeps it;
  - the built-in title block is read-only; a project's own copy edits `title_block` through
    `custom_standard`.
- `units`:
  - `default_units` is a hint; `adapt_units` may write `Model.units`; units are not locked
    (SPEC-040).
- `annotation_families` (054.2):
  - create families that do not exist;
  - if a family with the same name already exists and does not belong to the standard, do not
    overwrite it; warn;
  - if it belongs to the standard, update it;
  - type `heading.family` refers to families by name.

### 6.2. Adoption

- The historical `Model.adopt_dimension_types` flag is extended: it governs the
  **Dimensions & Annotations** block, including `Section`/`Elevation`.
- The UI label is **Adopt Dimensions & Annotations**; the file keeps the flag's name.
- With adoption on:
  - new `section`/`elevation` without `type` get `UA – Section`/`UA – Elevation`;
  - new `level`/`spot` without `type` get `UA – Level Head`/`UA – Spot Elevation`;
  - `modify {type}` to another type — an error mentioning Adopt;
  - `Model::check` forbids another type on existing elements;
  - `section_type`/`elevation_type`/`level_type`/`spot_elevation_type`/`text_type` — writes are
    forbidden; reads and lists work.
- Turning adoption off lifts the lock; the types remain the project's.
- Old projects with `adopt_dimension_types: false` do not change.
- A project with `adopt_dimension_types: true` but no `section_type_name` in the standard does not
  require section types: the check looks only at the names that are set.

### 6.3. The lock under built-in `UA`

Under the active built-in `TechnicalStandard::Ua` the following are forbidden:

- `line_weights`, `object_styles`, `sheets` — as in SPEC-040;
- `dimension_type`, `level_type`, `spot_elevation_type` — as in SPEC-040;
- `section_type`, `elevation_type`, `text_type` — new in 054;
- `title_block` — the standard's title block is read-only; its form and fields are changed in a
  project's own copy;
- `custom_standard` — allowed (creates a copy);
- `standard {set}` — allowed;
- `units` — allowed (SPEC-040).

Messages name the standard, the type and the way out:

```text
custom_standard {name: "UA — office", like: "ua", from_project: true, set: true}
standard {"adopt_dimension_types": false}
```

### 6.4. `standard_differs`

Add to the comparison:

- `section_types`, `elevation_types`, `text_types`;
- `annotation_families` (054.2);
- the adopted names.

A difference is not a `Model::check` error; the UI offers Duplicate/Apply.

## 7. Stage C. Commands

### 7.1. `standard`

- `set: "ua"` — apply the Ukrainian standard.
- Extend the report with:
  - `section_type`, `elevation_type`, `text_type`;
  - `owned` for the new types;
  - `differs` includes the new maps;
  - `families` — the Ukrainian family names (054.2);
  - `title_block` — `{name, width, height}` of the Ukrainian title block.
- `adopt_dimension_types` — a lasting flag; without the parameter it is kept.
- `adapt_all` includes `adapt_annotation_types` (types from 051/703/054), but not adoption.
- `info`/`inspect` shows `standard`, `custom`, `adopt_dimension_types`, `section_type`,
  `elevation_type`, `text_type`.

### 7.2. `custom_standard`

- `like: "ua"` — create a copy of the Ukrainian standard.
- Names of the new types:
  - `<name> – Section`;
  - `<name> – Elevation`;
  - `<name> – Level Head`;
  - `<name> – Spot Elevation`;
  - `<name> – Standard` (the dimension type);
  - `<name> – Text 2.5`, `<name> – Text 3.5`, … (text types);
  - `<name> – Title Block` (the title block).
- `from_project: true` — the adopted types are taken from the project, including
  sections/elevations/text.
- Editing fields — as in `StandardDefinition`, including the new maps and `title_block`.
- `rename` updates the type names, the title block and the `heading.family` /
  `annotation_families` references.
- `delete` of the active standard and of a standard named by `base.custom` is forbidden.
- `set: true` applies the copy immediately.

### 7.3. `.bimstd`

- The format stays `"bimcraft-standard"`, `version: 1`.
- The new fields are optional; an old file is read.
- Export/import carry `section_types`, `elevation_types`, `text_types`, `annotation_families`,
  `title_block_name`/`title_block`, the adopted names and `Heading` with `bindings`.
- Import checks `StandardDefinition::check`; the name does not match a built-in code/alias;
  `replace`/`set` — as in SPEC-040.

### 7.4. Types and new elements

- `section_type`/`elevation_type`:
  - without `name` — the list `{types, fonts, families}`;
  - `owned: true|false` — whether the type belongs to the active standard;
  - under the built-in standard/adoption writes are forbidden; reading and choosing are allowed.
- `text_type`:
  - under built-in `UA` writes are forbidden; listing/reading work;
  - `owned` — whether the type belongs to the standard.
- `level_type`/`spot_elevation_type` — as in SPEC-040, with `Heading`/`bindings` from 051/054.
- `section`/`elevation` without `type` take the adopted type under adoption.
- `modify {ids, type}` to another type — a `Model::check` error mentioning Adopt.
- `hostile_params` covers the new payloads: `section_type`, `elevation_type`, `text_type`,
  `annotation_families`, `title_block`, `bindings`, an unknown standard, another standard's type.

## 8. Stage D. Interface

### 8.1. Technical Standards

- In the preset list — `UA — DSTU B A.2.4-4:2009 (Ukraine)`.
- Selecting it shows:
  - region, governing body, references, projection, units;
  - sheet formats/margins/title block;
  - line weights and object styles;
  - text types;
  - the dimension type, level/spot/section/elevation types;
  - the form 3 title block: its name and 185 × 55 mm;
  - the head families (054.2).
- Under the built-in UA — read-only; **Duplicate** creates a project's own copy, **Apply/OK**
  applies it.
- Escape closes without saving; Up/Down switch presets; the preview shows a negative, a zero and
  a positive value.

### 8.2. Dimensions & Annotations

The tab shows and edits (in a project's own copy):

- **Dimension** — `UA – Standard`;
- **Level Head** — `UA – Level Head`, preview `±0.000`;
- **Spot Elevation** — `UA – Spot Elevation`, preview `+3.600` in a frame;
- **Section Head** — `UA – Section`, preview `1—1`;
- **Elevation Head** — `UA – Elevation`, preview `А—А`;
- **Text Types** — `UA – 2.5`, `UA – 3.5`, `UA – 5.0`, `UA – 7.0`, `UA – 10.0`;
- **Title Block** — `UA – Title Block`, 185 × 55 mm, form 3; all its fields are on the sheet in
  Properties, including the automatic substitutions;
- **Annotation Families** — `UA – Section Head`, `UA – Elevation Head`,
  `UA – Level Head`, `UA – Spot Head` (054.2);
- **Adopt Dimensions & Annotations** — the adoption flag;
- `owned` — the type belongs to the standard.

### 8.3. Type Properties and Project Browser

- Under built-in UA the types are read-only; the dialog leads to Duplicate.
- The Type Selector shows `UA – ...` types.
- `sectiontypes.rs`/`leveltypes.rs`/`properties.rs` use the existing read-only mode of
  SPEC-040/051/703.
- One Undo step for applying/editing the standard; the selection is not cleared.

## 9. Normative content of the Ukrainian standard

All values are a **starting point of the preset**, not an attestation of the normative document.
During implementation each group is checked against the DSTU; the standard's data holds a
`source`.

### 9.1. Identity and references

| Field | Value |
|---|---|
| Code | `ua` |
| Preset display name | `UA — DSTU B A.2.4-4:2009 (Ukraine)` |
| Aliases | `dstu`, `ukraine`, `ukr`, `дсту` |
| Short name | `UA` |
| Name (Latin only) | `DSTU B A.2.4-4:2009 — SPDB. Basic requirements for design and working documentation` |
| Region | `Ukraine` |
| Governing body | `Мінрегіон України / ДП «УкрНДІпроект»` (verify) |
| Projection | `FirstAngle` |
| Project units | `Units::Millimetres` |

The `references` checked during implementation:

- `ДСТУ Б А.2.4-4:2009: СПДБ. Основні вимоги до проектної та робочої документації`;
- `ДСТУ Б А.2.4-7:2009: СПДБ. Правила виконання архітектурно-будівельних робочих креслень`;
- `ДСТУ Б А.2.4-6:2009: СПДБ. Правила виконання конструктивних креслень`;
- `ДСТУ Б А.2.4-10:2009: СПДБ. Правила виконання специфікацій`;
- `ДБН А.2.2-3:2014: Склад та зміст проектної документації на будівництво`.

The exact titles and current editions are fixed in the standard's data; in this SPEC they are
starting points.

### 9.2. Sheets, margins and the title block

| Parameter | Value |
|---|---|
| Formats | A0, A1, A2, A3, A4 |
| Left margin | 20 mm (filing) |
| Top/right/bottom | 5 mm |
| Title block | 185 × 55 mm, form 3 (§9.2.1) |
| Folding marks | A0–A3 — yes, A4 — no |

The numbers are checked by `SheetMargins::least_paper` and a test: the title block fits an A4 with
20/5/5/5 margins. If the DSTU requires other margins or a title block, only the `sheet_margins`
data changes, not the code.

### 9.2.1. The basic title block, form 3

Source: `ДСТУ Б А.2.4-4:2009`, appendix Д, form 3 — “Основний напис та додаткові графи до нього
для аркушів основних комплектів робочих креслень” (the basic inscription and its additional
boxes for sheets of main sets of working drawings). Form 3 is chosen as the title block for
construction drawings; forms 4–6 (products and text documents) are not in the first release.

The data is an ordinary `crate::titleblock::TitleBlock` named `UA – Title Block`, not a separate
engine. Geometry in mm from the title block's bottom left corner:

| Part | Size |
|---|---|
| Box | 185 × 55 |
| Right part | 120 (x = 65…185) |
| Left part | 65 (x = 0…65) |
| Left-part columns | 10, 10, 10, 10, 15, 10 |
| Right-part rows | 10, 15, 10, 15, 5 |
| Row 3 | 70 (box 3) + 15 (stage) + 15 (sheet) + 20 (sheets) |
| Row 4 | 70 (box 4) + 50 (box 9) |
| Left table | 5 mm rows; boxes 14–19 above, 10–13 below |

Boxes and fields:

| Box | What | Key/substitution |
|---|---|---|
| 1 | Document designation | `{PROJECT_NUMBER}` |
| 2 | Object name | `{PROJECT}` |
| 3 | Building name | `{BUILDING}` |
| 4 | Names of the images | `{SHEET_NAME}` |
| 6 | Stage | `{STAGE}`, default `Р` |
| 7 | Sheet number | `{SHEET_INDEX}` |
| 8 | Total sheets | `{SHEET_COUNT}` |
| 9 | Organization | `{ORGANIZATION}` |
| 10–13 | Developed/checked/norm control/approved: name, signature, date | `DEVELOPED_*`, `CHECKED_*`, `NORMCHECK_*`, `APPROVED_*` |
| 14–19 | Change table: `Зм.`, `Кільк.`, `Арк.`, `№док.`, `Підп.`, `Дата` | headings; change rows are additional boxes |
| 26 | Copied by | `{COPIED_BY}` |
| 27 | Paper | `{PAPER}` |

Rules:

- the outer box and the main dividers use `Pen::BORDER`, the inner lines `Pen::PROJECTION`, and
  the divider between a signature and a stage value `Pen::FINE`;
- the font is `BIMCraft Lettering`, as with the standard's text types;
- every data text has a `wrap: [width, height]` box: words wrap to the width, the size shrinks
  until the block fits the height, and a word wider than the cell is split between characters;
- every form 3 label is Ukrainian (`Стадія`, `Аркуш`, `Аркушів`, `Розробив`, `Перевірив`,
  `Н. контр.`, `Затв.`, `Копіював`, `Формат`), not Russian;
- every title-block field is filled on the sheet in Properties: the 14 form 3 fields (`STAGE`,
  `DEVELOPED_*`, `CHECKED_*`, `NORMCHECK_*`, `APPROVED_*`, `COPIED_BY`) plus the automatic
  parameters the title block names (`PROJECT`, `PROJECT_NUMBER`, `BUILDING`, `ORGANIZATION`,
  `SHEET_NAME`, `SHEET_INDEX`, `SHEET_COUNT`, `PAPER`); an empty field shows the project/automatic
  value;
- `PAPER` is a new automatic field: the sheet's paper (`A0`…`A4`, `ANSI D`, …);
- the additional boxes 20–23 and the change table **above** the title block are not in the first
  release;
- if a sheet names a project title block, or the project has its own title block for that paper,
  that one is drawn; the standard's title block is only the default fallback;
- the built-in title block is read-only; in a project's own copy it is edited through
  `custom_standard` (`title_block_name`, `title_block`).

### 9.3. Line weights

Starting series, mm on paper: `0.18`, `0.25`, `0.35`, `0.50`, `0.70`, `1.00`, `1.40`.

| Role | Thickness, mm | Pen |
|---|---|---|
| Thin (dimensions, text, grids, levels) | 0.18 | `Pen::nearest(0.18)` |
| Medium (doors, windows, railings, stairs) | 0.25–0.35 | `Pen::nearest(0.25)`/`Pen::nearest(0.35)` |
| Main (walls, floors, roofs cut) | 0.50–0.70 | `Pen::nearest(0.50)`/`Pen::nearest(0.70)` |
| Heavy (columns, structural) | 0.70–1.00 | `Pen::nearest(0.70)`/`Pen::nearest(1.00)` |
| Heaviest (accents) | 1.40 | `Pen::nearest(1.40)` |

`LineWeights` is built from `LineWeights::default_for(Millimetres)` with the Ukrainian series;
every row is checked through `Pen::mm()` so the data holds no “magic” numbers. The model columns
are for scales 1:10, 1:20, 1:50, 1:100, 1:200, 1:500; the annotation column is the same series.

### 9.4. Object styles

Starting `ObjectStyle { cut, projection }` table (mm → `Pen::nearest`):

| Category | cut | projection |
|---|---|---|
| `wall` | 0.50 | 0.35 |
| `column` | 0.70 | 0.35 |
| `floor` | 0.50 | 0.18 |
| `roof` | 0.50 | 0.18 |
| `ceiling` | 0.35 | 0.18 |
| `door` | 0.25 | 0.25 |
| `window` | 0.25 | 0.25 |
| `stair` | 0.35 | 0.25 |
| `railing` | 0.25 | 0.25 |
| `grid` | 0.18 | 0.18 |
| `level` | 0.18 | 0.18 |
| `section`/`elevation` | 0.25 | 0.18 |
| `dimension` | 0.18 | 0.18 |
| `text` | 0.18 | 0.18 |
| `furniture`/`plumbing`/`equipment` | 0.18 | 0.18 |

The values are checked against the DSTU; the data changes, not the code.

### 9.5. Text types

| Name | Font | Size, mm | Width | Colour |
|---|---|---|---|---|
| `UA – 2.5` | `BIMCraft Lettering` | 2.5 | 1.0 | black |
| `UA – 3.5` | `BIMCraft Lettering` | 3.5 | 1.0 | black |
| `UA – 5.0` | `BIMCraft Lettering` | 5.0 | 1.0 | black |
| `UA – 7.0` | `BIMCraft Lettering` | 7.0 | 1.0 | black |
| `UA – 10.0` | `BIMCraft Lettering` | 10.0 | 1.0 | black |

`text_type_name = "UA – 2.5"` for annotations and dimensions. The font is the single-stroke
`BIMCraft Lettering`; if the DSTU requires another font, that is the type's data, not the code.
The 2.5 mm height is a starting value.

### 9.6. Dimension type

`DimensionStyle`:

| Field | Value |
|---|---|
| `terminator` | `Terminator::Tick45` |
| `text_placement` | `TextPlacement::AboveLine` |
| `witness_overshoot_mm` | 2.0 |
| `witness_gap_mm` | 1.0 |
| `text_height_mm` | 2.5 |

`dimension_type_name = "UA – Standard"`; `dimension_type = style.dimension_type()`. Dimension
units are millimetres; precision/places are SPEC-039/#646, 054 does not rewrite them.

### 9.7. Section and elevation types

#### `UA – Section`

| Field | Value |
|---|---|
| `start_marker` | `Flag` |
| `end_marker` | `Tick` |
| `heading.label` | `"{number}"` |
| `heading.text_offset` | `[0, 0]` (verify against the DSTU) |
| `numbering.mode` | `Auto` |
| `numbering.style` | `Arabic` |
| `numbering.separator` | `"—"` |
| `numbering.prefix`/`suffix` | `""` |
| `numbering.exclude` | `[]` |
| `font`/`text_size` | `BIMCraft Lettering` / 2.5 |
| `heading.family` | `UA – Section Head` (054.2), else `None` |
| `heading.family.bindings` | `Title ← {name}`, `Mark ← {number}` |

`1—1` is the section's designation: the same number at both ends of the line. In the type,
`label: "{number}"`, and the line between the ends supplies the dash. Do not use
`label: "{number}—{number}"`, or each end would read `1—1`.

#### `UA – Elevation`

| Field | Value |
|---|---|
| `marker` | `CircleFlag` |
| `heading.label` | `"{number}"` |
| `numbering.mode` | `Auto` |
| `numbering.style` | `CyrillicUpper` |
| `numbering.separator` | `"—"` |
| `numbering.exclude` | `З`, `Й`, `О`, `Ч`, `Ь`, `Ы`, `Ъ` — start; verify against the DSTU |
| `font`/`text_size` | `BIMCraft Lettering` / 2.5 |
| `heading.family` | `UA – Elevation Head` (054.2), else `None` |
| `heading.family.bindings` | `Title ← {name}`, `Mark ← {number}` |

`А—А` works the same way: the same letter at both ends. The letters `Ґ`, `Є`, `І`, `Ї` are not
excluded if the DSTU allows them; the exclusion list is standard data.

### 9.8. Level and spot elevation types

`heading`/`bindings` on levels and spot elevations are 054.2. 054.1 uses the built-in markers and
text from #703 without a family.

#### `UA – Level Head`

| Field | Value |
|---|---|
| `units` | `Metres` |
| `decimals` | 3 |
| `show_name` | `true` |
| `symbol` | `Triangle` |
| `font`/`text_size` | `BIMCraft Lettering` / 2.5 |
| `heading.label` | `None` — the name and value from #703 |
| `heading.family` | `UA – Level Head` (054.2), else `None` |
| `heading.family.bindings` | `Name ← {name}`, `Elevation ← {value}` |

Signs are `Model.signs` #646; the level shows `±0.000`. `SpotElevationSymbol` does not change.

#### `UA – Spot Elevation`

| Field | Value |
|---|---|
| `units` | `Metres` |
| `decimals` | 3 |
| `symbol` | `Rectangle` — the #703 frame |
| `font`/`text_size` | `BIMCraft Lettering` / 2.5 |
| `heading.label` | `None` or `"{value}"` |
| `heading.family` | `UA – Spot Head` (054.2), else `None` |
| `heading.family.bindings` | `Value ← {value}` |

The frame is only `SpotElevationSymbol::Rectangle` from #703; 054 introduces no second symbol. If
a family is set, the family draws the frame and the built-in frame is not drawn.

### 9.9. Annotation families and bindings (054.2)

Four `Category::Annotation` families:

| Family | Instance text parameters | `Label` | Bindings |
|---|---|---|---|
| `UA – Section Head` | `Title`, `Mark` | `{Title}`, `{Mark}` | `Title ← {name}`, `Mark ← {number}` |
| `UA – Elevation Head` | `Title`, `Mark` | `{Title}`, `{Mark}` | `Title ← {name}`, `Mark ← {number}` |
| `UA – Level Head` | `Name`, `Elevation` | `{Name}`, `{Elevation}` | `Name ← {name}`, `Elevation ← {value}` |
| `UA – Spot Head` | `Value` | `{Value}` | `Value ← {value}` |

Rules:

- Families are standard data (`crates/core/src/data/standards/ua/*.json` or the table in
  `standards/ua.rs`), with a `source`; this is not a new engine.
- Parameters are `instance: true`, `kind: "text"`; `Label` reads `{Param}` (#600).
- On applying the standard:
  - families that do not exist are created;
  - a family with the same name but another owner (not the standard's) is not overwritten;
    a warning is given;
  - the standard's own family is updated.
- If #600 is not merged, 054.1 leaves `heading.family: None` and draws the built-in heads; 054.2
  includes the families.
- Bindings are instance text parameters only; numbers/lengths use `params`; the validation rules
  are 051 §4.6.
- A family can be replaced with a project's own: the head type refers by name; if a parameter is
  renamed, `Model::check` asks to re-link the binding.

### 9.10. What is not in the first release

- The additional boxes 20–23 and the change table above the title block are a separate task; the
  form 3 title block itself (§9.2.1) is included.
- Forms 5/6 (text documents) and form 4 (products) are later releases; the first release is form 3
  for main sets of working drawings.
- Specifications, statements, tables, MEP symbols and electrical are later releases of the
  standard.
- Bulk renumbering of existing sections/elevations.
- Certification of the values against the DSTU; the first release is a preset with verifiable
  data.

## 10. Compatibility and migration

- `FORMAT` is not bumped: the new `StandardDefinition` fields are additive.
- `.bimstd` version 1 reads old files; the new fields are optional.
- Old projects without a standard work as before; choosing UA changes nothing until Apply.
- The other built-in standards (NBR, ISO, ANSI, EU, JIS) do not change.
- An old `adopt_dimension_types: true` without the new adopted names does not require section/
  elevation types.
- Applying UA writes types by name; a conflict with another type of the same name is an error
  naming the type, not a silent replacement.
- A project's own copy is edited; editing the active standard writes to both the project and the
  definition.
- The standard's title block is substituted only for a sheet without its own; a project with its
  own title block for the paper does not change. Old files without `title_block` are read.
- `.bimt` carries the standard's types as ordinary project types; `.bimstd` carries the standard
  itself and its title block.
- IFC, 3D, schedules, specifications and building codes do not change.
- `hostile_params` and read-only sessions: changing commands refuse automatically.

## 11. Test plans

### 11.1. The built-in standard

1. `TechnicalStandard::Ua` is in `ALL`; `BUILTIN_DEFINITIONS` has the same size; `index()` does not
   panic; `code()/from_code()` understand `ua`, `dstu`, `ukraine`, `ukr`, `дсту`.
2. `TechnicalStandard::Ua.definition().check()` is green; the metadata (name, region, governing
   body, references, projection, default_units) is filled.
3. Sheets A0–A4, margins 20/5/5/5, title block 185×55, folding A0–A3; `least_paper` passes.
4. Line weights and object styles: every row gives a `Pen::mm()` within the series; no invalid
   pen.
5. Text types `UA – 2.5`…`UA – 10.0`: font, size, width, colour; `text_type_name` exists.
6. `UA – Standard`: `Tick45`, `AboveLine`, 2.5/1.0/2.0, `dimension_type` builds.
7. `UA – Section`/`UA – Elevation`: markers, numbering, letters, separator, `label`, `heading`,
   `bindings`.
8. `UA – Level Head`/`UA – Spot Elevation`: metres/3, `Triangle`/`Rectangle`, `show_name`,
   `heading`, `bindings`; `rectangle` — #703.
9. `UA – Title Block`: 185 × 55, left part 65 (10/10/10/10/15/10), right part 120, rows
   10/15/10/15/5, boxes 1–4, 6–9, 10–13, 14–19, 26–27; `TitleBlock::check` is green,
   `undefined()` is empty; `Model::title_block_of` gives it to a sheet without its own title
   block.
10. Long sheet/object/organization names wrap and do not leave their cells: a text with `wrap`
    fits by width and height; a word too long is split.
11. Every title-block field is filled on the sheet: `STAGE`, `DEVELOPED_*`, `CHECKED_*`,
    `NORMCHECK_*`, `APPROVED_*`, `COPIED_BY` and the automatic `PROJECT`, `PROJECT_NUMBER`,
    `BUILDING`, `ORGANIZATION`, `SHEET_NAME`, `SHEET_INDEX`, `SHEET_COUNT`, `PAPER`; an empty
    field shows the project/sheet value.
12. Every form 3 label is Ukrainian; `Копировал` does not occur, `Копіював` does.

### 11.2. Applying, the lock, adoption

1. `standard {set:"ua"}` materializes the types, sheets/margins, weights, styles and text; the
   `standard` report shows `section_type`, `elevation_type`, `text_type`.
2. Under built-in UA, `section_type`/`elevation_type`/`text_type`/`level_type`/
   `spot_elevation_type`/`line_weights`/`object_styles` writes are forbidden; reads work.
3. `custom_standard {like:"ua"}` creates a copy; names `<name> – Section`, `<name> – Elevation`,
   `<name> – Text 2.5`, `<name> – Level Head`, `<name> – Spot Elevation`; edits are written to the
   project and the definition.
4. Adoption: existing `Section`/`Elevation` move to `UA – Section`/`UA – Elevation`; new ones
   without a type get them; `modify {type}` to another type — an error; `Model::check` catches it.
5. Adoption of levels/spots — as SPEC-040; `UA – Level Head`/`UA – Spot Elevation` are adopted.
6. Turning adoption off lifts the lock; the types remain the project's.
7. `standard_differs` shows the difference in the new maps; the UI offers Duplicate/Apply.
8. `.bimstd` export/import carries the new fields and `bindings`; an old file is read.

### 11.3. Ukrainian data and families

1. `UA – Section` with Auto/Arabic gives `1`, `2`; on the line the section reads `1—1`; `label`
   does not duplicate the number.
2. `UA – Elevation` with Auto/CyrillicUpper skips `З`, `Й`, `О`, `Ч`, `Ь`, `Ы`, `Ъ`; `А—А` comes
   from the same letter at both ends; `Ґ`, `Є`, `І`, `Ї` are not excluded.
3. `UA – Level Head` shows `±0.000`; `UA – Spot Elevation` — `+3.600` in a frame.
4. 054.2: `UA – ... Head` families with instance text parameters; `Title ← {name}`,
   `Mark ← {number}`, `Name ← {name}`, `Elevation ← {value}`, `Value ← {value}`; the text changes
   when the section/level is renamed.
5. A family with the same name but another owner is not overwritten; the standard's own is
   updated; without #600 — a warning and the built-in head.
6. `hostile_params` with `section_type`, `elevation_type`, `text_type`, `annotation_families`,
   `bindings`, an unknown standard and another standard's type.

### 11.4. UI, i18n, regression

1. Technical Standards shows UA; selection/Apply/Duplicate/Escape/Up/Down; the
   Dimensions & Annotations tab with previews `1—1`, `А—А`, `±0.000`, `+3.600` and the
   `UA – Title Block` 185 × 55.
2. Under built-in UA Type Properties is read-only; the Type Selector shows `UA – ...`.
3. `i18n check`; new strings are translated.
4. NBR/ISO/ANSI/EU/JIS did not change; 051/703 types did not change; old files are read.
5. IFC, 3D, schedules, specifications and building codes did not change.

> The tests are described in this SPEC but are not run without a separate request; CI is separate.

## 12. i18n and documentation

- New strings:
  - `UA — DSTU B A.2.4-4:2009 (Ukraine)`, `Ukraine`, `DSTU`;
  - `Section Head`, `Elevation Head`, `Text Types`, `Annotation Families`;
  - `Adopt Dimensions & Annotations`, `owned`, `Based on`;
  - `UA – Standard`, `UA – Section`, `UA – Elevation`, `UA – Level Head`,
    `UA – Spot Elevation`, `UA – Text 2.5`…, `UA – Title Block`, `Title Block`, `PAPER`.
- Update `translations/ui/bimcraft-ui.pot` and every `.po`; `i18n check` is green.
- `docs/areas/views-and-graphics.md`:
  - the built-in UA, its data, sheets/margins, the form 3 title block, weights, text types,
    dimensions;
  - section/elevation/level/spot types, numbering, `1—1`/`А—А`, `±0.000`, the frame;
  - adoption and the lock; what is in the first release.
- `docs/areas/desktop.md`:
  - Technical Standards: UA, Apply/Duplicate, Dimensions & Annotations, previews, read-only,
    `owned`.
- `docs/areas/annotation-families.md` (#600):
  - the Ukrainian head families and `bindings`; examples `Title ← {name}`,
    `Elevation ← {value}`.
- `docs/areas/views-and-graphics.md` is extended with `titleblock.rs`: `Model::title_block_of`
    substitutes the standard's title block when a sheet has none; `std_title_block`/`PAPER`.
- `crates/core/CLAUDE.md`: the `standards.rs` line about UA and the new fields, `titleblock.rs`
  about the title block; `crates/ui-egui/CLAUDE.md`: the `standards.rs` line about the UA tab and
  the title block.
- Do not create `docs/commands.md`: it does not exist; the params doc lives in `ALL`.
- The standard's data lives in `crates/core/src/data/standards/ua/` with a `source`; no “magic”
  numbers in `standards.rs`.

## 13. Acceptance criteria

- [ ] `TechnicalStandard::Ua` exists, is in `ALL`/`BUILTIN_DEFINITIONS`, with code `ua`,
      aliases and metadata; `definition().check()` is green.
- [ ] `StandardDefinition` is extended with `section_types`, `elevation_types`,
      `section_type_name`, `elevation_type_name`, `text_types`, `text_type_name`,
      `annotation_families`.
- [ ] Ukrainian data: sheets/margins/title block, line weights, object styles, text types, the
      dimension type, `UA – Section`/`UA – Elevation`, `UA – Level Head`/`UA – Spot Elevation`.
- [ ] The form 3 title block (`UA – Title Block`, 185 × 55) with its boxes and fields; a sheet
      without its own title block draws it, `TitleBlock::check` is green.
- [ ] `UA – Section`/`UA – Elevation` use `Heading`, `Numbering`, `bindings` and give `1—1`/
      `А—А`; `UA – Level Head`/`UA – Spot Elevation` give `±0.000`/the frame.
- [ ] Applying materializes the types; the lock forbids changes under built-in UA; adoption moves
      existing sections/elevations/levels/spot elevations.
- [ ] A project's own copy: names `<name> – ...`, edits in the project/definition, Duplicate,
      rename, delete.
- [ ] `.bimstd` carries the new fields; old files are read.
- [ ] UI: UA in Technical Standards, the Dimensions & Annotations tab, previews, read-only,
      `owned`, adoption.
- [ ] 054.2: Ukrainian annotation families and `bindings`; without #600 — the built-in heads.
- [ ] Other standards, 051/703, IFC, 3D, schedules, specifications and building codes did not
      change.
- [ ] i18n, documentation, tests §11; `check`, `clippy`, `fmt --check`, `i18n check` are green.

## 14. Risks and questions

| Risk | Answer |
|---|---|
| Exact DSTU values | the first release is a preset; each group is checked against the DSTU; the data has a `source`; do not claim certification |
| #707 not merged | 054 sits on the #707 head; rebase after merge; do not copy the engine |
| #600 not merged | 054.1 without families, built-in heads; 054.2 after #600 |
| 051 not merged | 054.1 after 051.1; 054.2 after 051.2 |
| Historical name `adopt_dimension_types` | keep the name in the file, the UI label “Adopt Dimensions & Annotations”; extend its meaning to sections/elevations |
| Margins/title block 20/5/5/5 and 185×55 | starting values; verify against the DSTU and `least_paper`; change data, not code |
| Form 3 | implemented from appendix Д: left 65, right 120, rows 10/15/10/15/5, boxes 1–4, 6–9, 10–13, 14–19, 26–27; additional boxes 20–23 and forms 4–6 are separate |
| A project's own title block | takes precedence over the standard's; the standard does not overwrite `Model.title_blocks` |
| Elevation letters | `З`, `Й`, `О`, `Ч`, `Ь`, `Ы`, `Ъ` — start; do not exclude `Ґ`, `Є`, `І`, `Ї` without a source; standard data |
| Line weights/styles | starting series; check `Pen::mm()` and the DSTU; standard data |
| `BIMCraft Lettering` font | single-stroke; if the DSTU requires another, it is the type's data, not a new engine |
| Auto numbering | new elements get the next number; existing numbers are not rewritten; bulk renumbering is not 054 |
| `1—1`/`А—А` | the same number/letter at both ends; `label: "{number}"`, not `"{number}—{number}"` |
| Type names with `–` | use the en dash as in SPEC-040; do not mix with `-` |
| Type-name conflicts | an error naming the type; do not silently replace another type |
| A family with the same name | do not overwrite another owner's; update the standard's own; warn |
| `.bimstd` version | stays 1; the new fields are optional; an old file is read |
| Read-only/lock | changing commands refuse automatically; lists remain available |
| Standard and building codes | do not mix: codes are `codes.rs`, the standard is drawing convention |

1. **Which disciplines are in the first release?** Annotations, heads, units, sheets, weights,
   text, dimensions. MEP/electrical/specifications are later releases.
2. **Are head families in the standard or by reference?** In 054.2 they are standard data; if #600
   is delayed, 054.1 uses the built-in heads.
3. **Lock text types?** Yes, under built-in UA; text adoption does not move existing notes, it
   only supplies the types.
4. **Auto numbering by default?** Yes for `UA – Section`/`UA – Elevation`; existing numbers are
   not rewritten.
5. **Letters and exclusions.** Standard data; verify against the DSTU; `Ґ`, `Є`, `І`, `Ї` — by
   source.
6. **Title block 185×55.** If the DSTU requires another, `SheetMargins` changes, not the code.
7. **Units.** `default_units` is millimetres; levels/spot elevations are metres/3; project units
   are not locked (SPEC-040).
8. **The standard and SPEC-051.** 054 does not copy `Heading`/`Numbering`; it uses them. If a
   field is missing, that is a separate change to 051.
9. **The standard and SPEC-040.** 054 extends `StandardDefinition` and the lock; the engine and
   `.bimstd` stay in 040.
10. **Certification.** No; this is a preset. Full DSTU conformity is a separate check/release.

## 15. Merge stages

### 15.1. 054.1 — the Ukrainian standard without families

Depends on #707 and 051.1 (and #703/#646).

- `TechnicalStandard::Ua`, `ALL`/`BUILTIN_DEFINITIONS`, metadata;
- `StandardDefinition` new fields for `section_types`/`elevation_types`/`text_types`;
- Ukrainian sheets, weights, styles, text, dimensions;
- `UA – Section`/`UA – Elevation`/`UA – Level Head`/`UA – Spot Elevation`; the level/spot
  `heading` is not there yet — that is 051.2/054.2, so 054.1 uses the built-in #703 heads;
- `apply_standard`, adoption, the lock, `standard_differs`;
- `custom_standard`, `.bimstd`;
- UI Technical Standards + Dimensions & Annotations (without families), with the form 3 title
  block;
- tests §11.1/11.2/11.4.
- **Do not add** `annotation_families`, `heading.family`, `bindings` or the `family::annotation`
  code: that is 054.2.

### 15.2. 054.2 — Ukrainian annotation families and bindings

Depends on #600 and 051.2.

- `annotation_families` in `StandardDefinition`;
- `UA – Section Head`/`UA – Elevation Head`/`UA – Level Head`/`UA – Spot Head`;
- `bindings` `Title ← {name}`, `Mark ← {number}`, `Name ← {name}`, `Elevation ← {value}`,
  `Value ← {value}`;
- `heading.family` in the `UA – ...` types;
- creating/updating families on apply; do not overwrite another owner's family;
- UI: the Annotation Families tab, the preview;
- tests §11.3.

If 054 is one PR, the commits go 054.1 → 054.2; 054.1 is not blocked on #600.

## 16. Definition of Done

- [ ] `standards.rs`: `TechnicalStandard::Ua`, `ALL`/`BUILTIN_DEFINITIONS`, metadata, sheets,
      weights, styles, text, dimensions.
- [ ] `StandardDefinition`: `section_types`, `elevation_types`, `section_type_name`,
      `elevation_type_name`, `text_types`, `text_type_name`, `annotation_families`.
- [ ] `StandardDefinition::check`, the adopted types, the helpers, `standard_differs`.
- [ ] `apply_standard`: materialization and adoption of sections/elevations; the lock on the new
      types.
- [ ] `UA – Section`/`UA – Elevation`/`UA – Level Head`/`UA – Spot Elevation` with `Heading`,
      `Numbering`, `bindings`.
- [ ] 054.2: Ukrainian families and `bindings`; without #600 — the built-in heads.
- [ ] `custom_standard`, `.bimstd`, UI, i18n, documentation.
- [ ] The `UA – Title Block` form 3 title block and its fallback for a sheet without its own.
- [ ] Tests §11; `check`, `clippy`, `fmt --check`, `i18n check` are green.
