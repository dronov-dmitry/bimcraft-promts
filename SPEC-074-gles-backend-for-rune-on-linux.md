# SPEC-074. GLES backend for Rune on Linux: enable it in the current tree and verify

Status: **partially implemented** — GL is enabled and verified on the Fermi machine, the
PR's CI is green, and the screen-unit zoom (Rune f9281c3) and the edge margin are done;
measurements and the adapter policy are still ahead
Date: 2026-12-08
Project: BIMCraft; working copy `BIMCraft-074`, branch `tz-074`;
commits `6a6328f` (GL), `50e1fed` (smooth zoom, `Live`) and `0f2a031` (Rune f9281c3,
`ScreenScale::ALL`, edge margin); PR https://github.com/IPedrax/BIMCraft/pull/771
Related: `crates/ui-rune/Cargo.toml` (Rune — line 55, `[patch.crates-io]` —
lines 70–79, `[features]` — 21–25, `[profile.release]` — 115),
`crates/ui-rune/src/software.rs`, `crates/ui-rune/src/main.rs`,
`docs/areas/rune-ui.md` ("What costs what with no graphics card" and
"Choosing the CPU renderer"), `ci/measure-ui.sh`, `ci/measure-all.sh`,
`.github/workflows/rune-ui.yml`, `NOTICE`, `Cargo.lock` inside `crates/ui-rune`.
External: Rune `3c25119c6f618f3bf4f4e14584fffc564087eed5` (2026-12-01), its
`rune-gpu`, `rune/src/render/device.rs`, `rune-gpu/src/pick.rs`,
`vendor/wgpu-hal`; wgpu `~30.0.1`; discussion
`https://github.com/IPedrax/BIMCraft/discussions/751` (the Fermi measurements and
the recommendation to move to Rune); Mesa 25.2.8 / GL 4.3 / X11 on a machine with
a Quadro 600 (GF108GL, Fermi).

This is the English edition of `ТЗ-074-GLES-бэкенд-Rune-на-Linux.md`; keep the
two in step when either changes.

Task type: a platform rendering backend. The model, commands, `.bimc` format,
`settings.json`, export and the look of the interface do not change. This is not
a migration or a feature port: only Rune's drawing path on Linux.

Implementation: **variant A** was chosen — a Linux-only `wgpu` dependency with
`gles` (see 2.1), with no separate build feature. Verified on Fermi: Rune chose
`GPU "NVC1" (wgpu; Gl, Other)`, a headless snapshot of the sample house renders
14,683 instances, the window holds EGL/gallium and `/dev/dri/renderD128`;
`cargo check` and the debug build via `scripts/debug.sh` passed. Tests were not run
locally (the project rule); the PR's CI runs them. Measurements and the Vulkan
policy are not done. Beyond the spec, the same branch also adds smooth wheel zoom
and `Live` by default (`50e1fed`), and `0f2a031` — see section 11.

> **In short.**
>
> 1. On Linux Rune compiles `wgpu` with the `vulkan` backend only
>    (`rune-gpu/Cargo.toml:76`); `gles` is enabled for Android alone
>    (`:72`). Hence `gl support not compiled in` on Fermi.
> 2. The backend itself is enabled **in the current tree**: `crates/ui-rune`
>    gets a target dependency on the same `wgpu ~30.0.1` with the `gles`
>    feature; Cargo unifies features, and Rune's `Backends::all()`
>    (`device.rs:463–466`) starts to see the Mesa GL adapter.
> 3. Adapter choice belongs to Rune (`pick.rs`): `WGPU_ADAPTER_NAME`,
>    `WGPU_POWER_PREF`, then the compositor's PCI device, then `LowPower`; there
>    is no hard "Vulkan only" (`device.rs:297` takes the intersection with the
>    adapter's features). So once GL is in, it can be forced with
>    `WGPU_ADAPTER_NAME=NVC1`.
> 4. **There is no guarantee that Rune's renderer runs on GL**: Rune has not
>    been tested on desktop GL, and wgpu's GL backend lacks some capabilities
>    (storage buffers in the springs, `rune-gpu/src/springs.rs:109`; formats,
>    `DUAL_SOURCE_BLENDING`, `IMMEDIATES`, limits). If device or pipeline
>    creation fails, that is upstream Rune, not a manifest line.
> 5. The task therefore has two outcomes: "it enabled and works" — keep it
>    behind a flag/condition; "it does not" — record the exact error, roll back
>    and file an upstream issue. The CPU painter (`--software`) always remains.
> 6. The main risk is not GL itself but **a change of adapter choice on machines
>    where Vulkan works**: GL must not silently replace Vulkan there. That is a
>    separate requirement with a check and, if needed, an upstream policy.

## 1. Starting point

### 1.1. What discussion #751 established

The machine: Linux, Intel Xeon E3-1280 v2, 23 GB, NVIDIA Quadro 600 (GF108GL,
Fermi), Mesa 25.2.8, X11. The old egui build 0.12.0 ran through OpenGL 4.3;
Rune finds no Vulkan adapter (only lavapipe, a CPU device) and, since GLES is not
compiled, falls back to its CPU painter. The absolute numbers are therefore worse:

| Scenario (dense plan, 160.6k primitives) | egui 0.12.0 (GL) | Rune CPU `Exact` | Rune CPU `Live` |
|---|---:|---:|---:|
| pointer move | 5.5 ms | 12.55 ms | 12.75 ms |
| wheel (zoom) | 8.6 ms | 191.4 ms | 51.6 ms |
| pan | 5.0 ms | 101.5 ms | 19.0 ms |

The causes of the slow Rune front end (P0 in the discussion): unindexed
`pick_all`, `paint::lit` scanning every primitive, the `Exact` camera on Linux,
and no background worker. That is separate work; **it is not part of this
spec**, but it affects the targets: GL removes rasterization, not the O(N)
passes.

### 1.2. What Rune's sources say (revision `3c25119`)

Cache path: `~/.cargo/git/checkouts/rune-c9b805e9ed8a3730/3c25119/`.

- `crates/rune-gpu/Cargo.toml:70–76`: Android — `wgpu` with `gles`; Linux —
  `wgpu` with `vulkan` (and only that).
- `crates/rune/Cargo.toml:241` — `gles` for Android; `:259` — `vulkan` for the
  other non-Windows/non-Apple targets.
- `crates/rune/src/render/device.rs:463–466`: `wgpu_instance()` on non-Windows is
  `Backends::all()`, that is "every compiled backend", with no hard list.
- `crates/rune/src/render/device.rs:543`: `InstanceDescriptor` gets those
  `backends`; on Linux `create_linux_instance` (direct Vulkan ICD) sits on top,
  but that restricts **Vulkan drivers**, not GL.
- `crates/rune/src/render/device.rs:293–297`:
  `required_features = adapter.features() & optional_features` — Rune does not
  require features the adapter lacks.
- `crates/rune-gpu/src/pick.rs:113–160` (`pick`) and `165–190`
  (`pick_software`): adapter choice through
  `enumerate_adapters(Backends::all())`/`request_adapter`; reads
  `WGPU_ADAPTER_NAME` (`:123`) and `WGPU_POWER_PREF`; `WGPU_BACKEND` is not
  used because the backend list is explicit.
- `crates/rune-gpu/src/springs.rs:109`: a storage buffer (animation springs) —
  the main candidate for GL incompatibility.
- `crates/rune-gpu/Cargo.toml:16–17`: `metal-backend` is Apple-only; it does not
  participate on Linux.

So enabling GL is feature unification, not a Rune patch. But whether the
renderer works on GL is a property of Rune/wgpu that has to be verified.

### 1.3. What the tree already has

- `crates/ui-rune` is a workspace of its own with its own `Cargo.lock`, toolchain
  1.99.1, and `[patch.crates-io]` for `winit`, `wgpu-hal`, `naga` and accesskit;
  `rune` is pinned by `rev`.
- `--software` (`src/software.rs`) sets `CpuFirst::Only`; Rune's CPU painter
  repaints changed tiles and is much cheaper than egui on GPU-less machines (CI:
  0.178 versus 1.23–1.36 cores on pointer moves; 91 versus 461–495 MB).
- CI `rune-ui.yml` runs fmt, clippy and tests on Linux/Windows/macOS and measures
  on runners without a card (lavapipe/WARP), often with `--software`.

## 2. What we do

### 2.1. Enabling the backend

Add a target dependency on the same `wgpu` to `crates/ui-rune/Cargo.toml`:

```toml
[target.'cfg(target_os = "linux")'.dependencies]
# Brings wgpu's GL backend into the graph so Rune's Backends::all() can see a
# GL adapter (Mesa) on machines without a Vulkan adapter. Features unify with
# Rune's wgpu ~30.0.1; nothing in this crate calls wgpu directly.
wgpu = { version = "~30.0.1", default-features = false, features = ["gles"] }
```

Two delivery options:

- **A. Always for Linux** (simpler): the dependency is in the manifest, Linux
  builds get it; rollback means deleting the line.
- **B. Behind a feature** (recommended if release packaging can pass
  `--features`): make the dependency optional and add a `gles = ["dep:wgpu"]`
  feature; build Linux releases with `--features gles`, the rest without. That
  makes rollback possible without touching code and lets two binaries be compared
  on one machine.

The version must be `~30.0.1` — as in Rune's workspace (`Cargo.toml:267`) —
otherwise Cargo takes two `wgpu` versions and the features do not unify. The
`wgpu-hal` and `naga` patches are already in `[patch.crates-io]`; `wgpu` itself
is not patched.

After the edit, run `cargo update` inside `crates/ui-rune` (or build) and commit
`crates/ui-rune/Cargo.lock`: the new dependency changes the lock, and `--locked`
without the update fails.

### 2.2. Checking the adapter choice

1. Build release in `crates/ui-rune` (the implementer runs the build on an
   explicit request; it was not run for this spec).
2. Run `--sample` (and `--highrise`, and the dense plan from the discussion) and
   see which adapter is chosen: Rune marks `gpu.adapter` (`device.rs`,
   `marks::note`), and `RUST_LOG=wgpu=info` helps too.
3. If Vulkan (lavapipe) or nothing is chosen, force GL:
   `WGPU_ADAPTER_NAME=NVC1` (the adapter name from `glxinfo -B`; the old egui log
   said `NVC1`) and/or `WGPU_POWER_PREF=low|high`.
4. Make sure `Backends::all()` really contains `Gl`: otherwise the error stays
   `gl support not compiled in` and the feature was not picked up (check
   `cargo tree -e features -i wgpu`).

### 2.3. Checking the renderer

If an adapter is chosen but device/pipeline creation fails, keep the exact wgpu
error (validation names the missing feature/limit): `WGPU_VALIDATION=1` (or
`RUST_LOG=wgpu_core=warn`). Then decide:

- an error in storage buffers/formats/`IMMEDIATES` → Rune's GL path is
  incomplete; that is upstream (an issue with the error and the Rune/wgpu
  version), locally a rollback;
- a surface/EGL error → check X11/Wayland, `LIBGL_ALWAYS_SOFTWARE`, and that Rune
  is built with the GLES `wgpu-hal` patch;
- an error only on one driver → record it in the report; possibly keep GL behind
  a flag "for this machine" and leave the default as it was.

## 3. Requirements

- **R1. Linux only.** Windows (DX12/WARP) and macOS (Metal) do not change: the
  dependency is target-specific; their lock/features and behaviour stay the same.
- **R2. No silent substitution of Vulkan by GL.** On a machine with working
  hardware Vulkan the default choice stays Vulkan (or as before). Check the
  adapter log before/after; if it substitutes, decide: an upstream "Vulkan when
  present" policy or an explicit `WGPU_ADAPTER_NAME`, but do not change behaviour
  silently.
- **R3. On a machine without Vulkan (Fermi) GL is chosen.** The log shows backend
  `Gl` and the Mesa adapter; Rune no longer falls back to the CPU painter by
  default.
- **R4. The picture is correct.** Sample house, highrise and the dense plan look
  as on the CPU painter; the only acceptable differences are GL antialiasing and
  dithering, listed in the report. No broken layers (plan, selection, Properties,
  ribbon).
- **R5. Rollback and fallback.** `--software` still forces the CPU painter; on a
  GL device error Rune must fall back to the CPU (or give a clear error and not
  crash); removing the dependency restores the old behaviour.
- **R6. CI is stable.** `ci/measure-*` with `--software` gives the old numbers;
  the Linux build in `rune-ui.yml` is green. If possible, a separate GL-on-llvmpipe
  (Xvfb) job as a smoke, without a timing gate.
- **R7. No Rune fork.** The edit is only in `crates/ui-rune` (the manifest and, at
  most, a little code). If a Rune patch is needed, that is a separate decision (an
  upstream issue or vendoring), not part of this spec.
- **R8. Documentation.** `docs/areas/rune-ui.md`: a new section "GL on Linux: how
  to enable it, what is measured, what remains upstream"; `crates/ui-rune/CLAUDE.md`
  — how to rebuild with the feature and how to force the adapter.
- **R9. Measurements and report.** Before/after on Fermi and on a Vulkan machine:
  adapter, pointer move, wheel, pan, start, memory; the method as in #751 and
  `ci/measure-ui.sh`.

## 4. Stages

### Stage 0. Baseline and reproduction — partial

- Build the current `BIMCraft-059.1` in `crates/ui-rune`.
- Reproduce the #751 environment on Fermi: `--sample`, the 20k-wall dense plan,
  `xte`/`/proc`, and record the `no GPU adapter … gl support not compiled in`
  error.
- Record the CPU painter and `--software` baseline numbers.
- Check that Mesa's GL 4.3 is available (`glxinfo -B`/EGL) and that the system has
  a GL adapter wgpu GLES can take.

### Stage A. Enable and first launch — done (variant A)

- Manifest edit (2.1), variant A or B; lock; build.
- Launch on Fermi; force `WGPU_ADAPTER_NAME` if needed.
- Exit criterion: backend `Gl` in the log; the window draws.

### Stage B. Renderer compatibility — partial (sample; highrise/dense not run)

- Run sample/highrise/dense; watch for validation, pipeline and format errors.
- If it all works, move to measurements.
- If not, classify the error (2.3) and decide: "wait for upstream", "keep behind a
  flag for Fermi", "roll back".

### Stage C. Adapter policy — not done

- On a machine with hardware Vulkan (or lavapipe + NVIDIA Vulkan), check that the
  default choice is Vulkan, not GL.
- If GL wins, record it as an R2 regression and choose: upstream (a "Vulkan is
  preferred" policy), or a documented `WGPU_ADAPTER_NAME` for those who want GL,
  or GL only behind a build feature/flag.

### Stage D. Measurements — not done

- On Fermi: sample house, highrise, dense plan; pointer move, wheel, pan, start,
  memory; compare with the CPU painter and with egui 0.12.0 GL from #751.
- On a Vulkan machine: the same scenarios before/after enabling the feature (R2
  regression).
- Expectation: wheel/pan on the dense plan approach egui GL (8.6/5.0 ms) or are at
  least several times better than the CPU painter (191/101 ms). Hover stays O(N)
  (12.55 ms) until P0 — that is not this task's goal.

### Stage E. Visual check — partial (sample, MCP)

- Sample/highrise/dense: plan, selection, Properties, ribbon/palette, dialogs.
- Record the differences between GL and the CPU painter (AA, dithering, widths)
  and decide whether they are acceptable (R4).
- Check `--software` and rollback.

### Stage F. CI, documentation, decision — CI green; measurements/`--software` remain

- Make sure `rune-ui.yml` and `ci/measure-*` are green; `--software` gives the old
  numbers.
- Update `docs/areas/rune-ui.md` and `crates/ui-rune/CLAUDE.md` (R8).
- Record the decision: the feature is on by default for Linux / only behind a
  flag / rolled back with an upstream issue. Attach the report (R9).

## 5. Checks (commands)

```
# inside crates/ui-rune (its own workspace)
cargo build --release
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test

# environment
glxinfo -B | head
ls /usr/share/vulkan/icd.d/ 2>/dev/null

# Rune, Fermi
./target/release/bimcraft --sample
WGPU_ADAPTER_NAME=NVC1 ./target/release/bimcraft --sample
RUST_LOG=wgpu=info ./target/release/bimcraft --sample

# measurements, as in #751
./target/release/bimcraft --sample --software --script moves.json --frames 380 --size 1280x800
```

The implementer runs builds and tests on an explicit request; they were not run
for this spec.

## 6. Targets

The reference is #751 and `docs/areas/rune-ui.md`. Dense plan, release:

| Metric | Rune CPU `Exact` | Rune CPU `Live` | egui GL | GL-path target |
|---|---:|---:|---:|---:|
| wheel | 191.4 ms | 51.6 ms | 8.6 ms | ≤ 25 ms |
| pan | 101.5 ms | 19.0 ms | 5.0 ms | ≤ 15 ms |
| hover | 12.55 ms | 12.75 ms | 5.5 ms | no target (P0) |
| start | 131–205 ms | — | — | not worse than CPU |
| memory | 257–271 MB | — | 215 MB | not worse than CPU |

The targets are guides, not guarantees: wgpu's GL backend may be slower or
incomplete. If it misses them, the result is still useful: it shows the bottleneck
is the renderer, not the platform.

On Fermi the GL path itself is confirmed (`Gl`, `NVC1`); the table's numbers have
not been taken in release yet — that is stage D.

## 7. Risks and open questions

1. **Rune's renderer does not compile/run on GL.** Storage buffers
   (`springs.rs:109`), formats, limits. Mitigation: the exact error, rollback, an
   upstream issue; it does not block P0 or the CPU painter.
2. **GL slower than the CPU painter on small plans** (as lavapipe in #751:
   55–59 ms per move). Mitigation: compare both paths, keep the choice.
3. **Silent Vulkan-to-GL substitution** on machines with Vulkan (R2). Mitigation:
   a test on a Vulkan machine, `WGPU_ADAPTER_NAME`, an upstream policy.
4. **Unstable adapter choice** (lavapipe vs GL vs NVIDIA): different results on one
   host. Mitigation: log the adapter, an explicit `WGPU_ADAPTER_NAME` in reports,
   do not rely on luck.
5. **Feature-unification fragility.** A Rune bump may move the `wgpu` version and
   `~30.0.1` stops unifying. Mitigation: the manifest comment, a
   `cargo tree -e features -i wgpu` check in CI/on bumps.
6. **CI runners and lavapipe.** A compiled GL may change tests/measurements that do
   not pass `--software`. Mitigation: explicit `--software` in measurement
   scenarios; a separate GL job as a smoke, without a gate.
7. **Licences and size.** New transitive crates on the GL path (EGL/glow) — check
   `NOTICE` and the licence policy; binary size.
8. **Surfaces/EGL on Wayland and X11.** Check both; Fermi is X11.
9. **Rune `0.0.1`, no API promise.** Enabling the feature depends on Rune's
   internals (its `wgpu`, `Backends::all`); re-check on every bump.
10. **Expectations.** GL does not remove the O(N) `pick_all`/`paint::lit`/`Exact`
    costs; if the dense plan is still slow after enabling it, that is P0, not a GL
    failure.

Open questions:

- Decided: **variant A** (always for Linux); B (a `gles` feature and a release
  built with `--features gles`) remains possible if a rollback without a manifest
  edit is needed.
- What to do if GL works but GL is chosen on a Vulkan machine: wait for an upstream
  policy or keep GL only behind an explicit `WGPU_ADAPTER_NAME`?
- Is a separate CI job with llvmpipe GL needed, or are manual measurements enough?
- Are the GL-vs-CPU-painter antialiasing differences in snapshots acceptable, or is
  a separate render path needed for tests?
- Decided: `wgpu` is a direct `ui-rune` dependency for feature unification; an
  upstream Rune feature would be preferable, but does not exist yet.

## 8. Out of scope

- P0 fixes in the Rune front end: `pick_all_kept`, an owner index instead of the
  full `paint::lit`, a background worker. The `Live` camera is already on by
  default separately (see 11), but the O(N) passes remain.
- Rune's vector live zoom (non-scaling strokes, screen-sized text, content beyond
  the frame): implemented in `0f2a031` through upstream PR #4643 (`f9281c3`) and
  `paint::base_margin`; what remains is tiling for content beyond the margin.
- Switching to another renderer, rewriting Rune, patching Rune upstream (only an
  issue/proposal, if needed).
- Windows/ANGLE and macOS/Metal; DX12/WARP are untouched.
- Returning to egui and maintaining two front ends.
- Changing the look of the interface, the model, formats or export.

## 9. Estimate

| Stage | Estimate |
|---|---|
| 0. Baseline on Fermi | 0.5 day |
| A. Enabling, first launch | 0.5 day |
| B. Renderer compatibility | 0.5–1.5 days |
| C. Adapter policy | 0.5 day |
| D. Measurements | 0.5–1 day |
| E. Visual check | 0.5 day |
| F. CI, documentation, decision | 0.5 day |
| **Total** | **2–4 days** |

If the renderer does not run on GL, stages B–D shrink to recording the error:
0.5–1 day, and the task closes as "upstream", without rolling back the rest.

## 10. Definition of Done

- [x] `crates/ui-rune/Cargo.toml` has the GLES path (variant A), with a comment
      and the `~30.0.1` version; `Cargo.lock` is updated (`6a6328f`).
- [x] On Fermi the Mesa GL adapter is chosen (`GPU "NVC1" (wgpu; Gl, Other)`), the
      window draws; a headless sample-house snapshot renders 14,683 instances; the
      process holds EGL/gallium and `/dev/dri/renderD128`.
- [ ] Sample/highrise/dense and the full smoke (Properties, ribbon, dialogs):
      sample and MCP were checked; highrise/dense and the full list were not.
- [ ] `--software` was not checked after the change (that path's code is unchanged).
- [ ] The default behaviour on a Vulkan machine was not checked.
- [ ] Before/after measurements (move, wheel, pan, start, memory) were not taken.
- [x] `cargo fmt --check` and `cargo check --locked` are clean; the debug build via
      `scripts/debug.sh` passed. `clippy` and tests are in CI PR #771: **Rune UI**
      (Linux/Windows/macOS) and the main CI (Linux/Windows/macOS) passed; they were
      not run locally.
- [x] `docs/areas/rune-ui.md` and `crates/ui-rune/CLAUDE.md` are updated.
- [x] The decision (variant A, GL for Linux) is recorded in the PR and the docs.
- [x] Rune is bumped to `f9281c3` (PR #4643), `x11`/`wayland-csd-frame` are added;
      `plan-world` uses `live_scale_screen(ScreenScale::ALL)`; the base has a 0.5
      margin and is pinned at `(-m,-m)` in `Live` (`0f2a031`).
- [x] Debug check on Fermi: zooming out keeps label/dimension text sizes and stroke
      widths, and the plan stays whole within the margin.
- [ ] Release measurements of wheel/pan and of the 4× margin on the dense plan.
- [x] The model, `.bimc`, `settings.json`, commands and export are unchanged.

## 11. State on 2026-12-08/09

Done in `BIMCraft-074`, branch `tz-074`:

- **`6a6328f` — GL backend.** Linux-only `wgpu` with `gles`; `cargo tree` shows
  `wgpu feature "gles"` coming from `bimcraft-ui-rune`; on Fermi Rune chose
  `Gl`/`NVC1`. A headless sample-house snapshot was written; the window was
  launched, the MCP probe passed, and the process holds EGL/gallium and
  `/dev/dri/renderD128`.
- **`50e1fed` — smooth zoom and `Live` by default.** The wheel sets a target,
  `poll` eases to it over 0.12 s with ease-out through `Live`; the exact drawing
  comes after `SETTLE`. `Live` is now the default, `BIMCRAFT_RUNE_CAMERA=exact`
  rolls back. This is beyond the original spec: without it, zoom on Linux stayed
  jerky.
- **`0f2a031` — Rune f9281c3 and the screen-unit zoom.** The pin is bumped (PR
  #4643): `live_scale_screen(..., ScreenScale::ALL)` on `plan-world`; strokes,
  borders, dashes and text stay in screen units at rest and while moving; the base
  is drawn with `paint::base_margin` (0.5) and pinned at `(-m,-m)` in `Live`.
  Debug check on Fermi: zooming out keeps label/dimension sizes and stroke widths,
  and the plan stays whole within the margin; release measurements are pending.
- **PR:** https://github.com/IPedrax/BIMCraft/pull/771 (fork
  `dronov-dmitry/BIMCraft`, base `IPedrax/BIMCraft:main`). **Rune UI** (fmt/clippy/
  tests) and the main CI passed on Linux/Windows/macOS for `6a6328f`/`50e1fed`;
  `0f2a031` is local and not pushed to the PR yet. Tests were not run locally under
  the project rule.

Not done:

- Release measurements of wheel/pan/hover on sample/highrise/dense; a comparison
  with egui GL.
- A check on a machine with working Vulkan: GL must not silently replace Vulkan.
- The full visual smoke and `--software` after the change.
- Licences/NOTICE for the new transitive crates on the GL path and the binary size.

The limitation found during verification is lifted within the margin: since
2026-12-09 the `Live` zoom uses screen-unit strokes/text (`ScreenScale::ALL`) and a
base drawn with a 25% margin, so in that range there is neither a width change nor a
content pop. Beyond the margin (a deep zoom-out or a long pan) content still appears
only with the exact redraw; tiles are the next step. Release measurements and the
cost of the 4× layer are not taken yet.

## Appendix A. Exact edit and commands

Manifest (variant A):

```toml
[target.'cfg(target_os = "linux")'.dependencies]
# Brings wgpu's GL backend into the graph so Rune's Backends::all() can see a
# GL adapter (Mesa) on machines without a Vulkan adapter. Features unify with
# Rune's wgpu ~30.0.1; nothing in this crate calls wgpu directly.
wgpu = { version = "~30.0.1", default-features = false, features = ["gles"] }
```

Variant B (a feature):

```toml
[features]
gles = ["dep:wgpu"]

[target.'cfg(target_os = "linux")'.dependencies]
wgpu = { version = "~30.0.1", default-features = false, features = ["gles"], optional = true }
```

Then a Linux release is built with `cargo build --release --features gles` (and
the same is passed to packaging/CI). Check feature unification with
`cargo tree -e features -i wgpu | head -30` — `gles` must be in the tree.

## Appendix B. Where to look in Rune

The cargo cache: `~/.cargo/git/checkouts/rune-c9b805e9ed8a3730/3c25119/`.

- `crates/rune-gpu/Cargo.toml:70–76` — Android `gles`, Linux `vulkan`.
- `crates/rune/Cargo.toml:241`, `:259` — the same for the `rune` crate.
- `crates/rune/src/render/device.rs:463–466` — `wgpu_instance` with
  `Backends::all()`.
- `crates/rune/src/render/device.rs:293–297` — adapter features, no hard
  requirements.
- `crates/rune/src/render/device.rs:543` — `InstanceDescriptor`.
- `crates/rune-gpu/src/pick.rs:113–160`, `165–190` — adapter choice,
  `WGPU_ADAPTER_NAME`, `WGPU_POWER_PREF`.
- `crates/rune-gpu/src/springs.rs:109` — the springs' storage buffer.
- `vendor/wgpu-hal/src/gles/` — wgpu-hal's GLES path (already present in Rune).

## Appendix C. Measurement references

- Discussion #751: the Fermi environment, the egui GL vs Rune CPU table, the four
  findings and the P0 fixes.
- `docs/areas/rune-ui.md`: "What costs what with no graphics card" (CI,
  lavapipe/WARP), "Choosing the CPU renderer", memory and per-plan numbers.
- `ci/measure-ui.sh`, `ci/measure-all.sh`, `ci/measure-ui.ps1` — the measurement
  method on the runners.
