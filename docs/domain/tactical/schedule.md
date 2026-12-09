# Schedule

Describes the timetable of the edition's days and its no-overlap rule.

- [Glossary](../../architecture/12-glossary.md)
- [Conceptual model](../conceptual-model.md#the-edition)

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
  namespace Schedule_aggregate {
    class Schedule {
      <<aggregate root>>
      +addEntry(entry)
      +changeEntry(entryId, entry)
      +removeEntry(entryId)
      +reorder(day, entryIds)
    }
    class ScheduleEntry {
      <<entity>>
      int day
      int order
      Time startTime
      Time endTime
    }
    class Translations {
      <<value object>>
      String pt
      String en
      +translate(locale) String
    }
  }
  class ScheduleRepository {
    <<interface>>
  }
  Schedule "1" *-- "0..*" ScheduleEntry : entries
  ScheduleEntry "1" *-- "1" Translations : activity
  ScheduleRepository ..> Schedule : stores
```

## Aggregates

There is one aggregate. The schedule is the root, because the no-overlap rule compares entries of the same day, so they must change together inside one boundary.

### Schedule

The timetable of the current edition.

- **Root.** `Schedule`. It has no attributes of its own besides its entries, and it is not stored as a record of its own: it is the set of all entries. `addEntry(entry)`, `changeEntry(entryId, entry)` and `removeEntry(entryId)` change one entry, and each checks the day of the entry (invariants 1 to 3). `reorder(day, entryIds)` sets the order of a day's entries and checks the day again.
- **Entities.**
  - `ScheduleEntry`: one item of the timetable. It has the event day, counted from 1, its place in that day, a start time, an end time and the activity. The times are plain times of day, as `HH:MM` in 24 hours, with no date. They compare in the order of the day.
- **Value objects.**
  - `Translations`: a text in Portuguese and in English. Here the activity has up to 300 characters per language. The Portuguese text is required. `translate(locale)` returns the text in that language, or the Portuguese text if the other is missing. Several modules share it.

## Details

### Repositories

| Interface            | Operations                                       |
| -------------------- | ------------------------------------------------ |
| `ScheduleRepository` | Load the schedule with all its entries. Save it. |

## Invariants

1. An entry ends after it starts.
2. Within a day, in the order shown, an entry starts no earlier than the previous one ends.
3. Two entries of the same day never have the same place.

All three belong to `Schedule`.

### Outside rules

- **Attendance.** The schedule does not affect attendance: editing or deleting an entry never changes a check-in (ADR033).
- **Editions.** Entries carry over from one edition to the next and are edited each year.

## Observations

### Open items

1. **How many days.** The monolith accepts only days 1 and 2, because its pages assume a two-day event. The new design takes the event days from the event calendar, whose source is open (see [attendance](attendance.md#open-items)).
