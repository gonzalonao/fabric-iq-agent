# Phase B — MCP wiring + LangGraph agent

**Status:** ⬜ not started
**Days:** D19–D20 · **Plan:** [P5 §Phase B](../fabric-p5-iq-mcp-agent.md) ·
**Requires:** Phase A ✅ (or its cut line consciously invoked)

## Outcome (done criteria)

- [ ] Fabric MCP server running locally; **Claude Code connected to it and answering
      questions against the lakehouse** — screenshot (the fastest possible win, and
      it's portfolio evidence on its own).
- [ ] LangGraph agent answers multi-step questions ("compare renewables share May vs
      June and flag anomalies") **with the executed query attached** to the answer.
- [ ] Trial constraint stated in the README: no Data Agent / AI functions on trial —
      this project demonstrates the open, vendor-neutral MCP route instead.

## Decisions (made up front)

| Decision | Choice | Why |
|---|---|---|
| MCP route | **Fabric MCP Server (local)** — Microsoft's open-source, subprocess-run server (Fabric API + OneLake data operations). Fallback: the remote **Fabric Core MCP** endpoint (`https://api.fabric.microsoft.com/v1/mcp/core`, preview) | Local = the plan's headline (open-source, trial-friendly, what a non-Microsoft stack would use). Docs entry point: `https://learn.microsoft.com/rest/api/fabric/articles/mcp-servers/what-is-fabric-mcp-server` — verify current install method at build time; this ecosystem moves monthly |
| Auth | Entra user auth via `az login` + on-demand tokens (`az account get-access-token --resource https://api.fabric.microsoft.com`) | No SPN on this tenant (Day-0); user-delegated tokens are the honest trial-grade answer — the MCP still respects Fabric permissions, which is a drill point |
| Agent stack | Python 3.12, `langgraph`, `langchain-mcp-adapters`, house rules (`src/` layout, `mypy --strict`, ruff, pytest, pinned deps via `uv`) | Workspace standard; closes the langchain/langgraph TODO |
| Graph shape | `plan → tool_call → grounded_answer` with a conditional edge back to `tool_call` (max 3 iterations), typed `AgentState` | Small enough to explain cold, real enough to be LangGraph (state + conditional edges — the drill) |
| Grounding contract | **Cite-or-refuse** (BOE RAG habit): every answer carries the executed SQL/KQL/tool call; no tool result ⇒ explicit refusal, never a guess | The signature discipline that differentiates the portfolio |
| LLM chain | OpenRouter → Groq fallback, model ids via env vars, **bounded retries + per-call timeout, circuit-break to the next provider** — never retry-loop a free tier | Known failure mode: OpenRouter `:free` soft-rate-limits can induce infinite retry loops (jobsearch-local finding). Groq context caps also apply — keep prompts lean |

## Steps

### B1 `[YOU]` Learn first (~1 h, timeboxed)

- [ ] Fabric MCP overview (both servers — know which is which):
      `https://learn.microsoft.com/rest/api/fabric/articles/mcp-servers/what-is-fabric-mcp-server`
- [ ] MCP fundamentals refresher (tools/resources/transport) — enough to give the
      "MCP in one minute" drill answer.
- [ ] LangGraph quickstart — state, nodes, edges, conditional edges:
      `https://langchain-ai.github.io/langgraph/`

### B2 `[YOU]` + `[CLAUDE]` Fabric MCP up + Claude Code smoke test

- [ ] `[CLAUDE]` Find the current install method for the local Fabric MCP server
      (WebSearch/docs — record exact commands here: ______), install it, and register
      it with Claude Code (`claude mcp add fabric -- <command>`).
- [ ] `[YOU]` `az login` with the trial account first.
- [ ] `[YOU]` In Claude Code, ask against the platform: *"List the tables in the
      gold schema of lh_energy and show 5 rows of fact_demand_daily"* — **screenshot
      the working answer.** This is the fastest-win evidence; capture it before
      building anything.
- [ ] Note the exposed tool names/signatures in `docs/mcp-tools.md` `[CLAUDE]` —
      the agent's tool layer binds to these.

### B2.5 `[CLAUDE]` 🎓 Understanding check — MCP

- [ ] Quiz (`AskUserQuestion`): MCP in one minute (tools, resources, transport;
      client vs server); why a *local* MCP server still respects Fabric auth (it
      calls Fabric APIs with *your* delegated token — it widens access for agents,
      not permissions); local vs remote Core MCP; what `langchain-mcp-adapters`
      actually does (MCP tools → LangChain tool objects).
- [ ] Record weak spots for the Phase C drills.

### B3 `[CLAUDE]` Project scaffold

- [ ] On `feature/agent-scaffold`: `pyproject.toml` (uv, pinned), `src/iq_agent/`
      (`config.py` — env-driven settings; `llm.py` — fallback chain per Decisions;
      `tools.py` — MCP adapter wiring; `graph.py` — LangGraph definition;
      `run.py` — CLI entry), `tests/` mirroring, `.env.example` (OpenRouter/Groq
      keys, model ids). Ruff + mypy-strict green. PR → merge.

### B4 `[CLAUDE]` The graph

- [ ] Typed `AgentState`: question, plan, tool calls+results (each result retains
      the exact query text), answer, citations.
- [ ] Nodes per Decisions: `plan` (decompose; pick tool: SQL endpoint / KQL /
      ontology lookup), `tool_call` (execute via MCP; append result), `answer`
      (grounded synthesis; cite-or-refuse). Conditional edge `tool_call → tool_call`
      until plan satisfied or 3 iterations.
- [ ] Unit tests: graph wiring, refusal path (no tool result ⇒ refusal), citation
      presence, fallback chain (mock providers; assert bounded retries + provider
      switch — regression-proof the infinite-loop failure mode).

### B5 `[YOU]` + `[CLAUDE]` End-to-end runs

- [ ] `[YOU]` `.env` from `.env.example` (keys never committed).
- [ ] Run the flagship question: *"Compare renewables share May vs June 2026 and
      flag anomalies"* — verify the answer, its numbers vs Gold, and that the
      executed SQL is attached. Screenshot terminal output.
- [ ] Two more multi-step questions (one KQL-flavored if P2 tables are reachable, one
      ontology-definition lookup if Phase A shipped). Fix what breaks; keep gotchas.
- [ ] Commit (`feat(agent): langgraph agent over fabric mcp`).

### B6 `[CLAUDE]` 🎓 Understanding check — LangGraph + close

- [ ] Quiz (`AskUserQuestion`): LangGraph state/nodes/edges vs a plain agent loop
      (what the graph buys: explicit control flow, checkpointing, bounded
      iteration); where the cite-or-refuse contract is enforced; fallback-chain +
      circuit-breaker rationale for free-tier LLMs.
- [ ] Evidence into `docs/evidence/phase-b/`; tick done-criteria, Status ✅, session
      log. 📣 **Portfolio (capture, not publish):** the Claude-Code-over-MCP
      screenshot + the flagship-question terminal run are Phase C's demo assets.

## Gotchas & deviations

*(expected suspects: MCP server install method drift — record what actually worked;
token expiry mid-session (~60–90 min) → re-auth flow; tool schemas differing from
docs; Groq context caps on long tool results — truncate before synthesis)*

## Session log

- 2026-07-10 — Guide written during repo prep. Nothing built yet.
