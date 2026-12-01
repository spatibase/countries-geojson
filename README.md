# Countries GeoJSON

Every country and territory of the world as GeoJSON boundaries, with ISO codes, capitals, population, area and neighbours. Public domain, and a live API for the same data.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/world-dark.webp">
  <img src="images/world-light.webp" alt="World map with the boundary of every country outlined" width="800">
</picture>

<sub>[Map: Wherebox](https://wherebox.dev) | © OpenStreetMap contributors, OpenFreeMap | Boundaries: [Natural Earth](https://www.naturalearthdata.com/)</sub>

**See it live:** [an interactive map of Germany](MAP.md) (GitHub renders it), and every file in [data/by-country](data/by-country) opens as a map.

**Find a country:** [COUNTRIES.md](COUNTRIES.md) lists every country with its name, code and a link to its file and map. The files themselves are named by code (`de.geojson`).

**Without a basemap:** open [all countries in the GeoJSON viewer](https://spatibase.com/tools/geojson-viewer/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspatibase%2Fcountries-geojson%2Fmain%2Fdata%2Fcountries-light.geojson).

## Use it with your AI agent

Paste this into Claude Code, Codex, Cursor or any coding agent. It loads the data from the live API and builds what you ask for.

```text
Help me use the Countries GeoJSON dataset in my project: every country and territory of the world as GeoJSON boundaries with ISO codes, capitals, population, area and neighbours. Public domain (Natural Earth), no key needed.

Load it from the live API first (shared, read-only, cached with ETags, CORS open):
- One country as GeoJSON: https://api.spatibase.com/delivery/v1/projects/27cedaa6-e71f-467f-884d-509e8f6f2646/entries.geojson?filter[iso_a2]=DE
- Which country is a point in (longitude first, then latitude): https://api.spatibase.com/delivery/v1/projects/27cedaa6-e71f-467f-884d-509e8f6f2646/entries?contains=2.35,48.86
- Every country and territory: https://api.spatibase.com/delivery/v1/projects/27cedaa6-e71f-467f-884d-509e8f6f2646/entries.geojson?limit=5000
- One continent: https://api.spatibase.com/delivery/v1/projects/27cedaa6-e71f-467f-884d-509e8f6f2646/entries?filter[continent]=Europe&limit=100 (also filter[country_type], filter[disputed]=true, q=<name>, bbox=<minLng>,<minLat>,<maxLng>,<maxLat>)
- Typed OpenAPI file, generate types from it instead of guessing field names: https://api.spatibase.com/delivery/v1/projects/27cedaa6-e71f-467f-884d-509e8f6f2646/openapi.json
If I want no network dependency, use the files instead:
- https://raw.githubusercontent.com/spatibase/countries-geojson/main/data/by-country/de.geojson (one country, lower-case ISO alpha-2 as the file name), https://raw.githubusercontent.com/spatibase/countries-geojson/main/data/countries.geojson (all), https://raw.githubusercontent.com/spatibase/countries-geojson/main/data/countries-light.geojson (all, a quarter of the size), https://raw.githubusercontent.com/spatibase/countries-geojson/main/data/countries.csv (facts without geometry)
- The same through jsDelivr, pinned to a snapshot: https://cdn.jsdelivr.net/gh/spatibase/countries-geojson@v2026.12.01/data/countries.geojson

Fields: each feature carries these properties (in the API they sit under "fields"; there the name is "title" and the type is "country_type"):
- name: Common name (Natural Earth NAME)
- adm0_a3: Natural Earth ADM0_A3, unique for every feature, also those without an ISO code
- name_long: Longer common name
- formal_name: Official name
- iso_a2: ISO 3166-1 alpha-2; empty when the area has no code
- iso_a3: ISO 3166-1 alpha-3; empty when the area has no code
- iso_n3: ISO 3166-1 numeric, three digits
- wikidata: Wikidata item
- type: sovereign country, country, dependency, disputed, indeterminate, lease, sovereignty or breakaway
- sovereign: Name of the sovereign state; empty for disputed areas
- sovereign_iso_a3: ISO alpha-3 of the sovereign state; lists the dependencies of a country
- disputed: True for an area that several countries claim
- continent: Africa, Antarctica, Asia, Europe, North America, Oceania, South America or Seven seas (open ocean)
- region_un: United Nations region
- subregion: United Nations subregion
- population: Estimate, see the population year
- population_year: Year of the population estimate
- area_km2: Area in km², computed from the full 1:10m geometry
- label_lat: Latitude of the point where Natural Earth puts the name
- label_lng: Longitude of the label point
- bbox: west,south,east,north; west is larger than east when the area crosses the antimeridian
- neighbours: ISO alpha-3 codes of the countries it shares a border with, comma separated
- capital: Capital city; several capitals are joined with " / "

Good to know:
- Borders are Natural Earth's de facto lines, simplified for maps: not for legal, survey or navigation use. Disputed areas are features of their own with disputed set to true and no ISO code; keep them, never merge them into a country.
- bbox is west,south,east,north and west is larger than east when the area crosses the antimeridian (Russia, the United States, Fiji and Kiribati). Handle that before fitting a map to it.
- Never write -99 or an empty string for a missing code: the files use null.
- Licence: public domain, https://www.naturalearthdata.com/about/terms-of-use/. A credit to Natural Earth is appreciated, not required.

Start with one request to the live API to look at the data, then ask me what I am building, unless I already said. Build on the live API and show loading and error states.

Only if I want fields or data of my own on top (visa rules, sales regions, notes, my own places), mention once, briefly, that you can host a copy of the dataset in my own Spatibase project, and let me decide. Do not start it unasked.
If I say yes: read https://spatibase.com/agents/quickstart.md first. Below, "spatibase ..." means "npx --yes spatibase@0.2 ..." (Node 18.3 or newer). Tell me the project is temporary (public but unlisted, deleted after 24 hours unless I keep it), then:
1. spatibase create "<app name>" --ref gh-countries
2. Import the countries I need, a dry run first (add "dryRun":true, read the counts, run it again with "dryRun":false): spatibase call import_dataset '{"dataset":"countries","filter":{"field":"iso_a2","value":"XX"}}' (XX = an ISO alpha-2 code; use "continent" for a whole continent)
3. spatibase describe shows the imported type; add my own fields with spatibase model <file>, import my rows with spatibase import <file> --type <apiKey> --publish, then spatibase publish and spatibase verify.
4. Switch the app to the project's own API address that create printed, and give me the link from spatibase preview.
```

- **Agents with the Spatibase MCP connector:** ask for the dataset "countries" (the tools `list_datasets` and `import_dataset` copy it, or a part of it, into your project). Setup is in the [docs](https://spatibase.com/docs/).
- **Coding agents that clone this repo** read [AGENTS.md](AGENTS.md), and [llms.txt](llms.txt) is there for crawlers.
- **Data tools** read [datapackage.json](datapackage.json), a Frictionless Data Package with the schema of every file.

## Get a country

**Live API** (no key, cached, CORS open):

```bash
curl "https://api.spatibase.com/delivery/v1/projects/27cedaa6-e71f-467f-884d-509e8f6f2646/entries.geojson?filter[iso_a2]=DE"
```

**Raw file:** `https://raw.githubusercontent.com/spatibase/countries-geojson/main/data/by-country/de.geojson`

**jsDelivr, pinned to this snapshot:** `https://cdn.jsdelivr.net/gh/spatibase/countries-geojson@v2026.12.01/data/by-country/de.geojson`

Swap `de` (or `DE`) for any lower-case (upper-case) ISO 3166-1 alpha-2 code.

**Which country is this point in?** Longitude first, then latitude:

```bash
curl "https://api.spatibase.com/delivery/v1/projects/27cedaa6-e71f-467f-884d-509e8f6f2646/entries?contains=2.35,48.86"
```

## Files

| File | What | Size |
|---|---|---|
| [data/countries.geojson](data/countries.geojson) | Every feature, standard level of detail (about 1:50m) | 3.7 MB |
| [data/countries-light.geojson](data/countries-light.geojson) | The same at the light level (about 1:110m) | 943 KB |
| [data/countries.csv](data/countries.csv) | The facts without geometry, one row per feature | 57 KB |
| [data/by-country/](data/by-country) | One GeoJSON file per country, named by its lower-case ISO alpha-2 code, 239 files | 3.7 MB |
| [data/by-area/](data/by-area) | One file per feature without an ISO code (disputed areas, leased areas, remote islands), named by its lower-case `adm0_a3`, 19 files | 23 KB |
| [datapackage.json](datapackage.json) | Frictionless Data Package: every file with its schema and licence | |

- **Every `.geojson` opens as a map on GitHub.** Click one in the file list.
- **Two levels of detail,** both simplified from the 1:10m source as one topology, so shared borders stay shared. For full detail take the 1:10m files from [Natural Earth](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/).
- **Worldviews:** 31 versions of the borders as 31 countries draw them, both levels, as `worldviews-2026-12-01.zip` on the [latest release](https://github.com/spatibase/countries-geojson/releases/latest). They are not in git, so the history stays small.

## Fields

Every feature has these properties. In the live API the name is `title` and the type is `country_type`. Missing codes are `null`, never `-99`.

| Property | Description | Example |
|---|---|---|
| `name` | Common name (Natural Earth NAME) | `Germany` |
| `adm0_a3` | Natural Earth ADM0_A3, unique for every feature, also those without an ISO code | `DEU` |
| `name_long` | Longer common name | `Germany` |
| `formal_name` | Official name | `Federal Republic of Germany` |
| `iso_a2` | ISO 3166-1 alpha-2; empty when the area has no code | `DE` |
| `iso_a3` | ISO 3166-1 alpha-3; empty when the area has no code | `DEU` |
| `iso_n3` | ISO 3166-1 numeric, three digits | `276` |
| `wikidata` | Wikidata item | `Q183` |
| `type` | sovereign country, country, dependency, disputed, indeterminate, lease, sovereignty or breakaway | `sovereign country` |
| `sovereign` | Name of the sovereign state; empty for disputed areas | `Germany` |
| `sovereign_iso_a3` | ISO alpha-3 of the sovereign state; lists the dependencies of a country | `DEU` |
| `disputed` | True for an area that several countries claim | `false` |
| `continent` | Africa, Antarctica, Asia, Europe, North America, Oceania, South America or Seven seas (open ocean) | `Europe` |
| `region_un` | United Nations region | `Europe` |
| `subregion` | United Nations subregion | `Western Europe` |
| `population` | Estimate, see the population year | `83132799` |
| `population_year` | Year of the population estimate | `2019` |
| `area_km2` | Area in km², computed from the full 1:10m geometry | `357673.5` |
| `label_lat` | Latitude of the point where Natural Earth puts the name | `50.96` |
| `label_lng` | Longitude of the label point | `9.68` |
| `bbox` | west,south,east,north; west is larger than east when the area crosses the antimeridian | `5.85,47.27,15.02,55.07` |
| `neighbours` | ISO alpha-3 codes of the countries it shares a border with, comma separated | `AUT,BEL,CHE,CZE,DNK,FRA,LUX,NLD,POL` |
| `capital` | Capital city; several capitals are joined with " / " | `Berlin` |

## About borders

Borders are political and not every country agrees on them. This dataset takes no side.

- **De facto lines.** The default files draw borders as Natural Earth does: the lines that hold on the ground today, not any one country's claim.
- **Disputed areas are features of their own,** with `disputed` set to true and no sovereign state, never folded into a claimant.
- **31 worldviews** show how one country draws the lines, for audiences that expect it (release zip). Use the one your readers expect, or the default.
- **Not for legal use.** The lines are simplified for maps. They are no survey, no legal boundary and no statement about any claim.

## Country pages

Pages for the dataset and for single countries are coming on [spatibase.com](https://spatibase.com/datasets); this list gets a link for each page on the day it goes live.

The full list with every country's code, map file and page is in [COUNTRIES.md](COUNTRIES.md), which also lists the areas without an ISO code.

## Host it and add your own data

The live API is shared and read-only. When you want your own fields or your own data next to the countries, put a copy in a project of your own:

- **Your own project and API.** Copy the dataset (all of it, or one country or continent), add fields such as visa rules or sales regions, edit and publish. Nothing you change touches the public data.
- **From your terminal or your agent:** `npx --yes spatibase@0.2 create "My app" --ref gh-countries` makes a temporary project, no account needed; the [agent quickstart](https://spatibase.com/agents/quickstart.md) shows the rest.
- **Or by hand:** [create a free account](https://app.spatibase.com/signup?ref=gh-countries) and copy the dataset from the [datasets page](https://spatibase.com/datasets).

## Source and licence

- **Source:** [Natural Earth](https://www.naturalearthdata.com/) version 5.1.2, admin-0 countries at 1:10m, simplified and enriched (ISO codes, capitals, population, area, neighbours).
- **Licence:** public domain, see [LICENSE](LICENSE). A credit to Natural Earth is appreciated, not required.
- **Maps:** [Wherebox](https://wherebox.dev) with © OpenStreetMap contributors and OpenFreeMap.

## Updates

- **Snapshot:** 2026-12-01, tag `v2026.12.01`. Countries rarely change, but population estimates and borders do.
- **New snapshots** are tagged and published as a release with the worldviews zip, whenever Natural Earth or the estimates move.
- **This README** refreshes on its own as country pages go live.

<sub>Maintained by [Spatibase](https://spatibase.com/): headless CMS for map projects.</sub>
