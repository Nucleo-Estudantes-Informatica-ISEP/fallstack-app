# Saved students

Describes the record a company keeps when it saves a student, and the rule for who may see a student's profile.

- [Glossary](../../architecture/12-glossary.md)
- [Conceptual model](../conceptual-model.md)

## Model

```mermaid
---
config:
  class:
    hideEmptyMembersBox: true
    padding: 16
    nodeSpacing: 80
    rankSpacing: 100
---
classDiagram
  direction TB
  namespace SavedStudent_aggregate {
    class SavedStudent {
      <<aggregate root>>
      Instant savedAt
      +SavedStudent(companyId, studentId, savedBy, now, comment)
      +changeComment(comment)
    }
    class Comment {
      <<value object>>
      String value
    }
  }
  class AccessGrant {
    <<value object>>
    Instant grantedAt
    Instant expiresAt
    +AccessGrant(companyId, studentId, now)
    +isActive(now) boolean
  }
  class Company {
    <<external>>
  }
  class Student {
    <<external>>
  }
  class Employee {
    <<external>>
  }
  class ProfileAccessPolicy {
    <<domain service>>
    +canView(viewer, studentId, saved, grant, now) boolean
  }
  class SavedStudentRepository {
    <<interface>>
  }
  SavedStudent "0..*" --> "1" Company : saved for
  SavedStudent "0..*" --> "1" Student : saves
  SavedStudent "0..*" --> "1" Employee : saved by
  SavedStudent "1" *-- "0..1" Comment : comment
  AccessGrant "0..*" --> "1" Company : given to
  AccessGrant "0..*" --> "1" Student : opens the profile of
  ProfileAccessPolicy ..> SavedStudent : uses
  ProfileAccessPolicy ..> AccessGrant : uses
  SavedStudentRepository ..> SavedStudent : stores
```

## Aggregates

There is one aggregate. The access grant and the viewer are value objects used by a domain service, not parts of the aggregate.

### SavedStudent

A company's record that it saved a student, after an employee scanned the student's pass. Its identity is the pair of the company and the student, so a company has one record per student.

- **Root.** `SavedStudent`, with the company, the student, the employee who saved, the time and an optional comment. The constructor rejects a save where the employee and the student are the same person (invariant 3). It does not check whether the company already saved the student, because the repository enforces that (invariant 1). `changeComment(comment)` replaces or clears the comment.
- **Entities.** None.
- **Value objects.**
  - `Comment`: optional, up to 1000 characters.
  - `AccessGrant` (outside the aggregate): a company's permission to view one student's profile. It is made at a given moment and expires 15 minutes later (invariant 7). `isActive(now)` tells whether it is still in force.
  - `Viewer` (outside the aggregate): who asks to see a profile, which is the student themself, an admin, or a company.

## Details

### Repositories

| Interface                | Operations                                                                                                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `SavedStudentRepository` | Find the record of a company and a student. Add a record, answering whether it was new. Save a changed record. Reading histories, counts and exports is a query and is not included. |

### Domain services

| Service               | Rule                                                                                                                                                                                                                                                 |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ProfileAccessPolicy` | Answers whether a viewer may see a student's profile (invariant 8). It receives the viewer, the student, the company's saved record if there is one, and the company's access grant if there is one, and decides without looking anything up itself. |

## Invariants

1. A company saves a student at most once, whichever employee does it. A repeated save changes nothing and answers as a duplicate.
2. The employee who saves belongs to the company that saves.
3. Nobody saves themself.
4. A comment has at most 1000 characters, is optional, and can be changed or cleared by the company's employees.
5. A saved student ends when a new edition starts or at the wrap-up, and when the student or the company is deleted.
6. A save gives the company access to the profile and the CV for as long as the record exists, not only for 15 minutes.
7. An access grant belongs to one company and one student, and lasts 15 minutes from the moment it is made.
8. A profile can be seen by the student, by an admin, by a company that saved the student, and by a company with an active grant. Nobody else can.

Invariant 1 is enforced by the repository. Invariant 2 is checked by the application, because the employee's company is another module's data. Invariant 3 is checked by the constructor. Invariant 4 belongs to `Comment`. Invariants 6 and 8 belong to `ProfileAccessPolicy`, and invariant 7 to `AccessGrant`.

### Outside rules

- **The booth action.** The company's booth action is completed after a save (see the trigger `BOOTH_VISIT` in [actions](actions.md#triggers)), and saving never fails because the points could not be given. How the completion is delivered is the first open item in [actions](actions.md#open-items).
- **Finding the student.** A pass QR, a permanent code or a typed code identifies the student, and issuing the preview needs a limit of 5 invalid codes per minute per employee. These steps belong to the `passes` and `students` modules and to the application.
- **Where grants live.** An access grant is kept in Redis for its 15 minutes. If Redis is down, grants fail closed with a 503. Each grant is written to the audit log (ADR014).
- **Not found, not forbidden.** A viewer who may not see a profile gets the same answer as for a student that does not exist. This is a rule of the HTTP layer.
- **Histories and numbers.** A company's list of saved students, its counts, the number of saves of a student and the CSV with name, code and comment are queries and read models. The CSV must protect against spreadsheet formulas.
- **The wrap-up.** The `editions` module reads the saved students to email each company the CVs it saved, and then wipes them.

## Observations

- Related decisions: [ADR014](../../architecture/decisions/ADR014-grant-company-access-to-student-profiles.md) and the [runtime view](../../architecture/06-runtime-view.md#63-a-company-saves-a-student).

### Open items

1. **Who saved it.** The monolith records the employee, and the page keeps `savedBy`. ADR014 says grants may become per employee if saves do. Whether the record should keep the employee at all is open.
2. **A save by an admin.** In the monolith an admin can save a student for a company, attributed to the company's first employee, and it does not complete the booth action. Whether this stays, who is attributed, and whether the booth action is completed are open.
3. **Removing a save.** The monolith has no way to remove a saved student. Whether a company can remove one, or whether it must when a student withdraws consent, is open.
