# The 30: canopy cover

Does everyone live with at least 30% tree canopy around them? For every residential building:

```
canopy cover = area under tree crowns on land ÷ land area × 100%, within 500 m of the facade
```

A buurt, wijk or gemeente shows the share of its homes with at least 30%, and their mean. The areas are the CBS buurten, wijken and gemeenten (2025) of the web map, and the homes are the residential buildings of the 3.

## How it is made

Open source, Python and GDAL, in [`indicator_30_kroonbedekking/etl/`](https://github.com/RobertoTjesse/3-30-300-regel/tree/master/indicator_30_kroonbedekking):

1. The crowns come from Boomkroonbedekking 2024 (BKB 2024) by Friedenau Society: a raster made from lidar that covers the Netherlands at 0.25 m, with 1 where a crown hangs over the cell (`data/raw/bkb_2024.tif`, 9.2 GB). Land and water come from Friedenau Society's land cover 2024 on the same grid (`data/raw/landbedekking_2024.tif`).
2. `kroon_raster_5m.py` reads both in blocks of 1 km and counts per 5 m cell the land pixels and the crown pixels on land (0-400 each). Land is everything except water, bridges over water and the sea. The result is `data/interim/kroon_land_5m.tif`, 120 MB, in 5 minutes.
3. `kroon_500m_woningen.py` buffers every building's footprint by 500 m and adds up both counts inside. A 500 m buffer is convex, so per grid row its cells form one run; with running sums along the rows, a run costs one subtraction. 978,428 buildings take 3 minutes. On 45 Delft buildings, including the 5 largest footprints, the result is within 0.03 percentage points of brute force (burning each exact buffer into the grid).
4. The same script assigns every building to the buurt that holds its centroid (as the 3's stage 6 does), weights it by its number of homes, and writes `data/processed/ZuidHolland_kroon500_woningen.csv` and `_kroon500_gebieden.csv`. `web/build_tiles_30_300.py` puts both on the map.

## Results for Zuid-Holland

32,405 of the 1,797,328 homes (1.8%) have at least 30% canopy within 500 m. The mean over all homes is 12.7%; half of the buildings are below 10.9%.

| | with any home >= 30% | where at least half the homes reach 30% |
|---|---|---|
| gemeenten (50) | 24 | 0 |
| wijken (511 with homes) | 88 | 6 |
| buurten (2,393 with homes) | 172 | 41 |

Wassenaar stands out: 27.3% of its homes reach 30% (mean 26.0%). Next are Rijswijk (8.1%, mean 19.1%), Den Haag (6.1%) and Delft (5.6%, mean 17.2%). The lowest means are in Nieuwkoop (5.9%), Kaag en Braassem (6.1%) and Molenlanden (6.3%).

## Choices

| Choice | Why |
|---|---|
| Per home, within 500 m | The rule is about where people live. A radius measures what the residents have around them, also at the edge of a buurt. 500 m is about a 6-minute walk. |
| From the facade | The buffer runs around the footprint, so a large building gets a larger zone. |
| A crown raster from lidar | The rule is about cover, the ground under crowns. The raster measures it directly, and overlapping crowns count once. |
| Divide by land area | No trees grow on open water, so a home on a lake would otherwise come out too low. Crown over water does not count either. |
| Area = share of homes | As for the 3 and the 300: how many people reach the rule. The mean is in the popup. |
| Across boundaries | The zone does not stop at buurt, gemeente or provincial boundaries; the grid runs 600 m beyond the outermost home. |

## The 30 per buurt (until 19 October 2026)

Before, the map showed each buurt's own canopy cover: crown area in the buurt divided by its CBS land area (`bkb_per_gebied.py`, `kroonbedekking_gebieden.py`, still in the repository). By that measure 8.1% of the land lies under a crown (21,854 of 269,840 ha). No gemeente reaches 30% (Wassenaar 27.9%), and 102 of the 2,509 buurten do. Per home the mean is higher (12.7%), probably because homes stand near trees more often than near meadows and greenhouses.

## Compared with the earlier calculation

Before BKB 2024, the map used an earlier calculation. It added up the `CROWN_AREA` of every NEO crown polygon (2020-2022) that touched a CBS buurt of 2023 and divided by the land area. Per buurt that gave higher values everywhere:

| | Earlier (NEO) | BKB 2024 per buurt |
|---|---|---|
| Delft, same 90 buurten and land area | 24.7% | 21.0% |
| 39 gemeenten with complete data, together | 7.9% | 6.5% |

The earlier calculation was higher in all 39 gemeenten, by a median of 23%, while the ranking hardly differs (r = 0.99 per gemeente, 0.95 per buurt in Delft). It counted a crown on a boundary in full in each buurt it touched and added up overlapping crowns. In Delft its surplus per buurt grows with the length of the buurt boundary (about 33 ha of the 84 ha surplus) and with the amount of crown (about 48 ha). The two sources also differ in year (2020-2022 against 2024) and in how a crown is drawn. Confirming the split exactly needs the NEO crown polygons, which have not been exported yet.

## Caveats

- What counts as a crown (a minimum height, for example) depends on how BKB 2024 was made.
- The land cover legend was checked on the data, not confirmed by the supplier: class 7 is buildings (BAG) and class 8 bridges over water (OpenStreetMap). See the 30's README.
- A 5 m cell counts when its centre lies in the zone; at the edge of a 500 m zone that is a few metres at most.
