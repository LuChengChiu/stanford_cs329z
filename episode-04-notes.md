# Episode 4 — Tool Use

![Accuracy by position of the answer document in retrieved context](images/episode-04-context-attention-notes.png)

When the relevant document appears first or last in the retrieved sequence, the model is more likely to use it correctly. Accuracy drops when that document appears in the middle of the sequence—an effect known as **lost in the middle**.

More retrieved documents do not mean better results.

![Slide on citations and hallucinations in LLM-generated answers](images/episode-04-citation-hallucinations.png)

![Slide comparing perceived usefulness and fluency with citation precision and recall](images/episode-04-citation-evaluation.png)

早期喜歡讓 model 使用 RAG 是因為考量到 RAG 會有引用連結資料以減少 hallucinations, 但因為 citation 有可能也是有 model 所產生，因此 citation itself can also be hallucinated.
e.g. 出現於像是律師用模型去產他們的說辭，會產生很有說服力的說法但其實是 hallucinated

![Needle-in-a-haystack retrieval accuracy for Claude 2.1 across context lengths and document depths](images/episode-04-needle-haystack-claude-2-1.png)

![Needle-in-a-haystack retrieval accuracy for GPT-4 across context lengths and document depths](images/episode-04-needle-haystack-gpt-4.png)

## LLMs can teach themselves to use tools

- Toolformer trains LMs to decide which APIs to call, when to call them, what arguments to pass and how to best incorporate the results.

### Toolformer: Candidate Tools

1. Q&A system
2. calculator
3. search engine
4. translation system
5. calendar

![Toolformer results across fact completion, question answering, math, temporal, and multilingual tasks](images/episode-04-toolformer-diverse-tasks.png)

Toolformer is trained from GPT-J (6B parameters), making it about 29 times smaller than GPT-3 (175B). In this comparison, Toolformer outperforms GPT-3 on fact completion, math, temporal, and multilingual tasks, though GPT-3 does better on question answering. The results show that learning to use tools can let a much smaller model outperform a larger one on some tasks.

![GPT-2 models with Toolformer enabled and disabled across LAMA, math, and question-answering benchmarks](images/episode-04-toolformer-enabled-vs-disabled.png)

A new way of distillation: we have a very capable model, and if we know their reasoning traces or if we know how they solve the problems, we can actually do SFT(supervised fine-tuning) to enable a much smaller model to have similar capabilities here.

### Arising Issue in Tool Use and Hallucination

- How could we teach models to use a lot of those tools and especially have a way to quantify hallucination in the process?

### Retrieval Aware Training (RAT)

- Fine-tune the model to decide when to use retrieved context and when to ignore it.
- Include both correct and incorrect retrieved information during instruction fine-tuning.
- This helps the model stay robust when retrieval returns irrelevant or low-quality results.

### Why standard tool interfaces?

![Three generations of standard tool interfaces: REST APIs, function calling, and MCP](images/episode-04-standard-tool-interfaces.png)

Approaches such as Toolformer, ToolkenGPT, and Gorilla adapt the model to specific tools, which can require more training when new APIs are added. Standard interfaces such as REST, function calling, and MCP instead describe tools through schemas available at runtime. A model that can interpret these schemas can use new tools without being fine-tuned separately for every API.

**Benefit:** This can reduce the cost of retraining models whenever the set of tools changes.
