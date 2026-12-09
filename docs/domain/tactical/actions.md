# Actions

Describes the actions students complete for points, and the completions that record them.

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
  namespace Action_aggregate {
    class Action {
      <<aggregate root>>
      boolean live
      boolean visible
      +assertScannable(issuedAt, now)
      +assertBoothCompletable(companyActive)
      +goLive()
      +close()
    }
    class ActionName {
      <<value object>>
      String value
    }
    class Description {
      <<value object>>
      String value
    }
    class HiddenName {
      <<value object>>
      String value
    }
    class Points {
      <<value object>>
      int value
    }
    class ActionTrigger {
      <<enumeration>>
      QR_SCAN
      PROFILE_CREATED
      LINKEDIN_ADDED
      CV_UPLOADED
      BOOTH_VISIT
    }
  }
  namespace ActionCompletion_aggregate {
    class ActionCompletion {
      <<aggregate root>>
      Instant completedAt
      +ActionCompletion(actionId, studentId, now)
    }
  }
  class Student {
    <<external>>
  }
  class Company {
    <<external>>
  }
  class QrWindow {
    <<value object>>
    +slotFor(now) Instant
    +isFresh(issuedAt, now) boolean
  }
  class ActionRepository {
    <<interface>>
  }
  class ActionCompletionRepository {
    <<interface>>
  }
  Action "1" *-- "1" ActionName : name
  Action "1" *-- "1" Description : description
  Action "1" *-- "0..1" HiddenName : hiddenName
  Action "1" *-- "1" Points : points
  Action "1" *-- "1" ActionTrigger : trigger
  Action ..> QrWindow : uses
  Action "0..1" --> "0..1" Company : hosted by
  ActionCompletion "0..*" --> "1" Action : completes
  ActionCompletion "0..*" --> "1" Student : completed by
  ActionRepository ..> Action : stores
  ActionCompletionRepository ..> ActionCompletion : stores
```

## Aggregates

`Action` and `ActionCompletion` are separate aggregates that refer to each other by identifier. An action can collect thousands of completions, so loading them with the action would be wasteful, and no rule needs the whole set at once.

### Action

An action that students can complete. An admin creates and edits it, apart from the system actions (see [Triggers](#triggers)).

- **Root.** `Action`. It holds the points, the trigger, the optional company whose stand hosts it, and two switches: `live` (a QR scan can complete it now) and `visible` (students see it in their list). Its methods only answer, they do not create the completion:
  - `assertScannable(issuedAt, now)` throws if the trigger is not `QR_SCAN`, if the action is not live (invariant 5), or if the QR code is not fresh (invariant 6).
  - `assertBoothCompletable(companyActive)` throws if the trigger is not `BOOTH_VISIT` or if the company is inactive (invariant 13).
  - `goLive()` and `close()` switch `live`. A new edition closes every action.
- **Entities.** None.
- **Value objects.**
  - `ActionName`: 1 to 100 characters.
  - `Description`: 1 to 500 characters.
  - `HiddenName`: optional, 1 to 200 characters. Shown instead of the name until the student completes the action.
  - `Points`: a whole number, zero or more.
  - `ActionTrigger`: what completes the action. One of `QR_SCAN`, `PROFILE_CREATED`, `LINKEDIN_ADDED`, `CV_UPLOADED` and `BOOTH_VISIT`.
  - `QrWindow`: the time rule for QR codes. A code is issued for a 15-second slot and is valid for 30 seconds. A moment in the future is never fresh.

### ActionCompletion

The fact that one student completed one action.

- **Root.** `ActionCompletion`, with the action, the student and the time. It is created once and never changed. Its constructor holds no rule: the `Action` decides whether the completion is allowed, and the repository enforces once per student (invariant 7).
- **Entities.** None.
- **Value objects.** None. It refers to the action and the student by identifier.

## Details

### Repositories

| Interface                    | Operations                                                                                                                                    |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `ActionRepository`           | Find by identifier, by name, by company and by trigger. Add and save an action.                                                               |
| `ActionCompletionRepository` | Tell whether a student has completed an action. Add a completion, answering whether it was new. Reading lists is a query and is not included. |

### Triggers

An action's trigger says what completes it. The list is fixed by the code, because the code must announce each event. The admin chooses the trigger of a new action, and the name never matters for matching.

| Trigger           | Completes when                          | Announced by          |
| ----------------- | --------------------------------------- | --------------------- |
| `QR_SCAN`         | The student scans the action's QR code. | The student, directly |
| `PROFILE_CREATED` | The student creates their profile.      | `students`            |
| `LINKEDIN_ADDED`  | The student adds a LinkedIn link.       | `students`            |
| `CV_UPLOADED`     | The student uploads a CV.               | `students`            |
| `BOOTH_VISIT`     | A company saves the student.            | `saved-students`      |

The system actions are the ones that match `PROFILE_CREATED`, `LINKEDIN_ADDED` and `CV_UPLOADED`. They are seeded, so that the database has them. An admin can change their name, description, hidden name and points, and can switch them on or off, but cannot change their trigger or delete them.

Automatic completions have no check in the `Action`. The module that announces the event decides when it happens.

## Invariants

1. An action's name is unique.
2. An action's points are a whole number of zero or more.
3. An action has a company if and only if its trigger is `BOOTH_VISIT`.
4. A company has at most one booth action, and a booth action belongs to one company.
5. A QR scan completes only a live action whose trigger is `QR_SCAN`. Automatic completions do not need it.
6. A QR code is accepted only within its 30-second validity, counted from the slot it was issued for, and never from the future.
7. A student completes an action at most once. A repeated completion changes nothing and answers as a duplicate.
8. A completion is never changed. It ends when the student is deleted or a new edition starts.
9. A new edition closes every action. The actions themselves persist.
10. An action that has completions is never deleted. An admin hides or closes it instead.
11. At most one action has a given automatic trigger. `QR_SCAN` and `BOOTH_VISIT` can have many.
12. Visibility only decides whether the action is listed. A live action can be completed by scanning even if it is not visible.
13. A booth action cannot be completed while its company is inactive. The link to the company is kept.

### Outside rules

- **Points.** A student's total is the sum of the current points of the actions they completed. It is not stored, and it is a read model in `reporting`. Editing an action's points therefore changes every total, which is accepted.
- **Hidden name.** The student's action list shows the hidden name instead of the name until the student completes the action. It is a rule of the list, not of the aggregate.
- **Giveaway.** The draw uses the points total. It has no aggregate and is a use case of `reporting`.

## Observations

### Open items

1. **Delivery of automatic completions.** When a student uploads a CV, or a company saves a student, the points follow in a second step. Options are the same transaction (the monolith), an in-memory event after the commit, or a durable queue written in the same transaction (an outbox). The leaning is the outbox, because the main action must not fail only because the points could not be given. That can happen for business reasons too, for example when the company is inactive (invariant 13). Where the fact is already a stored record, such as a saved student, the outbox entry can be that record with a marker that the completion was applied, so no separate event is stored. It is an application decision. The domain only needs completion to be safe to repeat (invariant 7).
2. **Company status.** Invariant 13 needs to know whether the company is active, and the company belongs to another module. The domain takes the status as an input of `assertBoothCompletable`. How the module gets it, by asking the `companies` module or by keeping a copy updated by events, is an application decision.
