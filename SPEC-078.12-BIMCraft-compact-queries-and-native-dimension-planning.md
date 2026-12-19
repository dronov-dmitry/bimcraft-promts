# SPEC-078.12. BIMCraft: compact queries and native dimension planning for plugins

- **Status:** task
- **Date:** 2026-12-19
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
- **Consumer:** the `bimcraft-scripts` plugin (script 09 and other plugin scripts);
  plugin changes are in SPEC-079.9.
- **Related documents and code:**
  - `crates/core/src/commands.rs` — the `elements` command (`fn elements`), command
    descriptions, `view3d::bounds_among`, `element_json_with_at`;
  - `crates/core/src/geom.rs`, `crates/core/src/dims.rs`,
    `crates/core/src/drawing_plane.rs`, `crates/core/src/rooms.rs` — room geometry,
    references and dimensions;
  - `crates/plugin/src/runtime.rs` — `bimcraft.info` (`host_info`), limits and the fuel
    trail; `crates/plugin/src/lib.rs` — registration of plugin commands;
  - `docs/areas/plugins.md` — ABI, plugin commands, `host_info`, limits;
    `docs/areas/views-and-graphics.md` — dimensions/views;
  - `ТЗ-078.10-BIMCraft-контур-комнаты-и-маркер-размеров-для-плагинов.md` —
    room outline, `room_area`, dimension marker;
  - `ТЗ-079.8-плагин-скрипт-09-внутренние-размеры-комнат.md`,
    `ТЗ-079.9-плагин-ускорение-скрипта-09-и-скриптов-плагина.md` — script 09 and
    its optimization.
- **Task type:** new core/host capabilities (`elements` commands and parameters,
  `box_hits`, `room_dimension_plan`, flags in `host_info`). Plugin ABI 1–5, the project
  format and existing commands are not broken.

---

## 0. Working rules

- BIMCraft repository code, comments, error messages and documentation are **English**;
  this spec is Russian.
- **Do not run `cargo build` or tests** without a direct request from the user;
  `cargo check`, `cargo clippy` (without `--all-targets`) and `cargo fmt` are allowed.
- Command parameters are untrusted JSON: validate types, coordinate finiteness, array
  sizes and bounds; no `unwrap`/`expect`/`panic!`/`unsafe` outside tests; errors go through
  `bad(...)`/`Err(String)`.
- New commands and parameters **do not change the model, do not create transactions/Undo
  and do not require `files`/`net`/`update` permissions**; they are available in read-only
  mode and via MCP/CLI `execute`/`list_commands` automatically.
- Do not replace the existing default `elements` behaviour: old calls without new
  parameters must produce byte-for-byte the same JSON (do not change field/key order or
  number formatting) and the same result.
- Do not add dependencies, do not change the `.bimc` format, plugin ABIs or `plugin.json`.

---

## 1. Goal and scenarios

Currently plugin scripts (primarily 09) are forced on every batch to:
- read full JSON element objects via `elements` (even when it only needs "is there a solid
  element in the box" or a few annotation fields);
- make a separate host call for each annotation category (`text`, `tag`, `dimension`,
  `spot`, `annotation`);
- check each dimension-line candidate for occupancy with separate
  `elements {bounds, limit:1}` commands;
- implement room geometry, candidate enumeration, obstacle and annotation traversal in
  the Python VM, which consumes tens of thousands of VM steps and wasm fuel.

Goal: give the host **native fast primitives for plugins**:

1. Compact/batched `elements` queries: `count_only`, `only`, `categories`.
2. The `box_hits` command — a batched occupancy check for a set of 3D boxes.
3. The `room_dimension_plan` command — native selection of positions for two interior
   room dimensions (the same logic as script 09), returning ready references/points/status
   without modifying the model.
4. Capability flags in `host_info`, so a plugin can use the new features and fall back to
   the old path on an old host.

Scenario:

1. The plugin checks `host_info()` and sees the available extensions.
2. On the new host script 09 calls `room_dimension_plan` for a room (one call instead of
   many `elements` and Python enumeration), gets ready `refs`/`at`/status, and creates the
   dimensions with the standard `dimension` command.
3. Without the new capabilities script 09 works as before; on a host with the `elements`
   extensions and `box_hits` it uses compact queries instead of full JSON and
   per-candidate calls.
4. Other plugins/scripts can use the same commands to check free space, read annotation
   anchors, etc.

---

## 2. Requirements for `elements` command extensions

### 2.1. General rules

- All new parameters are optional; their absence preserves the current behaviour.
- Unknown/invalid values of new parameters are a clear command error naming the
  parameter; do not silently ignore them.
- The new parameters work together with the existing `category`, `level`, `host`, `room`,
  `room_area`, `field`, `value`, `bounds` filters.
- All new response variants keep `id`/`guid` (where applicable) in the previous format;
  numbers/units as now (mm, internal).

### 2.2. `count_only?: boolean` (default `false`)

- With `count_only: true` the command returns only the number of matching elements
  (after all filters, including `bounds`, `field/value`, `level`, `room`, `host`,
  `categories`), **without building** the `elements` page and without calling
  `element_json_with_at`:
  ```json
  {"count": 2}
  ```
  If `bounds` was used, `"without_3d_bounds": N` is added (as now).
  `returned`/`elements` are absent from the response.
- `limit`/`offset` with `count_only` do not affect `count` (the total number of matches);
  it is acceptable to ignore them, but not to crash.
- Is `count_only` incompatible with `only`/`categories`? It is compatible with
  `categories`; `only` together with `count_only` is an error (there is nothing to project).

### 2.3. `only?: [key, …]`

- An optional array of strings — a whitelist of **top-level** keys of the element object
  in the `elements` response (e.g. `["id", "at", "point", "level"]`).
- Constraints: the array is non-empty, up to 32 strings, strings are non-empty, unique,
  of reasonable length (e.g. ≤64 characters); an error otherwise.
- In each response element only the requested keys that this element has remain; missing
  keys are not added. `id` is always included (even if not listed in `only`) — elements
  must remain identifiable.
- `only` does not change `count`, `returned`, `without_3d_bounds`; it is not combined
  with `count_only` (error).

### 2.4. `categories?: [category, …]`

- An optional array of categories (strings) instead of a single `category`; up to 32
  unique non-empty strings. Specifying both `category` and `categories` is an error.
- Semantics — the union of elements of the listed categories with the same filters
  (`level`, `field/value`, `bounds`, `host`, `room`, `limit/offset`). Output order is the
  existing model traversal order (as with `category: None` plus a category filter),
  deterministic.
- The `field/value` filter without `category` already works across all categories that
  have the field; with `categories` — only across the listed ones.
- Response is the previous `{count, returned, elements, without_3d_bounds?}`.
- Goal: one request for annotations (`["text","tag","dimension","spot",
  "annotation"]`) instead of five host calls.

---

## 3. The new `box_hits` command

A native batched occupancy check of a set of 3D boxes against elements that have 3D
extents (the same selection that `elements {bounds, limit:...}` uses now:
`view3d::bounds_among`).

### 3.1. Parameters

```json
{
  "boxes": [
    [[minx, miny, minz], [maxx, maxy, maxz]],
    ...
  ],
  "ids": false,
  "limit": 1
}
```

- `boxes` is a required array of 1…256 boxes (or more with a justified limit, but a
  fixed cap is mandatory); each box is `[[x,y,z],[x,y,z]]` in internal mm, all numbers
  finite, `min <= max` on each axis; otherwise an error with the box index.
- `ids` (boolean, default `false`) — return a list of ids of intersecting elements for
  each box (no ids for `false`).
- `limit` (integer 1…16, default `1`) — max ids per box with `ids: true` (does not
  affect `count` — it is always the full count).
- The command changes nothing in the model/Undo, requires no permissions and works in
  read-only/MCP.

### 3.2. Response

```json
{
  "hits": [
    {"index": 0, "count": 2, "hit": true, "ids": [100016]},
    {"index": 1, "count": 0, "hit": false}
  ],
  "without_3d_bounds": 44
}
```

- `hits` in `boxes` order; `index` is 0-based; `count` is the number of elements with
  3D extents intersecting the box (including boundaries, like `elements bounds`);
  `hit = count > 0`; `ids` is present only with `ids: true`, contains up to `limit` ids
  in the deterministic model traversal order.
- `without_3d_bounds` is the number of model elements without 3D extents (it does not
  depend on the boxes; as in `elements bounds`), or is omitted if not needed; fix one
  behaviour in the implementation and tests.
- Performance requirement: one pass/one call checks all boxes (not N `elements`
  calls), and the result matches the equivalent
  `elements {bounds, count_only:true}` check on each box.

---

## 4. The new `room_dimension_plan` command

Native (Rust) selection of positions for two interior dimensions of one room. The
command **only plans**; it creates and deletes nothing; creating dimensions remains with
the plugin/script (`dimension` with `marker`/`type`/`prefix`/`suffix`).

### 4.1. Parameters

```json
{
  "room": 100025,
  "room_area": "finish"
}
```

- `room` is the id or GUID of a room (`Element::Room`); otherwise an error.
- `room_area` is optional: `centre`, `finish` (default) or `wall`; the same as in
  `elements` for a room; an error for any other value.
- No `prefix`/`suffix`/`type`/`marker`/`replace_existing`: they do not affect planning
  geometry (type/text affect drawing, but not zone occupancy in the current 09 logic).
  Accounting for the width/height of the type text is not required in this task.
- Time/size limit: a room with more edges/holes than a reasonable limit is processed
  without panicking; if needed, return a clear `reason`/error.

### 4.2. Planning logic

Reproduce the deterministic logic of script 09 (SPEC-079.8, README 09) in the core:

1. Build the room outline for the selected `room_area` (`outline`, `holes`,
   `segments`); if the room is not enclosed/degenerate — a result with a reason
   (`not enclosed`, `degenerate outline`).
2. Find the two room axes: `u` along the longest edge of `segments`, `v` perpendicular;
   collect the extreme parallel edges (`u_min/u_max`, `v_min/v_max`) with a parallelism
   tolerance of 0.001 and 1 mm, as now.
3. Candidate line positions: for a rectangular outline (4 orthogonal edges) the fractions
   `0.5, 0.35, 0.65, 0.25, 0.75, 0.15, 0.85`; for other outlines
   `0.5, 0.35, 0.65` (or another documented behaviour matching the updated script 09).
4. Checking a line inside the outline: a rectangle without holes — all points inside; a
   rectangle with holes — check the holes; a complex outline — five points (ends on the
   wall, interior points strictly inside, holes excluded).
5. Occupancy: the text zone (60% of the length, minimum 400 mm, maximum the length; width
   300 mm) and a thin line box (±50 mm); level annotations (`text`, `tag`, `dimension`,
   `spot`, `annotation`) by `at`/`point` anchors with a 200 mm margin; solid elements
   with 3D extents in the level z range +100…2300 mm. Annotations/obstacles are read from
   the **current model at call time** (already created dimensions count as annotations).
6. Selection: the first candidate with `inside == 5 && busy == 0`; otherwise the best by
   `(5 - inside) + busy` with `overlap`/`inside` flags; if none fits —
   `no free place inside room`.
7. References: for the axes return **core-resolved references** (in the format that
   `dimension.refs` accepts: `{id, face?}` / `{point?}`) corresponding to the selected
   opposite edges/points on them, so that `dimension` creates associative dimensions
   without Python enumeration of variants. If there is no snap for a side — a reason
   `no reference could be attached` / similar, as in 09.
8. The `at` point is the centre of the dimension line at the selected fraction; the
   dimension values may be returned for information (`values`), but the script still
   gets them from the `dimension` response.

### 4.3. Response

Minimally:

```json
{
  "room": 100025,
  "room_area": "finish",
  "placements": [
    {
      "axis": "length",
      "ok": true,
      "refs": [{"id": ..., "face": "left"}, {"id": ..., "face": "left"}],
      "at": [3050.0, 2620.0],
      "values": [5800.0],
      "heuristic": "",
      "reason": ""
    },
    {
      "axis": "width",
      "ok": true,
      "refs": [...],
      "at": [...],
      "values": [3800.0],
      "heuristic": "",
      "reason": ""
    }
  ]
}
```

- `placements` always contains two elements (`length`/along `u` and `width`/along `v`)
  with `ok`, `reason` (empty string on success), `heuristic`
  (`""|"overlap"|"inside"`), `refs`, `at`, and on success `values`.
- Skip/partial-success reasons match 09 in meaning: `not enclosed`, `degenerate outline`,
  `no parallel opposite edges`, `room too narrow`, `no free place inside room`,
  a snapping error.
- The command does not change the model, does not create Undo/transactions, requires no
  permissions; in read-only it returns the same plan (planning is reading).
- Determinism: the same call on the same model gives the same JSON.

### 4.4. Performance

- One `room_dimension_plan` call per room replaces, in the plugin, reading annotations
  and levels, checking solids, and the whole Python candidate enumeration.
- Internally: one pass over candidates with caching of extents/references for the call;
  no repeated full element scans per candidate.
- On the Sample House reference model (4 rooms with furniture/doors/annotations)
  planning one room must be noticeably faster than the previous set of host calls from
  script 09; record a measurement (time and/or the number of internal accesses) in the
  task report. The requirement for the number of Python steps of script 09 is in
  SPEC-079.9.

---

## 5. Capability flags in `bimcraft.info` (`host_info`)

Add to the `host_info` response object (without changing existing keys/ABI):

```json
{
  "elements_options": {
    "count_only": true,
    "only": true,
    "categories": true
  },
  "box_hits": true,
  "room_dimension_plan": true
}
```

- The plugin checks the presence/truth of the keys and uses the new features only when
  supported; missing keys mean an old host (see SPEC-079.9, fallback).
- The flags must be visible in the window, in CLI/MCP and in headless sessions.
- Document the flags in `docs/areas/plugins.md` and in command descriptions
  (`crates/core/src/commands.rs`; the MCP/CLI section sees commands and parameters
  automatically via `list_commands`; update the `elements`/new command descriptions for
  agents if needed).

---

## 6. Compatibility, errors and safety

- Plugin ABI 1–5 does not change; old plugins do not know the new parameters and keep
  working.
- `elements` without the new parameters gives the previous JSON and behaviour; the new
  parameters only extend.
- Validation errors: `only` (not an array/empty/duplicates/length/not a string),
  `categories` (not an array/empty/duplicates/together with `category`), `count_only`
  (not a bool, together with `only`), `box_hits` (not an array/empty/over the limit/bad
  coordinates/`min > max`/non-numeric/`NaN`/infinities/`limit` out of range),
  `room_dimension_plan` (`room` is not a room/unknown, invalid `room_area`) — without
  panics, with parameter names/indices.
- Read-only commands: they do not call `Session::transaction`, do not change the
  model/Undo, do not require `files`/`net`; they work under `Access::Read`/`mcp --read-only`.
- Responses are size-bounded (`boxes`, `ids`, `only`, `categories`, `elements` page
  limits) so as not to overflow the plugin response limit/host buffer.

---

## 7. Acceptance criteria and tests

1. `elements` without the new parameters passes the existing tests with unchanged JSON;
   the new parameters are covered by tests:
   - `count_only` returns `{count}` (and `without_3d_bounds` with `bounds`), does not
     contain `elements`/`returned`, ignores `limit/offset`, errors with `only`;
   - `only` leaves only the requested keys + `id`, validates the list;
   - `categories` unions the categories, is compatible with filters/pagination, errors
     with simultaneous `category`, validates.
2. `box_hits`: tests on 1/several/overlapping boxes, empty/with boundaries, elements
   without 3D extents, `ids`/`limit`, the box count limit, parameter errors; `count`
   matches `elements {bounds, count_only:true}`; no model/Undo changes; the call in
   read-only.
3. `room_dimension_plan`: tests on a rectangular, rotated, L-shaped room with and without
   holes, with furniture/doors/annotations, without parallel edges, a narrow room, an
   unenclosed/degenerate one, a non-room; results match the 09 reference rules; `refs`
   are accepted by the `dimension` command and give associative dimensions; the
   model/Undo do not change; read-only works; determinism; a performance measurement on
   Sample House/synthetic data.
4. `host_info` returns the new flags in the window/CLI/MCP/headless; the old keys are
   unchanged; `list_commands` shows the new parameters/commands in the descriptions.
5. `cargo fmt --check`, `cargo clippy` (without `--all-targets`), `cargo check` — no
   warnings; tests are run only with the user's permission (do not run
   `cargo build`/`cargo test` within the task without a direct request).
6. Documentation (`docs/areas/plugins.md`, command descriptions) is updated.

---

## 8. Out of scope

- Item 7 of the previous discussion — a native Rust helper specifically for script 09
  inside the plugin — is **done neither here nor in SPEC-079.9**. In the host only the
  generic `room_dimension_plan` command for any room/plugin is allowed.
- Changes to the Python script 09, `@next` batches, script precompilation of the plugin
  and VM/JSON-bridge optimization are SPEC-079.9.
- Changes to the Scripts panel/UI MCP tools (except the automatic visibility of the new
  parameters/commands in `execute`/`list_commands`), new MCP tools, changes to the
  ABI/project format.
