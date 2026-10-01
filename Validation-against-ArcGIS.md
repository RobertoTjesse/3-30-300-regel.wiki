# Validation against ArcGIS

An earlier Delft result made with ArcGIS Pro's **Visibility** tool (`visibility_Delft`, the "benchmark") saw far more trees than this pipeline. The comparison was tracked in [issue #2](https://github.com/RobertoTjesse/3-30-300-regel/issues/2), closed on 2026-10-01: the cause is the benchmark's observer height.

## What was found

1. **The viewshed engines agree.** On single trees and a small group, with the same DEM and the same observer, GDAL, ArcGIS Visibility and an exact line-of-sight test (`arcgis_tests/one_tree.py`) agree closely: GDAL gives the same count as the exact test on 95.5-99.7% of cells.
2. **The benchmark's observer height was wrong.** Its tree height field `RASTERVALU` was passed as both the observer elevation and the observer offset, so every observer sat at **2 x RASTERVALU** m NAP instead of RASTERVALU + 1 m. Visibility with those settings reproduces the benchmark on 100% of cells for an isolated tree and an isolated group. Tall trees got their height twice, and the 7.4% of trees below NAP had their observer below the surface.
3. **The corrected benchmark** (`arcgis_tests/benchmark_corrected.py`, the intended observer, run in 500 m tiles) compared with the original and with this pipeline, inside Delft at least 30 m from its boundary:

| | Mean trees visible | Cells >= 3 trees |
|---|---:|---:|
| Corrected benchmark (ArcGIS, point + 1 m) | 3.28 | 47.3% |
| Original benchmark (2 x RASTERVALU) | 6.16 | 69.5% |
| This pipeline (canopy-top observer) | 4.57 | 60.4% |

4. **A whole study area reproduced.** Molenbuurt, Delft (BU05031407), with the colleague's own AHN5 DSM and tree layer: Visibility with the benchmark's settings gives the same count as `visibility_Delft` on 100.0% of the 515,056 land cells. GDAL with the same observers gives the same >= 3-trees verdict on 98.3% of cells (the same count on 79.2%).

## The remaining difference

The pipeline still sees more than the corrected benchmark (4.57 vs 3.28 trees). That is a choice of inputs, not an error: the pipeline puts the observer at the canopy top (a median ~2 m higher than point + 1 m) and runs on its own AHN4 DEM. With the same DEM and observers the two engines agree (point 4).

## Practical notes

- The ArcGIS scripts are run by hand from the **ArcGIS Pro Python Command Prompt**, with Pro closed; started inside Pro they crashed it.
- The old GRID engine behind Viewshed and Visibility fails on paths such as `D:\Repositories\3-regel` (a folder starting with a digit and containing a hyphen). The scripts therefore copy their inputs to a plain folder under `D:\Temp` first.
- All comparison layers are in the [[QGIS validation project]].
