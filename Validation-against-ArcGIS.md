# Validation against ArcGIS

An earlier Delft result made with ArcGIS Pro's **Visibility** tool (`visibility_Delft`, the "benchmark") saw far more trees than this pipeline. The comparison is tracked in [issue #2](https://github.com/RobertoTjesse/3-30-300-regel/issues/2).

## What was found

1. **The viewshed engines agree.** On single trees and a small group, with the same DEM and the same observer, GDAL, ArcGIS Visibility and an exact line-of-sight test (`arcgis_tests/one_tree.py`) agree closely: GDAL gives the same count as the exact test on 95.5-99.7% of cells.
2. **The benchmark's observer height was wrong.** Its tree height field `RASTERVALU` was passed as both the observer elevation and the observer offset, so every observer sat at **2 x RASTERVALU** m NAP instead of RASTERVALU + 1 m. Visibility with those settings reproduces the benchmark on 100% of cells for an isolated tree and an isolated group. Tall trees got their height twice, and the 7.4% of trees below NAP had their observer below the surface.
3. **The corrected benchmark** (`arcgis_tests/benchmark_corrected.py`, the intended observer, run in 500 m tiles) compared with the original and with this pipeline, inside Delft at least 30 m from its boundary:

| | Mean trees visible | Cells >= 3 trees |
|---|---:|---:|
| Corrected benchmark (ArcGIS, point + 1 m) | 3.28 | 47.3% |
| Original benchmark (2 x RASTERVALU) | 6.16 | 69.5% |
| This pipeline (canopy-top observer) | 4.57 | 60.4% |

## Still open

The remaining difference with this pipeline comes from its canopy-top observer (a median ~2 m higher than point + 1 m) and its own DEM. Whether that fully explains it is still being looked into (issue #2).

## Practical notes

- The ArcGIS scripts are run by hand from the **ArcGIS Pro Python Command Prompt**, with Pro closed; started inside Pro they crashed it.
- The old GRID engine behind Viewshed and Visibility fails on paths such as `D:\Repositories\3-regel` (a folder starting with a digit and containing a hyphen). The scripts therefore copy their inputs to a plain folder under `D:\Temp` first.
- All comparison layers are in the [[QGIS validation project]].
