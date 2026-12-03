# Contributing

Contributions to `guia-do-mercado` are welcome!

## Development Workflow

1. Fork the repository and create a branch from `master`.
2. Read [AGENTS.md](AGENTS.md) and [docs/arquitetura.md](docs/arquitetura.md).
3. Verify schema, collector, and bot suites against disposable Docker Postgres before opening a PR:
   - `tools/test-db.sh`
   - `tools/test-integracao.sh`
   - `cd bot && npm run typecheck && npm test`
4. Never commit `.env` secrets, Telegram tokens, or hardcoded city logic.
