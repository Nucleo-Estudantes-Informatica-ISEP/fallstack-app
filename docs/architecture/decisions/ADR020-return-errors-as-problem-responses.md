# ADR020: Return errors as RFC 9457 problem responses

Status: Accepted
Date: 2026-12-04

## Context

The frontends need one predictable error shape, and they translate messages instead of showing server text.

## Decision

We will answer errors with `application/problem+json` (RFC 9457). It has an absolute `type` that does not resolve, a title, a status, a detail and an instance. Extensions are `errors[]` (a pointer and a code) and `requestId`. Each domain error declares its type once in a registry in `common/http`, and the registry is exported into `openapi.json`. The frontends map every type to a message, so a missing one fails the typecheck. They never show `detail` as it is.

## Consequences

Nothing is invented, because the shape is an IETF standard. A new error type must be translated before it compiles.

We rejected a plain `{ error }` body and a custom envelope.
