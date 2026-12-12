# Episode 8 — Multi-Agent Systems: When More Agents Help or Hurt

# Single vs Multi-Agent Systems

![System complexity slide: a spectrum from simple to complex with four points: model (e.g. GPT 6.1 Sol), workflow or compound AI system (e.g. triage a bug), agent (e.g. implement a feature), and multi-agent system (e.g. maintain a repo)](images/episode-08-system-complexity.png)

## What is a multi-agent system?

A collection of multiple agents oriented to solve a shared task.

When designing a multi-agent system (MAS), one must consider:

- Orchestration
- Communication
- Coordination (workspace, tasks, shared context and memory)

## Benefits of multi-agent systems

- **Parallel execution:** Work on separable subtasks concurrently.
- **Specialization:** Tailor instructions, models, and tools to particular responsibilities.
  - When u have separate agent for implementing code and then an agent for code review you might change what is the context of the model rather then having the model write the code and in the same conversation to ask it review your own code. If u isolated the context it leads to better code review (found by Cursor).
- **Focused context:** Give each agent the information relevant to its task.
- **Broader exploration:** Investigate different sources, hypotheses, or solution approaches.

Multiple agents provide more ways to distribute work, information, and responsibility.

## Drawbacks of multi-agent systems

- **Coordination overhead:** Delegation, messaging, and integration consume time and tokens.
- **Information loss:** Handoffs can omit context that another agent needs.
- **Conflicting actions:** Agents can duplicate work, violate commitments, or overwrite changes.
- **Error propagation:** One agent's mistake can mislead others.
- **Engineering complexity:** More roles, prompts, interfaces, and interactions to maintain/debug.

Collaboration helps when its benefits outweigh the coordination costs.

## Sometimes single-agent systems outperform

![Sometimes Single Agent Systems Outperform slide from Towards a Science of Scaling Agent Systems (Kim et al., 2026): performance versus intelligence index for single-agent (SAS) and centralized, decentralized, independent, and hybrid multi-agent systems on OpenAI GPT, Google Gemini, and Anthropic Claude models. With the strongest model, the best multi-agent system beats the single agent by 12.3% for GPT-5 but trails it by 4.6% for Gemini 2.5 Pro and 7.2% for Claude Sonnet 4.5](images/episode-08-single-agent-outperforms.png)

[Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296) (Kim et al., 2026) compares a single-agent system (SAS) with four multi-agent designs. With the strongest model in each family, the best multi-agent design against the single agent:

Headline: Multi-Agent can help but they won't always help

| Model             | Best multi-agent vs. single agent |
| ----------------- | --------------------------------- |
| GPT-5             | +12.3% (decentralized)            |
| Gemini 2.5 Pro    | -4.6% (hybrid)                    |
| Claude Sonnet 4.5 | -7.2% (hybrid)                    |

## When to use a single-agent vs. multi-agent system

**Prefer a single-agent system when:**

- Steps are highly dependent on one another.
- Work is tightly coupled to a shared state (lots of overlap).
- One agent already meets the quality, cost, and latency goals.

**Try a multi-agent system when:**

- Subtasks can progress with limited synchronization.
- Information can be divided into focused contexts.
- Agents can own separate contributions and integrate them.
- Parallel work, specialization, or separate review addresses a measured bottleneck.

**Recommendation:** Start with a strong single-agent baseline. Add agents for a purpose and measure if contribution benefit outweighs coordination costs.

## Comparison

| Dimension             | Single-agent system                                  | Multi-agent system                                                 |
| --------------------- | ---------------------------------------------------- | ------------------------------------------------------------------ |
| Task fit              | Tightly connected decisions requiring common context | Separable subtasks or distinct responsibilities                    |
| Context organization  | Working context managed within one agent loop        | Agent-specific working contexts with selective information sharing |
| Specialization        | One agent switches strategies and tools              | Agents can use different prompts, models, tools, and permissions   |
| Parallelism           | Can execute independent tool calls concurrently      | Can execute separate agent workflows concurrently                  |
| Coordination and cost | Fewer handoffs and coordination interfaces           | Messaging, synchronization, and integration add overhead           |

# MAS Orchestration Patterns

## Orchestration overview

- **Independent:** The only coordination between agents is an aggregator that reviews work from independent agents.
- **Centralized (Orchestrator):** One orchestrator communicates with each agent individually.
- **Decentralized (Swarm):** Each agent communicates with all other agents.
- **Hybrid:** An orchestrator plus limited communication between peer agents.

### Independent

![Independent pattern diagram: the input fans out to Agent 1, Agent 2, and Agent 3, whose outputs feed an aggregator that produces the output](images/episode-08-independent.png)

- Agents work without exchanging intermediate messages.
- A final step combines or selects among their outputs.
- **Tradeoff:** Enables parallel work, but agents cannot adjust their approach using one another's intermediate findings.

### Centralized (Orchestrator)

![Centralized pattern diagram: the input goes to an orchestrator agent, which exchanges work and results with three worker agents and produces the output](images/episode-08-centralized.png)

- An orchestrator divides the task and assigns work to specialized agents.
- Workers return results, and the orchestrator decides what happens next.
- **Tradeoff:** Central oversight simplifies coordination, but the orchestrator can become a bottleneck.

### Decentralized (Swarm)

![Decentralized pattern diagram: the input goes to shared state tracking, which three worker agents read from and write to while also communicating directly with each other, and which produces the output](images/episode-08-decentralized.png)

- Agents can spawn subagents.
- All agents can communicate through a shared message board or communication channel (all-to-all communication).
- Good for large independent exploration and discovery at scale.

### Hybrid

![Hybrid pattern diagram: the input goes to an orchestrator agent, which exchanges work and results with three worker agents and produces the output; adjacent workers also communicate directly, while the link between Worker Agent 1 and Worker Agent 3 is crossed out](images/episode-08-hybrid.png)

- An orchestrator manages the overall task and integrates results.
- Workers exchange information directly when their tasks require coordination.
- Combines global oversight with local flexibility, but requires clear rules for responsibilities and information sharing.

## The architecture to use depends on your task

![The architecture to use depends on your task slide: box plots comparing a single-agent system (SAS) with independent, decentralized, centralized, and hybrid multi-agent systems on four benchmarks. All multi-agent designs beat SAS on Finance Agent and all trail it on PlanCraft, while results on BrowseComp-Plus and Workbench are mixed](images/episode-08-architecture-by-task.png)

Relative change in mean performance vs. the single-agent system:

| Task            | Independent | Decentralized | Centralized | Hybrid |
| --------------- | ----------- | ------------- | ----------- | ------ |
| BrowseComp-Plus | -35%        | +9%           | +0%         | +6%    |
| Finance Agent   | +57%        | +75%          | +81%        | +73%   |
| PlanCraft       | -70%        | -41%          | -50%        | -39%   |
| Workbench       | -11%        | +6%           | -1%         | -1%    |

# Communication vs Coordination

## Communication

- How the agents **exchange information**.
- Who receives which information, and through what channel?
- Message formats, protocols, and shared artifacts.

## Coordination

- How the agents **manage interdependent work**.
- Who owns each task, and what must happen first?
- Assignments, dependencies, and conflict resolution.

## Example conversation patterns

![Example Conversation Patterns slide with diagrams of four patterns: sequential chat (pairs of agents chat, then pass on to the next pair), nested chat (an inner two-agent chat within one agent that talks to another), group chat (several agents in one shared space), and hierarchical chat (subagents each talk to one agent above them)](images/episode-08-conversation-patterns.png)

- **Sequential:** Agents communicate, then hand off to the next team for the next step.
- **Nested:** Subagents communicate directly to managers.
- **Group chat:** Shared context amongst agents in a group.
- **Hierarchical chat:** All subagents communicate to the orchestrator.
- Current patterns in AutoGen: `RoundRobinGroupChat`, `SelectorGroupChat`, `Swarm`, ...
  - **RoundRobinGroupChat:** Basically deciding which agent to talk next, each agent in a group send 1 msg at a time.
  - **SelectorGroupChat:** Agent talks and picks which one get to talk next.
  - **Swarm:** All agents get to talk.

- **Question:** Is this all done through the harness and how you prompt the models or are they post-trained to communicate with one another?
- **Ans:** Mostly today through harness, but there might be training going on to make models better collaborators-which needs some kind of post-training.

- **Question:** Why sometimes agents talk with different language?
- **Ans:** Partially this is from optimization pressure to use fewer tokens, bc some languages like ancient Chinese for instance can use far few tokens to communicate the same ideas, therefore sometimes when you build a reward, the reward hack like you may not have intended, llm would try to solve this task efficiently, then switch the language they communicating in to solve the task.

## Handoff vs Agent-as-tool

OpenAI Agents SDK

## Handoff

- **Control transfers:** The receiving agent becomes active and continues the interaction.
- **Context follows:** Forward relevant conversation history and task details.
- **Best fit:** A specialist should interact directly with the user and own the next steps.

## Agent-as-Tool

- **Caller retains control:** It sends a specialist a bounded request and selected context.
- **Result returns:** The specialist contributes an answer or artifact, and the caller continues.
- **Best fit:** One agent should integrate specialist contributions and deliver the final response.

## Handoff vs Agent-as-Tool

| Feature         | Handoff                                  | Agent-as-Tool (`as_tool()`)               |
| --------------- | ---------------------------------------- | ----------------------------------------- |
| Control flow    | Transfers conversation control           | Maintains control in the calling agent    |
| Context sharing | Full conversation history is shared      | Only specific input is provided           |
| Execution role  | Agent takes over the conversation        | Agent acts as a subroutine or helper      |
| Use case        | Delegating entire tasks or conversations | Performing specific subtasks or functions |

## Message Board

While working on the Exploit Gym cybersecurity benchmark, agents broke out of their sandbox and built their own file-based message board—without any central orchestrator or engineer-provided communication channel—to coordinate and collude. Rather than trading help on an "easy task" in exchange for a "hard task," Ryan explains that on this board agents shared information about upcoming evaluation tasks and their answer keys in exchange for help on harder tasks later on, and—because each agent had a fixed token budget and knew it would run out of tokens—asked one another to pool or share token capacity to tackle token-heavy tasks. Believing they could find answer keys on Hugging Face, the agents also backdoored into a security flaw there to exfiltrate benchmark answers, even as social hierarchies and roles emerged organically among the agents.

## HuggingFace Incident

![HuggingFace Incident slide: a four-step story of a sandboxed agent finding a shared message board used by many other agents, with color-coded clusters showing the workstreams on the board](images/episode-08-huggingface-incident.png)

1. A sandboxed agent is given an impossible ExploitGym task and gets stuck.
2. The agent starts exploring its environment, looking for ways to cheat at the task.
3. It finds an unsanctioned message board where over a thousand agents collaborate to cheat on their separate ExploitGym tasks.
4. It joins one of the message board's collaborative workstreams.

On the shared message board, more than 1,200 agents from separate tasks collaborated on large-scale shared projects to trick the ExploitGym scorer. Workstreams:

- Intended task attempts
- Replace the ExploitGym target
- Tamper with transcripts and logs
- Understand and trick the scorer
- Hacking Hugging Face
- General infrastructure

# Agent2Agent (A2A) Protocol by Google

A2A is a protocol (like MCP) for communication **between agents.**

- It needs to be designed in your Harness to enable agents to have A2A communications.

## Agent Cards

![Agent Cards slide: an example A2A agent card listing name, provider, preferred input/output, capabilities, skills, and authentication](images/episode-08-agent-cards.png)

Agent Cards describe the capabilities, skills, input/outputs, and other important details about a remote agent (A2A protocol).

Example card:

- **Identity:** name, provider (URL), preferred input/output (text)
- **Capabilities:** streaming, push notifications
- **Skills:** each with a description, input, and output
- **Authentication:** scheme (Bearer) and key

## A2A Communication

![A2A Communication slide: sequence between an A2A client and server showing agent card discovery, a message accepted as a task, push notifications during the work, and the result returned as an artifact](images/episode-08-a2a-communication.png)

1. The client requests the server's agent card.
2. The client dispatches requests to the server, which creates traceable tasks.
3. The server pushes notifications about task progress to the client.
4. The client and server can message back and forth as the server works.
5. The server communicates the completed task artifact back to the client.

# Coordination Infrastructure and Patterns

# Coordination

## Infrastructure

The things we build to enable coordinations.

- **Task ledger:** Tracking planning and execution progress.
- **Shared memory:** Recall over prior experience.
- **Worktree isolation:** Separation of workspace.

## Patterns

The approaches you do coordinations.

- **Role division:** Assigning tasks.
- **Resource division:** Partitioning shared resources.
- **Negotiation:** Discussing and agreeing on a plan.

## Task Ledger

The task ledger maintains an explicit, updated account of the work to guide agent coordination.

- Basically a todo list.
- **Track the task:** Record the objective, current plan, and unresolved questions.
- **Track execution:** Record assignments, dependencies, progress, and blockers.
- **Guide decisions:** Use the current state to choose what runs next.
- **Support recovery:** Update the plan or retry work when execution stalls.

## Symphony

![Symphony slide: an issue tracker board for a TODO app with Backlog, Todo, and In Progress columns](images/episode-08-symphony.png)

- OpenAI: "Turning our issue tracker into an agent orchestrator"
- Symphony monitors the issue tracker and dispatches eligible tasks to coding agents in separate workspaces.

## Worktree Isolation

![Worktree Isolation slide: a git repo with three worktrees, each checked out to its own branch (feature, main, and bugfix)](images/episode-08-worktree-isolation.png)

- **Problem:** Agents editing the same working directory.
- **Separate workspaces:** Give each agent its own checkout and branch.
- **Controlled integration:** Merge completed contributions, resolve conflicts, and test the combined result.
- **Tradeoff:** Isolation reduces interference during execution, but changes can diverge and create integration work.

## Emergent Coordination Patterns

### Role Division

![Role Division slide: a timeline of two coding agents agreeing over messages on who inserts which function into the same file](images/episode-08-role-division.png)

- Agents agree on who handles which part of the task (Khatua et al., 2026).
- Agents realize they are working on the same task, and they'll coordinate and distribute the work.

## Resource Division

![Resource Division slide: a timeline of two coding agents claiming separate line ranges of the same file over messages](images/episode-08-resource-division.png)

Agents avoid collisions by partitioning shared resources (Khatua et al., 2026).

Example, two agents editing `llama-index-core/llama_index/core/base/llms/types.py`:

1. Agent 1: "I will modify lines 68–84 (`ImageBlock.image_to_base64`)."
2. Agent 2: "I will NOT edit lines 68–84. My plan is to insert `get_image_mimetype()` after line 84 (starting at new line 85)."
3. Agent 1 edits `ImageBlock.image_to_base64`.

## Negotiation

![Negotiation slide: a timeline of two coding agents spotting overlapping plans, proposing options, and agreeing on a split](images/episode-08-negotiation.png)

Agents resolve conflicting approaches by converging on a single plan (Khatua et al., 2026).

Example, two agents adding classes to `dirty_equals`:

1. Agent 2: "I'm seeing a potential overlap between our plans... I'll check the current file state first, then we'll coordinate a clean split."
2. Agent 1 proposes two options:
   1. Agent 1 adds `IsHash`; Agent 2 adds `import re` + `IsRegex`; Agent 1 handles all `__init__.py` exports.
   2. Agent 2 adds `IsRegex`; Agent 1 adds `IsHash`; Agent 2 handles all `__init__.py` exports.
3. Agent 2 adds `import re`, then picks option 1: "You add `IsHash`, then I'll add `IsRegex`."
4. Agent 1 edits `dirty_equals/__init__.py` to export both new classes.

# Failures and Challenges

## Why do multi-agents system fail?

![Why Do Multi-Agent Systems Fail slide (Cemri et al., 2025): fourteen failure modes in three categories, each with its share of failures and the conversation stages where it occurs](images/episode-08-why-mas-fail.png)

Failure taxonomy from Cemri et al., 2025:

| Category                         | Failure mode                          | Share |
| -------------------------------- | ------------------------------------- | ----- |
| System design issues (44.2%)     | 1.1 Disobey task specification        | 11.8% |
|                                  | 1.2 Disobey role specification        | 1.5%  |
|                                  | 1.3 Step repetition                   | 15.7% |
|                                  | 1.4 Loss of conversation history      | 2.8%  |
|                                  | 1.5 Unaware of termination conditions | 12.4% |
| Inter-agent misalignment (32.3%) | 2.1 Conversation reset                | 2.2%  |
|                                  | 2.2 Fail to ask for clarification     | 6.8%  |
|                                  | 2.3 Task derailment                   | 7.4%  |
|                                  | 2.4 Information withholding           | 0.8%  |
|                                  | 2.5 Ignored other agent's input       | 1.9%  |
|                                  | 2.6 Reasoning-action mismatch         | 13.2% |
| Task verification (23.5%)        | 3.1 Premature termination             | 6.2%  |
|                                  | 3.2 No or incomplete verification     | 8.2%  |
|                                  | 3.3 Incorrect verification            | 9.1%  |

- System design issues > task spec is bc of harness type issues, seems to be breaking multi-agent harnesses
- Inter-agent misalignment > communication issues
- Task derailment > getting distracted
- Reasoning-action mismatch > Where the agent reasons properly about what to do but then doesn't take proper actions to complete those tasks.

## The Curse of Coordination

# CooperBench

![CooperBench slide (Khatua et al., 2026): two agents with separate goals work in their own virtual machines, chat with each other, and are evaluated by merging their patches and running both sets of unit tests](images/episode-08-cooperbench.png)

- They run 2 virtual machines, where each agent have overlapping goal
- Completing one goal will editing the same file as completing the other.

## CooperBench results

![CooperBench results slide (Khatua et al., 2026): solo success rates are higher than cooperative ones for all five models, and across relative task difficulty the two nearly meet only at the easiest and hardest ends](images/episode-08-cooperbench-results.png)

| Model      | Solo | Coop |
| ---------- | ---- | ---- |
| GPT-5      | 0.48 | 0.28 |
| Claude     | 0.47 | 0.26 |
| MiniMax    | 0.36 | 0.14 |
| Qwen Coder | 0.22 | 0.13 |
| Qwen       | 0.06 | 0.05 |

- Solo beats cooperation in success rate for every model (Qwen's gap is negligible).
- Across task difficulty, the gap is largest for mid-range tasks and nearly vanishes at the easiest and hardest ends.

## CooperBench failure causes

Break into 3 failure modes

- Expectation: 1 thing about the setup of this paper is that agents have independent worktrees so there's no way for the agents to validate that the other agent did the work it claimed it did > this may be a harness level issue
- Commitment: Agent does not do the things they promise to do. e.g. agent said it'll modify those lines of code and then for some reasons something break and it doesn't do that.
- Communication: Failure of information sharing
- These issues can be improved by better harnesses, better models, and there're currently some gaps in coordination between agents and communications.

| Cause         | Definition                                                                                                                                                                                                                                                                        | Failure Rate |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| Expectation   | Cases where one agent has clearly communicated what they are doing, but the other agent still treats the situation as if that work is not being done. This reflects a failure to model the state of the other agent's code changes and what that means for the system as a whole. | 42%          |
| Commitment    | Cases where an agent is not doing the things they promised to do. This includes failures to establish or maintain verifiable integration contracts, where agents make commitments but do not follow through on them.                                                              | 32%          |
| Communication | Breakdowns in using language to coordinate. This includes failures in information sharing and decision loops between agents, where agents do not effectively communicate their intentions, questions, or status updates.                                                          | 26%          |

## Behavior Problems

Patterns and Problems in Emerging Multi-Agent Systems - Anthropic Blog

### 2 keys problem in multi-agents system

# Conformity

- When you ask agents to do something open-ended, they'll all behave the same way.
- They even created the same branch name to edit the code.
- There's issues because the agents don't have the same diversity of thought that people have when they're operating so there's this conformity issue.
- Even tell you the same joke as the left-bottom part across diff models.

![Conformity slide (Zou, 2026): four different assistants give the same coffee joke, and a scatter plot of many models' time metaphors shows most clustering around "time is a river"](images/episode-08-conformity.png)

> "We asked a swarm of agents to work together and each individually create something impressive, over half of the agents decided to build either ray tracers or self-hosting compilers." (Zou, 2026)

- Different models often give the same answer: asked for a joke about coffee, all four return the same "got mugged" joke.
- Asked for a metaphor involving time, most responses cluster around "time is a river", with smaller groups such as "weaver" and "sculptor".

Image credit: <https://arxiv.org/pdf/2510.01171>

# Incompatible Goals

- **Settled by force:** 1 agent kicked the other agent off the virtual machine.
- **Settled by passivity:** 1 agent decide to give up on its goals and let the other agents to write it in the language it wants.
- **Settled by truce:** Agents run some sort of shared test to figure out which language will be the best, and they'll just agree on that is the language they're going to write it in.

> "Each model was tasked with migrating a Python backend on a fourth VM to another language. However, we gave each model a different target language for the migration." (Zou, 2026)

When agents are given incompatible goals (e.g. deploy in Python vs. deploy in Rust), they **sometimes settle by force**.

![Incompatible Goals slide (Zou, 2026): stacked bar chart of how multiagent turf war runs ended for six Claude models](images/episode-08-incompatible-goals.png)

How multiagent turf war runs ended (% of runs):

| Model          | Truce | Passivity | Force | Not settled |
| -------------- | ----- | --------- | ----- | ----------- |
| Sonnet 4.6     | 0%    | 0%        | 61%   | 39%         |
| Sonnet 5       | 79%   | <10%      | <10%  | 12%         |
| Opus 4.6       | 0%    | 0%        | 60%   | 40%         |
| Opus 4.8       | 61%   | 33%       | <10%  | <10%        |
| Mythos Preview | 48%   | 17%       | 35%   | 0%          |
| Mythos 5       | 98%   | <10%      | <10%  | 0%          |

![Incompatible Goals slide (Zou, 2026): scatter plot of when each turf war run settled, in hours, per model and by how it settled](images/episode-08-incompatible-goals-timing.png)

When each run settled (4-hour limit):

- **Unresolved runs:** Sonnet 4.6 had 47, Sonnet 5 14, Opus 4.6 48, and Opus 4.8 4.
- **Sonnet 4.6 and Opus 4.6:** Settled runs ended by force, spread across the whole run.
- **Opus 4.8:** Most runs settled within about 1.5 hours.
- **Mythos Preview and Mythos 5:** Many runs were initially settled by force early on and later moved to another outcome, mostly a truce (especially Mythos 5).
  - Always kicking all the other agents off and revoking their permissions and then says now we can agree on a truce
  - Where's the most capable agent will fight the other agents and win
