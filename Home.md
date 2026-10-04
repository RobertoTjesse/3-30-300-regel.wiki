# 3-30-300-regel

The **3-30-300 rule** (Konijnendijk, 2023) asks for green close to where people live:

| | The rule | How it is measured here |
|---|---|---|
| **3** | 3 trees visible from every home | trees visible from just outside the facade, within 30 m, on the AHN surface model |
| **30** | 30% tree canopy in every neighbourhood | crown area (NEO) / land area per CBS buurt |
| **300** | a park within 300 m of every home | home within a 5-minute walk (Valhalla isochrone) of an entrance of a park or wood >= 300 m² |

All three are computed for the province of **Zuid-Holland** and shown together on one web map, per gemeente, wijk, buurt and home:
**https://robertotjesse.github.io/3-30-300-regel/** (in Dutch, with an English version: [map](https://robertotjesse.github.io/3-30-300-regel/?lang=en), explanation pages under `/uitleg/` and `/uitleg/en/`).

## Results for Zuid-Holland at a glance

| | Result |
|---|---|
| 3 | 94.7% of homes see at least 3 trees; 2.0% see none (1.8 million homes in 978,428 buildings; 5.2 million trees) |
| 30 | 1 of the 47 municipalities with a value reaches 30% canopy (Wassenaar, 32.5%); lowest Kaag en Braassem, 3.2%. Leiderdorp, Schiedam and Voorne aan Zee have no value (see [[Known issues]]) |
| 300 | 78.9% of homes within a 5-minute walk of green, 99.2% within 15 minutes |

## Where to go next

| Page | What |
|---|---|
| [[Getting started]] | install, configure and run everything |
| [[The 3 - visible trees]] | method, choices, pipeline stages |
| [[The 30 - canopy cover]] | method, the FME workbench and its known bug |
| [[The 300 - green within walking distance]] | method, isochrones, entrances |
| [[Data sources]] | every input, its source and date |
| [[Validation against ArcGIS]] | how the 3 was checked, and what was found |
| [[Web map and publishing]] | the map, the tile files, publishing to GitHub Pages |
| [[QGIS validation project]] | the QGIS project with every layer |
| [[Another province]] | repeat the analysis elsewhere |
| [[Known issues]] | open points and caveats |
| [[Benchmarks and hardware]] | run times per step, the machine used, memory and disk needs |

The repository's own documents go deeper: [`README.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/README.md), [`WORKLOG.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/WORKLOG.md) and, for the 3, [`ARCHITECTURE.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/indicator_3_bomen/ARCHITECTURE.md).
