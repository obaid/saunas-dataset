# Public Saunas, Bathhouses & Hot Springs in the US and Canada — open dataset

**590 public saunas, bathhouses, hot springs and cold plunge spots** across 56 US states, Canadian provinces and territories (DC included), exported from the live directory **[Saunas.fyi](https://saunas.fyi)**. Free to download as CSV and GeoJSON under the [ODbL 1.0](LICENSE). Data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

- 🌐 Browse it on the site: **[saunas.fyi](https://saunas.fyi)**, with a page for every listing and a city page for every city with 3+ listings
- 📄 [`saunas.csv`](saunas.csv): one row per place (590 rows)
- 🗺️ [`saunas.geojson`](saunas.geojson): the same rows as GeoJSON points (WGS84)
- 🔄 Snapshot date: 2026-12-08

## What's in it

This dataset lists public saunas, bathhouses (banya, Korean spa, Japanese sento-style), hot spring bathhouses, gyms with a sauna and cold plunge spots in the United States (492 rows) and Canada (98 rows). Every row links to its page on [Saunas.fyi](https://saunas.fyi) (`listing_url`), its city page where one exists (`city_url`), and its source element on OpenStreetMap (`osm_url`).

### Categories

| category | meaning | rows |
|---|---|---|
| `sauna` | standalone or public sauna | 400 |
| `hot_spring` | hot spring bathhouse or pool | 82 |
| `gym_with_sauna` | gym or fitness club tagged with a sauna | 57 |
| `bathhouse` | bathhouse / banya / spa with bathing | 47 |
| `cold_plunge` | cold plunge spot | 4 |

### Columns

| column | description | non-empty rows |
|---|---|---|
| `id` | Stable identifier: the OpenStreetMap element (`node/123`, `way/123`, `relation/123`) | 590 |
| `name` | Place name as tagged in OpenStreetMap | 590 |
| `category` | Type of place (see categories below) | 590 |
| `address` | Formatted street address, when tagged | 590 |
| `street` | Street and house number, when tagged | 302 |
| `postcode` | ZIP or postal code, when tagged | 240 |
| `city` | City or town the listing is filed under on the site | 577 |
| `state` | US state or Canadian province/territory | 590 |
| `state_code` | Two-letter state/province code | 590 |
| `country` | `US` or `CA` | 590 |
| `lat` | Latitude (WGS84) | 590 |
| `lon` | Longitude (WGS84) | 590 |
| `website` | Website, when tagged | 229 |
| `phone` | Phone number, when tagged | 184 |
| `opening_hours` | Opening hours in OSM `opening_hours` syntax, when tagged | 135 |
| `fee` | OSM `fee` tag | 90 |
| `wheelchair` | OSM `wheelchair` tag | 31 |
| `amenities` | Amenities derived from OSM tags (semicolon-separated) | 196 |
| `osm_type` | OSM element type | 590 |
| `osm_id` | OSM element id | 590 |
| `osm_url` | Link to the element on openstreetmap.org | 590 |
| `listing_url` | The listing's page on the directory site | 590 |
| `city_url` | The city page on the directory site (cities with 3+ listings have their own page) | 185 |

Empty cells mean the tag isn't present in OpenStreetMap yet. Multi-value fields are semicolon-separated in the CSV and plain values in the GeoJSON.

## Top cities

- [New York, New York](https://saunas.fyi/new-york/new-york/) (22 listings)
- [Seattle, Washington](https://saunas.fyi/washington/seattle/) (14 listings)
- [Seven Lakes, North Carolina](https://saunas.fyi/north-carolina/seven-lakes/) (13 listings)
- [Chelsea, Quebec](https://saunas.fyi/quebec/chelsea/) (8 listings)
- [Lone Pine, California](https://saunas.fyi/california/lone-pine/) (8 listings)
- [Vancouver, British Columbia](https://saunas.fyi/british-columbia/vancouver/) (7 listings)
- [Montreal, Quebec](https://saunas.fyi/quebec/montreal/) (7 listings)
- [Glenwood Springs, Colorado](https://saunas.fyi/colorado/glenwood-springs/) (7 listings)
- [Chicago, Illinois](https://saunas.fyi/illinois/chicago/) (7 listings)
- [San Francisco, California](https://saunas.fyi/california/san-francisco/) (6 listings)

See every state and province at [saunas.fyi/states/](https://saunas.fyi/states/).

## Source and method

1. **Source:** [OpenStreetMap](https://www.openstreetmap.org/), queried through the Overpass API or, when it is unavailable, the QLever or Sophox OSM SPARQL endpoints.
2. **Selection:** places tagged `leisure=sauna`, `amenity=public_bath` or `leisure=spa`, gyms and other venues tagged `sauna=*` (other than `no`), and places whose names mention sauna, banya, bathhouse or cold plunge.
3. **Cleaning:** names, addresses and contact fields are normalized from OSM tags. Each place is assigned to a US state or Canadian province using accurate boundary polygons (with an `addr:state` tie-break near borders) and to a city from its address or official place boundaries. Places outside the US and Canada are dropped.
4. **Privacy:** only places are included. Email addresses and raw OSM tags are left out of this export.
5. **Export:** the same snapshot that powers [Saunas.fyi](https://saunas.fyi) is written to CSV and GeoJSON.

## Update cadence

Saunas.fyi refreshes its OpenStreetMap snapshot weekly. This repository is re-exported from the site's snapshot periodically, and each commit records the snapshot date. For the most current view of any place, use its `listing_url` or the [live directory](https://saunas.fyi).

## Corrections

The data comes from OpenStreetMap, so the best fix is to edit the place directly on [openstreetmap.org](https://www.openstreetmap.org/) (follow the row's `osm_url`). You can also report a problem or add a place through [saunas.fyi/add-a-listing/](https://saunas.fyi/add-a-listing/) or [saunas.fyi/contact/](https://saunas.fyi/contact/).

## License and attribution

This dataset is made available under the **[Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/)**; see [LICENSE](LICENSE). It is derived from OpenStreetMap data, **© OpenStreetMap contributors**, <https://www.openstreetmap.org/copyright>.

If you use or redistribute it, you must:
- credit "© OpenStreetMap contributors" with a link to <https://www.openstreetmap.org/copyright>,
- keep any adapted database you share under the ODbL (share-alike),
- keep it open (you may not apply technical restrictions that limit the rights above).

We'd also appreciate a link to [Saunas.fyi](https://saunas.fyi).

## Citation

> Saunas.fyi (2026). *Public Saunas, Bathhouses & Hot Springs in the US and Canada* [Data set]. Snapshot 2026-12-08. https://saunas.fyi — https://github.com/obaid/saunas-dataset. Data © OpenStreetMap contributors, ODbL 1.0.

```bibtex
@misc{saunas_dataset_2026,
  title        = {Public Saunas, Bathhouses & Hot Springs in the US and Canada},
  author       = {Saunas.fyi},
  year         = {2026},
  howpublished = {\url{https://github.com/obaid/saunas-dataset}},
  note         = {Snapshot 2026-12-08. Derived from OpenStreetMap, © OpenStreetMap contributors, ODbL 1.0. https://saunas.fyi}
}
```
