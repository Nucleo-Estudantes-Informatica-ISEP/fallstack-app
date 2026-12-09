# Attendance

Describes the check-in that records a student's attendance once per event day and period.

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
  namespace CheckIn_aggregate {
    class CheckIn {
      <<aggregate root>>
      Instant checkedInAt
      +CheckIn(studentId, period, scannedBy, now, calendar)
    }
    class AttendancePeriod {
      <<value object>>
      int day
      +opensAt(calendar) Instant
      +closesAt(calendar) Instant
      +isOpen(now, calendar) boolean
    }
    class PeriodPart {
      <<enumeration>>
      MORNING
      AFTERNOON
    }
  }
  class Student {
    <<external>>
  }
  class User {
    <<external>>
  }
  class EventCalendar {
    <<value object>>
    +dateOf(day) Date
  }
  class CheckInRepository {
    <<interface>>
  }
  CheckIn "0..*" --> "1" Student : checks in
  CheckIn "0..*" --> "0..1" User : scanned by
  CheckIn "1" *-- "1" AttendancePeriod : period
  AttendancePeriod "1" *-- "1" PeriodPart : part
  AttendancePeriod ..> EventCalendar : uses
  CheckInRepository ..> CheckIn : stores
```

## Aggregates

There is one aggregate. The student and the scanner are other modules' concepts, so a check-in refers to them by identifier only.

### CheckIn

A student's attendance for one event day and period. An NEI member or an admin records it by scanning the student's pass. It does not depend on the schedule.

- **Root.** `CheckIn`, with the student, the period, the user who scanned and the time of the scan. It is created once and never changed. The scanner is cleared if that user is deleted. The constructor `CheckIn(...)` checks that the period is open at `now` (invariant 2) and sets the time to `now`, so a check-in that breaks the rule cannot exist. It does not check whether the student already checked in, because the repository enforces that (invariant 1).
- **Entities.** None.
- **Value objects.**
  - `AttendancePeriod`: an event day, counted from 1, and a part of the day. It knows its opening and closing time for a given calendar.
  - `PeriodPart`: `MORNING` opens at 09:00 and closes at 14:00. `AFTERNOON` opens at 14:00 and closes at 18:00. Both times are Europe/Lisbon, and both ends are inclusive.
  - `EventCalendar`: the dates of the event days, in order. It turns a day number into a date. Where it comes from is open (see [Open items](#open-items)), so the domain takes it as an input.

## Details

### Repositories

| Interface           | Operations                                                                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `CheckInRepository` | Add a check-in, answering whether it was new. Tell whether a student has checked in for a period. Remove all check-ins, after the export is delivered. |

Counting the check-ins of a period and building the export are queries, not part of the domain.

## Invariants

1. A student has at most one check-in per event day and period. A repeated scan answers as a duplicate and stores nothing.
2. A check-in is recorded only while its period is open. Outside the periods, including the gap after 18:00 and days that are not event days, scans are rejected.
3. There are exactly two periods per event day, morning and afternoon, whatever the schedule says. Editing or deleting a schedule entry never changes a check-in.
4. A check-in is never changed after it is recorded.
5. A check-in records who scanned it. If that user is deleted, the check-in stays and the scanner is cleared.
6. Deleting a student deletes their check-ins.
7. Check-ins are deleted after the attendance export is delivered, and at the latest when a new edition starts.

At exactly 14:00 the morning and the afternoon are both open, because both ends are inclusive. A scan selects one period, so it still records only one check-in.

### Outside rules

- **Who can scan.** Only `nei-member` and `admin` sessions can record a check-in. This is an access rule of the application, with roles from AuthNEI.
- **Who is scanned.** A pass QR, a permanent code or a typed code identifies the student. Resolving it to a student belongs to the `passes` module. Attendance receives a student identifier.
- **Limits.** The number of scan attempts per staff member per minute is an application limit.
- **Choosing the period.** The scanner shows the current or next period. This is a query on the event calendar and the clock.
- **The export.** For DEI-ISEP, one row per check-in with the student's name, email and student number, the date, the period, the check-in time and the time the period closes. It is a read model.

## Observations

- In the code the record is named `AttendanceCheckIn`, and the glossary term is _check-in_.
- Related decisions: [ADR033](../../architecture/decisions/ADR033-record-attendance-by-day-and-period.md) and the [runtime view](../../architecture/06-runtime-view.md#66-event-check-in).

### Open items

1. **Where the event days come from.** The `EventCalendar` is an input of the domain. Its source is open in [chapter 11](../../architecture/11-risks-and-debt.md). The monolith reads it from the edition's configuration.
2. **What triggers the deletion.** Invariant 7 says when check-ins go. Which operation does it, the export or the wrap-up of the `editions` module, is an application decision.
