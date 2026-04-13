# Repository Guidelines

## Project Structure & Module Organization
- `blockchain/go-norn-main/`: Go blockchain node (PoVF) and IPFS-chain bridge CLI.
  - Entry binaries: `cmd/norn`, `cmd/ipfs-chain`
  - Core: `core/`, `p2p/`, `rpc/`, `pubsub/`, `crypto/`, `utils/`
  - Go module: `github.com/chain-lab/go-norn`
- `semantic_unification_from_llm_kg/`: Python semantic-unification pipeline.
  - Entry: `main.py` (`--mode sample` or `--mode all`)
  - Code: `src/`; tests: `tests/unit/`, `tests/contracts/`, `tests/golden/`
  - Orchestration: `src/pipeline/` (`run.py`, `run_sampling.py`, `run_initial.py`, `run_auto.py`, `run_domain_share.py`)
- `database/movie/`: Multi-engine movie schema scripts (PowerShell, Windows).

## Build, Test, and Development Commands

### Go (`blockchain/go-norn-main`)
```
go build ./cmd/norn              # node binary
go build -o ./bin/ipfs-chain ./cmd/ipfs-chain  # bridge CLI
go test ./...
```

### Python (`semantic_unification_from_llm_kg`)
```
uv sync                          # install dependencies (use uv, not pip)
uv run ruff check src tests      # lint
uv run mypy tests                # type-check (NOTE: only checks tests/, not src/)
uv run pytest --cov=src --cov-fail-under=80 -q  # tests with coverage gate
python main.py --mode sample     # sampling only (no IPFS/chain needed)
python main.py --mode all        # full pipeline (requires IPFS API + go-norn RPC)
```

## Critical Quirks

- **mypy scope**: `pyproject.toml` and pre-commit config restrict mypy to `tests/` only. The `--explicit-package-bases src` variant in older docs is stale; do not assume `src` is type-checked.
- **.env loading**: `src/configs/config.py` loads `.env` at import time. Any `src/` import will eagerly initialize env vars — do not assume lazy loading.
- **DatabasePluginRegistry**: New database drivers must be extended in `src/db/plugin_registry.py` and registered; driver logic hardcoded in pipelines will be rejected.
- **package = false**: The Python project is a script-style package (`pyproject.toml` `[tool.uv] package = false`). It is not installable in editable or wheel form.

## Coding Style & Naming Conventions
- Go: `gofmt`, lowercase package names, `_test.go` beside code.
- Python: 4-space indentation, PEP 8, type hints required, max line length 100.
- Ruff rules: `E, F, I, UP, B, C4, SIM` (E501 ignored); pre-commit auto-fixes.
- Engine-specific DB files: `movie_<engine>.*` (e.g., `movie_postgresql.sql`).

## Testing
- Add unit tests in `tests/unit/test_<module>_*.py`; contract tests in `tests/contracts/`.
- Minimum 3 edge cases per changed flow (invalid shape, empty value, unexpected type).
- Coverage gate: `--cov-fail-under=80` (baseline is higher; avoid regressions).
- `@pytest.mark.live` tests require live IPFS/chain/LLM; skipped by default.

## Commit & Pull Request Guidelines
- Format: `scope: imperative summary` (e.g., `pipeline: harden runtime guards`).
- Commands run must be reported: ruff, mypy, pytest.
- PRs must note changed paths, env/config impact, and sample CLI output for behavior changes.

## Security & Configuration Tips
- Never commit secrets; use local `.env` files only.
- Treat all external inputs (LLM/IPFS/DB responses) as untrusted; validate at integration boundaries.
- Avoid committing generated outputs, logs, or local binaries.
- `.env` is gitignored but loaded at startup; ensure `semantic_unification_from_llm_kg/.env` exists before running.
