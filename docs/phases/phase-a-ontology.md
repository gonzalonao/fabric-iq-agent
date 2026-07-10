# Phase A — Ontology

**Status:** ⬜ not started
**Days:** D19 (≈ 2026-07-29) · **Plan:** [P5 §Phase A](../fabric-p5-iq-mcp-agent.md) ·
**Requires:** P1 ✅ (Gold + `sm_energy` are what gets grounded); P2 optional but
enriches (KQL/Eventhouse as a second tool surface)

## Outcome (done criteria)

- [ ] Ontology `ont_energy` bound to live data: entity types verified, keys set,
      relationships configured, business definitions in place.
- [ ] `docs/ontology.md` answers **the** interview question: what an ontology adds
      *over* a semantic model.
- [ ] Cut line honored: if the ontology is blocked > 2 h, proceed to Phase B without
      it (documented) — MCP + agent + eval is still a complete story.

## Decisions (made up front — revisit only with a reason)

| Decision | Choice | Why |
|---|---|---|
| Home workspace | `ws-energy-dev` (the energy workspace), **not** a new one | The ontology binds `sm_energy`/`lh_energy` — data gravity wins. Its item definition will Git-sync to the *energy* repo's `/fabric`; this repo holds the agent code and docs. Cross-repo note in both READMEs |
| Creation route | **Generate from semantic model** (`sm_energy` → *Generate Ontology* ribbon button), then verify/extend manually | Fastest credible path, and comparing what generation got right vs wrong is itself portfolio material |
| Naming | `ont_energy` — letters/numbers/underscores only (no dashes/spaces: item-name constraint) | Documented constraint from the tutorial |
| Entity model | From Gold dims/facts: `Indicator`, `Technology`, `Day` (from `dim_date`), fact-events for demand/generation/price; rename generated table-names to business names | Business vocabulary is the point — `dimtechnology` is a table, `Technology` is a concept |
| Business definitions | "renewables share", "peak demand", "deviation" captured as property/entity descriptions in the ontology **and** mirrored in `docs/ontology.md` | Definitions are what ground an agent; the mirror survives the trial |

## Steps

### A1 `[YOU]` Learn first (~1 h, timeboxed)

- [ ] Fabric IQ + ontology overview:
      `https://learn.microsoft.com/fabric/iq/overview` and
      `https://learn.microsoft.com/fabric/iq/ontology/overview`
- [ ] Generation from a semantic model (what carries over, what doesn't):
      `https://learn.microsoft.com/fabric/iq/ontology/concepts-generate`
- [ ] The create tutorial — skim both pivots (semantic-model and OneLake) so the
      manual-binding fallback is familiar:
      `https://learn.microsoft.com/fabric/iq/ontology/tutorial-1-create-ontology`

### A1.5 `[CLAUDE]` 🎓 Understanding check — ontology vs semantic model

- [ ] Quiz (`AskUserQuestion`): semantic model vs ontology vs plain schema — what
      each grounds and for whom (BI visuals vs *any* agent/consumer); what an entity
      type key is and why `factsales`-style events needed one added by hand in the
      tutorial; how relationships bind to mapping tables; why agents hallucinate
      without shared context and what IQ changes.
- [ ] Diagram: Gold tables → `sm_energy` → generated ontology (entities/relationships
      layer) → MCP → agent. Refine as the build progresses.
- [ ] Record weak spots for the Phase C drills.

### A2 `[YOU]` Generate the ontology

- [ ] Day-0 check said Ontology (preview) ✓ North Europe — confirm empirically now:
      `ws-energy-dev` → open `sm_energy` → ribbon → **Generate Ontology** →
      workspace `ws-energy-dev`, name `ont_energy` → **Create**.
- [ ] If generation is missing/fails: fall back to manual creation (**+ New item →
      Ontology (preview)**) binding lakehouse tables directly (tutorial's OneLake
      pivot). > 2 h blocked ⇒ invoke the cut line, log it, go to Phase B.
- [ ] Screenshot the generated starting state before touching anything.

### A3 `[YOU]` Verify and shape the model

- [ ] **Entity types:** rename generated table-names to business names (per
      Decisions; *View Entity Type details → ⋯ → Rename*). Watch for reserved-word
      conflicts (the tutorial hit `PRODUCT`; check the GQL reserved list if a rename
      errors).
- [ ] **Keys:** verify each entity type key; fact-derived event entities likely need
      one defined by hand (*Define entity type key*).
- [ ] **Relationships:** configure each (mapping table + matched key columns) —
      demand/generation/price events → `Day`/`Indicator`/`Technology`. Verify against
      the actual Gold column names.
- [ ] **Definitions:** add descriptions for "renewables share" (definition +
      which technologies count), "peak demand", "deviation" (the canonical P2
      formula) on the relevant entities/properties.
- [ ] Verify data binds live: use the ontology's explore/query surface to pull a few
      instances (e.g. Technology entities) — screenshot.
- [ ] Commit whatever Git-syncs (energy repo — note the commit hash here: ______).

### A4 `[CLAUDE]` The distinction doc

- [ ] Write `docs/ontology.md` (this repo): what the ontology adds over `sm_energy`
      (business vocabulary + typed relationships + definitions, MCP-consumable,
      cross-model, consumer-agnostic); what generation got right vs what needed hand
      work (from A2/A3 observations); the three business definitions verbatim; honest
      preview limitations encountered.
- [ ] Commit (`docs(ontology): ontology vs semantic model write-up`).

### A5 `[CLAUDE]` Close + evidence

- [ ] Evidence into `docs/evidence/phase-a/` (generated vs shaped states, entity
      detail, relationship config, live query); tick done-criteria, Status ✅,
      session log (record: generated-vs-manual route, cut line invoked or not).

## Gotchas & deviations

*(expected suspects: Generate Ontology button missing on Direct Lake models — may need
the SQL-endpoint default model or manual route; reserved-word renames; key definition
on wide fact tables; ontology item not Git-syncable)*

## Session log

- 2026-07-10 — Guide written during repo prep (P5 planning session). Nothing built yet.
