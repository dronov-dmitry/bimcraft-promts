# SPEC-018. A plugin's Markdown report: markup in the script and its display in BIMCraft

Status: **planned, implementation required**
Date: 2026-11-17
Project: BIMCraft (Rust, `crates/ui-egui`, `crates/plugin`, egui 0.36) and the `bimcraft-scripts` plugin
(`bimcraft-plugin-vm-python`, wasm, ABI 1)
Source: the user's request of 2026-11-17: "a script's report should be able to read md markup: I format the text in the script as Markdown, and the report shows it formatted."
Task type: extension of the plugin report and its display in BIMCraft; the ABI does not change, the bytecode does not change, the model and the project file format do not change.

> **In short.** Today a plugin's report is plain text: the host draws it line by line with a monospace `Label`, without headings, lists or tables. The script should be allowed to return its report in Markdown, and BIMCraft should show it formatted: headings, lists, tables, code, emphasis and links. The mode is enabled **explicitly** from the script, so old reports and ordinary texts with `#` and `*` characters do not change. Mouse selection and copying are preserved; editing the report is out of scope.

> This document is the English translation of `ТЗ-018-markdown-отчёт.md`; keep both files in sync when either changes.

## 0. General working rules

1. The communication language is Russian; code, comments, strings in code, docstrings, compiler and log
   messages are English. This file is Russian; user-facing UI strings go through the existing `msg!`/`t()`.
2. Tests (`cargo test`, `cargo nextest`, doctest) are **not run** for this task without a direct request from
   the user (the rule in `~/.config/opencode/rust-rules.md`). `cargo check`, `cargo build`, `cargo clippy`
   (without `--all-targets`), `cargo fmt --check` and `cargo i18n check` are allowed; tests run in CI and on
   the user's side.
3. Commits are atomic: separately the parser/renderer, separately the plugin and the language, separately
   documentation and translations. Every commit builds and does not break ordinary reports.
4. New dependencies must be MIT/Apache-compatible and build on all of BIMCraft's CI targets, including
   riscv64 and Flatpak. If a dependency does not pass — the Markdown parser is written in-house for the
   subset of §3.3 (clean room).
5. External links and images must not give the plugin network or file access: everything that looks like a
   navigation is handled by the host, not the plugin.
6. An ordinary text report (`"report": "…"`) must look and behave exactly as today: the same font,
   selection and Copy button.

## 1. The essence of the problem

### 1.1. What exists now (by code)

**Host**

- `crates/ui-egui/src/plugins.rs`, `finish_plugin_function`: if a function's answer is an object with a
  `report` string field, `open_plugin_report(label, report)` is called.
- `plugin_report_window`: a `Modal` 680 px wide; the text is split by `report.text.lines()` and each line is
  drawn by `Label::new(RichText::new(line).monospace()).selectable(true)`.
- At the bottom there are only `Close` and `Copy`; `Copy` puts the whole text into the clipboard.
- `PluginReport` stores `title`, `text`, `copied`; there is no report format.

**Plugin**

- `crates/plugin/src/lib.rs`, `report`: runs the built-in
  `python-bimcraft-scripts/project-report.py`, collects lines from `BimcraftHost` and returns
  `{"report": text, "steps": …, "commands": …}`.
- `run`: returns `{"result": …, "steps": …, "commands": …}`; there is no report in the answer, so running a
  user script does not open the report window.
- `BimcraftHost::log` puts every line of `print`/`warn`/`error` into `lines`.
- The language has no markup means: `print` is an ordinary string.

**Consequence**

- A report cannot be formatted with headings, lists and a table: everything comes out as one column of
  monospace text.
- A user script run through `run` cannot show a report at all.
- The built-in report already prints a structure ("Project:", "Units:", "Levels:"), but that is an
  emulation of markup with spaces and dashes.

### 1.2. What is needed

1. A script explicitly marks the text as Markdown; then the report opens formatted.
2. A reasonable subset of Markdown is supported (§3.3), enough for reports: headings, paragraphs, lists,
   tables, code, emphasis, links, quotes.
3. The ordinary mode remains the default: the old `report` string and all existing scripts work unchanged.
4. A user script (`run`) can also return a Markdown report.
5. The host draws the formatting, not the plugin: the plugin still returns only text, and the sandbox and
   ABI 1 do not change.
6. Fragment selection and copying are preserved; the source Markdown is copied so that it can be pasted into
   any editor.

## 2. Terms

| Term | Meaning |
| --------------- | ---------------------------------------------------------------------------------------------- |
| Markdown | Text markup (`#`, `-`, `\|`, `**…**`, `[]()`, etc.) that the report window lays out |
| Report | The text a plugin function returns in the `report` field and the host shows in a modal window |
| Report format | `text` (the default) or `markdown` |
| Explicit enabling | The `markdown` mode is enabled only by calling the language's built-in function, not guessed from characters |
| Subset | The set of Markdown constructs from §3.3; everything else is shown as ordinary text |
| Inline | Markup inside a line: `**bold**`, `*italic*`, `` `code` ``, `[link](https://…)` |
| Block | Block markup: a heading, list, table, code block, quote, rule |
| `PluginReport` | The state of the open report window in the host (`title`, `text`, `format`, `copied`) |

## 3. Functional requirements

### 3.1. F1. The function's answer format

1. `report` may be a **string** (as today) or an **object**:

   ```json
   {
     "report": {
       "text": "# Report\n\n| Parameter | Value |\n|---|---|\n| Levels | 2 |\n",
       "format": "markdown"
     }
   }
   ```

2. `format` is an optional field; the allowed values are `"text"`, `"markdown"`. A missing field means
   `"text"`.
3. A `report` string is equivalent to the object `{"text": <string>, "format": "text"}`.
4. An unknown `format`, a non-string `text`, an empty object — the report does not open, one clear line is
   written to the plugin log; the function call is not considered a successful report, but it does not
   break the application either.
5. Size limit: `text` is at most 256 KiB (256 × 1024 bytes). A larger report is cut at a character boundary,
   and the window shows the warning "The report was cut: it is over the 256 KiB limit." at the top.

### 3.2. F2. Explicit enabling of Markdown from the script

1. A built-in function `markdown(text)` is added to the language:
   - it takes one string argument; a non-string is a `TypeError`;
   - it appends the text to the report buffer and **enables the `markdown` format** for the whole report of
     this call;
   - it returns the result of appending (`None`/`null`) — the value is not used.
2. `print`, `warn`, `error` remain as before and go to the plugin log; for the report their lines are added
   as ordinary paragraphs. If a call had at least one `markdown`, the whole report text is treated as
   Markdown — including the `print` lines. This rule is single and does not depend on the order of calls.
3. Repeated `markdown` calls append the text with an empty line (two newlines) so that blocks do not stick
   together.
4. `markdown` is available in `run` and `report`; in `check` the script is not executed, so the function is
   not called there. The built-in function is declared in `docs/spec-language-v1.md`, and an example appears
   in `corpus/valid`.
5. The function does **not** give access to the network, files or the interface: it only accumulates text in
   the call's memory.

### 3.3. F3. The supported Markdown subset

Mandatory for the first version:

| Construct | Syntax | Display |
| -------------------- | ------------------------------ | ------------------------------------------------------------------ |
| Headings 1–6 | `# …` … `###### …` | size and weight by level; H1 is larger than the text |
| Paragraph | an empty line between blocks | ordinary text with wrapping |
| Bold / italic | `**…**`, `*…*`, `__…__`, `_…_` | the corresponding style |
| Strikethrough | `~~…~~` | a line through the text |
| Inline code | `` `…` `` | monospace, with a background plate |
| Code block | ```` ```…``` ```` | a monospace block with a background, no syntax highlighting |
| Bullet list | `-`, `*`, `+` | bullets, nesting by indentation |
| Numbered list | `1.`, `2.` | numbering, nesting |
| Table (GFM) | `\| a \| b \|`, `\|---\|:--:\|` | a table with a header, a border and column alignment |
| Quote | `> …` | a left bar, a muted background |
| Horizontal rule | `---`, `***` | a separator |
| Link | `[text](https://…)` | link text; the address is shown, navigation on an explicit click (§3.6) |

**Tables are mandatory**, not "desirable": they are the main way to show categories, counts and parameters
in a report. Requirements for them:

- a table is a first row of headers, a second row of a divider with alignment (`:---`, `:---:`, `---:`),
  then data rows;
- a cell may contain `\|` for a literal vertical bar, including inside inline code; an unescaped `|` always
  separates columns;
- a row may have fewer cells than columns: the missing ones count as empty; extra ones are dropped and do not
  break the table;
- inline markup inside cells is supported (`**bold**`, `` `code` ``, a link);
- a line break inside a cell is not supported: `<br>` stays text;
- a row without a divider after the header is ordinary text, not an error;
- a table with only a header is drawn as a table (without an empty "body");
- a long cell wraps by words; if the table is wider than the window, it gets horizontal scrolling, while the
  vertical scroll stays with the whole report;
- a column's alignment is set by the divider's markers and is honoured in the data.

An example that must look like a table:

```markdown
| Category | Count |
| -------- | ----: |
| Walls    |    12 |
| Doors    |     3 |
```

Not supported in the first version: HTML, images (`![]()`), footnotes, bare autolinks, smart typography,
syntax highlighting, nested tables and any extensions beyond the GFM constructs listed above. An unfamiliar
construct is shown as ordinary text, without an error.

### 3.4. F4. Display in the host

1. `PluginReport` gets a `format: ReportFormat` field (the enum `Text` / `Markdown`) and, if needed, a parsed
   block tree for the cache.
2. For `Text` the window is drawn exactly as today: line by line, monospace, selectable.
3. For `Markdown` the window is drawn in blocks:
   - the width is as now (680 px); the height is that of the existing `popup::body` (the window minus the
     title and footer), then **vertical scrolling**;
   - headings, lists, tables and code have indentation, not "one line";
   - inline markup inside a paragraph and table cells;
   - a table has horizontal lines and alignment; when width is insufficient, horizontal scrolling of the
     table is allowed, not wrapping by letters;
   - a code block does not wrap long lines and scrolls horizontally;
   - a quote has a left bar.
4. The text stays **selectable with the mouse** in every block; selection does not change the text and does
   not affect copying with the button.
5. `Copy` puts the **source Markdown** into the clipboard (not the rendered result), so that it can be
   pasted into Notepad++/VS Code and edited there. The button's label stays `Copy`; after pressing — `Copied`,
   as today.
6. There is no separate edit button: editing the report is out of scope (see §5). Copying to the clipboard
   and pasting into an external editor is the standard route.
7. The window title is unchanged: the label of the button that ran the function.
8. If the Markdown parser returns an error, the window shows the source text as `Text` and one warning line;
   the application does not crash.
9. Scrolling a long report is mandatory and is already provided by `popup::body` (`ScrollArea::vertical()`):
   when the text is taller than the window, a vertical bar appears, the mouse wheel and
   `PageDown`/`PageUp`/`Home`/`End` page through the report, and the `Close` and `Copy` buttons stay in
   place in the footer.
   - The Markdown renderer does **not** create its own vertical `ScrollArea`: it draws blocks inside `body`,
     otherwise there would be double scrolling;
   - horizontal scrolling is allowed only inside a wide table or code block and must not take the vertical
     wheel from the report;
   - when the window redraws (hover, mouse selection) the scroll position is not reset; when a new report
     opens, it starts at the top;
   - if the content fits the window, the scrollbar is not shown and there is no extra empty space below.

### 3.5. F5. The plugin: `report` and `run`

1. `report` (the built-in report) is converted to Markdown:
   - the project's title (`#`), sections (`##`), the list of levels (`-`), the "category — count" table,
     warnings as a list;
   - on an execution error the traceback (see the spec on the error format) is added as a code block so that
     line numbers do not "float";
   - the answer: `{"report": {"text": …, "format": "markdown"}, "steps": …, "commands": …}`.
2. `run`:
   - if the script called `markdown`, the answer is extended with a `report` field with the `markdown`
     format; `result`, `steps`, `commands` remain as today;
   - if `markdown` was not called, the answer **does not change** — the old JSON without `report`, so that
     the window does not open on every run;
   - on an execution error the answer remains a call error (as now), the traceback goes to the log; a
     Markdown report is not opened on error.
3. `check` does not change.
4. `BimcraftHost` gets a Markdown buffer and an "format enabled" flag; the buffer is cleared on every
   function call.

### 3.6. F6. Links and security

1. The plugin neither opens nor resolves links: it only passes the text.
2. The host shows the link's address in the status bar/tooltip on hover.
3. Following a link is only by an explicit user click; the allowed schemes are `https`, `http`;
   `javascript:`, `data:`, `file:`, `ftp:` and relative paths are not activated and are shown as ordinary
   text.
4. An address longer than 2048 characters is not activated; it is shown in full in the text.
5. The plugin cannot substitute the window's styling or system buttons: Markdown is drawn by the host, not
   the plugin.
6. HTML and images are not executed or loaded: `<script>`, `<img>` and `![]()` stay text. This matters both
   for offline work and for security.

### 3.7. F7. Compatibility and errors

1. The old string report works unchanged; the new fields are optional.
2. The ABI stays `1`: the plugin gets no new imports, and `plugin.json` does not change by ABI.
3. The language extension (`markdown`) is backward compatible: a script without a call to the function
   behaves as before.
4. Report format errors are not shown to the user in a modal window: one line in the plugin log, and the rest
   of the application keeps working.
5. Old BIMCraft versions (before this spec) do not understand the `report` object; that is acceptable: the
   `bimcraft-scripts` plugin is updated together with the application, and the report is not a critical path.
   For third-party publishers' plugins the `report` object is also an extension, not a replacement for a
   string.

### 3.8. F8. Performance and limits

| What | Value |
| --------------------------- | ------------------------------------------------------- |
| Report size | ≤ 256 KiB |
| List nesting depth | ≤ 8 |
| Number of blocks in a report | ≤ 4096 |
| Table row length | ≤ 4096 characters |
| Parsing | once when the report opens, not on every frame |
| Redraw | only on scrolling/hovering, without re-parsing |

1. Markdown parsing runs when the window opens and when the report changes; the result is kept in
   `PluginReport`.
2. If the report exceeds the limit, it is cut at a UTF-8 boundary and marked with a warning (§3.1.5).
3. Rendering must not block a frame for longer than 16 ms on a typical report (dozens of lines, a table of up
   to 100 rows). If this is not met — parse on a separate thread with an indicator, but without blocking the
   application's window.

## 4. Acceptance scenarios

### S1. The built-in report

The user clicks the plugin's report button. Expected: a window with the title, sections, a list of levels
and a category table; the text is selectable with the mouse; `Copy` pastes the source Markdown into Notepad++.

### S2. A user script

The script:

```python
markdown("# Model check\n")
markdown("| Category | Count |\n|---|---:|\n| Walls | 12 |\n")
```

is run through `run`. Expected: a report window with a heading and a table; the function's answer still
contains `result`, `steps`, `commands`.

### S3. An old script without Markdown

A script with only `print("Levels: 2")`, run through `run`. Expected: the report window does not open; the
answer is as before; the log is as before.

### S4. A `report` string from an old plugin

The plugin returns `{"report": "plain text"}`. Expected: a monospace window, as today, unchanged.

### S5. An unknown format

The plugin returns `{"report": {"text": "…", "format": "html"}}`. Expected: the window does not open, one
line in the log; the application works.

### S6. A dangerous link

The Markdown contains `[click](javascript:alert(1))` and `[file](file:///etc/passwd)`. Expected: the links
are not activated and are shown as text; nothing is written to the log.

### S7. A large report

A 300 KiB report. Expected: no more than 256 KiB is shown, a truncation warning, and the window opens in a
reasonable time.

### S8. An error in Markdown

An unclosed code block. Expected: the text is shown as ordinary, a one-line warning; the application does not
crash.

### S9. A long report

A report several screens long (for example, 500 lines and a 200-row table). Expected: the window opens at the
top, a vertical scrollbar appears; the mouse wheel, `PageDown`/`PageUp` and `Home`/`End` page through the
report; the `Close` and `Copy` buttons stay visible at the bottom; selecting text and scrolling do not reset
the position; when a new report is opened again, the scroll is at the top again.

### S10. A table in the report

The script prints:

```markdown
| Category | Count | Share |
| -------- | ----: | :---: |
| Walls    |    12 |  60 % |
| Doors    |     3 |  15 % |
```

Expected: the window shows a table with a header and three columns; the numbers are right-aligned, "Share" is
centred; the cells are selectable with the mouse; the table does not run outside the window, a long cell
wraps, and horizontal scrolling appears when width is insufficient; `\|` inside a cell shows a literal bar
and does not create an extra column.

## 5. Out of scope

- Editing the report inside the window (that is a separate spec; for now — copying to an external editor).
- A plugin controlling the interface (buttons, fields, events) — that is ABI 2, a separate large task.
- Images, attachments, HTML, syntax highlighting, maths, charts.
- Network and files for the plugin: links are opened by the host, the plugin reads no data.
- Markdown in the plugin log: the log stays plain text.
- Changing the bytecode, the project model, or IFC/RVT exchange.

## 6. Code map (reference points)

| File / function | What to change |
| ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `crates/ui-egui/src/plugins.rs`, `PluginReport`, `finish_plugin_function`, `plugin_report_window` | Store `format`; accept a string and an object; draw Markdown; copy the source text |
| the new module `crates/ui-egui/src/markdown.rs` | Parse the subset of §3.3 into blocks and render them on egui; escaping, limits, links |
| `crates/ui-egui/src/lib.rs` | Wire in the `markdown` module |
| `crates/ui-egui/Cargo.toml` | Only if an external parser (`pulldown-cmark`, MIT) is chosen and passes CI; otherwise — no dependency |
| `crates/ui-egui/src/tests/plugins.rs` (or nearby) | Window tests: string, object, unknown format, links, truncation |
| `translations/ui/*.po`, `translations/ui/bimcraft-ui.pot` | New strings: the truncation warning, the format error |
| `docs/areas/plugins.md` | The `report` format, Markdown in the report, limits |
| `bimcraft-plugin-vm-python/crates/vm/src/builtins.rs` | The built-in `markdown(text)`: argument, accumulation, `TypeError` |
| `bimcraft-plugin-vm-python/crates/plugin/src/lib.rs` | The Markdown buffer in `BimcraftHost`; `report`/`run` return `{"report": {"text", "format"}}` |
| `bimcraft-plugin-vm-python/python-bimcraft-scripts/project-report.py` | The built-in report in Markdown |
| `bimcraft-plugin-vm-python/docs/spec-language-v1.md` | The description of `markdown(text)` and the rules for mixing it with `print` |
| `bimcraft-plugin-vm-python/corpus/valid` | A Markdown report example and its expected text |
| `bimcraft-plugin-vm-python/crates/plugin/README.md` | The "Report and Markdown" section |

## 7. Tests (to add; run in CI/on the user's side)

1. `plain_report_string_still_renders_as_before`
2. `markdown_report_renders_headings_lists_and_tables`
3. `markdown_table_renders_header_rows_and_column_alignment`
4. `markdown_table_escaped_pipe_stays_inside_one_cell`
5. `markdown_table_short_row_pads_and_long_row_drops_extra_cells`
6. `markdown_table_without_a_divider_stays_text`
7. `unknown_report_format_is_refused_with_one_log_line`
8. `report_text_longer_than_the_limit_is_cut_once_and_warned`
9. `report_links_with_javascript_or_file_scheme_are_not_active`
10. `report_html_and_images_stay_text`
11. `broken_markdown_falls_back_to_plain_text`
12. `copy_takes_the_source_markdown_not_the_rendered_text`
13. `plugin_markdown_builtin_sets_the_format_and_appends_blocks`
14. `plugin_markdown_builtin_rejects_a_non_string_argument`
15. `plugin_run_without_markdown_keeps_the_old_response`
16. `plugin_run_with_markdown_returns_a_report_and_keeps_result`
17. `builtin_project_report_is_markdown_and_keeps_its_numbers`
18. `plugin_report_without_markdown_builtin_is_plain_text`
19. `markdown_report_does_not_block_the_frame_on_a_typical_report`
    (a timing measurement, the tolerance from §3.8)

## 8. Definition of done

- `report` accepts a string and the object `{text, format}`; an unknown format is refused with one line in
  the log.
- A Markdown report shows headings, lists, tables, code, inline emphasis, quotes and links; links with
  dangerous schemes are not activated.
- GFM tables are shown as a table: a header, rows, column alignment, an escaped `\|` inside a cell, and
  horizontal scrolling for a wide table.
- A long report scrolls vertically inside the existing `popup::body`; the `Close`/`Copy` buttons stay visible
  and there is no double scrolling.
- The text is selectable with the mouse; `Copy` copies the source Markdown.
- Old reports and `run` without `markdown` behave as before.
- The built-in report is converted to Markdown and has lost none of its figures.
- ABI 1 is unchanged; the plugin has no new imports.
- `cargo check`, `cargo clippy`, `cargo fmt --check`, `cargo i18n check` pass; tests run in CI/on the user's
  side.
- Documentation and translations are updated.

## 9. Open questions / risks

1. **A dependency or an in-house parser.** `pulldown-cmark` (MIT) covers GFM, but adds a dependency and needs
   checking on riscv64/Flatpak. An in-house parser for the subset of §3.3 is predictable, but has to be
   written and tested. The decision is the maintainer's; the spec allows both routes.
2. **Mixing `print` and `markdown`.** The rule "if there was a `markdown`, the whole text is Markdown" is
   simple, but `print("2 * 3")` will start italicising. An alternative is to keep blocks separately and
   escape `print`; that is more complex. A decision is needed before implementation.
3. **Links.** In the first version, navigation could be disabled entirely and only the address shown; that is
   safer but less convenient. The spec allows both variants; the scheme check is mandatory.
4. **Tables in a narrow window.** Horizontal scrolling inside an egui modal requires careful work with
   `ScrollArea`; otherwise the table "falls apart".
5. **Copying.** Copying the source Markdown is the right choice for pasting into an editor, but the user may
   expect "as seen". If needed, add a second "Copy as text" button as a separate decision.
6. **Editing.** The user previously asked for an editable window; this spec does not implement it (see §5).
   Editing in the host is a separate spec, because it changes the report's state model and the behaviour of
   `Copy`.

## 10. Implementation order (suggested)

1. Host: the `format` field and accepting the `report` object; compatibility tests (S4, S5).
2. Host: the Markdown parse/render module for the subset of §3.3; the window and limits.
3. Plugin: the Markdown buffer, `markdown(text)`, the `report`/`run` answers.
4. The built-in report in Markdown; an example in `corpus/valid`.
5. Documentation, translations, the tests of §7; final checks.
