# ADR032: Log entity IDs only

Status: Accepted
Date: 2026-12-04

## Context

Logs reach more people than the database does.

## Decision

We will never log CV contents, emails, names, tokens, session IDs, QR tokens or grant IDs. We log entity IDs only, and no request or response bodies. Redaction is configured once in `core/logger`, and a test fails if a listed field appears.

## Consequences

A leak through logs is harder to cause. Debugging relies on IDs and the request ID.

We rejected relying on care at each call and logging bodies.
