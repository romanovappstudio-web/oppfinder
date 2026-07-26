# ProductProfile — oppfinder (v2, by Olga)
- product: oppfinder
- target_repo_or_scope: /Users/evgenijromanov/Desktop/Cursor/oppfinder
- coverage_estimate: 98%

## Changes vs v1
- Added PoC/dogfooding self-validation, including the requirement for a verifiable offer about oppfinder itself.
- Added the Step-1 ProductProfile review/escalation loop and the ProductProfile artifact schema/lifecycle.
- Added multi-repository scope disambiguation, documentation-source priority, and the research-only scope boundary.
- Corrected OpportunityReport evidence to cite both the output schema and the entity definition that specifies solution methods and required modifications.

## Capabilities
### Product capability profiling
- description: Builds a capability snapshot of a connected product repository so only pains the product can address are considered when evaluating opportunities.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", ProductProfile
- source_type: docs

### Configurable research briefs
- description: Accepts research boundaries including region or country, optional segment or industry, depth or limits, languages, and the product repository link.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 5. Вход и выход (черновик, уточним позже)", ResearchBrief input
- source_type: docs

### Multi-repository scope disambiguation
- description: When connected to multiple repositories or major product functionalities, asks the operator to select the repository or functionality to profile.
- evidence_ref: docs/superpowers/specs/2026-07-26-step1-product-profile.md — "## 2. Вход", multi-repository/multi-functionality rule
- source_type: docs

### Documentation-first product analysis
- description: Builds ProductProfile capabilities from a product documentation MCP server when available; otherwise prioritizes repository documentation and then code, with evidence required for every item.
- evidence_ref: docs/superpowers/specs/2026-07-26-step1-product-profile.md — "## 6. Правила агентов (кратко; полностью — в карточках)", Olga source-priority rule
- source_type: docs

### Regional source registry
- description: Maintains a reusable registry of professional forums and communities classified by country, region, domain, and language, then selects sources that match the brief.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", SourceRegistry → Source
- source_type: docs

### Source discovery and registry enrichment
- description: Uses a supplementary source-scout agent to find new sources and add them to the source registry.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", SourceScoutAgent
- source_type: docs

### Parallel opportunity scouting
- description: Runs multiple scout agents from different model families against selected sources to produce an initial set of opportunity hypotheses.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", ScoutAgent
- source_type: docs

### Evidence-backed structured hypotheses
- description: Represents each discovered opportunity as a structured hypothesis containing a target segment, scenario, problem, consequence, and supporting evidence.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", Hypothesis
- source_type: docs

### Independent concreteness validation
- description: Has an independent agent from another model family assess whether each hypothesis is sufficiently concrete; concrete hypotheses advance and insufficient ones are sent for deeper analysis.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", ConcretenessCheck
- source_type: docs

### Deep hypothesis analysis
- description: Investigates non-concrete hypotheses through other sources until they become concrete or are discarded.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", DeepAnalysisAgent
- source_type: docs

### Product-grounded solution fitting
- description: For each validated hypothesis, proposes a solution using product documentation and classifies the result as solvable without changes, solvable with a small modification, or not solvable.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", SolutionFit
- source_type: docs

### Opportunity report generation
- description: Produces a final offer as a table of hypotheses with evidence, verification method, quantitative metric, and product relevance; it also includes the solution method and required modification where applicable.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", OpportunityReport; and "## 5. Вход и выход (черновик, уточним позже)", OpportunityReport output
- source_type: docs

### Multi-agent workflow orchestration
- description: Coordinates agent assignment across model families, aggregates results, and resolves conflicts across the research workflow.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", Orchestrator
- source_type: docs

### Quantitatively verifiable offers
- description: Requires every reported hypothesis to include a clear verification method and a quantitative metric, ensuring the final offer can be tested.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 5. Вход и выход (черновик, уточним позже)", "Главный критерий приёмки"
- source_type: docs

### PoC dogfooding self-validation
- description: Validates the plugin by running the complete workflow against oppfinder's own repository; acceptance requires at least one verifiable offer about oppfinder itself with a segment, scenario, problem, consequence, verification method, and quantitative metric.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 6. PoC — критерии приёмки (dogfooding)", PoC-1 through PoC-5
- source_type: docs

### ProductProfile review and escalation loop
- description: Runs an Olga-to-Dimon accept/reject review loop for up to five iterations, tracks tokens each round, and escalates an unresolved profile to the operator, who can continue or fix the current version.
- evidence_ref: docs/superpowers/specs/2026-07-26-step1-product-profile.md — "## 5. Процесс" and "## 7. Критерии приёмки шага"
- source_type: docs

### ProductProfile artifact lifecycle
- description: Records a ProductProfile with capability evidence and run metadata, including accepted, escalated, or operator-fixed status plus rounds used and tokens spent.
- evidence_ref: docs/superpowers/specs/2026-07-26-step1-product-profile.md — "## 3. Выход — схема ProductProfile"
- source_type: docs

### Research-only product scope
- description: Focuses on pre-marketing opportunity research; marketing and customer acquisition are explicitly reserved for a separate future plugin.
- evidence_ref: README.md — "## Основной поток" and introductory scope boundary
- source_type: docs
