# SPEC-078.16. BIMCraft: `host_id`, a protected clock and a plugin failure log for licence binding and telemetry

- **Status:** task
- **Date:** 2026-12-20
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (the `BIMCraft/` symlink in the working folder)
- **Consumer:** the `bimcraft-scripts` 1.4.0 plugin and the billing site —
  `ТЗ-079.16-плагин-ключ-привязанный-к-хосту-телеметрия-багов-и-заявки.md`
- **Related documents and code:**
  - `ТЗ-078.5-BIMCraft-ABI-5-сеть-и-хранилище-плагинов.md` — ABI 5: `net`,
    `storage_get/set/remove`, `instance_id`, limits and error codes;
  - `ТЗ-078.11-BIMCraft-запуск-скриптов-плагинов-через-MCP.md` — plugin function calls
    via the window, CLI and MCP;
  - `docs/areas/plugins.md` — the current ABI 1–5 description, `info`, sandboxes,
    call errors and the `net` permission;
  - `crates/plugin/src/runtime.rs` — `invoke_call`, `Failed`, `host_info`,
    `now_json`, limits, ABI 5 imports;
  - `crates/plugin/src/storage.rs` — the plugin's private storage and `instance_id`;
  - `crates/plugin/src/lib.rs` — the plugin list, `permission_granted`,
    `Plugins::load_online`;
  - `crates/ui-egui/src/plugins.rs` — Manage > Plugins, permission texts;
  - `crates/update/src/prefs.rs` — the BIMCraft user configuration path
    next to `favorites.json` / `update.json`.
- **Task type:** an **ABI 5 extension without changing the ABI number**: new fields in the
  `bimcraft.info` JSON, a reserved key in ABI 5 storage and refined `net` permission texts.
  Imports, exports, the `plugin.json` manifest, sandbox limits, the network and ABI 1–4
  behaviour do not change; old plugins ignore the new fields.

---

## 0. Working rules

- BIMCraft repository code, comments, error messages, logs and documentation
  (`docs/areas/plugins.md` and others) are **English**; this spec is Russian.
- **Do not run `cargo build` or tests** without a direct request from the user; `cargo check`,
  `cargo clippy` (without `--all-targets`), `cargo fmt` are allowed.
- Edits only in the real host repository
  `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`.
- Do not break: ABI 1–5, the set of 13 ABI 5 imports, manifest validation, the
  fuel/command/memory/time limits, the `files`/`update`/`net` permissions, the network
  allowlist, the CLI/MCP modes (no network), `instance_id` and the `storage.json` format.
- The new logic must not know about a specific plugin (no `bimcraft-scripts`, `license`,
  `run_script` in host code): only general ABI 5 rules.
- Secrets and personal data must not get into the new `info` fields or the failure log;
  command parameters, model/project content and script sources are not written.

---

## 1. Goal and scenarios

The host capabilities are needed for the new licence and telemetry model of the
`bimcraft-scripts` plugin (SPEC-079.16):

1. **Binding a licence to the host.** The licence key is bound on the server to the BIMCraft
   installation (`host_id`), not to the data folder of one plugin. Clearing the plugin's data,
   deleting, reinstalling or updating it does not change `host_id`; copying the plugin folder to
   another computer does not carry the binding over. The ABI 5 `instance_id` stays as it was and
   is not used for licence binding.
2. **A daily online check.** The plugin must not work if the last successful online key check
   was more than 24 hours ago. The host provides non-decreasing (protected against setting the
   system clock back) time, so that the offline window cannot be extended by changing the clock.
3. **Plugin failures the plugin itself cannot see.** Fuel exhaustion, a trap, a memory overrun,
   a batch timeout and an invalid module response are sandbox/host errors where the plugin code
   can no longer execute and send a report. The host writes a compact safe record of such a
   failure into the plugin's reserved storage key; the plugin picks it up on the next call and
   sends it to the site together with the telemetry.
4. **Backwards compatibility.** ABI 1–4 plugins and old ABI 5 plugins work as before; the new
   `info` fields are a JSON extension, and they ignore unknown keys.

Scenarios:

- **A. Binding and reinstalling the plugin.** The user activates the key in the plugin; the
  server binds it to `host_id`. The user presses "Clear plugin data" or deletes/reinstalls the
  plugin — `host_id` is the same, and after entering the same key the re-binding succeeds
  without a key change.
- **B. Copying the plugin folder.** The plugin folder with its storage was copied to another
  computer with another BIMCraft installation. There `host_id` is different; the plugin gets a
  binding refusal until the account performs an unbinding.
- **C. Changing the clock.** The user set the system clock back by a day while BIMCraft is
  running or after a restart (within the same OS boot). `info.now.unix` does not decrease and
  keeps growing monotonically; the plugin sees that the 24 hours without a successful check
  have expired and blocks itself.
- **D. A plugin failure.** A `run_script` call failed due to fuel exhaustion or a trap. The
  host writes a safe `host.errors` record into the plugin's storage; on the next successful
  call the plugin reads it, moves it into its diagnostics queue and later sends it to the site.
- **E. An old plugin.** An ABI 4/5 plugin unaware of the new fields keeps working; `describe`,
  panels, network, storage and updates are unaffected.

---

## 2. Current state (facts that must be respected)

| Place | Now | Consequence for the task |
|---|---|---|
| `storage.rs::instance_id` | 32 hex, stored in `<plugins>/.data/<id>/instance`; reset by "Clear plugin data" or deleting the folder; with a read-only disk — per session | This is a **plugin** identifier, not a host one; unsuitable for licence binding |
| `runtime.rs::host_info` / `now_json` | `now = {unix, text}` from the system clock (`jiff::ZonedDateTime::now()`) | Setting the system clock back decreases `unix`; the 24 h offline window can be bypassed |
| `runtime.rs::invoke_call` | A handler error `bimcraftError` (`Failed::said`) is separated from a sandbox halt (`Failed::halted`); `why` contains `it stopped at \`<command with parameters>\`` and a step trace | The raw error text contains command parameters/project data; it must not be written to the telemetry log; a safe summary is needed |
| `storage.rs::Store` | `storage.json`, string values, 64 KiB per plugin, 256 keys, 8 KiB per value, atomic writes | A reserved `host.errors` key (a JSON string value ≤ 8 KiB) can be added without a new schema |
| `docs/areas/plugins.md` | ABI 5: 13 imports, `info` extensions are declared as flag fields; `net` is a user permission | The new capabilities are shaped as an `info` extension and a reserved key; the ABI number does not change |
| `ui-egui/src/plugins.rs` | The `net` permission text describes only the plugin's network | It must be clarified that a plugin may need the network for a regular licence check |
| `crates/update/src/prefs.rs` | The BIMCraft user configuration path (`favorites.json`, `update.json`) | Store the host's `host.json` and `clock.json` here too |

---

## 3. Requirements

### 3.1. `host_id` — a stable identifier of the BIMCraft installation

1. **Format:** 32 lowercase characters `[0-9a-f]` (128 bits).
2. **Meaning:** a pseudonymous identifier of the BIMCraft installation on the machine/in the
   user configuration. It is not a secret and contains no email, user name, path, serial
   numbers or other personal data in clear form.
3. **Source and stability (by priority):**
   - if the platform provides a stable OS installation identifier (Linux
     `/etc/machine-id`, fallback `/var/lib/dbus/machine-id`; Windows
     `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid`; macOS `IOPlatformUUID`
     via an available system API), `host_id = hex(first 16 bytes of
     SHA-256("bimcraft-host-id-v1\0" + normalized OS identifier))`;
     the raw OS identifier is never exposed or logged;
   - otherwise — 128 random bits from the system RNG (`ring::rand`).
   - The value is cached in `<config>/host.json` (`{"v":1,"host_id":"...","source":"os-hash|random"}`);
     if `host.json` contains a valid `host_id`, that one is used, so the value does not depend
     on the availability of the OS identifier between versions.
   - Writing `host.json` is atomic (a temporary file next to it, then `rename`); the BIMCraft
     configuration folder is created if needed.
4. **Independent of plugins:** `host_id` is one per BIMCraft installation, is not stored in
   `<plugins>/.data/...`, and does not change with "Clear plugin data", deleting or updating
   any plugin, changing the `BIMCRAFT_PLUGINS` folder, or installing and removing other
   plugins.
5. **Configuration not writable.** If `host.json` cannot be written and no stable OS
   identifier is available, the host uses a random identifier for the session, writes one
   warning to the log and sets `host_binding: false` (see 3.2). In that state the plugin must
   not treat the binding as reliable.
6. **Where available:** `bimcraft.info` in all modes where plugins exist: window, CLI, MCP,
   `describe` (if `info` is called). No network is needed to compute it.
7. **`instance_id` does not change:** still 32 hex in `.data/<id>/instance`, generated and
   reset as before. The host does not replace it with `host_id`.

### 3.2. The `bimcraft.info` extension

The following fields are added to the `bimcraft.info` response JSON (old fields and their
types are preserved):

```json
{
  "host_id": "64f1c0de9a7b4e2d8c3f5a6b7d8e9f00",
  "host_binding": true,
  "trusted_clock": true,
  "plugin_failures": true,
  "now": {
    "unix": 1766160131,
    "text": "2026-12-20 12:02:11",
    "monotonic_ms": 184500
  }
}
```

- `host_id` — the string from 3.1; always present when the host can obtain it (normally
  always).
- `host_binding: true` — only if `host_id` is stable across restarts (saved in `host.json` or
  stably computed from the OS identifier). Otherwise `false` (or the field is absent).
- `trusted_clock: true` — only if the clock from 3.3 works with high-water mark persistence
  (see 3.3, item 5); otherwise `false`.
- `plugin_failures: true` — the failure log from 3.4 is enabled.
- `now.monotonic_ms` — a `u64` integer, milliseconds of the BIMCraft process's monotonic clock
  (from process start/available OS monotonic base), strictly non-decreasing, independent of
  system clock changes.
- `now.unix` and `now.text` — the **trusted effective time** from 3.3, not the system clock
  directly; `unix` is UTC seconds (integer), `text` is the effective time formatted in the
  local zone as before.

Old plugins read only `now.unix`/`now.text` and keep working; `unix` stays UTC seconds and
does not decrease.

### 3.3. A clock protected against being set back

1. **Non-decreasing.** `now.unix` (and `now.monotonic_ms`) never decrease: neither between
   `info` calls in one process, nor after a BIMCraft restart (within the saved mark and, if
   available, the same OS boot).
2. **System clock set back.** If the system clock was set back, the effective time does not
   decrease: it keeps advancing from the monotonic source (the process/OS monotonic clock)
   while the process runs, and does not fall below the saved high-water mark after a restart.
3. **System clock set forward.** If the system clock was set forward, the effective time
   follows the system time forward (does not lag behind real time) — this is safe for the
   daily limit.
4. **Persistence.** The high-water mark is stored in `<config>/clock.json`
   (e.g. `{"v":1,"high_water_unix_ms":1766160131000}`) with an atomic write. Update at least
   every 30 seconds while the mark grows and on a normal exit. If an OS boot identifier and
   monotonic uptime are available (Linux `/proc/sys/kernel/random/boot_id` + `/proc/uptime` or
   an OS equivalent), also save `boot_id` and `uptime_s`: with the same `boot_id`, time that
   passed while the application was closed is added to the mark even if the system clock was
   set back.
5. **The `trusted_clock` flag.** `true` if the mark was successfully read/created and can be
   written to `clock.json`; if the configuration is read-only — `false`, with one warning in
   the log. Within the process time is non-decreasing anyway.
6. **Implementation.** Possible without new external dependencies: `jiff` for system
   time/formatting, `std::time::Instant` for the process monotonic delta; if crates already
   wired into the workspace are used (`sysinfo`, etc.) — only if the weight does not grow and
   the dependency rules are not broken. Internal precision is milliseconds; externally `unix`
   is whole seconds (rounded down, never decreasing).
7. **Note on limits.** It is impossible to fully determine the real elapsed time with the
   computer off and the clock set back without an external time source; the requirement covers:
   (a) non-decreasing within a process, (b) an application restart in the same OS boot,
   (c) the saved high-water mark after a reboot. See the risks in section 7.

### 3.4. The plugin failure log (`host.errors`)

1. **When it is written.** On a call error of an ABI 5 plugin function, if the error was
   detected by the host/sandbox and the plugin code could not return `bimcraftError` itself:
   - `Failed::halted` (top-fuel, trap/panic, memory/tables, batch timeout, module/export start
     error, invalid/too large reply, etc.);
   - early call errors in `invoke_call` before/without a guest response (e.g. inability to set
     fuel, an internal host error).
   **Not written:** an error response of the plugin itself (`bimcraftError`, `Failed::said`),
   user cancellation (`cancelled`), ordinary validation errors of application commands inside
   the guest (they are returned to the plugin and are its errors).
2. **`kind` classification:** `fuel`, `trap`, `memory`, `timeout`, `module`, `reply`, `host`.
   Rules: fuel exhaustion → `fuel`; exceeding the 30 min batch time → `timeout`;
   memory/tables/growth limit → `memory`; missing/invalid export signature, module start →
   `module`; a reply that is not JSON/of the wrong shape/too large → `reply`; any other wasmi
   trap/panic and a general sandbox failure → `trap`; anything else internal → `host`.
   Classification is by stable features of `Failed`/wasmi messages; **not** by user
   parameters.
3. **A safe record.** An object per failure:

   ```json
   {
     "id": "hf_3f9a2c1b7d4e5061",
     "at": 1766160131,
     "function": "run_script",
     "kind": "fuel",
     "message": "all fuel consumed"
   }
   ```

   - `at` — the effective `info.now.unix` time (seconds).
   - `function` — the name of the plugin function that was called (≤ 64 characters; `""` if
     unknown).
   - `message` — a short English summary from a fixed vocabulary (≤ 200 characters), e.g.
     `"all fuel consumed"`, `"wasm trap"`, `"batch exceeded 30 min"`, `"reply is not JSON"`,
     `"module has no exported memory"`. It is **forbidden** to include the raw `why`, the
     `it stopped at ...` steps, command parameters, file names/paths, project/level names,
     model or plugin reply fragments. An acceptable generic wasmi error text is cleaned of
     backticked steps, paths and quoted data; when in doubt — only the fixed string for
     `kind`.
   - `id` — unique within the plugin (`hf_` + 16 hex; the host RNG or a monotonic
     counter + time).
4. **Where it is stored.** `<plugins>/.data/<plugin id>/storage.json`, key `host.errors`
   (the key format already allows it: `[a-z0-9._-]{1,64}`). The value is a JSON object
   string:

   ```json
   {"dropped": 0, "items": [ /* records from item 3, newest at the end */ ]}
   ```

   - The `host.errors` key is **reserved for the host**: the plugin may read it via
     `storage_get` and delete/clear it via `storage_remove`/`storage_set`, but must not use
     it for its own data (documented in `docs/areas/plugins.md`).
   - Capacity: at most 32 records and at most 8 KiB for the whole value (the storage value
     limit). On overflow the oldest records are removed and the `dropped` counter is
     incremented.
   - The write happens after the plugin call completes, through the same atomic `Store`
     mechanism (merging with the current `storage.json`, preserving all other keys and the
     total 64 KiB quota). If storage is unavailable, full, or the write fails — silently
     skip (one warning-level line in the host log), **without** changing or replacing the
     plugin call error.
   - Do not write a record for ABI 1–4 plugins (they have no storage) or if the plugin has no
     data folder.
5. **Plugin access.** Through the existing `bimcraft.storage_get("host.errors")` and
   `storage_remove("host.errors")`; no new imports. The plugin takes and clears the key
   itself (see SPEC-079.16). The host does not delete or overwrite the key otherwise than
   when adding a record.
6. **The `plugin_failures: true` flag** in `info` reports that the log is enabled.
7. **Logs and privacy.** The regular host log may record the fact of a write (plugin id,
   function, kind, size) without `message` data of the project; `storage.json` records
   contain no parameters, model, source code or paths.

### 3.5. The `net` permission and the Manage > Plugins interface

1. The behaviour of the `net` permission (off by default, granted/revoked in Manage >
   Plugins, host/method allowlist, limits, the `net_denied` refusal) does not change.
2. The text in the `net` permission row in Manage > Plugins is refined: in addition to the
   host list and the reachability warning, the meaning is added that some plugins use the
   network for a regular licence check (at least once a day); without the permission or
   without a connection such a plugin stops working. For example: `Some plugins need network
   access to verify their licence at least once a day. Without this permission or without a
   connection they stop working.`
3. There are no new permissions, no host-forced enabling of `net` and no host-enforced plugin
   blocking: the plugin decides whether it works.

### 3.6. Documentation and backwards compatibility

1. `docs/areas/plugins.md`, the ABI 5 section, is extended with:
   - the `info` fields: `host_id`, `host_binding`, `trusted_clock`, `plugin_failures`,
     `now.monotonic_ms` and the semantics of the trusted `now.unix/text`;
   - the reserved storage key `host.errors`, the record format, the 32/8 KiB limits and the
     rule "the host writes, the plugin reads/clears";
   - a clarification that `instance_id` remains the plugin identifier and `host_id` the
     BIMCraft installation one.
2. The ABI version stays `5`; `SUPPORTED = [1,2,3,4,5]`, `HOST` has the same 13 imports;
   `plugin.json` and `describe()` do not change.
3. ABI 1–4 get neither the new `info` fields as mandatory nor access to `host_id`/the log:
   they have no ABI 5 imports; `info` is ordinary JSON, the new keys may be present and old
   plugins ignore them. `storage`/`http`/`instance_id` remain unavailable to ABI 1–4.
4. Existing ABI tests and error wording are not weakened.

---

## 4. Tests (to write; run by the user's command)

Rust unit tests in `crates/plugin` (with fake clock/file system/storage, no real network):

1. `host_id`: 32 hex format; stability across repeated calls, a restart (a new instance with
   the same config), "Clear plugin data"/deleting the plugin folder, changing
   `BIMCRAFT_PLUGINS`; difference for different configs/OS ids; the `host.json` cache; a
   read-only config → `host_binding: false` and a warning; the raw OS identifier does not
   appear in `info`/logs.
2. Trusted clock: system clock set back by 1 day in the process → `now.unix` does not
   decrease and grows from the monotonic source; system clock forward → time follows
   forward; a restart after setting back → the value is not below `clock.json`; the same OS
   boot with growing uptime → the addition is accounted for; `monotonic_ms` is strictly
   non-decreasing; `text` matches the effective `unix`; a read-only `clock.json` →
   `trusted_clock: false`.
3. Failure log: a plugin call with fuel exhaustion / trap / memory overrun / timeout / broken
   JSON reply writes a record into `storage.json` under `host.errors` with `function`,
   `kind`, a short `message`; `message` has no command parameters, project names, paths or
   `it stopped at` steps; a plugin `bimcraftError` and cancellation are not written; the 33rd
   record evicts the oldest, `dropped` grows, the value is ≤ 8 KiB; the other storage keys
   and the 64 KiB quota are preserved; read-only/full storage does not change the original
   call error; an ABI 4 plugin writes nothing and does not crash.
4. `info`: the old fields (`app`, `version`, `abi`, `now.unix/text`, ...) are preserved; the
   new flags are present; the old ABI 5 test is not broken.

Manual verification (after the user builds it): window + CLI/MCP; a plugin with SPEC-079.16
sees `host_id`/`host_binding`/`trusted_clock`; after an artificial trap/fuel the next call
reads `host.errors`; `cli mcp` without network gets `info.host_id` and the same failure log.

---

## 5. Stages and acceptance criteria

### Stage 1. `host_id` and the trusted clock

1. 3.1–3.3 are implemented, together with the `host_binding`, `trusted_clock`,
   `now.monotonic_ms` flags and the trusted `now.unix/text`.
2. `host_id` does not depend on plugins and is saved in the host configuration.
3. The clock does not decrease when set back, on restart and (if OS data is available) in
   the same OS boot.
4. Old plugins and ABI 1–5 tests are not broken.

### Stage 2. Failure log and UI

1. 3.4 is implemented (writing `host.errors` on sandbox failures, limits, safe messages, no
   record for `bimcraftError`/cancellation).
2. The `net` text in Manage > Plugins is refined (3.5).
3. `docs/areas/plugins.md` is updated (3.6).
4. `cargo check`, `cargo clippy` (without `--all-targets`), `cargo fmt --check` are clean (the
   user runs the build/tests by their own rules).

### Acceptance criteria

- [ ] `bimcraft.info` contains a valid `host_id`, `host_binding`, `trusted_clock`,
      `plugin_failures`, `now.monotonic_ms`; `now.unix` is non-decreasing effective time.
- [ ] `host_id` is stable across clearing plugin data, reinstalling/updating the plugin,
      changing the plugins folder; it differs between installations/OS.
- [ ] Setting the system clock back does not decrease `now.unix`; after a restart and in the
      same OS boot the offline time is not reset.
- [ ] A sandbox failure (`fuel`/`trap`/`memory`/`timeout`/`module`/`reply`/`host`) leaves a
      safe record in `host.errors` (≤32 records, ≤8 KiB) without parameters or project data;
      `bimcraftError` and cancellation are not written; unavailable storage does not change
      the call error.
- [ ] The ABI remains 5, imports/manifest/limits/network/ABI 1–4 are unchanged;
      `docs/areas/plugins.md` is updated.
- [ ] The tests from section 4 are added (run by the user); the host version is bumped
      following the normal BIMCraft release procedure.

---

## 6. Out of scope

- Parsing or checking the licence key by the host; network requests to billing from the
  host; knowledge of the `bimcraft-scripts` plugin or its functions.
- A new ABI 6, new imports/exports, new manifest permissions.
- Storing the licence key in the host configuration or binding it by the host.
- Automatic network checks in CLI/MCP (there is still no network there).
- Host-enforced plugin blocking by licence — the plugin does that.
- Changing `instance_id`, the `storage.json` format, storage quotas,
  sandbox/network limits, the update mechanics or dialogs/panels.

---

## 7. Risks and limitations

- **Offline time with the computer off and the clock set back.** Without an external time
  source and after an OS reboot the exact real time is unavailable; the host closes the
  set-back (non-decreasing + high-water) and the same OS boot, but does not guarantee
  measuring the time a powered-off PC was off. A conscious limitation: local administration
  of the machine is not a DRM threat boundary; the key is a bearer secret, and the main
  protection is server-side binding, the 24-hour limit and revocation/reissue.
- **OS identifier.** On some systems reading it requires a platform API; when absent, a
  random `host_id` in `host.json` is used — copying the configuration to another machine
  carries that id over. Do not store or log the raw OS identifier.
- **A shared `host_id` per machine.** Different OS users of one machine may get the same
  `host_id`; the key is personal and tied to the account anyway. If per-OS-user
  separation is needed — a separate task.
- **Writing to plugin storage.** `host.errors` consumes the plugin's 64 KiB quota (up to
  8 KiB) and may fail to be written with read-only/full storage — telemetry failure must not
  affect the plugin's operation.
- **wasmi error classification.** wasmi texts may change when the dependency is updated;
  the classification must have a safe fallback `trap`/`host` and tests on the current
  messages.

---

## 8. File checklist

Edits (BIMCraft-078 repository):

- `crates/plugin/src/runtime.rs` — `info` fields, `now.monotonic_ms`, trusted time in
  `now`, writing a failure to `host.errors` in `invoke_call`/`Failed`, failure
  classification.
- `crates/plugin/src/storage.rs` — if needed, a helper for writing the reserved
  `host.errors` key with the 32/8 KiB limits (atomically, without losing other keys),
  reading/merging.
- New modules `crates/plugin/src/host_identity.rs` and `crates/plugin/src/clock.rs` (or an
  equivalent) — `host_id`, `host.json`, the trusted clock, `clock.json`.
- `crates/plugin/src/lib.rs` — access to the configuration path/`host_id`/clock for
  `Runtime`/`Call` if needed; ABI signatures preserved.
- `crates/ui-egui/src/plugins.rs` — the `net` permission text (3.5).
- `docs/areas/plugins.md` — ABI 5: the new `info` fields, `host.errors`, clock and
  `host_id` semantics.
- Tests in `crates/plugin` (`tests/` or `#[cfg(test)]`) per section 4.
