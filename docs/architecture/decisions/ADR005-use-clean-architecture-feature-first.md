# ADR005: Use clean architecture, feature first

Status: Superseded in part by [ADR043](ADR043-give-every-aggregate-a-domain-layer.md)
Date: 2026-12-04

## Context

Contributors change every year, so structure must be enforced by tools, not remembered. The API has modules with real business rules, such as actions and attendance, and modules that only store content.

## Decision

We will use clean architecture, organised by feature first and then by layer. Each module has up to four layers: `domain`, `application`, `infrastructure` and `presentation`. Dependencies point inward. Repository interfaces live in `domain`, and other ports live in `application`. Writes go through aggregates, and reads go through query interfaces. A module gets a `domain` layer only when a real rule appears. Services are split by cohesion, and a use-case class is used only for a complex operation.

Lint checks the dependency rules: `domain` imports only `shared`, `application` imports its own `domain`, outer layers never import each other, `@prisma/client` stays in `core/database` and `infrastructure`, and modules never import each other's files.

## Consequences

Boundaries are checked in CI, and the domain is tested with in-memory fakes. Depth follows the rules in each module, so simple modules stay small.

The cost is more files and indirection, and a steep start for newcomers (an open risk). We rejected layer-first folders and full domain modelling for every module.
