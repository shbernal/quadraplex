# 0006: An append-only JSONL store, not SQLite

Status: accepted, 2026-10-02

## Context

`snapshots.jsonl` is the source of truth: one line per target per refresh, append-only.
Every read groups it by target in memory. SQLite would index it and allow queries.

## Decision

Keep JSONL. At tens of targets a full read is cheap, appends cannot corrupt earlier
history, and the file stays readable and diffable with plain tools. Retention, when it
lands, keeps the file small rather than a database making a large file fast.

## Revisit when

Query patterns outgrow a full scan: reads of the store become noticeably slow, or a
feature needs queries across targets and time that grouping in memory cannot serve.
