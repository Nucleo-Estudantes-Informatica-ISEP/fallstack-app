# ADR021: Use CSP nonces on dynamic pages and none on public pages

Status: Accepted
Date: 2026-12-04

## Context

The web app needs a Content Security Policy against injected scripts. A nonce changes on every request, so it forces every page to render per request, which stops public pages being static and cached. The monolith measured this: nonce rendering took 53% of a homepage request (website issue #492). A policy based on script hashes, through Next.js's experimental SRI, would keep pages static, but it is hard to maintain and it was never proven for the inline scripts the App Router writes.

The monolith already runs the alternative. Its public documents carry no policy, and its account pages get a nonce policy from a separate root layout (website ADR 0008 and ADR 0038).

## Decision

We will give each app its own policy. The API uses `default-src 'none'`. The admin app and the idle page use `script-src 'self'`, set in nginx. In the web app, the groups that depend on the user (login, signup, account and the staff scanner) get a nonce-based policy from the middleware. The `(public)` group has no policy, so its pages stay static. Moving between the two kinds of group is a full page load, so the destination's policy applies. Common headers (HSTS, `nosniff`, Referrer-Policy and the camera permission for the scanner) come from one Traefik middleware. Each policy runs in report-only mode on staging before it is enforced.

## Consequences

Public pages stay static, cached and cheap on event day, and nothing depends on an experimental Next.js feature.

The cost is that public pages have no script allowlist. A script injected into one could act as the logged-in user, because it passes the origin check. We reduce this by keeping the content of those pages to what admins write, rendered escaped, and by having no user-written content on them. The walking skeleton must check that each group gets its own policy.

We rejected hash-based policies through SRI, nonces on every page, and `'unsafe-inline'`.
