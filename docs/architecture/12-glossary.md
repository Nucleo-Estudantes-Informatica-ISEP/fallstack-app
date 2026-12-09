# 12. Glossary

The UI is Portuguese and the code is English.

| Term                      | Meaning                                                                                                                                                              |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Edition                   | One yearly event. Only one exists at a time. Tagged `<year>-edition`.                                                                                                |
| Phase                     | Where the season is: off-season, countdown, pre-event, event, post-event or maintenance. Set by `season.json`.                                                       |
| Action                    | A task a student completes by scanning a QR code at a talk or booth, for points.                                                                                     |
| Pass                      | A student's identity at the event: a personal QR code, a permanent code and an optional Google Wallet card.                                                          |
| Permanent code            | A student's typed or Wallet code. Six characters A-Z0-9. Older four-character codes stay valid.                                                                      |
| Wallet card               | The record of a student's Google Wallet card, which shows the permanent code. Optional.                                                                              |
| Contact email             | The ISEP email a student gives at signup. It is separate from the AuthNEI identity.                                                                                  |
| Student number            | A student's ISEP number, seven digits. Optional.                                                                                                                     |
| QR token                  | A signed, short-lived code in a QR code. Personal tokens are single use. Action tokens rotate every 15 seconds.                                                      |
| Access grant              | A company's permission to view one student's profile, kept in Redis for 15 minutes after a scan.                                                                     |
| Saved student             | A company's saved record of a student. One per student and company. Cleared at the wrap-up.                                                                          |
| `nei-member`              | An NEI role: staff who use scanners at talks and check-in.                                                                                                           |
| Attendance period         | Half of an event day for check-in: morning (09:00 to 14:00) or afternoon (14:00 to 18:00), Europe/Lisbon. Independent of the schedule.                               |
| Check-in                  | A student's attendance record for one event day and period.                                                                                                          |
| Schedule                  | The timetable of the edition's days. It is made of schedule entries.                                                                                                 |
| Schedule entry            | One item of the timetable: the day, the start and end time, and the activity.                                                                                        |
| FAQ entry                 | A question and its answer on the public pages, in a set order.                                                                                                       |
| Sponsor                   | A supporter of the edition that is not a participating company. It has a logo and a link.                                                                            |
| Rank                      | The sponsorship tier at which a company takes part, such as Diamond or Gold. It decides how the company is shown.                                                    |
| Interest                  | A topic that students and companies choose for their profiles.                                                                                                       |
| Course                    | A degree programme at ISEP. A student studies one course.                                                                                                            |
| Action trigger            | What completes an action: a QR scan, or a system event such as a CV upload.                                                                                          |
| Hidden name               | An optional text a student sees instead of an action's name until they complete it.                                                                                  |
| Action completion         | The record that a student completed an action. A student's points are the sum of their completions.                                                                  |
| Giveaway                  | The prize draw of the edition. Each draw picks one winner, with a chance proportional to the student's points. The result is not recorded.                           |
| CV                        | The document a student uploads for companies. A company opens it through a saved student or an access grant.                                                         |
| Legal document            | The privacy policy or the terms of use. Each has versions, and a published version never changes.                                                                    |
| Acceptance                | A student's acceptance or withdrawal of one version of a legal document, with the time. Acceptance of the privacy policy is _consent_.                               |
| Wrap-up                   | The end-of-edition procedure: CV ZIP files emailed to companies, check-ins deleted, CVs and saves wiped.                                                             |
| Idle page                 | The static page shown when the live stack is stopped.                                                                                                                |
| AuthNEI                   | NEI's Zitadel identity provider (OIDC).                                                                                                                              |
| Monolith                  | The current Next.js application, `fallstack-website`.                                                                                                                |
| Cutover                   | The one off-season switch from the monolith to the new stack.                                                                                                        |
| Walking skeleton          | The first end-to-end slice of the new stack: API scaffold, `auth` and one module, deployed behind Traefik.                                                           |
| Ops controller            | The container that starts and stops the stack by date through the Coolify API.                                                                                       |
| Migrator                  | The API image target that runs database migrations before the API is healthy.                                                                                        |
| Expand, migrate, contract | The order for changing a column that must change while the live stack runs: add the new one, move the data and the readers, then remove the old one.                 |
| Revalidation              | Telling the web app that a cached public page is stale, by tag.                                                                                                      |
| Origin check              | The API guard that rejects state-changing requests whose `Origin` is not the public URL.                                                                             |
| Clean architecture        | Code in layers with the business rules at the centre. Every dependency points inward, so the framework, the database and HTTP can change without touching the rules. |
| ADR                       | Architecture decision record, kept in [decisions](decisions).                                                                                                        |
