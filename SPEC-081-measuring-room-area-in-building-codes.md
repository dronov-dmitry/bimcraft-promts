# SPEC-081. How room area is measured in Building Codes → Rooms and Habitability

- **Number:** SPEC-081
- **Date:** 2026-12-12
- **Status:** ready for implementation
- **Addendum:** 2026-12-12 — per-wall area measurement, Room Area Computation → `By Wall` mode (section 11)
- **Related documents:** `docs/areas/building-codes.md`, `docs/building-code-plan.md`, SPEC-031 (areas with openings), SPEC-036 (units)
- **Current project version at the time of writing:** `BIMCraft-078`; at the time of the addendum — `BIMCraft-080`

## 1. Task

Add to the **`rooms`** section of Building Codes (in the interface — the **Rooms and Habitability** item in the section list of the **Architectural** tab) information about **how a room's area is measured**:

1. at the **inner finished surfaces** of walls and partitions (`finish`);
2. at the **centre lines** of walls (`centre`);
3. separately — how to measure the **shared wall between separate units** (dwellings, tenants): at its own face (`finish`) or at its axis (`centre`).

The information must be:

- a code rule, visible and editable in Building Codes;
- with a source (document, clause), like all other rules;
- tied to the existing project setting `Model::room_area` (Room Area Computation), but must **not change it silently**;
- visible in `code_check` and in the interface, with the ability to apply the code's method with one button.

Important: sections 1–10 add **information and a discrepancy check**, not a new boundary algorithm. In them `Model::room_area` is a single project setting for all walls, and `unit_boundary` documents the convention of the standard but does not recompute the room. **Section 11** extends the spec: it introduces per-wall area measurement (a third mode, `By Wall`) and a new wall parameter; it also changes the model, room geometry, commands, `code_check` and the interface.

## 2. Normative basis (what exactly must be shown)

Below are the facts the rule rests on. They should also be shown in the rule's source, so the user understands why `finish` is right for a Ukrainian/Russian project and `centre` on the inter-dwelling wall for a Brazilian one.

| Document                                                  | Room area                                                                                                                                              | Shared wall between units                                                       |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| **Russia, Rosreestr order P/0393**, annex 2, clauses 11.1 and 12.1 | "between the inner surfaces of walls and/or partitions"                                                                                     | the axis is not used: each dwelling is measured to its own surface               |
| **Ukraine, DBN V.2.2-15:2019**, annex A, clause A.6       | "між опорядженими поверхнями стін і перегородок на рівні підлоги" (between the finished surfaces of walls and partitions at floor level)                 | the axis is not used: each dwelling is measured to its own finished surface      |
| **ISO 9836:2011**                                         | net floor area — between the enclosing elements, by clear dimensions; the "wall centre" method is named as one of the concepts, but the standard itself does not apply it | the axis — only as a concept for gross/part of the building                     |
| **DIN 277:2021-08**, § 6.1–6.2                            | NRF — by the clear dimension (`lichtes Maß`), between the elements                                                                                      | the axis (`Mitte der gemeinsamen Wand`) — only when BGF is computed for part of the building |
| **ABNT NBR 12721:2006**, clause 5.3                       | unit area: the outer faces of external walls, the faces of walls to shared areas                                                                       | the **axis** of walls to neighbouring autonomous units (half of each)            |
| **RICS / BOMA Z65.1**                                     | usable area — up to the inner surfaces                                                                                                                 | the axis — for partitions between tenants and for a party wall in GEA            |

The conclusion the rule must convey:

- for a **room's area** in Russia/Ukraine — `finish` (the inner finished face);
- the axis is **not** a way to measure a room under the standard, but a way to split a **shared** wall between separate units (section 11 lets the project set axes on an individual wall, but that is already a project decision, not a rule of the code);
- therefore the model has two independent quantities:
  - `area_measure` — how a room's area is measured (`finish` / `centre` / `unstated`);
  - `unit_boundary` — how the shared wall between units is measured (`finish` / `centre` / `unstated`).

## 3. Data model

### 3.1. New types

In `crates/core/src/codes/checks.rs`, next to `RoomRules`:

```rust
/// Where a code measures a room's floor area.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum AreaMeasure {
    /// The code states no method: the project's Room Area Computation holds.
    #[default]
    Unstated,
    /// At the walls' centre lines (a gross-area convention).
    Centre,
    /// At the walls' finish faces: the floor inside them (net area).
    Finish,
}

impl AreaMeasure {
    pub const ALL: [AreaMeasure; 3] = [AreaMeasure::Unstated, AreaMeasure::Centre, AreaMeasure::Finish];

    pub fn name(self) -> &'static str {
        match self {
            AreaMeasure::Unstated => "unstated",
            AreaMeasure::Centre => "centre",
            AreaMeasure::Finish => "finish",
        }
    }

    pub fn label(self) -> &'static str {
        match self {
            AreaMeasure::Unstated => ui_msg!("Not stated"),
            AreaMeasure::Centre => ui_msg!("At wall centre line"),
            AreaMeasure::Finish => ui_msg!("At wall finish"),
        }
    }
}

/// Where a code measures the wall shared by two separate units (dwellings, tenants).
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum UnitBoundary {
    #[default]
    Unstated,
    /// Each unit measures to its own face; the wall's thickness is outside both.
    Finish,
    /// Each unit measures to the wall's axis: half the wall each.
    Centre,
}
```

`UnitBoundary` gets the same `name()`/`label()`; a shared trait can be extracted, but for the first implementation two methods are enough.

### 3.2. Fields of `RoomRules`

Add to `RoomRules` (`codes/checks.rs:250`):

```rust
#[derive(Clone, Debug, Default, PartialEq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RoomRules {
    /// Where the code measures a room's area; `unstated` when it says nothing.
    #[serde(default)]
    pub area_measure: AreaMeasure,
    /// Where the code measures a wall between two separate units.
    #[serde(default)]
    pub unit_boundary: UnitBoundary,
    pub kinds: Vec<RoomKind>,
}
```

Do **not** add `skip_serializing_if`: `unstated` must appear in every allowed `rooms` section, so the row is visible in the UI and in the XML export, even if the code says nothing. This is a data rule, not a project field, so for sections 1–10 `FORMAT` is not raised (section 11 adds project fields and raises it — see 11.5).

`RoomRules::check` needs no addition: both enums are validated by deserialization (`serde(rename_all = "lowercase")`), an unknown string is a file error. If a separate message is wanted, add:

```rust
// both enums deserialize only their names; nothing numeric to range-check.
```

`RoomRules::kind_of` does not change.

### 3.3. Compatibility

- An old file without `area_measure`/`unit_boundary` reads as `unstated`/`unstated`.
- An old XML without these rules reads the same way; `complete` may fill them from the base code if the base has them.
- `check_as::<RoomRules>` serializes the struct back, so after the first save/export the fields appear as `"area_measure": "unstated", "unit_boundary": "unstated"`. This is expected.
- `Model::check` does not change: code rules do not check the model at this level.

## 4. Code data

### 4.1. The Ukrainian code `ua-dbn`

Add to `sections.rooms`:

```text
"area_measure": "finish",
"unit_boundary": "finish"
```

And to `sources`:

```text
"rooms.area_measure": "ДБН В.2.2-15:2019 Annex A.6; ДБН В.2.2-9:2018 Annex A.6: the area is measured between the finished surfaces of walls and partitions. A wall shared by two dwellings is measured to each dwelling's own face; its axis is not used.",
"rooms.unit_boundary": "ДБН В.2.2-15:2019 Annex A.6: each dwelling's rooms are measured between its own finished surfaces, so the thickness of a shared wall is outside both; no half-wall."
```

Do not touch `kinds`.

### 4.2. The Italian code `it-dm-1975`

Add to `sections.rooms`:

```text
"area_measure": "finish",
"unit_boundary": "finish"
```

Source:

```text
"rooms.area_measure": "D.M. 5 luglio 1975: superficie utile, measured inside the walls; the axis is not used.",
"rooms.unit_boundary": "D.M. 5 luglio 1975: each dwelling is measured to its own internal face at a shared wall."
```

This shows the rule works not only for the Ukrainian code.

### 4.3. Codes that state no method

`generic.json`, `ibc.json` and the other architectural codes do **not** get the fields: after serialization they show `unstated`, and the UI says "The code states no method; the project's setting holds". Do not attribute to IBC a method its text does not have.

### 4.4. An example of "axis between units"

So that the `unit_boundary: "centre"` rule is not just theory, add a test code to `codes/tests.rs` (not a shipped file) or a separate small `nbr-12721`-like fixture:

```json
{
  "code": "nbr-12721-test",
  "discipline": "architectural",
  "name": "NBR 12721 (test fixture)",
  "sections": {
    "rooms": {
      "area_measure": "finish",
      "unit_boundary": "centre",
      "kinds": []
    }
  },
  "sources": {
    "rooms.unit_boundary": "ABNT NBR 12721:2006 5.3: the axis of a wall between autonomous units."
  }
}
```

Shipping such a code in the library is **not required**: NBR 12721 has no rooms section, and inventing one just for the demo is not worth it. The fixture is enough for the test.

## 5. Interface

### 5.1. Where it is visible

In the UI, "Rooms and Habitability" is an item in the left list of sections of the **Architectural** tab, not a separate top-level tab. The tab structure does not need to change. Inside the section there already are:

- a table of rules (Rule, Value, From, Source);
- an always-open block of room kinds (`room_kinds`).

The new rows appear above `Kinds of Room`:

- `Area Measured At` — `Not stated` / `At wall centre line` / `At wall finish`;
- `Shared Wall Between Units` — `Not stated` / `At the finish faces` / `At the wall centre line`.

### 5.2. Labels

In `crates/ui-egui/src/codes.rs`:

- in `RULES` (currently `[...; 24]`) increase the length to 26 and add:

```rust
("rooms", "area_measure", "Area Measured At", ""),
("rooms", "unit_boundary", "Shared Wall Between Units", ""),
```

- in `choices` add:

```rust
"area_measure" => &[
    ("unstated", "Not stated"),
    ("finish", "At wall finish"),
    ("centre", "At wall centre line"),
],
"unit_boundary" => &[
    ("unstated", "Not stated"),
    ("finish", "At the finish faces"),
    ("centre", "At the wall centre line"),
],
```

`said` and the editor already support a row with `choices`: the table shows a label, opening it shows a dropdown. Mark the new labels with `msg!`/`t` and run `cargo i18n update`.

### 5.3. Status line and button

In the `rooms` section, above `room_kinds`, show a status line:

- if `area_measure == unstated`:
  - "The code states no method; the project's Room Area Computation holds."
- if the method matches:
  - project `centre`/`finish`: "The project and the code both measure room areas at … ."
  - project `wall`: "The project measures each wall as it is set; every wall agrees with the code at … ."
- if it does not match:
  - project `centre`/`finish`: "The project measures room areas at …; this code at … ." + a **Use the Code's Measurement** button;
  - project `wall`: "The project measures each wall as it is set; not every wall agrees with the code at … ." + a **Use the Code's Measurement** button.

The comparison is the same as in `code_check` (6.2): in `wall` mode every room-bounding wall is inspected (`Model::wall_area`), not a single `Model::room_area` value.

The button performs exactly one command. The dialog does not call `self.run` from the section function: it collects actions into `Actions`, and `codes_window` performs the command after the modal closes. Therefore:

1. in `struct Actions` (`crates/ui-egui/src/codes.rs:1472`) add a field:

```rust
/// Measure room areas as the code says, from the Rooms section's button.
measure: Option<bimcraft_core::model::RoomArea>,
```

2. in the `rooms` section block (next to `room_kinds`), on the button click:

```rust
if ui.button(t("Use the Code's Measurement")).clicked() {
    actions.measure = Some(at);
}
```

3. in `BimApp::codes_window`, after `Modal::show`, before handling OK/Apply:

```rust
if let Some(at) = a.measure {
    tried(self, &mut d, "room_area", json!({"at": at.name()}));
}
```

This is one undo record; after it the row becomes "both". The button does not appear for `unstated`. The button does not touch the section's rules that have not yet been applied with OK/Apply: it changes only the project setting `room_area`.

There is no separate button for `unit_boundary`: `unit_boundary` is about the shared wall between separate units, and it still cannot be set individually for a specific wall. Below the row is a caption: "The shared-wall rule is the standard's convention until dwellings are modelled; the per-wall measurement (section 11) is a separate setting." (English source, translations by the general rule).

### 5.4. The rule card

The card (Rule, From, Source) already shows `sources["rooms.area_measure"]` and `sources["rooms.unit_boundary"]`. Nothing new is required; verify that for `ua-dbn` it shows the Ukrainian text with clause A.6.

## 6. Commands and reports

### 6.1. `building_code`

No new parameters. The rules reach the response as ordinary rules of the `rooms` section:

```json
{
  "rooms": {
    "area_measure": "finish",
    "unit_boundary": "finish",
    "kinds": []
  }
}
```

`code_rules` shows them with a source and a layer. `building_code_export` writes them as ordinary `<rule name="area_measure" value="finish" .../>`.

### 6.2. `code_check`

Add a top-level block to the response (not a `Finding`: `Finding` has `value`/`limit` as numbers, while a method is text):

```json
{
  "elements": [],
  "count": 0,
  "room_area": {
    "project": "centre",
    "code": "finish",
    "unit_boundary": "finish",
    "agrees": false,
    "message": "The project measures room areas at the wall centre lines; this code at the wall finish."
  }
}
```

In `RoomArea::Wall` mode (`project: "wall"`) the block is extended with wall counters, otherwise there is no `walls` field:

```json
{
  "elements": [],
  "count": 0,
  "room_area": {
    "project": "wall",
    "code": "finish",
    "unit_boundary": "finish",
    "walls": { "finish": 12, "centre": 3 },
    "agrees": false,
    "message": "The project measures each wall as it is set: 12 at the wall finish, 3 at the wall centre line; this code measures rooms at the wall finish."
  }
}
```

Rules:

- `agrees = true` if the code is `unstated`;
- in `centre`/`finish` projects: `agrees = true` if the method matches `Model::room_area`, otherwise `false`;
- in a `wall` project: `agrees = true` only if **every** room-bounding wall of the model is measured the code's way (`Model::wall_area`); otherwise `false`;
- `walls` — how many room-bounding walls (`Wall::room_bounding`) of the model are currently measured `finish` and how many `centre`, by their effective value; counted over the whole model, regardless of `ids`, just like the block itself; if there are no walls, `agrees = true` (nothing to violate);
- `message` — English (core diagnostics), 1–2 sentences, without "fix this";
- the block is always present, even with `unstated` (`code: "unstated", agrees: true`).

This does not make rooms "bad": `count` and `elements` do not change.

### 6.3. `inspect`

Add next to the existing `room_area`:

```json
{
  "room_area": "centre",
  "room_area_code": "finish",
  "room_area_agrees": false
}
```

`room_area` already exists (the project); in `By Wall` mode it equals `"wall"`, and `room_area_agrees` is computed by the rule above. The new fields are read-only; `room_area` is not changed by the `building_code`/`code_check` commands.

### 6.4. Model warnings

Do **not** add the discrepancy to `Model::warnings()` by default: it is not a model error but an informational discrepancy, and it would be noise in every project. If the owner wants it — as a separate decision; not in this spec.

## 7. Tests

### 7.1. Core

1. **An old file reads as `unstated`.**

   ```rust
   #[test]
   fn a_room_section_without_a_measure_reads_as_unstated() {
       let (m, left) = Model::read(&json!({
           "format": crate::model::FORMAT,
           "room_area": "finish"
       }).to_string()).unwrap();
       assert!(left.is_empty());
       assert_eq!(m.rules::<RoomRules>().area_measure, AreaMeasure::Unstated);
       assert_eq!(m.rules::<RoomRules>().unit_boundary, UnitBoundary::Unstated);
   }
   ```
2. **`ua-dbn` says `finish`/`finish`.**

   ```rust
   #[test]
   fn the_ukrainian_code_measures_rooms_at_the_finished_faces() {
       let c = code("ua-dbn").unwrap();
       let r = c.rooms();
       assert_eq!((r.area_measure, r.unit_boundary), (AreaMeasure::Finish, UnitBoundary::Finish));
       assert!(c.source("rooms", "area_measure").is_some());
       assert!(c.source("rooms", "unit_boundary").is_some());
   }
   ```
3. **`code_check` reports the discrepancy.**
   - project `room_area = centre`, code `ua-dbn`: `room_area.agrees == false`, `project == "centre"`, `code == "finish"`;
   - project `room_area = finish`: `agrees == true`;
   - code `generic`: `code == "unstated"`, `agrees == true`.
4. **`inspect` returns `room_area_code`/`room_area_agrees`.**
5. **`building_code` and `code_rules` see the new rules; the XML round-trip does not lose them.**
6. **The `unit_boundary: centre` fixture** reads and shows as `centre`; the model does not change `room_area` (verify that `s.model.room_area` is unchanged).
7. **`room_area` does not change because a code is selected:** `building_code {set: "ua-dbn"}` does not touch `Model::room_area`; only the `room_area` button/command changes it.

### 7.2. UI (egui_kittest)

1. **The rows are visible.** Open Manage > Building Codes, the Architectural tab, the Rooms and Habitability section; find `Area Measured At` and `Shared Wall Between Units`; for `ua-dbn` the values are "At wall finish" / "At the finish faces".
2. **Selection in the dropdown.** Change `area_measure` to "At wall centre line"; the rule becomes modified by the project (`Changed: the code says …`), Reset restores `finish`, Undo reverts.
3. **The button.** With `room_area = centre` and the code `ua-dbn`, the **Use the Code's Measurement** button is visible; clicking changes `session.model.room_area` to `finish` and the row says "both"; one Undo restores `centre`.
4. **`unstated`.** For `generic` the rows show "Not stated", there is no button, and the text is "The code states no method…".
5. **Translations.** The new labels do not stay English in a translated interface; `nothing_a_translated_interface_shows_is_left_in_english` passes.

### 7.3. Compatibility

- A project saved before the spec opens without `left_out`; `room_area` is unchanged; `RoomRules` gets `unstated`.
- An XML file of the old format reads; the new rules are not required.
- `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` — per the project rules; the user runs the tests unless otherwise permitted.

## 8. Acceptance criteria

- [ ] `RoomRules` has `area_measure` and `unit_boundary`; an unknown string is an error; absence is `unstated`.
- [ ] In the Rooms and Habitability section of the UI both rows exist with dropdowns and sources.
- [ ] `ua-dbn` (and `it-dm-1975`) show `finish`/`finish` with a source; `generic`/`ibc` — `unstated`.
- [ ] `code_check` returns a `room_area` block with `project`, `code`, `unit_boundary`, `agrees`, `message`; in `By Wall` mode — also `walls` with counters; `Finding` does not change.
- [ ] `inspect` returns `room_area_code` and `room_area_agrees`; `room_area` may be `"wall"`.
- [ ] The **Use the Code's Measurement** button changes `room_area` with one command and one Undo.
- [ ] Selecting a code by itself does **not** change `room_area`.
- [ ] Old files and XML read; for code rules `FORMAT` is not raised, while the fields of section 11 raise it once (see 11.5).
- [ ] A wall has an `Area Measured At` parameter; in `centre`/`finish` modes it shows the project value, is grey and not editable; in `By Wall` it is editable on each wall.
- [ ] A room in `By Wall` mode is computed per wall; a mixed outline closes and yields the expected area.
- [ ] The documentation `docs/areas/building-codes.md` is extended with a paragraph on the measurement method and on the fact that `unit_boundary` is a convention until dwellings are modelled.

## 9. Out of scope

- **Different methods for the two faces of the same wall** (outer and inner, different finish layers) — a wall is measured as a whole: at its axis or at its finished face. Section 11 sets the method per wall, not per face.
- **Automatically following `room_area` after the code** when a code is selected — explicitly forbidden in this spec: the user changes the setting with a button, so there are no unexpected recomputations.
- **Recomputing frozen rooms** (`frozen`) — do not touch; their boundaries stay as they were (including a boundary taken in `By Wall` mode; see 11.4).
- **Daylight/insolation** — `light_min` does not change, that is a separate topic.
- **Translating the rules into Ukrainian** — a separate localization task.

## 10. Open questions

1. **Is `unit_boundary` needed in the UI if the model does not apply it?** Yes: it explains why the axis is not used in the Ukrainian code and prepares the ground for future dwellings. If the owner considers it superfluous, the field can be kept in the data only, without a row in the table.
2. **Should the discrepancy be shown in `warnings`?** Not in this spec, to avoid noise. If needed — as a separate decision, with text and the ability to turn it off.
3. **What to do with `generic`?** Currently `unstated`: this is honest. An alternative is `centre`, like Revit's default, but that would attribute to the code a rule it does not have.
4. **The `code_check` format.** The `room_area` block is top-level, not a `Finding`. If a textual `Finding` appears later, it can move there, but that changes the response format and the tests.
5. **Is the wall parameter needed in schedules and IFC?** Not in this spec: it is a system parameter, visible in Properties and `query_elements`, and is not exported to IFC. If needed — as a separate decision, as a wall property.

## 11. Addendum: per-wall area measurement (`By Wall`)

- **Where:** `crates/core/src/model.rs` (`RoomArea`, `Wall`, `Model`, `Kept`), `crates/core/src/rooms.rs`, `crates/core/src/commands.rs`, `crates/core/src/crosscheck.rs`, `crates/core/src/cowork.rs`, `crates/core/src/codes/{command,checks}.rs`, `crates/ui-egui/src/lib.rs`, `crates/ui-egui/src/properties.rs`.
- **Compatibility:** this addendum needs a `FORMAT` bump (see 11.5), unlike the code rules of sections 1–10.

### 11.1. Task and behaviour

Add a third mode to Room Area Computation and make the measurement method a property of the wall:

1. Every wall gets a system parameter **`Area Measured At`** (`Wall::room_area`): `At wall centre line` or `At wall finish`.
2. In the project setting Room Area Computation (Manage) a third item appears: **`By Wall`**.
3. While the project setting is `centre` or `finish`:
   - on every wall the parameter shows the project value (`At wall centre line` or `At wall finish`);
   - the parameter row is grey, the dropdown does not open, the value does not change;
   - rooms are computed by the global value.
4. After choosing **`By Wall`**:
   - on every wall the parameter stops being grey and becomes editable;
   - on each wall `At wall centre line` or `At wall finish` can be chosen;
   - the room is computed per wall: one wall at its finished face, another at its axis.

An example of the expected scenario:

1. The project measures rooms `At wall finish`; all walls show `At wall finish` in grey, and the same value is used in the computation.
2. The user chooses `By Wall`. The wall rows become active and keep showing `At wall finish`.
3. They switch one partition to `At wall centre line`. The room grows by half the thickness of that partition on the partition's side; the other walls are still measured at the finish.
4. If the global `At wall finish` is chosen again, all walls show `At wall finish` in grey, and the partition's own choice is kept hidden and returns on the next `By Wall`.

This is a **system parameter of the wall**, like `Room Bounding`, not a Project Parameter: it does not live in `Wall::params`, it cannot be renamed or deleted, and every wall has it.

### 11.2. Data model

In `crates/core/src/model.rs`, next to the current `RoomArea`:

```rust
/// Where a project measures its rooms' areas: at the walls' centre lines, at their finish faces,
/// or each wall as its own `room_area` says.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum RoomArea {
    #[default]
    Centre,
    Finish,
    /// Each wall's own measurement, or `Model::room_area_default` where a wall has none.
    Wall,
}

/// How one wall bounds a room: at its centre line or at its finish face.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum WallArea {
    #[default]
    Centre,
    Finish,
}

impl RoomArea {
    pub const ALL: [RoomArea; 3] = [RoomArea::Centre, RoomArea::Finish, RoomArea::Wall];

    pub fn name(self) -> &'static str {
        match self {
            RoomArea::Centre => "centre",
            RoomArea::Finish => "finish",
            RoomArea::Wall => "wall",
        }
    }

    pub fn label(self) -> &'static str {
        match self {
            RoomArea::Centre => ui_msg!("At wall centre line"),
            RoomArea::Finish => ui_msg!("At wall finish"),
            RoomArea::Wall => ui_msg!("By Wall"),
        }
    }

    /// The measurement every wall takes while the project isn't `By Wall`.
    pub fn uniform(self) -> Option<WallArea> {
        match self {
            RoomArea::Centre => Some(WallArea::Centre),
            RoomArea::Finish => Some(WallArea::Finish),
            RoomArea::Wall => None,
        }
    }
}
```

`WallArea` gets the same `ALL`, `name`, `parse` and `label`; the labels are the same `At wall centre line` / `At wall finish`, to avoid duplicating translations. `RoomArea::parse` accepts three names.

In `Wall` (`model.rs:469`), next to `room_bounding`:

```rust
/// How this wall measures a room when the project measures rooms by wall; none: follow
/// `Model::room_area_default`. Ignored while the project measures rooms uniformly.
#[serde(default, skip_serializing_if = "Option::is_none")]
pub room_area: Option<WallArea>,
```

In `Model` (`model.rs:5713`), next to `room_area`:

```rust
/// The last centre/finish measurement the project itself set: what a wall without its own
/// `room_area` follows in `RoomArea::Wall`.
#[serde(default)]
pub room_area_default: WallArea,
```

`room_area_default` is not a separate interface item. It is needed so the `finish` → `By Wall` transition does not lose the value: walls without their own choice keep being measured `finish` until the user switches them. The command that sets `centre`/`finish` also updates `room_area_default`; the `By Wall` command does not touch it. Thus switching the mode stays O(1) and does not rewrite all walls.

The effective value:

```rust
impl Model {
    /// How `wall` measures a room under the project's setting.
    pub fn wall_area(&self, wall: &Wall) -> WallArea {
        match self.room_area {
            RoomArea::Centre => WallArea::Centre,
            RoomArea::Finish => WallArea::Finish,
            RoomArea::Wall => wall.room_area.unwrap_or(self.room_area_default),
        }
    }

    /// Whether the desktop may edit a wall's own measurement.
    pub fn wall_area_editable(&self) -> bool {
        self.room_area == RoomArea::Wall
    }
}
```

| `Model::room_area` | `Wall::room_area`    | `Model::wall_area`  | The row in Properties            |
| ------------------ | -------------------- | ------------------- | ------------------------------- |
| `centre`           | anything (ignored)   | `centre`            | `At wall centre line`, grey     |
| `finish`           | anything (ignored)   | `finish`            | `At wall finish`, grey          |
| `wall`             | `None`               | `room_area_default` | the default value, active       |
| `wall`             | `Some(area)`         | `area`              | the own value, active           |

A wall's own value is not erased when switching to the global mode: it simply does not take part in the computation and applies again in `By Wall`. This holds for the file as well as for Undo. That is why the parameter "switches" on all walls in the interface and in the computation, not in storage: otherwise a change of the global mode would rewrite all walls, lose the user's choice, and cost O(walls) per switch.

### 11.3. Commands

**`room_area`.** `at` accepts `centre`, `finish`, `wall`:

```rust
if let Some(name) = string(c, p, "at")? {
    let at = RoomArea::parse(&name)
        .ok_or_else(|| bad(c, format!("`at` is centre, finish or wall, not `{name}`")))?;
    if at != s.model.room_area {
        let m = s.model_mut();
        m.room_area = at;
        if let Some(area) = at.uniform() {
            m.room_area_default = area;
        }
    }
}
Ok(json!({"at": s.model.room_area.name()}))
```

This is still one record and one Undo; walls are not rewritten. Extend the command documentation (`commands.rs:3440`) with `wall`.

**`modify`.** A wall accepts `room_area: "centre" | "finish" | null`:

- `"centre"`/`"finish"` sets the wall's own value;
- `null` clears it, and the wall follows `room_area_default` again;
- the field is accepted in any project mode (a file, a script, an agent can prepare the value), but in the global mode it does not affect the computation; the interface does not change it in the global mode.

**`wall`.** When creating a wall — an optional `room_area` with the same names.

**Reading.** The wall's `element_json` (`commands.rs:5302`) adds `"room_area": "centre" | "finish" | null` — the own value, not the effective one. `query_elements` and Properties get it from there; the UI computes the effective value via `Model::wall_area`.

**Co-Work.** Add `room_area_default` to the `settings!` list (`crates/core/src/cowork.rs:123`), otherwise a guest will not see a change of the default value.

**Other commands.** `copy`/`paste`, `insert`, and file reading carry `Wall::room_area` as an ordinary wall field. `building_code`/`code_check` do not change it.

### 11.4. Room geometry

Currently `rooms.rs` keeps two plans per level: `(level, at == Finish)`, and `Model::room_lines_in` knows only `Centre`/`Finish`. In `By Wall` the plan depends on each wall's effective value.

1. **Plan key.** `Rooms::plan(level, at)` and `derived::room_plan` get the key `(Guid, RoomArea, WallArea)` — the level, the project mode and `room_area_default`. The third field is needed so that Undo of a change of the default value does not leave a stale plan: the plan itself is rebuilt by element version, and the project setting is not part of it. `RoomArea`/`WallArea` get `Hash`.

2. **`Model::room_lines_in(level, RoomArea::Wall, index)`.** For each room-bounding wall of the level `Model::wall_area` is taken:

   - `WallArea::Centre` — its centre line (as in the centre plan);
   - `WallArea::Finish` — the edges of its filtered outline (`walls::outline_filtered`, as in the finish plan).
     Room separators and the faces of room-bounding columns are added to the lines (columns have no axis, they are always by faces).

3. **Closing a mixed corner.** The chosen wall line is extended to the chosen line of the wall it meets: a finished face goes to the axis of a neighbour measured at its axis, and an axis goes to the face of a neighbour measured at the finish. This is the same extension that `to_centre` already does for separators. A free end of a wall keeps its end face. Therefore a rectangular room stays rectangular instead of getting a step in the corner; a test for an L-corner and a T-junction is mandatory.

4. **Separators.** A separator drawn to a face is extended to the chosen boundary of every wall it meets: to the axis for `Centre`, to the finished face for `Finish`.

5. **`Plan.walls`.** Only the outlines of walls measured `Finish` enter the plan: a point inside such a wall does not belong to the room. Walls measured at the axis are not in this list — a point inside them belongs to the room on its own side, as in the centre plan.

6. **`Rooms::holding`.** The "point inside a wall" check stops being "only when `at == Finish`": it looks at the plan's walls, i.e. the effective `Finish` walls. For `Centre` the list is empty and the behaviour is as before.

7. **`Rooms::room_at`, `component`, `room_holding`.** Do not change: whether a point belongs to a room is still determined by the centre plan, regardless of where the project measures the area.

8. **Frozen rooms.** `Kept` (`model.rs:1364`) gets a third field:

   ```rust
   /// The boundary with each wall's own measurement, taken when the room was frozen.
   #[serde(default, skip_serializing_if = "Option::is_none")]
   pub each_wall: Option<Region>,
   ```

   `Kept::at` answers `RoomArea::Wall` with this field; `Kept::map` moves it too. `Model::freeze` (currently computes `centre` and `finish`) also computes `RoomArea::Wall`. Old frozen rooms get `each_wall` from their previous boundary when the file is read (see 11.5), so a change of mode does not make them "unclosed"; new freezes store all three.

The computation stays per level: a level's plan is built once for the effective set of values and reused, as now.

### 11.5. Compatibility and `FORMAT`

- An old file without `Wall::room_area` reads as `None`; without `room_area_default` — as `Centre`; `room_area` stays `centre`/`finish`.
- **`FORMAT` is raised by one.** Reason: the old code does not know `"room_area": "wall"` and must not silently read a new file as an old one. A step is added to `Model::migrate`:
  1. `room_area_default` ← `room_area`: a file with `finish` becomes `Finish`, a file with `centre` becomes `Centre` (otherwise the first switch to `By Wall` would show the wrong value);
  2. for frozen rooms without `each_wall`, the field is filled with their previous boundary according to the saved mode (`centre` or `finish`), so the freeze keeps working in `By Wall` too.
- A new file saved with the value `wall` is rejected by an old application by `format`, rather than read with an enum error.
- Code rules (`RoomRules`) and XML do not change because of this: `AreaMeasure` stays `Unstated`/`Centre`/`Finish`, without `Wall` — the standard has no "per wall".
- `crosscheck.rs:136` gets the branch `RoomArea::Wall => "wall"`; `inspect` already prints `room_area.name()`.
- `RoomArea::ALL` now has three elements: update the tests that expect two menu items.

### 11.6. Interface

**Manage > Room Area Computation.** The menu shows all three `RoomArea::ALL` items: `At wall centre line`, `At wall finish`, `By Wall`. Choosing `By Wall` runs `room_area {"at": "wall"}`. The button's hint is still "now …"; for `By Wall` — "now by wall".

**Wall Properties.** In `crates/ui-egui/src/properties.rs`, to the rows of the `wall` category (after `Room Bounding`, line 197) add:

```rust
("Constraints", "room_area", msg!("Area Measured At"), WallAreaChoice),
```

`WallAreaChoice` is a new `RowKind` (not `Choice`): the row must show the effective value, not only the own one, and must be able to be disabled.

- In the project mode `centre`/`finish` the row shows the project value, is drawn via `ui.add_enabled_ui(false, ...)` (grey), and no choice is sent.
- In `By Wall` mode the row is active. It shows `Model::wall_area`: the own value or `room_area_default`.
- Choosing an item sends `modify` with `{"ids": [...], "room_area": "centre" | "finish"}` — one command, one Undo. This also works for several selected walls.
- If the selected walls have different effective values, the row shows `Varies`; a choice sets one value on all of them.
- The own hidden value is not erased and not shown in the global mode; it returns in `By Wall`.
- The row exists only for walls: columns have no axis, they are always measured by faces.

**Translations.** Mark the new labels `By Wall` and `Area Measured At` with `msg!`/`ui_msg!` and run `cargo i18n update`; `At wall centre line`/`At wall finish` already exist and are reused.

### 11.7. Relation to Building Codes

- `AreaMeasure` and `UnitBoundary` from sections 3–4 do not change: the code does not get `By Wall`. The **Use the Code's Measurement** button still sets the global `centre`/`finish`, i.e. switches all walls into the grey mode and does not erase their own values. If `By Wall` is chosen again afterwards, the walls' previous values return.
- `code_check` and `inspect` take `project: "wall"` into account by the rules of 6.2 and 6.3: `agrees` is true only when every room-bounding wall is measured the code's way (or the code is `unstated`), and `walls` shows the counters.

### 11.8. Tests

**Core.**

1. **The effective value.** `centre`/`finish` ignore `Wall::room_area`; `wall` without an own value takes `room_area_default`; `wall` with an own value takes it.
2. **`room_area {"at": "wall"}`** sets `Model::room_area = Wall`, does not change `room_area_default`, does not touch walls, and is reverted by one Undo.
3. **`modify`** sets and clears `Wall::room_area` (`null`), the value survives `save`/`read`.
4. **Mixed area.** A rectangle on axes of 4000 × 3000 mm, wall thickness 200 mm:
   - all `centre` — 12.00 m²;
   - all `finish` — 3.8 × 2.8 = 10.64 m²;
   - one long wall `finish`, three `centre` — 4.0 × 2.9 = 11.60 m².
5. **A mixed L-corner and a T-junction** close; the area matches a hand calculation (the finish line is extended to the neighbour's axis).
6. **`room_at`** still determines membership by the centre plan: a point in a wall measured `finish` belongs to the room on its side of the axis; `holding` still returns that wall, because the point lies in its body. For a `centre` wall `holding` does not return it.
7. **Freezing.** A room frozen in `By Wall` stores `centre`, `finish` and `each_wall`; switching modes does not change its boundary. An old frozen room behaves the same after migration.
8. **`code_check`** in `project: "wall"` returns `walls` and `agrees` per wall; `inspect` — `"wall"`.
9. **Migration.** A file with `room_area: "finish"` gets `room_area_default: "finish"`; a file with `"centre"` gets `"centre"`; old frozen rooms get `each_wall`; `left_out` is empty.
10. **`crosscheck`** prints `"wall"`.

**UI (egui_kittest).**

1. **The menu.** Room Area Computation shows three items; choosing `By Wall` changes `session.model.room_area`.
2. **The grey row.** With `finish` the wall row shows `At wall finish` and does not open; with `centre` — `At wall centre line`. Switching the project to `By Wall` enables the row and does not change the shown value.
3. **Editing a wall.** In `By Wall`, switching one wall to `At wall centre line` changes the room's area; one Undo restores both the value and the area.
4. **Several walls.** For selected walls with different values the row shows `Varies`; a choice sets one value on all of them.
5. **Translations.** `By Wall` and `Area Measured At` do not stay English in a translated interface.

**Compatibility.** An old project without `room_area` fields opens without `left_out`; old code XML reads; `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` — per the project rules; the user runs the tests unless otherwise permitted.

### 11.9. Acceptance criteria of the addendum

- [ ] `RoomArea` has a third variant `Wall` (`"wall"`); `WallArea` — `centre`/`finish`; both round-trip to JSON.
- [ ] `Wall` stores `Option<WallArea>`; `Model` — `room_area_default`; the effective value is computed by `Model::wall_area`.
- [ ] Room Area Computation shows three items; `By Wall` does not rewrite walls and is one Undo.
- [ ] In the global mode the wall row is grey, shows the project value and is not editable; in `By Wall` it is active and edits each wall.
- [ ] A mixed room outline closes; the test with the numbers 12.00 / 10.64 / 11.60 m² passes.
- [ ] A wall's own value is preserved when switching to the global mode and returns in `By Wall`.
- [ ] Old files open, `room_area_default` migrates, old frozen rooms do not lose their boundary.
- [ ] `code_check`/`inspect` take `"wall"` into account; `crosscheck` prints `"wall"`.
- [ ] `FORMAT` is raised once; the documentation `docs/areas/building-codes.md` and `docs/areas/levels-walls-roofs.md` are extended with a paragraph on the wall parameter and mixed measurement.

### 11.10. Out of scope of the addendum

- **A method per face of one wall** — only per wall as a whole.
- **Automatic recomputation of own values when the global mode changes** — values are not rewritten, only hidden; this protects against unexpected recomputations and preserves the user's choice.
- **The wall parameter in schedules and IFC** — not in this spec (see open question 5).
- **Frozen rooms** are not recomputed; their boundaries stay as they were.
