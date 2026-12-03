# SPEC-044. Shared contour: floor, ceiling, roof, shaft, Framing System and Revision Cloud

Status: **implemented** (2026-12-03). The initial part — 2026-11-28; extensions made after the first
implementation are collected in section 11.
Date: 2026-11-28, extended 2026-12-03.
Project: BIMCraft (Rust). Shared code: `crates/ui-egui/src/contour.rs` — `ContourTarget`,
`ContourDraft`, `begin_contour`, `finish_contour`, `finish_edit_regions`, `contour_check`;
`crates/ui-egui/src/sketch.rs` — `Of::Contour`, `finish_sketch`, `cancel_sketch`, Options Bar;
`crates/ui-egui/src/canvas.rs`, `lib.rs`, `workplane.rs`, `draw.rs` — tool entries;
`crates/core/src/commands.rs` — `floor`, `ceiling`, `roof`, `shaft`, `framing_system`,
`edit_boundary`, `transform`; `crates/core/src/model.rs` — `Shaft.openings`,
`FramingSystem.holes`, `FORMAT`; `crates/core/src/render.rs` — Shaft contours and crossings.
Source: when creating an element by a closed contour, the contour must be drawn and processed
**by one code** for all such elements: empty sketch → lines/arcs/polylines → shared closure check →
Finish → element-specific command. Initially this concerned the roof, floor and Framing System; later
it was extended to ceilings, shafts and Revision Cloud (section 11).
Related: SPEC-033.1 (Framing System, contour and `edit_boundary`), SPEC-037 (roof edges and slopes),
SPEC-014 (floor by wall face), SPEC-031 (roof areas), SPEC-035 (schedules).
Task type: refactoring of the shared contour creation code + change of the element creation entry.
`.bimc` format: `FORMAT` 23 added `FramingSystem.holes`, `FORMAT` 24 added `Shaft.openings`; old files
are read, they have no new fields.

> **In short.** There must be one shared contour creation path for all elements that are built from a
> closed contour: **floor, ceiling, roof, shaft, Framing System and Revision Cloud**. Empty sketch →
> drawing with lines/arcs/polylines → shared closure check → Finish → element-specific command. The
> element keeps only its own parameters: for the roof — slope, overhang, gable, courtyards; for the
> ceiling — Height Offset; for the shaft — Top Constraint/Height; for Revision Cloud — Arc
> Length/Revision. The tool immediately opens **Boundary Line**, not Properties and not silent
> creation from walls/room. Region and FilledRegion stay as they were: they are already drawn with a
> sketch and are not split into islands.

## 0. General working rules

1. Language — Russian; code, comments and strings — English; window strings — `msg!`/`t()`/`tf()`.
2. Tests — only on request; CI separately. `check`, `build`, `clippy` (without `--all-targets`),
   `fmt --check`, `i18n check` are allowed.
3. **Atomic commits.** One commit — one logically complete change: (a) shared `ContourTarget` and
   floor migration; (b) roof migration; (c) Framing System migration; (d) Roof entry; (e) tests;
   (f) documentation. Do not mix unrelated changes.
4. Before committing — `git diff` and `git status`; do not capture build artifacts, temporary files
   or other people's changes.
5. After pushing — wait for green CI; on failure find the cause, fix it with a separate atomic
   commit and repeat until a successful run.
6. No new dependencies; no `unsafe` is added.
7. New element fields are allowed only for contour extension (`FramingSystem.holes`,
   `Shaft.openings`); `FORMAT` 23/24. Slope geometry, IFC and exports do not change.
8. This is a personal spec, so the original is in Russian.

## 1. The problem

### 1.1. What it was before the task (2026-11-28)

| Component | Entry | Completion code | Specifics |
|---|---|---|---|
| Floor | `Tool::Floor`, Draw → Boundary Line, `Of::Floor(level)` | `Of::Floor` branch in `finish_sketch` | holes, `structural`, `offset`, `slope`, `shape` |
| Roof | `Tool::Roof`: a click on the plan **immediately** calls `roof` without a contour; Draw → Boundary Line, `Of::Roof(level)` | `Of::Roof` branch in `finish_sketch` | `slope`, `overhang`, `gable`, `courtyards`, `slopes` by edges |
| Framing System | the **Framing System** button creates an empty element and calls `Of::Edit(id)`; Finish → `edit_boundary` | `Of::Edit` branch + `edit_boundary` | only one simple polygon, no holes; the temporary element is deleted on Cancel (extended in section 11) |

### 1.2. What breaks because of this

- `finish_sketch` contains separate branches for floor, ceiling, roof, shaft and Framing System:
  the same closure check, line parsing and command launch are repeated.
- `edit_boundary` in the core also parses the contour separately for floor/ceiling/roof/shaft and
  separately for Framing System.
- A fix in the floor contour (arcs, holes, point order, cancel, hints) does not reach the roof and
  Framing System; conversely, a fix in Framing System does not reach the floor.
- Clicking **Roof** creates a roof from walls (`roof_footprint`), although the user expects contour
  drawing, as with floor and Framing System.
- When creating a roof, the **Properties** panel currently opens instead of the **Boundary Line**
  mode. The user expects to go straight into contour drawing, as when creating a floor and Framing
  System.
- Framing System creation goes through a temporary element and deletion on Cancel, whereas floor and
  roof are created only on Finish. Cancel behavior differs.

## 2. Goals

1. One shared contour creation code for **floor, roof and Framing System**.
2. One shared sketch validation and completion code: closure, lines, arcs, holes, errors, hints,
   Undo.
3. When creating a roof, start with an **empty** contour; nothing is created before Finish.
4. The **Roof** click and the **Boundary Line** button lead to the same roof creation sketch.
5. Entering roof creation immediately opens **Boundary Line** and the sketch; **Properties** does not
   open by itself and does not steal focus.
6. Floor and Framing System keep their current behavior but go through the shared path.
7. Component specifics stay in one place:
   - floor: `level`, `structural`, `offset`, `slope`, `shape`;
   - roof: `level`, `slope`, `overhang`, `gable`, `courtyards`, `slopes`;
   - Framing System: `kind`, `outline`, `host`, `rule`.
8. Cancel does not change the model; Finish — one Undo step.
9. A change in the shared contour code automatically affects all contour elements.
10. Old projects and the `floor`, `roof`, `framing_system`, `edit_boundary` commands are read and
    work as before.
11. The same for **ceiling, shaft and Revision Cloud** (section 11).
12. Holes and islands: the outer element keeps holes, an island becomes another element of the same
    kind.
13. Framing System stores holes and does not place members in them; Shaft stores openings and does
    not cut material inside them.
14. Finish for Revision Cloud creates a cloud for each separate contour or open line/chain.
15. Move/rotate/mirror/scale of a manual Framing System moves the contour, holes, box and members.

## 3. Non-goals

- Do not change the computation of slopes, valleys, gables, overhangs and the roof skeleton.
- Do not change the `Roof` and `Floor` model; `FramingSystem` and `Shaft` only got hole fields
  (`holes`/`openings`, section 11).
- Do not change `roof {level}` without a contour as a server/script capability: the command remains.
- Do not change floor by wall face (`floor {outline}`) and its behavior.
- In the first part, do not change editing the contour of an existing floor/roof via `Of::Edit`; the
  extension (section 11.6) adds islands for Edit Boundary too.
- Do not add new roof types, dormers, parapets or automatic walls along the edge.
- Do not change IFC, GLB, schedules and areas; Shaft/Framing System holes are accounted for in them
  naturally, without a separate format.

## 4. Key decision

**Introduce a shared `ContourTarget` and a shared contour module.**

```text
ContourTarget
  Floor { level }
  Ceiling { level }
  Shaft { level }
  Roof { level }
  FramingSystem { id? }        // no id at creation
  RevisionCloud { view }
```

Parameters that change while drawing (Roof slope/overhang/gable, Ceiling height, Shaft top/height,
Cloud arc/revision) are not stored in the target: `finish_contour` reads them from the Options Bar on
Finish.

Shared path:

```text
begin_contour(target)
  -> start_sketch(Of::Contour(draft), lines)
  -> drawing with the same tools
  -> finish_sketch
       -> contour_check(lines)          // one shared parse (solve/solve_one per target)
       -> finish_contour                // only the command and its parameters
  -> Cancel
       -> cancel_sketch                 // delete nothing: the element does not exist yet
```

`Of::Floor`, `Of::Roof`, `Of::Ceiling` and `Of::Shaft` for **creation** are replaced by
`Of::Contour(ContourDraft)`. The `Of::Floor`/`Of::Roof`/`Of::Ceiling`/`Of::Shaft` branches in
`finish_sketch` are removed; only edit branches (`Of::Edit`) and specialized ones (`Of::Region`,
`Of::RoofProfile`, `Of::Ramp`, `Of::Form`) remain.

### 4.1. Where the shared code lives

- `crates/ui-egui/src/contour.rs` — new module:
  - `ContourTarget` (Floor, Ceiling, Shaft, Roof, FramingSystem, RevisionCloud);
  - `ContourDraft { target }` — the lines live in the `Sketch` itself, as with any sketch;
  - `begin_contour(...)`, `finish_contour(...)`, `finish_edit_regions(...)`;
  - `contour_check` — shared parse: `solve` for Floor/Ceiling/Shaft/Roof/FramingSystem (islands),
    `solve_one` for Shaft when it was a single contour; Revision Cloud is parsed into components;
  - `finish_revision_clouds` — clouds by connected components.
- `crates/ui-egui/src/sketch.rs`:
  - `Of::Contour(ContourDraft)`;
  - `finish_sketch` calls `finish_contour`, not separate creation branches;
  - `cancel_sketch` clears Revision Cloud state and selects the editable element;
  - `mode_panel`, `Cancel Edit Mode`, `Finish Edit Mode` — one for all.
- `crates/core/src/commands.rs`:
  - `sketched(...)` remains the only parsing of `sketch`/`boundary`/`openings`;
  - `floor`, `ceiling`, `roof`, `shaft`, `framing_system`, `edit_boundary` use it;
  - `roof` receives `sketch` the same way as before; there are no separate decisions in the UI.
- `crates/core/src/sketch.rs`:
  - `solve`, `solve_one`, `lines_of` are not duplicated.

### 4.2. Creating Framing System without a temporary element

Currently `new_framing_system` creates an element, calls `edit_boundary` and deletes it on Cancel.
Required:

- `ContourTarget::FramingSystem { id: None }` on Finish sends
  `framing_system {kind: "manual", outline: [...]}`;
- when editing, `id: Some(id)` — `edit_boundary {id, sketch}`;
- after creating a Framing System, as now, the system is selected and its Framing System Type
  (`Edit Type`) opens so that a Framing Rule can be chosen;
- `framing_after_sketch` and deletion of the temporary element are no longer needed;
- Cancel during creation does not touch the model.

### 4.3. Roof creation entry

- Clicking **Roof** on the plan no longer calls `roof` without a contour and does not build
  `roof_footprint`.
- It calls `begin_contour(ContourTarget::Roof { ... })` — an empty sketch.
- On entry, **Boundary Line** mode is enabled immediately: drawing tools, the roof Options Bar and
  the hint "draw a contour" are visible, and **Properties** does not open by itself and does not
  take focus. If Properties was open before, it stays as it was but does not become active.
- The **Boundary Line** button in Draw does the same.
- `roof {level}` without `boundary`/`sketch` remains a command for scripts: it still builds a roof
  from walls, but the UI no longer uses it.
- The `slope`, `overhang`, `gable` parameters are taken from the Options Bar at Finish time (not at
  sketch open time), so they can be changed while drawing.
- If a separate "Roof by Walls" button is needed — that is a separate task, not in this spec.

### 4.4. Roof specifics

After the shared contour, the roof applies only its own:

```json
roof {
  "level": "...",
  "sketch": [...],
  "slope": 30,
  "overhang": 500,
  "gable": false
}
```

- `slopes` by edges and `courtyards` remain in the `roof` command;
- courtyards/holes are validated by the shared contour check; for floor, ceiling, shaft and Framing
  System they are allowed (Shaft — `openings`, Framing System — `holes`), for roof — as `courtyards`;
- `roof_eaves`, `slopes_of_edges`, `unslope` do not change.

### 4.5. Floor, ceiling, shaft and Framing System specifics

- Floor: `floor {level, structural, sketch}`; holes — as now; `floor {outline}` is not touched.
- Ceiling: `ceiling {level, offset, sketch | boundary, openings}`; Height Offset from the Options
  Bar.
- Shaft: `shaft {level, sketch | boundary, openings, top_level | height, base_offset}`; holes cut
  only the ring.
- Framing System: outer polygon and `holes`; `outline` and holes are saved into the element.
- Finish/Cancel/Undo behavior is the same for all.

## 5. Commands and parameters

There are no new commands. Existing commands are not renamed; only optional hole parameters were
added:

```text
floor          {level, structural?, sketch | boundary | outline, openings?, ...}
ceiling        {level, offset?, sketch | boundary, openings?, type?, ...}
roof           {level, sketch | boundary, slope?, overhang?, gable?, courtyards?, ...}
shaft          {level, sketch | boundary, openings?, top_level?, height?, base_offset?}
framing_system {id? | name?, kind, host?, at?, envelope?, outline?, holes?, rule?, generate?}
edit_boundary  {id, sketch}
detail_line    {view, ...curve..., cloud, revision}
```

- `roof` without a contour and without `boundary` continues to build from walls for CLI/MCP.
- The UI creates a roof only via `sketch`.
- `framing_system` on creation receives `outline` and `holes` from the shared contour.
- `shaft` created from the UI receives `sketch`; a script can pass `boundary` and `openings`.
- `edit_boundary` accepts holes in `sketch` for Shaft and Framing System.
- `detail_line` with `cloud`/`revision` — the UI path for Revision Cloud.
- `edit_boundary` for Framing System remains for editing.

## 6. Tests (describe; run only on request)

1. **Roof from scratch.** Roof click → immediately **Boundary Line** and an empty sketch, Properties
   does not open and is not focused → rectangle → Finish → exactly one `Roof`, the contour matches,
   one Undo removes it.
2. **Roof Cancel.** Open the sketch, draw lines, Cancel → no new roof in the model, selection and
   model as before.
3. **Roof with parameters.** `slope`, `overhang`, `gable` from the Options Bar end up in `roof`;
   changing `slope` during the sketch is applied on Finish.
4. **Roof courtyards.** A contour with an inner ring: the roof receives `courtyards`; Framing System
   keeps the same ring as `holes`, and an island inside as a separate system (section 11.4).
5. **Floor unchanged.** Holes, `structural`, slope and floor Edit Boundary work as before the
   refactoring.
6. **Framing System without a temporary element.** Creation: before Finish there is no Framing
   System in the model; Cancel deletes nothing; Finish creates exactly one element with `outline`.
7. **One shared code.** The test calls the shared `ContourTarget` for three targets and checks that
   closure/errors/arcs are handled identically; there are no more `Of::Floor`/`Of::Roof` branches in
   `finish_sketch`.
8. **Compatibility.** An old project with floor, roof and Framing System opens; `floor`, `roof`,
   `framing_system`, `edit_boundary` from a script produce the previous result.

## 7. Compatibility and format

- `Floor` and `Roof` have no new fields.
- `FramingSystem.holes: Vec<Vec<P2>>` — `FORMAT` 23.
- `Shaft.openings: Vec<Vec<P2>>` — `FORMAT` 24.
- Old `.bimc` files are read as is: old Framing Systems have no holes, old Shafts have no holes
  (empty).
- A file of the new format is not read by an old build — that is expected; `FORMAT` was bumped only
  because of the new fields.
- Commands and their parameters are not renamed. `shaft` and `framing_system` got optional
  `openings`/`holes`; `edit_boundary` accepts these holes in `sketch`.
- `roof_footprint` and `roof {level}` remain for scripts; only the UI entry changes.

## 8. Definition of done

- [ ] `Of::Floor` and `Of::Roof` are no longer used for creation; creation goes through
      `Of::Contour(ContourDraft)`.
- [ ] There are no separate floor and roof completion branches in `finish_sketch`; there is one
      `finish_contour`.
- [ ] Floor, roof and Framing System use one closure check and one line parse.
- [ ] Roof click opens an empty sketch instead of creating a roof from walls.
- [ ] When creating a roof, **Boundary Line** opens immediately, not **Properties**; Properties does
      not get focus and does not cover the sketch.
- [ ] Cancel during creation does not change the model; Finish — one Undo step.
- [ ] Framing System is created without a temporary element; `framing_after_sketch` is removed.
- [ ] The roof keeps `slope`, `overhang`, `gable`, `courtyards`, `slopes`.
- [ ] The floor keeps holes, `structural`, `offset`, `slope`, `shape`.
- [ ] `floor`, `roof`, `framing_system`, `edit_boundary` from scripts work as before.
- [ ] `cargo check --workspace` and `cargo fmt --check` pass; tests — on a separate request.

### 8.1. Extension criteria (section 11)

- [x] Ceiling and Shaft immediately open Boundary Line; Properties does not intercept creation.
- [x] Ceiling has Height Offset in the Options Bar; Shaft has Top Constraint/Height.
- [x] Ceiling and Shaft accept holes and islands; an island yields a separate element.
- [x] Framing System stores holes, does not place members in them and draws the inner contour.
- [x] Revision Cloud opens the sketch; Finish creates a cloud for each separate contour or open
      line/chain.
- [x] Edit Boundary with several regions keeps the largest one as the editable element and creates
      the rest as new elements of the same kind, in one Undo.
- [x] Move/rotate/mirror/scale of a manual Framing System moves the contour, holes, box and members.
- [x] In plan, both cross diagonals of a Shaft are visible, including a nested Shaft.
- [x] `FORMAT` 23/24 reads old files; the `shaft`, `framing_system`, `edit_boundary` commands work
      with holes.

## 9. Change map

| File | What changes |
|---|---|
| `crates/ui-egui/src/contour.rs` | new module: `ContourTarget` (Floor, Ceiling, Shaft, Roof, FramingSystem, RevisionCloud), `ContourDraft`, begin/finish/cancel, `finish_edit_regions`, shared `contour_check`, Revision Cloud components |
| `crates/ui-egui/src/sketch.rs` | `Of::Contour`; `finish_sketch` → `finish_contour`; old `Of::Ceiling`/`Of::Shaft` removed; target Options Bar; Edit Boundary islands |
| `crates/ui-egui/src/canvas.rs` | Floor/Ceiling/Shaft/Roof clicks → `begin_contour`; old creation by room/two corners removed |
| `crates/ui-egui/src/lib.rs` | entry of all contour tools immediately enables Boundary Line/sketch; Properties does not intercept |
| `crates/ui-egui/src/workplane.rs` | Floor/Ceiling/Roof/Shaft in 3D start the same `ContourTarget` on the work plane |
| `crates/ui-egui/src/draw.rs` | Revision Cloud opens the sketch; Arc Length/Revision in the Options Bar |
| `crates/ui-egui/src/framing_ui.rs` | `new_framing_system` → `begin_contour(FramingSystem { id: None })`; removal of `framing_after_sketch` |
| `crates/core/src/commands.rs` | `sketched` as the single parse; `floor`, `ceiling`, `roof`, `shaft`, `framing_system`, `edit_boundary` without contour duplication; `shaft.openings`, `FramingSystem.holes`; `transform` for FramingSystem |
| `crates/core/src/model.rs` | `FramingSystem.holes` (FORMAT 23), `Shaft.openings` (FORMAT 24), validation, `less_shafts` by ring |
| `crates/core/src/render.rs` | inner contours of Shaft/Framing System; both cross diagonals of Shaft |
| `crates/ui-egui/src/tests/contour.rs` | roof/ceiling/shaft/Framing System with islands, Cancel, holes, move Shaft/Framing System |
| `crates/ui-egui/src/tests/draw.rs` | Revision Cloud by separate contours and an open line |
| `docs/areas/levels-walls-roofs.md` | roof/ceiling/shaft entry and shared contour |
| `docs/areas/structure-and-mep.md` | Framing System creation via the shared contour, holes |
| `docs/areas/views-and-graphics.md` | Revision Cloud via sketch and the component rule |

## 10. Risks

| Risk | How we mitigate it |
|---|---|
| The roof will lose `roof_footprint` from the UI | the command remains; a separate "Roof by Walls" is the next task |
| The floor will change hole behavior | the shared contour returns a `Region`; the floor keeps using `openings` |
| Framing System will start accepting holes | the `FramingSystem` target keeps `holes`; auto-members are cut by them and are not placed inside |
| Ceiling/shaft will change their entry | both go through `ContourTarget`; their commands and parameters do not change |
| Revision Cloud will lose the old click in sections | in plan — sketch; in sections/elevations the old path remains until the sketch is supported there |
| New fields will break old files | `FORMAT` 23/24; old files are read with empty holes/openings |
| An island will create an extra element during Edit Boundary | the largest region stays editable, the rest become new; all in one transaction |
| Double line computation | one `contour_check` in the UI; the command still validates atomically |
| Old tests expect `Of::Floor`/`Of::Roof`/`Of::Ceiling`/`Of::Shaft` | tests were migrated to `Of::Contour`; creation by the old variants was removed |

## 11. Extension: all elements with a closed contour (2026-12-03)

After the first implementation, the mechanism was extended from "floor/roof/Framing System" to all
elements created by a closed contour. The shared principle: the tool immediately opens **Boundary
Line** and an empty sketch; Finish makes the element from closed regions; Cancel does not change the
model; errors are shown on the lines; Finish is one Undo step.

### 11.1. Shared entry and `ContourTarget`

`ContourTarget` is now:

```text
Floor { level }
Ceiling { level }
Shaft { level }
Roof { level }
FramingSystem { id: Option<Id> }
RevisionCloud { view }
```

- `Of::Contour(ContourDraft)` remains the only creation path; `Of::Floor`, `Of::Roof`, `Of::Ceiling`
  and `Of::Shaft` for creation were removed.
- `set_tool` in plan/ceiling plan immediately calls `begin_contour` for Floor, Ceiling, Roof and
  Shaft; in 3D — on the work plane (`workplane.rs`). Revision Cloud opens the sketch from the Detail
  panel in plan.
- `finish_sketch` first calls `finish_contour`; there are no separate completion branches for these
  elements anymore.
- `cancel_sketch` does not delete temporary elements: there are none. For Revision Cloud,
  `drawing.cloud`/`drawing.insulation` are reset.
- The Options Bar belongs to the target and is read on Finish:
  - Ceiling — Height Offset;
  - Roof — Slope, Overhang, Gable;
  - Shaft — Top Constraint, Height;
  - Revision Cloud — Arc Length, Revision.
- Roof parameters are not stored in `ContourTarget` but read on Finish so that a change during
  drawing lands in the result.
- `Floor.structural` is read on Finish (not stored in the target) so that the **Floor: Structural**
  button keeps working: `set_tool` resets the flag before the contour starts, and `structural_floor`
  sets it after.
- Framing System is still created without a temporary element; Framing System Type is created/checked
  on Finish.

### 11.2. Ceiling

- The **Ceiling** tool opens **Modify | Create Ceiling Boundary**, not Properties, and does not create
  a ceiling by room with a click.
- Finish calls `ceiling {level, offset, sketch}` with Height Offset from the Options Bar.
- The ceiling accepts holes (`openings`) and nested islands: the outer ceiling keeps the holes, an
  island becomes another ceiling.
- Edit Boundary with several regions updates the main ceiling and creates islands as new ceilings; all
  in one Undo.
- `ceiling`, its parameters and format were not renamed.

### 11.3. Shaft

- The **Shaft** tool opens **Create Shaft Opening Sketch**, not two corner clicks.
- Finish calls `shaft` with Top Constraint/Height from the Options Bar; in 3D — with `base_offset` of
  the work plane.
- A field was added to `Shaft`:

```text
openings: Vec<Vec<P2>>    // holes in the shaft contour, like floor openings
```

- The shaft's inner contour is a hole: floors, ceilings and roofs are cut only along the ring between
  the outer and inner contours. Material remains inside the hole.
- An island inside the hole creates a separate Shaft; the outer Shaft stores one or more openings.
- `shaft` accepts `openings` and a `sketch` with holes; `edit_boundary` keeps the holes;
  `boundary_now` returns them for Edit Boundary; `Model::check` validates them like floor openings.
- `less_shafts` subtracts not the whole `boundary` but `shaft_cut_rings`: outer contour minus holes
  (`walls::minus`). Floors, ceilings, roofs, quantities and IFC account for this.
- In plan, both the outer and inner contours of the Shaft are drawn; the cross is drawn along both
  bbox diagonals. The diagonal is offset by `0.01 mm` from the corners so that `view3d::crossings`
  does not lose a pair of intersections when a corner is touched.
- `stair_opening` creates a Shaft with empty `openings`.

### 11.4. Framing System

- `FramingSystem` received a field:

```text
holes: Vec<Vec<P2>>    // contour holes; members are not placed in them
```

- `framing_system` accepts `holes`; `edit_boundary` keeps them and no longer rejects a hole;
  `framing_system` with `holes` regenerates auto-members.
- `auto_contour` returns the outer contour and holes; `auto_spans` subtracts hole intervals from the
  spans, so members do not get inside.
- In plan, the inner Framing System contour is drawn with a separate dashed line.
- An island inside a hole creates a separate Framing System.
- Move/rotate/mirror/scale (`transform`) moves the following for a Framing System:
  - `outline`, `holes`, `envelope`, `at`, `path`;
  - members, if the system is manual and has no host.
  A hosted system (joists/rafters) stays attached to its host; its host is not moved.
- `framing_after_sketch` does not come back; there is no temporary element.

### 11.5. Revision Cloud

- **Annotate → Detail → Revision Cloud** in plan opens the same sketch (Boundary Line), with Arc
  Length and Revision in the Options Bar.
- Finish (`finish_revision_clouds`) does not solve the sketch as one region but splits it into
  **connected components**:
  - each separate closed contour → a separate `detail_line` with `cloud`;
  - each line or chain not connected to others → a separate cloud (including an open one);
  - several connected lines of one contour/chain → one cloud;
  - nested contours → separate clouds, without "hole/island" semantics.
- All clouds are created in one `exec_batch`/`run_all` — one Undo; all created ones are selected.
- `drawing.cloud` is cleared on Finish and Cancel.
- In sections and elevations, where the sketch is not drawn, the old path remains: the cloud is
  placed by Detail Line clicks.
- Region and FilledRegion are untouched: they already had a sketch with several contours, and they
  are not split into islands (by direct requirement).

### 11.6. Edit Boundary and islands

For Floor, Ceiling, Roof, Shaft and Framing System:

1. `finish_edit_regions` solves all lines via `sketch::solve`.
2. If there is one region — a normal `edit_boundary`.
3. If there are several regions:
   - regions are sorted by area;
   - the largest remains the edited element (`edit_boundary` with its lines);
   - each other region becomes a new element of the same kind;
   - everything goes in one transaction (`exec_batch`) — one Undo;
   - Cancel changes nothing.
4. For Framing System, holes are passed to `edit_boundary`, and islands become new systems.
5. For Shaft, holes are passed to `edit_boundary`, and islands become new Shafts.

### 11.7. Commands and format

There are no new command ids. The parameters of existing commands were extended:

```text
floor          {level, structural?, sketch | boundary | outline, openings?, ...}          // as before
ceiling        {level, offset?, sketch | boundary, openings?, type?, ...}                  // as before
roof           {level, sketch | boundary, slope?, overhang?, gable?, courtyards?, ...}     // as before
shaft          {level, sketch | boundary, openings?, top_level?, height?, base_offset?}
framing_system {id? | name?, kind, host?, at?, envelope?, outline?, holes?, type?, rule?, generate?, members?}
edit_boundary  {id, sketch}                                                               // sketch may contain holes
detail_line    {view, ...curve..., cloud, revision}                                       // Revision Cloud from the UI
```

- `shaft` without `openings` works as before.
- `framing_system` without `holes` works as before; `holes` can be given together with `outline`.
- `edit_boundary` accepts holes for Shaft and Framing System.
- `roof {level}` without a contour and `roof_footprint` remain for CLI/MCP; the UI no longer uses
  them.
- `FORMAT` 23 — `FramingSystem.holes`; `FORMAT` 24 — `Shaft.openings`. Old files are read, they have
  no new fields. A file of format 24 is not read by an old build — expected.
- IFC, slope geometry, schedules and exports did not change; the only change is that Shaft/Framing
  System can now not cut/not fill holes.

### 11.8. Tests and checks

Added/updated:

- `crates/ui-egui/src/tests/contour.rs`: roof from scratch, Cancel, courtyards, floor, Framing System
  without a temporary element, floor/roof/ceiling/shaft/Framing System islands, holes, move Shaft and
  Framing System.
- `crates/ui-egui/src/tests/draw.rs`: Revision Cloud via sketch; two contours + an open line → three
  clouds.
- `crates/ui-egui/src/tests.rs`: Ceiling and Shaft via the contour; a Shaft with a hole and an island
  reduces the floor area only by the cut-out part.
- `crates/ui-egui/src/tests/framing_members.rs`: Framing System is created on Finish, not
  immediately.

Checks that were run: `cargo check --workspace`, `cargo fmt --check`,
`cargo clippy -p bimcraft-core -p bimcraft-ui-egui -- -D warnings`. Tests — CI.

### 11.9. What was deliberately not changed

- **Region and FilledRegion** — work as before; islands inside them are not split.
- **Mass** — remains a separate tool with footprint drawing by clicks; it was not moved to the shared
  sketch.
- **Hosted Framing System** (joists/rafters) — only its path/contour moves; the host and its
  automatic members stay in place.
- **Revision Cloud in sections/elevations** — the old path by clicks, until the sketch is supported
  there.
- **Slopes, valleys, gables, overhangs, roof skeleton** — not changed.
- **IFC and exports** — not changed, except for the natural accounting of Shaft/Framing System holes.
