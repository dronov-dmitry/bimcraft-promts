# SPEC-033.3. Restoring the framing systems UI in Rune

Status: **draft**, implementation required
Date: 2026-12-07
Project: BIMCraft `main`, new Rune desktop (`crates/ui-rune`); core — from `main` after #677 was merged
Source: IPedrax's comment in PR #677 on 2026-12-07: the PR's commits are already in `main`
(`6ea993334`, join `939025d31`), but `crates/ui-egui` was not ported during the move to Rune;
everything Rune does not do yet must be restored in `crates/ui-rune`.
Related: SPEC-033.1 (member/system primitives), SPEC-033.2 (the "Panel framing" plugin), PR #640/#647
(computed framing and its UI), PR #677 (system core and the old egui UI), issue #456.
Task type: **UI only** for Rune. The core, the `.bimc` format, commands and IFC are already in
`main`; they do not need to change in this task, except for fixing a discovered bug under a separate
SPEC.

> **In short.** The framing systems core is already merged: `FramingSystem`, `FramingMember`,
> `framing_system`, `framing_members`, outlines, generation, schedules, IFC, framing in wall/floor/roof
> types. Only the `crates/ui-egui` layer was lost in the move to Rune: the Framing panel, the system
> and members dialogs, Place by 2 Clicks, Type Properties for Framing System Type and Framing Rule,
> Project Browser, and part of Properties. The task is to restore this in `crates/ui-rune` following
> Rune's philosophy, without bringing egui back.

## 0. General working rules

1. Language — Russian; code, identifiers, comments and error strings — English; window labels —
   via `t()`/`msg!`/`tf()` and the translation catalogues.
2. No new dependencies; `egui` is not coming back, `crates/ui-egui` is not restored.
   Rune components (`rune`, `rune_kit`) and existing examples are used: `app/actions.rs`,
   `discipline/*`, `props/*`, `app/types.rs`, `typeprops.rs`, `ui/types.rs`, `app/browser.rs`,
   `views.rs`, `app/grip.rs`, `app/tooling.rs`, `ui/options_bar.rs`, `app/viewgraphics.rs`.
3. The UI does not duplicate core logic: systems, members, outlines, `auto/…` recomputation, the
   delete cascade, schedules and IFC are already implemented by commands. The UI calls commands and
   displays their responses.
4. Any model change — one command or `Host::batch`, one Undo step. Command errors are shown in the
   dialog/status, and the dialog does not close.
5. Commits are atomic: (a) ribbon actions; (b) the system dialog and creation; (c) outline/grips;
   (d) Place Members and two clicks; (e) report; (f) types and sections; (g) Project
   Browser/Properties; (h) V/G and schedules; (i) tests/translations/documentation.
6. Checks: `cargo check -p bimcraft-ui-rune`, `cargo check --workspace`, `cargo clippy` (without
   `--all-targets`), `cargo fmt --check`, `cargo i18n check`. Tests are run by CI; locally — on
   direct request.

## 1. What happened

- PR #677 was rebased onto `feat/wall-improvements` (#640 + #647), got APPROVED and green CI.
- The PR's commits went into `main` (join `939025d31`, subsequent tip `6ea993334`), but GitHub did not
  mark the PR as merged: the PR's base is not `main` but `feat/wall-improvements`.
- In `main` the desktop was rewritten on Rune and `crates/ui-egui` was deleted. The core and its tests
  were ported; the window layer (`crates/ui-egui`) was not.
- Rune currently has **no** mention of `Framing System`, `Place Members`, `framing_members`,
  `Framing Rule`, `Place by 2`; there are the generic Frame/Remove Framing and the Framing element
  properties.

## 2. Goals and non-goals

### 2.1. Goals

1. Bring back the full framing systems and members UI: buttons, dialogs, properties, browser,
   outline, manual placement, report.
2. Bring back Type Properties for Framing System Type and Framing Rule, including Sections by role.
3. Bring back Framing in wall/floor/roof types with a **Framed** checkbox on the structural layer.
4. Preserve the behaviour adopted at the end of #677:
   - Frame wraps the selection immediately and shows a rule picker only when there are several
     rules;
   - creating a system does not open an "unclear window": the system gets a type and lays out
     members;
   - changing the rule changes the configuration and re-lays the members;
   - framing lines in plan are solid and visible by default.
5. Cover the UI with Rune tests and translations.

### 2.2. Non-goals

- Do not change the core, `.bimc`, FORMAT, commands or IFC.
- Do not restore egui or `crates/ui-egui`.
- Do not build plugin 033.2 or its panels.
- Do not build a full type layer editor: for this task it is enough to mark Framed and choose
  Framing; the rest is separate.
- Do not build a new shared sketch system for floors/roofs; the system outline is a separate tool
  (see 5.4).

## 3. What Rune already has

| Area | State | Files |
| --- | --- | --- |
| Frame / Remove Framing | present, ribbon actions, direct `frame`/`unframe` call | `app/actions.rs` |
| Framing element properties | present: `Framing` dropdown, `Joist Direction` | `props/kind.rs`, `props/panel.rs`, `props/table.rs` |
| Framing categories | present: `framing`, `framingmember` | `props/names.rs` |
| Type Properties | shared dialog: scalar fields + read-only rows; no layers or custom tables | `app/types.rs`, `typeprops.rs`, `ui/types.rs` |
| Project Browser | tabs/families/types, but without Framing Systems and Framing System Types | `views.rs`, `app/browser.rs`, `ui/browser.rs` |
| Dialogs | `Discipline` framework (data + Host) | `discipline.rs`, `discipline/*`, `ui/discipline.rs` |
| Outline/Edit Boundary | Rune has no shared project sketch | — |
| Grips | element/view end grips; no system 8 grips | `app/grips.rs`, `app/viewgrips.rs` |
| Place Members / 2 Clicks actions | absent | — |
| V/G Framing Lines | shared subcategory list; verify presence/default | `app/viewgraphics.rs` |
| Schedules/IFC | core ready; verify categories in the panel | `app/schedule.rs` |

## 4. Restoration architecture

1. **Ribbon actions** — in `app/actions.rs`, in the existing `Framing` group of the Reinforcement tab,
   next to Frame/Remove Framing. New ids: `framing_system`, `framing_members`, `framing_info`.
2. **Dialogs** — via `Discipline`: new `Kind`s and modules `discipline/framing_system.rs`,
   `discipline/framing_members.rs`, `discipline/framing_report.rs`; opening/closing — via
   `app/dialogs.rs`, rendering — with the existing `ui/discipline.rs`.
3. **Types** — extend `typeprops.rs`/`app/types.rs`/`ui/types.rs`:
   - an extra Framing row for wall/floor/roof types;
   - Framed toggles on structural layers;
   - a custom dialog/section for Framing System Type and a Sections table on Framing Rule.
4. **Instance properties** — `FramingSystem`/`FramingMember` rows in `props/table.rs`,
   `props/names.rs`; references to host/system and Edit Type.
5. **Browser** — groups in `views.rs`: `Families > Framing Rules`, `Families > Framing System Types`,
   `All > Framing Systems`; menus in `context.rs`/`app/browser.rs`.
6. **Outline** — a new transient tool in `app/tooling.rs` + `ui/options_bar.rs` + `ui/plan.rs`
   (point chain, Enter/Backspace/Esc), command `framing_system {outline}`.
7. **Two clicks** — transient mode `place_framing_member` in `app/tooling.rs`; command
   `framing_members` on the second click.
8. **Plan** — system grips in `app/grips.rs`/`ui/plan.rs`, `framing_system {envelope}`; outline
   dashed, members solid (the core already draws them).
9. **Synchronisation after types** — after a successful `type` for `framingsystem`/`framing`, the UI
   re-runs `framing_system {type, generate:true}` for the affected systems in one batch.

## 5. Requirements

### 5.1. Structure > Framing buttons

Add three actions to the `Framing` group:

| Label | Action id | What it does |
| --- | --- | --- |
| Framing System | `framing_system` | creates/opens a system (5.2) |
| Place Members | `framing_members` | opens the members table (5.6) |
| Members | `framing_info` | opens the report for the selection (5.7) |

- The buttons are always visible, inactive without a suitable selection where needed; the tooltip
  explains why.
- Frame stays direct: with one/zero Framing Rule — `frame` immediately; with several — a small rule
  list (not Type Properties), the choice is remembered until the end of the session.
- Remove Framing stays a direct `unframe`; the menu/Find must find both buttons.

### 5.2. Framing System: creation and dialog

**Creation with no system selected (manual).**

1. If the project has no Framing System Type with a rule — the UI creates the type and the rule
   (`ensure_system_type`, see below), then the system:
   `framing_system {kind:"manual", name:"<free>", type:"<type>"}`.
2. The system is selected, the outline tool is enabled (5.4); **no dialog opens**.
3. Outline Finish: `framing_system {id, generate:true}`; the status shows how many members were
   created or the first warning; Cancel — `delete {ids:[id]}` and clear the selection.
4. If no outline was drawn, the system stays empty; that is allowed, but the status says there is no
   outline.

**Creation with a host selected** (wall/floor/roof): open the dialog, derive `kind` from the host's
category (`wall`/`joists`/`rafters`), `host` is already set; OK creates the system and does
`generate:true`.

**Dialog of an existing system** (`action:framing_system` with a system selected):

- Title `Framing System`.
- Fields: `Kind` (wall/joists/rafters/manual — select), `Name` (text), `Host` (element reference,
  read-only; "none" for manual), `Location` (x, y for manual), `Framing Rule` (select),
  `Spacing`, `Thickness`, `Depth`, `Header Height`, `Offset`, `Length`, `Material`, `Density`,
  `Direction`.
- Changing Framing Rule immediately re-reads Spacing/Thickness/Depth/Material/Direction from the rule.
- Changing the rule must not lose the outline, the host or `kind`.
- `OK`: `framing_system {id, name, kind, host?, at?, rule, generate:true}`.
- `Cancel`: changes nothing.
- A command error — in the dialog; the dialog stays open.
- Next to them, the **Edit Boundary** button for the system (5.4) and **Place Members** (5.6).

**ensure_system_type:**

1. Take the project's default type; otherwise the first type with a non-empty `framing_type` and an
   existing rule.
2. If there are none — create a rule (default `2x4 @ 406`, if missing —
   `type {category:"framing", name:"2x4 @ 406"}`) and a type
   `type {category:"framingsystem", name:"Framing System Type", framing_type:"<rule>"}`
   (make the name unique).
3. Never leave a system with an empty `type_name`.

### 5.3. Outline and grips

- The system outline is a simple polygon; on creation/editing it is drawn with the point-chain tool:
  a click adds a point, Backspace removes the last one, Enter/Finish closes it, Esc cancels.
- Editing an existing system starts from its current `outline`/`envelope`; `envelope` is reset when
  writing a new `outline` (as in the old UI).
- Finish: `framing_system {id, outline:[…], envelope:null, generate:true}`.
- `holes` in the outline: supported by the core. In v1 it is acceptable not to draw holes; if the
  outline already has `holes`, they are shown, preserved and not lost when the outer ring is edited.
  A full hole editor is a separate task.
- In plan:
  - outline — dashed;
  - members — solid lines/sections (drawn by the core);
  - a manual system with no geometry — a faint cross at `at`/the outline centre;
  - a selected system — 8 grips: 4 corners and 4 side midpoints. Drag writes `envelope` on release;
    the outline, the 3D box and `auto/` members follow.
- `Edit Boundary` is available from the dialog and from the system's context menu; `Cancel`/Esc
  restores the previous outline.

### 5.4. Place Members

Dialog `Framing Members`:

- Table: `Key`, `Role`, `Start X`, `Start Y`, `Start Z`, `End X`, `End Y`, `End Z`, `Width`,
  `Depth`, `Plies`, `Material`, `Density`; horizontal scroll.
- `Insert Member` — a new empty row.
- Row deletion — `×`.
- `Prune` — only when a system is set.
- `Copy` — TSV of all rows.
- `OK` — one `framing_members` call:
  - `system`/`host` from the context;
  - `members` — all non-empty keys;
  - `prune` — as checked.
- `Cancel` — nothing.
- A parsing/command error — in the dialog, without closing.

Population on open:

| Selection | Rows | system/host |
| --- | --- | --- |
| Framing System | all its members | system = it |
| Framing Member | this one | system/host from the member |
| Wall/Floor/Roof | empty | host = it |
| nothing | empty | none |

- `Role` — a select from `Role::ALL`; `Plies` — 1..8; lengths — in project units.
- The key `manual/<n>` when creating via two clicks, free within the system's area/manual host.

**Place by 2 Clicks:**

- A button in the dialog: closes the dialog and enables the mode.
- Options Bar: `Role`, `Width`, `Depth`, `Plies`, `Elevation`.
- The first click — start; the second — end; a `framing_members` call is made with one member at
  `Elevation`; the status is `Framing member manual/<n> placed.`
- The mode stays on for a chain: the next click starts the next member; Esc exits.
- While the cursor moves after the first click — a dashed rubber-band line and the length.
- If no system/host is set — the member is free (`system` and `host` absent).
- The mode must not intercept clicks when another tool is enabled.

### 5.5. Members report

- Opened by `action:framing_info` for the selected Wall/Floor/Roof/FramingSystem/FramingMember.
- For a host: `framing {id}` → `members` and `cut_list`; for a system: its members from
  JSON/elements and a summary table (role, section, plies, length, count); for a member: its fields.
- Show `warnings` in a separate block.
- `Copy` — TSV of all tables.
- If the wrong thing is selected — the status says what to select.

### 5.6. Framing System Type and Framing Rule

**Framing System Type** (`type {category:"framingsystem"}`):

- Window title — `Framing System Type`.
- One mandatory **Framing Rule** row: a Select over `types.framing` + `Edit`, `New`, `Delete`
  buttons.
  - `Edit` — opens the rule's Type Properties on top; OK/Cancel return to the system type.
  - `New` — creates a rule with a free name (`type {category:"framing", name}`) and immediately
    assigns/opens it. The name can be changed in the rule window.
  - `Delete` — `delete_type {category:"framing", type:"…"}`; a "used N times" refusal is shown.
- An empty rule is not saved: `type` for `framingsystem` returns an error, and the UI shows it.
- Saving the type: `type {category:"framingsystem", name, framing_type}`; then synchronise the
  systems of this type (5.9).
- A new type: from the browser (`Families > Framing System Types > New Type`) or with the `New`
  button next to Framing Rule. The name is unique.

**Framing Rule** (`type {category:"framing"}`):

- The existing Rune Type Properties scalar fields are preserved (spacing, thickness, depth, headers,
  material, direction, stock, etc.).
- Add a **Sections** table by role:
  - columns Role (select from `Role::ALL`), Width, Depth, Plies (1..8), Plies Axis (width/depth),
    Material (project material list or None), Density (kg/m³);
  - `Insert Section`, `×`;
  - saved as `type {category:"framing", sections: {role: {width, depth, plies, plies_axis,
    material, density}}}`.
- Saving the rule synchronises systems whose `rule.framing_type` equals this name (5.9).

### 5.7. Framing in wall, floor and roof types

Rune Type Properties for `wall`, `floor`, `roof`:

- Add a **Framing** row (Select: None + `types.framing`) to the Construction/Structural group.
- Next to it or in the same section — the type layers table with columns: Function, Material,
  Thickness, **Framed** (only for Structure), where Framed is a checkbox; one layer can be marked.
- Framing is unavailable (greyed out) until **Framed** is marked on a structural layer; the tooltip
  explains this.
- For wall, floor and roof the same rule applies: members sit in the marked layer; for floor/roof,
  when no mark is present, the core may take the thickest structural layer, but this task's UI
  requires an explicit mark before choosing Framing.
- `Apply`/OK:
  - if Framing is non-empty and no layer is marked — error, save nothing;
  - otherwise `type {category, name, framing, layers:[…]}`; layers are passed in full, preserving
    function/material/thickness/variable and the updated `framed`.
- After saving a floor/roof/wall type: re-read the elements; `framing` in the instance Properties is
  resolved (own or from the type), `None` on the instance means "same as the type".
- The instance's individual Framing remains an override; Frame/Unframe work on the instance as they
  do now in Rune.

### 5.8. Instance properties and Project Browser

**Properties.**

- FramingSystem:
  - Name, Kind, Host (reference), Location/At, Framing Rule, Members count, Mass;
  - buttons `Edit Type` (system type), `Edit` (system dialog), `Place Members`;
  - the outline/faces are not edited in Properties.
- FramingMember:
  - Key, Role, Host, System (references), Start/End, Width, Depth, Plies, Length, Material, Density,
    Mass;
  - an `Edit`/`Place Members` button with this row.
- The rows must be in `props/table.rs` and `props/names.rs`; categories `framingsystem` and
  `structuralframing` (displayed as "Framing").

**Project Browser.**

- `Families`: groups `Framing Rules` (`types.framing`) and `Framing System Types`
  (`types.framing_system`); clicking opens Type Properties.
- `Framing System Types` has `New Type`; a rule can be created only via a system (as in egui).
- `All`: a `Framing Systems` group with all systems, including empty ones. Context menu: `Edit`,
  `Edit Type`, `Place Members`, `Edit Boundary`.
- Selecting a single system in the browser selects it in the model and makes it active for commands.

### 5.9. Synchronisation after saving a type or rule

After a successful `type`:

- for `framingsystem`: for all systems with this `type_name` run
  `framing_system {id, type, generate:true}`;
- for `framing`: for all systems where `sys.rule.framing_type == name` and `type_name` is non-empty,
  run `framing_system {id, type: sys.type_name, generate:true}`;
- several systems — in one `Host::batch` (one Undo), labelled "framing systems rebuilt";
- errors of individual systems — collected into a message without rolling back the rest, if batch
  allows it; otherwise — the first refusal and change nothing.

This is UI logic: the `type` core does not re-lay systems.

### 5.10. Views, V/G, schedules, IFC

- Plan: the system outline — dashed; members — solid lines (core). Verify that Rune does not
  override `Drawing` and does not draw members dashed.
- Visibility/Graphics: categories `framingsystem` and `structuralframing`; subcategories
  `floorframingline` and `roofframingline` (Floors/Roofs > Framing Lines) — enabled by default
  (core); verify that Rune shows them in the list and toggles them.
- Schedule: category `structuralframing` with Role/Section/Plies/Length/Volume/Mass,
  `framingsystem` and `framingmember` (computed) — verify they are present in Rune's category list.
- IFC: the UI adds nothing; export is already in the core.

### 5.11. Text and translations

- All new labels/tooltips/errors — via `t`/`msg!`/`tf`; English keys in code.
- Update `translations/ui/*.po` and `bimcraft-ui.pot` (`cargo i18n update`, then `check`).
- Help: update `docs/areas/structure-and-mep.md` (the Rune/UI section) and
  `crates/ui-rune/CLAUDE.md` if it lists modules.

## 6. Command map

| UI | Command | Key parameters |
| --- | --- | --- |
| Create Framing System | `framing_system` | `kind`, `name`, `type`, `host?`, `at?`, `outline?`, `envelope?`, `holes?`, `generate` |
| Edit system | `framing_system` | `id`, the fields above, `rule`, `generate:true` |
| Finish contour | `framing_system` | `id`, `outline`, `envelope:null`, `generate:true` |
| Grip drag | `framing_system` | `id`, `envelope:[lo,hi]` (the core re-lays `auto/` itself) |
| Delete empty system | `delete` | `ids:[id]` |
| Place Members | `framing_members` | `system?`, `host?`, `members:[…]`, `prune?` |
| One member by 2 clicks | `framing_members` | `system?`, `host?`, `members:[one]` |
| Members report (host) | `framing` | `id` |
| Members report (system/member) | — | from `element_json`/`elements`; no new command |
| Frame | `frame` | `ids`, `type?`, `angle?` |
| Remove Framing | `unframe` | `ids` |
| Type / edit type | `type` | `category`, `name`, `framing`, `layers`, `sections`, `framing_type` |
| Delete type | `delete_type` | `category`, `type` |

## 7. Rune file map

Required:

- `crates/ui-rune/src/app/actions.rs` — three new actions, the rule picker on Frame.
- `crates/ui-rune/src/discipline.rs` — new `Kind`s and routing.
- `crates/ui-rune/src/discipline/framing_system.rs` — system dialog.
- `crates/ui-rune/src/discipline/framing_members.rs` — members table + Place by 2 Clicks.
- `crates/ui-rune/src/discipline/framing_report.rs` — members/cut-list report.
- `crates/ui-rune/src/app/dialogs.rs` — opening/closing these dialogs.
- `crates/ui-rune/src/app/types.rs`, `crates/ui-rune/src/typeprops.rs`,
  `crates/ui-rune/src/ui/types.rs` — Framing System Type, Framing Rule Sections, type
  Framing/Framed.
- `crates/ui-rune/src/props/table.rs`, `props/names.rs`, `props/kind.rs`, `props/panel.rs` — the
  FramingSystem/FramingMember rows, resolved Framing.
- `crates/ui-rune/src/views.rs`, `app/browser.rs`, `ui/browser.rs`, `context.rs` — groups/menus.
- `crates/ui-rune/src/app/grips.rs`, `ui/plan.rs` — the system's 8 grips, faint cross.
- `crates/ui-rune/src/app/tooling.rs`, `tooling.rs`, `ui/options_bar.rs`, `ui/plan.rs` — the
  outline and two clicks.
- `crates/ui-rune/src/app/viewgraphics.rs` — Framing Lines subcategories.
- `crates/ui-rune/src/app/schedule.rs` — schedule categories.
- `translations/ui/*`, `docs/areas/structure-and-mep.md`, `crates/ui-rune/CLAUDE.md`.

Tests next to the modules: `app/actions_tests.rs`, `discipline/*/tests.rs`,
`app/types/tests.rs`, `props/tests.rs`, `views/*/tests.rs`, `app/grips_tests.rs`,
`app/tooling_tests.rs`, `app/viewgraphics_tests.rs`.

## 8. Test plan

1. **Actions.** Frame/Remove/Framing System/Place Members/Members are in the ribbon and Find; no
   selection — a tooltip; Frame with several rules shows the picker.
2. **Manual system creation.** No selection → `framing_system {kind:manual, type:…}` + outline;
   Finish → `generate:true`, status with the member count; Cancel → no system; an empty type was not
   created.
3. **Outline.** Points/Backspace/Enter/Esc; the existing outline is shown; Finish changes `outline`;
   `holes` are not lost.
4. **Grips.** 8 grips; drag changes `envelope`; `auto/` members recomputed; `manual/` ones stay in
   place.
5. **System dialog.** Fields are read; changing rule updates Spacing/Depth/Material; OK generates;
   Cancel changes nothing; an error stays in the dialog.
6. **Place Members.** Population from system/member/host; Insert/Delete/Copy; prune; OK in one Undo;
   repeating with the same keys keeps ids/GUIDs.
7. **2 clicks.** Role/section/elevation from the Options Bar; the `manual/1` key; chain; Esc;
   preview; a free member without system/host.
8. **Report.** Host/system/member; members, cut list, warnings, Copy.
9. **Framing System Type.** One Framing Rule row; Edit/New/Delete; an empty rule — refusal; saving
   synchronises systems and re-lays members.
10. **Framing Rule Sections.** Add/Delete/role; saving `sections`; the rule's systems are recomputed.
11. **Wall/floor/roof types.** Framing greyed out without Framed; Framed on structural; Apply saves
    `framing` and `layers`; an error without a marked layer; the instance shows resolved framing.
12. **Browser.** Groups and menus; an empty system can be selected.
13. **V/G/schedule.** Framing Lines enabled, hidden; `structuralframing` rows.
14. **File/undo.** Save/Open; framing of systems and types; one Undo per batch.

## 9. Acceptance criteria

- [ ] Rune has all three buttons and their dialogs work.
- [ ] Creating a system does not open an extra window, gets a type and lays out members.
- [ ] The outline is drawn/edited, grips move the envelope, members follow.
- [ ] Place Members and Place by 2 Clicks create/update members with keys and a single Undo.
- [ ] The Members report shows the tables and Copy.
- [ ] Type Properties: Framing System Type with a mandatory rule; Framing Rule with Sections.
- [ ] Framing in wall/floor/roof types, greyed out without Framed, saving and resolved display.
- [ ] Browser: Framing Rules, Framing System Types, All > Framing Systems, menus.
- [ ] V/G/schedule/IFC are not broken; plan — outline dashed, members solid.
- [ ] `cargo check`, `clippy`, `fmt`, `i18n check` — green; CI green.
- [ ] Translations and documentation updated.

## 10. Risks and solutions

1. **Rune has no shared project sketch/Edit Boundary.** Solution: a separate transient tool for the
   system outline (points + Enter), without the egui sketch. A full floor/roof editor is a separate
   task.
2. **Rune Type Properties does not edit layers.** Solution: a minimal layers table with Framed;
   thickness/material/adding layers — the next step, if needed.
3. **Nested modal windows.** If Rune Kit does not allow a window on top of a window, a single dialog
   with a Back/return button is allowed: OK/Cancel of the rule returns to the system type; the
   return behaviour matters more than the visual stack.
4. **Synchronising systems after a type.** The core does not do it; the UI makes a batch. If batch
   does not allow partial success — the first refusal, change nothing.
5. **Outline holes.** Supported by the core; in v1 preserve existing ones, do not lose them when
   editing; drawing new ones is the next step.
6. **Release.** If the UI cannot be finished entirely, release in slices: (1) buttons + dialog +
   outline/grips; (2) members/2 clicks; (3) types/rules; (4) browser/VG. The core is already ready,
   so the slices are safe.

## 11. Order of work (atomic commits)

1. Ribbon actions + the rule picker on Frame + tests.
2. `ensure_system_type` + manual system creation + the system dialog.
3. Outline tool + Finish/Cancel + faint cross.
4. 8 grips + envelope + tests.
5. Place Members dialog + tests.
6. Place by 2 Clicks + Options Bar + tests.
7. Members report + Copy.
8. Type Properties: Framing System Type + Framing Rule Sections + sync.
9. Framing/Framed in wall/floor/roof types.
10. Project Browser + instance Properties.
11. V/G/schedules + translations + documentation.

## 12. Definition of Done

- All the listed UI is restored in Rune, and the behaviour matches SPEC-033.1 and the final egui UI.
- No `egui` import and no core/format change within the task.
- All new actions are available from the ribbon and Find; all labels are translated.
- Rune tests cover scenarios 8.1–8.14; CI is green on Linux/Windows/macOS.
- Documentation and translation catalogues are updated.
