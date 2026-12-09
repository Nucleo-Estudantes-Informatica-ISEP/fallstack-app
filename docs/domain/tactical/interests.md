# Interests

Describes the topics that students and companies choose for their profiles.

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
  namespace Interest_aggregate {
    class Interest {
      <<aggregate root>>
      +Interest(name)
      +rename(name)
    }
    class Translations {
      <<value object>>
      String pt
      String en
      +translate(locale) String
    }
  }
  class InterestRepository {
    <<interface>>
  }
  Interest "1" *-- "1" Translations : name
  InterestRepository ..> Interest : stores
```

## Aggregates

There is one aggregate. Students and companies refer to interests by identifier. Which interests a student or a company chose is kept by the `students` and `companies` modules.

### Interest

A topic that students and companies can choose.

- **Root.** `Interest`, with its name. The constructor validates and creates. `rename(name)` changes it.
- **Entities.** None.
- **Value objects.**
  - `Translations`: a text in Portuguese and in English. Here the name has up to 100 characters per language. The Portuguese text is required. `translate(locale)` returns the text in that language, or the Portuguese text if the other is missing. Several modules share it.

## Details

### Repositories

| Interface            | Operations                                                                           |
| -------------------- | ------------------------------------------------------------------------------------ |
| `InterestRepository` | Find an interest by identifier. Add, save and remove an interest. Lists are queries. |

## Invariants

1. An interest always has its Portuguese name.

### Outside rules

- **How many.** A student chooses at most 50 interests. It is a rule of the student (see [students](students.md)).
- **Editions.** Interests carry over from one edition to the next.

## Observations

### Open items

1. **Removing an interest in use.** Whether an interest that students or companies chose can be removed, and what happens to their choice, is open.
