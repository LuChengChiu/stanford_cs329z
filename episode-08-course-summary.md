# Episode 8 — Multi-Agent Systems: When More Agents Help or Hurt

**Course:** Stanford CS 329Z: Engineering AI Agents  
**Lecture:** Multi-Agent Systems, October 19, 2026  
**Instructor:** Michael Ryan  
**Materials:** [Slides](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf) · [Recording](https://www.youtube.com/watch?v=TlX_ft_PQIM) · [Course schedule](https://cs329z.stanford.edu/)

## Main idea

Adding agents is not automatically an improvement. The lecture asks when a single agent is enough, when a multi-agent system is worth its cost, how to build one, and why such systems fail.

## Topics covered

| Topic | What it covers |
| --- | --- |
| Single vs. multi-agent | When to use each |
| Orchestration patterns | Orchestrator, swarm, hybrid |
| Communication | Handoffs, message boards, the A2A protocol |
| Coordination infrastructure | Task ledgers, shared memory, worktree isolation |
| Failure modes | Why multi-agent systems fail |

## Readings

- Wu et al., [AutoGen: multi-agent conversation framework](https://arxiv.org/abs/2308.08155) (COLM 2024)
- Cemri et al., [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) (NeurIPS Datasets & Benchmarks 2025)
- Kim et al., [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296) (arXiv 2025)

## Questions to revisit

1. Would a single agent with better tools or memory solve my task without the coordination overhead?
2. If I split the work, which orchestration pattern fits, and how do agents hand off state?
3. How would I notice that agents are failing to coordinate?

*Study summary based on the official course schedule and the video title; it is not a transcript of the video. Refine it after watching.*
