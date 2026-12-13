# On-Premise Agent Platforms: What the Egress Was Hiding

> **Author:** Jack Liu Shurui, Solution Architect
> **Context:** Technology/AI-LLM Domain - Deep-Dive. The guide to running AI agents inside a network boundary you own: the model-serving layer, the agent runtime, the tool/MCP gateway, the sandbox, the state layer, the observability pipeline and the evaluation harness - and the three constraints the cloud had been absorbing.
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Last Updated:** December 2026
> **Companion guides:** [ai_agent_platform_selection_guide.md](ai_agent_platform_selection_guide.md) (which platform to choose) - [enterprise_agentic_platform_architecture_guide.md](enterprise_agentic_platform_architecture_guide.md) (the layered reference architecture) - [../on_prem_llm_deployment_guide.md](../on_prem_llm_deployment_guide.md) (on-prem model serving, GPU sizing, quantization, air-gapped model transfer)

**Table of Contents**

1. [The Overview: The Answer, the Decoder, and the Boundary](#1-the-overview-the-answer-the-decoder-and-the-boundary)
2. [What the Cloud Was Silently Providing](#2-what-the-cloud-was-silently-providing)
3. [The Stack, Layer by Layer](#3-the-stack-layer-by-layer)
4. [GPU Capacity as the Scheduler Constraint](#4-gpu-capacity-as-the-scheduler-constraint)
5. [The Tool Catalogue as the Real Bottleneck](#5-the-tool-catalogue-as-the-real-bottleneck)
6. [The Change Cadence](#6-the-change-cadence)
7. [Air-Gap Logistics](#7-air-gap-logistics)
8. [State and Memory Without Managed Services](#8-state-and-memory-without-managed-services)
9. [Governance, Audit and Residency](#9-governance-audit-and-residency)
10. [The Sizing and Staging Question](#10-the-sizing-and-staging-question)
11. [Failure Modes](#11-failure-modes)
12. [The Cymbal Bank Worked Example](#12-the-cymbal-bank-worked-example)
13. [The Claims Audit](#13-the-claims-audit)
14. [What Could Not Be Verified](#14-what-could-not-be-verified)
15. [The Glossary and Cross-References](#15-the-glossary-and-cross-references)
16. [The Close: What the Egress Was Hiding](#16-the-close-what-the-egress-was-hiding)

**How to use this guide.** Section 1 is the answer, the decoder and the boundary. Sections 2 to 3 establish what disappears when the egress goes and what you must therefore build - read 2 for the list of losses and 3 for the layer-by-layer inventory. Sections 4 to 7 are the four constraints that actually decide whether the platform works: GPU capacity against multi-call workloads (4), the tool catalogue (5), the change cadence (6) and air-gap logistics (7). Sections 8 to 10 are the operating consequences: state you now own as a database (8), governance where on-prem is genuinely ahead (9), and how to size and stage on hardware you cannot conjure (10). Section 11 is the failure catalogue, section 12 the worked example, and sections 13 to 15 the audit trail, the honest gaps and the glossary. If you read only two sections, read 5 and 6: the tool catalogue and the change window are where cloud-designed agent estates break on contact with a data centre.

**Integrity convention.** Every factual claim carries one of three marks: **✅** verified this pass against a primary source that was actually opened (named with URL and date in the claims audit, section 13); **⚠** flagged - reported, single-sourced, approximate, or a reasonable inference from a primary source rather than a statement in it; **❌** refuted or not found. Unmarked statements are domain-stable engineering knowledge (what a queue does, what a change window is) rather than research claims. Where a number would be essential but is not published, the number is omitted and the omission is recorded in section 14 - never invented.

---

## 1. The Overview: The Answer, the Decoder, and the Boundary

### 1.1 The short answer

An **on-premise agent platform** is the set of services that lets agents plan, call tools, remember and be audited entirely inside a network boundary you own: a model-serving layer, an agent runtime, a tool and MCP gateway, a sandboxed execution environment, a state layer, an observability pipeline and an evaluation harness - each of them patched, approved and paid for by you.

The short answer to the hard question is less comfortable: **the model is the part everyone plans for, and it is rarely the binding constraint.** The binding constraints are the tool catalogue (an agent can only do what it is permitted to call), GPU capacity against bursty multi-call workloads, and the change window (how often you are allowed to change anything at all). A team that arrives at on-prem by deleting the egress from a cloud design will spend its budget on the one layer that was already solved and discover the other three in production.

### 1.2 The decoder

Seven terms carry most of the argument in this guide. They are defined here once, in the sense used throughout.

| Term | What it means here | Why it matters on-prem |
|---|---|---|
| **Egress** | Any outbound path from the estate to a service you do not operate: a model API, a package index, a telemetry endpoint, an eval service | Removing it removes capability you were not accounting for, not just a network route |
| **Air-gap** | An estate with no path out at all, not even a proxied one; every artefact arrives by staged transfer | Makes acquisition and patching a logistics discipline rather than a download |
| **Tool catalogue** | The governed inventory of what an agent may call: name, owner, version, permission, audit hook | It is the real capability boundary of the platform, and it grows by governance, not by code |
| **MCP gateway** | The enforcement point between agent runtimes and MCP servers: authentication, authorisation, allow-listing, rate limiting, logging | The only place where "which agent may call which tool, as whom" is answerable |
| **Agent runtime** | The service that executes agent loops: scheduling, retries, timeouts, checkpointing, lifecycle, budget enforcement | On-prem it must also survive GPU scarcity and a maintenance window, not just a failed API call |
| **Sandbox** | The isolated environment in which agent-generated code or untrusted tool output is executed | Without a managed sandbox service, you own the isolation, the image supply chain and the cleanup |
| **Change window** | The scheduled, approved interval in which production may be altered | In a data centre the change window is the real queue that every other queue drains into |

### 1.3 The measured joint gap

Three sibling guides cover the neighbourhood. None of them covers the conjunction. The counts below are line matches, not occurrences, and the method note that follows explains why that distinction matters.

| Guide | Lines | on-prem | air-gap | self-host | MCP | What it owns |
|---|---|---|---|---|---|---|
| [ai_agent_platform_selection_guide.md](ai_agent_platform_selection_guide.md) | 710 | 8 | 8 | 38 | 29 | Platform **selection**: landscape, categories, criteria, weighted scoring, decision matrix, selection process, pitfalls, a bank selection, future. Self-hosting is a criterion it scores, never an architecture it describes |
| [enterprise_agentic_platform_architecture_guide.md](enterprise_agentic_platform_architecture_guide.md) | 833 | 2 | 0 | 8 | 21 | Platform **architecture**: vision, layers, patterns, components, NFRs, integration, a 62-line section 7 "Deployment and Operations", worked example. The one section that should own this subject has almost nothing |
| [../on_prem_llm_deployment_guide.md](../on_prem_llm_deployment_guide.md) | 1061 | 81 | 7 | 5 | 0 | On-prem **model serving**: hardware, GPU selection, memory bandwidth, quantization, the serving stack, air-gapped weight transfer. It deploys a model, not an agent estate |

**Method note (stated honestly).** Counts are case-insensitive line matches (`grep -ciE`) taken on 2026-12-13: `on.?prem`, `air.?gap`, `self.?host`, `\bMCP\b`. They are lines that contain at least one match, not occurrences, so a single paragraph that says "on-premises" five times counts once. Three further corrections matter. First, `on.?prem` also matches databases and lakehouses - a guide can score highly on it while saying nothing about agents. Second, `\bMCP\b` matches unrelated acronyms in telecom and networking guides (Multi-Link Procedures, Multi-Channel Protocol, and others), so a non-zero count is not evidence of tool-protocol content. Third, these counts are of one afternoon: the sibling guides are living files, so a count taken next week will not match this table, and a difference of one or two lines between two readings is noise rather than a finding. **The counts are a pointer to what to read, not a measurement of depth.** The depth claim rests on having read the three guides, not on the arithmetic.

**Selection exists** - the selection guide chooses a platform and scores self-hosting as one criterion among many. **Architecture exists** - the architecture guide derives the layers, the patterns and the NFRs, predominantly for a platform whose model endpoint, tool ecosystem and telemetry sink live somewhere else. **On-prem model serving exists** - the deployment guide puts an open-weight model on GPUs you own, with the quantization, the serving stack and the air-gapped weight transfer to prove it. **And the conjunction - running agents in a data centre with no egress - exists nowhere.** That is the gap this guide occupies.

### 1.4 The thesis

> **An on-premise agent platform is not a cloud agent platform with the network cable removed. Removing the egress removes the tool catalogue, the managed state and the managed model, and leaves you owning three problems the cloud silently solved: what the agent can reach, what it remembers, and which model it is permitted to use this quarter.**

The sharpening sentence, which the rest of the guide earns:

> **In a data centre the scarce resources are not tokens but GPUs, vetted tools and change windows - and the architecture is the set of decisions that makes those three constraints explicit.**

Tokens are fungible and metered by someone else. GPUs are procured in quarters, vetted tools arrive through a review board, and change windows are granted by people who are accountable for what happens inside them. An architecture that does not make those three constraints explicit is not an on-prem architecture; it is a cloud architecture with a deployment diagram.

### 1.5 The boundary of this guide

This guide does not re-teach three things, and says so plainly so that the reader knows where to go instead.

**It does not re-teach selection.** The landscape, the platform categories, the weighted-scoring framework, the decision matrix and the selection pitfalls are owned by [ai_agent_platform_selection_guide.md](ai_agent_platform_selection_guide.md). If you have not yet decided whether you are building, buying or renting an agent platform, that is the guide to read first; this one assumes the decision has been made and that some part of the estate will run on hardware you own.

**It does not re-derive the layered reference architecture.** The layer model, the platform-versus-framework-versus-application boundary, the architectural patterns, the component inventory, the non-functional requirements and the enterprise integration story are owned by [enterprise_agentic_platform_architecture_guide.md](enterprise_agentic_platform_architecture_guide.md). Section 3 here restates the layers only far enough to say what each one *becomes* when the egress disappears.

**It does not re-teach model serving.** GPU sizing, memory bandwidth, quantization, the vLLM and KServe configuration surface, and air-gapped model transfer are owned by [../on_prem_llm_deployment_guide.md](../on_prem_llm_deployment_guide.md), specifically its sections 3 to 5 (hardware, GPU selection, memory bandwidth), 13 (the serving stack architecture) and 18 (air-gapped deployment). Where this guide needs a serving fact it cites that guide rather than restating it.

**What it does own is the conjunction**: the decisions that only appear when the model, the tools, the state, the observability and the evaluation all have to live inside the same boundary, on the same procurement cycle, under the same change board. That is a different problem from any of the three, and it is the problem that has no home in the current library.

### 1.6 What changes, and what genuinely does not

It is worth being equally clear about the parts of a cloud agent design that survive the move intact, because a guide that claims everything changes is as unhelpful as one that claims nothing does.

| Element | Changes on-prem? | Why |
|---|---|---|
| Agent loop, prompting strategy, tool-routing logic | No | Application-level design; the runtime contract is the same |
| Tool interface (MCP) | No | The specification is transport-agnostic and already covers a local subprocess transport |
| Trace model (spans, attributes, run identifiers) | No | The conventions are the same; the sink is yours |
| Model endpoint contract | No, if the server is OpenAI-compatible | The interface is preserved; the operator and the change cadence are not |
| Catalogue growth, review throughput, change-window arithmetic | **Yes, fundamentally** | These were vendor functions; they are now internal queues with no added capacity |
| Blast radius of a bad release | **Yes** | There is no second region to fail over to and no vendor rollback to lean on |

The table is the guide in miniature: **the interfaces survive and the institutions do not.** Teams that plan only for the interface column are the teams that arrive at go-live with a working demo and no catalogue.

---

## 2. What the Cloud Was Silently Providing

The useful way to think about the move on-prem is not "what do we have to re-implement" but "what was being done for us that we never saw on an invoice". Four things disappear at once, and each of them was somebody else's operational discipline.

**(a) A tool catalogue someone else curated and versioned.** A managed agent platform ships an integration surface: connectors to the systems its vendor decided to support, versioned by the vendor, with the vendor's deprecation policy and the vendor's security review behind each one. You did not approve those tools; you inherited a set that somebody else had already vetted for a broad market. Remove the egress and the catalogue is empty on day one, and every entry in it becomes a project with an owner, a security review, a permission model and a version history. Section 5 is about what that costs.

**(b) Managed state and retrieval.** Session state, conversation history, a vector index, a work queue, a trace backend - in a managed platform these are endpoints with a retention setting. On-prem they are four databases you now operate, and each of them has a backup story, a restore drill, a tenancy model and a schema that will migrate. The subtle one is the trace backend: it looks like logging until the first audit request, at which point it is the system of record.

**(c) A model endpoint that moved without telling you.** A managed model endpoint drifts: the alias behind it is repointed, the version is deprecated, the behaviour changes under a fixed name, and the vendor announces it on a page nobody reads. For most applications this is noise. For a governed agent it is a control failure, because "which model produced this answer" is an audit question with a regulatory answer. On-prem the endpoint stops moving on its own - and that is not automatically good news, because now the movement is a change you must schedule, and the estate can equally well freeze and stop improving. Section 6 handles both failure directions.

**(d) An evaluation service.** A managed platform usually bundles an eval surface: a way to score outputs against a dataset, compare two versions, and gate a rollout on a threshold. It is the least glamorous of the four and the one whose absence is discovered last, typically during the first regression argument ("the new model seems worse" - on what evidence?). Building it on-prem means owning datasets, harnesses, judge models, storage of results and a threshold policy. Section 3.7 covers what it becomes.

**Table 2.1 - the four losses, and the symptom of owning each one badly.**

| What you stop getting | What you now own | The first symptom of owning it badly |
|---|---|---|
| A curated, versioned tool catalogue | A governance pipeline: intake, security review, permission model, version pinning, deprecation, audit hook per tool | Agents quietly call a stale tool version nobody re-approved, or delivery teams build side-channel scripts because the catalogue takes too long |
| Managed session state, memory and retrieval | A vector store, a session store, a work queue and a trace backend - with backups, retention, tenancy, index rebuild and schema migration | The first restore drill fails; or memory grows without a retention policy and becomes a discovery problem |
| A model endpoint that is repointed for you | An approved model inventory with pinned artefacts, a promotion process and a rollback path | Either silent drift (nobody knows which model answered) or total freeze (the estate cannot use its own improvements) |
| A bundled evaluation service | Datasets, harnesses, judge models, result storage, thresholds and a release gate | The regression argument is settled by anecdote; a model swap ships on the strength of three demo prompts |

The pattern in the right-hand column is consistent: **every loss converts a vendor's operational routine into your governance decision.** The cloud did not solve these problems by being clever; it solved them by being somebody else's job, amortised across a market. On-prem you inherit the job without the amortisation.

### 2.1 Why the four losses arrive together

The four disappear simultaneously, which is why estates are surprised by the aggregate. There is one delivery milestone - "the egress is closed" - and four capabilities cease at the same moment. A team that sequences them ("model first, catalogue later, evals next year") does not experience four risks; it experiences one long period in which the platform is simultaneously capable and ungoverned.

The sequencing error is worth naming precisely, because it is the most common planning mistake in this space. **The model serving work is visible, technically interesting and demonstrable**, so it goes first and consumes the early budget. The catalogue work is administrative and has no demo. The state work is invisible until it fails. The eval work is deferred because there is nothing to evaluate until the other three exist. By the time the estate notices, the agents are in a pilot with real users and no regression gate - and the first person to ask "how do we know this new model is not worse" is asking a question the programme cannot answer.

The corrective is not to do all four at once; it is to **refuse to call the platform live until all four have a minimum viable instance**, where "minimum" for the eval service might be one dataset and one threshold, and "minimum" for the catalogue might be a single write-capable tool behind a real approval. The minimum is small. The absence is not.

---

## 3. The Stack, Layer by Layer

The layer model is not new - [enterprise_agentic_platform_architecture_guide.md](enterprise_agentic_platform_architecture_guide.md) derives it in full. What is new is the right-hand column: what each layer *becomes* when it has to run on hardware you bought, in a building you control, under a change board you sit on.

| Layer | In a cloud design | What it becomes when you own the hardware | Coverage |
|---|---|---|---|
| **Model serving** | A vendor endpoint behind an API key | An inference server on your GPUs, with an approved artefact inventory, a warm-up cost and a maintenance story | Well covered - see [../on_prem_llm_deployment_guide.md](../on_prem_llm_deployment_guide.md) sections 3-5, 13, 18 |
| **Agent runtime** | A managed execution service with retries and timeouts | A scheduler competing for GPU time, whose retries are now *your* queue growth | Partly covered by the architecture guide; the capacity interaction is section 4 here |
| **Tool / MCP gateway** | A vendor connector catalogue plus hosted MCP endpoints | The enforcement point you must build: identity, allow-lists, per-tool permission, rate limits, audit | Least covered - section 5 here |
| **Sandboxed execution** | A managed sandbox-as-a-service | Container or microVM isolation, an internal image supply chain, and cleanup you own | Least covered - section 3.4 here |
| **State store** | Managed vector store, session store, queue, trace backend | Four databases with a DBA problem, a retention policy and a restore drill | Partly covered; the operational cost is section 8 here |
| **Observability** | A hosted trace backend with an SDK | A collector pipeline, a storage tier, a retention decision and log integrity | Well covered as architecture; the evidence consequence is section 9 here |
| **Evaluation harness** | A bundled eval service with datasets and judges | Datasets, harnesses, judge models and thresholds, all inside the boundary | Least covered - section 3.7 here |

The honest summary of the coverage column: **model serving is the well-covered part of on-prem agent platforms, and it is the part least likely to sink the programme.** The gateway, the sandbox and the evaluation harness are the least-covered parts, and they are the three that determine whether the estate can be governed at all.

### 3.1 Model serving

On-prem, model serving is a real engineering discipline with a mature open-source surface. **vLLM** describes itself as a high-throughput, memory-efficient inference and serving engine with a drop-in OpenAI-compatible API, PagedAttention for KV-cache management and continuous batching for scheduling (✅ vllm.ai, opened 2026-12-13). **KServe** presents itself as an open-source standard for self-hosted inference on Kubernetes, exposing an `InferenceService` custom resource that encapsulates autoscaling, networking and health checking, with OpenAI-protocol support for LLMs and scale-to-zero for predictive workloads (✅ kserve.github.io, opened 2026-12-13). **Ray Serve** is framework-agnostic, supports multi-model composition and fractional GPU allocation, and runs wherever Ray runs, explicitly including on-premise (✅ docs.ray.io, opened 2026-12-13).

What changes for an *agent* platform rather than a model endpoint is modest but not zero: the server must support prefix or KV-cache reuse across calls that share a long system prompt, because an agent re-sends its instructions on every step; and it must expose enough scheduling telemetry to answer "is the queue the model or the caller". Both are configuration and instrumentation questions, and both are covered in the sibling guide's serving-stack section. **Do not re-derive them here.** The one thing this guide adds is that an agent's call pattern - many short calls sharing one long prefix - is a different load shape from the batch and chat patterns the serving stack was tuned for, which is section 4.

### 3.2 Agent runtime

The runtime is where the loop lives: plan, call a model, call a tool, observe, repeat, bounded by a step count and a budget. In a cloud design the runtime's job is to be resilient to a flaky API. On-prem its job is different in three ways.

**It competes for GPU time with everything else on the estate.** A retry that was free in the cloud is now a queue insertion. **Its timeouts interact with the change window**: an agent that can run for hours will straddle a maintenance window, and something must decide whether to drain, checkpoint or kill it. **Its identity is a per-call credential decision**, not a service account with broad rights - the gateway cannot enforce "this agent may read reference data but not payments" unless the runtime propagates a scoped identity per tool call.

**Temporal** is the reference illustration of what durable execution buys: workflows survive infrastructure failure, every execution emits an ordered Event History, and on replay the recorded results of activities are reused rather than recomputed - with LLM invocations named explicitly as an activity (✅ docs.temporal.io/workflows, opened 2026-12-13). That property is what makes an agent run auditable rather than merely logged: the record is the execution, not a narration of it.

### 3.3 Tool / MCP gateway

This is the layer with the widest gap between cloud design and on-prem reality, and section 5 is devoted to the governance half of it. The technical half is this: something must sit between the runtimes and the MCP servers, and it must do five things - authenticate the agent, authorise the specific tool call against a policy, enforce an allow-list of approved tools and versions, rate-limit and quota, and emit an audit record that links the call to the answer it produced.

The protocol itself is a real, dated, revisioned artefact, which matters for procurement and for audit. The Model Context Protocol specification states that its version identifiers follow a `YYYY-MM-DD` format indicating the last date of backwards-incompatible change, that revisions are marked Draft, Current or Final, and that the current protocol version is **2026-07-28**; deprecated features remain in the specification for at least twelve months before removal (✅ modelcontextprotocol.io/specification/versioning, opened 2026-12-13). Tools are **model-controlled** - the model discovers and invokes them - with `tools/list` for discovery and `tools/call` for invocation, an `inputSchema` and an optional `outputSchema` per tool, and the specification explicitly warns that clients **MUST** treat tool annotations as untrusted unless they come from trusted servers (✅ modelcontextprotocol.io/specification/2025-06-18/server/tools, opened 2026-12-13).

Two transports are defined: **stdio**, where the client launches the server as a subprocess, and **Streamable HTTP**, which replaced the earlier HTTP+SSE transport from the 2024-11-05 revision and carries the protocol version in an `MCP-Protocol-Version` header (✅ modelcontextprotocol.io/specification/2025-06-18/basic/transports, opened 2026-12-13). For an on-prem estate this is the useful part: stdio transport means a tool can be a local subprocess with no network listener at all, which is a materially smaller attack surface than an HTTP endpoint, and Streamable HTTP permits session management via an `Mcp-Session-Id` header that the server may terminate at any time (✅ same page). The gateway's job is to make that choice deliberate per tool rather than accidental per developer.

A note on implementations, because the specification is not a product: the estate will run **some MCP server implementation** - a client and server library, or a framework that wraps one - and that implementation has its own release cadence, its own dependency tree and its own behaviour at the margins of the specification. Its version belongs in the catalogue's version field (section 5.2) alongside the tool's own, for the same reason: a floating implementation is a behaviour nobody pinned. What the specification pages opened this pass do *not* define is the gateway role - which is an absence rather than a stated exclusion, and is why section 3.8 lists the gateway as something the estate owns rather than something it can adopt wholesale.

### 3.4 Sandboxed execution

Cloud platforms sell sandboxes as a service. On-prem, a sandbox is three things you now own: an isolation technology (containers, a user-space kernel, or a microVM), an image supply chain (who builds the base image, who scans it, how it gets into the disconnected registry), and a lifecycle (what happens to the filesystem, the network namespace and the credentials when the run ends).

The failure mode this layer prevents is specific: an agent that writes and executes code, or that processes untrusted tool output, is an agent that can be talked into running something. **Kubernetes** gives the substrate and is honest about its limits - it is a portable, extensible platform for declarative configuration and automation with self-healing, automated rollouts and rollbacks, but it "is not a traditional, all-inclusive PaaS" and does not supply middleware, message buses, databases or storage systems as built-in services (✅ kubernetes.io/docs/concepts/overview, page last modified 2026-05-30). Read that as an instruction: on-prem, the pieces you assumed were part of the platform are the pieces you install, patch and own.

### 3.5 State store

Session state, conversation memory, a vector index, a work queue. Section 8 treats the operational cost in full; the structural point here is that **memory stops being a feature and becomes a database**. It has a schema, a retention policy, a tenancy boundary, a backup schedule, a restore procedure that must be rehearsed, and an index that must be rebuilt when the embedding model changes. None of that is exotic. All of it is work that a managed service was doing invisibly.

### 3.6 Observability

Traces, spans, metrics and logs, correlated by run identifier. The standard substrate is **OpenTelemetry**, and the relevant conventions are the GenAI semantic conventions, which now live in a dedicated repository and include agent spans and MCP-specific conventions (✅ opentelemetry.io/docs/specs/semconv/gen-ai, opened 2026-12-13 - the page is a redirect notice to `github.com/open-telemetry/semantic-conventions-genai`).

The on-prem difference is not the SDK; it is the sink. A hosted trace backend is somebody else's storage problem with somebody else's retention guarantee. Yours is a storage tier you size, a retention period you defend to an auditor, and an integrity property you must be able to demonstrate - because in a regulated estate the trace is not debugging output, it is evidence (section 9).

### 3.7 Evaluation harness

The layer most often missing entirely. An eval harness needs four things inside the boundary: **datasets** (curated, versioned, and free of the data you are not allowed to move), **a runner** (a way to execute a fixed set of tasks against a candidate model and tool set and capture outputs deterministically), **judges** (which may themselves be models - so the judge is another endpoint you must serve and approve), and **a threshold policy** (what score blocks a release, and who signed it).

The compositional difficulty is specific to on-prem: an agent eval is not a model eval, because the output depends on the tool catalogue version as much as on the weights. A harness that scores answers without recording which tool versions were in play is measuring a system it cannot reproduce. Section 6 makes that the argument for separating cadences, and section 11 records the failure when it is not done.

### 3.8 Build, buy or inherit, per layer

The layer table answers "what does this become". This one answers the procurement question that follows: for each layer, what is the realistic on-prem option set, and what does the estate still own after exercising it?

| Layer | Realistic on-prem option set | What the estate still owns after choosing |
|---|---|---|
| Model serving | An open-source inference server on owned GPUs; a Kubernetes-native serving control plane; a distributed serving library | Weight approval, serving configuration, warm-up, model registry, the eval that gates a swap |
| Agent runtime | A durable-execution engine; a framework-hosted runtime; a purpose-built service | Per-call identity propagation, budget enforcement, drain and checkpoint semantics at a window boundary |
| Tool / MCP gateway | A reverse proxy with policy; an API gateway with MCP awareness; a purpose-built gateway | The catalogue itself, the permission model, the audit hook and its retention |
| Sandbox | Container isolation; a user-space kernel; a microVM runtime | The base image, the scan, the credential scoping and the cleanup |
| State | A vector database; an operational database for sessions; a durable queue; a trace store | Retention per data class, tenancy scoping, index rebuild as a change event, restore drills |
| Observability | An OpenTelemetry collector pipeline plus a storage backend | The retention period defended to an auditor, and the integrity property of the audit store |
| Evaluation | An open-source eval runner; an in-house harness; a purchased runner operated locally | Datasets, judge model approval, thresholds and the release gate's authority |

**No column recommends a product, because the choice depends on the estate.** What the table establishes is that in every row the last column is non-empty: there is no layer where buying the component removes the obligation. That is the structural difference from the managed case, where the last column was somebody else's job.

---

## 4. GPU Capacity as the Scheduler Constraint

Capacity planning for an agent platform is not capacity planning for an inference endpoint. The arithmetic is simple; the shape of the workload is what people get wrong.

### 4.1 Three variables, and what each one does

Three variables set the capacity requirement, and they interact non-linearly.

| Variable | What it does to memory | What it does to throughput | Why agents make it worse |
|---|---|---|---|
| **Model size** | Sets the weight footprint, which is fixed per replica | Sets the cost per token | Agents encourage a larger model for planning, because planning quality compounds over steps |
| **Context length** | Grows the KV cache roughly linearly in sequence length | Grows prefill cost, and attention cost super-linearly | Every step re-sends instructions, history and tool schemas, so context is large and repetitive |
| **Concurrency** | Grows the KV cache linearly in resident sequences | Improves GPU utilisation up to the memory ceiling, then collapses into queueing | Agents hold a slot for the whole task, not for one call, if the session is pinned to a replica |

**The memory arithmetic is the constraint that bites first.** Resident KV cache for a batch of `b` sequences at length `s` is approximately `2 x L x H x d x s x b x bytes_per_element`, where `L` is layers, `H` is attention heads, `d` is head dimension, and the leading `2` is the key and value tensors. Nothing in that expression is a number you can look up for your estate - it depends on the model you approved and the precision you quantized to - but the shape is the point: **context length and concurrency multiply, and both are agent-driven.** A model that serves a comfortable batch at short context serves a much smaller batch at the context lengths agents actually produce, and the reduction is not marginal.

### 4.2 Why agent load is bursty in a way batch inference is not

Batch inference is a queue with a known arrival rate and a known service time: you submit a corpus, it drains, the GPUs go idle, you submit again. Chat inference is a queue with human arrival patterns - bursty but self-limiting, because a human reads at human speed.

An agent is neither. It is a **closed loop that multiplies its own demand**: one task generates many model calls, and each call's latency is on the critical path of the next, so the workload is latency-sensitive per call and enormous in aggregate. Three consequences follow.

**First, the arrival process is endogenous.** A single user request can generate a burst of a dozen calls in seconds. The queue is not fed by users; it is fed by steps. **Second, the calls are correlated in content.** Every call in a task shares the system prompt, the tool schemas and much of the history, which is exactly the workload prefix caching helps - but only if the scheduler keeps the prefix resident, which competes with keeping other tasks' sequences resident. **Third, the tail is where the failures live.** A task that needs twelve sequential calls at the 95th percentile of call latency takes roughly twelve times that percentile's delay if the calls are serialised, so the agent's end-to-end tail is far worse than any single call's tail. Capacity sized on mean latency will produce an estate that appears fine on average and times out constantly.

### 4.3 The arithmetic an agent changes

Derive it symbolically, because every constant you might want to insert is estate-specific and none of them should be invented.

Let `C` be **calls per task**, `K` the **concurrent tasks** the business wants to support, and `t` the **tokens per call** (prompt plus completion, averaged). Then the tokens demanded by one wave of concurrent tasks is:

```
T = C x K x t
```

With `R` as the sustained decode rate the estate can deliver in tokens per second, the time to serve one wave is approximately `T / R`, and the concurrent-task capacity for a given latency budget `W` is approximately `K = (R x W) / (C x t)`.

Now the part that matters: **`C` is the multiplier nobody budgets for.** A single-shot classification workload is `C = 1`. An agent that plans, retrieves, calls three tools, re-plans twice and synthesises is plausibly `C = 12`. At constant `K` and `t`, that is twelve times the token demand and therefore twelve times the GPU time - before any consideration of the larger contexts agents need. The same hardware that supports a thousand concurrent single-shot requests supports on the order of a twelfth of that in concurrent agent tasks, and **nothing in the request count told you so**, because the request count is the same. This is the single most common capacity error in on-prem agent programmes: the estate is sized from a request-per-second figure that was itself derived from a chat workload.

Two second-order terms push the same way. **Prompt tokens are not free**: prefill cost scales with `t`, and `t` for an agent includes a long, mostly-identical prefix on every call, which is why prefix caching is a capacity feature and not an optimisation. And **KV-cache growth is super-linear in the wrong dimension**: attention cost grows faster than linearly in sequence length, so an agent whose history accumulates across steps pays more per step as the task proceeds, which is precisely why step bounds exist.

### 4.4 Capacity is a queueing problem, and the queue is your change window

The final move is the one that cloud designs never make. GPUs on-prem are not elastic. You cannot add capacity for an afternoon; you can add it in a procurement cycle. So capacity has to be planned against three different peaks simultaneously: the **daily peak** (concurrency `K` at its maximum), the **release peak** (a canary that requires two model versions resident at once, which reduces effective `R` for the duration), and the **change-window peak** (the backlog that accumulated while the estate was drained).

That gives the estate an uncomfortable identity:

```
change_window >= drain_time + warmup_time + soak_time
drain_time     ~ backlog / R_available
```

where `R_available` is the rate available *during* the window, which is lower than steady-state `R` because a canary or a rolling restart takes replicas out of service. Every term in that expression is a decision someone made: the backlog is a function of how long you accepted work before the window, the available rate is a function of how conservative your rollout is, and the window itself is granted by people who will ask what happens if it overruns.

**This is the argument of the whole guide in one line: in a data centre, capacity planning and change management are the same problem.** A model swap is not a deployment that happens to be slow; it is a queue drain with a deadline, and the deadline is the change window. An estate that plans capacity without planning the window will be permanently one failed rollout away from an unplanned outage, and an estate that plans the window without planning capacity will discover the arithmetic at 2 a.m. in the middle of a rollback.

### 4.5 A sensitivity table, with no constants

The useful way to present the arithmetic is relative: how does required capacity move when a single input moves? Every row below is a ratio, not a measurement, and every ratio is what the symbolic model implies - which is why no GPU count appears anywhere in it.

| Change | Effect on tokens per wave, `T = C x K x t` | Effect on concurrent capacity, `K = (R x W) / (C x t)` | What people usually assume instead |
|---|---|---|---|
| Calls per task rises from 1 to 4 | 4x | Falls to one quarter | "Same number of requests, same capacity" |
| Calls per task rises from 1 to 12 | 12x | Falls to one twelfth | "A bit slower per task" |
| Context per call doubles (`t` doubles) | 2x, and KV-cache residency doubles per sequence | Falls to one half, and the batch ceiling falls again | "Prompt length is a quality setting" |
| A canary keeps two model versions resident | Unchanged demand, roughly halved available rate | Falls alongside `R_available` | "It is only a small percentage of traffic" |
| Resident batch doubles | Unchanged demand, doubled KV-cache footprint | Improves until the memory ceiling, then collapses | "More concurrency is free until it is not" |

The last column is where the guide's argument lives. **Each assumption in it is individually reasonable and jointly wrong**, because they were all formed on a workload with `C = 1` and short context. The sensitivity table is the instrument for arguing capacity with people who hold those assumptions: it does not require a benchmark, only agreement on the formula.

---

## 5. The Tool Catalogue as the Real Bottleneck

**An agent's capability is bounded by what it may call.** Not by what the model can reason about, not by how good the prompt is - by the set of tools that have been approved, permissioned, versioned and wired to an audit trail. In a cloud platform that set is large, pre-vetted and expanding without your involvement. On-prem it is a list you build, and its growth rate is the growth rate of your agents' usefulness.

### 5.1 Why the catalogue is a governance artefact and not a config file

A configuration file is something a developer edits. A catalogue entry in a regulated estate is something that has passed an intake review, been assigned an owner, been given a permission model and a data classification, been registered in the change system, and been tested against the agent that will use it. The difference is not bureaucratic taste; it is that a tool call is an **action**, and actions in a bank are governed.

Four questions must have answers before a tool enters the catalogue, and all four are governance questions rather than engineering ones. **Whose system is it?** (ownership and the escalation path when it misbehaves). **What may it do?** (read-only versus write, and against which data classes). **Under whose authority does the agent act?** (the identity the call is made as, and whether that identity is the agent's or the requesting human's). **Who can prove afterwards what happened?** (the audit record and its retention).

The protocol already tells you where the enforcement points are. MCP requires servers to validate tool inputs, implement access controls, rate-limit invocations and sanitize outputs, and it expects clients to prompt for confirmation on sensitive operations and to **log tool usage for audit purposes** (✅ modelcontextprotocol.io/specification/2025-06-18/server/tools, opened 2026-12-13). That is a specification-level statement that audit is a first-class concern of the tool layer - which is exactly why the catalogue cannot live in a developer's config file: the audit obligation is institutional, not personal.

### 5.2 The four-field record

Every tool in the catalogue needs four fields, and a tool missing any one of them is not in the catalogue no matter what the runtime believes.

| Field | What it holds | Who owns it | What breaks without it |
|---|---|---|---|
| **Owner** | A named team, an escalation path, a service owner who answers for behaviour | The business or platform team that owns the underlying system | Nobody fixes it; nobody can approve a change to it; it rots in place |
| **Version** | A pinned, immutable artefact identifier - digest or equivalent - not a floating label | The platform team, via the registry | Two agents call two different behaviours under one name; results are irreproducible |
| **Approval** | The change record reference, the scope approved (which agents, which data, read or write) and the expiry | Risk and change management | A tool approved for a pilot silently serves production; scope creep is invisible |
| **Audit hook** | What is recorded per call - agent identity, tool version, arguments class, outcome - and where it lands | The platform team with the audit function | The trail records the answer but not the tool that produced it (failure mode vi, section 11) |

The version field is the one teams get wrong most often, because a floating label looks like a version. `latest` is not a version; it is an intention. The MCP specification's own revision scheme makes the point in miniature: identifiers are `YYYY-MM-DD` strings marking the last backwards-incompatible change, the current revision is `2026-07-28`, and every request declares the version it is using, with the server accepting or rejecting each request independently (✅ modelcontextprotocol.io/specification/versioning, opened 2026-12-13). Drift toward an assumed default is the norm in tool ecosystems: under the older `2025-06-18` revision, a request that carried no version header was assumed to be on a still older one (✅ modelcontextprotocol.io/specification/2025-06-18/basic/transports, opened 2026-12-13). Pin, or be assumed.

### 5.3 Growth rate governs, not model capability

Here is the counter-intuitive part, and it is the core of the argument. **The rate at which your agents become more capable is set by the rate at which the catalogue grows, not by the rate at which models improve.**

A model upgrade that adds reasoning ability without adding tools produces agents that think harder about the same actions. A tool that adds a new system to the estate - a sanctions screening call, a payments status read, a document store query - produces agents that can do something they could not do at all. The second is the step change; the first is a refinement. Yet model upgrades consume most of the programme's attention, because they are visible, vendor-driven and come with a benchmark table, while catalogue growth is invisible, internal and comes with a review meeting.

The practical consequence is an allocation decision: **if the catalogue review capacity is fixed, then the platform's capability roadmap is fixed too**, and no amount of model improvement moves it. Teams that plan an agent programme without planning catalogue throughput have planned a programme whose ceiling is set by a committee they did not resource.

### 5.4 What happens when the catalogue outgrows its review capacity

Three regimes, and the transition between them is where programmes fail.

| Regime | Symptom | What actually happens |
|---|---|---|
| **Review keeps pace** | Catalogue grows steadily; agents ship on schedule | The healthy case - but only if the review is resourced as a standing function, not a project task |
| **Review lags** | Delivery teams queue; agents ship with fewer tools than designed | Scope quietly shrinks; the business case that justified the platform erodes |
| **Review is bypassed** | Tools appear in production without an entry | Shadow integrations: scripts, direct database reads, a service account with broad rights and no audit hook. The platform is now a facade |

The third regime is the dangerous one because it looks like success. Delivery velocity recovers, the agents work, and the only artefact that is wrong is the one nobody reads until an incident. A catalogue that is bypassed is worse than no catalogue, because the estate now believes it has an inventory it does not have.

The mitigation is not "review faster"; it is **tiering the review by risk**. A read-only tool against reference data and a write-capable tool against a core system do not need the same process, and treating them identically guarantees that the cheap ones starve behind the expensive ones. Tier the intake, automate the evidence collection for the low tier, and reserve the heavy review for tools that can move money, change a record, or reach a customer. That is a resourcing decision disguised as a process decision, and it is the single highest-leverage thing a platform team can do for catalogue throughput.

### 5.5 The intake pipeline, stage by stage

The throughput argument only becomes actionable when the pipeline is described as stages, because stages are where queues form.

| Stage | Question answered | Artefact produced | Where the queue forms |
|---|---|---|---|
| **1. Intake** | What problem does this tool solve, for which agents, against which system? | A one-page declaration with the requesting owner | Almost never - requests arrive faster than they are written up |
| **2. Classification** | Read or write? Which data classes? Which regulatory scope? | A risk tier that routes the rest of the pipeline | Here, when classification needs a data owner who is not in the room |
| **3. Security review** | What can it reach, as whom, and what does a compromise look like? | Threat note, credential model, network path | Here, and this is the stage that dominates the critical path for write tools |
| **4. Permission design** | Which agents, which scopes, which limits, which approval gates? | A permission matrix bound to agent identity | Here, when agent identity is not yet a solved platform capability |
| **5. Integration test** | Does it work against the real system with the real agent? | A test record with a sample audit entry | Rarely - this is the stage teams think is the hard one |
| **6. Registration** | Is it pinned, published and discoverable only to entitled agents? | A catalogue entry with version digest and audit hook | Rarely, but only if registration is automated |
| **7. Re-review** | Is it still needed, still scoped correctly, still owned? | A periodic attestation with an expiry | Always - and it is the stage nobody staffs |

**The shape of that table is the argument.** Queues form at classification, security review and permission design - the three stages that need a second and third party - and they do not form at the stages engineers find interesting. A platform team that optimises stages 5 and 6 has optimised the part that was never slow. Staffing stages 2, 3, 4 and 7 is the intervention that moves catalogue throughput, and none of it is engineering work in the conventional sense.

---

## 6. The Change Cadence

The cloud hid a second thing behind the egress: **the ability to change one thing without changing everything.** A managed model endpoint could be repointed on the vendor's schedule; a prompt could be edited in a console; a connector could be upgraded by the vendor. Three rates of change, three independent owners, no coordination. On-prem they collapse into one change process unless you deliberately separate them - and if you separate them badly, either everything becomes a change board item or nothing does.

### 6.1 Three cadences, and why they must be governed differently

| Cadence | Artefact | Natural frequency | Approval weight | Rollback |
|---|---|---|---|---|
| **Prompt / application** | Prompt text, tool routing, step bounds, agent code | Continuous | Light - application-level, audited, reversible | Redeploy the previous artefact; seconds to minutes |
| **Tool version** | A specific MCP server or connector build, pinned by digest | Weeks | Medium - service change, security review if the surface changed | Repin to the previous digest; requires the previous build to still exist |
| **Model version** | A pinned weight artefact plus its serving configuration | Quarters | Heavy - controlled change with validation, regression eval, sign-off and a rollback plan | Re-promote the previous weights; hours to days, and only if the previous serving configuration was preserved |

**The middle row is the one that gets misfiled.** A tool version change looks like a deployment and behaves like a model change: it alters what the agent can do, it invalidates previously captured eval results, and its rollback depends on an artefact that may have been garbage-collected. A prompt change looks like a code change and mostly is one.

### 6.2 Why an approved model version is a controlled change

Four properties make a model swap a controlled change rather than a deployment, and each is sufficient on its own.

**Validation.** The model's behaviour must be established against the estate's own tasks, not against a public benchmark - the benchmark tells you about the model, the validation tells you about your agents. **Regression evaluation.** The candidate must be scored against the incumbent on a fixed dataset with a recorded threshold, and the score must be reproducible, which means the tool catalogue version is part of the test fixture. **Sign-off.** Somebody accountable must accept the change, and that person needs the evidence in a form they can defend - which is the eval result plus the audit trail of what changed. **Rollback.** The previous weights and their serving configuration must remain promotable for as long as the rollback window lasts, which is a storage and registry decision made *before* the swap, not during it.

A model swap that skips any of the four is not a controlled change; it is a hope with a deployment ticket. The reason this matters more on-prem than in the cloud is asymmetry: a cloud vendor repoints an alias and absorbs the consequences across a market, while you absorb them across one estate with one audit trail and one regulator.

### 6.3 The pace-of-improvement consequence

The two failure directions are symmetrical and both are common.

**Drift** is change without approval: the endpoint moves, the answers change, and the audit record still says the same model name. **Freeze** is approval without change: the evaluation bar is set so high, and the change window so scarce, that the estate runs the same weights for years while the models it could be using improve. Freeze is the more insidious of the two, because it produces no incidents - it produces a slow decay in capability that nobody can point to, and a business case that quietly stops being true.

The resolution is a **cadence commitment**, stated in advance: how often the estate intends to evaluate a model upgrade, who owns the eval, what threshold blocks a release, and which change window the swap will use. A commitment of "twice a year, reviewed quarterly" is a governance artefact; "when we get to it" is how freeze happens.

### 6.4 Separating the cadences in practice

The mechanism is boring and effective. **Pin the model by immutable artefact identity** so that a change is a visible, reviewable diff rather than an ambient drift. **Register prompts as versioned artefacts** with their own change log, so a prompt tweak is auditable without being a change board item. **Bind eval results to the triple** of model artefact, tool catalogue version and prompt version, so that a score is reproducible and a release gate has meaning. **Reserve the heavy process for the heavy artefact** - the model - and let the light artefacts move at the speed of delivery.

Get this right and the estate improves continuously without a change board meeting for every prompt. Get it wrong and you get one of the two failures: a change board that meets weekly to approve comma edits, or a production estate nobody can describe.

### 6.5 Which cadence does this change belong to?

A decision table, because the argument is only useful if it can be applied at the moment someone raises a change ticket.

| The change | Cadence | Gate | Evidence that closes the gate |
|---|---|---|---|
| Wording of a system prompt | Prompt / application | Peer review plus the prompt change log | Before-and-after on the eval set, or a justification for why the set does not apply |
| A new step bound or routing rule | Prompt / application | Peer review; step bounds also need a capacity sanity check | Step-count distribution before and after |
| Adding a tool to an agent's allow-list | Tool (catalogue) | Catalogue intake, tiered by risk | Permission matrix plus a sample audit record |
| Upgrading an MCP server build | Tool (catalogue) | Service change plus regression eval | Eval score against the incumbent, with the catalogue version recorded |
| Changing the embedding model behind retrieval | Tool-adjacent, but behaves like a model change | Controlled change with a re-index plan | Retrieval quality on a fixed query set, plus the rebuild window |
| Swapping model weights | Model | Controlled change: validation, regression eval, sign-off, rollback rehearsal | Eval result, sign-off record, rehearsed rollback |
| Upgrading the serving stack or a kernel | Platform | Service change, but **must** trigger the regression eval | Eval score, because numerics and batching can move behaviour |
| Changing the gateway's policy engine | Platform | Service change plus an audit-hook verification | Sample records proving the linkage still holds |

**The two rows that surprise people are the embedding model and the serving stack.** Both look like infrastructure, both change answers, and both are therefore model changes in disguise. A change process that routes them as deployments will produce answer drift with a clean change record - which is the worst of both worlds, because the record says nothing changed that could have mattered.

---

## 7. Air-Gap Logistics

An air-gap is not a firewall rule; it is a supply chain with a very long lead time. Everything the estate will ever run has to cross the boundary as a physical or one-way transfer, be verified on arrival, and be traceable afterwards. The serving half of this - staging container images, model weights, Python dependencies, offline vulnerability databases and signing keys - is already documented in [../on_prem_llm_deployment_guide.md](../on_prem_llm_deployment_guide.md) section 18 and is not repeated here. What this section adds is the part specific to an agent platform: the artefacts that are not the model.

### 7.1 Acquiring weights

Three questions precede the download, and all three are answered on the connected side.

**Licence terms.** An open-weight licence is not a blanket permission. It may restrict commercial use, require attribution, impose acceptable-use conditions, or treat redistribution differently from internal deployment. The licence review happens on the connected side and the *result* travels in with the artefact - the sibling guide's air-gap section makes exactly this point about storing licence texts and legal review notes inside the model registry rather than assuming someone remembers the conclusion. A model that arrives with an unresolved licence question is not an asset; it is a liability with a GPU attached.

**Transfer media.** Encrypted media or a one-way sync from a staging zone with a strict egress allow-list. The mechanics are documented in the sibling guide; the decision this guide cares about is **who authorises the transfer and what they are shown** - a manifest of exactly what crossed, with digests.

**Integrity.** Checksum plus signature, verified at ingest, at registry push and at node pull. Trust-on-first-use is not acceptable for weights, because a weight file is executable capability: it determines what the agent will do, and it is the one artefact whose behaviour nobody can read.

### 7.2 Two patching clocks, not one

The most common air-gap planning error is treating "patching" as one activity. There are two clocks, and they have different owners and different risks.

| Clock | What it patches | Driver | Failure if neglected | Failure if rushed |
|---|---|---|---|---|
| **Platform** | Operating systems, container base images, the serving stack, the runtime, the gateway, the sandbox runtime | Vulnerability disclosures, vendor releases | Accumulating unpatched CVEs in an estate that cannot be scanned from outside | A patch changes serving behaviour mid-quarter with no eval behind it |
| **Model** | Weights and serving configuration | Capability improvement, licence changes, deprecation of a dependency | The estate freezes and loses its business case (section 6.3) | An unvalidated model swap changes answers under a fixed audit record |

**A platform patch can change model behaviour without touching the weights** - a serving-stack upgrade alters batching, a kernel change alters numerics at the margin, a tokenizer library update alters tokenisation. That is why the two clocks must both feed the same regression gate: the eval is the only instrument that detects a behaviour change whose cause is a dependency rather than a weight.

### 7.3 Dependency pinning and the SBOM

With nothing pullable at runtime, every transitive dependency must already be inside the boundary. That makes pinning a hard requirement rather than a good practice: internal package indexes, lockfiles, and digests recorded for every artefact in the serving and gateway stacks.

The evidence artefact is the **software bill of materials**, and it is a real, dated, standardised thing - which matters when you have to defend it to an auditor.

**CISA's 2026 Minimum Elements for a Software Bill of Materials**, published 29 July 2026, is joint guidance from CISA, the NSA, the FBI and international partners that updates and replaces the minimum elements published by NTIA in 2021, and it notes explicitly that while the minimum elements apply to all software, some software types - artificial intelligence among them - may require additional elements (✅ cisa.gov, opened 2026-12-13). Two format standards carry it: **SPDX**, which is an international open standard (ISO/IEC 5962:2021) with document version 3.0 current (✅ spdx.dev/use/specifications, opened 2026-12-13), and **CycloneDX**, at specification version 1.7 released 2025-10-21, standardised as Ecma-424 and maintained under Ecma TC54, whose object model explicitly covers machine learning models as components alongside software, hardware and cryptographic assets (✅ cyclonedx.org/specification/overview, opened 2026-12-13).

That last detail is the one an agent platform needs: **the model is a component, not a service.** A BOM that lists the inference server's Python packages but not the weight artefact and its licence is a BOM of the wrong thing.

### 7.4 The supply-chain question when nothing can be pulled at runtime

In a connected estate, a missing dependency is resolved at deploy time by fetching it. In an air-gapped estate, a missing dependency is discovered at deploy time and resolved by a multi-day logistics cycle, which means the estate must be able to answer, before the change window opens, the question "is everything this change needs already inside the boundary?"

Four artefacts must be true for that answer to be yes, and each needs an owner who signs for it.

| Artefact class | Must be true before it crosses | Evidence | Signed by |
|---|---|---|---|
| **Weights** | Licence reviewed; digest and signature verified; eval baseline captured on arrival | Licence review note, digest record, baseline eval | Model owner plus legal |
| **Serving and runtime images** | Built from a pinned base; scanned against an up-to-date local vulnerability database; SBOM generated | Image digest, scan report, SBOM | Platform team |
| **Tool builds** | Reviewed as a service change; permission scope declared; audit hook demonstrated | Change record, permission matrix, sample audit record | Tool owner plus risk |
| **Datasets and eval fixtures** | Data classification clear; no data that may not move; versioned | Data-handling note, dataset version | Data owner |

**The supply-chain question is therefore not "can we get it" but "can we prove what we have".** An estate that can produce that table on demand is air-gapped and governed. An estate that cannot is air-gapped and guessing, and the guess will be tested by the first vulnerability disclosure that requires knowing whether a component is present.

---

## 8. State and Memory Without Managed Services

Every managed agent platform bundles four stateful services and hides them behind an endpoint with a retention setting. On-prem they become four databases, and the sentence that captures the whole section is this: **memory stops being a feature and becomes a database with a DBA problem.**

### 8.1 The four stores and the obligation each one creates

| Store | What it holds | The operational obligation it creates | The failure that surfaces first |
|---|---|---|---|
| **Vector store** | Embeddings of documents and past cases, plus the metadata that scopes retrieval | Index lifecycle: build, rebuild on embedding-model change, compaction, and a consistency check against the source of truth | Retrieval silently returns stale or wrong-scoped results after a re-index nobody validated |
| **Session store** | Conversation and run state, checkpoints, the working context of an in-flight task | Durability across restarts, and a retention policy that distinguishes in-flight from completed | A restart loses in-flight tasks; or completed sessions accumulate forever and become a discovery surface |
| **Work queue** | Pending agent tasks, retries, scheduled work | Backlog visibility, poison-message handling, and a drain procedure that the change window depends on | The queue becomes the outage: a retry storm fills it, and the drain time exceeds the window |
| **Trace backend** | Spans for runs, steps, tool calls and model calls, with timing and payload references | Storage sizing, retention, integrity, and queryability by auditor rather than by developer | The first audit request arrives and the retention period is shorter than the obligation |

The pattern across the right-hand column: **each store's failure is an operations failure that presents as a product failure.** Retrieval returns the wrong document and the agent looks stupid; the queue backs up and the agent looks slow; the trace expires and the agent looks unauditable.

### 8.2 Backup, restore and the drill

A backup that has never been restored is a hypothesis. The four stores have different restore semantics, and the difference matters more than the schedule:

- **The vector store can be rebuilt** from source documents plus the embedding model, at the cost of GPU time and a re-embedding run. That makes it the one store where a restore is genuinely optional - provided the embedding model version is pinned and available, which is a model-registry dependency rather than a database one.
- **The session store cannot be rebuilt.** In-flight state that is lost is work that the user must redo, and the agent has no memory of having done it.
- **The queue cannot be rebuilt** in any meaningful sense; it can only be drained, replayed from an upstream log, or abandoned with an explicit decision.
- **The trace backend is evidence and cannot be reconstructed after the fact.** If the trace is gone, the run did not happen, as far as any auditor is concerned.

**The drill that matters is the one that restores the trace backend and then answers an audit question from it**, because that exercises the two hardest properties at once: that the restore is complete enough to be evidence, and that the restored data is still queryable in the shape the auditor needs. Restoring a database and calling the backup valid is the on-prem equivalent of a green dashboard.

### 8.3 Retention is a policy decision with two directions

Retention has a pull in both directions and no default that satisfies both.

**Towards keeping:** an audit obligation to reconstruct what happened, for a period set by the estate's jurisdiction and the data class. Traces are the primary evidence (section 9). **Towards deleting:** data minimisation and privacy obligations, which mean that a conversation containing personal data should not live indefinitely in a store that nobody classified.

The resolution is per-store, per-data-class retention with an explicit disposition at the end - and the uncomfortable part is that **the trace and the session are usually in different regimes.** The trace may need to survive for years; the session content may need to be purged in weeks. That means the trace must reference payloads rather than embed them, or the retention decision for one becomes the retention decision for the other. This is the point where an agent platform starts needing a data architect rather than an ML engineer.

### 8.4 Tenancy and the information barrier

In a bank, memory is not neutral: it can carry information across a barrier that exists for a regulatory reason. An agent serving one desk must not retrieve another desk's cases, and the enforcement point is the retrieval layer's scoping, not the prompt's instruction.

Three properties are required and each is easy to lose. **Scope is applied at query time, not at write time** - a document written by a permitted process must still be invisible to an unauthorised reader. **Scope is enforced by the store**, not by the application, because an application-level filter is one code path away from a leak. And **scopes are reviewed** on the same cadence as access rights, because a tenancy model that nobody audits drifts into a flat namespace.

### 8.5 Index rebuild is a change-window event

The rebuild is the operation that ties section 8 back to section 4. Changing the embedding model - for a better one, or because the previous one is deprecated - invalidates the entire index and requires a re-embedding pass over the corpus. That pass is:

- **compute-hungry**, competing with inference for the same GPUs;
- **exclusive in effect**, because retrieval quality is wrong while the index is half-old and half-new;
- **a change in behaviour**, because a different embedding model retrieves different documents and therefore changes agent answers.

In other words it is a controlled change with a capacity cost, and it belongs in the same planning conversation as a model swap. Estates that treat re-indexing as routine maintenance discover that it is neither routine nor maintenance.

### 8.6 Schema migration and the versioned memory format

The last obligation is the least discussed: **the memory format will change.** Fields will be added for scope, for provenance, for retention class; the trace schema will gain span attributes as the observability conventions evolve; the session checkpoint format will change when the runtime changes. Each of those is a migration against data that is simultaneously live and evidence.

Two disciplines make it survivable. **Version the format explicitly**, so that a reader can tell which generation a record belongs to without guessing from its shape. And **never migrate evidence in place without a copy** - the trace that is being migrated is the record that proves what happened before the migration, and a failed migration that destroys it is unrecoverable in the audit sense even if the database is intact.

---

## 9. Governance, Audit and Residency

This is the one place where on-prem is genuinely, structurally ahead, and it is worth being precise about why - because the advantage is not "security" in the abstract.

### 9.1 The advantage: the record is complete because the data never left

In a cloud or hybrid design, the evidence of what an agent did is assembled from multiple parties: your platform's logs, the model vendor's request logs (if you have them, and if their retention matches yours), the tool provider's audit trail, and the network layer's records. The audit story is a reconciliation across organisations, each with its own clock and its own willingness to share.

On-prem, every one of those records is inside one boundary and under one retention policy. **The record is complete not because you are more diligent, but because there was nowhere else for the data to be.** That is a real and durable advantage, and it is the strongest honest argument for on-premise agent platforms.

### 9.2 What you owe in exchange

The advantage comes with five obligations that a managed platform was absorbing, and each has an artefact that satisfies it.

| Obligation | What it means concretely | Artefact that satisfies it | Signed by |
|---|---|---|---|
| **Evidence production** | Answering "what did the agent do, on whose authority, using which version" within a stated period, from the record rather than from recollection | A trace query that an auditor can run, plus a documented reconstruction procedure | Platform owner |
| **Log integrity** | The record cannot be silently altered; access to it is itself logged; deletion is a controlled act | Append-only storage, access logging on the audit store, separation of duties | Security and audit |
| **Retention** | A stated period per data class, honoured in practice, with a disposition at the end | Retention policy plus a tested expiry job, not a configuration screenshot | Data owner |
| **Access review** | Periodic attestation that each agent, tool and human still has the access it needs and nothing more | Access review evidence on a fixed cadence, with exceptions recorded | Risk |
| **Tool-version-to-answer linkage** | The record shows which tool version produced which part of the answer | The catalogue's audit hook (section 5.2), verified by sampling | Platform owner |

**The fifth obligation is the one unique to agents and the one most often missed.** Traditional systems can be audited from their code version; an agent's answer is produced by a model, a prompt and a set of tool versions, and only the first two are usually recorded. Without tool-version linkage, the estate can prove which model answered and not what data it read - which is precisely the question a supervisor asks.

### 9.3 The residency obligation, described structurally

Residency is usually discussed as "where the data sits". That is the least interesting half. **The load-bearing question is which processors can reach the data**, because a copy that sits in the right country but is readable by a support engineer in another one has not been kept in residence in any meaningful sense. On-prem collapses the processor list to the people you employ and the systems you operate - which is exactly why it is attractive, and exactly why it must be documented rather than assumed.

Record-keeping obligations take a recognisable shape across jurisdictions: the estate must be able to reconstruct, within a stated period, what was done, by whom, on whose authority, using which system version, and to produce that reconstruction in a durable and tamper-evident form. This guide describes that shape rather than citing a specific instrument, because the applicable regime depends on the estate's jurisdiction and licensing, and because a citation that could not be verified this pass would be worse than none - section 14 records the attempt and its outcome.

The design consequence is the same either way. **If the obligation is "reconstruct what was done using which version", then the model version and the tool version are not telemetry - they are the record.** That single sentence reclassifies a large part of what most teams treat as debugging output, and it is the reason sections 5, 6 and 9 are the same argument told three ways.

### 9.4 The evidence pack

When an auditor or supervisor asks a question, the estate either has an answer or it has an excuse. The difference is whether the artefacts behind the answer were designed in or retrofitted. The table is deliberately phrased as the questions, because that is the form in which the requirement actually arrives.

| The question asked | Where the answer comes from | What makes it credible | The common gap |
|---|---|---|---|
| "What did this agent do on 14 November?" | Trace, filtered by run identifier and time | Completeness: every step and every tool call present, not sampled | Sampling configured for cost, not for evidence |
| "On whose authority?" | The approval record plus the agent identity in the trace | The human or role is named, and the delegation is documented | The trace shows the agent, and the agent's authority is "a service account" |
| "Using which model?" | Model artefact identity stamped per call | An immutable artefact identifier, not an alias | The alias was repointed and the record still shows the alias |
| "Reading which data, with which tool version?" | The catalogue's audit hook | Tool version per call, with the arguments classed rather than quoted | The tool name is logged and the version is not |
| "Was that permitted at the time?" | The permission matrix as it stood on that date | Versioned policy, effective-dated | The policy was edited in place and history is unavailable |
| "Can you prove the record was not altered?" | Append-only storage plus access logs on the audit store | Separation of duties between the platform team and the audit function | The platform team can write to the audit store |

**The sixth row is the one that decides whether the other five count.** A record that the operators of the system can edit is a log; a record they cannot edit is evidence. On-prem makes this easier to achieve - the boundary is yours - and easier to get wrong, because the same team usually has root on both the agent platform and the audit store.

### 9.5 Where on-prem is not ahead

Two honest limits. **On-prem does not make the model more explainable** - the trace shows what was called, not why the weights produced that token. And **on-prem does not remove the third-party problem**: open weights arrive with licences, the serving stack arrives with dependencies, and the estate still has suppliers whose behaviour it must assess and record. The advantage is over the *data path*, not over the *supply chain*.

---

## 10. The Sizing and Staging Question

The question everyone asks first is "how many GPUs". It is the wrong first question, and the reason is that on-prem the hardware decision and the programme decision are the same decision.

### 10.1 The staging problem

In a cloud design, a staging environment is a console command: spin up a copy, test, tear it down, pay for the hours. On-prem, **an environment is capital**. It is a set of GPUs that exists whether or not it is being used, occupying rack space and a support contract, and it cannot be created for a fortnight and then deleted.

Three consequences follow, and they are all about honesty rather than technology.

**You cannot have as many environments as you want.** The minimum viable set for a governed estate is an evaluation environment (where model candidates are scored against fixed datasets), a pre-production environment (where the promoted candidate is exercised against integrated tools with production-like data shapes), and production. Whether the first two share a GPU pool is a scheduling decision with a real cost: sharing means the evaluation run competes with pre-production testing, and both compete with the change window.

**Staging is where the tool catalogue is exercised, and the catalogue is the expensive part.** A pre-production environment that has production's model but a toy tool set tests nothing that matters, because the failures this guide has catalogued are tool and cadence failures. Staging must therefore include the real gateway, the real permission model and at least the write-capable tools, in a state where a mistake is survivable.

**Time-slicing is a legitimate answer, priced honestly.** One GPU pool scheduled across evaluation, pre-production and production windows is a defensible design for a small estate - provided the schedule is a real schedule with a queue, not an aspiration, and provided the change window arithmetic from section 4.4 is done against the shared pool rather than the dedicated one.

### 10.2 What "pilot" means when the hardware is the pilot

A cloud pilot is a decision made cheaply and reversed cheaply. An on-prem pilot is a **capacity commitment with a use case attached**, and it should be scoped as the smallest estate that can prove the conjunction rather than the smallest estate that can host a model.

The distinction is concrete. A pilot that hosts a model and a chat interface proves the serving layer works - which nobody doubted. A pilot that proves the conjunction must host a model, a gateway, a sandbox, a pinned tool catalogue with at least one write-capable tool behind an approval, a trace backend retained long enough to answer a question, and an eval harness that scored the model before it went live. That is a smaller estate than production and a much larger scope than a demo, and the honest pilot plan says so at the start rather than discovering it at the integration milestone.

### 10.3 When a small estate is the right answer

A deliberately small estate is the correct design in more cases than vendors will tell you, and the conditions are recognisable:

| Condition | Why it argues for small |
|---|---|
| A bounded tool catalogue - a handful of systems, mostly read-only | The capability ceiling is governance-bound, so extra GPUs buy nothing |
| Modest concurrency - a workflow tool for a specialist team, not a customer-facing assistant | The queueing arithmetic is comfortable, and burstiness is absorbed by scheduling |
| A residency requirement that is genuinely absolute | The constraint, not the workload, is the reason for on-prem; size to the requirement |
| One or two well-understood workflows with stable prompts | Change cadence is low, so the release peak is small |
| An estate that can be patched by a team that also runs everything else | Operational simplicity is worth more than headroom |

The inverse conditions - a broad catalogue, high concurrency, frequent model changes, multiple business lines - argue for a larger estate *and* for a platform team, and the failure mode of ignoring that is not under-capacity but ungovernability: a large estate with a small team becomes an estate where nothing is patched, nothing is evaluated and nothing is retired.

### 10.4 Buy one rack and be honest about it

The argument, stated plainly: **a small estate with a declared ceiling is a better platform than a large estate nobody can operate.**

A declared ceiling means the estate publishes what it will and will not support - how many concurrent tasks, which tool classes, how often it will evaluate a model upgrade, and what happens when a request exceeds the envelope. That publication is what converts an installation into a platform: teams can plan against it, the business can make a build-versus-buy decision per use case, and the platform team can say no without improvising.

The alternative - a large estate sized for a demand forecast that has not arrived - produces the worst outcome in this guide: GPUs that are idle enough to look wasteful and busy enough to make every change a negotiation, a catalogue that grew faster than it could be reviewed, and a model that has not been re-evaluated since the week it was installed. **Buy one rack, declare the ceiling, instrument the queue, and let the second rack be justified by a measurement rather than by a forecast.**

### 10.5 The sizing conversation, in order

Sizing conversations go wrong when they start with hardware. They go right when they start with the constraint and end with the arithmetic. The order below is the one that produces a defensible answer.

1. **What is the residency or connectivity constraint, stated exactly?** If the answer is "no data leaves", the estate is on-prem regardless of cost. If the answer is "we would prefer it", the decision is a different one and should be judged on its merits.
2. **How many concurrent tasks must the estate support at peak, and what latency budget do they have?** This gives `K` and `W` - two numbers the business can actually state, unlike a token rate.
3. **How many model calls does a typical task generate?** This is `C`, and it must be measured from a prototype rather than estimated from a design document, because designs undercount re-planning.
4. **What is the average tokens per call, and how long is the shared prefix?** This gives `t` and the prefix-caching opportunity, which is the difference between an affordable estate and an over-provisioned one.
5. **What does the release peak look like?** A canary or a rolling restart reduces `R_available`, so the estate must be sized for the peak with a version in transition, not the steady state.
6. **How long is the change window, and what backlog must drain inside it?** This is the constraint from section 4.4, and it often binds before the concurrency requirement does.
7. **Which environments share the pool, and on what schedule?** Evaluation and pre-production consume the same GPUs; the schedule is part of the capacity answer, not a downstream detail.
8. **What is the declared ceiling?** The number the platform will publish, beyond which requests are queued or refused - because a ceiling stated in advance is a design, and a ceiling discovered in production is an incident.

**Only after step eight does the question "how many GPUs" have a defensible answer**, and the answer is an output of the arithmetic rather than an input to it. That ordering is the whole of this section: the constraint first, the numbers the business owns second, the hardware last.

---

## 11. Failure Modes

Six failure modes recur often enough to be treated as a checklist, plus a seventh that is honest rather than common. The third column is the point of the table: every one of them is a constraint the cloud had been absorbing on the estate's behalf.

| # | Failure mode | Symptom | Cause | The constraint the cloud had been absorbing |
|---|---|---|---|---|
| **i** | **A cloud-egress architecture forced on-prem** | Everything works in the integration environment and stalls in production; the runbook has steps that presuppose a service nobody installed | The design assumed managed state, a hosted trace sink and a vendor connector catalogue, and the egress was removed without replacing them | The vendor's operational surface: state, telemetry and connectors as endpoints rather than as systems |
| **ii** | **A tool catalogue that grows faster than its approvals** | Delivery teams ship agents with fewer tools than designed; "temporary" scripts and broad service accounts appear in production | Catalogue intake is resourced as a project task rather than a standing function, with one process for all risk tiers | The vendor's catalogue expansion, which happened without a meeting and without the estate noticing |
| **iii** | **A GPU pool sized for batch inference serving agent workloads** | Average latency looks acceptable; p95 is terrible; tasks time out at peak and the queue does not drain inside the window | Capacity was derived from a request-per-second figure that assumed one model call per request | Elastic capacity, which absorbed the difference between mean and peak without anyone pricing it |
| **iv** | **A model frozen so long the estate cannot use its own improvements** | Nobody can say when the model was last evaluated; the business case has quietly stopped being true; shadow pilots appear in business units | The eval bar and the change window together made a swap unaffordable, so no swap was scheduled | The vendor's periodic upgrade, which arrived as an unrequested improvement rather than a project |
| **v** | **An air-gap that is real for the model and fictional for the dependencies** | The model transfer was rehearsed; the deploy fails on a package; or an internal mirror turns out to proxy an external index | Air-gap planning covered weights and images but not transitive dependencies, offline vulnerability databases or tool builds | The package index, which resolved whatever was missing at the moment it was needed |
| **vi** | **An audit trail that records the agent's output but not which tool version answered** | The estate can prove which model produced an answer and cannot prove what data it read | The catalogue's version and audit-hook fields were treated as documentation rather than as enforcement | The vendor's connector versioning, which stamped the integration identity on every call |
| **vii** | **An eval harness that only runs on the vendor's cloud** | The harness exists, the datasets exist, and the harness cannot be executed inside the boundary; releases are gated on demos | The eval surface was bought as part of a platform whose execution environment did not come with it | The eval service, which ran wherever the vendor ran it and required no local capacity |

**The seventh is the one teams are most surprised by**, because evaluation is the last thing anyone thinks of as infrastructure. It is also the one that converts every other failure into a permanent condition: without a harness inside the boundary, a model cannot be re-evaluated, a tool change cannot be regression-tested, and the estate's only remaining quality instrument is anecdote.

**The common structure.** Each row is a place where a constraint existed in the cloud and was invisible because a vendor was holding it. Removing the egress does not remove the constraint; it transfers it, along with the obligation to notice it. That is why the failure modes cluster around permission, capacity and cadence rather than around model quality - the model was never the thing being absorbed.

### 11.1 The early signal for each failure

Every failure in the table above is detectable weeks before it becomes an incident, and the signal is always in an operational number rather than in a quality score.

| Failure | Earliest observable signal | The instrument that shows it |
|---|---|---|
| i. Cloud-egress design forced on-prem | The integration environment needs a service that production does not have | An environment inventory diff taken before go-live |
| ii. Catalogue outpacing approvals | Median age of an open tool request rises while the catalogue's size is flat | Intake queue age, reported weekly, not request count |
| iii. GPU pool sized for batch | Queue wait grows while GPU utilisation looks healthy | Queue depth and wait time per call, not utilisation |
| iv. Model frozen | Time since last regression eval exceeds the stated cadence | A single date per model artefact, reported to the platform's owner |
| v. Air-gap fictional for dependencies | Deploy failures cluster on artefacts nobody listed as in scope | Failed-deploy causes, categorised as "not staged" versus "broken" |
| vi. Audit trail without tool version | The audit record passes review until someone asks a data-provenance question | A sample audit reconstruction performed quarterly |
| vii. Eval harness only on the vendor's cloud | Release decisions cite demos and anecdotes | The count of releases gated on an eval score versus the count of releases |

**The pattern is that all seven instruments are cheap and none of them is a model metric.** They are queue ages, deploy causes, dates and sample reconstructions. This is the practical meaning of the thesis: on-prem the estate is governed by operations data, and a platform team that instruments only quality will not see the failure that is coming.

---

## 12. The Cymbal Bank Worked Example

**This section is illustrative.** Cymbal Bank is a fictional institution used throughout this repository as a design-fiction frame; the scenario below is a constructed composite, not a description of any real organisation, and no figure in it is a measurement.

### 12.1 The design that was carried over

Cymbal Bank's trade-finance operations group built a document-checking agent on a cloud agent platform. The agent read incoming shipping and credit documents, cross-checked them against a case record, flagged discrepancies and drafted an exception note for a human to approve. Its design was conventional and good: fourteen tools (twelve read-only lookups against reference data and case systems, two write-capable - raising an exception and notifying a counterparty), a tool gateway for permissions, a trace per run, and an eval set of a few hundred historical cases with a human-labelled expected outcome.

Then the residency decision landed: the documents could not leave the estate, and neither could the derived case summaries. The group was told to rebuild the same design inside the data centre, with no egress. The instruction was framed as a hosting change.

### 12.2 What broke, and what did not

**Model quality was not the problem.** The serving layer was the easiest part of the programme: an open-weight model was approved, served on the estate's small GPU pool, and scored against the historical eval set. The score was acceptable to the business. The team's instinct - that the hard part would be finding a model good enough to run locally - was wrong, and it was wrong in a way that cost them the schedule, because it consumed the attention that the other two constraints needed.

**The tool catalogue was the constraint that broke it.** Fourteen tools, each of which had been a connector in the cloud, became fourteen reviews. Each needed an owner, a declared permission scope, a data classification, an audit hook and a change record. The review forum met fortnightly and could clear a small number of tools per session when the evidence was complete, and the write-capable two needed a separate risk sign-off with a segregation-of-duties opinion attached. The arithmetic was unforgiving: the agent needed all fourteen tools to do the job it had been designed for, and the group could not get them all approved inside the delivery quarter. Delivery re-planned around approvals rather than around engineering, and the agent shipped in phases that did not match its design.

The second-order effect was worse than the delay. Because the catalogue was slow, teams under pressure built **temporary direct reads** - a script with a service account, no gateway, no audit hook - to unblock a pilot. Six weeks later the estate had an inventory problem: a catalogue that described the governed path and a production reality that partly bypassed it.

**The change window was the constraint that broke the second thing.** The first model upgrade - a newer open-weight model with better handling of long documents - needed a drain, a warm-up, a soak and a rollback rehearsal. The estate's monthly window was a few hours long. The eval run alone did not fit; the rollback rehearsal needed a second window. One model swap therefore consumed two change windows, which in practice meant a quarter of the change calendar for a single artefact - and that made the freeze in failure mode iv almost inevitable, because the next swap had to compete with every other change in the estate for the same scarce slot.

### 12.3 What Cymbal Bank changed

Four changes, none of them technological.

**Tiered catalogue review.** Read-only tools against reference data moved to a fast lane with automated evidence collection and a named approver; write-capable tools kept the full forum and the risk sign-off. The catalogue became a product with a published intake commitment rather than a queue. Throughput improved because the process stopped treating a lookup and a payment instruction as the same class of decision.

**A standing evaluation environment.** A dedicated slice of the GPU pool, on a schedule, for the eval harness - including the judge model, which itself had to be served and approved inside the boundary. This is the change that made everything else possible: without a harness the estate could not measure a swap, and without a measurement the change board had nothing to approve.

**A model cadence commitment.** A stated intention to evaluate an upgrade twice a year, with a named owner, a threshold and a reserved window. The commitment is what prevents freeze; the reservation is what prevents the window being consumed by whatever is loudest that month.

**Tool-version linkage in the trace.** The gateway stamped the tool version on every call, and the audit record was changed to answer "which version of this tool produced this part of the answer". The bank discovered this requirement during an internal review rather than after an incident, which is the cheapest way to discover it.

### 12.4 What a different starting point would have changed

Three counterfactuals are worth stating, because each isolates one constraint and shows that the outcome was not inevitable.

**If the tool catalogue had been designed with the agent, not after it.** The fourteen tools were enumerated in the cloud by looking at what the platform offered. Had they been enumerated from the business process - which checks are actually required to clear a document, in what order, with which evidence - the count would probably have been smaller, and the read-only majority would have been visible as a fast-lane candidate from day one. The catalogue would still have been the constraint; it would have been a smaller one.

**If the change window had been planned as a capacity question.** The monthly window was a legacy artefact sized for application releases. Had the estate computed `drain + warm-up + soak + rollback rehearsal` against the model-swap requirement at design time, the answer would have been "this window cannot host a model change", and the platform team would have had that argument before the first swap rather than during it.

**If the eval environment had existed before the first model candidate.** This is the counterfactual with the largest effect and the smallest cost. With a harness in place, the first swap could have been proposed with evidence rather than with a demo, and the change board's decision would have been about a score rather than about trust - which is the difference between a governance process that can say yes and one that can only say later.

### 12.5 The lesson, and the amended thesis

The lesson is not that Cymbal Bank chose the wrong model, or that on-prem was the wrong decision. **The lesson is that the constraint which broke the programme was one the cloud had been absorbing silently: the throughput of permission.** In the cloud, the catalogue expanded without a meeting, the connector version was stamped without an audit design, and the model moved without a change board. Removed to a data centre, all three became internal queues with the same people, the same calendar and no additional capacity.

The thesis, amended by the worked example, reads:

> **An on-premise agent platform is not a cloud agent platform with the network cable removed. Removing the egress removes the tool catalogue, the managed state and the managed model, and leaves you owning three problems the cloud silently solved: what the agent can reach, what it remembers, and which model it is permitted to use this quarter. The worked example shows where that ownership lands first: not in the weights, but in the review that admits a tool and the window that admits a change - which is why, in a data centre, the scarce resources are not tokens but GPUs, vetted tools and change windows, and the architecture is the set of decisions that makes those three constraints explicit.**

---

## 13. The Claims Audit

Every external claim in this guide, with the mark it carries, the source that was actually opened this pass, and the kind of source it is. Convention: **✅** verified this pass against a primary source that was opened; **⚠** flagged - reported, single-sourced, or an inference from a primary source rather than a statement in it; **❌** refuted or not found. Nothing is marked ✅ that was not opened. All checks were performed on 2026-12-13.

| # | Claim | Mark | Source (opened this pass) | Date | Kind |
|---|---|---|---|---|---|
| 1 | MCP version identifiers are `YYYY-MM-DD` strings indicating the last date of backwards-incompatible change; revisions are marked Draft, Current or Final | ✅ | modelcontextprotocol.io/specification/versioning | 2026-12-13 | Published standard |
| 2 | The current MCP protocol version is 2026-07-28 | ✅ | modelcontextprotocol.io/specification/versioning | 2026-12-13 | Published standard |
| 3 | Deprecated MCP features remain in the specification at least twelve months, or ninety days under the expedited-removal exception, before becoming eligible for removal | ✅ | modelcontextprotocol.io/specification/versioning | 2026-12-13 | Published standard |
| 4 | MCP tools are model-controlled; discovery is `tools/list`, invocation is `tools/call`; a tool carries `name`, optional `title`, `description`, `inputSchema` and optional `outputSchema` | ✅ | modelcontextprotocol.io/specification/2025-06-18/server/tools | 2026-12-13 | Published standard |
| 5 | Clients MUST treat tool annotations as untrusted unless they come from trusted servers | ✅ | modelcontextprotocol.io/specification/2025-06-18/server/tools | 2026-12-13 | Published standard |
| 6 | MCP requires servers to validate tool inputs, implement access controls, rate-limit invocations and sanitize outputs; clients SHOULD log tool usage for audit purposes | ✅ | modelcontextprotocol.io/specification/2025-06-18/server/tools | 2026-12-13 | Published standard |
| 7 | MCP defines two transports - stdio and Streamable HTTP; Streamable HTTP replaces the HTTP+SSE transport from the 2024-11-05 revision; the protocol version travels in the `MCP-Protocol-Version` header, and an absent header leads the server to assume 2025-03-26 | ✅ | modelcontextprotocol.io/specification/2025-06-18/basic/transports | 2026-12-13 | Published standard |
| 8 | Streamable HTTP supports sessions via an `Mcp-Session-Id` header; a server may terminate a session, after which it MUST answer with 404 | ✅ | modelcontextprotocol.io/specification/2025-06-18/basic/transports | 2026-12-13 | Published standard |
| 9 | Earlier MCP revisions include 2024-11-05 and 2025-03-26, and the handshake-based line runs through 2025-11-25 | ✅ | modelcontextprotocol.io/specification/versioning and .../2025-06-18/basic/transports | 2026-12-13 | Published standard |
| 10 | KServe describes itself as an open-source standard for self-hosted AI inference on Kubernetes, exposing an `InferenceService` custom resource with autoscaling, health checking, OpenAI-protocol support and scale-to-zero | ✅ | kserve.github.io/website/ | 2026-12-13 | Vendor documentation |
| 11 | KServe's site carries a banner stating KServe has joined CNCF, linking a CNCF blog post dated 11 November 2025 | ⚠ (banner seen; the linked post was not opened) | kserve.github.io/website/ | 2026-12-13 | Vendor documentation |
| 12 | vLLM describes itself as an inference and serving engine with a drop-in OpenAI-compatible API, PagedAttention for KV-cache management and continuous batching | ✅ | vllm.ai | 2026-12-13 | Vendor documentation |
| 13 | Ray Serve is framework-agnostic, supports multi-model composition and fractional GPU allocation, and runs wherever Ray runs including on-premise | ✅ | docs.ray.io/en/latest/serve/index.html | 2026-12-13 | Vendor documentation |
| 14 | Kubernetes is a portable, extensible platform for declarative configuration and automation with self-healing and automated rollouts and rollbacks, and explicitly "is not a traditional, all-inclusive PaaS"; it does not provide middleware, message buses, databases or cluster storage as built-in services | ✅ | kubernetes.io/docs/concepts/overview (page last modified 2026-05-30) | 2026-12-13 | Vendor documentation |
| 15 | Temporal workflows survive infrastructure failure; each execution records an Event History that is the complete ordered log; on replay, recorded activity results are reused rather than recomputed; LLM invocations are named as an activity | ✅ | docs.temporal.io/workflows | 2026-12-13 | Vendor documentation |
| 16 | OpenTelemetry's GenAI semantic conventions have moved to a dedicated repository and include agent-span and MCP-specific conventions | ✅ | opentelemetry.io/docs/specs/semconv/gen-ai | 2026-12-13 | Published standard |
| 17 | CISA published "2026 Minimum Elements for a Software Bill of Materials" on 29 July 2026, joint guidance with the NSA, FBI and international partners, replacing the NTIA 2021 minimum elements; it notes that AI software may require additional elements | ✅ | cisa.gov/resources-tools/resources/2026-minimum-elements-software-bill-materials-sbom | 2026-12-13 | Published standard |
| 18 | An SBOM is a nested inventory of software components; the concept advanced through the NTIA multistakeholder process; VEX is the related attestation of exploitability | ✅ | cisa.gov/sbom | 2026-12-13 | Published standard |
| 19 | SPDX is an international open standard, ISO/IEC 5962:2021, with document version 3.0 current | ✅ | spdx.dev/use/specifications/ | 2026-12-13 | Published standard |
| 20 | CycloneDX specification version 1.7 was released 2025-10-21, is standardised as Ecma-424 and maintained under Ecma TC54 | ✅ | cyclonedx.org/specification/overview/ | 2026-12-13 | Published standard |
| 21 | The CycloneDX object model represents machine learning models as components alongside software, hardware and cryptographic assets, with dependencies, services and vulnerabilities in the same graph | ✅ | cyclonedx.org/specification/overview/ | 2026-12-13 | Published standard |
| 22 | ai_agent_platform_selection_guide.md is 710 lines with 8 on-prem, 8 air-gap, 38 self-host and 29 MCP line matches | ✅ | grep -ciE over the repository, 2026-12-13 | 2026-12-13 | Measurement |
| 23 | enterprise_agentic_platform_architecture_guide.md is 833 lines with 2 on-prem, 0 air-gap, 8 self-host and 21 MCP line matches | ✅ | grep -ciE over the repository, 2026-12-13 | 2026-12-13 | Measurement |
| 24 | The architecture guide's section 7, "Deployment and Operations", occupies 62 lines of an 833-line guide | ✅ | awk line-span measurement over the repository, 2026-12-13 | 2026-12-13 | Measurement |
| 25 | on_prem_llm_deployment_guide.md is 1061 lines with 81 on-prem, 7 air-gap, 5 self-host, 0 MCP and 8 agent line matches; its section 18 stages images, weights, dependencies, offline vulnerability databases and SBOMs | ✅ | grep and read over the repository, 2026-12-13 | 2026-12-13 | Measurement |
| 26 | A model swap requires a drain, a warm-up period, a soak and a rollback rehearsal, and therefore consumes far more than its deployment time inside a change window | ⚠ (derived from the queueing argument in section 4; no published source states it for agent estates) | Inference from section 4.3-4.4 | 2026-12-13 | Inference |
| 27 | An agent task generating many sequential model calls multiplies GPU demand relative to a single-shot workload at equal request counts | ⚠ (arithmetically necessary from the symbolic model; no vendor publishes a measured multiplier) | Derivation in section 4.3 | 2026-12-13 | Inference |
| 28 | No vendor publishes GPU sizing guidance for multi-call agentic workloads | ❌ not found | Searches returned nothing citable; see section 14 | 2026-12-13 | Inference |
| 29 | Every MCP request declares the protocol version it uses and the server accepts or rejects each request independently; the 2025-06-18 revision also carried the version in an `MCP-Protocol-Version` header on Streamable HTTP | ✅ | modelcontextprotocol.io/specification/versioning and .../2025-06-18/basic/transports | 2026-12-13 | Published standard |

---

## 14. What Could Not Be Verified

Six gaps are substantive, and two are tool limitations. They are recorded rather than papered over, and the text above is written so that no argument depends on any of them.

**1. No public, citable figure for enterprise on-premise agent platform adoption.** There is no survey or registry that counts estates running agents inside a private boundary, and the vendor adoption pages that exist describe customers of a product rather than a population. Any adoption percentage in this space would be either a vendor's marketing claim or a consultant's estimate with no sampling frame. The guide therefore makes no adoption claim at all, and the argument rests on structural properties (what disappears when the egress goes) rather than on how many organisations have done it.

**2. No vendor-published GPU sizing guidance for agentic, multi-call workloads.** Serving documentation - vLLM, KServe, Ray Serve - is written for chat and batch patterns, where the unit of demand is a request. None of the primary sources opened this pass published guidance for a workload whose demand is `calls per task x concurrent tasks`, which is the arithmetic in section 4.3. That arithmetic is derived here symbolically and left without constants, deliberately: inserting a constant would be inventing a measurement.

**3. MCP gateway products' on-prem feature parity is undocumented.** The specification pages opened this pass define clients, servers and two transports, and describe no gateway role - an absence rather than a documented exclusion, and therefore an inference (⚠). So "MCP gateway" is an architectural position rather than a standardised component, and no vendor documentation opened this pass stated which gateway features work in a disconnected estate - particularly whether tool discovery, version pinning and per-tool authorisation survive without a control plane that expects connectivity. Section 3.3 therefore specifies what the gateway must do rather than what any product does.

**4. The actual approval throughput of a bank change board.** The worked example in section 12 depends on the proposition that permission throughput, not engineering throughput, is the binding constraint. That proposition is structurally sound and cannot be evidenced: change-board throughput is internal, unpublished, and varies by institution and by risk tier. The guide states the mechanism and refuses to put a number on it - the number in a real estate is measured, not cited.

**5. No public benchmark for agent evaluation harnesses in air-gapped estates.** There are benchmarks for agent capability and there is documentation for evaluation frameworks, but nothing opened this pass measured whether an eval harness can be operated entirely inside a disconnected boundary - including the judge model, which is itself a served model requiring approval. This is why section 3.7 describes the harness as four components the estate must own rather than pointing at a product.

**6. The applicable record-keeping instrument for a given estate.** Section 9.3 describes the obligation structurally (reconstruct what was done, by whom, on whose authority, using which system version, in a durable and tamper-evident form) rather than citing a specific rule. An attempt to read a primary rule text from a securities regulator's site returned no extractable content this pass, and citing a regime from memory would risk asserting a requirement that does not say what the guide claims. The structural description is deliberate and is flagged as such in the text.

**7. Tool limitation: `docs.vllm.ai` could not be read.** Both `docs.vllm.ai/en/latest/` and `docs.vllm.ai/en/stable/` failed extraction this pass, so vLLM claims in section 3.1 rest on the project's own front page (vllm.ai), which is vendor documentation rather than the reference manual. The claims made are the ones the front page states (OpenAI-compatible API, PagedAttention, continuous batching) and nothing deeper.

**8. Tool limitation: a securities regulator's rule page could not be read.** The specific record-keeping rule page attempted returned no extractable content. This is recorded here rather than converted into an invented citation; the effect on the guide is the structural treatment in section 9.3.

---

## 15. The Glossary and Cross-References

### 15.1 Glossary

| Term | Definition |
|---|---|
| **Egress** | Any outbound path from the estate to a service the estate does not operate; removing it removes capability, not just a route |
| **Air-gap** | An estate with no outbound path at all, including no proxied one; every artefact arrives by staged transfer |
| **Agent runtime** | The service that executes agent loops: scheduling, retries, timeouts, checkpointing, lifecycle and budget enforcement |
| **Tool catalogue** | The governed inventory of agent-callable tools, each with owner, version, approval scope and audit hook |
| **MCP** | Model Context Protocol - a revisioned open specification for connecting models to tools and data, using JSON-RPC over stdio or Streamable HTTP |
| **MCP gateway** | The enforcement point between runtimes and MCP servers: authentication, authorisation, allow-listing, quota and audit |
| **MCP server** | A process exposing tools, resources or prompts to a client over an MCP transport |
| **Tool version pinning** | Binding an agent to an immutable artefact identity (a digest) rather than a floating label, so behaviour is reproducible |
| **Sandbox** | The isolated environment in which agent-generated code or untrusted tool output executes, with its own image supply chain and lifecycle |
| **Change window** | The scheduled, approved interval in which production may be altered; the real queue that all other queues drain into |
| **Change cadence** | The intended frequency of each class of change - prompt, tool, model - stated in advance with an owner and a gate |
| **Controlled change** | A change requiring validation, regression evaluation, sign-off and a rehearsed rollback before promotion |
| **Regression evaluation** | Scoring a candidate artefact against an incumbent on a fixed dataset with a recorded threshold |
| **KV cache** | The stored key and value tensors for a sequence; its size grows with layers, heads, head dimension, sequence length and batch |
| **Prefix caching** | Reusing the KV state of a shared prompt prefix across calls, which makes multi-call agent workloads affordable |
| **Calls per task** | The number of model calls a single agent task generates; the multiplier that capacity plans usually omit |
| **Queue drain time** | Backlog divided by the available service rate; the dominant term in a change window's arithmetic |
| **SBOM** | Software bill of materials - a nested inventory of components; CISA's 2026 minimum elements are the current baseline |
| **SPDX** | An SBOM format and international standard, ISO/IEC 5962:2021 |
| **CycloneDX** | An SBOM and supply-chain object model, Ecma-424, whose components include machine learning models |
| **Trace** | The recorded span hierarchy of a run: agent, step, tool call, model call, with timing and identifiers |
| **Evidence** | A trace or log treated as a reconstructible record of what happened, rather than as debugging output |
| **Residency** | The constraint that data remains within a jurisdiction and is reachable only by permitted processors |
| **Tool-version-to-answer linkage** | The property that an audit record shows which tool version produced which part of an answer |
| **Shadow integration** | A tool path that reaches production without a catalogue entry, permission model or audit hook |

### 15.2 Cross-references

Paths are relative to `technology/ai_llm/`.

| Guide | Relationship to this guide | Cross-referenced from |
|---|---|---|
| [ai_agent_platform_selection_guide.md](ai_agent_platform_selection_guide.md) | The selection playbook: landscape, categories, weighted scoring, decision matrix, selection pitfalls. **This guide assumes its output** and does not repeat the comparison; self-hosting appears there as a scored criterion, and here as an architecture | Sections 1.3, 1.5 |
| [enterprise_agentic_platform_architecture_guide.md](enterprise_agentic_platform_architecture_guide.md) | The layered reference architecture: vision, layers, patterns, components, NFRs, integration. **This guide takes its layer model as given** and asks what each layer becomes without egress; its section 7 (62 lines) is the thin predecessor of sections 4 to 9 here | Sections 1.3, 1.5, 3 |
| [../on_prem_llm_deployment_guide.md](../on_prem_llm_deployment_guide.md) | On-prem model serving: hardware, GPU selection, memory bandwidth, quantization, the serving stack, air-gapped weight transfer. **The serving layer is delegated to it entirely** - sections 3-5, 13 and 18 are the specific references, and this guide never re-teaches them | Sections 1.5, 3.1, 7 |
| [enterprise_ai_platforms_guide.md](enterprise_ai_platforms_guide.md) | The vendor and hyperscaler platform survey - the buy-side catalogue of what a managed agent platform includes. Useful for pricing the four losses in section 2 against what a purchased platform actually bundles | Section 2 (context for the four losses) |
| [../nutanix_enterprise_ai_vs_openshift_ai_guide.md](../nutanix_enterprise_ai_vs_openshift_ai_guide.md) | The infrastructure-platform comparison: turnkey AI infrastructure versus Kubernetes-native MLOps. **The substrate decision underneath this guide** - which platform hosts the estate that sections 3 and 10 assume | Sections 3, 10 |
| [../servicenow_agentic_platform_guide.md](../servicenow_agentic_platform_guide.md) | A worked case of the tool-catalogue problem in a specific system of record: skills, the agent layer, the MCP path in both directions, and the controls consequence of letting an agent write. **The clearest real instance of section 5's argument** | Sections 5, 9 |

**Reading paths.** An architect deciding whether to build or buy should read sections 1, 2 and 10, then the selection guide. An engineer building the estate should read 3, 4, 7 and 8. A platform owner who has inherited one should read 5, 6, 9 and 11 - those four are the ones that determine whether the estate can be governed, and they contain no model content at all. A risk or audit reader can start at section 9 and work backwards to 5, because the evidence argument only makes sense once the catalogue is understood as the thing that produces the evidence.

### 15.3 Closing summary

The guide has argued one thing in sixteen parts: that the egress was hiding three problems, not one. Selection, architecture and model serving are each well served by an existing guide, and each of them assumes a platform whose tools, state and model endpoint live somewhere else. Remove that somewhere else and the estate inherits a tool catalogue it must govern, a set of stateful services it must operate, and a model it must approve, pin and re-evaluate on a schedule it can defend. The technical work is real but familiar; the governing work is what breaks programmes, because permission throughput and change-window capacity are internal, unglamorous, and invisible in every cloud reference design. The estates that succeed are the ones that treat the catalogue as a product, the change window as a scheduling constraint, the trace as evidence, and the model as a versioned artefact rather than an ambient capability. Everything else in this guide follows from those four decisions.

---

## 16. The Close: What the Egress Was Hiding

The thesis at the start of this guide was that **an on-premise agent platform is not a cloud agent platform with the network cable removed. Removing the egress removes the tool catalogue, the managed state and the managed model, and leaves you owning three problems the cloud silently solved: what the agent can reach, what it remembers, and which model it is permitted to use this quarter.** Sixteen sections later the claim survives contact with the material, with one amendment: the three problems are not equally hard, and the hardest is the one that looks least like engineering. What an agent may reach is a governance question answered by a review forum; what it remembers is a database problem with a retention policy; which model it may use this quarter is a change-management problem with an evaluation gate. The GPU arithmetic sits underneath all three, unglamorous and decisive.

That is why the sharpening sentence is not decoration. **In a data centre the scarce resources are not tokens but GPUs, vetted tools and change windows** - and an architecture that does not make those three explicit is a cloud design with a rack in front of it. The estates that get this right do not have better models. They have a catalogue that grows at a rate they resourced, a window they can drain inside, and an audit record that can name the tool version behind an answer.

**An on-premise agent platform is defined less by what it runs than by what it cannot reach -- and in a data centre the scarce resources are not tokens but GPUs, vetted tools and change windows.**

---

*Part of the jackliusr/research series - Technology/AI-LLM Domain - Author: Jack Liu Shurui, Solution Architect*
