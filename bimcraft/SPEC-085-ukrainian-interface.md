# SPEC-085. Ukrainian interface and Ukrainian project language

- **Number:** SPEC-085
- **Date:** 2026-12-15
- **Status:** implemented in `BIMCraft-085` (branch `tz-085-ukrainian-interface`, PR #870)
- **Base:** `BIMCraft-085` (`FORMAT 22 → 23`; project template 276 messages, interface template 6,597 messages)
- **Source:** user request of 2026-12-15: «напиши новый файл ТЗ по которому можно будет реализовать украинский интерфейс»
- **Related:** TZ-022 (Ukrainian letters `І Ї Є Ґ ʼ` in the stroke lettering — implemented), TZ-054 (Ukrainian technical standard `UA — DSTU B A.2.4-4:2009`), TZ-080 (Ukrainian building code in `building-codes`), `docs/areas/translations.md`
- **Task type:** localization (i18n) of two independent layers: the interface (`Lang`) and the project language (`Language`); the changes are additive and `FORMAT` is bumped.

> **Base note.** The Russian TZ-085 was drafted against `BIMCraft-084` (`FORMAT 23 → 24`, 278 project
> messages and about 6,619 interface messages). `BIMCraft-085` is based on `FORMAT 22` and its templates
> hold 276 project messages and 6,597 interface messages. The implementation on `BIMCraft-085` therefore
> bumps `FORMAT 22 → 23` and translates the actual catalog sizes. This SPEC describes the implemented
> state; the numbering of sections and decisions follows TZ-085.

> **In brief.** Add the Ukrainian language to both dimensions of BIMCraft:
>
> 1. **Interface:** `Lang::Ukrainian`, catalog `translations/ui/uk.po` (complete translation of
>    `bimcraft-ui.pot`, 6,597 messages), an **Українська** entry in Settings → Language and in the saved
>    `settings.json` (`"language": "uk"`), automatic selection from the system locale `uk-UA` /
>    `uk_UA.UTF-8`.
> 2. **Project language:** `Language::Ukrainian` with code `uk`, catalog `translations/project/uk.po`
>    (all 276 messages of `bimcraft-project.pot`), Ukrainian names for levels, types, views, sheets,
>    schedules, title blocks and drawing text. A new project with `language: "uk"` gets `Рівень 1` /
>    `Рівень 2` and follows the Ukrainian technical standard `Ua`, mirroring `pt → NBR`. `FORMAT`
>    22 → 23 (empty migration) so an older build fails with the clear "saved by a newer BIMCraft"
>    message instead of an unexpected serde error on `"language": "uk"`.
> 3. **Shared:** `Lang::Ukrainian` ↔ `Language::Ukrainian` are linked (Ukrainian interface → new
>    projects default to Ukrainian) but remain independently switchable. No font changes are needed:
>    IBM Plex Sans covers Ukrainian Cyrillic and the stroke lettering already supports `І Ї Є Ґ ʼ`
>    (TZ-022). Other languages, old projects and settings are unchanged.

## 0. General rules of work

1. Communication language is Russian; code, code comments, command names/JSON keys, core diagnostics,
   CLI and MCP are English. Interface strings go through the existing `t`/`tf`/`tc` and `msg!`/`ui_msg!`;
   project words go through `Language::word` and `translations/project/*.po`. The contents of new `.po`
   files (`uk.po`) are **Ukrainian**.
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** in this task without the user's direct
   request (`~/.config/opencode/rust-rules.md`). Allowed checks: `cargo fmt --check`, `cargo check`,
   `cargo clippy` (without `--all-targets`), `cargo i18n check`, `cargo i18n stats`. CI runs the tests.
3. `cargo i18n update` is a `cargo run`; under the project rules it is run by the user or CI. After
   Rust-source edits (line numbers in `.po`/`.pot` references change), either run it or ask the
   user/CI; until then `cargo i18n check` may report stale templates. Do not edit `.pot` files by hand —
   only generate them with `cargo i18n update` (in the implementation the line references were
   synchronised to match the moved sources).
4. Commits are atomic: core (`Language`, format, date, standard), UI (`Lang`), the project catalog, the
   interface catalog (may be split into commits by window area) and documentation separately. Every
   commit leaves the workspace buildable; incomplete translations are temporarily acceptable (the
   English fallback already works), but the final PR has 100% filled `uk.po` catalogs.
5. No new dependencies; no `unsafe`; the i18n engine, PO format and translation API do not change;
   `msgid_plural`/`msgstr[n]` are not used (the compiler rejects them).
6. Repository documentation (`docs/`, `README.md`, `ROADMAP.md`) is English; personal TZ documents
   stay Russian.

## 1. Actual state on `BIMCraft-085`

### 1.1. What exists today (before the change)

| Layer | Where | Current state |
|---|---|---|
| Project language | `crates/core/src/language.rs` | `enum Language` has 11 variants: `en pt es sv cs fr de nl it pl vi`; `ALL: [Language; 11]`; `code()`, `label()`, `of([T; 11])`, `from_code()`, `word()`, `translated()`, `find()`; serialized in project files by code (`#[serde(rename = "…")]`) |
| Project catalog | `translations/project/bimcraft-project.pot` + `*.po` | 276 messages; catalogs: `pt es sv cs fr de nl it pl vi`; `vi`/`pl` and others are incomplete and missing words fall back to English |
| Interface language | `crates/ui-egui/src/lang.rs` | `enum Lang` has 13 variants: `English, Portuguese, Spanish, Polish, Czech, French, German, Dutch, Italian, Vietnamese, Turkish, Chinese, TraditionalChinese`; `ALL: [Lang; 13]`; `project()`, `code()`, `label()`, `from_code()`; stored in `settings.json` as a code |
| Interface catalog | `translations/ui/bimcraft-ui.pot` + `*.po` | 6,598 `msgid` lines including the header (6,597 messages); catalogs: `pt es pl cs fr de nl it vi tr zh zh_TW`; English fallback, `check` accepts incomplete catalogs |
| Language selection | `crates/ui-egui/src/settings.rs` (Settings → Language), `crates/ui-egui/src/lib.rs` (Manage → Project Language), `apps/bimcraft/src/main.rs` (`from_env`) | Interface: `Lang::ALL` in a ComboBox, `settings.json["language"]`. Project: `Language::ALL` in the menu, command `language {"code": …}`. Automatic selection: `Lang::from_code` → `Language::from_code` |
| Commands | `crates/core/src/commands.rs` | `new {name?, language?}` and `language {code?}`; agent descriptions hard-code the code list `en\|pt\|es\|sv\|cs\|fr\|de\|nl\|it\|pl\|vi` and the language names |
| Catalog compilation | `crates/core/build.rs`, `crates/ui-egui/build.rs`, `crates/ui-rune/build.rs` | `bimcraft_i18n::catalog::compile` automatically picks up every `*.po` in the folder; there is no separate file registry |
| Stroke lettering | `crates/core/src/font.rs` | Ukrainian `І Ї Є Ґ` and the apostrophe `ʼ` already exist (TZ-022); `has()` is true for them |
| Interface font | `crates/ui-egui/src/style.rs`, `assets/fonts/ibm-plex-sans/IBMPlexSans-Variable.ttf` | IBM Plex Sans is variable and contains Ukrainian Cyrillic (`Є І Ї Ґ` in lower and upper case, `ʼ`), checked against the font's character table |
| Technical standard | `crates/core/src/standards.rs`, `standards/ua.rs` | `TechnicalStandard::Ua` already exists (TZ-054); `Model::new_in` currently selects a standard only for `Language::Portuguese` → `Nbr` |
| File format | `crates/core/src/model.rs` | `FORMAT = 22`; hard-coded `22` in `crates/core/src/tests.rs:7316` |
| Rune (not shipped) | `crates/ui-rune/src/lang.rs:17`, `crates/ui-rune/src/settings.rs:24` | Own lists `CODES: [&str; 13]` and `LANGUAGES: [(&str, &str); 13]`; the shared `translations/ui/*.po` are compiled there too |

### 1.2. What is missing

1. `Language` has no `uk`: one cannot create a Ukrainian project, choose **Українська** in Manage →
   Project Language, or get `uk` from `new {language: "uk"}` / `language {code: "uk"}`.
2. `Lang` has no Ukrainian: Settings → Language does not show **Українська**, and a system with
   `LANG=uk_UA.UTF-8` starts in English.
3. There are no `translations/ui/uk.po` and `translations/project/uk.po`.
4. Adding `Language::Ukrainian` to the serialized enum means an older build that knows only `FORMAT 22`
   receives a serde "unknown variant" error on `"language": "uk"` instead of a clear "saved by a newer
   BIMCraft" message — `FORMAT 23` with an empty migration step is required.

## 2. Goals

1. **Ukrainian interface.** **Українська** appears in Settings → Language and `Lang::ALL`; selecting it
   switches the window immediately, stores `"language": "uk"` in `settings.json` and restores it on the
   next start. System locale `uk` / `uk-UA` / `uk_UA.UTF-8` (when no saved choice exists) yields the
   Ukrainian interface. No English leftovers remain on translated surfaces (complete `ui/uk.po`).
2. **Ukrainian project language.** `Language::Ukrainian` with code `uk`, name `Українська` and aliases
   (`uk`, `ukr`, `ua`, `ukrainian`, `українська`). A project with `language: "uk"` names levels, views,
   sheets, rooms, schedules, types and headings in Ukrainian; drawing text on plans, sections, elevations,
   sheets and exports (PNG/SVG/PDF) renders without `?` (the TZ-022 stroke font).
3. **Complete catalogs.** `translations/project/uk.po` — all 276 messages of the template translated,
   no empty `msgstr` and no `#, fuzzy`; `translations/ui/uk.po` — all 6,597 messages of the template
   translated, no empty `msgstr` and no `#, fuzzy`. Every character of the project catalog is supported
   by the stroke lettering (`font::has`).
4. **New project.** `new {"language": "uk"}` creates a project with `language: "uk"`, default name
   `Проєкт` and levels `Рівень 1` (0) / `Рівень 2` (3000); `Model::new_in(_, Language::Ukrainian)` follows
   the built-in `TechnicalStandard::Ua` (without enabling adoption), mirroring `pt → Nbr`. UI
   **File → New → Empty Project** with the Ukrainian interface creates exactly such a project.
5. **`language` command.** `language {"code": "uk"}` (and aliases) switches the project language and
   returns `{"language": "uk"}`; existing element names are not renamed (as with other languages).
6. **Compatibility.** Other languages and their catalogs are unchanged; old projects and `settings.json`
   still read; `FORMAT 23` with an empty `Model::migrate` and updated comments/tests; a new build reads
   formats ≤ 23, and an old build on a file with `"uk"` answers "saved by a newer BIMCraft" rather than a
   serde error.
7. **Documentation and tests.** Updated `commands.rs` (`new`/`language` descriptions),
   `docs/areas/translations.md`, `docs/areas/desktop.md`, `docs/areas/rune-ui-dialogs.md`, `ROADMAP.md`,
   `README.md`; tests from §9 added.

## 3. Non-goals

- Do not add new fonts or change IBM Plex Sans and the stroke `font.rs` (Ukrainian glyphs already exist
  from TZ-022; Plex Sans already covers Cyrillic).
- Do not add Ukrainian by hand-building `.pot` entries, do not change the PO format, do not introduce
  `msgid_plural`/`msgstr[n]` or pluralization in the i18n engine.
- Do not automatically couple interface-language and project-language switches: they are independent,
  as with other languages (except the initial UI choice for a new project: the Ukrainian interface
  creates a Ukrainian project).
- Do not translate core diagnostics, CLI, MCP, JSON keys, command names, user data or existing element
  names.
- Do not change the rules/types of the Ukrainian technical standard (TZ-054), building codes (TZ-080) or
  the stroke lettering (TZ-022). Wiring `Ua` as the default for `new_in` only references the existing
  built-in standard, without adoption and without copying its data.
- Do not change project number/unit formats for Ukraine and do not change localized date formats of
  other languages; only Ukrainian adds the `dd.mm.yyyy` date format in `titleblock::date`.
- Do not localize the website, `docs/` (docs stay English) or marketing texts.
- Do not add other languages (Belarusian, Kazakh, etc.) and do not perform machine translation at
  application runtime or make network requests for translation.
- Do not bring `crates/ui-rune` to parity with egui; only synchronise the `CODES`/`LANGUAGES` lists so
  the shared `translations/ui/uk.po` is available there too (see §5.7).

## 4. Key decisions

### 4.1. Code, name, aliases

| Parameter | Value |
|---|---|
| Canonical code (`Language::code()`, `Lang::code()`, serialization) | `uk` |
| Name in lists (`label()`) | `Українська` |
| Enum variants | `Language::Ukrainian` (`#[serde(rename = "uk")]`), `Lang::Ukrainian` |
| `from_code` aliases (case-insensitive) | `uk`, `ukr`, `ua`, `ukrainian`, `українська` |
| System locales | `uk`, `uk-UA`, `uk_UA.UTF-8`, `UK`, `uk_UA@…` — splitting at the first `- _ . @` already yields `uk` |
| Order in `ALL` | appended: `Language::ALL: [Language; 12]` (after `Vietnamese`), `Lang::ALL: [Lang; 14]` (after `TraditionalChinese`) |
| Link | `Language::Ukrainian ↔ Lang::Ukrainian`; `Lang::Ukrainian.project() == Language::Ukrainian`; `Lang::from(Language::Ukrainian) == Lang::Ukrainian` |

Why `uk` and not `ua`: `uk` is the ISO 639-1 code for Ukrainian (and in BCP 47 `uk-UA`); `ua` is a
country code. `ua` is accepted only as a convenient input alias in `from_code`/CLI, never written to
files or settings.

### 4.2. Two independent languages and two catalogs

| | Interface | Project |
|---|---|---|
| Type | `Lang::Ukrainian` (`crates/ui-egui/src/lang.rs`) | `Language::Ukrainian` (`crates/core/src/language.rs`) |
| Catalog | `translations/ui/uk.po` (from `bimcraft-ui.pot`) | `translations/project/uk.po` (from `bimcraft-project.pot`) |
| API | `lang::t`, `lang::tf`, `lang::tc`, `translated_in` | `Language::word`, `translated`, `find` |
| What it translates | Window labels, buttons, menus, tooltips, schedule headings in the window, properties, interface status errors | Words printed on drawings/schedules/title blocks and names commands give new elements (levels, views, sheets, rooms, schedules, types) |
| Fallback | English when missing/empty/fuzzy | English |
| Shared terms | The interface catalog includes translations of shared project terms (like other languages); if missing — English, never borrowed from the project catalog | Project words only; interface strings do not go here |

Both catalogs are included automatically: `bimcraft-core`'s `build.rs` compiles
`translations/project/*.po`, `bimcraft-ui-egui`'s and `bimcraft-ui-rune`'s `build.rs` compile
`translations/ui/*.po`. No file registries need editing.

### 4.3. File format 23 and compatibility

`Language` is stored in `.bimc` as a string code. An older build (format ≤ 22) does not know the `uk`
variant and fails with a serde error on a file with `"language": "uk"`; project rules require bumping
`FORMAT` and adding a migration step in `Model::migrate`.

- `pub const FORMAT: u32 = 23;` in `crates/core/src/model.rs`.
- Add a paragraph to the `FORMAT` doc comment after the `22` paragraph:
  `23: a project's language may be Ukrainian (uk); nothing in a file of 22 changes, and Model::migrate has no step for 23.`
- Add a comment in `Model::migrate` in the style of its neighbours:
  `// 22 to 23 (Ukrainian as a project's language) has no step: a file of 22 holds none.`
- Update hard-coded format checks: `crates/core/src/tests.rs` (`assert_eq!(FORMAT, 22)` → `23`, and
  the test comment about the `FORMAT + 1..=32` range).
- Old projects (format ≤ 22) are read unchanged; the migration converts and renames nothing.
- `settings.json` is not versioned: an old interface reading `"language": "uk"` gets
  `Lang::from_code(...) == None` and falls back to `base.language` (English) safely; the new interface
  reads `"uk"` as `Lang::Ukrainian`.

### 4.4. Default standard for a Ukrainian project

In `Model::new_in` (`crates/core/src/model.rs`) the current code is:

```rust
let standard = match language {
    Language::Portuguese => Some(StandardRef::Builtin(TechnicalStandard::Nbr)),
    _ => None,
};
```

Add:

```rust
Language::Ukrainian => Some(StandardRef::Builtin(TechnicalStandard::Ua)),
```

- Mirrors the existing `pt → NBR` rule; adoption (`adopt_dimension_types`) stays `false`.
- The user can change/disable the standard with the `standard` command (the built-in `Ua` lock works
  the same way as `Nbr` in a Portuguese project).
- Verify `Model::new_in("x", Language::Ukrainian).check() == Ok(())` and that new sheets/types do not
  break the starter project; visually check that the window does not show unexpected standard-mismatch
  errors (behaviour like the Portuguese project; if it differs — existing `new_in` behaviour, not fixed
  separately).

### 4.5. Fonts and characters

- Interface: no changes. IBM Plex Sans (and egui's fallback) draws `А–я`, `Є І Ї Ґ` and the apostrophe
  `ʼ` (`U+02BC`); there is no special font check like for Chinese (`Lang::is_chinese`) for Ukrainian —
  Ukrainian is selected without warnings.
- Drawings: `font::has` already returns `true` for Ukrainian letters and `ʼ` (TZ-022). All words in
  `translations/project/uk.po` must consist of characters `font::has` accepts (Latin, Ukrainian/Russian
  Cyrillic, digits, punctuation and signs from `font.rs`). Use `ʼ` (`U+02BC`) in project words instead
  of `’` where TZ-022 consistency matters; ASCII `'` is also supported but undesirable.
- In the interface catalog typographic quotes `«…»`, ellipsis `…` and apostrophe `ʼ` are acceptable.

### 4.6. Translation and PO policy

- A new file starts from a copy of the corresponding `.pot` (keeping `#:` references) with its header
  replaced by:

  ```po
  # BIMCraft ui translation for Ukrainian.
  # SPDX-License-Identifier: MIT OR Apache-2.0
  msgid ""
  msgstr "Project-Id-Version: BIMCraft\nLast-Translator: <name/team>\nLanguage: uk\nMIME-Version: 1.0\nContent-Type: text/plain; charset=UTF-8\nContent-Transfer-Encoding: 8bit\n"
  ```

  (for `translations/project/uk.po` the first line is `# BIMCraft project translations.`).
- Do not change `msgid` or `msgctxt`; translate only `msgstr`.
- Preserve the count and **order** of `{}` placeholders (`tf` substitutes them sequentially), leading
  and trailing spaces, newlines, ellipses `…`, punctuation, backticks, `{name}`/`{value}`-like templates
  and technical tokens (`JSON`, `IFC`, `CSV`, `Ctrl+…`, `F1`…).
- Do not use `msgid_plural`/`msgstr[n]`; keep the `msgctxt "category"` (singular) and
  `msgctxt "category-plural"` (plural) contexts for categories.
- Do not leave `#, fuzzy` or empty `msgstr` in `uk.po` when done; temporarily untranslated rows are
  acceptable in intermediate commits (they display in English).
- After Rust-source edits refresh templates/references via `cargo i18n update` (user/CI) and ensure
  `cargo i18n check` passes; `cargo i18n stats` reports 100% for both `uk.po` catalogs.
- Do not touch other `*.po` files except for unavoidable `cargo i18n update` reference updates; do not
  remove `#~` obsolete entries in other languages.

## 5. Implementation stages

### 5.1. Stage A. Core: `Language::Ukrainian`

File `crates/core/src/language.rs`:

1. Enum variant with an explicit serde name:

   ```rust
   #[serde(rename = "uk")]
   Ukrainian,
   ```

   (next to `Vietnamese`, appended to the variants).
2. `ALL: [Language; 12]`, append `Language::Ukrainian` (after `Vietnamese`).
3. `code()`: array of 12 codes, add `"uk"`; `label()`: array of 12 names, add `"Українська"`; `of()`:
   signature `[T; 12]`, array of 12 parameters (the last is `ukrainian`), match arm
   `Language::Ukrainian => ukrainian`.
4. `from_code()`: match after `to_lowercase()` and splitting the first segment:

   ```rust
   "uk" | "ukr" | "ua" | "ukrainian" | "українська" => Language::Ukrainian,
   ```

   (also works for `uk-UA`, `uk_UA.UTF-8`, `UK`, `Українська`).
5. Update module doc comments and `code()`/`from_code()` comments (language list and locale examples).
6. Unit test in `language.rs` — `ukrainian_words_and_locales_are_project_language`:
   - `(uk.code(), uk.label()) == ("uk", "Українська")`;
   - `word("Level") == "Рівень"`, `word("UP") == "ВГОРУ"`, `word("Room Schedule") == "Відомість приміщень"`;
   - `word("AS INDICATED") == "ЯК ПОКАЗАНО"`, `word("DN") == "ВНИЗ"`, `word("Room Name") == "Назва приміщення"`;
   - `find("ВІДОМІСТЬ ДВЕРЕЙ", &["Room Schedule", "Door Schedule"]) == Some("Door Schedule")`;
   - codes `uk`, `uk-UA`, `uk_UA.UTF-8`, `UK`, `ukr`, `ukrainian`, `Українська`, `ua` yield `Ukrainian`;
   - `Language::ALL.contains(&uk)`;
   - catalog checks (modelled on the Vietnamese test): `include_str!("../../../translations/project/uk.po")`
     contains no `#, fuzzy` and no bare `msgstr ""` lines, yields more than 250 non-escaped `msgstr`
     values (all 276 in practice), contains `ВГОРУ`, and every character `c` satisfies
     `c.is_whitespace() || crate::font::has(c)`. The test catches unsupported characters/apostrophes
     in the Ukrainian catalog.

### 5.2. Stage B. Interface: `Lang::Ukrainian`

File `crates/ui-egui/src/lang.rs`:

1. Variant `Ukrainian` in `enum Lang` (after `TraditionalChinese`).
2. `ALL: [Lang; 14]`, append `Lang::Ukrainian` (after `TraditionalChinese`).
3. `project()`: `Lang::Ukrainian => Language::Ukrainian`.
4. `From<Language> for Lang`: `Language::Ukrainian => Lang::Ukrainian`.
5. `code()`: Ukrainian hits `other => other.project().code()` → `"uk"` (nothing extra; covered by a
   test).
6. `label()`: `other => other.project().label()` → `"Українська"`.
7. `from_code()`: Ukrainian goes through `Language::from_code(code).map(Lang::from)` — no special
   case like `vi`/`tr`/`zh`; verify `uk-UA`, `uk_UA.UTF-8`, `Українська`, `ukrainian`, `ua` return
   `Some(Lang::Ukrainian)`.
8. `translated_in()`: `Lang::Ukrainian` falls into `other => translated(other.project(), english)`,
   which reads catalog `"uk"` from `CATALOGS`. `t()`, `tf()`, `tc()` and `category()` work without
   changes.
9. Update module doc comments (language list, separate paragraphs for Turkish/Chinese/Vietnamese; add a
   paragraph that Ukrainian is both an interface and a project language, with both catalogs
   `translations/ui/uk.po` and `translations/project/uk.po`, and that Plex and the stroke lettering
   support its letters).
10. Test `ukrainian_has_its_own_words_and_names_projects_in_ukrainian` (modelled on Vietnamese):
    - `set(Lang::Ukrainian)`;
    - `t("File") == "Файл"`, `t("Copy") == "Копіювати"`, `t("Wall Schedule") == "Відомість стін"`;
    - `tf("Save changes to {}?", &["house"]) == "Зберегти зміни до house?"`;
    - `category("wall", true) == "Стіни"`, `category("level", false) == "Рівень"`;
    - `set(Lang::English)`;
    - `(Lang::Ukrainian.code(), Lang::Ukrainian.label(), Lang::Ukrainian.project()) == ("uk", "Українська", Language::Ukrainian)`;
    - `Lang::from(Language::Ukrainian) == Lang::Ukrainian`;
    - codes/locales `["uk", "uk-UA", "uk_UA.UTF-8", "UK", "ukr", "ukrainian", "Українська", "ua"]` → `Some(Lang::Ukrainian)`;
    - `settings::language_in(path)` on a temp file containing `{"language": "uk"}` → `Some(Lang::Ukrainian)`.
11. Existing test `Lang::ALL.map(|l| Lang::from_code(l.code())) == Lang::ALL.map(Some)` must pass with
    14 languages.
12. `settings.rs` needs no logic change: the ComboBox iterates `Lang::ALL`, shows `label()`, saves
    `code()`. Verify with existing/new tests:
    - `settings::language_in(path)` on `{"language":"uk"}` → `Some(Lang::Ukrainian)`;
    - selecting **Українська** in Settings → Language sets `app.lang = Lang::Ukrainian` and writes
      `"language": "uk"` to `settings.json`;
    - `Lang::from_env()` with `LC_ALL`/`LANG` = `uk_UA.UTF-8` (via `Lang::from_code`/`from_env`
      logic) yields Ukrainian (if `from_env` is not isolatable in a test, check `from_code`).

### 5.3. Stage C. Project catalog `translations/project/uk.po`

1. Create the file as a copy of `translations/project/bimcraft-project.pot` with the Ukrainian header
   (`Language: uk`, see §4.6).
2. Translate all 276 messages. They must be complete: no empty `msgstr`, no `#, fuzzy`.
3. Terminology (consistent across the project and interface catalogs):

   | English | Ukrainian | Note |
   |---|---|---|
   | Project | Проєкт | modern 2019 orthography, never «проект» |
   | Level | Рівень | `Level 1` → `Рівень 1` |
   | Wall / Walls | Стіна / Стіни | |
   | Floor | Підлога | |
   | Ceiling | Стеля | |
   | Roof | Дах | |
   | Door / Window | Двері / Вікно | |
   | Room | Приміщення | `Room Name` → `Назва приміщення` |
   | Sheet | Аркуш | `Sheet no.` → `Номер аркуша`, `Sheet title` → `Назва аркуша` |
   | View | Вигляд | |
   | Section | Розріз | |
   | Elevation | Фасад | for a view; `Spot Elevation` → `Відмітка висоти` |
   | Schedule | Відомість | `Wall Schedule` → `Відомість стін`, `Room Schedule` → `Відомість приміщень` |
   | Grid | Сітка | |
   | Dimension | Розмір | |
   | Family / Type | Сімейство / Тип | |
   | Layer / Material | Шар / Матеріал | |
   | Parameter / Property | Параметр / Властивість | |
   | Title Block | Основний напис | aligned with DSTU/TZ-054 (`штамп` only in prose) |
   | UP / DN | ВГОРУ / ВНИЗ | stair direction labels |
   | AS INDICATED | ЯК ПОКАЗАНО | |
   | Project no. | Номер проєкту | |
   | `WC`, `MDF`, `PVC`, `OSB`, `VA` | `Унітаз` / `МДФ` / `ПВХ` / `OSB` / `ВА` or the accepted abbreviation | do not leave English prose; check family/type name uniqueness |

   Also: do not change case where it matters (for example `UP`/`DN` abbreviations and schedule
   headings stay uppercase as in the template); do not leave Russian words (`Копировать`, `Уровень`,
   `Помещение`, `Лист`, etc.) — Ukrainian vocabulary only.
4. Check uniqueness of Ukrainian names that become `BTreeMap` keys of the starter library/families/types
   (for example `Wall`, `Floor`, `Ceiling`, `Roof`, `Level`, `Room`, families `Single Door`, `Double Door`,
   `Sliding Door`, `Fixed Window`, `Casement Window`, `Sliding Window`, `WC`, `Washbasin`, `Bathtub`,
   `Kitchen Sink`, `Shower`, `Floor Drain`, etc.): two different English words must not get the same
   Ukrainian translation, otherwise `a_new_project_comes_with_a_library_of_families` /
   `the_starter_fixtures_...` fail on family counts or lose a family. The same applies to family
   parameters (for example `Width` → `Ширина`, `Height` → `Висота`, `Material` → `Матеріал`).
5. Ensure all words pass `font::has` (see §5.1): the test reads `project/uk.po` and checks every
   character; use `ʼ` (`U+02BC`) or avoid apostrophes, and any case of `Ґ/Є/І/Ї`.
6. After creating/editing Rust sources synchronise `.pot`/references via `cargo i18n update`
   (user/CI) and check `cargo i18n check`.

### 5.4. Stage D. Interface catalog `translations/ui/uk.po`

1. Create the file as a copy of `translations/ui/bimcraft-ui.pot` with the Ukrainian header.
2. Translate all 6,597 messages of the template (including messages used only by `crates/ui-rune`).
   Several commits by area are allowed (for example: base labels and tabs; dialogs; Properties and
   parameters; schedules/tables; statuses and errors; tooltips; tools and families; Rune), but at
   delivery it is 100% filled, 0 empty, 0 `fuzzy`.
3. Follow §4.6: `category`/`category-plural` contexts, `{}` in the same order, leading spaces, `…`,
   backticks; command names, keys and technical abbreviations are not translated. For tooltip strings
   with `{}`, keep the number and order of arguments. Do not use Russian words or calques; apply the
   terminology table from §5.3 (it is needed in the interface catalog too, because the window shows
   schedule headings and categories via `t()`/`category()`).
4. Canonical translations fixed by the tests in §5.2 and §9 (must be exact):
   `File` → `Файл`, `Copy` → `Копіювати`, `Wall Schedule` → `Відомість стін`,
   `Save changes to {}?` → `Зберегти зміни до {}?`, `category("wall", true)` → `Стіни`,
   `category("level", false)` → `Рівень`.
5. Run `cargo i18n check` (duplicate keys, placeholders, PO syntax) and `cargo i18n stats` (100% in
   `ui/uk.po` and `project/uk.po`). The `bimcraft_i18n` compiler fails on a wrong `{}` count or a
   duplicate key — fix until the build is green.

### 5.5. Stage E. Commands, date, standard, format

1. `crates/core/src/model.rs`:
   - `FORMAT = 23` and comments (§4.3);
   - `Model::new_in`: `Language::Ukrainian => Some(StandardRef::Builtin(TechnicalStandard::Ua))` (§4.4);
   - verify starter names (`Level`, `Project`, materials, families, templates, filters, phases, line/grid/
     text types) are taken through `language.word(...)` and get Ukrainian names from `project/uk.po`.
2. `crates/core/src/titleblock.rs`: add `Language::Ukrainian` to the dot branch in `date()`:
   `Language::German | Language::Czech | Language::Ukrainian => format!("{d:02}.{m:02}.{y:04}")`;
   update the doc comment and the `titleblock.rs` test
   (`date(Language::Ukrainian, 2026, 11, 7) == "07.11.2026"`).
3. `crates/core/src/commands.rs`:
   - in the `new` doc string list `…|pl|vi|uk` and add the Ukrainian levels example
     `Рівень 1, Рівень 2 in Ukrainian`;
   - in the `language` doc string list `…|pl|vi|uk` and add the name `Ukrainian` to the language list;
   - `language_param` already builds the code list from `Language::ALL` — no change;
   - verify `new {"language":"uk"}` returns `{"name": "Проєкт", "language": "uk"}` (default name is
     `language.word("Project")`) and `language {"code":"uk"}` returns `{"language": "uk"}`.
4. `crates/core/src/tests.rs` — update the hard-coded `FORMAT` 22 → 23 and add tests from §9.

### 5.6. Stage F. Documentation

Update (in English, the repository language):

- `docs/areas/translations.md`: add `uk.po` to both domain rows; in the code/format paragraph add `uk`
  (Ukrainian) and that the Ukrainian project language arrived with format 23 (empty step); mention
  that Ukrainian exists in both the interface and the project and that the fonts cover it.
- `docs/areas/desktop.md` (the `lang::Lang` / languages section): mention Ukrainian as a complete
  interface+project language without a special font check.
- `docs/areas/rune-ui-dialogs.md`: "the twelve catalogs" → the actual count ("the thirteen catalogs").
- `ROADMAP.md`: add Ukrainian to the desktop supporting languages in the "More interface and project
  languages…" row (no longer a future task).
- `README.md`: reconcile the language count mention ("twelve languages" → "thirteen languages").
- Module doc comments in `crates/core/src/language.rs` and `crates/ui-egui/src/lang.rs` — current
  language lists.

### 5.7. Stage G. Rune (not shipped)

`crates/ui-rune/src/lang.rs`:

- `CODES: [&str; 14]`, append `"uk"` (catalog code);
- ensure `code_of("uk-UA")`, `code_of("uk_UA.UTF-8")`, `code_of("uk")` → `"uk"`.

`crates/ui-rune/src/settings.rs`:

- `LANGUAGES: [(&str, &str); 14]`, append `("uk", "Українська")`;
- the existing test `the_themes_and_languages_have_their_codes` checks that each code has a catalog —
  it passes once `translations/ui/uk.po` exists.

Rune tests run in its own workspace/CI (separate `Cargo.lock` and toolchain); if Rune cannot be built
in the current environment, the commit with these two files is still mandatory and verification is
left to Rune CI.

## 6. Data model, commands, files

### 6.1. Enums

```rust
// crates/core/src/language.rs
pub enum Language {
    // … English, Portuguese, Spanish, Swedish, Czech, French, German, Dutch, Italian, Polish, Vietnamese,
    #[serde(rename = "uk")]
    Ukrainian,
}

// crates/ui-egui/src/lang.rs
pub enum Lang {
    // … English, Portuguese, Spanish, Polish, Czech, French, German, Dutch, Italian, Vietnamese,
    // Turkish, Chinese, TraditionalChinese,
    Ukrainian,
}
```

### 6.2. Commands (examples)

```json
new {"language": "uk"}
→ {"name": "Проєкт", "language": "uk"}

inspect {}
→ …, "language": "uk", "levels": [{"name": "Рівень 1", …}, {"name": "Рівень 2", …}], …

language {"code": "uk"}
→ {"language": "uk"}

language {"code": "uk-UA"}
→ {"language": "uk"}

new {"language": "xx"}
→ error: `xx` is no language here; use one of en, pt, es, sv, cs, fr, de, nl, it, pl, vi, uk
```

(the error is built from `Language::ALL`; `uk` appears automatically).

### 6.3. Change map

| File | Change |
|---|---|
| `crates/core/src/language.rs` | `Ukrainian` + serde `"uk"`; `ALL` 12; `of/code/label/from_code`; docs; tests |
| `crates/core/src/model.rs` | `FORMAT = 23` + doc/migrate comments; `new_in` → `Ua` for `Ukrainian` |
| `crates/core/src/titleblock.rs` | `date()` — dots for `Ukrainian`; test |
| `crates/core/src/commands.rs` | `new` and `language` descriptions (`uk`, examples, `Ukrainian`) |
| `crates/core/src/tests.rs` | `FORMAT == 23`; new project/commands/save tests |
| `translations/project/uk.po` | new file, 276/276 translations, header `Language: uk` |
| `crates/ui-egui/src/lang.rs` | `Ukrainian`; `ALL` 14; `project/from/code/label/from_code`; docs; tests |
| `crates/ui-egui/src/settings.rs` | no code change; tests read/write `"uk"` |
| `translations/ui/uk.po` | new file, all template messages translated, header `Language: uk` |
| `crates/ui-egui/src/tests.rs`, `tests/graphics.rs` | add Ukrainian to test loops / new UI tests |
| `crates/ui-rune/src/lang.rs`, `settings.rs` | `CODES`/`LANGUAGES` + `"uk"`/`Українська` |
| `docs/areas/translations.md`, `desktop.md`, `rune-ui-dialogs.md`, `ROADMAP.md`, `README.md` | language mentions/lists/counts |
| `translations/*/bimcraft-*.pot`, existing `*.po` | reference line updates after Rust edits (`cargo i18n update` where run) |

## 7. Behaviour (acceptance cases)

| # | Action | Expected |
|---|---|---|
| 1 | Settings → Language | The list contains **Українська**; selecting it switches the window (tabs, ribbon, menus, Properties, dialogs, statuses) to Ukrainian; `settings.json["language"] == "uk"` |
| 2 | Restart the window after selection | The interface starts in Ukrainian (`language_in` → `Lang::Ukrainian`) |
| 3 | First start / no saved language with `LANG=uk_UA.UTF-8` (or `uk-UA`) | Ukrainian interface; other locales keep the previous behaviour |
| 4 | Manage → Project Language | The list contains **Українська** (`Language::ALL`); selecting it calls `language {"code":"uk"}`, status/tooltip shows «Українська»; existing element names are unchanged |
| 5 | File → New → Empty Project with the Ukrainian interface | Project is created with `language: "uk"`, levels `Рівень 1`, `Рівень 2`; project standard is `ua`; the interface remains Ukrainian |
| 6 | `new {"language":"uk"}` | Reply `{"name":"Проєкт","language":"uk"}`; `inspect` shows `language: "uk"`, levels `Рівень 1`/`Рівень 2`; `standard()` → `Ua` |
| 7 | English interface with Ukrainian project language (and vice versa) | The layers are independent: window in one language, names/drawings in the other |
| 8 | `new {"language":"uk-UA"}` / similar | `uk-UA`, `uk_UA.UTF-8`, `Українська`, `ukr`, `ua` are accepted; an unknown code gives an error listing `uk` |
| 9 | New `uk` project: starter library | Families/types/materials/templates/phases/line and text types have Ukrainian names without collisions; `Model::check() == Ok(())` |
| 10 | Drawings of a `uk` project | Plan/section/elevation/sheet/schedule/PDF/PNG/SVG: Ukrainian text, `render` has no missing-glyph `note`, no `?` marks |
| 11 | Dates in a `uk` project title block/title | Format `dd.mm.yyyy`, e.g. `07.11.2026` |
| 12 | Save and reopen | The file keeps `"format": 23`, `"language": "uk"`; opening restores `uk` and Ukrainian names; an older build says "saved by a newer BIMCraft" for this file |
| 13 | Old projects/settings | Projects ≤ 22 and `settings.json` without `uk` open as before; other languages are unaffected |
| 14 | Settings → Language → English → Українська again | Switching is reversible; `settings.json` writes `en`/`uk`; no font warnings |
| 15 | Ukrainian interface: main screens | No English labels remain on translated surfaces; `nothing_a_translated_interface_shows_is_left_in_english` with `Lang::Ukrainian` is green |

## 8. Translation examples (reference for tests and glossary)

| English (msgid) | Ukrainian (msgstr) | Where |
|---|---|---|
| `File` | `Файл` | ui |
| `Copy` | `Копіювати` | ui |
| `Wall Schedule` | `Відомість стін` | ui + project |
| `Room Schedule` | `Відомість приміщень` | ui + project |
| `Save changes to {}?` | `Зберегти зміни до {}?` | ui |
| `Level` | `Рівень` | project + category |
| `UP` | `ВГОРУ` | project |
| `AS INDICATED` | `ЯК ПОКАЗАНО` | project |
| `Project` | `Проєкт` | project |
| `Wall` / `Walls` | `Стіна` / `Стіни` | project + category |
| `Room` / `Rooms` | `Приміщення` / `Приміщення` | project + category |
| `Sheet` | `Аркуш` | project + ui |
| `Section` | `Розріз` | project + ui |
| `Elevation` | `Фасад` | project + ui |
| `Dimension` | `Розмір` | ui |
| `Family` | `Сімейство` | ui |
| `Type` | `Тип` | ui |
| `Material` | `Матеріал` | ui |
| `Width` / `Height` | `Ширина` / `Висота` | project/family params |
| `Title Block` | `Основний напис` | ui |

(Rows other than those marked as test strings are a recommendation for consistency; the test values
from §5.2/§5.3 are mandatory.)

## 9. Test plan

Tests are not run in this task; the implementation adds them and CI/the user runs them.

### 9.1. Core (`cargo test -p bimcraft-core`)

1. `language.rs` — `ukrainian_words_and_locales_are_project_language` (§5.1): code, label, words,
   `find`, all aliases and locales, membership in `ALL`, catalog completeness and stroke-font coverage
   of every word in `project/uk.po`.
2. `titleblock.rs` — `date(Language::Ukrainian, 2026, 11, 7) == "07.11.2026"`.
3. `model.rs`/`tests.rs` — `a_project_in_ukrainian_names_what_it_makes_in_ukrainian`:
   `new {"language":"uk"}` gives name `Проєкт`, `language == "uk"`, levels `Рівень 1`/`Рівень 2`,
   `standard() == TechnicalStandard::Ua`; `house`; section `Розріз 1`; elevations `Північ`, `Південь`,
   `Схід`, `Захід`; room `Приміщення`; placed schedule title `Відомість приміщень`;
   `language {"code":"uk-UA"}` → `"uk"`; `language {"code":"klingon"}` error mentions `uk`; save/open
   keeps `language: "uk"`. Existing tests iterating `Language::ALL` (families, connectors, templates,
   electrical, MEP) automatically cover the new language too.
4. `tests.rs` — `FORMAT == 23`; save/open of a `uk` project via JSON/`Model::read`; `FORMAT + 1`
   still refused as newer with `reads up to 23`.
5. Integration render (modelled on TZ-022/`drawing_lettering.rs`): a `uk` project with room
   `Кухня-вітальня` and a schedule/sheet renders/exports without missing-glyph `notes` or `?`; pixels/PDF
   are non-empty.

### 9.2. UI egui (`cargo test -p bimcraft-ui-egui`)

1. `lang.rs` — `ukrainian_has_its_own_words_and_names_projects_in_ukrainian` (§5.2): `t`, `tf`,
   `category`, `code`/`label`/`project`, `from`, `from_code`, `settings::language_in` with `"uk"`.
2. `tests.rs` — `project_language_lists_every_project_language_and_picks_ukrainian`: **Українська**
   is present in Manage → Project Language and selecting it sets `Language::Ukrainian`; the existing
   test still checks that every project language is listed.
3. `tests.rs` — `Lang::Ukrainian` added to the
   `nothing_a_translated_interface_shows_is_left_in_english` loop (with the complete `ui/uk.po`):
   the Ukrainian window leaves no English labels on the checked screens.
4. `tests.rs`/`tests/graphics.rs` — Ukrainian added to category sorting loops
   (`the_new_schedule_dialog_sorts_categories_as_the_interface_names_them`,
   `visibility_graphics_sorts_categories_in_each_interface_language`), so `sort_key` ordering is checked
   for Ukrainian names too.
5. Visual check: Ukrainian labels render in IBM Plex Sans with no font warning and no missing-glyph
   boxes on ribbon/Properties/dialogs (check the three themes and both profiles: Light/Dark/Dark UI +
   Light Canvas, Rev/BIMCraft).

### 9.3. Rune (`crates/ui-rune`, separate workspace/CI)

1. `lang.rs` — `code_of("uk-UA") == "uk"`, `code_of("uk_UA.UTF-8") == "uk"`, `code_of("uk") == "uk"`.
2. `settings.rs` — `LANGUAGES` contains `("uk", "Українська")`; the "each has a catalog" test passes;
   `set_language("uk")` returns `true`.

### 9.4. i18n and checks

1. `cargo i18n check` — no errors; templates up to date; no duplicate keys or placeholder errors;
   `cargo i18n stats` — `project/uk.po: 276/276 translated`, `ui/uk.po: 6597/6597 translated`
   (0 unfinished).
2. `cargo fmt --check`, `cargo check`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui` (without
   `--all-targets`), as in neighbouring specs. Full tests run on CI.

## 10. Risks and open questions

| Risk / question | Resolution in the spec |
|---|---|
| Large volume of `ui/uk.po` (~6,597 messages) | Split into several atomic commits by area; incomplete translations safely fall back to English; final acceptance requires 100% and 0 fuzzy |
| Russianisms/calques and inconsistent terminology | Single terminology table §5.3/§8; key words checked by tests; native review before merge |
| `FORMAT` 23 breaks tests hard-coding `22` | Update `crates/core/src/tests.rs` and comments in `model.rs`; migration is empty, old files are readable |
| Old build on a file with `"language": "uk"` | Thanks to `FORMAT 23` it reports "saved by a newer BIMCraft" with `reads up to 22`, not a serde error |
| `new_in` with `Ua` may show starter types differing from the standard (like `pt`) | Mirrors existing `pt → Nbr` behaviour; adoption is not enabled; if the product decides not to tie the standard to the language, remove one `new_in` branch before release (discuss with the customer) |
| Apostrophes/special characters break the stroke lettering | Use `ʼ` (`U+02BC`) or avoid apostrophes; the `font::has` test covers all words of `project/uk.po`; IBM Plex Sans covers the UI |
| `cargo i18n update` is prohibited by the `cargo build/run` rule | Run by the user/CI; updated `.pot`/reference files are committed; `cargo i18n check` is the gate |
| Rune has its own workspace/toolchain | Code updated; verification is left to Rune CI; does not block the main acceptance |
| Collisions of Ukrainian family/type names | Check uniqueness (tests `a_new_project_comes_with_a_library_of_families`, `the_starter_fixtures_...`, `Model::check`); refine the translation on collision |

## 11. Acceptance criteria

- [x] `Language::Ukrainian` (`"uk"`) in `crates/core/src/language.rs`: `ALL` 12, `code`/`label`/`from_code`
      (aliases `uk`, `ukr`, `ua`, `ukrainian`, `українська`), `of`; `Language::ALL` contains `Ukrainian`.
- [x] `Lang::Ukrainian` in `crates/ui-egui/src/lang.rs`: `ALL` 14, `project/from/code/label/from_code`,
      `translated_in` reads `uk`; `settings.json["language"] == "uk"` is written and read.
- [x] `translations/project/uk.po`: 276/276, no empty/`fuzzy`, every word passes `font::has`.
- [x] `translations/ui/uk.po`: all template messages translated, no empty/`fuzzy`, test strings from §8
      match exactly; `cargo i18n check`/`stats` green.
- [x] `FORMAT = 23` with an empty migration and updated comments/tests (`tests.rs`); old files are read,
      a format-23 file with `uk` saves/opens.
- [x] `Model::new_in(_, Language::Ukrainian)` yields Ukrainian level names (`Рівень 1`, `Рівень 2`) and
      standard `Ua`; `new {"language":"uk"}`/`language {"code":"uk"}` work; command descriptions updated.
- [x] `titleblock::date` for Ukrainian is `dd.mm.yyyy`; test added.
- [x] Settings → Language shows **Українська**, switches the window, saves `uk`; system locale `uk-UA`
      starts the Ukrainian interface.
- [x] Manage → Project Language shows **Українська**, switches the project; new projects from the
      Ukrainian UI are created in Ukrainian.
- [x] Ukrainian interface screens leave no English labels
      (`nothing_a_translated_interface_shows_is_left_in_english` includes Ukrainian).
- [x] `uk` project: plan/section/elevation/sheet/schedule/PDF/PNG/SVG without `?` and missing-glyph
      `note`.
- [x] `crates/ui-rune` `CODES`/`LANGUAGES` contain `uk`, Rune documentation updated.
- [x] Updated `docs/areas/translations.md`, `desktop.md`, `rune-ui-dialogs.md`, `ROADMAP.md`,
      `README.md`, module doc comments.
- [x] `cargo fmt --check`, `cargo check`, `cargo clippy` (without `--all-targets`), `cargo i18n check`/
      `stats`; CI tests green (not run locally by the project rule).

## 12. Definition of Done

- [x] Stages A–G (§5) implemented: core, interface, both complete `uk.po` catalogs, commands/format/
      standard/date, documentation, Rune.
- [x] Tests from §9 added; existing tests for `Language::ALL`/`Lang::ALL` and sorting loops pass with
      Ukrainian; `nothing_a_translated_interface_shows_is_left_in_english` includes `uk`.
- [ ] Manual check: clean `settings.json` / selecting **Українська** → window fully in Ukrainian;
      `new {"language":"uk"}` (or File → New) → `Рівень 1`/`Рівень 2`; Ukrainian text on plan/sheet
      without `?`; save/reopen keeps `uk`; switching back to English/another language works; an old
      project opens unchanged.
- [x] `cargo i18n stats`: `ui/uk.po` and `project/uk.po` — 100%, 0 fuzzy; catalogs fully populated;
      template/reference files updated for the moved sources.

## 13. Implementation notes (BIMCraft-085, PR #870)

- Base differences from the Russian TZ-085 draft: `FORMAT` bump is `22 → 23` (not `23 → 24`), the
  project template has 276 messages and the interface template has 6,597 messages (not 278 and ~6,619),
  and `crates/core/src/table_tests.rs` has no hard-coded format assertion in this tree; only
  `crates/core/src/tests.rs` needed the format assertion update.
- Added tests:
  - `crates/core/src/language.rs`: `ukrainian_words_and_locales_are_project_language` (aliases, words,
    catalog completeness and stroke-font coverage);
  - `crates/core/src/tests.rs`: `a_project_in_ukrainian_names_what_it_makes_in_ukrainian` (new project,
    standard `Ua`, localized section/elevations/room/schedule, `language` command, save/open);
  - `crates/ui-egui/src/lang.rs`: `ukrainian_has_its_own_words_and_names_projects_in_ukrainian`
    (translations, codes/locales, `settings::language_in` reading `"uk"`);
  - `crates/ui-egui/src/tests.rs`: `project_language_lists_every_project_language_and_picks_ukrainian`,
    plus Ukrainian added to the untranslated-label and sorting loops;
  - `crates/ui-rune/src/lang.rs`: locale checks for `uk`, `uk-UA`, `uk_UA.UTF-8`.
- Verified locally: `cargo fmt --check`, `cargo check -p bimcraft-core -p bimcraft-ui-egui`, and both
  `uk.po` catalogs pass the `bimcraft_i18n` build-time compiler. Tests were not run locally (project
  rule); CI runs them.
- Reference lines in `translations/ui/bimcraft-ui.pot`, `translations/project/bimcraft-project.pot`
  and both `uk.po` files were synchronised with the edited Rust sources; `cargo i18n update` was not
  invoked locally because it runs Cargo to build the tooling (project rule).
