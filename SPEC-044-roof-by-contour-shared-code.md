# SPEC-044. Roof by contour: shared code with floor and Framing System

Status: **draft**, implementation required
Date: 2026-11-28
Project: BIMCraft 033.1 (Rust; `crates/ui-egui/src/sketch.rs` — `Of` :28, `start_sketch` :598,
`edit_boundary` :675, `boundary_selected` :725, `finish_sketch` :740, `mode_panel` :1384,
`sketch_starters` :1611; `crates/ui-egui/src/canvas.rs` — `Tool::Roof` :4065, Options Bar :6903;
`crates/ui-egui/src/framing_ui.rs` — `new_framing_system` :141; `crates/ui-egui/src/lib.rs` —
`framing_after_sketch` :1172, :2160, title :2358; `crates/core/src/commands.rs` — `floor`
:13180, `roof` :16371, `edit_boundary` :16693, `sketched` :16618; `crates/core/src/sketch.rs` —
`solve` :359, `solve_one` :567, `lines_of` :576)
Source: when creating a roof, the contour must be drawn and processed **by the same code** as the
floor and Framing System. Currently the roof has its own path in `finish_sketch` and its own entry
through a click on the plan; because of this, contour fixes (closure, arcs, holes, cancel, Undo) do
not automatically extend to all three components.
Related: SPEC-033.1 (Framing System, contour and `edit_boundary`), SPEC-037 (roof edges and slopes),
SPEC-014 (floor by wall face), SPEC-031 (roof areas), SPEC-035 (schedules).
Task type: refactoring of the shared contour creation code + change of the roof creation entry.
The `.bimc` format, `FORMAT`, slope geometry, IFC and exports do not change.

> **In short.** There must be one shared contour creation path for **floor, roof and Framing
> System**: empty sketch → drawing with lines/arcs/polylines → shared closure check → Finish →
> component-specific command. The roof keeps only its own parameters: slope, overhang, gable,
> courtyards. Clicking with the **Roof** tool must immediately open **Boundary Line** and contour
> drawing from scratch, not Properties and not silent roof creation from walls. Floor and Framing
> System must keep working as now, but through the same shared code.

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
7. The project file does not change: no new element fields appear, `FORMAT` is not bumped.
8. This is a personal spec, so the original is in Russian.

## 1. The problem

### 1.1. Current state

| Component | Entry | Completion code | Specifics |
|---|---|---|---|
| Floor | `Tool::Floor`, Draw → Boundary Line, `Of::Floor(level)` | `Of::Floor` branch in `finish_sketch` | holes, `structural`, `offset`, `slope`, `shape` |
| Roof | `Tool::Roof`: a click on the plan **immediately** calls `roof` without a contour; Draw → Boundary Line, `Of::Roof(level)` | `Of::Roof` branch in `finish_sketch` | `slope`, `overhang`, `gable`, `courtyards`, `slopes` by edges |
| Framing System | the **Framing System** button creates an empty element and calls `Of::Edit(id)`; Finish → `edit_boundary` | `Of::Edit` branch + `edit_boundary` | only one simple polygon, no holes; the temporary element is deleted on Cancel |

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
9. A change in the shared contour code automatically affects all three components.
10. Old projects and the `floor`, `roof`, `framing_system`, `edit_boundary` commands are read and
    work as before.

## 3. Non-goals

- Do not change the computation of slopes, valleys, gables, overhangs and the roof skeleton.
- Do not change the `Roof`, `Floor`, `FramingSystem` model and their fields.
- Do not change `roof {level}` without a contour as a server/script capability: the command remains.
- Do not change floor by wall face (`floor {outline}`) and its behavior.
- Do not change editing the contour of an existing floor/roof via `Of::Edit` in this task, except
  where needed for the shared code.
- Do not add new roof types, dormers, parapets or automatic walls along the edge.
- Do not change IFC, GLB, schedules and areas.

## 4. Key decision

**Introduce a shared `ContourTarget` and a shared contour module.**

```text
ContourTarget
  Floor { level, structural }
  Roof  { level, slope, overhang, gable }
  FramingSystem { id? }        // no id at creation
```

Shared path:

```text
begin_contour(target)
  -> start_sketch(Of::Contour(draft), lines)
  -> drawing with the same tools
  -> finish_sketch
       -> contour_check(lines)          // one shared parse
       -> target.finish(lines)          // only the command and its parameters
  -> Cancel
       -> contour_cancel(draft)         // delete nothing: the element does not exist yet
```

`Of::Floor` and `Of::Roof` for **creation** are replaced by `Of::Contour(ContourDraft)`. The
`Of::Floor`/`Of::Roof` branches in `finish_sketch` are removed; only edit branches (`Of::Edit`) and
specialized ones (`Of::RoofProfile`, `Of::Ramp`, `Of::Form`) remain.

### 4.1. Where the shared code lives

- `crates/ui-egui/src/contour.rs` — new module:
  - `ContourTarget`;
  - `ContourDraft { target, existing: Vec<SketchLine> }`;
  - `begin_contour(...)`, `finish_contour(...)`, `cancel_contour(...)`;
  - `title()`, `command()`/`params()` for each target;
  - shared check `contour_check` (one call to `sketch::solve_one`).
- `crates/ui-egui/src/sketch.rs`:
  - `Of::Contour(ContourDraft)`;
  - `start_sketch` unchanged;
  - `finish_sketch` calls `finish_contour`, not separate floor/roof branches;
  - `mode_panel`, `Cancel Edit Mode`, `Finish Edit Mode` — one for all.
- `crates/core/src/commands.rs`:
  - `sketched(...)` remains the only parsing of `sketch`/`boundary`/`openings`;
  - `floor`, `roof`, `edit_boundary` (Framing System) use it;
  - `roof` receives `sketch` the same way as now; there are no separate decisions in the UI.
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
- courtyards/holes are validated by the shared contour check; for Framing System holes are
  forbidden, for floor — allowed, for roof — as `courtyards`;
- `roof_eaves`, `slopes_of_edges`, `unslope` do not change.

### 4.5. Floor and Framing System specifics

- Floor: `floor {level, structural, sketch}`; holes — as now; `floor {outline}` is not touched.
- Framing System: only an outer simple polygon, no holes; `outline` is saved into the element.
- Finish/Cancel/Undo behavior is the same for all three.

## 5. Commands and parameters

There are no new commands. Existing commands do not change their parameter format:

```text
floor   {level, structural?, sketch | boundary | outline, openings?, ...}
roof    {level, sketch | boundary, slope?, overhang?, gable?, courtyards?, ...}
framing_system {id? | name?, kind, host?, at?, envelope?, outline?, rule?, generate?}
edit_boundary  {id, sketch}
```

- `roof` without a contour and without `boundary` continues to build from walls for CLI/MCP.
- The UI creates a roof only via `sketch`.
- `framing_system` on creation receives `outline` from the shared contour.
- `edit_boundary` for Framing System remains for editing.

## 6. Tests (describe; run only on request)

1. **Roof from scratch.** Roof click → immediately **Boundary Line** and an empty sketch, Properties
   does not open and is not focused → rectangle → Finish → exactly one `Roof`, the contour matches,
   one Undo removes it.
2. **Roof Cancel.** Open the sketch, draw lines, Cancel → no new roof in the model, selection and
   model as before.
3. **Roof with parameters.** `slope`, `overhang`, `gable` from the Options Bar end up in `roof`;
   changing `slope` during the sketch is applied on Finish.
4. **Roof courtyards.** A contour with an inner ring: the roof receives `courtyards`; for Framing
   System the same ring gives the rejection "one simple polygon".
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

- No new fields in `Floor`, `Roof`, `FramingSystem`.
- `FORMAT` does not change.
- `.bimc` of older versions is read as is.
- Commands and their parameters are not renamed.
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

## 9. Change map

| File | What changes |
|---|---|
| `crates/ui-egui/src/contour.rs` | new module: `ContourTarget`, `ContourDraft`, begin/finish/cancel, shared `contour_check` |
| `crates/ui-egui/src/sketch.rs` | `Of::Contour`; `finish_sketch` → `finish_contour`; removal of `Of::Floor`/`Of::Roof` creation branches; `sketch_starters` |
| `crates/ui-egui/src/canvas.rs` | `Tool::Roof` click → `begin_contour(Roof)`; slope/overhang/gable parameters |
| `crates/ui-egui/src/lib.rs` | Roof entry immediately enables Boundary Line/sketch; Properties does not open and does not get focus |
| `crates/ui-egui/src/framing_ui.rs` | `new_framing_system` → `begin_contour(FramingSystem { id: None })`; removal of `framing_after_sketch` |
| `crates/core/src/commands.rs` | `sketched` as the single parse; `floor`, `roof`, `edit_boundary` without contour duplication |
| `crates/core/src/sketch.rs` | no API change; `solve`/`solve_one`/`lines_of` are reused |
| `crates/ui-egui/src/tests/contour.rs` | new tests: roof from scratch, Cancel, courtyards, floor, Framing System, shared code |
| `docs/areas/levels-walls-roofs.md` | roof entry and shared contour |
| `docs/areas/structure-and-mep.md` | Framing System creation via the shared contour |

## 10. Risks

| Risk | How we mitigate it |
|---|---|
| The roof will lose `roof_footprint` from the UI | the command remains; a separate "Roof by Walls" is the next task |
| The floor will change hole behavior | the shared contour returns a `Region`; the floor keeps using `openings` |
| Framing System will start accepting holes | the `FramingSystem` target checks `holes.is_empty()` |
| Double line computation | one `contour_check` in the UI; the command still validates atomically |
| Old tests expect `Of::Floor`/`Of::Roof` | migrate the tests to `Of::Contour`; external behavior does not change |
