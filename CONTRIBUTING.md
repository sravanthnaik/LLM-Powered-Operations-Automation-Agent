# Contributing

This is a portfolio project, but it's built to normal open-source standards.

## Development setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python scripts/generate_fernet_key.py   # paste output into ENCRYPTION_KEY in .env
docker compose up -d postgres redis
python -m scripts.seed_templates
uvicorn src.main:app --reload
```

## Before opening a PR

```bash
ruff check src tests scripts
pytest -v
```

Both must pass. New endpoints or services should come with tests
(`tests/unit` for pure logic, `tests/integration` for API behavior).

## Code style

- Type hints on public functions.
- Docstrings explain *why*, not just *what*, especially around trust
  boundaries (AI output validation, encryption, webhook verification).
- No secrets in code, tests, or fixtures beyond obvious placeholders.
