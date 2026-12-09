# ADR043: Give every module with an aggregate a domain layer

Status: Accepted
Date: 2026-12-09
Supersedes: [ADR005](ADR005-use-clean-architecture-feature-first.md) in part

## Context

[ADR005](ADR005-use-clean-architecture-feature-first.md) says a module gets a `domain` layer "only when a real rule appears". It does not say what a real rule is, so each contributor has to judge it again. That conflicts with its own context: structure must be enforced by tools, not remembered.

The API page also says business rules live in value objects, not in Zod. A module without a domain layer has no value objects, so its rules end up in Zod or in services. Even a basic rule, such as "a company name has at most 100 characters" or "a sponsor always has a logo", is a business rule.

## Decision

We will give a module a `domain` layer when it holds an aggregate. Business rules live in the domain, however small. Input checks stay in Zod at the HTTP edge: types, required fields, body size and identifier formats.

The modules `auth`, `media`, `audit`, `reporting` and `editions` hold no aggregate, so they have no domain layer. The `media` deletion queue and the `audit` entries are records of the infrastructure, with no business rule of their own, so they are not aggregates.

All other rules of [ADR005](ADR005-use-clean-architecture-feature-first.md) stay as they are.

## Consequences

No judgement is left to make: a module has a domain layer if and only if it holds an aggregate. The modules `companies` (with ranks and employees), `sponsors`, `faq`, `schedule` and `interests` get a domain layer. The lean form without `domain/` no longer exists.

Small modules have more files and some indirection. In return, their rules are tested without the framework, like the rest. The API page, chapter 4 and the index in chapter 9 change with this record.
