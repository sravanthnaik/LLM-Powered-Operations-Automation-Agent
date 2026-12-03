# Changelog

All notable changes to this project are documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [1.0.0] - 2026-08-09

### Added
- Initial release: user auth (JWT access/refresh), encrypted app connections,
  three seeded automation templates, AI-driven configuration chat (Claude,
  tool-call output re-validated with Pydantic before use), n8n workflow
  lifecycle integration (mock + real modes), run execution with async
  webhook callback and HMAC verification, Redis-backed rate limiting and
  idempotency, analytics summary endpoint, and a static JS dashboard SPA.
- Docker Compose stack (API, Postgres, Redis, n8n).
- Alembic migration for the initial schema.
- GitHub Actions CI (ruff + pytest).
- Full documentation set under `docs/`.

### Known limitations
See `docs/troubleshooting.md` and the README "Limitations" section.
