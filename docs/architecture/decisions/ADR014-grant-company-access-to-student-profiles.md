# ADR014: Grant companies time-limited access to student profiles

Status: Accepted
Date: 2026-12-04

## Context

A company employee scans a student's QR code to see the profile and CV. Secrets must not travel in URLs. The monolith restricted tokenless previews (website ADR 0042).

## Decision

We will verify the QR token in `POST /api/students/access-grants` and store a grant for the company in Redis for 15 minutes. `GET /api/students/{code}` allows the owner, an admin, a company that saved the student, or a company with an active grant. Anyone else gets 404. Students do not view each other. Admins can add `?view=company` to see a profile as a company does. Every grant is written to the audit log. If Redis is down, grants fail closed with a 503.

## Consequences

One policy in one place decides profile access, and no secret appears in a URL. A grant is lost if Redis restarts, and the employee scans again.

Grants are scoped to the company, not the employee. We will revisit this if saved students become per-employee. We rejected signed preview tokens in the URL and employee-scoped grants.
