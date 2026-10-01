# Web map and publishing

**Live:** https://robertotjesse.github.io/3-30-300-regel/

The 3, the 30 and the 300 behind a 3 / 30 / 300 switch, all on the same areas:

| Zoom | Areas |
|---|---|
| < 10 | gemeenten (current boundaries) |
| 10 - 11.5 | CBS wijken 2025 |
| 11.5 - 13 | CBS buurten 2025 |
| >= 13 | every residential building (the 3 and the 300; the 30 stays on buurten) |

On the 300, the parks and woods themselves are drawn from zoom 11 (dark green outline, filled once the buildings show; click for type, source and area): the same green the calculation uses (no water, >= 300 m², perimeter/area <= 0.35). Areas with fewer than 10 homes get no percentage. The site is in Dutch; `?lang=en` (the link at the top of the panel) shows it in English, and every explanation page links to its counterpart. The (i) button lists the sources and their dates. Background: the PDOK grey map or an aerial photo. Address search: the PDOK Locatieserver, filtered to the province.

## Files

| File | What |
|---|---|
| `web/index.html` | the map (MapLibre + PMTiles); settings (`PROVINCE`, `REPO`, colours, texts) at the top of the `<script>` |
| `web/uitleg/*.html`, `web/uitleg/en/*.html` | explanation pages in Dutch and English |
| `web/build_tiles.py` | `web/data/3.pmtiles` from `<Province>_gebieden.gpkg` and `<Province>_woningen.gpkg` |
| `web/build_tiles_30_300.py` | `web/data/30-300.pmtiles` (areas, homes) and `web/data/looptijd.pmtiles` (walking zones, entrances) from the FME results and the 3's areas |
| `web/build_tiles_groen.py` | `web/data/groen.pmtiles`: the 300's parks and woods, from the workbench's green input (`data/fme_input/groenvoorzieningen/groenkaart.gdb`) |
| `web/serve.py` | local preview with the HTTP Range requests PMTiles needs |

The walking zones and entrances have a tile file of their own because MapLibre re-processes every loaded tile of a source when one of its layers is switched on or off; in `30-300.pmtiles` that meant all the building tiles. The tile files must each stay under GitHub's 100 MB file limit; the build scripts warn if they don't.

## Publishing

1. Build the tiles: `python web/build_tiles.py`, `python web/build_tiles_30_300.py` and `python web/build_tiles_groen.py`.
2. Check locally: `python web/serve.py`, then open http://localhost:8000.
3. Copy `web/` **without the `.py` files** to the `gh-pages` branch, plus an empty `.nojekyll`, and push. GitHub Pages serves that branch.

The tile files are never committed to `master`.
