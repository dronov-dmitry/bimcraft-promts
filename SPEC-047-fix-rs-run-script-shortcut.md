# SPEC-047. Fix `RS`: it must open Manage → Macros → Run Script

Status: **implemented**, PR [#720](https://github.com/IPedrax/BIMCraft/pull/720)
Date: 2026-11-29
Implemented: 2026-12-04
Project: BIMCraft-047 (Rust; `crates/ui-egui/src/shortcuts.rs`, `crates/ui-egui/src/pyaddins.rs`,
`crates/ui-egui/src/tests/run_script_shortcut.rs`, `crates/ui-egui/src/tests/pyaddins.rs`)
Branch: `tz-047`, commit `8ac0ea0`
Source: a user saw `RS` in the tooltip of **Manage → Macros → Run Script**, but pressing `RS` went
to PyAddins and did not open that dialog.
Related: Run Script in PyAddins, `Player`/`New Script`, Keyboard Shortcuts.
Task type: a shortcut and action-registry fix. Model commands, `.bimc`, `FORMAT`, MCP and the
PyAddins engine do not change.

> **Summary.** `RS` was bound to an action labelled `Run Script`, which executed as
> `run_open_pyaddin()`. The Macros → Run Script button was not registered as an action at all, and
> the `(RS)` tooltip came from the label lookup, which is why it appeared on that button. The two
> actions are now separated: **`RS` → Manage → Macros → Run Script**, and PyAddins gets its own
> name/action without `RS`.
>
> **Implemented.** `RS` opens Manage → Macros → Run Script (`ui.manage.run_script`).
> PyAddins has a separate action `ui.pyaddins.run_script` (`Run PyAddin Script`) with no starting
> shortcut; the Play buttons and `▶ Run Script` still run the script. Old `legacy.run_script`
> bindings migrate to Macros. Verified manually: `RS` opens the dialog.

## 0. Working rules

1. User communication is in Russian; code, comments and error strings are in English; window
   strings use `msg!`/`t()`.
2. Tests only on request; CI separately. `check`, `build`, `clippy` (without `--all-targets`),
   `fmt --check` and `i18n check` are allowed.
3. Commits are atomic. This implementation uses one atomic commit for the whole fix: splitting the
   registry, handlers and migration into separate commits would leave intermediate broken behaviour
   (`RS` already bound to the new id but still running PyAddins).
4. No new dependencies; no `unsafe` is added.
5. The Run Script dialog itself does not change: it still dry-runs the script and makes one undo
   step.
6. PyAddins is not removed and loses no functionality: running remains on the Play/"Run" button
   and on the large button in the expanded script form.

## 1. What happened before the fix

> This section is kept as a description of the original bug.

### 1.1. The tooltip

The Macros button:

```rust
big_button(ui, Icon::Code, "Run Script", self.run_script.is_some(), tip)
```

`big_button` appends shortcuts by the **English label**:

```rust
let tip = crate::shortcuts::tip_with_shortcuts(label, tip);
```

`tip_with_shortcuts` → `hint_for_label("Run Script")` → `registry().by_label("run script")` → the
first action with that label. At the time this was the legacy action created from the `SHORTCUTS`
table:

```rust
("RS", "Run Script"),
```

### 1.2. Execution

`shortcuts.rs`:

```rust
"Run Script" => self.run_open_pyaddin(),
```

`run_open_pyaddin` is PyAddins: if a Python script is open, it runs it; otherwise it opens the
Scripts palette. The Macros dialog is not opened.

### 1.3. Why the Macros button was not involved

The Macros dialog is only called directly:

```rust
// lib.rs, the Macros panel
if big_button(..., "Run Script", ...).clicked() {
    self.open_run_script();
}
```

There was no separate action for `open_run_script` in `UI_ACTIONS`, `ACTIONS` or `SHORTCUTS`.
Therefore:

- Macros had no id or binding of its own;
- `RS` belonged to the legacy PyAddins action;
- the `(RS)` tooltip on the Macros button was a consequence of the shared-label lookup, not a real
  binding.

**Conclusion:** this was a registry/label bug, not a user mistake and not a quirk of sequences.

## 2. Goals

1. `RS` opens **Manage → Macros → Run Script** (`open_run_script`).
2. The `(RS)` tooltip appears only on that button; PyAddins has none.
3. PyAddins keeps running scripts: the Play button in the row, `▶ Run Script` in the expanded form,
   `Player`/`PY`, `New Script`/`NS`, `Stop`/`XS`.
4. Keyboard Shortcuts lists two distinct actions with different names and no `RS` conflict.
5. Existing user bindings `legacy.run_script` do not break loading and lead to Macros.
6. No changes to core commands or project files.

## 3. Non-goals

- Do not change the Run Script dialog's contents or behaviour.
- Do not remove PyAddins or change the Python runner.
- Do not change `Player`, `New Script`, `Stop` or `Reload`.
- Do not add new core commands.
- Do not change the `.bimc` format, `FORMAT` or MCP.

## 4. Solution

> **State:** implemented in PR #720. Below is the design; actual implementation details are in
> §4.7.

### 4.1. Two actions with distinct labels

Add to `UI_ACTIONS` (`crates/ui-egui/src/shortcuts.rs`):

```rust
("ui.manage.run_script", "Run Script", Category::Manage, ActionKind::Dialog, "Run Script"),
("ui.pyaddins.run_script", "Run PyAddin Script", Category::Other, ActionKind::Immediate, "Run PyAddin Script"),
```

- `ui.manage.run_script` — the Macros button. Keep `legacy` as `"Run Script"` so old calls by name
  lead here.
- `ui.pyaddins.run_script` — PyAddins. The label is unique: `"Run PyAddin Script"`. `legacy` is
  `"Run PyAddin Script"`.

`build_registry` already places `UI_ACTIONS` before legacy actions, so:

- `crate::SHORTCUTS` with `("RS", "Run Script")` binds `RS` to `ui.manage.run_script`;
- the legacy `legacy.run_script` action is no longer created;
- `by_label("Run Script")` unambiguously resolves to Macros;
- `by_label("Run PyAddin Script")` resolves to PyAddins.

### 4.2. Execution by id

Add explicit branches **before** the fallback in `BimApp::execute_action`:

```rust
"ui.manage.run_script" => {
    self.open_run_script();
    true
}
"ui.pyaddins.run_script" => {
    self.run_open_pyaddin();
    true
}
```

Fix the `execute_shortcut_action` fallback:

```rust
"Run Script" => {
    self.open_run_script();
    true
}
"Run PyAddin Script" => self.run_open_pyaddin(),
```

The order matters: the id branch must not fall through to PyAddins by the old label.

### 4.3. Tooltips

`tip_with_shortcuts("Run Script", …)` now finds `ui.manage.run_script` and shows `RS`. On the Macros
button:

```text
Run Script: commands, one a line … (RS)
```

On PyAddins:

- the script row keeps `▶ Run` (or `Stop`), without `RS`;
- the expanded form keeps `▶ Run Script`, without `RS`;
- `Player`/`PY`, `New Script`/`NS`, `Stop`/`XS` are unchanged.

### 4.4. Keyboard profiles

- `RS` is the starting binding of `ui.manage.run_script` in every profile where it existed
  (BIMCraft, Revit, Archicad; the `SHORTCUTS` table is shared).
- PyAddins gets no `RS`; it runs from its button. If a shortcut is wanted later, it can be assigned
  in Keyboard Shortcuts manually.
- `RS` remains a two-key sequence: `R`, then `S` within `SEQUENCE_WAIT` (2 s); this does not change.

### 4.5. Old bindings

When reading a profile/preset (`Shortcuts::from_config`, `from_json`, `read`):

- replace the id `legacy.run_script` with `ui.manage.run_script`;
- replace the id `legacy.run_pyaddin_script` (if present) with `ui.pyaddins.run_script`;
- skip unknown old ids with a warning, as before, without breaking the profile.

This is needed because a user's `settings.json`/preset could still hold `legacy.run_script` with
`RS`; after the fix it must open Macros rather than disappear.

### 4.6. What not to touch

- Do not change `shortcuts::registry()` order or `by_label` globally.
- Do not change `sequences`/`sequence_letter`/`SEQUENCE_WAIT`.
- Do not change `run_open_pyaddin`; only its calling action.
- Do not change `open_run_script`.
- Do not change `keys_taken`/`egui_wants_keyboard_input`.

### 4.7. What the implementation includes

- Added to `UI_ACTIONS`:
  - `ui.manage.run_script` — `Run Script`, `Category::Manage`, `ActionKind::Dialog`;
  - `ui.pyaddins.run_script` — `Run PyAddin Script` (the string is marked with `msg!` for the
    translation catalog), `Category::Other`, `ActionKind::Immediate`.
- `execute_action` handles both ids in explicit branches; `execute_shortcut_action` separates
  `"Run Script"` → `open_run_script()` and `"Run PyAddin Script"` → `run_open_pyaddin()`.
- Added the `canonical_action` function:
  - `legacy.run_script` → `ui.manage.run_script`;
  - `legacy.run_pyaddin_script` → `ui.pyaddins.run_script`.
  It is applied in `resolve_action`, `Config::from_json`, `ShortcutPreset::from_json`,
  `ShortcutPreset::to_shortcuts` and `Shortcuts::from_config`, so profiles, named presets and old
  JSON/text files all migrate.
- New tests are in `crates/ui-egui/src/tests/run_script_shortcut.rs`; the test in
  `crates/ui-egui/src/tests/pyaddins.rs` that relied on `RS` was moved to
  `execute_action(..., "ui.pyaddins.run_script")`.
- Updated `translations/ui/bimcraft-ui.pot` and all `translations/ui/*.po` (the new
  `Run PyAddin Script` string), `README.md` and `docs/areas/pyaddins.md`.
- The behaviour of the Run Script dialog, `run_open_pyaddin`, `open_run_script`, sequences and
  `SEQUENCE_WAIT` did not change.

## 5. Test plan

> **State:** the tests are written in `crates/ui-egui/src/tests/run_script_shortcut.rs` and the
> updated `crates/ui-egui/src/tests/pyaddins.rs`. They were not run locally under the project
> rules; the run is done by CI in PR #720.

### 5.1. Registry

1. `registry().get("ui.manage.run_script")` exists; label `"Run Script"`, category Manage, kind
   Dialog.
2. `registry().get("ui.pyaddins.run_script")` exists; label `"Run PyAddin Script"`.
3. `registry().by_label("Run Script")` resolves exactly to Macros; `by_label("Run PyAddin Script")`
   to PyAddins.
4. `registry().actions()` has no two actions labelled `"Run Script"`.
5. `hint_for_label("Run Script") == ["RS"]`; `hint_for_label("Run PyAddin Script")` does not
   contain `RS`.

### 5.2. Button tooltips

1. `tip_with_shortcuts("Run Script", "…")` ends with `(RS)`.
2. `tip_with_shortcuts("Run PyAddin Script", "…")` does not contain `RS`.
3. In the window (egui_kittest) the tooltip of Manage → Macros → Run Script contains `RS`.
4. The PyAddins `▶ Run Script` tooltip does not contain `RS`.

### 5.3. Execution

1. `execute_action(ctx, "ui.manage.run_script")` → `self.run_script.is_some()`,
   `pyaddins.run_open == false`.
2. `execute_action(ctx, "ui.pyaddins.run_script")` → `run_open_pyaddin` (with an open script,
   `pyaddins.run_open == true`).
3. `execute_shortcut_action("Run Script")` → Macros, not PyAddins.
4. `execute_shortcut_action("Run PyAddin Script")` → PyAddins.
5. `RS` in the window harness: `shortcut(&mut h, "RS")` opens the `Run Script` modal and does not
   run the open Python script.
6. The same with an open PyAddin: `RS` still opens Macros (the bug regression).
7. `PY`, `NS`, `XS` work as before.
8. `RS` typed while a text field has focus still does not fire (this is a general window rule, not
   part of the bug); a test may be omitted.

### 5.4. Migration

1. A profile with `bindings: [{"action":"legacy.run_script","keys":["RS"]}]` reads; `RS` leads to
   Macros.
2. A profile with `legacy.run_script` and another combination keeps that combination on Macros.
3. The old JSON `{"RS": "Run Script"}` reads as `RS` → Macros.
4. An unknown `legacy.foo` is skipped and the profile still loads.

### 5.5. PyAddins regression

1. The Play button in a script row runs it.
2. The expanded form shows `▶ Run Script` and runs it.
3. `Player`, `New Script`, `Stop` and `Reload` work.
4. The `tests/pyaddins.rs` test that used to call `RS` to run a script was moved to the direct
   action `ui.pyaddins.run_script`: the old test was checking the faulty binding itself.
5. The `tests.rs` test with the Macros `Run Script` button still passes.

## 6. Acceptance criteria

- [x] `RS` opens Manage → Macros → Run Script (verified manually).
- [x] `RS` does not run an open PyAddin (`ui.manage.run_script` branch and the
      `rs_opens_macros_...` test).
- [x] The Macros button shows `(RS)`; PyAddins does not (Macros tooltip test and `hint_for_label`).
- [x] Keyboard Shortcuts lists two distinct actions: `Run Script` and `Run PyAddin Script`.
- [x] PyAddins runs from the Play button/`▶ Run Script`; `PY`/`NS`/`XS` are not broken.
- [x] Old `legacy.run_script` bindings lead to Macros.
- [x] Tests §5 are written; `fmt --check`, `clippy`, `check` and `i18n check` passed locally; the full
      test run is in CI on PR #720.

## 7. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Users are used to `RS` running a PyAddin | That is the bug: `RS` was shown on Macros. PyAddins keeps its Play button; users can assign a shortcut manually if they want one |
| Two labels named `Run Script` | PyAddins is labelled `Run PyAddin Script`; `by_label` is unambiguous |
| An old `legacy.run_script` in a profile | Migrate it to `ui.manage.run_script` |
| `RS` does not fire when a field has focus | Do not change it: this is a general window rule, unrelated to the bug |
| Translations | Run `cargo i18n update` after adding strings; the old `Run Script` translations stay with Macros |
| Breaking the PyAddins tests | Update only the test that treated `RS` as PyAddins; leave the others alone |

## 8. Definition of Done

- [x] `UI_ACTIONS` with two actions.
- [x] `execute_action` and `execute_shortcut_action` separated.
- [x] `RS` bound to `ui.manage.run_script`; tooltips correct.
- [x] Migration of `legacy.run_script` and `legacy.run_pyaddin_script`.
- [x] Tests §5, i18n, documentation (README and `docs/areas/pyaddins.md`; `RS` is no longer
      described as a PyAddins shortcut).
- [x] `cargo fmt --check`, `cargo clippy` (without `--all-targets`), `cargo check` and
      `cargo i18n check` passed locally; tests are in CI on PR #720.

## 9. References

- PR: [#720](https://github.com/IPedrax/BIMCraft/pull/720)
- Branch: `tz-047` (`dronov-dmitry/BIMCraft`)
- Commit: `8ac0ea0` — `Shortcuts: RS opens Manage > Macros > Run Script`
- CI: run `47310682697` (Linux, Windows, macOS, IFC and Scripts and workflows checks)
