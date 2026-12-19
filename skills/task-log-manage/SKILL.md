---
name: task-log-manage
description: Use when starting, updating or finishing an openLayer-Map-API task, and when writing a work log.
---

# Tasks and logs

- Tasks: `docs/tasks/index.md` table (ID, title, area, status, priority, file). One file per task: `docs/tasks/T-XXX-slug.md` with goal, context, steps, acceptance, files.
- Plans: larger designs go in `docs/plans/` and are linked from `docs/plans/index.md` and from the tasks they create.
- Prepare frontend (page, map, styles) and backend/tooling (Vite, Docker) tasks before work starts.
- Start: set status `doing` in the index.
- Finish: set `done`, then write a log `docs/logs/YYYY-MM-DD-slug.md` (what was done, files changed, result, open issues) and add a row to `docs/logs/index.md`.
- Logs and the logs index start with a "do not read unless needed" header: agents open a log only when the index or a task points to it, to save tokens.
- Over 20 done tasks or logs: move the oldest to `archive/` and link them from `archive/index.md`.
