# High Availability and Multitenancy - Whose Failure Domain Is It

**Author:** Jack Liu Shurui, Solution Architect
**Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research) - **Series:** Technology Research Guides - **Version:** 1.0 - **Date:** December 2026
**Context:** A first-principles examination of the architecture question that appears when tenants share infrastructure and the availability promise has to survive one of them: where the shared failure domain is allowed to be, what that decision costs, how a per-tenant availability number is (and is not) measured, and where the isolation argument is wrong.

**Companion guides (cross-reference, do not re-derive):** [static_stability_guide.md](static_stability_guide.md) for static stability, the control-plane/data-plane distinction and cell-based failover; [openshift_workload_availability_guide.md](openshift_workload_availability_guide.md) for OpenShift and Kubernetes workload availability mechanics; [resilience_engineering_guide.md](../management/resilience_engineering_guide.md) for Hollnagel's safety science and resilience-engineering theory; [operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) for MAS, PRA/FCA, DORA, impact tolerances and the BCP lifecycle; [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) for messaging-tier recovery mechanics.

**Table of Contents**

1. [The Overview, the Gap and the Boundary This Guide Does Not Cross](#1-the-overview-the-gap-and-the-boundary-this-guide-does-not-cross)
2. [The Conflict Stated Plainly, and Where It Lands in the Bill](#2-the-conflict-stated-plainly-and-where-it-lands-in-the-bill)
3. [Failure Domains and Blast Radius](#3-failure-domains-and-blast-radius)
4. [The Isolation Models: Silo, Pool, Bridge and the Data-Layer Variants](#4-the-isolation-models-silo-pool-bridge-and-the-data-layer-variants)
5. [The Noisy Neighbour, Precisely](#5-the-noisy-neighbour-precisely)
6. [Quotas and Rate Limits as an Availability Control](#6-quotas-and-rate-limits-as-an-availability-control)
7. [What Availability Means Per Tenant](#7-what-availability-means-per-tenant)
8. [Availability Patterns Under Multitenancy](#8-availability-patterns-under-multitenancy)
9. [Control Plane and Data Plane, and the Directory That Is the Real Floor](#9-control-plane-and-data-plane-and-the-directory-that-is-the-real-floor)
10. [The Data Layer: Restoring One Tenant](#10-the-data-layer-restoring-one-tenant)
11. [Failure Scenarios That Cross Tenants](#11-failure-scenarios-that-cross-tenants)
12. [Deployment and Upgrade Across Tenants](#12-deployment-and-upgrade-across-tenants)
13. [Measuring It: What the Board Sees and What a Tenant Sees](#13-measuring-it-what-the-board-sees-and-what-a-tenant-sees)
14. [The Case Against](#14-the-case-against)
15. [The Cymbal Bank Worked Example](#15-the-cymbal-bank-worked-example)
16. [The Claims Audit](#16-the-claims-audit)
17. [What Could Not Be Verified, the Glossary, the Cross-References and the Close](#17-what-could-not-be-verified-the-glossary-the-cross-references-and-the-close)

---

## 1. The Overview, the Gap and the Boundary This Guide Does Not Cross

The thesis of this guide is one sentence long: **an availability number quoted for a multitenant system is an average over tenants, and it is meaningless without the blast radius attached.** Everything that follows is an attempt to make that sentence survive an RFP, a service credit claim, an incident review and an examiner.

High availability and multitenancy pull in opposite directions, and the pull is not a matter of taste. High availability is cheap when resources are shared: idle capacity is the price of surviving a failure, and idle capacity is exactly what pooling amortises. Multitenancy is a product promise that resources are *not* shared in the way that matters - that one customer's load, data, deploy, mistake or attack cannot reach another's. So the two forces are not reconciled by a cleverer load balancer. They are reconciled by a single architectural decision: **where the shared failure domain is allowed to be.** SLO, cost, blast radius, migration cost, upgrade strategy and the wording of the contract all follow from that decision, and none of them can be settled before it.

The consequence is that the question "are we highly available?" has no answer until it is completed: **for whom, and who else is in the domain?** A tenant's availability is a function of how many other tenants share its failure domain. Redundancy inside that domain does not change the function, because redundancy protects against independent failure and the tenant beside you is not an independent failure - the tenant beside you is a workload that fails *inside* the same redundant component you both believe is your protection.

### The decoder

Seven terms carry the guide, and several are used loosely in the industry, so they are pinned here.

| Term | Working meaning in this guide |
|---|---|
| **Tenant** | The unit to which availability is promised. Usually an organisation, sometimes a division of one, sometimes a single user. The definition is a commercial act, not a technical one; Azure's guidance makes this explicit (see Section 3). |
| **Failure domain** | The set of components that fail together, as observed by the thing making the promise. Two components are in the same domain if one cause can take both out. Domain boundaries are assertions about correlation, and they are falsified by the first correlated failure. |
| **Blast radius** | The share of a system's function - or, in this guide, of a *tenant's* function - lost when a given component fails. |
| **Cell** | An independently failing partition of a workload, sized so that its failure consumes a bounded share of total capacity. Engineering convention, not a provider term; see [static_stability_guide.md](static_stability_guide.md). |
| **Silo / Pool / Bridge** | AWS's names for the three isolation postures: dedicated resources per tenant (silo), shared resources (pool), and a per-tier or per-component mixture (bridge). Verified in the AWS SaaS Lens, Section 4. |
| **Noisy neighbour** | The mechanism by which one tenant's consumption degrades another tenant's experience of a shared resource. Defined by AWS in the SaaS Lens and separately by Microsoft as an architecture antipattern. |
| **Tenant-aware SLO** | A service level objective whose measurement population is one tenant, not the system. Section 7 argues this is the only availability claim that means anything, and Section 14 argues it is the one most tenants do not need. |

### The gap, measured

The repository is not short of resilience material, and it is not short of multitenancy material either. What it does not have is the intersection. Counts below were taken in this pass on 2026-12-21 by case-insensitive `grep -rilE` across all 711 markdown files, counting *files containing at least one match*:

| Pattern | Files matched |
|---|---|
| `multi-tenant` | 70 |
| `tenant` (including compounds) | 138 |
| `SaaS` as a word | 210 |
| `tenant isolation` | 34 |
| `noisy neighbor` | 4 |
| `blast radius` | 106 |
| `cell-based` | 7 |
| `silo` as a word | 25 |

Two hundred and ten files mention SaaS and 106 mention blast radius, but only **four** mention the noisy neighbour - and the words rarely appear in the same sentence as an availability number. That is the profile of a topic that practitioners handle operationally and do not state architecturally: tenant isolation is treated as a security control, availability as an infrastructure property, and the interaction between them is discovered during an incident.

### The boundary, declared by name

Five companion guides sit close enough to this one to be confused with it. None owns this territory.

| Guide | Lines | Lines of ownership |
|---|---|---|
| [static_stability_guide.md](static_stability_guide.md) | 953 | Static stability, the control-plane/data-plane asymmetry, cell-based failover, N-1 capacity arithmetic, the zone-failure test. **This guide does not re-derive any of it.** When Section 8 places a tenant in a cell, it is pointing at that guide's Sections 4-8, not restating them. |
| [openshift_workload_availability_guide.md](openshift_workload_availability_guide.md) | 1219 | OpenShift and Kubernetes workload availability: PDBs, topology spread, quotas, cluster autoscaler, OADP, OpenShift DR maturity. **This guide contains no OpenShift or Kubernetes-specific availability mechanics.** |
| [resilience_engineering_guide.md](../management/resilience_engineering_guide.md) | 1071 | Safety-I and Safety-II, the four abilities, FRAM, ETTO, work-as-imagined versus work-as-done. **This guide does not use or restate resilience engineering theory**; it links rather than argues. |
| [operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) | 880 | MAS, PRA/FCA, DORA, BCBS, business impact analysis, important business services, impact tolerances, third-party and BCP obligations. **This guide does not interpret any regulation.** Where a regulator is mentioned, it is a consumer of the design decision, not a source of it. |
| [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) | 1298 | Messaging-tier DR: queue-manager and channel state, log and backup mechanics, broker recovery. **This guide treats a queue as a resource that can be exhausted, not as a tier to be recovered.** |

Three supporting cross-references do work in passing: [cloud_providers_guide.md](cloud_providers_guide.md) for the provider comparison this guide deliberately avoids, [chaos_engineering_guide.md](chaos_engineering_guide.md) for failure injection as a discipline, and [capacity_sizing_guide.md](capacity_sizing_guide.md) for the sizing arithmetic behind the illustrative numbers in Section 15.

**This guide owns the architecture question that arises when tenants share infrastructure and the availability promise must survive one of them.** That is narrower than "multitenancy" and narrower than "high availability", and the narrowness is the point: every guide the repository already has answers "how does this component fail?" This one asks "who fails together, and who was promised otherwise?"

### Why the vendor literature does not close the gap

The strongest evidence that this gap is real comes from the document that one would expect to close it: the AWS Well-Architected **SaaS Lens** (publication date printed as April 4, 2023; pages retrieved 2026-12-21). Its reliability pillar contains three best-practice areas - Foundations, Change management and Failure management - and two of them consist of the same single sentence:

> "There are no reliability practices unique to SaaS applications."

That sentence appears in full as the body of both the Change management and the Failure management pages. Read literally, the vendor's multitenancy lens declines to write tenant-level reliability practices. And then, in the Foundations page, it writes three that are entirely about tenants:

> "SaaS REL 1: How do you limit an individual tenant's ability to impose load that might impact availability for other tenants of your system?"

> "SaaS REL 2: How do you proactively detect and maintain tenant health?"

> "SaaS REL 3: How are you testing the multi-tenant capabilities of your SaaS application?"

The tension is visible and is not a contradiction to be scored against AWS: REL 1-3 are about *protecting the system from tenants*, which is a resilience practice for the pooled case. There is no equivalent question about *what availability a given tenant was promised*, and there is no worked example anywhere in the lens of a per-tenant availability figure. The lens tells you how to stop a tenant taking the system down. It does not tell you what number to put in that tenant's contract, or how you would know whether you met it.

That is the gap this guide occupies: not "how do we share resources", which is well documented, and not "how do we fail over", which is documented elsewhere in this repository, but **how the promise of availability is distributed across tenants, and what architecture the promise requires.**
---

## 2. The Conflict Stated Plainly, and Where It Lands in the Bill

### Why high availability wants sharing

Availability is bought with capacity you do not use. To survive the loss of a failure domain, the surviving domains must carry the load the lost one was carrying; if they must do so without a control-plane call during the event, the capacity must already exist. The [static_stability_guide.md](static_stability_guide.md) works the arithmetic: with three zones, each carries 1.5x its steady-state share; with six, 1.2x. That premium is a fixed cost of the failure domain, paid continuously.

Pooling amortises it. One estate serving 140 tenants needs one N-1 premium; 140 estates need 140 of them. A pool also amortises the second cost, which is operational: one deployment pipeline, one upgrade mechanism, one set of dashboards, one on-call rotation. The AWS SaaS Lens states the trade as a reason to pool rather than isolate - silo and pool "can be applied in combinations to enable the most efficient consumption of infrastructure resources" - and Microsoft states the same trade from the other side: deploying individual resources for each customer "is likely unsustainable" unless tenants are few.

So the first force is not a preference for sharing. It is arithmetic. Sharing is how a provider can afford the redundancy that the availability promise requires.

### Why multitenancy wants isolation

Multitenancy is sold as the opposite assertion: that the resource pressure, the dependency, the deploy and the blast radius of one customer do not reach another. Microsoft's tenancy guidance states the requirement in a form worth reading twice, because it is a business requirement rather than an engineering one:

> "If you have made sales commitments to customers, or if you have contractual obligations or compliance requirements to meet, then you need to know what those requirements are when you architect your solution."

AWS puts the failure case more bluntly, on the Tenant Isolation page of the same SaaS Lens:

> "Crossing this boundary in any form would represent a significant and potentially unrecoverable event for a SaaS business."

"Potentially unrecoverable" is the right word and it is the reason this guide treats isolation as an availability topic. A data leak across tenants is not an outage that ends; it is a property of the past that a customer can discover at any time. Availability failures are recoverable in the sense that the system comes back. An isolation failure in the data layer does not.

The AWS whitepaper that anchors this literature - *SaaS Tenant Isolation Strategies* - is now flagged by AWS itself. Its Notices page carries the line:

> "This whitepaper is for historical reference only. Some content might be outdated and some links might not be available."

That label matters for anyone citing it (see Section 16). The whitepaper's tenets, as reproduced in the AWS Partner Network announcement of it, are still the clearest statement of the isolation position: "Isolation is not optional"; "Authentication and authorization are not equal to isolation"; "Isolation enforcement should not be left to service developers". The third is an availability tenet as much as a security one: if isolation depends on every developer remembering to filter by tenant, then availability of the data boundary depends on the same habit.

### Where the two forces meet in the bill

They meet in three line items, and it is worth naming them because the argument is usually conducted in the abstract.

**(i) The redundancy premium, multiplied by the number of domains.** A single N-1 premium is a rounding error on a large platform. The same premium applied per tenant - or per cell of forty tenants - becomes a visible budget line that the business can decline. Isolation does not merely cost more; it makes the cost of availability *proportional to the isolation promise*, which is precisely why the promise gets quietly downgraded instead.

**(ii) The operational cost per domain.** Each domain needs its own upgrade, its own monitoring, its own backup verification, its own capacity review and its own slice of on-call attention. Microsoft names this directly in the storage guidance: "Avoid forking or providing customized infrastructure for individual tenants. Customized infrastructure inhibits your ability to scale, to test your solution, and to deploy updates." The cost is not the servers. The cost is that the test matrix and the upgrade matrix both multiply by the number of distinct configurations the provider is willing to operate.

**(iii) The measurement mismatch.** The system is measured where it is cheapest to measure - at the shared ingress, over the whole population - and the promise is made where it is sold - per tenant, per contract. These are different numbers, and the gap between them is not a reporting problem. Section 13 argues it is the difference between a mean and a percentile, and a mean is structurally incapable of representing a tenant who is in the tail.

### What the product promise actually is

It is worth being precise about what an availability promise contains, because the answer is less flattering than the sales deck. Three clauses from provider service level agreements establish the shape:

**The promise is scoped to a billing or administrative unit, not to a tenant.** The Amazon S3 SLA (last updated November 28, 2023) states that it "applies separately to each account using Amazon S3". The Cloud Spanner SLA states that "Monthly Uptime Percentage and Financial Credit are determined on a calendar month basis per Project per Region". Both are scopes that a provider owns and a tenant usually does not: in a multitenant SaaS, the tenant is a row in the provider's directory, not an account in the provider's cloud. There is no provider SLA whose scope is "this tenant, given the tenants beside it".

**The promise is a remedy, not a property.** The S3 SLA commits AWS to "use commercially reasonable efforts" to meet a Monthly Uptime Percentage, and the Service Credit is the "sole and exclusive remedy for any unavailability, non-performance, or other failure by us to provide Amazon S3". The Cloud Spanner SLA says the same in its own words: the credit "states Customer's sole and exclusive remedy for any failure by Google to meet the SLO". The credit is a percentage of the affected bill, capped - Spanner's maximum aggregate credit is 50% of the amount due for the affected service in the month - and it is issued as a credit against future billing, not a payment. A tenant whose payment run failed at the cut-off is not made whole by a fraction of a monthly cloud bill; the tenant's own SLA to *its* customers is a separate exposure sitting behind the provider's credit.

**The promise excludes the thing most likely to happen to a tenant.** The Cloud Spanner SLA's exclusions include errors "that resulted from quotas applied by the system or listed in the Documentation or Admin Console". The S3 SLA excludes anything "that result from any actions or inactions of you". Read together: if you are throttled by the platform's own quota system, the platform's SLA does not cover you. Section 6 examines what that means when the quota system is the mechanism by which the provider keeps the pool available for everyone else.

None of this is a criticism of the providers. It is an observation about the shape of the instrument. **An availability promise is a financial instrument with a narrow scope; an availability property is a statement about what happens under failure.** Section 14 will make the case that for most tenants the financial instrument is all they ever wanted. But a provider who quotes a system-wide number to a tenant has mixed the two, and the mix only becomes visible when a specific tenant fails while the number stays high.

---

## 3. Failure Domains and Blast Radius

### What a domain is, and why the definition is an assertion

A failure domain is the set of components that fail together. The definition is circular until it is given a cause: two components are in the same domain if a single cause can take both out. That makes every domain boundary a claim about correlation, and every such claim is testable and falsifiable. "These two pods are in different domains" means "no single cause can remove both". If a node runs out of memory, they were in the same domain after all.

This is worth stating because availability reviews routinely treat a domain boundary as a fact of the platform rather than a claim about it. An Availability Zone boundary is a claim about power, cooling, network and control-plane independence. A cell boundary is a claim about routing, capacity and deployment independence - and it is only true if the cell can fail without the routing layer or the directory failing too (Section 9).

### Correlated failure, and the case where the co-tenant *is* the correlation

The classic correlated failure is infrastructure: one power feed, one fibre pair, one hypervisor. The multitenant addition is that **the workload of another tenant is a correlated failure mode**, and it is correlated by construction rather than by accident, because the tenants are served by the same components at the same time. Microsoft's noisy neighbour antipattern describes both shapes:

> "If a single tenant uses a disproportionate amount of the resources available in the system, the overall performance of the system can degrade."

and, more importantly for the argument:

> "The noisy neighbor problem also occurs when each individual tenant consumes only a small portion of the system's capacity. However, the combined resource usage of many tenants can result in a peak in overall usage."

That second sentence is the end of the quota argument before Section 6 even begins. If every tenant is inside its quota and the pool is exhausted anyway, the quota was never the protection - the pool size was. The antipattern page also concedes the limit of the whole exercise: "Sharing a single resource inherently carries the risk of noisy neighbor problems that you can't completely avoid."

**And the correlation has a calendar.** In retail SaaS the peaks of the tenants are correlated by the shopping calendar. In banking they are correlated by the market calendar, by value dates and by regulatory cut-offs. Tenants who use a payments platform all have something to submit before the same end-of-day window; tenants who compute month-end accruals all run on the same three evenings. The independence assumption that pooling requires in order to be safe is the assumption that the market calendar breaks, every month, on a schedule known in advance. Section 15's worked example turns on exactly this.

### Three domains, not one

The single most useful table in this guide is the one that separates three things commonly called "the failure domain":

| Domain | What fails together | Who is in it |
|---|---|---|
| **Infrastructure domain** | An AZ, a host, a disk, a network path | Whoever the platform scheduled there - provider-controlled, and in a pool, shared with tenants you cannot name |
| **Placement domain (the cell)** | A cell: its compute, its data partition, its queue, its routing target | The tenants placed in that cell - provider-controlled, bounded by cell size |
| **The tenant's domain** | Everything whose failure removes *that tenant's* function: its cell, plus the shared routing, directory, identity, queue, database, control plane and any shared service it calls | The tenant, plus every other tenant that shares any component the tenant depends on |

The third row is the one that decides the promise, and it is almost always larger than the second. A tenant placed in a dedicated cell still depends on the shared DNS, the shared tenant directory, the shared identity provider, the shared API gateway, the shared audit log, the shared billing system and the provider's control plane. If any of those fails, that tenant's availability is no better for the cell it sits in. **Isolation at the compute layer buys a smaller placement domain; it does not buy a smaller tenant domain unless the shared dependencies are also addressed.** This is the same argument static stability makes about a control-plane dependency on the recovery path, applied to the promise instead of the failover: a per-tenant stack whose routing requires a call to a shared directory is a per-tenant stack with a shared failure mode, and nothing in the architecture diagram says so.

### "We have three AZs" is not the claim

The most common category error in this area is answering the tenant-co-location question with a zone count. The two are orthogonal:

| Failure cause | Does an AZ boundary help? | Why |
|---|---|---|
| Host or instance failure | Yes | The workload is rescheduled or failed over within the domain's redundancy. |
| AZ withdrawal | Yes, if the design is N-1 within the region | This is the domain boundary doing its job. |
| Region failure | No, unless a second region is in the tenant's domain | Region-level designs are covered in [static_stability_guide.md](static_stability_guide.md); this guide does not re-derive them. |
| A deploy that breaks one code path | No | The deploy reaches every AZ. Version skew is Section 12. |
| A tenant saturating a shared connection pool | No | The pool is shared *across* AZs, or a copy of the pool is shared in each. |
| Lock contention on a shared table | No | The lock is a database object, not a host. |
| A poison message on a single shared queue | No | The queue is one logical resource with one head-of-line. |
| A shared certificate expiring at midnight | No | The certificate is a global object held by every AZ simultaneously. |
| A noisy neighbour in a shared control plane | No | The API server is a single logical service; the AZs hold its replicas, not its isolation. |

The table is the whole of the argument in miniature. **Zone redundancy protects against causes that are outside the workload. Tenant interaction is a cause inside the workload, and the workload is deployed identically into every zone.** A system can be three-zone, multi-region, statically stable and still have a tenant whose availability is a function of the largest tenant beside it, because none of those properties is a statement about who shares the pool.

What the tenant was promised, if the promise meant anything, is the sentence that does not appear in the architecture diagram: *"your data and your traffic are in a domain that cannot be taken down by the tenant beside you."* That sentence is a property of the placement and of the shared dependencies - not of the zone count, not of the replica count, and not of the SLA schedule.

### Blast radius, restated for a tenant

The arithmetic is simple enough to write down, and it is the reason the thesis is a claim about domains rather than about redundancy:

- Let a domain's failure minutes in a period be `F`. `F` is a property of the domain, shared by everyone in it.
- A tenant's measured availability is approximately `1 - F/T` for period `T`, plus that tenant's own failures.
- Increasing redundancy *inside* the domain can reduce `F` for independent causes. It does not reduce `F` for causes generated inside the domain, because those causes scale with the domain's population.
- Adding tenants to the domain increases both the population exposed to `F` and, for workload-induced causes, the rate at which `F` accrues.

So a tenant's availability is a function of `co-tenants`. That is the thesis in arithmetic, and every remaining section is a consequence: Section 4 is about how big the domain is allowed to be, Section 5 is about what the co-tenants do to `F`, Section 7 is about why `1 - F/T` averaged over tenants hides the tenant with a bad `F`, and Section 14 is about whether the tenant needed the promise at all.
---

## 4. The Isolation Models: Silo, Pool, Bridge and the Data-Layer Variants

### The nomenclature, and whether it has a canonical source

The three names commonly used for tenant isolation posture - silo, pool, bridge - are AWS's, and this guide can date and place them rather than attribute them to "the industry".

**Verified:** the AWS Well-Architected SaaS Lens, publication date printed as April 4, 2023, carries a page titled "Silo, Pool, and Bridge Models" which defines them in its own words:

> "The **silo model** refers to an architecture where tenants are provided dedicated resources. ... In contrast, the **pool model** of SaaS refers to a scenario where tenants share resources. ... The final pattern is the **bridge model**. *Bridge* is meant to acknowledge the reality that SaaS businesses aren't always exclusively silo or pool."

The same lens observes that the three "can be applied in combinations to enable the most efficient consumption of infrastructure resources", and its Software and architecture patterns page names the question directly: "SaaS SUS 1: How do you use deployment models (silo, bridge, pool) to align tenant consumption with resource utilization?"

**Also verified, with a caveat:** the original source is the AWS whitepaper *SaaS Tenant Isolation Strategies*, announced on the AWS Partner Network blog by Tod Golding with the three model names as section headings ("The Silo Isolation Model", "The Pool Isolation Model", "The Bridge Model"). The blog page as retrieved carries **no printed publication date** (its image assets are dated 2020-09), and the whitepaper itself is now labelled "for historical reference only" with a 2023 copyright. So the terminology is AWS's, circa 2020-2023, and the authoritative-looking document that coined it has been retired to historical reference while the SaaS Lens that repeats it remains current.

**What is not true:** the vocabulary is not a cross-provider standard. In the Azure Architecture Center pages read for this pass - tenancy models, architectural approaches, storage and data, noisy neighbour - the isolation decisions are described as a *spectrum* from "fully isolated" to "fully shared", with deployments called "stamps" (and sometimes "supertenants"), and Microsoft explicitly writes: "Instead of viewing isolation as a discrete property, consider it a spectrum." Google's Spanner guidance uses a different four-level ladder entirely (instance, database, table, row). **Silo/pool/bridge is AWS terminology in wide industry use, not a canonical industry definition.** This guide uses the terms because they are useful, and says so where it does.

### The three postures

| Model | Plain meaning | What it buys | What it costs | Where it fails |
|---|---|---|---|---|
| **Silo** | Tenant gets dedicated resources - a stack, a database, an instance, or a whole deployment. | Smallest placement domain. Per-tenant restore, per-tenant upgrade window, per-tenant capacity and configuration, and the ability to sell isolation as a tier. Microsoft: single-tenant stamps provide "the highest level of isolation and helps to avoid the noisy neighbor problem". | The N-1 premium per tenant; peak provisioning per tenant ("You must also provision resources to handle the tenant's peak workload"); a fleet to operate; per-tenant onboarding automation becomes mandatory. | The tenant's domain is still larger than its silo: shared directory, routing, identity, billing, audit and control plane remain. Fleet operations multiply. Version skew arrives (Section 12). |
| **Pool** | Tenants share the compute, the data store, the queue, the database process. | Cheapest per tenant, highest density, one deployment and one upgrade. | Isolation is enforced by code, configuration and quotas rather than by boundaries; every shared resource is an exhaustion candidate; per-tenant restore is a project, not a command. | The noisy neighbour (Section 5), the average trap (Section 7), and the restore (Section 10). Pool failure is population failure. |
| **Bridge** | Deliberate mixture: pool at the web and app tier, silo at the data tier, or silo for the top tier of tenants and pool for the rest. | Matches the isolation promise to the customer's willingness to pay and to the actual risk of each layer. AWS's Monitoring page gives the commercial form: "siloed microservices for higher tier tenants, eliminating any noisy neighbor considerations for these specific services". | Two operating models to run instead of one; two upgrade paths; tiering logic in the router; the boundary between them becomes a thing tenants negotiate. | The mixture is usually chosen for commercial reasons and then drifts: silos appear for the top three tenants, the pool meanwhile accumulates the rest, and the pool's failure is now invisible in the tier narrative because the loudest customers are no longer in it. |

One failure mode of the bridge deserves emphasis because it is the most common real estate and the least discussed. Once the largest tenants have been moved out of the pool, the pool becomes *smaller in revenue but not in risk* - and the tenants who remain are the ones with the least commercial power to complain. Their availability did not improve when the silos were carved out, and Section 13's percentile is measured on them.

### The data-layer variants

The isolation decision has to be made again at the data layer, and the answers do not have to match the compute layer. Five variants, in increasing order of separation; the naming here follows Azure's storage guidance (which speaks of separate tables in shared databases, separate databases, separate servers, separate subscriptions), Google's Spanner ladder (row, table, database, instance) and the common industry usage for schema-per-tenant.

| Variant | What it buys | What it costs | Where it fails |
|---|---|---|---|
| **Shared schema** (a `tenant_id` column in every table; optionally row-level security) | Maximum density; one schema migration; one query plan; simplest reporting. | Every access path must filter; the enforcement is the application's and the database's policy, not a boundary; there is no per-tenant unit of anything - not copy, not restore, not migration, not capacity. | A missing predicate (see Section 10). One tenant's oversized table bloats shared indexes; one tenant's long transaction holds the vacuum horizon for the table everyone uses; truncating is not covered by row-level security at all. |
| **Schema per tenant** | A namespace boundary inside one database; per-tenant table ownership, per-tenant drop, per-tenant backup by schema dump; migrations become a loop over schemas. | Catalog and metadata scale with tenant count; every connection must set the schema; per-tenant DDL migrations are a scripted operation with a failure mode per tenant; cross-tenant reporting becomes a union. | The database process is still shared: CPU, memory, locks, write-ahead log, checkpoints and connections are one pool. A tenant whose schema needs an `ALTER TABLE` takes a lock in a database everyone uses. |
| **Database per tenant** | A real unit of restore (point-in-time recovery per database), a real unit of capacity accounting, per-tenant version where the engine permits, per-tenant deletion. | Connection management and memory per database; the connection multiplexer becomes a critical shared component; engine limits on databases per instance; per-tenant schema upgrades are still a fleet operation. | The instance hosting forty tenant databases is still one instance - one CPU pool, one IO path, one failover event that takes forty databases with it. Microsoft's deployment-stamp article points to a provider running a million databases on Azure SQL; the isolation there is in the database unit, not in the failure domain. |
| **Instance per tenant** | Separate engine process: CPU, memory, IO, connections, version, maintenance window. Failover of one instance is one tenant's event. | Fixed cost per tenant regardless of size; provisioning and patching as a fleet; per-instance connection strings, credentials, certificates and key management. | Shared network, shared identity, shared control plane (the engine's own regional management plane), shared directory and routing. The smallest tenant cannot justify the cost, so this is a top-tier product. |
| **Stack per tenant** | Smallest placement domain the provider controls: compute, data, queue, storage, network. The silo of Section 4's table. | The full N-1 premium per tenant, peak-sized; a deployment per tenant; the operations fleet; tenant-specific configuration drift. | The tenant's *domain* is still the union of its stack and the shared services it calls. A per-tenant stack with a shared sign-in, a shared DNS zone and a shared billing dependency is four independent things that can take it down outside its silo. |

Two conclusions hold across all five. **The isolation model is per layer, not per system** - a bridge in the strict sense is normal, and pretending otherwise is how teams end up believing a pool is a silo. And **every model moves the shared boundary rather than removing it.** Going from shared schema to stack-per-tenant eliminates table-level interference and replaces it with a directory, a router, an identity provider and a control plane - components that are, if anything, worse to lose, because they take *every* tenant down at once. Section 9 is about that floor.

---

## 5. The Noisy Neighbour, Precisely

The AWS SaaS Lens's definition is the one to work from, because it is deliberately general:

> "Noisy neighbor is a term that is often applied to general architecture patterns and strategies. The idea behind noisy neighbor is that a user of a system could place load on the system's resources that could have an adverse effect on other users of the system. The end result could be that one user could degrade the experience of another user."

"This concept has expanded relevance in a multi-tenant environment," the page continues, because "workloads in a multi-tenant environment can be unpredictable". The guide's addition: unpredictability is only part of it. In banking and in most B2B SaaS, the workloads are *predictable* and *synchronised* - which is worse, because the provider knows the collision is coming and sizes for it or does not.

### The resources that actually get exhausted

Not all shared resources behave alike, and the mitigation differs by resource. The list a review should walk, with the mechanism for each:

| Shared resource | How one tenant exhausts it | What the co-tenants see |
|---|---|---|
| **CPU** | Sustained request rate, batch jobs, a runaway query or a recursive function. On shared nodes, the noisy tenant consumes the host's cycles; cgroup shares decide who loses. | Latency inflation across the board, then timeouts. The tenant's request rate may barely change; only the latency moves. |
| **IO and IOPS** | Bulk export, report generation, an unindexed scan, a backup that runs in the wrong window. | Queue-time on the storage tier; every sequential scan on the same volume slows. |
| **Connections** | Opening a connection per request, holding long transactions, leaking connections in an error path. | The pool is a finite pool. Once it is held, new requests queue or fail; the app tier's timeout begins to fire; retries hold more. |
| **Queue depth** | A bulk submission, a consumer that dies, a tenant at ten times its normal volume. | One logical queue has one head-of-line. Depth becomes latency for everyone; a FIFO queue that promises order promises global blockage. |
| **Locks** | Long transactions, `SELECT ... FOR UPDATE` on hot rows, DDL against a shared table, advisory locks. | Blocking for anyone touching the same object; a single long transaction also delays vacuum and bloat collection on shared tables. |
| **Log volume** | Debug logging left on, one tenant in a retry loop, a per-request payload log. | Disk and ingestion quota shared; backpressure in the logging path becomes application latency; the incident review loses the logs that would have explained it. |
| **Threads and workers** | A slow downstream dependency held by one tenant's requests; a batch that occupies the worker pool. | Slow requests from one tenant consume every worker - the classic case for a bulkhead, and the reason a thread pool is a pool. |
| **Control plane** | Creating thousands of objects, aggressive watch or list patterns, CRD churn. | Kubernetes' own documentation names this: per-tenant control planes solve "noisy neighbors in the control plane, uncontrollable blast radius of policy misconfigurations, and conflicts between cluster scope objects such as webhooks and CRDs". |

Note the shape of the last row and the first: the store is not the same, but the mechanism is. **A shared resource is any place where the rate of one tenant's consumption is bounded only by the total capacity of the thing.** If the only bound is the total, then one tenant can claim the total.

### The margin is claimed three times

The isolation-versus-efficiency trade is usually stated as a single curve: pool harder for cost, isolate further for safety. The sharper version is that **the headroom in a pool is simultaneously claimed by three different things, and only one of them can have it.**

1. **The failure margin.** N-1: the capacity required so that the loss of a domain leaves the rest able to carry the load. This is the static stability premium and it is not negotiable for a domain that is meant to survive a loss.
2. **The variance margin.** Normal day-to-day spread: the busy hour, the batch window, the month-end. Sizing is usually anchored on a peak that is itself a forecast.
3. **The co-tenant margin.** The amount of capacity a single tenant is permitted to claim in excess of its steady state.

All three are the same unused capacity. A pool running at 50% utilisation at its busiest hour, as the worked example in the companion guide's estate was, has 50% to allocate. If the pool is 50% utilised *at the peak*, there is nothing left at the peak - and the peak is precisely when the failure, the variance and the co-tenant coincide. This is the arithmetic that turns "we sized for peak with 2x headroom" into "the loudest tenant arrived at the peak".

### Why the largest tenant always finds the boundary

Four mechanisms, and they compound.

**They are the only one who can reach it.** The limit of a shared resource is discovered by whoever generates enough load to test it. A tenant at 1% of pool capacity cannot find the edge of the pool; a tenant at 30% finds it by growing, which it is doing by definition.

**The pool was partly sized for them.** Sizing is historical: it is anchored on a baseline that the largest tenant has already shaped. That tenant has no reason to believe the pool is a shared resource, because in practice a third of it is theirs. When the provider later enforces a quota, the tenant experiences it as a reduction in a service they already had, which turns a capacity decision into a commercial dispute.

**Growth has no event.** A tenant growing 40% a quarter does not trigger a review at the moment it crosses from "one of many" to "structural". The crossing is only visible in a per-tenant metric, and per-tenant metrics are exactly what a pooled system's dashboards usually lack (Section 13).

**The boundary moves after the incident, not before.** The first time the pool is exhausted, the provider is at fault in the tenant's eyes and the tenant is at fault in the provider's. The architectural decision - whether that tenant belonged in a domain of its own - is then made under duress, with the customer's contract open on the table. Section 15 shows how expensive that moment is compared with the cost of deciding it at onboarding.
---

## 6. Quotas and Rate Limits as an Availability Control

### The documented answer: throttle at the entry point

The AWS SaaS Lens answers SaaS REL 1 - "How do you limit an individual tenant's ability to impose load that might impact availability for other tenants?" - with throttling at the perimeter, using per-tenant or per-tier limits:

> "One common approach is to use throttling to prevent tenants from consuming excess resources. ... we have leveraged usage plans with API Gateway to define separate usage experiences for each tenant of the system. This approach uses separate API keys for the basic and advanced tiers of the system and these keys are connected to usage plans that have different SLAs."

Two things are worth noticing in that passage. The first is the mechanism: the control sits at "the entry point to your application", which the page calls "the fundamental goal of this approach". The second is the vocabulary: AWS uses "SLAs" to mean *rate limits* here. That is a real and common slippage in this literature - a rate limit is not a service level agreement, and a document that calls one the other is a small piece of evidence that the distinction between a control and a promise is not being kept (Section 16 flags it).

The same page and its companion add the tiering dimension: in Lambda, "you can use reserve concurrency to limit the consumption of a given tenant tier", and in EKS "you can configure separate `ResourceQuotas` and `LimitRanges` to control the amount of resources that are available in a namespace". Azure's noisy neighbour guidance lists "quota enforcement through the Throttling pattern or the Rate Limiting pattern" and adds a fairness construct: "When you apply QoS, you prioritize some processes or workloads before other processes or workloads."

And AWS is candid about the motive, on the Monitoring page of the SaaS Lens:

> "This isn't just about maximizing performance - it's also about limiting the consumption of lower tiered tenants. Even if your system could accommodate the load of these tenants, you might choose to limit this load purely based on cost or business considerations."

**A quota is therefore frequently a commercial instrument rather than a protective one.** That does not make it wrong; it makes it a poor candidate for the thing that guarantees availability, because its size was set by a pricing decision that will be revisited.

### What each control bounds, and what it does not

| Control | Bounds | Cannot bound |
|---|---|---|
| Per-tenant request rate at the gateway | Request arrivals per second for that tenant, before they reach anything | Anything already admitted; the cost of a request (a cheap read and an expensive report are one request each) |
| Per-tenant concurrency limit | Simultaneous work for that tenant | How long a unit of work holds a shared resource; a lock holder is not counted |
| Per-tenant queue with a prefetch limit | How much of one consumer a tenant's backlog can claim | Head-of-line within the tenant's own queue; total consumer capacity, which is shared |
| Per-tenant connection quota in a pool | Connections checked out by that tenant | Connection hold time; whether the transaction behind it is efficient |
| Per-tenant namespace quota (Kubernetes) | Sum of requests and limits declared in the namespace | Node-level interference; the API server, which is cluster-wide and which Kubernetes' own docs identify as a noisy-neighbour surface |
| Fair queueing by tenant | Priority of delivery between tenants | The total; and it works by *delaying* the noisy tenant rather than capping it |
| Per-tenant IOPS or storage quota | Aggregate IO and bytes | Storage latency under contention from other volumes on the same host |

The last row of the table is worth an example because it is the one providers have implemented most explicitly. Amazon SQS fair queues - documented on a page dated July 20, 2025 - identify tenants by `MessageGroupId`, detect a noisy neighbour by two measures ("Concurrency share - the tenant's in-flight messages as a fraction of all in-flight messages in the queue" and "Processing time share - the tenant's recent share of total consumer processing time"), and once detected, "prioritize delivery of messages from quiet tenants". Two properties of the mechanism are directly relevant here:

> "Noisy neighbor messages are not dropped or throttled. Their dwell time rises while quiet-tenant messages are prioritized, and returns to normal once their backlog clears."

and

> "Because Amazon SQS is a distributed system, these thresholds are approximate and detection may not activate at the exact values described."

So the vendor's own fairness mechanism is **scheduling, not admission**: it converts one tenant's excess into that tenant's latency, which is the correct trade, and it is approximate by construction. It also only exists where a scheduler exists. There is no fair-queue equivalent for a row lock, a held database connection, a shared table's vacuum horizon or a thread pool that has already accepted the work. Those resources have no queue to be fair about.

### The honest limit: a quota is a promise you enforce, not a property you have

Four reasons, in increasing order of seriousness.

**(a) A quota only protects if it is enforced upstream of the resource.** A limit applied after the work is admitted bounds reporting, not load. The enforcement point must be the point of admission - the gateway, the pool's checkout, the consumer's fetch - and it must fail closed. Most "we have quotas" statements are true of the configuration and false of the data path.

**(b) The sum of the quotas does not fit in the pool.** This is the arithmetic that quotas cannot escape. Let capacity be `C` and the per-tenant quotas be `q1 ... qn`. Either `Σq ≤ C`, in which case the sum of tenants' legitimate peak permits can never fill the pool and the pool is over-provisioned by construction - the quota has converted an efficient pool into an expensive one and the provider will raise the quotas to stop paying for it - or `Σq > C`, which is the normal case, in which case **the pool can still be exhausted by tenants each behaving exactly as permitted**. Microsoft's antipattern page says this in one sentence: "the combined resource usage of many tenants can result in a peak in overall usage." Quotas bound the *unilateral* claim on capacity. They do not bound the *synchronised* claim, and in banking the synchronised claim is the normal operating mode.

**(c) The quota is not the only resource.** A tenant within every declared limit can still hold a table-level lock for nine minutes, keep a transaction open so vacuum cannot advance, or fill a queue with messages that each take a minute to process. Rate limits bound *arrival*. Availability is a property of *residence*: how long one unit of work holds something another tenant needs. This is why the fair-queue mechanism, which is genuinely well designed, is not an answer to lock contention - there is nothing to schedule.

**(d) Quota exhaustion is an availability event, and it is the tenant's.** A tenant that hits its rate limit is being denied service. It has been failed by the platform's own control, and the provider's SLA does not cover it: the Cloud Spanner SLA excludes errors "that resulted from quotas applied by the system or listed in the Documentation or Admin Console". The platform is protected, the promise is not. For a tenant whose payroll run needs 1.4x its usual burst rate at month end, the quota protecting the pool is the thing taking the tenant down - and the tenant will describe that as an outage, correctly.

**The summary sentence this section exists to earn: a quota is a promise you enforce on a tenant's behalf, not a property of the system.** It can be argued with, exceeded by aggregate, bypassed by residence, and it fails the tenant it is applied to. The property that actually protects availability - a bounded failure domain - is a structural fact about who shares what, and no quota changes it.

---

## 7. What Availability Means Per Tenant

### The definition that has to be chosen, and it is not "uptime"

A per-tenant service level indicator has to answer three questions before it can be measured: **for whom** (the tenant), **what counts as good** (which request, workflow or batch), and **what population** (which minutes, which requests). The third question is where the industry habit of measuring at the ingress silently decides the first two, because an ingress metric weighted by requests is a metric for the platform, not for a tenant.

Three candidate units of account, and they are not interchangeable:

| Unit | Definition | What it says about a tenant |
|---|---|---|
| **Request** | Good requests / valid requests, for that tenant | Useful for an API customer. Hides workflow failure entirely. |
| **Workflow or transaction** | Good end-to-end business transactions for that tenant | The unit a corporate customer actually experiences: a payment instruction accepted and visible. |
| **Batch or run** | Runs that completed within the promised window, for that tenant | The unit a treasury or payroll customer experiences - and the one where a 99.99% request rate can still be a failing service. |

The third row contains an arithmetic trap that a banking platform should be forced to confront. If a single working unit of the business is a batch and the batch contains a thousand independent calls, and each call succeeds 99.99% of the time, the batch completes only about 90.5% of the time (`0.9999^1000`). At 99.9% per call the batch completes about 36.8% of the time. This is not a novelty; it is why banks run batches as workflows with restart, deduplication and compensating logic rather than as a loop that must succeed. But it is also the reason a per-tenant availability number is meaningless without its unit stated: **the same system can be 99.99% available per request and unavailable for the work, for the same tenant, in the same month.**

### The per-tenant SLO and its error budget

A per-tenant SLO is a target for one tenant's SLI over a window, with an error budget equal to the unreliability the target permits. Its value is that it can be *spent*: if the tenant's budget burns during a shared-domain event, that is a decision about the tenant's relationship, not a number on a dashboard. Three things the budget does that a system-level budget cannot:

- It attributes. A fall in a per-tenant SLI during a shared event names the event; a fall in the system figure can be a smaller tenant's afternoon or the whole estate's week.
- It distinguishes **shared budget** from **tenant budget**. Every tenant's budget burns together in a domain event, which means the budget cannot discriminate between "we were unreliable" and "this tenant sits in a bad neighbourhood". The second is the architectural fact this guide is about, and it is invisible unless you also keep the domain-level view (Section 13).
- It makes a re-placement arguable. "This tenant's measured availability is 99.6% against a 99.9% promise, and the cause is the shared connection pool at the 17:00 cut-off, which fails eight times a month" is an argument for splitting the domain. The same causal chain in a system-level dashboard is a report about a bad week.

The honest counter is Section 14's: an SLO per tenant is one to a few hundred times the measurement work for a promise most tenants never invoke, and the tenants who most need it are the ones least able to afford the tier that isolates them from the cause.

### The average trap, with its arithmetic

Here is the mechanism, in the form a board actually encounters it. Every number below is illustrative and constructed to make the arithmetic visible.

A platform has 140 tenants. In a given month, 139 tenants measured 99.999% availability. One tenant, small in volume - 0.4% of the platform's requests - measured 97.0%, because it sits in a domain that is exhausted at a cut-off it shares with two larger tenants.

- **Request-weighted platform availability:** `0.996 × 99.999 + 0.004 × 97.0 = 99.987`, which every dashboard, every status page and every slide prints as **99.99%**.
- **Unweighted mean across tenants:** `(139 × 99.999 + 97.0) / 140 = 99.978`, printed as **99.98%**.
- **What the tenant experienced:** 97.0% - about 21.6 hours of failed requests in a 30-day month, concentrated in the cut-off window on each business day.
- **What the board approved:** a plan that says "four nines".

Both aggregates are two nines away from the tenant's experience, and they are not wrong - they answer the question "what was the average?" precisely. The failure is semantic: the number was read as a statement about "our availability", and the board was entitled to read it that way only if it never asked "for whom". Note also that the weighted average is the *wrong direction* for this purpose: weighting by requests means the tenants with the most traffic have the most influence on the number, which means the number is most accurate for the tenants who are least likely to be harmed by co-tenancy - the large ones, whose traffic is a large share of the pool and whose requests the pool successfully serves.

The mean across tenants is better but still insufficient, because the promise is a percentile claim. A provider selling 140 tenants at 99.9% is not selling an average; it is selling that *each* tenant sees 99.9%. The statistic that corresponds to that promise is the **worst tenant**, or the tenant at the fifth percentile, and those are the numbers that never appear on a slide. Section 13 returns to this as the single most useful reporting change available: publish p99 or the worst-N weekly, next to the mean, and the average trap stops being possible to fall into by accident.

### The weakest shared domain sets the ceiling

Every tenant's availability is bounded above by the availability of the weakest shared dependency in its tenant domain, and that ceiling does not improve with anything the tenant's own cell does:

`A(tenant) ≤ min(A(cell), A(directory), A(routing), A(identity), A(audit), A(control plane), A(shared database) for all shared deps used)`

Plus the co-tenant term for every one of those dependencies that is shared in the *consumption* sense: if the shared identity provider can be exhausted by one tenant's request rate, its availability is not the provider's published availability; it is the provider's availability conditioned on the largest tenant's behaviour.

Two consequences follow that are routinely missed. **First, siloing compute cannot raise the ceiling.** A dedicated stack behind a shared sign-in, a shared DNS zone and a shared tenant directory has the availability of that shared trio. Moving a tenant to its own cell moves it out of the pool and leaves it under the same roof. **Second, the ceiling is shared, so the promise is capped for everybody.** A provider who has a 99.9% identity dependency and sells 99.99% to any tenant has already broken the promise on paper, before the architecture is considered; the honest move is either to build the dependency out (and pay in Section 4's terms) or to sell 99.9% and say so.

### Why a system-wide 99.99% coexists with a tenant at 97%

Collecting the three mechanisms, because this is the question in the thesis and it deserves a direct answer:

1. **The aggregate is an average, and the population is large.** In the arithmetic above, one tenant at 97.0% moved the request-weighted figure by 0.012 percentage points - from 99.999 to 99.987. The aggregate has no mechanism to notice a single small tenant, and no mechanism to be asked about one.
2. **The measurement population is chosen where it is cheap.** Ingress metrics are per-request and per-service; a tenant identifier has to be propagated into the metric to get a per-tenant number, which the AWS SaaS Lens identifies as work to be done explicitly - REL 2 asks how you "surface additional reliability data that provides more detailed, tenant-aware insights", and says "you'll need to introduce code into your application that will publish health insights with tenant context". That is a real engineering programme, and it is omitted in most first versions.
3. **The promise was made per tenant but verified per system.** Nobody drafted a test that asks "did tenant 41 receive what it was sold?" The SaaS Lens's own testing guidance, REL 3, is closer than most: it recommends "Cross-tenant impact tests - Create tests that simulate scenarios where a subset of your tenants place a disproportionate load on your system", which is exactly the failing case - but the test is framed as validating that the system *responds*, not as verifying a per-tenant number, and no per-tenant assertion is specified.

The result is a system that is genuinely highly available in the aggregate and genuinely not highly available for the tenant at the cut-off. Both statements are true; only one of them is a promise.
---

## 8. Availability Patterns Under Multitenancy

This section applies the repository's existing pattern catalogue to the tenant question and does not re-derive it. Static stability, N-1 arithmetic, cell-based design and the zone-failure test are [static_stability_guide.md](static_stability_guide.md), Sections 4-8. What is specific to multitenancy is *which* failure each pattern protects against, and that is the column most reviews leave out.

| Pattern | Protects against | Does not protect against | The tenant-aware question |
|---|---|---|---|
| **Redundancy within a domain** (replicas, multi-AZ) | Independent component and infrastructure failure | Co-tenant-induced failure: the replica set serves the same tenants | How many of the replicas' tenants are also mine? |
| **Synchronous replication** | Committed-write loss on failover (RPO near zero), at the cost of commit latency | Blast radius; a shared primary is still one primary | Whose writes are in the member that was behind? |
| **Asynchronous replication** | Regional loss, at an RPO greater than zero | The unequal distribution of the data loss (see below) | Which tenants' transactions were in the lost window? |
| **Active-active across regions** | Regional failure without a promotion decision | Tenant isolation, because every tenant's traffic now traverses every region and every shared component is globally hot | Is a tenant pinned to a cell, or does it float? |
| **Active-passive with pre-arranged promotion** | Planned and unplanned loss of a site | The decision, if promotion is not pre-arranged and data-plane | Is the promotion per tenant, per cell, or per system? |
| **Tenant-aware routing** | Sending a tenant's request to the wrong tenant's data | The routing layer's own availability | What happens to routing when the directory is down? |
| **Cell-based placement** | Unbounded blast radius: a cell failure consumes a bounded share | Cross-tenant interference inside one cell | Is the cell boundary also a *tenant* boundary, or only a blast-radius boundary? |
| **Bulkheads per tenant or per tier** | One tenant consuming a shared worker or thread pool | Everything outside the bulkhead that remains shared - the database above all | What is still shared after the bulkhead is drawn? |

### The asymmetry that matters: sync versus async replication is a per-tenant data question

Synchronous replication is usually discussed as a latency trade. In a multitenant system it is also an isolation trade, and the argument is cleaner than the latency one.

With **asynchronous** replication, a failover loses a window of transactions. Those transactions belong to specific tenants. The RPO figure - "five minutes", "one second" - is an average or a bound over the whole write stream, but the *loss* is not distributed evenly across tenants: it is a set of committed transactions the platform had already acknowledged to whoever sent them. At the moment of failover, some tenants have lost a payment instruction they were told had been accepted and others have lost nothing. That is not an availability event with a uniform impact; it is a tenant-specific data incident dressed as an infrastructure event. The remediations that follow are per-tenant (identify the affected instruction references, re-present them, contact the customer), and the promise that was broken is a *durability* promise made per tenant.

With **synchronous** replication, commit latency is paid by every tenant on every write, including the tenants who would have preferred the cheaper asynchronous option. That is the mirror of the pooling argument: the provider cannot offer a per-tenant durability choice on a shared write path without forking the write path. Which is exactly why per-tenant durability is a tier feature (Section 4's bridge) rather than a configuration option.

**So RPO is an average over tenants in the same way availability is.** A provider quoting "RPO five minutes" has said something about the write stream and nothing about tenant 41. The tenant-level question is: after the failover, which of my acknowledged transactions are missing, and was I told?

### Active-active, active-passive and the pinning question

The multitenant version of the active-active argument is not "should both sides serve traffic". It is **"is a tenant pinned to one cell, or can its traffic float?"** The two answers are almost inversely related to availability as the tenant experiences it:

- **Floating traffic** (any cell can serve any tenant) is the classic highly available shape: a cell's loss redistributes load across the survivors with no decision. But for a tenant with tenant-local state, floating traffic means every cell must be able to reach that tenant's data, which means the data tier is either globally replicated or centrally shared - and a globally shared data tier is the largest possible shared failure domain. The blast radius comes back at the layer that was supposed to be isolated.
- **Pinned traffic** (a tenant's requests are routed only to the cell that holds its data) is what makes a cell a genuine isolation boundary. It also means the cell must be N-1 *for its own tenants' peak*, and the loss of a cell cannot be absorbed by the survivors without either spare capacity everywhere or a data-movement operation - which is a decision, and the decision is the thing static stability removes.

The resolution in practice is a tiered one, and it should be stated as such: small tenants float in a pool with a shared database, large tenants are pinned to a cell with their own data, and the two populations have different availability ceilings and different recovery mechanics. That is not a compromise; it is the honest shape of the decision, and Section 15 costs it.

### Tenant-aware routing and failover

Three properties distinguish tenant-aware routing from ordinary load balancing, and each of them is an availability decision:

1. **The routing identity is the tenant, not the request.** A route is a statement "tenant T's traffic goes to cell C and nowhere else", which is a *pinning* statement and therefore a capacity statement.
2. **Health must be evaluated per tenant, or it will be evaluated for the wrong population.** A cell that is 40% degraded by one tenant's batch is "healthy" by any system-level health check and unusable for the eight tenants whose requests are timing out. Conversely, a cell-level circuit breaker tripping because one tenant's queries are slow fails over *all* its tenants, including the twenty whose experience was fine. The per-tenant health check is the availability instrument this section argues for, and it is also the hardest to build because it requires a per-tenant SLI to exist first (Section 7).
3. **Failover must be pre-arranged per tenant.** If a tenant's failover requires writing a new route at the moment of failure, the tenant's recovery inherits the availability of the routing control plane. That is the static-stability argument applied one layer up, and Section 9 is where it lands.

### Placement policy is an availability decision disguised as an efficiency decision

Microsoft's tenancy guidance describes the placement choices in a way that is worth quoting in full, because it names the trade without naming the risk:

> "You might assign customers randomly, geographically, or by filling up a single instance and then starting another instance, also known as *bin packing*."

Bin packing maximises density: it fills each domain to capacity before opening another. Density is the efficiency number. It is also, exactly, the number of co-tenants in a domain - and therefore the size of the tenant's failure domain in population terms. A provider whose placement service bin-packs is optimising the *blast radius in tenants*: the last tenant placed into a domain is the one that tips it, and every tenant already there inherits the consequence.

Random placement produces balanced domains and weakens correlation between any specific pair. Geographic placement is a residency constraint masquerading as a placement policy (Section 10). Filling by tenant size - the largest tenants alone, the small ones packed - produces the tiered estate described above and is the only policy that treats the largest tenant as a domain matter rather than a capacity matter.

None of this says which policy is correct. It says that **a placement policy is the mechanism by which the thesis is implemented, and it is usually written by a platform team thinking about utilisation.** That is the organisational observation this guide ends on in Section 14: the decision that determines a tenant's availability is made in a different meeting from the one where availability is promised.

---

## 9. Control Plane and Data Plane, and the Directory That Is the Real Floor

The plane distinction itself - what a control plane is, why an impaired control plane makes recovery worse, why the serving path must be data-plane - is [static_stability_guide.md](static_stability_guide.md), Sections 3 and 5. This section assumes it and asks a different question: **where does the tenant directory sit, and what happens to a tenant when it is unavailable?**

### The directory is a control plane with a data-plane job

Every multitenant system has a mapping: tenant to cell, tenant to database, tenant to key, tenant to tier, tenant to region. It is stored somewhere - a table, a service, a DNS zone, a configuration file, an identity provider's claims. Whichever place it is, the mapping has two characteristics that make it dangerous:

- It is a **shared** resource, used by every tenant's request.
- The mapping changes rarely, but it is *read* on every request, because routing needs to know where to send the request.

A shared resource with rare writes and universal reads is the definition of a control plane whose output has been hard-wired into the data path. If the read requires a call to the directory service and the directory service is unavailable, every tenant is down - and the system's blast radius is now the entire estate, regardless of how many cells it has. This is the single most common way a well-isolated estate acquires a system-wide single point of failure: **the isolation was implemented in the compute layer and the routing was implemented in a shared lookup.**

The design rule follows directly, and it is the data-plane rule applied to tenancy: **the mapping must be present in the serving path as a local, pre-arranged fact, and the directory must be allowed to be stale without taking a tenant down.** Concretely: the route is baked into the data plane (a DNS zone the provider pre-populated, a load balancer's rule set, a table cached in the router with a local fallback), the mapping refresh happens on a schedule that does not gate requests, and a failure to refresh is a lag, not an outage. Microsoft's request-mapping guidance already presumes this shape in its discussion of performance: "One approach to reducing the performance overhead of tenant mapping logic is to use *session cookies*... Rather than perform the mapping on every request, consider computing the information only on the first request for each session."

### What happens to a tenant when the placement service is unavailable

Three cases, and it matters that they are different:

| Case | If the placement service is down | Correct behaviour |
|---|---|---|
| **Existing tenant, existing placement, traffic flowing** | Nothing, if routing is pre-arranged | Serve. Log the inability to refresh the mapping. Do not re-resolve. |
| **Existing tenant needing re-placement** (rebalancing, overflow, disaster recovery) | Cannot move | Defer. A deferred rebalance is not an outage. This is where static stability's tolerance of staleness earns its keep. |
| **New tenant onboarding** | Cannot create or place | Block onboarding. This is the acceptable failure: a customer who has not been onboarded has not been promised anything yet - and the AWS SaaS Lens's `SaaS SUS 1` best practice, which asks for "a complete end-to-end automated tenant onboarding process", is a *quality* requirement, not an availability one. |

The ordering is the whole of the argument. **A control-plane outage must be allowed to block change and must not be allowed to block service.** A tenant directory that can only be read by calling the directory service has inverted that ordering: onboarding and serving fail together.

### The shared floor: what a silo does not remove

Move every tenant into a dedicated stack and the following are still shared, and therefore still a single failure domain of size *N* tenants:

| Shared floor component | What its failure does |
|---|---|
| **Tenant directory / placement service** | Routing, onboarding, support access and billing all stop; if read on the path, all tenants down. |
| **Identity provider / SSO** | No tenant can authenticate anyone. This is the component most likely to be a third party, and therefore least under the provider's control. |
| **DNS** | Names stop resolving; certificates stop renewing; every per-tenant hostname is affected at once. |
| **Certificate authority and TLS material** | Expiry is simultaneous across all tenants, and it is the failure mode with the most predictable deadline and the least attention. |
| **Configuration / feature-flag service** | A bad global config change reaches every silo at the push of one button; this is the "control-plane change that is really a data-plane change" case. |
| **Audit and logging pipeline** | Tenants keep serving, and the provider loses the evidence - which for a regulated tenant is an availability failure of its own kind (Section 10 of the [operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) frame, not restated here). |
| **The cloud provider's own control plane** | The region's API: creating anything, scaling anything, rotating secrets. Static stability's territory; noted here because a tenant's "dedicated stack" still needs the provider's API to be replaced or scaled, and that API is shared with every other tenant in the region. |
| **Billing, metering and entitlement** | A tenant's entitlement lookup failing on the request path turns a control-plane problem into an outage; entitlements are tenant mapping by another name. |

The row many teams miss is entitlements. A feature-flag or entitlement check on the request path is a read of a shared control-plane store, and it is justified by the phrase "personalisation". It is the same architectural error as reading the placement table on the request path, and it is more common.

**The floor is why "we siloed everything" does not deliver a per-tenant failure domain.** The silo raises the floor's leverage: the more tenants you have isolated in individual stacks, the more of them that a single directory failure takes out simultaneously. Isolation, carried to its limit, produces an estate whose availability is exactly the availability of its shared floor, and whose *recovery* is the recovery of the directory - because there is nothing to fail over, and nothing to fail over *to*.

### The symmetric case: isolated control plane, shared data plane

It is worth noting the mirror image, because it is documented and it shows that this is a structural law rather than a bias in one direction. Kubernetes' multi-tenancy documentation discusses giving each tenant its own virtual control plane (API server, controller manager, etcd) layered over a shared node pool. The stated benefits are isolation of exactly the noisy-neighbour and blast-radius kind: per-tenant control planes solve "noisy neighbors in the control plane, uncontrollable blast radius of policy misconfigurations, and conflicts between cluster scope objects such as webhooks and CRDs". And then the same paragraph:

> "per-tenant control planes do not solve isolation problems in the data plane, such as node-level noisy neighbors or security threats. These must still be addressed separately."

Isolate one plane and the other plane is your blast radius. Kubernetes' own documentation says so, in a sentence that could be lifted into the design review of any multitenant system.

---

## 10. The Data Layer: Restoring One Tenant

### Why the restore is the test

Availability has two numbers, RTO and RPO, and a claim about either is a claim about a *procedure* the provider has run. In a multitenant system there is a third, unstated requirement that is stronger than both: **the restore must affect one tenant.** This is the property on which everything else in the data layer turns, because it is the only one that cannot be satisfied by assertion. A per-tenant restore either works or it does not, and the way you find out is by running it.

The question to ask of every isolation model is: *tenant 41's data is wrong at 14:00 yesterday. How do you put tenant 41's data back the way it was at 13:59, without touching tenants 1 to 40 and 42 to 140, and without losing the orders tenant 41 took since 14:00?*

| Data-layer model | How you restore one tenant | What the operation exposes |
|---|---|---|
| **Shared schema** | Point-in-time restore of the whole database to a *separate* instance, then extract the tenant's rows and merge them back; foreign keys, sequences and post-restore writes all need reconciling | The restore is a whole-database operation, so its time is proportional to *all* tenants' data. The merge step is a write into the shared database - and a misaimed merge is a cross-tenant data incident. The restore is also the one operation that has no reason to filter by tenant unless it was built to. |
| **Schema per tenant** | Dump and restore the schema; the point-in-time part is still whole-database | Sequences and extensions are per schema and must be reconciled; cross-schema references break the "one tenant" promise quietly. |
| **Database per tenant** | Point-in-time restore or clone of one database, then repoint the connection | Clean. The cost is the fleet overhead from Section 4, and the fact that the restore still runs through a shared engine whose resources it competes for. |
| **Instance per tenant** | Restore the instance to a point in time | Clean, and the failure domain of the restore is the tenant. The shared floor (identity, directory) is still untouched by it. |
| **Stack per tenant** | Restore the stack | Cleanest for data, and it does not restore the tenant's *identities*, which live in the shared identity provider - a tenant recovery that leaves every user unable to sign in. |

Two observations follow. **First, per-tenant restore is a property of the data model, not of the backup tooling.** Every backup product can restore a database. Whether restoring tenant 41 is a database-scoped or a row-scoped operation was decided when the schema was chosen, months or years before the backup product was bought. **Second, the restore is the moment the provider's own recovery action crosses tenant boundaries.** This is why per-tenant restore belongs in an availability guide: it is not only a durability mechanism, it is the largest single cross-tenant write the provider will ever perform. A shared-schema provider who has never tested a filtered restore has a recovery plan whose failure mode is a data breach.

### Cross-tenant leakage: the failure availability cannot fix

Availability failures are recoverable in the sense that the system returns to service. Leakage does not return. The AWS SaaS Lens states the asymmetry on its Tenant Isolation page: crossing this boundary "in any form would represent a significant and potentially unrecoverable event for a SaaS business". Note the framing: not an incident, an event that terminates the business.

The mechanisms are worth enumerating because each one is an availability design choice in disguise:

- **A missing predicate.** The `tenant_id` filter is omitted in one query path, one export, one support tool, one analytics job. This is the most common leak and the reason the AWS whitepaper's tenet - "Isolation enforcement should not be left to service developers" - exists.
- **Row-level security that does not bind.** PostgreSQL's documentation is explicit about the limits of its own feature: "Superusers and roles with the `BYPASSRLS` attribute always bypass the row security system when accessing a table. Table owners normally bypass row security as well, though a table owner can choose to be subject to row security with `ALTER TABLE ... FORCE ROW LEVEL SECURITY`." It also states: "Operations that apply to the whole table, such as `TRUNCATE` and `REFERENCES`, are not subject to row security." So the policy a shared-schema design relies on is a policy that its own administrative and migration paths bypass by default. Every migration script, every support session, every analytics export that runs as the owner is outside the policy.
- **The documented concurrency race.** PostgreSQL's row-security page itself walks through a race condition in which a policy expression evaluated against a stale snapshot permits a row that the current transaction has already modified, and lists the ways around it. A row security policy is a query-plan-time construct; the threat model it addresses is a tenant reading through the application, not a concurrent transaction sequence.
- **Session state on a pooled connection.** The most common shared-schema leak in practice: the tenant context is established as session state (`SET app.current_tenant = ...`) when a connection is checked out, and the pooled connection is returned without resetting it. The next request on that connection inherits the previous tenant's context, and every policy or predicate evaluating that variable now reads the wrong tenant. The mitigation is structural - reset on release, or transaction-scoped settings, or a connection-per-tenant - and it is invisible to code review because the code is correct; the pool is the bug.
- **Caches, search indexes, queues, logs and data-warehouse tables keyed without the tenant.** Each is a copy of the data outside the jurisdiction of the database policy. Each is a place where a per-tenant key has to be added by hand.
- **The restore, the export and the onboarding copy.** The operations in this section are precisely the ones that move data between tenants by design, and therefore the ones where a missing filter becomes a cross-tenant write rather than a cross-tenant read.

**Availability is a promise about time; isolation is a promise about space.** A system can be restored to service and still be finished, and the second failure has no error budget.

### Per-tenant encryption, key management and residency

Microsoft's storage guidance lists the triggers that force a higher level of isolation, and the list is short enough to quote:

> "Tenants need to use their own encryption keys / Tenants have individual backup and restore policies / Tenants need to have their data stored in different geographical locations"

None of the three is "noisy neighbour", and all three are availability-adjacent. This is the honest observation about how isolation requirements actually arrive: from the customer's risk function and their regulator, not from an incident.

- **Per-tenant keys** create a per-tenant failure mode: a revoked or rotated key is an outage for one tenant, immediately, and a destroyed key is a deletion that is both irreversible and instantaneous. Key management becomes an availability dependency on the request path unless keys are cached with a lifetime that outlives the key service's own incidents, which is the pre-arranged-state argument again.
- **Key destruction as deletion** is the one control that makes "delete my data" cheap in a shared schema and is the one that cannot be undone by a restore - the restored rows are unreadable. A restore that restores ciphertext without the key is a recovery that looks successful and is not, which is the most dangerous kind.
- **Residency** converts placement from an efficiency decision into a compliance constraint: a tenant's data cannot leave a region, so its cell cannot be rebalanced elsewhere, so the pool on the far side of the migration is not available as overflow capacity. Section 8's pinning question is settled in advance by the customer's legal team.
- **A note on portability:** Azure's guidance warns that "If tenants can move between hosting models, preserve the tenant's logical identity and plan how to migrate data, configuration, identities, domain names, entitlements, and audit history." A tenant who can leave is a tenant whose availability you have to be able to prove on the way out.

The data layer is where the argument closes. Everything above it - cells, routing, quotas, tiers - is a claim about blast radius. The data layer is where that claim is either true or is a diagram.
---

## 11. Failure Scenarios That Cross Tenants

The purpose of this section is to show the thesis failing forward: each scenario starts with one tenant and ends with many, and several of them are *executed by the availability mechanism itself*. Those are the ones to read twice, because a mechanism that spreads a failure is worse than no mechanism - it converts a local event into a system event with the provider's own automation as the courier.

### 1. Cascading failure from one tenant

A large tenant reaches the 17:00 cut-off and opens more database connections than the pool holds. The pool is a shared, check-out of finite connections.

| Minute | What happens | Who is affected |
|---|---|---|
| 0 | The large tenant's batch opens 400 concurrent transactions; the pool has 800 connections. Request rate is within every quota because quotas count requests, not connections. | Nobody yet. |
| 1 | New requests from all tenants queue for a connection. Application threads block on check-out. | Everyone, mildly. Latency rises from 40 ms to 400 ms. |
| 2 | Client timeouts fire at 3 s. Clients retry - and each retry is a new request that also needs a connection. | Everyone. Retries have made the demand strictly larger than the original. |
| 3 | The application tier's connection-acquisition timeout trips and returns errors that the clients retry harder. Auto-scaling adds instances - each new instance opens its own connections to the same database, which is the resource that is actually exhausted. | The scaling action *increases* the load on the bottleneck. |
| 6 | The batch commits. Connections return. Error rate falls to normal. | Everyone recovers; nobody's monitoring shows the large tenant as the cause. |

Two things in that timeline are worth marking. **The autoscaler is a failure amplifier**: adding application capacity to a workload whose bottleneck is a fixed downstream pool increases contention on the pool. This is not an argument against autoscaling on application load; it is an argument for autoscaling on the *bottleneck's* saturation, and for a pool that is partitioned by tenant so that the scaling action cannot be triggered by the tenant that is the cause.

**The quota did not fire.** Every tenant, including the large one, was inside its request rate. The resource that ran out - connection-seconds held - is not the resource the quota counts. That is Section 6's point (c) in a timeline.

### 2. Retry storms, and the provider that makes back-off a contractual obligation

Retries are a client-side availability mechanism and, at scale, a server-side failure mechanism. Three properties make a retry storm cross-tenant:

- **Synchronisation.** Retries that fire at a fixed interval after a failure remain synchronised with the failure that caused them. Clients that all received their error in the same 3-second window will all retry in the same window a second later. Exponential back-off without jitter preserves the synchronisation; it merely lengthens the period.
- **Amplification.** A retry multiplies load: three retries on a 1,000-request client fleet is 3,000 requests attempting the same resource at the same time. In a pool, a retry is a request that arrives when the pool is already full - so retries are, strictly, the mechanism by which a short saturation becomes a long one.
- **The cap is not the client's problem.** Each tenant sizes its retry policy for its own tolerance; the aggregate behaviour is nobody's decision. This is the classic externality: a retry is cheap for the tenant that sends it and expensive for the tenants beside it.

It is worth noting that at least one provider turns retry behaviour into a contractual term. The Cloud Spanner SLA defines "Back-off Requirements" as an obligation of the customer: "after the first error, there is a minimum back-off interval of 1 second and for each consecutive error, the back-off interval increases exponentially up to 32 seconds", and its Error Rate definition states that "Repeated identical requests do not count towards the Error Rate unless they conform to the Back-off Requirements." The provider has therefore made its own availability measurement *depend on the client's retry discipline*. In a multitenant platform the same logic applies internally: the SLO the platform publishes is conditioned on the retry behaviour of the tenants in its pool, and the platform cannot inspect or enforce that behaviour for a tenant's own clients.

### 3. Shared connection-pool exhaustion

The specific, repeatable version of scenario 1, called out separately because it is the single most common cross-tenant availability incident in real estates and the one most often "fixed" by buying a bigger database. The pool has three properties that make it the perfect cross-tenant failure: it is finite, it is shared by construction (its purpose is multiplexing), and it is *invisible to the tenant* - the tenant's own metrics show latency, not pool occupancy. The fix is a per-tenant pool, which is a real design change with a real cost (N pools of size k is k×N idle connections), and the point here is that the cheap fix - a larger maximum - does not reduce the blast radius, only the threshold at which it is realised, for the tenant growing fastest.

### 4. Poison messages

A poison message is a message that cannot be processed successfully and is redelivered indefinitely. In a shared queue it attacks availability through *ordering and capacity*, not through load:

- In an ordered (FIFO) queue, a poison message at the head of a message group blocks every message behind it in that group, and if the group key is the queue's only order guarantee, a tenant whose messages share a group with the poison message cannot proceed.
- Each redelivery consumes a receive and a worker slot; a message that fails after a full timeout holds a worker for the timeout, which is a slow form of capacity exhaustion.
- The failure is logical, not physical: no amount of capacity, no quota and no pool size addresses it. The remedy is a dead-letter path, and the dead-letter path is itself a destination that has to be pre-arranged - if the redrive policy is created at incident time, the fix is a control-plane action, and the static-stability argument about recovery paths applies.

Note the direction: the poison message is the case where isolation at the queue is worth more than isolation at the compute. A per-tenant queue makes the blast radius one tenant; a shared queue makes the blast radius the entire message group, which is an arbitrary and non-obvious population.

### 5. The cell-overload failover that makes it worse

This is the case the thesis is really about, and it is a mechanism designed to protect availability.

A provider runs cells, with tenant-aware routing (Section 8). Cell C holds 40 tenants. A health check for cell C fails - because of one tenant's batch, or because of the workload of the tenants in it, or because a single instance in it is unhealthy and the health check is not fine-grained enough to tell the difference. The routing layer does what it was built to do: it fails over cell C's tenants to cell D.

Cell D now holds its own 40 tenants *and* cell C's 40. If cell D was sized N-1 for its own tenants' peak, its spare capacity is exactly the load of one of its own domains - and it has just been given two. Cell D's pool saturates, its latency rises, its health check starts failing, and the router fails D's tenants over to cell E. The failure has been *reproduced and multiplied* by the mechanism built to contain it.

Three properties of this scenario make it the canonical multitenant failure:

1. **Health is a boolean and load is not.** The health check answers "is this cell well?" and the correct routing answer is "which of these tenants can this cell still serve well?" The per-tenant health check of Section 8 is what would prevent the cascade; a cell-level check guarantees it.
2. **Failover assumes spare capacity that is claimed twice.** The N-1 margin in cell D was sized to absorb a *statically anticipated* loss (its own failure domain), not a dynamic inflow of another cell's tenants (Section 5's three claims on one margin). The first loss a provider designs for is its own infrastructure; the loss it actually gets is a neighbouring cell's overload.
3. **Failback is a second event.** Once C is healthy, every tenant moving back is another load transition, and if the failback is automated on the same health check, the two cells can oscillate, each health check firing the other's failover. This is the classic flapping failover, with the tenant population as the payload.

The remedy, and it is the thesis in operational form: **failover must move a bounded population into a domain whose spare capacity is reserved for it, and the routing decision must be per tenant rather than per cell.** Which is expensive, because reserving capacity for another domain's tenants is reserved capacity that is idle twice.

### 6. The shared rescue cell, and the shared DR region

The same failure in its institutional form. Providers keep a spare: an overflow cell, an emergency capacity pool, a DR region. It is sized for "one cell's worth" of load, or "one region's worth". It is also the destination for *every* cell's overflow and *every* region's failover - and the events that trigger it are correlated: a regional event that requires failover in one region is very likely to be an event that requires failover in others, and an overload that hits one cell is usually a market-wide peak that hits them all.

Elastic providers can buy their way out of this: genuinely elastic capacity can absorb inflow. But the capacity has to come from somewhere, and in a regional event it comes from the same depleted regional pool: the tenancy of a rescue cell is the tenancy of the region it rescues from. This is the point at which the multitenant argument and the static-stability argument meet - [static_stability_guide.md](static_stability_guide.md) makes the case that capacity which must be *acquired* during an event is not capacity you can promise, and a rescue cell whose capacity is elastic at the moment of need is in exactly that position.

### 7. The shared dependency that fails because it is shared

The shortest scenario and the one with the largest blast radius. A shared component - the sign-in service, the tenant directory, the certificate renewal, the feature-flag service - fails for a cause of its own: a bad config push, an expired certificate, a database failover in the identity provider. Every tenant is down at once. There is no failover, because the component is the destination; there is no cell, because the cells all call it; and there is no isolation, because the isolation was drawn one layer below the thing that failed. Section 9's shared floor is this scenario's architectural cause, and it is the reason the shared floor deserves a row on the risk register next to the infrastructure it sits behind.

### What the scenarios share

Every scenario above is one of two shapes. Either **a finite shared resource is exhausted by consumption that is invisible to the tenant**, or **a mechanism moves load into a domain with less headroom than the mechanism assumed**. Both are failures of the same claim: that the tenants are independent. They are not independent - they are correlated by the market calendar, by the shared pool, by the shared floor, and by the retry behaviour each tenant applies to a failure that is shared.

---

## 12. Deployment and Upgrade Across Tenants

### The unit of change is a blast-radius decision

A deploy is the most reliable way to take a multitenant system down, and the population it takes down is chosen by the deployment strategy rather than by the failure. Three units of change are available:

| Unit of change | Blast radius of a bad deploy | Rollback | Constraint |
|---|---|---|---|
| **Whole estate** | Every tenant | One action, if the schema permits | The default in a pool, and the reason a bad deploy is a system-level incident. |
| **Cell / stamp** | The tenants in the cell | Per cell, sequentially | Requires cell-aligned configuration; tenant placement determines who is in the blast radius. |
| **Tenant** | One tenant | Per tenant, if the data model allows it | Only possible where the tenant has its own unit: an instance or a database with its own schema version. |

The third row is where the availability argument and the isolation argument become the same argument. **Per-tenant upgrade capability is a property of the data-layer isolation model, not of the deployment tooling.** A provider with a shared schema can wave deploys across cells and cannot roll one tenant back; a provider with a database per tenant can roll a tenant back and has to run N schema versions. This is the cost that Section 4's table records as "a fleet operation" and that is rarely priced at the moment the schema is chosen.

### Per-tenant upgrade waves

A wave strategy is the standard way to bound the blast radius of a change, and in a multitenant estate the waves have to be tenant-shaped:

- **Wave 0 - the provider's own tenants.** A synthetic tenant that the provider controls, in a cell that mirrors production. The advantage is that the provider is the only one harmed by a failure; the disadvantage is that a synthetic tenant does not produce the load profiles, the data shapes or the co-tenant interference of a real one, and it does not sit in a populated cell.
- **Wave 1 - the canary tenants.** Real tenants who opted in, usually compensated with early access or a price concession. The question that decides whether a canary tenant is worth anything is: *is it in the blast-radius population of a real failure?* A canary tenant in a dedicated cell proves the code deploys; it does not prove the code survives the pool.
- **Wave 2 onwards - by cell, or by tier.** Deploying cell by cell makes the restart a rolling event with bounded impact and gives a rollback point per cell. Deploying by tier means the tenant's tier, not its cell, is the unit - which is a commercial ordering of risk, and needs to be an explicit one (Section 14's "the tier exists because it was sold").

The wave plan is the place where the provider's availability promise is either honoured or quietly diluted, because **a tenant in wave 4 is exposed to every defect the wave 1-3 tenants found**, and no SLO distinguishes them. If the canary tier is sold the same availability commitment as the rest, the provider is selling the same promise for a higher exposure.

### Version skew, and where it lands

Version skew is unavoidable in a multitenant estate with more than one cell. What matters is *where* the skew lands:

- **Skew in application code** is manageable: the cells run different versions and each cell's tenants see their own version. The test matrix is N versions × M cells.
- **Skew in shared contracts** is not: the shared identity provider, the tenant directory, the audit pipeline and the event bus are consumed by all versions simultaneously, so every version must be compatible with every shared component's current interface. This is the price of Section 9's floor, paid at every deploy.
- **Skew in the shared schema is the binding constraint.** One schema serves all tenants. If version 2 of the application adds a column, version 1's live instances do not know about it; if version 2 changes the meaning of an existing column, version 1's live instances read it wrongly while version 2 writes it. The conventional remedy is a two-phase change - expand (add the new shape, write both, read the old), then contract (remove the old) once no version needs it - and the cost is that every schema change becomes two deploys separated by an interval longer than the slowest tenant's upgrade wave.

### Rollback when tenants sit on different versions

This is the part of multitenancy that is decided by the data model and discovered by the incident review.

- **With a shared schema**, rollback of the application is possible only for changes that were written to be backward compatible. Any migration that added or removed a column, changed a type or changed the interpretation of data makes the rollback impossible without a data restoration - and a data restoration is Section 10's whole-database operation. So the rollback plan for a shared-schema estate is, in practice: **forward-fix**, plus a per-tenant restore for the tenants the change corrupted. A provider who has written "rollback: redeploy previous version" in the change plan has written a plan that will not work, and the reason is the isolation model, not the deployment tool.
- **With a database per tenant**, rollback per tenant is possible: the tenant's own database retains the previous shape if the migration has not been run against it, and the tenants already migrated are rolled forward. The upgrade becomes a per-tenant state machine with a version per tenant, which is exactly what a fleet needs and exactly what a shared schema cannot provide.
- **Per-tenant rollback is not free of skew.** A rollback that leaves some tenants on version N-1 and others on N is a skew at the shared contract level; if the shared event bus changed its payload, the rolled-back tenants emit the old payload to a consumer expecting the new. The shared floor is the floor for rollback, too.

The honest summary: **the choice of data isolation model decides whether rollback is a plan or a hope.** That sentence is a price tag, and it belongs in the same decision record as the schema choice (see [architecture_decision_record_guide.md](architecture_decision_record_guide.md) for the format this repository uses for recording it).
---

## 13. Measuring It: What the Board Sees and What a Tenant Sees

### The four measurements, and what each one can answer

| Measurement | Population | Answers | Cannot answer |
|---|---|---|---|
| **Per-tenant SLI** | One tenant's requests/workflows/batches | "Did tenant 41 get what it was sold?" | Whether the platform is well. |
| **Per-cell (domain) SLI** | All tenants in one cell | "Is this domain failing, and who is in it?" | Which tenant caused it. |
| **Per-dependency SLI** | One shared component, for all tenants | "What is the ceiling on every tenant's availability right now?" | Which tenants are hitting the ceiling. |
| **Platform aggregate** | All requests, all tenants | "How is the estate doing on average?" - the board's number | Anything about a tenant. |

Only the first row corresponds to a promise. The fourth row is the one that gets published. The second and third are the ones that make the first two rows diagnosable - and they are the two that most estates do not have, because the tenant identifier was never propagated into the metric that would carry it.

### A metric needs two labels, not one

The AWS SaaS Lens's answer to the measurement problem is REL 2, and it is correct as far as it goes: "you'll need to introduce code into your application that will publish health insights with tenant context". A per-tenant SLI requires the tenant identifier on the telemetry. The addition this guide argues for is a second label: **the placement label** - cell, stamp or cluster identifier - on the same metric.

With both labels, four questions become answerable that are not answerable with either alone:

1. **Was this tenant's bad hour caused by its own behaviour or by its neighbours?** Compare the tenant's SLI against the other tenants in its cell over the same timestamps. A dip that is unique to one tenant is a code or data problem. A dip shared by every tenant in one cell, at the same minute, with one tenant's throughput elevated, is the noisy neighbour.
2. **What is the blast radius today, in tenants?** The cell label turns "one cell failed" into "40 tenants lost service", which is the number the risk register needs and the number the aggregate hides.
3. **Is the tail getting worse faster than the mean?** A weekly report of the fifth-percentile tenant against the mean shows the average trap developing before a customer complains. If the mean improves and the fifth percentile does not, the platform is optimising the wrong population.
4. **Which shared dependency is currently the ceiling?** A per-dependency SLI lets the provider say "no tenant can be sold better than 99.9% this month, because the sign-in service is at 99.9%", which is a sentence that changes the sales conversation.

The cost is cardinality. A tenant label on every metric, per endpoint, per service, per instance multiplies the time series by the tenant count, and the bill is real. The pragmatic compromise is to put both labels on a *small, deliberate* set of SLIs - the ones that correspond to the promise - rather than on the whole telemetry surface. That is a much smaller programme than "tenant-aware observability", and it is the one that answers the question this guide is about.

### Synthetic monitoring per tenant

A per-tenant synthetic probe is the only instrument that tests the tenant's path end to end, including the routing, the identity assertion and the data partition, without depending on real customer traffic. Three design notes that matter:

- **The probe must carry a real tenant identity** - either the tenant's own service credential or a dedicated synthetic tenant placed in the same cell. A probe that hits the shared ingress with no tenant context measures the ingress, not the tenant, and will report 99.99% on a day the tenant saw 97%.
- **A synthetic tenant placed in a populated cell is worth more than a synthetic tenant in a private cell.** The probe's value is that it is co-tenant to the same interference. This is the same point as the canary-tenant problem in Section 12, and it has the same resolution: the probe must live where the risk is.
- **The probe's own load is part of the load.** A per-minute probe across 140 tenants is 140 requests per minute - trivial in aggregate and not trivial at the cut-off if the probe is expensive. Probe the *promise* (a read of the tenant's own record, a submission dry-run), not a heavy workflow, and schedule the expensive variant off-peak.

Note the honest limit: a synthetic probe reports on the path it takes. If it does not use the shared connection pool in the same way a batch does, it will pass while the batch fails. The probe is a floor on what the tenant experiences, not a ceiling - which is why the per-tenant number has to come from real traffic as well.

### What a board sees versus what a tenant sees

| The board reads | The tenant experiences | Why the gap exists |
|---|---|---|
| Platform availability, request-weighted, monthly | Its own availability, in its own unit of work | The aggregate is an average over a population the tenant is one member of (Sections 7, 13). |
| "Four nines" in the plan | A cut-off window where submissions time out | The failure is concentrated in the minutes the tenant's business happens, and the four nines are annual, not at 17:00. |
| A service credit schedule | A failed payroll run and an apology to its own staff | A credit is a percentage of a bill; the tenant's loss is its own obligation to its customers (Section 2). |
| "We had one bad cell" | "We were down for eleven minutes on Tuesday" | Cell-level events are invisible in a tenant-level view unless the tenant-to-cell mapping is on the metric. |
| A rising mean, a stable year | The same 40 minutes every month | The mean is dominated by the tenants who are fine, and the tail is stable because the cause is stable. |
| No alerts during the event | An error budget fully consumed | The system-level alert thresholds are set on the aggregate; a small tenant's total failure moves the aggregate by 0.012 points (Section 7). |

The last row is the operationally important one. **An incident can be invisible to the monitoring that is sized on the aggregate.** A team whose alerting is a threshold on the platform error rate will not be paged for a tenant at 97% while 139 tenants are at 99.999% - and the tenant will have opened a severity-1 ticket that the provider's own dashboards cannot corroborate.

### The one reporting change worth making

If a provider changes one thing after reading this, it should be this: **publish the fifth-percentile and the worst tenant next to the mean, every week, on the same page.** Not because the mean is wrong, but because the mean has been read as a promise. A single line - "median 99.98%, p5 99.71%, worst 99.62%" - makes the average trap impossible to fall into by accident, and it costs one query over telemetry that already has to exist for Section 7 to be possible at all.

---

## 14. The Case Against

This section states the argument against the thesis as strongly as the thesis is stated, because the thesis has a real cost and the cost falls on the provider who must pay it. Nothing in this guide resolves which side is correct; the resolution is a decision with a named owner, and this section exists so that the decision is made with the other side in the room.

### The argument from the bill

Isolation is expensive, and the expense is recurring rather than one-off. The recurring items: the redundancy premium per domain (Section 5's margin, replicated per domain); peak provisioning per tenant, which Microsoft names as the drawback of single-tenant stamps - "You must also provision resources to handle the tenant's peak workload"; a fleet to operate; a per-tenant upgrade path; a per-tenant restore to verify; a per-tenant SLO to measure. Microsoft states the cost curve plainly as tenants grow: "Single-tenant stamps often work well with a few tenants. As your number of tenants grows, managing a fleet of single-tenant stamps becomes more difficult." And the pool's cost advantage is not a preference, it is the reason the business exists; Microsoft's tenancy guidance opens with a sentence that could be framed above the desk of everyone who argues for isolation:

> "Intuitively, you might want to avoid sharing any resources, but that approach quickly becomes expensive as your business scales and you onboard more tenants."

### Dedicated-for-everyone is unaffordable, and everyone knows it

The isolation promise is only affordable because not everyone claims it. A provider selling isolation to all 140 tenants at silo cost has a price list 140 prices higher and a market of perhaps three customers. So the real question is never "should we isolate?" but "**which tenants are in which domain, and what did they pay for the answer?**" - and that question has an answer that is partly commercial and partly technical, and it cannot be answered by a guide.

There is a second-order problem with the tiered answer. A tier that sells isolation creates a tier *without* isolation, and the tenants in the pooled tier are the ones who pay for the silo of the tenants above them - not in money, but in shared domain. The bridge model is honest about this and no nicer for it: AWS's own phrasing is "siloed microservices for higher tier tenants, eliminating any noisy neighbor considerations for these specific services". The elimination applies to *these specific services* and *those specific tenants*. Somebody is still in the pool.

### A per-tenant SLO is often a promise nobody needs

Three ways the per-tenant promise fails to be worth its cost:

- **The customer bought the outcome, not the number.** A corporate treasury customer wants its payment file accepted before the cut-off. It did not choose 99.99%; its procurement team copied the availability clause from the last vendor's contract. The engineering programme that per-tenant measurement requires is being run to satisfy a clause, not a need - and the provider would be better off spending it on the shared floor, which is the actual largest blast radius (Section 9).
- **The remedy is what the customer can use, and it exists already.** A credit schedule is operable, auditable and contractual. A per-tenant SLO with a per-tenant error budget is a management system internal to one provider; it does not give the tenant any lever it did not already have, unless the provider is willing to make the per-tenant SLO the thing the credit is computed from - at which point the provider has taken on an exposure it did not price.
- **The promise is usually below what the customer needs and above what the pool can prove.** A tenant whose workflow needs 99.5% is being sold a measurement programme for a margin it does not use; a tenant whose workflow needs 99.99% at the cut-off cannot have it from a pool regardless of what the SLO says. In both cases the per-tenant SLO is the wrong instrument: the first tenant needs a cheaper pool, the second needs a silo. Only the middle band - and it is a band, not a population - is served by an SLO.

### Over-segmentation creates operational cost and new failure modes

Segmentation is not monotonically safer. Three ways more domains can make availability worse:

1. **Each new domain is a new control-plane dependency.** A tenant's availability is the availability of its domain *union* the shared floor (Section 9). Adding domains adds routing entries, placement records, certificates, directories and health checks - all of them shared, all of them on the tenant's path, all of them new ways to fail. The union grows with segmentation; it does not shrink.
2. **Each new domain adds an untested path.** A cell that has never had a failure has an unexercised failover. The static-stability guide's observation about the estate nothing ever exercises applies to a fleet of cells: 40 cells that each fail over once a year produce 40 failover mechanisms that are each tested by production once a year, and the year's first test is a real event.
3. **Over-segmentation concentrates the floor.** Twenty silos and one directory is a failure domain of size twenty. The more isolation is bought at the compute layer, the more leverage a shared-floor failure has, and the more of the estate a single directory incident takes out simultaneously (Section 9's "silo's floor"). This is the counter-intuitive result and it is the strongest technical argument in this section: **isolation below the floor increases the blast radius of the floor.**

### The cheapest intervention is usually not architecture

The counter-argument that a provider will make in the review, and it is a good one: most cross-tenant interference can be reduced without splitting any domain, by reducing the *harm* rather than the *sharing*.

- **Separate the peak.** Stagger the batch windows: if the largest tenant's file can be submitted at 16:00 rather than 17:00, the collision is gone and no capacity was added. This is a scheduling change, a conversation with one customer, and a fraction of the cost of a silo. (It is also, in the worked example of Section 15, the fix the bank cannot make alone - the customer's cut-off is the customer's cut-off, and in banking the cut-off is the market's. That is why a bank is the hard case rather than the easy one.)
- **Bulkhead without silo.** Per-tenant queues, per-tenant connection pools, per-tenant worker pools and per-tenant rate limits sit inside one estate, share the infrastructure, and bound most interference at a small cost in idle connections and dashboard complexity.
- **Fair queueing where a scheduler exists.** Vendor-implemented fairness (Section 6) converts excess into the noisy tenant's own latency with no capacity added at all.
- **Make the resource bigger.** It is the least interesting answer and often the correct one for the next eighteen months: Section 15's bank tried it first, and the reason it is a deferral rather than a fix is worth remembering.

### The strongest version of the case

Stated as its most capable advocate would state it: **the thesis is right about the physics and wrong about the economics for all but the top decile of tenants.** The physics - availability is a property of the domain, and the domain is shared - is not arguable; Section 3's arithmetic is not a matter of opinion. But a provider does not sell physics. It sells a contract at a price, and for most of its population the contract is adequately honoured by a pool, a quota system and a credit schedule. The provider's real obligation is to make the promise *honest* - to publish the tail, to name the shared floor, to price the silo where the risk is concentrated - rather than to make every domain small. A provider who does that has discharged its duty to the tenant more honestly than one who has spent the budget on cells and still reports an average.

The counter to that counter is one sentence, and the reader can weigh it: **an honest average is still an average, and the tenant at 97% is still at 97%.** Whether that tenant was owed a better domain or was sold the wrong number is the decision this guide does not make.

### The decision ledger

Since this guide does not declare a correct option, here is the decision as a ledger, to be filled in and signed:

| Question | What the answer implies | Cost of the answer |
|---|---|---|
| How large is the largest tenant relative to the pool? | Above some share, the pool is that tenant's domain in all but name. | Splitting it means paying for its peak twice. |
| Are the tenants' peaks correlated by a calendar? | If yes, quotas and fair queueing cannot protect the pool (Section 6). | Separating the peak is a commercial negotiation; separating the domain is an architecture project. |
| Is the availability promise per tenant in the contract, and is it measured per tenant? | If no, the provider is quoting an average it has not sold. | Measuring per tenant is a telemetry programme, not a purchase. |
| What is on the shared floor, and who owns it? | The floor is the largest blast radius in the estate, whatever the cells look like. | Fixing the floor is unglamorous and competes with every feature. |
| Who is the named owner of the domain decision, and where is the accepted risk written? | If there is no owner, the decision is being made by a placement algorithm. | Writing it down makes a silent choice visible. |
---

## 15. The Cymbal Bank Worked Example

**Everything in this section is illustrative.** Cymbal Bank is a fictional institution used as a persona across this repository's guides, and every figure below is invented to make the arithmetic visible. They are not benchmarks, they are not measured from any real estate, and they must not be cited as data. The only real content is the decision structure, which is representative of the decision a bank running a shared payments platform for corporate clients actually faces.

### The estate, and the banking mechanic that makes it hard

Cymbal Bank operates a corporate payments platform: corporate clients submit payment instructions, the platform validates them, posts them to the ledger and releases them to the clearing arrangement. There are 140 corporate tenants on one platform. The design is a bridge in name only: a shared application tier, a shared database with a shared schema, and a single shared instruction queue. One connection pool of 800 connections serves the whole estate.

The banking mechanic that drives this scenario is the **cut-off**. Instructions submitted before the platform's end-of-day cut-off are included in the same day's clearing; instructions after it wait for the next business day. The cut-off is not the bank's preference - it is derived from the clearing arrangement's own window - so the bank cannot move it, and neither can its clients. Every corporate client with a payday, a remittance run or a supplier run therefore submits in the last two minutes before it.

So the tenants' peaks are not statistically independent. They are synchronised by a calendar that is published by a clearing house and observed by everyone. This is the case Section 3 described and Section 6's sum-of-quotas arithmetic cannot solve: 140 tenants, each behaving exactly as its contract permits, all arriving in the same ninety seconds.

### The tenant that finds the boundary

Harbour Freight Holdings is a freight forwarder and one of the bank's largest corporate clients - 31% of the platform's instruction volume. On paydays it submits a bulk remittance file for roughly 9,000 payees at 16:59. The file is processed as approximately 300 concurrent database transactions, each holding a connection for four to eight seconds, because each transaction validates and writes across several tables in the shared schema.

At 16:59 the arithmetic is: Harbour Freight holds 310 connections; two other large clients hold 190 between them; the remaining 300 connections are shared by the 137 tenants whose own cut-off submissions are also arriving. Latency rises from about 40 ms to over a second, the application's three-second timeout fires, clients retry, and the pool does not recover until the 16:59 batch commits - about six minutes. It happens on each of the 21 business days in the month, plus a longer tail at month end.

### What the availability claim actually was

The contract Cymbal Bank signs with corporate clients contains a per-tenant availability commitment of 99.9% with a service credit schedule. The internal design target for the platform is 99.99%, and the sales deck - reasonably, from the platform team's point of view - prints "99.99% platform availability" as an achieved figure.

Both numbers were true statements about different populations, and neither described what the client at the cut-off was buying. The platform's request-weighted availability over the month measured **99.98%**. Its unweighted mean across tenants was **99.94%**, its median **99.998%**, and its own largest tenant - the one whose batch caused the incident - measured **99.99%** and was never starved of connections.

Twenty-three of the 140 tenants submitted at the same cut-off and sat in the tail:

| Population (illustrative, 30-day month) | Measured availability | Interpretation |
|---|---|---|
| What the sales deck printed | 99.99% | An internal target presented as a measurement |
| Platform, request-weighted | 99.98% | The board's number, dominated by the large tenants |
| Mean across tenants | 99.94% | Pulled down by 23 tenants, invisible at this precision |
| Median tenant | 99.998% | The tenant who experienced almost nothing |
| Harbour Freight (31% of volume) | 99.99% | The tenant whose batch caused the failures |
| The 23 tenants submitting at the cut-off | 99.63% to 99.72% | 110 to 160 minutes lost per month |
| Contractual commitment per tenant | 99.9% = 43.2 minutes/month | Breached by 2.5x to 3.7x for 16% of tenants |

That table is the thesis with a customer's name on it. **The claim revealed as an average is not a claim about the platform; it is a claim about a population, and the population contained a tenant at 99.63%.** The bank owed service credits to 23 clients for a month in which its headline number was two nines better than three of them and its deck said four. Two of the 23 escalated; one had a payroll run fail for its own staff on the following payday and asked whether the bank's platform was suitable for payroll.

The internal argument that followed is worth recording because it is the argument Section 14 predicts. The platform team's first proposal was to raise the pool from 800 to 1,400 connections. It would have cost a larger database instance, and it would have changed nothing structural: the threshold at which the pool saturates would move, and 137 tenants would remain in the domain with whichever large tenant sat in it next. This is the Section 6 point in a real meeting: a bigger pool is a quota with a larger number.

### The decision, and its options priced

| Option | Cost | Effect on the 23 tenants |
|---|---|---|
| Raise the pool to 1,400 | Larger database instance; no blast-radius change | Deferred, not removed: Harbour Freight's batch is growing 20% a year |
| Per-tenant connection pools | Idle connections per tenant - 140 pools of a useful size is not cheaper than 800 shared | Improved, at the cost of the multiplexing benefit the pool exists for |
| Move the cut-off for the 3 largest clients to 16:00 | A commercial negotiation | Rejected: the cut-off is the clearing window's, and the clients' payroll deadlines are fixed |
| Split the domain: a dedicated cell for the 3 burst tenants | New app tier, database cluster, queue and routing; 19% more monthly infrastructure; 6 weeks of work | Removed for the 137, unchanged for the 3 |

Cymbal Bank chose the fourth - a bridge: silo at the compute, data and queue layers for 3 tenants carrying 44% of volume, pool for the remaining 137. Harbour Freight, and two others, moved into their own cell with their own connection pool, their own database cluster and their own queue.

### Measured after the split

Ninety days later, with the tenant and cell labels finally propagated into the telemetry:

| Population (illustrative, 90-day measurement) | Before | After |
|---|---|---|
| The 23 tenants that submitted at the cut-off | 99.63%-99.72% | 99.94%-99.97% |
| Mean across tenants | 99.94% | 99.99% |
| Median tenant | 99.998% | 99.999% |
| Harbour Freight | 99.99% | 99.99% |
| Worst tenant | 99.63% | 99.93% |
| Tenants below the contractual 99.9% | 23 of 140 | 0 of 140 |
| Platform, request-weighted | 99.98% | 99.99% |

Two rows deserve attention because they are the honest parts of the story.

**Harbour Freight's availability did not change.** It was never the tenant being starved; it was the tenant doing the starving. Isolation does not improve the offender's number. It improves the number of the tenants who were sharing a domain with the offender - which is precisely the thesis, and it is why the business case had to be made to the account team and not to the largest client: the largest client had 99.99% before and after, and paid nothing for the change.

**The platform's headline number changed least of all** - from 99.98% to 99.99%, a movement of one one-hundredth of a percentage point, while the 23 tenants in the tail moved from 2.5x to 3.7x their error budget to zero budget breaches. The number that would have justified the spend was invisible; the number that justified the spend was the count of tenants in the worst band, published weekly.

### The cost, stated plainly, and the thing the split did not fix

The costs were real and were approved in a budget line with an owner: 19% more monthly infrastructure for the platform; six weeks of engineering for the cell, the routing, the per-tenant dashboard and the runbook changes; and four new operational obligations - per-cell upgrade waves, a version skew window during the first release after the split (two cells on different versions for five days), a new routing entry per cell on the shared floor, and a per-tenant availability report that a named engineer owns.

The split also exposed the thing it did not fix. Before committing to the cell design, Cymbal Bank ran a restore drill: *restore tenant 41 to 13:59 yesterday.* The attempt failed in four hours and twenty minutes, because the shared schema has no per-tenant unit of restore - the point-in-time restore is a whole-database operation, and the merge back into the live database is a manual filtered write that had never been rehearsed. After the split, the three tenants in the cell can be restored individually in about twenty-five minutes each. **The remaining 137 tenants still cannot be restored individually**, because their isolation model did not change: the split fixed availability and left the restore exactly where it was. That is Section 10's argument in the form a bank meets it - availability and isolation are two decisions, and fixing one does not fix the other, however much the ticket says "improve tenant isolation".

### The decision that changed

The decision that changed was not "add capacity". It was **"stop treating 99.99% as a property of the platform"**. Once that was said out loud, three things followed that had been stuck: the sales deck replaced the platform figure with a per-tenant measured figure and named the cell a tenant would sit in; the weekly report added the fifth-percentile and worst tenant alongside the mean; and the domain question - which tenants share a failure domain, and who decided - became a line in the architecture decision record with a named owner rather than an emergent property of a connection pool.

That is the thesis in the form a bank meets it. The estate did not become smaller or less redundant. It became specific about whose availability had been bought, and with whose company.
---

## 16. The Claims Audit

Every substantive claim in the guide, its source, its date, its kind and its status. **Status legend:** ✅ established from a primary source read in this pass; ❌ rejected - a circulated claim the sources do not support, or a claim this guide argues against on the record; ⚠ flagged - plausible or partly supported but not verified, or a tension in a primary source. All dates below were checked on **2026-12-21**. Prose punctuation in this guide is ASCII; punctuation inside quotations has been normalised to ASCII (em dashes rendered as ` - `, curly quotes as straight quotes).

| Claim | Source | Date | Kind | Status |
|---|---|---|---|---|
| The AWS Well-Architected SaaS Lens has a printed publication date of April 4, 2023 | SaaS Lens, front page | 2023-04-04, retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| The SaaS Lens's Change management and Failure management pages both consist of the sentence "There are no reliability practices unique to SaaS applications." | SaaS Lens, Change management; Failure management | retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| The SaaS Lens reliability pillar asks SaaS REL 1 "How do you limit an individual tenant's ability to impose load that might impact availability for other tenants of your system?" and REL 2 and REL 3 | SaaS Lens, Foundations | retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| "Reliability issues in a multi-tenant environment can easily cascade through your system and, potentially, impact the experience of all of your customers." | SaaS Lens, Foundations | retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| "if each of these tiers are allowed to impose any level of load on the system, we might find that the basic tier is impacting the reliability of a premium tier tenant" | SaaS Lens, Foundations | retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| Silo, pool and bridge are defined by AWS: silo = "tenants are provided dedicated resources", pool = "tenants share resources", bridge = "some of the system is implemented in a silo model and some is in a pooled model" | SaaS Lens, Silo, Pool, and Bridge Models | retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| The three models "can be applied in combinations to enable the most efficient consumption of infrastructure resources" | SaaS Lens, Software and architecture patterns | retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| "Crossing this boundary in any form would represent a significant and potentially unrecoverable event for a SaaS business." | SaaS Lens, Tenant Isolation | retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| The SaaS Tenant Isolation Strategies whitepaper is now labelled "for historical reference only. Some content might be outdated and some links might not be available." | AWS whitepaper, Notices page | copyright 2023, retrieved 2026-12-21 | Primary, AWS whitepaper | ✅ |
| The whitepaper's tenets include "Isolation is not optional", "Authentication and authorization are not equal to isolation", "Isolation enforcement should not be left to service developers" | AWS Partner Network blog, Tod Golding, announcing the whitepaper | no publication date printed as retrieved; image assets dated 2020-09; retrieved 2026-12-21 | Vendor blog quoting whitepaper | ✅ as text; ⚠ on date |
| "siloed microservices for higher tier tenants, eliminating any noisy neighbor considerations for these specific services" | SaaS Lens, Monitoring | retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| "Even if your system could accommodate the load of these tenants, you might choose to limit this load purely based on cost or business considerations." | SaaS Lens, Monitoring | retrieved 2026-12-21 | Primary, AWS Lens | ✅ |
| AWS describes API Gateway per-tier keys as being "connected to usage plans that have different SLAs" | SaaS Lens, Foundations | retrieved 2026-12-21 | Primary, AWS Lens | ✅ as text; ⚠ wording uses SLA for a rate limit |
| Amazon SQS fair queues detect noisy neighbours by concurrency share and processing time share, using thresholds of 10% and at least 30 in-flight messages, and "these thresholds are approximate" | SQS Developer Guide, How SQS fair queues work | feature page dated 2025-07-20; retrieved 2026-12-21 | Primary, AWS docs | ✅ |
| "Noisy neighbor messages are not dropped or throttled. Their dwell time rises while quiet-tenant messages are prioritized" | Same | retrieved 2026-12-21 | Primary, AWS docs | ✅ |
| "Instead of viewing isolation as a discrete property, consider it a spectrum." | Azure Architecture Center, Tenancy models | last updated 2026-11-16, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| "If you use a single set of shared infrastructure, a problem with one component can result in an outage for all of your tenants." | Same | last updated 2026-11-16, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| "Intuitively, you might want to avoid sharing any resources, but that approach quickly becomes expensive as your business scales and you onboard more tenants." | Same | last updated 2026-11-16, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| Single-tenant stamps "provide the highest level of isolation and help to avoid the noisy neighbor problem"; the main drawback is infrastructure cost; "You must also provision resources to handle the tenant's peak workload." | Azure Architecture Center, Architectural approaches | last updated 2025-06-24, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| "Single-tenant stamps often work well with a few tenants. As your number of tenants grows, managing a fleet of single-tenant stamps becomes more difficult." | Same | last updated 2025-06-24, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| The noisy neighbour problem also occurs "when each individual tenant consumes only a small portion of the system's capacity" but the combined usage peaks | Azure Architecture Center, Noisy Neighbor antipattern | no last-updated date printed as retrieved, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| "Sharing a single resource inherently carries the risk of noisy neighbor problems that you can't completely avoid." | Same | retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| Triggers for higher data isolation include tenants needing their own encryption keys, individual backup and restore policies, and different geographical locations | Azure Architecture Center, Storage and data | last updated 2026-08-21, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| "Avoid forking or providing customized infrastructure for individual tenants. Customized infrastructure inhibits your ability to scale, to test your solution, and to deploy updates." | Same | last updated 2026-08-21, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| Placement may be "randomly, geographically, or by filling up a single instance and then starting another instance, also known as bin packing"; deployments are "sometimes referred to as supertenants or stamps" | Azure Architecture Center, Tenancy models | last updated 2026-11-16, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| Session cookies can reduce tenant-mapping overhead; a DNS change during migration "might take time to propagate to clients, depending on the time-to-live (TTL)" | Azure Architecture Center, Map requests to tenants | date not printed as retrieved, retrieved 2026-12-21 | Primary, Microsoft docs | ✅ |
| "Although Kubernetes cannot guarantee perfectly secure isolation between tenants, it does offer features that may be sufficient for specific use cases." | GKE documentation, Cluster multi-tenancy | retrieved 2026-12-21 | Primary, Google docs | ✅ |
| Per-tenant virtual control planes solve "noisy neighbors in the control plane, uncontrollable blast radius of policy misconfigurations, and conflicts between cluster scope objects"; but "per-tenant control planes do not solve isolation problems in the data plane, such as node-level noisy neighbors or security threats." | Kubernetes documentation, Multi-tenancy | last modified 2025-05-22, retrieved 2026-12-21 | Primary, Kubernetes docs | ✅ |
| "Superusers and roles with the BYPASSRLS attribute always bypass the row security system"; "Table owners normally bypass row security as well", subject to FORCE ROW LEVEL SECURITY | PostgreSQL 19 documentation, Row Security Policies | PostgreSQL 19 current, retrieved 2026-12-21 | Primary, project docs | ✅ |
| "Operations that apply to the whole table, such as TRUNCATE and REFERENCES, are not subject to row security." | Same | retrieved 2026-12-21 | Primary, project docs | ✅ |
| PostgreSQL documents a concurrency race in which a row security policy expression is evaluated against a stale snapshot and permits a row already modified by another transaction | Same | retrieved 2026-12-21 | Primary, project docs | ✅ |
| Cloud Spanner SLA: Multi-Regional and Dual-Regional instances >= 99.999%, Regional instances >= 99.99% (>= 99.95% in Stockholm); determined "per Project per Region" | Google Cloud, Cloud Spanner SLA | page last modified 2026-10-14, retrieved 2026-12-21 | Primary, provider SLA | ✅ |
| The Spanner SLA excludes errors "that resulted from quotas applied by the system or listed in the Documentation or Admin Console", states the financial credit is the "sole and exclusive remedy", and caps aggregate credits at 50% of the amount due | Same | retrieved 2026-12-21 | Primary, provider SLA | ✅ |
| The Spanner SLA makes client back-off a condition of the measurement: errors from repeated identical requests do not count "unless they conform to the Back-off Requirements" (1s minimum, exponential to 32s) | Same | retrieved 2026-12-21 | Primary, provider SLA | ✅ |
| Google's Spanner multi-tenancy guidance describes instance, database, table and row data patterns and states the service provides "an availability SLA of 99.999%" | Google Cloud, Implement multi-tenancy in Spanner | retrieved 2026-12-21 | Primary, Google docs | ✅ as text; ⚠ inconsistent with the SLA page |
| Amazon S3 SLA: "applies separately to each account"; "commercially reasonable efforts" to meet a Monthly Uptime Percentage; credits tiered from less than 99.9%; Service Credit is the "sole and exclusive remedy" | Amazon S3 Service Level Agreement | last updated 2023-11-28, retrieved 2026-12-21 | Primary, provider SLA | ✅ |
| The repository has 711 markdown files; 70 contain `multi-tenant`, 138 `tenant`, 34 `tenant isolation`, 4 `noisy neighbor`, 106 `blast radius`, 7 `cell-based` | This repository, measured in this pass | 2026-12-21 | Measurement | ✅ |
| No per-tenant availability figure, and no question asking what availability a given tenant was promised, appears in the SaaS Lens reliability pillar pages read | SaaS Lens, Reliability pillar section | retrieved 2026-12-21 | Absence of evidence in pages read | ⚠ |

### Rejected

**"Silo, pool and bridge is an industry-standard nomenclature."** ❌ It is AWS's, well established in AWS's own documentation and repeated across the industry in blog posts and slide decks, but it is not a cross-provider standard. The six Azure Architecture Center pages read for this pass use a fully-shared to fully-isolated spectrum and deployment "stamps"; Google's Spanner guidance uses instance, database, table and row. A provider adopting the vocabulary is adopting an AWS artefact, and the guide says so where it uses it.

**"The AWS SaaS Lens treats availability as a per-tenant property."** ❌ Two of the three reliability best-practice areas state, in full, "There are no reliability practices unique to SaaS applications." The third (Foundations) contains three tenant-related questions, all of which are about protecting the *system* from tenants. There is no per-tenant availability question and no per-tenant availability figure in any of the six reliability pages read. This is the absence the guide was written about, and it is reported as an absence in specific pages rather than as a claim about AWS's intentions.

**"A quota guarantees the availability of a shared pool."** ❌ Argued against in Section 6 and contradicted by a provider's own documentation: Azure states that tenants each within their own usage can still produce a combined peak that exhausts the system. The arithmetic is in Section 6: either the quota sum fits inside capacity (and the pool is over-provisioned) or it does not (and the sum of compliant tenants can still exhaust it).

**"Multi-AZ resolves cross-tenant interference."** ❌ Zone redundancy protects against causes outside the workload; tenant interaction is a cause inside it, deployed identically into every zone. Section 3's table is the argument; no source was found claiming otherwise, and the claim is rejected as an inference from topology.

**"Per-tenant control planes deliver tenant isolation."** ❌ Contradicted by Kubernetes' own documentation, which states that per-tenant control planes "do not solve isolation problems in the data plane".

### Flagged

**The Google documentation inconsistency.** The Spanner multi-tenancy page states the service provides "an availability SLA of 99.999%" without qualifying the instance type. The SLA page itself grants 99.999% only to Multi-Regional and Dual-Regional instances, and 99.99% to Regional instances (99.95% in Stockholm). A reader who quoted the documentation page would be quoting a promise the SLA does not make for the cheapest instance type. Flagged rather than rejected: the documentation page is not wrong for the instances it is describing, and it does not say which.

**The internal tension in the SaaS Lens.** "There are no reliability practices unique to SaaS applications" sits in the same reliability pillar as three SaaS-specific reliability questions. The two are reconcilable - REL 1-3 are concerns *created* by sharing rather than new practices - but the documents offer no reconciliation, and the effect is that a reader looking for tenant-level reliability guidance is told there is none and then given three items about noisy neighbours. Flagged as a tension in a primary source, not as an error.

**AWS's use of "SLA" for rate limits.** The Foundations page describes usage plans "that have different SLAs" when what is described is a request rate. The slippage matters because the whole subject is the difference between a control and a promise (Section 6).

**The date of the SaaS Tenant Isolation Strategies whitepaper.** The whitepaper's Notices page carries a 2023 copyright; the announcement blog has no printed publication date and image assets dated 2020-09. Neither is a publication date. The guide says "circa 2020-2023" and does not claim precedence over anything.

### The one thing this audit cannot do

It cannot certify that no provider document outside the pages read says something different. Roughly thirty pages were read across AWS, Microsoft, Google, the Kubernetes project and the PostgreSQL project; each provider's corpus is far larger, and each has blog posts, whitepapers and sessions that were not retrieved. What this audit certifies is what those pages establish, dated and attributed; everything else is marked ⚠ or omitted.

---

## 17. What Could Not Be Verified, the Glossary, the Cross-References and the Close

### What could not be verified

**(a) An academic origin for "noisy neighbour".** The term is used as a defined concept by both AWS (SaaS Lens, 2023) and Microsoft (Azure Architecture Center antipattern), and both use it as established vocabulary rather than coining it. No academic paper on the term was retrieved in this pass, so this guide treats it as industry usage with two dated vendor definitions and makes no claim about who first used it. A reader who needs the origin should look to the cloud-computing performance literature directly.

**(b) Salesforce and Auth0-style tenant-isolation writing.** Both were identified as candidates for verification and neither was retrieved. No claim in this guide rests on either, and no wording from either is quoted.

**(c) Any published per-tenant availability statistic.** No provider publishes per-tenant availability, for the obvious reason that it is customer data. The consequence is that the central empirical claim of this guide - that a system-wide number can coexist with a materially worse tenant number - is supported by arithmetic (Section 7) and by the architecture of the measurement (a request-weighted aggregate), not by a published dataset from a real provider. The Cymbal Bank figures in Section 15 are illustrative and labelled as such. **This is the honest limit of the guide: the mechanism is demonstrated, not the prevalence.**

**(d) The publication date and precedence of the SaaS Tenant Isolation Strategies whitepaper.** The blog announcement has no printed date; the whitepaper carries a 2023 copyright and a "historical reference only" label. No precedence claim is made.

**(e) Whether Microsoft uses the silo/pool/bridge vocabulary anywhere.** It was not found in the six Azure Architecture Center pages read. That is an absence of evidence in a sample, not evidence that Microsoft does not use the terms elsewhere, and the guide phrases it accordingly.

**(f) Any quantified rate of cross-tenant harm.** No source read gives a figure for how often one tenant's failure causes another tenant's failure, or how much availability a typical co-tenant population costs. There is no such published statistic that this pass could find, and the guide does not invent one.

**(g) Whether the absence of per-tenant availability guidance in the SaaS Lens is deliberate.** Two of the three reliability areas say there are no SaaS-specific practices; the third contains three SaaS-specific practices that are about protecting the system. Whether this reflects a judgement that availability is not a per-tenant concept, or merely an editorial scoping decision, cannot be determined from the documents. The guide attributes the absence, not a motive.

**(h) All figures in Section 15.** Cymbal Bank is fictional; the 800-connection pool, the 140 tenants, the 99.63%-99.72% band, the 19% cost increase and the four-hour-twenty-minute restore are invented to make the arithmetic visible. None is a benchmark or a measurement of any real estate.

### Glossary

**Blast radius** - the share of a system's function lost when a component fails. For this guide, also the share of a *tenant's* function lost, which is the number the promise is about.

**Bridge model** - AWS's term for a system that is silo in some components or tiers and pool in others. Verified in the SaaS Lens (2023).

**Cell** - an independently failing partition of a workload, sized so its failure consumes a bounded share of total capacity. Engineering convention; not a provider term (see [static_stability_guide.md](static_stability_guide.md)).

**Co-tenant** - any other tenant sharing a failure domain with a given tenant. The population whose size determines the given tenant's availability.

**Correlated failure** - a single cause removing more than one component. In this guide, the cause may be another tenant's workload, synchronised by a business calendar.

**Failure domain** - the set of components that fail together, as observed by the thing making the promise. A claim about correlation, and false at the first correlated failure it missed.

**Fair queueing** - prioritising delivery between tenants by some measure of share, so a heavy tenant's messages are delayed rather than dropped. Documented for Amazon SQS (2025); it is scheduling, not admission control.

**Noisy neighbour** - the mechanism by which one tenant's consumption degrades another tenant's experience of a shared resource. Defined by AWS (SaaS Lens) and Microsoft (Azure antipattern).

**Per-tenant SLO** - a service level objective whose measurement population is one tenant. The only availability claim that corresponds to a per-tenant promise; also the most expensive to measure.

**Placement (pinning)** - the mapping of a tenant to a cell or deployment. Whether a tenant is pinned or floats decides whether a cell is an isolation boundary or merely a capacity unit.

**Pool model** - AWS's term for tenants sharing resources, the classic form of multitenancy.

**Silo model** - AWS's term for tenants receiving dedicated resources, at the level of a component, a database, or a whole stack.

**Tenant** - the unit to which availability is promised. Usually an organisation; sometimes a division of one; sometimes a user. Microsoft's guidance notes a single customer may map to multiple tenants.

**Tenant domain** - the union of the tenant's own domain and every shared dependency its traffic touches. Always larger than its cell, and the domain the promise is actually made against.

**Tenant-aware routing** - routing keyed on tenant identity, carrying a pinning statement and therefore a capacity statement.

### Cross-references

- [static_stability_guide.md](static_stability_guide.md) - static stability, the control-plane/data-plane asymmetry, cell-based design, N-1 arithmetic and the zone-failure test. Owns the mechanism this guide applies to tenants.
- [openshift_workload_availability_guide.md](openshift_workload_availability_guide.md) - OpenShift and Kubernetes workload availability: PDBs, topology spread, quotas, cluster autoscaler, OADP, DR maturity. Owns the platform mechanics this guide does not touch.
- [resilience_engineering_guide.md](../management/resilience_engineering_guide.md) - Hollnagel's safety science, the four abilities, Safety-I and Safety-II, FRAM, ETTO. Owns the resilience theory; this guide links to it and does not restate it.
- [operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) - MAS, PRA/FCA, DORA, BCBS, impact tolerances, important business services, the BCP lifecycle. Owns the regulatory frame; Section 15's bank is a consumer of this guide's decision, not of that framework.
- [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) - messaging-tier recovery: queue-manager state, logs, channels. Owns the queue recovery mechanics.
- [cloud_providers_guide.md](cloud_providers_guide.md) - the provider comparison this guide deliberately avoids.
- [chaos_engineering_guide.md](chaos_engineering_guide.md) - failure injection as a discipline, including experiments that target a single tenant on purpose.
- [capacity_sizing_guide.md](capacity_sizing_guide.md) - the sizing arithmetic behind Section 5's margin argument and Section 15's illustrative pools.
- [architecture_decision_record_guide.md](architecture_decision_record_guide.md) - the format for recording the domain decision this guide argues has to be an explicit one with a named owner.

### The Close

The argument, in order.

High availability wants shared resources because redundancy is a fixed cost that pooling amortises; multitenancy promises that resources are not shared in the way that matters. The two forces are not reconciled by a cleverer load balancer. They are reconciled by one decision - where the shared failure domain is allowed to be - and SLO, cost, blast radius, restore, rollback and contract wording all follow from it.

The reason the decision cannot be avoided is arithmetic. A domain's failure minutes are shared by everyone in it, so a tenant's availability is a function of how many co-tenants it has, and redundancy inside the domain does not change that function because the co-tenant's workload is a cause inside the domain. Three Availability Zones address infrastructure correlation and nothing about workload correlation; the pool is shared across all three by construction. The shared floor - directory, identity, DNS, certificates, entitlements, configuration - is the largest blast radius in any estate and is not reduced by siloing the compute above it; isolation below the floor increases the floor's leverage.

The promise that gets made, meanwhile, is narrower than it sounds. A provider SLA is scoped to a billing unit, remedies with a credit, and excludes the quotas the provider applies. An availability figure in a sales deck is an internal target presented as an achievement. An aggregate is a weighted mean in which the largest tenants have the most influence and the smallest have none, so the tenant at 97% moves the platform number by 0.012 points and appears nowhere. The only number that corresponds to the promise is a per-tenant number in a stated unit of work, reported next to the fifth percentile and the worst tenant, and it almost never is.

The quota is the control that everyone reaches for and it cannot carry the weight. It bounds arrival rather than residence, it is set commercially, its sum cannot both fit inside capacity and be generous, it is bypassed by locks and long transactions, and when it fires it fails the tenant it is applied to while sitting outside the provider's own SLA. Fair queueing is better and is still scheduling rather than admission, and it only exists where there is a scheduler - which a row lock is not.

The data layer is where the claim becomes testable, and it tests two different things. Per-tenant restore proves whether the isolation model is real; the only honest way to find out is to run it, and the answer is usually that the shared schema can restore the database and not the tenant. Cross-tenant leakage is the failure availability cannot fix, because availability is a promise about time and isolation is a promise about space; a system can be restored to service and still be finished. The isolation model chosen for the schema also decides whether rollback exists, whether per-tenant upgrade exists, and whether RPO means anything per tenant when the lost writes belong to specific customers.

The case against is strong and the guide prints it: isolation is expensive and recurring, dedicated-for-everyone is unaffordable, per-tenant SLOs are often promises nobody needs, over-segmentation adds control-plane dependencies and concentrates the shared floor, and the cheapest intervention is usually to separate the peak or bulkhead the pool rather than to split the domain. The decision ledger in Section 14 is this guide's actual position: the tension does not resolve in general, it resolves in an architecture decision record with a cost on both sides and a named owner, and the one thing that is not defensible is to keep quoting an average to a tenant who is in the tail.

**an availability number for a multitenant system is an average over tenants; the architecture is the decision about who is in the denominator.**
