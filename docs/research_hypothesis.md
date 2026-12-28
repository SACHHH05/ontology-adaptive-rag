# Research Questions and Hypotheses

## Primary research question

Does incorporating ontology-derived entity coverage and relationship connectivity into the contextual representation of a LinUCB-based adaptive RAG framework improve answering-strategy selection and question-answering performance compared with the original query-feature-based approach?

## Secondary research question

Does ontology-guided or hybrid graph-and-text retrieval improve evidence coverage and answer quality beyond the benefit, if any, of adding ontology-derived features to the policy context?

## Primary hypothesis (H1)

When the ontology adequately represents the concepts and relationships needed by a query, adding ontology-derived entity coverage and relationship connectivity to the LinUCB context will improve the policy's ability to select an appropriate answering strategy compared with the original eight-feature context.

## Retrieval hypothesis (H2)

For queries requiring explicit domain relationships or multiple connected concepts, ontology-guided or hybrid graph-and-text retrieval may improve evidence coverage and answer quality compared with text-only retrieval.

## Combined hypothesis (H3)

Combining ontology-aware policy context and ontology-guided retrieval may provide complementary benefits. The combined system may outperform either isolated modification on selected query categories, but interaction effects must be measured rather than presumed.

## Null hypotheses

- **H0-1:** Adding ontology-derived context does not produce a statistically meaningful improvement in strategy-selection or answer-quality outcomes over the Phase I context.
- **H0-2:** Ontology-guided/hybrid retrieval does not produce a statistically meaningful improvement over text-only retrieval under the same evaluation conditions.
- **H0-3:** Combining the two modifications does not provide additional benefit beyond the individual modifications.

## Operational definitions to finalize

| Construct | Candidate operationalization |
|---|---|
| Entity coverage | Proportion of query-linked entities/concepts that can be mapped to ontology nodes |
| Relationship coverage | Proportion of query-expressed relations that can be mapped to ontology predicates |
| Relationship connectivity | A normalized measure of whether mapped entities are connected by relevant ontology paths |
| Strategy appropriateness | Whether the selected strategy is suitable under a predefined annotation/evaluation protocol |
| Evidence coverage | Whether retrieved evidence supports the entities and relations needed for the answer |
| Answer quality | Human-judged correctness/completeness and/or a validated task-specific metric |

These definitions are candidates, not finalized formulas. They must be specified before experiments to avoid tuning metrics after seeing results.

## Important qualifications

1. Ontology coverage is not the same as answerability or correctness.
2. A connected path in an ontology is not automatically relevant evidence.
3. Entity linking and relation extraction can introduce errors.
4. Ontology lookup can add latency and may fail on out-of-domain wording.
5. Reward is not interchangeable with accuracy; the reward function must be audited and consistently applied.
6. A negative result is still informative if the protocol is rigorous and the failure modes are analyzed.
