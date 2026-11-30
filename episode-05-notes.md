# Episode 5 — Frameworks & Orchestration

## Three pillars of Engineering AI systems

- **Data:** Training data, agent rollouts, demonstrations, and human feedback provide examples for building and improving the system.
- **System or model:** The thing being built can be a language model, a compound workflow, or an agentic system.
- **Evaluation and metric:** Pass rate, exact match, LLM judge scores, and cost or latency measure whether the system meets its goals.

The three pillars are connected: changing the data or system only counts as an improvement when the evaluation measures the behavior we actually care about. For an agent, that may mean checking the final action and its cost, not only the text of its response.

## Framework landscape

![Framework landscape showing models, workflows or compound AI systems, and agents, with reliability and observability tools across the spectrum](images/episode-05-framework-landscape.png)

## Frameworks for Workflows and Programs

### DSPy

#### 3 Core Ideas You Need to Know About DSPy

- Signatures (What): Strictly define Inputs/Outputs to the Language Model.
- Modules (How): Compose signatures and program logic into callable functions.
- Optimizers: Improve the prompts or weights of the program to maximize metrics.

## LangGraph workflow

![LangGraph workflow diagram showing shared state, nodes, and edges that define control flow, including conditional edges](images/episode-05-langgraph-workflow.png)
