# 0005: No background refresh or desktop notifications

Status: accepted, 2026-10-02

## Context

A cron job or systemd timer could run `refresh` and raise a desktop notification on a new
security alert, an AUR out-of-date flag or an upstream release.

## Decision

quadraplex does not nag. You look when you look, and the data is as fresh as your last
`refresh`. Nothing in the tool schedules itself.

The architecture does not stand in the way: `refresh` is a standalone command and the TUI
never fetches, so a timer is purely additive and can live outside the repo.

## Revisit when

A signal appears that is urgent enough to be missed between looks, such as a security
alert, and the owner wants it pushed rather than pulled.
