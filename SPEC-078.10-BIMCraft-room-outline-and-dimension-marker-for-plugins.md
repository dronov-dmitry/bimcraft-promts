# SPEC-078.10. BIMCraft core: room outline in `elements` and dimension marker for plugins

- **Status:** task
- **Date:** 2026-12-18
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (in the plugins working folder `BIMCraft/` this is only a read-only copy; do not change it)
- **Consumer:** the `bimcraft-scripts` plugin, script 09 "Room dimensions" (SPEC-079.8), and also
  other plugins/scripts that need room geometry and a mark on the dimensions they created; issue
  [IPedrax/BIMCraft#760](https://github.com/IPedrax/BIMCraft/issues/760) (automatic room interior
  dimensions).
- **Related documents:**
  - `ТЗ-079.8-плагин-скрипт-09-внутренние-размеры-комнат.md` — script 09, the main consumer;
  - `ТЗ-078.8-BIMCraft-выделение-для-плагинов.md` — an example of extending context/commands for plugins;
  - `docs/areas/plugins.md` — how plugins and VM scripts call core commands;
  - help for the `elements`, `dimension`, `room` commands in `crates/core/src/commands.rs`.
- **Task type:** extension of the BIMCraft core (the `elements`, `dimension` commands, the `Dimension`
  structure). The plugin binary ABI, host imports, `host_info()`, `describe`/manifest do not change. The
  project format stays `22`; the new `marker` field is an additive optional field (like other
  "22 also:" entries in the comment on `FORMAT`).

---

## 0. Working rules

- Work **in the real host repository** at the path above; do not change the `BIMCraft/` copy in the
  plugins folder.
- Code, comments, UI strings and command help are **English**; repository documentation is
  Russian (this spec is Russian).
- **Do not run `cargo build` or tests** without a direct request from the user; `cargo check`,
  `cargo clippy` (without `--all-targets`) and `cargo fmt` are allowed.
- ABI 1–5 plugins, their responses and the core commands must work as before. There are no new
  mandatory fields in responses of existing commands: all changes are additive (new keys in JSON,
  a new optional parameter, a new optional element field).

---

## 1. Problem and goal

Script 09 must place two interior (finish) dimensions in each room, not overlapping furniture
or annotations, and be able to re-run without duplicates. The core currently does not allow this:

1. **There is no room outline.** `elements {category: "room"}` (`commands.rs::elements` →
   `element_json_with`, the `Element::Room` branch) returns only `enclosed`, `area_m2`, `perimeter_m`,
   `unbounded_height`, `volume_m3`, `shares_space_with`. There are no boundary points/segments in the
   response. `edit_boundary` reads the outline only for floors, ceilings, roofs, shafts and filled
   regions; it does not accept a room. The script cannot learn the room polygon, and therefore cannot
   compute its length/width and choose a place for the dimension line.
2. **The room measurement cannot be chosen.** `RoomArea` defaults to `Centre` (along wall axes),
   and `elements` always computes the room using the project setting `Model::room_area`. For interior
   (finish) dimensions a measurement by finish faces is needed (`RoomArea::Finish`): the points of
   such an outline lie on the outer (finish) faces of walls, and `dimension` with `refs: [[x,y], …]`
   snaps them to `Face::Left`/`Face::Right` of the wall (`Model::reference_lines` → `walls::faces`),
   so the dimension becomes associative and measures exactly the finish size between finishes.
3. **There is no way to mark its own dimensions.** `Dimension` has no `params` fields (`Element::params_mut`
   returns `None` for dimensions), and there is no other way to distinguish a script-created dimension
   from a user one. Without this, re-running 09 either spawns duplicates or requires the risky deletion
   of the user's dimensions.

Goal:

- **A.** In `elements`, add an optional `room_area` parameter (`centre` | `finish` | `wall`) and,
  for enclosed rooms, boundary fields `outline`, `holes`, `segments` (for the selected measurement).
- **B.** In `dimension` and `Dimension`, add an optional string `marker` — a mark of the script that
  created the dimension (not drawn, not printed, stored in the project, returned in `elements`).
  Script 09 sets `marker: "bimcraft-scripts:09"`: on a re-run it deletes only its own previous
  dimensions and places new ones.

---

## 2. The `elements` protocol: room measurement and outline

### 2.1. The `room_area` parameter

The `elements` command accepts a new optional parameter:

```text
room_area?: "centre" | "finish" | "wall"
```

- The names are the same as `RoomArea::name()` (`centre`, `finish`, `wall`); case handling is the
  same as for other named parameters of core commands.
- Not passed / `null` — the project setting `Model::room_area` is used (previous behaviour).
- An unknown value is a command error: `` `room_area` is centre, finish or wall, not `{x}` ``.
- The parameter affects only room elements (`Element::Room`) in the response of this call:
  `enclosed`, `shares_space_with`, `area_m2`, `perimeter_m`, `volume_m3`, and also the new fields
  `outline`, `holes`, `segments`. For other categories and for search/filtering (`host`, `room`,
  `bounds`, `field`/`value`) the parameter changes nothing.
- Assigning a room to a component (`rooms.component(c)`, the `room` field of components) still follows
  the project setting `Model::room_area` — `room_area` in `elements` does not change it.
- The model is not modified, no undo step is created; reading works like the other `elements` calls.
- Implementation: `Rooms::bound(r, at)` already accepts the desired measurement (`Rooms::plan` caches
  plans by `(level, at, room_area_default)`). It is enough to pass the selected `at` into
  `element_json_with` / the `rooms.bound(r, room_at)` call; `element_json_with` for other callers takes
  `m.room_area` by default.

### 2.2. New fields of the room element

In the `Element::Room` branch (`element_json_with`), for a room whose region is found
(`rooms.bound(r, room_at)` returned `Ok(region)`; `enclosed: true`), add to JSON:

| Field | Type | Rule |
|---|---|---|
| `outline` | array of `[x, y]` | the outer closed room outline (`Region::outer`), points in traversal order; the last point does **not** repeat the first one (closure is the edge from the last point to the first). Coordinates are project millimetres, like `from`/`to` of `property_line.segments`. |
| `holes` | array of arrays of `[x, y]` | inner island outlines (`Region::holes`), each is the same kind of closed outline; `[]` if there are no islands. |
| `segments` | array of objects | edges of the outer `outline`, in order, one object per edge: `{"from": [x, y], "to": [x, y], "length": mm}`; `length` is the edge length in mm, rounded to 0.01 (`hundredth`), like in `property_line`. The number of segments equals the number of points in `outline`; the last segment goes from the last point to the first. `holes` edges are not included in `segments`. |

- The measurement (`room_at`) determines the geometry: with `finish` the outline runs along wall
  finish faces, with `centre` along axes, with `wall` along each wall's own measurement (like
  `RoomArea::Wall`). `area_m2`, `perimeter_m`, `volume_m3` are computed from the same region as before
  (for the selected `at`).
- A frozen room (`frozen`) uses the stored (`r.kept`) outline for the selected measurement — the
  existing `Rooms::bound` behaviour.
- **An unenclosed room (`enclosed: false`)**: the `outline`, `holes`, `segments` fields are **not
  added** (absent), just like `shares_space_with` on `Unbound::NotEnclosed`. The script checks
  `enclosed` / the presence of `outline`.
- `shares_space_with` remains as before (on `Unbound::Shared`).
- Rounding of `outline`/`holes` coordinates is the same as for points in `property_line.segments`
  (`from`/`to`); do not introduce additional rounding to whole mm. `length` is rounded with `hundredth`.

Example response (a 3000×2500 room along axes; the `finish` measurement gives 2800×2300):

```json
{
  "id": 100456,
  "guid": "…",
  "category": "room",
  "level": "…",
  "name": "Living",
  "number": "1",
  "point": [1500, 1250],
  "enclosed": true,
  "area_m2": 6.44,
  "perimeter_m": 10.2,
  "unbounded_height": 2500,
  "volume_m3": 16.1,
  "outline": [[100, 100], [2900, 100], [2900, 2400], [100, 2400]],
  "holes": [],
  "segments": [
    {"from": [100, 100], "to": [2900, 100], "length": 2800},
    {"from": [2900, 100], "to": [2900, 2400], "length": 2300},
    {"from": [2900, 2400], "to": [100, 2400], "length": 2800},
    {"from": [100, 2400], "to": [100, 100], "length": 2300}
  ]
}
```

### 2.3. Compatibility and response size

- The new keys are additive; old scripts/plugins ignore them. An old host does not know the `outline`
  key or the `room_area` parameter: there `elements` ignores the unknown parameter, and the field will
  be absent — script 09 checks for `outline` on enclosed rooms and reports that a build with
  SPEC-078.10 is required.
- The response size grows by outline points; the standard `elements` limit (`limit` 500, pages via
  `offset`) and the plugin-call `MAX_REPLY` remain; script 09 pages through and filters by `level`.
- Commands that return a room through `element_json_with` (including `elements` itself) get the same
  fields without a separate change: the edit is in the single `Element::Room` branch.

---

## 3. The `dimension` protocol: the `marker` field

### 3.1. Model and project format

- In `struct Dimension` (`crates/core/src/model.rs`) add:
  ```rust
  /// A script's own mark on the dimension it made (`bimcraft-scripts:09`): never drawn or reported, kept in
  /// the file so a script can find and replace only its own dimensions. New in file format 22 (additive).
  #[serde(default, skip_serializing_if = "Option::is_none")]
  pub marker: Option<String>,
  ```
- In `Dimension` constructors (the `dimension` command, `dimension_edit`, and any other places that
  create annotations — e.g. Align/temporary/alignment locks) add `marker: None` (where the structure
  is built as a whole) — existing dimensions have no marker.
- **`FORMAT` stays 22.** In the comment above `FORMAT`, add a line in the style: "22 also: a dimension
  may carry a script `marker` (`marker`, up to 64 characters, not drawn); earlier readers of 22 list
  it as left out and lose it on save."
- Old projects without the field open with no migration. Old builds that read format 22 may lose
  `marker` on save (it is listed as an unknown field) — for script 09 this only means losing
  idempotency after re-saving in an old BIMCraft; model data is not affected.

### 3.2. The `dimension` command

- **Creation** (`dimension`): a new optional `marker` parameter — a string.
  - `null`/absent/empty after `trim()` — no marker.
  - A string longer than 64 characters after `trim()` is a command error:
    `` `marker` is at most 64 characters ``.
  - Stored as `Dimension.marker = Some(trimmed)`.
- **Editing** (`dimension {id, …}` → `dimension_edit`): accepts `marker`:
  - a string — set/replace (same length rules);
  - `null` or `""` — clear (`None`);
  - the parameter absent — the marker is not changed; editing any other fields (`at`, `refs`, `type`,
    `prefix`, `suffix`, `above`, `below`, `replace`, `kind`, `orient`, `equality`, …) preserves the
    marker.
- **Command response**: `dimension` on creation and `dimension_edit` on editing return the `"marker"`
  key: the stored string or `null` if there is no marker. This lets the script tell a new host from an
  old one: if it sent `marker` and the response has no `marker` key, the host does not support the
  marker (section 4 of SPEC-079.8).
- The marker is **not drawn** on plans/sheets and does not affect dimension computation,
  `equal`/`locked`/`texts`, type matching, etc. Copying a dimension (`copy`) carries `marker` along
  with the element fields — a copied dimension also counts as a script dimension.
- `modify {params}` does not apply to dimensions (`Dimension` has no `params`) — `marker` is changed
  only by the `dimension` command.

### 3.3. The `elements` response

- In the `Element::Dimension` branch (`element_json_with`, next to `values`/`labels`) add:
  ```rust
  if let Some(marker) = &d.marker {
      extra.insert("marker".into(), json!(marker));
  }
  ```
- The field is present in the dimension JSON only when a marker is set; ordinary dimensions have no
  key.
- The script finds its dimensions like this:
  `elements {"category": "dimension", "level": <level>, "limit": 500, "offset": …}` → `elements[i]["marker"] == "bimcraft-scripts:09"`.
- When a dimension is deleted (`delete`), the marker goes away with the element; no separate cleanup
  is needed.

---

## 4. Changes in the BIMCraft host

| File | What changes |
|---|---|
| `crates/core/src/model.rs` | `Dimension.marker: Option<String>`; `marker: None` at `Dimension` creation sites; the "22 also:" comment above `FORMAT` (`FORMAT` itself unchanged); no `lenient` entry is needed (the field is optional). |
| `crates/core/src/commands.rs` (`elements`, ~31839) | Parse the optional `room_area` (`RoomArea::from_name` or similar; error on an unknown value); compute `room_at = given.unwrap_or(m.room_area)`; pass `room_at` into `element_json_with` (e.g. `element_json_with_at(m, id, &rooms, room_at)`, `element_json_with` remains a wrapper using `m.room_area`). |
| `crates/core/src/commands.rs` (`element_json_with`, `Element::Room` branch, ~5921) | `rooms.bound(r, room_at)`; on `Ok(region)` — `outline` (`region.outer`), `holes` (`region.holes`), `segments` (`geom::ring_edges(&region.outer)` → `{from, to, length: hundredth(a.dist(b))}`); `area_m2`/`perimeter_m`/`volume_m3` from the same `region`; on error — as before (`enclosed: false`, `shares_space_with`). |
| `crates/core/src/commands.rs` (`dimension`, `dimension_edit`, the `Element::Dimension` branch in `element_json_with`) | Parse/store `marker` (trim, ≤ 64 characters, `null`/empty clears); `marker` in the creation/editing response; `marker` in `elements` when present. |
| Command help in `crates/core/src/commands.rs` | In the `elements` description (and/or `room`) — the `room_area` parameter (`centre|finish|wall`) and the room fields `outline`/`holes`/`segments`; in the `dimension` description — `marker` (string ≤ 64 characters, not drawn, for marking dimensions by scripts) and the response with `marker`. |
| `docs/areas/plugins.md` (if it describes commands for plugins) | Briefly: `elements {category:"room", room_area:"finish"}` returns the room outline; `dimension {…, marker}` marks a dimension, `elements {category:"dimension"}` returns `marker`; an example for script 09. |

There are no new host imports, no ABI/`host_info()`/`describe()`/SDK changes and no new format files.

---

## 5. Verification scenarios and acceptance criteria

1. `elements {"category": "room"}` on a room enclosed by walls: the response has `outline`, `holes`,
   `segments`; the number of segments equals the number of points in `outline`; the sum of segment
   lengths matches `perimeter_m` (to rounding precision) for the same measurement; `outline` does not
   repeat the last point; `length` matches `from`→`to`.
2. `elements {"category": "room", "room_area": "finish"}` and `room_area: "centre"` give different
   outlines/areas according to the room/project setting: for a wall with finish layers the finish
   outline is shifted inward by the finish thickness; `area_m2`, `perimeter_m`, `volume_m3`,
   `outline`, `holes`, `segments` are consistent with each other. Without `room_area` the behaviour
   matches the previous one (the project measurement).
3. A room with an island (e.g. a column/shaft inside) returns a non-empty `holes`; `segments` still
   contains only `outline` edges.
4. An unenclosed room (`enclosed: false`): there are no `outline`/`holes`/`segments` keys; a frozen
   room returns the stored outline; `shares_space_with` works as before. An unknown `room_area` value
   gives a command error and does not change the model.
5. `dimension {"level": …, "refs": [[x1,y1],[x2,y2]], "at": [ax,ay], "marker": "bimcraft-scripts:09"}`
   creates a dimension; the response contains `"marker": "bimcraft-scripts:09"` and `values`; the
   dimension does not draw the marker and is computed/displayed like an ordinary one. 65 characters in
   `marker` is an error.
6. `elements {"category": "dimension"}` returns `"marker": "bimcraft-scripts:09"` on a marked dimension
   and does not contain the `marker` key on an ordinary one. `dimension {"id": id, "at": …}` preserves
   the marker; `dimension {"id": id, "marker": null}` (or `""`) clears it — the response has
   `"marker": null`, and the key disappears from `elements`.
7. A dimension placed by the room outline points with `room_area: "finish"` snaps to wall faces
   (`refs` in the response are wall references, not coordinate points; when the wall moves, the
   dimension follows it and changes length).
8. A project saved with `marker` opens in a build with SPEC-078.10 (the marker is there) and in earlier
   builds of format 22 (it opens without crashing; the marker may be lost on re-saving in the old
   build). Projects without markers and existing commands/undo/redo do not change.
9. Help for `elements`/`dimension` and `docs/areas/plugins.md` describe the new behaviour; `cargo check`,
   `cargo clippy` (without `--all-targets`) and `cargo fmt` pass. Tests are not run without a direct
   request from the user.

---

## 6. Order of work

1. `model.rs`: the `Dimension.marker` field, `marker: None` at creation sites, the "22 also:" comment
   on `FORMAT`.
2. `commands.rs`: `dimension`/`dimension_edit` (parsing, storing, response) and `elements` (the
   `Element::Dimension` branch in `element_json_with`).
3. `commands.rs`: `elements` — the `room_area` parameter; `element_json_with`/the `Element::Room`
   branch — `outline`, `holes`, `segments` for the selected measurement.
4. Command help and `docs/areas/plugins.md`.
5. Verify the scenarios of section 5; `cargo check`/`cargo clippy`/`cargo fmt` (without building/testing
   without a user request).
6. Separately — script 09 and the plugin per SPEC-079.8 (in the plugin repository).

---

## 7. Risks and limitations

- **`elements` response size**: room outlines enlarge the JSON; with hundreds of rooms, paging
  (`limit`/`offset`) and filtering by `level` are needed (script 09 does this). The `MAX_REPLY` limit
  of plugin calls does not change.
- **`room_area` is only for display in this call**: it does not change room/wall settings or the
  assignment of components to rooms; plans and other commands keep computing with the project
  measurement.
- **Outline and dimension snapping**: the finish outline lies on outer wall faces (`walls::faces`
  accounts for finish layers), so outline points snap to `Face::Left`/`Face::Right`. An outline along
  room separators (`room_separator`) does not correspond to walls — a dimension to such a side will
  not snap; this is a limitation of script 09 (it skips the room/direction with a clear reason in the
  report), not of the core.
- **Marked dimensions**: the marker is visible only through `elements`; the user does not see it in
  the UI. A copy of a marked dimension is also marked — script 09 deletes copies too; this is
  documented in the plugin README (the user can remove the mark via `dimension {id, marker: null}`).
- **An old reader of format 22** loses `marker` on re-save; the format version is deliberately not
  bumped (an additive field, backwards compatibility matters more).
- **Multiple rooms and performance**: room region computation is already cached in `Rooms` by
  `(level, at, room_area_default)`; there are no new geometry passes besides serializing the outline.
- **Naming**: `marker` was chosen over `tag`/`label`/`note` to avoid confusion with `tag` elements,
  dimension `labels` and `text` text notes.
