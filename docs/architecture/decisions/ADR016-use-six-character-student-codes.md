# ADR016: Use six-character student codes

Status: Accepted
Date: 2026-12-04

## Context

A student's permanent code is typed by staff or shown in Google Wallet. A four-character code gave a blind guess a chance of about 1 in 336 at 5,000 students (website ADR 0022). We also considered using the student number as the code.

## Decision

We will issue permanent codes of six characters, A-Z and 0-9. Codes already issued with four characters stay valid and are never issued again. Lookup is case-insensitive and accepts both lengths. An employee may enter at most 5 invalid codes per minute. The student number stays a stored field for the attendance export.

## Consequences

A blind guess now has about 1 chance in 435,000.

We rejected six digits, keeping four characters, and the student number. The student number is known to classmates, is not secret, would put personal data in URLs and logs, and not every student has one. We may revisit this.
