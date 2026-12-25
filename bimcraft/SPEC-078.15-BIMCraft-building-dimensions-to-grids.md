# SPEC-078.15. BIMCraft: snapping building dimensions to grids

- **Status:** task
- **Date:** 2026-12-20
- **Repository:** BIMCraft (the working copy in the workspace is
  `/media/kat/Seagate5-2/MEGAsync/06_All/14_JS/App_33_bimcraft_plugins_remote/BIMCraft`, a symlink to
  `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`; edits are made in the BIMCraft
  repository, not in the workspace reference copy)
- **Consumer:** the `bimcraft-scripts` plugin, script 11 "Building dimensions"
  (`ТЗ-079.15-плагин-скрипт-11-привязка-к-осям.md`), BIMCraft users; issue
  [IPedrax/BIMCraft#758](https://github.com/IPedrax/BIMCraft/issues/758).
- **Related documents and code:**
  - `ТЗ-078.14-BIMCraft-планирование-размеров-здания-и-слои-стен.md` — `Face::Layer(k)`,
    `building_dimension_plan`, `auto: {"kind":"building_chain","level":…,"key":…}`, re-placement of
    auto-chains, the `building_dimension_plan` flag in `host_info`;
  - `ТЗ-078.13-BIMCraft-классификация-стен-и-авторазмеры-дверей.md` — `auto` on dimensions,
    re-placement of auto-dimensions;
  - `ТЗ-078.12-BIMCraft-компактные-запросы-и-планирование-размеров.md` — `only`/`count_only`/
    `categories`, `box_hits`;
  - `ТЗ-078.10-BIMCraft-контур-комнаты-и-маркер-размеров-для-плагинов.md` — dimension `marker`;
  - `ТЗ-079.15-плагин-скрипт-11-привязка-к-осям.md` — the script 11 change that enables and uses this
    host capability.
- **Task type:** a BIMCraft host change (Rust, `crates/core/**`, `crates/plugin/src/runtime.rs`):
  `commands/building_plan.rs`, `building_dims.rs`, `commands.rs` (command help text),
  `crates/plugin/src/runtime.rs` (`host_info`), tests `building_plan_tests.rs`/`building_dims_tests.rs`.
  **Neither the ABI, the project file format, `plugin.json` nor existing commands change in meaning**:
  an optional command parameter, a chain group in the response, a `grids_skipped` field, an optional
  `host_info` flag and an extension of automatic re-placement are added. Without these host changes
  script 11 (SPEC-079.15) will not be able to snap dimensions to grids.

---

## 0. Working rules

- Code, comments, error messages and command help are **English**.
- Changes are made in the BIMCraft repository according to its rules (AGENTS.md/workspace rules of
  the BIMCraft repository). In the plugin delivery workspace do not edit the `BIMCraft/` copy; host
  build, tests and running follow the user's rules and commands.
- **Do not break existing behaviour:** a `building_dimension_plan` request without `axes` must
  return the same set and order of `layers`/`thickness`/`openings`/`offsets`/`overall` chains with
  the same `refs`/`at`/`values` as in 078.14; existing `auto: building_chain` for walls, openings,
  offsets and overall dimensions must keep being re-placed as before.
- Nothing random or time-dependent: the plan is deterministic for one model; the chain order, keys,
  axis selection and placement are reproducible.
- New response fields and command parameters are **additive**; do not change the file format or the
  ABI.

---

## 1. Goal and user scenario

Per issue #758, building dimensions must snap not only to walls/openings/facades but also to
**project grids (`grid`)**: the user lays out the building grids (vertical and/or horizontal,
including rotated grid groups), runs script 11 "Building dimensions", and in addition to the
existing chains gets grid-to-grid dimensions (distances between adjacent parallel grids and the
overall dimension across the extreme grids) with references to grid lines. When a grid is moved,
added, deleted or changed, these auto-dimensions are updated by the host without re-running the
script, in the same Undo step as the grid change.

Scenario:

1. A level has exterior walls (the building) and grids (`grid`) whose lines pass through the
   level's building bounds or cross them.
2. Script 11 (SPEC-079.15) calls
   `building_dimension_plan {"level": …, "layers": …, "openings": …, "offsets": …, "overall": …, "axes": true}`.
3. The host, with `axes: true`, additionally groups the level's grids by direction, sorts them by
   offset and returns chains of the `axes` group:
   - `axis:<GUID of grid 1>:<GUID of grid 2>` — the distance between each pair of adjacent parallel
     grids;
   - `axis:overall:<GUID of first grid>:<GUID of last grid>` — the overall dimension between the
     extreme grids of the group (only if the group has three or more grids).
   References (`refs`) are grid lines (`{"id": "<grid GUID>", "face": "centre"}`), values in mm,
   `at` is the dimension line position outside the building bounds, checked for intersections with
   already placed chains/annotations/solid elements.
4. The script creates a `dimension` with `auto: {"kind":"building_chain","level":"<level GUID>","key":"<key>"}`
   (as for the existing chains), marks it with the `bimcraft-scripts:11` marker and shows the `axes`
   group in the report.
5. When a grid is moved (`move`), changed/added/deleted, the host recomputes the plan of the levels
   with auto-chains (including the `axes` group) and updates `refs`/`at`/`kind`/`orient` of the
   auto-dimensions with matching keys; dimension values with references to the same grids update
   automatically because the references point to the grids. Undo restores both the grids/walls and
   the dimensions in one step.

---

## 2. Current host state (what exists and what does not)

Already exists (no format change needed):

- `Element::Grid(Grid)` (`crates/core/src/model.rs`) — a straight project grid (`start`, `end`,
  `name`, `type_name`, `scope_box`, `start_offset`, `end_offset`); a grid is **not tied to a level**:
  `Model::level_of(Element::Grid(_)) == None`.
- `Model::reference_line(&Reference)` for a grid accepts only `Face::Centre` and returns the segment
  `(g.start, g.end)`; for other `face` values — the error `grid <id> has no faces; measure to its line`.
- `dimension` accepts grid references: `{"id": "<grid GUID>", "face": "centre"}` (in JSON
  `Reference` serializes `face: "centre"`), computes dimensions via `crossings`/`stations` (the
  intersection of the dimension line with the grid line); `validate_auto` for `building_chain`
  already allows any valid references (including grids) in a count ≥ 2, the `auto.key` from
  `a-z0-9:_.-` (GUIDs are already used in `wall:<GUID>:…` keys).
- `building_dimension_plan` (`commands/building_plan.rs`): `Options { layers, openings, offsets,
  overall }`, level wall analysis (`analyze`), planning and placement of chains (`plan_with`) with
  zone/solid element/annotation checks (`is_free`/`overlap_score`), a trial `Dimension` and value
  comparison (`values_match`). Grids are not read at all.
- `building_dims::keep` (`building_dims.rs`): finds `BuildingChain` auto-dimensions, determines the
  affected levels (`relevant`) by level and `Wall|Door|Window|Room` element changes with
  `level_of == Some(level)`, then replans the level via
  `plan_with(..., &Options::default(), Some(dim_id))` and updates chains that matched by `key`.
  `Element::Grid` is not part of the `relevant` check and does not appear in `level_of`, so moving a
  grid currently does not restart auto-dimensions.
- `host_info` (`crates/plugin/src/runtime.rs`) declares `building_dimension_plan: true`,
  `door_dimension_plan: true`, `room_dimension_plan: true` and others; there is no separate flag
  about grids.

What is missing and must be done:

1. The `axes` parameter of `building_dimension_plan` and planning of grid-to-grid chains.
2. The `grids_skipped` field in the response and the `axes` group in `chains`.
3. Accounting for grid changes in `building_dims::keep` (and replanning with the `axes` group
   enabled).
4. The `building_dimension_axes` flag in `host_info` for the plugin/script.
5. Command help descriptions and tests.

---

## 3. Host requirements

### 3.1. The `axes` parameter of `building_dimension_plan`

- In `commands/building_plan.rs` extend `Options` with the field `axes: bool`.
- In the `building_dimension_plan` handler read
  `axes: optional_flag(c, p, "axes")?.unwrap_or(false)`.
  **The default is `false`** (backwards compatibility: the old script 11 and old calls without
  `axes` get no new chains).
- The parameter is independent of `layers`/`openings`/`offsets`/`overall`: with `axes: true` and any
  values of the other flags, axis chains are planned (given the conditions of 3.2). With
  `axes: false` the behaviour fully matches 078.14 (see 0 and 3.8).
- No `only`/unknown-key check is introduced for this command beyond the existing one; unknown keys,
  as before, are not required.
- The help of `building_dimension_plan` in `commands.rs` is extended with a description of
  `axes?: true|false` (default false), the `axes` group, the keys `axis:<GUID>:<GUID>` and
  `axis:overall:<GUID>:<GUID>`, grid-line references and the `grids_skipped` field.

### 3.2. Selecting and grouping the level's grids

Performed only with `axes: true` and only if the level has `analysis.bounds` (the building bounds by
exterior walls; a level without exterior walls/bounds yields no grid-to-grid chains, like an empty
level in 078.14).

1. **Candidates:** all `Element::Grid(g)` elements of the model (grids are shared by the whole
   project). A grid is considered to belong to the level if its line (the infinite line through
   `g.start` and `g.end`) intersects the closed bounds rectangle of the level
   `[min_x, min_y, max_x, max_y]` expanded by `TIE_TOL` (0.01 mm). Grids whose line does not
   intersect this rectangle are not part of the level plan and do not appear in `grids_skipped`.
2. **Degenerate grids:** if `g.start.dist(g.end) < MIN_OFFSET` (1.0 mm) or the direction is not
   finite, the grid is skipped and appears in `grids_skipped` with the reason `"degenerate grid"`.
3. **Direction and grouping:** for a grid take the unit direction `u = (end - start).unit()`,
   canonicalized: if `u.0 < 0.0` or (`u.0 == 0.0` and `u.1 < 0.0`), then `u = -u` (as for facades in
   `building_plan.rs`). Two grids are parallel if `u1.cross(u2).abs() <= PARALLEL_TOL` (0.01, as for
   facades). Parallel grids form one direction group; `n = u.perp()` is the group normal. The grid
   offset along the normal: `o = g.start.dot(n)`.
4. **Duplicates:** within a group, grids whose offsets differ by less than `TIE_TOL` (0.01 mm) count
   as one line: the grid with the smallest `Guid` (by `Guid` order) remains, the others appear in
   `grids_skipped` with the reason `"duplicate grid"`.
5. **Order:** direction groups are sorted by the canonical angle of the direction `u` (e.g. by
   `atan2(u.1, u.0)` or by `u` in full coordinate order — the main thing is that it is
   deterministic and the same for the same model); within a group grids are sorted by offset `o`
   ascending, and for equal ones (within `TIE_TOL`) by `Guid`.
6. **Minimum:** if after selection/deduplication a group has fewer than two grids, no chains are
   built for it (one grid gives no dimension); a single valid grid is not written to `grids_skipped`.
7. **First/last:** in a group with `k >= 2` grids `G0…G(k-1)` in offset order:
   - adjacent pairs `(Gi, G(i+1))` for `i = 0…k-2`;
   - if `k >= 3`, additionally the overall dimension `(G0, G(k-1))`;
   - if `k == 2`, the overall dimension is not duplicated (the adjacent pair already equals it).

### 3.3. Chains of the `axes` group

For each direction group and each pair of grids from 3.2.7 a chain is built:

| Field | Value |
|---|---|
| `key` | adjacent pair: `axis:<GUID of first>:<GUID of second>` (the first is the one with the smaller offset along `n`); overall: `axis:overall:<GUID of the extreme first>:<GUID of the extreme last>` |
| `group` | `"axes"` |
| `wall` | `null` |
| `kind` | `DimKind::Aligned` (`"aligned"`) |
| `orient` | `null` |
| `refs` | `[Reference::line(Gi, Face::Centre), Reference::line(Gj, Face::Centre)]`; in JSON — `[{"id":"<GUID Gi>","face":"centre"},{"id":"<GUID Gj>","face":"centre"}]` |
| `expected` (for checking) | `|o(Gj) - o(Gi)|` (for an adjacent pair — the distance between adjacent grids; for the overall one — between the extreme ones) |
| `values` | from the trial `Dimension` (mm, rounding as for the other chains), in fact equal to `expected` (within `MEASURE_TOL`/`values_match`) |
| `at` | a point on the group's common dimension line (see placement below), rounded with `round_point` |
| `ok`/`reason` | `true`/`""` on success; `false` with a reason if placement/checking fails |
| `heuristic` | `""` or `"overlap"` (as for the other chains) |
| `order` | position in the plan's common `chains` list |

Chain order in the plan:

- the `axes` group goes **after** `offsets` and **before** `overall`: for sorting `Pending` one can
  use the rank `(2, 1)` (existing ranks: layers `(0, 0)`/`(0, 1)`, openings `(1, 0)`, offsets
  `(2, 0)`, overall `(3, 0)`), and for equal ranks an additional order so that groups follow 3.2.5
  and within a group adjacent pairs go by increasing offset `o`, then the overall dimension;
- the existing `layers`/`thickness`/`openings`/`offsets`/`overall` chains keep their keys, values,
  `order` and relative order (if an `order` shift due to the `axes` insertion is inevitable, the
  order of exactly these chains among themselves must not change; it is better to keep their
  previous `order` values, assigning `order` only after the full sort).

**Placement (`at`) and intersection checking:**

- The dimension line between two parallel grids is perpendicular to the grids, i.e. it runs along
  `n`; its position is set by a station `s` along `u` (the coordinate of a point on the line along `u`).
- For a group take the projections of the four corners of the level bounds onto `u`: `umin = min`,
  `umax = max`. Station candidates are outside the bounds on both sides: for `d` from
  `AXIS_OFFSETS = [1000.0, 1400.0, 1800.0, 2200.0, 2600.0, 3000.0]` in ascending order try
  `s = umin - d`, then `s = umax + d` (deterministic order).
- **All chains of one direction group (adjacent and overall) are placed on one dimension line**: a
  station candidate `s` is checked against the combined zone of the group at once — the segment
  along `n` from the minimum to the maximum grid offset of the group with the texts of all segments
  (adjacent and overall). For the check the same `zones_of`/`is_free`/`overlap_score` and
  `anchors`/`solids`/`created` are used as for the other chains (annotations taking `exclude_dim`
  into account during auto-replanning, as in 078.14). The first free candidate gives
  `heuristic: ""`; if there are no free ones — the candidate with the smallest `overlap_score` is
  chosen, `heuristic: "overlap"` (the same behaviour as the other chains); if there are no
  candidates with finite coordinates — all chains of the group get `ok: false`,
  `reason: "no place for axis chain"`.
- The `at` point of a specific chain of a pair `(o_lo, o_hi)` at the chosen station `s`:
  `at = u * s + n * ((o_lo + o_hi) / 2)`; for the overall dimension — `((o_first + o_last) / 2)`.
  `values` are checked with a trial `Dimension` with `kind: Aligned`, `orient: None` and the chain's
  `refs` via the existing `m.dimension_values(&trial)`/`values_match`; on mismatch —
  `ok: false`, `reason: "axis values do not match"` (a stable string).
- `heuristic: "overlap"` for a group is set on all its successful chains (they are on one line).

### 3.4. The `building_dimension_plan` response and `grids_skipped`

- The response gains the `"grids_skipped"` key — always an array (empty `[]` if `axes: false` or
  there are no skips):
  ```json
  [{"grid": "<grid GUID>", "reason": "degenerate grid"},
   {"grid": "<grid GUID>", "reason": "duplicate grid"}]
  ```
  Elements are sorted by `grid` (Guid) ascending; the reasons are only the stable strings
  `"degenerate grid"` and `"duplicate grid"`.
- `chains`: with `axes: true` the chains of 3.3 are added in the described order; with
  `axes: false` `chains` and the other fields match 078.14 (except the new empty `grids_skipped`).
- The fields `level`, `bounds`, `center`, `exterior_walls`, `internal_walls`, `junctions`, `skipped`
  do not change in meaning; `skipped` is still only about walls (`{wall, reason}`).

### 3.5. Automatic re-placement of `building_chain` on grid changes

In `crates/core/src/building_dims.rs::keep`:

1. **Accounting for grids in `relevant`:**
   - with `Changed::All` all levels of auto-dimensions are already relevant (as now);
   - in the `Changed::Ids(ids)` branch, besides checking the level and `Wall|Door|Window|Room` for
     `level_of == Some(level)`, consider **all levels** from `levels` (levels that have
     `building_chain` auto-dimensions) relevant if among the changed elements in the current or the
     previous model there is an `Element::Grid(_)` (adding, deleting, moving, editing a grid,
     changing name/type/scope box binding, etc. — any `id` that was/became a `Grid`). Grids are not
     tied to a level, so they affect all levels with auto-chains; this is normal and must be
     documented in a comment.
   - changes of types/model settings (including `grid_types`) already yield `Changed::All` via
     `changed_since` — add nothing specifically.
2. **Replanning with the `axes` group:**
   - `plan_with` in `keep` must be called with **all** groups enabled, including `axes: true` (e.g. an
     explicit `Options { layers: true, openings: true, offsets: true, overall: true, axes: true }`,
     not relying on the command default `false`). Otherwise, when a wall/grid moves, `axis:*`
     auto-chains would not be found in the new plan and would stop being re-placed.
3. **Update:** for each active auto-dimension (`!equal && locked.is_empty()`) with key `key`:
   - find the chain `c.key == key` in the new plan (including `axis:…`);
   - as now: if the chain is absent, `!c.ok`, `refs.len() < 2` or `at` is empty — leave the dimension
     alone (documented behaviour: chains that disappeared from the plan stay as they were);
   - otherwise update `refs`, `at`, `kind`, `orient` if they differ (dimension values are
     recomputed from references; for grid references moving/changing the grid changes the values
     automatically; `at` is recomputed by the plan).
4. Everything is done in the same Undo step as the grid change command (the `keep` mechanism in
   `Session` is already called after commands and falls into the common step); pinned (`locked`/
   `equal`) dimensions are not moved; the grid change command must not fail because of a
   re-placement error (best-effort, as now).

### 3.6. `dimension` and command help

- The reference and `auto` formats need no change: a grid reference is already allowed
  (`{"id": "<grid GUID>", "face": "centre"}`), `auto.key` for `axis:...` passes the existing
  character check (`a-z0-9:_.-`).
- Verify/pin with a test that `dimension` accepts `refs` from `axis:*` chains with
  `auto: {"kind":"building_chain","level":"<GUID>","key":"<key>"}` and returns `auto`.
- The help of `dimension` (the `building_chain` description branch) in `commands.rs` is extended
  with a note that chains can also be axis chains (`axis:<GUID>:<GUID>`,
  `axis:overall:<GUID>:<GUID>`), and that the auto-dimension is re-placed after commands that change
  walls, doors, windows, rooms **or grids** (`grid`) of the level/project.
- `building_dimension_plan` help — see 3.1.

### 3.7. The flag in `host_info`

- In `crates/plugin/src/runtime.rs`, in the `host_info` object next to `"building_dimension_plan": true`
  add `"building_dimension_axes": true`.
- Meaning of the flag: the host supports the `axes` group in `building_dimension_plan` (accepts the
  optional `axes`, returns `axis:*` chains, `grids_skipped`) and re-places `auto: building_chain`
  when grids change. Old `host_info` keys are preserved; the `building_dimension_plan` flag stays
  `true`.
- The `bimcraft-scripts` plugin does not change Rust code (the flag is read by script 11 through
  `host_info()`, SPEC-079.15).

### 3.8. Compatibility and edge cases

- An explicit `building_dimension_plan` call without `axes` (or `axes: false`): `chains` contains
  only the previous groups; the existing 078.14 tests for chain composition/values remain valid
  (update only the checks that compare the whole response, because of the new empty `grids_skipped`).
- `axes: true` on a level without exterior walls/`bounds`: `chains` without axis chains,
  `grids_skipped: []`.
- Grids outside the level bounds, single grids, identical duplicates, degenerate grids — see 3.2;
  the command returns no errors.
- Re-creating an auto-dimension for the same `(level, key)` pair is still forbidden
  (`CommandError`), including for `axis:*`; copying/pasting/groups still lose `auto`.
- One level can have several direction groups (e.g. an orthogonal grid set and a group rotated by
  30°): each group gives its own `axis:*` chains and its own placement; the keys are unique because
  they contain grid GUIDs.
- The `overall:*` dimensions are still computed from exterior walls, not grids; grids do not affect
  them (except the general re-placement of zones).

---

## 4. What changes in the BIMCraft repository

| File | Change |
|---|---|
| `crates/core/src/commands/building_plan.rs` | `Options.axes`; grid selection/grouping, `axis:*`/`axis:overall:*` chains, placement on a common line, `grids_skipped`; parsing `axes` in `building_dimension_plan`; the `grids_skipped` field in the response |
| `crates/core/src/building_dims.rs` | accounting for `Element::Grid` in `relevant` for all levels with auto-dimensions; replanning in `keep` with `axes: true`; comments |
| `crates/core/src/commands.rs` | help for `building_dimension_plan` and `dimension` (the `axes` parameter, the `axes` group, keys, re-placement on grid changes) |
| `crates/plugin/src/runtime.rs` | `"building_dimension_axes": true` in `host_info` |
| `crates/core/src/building_plan_tests.rs` | tests for the axis plan/`grids_skipped`/compatibility/placement |
| `crates/core/src/building_dims_tests.rs` | tests for auto re-placement of axis chains when a grid is moved/added/deleted, Undo, locked/equal |

Nothing else (file format, ABI, migrations, frontend, plugin delivery) changes.

---

## 5. Verification scenarios and acceptance criteria

Tests follow the BIMCraft repository rules (in the plugin delivery workspace host builds/tests are
not run without a direct request from the user).

1. **Compatibility:** the project from the 078.14 tests (rectangular house, composite wall, window,
   door, partition): `building_dimension_plan {"level": level}` and `{"level": level, "axes": false}`
   give identical `chains` by keys/groups/values/`refs`/`at` (only the empty `grids_skipped: []` is
   added); `auto` wall chains are re-placed when the wall moves as before.
2. **Grids `axes: true`:** an 8000×6000 house, vertical grids X=0, 3000, 8000 (GUIDs `X1,X2,X3`) and
   horizontal grids Y=0, 3000, 6000 (`Y1,Y2,Y3`). The plan with `axes: true` contains in the `axes`
   group:
   - `axis:X1:X2` = 3000, `axis:X2:X3` = 5000, `axis:overall:X1:X3` = 8000;
   - `axis:Y1:Y2` = 3000, `axis:Y2:Y3` = 3000, `axis:overall:Y1:Y3` = 6000;
   - all with `ok: true`, `group: "axes"`, `wall: null`, `kind: "aligned"`, `orient: null`,
     `refs == [{"id": <GUID>, "face": "centre"}, …]`, `at` finite and outside the bounds (within the
     `AXIS_OFFSETS` candidates), `heuristic: ""` on a free plan;
   - order: right after the `offsets` chains and before `overall`; for 2 grids in a group there is no
     separate `axis:overall`.
3. **Diagonal grids:** a grid group at 30° (2 and 3 grids) — values equal the distances between
   parallel lines along the normal, `refs` are on the grid lines, `at` outside the bounds; the
   orthogonal and diagonal groups on one level do not conflict in keys/placement.
4. **`grids_skipped` skips:** a degenerate grid (`start == end`) → `"degenerate grid"`; two
   coinciding grids → one remains, the other `"duplicate grid"` (the smaller GUID remains); a grid
   whose line does not intersect the level bounds is not in the plan; a single grid in a group
   gives no chains and is not written to `grids_skipped`; `grids_skipped` is sorted by GUID.
5. **No walls:** a level without exterior walls but with grids — `bounds: []`, `chains: []`,
   `grids_skipped: []`.
6. **Occupied space:** an annotation/solid element at the first station candidate → the next free
   candidate is chosen (`heuristic: ""`); if all are occupied — `heuristic: "overlap"` on all chains
   of the group, `ok: true`, no error; a repeated plan call gives the same result.
7. **Auto-dimension with a grid:** creating a `dimension` with `refs`/`at` of an axis chain and
   `auto: {"kind":"building_chain","level":<GUID>,"key":"axis:X1:X2"}` succeeds, the response
   contains `auto`; a second auto-dimension on the same `(level, key)` pair — `CommandError`.
8. **Moving a grid:** moving the middle grid X2 (e.g. from 3000 to 2500) with the `move` command
   without re-running the script updates the auto-dimensions `axis:X1:X2` (value 2500),
   `axis:X2:X3` (5500), `axis:overall:X1:X3` (8000) and their `at` by the new plan; one Undo restores
   both the grid and the `refs`/`at`/values of the dimensions. The same for the level(s) with
   auto-chains when the grid is common to the project (all levels with auto-dimensions change).
9. **Adding/deleting a grid:** adding a new grid re-places the existing chains; deleting a grid that
   an auto-dimension referenced does not break the command — the dimension stays as it was (the
   chain disappeared from the plan), the other chains are updated; the new key itself is not
   created (documented behaviour: the set is rebuilt by re-running script 11 with
   `replace_existing: true`).
10. **Locked/equal:** a pinned (`locked`/`equal`) auto-dimension does not move when a grid moves; the
    others update.
11. **Regression:** the existing 078.14 tests (`building_plan_tests.rs`, `building_dims_tests.rs`)
    pass; `building_dimension_plan` is still read-only and creates no undo step; `host_info`
    contains `"building_dimension_axes": true` and the previous flags.
12. **Help:** the descriptions of `building_dimension_plan` and `dimension` in `commands.rs` reflect
    `axes`, `axis:*` keys, grid references and re-placement on grid changes.

---

## 6. Order of work

1. Make changes in `crates/core/src/commands/building_plan.rs` (the `axes` parameter, grid
   selection, chains, placement, `grids_skipped`).
2. Make changes in `building_dims.rs` (`relevant` for `Grid`, replanning with `axes: true`).
3. Add `"building_dimension_axes": true` to `crates/plugin/src/runtime.rs` and update the help in
   `commands.rs`.
4. Add/update tests in `building_plan_tests.rs` and `building_dims_tests.rs` (per BIMCraft repository
   rules).
5. Build the host and verify the scenarios of section 5 (build/tests per the user's command; then
   SPEC-079.15 and the plugin rebuild).

---

## 7. Risks and limitations

- **Grids are shared by the project, not by a level:** selecting grids for a level is done by intersecting the grid line with the bounds of its exterior walls;
  changing any grid replans the auto-dimensions of all levels with auto-chains (the heartbeat cost is
  acceptable, but with many levels/chains `keep` will replan each affected level — as with a wall
  change).
- **Straight grids only:** `Grid` is a segment; there are no curved grids in the model. Curved and
  curtain walls do not affect axis chains.
- **The set of axis chains is not managed automatically:** the host updates existing chains by
  `key`; when grids are added/deleted new keys are not created and vanished dimensions are not
  deleted — the full set is rebuilt by re-running script 11 (`replace_existing: true`).
- **Axis dimension placement is heuristic:** station candidates `AXIS_OFFSETS` outside the bounds,
  the overlap check is approximate (as in 078.14); when fully occupied — `heuristic: "overlap"`.
- **`overall:*` dimensions** remain by exterior walls (not by grids).
- **Old clients:** `axes` defaults to `false`; the old script 11 on the new host will not get axis
  chains until it is updated (SPEC-079.15).
