# ADR024: Build images in GitHub Actions and deploy by pulling

Status: Accepted
Date: 2026-12-04

## Context

Building on the server caused memory spikes and out-of-memory errors in Node (website ADR 0019).

## Decision

We will build every image in GitHub Actions and push it to GHCR, tagged with the commit SHA. Coolify only pulls images. Turborepo's list of affected apps decides which images are built and which deploy webhooks are called, with the API first. Coolify's automatic deploy stays off. A rollback deploys a previous tag.

## Consequences

The server never builds, so the memory spikes are gone. Deploys are decided in one place.

How CI deploys out of season is not settled, because a webhook starts a stopped app (see the deployment view). We rejected building from Git inside Coolify and redeploying every app on every push.
