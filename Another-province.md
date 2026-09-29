# Another province

Everything province-specific is a setting or an input file; no code changes are needed for the 3.

1. **Inputs per municipality** in one folder (`VIEWANALYSE_DIR`): `<name>.tif` (AHN DSM 0.5 m *ruw*, Float32, RD New) and `<name>.gpkg` (tree points, RD New). Without NEO data, a municipal tree register or another tree mapping works too. Build `province_dem.vrt` and `province_trees.gpkg` (see [[Getting started]]).
2. **`indicator_3_bomen/etl/config_local.py`**:
   ```python
   PROVINCE = "Utrecht"                 # exactly as in PDOK's bestuurlijke gebieden
   VIEWANALYSE_DIR = Path(r"D:\data\utrecht")
   MUNICIPALITIES = []                  # empty = all
   ```
   plus `OSGEO4W_ROOT`, and `FME_OUTPUT_DIR` if you have 30/300 results. Outputs are named after the province (`Utrecht_woningen.gpkg`).
3. **BAG**: `python indicator_3_bomen/etl/download_bag_pdok.py`. **Gemeenten/provincies**: the command in `05_merge_province.py`. **CBS wijken/buurten**: the command in `06_area_summaries.py`, with your province's extent as `spatFilter`.
4. **Run** stages `01` to `06`, then `web/build_tiles.py`.
5. **The 30 and the 300** still need FME results for that province; without them, publish the 3 only.
6. **Map**: set `PROVINCE` and `REPO` at the top of the script in `web/index.html`. The map opens on the extent of `data/3.pmtiles`.
7. **Publish** `web/` as described in [[Web map and publishing]]. The explanation pages describe Zuid-Holland's run; adapt the figures there.

## Checks worth doing

- DEMs must be **floating point**. `01_tile_dem.py` stops on integer or scaled DEMs (an Int32 export once truncated heights to whole metres).
- Look at the DEM hillshade in the [[QGIS validation project]] before a long run: large areas of exactly 0 without a NoData flag once made 12 of 52 municipalities look like flat, open terrain.
- `06_area_summaries.py` checks its gemeente totals against stage 5; a mismatch is printed as a warning.
