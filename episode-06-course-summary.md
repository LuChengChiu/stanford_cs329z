# Episode 6 — Agent Design Patterns & Scaffolds

**Course:** Stanford CS 329Z: Engineering AI Agents  
**Lecture:** Agent Design Patterns & Scaffolds, October 12, 2026  
**Instructor:** Michael Ryan  
**Materials:** [Slides](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf) · [Recording](https://www.youtube.com/watch?v=JC_pLC5EX_w) · [Course schedule](https://cs329z.stanford.edu/)

## Main idea

Agent design starts with choosing who controls the next step. A workflow follows a path defined by code; an agent chooses actions as it observes the environment. Both can be built from a small set of composable patterns. The harness around the model—its tools, event history, and context policy—shapes what the agent can do and how reliably it does it.

## Workflow patterns

| Pattern | How it works | Useful when |
| --- | --- | --- |
| Prompt chaining | Pass each step's output to the next step, optionally checking it at a gate | The task decomposes into a known sequence |
| Routing | Classify input and select a specialized path | Different request types need different handling |
| Parallelization | Run independent calls or multiple attempts, then combine them | Work can be split or several perspectives help |
| Orchestrator–workers | A model decides which subtasks to assign and combines worker results | Subtasks vary with the input |
| Evaluator–optimizer | Evaluate a draft and revise it using feedback | There is a clear quality criterion and revision helps |

These patterns can be combined. A fixed workflow is easier to inspect when the task path is predictable; an agent loop is useful when the number and order of steps emerge during execution.

## Patterns for agent action

- **ReAct:** Interleave reasoning, action, and observation. Tool results inform the next step rather than merely appearing at the end.
- **Reflexion:** Use feedback from an attempt to write a reflection for a later attempt. The feedback mechanism matters: reflection without a reliable signal may reinforce a mistaken diagnosis.
- **CodeAct:** Use executable code as the action format. Code can express loops and compose operations, while the execution sandbox and available APIs determine what is safe and possible.
- **ReWOO:** Separate planning, tool execution, and final synthesis. A planned sequence can save model calls, but unexpected observations may require replanning.
- **LLMCompiler:** Track dependencies between planned calls so independent work can run in parallel and later steps can use its results.

## Context management

Long agent runs create more history than the model can use effectively. The lecture distinguishes the durable record of what happened from the shorter input assembled for the next model call.

| Technique | Main purpose | Failure to watch for |
| --- | --- | --- |
| Event log | Preserve actions and observations as a reconstructable history | Passing the whole log to every call can overwhelm context |
| Memory offloading | Put large details in external storage for later retrieval | The agent may fail to retrieve a needed detail |
| Compaction | Summarize older turns to free context | A summary may drop a constraint or unresolved issue |
| Observation masking | Remove or shorten bulky old tool outputs | A hidden observation may contain evidence needed later |
| Context isolation | Limit each subtask to relevant information | A worker may lack a crucial dependency or instruction |

The Pi harness serves as a case study of these choices in a compact agent implementation. Its small tool set and event-based context illustrate how an agent's scaffold influences behavior even when the underlying model is unchanged.

## Questions to revisit

1. Can this task use a fixed workflow, or must the model choose its next step from observations?
2. What feedback would tell a ReAct or Reflexion loop that it actually succeeded?
3. Which parts of the event history must remain recoverable after compaction or masking?

*Study summary based on the official course outline, linked readings, and recording metadata; it is not a transcript of the video.*
