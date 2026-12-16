---
spec_id: 001-persist-tasks-in-postgres
title: Persist tasks in Postgres
status: approved
priority: P1
shape: gitops-app
---

# 001 — Persist tasks in Postgres

## Problem

The Task API of taskboard49 keeps its tasks in memory (taskboard49-api spec 001), so every restart, redeploy or crash empties the task list, and the API can run as one instance only, since each instance would hold its own tasks. A client therefore cannot rely on a task it created still being there, and the service cannot be scaled or rolled out without losing data. This spec moves the tasks into a Postgres database owned by the system, so that tasks survive restarts and every instance of the API sees the same tasks.

## Stories

- As a client of the Task API, I want the tasks I created to still be listed after the service restarts or is redeployed, so that I can rely on them being recorded. **Repos:** taskboard49-gitops, taskboard49-api
- As a client of the Task API, I want every instance of the API to return the same tasks, so that it does not matter which instance answers my request. **Repos:** taskboard49-gitops, taskboard49-api
- As a client of the Task API, I want a clear error instead of a lost or invented task while the database is unavailable, so that I know to retry. **Repos:** taskboard49-api
- As an operator of taskboard49, I want an instance that cannot reach the database to report itself not ready and to recover on its own, so that traffic only goes to working instances. **Repos:** taskboard49-gitops, taskboard49-api

## Acceptance criteria

- **AC-001.1** Given tasks were created with `POST /tasks` (each answered `201`), when every instance of the Task API is restarted or replaced by a redeploy, then `GET /tasks` returns `200` with every one of those tasks, each with `id`, `title` and `due_date` exactly as returned at creation, ordered oldest first.
- **AC-001.2** Given the Task API runs as 2 instances, when a client creates a task with `POST /tasks` and the `201` has arrived, then every subsequent `GET /tasks`, whichever instance answers it, includes that task.
- **AC-001.3** Given the Task API runs as 2 instances, when 20 `POST /tasks` requests with distinct titles are sent concurrently, then all 20 are answered `201` with 20 distinct ids, and `GET /tasks` afterwards lists each of the 20 tasks exactly once.
- **AC-001.4** Given the database is unreachable, when a client sends `POST /tasks` with a valid body or `GET /tasks`, then the response is `503` with a JSON body `{"detail": "database unavailable"}`, and a task whose `POST` was answered `503` never appears in a later `GET /tasks`.
- **AC-001.5** Given the database is unreachable, when `GET /ready` is requested, then it answers `503`, while `GET /health` still answers `200`; and when the database is reachable again, then within 30 seconds `GET /ready` answers `200` and `POST /tasks` and `GET /tasks` succeed again without the service being restarted.
- **AC-001.6** Given the database, when a client uses `POST /tasks` and `GET /tasks`, then the request and response contract of taskboard49-api spec 001 is unchanged: the same fields, `201` and `200` on success, `422` naming the `title` or `due_date` field on invalid input, with no task stored on a `422`. (guard)

## Non-goals

- Migrating the tasks currently held in memory by the running dev instance into the database: switching dev to the database drops them, because dev data is disposable (answered 2026-12-16).
- Backups, point-in-time restore and a backup schedule for the database (a later spec).
- Reading a single task, updating, completing or deleting tasks; filtering, sorting options or pagination.
- Authentication, users and ownership of tasks (unchanged from taskboard49-api spec 001: the endpoints stay open).
- Running the API or the database in staging or prod; this spec delivers the database wherever the API runs, which today is dev only, and `/instance:promote` takes both further.
- High availability of the database itself (more than one database instance, failover).

## Assumptions

- **A1** The database is the system's single Postgres resource, declared in this repo and used by taskboard49-api; its credentials are generated in the cluster and never stored in either repo (other option: an external, managed Postgres; affects AC-001.1, AC-001.2).
- **A2** The API's dev instance runs with 2 replicas, so that sharing across replicas is exercised where the system runs today (other option: stay at 1 replica and only make scaling possible; affects AC-001.2, AC-001.3).
- **A3** The list order "oldest first" is by the creation time the server records, ties broken by `id`, and is the same across all instances and restarts (other option: an insertion sequence number; affects AC-001.1, AC-001.6).
- **A4** While the database is unreachable, task requests answer `503` with `{"detail": "database unavailable"}` and are not queued or retried by the server (other option: `500`, or buffering writes; affects AC-001.4).
- **A5** Readiness (`GET /ready`) follows the database connection and recovers within 30 seconds; liveness (`GET /health`) does not, so an outage of the database does not restart the API (other option: let liveness fail too; affects AC-001.5).
- **A6** `201` means the task is durably committed: a task acknowledged with `201` is never lost by a restart of the API (other option: none sensible; affects AC-001.1, AC-001.2).
- **A7** The database schema is created and upgraded by the API itself on startup, so no manual step is needed per environment (other option: a separate migration job; affects AC-001.1).
- **A8** No limit on the number of stored tasks, as before (other option: a cap answering `507`; affects AC-001.3).

## Notes for the architect

- These criteria replace taskboard49-api AC-001.6 ("after a restart the list is []") and that spec's assumption A7 (one instance only). The marker `(replaces AC-001.6)` is not written here because it would point at this repo's own AC-001.6; the component spec that the plan derives for taskboard49-api carries `(replaces AC-001.6)` on its restart criterion and marks AC-001.6 in its spec 001 as superseded.
- Smoke criteria belong in the taskboard49-api component spec: the create-then-list check through the public URL is the natural one.
- Restart, two-instance and database-outage behaviour (AC-001.1 to AC-001.5) cannot be observed through the public URL alone; the component spec should test them against a real Postgres.

## Open questions

- ~~Switching dev to the database drops the tasks currently held in memory by the running dev instance (they are not migrated). Is that acceptable? (suggested: yes, dev data is disposable and is lost on every restart anyway; affects Non-goals, AC-001.1)~~ Answered 2026-12-16: yes, the in-memory dev tasks are dropped without migration; dev data is disposable (see Non-goals).

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-16 created
- 2026-12-16 priority P1 proposed: P1: normal bug or feature
- 2026-12-16 amended: dev data question answered (in-memory dev tasks dropped, no migration); recorded as a non-goal
- 2026-12-16 approved
