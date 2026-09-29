# The 3: visible trees

**Question:** does every home see at least three trees?

**Definition used here:** a tree is visible from a point if there is a free line of sight from the top of its crown to that point at 1.8 m (eye height), within 30 m. A home sees N trees if somewhere directly in front of its facade (within 1.5 m outside the building) there is a spot that sees N trees.

Fully open source: Python + GDAL, in [`indicator_3_bomen/`](https://github.com/RobertoTjesse/3-30-300-regel/tree/master/indicator_3_bomen).

## Pipeline

| Stage | Script | Does |
|---|---|---|
| 1 Extract | `01_tile_dem.py` | Cuts each municipality's DEM into 500 m tiles with a 35 m halo, reading pixels from the province mosaic so a tile at a municipal boundary gets its neighbour's terrain. Fills NoData: small gaps interpolated, large water set to the tile's lowest value. Stops on integer or scaled DEMs. |
| 2 Transform | `02_compute_viewsheds.py` | Per tile: every tree in the buffered extent gets its observer at its canopy top and a GDAL `ViewshedGenerate` run (30 m); the visible cells are counted; the result is cropped to the inner tile. Tiles run in parallel. |
| 3 Load | `03_merge_tiles.py` | Mosaics the tiles into one Cloud-Optimized GeoTIFF per municipality: `<name>_viewshed.tif`. |
| 4 Score | `04_score_buildings.py` | Every residential building gets the maximum count in a 1.5 m ring outside its facade: `<name>_woningen.gpkg`. |
| 5 Province | `05_merge_province.py` | Merges the municipalities (each building once, in its current municipality) and writes the summary per gemeente. |
| 6 Areas | `06_area_summaries.py` | Assigns every building to its CBS buurt and wijk (2025) and summarises per gemeente, wijk and buurt. |

## Choices and why

| Choice | Why |
|---|---|
| Radius 30 m | The rule gives no distance. 30 m is the radius of the earlier 3 analysis, and a tree is still clearly recognisable as a tree at that distance. |
| Raw surface model (AHN4 DSM, 0.5 m) | Buildings, hedges and crowns have to be able to block the view; in a terrain model everything is open. |
| Observer at the canopy top | The highest surface point within 1.5 m of the tree, ignoring roofs. At the exact tree point the observer sits inside its own crown, which blocks its view (in Delft 35.5% of trees then saw almost nothing). |
| Height check 0-35 m above local ground | The DSM has no point classification: a power line or roof edge could be taken for a crown. Implausible trees get a fixed 1.7 m instead (fewer than 1 in 80,000). |
| Target height 1.8 m | Eye height of a standing person. |
| Score = maximum in a 1.5 m ring around the facade | Inside the footprint the surface model is the roof. The maximum, because the rule asks whether you see trees from your home, not from every window. |
| Home = BAG address in use with a woonfunctie | Homes above shops count too; addresses still to be built do not. |
| Classes 0, 1-2, 3-5, 6-7, 8+ | 3 is the rule itself; the others show how far below or above a home is. |
| Halo of 35 m around each tile | Must be at least the 30 m radius, or cells at tile edges miss the neighbour's trees (visible seams in 10-12% of the area without it). |

## Why tiles and accumulation

The original prototype wrote one raster per tree against the whole municipality DEM (about 60 hours for Delft). This pipeline accumulates visible-cell counts in memory per 500 m tile and writes once per tile: all 52 municipalities (13.5 million per-tree viewsheds, as trees near tile edges are computed by each tile they reach) take about 16 hours on 4 cores. Run times per municipality: [`BENCHMARKS.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/indicator_3_bomen/BENCHMARKS.md).

## Settings

All in `indicator_3_bomen/etl/config.py`:

| Setting | Value |
|---|---|
| `MAX_DISTANCE` | 30 m |
| `TREE_HEIGHT_BUFFER_RADIUS` | 1.5 m (canopy-top search) |
| `TREE_GROUND_SEARCH_RADIUS` | 5 m (local ground, for the height check) |
| `TREE_HEIGHT_MAX_PLAUSIBLE` | 35 m |
| `OBSERVER_HEIGHT` | 1.7 m (fallback) |
| `TARGET_HEIGHT` | 1.8 m |
| `FACADE_RING_M` | 1.5 m |
| `TILE_PIXELS` / `TILE_BUFFER_PX` | 1000 px (500 m) / 70 px (35 m) |
| `OWN_CROWN_RADIUS` | 0 (off; own-crown removal changed the verdict of only 0.1% of Delft's buildings) |

Details on every design decision: [`ARCHITECTURE.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/indicator_3_bomen/ARCHITECTURE.md).
