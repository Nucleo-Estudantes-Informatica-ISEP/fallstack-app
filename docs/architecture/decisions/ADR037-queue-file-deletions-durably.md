# ADR037: Queue file deletions durably

Status: Accepted
Date: 2026-12-04

## Context

Deleting a record must also delete its files in MinIO, and a failed delete or an interrupted run must not leave files behind (website ADR 0011).

## Decision

We will commit a `StorageDeletion` row in the same transaction as the change that makes a file unneeded. A retrying job deletes the file from MinIO and then records completion. Buckets are never versioned, so a delete removes the bytes.

## Consequences

No file is forgotten after a failure, and the queue shows what is pending. The monolith's six-month CV expiry is replaced by the wrap-up. Whether the monolith's audit of orphaned objects is ported is open.
