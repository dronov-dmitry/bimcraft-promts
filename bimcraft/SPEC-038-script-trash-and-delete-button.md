# SPEC-038. Deleting a script to the Trash and deleting a script button from Script Automation

Status: **draft**, implementation required
Date: 2026-11-24
Updated: 2026-11-30 — §13–§15: a warning about `.py` files whose name cannot be a script;
opening and choosing the scripts folder; an edit pencil on the script row (implemented).
Project: BIMCraft 031; the implementation and addenda §13–§15 are in BIMCraft-038 (Rust; `crates/pyaddins/src/store.rs` — `Store::delete`, `set_button`,
`remove_button`; `crates/ui-egui/src/pyaddins.rs` — `advanced`, `Make Button`, `Delete Script`,
the button context menu; `apps/bimcraft-cli/src/pyaddins.rs` — `pyaddin_delete`;
`crates/ui-egui/src/tests/pyaddins.rs`; `docs/areas/pyaddins.md`)
Source: an incident — **Delete Script** was pressed in Script Automation and the file
`~/.config/bimcraft/pyaddins/scripts/Change Wall Type.py` disappeared for good: `Store::delete` called
`std::fs::remove_file`, bypassing the Trash. The file had to be restored by hand from the repository.
On top of that, Advanced Settings has **Make Button**, but a created button can only be deleted from
the ribbon context menu, not from the script panel itself.
Related: SPEC-019 (panels), SPEC-020 (plugin panels), `docs/areas/pyaddins.md`.
Task type: data safety and user interface; the `.bimcraft` format does not change.

> **In short.** **Delete Script** must move the `.py` to the OS system Trash instead of deleting it
> for good; if the move fails, the file stays where it was. Next to **Make Button** there is a new
> **Delete Button**: it removes the open script's button from the ribbon (when there are several
> buttons, the one selected in the list). A script's buttons are still deleted together with it;
> restoring the `.py` from the Trash brings back only the file, the button has to be created again.

## 0. General working rules

1. Language — Russian; code and strings — English; window strings — `msg!`/`t()`.
2. Tests are written per §8; they are run only on request, CI separately. `check`, `build`,
   `clippy` (without `--all-targets`), `fmt --check`, `i18n check` are allowed.
3. **Commits are atomic.** One commit — one logically complete change; unrelated changes must not be
   mixed. Every commit builds and does not break existing behaviour.
4. Before a commit — `git diff` and `git status`; do not capture build artifacts, temporary files
   or other people's changes.
5. After a push — wait for a green CI; if it fails, find the cause, fix it in a separate atomic
   commit and repeat until the run succeeds.
6. **`std::fs::remove_file` is no longer used for user scripts.** Removing temporary `.part` files
   during a write stays as it is.
7. The only new dependency is `trash` (cross-platform OS Trash). No `unsafe` is added to our code.

## 1. The problem

| Action | How it is now | Consequence |
|---|---|---|
| **Delete Script** | `Store::delete` → `std::fs::remove_file(&path)` | the file is wiped from disk; it is not in the Trash |
| Restoring a script | — | only possible by hand, if a copy exists |
| The `Change Wall Type` example | `Store::seed` writes the examples only into a folder that has no `scripts/` yet | a deleted example does not come back by itself |
| **Make Button** | `store.set_button(...)`; a button with the same `label` is replaced | the button appears on the ribbon |
| Deleting a button from the ribbon | only a right click on the button → **Remove Button** | Advanced Settings offers no way to do it |
| Deleting a script | its buttons are deleted along with the file | restoring the file does not bring the button back |

The incident exposed two separate problems:

1. **Data loss.** `remove_file` is irreversible, does not ask for confirmation and leaves no trace.
   The user expects **Delete Script** to behave like deleting a file in a file manager.
2. **Asymmetric UI.** **Make Button** creates a button, but there is no reverse action next to it;
   finding **Remove Button** in the ribbon context menu is not something one would guess.

## 2. Goals

1. **Delete Script** moves the script file to the OS system Trash and it can be restored with the
   standard means (file manager, Windows Recycle Bin, Trash on macOS).
2. On any failure to move, the file stays in the scripts folder; there is no permanent deletion.
3. After a successful deletion the status says the script is in the Trash and names it.
4. The MCP tool `pyaddin_delete` has the same behaviour (it calls the same `Store::delete`).
5. In Advanced Settings, next to **Make Button**, there is **Delete Button**, which removes the open
   script's button from the ribbon.
6. If a script has several buttons, **Delete Button** deletes the selected one; if it has none, the
   button is disabled with a clear tooltip.
7. A script's buttons are deleted together with the script, as they are now; the status and the
   documentation explain that restoring the `.py` from the Trash does not bring the button back.
8. The existing **Remove Button** ribbon context menu keeps working; the new and the old path use
   the same `Store::remove_button`.
9. Old `buttons.json`, script names and the `.bimcraft` format do not change.
10. Tests do not write into the developer's or CI's real Trash.

## 3. Non-goals

- Do not build a Trash of our own inside `pyaddins/` and do not add a restore screen to the app.
- Do not add Undo for script deletion: this is a file operation, not model state.
- Do not change `buttons.json` (the `label`, `script`, `panel`, `tip`, `inputs` fields).
- Do not change the `.bimcraft` and `.bimt` formats or the behaviour of the examples (`seed` still
  writes them once).
- Do not change the script naming rules or the size limits.
- Do not add a new MCP tool for deleting a button; the UI and the existing `Store::remove_button`
  are enough.
- Do not make a mandatory modal delete confirmation: the operation is reversible through the Trash.

## 4. Key decision

**A script is deleted with `trash::delete(&path)`, a button with the existing
`Store::remove_button(label)`.**

- The new `trash` dependency (5.x) is the only practical cross-platform way to put a file into the
  system Trash: Linux (XDG Trash), Windows (Recycle Bin), macOS (Trash). Our own implementation would
  need three platforms, FFI and `unsafe`, so it was rejected.
- `Store::new` always uses the system Trash. For tests a hidden constructor is added,
  `Store::with_trash_dir(dir, trash_dir)` (`#[doc(hidden)]`), which moves the file into the given
  directory; it is not used in production.
- A button's identity is its `label` (as in `set_button`/`remove_button`): the label is unique in
  `buttons.json`. **Delete Button** deletes the button by its label, not "all buttons of the script".
- The order of script deletion is chosen so that a failure loses neither the file nor the buttons:
  1. compute `buttons` without this script's buttons;
  2. save them (if the list changed);
  3. move the `.py` to the Trash;
  4. if step 3 failed — restore the previous `buttons.json` and report the error; the file stays.
- Restoring from the Trash brings back only the `.py`. The buttons are not restored: they were
  removed from `buttons.json` at the moment of deletion. This is documented; the button is created
  again with **Make Button**.

## 5. Stage A. Trash for a script

### 5.1. Dependency and licences

- In the workspace `Cargo.toml`: `trash = "5"` (the current 5.x at implementation time).
- In `crates/pyaddins/Cargo.toml`: `trash = { workspace = true }`.
- `Cargo.lock` is updated as usual.
- Add `trash` and its transitive dependencies to `NOTICE` per the project's rules; check
  `cargo deny`/the licence audit if CI has one.
- No other crate uses `trash`: the file operation stays in `bimcraft-pyaddins`.

### 5.2. `Store::delete`

The current code:

```rust
pub fn delete(&self, name: &str) -> Result<(), String> {
    let path = self.path(name)?;
    std::fs::remove_file(&path).map_err(|_| format!("there is no script `{name}`"))?;
    // ... remove buttons ...
}
```

The new behaviour:

1. `self.path(name)?` — the same name check.
2. If the file is missing — the error ``there is no script `{name}` ``; the Trash is not touched.
3. Read the current buttons and get the list without the buttons whose `button.script == name`.
4. If the list changed — `save_buttons(&remaining)?`. A write error is returned before the file is
   deleted: the script stays where it is.
5. `trash::delete(&path)`:
   - success — return `Ok(())`;
   - failure — try to restore the previous button list via `save_buttons(&before)`; return
     `` `{name}` could not be moved to the Trash: {e} ``. If the buttons also failed to be
     restored, add to the error that the buttons were not restored; the file is intact either way.
6. There is no `remove_file` for `.py` in either the success or the failure path.

Notes:

- `trash::delete` keeps the file name; restoring from the Trash returns `<name>.py` (the OS may add a
  suffix on a name conflict — that is normal).
- `BIMCRAFT_PYADDINS` may point at another partition; `trash` uses that partition's Trash
  (XDG `.Trash-$uid`). If the partition's Trash is unavailable, the operation fails and the file
  stays where it is.
- Deleting a running script does not have to stop it; if the OS refuses to move a busy file, an
  error is shown. On Linux and macOS this usually does not get in the way; on Windows a lock is
  possible.

### 5.3. Test seam

- Add a private deletion-strategy field to `Store`:
  - `Trash::Os` — `trash::delete` (production);
  - `Trash::Dir(PathBuf)` — move into the given directory (tests only).
- `Store::new(dir)` → `Trash::Os`.
- `#[doc(hidden)] pub fn with_trash_dir(dir, trash_dir)` — for the `bimcraft-pyaddins` and
  `bimcraft-ui-egui` tests; it is not advertised in the documentation.
- `Store` stays `Clone`, `Debug`, `PartialEq`; the field does not affect `stamp()` or the script list.
- The real Trash is not used in tests: tests must not leave files on the developer's machine and
  must not depend on an XDG/Recycle Bin being available in a CI container.

### 5.4. User interface

- Successful deletion: the status `` `{name}` is in the Trash. `` (not an error).
- Error: the text from `Store::delete`, `error: true`; the script row stays, `reload()` does not lose
  the other scripts.
- After success: `reload()`; the open row of the deleted script closes (`reload` already clears
  `open` when the script is gone).
- No confirmation is added: the button is reversible as it is. The tooltip on **Delete Script**:
  "Move the script to the system Trash" (or an equivalent).
- `Delete Script` stays on the row with **Edit**; it does not change visually apart from the tooltip.

### 5.5. MCP

- `pyaddin_delete` (`apps/bimcraft-cli/src/pyaddins.rs`) keeps calling `store.delete(n)` and
  returning `{"deleted": n}`; only the semantics change — the file goes to the Trash.
- The tool's response and schema do not change, so agents are not broken.
- In the tool description and in `docs/areas/pyaddins.md` state: deletion moves the script to the
  system Trash; restoring brings back the file but not the buttons.
- The read-only mode does not change: `pyaddin_delete` is still forbidden.

## 6. Stage B. `Delete Button`

### 6.1. Placement and appearance

In the open script's Advanced Settings, after the **Button label** and **Ribbon panel** fields:

- **Make Button** and **Delete Button** sit on one row (or next to each other if the width is not
  enough).
- **Delete Button** is an ordinary button; when the script has no buttons it is disabled.
- Tooltip: "Delete the selected button from the PyAddins tab"; when disabled:
  "This script has no button on the ribbon".
- The **Edit** / **Delete Script** row stays below, unchanged.

### 6.2. Choosing a button when there are several

Since one script can have several buttons (different `label` and `panel`), a **Button on the ribbon**
selector is added above the fields:

- The list contains only the buttons with `button.script == name`, in `buttons.json` order; the row
  format is `Label — Panel`.
- If there are no buttons — the selector shows **None**, and **Delete Button** is disabled.
- If there is one — it is selected automatically.
- If there are several — the first is selected by default; the choice is kept while this script is open.
- When a button is selected, the **Button label** and **Ribbon panel** fields are filled with its
  values — so **Make Button** replaces exactly it and **Delete Button** deletes exactly it.
- Editing **Button label** or **Ribbon panel** by hand resets the choice to **New button** (creating a
  new one); **Delete Button** is then disabled, so the wrong thing is not deleted.
- The choice state is stored in `PyAddins` (for example, `selected_button: Option<String>`) and is
  reset when another script is opened, on `reload()`, or when the button disappears.

### 6.3. Behaviour

- Clicking **Delete Button**:
  1. take the selected button's `label`;
  2. `store.remove_button(&label)`;
  3. success — the status `` `{label}` is off the PyAddins tab. ``, `reload()`, the choice is reset;
  4. error — the status carries the error text (`there is no button ...`, a write error), nothing
     changes.
- The script stays open and selected; its form, values and log are not reset.
- Exactly one button is deleted. This script's other buttons and other scripts' buttons stay.
- **Make Button** does not change behaviour: it creates a new button or replaces one by `label`.
  After success, `reload()` and the choice moves to the created/replaced button.
- If the button was already deleted by an agent or another process, `remove_button` returns
  ``there is no button `{label}` ``; the status shows it, `reload()` refreshes the list.

### 6.4. Ribbon context menu

- The existing **Remove Button** item (right click on a ribbon button) stays.
- It and **Delete Button** call the same `Store::remove_button`; a shared UI helper can be extracted
  so the status and `reload()` are the same.
- Renaming **Remove Button** to **Delete Button** is not required; if the rename is done, update the
  `.pot`/`.po` and `docs/areas/pyaddins.md`. Preferably keep both names as they are, so the familiar
  context is not changed.

### 6.5. Edge cases

- The script has no buttons → the selector shows **None**, **Delete Button** is disabled.
- The script has one button → it is selected automatically, deletion is one click.
- The script has several buttons → the selected one is deleted, the rest stay.
- `buttons.json` is missing or empty → **None**, disabled; `Make Button` creates the file as now.
- `buttons.json` is corrupted → `Store::buttons()` already returns an empty list; **Delete Button**
  is disabled. Do not mask a read error as a successful deletion.
- A button refers to a deleted script → it does not show up in the open script's selector; it is
  cleaned up by the normal deletion or a manual edit, as before.
- Deleting a script → its buttons are deleted (existing behaviour), the selector and the row disappear.

## 7. Compatibility

- `buttons.json` does not change; old files are read as before.
- `.bimcraft`/`.bimt` do not change.
- `Store::delete` keeps the `Result<(), String>` signature; only the way of deleting changes.
- `pyaddin_delete` keeps the response `{"deleted": name}`; agents that treated deletion as permanent
  will now see the file in the Trash — this is the intended change.
- The examples (`seed`) are still written once; a deleted example does not come back by itself. This
  is mentioned separately in the documentation so it is not confused with the Trash.
- A script restored from the Trash under another name appears in the list under that name; the old
  buttons do not refer to it.

## 8. Test plans

1. `Store::delete` with `Trash::Dir` (a temporary folder): the `.py` disappears from `scripts/` and
   appears in the test Trash under the same name; `Ok` is returned.
2. The deleted script's buttons disappear from `buttons.json`; other scripts' buttons stay.
3. Deleting a non-existent script: the error ``there is no script `...` ``; the Trash is empty; the
   buttons are unchanged.
4. A move failure (the test Trash is unavailable/read-only): an error; the `.py` stays in `scripts/`;
   `buttons.json` is restored.
5. Restoring: a file from the test Trash returns to `scripts/`; `scripts()` sees it again; after the
   restore there are no buttons (the documented behaviour).
6. `Store::with_trash_dir` does not affect `stamp()`, the script list or `PartialEq`/`Clone`.
7. UI: the script has one button → the selector shows it, **Delete Button** is active; a click deletes
   the button, the script stays, the status is successful, `buttons.json` is updated.
8. UI: the script has no buttons → **Delete Button** is disabled, the tooltip is about the missing
   button.
9. UI: the script has two buttons → the selector shows both; deleting the selected one leaves the
   second.
10. UI: **Delete Script** → the row and the buttons disappear, the status mentions the Trash; on a
    Trash error the row stays and the status is an error.
11. The **Remove Button** context menu and **Delete Button** give the same result and status.
12. `pyaddin_delete` (MCP) calls the same path; the response is `{"deleted": name}`; read-only still
    refuses.
13. Code search: there is no `std::fs::remove_file` for `.py`; only the `.part` cleanup in
    `write_whole` remains.
14. A manual check on three OSes (or the available ones): Linux — XDG Trash, Windows — Recycle Bin,
    macOS — Trash; the file is restored by the standard file manager.

> The tests in this spec are described but are not run without a separate request; CI is separate.

## 9. i18n and documentation

- New strings (English msgids, translations per the project's rules):
  - `Delete Button`
  - `Button on the ribbon`
  - `None`
  - `` `{}` is in the Trash. ``
  - `` `{}` is off the PyAddins tab. ``
  - `Delete the selected button from the PyAddins tab`
  - `This script has no button on the ribbon`
  - `Move the script to the system Trash`
- The existing `Make Button`, `Delete Script`, `Remove Button`, `Button label`, `Ribbon panel` are
  not renamed without a separate reason.
- Update `translations/ui/bimcraft-ui.pot` and all `.po` files; `i18n check` must be green.
- `docs/areas/pyaddins.md`:
  - in the section about the folder and deletion: **Delete Script** moves the `.py` to the system
    Trash; restoring brings back the file but not the buttons;
  - in the Advanced Settings description: **Make Button**, **Delete Button**, choosing a button when
    there are several;
  - in the ribbon description: **Remove Button** in the context menu and its relation to
    **Delete Button**;
  - in the MCP section: `pyaddin_delete` moves to the Trash, the response is unchanged.
- `NOTICE`: add `trash` and its transitive dependencies.
- If the project has a `README`/`docs/areas` describing the panel, check that the mention of
  "Delete Script" does not promise permanent deletion.

## 10. Acceptance criteria

- [ ] **Delete Script** moves the `.py` to the system Trash; `std::fs::remove_file` is not used for
      scripts.
- [ ] On a Trash error the file stays where it is, the buttons are not lost, the status explains the
      cause.
- [ ] The success status says the script is in the Trash and names it.
- [ ] `pyaddin_delete` uses the same behaviour; the response and read-only do not change.
- [ ] Advanced Settings has **Delete Button**; it removes the open script's button from the ribbon.
- [ ] With several buttons there is a choice; with none the button is disabled with a tooltip.
- [ ] **Make Button** works as before; selecting an existing button allows replacing it.
- [ ] The **Remove Button** context menu keeps working and uses the same `Store::remove_button`.
- [ ] The §8 tests do not write into the real Trash; the `with_trash_dir` test seam is used only in
      tests.
- [ ] i18n, `docs/areas/pyaddins.md`, `NOTICE` are updated.
- [ ] Old `buttons.json` and `.bimcraft` are read without migration.

## 11. Risks and questions

| Risk | Answer |
|---|---|
| `trash` is unavailable on the `BIMCRAFT_PYADDINS` partition | an error, the file stays; there is no permanent deletion |
| The OS Trash is emptied or the file is lost | that is outside the app anyway; the app does not promise eternal storage |
| Windows locks a busy `.py` | an error with a cause; the script is not lost |
| Tests write into the real Trash | the mandatory `with_trash_dir`; the real Trash only in the manual check |
| Restoring does not bring the button back | documented; the button is created with **Make Button** |
| Several buttons on a script | the selector; the selected one is deleted, not all |
| The button label was edited by hand | the choice resets to **New button**, deletion is unavailable until a choice |
| `buttons.json` was changed by an agent between the choice and the click | `remove_button` returns "no button"; `reload()` refreshes the list |
| The new dependency and licences | `trash` is MIT; add it to `NOTICE`, check the audit |

1. Should a script's buttons be saved in a separate manifest on deletion, so restoring from the
   Trash also brings the button back? In this spec — no: the OS Trash holds only the file.
2. Should the **Remove Button** context menu stay, or be renamed to **Delete Button** for
   consistency? By default — keep it.
3. Is a separate "Restore from Trash" item needed in the app? In this spec — no, restoring is done
   with the OS's standard means.
4. Should a running script be stopped before deletion? By default — no; an OS error is shown if the
   file is busy.

## 12. Definition of Done

- [ ] `trash` is wired into the workspace and `bimcraft-pyaddins`; `Cargo.lock` and `NOTICE` are
      updated.
- [ ] `Store::delete` moves the `.py` to the Trash; buttons are deleted atomically with a rollback on
      error.
- [ ] The `Store::with_trash_dir` test seam; the §8 tests.
- [ ] UI: the deletion status, **Delete Button**, the button selector, the disabled state.
- [ ] The MCP `pyaddin_delete` and read-only are verified.
- [ ] i18n, `docs/areas/pyaddins.md`, `NOTICE`.
- [ ] `check`, `build`, `clippy`, `fmt --check`, `i18n check` are green (per the project's rules).
- [x] Addendum §13: files whose name cannot be a script are listed in the Player and in the status
      bar.
- [x] Addendum §14: the scripts folder can be opened, changed and set back to the default; the
      window and the MCP see the choice.
- [x] Addendum §15: every script row has a pencil that opens the `.py` in the editor.

## 13. Addendum (implemented 2026-11-30): a file whose name cannot be a script

**Problem.** A copy of a script was put into the `scripts/` folder under the name
`Change Wall Type (copy).py`. `Store::scripts()` silently discarded the file: `check_name` allows only
letters, digits, spaces, `_` and `-`, and brackets are not among them. The user saw the file on disk
but not in **Script Automation**, and did not know why. Silence here is the same loss of trust as
permanent deletion.

**Decision.** Do not change the naming rules, but report files that do not match them.

- **`Store::unusable()`** (`crates/pyaddins/src/store.rs`) returns `Vec<Unusable>` — one entry per
  `.py` file whose name without the extension fails `check_name`. `Unusable` holds `file` (the name
  with `.py`, as in a file manager) and `problem` (the reason from `check_name`). The list is sorted
  case-insensitively and capped at `MAX_UNUSABLE = 50`; directories with a `.py` extension and files
  with other extensions are not included.
- **The Script Automation panel**: while such files are in the folder, a permanent banner is shown
  above the search and the list: `BIMCraft can't use "<files>" in the scripts folder: a name is
  letters, digits, spaces, _ and -.` Each name is quoted so it is visible where one ends and the
  next begins. The banner does not get in the way and disappears after a rename and `reload()`.
- **Status bar**: the same message with the list of names is shown once, when the set of such files
  changed — including when the panel was closed. It does not reappear on every frame;
  `PyAddins::notified_unusable` remembers the set already shown. When the files are renamed to valid
  names or deleted, the warning is cleared; if the status bar is showing another message by then, it
  is not overwritten.
- **Refresh**: `PyAddins::unusable` is re-read in `reload()` together with the script list, that is,
  by the normal folder watch (0.8 s), by **Reload** (LS) and after panel actions.
- **Documentation and i18n**: `docs/areas/pyaddins.md` (the "Where scripts live" section) explains
  that a file with an invalid name is not hidden silently; the new string is added to
  `translations/ui/bimcraft-ui.pot` and all `.po` files.
- **Tests**: `bimcraft-pyaddins` — `unusable` finds the file with brackets and the hidden `.hidden.py`,
  keeps the valid script in `scripts()` and does not take `notes.txt`/the `folder.py` directory; UI —
  the file `Bad (copy).py` appears in `PyAddins::unusable`, the banner names it and the allowed
  characters, and the status bar contains its name.

**Does not change.** The naming rules and size limits, `seed`, the `.bimcraft` format,
`buttons.json`, the behaviour of the MCP tools. `pyaddin_list` still lists only valid scripts; the
warning is a user-interface matter.

**Limitation.** If there are more such files than `MAX_UNUSABLE`, the first 50 are listed; the
message still says they exist.

**Implemented in BIMCraft-038** by commit
`9f33c00 PyAddins: say when a .py in the folder has a name that can't be a script` (after commit
`d0cb1b5` with the Trash and **Delete Button**).

## 14. Addendum (implemented 2026-11-30): opening and choosing the scripts folder

**Problem.** To see where the scripts live, or to move them elsewhere, there was only
`BIMCRAFT_PYADDINS` — an environment variable. The interface could neither open the folder nor assign
its own; and a user who had chosen a new folder could not see which folder the Player reads, and
confused an example from the new folder with an old script.

**Decision.** One **Folder** button on the **Scripts** panel of the PyAddins tab, with a menu:

- **Open Folder** — opens the current scripts folder in the system file manager;
- **Change Folder…** — the system directory chooser dialog; the chosen folder becomes the PyAddins
  folder: `.py` files are read from its `scripts/` subfolder, while `buttons.json` and `settings.json`
  stay next to it;
- **Use Default Folder** — returns to the default folder; the item is active only when a custom one is
  chosen.

**Behaviour on change.**

1. The path is saved to the `pyaddins-path` file next to `favorites.json`
   (`~/.config/bimcraft` on Linux, `%APPDATA%\BIMCraft` on Windows,
   `~/Library/Application Support/BIMCraft` on macOS); the file holds one absolute path, at most
   4096 bytes, written atomically through the shared `write_whole`, and the removal is idempotent.
2. `Store::default_store()` reads the chosen folder; priority:
   `BIMCRAFT_PYADDINS` → the chosen folder → the default one.
3. A new folder gets `scripts/` and the examples (`seed`) like any new folder; old scripts are
   **not migrated** — only the place they are read from changes.
4. The window re-reads the folder at once: `use_pyaddins` calls `seed()` and `reload()`; the open
   script, its forms, descriptions and the selected button are reset — they belonged to the old folder.
5. The status bar says `Scripts are now kept in <scripts folder>`; at the very top of the
   **Script Automation** panel it is permanently shown which scripts folder it reads (a long path is
   truncated so the dock is not widened).
6. In the script's **Advanced Settings** an **Open Folder** button for the same folder stays.

**Opening the folder.** `bimcraft_pyaddins::folder::show` launches the file manager without waiting:
`gio open` (else `xdg-open`) on Linux, `open` on macOS, `explorer` on Windows. There are no new
dependencies; a launch error is shown in the status bar.

**MCP.** `bimcraft-cli mcp` builds `Store::default_store()` from the same chosen folder, so the agent
and the window work with one set of scripts; `BIMCRAFT_PYADDINS` still takes precedence.

**Documentation.** `docs/areas/pyaddins.md`: the folder layout, the selection priority, the Folder
menu, the folder row in the Player; `crates/pyaddins/CLAUDE.md` — storing the choice in `store.rs` and
the `folder.rs` module.

**Tests.** `bimcraft-pyaddins`: the chosen path is stored next to favorites, only an absolute path is
accepted, clearing the choice is idempotent. UI: the **Folder** tool is present in both profiles. The
system folder chooser dialog is not opened by an automated test.

**Limitations.** The environment variable takes precedence over the interface choice; the choice is
user-level, not project-level; old scripts do not migrate.

**Implemented in BIMCraft-038** by commits
`21e00e5` (Open Folder button), `98c7dba` (Folder menu, folder choice, `pyaddins-path`) and
`f1e44f7` (which folder is read — in the Player).

## 15. Addendum (implemented 2026-11-30): an edit pencil on the script row

**Problem.** A script could be opened in the editor only through **Advanced Settings → Edit**: expand
the row, expand the settings, find the button. In a list of dozens of scripts that is extra steps.

**Decision.** On every **Script Automation** row, next to ▶ **Run**, there is now a pencil button of
the same size and in the same tinted square:

- it opens the `.py` through `Store::edit`, that is, in the editor set in **PyAddins → Python**, and if
  none is set — in the system editor for `.py`;
- this is editing, **not running**: on Linux the `.py` association often leads to Python or Wine,
  which would execute the script, so `editor.rs` rejects such handlers and takes a text one;
- the tooltip is `Open the script in your editor`; for a screen reader the button is called `Edit
  <name>` (for example, `Edit Change Wall Type`), so the rows are distinguishable;
- an editor launch error is shown in the status bar, as for **Edit** in Advanced Settings; the **Edit**
  button there stays and does the same thing through the same `Store::edit`.

An `Icon::Edit` (pencil) was added in `crates/ui-egui/src/icons.rs`; the row draws it with the same
code as ▶ (`edit_script` next to `play`), so the width of the row and of the panel does not change.

**Documentation.** `docs/areas/pyaddins.md` — in the Script Automation description: the row, its ▶ and
the pencil.

**Tests.** UI: a script row has an `Edit Row` button; the editor launch itself is checked by the tests
of `crates/pyaddins/src/editor.rs` (the editor from the setting, a launch error, a missing editor).

**Implemented in BIMCraft-038** by commit
`ff9bdbc PyAddins: a pencil on every script's row opens it in the editor`.
