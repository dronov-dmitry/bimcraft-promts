# SPEC-078.7: BIMCraft host — modal plugin dialog with list and row selection

- **Status:** task
- **Date:** 2026-12-17
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (the `BIMCraft/` copy in the plugins folder is read-only only, must not be modified)
- **Consumer:** plugin `bimcraft-scripts` (script 08 "Components by area") and other plugins
  that need to select a single row/element in a modal window
- **Related documents:**
  - `docs/areas/plugins.md` — current plugin ABI, `panel`/`report` answers, lists and rows;
  - `TZ-079.5-plugin-py-script-component-placement.md` — script 08 of the plugin;
  - `TZ-079.1-plugin-one-budget-and-progress.md` — budget, `@progress`, `next` batches;
  - `TZ-078.3-BIMCraft-ABI-4-describe-minimal-manifest.md` — `describe` and plugin manifest.
- **Task type:** extension of the plugin function UI answer in the host. Binary ABI and host imports
  are not changed; a new optional `dialog` key is added to the JSON function answer and a
  capability flag in `host_info()`.

---

## 0. Working rules

- Work **in the real host repository** at the path above; do not modify the `BIMCraft/` copy in
  the plugins folder.
- Code, comments, UI strings — **English**; repository documentation — Russian (this TZ is in
  Russian).
- **`cargo build` and tests must not be run** without a direct user request; `cargo check`,
  `cargo clippy` (without `--all-targets`) and `cargo fmt` are allowed.
- Plugins ABI 1–5 and their existing answers (`report`, `panel`, `next`, `refresh`) must keep
  working as before. The manifest, `describe`, binary imports and `plugin.json` are not changed.
- New functionality must not break an old host: a new plugin detects support via
  `host_info().plugin_dialogs`, and an old host simply ignores an unknown `dialog` key in the
  function answer (or the plugin is not sent there until it sees the flag).

---

## 1. Goal

Give a plugin function the ability, instead of (or together with) `panel`/`report`, to return a
**modal dialog window** with a title, message, optional search, and a list of rows where each row
may have:

- `preview` (PNG in `data:image/png;base64,…`, as with panel list rows) or an icon;
- `title`, `subtitle`, `badge`;
- optional form fields (`fields`, the same schema subset as panel list rows);
- action buttons (`actions`, as with panel list rows).

The user sees the window over the workspace, can filter rows with a local search, and press an
action. The action closes the dialog and calls the function of the same plugin with parameter
`row` (id of the selected row) and row field values. The result of this call is processed by the
usual plugin rules: `report` opens a report window, a new `dialog` replaces/opens a dialog,
`panel` updates the source panel, `next` continues batches, an error rolls back the transaction.

Target scenario for plugin `bimcraft-scripts`, script 08:

1. The user fills in row 08 fields (library folder `.bimf`, step, rotation, alignment, offsets,
   area, view, level, type) and presses **Run**.
2. The plugin returns `dialog` with a list of components from the specified folder (preview, name,
   size, file).
3. The user presses **Place** for the desired component (or **Back** on the back row).
4. The host closes the dialog and calls `pick_component` (the function of the same plugin) with
   `row` = component id; the plugin runs 08 with saved settings and returns a placement report in a
   single Undo step.

Until in-panel selection is implemented (the current workaround), this scenario works via the
panel list; after the host implementation, the plugin can show the selection in a separate modal
window.

---

## 2. Current state

- A plugin function answer is an arbitrary JSON object. The host processes `report` in
  `crates/ui-egui/src/plugins.rs` (`finish_plugin_function`, `plugin_report_window`), and
  `panel`, `next`, `refresh` and background call progress (`poll_plugin_job`, `show_panel_call`,
  `run_panel_row`) in `crates/ui-egui/src/plugin_panels.rs`.
- The report window (`PluginReport`, `Modal` with `UiId("plugin-report")`) shows only Markdown/
  text; it has no buttons returning a selection to the plugin.
- Panel list rows are described in `crates/plugin/src/answer.rs`:
  `PanelAnswer::from_json` → `list_from` → `row_from` → `action_from`.
  Limits: `MAX_LIST_ROWS = 2000`, `MAX_ROW_FIELDS = 32`, `MAX_ROW_ACTIONS = 4`,
  `MAX_ROW_TITLE = 200`, `MAX_ROW_SUBTITLE = 400`, `MAX_ROW_BADGE = 64`,
  `MAX_ROW_PREVIEW = 128 KiB`, `MAX_TEXT_128 = 128`.
  Row: `id` (1–64 characters), `title`, `subtitle`, `icon`, `badge`, `preview`, `fields`,
  `actions` (`label`, `function`, optional `icon`).
- Panel list row rendering — `list_ui` in `crates/ui-egui/src/plugin_panels.rs`: preview
  (`list_preview_texture`, PNG up to 128×128, cache in `egui` temp data), icon from the host icon
  set, title/subtitle/badge, form fields (`PluginForm`), the first action button in the row, the
  rest in the expansion.
- `host_info()` in `crates/plugin/src/runtime.rs` returns `app`, `version`, `abi`, `units`,
  `project`, `markdown_reports`, `limits`, `now`. No dialog support flag yet.
- Plugin `bimcraft-scripts` (script 08) currently uses a workaround: when the `component` field is
  empty, it saves the form parameters to ABI 5 storage and returns `panel.list.rows` with a list of
  components in the Scripts panel; row selection calls `pick_component`. This path must remain
  working on old hosts until the plugin is updated for `dialog`.

---

## 3. Protocol: `dialog` key in the plugin function answer

### 3.1. General answer form

An optional top-level key `dialog` is added to the existing answer keys (`report`, `panel`,
`next`, `refresh`). Value — `null` (equivalent to absence) or an object:

```json
{
  "dialog": {
    "title": "Choose component",
    "message": "Library: /path/to/08_components_by_area",
    "search": true,
    "empty": "No components in the library folder",
    "rows": [
      {
        "id": "roof_tile_clay",
        "title": "Roof Tile Clay",
        "subtitle": "300 x 200 mm | generic | roof_tile_clay.bimf",
        "icon": "script",
        "badge": null,
        "preview": "data:image/png;base64,iVBORw0KGgo...",
        "fields": [],
        "actions": [
          {"label": "Place", "function": "pick_component"}
        ]
      },
      {
        "id": "__back__",
        "title": "Back to scripts",
        "subtitle": "Cancel choosing a component",
        "icon": "refresh",
        "fields": [],
        "actions": [
          {"label": "Back", "function": "cancel_picker"}
        ]
      }
    ]
  }
}
```

`dialog` object keys:

| Key | Required | Type | Rules |
|---|---|---|---|
| `title` | yes | string | 1–200 characters; modal window title (plugin data, not translated) |
| `message` | no | string | up to 4096 characters; muted line under the title |
| `search` | no | boolean | default `true`; show local search field over rows |
| `empty` | no | string | up to 400 characters; text for empty list / zero filter; default localized "No items" |
| `rows` | yes | array | 0–`MAX_LIST_ROWS` (2000) rows; each row — the same object as a panel list row (`id`, `title`, `subtitle`, `icon`, `badge`, `preview`, `fields`, `actions`) |

Additional rules:

- Unknown key in the `dialog` object or in a row/action — answer parse error (as with
  `PanelAnswer`). On error the dialog **is not opened**, one line with the reason is written to
  the plugin log; other answer parts (`report`, `panel`) are processed as before, the function
  call itself is not considered failed.
- Row `id`s are unique within one dialog (otherwise a dialog parse error). `id` — 1–64 characters,
  as with panel list rows.
- `preview`: if set, a string no longer than 128 KiB; if it starts with `data:image/png;base64,`
  — PNG up to 128×128, decoded and cached the same way as panel list previews; otherwise — a short
  filename drawn as text next to the icon (as in `list_ui`). Broken/too large preview does not
  break the dialog: the row is drawn with an icon but no image (or the row is rejected by the
  shared `row_from` rules — one rule with the panel).
- `icon` — from the host icon set (`ICONS` / `icons::Icon::from_plugin_name`); an unknown icon is
  replaced with the default icon and one line is written to the plugin log, as with panel rows.
- `fields` — array of field schemas (0–32) of the same subset as panel rows; empty/absent — the
  row form is not shown. Field values live in the dialog state; when a row action is pressed they
  are cast to types and passed in the call parameters together with `row` (see 3.3).
- `actions` — array of actions (0–4): `{label, function, icon?}`. `label` — 1–128 characters,
  `function` — 1–64 characters, name of a function **of this same plugin**, declared in its
  manifest/`describe`. Actions with an unknown function or a foreign plugin are dropped with one
  line in the plugin log, remaining row actions stay. If a row has no actions left, it is drawn
  without buttons (the dialog can be closed with X/Esc).
- If `dialog` and `report`/`panel` arrive in one answer, all parts are processed: `report` —
  report window, `panel` — panel, `dialog` — modal window. The plugin usually sends one part; the
  host is not required to suppress one with the other.
- The answer can arrive from any plugin function call path:
  1. ribbon button / Find / Settings button (`finish_plugin_function`);
  2. background panel function (`poll_plugin_job`, including list row `run_panel_row`);
  3. synchronous panel call (`run_panel_function` / `show_panel_call`, e.g. `on_open`/Refresh);
  4. a dialog action that itself returned a new `dialog` (dialog chain).

### 3.2. Capability flag in `host_info()`

Add a field to JSON `bimcraft.info` (`crates/plugin/src/runtime.rs::host_info`):

```json
"plugin_dialogs": true
```

The extension is optional: an old ABI 5 host returns JSON without this field, and a new plugin must
treat absence/`false` as no support and use the old path (list in panel). New host with an old
plugin works as before: the old plugin does not ask about the flag and keeps returning
`panel.list.rows`. `ABI` (number) is not raised; the field is documented in
`docs/areas/plugins.md` next to `host_info`.

### 3.3. Dialog row action invocation

- Pressing an action button with valid row fields:
  1. closes the modal window (if `resolve_values` of fields returned an error — the window stays
     open, the row expands, the error is shown under the fields, as in `list_ui`; the call does not
     go out);
  2. calls function `plugin:<plugin id>:<function>` with parameters
     `{"row": "<row id>", ...row field values}` (for empty `fields` — only `row`);
  3. executes it by the usual plugin rules: one transaction / one Undo step, error rolls back the
     model and history, the answer is processed for `report`/`dialog`/`panel`/`next`/`refresh`.
- If the dialog was opened from a panel call (including background `run_script` from a list row),
  the host remembers the source panel in the dialog state and runs the action via the same path as
  a panel list row action (`run_panel_row`-like background call): with an Undo step, `@progress`,
  Cancel, `next` continuation, and source panel update after the answer. This matters for script 08,
  which places thousands of components and prints `@progress`.
- If the dialog is opened from a function outside the panel (ribbon, Find, Settings button), the
  action is called via the regular plugin function path (`finish_plugin_function`); the answer is
  parsed by the same rules, including the ability to return a new `dialog` or `report`.
- The action function must belong to the same plugin as the dialog. A plugin unloaded or disabled
  while the dialog is open closes the dialog without a call (with one line in the plugin log).
- Closing the dialog with X, Esc or via `Modal::should_close()` — without calling the plugin and
  without changing the model.

### 3.4. Modal window rendering

- The window is drawn via the existing `crate::popup::Modal` (as `plugin_report_window`), centered,
  width 640–720 points, height limit (e.g. 70% of the window or `popup_room`), content — vertical
  `ScrollArea`; header `title`, under it `message` muted, then (if `search: true` and more than
  one row) a search field with placeholder "Search" and local filtering without calling the plugin
  by `title`/`subtitle` case-insensitively. Filter and Esc work like the panel list: Esc with a
  non-empty search clears it, otherwise closes the window.
- A row is drawn by the same rules as `list_ui`:
  - left — `preview` (24×24 PNG texture from `list_preview_texture`, otherwise icon; for text
    `preview` — short name next to the icon);
  - `title` bold, `subtitle` and `badge` small muted;
  - first action button — right in the row (with optional icon if set); other actions and the form
    fields — in the row expansion (if there are `fields` or more than one action);
  - row expansion — on title click; field error is shown under the form;
  - divider between rows; with an empty visible list — `empty` or localized "No items".
- Window footer: **Close** button (as in report); X and Esc close the window. While an action call
  is running, dialog buttons are unavailable / window closed: the dialog closes at the moment the
  action is pressed, further progress and Cancel go through the existing call mechanism (panel /
  `run_panel_row`).
- A `dialog` answer error (invalid JSON, exceeded limits, unknown key) is written as one line to
  the plugin log (`self.plugins.note(..., Level::Warning, ...)`) and does not open the window;
  other answer keys are not affected.
- The dialog closes on plugin unload/disable; on new/open project creation — the same as the
  report window (`plugin_report`), so it does not hold a selection from another document.
- One active dialog per application: a new `dialog` answer replaces the previous one (the old
  window closes). Row data and text — untrusted JSON, like `PanelAnswer`; no new host imports,
  network, or file operations appear in connection with the dialog.

---

## 4. Where to change the host

### 4.1. `crates/plugin/src/answer.rs`

- Add a public type `DialogAnswer` (on the model of `PanelAnswer`) and parsing
  `DialogAnswer::from_json(v: &Value) -> Result<DialogAnswer, String>`:
  - fields `title: String`, `message: String`, `search: bool`, `empty: String`, `rows: Vec<ListRow>`;
  - rows parsed with existing `row_from` (reuse it and the limits, do not duplicate checks); check
    row `id` uniqueness within the dialog;
  - constants/rules `title` (1–200), `message` (≤ 4096), `empty` (≤ 400), `search` (bool),
    missing `search` → `true`, `empty` → `""`.
- Add unit tests for parsing in the style of existing `answer.rs` tests (run — by project rules,
  only on user request).

### 4.2. `crates/plugin/src/runtime.rs`

- In `host_info` add `"plugin_dialogs": true` (JSON field next to `markdown_reports`).
- Imports/ABI not changed; `describe` behavior untouched.

### 4.3. `crates/ui-egui/src/plugins.rs` and `BimApp` state

- Describe `pub(crate) struct PluginDialog` (on the model of `PluginReport`): `plugin: String`,
  `title: String`, `message: String`, `empty: String`, `search: bool`, `search_text: String`,
  `rows: Vec<ListRow>`, `forms: BTreeMap<String, PluginForm>` (for rows with `fields`),
  `open_rows: BTreeSet<String>`, `origin_panel: Option<String>`,
  `running`/error if needed. `serial` for scroll reset — on the model of `PluginReport`.
- Field `pub(crate) plugin_dialog: Option<plugins::PluginDialog>` in `BimApp`
  (`crates/ui-egui/src/lib.rs`, next to `plugin_report`, initialization `None`; reset together
  with the report on project change).
- Call `self.plugin_dialog_window(ctx)` in `crates/ui-egui/src/lib.rs` next to
  `self.plugin_report_window(ctx)` (around line 8704), drawing after/before the report so that
  the modal window is over the workspace; `PluginDialog` drawing method on the model of
  `plugin_report_window` with `Modal::new(UiId::new("plugin-dialog"), ...)`.
- Add a common plugin answer parse/show helper, e.g.
  `handle_plugin_answer(&mut self, plugin_id: &str, fallback_label: &str, answer: &Value, origin_panel: Option<&str>)`,
  which parses `report`, `dialog`, `panel` (if there is origin), `next`/`refresh` — so that
  `dialog` handling is not spread over three places. `dialog` parsing is done **before/after**
  other parts in one place; a `dialog` error is only logged via `plugins.note`.
- On a row action press: close the current dialog, run the function call (panel path if
  `origin_panel` exists, otherwise the regular function path); on valid form fields, a parse error
  remains in the dialog. After the action answer, a new `dialog` opens a new window, `report` —
  a report window.

### 4.4. `crates/ui-egui/src/plugin_panels.rs`

- In `poll_plugin_job` (processing `value` after `show_panel_call`/`report`) and in
  `show_panel_call` (for synchronous panel calls) pass the answer to the common helper with
  `origin_panel = Some(&name)`; if `dialog` is present, show the modal window without breaking the
  current `panel`, `report`, `next`, `refresh` and progress logic.
- When running an action from a dialog with `origin_panel`, use the existing panel row /
  background call mechanism: action parameters (`row` + row fields) go to the plugin function;
  results (report, new dialog, panel, progress) are processed by the usual paths. If the panel is
  closed, the action still runs (like a row call without a visible panel) — progress / answer must
  not be lost.
- Dialog rows/previews/forms may reuse common `list_ui`/`list_preview_texture` helpers (extract
  shared row/preview drawing into a function so the modal list and panel list draw previews the
  same way); do not break the existing Scripts list display.

### 4.5. Documentation and SDK

- `docs/areas/plugins.md`: describe the `dialog` key in the function answer (schema, limits,
  action invocation, closing, `origin` panel), the `host_info().plugin_dialogs` flag, and the rule
  "old host without the flag — plugin uses the panel". Add an example with `dialog` and a
  components list.
- `crates/plugin-sdk/src/lib.rs`: in doc comments for ABI 5/`host_info` mention the new field
  (on the model of `markdown_reports`); no new imports/SDK methods required.
- `crates/plugin/src/answer.rs` / `ui-egui` — comments in English.

---

## 5. Plugin 08 and compatibility (after the host)

Changes to plugin `bimcraft-plugin-vm-python` are out of scope for this TZ and are done separately
after `plugin_dialogs: true` appears in the host. Expected behavior:

- when `host_info().plugin_dialogs == true`, `run_script` for 08 with an empty component selection
  returns `dialog` with component rows (previews from `component_library_list` with
  `include_preview: true`, **Place** button → function `pick_component`, **Back** row →
  `cancel_picker`) instead of panel rows; form parameters are still saved in ABI 5 storage until
  selection;
- on an old host without the flag, the plugin keeps showing the list in the Scripts panel, as now;
- `pick_component` on receiving `{"row":"<id>"}` runs 08 with saved parameters and component
  `component = <id>`; `cancel_picker` clears saved parameters;
- old plugins unaware of `dialog` on a new host work through `panel` without changes.

For host testing, the current plugin 08 can be used as is (its panel list must keep working) and/or
a separate test plugin returning `dialog`.

---

## 6. Test scenarios

1. **Dialog opening.** A plugin function returns `dialog` with `title`, `message`, `rows` (several
   rows with `preview`, `subtitle`, `badge`, actions) — a modal window opens over the window; rows
   are visible, previews are drawn, scrolling works; closing with X/Esc/Close closes the window,
   model and Undo are unchanged.
2. **Row selection.** Pressing a row action closes the dialog and calls the function of the same
   plugin with `{"row":"<id>"}` (and `fields` values if the row form was filled); the function
   receives parameters; its `report` opens a report window; model change — one Undo step; error
   rolls back the model.
3. **Search.** With `search: true`, typing in the filter field filters rows by `title`/`subtitle`
   without calling the plugin; Esc with a non-empty search clears the search, then closes the
   window; with `search: false` there is no field.
4. **Chain and panel.** Dialog opened from a background panel call (list row): the action runs via
   the panel path, shows `@progress` progress, supports Cancel and `next`, updates the source panel
   after the answer; the action answer may return a new `dialog` or `report`.
5. **Validation.** A broken `dialog` (not an object, no `title`, unknown key, over limits,
   duplicate `id`s, `preview` > 128 KiB, foreign function in `actions`) does not break the call:
   the reason is written to the plugin log, the dialog is not opened, `report`/`panel` of the same
   answer are processed as before; an unknown icon does not break the row.
6. **Compatibility.** `host_info()` contains `"plugin_dialogs": true`; an old plugin without
   `dialog` on a new host works as before; a new plugin without the flag in `host_info()` uses the
   panel; `describe`, `panel`, `report`, `next`, `refresh` and progress are unchanged.
7. **Script 08.** With a folder with `.bimf` (e.g. `08_components_by_area`), Run 08 opens a modal
   components list with previews; **Place** starts placement with saved parameters (components in
   place, one Undo step, report with count); **Back** closes the selection without changes; an
   empty/unavailable folder gives a clear error in the dialog/log.
8. **Plugin unloaded.** If a plugin is disabled/unloaded with the dialog open, the window closes
   without calling the function; on new/open project the window does not hold a selection from the
   old document.

---

## 7. Readiness criteria

1. `crates/plugin/src/answer.rs` parses `dialog` per the schema from section 3, reusing `ListRow`
   rows and their limits; unknown keys/types/limits are rejected with a clear error; parsing unit
   tests are added.
2. `host_info()` returns `"plugin_dialogs": true`; ABI, imports and manifest are unchanged.
3. A plugin function (from ribbon/Find/settings, from panel, from background `run_script` and from
   a dialog action) can answer `dialog`; the host opens a modal window via `popup::Modal` with all
   elements from section 3.4 (title, message, search, rows, previews, icons, badges, fields,
   actions, empty text).
4. Pressing an action closes the window and calls the function of the same plugin with `row` and
   field values; on field error the window stays with the error; on plugin unload the window closes.
5. Running an action from the background panel path preserves background progress/Cancel/`next`/
   panel update and Undo semantics; the regular function path also supports `report`/`dialog`
   answers.
6. `dialog` parse errors are logged and do not break other answer keys; old `panel`/`report`/`next`
   answers and old plugins work without regressions.
7. `docs/areas/plugins.md` (and SDK doc comments) describe `dialog` and `plugin_dialogs`; the
   documentation has an example and the old-host compatibility rule.
8. The script 08 scenario from section 6.7 passes on the built host (build and run — by user
   command); `cargo check`/`cargo clippy` (without `--all-targets`) pass. Tests are not run without
   a direct user request.

---

## 8. Work order

1. `crates/plugin/src/answer.rs`: `DialogAnswer` and row parsing via `row_from`; parsing tests.
2. `crates/plugin/src/runtime.rs`: `plugin_dialogs` flag in `host_info`.
3. `crates/ui-egui`: `PluginDialog` state, modal window drawing (shared helpers with `list_ui`),
   answer parsing in the common helper, invocation from `plugins.rs`/`plugin_panels.rs`/`lib.rs`,
   action routing through the source panel or regular function call.
4. Documentation `docs/areas/plugins.md` and SDK; `dialog` example.
5. Section 6 scenario checks; `cargo check`/`cargo clippy`/`cargo fmt` (without tests and build
   without request).
6. Separately after the host — adaptation of plugin `bimcraft-scripts`/08 to `dialog` when
   `plugin_dialogs` is present, keeping the panel fallback.

---

## 9. Risks and limitations

- The dialog is untrusted plugin input: parsing and limits must be strict, like `PanelAnswer`;
  unknown keys and overflows must not panic or break the window.
- The Scripts panel list and the current plugin 08 workaround must not break: it remains the
  fallback for old hosts; the new `dialog` does not replace `panel` forcibly.
- A dialog action is a separate call/transaction: it is important not to mix it with the original
  call transaction, otherwise Undo and rollback on error will be wrong; the source panel path must
  preserve one Undo step per action.
- Preview images are cached in `egui` temp data; they must not be decoded every frame
  (use the existing `list_preview_texture`/cache).
- The modal window must not block the panel background worker and Cancel: closing by action happens
  before/together with starting the call, progress and cancel go through the existing mechanism.
- An old host does not know `dialog`: the plugin must check `host_info().plugin_dialogs` and without
  it show the list in the panel; otherwise the selection disappears on an old host.
- Host tests and build within the agent task are not run without a direct user request;
  correctness is confirmed by code, `cargo check`/`cargo clippy` and user verification.
