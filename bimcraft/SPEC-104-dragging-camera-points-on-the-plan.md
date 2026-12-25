# SPEC-104. BIMCraft: dragging the camera on the plan by the `eye` and `target` nodes and by the line between them

- **Number:** SPEC-104
- **Date:** 2026-12-23
- **Status:** draft, implementation required
- **Task type:** Core (extending the `move` command and hit geometry) + UI of the main `ui-egui` application (grips and drag on the plan) + documentation; the project format does not change
- **Base version:** BIMCraft 1.0.0-pre.1 (`BIMCraft-103`)
- **Related files:**
  - `crates/core/src/render.rs` (`camera_mark` ~10944, `camera_at` ~10983; new `CameraPart`/`camera_part_at`)
  - `crates/core/src/commands.rs` (`move` in `ALL` ~3597, `move_elements` ~30713, `transform` for `View3D` ~28261, `camera` ~9969)
  - `crates/core/src/model.rs` (`View3D` ~2564, `ViewCamera` ~2619, `camera_ok` ~16763, `camera_level` ~11474)
  - `crates/ui-egui/src/canvas.rs` (`Drag` ~59, drag start in Modify ~3089–3127, release ~3140–3165, `dragged` ~4117, move ghost ~3542)
  - `crates/ui-egui/src/tests.rs` (camera tests ~2840–3040), `crates/ui-egui/src/tests/camera_marks.rs`, `crates/ui-egui/src/tests/camera_views.rs`
  - `docs/areas/desktop.md` (~314, ~408), `docs/areas/views-and-graphics.md` (~549–585)

## 1. The request and the current state

The camera mark on the plan must become a full object with two nodes:

- **the camera location node** — the projection of `camera.eye` onto the plan (`E`);
- **the direction point node** — the projection of `camera.target` onto the plan (`T`);
- **the connecting line** — the projection of the `E–T` segment (the existing dashed sight line).

Movement rules:

1. Dragging the `E` node moves **only** the camera location (`eye`); the direction point (`target`) stays in place, and the camera turns towards it.
2. Dragging the `T` node moves **only** the direction point (`target`); the camera (`eye`) stays in place, and the view direction changes.
3. Dragging the connecting line `E–T` moves **both** points together by the same vector in the plan; the relative position and the camera direction are preserved.
4. Both points can be moved together **only** by the connecting line. Dragging by the body, lens or camera name no longer moves the camera.
5. As before, moving on the plan changes only the `x, y` coordinates; the heights `eye.z` and `target.z` are preserved, so the camera does not move to another level.

What already exists in the code (`BIMCraft-103`):

- **The camera mark** is drawn by the core in `render::camera_mark`: the body and lens at the `eye` point, a dashed line from `eye` to `target`, the name behind the eye. There is no separate marker point at `target` and no handle nodes. The mark is visible only on the plan of the camera's level (`Model::camera_level(eye.z)`) and obeys the visibility of the `camera` category (Cameras) and element hiding/temporary hiding.
- **Selection and hits.** `render::camera_at` treats the body, lens and name as hits and returns `eye`; there is no separate hit on the line or the `target` point for dragging. `camera_at` is also used by snapping (`BimApp::snap`), so changing its rules for snapping is not required in this task.
- **Dragging.** In `Modify`, pressing on the camera through `Drawing::pick` starts the generic `Drag::Move`; on release it calls `move {"ids": [id], "by": [dx, dy]}` without `end`. In `transform` for `Element::View3D` both points are lifted by one function `lift`: both `eye` and `target` are shifted by `by`, each with its own height. So currently any part of the mark — body, lens, name — moves the whole camera; moving `eye` or `target` separately on the plan is impossible.
- **The `camera` command** can already change just one point while leaving the other: `camera {"view": id, "target": [...]}`. But on any change it re-sets `perspective = Some(Perspective { lens, on: !parallel })` and clears `oblique`/`oblique_*`/`axonometric`; the default `parallel` value is `false`. It cannot be used for dragging on the plan: dragging a point would reset the parallel/oblique projection and the view mode.
- **The `move` command** already has an `end` parameter for parts: for a wall/path/grid — `start`/`end`, for a section/elevation — `line`/`start`/`end`/`far`/`mark`. For the camera `end` is not accepted yet.

So the cause of the current behaviour is that the camera on the plan has no grips of its own and is handled by the generic `Drag::Move`, which moves both points. A separate camera drag by three zones (`E`, `T`, line) is needed, and a way in the core to change one camera point without touching its projection and the other view fields.

## 2. Goals

1. **Two visible and separately draggable nodes.** For the selected camera on the plan, grips are shown at the `eye` and `target` points; dragging each changes only the corresponding point.
2. **The other point is preserved.** When dragging `eye`, the `target` coordinates (including `z`) stay unchanged; when dragging `target`, `eye` (including `z`) stays unchanged. Only the direction/length of the sight changes.
3. **Both points move only by the line.** Dragging the `E–T` line (anywhere on it except the node zones) shifts `eye` and `target` by the same vector `(dx, dy)`, preserving their heights and relative layout. There is no other way to shift both points with one gesture on the mark: the camera body, lens and name are not move handles.
4. **One gesture — one Undo operation.** Each drag (node or line) executes one `move` command on release, creates one history step and can be undone/redone as a whole. A click, a double click and a failed drag do not change the history.
5. **Projection and view parameters are preserved.** Moving a point or the line changes only `v.camera.eye` and/or `v.camera.target` (their `x, y`). It does not change `eye.z`, `target.z`, `perspective` (`on`, `lens`), `parallel`, `oblique`, `oblique_angle`, `oblique_scale`, `axonometric`, `section_box`, `graphics`, `display`, `work_plane`, `background`, `scope_box`, the name, id or GUID of the view.
6. **A command for agents and the UI.** `move` gets `end: "eye" | "target"` for one camera; the drag in `ui-egui` uses the same command. The behaviour is available through CLI/MCP/scripts and is tested at the core and UI level.
7. **Nothing breaks.** `camera`, `move` without `end` (moving the camera as a whole by command and as part of a multi-selection), the Camera tool, Properties (`Eye`, `Target`, `Focal Length`), `render`, export/printing, snaps, visibility and the camera context menu work as before.

## 3. Non-goals

- Do not change the project format, `ViewCamera`, `View3D`, `FORMAT` or migrations: there are no new fields.
- Do not add a new separate top-level command; the existing `move` is extended.
- Do not change the `camera` command and its rules for resetting/preserving the projection; do not make it "smart" for dragging.
- Do not change `render::camera_mark` or the composition of the vector/raster plan output: grips, highlighting and the drag ghost are an interactive window overlay; they do not get into PNG/SVG/PDF, sheets or printing.
- Do not change `render::camera_at` or the snapping behaviour to the camera (body/lens/name → `eye`); the new drag zone lookup is a separate function.
- Do not change the camera Properties panel (`Eye`, `Target`, `Focal Length`), the Camera tool, 3D orbit, flight, ViewCube, the `camera` command or the camera display on sheets.
- Do not forbid moving the camera with the `move` command without `end`, as part of a multi-selection or via other commands (`copy`, `rotate`, `mirror`): the new rules concern only direct dragging of the camera mark on the plan.
- Do not add camera dragging in tools other than `Modify`; in other tools the nodes are not shown and do not intercept input.
- Do not port the functionality to `ui-rune` (Rune is not shipped yet); the shared part in the core must allow doing it later. `ui-egui` is the mandatory target.
- Do not change the behaviour of a hidden camera: if the camera is hidden by category/element/temporarily, its grips and line are not drawn and do not accept input.

## 4. Terms, geometry and appearance

### 4.1. Notation

- `E` — the screen (and plan) point where `camera.eye` is projected: `E = view.px(P2(eye[0], eye[1]))`.
- `T` — the screen point where `camera.target` is projected: `T = view.px(P2(target[0], target[1]))`.
- `L` — the `E–T` segment on screen; if `eye` and `target` have the same `x, y`, its length is zero.
- **The `E` node** — a square grip whose centre coincides with `E` (not with the centre of the camera body).
- **The `T` node** — a round grip whose centre coincides with `T`.
- **The mark** — the existing camera symbol: body, lens, name, the dashed `E–T` line.
- **Alone-selected camera** — `selection == [id]`, where `id` is an `Element::View3D` with `camera.is_some()`, the `Modify` tool is active, no modal editor/input field is open, and the camera is visible on the current plan.

### 4.2. When grips are shown and when drag is active

- **Grips and line highlighting** are drawn only for a camera in **alone selection** in the `Modify` tool on the plan of its level, if the camera is not hidden by the view's current graphics (`Look`). This is the same rule by which grips are shown for an alone-selected wall, section or elevation.
- If the camera is not selected or is selected together with other elements, grips are not drawn; pressing its symbol/name works as an ordinary selection click, and a drag started on the camera mark **does not move the camera** (see 5.5).
- If the camera is hidden (the Cameras category, element hiding, temporary hiding), grips and the line are not drawn; drag and hit-testing on them do not work. After visibility is restored with the alone selection preserved, the grips come back.
- In tools other than `Modify` (including Camera, Wall, Move, etc.) grips are not drawn and do not intercept presses; the tool and snap behaviour does not change.
- Clicking an empty place, switching the view, selecting another element or clearing the selection removes the grips; an unfinished drag is then finished/cancelled without a command.
- The new grips and highlighting are a window overlay only. `render::plan`, `render::camera_mark`, `render::camera_at`, export and printing do not change; grips must not appear in `Drawing`, PNG/SVG/PDF or on sheets.

### 4.3. Grip appearance

- **The `E` node:** a square with a side of 9 px (half 4.5 px), centred at `E`; fill is the paper colour (`pal.paper`), stroke is the accent (`pal.accent`), 1.5 px thick. It is drawn above the camera body/lens so it is visible as a handle at the eye's place.
- **The `T` node:** a circle 9 px in diameter (radius 4.5 px), centred at `T`; the same fill/stroke. The shape differs from the `E` square so the nodes are distinguishable when the line is short and the points are close.
- **The `L` line:** the existing dashed line stays in the base drawing; in alone selection an accent highlight showing that the line can be pulled is allowed above/beside it. The highlight must not change the scale/thickness of the base drawing after the selection is cleared.
- **States:** normal — as above; on hover over a node/line or while holding (dragging), the corresponding grip is filled with the accent (or an accent ring is drawn), and the line is highlighted while held. A slight enlargement/thickening is allowed, but the grip centres must remain at `E`/`T`.
- **Cursor/tooltip:** hovering a node or the line shows a drag-capable cursor (e.g. `grab`/move); hovering the body/name shows the ordinary selection cursor. New text strings are not required; if added, only through the existing localization (`msg!`/`t`).
- **Scale:** grips have a constant size in screen pixels and do not scale with the plan zoom; the line and its reach are also computed in screen pixels.

### 4.4. Capture zones and priority

All checks are done for the cursor pixel `at` in the plan canvas system; only cameras visible on the current level's plan are considered (see 4.2).

- **Node zone:** the distance from `at` to `E` or to `T` is at most `CAMERA_NODE_REACH = 8.0 px` (the visual grip is 9 px across plus a 3.5 px margin; like existing grips). If both nodes are in reach, the nearest is chosen; on an exact tie — `T` (it is drawn on top and helps separate coincident points).
- **Line zone:** if the press did not hit a node zone, but the projection of `at` onto the `E–T` segment lies inside the segment (`0 < t < 1`) and the distance to the segment is at most `CAMERA_LINE_REACH = 5.0 px` (like `ON_LINE` for section/elevation grips), it is a line capture. The line's continuation beyond `E`/`T` and the infinite straight line do not count.
- **Priority:** first the `E`/`T` nodes of any visible cameras (the nearest within 8 px), then the `L` lines of any visible cameras (the nearest within 5 px), then the ordinary plan hit (body/name/other elements).
- **Several cameras:** with several candidates the nearest by pixel distance is chosen; on a tie — the camera with the lower `Id` (deterministically). A node of one camera has priority over a line of another if both zones match.
- **Zero-length `L`:** if the `E` and `T` projections coincide (the camera looks straight down/up, `eye.x == target.x`, `eye.y == target.y`, but `z` differs), the line has no capture zone; the grips overlap, with `T` having priority. By dragging `T` the user separates the points and gets a non-zero line; after that all three zones work. The `E` node at the coincident position is reachable via Properties (`Eye`) or after separating the points.
- **Short line:** when `L` is shorter than about 16 px, the middle may fall into the node zones; then the line drag at that position is unavailable until the user zooms in. That is acceptable; the `E` and `T` nodes remain available.
- **Invalid numbers:** `NaN`/infinities in coordinates, scale or `at` must not cause a panic; such a zone counts as not found.

## 5. User scenario and required behaviour

### 5.1. Summary table of behaviour in `Modify`

| Press area | Camera not alone-selected | Camera alone-selected |
|---|---|---|
| The `E` node (square) | grips are not shown; a click on the symbol/name selects the camera; dragging from the mark does not move the camera | Drag changes only `eye` (x, y); `target` and `eye.z` are unchanged |
| The `T` node (circle) | grips are not shown; dragging from the mark does not move the camera | Drag changes only `target` (x, y); `eye` and `target.z` are unchanged |
| The `E–T` line | dragging from the mark does not move the camera; a click on the symbol/name selects the camera | Drag shifts `eye` and `target` together by one `(dx, dy)`; the heights are unchanged |
| Body, lens, name | click/double click/context menu as before; dragging does not move the camera | click/double click/context menu as before; dragging does not move the camera |
| Empty place / another element | the ordinary `Modify` behaviour (selection box, moving other elements) | the ordinary `Modify` behaviour outside the grip/line zones |

Pressing a node or the line in alone selection does not change the selection (the camera stays selected); the `move` command is executed on release. Pressing the grips without movement (a click) creates no history step and does not move the camera.

### 5.2. Dragging the location node (`E`, `eye`)

1. The camera is alone-selected; the user presses the `E` square and pulls.
2. The `target` point stays strictly unchanged (all three coordinates).
3. The cursor sets the new `eye` position on the plan: `new_eye_xy`; the height comes from the original `eye.z`, so `new_eye = [new_eye_xy.0, new_eye_xy.1, old_eye.z]`.
4. In the preview the marker moves to `new_eye`, the line goes from `new_eye` to the stationary `target`, the camera turns towards `target`; the name and body rotate with the direction.
5. On release, if the offset is beyond the tolerance (see 5.8), execute:
   ```json
   move {"ids": [100031], "by": [dx, dy], "end": "eye"}
   ```
   where `dx, dy` is the difference between the new and old `eye` in the plan. Result: `eye` changed only in `x, y`, `target` did not change, `eye.z` did not change.
6. The camera level does not change because `eye.z` is preserved; the mark stays on the same plan.

Example: the camera `eye = [-1000, 3000, 1600]`, `target = [4000, 3000, 1200]`. `E` was pulled by `[+1500, −500]` mm. After the drag: `eye = [500, 2500, 1600]`, `target = [4000, 3000, 1200]` (unchanged). The camera looks from the new point to the old target.

### 5.3. Dragging the direction node (`T`, `target`)

1. The camera is alone-selected; the user presses the `T` circle and pulls.
2. `eye` stays strictly unchanged (all three coordinates).
3. The cursor sets the new `target` position on the plan: `new_target = [new_target_xy.0, new_target_xy.1, old_target.z]`.
4. In the preview the camera symbol stays in place, the line and the `T` circle follow the cursor; the view direction changes.
5. On release, with a sufficient offset, execute:
   ```json
   move {"ids": [100031], "by": [dx, dy], "end": "target"}
   ```
   where `dx, dy` is the difference between the new and old `target` in the plan. `eye` and `target.z` do not change.
6. The camera level and its height do not change.

Example: the camera `eye = [-1000, 3000, 1600]`, `target = [4000, 3000, 1200]`. `T` was pulled by `[0, +1500]` mm. After the drag: `eye = [-1000, 3000, 1600]` (unchanged), `target = [4000, 4500, 1200]`. The camera looks from the same point to the new target.

### 5.4. Dragging the connecting line (`E–T`)

1. The camera is alone-selected; the user presses the `E–T` line outside the node zones (inside the segment, within 5 px of it) and pulls.
2. Both points shift by the same vector `(dx, dy)` in the plan:
   - `new_eye = [eye.x + dx, eye.y + dy, eye.z]`;
   - `new_target = [target.x + dx, target.y + dy, target.z]`.
3. The difference `target − eye` (including the direction and distance in the plan) and the heights do not change; the mark is translated parallel to itself.
4. On release, with a sufficient offset, execute the existing command without `end`:
   ```json
   move {"ids": [100031], "by": [dx, dy]}
   ```
   It already shifts both points while preserving their heights; its semantics do not need to change.
5. The preview shows the translated body, name, line and both nodes; the original mark stays in place until release (like the `Move` ghost for other elements).

Example: the same initial position; the line was pulled at a point by `[+2000, +500]` mm. After the drag: `eye = [1000, 3500, 1600]`, `target = [6000, 3500, 1200]`. The view direction and length are the same.

### 5.5. Body, lens, name and the generic drag

- Pressing the camera body, lens or name **does not start** moving either point, or both together — with or without alone selection. This is a direct requirement: moving both points is available only through the line.
- If the user pressed the body/name and pulled:
  - the camera and other elements do not move;
  - no selection box starts;
  - the view does not pan;
  - on release without movement (`click`) the ordinary click is executed: the camera is selected (with the existing `Ctrl`/`Shift` modifiers, as for an ordinary click), the context menu and double click work as before.
- If the camera is not selected or not alone-selected, the generic `Drag::Move` must not capture the camera mark (body/name/line) as a movable object. To do this, in the drag start in `Modify`, a hit on the camera mark (a visible one, with `camera`) is checked before the generic `d.pick(o)` and does not create `Drag::Move`.
- If the camera is selected together with other elements and the user pulls another element (a wall, etc.), the generic `move` still moves the whole selection, including the camera. That is the existing multi-move behaviour, not a camera mark drag; it is preserved.
- Dragging the camera by the line/node in alone selection must also not move other elements (the selection is already single).

### 5.6. Click, double click, context menu

- **A single click** on the body/lens/name (and on the visible line/nodes, if shown) selects the camera as before; on a selected camera, a click on its grips/line without movement leaves it selected.
- **A double click** on the body/lens/name opens the camera's 3D view as before. A double click on the node/line must also open the camera view and must not lead to a move (two clicks without a drag create no `move`).
- **A right press** on any part of the mark (body, name, line, grips) selects the camera and opens the existing camera context menu (`Open Camera View`, `Delete`, etc.) without moving.
- Hovering the grips/line does not change the selection; the hover highlight is visual only.
- `Escape` during an active camera drag cancels the drag: the preview is removed, the model does not change, the `move` command is not executed, a button release after `Escape` does not commit the move; the selection and history stay as before the drag started.
- If the cursor leaves the canvas during a drag, the drag keeps using the last available position/snap; a release outside the canvas finishes the drag at the last computed point or cancels it if the point did not change.

### 5.7. Snaps, guides and modifiers

- The moved point (`eye` or `target`) behaves like an ordinary plan snap point: `Manage > Snaps` work (endpoints, midpoints, intersections, walls, nearest 10/5/2/1 mm, etc.), temporary alignment guides and the snap marker, as when dragging a wall end/wall handle.
- The camera itself is excluded from snap targets (`avoid = [id]` is passed in `snap_without`/`snap_point_without`) so that a node does not snap to its own mark/the other point; snapping to other elements, including other cameras, is allowed.
- When dragging `E`, the stationary `T` serves as the reference for the guides/square; when dragging `T`, the reference is `E`. `Shift` (as with existing grips) keeps the moved point on the horizontal/vertical relative to the stationary point. `Ctrl`/`Command` keep the usual behaviour of the corresponding handles where applicable; no new modifiers are introduced.
- When dragging the line, the existing selection-move logic is used: the press point and the current point are snapped without the camera itself, `by = to − base`; `Shift` squares the offset relative to the base, as now with `Drag::Move`.
- With `Snaps Off` (SO) the point/offset is placed where the cursor is (with the usual rounding of the current mode), with no forced snap.
- If a snap leads to a position that `Model::check` rejects (see 5.9), that position is neither shown nor committed.

### 5.8. Preview, movement threshold, commit

- The model does not change during a drag: `App`/`BimApp` keeps the local drag state (`id`, the part `Eye`/`Target`/`Line`, the original `ViewCamera`, the press point, the current point/offset). The UI does not edit `session.model` directly.
- The screen shows a preview of the mark at the position it will have after release: the body and name at the new `eye`, the dashed line to the new `target`, the grips at the new `E`/`T`; when dragging `E` the target is stationary, when dragging `T` the camera is stationary, when dragging the line the whole mark is translated. The original mark stays in the base drawing until release (it may be dimmed or left as is).
- Commit threshold: if the final offset modulo is at most `1e-6` mm (or the drag is recognized as a click, `quick`), the command is not executed and the history does not change. For any non-zero acceptable offset exactly one `move` command is executed.
- After a successful `move` the preview disappears and the plan is redrawn with the new position; the selection stays `[id]`. If `move` returned an error, the model stays as before, the existing status/error message is shown, and the preview is removed.
- During a drag, other tools and global shortcuts must not receive this drag; after release/cancel the input behaviour is normal.

### 5.9. Restrictions and edge cases

- **Heights and level.** `eye.z` and `target.z` never change during a plan drag; the camera stays on its level (`camera_level(eye.z)`), and the mark does not disappear from the current plan. The target point may be at another height/level — that is normal, its `z` is preserved.
- **`eye` and `target` coinciding in 3D.** `ViewCamera` requires that the points are not the same 3D position (`camera_ok` in `Model::check`). If a node drag (with equal `z`, e.g. after changing heights in Properties) would lead to the full coincidence `eye == target`, such a position is not allowed: the preview stays at the last allowed point (or the drag is not committed if there is no allowed offset). No error message is shown until the user releases the button; after release the command either performs the last allowed offset or is not executed.
- **Projections coinciding with different `z`.** If `eye.x == target.x` and `eye.y == target.y`, but `eye.z != target.z`, this is a valid camera looking strictly up/down. The line on the plan has zero length; the grips overlap, with `T` having priority (see 4.4). Dragging `T` separates the points; dragging the line is impossible before that.
- **The reverse case:** after dragging `E` or `T` the points may end up in the same projection; the behaviour is the same (zero line, `T` priority, `E` reachable after separation/via Properties). The `move` command is not obliged to forbid equal `x, y` if `z` differs.
- **Coordinate limits.** Values beyond the model's allowed coordinates are rejected by `Session`/`Model::check`, as for any command; the UI must not panic or leave a "stuck" preview.
- **Camera off-canvas / target off-screen.** If `T` or `E` is outside the visible area, the corresponding grip is not drawn and cannot be grabbed; the visible part of the line can be dragged if it falls into the canvas. Access to a hidden node is via zoom/pan or Properties.
- **View scale/rotation.** The hit and grip geometry is computed via `View::px`/`View::mm`, so it works at any plan scale and rotation; grips keep a constant pixel size.
- **Hidden camera.** When the category/element is hidden or temporarily hidden, the grips, line and highlight disappear; a drag at the old place must not change the hidden camera. After showing, the grips come back if the camera is still alone-selected.
- **Another camera / several cameras.** A drag always refers only to the selected single camera; the grips of other cameras are not shown and do not participate. When marks overlap in the unselected state, ordinary selection works.
- **Very many cameras.** The overlay zone lookup is done over `m.lookup().rare("view3d")` (like `camera_at`), without a full walk of all elements; the overhead must not noticeably affect plan repainting.
- **Co-Work/plugins/agents.** The change goes through the ordinary `move` command; in guests/hosts and in history there is the same single command. There are no new state or network fields.

### 5.10. Undo/Redo, 3D view and Properties

- Each finished drag creates **one** history step (`move`). `Undo` returns both `eye` and `target` (or only the changed point) exactly to the original state; `Redo` repeats the result. Undo must not leave the grips in a wrong position — the overlay is recomputed from the model.
- An open 3D window of this camera (active or floating) after the drag shows the view with the new camera/new direction, as now after `move`: the `Orbit::built` mechanism notices the camera change in the model and does not write the old camera back. For a `T` drag the direction (target) changes, for an `E` drag the position and direction change, for a line drag both points change without a direction change.
- The Properties panel for the selected camera shows the updated `Eye` and `Target`; entering `Eye`/`Target`/`Focal Length` in Properties works as before and is not overwritten by the old drag state after the drag.
- Clearing the selection/switching the view during/after a drag must not leave "hanging" grip states; after returning, the grips match the current model.

### 5.11. What does not change

- `render::camera_mark` (symbol, name, dashes), `render::camera_at`, snapping to the camera, visibility of the `camera` category, element hiding/temporary hiding.
- The `camera` command (creating/reading/changing the camera, `parallel`, `lens`, resetting `oblique`/`axonometric` when it is called).
- `move` without `end` for the camera (shifting both points, preserving heights), `copy`/`rotate`/`mirror` of the camera, the Camera tool, `Open Camera View`, deleting the camera.
- The Properties panel, 3D orbit/flight/ViewCube, sheets, export and printing.
- The project format and `FORMAT`; the existing `move`/`camera`/`camera_marks`/`camera_views` tests, except the tests that explicitly drag the camera by the eye/body (they must be switched to a line/node drag, see section 8).

## 6. Proposed solution and alternatives

### 6.1. Core: extending `move` with `end: "eye" | "target"` values

In `crates/core/src/commands.rs` (`move_elements`/`move`):

- When parsing `end` for a single `Element::View3D(v)` with `camera: Some(cam)`, add the values:
  - `"eye"` — shift only `cam.eye` in the plan by `by = [dx, dy]`: `eye = [eye.x + dx, eye.y + dy, eye.z]`, do not touch `target`;
  - `"target"` — shift only `cam.target`: `target = [target.x + dx, target.y + dy, target.z]`, do not touch `eye`.
- Command requirements:
  - accept only `ids` of one element; with several ids or a non-`View3D` — a clear error, the model and history do not change;
  - for a `View3D` without `camera` — an error like `view3d <id> has no camera to move; set one with camera first` (the exact wording in the style of the existing `move` errors, with the `move: ` prefix);
  - `by` of exactly two numbers `[dx, dy]`; the variant with `dz` and `end` is already rejected by the existing check — keep that; `dx=dy=0` is allowed (changes nothing, but the UI does not make such a call);
  - the `start`/`end`/`line`/`far`/`mark` values for walls/paths/grids/sections/elevations work as before; for the camera only `eye`/`target` are allowed (and no `end` for moving both points);
  - change only `v.camera`; all other `View3D` fields (`perspective`, `parallel_frame`, `oblique`, `axonometric`, `graphics`, `section_box`, `display`, `work_plane`, `background`, `scope_box`, the name, etc.) stay unchanged;
  - success response: `{"moved": [<id>], "end": "eye" | "target"}` (in the style of the `end` response for sections/elevations); without `end` the response is `{"moved": [...]}` as before;
  - result validation — the ordinary `Model::check` through `Session`; if `eye == target` in 3D, the command returns an error and rolls back the change, like any command.
- Update the `move` description in `ALL` (`commands.rs` ~3597): list `eye`/`target` for one camera, that only the point moves in the plan, the height and the other point are preserved, and the projection/tilt are not reset.
- The implementation can be a separate branch before the general `end` handling (as is now done for `Section`/`Elevation`), so as not to pass the camera through `relocate`/`transform` with `end: Option<bool>`. In `transform` for `View3D`, a change without `end` stays as is.
- Affected core tests: the existing `view3d::tests::a_camera_view_moves_on_the_plan_as_a_whole` (without `end`, both points) remains; add tests for `move` with `end: "eye"`/`"target"` (see section 8).

### 6.2. Core: the capture zone geometry

Add a public type and function to `crates/core/src/render.rs` (next to `camera_mark`/`camera_at`), so that hit-testing is the same for any frontend and can be covered by tests without a window:

```rust
/// A part of a camera mark a plan's Modify tool can drag: the eye's grip, the target's grip, or the line between them.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum CameraPart {
    Eye,
    Target,
    Line,
}

/// How near a press must be to a camera's eye or target grip, pixels.
pub const CAMERA_NODE_REACH: f32 = 8.0;
/// How near a press must be to the line between eye and target, pixels.
pub const CAMERA_LINE_REACH: f32 = 5.0;

/// The visible camera part under a canvas pixel `at` of plan `view`, for the Modify tool: the nearest node within
/// its reach first, then the nearest line within its reach. Hidden cameras (by the plan's Look, as `camera_at`
/// asks) and cameras on another level are left out. Ties are deterministic (nearest, then lower id; target before eye).
pub fn camera_part_at(m: &Model, view: Id, v: &View, at: (f32, f32)) -> Option<(Id, CameraPart)>
```

Details:

- The walk is over `m.lookup().rare("view3d")`, only `Element::View3D` with `camera: Some(c)` and `m.camera_level(c.eye[2]) == Some(plan)`, where `plan = m.plan_level(view).unwrap_or(view)` (as in `camera_at`); visibility is `Look::of(m, view).shows(id)` (or the equivalent already used by `camera_at`).
- `a = v.px(P2(c.eye[0], c.eye[1]))`, `b = v.px(P2(c.target[0], c.target[1]))`.
- For nodes: the distance from `at` to `a`/`b` (in pixels); if `<= CAMERA_NODE_REACH` — the candidate `Eye`/`Target`. With equal distances/overlap — `Target`.
- For the line: only if no node of this/other cameras was chosen; the projection `p` onto the `a–b` segment, the parameter `t = clamp(((at-a)·(b-a))/|b-a|², 0, 1)`; if `|b-a| > 1e-6`, `0 < t < 1` (or `t` inside excluding the ends) and the distance `|at - (a + t(b-a))| <= CAMERA_LINE_REACH` — the candidate `Line`.
- Choice between cameras: the minimal distance to a node/line; on a tie — the lower `Id`; `Eye`/`Target` take priority over `Line` at the general choice level (first look for nodes of all cameras, then lines).
- Do not change `camera_at`: it is still needed for snapping and returns `eye` for the body/lens/name. `camera_part_at` is for dragging only.
- Tests in `render.rs`/`view3d.rs`: hits on `Eye`, `Target`, `Line`; node priority over line; the nearest of two nodes; `Target` priority on coincidence; zero line; a hidden camera/another level; line outside the segment; several cameras; `NaN`/zero scale; a check that `camera_at` did not change.

### 6.3. `ui-egui` UI: the camera drag state

In `crates/ui-egui/src/canvas.rs`:

1. Extend `Drag` (or add next to it) with a camera variant:
   ```rust
   enum Drag {
       Move { base: P2 },
       Box((f32, f32)),
       Camera(CameraDrag),
   }
   ```
   where `CameraDrag` stores `id`, `part: CameraPart`, `from: ViewCamera`, `press: (f32, f32)` (or the snap base), `current: (f32, f32)`, and, if needed, `base: P2` for the line. The exact structure is at the implementation's discretion; the important thing is that the preview and the commit are computed by one function.
2. In `Modify`, in the drag start block (currently after the `grips`/`view_grip` checks and before the generic `d.pick(o)`):
   - if `self.canvas.grip.is_none()` and the like, and there is exactly one camera in the selection, call `render::camera_part_at(&model, plan_key, &view, o)`; on `Some((id, part))` set `Drag::Camera(...)` and **not** create `Drag::Move`/`Drag::Box`;
   - otherwise check whether `o` hits the visible camera mark (e.g. `render::camera_at(...)` for `id`, or `d.pick(o)` points to a `View3D` with `camera`): if so — do not start `Drag::Move`/`Drag::Box` (dragging from the camera body/name moves nothing; the click is handled below as usual);
   - only if it is not a camera — the existing `match d.pick(o) { Some(id) => Drag::Move, None => Drag::Box }` logic.
3. On release:
   - for `Drag::Camera`, with `!quick` and a sufficient offset, compute `dx, dy` by part:
     - `Eye`: only `eye`; `params = {"ids":[id], "by":[dx,dy], "end":"eye"}`;
     - `Target`: only `target`; `params = {"ids":[id], "by":[dx,dy], "end":"target"}`;
     - `Line`: both; `params = {"ids":[id], "by":[dx,dy]}`;
   - execute `self.run("move", params)`; with `quick`/zero offset do not call the command.
   - Make sure the generic `finish_drag`/`Drag::Move` is not called a second time after `Drag::Camera`.
4. `Escape`: if `Drag::Camera` is active and `Escape` is pressed, reset the drag and suppress the commit on the subsequent release; the preview disappears, the command is not executed. Check that `keys`/the `Escape` handling in `lib.rs` does not intercept it earlier for another action while a camera drag is in progress.
5. Click/double click/context menu: the existing branches (`clicked_at`/`hovered`, `response.double_clicked`, `context_items`) must keep working for the camera. If a single click on the grips without movement must not change the selection — make sure `click` on `View3D` keeps `[id]`; if needed, fix only the condition, not the generic `click`.
6. `hover`: every frame, for the visible alone-selected camera, compute which part is under the cursor (the same `camera_part_at`) and pass it to the overlay drawing for highlighting. Do not store it in the model.

### 6.4. UI: drawing the grips and the preview

- Draw the grips and highlight above the plan in a `paint`/`grip_overlay`-like place of the canvas, after the base `Drawing` and `ghost`, but before/next to the cursor hints; the coordinates are `view.px` of `P2` (accounting for `place`/`rect`).
- Sizes and styles per 4.3. Use `pal.paper`, `pal.accent`, `pal.hover` (or the existing analogues), as for the wall `grip_overlay`.
- Preview during `Drag::Camera`: compute the `ViewCamera` candidate with the same function as the commit (accounting for snaps/restrictions) and draw it above/instead of the ghost:
  - for `Eye`: the symbol/name at the new `eye`, the line to the old `target`, the grips at the new `E` and the old `T`;
  - for `Target`: the symbol/name at the old `eye`, the line to the new `target`, the grips at the old `E` and the new `T`;
  - for `Line`: the symbol/name/line/grips shifted by `(dx, dy)`.
  For this, a helper drawing function for the symbol from a `ViewCamera` can be extracted from `camera_mark` (without changing the base `render::camera_mark`), or an equivalent can be drawn in the overlay. Important: the preview does not get into `Drawing`, export or sheets.
- The original mark in the base `Drawing` does not change until release; it may be dimmed or left as is, but the preview grips/line must be visible and not confused with the originals.

### 6.5. Why not the other options

- **Keep dragging by the body/name as moving both points.** It violates the explicit requirement "both points only by the line"; the user could not distinguish the intent "move the camera" from "turn it" by the press location alone.
- **Use the `camera` command to change one point.** It re-sets `perspective` and clears `oblique`/`axonometric`; a point drag would reset the parallel/oblique projection and could also change the behaviour of existing `camera` calls. Rejected; extending `move` is the right approach.
- **A separate new `camera_move_point` command.** It duplicates `move` (plan movement, history, response, validation) and grows the API; extending the existing `end` fits the already accepted part scheme (`start`/`end`/`mark`/`line`/`far`).
- **Move both points with an Alt/Ctrl modifier or a separate button.** The user asks for the line specifically; hidden modifiers are not discoverable and conflict with the existing `Shift`/`Ctrl` in grabbing.
- **Make the nodes always active without selection.** Then each camera's target grip would intercept clicks on the plan and the walls beneath it, and grips would hang on all cameras; that breaks ordinary selection. Alone selection + `Modify` matches the behaviour of wall/section grips and creates no hot spots at other times.
- **Draw the grips in `render::camera_mark`.** They would get into PNG/SVG/PDF/sheets and change the export; grips are an interactive UI part, not a drawing.
- **Change `camera_at` to return target/line.** It would break snapping (the body/name must still give `eye`) and existing tests; a separate function for dragging is needed.
- **Forbid the generic `move` without `end` for the camera.** It would break existing commands, multi-move and tests; the restriction concerns only direct mark dragging.

## 7. Where to look in the code

- **`crates/core/src/render.rs`**
  - `camera_mark` (~10944) — drawing the symbol/line/name; do not change for export.
  - `camera_at` (~10983) — the current hit on the body/lens/name and snapping; do not change.
  - new: `CameraPart`, `CAMERA_NODE_REACH`, `CAMERA_LINE_REACH`, `camera_part_at`; tests next to it (or in `view3d.rs`).
- **`crates/core/src/commands.rs`**
  - `move` in `ALL` (~3597);
  - `move_elements` (~30713), parsing `end` (~30740–30765), the `Section`/`Elevation` branch as an example of separate `end` handling;
  - `transform` for `Element::View3D` (~28261) — the existing move of both points;
  - `camera` (~9969) — why it cannot be used for dragging;
  - `Session`/`Model::check` — validation and rollback.
- **`crates/core/src/model.rs`**
  - `View3D` (~2564), `ViewCamera` (~2619), `camera_ok` (~16763), `camera_level` (~11474), `Model::default_3d` (~11465).
- **`crates/ui-egui/src/canvas.rs`**
  - `const PICK`, `const SNAP`, `const QUICK`, `enum Drag` (~59);
  - `BimApp::snap`/`camera_at` (~2147, ~2185) — do not change the snap behaviour;
  - drag start in `Modify` (~3089–3127), release (~3140–3165);
  - `dragged` (~4117) — the current move snap logic;
  - `ghost`/drawing (~3542, ~1322), `grip_overlay` (~6180) — examples of overlay/grips;
  - `click` (~4140+), double click/context (~3180–3260).
- **`crates/ui-egui/src/tests.rs`**
  - `the_camera_tool_makes_a_perspective_3d_view_from_an_eye_and_a_target` (~2840–2903): currently pulls the mark by the eye and expects the camera to move as a whole — update to a line drag;
  - `a_camera_views_mark_on_the_plan_edits_its_camera_in_properties` (~2905–2971): selection/Properties remain;
  - `a_camera_view_follows_its_mark_dragged_on_the_plan` (~2973–3003): update to a line drag and add node drags;
  - `a_camera_view_in_a_window_of_its_own_follows_its_mark_dragged_on_the_plan` (~3005–3033): the same for the floating window;
  - `crates/ui-egui/src/tests/camera_marks.rs` — visibility/hiding and snapping; check that a hidden camera gives no grips/drag;
  - `crates/ui-egui/src/tests/camera_views.rs` — 3D drawing/picking of the camera.
- **Documentation**
  - `docs/areas/desktop.md`: the paragraph about camera mark dragging (now ~408: "An uncaptured drag..." and ~314 about snapping) — describe the three zones, alone selection, the line as the only way to move both points, and that the body/name do not move;
  - `docs/areas/views-and-graphics.md` (~572–582): the paragraph about the camera mark on the plan — grips, separate eye/target movement, line, `move end`, projection preservation; the export does not change.
  - `crates/ui-egui/CLAUDE.md`: if a separate camera drag/grips module is added (and not only edits to `canvas.rs`), add a line to the module map.

## 8. Acceptance criteria

1. **The `E` node moves only `eye`.** For one selected camera on its level's plan in `Modify`, the grips `E` (square) and `T` (circle) are visible. Dragging `E` changes `eye.x`, `eye.y`, but not `target` (none of the three coordinates) and not `eye.z`; the camera turns towards the previous `target`. After release the model has exactly one change, one Undo step.
2. **The `T` node moves only `target`.** Dragging `T` changes `target.x`, `target.y`, but not `eye` or `target.z`; the camera symbol stays in place, the line/direction change. One Undo step.
3. **The line moves both points.** Dragging at any point of the `E–T` segment outside the node zones (within 5 px) shifts `eye` and `target` by the same `(dx, dy)`; the difference `target − eye` in `x, y` and both heights are preserved; the mark is translated parallel. One Undo step.
4. **The body/name do not move.** A drag started on the body, lens or name (outside the grips/line) changes neither `eye`/`target` nor creates a history step, for a selected or unselected camera; it starts neither a selection box nor a pan. Clicking them still selects the camera, a double click opens the view, a right press opens the menu.
5. **Grips only in the right state.** Grips and line highlighting are visible only for a camera in alone selection in `Modify` on its plan and when visible; when the selection is cleared, a second element is selected, the camera is hidden, another tool or another plan is entered, the grips disappear and dragging them does not work. A hidden camera is not changed by a drag at the old place.
6. **Capture priorities.** A press within 8 px of `E`/`T` captures the corresponding node, not the line; with both nodes in reach — the nearest, on a tie `T`. A press farther than 8 px from the nodes but within 5 px of the inner part of the segment captures the line. A press on the line's continuation beyond `E`/`T` does not capture the line. With several cameras the choice is deterministic (nearest, then lower id).
7. **Heights and level.** No plan drag changes `eye.z`/`target.z` or the camera level (`camera_level(eye.z)`); the mark stays on the same plan. The target may be at another height/level — its `z` is preserved.
8. **The projection is preserved.** After a node or line drag the `View3D` has unchanged `perspective` (`on`, `lens`), `parallel_frame`, `oblique`, `oblique_angle`, `oblique_scale`, `axonometric`, `graphics`, `section_box`, `display`, `work_plane`, `background`, `scope_box`, name, id and GUID. In particular, a parallel camera stays parallel, and the oblique/axonometric view is not reset.
9. **The `move` command.** `move {"ids":[id],"by":[dx,dy],"end":"eye"}` changes only `eye` in the plan; `end:"target"` only `target`; without `end` both points, as before. The responses contain `moved` and, for `end`, `"end":"eye"|"target"`. `move` with `end` for several ids, a non-camera, a `View3D` without a camera or with `dz` returns a clear error with the `move: ` prefix, without changing the model, history or `dirty`. The `move` documentation in `ALL` is updated.
10. **Camera validity.** If `eye` and `target` coincide in 3D (the same `x, y, z`), the command is rejected by `Model::check` with a rollback; the UI does not commit such a position (the last allowed one remains or the drag is not performed). If only the `x, y` projections coincide while `z` differs, the state is valid; the grips overlap, `T` has priority, dragging `T` separates the points.
11. **Snaps and restrictions.** With snaps on, the moved node snaps to ordinary plan targets (e.g. a wall/grid end), but not to its own camera; with `Snaps Off` it is placed at the cursor. `Shift` squares the node position relative to the stationary second point; dragging the line uses the existing offset squaring. Guides/the snap marker are shown as for ordinary grips.
12. **Preview and finishing.** The model does not change during a drag; the screen shows a preview of the mark at the target position (for `E` — the symbol at the new `eye` and the line to the old `target`; for `T` — the symbol in place and the line to the new `target`; for the line — the whole mark shifted). On release one command is executed; with zero/insignificant offset or `quick` the command is not executed. `Escape` cancels the drag without a command and without a trace in the history; a release after `Escape` does not commit.
13. **Undo/Redo and synchronization.** `Undo` after any drag returns the exact original `eye`/`target`; `Redo` repeats it. An open 3D window (active or floating) after the drag shows the new camera/direction and does not overwrite it with the old state; Properties shows the new `Eye`/`Target`.
14. **No export/plan regressions.** `render::plan`, `camera_mark`, `camera_at` and the PNG/SVG/PDF/sheet output are unchanged: grips, highlighting and the preview do not get into `Drawing`; the existing plan snapshot tests do not change. Snapping to the camera (body/lens/name → `eye`) and `camera_at` work as before.
15. **Documentation and tests.** `docs/areas/desktop.md` and `docs/areas/views-and-graphics.md` are updated (and the `ui-egui/CLAUDE.md` map if a new module appears). The mandatory tests from the list below are added and pass; the existing camera, `move`, `camera`, `camera_marks`, `camera_views` tests are green (with the acceptable update of drag tests that used to pull the camera by the eye/body).

### Mandatory core tests

Add to `crates/core/src/commands.rs`/`tests.rs` (or a separate test module registered per the project rules):

- **`move_end_eye_moves_only_the_eye_in_plan_and_keeps_its_height_and_target`**: a camera with different heights; `move {"ids":[id],"by":[1500,-500],"end":"eye"}` → `eye = [old.x+1500, old.y-500, old.z]`, `target` byte-for-byte equal to the previous one, `eye.z`/`target.z` unchanged.
- **`move_end_target_moves_only_the_target_and_keeps_the_eye`**: the same for `target`; `eye` unchanged.
- **`move_end_camera_preserves_projection_and_other_view_fields`**: a camera with `perspective` (`lens: 50`), also checking `parallel_frame`, `oblique`/`axonometric` (or separate cases with `parallel: true` and `oblique`/`axonometric`) — after `move` with `end` all fields except the needed point are equal to the previous ones; for a parallel camera `perspective.on == false`, `lens` preserved.
- **`move_without_end_still_moves_both_camera_points`**: the existing `a_camera_view_moves_on_the_plan_as_a_whole` stays green; add a height-preservation check if needed.
- **`move_end_for_a_camera_refuses_bad_requests`**: several ids; a non-camera (wall); a `View3D` without a camera; `by` with `dz`; an unknown `end` value for the camera; for each — an error with the `move: ` prefix, and the model, history and `dirty` unchanged.
- **`move_end_that_puts_the_eye_on_the_target_is_refused_by_check`**: `eye == target` in 3D after the move → an error, rollback to the previous state.
- **`camera_part_at_finds_eye_target_and_line_with_priority`** (in `render.rs`/`view3d.rs`): points within 8 px of `E`/`T` give `Eye`/`Target`; the middle of the segment — `Line`; a node has priority over the line; the nearest of the nodes; on coincidence — `Target`; a point 5 px from the line but beyond the segment — `None`; a zero line — grips only.
- **`camera_part_at_skips_hidden_and_other_level_cameras`**: hiding via `Look` (category/element) and moving the camera to another level via `eye.z` exclude it from the result; `camera_at` meanwhile keeps the previous behaviour for a visible camera (returns `eye` for the body/name).

### Mandatory UI tests (`ui-egui`)

In `crates/ui-egui/src/tests.rs` and/or `tests/camera_marks.rs`:

- **`dragging_the_eye_grip_moves_only_the_eye`**: the camera is created with `eye=(-1000,3000,1600)`, `target=(4000,3000,1200)`, level 1 plan. Select the camera with a click; make sure the grips are active (e.g. by drawing/`camera_part_at` or via a helper). Pull `E` by a vector in pixels; after `h.run()` `eye` changed in x/y, `eye.z == 1600`, `target == [4000,3000,1200]`; one Undo returns the exact values.
- **`dragging_the_target_grip_moves_only_the_target`**: pull `T`; `target` changed in x/y, `target.z == 1200`, `eye` unchanged; the view direction/line on the plan changed; one Undo.
- **`dragging_the_line_moves_both_camera_points`**: pull an inner point of the line (e.g. 40 % from `E` to `T`, outside the grip zones); after the drag `eye` and `target` are shifted by the same vector, their heights and difference preserved; one Undo. Update the existing `a_camera_view_follows_its_mark_dragged_on_the_plan`, `a_camera_view_in_a_window_of_its_own_follows_its_mark_dragged_on_the_plan` and the test from `the_camera_tool_...` so that the whole move is done by a line drag, not by the eye/body.
- **`dragging_the_camera_body_or_name_moves_nothing`**: a selected camera; drag from a body point (outside the grips, e.g. 10 px behind the eye) and from the name 80 px to the right: `eye` and `target` unchanged, the history did not grow, the selection stayed `[id]`; clicking the body/name still selects the camera; a double click opens the view.
- **`camera_grips_show_only_for_the_alone_selected_camera_in_modify`**: without a selection/with two selected/with a wall selected/in another tool/on another plan the grips are not drawn and a drag does not change the camera; after a single selection in `Modify` they are drawn; hiding the camera (`EH`/`HH` or the `Cameras` category) removes the grips and a drag at the old place does not change the camera; after visibility returns the grips work again.
- **`camera_target_grip_wins_when_points_coincide_and_line_drag_starts_after_separation`**: a camera with `eye=(1000,3000,1600)`, `target=(1000,3000,1200)` (zero line); select it, pull from the common point — `target` moves, `eye` stays; after the line appears, dragging its inner point moves both; check that the drag does not lead to `eye == target` in 3D (if the heights are made equal, the invalid position is not committed).
- **`camera_grip_drag_uses_snaps_and_shift`** (or two tests): dragging `T` to a wall/grid end with snaps on places `target` exactly at that point (x/y), `eye` unchanged; with `Snaps Off` — at the cursor; `Shift` keeps the node on the horizontal/vertical relative to the second point. Check that the camera does not snap to itself.
- **`dragging_camera_grips_works_at_another_zoom_and_view`**: repeat the `E`/`T`/line drag at a different scale (and, if available, view rotation); the grips stay at the `E`/`T` projections, the drag changes only the needed coordinates.
- **`camera_drag_previews_and_escape_cancels`**: during the drag (before release) the model did not change; after `Escape` and release — the command was not executed, `eye`/`target` and the history are as before; the preview disappeared.
- **`camera_point_drag_updates_open_and_floating_3d_views_and_properties`**: after an `E`/`T`/line drag the active and floating 3D views show the new camera/direction (via `field(&h, id, "camera")` and `orbit.camera`), the old state is not written back; Properties shows the new `Eye`/`Target`.
- **`camera_export_and_plan_drawing_are_unchanged_by_grips`**: `render::plan` for a plan with a camera contains no new grip/highlight primitives (compare the count/owners or the existing PNG tests); the grips are visible only in the UI overlay. (At a minimum, do not change the existing `render::plan`/`camera_mark` tests; a test that there are no grips in `Drawing` is desirable.)
- **Regression:** `crates/ui-egui/src/tests/camera_marks.rs`, `camera_views.rs`, the `move`/`camera` tests in `ui-egui/src/tests.rs`, and the `crates/core` `view3d`, `commands`, `render` tests stay green. `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` — per the project rules.

### Manual verification (GUI)

1. Open a plan with a camera; without a selection the grips are not visible; clicking the symbol/name selects the camera — the square `E` and circle `T` appear, the line is highlighted.
2. Pull the `E` square: only the camera moves, the target stays; the line rotates; the heights in Properties did not change; `Ctrl+Z` returns.
3. Pull the `T` circle: the camera symbol stays, the target and line move; `Ctrl+Z`.
4. Pull the middle of the line: both points move, the direction and distance stay; `Ctrl+Z`.
5. Pull the body/name: nothing moves; a click selects, a double click opens the 3D view, a right click shows the menu.
6. Clear the selection/select a wall/switch the tool/hide the camera: the grips disappear; a drag at the old place does not move the camera.
7. Make the camera parallel (`parallel: true`) or axonometric/oblique and pull a node/line: the projection mode is not reset.
8. Open the camera view (as a tab and a floating window), pull a node/line on the plan: the 3D view shows the new position/direction, the old one does not come back; Properties is updated.
9. Check the plan export to PNG/PDF/SVG: the grips and highlight are not printed.

## 9. Limitations, compatibility and notes

- **Format and API.** `ViewCamera`, `View3D`, the project file and `FORMAT` do not change. The only command contract change is additional allowed `end` values (`"eye"`, `"target"`) for `move` on one camera; old calls and responses do not change.
- **Test compatibility.** Tests that used to drag the camera by the eye/body and expected both points to move must be updated to a line drag; this is not a regression but a deliberate UX change per the spec. `move` without `end` and `camera` tests do not change.
- **UI layer.** All capture/movement geometry is in the core (`camera_part_at`, `move end`); the UI only draws the grips/preview and calls the command; `BimApp`/`App` do not edit the model directly. This keeps the UI thin and allows connecting `ui-rune` later.
- **Performance.** `camera_part_at` is called in `Modify` per frame/press and uses the `rare("view3d")` index; the grips are a small number of overlay primitives. Do not allow a full `elements` walk on every mouse-move frame.
- **Language.** Core messages are English, like all commands; UI strings, if needed, go through the existing localization. Documentation in `docs/` is English; this spec is Russian.
- **Risks.** The main edge cases are the coincidence of the `E`/`T` projections, the protection against `eye == target` in 3D, preserving `oblique`/`axonometric`/`parallel` during a drag, and intercepting body/name drags before the generic `Drag::Move`; they are covered by the tests from section 8.
