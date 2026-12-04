# 5. Building block view

## 5.1 Level 2: containers

Decisions: [ADR001](decisions/ADR001-split-monolith-into-web-admin-api.md), [ADR002](decisions/ADR002-use-one-monorepo-with-pnpm-turborepo.md), [ADR003](decisions/ADR003-keep-shared-packages-private.md), [ADR009](decisions/ADR009-serve-all-apps-from-one-origin.md).

```mermaid
flowchart TB
  user(["<b>Users</b><br/><small>[Person]</small><br/>Guests, students, employees,<br/>NEI members and admins"])
  cf["<b>Cloudflare</b><br/><small>[Software System]</small><br/>DNS and proxy"]

  subgraph fs["FallStack [Software System]"]
    traefik["<b>Traefik</b><br/><small>[Container: Traefik]</small><br/>One address, routes by path"]
    idle["<b>idle</b><br/><small>[Container: nginx, static HTML]</small><br/>Fallback page. Always on"]
    web["<b>web</b><br/><small>[Container: Next.js]</small><br/>Public pages, signup, account,<br/>QR flows, PWA. By season"]
    admin["<b>admin</b><br/><small>[Container: React SPA on nginx]</small><br/>Admin UI. By season"]
    api["<b>api</b><br/><small>[Container: NestJS + migrator]</small><br/>Business rules, session, data access,<br/>integrations. By season"]
    redis[("<b>Redis</b><br/><small>[Container: Redis]</small><br/>Cache, rate limits, one-time values.<br/>By season")]
    ops["<b>ops</b><br/><small>[Container: Alpine, curl, jq]</small><br/>Starts and stops the stack by date.<br/>Always on"]
  end

  pg[("<b>PostgreSQL</b><br/><small>[Software System]</small><br/>Shared with other NEI apps")]
  minio[("<b>MinIO</b><br/><small>[Software System]</small><br/>Shared with other NEI apps")]
  auth["<b>AuthNEI</b><br/><small>[Software System]</small><br/>Zitadel. OIDC login and roles"]
  wallet["<b>Google Wallet</b><br/><small>[Software System]</small><br/>Pass issuance"]
  mail["<b>SMTP mail server</b><br/><small>[Software System]</small><br/>Wrap-up emails"]
  coolify["<b>Coolify API</b><br/><small>[Software System]</small><br/>Starts and stops containers"]

  user -->|"HTTPS"| cf
  cf --> traefik
  traefik -->|"/ (high priority)"| web
  traefik -->|"/ (fallback)"| idle
  traefik -->|"/admin"| admin
  traefik -->|"/api"| api
  web <-->|"API calls and revalidate<br/>[internal network]"| api
  api -->|"reads and writes"| pg
  api -->|"reads and writes"| minio
  api -->|"cache and shared state"| redis
  api <-->|"login and roles<br/>[OIDC]"| auth
  api -->|"issues passes"| wallet
  api -->|"sends emails<br/>[SMTP]"| mail
  ops -->|"start, stop"| coolify
  ops -->|"wrap-up status"| api

  classDef person fill:#ffffff,stroke:#2e7d00,color:#2e7d00,stroke-width:2px
  classDef container fill:#ffffff,stroke:#1565c0,color:#1565c0,stroke-width:2px
  classDef external fill:#ffffff,stroke:#e65100,color:#e65100,stroke-width:2px
  class user person
  class traefik,idle,web,admin,api,redis,ops container
  class cf,pg,minio,auth,wallet,mail,coolify external
  style fs fill:none,stroke:#1565c0,stroke-width:2px
```

| Block                   | Responsibility                                                                                          | Holds                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `apps/web`              | Public pages, signup, account pages, QR flows, PWA shell                                                | No data credentials               |
| `apps/admin`            | Admin UI. A pure API client, built to static files                                                      | No secrets, no data credentials   |
| `apps/api`              | All business rules, authorisation, the browser session, data and storage access, integrations           | Data and identity credentials     |
| Migrator                | Runs the Prisma migrations as a one-shot container, built from the API image, before the API is healthy | Data credentials                  |
| `apps/idle`             | Answers every request when the live stack is stopped                                                    | Nothing                           |
| `apps/ops`              | Starts and stops the stack by date. Gated on the wrap-up                                                | The Coolify token and `OPS_TOKEN` |
| Redis                   | Cache, rate-limit counters, QR token IDs, access grants, job locks. One per environment                 | Only the API connects             |
| PostgreSQL, MinIO       | Data and files. Shared with other NEI apps                                                              | Only the API connects             |
| `packages/api-contract` | `openapi.json`, generated types and the client factory                                                  | Imported by web and admin         |
| `packages/ui`           | Theme tokens and a few shared components                                                                | Imported by web and admin         |
| `packages/config`       | Shared tooling configuration                                                                            | Extended by each app              |

**Data ownership.** The API is the only part that reads or changes data. No frontend sees a database model.

**Routing.** Traefik sends `/api/*` to the API, except `/api/ops/*`, which it never routes. It sends `/admin/*` to admin and everything else to web, with the idle page behind it as a fallback.

## 5.2 Level 3: components

The components of each container are described on its own page.

| Block | Page                                                                     | Covers                                                       |
| ----- | ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| API   | [apps/api/docs/architecture.md](../../apps/api/docs/architecture.md)     | Layers, modules, data model, rules, tests                    |
| Web   | [apps/web/docs/architecture.md](../../apps/web/docs/architecture.md)     | Next.js edges, folders, data fetching, rendering and caching |
| Admin | [apps/admin/docs/architecture.md](../../apps/admin/docs/architecture.md) | Stack, folders, conventions, auth flow                       |
| Idle  | [apps/idle/docs/architecture.md](../../apps/idle/docs/architecture.md)   | Modes, catch-all routing, service-worker reset               |
| Ops   | [apps/ops/docs/architecture.md](../../apps/ops/docs/architecture.md)     | Reconcile algorithm, maintenance, token isolation            |

The packages are private workspace packages, named `@fallstack/*`, and are never published. The apps import them as workspace dependencies. The endpoint list is generated into `packages/api-contract/openapi.json`. Do not maintain it by hand.

## 5.3 Repository layout

```text
fallstack-app/
├── apps/         api, web, admin, idle, ops (each with its own docs/; AGENTS.md planned)
├── packages/     api-contract, ui, config
├── docs/         this documentation, and decisions/
├── .agents/      skills/ (tool-neutral agent skills)
├── scripts/      agents/ (local setup of agent files)
├── e2e/          cross-app journeys (planned)
├── infra/        Traefik configuration and local development files (planned)
├── season.json   phase dates (planned)
└── .github/      workflows, CODEOWNERS, templates
```
