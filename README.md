# FallStack

FallStack connects ISEP students with companies, internships and career opportunities through talks, stands and networking activities.

This repository is the new FallStack platform. It splits the Next.js monolith in [fallstack-website](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-website) into a client web app, an admin app and a common API. Editions share this repository and are tagged `<year>-edition`.

## Status

The repository holds the monorepo scaffold, tooling and CI. The application code has not been written yet.

## Layout

| Path                       | What it holds                                                                |
| -------------------------- | ---------------------------------------------------------------------------- |
| [`apps/api`](apps/api)     | The API. The only component with database, storage and identity credentials. |
| [`apps/web`](apps/web)     | The client web app: guest pages, QR flows and the PWA.                       |
| [`apps/admin`](apps/admin) | The admin app, a single-page app that calls the API.                         |
| [`apps/idle`](apps/idle)   | The static page shown out of season.                                         |
| [`apps/ops`](apps/ops)     | The container that starts and stops the stack by season phase.               |
| `packages/api-contract`    | The API contract and the clients generated from it.                          |
| `packages/ui`              | UI components shared by the apps.                                            |
| `packages/config`          | Shared tooling configuration.                                                |
| `docs/`                    | Architecture and decision records.                                           |
| `infra/`                   | Infrastructure.                                                              |

The workspaces are `@fallstack/<name>`. Each app has its own README.

## Run locally

Requires the Node.js version in [`.nvmrc`](.nvmrc) and the pnpm version in the `packageManager` field of [`package.json`](package.json). See [pnpm.io/installation](https://pnpm.io/installation) to install pnpm.

1. Clone and install:

   ```bash
   git clone https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-app.git
   cd fallstack-app
   pnpm install
   ```

2. Run the checks from the repository root:

   ```bash
   pnpm build
   pnpm lint
   pnpm typecheck
   pnpm test
   ```

Turborepo runs each task in every workspace that defines a script with that name. Workspaces without one are skipped, so these commands do nothing yet. `pnpm format` fixes formatting with Biome.

## Continuous integration

Every pull request into `dev` or `main` runs `Test, typecheck, lint & build`, the organisation's `Security` checks (secret scan and dependency review) and GitGuardian. On pull requests, Turborepo runs only the workspaces the change affects, and the workspaces that depend on them.

## Working with AI agents

[`AGENTS.md`](AGENTS.md) holds the rules for AI agents. Run `scripts/agents/setup.sh <agent>` once per clone (`scripts\agents\setup.bat` on Windows) to create the local files for your agent. Run it with `--help` for the supported agents.

## Contributing

Branch from `dev` and open the pull request into `dev`. A reviewed `dev` to `main` pull request ships a release. See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow, and the [organisation guide](https://github.com/Nucleo-Estudantes-Informatica-ISEP/.github/blob/master/CONTRIBUTING.md) for commits, branches and pull requests.

## License

FallStack is licensed under the [GNU Affero General Public License v3.0](LICENSE).
