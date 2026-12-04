# ADR008: Generate and share the API contract

Status: Accepted
Date: 2026-12-04

## Context

The web and admin apps must never see database models, and a breaking API change must fail early. Both apps are built from the same commit as the API.

## Decision

We will generate `packages/api-contract/openapi.json` from the API code with a script, and commit it. CI regenerates it and fails on a difference. The web and admin apps generate their types and clients from it and import the package as a workspace dependency.

## Consequences

A breaking change fails the frontend typecheck in the same pull request. Nobody maintains an endpoint list by hand.

The cost is a generated file in diffs and one more CI step. We rejected separate repositories with clients pinned to released versions, which follows from using one repository.
