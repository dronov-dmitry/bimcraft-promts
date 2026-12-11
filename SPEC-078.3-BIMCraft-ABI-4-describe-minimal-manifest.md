# SPEC-078.3. BIMCraft: ABI 4 — the plugin describes itself, the installed `plugin.json` is minimal

- **Status:** task
- **Date:** 2026-12-11
- **Repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078` (host)
- **Related:**
  - `ТЗ-079.2-плагин-bimcraft-scripts-1.0.0-ABI-4.md` — plugin 1.0.0 and delivery;
  - `ТЗ-079.1-плагин-один-бюджет-и-прогресс.md` — plugin 0.9.x, ABI 3;
  - `ТЗ-078.2-BIMCraft-окно-settings-плагинов.md` — Settings window.
- **Type:** a new ABI capability on the host side. There is no backward compatibility with ABI 3 for the new plugin;
  old plugins work on the new host.

## 0. Rules

- Work in the real host repository at the path above.
- Code, comments and UI strings are English; documentation in `BIMCraft-078` is English
  (this spec is Russian).
- **Do not run `cargo build` or tests** without a direct user request; `cargo check` and `cargo clippy`
  (without `--all-targets`) are allowed.
- Do not change the behaviour of ABI 1–3.

## 1. Goal

1. The host accepts an installed ABI 4 `plugin.json` that contains only `id`, `version`, `name`, `abi`,
   `module`, `permissions`, `update` (if needed).
2. The Settings window, panels, functions and metadata are obtained by the host **from code** through a new
   `describe()` call at load time.
3. The host validates the answer with the same rules as the manifest, and builds the UI/commands.
4. Old plugins (ABI 1–3) load as before.

## 2. Current state

- `crates/plugin/src/manifest.rs`: `ABI = 3` (`:12`), `SUPPORTED = &[1, 2, 3]` (`:15`); `Manifest` holds
  `id/version/name/description/abi/module/author/license/link/permissions/update/icon/panels/settings/functions`
  (`:44-79`), `check()` — `:657`; `functions` is required (no `serde(default)`).
- `crates/plugin/src/runtime.rs`: exports of `memory`, `bimcraft_alloc`, `bimcraft_run` (`:68`); host functions
  (`:72`); `invoke_call` (`:267`); the call to `bimcraft_run` (`:368`).
- `crates/plugin-sdk/src/lib.rs`: `run` (`:281`) and the `export!` macro (`:338`) — a dispatcher by function name.
- `Plugins::load_from_with_module` (`crates/plugin/src/lib.rs:423`) reads the manifest, compiles the module,
  and registers functions/panels.

## 3. Part A. Host: ABI 4 and `describe()`

### A1. ABI 4 manifest

- `manifest::ABI = 4`, `SUPPORTED = &[1, 2, 3, 4]`.
- For `abi: 4`, only the following are allowed in `plugin.json`:
  `id`, `version`, `name`, `abi`, `module`, `permissions`, `update`.
- `functions`, `panels`, `settings`, `icon`, `description`, `author`, `license`, `link` are **forbidden**
  in an ABI 4 manifest — they come from `describe()`. The load error must say what to move into `describe`.
- Make `functions` in `Manifest` `#[serde(default)]`; for ABI ≤ 3 keep the requirement of a non-empty list
  (as now in effect), for ABI 4 it is empty until `describe`.
- `permissions` and `update` stay in the manifest: user consent and the updater key are needed before the plugin is called.

### A2. The `describe()` call

- The host calls **`bimcraft_run("describe", {})`** once when an ABI 4 module is loaded, before registering functions.
  No new export is needed; the plugin adds `"describe" => describe` to `export!`.
- The call runs **without a session**: `HostState.session = None`; model commands, files, update and scripts are
  unavailable. `info`/`log` work. A separate method `Runtime::describe(...)`.
- The budget is separate and small: e.g. `Limits { fuel: 50_000_000, commands: 0, profile: "describe" }`;
  `commands: 0` means any `execute` from `describe` is rejected. Memory/reply follow the usual limits.
- The answer is a JSON object:

```json
{
  "description": "…", "author": "…", "license": "…", "link": "…",
  "icon": "script",
  "settings": { "title": "…", "description": "…", "fields": [ … ], "scripts": { … } },
  "panels": [ … ],
  "functions": [ … ]
}
```

- All fields except `description`/`author`/`license`/`link`/`icon` are required. An unknown key is a rejection.
- The host checks the answer with the same rules as the manifest: `Settings::check`, `Panel`/`Widget` checks,
  `Function`/`params`, icons from `ICONS`, unique ids, limits (fields, rows, functions, widgets).
- After validation the fields from `describe` are merged into `Manifest` (or into a separate `Described` struct
  read by `register`/`panels`/`settings_of`), and `Manifest::check` for ABI 4 verifies the combined result.

### A3. Loading and errors

- `Plugins::load_from_with_module`: for `abi: 4`, after `Runtime::new` and before `register` — `describe`, validation,
  merge. Any error (no `describe`, not JSON, bad fields, limit) — `Broken` status with text, as with
  a broken manifest; the window does not crash, the panel does not appear.
- `describe` does not change the model, does not create an undo step and does not write files. Verify that `Session`
  is not involved.
- The answer is limited by `MAX_REPLY`; error texts are English.

### A4. Compatibility

- ABI 1–3: the path without `describe`, the manifest as now; there must be no regressions.
- ABI 4 on an ABI 3 host: the usual rejection `host ABI 4, this BIMCraft speaks ABI 1, 2 and 3: rebuild the plugin for it`.
- ABI 4 on an ABI 4 host without `describe` in the module: `the plugin of ABI 4 has no \`describe\` answer` (or the text
  from the guest), status `Broken`.

### A5. Documentation

`docs/areas/plugins.md`, `crates/plugin/CLAUDE.md`, `crates/plugin-sdk` (doc comment for `run`/`export!`):
ABI 4, the minimal manifest, `describe`, the absence of a session, the limit, errors, compatibility.

## 4. Definition of done

1. An ABI 4 host accepts a plugin whose `plugin.json` contains only `id/version/name/abi/module/permissions`
   (and `update` with `public_key`), calls `describe`, shows the Scripts panel, the Settings window with `mode`/`folder`,
   and registers all functions; `Run`/`Check`/`Run Script` work.
2. `describe` without a session: `execute`/files/update/scripts from it are rejected; the model does not change;
   there is no undo step.
3. A broken `describe` (not JSON, unknown key, bad id/icon/params, limits exceeded, no answer) —
   the plugin is in broken status with a clear text; the window does not crash.
4. ABI 1–3 plugins on an ABI 4 host work as before; ABI 4 on an ABI 3 host is rejected.
5. `cargo check`/`cargo clippy` pass in the host. Do not run tests without a direct request.

## 5. Order of work

1. Host: `ABI = 4`, manifest fields, `Runtime::describe`, validation and merge, errors, compatibility.
2. Host documentation.
3. Tests (if the user allows running them).

## 6. Risks and limitations

- `describe` is a new attack surface: validate everything, a small budget, no session, no panics.
- The UI contract becomes dynamic: a `describe` error = a plugin without UI; the message must be precise.
- `permissions`/`update` cannot be moved into `describe` without weakening consent/the updater.
- ABI 4 is a break: an old host will not load the new plugin. The user warning and the channel are
  in `ТЗ-079.2`; the host merely rejects ABI 4 on an old host with the standard message.
