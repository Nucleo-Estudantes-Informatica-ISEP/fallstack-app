# ADR015: Protect QR codes against replay

Status: Accepted
Date: 2026-12-04

## Context

Action QR codes are shown on a screen and must work for a whole room. The risk is someone using a photo of the code from far away.

## Decision

We will rotate an action's QR code every 15 seconds, accept it for about 30 seconds, and allow one completion per student. Only `admin` and `nei-member` sessions can fetch the current code. A personal QR token lives longer, refreshes itself and is single use: its ID is kept in Redis until it expires. A permanent typed or Wallet code cannot be single use, so it relies on authenticated scanners, a limit of 5 invalid codes per minute per employee, and the audit log. If Redis is down, single-use checks fail closed with a 503.

## Consequences

A code from a screenshot is useless after seconds, and a replayed personal token is rejected.

The cost is that a Redis outage stops personal scans. We rejected single-use action codes, which cannot work for a room, and leaving the endpoint public.
