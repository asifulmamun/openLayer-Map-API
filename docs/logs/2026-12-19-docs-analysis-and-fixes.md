> Do not read unless needed. This is a finished-work log; open it only when the logs index or a task points here.

# 2026-12-19: docs, analysis and safe fixes

## Done

- Analysed the page, map code, Vite setup, Docker files and git history.
- Added `docs/analysis.md`, `docs/architecture.md`, `docs/structure.md`, `docs/tasks/`, `docs/plans/`, `docs/logs/`.
- Added `AGENTS.md` (main agent file, with the task/plan/log convention and why), `CLAUDE.md` (links to AGENTS.md), `skills/task-log-manage/SKILL.md`.
- Rewrote `README.md`: what it is, who/when, step-by-step run, Docker notes, changelog of fixes, known issues.
- Code fixes in commit 82e0638 (no feature change):
  - vite `^3.2.3` → `^7.3.8` (dev-server security advisories; `npm audit` 0 issues)
  - `.gitignore` filled; `.dockerignore` added

## Files changed

`package.json`, `.gitignore`, `.dockerignore`, plus the docs files above.

## Result

`npm install`, `npm run build` and `npm start` checked on Node 22 with Vite 7.3.8: build succeeds, dev server serves the page and `main.js`. Map tiles were not checked in a real browser.

## Open issues

See "Known issues / security notes" in README.md (missing Thunderforest key, Docker setup does not serve the app, no lockfile).
