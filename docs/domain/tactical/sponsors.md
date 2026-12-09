# Sponsors

Describes the sponsors shown on the public pages.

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
  namespace Sponsor_aggregate {
    class Sponsor {
      <<aggregate root>>
      FileId logo
      boolean active
      int order
      +Sponsor(name, logo, website)
      +update(name, logo, website)
      +show()
      +hide()
    }
    class SponsorName {
      <<value object>>
      String value
    }
    class WebsiteUrl {
      <<value object>>
      String value
    }
  }
  class SponsorRepository {
    <<interface>>
  }
  Sponsor "1" *-- "1" SponsorName : name
  Sponsor "1" *-- "0..1" WebsiteUrl : website
  SponsorRepository ..> Sponsor : stores
```

## Aggregates

There is one aggregate.

### Sponsor

A sponsor supports the edition without taking part as a company.

- **Root.** `Sponsor`, with the name, the logo, an optional website, whether it is shown (`active`) and its place on the public pages. The constructor validates and creates, and a new sponsor is shown (invariant 2). `update(...)` changes the name, logo or website. `show()` and `hide()` switch `active`.
- **Entities.** None.
- **Value objects.**
  - `SponsorName`: 1 to 100 characters.
  - `WebsiteUrl`: a valid link to the sponsor's site.

## Details

### Repositories

| Interface           | Operations                                                                                   |
| ------------------- | -------------------------------------------------------------------------------------------- |
| `SponsorRepository` | Find a sponsor by identifier and by name. Add, save and remove a sponsor. Lists are queries. |

## Invariants

1. A sponsor's name is unique.
2. Only an admin creates a sponsor, so a new sponsor is shown unless the admin hides it.
3. A sponsor always has a logo.

Invariant 1 is a uniqueness rule, which the repository enforces.

### Outside rules

- **Logos.** A logo may be SVG, and it is sanitised before it is stored (ADR034). This is a step of the `media` module.
- **Editions.** Sponsors carry over from one edition to the next.

## Observations

None.
