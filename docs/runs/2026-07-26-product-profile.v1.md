# ProductProfile — oppfinder (v1, by Olga)
- product: oppfinder
- target_repo_or_scope: /Users/evgenijromanov/Desktop/Cursor/oppfinder
- coverage_estimate: 95%

## Capabilities
### Product capability profiling
- description: Builds a capability snapshot of a connected product repository so only pains the product can address are considered when evaluating opportunities.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", ProductProfile
- source_type: docs

### Configurable research briefs
- description: Accepts research boundaries including region or country, optional segment or industry, depth or limits, languages, and the product repository link.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 5. Вход и выход (черновик, уточним позже)", ResearchBrief input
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
- description: Produces a final offer as a table of hypotheses with evidence, verification method, quantitative metric, product relevance, solution approach, and required modification where applicable.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 5. Вход и выход (черновик, уточним позже)", OpportunityReport output
- source_type: docs

### Multi-agent workflow orchestration
- description: Coordinates agent assignment across model families, aggregates results, and resolves conflicts across the research workflow.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 2. Пространство сущностей", Orchestrator
- source_type: docs

### Quantitatively verifiable offers
- description: Requires every reported hypothesis to include a clear verification method and a quantitative metric, ensuring the final offer can be tested.
- evidence_ref: docs/superpowers/specs/2026-07-26-oppfinder-architecture.md — "## 5. Вход и выход (черновик, уточним позже)", "Главный критерий приёмки"
- source_type: docs
