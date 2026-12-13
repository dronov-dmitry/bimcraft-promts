# SPEC-078.5. BIMCraft: ABI 5 — a plugin's network (`net`), its storage and `instance_id`

- **Status:** task
- **Date:** 2026-12-13
- **Repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078` (the symlink `BIMCraft/` in the plugin's
  working folder)
- **Related:**
  - `SPEC-079.4-the-plugin-pays-and-licenses-through-the-site.md` — the consumer: the `bimcraft-scripts` 1.3.0 plugin, the
    quota of 20 runs and the Pro subscription;
  - `SPEC-078.3` — ABI 4 and `describe()`; `SPEC-078.4` — a row's form is updated when its `fields` change;
  - `SPEC-006` — the self-update channel: the only network path plugins have today, built as "the host goes to the network,
    the guest sees neither a URL nor a socket";
  - `docs/areas/plugins.md` — the current description of ABI 1–4, the manifest, the sandbox and updates.
- **Type:** a new version of the host ABI. ABI 1–4 do not change; an ABI 5 plugin does not load on an old host, and ABI 1–4
  plugins work on the new host as before.

## 0. Rules

- Code, comments, error messages and logs are **English**; the repository's documentation is Russian.
- **Do not run `cargo build` or the tests** without the user's direct request. `cargo check`, `cargo clippy` (without
  `--all-targets`) and `cargo fmt` are allowed.
- Edit only in the host's real repository; `BIMCraft/` is a symlink, not a separate copy.
- Do not change the behaviour of ABI 1–4: neither imports, nor manifest checks, nor `state.json` for them.
- The network and the disk only in the desktop app, as with `update`: the CLI and the MCP server get no network.

## 1. Goal

1. A plugin of ABI 5 may call **pre-declared** HTTPS hosts with GET/POST — the subscription check and renewal in
   `bimcraft-scripts` 1.3.0 (SPEC-079.4) need exactly that.
2. A plugin of ABI 5 gets **private storage** (string keys, a quota) to count its 20 free runs a month and to cache the
   licence between calls and restarts.
3. A plugin of ABI 5 gets a **stable `instance_id`** of the installation, for reports and support.
4. All of it with the person's explicit consent, a host allowlist, size and time limits, and no arbitrary internet.
5. ABI 1–4, the update channel and the model sandbox do not change.

## 2. Why this is needed

`bimcraft-scripts` 1.3.0 sells a subscription and limits Free to twenty runs a month. Today:

- the guest **has no network**: `update_check`/`update_apply` reach the network themselves, but the URL comes only from the
  manifest, and the payload is a signed feed, not an arbitrary request;
- the guest **has no storage**: `settings` are values a person types; a plugin cannot write a counter, `read_text`/
  `write_text` answer `PermissionError`, and `state.json` is not available to a plugin;
- the guest **has no random numbers**: there is nothing to make a stable installation id from.

Without ABI 5 the run limit does not survive an app restart, and the subscription can neither be checked nor renewed. That is
why SPEC-079.4 keeps live payments switched off until this version ships.

## 3. What exists now (the places to edit)

| Place | Now |
|---|---|
| `crates/plugin/src/manifest.rs` | `ABI = 4`, `SUPPORTED = [1,2,3,4]`, `PERMISSIONS = ["files","update"]`, a strict `Manifest` |
| `crates/plugin/src/runtime.rs` | `HOST: [&str; 8]`; for ABI 1–2 the first 5 imports are allowed, for 3–4 all 8 |
| `crates/plugin/src/lib.rs` | `permission_granted`/`set_permission`, `state.json`, `Plugins::load_online` (the network only in the window) |
| `crates/plugin/src/update.rs` | the network through `bimcraft_update::Net`; the trait has only `get`, a 30 s timeout, limits |
| `crates/ui-egui/src/plugins.rs` | Manage > Plugins: buttons for `files` and `update`; the fields `asks_files`, `asks_update` |
| `docs/areas/plugins.md` | "the module has no network", "there is no plugin data storage in the project" — becomes untrue for ABI 5 |

The manifest check already knows "a permission without a block is an error, a block without a permission is an error" (that
is how `update` is done); `net` needs the same.

## 4. ABI 5: the manifest

- `ABI = 5`, `SUPPORTED = [1,2,3,4,5]`.
- `PERMISSIONS` gains `"net"`. **`storage` is not a permission**: it is the plugin's own sandbox, like Settings, and any ABI 5
  plugin has one without a question (see 6).
- `Manifest` gains:

```rust
#[derive(Clone, Debug, Deserialize, PartialEq)]
#[serde(deny_unknown_fields)]
pub struct Net {
    pub hosts: Vec<String>,
    #[serde(default)]
    pub methods: Vec<String>,
}
```

- `net` is present **exactly when** the manifest asks for `"net"`. The opposite is a load error with the same wording as
  `update`.
- `Net::check()` checks:
  - 1 to 4 hosts; an empty list is an error;
  - a host is a DNS name in lower case only: letters, digits, `-`, `.`; no scheme, port, path, `@`, `*`, underscores; not an
    IP literal; at most 253 characters; each label 1–63;
  - methods are a subset of `GET`, `POST`, without duplicates; an empty list means `GET`;
  - `net.hosts` may not contain more than one level of substitution; there are no substitutions at all.
- ABI 5 keeps the minimal ABI 4 manifest (`id`, `version`, `name`, `abi`, `module`, `permissions`, `update`, `net`) and, like
  ABI 4, gets its UI from `describe`.
- `asks_for("net")` works like the other permissions; `asks_for_files`/`asks_for_update` do not change.
- **A version cut-off:** `PERMISSIONS` is shared, so a list check alone is not enough. If `abi < 5` and the manifest carries
  `"net"` in `permissions` or a `net` block, the load fails:
  ``a plugin of ABI 4 can't ask for `net`: make it `abi: 5` and build it for the newer host``. The opposite — `abi: 5` without
  `net` — is normal: the plugin simply has no network.
- ABI 5, as ABI 4, keeps only `id`, `version`, `name`, `abi`, `module`, `permissions`, `update`, `net` in `plugin.json`; the
  `net` key is allowed for ABI 5 alone.
- An old host (ABI 4) must refuse ABI 5 with the words "host ABI 5, this BIMCraft speaks ABI 4: rebuild the plugin for it" —
  that is already in the `SUPPORTED` check.

An example for the consumer plugin:

```json
{
  "id": "bimcraft-scripts", "version": "1.3.0", "name": "BIMCraft Scripts",
  "abi": 5, "module": "plugin.wasm",
  "permissions": ["update", "files", "net"],
  "net": {"hosts": ["api.billing.example.org"], "methods": ["POST"]}
}
```

## 5. ABI 5 imports

`HOST` grows to 11 names; for ABI 3–4 the 8 remain, for 1–2 the 5:

| Import | Signature | Purpose |
|---|---|---|
| `bimcraft.http` | `(i32 ptr, i32 len) -> i64` | an HTTPS request to a host from the manifest |
| `bimcraft.storage_get` | `(i32 key_ptr, i32 key_len) -> i64` | read a string |
| `bimcraft.storage_set` | `(i32 key_ptr, i32 key_len, i32 value_ptr, i32 value_len) -> i64` | write a string |
| `bimcraft.storage_remove` | `(i32 key_ptr, i32 key_len) -> i64` | remove a key |
| `bimcraft.instance_id` | `() -> i64` | the installation's stable id |

The answers are ordinary JSON in the guest's memory (as with `info`/`settings`), with no `ok` envelope:

```
http      → {"status":200,"headers":{"content-type":"application/json"},"body":"..."}
          → {"error":{"code":"net_denied","message":"..."}}
storage_get → {"value":"..."} | {"value":null}
storage_set/remove → {"ok":true} | {"error":{...}}
instance_id → {"id":"<32 hex>"}
```

Errors do not fail the call: the plugin gets a code and decides itself. A panic, bad JSON and a limit overrun are an ordinary
plugin call error, as now.

### 5.1. `bimcraft.http`

The request:

```json
{"method":"POST","url":"https://api.billing.example.org/v1/license/refresh",
 "headers":{"content-type":"application/json"},
 "body":"{\"key\":\"BMS1…\",\"plugin\":\"1.3.0\"}"}
```

The checks, in order:

1. The `net` permission is granted, otherwise `net_denied`.
2. The method is one of `net.methods`, otherwise `net_method`.
3. The URL is an absolute `https://`, without a login, a fragment or a non-standard port; the host matches exactly one of
   `net.hosts` (case does not matter), otherwise `net_host`. Substitutions, redirects to another host and `http://` are
   forbidden.
4. Headers are only `content-type`, `accept`, `authorization`; the others are dropped or give `net_header`. `host`, `cookie`,
   `user-agent`, `content-length`, `connection` are the host's.
5. The body is at most 64 KiB and only for POST; a GET has no body.
6. The call fits in 15 s; the answer is at most 256 KiB; of the answer's headers only `content-type` and `retry-after` are
   returned, `location` is never returned.
7. No more than 3 HTTP calls per one plugin call and no more than 60 an hour per plugin; beyond that `net_budget`.
8. One request at a time per plugin (no parallel ones); the queue does not grow.

A `3xx` answer is not followed: the plugin sees `status` and decides itself. `4xx`/`5xx` are an ordinary answer, not a call
error. The network is unavailable (CLI, MCP, Flatpak, `BIMCRAFT_NO_UPDATE_CHECK`) — `net_unavailable`.

### 5.2. The network: where and how

- The network exists only in the window: `Plugins::load_online` already gives `Arc<dyn Net>`; the CLI and the MCP server make
  plugins without a network, and `http` answers `net_unavailable`, as today `update_check` answers `only the desktop app
  reaches the network`.
- `bimcraft_update::Net` gains a method with a default implementation:

```rust
pub struct HttpRequest {
    pub method: String,             // GET | POST
    pub url: String,                // https, already checked against the manifest
    pub headers: Vec<(String, String)>,
    pub body: Vec<u8>,
}
pub struct HttpResponse {
    pub status: u16,
    pub headers: Vec<(String, String)>,
}

fn request(&self, request: &HttpRequest, limit: u64, out: &mut dyn Write)
    -> Result<HttpResponse, String>;
```

  by default — `Err("this network can't send requests")`; `Ureq` (`crates/update/src/net.rs`) implements GET/POST, disables
  redirects (`redirects(0)`), checks TLS and writes the body with a hard limit; `testing::Fake` gets a table of answers for
  the tests. The existing implementations of the trait do not break.
- The timeout is 15 s per request (updates have 30 s; do not mix the values).
- Logging: one line per request — method, host, path **without the query**, status, bytes, milliseconds. The body,
  `authorization` and the query are never written.

### 5.3. `bimcraft.storage`

- Location: `<plugins>/.data/<id>/storage.json` — a service folder beside the plugins that reading the plugins folder skips
  (like `.update-*` and `<id>.backup-*`). An update of the plugin does not touch the folder; when the plugin is gone the folder
  is removed on the next reading of the folder (GC), but not immediately.
- The format is a JSON object `{"<key>":"<value>"}`; a key is `[a-z0-9._-]{1,64}`; a value is UTF-8 of at most 8 KiB; the
  whole is at most 64 KiB and 256 keys. Beyond the quota — `storage_full`, and the write does not change anything.
- A write is atomic: a temporary file in the same folder, `fsync` (where available), `rename`. A corrupt file is read as an
  empty storage with one line in the log, and does not fail the plugin.
- Storage is **not a permission**: it is not asked of the person and it does not show its contents. Manage > Plugins has a line
  "Plugin data: N KiB" and a button "Clear plugin data" for the whole plugin.
- `storage_get` of a missing key — `{"value":null}`, not an error. `storage_remove` of a missing one — `{"ok":true}`.
- No access to `state.json`, the project, the model or other plugins: only its own folder.

### 5.4. `bimcraft.instance_id`

- 128 bits from the OS RNG (`ring::rand` or `getrandom`), lower-case hex, 32 characters.
- Made on the first call and kept in `.data/<id>/instance`; later calls and restarts return the same value.
- Reset only together with "Clear plugin data" or when the folder is deleted. After a reset — a new id.
- It is not a secret and contains no data about the machine; it is needed for reports and support.
- If the file can't be written (a read-only disk), the id is made for the session and a warning goes to the log; in that case
  `storage` answers `storage_unavailable`.

## 6. Consent and the interface

- `net` is **by the person's decision alone** in Manage > Plugins, off by default. In the plugin's row:
  - the heading `Network access`;
  - the list of hosts from the manifest (monospace, one per line or comma-separated);
  - the buttons `Allow network access` / `Revoke network access`, the status `Allowed` / `Not allowed`;
  - the warning: "The plugin can send requests to these hosts while you allow it. It cannot reach other addresses."
- The grant is kept in `state.json` in the existing `permissions` (a list), with no new schema. Reading the folder again and
  updating the plugin keep the consent; **a new host in the manifest** on an update counts as a new permission and stops the
  automatic install (as a new `files`). The comparison is made between the installed and the new manifest where `permissions`
  are compared now (`crates/plugin/src/update.rs`): the set of hosts and methods must match, otherwise the install waits for
  the person's decision.
- Revoking takes effect from the next call: `permission_granted` is checked on every `http`.
- The "Plugin data" line: the size, "Clear plugin data" with a confirmation; clearing deletes `storage.json` and `instance`,
  not the plugin itself.
- CLI/MCP: the permission may be granted, but there is no network there; the interface does not promise it.

## 7. Errors and logs

| Code | When |
|---|---|
| `net_denied` | the permission is not granted |
| `net_host` | the host is not from the manifest, `http://`, a port, a login, an IP literal |
| `net_method` | the method is not declared |
| `net_header` | a forbidden header |
| `net_body` | the body is over 64 KiB or a GET has a body |
| `net_budget` | more than 3 calls per plugin call or 60 an hour |
| `net_unavailable` | there is no network in this mode |
| `net_timeout` | the 15 s ran out |
| `net_size` | the answer is over 256 KiB |
| `net_tls` | TLS/the certificate did not match |
| `storage_full` | the quota of 64 KiB or 256 keys |
| `storage_key` | the key is not in the format |
| `storage_value` | the value is over 8 KiB or not UTF-8 |
| `storage_unavailable` | the folder cannot be written to |

The wording is English, short, without internal paths. The log gets the code, the host and the method; no values or bodies.

## 8. Compatibility

- ABI 1–4: the set of imports, the manifest checks and `state.json` do not change. An ABI 4 plugin with `net` in its manifest
  gets a refusal by the ABI version (`a plugin of ABI 4 can't ask for net`), not "an unknown permission": the permission list
  is shared by all ABIs.
- ABI 5 on an old host: a refusal at load with the ABI number.
- The delivery channel: versions are laid out by ABI, as now; one build cannot serve ABI 4 and 5.
- `describe` does not change: `net` comes from the manifest, not from the plugin's answer.
- `state.json`: `permissions` is already a list of strings; `net` is appended there. There is no separate block, as `update`
  has: the network has no keys or feeds.

## 9. Tests (write them; running is on the user's command)

The manifest (`crates/plugin/src/manifest.rs`):

- ABI 5 loads; ABI 6 is refused; ABI 4 with `net` is refused by the ABI version (both with the block and without it);
- `net` without the permission, the permission without `net`, 0 and 5 hosts, `http://`, a port, a path, `*`, an IP, upper
  case, an empty method, `PUT`, duplicates — errors with a clear message;
- `net` with one host and no `methods` — valid (GET by default).

The runtime (`crates/plugin/src/runtime.rs`):

- an ABI 5 module with the new imports loads; ABI 4 with `bimcraft.http` — a refusal listing the imports;
- ABI 1–2 still see only 5 names.

The network (`lib.rs`, `update.rs`, `testing.rs`):

- without the permission — `net_denied`, and the request does not go out;
- a foreign host, `http`, a port, a login, an IP — a refusal before the network;
- GET and POST; POST without `content-length` from the guest; headers are filtered;
- the answers 200/404/500 are returned as they are; 302 is not followed;
- a body of 64 KiB + 1 and an answer of 256 KiB + 1 — a refusal; a timeout — `net_timeout`;
- the 4th call in one plugin call — `net_budget`; the 61st in an hour — `net_budget`;
- CLI/MCP — `net_unavailable`;
- the log has no body, `authorization` or query.

The storage:

- set/get/remove, a missing key, an empty value;
- the quota by bytes and by the number of keys, a key and a value out of format;
- atomicity: after an interruption the previous value remains, and no temporary file is left behind;
- broken JSON — an empty storage and one line in the log;
- survival across a plugin update, GC after removal, "Clear plugin data".

`instance_id`: stable between calls and restarts, changes after clearing, 32 hex.

The interface (`crates/ui-egui/src/plugins.rs` and the window's tests):

- the network row appears only when `asks_net`; allow/revoke changes `state.json` and the `http` answer;
- an update with a new host needs a new consent;
- "Clear plugin data" erases the data and does not touch the plugin.

ABI 1–4: the existing plugin and update tests pass without changes.

## 10. Documentation

- `docs/areas/plugins.md`: a new section "Host ABI 5: network, storage, instance id"; update the phrase "the module has no
  network" and the imports table; describe the consent, the allowlist, the limits, the errors and the storage.
- The host's `README.md`: the ABI 5 line and that plugins now have a network by permission.
- `crates/plugin/CLAUDE.md`: "no network" → "no network unless `net` is granted; storage is sandboxed".
- `crates/plugin-sdk`: optionally, wrappers for `http`, `storage_*`, `instance_id` (not required for the 1.3.0 plugin, which
  may declare the imports itself); if added, ABI 5 only.

## 11. Readiness criteria

1. An ABI 5 plugin with `permissions: ["net"]` and one host makes a POST to it after consent, and cannot reach another host,
   `http`, or an IP.
2. Without consent, in the CLI/MCP, in Flatpak — `net_denied`/`net_unavailable`, and the request does not go out.
3. `storage_set/get` survive an app restart; the quota and the format hold; "Clear plugin data" erases them.
4. `instance_id` is stable and contains no data about the machine.
5. ABI 1–4 work unchanged; their tests are green (running is on the user's command).
6. The logs have no bodies, `authorization` or query.
7. The documentation is updated; there are no `state.json` migrations.
8. The build and the tests are on the user's command; `cargo check`/`clippy`/`fmt --check` are clean.

## 12. Out of scope

- WebSocket, SSE, HTTP/2 streaming, file uploads, long polling.
- Arbitrary hosts, substitutions, redirects to another host, HTTP without TLS, non-standard ports.
- Background requests and timers: the network is called only inside a plugin call.
- Access to files, the project, the model, `state.json` and other plugins.
- Server-side counting of runs: the counter is local, in the plugin's storage.
- Syncing storage between machines.
- Publishing plugins and a marketplace.

## 13. File checklist

- `crates/plugin/src/manifest.rs` — `ABI = 5`, `SUPPORTED`, `PERMISSIONS`, `Manifest.net`, `Net::check`, `asks_for`.
- `crates/plugin/src/runtime.rs` — `HOST` to 11, the imports split by ABI, registering the functions.
- `crates/plugin/src/lib.rs` — `http`, `storage_*`, `instance_id`, access to `.data/<id>/`, GC, limits, logging.
- `crates/plugin/src/update.rs` — comparing `net.hosts`/`net.methods` on an update: a new host needs a new consent.
- `crates/update/src/lib.rs` — the `Net::request` method with a default implementation.
- `crates/update/src/net.rs` — GET/POST in `Ureq`, no redirects, limits.
- `crates/update/src/testing.rs` — the `Fake` answer table.
- `crates/ui-egui/src/plugins.rs` — the `Network access` row, "Plugin data", the view fields, the `set_permission` calls.
- `crates/ui-egui/src/lang/` (en/ru) — the new strings.
- `crates/plugin/src/testing.rs` — network and storage fixtures.
- `docs/areas/plugins.md`, `README.md`, `crates/plugin/CLAUDE.md`.
- `crates/plugin-sdk/src/lib.rs` — import wrappers (optional).
