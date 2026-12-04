# Idle page architecture (`apps/idle`)

Decisions: [ADR022](../../../docs/architecture/decisions/ADR022-route-to-idle-page-by-priority.md).

Why this exists and how traffic reaches it: [docs/architecture](../../../docs/architecture/07-deployment-view.md#71-infrastructure).

Out of season, the web, admin, API and Redis containers are stopped. A static page answers every request with a few MB of RAM. It runs in production only. Staging and dev run the stack without it. NEI's shared PostgreSQL and MinIO stay up, because other NEI apps use them.

## Modes

The page reads the event date from `season.json` at build time. A future date shows a countdown. No date shows "Até para o ano" with links to NEI's site and social networks. To change the mode, edit `season.json` and redeploy. No code changes.

## Rules

- **Plain HTML, CSS and JavaScript, no runtime dependencies.** The date is also written as text, so the page works without JavaScript. It calls neither the API nor MinIO. Branding assets are copied into its folder.
- **It catches every path.** nginx falls back to `index.html`, so old links, shared profiles and printed QR codes land here. `/api/*` returns a `503` JSON response with `Retry-After`.
- **It resets the service worker.** It serves its own `/sw.js`, which removes the old PWA worker and clears its caches. Without it, installed PWAs keep showing a stale app that calls a dead API.
- **Strict CSP.** `script-src 'self'` in nginx.

## Routing

The idle container runs all year at router priority 1, set with a custom label on this service only (`traefik.http.routers.<name>.priority=1`). The live web app keeps Traefik's default priority, which is higher. Traefik routes only to running containers, so stopping the live stack sends traffic here, and starting it takes traffic back.

## Build

Its own small Dockerfile (nginx on Alpine), deployed as a separate Coolify resource.
