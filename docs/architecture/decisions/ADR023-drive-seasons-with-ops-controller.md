# ADR023: Drive the seasons with an ops controller

Status: Accepted
Date: 2026-12-04

## Context

Coolify cannot schedule starting and stopping resources. Its scheduled tasks run only inside running containers. GitHub disables scheduled workflows in public repositories after 60 days without activity, which is the off-season. The API is stopped off-season, so it must not hold the Coolify token. The monolith's operational modes (website ADR 0043) are not carried over.

## Decision

We will run a small Alpine container, `ops`, all year in production. A daily Coolify scheduled task runs its script. The script reads the phase dates from `season.json` (copied in at build time), asks the Coolify API what runs, and starts or stops only the difference. Start order is Redis, the API (its migrator first), web, then admin. Stop order is the reverse. It reports to a team channel. It is idempotent, so it also corrects manual changes. A maintenance window is opened with `MAINTENANCE_UNTIL`.

The stack leaves the post-event phase only when `GET /api/ops/wrap-up-status` says the wrap-up is done. That endpoint is read-only, takes a shared `OPS_TOKEN` as a bearer token, compares it in constant time, is not routed by Traefik, and is reachable only from the controller's private network. The token is rotated each season. Otherwise the controller alerts the team and keeps the stack up. The Coolify token lives only in this container.

## Consequences

Seasons change without a person remembering to do it, and a date cannot switch off a stack that still holds CVs to hand over. A leaked `OPS_TOKEN` shows only whether the wrap-up is done.

The cost is a container to maintain and the Coolify facts to verify on the deployed version. We rejected GitHub Actions cron, manual switching, a Zitadel machine user, a direct database read, a public endpoint and a host timer.
