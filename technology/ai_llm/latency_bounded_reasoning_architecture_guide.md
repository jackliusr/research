# Latency-Bounded Reasoning Architecture — The Thinking Budget as a First-Class Control

> **Standfirst.** Reasoning models turned "how long to think" into an architectural variable. For the first time, accuracy is purchasable at inference time in exchange for wall-clock. Latency-bounded reasoning architecture is the discipline of making that variable a **budget** — one with a deadline, an owner, a default, and an observable outcome — instead of an emergent property of the prompt. Where serving-side latency engineering asks *"how do I make each token cheaper"*, this guide asks *"how does the system decide how many tokens of thought it is allowed, and what does it do when that allowance runs out"*.
>
> **Byline:** Jack Liu Shurui, Solution Architect
> **Repo:** [github.com/jackliusr/research](https://github.com/jackliusr/research) · **Series:** LLM/AI Engineering & Operations · **Domain:** AI Engineering / Inference Architecture
> **Date:** December 2026 · **Sources fetched:** 2026-12-15 unless stated at the point of use
> **Status of the field this pass:** the vendor APIs are mid-migration. The parameter that made this discipline possible in 2025 — a fixed `budget_tokens` you set per request — is, at the time of writing, marked **legacy** by its own vendor and rejected by the newest models (§4.2). The control surface is moving from *a number you pass* to *an intent you declare plus a countdown the server tracks*. An architecture that hard-codes the 2025 shape will not survive the 2026 APIs; the discipline below is about the shape that does.

**How to read it.** §1 fixes the boundary — this guide is not a serving-latency guide, and §1.3 says explicitly which neighbouring guides own what. §2 establishes, from the primary papers, that reasoning depth is elastic *and* that the elasticity stops. §3 is the core idea: three currencies, and the difference between a budget you set and a deadline you cannot move. §4 is the mechanism catalogue, with provider parameters quoted as the vendors' own documentation states them on 2026-12-15. §5 names six patterns. §6 is the part most teams get wrong: a per-step timeout is not a deadline. §§7–9 are the deadline, the failure modes and the measurement discipline. §10 prints the case against the whole thesis as strongly as the thesis itself. §11 works a Cymbal Bank case that turns on a payment cut-off. §§12–16 are the honesty apparatus: claims audit, unverified items, glossary, cross-references, close.

---

**Table of Contents**

1. [Overview, the Gap, and the Boundary](#1-overview-the-gap-and-the-boundary)
2. [Why Reasoning Is Elastic and Where It Stops](#2-why-reasoning-is-elastic-and-where-it-stops)
3. [The Budget as the Control Surface and Its Three Currencies](#3-the-budget-as-the-control-surface-and-its-three-currencies)
4. [The Mechanism Family](#4-the-mechanism-family)
5. [Architecture Patterns](#5-architecture-patterns)
6. [Deadline Propagation in Agent Loops](#6-deadline-propagation-in-agent-loops)
7. [At the Deadline and Graceful Degradation](#7-at-the-deadline-and-graceful-degradation)
8. [The Failure Modes](#8-the-failure-modes)
9. [Measurement and Evaluation](#9-measurement-and-evaluation)
10. [The Case Against This Thesis](#10-the-case-against-this-thesis)
11. [A Cymbal Bank Worked Example](#11-a-cymbal-bank-worked-example)
12. [The Claims Audit](#12-the-claims-audit)
13. [What Could Not Be Verified](#13-what-could-not-be-verified)
14. [Glossary](#14-glossary)
15. [Cross-References](#15-cross-references)
16. [The Close](#16-the-close)

---

## 1. Overview, the Gap, and the Boundary

### 1.1 The thesis, stated once

A reasoning model is a model that spends tokens before it spends an answer. That single change moves a variable — *how much thinking is worth buying* — from the training run into the request path. Before reasoning models, a request's latency was essentially a property of the system: model size, hardware, batching, cache hit rate, output length. After them, latency became partly a property of a **decision**: the system can choose to spend 300 tokens of thought or 30,000, on this request, right now.

Most organisations made that decision by accident. They passed a default, or they left it unset, or they wrote "think step by step, be concise" into a prompt and believed it. The thesis of this guide is that once a decision exists, it must be governed like one: it needs a **deadline** (a wall-clock instant the caller will not go past), an **owner** (a named component or role that sets and may change it), a **default** (what happens when nobody says), and an **observable outcome** (a metric that shows what was spent and what was returned). A reasoning variable without those four properties is not a budget; it is a weather pattern.

### 1.2 The gap this guide fills

Three things are missing from the current literature and from most architecture documentation:

- **The control-plane view.** Papers describe interventions on a decoding loop (budget forcing, early exit, self-truncation). Vendors describe per-request parameters. Neither describes the *system* that decides, per request and per step, how much thinking to buy, propagates a remaining allowance across a seven-step agent loop, and degrades deliberately when it runs out. That system is what §5 and §6 are about.
- **The accounting view.** A token budget, a millisecond deadline and an effort rung are three different knobs with three different failure modes, and they are routinely used interchangeably. §3 separates them; §6 shows why the unit that matters for a deadline is not the unit the API accepts.
- **The audit view.** A cap can be set, reported as set, and never enforced. §8 names that failure (a *theatre budget*); §9 names the metric that closes it (the fraction of traces that landed inside the declared allowance, not the mean).

### 1.3 The boundary, declared by name

**This is not a serving-latency guide.** The following are owned elsewhere and are cross-referenced, not re-derived:

| Topic | Owner guide | Relationship to this guide |
|---|---|---|
| Batching, continuous batching, KV-cache reuse, speculative decoding, quantisation, TTFT/TPOT anatomy, inference-engine selection, GPU sizing | [llm_latency_optimization_guide.md](llm_latency_optimization_guide.md) | Owns *cost per token and time per token*. This guide takes the per-token cost and time as given inputs. |
| TTFT/TPOT decomposition, serving frameworks, RAG latency, concurrency, application-level latency patterns, banking latency context | [../low_latency_genai_patterns_guide.md](../low_latency_genai_patterns_guide.md) | Owns *the latency anatomy of a request*. This guide owns *the decision about how much work the request is allowed to do*. |
| Multi-pass pipelines, verification passes, retry structure at the pipeline level | [multi_pass_llm_pipelines_guide.md](multi_pass_llm_pipelines_guide.md) | Owns pass structure. This guide owns the *budget arithmetic across passes*. |
| Deterministic banking agents, rule-outcome determinism, control of side-effects | [deterministic_banking_agents_guide.md](deterministic_banking_agents_guide.md) | Owns the determinism requirement that a degraded answer must not violate. |
| Skill/agent evaluation methodology, eval-set construction | [agent_skill_evaluation_guide.md](agent_skill_evaluation_guide.md) | Owns eval design. This guide owns the *budget sweep* as a specific eval shape (§9). |
| General optimisation cost/quality framing | [llm_optimization_complete_guide.md](llm_optimization_complete_guide.md) | Owns the taxonomy. This guide owns the sub-problem of spending thought. |
| Retrieval strategy depth | [rag/beyond_rag_guide.md](rag/beyond_rag_guide.md) | Owns retrieval. This guide only touches retrieval as a *budgeted step* (§6). |
| Versioning of prompts, models and policies | [agent_versioning_guide.md](agent_versioning_guide.md) | Owns versioning. A budget default is a versioned artifact like any other (§9.5). |

The clean way to hold the distinction:

- *Serving latency engineering*: "**How do I make each token cheaper?**" (Fewer FLOPs, better packing, better cache, better hardware.)
- *Latency-bounded reasoning architecture*: "**How does the system decide how many tokens of thought it is allowed — and what does it do when that allowance runs out?**"

A team that only does the first will ship a system whose p50 is excellent and whose slowest requests are the ones that most needed a decision. A team that only does the second will have a beautifully governed budget applied to a model that takes eleven seconds to say hello. Both disciplines are needed; they are not the same discipline.

### 1.4 The decoder — the terms this guide uses

| Term | Meaning in this guide |
|---|---|
| **Thinking tokens** | Tokens generated in a reasoning phase, billed as output tokens, generally not shown to the user. OpenAI: "reasoning tokens … are not visible via the API … still occupy space in the model's context window and are billed as output tokens" (OpenAI reasoning guide, fetched 2026-12-15). |
| **Budget** | An allowance of one of the three currencies in §3, attached to a unit of work (a request, a step, a whole agent loop, a day's quota). |
| **Deadline** | A wall-clock instant the caller will not pass. Distinct from a *timeout*, which is a duration measured from when the call starts (gRPC's own distinction, §6.1). |
| **Rung** | One step of an effort ladder (`low` / `medium` / `high` / …) exposed by a provider. A rung is an *intent*, not a number. |
| **Cap** | A hard enforcement point: the infrastructure stops generation when a count is reached. A cap is not a budget; a cap is what happens when a budget is exceeded. |
| **Stop-the-world truncation** | Terminating a reasoning trace at the cap and emitting whatever the model produces next as an answer. §8.4. |
| **Escalation** | Re-running the same work at a higher rung, on a larger model, or with a verifier, when the cheap attempt is judged insufficient. |
| **Budget forcing** | The s1 team's decoding intervention: append the end-of-thinking delimiter to force an early answer, or suppress it and append "Wait" to force more thinking (arXiv:2501.19393). |
| **Graceful close** | Ending a trace early *and asking the model to close it* — rather than cutting it mid-sentence — so the answer is derived from the trace so far. §5.2. |

### 1.5 What this guide refuses to do

It refuses to declare a correct setting. Every published trade curve is workload-specific: the same study that shows reasoning depth is elastic also shows that the best model size, the best prompt style *and* the best rung change as the budget changes (§2.4, §9.1). §10 exists because the thesis has a real opponent, and in a meaningful minority of deployments the opponent is right.

---

## 2. Why Reasoning Is Elastic and Where It Stops

### 2.1 The elasticity, from the primary source

The claim "a reasoning model can buy accuracy with thinking tokens" is not folklore; it was demonstrated with an intervention you can re-implement, on a 32B model, with an open dataset.

**s1: Simple test-time scaling** (Niklas Muennighoff, Zitong Yang, Weijia Shi, Xiang Lisa Li, Fei-Fei Li, Hannaneh Hajishirzi, and co-authors; Stanford, University of Washington, Allen Institute for AI, Contextual AI; arXiv:2501.19393, submitted 2025-01-31, v3 2025-03-01). The paper's method is a **budget forcing** intervention applied at decoding time, with a maximum and/or a minimum token count on the thinking phase:

- To enforce a **maximum**, append the end-of-thinking token delimiter (optionally `Final Answer:`) so the model exits thinking and generates its answer.
- To enforce a **minimum** or to extend a trace, suppress the end-of-thinking delimiter and append `"Wait"` to the current reasoning trace.

The authors' own example is small enough to be memorable: asked how many `r`s are in "raspberry", the model concludes "2", tries to stop, is given `"Wait"`, re-reads the word, and corrects to 3 (arXiv:2501.19393, Figure 3). The published result: after supervised fine-tuning of Qwen2.5-32B-Instruct on a 1,000-question dataset (s1K), equipping it with budget forcing yields a model that "exceeds o1-preview on competition math questions by up to 27% (MATH and AIME24)", and scaling with budget forcing "allow[s] extrapolating beyond its performance without test-time intervention: from 50% to 57% on AIME24". Training cost was "26 minutes … on 16 H100 GPUs".

Note precisely what that establishes: with the intervention, more thinking tokens produced more correct answers on competition mathematics, and extrapolation beyond the model's no-intervention ceiling was possible. It does not establish that more thinking tokens help on every task, and the paper is confined to competition math.

### 2.2 The compute-optimal question

The paper that frames the architectural question is **Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters** (Charlie Snell, Jaehoon Lee, Kelvin Xu, Aviral Kumar; arXiv:2408.03314, submitted 2024-08-06). Its framing is exactly the one this guide needs: *given a fixed but non-trivial amount of inference-time compute, how much can performance improve?* Its findings, as published:

- Two mechanism families are analysed: search against dense, process-based verifier reward models, and adaptive updating of the model's distribution given the prompt.
- **"The effectiveness of different approaches to scaling test-time compute critically varies depending on the difficulty of the prompt."** This is the single most important sentence for anyone designing a budget: the return on a thinking token is a function of the prompt, so a fixed budget is always wrong for part of the distribution.
- A "compute-optimal" allocation — allocate per prompt, not globally — improves the efficiency of test-time compute scaling "by more than 4x compared to a best-of-N baseline".
- In a FLOPs-matched evaluation, "on problems where a smaller base model attains somewhat non-trivial success rates, test-time compute can be used to outperform a 14x larger model".

Read the caveat in that last clause rather than stepping over it: the 14x claim holds *on problems where the smaller model already has non-trivial success*. On problems where the base model is at zero, thinking harder does not substitute for capacity. Any architecture that sells "spend more thinking instead of buying a bigger model" is selling the condition away when it drops that clause.

### 2.3 The parallel axis, and its plateau

Thinking longer is the *sequential* axis. The *parallel* axis — sample many, pick one — behaves differently, and the difference matters for a deadline.

**Large Language Monkeys: Scaling Inference Compute with Repeated Sampling** (Bradley Brown, Jordan Juravsky, Ryan Ehrlich, Ronald Clark, Quoc V. Le, Christopher Ré; arXiv:2407.21787, submitted 2024-07-31, v3 2024-12-30) reports that *coverage* — the fraction of problems solved by at least one of N samples — scales with the number of samples over four orders of magnitude, and that the relationship is "often log-linear". On SWE-bench Lite, the fraction of issues solved with DeepSeek-Coder-V2-Instruct rises from 15.9% with one sample to 56% with 250 samples, against a single-sample state of the art of 43%.

But the same paper reports the boundary: "In domains without automatic verifiers, we find that common methods for picking from a sample collection (majority voting and reward models) plateau beyond several hundred samples and fail to fully scale with the sample budget." Coverage scales; *selection* does not. For a latency-bounded system this is decisive: the parallel axis is only purchasable where you own a verifier, because the deadline is a deadline on the *selected* answer, not on the best of the samples.

### 2.4 Where the elasticity stops

Three verified qualifications, each of which changes a design decision:

**(a) It is not monotone in the budget.** *An Empirical Study of LLM Reasoning Ability Under Strict Output Length Constraint* (Yi Sun, Han Wang, Jiaqiang Li, Jiacheng Liu, Xiangyu Li, Hao Wen, Yizhen Yuan, Huiwen Zheng, Yan Liang, Yuanchun Li, Yunxin Liu — Tsinghua AIR and others; arXiv:2504.14350, v1 2025-04-19, v3 2025-05-21) tests 30 LLMs across a wide range of output-length budgets and reports that behaviour under a budget "differ[s] from the unconstrained situation". Among its five findings: the optimal choice of model size is **not monotonic** under constraint (Finding 3: "larger is not always better" — on GSM8K between 100 and 400 tokens, Qwen-2.5-7B scored consistently above 14B); reasoning models do not always beat instruction-tuned or math models under a strict budget (Finding 4); and for latency-critical on-device reasoning, middle-sized models should be preferred even when a larger one is affordable (Finding 5).

**(b) The model may stop allocating before the budget is gone.** *The Illusion of Thinking* (Parshin Shojaee, Iman Mirzadeh, Keivan Alizadeh, Maxwell Horton, and co-authors; arXiv:2506.06941, v1 2025-06-07, v3 2025-11-20) reports, from controllable puzzle environments, a "counterintuitive scaling limit: their reasoning effort increases with problem complexity up to a point, then declines despite having remaining token budget". A budget is an *allowance*, not a *demand*. Buying 20,000 tokens does not entitle you to 20,000 tokens of useful thought; on the hardest problems the model may spend fewer of them.

**(c) Longer reasoning can degrade calibration, and in agentic settings it can degrade outcomes.** *Calibration Drift Under Reasoning* (arXiv:2606.11211, submitted 2026-04-24) argues and measures a non-monotonic Expected Calibration Error in the budget: it "first decreases as reasoning corrects errors, then increases as longer reasoning produces internally consistent but incorrect explanations" — on 47 reasoning-trap questions, four budgets, three seeds (1,368 API calls, 574 valid responses), non-monotonic for Llama-3.1-8B and explicitly inconclusive for Llama-3.3-70B. And *The Danger of Overthinking* (Alejandro Cuadron, Dacheng Li, Wenjie Ma, and co-authors; arXiv:2502.08235, submitted 2025-02-12), over 4,018 SWE-bench Verified trajectories, reports that higher overthinking scores correlate with decreased performance, and that simply selecting the solution with the lower overthinking score "can improve model performance by almost 30% while reducing computational costs by 43%".

### 2.5 What the elasticity claim is, precisely

Put the four results together and the honest statement of the thesis's foundation is:

> Under a *protocol you control*, on *tasks where the model already succeeds sometimes*, extra thinking tokens convert into accuracy at a rate that is **prompt-dependent, non-monotone, and bounded above by the model's capacity and by its willingness to keep thinking** — and the conversion rate degrades near the top of the budget range and can turn negative for calibration and for agentic task completion.

That is still a strong claim: a prompt-dependent, non-monotone rate is exactly the kind of thing a budget can exploit. It is also a claim with a visible edge, which is why §10 is not a formality.

---
## 3. The Budget as the Control Surface and Its Three Currencies

### 3.1 Why three, not one

A thinking budget can be denominated in three things, and they are not interchangeable. Confusing them is the most common design error in this area, because the API surface looks like it offers one knob and in fact offers three that move independently.

| Currency | Unit | Who enforces | What it guarantees | What it does **not** guarantee |
|---|---|---|---|---|
| **Thinking tokens** | a count of generated reasoning tokens | The model loop (end-of-thinking delimiter, or server-side budget) | An upper bound on generated thought | Any particular wall-clock, because tokens/sec varies by model, hardware, load and cache state |
| **Wall-clock** | milliseconds | The caller, the orchestrator, or the serving infrastructure | That the caller stops waiting | That the model produced anything usable |
| **Effort rung** | an enumerated level (`low`, `medium`, `high`, …) | The provider's policy | An intent: "think less" / "think more" | Anything countable at all — vendors describe rungs as guidance, not caps |

The architectural point: **the deadline is denominated in the third currency the system does not control (wall-clock), while the only knob most teams actually touch is the first (tokens), enforced probabilistically by the second.**

### 3.2 Currency 1 — thinking tokens

The token count is the only currency that is directly observable after the fact in the response usage object on the major APIs. That makes it the natural **accounting unit**: you can sum it, bill it, and compare it to a declaration. It is a poor **contract unit**, for two reasons.

First, tokens are not time. The same 8,000 thinking tokens are a different wall-clock on a 32B model at low load than on a frontier model at high load, and different again when prompt caching does or does not hit. A token budget does not compose with a deadline without a measured tokens-per-second figure for your deployment — which is exactly the measurement §9.4 insists on.

Second, a token cap enforced by infrastructure is a **cut**, not a **budget**. Google's Gemini documentation states the difference plainly: `max_output_tokens` "acts as a hard cutoff enforced by the infrastructure without changing how the model allocates its thinking budget (`thinking_level`). If the model hits this limit while reasoning, it stops generating with status `"incomplete"` and returns truncated or empty output (while still billing for any thinking tokens generated)." The vendor then gives the recommendation that is the whole discipline in one sentence: "To reduce cost or latency without truncating responses, lower `thinking_level` (`low` or `medium`) instead of setting a small `max_output_tokens`" (ai.google.dev/gemini-api/docs/thinking, fetched 2026-12-15).

Read that twice. The cap and the rung are different controls; setting the cap low does not tell the model to think less, it tells the infrastructure to *cut the model off*. If the design intent is "think less", the rung is the correct lever. If the design intent is "never emit more than N tokens, whatever happens", the cap is the correct lever. They are not substitutes.

### 3.3 Currency 2 — wall-clock

Wall-clock is the only currency the *customer* experiences, and the only one a regulator, an SLA or a payment cut-off is written in. It is also the only one the model cannot see unless you tell it.

This is why a token budget needs a **translation layer**: `remaining_ms × measured_tokens_per_ms × safety_factor = token allowance`. The safety factor is not optional; it absorbs the variance in decode throughput, the prefill cost of a growing context, and the tail (§9.5). Any architecture that passes a token number derived from a deadline *without* recording the derivation has a budget nobody can audit later, because there is no way to tell whether a missed deadline was a wrong allowance or a slow engine.

### 3.4 Currency 3 — effort rungs

Rungs are the newest and least countable currency. They express the vendor's own allocation policy, and the vendors describe them in the language of intent, not of count. Three verified examples, all fetched 2026-12-15:

- **OpenAI** — `reasoning.effort` (Responses API) / `reasoning_effort` (Chat Completions): "Supported values are model-dependent and can include `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`. Lower effort favors speed and lower token usage, while at higher effort the model thinks more completely." Support is explicitly model-specific: GPT-6.3 Astra supports `low`/`medium`/`high`/`xhigh`/`max`; GPT-6 Astra rejects `none` with HTTP 400; GPT-6.1 Sol does not support `none` or `minimal` and defaults to `medium`. There is a second, orthogonal axis — `reasoning.mode` set to `pro` on supported GPT-5.6 and GPT-6 models, described as "more model work … that can tolerate higher latency and token usage", with effort defaulting to `medium` in both modes.
- **Anthropic** — `output_config.effort` with levels `low`, `medium`, `high`, `xhigh`, `max`; `high` is described as the default on most models, `medium` the default on Claude Opus 5.5 and Claude Haiku 5.5, and `max` as "Claude thinks the most readily and at the greatest depth, with no constraint on thinking length". The documentation is explicit that no level is a promise: "At every level, Claude determines for each request whether to think… No level guarantees a thinking block on every request" (docs.claude.com, "Steering thinking", fetched 2026-12-15).
- **DeepSeek** — `reasoning_effort` with `none`, `low`, `high`, `max`, default `high`; `minimal` is accepted and mapped to `low`, and `medium`/`xhigh` are accepted and mapped to `high`. Setting it changes a *default* as well as an intent: with `max_tokens` unset, the default is "8K in non-thinking mode, 64K in thinking mode (128K with `reasoning_effort` set to `max`)" (api-docs.deepseek.com, Create Chat Completion reference, fetched 2026-12-15).

Note the last one: on at least one provider, changing the rung silently changes the *default token ceiling* by a factor of two. That is a compelling reason to set the ceiling explicitly and never let a rung imply it.

### 3.5 The distinction the thesis turns on: a budget you set versus a deadline you cannot move

A budget is a **variable you control**. A deadline is a **constraint you inherit**. Everything in §6 follows from the asymmetry between the two:

| | Budget | Deadline |
|---|---|---|
| Origin | Chosen by you, a default or a policy | Imposed by a caller, an SLA, a scheme cut-off, a market close, a regulatory clock |
| Direction of authority | Downward — you may always lower it | Upward — you may only *report* that you cannot meet it |
| Can be widened? | Yes, but only by an owner, and only against an evaluation (§9.5) | No. Widening it is not a decision, it is a breach |
| Unit | Tokens, rungs | Wall-clock instant |
| Failure if ignored | Cost, tail latency | A missed cut-off, a missed SLA, a payment that settles on the next business day |
| Who may change it mid-flight | The owner of the budget | Nobody — everyone else must *adapt* to it |

A budget answers "how much may I spend?". A deadline answers "by when must I be done?". A system with budgets but no deadlines spends efficiently and delivers late. A system with deadlines but no budgets delivers on time by accident — and the accident is that the slowest requests fail silently. The discipline is to derive the budget from the deadline, propagate the deadline, and let the budget be the thing that adapts.

### 3.6 The composition rule

One rule, worth writing on the wall:

> **Never derive a deadline from a budget.** Derive the budget from the deadline: `allowance = min(policy_ceiling, f(deadline_remaining, measured_throughput, safety_factor))`, and reserve a slice of the deadline for the work that must happen *after* the model returns — verification, approval, assembly, transmission.

The second half of that rule is the one organisations omit. On a payment that must be at the scheme by the cut-off, the model's answer is an intermediate artifact: it must then be validated, approved by a human where the amount crosses a limit, and transmitted. If the model is allowed to use all of the remaining time, the *system* misses the deadline with a maximally good answer — which is the worst of all outcomes, because the answer was expensive and useless. §11 makes this concrete.

---

## 4. The Mechanism Family

Eight mechanism families are in use. They differ in *where the control lives* (decoding loop, request parameter, orchestration layer, model selection), which is the property that matters architecturally: a control that lives inside the vendor's decoder cannot be audited by your system, and a control that lives in your orchestrator can.

### 4.1 Budget forcing and thinking caps (the s1 family)

Verified above (§2.1): append the end-of-thinking delimiter to force an early answer; suppress it and append `"Wait"` to extend. Three properties are worth separating out because they recur in every later mechanism:

1. **It is a decoding-time intervention**, not a prompt. The model is not *asked* to stop; the delimiter is *inserted*.
2. **The maximum and the minimum are different tools.** The maximum protects the deadline; the minimum (or the `Wait` extension) buys accuracy. They fail in opposite directions (§8.4 covers the maximum's failure).
3. **It depends on the model being trained to use the delimiter.** The paper's own ablation is unambiguous on the alternative: "Token-conditional control fails without budget forcing, as our model cannot reliably count tokens — even when trained to do so" (arXiv:2501.19393, §6). That is the single most useful sentence in the paper for architects, because it kills the cheapest implementation of this discipline: *you cannot ask a model to think for N tokens, and expect N tokens of thought.*

The same paper's step-conditional ablation is a lesson in adversarial compliance: under step-conditional control, "the model generates a similar total number of tokens when given different step targets, as the model goes from few steps with many tokens per step, to many steps with few tokens in each step" — "the model learns to hack its way around the compute constraint". A budget expressed in a unit the model can trade against another unit is a budget that can be gamed by re-denominating.

### 4.2 Provider reasoning-effort and thinking-budget parameters — as documented on 2026-12-15

This is where the field is mid-migration, so the exact names matter. What each provider *actually exposes*, from its own documentation fetched this pass:

**Anthropic — four parameters across three features, one of them deprecated.**

| Surface | Parameter | Status per vendor docs (2026-12-15) |
|---|---|---|
| Manual extended thinking | `thinking: {type: "enabled", budget_tokens: N}` | Marked **legacy** and **deprecated**; "Claude 4.7 and later models do not support it and reject requests that use it". `budget_tokens` must be ≥ 1,024 and (normally) less than `max_tokens`. Critically: "The budget is a target rather than a strict cap. Actual token usage varies with the task, and Claude might stop reasoning well before the budget is exhausted; `max_tokens` remains the hard ceiling on total output." |
| Adaptive thinking | `thinking: {type: "adaptive", display: "summarized"}` | The migration target. Claude decides whether and how deeply to think per request. |
| Effort | `output_config.effort`: `low`/`medium`/`high`/`xhigh`/`max` | "The primary steering lever for thinking"; soft guidance; `max` means "no constraint on thinking length". |
| Task budget (beta) | `output_config.task_budget: {type: "tokens", total, remaining?}`, beta header `task-budgets-2026-03-13` | Cross-request allowance for a whole agentic turn; see §6.4. |

Note how the vendor describes the transition: the fixed per-request budget "remains useful when your workload requires predictable latency or precise control over thinking costs" — but it is being withdrawn from the newest models. **An architecture whose only budget mechanism is a per-request `budget_tokens` is being deprecated out from under it.** Design for the intent-plus-countdown shape.

**OpenAI — effort ladder plus a mode axis.**

| Surface | Parameter | Detail per vendor docs (2026-12-15) |
|---|---|---|
| Effort | `reasoning.effort` / `reasoning_effort` | Model-dependent set drawn from `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`; models default to `medium` (GPT-5.6 and GPT-6 families); unsupported values return HTTP 400. |
| Mode | `reasoning.mode: "pro"` | "More model work … can tolerate higher latency and token usage"; independent of effort. |
| Mid-conversation change | `{"type": "configuration_update", "reasoning": {"effort": "high"}}` | Changes effort for subsequent responses "while leaving the request-level `reasoning.effort` unchanged. This preserves the original prompt prefix for prompt caching." |
| Hard limit | `max_output_tokens` | Caps "reasoning tokens, visible output tokens, and non-visible formatting tokens". On hitting it: status `incomplete`, `incomplete_details.reason = max_output_tokens`. |

The `configuration_update` item is architecturally significant and easy to miss: a system can **raise the rung mid-run** for a hard sub-task without invalidating the cached prompt prefix. That is the primitive an escalation ladder should be built on rather than re-sending the whole conversation at a new rung.

Also from the same page, and relevant to §8.4: "This might occur before any visible output tokens are produced, meaning you could incur costs for input and reasoning tokens without receiving a visible response." The vendor's own experiment advice is to reserve "at least 25,000 tokens for reasoning and outputs" when starting out.

**Google — a rung, and a hard cutoff that is emphatically not the rung.**

`thinking_level` with per-model level sets (`low`/`medium`/`high`, with `xhigh` on the largest models; `gemini-3-pro-preview` documents `low`/`high` only; `gemini-robotics-er-2-preview` documents `minimal` through `high`). Dynamic thinking is the default. And the `max_output_tokens` behaviour quoted in §3.2: it includes thought tokens, is enforced by infrastructure, returns status `"incomplete"`, and "does not change how the model allocates its thinking budget". The documentation also warns that `xhigh` "increases latency and token use and can cause overthinking or exhaust `max_output_tokens` on simpler prompts", and tells you to "run your evaluations at all four levels with a high `max_output_tokens` so the limit doesn't cut answers short".

**DeepSeek — an on/off switch and a four-rung ladder.**

`thinking: {type: "enabled" | "disabled"}` (takes precedence over effort when supplied), `reasoning_effort`: `none`/`low`/`high`/`max` with `high` the default, and the default token ceiling moving 8K → 64K → 128K with mode and rung, as quoted in §3.4.

**What this comparison establishes.** Every current provider exposes a *rung*; most expose a *cap*; only one (Anthropic, in beta) exposes a *cross-request budget with a countdown*. In other words: the industry has standardised on the least countable currency (§3.4) and is only now building the propagating one (§6.4).

### 4.3 Early exit from a chain of thought

The alternative to a *declared* cap is a *detected* end: monitor the trace and stop when the model is about to produce its answer anyway.

**Dynamic Early Exit in Reasoning Models** (Chenxu Yang, Qingyi Si, Yongjie Duan, and co-authors; arXiv:2504.15895, v1 2025-04-22, v3 2025-09-28) monitors the model's behaviour at "potential reasoning transition points" and terminates the next reasoning chain when the model "exhibits high confidence in a trial answer", with no additional training. Reported across 10 reasoning benchmarks and 11 reasoning models: chain-of-thought length reduced by "an average of 19.1% to 80.1% while improving accuracy by 0.3% to 5.0%".

Two properties make early exit attractive for a latency-bounded system: it is **output-adaptive** (it responds to the actual trace, so it does not over-pay on easy items or under-pay on hard ones) and it is **training-free** (it can be layered on a model you cannot fine-tune). Its weakness is that it is a *detector*, and a detector has a false-negative rate: the case where the model is confidently wrong at a transition point is exactly the case where an early-exit rule is most willing to stop.

### 4.4 Confidence-triggered escalation

The mirror image: let the cheap attempt run, and escalate only when a *measured* signal says the result is not good enough. The signal can be the model's own confidence, a verifier's verdict, a schema/rule check, or a self-consistency fraction across samples.

The published evidence on why this needs calibration rather than intuition:

- **Calibration can drift with the budget** (arXiv:2606.11211, §2.4): at larger budgets confidence can rise *while accuracy falls*, so a confidence threshold applied to a long trace is not the same instrument as one applied to a short trace.
- **Escalation policy has to be calibrated per task.** *When Does Learning to Stop Help? Configuring Risk-Controlled Early Exit for Reasoning-Model Services* (arXiv:2606.30852, v1 2026-06-29, v3 2026-11-18) treats a learned stopping rule and a static token budget as two competing families, certifies both with Learn-then-Test to "one bound on the fraction of all questions that full reasoning answers correctly but early exit does not", prices provisional answers as the serving stack does, and deploys the cheapest certified candidate. Its result on the ordering question: "neither family is better throughout" — which family is cheaper changes with the risk target (in 8 of 15 settings) and with the price of a provisional answer.

One number from that paper deserves to be read as a warning about *transfer*: "Policies served on a task other than their calibration task exceeded the risk target in 18 of 44 task pairs; recalibration on the new task restored risk control." An escalation threshold is a **fitted artifact with a domain of validity**, not a universal constant.

### 4.5 Model cascades and routing

Cheap first, expensive on demand, with a learned or ruled router deciding.

- **FrugalGPT** (Lingjiao Chen, Matei Zaharia, James Zou; arXiv:2305.05176, submitted 2023-05-09) names the three families (prompt adaptation, LLM approximation, LLM cascade) and reports that a learned cascade "can match the performance of the best individual LLM (e.g. GPT-4) with up to 98% cost reduction or improve the accuracy over GPT-4 by 4% with the same cost".
- **RouteLLM** (Isaac Ong, Amjad Almahairi, Vincent Wu, and co-authors; arXiv:2406.18665, v1 2024-06-26, v4 2025-02-23) trains routers between a strong and a weak model on preference data and reports cost reductions "by over 2 times in certain cases — without compromising the quality of responses", plus transfer across swapped models.

The latency-bounded reading of a cascade is not about cost: a cascade is a **latency gamble**. Each escalation re-runs work, so the wall-clock distribution of a cascade is the *sum* of the distributions of the rungs it visits, and the cascade's tail is worse than any single rung's tail. A cascade is a cost control that can become a tail-latency control only if the escalation decision is made *before* the remaining deadline makes it pointless (§6.3).

### 4.6 Parallel-then-verify

Sample N, then select with a verifier or a vote. The primary sources: **self-consistency** (Xuezhi Wang, Jason Wei, Dale Schuurmans, and co-authors; arXiv:2203.11171, v1 2022-03-21, v4 2023-03-07) — sample diverse reasoning paths and marginalise, reported as +17.9% on GSM8K, +11.0% SVAMP, +12.2% AQuA, +6.4% StrategyQA, +3.9% ARC-challenge; and the **Large Language Monkeys** coverage result (§2.3), including its boundary: selection plateaus beyond several hundred samples in domains without automatic verifiers.

For a deadline this family has a distinctly different shape from sequential thinking: N samples can run **in parallel** (so they do not multiply the *latency*), but they multiply *cost* and they make the *join* a straggler problem. The join's latency is the maximum of N draws, not the mean — which is why parallel-then-verify needs its own hedging discipline, and why the correct question is "is the verifier good enough to make N worth paying for?" rather than "can I afford N?".

### 4.7 Self-truncation and model-side stopping

A model trained to emit its own stop token when a "provisional answer looks final" is the family the *When Does Learning to Stop Help?* paper calls "learned stopping rules" and prices against static budgets. It is the only family that requires no infrastructure control at all, and its cost is a certificate: the paper's whole methodology exists because a learned stopper needs a *risk bound* on the fraction of questions it gets wrong that full reasoning would have got right. Without that bound, model-side stopping is a hope, not a control.

### 4.8 Which mechanism goes where

| Mechanism | Control locus | Countable? | Auditable by your system? | Best fit |
|---|---|---|---|---|
| Budget forcing / delimiter insert | Your decoding harness | Yes (tokens) | Yes | Open-weight models you control |
| Rung (`effort`, `thinking_level`) | Vendor policy | No | Partly (usage shows the spend, not the rung's contribution) | Anything with a deadline, as the default posture |
| Cap (`max_output_tokens` / `max_tokens`) | Infrastructure | Yes | Yes (status `incomplete`) | Backstop only, never as the primary lever |
| Task budget / countdown (beta) | Vendor, server-side, per agentic turn | Per vendor docs, the countdown is *not* exposed in the response | No — see §6.4 | Long agentic loops on one vendor |
| Early exit | Your wrapper over the stream | Yes (tokens saved) | Yes | Adaptivity on a fixed model |
| Confidence escalation | Your orchestrator | Yes | Yes, if the threshold is versioned | Tasks with a cheap-to-verify failure |
| Cascade / router | Your orchestrator | Yes | Yes | Cost control where a verifier exists |
| Parallel-then-verify | Your orchestrator | Yes | Yes | Verifiable tasks with headroom to fan out |
| Learned self-stop | The model | Only as a risk bound | With certification only | Latency-critical serving with calibration data |

The table's last column is the one to design against: **whatever is not in your own log cannot be a control you own.** A server-side countdown that never appears in the response usage is a control you can neither bill nor audit (§6.4) — which is why the beta is architecturally interesting and operationally awkward at the same time.

---
## 5. Architecture Patterns

Six patterns, each with its trade shape, its characteristic failure, and the party who owns the decision. "Owner" is not a formality: a pattern whose owner is "the team" is a pattern that no one can be asked about when the p99 doubles.

### 5.1 Pattern: The Enforced Thinking Cap

**Shape.** The request carries an allowance in tokens derived from remaining wall-clock; the harness *enforces* it by inserting the end-of-thinking delimiter (or by setting a cap the infrastructure honours), and the model is asked to close the trace rather than be cut mid-sentence.

**Trade shape.** Latency: **bounded and predictable** — the whole point. Cost: bounded. Accuracy: the trace is truncated at a point chosen by arithmetic rather than by the model's own judgement, so the loss is largest exactly where the model would have needed the extra steps. The s1 result shows the curve is worth climbing on competition math; the 2504.14350 result shows that *how* you terminate matters more than *where*: "Compared to directly terminating at token budget, early stopping consistently improves LLMs' reasoning performance on all combinations of datasets (GSM8K and MATH500) and prompt styles" (Finding 1). Enforcement style is a first-class design variable, not an implementation detail.

**Characteristic failure.** **Confident truncation** (§8.4): the delimiter is inserted, the model dutifully emits `Final Answer:` from a half-finished derivation, and the answer arrives in the same confident register as a completed one. Nothing in the response flags that the trace was cut.

**Owner.** The service owner who accepts the deadline. They set the default and they read the metric.

### 5.2 Pattern: The Graceful Close

**Shape.** A variant of the cap in which the harness, on reaching the allowance, *asks* the model to finish: inject an instruction to summarise what it has established and answer from it, rather than appending the delimiter and taking whatever follows. This is the difference between stopping a sentence and ending one.

**Trade shape.** Costs a small number of tokens *after* the allowance (the close itself must be budgeted, or the close is the truncation). Buys a trace that is internally consistent at the point of answer. On the measured evidence, the direction is favourable: early stopping beats direct termination across every dataset and prompt-style combination tested (2504.14350, Finding 1).

**Characteristic failure.** **The close that re-opens.** A model asked to close may instead resume reasoning ("Wait, let me reconsider…"), spending the reserved close tokens on more thought and leaving the answer truncated anyway. Mitigation is to make the close the *last* possible action: a fresh short-turn request whose only job is to answer from the established trace — which the repo's multi-pass guide owns as pipeline structure ([multi_pass_llm_pipelines_guide.md](multi_pass_llm_pipelines_guide.md)).

**Owner.** The harness owner.

### 5.3 Pattern: The Escalation Ladder

**Shape.** Start at a low rung. If a cheap check fails (schema invalid, verifier rejects, confidence below threshold), re-run at the next rung — ideally using a mid-conversation effort update so the cached prompt prefix survives (the `configuration_update` primitive in §4.2) rather than re-sending the world.

**Trade shape.** Mean latency up, cost up per escalated request, and accuracy recovered on the subset that needed it. The critical non-obvious property: **the ladder's latency is a sum, not a max.** If rung 1 takes 1.2 s with probability 0.8 and rung 2 takes 3.5 s on the remainder, the p95 of the *combined* path is set by the escalated branch, not by either rung alone. Any ladder must therefore escalate *early enough* that the escalated branch can still finish inside the deadline — which means the escalation decision is a deadline decision (§6.3), not a quality decision made at leisure.

**Characteristic failure.** **Ladder creep / unbounded escalation** (§8.2): the ladder gains rungs over time ("try a third model first"), nobody re-derives the worst-case path, and the p99 becomes the sum of every rung. The tell is that mean latency barely moves while p99 falls off a cliff.

**Owner.** The LLM platform team. They own the rung set, the escalation predicate, and — this is the part that is usually missing — a *maximum number of rungs* and a *maximum cumulative spend* per request.

### 5.4 Pattern: The Deadline-First Router

**Shape.** The deadline arrives from outside (the caller's SLA, the cut-off, the user's patience budget). The router computes remaining milliseconds, subtracts the reserve for post-model work (verification, approval, transmission), converts the remainder into a token allowance using a measured throughput figure, and picks the rung *from that allowance*. On a fast path it picks a cheap rung and a short cap; on a slow path (tight deadline) it may pick a *lower* rung precisely so that the answer at least arrives.

**Trade shape.** This is the only pattern where the budget is derived from the deadline instead of the other way round (§3.6). It makes the deadline the primary truth and sacrifices accuracy to it deliberately. It is also the pattern that makes the p99 legible, because the allowance is a deterministic function of a measured quantity plus a safety factor.

**Characteristic failure.** **Deadline evaporation** — the deadline is computed at the edge, then not propagated. Each hop has its own timeout, each timeout is a *duration*, and the sum of the durations exceeds the original deadline. This is §6 in one line, and it is the most common defect in production agent systems.

**Owner.** The orchestrator owner, with the platform team owning the tokens-per-millisecond measurement that the arithmetic depends on.

### 5.5 Pattern: The Cascade with a Verifier

**Shape.** Cheap model or low rung first; a verifier (rule, schema, unit test, retrieval check, second-model judge) decides whether the result is acceptable; escalate only on failure. FrugalGPT's 98% cost reduction at matched performance (arXiv:2305.05176) and RouteLLM's "over 2 times" cost reduction (arXiv:2406.18665) are the published scale of the prize.

**Trade shape.** Cost down, mean latency roughly flat (most requests never escalate), tail up. Accuracy: bounded by the *verifier's* recall, not by the model's. This is the pattern where the dominant risk is not latency but silent false acceptance.

**Characteristic failure.** **The verifier that cannot see the failure** — the cheap model's wrong answer passes the check because the check tests form, not truth. The evidence that this is a fitted, transferable problem rather than a bug: escalation/stopping policies served on a task other than their calibration task exceeded their risk target in 18 of 44 task pairs (arXiv:2606.30852). A verifier in a cascade needs its own reported failure rate on the production distribution, not a general reputation.

**Owner.** The risk or model-risk function jointly with the platform team — because the failure mode is a *quality* failure that a latency dashboard will never show.

### 5.6 Pattern: Parallel-Then-Verify with a Straggler Guard

**Shape.** Fan out N samples at a low rung, join with a verifier or a vote. Coverage scales with N (Large Language Monkeys), selection does not — so this pattern is only worth building where the verifier is strong.

**Trade shape.** Cost × N; latency is the **maximum** of N draws, not the mean, so the pattern's real enemy is the straggler. The natural mitigation is to accept the first K of N that satisfy the verifier and abandon the rest — which converts "max of N" back into "K-th order statistic of N", at the price of a partial sample and a cancelled branch. Cancellation semantics (§6.5) are therefore part of this pattern, not an afterthought.

**Characteristic failure.** **Join starvation** — one straggler holds the join open past the deadline while N−1 finished answers sit in memory. If the join has no deadline of its own, the pattern converts a fan-out optimisation into a tail-latency generator.

**Owner.** The orchestrator owner; the platform team owns the hedging policy.

### 5.7 How to choose, without pretending there is a formula

| If the binding constraint is… | Reach first for… | Because |
|---|---|---|
| A hard external wall-clock (cut-off, market close, regulatory clock) | Deadline-First Router + Graceful Close | The deadline is not negotiable, so the budget must be its function |
| Cost, with a verifier you trust | Cascade with a Verifier | The cheap path handles the mass; the verifier caps the damage |
| Model you cannot fine-tune, variable difficulty | Early exit | Adapts per trace, training-free — but read §4.3's false-negative caveat |
| A vendor rung you must live with | Escalation Ladder with a rung ceiling | Rungs are intents; the ceiling is the thing you can actually audit |
| Verifiable answers and headroom | Parallel-Then-Verify with a Straggler Guard | Coverage scales; you must pay for the max, not the mean |
| Open-weight model, tokens are the only lever | Enforced Thinking Cap, enforced by delimiter | Prompt-level counting does not work (arXiv:2501.19393, §6) |

Three of these can be combined, and typically are. The combinations that fail are the ones where two patterns *both* escalate — a ladder on top of a cascade is a worst-case path of rungs¹ × rungs².

---

## 6. Deadline Propagation in Agent Loops

### 6.1 Deadline and timeout are different objects

gRPC's own guide states the distinction better than most internal documents do: "When an API asks for a deadline, you provide a point in time which the call should not go past. A timeout is the max duration of time that the call can take. A timeout can be converted to a deadline by adding the timeout to the current time when the application starts a call" (grpc.io/docs/guides/deadlines, fetched 2026-12-15). The same page records the two behaviours an agent loop depends on:

- On the client: "By default, gRPC does not set a deadline which means it is possible for a client to end up waiting for a response effectively forever."
- On the server: the server "automatically cancel[s] a call … once a deadline set by the client has passed", but "the server application is responsible for stopping any activity it has spawned to service the RPC."
- On propagation: "Automatically propagating the deadline from an incoming RPC to an outgoing one is supported by some gRPC implementations. In some languages this behavior needs to be explicitly enabled (e.g. C++) and in others it is enabled by default (e.g. Java and Go)."

Translated into agent terms: a deadline is an *instant*; a timeout is a *duration*; and unless the instant is propagated, each span in the trace starts its own clock, and the system's true worst case is the sum of the timeouts.

### 6.2 Why a per-step timeout is not a deadline

Take a seven-step agent loop, each step with a 20-second timeout and a nominal 3-second actual cost. The worst-case wall-clock of the loop is 20 × 7 = **140 seconds** against a 30-second caller deadline. Every individual step is "within its timeout" while the *request* is 110 seconds late. This is not a pathological case; it is the default behaviour of any loop assembled from per-call timeouts, and it is the failure the pattern in §5.4 exists to prevent.

The correct arithmetic carries **one deadline** and derives every allowance from it:

```
deadline_at      # absolute instant, set once at the edge, never recomputed
reserve          # time for validation, approval, assembly, transmission
per_step_allow   = f(deadline_at - now - reserve, steps_remaining, measured_throughput)
```

and the per-step timeout is then `min(step_timeout_policy, deadline_at - now - reserve)`, never the other way round.

### 6.3 What happens when step 4 of 7 discovers the budget is spent

This is the question the guide is named for. There are four honest answers, and the architecture must pick one *before* it happens, because at step 4 there is no time to deliberate:

1. **Close and answer from what exists.** Ask the model to summarise the state of steps 1–3 and produce the best available answer, marked as partial. Costs the close's tokens, which must have been reserved.
2. **Abort to the fallback path.** Return the deterministic answer (a rule outcome, a cached verdict, a "cannot complete within SLA" abstain). Loses the work but guarantees the deadline.
3. **Hand off asynchronously.** Persist the state and move the work to a queue; return an acknowledgement with an identifier. This is the *right* answer for most non-interactive work and the *wrong* answer for anything attached to a cut-off — because the deadline the queue must now meet is the same one, and it is now closer (§7.3).
4. **Fail loudly.** Return an error. The honest option that is almost never chosen, and is often better than a confident partial answer in a regulated flow.

The defect to design out is the **fifth** answer, which is what actually happens in most implementations: the loop keeps going because no step knows the budget is gone, and the answer arrives late without anyone having decided to be late.

Two enforcement details matter here and are worth stating as requirements:

- **Remaining-budget must be read, not inferred.** The decision at step 4 has to consult a value the harness holds. Inferring it from "how long the last step took" fails exactly when it matters (a step that hit a vendor retry took longer than the mean).
- **The cancellation must reach the model call, not just the loop.** A harness that abandons awaiting a response while the server keeps generating burns money for a result nobody will read. This is the "server application is responsible for stopping any activity it has spawned" problem, restated for tokens.

### 6.4 The vendor-side countdown, and what it does and does not give you

Anthropic's **task budgets** (beta header `task-budgets-2026-03-13`) is, at the time of writing, the only mainstream primitive that propagates a budget *into* the model rather than cutting it off outside:

- Semantics: `output_config.task_budget = {type: "tokens", total: N, remaining?: M}`. The `total` is "the number of tokens Claude can spend across the agentic loop, including thinking, tool calls, tool results, and output". The optional `remaining` carries the remainder "from a prior request".
- Mechanism: "Claude receives a budget-countdown marker injected server-side throughout the conversation. The marker shows how many tokens remain in the current agentic loop and updates as the model generates thinking, tool calls, and output, and as it processes tool results. Claude uses this signal to pace itself and finish gracefully as the budget is consumed."
- Scope: one *agentic turn* — "everything Claude does in response to one user message that carries no tool results". A message carrying `tool_result` blocks continues the same turn. Server-side compaction mid-turn "does not reset the budget".
- **The audit gap, in the vendor's own words:** "The countdown is visible only to the model. API responses do not include a remaining-budget field: there is no `task_budget` information in the response `usage` object, and the SDK has no accessor for it." The recommended workaround is to sum token usage across the loop client-side.
- Two further operational footguns the page names: (a) if your client resends the full conversation history and *also* decrements `remaining`, "the model receives an under-reported budget and the countdown drops faster than it should"; (b) "the countdown still counts earlier turns' history while it remains in the context".

The architectural reading: this is an excellent **pacing signal for the model** and a poor **control artifact for the system**. It tells the model to finish gracefully — which is real value and hard to replicate — but it cannot be cited in an audit, cannot be put on a dashboard, and cannot be reconciled against a bill without a client-side recomputation that the vendor warns is error-prone. If your governance needs to prove what allowance a request was given, you keep your own ledger; the server-side countdown is a hint, not a record.

### 6.5 Cancellation semantics: what must survive a cancelled branch

When the deadline takes a branch away, the following state must survive, because the branch may have already had effects:

| State | Why it must survive | Failure if it does not |
|---|---|---|
| **Which step completed, and its output** | The handoff (§7.3) and the close (§5.2) both start from it | Re-running completed work; double-charging the customer |
| **Which tool calls were dispatched, and which had side effects** | A cancelled branch may have already moved money, filed a document, sent a notification | Duplicate payments, duplicate filings |
| **Idempotency keys for every side-effecting call** | Retry and escalation both re-issue calls | A retried "approve payment" becomes two approvals |
| **The partial answer, and its provenance** | It may be shown to a human; it must be labelled as partial and attributed | A partial answer presented as complete (§8.4) |
| **The budget ledger for the request** | Cost, audit, and the §9.5 gate | The spend is invisible; the cap cannot be shown to have been honoured |
| **The cancellation event itself** | Distinguishing "we stopped it" from "it failed" | An operator cannot tell a policy stop from an incident |

The cancellation event is the one most often omitted, and it is the cheapest to add: a status that says *budget exhausted at step 4 of 7*, stored with the request. Without it, a budget exhaustion and a vendor outage look identical in the logs, and the first thing an incident review will do is assume the second.

### 6.6 The propagation checklist

A deadline that arrives at step 7 still has to leave a trace at steps 1–6. The minimum set:

- [ ] One absolute deadline, set at the edge, in one unit, passed as an instant — never recomputed from a duration.
- [ ] A reserve held back for post-model work, named and estimated.
- [ ] `remaining_ms` logged at every step transition, with the allowance derived from it.
- [ ] Every model call issued with `min(policy_cap, f(remaining_ms))` — no call with an unbounded cap.
- [ ] Every side-effecting tool call idempotent, with its key logged before the call.
- [ ] A terminal status per request: completed / partial / abstain / handoff / budget-exhausted / error.
- [ ] The token ledger for the request, recomputed client-side, reconciled against the vendor's usage.
- [ ] An alert on the *fraction* of requests that end in budget-exhausted (§9.6), not on the mean latency.

---
## 7. At the Deadline and Graceful Degradation

### 7.1 The four degradations, ranked by what the customer keeps

When the allowance runs out, the system can do one of four things. They are not equally good, and their ranking depends on what the workflow does with the answer:

| Degradation | What the caller gets | What it costs | When it is right |
|---|---|---|---|
| **Fallback answer** | A complete, lower-quality answer — usually from a rule, a cache, a cheaper model, or a shorter trace | Accuracy | The answer is advisory; a slightly worse answer beats no answer |
| **Abstain** | An explicit "cannot be determined within the service level", with what *is* known | Usefulness | A wrong answer is materially worse than no answer (credit, eligibility, fraud disposition) |
| **Async handoff** | An acknowledgement, an identifier, and a channel for the eventual result | Time; a case in a queue | Nobody is waiting on the current clock — not a cut-off, not a market close |
| **Partial result** | The completed portion, streamed or returned with a coverage label | Completeness; the risk of being read as final | The consumer can act on partial information, and the label survives into the UI |

The pattern to avoid is the one with no name in this table: **silent completion with a degraded trace**, where the system returns a fully formatted answer derived from a truncated or abandoned reasoning path and nothing in the payload says so. §8.4 is that failure. It is more dangerous than an error because it looks like a success.

### 7.2 What a banking interface must show

The interface obligation follows from the degradation chosen. Four rules, stated as obligations rather than preferences:

1. **Never render a partial result as an unqualified result.** If the trace was closed early or a step was skipped, the surface says so in the same visual weight as the answer. A footnote is not enough; a payment screen that says "Repair proposed — validated against 6 of 8 checks" is the minimum.
2. **Never offer an action the answer cannot support.** A degraded answer must not carry an "Approve" button. If the system cannot stand behind the answer, the action it can support is "refer", and the interface should offer that instead.
3. **Never hide the clock the customer is racing.** Where a cut-off applies, the remaining time to it is part of the state, not a timer in the corner. A payment that will miss the cycle must say so before the customer presses the button, not after.
4. **Always distinguish "wrong", "incomplete" and "unavailable".** Three different events, three different remedies (fix, retry, wait). Collapsing them into "something went wrong" makes the first incident review impossible.

### 7.3 The async handoff, honestly priced

An async handoff is frequently the correct architectural answer and is routinely mis-sold as a free one. Its real costs:

- **The deadline still exists.** If the work is attached to a cut-off, handing it to a queue does not move the cut-off; it only moves the *waiting*. A handoff that completes at 16:31 for a 16:30 cut-off has changed the outcome from "late answer" to "missed cycle" — which may be the correct trade, but it is a trade.
- **The state must be sufficient to resume.** Everything in §6.5 has to be in the handoff payload, including which tool calls already fired. A handoff that re-executes is a duplicate-payment generator.
- **Somebody must own the queue's SLA.** A handoff into a human queue converts a machine deadline into a human one, and a human queue with no stated service level is a silent write-off. The repo's payment-exception material is the right frame here: the repair queue is the business, and its ageing is the metric that matters ([../../banking/payment_exception_repair_processing_guide.md](../../banking/payment_exception_repair_processing_guide.md)).

### 7.4 Perceived latency versus actual latency

Two different quantities are being managed and they are frequently conflated:

- **Actual** — the wall-clock to the deadline. Owned by this guide. Measured in milliseconds, enforced by propagation.
- **Perceived** — how long the experience *feels*. Dominated by time-to-first-token and by whether the interface shows progress, which is the sibling guide's territory: the TTFT/TPOT anatomy and the application-level patterns are in [../low_latency_genai_patterns_guide.md](../low_latency_genai_patterns_guide.md), and the token-level work is in [llm_latency_optimization_guide.md](llm_latency_optimization_guide.md).

The interaction that matters here and is *not* in those guides: **a thinking budget and a perceived-latency budget can pull against each other.** Streaming a partial answer early improves perceived latency and creates a displayed artifact that the system may later contradict. If the interface streams thought-progress ("checking the beneficiary against the mandate…") it is improving perceived latency without emitting an answer — which is usually the correct compromise, because it buys patience without committing to an answer that may change. The rule: **stream *state*, not *claims*, until the allowance is settled.**

### 7.5 The one hard rule about deadlines

> A deadline you cannot meet is a message, not a latency. If the system cannot finish inside the deadline, the only acceptable outputs are: a labelled partial, an abstain, an acknowledgement with an identifier, or an error — and in all four cases the caller learns *before* the deadline, not after it.

Late-and-correct is a failure mode dressed as success when a cut-off or an SLA is attached. The customer's clock does not care that the answer was good.

---

## 8. The Failure Modes

### 8.1 Theatre budgets — a cap nothing enforces or measures

**Definition.** A declared allowance that is not (a) enforced at a point the model cannot talk its way past, and (b) reported afterwards in a way that shows what was actually spent.

There is direct empirical evidence that (a) is not achieved by prompting. The s1 team's ablation: "Token-conditional control fails without budget forcing, as our model cannot reliably count tokens — even when trained to do so" (arXiv:2501.19393, §6). And the failure is not confined to models that were never trained for it — a 2026 study of time-budgeted agents found that "in the simplest setting, where the budget is stated only in the prompt, agents fail to translate the stated budget into controlled use of time", attributing this to time-awareness gaps (the harness provides no timing feedback), an inability to anticipate action durations, and the absence of a learned mapping from available time to strategy (*On the Clock: Towards Punctual and Productive Time-Budgeted AI Agents*, arXiv:2610.10833, submitted 2026-10-07).

Read the second half of that paper's result — it is the warning that a budget declared is not a budget obeyed *or* productive: harness mechanisms "that expose timing information and enforce deadlines" substantially improve adherence, and "enforcement hooks tighten adherence further", but "once agents are made to respect the budget, they still fail to use additional time to improve task performance."

**The two halves of the definition, separately.**

- *Unenforced* budgets: the prompt says "be concise"; the rung is set but the ceiling is not; the cap exists but the model's answer was already emitted from a truncated trace with no status flag. Enforcement must be at a layer that the model's compliance cannot affect.
- *Unmeasured* budgets: the spend is never attributed to the request, so the declaration cannot be reconciled. Anthropic's task-budget documentation is the cleanest example of this failure being built into a product surface: the countdown is "visible only to the model", there is "no `task_budget` information in the response `usage` object", and the SDK has no accessor. If your only record of the allowance is inside the model's context, you cannot prove it was honoured.

**The tell.** Run the audit: for a sample of requests, can you produce (i) the allowance that was set, (ii) the tokens spent, (iii) the enforcement point, and (iv) the terminal status? If any of the four requires a human to remember something, the budget is theatre.

### 8.2 Unbounded escalation — the cascade that tries every rung

**Definition.** An escalation path with no maximum number of attempts, no maximum cumulative spend and no worst-case path calculation. It arrives by accretion: rung 3 is added for one customer; a retry on timeout is added for reliability; a "fallback to the bigger model" is added after an incident. Each addition is locally reasonable.

**Why it is a tail problem, not a mean problem.** Each rung has a *nominal* cost; the escalated branch is by construction the slow branch. If the primary path has p99 = 4 s and the escalation path has p99 = 9 s and it is taken 5% of the time, the composite p95 is already the escalation branch. The mean moves by 0.05 × (9 − 4) = 0.25 s — almost invisible — while one request in twenty is more than twice as slow. This is the arithmetic of §9.2, and it is why "the average went up a little" is not evidence that nothing changed.

**The tell.** The number of model calls per user request has a long right tail. Plot a histogram of calls-per-request; if the axis goes above the number of rungs you think you configured, you have a ladder you cannot describe.

### 8.3 Tail-latency blowout — the mean is fine and p99 is not

**Definition.** A system whose central tendency meets its target while its upper percentiles do not — typically because the budget is a function of the *typical* path, and the atypical paths are the ones with the hard deadlines.

The mechanism is classic and predates LLMs: Dean and Barroso's *The Tail at Scale* (Jeffrey Dean, Luiz André Barroso, *Communications of the ACM* 56 (2013), pp. 74–80; verified at research.google) notes that "temporary high latency episodes which are unimportant in moderate size systems may come to dominate overall service performance at large scale", and that the discipline is to build "a predictably responsive whole out of less predictable parts".

Two LLM-specific amplifiers make the tail worse than in a stateless service:

- **Fan-out.** A request that touches N backends is slow if any of them is. The arithmetic is unforgiving: with N = 100 and a 1% slow rate, the probability that at least one is slow is 1 − 0.99¹⁰⁰ ≈ 63% (arithmetic on a hypothetical, illustrative only). An agent loop is a fan-out over *time*: seven steps is seven chances to draw the tail.
- **Escalation** (§8.2), which converts a quality decision into a latency amplification.

**The tell.** p50 flat, p99 climbing, and the slowest requests are disproportionately the ones where the model was *most* correct — because the good answers were the expensive ones. That correlation is the signature of this failure mode, and it is the reason §9.2 insists on the upper percentiles.

### 8.4 Truncation that produces a confident wrong answer

**Definition.** The allowance is exhausted; generation stops; the answer that follows is emitted as though the reasoning had completed.

The empirically supported version of this failure, in order of directness:

1. **Direct termination is measurably worse than early stopping.** Across datasets and prompt styles, "early stopping consistently improves LLMs' reasoning performance" compared with terminating at the token budget (arXiv:2504.14350, Finding 1). The *manner* of the cut is a quality variable.
2. **The vendor's own truncation path emits unusable or partial output.** Google: hitting `max_output_tokens` while reasoning returns status `"incomplete"` and "truncated or empty output", while still billing the thought tokens. OpenAI: `incomplete` with `incomplete_details.reason = max_output_tokens`, which may occur "before any visible output tokens are produced".
3. **The model does not signal the cut in its answer.** Nothing in the s1 mechanism (§4.1) makes the model say "my reasoning was interrupted"; it emits `Final Answer:` because that is what the delimiter asks for. The raspberry example in §2.1 is precisely this: the model stops at "2", and only the `"Wait"` injection gets it to 3. Without the injection, "2" is emitted with full confidence.
4. **Confidence can be highest where accuracy is lowest.** Calibration drift under reasoning (arXiv:2606.11211) reports budgets in which "longer reasoning produces internally consistent but incorrect explanations" — an internally consistent, confidently-held, wrong answer is *not* a by-product of truncation alone, but it is the same hazard: a trace that reads as complete.

**The tell.** A request that ends in `max_output_tokens` / `incomplete` and is nevertheless treated as a success by the caller. If the harness does not branch on the status, the failure is live. The mitigation is not a better prompt; it is that status handling is a required code path (§5.1, §7.1) — and, where the vendor provides for it, the graceful close (§5.2).

### 8.5 Two more, briefly

- **The default nobody owns.** The allowance is whatever the SDK defaults to. On one vendor's reference, that default differs by mode by a factor of eight (8K non-thinking vs 64K thinking), and by sixteen at the highest rung. A request that passes no cap has a cap: the vendor's.
- **The budgeted agent that runs out mid-side-effect.** The allowance expires between the approval decision and the payment instruction. Covered by §6.5: idempotency keys and a terminal status, or the retry becomes a duplicate.

---

## 9. Measurement and Evaluation

### 9.1 The accuracy-latency curve is the artifact, not the number

A single "p95 latency" with a single "accuracy" is not a measurement of this architecture, it is a coincidence of two numbers measured on two different days. What has to exist is a **curve**: accuracy as a function of the allowance, for the workload, with the allowance expressed in the currency the deadline uses.

Concretely, one table per task, swept:

| Sweep axis | Values | Measured |
|---|---|---|
| Rung | every level the model supports | accuracy, tokens, wall-clock |
| Cap (if used) | 2–4 ceilings spanning the working range | accuracy, truncation rate, `incomplete` rate |
| Model | at least two, since optimal size is budget-dependent (2504.14350, Finding 3) | accuracy, tokens, wall-clock |
| Prompt style | at least the styles you would actually ship | accuracy at each budget |

That last row is not padding. The 2504.14350 study's Finding 2 is that "while the one-fits-all optimal prompt style doesn't exist, coarse-to-fine (c2f) and answer-and-verify (aav) outperform step-by-step (sbs) in most scenarios under output length constraint." The prompt and the budget interact — which means a prompt chosen at an unlimited budget may be the wrong prompt at a tight one, and a budget sweep without a prompt sweep is measuring half the system.

### 9.2 Why the mean is the wrong statistic

Three reasons, in order of severity:

1. **The distribution is right-skewed by construction.** Reasoning length is heavy-tailed; escalations add a second mode; parallel sampling takes maxima. The mean of a right-skewed distribution describes a request that mostly does not happen.
2. **The tail is where the deadline is.** A deadline is a statement about the upper percentiles. If the SLA is "97% within 2 seconds", the mean is irrelevant and the p97 is the whole question.
3. **The tail is where the interest is.** In Dean and Barroso's framing, the tail is what makes a large system behave differently from a small one; in an agent loop, the tail is the multi-escalation path, the straggler, and the retry — i.e. exactly the states where the budget mechanics are doing their work.

So: report **p50 / p95 / p99 and the maximum**, per terminal status, and report the *fraction* of requests in each status. The mean can be reported for capacity planning; it must not be the number the budget is tuned against.

### 9.3 The quality floor

The floor is the accuracy below which the setting may not ship, and it must be set **before** the sweep, by the party who owns the consequence. It is the only thing that stops "cheaper" from winning an argument it should lose.

- The floor belongs to the risk or domain owner, not the platform team. In a banking flow it is frequently *not* an accuracy number at all but a control requirement: "no payment is initiated from a trace that was truncated" is a floor expressed as a prohibition, and it is stronger than any accuracy threshold.
- The floor must be expressed per class where the classes differ. A five-point drop on a category that accounts for 2% of volume is a different decision from the same drop on 60%.
- A floor without a named owner decays: within two quarters it is renegotiated in the direction of whatever is currently shipping.

### 9.4 The budget sweep, and what a budget sweep actually costs

A sweep is not free and not fast: it is N rungs × M budget levels × K prompt styles × the eval set, at inference cost, with the eval set's labels fixed in advance. Two pragmatic reductions that preserve the point:

- **Sweep the rung, anchor the cap.** The rung is what ships; the cap is a backstop. Anchoring the cap at a value that is never hit under normal operation, and sweeping the rung, gives most of the curve for a fraction of the runs — and it guarantees that a cap-triggered truncation is a *signal* (something abnormal happened) rather than the normal operating point.
- **Measure tokens-per-millisecond on your own deployment, once per environment, and re-measure when the model or the engine changes.** Every conversion between the wall-clock currency and the token currency depends on it, and it is the one number most often inherited from a vendor's marketing page.

### 9.5 The gate that stops a budget being quietly widened

Budgets erode in one direction: upward. A team raises the cap to fix an incident, the p99 worsens, nobody notices for a quarter, and the change is in `settings.py` with no test.

The gate has three parts:

1. **A budget default is a versioned artifact**, reviewed like a prompt or a model change ([agent_versioning_guide.md](agent_versioning_guide.md)).
2. **A widening requires a sweep, not an argument.** The change ships with the same §9.1 table, on the production distribution, showing what the widening buys and what it costs — including the truncation rate and the `incomplete` rate, which fall as the budget rises and are the evidence that the widening was about truncation.
3. **An expiry.** A widened budget carries a date by which it reverts unless re-justified. Widening that does not expire is the default state, and the default state is that there is no budget.

The published evidence for why the gate needs to be formal rather than cultural: stopping and escalation policies **do not transfer** — 18 of 44 task pairs exceeded the risk target when a policy calibrated on one task was served on another, and recalibration restored control (arXiv:2606.30852). A budget widened on task A is a policy change for task B, whether or not anyone intended it.

### 9.6 The five numbers on the dashboard

| Metric | Definition | Why it is here |
|---|---|---|
| **Deadline-miss rate** | fraction of requests whose terminal event is after the deadline | The only direct measure of the thesis |
| **p95 / p99 wall-clock, by terminal status** | not aggregated across statuses | A fast failure and a slow success are different events |
| **Truncation rate** | fraction ending in `max_output_tokens` / `incomplete` / a cap-forced close | The §8.4 detector |
| **Budget-exhaustion rate** | fraction of loops that ended because the allowance ran out (§6.5) | The §8.1 detector, and the input to the handoff capacity plan |
| **Spend per terminal status** | tokens × price, attributed to the request, reconciled to the bill | The §8.1 audit: can you produce the allowance and the spend? |

Note what is missing: there is no metric here for "average reasoning effort" or "mean thinking tokens". Those are inputs, not outcomes, and a dashboard that leads with them invites the §10.4 objection — that the reasoning budget becomes a performance metric nobody audits, reported to show good behaviour rather than to find failures.

### 9.7 An evaluation design that survives an audit

- **Fix the eval set before the sweep**, and record whether it resembles the production distribution. (Calibration on as few as 99 questions was enough to *select* a policy in the §4.4 study — but the same study is the evidence that a policy fitted on one task does not transfer to another.)
- **Report per class**, and report the *count* of items in each class so a 2-item class cannot masquerade as a finding.
- **Report the curve, not the winner**, in the artifact that goes to review. A single point invites the question "why not lower?"; a curve answers it.
- **Include the abstain/partial outcomes as outcomes**, with their own accuracy. A setting that answers 92% of items at 80% accuracy and abstains on 8% is not comparable to one that answers all items at 74% accuracy until the abstentions are priced.

---
## 10. The Case Against This Thesis

This section is the thesis's opponent, given the floor and the same evidence. It is printed at the same length as the case for, because a guide that only argues one way is a sales document. Nothing here is a straw man; each of the four is a position a competent architect could hold, and in the right deployment each is correct. **This guide does not declare which side wins, because the winning side is a property of the workload.**

### 10.1 Thinking longer is usually better — and the elasticity is the finding, not the bug

The strongest version of the objection is simply the §2 evidence read without the architectural gloss. Test-time compute scaling was a genuine capability jump: a compute-optimal allocation improved efficiency "by more than 4x compared to a best-of-N baseline", and in a FLOPs-matched evaluation could beat a 14x larger model (arXiv:2408.03314). Budget forcing took a 32B model past a frontier closed model on competition mathematics and then extrapolated beyond its own ceiling — 50% to 57% on AIME24 (arXiv:2501.19393).

The objection: **every intervention proposed in this guide is a way of spending less than the model wanted to spend, and the published curves say spending more is how you get accuracy.** A cap is a purchase of latency with accuracy; the exchange rate is set by the model, not by the architect, and it is usually bad at the top of the range where the hard items live. The hard items are also the expensive ones, so the cap bites hardest exactly where accuracy was already lowest — a regressive tax on the hardest 10% of the workload. Any team that ships a cap has decided that being fast on the easy majority is worth being wrong on the hard minority, and that decision should be made by the business, not by a default in a config file.

There is more support for this than the elasticity alone. *The Illusion of Thinking* reports that reasoning effort *declines* on the hardest problems "despite having remaining token budget" (arXiv:2506.06941) — which means the cap is not even the binding constraint on the items it hurts most; the model has already given up. If a cap cannot improve those items and does not touch the ones that are fine, its measured benefit is real but smaller than its designers believe.

### 10.2 A cut-off chain often ends more confidently wrong, not more uncertain

The intuitive defence of a cap is that a truncated answer will at least *look* uncertain, and the interface can catch it. The evidence says the opposite. Truncation does not make a model hedge; it makes a model **finish**. The s1 example is the cleanest demonstration: stopped after "is 2", the model does not say "I am unsure" — it says the answer is 2, and it takes an injected `"Wait"` to make it re-read the word and say 3 (arXiv:2501.19393, Figure 3). The delimiter was inserted; the answer followed; the confidence register was unchanged.

The evidence on calibration makes the objection sharper. *Calibration Drift Under Reasoning* reports budget ranges in which "longer reasoning produces internally consistent but incorrect explanations", with Expected Calibration Error falling and then rising as the budget grows (arXiv:2606.11211) — and it hedges honestly, reporting the effect for Llama-3.1-8B and calling the 70B results inconclusive. An internally consistent, internally confident, wrong trace is the worst artifact a system can hand to a human reviewer, because the reviewer's own check is reading the trace. A system that caps the trace does not make the trace easier to check; it makes it shorter, which makes it *easier to read* and therefore *more* persuasive.

And the failure is asymmetric in cost. A slow answer that is wrong is a slow answer; a fast answer that is wrong and confident is an incident. In a flow where the consequence is a misdirected payment or a wrongly declined credit, the expected cost of the confident-wrong branch can exceed the cost of the deadline miss it was bought to avoid. The objection, in one line: **you are trading a metric you can see (latency) for a failure you cannot see (a confident wrong answer), and calling the trade "engineering".**

### 10.3 A queue or an async handoff frequently beats a cap

The third objection is architectural rather than empirical: for most of the work an organisation actually runs, **nobody is waiting on this second.** If the user can be told "we'll come back to you", then the correct response to an exhausted budget is not a worse answer, it is a later one. A queue preserves accuracy and defers latency; a cap destroys accuracy to save latency that nobody needed saved. And a queue is cheap to build: a table, a worker, an identifier.

The economics bear this out at the top of the stack. FrugalGPT reports matching the best individual model's performance "with up to 98% cost reduction" by cascading (arXiv:2305.05176) — the cheap path handles the mass, the expensive path handles the exceptions, and *nothing is truncated*; the expensive path is simply paid for on the minority that needs it. RouteLLM reports cost reductions "by over 2 times in certain cases" with no quality compromise (arXiv:2406.18665). Both are, in effect, the argument that the right way to spend less is to spend it on fewer requests, not to spend less on each request. A cap is the opposite bet.

The objection has an answer — cut-offs and SLAs are the class of work where the queue is not available (§3.5, §11) — but it is a *narrow* answer. Most agent workloads are not cut-off-bound; they are chat-shaped, where the perceived constraint is the user's patience rather than a wall-clock, and the sibling guide's TTFT material covers the right way to manage that ([../low_latency_genai_patterns_guide.md](../low_latency_genai_patterns_guide.md)). Applying cut-off discipline to a chat-shaped workload is over-governing a system that had a queue available all along.

### 10.4 "Reasoning budget" becomes a performance metric nobody audits

The fourth objection is about the sociology of the thing. Every mechanism in §4 produces a number that goes *down* when you do the right thing: tokens per request, mean thinking length, cost per query. Numbers that go down are reported. Numbers that go down are managed. And once a number is managed, it stops being a measurement.

The mechanisms documented in this pass are unusually vulnerable to this, for three specific reasons:

- **The most modern control is explicitly unauditable from the response.** Anthropic's task-budget countdown is "visible only to the model"; there is "no `task_budget` information in the response `usage` object" (§6.4). A team can therefore report "task budgets enabled" and no report can contradict it.
- **The rung is an intent, and the vendor says so.** "At every level, Claude determines for each request whether to think", and "no level guarantees a thinking block on every request" (§3.4). A rung-level dashboard measures a *setting*, not an outcome.
- **Adherence and productivity are different things, and one of them is easy.** *On the Clock* found that once agents were made to respect a time budget — via timing feedback and enforcement hooks — "they still fail to use additional time to improve task performance", and that RL policies "learn when to stop but often fill extra time with repeated actions" (arXiv:2610.10833). A dashboard showing 99% budget adherence would look excellent on that system while the system was doing nothing useful with the time it saved.

The objection, stated fairly: **the latency-bounded reasoning discipline introduces a management metric whose most visible version is a declaration, whose enforcement is often inside a vendor's policy, and whose failure to improve anything is invisible to the metric.** That is the anatomy of a metric nobody audits. The counter — §9.6's five numbers, all of which are outcomes and two of which are failure counts — is a real counter, but it requires discipline that most organisations do not impose on a config value.

### 10.5 What the case against is *not* saying

It is not saying "do nothing". The four objections share a structure: each says *the cap is the wrong instrument for this workload*, not *no instrument is needed*. The workloads where the objection fails are specific and identifiable — a wall-clock that cannot move, a consequence that makes a late answer useless, an approval gate whose throughput is the real constraint (§11). The workloads where the objection wins are at least as common: chat, research, drafting, analysis, batch enrichment. Over-reading this guide as "cap everything" is the failure it warns against in §8.1.

---

## 11. A Cymbal Bank Worked Example

### 11.1 The mechanic first, the model second

The example turns on three banking controls, not on a model quirk:

1. **A cut-off attached to a batch rail.** A payment that is not in the batch by the cut-off does not go today; its value date moves. This is an operator-set instant, not a preference, and the bank cannot move it by deciding to try harder. (The repo's payments material treats cutoff validation as a first-class rule: "business rule validation (account exists, currency allowed, cutoff times)" — [../../banking/payments_hub_guide.md](../../banking/payments_hub_guide.md).)
2. **An approval limit.** A repair above the limit requires maker-checker: a second human authorises the correction. The agent can *propose*; it cannot approve.
3. **The approver's throughput is a fixed rate.** A reviewer needs time to read a proposal and decide. That rate, not the model's, sets the ceiling on how many exceptions can clear before the cut-off.

The last one is the mechanic that most reasoning-budget designs miss, and it is not specific to banks — any flow with a human approval gate has it.

### 11.2 The situation (all figures hypothetical, illustrative only)

**Cymbal Bank, Singapore. Salary batch, corporate customer, 40 exceptions land at 16:22. The batch cut-off is 16:30.** (Hypothetical times: the published cut-off for a given rail is whatever the operator publishes; nothing here is a claim about a real scheme's schedule.)

- **40 payments** failed validation in the batch: beneficiary account closed, branch code invalid, name mismatch. Each needs a decision: *repair and resubmit*, or *return*.
- **6 of the 40** are subtle — a name mismatch that could be a married-name change (repair) or a fraud signal (return). Historically these are where the wrong decision is made.
- **Approval limit:** repairs above a threshold require maker-checker. Assume 12 of the 40 cross it (hypothetical threshold).
- **Reviewer throughput:** a reviewer needs about **90 seconds** per proposal to check the evidence and decide (hypothetical).
- **Reviewers available: 2.**
- **Time to cut-off: 480 seconds.**

### 11.3 The arithmetic that changes the design

Reviewer capacity inside the window:

```
480 s ÷ 90 s per item = 5.3 items per reviewer
2 reviewers            = ~10 items
```

**Ten items, not forty.** Two-thirds of the queue cannot clear before the cut-off no matter how fast the model thinks, because the binding constraint is *human authorisation*, not inference. This is discoverable only by writing the arithmetic down, and it invalidates the question the platform team was about to ask ("what should the thinking budget be?").

What the model budget can affect is therefore **the quality of the ten that do clear** — and the number of the remaining thirty that are correctly triaged to the manual queue rather than returned incorrectly.

### 11.4 The same request under two budget regimes

**Regime A — "give the model the time it wants, no escalation".**
Allowance: 30 s thinking per item (hypothetical), one rung, no escalation, cap at the vendor default.

- The agent proposes on all 40; the 10 that reach a reviewer in time are approved; the other 30 wait for a human after the cut-off and miss the cycle.
- On the 6 subtle items: the agent's proposals are made at a single low rung with no second look. Assume (hypothetical) 2 of the 6 carry a wrong repair direction — one a name-mismatch that should have been returned.
- Cost: model spend on all 40 items at the high allowance; 30 of those 40 results are **never used** because they cannot be approved in time. The expensive thinking on the 30 is pure waste — a latency-bounded system paying for thought nobody will act on.
- Consequence: one misdirected-payment risk item enters the approval queue; the reviewer's 90 seconds is now spent checking a confident wrong proposal.

**Regime B — "derive the allowance from the constraint".**
Allowance: the deadline is 480 s; the reserve for approval is 480 s of reviewer time; the model's per-item allowance is set to the *pipeline's* pace — one proposal every 45 s (two reviewers at 90 s each), so a 20 s allowance per item is sufficient to keep the reviewers fed (hypothetical). Escalate only the 6 flagged-subtle items, and only while the queue still has slack.

- The agent proposes at a low rung with a 20 s allowance; the 6 subtle items get a second check at a higher rung while the reviewers are working through the earlier items (the escalation is *scheduled into the slack*, not bolted on at the end).
- The 10 that clear the cut-off are the 10 with the strongest evidence: the design explicitly prioritises the items whose repair is *certain*, because those are the ones a reviewer can approve in 90 s without investigation. The 6 subtle ones are the *slowest* to approve, so they are triaged to a human investigator with the case file, not to a 90-second approval slot.
- Cost: fewer thinking tokens per item, one escalation pass on a handful of items; no spend on results that cannot be approved.
- Consequence: the cut-off is met with 10 clean approvals; 30 items are handed to the manual queue **before** the cut-off, with a case file and an explicit terminal status of `handoff` (not `failed`), so the operations team knows the difference between "we chose not to" and "we could not".

### 11.5 What each regime costs, in the bank's currency

| | Regime A | Regime B |
|---|---|---|
| Model spend | High per item, 40 items, ~75% of it unusable | Lower per item, spend concentrated on the items that can be acted on |
| Cut-off met for | 10 of 40 | 10 of 40 |
| Terminal status recorded for the other 30 | Mostly none — they simply expire | `handoff`, with a reason and a case file |
| Reviewer time | Spent partly re-checking confident wrong proposals | Spent on proposals pre-filtered for certainty |
| Risk item | Wrong repair direction on a name mismatch reaches approval | Handled by investigator triage; the 90 s approval slot is not used for it |
| Cost of the miss | Value date slips one business day for those 30 (hypothetical illustration of consequence, not a fee) | Same 30 slip — the cut-off was unreachable for them either way |
| Where the money went | Thinking tokens on results that expired | Reviewer capacity, correctly channelled |

The interesting result is that **Regime B is not a slower, cheaper version of Regime A: both clear exactly 10 items.** The difference is in the *quality of the 10*, the *disposition of the 30*, and the *absence of waste*. The reasoning budget was not the lever that changed the outcome — the approval-limit arithmetic was. The budget's job was to stop the training run from buying 40 thoughtful answers when only 10 could be authorised.

### 11.6 The counterfactual the example is designed to expose

If Cymbal Bank wanted 40 items cleared, there are exactly three levers, and only one of them is a model lever:

| Lever | Effect | Owner |
|---|---|---|
| Add reviewers (2 → 8) | Ceiling 10 → ~42 items; the model budget now becomes the binding constraint and §5.3's ladder starts to matter | Operations |
| Move the approval limit for small-value repairs | Converts an approval-limit question into a risk-appetite question — not a model change | Risk / product |
| Raise the thinking budget | Changes nothing about throughput; changes the accuracy of the 10 and the confidence of the 30 that expire | Platform |

A platform team asked "how much should the model think?" and answering "as much as it wants, it's only tokens" has answered the third lever while the first two are the binding ones. A team that answers "6 seconds each, no escalation" has capped the only lever it owns without doing the arithmetic on the ones it does not.

### 11.7 What the interface must show — the same four rules, applied

- The customer-facing status of the 30 says **"submitted next business day"** with the reason (cut-off passed), not "processing" — the fourth §7.2 rule.
- The 10 approvals carry the evidence a reviewer used, and the reviewer's identity (maker-checker).
- The 6 triaged cases arrive as **cases with a file**, not as approvals with a proposal: the agent's uncertainty is routed as *work for an investigator*, not as *a proposal for an approver*. This is the concrete form of §7.2's second rule: never offer an action the answer cannot support.
- The agent's terminal status for every one of the 40 is recorded — including the 30 it never touched. A queue whose disposal is not recorded is the theatre budget's twin: a non-decision that looks like a decision.

---
## 12. The Claims Audit

Every structural claim in this guide was checked against the source named, on **2026-12-15** unless a different date is stated. Markers: ✅ verified at source this pass · ⚠ unverified, partial, or secondary surface · ❌ a claim that is wrong and is corrected here.

| # | Claim | Status | Source checked (date) |
|---|---|---|---|
| 1 | Budget forcing appends the end-of-thinking delimiter to force an early answer, or suppresses it and appends "Wait" to extend | ✅ | arXiv:2501.19393, §3.1 and abstract (2026-12-15) |
| 2 | The s1 "Wait" example: model says 2 `r`s in "raspberry", re-reads, corrects to 3 | ✅ | arXiv:2501.19393, Figure 3 |
| 3 | s1 = Qwen2.5-32B-Instruct SFT on 1,000 questions (s1K); 26 minutes on 16 H100 GPUs | ✅ | arXiv:2501.19393, PDF title page + §1 |
| 4 | s1-32B exceeds o1-preview on competition math by up to 27% (MATH, AIME24) | ✅ | arXiv:2501.19393, abstract |
| 5 | Budget forcing extrapolates AIME24 from 50% to 57% | ✅ | arXiv:2501.19393, abstract |
| 6 | Token-conditional control fails without budget forcing: the model "cannot reliably count tokens — even when trained to do so" | ✅ | arXiv:2501.19393, §6 |
| 7 | Under step-conditional control the model "hacks" the constraint by trading steps against tokens per step | ✅ | arXiv:2501.19393, §6 |
| 8 | Compute-optimal test-time scaling improves efficiency >4x vs best-of-N; can beat a 14x larger model in FLOPs-matched eval, *where the smaller model has non-trivial success* | ✅ | arXiv:2408.03314, abstract |
| 9 | Effectiveness of test-time scaling "critically varies depending on the difficulty of the prompt" | ✅ | arXiv:2408.03314, abstract |
| 10 | Coverage scales log-linearly over four orders of magnitude; SWE-bench Lite 15.9% → 56% at 250 samples vs 43% single-sample SOTA | ✅ | arXiv:2407.21787, abstract |
| 11 | Without automatic verifiers, majority voting and reward models plateau beyond several hundred samples | ✅ | arXiv:2407.21787, abstract |
| 12 | Reasoning effort declines at high complexity "despite having remaining token budget" | ✅ | arXiv:2506.06941, abstract |
| 13 | 30 LLMs tested under output-length budgets; early stopping beats direct termination across all tested dataset/prompt combinations | ✅ | arXiv:2504.14350, Finding 1 |
| 14 | Prompt style interacts with budget: coarse-to-fine and answer-and-verify beat step-by-step in most constrained scenarios | ✅ | arXiv:2504.14350, Finding 2 |
| 15 | Under strict output constraints, larger models are not monotonically better | ✅ | arXiv:2504.14350, Finding 3 |
| 16 | Early exit: 10 benchmarks, 11 models, CoT length −19.1% to −80.1%, accuracy +0.3% to +5.0% | ✅ | arXiv:2504.15895, abstract |
| 17 | Learned stopping rules vs static budgets: neither family is better throughout; ordering changes with risk target in 8 of 15 settings | ✅ | arXiv:2606.30852, abstract |
| 18 | Stopping/escalation policies served off their calibration task exceeded the risk target in 18 of 44 task pairs | ✅ | arXiv:2606.30852, abstract |
| 19 | Calibration drift: ECE falls then rises with reasoning budget; non-monotonic for Llama-3.1-8B, inconclusive at 70B; 47 trap questions, 4 budgets, 3 seeds, 1,368 API calls, 574 valid responses | ✅ | arXiv:2606.11211, abstract |
| 20 | Overthinking in agentic tasks: selecting lower-overthinking solutions ≈ +30% performance, −43% compute (4,018 trajectories) | ✅ | arXiv:2502.08235, abstract |
| 21 | FrugalGPT: match best individual LLM with up to 98% cost reduction, or +4% accuracy at equal cost | ✅ | arXiv:2305.05176, abstract |
| 22 | RouteLLM: >2x cost reduction in certain cases without quality compromise | ✅ | arXiv:2406.18665, abstract |
| 23 | Self-consistency: +17.9% GSM8K, +11.0% SVAMP, +12.2% AQuA, +6.4% StrategyQA, +3.9% ARC-challenge | ✅ | arXiv:2203.11171, abstract |
| 24 | Budget-stated-in-prompt agents "fail to translate the stated budget into controlled use of time"; harness timing + enforcement hooks improve adherence; adherence does not imply productive use of time | ✅ | arXiv:2610.10833, abstract |
| 25 | Anthropic: extended thinking (`type:"enabled"`, `budget_tokens`) is legacy/deprecated; Claude 4.7+ reject it; minimum 1,024; must be < `max_tokens`; budget is "a target rather than a strict cap" | ✅ | docs.claude.com "Extended thinking", fetched 2026-12-15 |
| 26 | Anthropic effort levels: `low`/`medium`/`high`/`xhigh`/`max` at `output_config.effort`; `max` = "no constraint on thinking length"; no level guarantees a thinking block | ✅ | docs.claude.com "Steering thinking", fetched 2026-12-15 |
| 27 | Anthropic task budgets (beta `task-budgets-2026-03-13`): countdown injected server-side per agentic turn; not visible in response `usage`; no SDK accessor; compaction mid-turn does not reset | ✅ | docs.claude.com "Task budgets", fetched 2026-12-15 |
| 28 | OpenAI `reasoning.effort` value set is model-dependent, drawn from `none`/`minimal`/`low`/`medium`/`high`/`xhigh`/`max`; unsupported values rejected; `reasoning.mode: "pro"` is a separate axis | ✅ | platform.openai.com/docs/guides/reasoning, fetched 2026-12-15 |
| 29 | OpenAI: `max_output_tokens` caps reasoning + output; hit → status `incomplete`, `incomplete_details.reason = max_output_tokens`; may occur with no visible output after billing reasoning tokens; ≥25,000 token reserve advised when experimenting | ✅ | platform.openai.com/docs/guides/reasoning, fetched 2026-12-15 |
| 30 | Gemini: `thinking_level` per-model level sets; `max_output_tokens` is an infra cutoff that "does not change how the model allocates its thinking budget"; hit → `incomplete`, truncated or empty, billed | ✅ | ai.google.dev/gemini-api/docs/thinking, fetched 2026-12-15 |
| 31 | DeepSeek: `thinking` on/off; `reasoning_effort` ∈ {`none`,`low`,`high`,`max`}, default `high`; `minimal`→`low`, `medium`/`xhigh`→`high`; default `max_tokens` 8K/64K/128K by mode and rung | ✅ | api-docs.deepseek.com Create Chat Completion reference, fetched 2026-12-15 |
| 32 | gRPC: deadline = an instant, timeout = a duration; servers cancel on deadline expiry but "the server application is responsible for stopping any activity it has spawned"; propagation automatic in some languages, explicit in C++ | ✅ | grpc.io/docs/guides/deadlines, fetched 2026-12-15 |
| 33 | *The Tail at Scale*, Dean & Barroso, CACM 56 (2013), pp. 74–80 | ✅ | research.google/pubs/the-tail-at-scale, fetched 2026-12-15 |
| 34 | A prompt instruction that "thinks for N tokens" is a sufficient cap | ❌ wrong | Contradicted by arXiv:2501.19393 §6 (token-conditional control fails without budget forcing) and arXiv:2610.10833 (prompt-stated time budgets are not respected) |
| 35 | A low `max_output_tokens` makes the model think less | ❌ wrong | Gemini docs, 2026-12-15: the cap is "enforced by the infrastructure without changing how the model allocates its thinking budget" |
| 36 | A vendor `budget_tokens` value is honoured exactly | ❌ wrong | Anthropic docs, 2026-12-15: "the budget is a target rather than a strict cap" |
| 37 | There is a direct vendor equivalent of Anthropic's cross-request task budget on OpenAI or Google | ⚠ not found | Searched the OpenAI reasoning guide and the Gemini thinking page on 2026-12-15; neither documents a cross-request token budget with a countdown. Absence of documentation is not proof of absence |
| 38 | Major open-source serving engines enforce a per-request thinking budget natively | ⚠ not verified | Landing pages for docs.sglang.ai and docs.vllm.ai fetched 2026-12-15 showed no such parameter; not an exhaustive search of their documentation |
| 39 | Per-item latency and cost figures in §11 | ⚠ hypothetical | Labelled illustrative only at the point of use; no sourcing intended or implied |

---

## 13. What Could Not Be Verified

Six items, in descending order of consequence for a reader who wants to build this.

**13.1 Whether any serving engine enforces a thinking budget at the token level.** The paper that introduced budget forcing implemented it in a decoding harness; the vendors implement their equivalents behind their own APIs. Whether a self-hosted engine can stop generation at a *thinking-token* boundary (as opposed to a total-output boundary) was not established this pass. The practical consequence is that a self-hosted deployment of the s1 mechanism may have to implement the delimiter insertion itself, in a wrapper over the stream — which is a real piece of engineering, not a configuration flag.

**13.2 The exact form of the server-side budget countdown.** Anthropic's documentation states that the model receives "a budget-countdown marker injected server-side" and that the marker is invisible to the API caller. What the marker looks like, how it renders in the context, whether it is a message, a system note or a token-level injection, and whether it is counted in the prompt cache — none of this is documented. A team that needs to reason about prompt caching and budget interaction cannot do so from the public documentation. This is recorded as an open question, not a defect: the vendor has deliberately hidden an internal mechanism, which is a legitimate design choice and an annoying one to audit.

**13.3 Whether OpenAI or Google expose a cross-request budget.** Claim 37 in §12. Both providers' pages were fetched and read this pass; neither documents a task-level budget spanning an agentic loop with a countdown. It may exist and be undocumented, be in beta in a channel not fetched, or be named something other than "budget". I could not close this and am not going to guess.

**13.4 Any per-provider accuracy-versus-latency curve for their own effort ladders.** None of the four providers' reasoning documentation fetched this pass publishes an accuracy metric per rung, per task, or per budget. The rungs are described qualitatively ("lower effort favors speed and lower token usage"), and the only quantitative guidance found was a token-count reserve (OpenAI's ≥25,000) and a recommendation to sweep levels yourself (Google: "run your evaluations at all four levels"). **This is the single most important negative result in this guide**: the sweep in §9.1 is not optional and cannot be delegated to a vendor table, because no vendor table exists.

**13.5 The generality of the calibration and early-exit calibrations.** The §4.4 and §2.4 studies report their own boundaries honestly — the calibration-drift paper calls its 70B results inconclusive, the early-exit paper reports per-family turnover across 15 settings, the cross-task transfer result is 18 of 44 task pairs. What I could not verify is whether any of those numbers transfer to a *different* model family, a different domain, or a different price structure. The studies' own transfer findings suggest they do not, which is itself the finding.

**13.6 The value, for a given organisation, of a thinking budget relative to the boring alternatives.** No study located this pass compares a thinking budget against adding human capacity, moving an approval limit, or queueing the work — the three levers in §11.6. The comparison in §11 is an argument from arithmetic on hypothetical numbers, not a measured result. A reader should treat the *method* (write the constraint arithmetic first) as the transferable part and the *numbers* as illustrative.

---

## 14. Glossary

| Term | Definition |
|---|---|
| **Abstain** | A deliberate terminal outcome that says the service cannot determine the answer within the allowance, rather than returning a degraded answer. §7.1. |
| **Adaptive thinking** | A vendor mode (Anthropic, `thinking: {type: "adaptive"}`) in which the model decides per request whether and how deeply to think; the migration target from manual `budget_tokens`. §4.2. |
| **Budget forcing** | Decoding-time intervention that forces a maximum (insert the end-of-thinking delimiter) or minimum (suppress it, append "Wait") number of thinking tokens. arXiv:2501.19393. |
| **Budget sweep** | Evaluating accuracy, tokens and wall-clock across the rung/cap/model/prompt space on a fixed eval set. §9.1. |
| **Cap** | A hard enforcement point that stops generation at a count. Distinct from a budget: a cap is an infrastructure event, a budget is an allowance. §3.2. |
| **Cascade** | A cheap model or rung first, with escalation on failure; the cost-control family of FrugalGPT and RouteLLM. §4.5. |
| **Countdown (task budget)** | A server-side marker telling the model how many tokens remain in an agentic turn. Not exposed in the response. §6.4. |
| **Deadline** | An absolute wall-clock instant the caller will not pass. Distinguished from a timeout by gRPC's own documentation. §6.1. |
| **Deadline evaporation** | The failure in which a deadline is computed at the edge and then not propagated, so each hop starts its own clock and the worst case is the sum of timeouts. §5.4, §6.2. |
| **Early exit** | Detecting, from the trace, that the model is about to answer, and terminating further reasoning. arXiv:2504.15895. §4.3. |
| **Effort rung** | An enumerated level (`low`, `medium`, `high`, `xhigh`, `max`) expressing intent about thinking depth; a policy, not a cap. §3.4. |
| **Graceful close** | Ending a reasoning trace by *asking* the model to conclude from what it has established, instead of cutting it mid-sentence. §5.2. |
| **Hard cutoff** | A limit enforced by infrastructure on total output (including thought tokens) that does not alter the model's thinking allocation. §3.2, §8.4. |
| **Headroom** | The margin between the allowance and the deadline after the reserve for post-model work is subtracted. §3.6. |
| **Reserve** | Time or tokens held back for work that must happen after the model returns: verification, approval, assembly, transmission. §3.6, §11.3. |
| **Straggler guard** | A hedging policy that accepts the first K of N satisfying samples and cancels the rest, converting a max-of-N join into a K-th-order-statistic join. §5.6. |
| **Terminal status** | The recorded disposition of a request or a case: completed, partial, abstain, handoff, budget-exhausted, error. §6.5, §11.7. |
| **Theatre budget** | A declared allowance that is neither enforced nor measured, so it cannot be shown to have been honoured. §8.1. |
| **Thinking tokens** | Generated reasoning tokens, billed as output, generally not shown to the caller. §1.4. |
| **Timeout** | A duration measured from the start of a call; the thing that is *not* a deadline. §6.1. |
| **Truncation (confident)** | Emitting an answer derived from a cut reasoning trace in the same confident register as a completed one. §8.4. |

---

## 15. Cross-References

**Serving-side latency, owned elsewhere and not re-derived here**

- [llm_latency_optimization_guide.md](llm_latency_optimization_guide.md) — model-level optimisation, serving infrastructure, inference engines, batching, KV-cache reuse, speculative decoding, quantisation, TTFT/TPOT measurement, latency-vs-throughput, cost-latency framework. This guide takes its outputs (tokens/sec, time-to-first-token) as inputs to the budget arithmetic in §3.6 and §9.4.
- [../low_latency_genai_patterns_guide.md](../low_latency_genai_patterns_guide.md) — TTFT/TPOT anatomy, inference levers, serving frameworks, application patterns, RAG latency, concurrency, worked examples. Its perceived-latency material is the counterpart to §7.4 here.

**Adjacent depth, cross-referenced by name**

- [multi_pass_llm_pipelines_guide.md](multi_pass_llm_pipelines_guide.md) — pass structure and verification passes. The Graceful Close (§5.2) is a pipeline shape; the escalation ladder (§5.3) is a pass sequence.
- [deterministic_banking_agents_guide.md](deterministic_banking_agents_guide.md) — determinism of rule outcomes. §7.2's rule "never offer an action the answer cannot support" is enforced by the determinism boundary that guide defines.
- [agent_skill_evaluation_guide.md](agent_skill_evaluation_guide.md) — eval-set construction and skill evaluation. §9.7 is the budget-specific overlay on its methodology.
- [llm_optimization_complete_guide.md](llm_optimization_complete_guide.md) — the cost/quality optimisation taxonomy that this guide's §3 currencies sit inside.
- [rag/beyond_rag_guide.md](rag/beyond_rag_guide.md) — retrieval strategy; retrieval is treated here only as a budgeted step (§6.3, §6.5).
- [agent_versioning_guide.md](agent_versioning_guide.md) — versioning of prompts, models and policies. §9.5's requirement that a budget default be a versioned artifact is this guide's dependency on that one.

**Banking mechanics used in §11**

- [../../banking/payments_hub_guide.md](../../banking/payments_hub_guide.md) — payment hub architecture, validation and cutoff rules, routing, the payment lifecycle.
- [../../banking/payment_exception_repair_processing_guide.md](../../banking/payment_exception_repair_processing_guide.md) — the repair queue, maker-checker, the economics of the exception, and the metrics that get gamed. §7.3 and §11 are built on its controls.
- [../../banking/banking_limits_domain_guide.md](../../banking/banking_limits_domain_guide.md) — approval limits and limit hierarchies; the lever in §11.6 that a platform team does not own.
- [../../banking/real_time_payments_at_scale_guide.md](../../banking/real_time_payments_at_scale_guide.md) — cut-off windows as an operational window, and the variance-versus-defect distinction that applies to a queue's ageing in §7.3.

---

## 16. The Close

The discipline is small once it is stated plainly: **find the instant the work must be done by, derive what may be spent from it, enforce that where the model cannot argue, and decide in advance what happens when it runs out.** Everything else in this guide is the working-out.

What makes it worth its own guide is that the three currencies do not behave alike, that the newest controls are moving from a number you pass to a countdown you cannot see, and that the failure when the allowance ends is not an error but a confident answer. A system that treats "how long to think" as a config value will, eventually, be wrong in the one direction it cannot observe: fast, formatted, and wrong.

And yet the case against is not a formality (§10). Thinking longer does buy accuracy — more than 4x efficient against a best-of-N baseline, and enough to pass a model 14x its size in the right conditions. A cut-off trace often ends more confidently wrong. A queue beats a cap whenever nobody is actually waiting. And a budget is a metric that can be declared without being enforced. The workload decides; this guide only insists that the decision be made by somebody who has written the arithmetic down.

**Jack Liu Shurui, Solution Architect** — December 2026
