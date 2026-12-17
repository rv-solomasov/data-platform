# 1. One repo for the whole platform

Date: 2026-12-17
Status: accepted

## Context
The platform will grow several parts: ClickHouse, collectors for different
sources, transformations, dashboards. They share one Docker Compose stack,
one VPS and one set of tooling (uv, ruff, CI).

## Decision
Keep them in one repository. Python collectors are members of a uv workspace,
so they share one lockfile and one dev toolchain.

## Consequences
- One `docker compose up` brings up everything; changes that touch a schema and
  its collector land in one PR.
- CI must only build what changed once there are several collectors.
- If a part needs its own release cycle later, it can be split out.
