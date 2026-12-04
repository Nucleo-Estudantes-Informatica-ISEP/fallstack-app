# ADR040: Separate liveness from readiness

Status: Accepted
Date: 2026-12-04

## Context

A health check that only shows the process answers can stay green while a dependency is down. Restarting every copy during a shared database, storage or identity outage repairs nothing (website ADR 0024 and 0027).

## Decision

We will provide `GET /api/health` for liveness, used by the Docker health check, and `GET /api/ready` for readiness. Readiness needs no session. It checks PostgreSQL with a bounded `SELECT 1`, Redis with an authenticated `PING` that must answer `PONG`, MinIO and AuthNEI. It has a two-second deadline, shares concurrent probes and caches for five seconds. A failure is a generic 503. The API also shuts down gracefully, so a deploy does not cut requests in flight.

## Consequences

Operators can tell a live process from an unavailable dependency, and readiness never restarts a service.

We rejected one combined endpoint.
