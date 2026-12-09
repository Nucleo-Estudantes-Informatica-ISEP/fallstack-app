# ADR003: Keep shared packages private to the workspace

Status: Accepted
Date: 2026-12-04

## Context

The apps share three packages: `api-contract`, `ui` and `config`. Publishing them to npm would need an npm organisation, a release workflow and a changeset on every pull request. The npm organisation is one more account that belongs to NEI and must be handed over each year. Nobody outside the repository uses the packages.

## Decision

We will keep the packages private. They are named `@fallstack/*`, imported as workspace dependencies and never published.

## Consequences

There is no release workflow, no version numbering and no npm account to hand over. Other NEI repositories cannot import the packages.

If another NEI repository needs the UI or the API client, we will revisit this. Publishing to npm, or moving the UI to a shared toolkit, is the likely next step. We rejected publishing to npm now and GitHub Packages.
