# Getting started

## Requirements

- **QGIS / OSGeo4W**: its Python has GDAL/OGR, and PyQGIS for the validation project. Nothing is installed with pip.
- Access to the source data (see [[Data sources]]).
- For the ArcGIS comparisons only: ArcGIS Pro with Spatial Analyst.
- For the 30 and the 300 (for now): FME, and for the 300 a local Valhalla.

## Setup

1. Clone into a folder **without hyphens or spaces**. The old GRID engine behind ArcGIS's Viewshed and Visibility tools fails on paths like `D:\Repositories\3-regel`.
   ```
   git clone https://github.com/RobertoTjesse/3-30-300-regel.git 330300regel
   ```
2. Copy `indicator_3_bomen/etl/config_local.example.py` to `indicator_3_bomen/etl/config_local.py`. This file is gitignored. Fill in:
   - `OSGEO4W_ROOT`: your QGIS/OSGeo4W install
   - `VIEWANALYSE_DIR`: the folder with one DEM `.tif` + one tree `.gpkg` per municipality
   - `MUNICIPALITIES`: `[]` for all, or a list of names
   - `FME_OUTPUT_DIR`: only if the FME results are not in `data/fme_output/`
3. Build the two province-wide sources once:
   ```
   gdalbuildvrt data/interim/province_dem.vrt "<VIEWANALYSE_DIR>\*.tif"
   ```
   and merge every municipality's tree `.gpkg` into `data/interim/province_trees.gpkg`. Use `gdal.VectorTranslate()`: the `ogr2ogr` command line mis-reads names that start with an apostrophe (`'s-Gravenhage`).
4. Download the BAG buildings and addresses: `python indicator_3_bomen/etl/download_bag_pdok.py` (~25 min, ~1 GB). The commands for the gemeente/provincie boundaries and the CBS wijken/buurten are in the docstrings of `05_merge_province.py` and `06_area_summaries.py`.

Run everything **from the repository root** with the OSGeo4W Python, e.g. `C:\...\OSGeo4W\apps\Python312\python.exe`.

## What to run

| Goal | Command (from the repository root) |
|---|---|
| The 3, stages 1-3 | `python indicator_3_bomen/etl/01_tile_dem.py`, `02_compute_viewsheds.py --workers 4 --resume`, `03_merge_tiles.py`; or all three per municipality with `indicator_3_bomen/etl/run_all_municipalities.sh` (Git Bash) |
| The 3, stages 4-6 | `python indicator_3_bomen/etl/04_score_buildings.py`, `05_merge_province.py`, `06_area_summaries.py` |
| The 30 and 300 | run the workbenches in FME; copy the results to `data/fme_output/` |
| Web map tiles | `python web/build_tiles.py` (the 3), `python web/build_tiles_30_300.py` (the 30 and 300) and `python web/build_tiles_groen.py` (the 300's green) |
| Preview the map | `python web/serve.py`, then open http://localhost:8000 |
| QGIS validation project | `C:\...\OSGeo4W\bin\python-qgis-ltr.bat qgis_validation\build_project.py` |
| Run-time report | `python indicator_3_bomen/etl/generate_benchmark_report.py` writes `BENCHMARKS.md` |

## Repository layout

```
330300regel/
├── indicator_3_bomen/            the 3: etl/ (stages 01-06, config), arcgis_tests/, sde_reexport/, fme/
├── indicator_30_kroonbedekking/  the 30: FME workbenches
├── indicator_300_park/           the 300: FME workbenches
├── web/                          the web map and its tile builders
├── qgis_validation/              builds the QGIS validation project
├── data/                         all data (gitignored)
└── logs/                         run logs (gitignored)
```

All settings shared by every script are in `indicator_3_bomen/etl/config.py`; machine-specific paths go in `config_local.py`.
