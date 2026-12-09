# ADR042: Split users from auth

Status: Accepted
Date: 2026-12-09

## Context

The API page treated `auth` as a module without a domain, and `User` as a plain record of it. The domain design shows that `User` has rules of its own:

- The AuthNEI subject is linked once, at the first login of an account that an admin created, and never changes.
- The email is the one AuthNEI verified, and two users never share one.
- The person's name lives on `User`, so the student and employee profiles do not repeat it.
- `active` gates FallStack only, and does not touch the AuthNEI identity.

The login flow and the session are a different concern: they are application and infrastructure code with no aggregate.

## Decision

We will add a `users` module of medium depth that owns `User`. The `auth` module keeps only the login flow and the session, has no domain layer, and uses `users` through the providers that `users` exports.

## Consequences

The rules of a user have one home and a domain layer, and `auth` stays small. The modules table of the API page gets a `users` row, and `auth` has no models.

The walking skeleton now needs `users` as well as `auth`, because `auth` depends on it. The glossary and the next step in chapter 11 say so.

The cost is one more module, and a dependency from `auth` to `users`. We rejected keeping `User` inside `auth`, because its rules would then sit in a module that has no domain layer.
