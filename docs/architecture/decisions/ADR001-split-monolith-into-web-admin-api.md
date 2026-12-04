# ADR001: Split the monolith into web, admin and API

Status: Accepted
Date: 2026-12-04

## Context

The monolith, `fallstack-website`, is one Next.js application. Public pages, the admin area, the API handlers and the data access run in one process. It has caused four problems. Contributors change every edition, and the structure is easy to break without noticing. Personal data such as CVs is handled in the same code as public pages. The shared server has little memory, and builds on it have run out of it. Event-day load falls on one process.

We compared splitting the monolith, keeping it as it is, and a modular monolith with hard module boundaries inside one deployable.

## Decision

We will split the system into three apps: a client web app (Next.js), an admin app (a static single-page app) and a common API (NestJS). Two small containers, the idle page and the ops controller, support them.

## Consequences

The API can scale alone, and the admin app can be switched off. Rules and authorisation live in one place. The API is reusable by other clients. Boundaries between the parts are hard, not just folders.

The cost is more moving parts and a delivery risk. There is no staffing estimate yet. The monolith stays deployable as the fallback until the new stack is proven (see the record on the switch).
