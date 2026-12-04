# ADR031: Version the privacy policy and consent

Status: Accepted
Date: 2026-12-04

## Context

A student's consent must be provable for a given policy text. The monolith records versioned signup consent (website ADR 0031).

## Decision

We will keep the policy as versioned files in `apps/api/privacy-policy/`: a `policies.json` and one `vN.pt.md` and `vN.en.md` per version. A published version is immutable, and CI fails if one changes. The current version is the highest in effect. The required version is the highest in effect that needs new consent. Each acceptance or withdrawal is stored per student, with the version and the time, and never overwritten. A student below the required version gets `needsConsent` in the session and loses only the processing that needs consent, such as CV sharing, until they accept.

## Consequences

The API enforces consent and owns the versions. History is complete.

We rejected keeping the policy in the web app, editing it in the database, and clearing acceptances on each change.
