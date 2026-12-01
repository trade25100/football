# Football Kits API

![Project logo](assets/logo.svg)

**One API. Every Club. Every Kit.**

![Status](https://img.shields.io/badge/status-initial%20catalogue-yellow)
![Hosting](https://img.shields.io/badge/hosting-GitHub%20Pages-blue)
![Format](https://img.shields.io/badge/data-JSON-green)

## Contents
[Overview](#overview) · [Coverage](#coverage) · [Endpoints](#endpoints) · [Installation](#installation) · [Data model](#data-model) · [Sources and rights](#sources-and-rights) · [Contributing](#contributing) · [Roadmap](#roadmap) · [License](#license)

## Overview
An independent project aiming to centralize official European football equipment for the 2026–2027 season. This release is a static website and JSON catalogue, not a deployed REST backend. This release indexes 43 kit records from 15 clubs using Football Kit Archive and an official PSG announcement. Archive entries are secondary sources, not independently official-verified. The five leagues are represented, but coverage is incomplete.

Implemented: bilingual English/French interface, responsive layout, light/dark theme, client-side search, filters by league, country, season, brand and equipment type, latest-added sorting, pagination, static JSON resources and OpenAPI description. Filters become useful as verified records are added.

## Coverage
| League | Country |
|---|---|
| Premier League | England |
| La Liga | Spain |
| Bundesliga | Germany |
| Serie A | Italy |
| Ligue 1 | France |

Equipment types: `home`, `away`, `third`, `training`, `training-jacket`, `tracksuit`.

## Endpoints
All paths are relative to the repository's published Pages URL.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/v1/clubs.json` | Club collection |
| GET | `/api/v1/kits.json` | Product collection |
| GET | `/api/v1/leagues.json` | Target leagues |
| GET | `/api/v1/brands.json` | Brand collection |
| GET | `/api/openapi.json` | OpenAPI description |

The leading slash above denotes the project root, not the domain root. Use the repository prefix on GitHub Pages. No dynamic ID routes, query filters or server pagination are implemented. Proposed future REST routes include `/api/v1/clubs/{id}`, `/api/v1/clubs/{id}/kits`, `/api/v1/kits/{id}` and `/api/v1/kits?season=2026-2027&type=home&brand=adidas`.

The actual kit collection contains 43 entries. Each has a source_url. Most photos are accessible via external source links, not embedded. One PSG remote image is attempted, with a source-link fallback; remote availability is untested.

## Installation
Extract the archive, open a terminal in its root and run:
```sh
python -m http.server 8000
```
Open http://localhost:8000. Python is only a local static file server. No dependencies, database, build step, API keys or environment variables are required.

```sh
curl http://localhost:8000/api/v1/kits.json
curl http://localhost:8000/api/v1/leagues.json
```

### GitHub Pages deployment
Create a public repository, upload the extracted files (including `.nojekyll`) to its root, then select Settings → Pages → Deploy from a branch → main → / (root). Save. The expected URL is `https://USERNAME.github.io/REPOSITORY/`. Replace placeholders with your own values. The site has not been deployed by the archive author.

## Data model
The following is a field template, not an actual product or valid record. Assign stable IDs and verified required fields before adding a record. Unknown optional values must be null.
```json
{
  "id": null,
  "club_id": null,
  "brand_id": null,
  "season": null,
  "type": null,
  "name": null,
  "image_url": null,
  "description": null,
  "price": null,
  "sizes": null,
  "shop_url": null,
  "release_date": null,
  "added_at": null,
  "source_url": null,
  "verified_at": null
}
```
Club records: `id`, `name`, `country`, `league_id`, `logo_url`, `source_url`, `verified_at`. Brand records: `id`, `name`, `source_url`. Product records reference club and brand IDs. Price, when known, is an object with numeric `amount` and ISO currency `currency`; sizes are an array of strings. Dates use ISO 8601. `added_at` is the catalogue insertion date, not the release date.

## Project structure
```text
index.html
assets/
  logo.svg
  style.css
  app.js
api/
  openapi.json
  v1/
    clubs.json
    kits.json
    leagues.json
    brands.json
.nojekyll
README.md
```

## Sources and rights
Collect from official club shops, manufacturer announcements and official league websites. Record the source URL and verification date. Confirm season, product variant, currency and availability. Do not infer missing data. Respect website terms, robots policies and rate limits. Public availability of an image does not grant redistribution rights. Obtain appropriate permission before hosting or embedding product images and club logos. The project logo is generic. No third-party photos are bundled; one remote PSG image is referenced, with no established reuse license. Remove it if permission is required.

## Contributing
Open an issue or pull request with primary-source evidence. Validate JSON syntax, unique IDs and references; verify the interface locally. Do not submit guessed prices, sizes, images or release dates.

## Roadmap
- [ ] Create verified European club database
- [ ] Populate the five target leagues
- [ ] Collect official 2026–2027 kits
- [ ] Add training equipment
- [ ] Integrate authorized product imagery
- [x] Implement client-side filters
- [x] Add static OpenAPI description
- [ ] Add interactive Swagger UI and dynamic REST backend
- [ ] Deploy public API catalogue
- [ ] Expand to other European leagues

## License
No license has been selected by the project owner. Choose a software license before inviting reuse; third-party data, trademarks and imagery may have separate rights.

## Disclaimer
Independent, unofficial project. Not affiliated with any club, league or equipment manufacturer. Product information may change; consult official shops for current details. The slogan expresses the project's ambition, not current coverage.
