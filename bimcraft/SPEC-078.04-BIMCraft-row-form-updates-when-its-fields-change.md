# SPEC-078.4. BIMCraft: a list row's form is rebuilt when its `fields` change

- **Status:** task
- **Date:** 2026-12-11
- **Repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078` (host)
- **Related:**
  - `SPEC-079.3-plugin-fields-declared-in-the-script.md` — the plugin declares fields in the script itself;
  - `SPEC-078.3-BIMCraft-ABI-4-describe-minimal-manifest.md` — ABI 4 and `describe()`;
  - `SPEC-078.2-BIMCraft-plugin-settings-window.md` — the Settings window.
- **Type:** window behavior fix. ABI does not change: a row's `fields` could already arrive
  arbitrary in every `panel_catalog` answer; only the form cache was broken.

## 0. Rules

- Work in the real host repository at the path above.
- Code, comments and UI strings — English; documentation in `BIMCraft-078` — English
  (this spec is Russian).
- **Do not run `cargo build` or tests** without an explicit request from the user; `cargo check`
  and `cargo clippy` (without `--all-targets`) are allowed.
- Do not change ABI 1–3 behavior.

## 1. Goal

1. If a row's `fields` changed between two panel answers, the host **rebuilds** that row's form
   instead of keeping the old one.
2. Values the user has already entered are preserved for fields that remain with the same `id`;
   new fields start at `default`; removed fields disappear.
3. An open row stays open, and the form's error line is reset (the schema changed).
4. Without this, a plugin cannot add a field after Refresh: the form is cached by the row `id`
   and the new `fields` are ignored.

## 2. Current behavior

- The `panel_catalog` answer arrives in `apply_panel_answer`
  (`crates/ui-egui/src/plugin_panels.rs:747`); the list branch is `:810-819`:

  ```rust
  // A row that hid keeps its form until it is back; a row that is gone loses it, and a new one starts at defaults.
  let mut rows = BTreeMap::new();
  for row in &list.rows {
      let form = state.rows.remove(&row.id).unwrap_or_else(|| PluginForm::from_field_list(&row.fields, &self.session.model));
      rows.insert(row.id.clone(), form);
  }
  ```

  For an existing `id` the form is taken from `state.rows` as is; `row.fields` are not read. This
  is exactly why a field added by the plugin does not appear after Refresh, even though the
  documentation promises otherwise (`docs/areas/plugins.md:529`: "Rows are refreshed by `on_open`, the Refresh button and
  after an action").
- `PluginForm` (`crates/ui-egui/src/plugin_form.rs:61-65`) does not remember the schema it was
  built from: `label`, `fields`, `error`. There is nothing to compare `fields` against the cache with.
- `PluginForm::from_field_list` (`:97-99`) → `from_fields` (`:107-124`) builds fields from the
  schema array; `resolve_values` (`:148-150`) returns the field values as call parameters;
  `apply_values` (`:183-222`) distributes the parameters back over the fields — this is enough to
  carry values into the new form.
- The row limits do not change: 2000 rows, 32 fields, 4 actions
  (`crates/plugin/src/answer.rs:27`, `:251-265`).

## 3. Part A. Rebuilding the form from `fields`

### A1. `PluginForm` remembers its schema

- In `crates/ui-egui/src/plugin_form.rs` add a field `schema: Vec<Value>` (the `fields` array
  the form was built from).
- `from_fields(fields, model, settings)` (`:107`) fills `schema: fields.to_vec()`; through it,
  the schema is obtained by `from_field_list` (`:97`) and `from_settings` (`:103`).
- `from_schema` (`:76`, the function form, not a row) sets `schema: Vec::new()`.
- Add `pub(crate) fn schema(&self) -> &[Value] { &self.schema }`.

### A2. Comparing and carrying values over

In the list branch of `apply_panel_answer`, replace `unwrap_or_else` with handling of three cases:

```rust
let mut rows = BTreeMap::new();
for row in &list.rows {
    let form = match state.rows.remove(&row.id) {
        // Same schema: the form stays, the user's values are intact.
        Some(form) if form.schema() == row.fields.as_slice() => form,
        // Schema changed: a new form, the surviving fields' values are carried over by id.
        Some(old) => {
            let mut rebuilt = PluginForm::from_field_list(&row.fields, &self.session.model);
            if let Ok(values) = old.resolve_values(&self.session.model) {
                rebuilt.apply_values(&values, &self.session.model);
            }
            rebuilt
        }
        None => PluginForm::from_field_list(&row.fields, &self.session.model),
    };
    rows.insert(row.id.clone(), form);
}
```

- The comparison is over the whole array, preserving order: the order defines the form's
  appearance, so reordering fields is also a change.
- `resolve_values` may fail (a required field is empty, a number was not parsed). Then the new
  form keeps its default values: there is nothing to carry over, and the error is not shown (the
  schema changed, so the old error does not apply to it).
- `apply_values` coerces a value to the new field type (the text "5" in an `integer` becomes 5); a
  field absent from the new schema is simply not carried over.
- `state.open_rows` is already cleaned by the `id` list (`:812`) — an open row stays open.
- Rewrite the comment at `:810`: "a row keeps its form while its fields are the same; when they
  change the form is rebuilt and the values of the fields that remain are carried over".

### A3. What not to do

- Do not change the row `id` and do not recreate the panel state: only the form is updated.
- Do not touch the function forms (`from_schema`) or the Settings window (`from_settings`): their
  schema is immutable for the lifetime of the window.
- Do not change `PanelAnswer`/`ListRow`/`MAX_ROW_FIELDS`: `fields` are already accepted as any objects.

## 4. Part B. Documentation

- `docs/areas/plugins.md:518` (description of a row's `fields`): add that `fields` may change
  from answer to answer; the window rebuilds the form, preserving the values of fields with the
  same `id`, and new fields start at `default`.
- `docs/areas/plugins.md:529` (row refresh): clarify that Refresh/`on_open`/an action reread the
  fields too, not just the list.

## 5. Test

Regression in `crates/ui-egui/src/tests/plugins.rs` (a template is the progress test with
`start_job_for_test`, `:620`):

1. The panel returns a row with a single field `level`; open the row and enter a value.
2. The second `panel_catalog` answer brings the same row with fields `level` and `start`.
3. Check: the row's form has two fields (`PluginForm::field_names`, `#[cfg(test)]`), the `level`
   value is preserved, `start` is at its default.
4. The third answer without `start`: the field disappeared, `level` is intact.

Do not run tests without a request from the user (rule 0); the test is written, running it is up
to the user.

## 6. Definition of done

1. The plugin (after SPEC-079.3) in debug: edit `.py` + Refresh → the new field appears in the
   row's form; previously entered values are not reset.
2. Removing a field from the declaration + Refresh → the field disappears, the other values are
   intact.
3. `on_open`, Refresh and the answer after an action behave the same.
4. A row whose schema did not change is not rebuilt: values and open state are not disturbed.
5. `cargo check -p bimcraft-ui-egui`, `cargo clippy -p bimcraft-ui-egui`, `cargo fmt --all --check`
   — clean; build and tests — on the user's command.

## 7. What does not change

- ABI 1–4, the panel answer format, the limits (2000 rows, 32 fields, 4 actions).
- Function forms and the Settings window.
- The behavior of rows whose `fields` do not change.
