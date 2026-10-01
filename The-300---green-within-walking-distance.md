# The 300: green within walking distance

**Question:** does everyone live within 300 m of a park or wood?

Measured as walking time over the street and path network, from the **entrances** of green: a home within a 5-minute walk meets the rule. The 15-minute zone is computed too, for information.

## How it is made (FME + PostGIS + Valhalla, for now)

The workbench [`indicator_300_park/fme/300_2025 regel.fmw`](https://github.com/RobertoTjesse/3-30-300-regel/tree/master/indicator_300_park) writes `300.gdb`:

1. **Green**: parks and woods from OpenStreetMap and TOP10NL, merged (2024).
2. **Filter**: at least 300 m² and a perimeter/area ratio of at most 0.35 (removes long narrow strips such as verges; a strip has to be about 6 m wide or more).
3. **Entrances**: every walkable OSM way within 300 m of a municipality is intersected with the edge of the green. Where a path enters the green is an entrance: 27,111 in total.
4. **Isochrones**: from every entrance, Valhalla (pedestrian profile, 5.1 km/h) computes the area reachable in 5 and in 15 minutes; all zones are dissolved.
5. **Homes**: a BAG pand with a woonfunctie that lies in or touches a 5-minute zone meets the rule.

`web/build_tiles_30_300.py` then counts, per gemeente, wijk and buurt, the share of homes within 5 and within 15 minutes (weighted by the number of homes per building). The green from steps 1-2 is on the map too: the FME results hold only the entrances, so `web/build_tiles_groen.py` reads the workbench's input `groenkaart.gdb` with the same selection (TOP10NL water left out, as the workbench's reader does, then the filter of step 2).

## Choices

| Choice | Why |
|---|---|
| Walking time over the network | 300 m as the crow flies can be a long detour across water, rail or a motorway. The paper itself says "about a 5-minute walk". |
| 5 minutes | About 425 m over the network, which with the usual detour factor is about 300 m as the crow flies. |
| From the entrances | You enter a park by a path; from the edge, fences, water and dense edges would count as access. |
| At least 300 m², not too narrow | Small plantings and verges are not places to spend time. |
| OSM and TOP10NL | Each misses parts: OSM is strong on parks and paths, TOP10NL on woods and land outside town. |
| Building counts if it touches the zone | The front door is somewhere on the facade. |

## Known issues

- **300 m² is far below the WHO's 1 ha.** The paper and the WHO mean a large public green space; here a small park counts too, so results are more favourable than under the strict norm. A 1 ha run is the first improvement.
- Whether the green is **publicly accessible** is not checked.
- Green **without paths** (an open lawn by the street) gets no entrance and does not count.
- The BAG used (2025) differs from the 3's (2026), so home counts per area can differ slightly.

## Planned: open source

Green from OSM + TOP10NL with the same filters (and 1 ha as an option), entrances with GDAL, 5/15-minute pedestrian isochrones from a local Valhalla, homes from the same BAG download as the 3. See [`IMPROVEMENTS.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/indicator_3_bomen/IMPROVEMENTS.md).
