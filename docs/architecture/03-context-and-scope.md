# 3. Context and scope

## 3.1 Business context

```mermaid
flowchart TB
  guest(["<b>Guest</b><br/><small>[Person]</small><br/>Reads the public pages. No login."])
  student(["<b>Student</b><br/><small>[Person]</small><br/>Keeps a profile and a CV, shows a QR code,<br/>completes actions."])
  employee(["<b>Company employee</b><br/><small>[Person]</small><br/>Acts only for their own company. Scans students,<br/>saves them, opens their profile and CV."])
  member(["<b>NEI member</b><br/><small>[Person]</small><br/>Shows action QR codes, scans QR codes<br/>at talks and checks students in."])
  admin(["<b>Admin</b><br/><small>[Person]</small><br/>Manages content, runs reports and the<br/>end-of-edition wrap-up. Every admin has the same rights."])

  fs["<b>FallStack</b><br/><small>[Software System]</small><br/>Web, admin, API, Redis, idle page and ops controller."]

  auth["<b>AuthNEI</b><br/><small>[Software System]</small><br/>Zitadel. OIDC login and roles."]
  wallet["<b>Google Wallet</b><br/><small>[Software System]</small><br/>Pass issuance."]
  mail["<b>SMTP mail server</b><br/><small>[Software System]</small><br/>NEI mailbox. Wrap-up emails."]

  guest -->|"Reads pages on"| fs
  student -->|"Uses"| fs
  employee -->|"Uses"| fs
  member -->|"Uses"| fs
  admin -->|"Manages"| fs
  fs <-->|"Logs users in with"| auth
  fs -->|"Issues passes with"| wallet
  fs -->|"Sends emails with"| mail

  classDef person fill:#ffffff,stroke:#2e7d00,color:#2e7d00,stroke-width:2px
  classDef system fill:#ffffff,stroke:#1565c0,color:#1565c0,stroke-width:3px
  classDef external fill:#ffffff,stroke:#e65100,color:#e65100,stroke-width:2px
  class guest,student,employee,member,admin person
  class fs system
  class auth,wallet,mail external
```

The diagram shows the external systems that carry the business flows. The infrastructure systems (Cloudflare, the shared PostgreSQL and MinIO, GlitchTip and Prometheus, GitHub Actions, Coolify and the backups in Cloudflare R2) are in the table below, in [3.2](#32-technical-context) and in [07](07-deployment-view.md).

Roles come only from AuthNEI. The API stores no role.

| External system         | What crosses the boundary                                                                                         |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- |
| AuthNEI                 | OIDC login and roles. The API is its only client. Its availability on event day is a risk.                        |
| PostgreSQL, MinIO       | Data and files. Shared with other NEI apps. Only the API connects.                                                |
| Google Wallet           | Pass issuance.                                                                                                    |
| SMTP mail server        | Wrap-up emails with CV ZIP files, and other notifications. An NEI mailbox. The provider and its limits are `TBD`. |
| Cloudflare              | DNS for `nei-isep.org`, and a proxy for FallStack. Backups go to Cloudflare R2.                                   |
| Coolify and Traefik     | Run the containers. Traefik routes by path on one address. Coolify's API starts and stops them.                   |
| GitHub Actions and GHCR | Build and test the code, and store the images.                                                                    |
| GlitchTip, Prometheus   | Error events, and metrics scraped from a private port. No personal data goes to either.                           |

## 3.2 Technical context

| Channel                         | Protocol                                                                                                        |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Browser to FallStack            | HTTPS on one address. Traefik routes `/api/*` to the API, `/admin/*` to admin, and the rest to web. No CORS.    |
| Web server to API               | HTTP on the internal Docker network. Only the session cookie is forwarded.                                      |
| Admin app to API                | Same-origin `/api` calls from the browser, with the generated client.                                           |
| API to AuthNEI                  | OIDC authorization code with PKCE.                                                                              |
| API to PostgreSQL, MinIO, Redis | Internal Docker network only.                                                                                   |
| API to web                      | `POST /api/revalidate` on the web app's internal hostname, after a content change.                              |
| API to Google Wallet            | HTTPS calls to issue and update passes.                                                                         |
| API to the mail server          | SMTP through a mailer in `integrations/`, configured by host, port, user, password and sender.                  |
| GitHub Actions to Coolify       | The deploy webhook, called by the deploy workflow.                                                              |
| GlitchTip and Prometheus        | The apps send error events to GlitchTip. Prometheus scrapes a private metrics port. No personal data in either. |
| Ops to API                      | `GET /api/ops/wrap-up-status` with a bearer token. Traefik does not route it.                                   |
| Ops to Coolify                  | The Coolify public URL with its API token. The server's IP must be allowed if the API allowlist is on.          |

## 3.3 Scope

**Inside:** the three apps, the idle page, the ops controller, the shared packages and one Redis instance per environment.

**Outside:** AuthNEI, the shared PostgreSQL and MinIO as services, Cloudflare, Coolify, the host backup job and the host monitoring. We depend on them and document how, but we do not own their design.

The web and admin apps are the only clients of the API's business endpoints, so its OpenAPI contract is internal. The ops controller calls one read-only endpoint, `/api/ops/wrap-up-status`.
