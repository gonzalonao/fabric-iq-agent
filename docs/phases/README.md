# Phase execution guides

One file per P5 phase (see [fabric-p5-iq-mcp-agent.md](../fabric-p5-iq-mcp-agent.md)).
Each file is the **single source of truth for that phase**: the exact steps to follow,
who does each one, what has been done, and what went wrong. A fresh Claude session
should be able to resume work from these files alone.

P5 is the sprint's tail (D19–D21, D21 = trial expiry): **the cut lines inside each
phase are load-bearing** — if anything slips, cut here, never from what's already
shipped. The eval (Phase C) is the differentiator; protect it over polish elsewhere.

## Conventions

- **`[YOU]`** — manual steps Gonzalo performs (Fabric portal, terminal, screenshots).
- **`[CLAUDE]`** — steps Claude performs locally (code, repo files, git, docs).
- **📣 Portfolio** — a checkpoint to add/update the portfolio entry at
  `../../portfolio/astro` (`src/content/projects/fabric-iq-agent.mdx`).
- **🎓 Learning** — a checkpoint where Claude actively checks understanding (quiz,
  diagram, authoritative sources) before the work builds on a new concept.
- Steps are numbered `A1, A2, …` per phase and ordered — do them top to bottom.
- Checkboxes track progress; Claude keeps them, the status line, and the session log
  updated.
- The `Status` line: `⬜ not started · 🔄 in progress (at step X) · ✅ done`.
- **Session log** at the bottom: one dated line per session; deviations also land under
  *Gotchas & deviations*.
- To resume in a new session, tell Claude:
  *"Read docs/phases/phase-<x>.md — we're at step <n>."*

## Files

| Phase | File | Days | Status |
|---|---|---|---|
| A — Ontology | [phase-a-ontology.md](phase-a-ontology.md) | D19 | ⬜ |
| B — MCP wiring + agent | [phase-b-mcp-agent.md](phase-b-mcp-agent.md) | D19–D20 | ⬜ |
| C — Eval + evidence | [phase-c-eval-evidence.md](phase-c-eval-evidence.md) | D20–D21 | ⬜ |
