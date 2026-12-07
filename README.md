# P1 - Aanbu Khaireni base map and ward data package
Base map and GIS data package data for ward planning in Aanbu Khaireni Rural Municipality, Tanahun

![Base map of Aanbu Khaireni](maps/P1A3.png)

## Deliverables

| File | What it is |
|---|---|
| `P1 A3.pdf` / `.png` | A3 base map (300 dpi): wards, roads by class, rivers, buildings, schools, health facilities, ward table, inset of the Ward 3 bazaar |
| `Anbukhaireni_Boundary.gpkg` | All layers in one GeoPackage, EPSG:32645 |
| `ward_stats_final.csv` | Key numbers per ward |

## Layers in base.gpkg

| Layer | Source | Notes | 
|---|---|---|
| `anbukhaireni_boundary` | localboundries.oknp.org (2020 official map) | Fixed geometries |
| `anbukhaireni_boundary-wards` | OpenStreetMap, `boundary=administrative`, admin_level 9 | Edges differ slightly from `boundary` (different sources) |
| `anbukhaireni_boundary-roads_clean` | OpenStreetMap, `highway=*` | Fields refactored to `osm_id`, `name`, `highway`, `road_class` |
| `buildings_clean` | OpenStreetMap, `building=*` + 30 digitised | `source` = `OSM` or `digitised_google`; geometries fixed |
| `anbukhaireni_boundary-rivers` | OpenStreetMap, `waterway=*` | |
| `schools` | OpenStreetMap, `amenity=school/college` | Points and polygons merged (polygons as point on surface) |
| `anbukhaireni_boundary-healthfacilities` | OpenStreetMap, `amenity=hospital/clinic/…`, `healthcare=*` | Points and polygons merged |
| `ward_stats_final` | Derived | See below |

OSM data downloaded 6 December 2026 with QuickOSM. © OpenStreetMap contributors, ODbL.

## Method

1. Clipped every layer to the municipality boundary and reprojected to WGS 84 / UTM 45N (EPSG:32645).
2. Cleaned road attributes with Refactor fields and grouped OSM highway types into four classes (National, District, Local, Track/Path).
3. Digitised 30 missing buildings in Ward 3 from Google Satellite imagery (7 Dec 2026), with snapping on.
4. Checked validity: 1 self-intersection found and fixed with Fix geometries. 0 errors after.
5. Per ward: building count (centroids, Count points in polygon), road length (Sum line lengths), school and health counts (Count points in polygon), area (`area($geometry)`), road density (road km ÷ km²).

## Ward statistics

| Ward | Area km² | Buildings | Road km | Road km/km² | Schools | Health |
|---|---|---|---|---|---|---|
| 1 | 13.4 | 1,228 | 53.8 | 4.0 | 1 | 0 |
| 2 | 21.6 | 1,149 | 47.0 | 2.2 | 0 | 0 |
| 3 | 10.2 | 1,636 | 44.0 | 4.3 | 4 | 4 |
| 4 | 21.9 | 1,127 | 80.4 | 3.7 | 1 | 0 |
| 5 | 26.2 | 787 | 60.8 | 2.3 | 0 | 0 |
| 6 | 34.6 | 1,141 | 66.1 | 1.9 | 0 | 0 |
| Total | 128 | 7,068 | 352 | 2.8 | 6 | 4 |

**Key finding:** Ward 3 has all 4 mapped health facilities and 4 of 6 schools. Wards 2, 5 and 6 (44% of buildings) have none in OSM.

## Limitations

- **Schools and health facilities are incomplete in OSM.** 6 schools and 4 health facilities for about 22,000 people is far below reality. Counts show what is mapped, not what exists, and need field verification.
- **Buildings:** OSM coverage varies. Only Ward 3 was checked and filled by digitising; other wards may be undercounted.
- **Boundaries:** OSM ward edges and the official municipality boundary don't match exactly at the edges.
- **Roads:** road classes come from OSM tags, which volunteers assign; many rural roads are tagged as tracks.
- **Imagery:** digitising used Google Satellite imagery of unknown date.