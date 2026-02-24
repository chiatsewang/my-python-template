# Python Project Template

A minimal Python project template with formatting and linting tools.

## Setup

1. Install dependencies with uv:

   ```bash
   uv sync --extra dev
   ```

2. Install pre-commit hooks:

   ```bash
   uv run pre-commit install
   ```

   Alternatively, activate the virtual environment:

   ```bash
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pre-commit install
   ```

## Tools

- **Black**: Code formatter (line length: 79)
- **Ruff**: Fast Python linter
- **Pre-commit**: Git hooks for automated checks

## Usage

Run Black:

```bash
uv run black .
```

Run Ruff:

```bash
uv run ruff check .
uv run ruff check --fix .  # Auto-fix issues
```

Run pre-commit manually:

```bash
uv run pre-commit run --all-files
```
