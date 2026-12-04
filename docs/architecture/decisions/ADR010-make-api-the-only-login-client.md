# ADR010: Make the API the only login client

Status: Accepted
Date: 2026-12-04

## Context

AuthNEI (Zitadel) is the only identity provider, and the apps hold no passwords. In the monolith, the Next.js app is itself the login client and keeps its own session (website ADR 0003). With three apps, two of them frontends, each would need its own login code, and tokens could reach the browser. RFC 10017 (BCP 212) describes the alternative: a backend for the browser that holds the tokens.

## Decision

We will make the API the only login client of AuthNEI and the only issuer of the session. It runs the login flow at `GET /api/auth/login` and `GET /api/auth/callback`, keeps the tokens on the server, and gives the browser only a session cookie. Logout is `POST /api/auth/logout`, and it also ends the AuthNEI session. The web and admin apps learn who the user is from `GET /api/auth/session`.

## Consequences

Tokens never reach the browser, and there is one login implementation. The redirect address `/api/auth/callback` is registered with AuthNEI and does not change.

AuthNEI's availability on event day stays a risk, which signed sessions soften (see the record on session lifetimes). We rejected a login client in the single-page app that holds bearer tokens, and a backend that only mediates tokens.
