# MarkItDown — Project CLAUDE.md

This file layers on top of `~/.claude/CLAUDE.md`. Rules here take precedence where they conflict.

---

## What This Repo Is

Microsoft OSS upstream project (`github.com/microsoft/markitdown`). A Python utility that converts files to Markdown for use with LLMs. This is a local clone used for homelab integration work — primarily shipping `packages/markitdown-mcp` as an MCP server to the homelab cluster.

**Do not break upstream API compatibility** when making local changes. Keep changes minimal and focused so they can be upstreamed or cleanly rebased.

---

## Package Layout

```
packages/
  markitdown/           # Core library — converters, CLI
  markitdown-mcp/       # MCP server (homelab deployment target)
  markitdown-ocr/       # OCR extension (Azure Doc Intelligence / local OCR)
  markitdown-sample-plugin/  # Plugin authoring example
```

Each package is independently installable via pip/hatch. Most homelab work touches `markitdown-mcp` only.

---

## Toolchain

| Tool | Purpose | Command |
|------|---------|---------|
| `hatch` | Build, test, environments | `pipx install hatch` |
| `black` | Code formatter (enforced by pre-commit) | `black <file>` |
| `pre-commit` | Lint gate | `pre-commit run --all-files` |

**Always use hatch for tests — never call pytest directly.**

```bash
# Run tests for the core library
cd packages/markitdown && hatch test

# Run tests for a specific package
cd packages/<package-name> && hatch test

# Type-check
cd packages/markitdown && hatch run types:check
```

---

## Dev Environment Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e 'packages/markitdown[all]'
pip install -e 'packages/markitdown-mcp'
pre-commit install
```

Or with `uv`:

```bash
uv venv --python=3.12 .venv
source .venv/bin/activate
uv pip install -e 'packages/markitdown[all]'
```

---

## Python Conventions

- **Python 3.10+ required** — no 3.9-era syntax or backports.
- Type hints on all public functions and methods.
- `snake_case` for all identifiers; `PascalCase` for classes.
- Format with `black` before committing — pre-commit enforces this.
- New converters go under `packages/markitdown/src/markitdown/converters/` and must extend `_base_converter.py`.
- New optional dependencies belong in `pyproject.toml` as a named extra, not in `[all]` unless they are broadly useful.

---

## CI/CD — Overrides Global Rule

This repo uses its own upstream GitHub Actions workflows (`tests.yml`, `pre-commit.yml`). **Do not apply the managed-pipelines pattern** — this is not a homelab repo and those reusable workflows are not available here.

---

## Docker — Overrides Global Rule

The upstream Dockerfiles use `python:3.13-slim-bullseye` (not Chainguard). Do not replace the base image when making changes intended to be upstreamed. For homelab-specific container builds of `markitdown-mcp`, use Chainguard per the global rule, but keep those Dockerfiles in `homelab-platform` (not here).

---

## Session Start — Overrides Global Rule

The `./scripts/session-start.sh` script does not exist here. Use the manual fallback from the global CLAUDE.md. The 2nd-brain knowledge base check still applies.

---

## Relevant Memory

- `markitdown-mcp` is deployed to the homelab cluster via PR #59 in `homelab-platform`. Post-merge token wiring is pending.
- Self-hosted runner DNS flake (issue #72 in `homelab-platform`) may affect CI if the deploy pipeline is re-run.
