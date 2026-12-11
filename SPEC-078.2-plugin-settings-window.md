# SPEC-078.2. BIMCraft: plugin Settings window — field order, folder visibility, no flicker

- **Status:** a task for a BIMCraft session (cannot be implemented in the plugin)
- **Date:** 2026-12-11
- **Repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
- **Related specification:** `ТЗ-079.1-плагин-один-бюджет-и-прогресс.md` (the `bimcraft-scripts` plugin)
- **Type:** rework of the plugin Settings window and of command re-registration. The ABI and the `state.json` format do not change.

## 0. Working rules

- Work in the real repository at the path above; `BIMCraft/` in the plugin's working folder is a symlink to it.
- Code, comments and interface strings are English; documentation is Russian.
- **Do not run `cargo build` or tests** without a direct request from the user; `cargo check` and `cargo clippy`
  (without `--all-targets`) are allowed.
- The `bimcraft-scripts` plugin needs no changes: it already declares its fields in the order `mode`, `folder`
  (`crates/plugin/plugin.json`). Everything else is on the host side.

## 1. Goal

The plugin **Settings** window:

1. fields follow the declaration order in `plugin.json`, not the alphabetical order of ids;
2. the folder-path field is shown only when `mode = debug`; under `embedded` it is not visible and is not validated,
   but the saved value is not lost;
3. saving settings causes no flicker: plugin palettes are neither removed nor recreated.

## 2. How it works now (facts)

- Manifest: `plugin.json` → `settings.fields` — an **array** of objects (`crates/plugin/src/manifest.rs`, `Settings`).
- Window: `PluginSettingsDialog::open` (`crates/ui-egui/src/plugins.rs:175-203`) builds the form through
  `PluginForm::from_field_list(&settings.fields, model)`.
- `from_field_list` (`crates/ui-egui/src/plugin_form.rs:139-165`) puts the fields into a `serde_json::Map`, and `Map` is
  a `BTreeMap` (the build has no `preserve_order`). `from_schema` (`:78-133`) iterates over it — the result is
  **alphabetical order by id**. That is why `folder` is always above `mode`, however they are reordered in the manifest.
- **All** fields are drawn unconditionally: `plugins.rs:680` (`dialog.form.draw(...)`).
- `PluginSettingsDialog::resolve` (`plugins.rs:207-223`) validates every field declared as
  `x-bimcraft.kind = path` + `folder: true` — even when it is logically unnecessary in the current mode.
- Save: `plugins.rs:711-716` → `set_plugin_settings(...)` → **`place_plugins()`** (`plugins.rs:299-343`), which
  removes **all** plugin palettes from the dock (`docking.take`, `forget_plugin_palettes`), recreates them and shows
  them again. This is the visible flicker.
- Re-registration is needed because plugin commands capture the settings and folder access **into a closure at
  registration time**: `crates/plugin/src/lib.rs:707-720` (`settings`, `scripts`), and `register` is `:694-739`.

## 3. Part A. Field order — as in the manifest

Requirement: `PluginForm` for **settings** keeps the order of the `fields` array.

Options (pick one; the first is preferred):

1. **Direct construction in array order.** In `from_field_list` do not build a `Map`; instead walk `fields` in order and
   create `PluginField` with the same code as `from_schema` (extract the common "property → PluginField" step into a
   function). Do not touch the order of a function's `params`: a JSON object has no order.
2. **Optional `order` on a field** (`"order": 10`), sorting by `order`, then by position in the array.

Criterion: in the Settings window `mode` is above `folder` when they are declared as `mode, folder`.

## 4. Part B. `visible_when` on settings fields

Requirement: a field can be shown depending on the value of another field.

Schema (an extension of the settings schema, not of the ABI):

```json
{"id": "folder", "type": "string", "title": "Debug scripts folder",
 "visible_when": {"field": "mode", "equals": "debug"}}
```

Behaviour:

- the field is not drawn when the condition is false (comparison with `equals`; optionally `in: [..]`);
- a hidden field is **not** validated in `resolve` (otherwise an empty or unavailable path would prevent saving
  `embedded`);
- the saved value in `state.json` is **not lost**: switching back to `debug` restores the previous path;
- an unknown field in the condition makes the field visible (safe behaviour), with one line in the plugin log;
- `visible_when` applies only to `settings.fields`; it does not affect a function's `params` or the fields of `list`
  rows.

The `bimcraft-scripts` plugin is already prepared for this: `folder` is simply not needed under `embedded`, and `mode`
is the first field.

## 5. Part C. Remove the flicker when saving settings

Cause: `place_plugins()` after Save recreates the palettes, even though the set of panels does not depend on the
settings.

Options:

1. **Read the settings at call time (preferred).**
   - In `register` (`crates/plugin/src/lib.rs:694-739`) do not capture `settings` and `scripts` by value; fetch them on
     every call: the closure holds `Plugins` (it is `Clone`, as in `plugin_panels::PanelJob`) and calls
     `plugin_settings(id)` / the `scripts_access` variant by id.
   - Then `set_plugin_settings` only writes `state.json`; `register`/`place_plugins` are not needed.
   - Verify that `update`/`limits`/`files` also do not depend on mutable settings (currently `limits` is a constant,
     `files` is a permission, `update` is consent; this window does not change them).

2. **Minimal variant.** Keep re-registration but leave the dock alone:
   - a new `place_plugin_commands()`: `register` + `plugin_tabs` + `leave_a_gone_plugin_tab`, without
     `docking.take`/`forget_plugin_palettes`/`set_plugin_palettes`;
   - call it from Save instead of `place_plugins()`, because the panels and their names have not changed.

In both cases the settings window closes on Save, as it does now; only the re-creation of palettes disappears.

## 6. Documentation

`docs/areas/plugins.md`: describe the field order (as in the array), `visible_when`, and the fact that saving settings
does not rebuild palettes.

## 7. What NOT to do

- Do not change the ABI, host imports or the `abi` manifest.
- Do not change the `state.json` format or the field names (`folder`, `mode`).
- Do not change the Settings window in the plugin: the schema lives in `plugin.json`.
- Do not recreate the dock when saving settings if the set of panels is the same.

## 8. Definition of done

1. In Settings the field order matches `settings.fields`: mode first, then the folder path.
2. With `mode = embedded` the path field is neither displayed nor validated; with `debug` it is shown with the saved
   value (switching back and forth does not lose the path).
3. After Save the open Scripts panel does not flicker and does not close; palettes are not recreated.
4. Changed settings apply to the next plugin call (the debug-mode folder is visible to the plugin without a restart).
5. `cargo check -p bimcraft-ui-egui` (and `cargo clippy` without `--all-targets`) pass. Do not run tests without a
   direct request.

## 9. Order of work

1. Part A (order) + a form test.
2. Part B (`visible_when`) + a test: a hidden field is not validated and its value is preserved.
3. Part C (no flicker) + a test: after Save the set of palettes and their visibility do not change.
4. Documentation.
