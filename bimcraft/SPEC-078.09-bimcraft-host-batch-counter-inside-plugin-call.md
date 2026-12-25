# SPEC-078.9. BIMCraft host: batch counter inside a single plugin call (@batch)

- **Status:** task
- **Date:** 2026-12-17
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (the `BIMCraft/` copy in the plugin working folder is read-only only, must not be changed)
- **Consumer:** plugin `bimcraft-scripts` (script 08 "Components by area") and other plugins
  that place/process many elements in batches and want to show the current batch number
  in the `batch N` caption under ProgressBar without new plugin calls
- **Related documents:**
  - `ТЗ-078.7-BIMCraft-модальный-диалог-плагина-со-списком.md` — `dialog`, `plugin_dialogs`;
  - `ТЗ-078.8-BIMCraft-выделение-для-плагинов.md` — `host_info().selection`, `selection_guids`;
  - `ТЗ-079.5-плагин-py-скрипт-расстановки-компонентов.md` — script 08;
  - `ТЗ-079.7-плагин-скрипт-08-контур-по-выделению.md` — contour from selection;
  - `docs/areas/plugins.md` — service strings `@progress`, `@next`, panel batches.
- **Task type:** extension of plugin log service strings in the host. Binary ABI and host imports
  do not change, manifest/`describe` do not change. `host_info()` gets `progress_batches: true`
  support flag.

---

## 0. Rules of work

- Work **in the real host repository** at the path above; do not change the `BIMCraft/` copy in the plugins folder.
- Code, comments, UI strings — **English**; repository documentation — Russian (this source TZ was Russian).
- **`cargo build` and tests must not be run** without a direct user request; `cargo check`,
  `cargo clippy` (without `--all-targets`) and `cargo fmt` are allowed.
- Old plugins and old `@progress`/`@next`/`dialog`/`panel`/`report` scenarios must work as before.
  The new plugin/script checks support via `host_info().progress_batches` and without the flag
  works as before (progress to 100, batch number from `PanelJob.batch`).

---

## 1. Problem and goal

Currently the `batch N` caption under the ProgressBar of the Scripts panel is `PanelJob.batch`
("number of background plugin calls in the series"), which increases only on a plugin function
response with key `next` (script line `@next {"...": ...}` → host launches the next function call
with the same fields and new parameters).

If script 08 splits placement into real host batches of 100 positions, each batch is a new plugin
call in a new wasm instance: script 08 is recompiled, session/thread created, library folder
scanned, `component_boundary`/`component_grid` recalculated (the whole grid) — and only then are
100 components placed. On an area of several thousand components this is tens of times slower than
one call with internal batches of 100 (when the progress bar moved and `batch` was always `1`).

Goal: give the plugin the ability **inside a single call** to report to the host the current batch
portion number for display in the `batch N` caption, keeping the other batches (`@next`,
`PanelJob.batch`) for real call splitting. Then script 08 can work as one fast call, place
components in batches of 100 with `@progress`, and `batch 1`, `batch 2`, `batch 3`, … change every
100 components.

---

## 2. Protocol: service line `@batch <n>`

The script/plugin prints to the plugin log (`bimcraft.log` / `print` in VM) a line:

```text
@batch <n>
```

- `<n>` — positive integer (`u64`), e.g. `@batch 2`; whitespace around is allowed
  (as in `@next`); text after the number is not allowed.
- The line is **service**: the host recognizes it in `host_log` (`crates/plugin/src/runtime.rs`)
  alongside `progress_line`, updates the batch counter of `Progress` of the current background
  call and **does not write it to the plugin log** and to the script report (similarly to
  `@progress`).
- If the line does not match the format (`@batch`, `@batch 0`, `@batch -1`, `@batch x`,
  `@batch 1 текст`) — it is not treated as service and processed as a regular plugin log line.
- If the call has no `Progress` (synchronous function call outside panel), a valid `@batch <n>` is
  still not written to the log and affects nothing (as `@progress` without progress).
- `@batch` affects **only the displayed batch number** under the ProgressBar panel. It does not
  change `PanelJob.batch` (real `next` batches), does not create a new call/transaction, does not
  affect Undo and the number of commands/fuel. The plugin may use `@batch` together with `@progress`
  and without `@next`.
- Display in the panel (`crates/ui-egui/src/plugin_panels.rs::plugin_panel_progress`):
  - if `Progress` received at least one valid `@batch <n>`, show `batch <n>` from `Progress`;
  - otherwise (for old scripts and scenarios with `@next`) show the previous `PanelJob.batch`
    value;
  - at the start of the next `next` batch (`PanelJob::next`) reset/do not use the old `@batch`
    value, so the display goes again from `PanelJob.batch` (if the plugin wants numbering by `@batch`
    and via `next`, it prints `@batch` again in the new batch).
- `@progress` and `@next` do not change: `@progress <done>/<total>[ <stage>]` still moves the
  progress bar and the total batch counter; `@next` still ends the call and starts the next host
  batch.

### 2.1. Support flag in `host_info()`

Add to JSON `bimcraft.info` (`crates/plugin/src/runtime.rs::host_info`):

```json
"progress_batches": true
```

- An old host does not return the field; new plugins/scripts check
  `host_info().get("progress_batches", false)` and on absence/`false` do not print `@batch`
  (progress to 100 still works, `batch` stays from `PanelJob.batch`).
- New host with an old plugin works as before: nobody sends `@batch`, old plugins do not read the
  `progress_batches` field. `ABI` and manifest do not change.

---

## 3. Changes to BIMCraft host

### 3.1. `crates/core/src/progress.rs`

- Add a batch counter field to `Progress` (e.g. `batch: AtomicU64`, default `0` — "not set";
  `Mutex<Option<u64>>` is also allowed).
- Methods:
  - `pub fn reported_batch(&self, n: u64)` — save the batch number (0 or absence — not set);
  - `pub fn batch(&self) -> u64` — last number (0 if not set);
  - `pub fn clear_reported_batch(&self)` — reset to 0 before starting the next real `next` batch.
- `stage`/`step`/`now`/`reported`/`counts`/`label`/`cancel*` do not change.

### 3.2. `crates/plugin/src/runtime.rs`

- Next to `progress_line` add parsing `batch_line(text: &str) -> Option<u64>`:
  a line starting with `@batch `, remainder `trim()` — positive integer `u64` (> 0),
  no extra text; otherwise `None`.
- In `host_log`: right after the `progress_line` check:
  ```rust
  if let Some(batch) = batch_line(&text) {
      if let Some(progress) = &caller.data().progress {
          progress.reported_batch(batch);
      }
      return Ok(());
  }
  ```
  (the line does not fall into `state.log.note` and the plugin log).
- In `host_info` add `"progress_batches": true` next to `plugin_dialogs`/`markdown_reports`.
- No new host functions/imports; `MAX_LOG`/`MAX_REPLY` do not change.

### 3.3. `crates/ui-egui/src/plugin_panels.rs`

- In `plugin_panel_progress` take the displayed batch number:
  ```rust
  let reported = progress.batch();
  let shown_batch = if reported > 0 { reported } else { batch };
  ```
  and substitute `shown_batch` into the string
  `format!("{} {} · {}", t("batch"), shown_batch, t("30 min hang guard"))`.
  The remaining progress logic (counters, animation, Cancel) does not change.
- In `poll_plugin_job` when starting the next `next` batch call
  `progress.clear_reported_batch()` (after cloning/before `job.next`) so that the old `@batch`
  value does not remain on the new real batch.

### 3.4. Documentation

- `docs/areas/plugins.md`: in the service strings section (`@progress`, `@next`) describe
  `@batch <n>`: format, that it is only the batch caption, not a new call/Undo, does not change
  `@next`, does not get into the report; invalid lines — regular log; field
  `host_info().progress_batches`; example for plugin/script.
- Comments in `progress.rs`, `runtime.rs`, `plugin_panels.rs` — English.

---

## 4. Changes to plugin `bimcraft-scripts` / script 08 (in the same repository)

- `crates/plugin/src/lib.rs`, `BimcraftHost::log`: a line starting with `@batch ` forward to the
  host log via `info_log(text)` and not add to `self.lines`/report (as `@progress`).
  On an old host without `@batch` recognition script 08 does not print it (see below), and a
  manually printed line just gets into the plugin log.
- `python-bimcraft-scripts/08_components_by_area.py`:
  - again works as one plugin call: `component_library_list` → `component_boundary` →
    `component_grid` are calculated once, then a loop over batches of 100;
  - before the loop reads once
    `progress_batches = bool(host_info().get("progress_batches", False))`;
  - in the loop over batches: `batch_no += 1`; if `progress_batches`, prints
    `@batch <batch_no>`; calls `component_place` for 100 positions; prints
    `@progress <placed>/<total> place` after each batch;
  - `@next` and cursor `placed` are not used for 08: one call = one Undo step, fast start;
  - if the host has no `progress_batches`, `@batch` is not printed — the progress bar goes by 100,
    the `batch` caption stays the previous one (from `PanelJob.batch`, for 08 — `1`);
  - messages/report stay the same (Placed/Full/Partial); `pick_component`/`dialog` and form memory
    do not change (selection context is cleared after the single call 08, `next` for 08 is absent).
- Plugin `README.md`: describe batches of 100 with `@progress`, `@batch` at `progress_batches`,
  that on an old host batch stays `1` and speed does not depend on batches; `@next` for 08 is not
  used.

---

## 5. Verification scenarios and readiness criteria

1. On a new host (`host_info().progress_batches == true`) script 08 on an area of, say, 500
   positions executes as one plugin call: `batch` under ProgressBar changes `batch 1` → `batch 2`
   → … every 100 positions together with `@progress 100/500`, `200/500`, …; on completion — one
   report, one Undo step; speed comparable to the previous single call (without recompilation/
   grid recalculation every 100).
2. `@batch <n>` does not fall into the plugin log and into the Markdown report; invalid strings
   (`@batch`, `@batch 0`, `@batch x`, `@batch 2 лишнее`) are processed as a regular log.
3. An old script/plugin without `@batch` on a new host behaves as before: `batch` is taken from
   `PanelJob.batch` and increases only via `@next`; `@progress` is not affected.
4. A new plugin/script on an old host without `progress_batches`: `@batch` is not printed, progress
   by 100 works, `batch` stays `1`, no errors.
5. `@next` still starts the next real batch; at its start the display resets to `PanelJob.batch`
   (or to the new `@batch` printed in the new batch); Undo semantics and transactions do not change.
6. Cancel during a long single call stops work between batches (host checks cancellation in
   `stopped` at each `log`/command), as before for `@progress`.
7. `docs/areas/plugins.md` and comments updated; `cargo check`/`cargo clippy` (without
   `--all-targets`) pass. Tests are not run without direct user request.

---

## 6. Order of work

1. `crates/core/src/progress.rs`: batch counter `reported_batch`/`batch`/`clear_reported_batch`.
2. `crates/plugin/src/runtime.rs`: `batch_line`, processing in `host_log`, `progress_batches: true`
   in `host_info`.
3. `crates/ui-egui/src/plugin_panels.rs`: show `progress.batch()` in `batch` caption; reset at
   start of the next `next` batch.
4. `docs/areas/plugins.md`: description of `@batch` and `progress_batches`.
5. Plugin/script 08 (repository `bimcraft-plugin-vm-python`): forwarding `@batch` in
   `BimcraftHost::log`, script 08 with one call and batches of 100/`@batch` at the flag, README.
6. Verification of section 5 scenarios; `cargo check`/`cargo clippy`/`cargo fmt`; build and run —
   at user's command, tests not run without request.
