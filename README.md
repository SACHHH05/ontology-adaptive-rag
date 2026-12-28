# Ontology-Aware Adaptive RAG

Research project exploring whether ontology-derived entity and relationship information can improve strategy selection and evidence retrieval in a LinUCB-based adaptive Retrieval-Augmented Generation (RAG) framework.

**Status:** Research design and baseline analysis. No Phase II implementation or results are claimed yet.

## Background

The Phase I system ([adaptive_rag](https://github.com/SACHHH05/adaptive_rag)) uses a LinUCB contextual bandit to select among three answering strategies:

1. **Direct answering** — answer without corpus retrieval.
2. **Corpus retrieval** — retrieve textual evidence and generate an answer.
3. **Query decomposition** — split a complex query into subquestions, retrieve evidence, and synthesize an answer.

Its context uses eight mostly heuristic query features. Phase II will investigate whether explicit ontology-derived signals, such as entity coverage and relationship connectivity, provide useful additional information for the policy and retrieval process.

## Research question

Does incorporating ontology-derived entity coverage and relationship connectivity into a LinUCB-based adaptive RAG framework improve answering-strategy selection and question-answering performance compared with the original query-feature-based approach?

## Working hypothesis

Ontology-derived semantic and relational features can provide complementary information to surface-level query features. When the ontology adequately represents the concepts and relations needed by a query, these signals may help the policy choose a suitable answering strategy and may improve evidence coverage for complex questions.

This is a hypothesis to test, not an established outcome. Ontology incompleteness, extraction errors, and additional retrieval cost may also reduce performance.

## Research scope

- Preserve the three Phase I answering strategies.
- Investigate ontology-derived entity and relation features as additional LinUCB context.
- Investigate ontology-guided or hybrid graph-plus-text retrieval for retrieval-based strategies.
- Keep direct answering a true no-retrieval path.
- Evaluate policy and retrieval changes separately through controlled experiments and ablations.

## Planned research stages

1. Audit Phase I code, benchmark, reward calculation, and evaluation protocol.
2. Review related work and establish a defensible research gap.
3. Define the ontology schema, construction and coverage assumptions, and query-to-ontology mapping.
4. Finalize the architecture and experimental protocol before implementation.
5. Implement the smallest testable extension.
6. Run controlled comparisons, ablations, error analysis, and statistical tests.
7. Document findings, including negative or inconclusive results.

## Repository structure

- README.md
- docs/problem_statement.md
- docs/research_hypothesis.md
- docs/research_methodology.md
- docs/phase1_analysis.md

## Baseline

Phase I reported a mean reward of **0.8218** for LinUCB on its 200-query checkpoint evaluation. This is a reported baseline result, not a directly comparable Phase II target until the evaluation protocol and reward definition are audited and held constant.

## Related work to examine

- [MBA-RAG (COLING 2025)](https://aclanthology.org/2025.coling-main.218/)
- [OG-RAG (EMNLP 2025)](https://aclanthology.org/2025.emnlp-main.1674/)
- [AdaKG-RAG (2026)](https://link.springer.com/article/10.1007/s44443-026-01028-3)

These works motivate a careful comparison; no novelty claim is made at this stage.

## Reproducibility principles

- Separate training/tuning data from held-out evaluation queries.
- Fix and report random seeds and configuration.
- Compare systems on the same query set and under the same evaluation conditions.
- Report accuracy, evidence support, retrieval quality, latency, and cost separately.
- Treat automated faithfulness and similarity metrics as proxies, not ground truth.
- Report ontology coverage and extraction/mapping errors.

## Current status

Only the research foundation is being established. Implementation decisions will follow after the Phase I audit, literature review, and workflow review are agreed upon.
