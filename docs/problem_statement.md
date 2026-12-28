# Problem Statement

## 1. Background

Adaptive Retrieval-Augmented Generation (RAG) systems attempt to select an answering or retrieval strategy based on characteristics of an incoming query. The Phase I project, [Adaptive RAG](https://github.com/SACHHH05/adaptive_rag), uses a LinUCB contextual bandit to choose among direct answering, corpus retrieval, and query decomposition.

The Phase I contextual representation contains eight features, including query length, word count, selected question-pattern indicators, an estimated concept count, and a heuristic complexity score. These features provide useful signals, but they do not explicitly represent which domain entities a query refers to or how those entities are related.

Ontologies provide a structured representation of domain concepts, entities, and semantic relationships. Such structure may expose information that is not captured by surface-level query features alone. However, an ontology can be incomplete, ambiguous, or mismatched with the language used in a query. Its usefulness therefore needs to be evaluated rather than assumed.

## 2. Research problem

A strategy-selection policy may choose an answering strategy without explicitly considering whether the entities and relationships required to answer a query are represented in the available structured knowledge. For complex questions, this may affect the system's ability to recognize relational structure, identify missing knowledge, and retrieve complementary evidence.

The research problem is to determine whether ontology-derived information—particularly entity coverage and relationship connectivity—can improve the contextual decision-making of a LinUCB-based adaptive RAG system, and whether ontology-guided evidence retrieval provides additional benefit beyond the policy-context change.

## 3. Proposed direction

This study proposes an ontology-aware extension of the Phase I framework. It will investigate:

- mapping query concepts and entities to an explicitly defined domain ontology;
- deriving measurable features such as entity coverage and relationship connectivity;
- adding validated ontology-derived features to the LinUCB context;
- combining structured ontology evidence with textual corpus evidence for retrieval-based strategies, where justified by the experiments.

The original three strategies will be retained so that the extension can be compared against the Phase I design. The direct-answer strategy will remain a genuine no-retrieval path; ontology retrieval will not be silently added to it.

## 4. Research questions

**Primary:** Does incorporating ontology-derived entity coverage and relationship connectivity into the contextual representation of a LinUCB-based adaptive RAG framework improve strategy selection and question-answering performance compared with the original query-feature-based approach?

**Secondary:** Does ontology-guided or hybrid graph-and-text retrieval improve evidence coverage and answer quality beyond adding ontology features to the policy context alone?

## 5. Scope and boundaries

The initial study will use a defined knowledge domain and a documented ontology. It will not claim generalization to arbitrary domains unless evaluated on additional domains.

The study will distinguish improvements caused by additional policy context, improvements caused by ontology-guided retrieval, and improvements or regressions caused by their combination.

It will not assume that every query should use the ontology, that ontology coverage is complete, or that higher bandit reward necessarily means higher answer accuracy.

## 6. Expected research value

The intended contribution is an empirical and reproducible investigation of how ontology-derived semantic and relational signals affect adaptive strategy selection and evidence retrieval. The contribution will be supported by controlled baselines, ablations, error analysis, and transparent reporting—not by assuming in advance that the ontology-aware system must outperform Phase I.
