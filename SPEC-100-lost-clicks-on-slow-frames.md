# SPEC-078.15. BIMCraft: lost clicks and "unresponsiveness" on slow frames (software rendering): the first click on Close does not work

- **Number:** SPEC-078.15
- **Date:** 2026-12-20
- **Status:** draft, implementation required
- **Task type:** UI / input / frame pacing (egui, software rendering)
- **Base version:** BIMCraft 1.0.0-pre.1 (`BIMCraft-078`)

## 1. The problem

After a plugin script runs ("BIMCraft Scripts", e.g. `01. Project report`) a modal report window opens
(`plugin_report_window`, buttons **Close** / **Copy**). The first click on **Close** does not close the window; one
has to click several times before it finally closes. A similar behaviour occurs with other buttons and tabs: the click
visually "presses" (a focus frame appears) but the action is not executed. The application meanwhile looks
"frozen": the response to hover/click comes after about a second, the window cannot be "moved".

This is **not a hang and not a deadlock**: the process is alive, the main thread sleeps in `ep_poll`, the
`plugin-call`/`control-agent` threads are idle; the picture is repainted on pointer events. The cause is a combination
of three mechanisms:

1. **On this machine BIMCraft draws in software.** In `~/.config/bimcraft/bimcraft.log`:
   `drawing on the processor: the graphics card is reached through wgpu's OpenGL backend only (NVC1), which draws
   the interface's letters wrongly`. The window goes through `crates/ui-egui/src/software/window.rs` (egui-winit +
   softbuffer, `Renderer::Processor`).
2. **The pacer stretches frames.** On the software adapter `Pacer` (`crates/ui-egui/src/pacing.rs`) after each frame
   waits `cost / BUDGET` (`BUDGET = 0.5`, i.e. ~doubling) with the cap `MAX_WAIT = 1000 ms`. At the same time
   `Pacer::every_for` measures `took = now - last`, where `last` is the planned start of the previous frame
   **together with the wait**, not the real frame cost; because of this the `cost` estimate grows with positive
   feedback (EMA +30 % per frame) until it hits `PAUSE = 1500 ms` / `MAX_WAIT`. Measured on the live window: the
   interval between frames is **≈ 0.83–0.87 s** (sometimes ~0.39 s right after idling).
3. **`BimApp::pace` spreads press and release across different frames, and egui considers such a click a "long
   press".** `crates/ui-egui/src/lib.rs::pace` (`BimApp::pace`, ~line 9718) finds the **first** `PointerButton` event
   in the batch and moves everything after it (including the button release) into `self.held` — the next frame. As a
   result `PointerButton { pressed: true }` lands in frame N, and `PointerButton { pressed: false }` in frame N+1.
   `RawInput.time` in egui-winit is `start_time.elapsed()` at frame start, so the time difference between press and
   release equals the frame interval ≈ 0.85 s. In egui 0.38 `InputOptions::max_click_duration = 0.8 s`; in
   `PointerState::could_any_button_be_click()` with `time - press_start_time > max_click_duration` it returns
   `false`, no `click` is formed, and the button's `Response::clicked()` is `false`. The focus frame remains:
   egui focuses the pressed widget already on press, so it seems the "button was pressed" but the handler is not
   called.

Confirmed on the live window with synthetic press/release: a click on a row/Run/tab gave only a focus frame without
an action; with a frame interval < 0.8 s (sometimes ~0.39 s) the click worked — hence "clicked a few times and it
finally pressed". Bottom line: any single click (Close in the plugin report, dialog buttons, Run, tabs, menus,
headers, etc.) on a frame longer than `max_click_duration` is lost; on fast rendering (16 ms) the problem does not
manifest.

## 2. Goals

1. **A click always reaches the widget** regardless of the frame duration and software rendering: the press and
   release of one click must not "expire" because of pacing/spreading across frames. The first click on **Close** in
   the plugin report closes the window; Run starts the script on the first click; tabs/menus/buttons work on the
   first click.
2. **Remove the artificial input delay on software rendering:** the frame in which pointer/keyboard events arrived
   (at least `PointerButton`, and also movement/a click on a menu/dialog) must not wait the full pacer interval; the
   response to a click must be no worse than one real render pass.
3. **Fix the frame cost estimate in `Pacer`:** `cost` is the time of the render pass/logic of the frame itself, not
   the interval "start of the previous frame + wait → start of the next one"; eliminate the positive feedback of the
   interval growth. On the software adapter the interval must be predictable
   (`≈ max(2 × real frame cost, the user's limit)`), without winding up to `MAX_WAIT`/`PAUSE`.
4. **Preserve the meaning of `BimApp::pace`:** a click must be determined by the press position and the widget under
   it (as intended: egui takes the position and hit test from the last pointer position in the frame; fast drawing
   with movement between frames must not click "in another place"; two clicks in one frame must not collapse into
   one). Spreading press/release across frames is kept only if it does not break the click; acceptable options are
   either (a) not cutting a release off from its press when there is no movement beyond `max_click_dist` between
   them, or (b) guaranteeing coverage of the frame difference by an acceptable click duration (see item 5), or both.
5. **Reconcile `max_click_duration` with the real frame rate:** on the software adapter/with slow frames
   `InputOptions::max_click_duration` must be no less than the actual interval between frames with a margin
   (e.g. `max(0.8, 2.5 × max(frame interval, frame cost))`, with a reasonable upper limit), or the click must not be
   split across different frames. The setting is applied in `BimApp` (via `ctx.options_mut`) and does not break
   drag/long-press/double clicks on fast rendering.
6. **The behaviour does not break what exists:**
   - on GPU/fast rendering the click latency does not grow (no more than the previous one frame);
   - drag, double click, click with movement (flick) in drawing, context menus, text input in fields,
     scrolling work as before;
   - `pace` still holds back events after press/release so as not to click "in the wrong place" with fast movement;
   - the user's frame rate limit (`Settings > Performance`, `Limit`) and monitor vsync are respected;
   - the plugin report and other modal windows (`popup::Modal`, `plugin_report_window`, `plugin_dialog_window`,
     `report_window`, `run_script_window`, etc.) close on the first click on Close/×/Escape;
   - the **Markdown message from the report** (the plugin report dialog with `ReportFormat::Markdown`, in egui and
     Rune), in addition to the **Close** button and the **×**, closes when pressing **Esc** — on the first press,
     including on a slow software frame when the interval between frames exceeds `max_click_duration`.

## 3. Non-goals

- Do not disable software rendering or change the adapter choice (`software::choose`, `pacing::software`).
- Do not update egui/eframe and do not patch `vendor/` without a separate task.
- Do not rewrite `plugin_report_window`/`popup::Modal` for the specific Close button — the fix is general for input.
- Do not optimize the drawing speed of the plan/fonts themselves (that is a separate performance task); here it is
  click correctness and removing the extra input delay/pacer wind-up.

## 4. Where to look in the code

- `crates/ui-egui/src/lib.rs`:
  - `BimApp::pace` (~9718) — cutting the event batch after the first `PointerButton`; `self.held`.
  - `BimApp::show_with_parent` (~3118) — `if !self.held.is_empty() { ctx.request_repaint(); }`.
  - `BimApp::input_hook` (~9830) — the `pace` call, `forwarded`, in-flight filtering.
  - `BimApp::pace_frame` (~9749) — `pacer.every_for`, `pacer.wait`, `std::thread::sleep(wait)` at the start of the frame
    (`logic_on`); a "frame has input" flag must be passed here too / no sleep on a frame with a click.
- `crates/ui-egui/src/pacing.rs`:
  - `Pacer::every_for` (~211) and `Pacer::wait` (~232): `took = now - last` is counted from the planned start of
    the previous frame (including the wait) — the real frame cost and the pause must be separated; verify that
    `cost`/`every` do not grow by themselves with a constant frame cost.
  - `BUDGET = 0.5`, `MAX_WAIT = 1000 ms`, `PAUSE = 1500 ms`, `Limit`.
- `crates/ui-egui/src/software/window.rs`: `Runner::frame` (~198) — `take_egui_input` (frame time), `input_hook`,
  `logic_on` + `show`; `about_to_wait`/`Wake` — scheduling the next frame.
- `vendor/egui-winit/src/lib.rs`: `take_egui_input` (`time = start_time.elapsed()`), `on_window_event`
  (`MouseInput` → `repaint = true`).
- egui 0.38.1: `InputOptions::max_click_duration` (default 0.8 s), `PointerState::could_any_button_be_click`,
  `interaction::interact` (a click on `potential_click_id` at release time).
- `crates/ui-egui/src/plugins.rs::plugin_report_window` (~828) — the report window with Close (a particular case of
  the manifestation), and the Esc handling for the report's Markdown message.
- `crates/ui-rune/src/discipline/report.rs` — the `report::Report` dialog in the Rune frontend (a Markdown report,
  Save/Copy/Close buttons; it must also close on Esc).
- `crates/ui-egui/src/tests.rs` — `deliver`, `flick`, `app_at`, `press`; the egui-kittest simulation step (`0.25 s` by
  default) and the comment about `max_click_duration = 0.8 s` (~line 129).

## 5. Proposed solution (at the implementer's discretion, preserving the goals)

1. **Pacer:**
   - Store the real frame cost (time from pass start to the end of drawing/presentation), not the interval
     between planned starts; compute `wait` from the real end/start so that the steady-state period is
     `≈ max(cost / BUDGET, user limit, monitor)` without `cost` growing from its own wait.
   - On a frame where the input contains `PointerButton` (and preferably any pointer event over an interactive
     element/keyboard), skip the pacer wait (or limit it to a small value) so as not to accumulate input delay;
     start the next frame after the held `held` without waiting.
   - Make sure `RawInput.time` in adjacent frames with press/release differs by less than the allowed click
     duration (see item 3), or that the release is delivered in the same frame as the press.
2. **Input:**
   - Fix `BimApp::pace`: do not split a single click without movement (press → release within `max_click_dist` and
     without intermediate clicks) across two frames; at the same time keep holding events after the release/second
     click and the correct press position for egui. Or, if the split is kept, set `InputOptions::max_click_duration`
     with a margin over the actual frame interval (dynamically, with an upper limit, e.g. 3–5 s, resetting to 0.8 s
     on fast rendering). A combination of both methods is allowed.
   - Make sure focus is set only together with a real click/as now, and `clicked()` fires on release and in the frame
     where the release was delayed by `pace`.
3. **Dialogs/buttons:** no separate change to `plugin_report_window` is required; verify that Close/×/Escape, Copy,
   Run, script list rows, tabs, menus and window dragging work on the first click on a slow software frame. Separately
   verify and, if needed, complete the closing of the **Markdown message from the report** on **Esc**: the
   `Key::Escape` event must reach the open report dialog in the same frame/without being lost because of pacing,
   and close it if that dialog is active; if the focus is in the system save dialog (**Save**), Esc closes the
   system dialog and does not close the report. The behaviour is the same in egui (`plugin_report_window`) and Rune
   (`discipline/report.rs`).

## 6. Acceptance criteria

| # | Action | Expectation |
| --- | --- | --- |
| 1 | On a machine with software rendering (frame interval ≥ 0.85 s): run a plugin script, wait for the report window, click **Close** once | The window closes on the first click; the action does not require repeated clicks |
| 2 | There: one click on **Run** of a script row in the plugin panel | The script starts on the first click, the report/result appears |
| 3 | There: one click on a ribbon tab, a menu item, a checkbox/field, a list row | The action is performed on the first click; a focus frame without an action is not the only response |
| 4 | There: hover/click on a button | The visual response (hover/active) and the execution arrive without ~1 s delay; the delay does not exceed a reasonable one frame + drawing |
| 5 | Fast rendering (GPU) / ordinary 60 fps | The click latency is no worse than before; drag, double click, flick drawing, context menus, text input work as before; `max_click_duration` does not interfere with clicks and does not turn a drag into a click |
| 6 | Pacer: a series of frames with a real cost of ~100 ms on the software adapter | The steady-state frame interval ≈ 2 × cost (within `Limit`/monitor), without growing to `MAX_WAIT`/`PAUSE`; after a pause > `PAUSE` the next frame runs without waiting |
| 7 | Modal windows: Close, × in the title, Escape; a click outside the window (on the dimming) does not close it (as now) | All closing methods work on the first press; the click on Close is not lost on a slow frame |
| 8 | Unit/UI tests (egui-kittest) | A test with a frame step ≥ 1.0 s and `deliver` (through `BimApp::pace`) opens the plugin report and closes it with one Close click; a `Pacer` test checks the absence of self-acceleration of `cost`/`every` and skipping the wait on a frame with input |
| 9 | Markdown message from the plugin report: open the report and press **Esc** (including on a slow software frame, interval ≥ 0.85 s) | The report closes on the first Esc press; the same in the Rune frontend; with the system Save dialog open, Esc closes only it and the report stays open |

### Tests (mandatory)

1. **UI test "the first click closes the report on a slow frame"** (`crates/ui-egui/src/tests/plugins.rs` or
   `tests.rs`): a harness with a `RawInput.time` step ≈ 1.0 s (e.g. `app_at(..., 1.0)` and manual time feeding),
   open `open_plugin_report(...)`, send press and release via `deliver` (like a real window: press and release
   may land in one frame, while `pace` spreads them across frames), run frames — `h.state().plugin_report.is_none()`.
   The test must fail on the current code (the click is lost, the report stays).
2. **UI test "click on Run/tab on a slow frame"**: with a step ≥ 1.0 s, a click on a plugin panel button/row and on
   a ribbon tab performs the action on the first click.
3. **Pacer unit test** (`pacing.rs`): with a constant real frame cost `c` (e.g. 100 ms), a series of frames
   does not increase `cost`/`every` monotonically; `wait` gives a period ~`c/BUDGET` (or `Limit`/monitor), not
   `cost + MAX_WAIT`; on a frame with input no waiting is performed (if this mechanism is chosen).
4. **Input regression tests**: the existing `pace`/`deliver`/`flick`, double click and drag tests keep
   passing without changing expectations; add a check that press+release of one click in one frame give exactly
   one click.
5. **UI test "Esc closes the Markdown report"**: open a plugin report with a Markdown message at a slow frame
   step (≥ 1.0 s), send `Key::Escape` via `deliver` (through `BimApp::pace`) — the report is closed
   (`h.state().plugin_report.is_none()`); a similar check for the Rune frontend
   (`crates/ui-rune/src/discipline/report.rs`); with the system Save dialog open, Esc closes the dialog
   and the report stays open.

## 7. Notes

- The user's observation "BimCraft stopped responding, I can't move it" is the same manifestation: the process has
  not hung (the main thread in `ep_poll`, the workers asleep), but because of software rendering frames take ~0.85 s,
  input lags and clicks are lost due to `max_click_duration`. After fixing pacing/input the window should feel
  responsive as far as the frame cost allows, and clicks should not be lost.
- On the live machine: `~/.config/bimcraft/bimcraft.log` contains a line about `drawn on the processor`;
  `ps -L -p <pid>` shows `bimcraft-paint-*` threads (software raster), `plugin-call` is absent when idle;
  the measured frame interval by hover highlight changes is ≈ 0.83–0.87 s.
