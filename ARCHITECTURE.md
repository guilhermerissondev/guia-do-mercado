# Architecture Overview

![High-level architecture](docs/assets/hld-light.png)

## Contract-First Multi-Service Design

`guia-do-mercado` decouples Python scraping, SQL aggregation, and TypeScript bot serving through PostgreSQL:

1. **Collector (`collector/`):** Python workers claim tasks from `coleta_tarefa` via `FOR UPDATE SKIP LOCKED`, scrape VTEX and OSuper retail APIs politely, normalize products via EAN → catalog rules (`itens.toml`) → `rapidfuzz`, and append observations into `preco_obs`.
2. **PostgreSQL Engine (`supabase/`):** Versioned migrations define the IBGE hierarchy (`510` immediate regions, `133` intermediate, `27` states) and compute regional `P10 / P50 / P90` price bands (`estat_preco`) with fallback up the geographic hierarchy.
3. **Telegram Bot (`bot/`):** TypeScript `grammY` bot connecting under the restricted `gm_bot` database role to manage shared lists, real-time item check-off totals, and bounded user-submitted local price factors (`0.75–1.25`).
4. **Production Ops (`deploy/`):** Scheduled weekly scraping and resilient bot service deployed on an Oracle VPS in São Paulo.

For the full Portuguese specification, data model, and decision records, see [`docs/arquitetura.md`](docs/arquitetura.md) and [`docs/decisoes.md`](docs/decisoes.md).
