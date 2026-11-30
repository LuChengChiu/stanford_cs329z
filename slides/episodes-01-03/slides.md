---
theme: default
title: Engineering AI Agents — Episodes 1–2
info: A conference-style teaching deck based on CS329Z personal notes.
colorSchema: dark
aspectRatio: 16/9
transition: fade
---

<div class="hero">
  <div class="eyebrow">Stanford CS329Z / Episodes 01–02</div>
  <h1>Engineering<br><span class="accent">AI agents</span></h1>
  <p class="lede">The agent loop and the model beneath it.</p>
</div>

<!--
Open with the two layers in this talk: the agent loop and the model beneath it. Tell the audience these are engineering choices around a model, not just prompt wording.
-->

---

<div class="section">
  <div class="big-number">01</div>
  <div><div class="eyebrow">Episode 1 / Foundations</div><h1>What are<br><span class="accent">agentic systems?</span></h1><p class="lede">A model in a loop with memory, tools, and an environment.</p></div>
</div>

<!--
An LLM agent observes state, chooses an action, reads the result, and repeats. The model is the decision core, while memory, tools, and the environment make the loop useful.
-->

---

<div class="eyebrow">CS329Z / Snapshot from supplied image</div>
<h2>Special guests: <span class="accent">agent benchmarks</span></h2>
<div class="benchmark-grid">
  <section class="benchmark-card">
    <div class="benchmark-index">01 / TERMINAL TASKS</div>
    <h3>Terminal-Bench <span>4.0</span></h3>
    <p>Benchmark for frontier agent work</p>
    <div class="benchmark-head"><span>Model · agent</span><span>Resolution</span></div>
    <div class="benchmark-row"><span><b>01</b> GPT-6 Astra (max)<small>Codex</small></span><strong>58.2% <small>± 2.8%</small></strong></div>
    <div class="benchmark-row"><span><b>02</b> Fable 5.1 (max)<small>Claude Code</small></span><strong>57.9% <small>± 3.8%</small></strong></div>
    <div class="benchmark-row"><span><b>03</b> Opus 5 (xhigh)<small>Claude Code</small></span><strong>53.9% <small>± 3.2%</small></strong></div>
  </section>
  <section class="benchmark-card">
    <div class="benchmark-index">02 / SOFTWARE ISSUES</div>
    <h3>SWE-bench <span>Verified</span></h3>
    <p>500 human-filtered instances · bash-only view</p>
    <div class="benchmark-head"><span>Model</span><span>Resolved</span></div>
    <div class="benchmark-row"><span><b>01</b> Claude 4.5 Opus (high)</span><strong>76.80%</strong></div>
    <div class="benchmark-row"><span><b>02</b> Gemini 3 Flash (high)</span><strong>75.80%</strong></div>
    <div class="benchmark-row"><span><b>03</b> MiniMax M2.5 (high)</span><strong>75.80%</strong></div>
    <div class="benchmark-row"><span><b>04</b> Claude 4.6 Opus</span><strong>75.60%</strong></div>
    <div class="benchmark-row"><span><b>05</b> Claude 4.5 Opus (medium)</span><strong>74.40%</strong></div>
  </section>
</div>

<!--
These are benchmark snapshots transcribed from the supplied reference image, not live rankings. Terminal-Bench measures terminal-based agent work; SWE-bench Verified focuses on software issue resolution. Compare systems within each benchmark, not the percentages across the two benchmarks.

這堂課會有開發出這兩個 Benchmark 的團隊來分享他們是如何設計這兩個指標，不過我還沒跟到那所以不會出現在此次分享中。
-->

---

<div class="finding-layout">
  <div class="finding-copy">
    <div class="eyebrow">CS329Z / A quick glance</div>
    <h2>Interesting<br><span class="accent">findings</span></h2>
    <p>Homework and exam score distributions</p>
  </div>
  <figure class="finding-figure">
    <img src="/images/homework-exam-ai-score-distributions.png" alt="Two distribution charts: pupils using AI scored higher on homework but lower on exams than pupils who never used AI">
    <figcaption>Chart supplied by presenter</figcaption>
  </figure>
</div>

<!--
The supplied chart compares homework and exam score distributions for pupils who used AI, pupils before using AI, and pupils who never used AI. In the chart, the AI-using group shifts higher on homework but lower on exams. The chart alone does not establish why those differences occurred or whether AI use caused them.
-->

---

<div class="eyebrow">Episode 1 / System anatomy</div>
<h2>Agents: key components</h2>
<div class="agent-diagram">
  <svg class="agent-connectors" viewBox="0 0 892 350" preserveAspectRatio="none" aria-hidden="true">
    <defs><marker id="agent-arrow" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto"><path d="M1 1 L8 4.5 L1 8" fill="none" stroke="#ccff5f" stroke-width="1.8"/></marker></defs>
    <g fill="none" stroke="#ccff5f" stroke-width="2.5" marker-end="url(#agent-arrow)">
      <path d="M150 58 V92"/><path d="M470 58 V92"/>
      <path d="M310 154 V192"/><path d="M310 260 V297"/>
      <path d="M690 136 H628"/><path d="M622 326 H684"/>
    </g>
    <text x="630" y="119">OBSERVE</text><text x="645" y="310">ACT</text>
  </svg>
  <div class="agent-node agent-planning">Planning &amp; reasoning</div>
  <div class="agent-node agent-memory">Memory</div>
  <div class="agent-node agent-core">LLM core</div>
  <div class="agent-node agent-tools"><strong>Tools</strong><span>Retrieval · calculator · code · search · files</span></div>
  <div class="agent-node agent-actions"><strong>Agent actions</strong><span>Tool calls · interactions · responses</span></div>
  <div class="agent-node agent-environment"><strong>Environment</strong><span>Desktop OS<br>Web browser<br>Apps<br>Games<br>Databases</span></div>
</div>

<!--
Use the diagram to name the agent's parts. Planning and memory inform the LLM core. The model selects tools, which produce actions in the outside environment. Observations from that environment return to the model. The next slide shows how an explicit reasoning step changes the action trace.
-->

---

<div class="reasoning-image-stage" @click.stop="$nav.next()">
  <img v-click.hide="1" src="/images/reasoning-without-trace.png" alt="Cooking example showing observations and actions without an explicit reasoning step">
  <img v-click="1" src="/images/reasoning-with-trace.png" alt="The same cooking example with a reasoning step that explains the agent's choice of actions">
</div>

<!--
講者透過很簡單的範例說明為何模型需要 reasoning 來幫助他做事, 因為沒有的話我們看了也不知道原因，有了 reasoning 她才知道要幹麻
-->

---

<div class="eyebrow">Episode 1 / Reasoning</div>
<h2>Act vs. ReAct</h2>
<p class="react-lede"><strong>Act</strong> chooses from the task and observations. <strong>ReAct</strong> reasons between actions, recording what it learned and what to try next. Both observe; ReAct leaves a visible reasoning–acting trace.</p>
<div class="react-points">
  <p>ReAct outperformed Act in the reported comparisons.</p>
  <p>ReAct can help reduce CoT hallucinations.</p>
</div>
<div class="react-table-caption">Reported trace outcomes · ReAct vs. CoT</div>
<table class="react-table">
  <thead><tr><th>Outcome</th><th>Type</th><th>Definition</th><th>ReAct</th><th>CoT</th></tr></thead>
  <tbody>
    <tr><td>Success</td><td>True positive</td><td>Correct reasoning trace and facts</td><td>94%</td><td>86%</td></tr>
    <tr><td>Success</td><td>False positive</td><td>Hallucinated reasoning trace or facts</td><td>6%</td><td>14%</td></tr>
    <tr><td>Failure</td><td>Reasoning error</td><td>Wrong trace; no recovery from repetitive steps</td><td>47%</td><td>16%</td></tr>
    <tr><td>Failure</td><td>Search result error</td><td>Empty or unhelpful search result</td><td>23%</td><td>—</td></tr>
    <tr><td>Failure</td><td>Hallucination</td><td>Hallucinated reasoning trace or facts</td><td>0%</td><td>56%</td></tr>
    <tr><td>Failure</td><td>Label ambiguity</td><td>Correct prediction; imprecise label</td><td>29%</td><td>28%</td></tr>
  </tbody>
</table>

<!--
For example, after an unhelpful search result, Act chooses another action. ReAct can reason that the search term may be wrong, then search again with a revised term.
-->

---

<div class="eyebrow">Episode 1 / Learning from feedback</div>
<h2>Reflexion: learn from feedback</h2>
<p class="reflection-lede">After an attempt, the agent reviews task feedback and writes down what it learned.</p>
<div class="reflection-flow">
  <div class="reflection-step"><b>01 / Attempt</b><span>Act on the current plan</span></div>
  <div class="reflection-arrow">→</div>
  <div class="reflection-step"><b>02 / Feedback</b><span>Read the result or evaluation</span></div>
  <div class="reflection-arrow">→</div>
  <div class="reflection-step"><b>03 / Reflect</b><span>Explain what failed and what to change</span></div>
  <div class="reflection-arrow">→</div>
  <div class="reflection-step"><b>04 / Retry</b><span>Use the written lesson on the next attempt</span></div>
</div>
<p class="reflection-takeaway">The reflection becomes reusable experience.</p>
<p class="source">Based on the Episode 1 notes and Shinn et al. (2023)</p>

<!--
研究發現 reflection 會讓模型產出的結果更好，透過讓模型執行完後去反思前面的執行與 reasoning 來審視是否有錯，而這個可以單純用 prompting 來做到

Reflexion asks the agent to review task feedback and write a natural-language lesson for its next attempt. In the lecture figure, an agent tries to take a pan from the wrong stove burner, sees that nothing happens, then reflects that the pan was on another burner. On its next attempt, it changes the action. The written reflection is stored as experience and used to guide future decisions.
-->

---

<div class="eyebrow">Episode 1 / Collaboration</div>
<h2>When multiple agents help</h2>
<div class="multi-agent-grid">
  <section class="multi-agent-block">
    <div class="multi-agent-label">Earlier motivation / debate</div>
    <div class="multi-agent-voices"><span>Agent A</span><span>Agent B</span><span>Agent C</span></div>
    <div class="multi-agent-arrow">↓</div>
    <div class="multi-agent-result">Combined conclusion</div>
    <p class="multi-agent-description">Different perspectives could strengthen an answer when individual models were less capable.</p>
  </section>
  <section class="multi-agent-block">
    <div class="multi-agent-label">With more capable models</div>
    <p class="multi-agent-caveat">Debate solely for a performance boost may add little.</p>
    <div class="multi-agent-uses">
      <div><b>Parallel work</b><span>Improve efficiency on separate tasks</span></div>
      <div><b>Data access</b><span>Control what each agent can see</span></div>
      <div><b>Specialties</b><span>Let distinct skills cooperate</span></div>
    </div>
  </section>
</div>

<!--
Earlier, when a single model was less capable, multiple agents could debate a problem from different perspectives and combine their reasoning into a stronger final answer. With stronger models, adding agents only to boost performance may offer little benefit. Multi-agent systems can still be useful for parallel work, controlling data access, and cooperation among agents with different specialties.
-->

---

<div class="eyebrow">Episode 1 / Memory</div>
<h2>Memory must be selected, not just stored</h2>
<p class="statement">A thousand saved documents do little if the agent cannot find the <span class="accent">right one</span> for this step.</p>
<div class="rule"></div>
<div class="cols three">
  <div><h3>Working context</h3><p>What the model needs now</p></div>
  <div><h3>Stored memory</h3><p>Prior facts and experiences</p></div>
  <div><h3>Retrieval</h3><p>The selection step between them</p></div>
</div>

<!--
Stored memory is only valuable when the right item is selected for the current task. Explain the difference between what is in the active context, what is stored, and the retrieval step that connects them.

Even now, an agent may struggle to identify which information is relevant to the current task. Simply storing 1,000 documents does not ensure it can find the right context each time; retrieval and selection remain important
-->

---

<div class="eyebrow">Episode 1 / Engineering constraints</div>
<h2>Key challenges in building agents</h2>
<div class="challenge-list">
  <div><b>01</b><h3>Reliability</h3><p>Errors compound across agent steps.</p></div>
  <div><b>02</b><h3>Training</h3><p>Sparse rewards, long horizons, expensive rollouts.</p></div>
  <div><b>03</b><h3>Long tasks</h3><p>Context grows and drifts away from what matters.</p></div>
  <div><b>04</b><h3>Safety</h3><p>Task success does not imply safe behavior.</p></div>
  <div><b>05</b><h3>Evaluation</h3><p>Choose what to measure and how to test it.</p></div>
</div>

<!--
Reliability is a system issue because errors can compound across steps. Training is hard when rewards are sparse, tasks are long, and rollouts are expensive. Long tasks make context grow and drift. Safety must be checked separately from task completion. Evaluation requires deciding which outcomes and behaviors matter. The next two slides examine safety compliance and adversarial attacks.
-->

---

<div class="eyebrow">Episode 1 / Reliability</div>
<h2>Success can hide unsafe behavior</h2>
<div class="figure">
  <div class="copy"><p>An agent can finish a task while taking an unsafe route.</p><p class="muted">Evaluate task completion and safety compliance separately. Long action chains also compound small errors.</p></div>
  <div><img src="/images/episode-01-task-completion-vs-safety.png" alt="Task completion versus safety compliance across agent configurations"><div class="source">Figure from Episode 1 lecture notes</div></div>
</div>

<!--
Task completion and safety compliance are separate outcomes. Ask what unsafe steps an agent could take while still finishing a task. Evaluation should inspect the trajectory, not just the final answer.
-->

---

<figure class="attack-source-figure">
  <img src="/images/episode-01-adversarial-attacks.png" alt="Lecture figure showing adversarial pop-ups in OSWorld and VisualWebArena, with reported click rates of 92.7% and 73.1%">
  <figcaption>Interesting finding</figcaption>
</figure>

<!--
The Episode 1 lecture figure reports an 87% attack success rate for adversarial pop-ups. It shows two examples: 92.7% clicked the injected pop-up in OSWorld, and 73.1% did so in VisualWebArena. The agent can treat untrusted interface content as a request, become distracted, and fail its original task. These percentages describe the cited experimental setups, not all agents or environments.
-->

---

<div class="section">
  <div class="big-number">02</div>
  <div><div class="eyebrow">Episode 2 / Model behavior</div><h1>LLMs for<br><span class="accent">builders</span></h1><p class="lede">Decoding, training, reasoning effort, and context are engineering choices.</p></div>
</div>

<!--
Episode 2 moves beneath the agent loop. Builders need to understand how decoding, training, reasoning effort, output constraints, and context affect reliability and cost.
-->

---

<div class="eyebrow">Episode 2 / Decoding</div>
<h2>Temperature changes output diversity</h2>
<div class="comparison">
  <div><div class="tag">Lower temperature</div><h3>More predictable</h3><p>High-probability next tokens dominate. Useful when consistency matters.</p></div>
  <div><div class="tag">Higher temperature</div><h3>More varied</h3><p>Less likely next tokens get more chance. Useful when exploring alternatives.</p></div>
</div>
<p class="aside">Temperature scales logits before softmax. At T = 1, the original next-token distribution is unchanged.</p>

<!--
Temperature scales logits before softmax. Lower values make high-probability tokens more dominant; higher values increase diversity. Choose settings based on whether consistency or exploration matters.
-->

---

<div class="eyebrow">Episode 2 / Training</div>
<h2>Three stages shape what a model can do</h2>
<figure class="training-pipeline">
  <img src="/images/episode-02-pretraining-data-pipeline-redesigned.png" alt="Redesigned pretraining data pipeline from HTML through text extraction, language identification, rule-based and quality filters, and deduplication to final training data">
</figure>
<div class="training-stages">
  <div><b>Pretraining</b><span>Broad data patterns</span></div>
  <div><b>Mid-training</b><span>Target domains</span></div>
  <div><b>Post-training</b><span>Instructions and preferences</span></div>
</div>

<!--
Pretraining builds broad capability; mid-training shifts toward target domains; post-training shapes instruction-following and preferences. Human feedback can be inconsistent, so the training objective matters.

### Data mixing

Stage: you really don't know what the heck is in your data. The idea is that you train a bunch of really models and have some sort of proxy to predict is this distribution of data actually for what you care about and then you optimize the mixture. Example: 30% data come from internet, 20% data come from Github...

### Mid-training

Stage: not looking at data but looking on sample, and kind of having a sense of what data we have. Change your data mix to be focused more on your target domain (math, code, etc)

### Post-training

Stage: We really knowing what we're training the model on.
-->

---

<div class="eyebrow">Episode 2 / Post-training</div>
<h2>Problems with human feedback</h2>
<div class="feedback-list">
  <div><b>01</b><span>Human annotators can be unreliable.</span></div>
  <div><b>02</b><span>People have different preferences.</span></div>
  <div><b>03</b><span>Optimization can reward sycophancy and unjustified authority.</span></div>
  <div><b>04</b><span>Feedback data can be sourced unethically.</span></div>
</div>

<!--
- Human annotators can be unreliable, so their judgments may be inconsistent.
- People have different preferences; the same response may be preferred by one person but not another.
- An individual's preferences can also change over time. For example, someone may prefer version B over A today but choose A when asked the same question a few weeks later.
- Optimizing for human preferences can create bad incentives, such as producing sycophantic or overly authoritative answers.
- Feedback data itself may be sourced unethically.
-->

---

<div class="eyebrow">Episode 2 / Reinforcement learning</div>
<h2>RLVR: reward verifiable outcomes</h2>
<p class="rlvr-lede">A checker scores the model's output, so training can use task outcomes as rewards.</p>
<div class="rlvr-flow">
  <div class="rlvr-step"><b>Generate</b><span>Sample candidate answers</span></div><div class="rlvr-arrow">→</div>
  <div class="rlvr-step"><b>Verify</b><span>Run objective checks</span></div><div class="rlvr-arrow">→</div>
  <div class="rlvr-step"><b>Reward</b><span>Score the result</span></div><div class="rlvr-arrow">→</div>
  <div class="rlvr-step"><b>Update</b><span>Train the policy</span></div>
</div>
<div class="rlvr-examples-label">Verifiable rewards can come from</div>
<div class="rlvr-examples"><span>Unit tests</span><span>Formal proofs</span><span>Exact match</span><span>System state</span></div>
<p class="rlvr-caution">The verifier defines the target. Design it carefully.</p>

<!--
在強化學習中可以改用可驗證正確答案的方式來取代讓模型去猜測人類想要預期什麼樣的答案，此種方式對於增強模型針對 數學和程式碼的能力較有幫助

Reinforcement learning with verifiable rewards uses checks that can judge a task result. The lecture figure lists unit tests, Lean proofs, exact match, and system state. This is especially useful for math and code. The model generates candidate outputs, a verifier scores them, and the reward guides a policy update. The figure also sketches GRPO as one training approach. Emphasize that a poorly designed verifier can reward the wrong behavior.
-->

---

<figure class="aha-source-figure">
  <img src="/images/episode-02-reasoning-aha-moment.png" alt="Reasoning LLM example: after an incorrect equation for a movie ticket and popcorn, the model notices its mistake, revises the equation, and finds the ticket costs $12">
</figure>

<!--
An "Aha" moment occurs when a model notices a mistake in its reasoning and revises its approach. This self-correction can lead to a better solution because the model is less likely to commit to an incorrect intermediate step. In the example above, it catches that the ticket and popcorn prices must add up to $18, corrects its equation, and finds the ticket price is $12.
-->

---

<figure class="effort-training-figure">
  <img src="/images/episode-02-reasoning-effort-training.png" alt="Training for different reasoning effort levels: Inkling uses a reasoning-token penalty while Kimi K3 combines specialist teachers through distillation">
  <figcaption>Training for different reasoning effort levels</figcaption>
</figure>

<!--
For Inkling, the reward mechanism has three key parts:

1. **Verifiable environments and base reward.** The model works on tasks whose outcomes can be checked, such as code execution, math problems, or agent loops. Passing tests or solving the problem earns a positive correctness reward; failure earns no reward or a negative score.

2. **Token cost penalty.** Training subtracts a cost proportional to the number of reasoning tokens used. An effort setting such as `low`, `medium`, or `high` changes the penalty weight. The reward can be written as:

   Total Reward = Correctness Score − (λ × Number of Reasoning Tokens)

3. **Proportional reasoning.** Adjusting the penalty multiplier `λ` teaches the model to balance correctness against reasoning length:

   - **Low effort:** A steep penalty encourages a concise, direct reasoning path to the correct answer.
   - **High effort:** A smaller penalty allows more exploration, multi-step reasoning, checking, and self-correction.

#### Inkling vs. Kimi K3

Both approaches train models to adjust their reasoning effort, but they use different token penalties and ways to combine the resulting behaviors.

| Feature       | Thinking Machines' Inkling                                | Moonshot AI's Kimi K3                                                                            |
| :------------ | :-------------------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| Token penalty | Continuous, linear cost for each reasoning token          | Threshold-based penalty tied to a token budget                                                   |
| Reward        | Task score minus `λ` times the number of reasoning tokens | `+1` if correct, even over budget; `0` if wrong but within budget; `-1` if wrong and over budget |
| Incentive     | Use as few tokens as possible without losing correctness  | Avoid long, unsuccessful reasoning; a correct answer can exceed the budget                       |
| Final model   | One policy trained across effort levels                   | Specialist policies distilled into one student model                                             |

**Inkling:** Each reasoning token has a cost. A larger `λ` at lower effort encourages shorter reasoning; a smaller `λ` at higher effort allows longer reasoning. A single policy is trained across different penalty weights, conditioned on a requested effort level on a continuous scale from `0.2` to `0.99`.

**Kimi K3:** Each effort tier has a target token budget. A correct answer still earns `+1` if it exceeds that budget, while a wrong answer over budget earns `-1` instead of `0`. This discourages long, unproductive reasoning. Nine specialist RL models cover a 3 × 3 matrix of domains (general tasks, general agents, and coding agents) and budgets (low, medium, and high). Multi-teacher distillation combines their behaviors into one student model.
-->

---

<div class="eyebrow">Episode 2 / Inference</div>
<h2>Constrained decoding</h2>
<p class="constrained-lede">The output format limits what the model can generate next.</p>
<div class="constrained-example">
  <div class="constrained-example-label">Required JSON structure</div>
  <code><span class="constrained-fixed">{&quot;summary&quot;: &quot;</span><span class="constrained-choice">model-generated text</span><span class="constrained-fixed">&quot;}</span></code>
</div>
<div class="constrained-flow">
  <div><b>01 / Define</b><span>A schema or state machine describes legal tokens.</span></div>
  <div><b>02 / Emit</b><span>Produce fixed spans directly when only one continuation is valid.</span></div>
  <div><b>03 / Decode</b><span>Call the model where the content requires a choice.</span></div>
</div>
<p class="constrained-takeaway">Fewer model calls can improve throughput while preserving the required format.</p>

<!--
Constrained decoding can produce output in the exact format you want. A schema or finite-state machine restricts the legal next tokens. When the required format determines the next token, the decoder can emit it directly rather than call the model. The model is still needed for open-ended content, such as the value of the summary field. Efficient implementations can therefore improve throughput; the size of the gain depends on the workload and implementation.
-->

---

<figure class="constrained-throughput-figure">
  <img src="/images/constrained-decoding-throughput-supplied.png" alt="Normalized throughput chart comparing SGLang, vLLM, Guidance, and LMQL across Llama-7B workloads">
  <figcaption>Constrained decoding / throughput</figcaption>
</figure>

<!--
Constrained decoding can produce output in the exact format you want, while efficient implementations can also make decoding much faster.

This is because the decoder does not need to call the LLM for every token: when the required format determines the next token, it can emit that token directly.

This supplied figure compares normalized throughput for SGLang, vLLM, Guidance, and LMQL on several Llama-7B workloads. SGLang is the reference at 1.0 in each group. Use the chart to show that decoder implementation affects speed, including for structured outputs. These are results for the workloads and systems shown, not a universal speed ranking.
-->

---

<figure class="system-one-figure">
  <img src="/images/system-one-models-supplied.png" alt="System One Models diagram showing contrastive state-action pretraining, action candidates, and zero-shot action classification in a Mario example">
</figure>

<!--
This lecture figure presents System One Models as adaptable classifiers for action decisions. It first aligns state and action representations through contrastive state-action pretraining. At decision time, the system creates candidate actions, encodes the current state, scores state-action pairs, and selects an action. In the Mario example, "jump" receives the highest score, 80%. The figure illustrates this particular approach.
-->

---

<div class="eyebrow">Episode 2 / Context engineering</div>
<h2>A bigger window does not guarantee better use</h2>
<div class="figure">
  <div class="copy"><p>As context grows, relevant details can become harder for the model to use.</p><p class="muted">Select and organize instructions, history, tool results, and retrieved evidence for the next decision.</p></div>
  <div><img src="/images/episode-02-context-rot.png" alt="Model scores decline as context length increases on OOLONG tasks"><div class="source">Context rot figure from Episode 2 lecture notes</div></div>
</div>

<!--
A large context window is capacity, not a guarantee of useful attention. Long histories and tool outputs can bury the critical detail. Curate the context for the next decision.
-->

---

<figure class="avoid-bloat-figure">
  <img src="/images/episode-02-avoid-bloat.png" alt="Avoid bloat slide comparing Terminal-Bench 2 rollout cost and success rates for Pi, Codex, and Claude Code harnesses on the same models">
</figure>

<!--
Sometimes a few tools are enough. The figure points out that Pi uses read, write, edit, and bash. The Terminal-Bench 2 chart compares different agent harnesses with the same underlying model, showing both cost per rollout and success rate. Use it to discuss the tradeoff between a lean tool setup, cost, and task performance; the chart does not show one harness winning on every model. These are results from the supplied lecture figure, not live rankings.
-->
