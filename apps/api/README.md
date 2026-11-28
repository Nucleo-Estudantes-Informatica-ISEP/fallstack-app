# @fallstack/api

The FallStack API. It is the only component with database, storage and identity credentials, and the only OIDC client of AuthNEI.

## Role

- Serves all data to the web and admin apps over HTTP.
- Acts as the backend for the browser sessions: it keeps the tokens on the server and gives the browser only a session cookie.
- Publishes its OpenAPI spec to `packages/api-contract`, from which the apps generate their clients.

## Stack

NestJS on the Fastify adapter, TypeScript, Prisma 6, PostgreSQL 16, MinIO, Redis, and Zod with `nestjs-zod`. The OpenAPI spec comes from `@nestjs/swagger`.

## Status

Scaffold only. The code, the scripts and the run instructions arrive with the first version of the API.
