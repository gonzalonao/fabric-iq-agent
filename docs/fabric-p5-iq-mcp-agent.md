# P5 — `fabric-iq-agent` — IQ ontology + Local MCP + LangGraph (D19–D21)

Last updated: 2026-07-10 · Part of [[fabric-portfolio-plan]] · Repo: `fabric-iq-agent`

**Goal:** the AI satellite. Ground an agent in the P1 platform the way Microsoft now
prescribes: a **Fabric IQ ontology** (the shared business-context layer, GA at Build 2026)
over the energy Gold layer, exposed through the open-source **Fabric Local MCP** server
(GA — and usable on trial capacity, unlike Data Agent/AI functions) to a **LangGraph**
agent with a BYO-LLM fallback chain (OpenRouter → Groq, the BOE RAG pattern). Evaluated,
not vibes: a small golden set with measured accuracy — the eval-driven signature that
differentiates the whole portfolio. Also closes the workspace TODO "Incluir langchain y/o
langgraph en un proyecto".

**Minimum shippable (cut line):** MCP + LangGraph agent + eval without the ontology (if
IQ preview is region-blocked): still a complete "agent over governed data" story.

## Phase A — Ontology (D19)

- Verify IQ Ontology (preview) availability in the capacity region (day-0 check;
  fallback above).
- Create the ontology item — generate from the P1 Gold semantic model where supported —
  and model the domain: entities (Indicator, Technology, Region, Day), properties,
  relationships, business definitions ("renewables share", "peak demand", "deviation").
- `docs/ontology.md`: what an ontology adds **over** a semantic model (business
  vocabulary + relationships + rules that ground *any* agent, MCP-consumable, cross-model)
  — this distinction is the interview question.
- **Done:** ontology bound to live data; definitions queryable.

## Phase B — MCP wiring + agent (D19–D20)

- Fabric Local MCP server running locally; smoke-test by connecting Claude Code to it and
  asking questions against the lakehouse (fastest possible win, screenshot it).
- LangGraph agent (Python 3.12, strict typing, pytest — house rules): MCP tools via
  `langchain-mcp-adapters`; graph = plan → tool-call (SQL endpoint / KQL / ontology
  lookup) → grounded answer with the source query attached (cite-or-refuse habit carried
  over from BOE RAG); LLM layer = OpenRouter→Groq fallback chain, model via env var.
- Trial constraint stated in README: Fabric Data Agent + AI functions are unavailable on
  trial capacity — this project demonstrates the open, vendor-neutral route (MCP) instead,
  which is also what non-Microsoft agent stacks would use in production.
- **Done:** agent answers multi-step questions ("compare renewables share May vs June and
  flag anomalies") with the executed query visible.

## Phase C — Eval + evidence (D20–D21)

- Golden set: 12–15 NL questions with expected answers/SQL over Gold; runner scores
  answer correctness + tool-choice correctness; results table in README (the same
  eval-first discipline as BOE RAG, in miniature).
- Evidence pack: demo recording (Claude Code via MCP + LangGraph run), eval table,
  architecture diagram (ontology → MCP → agent → LLM chain).
- Wiki notes: create [[fabric-iq]] and [[langgraph]] (the latter doubles as the missing
  langchain/langgraph learning note). Tick the TODO.
- **Done criteria (project):** eval ≥ agreed baseline on the golden set (set it after the
  first run, then improve once — document the delta), all evidence committed.

## Interview drills

Ontology vs semantic model vs plain schema — what each grounds and for whom; why agents
hallucinate without shared context and what IQ changes; MCP in one minute (tools,
resources, transport) and why local MCP still respects Fabric auth; LangGraph
state/graph/edges vs a plain agent loop; how you'd eval an agent (golden set, tool-choice
accuracy, faithfulness) and why "it seems right" doesn't ship; fallback-chain + circuit
breaker rationale for free-tier LLMs.
