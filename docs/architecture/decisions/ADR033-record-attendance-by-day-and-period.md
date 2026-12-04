# ADR033: Record attendance by day and period

Status: Accepted
Date: 2026-12-04

## Context

The monolith first recorded attendance per activity. It then changed to daily periods (website ADR 0047, which replaced ADR 0039). The attendance export is used by DEI-ISEP for students' absences from classes.

## Decision

We will record attendance independently of the schedule. Each event day has a morning period (09:00 to 14:00) and an afternoon period (14:00 to 18:00), Europe/Lisbon, with inclusive boundaries. Scans outside a period are rejected. A student checks in once per day and period, enforced by a unique constraint. Only NEI members and admins scan. Check-ins are deleted after the export is delivered.

## Consequences

The export shows the period on each row, and schedule edits do not change attendance. Where the event days come from is open.

We rejected attendance per activity.
