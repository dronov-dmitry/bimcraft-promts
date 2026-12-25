# SPEC-043.2. Empty Project on Enter in the New Project window of its own

Status: **implemented; PR #785**
Date: 2026-12-09
Project: BIMCraft 1.0.0-pre.1; implemented on `main` `332d476` (branch `tz-043.2`,
fork `dronov-dmitry/BIMCraft`, PR #785). The source before the fix — `f76d185`
(tag `v1.0.0-pre.1`).
Related: SPEC-043 (the original behaviour), PR #711 (merge `7669cf1`), PR #785
(the fix), SPEC-008 and SPEC-008.1 (keyboard shortcuts; `Enter` is reserved and
cannot be assigned), SPEC-021 (project lifecycle: New/Open/Save and `Pending`).
Task type: interface behaviour. The core, the model, `.bimc`, `FORMAT`, commands,
CLI/MCP, exports, `templates.json`, `recent.json` and `settings.json` do not change.

Key locations (the original state, before the fix):

- `crates/ui-egui/src/project_templates.rs` — `new_project()` :164–167,
  `new_project_window()` :190–263, taking the focus flag :196, the **Empty Project**
  button :222–228, the `Enter` check :245–250, choice parsing :251–262.
- `crates/ui-egui/src/popup.rs` — `Modal::show` :51–58, `show_own` :157–230,
  the first “measuring” pass :171–193, the invisible `Ui` :180,
  showing the viewport of its own :202–230, `Esc` :214–215,
  `Response::should_close` :270.
- `crates/ui-egui/src/own_window.rs` — `native()` :21–23, `inside()` :26–28.
- `crates/ui-egui/src/lib.rs` — `new_project_popup` :1249, `new_project_focus` :1251,
  initialization :2327–2328, `keys_taken()` :3198 and `new_project_popup` in it :3252,
  the `new_project_window()` call :8684.
- `crates/ui-egui/src/shortcuts.rs` — `"cmd.new"` / `Ctrl+N` :579,
  the `"new"` action :2794.
- `crates/ui-egui/src/tests/project_templates.rs` — the `Enter` tests :198, :212, :225.
- `crates/ui-egui/src/tests.rs` — `press` :87, `key` :378.
- `docs/areas/desktop.md` — Project templates :1292–1310 (it already describes the
  behaviour wanted; after the fix the documentation does not change).

> **In short.** PR #711 was merged and the code is in the release, but in the built
> application `Enter` does nothing in the **New Project** window. The window is now a
> viewport of its own (`popup.rs::show_own`), while `Enter` is read from the **main**
> window's context after `Modal::show` (`project_templates.rs` :247); the focus flag is
> also spent on the dialog's first invisible measuring pass, so the visible **Empty
> Project** button never gets the focus. Both `Enter` and the focus request must move
> into the dialog's **visible** pass. A click, `Esc`, the close cross, the template list
> and the `guard(Pending::New)` path stay as they are.

## Implementation

- Branch `tz-043.2`, based on `main` `332d476`; PR https://github.com/IPedrax/BIMCraft/pull/785.
- Commits:
  1. `a2cce3d` — `New Project: Enter and focus on the visible pass of the dialog's own window`.
  2. `cdb91b1` — `New Project: tests for Enter in a dialog window of its own`.
  3. `5b15486` — `i18n: refresh the UI template and catalogs after the New Project change`.
- Final code in `crates/ui-egui/src/project_templates.rs`: the focus flag is no longer
  taken before the show :198; the visibility of the pass :203; the focus is requested on
  the visible pass only :226; `Enter` is read and consumed there too :249; the flag is
  written back after the show :257.
- Tests in `crates/ui-egui/src/tests/project_templates.rs`:
  `enter_starts_the_empty_project_in_a_dialog_window_of_its_own` :212 and
  `a_focused_template_wins_in_a_dialog_window_of_its_own` :229.
- Checks: `cargo fmt --check` — clean; `cargo check -p bimcraft-ui-egui` — passed;
  `cargo i18n check` — passed (after refreshing `.pot`/`.po`);
  the debug build `scripts/debug.sh --non-interactive` (egui, `BIMCraft-043.2`) — passed;
  confirmed by hand: `Ctrl+N` → `Enter` starts an empty project, **Empty Project** gets
  the focus ring, and a focused button (a template or Cancel) wins.
- Tests were not run locally (the project rule); CI runs them in PR #785.
- No deviations from the plan: two new tests instead of one (the main one and focus
  precedence), `docs/areas/desktop.md` unchanged, and `Modal` gains no shared “default
  button” API.

## 0. General working rules

1. English is the project's documentation language; code, comments and interface strings
   are English; interface strings go through `msg!`/`t()`/`tf()`.
2. Tests only on request; CI separately. `check`, `clippy` (without `--all-targets`),
   `fmt --check` and `i18n check` are allowed. The tests below are described but are not
   run without a separate request.
3. **Commits are atomic.** One commit — one logically complete change:
   (a) `Enter` and the focus in the window; (b) the regression tests. Do not mix
   unrelated changes.
4. Before a commit — `git diff` and `git status`; do not capture build artefacts,
   temporary files or other people's changes.
5. After a push — wait for green CI; if it fails, find the cause, fix it in a separate
   atomic commit and repeat until the run is green.
6. No new dependencies; no `unsafe` is added.
7. **`FORMAT` is not bumped**, and nothing is written to the project file: the focus and
   the open window are interface state.
8. No new interface strings. If any appear — only through `msg!`/`t()` and
   `cargo i18n update`.
9. `.md` files in the project are English; this SPEC is the English counterpart of the
   personal Russian TZ-043.2.

## 1. The problem

### 1.1. What already works (do not redo)

| What | Where | Behaviour |
|---|---|---|
| Entering the window | `new_project()` :164 | `new_project_popup = true`, `new_project_focus = true`; called from `Ctrl+N` (`shortcuts.rs` :579, :2794), File > New > Project, and the start page's New Project button |
| The window's content | `new_project_window` :190–263 | “Start from a template”, the templates, **Empty Project**, **Browse…**, **Cancel** |
| Empty Project | :222–228, :255 | `Choice::Empty` → `guard(Pending::New)` → the same empty model New always made |
| Template | :208–211, :254 | `Choice::Template(path)` → `guard(Pending::Template(path))` |
| Browse… | :229–231, :256–260 | the system `.bimt` dialog, then `guard(Pending::Template(path))` |
| Cancel, Esc, close cross | :240–242 | `Choice::Cancel`; `Esc` and the cross are handled by `Modal` |
| Clicking Empty Project | :227 | starts an empty project; verified in the release |
| Unsaved changes | `guard` | the same Save / Don't Save / Cancel question |
| Keys behind the window | `keys_taken()` :3252 | `new_project_popup` is already in the list, so tools behind the dialog do not receive keys |
| A window of its own | `popup.rs::show_own` :157 | the dialog is a native viewport window; it can be taken to another screen |

So the window, its buttons and the selection path already exist; the task is to restore
the keyboard behaviour without changing the layout, the list, the strings or the path a
choice takes.

### 1.2. Reproduction

Verified on the installed release **v1.0.0-pre.1** (`bimcraft 1.0.0~pre.1-1`, amd64;
the `.deb` SHA-256 matches the release's `SHA256SUMS`), on a separate X server with an
empty project:

1. `Ctrl+N` → a separate **New Project** window opens; the **Empty Project** button is there.
2. A mouse click on **Empty Project** → the window closes and an empty project is created
   (an empty Level 1 plan).
3. `Ctrl+N`, then **`Enter`** → **nothing happens**; the window stays open.
4. `Esc` and the close cross close the window; `Tab` and clicks on the buttons work.
5. The **Empty Project** button has no focus ring when the window opens.

The same applies to every entry point: File > New > Project, the start page's New Project
button, and the `"new"` action — all of them call the same `new_project()`.

### 1.3. Diagnosis

1. **The dialog is a viewport of its own.** `Modal::show` goes to `show_own` when
   `own_window::native(ctx)` is true, and that shows the content through
   `ctx.show_viewport_immediate(id, …)` (`popup.rs` :202). Keys pressed in that window
   live in **that** viewport's `InputState`.
2. **`Enter` is read in the wrong place.** In `new_project_window` the check is **after**
   `Modal::show` and reads the root context:
   `ctx.input_mut(|i| i.consume_key(NONE, Enter))` (`project_templates.rs` :247).
   `Enter` from the popup's window never arrives there, so `choice` stays `None`.
3. **The focus is lost to the measuring pass.** `new_project_focus` is taken through
   `std::mem::take` before `Modal::show` (:196). On the first frame `show_own` does not
   show the window: it measures the content once in an **invisible** `Ui` (`popup.rs`
   :180) and returns at once (:191). `request_focus()` runs on an invisible measuring
   widget, and on the next, visible pass the flag is already `false`. The visible
   **Empty Project** button therefore never receives the focus.
4. **The tests do not see this.** In `egui_kittest` `own_window::native(ctx)` is false
   (`own_window.rs` :21–23: `!ctx.embed_viewports()`), so the dialog is drawn inside the
   main window and `ctx.input_mut` sees `Enter`. The tests :198, :212, :225 pass even
   though the real window's path is broken.
5. **Why it happened.** The commit with dialogs in windows of their own (`96ebd723`,
   “Join #696: Multi-monitor: floating views, palettes and dialogs in windows of their
   own”) was merged on 2026-12-07 at 14:20:14 UTC, and the join of PR #711 (`7669cf1`)
   at 14:20:48 UTC, 34 seconds later. The PR was written and checked against main before
   the separate windows appeared.

### 1.4. What is not the problem

- The PR is **not lost**: #711 was merged into `main` on 2026-12-07, merge commit `7669cf1`.
- The release `v1.0.0-pre.1` (tag → `f76d185`) **contains** the feature's code; the
  “Empty Project” strings are present in the binary.
- The local `BIMCraft-075` is a shallow clone, so the merge commit is not in its history;
  that does not mean the feature was never merged.
- The button, the click, `Esc`, the close cross, `guard`, `Pending::New`, `keys_taken` and
  the template path work; they do not need redoing.

### 1.5. Scope

Unchanged: `crates/core`, commands, the model, `FORMAT`, `.bimc`/`.bimt`, `templates.json`,
`recent.json`, `settings.json`, the template list and its order, the window's layout and
strings, the start page, the shortcut table, `guard` and the unsaved-changes question.
`popup::Modal` gains no shared “default button” API: the fix is local to
`new_project_window`.

## 2. Goals

1. **`Enter` = Empty Project.** While the New Project window is open, `Enter` with no
   focused button does exactly what a click on **Empty Project** does: `Choice::Empty` →
   `guard(Pending::New)` → `Pending::New` → the `new` command.
2. **Every entry point.** `Ctrl+N`, File > New > Project, the start page's button and the
   `"new"` action behave the same.
3. **Focus inside the window.** On the window's first **visible** frame the focus moves to
   **Empty Project** (egui's ordinary focus ring); whatever field or button had the focus
   before `Ctrl+N` loses it.
4. **A focused button wins.** `Tab`/`Shift+Tab` move between the buttons; `Enter` on a
   focused button activates **that** button (a template, Browse…, Cancel, Empty Project).
   `Enter` with no focused button is Empty Project. `Space` on a focused button works as
   `Enter` (egui's behaviour; not disabled separately).
5. **One press — one action.** `Enter` chooses Empty Project and closes the window;
   further presses no longer belong to it. `Enter` is consumed once and does not press a
   button in the next dialog (“Save changes…?”).
6. **The key does not reach the canvas.** While the window is open, `Enter` and the
   window's other keys do not start tools or change the model (`new_project_popup` is
   already in `keys_taken()`).
7. **Previous gestures remain.** `Esc` — Cancel, the close cross — Cancel, a click on the
   dimmed background — nothing, a click on a template/Empty/Browse — as before, without a
   second click.
8. **The selection path is unchanged.** `Choice::Empty` still goes through `guard`; with
   unsaved changes the same Save / Don't Save / Cancel question appears.
9. **Works in both modes.** In a native window (the release) and in an embedded one (the
   test harness) the behaviour is the same; the existing tests keep their meaning.
10. **The core and files do not change.** No change in `crates/core`, commands, `FORMAT`,
    `.bimc`, `templates.json`, `recent.json`, `settings.json`.
11. **No new strings or nodes.** Button labels and roles do not change; there are no new
    interface strings.

## 3. Solution

### 3.1. Move `Enter` into the dialog's visible pass

In `new_project_window`, remove the `ctx.input_mut` check after `Modal::show` (:245–250).
Inside the `Modal::show` closure, **after** the buttons and `Cancel` are drawn, read
`Enter` from the context of the `Ui` in which the window is drawn:

```rust
let mut focus_empty = self.new_project_focus; // not take() before the show
let r = Modal::new(UiId::new("new-project"), t("New Project")).width(360.0).show(ctx, |ui| {
    // ... the existing layout: the template list, Empty Project, Browse…, Cancel ...

    // Enter is the popup's default, on a visible pass only: the measuring pass of a
    // dialog in a window of its own is invisible and must not take the key or the focus.
    let visible = ui.is_visible();
    let entered = visible && ui.ctx().input_mut(|i| i.consume_key(egui::Modifiers::NONE, egui::Key::Enter));
    if choice.is_none() && entered {
        choice = Some(Choice::Empty);
    }
});
```

The order matters: `choice` from a pressed button (including one activated by `Enter`
through the focus) is already set before the check, so `choice.is_none()` keeps the
focused button's precedence. The key is consumed even when `choice.is_some()`, so it
cannot press a button in the next dialog — as in the current code.

### 3.2. Request the focus on the visible pass

Do not take `new_project_focus` through `std::mem::take` before `Modal::show`. Keep a
local `focus_empty`, request the focus only when `ui.is_visible()`, and clear the flag
after the first such request:

```rust
if focus_empty && visible {
    empty.request_focus();
    focus_empty = false; // one shot: Tab and clicks own the focus after that
}
// ...
self.new_project_focus = focus_empty && choice.is_none();
```

This way the measuring pass (`show_own`, :171–193) does not spend the focus, and the
window's first visible frame — native or embedded — sets it on **Empty Project** exactly
once.

### 3.3. Why `ui.is_visible()`, not `own_window::native()`

- In the native mode the measuring pass draws the content in `UiBuilder::invisible()`
  (`popup.rs` :180), so `ui.is_visible()` is false; the real pass of the window is true.
- In the embedded mode (tests, the harness) the content is visible at once, so
  `ui.is_visible()` is true and the behaviour matches the current one.
- A check through `own_window::native()`/`inside()` depends on whether a viewport backend
  is registered; in a headless harness `show_viewport_immediate` may fall back to an
  embedded window, and such a check would be wrong. The `Ui`'s visibility is the actual
  sign that this is not the measuring pass.

### 3.4. What stays unchanged

`new_project()`, the entry points (`Ctrl+N`, the menu, the start page, `"new"`), the
window's content and order, the template list, `MAX_SHOWN`, `Browse…`, `Cancel`,
`r.should_close()`, `Esc` inside `show_own`, `guard`, `Pending`, `keys_taken()`,
`docs/areas/desktop.md` (it already describes exactly this behaviour).

## 4. Tests

### 4.1. Existing (must pass without changing their expectations)

- `enter_starts_an_empty_project_from_the_new_project_popup` :198.
- `enter_takes_the_empty_project_and_not_the_first_template` :245.
- `a_button_with_the_focus_wins_over_the_default` :258.
- `enter_in_the_popup_does_not_finish_the_wall_chain_behind_it` :281.

### 4.2. Added regression tests for the “window of its own” path

Two tests were added in `crates/ui-egui/src/tests/project_templates.rs`; both go through
`show_own`, not the embedded dialog:

```rust
#[test]
fn enter_starts_the_empty_project_in_a_dialog_window_of_its_own() {
    let dir = tempfile::tempdir().unwrap();
    let mut h = with_templates(dir.path(), &[]);
    // The release's path: dialogs are windows of their own. The harness has no viewport
    // renderer, so show_viewport_immediate falls back to an embedded window, but the
    // dialog still takes show_own's measuring pass first -- the pass that used to eat
    // the focus and the Enter.
    h.ctx.set_embed_viewports(false);
    h.key_press_modifiers(Modifiers::COMMAND, Key::N);
    h.run();
    key(&mut h, Key::Enter);
    dont_save(&mut h);
    assert!(h.query_by_label("Start from a template").is_none(), "the popup is gone");
    assert!(walls(&h).is_empty());
    assert_eq!(h.state().session.path, None);
}
```

`set_embed_viewports(false)` enables the native path of `Modal::show`; in a harness
without a viewport renderer `show_viewport_immediate` falls back to an embedded window,
but `show_own`'s measuring pass still runs — the pass that used to eat the focus and
`Enter`. The tests were not run locally (the project rule); CI runs them in PR #785.

The second test, `a_focused_template_wins_in_a_dialog_window_of_its_own` :229, checks in
the same mode that `Enter` on a focused template opens the template, not the empty
project.

### 4.3. Manual check

On the built application (Linux X11 and Wayland; Windows/macOS where possible):

1. `Ctrl+N` → the New Project window, with a visible focus ring on **Empty Project**.
2. `Enter` → the window closes, the project is empty (no walls), and no file is assigned.
3. `Ctrl+N`, `Tab` to a template, `Enter` → the template opens, not the empty project.
4. `Ctrl+N`, `Tab` to **Cancel**, `Enter` → the window closes and the project stays as it was.
5. `Esc` and the close cross close the window as before; a click on **Empty Project** works.
6. The Wall tool is active and a chain has been started; `Ctrl+N`, `Enter` → the chain is
   not finished, the geometry does not change, and `Enter` does not press a button in the
   next dialog.
7. A project with unsaved changes: `Ctrl+N`, `Enter` → the “Save changes…?” question
   appears; one `Enter` press must not both choose Empty and press a button in the question.
8. The start page's New Project button → the same behaviour.

## 5. Acceptance criteria

- [x] `Ctrl+N` → `Enter` creates an empty project in the release's **native** window, not
      only in tests.
- [x] **Empty Project** receives the focus on the window's first visible frame.
- [x] `Enter` on a focused button (a template, Browse…, Cancel) activates it, not Empty.
- [x] `Enter` is consumed once and does not press buttons in the next dialog.
- [x] `Esc`, the close cross, a click on the background and clicks on the buttons are unchanged.
- [x] `new_project_popup` is still in `keys_taken()`; tools behind the window do not get keys.
- [ ] The existing tests and the two new tests pass — CI runs them in PR #785; they were
      not run locally (the project rule).
- [x] No new strings, dependencies or `unsafe`; `FORMAT` was not changed.
- [x] `docs/areas/desktop.md` needs no change (it already describes the wanted behaviour).

## 6. Risks and notes

- **Multiple passes.** egui may draw the dialog several times per frame. `Enter` is
  consumed once on the visible pass; after that `choice` is already `Some`, so another
  pass changes nothing. `focus_empty` is cleared after the first request.
- **The measuring pass.** The invisible `Ui` (`UiBuilder::invisible`) makes widgets
  non-interactive; the `ui.is_visible()` check stops it from taking either the focus or
  `Enter`.
- **One frame for `Ctrl+N` + `Enter`.** If both events arrived in one frame (practically
  impossible with a human hand), `Enter` would be taken only on the next frame's visible
  pass; egui does not keep events between frames. This is acceptable; do not complicate
  the code for it.
- **Embedded mode.** In tests `own_window::native()` is false; the visibility check keeps
  the previous behaviour, so the old tests are not rewritten.
- **Other dialogs.** Their `Enter` handlers are inside their own content
  (`lost_focus() && ui.input(...)` and the like) and are not affected by this regression;
  no shared “default button” API is added to `Modal`.
- **Window position.** The remembered position/size (`own-position` / `own-size`) is not touched.

## 7. Commits

1. `a2cce3d` — `New Project: Enter and focus on the visible pass of the dialog's own window`:
   the change in `crates/ui-egui/src/project_templates.rs` (moving `Enter`, the focus,
   comments).
2. `cdb91b1` — `New Project: tests for Enter in a dialog window of its own`: two tests
   (`set_embed_viewports(false)` + the measuring pass + `Enter`; focus precedence).
3. `5b15486` — `i18n: refresh the UI template and catalogs after the New Project change`:
   the source-line references in `.pot`/`.po` after the code moved (references only, no
   translation changes).

Branch `tz-043.2` was rebased onto `main` `332d476`; PR #785 in `IPedrax/BIMCraft`.

The documentation does not change: `docs/areas/desktop.md` :1307–1309 already describes
the wanted behaviour; the fix makes it true.

## 8. Checks performed

- `cargo fmt --check` — clean.
- `cargo check -p bimcraft-ui-egui` — passed.
- The debug build `scripts/debug.sh --non-interactive` (egui, `BIMCraft-043.2`) — passed.
- The manual scenario in §4.3 — `Ctrl+N` → `Enter` creates an empty project; confirmed.
- `cargo clippy` and the tests were not run locally (the project
  rule; tests only on request); CI runs them in PR #785.
- `git diff`, `git status` — two code files and the generated `.pot`/`.po`; the branch was
  pushed to the fork and the PR was created.
