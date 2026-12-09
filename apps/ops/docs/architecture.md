# Ops controller architecture (`apps/ops`)

Decisions: [ADR023](../../../docs/architecture/decisions/ADR023-drive-seasons-with-ops-controller.md).

Why this exists, the phases it enforces and the wrap-up gate: [docs/architecture](../../../docs/architecture/07-deployment-view.md#72-seasons) and [06](../../../docs/architecture/06-runtime-view.md#68-end-of-edition-wrap-up).

A tiny Alpine container with `curl` and `jq`, about 1 to 2 MB. It has no domain and cannot be reached from outside. It runs in production only, and `season.json` is copied into its image at build time. A Coolify scheduled task runs its script daily. Coolify runs scheduled tasks only inside running containers, which is why this container stays up all year.

## Algorithm

```mermaid
flowchart TD
  start(["Daily run"]) --> phase["Read season.json, work out today's phase"]
  phase --> state["Ask the Coolify API which resources run"]
  state --> diff{"Does it match the phase?"}
  diff -->|"yes"| report
  diff -->|"no, switching off (end of post-event)"| gate{"Wrap-up done?<br/>GET /api/ops/wrap-up-status"}
  gate -->|"no"| alert["Alert the team, keep the stack up"] --> report
  gate -->|"yes"| change["Stop the difference"] --> report
  diff -->|"no, switching on"| change2["Start the difference"] --> report
  report["Report to the team channel (TBD)"]
```

- Start in this order: Redis, the API (its migrator runs first), web, admin. Stop in reverse.
- Starting is a deploy of the newest image, because CI does not deploy out of season (see [7.4](../../../docs/architecture/07-deployment-view.md#74-build-and-release)). _Proposed._
- The script is **idempotent**. It compares the wanted and the actual state, so it is safe to run any number of times and it corrects manual changes.
- The gate protects CVs: the date alone must not switch off a stack that still has CVs to hand over.

## Maintenance

Set `MAINTENANCE_UNTIL=YYYY-MM-DD` on the ops container and run the task once. The stack stays up until that date, and the next daily run puts it back to sleep.

## Token isolation

| Secret            | Where              | Notes                                                                                                                      |
| ----------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| Coolify API token | Ops container only | Never in the idle container or the API                                                                                     |
| `OPS_TOKEN`       | API and ops only   | Bearer token for `/api/ops/*`. Compared in constant time. Read-only. Rotated each season. Separate from the Coolify token. |

Traefik never routes `/api/ops/*`, and the controller joins only the API's private network. A leaked `OPS_TOKEN` shows only whether the wrap-up is done. Network rules alone are not enough, because the Docker network is shared with other NEI services.

## Why not GitHub Actions

GitHub disables scheduled workflows in public repositories after 60 days without activity, which is exactly the off-season. Push-triggered workflows are not affected, so builds stay in GitHub.

## Coolify facts to verify

The checks on the Coolify version are in [7.7](../../../docs/architecture/07-deployment-view.md#77-coolify-facts-to-verify). One fact is specific to this container: the docs give no internal hostname for the Coolify API, so the script calls its public URL, and the server's own IP must be allowed if the API's IP allowlist is on.
