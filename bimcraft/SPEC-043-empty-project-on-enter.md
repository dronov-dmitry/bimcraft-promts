# SPEC-043. Enter in the New Project window starts Empty Project

Status: **draft**, implementation required
Date: 2026-11-27
Project: BIMCraft 036 (Rust; branch `feat/project-units-formats`, `479f0ba`).
Key locations: `crates/ui-egui/src/project_templates.rs` — `new_project()` :164,
`new_project_window()` :189–250, `Modal::new` :197, template list :204–211,
**Empty Project** button :219–221, **Browse…** :222–224, **Cancel** :227–233,
`r.should_close()` :235–237, choice parsing :238–249; `crates/ui-egui/src/popup.rs` —
`Modal::show` :47, `Response::should_close` :122–126, `footer` :165–181;
`crates/ui-egui/src/lib.rs` — field `new_project_popup` :1148, initialization :2143,
`keys_taken()` :2891–2948 (the New Project window is not in it), `keys()` :2950, early return :2961,
wall chain completion `finish_wall` :3116, typed length :3117,
3D measurement chain :3075–3083, `guard()` :4702–4710, `Pending::New` :433,
`proceed` :4711–4721, File > New > Project :5174–5175, the window call :7913,
the “Save changes…?” dialog :7939–7960; `crates/ui-egui/src/shortcuts.rs` — `"cmd.new"`
`Ctrl+N` :575, the `"new"` action :2759–2763; `crates/ui-egui/src/start.rs` — `Click::New` :266;
`crates/ui-egui/src/tests/project_templates.rs` — existing tests :47–196,
helper `dont_save` :40, screenshots :200–235; `crates/ui-egui/src/tests.rs` — `press` :73,
`key` :339; `docs/areas/desktop.md` — Project templates :974–996.
Related: SPEC-008 and SPEC-008.1 (keyboard shortcuts; `Enter` is reserved and cannot be assigned),
SPEC-021 (project lifecycle: New/Open/Save and `Pending`), SPEC-042 (formatting example).
Task type: interface behaviour. The core, the model, `.bimc`, `FORMAT`, commands, CLI/MCP,
exports, `templates.json` and `settings.json` do not change.

> **In short.** `Ctrl+N` currently opens the **New Project** window, but no button is the default
> button: `Enter` is not handled by the window, and `new_project_popup` is missing from
> `keys_taken()`, so the press goes to `keys()` **behind** the dialog — it may finish the wall
> chain, place the typed length or end a 3D measurement, i.e. change the model under the modal
> window. Required: **Enter = a click on Empty Project** (not on the first template), the window
> takes the keys while it is open, and Empty Project receives the focus when it opens. `Esc`, the
> close cross and a click on the background work as before. After the choice the behaviour is
> exactly that of a click: `guard(Pending::New)`, and, with unsaved changes, the “Save changes…?”
> question.

## 0. General working rules

1. The language is Russian; code, comments and strings are English; window strings go through
   `msg!`/`t()`/`tf()`.
2. Tests only on request; CI separately. `check`, `build`, `clippy` (without `--all-targets`),
   `fmt --check`, `i18n check` are allowed. The tests below are described but are not run without
   a separate request.
3. **Commits are atomic.** One commit — one logically complete change:
   (a) `Enter` in the window and `new_project_popup` in `keys_taken()`; (b) focus on Empty Project
   when the window opens; (c) tests; (d) documentation. Do not mix unrelated changes.
4. Before a commit — `git diff` and `git status`; do not capture build artefacts, temporary files
   or other people's changes.
5. After a push — wait for a green CI; on failure find the cause, fix it in a separate atomic
   commit and repeat until the run succeeds.
6. No new dependencies; no `unsafe` is added.
7. **`FORMAT` is not bumped**, nothing is written to the project file: the focus and the open
   window are interface state.
8. `.md` files in the project follow the project language; this SPEC is a personal document,
   translated here into English.

## 1. The essence of the problem

### 1.1. What already works (do not redo)

| What | Where | Behaviour |
|---|---|---|
| Entry into the window | `new_project()` :164 | `new_project_popup = true`; called from `Ctrl+N` (`shortcuts.rs` :575, :2759), File > New > Project (`lib.rs` :5174), the start page (`start.rs` :266) |
| Window contents | `new_project_window` :189–250 | title “New Project”, caption “Start from a template”, up to `MAX_SHOWN` templates, an “N more…” row, then **Empty Project** and **Browse…**, **Cancel** at the bottom |
| Template | :208, :241 | `Choice::Template(path)` → `guard(Pending::Template(path))`; the template's contents, no file |
| Empty Project | :219–221, :242 | `Choice::Empty` → `guard(Pending::New)`; the same empty model New has always produced |
| Browse… | :222–224, :243–247 | the system `.bimt` dialog, then `guard(Pending::Template(path))` |
| Cancel, Esc, the close cross | :227–237 | `Choice::Cancel`; `should_close()` catches Esc and the cross |
| Click on the dimmed background | `egui::Modal` | does nothing |
| Unsaved changes | `guard` :4702–4710 | when `dirty()` a `Pending` is set, and “Save changes to {}?” :7939–7960 asks Save / Don't Save / Cancel |
| Template path | `open_template` :170–179 | a vanished template says so and is removed from the list |
| Window tests | `tests/project_templates.rs` :47–196 | opening via `Ctrl+N`, picking a template by click, Browse, a vanished template, ten in the list, Save As > Template |

So the window itself and all its actions **already exist**; the task is to add keyboard behaviour
without changing the list, the layout or the execution path of a choice.

### 1.2. Gaps

| What | Now | Consequence |
|---|---|---|
| Default button | none of the buttons is one | `Enter` picks nothing; the user has to aim the mouse at Empty Project |
| `Enter` outside the window | `new_project_window` does not read it (:189–250) | the key does not start Empty Project |
| The window does not take the keys | `new_project_popup` is missing from `keys_taken()` (:2891–2948) | `keys()` (:2961) runs and `Enter` goes to the tool: `finish_wall` :3116, `place_typed` :3117, the end of the measurement chain :3079–3082 — **the model changes under the modal window** |
| `Esc` | the same root cause | if the active tool swallows `Esc` (`escape()` :3068–3074), the window does not see it and does not close; sometimes both the tool and the window are cancelled |
| Focus | not moved when the window opens | if the focus was in a Properties/Options Bar field, typing and `Enter` may go to the field **behind** the dialog |
| Repeated `Ctrl+N` | not blocked | with the window open the shortcut fires again (no state is broken, but it is a redundant action) |
| Tests | none | `Enter`, focus, `Esc` and “the key does not reach the canvas” are not covered |

### 1.3. What is not in the task

The window is already modal for the pointer; the task is not about the mouse, the appearance or the
template list. Not changed: `Settings > Templates`, the order and number of templates,
`templates.json`, `Save As > Template…`, `Browse…`, saving the project, the start page, keyboard
shortcuts and their table (there `Enter` is reserved anyway, `docs/areas/shortcuts.md` :192).

## 2. Goals

1. **`Enter` = Empty Project.** A single `Enter` press while the New Project window is open does
   exactly what a click on **Empty Project** does: `Choice::Empty` → `guard(Pending::New)` →
   `Pending::New` → the `new` command. Not the first template, not Browse…, not Cancel.
2. **Any entry point.** It works the same for `Ctrl+N`, File > New > Project, the New Project
   button on the start page and the `"new"` action (`shortcuts.rs` :2759) — they all call one
   `new_project()`.
3. **The key does not reach the canvas.** While the window is open, `Enter` (and the window's
   other keys) do not start tools and do not change the model: `new_project_popup` joins
   `keys_taken()`.
4. **Focus inside the window.** When the window opens the focus moves to **Empty Project** (the
   normal egui focus ring, no new styling); the field that held the focus before `Ctrl+N` loses
   it.
5. **A focused button wins.** `Tab`/`Shift+Tab` move over the buttons; `Enter` on a focused button
   activates **that** button (a template, Browse…, Cancel). `Enter` with no focused button picks
   Empty Project. `Space` on a focused button works like `Enter` — this is egui behaviour, we do
   not disable it separately.
6. **One press — one action.** The first `Enter` picks Empty Project and closes the window; further
   presses no longer belong to the window. `Enter` is consumed once and does not press buttons in
   the next dialog (“Save changes…?”).
7. **Previous gestures intact.** `Esc` — Cancel, the close cross — Cancel, a click on the dimmed
   background — nothing, a click on a template/Empty/Browse — as now, without a second click and
   without new steps.
8. **The selection path is unchanged.** `Choice::Empty` still goes through `guard`; with unsaved
   changes the same Save / Don't Save / Cancel question appears.
9. **The core does not change.** No edits in `crates/core`, in commands, `FORMAT`, `.bimc`,
   `templates.json`, `recent.json`, `settings.json`; `popup::Modal` gets no shared
   “default button” API.
10. **No new strings or nodes.** Button labels and roles do not change, there are no new
    accessibility nodes; there are no new interface strings (if any appear — only `msg!`/`t()` and
    `cargo i18n update`).

## 3. Non-goals

- Do not assign `Enter` to the first template, the last used template or Browse….
- Do not add a setting for “which template is the default”, “do not show the window” or “remember
  the choice”.
- Do not change the window's order, labels, width, height, padding or appearance; do not highlight
  Empty Project with a “default” colour — only egui's standard focus ring.
- Do not introduce a shared default button in `popup::Modal` and do not change `Enter` in other
  dialogs (Materials, Type Properties, Export, etc.).
- Do not change `Ctrl+N` or the keyboard shortcut table; `Enter` stays reserved.
- Do not change the start page, the File menu, the ribbon, `Settings > Templates`,
  `Save As > Template…`.
- Do not change templates, their files, the list or `MAX_SHOWN`/`MAX_KEPT`.
- Do not add tooltips, animations, sound or a “blinking” default button.
- Do not make `Enter` in the “Save changes…?” window choose Save (or any other action).

## 4. Key decision

**“Empty Project is this window's default button”: give it the focus when the window opens plus an
explicit `Enter` handler in `new_project_window` itself, and let the window take the keys through
`keys_taken()` while it is open.**

| Option | Consequence |
|---|---|
| Handle `Enter` globally in `keys()` | the window is not drawn yet but `keys()` already runs; the shared handler would have to know the window's state, and a tool would still have fired earlier |
| Make `Empty Project` the default button in `popup::Modal` | changes all dialogs at once — broader than the task and a risk for existing tests |
| Rely on egui focus only | if the focus is lost or has gone outside the window, `Enter` does nothing; the behaviour depends on what was focused before `Ctrl+N` |
| **Focus on Empty when opening + explicit `Enter` → `Choice::Empty` + `keys_taken()`** | `Enter` always works and does not reach the canvas; a focused button can still pick a template or Cancel; other dialogs are unaffected |

### 4.1. The explicit `Enter` handler

In `new_project_window`, after the modal window is drawn and `r.should_close()` has been handled
(lines :234–237), but before `let Some(choice) = choice else { return };`:

```rust
// Enter is the popup's default: Empty Project, unless a button with the keyboard
// focus has already chosen (a template, Browse… or Cancel) in this frame.
let entered = ctx.input_mut(|i| i.consume_key(egui::Modifiers::NONE, egui::Key::Enter));
if choice.is_none() && entered {
    choice = Some(Choice::Empty);
}
```

Why this way:

- `ctx.input_mut(...consume_key)` **takes** the key from the window entirely: even if a button is
  chosen, `Enter` will not reach the next dialog (“Save changes…?”).
- egui buttons are activated by `Enter`/`Space` when they have the focus (`Response::clicked()`)
  and set `choice` **inside** drawing. So the `choice.is_none()` check yields “a focused button
  wins”, not “Empty always wins”.
- `r.should_close()` is handled earlier: if `Esc` and `Enter` arrive in one frame, Cancel wins, as
  expected from a modal window.
- `Choice::Empty` is the same variant as the click's :242; there is no second execution path.

### 4.2. The window takes the keys

`keys()` (`lib.rs` :2950–2962) runs in `update()` **before** the windows (`keys` :2577,
`new_project_window` :7913). While the window is open, it must take the keys from the rest of the
interface:

```rust
pub(crate) fn keys_taken(&self, ctx: &Context) -> bool {
    self.type_dialog.is_some()
        // …
        || self.settings_page.is_some()
        || self.new_project_popup
        // …
}
```

This fixes three things with one condition:

1. `Enter` no longer finishes the wall chain, places the typed length or ends a 3D measurement
   behind the dialog.
2. `Esc` is no longer swallowed by the tool: `should_close()` sees it and closes the window; the
   tool behind the window stays in the same state.
3. A repeated `Ctrl+N` with the window open is ignored; the window is neither reopened nor reset.

The side effect is intentional: while the window is open, the other window shortcuts (Undo, Copy,
panels) do not fire — that is how a modal dialog should behave. After it closes `keys_taken()`
returns `false` and everything works as before.

### 4.3. Focus when opening

The focus makes Empty Project a visible default button and moves it out of the field behind the
window.

1. `BimApp` gets a field `new_project_focus: bool` (next to `new_project_popup` :1148;
   initialization `false` :2143).
2. `new_project()` :164 sets `self.new_project_focus = true` together with `new_project_popup = true`.
3. In `new_project_window` the flag is cleared **before** the window's closure:

```rust
let focus_empty = std::mem::take(&mut self.new_project_focus);
```

4. The Empty Project button is drawn as now, through `ui.button(...)`, and receives the focus on
   the first frame:

```rust
let empty = ui.button(t("Empty Project")).on_hover_text(t("An empty project to model in."));
if focus_empty {
    empty.request_focus();
}
if empty.clicked() {
    choice = Some(Choice::Empty);
}
```

`request_focus()` takes effect from the next frame, and `Ctrl+N` and `Enter` do not arrive in the
same frame, so the very first `Enter` already sees the focus. The flag is cleared once: `Tab` and
clicks then manage the focus themselves, and the window does not “grab” it every frame.

5. The `Tab` order is the natural drawing order: templates (ScrollArea) → Empty Project →
   Browse… → Cancel. `Shift+Tab` goes back.

### 4.4. What happens after the choice

Nothing new:

1. `self.new_project_popup = false` :239 — the window is closed, `keys_taken()` is free again.
2. `Choice::Empty` → `self.guard(Pending::New, ctx)` :242.
3. `guard` :4702: if the project is clean — `proceed(Pending::New)` right away, the `new` command
   :4714–4721, the start page goes away (`reopened()`), autosave restarts.
4. If the project is dirty (or there are unsaved families) — the question :7939–7960. `Enter` has
   already been consumed by the window, so the question is not pressed by itself: the user chooses
   Save / Don't Save / Cancel. Cancel keeps the old project; the New Project window does not come
   back — exactly as with a click on Empty Project now.
5. `Browse…` still closes the window and opens the system dialog; `Enter` there belongs to the
   system, not to this window.

## 5. Behaviour by entry point

| Entry point | What happens |
|---|---|
| `Ctrl+N` | the New Project window opens; `Enter` → Empty Project |
| File > New > Project | the same (`lib.rs` :5174–5175) |
| New Project on the start page | the same (`start.rs` :266); after the choice the start page makes way for the project |
| The `"new"` action (`shortcuts.rs` :2759) | the same |
| `Ctrl+N` with the window already open | ignored: the window takes the keys |
| `Esc` with the window open | Cancel; the tool behind the window is neither cancelled nor changed |
| The window's close cross | Cancel |
| Click on the dimmed background | nothing |
| Click on a template / Empty / Browse / Cancel | as now, unchanged |

## 6. Keyboard and focus

| Input | Action |
|---|---|
| `Enter`, focus on none of the window's buttons | **Empty Project** |
| `Enter`, focus on Empty Project | Empty Project |
| `Enter`, focus on a template | that template |
| `Enter`, focus on Browse… | the system `.bimt` dialog |
| `Enter`, focus on Cancel | Cancel |
| `Space` on a focused button | the same as `Enter` (egui behaviour; not disabled) |
| `Tab` / `Shift+Tab` | in drawing order: templates → Empty Project → Browse… → Cancel and back |
| `Esc` | Cancel (through `should_close()`), as now |
| Mouse | as now |

The focus is shown by the standard egui ring; we add no colours, frames or tooltips.
If the theme does not draw the ring, the behaviour does not depend on it: `Enter` is handled
explicitly.

## 7. Accessibility, i18n, performance

- **Accessibility.** Labels and roles (`Button`) do not change; `h.get_by_label("Empty Project")`
  and `press(&mut h, "Empty Project")` keep working. There are no new nodes: `Enter` is not a
  widget but a window key. No duplicate of the name “Empty Project” appears.
- **i18n.** There are no new strings, `cargo i18n update` is not needed. If a comment or a
  user-facing hint appears in the implementation — only `msg!`/`t()` and updated catalogues.
- **Performance.** Per frame one `bool` read is added in `keys_taken()` and one `consume_key` while
  the window is open; nothing while it is closed. The template list, `Templates` and
  `templates.json` are not touched.
- **Screenshots.** `templates_screenshots` (:200) with `BIMCRAFT_TEMPLATES_DUMP` will show the
  focus ring on Empty Project — this is an expected image change, not a test one.

## 8. What changes in the code

| File | Change |
|---|---|
| `crates/ui-egui/src/project_templates.rs` | `new_project()`: set `new_project_focus = true`. `new_project_window()`: clear the flag, `empty.request_focus()` on the first frame, after `should_close()` consume `Enter` and pick `Choice::Empty` when `choice.is_none()`. Labels, order and layout do not change; `ui.button(...)` stays |
| `crates/ui-egui/src/lib.rs` | field `new_project_focus: bool` next to `new_project_popup` :1148 and `false` in the initialization :2143; `new_project_popup` in `keys_taken()` :2891–2948 with a comment that the window takes the keys and `Enter` is its default button |
| `crates/ui-egui/src/tests/project_templates.rs` | new tests §10 |
| `docs/areas/desktop.md` | a paragraph about the window's keyboard (§11.1) |
| `crates/ui-egui/src/popup.rs` | **does not change**: no shared default button appears |
| `crates/ui-egui/src/start.rs`, `shortcuts.rs` | **do not change**: all entry points already go through `new_project()` |
| `crates/core/**` | **does not change** |
| `templates.json`, `settings.json`, `.bimc` | **do not change** |

Constraints:

- `new_project_focus` is cleared only on the window's first frame, otherwise `Tab` could not leave
  Empty Project.
- `Enter` is consumed **before** `let Some(choice) = choice else { return };`, so that the choice
  and the consumption happen in one frame and the key does not “live on” into the next dialog.
- If the window is already closed (`new_project_popup == false`), `new_project_window` returns
  immediately (:190–192) and consumes nothing.

## 9. Errors and edge cases

| Case | Behaviour |
|---|---|
| The template list is empty | `Enter` → Empty Project, not Browse… |
| There is one template in the list | `Enter` → Empty Project, not that template |
| The focus was in a Properties/Options Bar field | when the window opens the focus moves to Empty Project; typing and `Enter` do not edit the field behind the window |
| The project is dirty | `Enter` → the “Save changes…?” question; `Enter` does not press it; Save / Don't Save / Cancel work as now |
| Unsaved families | `guard` asks about them first (existing behaviour); `Enter` does not answer for the user |
| Opening from the start page | the project is clean — an empty project straight away, the start page is hidden; no errors |
| `Esc` with an active tool | only the window closes; the tool and its unfinished chain stay as they were (before this change `Esc` could go to the tool) |
| `Ctrl+N` with the window open | ignored; the window and the focus are not reset |
| A held `Enter` (OS auto-repeat) | the window closes on the first press; the repeats after closing are ordinary window `Enter`s, no panic and no second “new” |
| `Enter` and `Esc` in one frame | Cancel: `should_close()` is handled before `Enter` |
| The system Browse… dialog is open | the window is already closed; `Enter` belongs to the system |
| The window opened on top of another modal | impossible: the other modals are in `keys_taken()`, and `Ctrl+N` and the menu do not fire behind them |
| A template vanished from disk | as now: a message and removal from the list (`open_template` :170–179) |

## 10. Test plan

All tests — in `crates/ui-egui/src/tests/project_templates.rs`, next to the existing ones.
They are written before the code (the project rule), but are run only on request. The helpers
already exist: `with_templates`, `template`, `dont_save` :40, `walls`, `press`, `key`
(`tests.rs` :339), `app(BOX)`, `tool`, `click`, `P2`, `show_start_page`.

### 10.1. `Enter` from `Ctrl+N`

```rust
#[test]
fn enter_starts_an_empty_project_from_the_new_project_popup() {
    let dir = tempfile::tempdir().unwrap();
    let mut h = with_templates(dir.path(), &[]);
    h.key_press_modifiers(Modifiers::COMMAND, Key::N);
    h.run();
    h.get_by_label("Empty Project");
    key(&mut h, Key::Enter);
    dont_save(&mut h);
    assert!(h.query_by_label("Start from a template").is_none(), "the popup is gone");
    assert!(walls(&h).is_empty());
    assert_eq!(h.state().session.path, None);
}
```

### 10.2. `Enter` does not take the first template

```rust
#[test]
fn enter_takes_the_empty_project_and_not_the_first_template() {
    let dir = tempfile::tempdir().unwrap();
    let office = template(dir.path(), "Office.bimt", 2);
    let mut h = with_templates(dir.path(), &[&office]);
    h.key_press_modifiers(Modifiers::COMMAND, Key::N);
    h.run();
    key(&mut h, Key::Enter);
    dont_save(&mut h);
    assert!(walls(&h).is_empty(), "Empty Project, not the two walls of Office.bimt");
    assert_eq!(h.state().session.path, None);
}
```

### 10.3. A focused button wins

```rust
#[test]
fn a_button_with_the_focus_wins_over_the_default() {
    let dir = tempfile::tempdir().unwrap();
    let office = template(dir.path(), "Office.bimt", 2);
    let mut h = with_templates(dir.path(), &[&office]);
    h.key_press_modifiers(Modifiers::COMMAND, Key::N);
    h.run();
    // Cancel focused: Enter cancels, and the project stays as it was.
    h.get_by_label("Cancel").focus();
    h.run();
    key(&mut h, Key::Enter);
    assert!(h.query_by_label("Start from a template").is_none());
    // The template focused: Enter opens it, not the empty project.
    h.key_press_modifiers(Modifiers::COMMAND, Key::N);
    h.run();
    h.get_by_label("Office.bimt").focus();
    h.run();
    key(&mut h, Key::Enter);
    dont_save(&mut h);
    assert_eq!(walls(&h).len(), 2);
    assert_eq!(h.state().session.path, None);
}
```

### 10.4. `Enter` does not reach the tool behind the window

```rust
#[test]
fn enter_in_the_popup_does_not_finish_the_wall_chain_behind_it() {
    let mut h = app(BOX);
    tool(&mut h, "Wall");
    click(&mut h, P2(1000.0, 1000.0));
    click(&mut h, P2(3000.0, 1000.0));
    let n = walls(&h).len();
    h.key_press_modifiers(Modifiers::COMMAND, Key::N);
    h.run();
    key(&mut h, Key::Enter);
    // The project's changes are asked about first; the chain behind the popup is open still.
    h.get_by_label("Don't Save");
    assert_eq!(walls(&h).len(), n, "Enter did not finish the chain");
    press(&mut h, "Don't Save");
    assert!(walls(&h).is_empty());
}
```

### 10.5. The start page

```rust
#[test]
fn enter_on_the_start_pages_new_project_starts_an_empty_project() {
    let dir = tempfile::tempdir().unwrap();
    let mut h = with_templates(dir.path(), &[]);
    h.state_mut().show_start_page();
    h.run();
    press(&mut h, "New Project");
    key(&mut h, Key::Enter);
    dont_save(&mut h);
    assert!(!h.state().home.shown, "the start page made way for the project");
    assert!(walls(&h).is_empty());
    assert_eq!(h.state().session.path, None);
}
```

### 10.6. `Esc`, the close cross and a repeated `Ctrl+N`

- `Esc` with the window open closes it and does not change the project; a repeated `Ctrl+N` after
  that opens the window again.
- `Ctrl+N` twice in a row with the window open does not reopen it: `Enter` still picks Empty
  Project once.
- A click on the dimmed background does not close the window (existing `egui::Modal` behaviour).

### 10.7. Existing tests

`new_lists_the_templates_and_one_picked_is_a_new_project_with_no_file` :47 and the rest do not
change: they click on labels, and the labels, roles and the `clicked()` handler are the same.
`templates_screenshots` :200 with `BIMCRAFT_TEMPLATES_DUMP` will show the focus ring on Empty
Project; there is no comparison with a reference in the test.

### 10.8. What to run (on a separate request)

```sh
cargo test -p bimcraft-ui-egui project_templates
cargo test -p bimcraft-ui-egui enter_
cargo test -p bimcraft-ui-egui new_lists_the_templates
```

Plus the project's usual gates: `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`,
`cargo test --workspace` — according to the repository rules and only on request.

## 11. Documentation and acceptance criteria

### 11.1. Documentation

- `docs/areas/desktop.md`, the Project templates section (:974–996), after the paragraph about the
  window's contents: “The popup takes the keyboard while it is open: Empty Project is its default
  button and is focused when the popup opens, so Enter starts an empty project; Tab and Shift+Tab
  move to the templates, Browse… and Cancel, and Enter activates the one focused; Escape cancels.
  No window shortcut acts behind it.”
- `crates/ui-egui/CLAUDE.md`: do not change the module map — there are no new modules.
- `docs/areas/shortcuts.md`: unchanged (`Enter` is reserved already).
- `crates/core/CLAUDE.md`: unchanged.

### 11.2. Acceptance criteria

- [ ] `Ctrl+N` → the New Project window → `Enter` creates an empty project (not a single element,
      `session.path == None`), like a click on Empty Project.
- [ ] `Enter` does not pick the first template and does not open Browse…, even if there are
      templates.
- [ ] `Enter` works from File > New > Project, from the start page and from the `"new"` action.
- [ ] With the window open, `Enter` does not finish the wall chain, does not place the typed
      length, does not end a 3D measurement and does not change the model before the choice at all.
- [ ] `new_project_popup` is in `keys_taken()`; a repeated `Ctrl+N` with the window open is
      ignored; after closing, the shortcuts work again.
- [ ] On opening the focus is on Empty Project; `Tab`/`Shift+Tab` move over the buttons; `Enter`
      on a template opens the template, on Browse… — the system dialog, on Cancel — cancels.
- [ ] `Esc`, the close cross and a click on the background behave as before; `Esc` no longer goes
      to the tool behind the window.
- [ ] With unsaved changes `Enter` leads to the same “Save changes…?” question as a click; the
      question itself is not pressed by `Enter`.
- [ ] One `Enter` — one action; auto-repeat does not create a second project.
- [ ] Button labels, roles and order are unchanged; there are no new accessibility nodes or new
      strings.
- [ ] `popup.rs`, `start.rs`, `shortcuts.rs`, `crates/core/**`, `templates.json`, `settings.json`
      are not changed; `FORMAT` is not bumped.
- [ ] There are no new dependencies and no `unsafe`.
- [ ] The tests of §10 are written (running them is a separate request); `check`, `build`,
      `clippy`, `fmt --check`, `i18n check` are green.
- [ ] The documentation of §11.1 is updated.

## 12. Risks and questions

| Risk / question | Answer |
|---|---|
| Double firing: a focused button and our `Enter` | `choice.is_none()`: the button sets the choice inside drawing, the handler does not overwrite it; `guard` is called once |
| `Enter` “leaks” into the next dialog | the key is consumed by `consume_key` in the same frame, before the choice is parsed; the save question does not see it |
| The focus is grabbed every frame and `Tab` stops working | the `new_project_focus` flag is cleared on the first frame; after that `Tab` and clicks manage the focus |
| The field behind the window keeps receiving typing | `request_focus()` on Empty moves the focus into the window; `keys_taken()` disables the window shortcuts |
| `keys_taken()` is too broad: Undo does not work while the window is open | it is a modal window; after closing everything returns. The other dialogs in `keys_taken()` behave the same |
| `Esc` used to cancel both the tool and the window | now only the window is cancelled — the correct behaviour of a modal dialog; the tool stays as it was |
| The egui version does not activate a focused button with `Enter` | the explicit handler still picks Empty Project; `Tab` + `Enter` navigation over the buttons is a §2.5 requirement, checked by the §10.3 test |
| The window screenshots changed because of the focus ring | there are no reference images in the tests; images are written only with `BIMCRAFT_TEMPLATES_DUMP` |
| Is `Space` needed as a choice | this is egui behaviour for a focused button; we neither add nor forbid it separately |
| Is `Enter` = Save needed in the save question | no: the save question is outside the task, its buttons stay as they are |

## Appendix A. What the user sees

1. The user presses `Ctrl+N`. The **New Project** window appears; the **Empty Project** button has
   the normal focus ring.
2. The user presses `Enter`. The window closes; if the project was clean — an empty project opens
   straight away. If there were unsaved changes — the familiar “Save changes to …?” question
   appears.
3. If the user wants a template, they press `Tab` (the focus moves to the template list),
   `Shift+Tab` or click; `Enter` on the chosen button opens exactly that one.
4. `Esc` or the close cross close the window without a new project; a click on the dimmed
   background does nothing. While the window is open, no tool behind it fires.
