# Turks and Caicos Islands — OpenStreetMap places and cities

The named places and the cities of **Turks and Caicos Islands** (TC), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,565 places in 1 part(s) of this repository
- 25 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **4 towns** and 21 smaller settlements, 25 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Cockburn Harbour | town | 21.4983 | -71.5296 |
| Cockburn Town | town | 21.4608 | -71.1400 |
| Providenciales | town | 21.7778 | -72.2612 |
| Yankee Town | town | 21.6444 | -72.4623 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
