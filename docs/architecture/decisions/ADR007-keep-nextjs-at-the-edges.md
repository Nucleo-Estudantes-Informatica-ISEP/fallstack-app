# ADR007: Keep Next.js at the edges of the web app

Status: Accepted
Date: 2026-12-04

## Context

The web app stays on Next.js for server rendering, search indexing, the PWA and the QR flows. Rewriting it away from Next.js is out of scope. The risk is lock-in: Next-specific patterns such as Server Actions, `next/image` and fetching inside components spread into every feature, so a framework change later would touch everything.

## Decision

We will confine Next.js to `app/` and `lib/`. Only route files fetch data. Features, components and data access are plain React and TypeScript, behind our own wrappers for navigation, images and the server API client. We will not use Server Actions. Route handlers exist only for revalidation and health. Configuration comes from one validated module. Lint enforces this.

## Consequences

A framework change would rewrite only the edges. Features can be tested without Next.js.

The cost is wrapper code and some unused Next.js conveniences. We rejected Next-native data fetching inside features and Server Actions.
