# Episode 3 — Retrieval-Augmented Generation (RAG)

## Learning objective

Learn how a RAG pipeline is built, where it can break, what to index, and how to search the index.

RAG gives a language model relevant source material when it answers a question. The basic pipeline is **index → retrieve → generate**: prepare documents as searchable chunks, find chunks that match the question, then ask the model to answer using that evidence.

- **What to index:** Choose trustworthy, current source documents and split them into chunks that retain enough context to make sense on their own. Chunk boundaries, metadata, and updates to the index affect what can be found later.
- **How to search:** Keyword search helps with exact names and terms; embedding search helps with paraphrases. Hybrid retrieval and reranking can improve the shortlist before it reaches the model.
- **Where it breaks:** A missing or stale chunk, a poor search query, or a weak ranking can leave out the needed evidence. Even with good retrieval, the model can misread a passage, ignore it, or make an unsupported claim. Check retrieval quality separately from answer quality.

## Using Retrieval to Overcome LMs’ Shortcomings

- Instead of asking the LM to memorize everything, can we provide the LM with relevant and useful content just-in-time?
- Retrieval is a common mechanism for identifying such relevant information.
  - **Dynamic:** it’s easy to update / add documents to your retrieval system
  - **Interpretable:** LM can generate pointers to retrieved documents that support human verification of its generations (citations)

## Chunking: Basic Unit in Retrieval

**Fixed-size chunking:**

- Segment based on size (e.g., 100–500 tokens)
  - _Too small:_ the vector has no context
  - _Too large:_ one vector averages many topics
- _Overlap:_ 10–20%; no sentence lost at chunk boundary

**Semantic chunking:** segment via logical boundaries (e.g., sentences, sections)

**Context-enriched chunking:** carry additional metadata or summaries per chunk

**AI-driven dynamic chunking:** use LLMs to detect natural breakpoints

## Why Contextual Retrieval

Using a mechanism to put those context back.

Example:

- **Query:** “What was the revenue growth for ACME Corp in Q2 2023?”
- **Chunk:** “The company’s revenue grew by 3% over the previous quarter.”
  - Question: Which company does "The company" mean here?
- **Contextualized Chunk:** “From ACME Corp’s Q2 2023 SEC filing; Q1 2023 revenue was $314M. The company’s revenue grew by 3% over the previous quarter.”

Source: [Lecture 3 slides](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)

## Contextual Retrieval

Anthropic's **Contextual Retrieval** technique generates 50 to 100 tokens of situation-specific context to prepend to each document segment. These enriched segments are then indexed using a dual approach: an **embedding model** for semantic vector matching and a **BM25 sparse index** to capture exact terms and numbers. The speaker highlights that while combining both methods yields the best of both worlds by merging semantic understanding with precise term matching, generating custom context for each segment does incur an additional per-segment cost.

Generating the additional context requires a separate prompt for every segment, which can be quite expensive across a large document collection. This cost is paid when preparing or updating the index, not for every search.

### Prompt for generating chunk context

```text
{{WHOLE_DOCUMENT}}
Here is the chunk we want to situate within the whole document
{{CHUNK_CONTENT}}
Please give a short succinct context to situate this chunk within the overall document for the purposes of improving search retrieval of the chunk. Answer only with the succinct context and nothing else.
```

![Contextual Retrieval slide](images/episode-03-contextual-retrieval.png)

![Contextual embeddings reduced retrieval failure rate](images/episode-03-contextual-retrieval-failure-rate.png)

Source: [Lecture 3 slides](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)

## Agentic RAG: Retrieval inside the Loop

Everything so far answers one question well. None of it decides **whether to retrieve, what to ask, or when to stop**.

- **Retrieval should be an action the agent takes**
- **Three decisions:** (1) retrieve or answer directly; (2) what query to issue; (3) whether the result is good enough

Source: [Lecture 3 slides](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)

![CRAG retrieval evaluator and knowledge correction diagram](images/episode-03-crag-retrieval-evaluator.png)
