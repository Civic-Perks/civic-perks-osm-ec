# Ecuador — OpenStreetMap places and cities

The named places and the cities of **Ecuador** (EC), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 201,003 places in 17 part(s) of this repository
- 21,072 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **23 cities**, **221 towns** and 20,828 smaller settlements, 21,072 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Ambato | city | -1.2422 | -78.6288 |
| Babahoyo | city | -1.8009 | -79.5338 |
| Cuenca | city | -2.8974 | -79.0042 |
| Daule | city | -1.8642 | -79.9804 |
| Durán | city | -2.1688 | -79.8341 |
| Esmeraldas | city | 0.9668 | -79.6524 |
| Guayaquil | city | -2.1901 | -79.8869 |
| Ibarra | city | 0.3520 | -78.1200 |
| La Libertad | city | -2.2207 | -80.9087 |
| La Maná | city | -0.9409 | -79.2244 |
| Latacunga | city | -0.9340 | -78.6146 |
| Loja | city | -3.9968 | -79.2017 |
| Machala | city | -3.2589 | -79.9588 |
| Manta | city | -0.9486 | -80.7191 |
| Milagro | city | -2.1289 | -79.5935 |
| Portoviejo | city | -1.0528 | -80.4534 |
| Quevedo | city | -1.0243 | -79.4664 |
| Quito | city | -0.2202 | -78.5123 |
| Riobamba | city | -1.6733 | -78.6483 |
| Samborondón | city | -1.9613 | -79.7238 |
| San Gabriel | city | 0.5985 | -77.8353 |
| Sangolqui | city | -0.3289 | -78.4484 |
| Santo Domingo de los Tsáchilas | city | -0.2546 | -79.1687 |
| Alamor | town | -4.0182 | -80.0197 |
| Alfredo Baquerizo Moreno | town | -1.8913 | -79.5552 |
| Amaguaña | town | -0.3766 | -78.5056 |
| Amaluza | town | -4.5814 | -79.4269 |
| Archidona | town | -0.9090 | -77.8071 |
| Arenillas | town | -3.5577 | -80.0697 |
| Arenillas | town | -3.5570 | -80.0685 |
| Arosemena Tola | town | -1.1678 | -77.8553 |
| Atacames | town | 0.8689 | -79.8487 |
| Atuntaqui | town | 0.3317 | -78.2184 |
| Azogues | town | -2.7380 | -78.8467 |
| Baba | town | -1.7831 | -79.6793 |
| Baeza | town | -0.4634 | -77.8899 |
| Bahía de Caráquez | town | -0.6000 | -80.4236 |
| Balao | town | -2.9112 | -79.8165 |
| Balsas | town | -3.7613 | -79.8237 |
| Balzar | town | -1.3642 | -79.9041 |
| Baños | town | -1.3980 | -78.4234 |
| Biblián | town | -2.7102 | -78.8908 |
| Bolívar | town | 0.5021 | -77.9051 |
| Bucay | town | -2.2004 | -79.1376 |
| Buenavista | town | -3.3630 | -79.8449 |
| Cabo de Hacha | town | -1.3832 | -80.4582 |
| Cajabamba | town | -1.7015 | -78.7730 |
| Calceta | town | -0.8481 | -80.1640 |
| Calderón | town | -0.1034 | -78.4238 |
| Caluma | town | -1.6328 | -79.2602 |
| Camilo Ponce Enríquez | town | -3.0619 | -79.7462 |
| Carapungo | town | -0.0984 | -78.4531 |
| Cariamanga | town | -4.3260 | -79.5559 |
| Catacocha | town | -4.0503 | -79.6498 |
| Catamayo | town | -3.9867 | -79.3575 |
| Catarama | town | -1.5692 | -79.4750 |
| Cayambe | town | 0.0411 | -78.1429 |
| Cañar | town | -2.5594 | -78.9380 |
| Cañitas | town | -0.8541 | -80.4692 |
| Celica | town | -4.1030 | -79.9559 |

The other 184 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
