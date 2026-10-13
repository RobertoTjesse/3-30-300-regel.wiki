# The 300: green within walking distance

Does everyone live within 300 m of a park or wood? The map shows the FME calculation below; a new calculation with open software for the whole province is described further down.

The 300 is measured as walking time over the street and path network, starting from the entrances of the green. A home within a 5-minute walk meets the rule. The 15-minute zone is computed too, for information.

## How it is made (FME, PostGIS and Valhalla, for now)

The workbench [`indicator_300_park/fme/300_2025 regel.fmw`](https://github.com/RobertoTjesse/3-30-300-regel/tree/master/indicator_300_park) writes `300.gdb`:

1. Parks and woods from OpenStreetMap and TOP10NL are merged (2024).
2. Only green of at least 300 m² with a perimeter/area ratio of at most 0.35 is kept. The ratio removes long narrow strips such as verges: a strip has to be about 6 m wide or more.
3. Every walkable OSM way within 300 m of a municipality is intersected with the edge of the green. Where a path enters the green is an entrance, 27,111 in total.
4. From every entrance, Valhalla (pedestrian profile, 5.1 km/h) computes the area you can reach in 5 and in 15 minutes, and all zones are dissolved.
5. A BAG pand with a woonfunctie that lies in or touches a 5-minute zone meets the rule.

`web/build_tiles_30_300.py` then counts, per gemeente, wijk and buurt, the share of homes within 5 and within 15 minutes, weighted by the number of homes per building. The green from steps 1 and 2 is on the map as well. The FME results only hold the entrances, so `web/build_tiles_groen.py` reads the workbench's input `groenkaart.gdb` with the same selection: it leaves out TOP10NL water, as the workbench's reader does, and applies the filter of step 2.

## Choices

| Choice | Why |
|---|---|
| Walking time over the network | 300 m as the crow flies can mean a long detour around water, a railway or a motorway. The paper itself says "about a 5-minute walk". |
| 5 minutes | About 425 m over the network, which with the usual detour factor is about 300 m as the crow flies. |
| From the entrances | You enter a park by a path. Measuring from the edge would count fences, water and dense edges as access. |
| At least 300 m², not too narrow | Small plantings and verges are not places to spend time. |
| OSM and TOP10NL | Each misses parts: OSM is strong on parks and paths, TOP10NL on woods and land outside town. |
| A building counts if it touches the zone | The front door is somewhere on the facade. |

## Known issues

- 300 m² is far below the WHO's 1 ha. The paper and the WHO mean a large public green space, while here a small park counts too, so results are more favourable than under the strict norm. A run with 1 ha is the first improvement.
- Whether the green is publicly accessible is not checked.
- Green without paths, such as an open lawn by the street, gets no entrance and does not count.
- The BAG used here (2025) differs from the 3's (2026), so home counts per area can differ slightly.

## The open calculation (whole province, not yet on the map)

The 300 has been computed again for the whole province with [`indicator_300_park/etl/`](https://github.com/RobertoTjesse/3-30-300-regel/tree/master/indicator_300_park), entirely with OSGeo software from OSGeo4W, the same installation as QGIS: GDAL finds the entrances and builds the walking network from OpenStreetMap, GRASS GIS (`v.net.distance`) computes the walking distances, and QGIS shows the results. Every home gets a walking distance in metres to the nearest entrance of a park or other public green, so 300 m, 5 minutes and 15 minutes become filters on one result. Valhalla, the route planner of the FME run, computes the same again as a check. The map moves to this calculation once open water has been cut out of the green.

### Which green counts

| Source | What counts |
|---|---|
| Provincial voorzieningen map, layer `parken_vlakken` | parks from OpenStreetMap and TOP10NL, peildatum 17 September 2025 |
| TOP10NL functioneel gebied | park, recreatiegebied, natuurgebied, nationaal park, landgoed, heemtuin, botanische tuin |
| TOP10NL functioneel gebied | begraafplaats and volkstuinen |

Duck decoys do not count: most are closed to visitors. Pieces under 300 m² and strips narrower than about 6 m drop out. Polygons that overlap or touch become one green area, so a path from one into the next is not an entrance: 1,891 green areas with 11,270 entrances (8,229 where a path crosses the edge, 1,140 OSM gates, 1,901 open edges along a street).

![Green areas and the 300 m, 5- and 15-minute isochrones in Zuid-Holland](images/300-isochronen-provincie.png)

Cycle paths count as walking routes, because Dutch traffic law lets pedestrians use one where there is no footpath. Valhalla's default profile closes them, so it gets its own `graph.lua` with that one change. In Delft this moved the share within 300 m from 87% to 91%: where a cycle bridge is the only way across the water, the default profile walks round.

![A home in Delft: GRASS crosses the water over a cycle bridge, Valhalla's default profile walks round](images/300-fietspad-voorbeeld.png)

### Result, Zuid-Holland

1,797,970 homes (BAG addresses with woonfunctie, the same as for the 3):

| Share of homes within | GRASS | Valhalla | Valhalla isochrones | FME (on the map) |
|---|---|---|---|---|
| 300 m | 36.8% | 38.1% | 46.4% | not computed |
| 5 minutes (425 m) | 56.1% | 57.1% | 64.1% | 79.1% |
| 15 minutes (1,275 m) | 97.9% | 98.1% | 98.2% | 99.2% |

Per municipality, between 11% (Hardinxveld-Giessendam, Lisse) and 60% (Oegstgeest) of homes lie within 300 m of green.

### Expansion

Valhalla's *expansion* returns every street and path you reach on foot from a point, with the walking distance to each piece. Here it is from the Provinciehuis on the Zuid-Hollandplein in The Hague:

![Every street and path within a 15-minute walk from the Provinciehuis, coloured by walking distance](images/300-expansion.png)

GRASS does the same from all entrances at once: every junction of the walking network gets its shortest walking distance to an entrance. A home takes the nearest point on the network, the shorter way along that segment to one of its junctions, and the straight line from the home to the street. In Valhalla, the expansion from every entrance gives the distance per junction, and a home takes the shorter of two walks: via the street Valhalla puts it on (`locate`) or via the nearest street the expansion reached.

### Why no more zones

The FME run drew an isochrone polygon around the streets reached and counted every home inside it. The polygon also covers the inside of blocks, water and railway land that the walk goes round:

![The streets within 425 m of the Provinciehuis and the much wider 5-minute isochrone around them](images/300-isochroon.png)

In the province, 46.4% of homes lie inside the 300 m zones, but 38.1% are really within a 300 m walk.

### GRASS against Valhalla

They agree for 97.8% of homes on 300 m and 97.9% on 5 minutes. For 1,758,168 homes both give a distance: the difference is at most 10 m for 71% and at most 50 m for 93%, with a median of 2 m.

![Walking distance per home in Zuid-Holland, GRASS against Valhalla](images/300-vergelijking-spreiding.png)

Where they differ, Valhalla's walk is shorter more often (5.1% of homes by more than 50 m, against 1.9% longer): Valhalla can reach a home over its own private or destination-only road, while the GRASS network leaves `access=private` out.

![Where GRASS and Valhalla disagree on 300 m in Delft](images/300-vergelijking-kaart.png)

### Against FME

FME put 79.1% of homes within 5 minutes, GRASS 56.1%; per home they agree for 69% (Valhalla: 72%). Most of the difference is the green: the FME run counted every polygon of its green map, including small woods, scrub, gardens, golf courses and sports grounds. The rest comes from the zones.

### Run time

| Step (province) | GRASS | Valhalla |
|---|---|---|
| Green: distance to every junction, or expansion and isochrones | 18.5 min | 10.5 min (plus 43 s to build the network once) |
| Homes: 1.8 million addresses | 4.8 min | 12.1 min |
| Total | 23 min | 23 min |

Both are equally fast. The work continues with GRASS, because it comes with QGIS and needs nothing extra. See also [[Benchmarks and hardware]].

### Still to do

- Open water counts as green: TOP10NL natuurgebied and nationaal park include the Haringvliet, Hollands Diep, Voordelta and Biesbosch, so a path along such a shore becomes a park entrance. Cut open water out of the green, then move the map to this calculation.
- 99 green areas in the province have no entrance, mostly allotments and cemeteries without a path in and no street within 10 m.

In QGIS, the validation project has the group "De 300: open methode" with the green, the entrances, the isochrones, the walking distance per home and the comparisons ([[QGIS validation project]]).
