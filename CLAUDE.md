# CLAUDE.md

## Project

Fabric IQ ontology + Local MCP + LangGraph agent with eval (P5). Plan:
`wiki/learning/fabric/fabric-p5-iq-mcp-agent.md` in the workspace wiki (master:
`fabric-portfolio-plan.md`).

## Branching — develop-flow

- `feature/*` branches off `develop`; PRs merge into `develop`.
- `develop` → `main` by PR only — `main` is the review gate; wait for explicit
  approval before merging.
- Conventional Commits (`type(scope): summary`); no AI attribution in commits or PRs.

## Rules

- Python follows the workspace standard (`.claude/rules/python.md`): ruff
  format/lint, `mypy --strict`, Google-style docstrings; `src/` layout, pytest.
- Trial constraint: no Copilot/Data Agent/AI functions on trial capacity — the agent
  uses Fabric Local MCP + BYO LLMs (OpenRouter → Groq fallback). Document this
  honestly in the README.
- Never commit secrets — `.env` and API keys are gitignored.
- Evidence pack as you go: `docs/` notes, eval results, screenshots and a short
  recording. The trial workspace is ephemeral; the repo is the durable artifact.
