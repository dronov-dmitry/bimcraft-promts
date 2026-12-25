# SPEC-033.1. Framing members and systems: core primitives

Status: **implemented** (2026-11-29); branch `feat/framing-member-primitives`, PR #677. Changes made
during implementation — section 14
Date: 2026-11-26 (updated 2026-11-29)
Project: BIMCraft 033 (snapshot 2026-11-26); `crates/core/src/model.rs` — elements, `commands.rs` —
commands, `schedule.rs` — schedules, `ifc.rs` — IFC, `render.rs`/`view3d.rs` — views
Source: the first part of the split SPEC-033. The "Panel framing" plugin (SPEC-033.2) cannot build a
correct frame with ordinary beams and columns: a stud is vertical, a rafter is sloped, a member has a
role, host, system and section, and IFC must be `IfcMember`/`IfcBeam`.
Task type: new model elements and low-level commands; the `.bimc` format is extended additively.

> **In short.** The core already has frame **calculation** (`frame`, `framing`, `timber_framing`), but
> not the elements themselves. The plugin cannot build a model from them: an ordinary beam does not
> stand vertically, a column has no material and role, IFC comes out as `IfcColumn`, and there is no
> system and no weight. 033.1 adds only the primitive: `FramingMember`, `FramingSystem`, the batched
> members write, fields in `elements`, the `structuralframing` schedule, display and IFC. There is no
> wall generator, `beam_system` or `refresh_framing` here — that is done by plugin 033.2.

## 0. General working rules

1. Language — Russian; code, error strings and identifiers — English; window strings — `msg!`/`t()`.
2. Tests — only on request; CI separately. `check`, `build`, `clippy` (without
   `--all-targets`), `fmt --check`, `i18n check` are allowed.
3. No new dependencies; `unsafe` is not added.
4. Old projects are read as is; members and systems are new elements, without migration.
5. Do not extend the task: no automatic layouter, `wall_framing`, `beam_system`,
   `refresh_framing`, panel schedules or CNC. Only what SPEC-033.2 cannot work without.

## 1. The essence of the problem

| What already exists | What the plugin lacks |
| ------------------- | --------------------- |
| `frame {ids, type}` and `framing {id}` — calculation of studs, plates, headers, joists and rafters | no elements: this is reading |
| `timber_framing` — layout of a single wall | no elements and no system |
| `beam {points}` — horizontal and sloped runs | no vertical studs, role, host, system |
| `structural_column` — vertical column | no material, role, IFC as `IfcMember`, framing sections |
| `schedule`, `ifc`, views | no framing elements in them |
| `create_group` | not a framing system: no rule, roles, masses, cascade |

The plugin cannot "pretend": if a stud is a column, the IFC will be `IfcColumn`, not `IfcMember`; if a
plate is a beam, it has no role and host; if a system is a group, it cannot be recalculated and
weighed as framing. That is why one low-level element and one system are needed.

## 2. Goals

1. `FramingMember` — an element of the category `structuralframing` (displayed as "Framing"):
   a thin rectangular timber, vertical, horizontal or sloped, with role, host, system, key, section,
   material, density, length, volume and mass.
2. `FramingSystem` — the owner of members: a wall/floor/roof or a path; the system kind and the rule
   it was built by.
3. Low-level commands `framing_system` and `framing_members` (batched, by keys, one undo) — the
   plugin passes ready-made elements, the core creates/updates them.
4. `elements` returns member and system with the fields `kind`, `host`, `system`, `role`, `section`,
   `length`, `volume_m3`, `mass_kg`, `key`.
5. `schedule` gains the category `structuralframing` with the fields Role, Section, Length, Volume,
   Mass; XLSX/CSV work as for other schedules.
6. Members are visible in plan, section and elevation as the category `structuralframing`; in a
   general plan they can be hidden by a category setting.
7. IFC: `IfcMember` for studs/plates/headers, `IfcBeam` for joists/rafters; a relation to the host;
   `.glb` — like ordinary elements.
8. Deleting a system deletes its members; deleting a host deletes/warns about systems.
9. The `.bimc` format is extended additively; old files without members open.
10. All framing commands (`frame`, `unframe`, `framing`, `framing_system`, `framing_members`, `timber_framing`) are available
    from buttons on the Structure > Framing ribbon; the commands are not hidden in MCP/CLI only.

## 3. Non-goals

- No `wall_framing`, `beam_system`, `refresh_framing` — those are commands of plugin 033.2.
- No automatic layout, spacing, openings, corners, headers or cutting — that is the plugin.
- No panel schedule, no sheathing/insulation weight and no takeoff — that is the plugin and SPEC-032.
- No CNC, BVX/XML, cutting optimisation or load-bearing calculation.
- No framing UI panel; the plugin draws its own form and report.
  (Overridden by the §13 amendment: the framing command buttons exist on the Structure > Framing ribbon;
  the plugin 033.2 still has no forms and reports of its own.)
- No changes to the existing `frame`/`unframe`/`framing` commands; they remain calculation.
- No mandatory density in materials: density is set by the member; otherwise the mass is empty.

## 4. Model

### 4.1. `FramingMember`

A new variant `Element::FramingMember(Member)`, category `"structuralframing"`.

> The category key is `structuralframing`, not `framing`: a wall already has the subcategory
> `framing` (the computed framing) in Visibility/Graphics and Object Styles, and an identical key
> would mix them up. The display name is "Framing"/"Structural Framing"; in `elements` `kind` is
> `"framing"`.

```text
Member {
  key: string,                 // stable key within the system: stud/0, header/<guid>, ...
  role: Role,                  // stud|king|jack|cripple|bottom_plate|top_plate|header|sill|blocking|
                               // joist|rim|trimmer|rafter|ridge
  host: Option<Guid>,          // wall/floor/roof if the member belongs to it
  system: Option<Guid>,        // FramingSystem if the member is in a system
  start: [x, y, z],            // member axis, mm
  end: [x, y, z],
  width: f64,                  // section of one ply, mm
  depth: f64,                  // mm
  plies: u32,                  // 1 by default; 2 for a double header
  plies_axis: width|depth,     // side by side along width_axis (default) or stacked along depth_axis
  width_axis: [x, y, z],       // unit width vector, perpendicular to the axis
  depth_axis: [x, y, z],       // unit depth vector, perpendicular to the axis and width_axis
  material: String,            // library material, usually Timber
  density: Option<f64>,        // kg/m³; null — the mass is not calculated
  params: map,                 // design parameter values
}
```

- The member axis is `end - start`; `length = |end - start|` (mm).
- The section is `width` of one ply by `depth`; the `plies` plies stand side by side along `width_axis`
  (`plies_axis: width`, default) or stacked along `depth_axis` (`plies_axis: depth`, a flat
  header).
- Total width = `width * plies` with `width`; total depth = `depth * plies` with `depth`;
  volume = `width * depth * plies * length` mm³ in both cases.
- Mass = volume in m³ × `density` if density is set; otherwise `null`.
- `width_axis` and `depth_axis` are unit, mutually perpendicular and perpendicular to the axis; the
  core checks this instead of guessing.
- For a stud the axis is vertical, `width_axis` runs across the wall, `depth_axis` — along the wall.
- For a plate/header the axis is horizontal; for a rafter — along the slope; `depth_axis` is the
  normal to the slope plane, so a rafter's depth is measured square to the slope, as in SPEC-033.
- `key` is non-empty and unique within the system; when updating by key the id and GUID are preserved.
- A member may have no system and no host (a lone stud) if the role allows it.

### 4.2. `FramingSystem`

A new variant `Element::FramingSystem(System)`, category `"framingsystem"`.

```text
FramingSystem {
  name: string,
  type?: string,               // Framing System type; its kind and rule are applied when switching
  host: Option<Guid>,          // wall, floor or roof
  path: Option<[[x, y], [x, y]]>, // axis of a beam system; host and path are mutually exclusive
  at: Option<[x, y]>,          // point of an empty manual system for its outline; without it — the origin
  envelope: Option<[[x, y, z], [x, y, z]]>, // editable box after dragging grips; without it — from host/path/members
  kind: wall|joists|rafters|manual,
  rule: Rule,                  // what was requested at generation; the core does not recalculate
  members: [Guid],             // members of the system
}
```

`Rule` is a typed record with `default` (all fields optional):

```text
Rule {
  framing_type?, spacing?, thickness?, depth?, header_height?, openings?,
  direction?, offset?, length?, material?, density?
}
```

- `wall` — a wall system; `host` is required and must be a wall.
- `joists`/`rafters` — floor/roof or a path; `host` or `path` is required.
- `manual` — a system without a host and a path; with `outline`/`envelope` the core also lays out
  members in it.
- The core stores `rule` as data and returns it in `elements`. With `generate: true` it recalculates
  real members by the rule: the computed framing of a framed host or a grid over the outline. Without
  `generate` the rule remains configuration only.
- `members` — back references; a member remembers its `system`; both sides are consistent.

The Framing System type (`Types::framing_system`, `type {category: framingsystem, …}`) has no settings
of its own: it only names one Framing Rule.

```text
FramingSystemType {
  framing_type                  // required: name of the Framing Rule (types.framing)
}
```

Everything else lives in the Framing Rule (`FramingType`):

```text
FramingType {
  spacing, thickness, material, bottom_plates, top_plates, kings, jacks,
  headers, sill_plates, corner, tee, stock, rim, lap, bridging, ...,
  direction?,                   // direction of joists/rafters
  sections: {role: {width, depth, plies, plies_axis, material?, density?}}
}
```

The fields `kind`, `direction`, `sections`, `spacing`, `thickness`, `header_height`, `material`,
`density` remain in `FramingSystemType` only for reading old files; the interface does not show them,
and `rule()` takes the values from the Framing Rule. `kind` is a property of the system instance and is
not changed by the type.

`FramingSystem.type` — the name of such a type; when the type changes the core copies `rule` into the
system. `envelope`, `outline` and the host do not move: the configuration changes within the same
outline. Members created via `generate` (keys `auto/…`) are rebuilt by the new rule; manually placed
ones remain and receive new sections by their roles.

### 4.3. Serialization and format

- New `Element` variants are serialized with `#[serde(default)]`; an old file without them is readable.
- If a build without these variants were to lose framing silently, raise `FORMAT` and add a
  `Model::migrate` step; the new build reads old files without changes.
- Members and systems get ids and GUIDs by the common rules (`ids.rs`); the GUID does not change when
  updating by key.
- Both members and systems are written to the file; the computed `frame`/`framing` are not replaced.

### 4.4. `Model::check` validations

- Coordinates, axes and sizes are finite and within `MAX_COORD`.
- `length > 0`, `width > 0`, `depth > 0`, `plies` 1–8.
- `width_axis` and `depth_axis` are unit, orthogonal to the axis and to each other (tolerance 1e-6).
- `density` is either null or a finite `>= 0`.
- `at` and `envelope` — finite coordinates; in `envelope` the bottom is below the top along each axis.
- `material` is either empty or present in the project library.
- `key` is non-empty, at most 128 characters, unique within the system.
- `system` and `host` exist and have the correct type; a member of a system does not reference someone
  else's system; the `system.members` list matches the members whose `system` is this GUID.
- `kind` and `host` match: `wall` — a wall, `joists` — a floor, `rafters` — a roof; `manual`
  without host/path; `path` and `host` are not set at the same time.
- Standard errors name the member/system and what to fix; the command is rolled back.

## 5. Commands

### 5.1. `framing_system`

```
{framing_system}
{id? | name?, host?, path?, at?, envelope?, outline?, type?, kind, rule?, generate?, members?}
```

- Creates a system or updates an existing one by `id`/GUID/name.
- `kind` is required on creation; `host`/`path` per kind; `at` — the point of a manual system,
  `envelope` — its editable box after dragging grips, `outline` — an arbitrary simple outline in plan;
  `type` — the Framing System type whose `kind` and `rule` are taken as the base (explicit
  `kind`/`rule` override them).
- `rule` — a `Rule` object; missing fields are defaulted.
- `generate: true` — **recalculate and create** members by the rule and outline: for a framed host its
  computed framing is taken (studs, joists, rafters), otherwise a grid is laid over `outline`/`envelope`
  with step `spacing` along `direction` (`x` unless `y`). Values are taken **from the Framing Rule first** —
  spacing, thickness, material, `direction` and `sections` by role; the instance `rule` fields only fill in
  what the rule does not define. That is why editing the Framing Rule and pressing OK in the system type copies
  `rule` into the system again and rebuilds the members. The first and last beams are always placed — half a
  section plus `offset` inwards from the outline edges — so even an outline narrower than one step gets a beam.
  A manual system becomes real too: its members are visible and appear in the schedule.
- A repeated `generate` updates members by `auto/…` keys, creates missing ones and deletes stale ones;
  manually placed members are left alone. The reply contains `generated: {created, updated, removed, warnings}`.
- `members` — an optional list of already created members; usually they are assigned via `framing_members`.
- Returns `{id, guid, name, kind, host, path, at, envelope, outline, rule, members, generated?}`.

### 5.2. `framing_members`

```
{framing_members}
{system?, host?, members: [spec, …], prune?: true}
```

`spec` is one member:

```json
{"key": "stud/0", "role": "stud",
 "start": [100, 200, 0], "end": [100, 200, 2390],
 "width": 38, "depth": 89, "plies": 1,
 "width_axis": [0, 1, 0], "depth_axis": [1, 0, 0],
 "material": "Timber", "density": 500}
```

- `system` — id/GUID of an existing system; without it the members are manual.
- `host` without `system` — manual members of that host; without both — free-standing.
- For each `spec` a member of the same `system` (or of the same manual group `host`) with the same
  `key` is looked up:
  - found — geometry/section/role/material are updated, id and GUID are preserved;
  - not found — a new one is created.
- `prune: true` — members of the system whose keys are absent from the list are deleted; false by default.
  Without `system`, `prune` is not accepted: manual members are not deleted in a batch.
- One call — one transaction and one undo; an error in any spec rolls back the whole batch.
- The limit is 5000 members per call; more — an error asking to split.
- Returns `{system: id|null, created, updated, removed, members: [{key, id, guid}]}`.
- Does not change `rule` and does not recalculate the layout; the plugin does that.

### 5.3. `delete` and cascade

- `delete {ids: [system]}` deletes the system and all its members; the reply contains `removed_members`.
- `delete {ids: [host]}` deletes the systems of that host, their members and all manual members with this
  host; the reply contains `removed_systems` and `removed_members`. If the host cannot be deleted,
  the command refuses with a clear message and changes nothing.
- `delete {ids: [member]}` deletes the member and removes it from `system.members`; the system remains.
- `ungroup`/groups are not used for systems.

### 5.4. `elements`

Member (`category: "structuralframing"`):

```json
{"id": 100500, "guid": "…", "category": "structuralframing", "kind": "framing",
 "key": "stud/0", "role": "stud", "host": "…", "system": "…",
 "section": "38 x 89", "plies": 1, "width": 38, "depth": 89,
 "length": 2390, "volume_m3": 0.0081, "mass_kg": 4.05,
 "material": "Timber", "level": "…", "start": [100,200,0], "end": [100,200,2390]}
```

System (`category: "framingsystem"`):

```json
{"id": 100600, "guid": "…", "category": "framingsystem", "kind": "wall",
 "name": "Panel P-01", "host": "…", "rule": {…}, "members": ["…"],
 "count": 34, "mass_kg": 210.4}
```

- `elements {category:"structuralframing", host: wall}` — members of the wall; `structural framing` —
  the same key. `Model::host_of` for a member returns its `host`, so the `host` filter works for
  framing too.
- `elements {category:"structuralframing", field:"System", value: system}` — members of the system.
- `elements {category:"structuralframing", field:"Role", value:"stud"}` — by role.
- `elements {category:"framingsystem", host: wall}` — systems of the host.
- `section` — `"38 x 89"` for one ply, `"2 x 38 x 184"` for two.
- `volume_m3` and `mass_kg` always, if the sizes exist; `mass_kg` is null without density.
- `elements` does not recalculate framing; it only reads members/systems.

### 5.5. `schedule`

A new category `structuralframing` (elements), separate from the computed `framingmember`:

| Field | Value |
| ----- | ----- |
| Host | host (wall/floor/roof) |
| Host Type | host type |
| System | system |
| Role | stud, plate, header, joist, rafter… |
| Section | `38 x 89` or `2 x 38 x 184` |
| Length | length along the axis, mm |
| Volume | volume, m³ |
| Mass | mass, kg (empty without density) |
| Key | key |
| Level | level |
| Count | quantity |

- `schedule {category:"structuralframing", fields:[...], grouped?: true, path?}` works like other
  schedules; XLSX/CSV — via the existing `path`.
- Grouping by Role + Section + Length gives a cut list.
- The category `framingmember` remains for the computed framing and is not mixed with `structuralframing`.

### 5.6. What the core does not have

- No separate `wall_framing`, `beam_system`, `refresh_framing`.
- No recalculation of a system rule without `generate`: a plain `framing_system` call only saves the configuration.
- No panel schedule and no sheathing weight.

Member recalculation is part of `framing_system` with `generate: true` (and the OK button in the system dialog):
the core itself creates and updates members, so the plugin is no longer needed for that. The computed
`frame`/`framing` is not replaced by this and keeps working separately.

## 6. Views and IFC

### 6.1. Views

- The category `structuralframing` — a separate category in Object Styles and Visibility/Graphics.
- In plan — thin lines along the section; if the cut plane does not intersect the member, the part visible
  from above is drawn with a solid line. In plan, only the Framing System outline is dashed, never its members.
  In a general plan the category can be hidden.
- In section — the member section; in elevation — the visible members.
- In 3D/GLB — ordinary timber geometry.
- The category `framingsystem` is also separate: the system is visible as a dashed outline in plan and a thin
  dashed framing box in 3D/GLB; the outline is built from the host, the path, the bounding box of the members
  or the `at` point of an empty manual system. An empty system is therefore visible and selectable even if it
  contains no member at all.
- The computed wall framing (`frame`) remains under the wall's `framing` subcategory; the materialized
  members are a separate category `structuralframing`. The plugin 033.2 removes `frame` after materialization
  so that there is no double display; the core does not impose that choice.

### 6.2. IFC

- The roles `stud`, `king`, `jack`, `cripple`, `bottom_plate`, `top_plate`, `header`, `sill`,
  `blocking` — `IfcMember` with PredefinedType `STUD`, `PLATE` or `MEMBER`.
- The roles `joist`, `rim`, `trimmer` — `IfcBeam` with PredefinedType `JOIST`; `rafter`, `ridge` —
  `IfcBeam` with PredefinedType `BEAM` and ObjectType `Rafter`/`Ridge` (in IFC4 `IfcBeam` has no
  `RAFTER`).
- The member GlobalId is derived from the system/host GUID and `key`, so it survives an update.
- The member is bound to the host (`IfcWall`/`IfcSlab`) and to the level; IFC has a relation to the host,
  not just membership in a level.
- Name and ObjectType — the role; Tag — `key`.
- Material — `material`; width/depth — in `Qto_*BaseQuantities` (Length, Width, Depth, Volume,
  GrossWeight, if density exists).
- The computed framing, if not yet removed by `unframe`, is exported as before; the plugin must remove
  it to avoid duplicates. The core does not guess which of the two sources is primary.

## 7. Test plan

1. **Member.** Create a vertical stud, a horizontal plate and a sloped rafter;
   `elements` returns length, section, volume, mass; `length`/`section` match the specified ones.
2. **Batch.** `framing_members` with 3 members — one undo; a repeat with the same `key`s updates, id/GUID
   do not change; `prune` deletes the extra one.
3. **Section.** `plies: 2` gives `Section = "2 x 38 x 184"` and doubled volume.
4. **System.** `framing_system` creates wall/joists/rafters/manual; `elements` returns rule,
   members and mass; `delete` of the system deletes the members.
5. **Cascade.** Deleting the host deletes its systems/members and reports counts; on refusal the model
   is unchanged.
6. **Checks.** Zero length, negative section, non-orthogonal axes, foreign host, duplicate key — an error
   naming the field; the model is unchanged.
7. **Schedule.** `schedule {category:"structuralframing"}`: Role, Section, Length, Volume, Mass; grouped
   gives a cut list; XLSX is written.
8. **Views.** The member is visible in plan/section/elevation; hidden by the `structuralframing` category; the computed
   framing is not duplicated if the wall is `unframe`d.
9. **IFC.** A stud is `IfcMember`, a joist is `IfcBeam`, there is a relation to the host and mass; IfcOpenShell
   opens it.
10. **File.** Save/open preserves members/systems; an old file without them opens; the GUID is stable
    after `framing_members` with the same keys.
11. **Regression.** `frame`/`framing`/`timber_framing`, old schedules and IFC are unchanged.
12. **Hip/valley.** A hip roof gives 4 hip rafters, an L-shaped roof — hips and a valley; a seam gives neither a member
    nor a warning; with zero depth of two layers — a warning, not a member.
13. **Plan.** A member not intersected by the cut plane is drawn with a solid line; only the
    Framing System outline is dashed.
14. **Place by 2 Clicks.** Two clicks create a member with the first free key `manual/<n>`, the role and section
    from the Options Bar; the next click continues the chain; Esc resets the start, a second Esc exits.
15. **Outline.** Dragging a grip and Finish Edit Boundary recalculate `auto/…` members over the new outline;
    `manual/…` stay; the reply contains `generated` with counts.

## 8. Acceptance criteria

- [ ] `FramingMember` and `FramingSystem` in the model, the file and `elements`.
- [ ] Role, section, length, volume, mass, host, system, key.
- [ ] `framing_system` and `framing_members` batched, one undo, GUIDs stable by key.
- [ ] `prune`, cascade of deleting a system/host.
- [ ] The `structuralframing` schedule with Role/Section/Length/Volume/Mass, XLSX/CSV.
- [ ] Views: plan/section/elevation, the `structuralframing` category can be hidden; systems are visible as a dashed outline in plan and 3D, including empty ones.
- [ ] IFC: IfcMember/IfcBeam by role, a relation to the host.
- [ ] The format is additive; old projects open.
- [ ] All framing commands except the legacy `timber_framing` are available from Structure > Framing buttons (§13), with the `framing_system`, `framing_members` dialogs and the `framing` report.
- [ ] The system outline is an arbitrary simple polygon, edited by the same `edit_boundary`/sketch as for a floor; Framing System types with `rule` and `sections` switch without changing the outline.
- [ ] No `wall_framing`, `beam_system`, `refresh_framing` in the core.

## 9. What already exists and must not be duplicated

| Component | State | In 033.1 |
| --------- | ----- | -------- |
| `frame`/`unframe`/`framing` | exists, calculation | do not change; the plugin uses it |
| `timber_framing` | exists, reads a single wall | do not change |
| `beam`, `structural_column` | exist | do not use as a member; do not change |
| `schedule` category `framingmember` | exists, computed | do not mix with `structuralframing` |
| IFC of the computed framing | exists | do not break; new export only for members |
| Element category `structuralframing` | **absent** | add |
| `FramingMember`/`FramingSystem` | **absent** | add |
| `framing_system`/`framing_members` | **absent** | add |
| `elements` fields | **absent** | add |
| `structuralframing` schedule | **absent** | add |
| Members views/IFC | **absent** | add |

## 10. Documentation

- `docs/areas/levels-walls-roofs.md` — member and system, the relation to `frame`.
- `docs/areas/structure-and-mep.md` — beam systems, roles, mass.
- `docs/areas/schedules.md` — the category `structuralframing`.
- `docs/areas/ifc-exchange.md` — IfcMember/IfcBeam and the relation to the host.
- `docs/areas/plugins.md` — an example plugin calling `framing_members`.

## 11. Risks and questions

| Risk | Answer |
| ---- | ------ |
| Hundreds of members bloat the file | thin elements; the plugin batches; the limit is 5000 per call |
| Duplication with the computed framing | the plugin removes `frame` after materialization; the core does not guess |
| No density in materials | density on the member; the plugin passes 500 for timber; null — no mass |
| The user moves a member | the member is editable; the system is not recalculated by itself; the plugin reports the mismatch |
| IFC compatibility | roles and PredefinedType; verify with IfcOpenShell |
| 29 panels in one undo | not for 033.1; see the plugin limits in 033.2 |

1. Is a `FramingSystem` needed as a separate element or is a group enough? In 033.1 — separate: a group
   has nowhere to store the rule and mass, and the plugin needs the cascade and refresh.
2. Are `plies` needed on a member or does the plugin create a separate member per ply? In 033.1 — `plies`,
   otherwise the schedule will not give `2 x 38 x 184`.
3. Is a manual member outside a system needed? Yes, `role` and `system: null` allow it.

## 12. Definition of Done

- [ ] Member/system model, validations, format and migration.
- [ ] `framing_system`, `framing_members`, `delete` cascade.
- [ ] `elements` and `schedule` for the `structuralframing` category.
- [ ] Views and IFC.
- [ ] Buttons for all framing commands and their dialogs (§13).
- [ ] An arbitrary system outline via `edit_boundary` and Framing System types with `rule`/`sections`.
- [ ] Tests §7 (on request), documentation §10.
- [ ] SPEC-033.2 requires no other core changes.

## 13. UI buttons

All framing commands are available from buttons on the **Structure > Framing** ribbon:

| Button | Command | What it does |
| ------ | ------- | ------------ |
| Frame | `frame` | frames the selected walls/floors/roofs; the type is chosen from a list |
| Remove Framing | `unframe` | removes the computed framing |
| Framing System | `framing_system` | with no system selected: immediately creates an empty manual system (without a host) and opens the sketch for drawing an outline from scratch, without an initial box; `Finish Edit Mode` saves `outline` and opens the system dialog, `Cancel Edit Mode` deletes the empty system. With a system selected it opens the dialog (`kind`, host, `rule`, `Framing Rule`); `OK` sends `generate: true` and creates/recalculates members |
| Place Members | `framing_members` | a table dialog: system/host from the selection, `prune`, one row per member (role, start/end, width, depth, plies, material, density); selecting a system/member fills the rows; the `Place by 2 Clicks` button closes the table and enables the **Place Framing Member** tool: two clicks in plan create a member with the role/section of the first row, role/width/depth/plies/elevation are edited in the Options Bar, the chain continues until Esc |
| Members | `framing` | table reports for any Framing element: members and cut list of a wall/floor/roof, members of a Framing System or the data of a Framing Member; the `Copy` button copies the tables as TSV |

`timber_framing` remains a command for scripts and plugins (a legacy request on a single isolated wall), but it no longer has a button in the panel.

- Buttons call the same commands through `Session::execute`; they add no logic of their own for layout or validation.
- Dialogs show the command error and do not close on refusal; a successful call is one Undo step.
- `Framing System` and `Place Members` are highlighted while their dialog is open.
- A selected system shows 8 grips in plan: 4 corners (nodes) and 4 side midpoints (edges). Dragging
  writes `envelope` via the `framing_system` command; the plan outline, the 3D framing box and the grips themselves
  follow it. Without `envelope` the grips take the current outline from the host/path/members/`at`.
- When the outline changes (grips or Edit Boundary), the system's own `auto/…` members are recalculated and follow the
  new outline; `manual/…`, placed by hand, stay where they are.
- `Edit Boundary` and the plan take the same outline: `envelope` after grips takes precedence over the old `outline`, so
  inside the sketch you see exactly what the person moved outside. After Finish `envelope` is reset and the new
  outline is written to `outline`.
- `generate` always places at least the first and last beams of the outline (half a section inwards from the edges),
  the intermediate ones at `spacing`; an outline narrower than one beam gets one in the centre. An empty frame because
  of a small outline or a spacing larger than the outline no longer happens.
- Right-click on a system in the Project Browser: `Edit` (instance: `kind`/`host`/`at`), `Edit Type` (system type) and
  `Place Members`; on a member — `Edit` (the same `framing_members`, filled with its key).
- In the Framing System properties, the `Edit Type` button opens the Type Properties of its **Framing System Type**.
- The type window is called **Framing System Type**; it has only `Framing Rule` — a drop-down list
  (`types.framing`) with `Edit`, `New`, `Delete` buttons. The type has no `Kind`, `Direction`, `Sections` of its own.
- `Edit`/`New` open the **Framing Rule** window on top of the Framing System Type window; OK or Cancel return
  to Framing System Type instead of closing everything.
- `Edit Boundary` for a Framing System is the same button, in the same place on the **Mode** panel on the right, as for a floor/ceiling/
  roof/shaft: it appears when one system is selected in Modify and opens the same sketch (`edit_boundary`). Creating or
  modifying a system selects it immediately, returns the tool to Modify and raises the context tab, so the button
  is available without extra clicks.
- The Framing System type (`type {category: framingsystem}`) is visible in the system's Type Selector; switching copies the
  `rule` of its Framing Rule into the system without changing the outline (`outline`/`envelope`), the host, `kind` and members.
- The Framing System type's Type Properties has only:
  - `Framing Rule` — **required**, with `Edit` (window of this rule), `New` (create a rule
    and substitute it immediately) and `Delete` (delete the rule; the project refuses while it is in use) buttons.
- A Framing Rule (`types.framing`, `FramingType` in code) is a framing rule, not a beam container: it stores spacing,
  thickness, plates, headers, material, `Direction` and `Sections` by role. The real beams are `FramingMember`
  in the system; the rule defines their parameters and sections, and `framing_system {generate: true}` fills the system.
- The Framing Rule window edits `Direction` and the `Sections` table; the Framing System Type window does not duplicate them.
- How to create a Framing Rule (manually, there is no auto-creation):
  - **from a Framing System type**: the `New` button next to `Framing Rule` — opens the Type Properties of a new rule;
  - an existing rule: `Edit` next to `Framing Rule`; in Families — **Edit Type** → **Duplicate…** or **Rename**;
  - with the command `type {category: "framing", name: "2x4 @ 610", spacing: 609.6, thickness: 38, ...}`;
  - separately, `Frame` still lazily creates `2x4 @ 406` if the project has no rules at all — that is the behaviour of
    the `frame` command itself, not of Framing System.
  In Families > Framing Rules there is no `New Type` item: rules are created from inside a system type.
- A Framing System type is created the same way: **Project Browser > Families > Framing Systems > New Type**, then
  `Kind`, `Framing Rule`, `Direction` and `Sections` are set.
- A system without geometry can be selected in the Project Browser: `All > Framing Systems`, then Properties.
- `structuralframing` is selected in plan and 3D by a click; `FramingRule`, `SystemKind` and `PliesAxis` are shown in the
  Properties fields of the system/member.

## 14. Changes made during implementation (2026-11-29)

Section status: **implemented**; branch `feat/framing-member-primitives`, PR #677.

### 14.1. Hip/valley rafters in `frame`

Previously the intersection line of two slopes only produced the warning "no hip or valley rafter is made"; now a
real member is placed along it.

- For each line where two slopes meet, the type is determined:
  - **hip** — a joint on the outside of the roof;
  - **valley** — a joint in an inside break (a valley);
  - **seam** — two slopes in one plane; a seam gives neither a member nor a warning.
- The hip/valley member:
  - `role = rafter` (no separate role is introduced);
  - the key `face/<slope>/hip/<line>` or `face/<slope>/valley/<line>`;
  - `grain = along`, the axis runs along the joint line (`Member::frame` = the start of the line and its direction);
  - the section — `rafter thickness × max(depth of layer A, depth of layer B)`;
  - the bottom at each point — `max(bottom A, bottom B)`, the top — `min(top A, top B)`, so the beam lies in both
    structural layers; the ends are vertical.
- The ends of the jack rafters of both slopes butt against the hip/valley line instead of continuing past it.
- A warning remains only if:
  - the two layers leave no depth (`top - bottom <= EPS`) — the text names the line, both slopes and advises
    increasing the layers or framing manually;
  - the line is not a joint of two slopes but an edge where a slope ends inside the outline (a lone edge); this is a
    separate warning and still requires beams/manual framing.
- The hip/valley member goes into all outputs like an ordinary rafter: 3D, plan, section, cut list, the
  `structuralframing` schedule, IFC (`IfcBeam`, ObjectType `Rafter`).
- Code: `crates/core/src/framing/roof.rs` (`Role::Rafter`, `Member::lying`, keys `face/<i>/hip|valley/<ja>`).
  The tests `framing_roof_tests.rs`, `framing_roof_hunt_tests.rs`, `framing_roof_hunt2_tests.rs` count members
  `/hip/` and `/valley/` instead of warnings; the "member lies in one layer" and intersection checks do not apply to these
  beams, because they lie between two layers.

### 14.2. `Frame` warnings — notes, not errors

- `frame`/`framing` still return `warnings`, but in the window after **Frame** it is a note:
  `Status { text, error: false }`, with text like `… Warnings (N): <first warning>`.
- The meaning: the framing that could be laid out has already been created; the warning only says what did not fit
  the rule (no support, no room, etc.) and does not cancel the result.
- Changed in `crates/ui-egui/src/structure.rs`; the UI tests `framing.rs`, `framing_floors.rs`,
  `framing_roofs.rs` expect `!status.error` with a non-empty warning text.

### 14.3. Beams in plan — solid

- `Element::FramingMember` in plan:
  - if the cut plane intersects the beam — the section is drawn: light `PAPER` fill and a solid outline;
  - if not — the part visible from above is drawn with a **solid** outline;
  - members are never dashed.
- The only dashes in plan remain the `FramingSystem` outline: it shows the boundary of the system, not a beam.
- Code: `crates/core/src/render.rs`; the help topic `docs/areas/structure-and-mep.md` is updated.

### 14.4. Place Members: placing a member with two clicks

The **Place Members** dialog gained a **Place by 2 Clicks** button — manual creation no longer requires
entering six coordinates.

Flow:

1. Open **Structure > Framing > Place Members** (system/host are taken from the selection).
2. Press **Place by 2 Clicks** — the table closes and the **Place Framing Member** tool is enabled
   (`Tool::Member(MemberPlacement)`).
3. The first click — the start, the second — the end; the member is created at once.
4. The tool stays enabled: the next click finishes the previous beam and starts a new one (a chain).
   Esc first resets the start, a second Esc exits the tool.
5. While moving, a dashed rubber-band line from the start to the cursor and the length are shown.

Options Bar of the tool:

- `Role` — a drop-down list of all `Role::ALL`;
- `Width`, `Depth`, `Plies` — the section;
- `Elevation` — the absolute elevation of the member axis.

Initial values:

- from the first filled row of the table (role/width/depth/plies/material/elevation);
- if the rows are empty: the role by host — `stud` (wall), `joist` (floor), `rafter` (roof), otherwise `joist`;
  section 38×235; `Elevation` — the elevation of the current plan level.

Housekeeping:

- the key — the next free `manual/<n>` in the system's area (or the host's manual group); it does not conflict
  with `auto/…`;
- each member is created by one `framing_members` call — one Undo step per beam;
- status after creation: `Framing member manual/<n> placed.`;
- if the tool is enabled outside plan (3D, section, sheet), the plan of the first level opens;
- Properties with the tool active shows the plan, not a non-existent type;
- the context tab title is **Place Framing Member**, the status bar hints are about start/end
  and Esc.

Code: `crates/ui-egui/src/framing_ui.rs` (`MemberPlacement`, `start_member_placement`, `member_options`,
`place_member`, `next_member_key`), `lib.rs` (`Tool::Member`), `canvas.rs` (clicks and preview),
`structure.rs` (title/hints), `properties.rs` (Subject of the plan).

### 14.5. Recalculating `auto/…` members when the outline changes

Previously the outline changed but the beams stayed in their old places: `framing_system` rebuilt members only with
`generate: true`, and the grips and Finish Edit Boundary did not pass it.

Now:

- a shared helper `regenerate_auto` in `crates/core/src/commands.rs`;
- `framing_system` recalculates with `generate: true` **or** when the request contains `envelope`/`outline`;
- `edit_boundary` for a Framing System also recalculates after writing the new `outline`;
- recalculation runs only if the system already has `auto/…` members (or `generate` forces it);
- `apply_auto_members` updates matching keys, creates new ones, deletes the extra ones; `manual/…` are left alone;
- the reply of `framing_system`/`edit_boundary` gains `generated: {created, updated, removed, warnings}`.

An important limitation from §5.1: for a system with a host (`kind = wall/joists/rafters`) the members are taken
from the host's computed framing, so changing the outline does not move them — they follow the host.
The grid over the outline is recalculated for a manual system; it is its outline that sets the position of the beams.

Code: `commands.rs` (`regenerate_auto`, `framing_system`, `edit_boundary`); the `edit_boundary` help topic and
`docs/areas/structure-and-mep.md` are updated.

### 14.6. Checks and delivery

- `cargo check --workspace` — passes.
- `cargo check --workspace --tests` — passes.
- Tests were not run locally (project rule); CI runs the tests.
- Documentation: `docs/areas/structure-and-mep.md`, the `edit_boundary` help topic, this section of the SPEC.
- Translations: new UI strings were added to `translations/ui/*.po` and `bimcraft-ui.pot`.
- Branch `feat/framing-member-primitives` (fork `dronov-dmitry`), PR #677 in `IPedrax/BIMCraft`, base `main`;
  CI run `46221332946`.
