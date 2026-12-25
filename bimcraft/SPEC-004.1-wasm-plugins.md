# SPEC-004.1. BIMCraft WASM plug-ins: sandbox, host ABI, dynamic command registry, in-app manager, and SDK

Status: **implemented; merged in PR [#256](https://github.com/IPedrax/BIMCraft/pull/256) on 2026-11-09** (the review fixes — `ТЗ-004.2-плагины-wasm-permission.md` — went into the same PR; sections 2.1–2.4 are historical background)
Date: 2026-11-02
Updated: 2026-12-06, checked against `main` @ `f902289`
Project: BIMCraft — Rust, `crates/core`, `crates/plugin`, `crates/plugin-sdk`, `crates/ui-egui` (repository `IPedrax/BIMCraft`)
Task type: the WASM plug-in platform (epic ENG-01), phases 0–3: host ABI, dynamic commands, sandbox, interface, SDK.

Source: PR [#256](https://github.com/IPedrax/BIMCraft/pull/256) "Plugins in WASM: sandbox, host ABI, dynamic commands, plugin window, ribbon tabs and SDK", merge commit `59e2ff4`.

> This document is the updated English translation of `ТЗ-004.1-плагины-wasm.md`; it supersedes `SPEC-004-wasm-plugins.md`. Keep the Russian and English files in sync when either changes.

## 1. Context

Idea **ENG-01 "Plug-ins in WASM"** from `BIMCraft/IDEAS.md` (line 378): third-party extensions run
sandboxed and reach the application through commands and queries only, so a plug-in cannot crash the
app and cannot reach the disk or the network without permission. It also says: "commands are the
API" — the commands already are the public API, which is what makes the task feasible. In IDEAS the
difficulty is rated **5 ("epic, several months")** and the value is the highest (●●●).

This specification breaks the epic into workable phases with checkable acceptance criteria. The task
**is not in the ROADMAP** — it lives in the idea pool; this document turns it into a plan of work.

**Amendment, 2 November 2026** (dansity's advice in
[discussion #157](https://github.com/IPedrax/BIMCraft/discussions/157)): instead of one more
hardcoded "Addins" tab, **the tab belongs to the plug-in itself** — every tab is declared in the
manifest, the way Revit does it, so users are not confused by several similar tabs. The advice is
incorporated in sections 3 and 4.1, task 7, the acceptance criteria and the pitfalls.

Why it matters:

- **For the user** — automation of their own practice (calculations, project-specific element kinds,
  corporate checks) without waiting for a feature to land in the product.
- **For an agent** — the ability to build and plug in an extension for the task at hand while working.
- **For the project** — an outer extension contour instead of a growing core: everything that is
  "for one user" moves into a plug-in.

What **does not change**: the `.bimcraft` file format, the model, the command system, undo, and the
repository rules (`BIMCraft/CLAUDE.md`): a UI-free core, everything through commands, validation in
one place, tests before code, no `unsafe` and no panics, clean room.

## 2. What the code already has (facts from study)

*Below is the state before the implementation; it is kept as historical background. The current check is in 2.6.*

These facts are the foundation for the design. Nothing listed here needs to be rebuilt; the design
must build on it.

### 2.1. The core and the commands (`BIMCraft/crates/core`)

- `engine.rs:12` — the command runner type: a plain function of a session and JSON parameters,
  returning JSON or an error text. A plug-in cannot use this type directly (it is static), but the
  host will call the very same `Session::execute`.
- `engine.rs:14–29` — the command struct. Every text field is a **static string with a
  'static lifetime** (`&'static str`): id, label, parameter docs, menu path; plus a static function
  pointer and the undoable flag. **This is the main technical blocker**: a plug-in's commands live
  in a loaded module and cannot be static.
- `engine.rs:109–121` — the static list of all commands, the lookup over it, and the catalog agents
  read (JSON with id, label, aliases, params and menu path). The catalog is a free function that
  knows nothing about a session.
- `commands.rs:53` — the static list itself: about 180 commands initialised at compile time through
  const constructors (`edit`, `other`).
- `engine.rs:165–220` — `Session::execute`: command lookup, panic catching, model rollback on any
  failure, intermediate validation, library sync, constraint keeping, whole-model check.
  **Any call that goes through execute is already safe by default** — a plug-in gets this
  protection for free.
- `engine.rs:235–257` — text scripts: line-by-line command runs, stopping at the first failing line;
  atomic mode — one transaction for the whole script. This is a ready-made example of how a batch
  call becomes a single undo step.
- `engine.rs:263` — the transaction: grouping any commands into one history step with a full rollback
  on failure. **The step label is also a static string** (`Step.label`, `engine.rs:17`): a plug-in
  needs a dynamic label — a second blocker of the same class.
- `engine.rs:329+` — undo/redo over history steps; the steps are shown in the interface and returned
  to agents.
- `model.rs:48–65` — limit constants (coordinates, text, points) that any input must obey;
  `tests.rs:1781` — a test that sweeps **every** command with hostile parameters: no panic, no model
  corruption. New commands (plug-in ones included) must fit the same discipline.

### 2.2. Paths for external calls

- `bridge.rs` — the window control protocol: "execute a command", "run a script" and other
  operations, with a line length cap (16 MB). The protocol is hostile by construction: the input is
  untrusted data.
- `ui-egui/src/control.rs` — the control port: binds only to this machine's address, requires a token
  in the first line, caps connections and per-frame requests; a request runs on the window's frame as
  a command from a button. **The model "an external call = a command in the window's session" already
  works** — plug-ins join the same path.
- `apps/bimcraft-cli/src/mcp.rs` — the MCP tools: execute commands, scripts, command catalog, model
  queries, schedules, render, file operations. A plug-in that registers commands **automatically
  becomes available to agents** through the existing execute tool.
- `apps/bimcraft-cli/src/main.rs` — the CLI: `run`, `info`, `convert`, `mcp`. The same principle:
  everything goes through `Session::execute`.

### 2.3. User data and settings

- `favorites.rs:55–70` — a ready-made pattern for user data: an environment override
  (`BIMCRAFT_FAVORITES`), otherwise the user's configuration folder (on Linux `XDG_CONFIG_HOME` or
  `~/.config` with a `bimcraft` folder, on Windows `%APPDATA%\BIMCraft`, on macOS
  `~/Library/Application Support/BIMCraft`), with a size cap and content validation on read.
  **The plug-ins folder must follow the same pattern.**

### 2.4. Repository rules that apply to this task

- Panics, `unwrap`, `expect`, `todo`, `unimplemented`, `unreachable` and `unsafe` are forbidden
  (workspace lints). Input (files, params, messages from agents) is hostile: caps, checks, rollbacks.
- Everything new is a command or a command parameter, with a failing test first.
- The core depends on no UI toolkit; the UI is thin and changes the model only through commands.
- Interface strings go through the localization machinery with translations; command texts stay
  English — agents read them.
- A feature's detail lives in `docs/areas/<area>.md` and in the `CLAUDE.md` module map; when done,
  the idea row is removed from `IDEAS.md` and a description is added to `README.md`.
- Checks before finishing: formatting, lints and tests on all platforms.
- CI and packages: Windows, Linux (AppImage, Flatpak, deb, rpm, Arch, tarball, riscv64) and macOS.
  **Any new dependency must build on all of these targets.**

### 2.5. Where the ROADMAP overlaps

- Python bindings (0.8) — a separate initiative; it neither replaces plug-ins nor should block them.
- The agent server attached to a running window (0.6) — already there (the control port).
- Change notifications (which elements a command touched) are deferred in the ROADMAP;
  **reactive plug-ins ("run after every command") must not be built before them** — see section 3.

### 2.6. Check against the current code (2026-12-06)

*Below is the state after the implementation. Sections 2.1–2.4 describe the state before it.*

All phases 0–3 and tasks 1–10 were closed by PR #256 (merge `59e2ff4`, 2026-11-09). The maintainer's
review fixes — `ТЗ-004.2-плагины-wasm-permission.md` — went into the same PR (commits `137ce13`,
`d7efa97` and others) and changed part of the original wording; see below.

- **Runtime and limits.** `wasmi` 2.0.0 (MIT OR Apache-2.0), pure Rust; `crates/plugin/src/runtime.rs`.
  Current constants: 64 MB of memory, 20 M fuel (≈1 s), 5 s of wall time, 1000 commands per call,
  a 16 MB reply, a 4096-character log line; a 16 MB module, a 1 MB manifest, up to 256 functions
  (`manifest.rs`). Measurements: `bimcraft-cli` is 33,121,456 bytes, of which `wasmi`/`wasmparser`
  are ≈1.15 MB (`docs/areas/plugins.md`).
- **Command registry.** `engine::ExternalCommand`, `Session::register`, `external`, `catalog`,
  `unregister_plugin`, `execute_external` (`crates/core/src/engine.rs`); the catalog marks the
  plug-in's commands, and the static list and the behaviour without plug-ins are unchanged.
- **Folder and manifests.** `BIMCRAFT_PLUGINS` (an empty value = disabled) or `plugins` beside
  `favorites.json`; a missing folder is normal. The manifest is strict (`deny_unknown_fields`),
  `abi` 1 or 2, functions, tabs/panels, permissions; one broken plug-in does not affect the others.
- **UI.** Manage > Plugins: the list, status, log, Refresh, Enable/Disable, granting and revoking
  `files`; `Tab::Plugin` tabs and the common Plugins section; execution through `Session::execute`.
- **SDK and example.** `crates/plugin-sdk` (`execute`, `note`, `info_log`, `host_info`, `export!`);
  the example is `crates/plugin/tests/sample-plugin`, built by CI and run by the integration test.
- **CLI/MCP.** Plug-ins are read at CLI and MCP start; their commands appear in the catalog marked
  with the plug-in (`plugin:<id>:<function>`); the window answers the catalog over the bridge
  (`{"op": "catalog"}`).
- **Documentation.** `docs/areas/plugins.md`, `README.md`, `CLAUDE.md`, `NOTICE` (wasmi), and a CI
  step that builds the WASM fixture.

Differences between the current behaviour and the original text of the spec:

1. **The user grants `files`, not the manifest.** Following the review (ТЗ-004.2),
   `permissions: ["files"]` is only a request; the permission is off by default, is granted in
   Manage > Plugins and is kept in `state.json` (`crates/plugin/src/lib.rs:415–446`). The host checks
   it before the call (`runtime.rs:368`); without it a file command is refused and the file dialog
   does not open. This replaces the literal reading of 4.5 and task 5.
2. **File commands are marked in the core.** `engine::touches_files` (`engine.rs:270`) determines a
   command's file effect and its parameters; the catalog shows the mark; the plug-in crate keeps no
   list of names.
3. **The sample plug-in moved.** The `plugins/area-summary` folder was removed by the same review:
   the example became the test fixture `crates/plugin/tests/sample-plugin`. There is no user-facing
   example in the repository — authors use `docs/areas/plugins.md`. This is a deliberate change to
   task 9, not an omission.
4. **ABI 2 in the code means panels and forms.** PR #614 (ТЗ-020) added `abi: 2`, declarative panels
   and parameter forms; `ABI = 2`, `SUPPORTED = [1, 2]`, and ABI 1 plug-ins keep working without a
   rebuild. This has nothing to do with the "ABI v2" of section 11.
5. **`net` and file access through host functions are not implemented.** `PERMISSIONS = ["files"]`;
   neither the `net` permission nor the folder-access levels (11.7) exist in the code — section 11
   remains a perspective, and its working name "ABI v2" now conflicts with the actual ABI 2 (see
   item 4).
6. **Plug-in reports.** PR #508 (ТЗ-018) added showing a Markdown report from a function's answer in
   the report window; this is a UI extension outside the scope of 004.1.
7. **`IDEAS.md` is gone.** Task 10's item about updating the ENG-01 row does not apply: the file is
   not in the current repository, and the idea was closed with the epic.

The `.bimcraft` format has not changed; without plug-ins the behaviour, catalog and errors stay as
before.

## 3. Goal and boundaries

**Goal.** The user drops a WASM module file with a manifest into the plug-ins folder — the
application picks it up, shows the plug-in's commands in the catalog for agents and (in phase 2) in
the interface; the plug-in's commands run in a sandbox with no disk or network access, with time and
memory limits, correct undo, and no way to crash the application.

**Out of scope for this specification:**

- Installing plug-ins from the internet, a marketplace, signing and updates. A plug-in is placed
  into the folder by hand (like favorites files).
- A plug-in's own UI: arbitrary dialogs, widgets and buttons on the canvas. A plug-in only
  **declares** the ribbon structure (tab, panel, label, order) in the manifest, registers commands
  and runs queries — the application draws everything.
- Reactive plug-in events ("after a command", "on selection") — until change notifications land in
  the ROADMAP.
- Storing plug-in data inside the `.bimcraft` project file.
- Plug-ins in Python or other languages (a separate specification if it ever comes up).
- Porting the core to the browser (idea ENG-02) — independent of this task and must not be blocked
  by it.

## 4. Overall architecture

### 4.1. What a plug-in consists of

**A plug-in** is a folder (or a single file) in the user's plug-ins folder:

1. **A WASM module** — the plug-in's code compiled into WebAssembly bytecode for the interpreter.
   The module file has a size cap (a constant, 16 MB by default).
2. **A manifest** — a JSON description file:
   - the plug-in's stable identifier (Latin letters, no spaces) and version;
   - a name and a short description for the catalog and the interface;
   - the **host ABI version** — the contract of calls (see 4.3); an incompatible version means
     refusal at load time with a clear message;
   - the list of **functions** the plug-in exposes: identifier, label, description, JSON schema of
     the parameters (modelled on the command docs in the catalog);
   - a **ribbon declaration** per function — where it lands: tab name, panel, label and order
     (the fields `tab`, `panel`, `label`, `order`; see task 7): the tab belongs to the plug-in,
     the application draws it;
   - **permissions** (see 4.5);
   - human-facing details: author, licence, link (never executed).

The manifest and the module are **untrusted data**: they are validated before any run, sizes are
capped, and their content is never executed natively (see the pitfalls, section 7).

### 4.2. Where the plug-in code lives

- **The core (`crates/core`) learns nothing about WASM.** It gains one minimal capability: a
  dynamic registry of external commands (see task 2). This keeps the "core has no UI" rule and lets
  the runtime be attached in the CLI, the desktop and the agent server alike.
- **A new separate crate** (for example `crates/plugin`, the `bimcraft-plugin` package) depends on
  the core and holds: reading the plug-ins folder, manifest parsing and validation, the WASM runtime
  itself, the bridge "plug-in function ↔ Session::execute", the limits and the log. A separate crate
  isolates the runtime dependency (its weight and licence) and keeps CI simple.
- **Consumers of the crate**: the CLI and the agent server (load at startup), the desktop (load at
  startup, on a thread, without delaying the first frame — modelled on the update check), tests.

### 4.3. Host ABI: the "plug-in ↔ application" contract

The minimal set of functions the application provides to a plug-in (version 1). All of them are
JSON in, JSON out; any failure comes back as a call result, never as a crash:

1. **Run a command** — command id plus its JSON parameters → JSON result or error. This is exactly
   what `Session::execute` does: the plug-in gets rollback, validation and panic protection for
   free.
2. **Write to the log** — a level (info, warning, error) plus text. The log is visible in the
   interface (the plug-ins window) and in CLI/agent output.
3. **Host information** — application version, ABI version, units (millimetres), project
   identifier. Read-only.

What is **not** in ABI version 1: file system access, network, clocks, environment variables,
arbitrary UI calls, plug-in data storage (deferred — it needs a disk permission, see 4.5). Network
access and secure script delivery are described as a **perspective** in section 11 (ABI v2): the
extension points are laid into this contract now so that it does not have to be reworked later.

**Memory protocol**: the guest exports allocation and deallocation functions; the host writes the
input JSON there and reads the output back. The format is fixed by the ABI documentation and covered
by compatibility tests.

### 4.4. Sandbox and limits

- The runtime executes the module **with no system functions provided**: the guest has no files, no
  network, no clock, no access to the application's memory. Reaching them is impossible in principle
  (the host never exports them), rather than forbidden after an attempt.
- **Memory limit** for the guest (a constant, 64 MB by default).
- **Time/computation limit** per plug-in function call (fuel or epochs — implementation's choice,
  see task 1). Defaults: 1 second of CPU time, 5 seconds of wall time. Exceeding it → a call error,
  the application survives.
- **Command count limit** per plug-in function call (1000 by default) — protection against a
  "command storm", since every command validates the whole model.
- **Response size limit** for the plug-in (16 MB by default — same as the bridge line cap).
- A guest trap, an exceeded limit, invalid JSON from the guest — all of these are a **call error with
  a message in the log**, never an application crash.
- A plug-in function call runs **in one transaction** (see task 4): either the whole effect of one
  undo step, or nothing.

### 4.5. Permissions

A simple, human-readable model:

- By default a plug-in may **read the model** (queries and read-only commands) and **change the
  model with commands** — because the sandbox already closes the disk and the network.
- **Explicit permissions** in the manifest are needed only for commands that leave the model:
  - `files` — commands that read and write files (`save`, `export`, `open`, `new`, imports).
    Without the permission such calls are refused with "the plug-in was not granted files".
- A missing or unknown permission → refusal at load time (strict checking, like unknown keys in
  command params).
- The permission check runs in the host **before** `execute`, never trusted to the guest.
- In version 2 this same `files` permission extends from commands to **host functions that read
  and write data** (see 11.7); consent for specific folders is granted separately from the
  manifest declaration and is visible in the plug-ins window.

> **Update 2026-12-06.** The model was refined by the review of PR #256 (ТЗ-004.2): `files` in the
> manifest is only a request. The permission is off by default and is granted by the user in
> Manage > Plugins; it is kept in `state.json`; without it a file command is refused by the host
> before the call. See 2.6.

### 4.6. The plug-ins folder

- Path: the environment variable `BIMCRAFT_PLUGINS` (an empty value = disabled), otherwise a
  `plugins` subfolder in the same user configuration folder that holds favorites (see 2.3).
- A missing folder is the normal case (no plug-ins), not an error.
- A broken plug-in (bad manifest, unsupported ABI, module load error) **does not affect the
  others**: it is skipped, the error goes to the log and to the plug-ins window.
- Plug-ins switched off and the permissions they were granted are kept in `state.json` in the
  plug-ins folder (`disabled`, `permissions`); the older `disabled.json` is read when `state.json`
  does not exist yet.

## 5. Tasks (by phase)

Each phase ships separately and leaves the product working. The order is binding.

> **Update 2026-12-06.** All phases 0–3 and tasks 1–10 were closed by PR #256; below is the original
> statement. The changes to permissions (task 5) and the example (task 9) are in 2.6.

### Phase 0. A prototype without any UI (difficulty: small, days)

**Goal.** Prove that a WASM module executes and reaches the application's commands.

- Attach a runtime (a preliminary pick per the criteria of task 1) in a new crate.
- Implement host ABI version 1 (functions 1–3 of 4.3) with the limits of 4.4.
- Load a single module file and its manifest from a path passed directly (the folder comes in
  phase 1).
- A minimal test plug-in: one function that calls one read command and returns its result.

**Acceptance.** A test command "run plug-in function X" returns JSON produced through
`Session::execute`; a panic, an infinite loop and a guest trap produce an error rather than a crash
(a test for each of the three).

### Phase 1. The dynamic registry and the plug-ins folder (difficulty: medium, 1–2 weeks)

**Task 1. Choosing and embedding the runtime.**

- Choice criteria (record the decision in the area documentation):
  1. Licence compatible with MIT/Apache and the clean-room rules;
  2. Builds on every CI target, including riscv64 and Flatpak;
  3. Has a memory cap and a way to stop a hung program (fuel or epochs);
  4. Acceptable binary size increase — measure it and write the number into the docs;
  5. No `unsafe` in the integration's own code (workspace lints forbid it).
- Candidates to compare: **wasmi** (pure Rust, small, an interpreter) and **wasmtime** (fast,
  mature, heavier). The decision is made by measurement, not by guess.

**Task 2. A dynamic registry of external commands in the core.**

The problem (see 2.1): a command is entirely static, the runner is a static pointer, lookup and
catalog are free functions over a static list. What is required:

- The core gains a way to register an **external command** with dynamic texts (id, label,
  parameter docs, menu path) and a runner that can call a plug-in (a closure or a reference to a
  plug-in instance — not a static function).
- **The registry belongs to the session, not the process**: a static global list would break
  parallel tests and let state "leak" between sessions. In `execute`, lookup goes first over the
  static list, then over the session's registry.
- The catalog for agents widens: the catalog command includes the session's external commands and
  marks them with their plug-in (a field such as `plugin`). CLI and MCP receive plug-in commands
  through the existing tools with no new tool cards.
- **Existing behaviour does not change**: with no plug-ins, the catalog, lookup and the "unknown
  command" error are identical to today's (a non-change test).
- A decision on the undo step label: a step made by an external command gets a dynamic label (for
  example "Plug-in: …") — which means the step label type and the transaction parameter move to an
  owning string (see pitfall 7.1).

**Task 3. The plug-ins folder and manifests.**

- Reading the folder by the rules of 4.6: environment variable, configuration folder, a missing
  folder is normal.
- Strict manifest validation: required fields, formats, size caps, ABI version, unknown permissions
  — refusal naming exactly what is wrong (modelled on command errors: field, expectation,
  suggestion).
- One broken plug-in does not affect the others; the log records every refusal.
- Loading at startup of the CLI, the agent server and the desktop (in the desktop — on a thread,
  without delaying the first frame).

**Phase 1 acceptance.** With a plug-in in the folder: its function runs through the CLI and through
MCP (via the existing execute tool), its commands are visible in the catalog marked with the
plug-in; without plug-ins the behaviour matches today's (all existing tests green); a broken
plug-in produces a log entry and does not affect the others.

### Phase 2. Undo, permissions, interface (difficulty: medium, 1–2 weeks)

**Task 4. One transaction per plug-in call.**

- One plug-in function call = one transaction = one undo step with a dynamic label.
- Read-only commands (non-undoable) create no history step, as today.
- A failure in the middle of a call (the plug-in's own command failed) rolls back the whole call:
  the model and the history do not change.
- Check: after a failed call, the number of history steps and the model match the state before the
  call.

**Task 5. Permissions.**

- The mechanism of 4.5: a file-affecting command without the `files` permission is refused by the
  host **before** the call, with a message in the log.
- Unknown permissions → refusal at load time.
- Tests: a plug-in without the permission cannot save a file; with it, it can.

**Task 6. A plug-ins window in the interface.**

- An entry point modelled on the existing Manage windows: the list of loaded plug-ins — name,
  version, author, status (loaded / disabled / failed and why), enable/disable buttons, a scrollable
  message log.
- Reload the folder with a "Refresh" button, no restart needed.
- Window strings go through the localization machinery (translation records, `cargo i18n update`).
  The plug-in's own strings (its labels and descriptions) are not translated — they are its data.
- A disabled plug-in: its commands are not registered on the next load; an already open project is
  untouched (plug-ins are never written into the project file).

**Task 7. Plug-in tabs in the ribbon (on dansity's advice in discussion #157).**

Instead of one more hardcoded "Addins" tab — an open area: **the tab belongs to the plug-in**, the
application only provides the frame (the way Revit does it). What is required:

- The manifest declares the structure: tab name, panel, label and order for each function (the
  fields `tab`, `panel`, `label`, `order`, see 4.1). The plug-in draws nothing — it describes, the
  application builds.
- The ribbon's list of tabs becomes dynamic: the static tabs stay where they are, plug-in tabs come
  after them (the exact placement to be agreed with the author of PyAddins, #172).
- A plug-in that declares no tab gets **one shared "Plug-ins" section** — so installs do not litter
  the ribbon with one empty tab each.
- A tab with no enabled command at all is not drawn; a disabled plug-in's tab disappears as soon as
  the folder is re-read.
- Rendering goes **through the existing ribbon code** (it already folds panels to fit the window);
  no second layout path. Buttons in the first version carry labels, no icons (icons come later,
  through a limited set of glyphs in the manifest).
- Tab and panel labels are plug-in data and are **not translated** (the same decision PyAddins
  makes for script strings); everything the app adds around them (tooltips, errors) goes through
  the translation catalogs.
- Execution goes through the same `Session::execute`.
- Coordinate with PyAddins (#172): scripts could declare `tab`/`panel` the same way — then the
  application has **one** open-tab mechanism instead of two parallel ones.

**Phase 2 acceptance.** A failed plug-in call leaves neither a step nor a change; a successful one
leaves a single undo step that rolls back everything; the window shows the plug-ins and the log; a
disabled plug-in loses both its ribbon tab and its catalog entries; window strings are translated.

### Phase 3. SDK, documentation, sample (difficulty: medium, 1–2 weeks)

**Task 8. The guest SDK.**

- A separate small crate for plug-in authors (built for the module target): typed host calls, JSON
  parameter parsing, macros or functions to describe a plug-in's functions in the manifest, a
  manifest template.
- The SDK does not require installing the application's whole toolchain — only a compiler and this
  crate.
- Compatibility checking: an SDK of one version works with a host of the matching ABI version; a
  mismatch is refused with a clear message.

**Task 9. A sample plug-in in the repository.**

> **Update 2026-12-06.** In the current code the example is the test fixture
> `crates/plugin/tests/sample-plugin`; the `plugins/area-summary` folder was removed by the review
> of PR #256. There is no user-facing example; authors use `docs/areas/plugins.md` (see 2.6).

- One complete example (for example: a room area summary with a recalculation, or a corporate
  element check), built in CI into a module and run by an integration test.
- The example shows: the manifest, reading the model, changing the model with one command, the log,
  error handling.

**Task 10. Documentation.**

- `docs/areas/plugins.md`: the folder, the manifest, the ABI, the limits, permissions, the log, the
  restrictions (the boundaries of section 3), how to build a plug-in.
- A paragraph in the `CLAUDE.md` module map, a mention in `README.md`, removing/rewriting the
  ENG-01 row in `IDEAS.md` by that file's own rules.
- Translation records for the new interface strings.

**Phase 3 acceptance.** A new developer (or an agent), reading only the documentation and the
example, builds a plug-in and connects it; CI builds the example and runs it as a test.

## 6. Testing strategy

The repository's rule: a failing test first. For this task:

1. **Host tests without real guest code.** The bridge "plug-in function ↔ Session" is tested
   through a substituted runtime (a thin module-execution interface) — covering limits, rollbacks,
   permissions and the log.
2. **Tests on a real module.** Minimal valid WASM modules are committed as test data (our own code,
   bytes in the repository) — and they cover: a successful call, an infinite loop (the limit
   fires), a trap (an error, not a crash), memory exhaustion, an invalid answer.
3. **An integration test for the sample** — in phase 3, in CI.
4. **The existing order stays**: the hostile-parameters sweep, the command runs, formatting and
   lint checks, the build on all platforms.
5. **A binary size measurement** — recorded in the area documentation so the runtime decision stays
   verifiable.

## 7. Critical pitfalls (must be accounted for)

1. **Static strings everywhere.** Command ids and labels, undo step labels, menu paths, the
   transaction parameter — all of it lives "for the whole run of the program". A plug-in brings
   dynamic texts. These places need a deliberate move to owning strings (or a "static + dynamic"
   union) **without changing the behaviour** of existing commands: their errors, catalog and history
   must stay byte-for-byte identical.
2. **A static runner pointer.** A command is a function, not a closure. The plug-in command registry
   must use a different execution mechanism without breaking the const initialisation of the
   existing list.
3. **Global state is against the practice here.** The registry is part of the session, not a
   static: otherwise tests start affecting each other and two sessions share plug-ins.
4. **A guest panic is not a host panic.** Runtime traps are a call result handled as an error;
   separately verify that memory exhaustion and time overrun also become an error rather than an
   abort.
5. **Every command validates the whole model.** The per-call command count limit is mandatory:
   without it a plug-in issuing hundreds of commands turns one call into repeated whole-model checks
   and freezes the interface.
6. **A long plug-in in the UI frame.** A call in the desktop must not freeze the window: either the
   time limit is small, or the call runs outside the frame with state shown. Cancelling a running
   plug-in is out of scope for version 1, but a limit is mandatory.
7. **Undo and transaction labels** — see pitfall 1: an easy-to-miss separate edit that breaks the
   compilation in unexpected places.
8. **Dependency weight and targets.** The runtime is the first "heavy" dependency of the core in a
   long time: verify every package (including riscv64 and networkless Flatpak), the installer size
   and the CI build time; record the measurements in the documentation.
9. **Licence and clean room.** The dependency is a public library (that is allowed, as with acadrust
   and rvt-rs), but its licence must fit MIT/Apache; no copying of third-party code into the
   project.
10. **Untrusted bytes.** The manifest and the module are validated before any run: sizes, format,
    ABI version, unknown fields — refuse. No system functions are ever enabled for the guest.
11. **Strings and translations.** New interface strings go through localization and the translation
    catalogs; command texts and the command log stay English (agents read them). Check both UI
    themes and long names in the plug-ins window.
12. **Documentation layers.** New detail goes to `docs/areas/plugins.md` and the module map;
    `CLAUDE.md` gets only a map line. The "layered docs" rule applies to this specification too.
13. **A closed list of ribbon tabs.** The tabs are a static enumerated type today with a fixed
    order and stored state (the active tab, folded panels). Dynamic tabs mean changing that type
    everywhere it is relied upon **without moving the existing tabs** (a test: the order of the
    static tabs is identical to today's). Plus a decision on where plug-in tabs sit and whose tab
    comes first — PyAddins' or a plug-in's; two parallel mechanisms (the one from #172 and the one
    from the plug-ins) are unacceptable — they must converge on a single manifest declaration.

## 8. Order of work and estimates

| #  | Phase / task                                   | Difficulty | Depends on | Payoff                                        |
|----|------------------------------------------------|------------|------------|-----------------------------------------------|
| 0  | Prototype: runtime + ABI + first plug-in        | small      | —          | the concept proven in days                    |
| 1  | Task 1: runtime choice (measure, decide)        | small      | 0          | a justified decision with numbers             |
| 1  | Task 2: dynamic registry in the core            | medium     | —          | the base for everything; the riskiest part    |
| 1  | Task 3: plug-ins folder and manifests           | small      | 1, 2       | a plug-in is picked up automatically          |
| 2  | Task 4: one transaction per call (undo)         | small      | 2          | the history is always correct                 |
| 2  | Task 5: permissions                             | small      | 2          | the disk is closed explicitly and checkably    |
| 2  | Task 6: plug-ins window and log                 | medium     | 3          | the user sees and controls it                 |
| 2  | Task 7: plug-in tabs in the ribbon             | medium     | 2, 6       | a plug-in gets its own tab, like in Revit      |
| 3  | Task 8: the guest SDK                           | medium     | 1          | writing plug-ins becomes comfortable          |
| 3  | Task 9: sample plug-in + CI                     | medium     | 8          | proof that "it works end to end"              |
| 3  | Task 10: documentation                          | small      | 6, 8, 9    | the task is delivered by the repository rules |

Tasks 2 and 4 are logically linked (both are about commands and history) and suit one delivery;
6 and 7 are one delivery (the interface); 8–10 are the closing delivery. Phase 0 is independent and
may go first, to test the runtime before any refactoring.

## 9. Acceptance criteria (overall, for the whole task)

1. A plug-in from the folder is picked up at startup; its functions are visible in the command
   catalog marked with the plug-in; they run through the CLI, MCP and (phase 2) the interface; its
   ribbon tab appears from the manifest declaration (or the shared "Plug-ins" section when the
   plug-in declares no tab) and disappears when the plug-in is disabled.
2. The sandbox is proven by tests: the module has no file or network access; an infinite loop, a
   trap, memory exhaustion and an invalid answer become a call error; the application and the
   session stay usable.
3. One plug-in call = one undo step; a failed call leaves neither a step nor a model change; reading
   creates no steps.
4. Permissions work: without `files` a file-writing command is refused by the host before the call.
5. A broken plug-in does not affect the others; every refusal is described in the log with a reason.
6. Without plug-ins the behaviour is indistinguishable from today's: command catalog, errors and
   history are identical (existing tests green).
7. All repository checks pass: formatting, lints, tests; the build and CI — on every target,
   including riscv64 and Flatpak.
8. Measurements: the binary size increase and the startup time are recorded in the area
   documentation.
9. The `.bimcraft` format is unchanged: old projects open with no warnings, and plug-ins are never
   written into the project file.
10. Documentation and sample are in place; the idea row in `IDEAS.md` is updated by that file's
    rules.

## 10. How to verify (sequence, no listings)

1. **Build and statics:** formatting, lints, workspace tests — the standard sequence from
   `CLAUDE.md` (the "Before you finish" section).
2. **Core tests:** the failing tests written before the code for every task of section 5; in
   particular the non-change of the catalog and the history when no plug-ins are present.
3. **Sandbox tests:** three scenarios on a real module — hanging (the limit fires), a trap (an
   error, the application survives), a file call without the permission (refused before the call).
4. **CLI:** put the sample plug-in into the folder, start a session, run its function as a command,
   run it as a regular command if it is registered; confirm the command list (catalog) holds
   plug-in entries marked as such.
5. **MCP:** the same through the existing execute tool — confirm an agent sees the plug-in with no
   new tools.
6. **Interface (phase 2):** open the plug-ins window, check the list, the log, disabling and
   enabling, the plug-in's tab appearing in and disappearing from the ribbon, its button running;
   take screenshots in both themes (per `docs/areas/looking-at-results.md`); check long tab names
   and the fallback for untranslated strings (English).
7. **Undo:** run a successful plug-in call — one history step with a dynamic label; undo it — the
   model came back; run a failed one — history and model unchanged.
8. **Measurement:** compare the binary size before and after and write the number into the
   documentation.

## 11. Perspective: ABI v2 — secure delivery of commercial scripts

This section **is not part of phases 0–3** and does not affect their acceptance. It describes the
target configuration the project will reach later — so that the mechanism is not lost and so that
the extension points are laid into ABI v1 from the start. The initiator is the owner of a
commercial script service (subscription model: authorisation, per-run limits, bans) who wants to
move that scheme onto BIMCraft without forking it.

> **Update 2026-12-06.** This section remains a perspective and is not implemented in the code.
> The actual ABI 2 means panels and forms (PR #614), not secure delivery; the `net` permission is
> unknown to the host. The working name "ABI v2" in this section should be read as historical.

### 11.1. The task and the boundary of protection

**Task:** the user fetches a commercial script from the server and runs it inside BIMCraft without
saving it to disk; meanwhile **an ordinary user cannot extract the script's content** as-is.

**Boundary of protection (state it plainly in the documentation):**

- client-side protection is a **barrier for the curious**, not a vault: the code runs on the user's
  machine, and a targeted attack (memory dump, interception) is always possible;
- the real protection of the commercial model is **server-side**: authorisation, per-run limits,
  bans, reports (all already present in the current client and unchanged);
- what protects against "unpacking by an ordinary user" is the absence of standard tools: Python
  code has plenty of them, bytecode of your own VM has none.

### 11.2. A hard condition: the language is not real Python on the client

A script cannot be hidden if it runs as Python: the interpreter needs the source or the standard
bytecode, and both lie in memory recognisably. Therefore **reading (compilation) of Python happens
on the server, and only protected bytecode of your own VM reaches the client.** Three possible
implementations:

| Option | What the author writes | What the client gets | Protection | Effort |
|---|---|---|---|---|
| 1. A Python interpreter inside the plug-in | real Python | source or standard bytecode | none | M, but pointless |
| **2. A Python subset → your own VM** | Python-like code | bytecode in an unknown format | maximum for the client | **L (recommended)** |
| 3. Full Python → your own VM | real Python | bytecode in an unknown format | maximum for the client | XL |

**Recommendation — option 2.** The author writes something familiar (variables, functions, loops,
conditions, BIMCraft command calls, JSON), the client receives VM bytecode with no standard
disassemblers. Effort is L because full Python is not needed: a script is a wrapper over the
command API, the language's magic (metaclasses, descriptors, coroutines) is not in demand. The
Python-like parser builds on existing AST parsers — what is translated is a ready-made parse of
the source, not a parser written from scratch. Option 3 (full Python) is deferred: the subset comes
first, the syntax grows as needed.

### 11.3. How it works

The data flow looks like this:

1. **The author** writes a script in Python-like syntax.
2. **The server (or the author's CI)** compiles it into bytecode of your VM, encrypts it (AES-GCM
   with a key derived from the client key — a port of the current scheme) and serves it to an
   authorised client on demand.
3. **The loader plug-in (Rust/WASM)** obtains the network permission, downloads the module,
   decrypts it in memory without writing a file and hands the bytecode to your own VM — all inside
   the sandbox.
4. **The VM runs the bytecode**, touching the model only through commands (like any plug-in); the
   result is JSON, the changes are a single undo step.
5. **Report and limit accounting** — the script/loader sends them to the server under the same
   rules as the current client.

### 11.4. What has to be added to the ABI (version 2)

Extension points that should already be laid into v1 (see 4.3) so that no rework is needed:

- **`net` — network access only through a host proxy.** The plug-in makes no sockets of its own:
  the host performs a request under an explicit manifest permission — with a **list of allowed
  hosts** (only the author's domains), a response size cap, a timeout and a call log in the
  plug-ins window. The model to copy is the existing updater (`crates/update`): capped,
  digest-checked, never run what failed a check.
- **The permission is visible.** The plug-ins window shows that the plug-in talks to a specific
  server; network calls land in the log.
- **`run_python` is not needed in this scheme.** Execution goes through your own VM inside the
  sandbox, with no delegation to PyAddins; the host function "run Python" stays a separate
  capability for trusted local scripts (#172), not part of secure delivery.
- **`files` — file access only through a host proxy.** Reading, writing and listing data on disk
  is performed by the host under the `files` permission; consent for specific folders is granted
  by the user, not by the manifest (see 11.7 for detail).
- **Dynamic module loading is not required** (unlike the "encrypted WASM module" option): the
  loader plug-in with the VM is installed once and only script bytecode updates — cheaper to
  agree on and simpler to test.

### 11.5. Agreement with the maintainer and repository rules

- The rule *"only the desktop phones home"* formally concerns BIMCraft's own code. Plug-ins with
  `net` are a plug-in action with the user's consent, visible in the interface; still, this must be
  **talked through separately** before work starts: granting plug-ins network access is a
  deliberate extension, not a workaround for the rule.
- The `net` proxy and any new host functions are agreed with the maintainer before the phase that
  implements them; until that agreement section 11 is a plan, not a commitment.
- Plug-in networking must not fight the tests: network calls happen only under the permission and
  only in integration tests with a mock host.

### 11.6. Estimates and order

| Step | Content | Effort | Depends on |
|---|---|---|---|
| 1 | Extension points in ABI v1 (slots for `net`, limits, log) | part of phase 1 | — |
| 2 | Agreeing the `net` proxy with the maintainer | outside the estimate | 11.5 |
| 3 | The `net` proxy (hosts, caps, timeout, log) | M | step 2 |
| 3b | Host functions for file access and folder consent (11.7) | M | step 3 |
| 4 | The Python-subset compiler → VM bytecode (server/CI) | L | — (can run in parallel) |
| 5 | The VM interpreter inside the loader plug-in | L | step 4 |
| 6 | Encryption/delivery, porting authorisation and reports | M | step 3 |
| 7 | Integration tests: the cycle "compile → deliver → run → undo" | M | steps 3–6 |

Total effort for the scheme — **L** (the compiler and the VM dominate), and steps 4–5 can proceed
before the agreement with the maintainer: they touch no BIMCraft code.

### 11.7. File access to data on the user's machine

The sandbox gives **no files by default** — that is its point. If a plug-in (or a script run by the
VM) needs data on disk, access goes **only through host functions** under the `files` permission:
the guest asks, the host checks and performs. There is no "open file system" for the guest in any
mode.

**Three levels of access:**

| Level | What is available | When granted |
|---|---|---|
| The plug-in's data folder | the plug-in's own folder in the user configuration (`plugins/data/<id>/`) | **by default**, no dialog |
| The project folder | the folder of the open `.bimcraft` project | by dialog, lazily |
| Folders chosen by the user | any directory the user has picked | by dialog, lazily |

The data folder is created on demand, isolated per plug-in and capped in total size. It is the only
place a plug-in writes to without asking.

**When to show the dialog (the key decision):**

- **Not at install time and not at plug-in load.** The `files` permission in the manifest is a
  declaration of capability, not consent. A plug-in that declares `files` but never touches files
  will never see the dialog: not everyone needs file access.
- **Lazily — at the moment of the first real operation** outside the data folder: the host returns
  "consent required", the interface shows the dialog, the operation waits for the answer, and the
  script gets a result or a refusal.
- **One dialog per folder root**, not per file: consent is remembered (plug-in + folder + mode
  "read" or "read and write") and lasts until revoked.
- **A path change** (the project moved, the user picked another folder) is a new root: consent is
  requested again, because consent is bound to a folder, not to "the project in general".
- **A refusal** is an operation error with a reason in the log; the script can catch it and carry on
  without the file.

**What the dialog contains:** the plug-in name, the exact path, the operation (read / read and
write), a human-readable reason (a manifest field), and the buttons "Allow once", "Allow for this
plug-in", "Deny".

**Revocation and visibility:** the plug-ins window has an access section: granted folders, mode, and
a "Revoke" button; every file operation lands in the log.

**Without an interface (CLI, MCP, agents):** there is no dialog, so the default is **refusal** with
the message "user consent required: grant access in the plug-ins window or with an explicit
command-line flag". There is never a silent grant.

**The combination with the network.** `files` + `net` is a data-exfiltration channel; therefore the
permissions are independent, granted and visible separately. For the commercial loader of 11.3 only
`net` is recommended, without `files`: reports go to the server, the disk is not needed.

**Host checks before execution:** path normalisation (no `..`, no symlinks escaping the root, no
system paths), a per-file size cap and a total per-call volume cap, a timeout, a log entry.
Everything — before the operation, not after.
