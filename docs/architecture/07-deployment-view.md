# 7. Deployment view

This chapter covers production. FallStack is needed for a few weeks a year, so only two small containers run all year, and Coolify only pulls images that GitHub built.

## 7.1 Infrastructure

Decisions: [ADR022](decisions/ADR022-route-to-idle-page-by-priority.md), [ADR027](decisions/ADR027-back-up-data-outside-the-server.md).

```mermaid
flowchart TB
  gh["GitHub Actions"] -->|"push image"| ghcr["GHCR"]
  gh -->|"deploy webhook"| coolify
  cf["Cloudflare"] --> traefik

  subgraph vps["OVH server"]
    coolify["Coolify"]
    traefik["Traefik"]
    subgraph always["Always on"]
      idle["idle"]
      ops["ops"]
    end
    subgraph season["By season"]
      web["web"]
      admin["admin"]
      api["api and migrator"]
      redis[("Redis")]
    end
    subgraph shared["Shared with other NEI apps"]
      pg[("PostgreSQL")]
      minio[("MinIO")]
    end
    backup["Host backup job"]
  end

  ghcr -->|"pull"| coolify
  ops -->|"start, stop"| coolify
  traefik --> web & admin & api
  traefik -->|"fallback"| idle
  api --> pg & minio & redis
  backup -->|"daily, encrypted"| r2[("Cloudflare R2")]
```

Traefik sends traffic to the live web app when it runs and to the idle page when it does not. The idle page runs all year at the lowest routing priority, and the web app has a higher one. Stopping the live stack makes traffic fall through to the idle page. Starting it takes traffic back. There is no switch to coordinate, and a broken live deploy falls back on its own.

| Block | Runs as                   | Image                                              | Notes                                                                      |
| ----- | ------------------------- | -------------------------------------------------- | -------------------------------------------------------------------------- |
| web   | Coolify application       | Next.js `standalone` output                        | Reaches the API by its internal hostname                                   |
| admin | Coolify application       | nginx on Alpine with the built files               | Fallback to `index.html`. Hashed assets cached, `index.html` not.          |
| api   | Coolify application       | Production-only dependencies, Alpine or distroless | Target `app`. Target `migrator` runs migrations before the API is healthy. |
| idle  | Coolify application       | nginx on Alpine                                    | Router priority 1, set by a custom label on this service only              |
| ops   | Coolify application       | Alpine with `curl` and `jq`                        | No domain, not reachable from outside                                      |
| Redis | Coolify database resource | Redis                                              | One per environment, on its own network. Only the API joins it.            |

## 7.2 Seasons

Decisions: [ADR023](decisions/ADR023-drive-seasons-with-ops-controller.md).

```mermaid
stateDiagram-v2
  [*] --> OffSeason
  OffSeason --> Countdown: date
  Countdown --> PreEvent: date
  PreEvent --> Event: date
  Event --> PostEvent: date
  PostEvent --> OffSeason: date, only after the wrap-up
```

The idle page and the ops controller run in production only. Staging and dev run the stack without them, so the stack can be started there for preparation, with no fallback in front of it.

A maintenance window can be opened in any phase (see [ops](../../apps/ops/docs/architecture.md#maintenance)).

| Container            | Off-season | Countdown             | Pre-event    | Event                               | Post-event   | Maintenance  |
| -------------------- | ---------- | --------------------- | ------------ | ----------------------------------- | ------------ | ------------ |
| idle                 | on         | on, shows a countdown | on, fallback | on, fallback                        | on, fallback | on, fallback |
| ops                  | on         | on                    | on           | on                                  | on           | on           |
| web                  | off        | off                   | on           | on                                  | on           | if needed    |
| api and migrator     | off        | off                   | on           | on, scaled if load tests require it | on           | on           |
| Redis                | off        | off                   | on           | on                                  | on           | on           |
| admin                | off        | off                   | on           | on                                  | on request   | on           |
| PostgreSQL and MinIO | on         | on                    | on           | on                                  | on           | on           |

The phase dates are in one file, `season.json` at the repository root. The idle page and the ops controller read it at build time. The dates change every year and belong in the new-edition checklist. The real pre-event and post-event dates are `TBD`.

```json
{
  "edition": 2027,
  "phases": [
    { "phase": "countdown", "from": "YYYY-MM-DD" },
    { "phase": "pre-event", "from": "YYYY-MM-DD" },
    { "phase": "event", "from": "YYYY-MM-DD", "to": "YYYY-MM-DD" },
    { "phase": "post-event", "to": "YYYY-MM-DD" }
  ]
}
```

## 7.3 Runtime configuration

| Setting                      | Where                        | Purpose                                                                                                                                                      |
| ---------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `season.json`                | Repository root              | Phase dates                                                                                                                                                  |
| `MAINTENANCE_UNTIL`          | ops container                | Keeps the stack up until that date                                                                                                                           |
| Coolify API token            | ops container only           | Starts and stops resources. Never in the idle container or the API.                                                                                          |
| `OPS_TOKEN`                  | API and ops only             | Bearer token for `/api/ops/*`. Rotated each season.                                                                                                          |
| Session and signing secrets  | Every copy of a service      | **Identical on every copy.** Coolify generates different secrets per copy unless they are set by hand, and a token signed by one copy then fails on another. |
| Redis address and key prefix | API                          | `REDIS_URL` and `REDIS_KEY_PREFIX`, both required. The prefix tells environments apart on one Redis (`fallstack:dev:`, `fallstack:main:`).                   |
| Public URL                   | API                          | The origin check compares `Origin` to it                                                                                                                     |
| Memory limits                | Compose, per container       | No service starves the server. The numbers come from staging (`TBD`).                                                                                        |
| Body limits                  | Traefik and API              | Must allow 256 MiB for company videos                                                                                                                        |
| Environment schema           | One validated config per app | Startup validation. The single source of truth for settings.                                                                                                 |

## 7.4 Build and release

Decisions: [ADR024](decisions/ADR024-build-images-in-github-actions.md).

1. A push runs the tests and builds the Docker image of each affected app.
2. The image is pushed to GHCR, tagged with the commit SHA.
3. If `season.json` says the app should run now, the workflow calls the app's Coolify deploy webhook. Coolify pulls the image and runs it. Otherwise the workflow stops after the push (see below).
4. A rollback deploys a previous tag.
5. GitHub Actions decides which apps deploy, through Turborepo's affected list. Coolify auto deploy stays off.
6. At the end of each edition the deployed commit gets the `<year>-edition` tag.

This removes build memory spikes from the server, which caused earlier out-of-memory errors.

**Builds out of season.** A deploy webhook starts an app that is stopped. A build in April must not start web, admin or the API, so out of season the workflow only builds and pushes the image. The ops controller deploys the newest image when it starts the stack for the next season. The idle page and the ops controller run all year, so they deploy on every push. _Proposed_, and the Coolify behaviour is in [7.7](#77-coolify-facts-to-verify).

Today the repository has only the CI checks (see [08](08-concepts.md#87-testing-and-supply-chain)). The image build and deploy workflows come with the apps. Which branch deploys where, and whether staging and production are separate, is `TBD`. A separate staging environment is _proposed_: its own Coolify resources, secrets, database and bucket.

## 7.5 Scaling and limits

- **One copy of each app by default.** The monolith ran three web copies at the 2026 event because it rendered and served everything in one process. The new web app serves cached pages and calls the API, so it should need fewer.
- **API.** A second copy for event days is added only if load tests show it is needed. It is balanced with Coolify's Traefik configuration for `/api` only.
- **Web.** Whether web ever runs more than one copy, and how its traffic is balanced, is `TBD` until the load tests show a need. A Traefik file-defined route must not be used for it: such a route does not disappear when the containers stop, and it would break the idle fallback.
- **Never duplicate a whole Coolify resource.** A duplicate keeps receiving automatic deploys, and against the same database it starts a second migrator and cleanup worker. Add extra copies to the same resource.
- Capacity target: 1,200 homepage users and 200 heavy users (QR scans, CV uploads, check-in).
- If web runs two or more copies, each has its own page cache (see [web](../../apps/web/docs/architecture.md#rendering-and-caching)).

## 7.6 Backups and monitoring

- **Backups.** A host job runs daily at 02:15 (Europe/Lisbon), encrypts the FallStack PostgreSQL schema and MinIO buckets, and uploads them to a private EU Cloudflare R2 bucket. It keeps 30 copies and emails the owner when it fails. It is independent of the app and of the season. One restore was rehearsed on 3 Nov 2026, on the production server. It does not show that the data can be recovered after losing the server, and no recovery point or time is agreed. Later rehearsals run on a separate host, with a named data owner approving it (see [11](11-risks-and-debt.md)).
- **Monitoring.** The API and web app can expose a Prometheus listener on a private port. One Prometheus and Telegraf pair runs per Docker host. GlitchTip holds errors, one project per service.

## 7.7 Coolify facts to verify

Check these on the Coolify version deployed when the stack is scaffolded.

- The Coolify API is enabled, the token can write, and the server's IP is allowed if the API allowlist is on.
- Start, stop and restart endpoints exist for applications. Redis is a database resource, so the database start and stop endpoints are also needed.
- Scheduled tasks run only inside a running container, which is why ops stays up all year.
- A deploy webhook starts a stopped application, and the ops controller can start an application with a deploy call that pulls the newest image. If either is false, the out-of-season build rule in [7.4](#74-build-and-release) needs another mechanism.
- Hands-on on staging: stop web and confirm the idle page answers, then start it and confirm web takes over.
- Hands-on on staging: web reaches the API by its internal hostname.
- On 4.5.x, custom Docker options ignore `--label` and `--health-cmd`, so the Redis health check runs from a host timer.
