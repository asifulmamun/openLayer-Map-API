# AGENTS.md

Main guide for AI coding agents working on **openLayer-Map-API**.

## Project in one line

A small practice project: a single web page that shows an [OpenLayers](https://openlayers.org/) map with two tile layers (OpenCycleMap from Thunderforest, OpenSeaMap sea marks on top), served and built with Vite. It is based on the OpenLayers "Localized OpenStreetMap" example. There is also an unfinished Docker setup.

## Read first

- [docs/analysis.md](docs/analysis.md): what it does, quality notes, known issues.
- [docs/architecture.md](docs/architecture.md): how the page, map layers, Vite and Docker fit together.
- [docs/structure.md](docs/structure.md): full file map.
- [docs/tasks/index.md](docs/tasks/index.md) and [docs/plans/index.md](docs/plans/index.md): open work.

Do not read `docs/logs/` by default (see below).

## How to run

Node.js 20.19+ (or 22.12+), then `npm install` and `npm start`, and open the address Vite prints (default http://localhost:5173). `npm run build` writes a static site to `dist/`. Full steps are in [README.md](README.md).

## Rules

- Map code lives in `main.js`; the page is `index.html`. `app.js` is an unused hello-world file from the Docker test.
- The OpenCycleMap layer needs a Thunderforest API key. Never commit a real key: read it from a Vite env variable (`import.meta.env.VITE_...`) in a git-ignored `.env` file if you add one.
- Keep the Vite dev server local. Do not run it with `--host` on a shared network.
- No automated tests. Check by hand: `npm start` shows the map and `npm run build` succeeds.
- Do not rewrite git history or force-push. Write docs and code comments in English.

## Docs, tasks, plans and logs (the release-log convention)

The owner uses the same convention in all their projects:

- `docs/tasks/` holds one file per task plus `docs/tasks/index.md`. Prepare frontend and backend tasks before starting work.
- `docs/plans/` holds larger designs, linked from `docs/plans/index.md` and from the tasks they create.
- When a task is finished it becomes a **log**: `docs/logs/YYYY-MM-DD-slug.md` (what was done, files, result, open issues), with a row added to `docs/logs/index.md`. Together the logs are the project's release log.
- Log files and the logs index start with a **"do not read unless needed"** header.

Why: tasks and plans keep the next agent focused on what is open; the logs keep a full history of what changed and why without anyone having to dig through git; and the "do not read" header stops agents from loading old logs into context on every run, which saves tokens. Open a log only when the index or a task points to it.

Future agents must keep this going: every finished task gets a log and an index row. Use the skill in [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md).
