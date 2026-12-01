# FallStack

[![CI](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-app/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-app/actions/workflows/ci.yml)
[![Security](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-app/actions/workflows/security.yml/badge.svg?branch=dev)](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-app/actions/workflows/security.yml)
[![License: AGPL v3](https://img.shields.io/github/license/Nucleo-Estudantes-Informatica-ISEP/fallstack-app)](LICENSE)

## Description

FallStack connects ISEP students with companies, internships and career opportunities through talks, stands and networking activities.

This repository is the new FallStack platform. It splits the Next.js monolith in [fallstack-website](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-website) into a client web app, an admin app and a common API. Editions share this repository and are tagged `<year>-edition`.

### Repository layout

| Path                                                         | What it holds                                                                |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| [`apps/api`](apps/api)                                       | The API. The only component with database, storage and identity credentials. |
| [`apps/web`](apps/web)                                       | The client web app: guest pages, QR flows and the PWA.                       |
| [`apps/admin`](apps/admin)                                   | The admin app, a single-page app that calls the API.                         |
| [`apps/idle`](apps/idle)                                     | The static page shown out of season.                                         |
| [`apps/ops`](apps/ops)                                       | The container that starts and stops the stack by season phase.               |
| `packages/api-contract`                                      | The API contract and the clients generated from it.                          |
| `packages/ui`                                                | UI components shared by the apps.                                            |
| `packages/config`                                            | Shared tooling configuration.                                                |
| [`docs/architecture`](docs/architecture)                     | The architecture documentation.                                              |
| [`docs/architecture/decisions`](docs/architecture/decisions) | The architecture decision records.                                           |
| [`docs/domain`](docs/domain)                                 | The domain documentation.                                                    |
| `infra/`                                                     | Infrastructure.                                                              |

The workspaces are named `@fallstack/<name>`. Each app has its own README. The design is described in the [architecture documentation](docs/architecture).

## Installation

### Requirements

- The Node.js version in [`.nvmrc`](.nvmrc).
- The pnpm version in the `packageManager` field of [`package.json`](package.json). See [pnpm.io/installation](https://pnpm.io/installation) to install it.

### Steps

```bash
git clone https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-app.git
cd fallstack-app
pnpm install
```

## Usage

Run these from the repository root:

```bash
pnpm build      # build every workspace
pnpm lint       # Biome, then the lint script of each workspace
pnpm typecheck  # typecheck every workspace
pnpm test       # run the tests of every workspace
pnpm format     # fix formatting with Biome
```

`pnpm lint` and `pnpm format` run Biome over the whole repository today. The other tasks, and the workspace part of `pnpm lint`, run in every workspace that defines a script with that name through Turborepo. Workspaces without one are skipped, and none define any yet, so `pnpm build`, `pnpm typecheck` and `pnpm test` do nothing for now.

## Support

- Report bugs and request features in [GitHub Issues](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-app/issues). Do not post credentials, tokens or private student data.
- For questions that do not belong in a public issue, write to [support@nei-isep.org](mailto:support@nei-isep.org).
- Report security problems through the [Security Policy](https://github.com/Nucleo-Estudantes-Informatica-ISEP/.github/blob/master/SECURITY.md), never in a public issue.

## Roadmap

Planned work is tracked as [issues](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-app/issues). NEI-ISEP members can also use the private [project board](https://github.com/orgs/Nucleo-Estudantes-Informatica-ISEP/projects/18). The monorepo setup comes first. The application code follows in a separate "Walking skeleton" epic.

## Contributing

Branch from `dev` and open the pull request into `dev`. A reviewed `dev` to `main` pull request ships a release. See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow, and the [organisation guide](https://github.com/Nucleo-Estudantes-Informatica-ISEP/.github/blob/master/CONTRIBUTING.md) for commits, branches and pull requests.

Every pull request into `dev` or `main` runs `Test, typecheck, lint & build`, the organisation's `Security` checks (secret scan and dependency review) and GitGuardian. Turborepo runs only the workspaces a pull request affects, and the workspaces that depend on them.

### AI agents

[`AGENTS.md`](AGENTS.md) holds the rules for AI agents. Run `scripts/agents/setup.sh <agent>` once per clone (`scripts\agents\setup.bat` on Windows) to create the local files for your agent. Run it with `--help` for the supported agents.

## Authors and acknowledgment

FallStack is built by [NEI-ISEP](https://github.com/Nucleo-Estudantes-Informatica-ISEP) and its [contributors](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-app/graphs/contributors).

## License

FallStack is licensed under the [GNU Affero General Public License v3.0](LICENSE).

## Project status

The repository holds the monorepo scaffold, tooling and CI. The application code has not been written yet.
