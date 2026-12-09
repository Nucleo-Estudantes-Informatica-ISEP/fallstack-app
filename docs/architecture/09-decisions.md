# 9. Decisions

A decision that settles a meaningful architecture or product choice is one ADR file in [decisions](decisions), named `ADRXXX-summary-kebab-case.md`. Add it in the same pull request as the change, with the `new-decision-record` skill. Never edit the substance of an accepted record. To change a decision, write a new record that supersedes the old one.

A record is for a decision with rejected alternatives, a high cost of reversal, or a "why is it like this?" a newcomer will ask. Design details with no real alternative belong in the chapters and the app pages, not in an ADR.

## 9.1 Index

| Record                                                                  | Decision                                                 | Status                       |
| ----------------------------------------------------------------------- | -------------------------------------------------------- | ---------------------------- |
| [ADR001](decisions/ADR001-split-monolith-into-web-admin-api.md)         | Split the monolith into web, admin and API               | Accepted                     |
| [ADR002](decisions/ADR002-use-one-monorepo-with-pnpm-turborepo.md)      | Use one monorepo with pnpm and Turborepo                 | Accepted                     |
| [ADR003](decisions/ADR003-keep-shared-packages-private.md)              | Keep shared packages private to the workspace            | Accepted                     |
| [ADR004](decisions/ADR004-use-nestjs-on-fastify-for-api.md)             | Use NestJS on Fastify for the API                        | Accepted                     |
| [ADR005](decisions/ADR005-use-clean-architecture-feature-first.md)      | Use clean architecture, feature first                    | Superseded in part by ADR043 |
| [ADR006](decisions/ADR006-build-admin-as-vite-react-spa.md)             | Build the admin as a Vite React single-page app          | Accepted                     |
| [ADR007](decisions/ADR007-keep-nextjs-at-the-edges.md)                  | Keep Next.js at the edges of the web app                 | Accepted                     |
| [ADR008](decisions/ADR008-generate-and-share-api-contract.md)           | Generate and share the API contract                      | Accepted                     |
| [ADR009](decisions/ADR009-serve-all-apps-from-one-origin.md)            | Serve all apps from one origin                           | Accepted                     |
| [ADR010](decisions/ADR010-make-api-the-only-login-client.md)            | Make the API the only login client                       | Accepted                     |
| [ADR011](decisions/ADR011-use-lax-session-cookie-with-origin-check.md)  | Use a Lax session cookie with an origin check            | Accepted                     |
| [ADR012](decisions/ADR012-set-session-lifetimes-and-check-active.md)    | Set session lifetimes and check the account is active    | Accepted                     |
| [ADR013](decisions/ADR013-take-roles-only-from-authnei.md)              | Take roles only from AuthNEI                             | Accepted                     |
| [ADR014](decisions/ADR014-grant-company-access-to-student-profiles.md)  | Grant companies time-limited access to student profiles  | Accepted                     |
| [ADR015](decisions/ADR015-protect-qr-codes-against-replay.md)           | Protect QR codes against replay                          | Accepted                     |
| [ADR016](decisions/ADR016-use-six-character-student-codes.md)           | Use six-character student codes                          | Accepted                     |
| [ADR017](decisions/ADR017-keep-an-audit-log.md)                         | Keep an audit log of admin changes and CV access         | Accepted                     |
| [ADR018](decisions/ADR018-use-no-api-version-and-add-only-changes.md)   | Use no API version and add-only changes in season        | Accepted                     |
| [ADR019](decisions/ADR019-mark-administration-with-api-admin-prefix.md) | Mark the administration area with an /api/admin prefix   | Accepted                     |
| [ADR020](decisions/ADR020-return-errors-as-problem-responses.md)        | Return errors as RFC 9457 problem responses              | Accepted                     |
| [ADR021](decisions/ADR021-use-csp-nonces-on-dynamic-pages.md)           | Use CSP nonces on dynamic pages and none on public pages | Accepted                     |
| [ADR022](decisions/ADR022-route-to-idle-page-by-priority.md)            | Route to the idle page by router priority                | Accepted                     |
| [ADR023](decisions/ADR023-drive-seasons-with-ops-controller.md)         | Drive the seasons with an ops controller                 | Accepted                     |
| [ADR024](decisions/ADR024-build-images-in-github-actions.md)            | Build images in GitHub Actions and deploy by pulling     | Accepted                     |
| [ADR025](decisions/ADR025-use-redis-for-shared-state.md)                | Use Redis for shared state                               | Accepted                     |
| [ADR026](decisions/ADR026-cache-public-pages-by-tag.md)                 | Cache public pages by tag                                | Accepted                     |
| [ADR027](decisions/ADR027-back-up-data-outside-the-server.md)           | Back up data outside the server                          | Accepted                     |
| [ADR028](decisions/ADR028-switch-once-with-monolith-fallback.md)        | Switch once, with the monolith as fallback               | Accepted                     |
| [ADR029](decisions/ADR029-keep-one-edition-at-a-time.md)                | Keep one edition at a time                               | Accepted                     |
| [ADR030](decisions/ADR030-email-cvs-to-companies-then-wipe.md)          | Email CVs to companies, then wipe                        | Accepted                     |
| [ADR031](decisions/ADR031-version-the-privacy-policy-and-consent.md)    | Version the privacy policy and consent                   | Accepted                     |
| [ADR032](decisions/ADR032-log-entity-ids-only.md)                       | Log entity IDs only                                      | Accepted                     |
| [ADR033](decisions/ADR033-record-attendance-by-day-and-period.md)       | Record attendance by day and period                      | Accepted                     |
| [ADR034](decisions/ADR034-keep-and-sanitise-svg-logos.md)               | Keep and sanitise SVG logos                              | Accepted                     |
| [ADR035](decisions/ADR035-use-prisma-migrate-for-schema-changes.md)     | Use Prisma Migrate for schema changes                    | Accepted                     |
| [ADR036](decisions/ADR036-expire-and-revoke-wallet-passes.md)           | Expire and revoke Wallet passes                          | Accepted                     |
| [ADR037](decisions/ADR037-queue-file-deletions-durably.md)              | Queue file deletions durably                             | Accepted                     |
| [ADR038](decisions/ADR038-upload-company-mp4-videos.md)                 | Upload company MP4 videos                                | Accepted                     |
| [ADR039](decisions/ADR039-collect-private-capacity-metrics.md)          | Collect private capacity metrics                         | Accepted                     |
| [ADR040](decisions/ADR040-separate-liveness-and-readiness.md)           | Separate liveness from readiness                         | Accepted                     |
| [ADR042](decisions/ADR042-split-users-from-auth.md)                     | Split users from auth                                    | Accepted                     |
| [ADR043](decisions/ADR043-give-every-aggregate-a-domain-layer.md)       | Give every module with an aggregate a domain layer       | Accepted                     |

## 9.2 From the monolith

The monolith, `fallstack-website`, keeps its own records in `docs/decisions`. Where a decision still holds here, the new record names its origin in the Context. The monolith's records about the web UI and the product (for example the signup and sign-out screens) stay in that repository. Records about its own structure, such as the HTTP boundaries, the service and repository split, the connection pools and the operational modes, are replaced by the decisions above.

## 9.3 Still without a record

Decisions not yet recorded, because a question is open (see [11](11-risks-and-debt.md)): the open-source license and the terms for the NEI, DEI, ISEP and sponsor names and marks, the language in the path of public pages, whether to cache public HTML at Cloudflare, the deployment of web copies, and the definition of "proven" for the switch.

**Where the working SAD and the repository disagree** (the repository wins until a record says otherwise): the working SAD proposes `main` only, and the repository uses `dev` and `main`. It names ESLint and Prettier, and the repository uses Biome and scoped ESLint. It publishes the shared packages to npm, and the repository keeps them private ([ADR003](decisions/ADR003-keep-shared-packages-private.md)).
