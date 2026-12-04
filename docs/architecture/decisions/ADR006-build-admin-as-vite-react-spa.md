# ADR006: Build the admin as a Vite React single-page app

Status: Accepted
Date: 2026-12-04

## Context

The admin area is behind login, needs no search indexing, is used a few weeks a year and must fit a memory-limited server. The team knows React, and HeroUI components from the monolith can be reused.

## Decision

We will build the admin app with Vite, React and TypeScript, as a single-page app served as static files by nginx under `/admin`. We will use TanStack Router, Query and Table, React Hook Form with Zod, HeroUI and Tailwind. The admin app is a pure API client with no database or storage access.

## Consequences

The app needs almost no memory and can be switched off outside the season. All rules and authorisation stay in the API.

The cost is two frontends to maintain and no admin generator, so every screen is built by hand. We rejected Next.js, Vue, Svelte, Angular, Astro, Refine, React Admin, Filament, Django admin, AdminJS and low-code tools.
