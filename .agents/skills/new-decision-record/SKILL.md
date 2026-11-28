---
name: new-decision-record
description: Add an architecture decision record (ADR) to docs/architecture/decisions/. Use when a change settles a meaningful architecture or product decision, or when asked to record, document or supersede a decision.
---

# New decision record

A decision record (ADR) explains one decision, why it was made and what follows from it. Each record is one file in `docs/architecture/decisions/`.

## When to write one

Write a record when a pull request settles a meaningful architecture or product decision, such as a technology choice, a boundary between components, a data rule or a security rule. Do not write one for routine changes, bug fixes or choices that are easy to reverse. If it is unclear whether a decision is meaningful, ask.

## Steps

1. Collect the facts from the user, the issue or the pull request: the context, the decision and its consequences. Never invent the reasons for a decision. If something is missing, ask.
2. Find the next number. Run the command below. It fetches every branch of `origin` by name, because a shallow or single-branch clone may not know about the others, and it fetches the full history. It prints the highest number ever used, taken from current files, git history (including deleted records) and every branch, and prints nothing when there is none.

   ```sh
   refspec='+refs/heads/*:refs/remotes/origin/*'
   if [ "$(git rev-parse --is-shallow-repository)" = true ]; then git fetch --quiet --unshallow origin "$refspec"; else git fetch --quiet origin "$refspec"; fi
   status=$?
   if [ "$status" -ne 0 ] || [ "$(git rev-parse --is-shallow-repository)" = true ]; then
     echo "STOP: cannot fetch the full history of every branch from origin. Do not number the record." >&2
   else
     { git log --all --name-only --pretty=format: -- docs/architecture/decisions; ls docs/architecture/decisions 2>/dev/null; } | grep -o 'ADR[0-9]\{3\}' | sort -u | tail -1
   fi
   ```

   If it prints `STOP`, the history is incomplete. Stop, do not pick a number, and tell the user. Otherwise add one to the result, with three digits and leading zeros, and use `ADR001` when it prints nothing. Never reuse a number.
3. Name the file `ADRXXX-summary-kebab-case.md`, with `XXX` replaced by the number. The summary is 3 to 6 lowercase words with hyphens that name the decision, for example `ADR007-use-prisma-migrate-for-schema-changes.md`. Use only the letters a to z, digits and hyphens.
4. Write the record with the template below. Use today's date (`date +%F`) and `Accepted` as the status, unless the user says the decision is still proposed.
5. Keep it short. One idea per paragraph, plain words, and no sentence split across lines.
6. Commit it in the same pull request as the change that needs it, with a one-line commit header that starts with `docs:`.

## Template

```markdown
# ADRXXX: Title

Status: Accepted
Date: YYYY-MM-DD
Supersedes: [ADRYYY](ADRYYY-summary-kebab-case.md)

## Context

What is the situation, and which forces or constraints led to the decision?

## Decision

What did we decide? Write it in the active voice: "We will ...".

## Consequences

What becomes easier or harder? List the results, good and bad, including follow-up work.
```

Remove the `Supersedes` line when the record does not replace another one.

## Changing a decision

Never edit the substance of an accepted record. To change a decision, write a new record and:

1. Add `Supersedes: [ADRYYY](ADRYYY-summary-kebab-case.md)` to the new record.
2. In the old record, change only the status line to `Status: Superseded by [ADRXXX](ADRXXX-summary-kebab-case.md)`.

Keep the old record in place, so the history stays readable. Never delete a record: its number stays in use.
