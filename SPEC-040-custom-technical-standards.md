# SPEC-040. Custom technical standards: the built-in preset is read-only, your own copy is editable

Status: **implemented** (first edition 2026-11-25; actualised 2026-12-02)
Project: BIMCraft 032 (Rust; branch `tz-040`, based on `main` with `tz-039` merged locally)
Project: `crates/core/src/standards.rs` — `TechnicalStandard`, `StandardDefinition`, `StandardRef`,
`SheetMargins`, `DimensionStyle`, `line_weights`, `object_styles`, `sheet_margins`;
`crates/core/src/model.rs` — `standard`, `standards`, `adopt_dimension_types`, `standard()`,
`standard_definition`, `apply_standard`, `line_weights()`, `object_style`, `Model::check`;
`crates/core/src/commands.rs` — `standard`, `custom_standard`, `custom_standard_export`,
`custom_standard_import`, `line_weights`, `object_styles`, `level_type`, `spot_elevation_type`,
`dimension_type`, `dimension`, `dimension_3d`, `level`, `spot`, `element_json`;
`crates/core/src/sheet.rs`, `crates/core/src/library.rs`, `crates/core/src/insert.rs`,
`crates/core/src/lenient.rs`, `crates/core/src/files.rs`;
`crates/ui-egui/src/standards.rs`, `lineweights.rs`, `objectstyles.rs`, `leveltypes.rs`,
`dimtypes.rs`, `typeprops.rs`, `popup.rs`, `lib.rs`;
docs: `docs/areas/views-and-graphics.md`, `docs/areas/desktop.md`,
`CLAUDE.md`, `crates/ui-egui/CLAUDE.md`; translations `translations/`.
Source: the decisions of 2026-11-25 on discussion #616 and the code review.
Related: SPEC-036 (units and signs), SPEC-039 (spot elevation and level label types), discussion #616.
Task type: technical standards and an edit lock; `.bimc` grows additively, `FORMAT` does not change.

> **In short.** A built-in technical standard (NBR, ISO, ANSI, EU, JIS) is a **read-only preset**.
> Its pens, object styles, sheet margins and annotation formats cannot be edited in a project. A user
> makes **their own copy** based on any built-in or own standard (`Duplicate…`), and everything inside
> the copy is editable. Own standards are library records of the project (GUID) and travel with it.
> A copy starts from the project's current state, so the drawing does not change.
>
> Beyond the first edition, the implementation also has: a complete `DimensionType` in the standard,
> adoption of dimensions, levels and spot elevations as one **Dimensions & Annotations** bundle,
> unique type names for each preset, export/import of a standard as `.bimstd`, and several UI fixes
> (Apply/OK save edits, Rename beside the name field, Escape, ↑/↓, scrollbar at the right edge).

## 0. Working rules

1. Language: Russian for discussion; code and strings English; window strings through `msg!`/`t()`.
2. Tests only when asked; CI separately. `check`, `build`, `clippy` (without `--all-targets`),
   `fmt --check`, `i18n check` are allowed.
3. **Atomic commits.** One commit — one logically complete change; unrelated changes are not mixed.
   Every commit builds and does not break existing behaviour.
4. Before a commit: `git diff` and `git status`; do not capture build artefacts, temporary files
   or another person's changes.
5. After a push: wait for green CI; on failure find the cause, fix it in a separate atomic commit
   and repeat until the run is green.
6. No new dependencies; no `unsafe`.
7. **`FORMAT` is not raised.** New fields and maps are additive (`serde(default)`), old files are
   read, new keys in an older version go to `left_out` (`lenient.rs`), not a refusal.
8. `.md` files follow the project's language; this SPEC is written in English.

## 1. The problem (as of the 2026-11-25 edition)

`TechnicalStandard` was a closed enum, all its data hard-coded in `match`; the `standard` command
accepted only `nbr|iso|ansi|eu|jis`; the Technical Standards dialog only showed tabs and applied a
preset.

| Property | Applied? | Where | Editable? |
|---|---|---|---|
| Line weights | yes, by copy | `apply_standard` → `Model.line_weights` | yes, `line_weights` |
| Object styles | yes, by copy | `apply_standard` → `Model.object_styles` | yes, `object_styles` |
| Units | by flag | `apply_standard` → `Model.units` | yes, `units` |
| Sheet margins, title block, folding | yes, while drawing | `sheet.rs`, `model.rs` | **no** |
| Projection method | **no** | only the reply and the dialog | no |
| Dimension style | **no** | only the dialog; dimensions live in `Model.dimension_types` | no |
| Level marker | **no** | only text in the dialog | no (became real in SPEC-039) |

Consequences: the preset cannot be corrected; the label may lie; an office standard cannot be
expressed; half of the dialog is decoration; it is unclear what may be changed.

## 2. Goals (actualised)

1. A built-in standard is **read-only**: its pens, object styles, sheet margins, annotation formats
   and dimension/level/spot types cannot be changed in a project.
2. **An own copy** based on any built-in or own standard. Inside the copy everything is editable:
   name, description, region, references, projection, default units, sheet margins, pens, styles,
   a complete dimension type, the adopted `LevelType` and `SpotElevationType`.
3. **Duplicate** creates a copy from the project's current state, so after switching to it the
   drawing does not change.
4. Own standards are library records (`Kind::Standard`, GUID); they travel with the project, a
   template and Insert from File.
5. A standard owns the conventions that are applied: pens, object styles, sheet margins, annotation
   formats, the dimension type and the adopted level/spot types.
6. The lock lives in the core, not only in the window: CLI, scripts and MCP get the same refusals.
7. Project units are **not locked**.
8. Applying a standard copies values into the project by flags; `adapt_all` includes the usual flags
   but **not** adoption (see §4).
9. A project without a standard (`standard: null`) behaves as before.
10. Migration does not change the drawing.
11. Projection remains descriptive; the dimension style is materialised as a complete `DimensionType`.
12. Tests, i18n, documentation; old files and APIs are read.

## 3. Non-goals (actualised)

- Do not lock model elements (walls, doors, floors): that is not a standard property.
- Do not lock project units.
- Do not apply `projection` to view placement on sheets; that is a later step.
- Do not make `DimensionStyle` generate **several** dimension types: a standard owns one adopted
  type, and every dimension moves to it. No separate arrow type for radial/diameter is made.
- Do not recalculate or certify the numbers of the built-in presets.
- Do not add `TechnicalStandard::Gb`: GB practice is built as an own standard.
- Do not build a global user standard library (`settings.json`): a standard lives in the project.
  Exchange is a `.bimstd` file (see §8.6); there is no global library.
- Do not change building codes (`codes.rs`).
- Do not change the elevation label format: types and format are SPEC-039; only ownership and the
  lock are here.

## 4. Key decision (actualised)

**A standard is a complete definition (`StandardDefinition`). A built-in one is served from the code
read-only; an own one is stored in the project and edited. Applying materialises values into the
project by flags; adoption additionally moves every dimension, level and spot elevation already
drawn to the adopted types, and the lock refuses edits under a built-in standard.**

```rust
pub struct StandardDefinition {
    pub name: String,
    pub base: Option<StandardBase>,
    pub region: String,
    pub governing_body: String,
    pub references: Vec<String>,
    pub description: String,
    pub projection: ProjectionMethod,          // descriptive
    pub default_units: Units,
    pub sheets: BTreeMap<String, SheetMargins>,
    pub line_weights: LineWeights,
    pub object_styles: BTreeMap<String, ObjectStyle>,
    pub dimension_style: DimensionStyle,       // fallback/description
    pub dimension_type_name: Option<String>,   // the standard's dimension type name
    pub dimension_type: Option<DimensionType>, // the complete dimension type
    pub level_type_name: Option<String>,       // the adopted LevelType name
    pub spot_type_name: Option<String>,        // the adopted SpotElevationType name
    pub level_heads: BTreeMap<String, LevelType>,
    pub spot_elevations: BTreeMap<String, SpotElevationType>,
}
```

- `TechnicalStandard::definition()` assembles a `StandardDefinition` once (`LazyLock`) and returns
  it by reference. Preset data does not change.
- Built-in definitions get unique type names:
  - `<short> – Standard`, `<short> – Level Head`, `<short> – Spot Elevation`
  (for example `NBR – Standard`, `NBR – Level Head`, `NBR – Spot Elevation`).
- An own copy is named after itself when created:
  `Office – Standard`, `Office – Level Head`, `Office – Spot Elevation`.
- Own standards: `Model.standards: BTreeMap<String, StandardDefinition>`; name in memory, GUID in a file.
- Active: `Model.standard: Option<StandardRef>`:
  - `StandardRef::Builtin(TechnicalStandard)` — `"nbr"` in a file;
  - `StandardRef::Custom(String)` — `{"custom": "<GUID>"}` in a file; name in memory.
- `Model::standard()` follows the `base` chain, so a copy of a copy still finds its built-in base.
- `Model::standard_definition()` returns the active definition (built-in from the cache, own from the
  map, else ISO).
- `Model::standard_locked()` is true while a built-in standard is active.
- **Adoption.** `Model.adopt_dimension_types: bool` is a persistent project setting. Despite the
  historical name it governs the whole **Dimensions & Annotations** block: the dimension type, the
  adopted Level Head and the adopted Spot Elevation. The flag:
  - is kept with the project;
  - defaults to `false` (old projects do not change);
  - when a standard is applied with `adopt_dimension_types: true`, writes the types into the project
    and moves every existing dimension, level and spot elevation to them;
  - makes a new dimension/level/spot elevation without an explicit type take the adopted one;
  - makes `Model::check` refuse another type on existing elements;
  - makes `dimension_type`, `level_type` and `spot_elevation_type` refuse writes;
  - when turned off, removes the lock; the types remain the project's.
- **Materialisation of pens/styles/types.** Applying copies values into the project fields as before.
  Sheet margins are not copied — they are read from the active definition (`Model::standard_margins`).
- **Editing an own standard writes both ways:** `line_weights`, `object_styles`, `level_type` and
  `spot_elevation_type` change the project and the definition.
- **One adopted type of each kind.** `dimension_type_name`, `level_type_name` and `spot_type_name`
  designate the adopted types. The standard still stores `level_heads`/`spot_elevations` maps, but the
  UI shows and edits only the adopted one; other project types are not part of the standard.
- **Duplicate** (`custom_standard {like, from_project: true}`) copies the definition and replaces its
  pens, styles and **adopted** types with the project's current values; project units are preserved.

### 4.1. Decisions taken

| Question | Decision |
|---|---|
| Lock units? | no: `default_units` is a hint, the project chooses |
| What to lock? | pens, the standard's styles, sheet margins, dimension/level/spot types |
| Projection | descriptive; applying it is a later step |
| DimensionStyle | a fallback type source; a complete `DimensionType` is stored and edited separately |
| How many dimension types per standard | one adopted; every dimension moves to it |
| How many LevelType/SpotElevationType | one adopted of each; others are project types |
| Type names | unique per preset: `… – Standard`, `… – Level Head`, `… – Spot Elevation` |
| `adapt_all` | includes line weights, object styles, units, annotation types; **not** adoption |
| `adopt_dimension_types` omitted | keeps the project's current state |
| Where own standards live | in the project, a library entry with a GUID; travel with the file |
| Exchange | `.bimstd` (JSON): export/import |
| Migration | the drawing does not change; divergence is shown and solved by Duplicate/Apply |

## 5. Stage A. Model and library (as implemented)

- `StandardDefinition` — the fields of §4; `serde(deny_unknown_fields)`.
- `StandardBase { builtin: Option<TechnicalStandard>, custom: Option<String> }` — for showing
  "Based on …"; exactly one base is required.
- `check(&self)`:
  - the name is one line up to `MAX_TEXT`, without control characters;
  - `region` and `governing_body` up to `MAX_TEXT`; `description` up to `MAX_DESCRIPTION = 2000`
    (built-in descriptions are longer than 256 characters; this was a real Duplicate failure);
  - `references` up to 32 lines of `MAX_TEXT`;
  - `sheets` — known formats plus custom ones; A0–A4 are required; margins are non-negative, not
    larger than the paper and fit inside it together with the title block;
  - `line_weights.check()`, category styles through `ObjectStyle::check`, types through the
    SPEC-039 `check`;
  - `dimension_type_name` up to `MAX_TEXT`; `dimension_type` passes `DimensionType::check`;
  - `level_type_name`/`spot_type_name`, when given, must exist in their maps.
- Built-ins:
  - `TechnicalStandard::definition()` assembles the definition from the existing methods;
  - `dimension_type` is made from `DimensionStyle`: tick, witness gap/extension, text size, text
    offset; `InlineBreak` puts the text on the line (a project type has no exact equivalent);
  - `level_heads` and `spot_elevations` hold one type each, named after the preset.
- `Model`:
  - `standards: BTreeMap<String, StandardDefinition>`;
  - `standard: Option<StandardRef>`;
  - `adopt_dimension_types: bool`;
  - `standard_definition() -> Cow`, `standard_code()`, `standard_locked()`;
  - `standard_margins(size)` — from the active definition; `sheet.rs` and sheet checks use it;
  - `standard_dimension_type_name()`, `adopted_level_type_name()`, `adopted_spot_type_name()`;
  - `dimension_type_for_new(kind)` — the adopted type under adoption, else the previous default;
  - `adopted_dimension_error` / `adopted_annotation_error` — refusal texts.
- `apply_standard(reference, line_weights, object_styles, units, annotation_types, dimension_types)`:
  - units — as before, keeping the ANSI behaviour;
  - `annotation_types` — insert the definition's types;
  - `dimension_types` — write the adopted dimension type and the adopted level/spot types, move all
    existing elements to them, and set `adopt_dimension_types`.
- Library:
  - `Kind::Standard`; `library_names`, `lib_refs_mut`, `copy_definition`;
  - `Model::lib_refs_mut` renames the standard reference, `base.custom` and the type keys;
  - `MAX_STANDARDS = 100`; on a name collision `copy_definition` updates `definition.name`.
- `Model::check`:
  - at most `MAX_STANDARDS`; every one passes `check`;
  - the name is not a built-in code or alias;
  - the active reference resolves; a deleted standard is an error;
  - the active own standard's adopted types exist in the project;
  - under adoption every Dimension/Dimension3D uses the adopted dimension type, every level the
    adopted Level Head and every spot elevation the adopted Spot Elevation; otherwise an error with
    the way out.

## 6. Stage B. The lock (as implemented)

### 6.1. Rule and messages

- `Model::standard_locked()` — a built-in standard is active.
- Under a built-in standard:
  - `line_weights`, including `reset` — refused;
  - `object_styles`, including `reset` — refused; categories outside the definition stay project;
  - `level_type`, `spot_elevation_type` — refused for create/modify/rename/delete;
  - `units` — allowed;
  - `custom_standard` — allowed;
  - `standard {set}` — allowed.
- Under adoption, additionally:
  - `dimension_type`, `level_type`, `spot_elevation_type` — writes refused;
  - `dimension`, `dimension_3d`, `modify` with another type — refused by `Model::check`.
- Messages name the standard, the adopted type and the way out:
  - `custom_standard {name: "NBR — office", like: "nbr", from_project: true, set: true}`;
  - `standard {"adopt_dimension_types": false}`.
- A read-only session is checked by the engine separately; the result is the same refusal.

### 6.2. Edges of the lock

- Object styles: the categories the standard defines are locked; the others stay project.
- Line weights: the whole table is locked.
- Sheet margins: only the standard definition; there is no project override.
- Types: under a built-in standard and/or adoption writes to the maps are locked; reading and
  selecting work.
- Dimensions/levels/spot elevations: under adoption only the adopted type is allowed.
- Units: always allowed.
- `pinned`/read-only models are unrelated to this lock.

### 6.3. Divergence

- `Model::standard_differs()` compares pens, the standard's category styles and the types named by
  the standard.
- Opening a file does not fix divergence. The dialog and the `standard` reply show it; they offer
  `Save as my standard` and `Adopt <standard>`.
- `Model::check` does not treat divergence as an error.

## 7. Stage C. Commands (as implemented)

### 7.1. `standard`

```json
{
  "set": "nbr|iso|ansi|eu|jis|<own name>",
  "adapt_all": true,
  "adapt_line_weights": true,
  "adapt_object_styles": true,
  "adapt_units": true,
  "adapt_annotation_types": true,
  "adopt_dimension_types": true
}
```

- `adopt_dimension_types` is a persistent project flag; when omitted its current state is kept.
- `adapt_all` covers the first four flags and `adapt_annotation_types`, but not adoption.
- Without `set` — a report: `standard`, `name`, `custom`, `based_on`, `locked`,
  `adopt_dimension_types`, `dimension_type`, `level_type`, `spot_type`, `differs` (line_weights,
  object_styles, annotation_types), `projection`, `default_units`, `default_sheet_size`, `all`.
- The project `info`/`inspect` reply shows `standard` (code/own name), `custom` and
  `adopt_dimension_types`.

### 7.2. `custom_standard`

- without `name` — `{standards, builtins, active}`;
- create: `{name, like, from_project?, set?, …fields}`; missing fields come from `like`;
- `from_project: true` — pens, styles and the **adopted** level/spot come from the project;
- new type names:
  - `dimension_type_name = "<name> – Standard"`;
  - adopted Level Head — `<name> – Level Head`;
  - adopted Spot Elevation — `<name> – Spot Elevation`;
  - extra types are not copied into a new standard (it owns one of each kind).
- edit: `{name, …fields}`; every field as in `StandardDefinition`, including the complete
  `dimension_type`, `dimension_type_name`, `level_type_name` and `spot_type_name`;
- `{name, rename: "…"}` — renames the standard; references and `base.custom` follow;
- `{name, delete}` — the active standard cannot be deleted; one another standard is based on cannot
  be deleted either;
- `set: true` switches the project at once (the UI uses it for Duplicate);
- editing the active standard writes pens, styles, types and adoption into the project;
- create and edit run `StandardDefinition::check`.

### 7.3. `.bimstd` export/import

File:

```json
{
  "format": "bimcraft-standard",
  "version": 1,
  "standard": { …StandardDefinition… }
}
```

- `custom_standard_export {name, path}` — writes the selected own standard; `.bimstd` is added when
  the path has no extension; built-ins are not exported.
- `custom_standard_import {path, name?, set?, replace?}`:
  - reads a `.bimstd` (a bare `StandardDefinition` is accepted too);
  - checks `format`, the size (≤ 4 MiB) and `StandardDefinition::check`;
  - the name comes from `name` or from the file; a built-in code or alias is refused;
  - without `replace` an occupied name is an error; `replace: true` replaces it;
  - `set: true` makes the imported standard active and applies it.
- The file exchanges one standard; it is not a global library.

### 7.4. Types and new elements

- `owned: true|false` — whether the type belongs to the active standard.
- `dimension_type` under adoption: writes refused; listing/reading work.
- `level_type`/`spot_elevation_type` under a built-in standard or adoption: writes refused.
- `dimension`/`dimension_3d` without `type` under adoption take the adopted dimension type.
- `level` without `type` under adoption takes the adopted Level Head.
- `spot` without `type` under adoption takes the adopted Spot Elevation; spot coordinates are not
  affected.
- `modify {ids, type}` to a different type — a `Model::check` error naming Adopt.
- `hostile_params_never_panic_or_break_the_model` covers the new payloads.

## 8. Stage D. Interface (as implemented)

### 8.1. Technical Standards

- Selector: built-ins plus own; own are marked `Custom`, the active one `Active`.
- Built-in: tabs read-only, `Built-in — read-only` badge, `Duplicate…` and `Import…` buttons.
- Own: all fields editable; `Save`, `Rename`, `Delete`, `Export…`, `Import…`.
- `Import…` sits right of `Duplicate…` for a built-in and right of `Export…` for an own standard.
- The checkboxes below follow the tabs:
  1. `Adapt Project Units`;
  2. `Adapt Line Weights`;
  3. `Adapt Object Styles`;
  4. `Adopt Dimension & Annotations`.
- `Adopt Dimension & Annotations` is one switch for the whole tab: dimension type + Level Head +
  Spot Elevation; it is kept with the project.
- Changing Standard Preset **does not reset** the open tab; only its contents change.
- With the selector focused, `↑`/`↓` walk the presets (wrapping).
- `Esc` closes the dialog without saving, even with a list or text field open.
- The tab's inner scrollbar is at the dialog's right edge (`auto_shrink([false, true])`).

### 8.2. Overview

- Region, governing body, default units, projection, description, references.
- The standard's name is in the action row beside Save/Rename/Delete; Rename applies that field and
  says "Type a new name next to Rename first" when it was not changed.

### 8.3. Line Weights, Sheets & Margins, Object Styles

- Pens: the table by scale and the annotation pens.
- Sheets: margins, title block and folding per size.
- Object styles: projection/cut per category.
- Read-only under a built-in; editable in an own standard.

### 8.4. Dimensions & Annotations

- **Dimension type**:
  - type name (`Type name`);
  - a collapsible editor with every `DimensionType` field: string type, tick, tick size, pens,
    colour, extension, witness control/length/gap/extension, baseline spacing, centre marks, font,
    text size/offset, bold/italic/underline, width factor, background, read convention, units,
    decimals, radius/diameter/equality symbols;
  - Preview: a negative, a zero and a positive value.
- **Level head**:
  - the adopted type's name;
  - one collapsible editor for the adopted type (units, decimals, show_name, marker, symbol size,
    lettering);
  - Preview right after the Level Head list, before Spot Elevation;
  - shows negative/zero/positive values.
- **Spot elevation**:
  - the adopted type's name;
  - one collapsible editor for the adopted type (units, decimals, marker, symbol size, lettering);
  - Preview after the Spot Elevation list.
- Only the adopted type is shown and edited; other project types are explicitly not edited here.
- `Apply`/`OK` in an own standard save the definition first, then apply the standard; a save failure
  keeps the dialog open.

### 8.5. Type Properties

- `Dimension Type Properties` under adoption — read-only with a banner; Duplicate/Rename hidden.
- `Level Type Properties` and `Spot Elevation Type Properties` — read-only under a built-in standard
  or adoption; a banner explains the way out.
- `Line Weights` and `Object Styles` — read-only under a built-in, with Duplicate.

### 8.6. Import/Export

- `Import…`: choose a `.bimstd`, import with `set: true`; it becomes active and the dialog closes.
- `Export…`: choose a file and write the selected own standard.
- `Delete` on an active own standard first switches the project to its base (`base.custom`, else the
  built-in, else ISO) without Adapt/Adopt, then deletes it.
- If another standard is based on it, deletion is refused.
- One undo step: switching a standard — one; Duplicate — one; **Apply/OK on an own standard currently
  performs two steps** (save + apply); see §13.

## 9. Compatibility and migration

- The old `"standard": "nbr"` reads as `StandardRef::Builtin`; new keys are additive.
- `FORMAT` does not change.
- The new fields `dimension_type_name`, `dimension_type`, `level_type_name`, `spot_type_name`,
  `adopt_dimension_types` and `standards` use `serde(default)`.
- A file of the new kind in an older version: unknown keys go to `left_out`; the project opens
  without its own standard/types.
- An old project with a standard and edited pens opens unchanged; `differs` is true; edits are
  locked; Duplicate/Adopt solve it.
- A project without a standard (`null`) behaves as before; sheet margins are ISO.
- Templates `.bimt` and Insert from File carry `Model.standards` and the active reference.
- IFC and schedules do not change; sheet margins come from the active definition.
- `.bimstd` is version 1; there are no file-version migrations yet.

## 10. Test plans (actualised)

1. Built-in active: `line_weights` (write and reset) refused; the text names the standard and
   `custom_standard`.
2. Built-in active: `object_styles` on a standard category refused; on another category allowed;
   reset refused.
3. Built-in active: `level_type`/`spot_elevation_type` refused for create/modify/rename/delete.
4. Built-in active: `units` allowed; `standard {set}` allowed.
5. Own standard: `custom_standard {like: "iso"}`; editing pens/styles/types changes the project and
   is kept in the definition; switching away and back restores.
6. Duplicate `from_project: true`: project values are the same before and after; the sheet drawing is
   the same.
7. Apply: `adapt_annotation_types` inserts the heads; it is on by default; `adapt_all` includes it.
8. Sheet margins: an own standard with other margins draws its title block by them; no project
   override.
9. Divergence: a file with a built-in standard and edited pens opens; `differs` is true.
10. Library: rename/delete/`MAX_STANDARDS`/`Model::check`.
11. Serde: old `"standard": "nbr"`; an own standard is saved; a template carries it; `left_out`.
12. UI: read-only/Duplicate/editors/banner/Type Properties/Duplicate Standard.
13. `i18n check`; hostile payloads.
14. **Dimension adoption**: every Dimension/Dimension3D moves to `… – Standard`; a new dimension
    without a type takes it; `modify` to another type is refused with the Adopt text; turning it off
    unlocks.
15. **Level/spot adoption**: every Level → `… – Level Head`, every SpotElevation → `… – Spot
    Elevation`; new ones without a type take the adopted ones; `level_type`/`spot_elevation_type`
    refuse writes.
16. **Unique names**: a new copy gets three names from its own name; built-ins get theirs from
    `short_name`.
17. **Complete DimensionType**: any field edit is saved and applied; Preview follows.
18. **Adopted types**: the UI shows one adopted Level Head and one adopted Spot Elevation; editing
    another type does not change the drawing.
19. **Export/Import**: export an own standard, delete it, import with `set` — the standard and types
    are restored; `replace`, `name`, a wrong format and an oversized file give correct errors.
20. **UI behaviour**: Apply/OK save Marker; Escape closes without saving; ↑/↓ switch the preset
    without resetting the tab; Import sits right of Duplicate/Export; Delete of the active one works;
    the scrollbar is at the right edge.

> The tests of this SPEC are described but are not run without a separate request; CI separately.
> During the work, checks were made live through MCP on a running window.

## 11. i18n and documentation (done)

- All new strings go through `msg!`/`t()`/`ui_msg!`; `translations/ui/bimcraft-ui.pot` and `.po`
  updated; `cargo i18n check` green.
- `docs/areas/views-and-graphics.md`: standards, adoption, `.bimstd`.
- `docs/areas/desktop.md`: the dialog, Duplicate, read-only, Import/Export, Escape/arrows, Preview.
- `CLAUDE.md`: the `standards.rs` line.
- `crates/ui-egui/CLAUDE.md`: the `standards.rs` line.
- Command params docs in `ALL`; no `docs/commands.md` was created.
- The docs say honestly that built-in preset numbers are not checked against their standards.

## 12. Acceptance criteria (actual)

- [x] Built-in standard read-only: pens, the standard's object styles, sheet margins and heads.
- [x] Project units are not locked.
- [x] `custom_standard` creates an own standard with every field.
- [x] Everything is editable in an own standard, including a complete `DimensionType`,
      `LevelType` and `SpotElevationType`.
- [x] Duplicate from the current project changes no drawing; units stay.
- [x] `adapt_annotation_types` is on by default and belongs to `adapt_all`.
- [x] Sheet margins come from the active definition.
- [x] Own standards are library records with a GUID; rename/delete/template travel.
- [x] An old project opens without changing its drawing; divergence is shown.
- [x] `FORMAT` is unchanged; old `"standard": "nbr"` reads.
- [x] Projection is explicitly descriptive; `DimensionStyle` materialises as a complete type.
- [x] Adoption of dimensions, levels and spot elevations; lock and notifications.
- [x] Unique names for the three types of a preset.
- [x] `.bimstd` export/import.
- [x] Tests §10 added; i18n and docs; `check`, `clippy`, `fmt --check`, `i18n check` green.
      **Tests were not run** under the project rule — verification is the user's.

## 13. Risks, deviations and what was not added

| Question | State |
|---|---|
| Project copies diverged from the definition | `differs` counts and shows it; opening does not fix it |
| Apply overwrites pens/styles/types | that is its purpose; `adapt_*` flags control it |
| A category outside the definition | stays project |
| Built-in preset numbers unchecked | an own standard lets the correct ones be set |
| Projection descriptive | explicitly marked; applying it is the next step |
| `DimensionStyle` → `DimensionType` | partial mapping: tick, witness gap/extension, text size, text offset; `InlineBreak` puts text on the line; the full type can be edited |
| Several dimension types per standard | not supported in the UI: one adopted; every dimension (including radial/diameter) moves to it |
| Several Level/Spot types per standard | the UI shows one adopted; old definitions keep extra types in the file but do not edit them here |
| Renaming a standard | does not rename its three type names automatically; they are edited separately |
| Deleting the active standard | the UI switches to the base first, then deletes; the CLI still requires switching |
| Another standard based on the deleted one | deletion refused |
| Apply/OK on an own standard | two undo steps (save + apply); one transaction is not made |
| `adapt_all` | does not include adoption (deliberately, for compatibility) |
| Import in the UI | no `replace`: an occupied name is an error; the CLI supports `replace: true` |
| `.bimstd` | version 1, no migrations yet; no global library |
| The name `adopt_dimension_types` | historical; it governs the whole Dimensions & Annotations block |
| Imported types with the same names | Apply overwrites the project type with the standard's |
| Tests | not run under the project rule |

## 14. Definition of Done (actual)

- [x] `StandardDefinition`, `StandardRef`, `Model.standards`, the cache of built-in definitions.
- [x] `apply_standard` with flags; `adapt_annotation_types` on by default.
- [x] `Model::standard_locked`, `standard_differs`, `standard_margins`; `sheet.rs`/`titleblock` on them.
- [x] The lock in `line_weights`, `object_styles`, `level_type`, `spot_elevation_type`,
      `dimension_type`.
- [x] `custom_standard` (create/edit/rename/delete/set) + `standard {set}` with an own name.
- [x] Library: `Kind::Standard`, GUID, rename, delete, `MAX_STANDARDS`, `Model::check`.
- [x] UI: read-only/own, Duplicate, divergence banner, locks, type editors, Preview.
- [x] Adoption of dimensions/levels/spot elevations; unique type names.
- [x] `.bimstd` export/import; Import/Export buttons.
- [x] Migration without changing the drawing; old `"standard": "nbr"`; templates.
- [x] i18n, `docs/areas/views-and-graphics.md`, `docs/areas/desktop.md`, module maps.
- [ ] Tests §10 run — **not run**; verification is the user's.
- [x] `check`, `clippy`, `fmt --check`, `i18n check` green.

## 15. Implementation history

The main commits of branch `tz-040`:

```text
500fff876 Core: read-only built-in technical standards, editable copies, and the lock
dda032150 Desktop: technical standards as read-only built-ins and editable copies
a533d32cb Docs: technical standards, their read-only presets and editable copies
ec1e6c97a Translations: extract the technical standards strings
3ef8cc1ab Standards: a preset's description may be longer than an element's text
ca10c03fb Desktop: edit a standard's level heads and spot elevation types; name the adapt flag plainly
747e276e7 Core: a standard can own the dimension type and adopt it across the project
0e2913f53 Desktop: Adopt Dimension & Annotations, its type in the standard, and read-only type properties
b003b6a85 Docs and translations: the standard's dimension type and its adoption
c8acefb83 Desktop: one Adopt Dimension & Annotations switch for the whole tab
fe8b5fc1e Docs and translations: levels and spot elevations under Adopt Dimension & Annotations
41e285f8e Adopt Dimension & Annotations covers level heads and spot elevations too
9d6d1a62e Desktop: Apply and OK save a project standard's edits before applying them
9a5468f83 Desktop: standards rename field, previews with negative zero positive, arrows and Escape
c863f212e Desktop: rename feedback and level preview before spot elevations
c274a430f Desktop: the standards tab scrolls at the dialog's right edge
bbf8c9cd8 Desktop: Escape closes Technical Standards before a field or list takes it
45f912c08 Standards: full dimension type editor, unique names for all three types, previews alike
4c1578fc3 Docs and translations: full dimension type and unique annotation type names
73c3c525d Standards: one adopted level head and spot elevation, edited directly
1fbc408c5 Standards: export a custom standard to .bimstd and import it back
72d18c378 Desktop: Import sits beside Duplicate and Export
```

Live checks (MCP, a running window):

- Dimension adoption: every dimension → `NBR – Standard`; a new one without a type → the same;
  `modify` to `Diagonal - 2.5mm Arial` → a refusal naming Adopt; after turning it off — allowed.
- Level adoption: `Office Level` → `NBR – Level Head`; a new level → `NBR – Level Head`;
  `level_type`/`modify` to another type → refused.
- Spot Marker: Triangle → Rectangle changes the plan PNG; returning to Rectangle gives the previous
  PNG byte for byte.
- Export `Office Test` → `/tmp/office-standard.bimstd`; delete; import with `set: true` → the standard
  is active with `Office Test – Standard / Level Head / Spot Elevation`.
- Found and fixed a real defect: built-in descriptions longer than `MAX_TEXT` broke Duplicate.
- Found and fixed the reason "Marker does not change": several spot types were in the standard and
  the wrong one was edited; now a standard owns one and the UI shows only it.
- Separately: `/usr/bin/bimcraft` (an installed older build) was running, and the bridge could point
  at it. Checks must use `BIMCraft-040/target/debug/bimcraft`.

## 16. Next step (out of scope)

1. **Projection** — apply it to views on sheets and to section/elevation marks.
2. **Several types per standard** — for example a separate arrow type for radial/diameter, a role →
   type map, and UI for several types.
3. **One undo for Apply of an own standard** — merge save + apply into one transaction.
4. **Import with name/replacement choice in the UI** — a collision dialog, `replace` from the
   interface.
5. **`.bimstd` versions and migrations**, signature/source of a standard.
6. **A global user standard library** (currently only a project and a file).
7. **A built-in GB** — only with checked data and sources.
8. **Automatic rename of type names when a standard is renamed**, if it is wanted.
