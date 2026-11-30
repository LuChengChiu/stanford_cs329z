# Episode 5 — Frameworks & Orchestration

**Course:** Stanford CS 329Z: Engineering AI Agents  
**Lecture:** Frameworks & Agent Design Frameworks & Orchestration, October 7, 2026  
**Instructor:** Michael Ryan  
**Materials:** [Slides](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf) · [Recording](https://www.youtube.com/watch?v=q0Q-Hy8TTps) · [Demo code](https://github.com/cs329z/lecture5-frameworks) · [Course schedule](https://cs329z.stanford.edu/)

## Main idea

An agent framework packages recurring engineering choices: how model calls are specified, how steps pass state, how tools are called, and how runs are inspected or resumed. Choose an abstraction for the problem at hand, then measure the complete system against a task-specific evaluation.

## Three pillars of agent engineering

- **Data:** Representative examples, tool responses, and task outcomes supply the material for development and optimization.
- **System:** Prompts, model calls, tools, state transitions, and orchestration determine what the agent does.
- **Evals:** A measurable success criterion tells us whether a change improved the system. A working demo alone is weak evidence.

## DSPy and LangGraph

| | DSPy | LangGraph |
| --- | --- | --- |
| Main abstraction | Signatures describe input and output behavior; modules compose model calls | Nodes do work, edges route execution, and shared state carries information |
| Strength | Declarative LM programs whose prompts or examples can be optimized against an eval | Explicit control flow for branching, loops, tool use, and stateful execution |
| Question to ask | Can the model behavior be improved from examples and a metric? | Is the execution path and state management clear and reliable? |

The lecture builds a calendar agent with both approaches. The same task can be expressed through different abstractions; the useful comparison is the resulting behavior, ease of change, and operational needs.

### DSPy

- A **signature** states what goes into and comes out of a model step.
- A **module** composes steps into a larger program.
- An **optimizer** uses examples and a metric to improve the program. The demo includes GEPA optimization on labeled email-to-calendar examples.
- Keep the metric aligned with the real task. A polished answer is not enough if the calendar event is wrong.

### LangGraph

- **State** is the information shared across steps.
- **Nodes** perform work; **edges** decide what runs next.
- This graph representation makes loops, routing, and tool interactions explicit. State design matters because later steps depend on what earlier steps recorded.

## Beyond the framework

- **Agent harnesses:** The lecture surveys mini-SWE-agent, OpenHands, and Pi. The surrounding tool interface, context management, and execution loop can materially change agent behavior.
- **Durable orchestration:** Temporal is presented as a way to manage longer-running workflows that must survive interruptions or retry work.
- **Observability:** Record model calls, tool calls, state changes, failures, and final outcomes so a failed run can be diagnosed.
- **Evaluation:** Test the whole task, including side effects. For the calendar demo, inspect whether the correct event was created, not just whether the assistant claimed success.

## Questions to revisit

1. Which parts of my agent benefit from DSPy's optimization, and which need LangGraph's explicit control flow?
2. What state must survive a failed or interrupted run?
3. What task-level metric would catch a plausible response paired with a wrong tool action?

*Study summary based on the official course outline and companion demo repository; it is not a transcript of the video.*
