# SPEC-041. Alphabetical order and consistent category names when creating a schedule

Status: **draft**, implementation required
Date: 2026-11-26
Project: BIMCraft 036 (Rust; clean `main` 73aceea. `crates/ui-egui/src/properties.rs` —
`new_schedule_window` :4543, window and category loop :4550–4567; `crates/ui-egui/src/lang.rs` —
`category` :249, `multicategory` :325, `Lang`, `set`/`get`; `crates/core/src/schedule.rs` — `OWN` :282,
`categories()` :736, `built()` :745, `MULTI` :249; `crates/ui-egui/src/lib.rs` — `lang::set(self.lang)`
:2561; `crates/ui-egui/src/graphics.rs` — Visibility/Graphics already sorts categories :1169, Filters
dialog :492; tests `crates/ui-egui/src/tests.rs` :4597, `crates/ui-egui/src/tests/mep.rs` :553,
`crates/ui-egui/src/tests/graphics.rs` :3/:15)
Source: remarks of 2026-11-26. In the **View > Schedules > Schedule/Quantities…** window the category
list follows the `OWN` table order rather than the alphabet: property line, room, door, window, wall,
curtain panel, mullion, floor… Finding the needed category among 35 rows and a 260 px scroll area is
hard, and the order looks random. Besides, category names are written inconsistently: almost all are in
Title Case (`Cable Trays`, `Property Lines`, `Mass Floors`, `Multi-Category`), while `rebar` is shown at
all as a raw lower-case key.
Related: SPEC-035 (tables and legends on sheets), SPEC-032 (material takeoffs), SPEC-011.1
(category and filter order), SPEC-040 (interface working rules).
Task type: order and appearance of names in the interface. The core, model, file, category keys and
`FORMAT` do not change.
Original document: `ТЗ-041-алфавитный-порядок-категорий-ведомости.md` (Russian); this file is its
English translation.

> **In short.** In the **New Schedule** window the **Multi-Category** row stays first (it is not a model
> category but a kind of schedule), and the other 35 categories go **alphabetically by the name the user
> sees** in the current interface language. Sorting is done at draw time in `properties.rs`;
> `schedule::categories()` and the `OWN` order are not touched, so schedules, defaults and CLI/MCP
> messages stay as they were. Diacritics are folded (`Ściany` → `sciany`, `Ống` → `ong`) so the list reads
> alphabetically in Polish and Vietnamese too, instead of drifting to the end because of Unicode code
> points.
>
> **Consistent name appearance.** Every category the schedule offers is named in **Title Case**: every
> word starts with a capital letter, the remaining letters of the word are lower case — `Cable Trays`,
> `Property Lines`, `Mass Floors`, `Multi-Category`, `Rebar`. Almost all English names already look like
> this; only `rebar` remains a raw key, and it gets the `Rebar` branch. Internal keys (`wall`,
> `cabletray`, `rebar`), commands, JSON and files stay lower case. The rule is pinned by tests: the full
> rule for English names (both numbers, all 36 rows); in the other languages only the first capital
> letter is checked, and the words inside a translation follow the spelling of that language.

## 0. General working rules

1. Language — Russian (this document); code, comments and strings — English; dialog strings — `msg!`/`t()`.
2. Tests — only on request; CI separately. `check`, `build`, `clippy` (without
   `--all-targets`), `fmt --check`, `i18n check` are allowed. The tests below are described but are not
   run without a separate request.
3. **Commits are atomic.** One commit — one logically complete change: (a) the sort key and the
   dialog, (b) the `Rebar` branch and i18n, (c) tests, (d) documentation. Unrelated changes are not
   mixed.
4. Before a commit — `git diff` and `git status`; do not capture build artifacts, temporary files or
   other people's changes.
5. After a push — wait for green CI; if it fails, find the cause, fix it in a separate atomic commit and
   repeat until the run is successful.
6. No new dependencies; no `unsafe` is added. The local `icu_collator` is not connected.
7. **`FORMAT` is not raised.** The model, `.bimc`, category keys and the `OWN` order do not change; old
   projects open as they are.
8. `.md` files in the project follow the project's language; this spec is a personal document,
   translated here into English.

## 1. The problem

| What | Now | Consequence |
|---|---|---|
| Source of the list | `schedule::categories()` returns `OWN` in declaration order (`propertyline`, `room`, `door`, `window`, `wall`, …) | the order has no meaning for the user |
| New Schedule dialog | `for cat in once(MULTI).chain(schedule::categories())` (`properties.rs:4553`) | Multi-Category first, then the table order |
| Row label | `lang::category(cat, true)` (`properties.rs:4554`) | the user sees the translation, but the order remains a "rough English draft" |
| List size | 35 categories in `ScrollArea::max_height(260.0)` | the needed row has to be found by eye and by scrolling |
| Name appearance | almost all English names are already Title Case (`Cable Trays`, `Property Lines`, `Mass Floors`, `Multi-Category`), but `rebar` is a raw lower-case key | the list looks untidy, and `rebar` leaks the internal key |
| A new category | added to `OWN` wherever convenient for the author; the label is whatever the author writes | both the order and the name appearance diverge again |
| Visibility/Graphics | already sorts categories by displayed name: `tops.sort_by_cached_key(\|(_, name)\| name.to_lowercase())` (`graphics.rs:1169`) | in Polish and Vietnamese the order is imprecise: `Ściany`/`Ống` drift to the end |
| Filters (View Filters) | the category grid follows `schedule::categories()` (`graphics.rs:492`) | another list, another behaviour; out of scope here |

The `OWN` order is not arbitrary for the code: it determines the default Multi-Category schedule rows
(`built()`), the category grid order in the Filters dialog (`graphics.rs:492`), the `schedule` error text
("there are schedules of: …") and the field order. Therefore `categories()` must not be changed: that
would change behaviour unrelated to the dialog.

Category keys (`wall`, `door`, `cabletray`, `rebar`) are part of the API: commands accept them
(`schedule {category: "walls"}`, `filter`, `parameter`), scripts, MCP and files write them. Their case
does not change: the rule concerns only **displayed names**.

## 2. Goals

1. In **New Schedule** the categories go **alphabetically by displayed name** in the current interface
   language; **Multi-Category** stays the first row.
2. Sorting accounts for diacritics the way a human reads them: `Ściany` on `S`, `Ống` on `O`, `Đường`
   on `D`, not after `Z`.
3. The order is deterministic: equal keys keep the original `OWN` order (stable sort), the list does not
   "jitter" between frames.
4. **Consistent name appearance:** every category the schedule offers (35 from `schedule::categories()`
   and `MULTI`), in singular and plural, is written in **Title Case**: every word starts with a capital
   letter, the remaining letters of the word are lower case — `Cable Trays`, `Property Lines`,
   `Mass Floors`, `Multi-Category`, `Rebar`.
5. `rebar` gets the proper name `Rebar` instead of the raw key; this also fixes the name
   `Rebar Schedule` instead of `rebar Schedule`. The other 35 names already follow the rule and do not
   change.
6. Internal keys, commands, JSON, `.bimc` and `FORMAT` do not change.
7. `schedule::categories()`, `OWN`, `built()`, schedule defaults and CLI/MCP messages stay unchanged.
8. **One sort key for all category lists:** Visibility/Graphics already sorts categories
   (`graphics.rs:1169`), but by `to_lowercase()`; it moves to `lang::sort_key`, so in Polish and
   Vietnamese the order matches New Schedule.
9. Row selection, automatic name substitution (`Beam Schedule`, `Beam Schedule 2`, …) and schedule
   creation work as before.
10. Tests check the actual row order in the dialog and the actual name appearance — in both numbers, in
    English and in the other interface languages.
11. No new dependencies; `FORMAT` does not change.

## 3. Non-goals

- Do not change the order of `schedule::categories()` and the `OWN` table in the core.
- Do not change `Element::category()` keys (`wall`, `door`, `rebar`, …) or command/file JSON.
- Do not change the default Multi-Category row order (`built()`) or the field order.
- Do not sort the category grid in the **Filters** dialog (View Filters, `graphics.rs:492`): that is a
  separate list with four columns; if desired, it is the next task. Visibility/Graphics, on the
  contrary, **is** in scope: it is already sorted, but moves to the shared `lang::sort_key`.
- Do not change the names of non-model categories or service labels with abbreviations (`CAD Import`,
  `3D View`, `SPDA`): they are not part of `schedule::categories()`. Rule §7 applies to schedule
  categories.
- Do not sort categories in New Family, Type Selector, Properties, Project Browser, parameter dialogs
  and other places beyond what follows from `lang::category` itself.
- Do not add full locale-aware sorting (ICU, `icu_collator`, `unicode-collation`): a new dependency is
  forbidden; folding Latin diacritics is enough.
- Do not lower-case German nouns or "align" translations to English Title Case: in German nouns already
  start with a capital, and in French, Spanish and Italian function words (`de`, `di`, `des`) stay lower
  case.
- Do not change the dialog height/scrolling/layout, the 340 px width or the OK/Cancel behaviour.
- Do not change the `schedule {name, category}` logic.

## 4. Key decision

**Sort at dialog draw time by the name shown to the user; keep Multi-Category as a separate first row.
Bring schedule category names to Title Case at the source (`lang::category`); almost all are already
like that, so in practice only the `rebar` branch is added.**

| Option | Consequence |
|---|---|
| Sort `schedule::categories()` in the core | `built()` (default Multi-Category rows), the Filters grid, error texts and tests would move; the sort would be English, not in the interface language |
| Sort by the canonical English key | the order is stable, but in Portuguese and Vietnamese the list does not look alphabetical |
| **Sort in the dialog by displayed name (with folded diacritics)** | the core is untouched, the list is truly A–Z in every language; the cost is one line of code and a small sort key |
| Capitalise "on the fly" in `lang::category` | guarantees the appearance but breaks translations and acronyms, hides real strings from translators and requires stop words for every language |
| **Add a `rebar` branch to `lang::category`** | the other 35 names are already Title Case; the sources match the interface, and tests catch a regression |

The sorting change is local, in `crates/ui-egui/src/properties.rs`:

```rust
ScrollArea::vertical().max_height(260.0).show(ui, |ui| {
    // Multi-Category first, as Revit's list has it; the rest as the window names them.
    let mut categories = schedule::categories();
    categories.sort_by_cached_key(|cat| lang::sort_key(&lang::category(cat, true)));
    for cat in std::iter::once(schedule::MULTI).chain(categories) {
        if ui.selectable_label(d.category == Some(cat), lang::category(cat, true)).clicked() {
            // unchanged: the name follows the category
        }
    }
});
```

Why **`sort_by_cached_key`** rather than `sort_by_key`: the key is a `String`, and the cache computes it
once per row per frame instead of on every comparison. 35 rows are negligible, but the behaviour is
predictable and without extra allocations.

Why **Multi-Category first**: it is not a model category but a schedule mode (a row per element of
several categories). Mixing it with `Mass Floors`/`Mullions` by the letter `M` would hide the mode among
the categories. If the user demands a strictly alphabetical list, that changes with one line
(`categories.push(schedule::MULTI)` before sorting); the decision in this spec is "Multi-Category on top,
the alphabet of categories below".

## 5. The sort key `lang::sort_key`

In `crates/ui-egui/src/lang.rs`, next to `category`:

```rust
/// A key that sorts a name the way a reader reads it: lower case, with the Latin diacritics of the
/// languages the window speaks folded onto their letters. `Ściany` sorts as `sciany`, `Ống` as `ong`.
pub fn sort_key(name: &str) -> String {
    name.chars().flat_map(char::to_lowercase).map(fold_latin).collect()
}

fn fold_latin(c: char) -> char {
    match c {
        // a
        'á' | 'à' | 'â' | 'ã' | 'ä' | 'å' | 'ā' | 'ă' | 'ą' => 'a',
        // c
        'ç' | 'ć' | 'č' => 'c',
        // d
        'ď' | 'đ' => 'd',
        // e
        'é' | 'è' | 'ê' | 'ë' | 'ē' | 'ė' | 'ę' | 'ě' => 'e',
        // g
        'ğ' => 'g',
        // i
        'í' | 'ì' | 'î' | 'ï' | 'ī' | 'į' => 'i',
        // l
        'ł' => 'l',
        // n
        'ñ' | 'ń' | 'ň' => 'n',
        // o
        'ó' | 'ò' | 'ô' | 'õ' | 'ö' | 'ø' | 'ō' | 'ő' | 'ơ' => 'o',
        // r
        'ř' => 'r',
        // s
        'ś' | 'š' | 'ş' | 'ș' => 's',
        // t
        'ť' | 'ț' | 'ţ' => 't',
        // u
        'ú' | 'ù' | 'û' | 'ü' | 'ū' | 'ů' | 'ű' | 'ų' | 'ư' => 'u',
        // y
        'ý' | 'ÿ' => 'y',
        // z
        'ź' | 'ż' | 'ž' => 'z',
        // Vietnamese tone-marked vowels, precomposed
        'ạ' | 'ả' | 'ấ' | 'ầ' | 'ẩ' | 'ẫ' | 'ậ' | 'ắ' | 'ằ' | 'ẳ' | 'ẵ' | 'ặ' => 'a',
        'ẹ' | 'ẻ' | 'ẽ' | 'ế' | 'ề' | 'ể' | 'ễ' | 'ệ' => 'e',
        'ỉ' | 'ị' => 'i',
        'ọ' | 'ỏ' | 'ố' | 'ồ' | 'ổ' | 'ỗ' | 'ộ' | 'ớ' | 'ờ' | 'ở' | 'ỡ' | 'ợ' => 'o',
        'ụ' | 'ủ' | 'ứ' | 'ừ' | 'ử' | 'ữ' | 'ự' => 'u',
        'ỳ' | 'ỵ' | 'ỷ' | 'ỹ' => 'y',
        other => other,
    }
}
```

Rules:

- Comparison is ordinary `String`/`Ord` after folding; for folded Latin letters this is the expected
  A–Z (space first, then digits, then letters).
- Anything not listed (Cyrillic, Hanzi, digits, punctuation) stays as it is. This is deliberate: the
  Chinese interface sorts by code points, not by pinyin; proper sorting for it is a separate task and a
  new dependency.
- Equal keys (for example `Sciany` and `Ściany`) are resolved by the stable sort: rows stay in `OWN`
  order. This is deterministic and does not "jump".
- `sort_key` is a pure function without `unwrap`/`panic!`, suitable for a unit test.

Examples:

| Name | Key | Where it goes |
|---|---|---|
| `Ściany` | `sciany` | between `Sciany` and `Stropy`, not after `Walls` |
| `Ống` | `ong` | on `O`, not after `Z` |
| `Đường` | `duong` | on `D` |
| `Áreas` | `areas` | on `A` |
| `Cửa đi` | `cua di` | on `C` |
| `Walls` | `walls` | on `W`, as before |

## 6. The New Schedule dialog

Only the loop in `new_schedule_window` changes (`crates/ui-egui/src/properties.rs:4551–4567`):

1. `let mut categories = schedule::categories();`
2. `categories.sort_by_cached_key(|cat| lang::sort_key(&lang::category(cat, true)));`
3. `for cat in std::iter::once(schedule::MULTI).chain(categories) { … }`
4. The loop body does not change: `selectable_label`, writing `d.category`, automatic `d.name`
   substitution through `tf("{} Schedule", &[&lang::category(cat, false)])`, and the name-taken check.
5. `Multi-Category` is not in the sorted vector, so it cannot "drift" into the middle.

Properties:

- The list re-sorts on every frame. If the interface language changes while the dialog is open
  (`lang::set` in `lib.rs:2561`), the list immediately re-reads in the new language — no cache is needed.
- All 35 rows are still created (an ordinary `ScrollArea`, not `show_rows`), so rows outside the visible
  area exist and are reachable by a test through the accessibility tree even if they are not on screen.
- Row selection and the schedule name do not depend on position: the logic works with `cat`, not with an
  index.

### 6.1. Consistency with Visibility/Graphics

Visibility/Graphics already sorts categories by displayed name (`graphics.rs:1169`), but with the key
`name.to_lowercase()` — without diacritic folding. So that "alphabetical" has one definition in all
category lists:

1. In `graphics.rs:1169` replace `tops.sort_by_cached_key(|(_, name)| name.to_lowercase())` with
   `tops.sort_by_cached_key(|(_, name)| lang::sort_key(name))`.
2. Update the test `crates/ui-egui/src/tests/graphics.rs:15`: compute the expectation through
   `lang::sort_key`, and add `Lang::Polish` and `Lang::Vietnamese` to the language list. The first test
   (`:3`) does not change: its labels (`Cable Trays`, `Cables`, `Ceilings`) are already Title Case.
3. Nothing else in V/G changes: rows, search, subcategories, folding, columns and overrides stay as they
   are. Subcategories go under their category in the set order and are not sorted by this key.

The **Filters** dialog (View Filters, `graphics.rs:492`) stays in `schedule::categories()` order (§3): it
is a separate four-column grid, and sorting it is the next task if it is wanted.

## 7. Consistent category name appearance

### 7.1. The rule

For every category **New Schedule** offers (the 35 keys of `schedule::categories()` and `MULTI`), in
**both** singular and plural:

1. The name is split into words at spaces and hyphens.
2. Every word starts with a capital letter (`char::is_uppercase`).
3. The remaining letters of the word are lower case (`char::is_lowercase`); digits and signs inside a
   word stay as they are.

This is **Title Case**: `Cable Trays`, `Property Lines`, `Mass Floors`, `Curtain Panels`,
`Structural Columns`, `Multi-Category`. The hyphen is a word boundary, so both parts of
`Multi-Category` are capitalised. Schedule category names have no function words (`of`, `de`, `di`), so
no exceptions are required; the rule is simple — every word starts with a capital.

Examples of correct names: `Walls`, `Doors`, `Cable Trays`, `Curtain Panels`, `Down Conductors`,
`Earthing Conductors`, `Framing Members`, `Mass Floors`, `Property Lines`, `Strip Footings`,
`Structural Columns`, `Multi-Category`, `Rebar`.

### 7.2. What changes in `lang::category`

A check of the English names in `crates/ui-egui/src/lang.rs` (`category` :249) shows that 34 of the 35
categories in `schedule::categories()` and `MULTI` are **already Title Case**, including
`multicategory` → `Multi-Category`. Only the `rebar` branch is missing: the function currently returns
the raw key `rebar`.

| Key | Before | After |
|---|---|---|
| `rebar` | no branch, the raw key `rebar` is shown | `Rebar` (both numbers; the word is uncountable) |

The other 34 lines of `schedule::categories()` and `MULTI` **do not change** — 35 unchanged names out of
36. Appendix A lists all 36 lines.

Why `rebar` is in scope: without a branch in `lang::category` it returns the key `rebar` itself, which
violates Title Case and leaks the internal key. The branch is added as `("Rebar", "Rebar")` through
`msg!`, so `cargo i18n` sees the string.

### 7.3. What does NOT change

- The keys `wall`, `door`, `cabletray`, `rebar`, `massfloor`, `multicategory`, etc. stay lower case:
  commands, scripts, MCP and files accept them.
- The English names of the other categories stay as they are: `Cable Trays`, `Property Lines`,
  `Mass Floors`, `Curtain Panels`, `Structural Columns`, `Strip Footings`, `Down Conductors`,
  `Earthing Conductors`, `Framing Members`, `Multi-Category` — these are already Title Case.
- The subcategory `curtainpanel` in Visibility/Graphics is called `Curtain Panels` (`ui_msg!`,
  `graphics.rs:165`) — it matches the schedule category name and does not need changing.
- Schedule names in the project (`schedule::builtin`, `VIEWS`) are not renamed: `builtin` compares names
  case-insensitively (`schedule.rs:140–145`), so `Multi-Category Schedule` is still recognised as the
  standard schedule.
- Names that are not part of `schedule::categories()` (`CAD Import`, `3D View`, `SPDA`) are not touched.
- Translations are not normalised "on the fly" to English Title Case: their texts stay as they are, so
  German nouns are not broken and "Chemins De Câbles" is not made out of "Chemins de câbles".

### 7.4. Translations (PO)

Only one English `msgid` changes: `Rebar` is added (contexts `category` and `category-plural`). Order:

1. Add the `rebar` branch to `lang::category`.
2. Run `cargo i18n update` (allowed): two new `Rebar` entries appear.
3. Fill them in every `translations/ui/*.po`. If there is no translation, the English fallback `Rebar`
   is acceptable, but it is better to fill them in.
4. `cargo i18n check` — green.

The other 35 names do not change their `msgid`, so existing translations are not shifted or lost. If
some translation starts with a lower-case letter or violates Title Case **by the rules of its own
language**, that is fixed separately; mechanically capitalising translations is not allowed (§7.3).

### 7.5. What has to be fixed in existing tests

**Name expectations do not need changing.** `Multi-Category`, `Cable Trays`, `Curtain Panels`,
`Structural Columns`, `Strip Footings`, `Down Conductors`, `Earthing Conductors`, `Framing Members`,
`Mass Floors` and the rest are already Title Case, so the tests `tests.rs:4602/:4607`,
`tests/browser.rs:70`, `tests/framing.rs:190`, `tests/mep.rs:122/:664`, `tests/structure.rs:308/:382`
stay as they are.

Only the Visibility/Graphics tests change because of the sort key (§6.1), not because of the names:
`tests/graphics.rs:15` — `to_lowercase()` → `lang::sort_key` and add Polish/Vietnamese.

The new §9.5 test on `rebar` will fail on the raw key before the branch is added — that is expected.

## 8. Order in the English interface

The expected list (Multi-Category + 35 categories) is in Appendix A. It is produced automatically; the
test should not hard-code it without need, but this is exactly the order the user must see in the English
interface.

## 9. Test plan

All tests are in `crates/ui-egui/src/tests.rs` next to the existing New Schedule tests
(`a_multi_category_schedule_is_made_from_the_new_schedule_dialog_…` :4597), except the unit test of the
key — in `lang.rs`. Tests are written before the code (project rule), but are run only on request.

### 9.1. Helper: the dialog rows from top to bottom

There is no need to read the order by pixels: the accessibility tree returns nodes in draw order, and the
list rows lie between the `Category:` and `Name:` labels. This is robust to scrolling: even rows that have
gone beyond the visible area remain in the tree.

```rust
/// The category rows of the New Schedule dialog, top to bottom, as the window draws them.
fn categories_in_the_new_schedule_dialog(h: &Harness<BimApp>, category: &str, name: &str) -> Vec<String> {
    use egui_kittest::kittest::{By, NodeT};
    let mut rows = Vec::new();
    let mut inside = false;
    for node in h.query_all(By::new()) {
        let Some(label) = node.accesskit_node().label() else { continue };
        if !inside {
            inside = label == category;
        } else if label == name {
            break;
        } else {
            rows.push(label);
        }
    }
    rows.dedup();
    rows
}
```

Notes:

- `category` and `name` are already translated labels (`crate::lang::t("Category:")`,
  `crate::lang::t("Name:")`), so the function works in any language.
- `dedup()` removes a possible duplicate text node inside a row button.
- If in the future the tree order stops matching the draw order, the fallback is a `rect()` filter: take
  nodes with `rect().top() > label("Category:").rect().top()` and the same left edge, then sort by `top`,
  as `new_family_of` (:87) does for family categories.

### 9.2. English interface: the exact alphabetical order

```rust
#[test]
fn the_new_schedule_dialog_lists_categories_alphabetically() {
    let mut h = app(BOX);
    press(&mut h, "View");
    press(&mut h, "Schedules");
    press(&mut h, "Schedule/Quantities…");

    let mut expected: Vec<String> =
        bimcraft_core::schedule::categories().iter().map(|c| crate::lang::category(c, true)).collect();
    expected.sort_by_key(|name| name.to_lowercase());
    expected.insert(0, crate::lang::category(bimcraft_core::schedule::MULTI, true));

    assert_eq!(categories_in_the_new_schedule_dialog(&h, "Category:", "Name:"), expected);
    assert_eq!(expected.first().map(String::as_str), Some("Multi-Category"), "Multi-Category stays first");
    assert_eq!(expected.get(1).map(String::as_str), Some("Beams"), "the first category after it");
}
```

Why the expectation is computed rather than hard-coded: when a category is added to `OWN`, the test keeps
checking the property "it is sorted", not a stale list. The English labels are pure ASCII, so
`to_lowercase()` here matches `sort_key` and does not mask a folding error. The exact English order is
additionally recorded in Appendix A for review.

### 9.3. Other languages: order by displayed name

```rust
#[test]
fn the_new_schedule_dialog_sorts_categories_as_the_interface_names_them() {
    use crate::lang::Lang;
    for language in [Lang::Portuguese, Lang::Spanish, Lang::Polish, Lang::Vietnamese] {
        let mut h = app(BOX);
        h.state_mut().lang = language;
        h.run();
        press(&mut h, crate::lang::t("View"));
        press(&mut h, crate::lang::t("Schedules"));
        press(&mut h, crate::lang::t("Schedule/Quantities…"));

        let rows = categories_in_the_new_schedule_dialog(
            &h,
            crate::lang::t("Category:"),
            crate::lang::t("Name:"),
        );
        assert_eq!(rows.len(), bimcraft_core::schedule::categories().len() + 1, "{language:?}");
        assert_eq!(rows[0], crate::lang::category(bimcraft_core::schedule::MULTI, true), "{language:?}");
        assert!(
            rows[1..].windows(2).all(|w| crate::lang::sort_key(&w[0]) <= crate::lang::sort_key(&w[1])),
            "{language:?} is not alphabetical: {rows:?}"
        );
    }
}
```

The problematic languages are the ones checked: Polish (`Ściany`), Vietnamese (`Ống`, `Đường`),
Portuguese and Spanish (frequent diacritics). If a translation changes later, the test does not break: it
checks the property, not a concrete list.

### 9.4. Unit test of the sort key

In `crates/ui-egui/src/lang.rs`, in `mod tests`:

```rust
#[test]
fn a_name_sorts_the_way_a_reader_reads_it() {
    let ordered = ["Áreas", "Bloques", "Cửa đi", "Đường", "Ống", "Ściany", "Stropy", "Walls"];
    for pair in ordered.windows(2) {
        assert!(
            sort_key(pair[0]) < sort_key(pair[1]),
            "{} should come before {}: {:?} vs {:?}",
            pair[0], pair[1], sort_key(pair[0]), sort_key(pair[1])
        );
    }
    assert_eq!(sort_key("Ściany"), "sciany");
    assert_eq!(sort_key("Ống"), "ong");
    assert_eq!(sort_key("Đường"), "duong");
}
```

The order in the array is chosen so that both initial diacritics (`Á`, `Ś`, `Ố`, `Đ`) and ordinary letters
are checked. Make sure that `Cửa đi` (`cua di`) really comes after `Bloques` and before `Đường` (`duong`),
and that `Ống` (`ong`) comes after `Đường` and before `Ściany` (`sciany`): this checks the folding of `ử`,
`đ`, `ố` and `ś`, and that Vietnamese letters do not drift to the end of the list.

### 9.5. English interface: every category name in Title Case

Both numbers are checked: the list shows the plural (`Walls`), and the automatic name substitution uses
the singular (`Wall Schedule`).

```rust
/// A label whose words each start with a capital and whose other letters are lower case. Words are
/// split at spaces and hyphens; the category labels have no lowercase particles of their own.
fn is_title_case(name: &str) -> bool {
    let words: Vec<&str> = name.split([' ', '-']).filter(|w| !w.is_empty()).collect();
    !words.is_empty()
        && words.iter().all(|word| {
            let mut chars = word.chars();
            chars.next().is_some_and(char::is_uppercase)
                && chars.all(|c| !c.is_alphabetic() || c.is_lowercase())
        })
}

#[test]
fn every_schedule_category_name_is_title_case() {
    use crate::lang::{category, set, Lang};
    set(Lang::English);
    for key in std::iter::once(bimcraft_core::schedule::MULTI)
        .chain(bimcraft_core::schedule::categories())
    {
        for several in [false, true] {
            let name = category(key, several);
            assert!(is_title_case(&name), "{key} (several: {several}): {name:?}");
        }
    }
}
```

The test fails on the current `rebar` (first letter lower case) and passes on the other 35 names
(34 categories and `Multi-Category`). If a category named `Some of the Walls` appears in the future, the
test will require `Some Of The Walls` — this is the deliberate "every word capitalised" rule; if
exceptions for function words are needed, they must be added to the rule and the test.

### 9.6. Other languages: a capital first letter

```rust
#[test]
fn every_schedule_category_starts_with_a_capital_in_every_interface_language() {
    use crate::lang::{category, set, Lang};
    for language in Lang::ALL {
        if language.is_chinese() {
            continue; // Hanzi has no case.
        }
        set(language);
        for key in std::iter::once(bimcraft_core::schedule::MULTI)
            .chain(bimcraft_core::schedule::categories())
        {
            for several in [false, true] {
                let name = category(key, several);
                assert!(
                    name.chars().next().is_some_and(char::is_uppercase),
                    "{language:?} {key}: {name:?} starts in lower case"
                );
            }
        }
    }
    set(Lang::English);
}
```

The test catches a raw key without a branch (`rebar` before the change) and a forgotten translation that
starts with a lower-case letter. Full Title Case is not applied to translations (§7.3): in French,
Spanish and Italian function words stay lower case, and in German nouns are capitalised. If a new category
without a branch in `lang::category` is added, the test fails on its key — that is the point.

### 9.7. Visibility/Graphics: the same key

A separate test is not needed: `crates/ui-egui/src/tests/graphics.rs` already has two tests for V/G
alphabetical order, and only the second one is updated:

1. `visibility_graphics_categories_follow_the_alphabet_of_the_displayed_names` (:3) — does not change:
   `Cable Trays`, `Cables`, `Ceilings` are already Title Case.
2. `visibility_graphics_sorts_categories_in_each_interface_language` (:15) — the expectation is computed
   through `lang::sort_key(n)` instead of `n.to_lowercase()`, and `Lang::Polish` and `Lang::Vietnamese`
   are added to the language list. This proves that V/G and New Schedule sort identically: `Ściany` and
   `Ống` stand on their own letters.

If the second test fails in Polish or Vietnamese, `graphics.rs:1169` still uses `to_lowercase()` rather
than `lang::sort_key`.

### 9.8. Regression: the core order and keys did not change

```rust
#[test]
fn the_core_category_list_keeps_the_models_order_and_keys() {
    let categories = bimcraft_core::schedule::categories();
    assert_eq!(categories.len(), 35);
    assert_eq!(categories.first().copied(), Some("propertyline"));
    assert_eq!(&categories[..4], ["propertyline", "room", "door", "window"]);
    assert!(categories.iter().all(|key| key.chars().all(|c| !c.is_uppercase())));
}
```

The test pins the §4 decision: sorting and name appearance are the interface's business, not the core's.
If someone tries to "simplify" and sort or capitalise `OWN`, the test fails and reminds them that `built()`,
Filters, commands and files would suffer.

### 9.9. Regression: row selection and the schedule name

The existing test `the_new_schedule_dialog_lists_the_categories_of_the_discipline_tabs_and_names_a_schedule_after_one`
(`tests/mep.rs:553`) already checks selecting `Pipes` and the name `Pipe Schedule`; the existing
`a_new_schedule_takes_its_fields_filter_and_sorting_from_schedule_properties`
(`tests.rs:4653`) — selecting `Rooms` and the further properties. Both must pass without changes.

A short test can additionally be added: select the **first row after Multi-Category** (in English that is
`Beams`) and check that the name became `Beam Schedule`, and OK creates the schedule. This catches the
case where sorting mixed up the displayed name and the category key:

```rust
#[test]
fn the_first_category_of_the_sorted_list_still_names_its_schedule() {
    let mut h = app(BOX);
    press(&mut h, "View");
    press(&mut h, "Schedules");
    press(&mut h, "Schedule/Quantities…");
    pick(&mut h, Role::Button, "Beams");
    let named = {
        use egui_kittest::kittest::NodeT;
        h.get_by_role_and_label(Role::TextInput, "Name:").accesskit_node().value()
    };
    assert_eq!(named.as_deref(), Some("Beam Schedule"));
    press(&mut h, "OK");
    assert_eq!(ids(&h, "schedule").len(), 1);
}
```

### 9.10. What to run (on a separate request)

```sh
cargo test -p bimcraft-ui-egui new_schedule
cargo test -p bimcraft-ui-egui alphabetically
cargo test -p bimcraft-ui-egui title_case
cargo test -p bimcraft-ui-egui a_name_sorts_the_way_a_reader_reads_it
cargo test -p bimcraft-core the_core_category_list_keeps_the_models_order_and_keys
```

Plus the usual project gates: `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`,
`cargo test --workspace` — per the repository rules and only on request.

## 10. i18n and documentation

- There are no new interface service strings: `sort_key` is an internal function. Only `Rebar` is added
  (contexts `category` and `category-plural`).
- `cargo i18n update` after adding `Rebar`; fill `translations/ui/*.po` (the fallback is the English
  `Rebar`). `cargo i18n check` — green.
- `docs/areas/schedules.md`: one phrase in the section about creating a schedule — "New Schedule lists
  Multi-Category first, then the categories alphabetically by the name the interface shows; category
  labels are Title Case (`Cable Trays`, `Property Lines`), while the model's own order
  (`schedule::categories`) and lower-case keys are unchanged."
- `docs/areas/views-and-graphics.md`: in the Visibility/Graphics section — "categories are listed
  alphabetically by the name the interface shows, with Latin accents folded (`lang::sort_key`), the same
  key a schedule's New Schedule list uses."
- `crates/ui-egui/CLAUDE.md`: no new module, the change stays in `properties.rs`, `lang.rs` and
  `graphics.rs`; the module map line does not need changing.
- `crates/core/CLAUDE.md`: no changes — the core is not touched.

## 11. Acceptance criteria

- [ ] In **New Schedule** the first row is Multi-Category, below it the 35 categories are alphabetical by
      displayed names.
- [ ] In the English interface the order matches Appendix A (Beams, Cable Trays, Cables, …, Wires).
- [ ] In Portuguese, Spanish, Polish and Vietnamese the list is sorted by visible names; `Ściany`, `Ống`,
      `Đường` stand on their own letters, not after `Z`.
- [ ] All 36 English names in singular and plural are Title Case: every word capitalised, the remaining
      letters of the word lower case; `Cable Trays`, `Property Lines`, `Multi-Category`, `Rebar`.
- [ ] In the other languages (except Chinese) the first letter is a capital; translations keep the
      spelling of their language.
- [ ] `rebar` is shown as `Rebar`, and the schedule name is `Rebar Schedule`, not `rebar Schedule`.
- [ ] The other 35 English names did not change: `Cable Trays`, `Curtain Panels`, `Structural Columns`,
      `Strip Footings`, `Down Conductors`, `Earthing Conductors`, `Framing Members`, `Mass Floors`,
      `Multi-Category` — as they were.
- [ ] `schedule::categories()` returns the previous `OWN` order and the previous lower-case keys;
      `built()`, the default Multi-Category rows, the category grid in the Filters dialog
      (`graphics.rs:492`) and CLI/MCP messages did not change.
- [ ] Visibility/Graphics sorts categories with the same `lang::sort_key`; in Polish and Vietnamese
      `Ściany` and `Ống` stand on their own letters; its tests are updated and green.
- [ ] Selecting any row still substitutes `«<Category> Schedule»`, and OK creates the schedule; the
      existing New Schedule tests pass without changes.
- [ ] `lang::sort_key` is a pure function; with equal keys the order is stable (`OWN` order).
- [ ] `FORMAT` did not change; `.bimc`, the model, keys and project files are untouched.
- [ ] There are no new dependencies and no `unsafe`.
- [ ] The §9 tests are written (and are run on a separate request); `check`, `build`, `clippy`,
      `fmt --check`, `i18n check` are green.
- [ ] The §10 documentation is updated.

## 12. Risks and questions

| Risk / question | Answer |
|---|---|
| Title Case is needed in translations too, not only in English | The spec requires Title Case for English names; translations keep the spelling of the language. Mechanical capitalisation would break French/Spanish/Italian prepositions (`Chemins De Câbles`), Czech and Polish norms. If Title Case is needed there too, a stop-word list per language is required — a separate decision |
| Multi-Category must be strictly alphabetical, not on top | §4 decision: on top, because it is a mode, not a category. If the user insists — add it to the vector before sorting (one line), adjust the §9.2 test |
| `Multi-Category` keeps the capital `C` after the hyphen | That is Title Case; the standard schedule name and `builtin` do not change |
| German nouns | `Tragende Stützen` is natural Title Case for German; full Title Case is not applied to translations, the §9.6 test requires only a capital first letter |
| Chinese | Hanzi has no case; the §9.6 test skips Chinese. Sorting is by code points; full collation is a separate task |
| Changing the `msgid` | Only `Rebar` changes; the other 35 names keep their `msgid` and translations. `cargo i18n update` adds two entries |
| `rebar` and other keys without a branch | The §9.5/§9.6 test fails on a raw key; the `Rebar` branch is added in this spec |
| Diacritic folding is incomplete (rare letters) | The table covers the interface languages and their actual category labels; the rest sorts by code points. Full collation is a new dependency, a separate task |
| Two names fold to one key | The stable sort keeps `OWN` order; the list is deterministic |
| Translations are updated and the order changes | That is intended: the alphabet is based on what the user sees. The §9.3 test checks the property, not the list |
| A new category in `OWN` | It automatically takes its place; the §9.2 test computes the expectation from `categories()`. If it has no branch in `lang::category`, the §9.5 test fails — protection against a raw key |
| Rows beyond the scroll area are not visible to the test | `ScrollArea` is not virtualized, all rows are in the accessibility tree; the fallback is the `rect()` filter (§9.1) |
| Sorting every frame is expensive | 35 rows and `sort_by_cached_key`; the cost is below the noise of drawing. No cache is needed and it would hinder a live language change |
| The Filters dialog (View Filters, `graphics.rs:492`) stays in `OWN` order | Out of scope; if desired, the next task with the same `lang::sort_key`. Visibility/Graphics, on the contrary, moved to the shared key |
| V/G and New Schedule sort differently | After §6.1 both use `lang::sort_key`; the `tests/graphics.rs:15` test with Polish and Vietnamese pins this |

## 13. Definition of Done

- [ ] `lang::sort_key` (+ `fold_latin`) in `crates/ui-egui/src/lang.rs`, without panics and `unwrap`.
- [ ] `new_schedule_window` sorts `schedule::categories()` by `lang::sort_key` and keeps
      Multi-Category first; the body of row selection and name substitution did not change.
- [ ] `graphics.rs:1169` (Visibility/Graphics) sorts with the same `lang::sort_key`; the
      `tests/graphics.rs:15` test is updated, Polish and Vietnamese are added.
- [ ] The `rebar` → `Rebar` branch is added to `lang::category`; the other English names did not change,
      translations were not reassigned.
- [ ] The core (`crates/core/src/schedule.rs`) is not touched; the `OWN`/`categories()`/`built()` order
      and the lower-case keys are as before.
- [ ] §9 tests: the exact English order, the property for pt/es/pl/vi, the key unit test, Title Case in
      both numbers, a capital first letter in every language (except Chinese), the core order/key
      regression, the schedule name regression, and the updated V/G test.
- [ ] `docs/areas/schedules.md` and `docs/areas/views-and-graphics.md` are updated; `cargo i18n check`
      is green.
- [ ] `FORMAT` did not change; there are no new dependencies.
- [ ] On a separate request: `cargo test -p bimcraft-ui-egui new_schedule`, `cargo fmt --check`,
      `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`.

## Appendix A. Expected order in the English interface

Below is the order and name appearance that must be produced after the change. The first row is special
(`Multi-Category`); the rest are strictly A–Z by displayed name; all English names are in Title Case.

| No. | Row | Category key |
|---:|---|---|
| 1 | Multi-Category | `multicategory` |
| 2 | Beams | `beam` |
| 3 | Cable Trays | `cabletray` |
| 4 | Cables | `cable` |
| 5 | Ceilings | `ceiling` |
| 6 | Circuits | `circuit` |
| 7 | Columns | `column` |
| 8 | Components | `component` |
| 9 | Conduits | `conduit` |
| 10 | Curtain Panels | `curtainpanel` |
| 11 | Doors | `door` |
| 12 | Down Conductors | `downconductor` |
| 13 | Ducts | `duct` |
| 14 | Earthing Conductors | `groundconductor` |
| 15 | Floors | `floor` |
| 16 | Footings | `footing` |
| 17 | Framing Members | `framingmember` |
| 18 | Levels | `level` |
| 19 | Mass Floors | `massfloor` |
| 20 | Masses | `mass` |
| 21 | Mullions | `mullion` |
| 22 | Pipes | `pipe` |
| 23 | Property Lines | `propertyline` |
| 24 | Railings | `railing` |
| 25 | Ramps | `ramp` |
| 26 | Rebar | `rebar` |
| 27 | Roofs | `roof` |
| 28 | Rooms | `room` |
| 29 | Sheets | `sheet` |
| 30 | Stairs | `stair` |
| 31 | Strip Footings | `stripfooting` |
| 32 | Structural Columns | `structuralcolumn` |
| 33 | Toposolids | `toposolid` |
| 34 | Walls | `wall` |
| 35 | Windows | `window` |
| 36 | Wires | `wire` |

Notes on order and appearance:

- `Cable Trays` comes before `Cables` because the space in the folded key (`cable trays` < `cables`)
  stands before `s`.
- `Mass Floors` comes before `Masses` for the same reason (`mass floors` < `masses`).
- `Rebar` stands after `Ramps` and before `Roofs`; it is no longer a raw key but a proper name.
- `Sheets` is the sheet list schedule; it stays in the category list as before.
- All rows except `Multi-Category` are plural, as in the list; the singular (`Beam`, `Cable Tray`,
  `Property Line`, `Rebar`, …) is used in the schedule name and is checked by the same §9.5 test.
