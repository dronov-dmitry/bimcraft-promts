# SPEC-103. BIMCraft: the family-in-use message (`delete_type`) names the specific element

- **Number:** SPEC-103
- **Date:** 2026-12-21
- **Status:** draft, implementation required
- **Task type:** Core (error text of the `delete_type` command) + documentation; the UI does not change
- **Base version:** BIMCraft 1.0.0-pre.1 (`BIMCraft-094`, `main` after `ed50747f4`)
- **Related files:** `crates/core/src/commands.rs` (`delete_type`, `entry_of`, doc `ALL`), `crates/core/src/library.rs` (`Model::library_uses`, `Model::lib_refs_mut`, `Element::lib_refs_mut`, `Kind`), `crates/core/src/assets.rs` (`users`, `User`, `describe`, `delete`), `crates/core/src/purge_tests.rs`, `crates/core/src/framing*_tests.rs`, `crates/core/src/curtain_tests.rs`, `crates/core/tests/grid_types.rs`, `docs/areas/families.md`, `docs/areas/desktop.md`; the UI display points are unchanged: `crates/ui-egui/src/browser.rs`, `crates/ui-egui/src/lib.rs` (`warning`), `crates/ui-egui/src/tests/browser_delete.rs`

## 1. The request and the current state

The user tries to delete the family `Family1` (Project Browser → Families → `Delete Family`, i.e. the command `delete_type {"family": "Family1"}`) and only gets:

```
delete_type: family `Family1` is used 1 time: change or delete what uses it first
```

The message does not make clear **which element or place** holds the family, and the user cannot find it in the model. The reason is that the user is not necessarily visible in the current view: it may be an instance on another level or in a hidden/dependent view, an annotation, a family door/window, an instance created by a plugin or script, a planting mix, a profile in a wall, or not an element at all — the heading of a section/elevation/level/grid/spot elevation type or a family in a standard definition.

What already exists in the code:

- **`delete_type`** (`crates/core/src/commands.rs`, ~31403–31430) obtains `(kind, name)` via `entry_of`, computes
  `used = m.library_uses().get(&(kind, name)).copied().unwrap_or(0)` and, when `used > 0`, returns `bad(c, format!("{label} `{name}` is used {used} time{}: change or delete what uses it first", …))`. No further information about the users is collected. `bad` adds the prefix `delete_type: ` and truncates the text at `MAX_MESSAGE = 2000` characters (`commands.rs` ~5505–5513).
- **`Model::library_uses`** (`crates/core/src/library.rs` ~749–757) counts visitor hits of `Model::lib_refs_mut` on a copy of the model, but does not remember who exactly referenced the entry. `Model::lib_refs_mut` (~1874–2090) walks:
  - elements — `Element::lib_refs_mut` (~1688–1848): `Component`, `Annotation`, `Door`/`Window` with `family: Some`, `PlantingArea.mix[]`, `Wall.sweeps[].profile` and others (via `family_and_type`, ~1570–1595);
  - type heading families (~1950–1977): `section_types[*]` (`heading.family`, `start_family`, `end_family`), `elevation_types[*].heading.family`, `level_types[*].heading.family`, `spot_elevation_types[*].heading.family`, `grid_types[*].heading.family`;
  - standards (~2046–2062): `standards[*].annotation_families`, heading families inside standard definitions.
- **`crates/core/src/assets.rs`** can already collect users: `users(m)` → `BTreeMap<(Kind, String), Vec<User>>` (~84–170), `User` (~35–75: `Element(Id)`, `Type { category, name, what }`, `Family(String)` and others), `describe(u, m)` (~284–300: `wall 100234`, `wall type Generic 200`, `material Oak`). `delete_assets` (~219–272) writes, for example: ``material `Oak` is used by component 100234, …: take it off them first``. But `users(m)` is suitable only for six asset kinds because of the `library_kind_listed` filter (~173–181) and does not walk type heading families or standards for `Kind::Family`.
- **The UI needs no changes.** `BimApp::run`/`exec_batch` put `Err(e)` into `status.text` (`crates/ui-egui/src/lib.rs` ~2824, ~2910), `browser_delete` and `Act::Do` likewise (`crates/ui-egui/src/browser.rs` ~714, ~1054). The error window `warning` (`ui-egui/src/lib.rs` ~9317–9365) wraps long text within the window width (380 px) and provides copy and close buttons. So it is enough to improve the text coming from the core.
- **Existing tests whose substrings must not break:** `purge_tests.rs:41–42` (`is used 1 time`), `framing_tests.rs:446–447`, `framing_floor_tests.rs:512` and `framing_roof_tests.rs:397` (`used 1 time`), `curtain_tests.rs` (`contains("used")`), `grid_types.rs:423` (the last grid type).

## 2. Goals

1. **A refusal to delete a family in use names the specific users.** After the previous part of the message (`… is used N time(s): change or delete what uses it first`) a list is printed: for an element — the category, ID, family and type (if any), and when present the level and position; for a non-element reference — the kind and name of the owner (a heading type, a standard).
2. **From the message the user can find the source:** the element ID is entered in the existing `Manage > Select by ID` (SPEC-098, the `select_by_id` command), and the category/type/level/position let one recognize it by eye or via properties.
3. **Completeness within `Model::lib_refs_mut`.** Every kind of reference to `Kind::Family` that `library_uses` counts must have a human-readable description; the sum of the contributions of the listed users equals `used`. The list must not be empty when `used > 0` for families.
4. **The same mechanism for the other `delete_type` kinds** — family type (`Kind::FamilyType`), category types (`Kind::Type`, including walls, floors, framing, etc.) and grid type (`Kind::GridType`): their in-use message is shared, and the user faces the same problem. The priority and mandatory scope is `Kind::Family` and `Kind::FamilyType`; the other kinds use the same code.
5. **Compatibility and predictability:** the previous key substrings and the meaning of the refusal are preserved; the list order is deterministic (elements by ascending ID, then non-element owners); at most 5 entries plus `and N more` are printed; with `used == 0` and for other errors the text does not change.
6. **No changes to the model, history, file format or UI:** only the error text and the updated documentation/command description.

## 3. Non-goals

- Do not change the refusal condition, the `Model::library_uses` counting, the reference set of `Model::lib_refs_mut`, the behaviour of `purge`/`unused_entries` and `delete_assets` (including its `assets`/`used_by` JSON in the Asset Manager).
- Do not add new commands, `delete_type` parameters, fields in the project file, a migration step or a `FORMAT` change.
- Do not expand the list of blocking references: if some reference is not counted by `library_uses`, the task does not force it to be counted. The list describes only those that already block deletion.
- Do not make elements clickable, do not select or open them automatically, do not add a new dialog — the UI stays as it is. `Delete Family` and type deletion keep going through the existing `delete_type`/`browser_delete`.
- Do not show the list on a successful deletion, on the errors "no such family/type", "last type", etc.
- Do not localize the core error text (all core messages are English) and do not add UI msgids/translations. Category and kind names remain English keys (`component`, `wall`, `section type`, `family`, `family type`, etc.).
- Do not change the text format of `delete_assets` and the Asset Manager; when reusing shared code, the `delete_assets` output must stay the same (checked by a test).

## 4. User scenario and the required message format

### 4.1. Main scenario: a family used by one instance

A project with the family `Family1` and one placed component `100234` (type `Type 1`, level `Level 1`, insertion point `[1000, 1000]` mm). The user presses `Delete Family` in the Project Browser. The expected error (full text with the command prefix):

```
delete_type: family `Family1` is used 1 time: change or delete what uses it first: component 100234 (Family1: Type 1, level "Level 1", at [1000, 1000] mm)
```

The previous part up to the last colon is preserved verbatim; the list follows after `: `, entries are separated by `, `. The user copies `100234`, opens `Manage > Select by ID`, pastes the ID and finds the instance; after deleting the instance the family is deleted in the usual way.

### 4.2. Several users

If the family is used by two components, both are listed, in ascending ID order:

```
delete_type: family `Chair` is used 2 times: change or delete what uses it first: component 100234 (Chair: Small, level "Level 1", at [1000, 1000] mm), component 100235 (Chair: Small, level "Level 1", at [2500, 1000] mm)
```

### 4.3. Describing one user

**A model element.** The mandatory base is `<category> <id>`: `Element::category()` (as in `assets::describe`) and the decimal ID without leading zeros, separated by a space. Examples: `component 100234`, `door 100240`, `window 100241`, `annotation 100242`, `planting 100243`, `wall 100201`. Additional parts go in parentheses separated by `, `, in this order; a missing part is omitted together with its comma:

1. **Family and type** (`<family>: <type>`) — if the reference is made via `family_and_type`/the element's family: `Component`, `Annotation`, `Door`/`Window` with `family: Some`, a `PlantingArea.mix[]` item (the family and type of exactly that item), a profile in `Wall.sweeps[]` (`<profile family>: <profile type>`). Example: `component 100234 (Family1: Type 1, …)`. For a reference to an ordinary type (`Kind::Type`) the type is already named at the start of the message, so it need not be repeated (it is enough to have `<category> <id>` and, if present, the level/position).
2. **Level** — `level "<name>"` if `Model::level_of(e)` returns a level with a non-empty name. The name is in double quotes; quotes inside the name need not be escaped (names are ordinary text), but line breaks are replaced with a space so as not to break the error line.
3. **Position** — `at [x, y] mm` if the element has an insertion point `at` (e.g. `Component.at`, `Annotation.at`, `PlantingArea.at`); numbers in millimetres, without changing the project units. For elements without an `at` field (walls, floors, etc.) do not print this part.

**Non-element references.** For type heading families (they are not model elements and cannot be found via Select by ID):

- `section type "<type name>" (heading family)` — `section_types[*].heading.family`;
- `section type "<type name>" (start family)` / `(end family)` — `section_types[*].start_family` / `end_family`;
- `elevation type "<type name>" (heading family)`;
- `level type "<type name>" (heading family)`;
- `spot elevation type "<type name>" (heading family)`;
- `grid type "<type name>" (heading family)`;
- `standard "<standard name>" (annotation family)` — `standards[*].annotation_families`;
- `standard "<standard name>" (heading family)` — a heading family in the standard's types (one may refine the standard type kind: `(section type "…" heading family)`, etc., but the standard name and the word `standard` are mandatory).

The type/standard name is the key/`name` from the model, in double quotes.

**Repeated references of one owner.** If the same element/type/standard references the entry several times (e.g. a `PlantingArea` with two items of the same family mix, or a wall with two sweeps of one profile), it is shown in the list as **one** entry, and after its description ` (N uses)` is appended, where `N` is the number of references of that owner. Example: `planting 100243 (Family1: Type 1, level "Level 1", at [0, 0] mm) (2 uses)`. The number at the start (`is used N time(s)`) remains the number of all references from `library_uses` and equals the sum of the contributions of all users.

### 4.4. Order, limit and dropping the list

- **Order:** first model elements by ascending `Id`; then non-element owners — by kind (section, elevation, level, spot elevation, grid, standard) and name; within one owner — by reference kind (`heading`, `start`, `end`; `annotation`, `heading`). Identical descriptions are not duplicated (duplicates are merged into `(N uses)`).
- **Limit:** at most `5` entries in the text (`SHOWN = 5`). If there are more than 5 unique users, the first 5 are printed and the tail ` and {N} more`, where `N = total − 5` (no comma before `and`, in the `delete_assets` style). Example: `…, component 100238 (…) and 2 more`. The number of references at the start (`is used 7 times`) remains the full one. IDs/names of the sixth and following do not get into the text.
- **An empty list with `used > 0`** (protection against future/uncovered references): exactly the previous message is printed without the `: …` tail (no dangling colon, empty parentheses or `and 0 more`). For all current reference kinds from section 4.5 the list must be non-empty.
- **`used == 0`:** deletion proceeds as before; no error text is formed.
- **Other `delete_type` refusals** (no family/type, the last type of a category/family/grid, invalid parameters) do not change.

### 4.5. Reference kinds that must get into the list

The list is built from the same places that `Model::lib_refs_mut` walks for the corresponding entry:

| `delete_type` entry | Who can use it | How to name it |
|---|---|---|
| `Kind::Family` (`{"family": name}`) | `Element::Component`; `Element::Annotation`; `Element::Door`/`Element::Window` with `family: Some`; `Element::PlantingArea.mix[]`; `Element::Wall.sweeps[].profile`; `section_types` (`heading.family`, `start_family`, `end_family`); `elevation_types`/`level_types`/`spot_elevation_types`/`grid_types` (`heading.family`); `standards` (`annotation_families`, headings of the standard types) | `<category> <id> (<family>: <type>, level "…", at [x, y] mm)`; `section type "…" (heading/start/end family)`; `… type "…" (heading family)`; `standard "…" (annotation/heading family)` |
| `Kind::FamilyType` (`{"family": f, "type": t}`) | elements referencing this family type: `Component`, `Annotation`, `Door`/`Window`, `PlantingArea.mix[]` items (and other places where `family_and_type`/`lib_refs_mut` yields `Kind::FamilyType`) — exactly within `library_uses` | the same element descriptions; the type in parentheses is the one of this type |
| `Kind::Type(category)` (`{"category": cat, "type": name}`) | elements with this `type_name` (walls, floors, doors, etc.), as well as types referencing the type (e.g. a framing type of a floor/wall/roof, a room's floor/ceiling, curtain panels/mullions) — within `library_uses` | elements — `<category> <id>`; non-element owners — `<category> type "<name>" (… what …)` following `assets::User::Type` |
| `Kind::GridType` (`{"category": "grid", "type": name}`) | `Element::Grid` with this `type_name` | `grid <id>` (for a grid element the category is `grid`) |

If some reference is already counted by `library_uses` (so it blocks deletion) but is not described in the table, it must be described the same way and covered by a test — the goal is that with `used > 0` the user always sees who holds the entry. References that `library_uses` does not see are not added to the list (otherwise the list and the refusal would diverge).

### 4.6. Edge cases

- **A family with 15 instances:** `is used 15 times`, 5 entries in ascending ID order and ` and 10 more`; the model and history do not change.
- **A family type:** `delete_type {"family": "Chair", "type": "Small"}` when only `Small` is in use names only `Small` instances, without `Large`; `{"family": "Chair", "type": "Large"}` (free) is deleted as before. `{"family": "Chair"}` when only `Small` is in use names the users of that type.
- **An ordinary type:** `delete_type {"category": "wall", "type": "…"}` names the walls (`wall <id>`) that use it. `framing`, `grid` — analogously.
- **A type heading/a standard:** `section type "Section 1" (heading family)` / `standard "ГОСТ …" (annotation family)` instead of a silent counter. Checked by a test.
- **A reference from a `PlantingArea` with two items of the same family:** `is used 2 times`, one entry `planting <id> (…) (2 uses)`.
- **One element references both the family and its type** (an ordinary `Component`): for `delete_type {"family": …}` it appears once in the family list; for `delete_type {"family": …, "type": …}` — in the type list. No duplicates.
- **An adaptive family:** an ordinary `Element::Component`; the refusal lists its ID just as for an ordinary one; the behaviour of adaptive properties does not change.
- **An empty/strange name** (quotes, spaces, Unicode): the name is printed in quotes as is; line breaks and control characters are replaced with a space; no panics and no truncation in the middle of a character (`bad` cuts by `char_indices`).
- **Very long names/many references:** the limit of 5 keeps the message within `MAX_MESSAGE = 2000`; `bad` will still truncate an emergency-long text, but the normal output with 5 entries must not be truncated.
- **Co-Work guest/host, plugins, MCP:** the error text is the same (there is one core); no new fields/commands.
- **An element deleted between frames:** the collector simply does not find it in the model and skips it; no panic.
- **Several `delete_type` calls in one `browser_delete` (transactions):** the error remains a transaction error with the same text; elements already deleted in the batch are rolled back by the existing mechanism.

## 5. Proposed solution and alternatives

### 5.1. Recommended solution

1. **A user collector with context** — in `crates/core/src/assets.rs` (where `User`/`describe` already live) or next to `delete_type` in `commands.rs`. Introduce a `pub(crate)` function (e.g. `used_by(m: &Model, kind: &Kind, name: &str) -> Vec<UsedBy>`) that returns the unique users of the entry in the order from 4.4 with the reference count of each. Requirements:
   - it walks the same places as `Model::lib_refs_mut` for this entry: elements via an `Element::lib_refs_mut`-compatible walk (keeping the element ID and the context of `family_and_type`/`PlantingArea.mix`/`Wall.sweeps`), type headings (`section_types`, `elevation_types`, `level_types`, `spot_elevation_types`, `grid_types`) and standards (`standards`) — manually, as in `Model::lib_refs_mut` (~1950–1977, ~2046–2062), because the callback `f` does not report the owner;
   - it does not filter by `library_kind_listed`: it works for `Kind::Family`, `FamilyType`, `Type`, `GridType` and others;
   - it deduplicates by owner, summing the reference count; sorting and limiting the output happens in `delete_type`, not inside the collector (the collector returns the full unique list so the sum can be checked and `N more` computed);
   - it does not change the existing `assets::users`/`assets` JSON and the `delete_assets` output; shared code only via a separate function/mode that does not break `assets_tests`.
2. **Description** (`describe_used_by` or an extension of `User`/`describe` for the new path, but not for `delete_assets`): formats an entry per 4.3 — `<category> <id>`, family/type, level, position; for types/standards — the kind, name, `what`. For names with spaces/quotes — in quotes; for element IDs — without quotes. The `(N uses)` part is appended if the contribution > 1.
3. **Forming the text in `delete_type`** (`commands.rs`, after the `used > 0` check and before returning):
   - build the list only when `used > 0`;
   - if the list is non-empty: `format!("{label} `{name}` is used {used} time{}: change or delete what uses it first: {shown}", …)`, where `shown` is up to `SHOWN = 5` descriptions separated by `, `, and when there is a remainder `format!(" and {rest} more")`;
   - if it is empty — keep the previous `format!` without the tail.
   - Do not change `label`/`name`/`used` or the refusal predicate; the "last type" checks remain after the in-use check in the current order.
4. **Documentation and help for agents:** update the `delete_type` command description in `crates/core/src/commands.rs` (`ALL`, ~4157) — that the in-use refusal lists the users (ID/category/type, headings/standards, limit 5); update `docs/areas/families.md` (~303–305) and, if needed, `docs/areas/desktop.md` (~19, Project Browser `Delete Family`/`browser_delete`), describing the format and how to find the element via `Select by ID`.
5. **Tests** — see section 8.

### 5.2. Why not the other options

- **Only an ID without category/type:** worse for the user (an ID says nothing about the entity and does not hint where to look), and the `assets::describe` format is already accepted in the project (`wall 100234`). Category and type are the minimally useful set.
- **The full list without a limit:** with hundreds of instances it turns the error into an endless sheet and may hit `MAX_MESSAGE`/the status window; 5 + `and N more` keeps it useful and compact.
- **Reusing `describe`/`users` unchanged:** `users` filters only 6 asset kinds (`library_kind_listed`) and does not walk type headings and standards — for `Kind::Family` the list would be empty or incomplete; moreover, changing the `delete_assets` text would break its contract.
- **Changing the signature of `Model::lib_refs_mut`/`library_uses`:** this is a public visitor used for reassigning names/GUIDs on save and migration; passing the owner context there would touch a lot of code and the format. A separate collector is safer.
- **Counting users instead of `library_uses`:** risk of diverging from the existing refusal condition; `library_uses` stays the source of `used`, and the collector only describes the same users (a test checks the sums agree).
- **Clickable links/auto-selection:** that is a UI task, the core knows nothing about tabs/selection; an ID and the existing `Select by ID` are enough for the request.
- **Changing the UI status window:** it already wraps and copies long text; nothing to change.

## 6. Where to look in the code

- `crates/core/src/commands.rs`:
  - `bad` and `MAX_MESSAGE` (~5505–5513) — the `delete_type: ` prefix and truncation;
  - the `delete_type` description in `ALL` (~4157) and `entry_of` (~31084–31115) — parsing `{"family"}`, `{"family","type"}`, `{"category","type"}`;
  - `delete_type` (~31403–31430) — the current refusal text, the check order;
  - `family_users` (~24696–24701) — an example of walking elements by family (without category/level; not used in `delete_type`);
  - `select_by_id` (~7380) — the existing element lookup by ID (for manual verification; do not call it in the implementation).
- `crates/core/src/library.rs`:
  - `Kind::label` (~99–130): `family`, `family type`, `<category> type`;
  - `Model::library_uses` (~749–757): the source of `used`;
  - `family_and_type` (~1570–1595): where `Kind::Family`/`Kind::FamilyType` arise;
  - `Element::lib_refs_mut` (~1688–1848): `Wall.sweeps` (~1705–1710), `Door`/`Window` (~1734–1737), `Component` (~1748–1756), `Annotation` (~1757), `PlantingArea` (~1758–1762), others;
  - `Model::lib_refs_mut` (~1874–2090): elements, type headings (~1950–1977), standards (~2046–2062);
  - `unused_entries` (~850+) — unchanged, only for cross-checking.
- `crates/core/src/assets.rs`: `User` (~35–75), `users` (~84–170), `library_kind_listed` (~173–181), `delete` (~219–272), `describe` (~284–300).
- `crates/core/src/model.rs`: `Element::family` (~4616), `Element::category` (~4695), `Model::level_of` (~10102) — the sources of the description fields; `Component` (~2890, fields `family`, `type_name`, `level`, `at`).
- `crates/core/src/headings.rs`: `HeadingFamily` (~131), `Heading` (~168), `SectionType` (`heading`, `start_family`, `end_family`); `crates/core/src/standards.rs`: `StandardDefinition` (`annotation_families`, ~646).
- Tests: `crates/core/src/purge_tests.rs` (the `chair` helper, the family refusal ~95–99; types ~36–45), `framing_floor_tests.rs` (~512), `framing_roof_tests.rs` (~397), `framing_tests.rs` (~446–447), `curtain_tests.rs` (~96–101, ~407–408, ~1075), `crates/core/tests/grid_types.rs` (~423–446), `assets_tests.rs` (`delete_assets`/`used_by` texts), `crates/ui-egui/src/tests/browser_delete.rs`.
- UI (only for understanding, no edits): `crates/ui-egui/src/browser.rs` (`Act::Do` ~714, `browser_delete` ~1001–1056, `family_node` ~1823), `crates/ui-egui/src/lib.rs` (`run` ~2824, `exec_batch` ~2910, `warning` ~9317–9365), `crates/ui-egui/src/status.rs`.
- Documentation: `docs/areas/families.md` (~303–305, `delete_type`/`library_uses`), `docs/areas/desktop.md` (~19, `browser_delete`), `crates/core/CLAUDE.md` if needed but do not change it without need.

## 7. Acceptance criteria

1. **One element user.** A project with the family `Family1` and one component `X` (type `Type 1`): `delete_type {"family": "Family1"}` returns an error containing the previous part ``family `Family1` is used 1 time: change or delete what uses it first`` and then `: component <X>`, `Family1: Type 1`; preferably the level and position too. The model, history, `dirty` did not change; the family and the component are still there.
2. **Findability.** The ID from the message is a valid element ID in the model (equal to `s.model.elements`), and the element is found by it via `select_by_id`/`Manage > Select by ID`; the category in the message matches `Element::category()`; the type matches `Element::family()`/the element type.
3. **Several users and order.** Two or more elements: all (up to the limit) are listed separated by `, ` in ascending ID order; `is used N times` with the correct `N`.
4. **Limit.** With 6+ unique users exactly 5 entries and ` and {N} more` are shown; the IDs/names of the rest are absent from the text; the total number at the start of the message remains full; the message is not truncated by `MAX_MESSAGE`.
5. **Reference kinds.** The family message covers: `Component`; `Annotation`; `Door`/`Window` with a family; `PlantingArea.mix[]`; `Wall.sweeps[].profile`; `section_types` (`heading`, `start_family`, `end_family`); `elevation_types`, `level_types`, `spot_elevation_types`, `grid_types` (`heading.family`); standards (`annotation_families`, headings). For each kind the list is non-empty and names the owner per 4.3. (At minimum cover by tests a component, a type heading or standard, and one non-component element; the rest if possible.)
6. **Consistency with the counter.** For any verifiable case the sum of the contributions of the listed users (including ` (N uses)`) equals `used` from `library_uses`; with `used > 0` for a family the list is not empty. References invisible to `library_uses` do not get into the list.
7. **A family type and ordinary types.** `delete_type {"family": "Chair", "type": "Small"}` names only `Small` instances (and not `Large`); `delete_type {"category": "wall", "type": "…"}` names walls `wall <id>`; a grid type — grids `grid <id>`; the previous "last type" refusal without a list is preserved.
8. **Free entries and other errors.** An unused family/type is deleted as before, no error is formed; the messages about the last type, a missing family/type and invalid parameters have not changed verbatim.
9. **Compatibility.** All existing tests checking the substrings `is used 1 time`, `used 1 time`, `used`, `is its family's last type…` stay green; `delete_assets` and the `assets` JSON (`used_by`) did not change (their tests are green); there are no new fields in the JSON of successful responses or the project file.
10. **UI and performance.** The error text fully lands in `status.text` and is shown by the existing `warning` window with wrapping/copying (checked by a UI test); on a successful deletion of a free type the user collector is not called (no extra model walk); on a refusal one model walk is acceptable.
11. **Documentation.** The `delete_type` description in `ALL` and `docs/areas/families.md` (and `docs/areas/desktop.md` if it describes the refusal) state that the refusal lists the users with ID/category/type (and headings/standards), up to 5 entries + `and N more`, and that the element can be found via `Select by ID`.
12. **Edge cases.** Repeated references of one owner (`PlantingArea` with two items) give one entry and ` (2 uses)` with `is used 2 times`; names with spaces/Unicode are printed in quotes without panics; a missing level/position leaves no dangling commas/parentheses.

### Tests (mandatory)

Add core tests (in `crates/core/src/purge_tests.rs` or a new module, e.g. `crates/core/src/delete_type_tests.rs`; if a new module, register it in `lib.rs`/`tests.rs` per the project's accepted rule) and one UI test:

- **`delete_type_of_a_used_family_names_the_component_that_uses_it`**: the family `Family1`/`Chair` with a type, a component placed (the `chair`/`component` helper from `purge_tests.rs`), remember the ID; `delete_type {"family": …}` → the error contains ``family `…` is used 1 time``, `change or delete what uses it first: component <id>`, the family and type names; the model/history/family did not change; `select_by_id` with this ID finds the element.
- **`delete_type_of_a_used_family_lists_every_user_in_order_and_caps_the_list`**: 7 components of one family (different IDs in creation order); the error contains `is used 7 times`, the first 5 `component <id>` in ascending ID order, ` and 2 more`; the IDs of the sixth and seventh are absent; the deletion still refuses.
- **`delete_type_of_a_used_family_names_a_used_type_heading_and_a_standard`**: build a model with a heading family (e.g. a `section_type` with `heading.family`/`start_family` or a `grid_type` with `heading.family`) and/or a standard with `annotation_families`; the error contains `section type "<name>" (heading family)` / `standard "<name>" (annotation family)`; the counter and the refusal are correct. (If a heading is hard to create by command, build it via the existing `Session`/`Model` API as the neighbouring tests do.)
- **`delete_type_of_a_family_names_an_annotation_a_door_a_planting_mix_and_a_wall_sweep`** (or several tests by kind): check that each non-component element (`Element::Annotation`, `Door`/`Window` with a family, `PlantingArea.mix`, `Wall.sweeps`) gets into the list with its category/ID and family type. For a `PlantingArea` with two items of the same family — one entry and ` (2 uses)` with `used 2 times`.
- **`delete_type_of_a_family_type_names_only_instances_of_that_type`**: `Chair: Small` and `Chair: Large` are placed; `delete_type {"family": "Chair", "type": "Small"}` names only the `Small` component, and `Large` (if free) is deleted as before; `delete_type {"family": "Chair"}` names the users of both used types.
- **`delete_type_of_an_ordinary_type_names_the_elements_that_use_it`**: a wall with its own type (or a created `Spare 100` with a placed wall): `delete_type {"category": "wall", "type": …}` contains `wall type`, `wall <id>`; for `framing`/a grid type — analogously with at least one test; the last-type messages did not change.
- **`delete_type_without_users_and_last_type_messages_are_unchanged`**: a free family/type is deleted; "last type" and "no such type/family" return the previous text; with `used == 0` there is no list in the errors.
- **`the_used_by_list_and_library_uses_agree_for_a_family`**: on a model with several reference kinds (elements + heading + standard + repeat) the sum of the collector's contributions equals `library_uses`; with `used > 0` the list is not empty.
- **`delete_assets_keeps_its_message_and_assets_json_is_unchanged`**: a regression in `assets_tests.rs` — the `delete_assets` text (`… is used by …: take it off them first`) and the `assets`/`used_by` fields did not change after the shared code.
- **A UI test in `crates/ui-egui/src/tests/browser_delete.rs`** (e.g. `deleting_a_used_family_in_the_browser_shows_which_element_uses_it`): a project with a family and a component; in the Project Browser delete the family (`Delete Family`/`Delete`); `status.error == true`, `status.text` contains `family \`…\` is used 1 time`, `component <id>` and the type; the status window displays the text (check `get_by_label`/wrapping if the helper allows it); the model and history did not change.
- **Regression:** `purge_tests.rs`, `framing_tests.rs`, `framing_floor_tests.rs`, `framing_roof_tests.rs`, `curtain_tests.rs`, `crates/core/tests/grid_types.rs`, `assets_tests.rs`, `browser_delete.rs` and the neighbouring browser tests stay green.

Manual verification (if there is a GUI):

1. Open a project with the family `Family1` that has at least one instance (including on a hidden view/another level or created by a plugin) → Project Browser → Families → right click on the family → `Delete Family`.
2. In the error window see `family \`Family1\` is used 1 time: change or delete what uses it first: component 100234 (Family1: Type 1, level "…", at […, …] mm)`; copy the ID with the Copy button.
3. `Manage > Select by ID` → paste the ID → `OK`: the element is selected (found even if the view/level is hidden). Delete the element → `Delete Family` again → the family is deleted.
4. Repeat for a family type (`Delete Type` of a family type), for an ordinary wall type (deleting a used type from properties/browser), for a family used by a type heading/standard: the message shows which type/standard holds the family.
5. Check a family with 7+ instances: 5 entries + `and N more`, the counter is full; the error window wraps and does not clip the text.

## 8. Limitations, compatibility and notes

- **Only the core and documentation** (`crates/core`, tests, `docs/areas/*`). The UI, the file format (`FORMAT`), the commands/their parameters, the JSON of successful responses, `assets` and `delete_assets` do not change.
- **Language:** the error text is English, like all core messages (agents/scripts read it). No new `msg!`/`ui_msg!`/msgids or translations are required; if new user-facing messages appear in the text (they must not), update `translations/ui/bimcraft-ui.pot` and all `*.po` per the project rule, keeping the obsolete blocks.
- **`used` is the number of references, not of unique owners.** This is the existing `library_uses` semantics (e.g. a `PlantingArea` with two items of one family or a wall with two sweeps of one profile give 2). Do not change it; in the list the owner appears once with ` (N uses)`. The tests check that the sum of the contributions equals `used`.
- **Performance:** `library_uses` already clones the model; call the list collector only when `used > 0`, i.e. on the refusal path, not on a successful deletion. One additional model walk per error is acceptable.
- **Text safety:** names from the model (families/types/levels/standards) may contain spaces/Unicode/quotes — print them in quotes, replace line breaks/control characters with a space; do not panic on empty/missing fields. `bad` cuts at a character boundary and up to `MAX_MESSAGE` (2000); the normal output with the limit of 5 must not reach truncation.
- **Backwards compatibility:** the substrings `is used {N} time(s)`, `change or delete what uses it first`, `delete_type: ` are preserved; new information is added only after them via `: `. For free entries and other errors the text is the previous one. Scripts/agents parsing the message by prefix/substrings are not broken.
- **Do not change** `library_uses`/`unused_entries`/`purge`, do not try to auto-delete/detach dependencies or change the user's selection; `Delete` in the Project Browser still handles the refusal via the existing path (`browser_delete` → `Err(e)` → `status`).
- **Checks after implementation** (per the repository and user rules): formatting and static checking (`cargo fmt --all -- --check`, `cargo check -p bimcraft-core`, if needed `cargo clippy -p bimcraft-core -- -D warnings` — without `--all-targets` and test profiles if restricted by the rules). Running tests is per the project/user rules; if running is restricted, state in the report "tests were not run (per the rule), verification is yours" and list the added test cases. There are no new dependencies.
