# ADR035: Use Prisma Migrate for schema changes

Status: Accepted
Date: 2026-12-04

## Context

The monolith moved from `prisma db push`, which left no history, to committed migrations with a baseline (website ADR 0002). The new API keeps Prisma and that history.

## Decision

We will track every schema change in committed Prisma migrations, generated locally with `prisma migrate dev` and committed with the change that needs them. We will never edit an applied migration. The schema is split into one file per module. A `migrator` image target runs `prisma migrate deploy` before the API is healthy. Production databases that predate the baseline mark it as already applied.

## Consequences

Schema changes are reviewable next to the code, and a deploy applies pending migrations before it serves traffic. The new model needs backfills: student number, consent version, course and company slug.

We rejected `prisma db push`, which keeps no history.
