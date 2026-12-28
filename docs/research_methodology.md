# Research Methodology (Working Draft)

**Status:** Planning document. Architecture, ontology schema, metrics, and dataset protocol remain to be finalized after the baseline audit and literature review.

## 1. Research design

Use a controlled comparative study with the Phase I adaptive RAG system as the principal baseline. Evaluate policy-context changes and retrieval changes independently before testing their combination.

All compared systems should use the same query splits, underlying language model settings, corpus version, and evaluation conditions wherever applicable.

## 2. System conditions

| ID | Policy context | Retrieval behaviour | Purpose |
|---|---|---|---|
| B0 | Original Phase I features | Original Phase I strategies/retrieval | Baseline |
| E1 | Original + ontology entity features | Phase I retrieval | Isolate entity-context contribution |
| E2 | Original + ontology relation features | Phase I retrieval | Isolate relation-context contribution |
| E3 | Original + entity + relation features | Phase I retrieval | Test combined ontology context |
| E4 | Original context (or a controlled policy) | Ontology-guided/hybrid retrieval on retrieval paths | Isolate retrieval contribution |
| E5 | Ontology-aware context | Ontology-guided/hybrid retrieval | Test combined design |

The final experiment matrix may be simplified if a condition cannot be implemented or controlled fairly. Any change must be documented before evaluation.

## 3. Candidate workflow

1. Receive a user query.
2. Extract candidate entities, concepts, and relations.
3. Link extracted concepts to ontology nodes and relations to ontology predicates.
4. Compute ontology-derived features, including coverage and connectivity measures.
5. Construct the contextual vector using either Phase I features alone or Phase I plus ontology features, depending on the experiment.
6. Let LinUCB select one of the existing strategies.
7. Execute the selected strategy:
   - **Direct:** generate an answer without corpus or ontology retrieval.
   - **Retrieve:** retrieve textual evidence; in ontology-enabled retrieval conditions, supplement or guide retrieval with relevant graph evidence.
   - **Decompose:** generate subquestions and retrieve evidence for each; the exact graph/text routing policy must be finalized and evaluated.
8. Generate the answer from the permitted evidence for that condition.
9. Evaluate the answer and record latency/cost and evidence metadata.
10. Update the bandit only during training or explicitly designated online-learning evaluation—not in a way that leaks held-out labels or future information.

## 4. Ontology design decisions still open

Before implementation, specify:
- domain and scope;
- ontology source (existing ontology, manually curated ontology, or a documented hybrid);
- entity and relation schema;
- node and edge identifiers and provenance;
- entity-linking and relation-mapping method;
- treatment of synonyms, ambiguity, and missing concepts;
- path-search limits and relevance filtering;
- versioning and update policy;
- ontology coverage measurement.

Do not assume a graph database is required. Select the representation and storage only after the ontology and query operations are clear.

## 5. Dataset and evaluation protocol

### Dataset audit
- Verify that each query matches its reference answer and available corpus evidence.
- Preserve category labels, but audit whether labels reflect actual reasoning requirements.
- Identify ambiguous, unanswerable, out-of-ontology, and corpus-mismatch cases.
- Keep a record of exclusions and their reasons.

### Data splitting
Create fixed training/development/test partitions before tuning. Use a held-out test set that is not used for LinUCB updates, threshold selection, feature design, or prompt iteration. If online adaptation is studied, define a separate protocol and report it separately.

### Repeated runs
Run multiple random seeds where applicable. Report mean and variability, not only the best run. Use paired comparisons on the same held-out queries and suitable statistical tests with effect sizes and confidence intervals.

## 6. Metrics

Report distinct dimensions rather than collapsing everything into one reward:

- **Answer correctness:** task-appropriate exact match/F1 where suitable, plus human assessment for correctness and completeness.
- **Faithfulness/evidence support:** claim-level support against the evidence actually supplied to the generator; validate automated metrics against human judgments.
- **Retrieval quality:** precision/recall or ranking metrics against independently annotated relevant evidence, where feasible.
- **Strategy selection:** action distribution and strategy appropriateness under a documented annotation rubric.
- **Latency and cost:** end-to-end and component-level latency, token/API cost, and ontology lookup overhead.
- **Bandit reward:** report separately, with a common, action-independent definition for cross-system comparison where possible.

The Phase I reward is action-dependent. It must be audited before it is reused as the principal comparison metric.

## 7. Ablation and error analysis

At minimum, compare:
- original context vs entity features vs relation features vs both;
- text-only retrieval vs ontology-guided/hybrid retrieval;
- policy-context contribution vs retrieval contribution;
- performance by query category and ontology coverage level.

Analyze failures involving entity linking, relation extraction, disconnected or irrelevant graph paths, missing ontology concepts, incorrect strategy selection, unsupported answer claims, and added latency.

## 8. Reproducibility and reporting

Record:
- code commit and configuration;
- model/provider and version where available;
- corpus and ontology versions;
- random seeds;
- train/dev/test split identifiers;
- prompts and retrieval parameters;
- all metric definitions;
- failed runs and exclusions.

Do not report an improvement unless it is supported by the same held-out evaluation protocol and uncertainty/statistical analysis. Do not claim generalization beyond the evaluated domain(s).
