# SPEC-082. Curtain wall of an arbitrary outline: glazed gables, arches and holes

- **Number:** SPEC-082
- **Date:** 2026-12-13, revision 2026-12-14
- **Status:** to implement; the base part already exists in curtain wall
- **Related documents:** `docs/areas/levels-walls-roofs.md` (Edit Profile), `docs/areas/curtain-walls.md`, `docs/areas/ifc-exchange.md`, `docs/areas/schedules.md`, `docs/areas/desktop.md`
- **Project version current at the time of this revision:** `BIMCraft-082`

## 0. Revision of this edition

The first edition proposed a separate `Glazing` element and `glazing*` commands. That contradicts Revit's behaviour: in Revit a curtain wall is a **wall with the Curtain Wall type**, not a separate category. The 2026-12-14 revision removes `Glazing` and moves the task onto the existing curtain wall model:

- a curtain wall is a `Wall` with a type whose `WallType::curtain` is set;
- the arbitrary outline is `Wall.profile` (Revit Edit Profile), including holes;
- grid, panels, mullions, corners are the existing `CurtainLayout`, `curtain::layout`, `curtain_part`;
- a door/window in a panel is a curtain wall door/window: the family is hosted in a curtain wall cell and fills the panel (T1);
- schedules, tags, IFC, rooms — as for a wall, because it is a wall.

The separate `Glazing` element, its commands, the Glazing button and the separate `glazing` type are excluded from the task.

## 1. Task

A curtain wall of an arbitrary outline is needed: a triangular gable, a trapezoid, a polygon, an outline with holes. It must behave like a Revit curtain wall:

1. It is an element of the "wall" category, not a set of overlaid shapes.
2. The outline is arbitrary: rectangle, triangle, trapezoid, polygon, holes; in v2 — arcs.
3. The mullion and panel grid fills the outline; panels on slanted edges are triangles and trapezoids.
4. A real door or window can be placed in a panel.
5. The curtain wall bounds a room along its line.
6. The wall schedule and the panel/mullion schedule, tags, IFC are standard.

Reference case: a house with a gable roof.

- gable 8400 mm wide, from floor to ridge 5941 mm, to eaves 3000 mm;
- the gable wall is a **curtain wall** attached at the top to the roof slopes (`attach_top`);
- glazing from floor to ridge, vertical mullions, a frame along the slopes;
- at the bottom — a door to the terrace, placed in a panel.

## 2. What already exists and what is missing

| Capability | Where | State |
|---|---|---|
| Wall with the Curtain Wall type | `WallType.curtain`, `curtain.rs` | exists |
| Wall profile (outline and holes) | `Wall.profile`, `walls/profile.rs`, `modify {profile}` | exists |
| Profile of an attached curtain wall | `Model::check` allows it when the type is curtain | exists |
| Grid cut by the profile and the attached top | `curtain/shaped.rs`, `Region` | exists |
| Grid: segments, fit, rotation, offset | `CurtainLayout`, `Direction`, `type` | exists |
| Manual grid lines, segments | `curtain_grid`, `CurtainEdits` | exists |
| Panels, mullions, corners, replacing a panel with a wall | `curtain_part`, `curtain_panel_wall` | exists |
| Curtain wall door/window in a panel (T1) | `Opening.cell`, `door`/`window`, `CurtainEdits.openings` | **implemented** |
| Edit Profile in the UI | `profile.rs`, `sketch::Of::Profile` | exists |
| Curtain Grid / Add-Remove Segments in the UI | `curtain.rs`, `Tool::CurtainGrid` | exists |
| Panel/mullion schedules | `schedule` category `curtainpanel`, `mullion` | exists |
| IFC `IfcCurtainWall`, `IfcPlate`, `IfcMember` | `ifc.rs::curtain_wall` | exists |
| Rooms | a wall bounds a room | exists |

What is missing and what this task adds:

1. **Curtain wall door/window in a panel (T1).** A door/window is placed in a curtain wall cell, the panel is removed, and the family stretches over the whole cell. This is a separate branch from the panel wall; the panel wall is chosen in Type by the `Wall` item and then a wall type, with no separate button, and gets a button returning it to Glazed.
2. **A clear path for creating a curtain wall.** A separate Curtain Wall button is not needed: Wall + Curtain Wall type in the Type Selector. In the ribbon the button stays hidden, as it already was.
3. **Documentation and acceptance criteria** for the curtain wall model, without a separate `Glazing`.

## 3. Key decisions

### 3.1. A curtain wall is a Curtain Wall wall

- Category — `wall`; schedule — the wall schedule; panels and mullions — their own `curtainpanel`/`mullion` rows.
- The curtain wall bounds a room, takes part in joins and phases like a wall.
- IFC — `IfcCurtainWall` with `IfcPlate` panels and `IfcMember` mullions.
- Thickness comes from the type's panels and mullions (`curtain::sync`), not from the wall's layers.

### 3.2. The outline is the wall profile

- `Wall.profile: Vec<Vec<P2>>` — the outline and holes in the `[along, up]` axes from the wall's start and its base.
- Edited by `modify {id, profile}` or Edit Profile in the UI.
- The profile must start at the base, run from the start to the end of the wall and not cross itself; holes lie inside and do not touch.
- For a curtain wall the profile is allowed together with `attach_top`/`attach_base`: an attached top cuts the profile, and the excess is trimmed.
- The grid fills the area "profile minus what is above the attached top / below the base".

### 3.3. Grid and panels

- The grid is `CurtainLayout`: columns/rows as segments, `Fit`, `Justify`, rotation, offset.
- Manual lines and segments — `curtain_grid`; removal — `curtain_part`/Delete.
- A panel on a slanted edge is cut by the region: a triangle or a trapezoid.
- **Typical Panel** (`CurtainLayout.default_panel`) — the type's typical panel: it sets every existing panel and remains what a new panel gets when the wall is stretched or a grid line is added. `As Pattern` clears the typical panel and leaves the `panels` matrix. Choosing a panel type in Typical Panel writes both `default_panel` and every cell of `panels`; an edit of an individual panel (`curtain_part`) wins over the typical one. A new Curtain Panel type created from the Project Browser inherits the thickness, offset and material of the first type of the family.
- Frame along the outline — `borders`; the joint at a vertex — a mitre (`Join::Mitre`).
- Minimum panel — the type's `min_panel`.

### 3.4. Curtain wall door/window in a panel (T1)

- The door/window is hosted **in a curtain wall cell**, not in a panel wall.
- The cell loses its panel: its column and row are written to `CurtainEdits.openings`; the panel is not drawn.
- The door/window family is placed in the curtain wall's plane and stretched over the whole clear opening of the cell:
  - `Width` = the clear width;
  - `Height` = the clear height;
  - the sill / bottom — the bottom of the cell.
- When the grid changes, the size and position are recalculated (`opening_dims`, `opening_placement`).
- Deleting the door/window gives the panel back, always `Glazed`.
- Triangular/slanted cells: a separate family shaped for the form is needed; a rectangular family is not placed in such a cell (refused).
- UI: Door/Window with a click on a panel in plan or 3D creates a T1 opening straight away; the family comes from the Type Selector / the project default.
- A command without `column`/`row` but with `wall` and `at` finds the cell by the point itself; `column` and `row` can be given explicitly. One cell holds one opening.
- In the Properties of the selected panel:
  - Type: Glazed / Spandrel / … / Openings;
  - when Type = Openings, an Opening appears: Empty / Door: … / Window: …;
  - choosing a door/window places a T1 opening, choosing Empty gives the panel back.
- v1 limitation: one opening per cell; merged panels are not supported; there is no panel above the door.

### 3.5. Rooms

- A curtain wall bounds a room along its line, like any wall.
- The profile and an opening do not break the room's boundary: the room is counted along the wall's line.

## 4. Data model

There are no new elements. The following is used:

```rust
pub struct Wall {
    pub type_name: String,      // a type with WallType.curtain = Some(CurtainLayout)
    pub level: Guid,
    pub start: P2,
    pub end: P2,
    pub attach_top: Option<Guid>,
    pub profile: Vec<Vec<P2>>,  // outline and holes
    // …
}

pub struct WallType {
    pub thickness: f64,
    pub layers: Vec<Layer>,
    pub curtain: Option<CurtainLayout>,
    // …
}

pub struct CurtainLayout {
    pub panels: Vec<Vec<Option<String>>>,
    /// The typical panel: every cell without a panel of its own, and every new cell.
    pub default_panel: Option<String>,
    // …
}

pub struct PanelCell { pub column: i64, pub row: i64 }
pub struct Opening {
    // …
    /// The curtain wall cell the door/window fills; there is no panel in it.
    pub cell: Option<PanelCell>,
}
pub struct CurtainEdits {
    /// The cells filled by doors/windows; kept, as `walled` is, so a layout doesn't look through the model.
    pub openings: Vec<(i64, i64)>,
}
```

`Model::check` already checks:

- the type exists;
- the profile is simple, starts at the base, runs from the start to the end, and its bottom is at 0;
- for a curtain wall the profile is allowed together with an attachment;
- the grid and panels are valid.

Project format 23: `Opening.cell`, `CurtainEdits.openings` and `CurtainLayout.default_panel` are new fields with `serde(default)`; a format-22 file is read as is, a format-23 file is rejected by an older build. No migration is needed. Format 22 in `main` is title block families; this PR builds on top of it and takes 23.

## 5. Commands

There are no new commands. The existing ones are used:

- `wall {points, type: "Curtain Wall", attach_top?, …}` — create a curtain wall.
- `modify {id, profile}` — the outline and holes; `profile: []` — reset.
- `curtain_grid`, `curtain_part`, `curtain_parts` — the grid and parts.
- `curtain_panel_wall` — a panel wall; chosen in the UI through Type: Wall and Wall Type.
- `curtain_panel_restore {id}` — return the panel to `Glazed`; accepts both a panel wall and a door/window with `cell`.
- `type {category: "curtainpanel"|"mullion"|"cornermullion", name, …}` — create/edit a panel or mullion type; from the UI — New Type in the type's context menu.
- `Opening.cell` — a door/window in a cell; the family's `Width`/`Height` from the cell.
- `door` / `window` — T1: `wall` + `column` + `row` (or `at`) + `family` + `type`; the panel is replaced by the family.
- `type {category: "wall", curtain: …}` — the curtain wall type.
- `schedule {category: "wall"}` and `schedule {category: "curtainpanel"}` — schedules.
- `tag` — a tag.

## 6. Interface

### 6.1. Creation

1. **Build > Wall**.
2. In the Type Selector choose the **Curtain Wall** type (or a curtain type of your own).
3. Draw the wall along the gable line.
4. If needed, attach the top to the roof: **Attach Top/Base**.

A separate Curtain Wall button is not needed: it is the same Wall tool, differing only in its type.

### 6.2. Outline

1. Select the curtain wall.
2. **Edit Profile** in Properties/Mode.
3. In 3D or a section/elevation, draw the outline and holes.
4. **Finish Edit Mode** — `modify {profile}` is applied.
5. **Reset Profile** — give the rectangle back.

In plan Edit Profile is unavailable: a view looking at the wall is needed; the UI offers **Go To View**.

### 6.3. Grid and panels

- **Curtain Grid** — place a grid line.
- **Add/Remove Segments** — turn a segment on/off.
- **Edit Pattern** — the grid type: segments, fit, alignment, rotation; **Typical Panel** — the typical panel for all panels and for new ones.
- Tab — select a panel, mullion, frame; Properties — the type of the part.
- **Type: Wall** — a panel wall instead of the panel; after choosing, a second list **Wall Type** appears with ordinary wall types. There is no separate Replace with Wall button in Properties.
- **New Type** — in the right-click context menu on a type in the Project Browser (Generic Panel, Rectangular Mullion, Corner Mullion); the new type inherits the existing type's values.
- **Typical Panel** — in Edit Pattern: the typical panel for all panels and for new ones; `As Pattern` clears the typical panel.

### 6.4. Door/window in a panel

- **Door** or **Window**.
- Click a curtain wall panel in plan or 3D.
- The panel is removed, the door/window family fills the cell; the element is selected.
- Or Tab on the panel → Type: **Openings** → Opening: Door/Window; in Properties.
- **Empty** in the Opening list gives the panel back as `Glazed`.
- For a **door/window in a panel** and for a panel wall (selected with Type: `Wall` and its type), there is a **Restore Panel** button under the Type Selector that returns `Glazed`.
- If it does not fit — a status with the reason.

## 7. Graphics

- Plan: the wall is cut by the plan, panels and mullions as in a curtain wall (`curtain_plan`); slanted/triangular panels are visible in section and 3D.
- Section/elevation: the profile outline, mullions, panels; the door/window as usual.
- 3D: panels as plates, mullions as solids; material and transparency from the panel/mullion types.
- Hiding: hiding the Wall category hides the whole curtain wall; hiding `curtainpanel`/`mullion` hides the panels/mullions.
- Object Styles: `curtainpanel`, `mullion` already exist.

## 8. IFC

- The curtain wall is `IfcCurtainWall`, panels are `IfcPlate`, mullions are `IfcMember` (the existing `curtain_wall`).
- A door/window in a panel is a standard `IfcDoor`/`IfcWindow` standing in the curtain wall's plane and aggregated in the `IfcCurtainWall`; without `IfcOpeningElement` and `IfcRelVoidsElement`, because there is no panel or wall behind it.
- GUIDs are stable, as for walls; a copy gets a new GUID.

## 9. Schedules, parameters, tags

- `schedule {category: "wall"}`: Length, Height, Area, Thickness (for a curtain wall, the assembly's thickness), Level.
- `schedule {category: "curtainpanel"}`: Type, Width, Height, Area, Wall.
- `schedule {category: "mullion"}`: Type, Length, Wall.
- Project parameters — as for walls.
- `tag` — the curtain wall's tag.

## 10. Copying, groups, transformations

- A curtain wall is an ordinary wall: `copy`, `move`, `rotate`, `mirror`, `align`, `scale` work as for a wall.
- The profile and grid follow the wall.
- A panel wall and a door/window are copied as a wall and an opening.
- Undo/Redo — one step per command.

## 11. i18n

No new strings, except the hint for a door/window in a panel:

- "Click a panel of the curtain wall to put the opening in." — "Кликните панель витража, чтобы поставить проём".

## 12. Acceptance criteria

1. A gable 8400 × 5941, to eaves 3000, `attach_top` 35°: a curtain wall with a profile is built by **Wall + Edit Profile** without manual geometry.
2. In section 1-1 at the gable there are panels, mullions and a frame along the outline; there is no wall behind the glass; the room is visible through.
3. The grid and panels are cut by the profile; a panel on a slope is a triangle/trapezoid.
4. `schedule {category: "curtainpanel"}` gives panels with an area; the total panel area matches the outline within ±1%.
5. The room at a glazed gable is bounded by the wall; its area does not change with the profile.
6. A door/window placed by a click in a panel are real elements in a curtain wall cell, fill the panel completely, and are visible in plan, section, 3D, schedules and IFC; **Restore Panel** returns the panel as `Glazed`.
7. IFC: `IfcCurtainWall`, `IfcPlate`, `IfcMember`, `IfcDoor`/`IfcWindow`; IfcOpenShell `express_rules=True` without errors.
8. Edit Profile is available for a curtain wall with `attach_top`; the attached top cuts the outline.
9. Copy, rotate, mirror and move keep the profile and grid.
10. All actions are available through the existing commands; there are no separate `glazing*`.
11. In a panel's Properties there is no separate `Replace with Wall` button; a panel wall is chosen by the `Wall` item in the Type list and then by its type in the Wall Type list.
12. A curtain wall type has a Typical Panel; once it is assigned, stretching the wall and new grid lines create panels of that type.
13. New Type in the type's context menu creates a new Curtain Panel/Mullion with the thickness and material of the existing type.
14. Restore Panel returns Glazed both for a door/window in a panel and for a panel wall.

## 13. v1 non-goals

- Arcs in the outline — v2.
- Fan/radial layout — v2.
- An automatic panel above a door — v2.
- Importing complex curtain walls from IFC/RVT — v1.5.
- Thermal engineering, wind calculation, glazing unit layout — none.

## 14. What is implemented in this task

- The separate `Glazing` element, the `glazing*` commands, the separate button and the type are removed from the task and the code.
- A curtain wall is a curtain wall: Wall + Curtain Wall type, the outline — Edit Profile.
- T1: a door/window in a curtain wall cell, the panel is removed, the family is stretched; a click in plan and 3D.
- The panel's Type Selector: Glazed/Spandrel/Openings/Wall; Openings gives the Opening list (Empty/Door/Window), Wall — the Wall Type list; Empty gives the panel back, Wall Type creates a panel wall.
- A door/window in a panel: the `Restore Panel` button right under the Type Selector.
- A panel wall: chosen in Type by the `Wall` item, then Wall Type (there is no separate button); it has the same `Restore Panel`.
- The Curtain Wall button stays hidden: the type is chosen in the Type Selector, as it already was.
- New Type: the type's context menu; the new type inherits the existing type's thickness, offset and material; the empty 0 mm dialog is no longer created.
- Typical Panel: `CurtainLayout.default_panel`; sets every existing and new panel; `As Pattern` clears it.
- Restore Panel: a shared button under the Type Selector for a door/window in a panel and for a panel wall.
- IFC: panel doors/windows are written inside `IfcCurtainWall`.
- Format 23 (on top of the title block families of format 22 from `main`).
- Documentation: `docs/areas/curtain-walls.md`, this file.

## 15. Test plan

1. `a_gable_curtain_wall_with_a_profile_is_cut_by_its_attached_top` — a curtain wall 8400 × 6000, a gable profile, attach_top 35°; the grid and panels do not go outside the outline.
2. `panels_on_a_diagonal_edge_are_triangles_or_trapezoids_with_the_region_area`.
3. `a_door_in_a_curtain_panel_fills_its_cell_and_leaves_no_panel` — T1: the panel disappears, the family gets the cell's width/height.
3a. `a_panel_opening_is_written_as_an_ifc_door_in_the_curtain_wall` — IFC.
3b. `a_door_in_a_panel_goes_back_to_glazed_by_restore_panel` — the button/command.
3c. A panel wall is chosen in Type by the `Wall` item and the Wall Type list; there is no separate button in Properties.
3d. `a_typical_panel_is_given_to_new_panels_when_the_wall_grows` — the typical panel and stretching the wall.
3e. `a_wall_in_a_panel_goes_back_to_glazed_by_restore_panel` — Restore Panel for a panel wall.
3f. `a_panel_opening_outside_a_curtain_wall_is_refused` — an opening only in a curtain wall cell.
4. `a_window_in_a_panel_takes_its_family_and_sill_from_the_cell`.
5. `the_room_at_a_glazed_gable_keeps_its_area_with_a_profile`.
6. `ifc_exports_a_profiled_curtain_wall_with_plates_members_and_a_panel_door`.
7. `copy_move_and_mirror_keep_the_profile_and_grid`.
8. `curtain_part_and_curtain_grid_edit_the_profiled_wall`.

Tests go through `Session::execute` and UI kittest, like the existing `curtain_shape_tests.rs` and `tests/curtain.rs`.

## 16. Risks

- A profile on an attached curtain wall is already allowed, but a profile on an **ordinary** attached wall is still forbidden. That is not needed for a curtain wall.
- Triangular cells need a separate family; a rectangular family is not placed.
- Merged panels and several openings in one cell are outside v1.
- Framing (`frame`, `timber_framing`) does not go around a panel opening: v1 does not recalculate it.
- Copying a curtain wall with T1 openings carries `CurtainEdits.openings`, but the `Door`/`Window` elements themselves are not created by the copy: a copy with openings must be checked separately; this is a v1 limitation for now.

## 17. Definition of Done

- A curtain wall is created as a curtain wall, the outline — Edit Profile.
- A door/window in a panel works from the UI in plan and 3D.
- Schedules and IFC are standard for a curtain wall.
- `docs/areas/curtain-walls.md` describes a curtain wall as a curtain wall.
- The tests of section 15.
- There is no separate `Glazing` and no Glazing button.

## 18. Side changes outside the curtain wall

In the same branch, a separate commit fixes the interface drawing on graphics cards reachable only through OpenGL (NVC1): wgpu's OpenGL backend drew the menu letters with "someone else's" glyphs. `software::choose` now picks the processor for the interface when every hardware adapter is OpenGL. This does not concern the curtain wall's geometry, but it is part of the PR branch.
