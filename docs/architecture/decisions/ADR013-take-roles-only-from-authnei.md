# ADR013: Take roles only from AuthNEI

Status: Accepted
Date: 2026-12-04

## Context

The monolith stores a role and an admin role in its own database, so grants and revocations live in two places.

## Decision

We will store no role. Student and employee are derived from the profile records. `admin`, `nei-member` and `employee` come from AuthNEI: `admin` and `nei-member` from the NEI project, and `employee` from the FallStack project. All admins have the same rights, so `super_admin` and the admin role column go away. The `User` record keeps the id, the AuthNEI id, the email, the name for admin-only accounts and an `active` flag.

## Consequences

There is one place to grant or revoke a role. The app has no screen to manage admins, so the monolith's admin-management endpoints are removed.

Roles must be granted in AuthNEI before the switch, and this is part of the data backfill. We rejected keeping the stored role and admin role.
