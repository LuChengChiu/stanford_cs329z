# Episode 4 — Tool Use

**Course:** Stanford CS 329Z: Engineering AI Agents  
**Lecture:** Tool Use, October 5, 2026  
**Instructor:** Diyi Yang  
**Materials:** [Slides](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf) · [Course schedule](https://cs329z.stanford.edu/)

## Main idea

Tools let an agent use external programs and live systems for work a language model cannot reliably do from its parameters alone. The agent chooses a tool, supplies arguments, receives the result, and uses that result to continue its task.

## Key concepts

### Why retrieval alone is insufficient

RAG can fail when retrieval misses evidence, sources are stale, or the model overlooks a relevant passage. Adding more documents does not guarantee a better answer: the lecture's chart shows accuracy often falling when the answer document moves away from the beginning or end of the retrieved context.

![Answer accuracy by position of the relevant document among retrieved documents](images/episode-04-lost-in-the-middle.png)

The slide reports roughly 56% best closed-book accuracy and 88.5% when only the relevant document is supplied. These are results for the experiment shown, not general performance estimates.

### What a tool provides

- **Computation and verification:** calculators, code execution, and deterministic operations.
- **Fresh or private information:** search, retrieval, databases, and live APIs.
- **Actions beyond text:** interfaces to software, browsers, sensors, or physical systems.

A tool call is an external function invocation. The model generates a tool name and arguments; the surrounding system executes it and returns the result.

### Learning to call tools

**Toolformer** creates training examples containing API calls, executes candidate calls, and retains calls that improve prediction of subsequent text. This teaches a model when to call a tool and how to use its output. **ToolkenGPT** represents tools with special tokens. **ToolLLM** and **Gorilla** address larger tool catalogs; Gorilla also trains with retrieved API documentation, including imperfect retrieval.

### Exposing tools through interfaces

REST APIs expose endpoints and documentation. Function calling gives the model a machine-readable tool schema and expects a structured name and arguments. The Model Context Protocol (MCP) lets clients discover tools at runtime and invoke them through a shared protocol. In each case, the application must validate arguments, execute the operation, and return a usable result.

### Evaluating tool use

Tool evaluation should check whether the agent selected an appropriate tool, produced valid arguments, handled the response, and completed the user's task. The lecture discusses BFCL, ToolBench, and τ-bench as benchmarks with different emphases, from function calls to multi-turn interactions.

## Questions to revisit

1. When should an agent use a tool instead of answering from its current context?
2. How should an agent handle a tool result that is missing, stale, or inconsistent?
3. Which evaluation measures distinguish a valid call from successful task completion?

*Study summary based on the official lecture slides; it is not a transcript.*
