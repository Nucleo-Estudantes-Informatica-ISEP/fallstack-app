# ADR029: Keep one edition at a time

Status: Accepted
Date: 2026-12-04

## Context

FallStack runs once a year, and personal data should not outlast its purpose. The monolith tracks editions with one repository and a tag per year (website ADR 0001).

## Decision

We will keep one edition in the system at a time, with no edition entity and no history. Users, students, employees, companies, ranks, interests, sponsors and FAQ persist. Schedule events and action definitions persist too and are edited each year. Action completions, saved students and check-ins are edition data. An admin operation, "start new edition", clears the edition data, sets every action to not live, deactivates the companies until they are activated again with a new rank, and asks students to confirm their year at the next login. It is written to the audit log. Points reset every year. The end of each edition gets the `<year>-edition` tag.

## Consequences

Very little personal data carries over between years. There is no way to look at a past edition inside the system, so the tag and the exports are the record.

We rejected an edition entity with history and wiping the whole database.
