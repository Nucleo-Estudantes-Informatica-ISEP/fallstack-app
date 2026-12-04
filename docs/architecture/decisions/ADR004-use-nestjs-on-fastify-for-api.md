# ADR004: Use NestJS on Fastify for the API

Status: Accepted
Date: 2026-12-04

## Context

The API must keep its structure across yearly turnover, so the framework itself should enforce modules and dependency injection. The team already knows NestJS. The monolith's Prisma migration history must carry over.

## Decision

We will build the API with NestJS on Fastify and TypeScript. We will keep Prisma 6, use Zod through `nestjs-zod` for validation, and generate OpenAPI with `@nestjs/swagger`.

## Consequences

Modules, dependency injection, guards and interceptors fit the layered design. The ecosystem covers rate limiting, OpenAPI and logging. Nest enforces only which modules import which, so lint must enforce the rest (see the record on clean architecture).

The cost is Nest's learning curve for new contributors. We rejected Express, plain Fastify, Adonis, Go, Rust and Flask.
