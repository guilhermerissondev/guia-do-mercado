# AGENTS.md

Instructions for AI coding agents working on `guia-do-mercado`.

## Project Overview

Multi-language grocery price intelligence & shared shopping-list platform: Python collector (`collector/`), PostgreSQL schema/jobs (`supabase/`), TypeScript `grammY` Telegram bot (`bot/`), and GitHub Pages landing (`apps/landing/`).

## Repository Map

- `supabase/migrations/` — Versioned PostgreSQL migrations (`geo`, `catalogo`, `precos`).
- `supabase/seed/` — Generated IBGE geography and retail network seeds.
- `supabase/tests/` — Pure SQL test suite.
- `collector/` — Python 3.12+ package (`gm`) with `httpx`, `rapidfuzz`, `psycopg`, and `pytest` tests.
- `bot/` — Node.js 22+ TypeScript package using `grammY`, `postgres`, and `vitest`.
- `tools/` — Dockerized DB & integration test scripts (`test-db.sh`, `test-integracao.sh`, `dev-db.sh`).
- `docs/` — Architecture, requirements, decision log (`docs/decisoes.md`), and regional validation protocols.

## Verified Commands

```bash
# SQL migrations, seeds & SQL tests (requires Docker)
tools/test-db.sh

# Full collector + bot integration tests on disposable Postgres (port 54330)
tools/test-integracao.sh

# Individual component checks
cd collector && pytest -q
cd bot && npm run typecheck && npm test
```

## Non-Negotiable Invariants

1. **Postgres is the contract:** The TypeScript bot must only read aggregated price bands (`estat_preco` / `estimativa()`) and never scrape or mutate base price observations directly.
2. **Least-privilege bot role:** Keep `gm_bot` permissions scoped strictly to bot operations; test with `DATABASE_URL_BOT` via `tools/test-integracao.sh`.
3. **Never hardcode cities:** Geography and collection regions must always resolve dynamically through IBGE region IDs (`regiao_coleta`).
4. **Never test against dev DB:** Integration tests must target ephemeral containers (`54330`), never persistent dev (`54329`).
