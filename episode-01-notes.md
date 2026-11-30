# Episode 1 — What are agentic systems?

## Anatomy of an agent

In the ReAct (Reason + Act) example, the slide labels these parts of an agent:

- **The model** → LLM core
- **`Think[...]`** → Planning and reasoning
- **Traces so far** → Memory
  - Everything above the current stack is Memory
- **Act** → Tools call
- **Obs** → What agent see from the Environment

## Agents: Key Component

Agent is built on LLM, stronger model -> better agents

```mermaid
flowchart LR
    subgraph Agent
        direction TB
        PR[Planning & Reasoning] --> LLM[LLM Core]
        M[Memory] --> LLM
        LLM --> T["Tools<br/>Retrieval, calculator, code, search, read/write memory…"]
        T --> A["Agent actions<br/>Tool call, interaction, response to users"]
    end

    E["Environment (external world)<br/>Desktop OS, web browser, mobile apps,<br/>games, databases, etc."]
    A -- act --> E
    E -- observe --> LLM
```

## Reasoning and Planning

- **For humans:** mental processes such as deduction, analogy, and planning.
- **For LLMs:** intermediate generations, often expressed as a chain of thought, that imitate some—but not all—human mental processes. A generated chain of thought may not faithfully reflect how the model arrived at its answer.

## Comparing ReAct with CoT and self-consistency

**CoT** can be a single prompt that asks the model to reason through a problem before answering. **ReAct** runs as a loop: think → act → observe the result → think again, continuing until it reaches an answer or stops.

### Act vs. ReAct

**Act** chooses actions using the task and observations. **ReAct** adds explicit reasoning steps between actions: the agent records what it has learned and what to try next before acting. Both can use observations; the difference is ReAct's visible reasoning-and-acting trace.

For example, after an unhelpful search result, Act chooses another action. ReAct can reason that the search term may be wrong, then search again with a revised term.

- ReAct outperforms Act consistently.
- Hallucination is a serious problem for CoT, and ReAct can help mitigate it.

| Outcome | Type | Definition | ReAct | CoT |
| --- | --- | --- | ---: | ---: |
| Success | True positive | Correct reasoning trace and facts | 94% | 86% |
| Success | False positive | Hallucinated reasoning trace or facts | 6% | 14% |
| Failure | Reasoning error | Wrong reasoning trace, including failing to recover from repetitive steps | 47% | 16% |
| Failure | Search result error | Search returned empty or did not contain useful information | 23% | — |
| Failure | Hallucination | Hallucinated reasoning trace or facts | 0% | 56% |
| Failure | Label ambiguity | Right prediction but did not match the label precisely | 29% | 28% |

## Reflexion

![Reflexion: agents reflect via natural language feedback](images/episode-01-reflexion.png)

Reflection can be prompted by asking the agent to review task feedback and write down what it learned for its next attempt.

## Multi-agent debate to improve reasoning

Earlier, when individual models were less capable, multiple agents could debate a problem from different perspectives and combine their reasoning into a stronger final conclusion.

With more capable models, using multiple agents solely for a performance boost may offer little benefit. Multi-agent designs can still be useful for other reasons: efficiency through parallel work, controlling which data each agent can access, and letting agents with different specialties cooperate.

## The need for memory

![The need for memory in a generative agent](images/episode-01-need-for-memory.png)

Even now, an agent may struggle to identify which information is relevant to the current task. Simply storing 1,000 documents does not ensure it can find the right context each time; retrieval and selection remain important.

## Key challenges in building agents

| Challenge | Description |
| --- | --- |
| Reliability | Errors compound in an agent setup. |
| Training | Sparse reward, long horizon, and expensive rollouts. |
| Long-horizon tasks | Context grows and drifts. |
| Safety | Task success does not imply safe behavior. |
| Evaluation | Deciding what and how to evaluate. |

### Task completion and safety compliance

![Task completion versus safety compliance across agent configurations](images/episode-01-task-completion-vs-safety.png)

### Adversarial attacks

![Adversarial pop-up attacks against agents](images/episode-01-adversarial-attacks.png)
