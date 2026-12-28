# Phase I Baseline Analysis

## 1. Source project

Baseline repository: https://github.com/SACHHH05/adaptive_rag

Phase I uses a LinUCB contextual bandit to choose among direct answering, corpus retrieval, and query decomposition.

The reported context has eight features: query_length, num_words, has_compare, has_relationship, has_how, is_definition, num_concepts, and complexity_score.

Several are heuristic indicators. For example, relationship detection uses predefined terms, concept count is estimated using occurrences of “and”, and complexity is manually weighted. These are plausible candidates for extension, but their limitations need to be confirmed against the implementation and benchmark.

## 2. Reported checkpoint results

The Phase I checkpoint 5 evaluation reports 200 queries: 80 simple, 70 multi-hop, and 50 comparison queries.

| Metric | LinUCB | Manual router | Naive RAG |
|---|---:|---:|---:|
| Mean reward | 0.8218 | 0.6627 | 0.5258 |
| Mean answer-quality proxy | 0.9007 | 0.8985 | 0.8922 |
| Mean faithfulness estimate | 0.4503 | 0.3835 | 0.3768 |
| Mean retrieval similarity | 0.0634 | 0.0789 | 0.0804 |
| Mean latency (s) | 2.7449 | 9.6963 | 2.5954 |
| Mean latency score | 0.9272 | 0.6880 | 0.9128 |

Reported LinUCB category reward:

| Category | Mean reward |
|---|---:|
| Simple | 0.9402 |
| Multi-hop | 0.8789 |
| Comparison | 0.5524 |

Reported LinUCB action counts over 200 queries:

| Category | Direct | Retrieve | Decompose |
|---|---:|---:|---:|
| Simple (80) | 80 | 0 | 0 |
| Multi-hop (70) | 63 | 4 | 3 |
| Comparison (50) | 3 | 35 | 12 |
| **Total** | **146** | **39** | **15** |

These are reported Phase I results and should be independently reproduced from the repository artifacts before being treated as a verified baseline in a paper.

## 3. Initial observations

### 3.1 Action selection merits investigation

The policy selected direct answering for 63 of the 70 queries labelled multi-hop. This is an observation, not proof that those decisions were incorrect. It motivates auditing the category labels, query features, reward feedback, and suitability of each selected action.

### 3.2 Comparison queries are a potential stress case

The comparison category has the lowest reported LinUCB reward (0.5524). Entity and relation representations may be relevant to comparison questions, but the cause of the lower score must be established through error analysis.

### 3.3 Metrics need careful interpretation

- Answer quality is a semantic-similarity proxy, not necessarily factual correctness or completeness.
- Faithfulness is an automated NLI-based estimate, not guaranteed factual verification.
- Retrieval similarity is distance-derived and should not be described as conventional precision without relevance labels.
- Faithfulness and retrieval metrics are not defined for direct-answer rows; missing values must not be treated as zero.
- The faithfulness evaluator may assess answer sentences against individual retrieved chunks and may fail to combine support distributed across multiple chunks. This needs code-level verification.

### 3.4 Reward is action-dependent

The reported reward formulas differ by action:
- Direct: 0.8Q + 0.2L
- Retrieval/decomposition: 0.4F + 0.3Q + 0.2P + 0.1L

Here Q, F, P, and L refer to the project's quality, faithfulness, retrieval, and latency components. Because the weights and available components differ by action, mean reward is not a pure accuracy metric and may not be directly comparable across systems or actions. The exact implementation and missing-value handling must be audited.

### 3.5 Evaluation protocol needs a held-out design

The reported checkpoint protocol is described as initializing LinUCB with three arms and eight context dimensions, loading or warm-starting state, then updating the policy while processing the evaluation queries. If confirmed in code, this is an online-learning evaluation rather than a fixed-policy held-out test. Phase II should separate training/tuning from held-out evaluation and report online adaptation separately if it remains a research objective.

### 3.6 Benchmark and pipeline failures need auditing

A previously inspected example (query 179) reportedly produced an empty answer for a comparison query. This should be treated as a pipeline failure and tracked separately from ontology-related hypotheses. Potential query/reference mismatches and small faithfulness sample counts for some categories also warrant inspection.

## 4. What Phase II should investigate

1. Do ontology-derived entity and relation features add useful information beyond the eight original heuristic features?
2. Does ontology-guided retrieval improve the evidence available for relational and multi-hop questions?
3. Do policy-context and retrieval changes contribute independently, interact, or introduce additional failure modes?

These questions should be tested through ablations rather than bundled into a single system change.

## 5. Required audit before implementation

- Re-run the Phase I checkpoint evaluation and verify the reported aggregates from raw results.
- Inspect the exact feature-extraction code and LinUCB update sequence.
- Verify reward formulas, normalization, and handling of undefined metrics.
- Inspect the benchmark queries, references, category labels, and corpus coverage.
- Reproduce selected failure cases, including empty-answer failures.
- Confirm the faithfulness and retrieval metric implementations.
- Define a leakage-safe train/dev/test protocol.

## 6. Baseline interpretation

The reported LinUCB mean reward of 0.8218 is a useful reference point, but Phase II should not be framed as needing to exceed this number at any cost. A valid study should report whether ontology signals improve correctness, evidence support, retrieval quality, strategy appropriateness, latency, and cost under a fair protocol. A negative or mixed result is still a research finding.
