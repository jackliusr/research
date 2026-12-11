# The Architecture That Keeps Real-Time Payment Systems Running at Billions of Transactions a Month

> **Author:** Jack Liu Shurui - Solution Architect at Cymbal Bank, Singapore
> **Context:** Banking Domain / Payments Infrastructure - the *scale* half of a real-time payment system. The topic is not the payment lifecycle, not the rail taxonomy and not the repair queue; it is what changes in the architecture when the same payment flow has to clear a billion transactions a month without lying to anybody. The decoder (the hot path, the idempotency key, the partition key, backpressure, admission control, the cell, active-active, headroom, the settlement file), the arithmetic of mean versus peak, the minimum synchronous work an authorisation can afford, state placement and write-ahead discipline, partitioning and the hot key, idempotency as a correctness mechanism rather than a caching trick, backpressure and the ethics of the honest no, cells and the ownership-not-merge rule for failover, a latency budget that sums to a stated scheme window, reconciliation at volume, capacity and headroom arithmetic, six bounded failure modes, and a fictional Cymbal Bank worked example in which a correct architecture fails at one named seam.
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Primary Sources:** the European Payments Council SEPA Instant Credit Transfer page (the ten-second funds-availability rule, the November 2016 rulebook, the November 2017 go-live, the Instant Payments Regulation (EU) 2024/886 obligations effective 9 January 2025 and 9 October 2025, and the 2025 rulebook version 1.1); Pay.UK's Faster Payment System page (day-and-night, 365 days a year since 2008, payments up to GBP 1m, and the operator-disclosed 2025 figure of 5.55 billion transactions with a value of GBP 4.84 trillion); the Federal Reserve's FedNow Service page (live 20 July 2023, designed for uninterrupted 24x7x365 processing on a 24-hour business day, intraday credit available, receive-only participation offered, page last updated 20 July 2023). All three opened 2026-12-11. Every other number in this guide is arithmetic performed in front of the reader from stated assumptions, or is explicitly illustrative and labelled as such.
> **Last Updated:** December 2026

---

### Table of Contents

1. [The Overview, the Decoder, and the Measured Gap](#1-the-overview-the-decoder-and-the-measured-gap)
2. [The Arithmetic of the Claim: Mean, Peak, and Why Only the Peak Matters](#2-the-arithmetic-of-the-claim-mean-peak-and-why-only-the-peak-matters)
3. [The Hot Path: The Minimum Synchronous Work](#3-the-hot-path-the-minimum-synchronous-work)
4. [Where the Payment Lives: State Placement](#4-where-the-payment-lives-state-placement)
5. [Partitioning: The Key That Decides Everything](#5-partitioning-the-key-that-decides-everything)
6. [Idempotency as Load-Bearing](#6-idempotency-as-load-bearing)
7. [Backpressure and Admission Control](#7-backpressure-and-admission-control)
8. [Availability: Cells, Active-Active, and Ownership](#8-availability-cells-active-active-and-ownership)
9. [The Latency Budget](#9-the-latency-budget)
10. [Reconciliation at Volume](#10-reconciliation-at-volume)
11. [Capacity and Headroom](#11-capacity-and-headroom)
12. [Failure Modes and Their Bounded Responses](#12-failure-modes-and-their-bounded-responses)
13. [The Cymbal Bank Worked Example](#13-the-cymbal-bank-worked-example)
14. [The Claims Audit](#14-the-claims-audit)
15. [What Could Not Be Verified](#15-what-could-not-be-verified)
16. [Glossary, Cross-References, and Closing Summary](#16-glossary-cross-references-and-closing-summary)

---

## 1. The Overview, the Decoder, and the Measured Gap

At a billion transactions a month a real-time payment system is not a fast system. It is a system that has decided, in advance and in writing, what it will abandon when something breaks. That sentence is the whole argument of this guide, and the rest of the pages are the work of making it true rather than rhetorical.

The intuition most people carry is that scale is a performance problem: you buy more machines, you shard more finely, you cache more aggressively, and the p99 goes back to where it was. That intuition is roughly correct for a read-heavy catalogue service and roughly wrong for a payment system, because the two have different failure semantics. A catalogue that serves a stale price is embarrassing. A payment system that half-processes a payment is a liability with a customer attached to it, a scheme violation, and an accounting difference that somebody will have to explain to an auditor. Throughput in a payment system is bought with parallelism, and parallelism is bought by giving up the ability to reason about any single payment as a single thing. Availability is bought by being willing to fail a payment honestly rather than process it partially. Both are choices about what to abandon, and both should be written down before the incident, not during it.

So the design question at this volume is never "how do we avoid failure". At a billion transactions a month something is always broken: a cell, a dependency, a network path, a scheme endpoint, a hot merchant, a reconciliation feed. The design question is what the blast radius of that breakage is, and what the customer sees while it happens. A system at this scale is defined by its bounded failure modes, not by its best-case latency. The best-case latency of a badly bounded system is also excellent, right up until the moment it is catastrophic.

### 1.1 The decoder

Nine terms carry the argument. They are defined here in one pass so that the later sections can use them without re-explaining, and each definition is written as a design commitment rather than a dictionary entry.

**Hot path.** The set of synchronous steps a payment must traverse between the customer pressing send and the system returning a decision. Everything on the hot path is paid for on every single payment, in latency and in availability exposure. The hot path is the most expensive real estate in the bank, and the discipline of this guide is that it stays small.

**Idempotency key.** A caller-supplied identifier that makes a retried request a repeat rather than a second payment. It is the mechanism that lets an unreliable network carry a reliable instruction. Section 6 argues that at volume this is not a nicety but the correctness core of the system.

**Partition key.** The value that decides which shard, partition, cell or queue owns a payment's state. It determines what scales together, what fails together, and what contends with what. Section 5 argues that the only defensible choice is a key derived from the payment identity, and that everything else is a future incident.

**Backpressure.** The mechanism by which a downstream component tells an upstream component to slow down, instead of accepting work it cannot finish. Absent backpressure, a queue absorbs the mismatch silently and then converts a latency problem into a total failure at the moment it fills.

**Admission control.** The decision, taken at the front door, about whether to accept a payment at all. It is where a system chooses to say no early and cheaply rather than late and expensively.

**Cell.** A self-contained unit of infrastructure - compute, storage, state - that serves a subset of traffic and can fail without taking the rest with it. The cell is the unit of blast radius. Section 8 argues that cells are the only structure that makes failure bounded at this scale.

**Active-active.** A topology in which two or more sites or cells serve traffic simultaneously, each owning a subset of the state. It is not the same thing as two copies of the state, and confusing the two is the subject of failure mode (c).

**Headroom.** The gap between what the system can do and what it is being asked to do, measured at the worst moment rather than the average one. Section 11 treats headroom as a feature with a purchase price, not as slack to be optimised away.

**Settlement file.** The periodic, authoritative, batched statement from the scheme or clearing house of what actually moved. It is the ground truth against which the real-time state is reconciled, and it arrives hours after the customer has already been told yes. Section 10 is about the gap between the two.

### 1.2 The measured gap

This guide exists because the vocabulary above is largely absent from the payments guides in this repository, while being abundant in the technology guides next door. That claim was measured rather than asserted. On 2026-12-11, in this repository, case-insensitive matching (`grep -Eic`) over the three payments guides produced the following.

| Pattern | `banking/payments_hub_guide.md` (946 lines) | `banking/payment_rails_guide.md` (723 lines) | `banking/payment_exception_repair_processing_guide.md` (1,100 lines) |
|---|---|---|---|
| `throughput\|TPS` | 3 | 1 | 2 |
| `latency\|p99` | 2 | 0 | 1 |
| `shard\|partition` | 0 | 0 | 0 |
| `backpressure\|load shed` | 0 | 0 | 0 |
| `availability\|failover` | 6 | 13 | 0 |
| `\bDR\b` | 4 | 1 | 0 |
| `idempoten` | 10 | 0 | 2 |
| `reconcil` | 33 | 6 | 24 |

Three readings of that table matter, and one of them is a warning about how such tables lie.

First, the guide that owns the payment lifecycle - the hub guide, with its state machine, its transformation layer and its routing - has **zero** occurrences of `shard` or `partition` and **zero** of `backpressure` or `load shed`. It has three mentions of throughput and two of latency across 946 lines. The guide is not deficient in its own subject; it is simply written about a single payment, not about a billion of them.

Second, the neighbouring shelves are the same. The rails guide has no `idempoten` at all and no partitioning vocabulary. The exception guide, which is the most operationally sophisticated of the three, has two mentions of idempotency and twenty-four of reconciliation, and nothing about sharding or backpressure.

Third, the false friend. The naive pattern `availability|failover|DR` returns **38** matches on the hub guide, and that number is wrong. With `-i`, the token `DR` matches the letters inside ordinary words such as "hundred" and "drive". The word-boundary count `\bDR\b` is 4, so the combined honest count is 10 and the crude pattern inflates by **28**. The same trap sits shelf-wide: the crude pattern `UPI|PIX|EPS` matches 599 files, which is a false-friend disaster, because `EPS` matches inside words and `pix` matches `pixel`. The word-boundary pattern `\b(UPI|PIX|EPS)\b` matches 49 files. Anybody who quotes the first number has measured the wrong thing and does not know it.
Shelf-wide the picture is the same, and the numbers are worth stating plainly because they are the reason this guide was written rather than linked. Across the 701 `*.md` files in this repository, counting files that match at least once: `throughput` 235, `reconcil` 332, `shard|partition` 186, `idempoten` 132, `exactly-once` 65, `real-time payment` 39, and `billions` 72 - of which 44 also contain `payment`.

Read those counts correctly and they say something uncomfortable. The words exist everywhere. Throughput lives in the Kafka guides, partitioning lives in the database guides, backpressure lives in the infrastructure guides, and "exactly-once" lives in the stream-processing guides. Reconciliation lives in the accounting and control guides. What does not exist is the join: the pages where partitioning and idempotency and backpressure are discussed *as properties of a payment system at volume*, with the consequences for a customer and a scheme and a settlement file attached. That join is this guide's reason to exist.

The honest reading also requires the false-friend caveat repeated at shelf level, because three of those counts are softer than they look. `reconcil` matches accounting and data reconciliation generally, not payment reconciliation. `shard|partition` matches database and Kafka guides where the word describes a storage layout, not a blast radius. `billions` matches marketing prose - "billions of events", "billions of rows" - at least as often as it matches a transaction count. Crude counts mislead in both directions: they inflate coverage that is not there, and they hide the absence of the specific argument.

### 1.3 The thesis

Stated once, plainly, so that the remaining fifteen sections can be read as its defence:

> At billions of transactions a month, a real-time payment system is not a fast system - it is a system that has decided in advance what it will abandon when something breaks. Throughput is bought with parallelism; availability is bought with the willingness to fail a payment honestly rather than half-process it. At that volume something is always broken, so the design question is never how to avoid failure but what the blast radius is and what the customer sees while it happens. A system at this scale is defined by its bounded failure modes, not by its best-case latency.

Every section that follows is an instance of that claim. The peak arithmetic in Section 2 shows why the mean is not a design case, which is the same as saying the system is designed for the hours when it is already partly broken. The hot path in Section 3 is a list of what the system refuses to do synchronously, which is a list of abandonments. Idempotency in Section 6 is the mechanism that makes an honest retry possible. Backpressure in Section 7 is the mechanism that makes an honest refusal possible. The failure modes in Section 12 are six ways a system that never decided what to abandon ends up abandoning everything at once.

### 1.4 The boundary

Three neighbouring guides own three adjacent subjects, and this guide does not restate them.

**`banking/payments_hub_guide.md`** owns the payment lifecycle: the state machine from initiation to settlement, message transformation between ISO 20022 and rail formats, routing and orchestration, the hub's position between channels and rails. When this guide says "a state transition", it means a transition in that guide's state machine and does not re-derive the states. What the hub guide does not own, and this guide does, is what happens to that state machine when it runs on many partitions at once and one of them is unavailable.

**`banking/payment_rails_guide.md`** owns rail selection and the rail layer: the taxonomy of card, ACH, real-time, wire and cross-border rails, the message standards, clearing and settlement mechanics, and the head-to-head comparison that supports choosing a rail. When this guide cites the EPC ten-second window, it is using the rails guide's subject as a constraint, not re-describing the scheme.

**`banking/payment_exception_repair_processing_guide.md`** owns everything after something has already gone wrong: returns, recalls, reversals, the repair queue and its maker-checker controls, suspense and unapplied funds, investigation cases, and the metrics that are gamed. This guide's reconciliation section stops at the point where a break becomes a case; the case itself belongs to the exception guide.

The seam between this guide and all three is deliberate. They describe a payment as a thing with a lifecycle, a rail and a repair path. This guide describes a payment as one of a billion things happening at once, and asks what the system is prepared to lose.

---

## 2. The Arithmetic of the Claim: Mean, Peak, and Why Only the Peak Matters

The claim that a real-time system is a system of abandonments follows from one piece of arithmetic that is easy to state and easy to skip: the mean is never the design case. This section performs that arithmetic in front of the reader. Every input is labelled either `[operator-disclosed]`, `[stated assumption]` or `[arithmetic]`. Nothing here is an industry statistic, and no figure in this section describes any real operator's measured throughput.

### 2.1 From a monthly count to a mean rate

Start with the headline number this guide is named for: one billion transactions a month.

```
1,000,000,000 transactions / month
  / 30.44 days per month          = 32,851,000 payments per day   [arithmetic]
  / 86,400 seconds per day        =      380 payments per second  [arithmetic]
```

380 TPS. That is the number a capacity plan written by an optimistic person will contain, and it is arithmetically correct. It is also, for design purposes, close to meaningless, because the system does not receive a smooth 380 payments every second for 2,630,016 seconds. It receives a shape.

The same arithmetic applied to a real operator-disclosed count gives a sense of the scale of the problem rather than of any operator's performance. Pay.UK discloses that in 2025 the Faster Payment System processed 5.55 billion transactions `[operator-disclosed, 2026-12-11]`. Dividing that annual count by twelve months is arithmetic, not a disclosed monthly figure:

```
5,550,000,000 transactions / 12 months  = 462,500,000 per month   [arithmetic]
  / 30.44 days                          =  15,193,000 per day      [arithmetic]
  / 86,400 seconds                      =         176 per second   [arithmetic]
```

176 TPS mean for a national instant rail that has been running since 2008. The mean is small. The peak is not, and the gap between them is where the entire architecture lives.

### 2.2 Building a peak from stated assumptions

The peak-to-mean multiplier cannot be looked up, because no operator publishes the shape of its intraday curve in a form you can cite. It can be constructed from three assumptions that are individually defensible and jointly conservative. Each is stated, and each is labelled as an assumption rather than a measurement.

**Assumption 1, intraday shape.** Retail payment traffic is not uniform across the day. Assume that the busiest fifteen minutes of a business day carry 3.0 times the rate of the daily average. A factor of 3.0 over a fifteen-minute window implies roughly 3.1% of the day's payments arrive in 1.04% of the day - a concentration that is mild compared with what a lunchtime or salary-credit peak actually looks like. `[stated assumption]`

**Assumption 2, payday and month-end concentration.** Assume the last three business days of the month carry 22% of the month's volume, against a uniform expectation of 3 / 30.44 = 9.9%. The ratio is 2.22. `[stated assumption]`

**Assumption 3, festival and campaign peaks.** Assume a festival week or a major merchant campaign lifts daily volume by 1.6 times the surrounding baseline, for a few days. `[stated assumption]`

Multiply them in the order in which they actually co-occur, because that is the point: a festival can fall on a month-end, and the intraday peak happens every day regardless.

| Step | Operation | Resulting rate | Label |
|---|---|---|---|
| 1 | Monthly count to mean rate | 380 TPS | `[arithmetic]` |
| 2 | x intraday peak factor 3.0 | 1,141 TPS | `[assumption x arithmetic]` |
| 3 | x month-end factor 2.22 | 2,533 TPS | `[assumption x arithmetic]` |
| 4 | x festival factor 1.6 | 4,053 TPS | `[assumption x arithmetic]` |
| 5 | Round to a design figure | about 4,000 TPS peak | `[arithmetic]` |
| 6 | Add a 2x failure reserve for the design point | about 8,000 TPS | `[design choice]` |

That chain is the whole argument of this section. The mean is 380. The peak the architecture must actually survive is about 4,000, which is 10.7 times the mean. The design point, if the system is to keep serving the peak while a cell is down and a retry storm is in progress, is about 8,000, which is 21 times the mean.

A system provisioned for 380 TPS is not "slightly under-provisioned". It is short by an order of magnitude, and it will fail on its first busy Tuesday, before any festival, before any incident. A system provisioned for 4,000 TPS survives the peak and has nothing left when a cell dies. Only the design point of roughly 8,000 has the property that the peak and a failure can coexist, and that property is what "headroom" means in Section 11.

### 2.3 Why only the peak matters

The mean has exactly one use: it is the denominator of the capacity conversation. It has no operational meaning at all. The system does not experience 380 TPS; it experiences the maximum instantaneous arrival rate over every interval in the month, and it experiences that rate at the worst possible moment, because the busiest fifteen minutes of the busiest day of the busiest week is also when the largest number of customers are watching, when the largest number of payments are in flight, and when any latent defect has the largest population to express itself in.

There is a second reason the peak dominates, and it is the one people miss. Queueing is non-linear. A single-server queue at 50% utilisation has a wait of roughly one service time; at 80% it is about four; at 90% it is about nine; at 95% it is about nineteen. The penalty for approaching saturation is not proportional, it is asymptotic. A system running at 80% of its capacity on the mean is running at well over 100% during the peak, which means the queue in front of it grows without bound for the duration of the peak and drains only afterwards. If the peak lasts fifteen minutes and the drain takes forty, the system was unavailable for fifty-five minutes and the mean never noticed.

This is why the arithmetic in 2.2 is not pedantry. It is the difference between a capacity plan that describes a system and one that describes a wish.

---

## 3. The Hot Path: The Minimum Synchronous Work

The hot path is where the thesis is paid for. Every step on it is executed for every payment, so its cost is multiplied by a billion; every dependency on it is a thing that can be down during the peak, so its availability is the system's availability. The design goal is not to make the hot path fast. The goal is to make it short, and then to defend its shortness against the steady pressure of features.

### 3.1 The five things that must happen

A real-time authorisation can be reduced to five synchronous obligations. If any of them is missing, the system cannot honestly answer the customer.

```
  customer request (idempotency key K, debtor, creditor, amount, currency)
        |
        v
  [1] AUTHORITY      does this customer, on this account, have the right
                     to instruct this payment at all? (account status,
                     mandate, channel entitlement, signatory)
        |
        v
  [2] LIMIT          does it fit the limits that apply right now?
                     (per-transaction, daily, velocity, scheme cap,
                     available balance including in-flight holds)
        |
        v
  [3] IDEMPOTENCY    claim K. if K is already known, return the stored
                     decision and stop. otherwise record K with a hash
                     of the request, in a durable store, before any
                     money moves.
        |
        v
  [4] STATE          transition the payment from RECEIVED to ACCEPTED
                     (or REJECTED) in the durable lifecycle record,
                     with the decision and its reason attached.
        |
        v
  [5] DECISION       return an answer the customer can act on: a
                     reference and a yes, or a reason code and a no.
```

Five steps, and note what is not among them: no notification, no general-ledger posting, no analytics event, no case creation, no statement line, no fee accrual, no customer-profile update, no document generation. All of those are consequences of the decision, and consequences can be late. The decision cannot.

| Step | What it proves | Cost class | Failure if absent |
|---|---|---|---|
| Authority | The instruction is legally and contractually valid | Read, cached, bounded staleness | Unauthorised payment, unrecoverable |
| Limit | The funds and the policy allow it right now | Read plus a serialised counter | Over-limit payment, or a false no |
| Idempotency claim | This is one payment, not N | Durable write with quorum | Duplicate payment, unrecoverable |
| State transition | The system's record matches what it told the customer | Durable write, ordered per payment | Divergence between customer and ledger |
| Decision | The customer knows what happened | Serialisation only | A maybe, which is worse than a no |

The last row is the one that gets under-designed. Returning a decision is not the same as returning a correct decision; it is the commitment that the customer's view and the system's view agree. A system that returns "pending" because it could not decide has not avoided the decision, it has deferred it to a customer who cannot act on it.

### 3.2 What must be pushed out, and how far

**Notification.** Telling the customer, the merchant, the beneficiary bank or the regulator that a payment happened is a fan-out operation with an unbounded number of consumers. It runs off an event published after the state transition commits. It is allowed to be seconds late and must be allowed to fail without affecting the payment.

**Ledger posting.** This is the hardest exclusion, because the accounting must eventually be exactly right. The resolution is that the hot path writes an *intent*, not a posting: a durable, ordered record that says "this payment was accepted, for this amount, against this account, under this idempotency key". The posting engine consumes intents and produces postings at its own cadence, subject to its own controls. The intent is the contract; the posting is the fulfilment. `banking/posting_engine_core_banking_guide.md` owns the fulfilment side. What matters here is that the hot path never waits for a general-ledger write, because a general ledger is a shared, serialised, heavily controlled resource and putting it on the hot path makes every payment's latency a function of every other payment's accounting.

**Analytics and monitoring events.** Everything a dashboard wants is downstream. A payment system that emits its metrics synchronously has made its observability a dependency of its availability, which is a category error.

**Fraud scoring, where policy allows.** This is the honest caveat, because for authorised push payment fraud the score is often the point of the control and cannot simply be evicted. The workable compromise is a split: a bounded, pre-computed feature lookup and a small deterministic rule set stay inline, and the model refresh, the case creation, the investigation queue and the model retraining all sit downstream. Where a regulator or a scheme mandates an inline check, the check stays and the budget in Section 9 absorbs it - but it is then a named line item, not an invisible tax.

### 3.3 The discipline of a stable boundary

Every feature request arrives as a small, reasonable addition to the hot path. "Just check the customer's preferred currency." "Just verify the payee against the confirmation-of-payee service." "Just stamp the payment with the campaign code." Each is a few milliseconds in a test environment and each is a new synchronous dependency on the path that a billion payments traverse. Ten such additions turn a five-step path into a fifteen-step path, and no single change owner ever sees the aggregate.

The defence is a written boundary with a test that any proposed addition must pass. Two questions, both of which must be answered yes:

1. Does the customer's immediate yes-or-no depend on this answer? If the payment can be accepted without it and the answer applied afterwards - even if the answer sometimes causes a reversal or a hold - it does not belong on the hot path.
2. Can the answer be produced from state this service already holds or can hold locally, with bounded staleness? If it requires a synchronous call to a system that is not part of the payment's own state, it is a dependency, and every dependency on the hot path is a way for an unrelated outage to become a payment outage.

A useful third test is arithmetic rather than principled: count the synchronous network hops. Each hop costs a round trip plus a tail, and the tail is what fails. A path with four hops has four tails to survive; a path with twelve has twelve. The number of hops is a design property, and it should be reviewed like one - which is to say, with the same seriousness as a schema change, because it is harder to reverse.

The counter-pressure is real and should be acknowledged: the hot path cannot be so minimal that it fails to do its job, and a payment system that accepts everything and decides nothing downstream is not a payment system, it is a queue. The boundary is a judgement, and the point of writing it down is that the judgement is made once, by people who can see the whole system, rather than repeatedly, by people who can see one feature.

---

## 4. Where the Payment Lives: State Placement

A payment is a fact that must survive a machine dying. The question of where that fact lives - which medium holds the authoritative copy at each moment - is the single most consequential storage decision in the system, because it determines both what a failover costs and what a reconciliation break looks like.

### 4.1 The write-ahead discipline

Whatever the medium, one rule is not negotiable: the record of the intent is durable before the effect is external. A payment system that tells the scheme "accepted" before it has durably recorded that it accepted is one crash away from a payment that the scheme believes in and the bank does not.

This is the write-ahead rule, and it is older than any of the technologies in this guide. It has three parts:

1. The intent is appended to a durable, ordered log before any external side effect.
2. The log entry is acknowledged only after it is on stable storage in enough places to survive the loss of one.
3. Recovery replays the log to reconstruct state; state stores are caches over the log, and any state that cannot be reconstructed from the log is state that will eventually disagree with it.

The third part is the one that gets violated, usually for a good reason and always at a cost. A materialised view, a cache, a search index, a read replica - each is a projection, and each diverges silently when the replay path is not exercised. The discipline is to be able to say, for every store in the system, which log it is a projection of and how it is rebuilt.

### 4.2 Four placements and their honest costs

| Placement | What fails when it fails | What it costs | When it is right |
|---|---|---|---|
| **Durable log first** (append-only, replicated, partitioned by payment) | The log's leader for a partition; recovery is a leader election plus replay from the last acknowledged offset | Every write pays a replication round trip; consumers must handle replay and out-of-order delivery across partitions | The default for the intent record and for the event stream downstream consumers read |
| **Database row with WAL** (single authoritative row per payment, transactional) | The primary; failover to a replica with a promotion gap, during which writes are refused or fenced | Contention on hot rows, connection pools as a scarce resource, and a schema that becomes an API | The lifecycle record, where per-payment transactional updates and queries are needed |
| **In-memory plus replicated intent log** | The node; another node rebuilds from the log and takes over the partition, with a short unavailability window during reassignment | Memory is the capacity limit, so the working set must be bounded; correctness depends entirely on the intent log being written first | The hot-path decision state: balances-in-flight, limit counters, idempotency claims |
| **Cache as truth** (a distributed cache is the only copy) | Everything, simultaneously; a cache eviction is data loss and a cache partition is a split brain | Nothing, until it costs everything | Never, for payment state |

The fourth row is included because it is common, and because it is always introduced by a slide that says "we will add persistence later". A cache used as the authoritative store of an idempotency claim means that an eviction under memory pressure converts a duplicate-prevention mechanism into a duplicate-generation mechanism. That failure is silent, it is correlated with load, and it presents as duplicated payments rather than as a cache problem, which is why it takes so long to diagnose.

The second and third rows are the interesting trade. A database row gives you transactional per-payment semantics, familiar tooling, and the ability to ask ad hoc questions - at the price of a shared resource whose failover is measured in tens of seconds and whose hot rows serialise. An in-memory partition with a replicated log gives you predictable single-digit-millisecond decisions and a failover measured in seconds - at the price of a bounded working set and a correctness proof that rests entirely on the log being written before the memory is mutated.

Most systems at this scale end up with both, layered: the in-memory partition is the hot path's working state, the durable log is the truth, and the database row is a queryable projection that is allowed to lag - but never allowed to be the thing a decision is based on. The layering is fine. What is not fine is being unable to say which layer is authoritative for which question, because during an incident that ambiguity is resolved by whoever is loudest.

### 4.3 The cost nobody budgets: reconstruction time

Every placement has a recovery path, and every recovery path has a duration. That duration is a capacity number, not an operational detail, because it determines how long the system runs degraded after a failure.

Reconstructing a partition's in-memory state from a log is bounded by two things: the number of events to replay, and the rate at which the replay can run. If a partition holds 40 million payment events and the replay runs at 200,000 events per second, the rebuild takes 200 seconds, during which that partition's traffic is either refused or served from a colder path. Both are acceptable if they were designed for; neither is acceptable if discovered.

The practical discipline is to keep a snapshot alongside the log so that replay starts from a recent point, and to test the rebuild path on a schedule rather than assuming it. A rebuild path that has never been exercised in production-like volume is a hypothesis, and it will be tested at the worst possible moment by an audience of customers.

---

## 5. Partitioning: The Key That Decides Everything

Partitioning looks like a storage decision and is actually a blast-radius decision. The key you choose determines which payments share a fate: which ones contend for the same lock, which ones fail together when a shard dies, which ones move together when you reshard, and which ones are in flight on the same node when that node is lost.

### 5.1 Why the idempotency key must route the payment

The partition key must be derived from the payment's own identity - the idempotency key, or a deterministic function of it - and not from anything about the parties, the amount, the channel or the time.

The reason is not load distribution. The reason is that every correctness mechanism in Section 6 depends on all requests for one payment landing on the same partition, in the same process, holding the same lock. If a retry of payment P can be routed to a partition that does not hold P's idempotency claim, the claim is checked in the wrong place and the retry becomes a second payment. That is the whole failure. A partition key of `merchant_id` looks reasonable until a merchant's customer retries and the retry, carrying the same idempotency key but a different routing hint, lands elsewhere.

```
  BAD: key = merchant_id
  ---------------------------------------------------------------
  payment P (merchant M, idem key K) --> partition 7
  retry of P (merchant M, idem key K) --> partition 7   [same, by luck]
  but: retry after M's traffic was rebalanced
  retry of P (merchant M, idem key K) --> partition 3   [K unknown here]

  GOOD: key = hash(idempotency_key)
  ---------------------------------------------------------------
  payment P (idem key K) --> partition hash(K) = 7
  retry of P (idem key K) --> partition hash(K) = 7      [always]
```

The corollary is that the idempotency key must be globally unique and stable across retries, which means it must be generated by the client or by the edge, before the first attempt, and carried unchanged through every retry. A key generated inside the service after a timeout is not an idempotency key, it is a sequence number for a new payment.

### 5.2 The hot key

Hash partitioning distributes *counts*, not *value*. A key space with uniform hash distribution can still have a partition that receives twenty times the value of any other, because one participant is enormous. Three participants do this in practice: a very large merchant whose daily settlement is a single account-to-account flow at a scheme's cap, a scheme or clearing-house settlement account that every member posts against, and any internal account used as a suspense or clearing position.

The symptom is specific and recognisable: overall CPU and throughput look comfortable, latency on one partition is four times the others, and the queue depth on that partition grows during defined windows - month-end, settlement cut-offs, a merchant's billing run. The system is not under-provisioned; one partition is.

There are three honest responses and one dishonest one. The honest ones: split the hot participant's traffic by a secondary discriminator that preserves idempotency (for example `hash(idempotency_key)` with the merchant's *aggregate* position computed separately, so the aggregate becomes a different, deliberate problem); reserve capacity for the hot partition by giving it dedicated resources; or move the participant to a dedicated cell and treat it as a tenant with its own capacity plan. The dishonest one is to add partitions and assume the hot key will spread. It will not, because the key is one value.

### 5.3 Resharding is a project, not a setting

Changing the partition count or the key is a data migration with a correctness hazard, not a configuration change. Every payment in flight, every idempotency claim inside its TTL, and every retry that might arrive with an old routing decision has to be handled across the boundary.

The hazard is not moving bytes; it is the window in which two partitions can both believe they own the same idempotency key. During that window, the mechanism that prevents duplicates is itself split, which means the system's duplicate rate during a reshard is a function of how carefully the window was closed, not of how good the code is.

The mitigations are unglamorous: a dual-read period where the old and new locations are both consulted, a fencing token so that only one owner can write, a drain of in-flight payments before the switch, and a TTL that is longer than the migration window so that no claim expires mid-move. Each of those is engineering weeks. That is why the partitioning decision should be made once, with the hot-key analysis done up front, by somebody who has been told that the alternative is a multi-month programme with a duplicate-payment risk in the middle of it.

---

## 6. Idempotency as Load-Bearing

At a billion transactions a month, retries are not exceptional. They are the normal behaviour of every client, every gateway, every load balancer and every scheme adapter in the path, and they are triggered by exactly the conditions - timeouts, resets, slow responses - that a busy system produces most often. A design that treats a retry as an anomaly is a design that has assumed a reliable network, which is not the network it will run on.

The lifecycle of the payment whose retry arrives is the hub guide's subject; `banking/payments_hub_guide.md` owns the states and the transitions, and this section does not restate them. What this section owns is the narrower and more brutal point: the idempotency store is a correctness mechanism, so its failure is a correctness failure, not an availability failure. A system whose idempotency store is unavailable and which "fails open" to keep accepting payments has chosen to accept duplicates rather than refusals. That choice is almost never written down and almost always made by default.

### 6.1 The four things the store must hold

An idempotency record is not a boolean. It needs four fields, and the absence of any one of them produces a distinct class of bug.

**The key.** Globally unique, client-generated, stable across retries. Section 5.1 explains why it must also be the partition key.

**A hash of the request.** This is the field most often omitted and it prevents the most confusing failure. If a client sends key K with amount 100 and then, through a bug or a reuse of the key, sends key K with amount 250, the correct behaviour is to reject the second request as a key conflict, not to return the first response as though it answered the second. Without the stored request hash, the system returns "accepted, reference 12345" for a payment of 250 that it never made. The customer has a confirmation for money that did not move, and the difference surfaces days later as a reconciliation break with no obvious cause.

**The stored response.** Caching the original decision - status, reference, reason code, timestamp - is what allows a retry to receive a byte-identical answer. Returning a *different* answer to a retry, even a correct one ("this payment already exists"), breaks clients that compare responses and produces support tickets from customers who have two confirmations for one payment.

**The state of the in-flight request.** A key that is claimed but not yet decided is a third state, distinct from accepted and rejected. It must be represented explicitly, because the correct answer to a retry during that window is "still processing, here is the reference", not "rejected" and not a second attempt.

### 6.2 TTL, replay window, and the arithmetic of both

The TTL on an idempotency record has to be longer than the longest realistic retry interval, and that interval is not a property of your system alone - it is a property of every client, gateway and scheme adapter between the customer and you, plus whatever a human does when the app shows a spinner.

The safe construction is to derive the TTL from the retry behaviour rather than picking a round number. If a client retries for up to five minutes, if a gateway retries for up to thirty minutes, and if a scheme adapter may replay a message for up to twenty-four hours after a timeout, then the TTL must exceed twenty-four hours plus a margin, and the record must be retained for a period that also covers the reconciliation window in Section 10. A TTL of one hour - a common default because it is a round number - is shorter than a scheme replay window, which means the duplicate-prevention mechanism expires before the duplicate arrives.

The cost of a long TTL is storage, and the arithmetic is worth doing because it is the argument that usually wins. At 380 TPS mean, a 48-hour TTL holds 380 x 172,800 = about 65.7 million records, and at 4,000 TPS peak-shaped arrival the same window holds up to about 691 million if every second were at peak - so size for the realistic mixed rate, not the peak, but size for 48 hours and not one. At a few hundred bytes per record that is a storage line item measured in tens of gigabytes, which is trivial next to the cost of a duplicate payment investigation. Anyone who shortens the TTL to save that storage has traded a rounding error for a class of incident.

### 6.3 What the store must survive

Three failure modes have to be designed for explicitly, because each one silently disables the mechanism.

**Eviction under memory pressure.** If the store is a cache, an eviction is a lost claim, and the next retry creates a second payment. The store must be sized so that eviction cannot happen within the TTL, and it must alarm when its utilisation approaches the point where eviction policy would engage.

**Loss of the store's quorum.** If the store cannot be written, the correct behaviour is to refuse the payment, not to accept it without a claim. Refusing costs revenue in the moment; accepting without a claim costs a duplicate that no one can undo. This is the clearest instance of the thesis in the whole guide: the system decides in advance that it will fail honestly.

**Split ownership during failover or reshard.** If two partitions can both claim the same key, the mechanism is not merely degraded, it is inverted - it will produce duplicates while appearing healthy. Section 8 covers the ownership rule that prevents this; Section 5.3 covers the reshard window.

---

## 7. Backpressure and Admission Control

A queue is a promise to do work later. At a billion transactions a month, that promise is made on every payment, and the only question is whether the system keeps it. An unbounded queue is a promise with no expiry, and it fails in the most damaging way available: it does not fail at all until it fails completely.

### 7.1 How a queue converts a latency problem into a total failure

```
  arrival rate 4,200/s  -->  [ queue: depth grows ]  -->  service rate 4,000/s
                                    |
     t+0m   depth 0        latency 20ms       "healthy"
     t+2m   depth 240k     latency 60s        "degraded, still accepting"
     t+6m   depth 720k     latency 180s       "timeouts upstream, retries start"
     t+8m   queue full     latency n/a        "rejecting everything"
     t+40m  drained        latency 20ms       "healthy again, 900k payments lost"
```

The arithmetic is unforgiving. A 200 TPS deficit against a 4,000 TPS service fills a 720,000-item queue in one hour, and the latency at the back of the queue is the wait for everything ahead of it. Meanwhile the upstream clients time out at, say, thirty seconds, retry, and add their retries to the same queue - so the deficit is not 200 TPS, it is 200 TPS plus the retry multiplier, which makes the queue grow faster precisely because it is already growing.

By the time the queue is full, three separate bad things have happened. Every payment in the queue has already been acknowledged to its client as accepted, so refusing them at the front door now is not a refusal, it is a lost promise. Every client has timed out and retried, so the queue contains duplicates that the idempotency layer will have to absorb. And the system's health check, which measures queue depth or response time, has been failing for minutes, so any orchestrator that restarts unhealthy instances will restart them into an even larger backlog.

That last interaction is worth naming: an autoscaler or restart policy driven by latency, applied to a service whose latency is caused by a backlog, is a machine for converting a backlog into an outage. It is the same shape as failure mode (b) in Section 12.

### 7.2 Shedding as designed behaviour

A system with admission control decides at the front door, in microseconds, whether it has capacity for this payment. If it does not, it says no - with a retryable reason code, at a defined rate, and with a metric that is alerted on, because a shed rate above zero is a business event and not a technical detail.

The mechanics that make shedding work are unglamorous:

- **Bounded queues everywhere.** Every queue has a maximum depth. When it is reached, the producer blocks or the request is refused; it does not grow. A queue with no maximum is a latency bomb with a fuse measured in minutes.
- **Little's law as the budget.** Concurrency equals arrival rate times latency. If the service handles 4,000 TPS at 50 ms, it needs 200 concurrent requests; if latency rises to 500 ms, the same 4,000 TPS needs 2,000 concurrent requests, and if the pool is sized at 400 the service now sheds 80% of its traffic for no reason other than a latency blip. Sizing the pool from the latency budget rather than from the happy-path latency is what stops a blip becoming an outage.
- **Separate pools per dependency.** A slow fraud service must not be able to consume the connections that the authority check needs. Bulkheads are cheap and they are the difference between one degraded feature and a degraded system.
- **A shed order that is a business decision.** When the system must shed, it should shed in a written order: which payment types, which channels, which merchants, in which sequence. That order is a product decision with a customer consequence, so it belongs to the business and it should be reviewed like a limit.

### 7.3 Rejecting a payment versus never accepting it

This is the most important distinction in the section, and it is a distinction about what the customer sees.

**Rejecting a payment** means the system accepted the request, evaluated it, and returned a no. The customer sees a decline with a reason. The scheme sees a clean refusal or nothing at all, depending on where the rejection happened. There is no ambiguity to resolve later, no state to unwind, and no reconciliation break - because the payment never existed as a fact that anyone else believes in.

**Never accepting it** means the request arrived and the system neither decided nor refused: the connection timed out, the queue absorbed it and then dropped it, the gateway returned a 504. The customer sees a spinner and then an error they cannot interpret. The scheme sees a timeout and, depending on the rail and the message, may treat that timeout as unknown rather than as a refusal - which means the beneficiary bank may be waiting for a payment that the sender's bank has already forgotten. The customer's next action is to try again, which is a duplicate if the first attempt actually succeeded somewhere in the middle, and a valid new payment if it did not. Nobody can tell which.

The second is worse in every dimension that matters. It is worse for the customer, who cannot act. It is worse for the operations team, who inherit an unknown rather than a decision. It is worse for reconciliation, because an unknown has to be resolved against the settlement file while a rejection has nothing to resolve. And it is worse for the scheme relationship, because a timeout is a failure of the member's own systems reported in the scheme's metrics.

The design consequence is blunt: a system at this scale should prefer an honest refusal at 3 milliseconds to an ambiguous acceptance that resolves in ninety seconds or never. Shedding is not a failure of the design; it is the design working. The failure is a system that has no way to say no except by dying.

---

## 8. Availability: Cells, Active-Active, and Ownership

Availability in a payment system is not a percentage in a slide. It is the property that when a component fails, the payments that component was responsible for have a defined and honest outcome, and the payments that were not its responsibility are unaffected. Those are two different requirements, and the second is the one that separates a system that degrades from a system that collapses.

### 8.1 The cell as the unit of blast radius

A cell is a complete stack - gateway, decision service, state store, log, and the network paths between them - serving a defined subset of traffic. Cells do not share a database, a log or a cache with each other. The only things shared are the edge routing layer and the settlement-side downstreams.

```
                        +-------------------------------+
                        |   edge / admission control    |
                        |   (routes by partition key)   |
                        +----+----------+----------+----+
                             |          |          |
                    +--------v--+  +----v------+  +v----------+
                    |  CELL A   |  |  CELL B   |  |  CELL C   |
                    | gateway   |  | gateway   |  | gateway   |
                    | decision  |  | decision  |  | decision  |
                    | state+log |  | state+log |  | state+log |
                    +-----+-----+  +-----+-----+  +-----+-----+
                          |              |              |
                          +--------------+--------------+
                                         |
                             +-----------v-----------+
                             | scheme adapters       |
                             | settlement / clearing |
                             +-----------------------+
```

The property that makes cells valuable is not redundancy, it is *containment*. When Cell B loses its state store, the payments it owns have a defined outcome - they are refused, or held with a known reference, or reassigned to another cell under a fencing rule - and the payments owned by A and C never notice. In a single shared cluster, the same failure makes every payment's latency a function of the recovery of a shared resource, and there is no subset of traffic that is unaffected.

The property that makes cells expensive is that they multiply everything: deployments, dashboards, runbooks, capacity plans, and the number of places a configuration error can hide. Six cells is six times the operational surface. That is a real cost and it should be paid deliberately, which is why the number of cells is a function of the failure domains you need to survive and the blast radius you can accept - not of the number of machines you happen to have.

### 8.2 Active-active versus active-passive for payment state

Both topologies are called "high availability", and for payment state they are not remotely equivalent.

| Dimension | Active-active | Active-passive |
|---|---|---|
| Ownership of a payment | Split by partition key; each site owns a disjoint subset | One site owns all of it; the other holds a replica |
| Failover action | Reassign ownership of the failed subset to a surviving site | Promote the replica and redirect all traffic |
| What can go wrong | Two sites believing they own the same key during reassignment | The replica is behind, and the promotion loses the last writes |
| Recovery time | Seconds to tens of seconds, per subset | Minutes, for everything at once |
| Capital cost | Roughly double the compute, since each site must carry the other's peak share | Double the compute, of which half is idle |
| Recovery point | Bounded by the replication lag at the moment of failure, per subset | Bounded by the replication lag for all traffic |
| Operational complexity | High: fencing, ownership registry, split-brain prevention | Moderate, but the failover is a single large event |
| Honest failure mode | Divergent views of the same payment if the ownership rule is wrong | A cold, slow, and possibly stale system for every customer |

The table's last row is the whole argument. Active-active is not more available in principle; it is more available *if and only if* ownership is reassigned and never merged. Active-passive is simpler and its failure is easier to reason about, at the price of a single large recovery event instead of many small ones.

### 8.3 Failover reassigns ownership; it does not merge state

This is the rule that decides whether an outage stays an outage.

A payment has exactly one owner at any instant: one partition, one process, one fencing token. Failover moves ownership from one place to another. It does not combine two places' views, because two views of the same payment are not two opinions to be reconciled - they are a contradiction, and resolving a contradiction by merging produces a state that neither party ever observed.

```
  BEFORE                    DURING                    AFTER (correct)
  A owns K                  A unreachable             B owns K, fenced
  B is standby              B is promoted             A rejoins and learns
                                                      it no longer owns K

  AFTER (incorrect: merge)
  A owns K with state = ACCEPTED
  B owns K with state = REJECTED (promoted during a partition)
  merged state = ??? both were "true" from where they stood
```

The incorrect case is not hypothetical, it is the standard consequence of a network partition combined with an automatic promotion. Site A accepts a payment and tells the customer yes; the link to B breaks; B promotes itself and, having never seen that payment, treats a later retry as a new instruction or as unknown; the link returns; and now two authoritative records exist for one payment with opposite outcomes. Whatever happens next - a reversal, a duplicate, a manual correction - is a reconciliation incident, and it will be discovered not by the system but by a customer or an accountant, days later.

The mechanisms that prevent it are well known and all of them cost availability in the moment: a quorum requirement before accepting a write (so a minority partition refuses rather than proceeds), a fencing token that invalidates the old owner's writes when it returns, and an ownership registry with a single writer. Each of these means that in some failure scenarios the system refuses payments it could technically have accepted. That is the trade, and it is the same trade as Section 7: an honest refusal now, instead of an unresolvable contradiction later.

The organisational version of this rule is worth stating too. During an incident, the instinct to "fail over to the other site and keep going" is usually right; the instinct to "bring up the old site and replay what it had" is usually wrong. Replaying the old site's uncommitted work into a system that has moved on is a merge by another name. The correct action after a failover is to let the returning site rejoin as a follower with no ownership, discard whatever it had not committed, and confirm from the log which payments it had actually accepted.

---

## 9. The Latency Budget

A budget is only useful if it sums. This section builds one, in milliseconds, and then says what cannot fit inside it. The outer bound is a published scheme rule rather than a vendor promise: the European Payments Council states that SEPA Instant Credit Transfer funds are made available on the beneficiary's account in less than ten seconds, and the page records the rulebook published in November 2016 and the scheme operational since November 2017 `[operator-disclosed, 2026-12-11]`.

Ten seconds is the ceiling of the whole system, not the budget of one bank inside it. The clock starts when the payment enters the scheme and stops when the beneficiary's bank has made funds available, and it covers the sending bank's processing, the scheme's processing, the receiving bank's processing, and any retry. A bank that consumes nine of the ten seconds has left nothing for the beneficiary bank and nothing for a retry. That is why a bank's internal budget has to be a small fraction of the scheme window - the exact fraction is a commercial and risk decision, not a technical one, and this guide does not assert any operator's internal target.

### 9.1 A budget that sums to one second

Take an internal target of 1,000 ms at p99 for the synchronous path from request arrival in the bank to the decision returned to the scheme adapter. That leaves 9,000 ms of a 10,000 ms scheme window for the scheme's own processing, the beneficiary bank, retries, clock skew and the tail. The allocation below is illustrative of the method and is `[stated assumption]` throughout; the point is the discipline of allocating, not the specific numbers.

| Stage | What happens | Budget (ms) | Cumulative (ms) |
|---|---|---|---|
| Ingress | TLS termination, request parse, edge routing to the owning cell | 120 | 120 |
| Authorisation and validation | Channel entitlement, account status, request schema and business-rule validation | 60 | 180 |
| Idempotency claim | Durable write with quorum acknowledgement, plus the request-hash comparison | 90 | 270 |
| Authority and limits | Account authority and the limit counters, issued in parallel to the same state partition | 110 | 380 |
| Inline fraud and risk scoring | Bounded feature lookup plus the deterministic rule set; no model training, no case creation | 200 | 580 |
| Sanctions and screening hit-check | Inline check against the current list, with the list refresh out of band | 120 | 700 |
| Ledger intent append | Append to the durable ordered log with quorum acknowledgement; no general-ledger posting | 130 | 830 |
| State transition and decision record | Update the lifecycle record with the decision and its reason | 90 | 920 |
| Response build and egress | Serialise the decision, sign if required, return to the adapter | 80 | 1,000 |

Read the cumulative column as the budget's real content. Each stage's budget is not its average latency; it is the amount of the window it is permitted to consume at the tail. A stage that averages 5 ms and occasionally takes 400 ms has spent its budget, because the p99 is the number that the scheme's clock observes and the customer experiences.

Two structural notes on the table. First, six of the nine stages are reads or local writes; there is exactly one cross-service dependency that is not part of the payment's own state, and it is the screening check. Second, the two largest single line items are fraud scoring and the intent append, which is the correct place for the weight to sit: one is a control obligation, the other is the durability guarantee. If a stage that is neither a control nor a durability guarantee is consuming more than 100 ms of this budget, something has been put on the hot path that Section 3.3 would have evicted.

### 9.2 What cannot be done inside it

The list of operations that must not appear on the hot path is easier to agree on than the list of those that may, because each of these has a natural home downstream and none of them changes the customer's immediate yes or no.

- **General-ledger posting.** Shared, serialised, controlled; the hot path writes intent only.
- **Customer notification** by SMS, push, email or in-app message. Fan-out, third-party dependencies, retries.
- **Statement and balance presentation.** Derived, cacheable, allowed to lag by seconds.
- **Analytics, metrics and dashboard events.** Observability must never be a dependency of availability.
- **Fraud case creation and investigation workflow.** A case is a human queue; it is minutes late by design.
- **Sanctions list refresh and model reload.** The list is versioned and the version is pinned at decision time; the refresh happens out of band.
- **Fee calculation, accrual and billing.** Deterministic from the recorded decision, so it can be computed later from the same inputs.
- **Reconciliation and matching.** Section 10's subject, and it is inherently after the fact.
- **Any call to a system that is not part of the payment's own state**, including address validation, name matching, credit scoring, and customer-profile enrichment, unless a control obligation forces it onto the path.

The budget is also a review instrument. When a new requirement arrives, the question is not "can we fit it in" but "which line does it come out of, and who agreed to that". A budget with no owner becomes a wish within a quarter.

---

## 10. Reconciliation at Volume

Real-time state is what the bank believes. The settlement file is what the scheme says happened. These are two different documents produced by two different systems at two different times, and the entire discipline of reconciliation is about the gap between them - a gap that at this volume is never zero, and is not supposed to be.

### 10.1 Two clocks

A payment is accepted, decided and confirmed to the customer within a second. The settlement file for that payment arrives hours later, batched, netted and formatted for the clearing cycle. In between, the bank's real-time state is the only record, and it is a record held by a system that was, at some point in those hours, possibly degraded.

The consequence is that "the payment succeeded" has two meanings on two clocks. On the real-time clock it means the bank decided yes and told the customer. On the settlement clock it means the scheme moved the money and reported it. A healthy system keeps those two meanings aligned. An unhealthy one has payments that are yes on one clock and absent on the other, and the reconciliation process exists to find them.

### 10.2 You cannot reconcile your way out of a correctness bug

This is the sentence that saves money. Reconciliation detects divergence; it does not prevent it, and it cannot repair a systematic cause. If an idempotency store that was sized for the happy path starts evicting claims under peak load, the resulting duplicate payments will appear in reconciliation as a difference - and every one of them will be individually explainable and individually wrong, because the cause is upstream and will produce more tomorrow. A team that responds by hiring more reconcilers has bought a permanent cost to compensate for a defect that a capacity change would have removed.

The distinction to keep is between *variance* and *defect*. Variance is expected: timing differences between clocks, payments in flight across a cut-off, netting effects, and the ordinary tail of items the scheme reports in the next cycle. Variance has a stable rate and a bounded age. Defect is a change in the rate or the shape: a jump in unmatched items, a cluster on one cell or one currency, a rise in the age of the oldest unmatched item. Variance is managed by process. Defect is escalated to engineering, with the reconciliation data as evidence rather than as the remedy.

### 10.3 The reconciliation that must run when everything looks healthy

The temptation is to reconcile by exception - look only at the breaks, and only when somebody complains. At this volume that is how a divergence grows silently for weeks. The controls that must run every cycle regardless of how healthy the system looks are cheap and specific:

| Control | What it compares | What a failure means |
|---|---|---|
| Count | Payments the bank recorded as accepted versus lines in the settlement file, per scheme window | A missing or extra line; the crudest and most sensitive test |
| Sum | Total value by currency, bank versus scheme, per window | A value error, an FX error, or a mis-sent amount |
| Per currency | Each currency reconciled independently, including its own rounding | A cross-currency contamination that a total would hide |
| Per cell | Each cell's counts and sums against the scheme's view of the same payments | A cell that is silently dropping or duplicating; invisible in a global total |
| Per scheme window | Each cut-off window closed and matched before the next opens | A window that never closed, which corrupts every subsequent total |
| Age of the oldest unmatched item | The distribution of unmatched ages, not just the count | A break that is being rolled forward instead of investigated |

The per-cell row is the one that earns its keep in a cell architecture, and it is the one most often omitted. A global count can balance perfectly while Cell B loses 3% of its traffic and Cell D duplicates 3% of its own - the totals cancel and the customers do not. Reconciling per cell makes the cancellation impossible.

The freshness discipline matters as much as the content. A reconciliation that runs daily against a scheme that settles in cycles will find a break up to a day after the money moved. Where the scheme exposes intraday or per-window positions, matching at that granularity converts a day-late discovery into an hour-late one, and the cost of an hour-late correction is a fraction of the cost of a day-late one, because the customer has not yet built a week of decisions on the wrong balance.

Finally: the reconciliation output has to be a control fact, not a report. A break that is not assigned an owner, an age and a resolution is not being managed, it is being counted. `banking/payment_exception_repair_processing_guide.md` owns what happens from that point - the case, the repair, the suspense entry and the maker-checker control around the correction - and this guide stops at the boundary where a difference becomes a case.

---

## 11. Capacity and Headroom

Headroom is the difference between what the system can do and what it is being asked to do, measured at the worst moment. It is not slack, it is not waste, and it is not a number that a finance function should be allowed to optimise - because the thing it buys is the ability to survive the coincidence of a peak and a failure, and that coincidence is the normal condition of a system at this scale.

### 11.1 Provisioned capacity is not usable capacity

The number on the purchase order is provisioned capacity. The number the system can actually serve while meeting its latency budget during a failure is usable capacity, and it is always smaller. Three deductions separate them.

**Failure-domain reserve.** If the system must survive the loss of one cell, it must be able to serve the whole peak from the remaining cells. With six cells and one lost, five sixths of provisioned capacity is available - a 16.7% deduction before anything else. If the requirement is to survive the loss of a whole site, the deduction is the site's share, which is typically half.

**Skew.** Traffic is never evenly distributed across partitions or cells. A hot merchant, a scheme cut-off, or an unlucky hash puts more load on some cells than their nominal share. If the hottest cell carries 1.25 times its nominal share, the effective capacity is provisioned capacity divided by 1.25, because the hottest cell saturates first and the system is only as capable as its busiest shard.

**Retry amplification.** During partial failure, clients retry. If the effective inbound rate rises by 30% because of retries that the idempotency layer will later absorb, the capacity required to serve the *original* traffic rises by 30%, because the retries consume the same resources before they are deduplicated. The deduplication saves correctness, not capacity.

The formula is therefore:

```
  usable = provisioned
           x (1 - failure_domain_reserve_fraction)
           / skew_factor
           / retry_amplification_factor
```

### 11.2 The arithmetic, with the design point from Section 2

Take the design point of about 8,000 TPS from Section 2.2 and ask what must be provisioned to have 8,000 usable.

| Step | Operation | Result | Label |
|---|---|---|---|
| Target usable at peak, with one cell down | from Section 2.2 | 8,000 TPS | `[design choice]` |
| Skew factor | hottest cell at 1.25x nominal | divide by 1.25 | `[stated assumption]` |
| Retry amplification | +30% inbound during partial failure | divide by 1.3 | `[stated assumption]` |
| Required before deductions | 8,000 x 1.25 x 1.3 | 13,000 TPS | `[arithmetic]` |
| Failure-domain reserve | six cells, one may be lost | divide by 5/6 | `[arithmetic]` |
| Provisioned capacity required | 13,000 / 0.833 | about 15,600 TPS | `[arithmetic]` |

So a system that must serve an 8,000 TPS design point during a single-cell failure on a peak day needs roughly 15,600 TPS of provisioned capacity - almost exactly twice the design point, and about 41 times the monthly mean of 380 TPS.

Now run the same arithmetic on the number a naive plan would use. Provision 8,000 TPS, on the reasoning that 8,000 already covers the design point with room to spare:

```
  8,000 provisioned
    x 5/6 (one cell lost)          = 6,667
    / 1.25 (skew)                  = 5,333
    / 1.3  (retry amplification)   = 4,103 usable
  peak demand                      = 4,000
  headroom at the worst moment     = 1.03x
```

A 3% margin. That is not headroom, it is a coin flip. The system will pass its load test, pass its capacity review, and fail on the first month-end festival that coincides with a cell restart - and the post-incident review will conclude, wrongly, that the failure was caused by the cell restart.

### 11.3 Why a system at its mean is already in trouble

The mean of 380 TPS against 4,103 usable capacity is 9% utilisation, which sounds like an enormous margin and is in fact a misleading number for a different reason: the system is never at its mean for long enough to matter, and utilisation as a planning metric hides the queueing behaviour described in Section 2.3.

The useful discipline is to state capacity in the unit the business understands. Not "we can do 15,600 TPS" but "we can serve the busiest fifteen minutes of the busiest day of the year with one cell down, and still meet the latency budget". The second sentence is a promise that can be tested, reviewed and defended. The first is a number that will be divided by four by somebody building a business case.

Headroom also has a renewal cost that is easy to forget. Capacity that is provisioned but unused still has to be patched, upgraded, security-reviewed and kept on a supported version, and it still counts against whatever commitment the bank has made to a platform. That is the price of headroom, and the alternative to paying it is paying for an incident instead - which is usually more expensive, less predictable, and arrives with a customer-visible headline.

---

## 12. Failure Modes and Their Bounded Responses

Six failure modes account for most of the ways a well-built real-time payment system at this scale stops being available. Each has a mechanism (how it starts), a symptom (what it looks like while it is happening, which is usually not what it is), and a bounded response (the design decision, taken in advance, that limits the damage). The six are not independent; several of them amplify each other, which is why the response to each has to be in place before the others are exercised.

| # | Failure mode | Mechanism | Symptom | Bounded response |
|---|---|---|---|---|
| a | The queue that hides latency until it collapses | Arrival exceeds service rate; unbounded queue absorbs the deficit | Latency climbs slowly, throughput looks fine, then a cliff | Bounded queues, shed at the front door, alert on queue age not depth |
| b | A retry storm against a struggling dependency | Clients retry on timeout; retries add load to the thing that was slow | Dependency sees rising traffic while its success rate falls | Retry budgets, exponential backoff with jitter, circuit breaker, idempotency |
| c | Active-active that merges state on failover | Automatic promotion during a partition; two owners for one payment | Duplicate or contradictory outcomes for the same payment, days later | Fencing tokens, quorum writes, ownership registry, no replay of uncommitted work |
| d | An idempotency store sized for the happy path | TTL shorter than the retry window, or eviction under memory pressure | Duplicate payments correlated with peak load, not with client behaviour | Size for the retry window, alarm before eviction, refuse rather than fail open |
| e | A hot key that shards everything else fine | One merchant, scheme account or clearing position dominates a partition | One partition's latency and queue depth far above the rest | Key on payment identity, reserve capacity for hot tenants, isolate them into a cell |
| f | Headroom counted at the mean | Capacity plan built from the monthly average, deductions ignored | Passes every review, fails on the first peak-with-failure | State capacity as peak-with-failure, apply the usable-capacity formula |
### 12.1 The queue that hides latency until it collapses

**Mechanism.** Arrival rate exceeds service rate by a small margin - 5% is enough. The queue in front of the service absorbs the difference, so nothing appears to be failing: requests are still accepted, the service still returns 200s, and throughput is at capacity. What is growing is the age of the items in the queue, which nobody is alerting on because the alert is on queue depth or on error rate.

**Symptom.** Latency rises linearly with queue age while every other metric looks healthy, and then there is a cliff: the queue hits its maximum, the service starts refusing, upstream clients time out and retry, and the arrival rate rises at the exact moment the service has least capacity. By the time it is visible in an error-rate dashboard, the payments in the queue have already been acknowledged and cannot be refused honestly.

**Bounded response.** Bound every queue. Alert on the age of the oldest item, not on the depth, because depth tells you how much work is waiting and age tells you whether the customer is already gone. Shed at the front door when the age exceeds the latency budget, so that the refusal happens before acceptance rather than after. And size the concurrency pool from the latency budget - Little's law in Section 7.2 - so that a latency blip does not silently reduce throughput.

### 12.2 A retry storm against a struggling dependency

**Mechanism.** A dependency slows down. Its callers time out, and each timeout becomes a retry. The retries are additional load on a component whose problem is that it is already at capacity, so it slows further, so more callers time out. The feedback loop has a gain greater than one, which is what makes it a storm rather than a blip.

**Symptom.** The dependency's inbound request rate rises while its successful response rate falls. Callers report timeouts, not errors, so the dependency looks like it is up. If the callers are in a retry loop with no budget, the traffic can multiply by the retry count - three retries at the gateway and three at the client is nine times the original load.

**Bounded response.** A retry budget: retries are capped as a fraction of total requests (say 10%), and when the budget is exhausted the caller fails fast rather than retrying. Exponential backoff with jitter, so that retries do not arrive in synchronised waves. A circuit breaker that opens on error rate and closes on a probe. And idempotency, so that the retries that do arrive are not additional payments - which caps the correctness damage even when the capacity damage is already done. The counter-intuitive part is that the retry budget must be enforced by the caller, not requested of it, because a client library with a default retry count is a distributed denial-of-service tool with good intentions.

### 12.3 Active-active that merges state on failover

**Mechanism.** A network partition separates two sites that both believe they own a partition's payments. Automatic promotion gives the surviving site ownership of traffic it has not seen. When the partition heals, both sites have authoritative records for the same payment and neither is wrong from where it stood.

**Symptom.** Duplicate payments, contradictory statuses, and - the tell - reconciliation breaks that appear days later and cluster on the payments that were in flight during a specific window. The system's own dashboards showed a brief availability dip and then full health, which is why the incident is closed before the duplicates are found.

**Bounded response.** Ownership is reassigned, never merged. A write requires a quorum, so a minority partition refuses rather than proceeding. A fencing token invalidates the old owner's writes when it returns. The returning site rejoins as a follower with no ownership and discards its uncommitted work. The cost is that in some partitions the system refuses payments it could have accepted; that is the trade, and it is cheaper than a reconciliation incident measured in customer remediation.

### 12.4 An idempotency store sized for the happy path

**Mechanism.** Two variants with the same effect. Either the TTL is shorter than the retry window, so a claim expires before the duplicate arrives, or the store is a cache that evicts under memory pressure, so a claim disappears while the payment is still in flight. Both are capacity decisions made by somebody who was thinking about storage cost.

**Symptom.** Duplicate payments that correlate with load rather than with client behaviour - which is the diagnostic signature, because a client bug produces duplicates at a steady rate and a store problem produces them during peaks. The duplicates pass through reconciliation as individual, explicable differences, so the response is usually to add reconcilers rather than to fix the store.

**Bounded response.** Derive the TTL from the longest retry window in the path, plus the reconciliation window, and confirm it against the scheme's own replay behaviour. Size the store so eviction cannot occur within the TTL, and alarm at the utilisation level where the eviction policy would engage. And when the store cannot be written, refuse the payment: failing open on idempotency is choosing duplicates over refusals, which is the one trade this guide says should never be made by default.

### 12.5 A hot key that shards everything else fine

**Mechanism.** Hash partitioning distributes counts evenly and value unevenly. One participant - a large merchant, a scheme settlement account, a clearing position - concentrates a disproportionate share of traffic on one partition, and the aggregate picture stays balanced.

**Symptom.** One partition's latency, queue depth and CPU are multiples of the others, while the cluster average looks comfortable. The condition is often intermittent, appearing at the participant's own batch release or billing run rather than at the bank's peak, which makes it look like a mystery rather than a distribution problem.

**Bounded response.** Key on payment identity (Section 5.1), because anything else breaks idempotency. Accept that a hot tenant remains hot, and handle it explicitly: reserve capacity for the partition, or isolate the tenant into a dedicated cell with its own capacity plan and its own blast radius. Do not add partitions and hope, and do not re-key to spread the tenant, because re-keying either breaks the idempotency routing or requires the dual-read migration described in Section 5.3.

### 12.6 Headroom counted at the mean

**Mechanism.** The capacity plan is built from the monthly average - 380 TPS, or 176 TPS for an operator-disclosed national figure - and the deductions in Section 11 are not applied. The plan is arithmetically correct and operationally wrong.

**Symptom.** No symptom at all, until the first peak-with-failure. The system passes load tests (which are run at the mean), passes capacity reviews (which compare provisioned capacity to the mean), and fails at the intersection of a festival and a cell restart, which the review then attributes to the cell restart.

**Bounded response.** State capacity as a peak-with-failure promise, apply the usable-capacity formula, and review the promise rather than the provisioned number. A capacity review that opens with "we have 15,600 TPS provisioned" has already lost the argument; one that opens with "we can serve the busiest fifteen minutes of the busiest day with one cell down inside the latency budget" has made a claim that can be falsified, which is the only kind worth making.

---

## 13. The Cymbal Bank Worked Example

Cymbal Bank is fictional. The institution, the merchant, the volumes and the incident in this section are illustrative and exist to make the argument concrete; nothing here describes a real bank, a real merchant, or a real event, and none of the figures should be cited as a benchmark.

### 13.1 The starting position

Cymbal Bank, a Singapore bank, is a direct participant in a real-time account-to-account rail. At the start of the story it processes 40 million payments a month, which is a mean of 15 TPS and a peak of about 160 TPS once the Section 2 multipliers are applied `[illustrative]`. The architecture is genuinely good, and it is good in the way this guide has been describing: six cells in two availability zones, partition key derived from the idempotency key, a durable intent log written before any external effect, in-memory limit counters rebuilt from the log, an admission layer with bounded queues, and per-cell reconciliation against the scheme file every cycle.

It was designed, deliberately, for ten times its current volume - 400 million a month, a peak of about 1,600 TPS - with the usable-capacity formula from Section 11 applied to that design point. At 40 million a month it has an enormous margin, and the margin is why almost nothing in the design has ever been tested under real pressure. Failovers happen perhaps twice a year, at night, with a handful of payments in flight.

### 13.2 What changed

Two things, neither of them an engineering decision. A payroll partnership put a small number of very large corporate disbursement accounts onto the rail, and a consumer campaign moved a large share of retail transfers from batch to instant. Eighteen months later the bank is at 1.1 billion payments a month `[illustrative]`, which is a mean of 418 TPS and a peak of about 4,500 TPS by the same arithmetic:

```
  1,100,000,000 / 30.44 / 86,400   =   418 TPS mean
    x 3.0 (intraday peak)          = 1,255 TPS
    x 2.22 (month-end)             = 2,785 TPS
    x 1.6 (festival)               = 4,457 TPS  ~ 4,500 TPS peak
```

The architecture was correct at ten times the old volume. At twenty-seven times the old volume it failed, and it failed at one specific seam rather than everywhere, which is the only reason the incident was survivable.

### 13.3 The seam

The seam was a timing assumption that had never been written down: **the ownership registry's fencing change would always propagate to the cells faster than the gateway's retry timeout.**

The mechanism, in order:

1. A zone-level network event made one availability zone unreachable from the other for about eleven seconds. This is an ordinary event; the design was built for it.
2. The ownership registry, which lives in the surviving zone, promoted the owners of the affected partitions. With 40 million a month the promotion batch was small and completed in under a second. At 1.1 billion a month the partition count had grown with the volume, and the promotion batch was 900 partition owners, which took about four seconds to process and, critically, propagated to the cells asynchronously - some cells learned about their new ownership within 300 ms, some after 2.5 seconds.
3. The gateway in the surviving zone had a 3-second timeout on the decision call, inherited from the original design and never revisited. On timeout it retried, and its retry went to whichever cell the load balancer chose - which, for a subset of keys, was a cell that had not yet learned it had lost ownership, or a cell that had not yet learned it had gained it.
4. For a window of roughly 1.8 seconds, two cells each accepted the same idempotency key. Each wrote the claim to its own partition of the intent log. Each returned a decision to its caller. Neither was wrong from where it stood.
5. The result was 14,000 payments with two accepted records `[illustrative]`, all created inside a two-second window, none of them detectable in real time because both records were individually well-formed.

Notice what the seam is not. It is not a shortage of compute; the surviving zone was at 41% utilisation throughout. It is not a bad partition key; the key was correct. It is not a missing cell or a missing replica. It is a *timing relationship between three independently reasonable numbers* - a 3-second gateway timeout, a 4-second promotion batch, and an asynchronous propagation of up to 2.5 seconds - which were consistent at the old volume and inconsistent at the new one, because the promotion batch scaled with the partition count and the other two did not.

### 13.4 What the design got right

Three things worked, and they are worth naming because they are the difference between an incident and a crisis.

**The refusals were honest.** During the eleven seconds of reassignment, about 1,900 payments were refused at the front door `[illustrative]`. Every one of them received a decline with a retryable reason code and a reference. None of them received a timeout. The customers who saw a no could act; the ones who would have seen a maybe did not exist, because the admission layer refused before accepting rather than after.

**Reconciliation found it in forty minutes.** The per-cell count control compared each cell's accepted count against the scheme's view for the same window, and the 14,000 duplicates showed up as a per-cell excess in the very next cycle rather than as a customer complaint days later. The per-cell control is the reason the break was attributable to a specific cell pair and a specific two-second window instead of being an unattributable global difference.

**The duplicate set was bounded and repairable.** Because the idempotency claims were durable and carried a request hash, every duplicate pair was provably the same request, which made the repair a mechanical reversal of the second record rather than an investigation into whether two different payments had been made. The exception guide's repair controls - maker-checker, attributable audit - applied cleanly because the evidence was unambiguous.

### 13.5 What the fix was not

The fix was not more hardware. The bank was at 41% utilisation and the failure would have occurred identically at 100% more capacity, because the seam was a propagation delay against a client timeout, and neither of those numbers changes when you add servers.

The fix was four changes, none of them large:

1. **The gateway's timeout and retry policy were derived from the ownership propagation budget rather than inherited.** The retry timeout is now longer than the worst-case fencing propagation, and the retry carries the same routing decision rather than being re-balanced.
2. **Ownership propagation became synchronous with the promotion decision** for the partitions being promoted, and the promotion was chunked so that the batch time did not scale with total partition count. A cell that has not acknowledged its new ownership does not receive traffic for those keys.
3. **The retry budget from Section 12.2 was enforced at the gateway**, so a timeout produces at most one retry, and a wave of timeouts cannot multiply.
4. **The capacity review was restated as a peak-with-failure promise** that includes the promotion path, so that failover time is now a capacity number with an owner rather than an operational detail.

The lesson is the guide's whole argument, arrived at the hard way: the architecture was correct at ten times the old volume because every timing assumption in it held at that volume. It failed at twenty-seven times the old volume at the one place where a number that scaled (partition count, and therefore promotion batch time) met a number that did not (a three-second timeout chosen in a design review years earlier). No component was broken. The relationship between components was.

### 13.6 The amended thesis

At billions of transactions a month a real-time payment system is not a fast system - it is a system that has decided in advance what it will abandon when something breaks. Cymbal Bank had decided, and the decision held: it abandoned 1,900 payments honestly, at the front door, with a reason the customer could act on, and it kept 14,000 duplicates bounded and repairable because the idempotency record was durable and carried the request hash. What it had not decided in advance was the timing relationship at the seams - and that is where the thesis needs sharpening rather than restating.

The sharpened claim is this: **a system at this scale is defined not only by its bounded failure modes but by the boundedness of the assumptions that connect them.** Each component can be individually correct, each failure mode individually bounded, and the system can still fail at the seam where one component's scaling behaviour meets another component's fixed constant. The design review that asks "is this cell correct" is necessary and insufficient; the review that asks "which numbers here scale with volume, which are constants, and what happens when the first overtakes the second" is the one that finds the seam before a customer does.

That is why the thesis says *decided in advance*. The decision is not a document about failure modes. It is a set of numbers with owners, a written statement of which of them scale, and the discipline to revisit the constants when the scaling numbers move.

---

## 14. The Claims Audit

Every factual claim in this guide is listed below with its status, the source that was opened, the date it was opened, and the kind of claim it is. The marks mean: ✅ opened and confirmed; ⚠ partial, single-source, or an assumption rather than a measurement; ❌ could not open, or absence of evidence.

| Claim | Status | Source (opened) | Source date | Kind |
|---|---|---|---|---|
| SEPA Instant Credit Transfer makes funds available on the beneficiary account in less than ten seconds | ✅ | EPC, SEPA Instant Credit Transfer page | 2026-12-11 | Operator disclosure |
| The SCT Inst rulebook was published November 2016 and the scheme became operational November 2017 | ✅ | EPC, SEPA Instant Credit Transfer page | 2026-12-11 | Operator disclosure |
| Instant Payments Regulation (EU) 2024/886 obligations took effect 9 January 2025 and 9 October 2025 | ✅ | EPC, SEPA Instant Credit Transfer page | 2026-12-11 | Regulator/official documentation |
| The 2025 SCT Inst rulebook is version 1.1 | ✅ | EPC, SEPA Instant Credit Transfer page | 2026-12-11 | Operator disclosure |
| The rulebook's actual TTL, timeout and replay-window provisions | ❌ | Rulebook not opened (member-restricted) | n/a | Published standard |
| Faster Payment System available day and night, 365 days per year, since 2008 | ✅ | Pay.UK, Faster Payment System page | 2026-12-11 | Operator disclosure |
| Faster Payments supports payments up to GBP 1m | ✅ | Pay.UK, Faster Payment System page | 2026-12-11 | Operator disclosure |
| In 2025 the Faster Payment System processed 5.55 billion transactions with a value of GBP 4.84 trillion | ✅ | Pay.UK, Faster Payment System page | 2026-12-11 | Operator disclosure |
| 5.55bn a year is about 462.5m a month and about 176 TPS mean | ✅ | Derived by division from the Pay.UK figure | 2026-12-11 | Arithmetic from assumptions |
| FedNow went live on 20 July 2023 | ✅ | Federal Reserve, FedNow Service page | 2026-12-11 | Regulator/official documentation |
| FedNow is designed for uninterrupted 24x7x365 processing on a 24-hour business day, with intraday credit available and receive-only participation offered | ✅ | Federal Reserve, FedNow Service page | 2026-12-11 | Regulator/official documentation |
| FedNow operational volume or latency statistics | ⚠ | Page last updated 20 July 2023; no statistics published there | 2026-12-11 | Regulator/official documentation |
| 1,000,000,000 payments a month is about 380 TPS mean | ✅ | 1e9 / 30.44 / 86,400, shown in Section 2.1 | 2026-12-11 | Arithmetic from assumptions |
| The peak-to-mean multipliers of 3.0 (intraday), 2.22 (month-end) and 1.6 (festival) | ⚠ | Stated assumptions, not measurements; no operator publishes its intraday shape | 2026-12-11 | Inference |
| The resulting peak of about 4,000 TPS and design point of about 8,000 TPS | ⚠ | Multiplication chain in Section 2.2 | 2026-12-11 | Arithmetic from assumptions |
| The usable-capacity formula and the 15,600 TPS provisioned figure | ⚠ | Arithmetic in Section 11.2 from stated deductions | 2026-12-11 | Arithmetic from assumptions |
| The 1,000 ms latency budget and its nine line items | ⚠ | Allocation in Section 9.1; illustrative of method, not measured | 2026-12-11 | Arithmetic from assumptions |
| Concurrency equals arrival rate times latency (Little's law) | ✅ | Standard queueing result applied in Section 7.2 and 12.1 | 2026-12-11 | Arithmetic from assumptions |
| The repo's payments guides contain zero occurrences of shard or partition, backpressure or load shed | ✅ | `grep -Eic` over the three guides, Section 1.2 | 2026-12-11 | Documented practice |
| The crude pattern availability\|failover\|DR inflates the hub guide's count by 28 | ✅ | `grep -Eic` 38 versus word-boundary count 10 | 2026-12-11 | Documented practice |
| Shelf-wide, 701 markdown files: throughput 235, reconcil 332, shard\|partition 186, idempoten 132, exactly-once 65, real-time payment 39, billions 72 (44 with payment) | ✅ | File-level counts across the repository | 2026-12-11 | Documented practice |
| The crude pattern UPI\|PIX\|EPS matches 599 files while the word-boundary pattern matches 49 | ✅ | File-level counts across the repository | 2026-12-11 | Documented practice |
| UPI transaction volume | ❌ | NPCI product-statistics page returned 404 on 2026-12-11 | n/a | Regulator/official documentation |
| Cymbal Bank, its volumes, its incident and its 14,000 duplicates | ⚠ | No source; explicitly fictional and illustrative | n/a | Fictional illustration |
| No operator's measured TPS, p99 latency or uptime is asserted anywhere in this guide | ✅ | Review of this file against the source list | 2026-12-11 | Documented practice |

The audit is deliberately uncomfortable in two rows. The rulebook row is ❌ because the EPC's public page describes the scheme but the rulebook's operational windows sit behind membership, and this guide therefore states no TTL or timeout as a scheme rule - the TTL discussion in Section 6.2 is built from stated retry-window assumptions, not from a published rule. The UPI row is ❌ because the page that would have carried the figure did not open, and the correct response to that is to cite nothing rather than to cite a remembered number.

---

## 15. What Could Not Be Verified

1. **Real-time payment volume figures for any operator, other than the Pay.UK annual disclosure.** This guide does not cite any operator's transactions-per-second rate, transaction count, p99 latency or uptime percentage that could not be opened and read on 2026-12-11. The Clearing House's RTP statistics page was not opened in this pass and no figure from it appears here. The Federal Reserve's FedNow page, which was opened, publishes no volume or performance statistics at all. The only operator volume figure in the guide is Pay.UK's 5.55 billion transactions and GBP 4.84 trillion for 2025, cited once, dated, and used only as the input to a division that is labelled as arithmetic.

2. **The NPCI UPI product-statistics page returned HTTP 404 when opened on 2026-12-11.** This is recorded as a tool and availability limitation rather than as evidence about UPI. No UPI volume, TPS or growth figure is quoted anywhere in this guide, and the absence is deliberate: a 404 is not a licence to substitute a remembered number.

3. **The intraday and seasonal shape of any real payment system.** No operator publishes the peak-to-mean curve in a citable form, so the multipliers 3.0, 2.22 and 1.6 in Section 2.2 are stated assumptions. They are plausible and individually conservative, but they are not measurements, and a reader with access to real curve data should replace them rather than defend them.

4. **The latency budget's line items.** The 1,000 ms allocation in Section 9.1 is illustrative of the method - allocate to a total, hold each stage to its share at the tail - and not a measurement of any system. No p99 for any component is quoted, because none was measured in this pass.

5. **Scheme rulebook provisions behind membership.** The EPC's public page confirms the ten-second availability rule and the rulebook's existence and version, but the operational detail a builder needs - timeout behaviour, replay windows, the treatment of a timed-out pacs.008 - sits in documents that are not publicly retrievable. Section 6.2 therefore derives the TTL from stated retry assumptions rather than from a scheme rule, and says so.

6. **Whether the repository's word counts measure what they appear to measure.** The counts in Section 1.2 are lexical. A guide could discuss partitioning at length using different vocabulary and score zero, and a guide could mention "partition" once in a footnote about table layout and score one. The counts are evidence of vocabulary distribution, not of argument quality, and the qualitative claim they support is narrower than the numbers suggest.

7. **The Cymbal Bank example's numbers.** The 40 million to 1.1 billion growth, the 900-partition promotion, the 3-second timeout, the 1,800 ms overlap window, the 14,000 duplicates and the 1,900 honest refusals are all invented to make a mechanism legible. They are illustrative, they are not drawn from any institution, and they should not be used as a benchmark for anything.

8. **The cost of a duplicate payment.** This guide asserts that a duplicate costs more than a refusal, which is a direction of effect rather than a figure. No unit cost, remediation cost or customer-compensation figure is cited, because no source for one was opened.

---

## 16. Glossary, Cross-References, and Closing Summary

| Term | Definition as used in this guide |
|---|---|
| **Admission control** | The front-door decision to accept or refuse a payment before any state is written, taken in the knowledge of current capacity |
| **Backpressure** | A downstream signal that causes an upstream component to slow or stop, rather than accept work it cannot complete |
| **Blast radius** | The set of payments and customers affected by one component's failure; the quantity cells exist to bound |
| **Cell** | A self-contained stack of gateway, decision service, state and log serving a subset of traffic, sharing nothing with other cells except edge routing |
| **Fencing token** | A monotonically increasing value attached to ownership, so that a former owner's writes are rejected when it returns |
| **Headroom** | Usable capacity minus peak demand, measured at the worst moment rather than the average |
| **Hot key** | A partition key value whose traffic dominates its partition, making one shard the system's practical capacity limit |
| **Hot path** | The synchronous steps between request arrival and the returned decision; the only place where latency is paid on every payment |
| **Idempotency key** | A client-generated identifier, stable across retries, that makes a repeated request a repeat rather than a second payment |
| **Idempotency record** | The stored key, request hash, response and in-flight state that together make retry-safety possible |
| **Intent (ledger)** | A durable, ordered record that a payment was accepted, written on the hot path instead of a general-ledger posting |
| **Little's law** | Concurrency equals arrival rate multiplied by latency; the basis for sizing pools from the latency budget |
| **Ownership** | The single-writer right to a payment's state, held by one partition at a time and transferred, never shared |
| **Partition key** | The value that routes a payment to its shard, cell and queue; here, always derived from the payment's identity |
| **Peak-to-mean** | The ratio between the busiest interval's rate and the monthly average; the multiplier that makes the mean useless for design |
| **Retry amplification** | The increase in inbound load caused by clients retrying during partial failure, before deduplication |
| **Settlement file** | The scheme's batched, authoritative statement of what moved, arriving after the customer has already been told yes |
| **Shedding** | Deliberate refusal of traffic at the front door to protect the payments already accepted |
| **Skew** | The uneven distribution of traffic across partitions or cells, which lowers effective capacity below nominal |
| **Usable capacity** | Provisioned capacity after the failure-domain reserve, skew and retry amplification are deducted |
| **Write-ahead** | The discipline of making the intent durable before any external effect, so that recovery can reconstruct state |
| **Zero-downtime change** | A change deployed without refusing traffic; in a payment system, one that preserves ownership and idempotency across the change |

### 16.1 Cross-references

Six guides in this repository own the subjects this one deliberately does not restate.

- **`banking/payments_hub_guide.md`** - the payment lifecycle and state machine, message transformation, routing and orchestration. This guide references its states and transitions rather than redefining them, and adds what changes when the same state machine runs on many partitions with cells failing underneath it.
- **`banking/payment_rails_guide.md`** - rail selection and taxonomy, message standards, clearing and settlement mechanics, and the head-to-head rail comparison. The EPC ten-second window used in Section 9 is this guide's constraint, sourced from the operator, not a re-description of the rail.
- **`banking/payment_exception_repair_processing_guide.md`** - returns, recalls, reversals, the repair queue and its maker-checker controls, suspense and unapplied funds, investigation cases, and the metrics that are gamed. Section 10 stops where a reconciliation break becomes a case; the case, the repair and the control around the correction belong there.
- **`banking/posting_engine_core_banking_guide.md`** - the ledger and posting side: how an intent becomes a posting, the controls around a posting, reversals and failed postings, and suspense. Section 3.2 explains why the posting is not on the hot path; that guide explains what happens to it afterwards.
- **`technology/zero_downtime_system_design_guide.md`** - change without downtime, deploy and migration mechanics, and the operational patterns that keep a 24x7 service serving through change. This guide's ownership and fencing rules are the payment-specific constraint those mechanics must respect.
- **`technology/distributed_systems_engineering_guide.md`** - consensus, replication, quorum, partitioning and failure detection as general engineering subjects. Section 5, 6 and 8 apply those mechanisms to payment state; that guide owns the mechanisms themselves.

### 16.2 Closing summary

A real-time payment system at a billion transactions a month is not a latency problem that has been solved well. It is a set of written decisions about what will be abandoned, and the architecture is the residue of those decisions. The mean rate is a denominator, not a design case: 380 TPS mean against a 4,000 TPS peak and an 8,000 TPS design point, with roughly 15,600 TPS provisioned once the failure-domain reserve, the skew and the retry amplification are deducted. The hot path is five obligations and a written boundary that keeps it at five. The payment's state lives in an intent log first and in memory second, and every projection of that log is allowed to lag but never to decide. The idempotency store is a correctness mechanism, so its unavailability is a reason to refuse rather than a reason to fail open. Backpressure is not a failure of the design; an ambiguous acceptance is. Cells bound the blast radius, and failover reassigns ownership rather than merging two views of the same payment. Reconciliation finds divergence and cannot cure a defect. Headroom is a feature with a purchase price, and a system sized at its mean is already in trouble.

The Cymbal Bank example adds the last turn of the screw. Every component can be correct and every failure mode individually bounded, and the system can still fail where a number that scales with volume meets a constant that was chosen years earlier and never revisited. The decisions that matter are therefore not only about what to abandon, but about which assumptions connect the parts - and those assumptions need owners, numbers, and a review that asks which of them scale.

The final line of this guide is the thesis in its shortest form, and it is the test to apply to any real-time payment architecture: not how fast it is when nothing is wrong, but what it does, and what the customer sees, when something is.

At billions of transactions a month a real-time payment system is not a fast system, but a system that has decided in advance what it will abandon when something breaks.
