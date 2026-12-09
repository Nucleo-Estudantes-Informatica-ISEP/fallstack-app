# 2. Constraints

## 2.1 Technical

| Constraint                                                                     | Consequence                                                                                                    |
| ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| One OVH server, run by Coolify behind Traefik, with little spare memory        | Every process must justify its RAM. The admin app is static files.                                             |
| AuthNEI (Zitadel) is the only identity provider                                | No passwords in the apps. The API is the only login client.                                                    |
| PostgreSQL 16 and MinIO are shared with other NEI apps, on an internal network | No public ports. Only the API holds their credentials. They stay up off-season.                                |
| Prisma is the existing ORM, with a migration history                           | Prisma stays. Migrations run in their own container before the API starts.                                     |
| Coolify 4.5.x                                                                  | Scheduled tasks run only inside running containers. Custom Docker options ignore `--label` and `--health-cmd`. |
| Cloudflare in front of `fallstack.nei-isep.org`                                | Only hashed assets and images are cached by default. HTML is not.                                              |
| The production host is a subdomain of `nei-isep.org` (assumption)              | If it changes, recheck the `SameSite` choice in [08](08-concepts.md#81-sessions-and-security).                 |

## 2.2 Organisational

| Constraint                                                 | Consequence                                                                                                             |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| A small student team whose members change every year       | Conventions are enforced by tools and written down once.                                                                |
| The November 2026 edition runs on the monolith             | Build starts after it. Planned delivery is August 2027 (`TBD`, see [11](11-risks-and-debt.md)).                         |
| The monolith is the fallback until the new stack is proven | It is frozen from 19 Nov 2026 and archived after the rollback window.                                                   |
| Editions are tagged `<year>-edition`                       | One tag per edition.                                                                                                    |
| Load tests share Postgres and MinIO with other NEI apps    | Run them only against staging, with its own database and bucket, off-hours and announced to NEI. Never from the server. |
| The repository is public, under AGPL-3.0                   | The documentation is public too, so it must not publish security gaps. Fix a gap or keep it out of the text.            |
| Names and marks of NEI, DEI, ISEP and sponsors             | The AGPL-3.0 license covers the code. The terms for these names and marks are `TBD`.                                    |

## 2.3 Conventions

- **Branches.** Branch from `dev`, open the pull request into `dev`. A reviewed `dev` to `main` pull request ships a release. See [CONTRIBUTING.md](../../CONTRIBUTING.md).
- **Commits.** Conventional Commits.
- **Ownership.** `CODEOWNERS` gives the `architects` team the rules, the documentation (`docs/` and `apps/*/docs/`), `.github/`, `infra/` and the Prisma migrations. Branch protection requires a pull request and a code owner review.
- **Documentation placement.** See the [README](README.md).
- **Agent files.** Only `AGENTS.md` and `.agents/skills/` are committed. Tool-specific files are created locally by `scripts/agents/setup.sh`. Agents never read `.env` files or production tokens.
- **Community files.** `CONTRIBUTING`, `CODE_OF_CONDUCT`, `SECURITY` and the templates are shared from the organisation's `.github` repository.
