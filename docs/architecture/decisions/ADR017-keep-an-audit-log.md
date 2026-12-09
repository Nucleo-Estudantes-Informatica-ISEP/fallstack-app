# ADR017: Keep an audit log of admin changes and CV access

Status: Accepted
Date: 2026-12-04

## Context

The system holds CVs and other personal data, and companies and admins can read them. GDPR accountability needs a record of who did what.

## Decision

We will write an audit entry (actor, action, target, time and request ID) for every admin change, every CV access and every access grant. An interceptor records admin changes, and the CV download calls the log explicitly. Any admin can read the log in a read-only, filterable view. Entries are kept one year. A student can see which companies, by name and not by employee, opened their CV.

## Consequences

There is a trail for data requests and for misuse. The log is application data, so it is not tamper-proof. We rejected database triggers.
