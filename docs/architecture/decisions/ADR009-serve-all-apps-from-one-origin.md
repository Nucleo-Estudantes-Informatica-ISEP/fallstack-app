# ADR009: Serve all apps from one origin

Status: Accepted
Date: 2026-12-04

## Context

The browser talks to three apps. They share a session cookie, and any cross-origin setup adds CORS rules and a harder defence against cross-site requests.

## Decision

We will serve everything from one address. Traefik routes `/api/*` to the API, `/admin/*` to the admin app and everything else to the web app.

## Consequences

There is no CORS configuration. The session cookie is shared, and the CSRF defence stays simple (see the record on the session cookie). The paths `/api` and `/admin` are reserved, and the admin app is built with a base path of `/admin/`.

We rejected subdomains.
