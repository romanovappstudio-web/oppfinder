# Review 1 — ProductProfile v1 (by Dimon)
- verdict: rejected
- coverage_check: ~85-86% of independently-established key functionality (11 core entities + main verifiability criterion are covered; the entire PoC/dogfooding acceptance-criteria block and the entire Step‑1 process spec — review loop, round cap, escalation, ProductProfile status/rounds/tokens fields — are missing). Below the >90% bar.

## Key functionality (independently established)

Established from `README.md`, `docs/superpowers/specs/2026-07-26-oppfinder-architecture.md`, and `docs/superpowers/specs/2026-07-26-step1-product-profile.md` (both spec files, per instructions), before reading the profile.

1. **ProductProfile** — capability snapshot of the connected product repo; used to filter out pains the product can't address (architecture.md §2).
2. **ResearchBrief** — input scope: region/country, segment/industry (opt.), depth/limits, language(s), product repo link (architecture.md §2, §5).
3. **SourceRegistry → Source** — reusable, region/domain/language-tagged directory of forums/communities (architecture.md §2).
4. **ScoutAgent (×N, parallel, cross-family)** — parses selected sources per brief, produces initial hypothesis list (architecture.md §2, §3 diagram).
5. **SourceScoutAgent** — finds new sources and enriches SourceRegistry (architecture.md §2).
6. **Hypothesis** — atomic unit `{segment, scenario, problem, consequence, evidence[]}` (architecture.md §2).
7. **ConcretenessCheck** — independent cross-family agent judges concreteness; concrete → proceeds, non-concrete → deep analysis (architecture.md §2, §4 flow).
8. **DeepAnalysisAgent** — digs into non-concrete hypotheses via other sources until concrete or discarded (architecture.md §2).
9. **SolutionFit** — grounds each validated hypothesis in product docs, three outcomes: no changes / small modification (+`RequiredModification`) / not solvable (architecture.md §2, §4).
10. **OpportunityReport** — final table: `segment | scenario | problem | consequence | evidence | verification_method | metric | relevance_to_product`, plus (per §2's entity description) solution method and required modification where relevant (architecture.md §2, §5).
11. **Orchestrator** — coordinates agent assignment across families, aggregates results, resolves conflicts (architecture.md §2); per step1 spec also runs the accept/reject loop, counts rounds/tokens, and escalates to the operator (step1-product-profile.md §4-5).
12. **Main verifiability criterion** — every hypothesis in the offer must have a clear verification method + quantitative metric (architecture.md §5).
13. **PoC / dogfooding acceptance criteria** — plugin must prove itself on its own repo: PoC‑1..PoC‑5, culminating in ≥1 verifiable offer about `oppfinder` itself with segment/scenario/problem/consequence/verification+metric (architecture.md §6; also its own dedicated section in `README.md` "## PoC (dogfooding)").
14. **Step‑1 ProductProfile build/review process** — Olga builds v1 → Dimon reviews against 3 criteria → accept or reject-with-notes → up to 5 Olga↔Dimon rounds → on 5th unresolved round, escalate to operator with tokens spent + current profile → operator chooses "continue" or "fix current" (`operator_fixed`) (step1-product-profile.md §5, §7).
15. **ProductProfile/Capability schema & lifecycle** — `status: accepted|escalated|operator_fixed`, `rounds_used`, `tokens_spent` tracked per run; `Capability{name, description, evidence_ref, source_type: mcp_docs|docs|code}` (step1-product-profile.md §3).
16. **Multi-repo/multi-functionality disambiguation** — if the plugin is attached to several repos or several large functionalities, it asks the operator which scope to build the profile for (step1-product-profile.md §2).
17. **Source-priority rule for Olga** — prefer product's MCP docs server if one exists, else docs then code (step1-product-profile.md §6, also olga-the-analyst.md).
18. **Scope boundary** — this plugin covers research only; marketing/outreach is explicitly out of scope, to be a separate plugin later (README.md, architecture.md §1).

Items 1–12 correspond 1:1 to the architecture.md entity table + its main output criterion. Items 13–18 come from architecture.md §6 and the full step1-product-profile.md spec, which the instructions explicitly flagged as part of the reference set ("especially docs/superpowers/specs/*.md").

## Findings per criterion

### Criterion 1 — module attachment
Pass, structurally. All 12 capability items in the profile carry a specific `evidence_ref` (file + section heading + anchor term) rather than a vague pointer, and `source_type: docs` is consistent with the fact that `src/` is currently empty (design stage, no code to cite — correctly not fabricated as `code`/`mcp_docs`).

One weak spot: **"Opportunity report generation"**'s `evidence_ref` cites only `## 5. Вход и выход` / "OpportunityReport output", but part of its own description ("solution approach, and required modification where applicable") is not actually attachable to that section — see Criterion 2.

### Criterion 2 — reference truthfulness
Verified all 12 `evidence_ref`s by opening `docs/superpowers/specs/2026-07-26-oppfinder-architecture.md` and checking the cited heading/anchor against the claimed description.

- Product capability profiling → §2 ProductProfile row: **match**.
- Configurable research briefs → §2/§5 ResearchBrief: **match**.
- Regional source registry → §2 SourceRegistry→Source row: **match**.
- Source discovery and registry enrichment → §2 SourceScoutAgent row: **match**.
- Parallel opportunity scouting → §2 ScoutAgent row: **match** ("несколько скаутов работают параллельно на разных семействах").
- Evidence-backed structured hypotheses → §2 Hypothesis row: **match**.
- Independent concreteness validation → §2 ConcretenessCheck row: **match**.
- Deep hypothesis analysis → §2 DeepAnalysisAgent row: **match**.
- Product-grounded solution fitting → §2 SolutionFit row: **match**, three outcomes correctly represented.
- Opportunity report generation → §5 OpportunityReport output: **partial mismatch**. Line 84-85 of architecture.md ("Выход (OpportunityReport)") lists only `segment | scenario | problem | consequence | evidence (ссылки) | verification_method | metric | relevance_to_product` — it does **not** mention "solution approach" or "required modification" as output columns. Those two facts actually live in §2's OpportunityReport entity row ("таблица гипотез со способом решения и, где нужно, требуемой доработкой"), which the profile did not cite. The description is factually true of the product, but the cited `evidence_ref` location does not fully substantiate it as written — this is an imprecise/overstated citation.
- Multi-agent workflow orchestration → §2 Orchestrator row: **match** for what's claimed, but the claim itself is narrower than the product's actual Orchestrator responsibilities (round/token accounting, escalation) documented elsewhere — see Criterion 3.
- Quantitatively verifiable offers → §5 "Главный критерий приёмки": **match**, line 87 verified verbatim.

No broken file paths or non-existent anchors found. 11/12 items are fully accurate; 1/12 has a citation that only partially supports its own description.

### Criterion 3 — coverage >90%
Covered from my reference list: items 1–10, 12 (11/18 ≈ 61% by raw count, but items 1-12 are the "core" entities/criterion at the same granularity Olga used, so coverage should be judged against that tier plus the two additional major blocks below).

**Missing, material:**
1. **PoC / dogfooding acceptance criteria (item 13)** — architecture.md §6 (PoC‑1 through PoC‑5) is an entire dedicated section, and `README.md` gives dogfooding its own top-level heading ("## PoC (dogfooding)"). This is not a minor nuance — it's the product's self-validation requirement and arguably the single most distinctive capability (the plugin must produce a verifiable offer about itself). Olga already treated one single line from §5 ("Главный критерий приёмки") as capability-worthy ("Quantitatively verifiable offers"); by the same standard, §6's PoC criteria deserved a capability item and got none.
2. **Step‑1 ProductProfile build/review process (items 14–16)** — `docs/superpowers/specs/2026-07-26-step1-product-profile.md` is entirely un-cited by the profile. This document specifies: the Olga↔Dimon accept/reject loop, the 5-round cap, operator escalation with token/round accounting, the `status`/`rounds_used`/`tokens_spent` fields of `ProductProfile` itself, and the multi-repo/multi-functionality operator disambiguation step. This is a fully-specified, functionally important mechanism of the product (structurally analogous to `ConcretenessCheck`, which the profile did include as a capability) and it is completely absent.
3. **Source-priority rule / scope boundary (items 17–18)** — minor by comparison; would not by themselves cause rejection, but are easy additions.

Given items 1 and 2 above are each substantial, clearly-documented, and easily citable, coverage falls meaningfully short of the >90% bar (rough estimate ~85%).

## Notes to analyst (if rejected)

1. Add a capability item for **PoC / dogfooding self-validation**, citing `docs/superpowers/specs/2026-07-26-oppfinder-architecture.md` — `## 6. PoC — критерии приёмки (dogfooding)` (PoC‑1..PoC‑5), and optionally cross-reference `README.md`'s `## PoC (dogfooding)` section. Description should capture: plugin connects to its own repo and the flow must yield ≥1 verifiable offer about itself with segment/scenario/problem/consequence/verification method+metric.
2. Add a capability item for the **Step‑1 ProductProfile review/escalation loop**, citing `docs/superpowers/specs/2026-07-26-step1-product-profile.md` — `## 5. Процесс` and `## 7. Критерии приёмки шага`. Description should capture: Olga↔Dimon accept/reject loop capped at 5 rounds, per-round token/round tracking, escalation to the operator with "continue" vs. "fix current" (`operator_fixed`) options.
3. Add a capability item (or fold into #2) for the **ProductProfile artifact's own schema/lifecycle** (`status`, `rounds_used`, `tokens_spent`, `Capability.source_type` enum), citing `docs/superpowers/specs/2026-07-26-step1-product-profile.md` — `## 3. Выход — схема ProductProfile`.
4. Fix the **"Opportunity report generation"** `evidence_ref`: cite `## 2. Пространство сущностей` (OpportunityReport row) in addition to/instead of `## 5. Вход и выход`, since the "solution approach, and required modification where applicable" part of the description is only supported by §2, not by §5's output schema.
5. Optional (nice-to-have, not blocking): a small item or note covering the **multi-repo/multi-functionality operator disambiguation step** (step1-product-profile.md §2) and the **MCP-docs-first source-priority rule** for Olga (step1-product-profile.md §6) would round out coverage further.
6. When re-submitting, please note explicitly which of the above were added/changed, per your own DoD.
