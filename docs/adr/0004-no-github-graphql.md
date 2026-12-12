# 0004: GitHub through REST, not GraphQL

Status: accepted, 2026-10-02

## Context

quadraplex reads many repos shallowly. GraphQL would collapse the N REST calls of a refresh
into one query. But the GraphQL endpoint requires a token and offers no conditional
requests.

## Decision

Stay on REST. GraphQL would break two contracts at once: public data only, where a token
improves rate limits but is never required, and the ETag strategy, where an unchanged repo
costs a 304 against the rate limit budget. Keeping REST as the tokenless path would make
GraphQL a permanent second code path for a speedup that only matters with a token.

## Revisit when

A token becomes mandatory for other reasons. GraphQL then stops costing a second path.
