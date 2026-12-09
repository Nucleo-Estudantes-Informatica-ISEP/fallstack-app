# API architecture (`apps/api`)

Decisions: [ADR004](../../../docs/architecture/decisions/ADR004-use-nestjs-on-fastify-for-api.md), [ADR005](../../../docs/architecture/decisions/ADR005-use-clean-architecture-feature-first.md), [ADR042](../../../docs/architecture/decisions/ADR042-split-users-from-auth.md), [ADR043](../../../docs/architecture/decisions/ADR043-give-every-aggregate-a-domain-layer.md), [ADR008](../../../docs/architecture/decisions/ADR008-generate-and-share-api-contract.md), [ADR020](../../../docs/architecture/decisions/ADR020-return-errors-as-problem-responses.md), [ADR035](../../../docs/architecture/decisions/ADR035-use-prisma-migrate-for-schema-changes.md), [ADR036](../../../docs/architecture/decisions/ADR036-expire-and-revoke-wallet-passes.md), [ADR037](../../../docs/architecture/decisions/ADR037-queue-file-deletions-durably.md), [ADR038](../../../docs/architecture/decisions/ADR038-upload-company-mp4-videos.md).

The API holds all data and business rules. It is the only part of FallStack that talks to PostgreSQL, MinIO, Redis and AuthNEI. System context, sessions, API conventions, caching and deployment are in [docs/architecture](../../../docs/architecture/README.md) (chapters 5, 7 and 8). This page covers only what is inside the API.

## Stack

NestJS on Fastify, TypeScript, Prisma 6, Zod with `nestjs-zod` for request validation, and OpenAPI through `@nestjs/swagger`. Logging is `nestjs-pino`, rate limiting is `@nestjs/throttler` on Redis, and metrics come from an opt-in Prometheus listener on a private port. `scripts/generate-openapi.ts` writes `packages/api-contract/openapi.json`. The file is committed, and CI fails on a difference.

## Layout

The API follows **clean architecture**, organised by **feature first, then by layer**. Each business feature is a module with its own layers: the business rules are at the centre, and every dependency points inward. The framework, the database and the HTTP layer are outside and replaceable. Nest enforces only which modules import which. The folder rules below are conventions that lint checks.

```text
apps/api/
├── src/
├── prisma/            schema (one file per module), migrations, seed
├── privacy-policy/    versioned policy files and the list of versions
├── scripts/           generate-openapi.ts, wipe.ts
├── test/              end-to-end tests, and load/ for k6
├── Dockerfile         two targets: app and migrator
└── AGENTS.md
```

```text
src/
├── main.ts, app.module.ts
├── config/            environment schema and settings
├── core/              stateful parts wired once: database, cache, events, session, logger, health
├── integrations/      external systems: zitadel, s3, mailer, google-wallet
├── common/            reusable Nest building blocks: decorators, filters, guards, pipes, http
├── shared/            code that needs no framework: base classes, errors, ports, helpers
└── modules/           one folder per business feature
```

| If the code...                | It goes in           |
| ----------------------------- | -------------------- |
| names a business concept      | `modules/<feature>/` |
| holds state and is wired once | `core/`              |
| talks to an external system   | `integrations/`      |
| is a reusable Nest construct  | `common/`            |
| is needed by the domain       | `shared/`            |
| is a database artefact        | `prisma/`            |

If a piece of code does not fit, ask before adding a folder.

## Inside a module

A module that holds an aggregate has four layers. The example is `students`.

```text
students/
├── students.module.ts
├── domain/           business rules, no framework code: aggregate, repository interface, value-objects, policies, events, errors
├── application/      use cases: ports (interfaces to the outside) and services
├── infrastructure/   real implementations: Prisma repositories and mappers, storage, adapters
├── presentation/     http (controllers, dto), listeners, jobs
└── test/             in-memory fakes
```

A module has a `domain/` layer when it holds an aggregate, however small, so business rules live in value objects and aggregates. Input checks stay in Zod at the HTTP edge: types, required fields, body size and identifier formats. A module without an aggregate has no `domain/`: `auth`, `media`, `audit`, `reporting` and `editions`. See [ADR043](../../../docs/architecture/decisions/ADR043-give-every-aggregate-a-domain-layer.md).

## Dependency rules

Lint checks these. Layers point inward: nothing in `domain/` depends on anything outside it.

```mermaid
flowchart LR
  presentation --> application
  infrastructure --> application
  presentation --> domain
  infrastructure --> domain
  application --> domain
  domain --> shared
  application --> shared
```

1. `domain/` imports only `shared/`.
2. `application/` imports its own `domain/` and `shared/`.
3. `infrastructure/` and `presentation/` import their own module's `application/`, `domain/` and `shared/`. `infrastructure/` may also use `core/` and `integrations/`, and `presentation/` may also use `common/`. They never import each other.
4. `@prisma/client` is allowed only in `core/database/` and `modules/*/infrastructure/`.
5. Modules never import each other's files. They use what the other module exports, and events.
6. The module file, such as `students.module.ts`, is the only place that connects an `application/` port to its `infrastructure/` class.

## Conventions

- **Services are small.** Each method is one use case. Split a service when it takes more than four or five dependencies, passes about 200 lines, or has two groups of methods that share no dependencies. Use a `*.use-case.ts` class only for a complex operation, such as completing an action.
- **Writes and reads are separate.** Writes go through aggregates. Reads go through query interfaces that return read models straight from Prisma.
- **Admin endpoints** are separate controllers inside each module under `/api/admin/...`, with a role check. There is no admin module.
- **Errors.** The domain throws errors with no HTTP status. One global filter maps them to problem responses, using the registry in `common/http`.
- **Between modules.** Call only providers the other module exports. React through domain events: the publisher owns the event and the consumer owns the listener.
- **Validation.** Request and response types live in each module's `presentation/http/dto/`. Business rules live in value objects, not in Zod.
- **Names.** Files are kebab-case `<name>.<role>.ts`, such as `student.aggregate.ts`. Module folders are plural and domain files singular.
- **Logging.** Entity IDs only. See [08](../../../docs/architecture/08-concepts.md#83-privacy-and-data-lifecycle).
- **Jobs and Redis.** See [08](../../../docs/architecture/08-concepts.md#84-caching-rate-limits-and-redis).
- **Tests.** Unit tests sit next to the code as `*.spec.ts`, with in-memory fakes. Repository tests use a real PostgreSQL. End-to-end tests are in `test/`.

## Modules

Depth says how much domain code a module has. A light module has a small domain layer with a few rules. _Edition_ data is cleared when a new edition starts. _Persistent_ data lasts across editions.

| Module                                     | Depth            | Models                                                                                                                    | What it protects                                                                                                |
| ------------------------------------------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `actions`                                  | Full             | `Action` (live flag resets each edition), `ActionCompletion` (edition)                                                    | Only live actions. One completion per student. QR codes rotate and expire.                                      |
| `attendance`                               | Full             | `AttendanceCheckIn` (edition, deleted after delivery)                                                                     | One check-in per student, event day and period (morning or afternoon). Scanning by NEI members and admins only. |
| `passes`                                   | Medium           | `WalletPass`                                                                                                              | Single-use QR tokens. Permanent code format and uniqueness. Wallet issuance that is safe to retry.              |
| `saved-students`                           | Medium           | `SavedStudent` (edition)                                                                                                  | One save per company and student. The booth action. Access to the profile.                                      |
| `students`                                 | Medium           | `Student`                                                                                                                 | Student number, consent version, CV retention, profile visibility, year and course.                             |
| `companies`                                | Light            | `Company` and its profile and style, `CompanyRank`, `Employee` (all persistent; active flag and rank change each edition) | The employee invite code is stored hashed.                                                                      |
| `sponsors`, `faq`, `schedule`, `interests` | Light            | `Sponsor`, `FaqEntry`, `ScheduleEvent`, `Interest`                                                                        | Content with ordering. The schedule checks for overlaps within a day.                                           |
| `media`, `audit`                           | Infrastructure   | `StorageDeletion` (retry queue), `AuditEntry` (kept one year)                                                             | File storage and deletion, image conversion and the logo sanitiser. The audit trail.                            |
| `reporting`                                | Queries only     | none                                                                                                                      | Dashboards, statistics, the weighted giveaway draw.                                                             |
| `users`                                    | Medium           | `User`                                                                                                                    | The link to AuthNEI, set once. The verified email. The active flag.                                             |
| `auth`                                     | No domain        | none                                                                                                                      | The login flow and the session. It uses `users`.                                                                |
| `editions`                                 | Application only | none                                                                                                                      | "Start new edition", the wrap-up and the wrap-up status that ops reads.                                         |

## Data and files

| Store         | Holds                                                                   | Access                                            |
| ------------- | ----------------------------------------------------------------------- | ------------------------------------------------- |
| PostgreSQL 16 | All business data. FallStack tables are in their own schema.            | Only the API. Shared with NEI apps.               |
| MinIO (S3)    | CVs, avatars, logos, company videos, in separate buckets                | Only the API. Shared with NEI apps.               |
| Redis         | Cache, rate-limit counters, access grants, used QR token IDs, job locks | Only the API. Not shared. Short-lived state only. |

- Prisma is used only in `core/database` and each module's `infrastructure/persistence`. A mapper turns a Prisma record into a domain object and back, so the domain never sees Prisma types.
- The Prisma schema is one file per module in `prisma/schema`. Migrations are in `prisma/migrations`. Rules: [08](../../../docs/architecture/08-concepts.md#86-scheduled-jobs-and-database-changes).
- The database enforces what it can: uniqueness, references and required values. A student has one save per company, one completion per action and one check-in per day and period. There are no role enums, because roles come from AuthNEI.
- The browser never gets storage credentials. The API streams uploads and downloads. When a record is deleted, its files are queued in `StorageDeletion` and a retrying job removes them.
- Rules for transactions and concurrent updates are `TBD`.

## Endpoints

The list of endpoints is generated into `packages/api-contract/openapi.json`. Conventions and roles are in [08](../../../docs/architecture/08-concepts.md#82-api-conventions). Health: `GET /api/health` (liveness) and `GET /api/ready` (dependencies). The API shuts down gracefully, so a deploy does not cut requests in flight.
