# 6. Runtime view

The main flows that cross components. They describe the design, not the current code, because the application code is not written yet. Endpoint paths come from the working SAD's inventory, and may change. Participants: [03](03-context-and-scope.md).

| #    | Scenario                              | Diagram |
| ---- | ------------------------------------- | ------- |
| 6.1  | Login and logout                      | yes     |
| 6.2  | Student signup                        | no      |
| 6.3  | A company saves a student             | yes     |
| 6.4  | Action completion by QR               | no      |
| 6.5  | CV upload and download                | no      |
| 6.6  | Event check-in                        | no      |
| 6.7  | An admin edit reaches the public page | yes     |
| 6.8  | End-of-edition wrap-up                | yes     |
| 6.9  | A season changes                      | no      |
| 6.10 | Starting a new edition                | no      |

## 6.1 Login and logout

The API is the only login client. The browser never sees a token. Cookie and session rules: [08](08-concepts.md#81-sessions-and-security).

```mermaid
sequenceDiagram
  actor U as User
  participant B as Browser
  participant A as API
  participant Z as AuthNEI
  U->>B: Click login
  B->>A: GET /api/auth/login?returnTo=
  A-->>B: Login-state cookie, redirect to AuthNEI
  B->>Z: Sign in
  Z-->>B: Redirect to /api/auth/callback
  B->>A: GET /api/auth/callback
  A->>Z: Exchange the code for tokens
  A-->>B: Session cookie, redirect to returnTo
  B->>A: GET /api/auth/session
  A-->>B: Roles, student and employee profile
```

Logout is `POST /api/auth/logout`. It clears the session and ends the AuthNEI session. A 401 during use sends the user to login again.

## 6.2 Student signup

A logged-in user without a profile submits the signup form: student number, course, year and consent to the current privacy policy. The student number comes from the email when it ends in `@isep.ipp.pt`, and is entered and validated otherwise. `POST /api/students` stores the profile, with the policy version and the time. After login, a student who has not accepted the current version is asked again, and only the processing that needs consent (such as CV sharing) waits until they accept. After a new edition starts, a student also confirms their year at the next login.

A company employee signs up with the company's invite code. `POST /api/employees` links the new user to the company. The code is collected before login.

## 6.3 A company saves a student

Decisions: [ADR014](decisions/ADR014-grant-company-access-to-student-profiles.md), [ADR015](decisions/ADR015-protect-qr-codes-against-replay.md), [ADR016](decisions/ADR016-use-six-character-student-codes.md).

```mermaid
sequenceDiagram
  actor E as Employee
  participant B as Browser
  participant A as API
  participant R as Redis
  E->>B: Scan the student's QR code
  B->>A: POST /api/students/access-grants
  A->>R: Is the QR token ID already used?
  R-->>A: No (mark it used until it expires)
  A->>R: Store a grant for the company, 15 minutes
  A-->>B: Grant issued
  B->>A: GET /api/students/{code}
  A-->>B: The profile (anyone without access gets 404)
  E->>B: Save the student
  B->>A: PUT /api/companies/me/saved-students/{code}
  A-->>B: Saved, booth action completed
```

- A personal QR token is single use. Its ID is kept in Redis until it expires.
- A permanent typed or Wallet code cannot be single use. It relies on authenticated scanners, a limit of 5 invalid codes per minute per employee, and the audit log.
- A grant lives only in Redis, is scoped to the company, expires after 15 minutes and is written to the audit log. Saving a student keeps access after that. A company saves a student once.
- If Redis is down, single-use checks and grants fail closed with a 503 and raise an alert.

## 6.4 Action completion by QR

An admin or NEI member shows an action's QR code on a screen. The code is signed, rotates every 15 seconds and is valid for about 30. A student scans it, and the web app sends the signed token in the body of `POST /api/actions/completions`. The API accepts it only if the action is live, the token is valid and the student has not completed the action before. Only `admin` and `nei-member` sessions can fetch the current code, so it cannot be used from afar.

## 6.5 CV upload and download

1. A student uploads a PDF of up to 10 MiB with `PUT /api/students/me/cv`, at most 5 times a minute. The API streams it to MinIO without holding the whole file in memory.
2. A company with a save or an active grant opens it with `GET /api/students/{code}/cv`. The API applies the same access rule as in 6.3, streams the file and writes an audit entry.
3. The student can list which companies opened the CV (company names, not employees).

## 6.6 Event check-in

Decisions: [ADR033](decisions/ADR033-record-attendance-by-day-and-period.md).

Attendance does not depend on the schedule. Each event day has a morning period (09:00 to 14:00) and an afternoon period (14:00 to 18:00), Europe/Lisbon. Scans outside a period are rejected. An NEI member opens the scanner, which selects the current or next period, and scans a pass QR, a permanent code or a typed code. `POST /api/attendance/check-ins` allows one check-in per student, day and period, and only for NEI members and admins. A repeated scan answers as a duplicate and stores nothing.

After the event an admin exports Excel or CSV for DEI-ISEP, with the period on each row. Check-ins are deleted after the export is delivered. Where the event days come from is `TBD` (see [11](11-risks-and-debt.md)).

## 6.7 An admin edit reaches the public page

```mermaid
sequenceDiagram
  actor Ad as Admin
  participant S as Admin app
  participant A as API
  participant W as Web app
  Ad->>S: Save a FAQ, schedule or company change
  S->>A: PATCH /api/admin/...
  A->>A: Commit, publish a domain event
  A->>W: POST /api/revalidate (tag, internal network)
  W->>W: Invalidate the tag
  Note over W: The page is regenerated on the next request
```

Public pages are generated on the first request, kept, and regenerated on demand. A one-hour limit is the safety net. Cloudflare does not cache HTML by default. If that changes, revalidation must also purge those URLs. Whether to cache a few public pages at Cloudflare later is open (see [11](11-risks-and-debt.md)). Caching rules: [web](../../apps/web/docs/architecture.md#rendering-and-caching).

## 6.8 End-of-edition wrap-up

Decisions: [ADR030](decisions/ADR030-email-cvs-to-companies-then-wipe.md).

Nothing personal may expire while the API is stopped, and the date alone must not switch off a stack that still has CVs to hand over. So leaving the post-event phase is gated on the wrap-up.

```mermaid
sequenceDiagram
  actor Ad as Admin
  participant A as API
  participant M as SMTP mail server
  participant D as MinIO and PostgreSQL
  participant O as ops
  participant C as Coolify
  Ad->>A: POST /api/admin/editions/wrap-up
  loop each company
    A->>D: Read the CVs the company saved
    A->>M: One email per employee with a ZIP (split if too large)
  end
  A->>A: Delete check-ins after the department export is delivered
  A->>D: Wipe CV files and saved-student records
  Note over A,D: Avatars and audit entries are kept
  loop daily
    O->>A: GET /api/ops/wrap-up-status
    alt wrap-up done
      O->>C: Stop web, admin, API and Redis
    else not done
      O->>O: Alert the team channel, keep the stack up
    end
  end
```

The privacy policy must say that companies receive a copy of the CVs and are responsible for it from then on. The version that adds this needs re-consent. This flow starts with the 2027 edition. The 2026 edition wraps up on the monolith, by hand.

Failure behaviour is not defined yet (`TBD`, see [11](11-risks-and-debt.md)): a failed email, a partial send, retry and resend, and what an admin sees while it runs.

## 6.9 A season changes

The ops controller runs daily. It reads `season.json`, works out the phase and starts or stops the seasonal containers. Out of season, the idle page answers every request. For maintenance, the operator sets `MAINTENANCE_UNTIL` on the ops container and runs the task once. The stack stays up until that date, for example to answer a data request in the off-season. Details: [07](07-deployment-view.md#72-seasons) and [ops](../../apps/ops/docs/architecture.md).

## 6.10 Starting a new edition

Decisions: [ADR029](decisions/ADR029-keep-one-edition-at-a-time.md).

An admin starts a new edition with `POST /api/admin/editions/start`, which is written to the audit log. It clears the action completions and the saved students, sets every action to not live, and deactivates the companies so they can be activated again with a new rank. Students, employees, companies, ranks and content stay. Points reset. Students confirm their year at the next login.
