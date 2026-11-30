# Episode 1 — What are agentic systems?

**Course:** Stanford CS 329Z: Engineering AI Agents  
**Lecture:** Foundations & Landscape Introduction, September 23, 2026  
**Instructor:** Diyi Yang  
**Materials:** [Slides](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf) · [Recording](https://www.youtube.com/watch?v=DGI4vucR71w) · [Course schedule](https://cs329z.stanford.edu/)

## Main idea

An agent is a system that observes its environment, chooses actions, and uses the results to decide what to do next. In an LLM agent, the model is one component of a larger system that may also include reasoning, memory, tools, and an external environment.

## Key concepts

### The agent loop

1. Observe the current state or a tool result.
2. Decide on a next step using the LLM and available context.
3. Act, often by calling a tool.
4. Read the result and repeat until the task is complete or a stopping condition is reached.

The lecture uses **ReAct** to illustrate how reasoning and acting can alternate. A search result can correct an earlier assumption and change the next action.

### Agent components

| Component | Role |
| --- | --- |
| LLM core | Interprets context and proposes responses or actions. |
| Planning and reasoning | Breaks down a task and updates the next step. |
| Memory | Preserves useful information beyond the immediate observation. |
| Tools | Let the system search, calculate, run code, or read and write files. |
| Environment | The external world the agent observes and changes. |

The slides distinguish **episodic memory** (experiences), **semantic memory** (knowledge), and **procedural memory** (skills).

### Workflows and agents

Both can be compound AI systems with models and other components. In a **workflow**, code fixes the sequence of steps. In an **agent**, the model decides which steps to take. This distinction matters when choosing how much flexibility a task needs.

### Building blocks and engineering layers

- **RAG:** retrieve relevant information, add it to the model's context, then generate an answer.
- **Tool use:** select a tool, form and validate arguments, execute it, and return its result to the model's context.
- **MCP:** a protocol for connecting AI applications to external tools and context.
- **Three engineering layers:** the system architecture, the data it uses, and the evaluations and metrics used to judge it.

## Challenges to remember

- **Reliability:** errors can compound across steps; check consistency, robustness, and whether failures are understandable.
- **Training:** long trajectories and sparse rewards make learning difficult and costly.
- **Long tasks:** context grows and can drift away from what matters.
- **Safety:** completing a task does not prove that the actions taken were safe.
- **Evaluation:** define what counts as success and test the whole system, not just the model.

## Questions to revisit

1. When does a fixed workflow suffice, and when should the model choose its next action?
2. What information should be kept in context, stored as memory, or retrieved on demand?
3. How would I test both task completion and safe behavior for a real agent?

## Suggested readings

- [The Shift from Models to Compound AI Systems](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/)
- [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)
- [AI Agents That Matter](https://arxiv.org/abs/2407.01502)

*Summary based on the official Lecture 1 slides and course schedule; it is a study aid, not a transcript.*
