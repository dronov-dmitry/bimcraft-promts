# SPEC-059.1. Features and core split: stop building all IO into every binary

Status: **Phase A implemented; Phase B started**. PR: https://github.com/IPedrax/BIMCraft/pull/770
Date: 2026-12-07; updated: 2026-12-08
Project: BIMCraft; working copy `BIMCraft-059`, branch `tz-059`
Related: `crates/core/Cargo.toml`, `crates/core/src/lib.rs`, `crates/core-model/`,
`crates/core-io/`, `apps/bimcraft-cli/Cargo.toml`, `apps/bimcraft/Cargo.toml`,
`.github/workflows/ci.yml`, `.github/workflows/rune-ui.yml`, `docs/build-features.md`,
`SPEC-059.2-domain-move-and-crates.md`.

Task type: architectural build refactoring. Behaviour and the `.bimc` format do not change;
public paths `bimcraft_core::*` are preserved through re-exports.

> **Summary.**
>
> 1. `crates/core` now has a `[features]` section; `pdf`, `ifc`, `dxf`, `xlsx`,
>    `jpegxl` and `proj` can be left out of the build. `rvt` is not part of the core:
>    `bimcraft-core` does not depend on `bimcraft-rvt`.
> 2. The target split is `core-model`, `core-engine`, `core-render`, `core-io`;
>    `bimcraft-core` stays as a facade with re-exports.
> 3. CLI/MCP and headless builds get a minimal set; the full build
>    remains the default set.
> 4. The `Minimal core` CI job verifies the minimal build and the absence of
>    `krilla`, `hayro`, `jxl-oxide`, `zune-jpegxl`, `proj4rs`, `quick-xml`.
>
> **Already done:** features, the minimal build, `core-model`, `core-io`,
> moving command handlers out of the domain modules, CI and documentation.
> **What remains:** the physical move of `model` and the tests, then `core-render`,
> `core-engine`, `core-io` — that is `SPEC-059.2`.

## 1. The problem

At the time of writing (2026-12-07) `crates/core` is 316,766 lines in 465 files.
That is not just the model and commands, but also rendering, PDF, IFC, DXF, XLSX, STEP import,
JPEG/JPEG XL, cartography and fonts. `crates/core/Cargo.toml` **had no `[features]`
section**, so all dependencies were compiled all the time. It has one now; below is the
original picture the task was set from:

- `krilla`, `hayro`, `flate2` — PDF;
- `zune-jpeg`, `zune-jpegxl`, `zune-core`, `jxl-oxide`, `tiny-skia`, `jpeg-encoder` — images;
- `proj4rs`, `crs-definitions` — WGS84 coordinates;
- `zip`, `quick-xml` — `.bimc`, XLSX, IFC XML;
- `ttf-parser` — fonts;
- `rayon`, `rustix`, `cap`, `sysinfo` — parallelism, filesystem, memory.

Practical consequences:

1. `bimcraft-cli mcp` — a server that needs commands and JSON — built PDF,
   JPEG XL and PROJ.
2. Clean and incremental build times grow on all platforms.
3. The binary carries licences and code that never runs in a headless scenario.
4. It was impossible to build an "embeddable core" without the IO stack.
5. Any change in an IO module invalidated the build of every consumer.

After Phase A items 1 and 4 are closed for the minimal build: `model,engine`
does not pull PDF/JPEG XL/PROJ/XML, and `bimcraft-cli commands` works. Items 2,
3 and 5 remain partly open: the full build is unchanged, and the physical crate
split is `SPEC-059.2`.

At the same time `model.rs` (15,397 lines) and `commands.rs` (29,595 lines) already
mix domain logic, JSON parsing, file work and drawing. Splitting the build is the
first step towards splitting responsibilities.

## 2. Goals

1. Introduce features in `crates/core` without changing the default behaviour.
2. Define and fix the layers and their dependencies:

   ```text
   core-model   — geom, model, ids, units, materials, families, graphics, phasing
   core-engine  — engine, commands, snap, schedule (without rendering)
   core-render  — render, view3d, font, texture, paint, sheet, pdf
   core-io      — bimc, ifc, import, export, dxf, xlsx, step
   bimcraft-core — facade: pub use core_model::*; pub use core_render::*; ...
   ```

3. Provide a minimal build: `core-model` + `core-engine` + `bimc`
   (without PDF, IFC, DXF, XLSX, JPEG XL).
4. Verify the build matrix in CI.
5. Preserve all current public paths `bimcraft_core::...` and `FORMAT`.

## 3. Non-goals

- Do not rewrite commands and the model.
- Do not change the `.bimc` format; `FORMAT` is not bumped.
- Do not change the behaviour of plugins, PyAddins, MCP.
- Do not move the UI out — that is SPEC-061.
- Do not introduce dynamic loading of IO modules.

## 4. Target architecture

### 4.1. Phase A: features inside one crate

Phase A is implemented. Actual `crates/core/Cargo.toml`:

```toml
[features]
default = ["pdf", "ifc", "dxf", "xlsx", "render", "jpegxl", "proj"]
model   = []
engine  = ["model"]
render  = ["engine"]
pdf     = ["render", "dep:krilla", "dep:hayro"]
ifc     = ["model"]
dxf     = ["model"]
xlsx    = ["model", "dep:quick-xml", "bimcraft-core-io/odt"]
jpegxl  = ["render", "dep:zune-jpegxl"]
proj    = ["model", "bimcraft-core-model/proj"]
```

Differences from the original plan:

- `rvt` is not a core feature: `bimcraft-core` does not depend on `bimcraft-rvt`
  (clean-room rule, `docs/rvt-provenance.md`); Revit stays a CLI/desktop feature.
- `flate2` and `zip` remain mandatory: they are needed for `.bimc` and XLSX.
- `ifc`, `dxf` and `render` are still declared as layer markers: their modules
  are still compiled all the time because the model stores their types. That is
  work for `SPEC-059.2`.
- `proj` now enables `bimcraft-core-model/proj` instead of `dep:proj4rs` in the core.

Modules in `lib.rs` are wrapped:

```rust
#[cfg(feature = "pdf")]
pub mod pdf;
#[cfg(feature = "ifc")]
pub mod ifc;
#[cfg(feature = "dxf")]
pub mod dxf;
```

Commands that need a disabled layer remain in the registry but return a
clear error:

```text
`export` with `pdf` needs BIMCraft built with the `pdf` feature
```

This matters: `catalog()` and MCP must not silently "lose" commands — otherwise
the agent gets `unknown command` instead of an explanation.

### 4.2. Phase B: separate crates

After the features stabilise:

| Crate | Contents | Depends on | Status |
|---|---|---|---|
| `bimcraft-core-model` | `categories`, `codec`, `colour`, `crs`, `geom`, `ids`, `ifc_data`, `params`, `shared`, `skeleton`, `units`, `world` | `i18n`, `serde`, `serde_json`, `getrandom`, `crs-definitions`, `proj4rs` (optional) | created; `model` and the rest of the domain are still in the core |
| `bimcraft-core-engine` | `engine`, `commands`, `snap`, `schedule`, `shortcuts`, `selection` | `core-model`, `core-render`, `core-io` | not created |
| `bimcraft-core-render` | `render`, `view3d`, `font`, `texture`, `paint`, `sheet`, `pdf` | `core-model`, `tiny-skia`, `ttf-parser` | not created |
| `bimcraft-core-io` | `files`, `xlsx`, `odt`; later `bimc`, `ifc`, `import`, `export`, `dxf`, `step`, `bcf` | `core-model`, `core-render` (for PNG/PDF) | partially created |
| `bimcraft-core` | facade: `pub use` + a few cross-cutting functions | all four | currently both implementation and facade |

The facade is mandatory: it preserves `bimcraft_core::model::Model`,
`bimcraft_core::render::draw`, and so on. The internal crates are not published in
the documentation as a stable API.

### 4.3. Dependency rules

1. `core-model` knows nothing about files, rendering or `Session`.
2. `core-engine` knows nothing about PDF/IFC/DXF; IO commands are called through
   `core-io` registration or through the facade.
3. `core-render` does not mutate the model.
4. `core-io` is the only layer that reads/writes files.
5. No internal crate depends on the UI, plugins or the network.

## 5. Migration and compatibility

1. **Phase A — done in PR #770**: `[features]`, `cfg` attributes, error
   stubs, the `Minimal core` CI job, documentation. The default behaviour
   is identical to before.
2. **Phase B — started in PR #770**: `core-model` and `core-io` created,
   command handlers moved out of the domain modules. The physical move of
   `model` and the tests is `SPEC-059.2`.
3. At every step `cargo check --workspace`, `cargo fmt --check`,
   `cargo clippy` and the full test set must be green; the tests
   are run by CI.
4. `Cargo.lock` is updated once per PR; `--locked` in the release jobs.
   For the separate `crates/ui-rune` workspace its own `Cargo.lock` is updated
   together with the core dependencies.
5. `FORMAT` does not change; old `.bimc` files are read as before.

## 6. Test plan

1. **Build matrix** in CI (implemented):

   | Build | Command | Status |
   |---|---|---|
   | minimal | `cargo check -p bimcraft-core --no-default-features --features model,engine` | job `Minimal core` |
   | headless CLI | `cargo build -p bimcraft-cli --no-default-features --features model,engine` | job `Minimal core` |
   | catalogue | `./target/debug/bimcraft-cli commands` + check for `pdf_pages`, `catalogue_*`, `odt_*`, `bcf_*` | job `Minimal core` |
   | full | `cargo check --workspace` / `cargo test --workspace` | job `check` |
   | Rune | `.github/workflows/rune-ui.yml` | separate workflow |

2. **Dependency tree check**: the `Minimal core` job runs
   `cargo tree -p bimcraft-cli --no-default-features --features model,engine`
   and fails if `krilla`, `hayro`, `jxl-oxide`, `zune-jpegxl`,
   `proj4rs` or `quick-xml` is present.
3. **Catalogue check**: with the feature disabled, `list_commands`/`catalog`
   contains the command and its error, not `unknown command`.
4. **Behaviour regression**: the existing `crates/core` tests unchanged;
   after the domain move — `cargo test --workspace` in CI.
5. **Measurements**: time of `cargo build -p bimcraft-cli` and binary size before/after;
   the goal is a full build no worse and a minimal build smaller. Measurements are not yet
   attached to the PR; the methodology is in `SPEC-059.2`.

## 7. Acceptance criteria

1. ✅ `crates/core/Cargo.toml` has `[features]`; `default` keeps the full set.
2. ✅ `cargo check -p bimcraft-core --no-default-features --features model,engine`
   passes and does not pull PDF/JPEG XL/PROJ/XML. Measurement: 127 → 57 unique
   normal dependencies of the core.
3. ✅ `bimcraft-cli commands` works on the minimal build; commands with
   disabled layers stay in the catalogue and return an error naming the feature.
4. ⏳ Full build and tests — verified by the CI of PR #770; `.bimc` and `FORMAT`
   are unchanged.
5. ✅ CI contains the `Minimal core` job and the `cargo tree` check.
6. ✅ Documentation: `README`, `docs/build-features.md`, `CLAUDE.md`.

## 8. Implementation stages

1. ✅ **Stage 1.** Baseline captured: `cargo tree`, `cargo check` time,
   binary sizes; full measurements for the PR — per the `SPEC-059.2` methodology.
2. ✅ **Stage 2.** `[features]` + `cfg` in `lib.rs`; error stubs for
   disabled commands and formats.
3. ✅ **Stage 3.** The `Minimal core` CI job, `cargo tree` and catalogue checks.
4. ◐ **Stage 4.** `core-model` created (13 modules), but `model` and the domain are still
   physically in the core; the move and the tests are `SPEC-059.2`.
5. ⏳ **Stage 5.** `core-render` not created.
6. ◐ **Stage 6.** `core-io` partially created (`files`, `xlsx`, `odt`);
   `core-engine` not created.
7. ◐ **Stage 7.** Documentation updated; release jobs unchanged.

## 9. Risks and open questions

1. ✅ **Feature unification in the workspace.** Decided: the CLI and internal crates
   use `default-features = false` and explicit features; CI checks the tree.
2. ◐ **`cfg` growth.** Features sit on module boundaries; `ifc`/`dxf`/`render`
   are still markers, and their `cfg` growth is in `SPEC-059.2`.
3. ✅ **Commands without a layer.** An error naming the feature was chosen; the catalogue
   does not lose commands. Formats without a layer are shown as `Planned`.
4. ✅ **CI time.** The minimal build is `check`/`build` of the CLI only, the full one is
   `test`; the `Minimal core` job was added.
5. ◐ **Public API.** Re-exports preserve paths; part of `pub(crate)` has already been
   widened, the rest comes with the physical move (`SPEC-059.2`).

## 10. Definition of Done

- [x] `[features]` in `crates/core/Cargo.toml`, `default` — the full set.
- [x] The minimal build passes and does not pull forbidden dependencies
      (127 → 57 unique normal dependencies of the core).
- [x] Build matrix and `cargo tree` check in CI (`Minimal core`).
- [ ] All existing tests green — verified by the CI of PR #770.
- [x] `.bimc`/`FORMAT` unchanged.
- [x] `README`, `docs/build-features.md`, `CLAUDE.md`,
      `Cargo.toml` comments updated.
- [ ] Build time and binary size measurements attached to the PR: the methodology
      is described, full measurements — after CI stabilises.

## 11. Actual state as of 2026-12-08

**Done in PR #770:**

- core features and the minimal `model,engine` build;
- `bimcraft-core-model` (13 modules) and `bimcraft-core-io` (`files`, `xlsx`, `odt`);
- moving handlers out of the domain modules: `groups`, `framing`, `clash`,
  `standard_colors`, `relevel`, `timber`, `rooms`, `constraints`, `elevation`,
  `project_info`, `classification`, `parameters`, `codes`, `schedule`;
- `element_json_with` and helpers — in `model_json.rs`;
- the `Minimal core` CI job, catalogue and `cargo tree` checks;
- `README`, `docs/build-features.md`, `CLAUDE.md`.

**The domain no longer references `engine`/`commands` outside tests.** Only the
engine/IO service modules remain: `shortcuts`, `sample/tower`,
`sample/highrise`, `progress`, `codes/diff_demand`, `autosave`.

**Not done:** the physical move of `model` and the tests into `core-model`,
`core-render`, `core-engine`, the full `core-io`. That is `SPEC-059.2`.

**CI:** PR #770; after the first run the outdated
`crates/ui-rune/Cargo.lock` and the translation catalogues (`cargo i18n update`)
were fixed, and a re-run was started.
