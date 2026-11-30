# Episode 3 — Retrieval-Augmented Generation (RAG)

**Course:** Stanford CS 329Z: Engineering AI Agents  
**Lecture:** Building Blocks: Retrieval-Augmented Generation, September 30, 2026  
**Instructor:** Diyi Yang  
**Materials:** [Slides](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf) · [Recording](https://www.youtube.com/watch?v=psLc-46GqY0) · [Course schedule](https://cs329z.stanford.edu/)

## Main idea

Retrieval-augmented generation (RAG) supplies a language model with relevant information at answer time instead of relying only on what it learned during training. A useful RAG system must decide what to index, how to find evidence, how to use it in an answer, and how to detect when retrieval has failed.

## Key concepts

### The RAG pipeline

1. **Index** source material by splitting it into retrievable units and storing representations of those units.
2. **Retrieve** passages relevant to a question.
3. **Generate** an answer using the question and retrieved passages, ideally with citations the user can inspect.

Retrieval is useful for information that changes, is too specific to memorize, or needs a traceable source. The basic retriever–reader design separates finding passages from answering with them.

### Indexing and chunking

Chunks must be small enough to focus on one idea and large enough to preserve context. Fixed-size chunks may split a fact at a boundary; overlap and splits at headings or other semantic boundaries can help. Contextual retrieval adds brief document-level context to each chunk. Late chunking embeds the whole document first and then pools token representations within each chunk. Hierarchical indexes such as RAPTOR also store summaries at multiple levels for questions that span many passages.

For dense retrieval, approximate nearest-neighbor indexes such as HNSW speed up vector search by trading a little recall for lower query cost.

### Retrievers and rerankers

| Method | How it matches | Useful strength or tradeoff |
| --- | --- | --- |
| BM25 | Sparse lexical overlap, weighted by term rarity and document length | Strong for exact names, IDs, and error codes; can miss paraphrases. |
| DPR | Dense vectors for questions and passages | Finds semantic matches at scale; can miss rare literal terms. |
| Hybrid search | Combines sparse and dense result lists | Covers different failure modes; reciprocal rank fusion can merge rankings. |
| ColBERT | Compares query and passage token vectors with late interaction | Preserves token-level evidence, with a larger index than one-vector-per-passage methods. |
| Cross-encoder | Scores a question and passage together | Useful for reranking a shortlist, too costly for scanning the whole corpus. |

Measure retrieval separately from answer quality. Hit@k and recall@k ask whether relevant passages were found; MRR@k and nDCG@k also reflect where they appeared in the ranking.

### Agentic RAG

A fixed RAG pipeline retrieves once for each question. Agentic RAG makes retrieval part of a loop: the agent decides whether to search, what query to issue, whether the result is sufficient, and when to stop. The lecture introduces Self-RAG for retrieval and self-critique, CRAG for assessing retrieved evidence, and Search-R1 for learning a search policy through reinforcement learning.

### Failure modes

- **Retrieval side:** relevant evidence may be missed, the index may be stale, or search may expose content the user should not access.
- **Reader side:** the model may overlook evidence in a long context, become distracted by similar but irrelevant passages, or mishandle conflicting sources.
- **Agent loop:** early errors can compound, the agent may lack a clear stopping rule, or retrieved text may contain prompt injection.

## Questions to revisit

1. Which chunking method preserves enough context for the kinds of questions this corpus receives?
2. When should BM25, dense retrieval, and reranking be combined?
3. How can an agent tell when retrieved evidence is insufficient and another search is needed?

## Suggested readings

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/abs/2004.04906)
- [ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT](https://arxiv.org/abs/2004.12832)

*Study summary based on the official course schedule and lecture slides; it is not a transcript.*
