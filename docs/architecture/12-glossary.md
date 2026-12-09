# 12. Glossary

The UI is Portuguese and the code is English.

| Term                      | Meaning                                                                                                                                                              |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Edition                   | One yearly event. Only one exists at a time. Tagged `<year>-edition`.                                                                                                |
| Phase                     | Where the season is: off-season, countdown, pre-event, event, post-event or maintenance. Set by `season.json`.                                                       |
| Action                    | A task a student completes by scanning a QR code at a talk or booth, for points.                                                                                     |
| Pass                      | A student's identity at the event: a personal QR code, a permanent code and an optional Google Wallet card.                                                          |
| Permanent code            | A student's typed or Wallet code. Six characters A-Z0-9. Older four-character codes stay valid.                                                                      |
| QR token                  | A signed, short-lived code in a QR code. Personal tokens are single use. Action tokens rotate every 15 seconds.                                                      |
| Access grant              | A company's permission to view one student's profile, kept in Redis for 15 minutes after a scan.                                                                     |
| Saved student             | A company's saved record of a student. One per student and company. Cleared at the wrap-up.                                                                          |
| `nei-member`              | An NEI role: staff who use scanners at talks and check-in.                                                                                                           |
| Attendance period         | Half of an event day for check-in: morning (09:00 to 14:00) or afternoon (14:00 to 18:00), Europe/Lisbon. Independent of the schedule.                               |
| Check-in                  | A student's attendance record for one event day and period.                                                                                                          |
| Wrap-up                   | The end-of-edition procedure: CV ZIP files emailed to companies, check-ins deleted, CVs and saves wiped.                                                             |
| Idle page                 | The static page shown when the live stack is stopped.                                                                                                                |
| AuthNEI                   | NEI's Zitadel identity provider (OIDC).                                                                                                                              |
| Monolith                  | The current Next.js application, `fallstack-website`.                                                                                                                |
| Cutover                   | The one off-season switch from the monolith to the new stack.                                                                                                        |
| Walking skeleton          | The first end-to-end slice of the new stack: API scaffold, `users`, `auth` and one module, deployed behind Traefik.                                                  |
| Ops controller            | The container that starts and stops the stack by date through the Coolify API.                                                                                       |
| Migrator                  | The API image target that runs database migrations before the API is healthy.                                                                                        |
| Expand, migrate, contract | The order for changing a column that must change while the live stack runs: add the new one, move the data and the readers, then remove the old one.                 |
| Revalidation              | Telling the web app that a cached public page is stale, by tag.                                                                                                      |
| Origin check              | The API guard that rejects state-changing requests whose `Origin` is not the public URL.                                                                             |
| Clean architecture        | Code in layers with the business rules at the centre. Every dependency points inward, so the framework, the database and HTTP can change without touching the rules. |
| ADR                       | Architecture decision record, kept in [decisions](decisions).                                                                                                        |
