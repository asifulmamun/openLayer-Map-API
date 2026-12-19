# Analysis

Checked on 2026-12-19 at commit `d16d7e3` (plus the fix commit `82e0638`).

## What it is

A practice project by asifulmamun from 30 September 2023 (two commits: "openlayer try" and "docker problem"). It tries out OpenLayers in the browser and tries to run Node inside Docker.

- `index.html` has one `#map` div (400 px high) and loads `main.js` as an ES module plus the OpenLayers stylesheet.
- `main.js` builds a map with two `TileLayer`s using the `OSM` source class:
  1. **OpenCycleMap** tiles from Thunderforest (`tile.thunderforest.com/cycle`), which need an API key.
  2. **OpenSeaMap** sea marks (`tiles.openseamap.org/seamark`), transparent, drawn on top.
- The view is in Web Mercator (EPSG:3857), centred near Saint-Nazaire, France, zoom 15, max zoom 18. This is the OpenLayers "Localized OpenStreetMap" example code.
- Vite serves the page (`npm start`) and bundles it (`npm run build`).
- `Dockerfile` + `docker-compose.yml` build a `node:alpine` image, but nothing is started inside it (see Known issues).

## What works

- `npm install`, `npm start` and `npm run build` work on Node 22 with Vite 7 (checked 2026-12-19).
- OpenSeaMap tiles need no key.

## Quality notes

- No lockfile is committed, so installs pick the newest matching versions.
- `app.js` is unused (`console.log('Hello Duniya!')`), left from the Docker test.
- The README was mostly Docker command notes; it is now a full guide (see README.md).
- No tests, no linting.

## Fixed in this pass (`82e0638`)

- Vite `^3.2.3` → `^7.3.8`: the old dev server and its esbuild had public advisories that let other websites read files or responses from a running dev server. `npm audit` now reports 0 issues.
- Empty `.gitignore` now ignores `node_modules/`, `dist/` and `.env` files.
- New `.dockerignore` keeps host `node_modules`, `dist` and `.git` out of the image.

## Known issues (not changed)

- **No API key for Thunderforest.** `main.js` has a placeholder text in place of the key, so the OpenCycleMap layer shows "API Key Required" tiles. No real key was ever committed. Fixing it means getting a key and reading it from a git-ignored `.env` (`VITE_THUNDERFOREST_API_KEY`); left as is because it changes behaviour and needs the owner's key.
- **Docker does not serve the app.** The `Dockerfile` copies the code to `/app` but has no `CMD`, so the default `node` command starts and exits at once. `docker-compose.yml` mounts the project at `/var/www`, a different folder from `/app`, and maps no port. `version: '3'` is obsolete in Compose v2 (only a warning).
- The stylesheet is linked as `node_modules/ol/ol.css` from HTML; it works with Vite, but importing it from `main.js` is the usual way.
