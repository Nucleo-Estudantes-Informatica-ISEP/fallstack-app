# ADR019: Mark the administration area with an /api/admin prefix

Status: Accepted
Date: 2026-12-04

## Context

The same noun has two meanings. The public company page, `/api/companies/{slug}`, shows active companies, localised, cached and identified by slug. The admin company record has all fields in both languages, is never cached and is written to. NEI members also need a few administration endpoints, such as an action's QR code.

## Decision

We will put administration endpoints in separate controllers inside each module, under `/api/admin/`. Everything under the prefix needs the `admin` role, except a few endpoints marked for `nei-member` too, such as an action's QR code and the attendance views. There is no admin module. Paths outside the prefix are resources with their own access rule.

## Consequences

One prefix lets us guard, audit and rate-limit the administration area in one place. The generated client stays typed, because each path has one response shape.

We rejected one path whose response depends on the caller's role, which breaks typing, risks cache mix-ups and leaks fields. We also rejected a `/api/public/` prefix, which would break existing public `/api` URLs at the switch.
