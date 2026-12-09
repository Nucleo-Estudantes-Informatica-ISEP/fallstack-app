# 8. Cross-cutting concepts

Rules that apply to every app. The rules of one app are on its page.

## 8.1 Sessions and security

Decisions: [ADR010](decisions/ADR010-make-api-the-only-login-client.md), [ADR011](decisions/ADR011-use-lax-session-cookie-with-origin-check.md), [ADR012](decisions/ADR012-set-session-lifetimes-and-check-active.md), [ADR013](decisions/ADR013-take-roles-only-from-authnei.md), [ADR021](decisions/ADR021-use-csp-nonces-on-dynamic-pages.md).

The API is the backend for the browser, following [RFC 10017](https://www.ietf.org/ietf-ftp/rfc/rfc10017.txt) (BCP 212). It is the only login client of AuthNEI, and the browser gets only a session cookie. The web and admin apps learn who the user is from `GET /api/auth/session`. The flow is in [06](06-runtime-view.md#61-login-and-logout). This is the model the monolith uses today. It moves into the API's `auth` module.

### Session cookie

| Attribute | Value                      | Why                                                                     |
| --------- | -------------------------- | ----------------------------------------------------------------------- |
| Name      | `__Host-fallstack_session` | The prefix makes the browser enforce `Secure`, `Path=/` and no `Domain` |
| HttpOnly  | yes                        | A script injected into a page cannot read it                            |
| Secure    | yes                        | HTTPS only                                                              |
| SameSite  | `Lax`                      | See below                                                               |
| Path      | `/`                        | Sent to `/`, `/admin` and `/api`                                        |
| Domain    | not set                    | Not shared with other `nei-isep.org` apps                               |

A second short-lived cookie holds the login state (OIDC state, nonce and PKCE verifier). It is `HttpOnly; Secure; SameSite=Lax` and limited to `/api/auth`. It stays `Lax` because the return from AuthNEI is a cross-site navigation when FallStack is not under `nei-isep.org`.

### Session lifetime

| Role              | Rule                                        |
| ----------------- | ------------------------------------------- |
| Student, employee | Ends after 14 days unused, 90 days at most  |
| `nei-member`      | 24 hours                                    |
| Admin             | Ends after 2 hours unused, 12 hours at most |

Sessions are signed cookies. Nothing is kept in Redis, and the API does not call AuthNEI on each request, so an event day keeps working if AuthNEI is down. Roles are read at login. A role removed in AuthNEI takes effect when the session ends. There is no "log out everywhere". What the cookie holds, and where the AuthNEI tokens live, is `TBD` (see [11](11-risks-and-debt.md)).

### CSRF

- `SameSite=Lax` makes the browser withhold the cookie on cross-site sub-requests.
- A global **origin check** rejects POST, PUT, PATCH and DELETE unless `Origin` (or `Referer`) equals the public URL. This is the main defence. `SameSite` treats every `*.nei-isep.org` app as the same site, so only the origin check stops a compromised sibling.
- No state change on GET, because `Lax` still sends the cookie on top-level GET navigations.
- No CSRF tokens. One address, `Lax` and the origin check are enough.

### Why `Lax` and not `Strict`

The RFC recommends `Strict`. Many students arrive from other sites (Linktree, Instagram, LinkedIn, webmail, search), and with `Strict` the first page they load shows them logged out. Typed addresses, bookmarks, installed PWAs and QR codes scanned with the camera send the cookie either way. Revisit `Strict` if a security review requires it, or if an endpoint must ever change state on GET. Switching is a one-attribute change.

### Headers

Common headers (HSTS, `nosniff`, Referrer-Policy) are set in one Traefik middleware. Each app has its own Content Security Policy: the API `default-src 'none'`, and admin and idle `script-src 'self'`. In the web app, pages that depend on the user (login, signup, account and the staff scanner) get a nonce-based policy. The public pages carry no policy, so that they stay static and cached. Each policy runs in report-only mode on staging before it is enforced. The reasons and the risk of the public pages are in ADR021.

### Roles and authorisation

Authorisation is checked on every request in the API. Roles come from AuthNEI and are not stored. Student and employee come from the profile records. A guard also checks on every request that the account is still active, so a deactivated user is refused at once, not when the session ends.

| Role         | Meaning                                                               |
| ------------ | --------------------------------------------------------------------- |
| public       | No session needed                                                     |
| session      | Any logged-in user                                                    |
| student      | A session with a student profile. Acts only on its own data.          |
| employee     | The `employee` role and an employee record. Acts for its own company. |
| `nei-member` | An NEI role. Scans at talks and check-in, and shows action QR codes.  |
| `admin`      | An NEI role. Every admin has the same rights.                         |
| ops          | The ops controller only. Internal network and a shared token.         |

`GET /api/students/{code}` allows the owner, an admin, a company that saved the student, or a company with an active grant. Anyone else gets 404. Admin endpoints are separate controllers under `/api/admin/`. They stay protected whether or not the admin app runs.

## 8.2 API conventions

Decisions: [ADR008](decisions/ADR008-generate-and-share-api-contract.md), [ADR018](decisions/ADR018-use-no-api-version-and-add-only-changes.md), [ADR019](decisions/ADR019-mark-administration-with-api-admin-prefix.md), [ADR020](decisions/ADR020-return-errors-as-problem-responses.md).

The contract is the generated `packages/api-contract/openapi.json`. The API writes it, it is committed, and CI regenerates it and fails on a difference. Web and admin generate their types and clients from it, and never see database models.

- Every endpoint is under `/api`. The path carries no version.
- **Versioning.** There is no version in the path. The apps are built from the same commit, and a contract change fails their typecheck in the same pull request. The one real gap is a deploy, when web and API run different versions for a short time, and old bundles live on in open tabs and installed PWAs. The rule below covers it. Add `/api/v1` only if a consumer outside the repository appears, such as a partner integration or a native app pinned to old releases.
- **Fixed addresses.** `/api/auth/*` (the redirect address is registered with AuthNEI), `/api/health`, `/api/ready` and `/api/ops/*` (callers are infrastructure) do not change. The web app's own `/api/revalidate` is internal.
- Resources are plural. `/me` is the caller's own resource.
- **Admin endpoints** are under `/api/admin/`. The prefix marks the administration area: everything under it needs the `admin` role, except the few endpoints marked for `nei-member` too, such as an action's QR code. Other paths are resources with their own access rule. `/api/companies/{slug}` is the public company page, and `/api/admin/companies/{id}` is the company record, with all fields, both languages and writes.
- No state change on GET. No tokens in URLs. Signed tokens travel in the body.
- **Only add during the season.** While the live stack runs, API and schema changes only add: new fields, new endpoints, new columns. Removals and renames wait for the off-season or a maintenance window, when everything deploys together. A column that must change during the season follows _expand, migrate, contract_: add the new one, move the data and the readers, then remove the old one in a later release.
- **Errors** use RFC 9457 `application/problem+json`, with a `requestId`. Each error type is registered once in `common/http` and exported into `openapi.json`. The frontends map every type to a message, so a missing one fails the typecheck. `detail` is never shown to users as is.
- **Lists** use offset pagination, `?page=1&pageSize=25&sort=name&order=asc`, with `pageSize` at most 100, and answer `{ items, page, pageSize, total }`. Small public lists and ordering boards are not paginated.
- **Deletes.** Every admin resource has `DELETE`. If other records reference the item, it answers 409 and names what blocks it. Every delete is audit-logged.
- **Language.** Public content is chosen with `?lang=pt|en`, falling back to `Accept-Language`. Admin endpoints return `{ pt, en }`.
- **Uploads.** CV: PDF up to 10 MiB. Avatars are converted to fixed-size WebP. Company and sponsor logos may be SVG: the API parses each file strictly, rebuilds it from an allowlist of shapes, rejects scripts, event handlers, external references and oversized files (5 MiB), and cleans it again when it serves it. Company video: MP4 up to 256 MiB. All are streamed to MinIO.

### Standard CRUD flow

Every create, read, update and delete follows one path through the API. A feature page describes only what differs. The layers are on the [API page](../../apps/api/docs/architecture.md#inside-a-module).

```mermaid
sequenceDiagram
  participant C as Client
  participant G as Guards
  participant H as Controller
  participant S as Service
  participant R as Repository
  participant D as PostgreSQL
  participant L as Listeners
  C->>G: Request with the session cookie
  G->>G: Session, origin check (writes), role, rate limit
  G->>H: Allowed
  H->>H: Validate the body with Zod
  H->>S: Call one use case
  S->>R: Load, apply the rule, save
  R->>D: Query or transaction
  D-->>R: Rows
  R-->>S: Aggregate or read model
  S-->>H: Result, or a domain error
  S-)L: Domain event (writes only)
  L->>L: Audit entry, revalidate the web cache
  H-->>C: Response, or a problem response
```

| Operation | Request                        | Success              | Failure                                   |
| --------- | ------------------------------ | -------------------- | ----------------------------------------- |
| Create    | `POST /api/<resources>`        | 201 and the new item | 400 invalid body, 409 conflict            |
| Read one  | `GET /api/<resources>/{id}`    | 200                  | 404 (also when the caller may not see it) |
| List      | `GET /api/<resources>`         | 200 and a page       | 400 invalid query                         |
| Update    | `PATCH /api/<resources>/{id}`  | 200 and the item     | 400, 404, 409                             |
| Delete    | `DELETE /api/<resources>/{id}` | 204                  | 404, 409 with what blocks it              |

- Guards run before the controller, and the service never trusts the controller to have checked access.
- A write commits first and then publishes its domain event. A failed listener never undoes the write.
- Admin writes add an audit entry. A change to public content also revalidates the web cache ([06](06-runtime-view.md#67-an-admin-edit-reaches-the-public-page)).
- Error bodies, pagination and the `lang` parameter follow the rules above.
- A feature that breaks this path, such as an upload, a QR scan or a check-in, has its own scenario in [06](06-runtime-view.md).

## 8.3 Privacy and data lifecycle

Decisions: [ADR017](decisions/ADR017-keep-an-audit-log.md), [ADR029](decisions/ADR029-keep-one-edition-at-a-time.md), [ADR030](decisions/ADR030-email-cvs-to-companies-then-wipe.md), [ADR031](decisions/ADR031-version-the-privacy-policy-and-consent.md), [ADR032](decisions/ADR032-log-entity-ids-only.md).

The system holds CVs and other personal data. These rules apply to every feature.

| Rule                                       | Detail                                                                                                                                                                                                                                |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CVs are private                            | Only the owner, an admin, or a company with a save or an active grant can read a CV. Every read is audit-logged.                                                                                                                      |
| Company access is time-limited             | A scan gives a 15-minute grant. A save keeps access to the profile.                                                                                                                                                                   |
| Consent is versioned                       | The privacy policy is kept as versioned files in `apps/api/privacy-policy/`, and CI fails if a published version changes. Each acceptance or withdrawal is a new record with the version and the time. Records are never overwritten. |
| Personal data does not outlive its purpose | See the retention table below.                                                                                                                                                                                                        |
| Data requests are answered off-season      | They go by email to an NEI mailbox. The stack is woken in maintenance mode to answer them.                                                                                                                                            |
| Logs hold IDs only                         | CV contents, emails, names, tokens, session IDs, QR tokens and grant IDs are never logged. Bodies are not logged. Redaction is set once in `core/logger`, and a test fails if a listed field appears.                                 |
| The audit log records                      | Admin changes and every CV access (who, what, when, request ID). Kept one year. Any admin can read it.                                                                                                                                |

**Edition model.** One edition exists at a time, with no history. Persistent data: users, students, employees, companies, ranks, interests, sponsors and FAQ. Edition data: action completions, saved students and check-ins. Schedule events and action definitions persist and are edited each year. "Start new edition" (admin, audit-logged) clears edition data, sets actions not live, deactivates companies until they are re-activated with their new rank, and asks students to confirm their year at next login. Points reset every year.

| Data                                 | How long it is kept                                     |
| ------------------------------------ | ------------------------------------------------------- |
| Action completions, saved students   | Until a new edition starts, or the wrap-up              |
| Check-ins                            | Until the export to DEI-ISEP is delivered               |
| CV files                             | Until the wrap-up, which first emails them to companies |
| Audit entries                        | One year                                                |
| Avatars, student and company records | Across editions, until deleted on request               |
| Consent records                      | With the student's record, as a history                 |

Inactive student accounts are never deleted automatically. The wrap-up is in [06](06-runtime-view.md#68-end-of-edition-wrap-up).

## 8.4 Caching, rate limits and Redis

Decisions: [ADR025](decisions/ADR025-use-redis-for-shared-state.md), [ADR026](decisions/ADR026-cache-public-pages-by-tag.md).

- **Public content** is cached in the web app with tags. The API calls `/api/revalidate` after each change. Personal data is never cached in a shared cache. A request that carries a cookie uses `cache: 'no-store'`, enforced in `lib/api/server.ts`. Delivery: hashed assets are cached for a year and personal responses are `private, no-store`.
- **Rate limits** use `@nestjs/throttler` on Redis and answer 429 with `Retry-After` as a problem response. They are keyed by user when logged in, and by IP only for anonymous requests, because one venue shares ISEP's Wi-Fi address. Starting numbers: 5 CV and 5 avatar uploads per minute per student, and 5 invalid codes per minute per employee. Other limits come from the first load test.
- **Redis** holds the cache, rate-limit counters, access grants, used QR token IDs and job locks. It is one instance per environment, with `maxmemory-policy volatile-lru` and a TTL on every key, set through one wrapper in `core/cache`. Commands have short timeouts and no retries in the request path.
- **When Redis is down:** cache reads go to PostgreSQL, scheduled jobs skip the run, rate limits fall back to an in-process limiter, and QR single-use checks and grants fail closed with a 503. Every fallback raises an alert.
- **Hosting.** Password, `appendonly yes`, `appendfsync everysec`, no snapshots. The health check is an authenticated `PING` that must answer `PONG`, run from a host timer.

## 8.5 Observability and health

Decisions: [ADR039](decisions/ADR039-collect-private-capacity-metrics.md), [ADR040](decisions/ADR040-separate-liveness-and-readiness.md).

- **Request ID.** The first app to receive a request creates a random `X-Request-Id`. Downstream apps reuse it, and accept an incoming one only from the internal network. It is in every log line, error event, response header and error body. Errors go to GlitchTip, one project per service.
- **Health.** `GET /api/health` shows that the process answers, and is the Docker health check. `GET /api/ready` needs no session and checks PostgreSQL, Redis, MinIO and AuthNEI with a 2-second deadline. A failure is a generic 503. Readiness never restarts a service, because restarting copies during a shared outage repairs nothing.
- **Web to API.** The web server calls the API's internal hostname, forwards only the session cookie and sends `X-Forwarded-For`, which the API trusts only from the internal network.
- **Metrics.** See [07](07-deployment-view.md#76-backups-and-monitoring).

## 8.6 Scheduled jobs and database changes

Decisions: [ADR035](decisions/ADR035-use-prisma-migrate-for-schema-changes.md), [ADR037](decisions/ADR037-queue-file-deletions-durably.md).

- **Jobs.** Each job takes a short-lived Redis lock so only one copy runs it, and is safe to repeat. Jobs catch up on start ("everything past its deadline"), because the API is stopped off-season. There is no separate worker container.
- **Migrations.** Prisma migrations run in the migrator container before the API is healthy. Commit a migration with the schema change that needs it. Never edit an applied migration. Follow the add-only rule in [8.2](#82-api-conventions).

## 8.7 Testing and supply chain

Run from the repository root. Turborepo runs each task in every workspace that has the script, and CI only in the workspaces a pull request affects and their dependents.

| Command          | What it runs                                                      |
| ---------------- | ----------------------------------------------------------------- |
| `pnpm lint`      | Biome over the repository, then the lint script of each workspace |
| `pnpm typecheck` | The typecheck of each workspace                                   |
| `pnpm test`      | The tests of each workspace                                       |
| `pnpm build`     | The build of each workspace                                       |
| `pnpm format`    | Fixes formatting with Biome                                       |

CI is authoritative: do not weaken or skip a check to make it pass. A bug fix starts with a failing test at the lowest useful level.

| Level                  | Tool                                     | Lives in                 | Runs                                      |
| ---------------------- | ---------------------------------------- | ------------------------ | ----------------------------------------- |
| Unit                   | `*.spec.ts` next to the code, with fakes | each app                 | every pull request                        |
| Repository integration | Real PostgreSQL in a container           | `apps/api`               | every pull request                        |
| API end to end         | HTTP against real PostgreSQL             | `apps/api/test`          | every pull request                        |
| Frontend component     | Vitest, Testing Library, MSW             | `apps/web`, `apps/admin` | every pull request                        |
| Browser smoke          | Playwright, one test per frontend        | `apps/web`, `apps/admin` | on staging after each deploy              |
| Cross-app journeys     | Playwright, seven journeys               | `e2e/`                   | on staging after each deploy, and nightly |
| Load                   | k6                                       | `apps/api/test/load`     | on demand, against staging only           |

Today CI runs the commands above. The other levels arrive with the code they test, and the browser and load levels need a staging environment (`TBD`).

- **The seven journeys** (to confirm): login and logout; student signup; QR action completion with an expired code; a company saves a student through a grant; CV upload and download with the audit entry; staff check-in; an admin edit appears on the public page.
- **Accounts and data.** Test accounts for each role live in an AuthNEI staging project, and sessions come from the real login flow. No test-only session endpoint exists in any environment. Each journey creates its own data under a per-run prefix and removes it.
- **Load tests** run from a GitHub runner or a laptop, never on the server, and only against staging, off-hours and announced to NEI. Virtual users are authenticated and keyed per user. Thresholds are in [10](10-quality-requirements.md).

**Supply chain.** On every pull request into `dev` or `main`: `Security / Secret scan` (Gitleaks), `Security / Dependency review` (blocks new high-severity vulnerabilities), GitGuardian, and `Test, typecheck, lint & build`. The Security checks come from the organisation's reusable workflow. Dependabot security updates, secret scanning with push protection and CodeQL are on. Branch protection on `dev` and `main` requires a reviewed pull request and a code owner review. Node.js and pnpm versions are set in `.nvmrc` and `packageManager`. Biome, Turborepo and TypeScript are pinned exactly.

_Proposed:_ Dependabot version updates (weekly, base images included), a package audit in CI, third-party Actions pinned to a commit SHA, and a protected deploy environment with architects as reviewers.
