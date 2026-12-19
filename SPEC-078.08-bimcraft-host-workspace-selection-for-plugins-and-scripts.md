# SPEC-078.8. BIMCraft host: current workspace selection for plugins and scripts

- **Status:** task
- **Date:** 2026-12-17
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (the `BIMCraft/` copy in the plugin working folder is read-only only, must not be changed)
- **Consumer:** plugin `bimcraft-scripts` (script 08 "Components by area") and any other BIMCraft plugins
  that need to know which elements are currently selected in the workspace
- **Related documents:**
  - `ТЗ-078.7-BIMCraft-модальный-диалог-плагина-со-списком.md` — `dialog` in the function response;
  - `ТЗ-079.5-плагин-py-скрипт-расстановки-компонентов.md` — script 08;
  - `docs/areas/plugins.md` — `bimcraft.info`/`host_info`, plugin calls, `selection` fields.
- **Task type:** extension of plugin call context in the host. Binary ABI and host imports do not
  change; two optional fields are added to the `bimcraft.info` response. Kernel commands, including
  `component_boundary`, do not change — they already accept `[id | GUID, …]`.

---

## 0. Rules of work

- Work **in the real host repository** at the path above; do not change the `BIMCraft/` copy in the plugins folder.
- Code, comments, UI strings — **English**; repository documentation — Russian (this source TZ was Russian).
- **`cargo build` and tests must not be run** without a direct user request; `cargo check`, `cargo clippy` (without `--all-targets`) and `cargo fmt` are allowed.
- ABI 1–5 plugins, their responses (`panel`, `dialog`, `report`, `next`, `refresh`) and kernel commands must work as before. Manifest, `describe` and `plugin.json` do not change; no new ABI is introduced.

---

## 1. Problem and goal

Currently a plugin cannot find out which elements the user selected in the BIMCraft workspace:

- `BimApp.selection: Vec<Id>` (`crates/ui-egui/src/lib.rs`) — window state; selection is not passed to `Session`;
- plugin calls (`crates/plugin/src/lib.rs::Plugins::register`, `runtime::Call`/`HostState`, `crates/plugin/src/runtime.rs`) do not receive the selection context;
- `host_info()` (`crates/plugin/src/runtime.rs::host_info`) returns `app`, `version`, `abi`, `units`, `project`, `markdown_reports`, `plugin_dialogs`, `limits`, `now` — no selection;
- form fields with `x-bimcraft: {"kind": "selection"}` in the UI are shown as a read-only counter but are not sent in call parameters (`plugin_form.rs::resolve`: `Kind::Selection => continue`);
- kernel command `component_boundary` already accepts `selection: [id | GUID, …]`, while script 08 currently requires manually entering element ids/GUIDs into the `Area elements` field (or taking view/level).

Goal: on any plugin function call (ribbon button, Find, Settings button, panel, list row, background function, `dialog` action, any `next` batch) the plugin could get the **current workspace selection** via `host_info()`:

```json
{
  "selection": [100123, 100124],
  "selection_guids": [
    "6f5e7e2a-1d3b-4c0a-9a55-0f3e5d7c8b91",
    "a1b2c3d4-e5f6-4789-8abc-def012345678"
  ]
}
```

After that script 08 will be able to pass the current selection directly into `component_boundary` on Run press (contour from selected detail lines/floor/room/roof etc.), and other plugins — use selection for their commands without manual id/GUID entry. Script 08/plugin update for the new field is a separate step after the host (see section 5).

---

## 2. The `host_info()` protocol

### 2.1. New response fields of `bimcraft.info`

Add to the object returned by `host_info()` (`crates/plugin/src/runtime.rs::host_info`):

| Field | Type | Rule |
|---|---|---|
| `selection` | array of numbers | ids of selected elements existing in the current model, without duplicates, in selection/UI order; empty array if there is no selection or no session |
| `selection_guids` | array of strings | GUIDs of the same elements in the same order (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` strings); empty array on empty `selection` |

- Both fields are **optional ABI 5 extensions**: an old host does not return them. The plugin must treat a missing field as empty selection (`host_info().get("selection", [])`).
- The format is chosen so that the `selection` array can be passed without conversion into kernel command parameters accepting `[id | GUID, …]` (e.g. `component_boundary`): `Guid` deserializes from an integer id. For persistence across saves/project reopenings the plugin may use `selection_guids`.
- `host_info()` remains available inside any plugin function call; in `describe` (no session) and where there is no session, fields are empty arrays `[]`, not absent (if the new host responds). With no selection — also `[]`.
- `limits`, `now`, `markdown_reports`, `plugin_dialogs` and other response fields do not change.
- No new host imports or SDK functions are required: just new keys in the JSON `info`.

### 2.2. Snapshot and immutability

- Selection is a **snapshot at the moment the plugin function call starts**: `BimApp.selection` is copied into the call context at start. User changing selection after call start does not change `host_info().selection` of the already-running call.
- For `next` batches of one panel operation (`PanelJob`) the snapshot is fixed at the start of the first batch and preserved for all subsequent batches of this run: batches see the same selection even if the user re-selected elements in the workspace while the run is in progress.
- For an interactive call (button, Find, Settings, panel action, `dialog` action) the snapshot is the current `BimApp.selection` at call start.
- Only elements existing in the model at the moment of forming the `host_info` response get into `selection`/`selection_guids`; if selection references a deleted element, it is dropped from both arrays (order of remaining preserved). Duplicate ids are removed, keeping the first occurrence.
- Selection is read-only: the plugin cannot manage it via `host_info`, and kernel commands and Undo do not change it. Selection is not written to project/history/undo/`state.json`.

### 2.3. Compatibility

- Old plugins simply ignore new `info` keys.
- Old host (without fields) — new plugins check for the presence of `selection` and use fallback (for 08 — manual `Area elements` / `View` / `Level`). Sign of support — presence of the `selection` key in `host_info()`; a separate boolean flag is not required (may be omitted if desired).
- Form fields `x-bimcraft: {"kind": "selection"}` and panel `selection` widget remain as is (read-only display, not sent in `params`): the new unified way to get selection for all plugins is via `host_info()`, without conflict with plugins that have their own `selection` parameter. Explicit `selection` parameters of plugin commands (`component_boundary` etc.) do not change.

---

## 3. Changes to BIMCraft host

### 3.1. `bimcraft-core`: `Session`

- In `crates/core/src/engine.rs` in `pub struct Session` add field:
  ```rust
  /// The front end's current selection, a snapshot the plugin calls read through `host_info`:
  /// element ids; empty without a front end selection. Not stored, not undoable, not used by commands.
  pub selection: Vec<crate::ids::Id>,
  ```
  initialization — `Vec::new()` in `Session::new()` (and in `Default`).
- Field is not serialized, not saved to project, does not participate in `reset`/undo/redo; `Session` in CLI/MCP/tests has empty selection by default.

### 3.2. `ui-egui`: passing selection from the window

- `BimApp::exec` (`crates/ui-egui/src/lib.rs`): before calling an external plugin command (id `plugin:*`) write snapshot `self.selection.clone()` into `self.session.selection` (for regular kernel commands the field can be left alone or also kept current — command behavior does not depend on it). This covers ribbon/Find buttons, function forms (`finish_plugin_function`), Settings buttons, synchronous panel `run_panel_function`, `dialog` actions without origin panel.
- Background panel calls (`crates/ui-egui/src/plugin_panels.rs`):
  - add field `selection: Vec<Id>` to `PanelJob`; `start_panel_call` passes snapshot `self.selection.clone()` into `PanelJob::start` at operation start;
  - `spawn_job` receives snapshot and sets `session.selection = selection` in the created session before `session.execute`;
  - `PanelJob::next` copies the saved `selection` snapshot (does not take new selection from UI) so all batches of one operation see the same selection;
  - `run_panel_row` (including `dialog` action with origin panel) and `run_panel_action` go through `start_panel_call` and receive current selection at press time; `run_panel_function` (on_open/Refresh) — synchronously, via `self.run`/`exec`.
- On project change/create/model unload `BimApp.selection` is already cleared by the frontend; separate storage of `Session.selection` between commands is not required since the snapshot is updated before every plugin call.
- CoWork/guest calls: if a plugin command runs on a guest window via `BimApp::exec`, the snapshot is taken from that window's `self.selection`; without UI (CLI/MCP) — empty. Behavior of existing commands does not change.

### 3.3. `bimcraft-plugin`: `Call`, `HostState`, `host_info`

- In `crates/plugin/src/runtime.rs`:
  - add `pub selection: Vec<bimcraft_core::model::Id>` (or `ids::Id`) to `pub struct Call<'a>`;
  - in `Runtime::invoke` (convenience wrapper) pass empty `selection: Vec::new()`;
  - add `selection: Vec<Id>` to `struct HostState`; in `invoke_call` move the field from `Call` into `HostState` when creating state;
  - in `host_info` form:
    ```rust
    let (selection, selection_guids) = match &state.session {
        Some(session) => {
            let ids: Vec<u64> = state.selection.iter().copied()
                .filter(|id| session.model.elements.get(*id).is_some())
                .collect();
            let guids: Vec<String> = ids.iter()
                .filter_map(|id| session.model.elements.guid(*id))
                .map(|g| g.to_string())
                .collect();
            (ids, guids)
        }
        None => (Vec::new(), Vec::new()),
    };
    json!({
        // ... previous fields ...
        "selection": selection,
        "selection_guids": selection_guids,
    })
    ```
    (order and duplicates — as in `state.selection`, no duplicate ids; missing element is dropped from both arrays).
- In `crates/plugin/src/lib.rs::Plugins::register`: in the plugin command closure before `rt.invoke_call(...)` take `let selection = session.selection.clone();` and put it into `runtime::Call { selection, ... }`. Other `Call` fields do not change.
- `host_size`/limits: `host_info` response is still limited to `MAX_REPLY` (16 MiB); with a very large selection the plugin itself decides whether to call `host_info` again — no separate selection limit is introduced.

### 3.4. Documentation and SDK

- `docs/areas/plugins.md`: in the `bimcraft.info`/`host_info` section describe `selection` and `selection_guids`, format, per-call snapshot and snapshot preservation between `next` batches, absence of fields on old host and fallback; add example:
  - script: `sel = host_info().get("selection", [])` → `command("component_boundary", {"selection": sel})`;
  - Rust plugin: `host_info()?.get("selection")`.
  Explain that `x-bimcraft selection`/`selection` widget is still just display, and selection for the plugin is provided by `host_info()`.
- `crates/plugin-sdk/src/lib.rs`: in `host_info` doc comment list new keys `selection` and `selection_guids` (no new SDK functions).
- Comments in `engine.rs`, `plugin_panels.rs`, `runtime.rs` — English.

---

## 4. Verification scenarios and readiness criteria

1. Select floor/room/several detail lines/a closed detail line in the workspace; call any plugin function (ribbon button, panel row, `dialog` action) — `host_info()` returns `selection` with ids of these elements and `selection_guids` with their GUIDs in the same order; empty selection — `[]`/`[]`.
2. Select a set, launch a list-row script line; during a background batch change selection in the workspace — subsequent `next` batches of this run keep seeing the same selection snapshot; a separate new call after completion sees the new selection.
3. `dialog` action with origin panel and without it receives current window's selection at press time; action from a background panel call goes by the same snapshot as the panel job.
4. Old plugin not reading `selection` works unchanged; plugin on old host without `selection`/`selection_guids` fields does not crash on their absence and uses fallback.
5. In `describe` (no session) and in CLI/MCP without UI selection `selection`/`selection_guids` — empty arrays; `host_info` response remains valid JSON within `MAX_REPLY`.
6. Kernel commands, undo/redo, project save, `state.json`, panel `panel`/`dialog` responses do not change; selection does not get into project or history.
7. Script 08 after separate adaptation (section 5) with empty `Area elements` takes `host_info().get("selection", [])` and passes it to `component_boundary`, getting contour from selected lines/floor/room; with empty selection the old fallback works (`View`/Level/manual ids).
8. `docs/areas/plugins.md` and SDK doc comment describe new fields; `cargo check`/`cargo clippy` (without `--all-targets`) pass. Tests are not run without direct user request.

---

## 5. Plugin `bimcraft-scripts` / script 08 after host (out of host scope)

- Script 08 in `python-bimcraft-scripts/08_components_by_area.py`:
  - with empty `Area elements` field (and if needed, new flag "use current selection") read `selection = host_info().get("selection", [])`; if the list is non-empty — pass `{"selection": selection, "include_partial": True}` to `component_boundary` (contour from selected detail lines/room separator/floor/room/roof etc.);
  - if `selection` is empty or old `area` field is filled manually — keep previous behavior (`area` → `selection`, otherwise `view`/level);
  - in the report show that the area was taken from current selection (number of elements/contour area).
- Plugin `bimcraft-plugin-vm-python`: no new functions/fields needed for this except script documentation update; plugin can already read `host_info()` from VM.
- Permissions/security: `host_info()` is available without additional permissions; `selection` — read-only; old host without fields gives `[]`, fallback preserved.

---

## 6. Order of work

1. `crates/core/src/engine.rs`: `Session.selection` field (UI selection snapshot, default empty).
2. `crates/ui-egui/src/lib.rs`: setting snapshot in `BimApp::exec` for plugin calls; `crates/ui-egui/src/plugin_panels.rs`: snapshot in `PanelJob`/`start_panel_call`/`spawn_job`/`next`.
3. `crates/plugin/src/runtime.rs`: `Call.selection`, `HostState.selection`, fields `selection` and `selection_guids` in `host_info`; `crates/plugin/src/lib.rs::Plugins::register` — passing snapshot.
4. Documentation `docs/areas/plugins.md` and `crates/plugin-sdk/src/lib.rs`; comments.
5. Verification of section 4 scenarios; `cargo check`/`cargo clippy`/`cargo fmt` (without build/tests without request).
6. Separately — adaptation of script 08 for `host_info().selection` (section 5).

---

## 7. Risks and limitations

- `host_info()` is called by plugins and inside `describe`; need to correctly return `[]` without session and not break existing `host_info` calls (including tests/old plugins).
- Very large selection (selecting everything in a large project) increases `host_info` JSON size up to `MAX_REPLY`; fields must be formed without panic based on existing elements, and plugins must not abuse repeated `host_info` calls at every step.
- `PanelJob` snapshot must survive all `next` batches and not be replaced by current window `self.selection` at start of next batch; otherwise batches will see different selection.
- `Session.selection` must not get into save/undo/CoWork serialization and affect kernel commands: this is only a plugin-readable call context.
- Old host does not return the field: script 08 must check key presence and keep fallback; without this check on old host it will get empty selection/error.
- `selection` contains ids (they may change on re-import/save of project); for long-term storage plugins use `selection_guids`.
