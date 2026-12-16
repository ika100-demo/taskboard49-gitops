---
plan_id: 001-persist-tasks-in-postgres
spec: 001-persist-tasks-in-postgres
feature: Persist tasks in Postgres and show and create them in the web UI
gitops_app: ika100-demo/taskboard49-gitops
status: completed
repos:
- id: taskboard49-gitops
  shape: gitops-app
  summary: Postgres for the Task API, 2 API replicas in dev, and the web UI wired to the API
  acs:
  - AC-001.1
  - AC-001.2
  - AC-001.3
  - AC-001.11
  order: before-merge
  gitops:
  - resource: postgres
  - uses: postgres
    component: taskboard49-api
  - replicas: 2
    component: taskboard49-api
    instance: dev
  - env:
      TASK_API_URL: http://taskboard49-api
    component: taskboard49-web
  depends_on: []
  done: true
- id: taskboard49-api
  shape: service-python
  summary: Store tasks in Postgres
  acs:
  - AC-001.1
  - AC-001.2
  - AC-001.3
  - AC-001.4
  - AC-001.5
  - AC-001.6
  criteria:
  - Given tasks were created with `POST /tasks` (each answered `201`) against a real Postgres reached
    through `DATABASE_URL`, when the service process is stopped and a new process is started with the
    same `DATABASE_URL`, then `GET /tasks` returns `200` with every one of those tasks, each with `id`,
    `title` and `due_date` exactly as returned at creation, ordered by the creation time the server recorded,
    oldest first, ties broken by `id` (system AC-001.1) (replaces AC-001.6)
  - Given the service and its database, when a client sends `GET /tasks`, then the response is `200` with
    a JSON array of every task stored in the database, each with `id`, `title` and `due_date` exactly
    as returned at creation, oldest first; with no stored tasks the array is `[]` (smoke) (system AC-001.1,
    AC-001.6) (replaces AC-001.3)
  - Given an empty Postgres database, when the service starts (also when two instances start at the same
    time against it), then it creates or upgrades its schema itself, without a manual step, and both instances
    answer `GET /ready` with `200` (system AC-001.1)
  - Given two instances of the service on the same database, when a client creates a task with `POST /tasks`
    on one instance and the `201` has arrived, then every subsequent `GET /tasks` on either instance includes
    that task (system AC-001.2)
  - Given two instances of the service on the same database, when 20 `POST /tasks` requests with distinct
    titles are sent concurrently, split across both instances, then all 20 are answered `201` with 20
    distinct ids, and `GET /tasks` afterwards lists each of the 20 tasks exactly once (system AC-001.3)
  - 'Given the database is unreachable, when a client sends `POST /tasks` with a valid body or `GET /tasks`,
    then the response is `503` with exactly the JSON body `{"detail": "database unavailable"}` within
    3 seconds, the request is not queued or retried by the server, and a task whose `POST` was answered
    `503` never appears in a later `GET /tasks` after the database is back (system AC-001.4)'
  - Given the database is unreachable, when `GET /ready` is requested, then it answers `503` within 1
    second while `GET /health` still answers `200`; and when the database is reachable again, then within
    30 seconds `GET /ready` answers `200` and `POST /tasks` and `GET /tasks` succeed again without the
    service being restarted (system AC-001.5)
  - Given the database, when a client sends `POST /tasks` with a `title` that is missing, not a string,
    empty, only whitespace or longer than 200 characters after trimming, or a `due_date` that is not a
    calendar date in `YYYY-MM-DD` form, then the response is FastAPI's `422` whose `detail` has an entry
    with `loc` ending in `title` (`type` `missing`, `string_type`, `string_too_short` or `string_too_long`)
    or in `due_date`, and no row is stored; valid requests keep answering `201` and `200` with the fields
    `id`, `title`, `due_date` of taskboard49-api spec 001 (system AC-001.6)
  arguments: |
    Tests for restart, two instances, concurrency and outage run against a real Postgres (not a mock); simulate the
    outage by stopping or blocking the test database. The connection comes only from DATABASE_URL, which the gitops
    entry injects (PG* variables are injected too; use DATABASE_URL). The in-memory store module is replaced, not kept
    as a fallback. Smoke: the existing create-then-list check through the public URL stays the writing smoke; the
    list line above is the read-only smoke for staging and prod.
  depends_on: []
  done: true
- id: taskboard49-web
  shape: web-nextjs
  summary: List and create tasks on the start page
  acs:
  - AC-001.7
  - AC-001.8
  - AC-001.9
  - AC-001.10
  - AC-001.11
  criteria:
  - Given the Task API at `TASK_API_URL` answers `GET /tasks` with tasks, when a person opens `/`, then
    instead of the starter page it shows every returned task in the API's order (oldest first), each with
    its title and its due date as `YYYY-MM-DD` or the text "No due date"; when the API answers `[]` it
    shows the text "No tasks yet" (smoke) (system AC-001.7)
  - 'Given the start page, when a person enters the title "Buy milk" and the due date 2027-01-15 in the
    create form and submits it, then the server side sends `POST {TASK_API_URL}/tasks` with `{"title":
    "Buy milk", "due_date": "2027-01-15"}`, and on `201` the task appears in the list without a page reload
    and the form is emptied; a submit with an empty date field sends `"due_date": null` and lists the
    task with "No due date" (system AC-001.8)'
  - Given the start page, when a person submits the form with a title that is empty, only whitespace or
    longer than 200 characters after trimming, then an error message is shown at the title field, the
    entered values are kept and no request is sent to the Task API (system AC-001.9)
  - Given the start page, when the Task API answers a submit with `422` whose `detail` has an entry with
    `loc` ending in `due_date` (or `title`), then the page shows an error message at that field, keeps
    the entered values and adds no task to the list (system AC-001.9)
  - Given the Task API is unreachable, does not answer within 5 seconds, or answers `GET /tasks` with
    `503`, another `5xx` or any response the contract does not list, when a person opens `/`, then the
    page still loads and shows the text "Tasks are unavailable right now. Please try again." instead of
    the list, without retrying by itself (system AC-001.10)
  - Given the Task API is unreachable, does not answer within 5 seconds, or answers a submit with `503`,
    another `5xx` or any response the contract does not list, when a person submits the create form, then
    the page shows the text "Tasks are unavailable right now. Please try again.", keeps the entered values
    and lists no task that was not created (system AC-001.10)
  - Given the web UI runs with `TASK_API_URL` set by its environment, when a task is added to the Task
    API outside the web UI and the page is loaded again, then the new task is listed (every page load
    reads `GET /tasks` anew, nothing is cached), and the API address is read only on the server from `TASK_API_URL`
    at runtime, never entered by the person nor sent to the browser (system AC-001.11)
  - Given the deployed web UI in dev, when a smoke test creates a task titled `smoke-<uuid>` through the
    form and reloads the page, then that task is listed (smoke, writes) (system AC-001.8, AC-001.11)
  arguments: |
    The page calls the Task API on the server side only (Server Component for the list, a Server Action or route
    handler for create), so the browser needs no API address and no cross-origin settings. /api/ready does not
    follow the Task API: the page must load while the API is down. Document TASK_API_URL in docs/env-vars.md.
  depends_on: []
  done: true
gitops_pin:
- service: taskboard49-api
  overlay: dev
  apply_after: taskboard49-api
  note: the Postgres-backed image replaces the in-memory one in dev once its PR merges; its schema is
    created on startup
- service: taskboard49-web
  overlay: dev
  apply_after: taskboard49-web
  note: the start page talks to whatever API image runs in dev; the contract of POST/GET /tasks is unchanged,
    so it needs no wait on the API
---

## taskboard49-gitops — Postgres for the Task API, 2 API replicas in dev, and the web UI wired to the API

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.11 · **Depends on:** []

The system has no database yet. This entry declares the system's single Postgres resource (A1; credentials are generated in the cluster and reach the API only through the connection Secret the renderer references, never through git), lets taskboard49-api use it (it gets `DATABASE_URL` and the `PG*` variables), and runs the API's dev instance with 2 replicas (A2), so the sharing criteria AC-001.2 and AC-001.3 are exercised where the system runs. It also gives taskboard49-web the variable `TASK_API_URL: http://taskboard49-api`, the in-cluster address of the API in the same environment (A16, AC-001.11). The gitops entry owns the infrastructure half of AC-001.1 to AC-001.3 (a durable shared database, two instances) and the wiring half of AC-001.11. The readiness probe `/ready` is already wired in `system.yaml`, so AC-001.5 needs no change here.

The entry ships before the component PRs merge. Until the API pin lands, dev runs the current in-memory API image with 2 replicas, so its task list can differ between pods for that short window. Dev data is disposable (non-goal: no migration), and the window closes when the API pin lands.

## taskboard49-api — Store tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.4, AC-001.5, AC-001.6 · **Depends on:** []

The API owns all behaviour of the storage. It replaces its in-memory store with Postgres through `DATABASE_URL`: a task is committed before the `201` (A6), the list is ordered by the server-recorded creation time and then `id` (A3), and the schema is created on startup (A7). It answers `503` while the database is unreachable (A4), and `/ready` follows the database while `/health` does not (A5). The request and response contract of its spec 001 stays as it is (AC-001.6). Its spec 001 criteria AC-001.6 (empty after restart) and AC-001.3 ("every task created since the service started") no longer hold, so the derived spec replaces both.

## taskboard49-web — List and create tasks on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.7, AC-001.8, AC-001.9, AC-001.10, AC-001.11 · **Depends on:** []

The web UI replaces the starter page at `/` with the task list and the create form (A9, A11, A12, A14). It calls the Task API from the server side at `TASK_API_URL`. That keeps the API's address away from the browser and needs no cross-origin setup, and each environment's web UI talks to the API of the same environment (A16). It checks the title rule before sending, and it shows an API `422` at the named field (A13). Any failure to reach the API turns into the one unavailable message (A15). It needs no `depends_on`: the contract below is unchanged from the API's spec 001 apart from the new `503`, and the web UI handles that `503` like any `5xx`.

## Contract

The Task API (`taskboard49-api`) serves JSON without authentication and without a path prefix. Inside the cluster the web UI reaches it at `http://taskboard49-api`, read from `TASK_API_URL`. A `task` is `{"id": string, "title": string, "due_date": "YYYY-MM-DD" | null}`. `id` is an opaque UUID string the server generates.

### `POST /tasks`

Request body: `{"title": string, "due_date"?: "YYYY-MM-DD" | null}`. Unknown fields are ignored.

| Status | Body | When |
|---|---|---|
| `201` | the created `task` | stored and committed; the stored `title` is the trimmed one |
| `422` | FastAPI validation error: `{"detail": [{"type", "loc", "msg", "input", ...}]}` | invalid `title` (`loc` `["body","title"]`) or `due_date` (`loc` `["body","due_date"]`), or a body that is not a JSON object (`loc` starting `["body"]`); nothing is stored |
| `503` | `{"detail": "database unavailable"}` | the database is unreachable; nothing is stored, nothing is queued |

### `GET /tasks`

| Status | Body | When |
|---|---|---|
| `200` | JSON array of every stored `task`, oldest first (server creation time, then `id`); `[]` when none | database reachable |
| `503` | `{"detail": "database unavailable"}` | the database is unreachable |

### Probes

- `GET /health` → `200 {"status": "ok"}` always (liveness; it does not check the database).
- `GET /ready` → `200 {"status": "ready"}` when the database answers, else `503`. It recovers within 30 seconds of the database coming back, without a restart.
- Web UI: `/api/ready` does not call the Task API, so the start page keeps loading while the API is down.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard49-api
    consumers: [taskboard49-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard49-api
    consumers: [taskboard49-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard49-api
    consumers: [taskboard49-web]
```

Lengths count after trimming the surrounding whitespace, so a title of only whitespace breaks `title-min`. The web UI trims the title before it checks and before it sends. `title` must be a JSON string (`string_type` otherwise). `due_date` is optional, `null` or a real calendar date in `YYYY-MM-DD` form. Past dates are allowed, and the API alone checks the date (`422` at `due_date`). The web UI sends the value of its date field, or `null` when the field is empty.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "Tasks are unavailable right now. Please try again."}
  shown: {taskboard49-web: fixed}
```

taskboard49-web writes its own message for each field and puts it at the field the `422` entry names (the last part of `loc`: `title` or `due_date`), for example "Enter a title of 1 to 200 characters." and "Enter a valid date.". This is a fixed-message choice (`shown: fixed`). It handles every other response the same way: a `503`, any other `5xx`, a `422` that names neither field, any other status, a body that is not the listed JSON, a refused connection or a timeout. In each case it shows "Tasks are unavailable right now. Please try again." instead of the list (on load) or above the form (on submit). It keeps the entered values, adds no task, and does not retry.

### Timeouts

- taskboard49-web → `GET /tasks` and `POST /tasks`: 5 seconds per call, with no retry. When the limit passes or the connection is refused, the web UI shows the unavailable message.
- taskboard49-api → Postgres: connect timeout 2 seconds and statement timeout 3 seconds, so a task request answers `503` within 3 seconds while the database is down or slow. That is below the web UI's 5 seconds, so the person sees the unavailable message without waiting for the web timeout. A request whose commit fails answers `503` and leaves no task behind.
- `GET /ready`: checks the database with a limit of under 1 second and answers `503` when that check fails. It never caches a failure for more than 5 seconds, so it recovers within 30 seconds of the database's return.

## gitops-app PR

1. The entry PR (before any component merges) adds `resources.postgres` and `uses: [postgres]` to taskboard49-api, sets `instances.dev.replicas: 2` for taskboard49-api, and adds `env.TASK_API_URL: http://taskboard49-api` to taskboard49-web. Then `devbox run render` and `devbox run validate` must pass. After Argo reconciles, check that the CloudNativePG cluster for postgres is healthy in dev, that the connection Secret exists, and that the API's 2 pods are running (still the in-memory image).
2. When taskboard49-api merges, pin it in dev. After Argo reconciles, check that both API pods are ready (`/ready` 200) and that the dev smoke passes (create-then-list through the public URL). Delete one pod and check that `GET /tasks` still lists the smoke task.
3. When taskboard49-web merges, pin it in dev. After Argo reconciles, check that the dev smoke passes: the start page loads and shows the list or "No tasks yet", and the writing smoke's `smoke-<uuid>` task is listed after a reload and is returned by the API's `GET /tasks`.

Staging and prod are out of scope (non-goal). `/instance:promote` takes the API, the database and the web UI further later.
