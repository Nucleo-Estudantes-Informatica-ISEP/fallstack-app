# ADR026: Cache public pages by tag

Status: Accepted
Date: 2026-12-04

## Context

Public pages are read by far more people than any other page, and their content changes only when an admin edits it (website ADR 0012, 0013 and 0038). Builds in GitHub Actions cannot reach the API or the database.

## Decision

We will cache public content in the web app, using tags. Pages are generated on the first request, kept, and regenerated when the API calls the web app's `/api/revalidate` after a content change. A one-hour limit is the safety net. Server-rendered public pages hold no personal content, and the parts that depend on the session render in the browser. A request that carries a cookie is never cached. Hashed assets are cached for a year. Avatars and logos are processed at upload, and the Next.js image optimiser is not used. Redis caches only hot data, such as the rank board, for 30 to 60 seconds. Cloudflare caches no HTML for now.

## Consequences

There is one path to invalidate, and event-day load on public pages is cheap.

Each web copy has its own cache, so two or more copies need a shared cache handler or a revalidation that reaches every copy. The revalidation call must be authenticated. Both are open. Caching a few pages at Cloudflare is a later option. We rejected caching all reads in Redis, a time limit only, generating pages at build time, and caching HTML at the CDN without a purge.
