# SPEC-004.2. BIMCraft WASM plug-ins: review fixes for PR #256

Status: the plan was drawn up from the maintainer's review (IPedrax, 5 November 2026, "requested changes").
Source: https://github.com/IPedrax/BIMCraft/pull/256
Base branch in the clone: `27_BIMCraft-0100/BIMCraft-plugins-clean` (HEAD `853b672`, `feature/wasm-plugins`),
the PR's working branch in the fork — `dronov-dmitry:feature/wasm-plugins`.

Review outcome: "Once 1 to 4 are in, I'll run the full checks here and merge". So four items are blocking,
while the two "Smaller" ones are desirable and are done in the same series of fixes so that the PR is
accepted without a second round. After all the fixes, a reply is written in the PR listing what was done
for each item.

> This document is the English translation of `ТЗ-004.2-плагины-wasm-permission.md`; keep both files in sync when either changes.

---

## 0. General working rules

- Commits are atomic, one item per commit (1, 2, 3, 4, "Smaller"); messages follow the branch's style
  (an imperative headline, a body explaining *why*, not *what*).
- The language of code and commit messages is English; documentation in `docs/` is Russian (as it is now in
  `docs/areas/plugins.md`).
- UI strings go only through `t()` / `tf()` from `crates/ui-egui/src/lang.rs`, with `msgctxt` where the
  meaning of a word is ambiguous. After the fixes — `cargo i18n check` and an update of
  `translations/ui/*.po|pot`.
- Do not touch the `.bimcraft` format. Without plug-ins the behaviour, catalog and errors stay
  byte-for-byte as before.
- The full run at the end of the series:
  ```
  cargo fmt --check
  cargo clippy --workspace --all-targets -- -D warnings
  cargo test --workspace
  cargo i18n check
  ```
  Building the example WASM fixture (`crates/plugin/tests/sample-plugin`) is **not** part of this set:
  without it the plug-in and UI tests pass with a skip (see item 4, 4.4). In CI it runs as a separate step
  before `cargo test` and is mandatory.
- Before every step — announce the action to the user; do not ask for sudo; make no system changes.

---

## 1. The user grants the `files` permission, not the manifest (blocking)

### Problem
`Manifest::files()` (`crates/plugin/src/manifest.rs:157`) reads the manifest's own `permissions`. Any
plug-in put in the folder gets the right to read/write files on the next start without asking the person
anything (`crates/plugin/src/lib.rs:322` passes `manifest.files()` into the command's closure).

### Target behaviour
- The `files` permission is **off by default**.
- It is enabled only by a human action in the **Manage > Plugins** window.
- The permission's state is kept beside `disabled.json` in the plug-ins folder.
- The window shows **which** plug-in asks for the permission and **why** (the manifest's description/the
  request line).
- A plug-in without `files` declared in its manifest never gets the permission, even if the user clicked
  something wrong (the manifest remains a *declaration*, not a grant).

### Steps
1. **Manifest**: `permissions: ["files"]` remains a **declaration** (the known-name check as now).
   Rename/refine it by meaning: `Manifest::asks_for("files")` (or keep `allows`, but with the comment
   "declare, not grant"); remove `Manifest::files()` so that there is no temptation to use it as a
   permission.
2. **State file** `crates/plugin/src/lib.rs`:
   - instead of a separate `grants.json`, extend the existing `DisabledFile` into the folder's state
     (`disabled: Vec<String>`, `permissions: BTreeMap<String, Vec<String>>` — plug-in id → granted
     permissions). Change the file name `disabled.json` to **`state.json`** with backward compatibility:
     when reading, if `state.json` is absent but `disabled.json` exists, read it as `disabled`; when
     writing — write only `state.json`, do not delete the old name (safe and idempotent). If changing the
     name is undesirable — keep `disabled.json` and add a `permissions` field to it (the same
     `deny_unknown_fields`, the field `#[serde(default)]`). Record the choice in the commit.
   - API: `Plugins::permission_granted(&self, id, "files") -> bool`,
     `Plugins::set_permission(&mut self, id: &str, permission: &str, granted: bool) -> Result<(), String>`
     (atomic write through `*.part` + `rename`, a cap on the number of records like `MAX_DISABLED`).
   - On `refresh()`/`load_into()` the permission is re-read from the state file.
   - A permission granted to a plug-in that is no longer in the folder is kept (the user may bring the
     plug-in back).
   - In the log: `Info` on load — "the files permission is not granted" — and on grant/revoke.
3. **Passing it into the command**: in `Plugins::register()` use
   `self.permission_granted(&id, "files") && manifest.asks_for("files")` instead of `manifest.files()`.
   The `run` closure gets the flag current at `register()` time — that is fine, because `set_permission`
   calls `refresh()`, and `refresh()` → `install_plugins()` → `register()`.
4. **The Manage > Plugins window** (`crates/ui-egui/src/plugins.rs`):
   - `PluginView` gets the fields `asks_files: bool`, `files_granted: bool`, `description: String`.
   - In the plug-in's row, if `asks_files` — a block: the text "Access to files" / "This plugin asks to
     read and write files on your computer", the explanation — the plug-in's `description`; a
     toggle/button "Allow file access" ↔ "File access allowed" / "Revoke".
   - If `!asks_files` — no row.
   - `Asked` gets the variant `Grant(String, &'static str, bool)`; handling — after drawing, like the other
     `Asked` variants.
   - On granting — a short confirmation dialog with the plug-in's name and description (do not silence the
     person with an accidental click); on revoking a confirmation is not needed.
   - Translations: new strings through `t()`; "Files" is already taken by the settings — use a context
     (`tc`) or other wording ("File access", "Allow file access").
5. **Documentation** `docs/areas/plugins.md`:
   - `permissions` in the manifest is a declaration; the permission is granted by a human in
     Manage > Plugins; by default — none.
   - Where it is stored (`disabled.json`/`state.json`), how it is reset (delete the plug-ins folder or
     revoke it).
   - What happens when a file command is called without the permission (a call error, the transaction is
     rolled back).
6. **Tests**
   - `crates/plugin/tests/plugins.rs`:
     `a_files_requesting_plugin_gets_no_files_until_the_user_grants_it`: a plug-in with
     `permissions: ["files"]` cannot call `save` → the error "isn't given the files permission"; after
     `set_permission(id, "files", true)` + `refresh()` + `register()` — it can.
   - The state survives between `load_from()` calls: a granted permission is read from the file.
   - A plug-in **without** the declaration gets no permission even with `set_permission(.., true)`.
   - Migration: the old `disabled.json` is read, the new file is written.
   - A UI test in `crates/ui-egui/src/tests/plugins.rs`: the window shows the request and the description,
     a click on "Allow file access" → the state file, the permission status changes, the button calling the
     file command works.
   - Do not edit the example's README under item 1 — there will be no example in the project, the folder is
     removed entirely by item 4 (the example itself did not ask for the permission).

---

## 2. File commands: the allowlist is replaced by a mark in `Command` (blocking)

### Problem
`FILE_COMMANDS` + `needs_files()` (`crates/plugin/src/runtime.rs:47-60`) is a list of *refusals*, and it
misses:
- writes: `schedule`, `export_crosscheck`, `export_fill_patterns`;
- reads: `import_fill_patterns`, `compare_crosscheck`, and a material's `texture.path`.

Moreover, any **future** command with a path parameter will be silently missed.

### Target behaviour
- `Command` (`crates/core/src/engine.rs:39`) gets an explicit mark about touching the disk.
- The plug-in crate checks only the mark, enumerating nothing by name.
- The test fails if a command has a `path` parameter (or `texture.path`, or `save`) and has no mark.

### Steps
1. **`Command.files`** (`crates/core/src/engine.rs`):
   - a field `pub files: Files` (or `FileUse`), for example
     `#[derive(Clone, Copy)] pub enum Files { None, Read, Write }` — or a boolean plus a separate function,
     but an enum gives a meaningful error text.
   - `Command::menu()` copies the field.
   - Constructors in `crates/core/src/commands.rs`: `edit`/`other` set `Files::None`; add `const fn`
     wrappers `edit_files`, `other_read`, `other_write` (or `.files(Files::Write)` — but the constructors
     are `const fn`, so keep `const fn` wrappers/methods).
   - Mark **all** commands historically known to touch files: `new`, `open`, `highrise`, `autosave`,
     `recover`, `insert`, `link`, `reload`, `save`, `point_cloud`, `import_cad`, `reload_cad`, `render`
     (if it has `path`), `family` (`path`/`save`), `favorite` (not only `list`), plus the missed
     `schedule`, `export_crosscheck`, `export_fill_patterns`, `import_fill_patterns`, `compare_crosscheck`,
     `material` (`texture.path`), and any others found by grepping `params` for `"path"`/`"save"`/
     `"texture"`.
   - **Parametric** cases (`render` without `path` does not touch the disk; `favorite {"action":"list"}`
     does not either): the mark is placed "potentially", and the precision remains a function in the core:
     `pub fn touches_files(cmd: &Command, params: &Value) -> bool` next to `enumerate` in `engine.rs`
     (where `ALL` is), deciding by `cmd.files` and the parameters. The plug-in crate calls only it. This
     moves the knowledge about the disk out of `crates/plugin` into the core — exactly what the maintainer
     proposed.
2. **Check in the plug-in**: `runtime.rs` — remove `needs_files`/`FILE_COMMANDS`; in `request()`:
   ```rust
   if engine::touches_files(cmd, &params) && !state.files { … }
   ```
   The error text follows `Files::Read`/`Files::Write` ("needs to read files" / "needs to write files").
3. **Reflection in the catalog** (`engine::catalog`): add `"files": "read"|"write"` for the marked
   commands — useful for agents through MCP and in the CLI, and free. It does not break existing consumers
   (adding a key), but check the catalog tests and `commands` in the CLI.
4. **Guard test** `crates/core/src/tests.rs` (or `commands.rs`):
   `every_command_that_takes_a_path_is_marked`: for every `Command` in `ALL`, parse `params` as a JSON
   schema, recursively look for the properties `path` and `texture.path`, and also `save`; if found —
   `cmd.files != Files::None`, otherwise panic with the id. A separate case: a call with `null` parameters
   that is not marked must not pass ("a new parameter through an enum/oneOf"), plus a test for `favorite`.
   The test must list **exceptions** with a reasonable justification (for example, a `path` field that is
   not a file but an internal pointer) — or have none at all.
5. **Completeness check** by command:
   `cargo test -p bimcraft-core every_command_that_takes_a_path` — the first run must show all missed
   commands; mark them and repeat until green.
6. **Documentation** `docs/areas/plugins.md`: the `files` permission is needed for commands marked in the
   catalog as reading/writing files; there is no need to list names — the catalog is the list.
7. **Plug-in tests** (`crates/plugin/src/runtime.rs`, module `tests`; `tests/plugins.rs`):
   - `schedule`, `export_fill_patterns`, `material {"texture":{"path":…}}`, `compare_crosscheck` without
     the permission — refusal; with the permission — not refused for the permission's reason;
   - `render {}` without `path` — passes without the permission.

---

## 3. Limits on tables and other objects in `StoreLimits` (blocking)

### Problem
`StoreLimitsBuilder::new().memory_size(MEMORY).trap_on_grow_failure(true)` (`runtime.rs:187`) limits only
memory. `table_elements`, `tables`, `instances`, `memories` are unlimited — a module can declare/grow a
huge table.

### Steps
1. In `runtime.rs`, add constants beside `MEMORY`:
   - `TABLE_ELEMENTS: usize = 16_384;` (a table page = 1 element; the example needs a call table of a few
     dozen),
   - `TABLES: usize = 4;`, `INSTANCES: usize = 4;`, `MEMORIES: usize = 1;`.
   Pick the values from the example's actual module (`wasm-tools print` / `objdump`), leaving a ×8 margin.
2. `StoreLimitsBuilder::new().memory_size(MEMORY).table_elements(TABLE_ELEMENTS).tables(TABLES)
   .instances(INSTANCES).memories(MEMORIES).trap_on_grow_failure(true)`.
3. Check whether wasmi catches a declared (not only a grown) table: if not — after
   `instantiate_and_start`, explicitly check `instance.exports`/`store.get_table` size and return
   `Failed::halted` with a clear text, as for memory (`run()` currently checks
   `memory.data().len() > MEMORY`).
4. **Test** in `crates/plugin/tests`: a guest WAT module that in `bimcraft_run` does `table.grow` by a large
   delta (for example 1_000_000) — the call must return a "limit" error, not crash/eat the process memory;
   a second module with a declared huge table — a load or call refusal. The test also records that a
   "normal" plug-in with its own call table works.
5. Extend `NEXTLIMITS` in `docs/areas/plugins.md` (the limits section) with the new values.
6. In the header of `runtime.rs` (the comment about limits) — mention tables.

---

## 4. The `plugins/area-summary` example is removed from the project entirely (blocking)

### Problem
`crates/plugin/tests/sample.rs` loads `plugins/area-summary/`, and `area_summary.wasm` is a binary in the
repository. CI builds a fresh module into `target/`, but nothing reads it.

### What the maintainer asked for

Verbatim (PR #256):

> «The sample test runs the committed `area_summary.wasm`, not the one CI builds. `tests/sample.rs` loads
> `plugins/area-summary/`, whose module is the binary in the repository, while the CI step builds a fresh
> one into `target/` that nothing loads. Please drop the binary from git and have the test load the built
> module (skipping with a message where the wasm32 target isn't installed), or have CI check that the built
> bytes equal the committed ones.»

So the maintainer gave **two mutually exclusive variants**, either of which closes the remark:

- **Variant A** — drop the binary from git (`drop the binary from git`), the test loads the **built**
  module (`have the test load the built module`), and if the `wasm32-unknown-unknown` target is not
  installed — the test is **skipped with a message** (`skipping with a message where the wasm32 target
  isn't installed`).
- **Variant B** — the binary stays in git, but CI checks that the **built bytes equal the committed ones**
  (`have CI check that the built bytes equal the committed ones`).

### Which variant closes it

**Variant A, literally — but on a test fixture instead of the public example.**

- "drop the binary from git" — there is not a single `.wasm` in git; the `plugins/area-summary` example
  itself is removed too.
- "have the test load the built module" — `tests/sample.rs` loads the built module of the fixture
  `crates/plugin/tests/sample-plugin`, not a file from the repository.
- "skipping with a message where the wasm32 target isn't installed" — without the target and without a
  build the test prints `SKIPPED: …` and returns; when `CI=true` a skip is impossible (a panic).
- Variant B ("CI compares the bytes") is rejected: it requires keeping the binary in git, and it goes
  stale with every SDK change.

So the remark is closed, not bypassed: the subject of the check (a test that runs the plug-in's module)
remains; only **where** the module comes from changes — a built fixture instead of a commit.

### Decision (refined twice)

**The user's initial wish:** the `plugins/area-summary` example is not needed by the project — remove it
from the code, not just the binary from git.

**The recommended variant (adopted in the work; why it is better is analysed below):** the example leaves
the repository as a *public* example, but its verification essence moves into a test fixture inside
`crates/plugin/tests/`. The `plugins/` folder does not remain in the project, and the single code example
for plug-in authors lives in the documentation (`docs/areas/plugins.md`, the SDK section) — where it was
the only source of truth anyway.

Why so, rather than simply "delete everything":

1. **Otherwise the SDK is left without a single check.** `crates/plugin-sdk` has no `#[test]` at all; the
   only code that actually called `export!`, `alloc`/`free`, `bimcraft_run` and read linear-memory pointers
   was the example. Removing `sample.rs` without a replacement means removing the only compatibility check
   of the SDK and the host ABI. That is exactly the unsafe code at the boundary, an error in which breaks
   all plug-ins at once.
2. **A WAT fixture does not check the SDK.** WAT is handwritten and changes with the test: it checks the
   *host*, but says nothing about the SDK building into a module the host understands.
3. **The maintainer's remark is closed literally, not bypassed.** All three parts of the request are
   fulfilled: there is no binary in git; the test loads the **built** module; without the `wasm32` target —
   a skip with a message. In the PR this is defensible: "the problem is solved, not removed together with
   the test".
4. **The cost is 30–50 lines in `tests/`, outside the application build.** Nothing enters the release
   artifact: the fixture crate is not part of the workspace and is built only in the test step.

### What exactly we do

- `plugins/area-summary` is removed from the repository entirely (4.1).
- Instead — `crates/plugin/tests/sample-plugin/`: a small `cdylib` crate with its own `[workspace]`,
  depending only on `bimcraft-plugin-sdk` and `serde_json`. Its logic is the same as in the example: the
  sum of room areas and writing the total as a note (4.2).
- `tests/sample.rs` **stays**, but loads the built module from
  `crates/plugin/tests/sample-plugin/target/wasm32-unknown-unknown/release/…wasm`; without a build and
  without the `wasm32` target — a skip with a message, and with `CI=true` — a panic (4.2).
- CI builds the fixture before `cargo test` (4.3).
- UI tests and integration tests do not duplicate the path to `target/`, but take the bytes through
  `bimcraft_plugin::testing` (4.2, item 3).

Readiness criterion for the item: (a) there is no `plugins/` folder in the repository; (b) no file, test,
CI step, document or `CLAUDE.md` refers to `area-summary`/`plugins/`; (c) the SDK and host ABI are checked
end-to-end on the built fixture module; (d) without the module/`wasm32` the tests are skipped with a clear
message, but in CI a skip is impossible; (e) the example's remaining coverage (rollback, read-only) lives
on WAT fixtures in `tests/plugins.rs`.

### Fallback if the maintainer does not accept moving the example into a test fixture

Unlikely, but if after the reply the maintainer says that a public example is needed (for example, as SDK
documentation and a live sample for plug-in authors), we return to **variant A** literally on
`plugins/area-summary` itself:

1. `git rm plugins/area-summary/area_summary.wasm`, `plugins/area-summary/*.wasm` in `.gitignore`.
2. `tests/sample.rs` loads
   `plugins/area-summary/target/wasm32-unknown-unknown/release/area_summary.wasm`.
3. If the file is absent (or the `wasm32` target is absent): not a panic, but a **skip with a message** —
   `SKIPPED: the example plugin isn't built; run cargo build --manifest-path plugins/area-summary/Cargo.toml --target wasm32-unknown-unknown --release`.
   Implementation: `eprintln!` + `return` at the start of the test (Rust 1.99 has no standard `skip`);
   `#[ignore]` is unsuitable — CI does not run it.
4. With `CI=true` a skip is **impossible** — it is a panic:
   `panic!("the example must be built in CI before cargo test")`.
5. CI: the "Sample plugin" step remains, but goes **before** `cargo test` (as now).
6. Documentation: in `plugins/area-summary/README.md` and `docs/areas/plugins.md` — the binary is not kept
   in the repository, and a build is mandatory before the test.

Variant B (comparing bytes in CI) is not considered in this spec: it is incompatible with "drop the
binary from git" and, most importantly, it encourages keeping a binary that goes stale with every SDK
change.

### Steps

#### 4.1. Removing the example from the repository
- `git rm -r plugins/area-summary` (including `area_summary.wasm`, `Cargo.toml`, `Cargo.lock`,
  `plugin.json`, `README.md`, `src/lib.rs`); if `plugins/` is empty after that — remove it too
  (`git rm -r plugins`). Check `git status`: the folder must remain neither tracked nor as an ignored
  artifact.
- `.gitignore`: do **not** add a rule for `plugins/area-summary/*.wasm` — the folder is gone; instead add
  `crates/plugin/tests/sample-plugin/target/` (the common `target/` is already ignored, but confirm that
  the nested workspace does not leak into `git status`).
- The root `Cargo.toml`: the folder was not a workspace member (`members = ["crates/*", "apps/*"]`) —
  confirm; the fixture of 4.2 must not enter the workspace either (its own `[workspace]`).
- Make sure the former nested workspace's `target/` is removed from disk or does not appear in
  `git status`.

#### 4.2. The test fixture and the tests
1. **A new crate `crates/plugin/tests/sample-plugin/`** (not a workspace member, `publish = false`):
   - `Cargo.toml`: `[workspace]`, `[lib] crate-type = ["cdylib"]`, dependencies —
     `bimcraft-plugin-sdk = { path = "../../../../crates/plugin-sdk" }` and `serde_json = "1"`,
     `[profile.release] panic = "abort", opt-level = "s", lto = true, strip = true` (as the example had);
   - `src/lib.rs` (30–50 lines): the function `summary` — `execute("elements", {"category": "room"})`,
     the sum of areas, `note`/`info_log` to the log; the function `write_note` — writes a text note on the
     default level, returns `{"note": …}`, on a project without rooms — `Err`;
   - `plugin.json` is **not** needed (the test builds the manifest: it checks loading and tabs, and the
     manifest must be under the test's control);
   - adding a build micro-test to the crate is not required: `cargo build` in CI is the check itself.
2. **`crates/plugin/tests/sample.rs` — keep it, rewrite the loading:**
   - `sample_module()` looks for
     `crates/plugin/tests/sample-plugin/target/wasm32-unknown-unknown/release/<crate>.wasm`
     (the crate name is `sample_plugin.wasm`; `CARGO_MANIFEST_DIR` + a relative path);
   - if the file is absent — print
     `SKIPPED: the sample plugin isn't built; run rustup target add wasm32-unknown-unknown && cargo build --manifest-path crates/plugin/tests/sample-plugin/Cargo.toml --target wasm32-unknown-unknown --release`
     and `return`;
   - if `std::env::var_os("CI").is_some()` and the file is absent — `panic!`, so that CI does not pass
     empty;
   - then the test does what it did: builds a temporary folder (`tempfile`) with the manifest and the
     module bytes, `Plugins::load_from`, `register`, checks: the sum of areas, one undo step per write,
     rollback on a project without rooms, read-only (`session.read_only = Some(...)`); the plug-in id in
     the manifest is `sample`;
   - remove `include_bytes!`/`CARGO_MANIFEST_DIR/../../plugins` from all paths.
3. **`bimcraft_plugin::testing`** (in `crates/plugin/src/lib.rs`,
   `#[cfg(any(test, feature = "testing"))]` plus an optional `testing` feature in `Cargo.toml`):
   - `pub fn sample_wasm() -> Option<Vec<u8>>` — reads the same path as `sample.rs`, from the
     `CARGO_MANIFEST_DIR` of the `bimcraft-plugin` crate; `None` if it is not built;
   - `crates/ui-egui/src/tests/plugins.rs`: remove
     `include_bytes!("../../../../plugins/area-summary/area_summary.wasm")` (line 11); `folder()` takes
     the bytes from `bimcraft_plugin::testing::sample_wasm()` and writes `plugin.wasm`; without a build —
     the same skip with a message (and a panic when `CI=true`); in `ui-egui` enable the `testing` feature
     of `bimcraft-plugin` in `dev-dependencies` through `[features]`/`dev-dependencies` (a path dependency
     with `features = ["testing"]`);
   - rename the plug-in id in the `ui-egui` tests to `sample` (`plugin:sample:summary`), so that the tests
     do not look like tests of the removed example.
4. **Behaviours that were only in `sample.rs` and do not concern the SDK** — move to
   `crates/plugin/tests/plugins.rs` on WAT fixtures:
   - `crates/plugin/tests/fixtures/fail_after_change.wat` — changes the model with a command, then returns
     `{"bimcraftError": "…"}`; test: the model and history did not change;
   - read-only: `forward.wat` + `session.read_only = Some(...)`; test: reads answer, a change is refused and
     rolled back.
5. Run `cargo test -p bimcraft-plugin -p bimcraft-ui-egui` (with the built fixture and without it) — the
   tests are green in both cases, with skips reported.

#### 4.3. CI
- `.github/workflows/ci.yml`: replace the "Sample plugin" step (lines 62–66) with the fixture build:
  ```
  rustup target add wasm32-unknown-unknown
  cargo build --manifest-path crates/plugin/tests/sample-plugin/Cargo.toml --target wasm32-unknown-unknown --release
  ```
  The step stays **before** `cargo test` and runs on the same runner; make sure that `CI=true` (present in
  Actions by default) leads to a panic, not a skip, if the fixture failed to build.
- Check that the other workflows (`release`, `packaging`) have no references to `plugins/`.
- Check `ci/ifc-coverage.txt` and `ci/validate_ifc.py` — there are no references, but confirm.

#### 4.4. Documentation and notes for agents
1. `docs/areas/plugins.md`:
   - the section "How to build a plug-in (SDK)" — remove
     `cargo build --manifest-path plugins/area-summary/…` and `cp … area_summary.wasm`. Replace with
     neutral instructions: create a `cdylib` crate, add `bimcraft-plugin-sdk` by path from the clone, build
     with `--target wasm32-unknown-unknown --release`, put the `.wasm` beside `plugin.json` in the plug-ins
     folder;
   - remove the paragraph "The complete example is `plugins/area-summary`…". **Do not replace it with
     emptiness:** in the docs a complete skeleton remains (manifest + `export!` + two functions +
     `plugin.json`), because with `plugins/` removed the documentation becomes the **only** source of an
     example for plug-in authors;
   - in "Measurements" remove the line about "the example module (`area_summary.wasm`) — 82,147 bytes" (or
     rewrite it: "a plug-in module is ≈80 KB with `opt-level=s`, `lto`, `strip`");
   - in the CLI examples (`BIMCRAFT_PLUGINS=… run --cmd 'plugin:area-summary:summary'`, line ~165) replace
     the id with a conditional `plugin:<id>:<function>`;
   - impersonalise the line about `plugin:area-summary:summary` in the command explanation (line ~64).
2. `crates/plugin/CLAUDE.md`: replace "`tests/sample.rs` runs the example plugin in
   `plugins/area-summary`" with: the tests run WAT fixtures from `tests/fixtures`, and `tests/sample.rs` is
   the module built from `tests/sample-plugin` (a guest SDK end-to-end check) which is skipped without
   `wasm32` and is mandatory in CI.
3. `crates/plugin-sdk/CLAUDE.md`: remove the "The example is the documentation" item about
   `plugins/area-summary`; replace it with: "The SDK's doc comments and `docs/areas/plugins.md` are the
   documentation; the repository has no example plugin crate. `crates/plugin/tests/sample-plugin` is a test
   fixture that exercises the ABI, not a user-facing example".
4. The root `README.md` (the table, line ~265): remove "(the example is `plugins/area-summary`)" and
   `plugin:area-summary:summary`; do not change the description of plug-ins in meaning. Check whether the
   README mentions the `plugins/` folder anywhere else.
5. `ROADMAP.md`, `NOTICE`, the root `CLAUDE.md` — grep for `area-summary`/`plugins/`; fix if anything is
   there.
6. Make sure there are no strings about the example in `translations/` (the example produced no UI strings,
   but run `cargo i18n check`).

#### 4.5. Final check of the item
- `grep -rn "area-summary\|area_summary" . --include=*.rs --include=*.toml --include=*.yml
  --include=*.md --include=*.json` — empty (except git history).
- `ls plugins` — the folder does not exist.
- `ls crates/plugin/tests/sample-plugin` — the fixture is in place; its `target/` is not in `git status`.
- Without building the fixture: `cargo test -p bimcraft-plugin -p bimcraft-ui-egui` — green, with
  `SKIPPED: the sample plugin isn't built…` in the output.
- With the fixture built (`CI=true` emulated by `CI=true cargo test …`) — the test **fails** if the module
  is absent and **passes** if it is present; record both runs in the PR.
- `cargo fmt --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace
  && cargo i18n check` — green.
- `git show --stat HEAD` — the example removal + the new fixture files + the edits to tests and references.

---

## 5. Smaller review items

### 5.1. `Runtime::invoke` must not move the whole `Session` into the store

**Problem.** `std::mem::replace(session, Session::new())` (`runtime.rs:186`). If the interpreter panics,
`catch_unwind` in `execute_external` rolls back the model and history, but `session` keeps `Session::new()`
— with an empty path and a lost plug-in registry.

**Variants (choose one; the default is the second):**
- A. Put into the store only what the host functions really need: `model: Arc<Model>`, `path: Option<…>`,
  the read_only flag, and the registry cannot be — then `host_execute` calls `s.execute(…)` on a
  "lightweight" session — it cannot, `execute` needs `&mut Session` (undo, path).
- B. **Return guard** (recommended): an RAII structure
  `struct SessionGuard<'a> { slot: &'a mut Session, host: Option<Session> }` in `runtime.rs`; on `invoke` —
  `Session::new()` in the slot, the real session travels through `HostState`, and on exit (in the guard's
  `Drop`, including a panic inside wasmi) — `*slot = host.take()`. Since in this variant `HostState` lives
  in the `Store`, and the `Store` is a local variable of `invoke`, the guard's `Drop` must run **before**
  `store.into_data()`: the structure owns the `Store<HostState>` and on `Drop` takes the session out and
  returns it to the slot. Then a panic inside `run()` (it unwinds through the `Store`) triggers the guard's
  `Drop`, and the session returns.
- C. Wrap `host_execute`/`request` themselves in `catch_unwind` and turn a panic into `Failed::halted` —
  do that **in addition** to B as insurance if B turns out to be incomplete.

**Tests:**
- "the session survives a guest panic": a guest module that does `unreachable` in `bimcraft_run`, a call
  through `Session::execute` → `Err`; `session.path`, `session.catalog()` with the registered plug-ins and
  the history are in place. The simplest is a unit test with `HostState`/the guard and an artificial panic
  inside `run()` (replace the call with `panic!` via `#[cfg(test)]`).
- The review comment says directly: "its path and the plugin registry go" — the test must check `path` and
  the presence of `external_command("plugin:…")` after a failed call.

### 5.2. Find (Ctrl+K) does not see plug-in functions

**Steps:**
- `crates/ui-egui/src/find.rs`: add the variant `Command(String)` to `Found` — the ribbon and the Tools
  palette already know how to run a command by id from `session.external`/`catalog`. Find how the ribbon
  does it (`BimApp` calls by id — `execute_command`/`run_command`) and reuse it.
- `find_matches()`: before the views, add the plug-in commands: `self.session.external_commands()` (if it
  does not exist — `self.session.catalog()` and filter by `plugin`), the label — the plug-in's name
  (`· Area Summary`), the short description — `label`.
- `find_window()`: handle `Some(Found::Command(id)) => self.run_command(&id)` (the name exists; refine it).
- `docs/areas/plugins.md`: add "plug-in functions are found in Find (Ctrl+K) alongside the ribbon".
- A UI test in `crates/ui-egui/src/tests/find.rs` (or `plugins.rs`): with a registered plug-in, Ctrl+K →
  "Area" → the row is visible → Enter runs the function and gets a report/error, as from the ribbon.

---

## 6. Checks and the reply in the PR

1. Locally run the full set from section 0, then separately — the fixture build and the plug-in and UI
   tests:
   `cargo build --manifest-path crates/plugin/tests/sample-plugin/Cargo.toml --target wasm32-unknown-unknown --release`
   and `cargo test -p bimcraft-plugin -p bimcraft-ui-egui`.
2. Confirm that removing the example broke nothing: `cargo test --workspace` and
   `grep -rn "area-summary\|area_summary" . --include=*.rs --include=*.toml --include=*.yml --include=*.md --include=*.json` — empty.
3. Check both modes of item 4: without the built fixture the tests pass with `SKIPPED: …`; with `CI=true`
   and no module — they panic. Then `git status` is clean (temporary folders do not remain).
4. Write a reply in PR #256 item by item 1–4 and the two "Smaller" ones — what was changed, a link to the
   commits, where the `files` permission is now kept, how to check it in Manage > Plugins, what the guard
   test from item 2 and the `table.grow` test from item 3 do. For item 4 say directly: the public example
   `plugins/area-summary` is removed from the repository, its verification essence moved to the test
   fixture `crates/plugin/tests/sample-plugin`; there is no binary in git; the test loads the **built**
   module; without `wasm32` — a skip with a message, with `CI=true` a skip is impossible; CI builds the
   fixture before `cargo test`. Note that this allowed keeping the only end-to-end check of the guest SDK.
   Leave a line saying you are ready for the maintainer's checks.
5. If the maintainer asks for a second round — everything is still open: merge with `main` only on
   conflicts, do not regenerate the translation catalogs by hand (there is `cargo i18n`).

---

## Appendix A. File map of the changes

| Item | Files |
|---|---|
| 1 | `crates/plugin/src/manifest.rs`, `crates/plugin/src/lib.rs`, `crates/ui-egui/src/plugins.rs`, `crates/ui-egui/src/tests/plugins.rs`, `translations/ui/*`, `docs/areas/plugins.md` |
| 2 | `crates/core/src/engine.rs`, `crates/core/src/commands.rs`, `crates/core/src/tests.rs`, `crates/plugin/src/runtime.rs`, `crates/plugin/tests/plugins.rs`, `docs/areas/plugins.md` |
| 3 | `crates/plugin/src/runtime.rs`, `crates/plugin/tests/*.rs`, `docs/areas/plugins.md` |
| 4 | `plugins/area-summary/**` (remove the whole folder), `crates/plugin/tests/sample-plugin/**` (new WASM fixture), `crates/plugin/tests/sample.rs` (loads the built fixture), `crates/plugin/src/lib.rs` + `Cargo.toml` (`testing::sample_wasm`, the `testing` feature), `crates/plugin/tests/plugins.rs` + `tests/fixtures/fail_after_change.wat`, `crates/ui-egui/src/tests/plugins.rs` (without `include_bytes!`), `.github/workflows/ci.yml`, `docs/areas/plugins.md`, `crates/plugin/CLAUDE.md`, `crates/plugin-sdk/CLAUDE.md`, `README.md`, `ROADMAP.md` (check) |
| 5.1 | `crates/plugin/src/runtime.rs`, `crates/plugin/src/lib.rs` (test) |
| 5.2 | `crates/ui-egui/src/find.rs`, `crates/ui-egui/src/tests/*`, `docs/areas/plugins.md` |

## Appendix B. Acceptance checklist

- [ ] A plug-in with `permissions:["files"]` does not get the permission itself; the permission is granted
      in Manage > Plugins; the window shows the plug-in's name and the reason.
- [ ] No command that reads or writes `path` (including `schedule`, `export_crosscheck`,
      `export_fill_patterns`, `import_fill_patterns`, `compare_crosscheck`, `material.texture.path`) passes
      without the permission; the guard test fails on a new unmarked command.
- [ ] `table.grow` by a large delta and a declared huge table — a call error, not memory growth.
- [ ] The `plugins/` folder is gone both from git and from the working copy's filesystem; no file, test, CI
      step or document refers to `area-summary`; there is not a single committed `.wasm` in git.
- [ ] The guest SDK is checked end-to-end: `tests/sample.rs` loads the **built** module from
      `tests/sample-plugin`, not a committed one, and the test passes in both modes — with the fixture and
      without it (the second is a skip with a message; with `CI=true` — a panic).
- [ ] The maintainer's remark on item 4 is closed literally: the binary is removed from git; the test
      loads the built module; without `wasm32` — a skip with a message; CI builds the fixture before
      `cargo test`.
- [ ] The full example for plug-in authors remains in `docs/areas/plugins.md` (manifest + `export!` + two
      functions), and did not disappear together with `plugins/area-summary`.
- [ ] An interpreter panic does not lose the session's path and the plug-in registry.
- [ ] Ctrl+K finds plug-in functions and runs them.
- [ ] `fmt`, `clippy -D warnings`, `test --workspace`, `i18n check` — green (building the example is no
      longer needed).
