# SPEC-083. Command discoverability: wall profile, glazing and other non-obvious capabilities

- **Number:** SPEC-083
- **Date:** 2026-12-13
- **Status:** to implement
- **Addendum:** 2026-12-14 — examples in descriptions (§5.10) and machine capability evals (§5.11)
- **Related documents:** SPEC-082 (curtain wall of an arbitrary outline), `apps/bimcraft-cli/src/mcp.rs` (MCP catalog), `crates/core/src/commands.rs` (command registry), `crates/core/src/walls/profile.rs`, `docs/areas/levels-walls-roofs.md`, `docs/areas/desktop.md`, `docs/areas/plugins.md`
- **Project version current at the time of writing:** `BIMCraft-081`, `1.0.0-pre.1`

## 0. General rules of work

- The task is not to change model behaviour, but to make existing capabilities **visible and findable**; changes to the command surface must not break existing clients.
- Everything that enters the catalog is checked by a test; the catalog cannot stay silent about a capability that exists in the core.
- New texts go through i18n; search must work with both the task's localized words and English words.
- One stage (section 17) — one atomic commit, CI green.

## 1. Task

**The actual incident.** An agent was asked to "build a house project in BIMCraft" and built a glazed gable by a workaround: a glass plate in front of a solid wall. When asked "why isn't the glazing like in the photo", it answered that BIMCraft has no wall-profile editing and no non-rectangular openings. That is false: profiles with holes exist in the core (`Wall.profile`, `walls/profile.rs`), the app has an Edit Profile button, and `modify {id, profile}` works.

The cause of the error is not the model but **discoverability**: the capability exists, yet none of the paths the agent uses mentions it.

- `list_commands {"filter": "profile"}` returns an **empty array** (checked on `BIMCraft-081`).
- The `list_commands` description explicitly says: "`filter` matches part of an id, label or shortcut" (`apps/bimcraft-cli/src/mcp.rs:307`) — parameters and descriptions are not searched.
- `wall` has no `profile` in its parameters; `modify` has `…fields`, so it has no field list by definition.
- For a wall without a profile, `elements` has no `profile` field (`skip_serializing_if = "Vec::is_empty"`), so even reading the element does not reveal the capability.
- The words "a profiled wall" appear only in the prose of `dimension` and `curtain_part`, where an agent looking for "profile" never looks.

The result: **the absence of a line in a tool description was taken for the absence of a capability**. This is a systemic catalog failure, not a one-off oversight.

Goal: any agent or person who formulates a task in their own words ("cut a triangular opening", "glaze the gable", "bend the wall in plan") must find the right command by those words in one or two calls, and a negative conclusion about a capability must either be impossible or be explicitly refuted by the catalog.

## 2. State on `BIMCraft-081`

| What | Current state | Consequence |
|---|---|---|
| Wall profile in the model | `Wall.profile`, outline + holes, `walls/profile.rs`, `modify {profile}` | Works, but is invisible in the catalog |
| `list_commands` | `filter` — substring over `id`, `label`, `shortcut`; returns an array of `{id, label, menu, params, …}` | For "profile" — `[]` |
| `wall` parameters | `points, closed, type, level, top_level, top_offset, height, base_offset, arc, slant, location, attach_top, attach_base, room_bounding, room_area` | No `profile` field |
| `modify` parameters | `{id | ids, …fields}` + prose; `profile` is not named | The field cannot be found |
| `elements` | element serialization; empty fields are omitted | For a wall without a profile, `profile` is absent |
| Unknown field in `modify` | `deny_unknown_fields` — an error listing expected fields | The field is visible only if the name was already guessed |
| `schema` / `keywords` / `see_also` / capability index | none | No way to "ask what is possible" |
| Keywords in other languages | none | Searching for localized terms ("glazing", "profile", "opening") is impossible |

## 3. Goals

1. Make `edit_profile` a full catalog command (id, label, menu, shortcut, parameters, keywords).
2. Introduce command metadata: `keywords`, `see_also`, `since`, `writable_fields`; fill them in for non-obvious capabilities.
3. Teach `list_commands` to search by meaning: id, label, menu, shortcut, keywords, "see also" links, and on request — parameters as well.
4. Introduce the `schema` command: "which fields can I change on a wall?" — with kinds, constraints and examples.
5. Show in `elements` fields that are currently hidden when empty (`profile`), so reading an element itself reports the capability.
6. Maintain a capability index (`capabilities`) and the document `docs/capabilities.md`, checked by CI: every row references an existing command, every command references existing links.
7. Record the acceptance criterion as a table of natural-language queries: query → expected command.

## 4. Non-goals

- Do not change geometry or model behaviour (except adding `edit_profile`, which calls the same thing as `modify {profile}`).
- Do not search documentation or source code at runtime: only the catalog and static metadata.
- Do not build a new command-search UI (if the app has no ready field — limit this to the ribbon, Help and CLI/MCP).
- Do not rename existing commands or change the response format of `list_commands` (an array), so clients do not break.
- Do not translate keywords into all project languages at once: English + the project language, others fall back to English.

## 5. Key decisions

### 5.1. `edit_profile` — a first-class command, not just a field

```json
{ "id": 100006, "profile": [[[0,0],[8400,0],[4200,2941]]] }
{ "id": 100006, "sketch": [[[0,0],[8400,0]], [[8400,0],[4200,2941]]] }
{ "id": 100006, "reset": true }
```

- `id`, `profile` — outline and holes in the wall's axes `[along, up]`, mm (the same format as `Wall.profile`);
- `sketch` — lines solved as for floors (`crate::sketch`), with the same checks;
- `reset` — bring the rectangle back;
- `modify {id, profile}` remains and is documented as an alias;
- constraints (attached wall, curved, slanted, curtain wall cell) are checked by the same functions and reported in words, not codes.

Label: **Edit Profile**, menu: **Modify | Walls**; shortcut — a free one, consistent with `crates/core/src/shortcuts.rs` (if the app's button already has a key — take it).

### 5.2. Command metadata

```rust
pub struct CommandMeta {
    pub id: &'static str,
    pub label: &'static str,
    pub menu: Option<&'static str>,
    pub shortcut: Option<&'static str>,
    pub params: &'static str,
    /// Words the command is searched by; English in code, the rest in translations.
    pub keywords: &'static [&'static str],
    /// Task phrases with spaces: "triangular gable", "glaze the gable to the ridge".
    /// Searched like keywords: that is what people and agents actually write.
    pub phrases: &'static [&'static str],
    /// Commands that do the same thing or are needed together with this one.
    pub see_also: &'static [&'static str],
    /// The version the command first appeared in: "1.0", "1.1".
    pub since: &'static str,
}
```

For `edit_profile`:

```rust
CommandMeta {
    id: "edit_profile",
    label: "Edit Profile",
    menu: Some("Modify | Walls"),
    shortcut: None,
    params: "{id, profile | sketch | reset} the wall's shape in elevation: its outline and any holes, \
             loops of [along, up] mm from its start and its base; `sketch` solves lines into them; \
             `reset` brings the rectangle back. The wall must be straight, upright and, until SPEC-082, \
             unattached; a curtain wall may be attached",
    keywords: &["profile", "contour", "outline", "opening", "hole", "cut", "elevation", "shape",
                "glazing", "vitrage", "gable"],
    phrases: &["triangular gable", "glazed gable", "cut an opening", "wall profile"],
    see_also: &["modify", "wall", "curtain_part", "opening", "glazing"],
    since: "1.0",
}
```

Keyword rules:

- task words, not synonyms for the sake of synonyms: `profile`, `contour`, `opening`, `hole`, `glazing`, `gable`, `vitrage`;
- localized terms live in translations (for example the Russian words for profile, contour, opening, glazing, elevation, gable);
- the same keywords on different commands are allowed (search returns both — better than neither);
- a word is at most 24 characters, with no spaces; checked by a test;
- example phrases (with spaces) go in `phrases`: "triangular gable", "glaze the gable to the ridge", "cut an opening"; people write exactly these in a task, and exactly these must find the tool.

### 5.3. Search in `list_commands`

- `filter` searches a case-insensitive substring in: `id`, `label`, `menu`, `shortcut`, `keywords`, `phrases`, `see_also`;
- `docs: true` — additionally in `params` (more expensive, so on request);
- `brief: true` — only `id`, `label`, `menu` (as other apps do now), so the response does not grow;
- the response remains an array; ordering — matches by `id`/`label` first, then keywords, then `see_also`;
- an empty result is not silence: `[]` and the tool description says exactly what is searched.

Rewrite the tool description (`mcp.rs:307`):

> Every command with its id, label, Revit-style shortcut, parameters and the menu it sits in. `filter` matches part of an id, label, menu, shortcut, keyword (in English or the project's language) or a command it points to (`see_also`); `docs: true` also matches its parameter text. An empty list means no command says those words — check `capabilities` for what the program can do.

### 5.4. `schema`

```json
{ "category": "wall" }
{ "command": "edit_profile" }
{ "category": "glazing" }
```

The answer for a category is a list of fields:

```json
{
  "category": "wall",
  "fields": [
    {"name": "profile", "kind": "rings", "writable": true,
     "constraint": "outline + holes, [along, up] mm, from its start and base; straight, upright, unattached",
     "example": [[[0,0],[8400,0],[4200,2941]]], "since": "1.0"},
    {"name": "attach_top", "kind": "id", "writable": true, "constraint": "a roof or floor"},
    {"name": "height", "kind": "length", "writable": true, "constraint": "above 0; ignored with top_level"}
  ],
  "commands": ["wall", "edit_profile", "modify", "opening", "glazing"]
}
```

Completeness requirement: the `schema` table for a category must list **all** fields that `modify` accepts and no extra ones. This is checked by a test: for each category every field in the table is applied to an empty element and accepted, while a field that is missing from the table but present in the struct makes the test fail (an explicit exception list, with a comment).

### 5.5. `elements` shows hidden fields

A wall always has `profile` (`null` when empty) and `curtain` (`null`); a curtain wall has `host`, `opening`, `panes`. This does not change the file (empty fields are not written there), only the command response. Thus reading an element itself says: "a profile can be set".

### 5.6. An unknown field is not a dead end

Currently `deny_unknown_fields` produces an error with a list of fields. Requirements:

- the error remains and lists the fields (as now);
- a hint is added: `schema {category: "wall"} lists every writable field; see also edit_profile`;
- if the field is close to an existing one (Levenshtein distance ≤ 2) — "did you mean `profile`?";
- the message is available both in the MCP response and in the UI.

### 5.7. Capability index

```rust
pub struct Capability {
    pub topic: &'static str,      // "profile", "glazing", "opening", "shape-editing"
    pub question: &'static str,   // "How do I cut a non-rectangular hole in a wall?"
    pub commands: &'static [&'static str],
    pub docs: &'static [&'static str],
}
```

- the `capabilities {topic?}` command returns the rows; `docs/capabilities.md` is the same list for people;
- CI test: every `commands[i]` exists in the registry; every `docs[i]` is an existing file;
- the `profile` and `glazing` rows are mandatory (they are what failed in the anchor case).

Example row:

```json
{
  "topic": "profile",
  "question": "How do I cut a non-rectangular hole in a wall?",
  "commands": ["edit_profile", "opening"],
  "docs": ["docs/areas/levels-walls-roofs.md"]
}
```

### 5.8. Naming future commands

- id — a noun or `verb_noun` (`edit_profile`, `opening`, `glazing`), no longer than 24 characters;
- in `params` — at least one word a user would use to name the task;
- every new command must have non-empty `keywords` (CI) and `see_also` where it continues another command;
- an element field that `modify` accepts must be in `schema` and mentioned in the `modify` description.

### 5.9. Do not rely on other commands' prose

The words "a profiled wall" in the descriptions of `dimension` and `curtain_part` are a useful hint, but not a mechanism. After this task the profile must be found **by its own entry**, not by a mention in another command's text.

### 5.10. Examples instead of terms

A command description is written in task words, not only model terms. Every non-obvious command has **one concrete example** in `params` and one phrase in `phrases`:

| Command | Example in `params` | Phrase in `phrases` |
|---|---|---|
| `edit_profile` | "triangular gable 8400 × 2941 attached to a roof: `profile: [[[0,0],[8400,0],[4200,2941]]]`" | `треугольный фронтон` |
| `glazing` | "glazed gable from floor to ridge, grid 5 × 2" | `остеклить фронтон` |
| `opening` | "cut a triangular opening in a wall" | `прорезать проём` |
| `edit_shape` | "slope to a drain on a flat roof" | `уклон к воронке` |

Why: an agent and a person search by how the task is phrased. The line "loops of `[along, up]`" is not found by the task phrase for "triangular gable", while the example is.

Check: the test `descriptions_carry_a_concrete_example` requires the commands in the table to have an example in `params` (coordinates or "for example"/"например") and non-empty `phrases`; a search test must find the command by its phrase.

### 5.11. Capability evals

A set of "how do I do X" queries with an expected id — a machine check of findability, not a wish.

```rust
pub struct Eval {
    pub query: &'static str,
    pub lang: &'static str,
    /// At least one of these must be in the answer.
    pub expect: &'static [&'static str],
}
```

- File: `crates/core/src/catalog/evals.rs` (data) + test `capability_evals_pass`.
- Composition: at least 20 queries (localized + en), including the anchor case of SPEC-082 and **three negative** ones — a query that is not in the catalog must return `[]` (otherwise search "finds everything").
- Criterion: the expected id is in the answer, in the top 3 in order.
- CI: run on every PR; a new command or capability adds a row to the set.
- The set is also the acceptance test of section 14: "green evals" means the catalog is usable.

Example rows:

| Query | Expected |
|---|---|
| `как прорезать треугольный проём в стене` | `edit_profile`, `opening` |
| `остеклить фронтон до конька` | `glazing`, `edit_profile` |
| `профиль стены` | `edit_profile` |
| `wall profile` | `edit_profile` |
| `qwertyuiop` | `[]` |

## 6. Data model

- `CommandMeta` (section 5.2) — an extension of the existing registry in `crates/core/src/commands.rs`; the fields `keywords`, `phrases`, `see_also`, `since` are collected by the macro together with `params` so they do not drift apart.
- Localized keywords: `translations/<lang>.json`, key `command.<id>.keywords` — an array of strings; a missing key falls back to English.
- `FieldSchema` — a static table by category (`crates/core/src/schema.rs`), checked by a test against the `serde` structs (section 5.4).
- `Capability` — a static array (`crates/core/src/capabilities.rs`), checked against the command registry.
- `Eval` — a static array (`crates/core/src/catalog/evals.rs`), run through the same search predicate as `list_commands` (section 5.11).
- Project file storage does not change: this is build-time metadata, not project data.

## 7. `list_commands` behaviour (acceptance query table)

One call per row; the expected id must appear in the response (not necessarily first).

| `filter` | Expected ids |
|---|---|
| `profile` | `edit_profile` |
| `профиль` | `edit_profile` |
| `wall profile` | `edit_profile`, `wall` |
| `edit profile` | `edit_profile` |
| `contour` | `edit_profile` |
| `opening` | `opening`, `edit_profile` |
| `отверстие` | `opening`, `edit_profile` |
| `проём` | `opening` |
| `hole` | `opening` |
| `glazing` | `glazing`, `edit_profile` |
| `витраж` | `glazing`, `edit_profile` |
| `остекление` | `glazing` |
| `fronton` / `фронтон` | `glazing`, `edit_profile` |
| `треугольный фронтон` | `edit_profile` |
| `остеклить фронтон` | `glazing` |
| `прорезать проём` | `opening`, `edit_profile` |
| `curtain` | `curtain_part`, `curtain_grid`, `curtain_segment`, `curtain_parts`, `curtain_panel_wall` |
| `schema` | `schema` |
| `capabilities` | `capabilities` |
| `shape` | `edit_shape`, `add_point`, `add_split_line`, `reset_shape` |
| `пустота` / `void` | `opening`, `shaft` |

`docs: true` adds parameter text to the search: `filter: "profile", docs: true` must return not only `edit_profile` but also `modify` (its text will contain `profile`).

## 8. `schema` behaviour

- `schema {category: "wall"}` — wall fields, including `profile`, with the constraint "straight, upright, unattached (until SPEC-082)" and the triangular gable example;
- `schema {command: "edit_profile"}` — parameters, constraints, example, `since`, `see_also`;
- `schema {}` — a list of categories and commands that have a schema;
- unknown category — an error listing the known categories;
- `schema` does not change the project and does not require a window.

## 9. `modify` behaviour

- unknown field: error + field list + `schema` hint (5.6);
- typo in a name: "did you mean";
- an attempt to set `profile` on an attached wall: refusal with the reason and a reference to SPEC-082 (allowed after it);
- no message may say "unknown field" without a way to learn the list right next to it.

## 10. Interface and CLI

- The app already has the Edit Profile button; menu and shortcut are brought in line with the catalog entry (a test checks that the command's menu and the ribbon panel match).
- CLI: `bimcraft commands --search <words>` (a thin wrapper over `list_commands`) and `bimcraft schema wall`.
- MCP: the `list_commands` description is rewritten (5.3); tools `schema` and `capabilities` are added (or they are available through `execute`, but must be in the catalog).

## 11. i18n

- Keywords: English in code, localized ones (and project languages) in translations;
- translations must cover `command.<id>.keywords` for commands with non-empty `keywords`; a missing one fails a test (or an explicit fallback recorded in the test);
- labels and menus remain as now, through `ui_msg!`.

## 12. Documentation

- `docs/capabilities.md` — the capability index (generated from `Capability` or checked against it);
- `docs/areas/levels-walls-roofs.md` — a section on `edit_profile` and the "triangular gable" example;
- `docs/areas/desktop.md` — how to find Edit Profile in the interface (menu, panel);
- README — a short "Finding things" section: "if a command is not found by name — search `capabilities` and `schema`";
- an agent cheat sheet (in `skills/`) listing non-obvious capabilities: profile, glazing, opening, shape editing, adaptive families.

## 13. Test plan

1. `list_commands_finds_the_profile_command_by_its_words` — table of section 7, rows 1–6.
2. `list_commands_finds_a_command_by_a_russian_word` — localized terms for profile, glazing and opening.
3. `list_commands_with_docs_matches_parameter_text` — `profile` + `docs: true` returns `modify`.
4. `every_command_has_keywords` — CI over the registry.
5. `schema_lists_every_writable_field_of_a_wall` — `profile` is present; completeness per 5.4.
6. `the_fields_a_schema_names_are_accepted_by_modify` — round-trip for each category.
7. `an_unknown_field_in_modify_points_at_the_schema` — error text.
8. `a_typo_suggests_the_nearest_field` — `profle` → `profile`.
9. `the_capability_index_names_only_commands_that_exist` — CI.
10. `the_profile_capability_row_answers_the_gable_question` — the `profile` row contains `edit_profile` and `opening`.
11. `elements_shows_profile_null_for_a_wall_without_one`.
12. `the_edit_profile_menu_matches_the_ribbon`.
13. `list_commands_brief_returns_no_parameter_text` — response size.
14. `capability_evals_pass` — the whole table of §5.11, including three negative queries.
15. `descriptions_carry_a_concrete_example` — `edit_profile`, `glazing`, `opening`, `edit_shape` have an example in `params` and a phrase in `phrases`, and searching by the phrase finds the command.

## 14. Acceptance criteria

1. The table of section 7 passes completely (one `list_commands` call per row, the expected id in the response).
2. `schema {category: "wall"}` contains `profile` with its constraint and example; `schema {command: "edit_profile"}` describes the parameters.
3. `list_commands {"filter": "profile"}` no longer returns `[]`.
4. In the anchor scenario of SPEC-082 (a triangular gable), an agent with only the catalog finds `edit_profile` and/or `glazing` in ≤ 2 calls and builds the curtain wall without a workaround; the scenario is recorded in `docs/capabilities.md`.
5. A typo in a `modify` field gives a hint, not silence and not a bare "unknown field".
6. CI: every command has `keywords`; every row of `capabilities` references existing commands and files.
7. `elements` of a wall without a profile contains `profile: null`.
8. The `list_commands` response format is unchanged (an array) and existing clients are not broken.
9. `capability_evals_pass` is green: 20+ queries, the expected id in the top 3, three negative queries return empty.
10. Descriptions of `edit_profile`, `glazing`, `opening`, `edit_shape` contain a concrete example and a phrase that finds the command.

## 15. Risks and open questions

- **Search noise.** Overly generic keywords (`wall`, `shape`) will produce dozens of matches. Mitigation: keywords are only distinguishing ones; generic terms go in `see_also`, not `keywords`.
- **`schema` drift.** A manual table will drift from the struct. Mitigation: completeness test (5.4) and an explicit exception list.
- **Translations.** Localized keywords in translations may lag behind. Mitigation: a test for keys on commands with `keywords`, fallback to English.
- **Breaking changes.** Extending the filter and adding `docs: true` is safe; the response shape must not change.
- **A false sense of completeness.** The capability index is finite; new capabilities must be added to it (rule 5.8).
- **Open question:** is `capabilities` needed as a separate MCP command, or are `list_commands {filter}` + `schema` enough? A separate one is proposed — it answers a different question ("what can be done at all") rather than "what is it called".

## 16. Definition of Done

- `edit_profile`, `schema`, `capabilities` are in the registry and in the MCP catalog; descriptions are updated.
- `keywords`, `phrases` and `see_also` are filled in for all non-obvious commands; CI tests are green.
- `capability_evals` is in CI: 20+ queries and three negative ones.
- `docs/capabilities.md` and `docs/areas/*` are updated; the agent cheat sheet is added.
- The anchor scenario from SPEC-082 is reproduced through the catalog (recorded and checked by hand).
- Existing clients are not broken; the `list_commands` format is unchanged.

## 17. Order of work (atomic commits)

1. `edit_profile` as a command (an alias to the existing `modify {profile}` logic) + constraint tests.
2. Command metadata `keywords`/`phrases`/`see_also`/`since` in the registry; filled for `edit_profile`, `opening`, `glazing`, `edit_shape`; CI test "keywords are non-empty".
3. Extend the `list_commands` filter (id, label, menu, shortcut, keywords, phrases, see_also) + `docs: true` and `brief` + table of section 7.
4. `schema` (categories and commands) + completeness and round-trip tests.
5. `elements`: `profile`/`curtain` on walls, `host`/`opening`/`panes` on a curtain wall.
6. `modify` errors: `schema` hint, "did you mean".
7. `capabilities` + `docs/capabilities.md` + CI check.
8. Keyword i18n (localized/en), update the MCP tool description.
9. Documentation, agent cheat sheet, release notes.
10. `capability_evals`: query set in `catalog/evals.rs`, test `capability_evals_pass`, three negative queries, enabled in CI.
