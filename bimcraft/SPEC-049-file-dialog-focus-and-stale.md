# SPEC-049. File dialogs: raise the window and never stay stuck

Status: **implemented**, PR [#722](https://github.com/IPedrax/BIMCraft/pull/722)
Date: 2026-11-29
Implemented: 2026-12-04
Project: BIMCraft 035 (Rust; `crates/ui-egui/src/dialog.rs`, `crates/ui-egui/src/lib.rs`,
`crates/ui-egui/src/shortcuts.rs` and the `ask_file`/`ask_files`/`ask_folder` calls)
Source: 2026-11-29, `File → Open` in the BIMCraft window did not open a file. Investigation showed that the
`xdg-desktop-portal-gnome` dialog (`0x2000c3b`, `1379×784`, `_NET_WM_STATE_MODAL`) was
`IsViewable` but not active; `_NET_ACTIVE_WINDOW` pointed at the terminal. `BimApp::dialog` was already
`Some`, so every following Open press was silently ignored.
Related: `rfd 0.17`, XDG Desktop Portal, `eframe::Frame`.
Task type: UX/reliability fix for the file dialog. The model, `.bimc`, `FORMAT`, commands and
MCP do not change.

> **In short.** Do two things:
> 1) give the system dialog **BIMCraft's parent window** (`rfd::AsyncFileDialog::set_parent`),
>    so the WM makes it transient and raises it above the window;
> 2) add a **timeout and a clear status**: if the dialog did not answer, `BimApp::dialog` is cleared,
>    the next Open works again, and the user sees what happened.
> A silent `return` while a dialog is already open is forbidden.

## Implementation (actual)

Done in PR [#722](https://github.com/IPedrax/BIMCraft/pull/722), branch
`dronov-dmitry:tz-049`, commit `86defed`. What was actually built:

- **State.** `dialog::Dialog` holds `answer`, `then`, `what` and `started`.
  `DIALOG_TIMEOUT` is 60 s in a normal build and 100 ms under `#[cfg(test)]`.
- **Parent window.** Instead of threading `&eframe::Frame` through every
  `ask_file`/`ask_files`/`ask_folder` call, an ask is queued in `BimApp::dialog_requests`
  and begun at the end of the frame, in `BimApp::start_dialogs`, where `frame` is available.
  There `Ask::with_parent` calls `rfd::AsyncFileDialog::set_parent(frame)` before the future
  is made. As a result **every** dialog gets a parent (Open, Save As, folder, export,
  Load Family, Link Model, and so on), not only the three required by §5.2.
- **Direct calls outside a frame.** While the window is not being drawn
  (`BimApp::in_frame == false`), an ask begins at once, without a parent, as before. This keeps
  the behaviour of direct programmatic calls and tests (`save_as` and others), which expect an
  immediate answer.
- **A second ask.** If a dialog is already open and is not older than `DIALOG_TIMEOUT`, the second
  ask creates no window and writes the status
  `A file dialog is already open (Open). Close it or wait.`
  (for Save As and folder — `Save As` / `Choose folder`).
- **Timeout.** If `dialog_answered` gets `Empty` and the dialog is older than `DIALOG_TIMEOUT`,
  it clears `dialog`, writes `log::warn!` and the status
  `The file dialog did not answer; try again.`;
  `then` is not called and the project does not change. Before the timeout it asks for
  `request_repaint_after`, so the check happens in time.
- **`Disconnected`.** `log::warn!` and clearing the slot without changing the project.
- **Dependency.** `log = { workspace = true }` was added to `crates/ui-egui/Cargo.toml`
  (the crate was already in the workspace; it is needed for `log::warn!`).
- **Tests.** `crates/ui-egui/src/tests/dialog.rs`: a second ask and its status, a timeout that
  does not call `then`, work resuming after a timeout, `File → Open` through the UI,
  cancel and `Disconnected`.
- **Documentation.** `docs/areas/desktop.md` — the file-dialogs section now describes the parent
  window and the timeout. The status strings are marked for i18n and the catalogs were updated
  with `cargo i18n update`.

### Difference from the design in §5.2

The design proposed threading `frame` through `quick_access` → `file_menu` → `guard`/`proceed`
and into `ask_file`. The implementation uses a common queue instead: it gives every dialog a parent
without touching 40+ calls and without changing the public `ask_file` signatures.
Timeouts and statuses work regardless of whether a parent is available.

## 0. General rules

1. Language — English for this specification (translated from the Russian ТЗ-049); code, comments and
   error strings — English; window strings — `msg!`/`t()`.
2. Tests — only on request; CI separately. Allowed: `check`, `build`, `clippy` (without
   `--all-targets`), `fmt --check`, `i18n check`.
3. Commits are atomic: (a) `Dialog` timeout/state; (b) parent window; (c) status and
   error handling; (d) tests; (e) i18n/docs. The implementation used one commit `86defed`:
   the queue, timeout, parent and statuses change one `BimApp::dialog` slot and do not split into
   parts that build separately; tests, i18n and docs are in it too.
4. No new external dependencies: `rfd` and `eframe` are already there. `log` was already in the
   workspace but was added to `crates/ui-egui/Cargo.toml` for `log::warn!` (see §4.4).
5. No `unsafe` is added.
6. The behaviour of file filters, paths and the `open`/`save` commands themselves does not change.
7. A dialog error must not change the project and must not block later attempts.

## 1. Cause

### 1.1. The dialog is a separate portal window

`File → Open` calls:

```rust
// lib.rs
Pending::Open => {
    let dialog = rfd::AsyncFileDialog::new().add_filter(...);
    self.ask_file(ctx, dialog, false, |app, path| app.open_path(&path));
}
```

On Linux, `rfd` creates an `xdg-desktop-portal-gnome` window. It is not a child of the BIMCraft
window, because `set_parent` is not called. Mutter/GNOME may leave it behind or refuse it focus
(especially with focus stealing prevention, window switching, or several workspaces).

### 1.2. One slot and a silent `return`

```rust
pub(crate) struct Dialog {
    pub(crate) answer: Receiver<Option<Vec<PathBuf>>>,
    pub(crate) then: Then,
}

fn begin(...) {
    if self.dialog.is_some() {
        return;
    }
    ...
}
```

While a dialog is open (or is considered open), a second Open press does nothing and says nothing.
If the first dialog stayed behind, the button looks dead forever until the user happens to find the
window.

### 1.3. No timeout

`dialog_answered` clears `dialog` only on `Disconnected` (the thread died) or on an answer. If the
thread is waiting for the portal, `try_recv` is `Empty` forever, and `dialog` stays `Some`.

## 2. Goals

1. The Open/Save/folder dialog opens **above the BIMCraft window** and gets focus where the platform
   supports it.
2. If the dialog does not answer within [`DIALOG_TIMEOUT`], the application:
   - clears `BimApp::dialog`;
   - writes in the status that the dialog did not answer and can be tried again;
   - writes `log::warn!`.
3. A repeated Open while a dialog is already open:
   - is not silent;
   - says that a dialog is already open, and which one (Open/Save/folder);
   - does not open a second dialog while the first is alive.
4. Cancel (`None`) and a successful answer clear the state as before.
5. No path leaves `dialog = Some` forever.

## 3. Non-goals

- Do not replace `rfd` and do not write a custom file picker.
- Do not change filters, extensions, starting folders or the `then` logic.
- Do not change `File > Open`/`Save As` behaviour with unsaved changes.
- Do not touch MCP, the `open`/`save` commands or the project format.
- Do not make an automatic backup.

## 4. Solution: dialog state

### 4.1. `Dialog`

```rust
pub(crate) struct Dialog {
    pub(crate) answer: Receiver<Option<Vec<PathBuf>>>,
    pub(crate) then: Then,
    /// What the dialog asks for, for the status: "Open", "Save As", "Choose folder".
    pub(crate) what: &'static str,
    /// When it began, for the timeout.
    pub(crate) started: std::time::Instant,
}
```

`DIALOG_TIMEOUT` — 60 seconds. Under `#[cfg(test)]` — 100 ms, so a test does not wait a minute; export
the value as a `pub(crate) const` or make `started` substitutable.

### 4.2. `begin`

```rust
fn begin(&mut self, ctx: &Context, what: &'static str, future: ..., then: Then) {
    if let Some(open) = &self.dialog {
        if open.started.elapsed() < DIALOG_TIMEOUT {
            self.status = Status {
                text: tf("A file dialog is already open ({}). Close it or wait.", &[t(open.what)]),
                error: false,
            };
            return;
        }
        log::warn!("file dialog `{}` did not answer in {:?}; starting another", open.what, DIALOG_TIMEOUT);
        self.status = Status { text: t("The file dialog did not answer; try again.").into(), error: true };
        self.dialog = None;
    }
    let (tx, answer) = channel();
    wait(ctx, future, tx);
    self.dialog = Some(Dialog { answer, then, what, started: std::time::Instant::now() });
    ctx.request_repaint();
}
```

Order: check the old dialog first, then begin a new one. If the old one is still within its
timeout, do not begin the second.

### 4.3. `dialog_answered`

```rust
pub(crate) fn dialog_answered(&mut self, ctx: &Context) {
    let Some(open) = &self.dialog else { return };
    match open.answer.try_recv() {
        Ok(paths) => { /* as before; take + then */ }
        Err(TryRecvError::Empty) => {
            if open.started.elapsed() >= DIALOG_TIMEOUT {
                log::warn!("file dialog `{}` timed out after {:?}", open.what, DIALOG_TIMEOUT);
                self.dialog = None;
                self.status = Status { text: t("The file dialog did not answer; try again.").into(), error: true };
            } else {
                let left = DIALOG_TIMEOUT - open.started.elapsed();
                ctx.request_repaint_after(left);
            }
        }
        Err(TryRecvError::Disconnected) => {
            log::warn!("file dialog `{}` closed without an answer", open.what);
            self.dialog = None;
        }
    }
}
```

The timeout does not cancel the portal window (another process owns it); it releases BIMCraft so
the next Open works again. If the portal answers later, its answer is ignored: `dialog` is already
another one or `None`; this is acceptable and is logged.

### 4.4. Status and errors

- On opening: no separate modal window is needed; it is enough that the dialog is raised.
- On a repeated Open: the status `A file dialog is already open (Open). Close it or wait.`
- On a timeout: `The file dialog did not answer; try again.`
- `None` (the user cancelled) — no error, as before.
- `Disconnected` — `log::warn!`, without changing the project.
- Do not change `Status` on every frame: write only on a state transition.

## 5. Parent window

### 5.1. API

`rfd 0.17` supports:

```rust
pub fn set_parent<W: HasWindowHandle + HasDisplayHandle + ?Sized>(self, parent: &W) -> Self
```

`eframe::Frame` implements both traits. So the dialog must be built like this:

```rust
let dialog = rfd::AsyncFileDialog::new()
    .add_filter(...)
    .set_parent(frame);
```

### 5.2. How to thread `frame`

`eframe::App::ui(&mut self, ui, frame)` already receives `frame`; it is currently called `_frame` and is
not used. Required:

1. Pass `&eframe::Frame` to `BimApp::show` (or to the functions that open dialogs).
2. Thread it into:
   - `quick_access` → `file_menu`;
   - `guard`/`proceed` for `Pending::Open` (and `Pending::SaveAs`/`Template`, if present);
   - `ask_file`/`ask_files`/`ask_folder`.
3. For a deferred `Pending` (after the unsaved-changes question), call `proceed` from the
   frame where `frame` is available; if that is impossible, do not pass a parent, but the timeout in
   §4 still prevents it from getting stuck.

The minimum mandatory coverage of this spec:

- `File → Open` (Quick Access and the File menu);
- `Save As`;
- choosing a folder for export/publishing.

The other 40+ `ask_file` calls can be moved to a parent gradually; they get timeout protection
immediately, even without a parent.

### 5.3. If a parent is unavailable

Do not call `set_parent`, but:

- the timeout and status work;
- the dialog still opens, the WM just may not raise it;
- after a timeout the status shows the user what to do.

## 6. Test plan

### 6.1. State

1. `ask_file` creates a `Dialog` with `what` and `started`.
2. A second `ask_file` before the timeout does not add a second `BEGUN`; the status says a dialog is open.
3. A `None` answer clears `dialog`; the next `ask_file` adds `BEGUN` again.
4. An answer with a path calls `then` and clears `dialog`.
5. `Disconnected` clears `dialog`.
6. After `DIALOG_TIMEOUT` (100 ms in tests), `dialog_answered` clears `dialog` and sets an error
   status; the next `ask_file` works.
7. A timeout does not call `then` and does not change the project.
8. `log::warn!` may be checked with a test logger if one exists; otherwise do not require it.

### 6.2. UI

1. `File → Open` in an empty project creates a dialog; `BEGUN` holds one sender.
2. A second Open click before an answer: `BEGUN` is still one; the status is "A file dialog is already open…".
3. After a timeout, a second click creates a new dialog; `BEGUN` is two.
4. `File → Save As` and folder selection behave the same way.
5. Cancelling a dialog does not leave `dialog` behind.

### 6.3. Parent window

- In a test `rfd` is not created (`BEGUN`), so the parent cannot be checked automatically.
- Manual check on Linux/X11 GNOME/Zorin:
  1. open BIMCraft;
  2. File → Open;
  3. the dialog must appear **above** the BIMCraft window and be active;
  4. switch to the terminal and back — the dialog remains reachable;
  5. a repeated Open before an answer does not create a second one;
  6. after 60 s without an answer — the status appears, and a repeated Open works.
- On Windows/macOS: the dialog stays modal for the window; no regression.

### 6.4. Regression

- `File → Open` with unsaved changes still asks Save/Discard/Cancel first.
- `Save As`, PDF export, CAD/IFC/image import, and folder selection still work.
- `rfd` filters and starting folders do not change.
- Tests using `BEGUN` (export, classification, family, etc.) do not break.

## 7. Acceptance criteria

- [x] `File → Open` gives the dialog a parent window (`set_parent`); on Linux/X11 GNOME/Zorin,
      raising it above the window remains a manual check (§6.3).
- [x] A repeated Open before an answer is not silent but says that a dialog is already open.
- [x] After `DIALOG_TIMEOUT`, a stuck dialog is cleared and the next Open works.
- [x] A timeout does not change the project and does not call `then`.
- [x] Cancel/success/`Disconnected` clear the state.
- [x] Save As and folder selection get a parent (as do all other dialogs).
- [x] The §6 tests were added; i18n and documentation were updated.
- [x] `cargo fmt --check`, `cargo clippy` (without `--all-targets`), `cargo check`,
      `cargo i18n check`.

### Checks on 2026-12-04

- `cargo fmt --check` — OK.
- `cargo check -p bimcraft-ui-egui` — OK.
- `cargo clippy -p bimcraft-ui-egui -- -D warnings` — OK.
- `cargo i18n check` — OK (exit 0).
- `scripts/debug.sh --non-interactive` — built and launched the window (PID 313961);
  the control port came up.
- CI on PR #722 — running (Linux, Windows, macOS, IFC, Scripts); see the PR for the result.
- Tests were not run locally (project rule: tests on request/in CI).
  The manual §6.3 check on GNOME/X11 is left to the user.

## 8. Risks and resolutions

| Risk | Resolution |
|---|---|
| The portal window cannot be closed from BIMCraft | The timeout releases BIMCraft; the user closes the portal window by answering or cancelling |
| A second dialog after a timeout while the first is still open | The user sees two windows; the status explains; the first can be closed. Not ideal, but the button is not dead |
| `set_parent` is unavailable on some platforms | Call it only where the traits exist; the timeout always works |
| `eframe::Frame` does not reach every call | Parent for Open/Save As/folder first; the rest get the timeout |
| A 60 s test would slow CI | `#[cfg(test)]` timeout of 100 ms, or a substitutable `started` |
| Logs get noisy | `log::warn!` only on a timeout/`Disconnected`, not every frame |

Open questions:

1. Is an explicit "Cancel file dialog" item in the status needed? Not in this spec; the dialog is
   the system's.
2. Should the portal window be raised through X11 `_NET_ACTIVE_WINDOW`? No: a parent is the portable
   path; the X11 hack is unnecessary and undesirable.
3. Is a timeout shorter than 60 s needed? 60 s was chosen so as not to disturb a slow user; it can
   become a setting later.

## 9. Definition of Done

- [x] `Dialog` with `what`/`started`; `DIALOG_TIMEOUT`.
- [x] `begin` is not silent; the timeout clears; `dialog_answered` requests a repaint.
- [x] `set_parent(&frame)` for Open/Save As/folder and the other dialogs; `frame` is threaded
      through `show_with_parent` → `start_dialogs`.
- [x] Statuses and `log::warn!` on a timeout/`Disconnected`.
- [x] The §6 tests were added; the manual GNOME/X11 check remains with the user.
- [x] Documentation in `docs/areas/desktop.md` (file dialogs).
- [x] `cargo fmt --check`, `cargo clippy` (without `--all-targets`), `cargo check`, `cargo i18n check`;
      tests — on request/in CI.
