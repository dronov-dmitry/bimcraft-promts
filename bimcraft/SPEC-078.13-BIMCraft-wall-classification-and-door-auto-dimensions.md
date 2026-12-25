# SPEC-078.13. BIMCraft core: wall classification, door dimension planning and auto-update

- **Status:** task
- **Date:** 2026-12-19
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (in the plugins working folder `BIMCraft/` this is only a read-only copy; do not change it)
- **Consumer:** the `bimcraft-scripts` plugin, script 10 "Door dimensions" (SPEC-079.11), and also
  other plugins/scripts that need door position dimensions; issue
  [IPedrax/BIMCraft#759](https://github.com/IPedrax/BIMCraft/issues/759) (automatic door position
  dimensions relative to the nearest wall).
- **Related documents and code:**
  - `ТЗ-078.10-BIMCraft-контур-комнаты-и-маркер-размеров-для-плагинов.md` — dimension `marker`,
    `room_area`, room outline;
  - `ТЗ-078.12-BIMCraft-компактные-запросы-и-планирование-размеров.md` — `room_dimension_plan`,
    `box_hits`, `elements {count_only, only, categories}`, `host_info` flags;
  - `ТЗ-079.11-плагин-скрипт-10-размеры-положения-дверей.md` — script 10, the main consumer;
  - `ТЗ-079.8-плагин-скрипт-09-внутренние-размеры-комнат.md`,
    `ТЗ-079.9-плагин-ускорение-скрипта-09-и-скриптов-плагина.md` — the model of script 09;
  - `crates/core/src/commands.rs` — the `elements`, `dimension`, `type` commands, command
    registration;
  - `crates/core/src/commands/room_plan.rs` — a model of a native planner;
  - `crates/core/src/model.rs` — `Wall`, `WallType`, `Opening`, `Dimension`, `Reference`, `Face`,
    `Model::reference_line`, `Model::dimension_values`, `WallType`;
  - `crates/core/src/walls.rs`, `crates/core/src/rooms.rs`, `crates/core/src/geom.rs`,
    `crates/core/src/view3d.rs`, `crates/core/src/constraints.rs`;
  - `crates/core/src/engine.rs` — `Session::perform`, post-processing of an executed command,
    `constraints::keep`, `rooms::follow`, `groups::keep`;
  - `crates/plugin/src/runtime.rs` — `bimcraft.info` (`host_info`); `docs/areas/plugins.md` — ABI,
    plugin commands, `host_info`.
- **Task type:** extension of the BIMCraft core:
  1. a wall type function attribute (`WallFunction`: interior/exterior/…);
  2. a new read-only `door_dimension_plan` command — native selection of the door dimension
     position relative to the nearest wall;
  3. an optional `auto` field on `Dimension` and a same-named `dimension` command parameter for
     automatic re-placement of such dimensions when doors/walls move;
  4. a `door_dimension_plan` flag in `host_info`, a `function` field on a wall in `elements`,
     documentation.
  The plugin binary ABI 1–5, host imports, `describe`/manifest do not change. The project format
  stays `22`, the new fields are additive and optional (old builds reading 22 lose them on
  re-save, like `marker` from SPEC-078.10).

---

## 0. Working rules

- Work **in the real host repository** at the path above; do not change the `BIMCraft/` copy in the
  plugins folder.
- BIMCraft repository code, comments, UI strings, command help and documentation are **English**;
  this spec is Russian.
- **Do not run `cargo build` or tests** without a direct request from the user; `cargo check`,
  `cargo clippy` (without `--all-targets`) and `cargo fmt` are allowed.
- Command parameters are untrusted JSON: validate types, coordinate finiteness, array sizes and
  bounds; no `unwrap`/`expect`/`panic!`/`unsafe` outside tests; errors go through
  `bad(...)`/`Err(String)`.
- After any modifying command (`cmd.undoable`, except project replacement, `undo`, `redo`) door
  auto-dimensions are recomputed **inside the same transaction/Undo step** and cannot break the
  user's command: an error/inability to re-place leaves the dimension as it was.
- Do not break existing commands, responses and files: all changes are additive (new JSON keys,
  optional parameters, optional model/type fields). Old `elements`/`dimension`/`type` calls without
  new parameters must work as before (except the additive `function` key on a wall in `elements`,
  see 2.4).
- Do not add dependencies, do not change plugin ABIs or `plugin.json`.

---

## 1. Problem and goal

Issue #759 asks for a tool that:
- automatically finds interior doors;
- determines the nearest adjacent wall;
- computes the distance from the door to the wall and places the door position dimension relative
  to that wall;
- places the dimension line itself without overlapping other elements;
- supports different door orientations and wall configurations;
- automatically updates the dimensions when doors or walls move.

Currently the core does not provide this:

1. **There is no wall classification.** `WallType` (`model.rs`) contains only `thickness`,
   `layers`, `curtain`, `framing`; a wall in `elements` has no interior/exterior attribute. A
   script can identify an "interior" door only by heuristics on room geometry, without relying on
   the wall type (in Revit this is the "Wall Function" type parameter).
2. **There is no native door dimension planning.** The host has `room_dimension_plan`
   (SPEC-078.12) but no analogous command for a door: finding the nearest wall, choosing the jamb
   and a parallel wall face, selecting the dimension line position avoiding annotations/solid
   elements, and checking that `dimension` accepts the references all remain on the script's
   Python VM.
3. **There is no auto-update of placement.** A dimension is associative by value (references store
   the door and wall GUIDs, `Model::dimension_values` computes from the live model), but:
   - the "nearest wall" choice is not recomputed: if the door/wall moved, another wall may become
     the nearest one;
   - the dimension line position (`at`) is fixed and does not follow the door/wall;
   - VM scripts have no model-change events/hooks, so "updates itself" is possible only in the
     core.

Goal:

- **A.** `WallFunction` on a wall type (`exterior | interior | foundation | retaining | soffit |
  core_shaft | generic`), edited via `type`, returned in `elements {category:"wall"}`.
- **B.** The read-only command `door_dimension_plan {door, internal_only?}`: classifies the door as
  interior (by wall function, or by room geometry for `generic`), finds the nearest adjacent wall,
  chooses the door jamb and the wall reference, selects `at` without overlaps and returns
  `refs`/`at`/`values` in the format that `dimension` accepts.
- **C.** The `auto` field on `Dimension` (`{"kind":"door_position","door":"<GUID>"}`): created/removed
  by the `auto` parameter of the `dimension` command; after each modifying command the core
  re-places such dimensions (`refs` and `at`) by the same planner rules, if the door, its host wall,
  or any wall on the door's level changed. This is the "automatic update when doors/walls move".
- **D.** The `door_dimension_plan: true` flag in `host_info()` and documentation.

---

## 2. Wall classification: `WallFunction`

### 2.1. Model and project format

- In `crates/core/src/model.rs`, next to `WallType`, add:

```rust
/// Revit's Wall Function: what a wall type is for. Tells internal walls and their doors from external
/// ones; `Generic` (the default) leaves it to the wall's geometry. New in file format 22 (additive).
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum WallFunction {
    Exterior,
    Interior,
    Foundation,
    Retaining,
    Soffit,
    CoreShaft,
    #[default]
    Generic,
}
```

- Methods `WallFunction::name(self) -> &'static str` (`exterior`, `interior`, `foundation`,
  `retaining`, `soffit`, `core_shaft`, `generic`) and
  `WallFunction::parse(&str) -> Option<WallFunction>` (names as in `name()`; case handling as for
  other named core parameters; replacing `-` with `_` is not required, but `core-shaft` as an alias
  may optionally be accepted — fix one behaviour and cover it with a test).
- In `struct WallType` add:

```rust
/// Its Wall Function; `Generic` when not set. New in file format 22 (additive).
#[serde(default, skip_serializing_if = "is_generic_function")]
pub function: WallFunction,
```

  where `fn is_generic_function(f: &WallFunction) -> bool { *f == WallFunction::Generic }`.
  `WallType` already has `deny_unknown_fields`; the field is additive, old projects open without
  migration.
- Update all `WallType { ... }` constructors in the crate (struct literals in `model.rs`,
  `commands.rs`, tests, etc. — `grep "WallType {"`) with the `function` field.
- **`FORMAT` stays 22.** In the comment above `FORMAT`, add a line in the style: "22 also: a wall
  type may carry a `function` (Wall Function) and a dimension an `auto` rule (`door_position`);
  earlier readers of 22 list them as left out and lose them on save."

### 2.2. Built-in project types (`Model::new` / starting types)

- `"Exterior - 300mm"` and `"Timber Frame Exterior - 235mm"` → `WallFunction::Exterior`.
- `"Interior - 100mm"` → `WallFunction::Interior`.
- `"Generic - 200mm"`, `"Timber Frame - 134mm"`, `"Timber Frame - 205mm"` →
  `WallFunction::Generic` (the purpose is not obvious; the geometric test of 3.2 applies to them).
- Curtain wall and other created types default to `Generic`.

### 2.3. The `type` command (editing a wall type)

- In `edit_type` (`commands.rs`, the `"wall"` branch) accept a new optional parameter `function`:
  a string of `WallFunction` names.
  - Not set / `null` — for an existing type the value is preserved; for a new type — `Generic`.
  - An invalid value is a command error:
    `` `function` is exterior, interior, foundation, retaining, soffit, core_shaft or generic, not `{x}` ``.
  - For categories other than `wall`, the `function` parameter is an error:
    `` `function` is for a wall type ``.
  - The curtain wall branch (`curtain`) preserves the previous `function` value (if the type
    existed), otherwise `Generic`; a new curtain type with an explicit `function` gets it.
  - The returned `json!(m.types.wall.get(&name).cloned())` already includes `function` (except
    `generic` — hidden by `skip_serializing_if`, like the other default fields).
- Extend the help of the `type` command in `commands.rs` with a description of `function` for
  walls.

### 2.4. Returning it in `elements` and types

- In `element_json_with_at` (`commands.rs`, the `Element::Wall` branch) add to `extra`:
  ```rust
  let function = m.types.wall.get(&w.type_name).map_or(WallFunction::Generic, |t| t.function);
  extra.insert("function".into(), json!(function.name()));
  ```
  The `function` key is always present on every wall element (including `generic`). This is an
  additive key; update existing tests that compare a wall's JSON as a whole.
- The field works with `only`/`count_only`/`categories` from SPEC-078.12 as an ordinary top-level
  field (`only: ["function"]`).
- Wall types in `library`/the `type` response get the field automatically through `WallType`
  serialization (for `generic` the field is omitted).

### 2.5. Determining an "interior door"

The rule for the planner (3.2) and for other consumers:

1. The door's `host` is wall `w` (`o.host`); its type is `WallType`.
2. If `function == interior` → the door is **interior**.
3. If `function == exterior` (and also `foundation`, `retaining`, `soffit`, `core_shaft`) → the door
   is **not interior**.
4. If `function == generic` (or the wall type is not found) → **geometric test**: take the door
   midpoint on the host wall axis and the unit normal to it; points on both sides of the wall at a
   distance of `max(|ext|, |int|) + 300 mm` from the axis (internal mm) at the door level; if both
   points lie inside rooms per `Rooms::room_at(level_guid, point)` (project measurement; it is
   acceptable to use `Rooms::loop_at(level, RoomArea::Finish, point)` if finish is wanted for
   interior doors — choose one and cover it with a test) → the door is **interior**, otherwise not.
5. A door without a host wall/type is not interior; the planner returns the reason `no host wall`.

---

## 3. The `door_dimension_plan` command

A new read-only core command in the new file `crates/core/src/commands/door_plan.rs` (following
`room_plan.rs`), registered in the static command list of `commands.rs` next to
`room_dimension_plan`:
```rust
other(
    "door_dimension_plan",
    ui_msg!("Door Dimension Plan"),
    "{door: door id or GUID, internal_only?: true|false} plan one door's position dimension relative to the \
     nearest adjacent wall …",
    door_plan::door_dimension_plan,
),
```
(the full description lists the response fields and reasons, like `room_dimension_plan`).

### 3.1. Parameters

```json
{
  "door": 100123,
  "internal_only": true
}
```

- `door` is the required id or GUID of an `Element::Door`. Not a door (a window, a wall, etc.) or an
  unknown element is a command error:
  `` `door` must name a door, and {id} is a {category} `` / `` no element … `` (like `element_id`/`room`
  in `room_dimension_plan`).
- `internal_only` is an optional boolean, default `true`. With `true`, a non-interior door (2.5)
  gives the response `ok: false, reason: "not internal door"`; with `false`, the plan is built for
  any door, and the `internal` field still reports the classification.
- There are no additional parameters (`type`, `marker`, `prefix`, `suffix`): the script sets
  type/text/marker when calling `dimension`.
- The command changes nothing, creates no transactions/Undo, requires no permissions, works in
  read-only and via CLI/MCP/headless; it is deterministic.

### 3.2. Classification

- Find the host wall `host` (`o.host`) and its level (`w.level`); if there is no wall — `ok: false`,
  `reason: "no host wall"`.
- Classify the door per 2.5; return `"internal": true|false`. If `internal_only == true` and the
  door is not interior → `ok: false`, `reason: "not internal door"`.

### 3.3. Door geometry and references

- A door has two jamb reference lines: `Reference::line(door_guid, Face::Start)` and
  `Reference::line(door_guid, Face::End)`; get their segments via `m.reference_line(&r).ok()`
  (for a door in a wall these are segments across the wall thickness at Offset ± Width/2). If at
  least one segment is not obtained/degenerate (invalid curved wall, no type, width ≤ 0, door in a
  curtain cell without an applicable reference) — `ok: false`, `reason: "no reference could be
  attached"` (or `"degenerate door"` — choose one wording and fix it in tests).
- The unit direction `t` along the host wall at the door: the projection of the wall axis
  (`walls::Axis::of`) / the difference of the jamb positions; `n` is the unit normal to the jamb
  lines such that the coordinate grows along the wall from `Start` to `End` (for straight walls it
  coincides with `axis.tangent(o.offset)`; for curved walls it is acceptable to use the direction
  of the jamb `reference_line` and the tangent at the midpoint).
- Jamb coordinates along `n`: `s_start`, `s_end` (from any point of the jamb segment, since the
  projection onto `n` is constant along the jamb). Check `s_start < s_end`; otherwise flip the sign
  of `n`.

### 3.4. Finding the nearest adjacent wall

Candidates are all model walls on the same level as `host` (`w.level` equals the `host` level),
except `host` itself:
- for each wall consider four references: `Face::Start`, `Face::End`, `Face::Left`,
  `Face::Right`; for each get `m.reference_line(&Reference::line(wall_guid, face))`; skip
  errors/degenerate segments;
- keep only lines **parallel** to the jamb line: `|cross(unit(dir_ref), n)| <= 0.01` (about 0.6°);
  for a curved wall its `Left`/`Right` do not give a straight reference (`reference_line` returns
  an error) — `Start`/`End` remain;
- for a parallel line take the coordinate `c` (the projection of any of its points onto `n`
  relative to the origin, like `s_start`/`s_end`):
  - if `c > s_end + TOL` → a candidate on the `end` side, jamb `Face::End`, distance `d = c - s_end`;
  - if `c < s_start - TOL` → a candidate on the `start` side, jamb `Face::Start`, distance
    `d = s_start - c`;
  - otherwise (line between the jambs / inside the opening / coinciding) — skip.
  `TOL` is the core geometry tolerance (e.g. `1e-3` mm); additionally skip `d < 1.0` mm (do not place
  a zero dimension; fix the constant `MIN_DISTANCE = 1.0`).
- Reference check: build a trial `Dimension` (`level` of the door, `kind: Aligned`,
  `refs = [Reference::line(door_guid, jamb_face), Reference::line(wall_guid, ref_face)]`, `at` from
  3.5) and via `m.reference_line`/`m.dimension_values` make sure both references resolve, the
  dimension yields exactly one value and it matches `d` within 0.01 mm. A candidate failing the
  check is discarded.
- Selection: the minimal `d`; on a tie (within 0.01 mm) a deterministic tie-break: first the smaller
  wall `id` (in the model), then the face order `start`, `end`, `left`, `right` (or another
  explicitly fixed order — cover it with a test).
- No candidates → `ok: false`, `reason: "no adjacent wall"` (or `"no reference could be attached"`
  if there were candidates but none passed the reference check; fix it in tests).

### 3.5. Dimension line position `at` without overlaps

- The dimension line passes through `at` along `n` (parallel to the host wall) and measures the
  distance between the door jamb and the selected wall line. The line position across the wall is
  chosen as an offset from the host wall face (`ext`/`int` from `walls::faces`, as in `model.rs`)
  to one side of the wall.
- Candidates (fixed deterministic order):
  - offsets from the wall face, mm: `OFFSETS = [600, 900, 1200, 400, 1500, 1800, 300, 2100, 2400]`;
  - sides: `left` (the outer side of the wall, to the left of `start→end`) and `right` (the inner
    side); the enumeration order is: for each offset from `OFFSETS` first `left`, then `right` (or,
    if it is decided to start from the room side, fix that explicitly).
  - `at` = the point at the middle between the projections of the jamb and the wall line along `n`,
    shifted across the wall by `|face_offset| + offset` from the host wall axis to the chosen side;
    coordinates in project mm.
- Candidate occupancy (the same constants/approach as in `room_plan.rs`):
  - **text zone**: a rectangle along the dimension line of length
    `clamp(0.6*d, min(400, d), d)` mm (centre at the dimension line midpoint), width 300 mm;
    **thin line box** — the segment from the jamb to the wall line with a ±50 mm margin across;
  - **solid obstacles**: elements with 3D extents (`view3d::bounds_among`) intersecting the zones,
    in the z range `elevation(level) + 100 … + 2300` mm (as in `room_dimension_plan`); walls/door
    count by their 3D extents; a candidate on the side away from the wall is usually free;
  - **level annotations**: anchors (`at`/`point`) of elements of the categories `text`, `tag`,
    `dimension`, `spot`, `annotation` on the door level with a 200 mm margin; both user dimensions
    and dimensions of other doors count;
  - when re-placing an existing dimension (`auto`, section 4.3) **it is excluded** from the
    obstacles (its old position must not obstruct moving it); other dimensions/annotations count.
- Selection: the first candidate with `busy == 0` in enumeration order; if none — the candidate
  with the minimal `busy` (ties: the first in order), `heuristic: "overlap"`; otherwise
  `heuristic: ""`. Because of overlaps the command does not fail (except when no wall/references
  were found).
- Cache for the duration of the call: level wall lines, level annotation anchors, 3D extents —
  candidates of one door must not rescan the whole model.

### 3.6. Response

```json
{
  "door": "6f5e7e2a-1d3b-4c0a-9a55-0f3e5d7c8b91",
  "level": "a1b2c3d4-e5f6-4789-8abc-def012345678",
  "wall": "11111111-2222-3333-4444-555555555555",
  "internal": true,
  "ok": true,
  "reason": "",
  "heuristic": "",
  "side": "end",
  "jamb": "end",
  "refs": [
    {"id": "6f5e7e2a-1d3b-4c0a-9a55-0f3e5d7c8b91", "face": "end"},
    {"id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee", "face": "left"}
  ],
  "at": [3150.0, 1650.0],
  "values": [1550.0]
}
```

- `door`, `level`, `wall` are GUID strings (`wall` is the door's host wall; `""`/`null` on
  `no host wall` — fix `null`).
- `ok: false`: `reason` is non-empty (see the reasons below), `heuristic: ""`, `side: ""`,
  `jamb: ""`, `refs: []`, `at: null`, `values: []`.
- `ok: true`: `reason: ""`, `heuristic: "" | "overlap"`, `side`: `"start" | "end"`, `jamb`:
  `"start" | "end"`, `refs` — exactly two references `{id, face}` (`Reference` format, accepted by
  `dimension`), `at: [x, y]` mm, `values: [mm]` (one value rounded with `hundredth`, as in
  `dimension`).
- Reasons (`reason`): `not internal door`, `no host wall`, `no adjacent wall`,
  `no reference could be attached`, `degenerate door` (fix the set and cover it with tests; empty
  string on `ok: true`).
- References in `refs` are exactly `Reference` (id = element GUID, `face` = `start`/`end` for the
  door and `start`/`end`/`left`/`right` for the wall); `dimension` with them creates an associative
  dimension that follows the door and the wall.

### 3.7. Performance

- One `door_dimension_plan` call per door: one pass over the level walls and offset candidates;
  no repeated full element scans per candidate.
- On the Sample House reference model (several doors/rooms) planning one door must be noticeably
  faster than the Python search implementation in the script; record the time/number of accesses in
  the task report.

---

## 4. The `auto` field of a dimension and auto-update

### 4.1. Model and project format

- In `crates/core/src/model.rs` add:

```rust
/// An automatic placement rule of a dimension: the host keeps it placed as the rule says after each
/// command that changes what it depends on. New in file format 22 (additive).
#[derive(Clone, Copy, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
pub enum AutoDimension {
    /// The door's position relative to the nearest adjacent wall (`door_dimension_plan`).
    DoorPosition { door: Guid },
}
```

  JSON: `{"kind": "door_position", "door": "<GUID>"}`.
- In `struct Dimension` add:

```rust
/// Its automatic placement rule (`door_position`, `door_dimension_plan`): refs and `at` are kept
/// up to date by the host after commands that change the door or its walls; never drawn.
/// New in file format 22 (additive).
#[serde(default, skip_serializing_if = "Option::is_none")]
pub auto: Option<AutoDimension>,
```

- In all `Dimension { ... }` constructors (`dimension`, `dimension_edit`, copying, groups, tests,
  etc.) add `auto: None`.
- **`FORMAT` stays 22** (see 2.1). Old projects without the field open without migration.
- `elements {category:"dimension"}`: in the `Element::Dimension` branch add
  `extra.insert("auto", json!(d.auto))` **only when `auto` is set** (like `marker`); with `only` it
  works as an ordinary field. In the `dimension` response (creation/editing) return the `"auto"`
  key: the object or `null` (analogous to `marker`).

### 4.2. The `dimension` command: the optional `auto` parameter

- Add an optional `auto` parameter:
  ```json
  {"kind": "door_position", "door": <id | GUID>}
  ```
  or `null`.
  - On creation without `auto` / with `null` — `auto: None` (previous behaviour).
  - On editing (`id`): parameter not passed — the value is preserved; `null` — clears it
    (`auto: None`, the current `refs`/`at` remain as for an ordinary associative dimension); an
    object — sets/changes the rule.
  - `copy` (creating a dimension copy) **does not carry** `auto` (the copy is an ordinary
    associative dimension with the previous `refs`; `marker`, if any, is carried as before).
  - An unknown `kind`, extra keys, not an object/not `null` — a command error naming the parameter.
  - `door` is an id or GUID; it must exist and be an `Element::Door` (not a window): the error
    `` `auto.door` must name a door `` / `` `auto.door` is an unknown element ``.
  - Validation after applying all command fields (for creation and editing):
    1. the dimension `kind` is only `Aligned` (not `Linear`/`Angular`/`Radial`/`Diameter`/`ArcLength`);
    2. `refs.len() == 2`: one reference is a door jamb `(doorGuid, Face::Start | Face::End)`, the
       other is an `Element::Wall` with face `Face::Start | Face::End | Face::Left | Face::Right`
       (not the same `host` wall and not the door); the reference lines are parallel within a
       tolerance of 0.01; `m.reference_line` resolves for both; the dimension level equals the door
       level (or the door's host wall level);
    3. **at most one** dimension with `auto` per door: if another dimension already has
       `DoorPosition { door }` — the error
       `` another automatic door dimension already tracks door {id} `` (with the existing
       dimension's id).
    A mismatch is a command error without modifying the model.
  - Extend the `dimension` help in `commands.rs` with a description of `auto`.
- `dimension` with `auto` and `marker`/`prefix`/`suffix`/`type` works together; the marker remains
  the script's business.

### 4.3. Auto re-placement after modifying commands

- A new module `crates/core/src/door_dims.rs` (the planner logic is reused from
  `commands/door_plan.rs` — extract a shared door planning function with parameters: model, door,
  `internal_only`, excluded dimension id, context cache).
- In `engine.rs::perform`, in the `if cmd.undoable` block (after `constraints::keep`,
  `rooms::follow`, `groups::keep`, so that the final geometry of the command is used; not for
  `REPLACES`, `undo`, `redo`), call:
  ```rust
  crate::door_dims::keep(self, &before, verified);
  ```
  The function is **best-effort and returns no error**: any inability to re-place leaves the
  dimension as it was and does not cancel the user command.
- Which dimensions are recomputed and when:
  1. Find all `Element::Dimension(d)` with `d.auto == Some(AutoDimension::DoorPosition { door })` in
     ascending `id` order. None — exit.
  2. Determine what the command changed: `self.model.changed_since(&before)`
     (`Changed::Ids(ids)` / `Changed::All`, as in `rooms::follow`/`constraints::keep`).
  3. A dimension is recomputed if:
     - `Changed::All`, or
     - the door `door` itself changed (its GUID/element), or
     - the door's host wall changed (in `before` or in the current model), or
     - any `Element::Wall` on the door level changed (or was added/removed) (in `before` or the
       current model: the wall level equals the door host wall level).
     Other changes (annotations, furniture, walls of other levels, other elements) do not trigger
     a recompute — this limitation is documented; re-running the script always re-places the
     dimensions.
  4. If the dimension has constraints (`d.equal` or `!d.locked.is_empty()`) — leave it alone (the
     user pinned its segments); keep it associative as is.
  5. For each matching pair (dimension, door):
     - if the door no longer exists/is not an `Element::Door` — skip (dangling reference cleanup
       is done by the existing prune logic on deletion);
     - call the door planner with `internal_only = false` (the created auto-dimension keeps
       following the door even if the door/wall became exterior), excluding the updated dimension
       itself from obstacles (`exclude_dim = Some(dim_id)`);
     - if the plan is `ok`: in the dimension replace `refs` with `plan.refs`, `at` with `plan.at`;
       keep `id`, `level`, `view`, `ceiling`, `type_name`, `prefix`, `suffix`, `above`, `below`,
       `replace`, `marker` and other fields; `values` are not stored (computed from the live
       model);
     - if the plan is `ok == false` (`no adjacent wall`, etc.): do not change the dimension — its
       previous `refs` remain associative, the value is recomputed by the host from the live model;
       do not write the error into the command response (only into the log at most — fix: no change
       to the response);
     - the change is made in the same model and the same Undo step as the command; `Model::check()`
       must pass.
  6. One pass in `id` order; no loops/repeated iterations; the result is deterministic.
  7. After re-placing `auto` dimensions `library`/`groups` are not recomputed (dimensions do not
     affect the library); `resolve`/`changed_since` as for the other post-processors.
- Opening/loading a project: `auto` dimensions are read as saved, without immediate recomputation.
- Copying/pasting/groups: on copying, a dimension gets `auto: None` (4.2); group copies/pastes
  follow the same rule (a copied member dimension has no `auto`).
- Deletion: if the door or other references of the dimension were deleted, the existing prune logic
  (`d.refs.retain`, deletion when `< 2` references) deletes/cleans the dimension as usual; if
  another wall was deleted, the auto-dimension is re-planned to the new nearest one on the next
  command (within the same deletion command, since it is `cmd.undoable`).

---

## 5. The flag in `bimcraft.info` (`host_info`) and documentation

- In `crates/plugin/src/runtime.rs` (next to `"room_dimension_plan": true`) add:
  ```json
  "door_dimension_plan": true
  ```
  The meaning of the flag: the host supports **everything** in this spec — the
  `door_dimension_plan` command, `auto` on `dimension`/`Dimension` and auto re-placement;
  `function` on wall types. Do not introduce separate flags (an old host does not return the key →
  script 10 prints a message about updating BIMCraft).
- Update `docs/areas/plugins.md`:
  - the `host_info` section — the new flag;
  - a new section "Door position dimensions" with an example of a plan and creating an
    auto-dimension (`door_dimension_plan` + `dimension {refs, at, marker, auto}`), the auto
    re-placement rules and limitations (one auto-dimension per door, a copy loses `auto`,
    constrained dimensions are not moved);
  - a description of `WallFunction` and the `function` field on a wall in `elements`/`type`.
- Update the command descriptions in `commands.rs` (`door_dimension_plan`, `dimension`, `type`,
  `elements` — about `function` on a wall) so the MCP/CLI catalog shows the new things
  automatically.

---

## 6. Compatibility, errors and safety

- Plugin ABI 1–5 does not change; old plugins do not know the new parameters and work as before.
- `elements` without the new parameters returns the previous JSON, **except** the additive
  `function` key on a wall element (update existing tests that compare a wall as a whole).
- `dimension` without `auto` behaves as before; `copy` of previous dimensions without `auto` does
  not change.
- `type` without `function` preserves the previous value; old types are read as `generic`.
- Validation errors (without panics, with parameter names):
  - `door_dimension_plan`: `door` missing/not an element/not a door; `internal_only` is not a
    boolean;
  - `dimension.auto`: not an object/not `null`/unknown `kind`/extra keys; `door` missing/not an
    element/not a door; the dimension is not `Aligned`; `refs` is not a pair "door jamb + wall
    face"; references are not parallel; levels do not match; the door already has an
    auto-dimension (name its id);
  - `type.function`: not a string/unknown value/category not `wall`.
- Read-only: `door_dimension_plan` is reading (works under `Access::Read`/MCP read-only);
  `dimension`/`type` with new parameters are modifications and, as before, are rejected in
  read-only by the existing `may_read`.
- Responses are bounded (a fixed field set; level walls are read once), no unbounded loops; auto
  re-placement is one pass, at most the number of auto-dimensions.

---

## 7. Acceptance criteria and tests

1. **`WallFunction` and `WallType`:** built-in types get the expected function; `type` sets it,
   preserves it (without the parameter), resets it to `generic` (`null`) and rejects an invalid
   value and `function` not for a wall; the JSON of a type/wall (`elements`) contains `function`
   for non-generic and `generic` for a default wall; an old project without the field opens as
   `generic`; saving and reopening preserve `function` (format 22).
2. **`door_dimension_plan`:**
   - a window/non-door/unknown `door` — error; `internal_only` not a boolean — error;
   - an interior door by `function: interior`; an exterior one by `function: exterior`;
     `generic` + rooms on both sides → `internal: true`; `generic` without rooms/with one side →
     `internal: false`; `internal_only: true` for an exterior one → `ok:false`,
     `not internal door`; `internal_only: false` for an exterior one → the plan is built;
   - the nearest wall is chosen by the minimal distance from the corresponding jamb (the `start`
     side and the `end` side), the host wall is excluded, a wall on another level is not counted,
     a zero distance/inside the opening is skipped; the tie-break is deterministic;
   - walls and doors rotated by 45°/90°: `refs`/`at`/`values` are correct; a parallel adjacent wall
     with a `Start`/`End` end is considered too;
   - `refs` from the response are accepted by `dimension` and give an associative dimension with
     the same `values` (moving the door/wall changes the value);
   - overlap: an annotation/text/furniture in the zone of the nearest candidate → the next free
     `at`/side is chosen (`heuristic: ""`); when fully occupied — `heuristic: "overlap"`,
     `ok: true`;
   - no adjacent wall → `ok:false`, `no adjacent wall`; a door without a wall/type →
     `no host wall` / `no reference could be attached`;
   - the model/Undo do not change, read-only works, determinism (two calls = the same JSON);
   - a performance measurement on Sample House/synthetic data.
3. **`dimension` with `auto`:**
   - creating with `auto` and valid `refs` (jamb + wall face) returns `auto` and stores it;
     `elements {category:"dimension"}` shows `auto` only when present;
   - errors: not a door, not `Aligned`, invalid/non-parallel references, a reference to a door of
     another level, a second auto-dimension on the same door (with the existing id), unknown
     `kind`, extra keys;
   - editing: without `auto` — preserved; `null` — cleared (refs/at remain); an object — changes
     it; `copy` — `auto` is lost, `marker` is carried.
4. **Auto re-placement:**
   - moving the door along the wall (`modify`/`move`, etc.): after the command the auto-dimension
     has an updated `at` (and `refs`/`side` if needed), the value matches the new position —
     without re-running the script; Undo restores both the door and the dimension in one step;
   - moving the nearest adjacent wall (closer/farther/deletion): the dimension is re-planned to the
     new nearest wall; deleting the door/host wall deletes/cleans the dimension by the existing
     prune logic;
   - moving a wall of another level or furniture/annotations does not touch the auto-dimension;
   - `no adjacent wall` during recomputation does not break the command and does not change the
     previous `refs`;
   - a dimension with `locked`/`equal` is not re-placed;
   - `type`, `prefix`/`suffix`, `marker`, `level` and the id are preserved; `Model::check()` passes
     after the command.
5. **`host_info`** returns `"door_dimension_plan": true` in the window/CLI/MCP/headless; the old
   keys are unchanged; `list_commands` shows the new command and the updated descriptions.
6. **Documentation** (`docs/areas/plugins.md`, command help) is updated; `FORMAT` = 22 with the
   additive comment.
7. `cargo fmt --check`, `cargo clippy` (without `--all-targets`), `cargo check` — no warnings;
   tests are not run without a direct request from the user.

---

## 8. Out of scope

- The Python script 10, its fields/batches/report, the `scripts.json` entry, README and the
  `bimcraft-scripts` plugin version — that is SPEC-079.11.
- A script fallback on an old host without `door_dimension_plan` (the script prints a message about
  updating BIMCraft).
- Door dimensions to **both** walls/to openings/windows, dimensions relative to walls on other
  levels, corner/linear auto-dimension variants, auto-dimensions for windows.
- Auto re-placement on annotation/furniture movement (only the door/host wall/walls of the door
  level; re-running the script re-places everything).
- Desktop UI for editing `WallFunction` (the parameter is available via the `type` command/JSON; a
  separate UI task if needed) and new MCP tools beyond the automatic visibility of commands.
- Changing the ABI/project format (it stays 22, additive).
