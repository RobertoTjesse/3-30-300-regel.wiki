# The 300: green within walking distance

Does everyone live within 300 m of a park? For every home in Zuid-Holland, the walking distance over streets and paths to the nearest entrance of a park or other public green was calculated. A home within a 5-minute walk meets the rule (green on the map).

**Only QGIS is needed.** The whole analysis runs on QGIS and the components that come with it in OSGeo4W: GDAL/OGR prepares the data, cuts out the water, finds the entrances and builds the walking network; GRASS GIS (`v.net.distance`) computes the walking distances; QGIS's Python runs the steps; QGIS shows the results. Code: [`indicator_300_park/`](https://github.com/RobertoTjesse/3-30-300-regel/tree/master/indicator_300_park).

| Share of homes within | Zuid-Holland |
|---|---|
| 300 m | 38.9% |
| 5 minutes (425 m) | 58.1% |
| 15 minutes (1,275 m) | 98.1% |

1,797,970 homes. Per municipality, between 21.5% (Voorne aan Zee) and 87.8% (Oegstgeest) within 5 minutes.

## How it is made

1. **Green.** From the provincial facilities map, the parks (layer `parken_vlakken`, OpenStreetMap and TOP10NL, peildatum 17 September 2025). From TOP10NL functioneel gebied: park, recreatiegebied, natuurgebied, nationaal park, landgoed, heemtuin, botanische tuin, begraafplaats and volkstuinen. Duck decoys do not count: most are closed to visitors.
2. **Water out.** Nature areas such as the Haringvliet and the Biesbosch are largely open water, and a path along their shore would become a park entrance. The water of the CBS municipal map 2025 and of OpenStreetMap is cut out first: 103,076 ha.
3. **Filter and merge.** Pieces under 300 m² and strips narrower than about 6 m drop out. Polygons that overlap or touch become one green area: 3,660.
4. **Entrances.** Where an OpenStreetMap path or street crosses the edge, an OSM gate on the edge, and for green without either, points along the edge where a street runs within 25 m (parks, recreation areas, estates and gardens) or 10 m (nature, allotments and cemeteries, so islets get no entrance from a path across the water): 16,040 entrances.
5. **Walking distances.** GRASS computes, from all entrances at once, the shortest walk to every junction of the OSM walking network (footpaths, cycle paths, streets; no motorways or private roads).
6. **Homes.** Every BAG address with a residential use (the same as for the 3) takes the nearest point on the network; its distance is the walk from there plus the straight line to the street. A home inside a green area is at 0 m.
7. **The map's distance.** GRASS's distance, or Valhalla's where GRASS has more than 300 m and Valhalla finds a shorter way (`05_combine.py`).

![Green areas and the 300 m, 5- and 15-minute walking zones in Zuid-Holland](images/300-isochronen-provincie.png)

## Choices

| Choice | Why |
|---|---|
| Walking distance over the network | 300 m as the crow flies can mean a long detour around water, a railway or a motorway. The paper itself says "about a 5-minute walk". |
| One distance per home | 300 m, 5 and 15 minutes become filters on one result; zones around entrances also cover blocks and water (see below). |
| Colours on 5 minutes | 425 m along streets is about 300 m as the crow flies. The 300 m along the street is in the popups. |
| From the entrances | You enter a park by a path. Measuring from the edge would count fences, water and dense edges as access. |
| Cycle paths are walking routes | Dutch traffic law allows walking on a cycle path where there is no footpath. Where a cycle bridge is the only crossing, it saves hundreds of metres. |
| At least 300 m², not too narrow, no water | Small plantings, verges and open water are not places to spend time. |
| Only QGIS components | Anyone can repeat it, without licences or servers. |

## The check with Valhalla

Everything was computed a second time with Valhalla, an open-source route planner outside QGIS, used only for this check. Valhalla's *expansion* returns every street and path you reach on foot from a point, with the walking distance:

![Every street and path within a 15-minute walk from the Provinciehuis, coloured by walking distance](images/300-expansion.png)

| Share of homes within | The map | GRASS | Valhalla | Valhalla zones | Earlier calculation |
|---|---|---|---|---|---|
| 300 m | 38.9% | 37.1% | 38.4% | 46.8% | not computed |
| 5 minutes | 58.1% | 56.5% | 57.5% | 64.5% | 79.1% |
| 15 minutes | 98.1% | 97.9% | 98.1% | 98.2% | 99.2% |

- GRASS and Valhalla agree for 97.7% of homes on 300 m. For 70% of homes the distance differs by 10 m or less, for 93% by 50 m or less. Where they differ, Valhalla's walk is shorter more often: it can reach a home over its own private road.
- Zones (isochrone polygons) also cover the inside of blocks, water and railway land, so they count 8 points more homes within 300 m than the walk itself.
- Valhalla's default profile closes cycle paths to pedestrians; for the check it got its own `graph.lua` with them open.

![Walking distance per home in Zuid-Holland, GRASS against Valhalla](images/300-vergelijking-spreiding.png)

![The streets within 425 m of the Provinciehuis and the much wider 5-minute zone around them](images/300-isochroon.png)

![A home in Delft: over a cycle bridge it is 147 m; without cycle paths Valhalla walks round](images/300-fietspad-voorbeeld.png)

## The earlier calculation

Until 13 October 2026 the map showed an earlier calculation (with PostGIS and a Valhalla server): OSM and TOP10NL green of 2024, 27,111 entrances, 5- and 15-minute zones, and a building counted when any part of it lay in a 5-minute zone. It had 79.1% of homes within 5 minutes; per home it agrees with GRASS for 69%. Most of the difference is the green: it also counted small woods, scrub, gardens, golf courses and sports grounds.

## Run time

Whole province, 6 cores, 64 GB: preparing green, water, entrances, network and homes 8.4 min; GRASS 19 min for the junctions and 5.4 min for 1.8 million homes. Valhalla did the same in 27 min; combining the two takes 5.3 min. See [[Benchmarks and hardware]].

## Known issues

- 929 green areas in the province get no entrance (1.7% of the green): mostly nature islets left after the water cut, and allotments and cemeteries. Of the parks, recreation areas and estates, 74 still have none, most of them slivers under half a hectare ([#3](https://github.com/RobertoTjesse/3-30-300-regel/issues/3)).
- 300 m² is far below the WHO's 1 ha; a 1 ha run is a filter on the same green.
- Public access is not checked per site.

In QGIS, the validation project has the group "De 300: open methode" with the green, the entrances, the zones, the walking distance per home and the comparisons ([[QGIS validation project]]).
