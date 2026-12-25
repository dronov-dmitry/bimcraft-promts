# SPEC-037.1. Roof edge without slope: model, geometry and command

Status: **draft**, implementation required
Date: 2026-11-30
Base: `main` of the `https://github.com/IPedrax/BIMCraft` repository; a separate PR from a fork.
PR #489's branch is not used and is not required.
Split from: SPEC-037; the user interface is SPEC-037.2.
Project: BIMCraft 031 (Rust; `crates/core/src/model.rs` — `Roof` :2325, `roof_faces` :6811,
`roof_pieces` :7045; `crates/core/src/skeleton.rs`; `crates/core/src/commands.rs` — `roof`
:14508, `modify`; `crates/core/src/roof_slopes_tests.rs`).
Source: a roof needs an edge that **does not define a slope** — it stays level instead of a plane
rising from it. This is not possible today: `slopes[i] = 0` means "use the overall `slope`", and
`gables` makes the edge vertical (a gable), not level.
Related: SPEC-037.2 (the user interface on top of PR #489), SPEC-031 (roof areas and volumes),
SPEC-032 (schedules).
Task type: a new roof edge property; the `.bimc` format is extended additively.

> **In short.** Every roof edge gains a "does not define a slope" state. Such an edge is level:
> its height is constant, no slope plane rises from it, and the neighbouring slopes converge onto
> it. The state is stored in a new additive field `Roof.no_slope` and is set by the `roof`/`modify`
> commands. It is not `gables`: a gable stands vertically, while an edge without a slope is
> horizontal.
>
> **Scope.** This document does not change `SketchLine.defines_slope` or the UI from PR #489. All
> work on the interface (the checkbox, the triangles, the Modify default, floating dimensions) is
> in SPEC-037.2. The core must build and pass tests on a clean `main`, without #489.

## 0. General working rules

1. Language — Russian; code and strings — English; window strings — `msg!`/`t()`.
2. Tests — only on request; CI separately. `check`, `build`, `clippy` (without `--all-targets`),
   `fmt --check`, `i18n check` are allowed.
3. **Atomic commits.** One commit — one logically complete change; do not mix unrelated changes.
   Every commit builds and does not break existing behaviour.
4. Before committing — `git diff` and `git status`; do not pick up build artefacts, temporary files
   or other people's changes.
5. After pushing — wait for a green CI; on failure find the cause, fix it in a separate atomic
   commit and repeat until the run succeeds.
6. No new dependencies; no `unsafe` is added.

## 1. The problem

| Edge state | How to set it today | What it does |
|---|---|---|
| Normal | by default | defines a slope: the overall `slope` or its own `slopes[i]` |
| Gable | `gables: [i]` / the **Gable Edge** tool | stands vertically, the roof face is cut off |
| Without a slope (level) | — | **none**; `slopes[i] = 0` means "use the overall `slope`" |
| Flat roof | `slope: 0` | the whole roof without a slope, not a single edge |

Consequences:

- it is impossible to build a roof where one slope rises while the opposite edge stays level;
- it is impossible to remove the slope from an edge adjoining a wall or parapet while keeping it
  horizontal;
- `gables` is not a substitute: there the edge is vertical, not level.

The model must distinguish **three** independent edge states: normal (defines a slope), gable
(`gables`, vertical) and level (`no_slope`, horizontal).

## 2. Goals

1. A new additive field `Roof.no_slope: Vec<usize>`; empty — every edge defines a slope, as now.
2. An edge in `no_slope` is level: its height is constant, no slope plane is built from it.
3. Works for outline edges and courtyard edges; numbering as for `gables`.
4. The `roof {…, no_slope}` and `modify {id, no_slope}` commands: replace the list, one Undo step.
5. `no_slope` and `gables` do not overlap; `slopes[i]` at a level edge is zero or absent.
6. Old projects are read as they are; the new field has a `default`.
7. The 3D view, plans, sections, IFC and the SPEC-031 areas use the same geometry.
8. On incompatible geometry — a clear error with the edge number, with no silent substitution
   with zero.

## 3. Non-goals

- Do not change the behaviour of `gables` (gables).
- Do not change `slope: 0` (flat roof).
- Do not add a slope to an individual face outside the outline/courtyards.
- Do not change the roof's overhangs, thickness, layers or material.
- Do not build an automatic parapet or wall along the edge.
- **Do not build UI:** the checkbox, the context menu, the slope triangles, the Modify default and
  the floating edge dimensions — that is SPEC-037.2.
- Do not change `SketchLine.defines_slope` or the code of PR #489: the core must not depend on an
  unmerged branch.

## 4. Key decision

**A new field `Roof.no_slope: Vec<usize>` — the edges that do not define a slope.**

- The indices are the same as for `gables`: edge `i` runs from point `i` to the next one, and
  courtyard edges are numbered after the outline edges.
- Empty — every edge defines a slope, as now.
- An edge in `no_slope` is **level**: its height is constant; it does not create a slope plane.
- `gables` and `no_slope` do not overlap: one edge cannot be a gable and level at the same time.
- `slopes[i]` for an edge in `no_slope` is not set (0 or absent): a non-zero slope is an error.
- The field is additive; an old file without it is read as "every edge defines a slope".

The name in the interface ("Defines Slope" / "Задаёт уклон") and the controls are in SPEC-037.2.
The commands use the name `no_slope` (the list of edges without a slope) so as not to be confused
with `slopes` (the angles).

## 5. Stage A. Model and geometry

- `Roof`: add `#[serde(default, skip_serializing_if = "Vec::is_empty")] pub no_slope:
  Vec<usize>`.
- `Model::check`: edges within the edge count; `no_slope` and `gables` do not overlap;
  `slopes[i]` at an edge without a slope is 0/absent.
- `roof_faces`/`roof_pieces`/`roof_prisms`: `no_slope` edges are passed to the skeleton as a level
  constraint (constant height, no inclination); `gables` edges — as vertical ones; the rest — with
  their own slope.
- If the skeleton cannot converge (a level edge does not meet the neighbouring slopes) — an error
  with the edge number and what to change; do not panic and do not substitute with zero.
- The `overhang` of a level edge — the same as for a normal one.
- `roof_edge`/`roof_footprint`/`roof_outline`/`roof_join` take the new state into account.
- SPEC-031 areas: `Area`/`Plan Area`/`Openings Area`/`Volume` are computed from the resulting
  geometry, with no separate rules.

## 6. Stage B. Command

- `roof {..., no_slope?: [edge, …]}` — create a roof with level edges.
- `modify {id, no_slope: [edge, …]}` — replace the list; an empty list returns a slope to every
  edge.
- Adding an edge to `no_slope` removes it from `gables`; adding it to `gables` removes it from
  `no_slope` (by default — remove it from the other list).
- Errors: an index out of range, an edge in both `gables` and `no_slope`, a non-zero `slopes[i]`
  at an edge without a slope.
- The `roof`/`modify` reply shows `no_slope` and the resulting `slopes`/`gables`.
- One Undo step per list change; a repeated call with the same list does not clutter the history.

## 7. Compatibility

- Old projects: `no_slope` is absent → every edge defines a slope, the behaviour is as before.
- A new project with a level edge: old builds may not know the field. Per the project rule — bump
  `FORMAT` and add a `Model::migrate` step if such files must open in old versions; otherwise — a
  clear refusal.
- `.bimc` does not store computed geometry: only `no_slope`.
- The core does not read or write `SketchLine.defines_slope`: that is a draft UI flag from PR #489,
  it does not end up in the file.

## 8. Test plans

1. A normal roof without `no_slope`: the numbers and the shape are unchanged.
2. An edge in `no_slope`: its height is constant; no plane rises from it; the neighbouring slopes
   converge onto it.
3. The same roof with and without `no_slope`: toggling on/off restores the previous shape.
4. A courtyard edge in `no_slope`: the courtyard remains a hole, the edge is level.
5. `gables` + `no_slope` on the same edge — an error with the number.
6. `slopes[i] != 0` at a `no_slope` edge — an error.
7. An index out of range — an error with the edge count.
8. The 3D view, plan, section and IFC show the same roof; the SPEC-031 areas match.
9. Save/open: an old file without `no_slope`; a new one with `no_slope`.
10. Undo/redo of the toggle.

## 9. i18n and documentation

- There are no interface strings in this PR; the error texts are English, in the format of the
  other commands.
- `docs/areas/levels-walls-roofs.md` — the edge states: normal, gable, without a slope; a level
  edge in 3D, plan, section and IFC.
- `docs/areas/quantities.md` — the areas and volumes of a level edge are computed like any other.
- If the commands are documented separately in the repository — add `no_slope` to the description
  of `roof`/`modify`.

## 10. Acceptance criteria

- [ ] `Roof.no_slope` and the model checks.
- [ ] Geometry: a level edge does not define a slope, the rest converge.
- [ ] `roof`/`modify` with `no_slope`; the errors are clear.
- [ ] 3D/plan/section/IFC and the areas are consistent.
- [ ] Old projects are read; a new file is saved and opened.
- [ ] The tests of §8, i18n, documentation.

## 11. Risks and questions

| Risk | Answer |
|---|---|
| The skeleton does not converge with a level edge | an error with the edge number; do not substitute with zero |
| Confusion with `gables` | `gables` — vertical; `no_slope` — level |
| Confusion with `slope: 0` | `slope: 0` — the whole roof is flat; `no_slope` — a single edge |
| Old builds and the new field | `FORMAT`/`migrate` per the project rule |
| Overhang and layers | unchanged: the overhang is like that of a normal edge |
| The semantics of `defines_slope` from #489 | the core does not use it; the agreement is in SPEC-037.2 |

1. Should the field be called `no_slope` or `level`/`flat`?
2. Should a level edge automatically build a parapet/wall, or is that a separate task?
   Decision: a separate task; do not do it in this spec.

## 12. Definition of Done

- [ ] Model, checks and geometry.
- [ ] The `roof`/`modify` commands with `no_slope`.
- [ ] Compatibility and `FORMAT`/`migrate`, if needed.
- [ ] Tests, i18n, documentation.

## 13. Relation to SPEC-037.2

SPEC-037.2 (the interface on top of PR #489) expects from this PR:

- the `Roof.no_slope` field and its checks;
- the `modify {id, no_slope}` command (and `roof {no_slope}` on creation);
- clear errors for conflicts with `gables` and `slopes`;
- unchanged geometry for normal and gable edges.

Order: first this PR onto `main`, then the semantics agreement in #489 and the UI part of
SPEC-037.2.
