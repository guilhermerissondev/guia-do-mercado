# Changelog

All notable changes to `guia-do-mercado` are documented here.

## [0.1.0]

### Added
- **Geography & Schema:** IBGE municipality-to-nation hierarchy migrations, seeds, and SQL verification (`tools/test-db.sh`).
- **Collector:** VTEX and OSuper adapters, EAN/rule/`rapidfuzz` matching pipeline, national chain mapping (`20` chains, `508` IBGE regions), and weekly scheduled retries.
- **Telegram Bot:** TypeScript `grammY` bot with shared shopping lists, live total updates, restricted `gm_bot` role, and per-user factor learning limits.
- **Landing & Ops:** Interactive GitHub Pages landing (`apps/landing/`) and Oracle VPS São Paulo production deployment (`a527770`).
- English-first README, HLD diagram, `ARCHITECTURE.md`, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `SECURITY.md`, and `README.pt-BR.md`.
