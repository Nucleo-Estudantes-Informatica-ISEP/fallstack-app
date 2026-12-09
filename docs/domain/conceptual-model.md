# Conceptual domain model

This page explains the business of FallStack in plain language: who and what is involved, and how the parts relate. It uses the business vocabulary of the [glossary](../architecture/12-glossary.md). It says nothing about storage or code. For how the code is organised, read the [API architecture page](../../apps/api/docs/architecture.md).

FallStack is an annual event run by NEI-ISEP. It connects ISEP students with companies through talks, stands and networking activities.

## How to read the diagrams

The model is drawn as UML class diagrams, one per topic, so that each one stays readable.

| Symbol                | Meaning                                                                                                           |
| --------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Plain line            | Association: the two concepts are related.                                                                        |
| Filled diamond        | Composition: the part cannot exist without the whole, and ends with it.                                           |
| Hollow diamond        | Aggregation: the whole groups parts that also exist on their own.                                                 |
| Hollow triangle       | Generalisation: the concept at the triangle is the general one, and the other is a specialisation of it ("is a"). |
| Numbers at a line end | How many of that concept relate to one of the concept at the other end. `0..*` means zero or more.                |

For example, in `Company "1" — "0..*" Employee`, one company has zero or more employees, and one employee has exactly one company.

## Overview

All concepts and their relations in one diagram. To keep it readable, the lines have no labels. The focused diagrams below name each relation and explain each concept.

```mermaid
---
config:
  class:
    hideEmptyMembersBox: true
    padding: 40
    nodeSpacing: 100
    rankSpacing: 120
---
classDiagram
  direction TB
  Edition "1" *-- "1" Schedule
  Schedule "1" *-- "0..*" ScheduleEntry
  Edition "1" *-- "0..*" FaqEntry
  Edition "1" o-- "0..*" Sponsor
  Edition "1" o-- "0..*" Action
  Edition "1" o-- "0..*" Company
  Edition "1" -- "1" Giveaway
  User <|-- Student
  User <|-- Employee
  Company "1" -- "0..*" Employee
  Company "0..*" -- "1" Rank
  Rank "1" *-- "1" RankStyling
  Rank "1" *-- "1" RankPermissions
  Company "1" *-- "0..1" CompanyProfile
  Company "0..*" -- "0..*" Interest
  Student "0..*" -- "0..*" Interest
  Student "0..*" -- "1" Course
  Company "1" -- "0..*" SavedStudent
  Student "1" -- "0..*" SavedStudent
  Company "1" -- "0..*" AccessGrant
  Student "1" -- "0..*" AccessGrant
  Student "1" *-- "0..1" CV
  Student "1" *-- "1" Pass
  Student "1" -- "0..*" CheckIn
  Student "1" -- "0..*" ActionCompletion
  Action "1" -- "0..*" ActionCompletion
  Company "0..1" -- "0..1" Action
  Giveaway "1" -- "0..*" Student
  LegalDocument <|-- PrivacyPolicy
  LegalDocument <|-- TermsOfUse
  LegalDocument "1" *-- "1..*" DocumentVersion
  Student "1" *-- "0..*" Acceptance
  Acceptance "0..*" -- "1" DocumentVersion
```

## The edition

```mermaid
---
config:
  class:
    hideEmptyMembersBox: true
    padding: 40
    nodeSpacing: 100
    rankSpacing: 120
---
classDiagram
  direction TB
  Edition "1" *-- "1" Schedule : has
  Schedule "1" *-- "0..*" ScheduleEntry : consists of
  Edition "1" *-- "0..*" FaqEntry : has
  Edition "1" o-- "0..*" Sponsor : is supported by
  Edition "1" o-- "0..*" Action : offers
  Edition "1" o-- "0..*" Company : has participating
  Edition "1" -- "1" Giveaway : holds
```

**Edition.** One yearly event, and the frame for everything else. It has a schedule, a list of frequently asked questions, a set of actions to complete, a giveaway, the sponsors that support it and the companies that take part. FallStack keeps one edition at a time.

**Schedule.** The timetable of the edition's days. It is made of schedule entries.

**Schedule entry.** One item of the timetable: the day, the start and end time, and the activity, such as a talk or a workshop. Entries on the same day do not overlap.

**FAQ entry.** A question and its answer, shown in a set order.

**Sponsor.** A supporter of the edition who is not a participating company. A sponsor has a logo and a link. It has no employees and no rank.

When a new edition starts, the people and the content carry over, and what belongs to the old edition ends:

- Points restart, because completions end.
- Saved students and check-ins end.
- Every action is switched off until an admin makes it live.
- Each company must be activated again, with its rank for the new edition.
- Students confirm their year.

## People and companies

```mermaid
---
config:
  class:
    hideEmptyMembersBox: true
    padding: 40
    nodeSpacing: 100
    rankSpacing: 120
---
classDiagram
  direction TB
  User <|-- Student
  User <|-- Employee
  Company "1" -- "0..*" Employee : employs
  Company "0..*" -- "1" Rank : takes part with
  Rank "1" *-- "1" RankStyling : is shown with
  Rank "1" *-- "1" RankPermissions : grants
  Company "1" *-- "0..1" CompanyProfile : presents itself with
  Company "0..*" -- "0..*" Interest : is interested in
  Student "0..*" -- "0..*" Interest : is interested in
  Student "0..*" -- "1" Course : studies
```

**User.** A person who can sign in, with a name and an email. Identity and roles come from AuthNEI, NEI's identity provider. A user can be a student, an employee, or neither. A guest who only reads the public pages is not a user.

**Student.** A user with a student profile: course and year, short bio, links, avatar and a CV. The student gives consent to the privacy policy and accepts the terms of use. Each student has a code that identifies them at the event.

**Employee.** A user who works for exactly one company and represents it at the event. An employee scans students, views their profiles and saves students for the company.

**Admin and NEI member.** Users with a role from AuthNEI and no student or employee profile, so they have no box of their own. An admin manages content, companies and actions, and runs the reports and the giveaway. An NEI member runs the event on the day: shows action QR codes and scans students at talks and check-in.

**Company.** An organisation that takes part in an edition. It has a name, a logo and a website. It is shown on the public pages only when it is active. A company that registers itself stays inactive until an admin approves it.

**Rank.** The level at which a company takes part, for example Diamond or Gold. It is a sponsorship tier. An admin creates and orders ranks. A company has one rank in an edition, and the rank decides how the company is shown, through its styling and its permissions.

**Rank styling.** The look of a rank: its colours. It belongs to the rank, not to a company.

**Rank permissions.** What the companies of a rank get on the pages: whether they have their own page, whether that page has a promotional video, and whether they are featured on the home page. They belong to the rank, not to a company.

**Company profile.** What a company says about itself on its own page: a description, a video, social links and a few facts. Which parts appear depends on the rank.

**Course.** A degree programme at ISEP. A student studies one course.

**Interest.** A topic, such as a technology or a field, that students and companies choose for their profiles. It lets each side see what the other cares about.

## Students and companies meeting

```mermaid
---
config:
  class:
    hideEmptyMembersBox: true
    padding: 40
    nodeSpacing: 100
    rankSpacing: 120
---
classDiagram
  direction LR
  Company "1" -- "0..*" SavedStudent : keeps
  Student "1" -- "0..*" SavedStudent : is kept as
  Company "1" -- "0..*" AccessGrant : receives
  Student "1" -- "0..*" AccessGrant : is viewed through
  Student "1" *-- "0..1" CV : uploads
```

**Access grant.** A company's temporary permission to view one student's profile. An employee gets it by scanning the student's pass, and it expires after 15 minutes. Without a grant or a saved student, a company cannot see a student's profile.

**Saved student.** A company's saved record of a student. An employee scans a student's pass, views the profile and saves the student for later recruiting. A company saves a student at most once, whichever employee does it. A saved student gives the company continued access to the profile and the CV. Saving a student also completes the company's booth action for that student.

**CV.** The document a student uploads for companies. It is the main thing a company wants from a student. A company can open it only if it saved the student or holds an access grant, and only if the student has given consent to the current privacy policy. A student can see which companies opened their CV. At the end of an edition, each company receives the CVs of the students it saved, and the CVs are then deleted.

## At the event

```mermaid
---
config:
  class:
    hideEmptyMembersBox: true
    padding: 40
    nodeSpacing: 100
    rankSpacing: 120
---
classDiagram
  direction LR
  Student "1" *-- "1" Pass : carries
  Student "1" -- "0..*" CheckIn : is recorded by
  Student "1" -- "0..*" ActionCompletion : makes
  Action "1" -- "0..*" ActionCompletion : is completed through
  Company "0..1" -- "0..1" Action : hosts the booth action
  Giveaway "1" -- "0..*" Student : draws from
```

**Pass.** A student's identity at the event. It is a personal QR code, a permanent code, and an optional Google Wallet card. Staff and employees scan it to recognise the student. Every student has one pass.

**Action.** A task a student completes for points. Some actions belong to a company and are completed at its stand (a _booth action_, one per company). The others are not tied to a company, for example attending a talk or completing the profile and uploading a CV. An action has a name, a description and a number of points. It counts only while it is live.

**Action completion.** The fact that a student completed an action. A student completes each action once. A student's points are the sum of the points of their completions.

**Giveaway.** The prize draw of the edition, which rewards the students who took part in the actions. An admin runs it. Each draw picks one winner among the students, and a student's chance is proportional to their points: a student with twice the points is twice as likely to win. A student with no points cannot win. The admin can draw again. FallStack does not record the winners: the result is shown on screen only. The giveaway ends with the edition, because the points do.

**Check-in.** A student's attendance for one event day and period. The period is the morning (09:00 to 14:00) or the afternoon (14:00 to 18:00). An NEI member records it by scanning the pass. A student has at most one check-in per day and period. Check-in does not depend on the schedule: it records that the student was at the event, not at a particular talk. The attendance list goes to DEI-ISEP.

## Privacy and terms

```mermaid
---
config:
  class:
    hideEmptyMembersBox: true
    padding: 40
    nodeSpacing: 100
    rankSpacing: 120
---
classDiagram
  direction TB
  LegalDocument <|-- PrivacyPolicy
  LegalDocument <|-- TermsOfUse
  LegalDocument "1" *-- "1..*" DocumentVersion : has
  Student "1" *-- "0..*" Acceptance : gives
  Acceptance "0..*" -- "1" DocumentVersion : is of
```

**Legal document.** A text that governs the use of FallStack and that students must accept. There are two types: the privacy policy and the terms of use. Each has versions.

**Privacy policy.** The document that says what FallStack does with students' data.

**Terms of use.** The document that sets the rules for using the platform.

**Document version.** One published text of a legal document, with the date from which it applies. A published version never changes. A new text is a new version, and some versions need a new acceptance.

**Acceptance.** A student's acceptance or withdrawal of one version of a legal document, with the time. Acceptances are kept as a history, and a new one never replaces an old one. A student's acceptance of the privacy policy is their _consent_. A student who has not given the required consent can still use FallStack, but loses what needs consent, such as sharing the CV with companies, until they accept. A student who has not accepted the required version of the terms of use cannot continue.

## Terms used

All terms on this page are in the [glossary](../architecture/12-glossary.md). The code may name things differently, and this page gives the business names.
