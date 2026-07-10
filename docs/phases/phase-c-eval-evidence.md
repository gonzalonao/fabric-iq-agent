# Phase C — Eval + evidence

**Status:** ⬜ not started
**Days:** D20–D21 (D21 = trial expiry — evidence capture cannot slip) ·
**Plan:** [P5 §Phase C](../fabric-p5-iq-mcp-agent.md) ·
**Requires:** Phase B ✅

## Outcome (done criteria)

- [ ] Golden set of 12–15 NL questions with expected answers/SQL committed; runner
      scores **answer correctness** and **tool-choice correctness**.
- [ ] Eval ≥ agreed baseline (set after run 1), **improved once**, delta documented —
      results table in the README.
- [ ] Evidence pack complete: demo recording (Claude Code via MCP + a LangGraph run),
      eval table, architecture diagram.
- [ ] Wiki notes `fabric-iq.md` **and** `langgraph.md` created; workspace TODO
      "Incluir langchain y/o langgraph en un proyecto" ticked.
- [ ] 📣 Portfolio entry live; **sprint-close checklist** run (this is the last
      project — D21 ends the trial).

## Decisions (made up front)

| Decision | Choice | Why |
|---|---|---|
| Golden-set shape | YAML: `id, question, expected_tool (sql/kql/ontology), expected_query_pattern (regex or key fragments), expected_answer (value + tolerance, or fact assertions), difficulty` | Machine-scorable without an LLM judge for correctness-of-numbers; tool choice is exact-match |
| Scoring | Answer correctness: numeric within tolerance / fact-assertions present; tool choice: expected vs executed; refusals: correct-refusal counts as pass on unanswerable items (include 2 such items) | Rewarding honest refusal is the point of cite-or-refuse |
| Baseline rule | Run 1 sets the baseline (no tuning before it — resist); **one** improvement iteration (prompt/tool-description/graph tweak), rerun, document the delta | "Set it after the first run, then improve once — document the delta" (plan). Eval-first discipline, in miniature, honestly |
| Runner | `src/iq_agent/eval/` + `pytest`-runnable + `python -m iq_agent.eval` CLI emitting a markdown results table | The README table is generated, not hand-typed — reproducibility claim holds |

## Steps

### C1 `[CLAUDE]` Golden set

- [ ] On `feature/eval`: write `eval/golden_set.yaml` — 12–15 questions over Gold
      (+ KQL/ontology items if Phase B wired them): easy lookups (monthly demand
      total), aggregates (renewables share June), comparisons (May vs June, YoY),
      superlatives (peak demand day, worst price hour), 2 multi-step, 2 unanswerable
      (data not present — expect refusal).
- [ ] Expected answers computed **from Gold directly** (Claude derives them via the
      MCP/SQL endpoint and records the verification query per item in the YAML) —
      the golden set must be right before it judges anything.

### C2 `[CLAUDE]` Runner

- [ ] `eval/run.py`: executes each item through the graph, captures answer +
      executed queries + chosen tool, scores per Decisions, emits
      `eval/results/<date>-run<N>.json` + a markdown table (overall %, by
      difficulty, tool-choice accuracy, refusal correctness).
- [ ] Unit-test the scorer itself (tolerances, regex matching, refusal detection).
- [ ] PR → merge.

### C3 `[YOU]` + `[CLAUDE]` Run 1 → baseline

- [ ] Run the eval end-to-end (mind free-tier rate limits — the runner's bounded
      retries and provider fallback get exercised here for real).
- [ ] Record the baseline table here and commit the results JSON:
      baseline = ______ % answers · ______ % tool choice.
- [ ] `[CLAUDE]` Failure analysis: bucket the misses (bad plan, wrong tool, right
      query wrong synthesis, golden-set error — fix those separately and rerun
      affected items only).

### C4 `[CLAUDE]` One improvement iteration (only one)

- [ ] Pick the highest-leverage bucket from C3; make **one** targeted change
      (system-prompt guidance, tool descriptions, plan-node examples, or an extra
      graph guard). State the hypothesis here before rerunning: ______
- [ ] Rerun; document the delta (baseline → final) in the README results table.
      Regressions count as findings, not embarrassments.

### C5 `[YOU]` + `[CLAUDE]` Evidence pack + README (capture before the trial dies)

- [ ] `[YOU]` Demo recording (60–90 s, silent, captions): Claude Code answering over
      MCP → the flagship LangGraph run with the cited SQL → the eval table.
      **Everything workspace-dependent gets captured today** — after D21 (+7-day
      grace) the items are gone.
- [ ] `[CLAUDE]` README overhaul per the portfolio standard: one-liner, badges
      (Fabric IQ, MCP, LangGraph, Python), Mermaid architecture (ontology → MCP →
      LangGraph agent → LLM fallback chain), the generated eval results table, the
      honest trial-constraint paragraph (no Data Agent/AI functions ⇒ the open MCP
      route — which is also what non-Microsoft stacks use in production), run
      instructions (`uv sync`, `.env`, eval CLI), links + LinkedIn/GitHub.
- [ ] Compress/link the recording; evidence into `docs/evidence/phase-c/`.

### C6 `[CLAUDE]` Wiki notes + TODO + drills

- [ ] `wiki/learning/fabric/fabric-iq.md`: ontology concepts + the over-a-semantic-
      model distinction, MCP landscape (local vs Core remote), gotchas, **written-out
      P5 drill answers**.
- [ ] `wiki/learning/langgraph.md`: state/nodes/edges mental model, when a graph
      beats a loop, the MCP-adapters pattern, fallback-chain design — written for a
      future you who forgot everything. (This closes the missing langchain/langgraph
      note.)
- [ ] Update the wiki learning index; tick the langgraph item in
      `../../TODO.md` (workspace TODO).
- [ ] `[YOU]` Run the P5 drills out loud, cold. Stumbled: ______

### C7 `[CLAUDE]` + `[YOU]` 📣 Portfolio + sprint close

- [ ] `[CLAUDE]` Create `../../portfolio/astro/src/content/projects/fabric-iq-agent.mdx`
      (+ Es mirror): the "agent over governed data, evaluated not vibes" narrative —
      eval table as the hero, MCP screenshot, architecture diagram.
- [ ] `[YOU]` Review, commit, deploy.
- [ ] **Sprint-close checklist** (D21 — the trial ends; run it even if something
      above slipped):
  - [ ] Every project's evidence pack committed (P1–P5); anything still only in a
        workspace gets captured **now**.
  - [ ] Capacity Metrics screenshots taken for the satellites too (P1 Phase G
        pattern) if time allows.
  - [ ] `[CLAUDE]` **CV realignment — the single post-D21 pass** (master-plan rule):
        update `../../jobsearch/CVs/Master` with all five projects' bullets,
        DP-700-shaped keywords; `[YOU]` confirm phrasing.
  - [ ] `[CLAUDE]` Master plan (`wiki/learning/fabric/fabric-portfolio-plan.md`):
        mark the sprint outcome per project (shipped / cut where), one honest
        retro paragraph.
  - [ ] All P5 phase files + phases README to final status; final commits pushed
        in all four repos.

## Gotchas & deviations

*(expected suspects: golden-set answer errors discovered mid-eval (fix set, rerun,
disclose); rate limits during eval runs — batch with pauses; recording size)*

## Session log

- 2026-07-10 — Guide written during repo prep. Nothing built yet.
