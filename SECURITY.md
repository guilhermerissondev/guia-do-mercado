# Security Policy

## Runtime & Database Posture

- Telegram bot tokens and database connection strings must stay strictly in untracked environment files (never logged in fatal errors or committed).
- Production bot execution runs under a dedicated least-privilege PostgreSQL role (`gm_bot`) with user-level caps on price-factor learning.

## Reporting a Vulnerability

Please report security issues privately to **guilhermerisson@icloud.com** with reproduction details.
