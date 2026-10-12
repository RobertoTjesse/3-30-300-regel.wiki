# The 300: green within walking distance

Does everyone live within 300 m of a park or wood?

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

## In development: open source

A new calculation in Python, [`indicator_300_park/etl/`](https://github.com/RobertoTjesse/3-30-300-regel/tree/master/indicator_300_park), has been tested on Delft. It gives every home a walking distance in metres to the nearest park entrance, instead of only inside or outside a zone, so 300 m, 5 minutes and 15 minutes become filters on the same result. The map still shows the FME result.

The pipeline:

1. `01_prepare.py` takes the parks, finds the entrances and builds the walking network from the Geofabrik OSM extract, cut at every shared OSM node so a path on a bridge does not meet the street below. An entrance is where a walkable way crosses the park edge, or an OSM gate or entrance on the edge. A park with neither gets points every 25 m along its edge wherever a walkable way runs within 10 m, so an open lawn by the street now counts. Homes are the BAG addresses of the 3.
2. `02_valhalla.py` computes the distances with a local Valhalla (the pyvalhalla package, no server or Docker).
3. `03_grass.py` computes them a second time with GRASS `v.net.distance`, which comes with QGIS.
4. `04_compare.py` puts both side by side with the isochrone method and the old FME result.

### Expansion

Valhalla's *expansion* returns every street and path you reach on foot from a point, with the walking distance to each piece. Here it is from the Provinciehuis on the Zuid-Hollandplein in The Hague:

![Every street and path within a 15-minute walk from the Provinciehuis, coloured by walking distance](images/300-expansion.png)

The pipeline runs an expansion from every park entrance and keeps the shortest distance per junction, over all entrances and both directions of every street. Valhalla's `locate` tells which street each home is on. A home gets the shorter of two walks: along its own street to one of its junctions, or via the nearest point on any street the expansion reached. Either way the straight line from the home to the street is added. The second option is needed because the expansion never walks into private or destination-only roads, while a home can lie on one.

### Why no more zones

The old calculation drew an isochrone polygon around the streets reached and counted every home inside it. The polygon also covers the inside of blocks, water and railway land, which the walk goes round:

![The streets within 425 m of the Provinciehuis and the much wider 5-minute isochrone around them](images/300-isochroon.png)

In Delft, 94.4% of homes lie inside Valhalla's 300 m zones, but 87.0% are really within a 300 m walk.

### GRASS against Valhalla

Both engines get the same entrances, homes and OSM data. Delft, 55,123 homes:

| Method | Within 300 m | Within 5 min (425 m) |
|---|---|---|
| GRASS, all walkable ways | 91.5% | 98.9% |
| GRASS without cycle paths and bridleways | 84.7% | 96.3% |
| Valhalla, expansion | 87.0% | 97.2% |
| Valhalla, isochrones (zones) | 94.4% | 98.4% |
| Old FME calculation (zones, per building) | not computed | 94.6% |

For 56% of homes the two distances differ by 10 m or less, for 83% by 50 m or less.

![Walking distance per home, GRASS against Valhalla](images/300-vergelijking-spreiding.png)

The large differences come from two choices in the walking network:

- **Cycle paths.** Valhalla's pedestrian profile does not walk on cycle paths; GRASS uses every walkable way in the network, cycle paths included. Dutch traffic law allows walking on a cycle path where there is no pavement or footpath. Valhalla walked none of 89% of the cycle paths around Delft, against 6 to 18% of the other road types. With GRASS also leaving cycle paths out (`GRASS_EXCLUDE=cycleway,bridleway`), the share of homes where Valhalla's walk is more than 50 m longer drops from 12% to 3%.
- **Private roads.** Valhalla can reach a home over its own private road; the GRASS network leaves `access=private` out. Without cycle paths, Valhalla therefore comes out slightly more favourable (87.0 against 84.7% within 300 m).

![A home in Delft: GRASS crosses the water over a cycle bridge, Valhalla walks round](images/300-fietspad-voorbeeld.png)

![Where GRASS and Valhalla disagree on 300 m in Delft](images/300-vergelijking-kaart.png)

Over three quarters of the homes that only GRASS puts within 300 m drop out when GRASS leaves cycle paths out. Still to decide: whether cycle paths count as walking routes. After that the calculation can run for the whole province.

Run times for Delft: preparation 16 s, Valhalla 2.5 min, GRASS 1 min. Linking every home to the network inside GRASS (`v.net connect`) took 20 minutes for Delft alone, so GRASS computes the distance to every junction and the homes are placed on the network afterwards in Python, the same way as for Valhalla.
