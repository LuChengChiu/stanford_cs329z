# Episode 7 — Agent Memory Architectures

## Learning objectives

- **Recognize** the importance of memory in multi-session/user-facing agent systems.
- **Differentiate** architectures for agent memory based on their design patterns.
- **Identify** ongoing challenges with agent memory.

## Memory is not always accessed

![Chat log of an agent told to check an inbox and only suggest what to archive or delete, then trashing everything older than a cutoff date until the user shouts stop](images/episode-07-memory-not-accessed-inbox.png)

Sometimes memory is not accessed when it is needed. Here the inbox was so long that the context got compacted, and the agent forgot the instruction to check and suggest only ("don't action until I tell you to"). It started deleting all the emails instead.

## Why memory matters

- Memory is essential for long-running, multi-session agents.

### Problems without memory

- **Loss of procedure:** Every time you need to teach the agent the task again.
- **Loss of knowledge:** Important facts, rules, and preferences can be lost between sessions.
  - **Example** Ask me before doing action that cost money, or ask me before doing irreversible actions
- **Loss of progress:** As sessions grow longer the agent can forget what it did, earlier goals, earlier instructions, etc.

### Benefits of agent memory

- **Personalization:** Agents can learn your personal preferences.
- **Learning from experience:** Agents can learn skills in one session and apply them later.
  - **Example** You ask agent to provide location with a store name, agent can remember the approach on how to do that so second time they can follow the earlier workflow on how to do that.
- **Statefulness:** You can continue where you left off in new conversations (e.g. "Open up the proposal we were working on again").

### Cognitive Architectures for Language Agents (CoALA)

![CoALA diagram: procedural memory (LLM and agent code), semantic memory, and episodic memory connect through retrieval and learning to working memory, where reasoning happens; a decision procedure selects actions and observations flow in from dialogue, physical, and digital environments](images/episode-07-cognitive-architecture-memory-types.png)

#### Working memory

- Typically the context window.
- What the agent currently sees and is reasoning over.
- Includes observations, goals, user input, and internal reasoning.
- In the slide's diagram, a context manager wraps the LLM call, deciding what goes into the context window.

#### Episodic memory

![Episodic memory slide: sequences of the agent's past behaviors (trajectories), a store of prior conversations in chatbots, typically raw logs of what occurred, shown as a timestamped memory stream of a simulated character's activities](images/episode-07-episodic-memory.png)

#### Semantic memory

- Stores facts about the world.
- Details about the user, preferences, general knowledge, etc. all fall under semantic memory.
- This is what people typically think of for chatbot memory.

#### Procedural memory

- **Often** describing how to do something.
- But sometimes showing by examples is the best way to show how to do something.

![Procedural memory slide: the set of rules applied to working memory to determine the agent's behavior, essentially the agent's skills and knowledge of how to complete tasks, with an example SKILL.md file having YAML frontmatter and a Markdown body](images/episode-07-procedural-memory.png)

Sometimes long-running agent tasks could have gotten 100s of millions of token ranges or even way more, and the speaker said in the foreseeable future, we still need to do memory management, because models are not good at needle in the haystack tasks over extremely long context so it can be very helpful to have external tools to identify what actually should go into the context.

### Parametric vs. context memory

The difference is where the information is memorized: in the model's weights (parametric) or in the context window (context).

|                | Parametric                                        | Context                                                         |
| -------------- | ------------------------------------------------- | --------------------------------------------------------------- |
| Where it lives | Built into the model weights                      | Added to the model context                                      |
| Semantic       | Pre-trained knowledge                             | Retrieved facts                                                 |
| Procedural     | Instruction following                             | Retrieved skills                                                |
| Episodic       | Not applicable                                    | Retrieved conversations                                         |
| Management     | Can be fine-tuned to add more knowledge or skills | Managed by the context manager to pull the appropriate memories |

## Key questions: what, when, and how?

- **What** will get stored to/retrieved from memory?
  - Facts (specific and general), procedures, conversation progression, ...
- **When** will we trigger the memory storage/retrieval?
  - Agent tools (on-demand), background workers, event-driven, ...
- **How** will we store memories/retrieve from memory?
  - Filesystem, databases (retrieval), knowledge graphs, ...

## Memory systems: filesystem

![Memory systems: filesystem slide. Every memory is a file, the agent can manage its own memories, hierarchy comes by default, and grep, ls, and other bash commands are the memory tools. Diagram maps procedural memory to AGENTS.md and mcp.json, semantic memory to folders with SKILL.md and knowledge files, and episodic memory to dated conversation JSON files](images/episode-07-memory-systems-filesystem.png)

## Pattern overview

- **Learning procedures from experience:** Recall past successful trajectories.
- **Tiered memory hierarchy:** Organize long-term and short-term memory.
- **Reflective memory consolidation:** Reflect on the memories before storing them.
- **Memory maintenance:** Clean up and remove/update old memories.

## Learning procedures from experience

### Voyager (Wang et al., 2023)

![Voyager diagram: an automatic curriculum proposes tasks in Minecraft, an iterative prompting mechanism writes code as actions using environment feedback, execution errors, and self-verification, and verified programs are added to a skill library that is retrieved for new tasks](images/episode-07-voyager.png)

#### Voyager skill library

![Voyager skill library results: a table of prompting iterations to reach wooden, stone, iron, and diamond tools, where ReAct and Reflexion complete none, AutoGPT is slow, and Voyager is fastest and the only method to reach a diamond tool; line charts for crafting a golden sword and collecting a lava bucket show Voyager ahead of Voyager without the skill library and AutoGPT](images/episode-07-voyager-skill-library.png)

#### Limitation

- These procedural memory stores are not robust to dynamic environments. [Cao et al., 2026]
  - If you have a dynamic environment, you have to think about how to maintain the memory.
    - Introduce later on memory maintenance in dynamic environments.
    - One way is to let agent modify its own skill file.
- Skill files are the common solution for generalist user-facing agents (can also be updated).

# Evaluating Agent Memory

## Desiderata for memory benchmarks

- **Realistic:** Both the memory source (haystack) and the queries should reflect real scenarios.
- **Long-context:** No need to benchmark memory on short conversations.
- **Challenging:** If the benchmark is too easy it won't distinguish failures of systems.
- **Verifiable:** We should know when the system succeeds or fails at the task.

## Memory benchmarks overview

- **LoCoMo:** Multi-task benchmark over many long simulated conversations with agents role-playing as users.
- **PersonaMem:** Personal preference based multiple choice over many simulated user conversations with evolving preferences.
- **LongMemEval-v2:** Web agent trajectory detail recall with diverse human-written queries.
- **MemoryArena:** Multi-task verifiable completion benchmark with progressively building subtasks.
  - What if we want to test agents on solving realistic/diverse problems rather than multiple choice?
  - Evaluate the memory agent environment loop

### LoCoMo RAG results

![LoCoMo RAG results table: answer prediction (F1) and recall accuracy (R@k) for RAG-based gpt-3.5-turbo by retrieval unit (dialog, observation, summary) and top-k. Retrieval raises F1 over no retrieval (22.4 overall) to at most about 43, while overall recall reaches up to 84.7. Takeaway: even when models get the right memories they can't always use them](images/episode-07-locomo-rag-results.png)

More retrieval doesn't always mean better answers. For observations, retrieving the top 50 memories gives the highest recall (71.2 overall, up from 56.2 at top 5), but the overall answer F1 drops (40.6, down from 43.3 at top 5). The right memories are in the context, but there is too much context for the model to use them well.

### MemoryArena (He et al., 2026)

![MemoryArena figure: a memory-agent-environment loop (agent action, environment feedback, memory update) and a multi-session workflow where retrieved memory and the subtask instruction feed an LLM agent that acts in the environment, with the memory system organizing and updating memory each session](images/episode-07-memoryarena.png)

#### MemoryArena example: group travel planning

![MemoryArena group travel planning example: subtask 1 plans Tracy's 5-day single-person trip, and subtask 2 has Chelsea join the trip, so her hotel budget and lunch plans depend on Tracy's earlier itinerary; later subtasks continue with more travelers](images/episode-07-memoryarena-group-travel.png)

The task is to plan a group trip. Each subtask brings in a new person (Tracy, then Chelsea, then Emily, ...) with more constraints, some shared and some individual, so the agent has to remember the earlier plans and preferences to satisfy the new ones. Eventually the final trip can be validated against the constraints of every person on it, which makes the benchmark verifiable.

#### MemoryArena results

![MemoryArena results table: success rate and progress score for long-context, memory agent, and RAG systems across web shopping, group travel planning, web search, and math and physics reasoning. All methods score low (all-task average success rate 0.09 to 0.20). Slide takeaways: memory controllers were the weakest method here, there is lots of headroom, and since this is a real and complex task, failure cannot entirely be attributed to memory](images/episode-07-memoryarena-results.png)

# Challenges and Open Problems

- **Choosing what to remember and to forget:** Future relevance is unknown when the memory is created.
- **Trust, privacy, and user control:** Memory is an attack vector for agents. Also user memories have important privacy implications.
  - If you cannot trust the memories, then your agent can behave unexpected ways.
  - Agents can interact with the world without fully understanding what you wish to keep private. Doing so with memory can expose personal details.
- **Using memory correctly:** Many instances of over-personalization due to misused memories.

## Choosing what to remember and what to forget

![Same slide with the question added over the chat: "Memory or joke??? Which aspect to remember?" The agent has to decide whether the pastries remark is a real preference worth remembering or just a joke, and which part of it to keep](images/episode-07-choosing-what-to-remember-joke.png)

## Using memory correctly (Hu et al., 2026)

![Using memory correctly slide: LLMs are sometimes over-eager to use what is in their context; this can be resolved with better retrieval or better training to ignore unimportant context, but neither is fully solved; some users like personalization more than others. Example: asked about young voters and elections, the model ties its answer to retrieved memories about the user's healthy swaps and kids, scoring 0.5 on over-personalization](images/episode-07-using-memory-correctly.png)
