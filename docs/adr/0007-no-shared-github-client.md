# 0007: No GitHub client shared with gitpulse

Status: accepted, 2026-10-02

## Context

gitpulse also talks to GitHub. Extracting a shared GitHub client package was considered.

## Decision

Do not extract one now.

- Octokit already holds the generic slot on npm.
- gitpulse reads one repo deeply, quadraplex reads many repos shallowly. They do not need
  the same client.
- GitHub is the second ecosystem here, after npm. Extracting now would shape the
  abstraction around gitpulse instead of around this domain.

## Revisit when

quadraplex and gitpulse have demonstrably converged on the same needs. Even then, extract
the narrow reusable piece, an ETag and rate-limit budget cache over Octokit, not "a GitHub
client".
