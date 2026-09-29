# The 30: canopy cover

**Question:** is at least 30% of every neighbourhood covered by tree crowns?

```
canopy cover = crown area ÷ land area × 100%
```

per CBS buurt, using the NEO crown polygons.

## How it is made (FME, for now)

The workbench [`indicator_30_kroonbedekking/fme/30_2024.fmw`](https://github.com/RobertoTjesse/3-30-300-regel/tree/master/indicator_30_kroonbedekking) writes `30_regel_v2.gdb`, the version the web map uses (`30_2025.fmw` is a later version of the workbench):

1. Crown polygons from the NEO tree data (table `BOMEN_KRONEN`, field `CROWN_AREA`).
2. Buurt boundaries and land area (`oppervlakte_land_in_ha`) from the CBS Wijk- en Buurtkaart 2023.
3. Per wijk and buurt: the sum of the crown areas of all crowns that **touch** the area.
4. Divided by the land area.

`web/build_tiles_30_300.py` then carries crown and land area over to the map's gemeenten, wijken and buurten (2025) in proportion to overlapping area, so the 3, the 30 and the 300 show exactly the same polygons. An area only gets a value when at least half of it is covered by buurten with crown data.

## Choices

| Choice | Why |
|---|---|
| Per CBS buurt | The paper asks for 30% per neighbourhood; the CBS buurt is the smallest official unit and is the same nationwide. |
| Crown polygons, not tree points | The rule is about cover, i.e. area. |
| Divide by land area | No trees grow on open water; a buurt with a lake would otherwise come out too low. |
| Whole crown counts if it touches the buurt | Simple and fast in the database; see the double counting below. |

## Known issues

- **Missing values (an FME bug, not missing data).** The workbench looks up each area's boundary in `GRENZEN.CBS_WIJKKAART_2022_VERSIE3` using its **2023** code. Buurten and wijken with a new code in 2023 are not found: 114 of the 115 buurten without crowns (all of Voorne aan Zee, 28 buurten in Schiedam, 7 in Westland, 5 in Leiderdorp, 3 in Pijnacker-Nootdorp, 1 in Delft; the 115th is Katwijk beach). The crown data itself is complete. On the map these areas are grey ("geen gegevens").
- **Double counting on boundaries.** A crown across a buurt boundary counts fully in both; one small buurt reaches 282%.
- **Moved boundaries.** Where a boundary moved between 2022 and 2023 but the code stayed, crowns are counted in the old polygon but divided by the new land area.
- Not repeatable by others yet (FME and a non-public database).

## Planned: open source

Clip the crowns to each area instead of counting every crown that touches it, sum, and divide by the CBS land area, directly on the map's areas. This fixes all three issues above. An open alternative for the purchased NEO crowns: derive crowns from the AHN (height above ground) or the classified AHN point cloud. See [`IMPROVEMENTS.md`](https://github.com/RobertoTjesse/3-30-300-regel/blob/master/indicator_3_bomen/IMPROVEMENTS.md).
