# SC KPI CRM

Internal information system (CRM) of the **Student Council of Igor Sikorsky Kyiv Polytechnic Institute** (СР КПІ). It replaces scattered spreadsheets and chats with one place for the council's people, work and knowledge, and keeps that knowledge across successive council teams.

## Features

| Area | What it does |
|---|---|
| **Identity & access** | Session login with CSRF protection and login throttling, forced password change, first Admin bootstrapped from environment variables. A role builder defines permissions; only `Admin` is hardcoded. |
| **Members & org structure** | Team records, departments (`OrgUnit`), positions bound to roles, and a dictionary of KPI faculties and institutes. |
| **Task tracker** | Master/detail task list and board, assignees, labels, deadlines, subtasks, attachments and links, saved filters, "My tasks" / "Issued by me", keyboard navigation. |
| **Knowledge base** | Notion-like spaces and articles with a TipTap editor and versioned history, plus onboarding material. |
| **Search & notifications** | Global full-text search and in-app notifications. |
| **Audit** | Every data-changing operation emits an audit event; business entities are archived, never hard-deleted. |
| **Governance & handover** | Voting and handover between council teams (later roadmap stages). |

Openness is the default: any authenticated user can view everything unless a permission says otherwise. Permissions are enforced on the backend for every operation.

## Tech stack

- **Backend:** Java 21, Spring Boot 4.1 (Spring Framework 7), Spring Modulith, Spring Security, JPA, Flyway, MapStruct, springdoc-openapi. Built with Maven.
- **Database:** PostgreSQL 16.
- **Frontend:** React 19, TypeScript, Vite, Mantine, TanStack Query, React Router, TipTap, react-i18next (Ukrainian default, English).
- **Delivery:** Docker Compose (PostgreSQL, backend, nginx with the SPA and `/api` proxy, scheduled backups); Playwright end-to-end tests.

## Architecture

A **modular monolith**, package-by-feature, with modules `identity`, `members`, `org`, `access`, `tasks`, `knowledge`, `governance`, `handover`, `analytics`, `search`, `notifications`, `audit` and `files`. Modules talk only through public service interfaces and domain events, and Spring Modulith verifies this in tests. The **OpenAPI spec is the contract** between backend and frontend: the TypeScript client is generated from `frontend/openapi/openapi.json`. Times are stored in UTC and shown in `Europe/Kyiv`. Architecture decisions are in `docs/adr/`.

## Repository layout

```
├── pom.xml · mvnw · .mvn/   backend build
├── src/                     Java backend only (main/java, main/resources incl. Flyway migrations, test/java)
├── frontend/                React + TypeScript app (own package.json, e2e/ Playwright suite)
├── deploy/                  docker-compose files, Dockerfiles, nginx, backup scripts, .env.example
├── assets/brand/            logos and brand README (only source of brand assets)
├── docs/                    adr/ (architecture decisions), proposals/, seeds/
└── PLAN.md                  ordered increments and their status
```

## Quick start

Prerequisites: Java 21, Docker, Node 22.12+.

```bash
# backend (dev profile starts PostgreSQL from deploy/docker-compose.dev.yml automatically)
./mvnw spring-boot:run

# frontend, in a second terminal: http://localhost:5173, proxies /api to :8080
cd frontend && npm ci && npm run dev
```

To get a first Admin account on an empty database, set `CRM_BOOTSTRAP_ADMIN_LOGIN` and `CRM_BOOTSTRAP_ADMIN_PASSWORD` (see [First administrator](#first-administrator)). Run the whole stack with Docker Compose: see [Deployment](#deployment-docker-compose).

## Documentation

- `docs/adr/` — architecture decision records (build and versions, authentication, roles, frontend stack, files, search, deployment, sign-in photos, task model).
- `docs/proposals/` — proposed changes to the product specification.
- `assets/brand/README.md` — brand rules and assets. Primary brand color `#0700CD`, used only through theme tokens.
- `PLAN.md` — the increment plan.

## Contributing

Work happens on `feature/*` (or `docs/*`) branches merged into `master` through pull requests. Commit messages follow Conventional Commits and are written in English. Every schema change is a new Flyway migration; UI strings are i18n keys added in both `uk` and `en`; secrets and real personal data are never committed.

---

# Development and operations guide


## Prerequisites
Java 21, Docker (Postgres via compose and Testcontainers), Node 22.12+ (frontend and the e2e suite).

## Run the backend locally
```bash
./mvnw spring-boot:run
```
With the `dev` profile (default), Spring Boot starts `deploy/docker-compose.dev.yml` (Postgres 16) automatically. Optional overrides: see `deploy/.env.example`.

## Tests
```bash
./mvnw verify   # unit + integration tests; Docker required
./mvnw test -Dtest=TaskListPerformanceIntegrationTests   # only the task list benchmark (see below)
```

### Task list benchmark
`TaskListPerformanceIntegrationTests` (part of `./mvnw verify`) checks the target of `TASK_TRACKING_FEATURE.md` §7: a task list of 2,000 tasks answers within 300 ms p95. It seeds 2,000 fake tasks (400 of them subtasks), about 3,000 assignee rows and 40 fake users into the Testcontainers PostgreSQL 16, runs `ANALYZE`, then calls `GET /api/v1/tasks` through the full MVC stack for nine typical requests (default list, space sorted by deadline, assignee, assignee + overdue, overdue, "My tasks" with 100 per page, "Issued by me", subtasks of a task, label + deadline range): 30 warm-up calls, then 3 rounds of 100 timed calls each (nearest-rank p95 per round). The asserted value is the median of the per-round p95s (< 300 ms); if it misses, 3 more rounds are measured once and the median of all rounds decides, so one noisy round cannot fail the build but a consistently slow scenario does. It asserts that the list indexes of V25 exist and that the assignee filter uses `ix_task_assignee_user` (the other indexes are not claimed to be used at this size: PostgreSQL scans the 2,000 `task` rows sequentially, which is cheaper; the SQL takes 1-2 ms and latency is dominated by the HTTP/JPA overhead). Recorded runs (2026-11-23, Windows laptop with Docker Desktop): median p95 per scenario 21-298 ms in a run on a heavily loaded machine (single rounds up to 445 ms) and 18-257 ms in quieter runs; details in ADR-0010.

## Layout
`src/` Java backend only · `frontend/` React app · `deploy/` compose and ops · `assets/brand/` brand assets · `docs/adr/` decisions.

## First administrator
On an empty database the backend creates the first `Admin` account from environment variables (see `deploy/.env.example`):
`CRM_BOOTSTRAP_ADMIN_LOGIN`, `CRM_BOOTSTRAP_ADMIN_PASSWORD`. The account must change its password on first sign-in. With the variables unset, or when any account exists, nothing happens. Never commit real values.

## Authentication
Session cookie `CRMSESSION` (HttpOnly; Secure in the `prod` profile) plus CSRF: the SPA echoes the `XSRF-TOKEN` cookie in the `X-XSRF-TOKEN` header (`GET /api/v1/auth/me` hands the cookie out even when it answers 401). Tunables (`crm.identity.*`: lockout thresholds, password length, bcrypt cost, `server.servlet.session.timeout`) are in `application.yml`. OpenAPI/Swagger UI are public in `dev`/`test` only and disabled in `prod`.

## Frontend
React + TypeScript (Vite, Mantine), stack and versions in `docs/adr/0004-frontend-stack.md`. Node 22.12+.
```bash
cd frontend
npm ci
npm run dev             # http://localhost:5173, proxies /api to http://localhost:8080
npm run build | npm run lint | npm test
npm run check:images        # after build: sign-in photo variants and the phone budget (<= 250 KB)
npm run check:login-budget  # sign-in page JS + CSS <= 30 KB gzip, photo metadata only in the lazy chunk
npm run check:contrast      # white overlay text >= 4.5:1 over the brightest region of every sign-in photo
npm run api:generate    # regenerate the typed client from the pinned frontend/openapi/openapi.json
npm run api:generate:live   # refresh openapi.json from a running backend (dev profile), then regenerate
```
Environment: copy `frontend/.env.example` to `frontend/.env.local`. Brand colors only via theme tokens (`src/theme/colors.ts`); logos are read from `assets/brand/` and fall back to the product name as text when missing. UI strings live in `src/i18n/locales/{uk,en}.json` (keep keys identical).

### Task tracker
`/tasks` is a master/detail page (decisions: ADR-0010): "My tasks" (default), "Issued by me" and "All tasks" or the board on the left; a task opens on `/tasks/:id` in a side panel (>= 1024 px), an overlay (tablet) or a full-screen sheet (phone). Keyboard: ArrowUp/ArrowDown move between the task cards of the list (with the side panel open, it follows), Enter opens the focused task, Esc closes the panel and returns the focus to the card. Keys typed into fields, editors, pickers and dialogs are left alone. Resolutions were converted into subtasks (V28) and removed; their tables stay read-only until a human decides to drop them. Proposed `CONTEXT.md` wording: `docs/proposals/0001-task-tracking-context-changes.md`.

## Deployment (Docker Compose)
Topology and rationale: `docs/adr/0008-deployment-topology.md`. Services: `postgres`, `backend` (profile `prod` by default), `frontend` (nginx: SPA + reverse proxy of `/api`, same domain), `backup`.
```bash
cp deploy/.env.example deploy/.env      # then set POSTGRES_PASSWORD, CRM_BOOTSTRAP_ADMIN_LOGIN/PASSWORD, CRM_DOMAIN, ...
docker compose -f deploy/docker-compose.yml up --build -d
SMOKE_LOGIN=<admin login> SMOKE_PASSWORD=<admin password> bash deploy/smoke.sh http://localhost
docker compose -f deploy/docker-compose.yml down       # stops the stack; volumes (data) are kept
```
The deployment settings file is git-ignored; never commit it. The SPA is at `http://localhost` (change `HTTP_PORT` if 80 is busy). The first Admin is created from `CRM_BOOTSTRAP_ADMIN_*` on an empty database and must change the password on first sign-in. Because the session cookie is `Secure` in `prod`, use HTTPS on any real host (browsers allow it on `localhost`).

The backend profile is `SPRING_PROFILES_ACTIVE` (default `prod`). For local evaluation only, `SPRING_PROFILES_ACTIVE=dev` runs the same stack with the DEV_ONLY seeders (currently no sample rows), a non-Secure session cookie (plain HTTP works on any host) and public OpenAPI/Swagger UI in the backend (nginx proxies only `/api/` and the health probe, so they are not published through the stack). Never use `dev` on a real server.

### HTTPS
Set `NGINX_TEMPLATE=https.conf.template`, `CRM_DOMAIN`, `TLS_CERT_DIR` (host directory), `TLS_CERT_FILE`, `TLS_KEY_FILE` in the deployment settings. Issuing and renewing the certificate is up to the operator or university IT (OPEN-Q9: server, domain and TLS ownership are not decided yet); reload nginx after renewal: `docker compose -f deploy/docker-compose.yml exec frontend nginx -s reload`.

### Backups
The `backup` service runs daily at `BACKUP_HOUR_UTC` (default 02:00 UTC) and writes `db-<stamp>.dump` and `files-<stamp>.tar.gz` to `BACKUP_TARGET` (default: named volume `backups`; set an absolute host path for a mounted share), keeping `BACKUP_RETENTION_DAYS` days (default 14). Run one on demand:
```bash
docker compose -f deploy/docker-compose.yml exec backup bash /scripts/backup.sh
docker compose -f deploy/docker-compose.yml exec backup ls /backups
```
Copy the backup directory off the server regularly; a backup on the same host does not protect against losing the host.

### Restore (destructive: replaces database and files)
```bash
docker compose -f deploy/docker-compose.yml stop backend frontend
docker compose -f deploy/docker-compose.yml exec backup bash /scripts/restore.sh <stamp>   # e.g. 20261021T021500Z
docker compose -f deploy/docker-compose.yml start backend frontend
bash deploy/smoke.sh http://localhost
```
To restore onto a new server, bring the stack up, place the two backup files into the backup directory, then run the same steps. On Windows Git Bash prefix `MSYS_NO_PATHCONV=1` to the `exec` commands.

## End-to-end tests (Playwright)
The suite in `frontend/e2e` drives the real UI of the production-like compose stack headless in Chromium, once at desktop size and once at a 375 px phone viewport (projects `desktop` and `mobile-375`). Scenarios: sign-in with forced password change, HR creates a member, a department and a role, the task tracker (side panel and 375 px sheet in the light and dark theme; full journey: assign a colleague, add a subtask for them, attach a link and a file, finish the subtask and get the close suggestion, the colleague finds the task in "My tasks"; keyboard: arrows in the list, Esc closes the panel), an axe-core accessibility audit of the panel and the sheet (no serious or critical WCAG 2.1 A/AA violations, light and dark; `specs/task-a11y.spec.ts`), reading an article and saving a new version, search, notification bell. Requirements: Docker and Node 22 (`cd frontend && npm ci` once).
```bash
bash deploy/e2e.sh                                  # build + start stack "crme2e", run everything headless, stop the stack
bash deploy/e2e.sh --project=mobile-375             # extra arguments go to Playwright (project, file, --headed, ...)
E2E_RESET=1 bash deploy/e2e.sh                      # start from an empty database (also exercises the bootstrap Admin password change)
E2E_BASE_URL=http://localhost:8081 npm run e2e      # from frontend/: run against a stack that is already up (nothing is started)
bash deploy/e2e.sh specs/task-journey.spec.ts specs/task-panel.spec.ts specs/task-a11y.spec.ts   # only the task tracker
E2E_PROJECT=crme2etmp E2E_HTTP_PORT=8093 E2E_HTTPS_PORT=8453 bash deploy/e2e.sh   # a separate throw-away stack (own volumes)
```
`deploy/e2e.sh` uses its own compose project (`E2E_PROJECT`, default `crme2e`, nginx on `E2E_HTTP_PORT`, default 8081), so it never touches a normal `crm` stack. The stack is stopped afterwards with its volumes kept (`E2E_KEEP_STACK=1` leaves it running). No env file is read or created: the script passes fake, throw-away values (database password, bootstrap Admin `e2e.admin`) through the process environment, and the suite creates its own uniquely named fake members, roles, spaces and articles through the API and UI, so it can be re-run any number of times. Report and traces of failures are written to `frontend/e2e/.output/` (git-ignored). Vitest (`npm test`) does not pick up the e2e specs.

## Sign-in page budgets (manual check)
The animated sign-in page (MAIN_PAGE_FEATURE.md §8) has budgets that only a real browser can measure. Run them against the production build, never the dev server:
```bash
cd frontend && npm run build && npm run preview -- --port 4173   # serves dist/ on http://localhost:4173
```
The preview has no backend, so `/api/v1/auth/me` fails and the form stays in its signed-out state; that is enough for these checks (or point the same steps at a running compose stack, e.g. `http://localhost:8081/login`). Use a fresh incognito Chrome window (no extensions) and record every number in the validation report.
1. **Lighthouse (mobile):** DevTools > Lighthouse > Mode "Navigation", Device "Mobile", categories Performance + Accessibility, URL `/login` (or `npx lighthouse http://localhost:4173/login --form-factor=mobile --only-categories=performance,accessibility --output=json`). Target: Performance >= 85, Accessibility >= 95. Also note CLS from the same report: target < 0.05.
2. **Form interactive on Fast 3G:** DevTools > Network throttling "Fast 3G" (Performance tab, CPU 4x slowdown), cache disabled, reload `/login`, record the time until the Login field accepts typing (Performance panel: the first frame where the card is painted and no long task blocks the main thread; or Lighthouse "Time to Interactive" under the same throttling). Target <= 2.5 s; the first photo may still be loading (the aurora is shown meanwhile).
3. **60 fps / long tasks:** desktop Chrome, Performance panel, record 10 s on `/login` while moving the mouse over the page (parallax, cursor light) and across one slide change; FPS meter (Rendering > Frame rendering stats) stays at about 60 fps, no long task > 50 ms comes from the sign-in code.
4. **Light/dark, 375 px:** device toolbar at 375 x 667, both colour schemes (Rendering > Emulate `prefers-color-scheme`), and with Rendering > Emulate `prefers-reduced-motion: reduce`.

A missed target is not waived: it becomes a follow-up increment in `PLAN.md`.
