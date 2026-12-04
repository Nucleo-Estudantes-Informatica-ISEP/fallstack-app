# ADR028: Switch once, with the monolith as fallback

Status: Accepted
Date: 2026-12-04

## Context

The new stack is built after the November 2026 edition and must be complete by August 2027. Nobody uses the system in the off-season. Running the old and the new stack together would need two login implementations and two Prisma clients on one database.

## Decision

We will switch from the monolith to the new stack once, in the off-season, after rehearsals on staging. A rollback means the old image and a database snapshot from before the switch. The monolith stays deployable as the fallback until the new stack is proven, and through a rollback window after the switch. Then it is archived with a README that points to the new repository.

From 19 November 2026 the monolith accepts only security fixes, the post-event needs of the 2026 edition and operations work. An exception needs the `freeze-exception` label and an architect's approval. A change in behaviour, schema or data opens a mirror issue in the new repository, and the switch checklist needs all mirror issues closed.

## Consequences

The switch has no users to disturb. The cost is a single risky moment and mirror work during the freeze. "Proven" has no definition yet, and the criteria are an open item.

We rejected an incremental replacement, having no freeze, archiving the monolith at the end of the event, continuing development in the monolith, and building the wrap-up into the monolith.
