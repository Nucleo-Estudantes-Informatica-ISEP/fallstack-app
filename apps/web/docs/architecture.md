# Web architecture (`apps/web`)

Decisions: [ADR007](../../../docs/architecture/decisions/ADR007-keep-nextjs-at-the-edges.md), [ADR021](../../../docs/architecture/decisions/ADR021-use-csp-nonces-on-dynamic-pages.md), [ADR026](../../../docs/architecture/decisions/ADR026-cache-public-pages-by-tag.md), [ADR034](../../../docs/architecture/decisions/ADR034-keep-and-sanitise-svg-logos.md).

The web app is what students, companies and guests use. System context, sessions and caching rules shared with the API are in [docs/architecture](../../../docs/architecture/README.md) (chapters 5, 6.7 and 8). This page covers only what is inside the web app.

It has 11 pages: home (the event page), about, terms, privacy policy, company profile, login, student signup, employee signup, the dashboard, the student profile and the staff scanner. It also holds the QR flows and the PWA shell. Everything server-side lives in the API, so the web app holds no data credentials. Routes are renamed from the monolith: `/company/[name]` becomes `/companies/[slug]` and `/student/[...data]` becomes `/students/[code]`, and the old paths redirect with 308 for at least one edition. `/login` is kept and goes to `/api/auth/login?returnTo=…`. The monolith's password-reset pages and its old confirmation links redirect to `/login`, which links to AuthNEI's reset.

## Stack

Next.js 16 with the App Router, React 19, TypeScript, Tailwind CSS and HeroUI. Next.js is kept at the edges: it owns routing, rendering and the build. Features, components and data access are plain React and TypeScript, so a framework change would rewrite only `app/` and the adapters in `lib/`.

## Layout

```text
src/
├── app/            Next only: routes, layouts, metadata
│   ├── (public)/   home, about, terms, companies/[slug], privacy-policy
│   ├── (auth)/     login, signup, signup/employee
│   ├── (account)/  session check, dashboard, students/[code]
│   ├── (staff)/    the attendance scanner, for NEI members and admins
│   └── api/        only revalidate and health
├── features/       one folder per feature, for example auth, companies, students, qr
├── components/     shared UI: modal, input, buttons
├── hooks/          shared hooks
├── lib/            wrappers and adapters for libraries and for Next
│   ├── api/        API clients, for the browser and for the server
│   ├── navigation/, image/, i18n/
│   └── config.ts   the validated configuration
├── edition/        branding and company tier lists of the current edition
└── utils/, styles/
```

```text
features/companies/
├── components/     CompanyProfile.tsx
├── hooks/          useSaveStudent.ts (browser mutations)
├── queries.ts      getCompany(api, slug): plain functions, no Next, no React
├── metadata.ts     builds the page metadata
└── index.ts        what the feature exports
```

## Keeping Next at the edges

| Next feature                            | We use instead                                         | Where                    |
| --------------------------------------- | ------------------------------------------------------ | ------------------------ |
| Links, router, params, redirects        | `Link`, `useNavigation()`, `useRouteParams()` wrappers | `lib/navigation/`        |
| `next/image`                            | An `AppImage` component                                | `lib/image/`             |
| Cookies and fetch caching on the server | The server API client                                  | `lib/api/server.ts`      |
| Server Components that fetch            | Only route files fetch. Features receive props.        | `app/`                   |
| `generateMetadata`                      | Plain builder functions                                | `features/*/metadata.ts` |
| Server Actions                          | Not used. The browser calls the API directly.          | rule                     |
| Route handlers                          | Only `revalidate` and `health`                         | `app/api/`               |
| Middleware (`proxy` in Next.js 16)      | Only creates the `X-Request-Id`                        | `src/`                   |
| Environment variables                   | One validated configuration                            | `lib/config.ts`          |

## Data fetching

```mermaid
flowchart LR
  route["Route file<br/>(server)"] -->|"server client"| q["Feature query<br/>getCompany(api, slug)"]
  hook["Browser hook"] -->|"browser client"| q
  q --> api["API"]
```

A feature query takes the API client as an argument. The server client uses the internal URL, forwards the session cookie and tags the cache. The browser client uses the relative `/api` URL. Data access is written once and stays free of framework code.

## Rendering and caching

- Only route files are async Server Components that fetch. Mark interactive leaves `"use client"`, not whole pages.
- Mutations go from the browser to the API through TanStack Query. A hook refreshes the page when server-rendered data must update.
- The `(account)` layout checks the session on the server and redirects to login. In the browser, a `useSession` query reads `GET /api/auth/session`.
- The PWA caches static assets and public pages only. It never caches `/api/*`.
- **Pages are generated on the first request, not at build time**, because builds in GitHub Actions cannot reach the API or database. A page is kept, and regenerated when the API calls `/api/revalidate`. A one-hour limit is the safety net.
- **Every cache layer must be invalidated.** Cloudflare caches only hashed assets and images by default. If HTML is ever cached there, revalidation must also purge those URLs.
- **Each web copy has its own cache** on its disk. With two or more copies, use a shared cache handler (Redis) or make revalidation reach every copy.
- **No personal content in server-rendered public pages.** The login or avatar part of the top bar renders in the browser. Any request that carries a cookie uses `cache: 'no-store'`.
- **CSP.** The `(auth)`, `(account)` and `(staff)` groups get a nonce-based policy from the middleware, and are rendered per request. The `(public)` group has none, so its pages stay static. Moving between the two kinds of group is a full page load, so the destination's policy applies.
- **Images.** Avatars are converted to fixed-size WebP at upload. Logos may be sanitised SVG. Next.js's image optimiser is not used for uploaded media, and logos render as plain `img` elements.

## Dependency rules

Lint checks these.

1. `next/*` may be imported only in `app/` and `lib/`.
2. `features/` never imports `app/`, and features never import each other's internals.
3. `components/`, `hooks/` and `utils/` never import `features/`.
4. Only `lib/api/*` builds API clients. Features receive a client.
5. No Server Actions. No route handlers except `revalidate` and `health`.
6. Route files stay under about 50 lines: fetch, decide (not found, redirect) and compose.

Names: components are `PascalCase.tsx` and hooks are `useX.ts`. Everything else is kebab-case with a role suffix. Tests: Vitest, Testing Library and MSW, and one Playwright smoke test.
