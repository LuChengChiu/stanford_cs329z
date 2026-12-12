# Episode 7 — Agent Memory Architectures

**Course:** Stanford CS 329Z: Engineering AI Agents  
**Lecture:** Agent Memory Architectures, October 14, 2026  
**Instructor:** Michael Ryan  
**Materials:** [Slides](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf) · [Recording](https://www.youtube.com/watch?v=qh5tP6PBZ6U) · [Course schedule](https://cs329z.stanford.edu/)

## Main idea

A language model forgets everything outside its context window, so an agent that works across long tasks or many sessions needs memory designed on purpose. The lecture separates *what* is remembered (four memory types), *where* it lives (files, databases, knowledge graphs), and *how* it is managed (four architecture patterns).

## Four types of agent memory

| Type | What it holds | Example |
| --- | --- | --- |
| Working | Information in the current context window | The current task, recent turns, tool results |
| Episodic | Specific past experiences | What happened in an earlier session or attempt |
| Semantic | Facts and knowledge | User preferences, domain facts |
| Procedural | How to do things | Reusable skills, instructions, code |

## Storage options

Memories can be kept in files, databases, or knowledge graphs. The choice affects how they are written, retrieved, and updated.

## Architecture patterns

| Pattern | Idea | Example |
| --- | --- | --- |
| Skill libraries | Learn procedures from experience and store them for reuse | Voyager |
| Tiered hierarchy | Treat memory like an OS: a small active context backed by larger external storage the agent pages in and out | MemGPT |
| Reflective consolidation | Periodically reflect on raw experiences and distill them into higher-level memories | Generative Agents |
| Memory maintenance | Keep memory organized and current as it grows | A-MEM, Mem0 |

## Benchmarks and open problems

The lecture closes with memory benchmarks and open problems:

- **Forgetting:** deciding what to drop or update.
- **Privacy:** what an agent may retain about a user.
- **Over-personalization:** memory that narrows or biases later behavior.

## Questions to revisit

1. Which of the four memory types does my agent actually need, and where should each live?
2. When does memory retrieval fail silently, and how would I notice?
3. What should the agent forget, and who controls that?

*Study summary based on the official course outline, linked readings, and the video description; it is not a transcript of the video.*
