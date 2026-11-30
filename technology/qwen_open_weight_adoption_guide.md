# Open-Weight Model Adoption - The Permission and the Ladder: Why Qwen Spreads, and Where It Is Shut Out

> **Author:** Jack Liu Shurui · **Role:** Solution Architect
> **Repo:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Series:** Open-Weight Model Adoption - Licence, Ladder and Jurisdiction
> **Focus:** Banking and regulated industries (Singapore, EU, global)
> **Last Updated:** November 2026

---

### Table of Contents

1. [Overview, Decoders and the Premise Under Test](#1-overview-decoders-and-the-premise-under-test)
2. [Testing the Premise](#2-testing-the-premise)
3. [The Permission: Licence Mechanics Family by Family](#3-the-permission-licence-mechanics-family-by-family)
4. [The Ladder: A Checkpoint at Every Deployment Size](#4-the-ladder-a-checkpoint-at-every-deployment-size)
5. [The Derivative Ecosystem](#5-the-derivative-ecosystem)
6. [The Capability Question, Refused](#6-the-capability-question-refused)
7. [Multilingual and Long-Context Dimensions](#7-multilingual-and-long-context-dimensions)
8. [Tooling and Agentic Fit](#8-tooling-and-agentic-fit)
9. [The Counterweight: Jurisdiction, Procurement and the Rooms Qwen Is Not In](#9-the-counterweight-jurisdiction-procurement-and-the-rooms-qwen-is-not-in)
10. [Cost and Efficiency Structure](#10-cost-and-efficiency-structure)
11. [A Model-Selection Decision Frame](#11-a-model-selection-decision-frame)
12. [Failure Modes and Anti-Patterns](#12-failure-modes-and-anti-patterns)
13. [Cymbal Bank: A Worked Example](#13-cymbal-bank-a-worked-example)
14. [The Claims Audit](#14-the-claims-audit)
15. [What Could Not Be Verified](#15-what-could-not-be-verified)
16. [Glossary, Cross-References and Closing Summary](#16-glossary-cross-references-and-closing-summary)

---

## 1. Overview, Decoders and the Premise Under Test

The sentence that starts most conversations about Qwen is some variant of "so many companies choose Qwen now". It arrives as background, not as a claim to be checked. This guide treats it as a hypothesis. The evidence assembled here supports a narrower statement about downloads, derivatives and catalogue presence, and it does not support a statement about how many companies have adopted the family. Those are different claims, and the distance between them is the subject of section 2.

The guide has a second purpose. The licence argument that circulates with the adoption claim is usually wrong in its details. The popular version says Qwen has no user ceiling and Llama does, so Qwen is the enterprise-safe choice. The licence texts say otherwise. Qwen's bespoke generations carried a 100 million monthly-active-user ceiling, one mid-size Qwen2.5 checkpoint was non-commercial, and Llama's ceiling is 700 million monthly active users, which is higher and therefore less binding for almost every buyer. The real differentiator is narrower, later and stronger, and section 3 states it without softening either side.

### 1.1 The decoder

Ten terms carry most of the argument in this guide. They are defined here once and used precisely afterwards.

| Term | Working definition | Why it decides something |
|---|---|---|
| Open weight | Weights downloadable and runnable by the licensee | Lets you self-host, but says nothing about training data or code |
| Open source (model) | Weights plus code, data and reproducible build under an OSI-style licence | Almost no frontier family qualifies; do not use the terms interchangeably |
| Licence | The legal instrument attached to a specific checkpoint | It is per checkpoint, not per family, and it changes between generations |
| User ceiling | A monthly-active-user threshold above which a separate licence is required | Determines whether a consumer-scale product can ship the model |
| Checkpoint | A specific set of weights at a specific size and training stage | The unit of procurement, evaluation and licence review |
| Size ladder | The set of checkpoints a family publishes across parameter counts | Determines whether one vendor can serve pilot, production and edge |
| Derivative model | A public model that declares the checkpoint as its base | Measures fine-tuning gravity, not deployment count |
| Base model | The pretrained checkpoint before instruction tuning | A fine-tune of a base usually inherits the base licence |
| Adoption inference | Reasoning from public artefacts to private purchasing behaviour | The step where most Qwen arguments overreach |
| Acceptable-use policy | Contractual restrictions on what the model may be used for | Survives Apache-2.0 in some families and disappears in others |

The distinction between open weight and open source is not academic. Every family in this guide ships weights. None ships the training corpus. A licence that permits commercial use of weights still leaves the licensee unable to audit what went into them, unable to rebuild them, and dependent on the publisher for the next version. That dependency is a supply-chain fact, and it does not disappear when the licence text says Apache-2.0.

### 1.2 The measured gap in this repository

The parent measurement pass on 30 November 2026 searched 695 markdown files in this repository. The numbers describe coverage, not adoption, and they are printed here because they set the evidentiary baseline for everything that follows.

- `qwen` matches 27 files, and every one is a passing mention rather than a treatment.
- The densest mentions are `ai_llm/china_ai_agent_frameworks.md` (about 40, a framework catalogue) and `ai_llm/chinese_tokenization_guide.md` (about 15).
- Other clusters: `technology/huggingface_vs_csghub_guide.md` (5), `technology/on_prem_llm_deployment_guide.md` (5), `technology/cloud_providers_guide.md` (4), `ai_llm/llm_instruction_tuning_guide.md` (4), `ai_llm/ollama_xinference_localai_guide.md` (4).
- `open weight` matches 19 files. `llama` matches 69, of which 21 are the `llama.cpp` runtime. `mistral` matches 38. `gemma` matches 14.
- The phrase `model licence` or `model license` matches exactly 1 file.
- The phrase `downloads on hugging` matches 0 files.
- `apache` matches 210 files, overwhelmingly as a licence-name mention, which is not coverage of any argument about it.

So the repository that contains this guide had no prior treatment of open-weight adoption, no licence comparison across families, and no download analysis. Twenty-seven passing mentions across 695 files is the gap this document fills. The gap is also a warning: the confident sentences people write about Qwen adoption are rarely backed by a measurement, and this repository was no exception until now.

### 1.3 The premise, the thesis, the counterweight

> **Premise under test:** "So many companies choose Qwen." Tested in section 2. Verdict: the public evidence supports Qwen's position as a first-class default in the open-weight middle of the market, and does not support any company-count claim.

> **Thesis:** Companies do not adopt a model family; they adopt a permission and a size ladder. Qwen's advantage from Qwen3 onward is that both are unusually unconstrained: Apache-2.0 at every rung, including the 235B-A22B flagship and the 480B Coder, with no user ceiling and no acceptable-use addendum.

> **Counterweight, stated before the argument rather than after it:** for a Western regulated enterprise the licence is the smaller problem and jurisdiction is the larger one. A bank can read an Apache-2.0 text in an afternoon. It cannot read its way out of a model-origin risk assessment, a data-sovereignty rule, or a procurement restriction. Section 9 argues this as hard as section 3 argues the thesis, because a guide that explains Qwen's spread without explaining the rooms it is excluded from is advocacy, not analysis.

The thesis is deliberately narrower than the folklore. It does not claim Qwen is better. It does not claim Qwen is more widely deployed by companies. It claims that a permission with no ceiling and a ladder with no gap is what wins the middle of a market where most buyers are not benchmarking at the frontier. Section 3 shows that the permission advantage is generational, not eternal. Section 9 shows that the permission is necessary but not sufficient.

### 1.4 Boundary against the neighbour guides

This guide does not re-derive material that already exists next door. Three boundaries apply.

- **Deployment mechanics, GPU sizing, memory bandwidth, quantization and MoE-versus-dense internals** are owned by [on_prem_llm_deployment_guide.md](on_prem_llm_deployment_guide.md) sections 8 through 11. This guide references those sections and adds only the adoption consequence.
- **The China generative-AI regime, data-sovereignty rules and hub-level compliance** are owned by [huggingface_vs_csghub_guide.md](huggingface_vs_csghub_guide.md) section 8, especially 8.2 and 8.4. Section 9 here cites that section instead of restating the regulation.
- **Model-choice consequences for agent behaviour and platform lock-in** are owned by [ai_llm/ai_agent_drift_guide.md](ai_llm/ai_agent_drift_guide.md) section 7 and [ai_llm/enterprise_ai_platforms_guide.md](ai_llm/enterprise_ai_platforms_guide.md) section 8. This guide stops at the selection decision.

One more boundary is methodological. Every count in this guide is a public artefact with a retrieval date. None of them is a customer list. Where the two are conflated, the guide says so in the sentence where the conflation happens.

---

## 2. Testing the Premise

The premise is quantitative: "so many companies choose Qwen". To test it you need a denominator and a numerator. The denominator is the population of companies that make model-selection decisions. The numerator is the subset that selected a Qwen checkpoint for a workload that matters. Neither number is public. What is public is a set of proxies, and each proxy has a known bias. This section walks the proxies, states what each can carry, and then gives the verdict.

### 2.1 What evidence would actually establish the claim

Five kinds of evidence could, in principle, establish a company-count claim. It is worth naming them before looking at what exists, because the gap between the list and the evidence is the finding.

| Evidence type | What it would establish | Does it exist publicly? |
|---|---|---|
| A registry of enterprise deployments | Counts of named organisations running the model in production | No. No vendor or third party publishes one |
| Procurement or contract disclosures | Named buyers, volumes and terms | Only for public-sector tenders, and not for model families as such |
| Revenue or usage disclosures segmented by model family | Paying customers per family | No. Alibaba reports cloud revenue, not Qwen enterprise customer counts |
| Independent adoption surveys with sampling method | Estimated population proportions with error bars | None found in this pass for open-weight families |
| Telemetry from a common serving layer | Distinct organisations serving a checkpoint | Not public; inference providers do not publish per-family org counts |

A defensible claim would combine at least two of these and state the sampling frame. Nothing in the public record does. What exists is the next best thing: artefacts that measure activity rather than organisations, and those artefacts are worth reading carefully as long as nobody relabels them.

### 2.2 What actually exists

**Download counts.** Hugging Face reports a rolling 30-day download figure per repository, not a cumulative total and not a unique-user count. On 30 November 2026 the measured figures included Qwen3-0.6B at 12,911,604, Qwen2.5-7B-Instruct at 6,094,765, Qwen3-8B at 5,407,244, Qwen3-32B at 3,884,468 and Qwen2.5-0.5B-Instruct at 3,449,577. Comparable figures were Llama-3.1-8B-Instruct at 3,763,153, Qwen2.5-3B-Instruct at 1,867,976, Mistral-7B-Instruct-v0.3 at 1,723,474, Llama-3.2-1B-Instruct at 1,359,045 and DeepSeek-V3 at 866,047. At the large end, Qwen2.5-72B-Instruct stood at 161,585, Llama-3.3-70B-Instruct at 165,587 and Qwen3-235B-A22B at 217,233.

Three biases make these numbers unusable as an adoption share.

- **Gating bias.** Llama and Gemma checkpoints require authenticated access; Qwen checkpoints do not. A gated download is a deliberate, logged act by an identified account. An ungated download can be a CI job, a mirror, a crawler, or the same team pulling the same file into forty containers. The comparison systematically favours ungated families.
- **Automation bias.** Small checkpoints are downloaded by pipelines far more often than large ones. Qwen3-0.6B leading the table is a statement about how often a tiny model is pulled for tests, embeddings, drafting and CI, not a statement that more companies chose it than chose the 8B.
- **Refresh bias.** A 30-day window measures current activity. A family that shipped a new generation last month looks larger than a family whose users are pinned to a stable release. Qwen's release cadence is high, which inflates its window relative to families that ship less often.

**Derivative counts.** The count of public models declaring a checkpoint as `base_model` measures fine-tuning gravity. On 30 November 2026 the figures were Qwen2.5-7B at 2,014, Qwen3-8B at 4,000 or more with the pagination cap reached, Llama-3.1-8B at 3,231, Qwen2.5-3B at 1,163, Qwen3-30B-A3B at 318, Qwen3-235B-A22B at 108 and Llama-3.1-405B at 33. These are the most interesting numbers in the public record, and section 5 reads them properly. Their limit is that a derivative is a publishing act by an individual or a small team, not a procurement decision by an enterprise. A hobbyist LoRA and a bank's production adapter both count as one.

**Catalogue presence.** Qwen models became available in Amazon Bedrock on 18 September 2025, per the AWS News Blog, with four Qwen3 models. Azure and Microsoft Foundry catalogue listings include qwen3-32b and qwen3-embedding-0.6b, with newer slug variants visible in search fragments and not page-verified this pass. Catalogue presence proves that a hyperscaler's product team judged the model worth integrating and supporting. It does not prove that customers bought it, and hyperscalers list many models that see little use.

**Vendor statements.** Alibaba and the Qwen Team publish capability claims and release notes. They do not publish per-family enterprise customer counts. An absence of that disclosure is not evidence of weakness; it is simply an absence, and it means the company-count claim cannot be sourced to the party that would know.

### 2.3 What the evidence supports

The evidence supports four statements and no more.

1. Qwen is a first-class fine-tuning base at the 7-8B class, in the same order of magnitude as the most-used alternative: 2,014 derivatives for Qwen2.5-7B and 4,000-plus for Qwen3-8B against 3,231 for Llama-3.1-8B.
2. Qwen has a broad, actively downloaded small-checkpoint surface, led by a 0.6B model that is pulled more than any other checkpoint measured here.
3. Qwen is integrated into mainstream commercial inference catalogues, including Amazon Bedrock since September 2025.
4. Qwen ships a size ladder with a checkpoint at nearly every deployment size, under a licence that from Qwen3 onward carries no ceiling.

Those four statements are enough to explain why an architect reaches for Qwen first when the constraint set is "open weights, self-hostable, commercially usable, fits the GPU we have". They are not enough to explain a company count.

### 2.4 The verdict

**The premise as stated is unproven and probably unprovable from public data.** There is no public dataset of companies that adopted Qwen. There is no independent adoption survey for open-weight families that this pass could find. Alibaba does not publish per-family enterprise customer counts. Download counts measure artefacts, not organisations, and they are biased in Qwen's favour by the absence of gating. Derivative counts measure publishing behaviour, not purchasing.

What the evidence does support is a market-position claim: Qwen is a default choice in the open-weight middle of the market, on par with the strongest alternative as a fine-tuning base and broader than most as a size ladder. "Default in the middle" is a weaker and more useful sentence than "so many companies choose Qwen", because it tells you where the family wins and, by omission, where it does not.

The rest of this guide therefore argues the mechanism rather than the headcount. A permission and a ladder are observable, comparable across families, and actionable in a procurement meeting. A company count is none of those things.

---

## 3. The Permission: Licence Mechanics Family by Family

A licence is not a family property. It is a checkpoint property. Hugging Face encodes it per repository, and the same family name can carry Apache-2.0 on one size, a bespoke agreement on another and a research-only agreement on a third. This section reads the texts, not the tags. Every row below was fetched at source on 30 November 2026 unless marked otherwise.

### 3.1 The licence table

| Family and checkpoint | Declared licence | Instrument and date | The term that matters |
|---|---|---|---|
| Qwen1.5-7B-Chat, Qwen1.5-72B-Chat | `license:other` | Tongyi Qianwen License Agreement, Release Date 3 August 2023 | Commercial use permitted, but a product above 100 million monthly active users must request a licence |
| Qwen2-7B-Instruct | `license:apache-2.0` | Apache-2.0 | No ceiling, no acceptable-use addendum |
| Qwen2-72B-Instruct | `license:other` | Tongyi Qianwen License Agreement | Same 100 million monthly-active-user ceiling |
| Qwen2.5-0.5B, 1.5B, 7B, 14B, 32B-Instruct, Coder-32B | `license:apache-2.0` | Apache-2.0 | No ceiling |
| Qwen2.5-3B-Instruct | `license:other` | Qwen Research License Agreement, Release Date 19 September 2024 | Non-commercial only; commercial use requires a licence from the publisher |
| Qwen2.5-72B-Instruct | `license:other` | Qwen License Agreement, Release Date 19 September 2024 | Same 100 million monthly-active-user ceiling |
| Qwen3-0.6B, 1.7B, 4B, 8B, 14B, 32B, 30B-A3B, 235B-A22B, Coder-480B-A35B, VL-8B, Embedding-8B, QwQ-32B | `license:apache-2.0` | Apache-2.0, Qwen3-8B licence text fetched | No ceiling, no use addendum |
| Llama-3.1-8B-Instruct, 70B, 405B | `license:llama3.1` | Llama 3.1 Community License Agreement, Version Release Date 23 July 2024 | 700 million monthly active users triggers a discretionary Meta grant |
| Llama-3.2-1B and 3B | `license:llama3.2` | Llama 3.2 Community License | Same community-licence structure |
| Llama-3.3-70B-Instruct | `license:llama3.3` | Llama 3.3 Community License | Same community-licence structure |
| Llama-4-Scout-17B-16E-Instruct | `license:other` | Llama 4 Community License | Separate generation, separate terms |
| Gemma-2-9B-IT, Gemma-3-4B-IT, 12B-IT, 27B-IT | `license:gemma` | Gemma Terms of Use, last modified 1 April 2026 | No user threshold; pass-through of use restrictions, notice file, remote-restriction right |
| Gemma 4 | Apache-2.0 | Gemma 4 license at gemma.ai/resources/apache-2/ | The family's newest generation moved to Apache-2.0 |
| Mistral-7B-Instruct-v0.3, Mixtral-8x7B-v0.1, Nemo-2407, Small-3.1-24B, Magistral-Small-2506, Devstral-Small-2507 | `license:apache-2.0` | Apache-2.0 | No ceiling |
| Mistral-Large-Instruct-2411 | `license:other`, `license_name: mrl` | Mistral AI Research License 0.1 | Research only; commercial use by a company's staff is expressly excluded |

The table itself is the argument against generalising. "Qwen is Apache-2.0" is true for Qwen3 across the whole ladder, including the flagship, and false for parts of Qwen1.5, Qwen2 and Qwen2.5. The on-prem neighbour guide's section 10 table records "Qwen 2.5, Apache 2.0" as a wholesale row. That summary is right for five of the seven Qwen2.5 instruction sizes and wrong for two of them: the 3B was non-commercial, and the 72B carried the bespoke agreement. The nuance belongs here, not as an edit to that file, because the neighbour is answering "what licence does this deployment carry" and this guide is answering "what does the licence do to adoption".

### 3.2 The user ceiling, handled precisely

The ceiling clause in the Tongyi Qianwen agreement is conditional and specific: if you are commercially using the materials and your product or service has more than 100 million monthly active users, you shall request a licence from the publisher. The Qwen License Agreement of 19 September 2024 repeats the same threshold. The Qwen Research License of the same date does not use a threshold at all; it restricts the whole grant to non-commercial purposes and requires a licence for any commercial use.

Llama's clause is structurally similar and numerically different. Section 2 of the Llama 3.1 Community License Agreement, version dated 23 July 2024, requires a request to Meta if the monthly active users of the product or service exceed 700 million in the preceding calendar month, with Meta granting in its sole discretion. Seven hundred million is seven times Qwen's old threshold. For nearly every enterprise on earth, neither number binds. For a consumer platform with global reach, Llama's is less likely to bind.

That comparison kills the naive framing outright. The sentence "Qwen has no ceiling and Llama does" is false for the generations where the ceiling existed, and misleading even where it did not, because Llama's ceiling is higher. A guide that repeated the folklore would be wrong on the texts, and a reader who checked would stop trusting the rest.

What survives is more precise and more useful. The difference is not the size of the threshold. It is the **structure of the permission**:

- Apache-2.0 grants rights to anyone, for any use, with no counterparty, no request process and no discretionary approval. A legal team can clear it by reading it once.
- A bespoke agreement with a ceiling creates a counterparty. Below the threshold you are fine; above it you need a grant that the licensor may refuse. The clause is dormant for most buyers but it changes the character of the asset from "owned permission" to "licensed permission".
- A community licence adds an acceptable-use policy that travels with the model and, in Llama's case, a naming obligation that reaches into the bank's model registry.
- A research licence removes commercial use entirely for the covered checkpoints, which is a categorical exclusion rather than a threshold.

For a bank, the practical difference between Apache-2.0 and a 100 million ceiling is not that the bank has 100 million users. It is that Apache-2.0 requires no vendor conversation, no legal interpretation of a bespoke clause, and no renewal risk when the product scales. That is why the Qwen3 generation matters more than the Qwen2.5 generation, and why the correct claim is generational rather than family-wide.

### 3.3 Gemma: no threshold, more conditions

The Gemma Terms of Use last modified 1 April 2026 contain no monthly-active-user threshold. Read only for ceilings, Gemma looks permissive. Read fully, it imposes a different kind of constraint.

- Section 3.2 use restrictions must be passed through to downstream recipients as an enforceable provision.
- The recipient must receive a copy of the agreement.
- A Notice text file must be included in distributions.
- Modifications must be prominently noticed.
- Google reserves the right to restrict usage remotely or otherwise if it believes the terms are breached.
- Termination requires deletion of all copies.
- Governing law is California, Santa Clara County.

The remote-restriction right is the clause a bank's outsourcing and exit-review functions will flag. It is not a user ceiling. It is a continuing control over deployed artefacts, exercised at the publisher's discretion, in the publisher's home jurisdiction. For a model running inside a bank's perimeter on client data, a clause that permits remote restriction is a vendor-risk item even when no ceiling exists.

Gemma 4 then moved to Apache-2.0, per the same terms page pointing to the Gemma 4 license. That is the cleanest example in this repository of why a family's licence cannot be generalised across generations, and it cuts in Gemma's favour: the newest generation removed the pass-through and remote-restriction machinery that the previous generation carried. A 2024 statement about Gemma and a 2026 statement about Gemma are both true and describe different permissions.

### 3.4 Mistral: Apache below the top, research-only at the top

Mistral's small and mid checkpoints are Apache-2.0: Mistral-7B-Instruct-v0.3, Mixtral-8x7B-Instruct-v0.1, Mistral-Nemo-Instruct-2407, Mistral-Small-3.1-24B-Instruct-2503, Magistral-Small-2506 and Devstral-Small-2507. Its flagship, Mistral-Large-Instruct-2411, carries the Mistral AI Research License 0.1.

MRL 0.1 defines research purposes as solely personal, scientific or academic, and expressly non-profit and non-commercial. It excludes use by individuals or contractors employed by companies in the context of their daily tasks, and it excludes distribution by a commercial entity including through a hosted service. Any other use requires a licence from Mistral at its sole discretion.

This is more restrictive than the Llama community licence, not less. A company cannot use MRL-covered weights for its own internal commercial work without a separate grant. So the "open-weight family with a permissive top rung" set is smaller than it looks: Llama's top rung is a community licence with a 700 million threshold, Mistral's top rung is non-commercial, Gemma's pre-4 top rung carries pass-through and remote restriction, and Qwen3's top rung is Apache-2.0 with none of those. That sentence, and not the folklore about ceilings, is the differentiator this guide will defend.

### 3.5 What the permission actually buys

The permission buys four things that show up in procurement, not in benchmarks.

1. **No counterparty.** Apache-2.0 needs no signature, no request, no discretionary grant. Legal review is a reading exercise, not a negotiation.
2. **No scale trigger.** There is no user count at which the permission changes character.
3. **No use addendum.** There is no acceptable-use policy that a bank's model-risk function must map to its own policies, and no remote-restriction clause that survives deployment.
4. **No inherited restriction through derivatives.** A fine-tune of an Apache-2.0 checkpoint can be released on the same terms; a fine-tune of a community or research checkpoint inherits the addendum or the non-commercial bar.

Those four are why the licence is the first gate in section 11 and why the licence alone is not the decision. A permission with no ceiling is necessary for a commercial deployment. It is not sufficient for a regulated one, because it says nothing about where the model came from, who maintains it, or whether the institution is allowed to use it at all. Section 9 takes that up.

---

## 4. The Ladder: A Checkpoint at Every Deployment Size

Procurement does not buy a model. It buys a size that fits a GPU estate, a latency budget and a cost envelope, and then it asks whether the same family can serve the next size up without a new vendor review. A family with a checkpoint at every rung wins that conversation before any benchmark is opened. A family with a hole at the rung where pilots live loses it, even if its flagship is excellent.

### 4.1 The size ladder, as published

| Family and generation | Checkpoints | Total parameters | Active parameters (MoE) | Declared context | Licence posture |
|---|---|---|---|---|---|
| Qwen3 | 0.6B, 1.7B, 4B, 8B, 14B, 32B | 0.6B to 32B | Dense | 40,960 configured; 32K declared at 0.6B to 4B, 128K at 8B and above | Apache-2.0 across all rungs |
| Qwen3 MoE | 30B-A3B | 30B | 3B | 40,960 configured; 128K declared | Apache-2.0 |
| Qwen3 MoE | 235B-A22B | 235B | 22B | 40,960 configured; 128K declared | Apache-2.0 |
| Qwen3 Coder | Coder-480B-A35B | 480B | 35B | 40,960 configured; 128K declared | Apache-2.0 |
| Qwen2.5 | 0.5B, 1.5B, 3B, 7B, 14B, 32B, 72B | 0.5B to 72B | Dense | 32K at 0.5B to 3B, 128K at 7B and above | Apache except 3B research-only and 72B bespoke |
| Qwen2 | 7B, 72B | 7B and 72B | Dense | 32K, 128K with YaRN | Apache at 7B, bespoke at 72B |
| Qwen1.5 | 7B, 72B | 7B and 72B | Dense | 32K | Bespoke at both sizes |
| Llama 3.1 | 8B, 70B, 405B | 8B to 405B | Dense | 128K | Community licence, 700M threshold |
| Llama 3.2 | 1B, 3B | 1B and 3B | Dense | 128K | Community licence |
| Llama 3.3 | 70B | 70B | Dense | 128K | Community licence |
| Llama 4 | Scout-17B-16E | Not verified this pass | 17B, 16 experts | Vendor-declared long context | Separate community licence |
| Gemma 2 | 9B, 27B | 9B and 27B | Dense | 8K | Gemma Terms |
| Gemma 3 | 4B, 12B, 27B | 4B to 27B | Dense | 128K | Gemma Terms |
| Gemma 4 | New generation | Not verified this pass | Not verified this pass | Not verified this pass | Apache-2.0 |
| Mistral | 7B, 8x7B, 24B, Large | 7B to Large | 8 experts, active count not verified this pass | 32K to 128K | Apache below Large, MRL at Large |

Two caveats on the table. The Qwen context figures were checked against the published `config.json` of Qwen3-0.6B, 4B, 8B, 30B-A3B, 235B-A22B and Qwen2.5-3B/7B on 30 November 2026, all of which declare a 40,960-token position window except the Qwen2.5 pair (32,768 and 131,072 respectively). Context figures for the other families were not re-verified from model cards in this pass and should be treated as declared rather than tested. Parameter totals for mixture-of-experts checkpoints describe the whole model; the active-parameter column is the number that drives inference cost, and section 10 explains why without re-deriving the architecture.

A third caveat is scope. The rows list the checkpoints whose licence was verified in this pass, not every size a family ever published. Qwen1.5 and Qwen2 shipped other sizes whose terms were not checked, and the Qwen3 line omits the newer generation slugs seen in catalogue fragments. The table is a licence map, not a complete catalogue, and the difference matters when a procurement team uses it as a checklist.

### 4.2 Why the ladder outweighs the benchmark in procurement

A procurement decision is a constrained fit, not a ranking. The constraints arrive in a fixed order: admissibility, licence, memory, latency, cost, quality. A family that clears the first five constraints at the size you can afford gets evaluated on the sixth. A family that clears the sixth but fails the first five never gets evaluated at all.

The ladder matters because it collapses six vendor reviews into one. If the 8B serves the pilot, the 32B serves the first production workload and the 235B serves the quarterly re-assessment, the bank reviews one licence, one supplier relationship, one tokenizer family, one prompt and template convention, and one evaluation harness. If the sizes come from three families, each rung carries its own legal review, its own provenance file and its own regression suite. That administrative cost is real, it is recurring, and it never appears in a benchmark table.

The ladder also matters because pilots migrate upward. A workload that starts at 7B because the GPU is available will be re-pointed at 32B when the business case justifies more hardware. A family with a gap at 32B forces either a vendor change at the worst moment or a stay at 7B past the point where quality is adequate. Qwen3's dense ladder covers 0.6, 1.7, 4, 8, 14 and 32 billion parameters with the same licence, and its MoE rungs at 30B total and 235B total cover the two sizes where a bank would otherwise need a different family or a multi-GPU dense deployment.

### 4.3 The gaps in the ladder, and why they matter

The ladder is not uniformly licensed, and the exceptions sit exactly where cost-sensitive work happens.

- **Qwen2.5-3B-Instruct was non-commercial** under the Qwen Research License of 19 September 2024. Three billion parameters is the size a team picks for a laptop-class demo, a CPU-only pilot, or a cheap classification service. A team that standardised on Qwen2.5 at 3B for a commercial proof of concept was, on the licence text, outside the grant.
- **Qwen2.5-72B-Instruct carried the 100 million ceiling** under the Qwen License Agreement of the same date. The largest Qwen2.5 checkpoint was therefore the one with a counterparty, which inverts the usual expectation that the flagship is the most restricted and the small models are free.
- **Qwen2-72B and both Qwen1.5 sizes carried the Tongyi agreement**, so the bespoke instrument appears in all three pre-Qwen3 generations at the 72B rung, and at both Qwen1.5 sizes.
- **Qwen3 closed the gaps.** Every listed Qwen3 checkpoint, including the flagship and the Coder, is Apache-2.0.

The lesson is procedural. A ladder is a claim about coverage, and coverage must be checked rung by rung against the licence, not assumed from the family name. The same discipline applies to every other family in the table: Llama's 4 Scout is not licensed like Llama 3.1, Gemma 4 is not licensed like Gemma 3, and Mistral Large is not licensed like Mistral Small.

### 4.4 What a complete ladder looks like for a bank

A bank's estate usually needs five rungs, and it is worth naming them so the ladder can be scored rather than admired.

| Rung | Typical use | Size band | Constraint that dominates |
|---|---|---|---|
| Edge or CPU | Classification, redaction, routing | 0.5B to 2B | Memory and licence clarity |
| Pilot | Internal assistant, document Q and A | 3B to 8B | Licence at the exact checkpoint |
| Production dense | Client-facing summarisation, extraction | 8B to 32B | Latency, cost, evaluation |
| Production MoE | High-throughput internal reasoning | 30B total and above | GPU memory, serving maturity |
| Re-assessment | Hard cases, distillation teacher | 200B and above | Access, cost, and whether you need it at all |

Qwen3 covers all five rungs under one licence, which is unusual. Llama covers four comfortably and the top rung at a scale few banks will host. Gemma covers the lower four. Mistral covers the lower four and stops at a research licence for the fifth. That coverage map, more than any score, explains why an architect with a fixed GPU estate and a fixed legal budget keeps arriving at the same family.

---

## 5. The Derivative Ecosystem

A derivative count is the closest public proxy to "someone found this checkpoint worth building on". It is not an adoption count, because a derivative is a publishing act rather than a purchase, but it is a better signal than downloads: a download can be automated, while a published fine-tune usually means a person trained, evaluated, named and uploaded a model. Read correctly, the derivative data is the guide's most original evidence, and it does not say what the folklore says.

### 5.1 The measured counts

| Checkpoint | Public derivatives declaring it as base | Class |
|---|---|---|
| Qwen/Qwen3-8B | 4,000 or more (pagination cap reached) | 7-8B |
| meta-llama/Llama-3.1-8B | 3,231 | 7-8B |
| Qwen/Qwen2.5-7B | 2,014 | 7-8B |
| Qwen/Qwen2.5-3B | 1,163 | 3B |
| Qwen/Qwen3-30B-A3B | 318 | 30B MoE |
| Qwen/Qwen3-235B-A22B | 108 | 235B MoE |
| meta-llama/Llama-3.1-405B | 33 | 405B |

All counts retrieved from the Hugging Face API on 30 November 2026 by paginating the `base_model` filter. The Qwen3-8B figure hit the page cap, so it is a floor, not a total.

### 5.2 What the numbers actually show

**The derivative economy is a 7-8B phenomenon.** Every checkpoint in the thousands is a 7-8B model. The 30B mixture has 318 derivatives, the 235B has 108, and the 405B has 33. Between the 8B class and the 235B class the count falls by more than an order of magnitude, and between the 235B and the 405B it falls again. Whatever people are building, they are building it on a model that fits one accelerator and fine-tunes in an afternoon.

**At 7-8B the two leading families are the same order of magnitude.** Qwen3-8B at 4,000-plus, Llama-3.1-8B at 3,231 and Qwen2.5-7B at 2,014 are all in the low thousands. The spread between the top two is about 1.2 to 1, and the spread between Qwen2.5-7B and Llama-3.1-8B runs the other way. This is not the signature of a family that everyone chose. It is the signature of two families that are both first-class fine-tuning bases, with the newest Qwen release enjoying a recency lift.

**At the large end the ratio inverts, and the absolute numbers are small.** Qwen3-235B has 108 derivatives against 33 for Llama-3.1-405B, a ratio above 3 to 1. But 108 and 33 are both rounding errors next to 4,000. The inversion is interesting as a signal about which flagship people can actually afford to fine-tune, not as a procurement argument. A bank choosing a teacher model for distillation does not care that 108 strangers published adapters.

**Qwen2.5-3B's 1,163 derivatives are a licensing caution, not a selling point.** The checkpoint was non-commercial under the Qwen Research License, yet it attracted over a thousand public derivatives. Some are research artefacts, which the licence permits. Some are almost certainly commercial fine-tunes published by people who read the download button and not the licence. The count measures enthusiasm, not compliance, and it is a reminder that derivative volume is never a licence audit.

### 5.3 The variant surface

Derivative volume is concentrated where the family ships task-specific starting points. Qwen's variant surface is broad:

- **Coder.** Qwen2.5-Coder-32B is Apache-2.0; Qwen3-Coder-480B-A35B is Apache-2.0 and activates 35B parameters. Code is the workload with the highest fine-tune and agent demand, and a coder checkpoint gives teams a base that is already aligned to the task.
- **Reasoning.** QwQ-32B is Apache-2.0, and the Qwen3 dense models ship thinking modes. A reasoning base attracts distillation derivatives, which is where a lot of the 8B derivative volume comes from.
- **Vision.** Qwen3-VL-8B is Apache-2.0. Vision derivatives are fewer because multimodal fine-tuning costs more, but the checkpoint exists at a size a single node can serve.
- **Embedding.** Qwen3-Embedding-8B is Apache-2.0, and Microsoft Foundry lists a qwen3-embedding-0.6b entry as a CPU-optimised variant, which matters for retrieval stacks that want one vendor's tokenizer across generation and embedding.
- **Base and instruct pairs.** Most sizes ship both. A base checkpoint is what a domain fine-tune starts from; an instruct checkpoint is what a team evaluates before deciding to fine-tune at all.

The variant surface compounds the ladder advantage. A team that adopts Qwen for generation can use the same family for code, retrieval embeddings and vision without a second licence review, a second tokenizer, or a second evaluation harness. That is an integration saving, and integration savings are what make a family sticky in a way that a benchmark delta never does.

### 5.4 The fine-tune-base effect

A fine-tune base is not just a model. It is a starting point with a known tokenizer, a known chat template, a known set of community tooling, and a known set of failure modes that other people have already documented. That ecosystem lowers the cost of the first experiment, and the first experiment is what creates the derivative.

This effect explains the concentration better than quality does. Qwen3-8B did not reach 4,000 derivatives because it scored higher on a leaderboard; it reached that figure because it shipped Apache-2.0, at 8B, with a chat template that works in vLLM and SGLang out of the box, at the moment when a large population of developers was looking for a post-Llama-3 base they could fine-tune without a gated download. The permission and the tooling did the work. The benchmark may have helped at the margin.

The same effect sets the ceiling on what derivatives can prove. They prove that a family is a first-class base. They do not prove that enterprises deploy it, because enterprises fine-tune privately and publish nothing. A bank's adapter for a trade-finance classifier will never appear in a `base_model` filter. The public derivative count is the visible tip of a private distribution, and the shape of the tip is informative while the size of the iceberg is not.

### 5.5 What the derivative evidence supports

Three statements, and no more.

1. Qwen is a first-class fine-tuning base at the 7-8B class, on par with the most-used alternative. The numbers are the same order of magnitude and the ordering flips between generations.
2. Derivative activity collapses above 30B for every family. Flagship fine-tuning is a specialist activity, not a market signal.
3. The variant surface, not the flagship, is where the family earns its keep: coder, reasoning, vision and embedding checkpoints under one licence reduce integration cost for the buyer.

The evidence does not support "dominant base". It supports "first-class base with a broad variant surface", which is exactly the claim section 2 said the public record could carry.

---

## 6. The Capability Question, Refused

This section refuses to rank. That is a deliberate choice, not a dodge. A guide that ranks one family above another on the basis of a benchmark is making a claim it cannot support for the reader's workload, and the claim will be stale before the guide is. What can be done honestly is to report who claimed what, on what date, against which comparison set, and then describe what an enterprise should measure instead.

### 6.1 The claims, with authors and dates

The Qwen Team published "Qwen3: Think Deeper, Act Faster" on 29 April 2025. The post announced two mixture-of-experts models (235B-A22B and 30B-A3B) and six dense models (32B, 14B, 8B, 4B, 1.7B, 0.6B) under Apache 2.0. It claimed that the flagship "achieves competitive results" against DeepSeek-R1, o1, o3-mini, Grok-3 and Gemini-2.5-Pro. It claimed that Qwen3-4B "can rival the performance of Qwen2.5-72B-Instruct". It claimed 119 languages and dialects, and 36 trillion pre-training tokens against Qwen2.5's 18 trillion.

Every one of those is a vendor claim on a vendor's blog with a vendor-chosen comparison set. That does not make them false. It makes them unaudited. The comparison set is the part to notice: a vendor picks the models it has results for, on the benchmarks where its training invested, at the moment of release. A competitor released a week later is absent. A benchmark that saturated is absent. A workload the vendor does not serve is absent.

The same discipline applies to every other family. Meta's Llama model cards carry Meta's claims and Meta's comparison sets. Google's Gemma cards carry Google's. Mistral's release notes carry Mistral's. A model card is a marketing document with a technical appendix, and the appendix is not peer-reviewed.

### 6.2 Why top-of-market deltas do not predict production

Even if every claim were independently confirmed, the deltas at the top of the market would not tell a bank what it needs to know. Five reasons.

- **Saturation.** The benchmarks that separate frontier models are near their ceilings. A two-point difference on a saturated benchmark can be noise from prompt formatting, answer parsing, or a handful of items.
- **Contamination.** Public benchmarks leak into pre-training corpora. A model that has seen the test set is not necessarily better; it is differently measured. Nobody publishes a contamination audit with a release.
- **Harness variance.** The same checkpoint scores differently under different evaluation harnesses, quantization levels, temperature settings and system prompts. A vendor number is one point in that space.
- **Task mismatch.** A bank's workload is extraction from facility agreements, summarisation of audit findings, or classification of transaction narratives. A general benchmark's mixture is not that distribution, and a model that leads the mixture can trail on a narrow, high-value task.
- **Cost and latency are part of quality.** A model that is marginally more accurate but twice as slow or three times as expensive per resolved task is worse for the workload. Benchmarks report accuracy; production reports cost per outcome.

The consequence is not that benchmarks are useless. They are a screening tool. They tell you which ten checkpoints are worth the cost of a real evaluation. They do not tell you which one to deploy.

### 6.3 What an enterprise should measure instead

A selection evaluation should be built from the workload, not from the leaderboard. The following six measurements are the minimum for a regulated deployment.

| Measurement | How to run it | What it catches |
|---|---|---|
| Task accuracy on a held-out internal set | 200 to 500 labelled examples from the real distribution, scored blind | Whether the model can do the job at all |
| Structured-output validity | Parse rate against the production schema over 1,000 generations | Whether the integration will break in production |
| Refusal and over-refusal rate | Adversarial and benign prompts from the bank's policy set | Whether guardrails and usefulness are balanced |
| Latency at the target quantization | p50 and p95 on the actual serving stack and hardware | Whether the user experience is viable |
| Cost per resolved task | Tokens, retries and human review divided by successful outcomes | Whether the economics work at volume |
| Regression stability across versions | The same suite against the previous checkpoint and the next one | Whether an upgrade is safe |

The evaluation harness itself is the durable asset. A bank that can re-run its suite against any checkpoint in a week can switch families when the licence or the jurisdiction changes. A bank that cannot is locked in by its own measurement gap. [ai_llm/llm_evaluation_frameworks_guide.md](ai_llm/llm_evaluation_frameworks_guide.md) covers the harness design; this guide only insists that the harness exist before the shortlist is drawn.

### 6.4 The honest sentence

The honest sentence about capability is this: on the evidence available, the leading open-weight families are close enough at the sizes a bank deploys that the choice will be decided by licence, ladder, tooling, cost and jurisdiction, not by a benchmark. That sentence is less satisfying than a ranking and more useful than one, because it points at the variables a procurement team can actually control.

---

## 7. Multilingual and Long-Context Dimensions

Two capability claims do more work than any benchmark in the Qwen story: that the family handles many languages well, and that it handles long inputs. Both are plausible, both are partly documented, and both are routinely asserted far beyond what has been measured. This section separates the documented from the asserted and gives a test for each.

### 7.1 What is documented

The Qwen Team's 29 April 2025 post claims support for 119 languages and dialects, up from earlier generations, and reports 36 trillion pre-training tokens against Qwen2.5's 18 trillion. The same post gives the context position: 32,768 tokens natively, extended to 131,072 with YaRN scaling. Those are vendor claims with a date and an author. They are the strongest statements available, and they are not independent measurements.

The checkpoint metadata supports the context claim only partly. The Qwen3 `config.json` files checked on 30 November 2026 (0.6B, 4B, 8B, 30B-A3B, 235B-A22B) declare a 40,960-token position window, and the vendor's release table declares 32K for the 0.6B to 4B rungs and 128K from 8B upward, with YaRN scaling to reach 128K in serving. Whether quality holds at 128K is a separate question that configuration does not answer.

Qwen2.5's published position is similar: 32K native, 128K with YaRN. Qwen2's documentation described 32K native with 128K extension. Qwen1.5 shipped a 32K window. The direction across generations is consistent, which is what a buyer wants to see: the family did not discover long context at the flagship and leave the small models behind.

The multilingual claim is harder to pin down because "supported" is undefined. A tokenizer that encodes a language is not a model that performs well in it. The repository's [ai_llm/chinese_tokenization_guide.md](ai_llm/chinese_tokenization_guide.md) covers the tokenizer side, including the fertility differences that make Chinese cheaper per character than English in Qwen's vocabulary. That is a real efficiency advantage for Chinese-language workloads. It is not evidence of quality in the other 117 languages.

### 7.2 What is asserted

Three assertions circulate without support in the public record.

- **"Qwen is the best open model for Asian languages."** No independent, dated, per-language evaluation across the open families was found in this pass. The claim may be true for some languages and false for others.
- **"Qwen handles 128K context without degradation."** The configuration supports 128K. Degradation curves are not published by the vendor and were not measured here.
- **"119 languages means production quality in 119 languages."** A count of languages in the training mixture is not a quality statement, and the vendor does not present it as one. The claim is about coverage, not competence.

The pattern is familiar from section 6. A number that is easy to publish (language count, context length) travels further than the measurement that would make it useful (per-language accuracy, retrieval accuracy at depth).

### 7.3 How to test both

Both dimensions are testable in a week with an internal harness, and neither test requires a benchmark suite.

**Multilingual test.** Build a parallel evaluation set in the languages the institution actually serves, not the languages the vendor lists. For a Singapore bank that means English, Mandarin, Malay and Tamil, plus the languages of its client base. Use 100 to 200 items per language, drawn from real workload types: entity extraction from a name and address, summarisation of a short document, classification of a complaint. Score exact match or rubric accuracy per language, blind to the model. Report the results as a table, not an average, because an average across languages hides exactly the failure a multilingual bank cares about.

**Long-context test.** Take a document set at 8K, 32K, 64K and 128K tokens. Place the answer-bearing passage at the start, the middle and the end. Ask a question that requires the passage and a question that requires a fact outside it, so that a model that ignores the context and answers from memory is visible. Measure accuracy by position and by length. The result is a degradation curve, and the curve is what the deployment decision needs. A model that is perfect at 8K and 60 percent at 128K may still be the right choice if the workload caps at 32K, and the wrong choice if the contract-review pipeline averages 90K.

**Cost test.** Long context is a memory problem before it is a quality problem. The KV cache grows with sequence length, and the serving cost grows with it. Run the same long-context evaluation at the target quantization on the target hardware and record p95 latency and GPU memory. [on_prem_llm_deployment_guide.md](on_prem_llm_deployment_guide.md) section 9 covers the memory arithmetic for dense and mixture architectures; the point here is that a 128K window that does not fit the estate is a marketing number, not a deployment option.

### 7.4 The adoption consequence

Multilingual coverage and long context are adoption arguments because they remove a second vendor. A bank that serves four languages and needs a 64K contract window can use one family for both instead of pairing a multilingual model with a long-context model and reconciling their outputs. That is the same integration saving the variant surface provides in section 5.

The consequence is conditional, and the condition is the test. A family that claims 119 languages and degrades on Tamil is worse for a Singapore bank than a family that claims 30 and holds on the four that matter. The claim opens the door. The internal evaluation decides whether the bank walks through it.

---

## 8. Tooling and Agentic Fit

Weights are inert. A model becomes deployable when a serving stack can load it, a gateway can route to it, a tokenizer is available in the client library, and a quantized build exists for the hardware you have. That integration surface is as much a part of adoption as the licence, and it is the part most often left out of licence-versus-benchmark arguments.

### 8.1 The serving and local surface

The Qwen Team's release post recommends SGLang and vLLM for serving, and llama.cpp, Ollama, LM Studio and MLX for local use. Those recommendations map onto the tools a bank is likely to have already.

| Surface | What the family provides | Evidence | Procurement relevance |
|---|---|---|---|
| vLLM | Day-one support for the Qwen3 checkpoints, OpenAI-compatible server | Vendor recommendation, 29 April 2025 | Fits an existing GPU serving estate without a new runtime |
| SGLang | Day-one support, optimised for the MoE rungs | Vendor recommendation, same date | Matters at 30B and above where throughput dominates |
| llama.cpp | GGUF quantizations for local and CPU inference | Vendor recommendation, same date | Enables laptop and edge pilots without a GPU purchase |
| Ollama | Pull-and-run packaging for the small and mid sizes | Vendor recommendation, same date | Lowers the cost of the first experiment |
| LM Studio | Desktop inference for evaluation | Vendor recommendation, same date | Useful for business-side demos, not production |
| MLX | Apple-silicon inference | Vendor recommendation, same date | Developer workstation only |
| Amazon Bedrock | Four Qwen3 models available | AWS News Blog, 18 September 2025 | Managed option where the bank's cloud policy allows it |
| Microsoft Foundry | qwen3-32b and qwen3-embedding-0.6b catalogue entries | Catalogue listing, fragment-level, not page-verified | Second hyperscaler surface; licences of newer slugs unverified |

Two caveats keep this table honest. First, "day-one support" is a statement about the serving project's release, not a guarantee of performance; a checkpoint that loads is not a checkpoint that is tuned. Second, the catalogue entries are presence facts. A model in Bedrock is a model a hyperscaler will host and bill for. It is not a model that customers have adopted in numbers, and the AWS post is a product announcement, not a usage disclosure.

### 8.2 Tool calling and structured output

Agentic workloads need more than text generation. They need a model that emits a tool call in a parseable format, respects a JSON schema, and can be steered by a system prompt without leaking the instructions into the answer. Qwen3's chat templates document tool-call formatting and a thinking-mode switch, and the serving stacks named above implement the template.

This is a documented feature of the family, not an independently benchmarked capability, and it should be verified in the harness before a production commitment. The verification is cheap: run 1,000 tool-calling turns against the bank's actual tool schemas, count malformed calls, count calls to non-existent tools, and count turns where the model answers in prose instead of calling. A 99 percent parse rate and a 1 percent prose rate are acceptable for an internal assistant and unacceptable for an automated payment instruction.

Structured output follows the same pattern. The serving stack can constrain decoding to a grammar or a JSON schema, which raises the parse rate mechanically. The remaining failures are semantic: valid JSON with the wrong field populated. No grammar fixes that, which is why the evaluation in section 6 measures validity and accuracy separately.

### 8.3 Why the integration surface drives adoption

A model family with broad tooling support is cheaper to try. That is the whole mechanism, and it compounds.

- **The first experiment costs hours, not weeks.** A developer can pull a GGUF build, run it on a laptop, and decide whether the family is worth a GPU allocation. A gated checkpoint with no quantized build costs a request, an approval and a download before the first token.
- **The serving stack is a shared capability.** A bank that already runs vLLM can add a checkpoint without a platform project. A family that requires a bespoke runtime triggers an architecture review.
- **The tokenizer and template are reusable.** One family across generation, code, embeddings and vision means one client library, one prompt convention and one set of guardrails.
- **The community surface is a documentation surface.** Forum answers, GitHub issues, quantized builds and evaluation write-ups accumulate around families that are easy to run. That surface is a form of support that no vendor SLA provides.

The mechanism also explains the limit. Tooling support is not unique to Qwen. Llama has a deep local-inference ecosystem, Mistral is well supported in vLLM and llama.cpp, and Gemma is supported by the same local runtimes. The tooling argument does not separate the families at the top. It separates the families that are easy to try from the families that are not, and Qwen is firmly in the first group.

### 8.4 The agentic fit question

Agentic fit is not a model property. It is a property of the model plus the harness plus the tools plus the guardrails. A model that calls tools well in a demo can fail in production when the tool schema is large, the context is long, and the instruction hierarchy is contested. [ai_llm/ai_agent_drift_guide.md](ai_llm/ai_agent_drift_guide.md) section 7 covers the mitigation patterns for drift in deployed agents, and the model choice shows up there as one variable among several.

What can be said about Qwen specifically is narrow. The family ships checkpoints at the sizes agent workloads use, the serving stacks implement the templates, and the Apache-2.0 licence removes the legal friction from running an agent that calls internal systems. Whether the agent behaves is a question for the harness, not for the licence.

---

## 9. The Counterweight: Jurisdiction, Procurement and the Rooms Qwen Is Not In

Everything in sections 3 through 8 describes a permission that is unusually clean and a ladder that is unusually complete. If the guide stopped there it would be an advertisement. This section is the counterweight, and it is not a footnote. For a Western regulated enterprise, the licence is the smaller problem. Jurisdiction is the larger one, and it is the one that decides whether the permission is usable at all.

### 9.1 Two different kinds of risk

Licence risk and jurisdiction risk are not the same kind of thing, and conflating them is why so many adoption arguments go wrong.

**Licence risk is bounded and curable.** A licence is a text. It can be read, mapped to policy, negotiated around at the margin, or rejected. If the text says Apache-2.0, the legal analysis is short and the residual risk is small. If the text says non-commercial, the answer is no, and the analysis is also short. The cost of getting it wrong is a compliance finding that can be fixed by changing the checkpoint.

**Jurisdiction risk is unbounded and not curable by licence.** It asks who the publisher is, where it is incorporated, what legal obligations reach it, who can compel it to disclose or act, whether a support contract exists with an entity the bank can enforce against, and whether the bank's own regulator permits the component at all. Apache-2.0 answers none of those questions. It grants copyright and patent rights. It does not grant institutional admissibility.

A bank can clear a licence in an afternoon and spend six months on an origin assessment. That asymmetry is the section's thesis, and it is the reason a guide about Qwen's spread has to spend as many words on the rooms it is excluded from as on the rooms it wins.

### 9.2 Data sovereignty is not solved by self-hosting alone

The first reflex is that self-hosting solves sovereignty. It solves part of it, and it is worth being precise about which part.

- **Solved by self-hosting:** prompts, contexts and responses never leave the bank's perimeter. There is no cross-border transfer of client data to a model API. The sub-processor chain for inference collapses to systems the bank controls. That is a genuine and large advantage, and it is the reason open weights are attractive to a bank in the first place.
- **Not solved by self-hosting:** the weights came from somewhere. The fine-tuning corpus is bank data, and its residency is a separate question from the weights' origin. The update channel is a supply-chain path from a foreign publisher into the bank's estate. The tooling used to load and serve the model is itself software from a community the bank does not contract with.
- **Not solved at all:** the provenance of the training data. The bank cannot audit what went into the model, cannot verify that client data was not in the corpus, and cannot rebuild the checkpoint. Open weights are not open training.

So the sovereignty question has two halves. The data half is answered by architecture. The provenance half is answered by due diligence, or it is not answered. [huggingface_vs_csghub_guide.md](huggingface_vs_csghub_guide.md) section 8.1 sets out the three-layer residency test (where data sits, who touches it, what exits the perimeter); the model weights sit in the second and third layers, not the first.

### 9.3 Model-origin risk assessment

A model-origin assessment is the process a bank's model-risk or third-party-risk function runs before a component enters the estate. It typically asks five questions, and the answers are independent of the licence.

| Question | Why it is asked | What an Apache-2.0 text does not answer |
|---|---|---|
| Who is the publisher and where is it incorporated? | Determines which legal regime can reach the publisher | Nothing; the licence is silent on jurisdiction |
| Can the publisher be compelled to disclose or act? | Determines whether the bank's data or roadmap is exposed | Nothing |
| Is there an enforceable support contract? | Determines remedies when the model fails | Nothing; Apache-2.0 is offered as-is, with no warranty |
| Can training-data provenance be evidenced? | Determines IP and privacy exposure | Nothing |
| Does the bank's regulator permit the component? | Determines admissibility | Nothing |

The fifth question is the disqualifying one. A regulator that restricts a category of AI component does not care that the checkpoint is Apache-2.0. The restriction attaches to origin, to the service, or to the vendor, and a licence cannot waive it. Procurement restrictions in the public sector and in some regulated sectors work the same way: they are written against vendors and jurisdictions, not against licence texts.

### 9.4 The China regime, by reference

The specific regulatory environment that surrounds a Chinese-origin model is covered in [huggingface_vs_csghub_guide.md](huggingface_vs_csghub_guide.md) section 8.2 and is not re-derived here. Three points from that section are enough for this argument.

1. China's generative-AI regime imposes filing, labelling, content-management and risk-assessment obligations on providers of generative-AI services to the public, with a surrounding stack of cybersecurity, data-security and personal-information law.
2. The regime governs service providers rather than mere internal hosting, so a bank running weights internally faces a lighter surface than a provider offering a public service. That distinction is a legal interpretation, not a safe harbour, and it needs local counsel.
3. For a bank with entities in both jurisdictions, the practical answer is a dual-regime architecture rather than a single global choice.

What that means for Qwen adoption is specific. A Western bank evaluating Qwen is not evaluating whether the model is good. It is evaluating whether a component whose publisher sits inside one legal regime can be admitted to an estate governed by another. The licence says yes to commercial use. The jurisdiction question is whether the institution's own rules say yes to the publisher.

### 9.5 The exclusion argument, stated plainly

Qwen's spread is largely a story about Chinese firms, Chinese clouds, and cost-led or non-regulated developers elsewhere. That is not a criticism of the model. It is a description of the market segments where the jurisdiction question is either absent or answered.

- **Chinese enterprises** are inside the publisher's jurisdiction. The origin question does not arise in the same form, and the domestic cloud and model community are natural distribution channels.
- **Chinese cloud providers** host the family as a first-party or near-first-party offering, which removes the procurement friction a Western bank would face.
- **Cost-led Western developers and startups** can accept origin risk because they have no regulator asking, no client-data mandate, and no model-risk committee. For them the licence is the whole decision, and Qwen's licence is excellent.
- **Non-regulated Western enterprises** in media, retail, software and research can make the same trade, often without documenting it.

The rooms Qwen is excluded from are the ones a bank lives in: client-data workloads under a regulator with third-party-risk expectations, public-sector procurement with origin restrictions, defense and critical infrastructure, and any estate where the model-risk function requires an enforceable support relationship with the publisher. A guide that explains the spread without naming these rooms is describing a market it has silently narrowed to the segments where the answer is yes.

### 9.6 The counter-counter: no family is jurisdiction-free

Balance requires the other direction too. Llama is US-origin, governed by California law, with a licence that Meta may enforce and a use policy Meta drafts. Gemma is US-origin with California governing law and a remote-restriction clause. Mistral is French, inside the EU regime, which is friendlier to a European bank but not identical to Singapore or US expectations. A bank that rejects Qwen on jurisdiction grounds has not found a jurisdiction-free alternative; it has chosen which jurisdiction's reach it prefers.

That is the honest form of the argument. Jurisdiction is a spectrum of acceptable exposure, not a binary of clean and dirty. The question for a procurement committee is not "is this model foreign" but "can we document, to our regulator's satisfaction, why this publisher's jurisdiction is acceptable for this workload". For many Western banks the answer for a Chinese-origin model is no for client data and yes for a sandbox. For a Chinese bank the answer inverts. The guide takes no side on which answer is right; it insists that the question be asked before the benchmark is opened.

### 9.7 What would change the verdict

The jurisdiction verdict is not permanent, and it is worth naming what would move it, because procurement teams are often told a risk is permanent when it is not.

- A Western-incorporated subsidiary publisher with an enforceable support contract and local data-processing terms.
- A provenance attestation that a bank's due-diligence function can accept, covering training-data sourcing and evaluation methodology.
- A regulator's explicit guidance that a class of open-weight components is admissible with defined controls.
- A hyperscaler-hosted offering where the hyperscaler carries the origin risk contractually rather than merely hosting the weights.

Until one of those exists, a Western regulated bank can use Qwen where the workload is internal, non-client, and explicitly scoped, and should expect to explain why in writing. That is the cost of the permission, and it is the cost the worked example in section 13 pays.

---

## 10. Cost and Efficiency Structure

The economics of a right-sized checkpoint are the third leg of the adoption argument, after permission and ladder. This section does not re-derive mixture-of-experts arithmetic; [on_prem_llm_deployment_guide.md](on_prem_llm_deployment_guide.md) section 9 owns the architecture comparison and sections 4 and 5 own the memory arithmetic. What this section adds is the adoption consequence: how the shape of a ladder changes what a bank can afford to run.

### 10.1 Active parameters are a cost lever, not a memory saving

The Qwen3 mixture rungs publish both numbers, and the gap between them is the point.

| Checkpoint | Total parameters | Active per token | Active share | What it means for cost |
|---|---|---|---|---|
| Qwen3-30B-A3B | 30B | 3B | 10.0 percent | Compute per token is in the 3B class; memory is in the 30B class |
| Qwen3-235B-A22B | 235B | 22B | 9.4 percent | Compute per token is in the 22B class; memory is in the 235B class |
| Qwen3-Coder-480B-A35B | 480B | 35B | 7.3 percent | Compute per token is in the 35B class; memory is in the 480B class |

The cost lever is real: a 235B mixture does roughly the arithmetic of a 22B dense model per token, which is why it can serve throughput that a 235B dense model could not. The memory is not saved. Every expert must be resident to route to it, so the estate must hold the full 235B in weights even though only 22B fire per token. A team that reads "22B active" as "fits where a 22B dense fits" will size the GPU estate wrong, and the error appears at deployment, not in the business case.

### 10.2 Why the small rungs carry the economics

Most bank workloads are not frontier workloads. Classification, routing, redaction, extraction from a known form, and short summarisation are tasks where a 4B to 8B checkpoint is often adequate, and where the cost difference between an 8B and a 235B is the difference between a viable service and an expensive experiment.

Qwen's ladder puts checkpoints at 0.6B, 1.7B, 4B and 8B under the same licence as the flagship. That matters for three reasons.

1. **The pilot can run on hardware the bank already has.** A 4B at 4-bit quantization fits a single consumer GPU or a CPU with enough RAM. The first experiment does not need a procurement cycle.
2. **The routing tier can be cheap.** A 0.6B model can classify and route requests before they reach an expensive model, which is the standard cost-control pattern for an internal assistant.
3. **The escalation path is one vendor.** When the 8B is not enough, the 32B is the same family, same tokenizer, same template, and the evaluation harness transfers.

The 0.6B checkpoint's 12,911,604 downloads in the 30-day window are best read as evidence of this pattern. A tiny model that leads every other checkpoint in downloads is not winning on quality. It is winning because it is the cheapest useful thing to pull, and a large population of developers is using it for routing, drafting, tests and embeddings.

### 10.3 Cost per resolved task, not cost per token

Token pricing is a vendor metric. The bank's metric is cost per resolved task, and it includes retries, human review and the cost of failure.

- A cheaper model that fails one extraction in five costs more than an expensive model that fails one in twenty, once human review is priced.
- A model that needs three attempts to produce valid JSON costs three times the tokens for the same output.
- A model that is 30 percent slower can double the GPU count needed for a latency target, which changes the capital cost, not the token cost.
- A model that requires a new serving stack adds a platform project to the total cost of ownership.

The right-sized checkpoint is the one that minimises this total, and the total is workload-specific. That is why section 6 refuses to rank and section 11 puts the workload question before the model question.

### 10.4 The efficiency claim, reported as a claim

The Qwen Team's 29 April 2025 post positions the 4B model as rivalling the previous generation's 72B. If that claim holds for a bank's workload, it is a large efficiency gain: a model that fits one GPU replacing a model that needed a multi-GPU node. The claim is a vendor claim, made on a vendor blog with a vendor comparison set, and it should be tested on the bank's own evaluation set before it enters a business case.

The general form of the claim is credible, because pre-training tokens doubled between generations and small models have improved across the industry. The specific form, "4B rivals 72B", is the kind of statement that is true on some benchmarks and false on others. Treat it as a hypothesis with a date, and test it. If it holds, the cost case for a right-sized ladder is strong. If it holds only on the benchmarks the vendor chose, the bank still has a 32B rung to fall back on, which is the ladder argument again.

---

## 11. A Model-Selection Decision Frame

The frame below is ordered, and the order is the point. The first question is disqualifying: if the answer is no, the remaining questions do not get asked, no matter how good the model is on an evaluation. A committee that starts with benchmarks will spend three months on a shortlist that procurement will later reject. A committee that starts with admissibility will spend a week and get a decision it can defend.

### 11.1 The ordered checklist

**Question 1 (disqualifying). Is the publisher admissible for this workload?**

- Pass condition: the institution's model-risk, third-party-risk and legal functions can document why the publisher's jurisdiction, ownership and support chain are acceptable for the data classification of the workload.
- Evidence required: an origin assessment, a data-classification map, and a written opinion from legal or compliance.
- If no: stop. The licence does not cure it, the benchmark does not cure it, and a hyperscaler catalogue entry does not cure it.

**Question 2. Does the exact checkpoint carry a licence the institution can accept?**

- Pass condition: the licence text has been read at the checkpoint level, not the family level, and it grants commercial use without a ceiling, a pass-through obligation or a research-only bar that the institution cannot meet.
- Evidence required: the licence file from the checkpoint repository, dated, with the clause quoted in the approval memo.
- If no: move to another checkpoint in the same family before moving to another family. The licence is per repository.

**Question 3. Does the family cover the sizes the estate needs?**

- Pass condition: there is a checkpoint within one rung of every size the workload plan requires, under a licence that passes question 2.
- Evidence required: the ladder table from section 4, annotated with the licence per rung and the hardware per rung.
- If no: the family can still serve a single workload, but it cannot become the standard, and the total cost of ownership must include a second vendor.

**Question 4. Is the derivative and tooling surface adequate?**

- Pass condition: the serving stack the bank already runs supports the checkpoint, a quantized build exists for the target hardware, and the community or vendor documentation covers the failure modes the team is likely to hit.
- Evidence required: a one-day spike that loads, serves and quantizes the checkpoint on bank hardware, with the commands recorded.
- If no: the adoption cost includes a platform project, and that cost belongs in the business case.

**Question 5. Does the model pass the internal evaluation on the actual workload?**

- Pass condition: the six measurements in section 6 meet the workload's thresholds, including structured-output validity, refusal behaviour, latency and cost per resolved task.
- Evidence required: a held-out internal evaluation set, blind scoring, and a written comparison against the incumbent.
- If no: this is the only question where a benchmark can help, as a screening tool for the next candidate, not as a substitute for the test.

**Question 6. Does the cost work at the target volume?**

- Pass condition: cost per resolved task at production volume, including retries, human review, GPU capital and platform overhead, is inside the business case.
- Evidence required: a load test at the target quantization, and a capacity model that uses active parameters for compute and total parameters for memory.
- If no: re-size within the ladder before re-selecting the family. The 8B may be adequate where the 32B was assumed.

**Question 7. Is there a maintenance and exit path?**

- Pass condition: the family has a release cadence, a published deprecation practice, and a licence that permits the bank to fork or to move to another vendor without renegotiation.
- Evidence required: a version-pinning policy, a regression suite that runs against new checkpoints, and an exit plan that names the alternative.
- If no: the bank is accepting vendor lock-in, and the acceptance should be explicit rather than accidental.

**Question 8. Has the decision been written down with its assumptions?**

- Pass condition: a one-page decision record naming the workload, the checkpoint, the licence clause, the jurisdiction opinion, the evaluation results, the cost model and the review date.
- Evidence required: the record, signed by the accountable owner.
- If no: the decision will be re-litigated at the next audit, and the reasoning will be reconstructed from memory.

### 11.2 How the questions interact

The questions are ordered by cost of reversal, not by importance. A failed jurisdiction assessment is expensive to reverse because it invalidates the whole shortlist. A failed evaluation is cheap to reverse because the harness can be re-run against the next candidate. A failed cost model is cheap to reverse because the ladder offers a smaller rung.

The order also protects the committee from its own enthusiasm. A model that passes question 5 brilliantly and fails question 1 is not a candidate. A model that passes question 1 and fails question 2 is a legal problem, not a technical one. Naming the failure mode at the question where it occurs keeps the decision honest.

### 11.3 The one-page record

The record is the deliverable, not the model choice. It should fit on one page and contain: the workload and its data classification; the shortlisted checkpoints; the licence clause per checkpoint with its date; the jurisdiction opinion reference; the evaluation results table; the cost model; the rejected alternatives and why; the review date. A bank that keeps this record for every model decision accumulates an audit trail that makes the next decision cheaper and the next regulator conversation shorter.

---

## 12. Failure Modes and Anti-Patterns

The failure modes below are drawn from the mechanics in this guide, not from hypotheticals. Each has a symptom, a mechanism, a cost and a correction. They are ordered from the most common to the most expensive.

### 12.1 Choosing on leaderboard position

**Symptom:** the shortlist is the top five of a public leaderboard, and the evaluation is a comparison of published scores.

**Mechanism:** leaderboards are dated, methodology-dependent and contaminated in ways their authors cannot fully control. A model tuned for the leaderboard's task mixture can lead it and trail on the bank's distribution. The committee mistakes a screening tool for a decision.

**Cost:** a deployment that passes the benchmark and fails the workload, discovered after the integration work is done.

**Correction:** use the leaderboard to build a shortlist of ten, then run the internal evaluation in section 6. The evaluation set is the asset.

### 12.2 Assuming one licence applies to a whole family

**Symptom:** the approval memo says "Qwen 2.5 is Apache-2.0" or "Gemma is Apache-2.0 now", and the deployment uses a different checkpoint from the one that was read.

**Mechanism:** licences are per repository. Qwen2.5-3B was non-commercial under the Qwen Research License while six of its siblings were Apache-2.0. Gemma 4 moved to Apache-2.0 while Gemma 2 and 3 remained under the Gemma Terms. The family name is a marketing unit, not a legal one.

**Cost:** a commercial service built on a non-commercial checkpoint, which is a licence violation that must be unwound after launch.

**Correction:** quote the licence file for the exact checkpoint in the approval memo, with its retrieval date. Re-check it when the checkpoint version changes.

### 12.3 Adopting a family without checking the derivative and tooling surface

**Symptom:** the model is cleared legally and evaluates well, then the platform team discovers that the serving stack does not support the architecture, no quantized build exists for the target GPU, and the tokenizer is missing from the client library.

**Mechanism:** the evaluation runs in a notebook on infrastructure the platform team does not own. The production stack is a different environment with different constraints.

**Cost:** a platform project that was not in the business case, and a launch delay measured in quarters.

**Correction:** run the one-day spike in question 4 on bank hardware, with the production serving stack, before the evaluation is scheduled.

### 12.4 Ignoring jurisdiction until procurement

**Symptom:** legal review happens at the end, after the technical evaluation and the business case. The origin assessment returns a no, and the work is discarded.

**Mechanism:** the team treats jurisdiction as a contracting detail rather than an admissibility gate. The licence review passes, which creates a false sense that the legal work is done.

**Cost:** the entire evaluation budget, plus the credibility of the team that sponsored the work.

**Correction:** put the jurisdiction question first, as question 1 in section 11. If the answer is no for the target data class, scope the pilot to a data class where the answer is yes, or stop.

### 12.5 Treating download counts as adoption

**Symptom:** the business case cites download numbers as evidence of market adoption, and the risk section treats popularity as a proxy for support.

**Mechanism:** downloads are a rolling 30-day artefact count. They include automation, mirrors, CI jobs and repeat pulls by the same team. They are biased in favour of ungated families, because Llama and Gemma require authentication and Qwen does not. They measure activity, not organisations.

**Cost:** a vendor-risk assessment that mistakes community activity for an enforceable support relationship, and a business case that overstates the durability of the ecosystem.

**Correction:** use downloads as evidence of activity and ecosystem health, never as a count of companies. Pair the number with the gating bias every time it is cited.

### 12.6 Assuming a fine-tune inherits the base licence without checking

**Symptom:** the team fine-tunes a checkpoint, publishes or deploys the derivative, and assumes the derivative carries the base's permissive terms.

**Mechanism:** a derivative of an Apache-2.0 base can be released on Apache-2.0 terms, but a derivative of a community-licence base inherits the acceptable-use addendum, and a derivative of a research-licence base inherits the non-commercial bar. The base licence travels with the weights unless the derivative is trained from scratch, which it is not.

**Cost:** a licence violation in a product the bank distributes to clients, which is worse than an internal violation because it is public.

**Correction:** record the base licence in the model registry entry for every fine-tune, and have the release review check it. The registry field is cheap; the audit finding is not.

### 12.7 Assuming a popular family stays maintained

**Symptom:** the architecture depends on a checkpoint whose publisher has moved on to a new generation, and the old checkpoint stops receiving fixes, quantizations and security patches.

**Mechanism:** open-weight publishers are not obligated to maintain old checkpoints. A family's release cadence is a signal of investment, and a slowdown is a signal of the opposite. Apache-2.0 gives the bank the right to fork, not the resources to maintain a fork.

**Cost:** a frozen dependency that becomes a security and compliance liability as the serving stack moves on.

**Correction:** pin versions, keep the regression suite runnable, and name the exit candidate in the decision record. Review the publisher's cadence at each annual model review.

### 12.8 The meta-pattern

Every failure above is a version of the same mistake: treating a public signal as a private fact. A leaderboard is a public signal about a benchmark, not a fact about the workload. A download count is a public signal about artefacts, not a fact about companies. A family name is a public signal about marketing, not a fact about the licence. The discipline this guide argues for is to trace each signal back to the artefact that produced it, and to state what that artefact can and cannot carry.

---

## 13. Cymbal Bank: A Worked Example

> **Fictional and illustrative.** Cymbal Bank is not a real institution. The programme, the numbers and the committee are constructed to show the decision frame in section 11 operating end to end. Nothing here is a disclosure about any real bank, and no real company's reasoning is attributed to it.

### 13.1 The programme

Cymbal Bank's operations division proposed a document-intelligence service for facility agreements. The service would extract 42 fields from syndicated loan documentation: borrower, facility type, committed amount, currency, tenor, margin, covenant list, governing law. The corpus is client-confidential. The service would run inside the bank's perimeter, on the Singapore GPU estate, and would be reviewed by the model-risk committee before any client document was processed.

Three checkpoints were shortlisted, all open-weight and self-hostable:

| Candidate | Size | Licence at the checkpoint | Why it was shortlisted |
|---|---|---|---|
| Qwen3-32B | 32B dense | Apache-2.0 | Strong extraction results in the lab, broad serving support, one licence across the ladder |
| Llama-3.3-70B-Instruct | 70B dense | Llama 3.3 Community License, 700M threshold | Incumbent family in the bank's AI estate, known tooling |
| Mistral-Small-3.1-24B-Instruct | 24B dense | Apache-2.0 | Fits the existing node, cheapest per token, EU publisher |

### 13.2 The licence review, which was easy

The licence review took four working days and produced no findings that blocked any candidate.

- Qwen3-32B was Apache-2.0. The bank's legal team read the text, confirmed no ceiling, no use addendum and no pass-through obligation, and cleared it for commercial use.
- Llama-3.3-70B carried the community licence. The 700 million monthly-active-user threshold was noted and assessed as not binding for the bank's user population. The acceptable-use provisions were mapped to the bank's own policy and cleared.
- Mistral-Small-3.1-24B was Apache-2.0 and cleared on the same basis as Qwen3.

The committee recorded a sentence that later became important: "All three candidates are licensable. The licence does not decide this selection." That sentence is the whole point of the example. The folklore says the licence is the hard part. In this decision it was the easy part, and the difficulty was elsewhere.

### 13.3 The jurisdiction review, which was not

The service processes client-confidential facility agreements. That data classification triggered the bank's third-party and model-origin assessment. The assessment asked the five questions in section 9.3, and the answers split the shortlist.

| Question | Qwen3-32B | Llama-3.3-70B | Mistral-Small-3.1-24B |
|---|---|---|---|
| Publisher jurisdiction acceptable for client data? | No, on the bank's current policy | Yes, with conditions | Yes, with conditions |
| Enforceable support contract available? | No local entity | Yes, via the incumbent agreement | Yes, via the EU vendor |
| Training-data provenance evidenced? | No | Partial, vendor attestation | Partial, vendor attestation |
| Regulator comfortable with the component class? | Not for client data | Yes | Yes |
| Origin risk documented and accepted? | Sandbox only | Yes | Yes |

The bank's policy did not ban Chinese-origin models. It required an origin assessment for any component from a jurisdiction outside its approved list, and the assessment for client-data workloads returned a no on the support-contract and provenance questions. The licence was clean; the institution's rules were not satisfied. The committee could have appealed, and it chose not to, because the appeal would have taken longer than the pilot and would have set a precedent for every future client-data workload.

### 13.4 The decision

Cymbal Bank selected Llama-3.3-70B for the facility-agreement service and kept Qwen3-32B for a separate, internal code-assistant workload where the data classification is internal source code and the origin assessment returned a conditional yes.

The selection was not a verdict on capability. The evaluation had put the three candidates within a few points of each other on field-level extraction accuracy, and the committee explicitly declined to rank them on that difference. The deciding variables were admissibility and support, in that order. The 70B was more expensive per token than the 24B and slower than the 32B, and it won because it was the candidate the institution could admit and contract with.

### 13.5 What it cost

The jurisdiction-first decision had real costs, and the committee recorded them.

- **Two families in the estate.** The code assistant runs Qwen3-32B and the document service runs Llama-3.3-70B. Two tokenizers, two prompt conventions, two sets of guardrail tests, two upgrade calendars.
- **Two evaluation harnesses, partially.** The field-extraction suite is workload-specific and was rebuilt for the 70B. The harness architecture is shared, but the test data and the scoring rubrics are not.
- **A slower pilot.** The Qwen3 lab results were available two weeks earlier than the 70B results, because the 32B fit the available node and the 70B needed a larger allocation. The programme shipped four weeks later than the optimistic plan.
- **A lost cost advantage.** The 24B was the cheapest candidate per token and would have left headroom on the node. The 70B consumes that headroom, and the capacity model shows the estate reaching its limit one quarter earlier.
- **A re-review obligation.** The Qwen sandbox is reviewed every six months, and any request to move it to client data reopens the origin assessment from scratch.

The committee judged the costs acceptable, because the alternative was a service that could not be approved for the data it was built to process. That is the trade the guide has been describing: the permission is necessary, the ladder is useful, and the jurisdiction question is the one that decides.

### 13.6 The amended thesis

The example forces a restatement of the thesis, and the restatement is the honest version.

> Companies do not adopt a model family; they adopt a permission and a size ladder, inside a jurisdiction they are allowed to operate in. Qwen3 wins the middle of the open-weight market because its permission has no ceiling and its ladder has no gap. It loses the regulated middle because the permission is granted by a publisher whose jurisdiction the regulated buyer cannot always admit. The first advantage is real and explains the spread. The second is real and explains the exclusion.

That is a narrower claim than "so many companies choose Qwen" and a more useful one. It predicts where the family will be adopted (Chinese enterprises, Chinese clouds, cost-led and non-regulated developers), where it will not (client-data workloads in Western regulated institutions), and what would change the boundary (a Western support entity, a provenance attestation, or a regulator's guidance). A thesis that predicts the boundary is worth more than a headcount that cannot be measured.

---

## 14. The Claims Audit

Every consequential claim in this guide, with its kind, its status and its source. Marks: ✅ verified at source this pass, ⚠ plausible or unverified this pass, ❌ contradicted by the evidence. All retrievals were made on 30 November 2026 unless the source date is the claim date.

| Claim | Kind | Status | Source |
|---|---|---|---|
| Qwen1.5 flagships carried a 100 million monthly-active-user ceiling | Licence text | ✅ | Tongyi Qianwen License Agreement, Release Date 3 August 2023 |
| Qwen2-72B carried the same 100 million ceiling | Licence text | ✅ | Tongyi Qianwen License Agreement, read 30 November 2026 |
| Qwen2-7B was Apache-2.0 | Licence text | ✅ | Hugging Face licence metadata and text, 30 November 2026 |
| Qwen2.5-3B-Instruct was non-commercial | Licence text | ✅ | Qwen Research License Agreement, Release Date 19 September 2024 |
| Qwen2.5-72B carried the 100 million ceiling | Licence text | ✅ | Qwen License Agreement, Release Date 19 September 2024 |
| The Qwen2.5 Apache-2.0 checkpoints included 0.5B, 1.5B, 7B, 14B, 32B and Coder-32B | Licence text | ✅ | Hugging Face licence metadata, 30 November 2026 |
| Qwen3 is Apache-2.0 at every rung including 235B-A22B and Coder-480B-A35B | Licence text | ✅ | Hugging Face metadata plus Qwen3-8B licence text, 30 November 2026 |
| "Qwen is Apache-2.0" as a family-wide statement | Inference | ❌ | Contradicted by Qwen1.5, Qwen2 and Qwen2.5-3B licence texts read 30 November 2026 |
| "Qwen has no user ceiling while Llama does" | Inference | ❌ | Contradicted by licence texts read 30 November 2026: Qwen carried 100M, Llama carries 700M |
| Llama 3.1 requires a request above 700 million monthly active users | Licence text | ✅ | Llama 3.1 Community License Agreement, Version Release Date 23 July 2024 |
| Gemma Terms impose no user threshold but require pass-through and permit remote restriction | Licence text | ✅ | Gemma Terms of Use, last modified 1 April 2026 |
| Gemma 4 moved to Apache-2.0 | Licence text | ✅ | Gemma terms page dated 1 April 2026, linking to gemma.ai/resources/apache-2/ |
| Mistral-Large-Instruct-2411 is research-only under MRL 0.1 | Licence text | ✅ | Mistral AI Research License 0.1, read 30 November 2026 |
| Mistral small and mid checkpoints are Apache-2.0 | Licence text | ✅ | Hugging Face licence metadata, 30 November 2026 |
| Qwen3-0.6B had 12,911,604 downloads in the rolling 30-day window | Public count | ✅ | Hugging Face API, 30 November 2026 |
| Qwen2.5-7B-Instruct had 6,094,765 downloads in the same window | Public count | ✅ | Hugging Face API, 30 November 2026 |
| Qwen3-8B had 5,407,244 downloads in the same window | Public count | ✅ | Hugging Face API, 30 November 2026 |
| Llama-3.1-8B-Instruct had 3,763,153 downloads and is gated | Public count | ✅ | Hugging Face API, 30 November 2026 |
| Qwen2.5-3B-Instruct had 1,867,976 downloads despite its research licence | Public count | ✅ | Hugging Face API, 30 November 2026 |
| Qwen3-235B-A22B had 217,233 downloads in the same window | Public count | ✅ | Hugging Face API, 30 November 2026 |
| Qwen2.5-7B has 2,014 public derivatives | Public count | ✅ | Hugging Face API base_model filter, 30 November 2026 |
| Qwen3-8B has 4,000 or more derivatives, page cap reached | Public count | ✅ | Hugging Face API, 30 November 2026 (floor, not total) |
| Llama-3.1-8B has 3,231 public derivatives | Public count | ✅ | Hugging Face API, 30 November 2026 |
| Qwen3-30B-A3B has 318 and Qwen3-235B-A22B has 108 derivatives | Public count | ✅ | Hugging Face API, 30 November 2026 |
| Llama-3.1-405B has 33 public derivatives | Public count | ✅ | Hugging Face API, 30 November 2026 |
| At 7-8B the leading families are the same order of magnitude | Inference | ✅ | Arithmetic on derivative counts retrieved 30 November 2026 |
| The derivative economy concentrates at 7-8B and collapses above 30B | Inference | ✅ | Derivative counts retrieved 30 November 2026 |
| "So many companies choose Qwen" | Inference | ⚠ | No company-count dataset, survey or vendor disclosure found in searches on 30 November 2026 |
| Qwen3 flagship "achieves competitive results" against DeepSeek-R1, o1, o3-mini, Grok-3, Gemini-2.5-Pro | Benchmark | ⚠ | Qwen Team blog, 29 April 2025, vendor-chosen comparison set |
| Qwen3-4B "can rival the performance of Qwen2.5-72B-Instruct" | Benchmark | ⚠ | Qwen Team blog, 29 April 2025, untested on bank workloads |
| Qwen3 supports 119 languages and dialects | Vendor claim | ⚠ | Qwen Team blog, 29 April 2025 |
| Qwen3 used 36 trillion pre-training tokens against 18 trillion for Qwen2.5 | Vendor claim | ⚠ | Qwen Team blog, 29 April 2025 |
| Qwen3 runs to 32K natively and 128K with YaRN | Vendor claim | ⚠ | Qwen Team blog, 29 April 2025 and checkpoint configuration |
| Qwen models are available in Amazon Bedrock | Vendor claim | ✅ | AWS News Blog, 18 September 2025, four Qwen3 models |
| Microsoft Foundry lists qwen3-32b and qwen3-embedding-0.6b | Vendor claim | ⚠ | Catalogue fragments, 30 November 2026, not page-verified |
| Qwen3 closes the licence gaps of earlier generations | Inference | ✅ | Metadata across all Qwen3 checkpoints, 30 November 2026 |
| Download counts are biased against gated families | Inference | ✅ | Gating flags checked 30 November 2026: Llama and Gemma gated, Qwen not |
| No public dataset of companies that adopted Qwen exists | Inference | ⚠ | Absence of evidence after search on 30 November 2026; cannot be proven |
| Qwen3 covers the five ladder rungs a bank typically needs under one licence | Inference | ✅ | Published checkpoint sizes, section 4 table, 30 November 2026 |

Reading the table: the verified rows are texts and counts that can be re-fetched. The plausible rows are claims made by vendors or inferences from absence. The contradicted rows are the two folklore sentences this guide was written to correct. A reader who wants to challenge the guide should start with the inference rows, because those are where judgement enters, and with the vendor-claim rows, because those are where the publisher's interest enters.

---

## 15. What Could Not Be Verified

An honest guide ends its evidence with what it could not establish. Each entry below names the gap, why it matters, and what would close it.

1. **No verifiable company-count data exists.** There is no public dataset of companies that adopted Qwen, no registry of enterprise deployments, and no vendor disclosure of per-family customer counts. The premise in the title question cannot be confirmed or refuted as stated. What would close it: an independent survey with a published sampling frame, or a vendor disclosure segmented by model family and broken out from total cloud revenue.

2. **Download counts cannot be normalised for gating.** Llama and Gemma require authenticated access on Hugging Face; Qwen does not. The measured 30-day figures therefore compare an open door with a turnstile. No public method exists to convert downloads into unique organisations, and the same team pulling the same checkpoint into many containers is indistinguishable from many teams pulling it once. What would close it: per-account download telemetry, which Hugging Face does not publish per repository.

3. **The licences of Qwen generations after Qwen3 were not verified this pass.** Search fragments surfaced Azure and Microsoft Foundry slugs such as qwen3.5-9b and qwen3.6-27b. Their licence texts were not fetched, their parameter counts were not confirmed, and this guide makes no claim about them. The Qwen3 findings in section 3 should not be extended forward by assumption. What would close it: a source fetch of each newer checkpoint's licence file, dated.

4. **No third-party independent adoption survey was found.** Searches for an independent survey of open-weight model adoption by enterprises returned nothing usable in this pass. Vendor-sponsored surveys exist but carry the sponsor's framing and rarely segment by family. What would close it: a survey with a disclosed sample, a disclosed questionnaire and a disclosed sponsor, repeated annually.

5. **Alibaba does not publish per-family enterprise customer counts.** The company reports cloud revenue and model releases. It does not break out how many enterprises run Qwen, at what size, or under which licence. What would close it: an investor disclosure or a credible third-party estimate with a stated method.

6. **Context lengths for non-Qwen families were not re-verified.** The table in section 4 records declared context windows for Llama, Gemma and Mistral from general documentation rather than from model cards fetched this pass. The Qwen figures come from the vendor post and checkpoint configuration. What would close it: a per-checkpoint fetch of `config.json` and model-card context statements, dated.

7. **The Microsoft Foundry catalogue entries are fragment-level.** The slugs qwen3-32b and qwen3-embedding-0.6b appeared in search results, and newer variants appeared in snippets, but the catalogue pages were not retrieved and the licences of the newer entries were not read. The claim in section 8 is presence, not terms. What would close it: a page-level fetch of each catalogue entry with its licence link.

8. **Training-data provenance is unverified for every family in this guide.** No publisher in scope discloses a complete data provenance record that an external auditor could check. The provenance question in section 9.3 is therefore answered "not evidenced" for all candidates, which is why it does not differentiate them in the worked example. What would close it: a publisher-issued provenance attestation with a named auditor, or a regulator-approved disclosure standard.

9. **The benchmark claims were not independently reproduced.** The Qwen Team's comparison claims were recorded with their date and author and left as claims. No independent re-run was performed, and the guide deliberately draws no ranking conclusion from them. What would close it: a third-party evaluation on a held-out set with a published harness, which is exactly what a bank's internal evaluation provides for its own workload.

10. **Compliance of the derivative population was not assessable.** The 1,163 public derivatives of the non-commercial Qwen2.5-3B checkpoint were counted, not audited. Some are research artefacts permitted by the licence; some may be commercial releases that are not. No method in this pass could tell them apart. What would close it: a licence-field audit of each derivative repository, which is a research project in itself.

The pattern across these gaps is consistent: the artefacts that are easy to count are not the artefacts that answer the question. Downloads count activity, derivatives count publishing, catalogue entries count product decisions, and none of them counts companies. The gaps are listed here so that a reader can see where the guide's conclusions are load-bearing and where they are provisional. Before a real procurement decision, every item above should be re-checked at source with a current date, and the ones that remain open should be written into the decision record as assumptions rather than left implicit.

---

## 16. Glossary, Cross-References and Closing Summary

### 16.1 Glossary

| Term | Definition as used in this guide |
|---|---|
| Active parameters | The subset of a mixture-of-experts model's weights used for each token; drives compute per token, not memory footprint |
| Base model | A pretrained checkpoint before instruction tuning; a fine-tune of it usually inherits its licence |
| `base_model` filter | The Hugging Face API field that lists public models declaring a given checkpoint as their base |
| Checkpoint | A specific set of weights at a specific size and training stage; the unit of licence review and procurement |
| Gated repository | A Hugging Face repository that requires authenticated, approved access; biases download comparisons |
| GGUF | A quantized model file format used by llama.cpp and local runtimes |
| MRL | Mistral AI Research License 0.1; research-only, non-commercial, excluding company staff use |
| Monthly active users (MAU) | The user metric used by the Qwen and Llama licences as a threshold for a separate grant |
| Pass-through obligation | A licence term requiring the licensee to impose the same use restrictions on downstream recipients |
| Provenance attestation | A publisher statement about training-data sourcing and evaluation, offered for due diligence |
| Right-sizing | Choosing the smallest checkpoint in a ladder that meets the workload's quality, latency and cost thresholds |
| YaRN | A context-extension method used by Qwen to reach 128K tokens from a 32K native window |

### 16.2 Cross-references

- **Deployment mechanics, GPU sizing, memory bandwidth, quantization and the MoE-versus-dense comparison:** [on_prem_llm_deployment_guide.md](on_prem_llm_deployment_guide.md) sections 8 through 11. Section 8 covers model selection for on-prem, section 9 the architecture comparison, section 10 licensing for banking, section 11 quantization. This guide's section 10 depends on that arithmetic and does not repeat it.
- **China's generative-AI regime, data sovereignty and hub-level compliance:** [huggingface_vs_csghub_guide.md](huggingface_vs_csghub_guide.md) section 8, especially 8.1 (residency layers), 8.2 (the CAC regime) and 8.4 (the Singapore and MAS angle). This guide's section 9 cites that analysis rather than restating the regulation.
- **Vendor lock-in and platform-level consequences of a model choice:** [ai_llm/enterprise_ai_platforms_guide.md](ai_llm/enterprise_ai_platforms_guide.md) section 8 (lock-in risk) and section 11 (decision framework). The model-choice consequence is owned there; this guide stops at the selection.
- **Agent behaviour after the model is chosen:** [ai_llm/ai_agent_drift_guide.md](ai_llm/ai_agent_drift_guide.md) section 7 (mitigation) and section 8 (the banking context). Tool-calling reliability is a harness property, and that guide owns it.
- **Evaluation harness design:** [ai_llm/llm_evaluation_frameworks_guide.md](ai_llm/llm_evaluation_frameworks_guide.md). Section 6 of this guide states what to measure; that guide states how to build the measurement.
- **Tokenizer behaviour across languages:** [ai_llm/chinese_tokenization_guide.md](ai_llm/chinese_tokenization_guide.md). Section 7 of this guide relies on it for the fertility argument and does not reproduce the tokenizer analysis.

### 16.3 The closing summary

**On the premise.** The claim that "so many companies choose Qwen" cannot be established from public data, and this guide does not assert it. What the evidence supports is a market-position claim: Qwen is a first-class fine-tuning base at the 7-8B class, a broad and actively downloaded small-checkpoint surface, and a family with a checkpoint at nearly every deployment size. Those facts explain why an architect reaches for it. They do not count companies.

**On the permission.** The licence argument that circulates is wrong in its details and right in its conclusion, for a narrower reason. Qwen's bespoke generations did carry a 100 million monthly-active-user ceiling and one mid-size checkpoint was non-commercial, so "Qwen has no ceiling" is false as a family statement. Llama's ceiling is 700 million, which is less binding. What is true, and what matters, is that from Qwen3 onward every rung including the flagship is Apache-2.0, while Llama's top rung is a community licence, Mistral's is research-only, and Gemma's pre-4 top rung carries pass-through and remote-restriction terms.

**On the ladder.** A ladder collapses vendor reviews, legal reviews, tokenizer conventions and evaluation harnesses into one. That administrative saving is why a complete ladder outweighs a better benchmark in procurement, and why the licensing gaps at 3B and 72B in the Qwen2.5 generation were a real adoption trap rather than a footnote.

**On the counterweight.** For a Western regulated enterprise the licence is the smaller problem. Jurisdiction, provenance and procurement admissibility are the larger ones, and Apache-2.0 answers none of them. Qwen's spread is largely a story about Chinese enterprises, Chinese clouds and cost-led or non-regulated developers. The rooms it is excluded from are the rooms a bank lives in, and a guide that does not say so is advocacy.

**On the decision.** Ask admissibility first, then the exact checkpoint licence, then ladder coverage, then tooling, then evaluation, then cost, then exit. Write the answer down with its dates and its rejected alternatives. The record is the deliverable, because the model will change and the reasoning is what survives.

Companies do not adopt a model family; they adopt a permission and a size ladder - and the family that wins the middle of the market is the one whose licence has no ceiling and whose ladder has no gap.
