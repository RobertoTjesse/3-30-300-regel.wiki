# Known issues

## Open

| Issue | Status |
|---|---|
| [#1 Tree status](https://github.com/RobertoTjesse/3-30-300-regel/issues/1) | 21% of the counted trees are marked "disappeared, small tree" in the source register (`current_st`), 3% "not seen once". All statuses count now; whether to exclude them is open. |
| The 30: missing values | An FME bug (2023 codes looked up in the 2022 CBS map), not missing crown data. Fixed by the planned open-source version. See [[The 30 - canopy cover]]. |
| The 30: double counting | A crown across a buurt boundary counts fully in both buurten. |
| The 300: 300 m² threshold | Far below the WHO's 1 ha; results are more favourable than under the strict norm. |

## Caveats of the 3

- **Eye height at street level only.** The view from higher floors is not computed; residents of flats often see more (or other) trees.
- **Only trees within 30 m count.** A row of trees across a wide canal is visible, but falls outside the rule as measured here.
- **Everything in the surface model blocks the view**: hedges, fences, bus shelters, other trees' crowns. A dense 2 m hedge counts as a wall.
- **Time difference.** Surface model and trees are from 2020-2022, homes from 2026; new-build homes (3-5%) are shown with the old surroundings.
- **No point classification** in the surface model: a power line can be mistaken for a crown; the height check catches most of these.
- A value of `0` in a viewshed raster means "no tree within 30 m", not "no data"; no NoData value is set on purpose.

## Resolved

- **2026-10-01**: [#2 ArcGIS comparison](https://github.com/RobertoTjesse/3-30-300-regel/issues/2) closed. The benchmark saw more trees because its observer sat at 2 x RASTERVALU; with the same DEM and observers ArcGIS and GDAL agree. See [[Validation against ArcGIS]].
- **2026-09-07**: 12 of 52 municipality DEMs were mostly exactly 0 without a NoData flag (a flat surface, so the viewshed saw everything). Re-exported from the SDE source (`indicator_3_bomen/sde_reexport/`).
- **2026-09-08 / 09-27**: NoData in the DEM was read as real terrain by `ViewshedGenerate` (phantom cliffs). Stage 1 now fills every tile.
- **2026-09-27**: `observerHeight` is added to the DEM value at the observer's pixel; it was passed as an absolute height, placing observers 1.4-2x too high. Fixed and all municipalities rerun.
- **2026-09-27**: the tree height check used absolute NAP heights, rejecting ordinary trees in polders and dunes. It now uses the height above local ground.
