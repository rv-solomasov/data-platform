# data-platform

A small, self-hosted data platform that runs on one VPS with Docker Compose.
It collects data I care about, stores it in ClickHouse and makes it queryable.

> Status: milestone 1 in progress (ClickHouse + BTC/XAUT price collector).

## Architecture

```
collectors/*  ──HTTP──▶  ClickHouse  ◀── SQL / dashboards
(Python, Docker)         (Docker volume)
```

## Repo layout

| Path | What lives there |
| --- | --- |
| `compose.yaml` | The whole stack: ClickHouse plus each collector |
| `infra/clickhouse/init/` | Schema SQL, run on first start |
| `collectors/<source>/` | One uv package + Dockerfile per data source |
| `docs/adr/` | Short records of design decisions and why |

## Run it

```bash
cp .env.example .env       # then edit the password
docker compose up -d
docker compose ps
```

## Roadmap

- [ ] M1: ClickHouse in Compose, BTC/XAUT price collector, first query
- [ ] M2: Deploy to the VPS, scheduled runs
- [ ] M3: Second source, dashboards
