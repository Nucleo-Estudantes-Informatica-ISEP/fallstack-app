# ADR027: Back up data outside the server

Status: Accepted
Date: 2026-12-04

## Context

Data must survive the loss of the server, and backups must not depend on the app's containers or on the season (website ADR 0018).

## Decision

We will run a host job every day at 02:15 (Europe/Lisbon). It encrypts the FallStack PostgreSQL schemas and MinIO buckets with `age` and uploads them to a private EU Cloudflare R2 bucket. It keeps 30 copies and emails the owner when it fails.

## Consequences

Backups continue while the stack is stopped, and they are off the server.

Only one restore has been rehearsed, on the production server (website ADR 0029). Recovery after losing the server is unproven, and no recovery point or time is agreed. Later rehearsals run on a separate host. We rejected a Coolify scheduled task, which runs only inside a running container.
