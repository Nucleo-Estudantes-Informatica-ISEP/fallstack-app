# ADR041: Pin GitHub Actions to a commit SHA

Status: Accepted
Date: 2026-12-06

## Context

Our workflows reference Actions by a tag, for example `actions/checkout@v7`. A maintainer can move a tag. If an Action's repository or account is compromised, the tag can point to malicious code, and the next CI run executes it with access to our repository.

Dependabot version updates (issue #21) can keep pinned references current, so pinning adds no manual work.

## Decision

We will reference every GitHub Action by its full commit SHA, with the version in a trailing comment, for example `actions/checkout@<sha> # v7.0.1`. This covers first-party Actions, third-party Actions and the organisation's reusable workflows. Dependabot updates the SHA and the comment together.

Applying the pins to the existing workflows is a separate change, tracked in its own issue. New workflows pin from the start.

## Consequences

A moved or hijacked tag can no longer change what our CI runs. Updates arrive as reviewable Dependabot pull requests.

References are harder to read without the version comment, and a pull request that adds an Action must look up its SHA.

We rejected tags only, because a tag can be moved. We rejected pinning only third-party Actions, because first-party Actions are also a supply-chain risk and one rule is simpler to follow.
