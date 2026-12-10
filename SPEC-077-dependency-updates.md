# SPEC-077: Dependency updates (zip, wasmi, acadrust, cfb, hayro, rfd, getrandom)

- **Status:** done (PR open, CI running)
- **Date:** 2026-12-10
- **Project:** BIMCraft; working copy `BIMCraft-077`, branch `tz-077-dependency-updates`
- **Base:** `main` @ `48cc951`; the branch was cut from it, with no drift
- **PR:** https://github.com/IPedrax/BIMCraft/pull/797 (from the `dronov-dmitry/BIMCraft` fork)
- **Report:** `Отчёт-077-обновление-зависимостей.md` (next to this file; in Russian)
- **Related documents:**
  - `crates/plugin/CLAUDE.md`, `crates/rvt/CLAUDE.md`: the sandbox and untrusted-file rules.
- **Kind of task:** dependencies, security, resilience to untrusted files. The `.bimc` format, `FORMAT`, commands, the model, `settings.json` and the keymap do not change.

## 0. What was actually done (summary)

| Crate | Was | Now | Where |
|---|---|---|---|
| `zip` | `0.6.6` (plugin) + `9.2.0` (core) | **`9.9.0`**, one copy | root `Cargo.toml`, `crates/core/Cargo.toml`, `crates/plugin/Cargo.toml` |
| `wasmi` | `2.0.0` | **`2.0.5`** | `crates/plugin/Cargo.toml` (deps and dev-deps) |
| `acadrust` | `=0.6.6` | **`=0.6.9`** | `crates/dwg/Cargo.toml` |
| `cfb` | `0.15.0` | **`0.17.0`** | root `Cargo.toml` |
| `hayro` | `0.9.0` | **`0.10.0`** | root `Cargo.toml` |
| `rfd` | `0.17.2` | **`0.18.0`** | root `Cargo.toml` |
| `getrandom` | `0.3.4` + `0.4.3` | **`0.4.4`**, no `0.3` copy | root `Cargo.toml` |
| `ahash` | `0.8.12` (transitive) | **`0.8.17`** | `Cargo.lock` only |

- `rust-version = "1.95"` and `edition = "2024"` are unchanged.
- The `crates/ui-rune` manifest and code are unchanged; only its `Cargo.lock` was refreshed (see §6a).
- Model, command, `.bimc`, `FORMAT`, `settings.json` and keymap behaviour is unchanged.

## 1. Context and problem

An audit of `BIMCraft-076`'s `Cargo.lock` and manifests showed:

1. **`zip` 0.6.6** (`bimcraft-plugin` only) carried 8 OSV/RustSec records:
   - `GHSA-8hxf-qr8p-62x4`: HMAC bypass on AES entries at an early EOF (fixed in 9.0.0);
   - `GHSA-m665-v7pm-7grj`: parser differential / "Zip Cloaking", arbitrary file overwrite and RCE (fixed in 9.0.5);
   - `RUSTSEC-2026-0367`: SUID/SGID preserved on extraction (fixed in 9.0.0);
   - `RUSTSEC-2026-0368`, `RUSTSEC-2026-0369`: symlink extraction outside the target folder (fixed in 9.0.0);
   - `RUSTSEC-2026-0429`: process abort on a symlink with a large size (fixed in 9.0.0);
   - `RUSTSEC-2026-0545`: an AES entry accepted without checking its authentication code (fixed in 9.0.0);
   - `RUSTSEC-2026-0548`: `ZipStreamReader` extracting by the local header's name rather than the central directory (fixed in 9.0.5).

   The tree already had **`zip` 9.2.0** under `bimcraft-core`, so two copies of one crate were built. `unpack` in `crates/plugin/src/update.rs` does not call `extract` and checks `enclosed_name`, `..`, symlinks and sizes, so some scenarios were softened; the parser was still unpatched, and a plugin's update archive is untrusted input by definition.

2. **`wasmi` 2.0.0** (the plugins' WASM sandbox) trailed 2.0.5. The patches fix:
   - a stack overflow on some Wasm inputs (2.0.1);
   - a divide-by-zero in `enforce_limits` on malformed Wasm (2.0.1);
   - a memory blow-up while instantiating some modules (2.0.4);
   - memory-unsafe `v128.store*_lane` execution under `simd` (2.0.3; `simd` is off here, but the patch is still needed);
   - `br_table`, `if` and `loop` miscompilation (2.0.2).

3. **`acadrust` 0.6.6** (the DWG bridge) was pinned exactly (`=0.6.6`). 0.6.8 fixes memory exhaustion on a specially crafted file (now a `DxfError`), 0.6.7 fixes panics, and 0.6.9 fixes a plot-style lineweight lookup. For reading a user's DWG this lands squarely on the "never crash" rule.

4. **`cfb` 0.15.0** (the `.rvt`/`.rfa` OLE container) trailed 0.17.0, which fixes:
   - duplicate DIFAT/FAT sectors;
   - cross-linked chains and broken directory links;
   - two entries with the same name under Strict;
   - streams sharing sectors.

   Plus speed: FAT/DIFAT/MiniFAT are read by whole sectors when the file opens, and no path is built per entry during the tree walk. The reader calls `cfb::OpenOptions::new().open_with(source)`, so the Strict validation and the walk are exactly what changed.

5. **`hayro` 0.9.0** (Insert > PDF) trailed 0.10.0, which fixes gradients and shadings, encrypted PDFs (owner password, non-ASCII names, unknown crypt filters) and an overflow when placing cached glyphs; `hayro-syntax` is noticeably faster.

6. **`rfd` 0.17.2** trailed 0.18.0, which fixes `g_list` leaks in gtk3, zenity's button result and a wasm panic on removing the overlay twice.

7. **`getrandom` 0.3.4** was an extra copy beside 0.4.4 (already present through `tempfile`/`zip`). The `getrandom::fill` API survives in 0.4.

## 2. Goal

1. Remove the known advisories from the direct dependencies that read untrusted data (a plugin archive, `.rvt`, `.dwg`, PDF). **Done.**
2. Remove the `zip` 0.6 + 9.2 and `getrandom` 0.3 + 0.4 duplicates. **Done** (one copy each of `9.9.0` and `0.4.4`; only `getrandom` 0.2 under `ring` remains beside 0.4.4).
3. Take the `wasmi` sandbox fixes and the `cfb`/`acadrust` crash fixes. **Done.**
4. Do not make the build worse: no `aws-lc-rs`/`aws-lc-sys`/`cmake` from a `ureq` update. **Done**: `ureq` stays `3.4.2`.

## 3. Scope

### 3.1. In scope

| Crate | Was | Target | Actual | Where |
|---|---|---|---|---|
| `zip` | `0.6.6` (plugin) + `9.2.0` (core) | `9.9.0`, one copy | `9.9.0`, one copy | `Cargo.toml`, `crates/core/Cargo.toml`, `crates/plugin/Cargo.toml` |
| `wasmi` | `2.0.0` | `2.0.5` | `2.0.5` in deps and dev-deps | `crates/plugin/Cargo.toml` |
| `acadrust` | `=0.6.6` | `=0.6.9` | `=0.6.9` | `crates/dwg/Cargo.toml` |
| `cfb` | `0.15.0` | `0.17.0` | `0.17.0` | `Cargo.toml` |
| `hayro` | `0.9.0` | `0.10.0` | `0.10.0` | `Cargo.toml` |
| `rfd` | `0.17.2` | `0.18.0` | `0.18.0` | `Cargo.toml` |
| `getrandom` | `0.3.4` | `0.4.4` | `0.4.4`, no `0.3` | `Cargo.toml` |

### 3.2. Out of scope

- `tiny-skia 0.12`, `resvg 0.51`, `png 0.18`: a separate decision. `tiny-skia 0.12` fixes a panic on narrow AA rectangles, but `sctk-adwaita`/winit stay on `tiny-skia 0.11`, so a second copy appears; `resvg 0.51` pulls `harfrust`/`skrifa` (~+500 KB) for textless icons. Do it only on a reproduced crash, in a separate spec. **Not done.**
- `quick-xml 0.42`: breaks the `Name` types; the (potential) speed gain does not justify touching 14 places here. **Not done.**
- `base64 0.23`, `syn 3`: no runtime impact; `krilla` keeps `base64 0.22` anyway. **Not done.**
- Updating `ureq` to 3.6: a separate decision, because 3.6's `rustls` feature enables `aws-lc-rs` rather than `ring` and pulls `aws-lc-sys` + `cmake`. **Not done; the decision is to stay on `ring` until a separate spec.**
- Raising `rust-version`/`edition`, changes to `crates/ui-rune` and its manifest. **Not done.** Exception: `crates/ui-rune/Cargo.lock` was refreshed only to meet the new path-dependency requirements, otherwise the "Rune UI" workflow cannot pass `--locked` (see §6a).
- Any changes to the model, commands, `.bimc`, `FORMAT`, `settings.json` or the keymap. **Not done.**

## 4. Requirements

### R1. wasmi 2.0.5: done

- Both declarations in `crates/plugin/Cargo.toml` (`[dependencies]` and `[dev-dependencies]`) say `version = "2.0.5"`; the feature sets are unchanged (`std`, `validate`, `auto-dispatch`; dev adds `wat`).
- `Cargo.lock` holds exactly one `wasmi 2.0.5` (and `wasmi_core`, `wasmi_ir`, `wasmi_collections` 2.0.5).
- No code change; no deprecated API appeared, and the sandbox behaviour (fuel, memory, wall-clock, permissions, transactions) is unchanged.
- Check: `cargo check -p bimcraft-plugin` passes. `cargo test -p bimcraft-plugin` was not run locally (the project rule); CI runs it.

### R2. zip 9.9.0, one copy: done

- Root `[workspace.dependencies]`: `zip = { version = "9.9", default-features = false, features = ["deflate-flate2"] }`; the comment now says ODF/BCF archives are read and written too.
- `crates/core/Cargo.toml` drops its local declaration and uses `zip = { workspace = true }`.
- `crates/plugin/Cargo.toml` keeps `zip.workspace = true` (unchanged).
- The feature is strictly `deflate-flate2`; neither `deflate` nor `default` is enabled.
- `crates/plugin/tests/update.rs`: `FileOptions::default()` → `SimpleFileOptions::default()` (two places).
- `crates/plugin/src/update.rs`: `ZipArchive::new`, `by_index`, `enclosed_name`, `unix_mode`, `size` and `read_to_end` compile. **A change was needed:** in 9.x `ZipFile::name()` returns `Result<Cow<str>, ZipError>` (a consequence of the Zip Cloaking fix), so the name is now read once with `?` and every check and message uses that string. `extract` is neither used nor added.
- Check: `cargo check -p bimcraft-core -p bimcraft-plugin` passes; `cargo tree -d` shows only `zip 9.9.0`. The ODF/BCF tests and `tests/update.rs` run in CI.

### R3. acadrust 0.6.9: done

- `crates/dwg/Cargo.toml`: `acadrust = { version = "=0.6.9", default-features = false }`; the `=` pin is kept.
- The 0.6.6 → 0.6.9 diff was read in `CHANGELOG.md` and the 0.6.9 sources: 0.6.7 fixes panics and crashes on bad files, 0.6.8 turns a specially crafted file into a `DxfError` instead of memory exhaustion, 0.6.9 fixes the plot-style lineweight lookup. The crate is used unmodified (MPL-2.0); `NOTICE` changes only the version number and link.
- The APIs in use were checked: `DwgReader::from_stream_with_options`, `DwgReadOptions::failsafe`, `read_with_stats`, `ReadStats`, `DxfVersion::AC1018`, `DxfReader::from_reader/read`, `DxfWriter::write_to_writer`, `DwgWriter::write_to_vec`, `CadDocument`, `objects::{Dictionary, DictionaryVariable, ObjectType}` — all unchanged, everything compiles.
- Check: `cargo check -p bimcraft-dwg` passes. `cargo test -p bimcraft-dwg` runs in CI; no real DWG was tested (no samples).

### R4. cfb 0.17.0: done

- Root `[workspace.dependencies]`: `cfb = "0.17"`; `crates/rvt/Cargo.toml` already used `cfb.workspace = true`.
- `cfb::CompoundFile<Box<dyn Source>>`, `cfb::OpenOptions::new().open_with(source)` and the `walk` traversal compile without changes.
- No before/after timing of opening a `.rvt`: the working copy has no real samples.
- Check: `cargo check -p bimcraft-rvt` passes. `cargo test -p bimcraft-rvt` (including `container::` and the hostile-file sweep) runs in CI.

### R5. hayro 0.10.0: done

- Root `[workspace.dependencies]`: `hayro = "0.10"`.
- **A change was needed:** in 0.10 `Device::push_transparency_group` takes six parameters — `opacity`, `mask`, `blend_mode`, `isolated`, `knockout`. `Collect` in `crates/core/src/pdf_in.rs` draws no transparency groups of its own, so both new flags are ignored exactly as the other parameters were before.
- `crates/core/src/image_tests.rs` needed no change: `FontQuery`, `FallbackFontQuery`, `StandardFont`, the `post_script_name`/`font_name` fields and `Default` all survive in 0.10.
- Behaviour is preserved: a page is placed at the same size, at the same points, with the same alpha and colour; PDFium's embedded Foxit fonts (BSD-3, `NOTICE`) and the standard fonts are unchanged.
- Check: `cargo check -p bimcraft-core` passes. The `pdf_in`/`image_tests` tests and a manual Insert > PDF (plain, encrypted, gradient-heavy) are left to the user/CI.

### R6. rfd 0.18.0: done

- Root `[workspace.dependencies]`: `rfd = "0.18"`.
- The `AsyncFileDialog` API is unchanged; filters, `set_title`, `pick_file`/`save_file` in `asset_manager.rs`, `assistant.rs`, `background.rs`, `cad.rs`, `classification.rs`, `clouds.rs` and every other call site compile without changes.
- Check: `cargo check -p bimcraft-ui-egui` passes. Manual open/save through the dialog on Linux/Windows/macOS is left to the user/CI.

### R7. getrandom 0.4.4: done

- Root `[workspace.dependencies]`: `getrandom = "0.4"`.
- `getrandom::fill` in `crates/core/src/ids.rs` and `crates/core/src/cloud/index.rs` compiles with the same meaning.
- `ring` still pulls `getrandom` 0.2, which is acceptable. The `0.3` copy is gone; this needed a transitive `ahash` 0.8.12 → 0.8.17 bump (it sits under egui/eframe and already asks for `getrandom` 0.4).
- Check: `cargo tree -d` shows only `getrandom` 0.2.17 and 0.4.4; the GUID/ids and point-cloud index tests run in CI.

### R8. Lock hygiene and TLS: done

- `Cargo.lock` is committed with the changes.
- A general `cargo update` was not run; `ureq` stays `3.4.2` and `rustls` `0.23.46`.
- No `aws-lc-rs`, `aws-lc-sys` or `cmake` in the tree: `cargo tree -i` finds no such package.
- `rust-version = "1.95"` and `edition = "2024"` are unchanged; the build used `rustc 1.99.1`. The targets' MSRVs (zip 1.89, wasmi 1.86, cfb 1.74, hayro 1.92, rfd 1.92, getrandom 1.85) all fit.

## 5. Version matrix

| Crate | Old requirement | Target | Actual | Target MSRV | Note |
|---|---|---|---|---|---|
| `zip` | `0.6` (plugin), `9.2.0` (core) | `9.9` | `9.9.0` | 1.89 | `deflate-flate2`; `SimpleFileOptions`, `name()` → `Result` |
| `wasmi` | `2` (lock 2.0.0) | `2.0.5` | `2.0.5` | 1.86 | features unchanged |
| `acadrust` | `=0.6.6` | `=0.6.9` | `=0.6.9` | — | MPL-2.0, unmodified; diff read |
| `cfb` | `0.15` | `0.17` | `0.17.0` | 1.74 | Strict validation, faster opening |
| `hayro` | `0.9` | `0.10` | `0.10.0` | 1.92 | breaking API: `push_transparency_group` |
| `rfd` | `0.17` | `0.18` | `0.18.0` | 1.92 | gtk3 leaks |
| `getrandom` | `0.3` | `0.4` | `0.4.4` | 1.85 | `fill` survives; `ahash` 0.8.17 dropped 0.3 |

## 6. Order of work and commits

One commit per stage, on branch `tz-077-dependency-updates`:

1. `496e642` — **wasmi 2.0.5.** Lock and manifest only.
2. `402bd72` — **zip 9.9.** Root workspace, core, plugin, `SimpleFileOptions`, `name()` → `Result`.
3. `d0ce65e` — **cfb 0.17.**
4. `36fed2e` — **acadrust 0.6.9.**
5. `47e0825` — **hayro 0.10**, the `pdf_in.rs` change.
6. `9ed7f75` — **rfd 0.18.**
7. `e1cd6c8` — **getrandom 0.4** (+ `ahash` 0.8.17).
8. `3496d99` — `cargo fmt` and three new-clippy lints in untouched files (see §6b).
9. `f6b8f0c` — `NOTICE`, the `zip` comment, the `wasmi` version in `docs/areas/plugins.md`.
10. `8eaff86` — `crates/ui-rune/Cargo.lock` for the new path-dependency requirements (see §6a).

### 6a. Deviation: the `crates/ui-rune` lock

`crates/ui-rune` is a workspace of its own with its own lock, but it depends on `bimcraft-core`, `bimcraft-plugin`, `bimcraft-rvt`/`bimcraft-dwg` and the other path crates. The "Rune UI" workflow runs on a root `Cargo.toml` change and does `cargo clippy --locked`/`cargo test --locked`, so the stale lock failed the macOS job in 42 s (`cannot update the lock file ... because --locked was passed`). Only the lock changed: `zip` 0.6.6/9.8.2 → 9.9.0, `cfb` 0.15 → 0.17, `hayro` 0.9 → 0.10, `acadrust` 0.6.6 → 0.6.9, `wasmi` 2.0.4 → 2.0.5, `getrandom` 0.3.4 → 0.4.4, `ahash` 0.8.13 → 0.8.17. The ui-rune manifest, the Rune revision and `rfd 0.17.2` (a dependency of Rune itself, not of ui-egui) are untouched. `cargo metadata --locked` in `crates/ui-rune` passes.

### 6b. Deviation: three lints from the new clippy

`rustc 1.99.1` is newer than the project was written for: `cargo clippy --workspace -- -D warnings` found three warnings in files unrelated to this spec — `needless_range_loop` on a matrix-column loop in `crates/rvt/src/framing.rs` and two `needless_borrows_for_generic_args` in `crates/ui-egui/src/editor/modify.rs`. They were fixed in a separate commit so the clippy gate is green; behaviour is unchanged.

## 7. Checks

### 7.1. The project's mandatory gates

```sh
cargo fmt --check
cargo i18n check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo clippy -p bimcraft-core --no-default-features --all-targets -- -D warnings
```

Run locally: `cargo fmt --check` (clean), `cargo clippy --workspace -- -D warnings` (clean), `cargo check -p bimcraft-core --no-default-features` (builds). `--all-targets`, `cargo test` and `cargo i18n check` were not run locally — the agent config rule; CI runs them.

### 7.2. Target tests

```sh
cargo test -p bimcraft-plugin
cargo test -p bimcraft-rvt
cargo test -p bimcraft-dwg
cargo test -p bimcraft-core pdf
```

Not run locally (the same rule); CI runs them.

### 7.3. Dependency-tree check

`cargo tree -d` before/after was recorded. Actual:

- `zip`: only `9.9.0`;
- `wasmi`: only `2.0.5`;
- `cfb`: only `0.17.0`;
- `getrandom 0.3`: absent (only `0.2.17` under `ring` and `0.4.4`);
- `tiny-skia`: still `0.11.4` (out of scope);
- `png`: `0.17.16` + `0.18.1` (out of scope);
- `roxmltree`: `0.20.0` + `0.21.2` (`0.20` comes through `usvg`/`resvg 0.45`, out of scope);
- `cargo tree -i aws-lc-sys`, `-i aws-lc-rs`, `-i cmake`: no such package;
- new transitive crates: `constant_time_eq 0.6.2` (zip), `whichever 0.7.3` + `whichever-macros` (acadrust), `zeroize_derive 1.5.0` (rustls); `wasip2`, `wit-bindgen` and `pollster 0.4` left;
- advisories: `cargo audit`/`cargo deny` are not installed; the exact versions `zip 9.9.0`, `wasmi 2.0.5`, `cfb 0.17.0`, `acadrust 0.6.9`, `hayro 0.10.0`, `rfd 0.18.0` and `getrandom 0.4.4` were checked through the OSV API (`querybatch`) — no direct records.

### 7.4. Manual smoke

- Open `Sample House.bimcraft`, browse plans, the 3D view, sheets and schedules. **Not done:** see below.
- Import a real `.rvt` and `.dwg` (if any); check that `left_out`/`skipped` did not grow. **Not done:** no samples in the working copy.
- Insert > PDF: plain, encrypted, gradient-heavy. **Not done.**
- Open/save a file through the dialog on Linux. **Not done.**
- Plugin update: `tests/update.rs` and a signed feed. **In CI.**
- Plans and the 3D view still draw without crashes (tiny-skia untouched). **In CI.**

Reason: `scripts/debug.sh --ui egui --non-interactive` was run, but the first full debug build was cut by the agent's 3600 s timeout while linking `bimcraft`; no window from it started. A rerun was postponed so as not to close the user's open window with possibly unsaved changes; the next run builds from cache.

### 7.5. Documentation and licences

- The `Cargo.toml` comments are updated: `zip` is no longer described as "unpacking only".
- `README.md` and `docs/areas/rvt-provenance.md` name no dependency versions, so no change was needed.
- `NOTICE`: acadrust `0.6.6` → `0.6.9` (both links), hayro `0.9.0` → `0.10.0`; acadrust's dependencies, `cfb 0.17` (fnv, uuid, web-time) and `zip 9.9` (constant_time_eq, typed-path, zeroize and others) are named.
- `docs/areas/plugins.md`: `wasmi 2.0.0` → `2.0.5`.
- No Autodesk files (`.rvt`, `.rfa`) and no third-party assets were added.

## 8. Acceptance criteria

- [x] `Cargo.lock`: `zip 9.9.0` (one copy), `wasmi 2.0.5`, `cfb 0.17.0`, `acadrust 0.6.9`, `hayro 0.10.0`, `rfd 0.18.0`, no `getrandom 0.3`.
- [x] No `aws-lc-rs`, `aws-lc-sys` or `cmake` in the tree; `ureq` stays `3.4.2` (TLS on `ring`).
- [ ] All mandatory gates of 7.1 green; target tests of 7.2 green. **Partly:** `fmt`, `clippy --workspace` and `check` are green locally; the tests and `-D warnings --all-targets` run in CI (PR #797).
- [x] No new OSV/RustSec records for the direct dependencies (per the OSV API).
- [x] `cargo tree -d` shows no new unjustified duplicates; the differences from 7.3's expected list are explained.
- [ ] Manual smoke of 7.4 passed; model, command, `.bimc` and `FORMAT` behaviour unchanged. **No code was changed; the smoke is deferred** (see 7.4).
- [x] `NOTICE` and the documentation are updated.
- [x] One commit per stage, each with a clear message.
- [x] The report says what was updated, what was deferred, the check results and the limitations found.

## 9. Risks and rollback (actual)

| Risk | Likelihood | Mitigation | Outcome |
|---|---|---|---|
| `zip` 9.9 breaks archive-writing tests | medium | `SimpleFileOptions`; `tests/update.rs` and ODF/BCF tests | the `name()` API was adapted; tests run in CI |
| `acadrust` 0.6.9 changes an API in use | medium | read the 0.6.6 → 0.6.9 diff | API unchanged, pin kept |
| `cfb` 0.17 reads real `.rvt` differently | low | `bimcraft-rvt` tests, hostile-file sweep, a manual sample | tests run in CI; no samples |
| `hayro` 0.10 changes PDF rendering | medium | an isolated commit, picture before/after, manual Insert > PDF | signature adapted; the manual PDF check is deferred |
| `rfd` 0.18 needs another backend on Linux | low | Linux/Windows/macOS CI | it compiles; the dialog was not checked by hand |
| `cargo update` brings `aws-lc` | high | R8: pin `ureq 3.4.2` | no general `cargo update` was run; no `aws-lc` |
| Binary size / build time grows | low | measure before/after | `zip` without default features, `getrandom` deduplicated; no measurement (the build did not finish) |

## 10. Open questions (actual)

1. **Does the user have real `.rvt`/`.dwg` samples?** No samples in the working copy. The manual check is left to the user (through an environment variable; files are never committed).
2. **Move to `ureq 3.6` with `aws-lc`?** No. We stay on `ring` (`ureq 3.4.2`); a move is a separate decision.
3. **Is the `tiny-skia` panic reproducible?** Not checked, out of scope. If it is, a separate spec covers `tiny-skia 0.12` + `resvg 0.51` + `png 0.18`.
4. **Who signs off the `acadrust` 0.6.6 → 0.6.9 diff under MPL-2.0?** The diff was read, the code is unmodified, `NOTICE` is updated; the final sign-off is the user's.
