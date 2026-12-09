# Courses

Describes the courses that students study.

- [Glossary](../../architecture/12-glossary.md)
- [Conceptual model](../conceptual-model.md#people-and-companies)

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
  namespace Course_aggregate {
    class Course {
      <<aggregate root>>
      +Course(name)
      +rename(name)
    }
    class CourseName {
      <<value object>>
      String value
    }
  }
  class Student {
    <<external>>
  }
  class CourseRepository {
    <<interface>>
  }
  Course "1" *-- "1" CourseName : name
  Student "0..*" --> "1" Course : studies
  CourseRepository ..> Course : stores
```

## Aggregates

There is one aggregate. Students refer to a course by identifier. Which course a student studies is kept by the `students` module.

### Course

A degree programme at ISEP that a student can be enrolled in.

- **Root.** `Course`, with its name. The constructor validates and creates. `rename(name)` changes it.
- **Entities.** None.
- **Value objects.**
  - `CourseName`: 1 to 100 characters.

## Details

### Repositories

| Interface          | Operations                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------ |
| `CourseRepository` | Find a course by identifier and by name. Add, save and remove a course. Lists are queries. |

## Invariants

1. A course's name is unique.

Invariant 1 is a uniqueness rule, which the repository enforces.

### Outside rules

- **Choosing a course.** A student chooses a course from the list at signup (see [students](students.md)). Whether the choice exists is checked when the student is stored.

## Observations

- The monolith keeps the course as free text on the student. The data backfill has to map each text to a course (risk R-7 in [chapter 11](../../architecture/11-risks-and-debt.md)).

### Open items

1. **Who keeps the list.** Whether an admin manages the courses, or they are seeded from ISEP's list, is open.
2. **Removing a course in use.** Whether a course that students study can be removed, or merged with another to fix a duplicate, and what happens to their choice, is open.
3. **Course and year.** `StudentYear` mixes the degree and the year, for example `MESTRADO_1`. Whether the course should decide which years a student may choose is open.
