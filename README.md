# WorldSummits Open Data

**Trails and summits from a mountain social network, 2013–2026.**

### 🗺️ [Open the WorldSummits Atlas](https://ricardovb.github.io/worldsummits-open-data/)

[![WorldSummits Atlas](docs/atlas.png)](https://ricardovb.github.io/worldsummits-open-data/)

The Atlas is a single web page (`index.html`) that draws everything in this repository on a map: search
summits, huts and trails, see elevation profiles and download any track as GPX. It reads the data files
directly, with no server and no build step.

## The story

WorldSummits (worldsummits.net) was a mountain social network with a summit viewer and a route recorder
app. It ran from 2013 until it closed in 2026. Before closing, every user with activity received their own
archive by email and the copies of their personal data were deleted. This repository is the part that can
be shared, so the mountain data does not disappear with the project.

## What is inside

| Path | Contents |
|---|---|
| `pois/pois.csv` | 9,401 points of interest: summits, huts, passes, water sources, viewpoints… |
| `sectors/` | 8,512 trail sectors (path segments), GeoJSON by region; `poi_to_poi` says whether a sector joins two points of interest |
| `routes/` | 124 routes recorded by the author: GPX files and `routes.csv` |
| `lists/` | Summit lists: Seven Summits, eight-thousanders, Pyrenees 3000ers, Iberian prominence top 100 |
| `ranges/ranges.csv` | Mountain range names |
| `stats/` | Anonymous aggregate statistics of the platform |
| `index.html` | The WorldSummits Atlas |

Coordinates are WGS 84. Altitudes and distances are in metres unless the column says `km`.

## Privacy

No personal data of users is included: no names, emails, photos, tracks or individual activity. Points
added by users are published without saying who added them. The author's routes have no timestamps and
at least their first and last 200 m are removed. Statistics broken down by summit or country only include figures
coming from at least 5 people.

If something here should not be public, please [open an issue](https://github.com/ricardovb/worldsummits-open-data/issues).

## Data quality

This is real data from a community project, as it was stored: it contains errors and duplicates, the
`country` column is often empty, and user-added names have only been filtered roughly.
**Do not rely on it for navigation in the mountains.**

## Author

**Ricardo Valles** ([@ricardovb](https://github.com/ricardovb)) created WorldSummits and ran it for
thirteen years. Mountaineer and developer, with 126 different summits logged on the platform, the highest
of them Alpamayo (5,947 m).

Thanks to everyone who walked, recorded, photographed and added places to WorldSummits.

## Sources and attribution
The `source` column of `pois.csv`:

| source | points | origin and licence |
|---|---|---|
| `worldsummits-users` | 2,574 | added by WorldSummits users |
| `worldsummits-owner` | 1,290 | added by the author |
| `geonames` | 2,676 | [GeoNames](https://www.geonames.org), CC BY 4.0 |
| `wikipedia` | 1,553 | extracted from [Wikipedia](https://www.wikipedia.org), CC BY-SA |
| `camptocamp` | 1,308 | [Camptocamp.org](https://www.camptocamp.org), CC BY-SA |

Coordinates and altitudes are as stored in WorldSummits and may contain errors. The `country` column is often empty, and user-added names have only been
filtered roughly. Do not rely on them for navigation.

## Licence

[Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (see `LICENSE`).
Attribute as "WorldSummits, Ricardo Valles", plus the original source shown above.
