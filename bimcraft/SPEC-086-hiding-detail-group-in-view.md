# SPEC-086. Hiding a detail group as a whole in a view

- **Number:** SPEC-086
- **Date:** 2026-12-15
- **Status:** draft, implementation required
- **Base:** `BIMCraft-085` (`FORMAT 23`)
- **Source:** Issue #809 (`davedacrack`, 2026-12-11), item 1: “Hide a whole detail group in one view”
- **Related:** Issue #809 (items 2–4 — SPEC-087, SPEC-088, SPEC-089), `docs/areas/groups.md`,
  `docs/areas/views-and-graphics.md`
- **Task type:** core commands + UI; file schema unchanged (`FORMAT` stays 23); only the behavior of the existing
  `Graphics.elements` (per-element GUID override) changes.

> **In brief.** Make it possible to hide and show a **detail group** (and, by the same mechanism, a **model group**) in
> a view in **one operation** instead of element by element:
>
> 1. The `graphics` command gets `hide_groups` / `show_groups` with a list of group instance ids. The core expands the
>    group into its members (`groups::members`) and sets/clears `hidden` in `Graphics.elements` for this view; other
>    member overrides (color, weight, dash) are preserved.
> 2. The `graphics` reply gets `hidden_groups` — groups all of whose visible members in this view are hidden.
> 3. UI: **Hide in View** on a selected group hides it as a whole (`hide_groups`), **Hide Category** hides the
>    member categories; **Reveal Hidden Elements → Unhide Element** brings the group back as a whole (`show_groups`).
>    Currently `graphics::draws()` does not consider `detailgroup`/`modelgroup` a drawable category, so
>    `drawn_selection` drops a selected group and Hide in View does nothing.
> 4. For a **detail group**, hiding applies in its own view (`DetailGroup.view`); a request to hide it in another view
>    is rejected with a clear error. For a **model group**, hiding is independent in every view (plan/section/3D):
>    the same group can be shown on one plan and hidden on another.
> 5. There are no new fields in `.bimc`, `FORMAT` is not bumped; old projects are read without migration.

## 0. General rules of work

1. Communication language is Russian; code, code comments, command names/JSON keys and core diagnostics are English.
   UI user strings go through `t`/`tf`/`tc` and `msg!`/`ui_msg!`; new translation strings go through the existing
   catalogs (`cargo i18n update` is run by the user/CI; do not edit `.pot` files by hand).
2. Tests (`cargo test`, `cargo nextest`, doctests) are **not run** in this task without the user's direct request
   (`~/.config/opencode/rust-rules.md`). Allowed checks: `cargo fmt --check`, `cargo check`, `cargo clippy` (without
   `--all-targets`), `cargo i18n check`. CI runs the tests.
3. No new dependencies; no `unsafe`; existing commands and JSON format are not broken — only additive fields
   `hide_groups`/`show_groups`/`hidden_groups`.
4. Repository documentation (`docs/`, `README.md`) is English; this SPEC is a personal document.
5. Atomic commits: core (groups + `graphics` + tests), UI (selection/hiding/showing + tests), documentation.

## 1. Actual state on `BIMCraft-085`

### 1.1. What exists today

| Layer | Where | Current state |
|---|---|---|
| Groups | `crates/core/src/groups.rs` | `GroupType` holds `members`; an instance is `Element::DetailGroup(DetailGroup { view, type_name, at, … })` or `Element::ModelGroup(ModelGroup { level, levels, … })`. Members are ordinary project elements; detail group members are bound to one view `view`, model group members to a level and are visible in all views. |
| Access to members | `groups::instance`, `groups::members(m, id)`, `groups::kind_of`, `groups::group_of`, `groups::group_picks` | `members` returns the ids of the instance's members (excluded slots are skipped); `group_picks` offers the group id first when a member is clicked. |
| Visibility per view | `crates/core/src/graphics.rs` (`Graphics`, `Override`) | `Graphics.elements: BTreeMap<Guid, Override>` stores per element `hidden`, `projection`, `cut`, `halftone`, `transparency`, `scan`. Hiding an element is `elements[guid].hidden = true`; the `graphics` command already supports `hide_elements`/`show_elements`. |
| `graphics` command | `crates/core/src/commands.rs` (`view_graphics`, `edit_graphics`, `drawn_elements`, `drawn_element`, `graphics_reply`) | Accepts `hide`/`show` (categories), `hide_elements`/`show_elements`, `elements` (override). `drawn_element` requires `graphics::draws(m, e)`. |
| Group category | `graphics::category_of` / `graphics::draws` | `Element::DetailGroup` has category `detailgroup`, `Element::ModelGroup` has `modelgroup`; neither is in `graphics::MODEL`/`ANNOTATION`/`SCANS`/`IMPORTED`, so `draws()` is false for a group. |
| UI: hiding | `crates/ui-egui/src/graphics.rs` (`drawn_selection`, `hide_selection`, `hidden_selection`, `unhide_selection`) | `drawn_selection` filters the selection through `graphics::draws`; a selected group (its id from `group_picks`) is dropped, `picked.is_empty()` → the command is not executed. `hidden_selection` looks only at `g.elements` by the selected element's id. |
| UI: selection | `crates/ui-egui/src/groups.rs`, `crates/core/src/groups.rs` (`group_picks`, `as_picked`) | Clicking a member selects the group id; Tab selects the member; with hidden members, Reveal Hidden Elements draws them and clicking also yields the group id. |
| View templates | `Graphics` / `ViewTemplate` (`edit_graphics`, `views_own`) | `hide_elements`/`show_elements` are view-own settings; a template does not store them and rejects them. |
| Format | `crates/core/src/model.rs` | `FORMAT = 23` (`23`: Ukrainian as a project language). |

### 1.2. What is missing

1. `graphics` cannot be given a group id: `drawn_element` rejects `detailgroup`/`modelgroup` as “views don't draw those”.
2. There is no representation of “a group is hidden as a whole” in `Graphics`/`graphics_reply`: after manually hiding
   members, `hidden_elements` lists only the members, and `hidden_groups` does not exist.
3. UI Hide in View / Unhide Element do not work for a selected group: `drawn_selection` drops it; `hidden_selection`
   does not recognize a hidden group.
4. There is no single place that expands a group into members and verifies that a detail group is hidden only in its
   own view.

## 2. Goals

1. **Hide/Show a group in one command.** `graphics {"view": …, "hide_groups": [id, …]}` hides all non-excluded members
   of each group in this view; `graphics {"view": …, "show_groups": [id, …]}` clears only `hidden` on them without
   touching other overrides.
2. **Command reply.** `graphics` (and `inspect`? — no, only the `graphics` reply) returns `hidden_groups`: ids of
   groups considered hidden as a whole in this view (see §4.2). `hidden_elements` continues to list the members.
3. **Detail group — in its own view.** A detail group is allowed only in its `view`; a request in another view is an
   error naming the view where the group is placed. In its own view the group is hidden/shown as a whole.
4. **Model group — per view.** For a model group, hiding is independent in every view: `hide_groups` on Level 1's plan
   does not hide it on Level 2's plan, in a section or in 3D; `show_groups` shows it only in the given view.
5. **UI.** Select a group → Hide in View hides it as a whole; in Reveal Hidden Elements select it/its member → Unhide
   Element brings it back as a whole; Hide Category on a group hides the member categories in this view.
6. **Compatibility.** Old projects and files are read unchanged; `FORMAT` stays 23; undo/redo works as for a normal
   `graphics` command (one history step).
7. **Documentation and tests.** Command descriptions in `commands.rs` (JSON schema, semantics), `docs/areas/groups.md`
   and `docs/areas/views-and-graphics.md` are updated; tests §9 are added.

## 3. Non-goals

- Do not change the group model (`GroupType`, `DetailGroup`, `ModelGroup`, `Member`, `Slot`), do not add new fields
  to `.bimc`, do not bump `FORMAT`.
- Do not add group color/weight/hatch/transparency overrides: only hiding/showing (`hidden`) is in scope. Other member
  overrides are still set via `elements` one element at a time.
- Do not change `create_group`, `detail_group`, `model_group`, `ungroup`, `edit_group`, `exclude_member`,
  `restore_excluded`, `repeating_detail` (except tests that hiding does not break their behavior).
- Do not hide `repeating_detail` as a whole: its members are drawn as placements, not elements; categories/styles
  remain for it.
- Do not change pick rules (`group_picks`, `as_picked`) or temporary hiding (`temp_hide`, isolate), except where the UI
  decides what is selected and what is hidden.
- Do not change the view template format: `hide_groups`/`show_groups` are view-own settings like `hide_elements`.

## 4. Key decisions

### 4.1. Expanding a group into members

Hiding a group is not a new kind of override: it writes to the existing `Graphics.elements` map by the GUID of each
member. Drawing, `Look`, saving/opening and undo all work this way — no changes to the renderer or file format.

New helper in `crates/core/src/groups.rs` (or next to `members`):

```rust
/// Participants of group instance `id` that a view draws and that are not excluded.
pub fn drawn_members(m: &Model, id: Id) -> Vec<Id>;
```

- `id` must be a group instance: `groups::instance(e).is_some()`; otherwise the error is
  `"element {id} is a {category}, not a group"`.
- For a detail group (`DetailGroup`) `view` is checked: a `graphics {view}` request with another view fails with
  `"detail group {id} is placed in view {view_name}; hide it there"` (the view name via `view_title`/`view_name`).
  The error is produced before any model changes.
- `excluded` slots are skipped; if a group has no members at all the command does not fail: `hide_groups`/`show_groups`
  return `changed: false` / change nothing calmly (an empty detail group is acceptable).
- The `graphics::MAX_ENTRIES` limit is checked by the resulting `g.check(&s.model)` (as for `elements` now), before
  assigning the model.

### 4.2. Semantics of `hide_groups` / `show_groups` and `hidden_groups`

- `hide_groups: [id, …]`: for each member `g = guid(member)`:
  `g.elements.entry(g).or_default().hidden = true` (other `Override` fields are preserved).
- `show_groups: [id, …]`: if there is an entry in `g.elements` for a member, set `hidden = false`; empty overrides are
  removed (`g.elements.retain(|_, o| !o.is_empty())`), as with `show_elements`. Entries with other overrides
  (color/weight/…) remain.
- If a group is passed in both `hide_groups` and `show_groups`, the order matches the existing
  `hide_elements` → `show_elements`: hide first, then show (show wins). One call is one undo step.
- `hide_elements`/`show_elements` do **not** accept group ids: `drawn_element` for a group produces a clear error
  `"element {id} is a detailgroup; hide it with `hide_groups`"` (instead of the generic “views don't draw those”).
  If elements and groups are mixed in `hide_elements`, the error occurs before any changes.
- `hidden_groups` in the `graphics` reply: a list of ids (ascending by id? — in `m.elements`/id order, filtered) of
  group instances that have at least one member drawable in this view (`graphics::draws(m, member)`), and **all**
  such members have `g.elements[guid].hidden == true`.
  - “Drawable in this view”: for a detail group — members bound to this view (all of them); for a model group —
    members that the view draws at all (`draws(m, e)`); being hidden by category (`hide: ["walls"]`) does not prevent
    the group from being considered hidden by element override: only `Override.hidden` counts.
  - Groups with zero drawable members do not appear in `hidden_groups`.
- Templates: add `hide_groups`/`show_groups` to `views_own` in `edit_graphics`, so `template` with them is rejected
  with ``"`hide_groups` is a view's own; …"`` (templates must not store element hides anyway).

### 4.3. UI: Hide in View / Hide Category / Unhide

`crates/ui-egui/src/graphics.rs`:

1. Today `drawn_selection(&self, m)` returns only `m.elements` where `draws()` is true. Add a helper that splits the
   selection:
   - groups (`groups::instance(e).is_some()`) → `groups` (group ids), for hide — group ids in `hide_groups`;
   - ordinary drawable elements → `elements` (as now).
   `drawn_selection` for the override dialog (Elements tab) may stay elements-only, but Hide in View must use the new
   split.
2. `hide_selection(category)`:
   - `category == false`: `graphics {"view": view, "hide_groups": groups, "hide_elements": elements}`; do not add
     empty arrays (as now). Clear the selection only if `run("graphics", …)` succeeds.
   - `category == true` (Hide Category): the group itself has no drawable category; take the **member** categories
     (`graphics::category_of(&m, member)` for unique ones) and pass them as `hide`; if only groups are selected —
     `hide` by member categories; if members are in different views / a detail group — the categories are still
     view-global. If the result is empty — status as now.
3. `hidden_selection(&self)` and `unhide_selection(category)`:
   - For each group in the selection: if the group is hidden in this view (`hidden_groups`/all drawable members
     `hidden`) — add its id to a new `groups` list; otherwise nothing.
   - For `category == true` (Unhide Category): as now — categories hidden by category; groups in `show_groups` are not
     needed (unhiding a category does not clear element overrides). But if only a group is selected and its member
     categories are hidden by category — return those categories.
   - `Unhide Element`: `graphics {"view": view, "show_groups": groups, "show_elements": elements}`.
   - The status “Nothing selected is hidden in this view…” remains if both lists are empty.
4. `Reveal Hidden Elements`: hidden members are drawn (as now); clicking them via `group_picks` yields the group id;
   `hidden_selection` must recognize it as hidden. Tab to a member (element id) should also find the group for unhide:
   if a member is selected and its group is hidden as a whole, `unhide_selection` shows the group (or is showing the
   member enough? — decision: show the group as a whole so `show_groups` is the single path; in `hidden_selection`, for
   a selected member `groups.push(group_of(member))` if the group is hidden, otherwise the ordinary element).
5. UI status strings — through existing `t`/`tf`; if new strings are added, run/ask for `cargo i18n update` and check
   `cargo i18n check` (translations to Ukrainian/other languages as usual, English fallback).

### 4.4. Core commands (JSON)

`graphics` gets new optional fields:

```json
graphics {"view": "Level 1", "hide_groups": [100020, 100030]}
→ { …, "hidden_groups": [100020, 100030], "hidden_elements": [100021, 100022, …], … }

graphics {"view": "Level 1", "show_groups": [100020]}
→ { …, "hidden_groups": [], "hidden_elements": [], … }

graphics {"view": "Level 2", "hide_groups": [100020]}
→ { …, "hidden_groups": [100020], … }   // does not affect "Level 1"
```

- In the `graphics` command description (`crates/core/src/commands.rs`) add `hide_groups?: [group, …]`,
  `show_groups?: [group, …]` and a paragraph: the group is expanded into members, a detail group only in its own
  view, `hidden_groups` in the reply.
- `graphics_reply`/`view_graphics`: compute `hidden_groups` after applying changes (and in the reply to a read-only
  request too).
- Validation errors: nonexistent id → the existing `"no element {id}"`; element is not a group → its own error;
  detail group in another view → its own error; `hide_groups` is not an array → like `hide_elements` (`"`hide_groups`
  is a list of group ids, …"`).

## 5. Implementation stages

### 5.1. Stage A. Core: expanding a group and `graphics`

Files `crates/core/src/groups.rs`, `crates/core/src/commands.rs`, `crates/core/src/graphics.rs` if needed:

1. Add `groups::drawn_members` (or a local helper in `commands.rs`) with the detail-group view check.
2. In `edit_graphics`: parse `hide_groups`/`show_groups` (like `drawn_elements`, but accepting group ids), apply to
   `g.elements`; update `views_own`.
3. In `graphics_reply`/`view_graphics`: add `hidden_groups`; do not break existing reply keys.
4. Fix `drawn_element` for groups: a clear error hinting at `hide_groups`/`show_groups`.
5. Update the `graphics` doc string in `commands.rs`.

### 5.2. Stage B. UI egui

File `crates/ui-egui/src/graphics.rs` (and tests `crates/ui-egui/src/tests/graphics.rs` / `tests/groups.rs`):

1. Split the selection into groups/elements (look at `m.elements`, not only `draws`).
2. `hide_selection`, `hidden_selection`, `unhide_selection` per §4.3.
3. Verify that the selection is cleared after hiding; Reveal Hidden Elements and status hints are not broken.
4. Verify Ribbon/shortcut commands: `hide_in_view`, `unhide_in_view` (`crates/ui-egui/src/shortcuts.rs`,
   `view_graphics.rs`) keep calling these methods.

### 5.3. Stage C. Documentation

- `docs/areas/groups.md`: group visibility section — `hide_groups`/`show_groups`, detail group only in its view,
  model group per view; hiding = member overrides, does not change the group type.
- `docs/areas/views-and-graphics.md`: `hide_groups`/`show_groups`/`hidden_groups` next to `hide_elements`; view
  templates do not store them.
- If needed — `ROADMAP.md`/`README.md` only if they list group/visibility capabilities.

## 6. Data model, commands, files

### 6.1. Data model

No new structs or fields. The following are used:

```rust
// crates/core/src/commands.rs
// graphics { view?, hide?, show?, hide_elements?, show_elements?, hide_groups?, show_groups?, … }

// crates/core/src/groups.rs
pub fn members(m: &Model, id: Id) -> Vec<Id>;      // existing: non-excluded members of an instance
// pub fn drawn_members(m: &Model, id: Id) -> Vec<Id>; // new (or local)

// crates/core/src/graphics.rs
pub struct Graphics { pub elements: BTreeMap<Guid, Override>, … }
pub struct Override { pub hidden: bool, … }
```

### 6.2. Commands (examples)

```json
graphics {"view": 100000, "hide_groups": [100020]}
→ {…, "hidden_groups": [100020], "hidden_elements": [100021, 100022, 100023], …}

graphics {"view": 100000, "show_groups": [100020]}
→ {…, "hidden_groups": [], "hidden_elements": [], …}

graphics {"view": 100000, "hide_elements": [100020]}
→ error: `element 100020 is a detailgroup; hide it with `hide_groups``

graphics {"view": 100005, "hide_groups": [100020]}
→ error: `detail group 100020 is placed in view Level 1; hide it there`

template {"name": "T", "from": 100000, "hide_groups": [100020]}
→ error: ``hide_groups` is a view's own; a template holds categories, filters, a phase and design options`
```

### 6.3. Change map

| File | What to do |
|---|---|
| `crates/core/src/groups.rs` | `drawn_members`/detail-group view check; docs |
| `crates/core/src/commands.rs` | `hide_groups`/`show_groups` in `edit_graphics` and `views_own`; `hidden_groups` in the reply; group error in `drawn_element`; `graphics` description; tests |
| `crates/core/src/graphics.rs` | if needed, a helper `hidden_groups`/`all_members_hidden`; tests |
| `crates/ui-egui/src/graphics.rs` | selection split with groups; `hide_selection`/`hidden_selection`/`unhide_selection` |
| `crates/ui-egui/src/tests/graphics.rs`, `tests/groups.rs` | UI tests §9.2 |
| `docs/areas/groups.md`, `docs/areas/views-and-graphics.md` | behavior documentation |

## 7. Behavior (acceptance cases)

| # | Action | Expected |
|---|---|---|
| 1 | Detail group of 3 elements; `graphics {"view": its view, "hide_groups": [id]}` | All 3 members are hidden in this view; `hidden_groups` contains the id; render/sheet/PDF do not draw them; elements of other groups/views are untouched |
| 2 | `show_groups` on the same group | All members are visible again; `hidden_groups` is empty; color/weight/dash overrides previously set on members are preserved |
| 3 | Hide a detail group in a view other than `DetailGroup.view` | Error naming the view where it is placed; model unchanged |
| 4 | Model group on two levels: hide on Level 1's plan | Hidden on Level 1's plan; visible on Level 2's plan, in a section and 3D; `graphics` for another view shows `hidden_groups: []` |
| 5 | UI: select a detail group by clicking (group id), press Hide in View | Group is hidden as a whole; status/history — “Visibility/Graphics” or existing; selection cleared |
| 6 | Reveal Hidden Elements → select a hidden group (or its member via Tab) → Unhide Element | Group is visible as a whole again; status is not “Nothing selected…” |
| 7 | UI: select a group, Hide Category | Member categories of the group are hidden in this view; the group/elements keep per-element overrides |
| 8 | Group with an excluded member (`exclude_member`) | `hide_groups` hides only actually present members; after `restore_excluded` the new member is not required to be hidden until `hide_groups` is repeated |
| 9 | Undo after `hide_groups` | One undo step restores visibility of all members; redo repeats |
| 10 | Save/open project | Hiding is saved as ordinary `Graphics.elements[guid].hidden`; `FORMAT` stays 23; an old file is read |
| 11 | `hide_elements` with a group id | Error hinting at `hide_groups`; model unchanged |
| 12 | Template with `hide_groups`/`show_groups` | Error “is a view's own”; template unchanged |

## 8. Examples (reference for tests)

```json
// Create a detail group and hide it as a whole in its view
create_group {"ids": [100011, 100012, 100013]}
→ {"id": 100014, "name": "Group 1", "kind": "detail", "members": [100011, 100012, 100013]}

graphics {"view": 100000, "hide_groups": [100014]}
→ {"view": 100000, "name": "Level 1", …, "hidden_groups": [100014],
   "hidden_elements": [100011, 100012, 100013], …}

graphics {"view": 100000, "show_groups": [100014]}
→ {…, "hidden_groups": [], "hidden_elements": [], …}
```

## 9. Test plan

Tests are not run in this task; implementation writes them and CI/the user runs them.

### 9.1. Core (`cargo test -p bimcraft-core`)

1. `groups`/`graphics` test `hide_groups_hides_every_member_in_its_view_and_shows_them_again`: a detail group of
   detail line/region/text; `hide_groups` → all members in `hidden_elements`/`hidden_groups`, plan `render` has no
   primitives of them; `show_groups` → drawn again; `history` — one step.
2. `model_group_hidden_in_one_level_plan_is_shown_in_another`: a model group on two levels/views; hiding in one plan
   does not change the other plan/section/3D.
3. `show_groups_keeps_other_overrides`: first `graphics {"elements": {member: {"projection": {"color": …}}}}` → after
   `hide_groups`/`show_groups` the color remains, `hidden` is cleared.
4. `hide_groups_refuses_detail_group_in_another_view_and_accepts_only_group_ids`: another view — error naming the
   view; non-group — error; `hide_elements` with a group — error with a hint; model unchanged.
5. `graphics_hidden_groups_lists_only_fully_hidden_groups`: one member hidden manually → `hidden_groups` empty; hide
   all members (or `hide_groups`) → group in the list; a group with zero/all-excluded members is not in the list;
   hiding a category does not add the group to `hidden_groups`.
6. `hide_groups_is_a_view_setting_not_a_template_one`: `template` with `hide_groups`/`show_groups` rejected.
7. `hide_groups_survives_save_and_undo`: `to_json`/`Model::read` preserves overrides; undo/redo restores state.
8. `hide_groups_skips_excluded_members_and_handles_empty_group`.

### 9.2. UI egui (`cargo test -p bimcraft-ui-egui`)

1. `hide_in_view_on_selected_detail_group_hides_all_members`: select a group (id from `group_picks`), call
   `hide_selection(false)`; check the `graphics` reply/model, selection cleared.
2. `unhide_element_on_revealed_group_shows_it_whole`: hide the group, `hidden_selection()` returns it,
   `unhide_selection(false)` returns all members.
3. `hide_category_on_selected_group_hides_member_categories`: check member categories in `hidden`/`graphics`.
4. `hide_in_view_still_works_for_plain_elements_and_categories` — regression of existing behavior.
5. If UI strings are added — `cargo i18n check` without errors (templates are updated by the user/CI).

### 9.3. Checks

`cargo fmt --check`, `cargo check --workspace`, `cargo clippy -p bimcraft-core -p bimcraft-ui-egui` (without
`--all-targets`), `cargo i18n check`. Full tests run on CI.

## 10. Risks and open questions

| Risk / question | Resolution in the SPEC |
|---|---|
| The term “detail group” in the issue may also mean a model group (“show on one plan, hide on another”) | Both kinds are supported: detail group — in its view; model group — independently per view. This covers both readings |
| Hiding a group = many `Graphics.elements` entries | The `MAX_ENTRIES = 100_000` limit is checked by existing `Graphics::check`; on overflow — error without changes |
| Showing a group clears individual hiding of a member | Expected: `show_groups` means “show the group as a whole”; an individual `hidden=true` of a member is indistinguishable from a group hide, there is no separate flag (format unchanged) |
| After `restore_excluded` a new member is visible although the group is hidden | Documented in §7 item 8; the user can press Hide in View again; automatically applying the group hide to restored members is not required by the issue |
| `repeating_detail` is not a group instance | Out of scope (non-goals); hidden via categories/styles |
| Group in Reveal Hidden Elements: `group_picks` always prefers the group over the member | `hidden_selection` handles both the group and a selected member (promotes it to the group for showing) |
| `cargo i18n update` is forbidden by the `cargo build/run` rule | The user/CI runs it; `cargo i18n check` is the gate |

## 11. Acceptance criteria

- [ ] `graphics` accepts `hide_groups`/`show_groups` (lists of group instance ids), expands them into members via
      `Graphics.elements[guid].hidden`; one call is one undo step.
- [ ] `show_groups` clears only `hidden`, preserving other member overrides.
- [ ] `graphics` returns `hidden_groups` (only groups all of whose drawable members are hidden by override).
- [ ] `hide_elements` with a group id produces a clear error hinting at `hide_groups`; a detail group in another view
      — an error naming the view.
- [ ] A detail group is hidden/shown only in its own view; a model group — independently in each view.
- [ ] UI: Hide in View on a selected group hides it as a whole; Unhide Element in Reveal Hidden Elements returns it as
      a whole; Hide Category hides member categories.
- [ ] `hide_groups`/`show_groups` are rejected in a view template as “view's own”.
- [ ] Save/open and undo/redo work; `FORMAT` stays 23, old projects are read.
- [ ] `graphics` descriptions in `commands.rs`, `docs/areas/groups.md`, `docs/areas/views-and-graphics.md` are
      updated.
- [ ] Tests §9 are added; `cargo fmt --check`, `cargo check`, `cargo clippy` (without `--all-targets`) are green; full
      tests run on CI (not run locally per project rules).

## 12. Definition of Done

- [ ] Stages A–C (§5) are implemented: core, UI, documentation.
- [ ] Tests §9 are added and pass on CI; existing group/graphics/UI tests are not broken.
- [ ] Manual check: create a detail group on a plan, select it, Hide in View — the group disappears as a whole;
      Reveal Hidden Elements → select it → Unhide Element — it returns as a whole; create a model group, hide it on one
      plan — it is visible on another plan/in a section/3D; save/open — hiding is preserved; undo — it came back.
- [ ] `cargo i18n check` is clean (if strings were added — templates updated by the user/CI).
