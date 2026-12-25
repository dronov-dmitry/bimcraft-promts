# SPEC-078.11. BIMCraft: running plugin scripts via MCP

- **Status:** task
- **Date:** 2026-12-19
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
- **Verification plugin:** `bimcraft-scripts` 1.3.16 (ABI 5), repository
  `/media/kat/Seagate5-2/MEGAsync/06_All/14_JS/App_33_bimcraft_plugins_remote/bimcraft-plugin-vm-python`.
- **Related documents and code:**
  - `docs/areas/plugins.md` — plugins, ABI 1–5, `search`/`list` panels, rows, fields,
    actions, reports, progress, `@next` batches, the "CLI, MCP and agents" section;
  - `apps/bimcraft-cli/src/mcp.rs` — the MCP server (`bimcraft-cli mcp`), tools
    `list_commands`, `execute`, `script`, `pyaddin_*`;
  - `apps/bimcraft-cli/src/window.rs`, `crates/core/src/bridge.rs`,
    `crates/ui-egui/src/control.rs` — the `mcp --connect` mode and the window bridge protocol;
  - `crates/ui-egui/src/plugin_panels.rs` — the reference semantics of running a row,
    continuing `next`, merging reports and Undo in the window;
  - `ТЗ-079.8-плагин-скрипт-09-внутренние-размеры-комнат.md` — an example of a plugin
    script that must run via MCP without knowing the plugin's internal names.
- **Task type:** a new host capability (MCP server, window bridge, and if needed a shared
  runner for panel actions). Plugin ABI 1–5 and the `plugin.json` / `describe` format do not
  change; existing commands and MCP tools are not broken.

---

## 0. Working rules

- BIMCraft repository code, comments, error messages and documentation are **English**; this
  spec is Russian.
- **Do not run `cargo build` or tests** without a direct request from the user; `cargo check`,
  `cargo clippy` (without `--all-targets`) and `cargo fmt` are allowed.
- Do not weaken the read-only mode, plugin permissions (`files`, `net`, `update`),
  fuel/command/batch-time limits, or parameter security checks.
- The MCP server and CLI **do not go to the network** (except plugin network calls allowed
  through the host); do not add new dependencies or `unsafe`.
- MCP tool parameters are untrusted JSON: validate types, sizes and bounds, return errors as
  clear text, with no panics.
- Do not change the behaviour of the window's Scripts panel and the existing bridge protocol in
  a way that breaks old clients; new fields/requests must be backwards compatible.

---

## 1. Goal and scenarios

Currently an MCP agent can call a plugin function only "by hand" via the generic `execute` with
the command `plugin:<plugin>:<function>`: it must know in advance that `bimcraft-scripts` has
`panel_catalog` and `run_script`, parse rows, fields and actions itself, pass
`{"row": "09", ...fields}`, then manually drive `next` batches, concatenate `report` and track
Undo. In the window, the Scripts panel already does all of this.

Goal: BIMCraft gets **first-class MCP tools for plugin scripts** that reproduce the Scripts
panel behaviour and work without changes to plugin ABIs and without hard-coded knowledge of a
specific plugin:

1. An agent via `mcp --connect` (project open in a window) or headless `bimcraft-cli mcp` (its
   own server project) gets the list of available scripts of loaded plugins: plugin, panel,
   row, title, form fields with types and default values, actions.
2. The agent runs the selected script (e.g. `plugin: bimcraft-scripts`, row `09`, action
   `run_script`) with form parameters and gets the final report (Markdown/text), like a user
   from the panel.
3. If a script returns `next` (batches), the host **itself** continues the run to the last batch,
   carrying `next` keys into the parameters of the next call, and returns one final response.
   A batch error stops the run and reports the batch number.
4. For the project user everything looks the same as a run from the panel:
   - one run — one combined Undo step (accounting for batches);
   - an error/cancel does not roll back already committed batches;
   - in the window a long run does not freeze the UI; progress and cancel are available;
   - the read-only mode and plugin permissions are respected as for `execute`.

Scenarios:

- **A. Window, `mcp --connect`.** `Sample House` is open in the window, `bimcraft-scripts`
  1.3.16 is loaded. The agent calls `plugin_script_list`, finds `09. Room dimensions`, calls
  `plugin_script_run` with `level: "Level 1"` and `type: "Diagonal - 2.5mm Arial"`, and gets a
  report table; the window does not freeze, Undo History has one step; a re-run with
  `replace_existing: true` replaces the dimensions from 09 without duplicates.
- **B. Headless `bimcraft-cli mcp`.** The server opens/creates a project itself, plugins are read
  from the plugins folder; the same tools return the same result and create the same model
  elements.
- **C. Debug scripts.** A plugin in `debug` mode with a scripts folder: the list contains rows
  from the folder (and `Run`/`Check` actions, if declared), running the `check` action does not
  change the model, running `Run` works as in the panel.
- **D. Multi-batch script.** A script processes 51 rooms (for 09 — 51 batches of one room);
  the MCP tool itself continues `next`, returns one final report, and does not require the agent
  to know about `@next`/`rows`/`__run`.
- **E. Errors and read-only.** An unknown row/action/field, a plugin error, fuel exhaustion in a
  batch, a read-only project — a clear error, with no partial false "successes" and no bypassing
  of restrictions.

---

## 2. Current state (facts)

- The host registers loaded plugin functions as external commands
  `plugin:<plugin id>:<function>` (`crates/plugin/src/lib.rs::register`); they are visible in
  `list_commands` with the `"plugin"` field and are called via the MCP `execute` tool.
- `docs/areas/plugins.md` states plainly: "The MCP `execute` tool takes the same command; there
  are no new tools for plugins".
- `bimcraft-scripts` returns the row catalog via `panel_catalog`:
  `{"panel": {"list": {"rows": [...]}}, "refresh": ...}`; a row contains `id`,
  `title`, `subtitle`, `icon`, `fields` (the form field schema), `actions`
  (`[{"label": "Run", "function": "run_script", ...}]`).
- The Scripts panel in the window (`plugin_panels.rs`) already implements the needed semantics:
  - calls the row function with `params = {"row": row_id, ...field values}`;
  - if the response contains a `next` object, adds its keys to the parameters of the next
    call (`params.extend(next)`) and starts the next batch on a worker thread;
  - concatenates batch `report`s with a blank line, Markdown format — if at least one batch has
    it; an invalid `report` is logged to the plugin log and does not fail the call;
  - each batch is a separate transaction/Undo record, then they are merged into one run record
    (`<step> (all batches)`);
  - the next batch starts from the model committed after the previous one, not from the snapshot
    at run start;
  - on an error in the current batch, already committed batches remain, the error is shown to
    the user; cancel stops subsequent batches.
- MCP has none of this: `execute` synchronously calls one command, does not parse panel rows,
  does not continue `next`, does not concatenate reports, and in the window `bridge::run` runs on
  the UI thread and blocks frames; the bridge response is bounded by the `ANSWER` timeout
  (10 minutes).
- `crates/core` knows nothing about plugins; the thin UI must not accumulate plugin logic; the
  shared semantics of panel lists/actions are already described in ABI 3/4 and the docs.

---

## 3. Requirements

### 3.1. Script source and shared contract

1. MCP scripts are rows of **list panels** (`widgets` contains `list`) of loaded plugins that
   the host already shows in the UI. Do not introduce a separate manifest or a new ABI.
2. The row catalog is obtained by calling the panel function `on_open` (if specified) or
   `refresh` with empty parameters; the response is parsed according to the existing ABI 3/4
   contract (`panel.list.rows`). The `bimcraft-scripts` plugin with `on_open = refresh =
   panel_catalog` works without changes.
3. The host does not hard-code `bimcraft-scripts`, the `panel_catalog`/`run_script` names, or
   rows `01…09`: any plugin with a list panel and row actions gets support automatically.
4. A script description in the MCP output:
   - `plugin` — the plugin id;
   - `panel` — the panel id (from `describe`);
   - `row` — the row `id`;
   - `title`, `subtitle`, `icon` (if present);
   - `fields` — the array of row fields as in the plugin response (`id`, `type`, `title`,
     `description`, `default`, `minimum`, `maximum`, `enum`, `unit`, `x-bimcraft`,
     `required` and other allowed ABI fields), order preserved;
   - `actions` — the array of row actions (`label`, `function`, `icon`; order preserved; the
     first one is the default action, like the button in the row).
   If a plugin has several list panels and/or rows with the same `row` in different panels, the
   `panel` is required in the description; an ambiguous selection in a run without `panel` is an
   error listing the matching panels.
5. Obtaining the catalog **does not change the model or Undo History**, creates no transactions
   and does not consume the script-run quota. An error of one plugin's/panel's catalog does not
   break the output of the others: it goes to `errors` with `plugin` and the error text. A
   plugin without a list panel simply yields no rows (not an error).
6. If a plugin is disabled/not loaded/lacks `files` permissions for the debug folder, listing
   and running follow the existing plugin rules: a clear error/empty list, with no bypassing of
   permissions.

### 3.2. The `plugin_script_list` MCP tool

- Name: `plugin_script_list`. Input (all fields optional):
  ```json
  {"plugin": "bimcraft-scripts", "panel": "scripts"}
  ```
  Schema `additionalProperties: false`; `plugin`/`panel` are strings; filters narrow the output.
  The tool is marked `readOnlyHint: true`.
- Output — JSON:
  ```json
  {
    "scripts": [
      {
        "plugin": "bimcraft-scripts",
        "panel": "scripts",
        "row": "09",
        "title": "09. Room dimensions",
        "subtitle": "…",
        "icon": "script",
        "fields": [ /* form fields as in panel_catalog */ ],
        "actions": [
          {"label": "Run", "function": "run_script", "icon": "play"}
        ]
      }
    ],
    "errors": [
      {"plugin": "…", "panel": "…", "error": "…"}
    ]
  }
  ```
  `errors` is always present (may be `[]`), `fields`/`actions` may be empty arrays if the plugin
  did not provide them.
- Works in both MCP modes: `mcp --connect` (the window catalog via the bridge) and headless
  (its own `Plugins`). In an unsupported backend (e.g. a central replica without plugins) — a
  clear error, not an empty successful list.
- The response size is bounded by existing panel limits (up to 2000 rows, 32 fields per row,
  etc.) and the overall MCP response limit; on overflow — a clear error/truncation with a flag,
  no crash.

### 3.3. The `plugin_script_run` MCP tool

- Name: `plugin_script_run`. Input:
  ```json
  {
    "plugin": "bimcraft-scripts",
    "panel": "scripts",
    "row": "09",
    "action": "run_script",
    "values": {
      "level": "Level 1",
      "min_area": 0,
      "type": "Diagonal - 2.5mm Arial",
      "prefix": "",
      "suffix": "",
      "replace_existing": true
    }
  }
  ```
  `plugin` and `row` are required; `panel` is required when ambiguous; `action` is an optional
  `function` of an action from the row (defaults to the first element of `actions`); `values` is
  an optional object of field values by their `id`. Schema `additionalProperties: false`.
- **Freshness and validation.** Before running, the host obtains the current row catalog (as in
  3.1) and checks:
  - the plugin/panel/row/action exist and the action belongs to this row and this panel (a
    foreign action is an error, as in the panel);
  - `values` is an object; keys only from the `fields` of this row (hidden service continuation
    keys `next` are not passed by the client — the host adds them);
  - types/`enum`/`minimum`/`maximum`/`required` — per the field schema; values are passed to
    the plugin as is, in **the command/form internal units** (lengths — mm, areas — mm²,
    volumes — mm³, angles — degrees), without conversion to UI settings; missing optional fields
    are not substituted by the host — the plugin applies its own defaults/form memory, as when
    called from the panel.
  - validation errors list the available rows/actions/fields and do not invoke the plugin.
- **Call and batches.**
  1. First call: the command `plugin:<plugin>:<function>` with parameters
     `{"row": row_id, ...values}` through the session backend (the same `Session::execute` and
     transaction as the panel/`execute`).
  2. If the response contains `next` (a JSON object), the host **itself** continues the run:
     copies **all** `next` keys into the parameters of the next call at the top level
     (`params.extend(next)`, preserving `row`, the original `values` and `__run`, if the plugin
     returned it — otherwise the plugin will treat the next batch as a new run and charge the
     quota again), starts the next batch and repeats until a response without `next`.
  3. Each batch is a fresh wasm call with the existing limits (500 million fuel, 5000 commands,
     30 minutes), and the next batch sees the project model committed after the previous batch
     (like the panel).
  4. Each batch's `report` is assembled per the panel rules: a string — text; an object
     `{text, format}` — `markdown`/`text`; parts are joined with `\n\n`; the final format is
     `markdown` if at least one part has it; an unknown `format`/empty `report` is a warning in
     the plugin log, not a call error.
  5. `report` from intermediate/final responses is not returned to the agent in parts: the tool
     returns one final result.
- **Final tool response** (success):
  ```json
  {
    "plugin": "bimcraft-scripts",
    "panel": "scripts",
    "row": "09",
    "action": "run_script",
    "batches": 4,
    "report": {"text": "## 09. Room dimensions\n\n…", "format": "markdown"}
  }
  ```
  If there is no report — `"report": null` (or the key is absent; fix one in the implementation
  and test). Additional statistics fields are allowed (e.g. `commands`, `steps`), but they are
  optional and must not break the contract.
- **Errors.** A validation, plugin or host error returns an MCP error (`isError: true`) with text
  containing:
  - `plugin`, `panel` (if any), `row`, `action`;
  - the batch number (1-based) where it stopped;
  - the original plugin/host error (including a traceback/hint about fuel, if any);
  - the fact that previous batches have already been committed to the model (if any).
  A partial report up to the error may be returned in the error text or as a separate field, but
  an error must not be reported as a successful `report`. An error in the current batch rolls
  back only that batch; already committed batches are not rolled back.
- **Undo.** A successful run (including a multi-batch one) produces **one** Undo History record
  for the whole series of batches (like the panel: one step per batch, merged into one run step
  marked `(all batches)`; the exact label as in the panel). On an error/cancel stop, already
  committed batches remain in the history (as one or merged record — as in the panel), and the
  uncommitted current batch leaves no changes.
- **Permissions, read-only, quota.**
  - The call goes through the backend with the same access check as `execute`: `mcp --read-only`
    and a window with `Access::Read` do not allow modifying the model; if a script tries to
    change the project — an error/rollback per existing rules, no bypass; purely reading scripts
    return a report.
  - Plugin permissions (`files`, `net`, `update`), plugin quota/license (`enforce_quota`),
    fuel/command/time limits apply unchanged. The host must not forge/strip `__run` from `next`:
    the plugin itself distinguishes a continuation from a new run.
  - No network requests from MCP/CLI beyond those already allowed to the plugin.
- **Window (`mcp --connect`).**
  - In the window `plugin_script_run` runs **not on the UI thread**: batches run on a worker
    thread using the same scheme as the Scripts panel (`PanelJob` or a shared runner), the window
    keeps drawing frames and handling input; progress/status are available to the user, cancel
    (`Progress::cancel`) stops subsequent batches.
  - The MCP response arrives after the last batch (or error); opening a modal report window from
    MCP is not required and must not interfere with the user — the report is returned to the
    agent; plugin logs go to the regular log.
  - The bridge response timeout for `plugin_script_run` must not cut a long multi-batch run at
    10 minutes while batches are progressing; the 30-minute per-batch limit applies. On
    connection loss/cancel the run stops between batches, already committed batches are kept.
  - At most one plugin script runs at a time in a session/project (from the panel or MCP). A
    parallel run request gets a clear busy error (or is queued — implementation's choice, but no
    parallel model modifications, races, or lost changes). Regular commands/requests that modify
    the model during script execution must not cause a conflict/lost changes (waiting/queue or
    explicit refusal).
  - In the window `plugin_script_list` also works through the bridge and does not change the
    project/Undo.

### 3.4. Boundaries and non-requirements

- Do not replace the generic `execute` and do not remove the availability of
  `plugin:<id>:<function>` in `list_commands`/`execute`; they remain for arbitrary plugin
  functions and raw source runs (`plugin:bimcraft-scripts:run`/`check`).
- Do not add a separate MCP tool per plugin or script; do not hard-code `bimcraft-scripts` in
  the core/CLI.
- Do not change ABI 1–5, the `panel_catalog` response format, or the existing `plugin.json`; the
  `bimcraft-scripts` 1.3.16 plugin must work without rebuilding for this spec.
- Do not add streaming progress to the MCP protocol (the final response and logs suffice); do not
  open a report window in the UI on an MCP call.
- Do not weaken read-only, plugin permissions, limits or security checks.

### 3.5. Implementation points (guidance)

- `apps/bimcraft-cli/src/mcp.rs`: descriptions of the two tools in `core_tools()`, handlers in
  `Server::call_tool`, shared functions for parsing rows/validation/report concatenation/`next`
  loop; `Backend` methods for list/run in Own/Window/Replica.
- `crates/core/src/bridge.rs` + `apps/bimcraft-cli/src/window.rs` +
  `crates/ui-egui/src/control.rs`: new bridge requests for listing/running scripts (or an
  equivalent) and asynchronous handling of a run in the window via a worker thread, with a
  correct response/error/cancel and without blocking frames.
- `crates/plugin` / `crates/ui-egui/src/plugin_panels.rs`: extract/reuse the shared panel call
  semantics (parsing `panel.list.rows`, running an action, carrying `next`, joining `report`,
  merging Undo), without putting plugin logic into `crates/core`.
- `docs/areas/plugins.md` (the "CLI, MCP and agents" section), and if needed `apps/CLAUDE.md` —
  update the description: instead of "there are no new tools for plugins", describe
  `plugin_script_list`/`plugin_script_run`, batch semantics, read-only and the window.

---

## 4. Acceptance and verification criteria

1. In the MCP server's `tools/list` (`bimcraft-cli mcp`) there are `plugin_script_list` and
   `plugin_script_run` with the described schemas; `plugin_script_list` is marked
   `readOnlyHint: true`; the old tools and their responses are unchanged.
2. `plugin_script_list` on a test plugin with a list panel (and/or `bimcraft-scripts` 1.3.16)
   returns rows, fields with `enum`/`default`/`unit`, actions; the `plugin`/`panel` filters work;
   an error of one panel goes to `errors`, the other rows remain; the model and Undo do not
   change.
3. `plugin_script_run`:
   - runs the default action and an explicitly selected action;
   - passes `row` + field values to the plugin function;
   - rejects an unknown row/action/field, a wrong type/`enum`/`minimum`/`maximum`/`required` with
     a clear error;
   - returns the final `report` (`markdown`/`text`) and the number of batches;
   - on a test plugin with `next` automatically executes all batches, carries `next` keys
     (including `__run`) to the top level of parameters, the next batch sees the previous
     model, the report is joined with a blank line;
   - on an error in the second batch returns an MCP error with the batch number, the first batch
     remains in the model/Undo;
   - a successful multi-batch run produces one merged Undo record (like the panel).
4. Window mode `mcp --connect`: the same scenarios against the window; a long test script
   (several batches with a pause/many steps) does not block the window frames (the UI keeps
   responding), the response arrives on completion; cancel/disconnect stops subsequent batches,
   already committed ones remain; a repeated parallel run gets a busy error/is queued with no
   races.
5. Read-only (`mcp --read-only` and a window with `Access::Read`): `plugin_script_list` works;
   `plugin_script_run` cannot modify the model (error/rollback), a purely reading script returns
   a report; `files`/`net`/`update` permissions and the plugin quota are respected.
6. Host tests (when the user allows running them) cover items 1–5 and pass;
   `cargo fmt --check`, `cargo clippy` (without `--all-targets`), `cargo check` — no warnings.
   `cargo build` and tests are not run within this task without a direct request from the user.
7. Documentation is updated; the build/behaviour of existing plugins is not broken.

---

## 5. Questions to clarify before implementation (if needed)

- Is a separate MCP command needed for `check` of embedded scripts that have no Check action in
  the panel (currently they can be checked via the generic `execute` command
  `plugin:bimcraft-scripts:check_script`), or is the action from the row enough?
- Does the MCP interface need streaming progress / a separate cancel tool, or are the final
  response, logs and cancellation by closing the connection/window enough?
- Should `plugin_script_run` support running debug scripts from a folder without a row in the
  catalog (`source`), or does the generic `execute` with `plugin:bimcraft-scripts:run` remain
  for a raw source?
