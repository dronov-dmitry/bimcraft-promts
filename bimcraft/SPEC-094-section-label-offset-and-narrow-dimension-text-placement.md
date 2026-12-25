# SPEC-094. Section label offset and automatic placement of narrow dimension text

- **Number:** SPEC-094
- **Date:** 2026-12-18
- **Status:** draft, implementation required
- **Source:** Issue #907 (vitorrodriguez, 17.12.2026), item 3: "Section label / narrow dimension text placement"
- **Base version:** BIMCraft 1.0.0-pre.1 (the issue was filed against 0.12.0)
- **Task type:** view rendering + annotation placement

## 1. The problem

Two related defects in sheet drafting:

1. **Section callout labels** cannot be offset so that they do not cross neighbouring grid lines. The label is drawn rigidly by a formula with no possibility of an inset.
2. **Narrow dimensions** (e.g. `350 mm` at 1:100 scale) do not automatically move outside the witness lines — the text stays between the witness lines and overlaps them or goes beyond the readable field.

The fix is absent in `1.0.0-pre.1`. No relevant work was found.

## 2. Goals

1. Add an optional offset for section labels (cut callout labels), so the label can be shifted away from the grid or other annotations.
2. Add automatic moving of narrow dimension text outside the outer witness line when the text does not fit between the witness lines at the current scale.
3. The default behaviour does not change — old sheets and dimensions are drawn as before.
4. The settings apply in section/elevation views and on sheets.

## 3. Non-goals

- Do not change the dimension associativity logic (it already works, see the REV01 test in the issue).
- Do not add full manual dragging of every dimension (possible later).
- Do not change DWG/DXF export (PDF/sheet only).

## 4. Data and commands

- The `section` / `elevation` command accepts an optional field for the label offset (e.g. `label_offset` or an offset in mm).
- The `dimension` command gets the logic of automatically moving the text outside the witness line when there is not enough room; an optional flag controlling this behaviour.
- View rendering takes the offset into account when computing the label position and the footprint on the sheet.
- On PDF export the offset and the text auto-move are preserved.

## 5. Acceptance criteria

| #   | Action                                                                      | Expectation                                                      |
| --- | --------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| 1   | `section {..., "label_offset": [5, 0]}`                                     | The section label is shifted 5 mm to the right, does not cross a grid line |
| 2   | A `350 mm` dimension at 1:100 scale, the text does not fit between the witness lines | The text is automatically moved outside the outer witness line |
| 3   | A dimension without the new options                                         | The text is placed as before (between the witness lines)          |
| 4   | A section label without `label_offset`                                      | The label position as in 0.12/1.0.0-pre.1                         |

## 6. Related tasks

- #907 — the original issue
- SPEC-092 (viewport title) — a related topic of view drafting on sheets, there is a local branch `BIMCraft-092` / PR #890

## 7. Addition: manual dragging of dimension text and the leader line

### 7.1. Essence

The automatic move of narrow text and ordinary dimensions must let the user manually put the dimension text
anywhere. As in Revit, the text is grabbed with the mouse and dragged; when the text is carried far enough
from the centre of the dimension chain (the segment on the dimension line), a leader line is drawn from the
segment centre to the text.

### 7.2. Behaviour

1. **Any dimension** (aligned, linear, angular, radial, diameter, arc length; continuous, baseline, ordinate;
   ordinary and with automatically moved narrow text) has a manual text position for each segment.
2. In a plan, section or elevation, with the **Modify** tool the dimension text can be **grabbed with the mouse and dragged anywhere**:
   - dragging works both for a selected dimension (by its number in the overlay) and for an unselected one (pressing
     on the number immediately selects the dimension and starts dragging);
   - while dragging the number follows the cursor; on button release one undo step is saved;
   - an ordinary click on the number of a continuous aligned/linear dimension still opens the length input
     field rather than starting a drag.
3. The manual offset is stored on the segment (`SegmentText::offset`) in **model mm in the view plane** relative
   to the natural text position (the segment centre on the dimension line plus the standard text offset from
   the line). With a manual offset the automatic move of narrow text is not applied to that segment — the text
   stays where it was put (including when it was put exactly at the natural place: `offset: [0, 0]`).
4. The `dimension_text` command accepts `offset: [dx, dy]` (together with `segment`) to set a manual offset and
   `offset: null` to reset to the automatic position.
5. **Leader line**: if the text centre is farther than a threshold from the centre of its segment on the
   dimension line (`text_offset + 1.5 * text_size` mm on paper, in the model — via the view scale), a line is
   drawn from the segment centre to the edge of the text block. The leader is drawn:
   - for manually dragged text;
   - for automatically moved narrow text, if it ended up farther than the threshold;
   - in plans, in sections/elevations, on sheets and in PDF (the same `render/dimensions.rs` drawing).
6. Highlighting/overlay of selected dimension numbers and double-click editing use the actual text position
   taking the automatic move and the manual offset into account.
7. Without a manual offset and within the threshold the drawing does not change: no leader appears, old
   dimensions and sheets look as before.

### 7.3. Acceptance criteria of the addition

| # | Action                                                                    | Expectation                                                              |
| - | ------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| 5 | Select a dimension, grab its number with the mouse and drag it 1000 mm up | The number moved; the manual offset is saved; undo returns it back       |
| 6 | Drag the number of an unselected dimension                                 | The dimension is selected, the number follows the cursor and stays in the new place |
| 7 | Carry the number far from the dimension line                              | A leader line is drawn from the centre of the dimension chain segment to the text edge |
| 8 | Slightly shift the number (within the threshold)                          | No leader is drawn                                                       |
| 9 | A narrow dimension with automatically moved text                          | The text is outside the witness line; if it is farther than the threshold — there is a leader |
| 10 | `dimension_text {id, segment, offset: null}`                              | The manual offset is reset, the text returned to the automatic position  |
| 11 | A dimension/sheet without a manual offset                                 | Drawing and leaders as before                                            |
