# Project structure

```
openLayer-Map-API/
├── index.html            # The page: #map div, OpenLayers CSS, loads main.js
├── main.js               # Map, two tile layers (OpenCycleMap, OpenSeaMap) and the view
├── app.js                # Unused hello-world file from the Docker test
├── package.json          # ol 8.1.0, vite ^7.3.8; scripts start (vite) and build (vite build)
├── Dockerfile            # node:alpine image, copies code to /app, no CMD (unfinished)
├── docker-compose.yml    # app service, mounts ./ at /var/www (unfinished)
├── .dockerignore         # Keeps node_modules, dist, .git, .env out of the image
├── .gitignore            # node_modules/, dist/, .env files
├── README.md             # What it is, how to run, changelog, known issues
├── AGENTS.md             # Main guide for AI agents
├── CLAUDE.md             # Points to AGENTS.md
├── skills/
│   └── task-log-manage/SKILL.md  # How to manage tasks, plans and logs
└── docs/
    ├── analysis.md       # What it does, quality notes, known issues
    ├── architecture.md   # Page, map layers, Vite, Docker
    ├── structure.md      # This file
    ├── tasks/index.md    # Open tasks (empty)
    ├── plans/index.md    # Plans (empty)
    └── logs/             # Finished-work logs ("do not read unless needed")
        ├── index.md
        └── 2026-12-19-docs-analysis-and-fixes.md
```

Generated, not committed: `node_modules/` (after `npm install`) and `dist/` (after `npm run build`).
