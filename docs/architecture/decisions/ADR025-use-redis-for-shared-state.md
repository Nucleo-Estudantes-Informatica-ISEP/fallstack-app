# ADR025: Use Redis for shared state

Status: Accepted
Date: 2026-12-04

## Context

Several API copies need shared state: rate limits, one-time values and job locks (website ADR 0025). The monolith already hosts and verifies a standalone Redis per environment (website ADR 0021, which replaced ADR 0015).

## Decision

We will use one standalone Redis per environment, as a Coolify database resource on its own network. It is never public and has no host port. Only the API joins it. `REDIS_URL` and `REDIS_KEY_PREFIX` are required. It holds the cache for hot data, rate-limit counters, access grants, used QR token IDs and job locks. It runs with a password, `appendonly yes`, `appendfsync everysec` and no snapshots, and with `maxmemory-policy volatile-lru`. Every key has a TTL, set through one wrapper in `core/cache`. Commands have short timeouts and no retries in the request path. Its health check is an authenticated `PING` that must answer `PONG`, run from a host timer, because Coolify 4.5.x ignores custom health options.

When Redis is down, cache reads go to PostgreSQL, scheduled jobs skip the run, and rate limits fall back to an in-process limiter at the budget divided by the number of copies. QR single-use checks and access grants fail closed with a 503. Every fallback raises an alert.

## Consequences

Replicas share state, and a Redis failure degrades the service without opening a security hole.

The cost is that personal scans stop while Redis is down. The `maxmemory` value is set from staging measurements. We rejected Redis inside the app's Compose file, two instances, `noeviction` and failing open.
