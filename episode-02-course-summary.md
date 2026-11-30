# Episode 2 — LLMs for Builders

**Course:** Stanford CS 329Z: Engineering AI Agents  
**Lecture:** LLMs for Builders, September 28, 2026  
**Instructor:** Michael Ryan  
**Materials:** [Slides](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf) · [Recording](https://www.youtube.com/watch?v=Vr1NzH8bT44) · [Course schedule](https://cs329z.stanford.edu/)

## Main idea

An agent builder needs to understand the model's behavior and limits. Choices about decoding, attention, training, inference, output format, and context determine what an agent can do reliably and how much it costs to run.

## Key concepts

### Language models and decoding

A language model assigns probabilities to possible next tokens. Decoding turns those probabilities into generated text. Greedy decoding chooses the most likely token; sampling methods such as temperature, top-k, and top-p change how much variation is allowed. The choice affects repeatability and diversity of an agent's responses.

### Attention and context length

Transformer attention lets tokens use information from other tokens in the context. Standard attention becomes more expensive as sequences grow. Linear and hybrid attention are alternative designs with different efficiency and information-access tradeoffs. A larger context window does not guarantee that the model will use every relevant detail well.

### Training and adaptation

Pretraining teaches broad language patterns. Later training stages adapt a model to follow instructions and perform particular tasks. For an agent, model behavior depends on both the base capabilities learned during pretraining and the behavior shaped by post-training.

### Inference and test-time compute

Inference has a **prefill** stage that processes the input context and a **decode** stage that generates tokens sequentially. The key-value (KV) cache avoids recomputing earlier attention states during decoding, but consumes memory as context grows. More test-time computation—such as longer reasoning or multiple sampled attempts—can improve some results while increasing cost and latency.

### Structured input and output

Agent components often need data in a predictable shape. Structured outputs and constrained decoding can help produce valid formats for tool calls and downstream code. A valid format still needs semantic checks: the fields may be well formed while the content is wrong or incomplete.

### Context engineering

The model sees a constructed context: instructions, conversation history, tool results, retrieved information, and other inputs. Context engineering selects and organizes the information useful for the next decision. Filling the window with everything can make relevant details harder to use; retrieval, summarization, and careful handling of long histories help manage the budget.

## Questions to revisit

1. Which decoding settings fit tasks where consistency matters, and which fit tasks where exploring alternatives matters?
2. How do context length, KV-cache memory, latency, and cost change as an agent works through a long task?
3. What validation is needed after a model produces a structurally valid tool call?

## Suggested readings

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention](https://arxiv.org/abs/2006.16236)
- [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

*Study summary based on the official course schedule and public lecture materials; it is not a transcript.*
