# Students

Describes the student's profile, consent, CV and yearly confirmation of the year.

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
  namespace Student_aggregate {
    class Student {
      <<aggregate root>>
      StudentId id
      String bio
      FileId avatarId
      boolean yearConfirmed
      +Student(id, contactEmail, course, year, acceptances, required, now)
      +updateProfile(profile)
      +attachCv(cv)
      +removeCv()
      +confirmYear(year)
      +requireYearConfirmation()
      +accept(version, now)
      +withdraw(type, now)
      +hasConsent(required) boolean
    }
    class ContactEmail {
      <<value object>>
      String value
    }
    class StudentNumber {
      <<value object>>
      String value
    }
    class StudentYear {
      <<enumeration>>
      LICENCIATURA_1
      LICENCIATURA_2
      LICENCIATURA_3
      MESTRADO_1
      MESTRADO_2
    }
    class LinkedinUrl {
      <<value object>>
      String value
    }
    class GithubUrl {
      <<value object>>
      String value
    }
    class Cv {
      <<value object>>
      FileId fileId
      Instant uploadedAt
    }
    class Acceptance {
      <<value object>>
      String version
      Instant at
      boolean withdrawn
    }
    class DocumentType {
      <<enumeration>>
      PRIVACY_POLICY
      TERMS_OF_USE
    }
  }
  class Course {
    <<external>>
  }
  class Interest {
    <<external>>
  }
  class RequiredDocuments {
    <<value object>>
    String privacyVersion
    String termsVersion
  }
  class StudentRepository {
    <<interface>>
  }
  Student "0..*" --> "1" Course : studies
  Student "0..*" --> "0..*" Interest : is interested in
  Student "1" *-- "1" ContactEmail : contactEmail
  Student "1" *-- "0..1" StudentNumber : studentNumber
  Student "1" *-- "1" StudentYear : year
  Student "1" *-- "0..1" LinkedinUrl : linkedin
  Student "1" *-- "0..1" GithubUrl : github
  Student "1" *-- "0..1" Cv : cv
  Student "1" *-- "0..*" Acceptance : acceptances
  Acceptance "1" *-- "1" DocumentType : type
  Student ..> RequiredDocuments : uses
  StudentRepository ..> Student : stores
```

## Aggregates

There is one aggregate. The student refers to the avatar, the interests and the files by identifier only.

### Student

An ISEP student who signed up for FallStack. Its identity is the user account, so a user has at most one student profile.

- **Root.** `Student`, with the contact email, the optional student number, the [course](courses.md), the year and whether it is confirmed for the current edition, an optional bio (up to 1000 characters), the avatar, up to 50 interests and the CV. The course and the interests are other aggregates, so the student refers to them by identifier only. Its methods are:
  - The constructor requires an acceptance of the current privacy policy and of the terms of use (invariant 7).
  - `updateProfile(profile)` changes the editable fields. The year is set by `confirmYear`.
  - `attachCv(cv)` replaces the CV. `removeCv()` clears it.
  - `confirmYear(year)` sets the year and marks it confirmed. `requireYearConfirmation()` marks it unconfirmed, which the start of a new edition does for every student.
  - `accept(version, now)` and `withdraw(type, now)` add to the history of acceptances. `hasConsent(required)` tells whether the latest acceptance of the privacy policy is not withdrawn and is at least the required version.
- **Entities.** None.
- **Value objects.**
  - `ContactEmail`: an ISEP email address of at most 254 characters, trimmed and in lower case. It is not the AuthNEI identity.
  - `StudentNumber`: seven digits. It is taken from the contact email when that email is the number at `@isep.ipp.pt`, and entered and validated otherwise.
  - `StudentYear`: one of `LICENCIATURA_1`, `LICENCIATURA_2`, `LICENCIATURA_3`, `MESTRADO_1` and `MESTRADO_2`. The labels shown to the user are Portuguese ("1º Ano Licenciatura" and so on).
  - `LinkedinUrl`: an `https` link to a LinkedIn profile, up to 2048 characters. An empty value clears it.
  - `GithubUrl`: an `https` link to a GitHub profile, up to 200 characters. An empty value clears it.
  - `Cv`: a PDF of at most 10 MiB, kept as a file identifier and the time it was uploaded. A new CV replaces the old one.
  - `Acceptance`: one entry of the history, which is the type of document, its version, when, and whether it is a withdrawal. It is never changed.
  - `DocumentType`: `PRIVACY_POLICY` or `TERMS_OF_USE`.
  - `RequiredDocuments` (outside the aggregate): the versions of the privacy policy and of the terms of use that a student must have accepted now. It comes from the module's configuration and is an input of the domain.

## Details

### Repositories

| Interface           | Operations                                                                                                                                                                         |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `StudentRepository` | Find a student by identifier and by contact email. Add and save a student. Remove a student. Reading lists, the student's own view and the exports is a query and is not included. |

## Invariants

1. A user has at most one student profile.
2. The contact email is an ISEP email, and it is separate from the account's identity email, which a profile edit never changes.
3. A student number has seven digits, and is optional.
4. The year is one of five values. After a new edition starts, every student confirms the year at the next login.
5. A student has exactly one course, and it is one of the [courses](courses.md).
6. The bio has at most 1000 characters, a LinkedIn link must be an `https` LinkedIn profile, and a student has at most 50 interests.
7. A student can be created only with an acceptance of the current privacy policy and of the terms of use.
8. The history of acceptances is only added to. An acceptance or a withdrawal is never changed or removed.
9. A student without consent is not locked out. Only what needs consent, such as sharing the CV with companies, waits until the student accepts the required version.
10. A student has at most one CV. A new one replaces it, and the replaced file is queued for deletion.
11. A student has at most one avatar, which replaces the previous one.

Invariant 1 holds because the student is identified by the user. Invariants 2 to 4 and 6 belong to the value objects and to `updateProfile`. Invariant 5 holds because the student refers to its course by identifier, which the application and the database check. Invariant 7 belongs to the constructor, and invariant 8 to `Student` and `Acceptance`. Invariant 9 is the answer of `hasConsent`.

### Outside rules

- **Actions.** The actions that a profile, a LinkedIn link or a CV can complete are completed by the use case that makes the change (see the [triggers](actions.md#triggers)), by the delivery mechanism of the first open item in [actions](actions.md#open-items).
- **Student or employee.** A user is a student or an employee, not both. An admin-only account may create a student profile. The roles come from AuthNEI and the check is made by the application.
- **Uploads.** Streaming the file, checking that it is a PDF, quarantining it, resuming an interrupted upload and the limit of 5 CV and 5 avatar uploads per minute per student belong to the application and infrastructure. An avatar is converted to a fixed-size WebP.
- **Deleting a student.** Erasure removes the profile and everything that depends on it: check-ins, completions, saved records, the pass after its Wallet card is expired, and the files, which are queued for deletion (ADR036, ADR037). It is a use case that crosses modules.
- **The wrap-up.** It emails each company the CVs it saved and then removes the CVs. The `editions` module does it and calls `removeCv()`.
- **Who sees the profile.** The rules for a company, an admin and the student are in [saved-students](saved-students.md).
- **Registration in the off-season.** Signup is restricted when the platform is off-season. This is a rule of the season.

## Observations

- Related decisions: [ADR016](../../architecture/decisions/ADR016-use-six-character-student-codes.md), [ADR030](../../architecture/decisions/ADR030-email-cvs-to-companies-then-wipe.md), [ADR031](../../architecture/decisions/ADR031-version-the-privacy-policy-and-consent.md) and the [runtime view](../../architecture/06-runtime-view.md#62-student-signup).

### Open items

1. **Terms of use.** Whether the required version of the terms is kept like the privacy policy's is open (chapter 11). `Acceptance` and `RequiredDocuments` are written for both.
2. **Which fields a company sees.** The profile has more than a company needs, for example the contact email. Which fields a company, an admin and the student see is open, and the API page lists "profile visibility" for this module.
3. **Contact email and student number, to think about later.** Whether the contact email must be an ISEP address, since a student may prefer to be contacted at a personal email. Whether the student number is taken from an ISEP email or stored on its own. How the contact email is filled in from the account email. Whether it must be unique or verified, since the attendance export relies on it.
4. **After the wrap-up.** The monolith shows a banner when a CV was removed by the retention purge. Whether the student is told that the wrap-up removed theirs is open.
5. **Where the access rule lives.** `ProfileAccessPolicy` is in [saved-students](saved-students.md), because it needs saved records and grants. The API page also lists profile visibility under this module.
