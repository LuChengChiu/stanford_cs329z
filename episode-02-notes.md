# Episode 2 — LLMs for Builders

## Generative vs Discriminative Models

- Generative: Learn to "distinguish" classes
  - Example: what's the difference bw dogs and cats
- Discriminative: Learn "distribution" of data
  - Example: produce an image of a cat and tell you the probability of this sets of pixels is a cat or dog

- LMs are "generative", which means we can simple from them.

## Temperature

Temperature controls the diversity of tokens sampled from a language model's next-token distribution.

- **Lower temperature** makes high-probability tokens more likely, so outputs are more predictable (for example, `T = 0.1` on the slide).
- **Higher temperature** flattens the distribution and gives less likely tokens a better chance, so outputs are more varied (for example, `T = 2.0`).
- `T = 1` leaves the original next-token distribution unchanged.

Technically, temperature scales the model's **logits** before softmax; equivalently, each token probability is raised to the power `1/T` and the results are normalized. This is more precise than dividing the probabilities directly by `T`.

## Pre-training

![Pre-training data pipeline: HTML, text extraction, language identification, filtering, deduplication, and final training data](images/episode-02-pretraining-data-pipeline.png)

### Data mixing

Stage: you really don't know what the heck is in your data.
The idea is that you train a bunch of really models and have some sort of proxy to predict is this distribution of data actually for what you care about and then you optimize the mixture. Example: 30% data come from internet, 20% data come from Github...

## Mid-training

Stage: not looking at data but looking on sample, and kind of having a sense of what data we have.
Change your data mix to be focused more on your target domain (math, code, etc)

## Post-training

Stage: We really knowing what we're training the model on.
![Instruction finetuning examples and generalization to unseen tasks](images/episode-02-instruction-finetuning.png)

### Problems with human feedback

- Human annotators can be unreliable, so their judgments may be inconsistent.
- People have different preferences; the same response may be preferred by one person but not another.
- An individual's preferences can also change over time. For example, someone may prefer version B over A today but choose A when asked the same question a few weeks later.
- Optimizing for human preferences can create bad incentives, such as producing sycophantic or overly authoritative answers.
- Feedback data itself may be sourced unethically.

### Reinforcement learning with verifiable rewards (RLVR)

![RLVR slide showing verifiable rewards, examples, verifier design, and a GRPO training diagram](images/episode-02-rlvr.png)

### Chain-of-thought prompting

![Comparison of standard prompting and chain-of-thought prompting on an arithmetic question](images/episode-02-chain-of-thought.png)

### Reasoning LLMs and "Aha" moments

![Reasoning LLM example showing an Aha moment where the model catches and corrects an algebra mistake](images/episode-02-reasoning-aha-moment.png)

An "Aha" moment occurs when a model notices a mistake in its reasoning and revises its approach. This self-correction can lead to a better solution because the model is less likely to commit to an incorrect intermediate step. In the example above, it catches that the ticket and popcorn prices must add up to $18, corrects its equation, and finds the ticket price is $12.

### Training for different reasoning effort levels

![Slide comparing token-penalty rewards for different effort levels with multi-teacher distillation](images/episode-02-reasoning-effort-training.png)

For Inkling, the reward mechanism has three key parts:

1. **Verifiable environments and base reward.** The model works on tasks whose outcomes can be checked, such as code execution, math problems, or agent loops. Passing tests or solving the problem earns a positive correctness reward; failure earns no reward or a negative score.
2. **Token cost penalty.** Training subtracts a cost proportional to the number of reasoning tokens used. An effort setting such as `low`, `medium`, or `high` changes the penalty weight. The reward can be written as:

   $$\text{Total Reward} = \text{Correctness Score} - (\lambda \times \text{Number of Reasoning Tokens})$$

3. **Proportional reasoning.** Adjusting the penalty multiplier $\lambda$ teaches the model to balance correctness against reasoning length:
   - **Low effort:** A steep penalty encourages a concise, direct reasoning path to the correct answer.
   - **High effort:** A smaller penalty allows more exploration, multi-step reasoning, checking, and self-correction.

#### Inkling vs. Kimi K3

Both approaches train models to adjust their reasoning effort, but they use different token penalties and ways to combine the resulting behaviors.

| Feature       | Thinking Machines' Inkling                                      | Moonshot AI's Kimi K3                                                                            |
| ------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Token penalty | Continuous, linear cost for each reasoning token                | Threshold-based penalty tied to a token budget                                                   |
| Reward        | Task score minus $\lambda$ times the number of reasoning tokens | `+1` if correct, even over budget; `0` if wrong but within budget; `-1` if wrong and over budget |
| Incentive     | Use as few tokens as possible without losing correctness        | Avoid long, unsuccessful reasoning; a correct answer can exceed the budget                       |
| Final model   | One policy trained across effort levels                         | Specialist policies distilled into one student model                                             |

**Inkling:** Each reasoning token has a cost. A larger $\lambda$ at lower effort encourages shorter reasoning; a smaller $\lambda$ at higher effort allows longer reasoning. A single policy is trained across different penalty weights, conditioned on a requested effort level on a continuous scale from `0.2` to `0.99`.

**Kimi K3:** Each effort tier has a target token budget. A correct answer still earns `+1` if it exceeds that budget, while a wrong answer over budget earns `-1` instead of `0`. This discourages long, unproductive reasoning. Nine specialist RL models cover a 3 × 3 matrix of domains (general tasks, general agents, and coding agents) and budgets (low, medium, and high). Multi-teacher distillation combines their behaviors into one student model.

### Self-consistency

![Self-consistency samples multiple reasoning paths and aggregates their final answers without a verifier](images/episode-02-self-consistency.png)

# LLM for Agents

## Constrained decoding

![Finite-state machines for constrained decoding, including a compressed FSM](images/episode-02-constrained-decoding-fsm.png)

![Normalized throughput comparison for constrained decoding implementations](images/episode-02-constrained-decoding-throughput.png)

Constrained decoding can produce output in the exact format you want, while efficient implementations can also make decoding much faster.

This is because the decoder does not need to call the LLM for every token: when the required format determines the next token, it can emit that token directly.

## System One Models

![System One Models slide showing state-action pre-training, action candidates, and zero-shot action classification](images/episode-02-system-one-models.png)

## Classifiers

![Classifier head trained on embeddings to map text to class labels](images/episode-02-classifier-head.png)

1. Training a Custom Classification Head
   Instead of running standard autoregressive decoding over a vocabulary of 128,000 words to generate text token-by-token, you can adapt the architecture by:

Taking the dense vector embeddings from the model's internal hidden states.

Attaching a lightweight, task-specific linear classification head on top.

Training the model to map those embeddings directly to a fixed number of outputs (such as binary sentiment scores).

# Context Engineering

## Context rot

![Context rot: model scores on OOLONG tasks generally decline as context length increases](images/episode-02-context-rot.png)

## Avoid bloat

![Terminal-Bench 2 comparison of agent harnesses showing cost per rollout and success rates](images/episode-02-avoid-bloat.png)
