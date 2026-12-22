# SPEC-099. The Save button in the plugin Markdown report: saving the report to a `.md` file

- **Number:** SPEC-099
- **Date:** 2026-12-20
- **Status:** draft, implementation required
- **Task type:** UI (plugin report dialog), exporting text to a file, egui and Rune parity
- **Base version:** BIMCraft 1.0.0-pre.1 (`BIMCraft-078`, branch `tz-078-plugin-limits-abi3`)

## 1. The request and the current state

The Markdown report that a plugin shows in its dialog must be not only copyable with the **Copy**
button but also **savable to a file** with a **Save** button — primarily as `.md` with the original
Markdown text the plugin sent.

What already exists in the code:

- **egui (the main application):**
  - `crates/ui-egui/src/plugins.rs`:
    - `PluginReport` stores the title (the plugin button label), the source text truncated to 256 KiB
      (`cut_report`/`MAX_REPORT_TEXT`), the format `ReportFormat::{Text, Markdown}`, the parsed `Document`
      (`parsed`), warnings (`warnings`, e.g. about truncation or unreadable Markdown) and the `copied` flag.
      The `source()` method returns the source text — exactly what **Copy** puts into the clipboard.
    - `BimApp::plugin_report_window` (~828–868) draws the modal dialog 680 px wide: warnings,
      the rendered Markdown (or text lines in a monospace font for `Text`/a parse error) and the bottom
      panel with **Close** and **Copy** buttons. `Copy` calls `ctx.copy_text(report.source().to_string())`,
      after which the button label becomes `Copied`. There is no save-to-file button.
    - The report is opened via `BimApp::open_plugin_report`: from `finish_plugin_function` (an ordinary function
      call), from `plugin_panels.rs` (joining batch reports and calling the panel) and from `show_panel_call`.
    - The dialog currently scrolls only vertically: the body is built by `crate::popup::body_salted`
      (`crates/ui-egui/src/popup.rs`, ~343–360) — `ScrollArea::vertical().id_salt(...).max_height(...)`,
      while horizontal `ScrollArea`s exist only inside individual tables (`markdown::show_table`) and code
      blocks (`markdown::show_code`). There is no horizontal scrolling of the whole report body: wide content
      outside these blocks, or a report wider than the window, cannot be scrolled to the right.
  - The file-saving infrastructure already exists:
    - `BimApp::ask_file` (`crates/ui-egui/src/dialog.rs`) and `BimApp::ask_path` (`lib.rs`, ~5493–5497)
      open the system `rfd::AsyncFileDialog` via `.add_filter(...).set_file_name(...)`,
      return the path on the next frame and are protected against opening a second dialog at the same time.
    - `bimcraft_core::files::{file_name, named}` (`crates/core/src/files.rs`): `file_name` substitutes
      the extension and strips `/` and `\` from the name, `named` adds/replaces the extension from a list.
    - In tests the system dialog is not opened: the answer comes via `crate::dialog::BEGUN`
      (`crates/ui-egui/src/tests/*.rs`).
- **Rune (the second frontend, kept in parity):**
  - `crates/ui-rune/src/discipline/report.rs`: `Report` — the same report model (title, text with the
    256 KiB limit, format `Text`/`Markdown`, `parsed`, `warnings`, `copied`, `source()`). `foot()` returns
    `[Copy, Close]`, `press("copy")` puts `source()` into the clipboard via `host.copy_text` and changes the label to
    `Copied`. There is no method/action for saving to a file.
  - The dialog framework already supports files:
    - `Foot` (`crates/ui-rune/src/discipline.rs`, ~143–158) has the fields `file: Option<&'static str>`
      (the suggested name) and `filters: &'static [(&'static str, &'static [&'static str])]`.
    - `ui/discipline.rs::foot` (~257–271) with `file: Some(name)` opens `tx.save_file` with the title,
      `file_name` and filters, and passes the response to `App::discipline_saved` → `Route::Project::saved` →
      `Discipline::saved(action, path, host)`.
    - Implementation examples: `discipline/quantities.rs::saved` (writes via a command and says
      `host.say(tf("Written to {}", …))`, puts the error into `self.error = Some(why)`),
      `discipline/codecheck.rs` (`Foot { file: Some("building-code.xml"), filters: xml, … }`).
    - Limitation: `Foot.file` is `&'static str`, while the report title (the plugin button label) arrives at
      runtime; for a file name from the title the field will have to become owning (`Option<String>`).
  - Through the shared `report::Report` in Rune are opened: the plugin function report (`app/plugins.rs`), the panel
    report (`discipline/pluginpanel.rs`), the Members report (`app/framing.rs`), the Revit import report
    (`app/revit.rs`), the hotkey list (`app/keys.rs`), and also `open_report` from `app/dialogs.rs`.
  - Scrolling of the discipline dialog body is currently vertical only: `ui/discipline.rs::shown` (~333)
    wraps `body` in `.scroll(ScrollSpec::default())`; there is no horizontal scrolling of the body, although
    Rune has `El::scroll_x()`/`El::scroll_xy()`. Report lines wrap at the fixed width
    `WIDTH = 680` pt (`discipline/report.rs`), so content that does not fit in width (wide
    tables, long unbreakable lines/words) cannot be scrolled to the right.

Bottom line: the report text itself already exists in both frontends (and exactly it is copied to the clipboard);
what is missing is the **Save** button, the system save dialog, writing the file and horizontal scrolling of the
report body when it becomes wider than the report window. The plugin response format and the ABI need no change.

## 2. Goals

1. **A Save button in the report dialog** — next to **Copy** and **Close**, in both frontends (egui and Rune).
   The external button order left to right: `Save`, `Copy`, `Close` (in egui the bottom panel is currently built
   `right_to_left`, so it is added to the left of `Copy`; in Rune — a `Foot` element before `copy`).
2. **A system save dialog**: pressing **Save** opens the system "save file" dialog with a
   suggested name based on the report title and a filter for the required format. The user chooses the folder
   and file name; the path may lack an extension — then it is added.
3. **The exact source, not the rendering**: the file gets `report.source()` as is — UTF-8 without BOM, without
   an added trailing newline and without Markdown/table/link transformations. It is the same text
   that **Copy** puts into the clipboard, including truncation to 256 KiB.
4. **The format determines the extension**: `.md` for `ReportFormat::Markdown`, `.txt` for
   `ReportFormat::Text`. The **Save** button is available in a report of any format (it is one dialog and one source),
   but the Markdown report is the main scenario and is saved as `.md`.
5. **Clear feedback:** on success a status line message `Written to <path>` (the string
   `Written to {}` already exists in the catalogs) without an error; the report dialog stays open. On a write error
   the error is shown in the report dialog itself (`Saved dialog: Couldn't save the report: <reason>`), the dialog does not
   close, the application does not crash, and saving can be retried.
6. **Cancel does nothing:** closing the system dialog without choosing a path creates no file, changes no
   status and closes no report.
7. **No side effects:** saving is a window action, not a model one: it does not change the project, does not mark it
   modified, creates no Undo step, is not written to autosave, does not reopen the file, does not add it to
   Recent, does not require the plugin `files` permission and does not change the plugin sandbox.
8. **Unified egui and Rune behaviour**: the same rules for the name, extension, content, cancellation and errors.
9. **Horizontal report scrolling**: if the report content becomes wider than the report window, it can be
   scrolled to the right — to the end of the widest line, table or code block, not only down; the same
   in egui and Rune. If the content fits in width, there is no horizontal scrolling and no extra empty margin.

## 3. Non-goals

- Do not change the plugin response format (`report` as a string or the `{text, format}` object), `report_parts`,
  Markdown parsing and rendering, the 256 KiB limit and the warnings about it.
- Do not change **Copy** behaviour: it still copies `source()` to the clipboard, and the label after pressing
  becomes `Copied`.
- Do not add a core, CLI, MCP or script command for saving the report: it is only a host UI action.
- Do not export rendered HTML/PDF/DOCX, images or individual tables; the original report
  text is saved.
- Do not add autosave, remembering the last folder in application settings, a default format setting
  or a new shortcut; Ctrl+S and other hotkeys stay as they are.
- Do not add **Save** to individual egui dialogs not built on `PluginReport` (the Revit import report
  in `revit.rs`, the Framing dialog in `framing_ui.rs`).
- Do not touch the embedded report inside the Rune plugin panel (`discipline/pluginpanel.rs` draws the report
  rows without its own Copy/Close buttons): there is no Copy button there, so a separate Save is not required.
  In Rune the shared `report::Report` will automatically give Save to the other report dialogs built on it (framing,
  Revit, the key list) — that is acceptable and is not a separate task.
- Do not change the scrolling of other modal dialogs, panels and discipline dialogs: horizontal scrolling
  is added to the body of the report dialog, not to all `body_salted`/`shown`. The nested plugin panel
  (`plugin_panels.rs`) and the other screens keep the current scrolling behaviour.

## 4. User scenario and UI

### 4.1. The Save button

- In the plugin report dialog the bottom panel has three buttons: **Save**, **Copy**, **Close** (left to right).
  The look and height are those of the existing dialog buttons; no separate icon is required.
- The button label is the localized `Save` (`t("Save")`; the string already exists in the catalogs). The label
  does **not** change to "Saved" after saving: the button opens the system dialog every time.
- The button is always enabled while the report dialog is open (including for empty text, for a report with
  a Markdown parse error and for a text report).
- The accessible button name is `Save`; in egui tests look for the button among the modal report dialog's buttons
  (as `Copy` is looked up now, accounting for other buttons with similar labels in the ribbon).
- In Rune the button is a `Foot` with `action: "save"`; its accessibility key in the widget remains the common Foot one:
  `discipline-foot-save` (as `discipline-foot-{action}` in `ui/discipline.rs`).

### 4.2. The system save dialog

- Pressing **Save** opens the system file save dialog (`rfd::AsyncFileDialog` in egui;
  `tx.save_file`/`FileDialogOptions` in Rune). The dialog title is localized (`Save` or
  `Save Report`); for Rune it is acceptable to use the existing title from the Foot button label.
- **The suggested file name** is built from the report title (`PluginReport.title` / `Report.title`,
  the plugin button label; plugin data, not translated):
  1. take the title as a string;
  2. replace the characters invalid in file names `/`, `\`, `:`, `*`, `?`, `"`, `<`, `>`, `|` and
     control characters (`U+0000–U+001F`) with `-`;
  3. strip spaces and dots at the edges (including trailing dots/spaces, invalid on Windows);
  4. limit the length to a reasonable cap (e.g. 80 Unicode characters, without splitting a character);
  5. if the string is empty after cleaning — take `report`;
  6. add the extension: `.md` for `Markdown`, `.txt` for `Text`.
  - Example: the title `01. Project report` → `01. Project report.md`; the title `A/B: *?` → `A-B- --.md`;
    an empty title or one made only of forbidden characters → `report.md`.
- **The dialog filter**: for Markdown — `Markdown (*.md)` with the extension `md`; for Text —
  `Text (*.txt)` with the extension `txt`. It is acceptable to use the short labels `Markdown`/`Text`, as
  `CSV`/`XML` in the existing `Foot.filters`; the contract defines the extension.
- **The extension of the chosen path**: if the user entered a name without an extension (`dir/report`), `.md`
  is added (for Markdown) or `.txt` (for Text). If the extension is not from the target list, it is replaced
  by the target one — per `bimcraft_core::files::named(path, &["md"])` /
  `files::named(path, &["txt"])`; the case `.MD`/`.TXT` is acceptable (a case-insensitive check, as in
  `files::has`). The final saved file always has the target format's extension.
- Overwriting an existing file is confirmed by the system dialog; after confirmation the application writes
  the file directly (`std::fs::write`) and replaces its contents.
- Cancel (Cancel/X/Escape in the system dialog) returns `None`/no path: nothing is written, no error message
  appears, the report stays open.
- While the system dialog is already open, pressing **Save** again (if the window is still available) does not
  open a second dialog — the existing `ask_file`/frontend protection behaviour is kept (in egui a status
  message about the already open dialog).

### 4.3. Writing the file and feedback

- **Content:** exactly the report `source()` in UTF-8, without BOM, without adding/removing line breaks and
  without a trailing newline. For a Markdown report it is the original Markdown (headings, tables,
  lists, code, `\|` escaping, etc.), not the rendered text. For a text report — the original
  lines.
- **A truncated report:** if the plugin source exceeded 256 KiB, the file gets the same truncated version
  that is in `PluginReport`/`Report` and copied by **Copy**; the limit warning stays in the dialog.
- **Unreadable Markdown:** if Markdown parsing failed and the dialog shows the source as text with a
  warning, **Save** is still available and writes the source to `.md`.
- **An empty report:** **Save** is available and creates an empty file (0 bytes).
- **Success:** the status line (egui `self.status`, Rune `host.say`/`app.message`) shows a
  non-error message `Written to <path>` (the existing string `tf("Written to {}", ...)`), where
  `<path>` is the final path with the added extension. The report dialog stays open in the same place
  (the scroll position and text do not change), the **Save** button keeps the `Save` label and can be pressed
  again (a new dialog with the same suggested name opens) or **Copy**/**Close** can be pressed.
  The report warnings do not change.
- **A write error** (no permissions, a non-existent folder, the path points to a directory, the disk is unavailable, etc.):
  - the report stays open; the application does not crash;
  - the report dialog shows an error line (`Couldn't save the report: <reason>`; a new string,
    via `tf` and the translation catalogs) in the error colour (`pal().error` in egui, `Discipline::error()` in Rune),
    selectable/copyable;
  - the error line is cleared on the next save attempt/a successful save or when a new
    report is opened; the error does not replace or remove the report's `warnings`;
  - if by the time the system dialog responds the report is already closed or replaced by another (the
    asynchronous case in egui), the file is still written to the chosen path from the `source()` captured at
    the moment of pressing; the success is shown in the status line, and an error is shown in the status line as an
    error status, without reopening the dialog.
- **No model changes:** after success and after an error the project's `dirty()` does not change, the Undo history
  gets no step, autosave does not fire, Recent is not extended, the plugin `files` permission is not
  requested.

### 4.4. Horizontal report scrolling

- **The scroll area** is the body of the report dialog (the warnings and the rendered Markdown or the monospace
  source). The bottom panel with the `Save`, `Copy`, `Close` buttons stays outside the scroll area and is always visible.
- **When the content fits in width**, the behaviour and look do not change: no horizontal scrollbar,
  no extra empty margin on the right, ordinary text wrapping (paragraphs, lists) and indents as now.
- **When the report becomes wider than the report window** (a wide Markdown table, a long code line, a long
  unbreakable link/word, a long line of a text report or of the source on a parse error):
  - the report body gets horizontal scrolling; it can be dragged with the mouse/bar and also
    scrolled with `Shift`+wheel or a horizontal trackpad gesture (standard platform behaviour);
  - scrolling to the right reaches the end of the widest line/table/code block — the content is not clipped
    and does not remain unreachable beyond the right edge;
  - vertical scrolling keeps working independently: an ordinary mouse wheel still scrolls
    up/down;
  - the content is not squeezed, scaled or forcibly wrapped to "fit" the window:
    the width is the natural content width, and only ordinary text is wrapped, which is also
    wrapped by the window width now;
  - wide tables and code blocks must not have two nested horizontal bars (inside the block and on
    the whole body): there is one scroll to the right — at the report body level, and the table/code block expand to
    natural width (or the nested bar is coordinated so that the right edge is reachable without a
    scroll "trap").
- **The horizontal scroll position:**
  - a new report (a different `serial`) opens at the left edge (and, as now, at the top);
  - actions in the same report (`Copy`, `Save`, opening/cancelling the system dialog, showing a save error)
    do not reset or change the horizontal scroll position of the body; a repaint after pressing a button
    must not jump left;
  - each report/dialog has its own scroll position (salt/id by `serial`), as the vertical one does now.
- **The rule is the same for egui and Rune** and applies both to `ReportFormat::Markdown` (rendered) and
  to `ReportFormat::Text` / unreadable Markdown (the source as lines).
- Scrolling is UI only: it does not change `source()`, does not affect `Copy`/`Save`, creates no Undo step and does
  not mark the project modified.

## 5. Acceptance criteria

| #   | Action                                                                   | Expectation                                                                                                 |
| --- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| 1   | Open a plugin Markdown report                                            | The bottom of the dialog has `Save`, `Copy`, `Close` buttons (left to right); `Copy` still copies the source and becomes `Copied` |
| 2   | Press `Save` on a report titled `01. Project report`                      | The system save dialog opened; the name `01. Project report.md` is suggested; the filter is Markdown (`.md`) |
| 3   | Choose `dir/report.md` and confirm                                       | The file is created; its bytes equal `report.source()` in UTF-8 (no BOM, no extra newline); the status shows `Written to …`; the report dialog is open |
| 4   | Choose `dir/report` without an extension                                  | The file `dir/report.md` is saved with the same content                                                     |
| 5   | Press Cancel in the system dialog                                         | No file is created, no error, the status has not changed, the report is open                                 |
| 6   | The title contains `/ \ : * ? " < > \|`, is empty or made only of them    | The suggested name contains no forbidden characters or paths; if the result is empty — `report.md`; the file is saved |
| 7   | A text report (`report` is a string or `format: "text"`)                  | `Save` is available; `<title>.txt` is suggested; the exact text is written to the file                     |
| 8   | A report longer than 256 KiB                                             | The file gets the source truncated to 256 KiB, identical to what `Copy` copies; the warning in the dialog remains |
| 9   | Markdown with an unclosed code block (parse error)                        | The dialog shows the source and a warning; `Save` writes the source to `.md`                                  |
| 10  | A write error (e.g. a path into a non-existent folder or a directory)     | The report dialog shows the error `Couldn't save the report: …`; the report is not closed; no crash; a retry works |
| 11  | Press `Save` a second time after a successful save                        | The system dialog opens again with the same suggested name; it can be saved to another path; the button label stays `Save` |
| 12  | Saving the report                                                        | The project is not modified (`dirty` not set), Undo has not changed, Recent/autosave are untouched, the plugin `files` permission was not requested |
| 13  | The same in Rune (`report::Report`, `open_report`)                        | The `discipline-foot-save` button opens the system save dialog with the same rules; the path, extension, content and errors match egui |
| 14  | A report with empty text                                                 | `Save` is available; an empty `.md`/`.txt` file is created                                                   |
| 15  | A Markdown report with a table wider than the report window              | The report body has horizontal scrolling; scrolling right shows all columns to the last one; the `Save`/`Copy`/`Close` buttons stay visible; vertical scrolling works |
| 16  | A Markdown report with a long code line or a long unbreakable word wider than the window | The line is not clipped: the body scrolls right to its end; there is no second nested horizontal bar |
| 17  | A report that fits in width (ordinary text/table/code)                    | No horizontal scrollbar and no empty margin on the right; the look and wrapping as before                  |
| 18  | A text report or Markdown with a parse error and a long line              | The source scrolls right just like the rendered Markdown; `Save`/`Copy` still write the full source           |
| 19  | Scroll the report right, press `Copy`/`Save`, open and cancel the system dialog | The horizontal scroll position is preserved; a new report opens at the left edge; the same in Rune     |

## 6. Implementation (guidance)

### 6.1. The shared file name

- Extract the title cleaning and the suggested name assembly into one function available to both frontends —
  e.g. in `crates/core/src/files.rs`: `pub fn report_name(title: &str, ext: &str) -> String`
  (sanitization per section 4.2, length cap, `report` fallback, `ext` with or without a dot — as agreed inside
  the module) plus `files::named` for the chosen path's extension. If the shared helper is not moved into
  the core, the same function and the same tests are mandatory in both frontends.
- `files::file_name` already replaces `/` and `\`; for a report that is not enough because of `:*?"<>|` and
  control characters, so separate cleaning is needed (or extending the rule for `report_name` specifically,
  without breaking existing `file_name` calls).

### 6.2. egui

- `crates/ui-egui/src/plugins.rs`:
  - add a field for the save error to `PluginReport` (e.g. `save_error: Option<String>`);
    in `plugin_report_window` show it in red (`pal().error`, `Label::selectable(true)`) next to
    the warnings.
  - in `plugin_report_window`, next to `copy`, introduce a `save` flag; in `footer` add the button
    `ui.button(t("Save"))` (in `right_to_left` after `copy`, so that it is visually to the left of `Copy`:
    the order of addition in `right_to_left` is `Close`, `Copy`, `Save`).
  - after drawing the `Modal`, if `save`: take `source`, format and `serial` of the report (before a mutable
    borrow of `self`), build `rfd::AsyncFileDialog::new().set_title(t("Save Report"))
    .add_filter(t("Markdown (*.md)"), &["md"])` (or `.txt` for `Text`) `.set_file_name(report_name(...))`
    and call `self.ask_file(ctx, dialog, true, move |app, path| { … })`.
  - in the closure: `let path = files::named(path, &[ext]);` then `std::fs::write(&path, source.as_bytes())`:
    - `Ok(())` → `app.status = Status { text: tf("Written to {}", &[&path.display().to_string()]),
      error: false, folders: Vec::new() }`; if the same report is open (`serial`), clear `save_error`;
    - `Err(e)` → if the same report is open, `save_error = Some(tf("Couldn't save the report: {}",
      &[&e.to_string()]))`; otherwise an error `Status` in the status line.
  - do not touch the existing `copy`/`copied`.
  - horizontal scrolling of the report body:
    - `popup::body_salted` (`crates/ui-egui/src/popup.rs`) currently uses `ScrollArea::vertical()`;
      for the report a body scrolling on both axes is needed (e.g. a separate `body_salted_xy` or
      a parameter): `ScrollArea::both().id_salt(salt).max_height(max_height)
      .min_scrolled_height(0.0).auto_shrink(...)` (choose `auto_shrink` so that with content wider than
      the area a horizontal bar appears and scrolling reaches the right edge, and with narrow content
      there is no extra empty space). Other dialogs on `body_salted` (e.g.
      `plugin_dialog_window`) keep vertical scrolling only.
    - `markdown.rs::show_table`/`show_code` currently wrap the table/code in their own
      `ScrollArea::horizontal()`. With horizontal scrolling of the whole report body, remove/disable
      the inner horizontal `ScrollArea` for the report (the table/code get natural width by
      content), so there are no two nested bars and the right edge is reached with one scroll.
      `markdown::show` is currently called only from `plugin_report_window`, so its behaviour
      can be changed for the report without affecting other screens.
    - for `ReportFormat::Text` and a report with a parse error, show the source lines so that a long
      line widens the content and is reachable by scrolling right (do not clip and do not force an
      unbreakable line to wrap), while keeping ordinary wrapping of ordinary lines.
    - the horizontal scroll position is tied to the report's salt/id (`report.serial`), like the vertical one:
      a new report opens on the left, `Copy`/`Save`/a save error do not reset the position.
- `crates/ui-egui/src/tests/plugins.rs`: tests via `dialog::BEGUN` (as in `tests/export.rs` and
  `tests/plugins.rs`): press the top `Save` button in the modal report, take `tx`, send a path
  (`Some(vec![path])`) or `None`, run `h.run()`, check the file/status/dialog/error. For a write
  error substitute a path into a non-existent folder or a temporary directory as the file path.
- horizontal scrolling tests in `tests/plugins.rs`: a report with a wide table/long code line
  scrolls right (check that the report body has horizontal scrolling enabled and/or
  the horizontal offset changes, while a narrow report has no horizontal bar/offset); `Copy`/`Save`
  do not reset the horizontal position.

### 6.3. Rune

- `crates/ui-rune/src/discipline.rs`:
  - extend `Foot.file` to an owning name (`Option<String>`) or add a way to set an owned
    name; update the existing places (`discipline/codecheck.rs`: `Some("building-code.xml".into())`,
    `discipline/quantities.rs`: `Some(self.page.file().to_string())`) and `ui/discipline.rs::foot`
    (`file_name: Some(name)` without extra conversion).
- `crates/ui-rune/src/discipline/report.rs`:
  - add `error: Option<String>` to `Report` (or use the error field returned by
    `Discipline::error()`); implement `fn error(&self) -> Option<&str>`.
  - `foot()`: the first button `Foot { action: "save", label: t("Save"), file: Some(suggested_name),
    filters: … }`; `filters` is `&[("Markdown", &["md"])]` for Markdown and `&[("Text", &["txt"])]` for
    Text; then `Copy`, then `Close` (left to right order `Save`, `Copy`, `Close`).
  - `fn saved(&mut self, action: &str, path: PathBuf, host: &mut dyn Host) -> Outcome`: for `action ==
    "save"` normalize the extension (`files::named`), run `std::fs::write`; on success
    `host.say(tf("Written to {}", &[&path.display().to_string()]))` and clear `error`; on error
    `self.error = Some(tf("Couldn't save the report: {}", &[&e.to_string()]))`; return `Outcome::Keep`
    (the dialog stays open). Do not change `press("copy")` and the `Copied` label.
  - update the doc comments of `report.rs` and `framing_report.rs` (they mention "with Copy" → "with Copy and
    Save").
- `ui/discipline.rs` already calls `route.saved(...)`; `app/discipline.rs::discipline_saved` already
  passes `host`; the route needs no change, except for `Foot.file` moving to `String`.
- horizontal scrolling of the report body:
  - `ui/discipline.rs::shown` (~333) currently uses `.scroll(ScrollSpec::default())`; for the report
    `.scroll_xy()` is needed (available in Rune: `El::scroll_xy`, see `rune/src/el/scroll.rs`). `shown` is shared by all
    discipline dialogs, so add a `Discipline` flag/method (e.g. `fn scroll_both(&self)
    -> bool` or an analogue) and enable `scroll_xy()` only for `report::Report`/the report dialog, without changing
    the scrolling of the other disciplines.
  - the report cell width is currently fixed at `WIDTH = 680` pt (`discipline/report.rs`), and `Cell::text(...)`
    wraps text by this width. For wide tables, long code lines and unbreakable strings the content must
    get natural/larger width (e.g. table column widths by content/sum of columns, code and long
    unbreakable lines not wrapped at 680 pt), so that `scroll_xy()` actually scrolls right instead of
    squeezing everything into the window; narrow reports must look as before.
  - the horizontal scroll offset is part of the scroll state/key of the report dialog body: a new report
    opens on the left, `Copy`/`Save`/a save error do not reset the position.
- Rune tests:
  - `crates/ui-rune/src/discipline/report/tests.rs`: check the presence and order of Save/Copy/Close in
    `foot()`, `file`/`filters` for Markdown and Text; `saved("save", path, &mut app)` with a temporary file
    (via `tempfile`/`std::env::temp_dir`, as in other tests) — content, auto-`.md`, an error
    (non-existent folder) in `error()` and the dialog stays `Open`; `Copy` is not broken.
  - a Rune UI test via `Runtime` (modelled on `ui/guard_tests.rs`/`ui/tests.rs`): open a report, press
    `discipline-foot-save`, check `rt.file_dialog()` (the `Save` kind, the suggested name and filter),
    answer `rt.resolve_file_dialog(Some(path))`, run a frame, check the file and the message
    `Written to …`; cancel (`None`) creates no file and does not change the status.
  - a horizontal scrolling test in Rune: a wide Markdown report (a table/long code line) gives
    `scroll_xy` on the report body and scrolls right, a narrow report does not; the other discipline dialogs
    keep vertical scrolling only; `Copy`/`Save` do not reset the horizontal position.
- New interface strings — via `t`/`tf`/`msg!` and `translations/ui/*.po` (`cargo i18n update`, then
  `cargo i18n check` in CI). `Save` and `Written to {}` already exist in the catalogs; the new ones are
  `Couldn't save the report: {}` and, if used in a filter label/title, `Markdown (*.md)`,
  `Text (*.txt)`, `Save Report`.

### 6.4. Documentation

- `docs/areas/plugins.md` (the report dialog section, ~677–697): add an item about the **Save** button: it writes
  the original report text (not the rendering) to the chosen `.md`/`.txt` file, suggests a name from the title,
  cancel does nothing, an error is shown in the dialog, success is `Written to …`. Note there as well that
  the report dialog body scrolls on both axes: if the report is wider than the window (a wide table, a long code
  line/unbreakable text), it can be scrolled right; a narrow report looks as before, the buttons are always
  visible.
- `docs/areas/rune-ui-dialogs.md` (the discipline dialogs/Foot section): note that `Foot.file`
  accepts an owned name, `report::Report` has Save along with Copy, and the report dialog body
  scrolls on both axes (`scroll_xy`), unlike the other discipline dialogs.
- When changing the public `Foot.file` API — fix the references in `crates/ui-rune/CLAUDE.md` / the area doc,
  if they describe the Foot fields.

## 7. Related tasks and materials

- `SPEC-078` / `docs/areas/plugins.md` — `markdown_reports`, the `report` format, the 256 KiB limit, the rules
  of Markdown parsing and the report dialog (Copy/Close).
- `ТЗ/ТЗ-018-markdown-отчёт.md` — the original Markdown representation of the plugin report.
- `ТЗ-090-кликабельные-пути-к-папкам-в-уведомлениях.md` — a precedent for carefully working with status
  text, selection and copying without changing Copy behaviour.
- `docs/areas/desktop.md`, `docs/areas/rune-ui-dialogs.md` — egui/Rune dialogs and system file dialogs.
