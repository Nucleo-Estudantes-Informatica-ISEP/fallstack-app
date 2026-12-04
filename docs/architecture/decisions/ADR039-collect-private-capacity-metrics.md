# ADR039: Collect private capacity metrics

Status: Accepted
Date: 2026-12-04

## Context

The capacity runs of October 2026 recorded copy and proxy resources by hand. Logs and error reports do not show per-copy resources or HTTP performance (website ADR 0016).

## Decision

We will expose an opt-in Prometheus listener on private port 9464 in each API and web process, with only method and status labels. One Prometheus and Telegraf pair runs per Docker host, with seven days or 1 GB of history, and collectors stay on loopback. Errors go to GlitchTip, with one project per service.

## Consequences

Capacity and load tests have numbers to read. Reading Docker resources needs access to the Docker socket, which is a privileged trust boundary. Readiness does not prove a full login, so k6 and browser tests are still needed.
