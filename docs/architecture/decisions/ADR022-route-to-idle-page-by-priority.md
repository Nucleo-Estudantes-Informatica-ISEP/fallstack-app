# ADR022: Route to the idle page by router priority

Status: Accepted
Date: 2026-12-04

## Context

FallStack is needed for a few weeks a year. The server has little memory, and the full stack would use it for about eleven months with no users.

## Decision

We will stop the live containers outside the season. A static idle page, served by nginx with a few MB of memory, runs all year in production at the lowest Traefik router priority (`priority=1`, set by a custom label on that service only). The live web app keeps the default, higher priority. The idle page answers every path, returns a 503 JSON with `Retry-After` for `/api/*`, and serves its own `/sw.js`, which removes the old PWA worker and clears its caches.

## Consequences

Stopping the live stack sends traffic to the idle page, and starting it takes traffic back. There is no switch to coordinate, and a broken live deploy falls back on its own. Staging and dev run without the idle page.

The cost is one always-on container. The web app cannot be balanced with a file-defined Traefik route, because such a route does not disappear when the containers stop. We rejected running the full stack all year and swapping two resources by hand.
