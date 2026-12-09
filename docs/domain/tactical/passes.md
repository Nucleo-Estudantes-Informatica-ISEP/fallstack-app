# Passes

Describes the pass: a student's permanent code, personal QR token and Google Wallet card.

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
  namespace Pass_aggregate {
    class Pass {
      <<aggregate root>>
      +recordWalletCard(classId)
    }
    class PermanentCode {
      <<value object>>
      String value
      +parse(text) PermanentCode
      +isLegacy() boolean
    }
    class WalletCard {
      <<entity>>
      String classId
      String objectId
    }
  }
  class PersonalQrToken {
    <<value object>>
    TokenId tokenId
    Instant issuedAt
    Instant expiresAt
    +PersonalQrToken(tokenId, student, issuedAt, expiresAt)
    +isExpired(now) boolean
  }
  class Student {
    <<external>>
  }
  class PermanentCodeGenerator {
    <<domain service>>
    +generate() PermanentCode
  }
  class PassRepository {
    <<interface>>
  }
  Pass "1" *-- "1" PermanentCode : code
  Pass "1" *-- "0..1" WalletCard : walletCard
  Pass "0..1" --> "1" Student : belongs to
  PersonalQrToken ..> Student : is for
  PermanentCodeGenerator ..> PermanentCode : creates
  PermanentCodeGenerator ..> PassRepository : asks if a code is used
  PassRepository ..> Pass : stores
```

## Aggregates

There is one aggregate. The personal QR token points at a pass through its student, but it is not part of the aggregate (see [Outside rules](#outside-rules)).

### Pass

A student's identity at the event. It has the identity of the student, so there is one pass per student. It is created when the student is registered.

- **Root.** `Pass`, with the student and the permanent code. `recordWalletCard(classId)` records that a Wallet card is going to be issued under a Wallet class. If there is no card, it creates one. If the card has the same class, it changes nothing, so a retry is safe. If the card has another class, it throws (invariant 7). The pass also gives access to the card's class and object, which is what a revocation needs.
- **Entities.**
  - `WalletCard`: the record that a Google Wallet card exists or may exist for the student. It has the Wallet class and the object identifier in Google, made from the class and the student. It is part of the pass, because it has no meaning without the student and must go with the student.
- **Value objects.**
  - `PermanentCode`: six characters, A to Z and 0 to 9. A four-character code from before ADR016 is also valid (`isLegacy()`). Text is trimmed and turned into upper case before it is checked, so lookup ignores case. `parse` rejects anything else.
  - `PersonalQrToken` (outside the aggregate): what a personal QR code says, which is a token identifier, the student, when it was issued and when it expires. The `TokenId` is only the unique identifier inside the signed token. There is no token table: after a token is accepted, its identifier is kept in Redis until the token expires (invariant 8). It must expire after it was issued. It is longer lived than an action's code, refreshes itself and is used once (invariant 8). It is never stored, and issuing one changes nothing in the pass.

## Details

### Repositories

| Interface        | Operations                                                                                                                        |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `PassRepository` | Find a pass by student and by code. Tell whether a code is used. Add and save a pass. Remove a pass, when the student is deleted. |

### Domain services

| Service                  | Rule                                                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `PermanentCodeGenerator` | Makes a new six-character code from a secure source of randomness and asks the repository whether it is already used. It tries again if so. |

## Invariants

1. A new permanent code has six characters, A to Z and 0 to 9. A four-character code that was issued before stays valid and is never issued again.
2. A code is compared without case and without surrounding spaces.
3. A code identifies exactly one pass.
4. A student has at most one pass and at most one Wallet card.
5. A Wallet card's object identifier is made from its class and the student, so a retried issuance addresses the same object and never makes two.
6. The Wallet card is recorded before Google is called, so a failed call cannot lose the card that a revocation needs.
7. A card recorded under one Wallet class cannot be issued under another. The old card has to be revoked first.
8. A personal QR token is accepted at most once, and only until it expires.

Invariants 1 and 2 belong to `PermanentCode`. Invariant 3 is a uniqueness rule that the repository enforces. Invariant 4 holds because the pass is identified by the student. Invariants 5 to 7 belong to the pass. Invariant 8 is a rule of the domain, but it needs a memory of used tokens that is outside the aggregate.

### Outside rules

- **Reading a credential.** A scan gives a QR token, a permanent code or a typed code. Checking the token's signature, checking that it was not used, and finding the pass are steps of a use case. They are application and infrastructure code.
- **Used tokens.** Invariant 8 needs a memory of the token identifiers already accepted, kept until they expire. It is in Redis. If Redis is down, personal scans fail closed with a 503 (ADR015).
- **Codes cannot be single use.** A permanent code is shown again and again, so it relies on authenticated scanners, a limit of 5 invalid codes per minute per employee, and the audit log (ADR015).
- **Wallet calls.** Talking to Google, its timeouts, and allowing only one issuance or deletion at a time for a student are infrastructure and application matters. The card shows the student's name, the code and the edition's validity dates, and the dates are sent on every issuance.
- **Deactivation and deletion.** Deactivating an account does not revoke the card. Deleting a student expires and anonymises the card first, and keeps the student if that fails (ADR036). The deletion is a use case that crosses modules.

## Observations

- In the data model the Wallet card is `WalletPass`, and the glossary calls the whole thing a pass. This page calls the Google part the _Wallet card_, to tell it from the pass.
- Related decisions: [ADR015](../../architecture/decisions/ADR015-protect-qr-codes-against-replay.md), [ADR016](../../architecture/decisions/ADR016-use-six-character-student-codes.md) and [ADR036](../../architecture/decisions/ADR036-expire-and-revoke-wallet-passes.md).

### Open items

1. **Can a code change?** The code is called permanent, but nothing says whether it can be replaced, for example after it leaks.
2. **Does a deactivated student's pass still work?** In the monolith the code still resolves after deactivation, because deactivation only blocks sessions and new passes (monolith ADR 0044). The new design does not say.
3. **How long a personal QR token lives.** ADR015 says only that it is longer lived than an action's code. The monolith's is 30 minutes.
4. **Who holds the code.** This page gives the code to the pass. In the monolith it is a column of the student. Where it is stored is a choice for the database design.
5. **Is the pass an aggregate?** The pass is part of the student and shares its identity. It could be modelled as its own aggregate (as here), inside `Student`, or split so that `PermanentCode` is a value object of the student and only the Wallet card and the QR token stay in `passes`. To be reviewed with the other pages.
