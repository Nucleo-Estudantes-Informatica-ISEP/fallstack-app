# Companies

Describes the companies, their pages and their ranks. Employees, which the same module holds, are in [employees](employees.md).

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
  namespace Company_aggregate {
    class Company {
      <<aggregate root>>
      FileId logo
      boolean active
      int order
      +Company(name, rankId, active)
      +activate(rankId)
      +deactivate()
      +changeRank(rankId)
      +setInviteCode(code)
      +acceptsInviteCode(code) boolean
    }
    class CompanyName {
      <<value object>>
      String value
    }
    class WebsiteUrl {
      <<value object>>
      String value
    }
    class InviteCodeHash {
      <<value object>>
      String value
    }
    class LogoDisplay {
      <<value object>>
      int width
      int height
      String className
    }
  }
  namespace CompanyProfile_aggregate {
    class CompanyProfile {
      <<aggregate root>>
      String bodyText
      String videoTitle
      +CompanyProfile(company, bodyText)
      +update(content)
    }
    class CompanyVideo {
      <<value object>>
    }
    class SocialLinks {
      <<value object>>
    }
    class Fact {
      <<value object>>
      FactIcon icon
      String description
    }
  }
  namespace Rank_aggregate {
    class Rank {
      <<aggregate root>>
      int order
      +Rank(name, styling, permissions)
      +rename(name)
      +restyle(styling)
      +changePermissions(permissions)
    }
    class RankName {
      <<value object>>
      String value
    }
    class RankStyling {
      <<value object>>
      String gradientFromColor
      String gradientFromStop
      String gradientToColor
      String gradientToStop
    }
    class RankPermissions {
      <<value object>>
      boolean hasInternalPage
      boolean showsPromoVideo
      boolean isFeatured
    }
  }
  class Interest {
    <<external>>
  }
  class CompanyRepository {
    <<interface>>
  }
  class CompanyProfileRepository {
    <<interface>>
  }
  class RankRepository {
    <<interface>>
  }
  Company "1" *-- "1" CompanyName : name
  Company "1" *-- "0..1" WebsiteUrl : website
  Company "1" *-- "0..1" InviteCodeHash : inviteCode
  Company "1" *-- "0..1" LogoDisplay : logoDisplay
  Company "0..*" --> "1" Rank : takes part with
  Company "0..*" --> "0..*" Interest : is interested in
  CompanyProfile "0..1" --> "1" Company : presents
  CompanyProfile "1" *-- "0..1" CompanyVideo : video
  CompanyProfile "1" *-- "0..1" SocialLinks : socialLinks
  CompanyProfile "1" *-- "0..*" Fact : facts
  Rank "1" *-- "1" RankName : name
  Rank "1" *-- "1" RankStyling : styling
  Rank "1" *-- "1" RankPermissions : permissions
  CompanyRepository ..> Company : stores
  CompanyProfileRepository ..> CompanyProfile : stores
  RankRepository ..> Rank : stores
```

## Aggregates

`Company`, `CompanyProfile` and `Rank` are three aggregates that refer to each other by identifier. Many companies share one rank. The profile is separate from the company because it has its own life: the company edits its page while an admin approves it or changes its rank, and neither should lock the other. No rule needs the two to change together. Employees are a fourth aggregate of the module, in [employees](employees.md).

### Company

An organisation that takes part in the edition with a rank, which decides how it is shown.

- **Root.** `Company`, with the name, the rank, an optional logo and website, whether it is active (shown on the public pages), its place on the public pages, the hash of the invite code and the interests it chose. Its methods are:
  - The constructor validates and creates. An admin may create an active company. A company that registers itself is created inactive (invariant 3).
  - `activate(rankId)` makes the company public with its rank for the edition. `deactivate()` hides it, which the start of a new edition does for every company.
  - `changeRank(rankId)` moves the company to another rank.
  - `setInviteCode(code)` checks the code and keeps only its hash. `acceptsInviteCode(code)` tells whether a code matches.
- **Entities.** None.
- **Value objects.**
  - `CompanyName`: 1 to 100 characters.
  - `WebsiteUrl`: a valid link to the company's website.
  - `InviteCodeHash`: the hash of an invite code. The code itself has 8 to 80 letters, digits, `_` or `-`, and is never stored.
  - `LogoDisplay`: the logo's width and height, and a style class.

### CompanyProfile

The content of the company's own page. Its identity is the company's, so a company has at most one.

- **Root.** `CompanyProfile`, with a body text of up to 10,000 characters and an optional video title of up to 200 characters. `update(content)` replaces the content. An empty text removes the profile.
- **Entities.** None.
- **Value objects.**
  - `CompanyVideo`: either a YouTube link, turned into its embed form, or an uploaded MP4.
  - `SocialLinks`: up to five links, one each for Twitter, Facebook, Instagram, YouTube and LinkedIn. Each is an `https` link to its own network.
  - `Fact`: an icon from a fixed list and a description of 1 to 300 characters. A profile has a list of them.

### Rank

The level at which companies take part, such as Diamond or Gold.

- **Root.** `Rank`, with the name, its place among the ranks, its styling and its permissions. The constructor validates and creates a rank with both. `rename(name)`, `restyle(styling)` and `changePermissions(permissions)` change it.
- **Entities.** None.
- **Value objects.**
  - `RankName`: 1 to 100 characters.
  - `RankStyling`: how the rank looks, which is two colours with their stops, each 1 to 30 characters.
  - `RankPermissions`: what companies of the rank get, which is three switches: whether they get their own page, show a promotional video, and are featured on the home page.

## Details

### Repositories

| Interface                  | Operations                                                                                     |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| `CompanyRepository`        | Find a company by identifier, by name and by invite code hash. Add, save and remove a company. |
| `CompanyProfileRepository` | Find the profile of a company. Add, save and remove a profile.                                 |
| `RankRepository`           | Find a rank by identifier and by name. Add, save and remove a rank.                            |

Lists for the public pages and for the admin are queries and are not included.

## Invariants

1. A company's name is unique.
2. A company has exactly one rank.
3. A company that registers itself is inactive until an admin approves it. Only an active company is shown on the public pages.
4. A new edition deactivates every company. A company is activated again with its rank for the new edition.
5. Only the hash of the invite code is stored. Two companies never share an invite code.
6. A company has at most one profile, and the profile goes when the company is deleted.
7. A social link is an `https` link to its own network.
8. A rank's name is unique.
9. A rank always has its styling and its permissions.

Invariants 1, 5 and 8 are uniqueness rules, which the repositories enforce. Invariant 6 holds because the profile is identified by the company. The rest belong to the aggregates and their value objects.

### Outside rules

- **The company's own page.** A company has its own page only if its rank has the permission and it has profile text. Otherwise its name links to its website. The rule reads the company, its profile and its rank, so it is a query.
- **The video.** A company's video plays only while the company is active and its rank permits promotional videos (ADR038). The application checks the aggregates.
- **Logos.** A logo may be SVG, and it is sanitised before it is stored (ADR034). This is a step of the `media` module.
- **Deleting a company.** It deletes the company's profile and employees. It is a use case that crosses aggregates.
- **Employees.** How an employee joins with the invite code is in [employees](employees.md).

## Observations

### Open items

1. **Styling in the data.** `LogoDisplay` and the facts keep CSS class names that came from the monolith's code. Whether the new apps keep them as data is open.
2. **The legacy invite code.** The monolith still has a plain-text code next to the hash, to be removed after the switch to AuthNEI is verified.
3. **Removing a rank in use.** Whether a rank that companies use can be removed is open.
