# SPEC-078: Plugins — execution limits and ABI 3 panels (search, lists, icons, settings)

- **Status:** implemented in the host; PR [#802](https://github.com/IPedrax/BIMCraft/pull/802)
- **Date:** 2026-12-10
- **Project:** BIMCraft (Rust, `crates/plugin`, `crates/plugin-sdk`, `crates/ui-egui`), working copy `BIMCraft-078`
- **Branch:** `dronov-dmitry:tz-078-plugin-limits-abi3` → `IPedrax/BIMCraft:main`
- **Related documents:** `docs/areas/plugins.md`, `SPEC-004.1-wasm-plugins.md`, `SPEC-019-panel-visibility-presets.md`, `SPEC-020-plugin-panels.md`, `SPEC-005-vm-python.md`
- **Consumer:** the `bimcraft-scripts` plugin (`bimcraft-plugin-vm-python`), a separate repository
- **Task type:** host-side execution policy + ABI 3 and its window. The model, commands, the `.bimc` file, `settings.json` and the layout do not change.

> **Summary.** The host side is complete: two execution-limit profiles, ABI 3 with host-side search and
> lists, icons from the host's set, a Settings window with the debug-scripts folder, and guest reads of
> that folder. ABI 1/2 keep working unchanged. The `bimcraft-scripts` 0.8.0 plugin (stage H) lives in a
> separate repository and is not part of this PR; the host is ready for it.

## 0. Working rules

1. Communication is in Russian; code, comments and messages are in English. Interface strings go through
   `msg!`/`t()`; the i18n catalogs were updated (`cargo i18n update`, then `cargo i18n check`).
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** in this task without a direct request.
   `cargo check`, `cargo build`, `cargo clippy` (without `--all-targets`) and `cargo fmt --check` are allowed.
3. Commits are atomic: limit profiles, runtime, the ABI 3 panel model, search/lists, icons, settings and
   the file API, and the plugin are separate concerns. Every commit builds; ABI 1/2 keep working.
4. ABI 1 and 2 are not broken: old manifests read as before; `search`, `list`, `icon` and `settings`
   exist only with `abi: 3`. An ABI 3 plugin is refused by an old host with a clear message.
5. The sandbox is not widened: the guest still has no network, clock, randomness or arbitrary files.
   Only the chosen scripts folder and the limit profile are added, by consent.
6. No new dependencies; `unsafe` stays only in `crates/plugin-sdk`; panics are forbidden by the lints.
7. Widget values and settings are the user's data; they are not written to the log.

## 1. State before the implementation

This is the starting point of the task; the section is kept so the decisions make sense without the PR history.

### 1.1. Limits of one call

`crates/plugin/src/runtime.rs`:

| Limit | Constant | Value |
|---|---|---|
| wasmi fuel | `FUEL` | `20_000_000` |
| Wall clock | `WALL` | `Duration::from_secs(5)` |
| Model commands | `MAX_COMMANDS` | `1_000` |
| Guest memory | `MEMORY` | `64 MiB` |
| Plugin reply | `MAX_REPLY` | `16 MiB` |
| Log line | `MAX_LOG` | `4096` characters |

Fuel was set with `store.set_fuel(FUEL)`; the wall clock was checked after the call and before every host
command, so a long call was interrupted between commands.

### 1.2. Why a long `.py` never reached its commands

`bimcraft-scripts` keeps the compiler (`ruff_python_parser` plus a bytecode generator) and the VM **inside
wasm**. A `run_*` function compiles the source first and only then executes it; fuel is spent on the whole
call: parsing, subset checks, code generation, execution and commands. Observed:

- a "walls on grid lines" script of about 70 lines failed with `all fuel consumed by WebAssembly; it
  stopped at elements {"category":"grid"}`;
- a short script of 5 `wall` and 6 `column` commands passed in the same project.

The model and the commands were not the limit; the cost of compiling inside the guest was.

### 1.3. The plugin VM's own limits

`bimcraft-plugin-vm-python/crates/vm/src/lib.rs`, `Config`: `steps = 2_000_000`, `depth = 200`,
`memory_bytes = 32 MiB`, `commands = 1000`, `files = false`. Even with high host fuel, a long script could
be stopped by the VM's `steps`/`commands`; the plugin has to agree them with the profile.

### 1.4. ABI 2 panels

`crates/plugin/src/manifest.rs`: `ABI = 2`, `SUPPORTED = [1, 2]`, `Function`, `Panel`, `Widget`
(14 types). `crates/ui-egui/src/plugin_panels.rs` drew the host widgets; the answer was `PanelAnswer`
(`values`, `text`, `table`, `badge`, `error`). An answer could not:

- hide or show a group or a row;
- add a cross to a search field or catch Escape;
- create a list row, a form under it and an action button;
- open a settings window of its own.

So the plugin's search was a field plus a **Find** button plus a separate report window; the list was
made of static groups; that was the ABI 2 maximum.

### 1.5. Icons and the ribbon

`Function`/`Panel` had no `icon` field. The plugin's ribbon buttons were drawn by `plugin_button` without
an icon; the plugin's tab/rail and the palette title used `Icon::Code`. `Icon` is a fixed enum in
`crates/ui-egui/src/icons.rs`. Arbitrary SVG/PNG from a plugin was unsupported.

### 1.6. Settings, files and debug

`StateFile` (`crates/plugin/src/lib.rs`) kept `disabled`, `permissions`, `update`, `updates` and
`settings` (update settings). There were no plugin settings. Manage > Plugins had permissions and updates,
but no "scripts folder / debug" window. The guest had no file functions; the `files` permission opened
only individual host commands with a path, not folder reads. The plugin could not read the
`python-bimcraft-scripts` folder, so "debugging without a rebuild" was impossible.

### 1.7. The consumer

`bimcraft-scripts` 0.7.x: three ribbon buttons (`report`, `run`, `check`), a `Scripts` panel (static
groups, Find report), 7 scripts; 04/05 temporarily in Rust because of fuel; self-update through
`latest.json`. The user wanted: a filtering search, one Settings button with a gear, a debug-scripts
folder, scripts 04/05 back in `.py`, and edits without a rebuild.

## 2. Goals

1. **Limits:** let a trusted plugin run long scripts and command batches; Standard by default; Extended
   is a deliberate choice for one plugin; stored in `state.json`; reported to the guest through `info`;
   CLI/MCP without a window.
2. **Search:** a search field that **filters the script list in place**: non-matching rows are hidden; the
   cross at the field's right edge and Escape clear the search and the filter; no window and no plugin
   call per character.
3. **List:** a dynamic `list` whose rows come from the plugin's answer and open into a presets form and
   action buttons, looking and behaving like Script Automation rows.
4. **Icons:** plugin buttons (ribbon, panel, list rows) get an icon from the host's set; Settings always
   uses the gear `Icon::Settings`; the panel icon appears in the palette title.
5. **Settings:** one Settings window per plugin (an automatic gear button), fields for "scripts folder"
   (chosen with the system dialog) and "debug / embedded"; values live in `state.json`, the plugin reads
   them; the project and `settings.json` are untouched.
6. **Debug folder:** the host lets the plugin read **only the chosen** folder (`.py` and `scripts.json`),
   its list and sources; Refresh picks up changes without a release rebuild; embedded is the built-in set.
7. **Scripts 04/05 back in `.py`**: the Extended profile removes the compilation problem; the Rust
   workaround is not needed. "Any length" means within Extended; there is no infinity.
8. **Compatibility:** ABI 1/2, undo, commands, permissions, memory and the reply are unchanged; ABI 3
   only adds fields/widgets/imports for new plugins.

## 3. Non-goals

- No "infinite" execution: Extended is finite numbers (see §5).
- No background/asynchronous calls in this task: the call is synchronous and the window blocks under
  Extended.
- No arbitrary UI: a plugin does not draw `ui.*`, no HTML/webview, no windows of its own.
- No arbitrary icons/pictures from a plugin: only the host's set.
- No network or arbitrary files: only the chosen scripts folder, read-only.
- No per-keystroke reactivity for the model: search filters locally, forms run on a button.
- No storage of scripts/settings in the project file; no marketplace.
- No calls into other plugins' functions; list rows call only their own plugin's functions.
- No change to `MEMORY`/`MAX_REPLY`; no new permission beyond the existing `files` for the folder.

## 4. Key decisions

### 4.1. Two independent but related changes

- **Part I (limits)** changes neither the ABI nor the manifest. The profile is host policy, the user's choice.
- **Part II (ABI 3)** adds declarative `search`, `list`, `icon`, `settings`, host folder reads and imports;
  old plugins are untouched.
- Order: I → II, because debug scripts compile at runtime and need Extended.

### 4.2. Why search and the list live in the host

| Reason | Consequence |
|---|---|
| The ABI 2 panel is static | the plugin cannot hide rows, add a cross or catch Escape |
| A guest call is expensive and limited | filtering per character is unacceptable |
| Theme, DPI, accessibility, keyboard | the host already has all of it |
| A list with forms is UI | the host draws it, the plugin supplies data only |

`search` filters locally (no plugin call); `list` receives rows from the answer and draws the expansion,
forms and actions itself.

### 4.3. ABI 3, not an ABI 2 extension

New widgets and manifest fields would be refused by an old host anyway (strict `deny_unknown_fields`).
Therefore `abi: 3`, `SUPPORTED = [1, 2, 3]`; an ABI 3 plugin requires a BIMCraft with ABI 3. ABI 1/2 work
as before. In addition, the host does not let an ABI 1/2 module import ABI 3 functions
(`Runtime::new_for`), so an older ABI never gains the new imports even accidentally.

### 4.4. The panel width does not depend on search

The search field is host-side and full width; the cross is painted **over** the field's right edge and does
not participate in layout. Its appearance/disappearance therefore does not change the content width, and a
docked palette (SidePanel sizes to content and remembers the width) does not move. The cross is drawn with
lines rather than a glyph: the interface font has no `✕` (a box appeared instead). The list height is
fixed too: `auto_shrink([false, false])`, with the empty state drawn inside the same area.

## 5. Part I. Execution limits

### 5.1. Profiles

| Profile | Fuel | Wall clock | Model commands | Memory | Reply |
|---|---:|---:|---:|---:|---:|
| **Standard** (default) | `20_000_000` | `5 s` | `1_000` | `64 MiB` | `16 MiB` |
| **Extended** | `500_000_000` | `30 s` | `5_000` | `64 MiB` | `16 MiB` |

- 500 million is about 25× the old value: 70 lines of geometry hit 20 million during compilation.
- 30 s is the upper bound of a call; the window blocks and the panel shows "Running…".
- 5000 commands cover "walls on every grid line" and columns; it is finite.
- Memory and the reply do not grow: a long **text** costs fuel/time, not 64 MiB of values.

### 5.2. Storage

`state.json` in the plugin folder gets `limits`:

```json
{
  "disabled": [],
  "permissions": {},
  "update": {},
  "updates": [],
  "settings": {},
  "limits": {
    "bimcraft-scripts": "extended"
  },
  "plugin_settings": {}
}
```

- `BTreeMap<String, LimitProfile>`; absence means Standard; an unknown or malformed value means Standard
  plus one log line (not a load refusal).
- `#[serde(default)]`; an old `state.json` reads. `StateFile` is not strict about `limits`; going back to
  an old BIMCraft means removing `limits` by hand (the old `deny_unknown_fields` would otherwise refuse
  the file).
- Switching a plugin off does not clear its profile; it applies again when the plugin is on. Only Extended
  entries are kept in the file (Standard is the absence of an entry).

### 5.3. The user's choice

- **Manage > Plugins**, plugin row: "Execution limits" — `Standard` / `Extended` plus the warning:
  "Extended lets a plugin use more CPU and may block the window for up to 30 s. Allow only plugins you
  trust." It is saved at once; the profile applies to later calls (the command registration is rebuilt).
- **CLI/MCP:** they read the same `state.json`; `BIMCRAFT_PLUGIN_LIMITS=extended` supplies the default
  for plugins without an entry; the `state.json` entry wins.
- A plugin cannot ask for a profile: the manifest has no `limits` (strict parsing refuses the field).

### 5.4. Runtime

`crates/plugin/src/runtime.rs`:

```rust
pub struct Limits {
    pub fuel: u64,
    pub wall: Duration,
    pub commands: usize,
    /// The profile's name in an error: `standard` or `extended`.
    pub profile: &'static str,
}

impl Limits {
    pub const STANDARD: Limits =
        Limits { fuel: 20_000_000, wall: Duration::from_secs(5), commands: 1_000, profile: "standard" };
    pub const EXTENDED: Limits =
        Limits { fuel: 500_000_000, wall: Duration::from_secs(30), commands: 5_000, profile: "extended" };
}
```

- `Call`/`HostState` carry `limits` (the field is `budget` in `HostState`); `set_fuel(budget.fuel)`;
  `calls` is compared with `budget.commands`; the wall clock with `budget.wall` (after the call and before
  each command).
- `MAX_COMMANDS`/`FUEL`/`WALL` stay the Standard values; the profile overrides them.
- `MEMORY`, `MAX_REPLY`, `MAX_LOG`, tables and instances do not change.
- The profile applies to every call: ribbon, panel, Find, CLI/MCP, `update_check`/`update_apply`.

### 5.5. `info`

`bimcraft.info` gains an optional field (ABI 1/2/3; old plugins ignore it):

```json
{"app":"bimcraft","version":"…","abi":3,"units":"mm","project":"…","markdown_reports":true,
 "limits":{"profile":"extended","fuel":500000000,"seconds":30,"commands":5000}}
```

`bimcraft-scripts` reads `limits` and sets `Config.steps`/`Config.commands` to sensible values (for
example `steps ≈ fuel / 25`, `commands = min(5000, host commands)`).

### 5.6. Errors

- `all fuel consumed by WebAssembly (standard profile: 20 M fuel)` / `… (extended profile: 500 M fuel)`
- `the call took more than 30 s (extended profile)`
- `the call ran 5000 command(s) (extended profile)`

An error is the call's error: undo/transaction roll back, the window and the session stay alive. The
profile is named under Standard too, so the chosen budget is visible when it runs out.

### 5.7. Limit security

- Extended is not a permission: network/files/clock remain unavailable.
- A plugin cannot enable a profile for itself; only the user chooses.
- Fuel and time are finite; there is no "eternal" loop.
- Memory and the reply do not grow; widget values and settings are not logged.

### 5.8. Part I implementation

- `crates/plugin/src/runtime.rs`: `Limits`, `Call.limits`, `HostState.budget`, fuel/wall/command checks,
  `info.limits`, error texts.
- `crates/plugin/src/lib.rs`: `LimitProfile`, `LIMITS_ENV`, `StateFile.limits`,
  `Plugins::limit_profile`/`set_limit_profile`, `env_profile`, passing the profile into `register`.
- `crates/ui-egui/src/plugins.rs`: the "Execution limits" row, the ComboBox and the warning.
- `crates/ui-egui/src/plugin_panels.rs`, `plugin_form.rs`: "Running…" and form behaviour during a call.
- Tests: `the_profile_is_the_users_and_survives_a_restart_and_a_switch_off`,
  `an_unknown_profile_is_standard_with_a_line_in_the_log`,
  `a_state_file_keeps_the_profile_and_the_plugin_settings`,
  `info_names_the_extended_profile_and_its_limits`.
- Documentation: `docs/areas/plugins.md` §"Limits: Standard and Extended", `crates/plugin/CLAUDE.md`
  (do not weaken the defaults without a measurement).

## 6. Part II. ABI 3: search, lists, icons, settings

### 6.1. The ABI 3 manifest

- `abi: 3`; `SUPPORTED = [1, 2, 3]`.
- `panels` require `abi >= 2`.
- New fields/widgets/`settings` require `abi >= 3`; otherwise loading fails with a clear reason.
- `Function.icon`, `Panel.icon`, `Widget::Button.icon`, list row/action icons, `Manifest.icon`.
- `Widget::Search`, `Widget::List`.
- `settings` on the manifest.

Example:

```json
{
  "id": "bimcraft-scripts",
  "version": "0.8.0",
  "abi": 3,
  "name": "BIMCraft Scripts",
  "icon": "script",
  "permissions": ["update", "files"],
  "panels": [{
    "id": "scripts",
    "title": "Scripts",
    "icon": "script",
    "dock": "right",
    "on_open": "panel_catalog",
    "refresh": "panel_catalog",
    "widgets": [
      {"type": "search", "id": "search", "placeholder": "Search scripts"},
      {"type": "list", "id": "scripts", "height": 420, "empty": "No scripts"}
    ]
  }],
  "settings": {
    "title": "Scripts",
    "description": "Where the debug scripts are and which set the panel lists.",
    "fields": [
      {"id": "folder", "type": "string", "title": "Scripts folder",
       "x-bimcraft": {"kind": "path", "folder": true}},
      {"id": "mode", "type": "string", "title": "Scripts",
       "enum": ["debug", "embedded"], "default": "embedded"}
    ],
    "scripts": {"extensions": ["py"], "catalog": "scripts.json",
                "max_files": 200, "max_bytes": 262144}
  },
  "functions": [
    {"id": "panel_catalog", "label": "Scripts", "ui": "panel"},
    {"id": "run_script", "label": "Run Script", "ui": "panel",
     "params": {"type": "object", "properties": {"row": {"type": "string"}}}},
    {"id": "check_script", "label": "Check Script", "ui": "panel",
     "params": {"type": "object", "properties": {"row": {"type": "string"}}}}
  ]
}
```

Implementation: `Settings` and `Scripts` are strict structures (`deny_unknown_fields`); `settings.fields`
is an array of objects, each with `id` and `type`; the host checks the id, the type
(`boolean`/`integer`/`number`/`string`), uniqueness, `enum`, and the `scripts` limits.
`Scripts.extensions` defaults to `["py"]`, `catalog` to `scripts.json`, `max_files` to 200 and
`max_bytes` to 262144; all are capped (2000/4 MiB).

### 6.2. Search

```json
{"type": "search", "id": "search", "placeholder": "Search scripts"}
```

- The host draws the field; as the user types it **filters locally** the rows of every `list` in the panel
  and the titles of top-level `group`s by `title`/`subtitle` (case-insensitive). The plugin is **not called**.
- The field is full width. The cross appears with the first character **over** the field's right edge; it
  does not participate in layout, so the content width does not change and the docked palette does not move.
  The cross is drawn with two lines (not a glyph: `✕` is missing from the interface font), stays inside the
  field, and has a "Clear search" tooltip.
- Escape in the panel clears the text and the filter. An open row hidden by the filter closes; its values
  stay in the window's memory.
- No matches shows `No script matches` (host, `t()`), the list is empty and the other widgets stay in
  place. The list height does not change: `ScrollArea::vertical().auto_shrink([false, false])`, with the
  empty state drawn inside the same area.
- Search is not sent in a call, not written to `settings.json` and does not affect undo.
- Search works without `list` too: it filters static groups by their titles.
- The ABI 2 Find button and report window are not needed under ABI 3; the plugin does not declare them.

### 6.3. List

```json
{"type": "list", "id": "scripts", "height": 420, "empty": "No scripts"}
```

A function's answer fills the list:

```json
{"panel": {"list": {"rows": [
  {"id": "01", "title": "01. Project report", "subtitle": "none", "icon": "report",
   "fields": [], "actions": [{"label": "Run", "function": "run_script", "icon": "play"}]},
  {"id": "02", "title": "02. Rooms on a level", "subtitle": "level, min area", "icon": "script",
   "fields": [
     {"id": "level", "type": "string", "title": "Level", "x-bimcraft": {"kind": "level"}},
     {"id": "min_area", "type": "number", "title": "Min area", "unit": "area", "default": 0}
   ],
   "actions": [{"label": "Run", "function": "run_script", "icon": "play"}]}
]}}}
```

- A row has `id` (stable, 1–64), `title`, `subtitle?`, `icon?`, `fields?`, `actions?`, `badge?`. Limits:
  2000 rows; 32 fields; 4 actions; `title` 200, `subtitle` 400 and an action label 128 characters.
- `fields` are the same schema subset as `params` (`boolean`/`integer`/`number`/`string`/`enum`/`level`/
  `library`/`selection`/`length`/`area`/`volume`/`angle`/`path`), with `default`, `minimum`, `maximum`,
  `title`, `description` and `required`. The host draws the form when a row opens; values live in the
  window's memory. Fields with `unit` (`length`/`area`/`volume`/`angle`) are shown and read in the
  project's units and sent in mm/mm²/mm³/degrees.
- An action calls a function of **this** plugin with `{"row": "<id>", ...field values}`; one call is one
  undo step; an error or a limit behaves like any function's.
- An action whose function the plugin does not have is dropped with one log line; an unknown row/action
  icon leaves the row without an icon and writes one log line.
- One call is one transaction; during it the panel shows "Running…" and disables the buttons.
- Rows are refreshed by `on_open`/`refresh` (the Refresh button) and after an action; typing and opening
  a row do not call the plugin.
- `list` is not `table`: `table` stays read-only; `list` is interactive.

### 6.4. Icons

- `icon` is a name from the **host's set**; the `Icon` mapping:
  `code`→`Code`, `script`→`Script`, `settings`→`Settings`, `play`→`Player`, `refresh`→`Reload`,
  `folder`→`Open`, `report`→`Schedule`, `list`→`Schedule`, `table`→`Schedule`, `document`→`NewFile`,
  `search`→`Search`.
- An unknown icon in a static manifest fails loading with the list of allowed names; in a list row it is
  one log line and the row has no icon (the panel still works).
- Defaults: functions — `code`; panels — `code`; rows/actions — none; a plugin tab — `code` or
  `Manifest.icon`.
- Drawn: the ribbon button (`plugin_button`), the plugin rail/tab, the palette title, panel buttons, list
  rows and actions. Sizes/colours come from `pal()`/the theme.
- The **Settings** button is always `Icon::Settings` (the gear), not from the manifest.
- Arbitrary SVG/PNG is unsupported; no new dependencies.

### 6.5. Plugin settings and the Settings button

- `settings` in the manifest: `title`, `description?`, `fields` (the `params` subset, with `path`/`folder`)
  and `scripts` (extensions, catalog name, limits).
- The host draws the settings window from `fields`; the fields are the same as a parameter form; a `path`
  with `folder: true` gets a "Choose folder…" button and the system **folder** dialog; `enum` becomes a
  drop-down.
- Values live in `state.json` under `plugin_settings`:

```json
"plugin_settings": {
  "bimcraft-scripts": {"folder": "/media/kat/…/python-bimcraft-scripts", "mode": "debug"}
}
```

- The Settings button:
  - on the plugin's ribbon — **one**, added automatically by the host when `settings` exists; the icon is
    `Icon::Settings`; it opens the window; no plugin function is needed;
  - in Manage > Plugins — the same button in the plugin's row; the saved folder and mode are shown next to
    it;
  - the plugin removes its three ribbon buttons (`report`/`run`/`check` → `ui: panel`), so only Settings
    remains on the ribbon.
- The window has Save/Cancel, path validation (exists, is a folder, readable) and the warning "Debug
  scripts run as code; the folder is read-only."; settings are never written into the project. The path
  may be empty: then no folder is read.
- The plugin reads the settings through `bimcraft.settings()` (a new ABI 3 import): an object of values or
  `{}`; values are not written to the log.

### 6.6. The debug folder and the file API

- The host gives the guest two ABI 3 imports (only the chosen folder, read-only):
  - `bimcraft.scripts_list()` → the envelope
    `{"ok":true,"result":{"files":[{"name":"01_project_report.py","size":1234}]}}`;
  - `bimcraft.scripts_read(name)` → an envelope carrying the file's text.
- Only `*.py` and `scripts.json` from `settings.folder` are allowed, one level, without `..`, absolute
  paths or symlinks; `max_files`/`max_bytes` come from `scripts`; an error is a `PermissionError` and a
  log line.
- The manifest declares `permissions: ["files"]`; the user grants it in Manage > Plugins and chooses the
  folder in Settings. Without the grant, the folder or ABI 3, the imports answer `PermissionError`. Other
  folders are unreachable; the plugin language still cannot read files itself (its builtins remain denied).
- `scripts.json` (optional) describes the catalog:

```json
{"scripts": [
  {"file": "01_project_report.py", "title": "Project report", "presets": []},
  {"file": "02_rooms_on_a_level.py", "title": "Rooms on a level",
   "presets": [{"id": "level", "type": "string", "x-bimcraft": {"kind": "level"}},
               {"id": "min_area", "type": "number", "unit": "area", "default": 0}]}
]}
```

- In `debug` mode the plugin builds `list` rows from `scripts_list` + `scripts_read` + `scripts.json`;
  the script source is the `.py` it read; without `scripts.json` it shows the file name and a Source field.
- In `embedded` mode the rows and sources are built into the plugin; the folder is not read.
- Changing `mode` and the folder applies on the next `on_open`/Refresh; no release rebuild is needed.
  Debug scripts compile at runtime, so they need Extended (Part I).

### 6.7. Window integration

- The panel is the existing palette (`dock.rs`), with search and list inside; its position/closing is like
  a built-in palette's; its name is `plugin:<id>:<panel>`.
- `Palette::Plugin`/the registry keep their meaning; the panel icon is `Panel.icon` (or `Manifest.icon`).
- The palette title is `title`; the tooltip is "Plugin panel: <plugin name>" (host translation).
- Search/list state lives in the window's memory, not in `settings.json`/the project.
- `Manage > Plugins` shows the settings, the saved folder and mode, the Settings button and the limit
  profile; a refused panel shows the reason.

### 6.8. ABI 3 security

- `list` is untrusted data: row/field/text limits; no HTML/Markdown in rows; links are not clickable.
- Row actions call only this plugin's functions; another function is dropped with one log line.
- `search` is local filtering only; there are no calls.
- `icon` is a whitelist only; host assets; an unknown name is refused or leaves no icon.
- `settings` values are written by the user; the path comes from the system dialog; the guest gets only
  the chosen folder; arbitrary files/network are unreachable.
- Debug scripts are the user's code; the sandbox and the limit profile (I) apply; Extended grants neither
  files nor network.
- Old ABI 1/2 get no new imports (`Runtime::new_for`); an ABI 3 plugin is refused by an old host.

### 6.9. Part II implementation

- `crates/plugin/src/manifest.rs`: `ABI = 3`, `SUPPORTED`, `ICONS`, `Settings`, `Scripts`,
  `Widget::Search`/`List`, icons, checks and ABI gating.
- `crates/plugin/src/answer.rs`: `PanelList`/`ListRow`/`ListAction`, limits and strict parsing.
- `crates/plugin/src/runtime.rs`: an eight-function `HOST`, `ScriptsAccess`, `host_settings`,
  `host_scripts_list`, `host_scripts_read`, `Runtime::new_for`.
- `crates/plugin/src/lib.rs`: `PluginPanel.icon`/`has_settings`, `RibbonCommand.icon`/`RibbonTab.icon`
  and `plugins`, `plugin_settings`, `set_plugin_settings`, `settings_of`, `scripts_access`, passing
  `settings`/`scripts` into a call.
- `crates/plugin-sdk/src/lib.rs`: `ABI = 3`, the `settings`, `scripts_list` and `scripts_read` imports and
  functions, a list example in the doc comment.
- `crates/ui-egui/src/plugin_panels.rs`: search (full width, a painted cross over it, Escape), the list
  with forms/actions and a stable height, icons.
- `crates/ui-egui/src/plugin_form.rs`: a form from a field array, area/volume/angle units, applying saved
  values.
- `crates/ui-egui/src/plugins.rs`: the Settings window, the Manage button, the limit profile, folder/mode.
- `crates/ui-egui/src/icons.rs`, `dock.rs`, `lib.rs`: the whitelist, ribbon/rail/title icons.
- Tests: `a_manifest_of_abi_three_reads_search_a_list_icons_and_settings`,
  `the_abi_three_fields_and_widgets_are_refused_at_abi_two`,
  `an_unknown_icon_is_refused_and_names_the_set`,
  `a_settings_window_and_its_script_limits_are_checked`,
  `a_list_is_read_with_rows_fields_and_actions`,
  `a_list_is_held_to_its_limits_and_a_broken_row_is_refused`,
  `a_script_name_never_leaves_its_folder`,
  `an_abi_two_module_cannot_import_abi_three_functions`,
  `settings_answers_what_the_user_saved`,
  `the_scripts_folder_lists_only_its_allowed_files`,
  `without_a_granted_folder_the_scripts_are_refused`; fixtures `info.wat`, `settings.wat`,
  `scripts_list.wat`.
- `egui_kittest` UI tests for search/the list/the settings window were not added; the check is manual after
  a build.

## 7. The `bimcraft-scripts` 0.8.0 plugin

Stage H belongs to the separate `bimcraft-plugin-vm-python` repository and is not part of PR #802. Its
requirements (the host already supports all of them):

1. A manifest with `abi: 3`, `icon: "script"`, `permissions: ["update", "files"]`, `settings`, and a
   `scripts` panel with `search` + `list`.
2. Ribbon: the three functions with `ui: panel`; only the automatic **Settings** gear button remains.
3. Panel: a search field (local filter, cross, Escape) plus the script list; a row opens into presets and
   Run/Check; reports stay separate Markdown windows.
4. `panel_catalog` returns `list.rows` for embedded or debug (per `settings.mode`); `run_script`/
   `check_script` receive `row` and the values; the source is built in or read from `.py`.
5. Debug: the folder from Settings, `scripts.json`; edit a `.py` → Refresh → the row updates; no release.
6. Embedded: built-in 01–07; 04/05 back in `.py` (not Rust); the Extended profile allows compilation.
7. `info.limits` → `Config.steps/commands`; the user enables Extended.
8. Self-update (`latest.json`) stays; `files` is a separate consent.
9. `docs/install-local.md` in the plugin repository: Extended and the debug folder.

## 8. Stages

| Stage | Content | Status |
|---|---|---|
| A | Limit profiles: `state.json`, `Limits`, runtime, errors | done |
| B | Manage > Plugins: Standard/Extended switch, warning | done |
| C | ABI 3 model: `abi 3`, `search`, `list`, the `list` answer, rows/fields/actions | done |
| D | Host-side search: `list`/`group` filter, cross, Escape, stable width/height | done |
| E | Icons: `icon`, whitelist, ribbon/panel/rows, Settings | done |
| F | Plugin settings: `settings`, window, `state.json`, `bimcraft.settings` | done |
| G | Debug folder: `scripts_list`/`scripts_read`, `files`, limits, `scripts.json` | done (host) |
| H | Plugin 0.8.0: manifest, panel, Settings, debug/embedded, 04/05 `.py` | outside this PR |
| I | Documentation, i18n, example, tests | done (no UI kittest) |

## 9. Test plan and status

### 9.1. Limits

- `standard_is_the_default_profile` — covered by
  `the_profile_is_the_users_and_survives_a_restart_and_a_switch_off`;
- `extended_is_read_from_state_and_unknown_is_standard` — covered by
  `an_unknown_profile_is_standard_with_a_line_in_the_log`;
- `a_long_source_compiles_under_extended` — a host guarantee (500 million); the actual long `.py` is in
  the plugin (stage H), not in this PR;
- `the_profiles_wall_clock_and_command_budget_apply` — implemented; no separate 30 s/5000 test;
- `info_names_the_profile_and_limits` — `info_names_the_extended_profile_and_its_limits`;
- `cli_and_mcp_use_state_and_env` — implemented through `Plugins::limit_profile`/`env_profile`;
- ABI 1/2 are untouched; a disabled plugin keeps its profile — covered.

### 9.2. ABI 3

- the manifest is `abi 3`; `search`/`list`/`icon`/`settings` at ABI 2 are refused; ABI 3 without them is
  fine — covered;
- search filters rows/groups, the cross and Escape reset it, an open hidden row closes, there are no
  plugin calls on input — implemented; no UI kittest;
- list: rows, fields, actions, `{"row", ...}`, one undo, "Running…", `refresh`, limits — answer parsing
  and limits are covered; no UI kittest;
- icons: known/unknown, ribbon/panel/rows/Settings, theme/DPI — manifest covered, the look is manual;
- settings: window, path-folder, mode, Save/Cancel, `state.json`, reading `bimcraft.settings` — the window
  is implemented, `settings_answers_what_the_user_saved` covers reading; UI is manual;
- debug: folder, `.py`/`scripts.json`, limits, traversal/symlinks, the `files` grant, changing the folder,
  Refresh, embedded/debug — the host is covered (`a_script_name_never_leaves_its_folder`,
  `the_scripts_folder_lists_only_its_allowed_files`, `without_a_granted_folder_the_scripts_are_refused`);
  plugin behaviour is stage H;
- ABI 1/2 regression; CLI/MCP; `egui_kittest` for panels/windows — the ABI boundary is covered by
  `an_abi_two_module_cannot_import_abi_three_functions`; UI kittest remains manual.

### 9.3. The 0.8.0 plugin

Not part of this PR (a separate repository): one Settings gear button; search/filter and the list; the
user's debug folder; embedded; self-update; reports.

### 9.4. What was actually run

- `cargo fmt --all -- --check` — clean;
- `cargo check --workspace --tests` — passed;
- `cargo clippy -p bimcraft-plugin -p bimcraft-plugin-sdk -- -D warnings` — clean;
- `cargo clippy -p bimcraft-ui-egui` — two pre-existing warnings in
  `crates/ui-egui/src/editor/modify.rs` (the file was not changed);
- `scripts/debug.sh --non-interactive` (egui) — the window build and the MCP probe passed (before the last
  search edit; after it, `cargo check`);
- tests were not run locally (project rule); CI — PR #802, run `48629172500`.

## 10. i18n

New host strings (English is the key): `Execution limits`, `Standard`, `Extended`, the 30 s warning,
`A plugin cannot ask for extended limits itself.`, `Search scripts`, `Clear search`,
`No script matches`, `No items`, `Settings`, `Choose folder…`, `Scripts folder`,
`Scripts folder: not chosen`, `Debug scripts run as code; the folder is read-only.`,
`The plugin's settings were saved.`, `Refresh`. Script, panel and icon names are plugin data and are not
translated. `cargo i18n update` and `cargo i18n check` were run.

## 11. Documentation

- `docs/areas/plugins.md`: §"Limits: Standard and Extended"; §"ABI 3 panels: search, list, icons,
  settings"; §"The debug scripts folder"; the ABI table, imports, `info` example and answer schema are
  updated.
- `crates/plugin/CLAUDE.md` — do not weaken the defaults without a measurement.
- `crates/plugin-sdk/src/lib.rs` — the ABI 3 doc comment and a list example.
- `crates/plugin-sdk/CLAUDE.md` — the new imports.
- `README.md` — a line about ABI 1–3, limits, panels, settings and the debug folder.
- `bimcraft-plugin-vm-python/docs/install-local.md` — in the plugin repository (stage H), not this PR.

## 12. Acceptance criteria

1. Standard by default; Extended only for the chosen plugin, surviving a restart; a plugin cannot enable
   it itself. — **done**.
2. A long `.py` (compilation >20 million, <500 million) passes under Extended; under Standard there is a
   clear error naming the profile. — **host done**; the actual `.py` is verified by the plugin (stage H).
3. ABI 1/2, undo, commands, permissions, memory and the reply are unchanged. — **done** (the import
   boundary was added; the full run is CI).
4. Search filters the list/groups **locally**; the cross and Escape clear it; no window opens; no plugin
   call on input. — **done**; the UI check is manual.
5. `list` shows rows, opens a form, calls an action with `row`; limits hold; an error does not take the
   window down. — **done**; the UI check is manual.
6. Icons come from the whitelist; Settings is the gear; an unknown icon does not break the panel. — **done**.
7. One Settings button on the ribbon; a window with the folder path and `debug`/`embedded`; values in
   `state.json`; the project is untouched. — **done**; the UI check is manual.
8. The debug folder is read only at the chosen path, only `.py`/`scripts.json`; an edit and Refresh are
   picked up without a rebuild; embedded works; `files` is by consent. — **host done**; plugin behaviour
   is stage H.
9. The 0.8.0 plugin: 04/05 back in `.py`, reports in separate windows, self-update. — **outside this PR**.
10. Documentation and i18n are updated; the tests of §9 are green. — documentation/i18n **done**; tests
    were added but not run locally; CI — PR #802.

## 13. Risks and open questions

| Risk | Mitigation |
|---|---|
| The window blocks for up to 30 s | "Running…", the warning, Extended only for trusted plugins; background work is a separate task |
| A dynamic list is complex | Strict limits, broken answers refused, the panel keeps its last good content |
| Search "as you type" without calls | The host filters locally; the plugin is not involved |
| Panel width when the cross appears | The cross paints over the field, outside layout; the list has a fixed height |
| Debug scripts are code | The sandbox, Extended, the folder by consent, no network |
| A folder path on another machine | Settings are per-machine, not in the project |
| ABI 3 tools break old plugins | ABI 3 only with `abi: 3`; 1/2 get no new fields/imports |
| Icons as arbitrary pictures | Whitelist only; no new assets |
| A 2000-row list | Limits and scrolling; virtualization was not done |

Open questions at implementation time:

1. Extended 500 million / 30 s / 5000 commands — accepted.
2. `scripts.json` is an optional catalog; without it the plugin shows file names and a Source field.
3. Separate background/cancel for Extended — not in this task, a separate specification.

## 14. Order of work

1. Part I (A–B) — limits; done.
2. Part II (C–G) — ABI 3: list/search → icons → settings → debug folder; done in the host.
3. Plugin 0.8.0 (H) — after ABI 3 and Extended exist; a separate repository.
4. Documentation/tests (I) — done, except UI kittest.

## 15. Files changed in PR #802

- `crates/plugin/src/runtime.rs`, `manifest.rs`, `answer.rs`, `lib.rs`;
- `crates/plugin/tests/plugins.rs`, `tests/fixtures/{info,settings,scripts_list}.wat`;
- `crates/plugin-sdk/src/lib.rs`, `CLAUDE.md`, `crates/plugin/CLAUDE.md`;
- `crates/ui-egui/src/{plugin_panels,plugin_form,plugins,icons,dock,lib}.rs`;
- `docs/areas/plugins.md`, `README.md`;
- `translations/ui/*.po` and `bimcraft-ui.pot` (`cargo i18n update`).
