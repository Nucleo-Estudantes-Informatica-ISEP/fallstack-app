# Tactical model

The domain design of each module of the API: its aggregates, value objects, repositories and rules. It builds on the [conceptual model](../conceptual-model.md) and uses the terms of the [glossary](../../architecture/12-glossary.md). For how a module is organised in code, read the [API architecture page](../../../apps/api/docs/architecture.md).

## Index

| Page                                | Module           | Answers                                                                      |
| ----------------------------------- | ---------------- | ---------------------------------------------------------------------------- |
| [Actions](actions.md)               | `actions`        | What makes an action completable, and how each completion is recorded once   |
| [Attendance](attendance.md)         | `attendance`     | How a student checks in once per event day and period                        |
| [Passes](passes.md)                 | `passes`         | The permanent code, single-use QR tokens and the Wallet card                 |
| [Saved students](saved-students.md) | `saved-students` | How a company saves a student, and who may see a student's profile           |
| [Students](students.md)             | `students`       | The student's profile, consent, CV and yearly confirmation of the year       |
| [Courses](courses.md)               | `courses`        | The courses students study                                                   |
| [Users](users.md)                   | `users`          | The user record, its link to AuthNEI, the verified email and the active flag |
| [Companies](companies.md)           | `companies`      | Companies, their ranks, their pages and the employee invite code             |
| [Employees](employees.md)           | `companies`      | Employees and the company they act for                                       |
| [Sponsors](sponsors.md)             | `sponsors`       | The sponsors of the edition                                                  |
| [FAQ](faq.md)                       | `faq`            | The frequently asked questions and their order                               |
| [Schedule](schedule.md)             | `schedule`       | The timetable and its no-overlap rule                                        |
| [Interests](interests.md)           | `interests`      | The topics students and companies choose                                     |

Every module that holds an aggregate has a domain layer, even a small one. The modules `auth`, `media`, `audit`, `reporting` and `editions` hold no aggregate. They hold application code, infrastructure or queries only, and are described in the API architecture page.

## Aggregates per page

| Page                                | Aggregates | Aggregate roots                     |
| ----------------------------------- | ---------- | ----------------------------------- |
| [Actions](actions.md)               | 2          | `Action`, `ActionCompletion`        |
| [Attendance](attendance.md)         | 1          | `CheckIn`                           |
| [Passes](passes.md)                 | 1          | `Pass`                              |
| [Saved students](saved-students.md) | 1          | `SavedStudent`                      |
| [Students](students.md)             | 1          | `Student`                           |
| [Courses](courses.md)               | 1          | `Course`                            |
| [Users](users.md)                   | 1          | `User`                              |
| [Companies](companies.md)           | 3          | `Company`, `CompanyProfile`, `Rank` |
| [Employees](employees.md)           | 1          | `Employee`                          |
| [Sponsors](sponsors.md)             | 1          | `Sponsor`                           |
| [FAQ](faq.md)                       | 1          | `FaqEntry`                          |
| [Schedule](schedule.md)             | 1          | `Schedule`                          |
| [Interests](interests.md)           | 1          | `Interest`                          |

In total there are 16 aggregates in 12 modules. `companies` holds four: `Company`, `CompanyProfile`, `Rank` and `Employee`.

## Keeping it alive

- A pull request that changes a module's domain rules updates its page in the same pull request.
- Each page has the same structure, so pages can be compared:
  1. A title with the name of the module, a one-line description, and links to the glossary and the conceptual model.
  2. **Model**: the UML diagram.
  3. **Aggregates**: each aggregate in brief, with its root, entities and value objects.
  4. **Details**: the repositories, and, where the module has them, ports, domain services, events and triggers.
  5. **Invariants**: a numbered list, with an **Outside rules** subsection for other important rules.
  6. **Observations**: notes and related decisions, with an **Open items** subsection.
- A module that gains an aggregate gets a domain layer and a page.
- In a diagram, a concept of another module is an `<<external>>` class without details. A relation to it is an arrow, and its identifier is not repeated as an attribute.
- Write diagrams in [Mermaid](https://mermaid.js.org) inside the Markdown.
