# ADR018: Use no API version and add-only changes in season

Status: Accepted
Date: 2026-12-04

## Context

Only the web and admin apps call the API, and both are built from the same commit. A contract change fails their typecheck in the same pull request. The real gap is a deploy, when web and API run different versions for minutes, and old bundles live on in open tabs and installed PWAs. Outside the season the stack is stopped and deploys together.

## Decision

We will put no version in the API path. While the live stack runs, API and schema changes only add: new fields, endpoints and columns. Removals and renames wait for the off-season or a maintenance window. A column that must change in season follows expand, migrate, contract. We will add `/api/v1` only if a consumer outside the repository appears.

## Consequences

Existing `/api/*` paths keep working at the switch, and the paths stay simple. The cost is discipline: a removal cannot ship during the season.

We rejected versioning in the URL or in a header, which would mean running two API versions on a memory-limited server.
