# Architecture

## Pieces

```
Browser
  └─ index.html ── <link> node_modules/ol/ol.css
                └─ <script type="module"> main.js
                        └─ ol (OpenLayers 8.1.0)
                             Map
                              ├─ TileLayer(OSM source → Thunderforest OpenCycleMap, needs API key)
                              └─ TileLayer(OSM source → OpenSeaMap sea marks, transparent)
                             View(EPSG:3857, centre near Saint-Nazaire, zoom 15, maxZoom 18)

Vite (dev dependency)
  npm start      → dev server, resolves bare imports like 'ol/Map.js'
  npm run build  → static files in dist/ (index.html + hashed JS and CSS)
```

There is no backend and no API of its own: the "API" in the repo name means the OpenLayers JavaScript API and the public tile servers.

## Data flow

1. The browser loads `index.html` from Vite.
2. `main.js` creates the map in the `#map` div.
3. OpenLayers asks each tile server for `{z}/{x}/{y}.png` tiles for the visible area and draws the sea-mark layer over the cycle-map layer.
4. Attribution links (OpenCycleMap, OpenSeaMap, OpenStreetMap) are shown in the map corner.

## Docker (unfinished)

- `Dockerfile`: `FROM node:alpine`, `WORKDIR /app`, `COPY . /app`, no `CMD`.
- `docker-compose.yml`: one `app` service built from the Dockerfile, project folder mounted at `/var/www`, no ports.
- Result: the container exits right after start. See Known issues in [analysis.md](analysis.md).

## Configuration

- Thunderforest key: currently a placeholder string inside the tile URL in `main.js`.
- No `.env` is used yet; `.env` files are git-ignored for when one is added.
