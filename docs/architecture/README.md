# FallStack architecture documentation

This is the system architecture document (SAD) of FallStack. It follows the [arc42](https://arc42.org) chapters. It is rewritten from the team's working SAD, so that someone who joins now can find their way around.

> **Status: draft.** Decisions are recorded as ADRs (see [09](09-decisions.md)). Items the working SAD calls proposed are marked _proposed_. Unconfirmed items are marked `TBD` and listed in [11](11-risks-and-debt.md).

| #                                  | Chapter                | Answers                                               |
| ---------------------------------- | ---------------------- | ----------------------------------------------------- |
| [01](01-introduction-and-goals.md) | Introduction and goals | What the system is, who uses it, what matters most    |
| [02](02-constraints.md)            | Constraints            | What we cannot change                                 |
| [03](03-context-and-scope.md)      | Context and scope      | Who and what is around the system                     |
| [04](04-solution-strategy.md)      | Solution strategy      | The few ideas the design rests on, and the technology |
| [05](05-building-block-view.md)    | Building block view    | The parts and what each one owns                      |
| [06](06-runtime-view.md)           | Runtime view           | How the parts work together in the main flows         |
| [07](07-deployment-view.md)        | Deployment view        | Where it runs, by season, and how it is released      |
| [08](08-concepts.md)               | Cross-cutting concepts | Rules that apply to every app                         |
| [09](09-decisions.md)              | Decisions              | How decisions are recorded                            |
| [10](10-quality-requirements.md)   | Quality requirements   | Measurable quality scenarios                          |
| [11](11-risks-and-debt.md)         | Risks and debt         | Open items, risks and known debt                      |
| [12](12-glossary.md)               | Glossary               | Shared vocabulary                                     |

Each app has its own architecture page, next to its code:

| App   | Page                                                                     |
| ----- | ------------------------------------------------------------------------ |
| API   | [apps/api/docs/architecture.md](../../apps/api/docs/architecture.md)     |
| Web   | [apps/web/docs/architecture.md](../../apps/web/docs/architecture.md)     |
| Admin | [apps/admin/docs/architecture.md](../../apps/admin/docs/architecture.md) |
| Idle  | [apps/idle/docs/architecture.md](../../apps/idle/docs/architecture.md)   |
| Ops   | [apps/ops/docs/architecture.md](../../apps/ops/docs/architecture.md)     |

The business concepts and the domain design of the API modules are in [docs/domain](../domain/README.md).

**Where a fact lives.** A fact that concerns more than one app goes in this folder. A fact that concerns one app goes in that app's page and changes in the same pull request as its code. Each fact has one home. Everywhere else links to it.

## Reading order

Read 03, 05 and 06. Read 08 before you write code. Then read the page of the app you work on.

## Keeping it alive

- A pull request that changes the architecture updates the matching chapter in the same pull request.
- A decision that needs more than a paragraph gets an ADR in [decisions](decisions) (see [09](09-decisions.md)).
- Review chapters 01 to 04 and 11 once a year, after the edition.
- Write diagrams in [Mermaid](https://mermaid.js.org) inside the Markdown. Generate what can be generated (the OpenAPI contract, the Prisma schema) and do not draw it.
- Never renumber a chapter. Other documents link to the numbers.

Related: [CONTRIBUTING.md](../../CONTRIBUTING.md) for the branch workflow and [AGENTS.md](../../AGENTS.md) for the rules for AI agents.
