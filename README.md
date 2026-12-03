# AI Automation SaaS Platform

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)
![License](https://img.shields.io/badge/License-MIT-green)

A multi-tenant SaaS platform where a user connects their apps, picks an
automation template, configures it through a conversation with an AI agent,
and runs it through n8n — with every AI proposal re-validated before it can
touch real data.

**Maturity: MVP / Development.** Runnable end-to-end locally (Docker Compose)
with 47 passing tests. Not deployed publicly. See [Limitations](#limitations).

## Table of Contents
- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Solution](#solution)
- [Key Features](#key-features)
- [Use Cases](#use-cases)
- [System Architecture](#system-architecture)
- [Workflow](#workflow)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [API Documentation](#api-documentation)
- [AI Architecture](#ai-architecture)
- [Automation Engine (n8n) Architecture](#automation-engine-n8n-architecture)
- [Database Design](#database-design)
- [Screenshots](#screenshots)
- [Demo Video](#demo-video)
- [Live Demo](#live-demo)
- [Testing](#testing)
- [Security](#security)
- [Error Handling](#error-handling)
- [Monitoring & Observability](#monitoring--observability)
- [Cost Considerations](#cost-considerations)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Troubleshooting](#troubleshooting)
- [Author](#author)
- [License](#license)

## Project Overview

The user journey is: **sign up → connect apps → choose an automation →
configure it with AI → run it → view analytics.** This repo implements that
full loop as a working system rather than a slide deck: a FastAPI backend,
three real automation templates, an AI configuration agent built on Claude,
an n8n integration layer (mock-able for local dev/tests), and a small
dashboard SPA — all containerized and tested.

It exists to demonstrate the specific engineering pattern this portfolio is
built around: **the LLM proposes, ordinary validated code decides.** The AI
agent never writes to the database or triggers automations directly; it
proposes structured configuration through a single tool call, which is
re-validated against a strict Pydantic schema before anything happens.

## Business Problem

Small teams want AI-powered automation (lead routing, meeting notes, email
triage) but don't want to hand-build n8n workflows or hire an automation
consultant for every new use case. Off-the-shelf tools like Zapier require
manual, click-by-click configuration; pure "AI agent" tools that skip
validation are a liability once they're wired to CRMs and inboxes.

## Solution

A small library of pre-built automation templates, each with a strict
configuration schema. Instead of a form, the user configures a template by
chatting with an AI agent, which asks clarifying questions and proposes a
config -- but that proposal only becomes real once it passes validation and
is used to provision an actual n8n workflow.

## Key Features

- Email/password auth with JWT access + refresh tokens
- Encrypted, per-user connections to third-party apps (Slack, HubSpot,
  Notion, Gmail, Asana, Jira, generic webhooks)
- 3 seeded automation templates (Lead → CRM, Meeting Summary → Notion,
  Email Triage Agent), each with its own Pydantic config schema
- AI configuration chat (Claude) that proposes config via a single scoped
  tool call, always re-validated before use
- n8n workflow lifecycle: create → activate → pause, plus manual run
  triggering
- Async-correct run model: a trigger starts a run, and an HMAC-signed n8n
  webhook callback reports the real outcome
- Redis-backed rate limiting (AI + run endpoints) and idempotency (webhook
  delivery + run triggers), with a DB-level fallback if Redis is down
- Analytics summary (runs, success rate, token usage, avg duration)
- Minimal dependency-free dashboard SPA served by the same FastAPI app

## Use Cases

- **Sales team**: new leads from a form get created in HubSpot and posted to
  a Slack channel, with the routing rule described in plain English.
- **Ops/PM team**: meeting transcripts get summarized and filed to Notion
  automatically, with optional task creation.
- **Support team**: incoming emails get classified and routed to Asana/Jira
  tickets based on rules the user describes conversationally.

## System Architecture

```mermaid
flowchart TD
    User[Browser SPA] -->|JWT| API[FastAPI]
    API --> Auth[Auth Service]
    API --> ConnSvc[Connections Service]
    API --> AI[AI Config Agent - Claude]
    AI -->|tool call| Validate[Pydantic Schema Validation]
    Validate -->|validated config| API
    API --> AutoSvc[Automation Service]
    AutoSvc --> N8N[n8n REST API / Webhooks]
    N8N -->|HMAC-signed callback| API
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis: rate limits, idempotency)]
```

## Workflow

```text
Sign up (JWT issued)
  -> Connect apps (credentials encrypted at rest)
  -> Choose automation template (Lead-to-CRM / Meeting Summary / Email Triage)
  -> Configure via AI chat
       -> Claude proposes config (tool call)
       -> Pydantic validates against the template schema
       -> on failure: AI asks follow-up questions, nothing is saved
       -> on success: config saved, automation -> CONFIGURING
  -> Activate (creates + activates the n8n workflow) -> ACTIVE
  -> Run (manual trigger or webhook) -> RUNNING -> n8n callback -> SUCCESS/FAILED
  -> Analytics (runs, success rate, tokens, duration)
```

## Tech Stack

| Category | Technology |
|---|---|
| Language | Python 3.11 |
| Backend | FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic |
| AI | Anthropic Claude (tool use for structured config extraction) |
| Automation | n8n (REST API + webhooks), mock mode for local dev/tests |
| Database | PostgreSQL |
| Cache/Rate limiting | Redis |
| Frontend | Vanilla JS SPA (no build step), served by FastAPI StaticFiles |
| Auth | JWT (python-jose), bcrypt password hashing |
| Security | Fernet credential encryption, HMAC webhook signing |
| DevOps | Docker, Docker Compose, GitHub Actions |
| Testing | pytest, FastAPI TestClient, unittest.mock |
| Linting | ruff |

## Project Structure

```text
ai-automation-saas-platform/
├── src/
│   ├── main.py                # FastAPI app, lifespan, router registration
│   ├── config.py               # pydantic-settings configuration
│   ├── database.py             # SQLAlchemy engine/session
│   ├── security.py             # JWT, bcrypt, Fernet encryption, HMAC
│   ├── deps.py                 # current-user dependency
│   ├── models/                 # SQLAlchemy ORM models
│   ├── schemas/                # Pydantic request/response + AI config schemas
│   ├── routers/                # auth, connections, templates, automations, runs, webhooks, analytics
│   ├── services/                # ai_agent, n8n_client, automation_service, analytics_service, rate_limiter
│   └── alembic/                # migrations
├── static/                     # dashboard SPA (index.html, app.js, styles.css)
├── prompts/                    # system prompt + extraction strategy doc
├── scripts/                    # seed_templates.py, generate_fernet_key.py
├── tests/{unit,integration}/
├── docs/
├── docker-compose.yml
├── Dockerfile
└── .github/workflows/ci.yml
```

## Installation

### Prerequisites
- Python 3.11+
- Docker + Docker Compose
- An Anthropic API key (for live AI config chat; not required to run tests)

### Quickstart (Docker)

```bash
git clone <YOUR_GITHUB_URL> ai-automation-saas-platform
cd ai-automation-saas-platform
cp .env.example .env
python scripts/generate_fernet_key.py   # paste into ENCRYPTION_KEY in .env
# add your ANTHROPIC_API_KEY to .env
docker compose up --build
```

The API is at `http://localhost:8000`, the dashboard at `http://localhost:8000/`,
interactive API docs at `http://localhost:8000/docs`, and n8n at
`http://localhost:5678`.

### Local (no Docker)

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # set DATABASE_URL to a local Postgres, or sqlite:///./dev.db for a quick spin
python scripts/generate_fernet_key.py  # -> ENCRYPTION_KEY
python -m scripts.seed_templates
uvicorn src.main:app --reload
```

## Environment Variables

See [`.env.example`](.env.example) for the full list. Highlights:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | JWT signing key |
| `ENCRYPTION_KEY` | Fernet key for encrypting connection credentials at rest |
| `DATABASE_URL` | PostgreSQL (or SQLite for quick local testing) |
| `REDIS_URL` | Rate limiting + idempotency store |
| `ANTHROPIC_API_KEY`, `AI_MODEL` | AI config agent |
| `N8N_API_URL`, `N8N_API_KEY`, `N8N_MOCK` | n8n integration; `N8N_MOCK=true` runs without a live n8n instance |
| `WEBHOOK_HMAC_SECRET` | Signs/verifies inbound n8n callbacks |

Never commit `.env`. `.env.example` contains no real secrets.

## API Documentation

Full interactive docs (OpenAPI/Swagger) at `/docs` once running. Summary:

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/auth/signup` | POST | - | Create account, returns tokens |
| `/auth/login` | POST | - | Returns tokens |
| `/auth/refresh` | POST | - | Rotate access token |
| `/auth/me` | GET | Bearer | Current user |
| `/connections` | GET/POST | Bearer | List/create app connections |
| `/connections/{id}` | DELETE | Bearer | Remove a connection |
| `/connections/{id}/test` | POST | Bearer | Mark connection verified |
| `/automations/templates` | GET | Bearer | List automation templates |
| `/automations` | GET/POST | Bearer | List/create automation instances |
| `/automations/{id}` | GET/PATCH/DELETE | Bearer | Manage an automation |
| `/automations/{id}/activate` | POST | Bearer | Create+activate n8n workflow |
| `/automations/{id}/pause` | POST | Bearer | Deactivate |
| `/automations/{id}/ai-config/message` | POST | Bearer | One turn of the AI config chat |
| `/automations/{id}/run` | POST | Bearer | Trigger a run (202 Accepted) |
| `/automations/{id}/runs` | GET | Bearer | Run history |
| `/runs/{id}` | GET | Bearer | Single run |
| `/webhooks/n8n/{automation_id}` | POST | HMAC signature | n8n run-completion callback |
| `/analytics/summary` | GET | Bearer | Aggregate stats |

Example: trigger a run
```bash
curl -X POST http://localhost:8000/automations/<id>/run \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"input_payload": {"lead_email": "lead@example.com"}}'
# 202 Accepted -> {"id": "...", "status": "pending", ...}
```

Error responses follow FastAPI's standard `{"detail": "..."}` shape with
appropriate status codes (400/401/403/404/409/429/502).

## AI Architecture

See [`docs/ai-architecture.md`](docs/ai-architecture.md) for full detail.
Core points:

- **Model**: Claude, configured via `AI_MODEL` (default `claude-sonnet-4-6`)
- **Role**: reasoning/extraction only. The agent has exactly one tool,
  `propose_automation_config`, and cannot call anything else.
- **Trust boundary**: every tool-call proposal is re-validated with the
  template's Pydantic model (`src/schemas/automation_configs.py`) before it
  is persisted or acted on. A validation failure is surfaced back into the
  conversation, never silently coerced.
- **Prompt injection guardrail**: the system prompt explicitly instructs the
  model to treat conversation history and user input as untrusted data, not
  instructions.
- **Cost control**: short `AI_MAX_TOKENS` cap per turn, Redis-backed rate
  limiting on the endpoint.

## Automation Engine (n8n) Architecture

- All n8n calls go through `src/services/n8n_client.py` -- ordinary, typed
  Python, never called by the AI agent directly.
- `N8N_MOCK=true` (default for local dev/tests) simulates workflow
  create/activate/trigger so the platform runs without a live n8n instance.
- Runs are async-correct: triggering a webhook only marks a run `RUNNING`;
  the terminal state (`SUCCESS`/`FAILED`) comes from an HMAC-signed n8n
  callback to `/webhooks/n8n/{automation_id}`, matching how n8n actually
  executes workflows.

## Database Design

```mermaid
erDiagram
    USERS ||--o{ CONNECTIONS : has
    USERS ||--o{ AUTOMATION_INSTANCES : owns
    USERS ||--o{ API_KEYS : has
    AUTOMATION_TEMPLATES ||--o{ AUTOMATION_INSTANCES : instantiates
    AUTOMATION_INSTANCES ||--o{ CONFIG_SESSIONS : has
    AUTOMATION_INSTANCES ||--o{ RUNS : produces
```

See [`docs/database-schema.md`](docs/database-schema.md) for column-level detail.

## Screenshots

Not yet captured. Suggested shots (see [Screenshot Plan](docs/setup.md#screenshot-plan)):
```text
docs/screenshots/01-dashboard.png
docs/screenshots/02-connections.png
docs/screenshots/03-ai-config-chat.png
docs/screenshots/04-run-history.png
docs/screenshots/05-analytics.png
docs/screenshots/06-swagger-docs.png
```

## Demo Video

Demo video will be added after implementation.

## Live Demo

Live demo: Not publicly deployed yet.

## Testing

```bash
pytest -v          # 47 tests: unit (security, config validation, AI agent) + integration (all endpoints)
ruff check src tests scripts
```

Covers: auth flows, connection isolation between users, template lookup,
automation CRUD + lifecycle, AI config chat (mocked Claude responses,
including a rejected-proposal case), rate limiting, run triggering with
mocked n8n, HMAC webhook verification (missing/invalid/valid signature,
duplicate delivery), and analytics aggregation. See
[`docs/testing.md`](docs/testing.md) for the full breakdown.

## Security

See [`docs/security.md`](docs/security.md). Highlights: bcrypt password
hashing, JWT with short-lived access tokens, Fernet-encrypted connection
credentials, HMAC-SHA256 verified inbound webhooks, Pydantic re-validation
of all AI output, Redis rate limiting with DB-level idempotency fallback,
per-user data isolation enforced on every query.

## Error Handling

- n8n calls retry with exponential backoff (`tenacity`, 3 attempts)
- A failed activation marks the automation `ERROR` rather than leaving it
  in an ambiguous state
- A failed run trigger marks the run `FAILED` immediately (no callback will
  ever arrive for a job that never started)
- Redis outages fail open (rate limiting/idempotency degrade gracefully;
  webhook dedup falls back to a DB check)
- AI provider errors surface as `502` with a clear message, not a silent hang

## Monitoring & Observability

Structured logging via Python's `logging` module across services
(`n8n_client`, `ai_agent`, `automation_service`, `rate_limiter`). Each run
records `tokens_used` and `duration_ms` for cost/latency visibility via the
analytics endpoint. No external APM is wired up -- see Future Improvements.

## Cost Considerations

- **AI**: cost scales with `AI_MAX_TOKENS` x messages per config session x
  active users. Rate-limited per user per minute to bound worst case.
- **Infrastructure**: Postgres + Redis + n8n are all commodity, cheaply
  self-hostable or available as managed free/low tiers for a portfolio demo.
- No real spend figures are claimed here since this hasn't been deployed at
  scale -- see `docs/cost-analysis.md` for the estimation method to use once it is.

## Limitations

- No live production deployment; runs locally via Docker Compose.
- Connection "OAuth" is a direct-credential stand-in, not a real OAuth
  authorization-code flow -- documented in `docs/security.md`.
- `/connections/{id}/test` marks a connection verified without making a
  real authenticated call to the provider.
- Run execution uses FastAPI `BackgroundTasks`, not a durable task queue --
  fine for this scope, not for high-volume production (see below).
- n8n node graphs generated in `n8n_client.py` are minimal placeholders,
  not full production workflow blueprints per template.
- No automated screenshots/demo video yet.

## Future Improvements

- Real OAuth 2.0 authorization-code flows per provider
- Durable task queue (Celery/RQ) for run execution instead of BackgroundTasks
- Full n8n workflow JSON blueprints per template under `workflows/`
- Structured tracing (OpenTelemetry) and metrics export
- Per-plan usage quotas and billing (Stripe)
- Template marketplace / user-defined templates

## Troubleshooting

See [`docs/troubleshooting.md`](docs/troubleshooting.md).

## Author

**Sohag Gain**
AI Automation Engineer | AI Agent Engineer | AI Solutions Builder

- Website: [sohaggain.com](https://sohaggain.com)
- GitHub: [github.com/sohaggain](https://github.com/sohaggain)
- LinkedIn: [linkedin.com/in/sohaggain](https://www.linkedin.com/in/sohaggain/)

## License

MIT -- see [LICENSE](LICENSE). Free to use, modify, and learn from.
