# Admin architecture (`apps/admin`)

Decisions: [ADR006](../../../docs/architecture/decisions/ADR006-build-admin-as-vite-react-spa.md), [ADR019](../../../docs/architecture/decisions/ADR019-mark-administration-with-api-admin-prefix.md).

The admin app is the administration area. Admins use all of it. NEI members use the parts that show action QR codes and attendance. It manages students, companies, employees, actions, content, attendance, storage and reports, to read the audit log, to run the giveaway and to start a new edition or run the wrap-up. System context, sessions and CSRF are in [docs/architecture](../../../docs/architecture/README.md) (chapters 5 and 8.1). This page covers only what is inside the admin app.

It is a single-page app built to static files and served by nginx under `/admin`. It is a pure API client: every read and write goes through a client generated from `openapi.json`. It holds no secrets and no data credentials. Off-season the admin app is stopped. The `/api/admin/*` endpoints stay protected by role checks whether or not it runs.

## Stack

| Concern  | Choice                                                                                                    |
| -------- | --------------------------------------------------------------------------------------------------------- |
| Build    | Vite and TypeScript, served under `/admin/`                                                               |
| Routing  | TanStack Router, file-based                                                                               |
| Data     | TanStack Query on an `openapi-fetch` client, with types from `openapi-typescript`                         |
| Tables   | TanStack Table                                                                                            |
| Forms    | React Hook Form with Zod, checked against the generated request types                                     |
| UI       | HeroUI and Tailwind, with shared parts from `packages/ui`                                                 |
| Ordering | dnd-kit, in one shared `OrderBoard` component                                                             |
| Charts   | Recharts, with a colour-blind-safe palette and an accessible table next to each chart                     |
| Language | Portuguese only. Every string, including problem messages, is in `messages/pt.ts` and read through `t()`. |
| Serving  | nginx on Alpine. Fallback to `index.html`. Hashed assets cached, `index.html` not.                        |

## Layout

```text
src/
├── main.tsx
├── app/             providers and the page layout
├── routes/          file-based routes: the URL is the path, and the route file is the page
├── features/        one folder per feature, for example students, companies, actions, giveaway
├── components/      shared UI: DataTable, ConfirmDialog, OrderBoard, FormField
├── hooks/           shared hooks
├── lib/             the API client, error handling and the query client
└── utils/           pure helpers
```

```text
features/students/
├── components/      StudentsTable.tsx, StudentForm.tsx
├── hooks/           useStudents.ts, useStudentMutations.ts
├── student-form.schema.ts
└── index.ts         what the feature exports
```

## Conventions

- **Route files are the pages.** A route file reads the URL parameters, prefetches data and composes feature components. It stays under about 50 lines.
- **Query hooks are the data layer.** Only feature `hooks/` and `features/auth` call the API client. Components never fetch.
- **`lib/` holds plumbing only:** the API client, error handling and the query client.
- **No contexts folder.** Server state lives in TanStack Query, and the session is a query.
- **Lists** use server-side paging, sorting and filtering, with the state in the URL. Ordering boards load every item.
- **Errors.** Every problem type has a message. A missing one fails the typecheck.
- **Deletes** ask for confirmation. Deleting a company also needs its name typed.
- **Names.** Components are `PascalCase.tsx` and hooks are `useX.ts`. Everything else is kebab-case with a role suffix.
- **Tests.** Vitest, Testing Library, MSW handlers typed from the generated schema, and one Playwright smoke test.

## Dependency rules

Lint checks these.

1. `routes/` imports features only through their `index.ts`, plus `features/auth` for guards.
2. Features never import each other's internals.
3. `components/`, `hooks/`, `lib/` and `utils/` never import from `features/`.
4. Only feature `hooks/` and `features/auth` import the API client.

## Login

1. The authenticated route fetches `GET /api/auth/session` before it loads. With no session, it redirects to `/api/auth/login?returnTo=/admin/…`.
2. Each route declares the roles it allows. Most need `admin`. The action QR codes and the attendance views also allow `nei-member`. Anyone else goes to `/forbidden`.
3. A 401 during use sends the user to login. A 403 shows the forbidden page.
4. The app never handles tokens. It sends no CSRF token, because the API's origin check covers it.

Session lifetimes follow the role: an admin session ends after 2 hours unused and 12 hours at most, and an NEI member session after 24 hours. See [08](../../../docs/architecture/08-concepts.md#81-sessions-and-security).
