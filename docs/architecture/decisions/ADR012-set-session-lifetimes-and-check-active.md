# ADR012: Set session lifetimes and check the account is active

Status: Accepted
Date: 2026-12-04

## Context

Students must stay logged in at the event, and an event day must survive an AuthNEI or Redis outage. Scanner phones are shared, and admins hold powerful rights, so their sessions should be short. The monolith uses 12-hour cookies (website ADR 0047).

## Decision

We will use signed cookies, keep nothing in Redis and make no AuthNEI call per request. Roles are read at login and kept in the session. Lifetimes are:

- Students and employees: sliding, 14 days unused, 90 days at most.
- NEI members: 24 hours at most.
- Admins: 2 hours unused, 12 hours at most.

A guard also checks on every request that the account is still active, with one read. There is no "log out everywhere".

## Consequences

A deactivated account is refused at once. A role removed in AuthNEI takes effect only when the session ends, which can take days for a student or employee.

We rejected one lifetime for all, sessions in Redis, an AuthNEI check on every request, and a session version for logging out everywhere.
