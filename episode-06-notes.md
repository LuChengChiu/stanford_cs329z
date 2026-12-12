# Episode 6 — Agent Design Patterns & Scaffolds

## Workflows vs. agents

![Slide comparing workflows and agents by predictability and agency, based on whether program logic or the LLM controls the next step](images/episode-06-workflows-vs-agents.png)

![Slide comparing workflows and agents by control flow, adaptation, best fit, and support-ticket examples](images/episode-06-workflows-vs-agents-comparison.png)

## Workflow design patterns

- **Prompt chaining:** Decompose the problem into smaller, sequential steps.
- **Routing:** Send each task to the appropriate LLM or specialized path.
- **Parallelization:** Divide independent work among multiple threads.
- **Orchestrator–workers:** Identify subtasks and dispatch workers to complete them.
- **Evaluator–optimizer:** Generate an output, critique or respond to it, and iterate on the result.

![Recap of five workflow patterns, their composability, and a calendar workflow diagram](images/episode-06-workflow-patterns-recap.png)
