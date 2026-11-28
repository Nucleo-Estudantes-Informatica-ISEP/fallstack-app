# @fallstack/admin

The FallStack admin app, used by NEI members to manage students, companies, actions, content and storage.

## Role

- A single-page app built to static files and served by nginx under `/admin`.
- A pure API client: every read and write goes through a client generated from the API's OpenAPI spec. It holds no secrets and no data credentials.
- Stopped off-season. The `/admin` endpoints of the API stay protected by role checks regardless.

## Stack

Vite, React, TypeScript, TanStack Router, Query and Table, React Hook Form with Zod, Tailwind CSS and HeroUI.

## Status

Scaffold only. The code, the scripts and the run instructions arrive with the first version of the app.
