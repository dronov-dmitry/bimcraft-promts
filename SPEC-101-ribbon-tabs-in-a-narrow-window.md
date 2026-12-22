# SPEC-101. BIMCraft: access to all tabs of the top ribbon in a narrow window (scrolling, arrows and a hidden-tabs menu)

- **Number:** SPEC-101
- **Date:** 2026-12-20
- **Status:** draft, implementation required
- **Task type:** UI / ribbon navigation (egui, Rev profile)
- **Base version:** BIMCraft 1.0.0-pre.1 (`BIMCraft-078`)

## 1. The request and the current state

The top Revit-like ribbon must stay usable at any window width: when the window becomes narrower than the
total width of the tabs and some tabs go beyond the right edge, **every** tab (built-in, plugin, contextual)
must still be reachable and selectable. Currently this is practically impossible/unobvious.

What already exists in the code (`BIMCraft-078`):

- `crates/ui-egui/src/lib.rs::ribbon` (~6022–6066): the tab row is wrapped in
  `ScrollArea::horizontal().id_salt("ribbon-tabs").max_width(room)`, where
  `room = ui.available_width() - 32.0`; inside `ui.horizontal` are drawn:
  the built-in tabs `TABS` (~2209), then plugin tabs `Tab::Plugin(i)`, then the contextual tab
  `Tab::Context` (if `self.context()` exists).
- `scroll_bar_visibility(ScrollBarVisibility::AlwaysHidden)` — the scrollbar is always hidden.
- When the active tab changes (`tab_key(self.tab)` changed) the active tab is scrolled into view via
  `r.scroll_to_me(None)` (~6030–6046, 6054, 6061), but this works only for a programmatically selected tab,
  it does not let the user see and select the hidden ones.
- To the right of the row, in `ui.with_layout(Layout::right_to_left(...))` (~6067–6082), is the ribbon collapse
  button (`ribbon_min` / `fold_ribbon`), and with `editing_tools` a `Done` button.
- The horizontal wheel over the row technically works in the egui `ScrollArea`; `docs/areas/desktop.md` (~895) says so:
  "The ribbon's tab row scrolls sideways with the wheel in a window too narrow for it". But:
  - there is no visible sign at all that tabs are hidden and the row can be scrolled (the scrollbar is hidden, there are no arrows);
  - there is no menu listing the hidden tabs (unlike the view tabs row, which already has `•••` →
    `draw_fake_tab` ~2188 and a `Hidden tabs` menu);
  - there are no arrow buttons, no explicit handling of Shift+wheel/horizontal trackpad beyond the `ScrollArea` behaviour,
    and no keyboard navigation across hidden tabs;
  - when the window shrinks, the active tab may end up beyond the edge until it is re-selected; at the minimum window
    width (`window::MIN_SIZE`, 900×560) with plugins the tab row is certainly wider than the window.

Bottom line: the scrolling mechanism exists "inside", but the user cannot use it or guess about it, and some
tabs go beyond the right window edge and are unreachable with the mouse without knowing about the wheel.

## 2. Goals

1. **The ribbon stays a single line** (as in Revit): tabs are not wrapped onto a second line, the ribbon height
   does not change, the ribbon collapse button (`Minimize/Expand the Ribbon`) stays on the right and does not go beyond
   the edge.
2. **All tabs are reachable at any window width**, including the minimum 900×560 window and with many
   plugin tabs: the built-in `TABS`, all `Tab::Plugin(i)`, the contextual tab `Tab::Context`.
3. **Explicit visible overflow controls** (a proposal — see section 5):
   - scroll arrow buttons left/right at the edges of the tab row, when there are hidden tabs in that direction;
   - a `•••` button (hidden-tabs menu) with a list of all tabs that do not fit in the visible area, following
     the example of the view tabs row (`Hidden tabs`); selecting an item immediately makes the tab active and scrolls it
     into the visible area;
   - horizontal scrolling with the mouse wheel over the tab row (vertical wheel → horizontal while the row
     overflows), Shift+wheel, horizontal wheel/trackpad;
   - automatic scrolling to the active tab by any way of selecting it (click, shortcut, appearance of the
     contextual tab, adding a plugin tab, switching project/family) and when the window narrows/widens;
   - keyboard access: focusing a hidden tab (Tab/Shift+Tab) scrolls it into the visible area;
     Enter/Space activates it.
4. **A clear visual overflow hint**: at the row edge it is visible that there are more tabs (an arrow/menu/edge
   dimming), in all three themes (Light, Dark, Dark UI with Light Canvas). When all tabs fit, there are no
   extra arrows/menus/dimmings and the ribbon looks as before.
5. **Nothing breaks**: clicks on tabs, double click (collapse/expand the ribbon), window dragging,
   shortcuts, panels of the active tab, `ribbon_peek`, Edit Tools, the BIMCraft profile (Tools palette) and the view
   tabs row (its `•••`) work as before.

## 3. Non-goals

- Do not wrap tabs onto a second line and do not increase the ribbon height.
- Do not compress/clip tab names down to icons or an ellipsis: the names matter, and their length depends on the translation.
- Do not change the tab order (`TABS`, then plugins, then the contextual tab) and do not change the composition/behaviour of the tool
  panels inside a tab (`ribbon.rs`, `ribbon_panels`, `ribbon::tab`).
- Do not change the view/project tabs row (`view_tabs`, `draw_fake_tab`, `•••`) or the vertical tab rail in the
  BIMCraft profile (`tool_column`, `ScrollArea::vertical().id_salt("tool-rail")`) — they already solve their task.
- Do not change `window::MIN_SIZE` and do not require increasing the minimum window width.
- Do not save the tab row scroll position in `settings.json`, the project or presets: it is ephemeral window state.
- Do not add new core commands and do not change the model/project format.

## 4. User scenario and behaviour

### 4.1. When overflow appears

- The tab row measures the natural width of all tabs (as now, without compression) and compares it with the available
  width (`available_width` minus the space for the ribbon collapse button and the new overflow buttons).
- If all tabs fit:
  - the arrows and `•••` are not shown (or hidden), there is no horizontal scrolling, the offset is 0;
  - the ribbon look and behaviour do not differ from the current ones.
- If they do not fit:
  - the row scrolls horizontally; on the left/right the arrows are shown if there are hidden tabs
    in the corresponding direction; at the right edge (before the collapse button) `•••` with a list of hidden tabs
    is available.

### 4.2. Scroll arrows

- The left arrow `‹` — at the left edge of the row; the right `›` — at the right edge of the row (before the ribbon collapse
  button / the `•••` button; agree the order so that all elements fit and do not overlap).
- An arrow is active only if there is hidden content in its direction (at the row start the left one is inactive/hidden,
  at the end — the right one).
- Clicking an arrow scrolls the row by one tab in that direction (to the nearest hidden tab, so that it is
  fully visible; if the tab is wider than the visible area — by ~80 % of the row width). Pressing again
  continues scrolling; holding the mouse may repeat the step (not required, but convenient).
- After scrolling with the arrows the active tab does not change; only the visible part of the row changes.
- The arrows have accessible names and tooltips (via `msg!`/`t`): e.g. `Scroll tabs left` / `Scroll tabs right`.

### 4.3. The hidden-tabs menu `•••`

- The `•••` button (following `draw_fake_tab` of the views row, but for the ribbon) is shown when there is at least one
  tab not fully visible/not fitting in the visible area of the row.
- The tooltip is `Hidden tabs` (a localizable string, as in the views row).
- Clicking opens a menu with a list of all tabs that do not fit in the current visible area, in row
  order (built-in, plugins, contextual). Items are tab names (built-in ones translated as in `tab_button`,
  plugin names as in the manifest, not translated).
- Clicking an item: the tab becomes active (`self.tab = tab`; for double click/selection logic —
  `ribbon_tab`-compatible: reset/set `ribbon_peek` when the ribbon is collapsed), the row scrolls so that
  the tab is fully visible, the menu closes. The panels of the selected tab are drawn as usual.
- If a tab becomes visible after scrolling, it disappears from the hidden list (the list can be built by the fact
  of the tab being outside the visible area on the current frame or by the scroll range).

### 4.4. Mouse wheel and trackpad

- When the cursor is over the tab row and the row overflows:
  - an ordinary vertical mouse wheel scrolls the row **horizontally** (right when scrolling down, left when
    scrolling up); the event must not simultaneously scroll/zoom the view under the ribbon;
  - `Shift`+wheel — horizontal scrolling (both ways);
  - horizontal wheel/trackpad gesture (`delta.x`) — horizontal scrolling directly;
  - if the row is already at the extreme position, further scrolling in that direction does nothing (and, preferably,
    does not "fall through" into the view under the ribbon).
- When the row does not overflow, the wheel behaves as before (it scrolls nothing on the ribbon).
- Wheel scrolling does not change the active tab.

### 4.5. Active tab and window resizing

- When a tab is selected by any means (click, shortcut, `ribbon_peek`, appearance of the contextual tab, selection in
  the hidden tabs menu, opening/switching a project or family, adding a plugin tab) the active
  tab is guaranteed to be in the visible area of the row (a minimal scroll, not necessarily centred).
- When the window width shrinks, the row keeps the active tab visible (if it is still reachable) or at least does not
  break the layout; when it grows and all tabs fit, the offset resets to 0.
- Switching tabs does not reset an arbitrary scroll position if the new active tab is already visible.

### 4.6. Keyboard and accessibility

- The arrow buttons and `•••` are ordinary egui buttons with `widget_info`/tooltips, accessible from the keyboard.
- When moving focus across tabs with the `Tab` key (and `Shift+Tab`), a hidden tab that receives focus
  is scrolled into the visible area; `Enter`/`Space` activates it.
- The tab row must not "eat" focus from other controls (the collapse button, `Done` with Edit Tools, tool panels).

## 5. Proposed solution and considered options

### 5.1. Recommended option

**One line + horizontal scrolling with visible access means:**

1. Keep `ScrollArea::horizontal` (or an equivalent with a controlled `scroll_offset`) for the tab row.
2. Add to the ribbon line visible `‹` and `›` buttons (appearing only on overflow; active/inactive state
   according to edge reachability) and a `•••` button with a list of hidden tabs.
3. Explicitly handle wheel scrolling (vertical → horizontal, Shift+wheel, horizontal trackpad) and
   consume the event if it was used by the row.
4. Scroll to the active/focused tab on any selection and on width changes; reset the
   offset when everything fits.
5. Account for the width of the overflow buttons when computing `room`, so that the ribbon collapse button always
   stays visible and clickable even in the narrowest window.

### 5.2. Why not the other options

- **Only a hidden `ScrollArea` + wheel (as now)** — unsuitable: the user does not see that there are hidden
  tabs and cannot get to them without guessing about the wheel; on some devices/settings the wheel may not
  give horizontal scrolling.
- **Wrapping tabs onto a second line** — breaks the Revit-like look and ribbon height, shifts the tool panels and
  the view on every window narrowing; rejected.
- **Compressing tabs, icons without labels, clipping names with an ellipsis** — tab names become
  unreadable (especially with translations and plugins); rejected.
- **Only a `•••` menu without scrolling** — works, but slower access (two clicks per tab) and no overview
  of neighbouring tabs; we keep it as a supplement to scrolling, not as the only mechanism.
- **Wheel/arrows without auto-scrolling of the active tab** — a tab selected by a shortcut or an appeared contextual
  tab stays invisible; rejected.

## 6. Where to look in the code

- `crates/ui-egui/src/lib.rs`:
  - `BimApp::ribbon` (~6022) — the whole tab row, `room`, `ScrollArea::horizontal`, `scroll_to_me`,
    computing `changed` from `UiId::unique("ribbon-tab-seen")`, tabs `TABS` + plugins + `Tab::Context`,
    the ribbon collapse button on the right (`ribbon_min`, `fold_ribbon`), the `Done` button with `editing_tools`.
  - `BimApp::ribbon_tab` (~6097), `BimApp::fold_ribbon` (~6106), `BimApp::ribbon_peek` (~6112) — tab selection,
    double click, collapsed ribbon; agree the selection logic from the hidden-tabs menu with them.
  - `tab_key` (~515–540), `TABS` (~2209), the `Plugin`/`Context` variants of `Tab` (~496–520).
  - `tab_button` / `tab_button_tinted` (~2058–2103) — tab sizes and drawing (the name width can be
    used to compute the scroll step and the hidden list).
  - `draw_fake_tab` (~2188) — the existing example of the `Hidden tabs` menu for the view tabs row.
- `crates/ui-egui/src/style.rs` — colours/icons of the arrows and `•••` for the three themes; `Icon` (`icons.rs`) if
  a new arrow icon is needed (or draw a chevron as elsewhere).
- `crates/ui-egui/src/lang.rs`, `translations/ui/*.po` — new strings (`Scroll tabs left`, `Scroll tabs right`,
  clarifications of `Hidden tabs` if needed already exist); after edits `cargo i18n update` / `cargo i18n check`.
- `crates/ui-egui/src/ribbon.rs` — the tab's tool panels (do not change unless required).
- `crates/ui-egui/src/tests.rs`, `crates/ui-egui/src/tests/dock.rs` (~225–300 — tests of the collapsed ribbon and
  saving `ribbon_minimized`), `crates/ui-egui/src/tests/smallest.rs` — tests of the minimum window and the ribbon.
- `docs/areas/desktop.md` (~895 and ~955) — the description of the ribbon tab row behaviour and the minimum window; update
  after implementation.

## 7. Acceptance criteria

| # | Action | Expectation |
| --- | --- | --- |
| 1 | Narrow the window so that the tabs do not fit (including 900×560, with several plugins) | The row stays one line; overflow arrows and/or `•••` are visible; the ribbon collapse button stays on the right and is clickable |
| 2 | Press the right arrow several times to the end of the row | The row scrolls right; all tabs open up to the last one (including plugins and the contextual one); at the end the right arrow is inactive/hidden, the left one is active |
| 3 | Open `•••` and select a tab that was beyond the right edge (e.g. `Manage`, a plugin, `Modify`) | The tab becomes active, its panels are shown, the row is scrolled to it; the menu is closed |
| 4 | Hover the cursor over the tab row and turn the ordinary mouse wheel down/up | The row scrolls right/left; the view under the ribbon is not zoomed/scrolled; the active tab does not change |
| 5 | Shift+wheel and a horizontal trackpad/wheel over the row | The row scrolls horizontally both ways |
| 6 | Select a tab by shortcut/click/via the appearance of the contextual tab in a narrow window | The active tab is fully visible in the row (the row scrolls if needed) |
| 7 | Shrink the window, then widen it back to a width where all tabs fit | When shrinking the active tab stays visible; at sufficient width the offset resets, the arrows/`•••`/dimming disappear, the look is as before |
| 8 | When all tabs fit | No arrows, `•••`, extra padding or dimming; the wheel over the row scrolls nothing; click/double-click behaviour as before |
| 9 | Keyboard: Tab to a hidden tab, Enter/Space; focus on the arrows and `•••` | The focused tab is scrolled into the visible area and activated; the buttons have accessible names/tooltips |
| 10 | All three themes (Light, Dark, Dark UI with Light Canvas) and the Rev profile; the BIMCraft profile | The arrows/menu are readable and do not blend into the background; the Tools palette and the view tabs row are unchanged |
| 11 | The minimum window 900×560 (`tests/smallest.rs`) | Nothing overlaps or goes beyond the edge: the tab row, the collapse button, the tool panels, the Options Bar |
| 12 | Interface strings | New labels/tooltips go through `msg!`/`t`, are present in `translations/ui/*.po`, `cargo i18n check` passes |

### Tests (mandatory)

1. **UI test "in a narrow window all tabs are reachable with the arrows"** (`crates/ui-egui/src/tests/`, e.g. a new
   `tests/ribbon.rs` or in `tests/dock.rs`): `app(...)` with a narrow viewport (a width at which the last
   tabs are hidden); check that the right arrow is present, click it to the end, then press the `Manage` / `View` tab
   and make sure `h.state().tab` changed and the tab panel is drawn. Symmetrically check the left arrow
   after scrolling right.
2. **UI test "the hidden-tabs menu"**: in a narrow window open `•••`, make sure the list contains a hidden
   tab (and a plugin tab if present), press it — `tab` changed, the tab is visible, the menu is closed.
3. **UI test "the wheel scrolls the tab row horizontally"**: send `Event::MouseWheel`/a scroll with
   the cursor over the row; check that the row offset changed along X and the active tab did not change; check
   Shift+wheel and the horizontal delta; check that with a non-overflowing row there is no scrolling.
4. **UI test "the active tab is scrolled into the visible area"**: in a narrow window select the last tab
   (by shortcut or through the state/menu) — its rectangle is fully inside the visible area of the row; after
   widening the window to full width the offset is 0 and the overflow elements are absent.
5. **UI keyboard test**: `Tab` to a hidden tab scrolls it into the visible area; `Enter`/`Space`
   activates it.
6. **Regression**: the existing `dock` tests (collapsed ribbon, `ribbon_minimized` in `settings.json`),
   `smallest` (minimum window), the view tabs row tests with `•••` and the tab shortcut tests pass without changing
   expectations; a double click on a tab still collapses/expands the ribbon.

## 8. Notes

- The problem manifests only in the **Rev** profile (the ribbon with tabs). In the **BIMCraft** profile the tabs are
  a vertical rail in the Tools palette, which already scrolls (`tool_column`, `ScrollArea::vertical`) —
  do not touch it.
- It is important not to break the already existing auto-scroll of the active tab (`UiId::unique("ribbon-tab-seen")` and
  `changed`) and `ribbon_peek` for the collapsed ribbon: selection from `•••` must behave like an ordinary tab selection,
  and with the ribbon collapsed — show the panels under the tabs (`ribbon_peek`) without opening them permanently.
- During implementation check the live window at the narrowest size (900×560) with several plugins: the arrows/menu
  must not overlap the ribbon collapse button or the title/Quick Access Toolbar.
