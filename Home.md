# 3-30-300-regel

The 3-30-300 rule (Konijnendijk, 2023) asks for green close to where people live:

| | The rule | How it is measured here |
|---|---|---|
| 3 | 3 trees visible from every home | trees visible from just outside the facade, within 30 m, on the AHN surface model |
| 30 | 30% tree canopy in every neighbourhood | area under crowns (BKB 2024, from lidar) / land area per CBS buurt, wijk and gemeente |
| 300 | a park within 300 m of every home | home within a 5-minute walk (Valhalla isochrone) of an entrance of a park or wood >= 300 m² |

All three are computed for the province of Zuid-Holland and shown on one web map, per gemeente, wijk, buurt and home:
**https://robertotjesse.github.io/3-30-300-regel/**. The site is in Dutch, with an English version: the [map](https://robertotjesse.github.io/3-30-300-regel/?lang=en) and the explanation pages under `/uitleg/en/` (Dutch under `/uitleg/`).

## Results for Zuid-Holland

| | Result |
|---|---|
| 3 | 85.9% of homes see at least 3 trees and 5.0% see none (1.8 million homes in 978,428 buildings; 3.9 million of the 5.2 million trees, without the disappeared and small ones) |
| 30 | 8.1% of the land lies under a crown. No municipality reaches 30% (Wassenaar comes closest, 27.9%; the lowest is Kaag en Braassem, 2.5%); 102 of the 2,509 buurten do |
| 300 | On the map (FME): 78.9% of homes are within a 5-minute walk of green, 99.2% within 15 minutes. The new open calculation, with stricter green and a walking distance per home: 36.8% within 300 m, 56.1% within 5 minutes |

## Pages

| Page | What |
|---|---|
| [[Getting started]] | install, configure and run everything |
| [[The 3 - visible trees]] | method, choices, pipeline stages |
| [[The 30 - canopy cover]] | method (BKB 2024 per area), results, comparison with the earlier FME calculation |
| [[The 300 - green within walking distance]] | method, entrances, walking distance with GRASS and Valhalla, comparison with FME |
| [[Data sources]] | every input, its source and date |
| [[Validation against ArcGIS]] | how the 3 was checked, and what was found |
| [[Web map and publishing]] | the map, the tile files, publishing to GitHub Pages |
| [[QGIS validation project]] | the QGIS project with every layer |
| [[Another province]] | repeat the analysis elsewhere |
| [[Known issues]] | open points and caveats |
| [[Benchmarks and hardware]] | run times per step, the machine used, memory and disk needs |
| [[Speed test: ArcGIS against GDAL|Speed test ArcGIS against GDAL]] | the viewshed in ArcGIS and in GDAL on the same inputs: GDAL 41-50 times faster |

For more detail, see the repository's [`README.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/README.md), [`WORKLOG.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/WORKLOG.md) and, for the 3, [`ARCHITECTURE.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/indicator_3_bomen/ARCHITECTURE.md).
