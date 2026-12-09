# Users

Describes the user record: the link to AuthNEI, the verified email, the name and the active flag.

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
  namespace User_aggregate {
    class User {
      <<aggregate root>>
      UserId id
      String name
      boolean active
      +User(email, name, subject)
      +linkSubject(subject)
      +refreshEmail(email)
      +rename(name)
      +activate()
      +deactivate()
    }
    class AuthSubject {
      <<value object>>
      String value
    }
    class Email {
      <<value object>>
      String value
    }
  }
  class UserRepository {
    <<interface>>
  }
  User "1" *-- "0..1" AuthSubject : subject
  User "1" *-- "1" Email : email
  UserRepository ..> User : stores
```

## Aggregates

There is one aggregate. A student and an employee are users with a profile, in [students](students.md) and [employees](employees.md). An admin or an NEI member is a user with a role from AuthNEI and no profile.

### User

FallStack's record of a person who can sign in. The login flow and the session stay in the `auth` module, which uses this one.

- **Root.** `User`, with the id, the email, the name, the optional AuthNEI subject and whether the account is active. The id is a UUID generated when the user is stored, and the rest of the data refers to it. The name is shared with students and employees, so their profiles do not repeat it. Its methods are:
  - The constructor validates and creates. An admin creates a user with an email and no subject. A first login creates one with a subject. A new user is active.
  - `linkSubject(subject)` links the AuthNEI subject at the first login of an account an admin created. It throws if a subject is already set (invariant 1).
  - `refreshEmail(email)` replaces the email with the one AuthNEI verified at login.
  - `rename(name)` changes the name.
  - `activate()` and `deactivate()` switch `active`.
- **Entities.** None.
- **Value objects.**
  - `AuthSubject`: the user's identifier in AuthNEI (the OIDC `sub`). It is never empty. It is absent until the person's first login, if an admin created the account first.
  - `Email`: a valid email address. Only an address that AuthNEI verified is accepted for a user.

## Details

### Repositories

| Interface        | Operations                                                                                                  |
| ---------------- | ----------------------------------------------------------------------------------------------------------- |
| `UserRepository` | Find a user by identifier, by AuthNEI subject and by email. Add and save a user. Remove a user, on request. |

## Invariants

1. A user's AuthNEI subject is set at most once and never changes. Two users never share a subject.
2. A user's email is one that AuthNEI verified. Two users never share an email. Editing a profile never changes it.
3. Every user has a name.
4. `active` gates FallStack only. It does not disable the person's AuthNEI identity for other NEI applications. Deactivation is reversible.
5. A user is deleted only on request, never automatically for being inactive.

Invariants 1 and 2 are partly uniqueness rules, which the repository enforces. The rest belong to `User` and its value objects.

### Outside rules

- **Login and session.** The `auth` module runs the AuthNEI login, refuses an identity without a verified email, finds the user by subject or links an account an admin created by its email, and issues the session. It checks `active` on every request, so a deactivated user is refused at once. Session lifetimes are in [chapter 8](../../architecture/08-concepts.md).
- **Roles.** No role is stored. `admin`, `nei-member` and `employee` come from AuthNEI at login and are kept in the session. Being a student or an employee also needs the profile record.
- **Student or employee.** A user is a student, an employee, or neither, never both. The profiles are in other modules, so the application checks it.
- **Avatar.** Only students have a picture. It is part of the student, in [students](students.md).
- **Deactivation and deletion.** Deactivation does not revoke a Wallet card. Deleting a user removes their data in every module. It is a use case that crosses modules (see [students](students.md) and [passes](passes.md)).

## Observations

- Related decisions: [ADR010](../../architecture/decisions/ADR010-make-api-the-only-login-client.md), [ADR012](../../architecture/decisions/ADR012-set-session-lifetimes-and-check-active.md) and [ADR013](../../architecture/decisions/ADR013-take-roles-only-from-authnei.md).

### Open items

1. **Must the subject always exist?** It is optional only so that an admin can create an account before the first login. If that is dropped, the subject becomes required and the email is no longer needed for linking.
2. **Keeping the email current.** The email is a copy of the AuthNEI one. Whether it is refreshed at every login is open.
