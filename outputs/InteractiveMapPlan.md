# Interactive California Housing Explorer: Plan

**Status:** reviewed and approved on 2027-01-01, before implementation.

## 1. Goal and scope

Build the explorer described in Section 7.8 of `assignment7.ipynb`: a clipped
price heatmap over the California outline, with two range filters, click
details, a status line and Reset.

All Python stays in the notebook. Only these cells change:

- **Calculation function cell:** `summarize_cells` and numerical helpers
- **Interface cell:** `launch_explorer` and its callbacks
- **New cells after the launch cell:** checks and PNG export

## 2. Data facts (checked against `california_housing.csv`)

| Fact | Value | Consequence |
|---|---|---|
| Rows, missing values | 20,640, none | No cleaning needed |
| `HouseAge` | 1 to 52 | Slider step 1 |
| `MedInc` | 0.4999 to 15.0001 | Slider must reach the exact endpoints |
| `MedHouseVal` | 0.14999 to 5.00001 | Fixed colour scale: USD 14,999 to 500,001 |
| Rows at the maximum value | 965 | Prices look capped, so top medians may be understated |
| Rows outside the grid | 0 | All rows are shown by default |
| Nonempty cells by default | 518 | 160 of them contain only one block group |
| HouseAge 20–40 and MedInc 3–6 | 5,775 rows, 250 cells | Expected result for the filtered PNG |

## 3. Calculation: `summarize_cells`

- Filter with `>= low` and `<= high` on both columns, combined with AND.
  `None` means no filter.
- `ix = floor((Longitude + 125) / cell_size)` and
  `iy = floor((Latitude - 32) / cell_size)`. This makes lower edges inclusive
  and upper edges exclusive.
- Drop rows outside `[-125, -114) x [32, 42.5)`.
- Group by `(ix, iy)`, then return `ix`, `iy`, `n` and
  `median_usd` (median of `MedHouseVal` x 100,000).
- An empty selection returns an empty frame with the same four columns.
- Never write to `frame`.

## 4. Interface: `launch_explorer`

**Map**
- Use the `widget` backend and `draw_california(ax)`.
- Draw a 42 x 44 array with `pcolormesh`, with empty cells masked, and clip it
  to the returned land patch. The outline stays on top.
- Set the colour limits once from the full dataset. Label the bar
  "Median house value (USD)".

**Controls**
- Matplotlib `RangeSlider` for `HouseAge` (years) and `MedInc` (original units,
  tens of thousands of USD), plus a Reset `Button`.
- A filter change updates the existing mesh and text. It does not create a new
  figure.

**Click details**
- Nonempty cell: show longitude and latitude bounds, median in USD and `n`, and
  highlight the cell.
- Empty cell: show its bounds and "no data for current filters".
- Outside the grid: clear the selection and say so.
- Clicks on sliders, the button or the colour bar do not count as map clicks.

**Status and Reset**
- Show "Selected: N of 20,640 block groups", or a clear message when N is 0.
- Reset restores both sliders, the full map view and a cleared selection.

**Lifetime**
- Return an object holding the figure, sliders, button and callbacks, so they
  are not garbage-collected.

## 5. Decisions to review

1. **Controls:** Matplotlib widgets, not ipywidgets, so everything is in one
   figure.
2. **Clicks while pan or zoom is active:** ignored, so dragging does not select
   a cell.
3. **Selection after a filter change:** kept, with details recalculated.
4. **Coastal cells:** clicks are matched to the grid cell, not the land outline.
   Clicking the sea part of a coastal cell still shows its data.

## 6. Implementation order

1. `summarize_cells` and its checks
2. Static map with fixed colour scale
3. Sliders and status line
4. Click details and Reset
5. PNG export, then a full restart and run

## 7. Checks

**Automatic**
- Small hand-made frame: lower and upper cell edges, inclusive filter endpoints,
  AND logic, a known median, and points outside the grid
- Empty selection returns the right columns without an exception
- Input frame is identical before and after
- Full data: `n` sums to 20,640 across 518 cells
- Filtered data: `n` sums to 5,775 across 250 cells
- Colour limits are unchanged after filtering

**By hand in the live notebook**
- Both sliders, including an empty selection
- Clicks on a filled cell, an empty cell and outside the grid
- Details refresh after a filter change
- Pan, zoom, then Reset

## 8. Deliverables

- `assignment7.ipynb`, restarted and run from top to bottom
- `outputs/map_default.png`: all rows, median
- `outputs/map_filtered.png`: HouseAge 20–40, MedInc 3–6, median
- This file, with a summary appended below the unchanged plan

## 9. Risks

- The outline is coarse, so clipping may hide part or all of a coastal cell that
  has data. Check for fully hidden cells and report any as a limitation.
- Redrawing on every slider movement may lag. If it does, reduce redraw work
  without changing behaviour.
- The live controls need a running kernel. The saved notebook alone is not
  interactive.

---

# Implementation summary (added 2027-01-01)

The plan above is unchanged except for its status line.

## Changes

- Calculation cell: `summarize_cells` plus the helpers `cell_index`,
  `cell_bounds` and `cells_to_grid`.
- Interface cell: `launch_explorer`, using Matplotlib `RangeSlider` and `Button`.
- Two new cells at the end: calculation checks and PNG export.

## Checks performed

The full notebook was run top to bottom in a fresh kernel, on a copy, without
errors.

- **Calculation:** all automatic checks in section 7 passed, including
  20,640 rows in 518 cells by default and 5,775 rows in 250 cells when filtered.
- **Interface, with simulated mouse events and slider values set in code:**
  filled, empty and outside clicks; details refreshing after a filter change;
  an empty selection; clicks ignored while pan is active; Reset restoring
  filters, view and selection.
- **Snapshots:** both PNG files were inspected visually.

Tried by hand: both sliders, clicking filled and empty cells, zoom, Reset.

## Remaining limitations

- Three cells with data (5 block groups in total) lie entirely outside the
  coarse outline, so they are not visible. They can still be clicked. Their
  lower-left corners are (-124.50, 41.75), (-118.75, 33.75) and (-118.00, 33.25).
- 965 block groups share the maximum value, so high medians may be understated.
- 160 of the 518 default cells contain only one block group.
- The controls need a running Python kernel.

## Follow-up change

- The homework cells now load the data and include a copy of `draw_california`,
  so they run without the earlier sections. The export cell starts the explorer
  if the launch cell was skipped.
- Checked in fresh kernels: homework cells only, launch cell skipped, and the
  full notebook all ran without errors.
