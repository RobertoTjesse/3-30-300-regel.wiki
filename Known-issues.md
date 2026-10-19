# Known issues

## Open

| Issue | Status |
|---|---|
| The 30: land cover legend | Classes 7 (building) and 8 (bridge over water) were identified on the data; 5, 6 and 9 are not confirmed. Only 1, 8 and 9 are left out as not land. |
| The 300: 300 m² threshold | Far below the WHO's 1 ha, so results are more favourable than under the strict norm. |
| The 300: public access | Not checked per site, beyond leaving out duck decoys and private paths. Cemeteries close at night, and some allotments are locked. |
| The 300: green without an entrance | 1,063 green areas in the province (1.7% of the green) get no entrance: mostly nature islets left by the water cut, and about 230 parks, allotments and cemeteries where the nearest street is just too far. [#3](https://github.com/RobertoTjesse/3-30-300-regel/issues/3) |

## Caveats of the 3

- Eye height is at street level only. The view from higher floors is not computed, and residents of flats often see more (or other) trees.
- Only trees within 30 m count. A row of trees across a wide canal is visible, but falls outside the rule as measured here.
- Everything in the surface model blocks the view, including hedges, fences, bus shelters and other trees' crowns. A dense 2 m hedge counts as a wall.
- The surface model and trees are from 2020-2022 and the homes from 2026, so new-build homes (3-5%) appear in their old surroundings.
- The surface model has no point classification. A power line can be mistaken for a crown; the height check catches most of these.
- A value of `0` in a viewshed raster means "no tree within 30 m", not "no data". No NoData value is set on purpose.
- DEMs must be floating point. `01_tile_dem.py` stops on integer or scaled DEMs; an Int32 export once truncated the heights to whole metres.
- Some large DEMs (Rotterdam, for example) are stored in strips rather than tiles, so stage 1's windowed reads pull more data off disk than needed.

## Caveats of the 30

- The zone is 500 m from the facade. A few trees in the street or the garden do not reach 30% of at least 78 ha, so mostly homes at a wood, a large park or an estate do.
- The zone crosses buurt, gemeente and provincial boundaries.
- What counts as a crown (a minimum height, for example) is decided by how BKB 2024 was made.

## Resolved

- 2026-10-19: the 30 is now measured per home, within 500 m of the facade, with land and water from land cover 2024; areas show the share of their homes with >= 30%. That also ends the CBS land area in whole hectares as a source of error. See [[The 30 - canopy cover]].
- 2026-10-13: the 300 moved from the earlier calculation to GRASS (QGIS), with a walking distance per home. Open water (Haringvliet, Voordelta, Biesbosch: 103,076 ha) is cut out of the green, so a path along a shore is no longer a park entrance. See [[The 300 - green within walking distance]].
- 2026-10-13: [#1 Tree status](https://github.com/RobertoTjesse/3-30-300-regel/issues/1) closed. The 3 leaves out the trees that NEO marks as "disappeared, small tree" (21%) or "not seen once, small tree" (3%): better to miss a tree than to count one that may be gone. In the province 85.9% of homes now see 3 or more trees, against 94.7% before. NEO never confirmed what the statuses mean; if the trees are still there, an empty `TREE_STATUSES_EXCLUDED` and a rerun of stages 2-6 restore the old count.
- 2026-10-04: the 30 is now computed from BKB 2024 (Friedenau Society) on the map's own CBS 2025 areas. That ends the earlier calculation's missing values (2023 codes looked up in the 2022 CBS map) and its double counting of crowns on buurt boundaries. See [[The 30 - canopy cover]].
- 2026-10-01: [#2 ArcGIS comparison](https://github.com/RobertoTjesse/3-30-300-regel/issues/2) closed. The benchmark saw more trees because its observer sat at 2 x RASTERVALU. With the same DEM and observers, ArcGIS and GDAL agree. See [[Validation against ArcGIS]].
- 2026-09-07: 12 of 52 municipality DEMs were mostly exactly 0 without a NoData flag, a flat surface on which the viewshed saw everything. They were re-exported from the SDE source (`indicator_3_bomen/sde_reexport/`).
- 2026-09-08 / 09-27: `ViewshedGenerate` read NoData in the DEM as real terrain (phantom cliffs). Stage 1 now fills every tile.
- 2026-09-27: `observerHeight` is added to the DEM value at the observer's pixel. It had been passed as an absolute height, which put observers 1.4-2x too high. Fixed, and all municipalities rerun.
- 2026-09-27: the tree height check used absolute NAP heights and rejected ordinary trees in polders and dunes. It now uses the height above local ground.
