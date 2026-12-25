# SPEC-006. Rotation centre snapping to geometry and annotations (AutoCAD OSNAP style)

Status: **implemented; merged in PR [#209](https://github.com/IPedrax/BIMCraft/pull/209) on 2026-11-04** (sections 2.5–2.7 describe the state before the implementation and are kept as historical diagnostics)
Date: 2026-11-03
Updated: 2026-12-06, checked against `main` @ `f902289`
Project: BIMCraft — Rust, `crates/core`, `crates/ui-egui` (repository `IPedrax/BIMCraft`)
Related specs: `ТЗ-001-камера-видовая-3d.md`, `ТЗ-002-свойства-символа-камеры.md`
Task type: object snapping for the rotation centre and, as a consequence, for every point placed by tools; a separate rule for the camera mark.

Source: PR [#209](https://github.com/IPedrax/BIMCraft/pull/209) "Snapping: annotation anchors, camera eye/target, and a live Rotate centre", merge commit `28a6471`.

Implemented in the current code: `Kind::Anchor`, `Snaps.annotation` and annotation anchors in `crates/core/src/snap.rs`; the camera's Eye/Target and the eye-level check in the same file; `render::camera_at` in `crates/core/src/render.rs`; the anchor marker and the live Rotate preview in `crates/ui-egui/src/canvas.rs`; the Annotation Anchor checkbox in `crates/ui-egui/src/properties.rs`; `BimApp::middle()` with the camera in `crates/ui-egui/src/lib.rs`; core and desktop tests; translations through `cargo i18n update` and documentation in `README.md` / `docs/areas/`.

> This document is the English translation of `ТЗ-006-точка-поворота-за-якорь.md`; keep both files in sync when either changes.

---

## 1. Context and the problem

In BIMCraft the rotation centre is placed with the **Rotate** tool's **Place Centre** button: the next click on the plan sets `Tool::Rotate { centre }`, about which the selection is then rotated (the `rotate` command, the `about` parameter).

Today that click already passes through the common snapping mechanism (`BimApp::snap_point` → `snap::snap`), so the rotation centre latches onto the model's **geometry**: ends, middles and centres of walls, grids, columns, components, floor outlines, stairs, ramps, imported CAD drawings, detail lines and regions, and so on.

However, **plan annotation elements** are not in that set. Dimensions, text notes, tags, spot elevations, section and elevation marks, detail groups and repeating details give the rotation centre no snap at all. The user expects AutoCAD's object snap (OSNAP) behaviour: the point should latch onto characteristic points of both geometry and annotation.

A separate case is the **camera** (the 3D view camera from ТЗ-001/ТЗ-002). In a plan it is drawn as an annotation symbol (`camera_mark`: body, lens, name, a dashed line to the target). The user requires: when snapping to a camera, the rotation centre must latch onto **two meaningful points**, not onto parts of the camera symbol:

- **Eye** — the camera's eye point (`ViewCamera.eye`, `x, y` in the plan);
- **Target** — the camera's target point (`ViewCamera.target`, `x, y` in the plan).

That is, "the camera as an object" must offer exactly two snap points, not the body corners, the lens centre, the name frame or an arbitrary point of the dashed line.

---

## 2. What the code already has (findings)

### 2.1. The Rotate tool

- `crates/ui-egui/src/lib.rs`, `enum Tool`: the variant `Rotate { centre: P2, start: Option<P2>, place: bool }`.
- `crates/ui-egui/src/lib.rs`, `rotate_options`: the **Place Centre** button sets `place = true`; the **Angle** field lets the user type an angle; the **Copy** checkbox.
- `crates/ui-egui/src/canvas.rs`, the click handler (`Tool::Rotate`):
  - with `place == true`, the centre is placed as `self.snap_point(m, level, v, at, &[], false)`;
  - the second and third clicks then set the angle's start and end (they do **not** go through `snap_point`; they use `v.mm(at)`).
- `crates/ui-egui/src/canvas.rs`, the `Tool::Rotate` preview: with `place == true` a crosshair is drawn **at the cursor position** (`cursor`), without calling `found`/`show_snap`, so the snap marker is not shown while the centre is being placed.
- `crates/ui-egui/src/canvas.rs`, `turn`: sends the `rotate { ids, about: centre, angle, copy }` command.
- `crates/core/src/commands.rs`, `fn rotate`: rotates about `about` by `angle` degrees; undoable.

### 2.2. The snapping mechanism

- `crates/core/src/snap.rs`:
  - `enum Kind` — snap kinds: `Endpoint`, `Midpoint`, `Intersection`, `Centre`, `Perpendicular`, `Quadrant`, `Tangent`, `Nearest`, `Point` (a cloud point), `Angle`, `Free`.
  - `struct Snaps` — snap switches (`endpoint`, `midpoint`, `intersection`, `centre`, `perpendicular`, `quadrant`, `tangent`, `nearest`, `cloud`), the angle step and alignment guides.
  - `struct Scene` — what a plan offers for snapping: `points`, `lines`, `walls`, `curves`, `chords`, `cloud`.
  - `Scene::of` — walks the model elements visible in the plan; today it adds geometry: walls, grids, columns/footings, beams and other runs, floors, ceilings, roofs, shafts, masses, stairs, ramps, railings, components, CAD imports, point clouds, and only **two kinds of annotation** — `DetailLine` and `FilledRegion` (both through `m.annotation_in`).
  - `solve` — picks the nearest point; on equal distances `rank` decides (Endpoint → Intersection → Midpoint → the rest), then the perpendicular, the angle guide, `Nearest`, the 10 mm grid.
  - `Kind::name` — the snap kind's label for the status bar; strings are localised through `ui_msg!`.
  - `Snaps::none`, `Snaps::only`, `Snaps::default` — switch sets, including those for the one-shot SE/SM/SI/SC/SP/SN/SO hotkeys.
- `crates/ui-egui/src/canvas.rs`:
  - `BimApp::snap` — builds `Reach { point: SNAP / v.scale, line: PICK / v.scale }` (`SNAP = 10.0` px) and calls `snap::snap` or `snap::in_sketch`;
  - `BimApp::snap_point` — additionally applies alignment guides;
  - `BimApp::found` — the same for the preview under the cursor, plus `show_snap`;
  - `show_snap` — draws the marker and the snap kind's label (a square for an end, a triangle for a middle, a cross for an intersection, a circle for a centre, and so on).
- `crates/ui-egui/src/properties.rs`, `snaps_window` — the **Manage > Snaps** window: 9 snap-kind checkboxes, the angle step, alignment guides, grid snapping.
- `crates/ui-egui/src/lib.rs`, `snaps_now` — produces `Snaps` taking the one-shot override into account.

### 2.3. Annotation elements and their data

- `crates/core/src/model.rs`, `annotation_plan` / `annotation_in`: which annotations belong to a plan (including a dependent view's parent plan). Supported: `Dimension`, `Tag`, `Text`, `Spot`, `DetailLine`, `FilledRegion`, `DetailGroup`, `RepeatingDetail`.
- `Model::anchor(id)`: where a tag/leader "holds" an element (the centre of a door/window on the wall axis, the middle of a wall, the point of a column/component/room, the centre of a floor outline, and so on).
- `Dimension`: `at` and `refs`; `Model::stations` / `Model::crossings` give the direction of the dimension line and the points where it meets the witness lines.
- `Tag`: `host`, `offset`, `leader`; the tag head = `anchor(host) + offset`.
- `Note` (a text note): `at` (the insertion point, the top-left corner of the first line), `leader: Option<P2>` (the leader's end).
- `Spot` (a spot elevation): `at`.
- `Section` / `Element::Elevation`: `start`, `end` (the section/elevation line); the marks are drawn on every plan.
- `DetailGroup`: `at` (the group's insertion point).
- `RepeatingDetail`: `start`, `end`, `spacing`; `RepeatingDetail::places()` gives the insertion point of each copy.
- `View3D` / `ViewCamera`: `camera: Option<ViewCamera { eye: [x,y,z], target: [x,y,z] }`; `Model::camera_level(z)` says on which level's plan the camera stands.
- `crates/core/src/render.rs`, `camera_mark`: the camera's symbol in a plan — body, lens, name and the dashed line from the eye to the target. The symbol's sizes are given in **screen pixels** (body: `back = -7`, `half = 9`, `depth = 8`; lens radius `3.5`; the name 14 px behind the eye, font 10 px).

### 2.4. An important consequence

The rotation centre **already** uses `snap_point`, so a separate "rotation" snapping mechanism is not needed. It is enough to extend the common candidate set of `snap::Scene` with annotation and a special rule for the camera. This approach automatically gives Move, Copy, Mirror, Measure, Camera (eye/target), Door/Window and other tools the same snapping, which matches AutoCAD's OSNAP behaviour.

### 2.5. Why the current build has no snapping to anchors (diagnosis 2026-11-03)

*Below is the state before the implementation; by 2026-11-03 the functionality is already implemented.*

This is the **main reason**: the functionality described in this spec is **not implemented** in the current code. This is not a configuration error or a regression; the build simply has neither the new snap kind, nor the switch, nor annotation candidates.

Checked on the working copy:

- The running binary is `BIMCraft/target/debug/bimcraft`, built on `2026-11-03 06:32` from HEAD `4405341`; the working tree is clean (`git status` is empty). So the running build is the one **before** the ТЗ-006 implementation.
- In `crates/core/src/snap.rs` there is no `Kind::Anchor` and no `Snaps.annotation`: searching the project finds neither.
- In `crates/ui-egui/src/properties.rs` (`snaps_window`) there are still exactly **9** snap kinds (`let kinds: [(&mut bool, Snap, &str); 9]`): Endpoint, Midpoint, Intersection, Centre, Perpendicular, Quadrant, Tangent, Nearest, Point. There is no **Anchors** checkbox in Manage > Snaps.
- The word `Anchor`, which can be seen in the interface, refers to reinforcement (`crates/ui-egui/src/reinforce.rs`, `name: msg!("Anchor")`), not to annotation snapping.
- In `crates/core/src/snap.rs`, `Scene::of`, only `DetailLine` and `FilledRegion` are added from annotation (through `m.annotation_in`). `Text`, `Tag`, `Spot`, `Dimension`, `Section`/`Elevation`, `DetailGroup` and `RepeatingDetail` do not become candidates at all. `View3D` with a camera is not handled at all.
- In `crates/ui-egui/src/canvas.rs`, the Rotate click with `place == true` does call `snap_point` (so snapping to geometry works), but the Rotate preview draws the crosshair at the raw `cursor` and does not call `found`/`show_snap` (lines ~3137–3149). Therefore, even the existing geometry snapping is not shown visually while the centre is being placed, until the click.
- A direct core check: calling `snap::snap` near a text note's insertion point `(1000, 1000)` returns `Kind::Free` (rounded to 10 mm), not an anchor; near the camera's `eye`/`target` it is also `Kind::Free`, not `Endpoint`. So at that time annotations and the camera gave no snap points at all.

Conclusion: "annotation anchors are enabled" cannot be enabled in that build — there is no such switch and no such mechanism yet. The existing 9 snaps do not concern annotation. For the behaviour to appear, sections 4–5 of this spec must be implemented, `bimcraft` rebuilt and the window restarted. If the **Anchors** checkbox does not appear after the implementation, an old binary is running: rebuild with `scripts/bimcraft-camera-debug.sh` (or `-release`) and start it again.

The diagnosis was performed without changing the project's source code: temporary verification tests were created, run and deleted; the working tree remained clean. This spec is only a task; the current build does not implement it.

### 2.6. Why the rotation centre seems not to snap to walls (diagnosis 2026-11-03)

*Below is the state before the implementation; by 2026-11-03 the preview is fixed.*

Checked with a temporary `egui_kittest` test on the `BOX` plan (closed walls, the bottom wall from `(0, 0)` to `(8000, 0)`):

1. The bottom wall is selected, **Rotate** is pressed:
   `Rotate { centre: P2(4000, 0), start: None, place: false }` — the default centre is at the middle of the selection.
2. **Place Centre** is pressed:
   `Rotate { centre: P2(4000, 0), start: None, place: true }`.
3. Hovering over the wall corner `(8030, 20)`:
   `hover` returns `None`, i.e. the preview shows neither a marker nor the snapped point.
4. Clicking at the same point `(8030, 20)`:
   `Rotate { centre: P2(8000, 0), start: None, place: false }` — the centre lands **exactly on the wall corner**.

Hence three different causes that the user perceives as "the rotation centre does not snap":

- **Without Place Centre** the first click is not the centre but the angle's start (`start: Some(v.mm(at))`). The centre stays at the middle of the selection. Visually this looks as if the click on the wall did not snap to the centre.
- **With Place Centre, snapping to geometry works on the click**, but it is not visible before the click: the Rotate preview draws the crosshair at the raw cursor position and does not call `found`/`show_snap`. So it seems there is no snapping, and after the click the centre "jumps" to the corner. **This is a defect, not acceptable behaviour**: the preview must show the user both the snapped crosshair and the snap marker before the click.
- **To annotation and the camera** there is no snapping at all — see section 2.5: such candidates are not in `snap::Scene` yet.

Bottom line: for walls this is not a missing mechanism but a **visual feedback defect** and the non-obvious **Place Centre** mode; for annotation and the camera it is a missing implementation. The spec needs both parts: the live preview (section 4.4) and the anchors (sections 4.1–4.3).

### 2.7. Why the camera rotates about the origin (diagnosis 2026-11-03)

*Below is the state before the implementation; by 2026-11-03 `BimApp::middle()` already accounts for the camera.*

Checked with a temporary `egui_kittest` test: a camera is created with `eye = [5000, 5000, 1500]`, `target = [6000, 5000, 1200]`; its symbol is selected in the plan; **Rotate** is pressed:

```
Rotate { centre: P2(0.0, 0.0), start: None, place: false }
```

That is, the default centre is the **project's origin**, not the camera's eye.

The cause is in `crates/ui-egui/src/lib.rs`, `BimApp::middle()` (around line 2222): the function collects the points of the selected elements for the rotation centre, but the `match` has no `Element::View3D` arm. For a camera the point set stays empty, `pts.first()?` returns `None`, and `set_tool` does not replace the initial `centre`:

- `middle()` handles `Wall`, `Grid`, `Floor`, `Room`, `Door`/`Window`, `Dimension`, `Section`/`Elevation`, `Tag`, `Column`, `Component`, `Stair`/`Ramp`, `Railing`, `Roof`, but **not `View3D`**;
- `Tool::Rotate` is created with `centre: P2(0.0, 0.0)` (the ribbon button and the RO hotkey);
- `set_tool` contains `if let Tool::Rotate { centre, .. } = &mut tool && let Some(middle) = self.middle() { *centre = middle; }` — since `middle()` returned `None`, `(0, 0)` stays.

The `rotate` command itself works correctly and honestly rotates the camera about the given `about`, that is, about `(0, 0)`. The error is not in the core but in the choice of the default centre in the desktop.

### 2.8. Check against the current code (2026-12-06)

*Below is the state after the implementation; this section supersedes the diagnostics in 2.5–2.7.*

The code on `main` @ `f902289` covers sections 4–5 of the spec:

- **Anchors.** `Kind::Anchor` (`snap.rs:51`), `Snaps.annotation` (`snap.rs:93`, `true` by default in `Snaps::default`, `false` in `Snaps::none` and the only enabled kind in `Snaps::only(Kind::Anchor)`), the explicit `wanted` arm (`snap.rs:1029`), the priority `Endpoint → Intersection → Midpoint → Anchor → Centre` (`snap.rs:837`).
- **Candidates.** `Scene::of` adds `Text` (insertion point and leader end), `Tag` (head and, with a leader, `anchor(host)`), `Dimension` (`at` and stations), `Spot`, `DetailGroup`, `RepeatingDetail` (ends and `places()` near the cursor), `Section`/`Elevation` (ends and middle) (`snap.rs:331–362`); `DetailLine`/`FilledRegion` are unchanged. `annotation_in` (including a dependent view's parent plan) and `look.shows` are respected.
- **Camera.** A `View3D` with a camera gives exactly Eye and Target as `Kind::Endpoint` and only on the plan of the eye's level (`snap.rs:364–375`); the symbol, lens, name and dashed line never become candidates. A click on the drawn symbol gives Eye through `render::camera_at` (`render.rs:7142`), called from `BimApp::snap` (`canvas.rs:1844`).
- **UI.** The tenth **Annotation Anchor** checkbox with a tooltip (`properties.rs:4292`); the anchor marker is a circle with a dot (`canvas.rs:7286`); the Rotate preview with `place == true` calls `found` and draws the crosshair and marker at the snapped point (`canvas.rs:6364–6382`), and the click places the centre through the same `snap_point` (`canvas.rs:3567–3570`).
- **Default centre.** `BimApp::middle()` adds the selected camera's Eye (`lib.rs:3984`), so a lone camera rotates about its Eye, and a mixed selection about the middle of the bounding box including the Eye.
- **Tests.** Core: `snap.rs:2084` (`a_note_a_section_and_a_camera_snap_where_they_are_placed`), `:2125`, `:2149`, `:2192`, `:2236`. Desktop: `tests.rs:4028` (camera about Eye), `:4057` (wall preview), `:4103` (note anchor), `:4116` (click on the camera symbol), `:4128` (checkbox).

Differences between the current behaviour and the original requirements:

1. **The Rotate angle now snaps.** The second and third clicks go through `snap_point` (`canvas.rs:3571`, `:3578`), and the preview through `found` (`canvas.rs:6380`). This revises item 4.1.6 and the restriction in section 11; the behaviour is covered by `rotate_snaps_the_angle_s_start_and_end_to_what_is_drawn` (`tests.rs:4070`).
2. **Proximity check for dimensions.** Item 5.1.5 is not fully followed with respect to performance: `m.stations(d)` is computed for every visible dimension before the `near` check; `near` is applied only to `RepeatingDetail::places()`. This does not affect snapping correctness, but on plans with hundreds of dimensions it adds work on every mouse move.
3. **A hidden camera.** `render::camera_at` in `BimApp::snap` (`canvas.rs:1844`) does not consult `Look::shows`, so a camera hidden in Visibility/Graphics still offers Eye at the place of its invisible symbol. This disagrees with item 4.6.3; the core (`Scene::of`) respects the visibility filter.

Everything else in sections 4–5 corresponds to the code; the `.bimcraft` format has not changed, and `Snaps` is not serialised into the project.

---

## 3. Terms

| Term | Meaning |
|---|---|
| Rotation centre | The `about` point around which the `rotate` command turns the selection; placed in the UI with **Place Centre**. |
| Annotation anchor | A characteristic point of an annotation element: a text insertion point, a tag head, a spot point, the ends of a dimension line, the ends of a section line, and so on. |
| OSNAP | Object snap, as in AutoCAD: the cursor latches onto characteristic points of objects, and a marker and label show what exactly. |
| Eye / Target | The eye point and the target point of a 3D view camera (`ViewCamera`). |
| Camera mark | The annotation image of a camera in a plan (`camera_mark`), not the camera as an object. |

---

## 4. Functional requirements

### 4.1. General snapping behaviour

1. With the **Rotate** tool active and the **Place Centre** button on, hovering the cursor over the plan must show the snap marker at the same point where the centre will land on the click. The click places `centre` exactly at that point (not at the raw cursor coordinates).
2. The candidate set is extended with plan annotation elements (section 4.2) and the camera's special points (section 4.3). The existing geometry snapping is preserved unchanged.
3. Priority: first the nearest point within the radius; on equal distance, the existing `rank`. An annotation anchor must not beat a geometric end/intersection/middle at the same point.
4. Annotation snapping is an ordinary point (`Reach.point`, currently 10 px), without a "magnet" over the whole extent of the text or dimension line.
5. Snapping is added to the common engine and applies to all tools, not only Rotate. This is a deliberate decision: the behaviour must be uniform, as OSNAP is.
6. ~~The second and third Rotate clicks (the angle's start and end) are not changed in this spec: they still take `v.mm(at)` without snapping. The angle is still quantised by `Snaps.angle`.~~
   **Update 2026-12-06:** after PR #209 this position is revised — the angle's start and end go through `snap_point`/`found` and snap to geometry and annotation; the angle is still quantised by `Snaps.angle` (see 2.8).

### 4.2. Annotation elements and their anchor points

Only annotations that the plan actually shows are walked: `m.annotation_in(e, view)` (for a dependent view, including the parent's annotation) and `look.shows(id)`. For a tag its `host` must also be visible (as in `render`).

| Element | What it gives for snapping | Kind |
|---|---|---|
| `Text` (note) | `at` — the insertion point; `leader` — the leader end, if there is a leader | Anchor |
| `Tag` | the head `anchor(host) + offset`; if `leader == true`, additionally `anchor(host)` itself | Anchor |
| `Spot` (spot elevation) | `at` | Anchor |
| `Dimension` | `at`; the points where the dimension line meets its witness lines (`Model::stations`), if they are computed | Anchor |
| `Section` / `Elevation` (mark in a plan) | `start`, `end`, their middle | Anchor |
| `DetailGroup` | `at` — the group's insertion point | Anchor |
| `RepeatingDetail` | `start`, `end`, and the insertion points of the copies (`places()`) that fall within the radius | Anchor |
| `DetailLine`, `FilledRegion` | Already snap by their own geometry (ends, middles, centres, intersections); do not add extra anchors | Existing kinds |
| `View3D` with a camera | Only `eye` and `target` in the plan; see section 4.3 | Endpoint |

Accuracy requirements:

- Anchor coordinates come from the model, without rounding to 10 mm and without pixel snapping.
- For `Dimension`, do not add witness lines or arbitrary points of the dimension line; only `at` and the stations that `stations` provides.
- For a `Tag` without a leader, do not add the invisible `anchor(host)` point — only the visible head.
- For `Text`, do not try to snap to every letter or to the text frame: only the insertion point and the leader end.
- Duplicate points (for example, a text's `at` coincides with a geometry end) are acceptable; `solve` picks by distance and `rank`.

### 4.3. Camera: Eye and Target only

1. `Element::View3D` with `camera.is_some()` gives **exactly two** snap points:
   - `P2(eye[0], eye[1])` — Eye;
   - `P2(target[0], target[1])` — Target.
2. The camera's points are added as `Kind::Endpoint` (the end of the sight line), not as an annotation anchor. They obey the **Endpoint** switch and do not depend on the new annotation switch.
3. The camera is considered only on its own level's plan: `Model::camera_level(eye[2])` must equal the active level (as in `render`, where `camera_mark` is drawn only in the plan of the eye's level).
4. It is **forbidden** to add anything from the drawn camera symbol to the candidates:
   - the body's corners and centre;
   - the lens's centre and points;
   - the name's frame/points (the view name);
   - any points of the Eye→Target dashed line;
   - the dashed line itself as `Scene::lines` (that is, `Nearest` must not latch onto it).
5. If the cursor lands on the drawn camera symbol (body, lens, name), the result must be **Eye**. This is needed so that a click "on the camera" places the centre at the eye, not at a body corner. If Target is closer and within the ordinary radius, Target is allowed.
6. If the cursor is on the dashed line far from both points, there is no camera snapping: the usual behaviour applies (a free point / 10 mm / other geometry). The dashed line is only a visual link, not a snap object.
7. If `eye` and `target` coincide in the plan (differing only in `z`), the point is added once.

### 4.4. Visual feedback

1. **This is a behavioural requirement, not a description of the current defect.** Today the Rotate preview draws the crosshair at the raw cursor position and does not call `found`/`show_snap`; this must be fixed. The user must see the snap **before the click**, simply by moving the mouse, as in Move and other tools.
2. In the Rotate preview with `place == true`, on every mouse move:
   - the centre's crosshair is drawn at the **snapped** point, not at the raw cursor position;
   - next to it the snap marker and the localised snap-kind label are drawn;
   - if there is no snap, the crosshair stands at the usual free-point position (10 mm); the small free-point square is drawn as in other tools, but without a label.
3. For this point the same path is used as in other tools (`found` / `show_snap`), so the following are visible:
   - the snap marker (for an anchor, a separate one, distinct from the existing ones);
   - the snap-kind label next to the marker.
4. The preview and the click must use **the same** snapped point. The click must not "jump" to a different point from what the user saw before pressing.
5. This applies to all snap kinds: geometry end/middle/centre/intersection, annotation anchor, camera Eye/Target, `Nearest`, free point.
6. When hovering over a camera, the marker stands at Eye or Target, not on the body or the name.
7. The status bar with Rotate active still prompts: "Click the centre of rotation."; after the centre is placed — the angle's start/end. The snap-kind label is shown by the existing `snap_note`/`show_snap` mechanism.

### 4.5. Manage > Snaps settings

1. A switch **Annotation Anchors** is added to `Snaps` (in the Russian localisation — «Якоря аннотаций»), **enabled** by default.
2. A tenth checkbox with a tooltip appears in the Manage > Snaps window: snapping to characteristic points of dimensions, text notes, tags, spot elevations, section/elevation marks, groups and repeating details.
3. Turning the switch off removes all annotation anchors but does **not** remove the camera's Eye/Target (they belong to Endpoint).
4. `Snaps::none()` turns off both anchors and the camera (as all other snaps); `Snaps::only(Kind::Endpoint)` leaves geometry ends and Eye/Target; `Snaps::only(Kind::Anchor)` leaves only annotation anchors.
5. The existing SE/SM/SI/SC/SP/SN/SO/SS hotkeys keep working; a separate hotkey for anchors is not required in this spec.
6. `Snaps` is not saved into the project file, so the `.bimcraft` format does not change.

### 4.6. Visibility, levels and dependent views

1. Annotation snaps only in the plan where it is drawn: `annotation_in` accounts for `view`/`level`/`parent`.
2. In a dependent view (`PlanView` with `parent`), the parent's annotation is visible and snaps — as it is drawn.
3. A hidden category (`look`/view graphics) gives no snapping.
4. View cropping (crop) is not currently considered by the snapping mechanism; this is an existing limitation, and the new anchors inherit it. Extending crop logic is not required in this spec.
5. Cameras of other levels do not participate. A camera without `camera` (`{3D}` and ordinary 3D views) gives no points.

### 4.7. Rotating a camera: the default centre is Eye

1. When the camera symbol (`View3D` with `camera`) is selected and **Rotate** is started, the default centre must stand at the camera's eye point in the plan: `P2(eye[0], eye[1])`, and **not** at `P2(0, 0)`.
2. If several elements are selected, including the camera, the camera adds its Eye point to the common set; the centre is computed by the existing bounding-box middle rule (as for other elements). If only the camera is selected, the centre is exactly Eye.
3. `Target` is not part of the default centre calculation: the camera rotates about its own position, as an object in the plan. After the rotation Eye stays in place, and Target rotates about it.
4. `View3D` without `camera` (`{3D}` and ordinary 3D views) has no place in the plan and adds no points. If such a view is selected alone, the behaviour is as before: the `rotate`/`transform` command refuses with the message "has no place in plan".
5. The rule applies only to the **default** centre when Rotate starts. **Place Centre** mode still lets the user place the centre with a click (with snapping per sections 4.1–4.3).
6. This concerns all paths that start Rotate: the ribbon button, the context menu and the RO hotkey, because they all create `Tool::Rotate { centre: P2(0.0, 0.0), ... }` and then pass through `BimApp::set_tool`, which replaces `(0, 0)` with `BimApp::middle()`.

---

## 5. Technical design (by place)

### 5.1. Core (`crates/core/src/snap.rs`)

1. `enum Kind`: add the variant `Anchor` (an annotation anchor). `Kind::name` — a string through `ui_msg!` (for example, `Anchor`).
2. `struct Snaps`: add `annotation: bool`.
   - `Snaps::none` — `false`;
   - `Snaps::default` — `true`;
   - `Snaps::only` — `Kind::Anchor` enables only `annotation`.
3. `solve`, the `wanted` function: explicitly map `Kind::Anchor => o.annotation` (do not rely on the `_ => true` branch, otherwise `Snaps::none` will keep snapping to anchors).
4. `rank`: an anchor must come after `Endpoint`, `Intersection`, `Midpoint`, but before the others (`Centre`, etc.), so that characteristic geometry points take priority.
5. `Scene::of`:
   - in the plan branch (`plan == true`) add a walk of annotation through `m.annotation_in(e, view)` and `look.shows(id)`;
   - for `Text`, `Spot`, `Tag`, `Dimension`, `DetailGroup`, `RepeatingDetail`, add points to `Scene.points` with `Kind::Anchor`;
   - for `Section`/`Element::Elevation`, add `start`, `end`, the middle (the marks are visible on every plan);
   - for `View3D` with a camera, add `eye`/`target` as `Kind::Endpoint`, only if `m.camera_level(eye[2])` matches the active level; add nothing from `camera_mark`;
   - perform the proximity check (`near`) before computing expensive data (dimension stations, `places()` of a repeating detail), so that they are not computed for distant elements;
   - keep `DetailLine`/`FilledRegion` as they are.
6. The new snap kind's marker in `crates/ui-egui/src/canvas.rs`, `show_snap`: add a `Kind::Anchor` arm with its own sign (for example, a small circle with a crosshair, or a square with a dot), distinct from end/middle/centre/intersection.
7. For the "click on the camera symbol → Eye" rule, either:
   - extend the Eye candidate's radius to the symbol's extents (body/lens/name) at the UI level, where `v.scale` is known;
   - or add a small function in the core/UI for the camera symbol's extents using the same constants as `render::camera_mark`, and return Eye when the cursor falls inside the extents.
   The main thing is not to add the symbol itself to `Scene.points`/`lines`/`curves`.

### 5.2. Desktop (`crates/ui-egui`)

1. `crates/ui-egui/src/canvas.rs`, the `Tool::Rotate` preview: with `place == true`, compute `let f = self.found(sc, q, &[], false)` (or the equivalent through `snap_point` + `show_snap`) and draw the crosshair at `f`; on the click use the same value. Currently the raw `cursor` is used there.
2. `crates/ui-egui/src/canvas.rs`, `show_snap`: the new `Kind::Anchor` marker.
3. `crates/ui-egui/src/properties.rs`, `snaps_window`: the tenth checkbox and tooltip; extend the snap-kind array from 9 to 10.
4. New UI strings — through `msg!`/`ui_msg!`, then `cargo i18n update`.
5. `crates/ui-egui/src/lib.rs`, `BimApp::middle()`: add a branch for `Element::View3D` with a camera — `pts.push(P2(eye[0], eye[1]))`. There is no such branch today, so for a selected camera `pts` is empty, `first()?` returns `None`, and `set_tool` leaves `centre = P2(0.0, 0.0)`. This is the cause of the camera rotating about the origin. For `View3D` without a camera, add no points.
6. `lib.rs`, `snaps_now`, `shortcuts.rs`: no substantive changes are required; verify that the one-shot overrides do not break.

### 5.3. What does not change

- The `.bimcraft` format, `FORMAT`; `Snaps` is not serialised into the project.
- Geometry and the rules of `rotate` in the core (the command already accepts `about`).
- The second/third Rotate clicks and the angle quantisation. (Revised later — see 2.8.)
- IFC export, sheets, 3D rendering.
- The behaviour of `DetailLine`/`FilledRegion` in snapping.

---

## 6. Pitfalls (must be considered)

1. **Do not confuse `Kind::Anchor` with alignment guides.** The project already has `Model::anchor` (where a tag points) and `alignment.rs` (temporary guides). The new snap kind is an object snap point, not a "tag anchor" and not a guide.
2. **`Snaps::none` and `wanted`.** Without the explicit `Kind::Anchor => o.annotation` arm, anchors will snap even with snapping turned off, because of `_ => true`.
3. **The camera must not fall into the general annotation walk.** `View3D` is not part of `annotation_plan`; if annotation is implemented through drawing (`Drawing`/`camera_mark`), the body, lens and name will become snap candidates. This is explicitly forbidden. The camera is handled by a separate branch: Eye/Target only.
4. **The camera's dashed line.** Do not add it to `Scene.lines`, otherwise `Nearest` will latch onto an arbitrary point of the sight line. This is a noticeable regression.
5. **The camera's level.** The camera stands on the eye's level plan (`camera_level(eye[2])`), while the target may be on another level or lower. Both points enter the plan by `x, y`; the check must be on the eye's level, as in `render`.
6. **Dependent views.** `annotation_in` accounts for `parent`; do not replace it with a simple `view == active` comparison, otherwise the parent's annotation will stop snapping in a dependent view.
7. **A tag with a hidden host.** `Tag` is drawn only if its `host` is visible; snapping must behave the same way, otherwise markers will appear in empty space.
8. **A tag without a leader.** The `anchor(host)` point is not visible; do not add it as an anchor. Otherwise the cursor will latch onto the wall's centre where nothing is drawn.
9. **Performance.** Plans can have hundreds of dimensions and tags. The `near` check on one or two points must come first; `stations` and `places()` only for nearby elements. Do not add heavy virtual elements of detail groups to `Scene`.
10. **Priority.** An anchor must not beat a wall/grid end or an intersection at the same point. Otherwise the existing behaviour of walls and grids will change.
11. **The Rotate preview.** If only the click is updated but not the preview, the centre will "jump" on the click. The marker and the crosshair must show the same snapped point.
12. **The default switch.** `annotation` enabled by default changes the behaviour of all tools: a click near text/dimension can now give an anchor instead of 10 mm. This is expected (OSNAP), but it must be covered by tests and described in the documentation.
13. **Do not break existing tests.** `snap.rs` and `ui-egui/tests.rs` have many tests for exact `Kind`/coordinates; new anchors must not appear in old scenarios without annotation.

---

## 7. Tests

### 7.1. Core (`crates/core`, `snap.rs` / a separate test file)

1. **Text:** a `text` note in a plan; snapping near `at` and near `leader` gives `Kind::Anchor` with exact coordinates; `Snaps { annotation: false, .. }` gives `Free`/10 mm.
2. **Dimension:** a dimension between two walls; snapping near a dimension-line station gives `Kind::Anchor` at the station point; check that `at` also gives an anchor.
3. **Tag:** a wall + a `tag` with `leader: true`; snapping to the head and to `anchor(host)` gives an anchor; without a leader `anchor(host)` does not snap.
4. **Spot elevation:** a `spot`; snapping to `at` gives an anchor.
5. **Section/elevation mark:** snapping to `start`, `end`, the middle gives an anchor in a plan.
6. **Detail group / repeating detail:** snapping to `at` and to `places()` points gives an anchor.
7. **Camera, Eye/Target:** create a camera; snapping near `eye` and `target` gives `Kind::Endpoint` and exact coordinates.
8. **Camera, symbol:** snapping in the body/lens/name area gives Eye, not a body corner/lens centre/name frame.
9. **Camera, dashed line:** a point in the middle of the Eye→Target line far from both points does not snap to the camera (`Free`/10 mm or other geometry), and `Nearest` does not latch onto the dashed line.
10. **Camera, level:** a camera on another level gives no points on the active plan.
11. **Dependent view:** the parent's annotation snaps in the dependent view; another plan's annotation does not.
12. **Switches:** `Snaps::none` gives no anchors; `Snaps::only(Kind::Anchor)` gives no geometry ends; `Snaps::only(Kind::Endpoint)` gives the camera's Eye/Target but no anchors.
13. **Regression:** the existing tests for ends/middles/centres/intersections/perpendiculars/Nearest stay green; in scenarios without annotation no new anchors appear.
14. **Hostile set:** run the new parameters/scenarios through the existing run; the `rotate` command must not panic on invalid `about`/`angle` (validation already exists).

### 7.2. Desktop (`crates/ui-egui`, egui_kittest)

1. **Rotate + text:** select a wall/component, enable Rotate, press **Place Centre**, click near the note's insertion point; `Tool::Rotate { centre, .. }` contains the note's exact coordinates (not 10 mm).
2. **Rotate + finish:** after such a centre is placed, click the angle's start and end and verify that the rotation was performed (`rotate`) and not cancelled.
3. **Preview:** with `place == true`, **before any click**, hovering over an anchor gives `canvas.found` with `Kind::Anchor` and the right point (through the existing `hover` helper); then a click places the centre exactly at that same point.
4. **Camera in the window:** create a camera in a plan; Rotate → Place Centre → a click on the camera's body/name places the centre at Eye; a click near the target — at Target.
5. **Manage > Snaps:** the **Annotation Anchors** checkbox exists, is on by default, can be turned off and back on; after turning it off, hovering over text gives no anchor, while the camera's Eye/Target keeps working.
6. **Camera, default centre:** create a camera with `eye = [5000, 5000, 1500]`, select its symbol in the plan, press **Rotate**; `Tool::Rotate { centre, .. }` must be `P2(5000, 5000)`, not `P2(0, 0)`. Press **Place Centre**, click near `target`, finish the rotation: Eye stays in place, Target rotates about Eye.
7. **Camera in a mixed selection:** a camera + a wall; the default centre is the middle of the bounding box of the wall's points and the camera's Eye (the camera does not pull the centre to `(0, 0)`).
8. **Rotate regression on a wall:** select a wall, press Rotate → Place Centre, hover (without clicking) near its end: `hover` returns `Kind::Endpoint` and the end's exact coordinates; then a click at the same point places the centre exactly there. This already works on the click and must be covered by a test so that the preview and the click do not diverge.
9. **Existing tests:** `rotate_turns_a_component_about_its_own_point`, the snapping tests and the Manage > Snaps tests stay green; update expectations only where annotation has appeared.

### 7.3. Quality control

- `cargo fmt --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo test --workspace`
- `cargo test -p bimcraft-core --test agent_docs` (if agent documents are touched)
- `cargo i18n update` after new UI strings

---

## 8. Documentation and translations

Update:

- `README.md` — the Snaps section and the snap markers: add annotation anchors and the camera rule (Eye/Target).
- `docs/areas/desktop.md` — the description of `snap::snap`, `Snaps`, Manage > Snaps; the new snap kind and the Rotate behaviour.
- `docs/areas/views-and-graphics.md` — the list of plan snaps: add annotation and the camera.
- `CLAUDE.md` (if necessary) — the `snap.rs` line does not change in meaning, but it can be clarified that it snaps annotation too.
- `translations/*` catalogues — `cargo i18n update`.

---

## 9. Acceptance criteria

1. **The rotation centre latches onto annotation.** In a plan with text, a dimension, a tag, a spot elevation, a section/elevation mark, a detail group or a repeating detail: Rotate → Place Centre → hovering shows an anchor marker at the characteristic point, and a click places `centre` exactly there; the `rotate` command receives this `about`.
2. **The rotation centre latches onto geometry as before.** Ends, middles, centres, intersections, perpendiculars, `Nearest` of walls/grids/columns/components, etc. work without regressions.
3. **Camera.** When hovering/clicking the camera symbol, the centre lands at Eye or Target. Body corners, the lens centre, the name frame and an arbitrary point of the dashed line are not snaps. The dashed line gives no `Nearest`.
4. **Levels and views.** The camera snaps only on its own level's plan. Annotation snaps only in its own plan (and in a dependent view — by the parent's rule).
5. **Settings.** Manage > Snaps has an annotation-anchor switch (on by default); turning it off removes anchors but not the camera's Eye/Target. `Snaps::none` removes everything.
6. **Preview.** **Before the click**, with the mouse merely hovering in Place Centre mode, the user sees the snapped crosshair, the marker and the snap-kind label (for a wall, annotation and the camera). The crosshair and marker coincide with the point where the centre will land; there is no "jump" on the click.
7. **Default camera centre.** Only the camera symbol selected → **Rotate**: the centre stands at Eye, not at `(0, 0)`. In a mixed selection the camera adds Eye to the common bounding box. After the rotation Eye stays in place, and Target rotates about Eye.
8. **Stability.** `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` are green; the `.bimcraft` format has not changed; old projects open.
9. **Localisation.** New strings (marker, checkbox, tooltips) are translated through the common mechanism, and `cargo i18n update` has been run.

---

## 10. How to check by hand

1. Build and start the window: `scripts/bimcraft-camera-debug.sh` (or `scripts/bimcraft-camera-release.sh`).
2. Open a plan with geometry and annotation (or create them): a wall, a text note, a dimension, a tag, a spot elevation, a section mark.
3. Select the wall/component → **Rotate** → **Place Centre**.
4. **Without clicking**, simply hover the cursor over:
   - the wall end — an "Endpoint" marker should be visible, with the centre's crosshair at the end;
   - the text's insertion point — an "Anchor" marker, the centre at the insertion point;
   - the tag head — an "Anchor" marker;
   - a dimension station — an "Anchor" marker;
   - the section line's end — an "Anchor" marker.
   The marker and label must update as the mouse moves, without pressing.
5. Click at the same point, set the angle's start and end, and verify that the rotation was performed about the shown point (without a "jump").
6. Create a camera (the Camera tool) in this plan. Repeat Rotate → Place Centre:
   - a click on the camera's body/lens/name — the centre at Eye;
   - a click near the end of the dashed line — the centre at Target;
   - a click in the middle of the dashed line far from the points — no camera snapping;
   - the body corners and the name frame give no snaps of their own.
7. Select **only the camera** → **Rotate** (without Place Centre): the default centre must stand at the camera's Eye, not at the project origin. Set an angle and verify that Eye stayed in place and Target rotated about it.
8. Manage > Snaps → turn off **Annotation Anchors** → repeat step 4: there are no annotation anchors; the camera's Eye/Target work. Turn it back on.
9. Save the project, restart, open it again — the behaviour persists (the snap settings are not in the file, but the geometry and cameras are).

---

## 11. Out of scope

- `Nearest`/`Perpendicular` snapping to arbitrary points of annotation lines (the dimension line, section line, leader) — this spec covers only characteristic points.
- Snapping to a text's frame/extent instead of its insertion point.
- ~~Changing the second and third Rotate clicks (the angle's start/end) and snapping the angle to annotation.~~
  **Update 2026-12-06:** the restriction was lifted after PR #209 — the angle's start and end now snap to the whole common candidate set, including annotation (see 2.8).
- A separate "snap only for Rotate" mode: snapping is common to all tools.
- Crop-aware snapping (an existing limitation).
- New hotkeys for anchors.
- Changing the `.bimcraft` format, IFC, 3D rendering or sheets.

---

*Prepared from a study of the BIMCraft fork's code; file and function references are factual. The names of new fields/variants (`Kind::Anchor`, `Snaps.annotation`) are an implementation guide, not a rigid API requirement.*
