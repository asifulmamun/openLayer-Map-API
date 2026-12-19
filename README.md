# OpenLayers Map API (practice)

A small practice project that shows an [OpenLayers](https://openlayers.org/) map in the browser. The map has two tile layers: **OpenCycleMap** (from Thunderforest) and **OpenSeaMap** sea marks drawn on top. The page is served and built with [Vite](https://vite.dev/). The code follows the OpenLayers "Localized OpenStreetMap" example.

The repo also holds a first try at running the project in Docker, which is not finished (see Known issues).

## Who and when

Made by **asifulmamun** on **30 September 2023**, in two commits: `69b0a08` "openlayer try" and `d16d7e3` "docker problem". Docs and fixes were added on 19 December 2026.

## What you need

- [Node.js](https://nodejs.org/) 20.19 or newer (22.12+ also works) with npm.
- Optional: a free [Thunderforest API key](https://www.thunderforest.com/docs/apikeys/) to see the cycle map tiles.

## Run it step by step

1. Get the code:
   ```
   git clone https://github.com/asifulmamun/openLayer-Map-API.git
   cd openLayer-Map-API
   ```
2. Install the packages:
   ```
   npm install
   ```
3. Start the dev server:
   ```
   npm start
   ```
4. Open the address Vite prints, usually http://localhost:5173. You should see a map near Saint-Nazaire, France.
5. Optional, to see the cycle map: open `main.js` and put your Thunderforest key after `?apikey=` in place of the placeholder text. Do not commit a real key.
6. To make a static build:
   ```
   npm run build
   ```
   The files are written to `dist/`. Serve that folder with any static web server (for example `npx vite preview`).

Without a key the OpenCycleMap layer shows "API Key Required" tiles; the OpenSeaMap layer works without a key.

## Files

| File | What it does |
|---|---|
| `index.html` | The page with the `#map` div |
| `main.js` | Builds the map, its two layers and the view |
| `package.json` | OpenLayers 8.1.0 and Vite; `start` and `build` scripts |
| `Dockerfile`, `docker-compose.yml` | Unfinished Docker setup |
| `app.js` | Unused hello-world file |

More detail: [docs/analysis.md](docs/analysis.md), [docs/architecture.md](docs/architecture.md), [docs/structure.md](docs/structure.md). AI agents start at [AGENTS.md](AGENTS.md).

## Docker notes (unfinished)

`docker-compose up -d` builds an image from `node:alpine` and copies the code into it, but the container stops right away because nothing is started inside it. Use the npm steps above to run the map.

Useful commands from the original notes:

```
docker-compose up -d            # build and start
docker-compose up -d --build    # rebuild after a Dockerfile change
docker build -t openlayer .     # build the image only
docker images                   # list images
docker run -it --name openlayercontainer openlayer sh   # open a shell in a new container
docker start openlayercontainer                         # start it again
docker exec -it openlayercontainer sh                   # shell into a running container
docker stop openlayercontainer
docker ps -a                    # list all containers
```

## Changelog — fixes applied

- `82e0638` (2026-12-19): Vite updated from `^3.2.3` to `^7.3.8`. The old Vite dev server and its esbuild had public security advisories that could let other websites read files or responses from a running dev server; `npm audit` now reports no issues. The app code did not change. Also filled the empty `.gitignore` (`node_modules/`, `dist/`, `.env` files) and added a `.dockerignore`.
- 2026-12-19: Added this README, `AGENTS.md`, `CLAUDE.md`, `skills/` and `docs/`.

## Known issues / security notes

- **Thunderforest key missing.** `main.js` has placeholder text instead of an API key, so the cycle map layer does not show real tiles. No real key was ever committed to this repo. If you add one, keep it out of git (for example a git-ignored `.env` with `VITE_THUNDERFOREST_API_KEY`).
- **Docker does not serve the app.** The `Dockerfile` has no `CMD`, the compose file mounts the code at `/var/www` while the image uses `/app`, and no port is mapped.
- Vite now needs Node.js 20.19+ or 22.12+.
- No `package-lock.json` is committed, so installs pick the newest matching versions.
- Keep the Vite dev server on your own machine; do not start it with `--host` on a shared network.
