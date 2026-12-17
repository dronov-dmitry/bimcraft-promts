# SPEC-078.6: core — 2D component placement by area, accessible to plugins

- **Status:** draft
- **Date:** 2026-12-17
- **Project:** BIMCraft (Rust, `bimcraft-core`, `bimcraft-plugin`, `bimcraft-plugin-sdk`, `bimcraft-ui-egui`), working copy `BIMCraft-092`
- **Branch:** new, from `main`
- **Related documents:** `docs/areas/plugins.md`, `SPEC-078-plugin-limits-and-abi-3.md`, `crates/plugin/CLAUDE.md`, `crates/plugin-sdk/CLAUDE.md`, issue [#761](https://github.com/IPedrax/BIMCraft/issues/761) (Smart 2D Component Placement & Patterning)
- **Consumer:** Python plugin (`bimcraft-plugin-vm-python`, separate repository) and script per TZ-079.5
- **Task type:** core and plugin sandbox additions that allow automated placement of 2D components (roof tiles, bricks, flooring, etc.) over a given area by the plugin, without changing the core for each component type.

---

## 0. Summary

Issue #761 requests a tool: scans a 2D component file, shows a search menu with previews, the user selects a component and applies it to the selected area (section, roof surface), components are placed automatically at a given centre-to-centre pitch, accounting for boundaries, edges, corners, partial components, rotation, and alignment.

At the time of writing this spec, the plugin (ABI 1/2, as well as the planned ABI 3 from SPEC-078) **cannot** perform this task fully, because:

1. The plugin cannot read the library file and build a component list with previews.
2. The plugin does not know the geometry of the selected area boundary (section contour, roof surface).
3. The plugin cannot trim a component by the boundary and handle partial components on edges.
4. The plugin cannot show a component preview (image) in the panel — only host whitelist icons.
5. The plugin cannot draw components on the view canvas before fixing them in the model.
6. Single-call limits (20M fuel, 5 s, 1000 commands) are insufficient to fill a large area with a small pitch.

This spec describes what needs to be added to the **core and plugin sandbox** so that after implementation, the plugin (per TZ-079.5) can perform the task from issue #761.

---

## 1. State before implementation

### 1.1. Plugin sandbox (ABI 1/2, see `crates/plugin/src/runtime.rs`)

| Limit | Value |
|---|---|
| wasmi fuel | 20,000,000 instructions |
| Real time | 5 s |
| Model commands per call | 1,000 |
| Guest memory | 64 MiB |
| Plugin response | 16 MiB |
| Host imports | `execute`, `log`, `info`, `update_check`, `update_apply` |

The plugin sees the model only through `Session::execute` commands. No files, network, clock, or random numbers. No access to core geometry (contours, curves, booleans). One call = one transaction = one Undo step.

### 1.2. Plugin panels (ABI 2, see `crates/plugin/src/manifest.rs`)

Widgets: `label`, `row`, `group`, `text`, `number`, `checkbox`, `select`, `level`, `library`, `selection`, `button`, `table`, `text_panel`, `separator`. Icons only from the host whitelist (`code`, `script`, `settings`, `play`, `refresh`, `folder`, `report`, `list`, `table`, `document`, `search`). No arbitrary images, no previews, no HTML/webview.

### 1.3. Core: existing component-related features

- `groups.rs` — model groups and detail groups, repeating details (in core, not via plugin).
- `fills.rs` — fill patterns, filled region types, filled regions (in core).
- `framing_members` — plugin can create framing members by specification (up to 5000 per call).
- `elements` — reading model elements by category.
- `family` — creating/saving families.

### 1.4. What the plugin cannot do (for issue #761)

| Requirement from #761 | Can plugin do it now? | Why not |
|---|---|---|
| Scan component library file | ❌ No | No API to read library as component file; only `files` on specific host command paths |
| Search menu with component previews | ❌ No | No `search`/`list` with images (ABI 3 adds `search`/`list`, but not images); icons only from whitelist |
| Apply to selected area with boundary trimming | ❌ No | Plugin does not receive area boundary geometry from core |
| Edge, corner, and partial component handling | ❌ No | No boolean/component trimming by contour in sandbox |
| Component preview in panel | ❌ No | No arbitrary images from plugin |
| Draw on view canvas before fixing | ❌ No | Plugin does not draw on canvas, only creates model elements |
| Large area, small pitch | ⚠️ Limited | 1000 commands / 5 s / 20M fuel per call |

---

## 2. Goals

After implementing this spec, the plugin (written per TZ-079.5) should be able to:

1. **Get selected area geometry** — section contour, roof surface, selected line or set of lines as an array of points/segments (mm).
2. **Calculate placement grid** inside this area with given centre-to-centre pitch, rotation, and alignment.
3. **Trim components by area boundary** — determine which components fall fully, which partially, discard or trim by edge.
4. **Show component previews** in the plugin panel (small images/icons of components from the library).
5. **Place components in the model** as elements (families, detail components, filled regions) in a single call with Undo.
6. **Work within reasonable limits** — extended limit profile for large areas (Extended from SPEC-078), or background/batch processing.

---

## 3. Out of scope

- Not included: the Python plugin implementation itself (TZ-079.5).
- Not included: implementation of specific component types (roof tiles, bricks) — this is plugin data.
- Not included: component library marketplace, downloading from the internet.
- Not included: unlimited limits — Extended is finite (500M fuel, 30 s, 5000 commands).
- Not included: drawing components directly on the canvas by the plugin without creating model elements.
- Not included: network access, clock, random numbers in the plugin.

---

## 4. Key decisions

### 4.1. New core commands (in `crates/core/src/commands.rs`)

The plugin calls them via `bimcraft.execute`. Each command runs in its own plugin transaction.

#### 4.1.1. `component_boundary` — area boundary geometry

Returns the contour of the selected area/view/section.

```json
{"command": "component_boundary", "params": {
  "selection": ["<guid1>", "<guid2>"],  // GUIDs of selected elements (walls, lines, sections)
  "view": "<view_id|optional>",          // specific view/section if not a selection
  "include_partial": true               // include elements partially falling into selection
}}
```

Response:
```json
{
  "ok": true,
  "result": {
    "boundary": [[x1, y1], [x2, y2], ...],  // contour points in mm, closed or open
    "area_mm2": 12500000,                   // area of the region
    "units": "mm"
  }
}
```

#### 4.1.2. `component_grid` — placement grid calculation

The plugin passes the contour, pitch, rotation, alignment; the core returns component positions with full/partial flag.

```json
{"command": "component_grid", "params": {
  "boundary": [[x1, y1], ...],
  "component_width": 300,   // mm, component width
  "component_height": 200,  // mm, component height
  "spacing_x": 320,         // mm, centre-to-centre pitch along X
  "spacing_y": 220,         // mm, centre-to-centre pitch along Y
  "rotation_deg": 0,        // grid rotation
  "alignment": "center",    // center | start | end (per axis)
  "offset": [0, 0]          // grid offset
}}
```

Response:
```json
{
  "ok": true,
  "result": {
    "positions": [
      {"center": [x, y], "rotation": 0, "partial": false, "bounds": [[x0,y0],[x1,y1]]},
      ...
    ],
    "full_count": 145,
    "partial_count": 12
  }
}
```

#### 4.1.3. `component_place` — placing components in the model

Creates component elements (families / detail components / filled regions) at calculated positions.

```json
{"command": "component_place", "params": {
  "family": "<library_name>",  // component name from plugin library
  "positions": [{"center": [x,y], "rotation": 0, ...}, ...],
  "view": "<view_id|optional>"
}}
```

#### 4.1.4. `component_library_list` — component library scanning

Reads the library folder (per `files` permission) and returns a component list with metadata.

```json
{"command": "component_library_list", "params": {
  "folder": "<library folder path>",
  "include_preview": true
}}
```

Response:
```json
{
  "ok": true,
  "result": {
    "components": [
      {"id": "roof_tile_clay", "name": "Ceramic roof tile", "category": "roofing",
       "width_mm": 300, "height_mm": 200, "preview": "<base64 PNG or temporary file link>",
       "file": "roof_tile_clay.bimf"}
    ]
  }
}
```

### 4.2. Component icons and previews from the plugin

Extend the plugin icon system (currently host whitelist only) with the ability to:

- The plugin can provide small PNG component previews (up to 64×64 or 128×128) together with the module or read them from the library folder (per `files`).
- In the plugin panel, the `list` widget (ABI 3) or `table`/`text_panel` (ABI 2) can display these previews next to the component name.
- If previews are not supported by the host, the plugin returns the preview file name, and the host shows it as text or a standard icon.

### 4.3. Limits for large areas

Use the **Extended** profile from SPEC-078 (500M fuel, 30 s, 5000 commands) for component placement plugins. The user enables Extended in Manage > Plugins for a trusted plugin.

If the area is large, the plugin splits placement into batches, each a separate call with its own Undo step, or uses background processing (separate spec, not included here).

### 4.4. Where changes live

- `crates/core/src/commands.rs` — new commands `component_boundary`, `component_grid`, `component_place`, `component_library_list`.
- `crates/core/src/model.rs` / `crates/core/src/geometry/` — support for requesting selection/view contours.
- `crates/plugin/src/runtime.rs` — possibly limit adjustments under Extended for the placement plugin.
- `crates/plugin-sdk/src/lib.rs` — SDK update with new commands (via `execute`, no new imports needed if everything goes through commands).
- `docs/areas/plugins.md` — description of new commands and plugin capabilities.
- `translations/ui/*.po` — new UI strings.

---

## 5. Example scenario (after implementation)

The user opens a roof section, selects a roof slope contour, and runs the "Roof tile placement" plugin:

1. The plugin gets the slope contour via `component_boundary`.
2. The plugin shows tile types with previews via `component_library_list`.
3. The user selects a tile, pitch 320×220 mm, rotation 0°, center alignment.
4. The plugin calculates positions via `component_grid` (145 full + 12 partial on edges).
5. The plugin creates 157 tile elements via `component_place` in a single call (one Undo step).
6. The user can undo in one operation.

---

## 6. Acceptance criteria

1. The `component_boundary` command returns the contour of the selected area/view in mm.
2. The `component_grid` command returns component positions with full/partial flags.
3. The `component_place` command creates component elements in the model in a single transaction.
4. The `component_library_list` command reads the library folder (per `files`) and returns the component list.
5. The plugin can show a component preview in the panel (image or file name).
6. The extended limit profile (Extended) is available for the placement plugin.
7. One plugin call = one Undo step; an error rolls back the model.
8. ABI 1/2 are not broken; old plugins work as before.
9. `cargo check --workspace --tests` passes; `cargo clippy -D warnings` is clean.
10. i18n updated (`cargo i18n update`, `cargo i18n check`).

---

## 7. Risks and open questions

| Risk | Mitigation |
|---|---|
| Large area does not fit into single-call limits | Batch splitting; Extended profile; background processing — separate spec |
| Component previews increase response size | 16 MiB response limit; small previews (≤128×128), base64 or link |
| Complex boundary geometry (curves, holes) | Polygonal contours first; curves — follow-up |
| Plugin reads someone else's library | `files` permission granted by the user in Manage > Plugins |

Open questions:
1. Is a separate preview API needed, or is `component_library_list` with base64 enough?
2. Should curved boundaries be supported in the first version, or only polygons?
3. Background/batch processing — in this spec or a separate one?

---

## 8. Implementation order

1. Add commands `component_boundary`, `component_grid`, `component_place`, `component_library_list` to `crates/core/src/commands.rs` with tests.
2. Implement boundary geometry and grid calculation in the core.
3. Extend icons/previews for plugins (image file path or base64 in the response).
4. Update `crates/plugin-sdk` and `docs/areas/plugins.md`.
5. Update i18n.
6. Verify: `cargo check`, `cargo clippy`, `cargo fmt --check`.
