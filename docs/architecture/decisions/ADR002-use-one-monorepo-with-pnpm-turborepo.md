# ADR002: Use one monorepo with pnpm and Turborepo

Status: Accepted
Date: 2026-12-04

## Context

The three apps and their shared code change together, above all when the API contract changes. The student team rotates every year, and several repositories would mean five repositories to maintain: the API, the web app, the admin app, the documentation and the monolith.

## Decision

We will keep everything in one repository, `fallstack-app`, with `apps/*` and `packages/*`. We will use pnpm workspaces, `workspace:*` dependencies and Turborepo, so that tasks run only for the workspaces a change affects. Each app has its own Dockerfile, built from a pruned copy of the workspace (`turbo prune <app> --docker`).

## Consequences

A contract change and the client changes that follow it land in one pull request. CI is one workflow that builds only what is affected. Deploys are decided by GitHub Actions from the same affected list.

The cost is one history for all apps, repository-wide permissions (CODEOWNERS limits the sensitive paths) and a build tool to learn. Pruned Docker builds need care.
