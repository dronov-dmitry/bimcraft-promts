# SPEC-090. Clickable folder paths in the status notification

- **Number:** SPEC-090
- **Date:** 2026-12-16
- **Status:** draft, implementation required
- **Base:** `BIMCraft-087` (working tree after SPEC-087; current `main`); project format, core and commands are unchanged
- **Source:** user feedback of 2026-12-16 on PDF export: “during PDF export a notification popup appeared: `Exported Sample House.pdf to /home/kat.` : can the folder path be a link, and if I click it the folder opens? Can a separate spec be written for this so that all folder paths that appear in the popup notification are clickable links and open folders when clicked?”
- **Related:** `crates/ui-egui/src/lib.rs` (`Status`, `BimApp::warning`), `crates/ui-egui/src/export/worker.rs`, `crates/ui-egui/src/pyaddins.rs`, `crates/ui-egui/src/shortcuts.rs::open_path`, `crates/pyaddins/src/folder.rs::show`, `crates/ui-egui/src/tests/clipboard.rs`, `crates/ui-egui/src/tests/export.rs`, `docs/areas/export.md`, `docs/areas/pyaddins.md`
- **Task type:** UI `Status` state, popup rendering and hit-testing, one shared system file-manager opener, and a few notification producers; no `.bimc`, `FORMAT` or core changes.

> **In brief.** Make folder paths in the status popup clickable links:
>
> 1. `Status` (`crates/ui-egui/src/lib.rs`) gains `folders: Vec<PathBuf>` — folders whose displayed paths occur in the notification text. Existing `Status { text, error }` literals mechanically get an empty list (`folders: Vec::new()` / `..Default::default()`); texts and behaviour do not change.
> 2. `BimApp::warning` draws the notification text as one selectable `LayoutJob`: occurrences of each folder's displayed path are styled as a link (`pal().accent_ink` + underline); hover shows a pointing-hand cursor; a plain click opens the folder; dragging still selects text; the Copy button and Ctrl+C copy plain text without markup; the label's accessible name stays the full message text.
> 3. Opening a folder uses a shared UI helper `open_folder(&Path) -> Result<(), String>`: in non-test builds it reuses the existing `bimcraft_pyaddins::folder::show` (checks `is_dir`; Windows `explorer`, macOS `open`, Linux `gio open`/`xdg-open`; no shell, detached stdio and a waiter thread); in tests it only records the call in a thread-local and spawns no process. Failure becomes an error status `Could not open the folder: {e}`.
> 4. Folder links are attached wherever the UI knows the folder: export/publishing (`Exported … to {folder}.`, `Export cancelled: … written to {folder} before it stopped.`, `Couldn't export: {e}` when the error names `job.folder`) and PyAddins scripts folder (`Scripts are now kept in {dir}`, and an Open Folder error naming the folder). File-path notifications (`.pat`, `.bimstd`, `.csv/.xlsx`, publisher XML, script files) are not links — they are not folders.
> 5. Tests for link spans, clicking/not clicking a link, selection and Copy, missing folders, export and print; documentation and translation catalogs updated. Tests are not run by the implementer without the user's direct request (CI runs them).

## 0. General rules of work

1. Communication language is Russian; code, comments, function/struct names and diagnostics are English; UI strings go through `t`/`tf`/`msg!`/`ui_msg!`; translations — via `translations/`.
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** in this task without the user's direct request (`~/.config/opencode/rust-rules.md`). Allowed checks: `cargo fmt --check`, `cargo check`, `cargo clippy` (without `--all-targets`), `cargo i18n check`. CI runs the tests.
3. No new dependencies; no `unsafe`; the core (`crates/core`) and `.bimc` format do not change.
4. Repository documentation (`docs/`, `README.md`) is English; this SPEC is a personal document.
5. Atomic commits, each leaving the workspace buildable:
   - UI model and popup: `Status.folders`, mechanical literal update, `platform.rs`, `status.rs`, `warning()`;
   - notification producers: `export/worker.rs`, `pyaddins.rs`;
   - documentation/translations if split out.

## 1. Actual state on `BIMCraft-087`

### 1.1. What exists today

| Layer | Where | Current state |
|---|---|---|
| Status model | `crates/ui-egui/src/lib.rs:~407` | `#[derive(Clone, Debug, Default)] pub struct Status { pub text: String, pub error: bool }`. No links/paths in the type. |
| Popup notification | `crates/ui-egui/src/lib.rs::warning` (`~8384-8427`), called every frame in `show` (`~2922`, `~3024`) | `Area` id `warning`, `Order::Middle`, `Frame::popup`, bottom-right of the view area (accounting for `bar_cover` and `views_rect` in Split/Tile). Inside: `Note`/`Error` title, `Copy` icon button (copies `self.status.text` whole), `Dismiss` (resets to `Status::default()`), `ui.set_max_width(380.0)`, then `ui.add(egui::Label::new(RichText::new(&self.status.text)).selectable(true))`. The path is plain text. |
| Export notification | `crates/ui-egui/src/export/worker.rs`: `spawn_export`, `poll_export` (`~186-218`), `said` (`~239-254`) | `said` formats `Exported {files} to {folder}.` or `Export cancelled: {files} written to {folder} before it stopped.`; `folder` is `job.folder`. For `export_to` (`export/mod.rs:~444-462`) it is `path.parent()` (the folder of the chosen file); for `Work::Publish { set, root }` (`publisher.rs:~268`) it is the publishing root folder. For print (`print`, `export/mod.rs:~465-485`) `job.folder` is a temp `bimcraft-print-…` folder removed after the spooler takes the PDF, and `poll_export` replaces the text with `Sent to {printer}.\n…`. Errors: `Couldn't export: {e}` (thread and spawn), `Couldn't print: {why}`. |
| PyAddins notification | `crates/ui-egui/src/pyaddins.rs:~826-858` | `set_scripts_folder` sets `Status { text: tf("Scripts are now kept in {}", &[&shown]), error: false }` with `shown = store.scripts_dir().display().to_string()`. `open_scripts_folder` sets `Status { text: e, error: true }` on `folder::show` failure; when `dir.is_dir() == false` the error contains `"{dir} is not a folder"`. |
| Opening a path | `crates/ui-egui/src/shortcuts.rs:2204` `fn open_path`, `crates/pyaddins/src/folder.rs::show` | `open_path` (private, `shortcuts.rs`) opens a file/path with the system default app: Windows `cmd /C start "" <path>`, macOS `open`, Linux `xdg-open`/`gio open`; used for the saved shortcuts file link. `bimcraft_pyaddins::folder::show(dir)` publicly opens a folder in the system file manager: rejects non-directories, Windows `explorer`, macOS `open`, Linux `gio open`/`xdg-open`, `Stdio::null`, reaps the child in a waiter thread; used by PyAddins “Open Folder”. There is no shared UI helper or test hook. |
| Other path notifications | `publisher.rs:530`, `fillpatterns.rs:923`, `standards.rs:1174`, `steel.rs:513`, `script.rs`, `asset_manager.rs` | Show **file** paths: publishing sets XML, `.pat`, `.bimstd`, `.csv`/`.xlsx`, script saved/opened/created files. None shows a folder path. `asset_manager.rs` shows no path. Settings/template/autosave write errors may contain a file path (not a folder). |
| `Status` literals | `crates/ui-egui/src/**/*.rs` | About 459 non-test `Status { … }` literals in `ui-egui` (plus test literals); adding a field requires mechanically adding an empty `folders`. |
| Tests | `crates/ui-egui/src/tests/clipboard.rs`, `tests/dock.rs`, `tests/canvas_overlaps.rs`, `tests.rs`, `tests/export.rs` | `clipboard.rs` finds the label by the whole message and checks selection/Ctrl+C/Copy; `dock.rs` checks the `warning` layer above split windows and its corner; `canvas_overlaps.rs` and `tests.rs` read `get_by_label(&status.text)`; `export.rs` checks export/cancel status text. |
| Documentation | `docs/areas/export.md:~179-183`, `docs/areas/pyaddins.md:~74-99` | Export: “`poll_export` puts what was written, what wasn't and why, and whether it was cancelled in the status box”; PyAddins describes Open Folder and statuses. Nothing about clickable paths. |

### 1.2. What is missing

1. `Status` carries no information about which folders the message names; the popup cannot tell a folder path from the rest of the text.
2. `warning` draws only `RichText`; no links, hover or click handling.
3. There is no shared, testable UI folder opener; `shortcuts.rs::open_path` is private and file-oriented.
4. Export/publish, export-cancel and scripts-folder notifications do not attach the folder as a link.

## 2. Goals

1. **Model (`Status`).**
   - `Status` gains `pub folders: Vec<PathBuf>` — folders whose displayed paths must be links in `text` (the folder need not exist when the status is created; see §4.5).
   - Add an `impl Status` method `with_folder(mut self, folder: impl Into<PathBuf>) -> Self` (or equivalent): adds the folder only if `folder.display().to_string()` is non-empty and actually occurs in `self.text`, without duplicates. The field remains directly fillable for tests.
   - All existing `Status { text, error }` literals in `crates/ui-egui/src` (including tests) get `folders: Vec::new()` or `..Default::default()` mechanically; `Status::default()`/statuses without links behave as before; texts and `error` are unchanged.
   - `Status` stays `Clone, Debug, Default`; moving the status on project replacement (`fresh.status = std::mem::take(&mut self.status)` etc.) moves `folders` with it without extra copying.
2. **Popup (`BimApp::warning`).**
   - For the current `status.text` and `status.folders`, compute byte ranges of occurrences of each folder's displayed path (UTF-8 ranges, non-overlapping, sorted; see §4.2). An occurrence is a link only when it is a standalone path, not a substring/prefix/suffix of a longer path (e.g. `/tmp/a` must not be highlighted inside `/tmp/a/plan.pdf` or `/tmp/ab`).
   - Draw the text as one `egui::Label` on a `LayoutJob` (wraps to the popup width, keeps newlines): plain sections use the normal text colour/body font; link sections use `pal().accent_ink` and underline `Stroke::new(1.0, pal().accent_ink)` (palette colours, all themes).
   - Hovering a link (when not dragging) sets `CursorIcon::PointingHand`. A plain click (press and release without dragging) on a link opens the folder through `platform::open_folder`; a successful click changes neither `status` nor closes the popup nor changes selection/model/tool.
   - If `open_folder` returns an error — replace the status with an error: `Status { text: tf("Could not open the folder: {}", &[&e]), error: true, folders: Vec::new() }` (or equivalent; new translation string). The old link disappears with the old message.
   - Keep existing behaviour: `Copy` copies `status.text` whole without markup; `Dismiss` clears the status; mouse text selection and Ctrl+C/Ctrl+X copy plain text (as in `tests/clipboard.rs`); dragging over a link selects text and does **not** open the folder; the label's accessible name/`WidgetInfo` remains the full `status.text` (so `get_by_label(&status.text)` and `query_by_label` tests keep working); the popup stays above split windows in the same place.
   - Support several folders in one message (each opens its own), repeated occurrences (all clickable), paths with spaces and Unicode, a long path wrapped to the next line and multiline messages with `\n` (export failures); clicking any glyph of a range opens the folder.
3. **Opening a folder (`platform::open_folder`).**
   - Add a small module `crates/ui-egui/src/platform.rs` (or similar) with `pub(crate) fn open_folder(path: &Path) -> Result<(), String>`.
   - In non-test builds (`#[cfg(not(test))]`) call the existing `bimcraft_pyaddins::folder::show(path)` — do not duplicate platform commands; behaviour: non-folder → `"{path} is not a folder"`, Windows `explorer <dir>`, macOS `open <dir>`, Linux `gio open <dir>` then `xdg-open <dir>`, `Stdio::null`, child reaped on a background thread; the path is passed as a `Command::arg`, never through a shell or string interpolation, so spaces and Unicode are safe.
   - In test builds (`#[cfg(test)]`) spawn nothing: check `path.is_dir()` (same error if not a folder) and record `path.to_path_buf()` in a thread-local `OPENED_FOLDERS: RefCell<Vec<PathBuf>>`; provide test helpers `opened_folders()`/`clear_opened_folders()` (or `take_opened_folders()`) like `dialog::BEGUN`.
   - Switch `pyaddins.rs::open_scripts_folder` to `platform::open_folder(&dir)`, keeping its status-error behaviour; keep `shortcuts.rs::open_path` for files as it is (its job is opening the saved file with the system app).
4. **Notification producers.**
   - `export/worker.rs::said` returns a `Status` whose `folders` contains `folder` (for `Exported … to {folder}.` and `Export cancelled: … written to {folder} before it stopped.`).
   - `export/worker.rs::poll_export`:
     - `Ok((report, None))` — status from `said` with the `job.folder` link;
     - `Ok((report, Some(Ok(printer))))` — after replacing the text with `Sent to {printer}.\n…`, clear `folders` so the removed print temp folder is not a link;
     - `Ok((_, Some(Err(why))))` — `Couldn't print: {why}`, no link to the temp folder;
     - `Err(e)` — `Couldn't export: {e}`: add `job.folder` via `with_folder`, linking it if its displayed path occurs in the error text (folder creation/write failure); `spawn_export` thread-spawn failure — no link (no folder in the text).
   - `Work::Publish { set, root }` goes through the same `poll_export`/`said`, so completed/cancelled publish-to-root notifications get the `root` link automatically; `publisher.rs` needs no change beyond the already-passed `root`.
   - `pyaddins.rs::set_scripts_folder` — add `store.scripts_dir()` to `folders` for `Scripts are now kept in {shown}`; `open_scripts_folder` on error adds `dir` via `with_folder` (the link appears only if the path is in the error text).
   - Do not add links to file paths (`.pat`, `.bimstd`, `.csv`/`.xlsx`, XML, `.py`, projects, etc.) and do not change their texts.
5. **Tests, translations, documentation.**
   - Unit tests for link-span search and `with_folder`/folder clearing; UI tests for click/hover/selection/Copy/Ctrl+C, missing-folder error, export/cancel/print, PyAddins message; the `platform::open_folder` test hook spawns no processes.
   - New strings go through `t`/`tf`/`msg!`; update catalogs (`cargo i18n update`/the project's accepted equivalent, without violating the user's `cargo build`/`cargo run` rules).
   - Update `docs/areas/export.md` (the export folder path in the status box is a link that opens the folder in the file manager) and `docs/areas/pyaddins.md` (scripts-folder change message and Open Folder), plus the general status-box docs if any.

## 3. Non-goals

- Do not make **file** paths clickable and do not open the containing folder on a file path click (export PDF/PNG/SVG/DXF/IFC, `.pat`, `.bimstd`, `.csv`/`.xlsx`, publisher XML, script files, saved project/family). That is a separate task if wanted.
- Do not change texts, grammar, `Note`/`Error` titles, popup position, `Copy`/`Dismiss` buttons, the status bar (bottom prompt line), errors inside dialogs, the start-page note (`start.rs`), plugin reports or other places that show `status.text` as plain text.
- Do not add a heuristic parser for arbitrary paths in free-form core/plugin/settings errors: a link is shown only where the UI explicitly passes the folder in `Status.folders` (including the known `job.folder` for export errors). Extracting paths from arbitrary strings and checking their existence is not required.
- Do not change file opening in `shortcuts.rs::open_path`, system dialogs, settings, panels, core commands, the project format or BCF.
- Do not add dependencies, `unsafe`, external browsers or `ctx.open_url` for local files (a browser displays local paths poorly), nor shell commands with path interpolation.
- Do not require keyboard link navigation/AccessKit `Link` role in this task; mouse links with visual styling and pointer cursor are enough (a future improvement). Above all, keep existing accessible-label tests passing.

## 4. Key decisions

### 4.1. `Status` model

```rust
// crates/ui-egui/src/lib.rs
#[derive(Clone, Debug, Default)]
pub struct Status {
    pub text: String,
    pub error: bool,
    /// Folder paths named in `text`: each occurrence is a link that opens the folder in the system file manager.
    pub folders: Vec<PathBuf>,
}

impl Status {
    /// Adds `folder` when its displayed path occurs in the message (one link per folder; text is unchanged).
    pub(crate) fn with_folder(mut self, folder: impl Into<PathBuf>) -> Self {
        let folder = folder.into();
        let shown = folder.display().to_string();
        if !shown.is_empty() && self.text.contains(&shown) && !self.folders.iter().any(|f| f == &folder) {
            self.folders.push(folder);
        }
        self
    }
}
```

- Import `PathBuf` in `lib.rs` if not already imported.
- Update all existing `Status { text, error }` literals mechanically: `Status { text: …, error: …, folders: Vec::new() }` or `Status { text: …, error: …, ..Default::default() }`. This covers `crates/ui-egui/src` including test modules (about 459 non-test sites + tests; `rg "Status \{" crates/ui-egui/src`), with no logic changes.
- `with_folder` filters by `text.contains(&shown)`: a path accidentally attached but absent from the message does not enter the model; `folders` stays a simple `Vec<PathBuf>` and does not hold ranges that could go stale when `text` is later replaced (e.g. by `Sent to …`).

### 4.2. Link spans, rendering and clicking

Recommend a new module `crates/ui-egui/src/status.rs` declared in `lib.rs` for pure logic:

```rust
pub(crate) fn link_spans(text: &str, folders: &[PathBuf]) -> Vec<(std::ops::Range<usize>, PathBuf)>
```

`link_spans` algorithm:

1. For each folder: `needle = folder.display().to_string()`; skip empty. Find all occurrences of `needle` in `text` (UTF-8 bytes, `match_indices`; repeated occurrences are links too).
2. Check path boundaries so a prefix/part of another path is not highlighted:
   - the character before the start (if any) must not be a path char: not `/`, `\`, alphanumeric, `_`, `-`;
   - the character after the end (if any) must not be `/`, `\`, alphanumeric, `_`, `-`. Sentence punctuation `.`, `,`, `)`, `]`, quotes, whitespace and newline are allowed after a path (messages like `… to /home/kat.` and `… to /home/kat (PDF)`); `/tmp/a` inside `/tmp/a/plan.pdf` and `/tmp/ab` yield no link;
   - Windows paths like `C:\Users\…` start with a drive letter — only the character *before* the start is checked (space/quote/start), not path content.
3. Collect `(range, folder)`, sort by `range.start`, then by descending length (the longer path wins at the same start), drop overlapping ranges (keep the first/longer). Current messages have one occurrence, but the rule must be deterministic for multiple folders and repetitions.

Rendering in `warning`:

```rust
// inside Frame::popup, replacing ui.add(Label::new(RichText::new(&self.status.text)).selectable(true))
let spans = crate::status::link_spans(&self.status.text, &self.status.folders);
let font = egui::TextStyle::Body.resolve(ui.style());
let plain = egui::text::TextFormat {
    font_id: font,
    color: ui.visuals().text_color(),
    ..Default::default()
};
let link = egui::text::TextFormat {
    color: pal().accent_ink,
    underline: egui::Stroke::new(1.0, pal().accent_ink),
    ..plain.clone()
};
let mut job = egui::text::LayoutJob::default();
let mut at = 0;
for (range, _) in &spans {
    if range.start > at { job.append(&self.status.text[at..range.start], 0.0, plain.clone()); }
    job.append(&self.status.text[range.clone()], 0.0, link.clone());
    at = range.end;
}
job.append(&self.status.text[at..], 0.0, plain);
job.wrap.max_width = ui.available_width();
job.halign = egui::Align::LEFT;
let galley = ui.fonts_mut(|fonts| fonts.layout_job(job));
let response = ui.add(egui::Label::new(galley.clone()).selectable(true));
```

- Pre-layout (`fonts.layout_job`) is needed so that:
  - `Label` with `WidgetText::Galley` does not re-layout and `response.rect.min` is the galley origin (with `halign = Align::LEFT`);
  - the `galley` is available for pointer hit-testing. `job.wrap.max_width = ui.available_width()` keeps the current popup width (`ui.set_max_width(380.0)`) and wrapping, including multiline messages (`\n`).
- `LayoutJob` sections do not change `galley.text()`: the label's accessible name (`WidgetInfo::labeled(Role::Label, …, galley.text())`) stays equal to `self.status.text`, so `get_by_label(&message)` and existing tests keep working.
- Hit-testing: from the pointer position (in galley coordinates: `pos - response.rect.min`) find the character/glyph under the pointer via the galley rows/glyphs or `galley.cursor_from_pos` with correct handling of the last-character edge; convert the character index to a byte index in `status.text`; check that the byte index lies in one of the `spans` (including both edges of a long path and a wrapped line). Any part of the path is a link; punctuation/other text is not.
- Hover: when over a link and not dragging a selection — `ui.ctx().set_cursor_icon(egui::CursorIcon::PointingHand)` (after `ui.add`, overriding the selectable label's I-beam; skip while `response.dragged()`).
- Click: `if response.clicked()` (egui reports a press+release without drag as a click; drag text selection is not a click) and a link `path` is hit at `response.interact_pointer_pos()`: call `platform::open_folder(&path)`. On success do nothing (the popup stays). On error: `self.status = Status { text: tf("Could not open the folder: {}", &[&e]), error: true, folders: Vec::new() };` (string via `tf`/`msg!`, catalogs updated).
- Title, `Copy`/`Dismiss` buttons, `ctx.copy_text(self.status.text.clone())`, width, position and the `warning` layer are unchanged. Selection/Ctrl+C/Ctrl+X use the existing `Label::selectable(true)` mechanism over the same `galley`; the clipboard gets plain text without markup.

### 4.3. Opening a folder

`crates/ui-egui/src/platform.rs`:

```rust
use std::path::{Path, PathBuf};

/// Opens `path` (a folder) in the system's file manager.
pub(crate) fn open_folder(path: &Path) -> Result<(), String> {
    #[cfg(test)]
    {
        if !path.is_dir() {
            return Err(format!("{} is not a folder", path.display()));
        }
        OPENED.with(|o| o.borrow_mut().push(path.to_path_buf()));
        Ok(())
    }
    #[cfg(not(test))]
    {
        bimcraft_pyaddins::folder::show(path)
    }
}

#[cfg(test)]
thread_local! {
    pub(crate) static OPENED: std::cell::RefCell<Vec<PathBuf>> =
        const { std::cell::RefCell::new(Vec::new()) };
}
```

- Tests (`#[cfg(test)]` inside `ui-egui` itself, not inside the `bimcraft-pyaddins` dependency where `cfg(test)` is not active when built as a dependency) spawn no process; keep `OPENED` accessors (`opened_folders()`, `clear_opened_folders()`) under `#[cfg(test)]`.
- In `pyaddins.rs::open_scripts_folder` replace `bimcraft_pyaddins::folder::show(&dir)` with `crate::platform::open_folder(&dir)`; keep the error status (`Status { text: e, error: true, folders: Vec::new() }.with_folder(dir.clone())` — a link appears only if `e` contains `dir`).
- `bimcraft_pyaddins::folder::show` already checks `is_dir`, uses `explorer`/`open`/`gio open`→`xdg-open`, `Stdio::null` and a waiter thread; reusing it avoids duplicate platform code and keeps PyAddins behaviour.
- Do not change `shortcuts.rs::open_path` (it opens arbitrary files with the system app for the saved-shortcuts-file link).

### 4.4. Where `folders` is attached

| File / function | Message | Folder source | Change |
|---|---|---|---|
| `export/worker.rs::said(report, folder)` | `Exported {files} to {folder}.` / `Export cancelled: {files} written to {folder} before it stopped.` | `folder: &Path` = `job.folder` (chosen file's parent in `export_to`, `root` in `Work::Publish`) | Return `Status { text, error, folders: Vec::new() }.with_folder(folder)`; the path is already in `text` (`folder.display().to_string()`). |
| `export/worker.rs::poll_export` `Ok((report, Some(Ok(printer))))` | `Sent to {printer}.\n{failed lines}` | print temp folder removed | After replacing `status.text`, call `status.folders.clear()` (or build a new `Status` with empty `folders`); no link to the removed folder. |
| `export/worker.rs::poll_export` `Err(e)` | `Couldn't export: {e}` | `job.folder` (folder creation/write errors may name it) | `Status { text: tf("Couldn't export: {}", &[&e]), error: true, folders: Vec::new() }.with_folder(job.folder.clone())`; `with_folder` filters it out if absent from the text. For print the folder is temporary and usually absent. |
| `export/worker.rs::spawn_export` spawn failure | `Couldn't export: {e}` | no folder in the text | Leave `folders: Vec::new()`. |
| `export/worker.rs::poll_export` `Ok((_, Some(Err(why))))` | `Couldn't print: {why}` | print temp folder removed | `folders: Vec::new()`. |
| `pyaddins.rs::set_scripts_folder` | `Scripts are now kept in {shown}` | `store.scripts_dir()` | `Status { text: tf("Scripts are now kept in {}", &[&shown]), error: false, folders: Vec::new() }.with_folder(store.scripts_dir())`. |
| `pyaddins.rs::open_scripts_folder` error | `e` from `platform::open_folder` (`"{dir} is not a folder"` or launch error) | `dir` | `Status { text: e, error: true, folders: Vec::new() }.with_folder(dir.clone())`; no link if the path is absent from the text. |

- `Work::Publish { set, root }` already goes through `poll_export`/`said`, so a completed/cancelled publish into a root folder gets the link without changes in `publisher.rs`.
- File notifications (`Publishing sets saved to {file}.xml`, `Fill patterns exported to {file}.pat`, `Exported standard to {file}.bimstd`, `Written to {file}.csv/.xlsx`, `script.rs` saved/opened/created, `asset_manager`, etc.) get no `folders` and stay as they are.

### 4.5. Edge cases and errors

- **Folder deleted/missing at click time:** the link remains (the message is history); clicking calls `platform::open_folder`, gets an error (`"{path} is not a folder"` or launch error), and turns the popup into `Could not open the folder: {e}` with empty `folders`.
- **Path not found in the text:** `with_folder` does not add it; even if `folders` is filled manually, `link_spans` returns an empty list — the text draws plain, with no links.
- **Multiple folders/repetitions:** every folder and every path occurrence is clickable and opens its own folder; overlapping/nested strings are resolved by the longer path and boundaries (see §4.2).
- **Paths with spaces, Unicode, `{`/`}`:** the displayed string is matched literally; the original `PathBuf` is passed to the system; no shell, no quoting needed. For non-UTF-8 paths `display()` may be lossy, but the link opens the original `PathBuf`.
- **Wrapping/multiline:** a long path may wrap to the next line or be in an error-list line (`\n`); the byte range in the text is one range, and galley glyph hit-testing must work on both lines.
- **Selection vs click:** dragging text (including starting/ending on a link) does not open the folder; a plain click on a link opens it. The Copy button copies `status.text` whole, not the selection; Ctrl+C with a selection copies the selected text as before.
- **Test build:** `platform::open_folder` spawns no processes; tests check the recorded path and the error for a missing folder.
- **Project/status replacement:** in `reopened`/carrying `BimApp`, `status` is moved via `mem::take` together with `folders`; setting a new status leaves no old links because `folders` is part of the new value; when only `status.text` is replaced (print branch), `folders` is explicitly cleared.
- **Security:** only local folders supplied by the UI/dialogs are opened; no commands from the project, no `sh -c`/`cmd /C` string concatenation (platform commands receive the path as a separate `arg`).

## 5. Implementation stages

### 5.1. Stage A. `Status` model and literals

- Add `folders: Vec<PathBuf>` and `with_folder` to `Status` (`lib.rs`), import `PathBuf`.
- Mechanically update every `Status { … }` literal in `crates/ui-egui/src` (`folders: Vec::new()`/`..Default::default()`), including tests; verify `cargo check --workspace`.
- No message texts/`status.error` checks change.

### 5.2. Stage B. Folder opener and popup

- Add `crates/ui-egui/src/platform.rs` (`open_folder`, test thread-local + helpers), declare the module in `lib.rs`.
- Add `crates/ui-egui/src/status.rs` (`link_spans` + any pure pointer/hit helper) and declare it.
- Rewrite the text drawing in `warning()`: `LayoutJob`, link sections, pre-laid-out `Galley`, `Label::selectable(true)`, hover cursor, click → `open_folder`, error → new error status; keep Copy/Dismiss/selection/accessible name.
- Keep the title, positioning, layer and width unchanged.

### 5.3. Stage C. Notification producers, translations, documentation

- `export/worker.rs` (`said`, `poll_export`) — set/clear `folders` per §4.4.
- `pyaddins.rs` (`set_scripts_folder`, `open_scripts_folder`) — scripts folder link and switch to `platform::open_folder`.
- New strings via `tf`/`msg!` (`Could not open the folder: {}`), update `translations/**/*.pot`/catalogs by the project's accepted method (without `cargo build`/`cargo run` in violation of the user's rules; use the existing tool/CI as the task does).
- Update `docs/areas/export.md` and `docs/areas/pyaddins.md` (and general status-box docs if any).

## 6. Data model, files, change map

### 6.1. Data model

- `Status` (`crates/ui-egui/src/lib.rs`): `text: String`, `error: bool`, `folders: Vec<PathBuf>`. `Status` is not serialized and never goes to `.bimc`/settings; the project format is unchanged.
- `Status::default()` — empty text, `error: false`, `folders: []`.
- `with_folder` — no side effects, idempotent for the same `PathBuf`, does not change `text`/`error`.

### 6.2. Change map

| File | Change |
|---|---|
| `crates/ui-egui/src/lib.rs` | `Status.folders`, `impl Status::with_folder`, `mod platform; mod status;`, new text rendering/hit-testing in `warning()`, `Status` literal updates in this file. |
| `crates/ui-egui/src/status.rs` (new) | `link_spans(text, folders)` with path boundaries and range sort/dedup; optionally a pure `link_at(galley, pos, spans, text)` helper; unit tests. |
| `crates/ui-egui/src/platform.rs` (new) | `open_folder(path)`, test thread-local `OPENED`/`opened_folders`/`clear_opened_folders`; non-test delegates to `bimcraft_pyaddins::folder::show`. |
| `crates/ui-egui/src/export/worker.rs` | `said` returns `folders` with `folder`; `poll_export`: clear `folders` in the print branch, `with_folder(job.folder)` in `Err(e)`, empty `folders` in `Couldn't print`. |
| `crates/ui-egui/src/pyaddins.rs` | `set_scripts_folder`: `with_folder(store.scripts_dir())`; `open_scripts_folder`: `platform::open_folder(&dir)` and `.with_folder(dir.clone())` on error. |
| `crates/ui-egui/src/**/*.rs` (many files) | Mechanical `folders: Vec::new()`/`..Default::default()` in all other `Status { … }`; no logic changes. |
| `crates/ui-egui/src/tests.rs`, `tests/status_links.rs` (new) / `tests/export.rs` / `tests/clipboard.rs` | Register the new test module; tests for links, click/hover/selection/Copy, missing folder, export/cancel/print, PyAddins. |
| `crates/ui-egui/src/shortcuts.rs` | Unchanged (unless a shared file-opener module is extracted — not required). |
| `docs/areas/export.md`, `docs/areas/pyaddins.md` | Describe clickable folder paths in the status box and shared behaviour. |
| `translations/**` | New string `Could not open the folder: {}` (only needed keys), update POT/catalog references. |

## 7. Behavior (acceptance cases)

1. **PDF export notification:** after a successful export to `/home/kat`, the popup shows `Exported Sample House.pdf to /home/kat.`; `/home/kat` is styled as a link (accent_ink + underline), the cursor over it is a hand; clicking opens `/home/kat` in the system file manager; the popup stays with the same text; selection/model/tool do not change.
2. **Click outside a link:** clicking `Exported`, the file name or the period opens nothing; text selection works as before.
3. **Drag selection:** dragging across the link selects text; no folder opens; Ctrl+C copies the selection (or the Copy button copies the whole message) without markup.
4. **Cancelled export:** `Export cancelled: N files written to {folder} before it stopped.` — the folder path is a link too.
5. **Publishing to a root folder:** `Exported … to {root}.` (via `Work::Publish`) — `root` is a link; cancellation too.
6. **Export failure with a folder path:** `Couldn't export: /path/to/folder: Permission denied` — `/path/to/folder` is a link if `job.folder` matches the text; an error without a path has no links.
7. **Print:** after printing, `Sent to {printer}.` (plus any error lines) has no clickable link to the removed temp folder; `status.folders` is empty.
8. **PyAddins:** after changing the folder, `Scripts are now kept in /path` — the path is a link that opens the scripts folder; an Open Folder error containing `"{dir} is not a folder"` shows `{dir}` as a link (clicking retries and shows `Could not open the folder: …`).
9. **Missing/deleted folder:** clicking a link to a missing folder switches the popup to error mode with `Could not open the folder: …` and no links; no panic/hang.
10. **Neighbour paths:** a message with a file path (e.g. `Fill patterns exported to /tmp/a.pat`, `Publishing sets saved to /tmp/sets.xml`) gets no links; if a message contains both a folder `/tmp` and a file `/tmp/plan.pdf`, the `/tmp` substring inside `/tmp/plan.pdf` is not a link (path boundaries).
11. **Paths with spaces/Unicode:** `/home/kat/My Exports/Проект` displays and opens correctly; if wrapped onto two lines, clicking any part opens the folder.
12. **Several folders/occurrences:** two different folders in one message each open their own; a repeated path has all occurrences clickable.
13. **Project/status replacement:** a new status without folders shows no old links; on `reopened`/carrying `BimApp`, the current status's links move with `Status`.

## 8. Examples (reference for tests)

```text
text:    "Exported Sample House.pdf to /home/kat."
folders: ["/home/kat"]
spans:   [(29..38, "/home/kat")]          // path after "to "; trailing period is outside the link

text:    "Scripts are now kept in /home/kat/pyaddins/scripts"
folders: ["/home/kat/pyaddins/scripts"]
spans:   [(24..50, "/home/kat/pyaddins/scripts")]

text:    "Export cancelled: 2 files written to /tmp/out before it stopped."
folders: ["/tmp/out"]
spans:   [(37..45, "/tmp/out")]

text:    "Couldn't export: /tmp/out: Permission denied"
folders: ["/tmp/out"]
spans:   [(17..25, "/tmp/out")]

text:    "Exported 1 file to /tmp/a."
folders: ["/tmp/a"]
// "/tmp/a" inside "/tmp/ab" or "/tmp/a/plan.pdf" is not a link (path boundary)
```

## 9. Test plan

### 9.1. Core

No core changes; no new core tests needed. Existing format/core checks must remain green.

### 9.2. UI egui (`cargo test -p bimcraft-ui-egui` — run by CI/user)

- **Unit tests (`status.rs`):**
  - `link_spans` finds a path at the start/middle/end of text, before punctuation `.`/`,`/`)`, with spaces and Unicode;
  - does not find a substring of a longer path (`/tmp/a` in `/tmp/a/plan.pdf`, `/tmp/ab`), empty folder list, or a path absent from the text;
  - repeated occurrences and several folders give sorted non-overlapping ranges; nested/overlapping ones resolve deterministically;
  - `Status::with_folder` adds only a present path, without duplicates; `Status::default()` has no links.
- **Popup tests (new `crates/ui-egui/src/tests/status_links.rs`, registered in `tests.rs`; or in `tests/clipboard.rs`/`tests/export.rs`):**
  - A `Status` with text containing a temp folder path and `folders: vec![dir]`: after `h.run()`, clicking a coordinate of the link records exactly `dir` in `platform::OPENED`; status/selection/model unchanged; clicking off the link/on the file name records nothing; the test clears `OPENED` first (thread-local).
  - Hovering the link sets `PointingHand` (`output().platform_output.cursor_icon`, as in other tests); hovering plain text does not/uses text cursor.
  - Drag-selection across the link does not open the folder; Ctrl+C copies the selection; the Copy button copies `status.text` whole with the plain path (no markup); existing `tests/clipboard.rs` passes because the accessible label remains `status.text`.
  - Clicking a link to a missing folder: `platform::open_folder` records nothing, returns an error; `status.error == true`, `status.text` starts with `Could not open the folder:`, `status.folders` is empty, a second click opens nothing.
  - A multiline status and a path wrapped onto the next line: clicking the start/middle/end of the path opens the folder.
  - The popup remains the `warning` layer above split windows (existing `tests/dock.rs` stays green).
- **Export (`tests/export.rs`):**
  - After `export_to`/`start_export` into a tempdir (the existing `ctrl_p…` scenario) `status.text` contains the folder path, `status.folders` contains that folder; clicking the popup link records it in `OPENED`.
  - Cancelled export (`a_cancelled_export_writes_nothing_more_and_says_so`): `status.folders` contains the folder, the `Export cancelled …` text has the link.
  - Print (with `export::print::Fake`): after `Sent to {printer}.`, `status.folders` is empty; the temp folder is not linked.
  - Export failure (a `Job` with an uncreatable folder or a write error): if the folder path appears in `Couldn't export: …`, it is in `folders`; otherwise there are no links.
- **PyAddins (`tests/pyaddins.rs` or a new test):** `set_scripts_folder` sets `folders` to `store.scripts_dir()`; the message contains the link; an Open Folder error with a path has `folders` containing `dir`.
- **Mechanical tests:** existing tests constructing `Status { text, error }` directly (including `tests/dock.rs`, `tests/clipboard.rs`, `tests.rs`) get `folders: Vec::new()`/`..Default::default()` with assertions unchanged.

### 9.3. Checks

- Available to the implementer: `cargo fmt --all -- --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-ui-egui -- -D warnings` (without `--all-targets`), and the accepted i18n tool check; `cargo test`/`nextest`/doctests are not run without the user's direct request.
- In CI: all `cargo test --workspace` tests (including the new ones), `clippy` and i18n check.

## 10. Risks and open questions

1. **Path boundaries:** the main subtlety is not highlighting a folder as a prefix of a file (`/tmp/out` inside `/tmp/out/plan.pdf`). Solved by neighbour-character checks in `link_spans` and tests; exotic names (folder ending in a dot, etc.) are deterministically covered by the boundary rule.
2. **Selectable `Label` and `LayoutJob` sections:** `Label::new(galley).selectable(true)` draws through `label_text_selection`; verify that link section colours/underlines survive and that `galley.text()`/accessible name are unchanged (existing clipboard/dock tests and a visual check/screenshot if needed).
3. **Click vs selection:** `response.clicked()` must not fire on drag; test a drag across the link; a double-click (word selection) may still count as a click — acceptable, the folder opens/stays open.
4. **Print branch:** do not forget to clear `folders` after replacing the text with `Sent to …`, otherwise the status model keeps the removed folder (no visual link since the text has no path, but a `folders.is_empty()` test matters).
5. **Mechanical literal update:** about 459 sites; do it as a mechanical pass, do not change behaviour, do not touch unrelated conflicting files; the compiler lists missed literals.
6. **Core errors with folder paths:** deliberately not parsing arbitrary strings; if a specific error needs a link later, the UI must know the folder and call `with_folder`. `Couldn't export` is covered through `job.folder`.
7. **Missing folder:** clicking an old link naturally gives an error; the behaviour is explicitly defined (new error status), no panic.
8. **Translations:** the open-folder error string must enter the catalogs; existing message texts do not change.

## 11. Acceptance criteria

1. In the export notification `Exported Sample House.pdf to /home/kat.` the path `/home/kat` looks like a link (accent_ink + underline), shows a pointing-hand cursor on hover, and clicking opens the folder in the system file manager.
2. The link works in both export messages (`Exported … to …` and `Export cancelled: … written to …`) and for publishing into a root folder; printing has no link to the removed temp folder.
3. The PyAddins scripts-folder link (`Scripts are now kept in …`) and the folder in an Open Folder error (if present in the text) are clickable; Open Folder uses the same `platform::open_folder`.
4. File-path notifications (`.pat`, `.bimstd`, `.csv`/`.xlsx`, XML, scripts, project) get no links; arbitrary errors without an explicit folder are not parsed.
5. Clicking a link does not change the project/selection/tool and does not close the popup; an open failure shows `Could not open the folder: …` as an error without links.
6. Mouse text selection, Ctrl+C/Ctrl+X, the Copy button and Dismiss work as before; plain text without markup is copied; the accessible label equals the full notification text.
7. Existing status/export/PyAddins/docking tests are updated mechanically (empty `folders`); new tests cover spans, clicks, hover, drag selection, missing-folder error, export/cancel/print and PyAddins.
8. `cargo fmt --check`, `cargo check --workspace`, `cargo clippy` (without `--all-targets`) and i18n check are clean; documentation updated; tests not run without a direct request.

## 12. Definition of Done

- [ ] `Status.folders: Vec<PathBuf>` + `Status::with_folder`; all `Status` literals in `crates/ui-egui/src` mechanically updated.
- [ ] `crates/ui-egui/src/platform.rs` with `open_folder`, test thread-local and helpers; `pyaddins::open_scripts_folder` switched to it.
- [ ] `crates/ui-egui/src/status.rs` with `link_spans` (path boundaries, sort/dedup) and tests.
- [ ] `BimApp::warning` draws links via `LayoutJob`/`Galley`, handles hover, click and open errors, preserves Copy/Dismiss/selection/accessible name and popup position.
- [ ] `export/worker.rs` (`said`, `poll_export`) and `pyaddins.rs` (`set_scripts_folder`, `open_scripts_folder`) set `folders` per §4.4; the print branch clears `folders`.
- [ ] New UI strings (open-folder error) translated through catalogs; POT/catalogs updated.
- [ ] Tests added/updated (without running `cargo test` in this task unless the user asks).
- [ ] `cargo fmt --all -- --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-ui-egui -- -D warnings` (without `--all-targets`), i18n check — clean.
- [ ] `docs/areas/export.md` and `docs/areas/pyaddins.md` updated; commits atomic.
