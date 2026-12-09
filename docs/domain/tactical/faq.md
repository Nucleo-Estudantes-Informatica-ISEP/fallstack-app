# FAQ

Describes the frequently asked questions shown on the public pages, in a set order.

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
  namespace FaqEntry_aggregate {
    class FaqEntry {
      <<aggregate root>>
      int order
      +FaqEntry(question, answer, order)
      +edit(question, answer)
      +moveTo(order)
    }
    class Translations {
      <<value object>>
      String pt
      String en
      +translate(locale) String
    }
  }
  class FaqRepository {
    <<interface>>
  }
  FaqEntry "1" *-- "1" Translations : question
  FaqEntry "1" *-- "1" Translations : answer
  FaqRepository ..> FaqEntry : stores
```

## Aggregates

There is one aggregate.

### FaqEntry

One question and its answer.

- **Root.** `FaqEntry`, with the question, the answer and its place in the list. The constructor validates and creates. `edit(question, answer)` changes the text. `moveTo(order)` changes its place.
- **Entities.** None.
- **Value objects.**
  - `Translations`: a text in Portuguese and in English, each with a length limit set by its use. Here a question has up to 300 characters per language and an answer up to 2000. The Portuguese text is required. `translate(locale)` returns the text in that language, or the Portuguese text if the other is missing. Several modules share it.

## Details

### Repositories

| Interface       | Operations                                                                                                 |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| `FaqRepository` | Find an entry by identifier. Add, save and remove an entry. Save the new order of several entries at once. |

## Invariants

1. Two entries never have the same place in the list.
2. A question and an answer always have their Portuguese text.

Invariant 1 is a uniqueness rule across entries, which the repository enforces, so a new order of the list is saved at once.

### Outside rules

- **Editions.** FAQ entries carry over from one edition to the next.

## Observations

None.
