# ADR011: Use a Lax session cookie with an origin check

Status: Accepted
Date: 2026-12-04

## Context

RFC 10017 recommends `SameSite=Strict`. Many students arrive from other sites (Linktree, Instagram, LinkedIn, Gmail, search, Devpost). With `Strict`, the first server-rendered page would show them logged out. Browsers also treat every `*.nei-isep.org` app as one site, so `SameSite` alone does not stop a request from a compromised sibling subdomain.

## Decision

We will name the session cookie `__Host-fallstack_session` and set `HttpOnly`, `Secure`, `SameSite=Lax` and `Path=/`, with no `Domain`. A global origin check rejects POST, PUT, PATCH and DELETE unless `Origin` (or `Referer`) equals the public URL. No endpoint changes state on GET. We will not use CSRF tokens. The login-state cookie is scoped to `/api/auth` and stays `Lax`.

## Consequences

The origin check is the main defence, with `Lax` as a second layer. Typed addresses, bookmarks, installed PWAs and QR scans send the cookie either way. Switching to `Strict` is a one-attribute change.

We will revisit `Strict` if a security review requires it or if an endpoint must ever change state on GET. The reasoning assumes the production host is a subdomain of `nei-isep.org`. We rejected `Strict` and CSRF tokens.
