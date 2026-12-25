# SPEC-078.17. BIMCraft: extending the plugin modal `dialog` — the `tone` style and the `link` button in ABI 5

- **Status:** task
- **Date:** 2026-12-20
- **Host repository:** `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (in the working folder there is the `BIMCraft/` symlink; **read-only** for other projects).
- **Related spec:** `ТЗ-079.17-плагин-уведомление-о-лимите-бесплатных-запусков-и-переход-на-Pro.md` —
  the plugin that uses the extension for a nice Free limit notification and a button to go to the
  site to buy Pro.
- **Based on:** ABI 5 (SPEC-078.5), `host_id`/`host_binding`/`trusted_clock`/`plugin_failures`
  (SPEC-078.16), the existing `dialog` mechanism in `crates/plugin/src/answer.rs` and
  `crates/ui-egui/src/plugins.rs`.
- **Task type:** a backwards-compatible extension of the `dialog` response in ABI 5 without new
  WASM imports, without changing the plugin manifest and without raising the ABI.

---

## 0. Working rules

- Code, comments, error messages and UI strings are **English**; repository documentation is
  Russian (BIMCraft repository rules).
- **Do not run `cargo build`, `cargo test`, `cargo run`** without a direct request from the user.
  `cargo check`, `cargo clippy` (without `--all-targets`), `cargo fmt --check` are allowed; tests are
  written, running is by the user's command.
- Do not add new dependencies or new WASM imports; the ABI stays **5**.
- Do not break existing ABI 1–5 plugins and existing `dialog` responses (strings, forms, actions,
  `search`, `empty`, `Close`/Escape).
- Do not change the behaviour of the BIMCraft model and commands; the extension concerns only the
  plugin window.
- A link is opened **only by an explicit user click**; a plugin cannot open the browser itself and
  cannot execute an arbitrary OS command.

---

## 1. Goal and scenario

### 1.1. What must be achieved

Currently a plugin function can return:

```json
{
  "dialog": {
    "title": "…",
    "message": "…",
    "search": false,
    "empty": "…",
    "rows": []
  }
}
```

The host draws it as a modal window with a list of rows. For a limit notification (e.g. "the 20
free runs are used up, buy Pro") one needs not a list but a **nice information window** with:

1. a **tone/accent** (`tone`) — a visual distinction of warning/error/success/information (a
   coloured accent and an icon, accessible not only by colour);
2. a **link button** (`link`) — a prominent "Open / Buy Pro" button in the same window that opens
   the given `http(s)` URL in the system browser;
3. no empty list and no "No items" line if `rows` is empty.

An example of a future plugin response:

```json
{
  "dialog": {
    "title": "Free monthly runs used up",
    "message": "You have used 44 of 20 free script runs this calendar month. Upgrade to Pro for unlimited runs — your licence key stays the same.",
    "tone": "warning",
    "search": false,
    "rows": [],
    "link": {
      "url": "https://bimcraft-scripts.pages.dev/pricing",
      "label": "Buy Pro"
    }
  }
}
```

### 1.2. Scenario

1. The plugin returns a `dialog` with `tone` and `link` in the function response.
2. The host validates the response, remembers the tone and the link and opens the modal window.
3. The user sees the title, the message and the primary button labelled `label` (e.g. `Buy Pro`)
   and a `Close` button.
4. Clicking the link button opens the URL in the browser (`OpenUrl::new_tab`) and closes the
   window; the plugin is not called.
5. `Close`, Escape (when the search is empty) and the X close the window without opening the link
   and without calling the plugin.
6. If the plugin is old and does not send `tone`/`link` — the window looks and works as before. If
   the host is old and does not know the new fields, the plugin does not send them itself (it
   checks the capability in `host_info`), so the old host does not get the refusal
   `dialog has the field ... which it hasn't`.

---

## 2. Current state (facts)

- `crates/plugin/src/answer.rs`:
  - `DialogAnswer` contains `title`, `message`, `search`, `empty`, `rows`;
  - `DialogAnswer::from_json` rejects any unknown field (`dialog has the field ... which it hasn't`);
  - `MAX_DIALOG_TITLE = 200`, `MAX_DIALOG_MESSAGE = 4096`, `MAX_DIALOG_EMPTY = 400`,
    `MAX_LIST_ROWS = 2000`;
  - `ListAction` can call only a function of this same plugin, not a URL.
- `crates/ui-egui/src/plugins.rs`:
  - `apply_plugin_dialog` stores `PluginDialog { plugin, origin_panel, title, message, empty,
    search, rows, forms, … }`;
  - `plugin_dialog_window` draws `title`, `message` (a plain `Label`, selectable), the search when
    `search && rows.len() > 1`, rows/forms/actions, and a footer with `Close`;
  - if `rows` is empty, `empty` or `t("No items")` is shown — which is ugly for a notification;
  - `dialog.message` is drawn without Markdown and without links;
  - the footer has no link button; `OpenUrl` is used elsewhere (`markdown.rs`, `start.rs`,
    `updates.rs`).
- `crates/plugin/src/runtime.rs`: `host_info` already returns `plugin_dialogs: true`, `host_id`,
  `host_binding`, `trusted_clock`, `plugin_failures`, `now`, limits. There are no
  `dialog_links`/`dialog_tones` flags yet.
- `crates/plugin-sdk/src/lib.rs`: the ABI 5 documentation describes `dialog` and `host_info`, there
  are no new fields yet.
- `crates/plugin/src/manifest.rs`: `ICONS` —
  `code, script, settings, play, refresh, folder, report, list, table, document, search`.

---

## 3. Host requirements

### 3.1. The `dialog` format: new optional fields

Extend `DialogAnswer` (and `DialogAnswer::from_json`) with the fields:

#### `tone`

- Type: a string, one of: `"info"`, `"warning"`, `"error"`, `"success"`.
- Optional; default `"info"` (old plugins without the field get a neutral window).
- Any other value (not a string, an unknown name, `null`) is a `dialog` validation error with a
  clear message; the window is not opened and one warning line is written to the plugin log (as now
  for a broken `dialog`).

#### `link`

- Optional; absent or `null` — no link button.
- If given, an object with **exactly** the keys:
  - `url` (a required string): an absolute URL, only `http://` or `https://`, length 1..2048
    characters, without spaces, line breaks or control characters (`\u0000-\u0020`, `\u007f`), with
    a non-empty host; `javascript:`, `data:`, `file:`, `ftp:`, relative paths and other schemes are
    forbidden. The check must be robust and repeated in the UI before `open_url` (defense in
    depth, like `crate::markdown::active_link`).
  - `label` (an optional string): 1..120 characters after `trim`, without control characters; if
    not given, the host shows `url` (or `"Open"`? choose `url`, so the link is understandable). An
    empty string after trim counts as absent.
  - extra keys in the `link` object are a validation error.
- An error in `link` (not an object, a bad URL, a too long URL/label, extra fields) is a validation
  error of the whole `dialog`; the window is not opened and the plugin gets a log entry (without a
  panic).

#### `rows`

- Remains a required array (as in ABI 5); for a simple notification the plugin sends
  `"rows": []`, `"search": false`.
- The row/field/action limits do not change.

#### Unknown fields

- Still rejected: the list of allowed `dialog` keys is now
  `title`, `message`, `search`, `empty`, `rows`, `tone`, `link`.
- Old plugins that do not send `tone`/`link` pass unchanged.

### 3.2. `host_info` and capability flags

In `crates/plugin/src/runtime.rs`, add to the `host_info` JSON:

```json
"dialog_links": true,
"dialog_tones": true
```

Next to the existing `"plugin_dialogs": true`. Meaning:

- `dialog_links`: the host understands `dialog.link` and draws the link button;
- `dialog_tones`: the host understands `dialog.tone` and draws the tone accent/icon.

The flags are required by the `079.17` plugin: the old `078.16` host does not return them, so the
plugin does not send `link`/`tone` and uses a text fallback. Update
`crates/plugin-sdk/src/lib.rs` with a description of the `dialog.tone`, `dialog.link` fields and
the `host_info` flags.

### 3.3. The `dialog` modal window UI

In `crates/ui-egui/src/plugins.rs` (`PluginDialog`, `apply_plugin_dialog`, `plugin_dialog_window`):

1. **Tone (`tone`)**:
   - `info`: neutral/accent style (the current look);
   - `warning`: a warning accent (the `warning` colour from the palette);
   - `error`: a dangerous accent (`danger`);
   - `success`: a success accent (`success`);
   - the accent/icon is shown in the window title or body; **the meaning is not only by colour** —
     an icon/symbol or a tone label that is screen-reader accessible/contrasting is used. No new
     raster assets are required: one can use the existing icon set/symbols or draw the indicator
     with egui facilities.
2. **Link button (`link`)**:
   - it is drawn in the window footer as the **primary** button with `label` (or `url`); the
     ordinary `Close` remains next to it;
   - order: `Close` on the right, the link button to its left (or an equivalent that is visually
     clear; the link button is more prominent than `Close`);
   - on clicking the link button: validate the URL (`active_link`/http(s)), run
     `ctx.open_url(OpenUrl::new_tab(url))`, close `plugin_dialog` and do not call the plugin
     function;
   - if the link is empty/invalid (a defensive check in the UI) — do not show the button and write
     one line to the plugin log, without breaking the window;
   - hover/focus/Enter/Space work like for an ordinary button; a tooltip may show the URL.
3. **Empty list**:
   - if `rows.is_empty()`: do not draw the search field and do not show `empty`/`t("No items")`; the
     window contains only the title, the message and the footer (`Close` and, if present, the link
     button);
   - if `rows` is not empty but the filter found nothing — the current behaviour is kept
     (`empty`/`No items`).
4. **The rest without regressions**:
   - `dialog.message` remains plain selectable text (Markdown is not required; a URL in the text
     need not be clickable — that is what `link` is for);
   - rows, form expansion, row actions, `origin_panel`, closing via `Close`/Escape/X and calling
     plugin functions work as before;
   - a `dialog` from a panel function and from an ordinary function/ribbon is drawn the same way;
   - a response validation error still does not open the window and writes one line to the plugin
     log without breaking the rest of the response.

### 3.4. Security and accessibility

- A plugin cannot open a URL without a user action (no auto-opening when a `dialog` is received).
- Only `http`/`https` are allowed; the check happens in `answer.rs` and again before `open_url`; URL
  length ≤ 2048, label ≤ 120; control characters are forbidden.
- The link button is keyboard accessible with a visible focus; `Escape` closes the window (except
  with a non-empty search — as before it clears the search); `Close` and the X do not open the link.
- Plugin text is not interpreted as HTML/shell; only the validated URL is passed to `open_url`.

---

## 4. Tests (to write; run by the user's command)

### 4.1. `crates/plugin/src/answer.rs`

- An old `dialog` without `tone`/`link` is valid, `tone` defaults to `info`, `link` is absent.
- Valid `tone` (`info|warning|error|success`) and `link` (`url` + `label`, `url` without `label`)
  parse; `null` fields are allowed per the rules (to be clarified: `tone: null` → default,
  `link: null` → absent).
- An unknown `tone`, a non-string, an empty `url`, `javascript:`, `data:`, `file:`, a relative URL,
  a URL with a space/line break, a URL > 2048, a `label` > 120, an extra key in `link`, a `link`
  that is not an object — a validation error.
- `rows: []` is allowed; the existing row/action checks are unchanged.

### 4.2. `crates/plugin/src/runtime.rs` / `crates/plugin/tests/plugins.rs`

- `host_info` contains `plugin_dialogs: true`, `dialog_links: true`, `dialog_tones: true` (and the
  previous fields `host_id`/`trusted_clock`, etc. are not broken).

### 4.3. `crates/ui-egui/src/tests/plugins.rs`

- A `dialog` with `tone:"warning"` and `link` draws a button with `label`; clicking it produces
  an `OpenUrl` with the exact URL (new tab) and closes the window; the plugin function is not
  called.
- `Close` and `Escape` close the window without `OpenUrl`.
- A `dialog` with `rows: []`, `search: false` shows no search field and no "No items/empty", shows
  the message, `Close` and (if present) the link button.
- A `dialog` with an invalid `link` is rejected (or the link is ignored in the UI), the window/log
  do not panic; valid rows/actions of an old `dialog` work as before.
- Keyboard focus/Enter on the link button (if the test infrastructure allows) and no auto-opening
  when the window is simply shown.

### 4.4. Regression

- Existing tests of `dialog`, `plugin_dialogs`, `host_info`, panels and settings pass without
  changing expectations (except the added `tone`/`link` fields in structures — update test
  constructors if needed).
- `cargo check`, `cargo clippy` (without `--all-targets`), `cargo fmt --check` are clean. Build/tests
  by the user.

---

## 5. Stages and acceptance criteria

1. `answer.rs`: the `tone`/`link` fields, limits, validation, tests.
2. `runtime.rs`/SDK: the `dialog_links`/`dialog_tones` flags, documentation.
3. `ui-egui`: storing the fields in `PluginDialog`, drawing the tone/link, fixing the empty list,
   opening the URL and closing the window, tests.
4. Compatibility verification with old `dialog`s and with the 079.17 plugin.

### Acceptance criteria

- [ ] A plugin can return a `dialog` with `tone` and `link`, and the host shows a neat modal window
      with the tone/accent, title, message, primary link button and `Close`.
- [ ] Clicking the link button opens only an `http(s)` URL in the system browser and closes the
      window; `Close`/Escape/X do not open the link.
- [ ] `rows: []` shows no search/"No items"; old dialogs with a list, forms and actions work
      unchanged.
- [ ] An old plugin without the new fields and a new plugin on an old host (via the
      `host_info` check in the plugin) are not broken: the old host gets no unknown fields, the
      new host accepts old `dialog`s.
- [ ] `host_info` has `dialog_links: true` and `dialog_tones: true`; the ABI stays 5, there are no
      new imports/dependencies/permissions.
- [ ] `cargo check`/`clippy`/`fmt --check` are clean; tests are written (not run without the user's
      request).

---

## 6. Out of scope

- Changing the BIMCraft model, commands, Undo, licences, payments and plans.
- Opening a URL without a user click, an embedded browser, downloading files by link, executing OS
  commands from a plugin.
- Markdown/HTML in `dialog.message` and arbitrary interactive links inside list rows (that is what
  the top-level `link` is for).
- New WASM imports, raising ABI 5 to 6, new icons/assets (the existing palette and egui facilities
  suffice).
- Localizing text sent by the plugin (the plugin forms the text; the host's standard
  `Close`/`Search` are already localized).

---

## 7. File checklist

- `crates/plugin/src/answer.rs` — `DialogTone`, `DialogLink`, the `DialogAnswer` fields, limits,
  validation, unit tests.
- `crates/plugin/src/runtime.rs` — `dialog_links`/`dialog_tones` in `host_info`.
- `crates/plugin-sdk/src/lib.rs` — ABI 5 documentation (`dialog.tone`, `dialog.link`,
  `host_info`).
- `crates/ui-egui/src/plugins.rs` — `PluginDialog`, `apply_plugin_dialog`, `plugin_dialog_window`:
  tone, link button, `OpenUrl::new_tab`, empty list, no auto-opening.
- `crates/ui-egui/src/tests/plugins.rs`, `crates/plugin/tests/plugins.rs` — tests per section 4.
- BIMCraft repository plugin documentation (if there is a current ABI 5 section) — update the
  `dialog` description.
