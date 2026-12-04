# 1. Introduction and goals

## 1.1 What FallStack is

FallStack is an annual event run by NEI-ISEP. It connects ISEP students with companies, internships and career opportunities through talks, stands and networking activities. Each year is an edition.

This repository is an upgrade and restructure of [fallstack-website](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-website), the one Next.js application ("the monolith") that has run the event so far. The monolith has caused problems:

- Contributors change every edition, and the structure is easy to break without noticing.
- Personal data, such as CVs, is handled in the same code as public pages.
- The shared server has little memory, and builds on it have run out of it.
- Event-day load falls on one process.

The restructure splits the monolith into three apps with clear boundaries: a client **web** app, an **admin** app and a common **API**. The monolith ran the November 2026 edition. The new stack replaces it in one off-season switch.

### Use cases

| Actor            | Goal                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------- |
| Guest            | Read the public pages: home, schedule, companies, sponsors, FAQ                               |
| Student          | Sign up with consent, keep a profile and a CV, see who opened the CV                          |
| Student          | Show a personal QR code, add a pass to Google Wallet, scan action QR codes for points         |
| Company employee | Join a company, scan a student's QR code, save the student, open the profile and CV           |
| NEI member       | Show action QR codes, scan QR codes at talks and check students in each morning and afternoon |
| Admin            | Manage content, companies and actions, run reports and the giveaway                           |
| Admin            | Export attendance, start a new edition, run the end-of-edition wrap-up                        |
| The system       | Start and stop the containers by season                                                       |

## 1.2 Quality goals

In priority order. Measurable versions are in [10](10-quality-requirements.md).

1. **Maintainability across yearly turnover.** Structure is enforced by the framework and by lint, not by memory or review alone.
2. **Security and privacy.** CVs and other personal data stay private, and every request is authorised.
3. **Event-day performance.** The API scales out behind the load balancer, and public content is cached.
4. **Low cost and simple operation.** Everything runs on one shared server and uses as few resources as possible. Services are easy to switch on and off, by season or by hand.

## 1.3 Stakeholders

| Stakeholder      | Need                                                                                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Students         | Fast pages on event day, CV privacy, no repeated logins                                                                                                   |
| Companies        | Quick scanning, and their students' CVs delivered at the end of the edition                                                                               |
| NEI members      | Reliable QR codes and check-in                                                                                                                            |
| Admins           | Safe edits, an audit trail, a "start new edition" operation                                                                                               |
| NEI-ISEP         | Copyright holder and owner of AuthNEI. A design that survives turnover, at low cost, with one login client (the API) and agreed availability on event day |
| DEI-ISEP         | The attendance export, used for students' absences from classes                                                                                           |
| Development team | Conventions that tools check, and a short start for new contributors                                                                                      |
| Architects       | Control of the rules, the documentation and the pipeline through code review                                                                              |

## 1.4 Scope

**In scope.** The new platform: the API, the web app, the admin app, the idle page and the ops controller. It carries over the features of the past and current editions, except the few removed on purpose, such as the password-reset pages. It adds an audit log, the end-of-edition wrap-up and an operation to start a new edition.

**Out of scope.**

- Rewriting the web app away from Next.js.
- Splitting the API into microservices.

## 1.5 Starting point and expected result

**Starting point.** The monolith is the live system. It serves every page and every endpoint from one application. The new repository holds the scaffold, the tooling and CI. The application code is not written yet.

**Expected result, by August 2027.**

- Three apps, web, admin and API, plus the idle page and the ops controller, in one repository. Each app deploys on its own.
- Every kept feature of the past and current editions runs on the new stack.
- Only the API holds data and secrets. Web and admin are clients of its generated contract.
- Conventions that lint and CI check, so a new contributor can add a feature without breaking the structure.
- One switch from the monolith in the off-season, rehearsed on staging, with a rollback.
- Everything still fits on the shared server. Out of season only the idle page and the ops controller run.

**The monolith until then.** It stays as the fallback until the new stack is proven (the criterion is open, see [11](11-risks-and-debt.md)). It is frozen from 19 Nov 2026. Only security fixes, post-event needs of the 2026 edition and operations work are allowed. Each needs an architect's approval and is mirrored in the new stack. It stays deployable for a rollback window after the switch, and is then archived.
