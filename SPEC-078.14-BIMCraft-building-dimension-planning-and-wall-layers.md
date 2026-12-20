# SPEC-078.14. BIMCraft core: building dimension planning, dimensions by wall layers and auto-update

- **Status:** task
- **Date:** 2026-12-19
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (in the plugins working folder `BIMCraft/` there is only a read-only copy; it must not be changed)
- **Consumer:** the `bimcraft-scripts` plugin, script 11 "Building dimensions" (SPEC-079.14), and also
  other plugins/scripts that need building dimensions and dimensions by wall layers; issue
  [IPedrax/BIMCraft#758](https://github.com/IPedrax/BIMCraft/issues/758) (intelligent automatic
  building dimensioning).
- **Related documents and code:**
  - `ТЗ-078.13-BIMCraft-классификация-стен-и-авторазмеры-дверей.md` — `WallFunction`, `auto` on a
    dimension, `door_dimension_plan`, auto re-placement;
  - `ТЗ-078.12-BIMCraft-компактные-запросы-и-планирование-размеров.md` — `room_dimension_plan`,
    `elements {only, count_only, categories}`, `box_hits`, `host_info` flags;
  - `ТЗ-078.10-BIMCraft-контур-комнаты-и-маркер-размеров-для-плагинов.md` — dimension `marker`,
    `room_area`, room outline;
  - `ТЗ-079.14-плагин-скрипт-11-размеры-здания.md` — script 11, the main consumer;
  - `ТЗ-079.8-плагин-скрипт-09-внутренние-размеры-комнат.md`,
    `ТЗ-079.11-плагин-скрипт-10-размеры-положения-дверей.md` — models of scripts 09/10;
  - `crates/core/src/model.rs` — `Face`, `Reference`, `Dimension`, `AutoDimension`, `Wall`,
    `WallType`, `Layer`, `Model::reference_line`, `Model::reference_point`, `Model::dimension_values`,
    `WallFunction`;
  - `crates/core/src/walls.rs` — `Axis`, `boundaries`, `faces`, `layer_lines`, `layer_geometry`;
  - `crates/core/src/rooms.rs` — `Rooms::room_at`, `Rooms::loop_at`;
  - `crates/core/src/commands.rs` — `elements`, `dimension`, `type`, command registration;
  - `crates/core/src/commands/room_plan.rs`, `crates/core/src/commands/door_plan.rs` — models of
    native planners and shared helpers (`Zone`, `rect_box`, `occupied`, `anchor_in_zone`);
  - `crates/core/src/engine.rs` — `Session::perform`, post-processing of `cmd.undoable`,
    `changed_since`;
  - `crates/plugin/src/runtime.rs` — `bimcraft.info` (`host_info`); `docs/areas/plugins.md` — ABI,
    plugin commands, `host_info`.
- **Task type:** extension of the BIMCraft core:
  1. dimension references to layer boundaries of a composite wall (`Face::Layer(k)`, JSON
     `{"layer": k}`);
  2. a new read-only command `building_dimension_plan` — native analysis of a building at a level and
     planning of dimension chains (wall layers/thickness, facade openings, facade offsets, building
     overall dimensions at the bottom and on the right);
  3. the `AutoDimension::BuildingChain` variant and a same-named object of the `auto` parameter of the
     `dimension` command — auto re-placement of chains when the building geometry changes;
  4. a `building_dimension_plan` flag in `host_info`, updated command help and documentation.
  The plugin binary ABI 1–5, host imports, `describe`/manifest do not change. **`FORMAT` stays 22**,
  the new fields/variants are additive (old projects without them open without migration; earlier
  builds of 22 may refuse a file with the new references/`auto` rules, see section 6).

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
- After any modifying command (`cmd.undoable`, except project replacement, `undo`, `redo`) building
  auto-chains are recomputed **inside the same transaction/Undo step** and cannot break the user's
  command: an error/inability to re-place leaves the dimension as it was.
- Do not break existing commands, responses and files: all changes are additive (a new `Face`
  variant, new optional keys/parameters, a new `AutoDimension` variant). Old `elements` / `dimension` /
  `type` / `room_dimension_plan` / `door_dimension_plan` calls without the new data work as before
  (wall/dimension JSON without the new references does not change).
- Do not add dependencies, do not change plugin ABIs or `plugin.json`.

---

## 1. Problem and goal

Issue #758 asks for an intelligent building dimensioning tool: it analyzes the building geometry and
automatically builds a logically ordered set of dimension chains:

1. analysis of the building outline, exterior/interior walls, junctions and facade openings, the
   centre and places for dimension lines;
2. placing dimensions "inside out", several chains, following facade offsets and openings, without
   duplicates or extra snaps;
3. hierarchy: the first chain is individual layers/wall segments (`100 + 180 + 120`), the second is
   the total thickness (`400`), then openings, facade offsets, building overall dimensions always at
   the bottom and on the right;
4. door and window dimensions, following the real facade outline, skipping redundant interior
   dimensions, a uniform step, **updating dimensions when the building geometry changes**.

Currently the core does not provide this:

1. **No dimensions by wall layers.** `Reference`/`Face` for a wall know only the centre (`centre`),
   the faces `left`/`right` and the ends `start`/`end`. For a composite wall (`WallType.layers`,
   `walls::boundaries`) one cannot reference layer boundaries (`Layer(0..n)`), so the chain
   `100 + 180 + 120` and the total thickness `400` are impossible without extending the references.
2. **No native building dimension planning.** The host has `room_dimension_plan` (a room) and
   `door_dimension_plan` (one door), but no per-level building analysis: classifying exterior walls
   and their outer side, the facade outline, snapping openings to facades, facade offsets, overall
   dimensions and laying out several chains without overlaps all stay on the Python VM, which for a
   building is heavy and fragile (fuel/5000 commands per call, as in 09/10).
3. **No auto-update of chains.** The `auto` field of a dimension knows only `door_position`. Building
   chains need a stable key and replanning when the walls/openings/rooms of the level change; scripts
   have no events, so "updates itself" is possible only in the core.
4. **No machine-readable building analysis.** Wall classification (`WallFunction` from 078.13), the
   outer side of a wall, junctions, the centre and bounds of the building are not exposed to the
   plugin; script 11 must receive a ready plan from the host.

Goal:

- **A.** `Face::Layer(k)` — a reference to the k-th layer boundary of a wall (from `left`/the exterior
  face to `right`/the interior one), accepted by `dimension` and measured/following the geometry.
- **B.** Read-only command `building_dimension_plan {level, layers?, openings?, offsets?, overall?}`:
  level analysis and ready chains in the format that `dimension` accepts (`refs`, `at`, `values`,
  `kind`, `orient`, `key`, `group`), with wall classification, bounds, centre and junctions.
- **C.** `AutoDimension::BuildingChain { level, key }`: the `auto` parameter of `dimension`; after
  modifying commands the core replans matching dimensions by the same keys (updates `refs` and `at`)
  if the level geometry changed (walls, doors/windows, rooms).
- **D.** `building_dimension_plan: true` flag in `host_info()` and documentation.

---

## 2. References to wall layer boundaries: `Face::Layer(k)`

### 2.1. Model and JSON

- In `crates/core/src/model.rs`, in `enum Face` add a variant:

```rust
/// A boundary between a wall's layers, counted from its left (exterior) face to its right one:
/// 0 is the exterior face, `n` the interior face of an `n`-layer wall (1 without layers).
/// New in file format 22 (additive).
Layer(u32),
```

  With `#[serde(rename_all = "lowercase")]` it serializes as `{"layer": k}` and parses back the same
  way (like `{"edge": n}` for `Face::Edge` and `{"plane": guid}` for `Face::Plane`).
- `Reference { id, face: {"layer": k} }` is an ordinary `dimension` reference; `Reference` has no
  additional fields.
- In all `match`es over `Face` in the crate add a `Face::Layer(_)` branch (where an error is needed —
  the message "wall layer faces" / like `Plane`/`Top`; the compiler will point out exhaustive
  `match`es).
- `Reference::mirrored` / `Face::mirrored` / `Face::flipped`: `Layer(k)` does not change its number
  (the boundary is counted from the left/exterior wall face, and mirroring only swaps `Start`/`End`
  of walls and `Left`/`Right` of columns; for a wall, when flipped, `left`/`right` remain its
  geometric sides, see `Face::mirrored`/`flipped`). Fix with a mirroring test of a wall with
  `Layer(1)`: the number is preserved.

### 2.2. Line and point resolution

- In `Model::reference_line` (`model.rs`, the `(Some(Element::Wall(w)), face)` branch) for
  `Face::Layer(k)`:
  - only a straight wall is allowed (`axis.radius().is_none()`); for a curved one — the same error as
    for `Face::Left`/`Right`: `` wall {id}'s faces are arcs; measure to its start or its end, or its radius ``;
  - `let bs = walls::boundaries(self, w);` — lengths `n+1`, from the `left`/exterior face to `right`
    (`bs[0] == ext`, `bs[n] == int`; without layers `bs == [ext, int]`);
  - if `k as usize >= bs.len()` — error
    `` wall {id} has no layer boundary {k}; it has {n} layer(s) `` (n = `bs.len()-1`, i.e. the number
    of layers, 1 for a wall without layers);
  - line: `axis.at(0.0, bs[k])` → `axis.at(axis.length(), bs[k])` (from the start to the end along the
    wall axis at the distance `bs[k]` to the left of the location line; coinciding with the mitered
    ends of `layer_lines` is acceptable if `walls::layer_lines` is taken, but then fix a single
    choice).
- In `Model::reference_point` (the wall branch `Face::Centre | Face::Left | Face::Right`) add
  `Face::Layer(k)`: the point at the end of the layer line —
  `pick((axis.at(0.0, bs[k]), axis.at(axis.length(), bs[k])))` (`End::Start` → start, `End::End` →
  end), with the same check of `k`/straight wall. For `Face::Left`/`Right`/`Centre` the behaviour does
  not change.
- In `Model::reference_arc`/`reference_sweep`: `Face::Layer(_)` for a curved wall is an error like the
  unsuitable faces; in `reference_lines`/`reference_points` do not change the default enumeration (the
  new variant is not added to "all lines of the element" so as not to multiply handles/snaps).
- Other elements with `Face::Layer(_)` — error
  `` only a wall has layer faces `` / the standard `reference_line` message.

### 2.3. The `dimension` command and `elements`

- `dimension` accepts `refs` with `{"id": "<wall GUID>", "face": {"layer": k}}` without changes to the
  parsing code (via `serde`). Validation by the existing `m.reference_line(r)` check covers the `k`
  range and curved walls.
- Extend the `dimension` help in `commands.rs`: in the list of wall references — "layer faces
  (`layer`: boundary 0…n from its exterior/left face to its interior/right one)".
- `elements {category:"wall"}` needs no changes: layer numbers of a wall type are available via
  `inspect`/`type`, and ready references are returned by the planner (section 3).

---

## 3. The `building_dimension_plan` command

A new read-only core command in the new file `crates/core/src/commands/building_plan.rs` (following
`room_plan.rs`/`door_plan.rs`), registered in `commands.rs` next to `door_dimension_plan`:

```rust
other(
    "building_dimension_plan",
    ui_msg!("Building Dimension Plan"),
    "{level: level id or GUID, layers?: true|false, openings?: true|false, offsets?: true|false, \
     overall?: true|false} plan a level's building dimension chains without changing the model: \
     wall classifications, building bounds and centre, wall junctions, and chains (layers, thickness, \
     openings, offsets, overall) with `key`, `group`, `kind`, `orient`, `refs`, `at`, `values` …",
    building_plan::building_dimension_plan,
),
```

(the full description lists the response fields, keys and reasons, like `room_dimension_plan`).

### 3.1. Parameters

```json
{
  "level": 100001,
  "layers": true,
  "openings": true,
  "offsets": true,
  "overall": true
}
```

- `level` is the required id or GUID of an `Element::Level` (not a level — error
  `` `level` must name a level, and {id} is a {category} `` / `unknown element`).
- `layers`, `openings`, `offsets`, `overall` are optional booleans, default `true`; each enables its
  own chain group in the response (analysis/classification/`skipped` are always performed). Not a
  boolean — an error naming the parameter.
- The command changes nothing, creates no transactions/Undo, requires no permissions, works in
  read-only and via CLI/MCP/headless; it is deterministic (the same JSON on the same model).

### 3.2. Level analysis: walls, classification, outer side

1. **Level walls:** all `Element::Wall` with `w.level == level`, in `id` order. Skip (they do not
   participate in `chains`, one `skipped` entry per wall):
   - curtain walls and curtain panels (`wall_type.curtain.is_some()` or `panel_of.is_some()`, reason
     `curtain wall`);
   - curved walls (`arc != 0`) — reason `curved wall` (they are classified, but chains by geometry
     are not built);
   - walls with zero length/thickness — reason `degenerate wall`.
2. **Wall classification** (by the type's `WallFunction`, a missing type = `Generic`):
   - `Interior` → interior (`internal_walls`);
   - `Exterior` → exterior (`exterior_walls`);
   - `Foundation`, `Retaining`, `Soffit`, `CoreShaft` → interior;
   - `Generic` → the geometric test as in `door_plan::is_internal`: the midpoint of the wall axis
     (`axis.at(length/2, 0)`), the normal to the axis, points on both sides at
     `max(|ext|, |int|) + 300 mm`, check `Rooms::room_at(level, point)` (project measurement): rooms
     on both sides → interior; on exactly one side → exterior; on none → interior (a free wall is
     not a facade).
3. **Outer side of an exterior wall** (`outer`: `"left"` or `"right"`):
   - room probes on both sides (as above): a room only to the left of the wall → outer side `right`;
     only to the right → `left`;
   - rooms on both sides or on none (for `Exterior`) → `left` (the core convention: the outer side of
     a wall is to the left of `start→end`).
   - the boundary number of the exterior face: `outer_off_layer = 0` when `outer == "left"`,
     otherwise `n = walls::boundaries(m, w).len() - 1` (for a wall without layers `n = 1`). The
     exterior face is `Face::Layer(0)` or `Face::Layer(n)`.
4. **Interior walls** remain in `internal_walls` (and in the `elements` classification); dimensions
   are not built on them ("skipping redundant interior dimensions"); there is no parameter for them
   in this task.

### 3.3. Building geometry: bounds, centre, junctions

- For all straight exterior walls with valid geometry take the exterior faces (lines
  `Face::Layer(0|n)`, segments along the axis from `0` to `length()`); collect all their ends into
  `points`.
- If `points` is empty: `bounds: []`, `center: null`, `chains: []`, `exterior_walls: []`, `skipped` as
  computed; the response without an error.
- Otherwise:
  - `bounds = [min x, min y, max x, max y]` over `points`;
  - `center = [(min x + max x)/2, (min y + max y)/2]` (mm, rounded to hundredths like `hundredth`);
  - **junctions**: for all walls of the level (except curtain walls) the points `w.start`/`w.end` (of
    the location lines) that coincide within `1 mm` with the end of another wall or lie within `1 mm`
    of the location-line segment of another wall; deduplicated to `0.01 mm` precision, sorted by `x`,
    then `y`. `junctions: [[x, y], …]`.

### 3.4. Chains: groups, keys, references, values, placement

Each chain is one future `dimension` call. General rules:

- **Key (`key`)** is a stable string (≤ 128 characters, ASCII `a-z0-9:_.-`, GUIDs in lowercase),
  unique in the response:
  - layers: `wall:<GUID>:layers`; thickness: `wall:<GUID>:thickness`;
  - openings/facade segments: `wall:<GUID>:openings`;
  - facade offsets: `offset:<GUID A>:<GUID B>` (A, B are GUIDs of two walls, lexicographically A < B);
  - overall dimensions: `overall:horizontal` (bottom/below) and `overall:vertical` (right).
- **Chain fields:** `key`, `group` (`"layers" | "thickness" | "openings" | "offsets" | "overall"`),
  `wall` (wall GUID or `null`), `order` (integer, "inside out" order; the response is sorted by
  `order`, then by `key`), `kind` (`"aligned"` or `"linear"`), `orient` (`null` or
  `"horizontal" | "vertical"` for `linear`), `ok`, `reason`, `heuristic`, `refs` (JSON array of
  `Reference`), `at` (`[x, y]` or `null`), `values` (`[mm]`, values from the trial dimension).
- **Check:** before returning, build a trial `Dimension { level, kind, orient, refs, at }`, make sure
  `m.dimension_values(&d)` is not empty and matches the computed values within `0.01 mm`; on error —
  `ok: false`, `reason: "no reference could be attached"`, `refs: []`, `at: null`, `values: []`.
- **`at` placement without overlaps:** following `room_plan.rs`/`door_plan.rs` (shared helpers):
  - line zone — a rectangle along the dimension line over the whole chain length (from the extreme
    reference to the extreme one) with a ±50 mm margin across (a thin 100 mm box);
  - text zones — for each chain segment a rectangle along the line of length
    `clamp(0.6 * segment, min(400, segment), segment)` mm and width 300 mm centred on the segment;
  - occupied: intersection with 3D extents of solid elements (`bounds_among`, z range
    `elevation(level) + 100 … + 2300`), with level annotations (`text`, `tag`, `dimension`, `spot`,
    `annotation`) within 200 mm of their anchors (`at`/`point`), and with already placed chains of
    this plan (their line and text zones); the dimension's own excluded id during re-placement
    (section 4) is not counted as an obstacle;
  - for each chain a fixed candidate list (the first free gives `heuristic: ""`; if all are occupied —
    the candidate with the minimal intersection area, `heuristic: "overlap"`, `ok: true`).

Groups and geometry:

1. **`layers` and `thickness`** (with `layers: true`; one pair per each straight exterior wall with a
   composite type `type.layers.len() >= 2`, not curtain and not degenerate):
   - `layers`: `refs` = `[Layer(0), Layer(1), …, Layer(n)]` of this wall (`n = layers.len()`),
     `kind: "aligned"`, `values` = layer thicknesses in order from the left face to the right one
     (from `walls::boundaries`: differences of adjacent `bs[k] - bs[k+1]`; `dimension_values` gives
     the order of stations — fix that `values` are taken from the trial dimension);
   - `thickness`: `refs` = `[Layer(0), Layer(n)]`, `kind: "aligned"`, `values` = `[wall thickness]`;
   - **placement:** at the wall end farther from `center` (`end` on a tie), beyond the end along the
     axis: station `s = length + d` for `end` or `s = -d` for `start`; `d` for the pair of chains
     from the list `END_OFFSETS = [600, 1000, 1400, 1800, 2200, 2600]` (for `layers` — `d`, for
     `thickness` — `d + 400`); `at = axis.at(s, 0.0)`; if occupied — the next `d`; `order`: `layers`
     before `thickness` (closer to the wall).
2. **`openings`** (with `openings: true`; one chain per straight exterior wall that has at least one
   opening placed in it):
   - wall openings: `Element::Door`/`Element::Window` with `host == wall` (in `id` order);
   - `refs` = `[Reference::line(wall, Face::Start)]`, then for each opening in order along the wall
     (projection of the opening midpoint onto the axis from `0` to `length`) — the `Start` and `End`
     of the jamb (`Reference::line(opening_guid, Face::Start)`,
     `Reference::line(opening_guid, Face::End)`), then `[Reference::line(wall, Face::End)]`;
     coinciding stations or those closer than `0.01 mm` are removed (keep the first `ref`);
     `kind: "aligned"`;
   - `values` = differences of stations in order (widths of wall piers and openings);
   - placement: on the outer side of the wall (`outer`), the dimension line parallel to the wall
     axis: `at = axis.at(length/2, outer_off ± d)` (for `left` + `d`, for `right` − `d`, where
     `outer_off` is the offset of the exterior face `bs[0]` or `bs[n]`); `d` from
     `FACADE_OFFSETS = [900, 1300, 1700, 2100, 2500, 2900]`; if occupied — the next `d`.
3. **`offsets`** (with `offsets: true`): offsets of parallel facades:
   - for straight exterior walls collect the exterior faces `Layer(0|n)` as directed lines (`p0`,
     unit `u`; bring `u` to a canonical direction: `u.x > 0` or `u.x == 0 && u.y > 0`);
   - group lines with a parallel `u` (tolerance `0.01`), compute the offset `off = p0.dot(normal(u))`;
     in a group keep one representative wall per each unique `off` (rounding `0.01`, the
     representative is the smaller `id`), sort by `off`;
   - for each pair of adjacent unique lines with a difference `Δ = off2 - off1 >= 1.0 mm` whose
     exterior-face segments overlap in projection along `u` by `>= 1.0 mm`: a chain
     `refs = [Layer(outer_k1) of representative wall 1, Layer(outer_k2) of representative wall 2]`,
     `kind: "aligned"`, `values = [Δ]`, `key = offset:<GUID A>:<GUID B>` (lexicographic GUID order),
     `wall: null`;
   - placement: the line crosses both faces across; `at` is the point at the middle of the projection
     overlap, shifted along the facade beyond its end by
     `OFFSET_DISTANCES = [600, 1000, 1400, 1800, 2200]` mm; if occupied — the next distance; do not
     repeat positions of duplicates (the same pair of lines/value).
4. **`overall`** (with `overall: true`): building overall dimensions:
   - points are the ends of the exterior faces (`points` from 3.3) with their
     `Reference { id, face: Layer(0|n), point: End::Start | End::End }`;
   - `overall:horizontal`: `kind: "linear"`, `orient: "horizontal"`, `refs` = the two points with the
     minimal and maximal `x` (tie-break: smaller `y`, then `id`/`point`), `values = [max x - min x]`;
     `at = [(min x + max x)/2, min y - D]` (below the building);
   - `overall:vertical`: `kind: "linear"`, `orient: "vertical"`, `refs` = the two points with the
     minimal and maximal `y`, `values = [max y - min y]`; `at = [max x + D, (min y + max y)/2]` (on the
     right);
   - `D` from `OVERALL_OFFSETS = [1800, 2200, 2600, 3000, 3500, 4000]`; a candidate is acceptable only
     if `D >= (the largest offset of an already placed chain from the corresponding building bounds)
     + 600`; otherwise the next `D`; overall dimensions are always the outermost ones; `order` is the
     last among all groups.
- **`order` order** (inside out): wall layers/thickness → facade openings → facade offsets → overall
  dimensions (`overall:horizontal`, `overall:vertical`); within equal groups — by `key`. Exact
  `order` numbers 0,1,2,… in this order; script 11 sorts by the host response.

### 3.5. Failure behaviour

- No exterior walls/valid points → empty `chains`, `bounds: []`, `center: null` (not an error).
- For a single chain a failure (could not build references/verify with the trial dimension) is
  `ok: false` with a reason (`no reference could be attached`, `degenerate wall`, `no openings`, etc.),
  and the chain remains in the response with its `key`/`group` so the script shows it in the report;
  empty `refs`/`values`, `at: null`.
- Overlaps are not a failure: `ok: true`, `heuristic: "overlap"`.

### 3.6. Response

```json
{
  "level": "a1b2c3d4-e5f6-4789-8abc-def012345678",
  "bounds": [0.0, 0.0, 12000.0, 8000.0],
  "center": [6000.0, 4000.0],
  "exterior_walls": ["11111111-2222-3333-4444-555555555555", "…"],
  "internal_walls": ["66666666-7777-8888-9999-aaaaaaaaaaaa"],
  "junctions": [[0.0, 0.0], [12000.0, 0.0], [0.0, 8000.0], [12000.0, 8000.0]],
  "chains": [
    {
      "key": "wall:11111111-2222-3333-4444-555555555555:layers",
      "group": "layers",
      "wall": "11111111-2222-3333-4444-555555555555",
      "order": 0,
      "kind": "aligned",
      "orient": null,
      "ok": true,
      "reason": "",
      "heuristic": "",
      "refs": [
        {"id": "11111111-2222-3333-4444-555555555555", "face": {"layer": 0}},
        {"id": "11111111-2222-3333-4444-555555555555", "face": {"layer": 1}},
        {"id": "11111111-2222-3333-4444-555555555555", "face": {"layer": 2}},
        {"id": "11111111-2222-3333-4444-555555555555", "face": {"layer": 3}}
      ],
      "at": [600.0, 1500.0],
      "values": [100.0, 180.0, 120.0]
    },
    {
      "key": "overall:horizontal",
      "group": "overall",
      "wall": null,
      "order": 12,
      "kind": "linear",
      "orient": "horizontal",
      "ok": true,
      "reason": "",
      "heuristic": "",
      "refs": [
        {"id": "…", "face": {"layer": 0}, "point": "start"},
        {"id": "…", "face": {"layer": 1}, "point": "end"}
      ],
      "at": [6000.0, -1800.0],
      "values": [12000.0]
    }
  ],
  "skipped": [{"wall": "…", "reason": "curved wall"}]
}
```

- `level`, `exterior_walls`, `internal_walls`, `wall`, `refs[].id` are GUID strings.
- `values` are mm, rounded with `hundredth` (like `dimension`); `bounds`/`center`/`at`/`junctions` are
  mm, coordinates finite.
- `skipped` is `{wall: GUID | null, reason: string}` in wall `id` order; only for the level.
- `center`/`bounds` for an empty building are `null`/`[]`.

### 3.7. Performance

- One pass over the level's walls/openings/rooms; a cache of lines/extents/annotation anchors per
  call so that candidate checks do not rescan the model (as in `room_plan.rs`).
- Reference model (Sample House or synthetic): measure time and the number of candidates; planning a
  level with dozens of walls/openings must fit in fractions of a second and return a response of
  moderate size (the plugin parses the response for fuel, see docs/areas/plugins.md).

---

## 4. `AutoDimension::BuildingChain` and auto re-placement

### 4.1. Model and project format

- In `crates/core/src/model.rs`, in `enum AutoDimension` add a variant:

```rust
/// A chain of the building dimension plan of `level`, identified by `key`: after commands that
/// change the level's walls, openings or rooms the host replans it and keeps `refs` and `at`
/// up to date (`building_dimension_plan`). New in file format 22 (additive).
BuildingChain { level: Guid, key: String },
```

  JSON: `{"kind": "building_chain", "level": "<level GUID>", "key": "wall:<GUID>:layers"}`.
- `FORMAT` stays 22; in the comment above `FORMAT` add a line in the style "22 also: a dimension may
  reference a wall's layer boundary (`face: {"layer": n}`) and carry a `building_chain` automatic rule
  (`level`, `key`); earlier builds of 22 refuse a file with either (unknown face variant/auto kind)
  and lose nothing from files that don't use them."
- Existing dimensions/files without `Layer`/`BuildingChain` are read as before.

### 4.2. The `dimension` command: the `auto` parameter for building chains

- In `dimension` (creation and editing with `id`) the optional `auto` now also accepts:

```json
{"kind": "building_chain", "level": "<level id | GUID>", "key": "wall:<GUID>:layers"}
```

- `level` is the id or GUID of an existing `Element::Level` (error `` `auto.level` must name a level ``
  / `` `auto.level` is an unknown element ``); the model stores the level GUID.
- `key` is a string of 1..=128 characters from `a-z0-9:_.-` (error `` `auto.key` must be 1 to 128
  characters of a-z, 0-9, :, _, . or - ``).
- Validation after applying all fields (creation and editing):
  1. `d.level` equals the level from `auto.level` (otherwise error `` auto.level must be the
     dimension's level ``);
  2. `d.kind` is `Aligned` or `Linear` (`Linear` — with `orient`); otherwise error `` a building_chain
     dimension must be aligned or linear ``;
  3. **at most one** dimension with `BuildingChain { level, key }` per the same `(level, key)` pair:
     if another dimension already has it — error `` another automatic building dimension already
     tracks {key} on level {level} `` (name the existing dimension's id);
  4. `refs` at least 2 and each resolves with `m.reference_line`/`m.reference_point` (the ordinary
     `dimension` check); `refs` with `Face::Layer` are allowed.
- Editing: `auto` not passed — preserved; `null` — clears (the current `refs`/`at` remain); an
  object — replaces (the checks above). `copy`/`copy_to_clipboard`/`paste`/group copies lose `auto`
  (like `door_position`); `marker` is carried as before.
- `elements {category:"dimension"}` and the `dimension` response return `auto` under the same key as
  `door_position` (only when set); `elements {category:"dimension", only:["auto","marker","level"]}`
  works without changes.
- Extend the `dimension` help with a description of `building_chain`.

### 4.3. Auto re-placement after modifying commands

- A new module `crates/core/src/building_dims.rs` (reuses the planner's internal function
  `building_plan::plan(m, level, options, exclude_dim)` with the full set of groups for
  recomputation).
- In `engine.rs::perform`, in the `if cmd.undoable` block (after `constraints::keep`,
  `rooms::follow`, `groups::keep`; not for `REPLACES`, `undo`, `redo`), call
  `crate::building_dims::keep(self, &before, verified);` — **best-effort**, without returning an
  error: a failure/refusal of the planner leaves the dimension as it was and does not cancel the user
  command.
- `keep` logic:
  1. Find all `Element::Dimension(d)` with `d.auto == Some(AutoDimension::BuildingChain { level, key })`
     in ascending `id` order. None — exit.
  2. Determine the changed elements `self.model.changed_since(&before)` (`Changed::All` / `Ids`).
  3. For each level `level` that has such dimensions, decide whether to recompute its plan:
     - `Changed::All`, or
     - the level element itself (`Element::Level`) changed, or
     - any element of category `wall`, `door`, `window` or `room` changed (in `before` or the current
       model) whose level (`level_of`, for an opening — its wall's level) equals `level`; this
       includes wall type changes via `type` if they change the geometry of the level's walls (make
       sure such walls appear in `changed_since`, in `edit_type` if needed).
     Other changes (annotations, furniture, other levels) do not trigger a recompute; re-running the
     script re-places everything.
  4. If the dimension has constraints (`d.equal` or `!d.locked.is_empty()`) — leave it alone.
  5. The level plan is built once per call (all groups enabled) excluding the updated dimensions
     from obstacles (one `exclude_dim = Some(dim_id)` per dimension; the cache of the other planner
     data is shared; with several dimensions a separate computation of zones taking already placed
     ones into account is acceptable).
  6. For each dimension its key is looked up among the plan's chains:
     - the chain is found and `ok`: replace `refs`, `at`, `kind`, `orient` with the plan values; keep
       `id`, `level`, `view`, `ceiling`, `type_name`, `prefix`, `suffix`, `above`, `below`, `replace`,
       `marker`, `auto` and other fields;
     - the chain is absent or `ok: false` (wall/opening deleted, type no longer composite, ambiguous
       geometry): do not change the dimension; its previous `refs` remain as they are (the existing
       prune logic of reference deletion works as before; with `< 2` references the dimension is
       deleted);
     - do not write the error into the command response.
  7. All of it is in the same model and the same Undo step; `Model::check()` must pass. Opening a
     project: auto-dimensions are read as saved, without immediate recomputation. Deleting a
     wall/opening/level cleans references with the existing prune logic; after deleting a
     wall/opening the remaining auto-chains of the same level are re-planned (accounting for the new
     geometry).
- Performance: the recompute is triggered only for levels with `BuildingChain` dimensions and only
  when relevant elements changed; one plan per level per command.

---

## 5. The flag in `bimcraft.info` (`host_info`) and documentation

- In `crates/plugin/src/runtime.rs` (next to `"door_dimension_plan": true`) add:
  ```json
  "building_dimension_plan": true
  ```
  The meaning of the flag: the host supports **everything** in this spec — the
  `building_dimension_plan` command, `Face::Layer(k)` references,
  `auto: {"kind":"building_chain", …}` and auto re-placement of chains.
- Update `docs/areas/plugins.md`:
  - the `host_info` section — the new flag;
  - a new section "Building dimensions": building analysis (wall classification, `outer`, `bounds`,
    `center`, `junctions`), chain groups and keys, `{"layer": n}` references, an example of a plan
    and creating a dimension (`building_dimension_plan` + `dimension {refs, at, kind, orient, marker,
    auto}`), auto re-placement rules and limitations (one auto-dimension per `(level, key)` pair, a
    copy loses `auto`, constrained dimensions are not moved, curved/curtain walls are skipped);
  - a description of `Face::Layer(k)` in the references/dimensions section
    (`views-and-graphics.md` if needed).
- Update the command help in `commands.rs` (`building_dimension_plan`, `dimension`, `elements` if
  needed) so that the `list_commands`/MCP/CLI catalog shows the new things automatically.

---

## 6. Compatibility, errors and safety

- Plugin ABI 1–5 does not change; old plugins do not know the new parameters and work as before.
- `elements`/`dimension`/`type` without the new data return the previous JSON; existing dimensions
  without `auto`/`Layer` do not change.
- **Limitation of old 22 builds:** an earlier build of format 22 (before this spec) does not know the
  `Face::Layer` variant and the `auto: building_chain` kind; it may fail to open a project that has
  them (`unknown variant`/`unknown field`), as already described for `model_lines` and others in the
  comment above `FORMAT`. Projects without this data open unchanged; new builds open old files
  without migration. Fix this in the `FORMAT` comment and `docs/areas/plugins.md`.
- Validation errors (without panics, with parameter names):
  - `building_dimension_plan`: `level` missing/not an element/not a level; `layers`/`openings`/
    `offsets`/`overall` not booleans;
  - `dimension.auto: building_chain`: not an object/not `null`, unknown `kind`, extra keys, `level`
    missing/not a level, `key` empty/long/with invalid characters, the dimension level does not match
    `auto.level`, the dimension is not `Aligned`/`Linear`, the `(level,key)` pair is already taken
    (name the existing dimension's id);
  - `Face::Layer(k)` in `reference_line`/`dimension`: `k` outside `0..=n`, curved wall, not a wall.
- Read-only: `building_dimension_plan` is reading (works under `Access::Read`/MCP read-only);
  `dimension` with the new parameters is a modification, as before.
- Responses are bounded (a fixed field set, the number of chains by the number of walls/offset
  pairs/2), no unbounded loops and no `unwrap` outside tests; coordinates/values finite, rounded with
  `hundredth`; auto re-placement is one pass, at most the number of auto-dimensions.

---

## 7. Acceptance criteria and tests

1. **`Face::Layer(k)` and `walls::boundaries`:**
   - a composite wall of layers 100/180/120: `Layer(0)` coincides with `left`, `Layer(3)` with
     `right`, `Layer(1)`/`Layer(2)` give lines inside the thickness; `dimension` with
     `refs = [Layer(0), Layer(1), Layer(2), Layer(3)]` (`aligned`) gives the values
     `[100, 180, 120]` (in station order), with `[Layer(0), Layer(3)]` — `[400]`;
   - a wall without layers: `Layer(0)` = left face, `Layer(1)` = right face, `Layer(2)` — error;
   - `Layer(k)` on a curved wall, on a non-wall, out of range — a clear error; serialization
     `{"layer": k}` and reading after save/open; mirroring a wall preserves the layer number;
     `reference_point` for `Layer(1)` gives the end of the layer line; old `reference_line` tests are
     not broken.
2. **`building_dimension_plan`:**
   - a rectangular house with `Exterior` exterior walls (composite wall 100/180/120), an `Interior`
     partition, a door and a window in the exterior walls: `exterior_walls`/`internal_walls`,
     `bounds`, `center`, `junctions` are returned; there are chains `wall:<GUID>:layers`
     (100,180,120), `thickness` (400), `openings` (facade piers/openings), overall dimensions
     `overall:horizontal` at the bottom and `overall:vertical` on the right with correct values;
   - the `outer` side of a wall is determined by rooms/function (a wall with a room only on the right
     → `left` outside, only on the left → `right`); a `Generic` wall with rooms on one side is
     exterior, on both — interior, without rooms — interior;
   - `openings: false`/`layers: false`/`offsets: false`/`overall: false` remove only their own groups;
     `skipped` for curved/curtain/degenerate walls; an empty level — `chains: []`, `bounds: []`,
     `center: null` without an error;
   - `offset:` chains for an L-shaped facade (parallel exterior faces with different offsets): the
     value equals the offset, duplicate lines are not repeated; `openings` chains for two different
     facades do not overlap at the corner (zone check), when occupied — `heuristic: "overlap"` and
     `ok: true`;
   - `refs`/`at`/`kind`/`orient` of each `ok` chain are accepted by `dimension` and create a dimension
     with the same `values` (associative: moving the wall/opening changes the value);
   - read-only: the model/Undo do not change; a repeated call gives the same JSON (determinism); a
     performance measurement on Sample House/synthetic data.
3. **`auto: building_chain`:**
   - creating a dimension from a plan chain returns `auto` and stores it;
     `elements {category:"dimension"}` shows `auto` only when present; `copy` loses `auto`, `marker`
     is carried; editing with/without/`null` works as for `door_position`;
   - errors: not a level, level mismatch, invalid `key`, not `Aligned/Linear`, repeated
     `(level, key)` pair (the existing id), extra keys;
   - `dimension` with `Layer(k)` in `refs` + `auto` passes validation and is created.
4. **Auto re-placement:**
   - moving/changing an exterior wall, an opening or the thickness/layers of a wall type at the level
     changes `refs`/`at`/values of the auto-chains of the same level without re-running the script;
     Undo restores both the geometry and the dimensions in one step;
   - deleting an opening/wall updates the chains (an opening chain left without an opening becomes
     `ok:false` — the dimension stays as before; overall dimensions are recomputed); a change only of
     another level, annotations or furniture does not touch auto-chains;
   - constrained (`locked`/`equal`) dimensions are not re-placed; `type`/`prefix`/`suffix`/`marker`/
     `level`/`id` are preserved; `Model::check()` passes after the command.
5. **`host_info`** returns `"building_dimension_plan": true` in the window/CLI/MCP/headless; the
   previous keys are unchanged; `list_commands` shows the new command and the updated descriptions.
6. **Documentation** (`docs/areas/plugins.md`, command help, the `FORMAT` comment) is updated.
7. `cargo fmt --check`, `cargo clippy` (without `--all-targets`), `cargo check` — no warnings; tests
   are not run without a direct request from the user.

---

## 8. Out of scope

- The Python script 11, its fields, batches, report, the `scripts.json` entry, README and the
  `bimcraft-scripts` plugin version — that is SPEC-079.14.
- A script fallback on an old host without `building_dimension_plan` (the script prints a message
  about updating BIMCraft).
- Dimensions along curved and curtain walls, along interior partitions, along columns/stairs/ramps,
  3D views and sections/elevations, openings in curtain cells.
- Auto re-planning when only annotations/furniture move (re-running the script re-places) and
  automatic deletion of auto-dimensions whose chain has disappeared (the dimension stays as it was,
  reference cleanup is done by the existing prune logic).
- A desktop UI for manually editing layers/chains, new MCP tools beyond the automatic visibility of
  commands, changing the ABI/project format (it stays 22, additive).
