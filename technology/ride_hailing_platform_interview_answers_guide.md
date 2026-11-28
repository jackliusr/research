# Ride-Hailing Platform: Thirteen Interview Answers, One Substrate

*Thirteen worked answers for a system-design and engineering-leadership loop on a ride-hailing product, across three rounds. This is not a research guide and it is not a claims audit about the industry. It is a set of design judgements, written the way they would be spoken: what the question is really testing, the answer, the trade-off I would defend against an interviewer's pushback, and the numbers I would refuse to assume. Every answer is built on one shared model of the product - the trip state machine, the cell, the money path and the safety path - so the document establishes that substrate once in section 2 and then spends the next fifteen sections using it.*

> **Author:** Jack Liu Shurui, Solution Architect
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Series:** Career Skills / System Design (technology/) - the interview-answers companion to the system-design shelf
> **Audience:** Engineers and architects preparing for a ride-hailing, mobility or marketplace system-design loop; interviewers who want a calibration reference
> **Last Updated:** November 2026

**What this document is, and what it is not.** The sibling guides on this shelf teach the disciplines: non-abstract design, reliability, distributed systems, the interview frameworks. This one does not re-teach them. It assumes the reader already knows what quorum means, why consistent hashing exists and how a circuit breaker is wired, and it spends its words on the part that is actually scored - the specific design choice, the cost of that choice, and the operational reality of living with it. Where a number would have to be a guess, the answer says what the number depends on and that it would be measured. There are no invented benchmarks in this document, no market facts and no vendor figures. There is also no real company named: the product is "the platform", the ride-hailing marketplace, throughout.

**Companion guides on this shelf (plain filenames, cross-referenced, never re-taught):** [nalsd_system_design_guide.md](nalsd_system_design_guide.md) (the concrete-numbers design discipline - the method behind "what I would verify"), [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) (availability as a number and a budget - the frame for section 6 and section 17), [distributed_systems_engineering_guide.md](distributed_systems_engineering_guide.md) (the theory of leases, fencing, idempotency and reconciliation that sections 3, 6 and 7 lean on), [system_design_interview_insiders_guide.md](system_design_interview_insiders_guide.md) and [google_system_design_interview_guide.md](google_system_design_interview_guide.md) (the loop structure and the rubric - what the interviewer is scoring while you talk), [grokking_system_design_companion_guide.md](grokking_system_design_companion_guide.md) (the framework for pacing a 45-minute answer), and [distributed_rate_limiter_guide.md](distributed_rate_limiter_guide.md) (the quota and budget mechanics used in sections 8 and 11).

---

**Table of Contents**

1. [How to Use This Document](#1-how-to-use-this-document) - the three rounds test three different things, and the through-line between them
2. [The Shared Substrate](#2-the-shared-substrate) - the trip state machine, the cell, the money path, the safety path, and the unit of ownership
3. [R1.1 Matching Riders to Drivers in Real Time](#3-r11-matching-riders-to-drivers-in-real-time) - partitioning, bounded candidate retrieval, and the offer as a lease
4. [R1.2 Surge Pricing Infrastructure That Reacts in Seconds](#4-r12-surge-pricing-infrastructure-that-reacts-in-seconds) - streaming windows, damping, and the quoted price as a promise
5. [R1.3 Live Trip Tracking for Millions of Concurrent Trips](#5-r13-live-trip-tracking-for-millions-of-concurrent-trips) - ingest, fan-out discipline, and staleness as a correct answer
6. [R1.4 Multi-Region: A City That Keeps Working](#6-r14-multi-region-a-city-that-keeps-working) - the cell as failure domain, ownership reassignment, and saying no to active-active
7. [R1.5 A Payments Path That Is Correct During Partial Failures](#7-r15-a-payments-path-that-is-correct-during-partial-failures) - idempotency, outbox, saga, and reconciliation as the load-bearing claim
8. [R1.6 Graceful Degradation When Maps or ETA Slow Down](#8-r16-graceful-degradation-when-maps-or-eta-slow-down) - the ladder, the triggers, and which wrongness is acceptable
9. [R2.0 The RCA Method Behind the Four Questions](#9-r20-the-rca-method-behind-the-four-questions) - localise the blast radius before forming a hypothesis
10. [R2.1 Trips Fail to Start in One City Only](#10-r21-trips-fail-to-start-in-one-city-only) - the city scope is the diagnosis
11. [R2.2 ETA Calculations Slow During Peak](#11-r22-eta-calculations-slow-during-peak) - separating compute from queueing from dependency
12. [R2.3 A Deploy Causes a Small Percentage of Payments to Fail](#12-r23-a-deploy-causes-a-small-percentage-of-payments-to-fail) - localise by cohort, halt first, decide second
13. [R2.4 A Hot Shard Overloading One Database Node](#13-r24-a-hot-shard-overloading-one-database-node) - isolation is the quick fix, the key is the right fix
14. [R3.0 The Judgement Frame](#14-r30-the-judgement-frame) - pre-delegated authority, and the difference between a promise and a feature
15. [R3.1 Deciding to Degrade a Feature to Keep Rides Working](#15-r31-deciding-to-degrade-a-feature-to-keep-rides-working) - criteria, logging, and re-enable conditions
16. [R3.2 An Incident on a Money or Safety Path](#16-r32-an-incident-on-a-money-or-safety-path) - a template, a labelled fictional example, and what to substitute
17. [R3.3 Keeping On-Call Sustainable for a 24/7 Product](#17-r33-keeping-on-call-sustainable-for-a-247-product) - pages per shift and the action rate
18. [Closing: The Through-Line and the Shelf](#18-closing-the-through-line-and-the-shelf) - what all three rounds were actually testing

---

## 1. How to Use This Document

### 1.1 The three rounds test three different things

**Round 1 tests decomposition and state.** The interviewer is not checking whether you can name Kafka and Redis. They are checking whether you can take a vague product statement ("match riders to drivers") and produce a partition, a commit point, an owner and a failure mode. A candidate who draws boxes but cannot say who writes what, and what happens when two writers think they own the same thing, fails the round regardless of how many components they name. The tell is the follow-up question: "what happens if that service dies mid-operation?" Round 1 answers live or die on that question.

**Round 2 tests whether you can localise a fault rather than guess.** Production questions are deliberately under-specified: "trips fail to start in one city". The weak candidate lists causes. The strong candidate treats the scope of the symptom as evidence, enumerates what could produce exactly that scope, and says what each hypothesis would look like in the data. Round 2 is a diagnostic round wearing a systems-round costume. Nobody expects you to have operated this exact platform; they expect you to reason like someone who has.

**Round 3 tests pre-delegated judgement under pressure.** The questions are about decisions, not designs: degrade or not, what to do at 3am, how to keep a rotation alive. There is no correct answer in the abstract. What is being scored is whether your judgement is *structured* - whether you can name the criteria, the authority, the logging and the re-enable condition, and whether you understand that an organisation which resolves these things by negotiation at 3am will resolve them badly.

### 1.2 The through-line

The three rounds are one skill seen from three angles: **the trip is the unit of ownership, and every question is a question about who owns it, what they promised, and what happens when they cannot keep the promise.**

- Round 1 is the mechanism: one writer per trip, a lease with a TTL, a quoted price latched at request time, a payment that is reconciled rather than transactionally perfect.
- Round 2 is the same model used as a diagnostic: a fault is scoped by which ownership boundary it crosses. City-scoped means a cell boundary. Cohort-scoped means a configuration or version boundary. Shard-scoped means a storage boundary.
- Round 3 is the same model used as a policy: a promise that has already been made constrains what you may degrade, and authority is delegated in advance so the decision does not have to be renegotiated while the product is on fire.

If you internalise only one thing from this document, make it that sentence. Nine of the thirteen answers are direct consequences of it.

### 1.3 How each answer is shaped

Every one of the thirteen answers uses the same four-part shape, and the section headings say so explicitly:

- **The testing intent**: one short paragraph naming the real skill behind the question, not the surface topic.
- **The answer**: the design or the action, concretely, with the mechanisms named and their parameters justified or flagged as needing measurement.
- **The trade-off I would defend**: the choice I would push back on an interviewer about, phrased as a position, with its cost named. This is the part that separates a senior answer from a staff answer - anyone can list costs, the question is which cost you would actually pay.
- **What I would verify before committing**: the numbers I would refuse to assume, and what each one would change about the design.

Two practical notes on using it. First, do not read section 2 as background and skip it; sections 3 through 8 assume its vocabulary and its state machine, and an answer that contradicts the substrate is worse than a shallow answer that is consistent with it. Second, do not memorise the numbers in this document. There are almost none, deliberately. Memorised figures are the fastest way to sound like a candidate who read a blog post; the answers here are written to be defended from first principles, with the measurement named when a number is needed.

### 1.4 What the interviewer is doing while you talk

Three observable behaviours get scored, and they are worth naming because they are not the same as "getting the right design":

- **Do you close loops?** Every component you introduce is an opportunity to say what happens when it fails. Candidates who introduce a queue and never mention what happens when the consumer is down are scored as incomplete even when the queue was the right choice.
- **Do you distinguish a decision from a default?** "I would use Redis for the multiplier because it is fast" is a default. "I would use an in-memory store because the read path needs a bounded staleness of a few seconds and durability of the multiplier is not required, since it is recomputed from the stream" is a decision.
- **Do you know what you do not know?** The strongest signal in a Round 1 answer is often a sentence like "the offer TTL is a product parameter I would set from the acceptance-time distribution, not from intuition". It signals that you know which numbers are yours to choose and which belong to measurement.

---
## 2. The Shared Substrate

Every answer in this document leans on the same four things: a state machine, a failure domain, a money path and a safety path. Establish them once here, precisely, and the later answers can say "see section 2" instead of re-deriving. If your answer to any Round 1 question would contradict one of these, the contradiction is the bug.

### 2.1 The trip state machine

A trip is not a row that gets updated. It is a small state machine with a defined set of transitions, an owner for each transition, and a rule that every transition is an idempotent command carrying the trip id and the expected current state. The states:

| State | Meaning | Who drives the transition | Side effects at entry |
|---|---|---|---|
| `requested` | Rider has asked for a ride; price quoted, payment authorised | Rider client, via the trip service | Quote latched, authorisation request emitted |
| `offered` | The platform has pushed an offer to one or more drivers | Matching service | Offer lease created with a TTL |
| `matched` | A driver has atomically claimed the offer | Matching service, on driver accept | Lease converted to assignment; other offers revoked |
| `en_route` | Driver is travelling to the pickup point | Driver client, position stream | ETA commitment starts being tracked |
| `arrived` | Driver is at the pickup point, waiting | Driver client, position or explicit action | Waiting clock starts; no-show policy armed |
| `in_progress` | Rider is aboard, trip is running | Driver client, explicit start or geofence | Fare meter basis fixed; safety monitoring active |
| `completed` | Trip finished at the destination | Driver client, explicit end | Capture request emitted; receipt generated |
| `cancelled` | Trip ended without being completed | Rider, driver, platform or timeout | Void or partial capture; compensation may be owed |

The terminal states are `completed` and `cancelled`. There are no others, and nothing transitions out of them. That sounds obvious and it is the discipline that keeps the model honest: a "refunded" or "disputed" trip is still `completed` or `cancelled`, with a separate money-path state attached. Do not grow the trip state machine every time finance needs a new status; the trip machine owns the ride, the money path owns the money.

The compensating states live on the money path, not here: `authorised`, `auth_voided`, `capture_requested`, `captured`, `capture_unknown`, `refund_pending`, `refunded`, `written_off`. The safety path has its own small machine: `monitoring`, `escalated`, `resolved`, `referred`. Three machines, one trip id joining them, and only one of them may be the writer for any given field.

Transitions have preconditions, and the preconditions are where the interview value is:

- `requested -> offered` requires a quoted fare and an authorisation outcome (authorised, or an explicit decision to authorise at match time in markets where that is the norm).
- `offered -> matched` is a compare-and-set on the offer lease. Two drivers accepting simultaneously must produce exactly one `matched`, and the loser must get a clean, honest rejection rather than a silent failure.
- `arrived -> in_progress` may be automatic (geofence plus a dwell time) or manual; whichever you choose, the choice must be explicit and testable, because no-show disputes turn on it.
- `matched -> cancelled` is legal and common (driver cancels, rider cancels, driver does not move). It needs a reason code, because the reason code drives who pays and which metric moves.
- Every transition into `cancelled` after `matched` needs a defined compensation: a cancellation fee, a waiver, or nothing, decided by policy and recorded.

**The rule that makes the machine usable: a transition is a command, not a mutation.** `POST /trips/{id}/transitions` with `{from: "offered", to: "matched", actor: "driver:123", lease_id: "..."}` is replayable, auditable, and safe to retry. `UPDATE trips SET state='matched'` is none of those things, and in a system with mobile clients on flaky networks, retries are not an edge case, they are the normal case.

### 2.2 The cell architecture

A **cell** is the unit of failure and the unit of ownership: a city, or a small group of cities that share regulation and supply characteristics, served by its own instance of the trip service, its own database, its own configuration, its own deploy ring and its own on-call owner. A cell is not a shard in the storage sense, although it usually implies one. It is an organisational and operational boundary that happens to be expressed technically.

Why a city and not a country or a continent? Because the things that break together are city-local: a road closure, a stadium event, a local maps provider having a bad afternoon, a city regulator changing a rule, a supply shock from a transit strike. A country-level cell would make a Lisbon incident into a Portugal incident for no benefit. A neighbourhood-level cell would multiply operational overhead past the point where a single owner can hold the whole thing in their head. The right cell size is the largest unit that still has a single clear owner and a single set of local rules.

The consequences that later answers depend on:

- **Configuration is per cell.** Surge caps, service types, cancellation policy, minimum fare, driver document rules, geofences, feature flags. A configuration change is a cell-scoped deploy and needs the same discipline as code: staged, versioned, reversible, attributable.
- **The cell has an owner, not a team of partial owners.** When a city is broken, there is one name to call and one person who can decide. This is what makes Round 3's pre-delegated authority possible at all.
- **Cross-cell operations are explicitly cross-cell.** A rider travelling between two cities, a driver relocating, a promotion spanning a metro area. These are the hard cases, and the honest answer is that they are handled by a thin coordination layer with its own consistency model, not by pretending the cells are one system.
- **The cell is the blast-radius unit in Round 2.** "One city only" is a sentence about cells. It narrows the suspect list to everything that is scoped to a cell, and it eliminates everything that is not.

### 2.3 The money path

The money path is four steps and a reconciliation, and it is deliberately not the same machine as the trip:

1. **Authorisation.** Before or at match, place a hold for an estimated amount. The amount is an estimate, so the hold is an estimate; the final capture may differ.
2. **Capture.** At completion, capture the actual fare. If the fare exceeds the hold, capture the hold and take the difference by a second authorisation or a stored-credential charge; if it is less, capture less and release the remainder.
3. **Settlement.** The provider settles to the platform's bank account on its own schedule, batched, net of fees. Settlement is not under your control and its timing is a provider fact you must measure.
4. **Reconciliation.** Daily, three ways: the internal double-entry ledger, the provider's settlement file, and the bank statement. Matching is by provider reference and amount, with tolerance for timing and fees. Unmatched items go to an exception queue with an owner and an ageing policy. Reconciliation is not a report; it is the control that makes the whole path correct, and section 7 argues that at length.

Two properties matter more than any implementation choice. First, **every money mutation is idempotent by construction**, keyed on something stable (the trip id plus an attempt or purpose discriminator), because the failure mode you are defending against is a timeout whose outcome is unknown, not a clean error. Second, **the ledger is append-only and double-entry**: you never update a balance, you append a pair of entries that sum to zero, and a correction is a new reversing pair. This makes the ledger auditable, replayable and reconcilable, and it makes "what did we think we charged at the time" answerable months later.

### 2.4 The safety path

The safety path is the set of capabilities that exist because a stranger is getting into a stranger's car: SOS and emergency escalation, trip sharing with a trusted contact, phone number masking, identity verification of drivers, a real-time position feed that an emergency responder can be given, and a review queue for reports. It has three properties that change how you design everything else:

- **It must not share a failure domain with growth.** If marketing recommendations and SOS share a service, the service's error budget is being spent by both, and the wrong one wins the argument about capacity.
- **It must not be rate-limited behind non-safety traffic.** A shared quota that lets a promotional campaign exhaust the SMS budget, and leaves the SOS notification path throttled, is a design defect with a human cost.
- **It must degrade last and least.** Section 8's ladder has a rung for maps and a rung for ETA. There is no rung that turns off SOS. If your degradation design implies one, the design is wrong.

### 2.5 The principle: the trip is the unit of ownership

Everything above reduces to one sentence: **exactly one writer per trip at any time.**

Ownership is held as a lease with a TTL and an epoch, stored where the trip's writes are arbitrated. Every write carries the epoch. The storage rejects a write whose epoch is stale. A new owner must acquire the lease, which bumps the epoch, and from that instant the old owner's writes fail closed. This is what turns failover from "merge two divergent histories" into "reassign a lease and let the new owner read the committed state".

The principle pays for itself three times:

- **In matching**, it is why a driver cannot hold two offers: the offer is a lease with an owner.
- **In multi-region**, it is why active-active for trip state is often the wrong answer: two writers on one trip means conflict resolution, and conflict resolution on a trip is not a merge problem, it is a double-charge and a safety problem.
- **In payments**, it is why the money path can be eventually consistent without being wrong: the trip has one owner, so the set of money events for that trip has one authoritative order, and reconciliation can be reasoned about.

If an interviewer pushes on any of these and you find yourself arguing for two writers "for availability", stop and check whether you have quietly abandoned the substrate. Usually you have, and the honest move is to name the cost rather than pretend it is free.

---
## 3. R1.1 Matching Riders to Drivers in Real Time

### What they are testing

Whether you can turn a marketplace into a partitioned state machine with a bounded commit. The naive answer is "run a matching algorithm over all available drivers"; the real question is how you avoid scanning a city, how you guarantee a driver is never promised to two riders, and how you make an optimisation that is always one step behind reality behave sanely. This is a decomposition-and-state question wearing a graph-optimisation costume.

### The answer

**Partition geographically, then match inside a supply region.** Drivers and open requests are indexed by an H3 hexagon (resolution chosen so a cell is roughly a few city blocks in dense areas and a few kilometres in sparse ones) or, if you prefer, a geohash prefix. Matching does not run in one place; a matching service instance owns a **supply region**, which is a set of cells sized so that the instance can hold every available driver in that region in memory and still be cheap to fail over. Cells near a region boundary are indexed in both regions, which is a deliberate small duplication that removes the boundary-scan problem.

**Candidate retrieval by bounded ring expansion.** A request starts at its origin cell and collects candidates from the cell plus its immediate neighbours (ring 1). If the candidate set is below a threshold, or the best score is above an ETA threshold, expand to ring 2, then ring 3, with a hard cap. The cap is what keeps the worst case bounded under a supply drought: a request in an empty suburb must not scan the whole city. When the cap is hit, the answer is not a wider scan, it is an honest `no_driver` with a widening radius over time or an incentive offer, which is a product decision that the matching service requests rather than makes.

**Score on three things and be explicit about the weights.** ETA (from the routing service, coarse is fine at this stage - straight-line or a cached matrix, not a live route), acceptance likelihood (an estimate from historical accept/decline by driver, cell and hour, treated as a probability with an error bar, never as a prediction to be trusted), and fairness (idle time, recent acceptance streak, and whatever local regulation requires about earnings or dispatch equity). The weights are a policy per cell, versioned like any other config, because a city with a driver shortage and a city with a surplus need different objectives. Do not let the scoring function be an unversioned constant buried in code: when the marketplace team wants to change dispatch, they need to change a policy, see the effect, and roll it back.

**The offered ride is a distributed commit, and the offer is a lease.** This is the point most candidates miss. A driver must never hold two offers, so the offer is not a message, it is a lease:

- Creating an offer writes a lease record `(offer_id, trip_id, driver_id, expires_at, region_epoch)` and a compare-and-set on the driver's "current offer" slot. If the slot is occupied, the offer is not created. This is the whole mutual exclusion, and it is a single-key CAS, not a distributed lock.
- The offer has a TTL, measured from the acceptance-time distribution rather than chosen for roundness, with the constraint that the TTL must be short enough that a rider is not waiting on a driver who has walked away, and long enough that a driver can read the notification and decide. Those two constraints meet in a narrow band and the band is a product parameter you can state but not invent.
- Accepting the offer is a second CAS: `offer.status: pending -> accepted` and `offer.expires_at > now`. Exactly one acceptance wins. The losers get a user-visible "this ride has been taken" rather than a silent no-op.
- The lease expiry is the abandoned-offer path. A sweeper (or the lease store's TTL plus a watcher) returns the driver to available with a short cooldown so the same driver is not offered the same trip repeatedly, increments the request's attempt counter, and re-enters matching. After a threshold of attempts the request escalates: widen the ring, raise an incentive, or fail honestly.

**Sequential versus simultaneous offers is a supply-density trade-off with a real cost in both directions.** Sequential (offer to the single best candidate, wait for TTL, then the next) preserves option value per driver and keeps the rider's wait predictable, but in thin supply it burns the TTL repeatedly and the rider waits multiples of it. Simultaneous (broadcast to k drivers, first accept wins) raises the match probability in thin supply, at the cost of k drivers' attention for one ride, a burst of "taken" rejections that degrades driver trust in the notification, and a harder race on the accept path. The right answer is not one of them globally: pick per cell from measured supply density and make it a policy field, not a code branch.

**Matching is a receding-horizon problem, not a batch optimisation.** There is no moment at which the assignment is optimal, because supply and demand move while you compute. Re-score on a short cadence, accept that a decision made now will look wrong in thirty seconds, and optimise for a stable, explainable rule rather than for a global objective that you can only evaluate after the fact. The receding-horizon framing is also the honest answer to "why not just solve the assignment problem": the assignment problem assumes a static cost matrix, and yours is stale before the solver finishes.

**Idempotency of the ride request.** The rider client sends a client-generated request id. The trip service dedupes on `(rider_id, client_request_id)` for a window longer than any plausible retry, and returns the existing trip rather than creating a second one. This matters because a rider on a flaky connection taps twice, and the failure mode of the naive design is two trips, two authorisations and one very unhappy customer.

### The trade-off I would defend

I would defend **sequential offers with a hard TTL in dense markets, simultaneous offers only in thin cells, and the lease-and-CAS mechanism in both cases** - and I would push back on "just run a global assignment optimiser every few seconds". The optimiser has a real appeal: it is the theoretically best use of supply. Its cost is that it needs a consistent global view of supply and demand, which means either a central component that becomes a scaling and failure bottleneck, or a distributed solve whose results are stale and whose re-optimisation churns drivers between trips. Churn is expensive in a marketplace: a driver reassigned twice in a minute learns not to trust the app, and a rider whose driver changes after "matched" learns the same thing about the promise.

The cost I am accepting: some matches that a global optimiser would find are missed, and in a supply glut the sequential path leaves drivers idle slightly longer. I would rather have a dispatch rule that a city manager can explain to a driver, and that fails in a bounded way, than a black box that is marginally better on a metric nobody can defend on a support call.

The second trade-off: **I would let the same driver be offered the same trip again after a cooldown, rather than permanently excluding them.** The cost is a small amount of driver annoyance; the benefit is that in a thin cell, the only driver who can serve the ride is often the one who declined it thirty seconds ago because they were mid-manoeuvre.

### What I would verify before committing

- **The offer TTL against the real acceptance-time distribution**, per cell. If p95 acceptance takes longer than the TTL, the design is silently rejecting drivers who would have accepted, and the symptom is a mysterious `no_driver` rate that looks like a supply problem.
- **The candidate retrieval cost at peak**, measured as cells scanned per request and drivers scored per request. This is the number that tells you whether a supply region is sized correctly; if it grows with city size, the region is too big.
- **The acceptance-likelihood model's calibration**, not its accuracy. A model that says 0.6 and is right 60% of the time is usable; one that is confidently wrong systematically favours the wrong drivers and the damage is invisible in aggregate metrics.
- **The share of requests that reach the ring cap.** If it is non-trivial, the cell size or the supply region is wrong, and the fix is a design change, not a bigger cap.
- **The fairness constraint's legal basis per city.** Dispatch equity rules are local and specific; I would not commit a scoring weight until someone has read the actual rule for the cell in question.
- **The double-tap rate** and the dedupe window that covers it. This is cheap to measure from client logs and expensive to get wrong.

---

## 4. R1.2 Surge Pricing Infrastructure That Reacts in Seconds

### What they are testing

Whether you understand that a price is a **promise**, not a metric. The streaming pipeline is the easy half; any candidate can say "Kafka plus Flink plus Redis". The half that is scored is the semantics: what happens to a rider who was quoted a multiplier ten seconds ago, how the multiplier is stopped from oscillating around a threshold, and who is allowed to cap it. This question is about state, time and commitment, not about throughput.

### The answer

**Two event streams, one windowed computation per cell.** Supply events (driver goes online, goes offline, enters or leaves a cell, accepts an offer, completes a trip) and demand events (ride requested, ride cancelled, ride expired unmatched) are published to a stream. A stream processor consumes both, keys by cell, and maintains sliding windows - a short window for reactivity and a longer window for stability - computing a utilisation signal per cell: open requests relative to available drivers, plus a queueing proxy such as the p95 wait for the cell. Utilisation is the input; the multiplier is the output of a policy function, not a formula hard-coded in the job.

**Hysteresis and damping are the difference between a price and a flicker.** Three mechanisms, all of them necessary:

- **Asymmetric smoothing.** Raise quickly, lower slowly. The asymmetry is deliberate: the cost of under-pricing a shortage is unmatched rides and stranded riders, while the cost of over-pricing for a few minutes is a fare that looks exploitative. A symmetric low-pass filter reacts too slowly upward and too quickly downward, which is exactly backwards.
- **A hysteresis band.** The multiplier does not move unless utilisation crosses a threshold and stays across it for a defined number of consecutive evaluations. A cell oscillating around the threshold produces a stable price instead of a price that twitches every window.
- **A rate limit on change.** A maximum delta per window and per minute, so no bug in the policy can move a price by 3x in one step. This is a safety rail against the policy, not against the data.

**The multiplier lives in an in-memory store and is served on a read path.** The processor writes `cell -> {multiplier, version, computed_at, policy_id}` to a low-latency store. The quote path reads it locally (with a short-lived cache, bounded staleness) rather than calling the processor. The store is not the source of truth for anything historical; it is a cache of the current price, and it is allowed to be lost and recomputed, which is what makes it cheap and fast.

**Quote-and-honour: the multiplier is versioned and latched at request time.** When a rider requests a ride, the quote record captures the multiplier value, its version and the policy id. The fare is computed from the latched values even if the current multiplier has moved. The quote has a TTL of its own; if the rider takes too long, the quote expires and a new one is fetched with an explicit "the price has changed" confirmation rather than a silent increase at capture. This is the single most important design decision in the answer, because it is where the engineering meets the product promise. A price that can change between the quote screen and the receipt is not a price, it is a lottery.

**Regulatory caps and a kill switch are configuration, with an owner and an audit trail.** Each cell has a cap (a maximum multiplier, sometimes a maximum fare), set by policy, owned by a named person, changed through the same staged config path as any other cell config, and logged with who changed it and why. The kill switch is separate from the cap: it disables surge in a cell entirely, returns to a base price, and is the button you press when the pricing is doing something publicly indefensible during a emergency. It must be reachable by on-call without a code deploy, and it must be tested, because a kill switch nobody has pulled is a rumour.

### The trade-off I would defend

I would defend **a damped, capped multiplier with a latched quote** and push back hard on "charge the true market-clearing price continuously". The market-clearing answer is theoretically elegant and operationally hostile. Its costs:

- **Trust.** A price that moves every window is impossible for a rider to reason about, and the riders who are most price-sensitive - who are often the ones with the fewest alternatives - are the ones who bear the volatility.
- **Explainability.** Support cannot defend a fare that was computed from a window the agent cannot see. A latched quote with a policy id is a fare you can explain in one sentence.
- **Regulatory exposure.** Several jurisdictions treat a displayed fare as a binding offer. A design that assumes the price is provisional until capture is a legal problem, not just a UX problem.

The cost I am accepting is real: with damping and caps, some trips go unmatched that a sharper price would have cleared, and driver earnings in a shortage are below what a clearing price would produce. I would rather leave a small amount of demand unserved and be able to say what the price was and why, than clear the market and lose the ability to explain it. I would also defend the asymmetric smoothing explicitly, because it is the part interviewers push on: "why not react symmetrically?" Because the two errors are not symmetric in cost, and a system that treats them as symmetric is optimising the wrong objective.

### What I would verify before committing

- **Demand elasticity by cell and by segment.** Without an estimate of what fraction of riders abandon at multiplier 1.5 versus 2.0, no cap can be set responsibly. This is the number that turns a pricing policy from an opinion into a decision, and if it is unknown, the honest answer is "we would run the experiment before setting the cap".
- **The window length against the noise level.** A 60-second window with a 10-second slide is a starting point; the right values come from how much the utilisation signal moves for reasons that are not real (a burst of pings, a batch of expiries) versus real.
- **The stale-quote rate.** What fraction of completed trips were priced on a quote older than its TTL, and what the rider saw in between. A high number means the quote TTL is wrong or the funnel is too long.
- **The provider and regulator rules for price display**, per city: whether a quote is binding, whether a cap exists, whether notice is required before a change. These are not engineering assumptions.
- **The cost and latency of the read path** at peak, including the cache staleness bound. A price read that is 30 seconds stale in a fast-moving cell is a different product from one that is 2 seconds stale.
- **Whether the kill switch has been tested in a game day**, and what the base price is when it fires. The failure mode of an untested kill switch is discovering at 3am that it also disables the fare estimate on the request screen.

---
## 5. R1.3 Live Trip Tracking for Millions of Concurrent Trips

### What they are testing

Whether you can design a write-heavy ingest path and a fan-out path without conflating them, and whether you know that a position stream's correct output under failure is **the last known position with a staleness marker**, not a gap and not a guess. The hidden question is about subscription state: millions of concurrent connections, each interested in one trip, and a registry that has to survive reconnects.

### The answer

**Ingest: high write rate, cheap writes, partition by driver.** Driver apps emit positions on an adaptive interval - frequent while on a trip (the interval is set by what the map needs to look smooth, not by what the backend can take), sparse while idle and sparse again when stationary. The ingest gateway partitions by driver id, which gives per-driver ordering without any global coordination, and writes through a durable log to two places: a **last-known-position store** (in-memory or a KV with TTL, keyed by driver, holding position, heading, speed, accuracy and timestamp) and an **append-only breadcrumb store** (wide-column or time-series, partitioned by `(cell, day, driver)` or `(trip_id, time bucket)`) for replay, dispute resolution and safety review.

Two stores, two purposes, and the separation is the point. The last-known store serves the live read path and is allowed to lose data, because the next ping replaces it. The breadcrumb store serves history and retention and is written once. Trying to serve both from one store produces either a read path that is too slow or a history that is too expensive.

**Fan-out: a connection registry keyed by trip, with subscription sharding.** Riders (and anyone they have shared the trip with) connect over WebSocket or SSE. The gateway maintains a registry `trip_id -> set of connection ids` and a reverse index `connection_id -> trip_id`. Subscriptions are sharded by trip id so that a given trip's fan-out is handled by one gateway shard; this keeps the fan-out local and makes the registry a partitioned data structure rather than a global one. The registry is itself replicated with a short TTL per entry, because a gateway crash must not leave a trip permanently "subscribed" to a dead connection.

**Do not fan out every position to every subscriber.** The publisher reads the last-known position on a throttle - one update per trip per few seconds, not one per ping - and pushes a delta. The client interpolates between received points along the route polyline (or dead-reckons between points when the polyline is unavailable) so the marker moves smoothly at the frame rate while the network sees one message every few seconds. This is the single largest cost lever in the design: fan-out cost scales with subscribers times update rate, and the update rate is a product choice that the client can disguise.

**Presence by heartbeat TTL.** A driver is "online" while heartbeats arrive within a grace window; the registry marks them stale after missed beats and offline after a longer one. The grace window must be longer than the worst plausible network hiccup and shorter than the time a rider will tolerate a marker that is not moving. Again, a measurable product parameter.

**Failure semantics: last known position plus staleness is correct; a dropped connection is not.** Concretely:

- Every position frame carries its source timestamp and a sequence number. The client displays "updated 12 seconds ago" when frames stop, rather than freezing silently or, worse, extrapolating indefinitely.
- Reconnect uses a resume token (trip id plus last sequence seen) so the client gets the gap or a fresh snapshot, explicitly labelled, rather than a silent jump.
- If the rider's connection dies entirely, the app falls back to polling on an interval, with the same staleness display. Degrading to a slower truthful feed beats a fast feed that lies.
- The trip's authoritative position for disputes and safety is the breadcrumb store, not the last-known store and definitely not the client. When a rider says "the driver went the wrong way", the answer comes from breadcrumbs, and the retention period for those is a legal question per jurisdiction, not a storage-cost question alone.

### The trade-off I would defend

I would defend **server-side throttling plus client interpolation** over per-ping fan-out, and I would defend it with the cost named: up to one throttle interval of positional lag, visible at speed (a vehicle covering distance between updates will appear to move in steps unless the client interpolates, and interpolation can be wrong at a turn). The benefit is that fan-out cost becomes a function of trips times a constant you chose, rather than trips times ping rate, and the client's smoothness becomes a rendering problem rather than a bandwidth problem.

The second position I would defend: **bounded retention on breadcrumbs, with the retention period set by the strictest applicable rule, not by the cheapest storage tier.** The counter-argument is that breadcrumbs are the most sensitive data the platform holds - a movement history of an identifiable person - and that keeping them forever is a liability with a compound interest rate. I would rather delete on schedule and accept that some long-tail disputes cannot be reconstructed than hold a permanent movement archive because "it might be useful".

### What I would verify before committing

- **Ping rate against battery and OS background limits**, per platform. A rate the backend loves that the phone's OS throttles in the background is a rate that does not exist.
- **Fan-out cost per trip per minute at peak concurrency**, and the gateway's connection count per node. This is the number that decides how many gateway shards you need, and it is driven by concurrent trips, not by total users.
- **Storage per trip-hour of breadcrumbs**, including index overhead, multiplied by retention, multiplied by daily trips. The result is usually larger than people expect and it is the argument for tiering or shortening retention.
- **Reconnect rate on mobile networks**, by network type. A high reconnect rate changes the registry design (resume tokens become mandatory, not a nicety) and the staleness thresholds.
- **The worst-case gap a rider will tolerate** before they call support. That number sets the polling fallback interval and the staleness threshold for showing a warning.
- **The retention and access rules for breadcrumbs in each city**, including who may be given a trip history and under what legal process. I would not ship the safety review tooling before that is answered.

---

## 6. R1.4 Multi-Region: A City That Keeps Working

### What they are testing

Whether you can say no to active-active with a reason, and whether you understand that failover for stateful, per-entity ownership is a **reassignment** problem, not a replication problem. Most candidates draw two regions with a bidirectional arrow and call it done. The scored answer names the failure domain, the ownership handoff, the fencing mechanism, and the honest cost of the asymmetry between trip state and everything else.

### The answer

**The cell is the failure domain; the city is the unit you protect.** Regions exist to host cells. A region failure is an event that strands a set of cities, and the design goal is that each stranded city resumes in a surviving region within a stated RTO, with no duplicated rides and no double charges. Availability of "the platform" in aggregate is a derived number; the number that matters operationally is per city.

**Within a region, spread across availability zones.** Trip state lives in a data tier that tolerates the loss of one AZ without losing committed writes - synchronous replication to a second AZ with a quorum, asynchronous to the third. This is standard and it is not where the interesting decision is; the interesting decision is across regions.

**Across regions: a single writer per trip, so failover means reassigning cell ownership, not merging state.** The ownership registry holds `cell -> (region, epoch)` in a small, boring, strongly consistent store (a consensus-backed KV is the usual choice). Every write to a trip carries the cell epoch. Storage rejects writes carrying a stale epoch. Failover is then a sequence, not an event:

1. Detection: the owning region is unhealthy (health signal from the cell's own probes plus an external witness, not from the region's own self-report, which is exactly the thing that is broken).
2. Lease acquisition: a surviving region acquires ownership of the cell, which increments the epoch. The acquisition requires a quorum so a partitioned region cannot self-promote.
3. Fencing: the old owner's writes start failing closed the moment the epoch moves. This is the split-brain guard, and it works because the storage enforces the epoch rather than trusting the owner to stop.
4. Catch-up: the new owner reads the committed trip state. If the data tier was replicated cross-region asynchronously, this is a read of a slightly stale replica plus a replay of any log the new owner can reach; the RPO is whatever the replication lag was, and that number must be stated, not assumed to be zero.
5. Resume: the cell's routers point new traffic at the new owner; in-flight clients reconnect and are told which region to talk to.

**The asymmetry, stated honestly: active-passive with fast failover is often correct for trip state, and active-active is often wrong for it.** Active-active for trips means two regions can accept writes for the same trip. The conflicts are not mergeable rows: two drivers matched to one rider, two fare captures, two safety escalations, a trip marked completed in one region and cancelled in the other. Resolving those conflicts requires either a consensus round per write (which is active-passive with extra steps and worse latency) or a conflict policy that is wrong for at least one of the parties. The availability gain from active-active is a few seconds of failover time; the cost is a class of bug that produces double charges and, in the worst case, a rider in a car that the system believes is somewhere else. That exchange is bad, and the answer should say so plainly.

Where active-active *is* right: stateless read surfaces (map tiles, help centre, fare estimate pre-quote, marketing), the tracking read path if the staleness bound allows it, and anything whose worst-case conflict is a stale read rather than a divergent write. Be specific about the line: **active-active for reads and stateless services, single-writer per cell for trip state, money and safety.**

**Capacity asymmetry is the bill for this design.** If any region must be able to adopt a neighbour's cells, every region needs headroom for the adoption case, which means N+1 capacity across the fleet, or a degraded mode where adopted cells run with reduced non-critical features. Pretending failover is free capacity-wise is the most common hand-wave in this answer. State the headroom policy: either pay for N+1, or accept that failover runs the surviving region in a degraded mode and say which features drop.

**Client routing.** Geo-DNS or anycast gets the client to a region, but the client must also understand a redirect: "this city is now served by region B" delivered as data, so the app does not keep hammering a dead endpoint. A client that caches a region affinity forever is a client that is broken for the duration of the incident.

### The trade-off I would defend

I would defend **active-passive per cell, with fast ownership reassignment, and active-active only for stateless and read-only surfaces** - and I would push back on the interviewer who suggests that a global active-active trip store is the modern answer. The cost of my position is explicit: failover takes minutes, not seconds, because it involves detection, a quorum lease, and a catch-up read; and I carry standby capacity that is idle most of the time. I pay both of those knowingly. The alternative buys a shorter outage for a rare event and pays with a conflict class that can double-charge customers and misreport a safety-relevant position.

The second trade-off, which I would raise before being asked: **I would accept a small RPO on trip state rather than synchronously replicate every write across regions.** Synchronous cross-region replication puts inter-region latency in the write path of every trip transition, which is a permanent tax for a rare event. The honest position is "RPO of the replication lag, measured, and a compensating check at resume" - not "zero data loss", which is a claim you can only make if you have paid the latency.

### What I would verify before committing

- **The actual failover time, measured in a game day**, broken into detection, lease, catch-up and client redirect. The designed number is always optimistic; the measured one is the RTO you can promise.
- **Whether the trip data tier can be caught up within that RTO** from the replica, and what the replication lag distribution is at peak (it is not a constant, and peak is when you need it).
- **The blast radius of the ownership registry.** It is the one component whose failure can strand every cell at once; it needs to be small, boring and replicated across regions with a documented quorum-loss behaviour.
- **Regional headroom for adoption**, per region, against the largest neighbour's peak. If it does not fit, the failover plan is fiction.
- **Whether any city's regulator requires in-country data residency**, which turns "adopt a neighbour's cell" into a legal non-starter for some pairs and must be known before the runbook is written.
- **The client's behaviour on redirect**, tested on the oldest supported app version, because that version is the one that will still be installed when the incident happens.

---
## 7. R1.5 A Payments Path That Is Correct During Partial Failures

### What they are testing

Whether you understand that a timeout is not a failure, and that correctness under partial failure comes from **reconciliation**, not from a distributed transaction. Anyone can say "use idempotency keys". The scored answer knows what the key is derived from, what to do with an unknown outcome, why the ledger is append-only, and who owns the exception queue at the end of the month.

### The answer

**Every call carries an idempotency key derived from business identity, not from a random UUID.** The key is `(trip_id, purpose, attempt)` where purpose is one of `authorise`, `capture`, `void`, `refund`. It is stable across retries because it is derived from what the operation is *for*, not from when it was attempted. The provider deduplicates on it within its own window, and the internal ledger keys on it too, so a retry cannot produce two effects even if the provider's window has expired. The attempt discriminator exists so that a legitimate second authorisation (a fare adjustment, a split tender) is a different key rather than an accident.

**Write path: local ledger entry plus outbox row in one local transaction.** The trip service does not call the payment provider inline. It appends the intended money effect to the ledger and writes an outbox row in the same database transaction. A relay publishes outbox rows to the payment executor. This is the transactional outbox, and its value is that the "I intend to capture" fact and the "please capture" message are atomic with each other: there is no window in which one exists and the other does not.

**The executor calls the provider, and treats a timeout as an unknown.** This is the heart of the answer:

- A timeout, a connection reset, a 5xx from the provider, or a gateway timeout all mean **the outcome is unknown**, not that the operation failed. The only correct response is to **query by idempotency key** (or by the provider's own reference if it was returned) until the outcome is known. Retrying blind is how you double-capture.
- The unknown state is a first-class state: `capture_unknown`. It has an owner, an ageing clock, a query loop with backoff, and an escalation path when the query itself keeps failing. A trip in `capture_unknown` is not a bug; it is a fact about the world that the system is representing honestly.
- A `4xx` with a definitive decline is a failure and takes the compensation path. A `2xx` is a success. Anything else is unknown. Conflating these three is the mistake that produces both double charges (treating unknown as failure and retrying) and lost revenue (treating unknown as success).

**A saga with compensating actions, and a dead-letter path.** The happy path is `authorise -> capture -> settle`. Every step has a compensation: `void` for an authorisation that will not be captured, `refund` (full or partial) for a capture that must be reversed, a credit for a goodwill adjustment. The saga is driven by the ledger state, not by an in-memory orchestrator that dies with the process. A step that fails definitively and has no automatic compensation lands in a dead-letter queue that a human works, with the trip, the amount, the provider reference and the reason attached. The replay tool is idempotent, which is what makes replaying it safe; a replay tool that can double-charge is worse than no tool.

**The ledger is double-entry and append-only.** Every money event appends a balanced pair: a debit to the rider receivable account and a credit to the platform's trip revenue account, or the equivalent for a refund. Balances are derived, never stored as mutable cells. Corrections are new reversing entries with a reason code. The properties this buys: the ledger can be replayed from the beginning and produce the same balances; any balance can be explained by the entries that produced it; and "what did the system believe at 14:03" is answerable, which is exactly what an incident review needs.

**The load-bearing claim: correctness under partial failure comes from reconciliation, not from the distributed transaction.** No distributed transaction spans the platform, the card network and the bank; there isn't one, and pretending otherwise is the deepest version of the mistake. What actually makes the money correct is a periodic **three-way reconciliation**:

1. The internal ledger, aggregated by provider reference and day.
2. The provider's settlement file, which is the provider's account of what it processed and what it will pay out.
3. The bank statement, which is what actually arrived.

Matching is many-to-one in both directions (a settlement batch covers many trips; a trip may be split across captures). Differences fall into four classes, and each has a different owner: timing (settles tomorrow - no action), fee (expected difference - booked to a fee account), genuine mismatch (an amount or a missing item - exception queue), and unknown reference (a provider item with no internal record - exception queue, higher severity because it may indicate a payment the platform did not initiate). The exception queue has a named owner, an ageing SLA, and a monthly count that is reviewed. Unmatched items are never silently written off; a write-off is a decision with a name attached.

The honest framing for the interviewer: the saga and the outbox reduce the *rate* of exceptions. Reconciliation is what makes the system *correct* when they happen anyway. A design with a beautiful saga and no reconciliation is a design that is correct only while nothing goes wrong.

### The trade-off I would defend

I would defend **"query by idempotency key, then reconcile, then compensate" over "retry until success"** - and I would defend the resulting user-visible consequence: some trips sit in an unknown money state for minutes, and a small number for hours, while the system finds out what happened. That is uncomfortable. The alternative is worse: blind retries produce duplicate captures whose correction requires a refund, a support contact and a customer who now distrusts the platform's billing. I would rather tell a rider "we are confirming your charge" than take their money twice.

The second position: **I would not use a distributed transaction across services even if the infrastructure offers one**, because the cost is availability of the whole money path during any participant's slow moment, and the benefit is a guarantee that reconciliation still has to verify. The outbox plus saga plus reconciliation gets the same end state with a failure mode that is local and repairable.

The third, smaller position: **I would capture at completion, not at request, in markets where the authorisation window permits it.** Capturing at request is simpler but means every cancellation becomes a refund, which is slower for the rider and noisier in reconciliation. Where the authorisation window is too short for a long trip, the answer is a re-authorisation, not a capture-then-refund.

### What I would verify before committing

- **The provider's idempotency semantics**, precisely: what the key is deduplicated on (key alone? key plus payload?), for how long, and what happens if the payload differs on a retry. These are contractual details, not documentation trivia, and they differ by provider.
- **The settlement file's timing, format and completeness**, including whether it includes declines and voids, and what timezone its day boundary uses. A reconciliation built on an assumed format is a reconciliation that will fail on the first month-end.
- **The steady-state unmatched rate, and its composition.** It is never zero. Knowing the baseline is what lets you tell "normal noise" from "a bug that is losing money".
- **The authorisation window per market and per card scheme**, and the maximum trip duration those windows must cover.
- **Currency, rounding and FX rules**, including who bears the rounding difference and how it is booked. Multi-currency platforms lose real money to rounding conventions.
- **The dispute and chargeback timeline the regulator or scheme requires**, which sets the minimum retention for evidence and the SLA for the exception queue.
- **Who owns the exception queue on a Sunday.** A control with no named owner is a report.

---

## 8. R1.6 Graceful Degradation When Maps or ETA Slow Down

### What they are testing

Whether you can specify a ladder rather than name a pattern. "Circuit breaker" is a component; the question is what the product does at each rung, what triggers the move, and which wrongness you are willing to ship. The scored answer has explicit thresholds and an argument about acceptable incorrectness.

### The answer

**A degradation ladder per capability, with explicit thresholds and automatic triggers.** For the location and ETA capability, five rungs:

| Rung | What the rider sees | Trigger (illustrative shape, values measured) |
|---|---|---|
| L0 full | Live-traffic ETA, route polyline, live map | Normal |
| L1 cached | ETA from a cache of recent origin-destination pairs, cached tiles, polyline from cache | Provider p99 above budget, or error rate above budget, for N consecutive windows |
| L2 heuristic | ETA as straight-line distance times a per-city, per-time-of-day factor; coarse map or cached tiles only | Cache hit ratio below a floor, or provider unavailable beyond a timeout budget |
| L3 coarse | Zone-level display, no polyline, ETA as a band ("8-15 min"), pickup point as a pin rather than a route | Heuristic inputs themselves degraded (geocoding failing, geofence lookup slow) |
| L4 disabled | An honest message, plus a fallback path (call dispatch, request without an estimate, book for a later slot) | All of the above failed, or the failure is ambiguous and unbounded |

The rungs are per capability, and the product is never degraded as a whole: matching can run on heuristic ETA, payments do not need maps at all, tracking needs positions but not routes, and the safety path does not participate in this ladder. **Degrade one capability, never the product** - the moment a dependency failure takes the request button away, the degradation design has failed its purpose.

**Per-dependency circuit breakers with budgets.** Each external dependency (map tiles, routing, distance matrix, geocoding, traffic) gets its own breaker with its own thresholds, its own timeout, and its own share of the request-path latency budget. The budget matters: a 300 ms timeout is only correct if the request path has 300 ms to give. Without a budget, each dependency independently believes it may take as long as it likes and the sum is what the rider experiences. Breakers open on error rate **or** latency, because a dependency that answers slowly is as damaging as one that answers with errors and is often harder to notice. Half-open probes prevent the flapping that a naive breaker produces when a dependency is intermittently healthy.

**Triggers are automatic, with hysteresis.** Enter a rung when the threshold is breached for N consecutive evaluation windows; leave only after M consecutive healthy windows, and never leave directly to L0 from L3 without passing through L2 long enough to prove stability. Manual override exists for on-call, is logged, and expires - an override that persists is how a temporary mitigation becomes a permanent, undocumented configuration.

**The argument: a wrong ETA is better than no ride.** This is the sentence the answer has to earn, not just state. The engineering question is not *whether* to degrade; it is *which wrongness is acceptable*. My answer: in descending order of preference, a truthful band beats a precise number that is systematically off, which beats a stale-but-labelled estimate, which beats no estimate at all, which beats no ride. So the ladder widens the band before it lies, and it labels staleness rather than hiding it. A rider who is told "10-20 minutes" and arrives in 12 is satisfied; a rider told "12 minutes" who arrives in 25 is not, even though the second number looked more confident.

Two implementation stances that fall out of this: **the heuristic factor is fitted, not guessed** (straight-line distance times a factor per city and per time band, derived from historical actuals, refreshed on a schedule, with a published accuracy bound), and **the UI is part of the mechanism** (band versus number, staleness label, an explicit "estimates are approximate right now" notice). A degradation ladder that only changes backend behaviour and leaves the app showing a confident number is not a degradation, it is a lie with better availability.

### The trade-off I would defend

I would defend **widening the ETA band and dropping precision over dropping the estimate**, and I would defend it against the product objection that a band converts worse than a number. My position: conversion is measured against a baseline that includes the cost of being wrong. A band that is honest keeps the rider; a number that is wrong loses them at the kerb, and the loss shows up as a support contact and a bad rating rather than as a funnel metric, so it is systematically under-weighted. If the experiment says the band genuinely converts worse even accounting for that, I would revisit - but I would want the experiment, not the intuition.

The second trade-off: **I would keep the degraded rung running for the duration of the incident rather than flip back and forth as the dependency recovers.** The cost is that the platform runs on heuristic ETA for longer than strictly necessary. The benefit is stability: flapping between L0 and L2 produces inconsistent quotes, cache thrash and a support queue full of "the app said 5 minutes and then 15". Hysteresis on the way down is worth more than a few minutes of suboptimal accuracy on the way up.

### What I would verify before committing

- **What the app does today when the ETA is absent or late** - does it block the request, show a spinner, or fall back? Most platforms have an accidental ladder nobody designed, and knowing it is the starting point.
- **The conversion impact of a band versus a number**, measured, including the downstream effect on cancellations and ratings. Without this, the product argument cannot be settled.
- **The heuristic factor per city and time band, and its error distribution.** A single global factor is wrong everywhere; the fitted version needs an accuracy bound you are willing to publish.
- **The cache hit ratio for origin-destination pairs**, by cell and by time of day. This is the number that decides whether L1 buys you minutes or seconds.
- **The provider's rate limits, burst behaviour and 429 semantics.** A breaker that opens on 429s and a breaker that retries aggressively both make a rate-limit problem worse.
- **The latency budget per dependency**, and whether it is enforced anywhere or merely documented.
- **Whether the safety path has any dependency on the map provider**, and if so, what its independent fallback is. This is the question that turns a good degradation answer into a defensible one.

---
## 9. R2.0 The RCA Method Behind the Four Questions

### What this round is testing

Whether your first move in an incident is **localisation** or **narration**. The weak answer is a list of possible causes ordered by recency bias ("was there a deploy?"). The strong answer converts the scope of the symptom into evidence, because in a cell-partitioned system the scope is the most informative fact available in the first minute - and it arrives before any log query returns.

### The answer

**Localise the blast radius before forming a hypothesis.** The four rounds of Round 2 are, deliberately, four different blast-radius shapes, and each shape has a different first question:

- **City-scoped.** One city, others flat. Points at the cell boundary: cell ownership and lease state, cell configuration (surge caps, service types, geofencing, localisation strings), city feature flags, the geospatial shard serving that cell, or a city-pinned third-party dependency (a local maps provider, a local SMS aggregator, a city-specific payment method). The first question is: *which of these changed in the last hour, and is the failure present for every request in the city or only a subset?*
- **Cohort-scoped.** Failures cluster on an attribute that is not geography: app version, platform, payment method, card range, account age, locale, vehicle type, a specific promotion. Points at a code path, a client release, a configuration flag evaluated per user, or a provider segment. The first question is: *what attribute do the failing requests share that the succeeding ones do not?*
- **Dependency-scoped.** Failures cluster on a step in the request rather than on a population: address search fails but matching works; ETA fails but the request succeeds. Points at one external or internal dependency. The first question is: *which step in the request path is failing, and what does that step call?*
- **Shard-scoped.** Failures or latency cluster on a storage partition: one database node, one Kafka partition, one cell's data file. Points at key distribution, a hot key, a node-level resource problem, or a query plan that changed. The first question is: *is the failure correlated with the data, or with the node?*

**Why "check the dashboards first" is a weak answer unless you say which dashboard and what you expect it to say.** "Check the dashboards" is a ritual. A diagnostic sentence has the form: *"I look at the error-rate-by-cell panel, and I expect it to show one cell elevated with the others flat - if instead two or three cells are elevated, the blast radius is not city-local and my hypothesis list changes completely."* That sentence contains a prediction, which is what makes it falsifiable and therefore useful. The interviewer is checking whether you can state an expectation before you look, because that is the difference between reading data and finding confirmation for a story you already believe.

**The order I would work in, regardless of shape:**

1. **Impact.** Who is affected, since when, how badly (no ride at all, or a slower ride). This sets the urgency and the escalation, and it is the only step that must not be skipped.
2. **Scope.** City, cohort, step, shard - determined from panels sliced by those dimensions, not from a general "is it down" view.
3. **Change correlation.** Deploys, config changes, feature-flag flips, credential rotations, dependency status pages, traffic anomalies. Correlation is not causation but in a system with this much instrumentation it is a strong prior, and the absence of any change in a window is itself evidence.
4. **Hypothesis, with a prediction.** State what you expect to see if the hypothesis is true, then look. Timebox it; if the prediction fails, discard the hypothesis rather than reinterpreting the data to fit it.
5. **Mitigate, then diagnose.** In an incident, restoring service comes before understanding it - but the mitigation must be chosen so that it does not destroy the evidence you need for the diagnosis (see section 12: halting a rollout preserves the ability to compare cohorts; restarting everything does not).

**Write the timeline as you go.** Timestamps, what you saw, what you did, what changed. Not for the postmortem's sake (though it helps), but because an incident has a way of compressing time and a written record is the only defence against reconstructing a story that flatters the responder.

### The trade-off I would defend

I would defend **spending the first three to five minutes purely on scope, even though it feels like standing still while the product is broken**. The cost is real: five minutes of an outage is five minutes, and there is always a tempting quick action (restart the service, roll back the deploy) that might fix it. The benefit is that a wrong quick action in a partitioned system can widen the incident: restarting a shared component takes out every city on it, rolling back a deploy that was not the cause loses the ability to compare versions, and cycling a database node during a hot-shard event turns a latency problem into an availability problem. I have seen more incidents extended by a confident wrong fix than by five minutes of reading.

The exception I would name: if the impact is on the safety path, mitigation comes first and localisation second, because the cost asymmetry is different. Scope discipline is for the money and growth paths; a safety incident buys urgency with a looser method.

### What I would verify before committing

- **That the dashboards are actually labelled by cell, cohort and version.** Many are not, and a panel that cannot be sliced by the blast-radius dimensions cannot support this method. Discovering that during an incident is a self-inflicted wound.
- **That deploy and config-change markers appear on the same time axis as the error panels.** Without them, step 3 is manual archaeology.
- **That the error taxonomy is stable enough to compare across versions.** If every release renames its error codes, cohort comparison is impossible and you will be reduced to guessing.
- **The time-to-detect for each class**, because a city-scoped failure that takes twenty minutes to notice is a monitoring problem that no amount of RCA skill fixes.

---

## 10. R2.1 Trips Fail to Start in One City Only

### What they are testing

Whether you can treat a scope as a diagnosis. "One city only" is the most informative sentence in the prompt, and the candidate who immediately lists generic causes (database down, network issue, deploy) has thrown that information away. The scored answer enumerates what is city-scoped, eliminates, then splits the cohort.

### The answer

**The city scope IS the diagnosis.** Enumerate what is scoped to a cell, and check each:

- **Cell ownership and lease state.** Is the cell owned by a region? Is the lease stuck, expired, or held by an owner that is not serving? A city where matching runs but writes fail closed is a lease problem, and the symptom is unusual: requests are accepted and then die at the transition.
- **City configuration.** Surge caps, service types enabled, geofence polygons, minimum fare, cancellation policy, driver document rules, pickup-point definitions. A malformed geofence or a service type accidentally disabled is a classic "one city" cause and it is config, not code.
- **Localisation and regulatory rules.** Driver hour limits enforced locally, required document checks, a new local rule that rejects requests whose driver or vehicle does not satisfy it. A rule that went live at midnight local time explains a failure that started at midnight local time.
- **City feature flags.** A flag flipped for the cell, or a flag whose default changed in a release and which the cell had not overridden.
- **The geospatial shard serving that cell.** Critically: is that shard shared with other cities? If it is, the failure would not be one city only - so a strictly one-city scope argues *against* a shared shard and points at the cell's own data or config. This is the kind of contradiction that is worth saying out loud, because it demonstrates the scope is being used as evidence.
- **A city-pinned third-party dependency.** A local maps or geocoding provider, a local SMS aggregator, a local payment method, a local identity-verification vendor. These fail in exactly one city and are easy to forget because they are not in the architecture diagram.

**Then split the cohort before touching anything.** "Trips fail to start" is not a cohort. Split by:

- **All trips, or one payment method** (a card authorisation failing for one issuer or one local method, while cash or wallet trips succeed).
- **One zone** (a geofence or pickup-point problem, or a road closure interacting badly with pickup selection).
- **One app version or platform** (a client release that changed the request payload in a way the cell's config rejects).
- **One service type** (standard works, premium fails because the premium eligibility check calls a local service).
- **One driver cohort** (new drivers failing document validation, while existing drivers are fine).

**What each hypothesis looks like in the data**, which is the part that makes the answer diagnostic rather than a list:

- *Config error*: every request in the city fails at the same validation step, the error message is identical, and the start time matches a config change to the second. Cohort split shows no differentiation - it is total.
- *Geoshard*: latency and errors on the shard, and other cities on the same shard are also affected. If they are not, the hypothesis is dead and you should say so.
- *Local dependency*: only the steps that call it fail. Address search fails while matching works, or the request succeeds but the ETA never returns, so the client blocks.
- *Lease/ownership*: requests accepted then no transitions; duplicate matches or zero matches; the ownership registry shows the cell with a stale epoch.
- *Feature flag*: a clean cohort split - the flagged population fails, the control population succeeds, with the split matching the flag's targeting rule.
- *Regulatory rule*: failures are correlated with driver attributes (hours, documents, vehicle age) rather than with riders or zones, and began at a local-time boundary.

### The trade-off I would defend

I would defend **not touching any shared component until the cohort split is done**, even when a restart looks tempting. The cost is minutes; the benefit is that I do not turn a city incident into a multi-city one by bouncing a shared dependency. I would also defend **checking the cell's configuration diff before reading any application logs** - in a cell-partitioned platform, config changes are the single most common cause of a strictly-local failure, and they are also the cheapest thing to check.

The second, less obvious position: **I would not roll back a deploy for a one-city failure until I know the deploy went to that city only.** If the release went to every cell and only one city is failing, the deploy is probably not the cause, and rolling it back costs the ability to compare versions across the fleet. The exception is a canary that is city-scoped by design - then the deploy and the city are the same variable, and rollback is the right first move.

### What I would verify before committing

- **Whether the city shares a geospatial shard or database with other cities.** This single fact changes the hypothesis list, and it is not always documented.
- **The exact start time to the minute, and what changed at that minute** - config, deploy, flag, credential, a local dependency's status page, or a local event (a holiday, a strike, a stadium egress).
- **The denominator.** "Failures doubled" means nothing without the request volume; a city with a hundred requests an hour and five failures is a different problem from one with fifty thousand and five hundred.
- **Whether the failure is total or partial in the city.** Total points at config, ownership or shard; partial points at cohort, dependency or a rule.
- **Whether the same city failed before, and what fixed it.** Recurrence is common and the runbook may already have the answer.

---
## 11. R2.2 ETA Calculations Slow During Peak

### What they are testing

Whether you can separate three things that all look like "slow": computation, queueing, and a slow dependency. The giveaway in the prompt is "during peak" - a symptom that only exists at load is a symptom about contention, not about correctness. The scored answer reads the latency distribution as a shape and tells you what each shape rules out.

### The answer

**Read the distribution before reading the graph.** The first diagnostic is the relationship between p50 and p99:

- **p50 flat, p99 exploding.** Queueing. A finite pool is saturated and a growing fraction of requests wait for a slot. The computation is fine; the admission path is not. Look at pool sizes, queue depths, wait times, and whether the tail is growing with offered load.
- **p50 and p99 both rising together.** Either the computation is genuinely slower under load (contention on a shared resource: CPU, lock, GC, cache eviction) or the dependency is slower for everyone. Distinguish by looking at the dependency's own latency at the same moment.
- **p50 rising while CPU is flat.** Almost always a dependency or a lock, not compute. A service waiting on a socket does not raise its own CPU.

**Then the order I would look, because each step rules something out:**

1. **Split by dependency.** The ETA path calls a routing or distance-matrix provider. Look at that provider's latency and its rate-limit responses (429s) at the same timestamps. If the provider's p99 is normal and yours is not, the provider is ruled out and the problem is in your call pattern or your pools. If the provider is returning 429s, the problem is quota, and scaling your service makes it worse.
2. **Cache hit ratio for ETA and route results.** ETA is highly cacheable by origin-destination pair, by cell, or by route segment. If the hit ratio is falling as traffic rises, the key space is too wide (pairwise OD explodes) or the TTL is too short, and every extra request is going to the provider. This is the most common peak-shaped cause and the cheapest fix.
3. **Pool saturation and queue depth.** Connection pools to the provider (often the real bottleneck: a pool sized for average load, exhausted at peak), worker/thread pools, and the inbound queue. Look at *wait time* specifically: a pool with a queue is a pool that is too small or a call that is too slow, and those have different fixes.
4. **Request coalescing.** Are identical or near-identical ETA requests being issued concurrently and computed separately? A screen that needs ETAs for twenty candidate drivers, or ten clients in the same building asking for the same route, should collapse into one upstream call. If coalescing is absent, peak multiplies duplicate work.
5. **Hot cells.** Peak means concentration: the same few cells (downtown, the airport, the stadium) generate a disproportionate share of ETA requests. Per-cell request rate reveals whether the load is uniform (a global capacity problem) or concentrated (a partitioning problem), and the fixes are different.
6. **Fan-out amplification.** One user action producing many ETA calls: a map screen that re-requests on every pan, a matching flow that scores every candidate with a live route, a client that polls. This is where a design change beats a capacity change.

**What each reading rules out**, stated as a table in the answer rather than as prose, because it shows the method:

- Provider p99 normal, internal p99 high: not the provider - look at pools, coalescing, contention.
- Provider 429s rising: quota, not capacity - fix with budgeting, coalescing, and a cache, not more replicas.
- Cache hit ratio dropping with load: key space or TTL - fix the key design.
- Pool wait time high, CPU flat: pool sizing or upstream slowness - not local compute.
- p50 flat, p99 up, queue depth up: admission control - shed or coalesce, do not scale blindly.
- Per-cell rate concentrated on a few cells: partitioning, not global capacity.

**The fix I would reach for first, in order:** coalesce duplicate requests, lengthen the cache TTL where the accuracy budget allows (with a stated staleness bound), budget the provider calls per request path (a hard cap on how many ETAs one user action may trigger), and only then add capacity. Scaling is the last resort because it converts a peak-shaped cost into a permanent one.

### The trade-off I would defend

I would defend **coalescing and caching over scaling out the ETA service**. Scaling is the intuitive answer and it is usually the wrong one: it meets the peak with capacity that sits idle the rest of the day, it does nothing about the provider's quota (which is often the actual constraint), and it leaves the design just as fragile at the next peak. Coalescing and caching change the shape of the demand curve, which is the only durable fix. The cost is honest: slightly staler ETAs (bounded and disclosed), more complexity in the request path, and the risk that a coalescing bug serves one rider's route to another (a correctness bug that must be designed out, not tested for).

The second position: **I would shed ETA precision before I would shed ETA availability**, which means under extreme pressure the service returns a coarser estimate rather than a timeout. This connects to section 8's ladder, and I would say so explicitly - Round 2 answers that reference the Round 1 degradation design show the candidate has one coherent model rather than a pile of incident tactics.

### What I would verify before committing

- **The provider's quota and burst limit, and whether the limit is per key, per account or per IP.** This is the fact that decides whether "scale out" is even available as an option.
- **The actual p99 attribution from traces, not averages.** Averages hide the queueing entirely; you need per-span latency to know whether the time is in your code, your pool, or the provider.
- **Whether "peak" is request-rate peak or concurrency peak.** A service can be fine at high rate with short calls and fall over at lower rate with long ones; the two peaks often occur at different times and the fix differs.
- **The cache hit ratio's sensitivity to TTL**, measured by OD-pair cardinality per cell. If the cardinality is high, caching by pair will not work and you need caching by segment or by cell.
- **The cost per ETA call**, because it turns the caching argument into a number and makes the trade-off explicit to a product owner.
- **The accuracy cost of the coarser estimate**, since the whole trade-off rests on it being acceptable.

---

## 12. R2.3 A Deploy Causes a Small Percentage of Payments to Fail

### What they are testing

Whether you can localise by cohort under time pressure, and whether you understand that in a money path the first action is to stop making new bad records, not to understand them. The trap is the candidate who starts reading code. The other trap is the candidate who rolls back reflexively without knowing what the failure is doing to the write path.

### The answer

**Localise by cohort before touching the deploy.** "A small percentage" is a cohort statement waiting to be resolved. Split by:

- **Provider** (one processor failing while another succeeds - a certificate, a credential, an endpoint, a contract change).
- **Payment method** (cards fail, wallets succeed, or one local method fails because its adapter changed).
- **Currency and card range/BIN** (a new validation rule rejecting a range that the old code accepted).
- **Cell or region** (the deploy went everywhere but only one cell's config triggers the bug).
- **App version and platform** (a client change in the payload, or an SDK bump that changed a field).
- **Account age or KYC state** (a new check that rejects accounts the old path allowed).

**Compare the error taxonomy against the previous version.** This is the highest-signal single step. Are these new error codes, or old codes at a new rate? Are the declines coming from the provider (a real decline) or from the platform (a validation rejection)? Are they timeouts (unknown outcomes) or definitive failures? A shift in the *mix* of errors is a much stronger signal than a rise in the total, because it points at the specific branch that changed.

**Check whether the failures are duplicates being rejected by idempotency - that is a good sign, not a bad one.** If the "failures" are a client retrying and the server correctly rejecting the second attempt with a conflict or a duplicate response, then the system is working as designed and the bug is in the client's retry logic or in the response code being interpreted as failure. This distinction matters enormously: a duplicate-rejection storm looks like a payment outage on a dashboard and is actually evidence that idempotency is holding. Say this out loud in the interview; it is the kind of detail that separates people who have operated a payment path from people who have read about one.

**Check configuration and credential rollout separately from code.** A deploy is often a bundle: code, config, feature flags, secrets, certificates, merchant identifiers, endpoint URLs. The code may be innocent while a rotated credential or a flipped flag is the cause. This is why the cohort split matters: a credential problem is usually provider-scoped or environment-scoped, not version-scoped, and it will not appear in a code diff at all.

**Then: halt the rollout first and decide second.** Stop the canary, freeze the ring, stop the pipeline. This is not the same as rolling back - halting preserves the ability to compare the failing cohort against the healthy one, which is the evidence you need. Then decide:

- **Roll back** when the failure risks corrupting a write path: a capture written without a matching authorisation, a wrong amount, a ledger entry that reconciliation will have to unpick, a duplicate charge. The cost of a rollback is a delay; the cost of a corrupted money record is a customer, a refund and an audit finding.
- **Halt and fix forward** when the failure is a read-only or a cosmetic defect, or when the rollback itself is riskier than the bug (a schema migration that cannot be reversed cleanly).
- **Halt and drain** when the failing cohort can be isolated: turn off the new path for the affected provider or method and keep the rest of the release live.

The decision criterion should be written down before the incident, in the release policy, so that the person at 2am is applying a rule rather than inventing one.

### The trade-off I would defend

I would defend **halting before diagnosing, and rolling back whenever the write path is at risk** - even though it means losing a release that is 99% good. The cost is obvious: the fix that was in the release is delayed, and if the release contained a compliance fix there is a real cost to the delay. The benefit is that you stop minting records that a human will have to reconcile, and in a payment system the cleanup cost of a bad record is an order of magnitude larger than the cost of a delayed deploy. I would say that explicitly: the asymmetry is not close.

The second position, which interviewers sometimes push on: **I would not hotfix forward in the money path during an active incident** unless the fix is a configuration change with a tested rollback. A code hotfix at 2am, deployed under pressure, into the component that moves money, is how a small percentage becomes a large one. The exception is a fix that only *disables* a path (a feature flag off), which is safe by construction because it cannot introduce a new behaviour.

### What I would verify before committing

- **The cohort size and its trend**, not just its level. A steady 0.5% is a bug; a 0.5% that is doubling every ten minutes is an emergency, and the difference changes the response.
- **Whether the failing calls reached the provider at all.** A failure before the network is a validation bug; a failure after is a reconciliation item. The two have different cleanup paths.
- **Whether the idempotency key format changed in this release.** A key format change disguised as a refactor is the classic cause of duplicate captures, because the provider no longer recognises the retry as a duplicate.
- **Whether any money moved for the failed cohort.** This is the fact that determines whether you have a bug or an incident, and it requires querying the ledger, not reading logs.
- **The rollback's own safety**, including whether the release included a schema change that the old code cannot read. A rollback that breaks on a forward-compatible assumption is worse than the bug.
- **Who is authorised to halt the rollout**, and whether that authority is pre-delegated (see section 14). If the answer is "the release manager, who is asleep", the policy is a fiction.

---
## 13. R2.4 A Hot Shard Overloading One Database Node

### What they are testing

Whether you can resist the reflex to re-shard. Re-sharding is a project with a migration, a dual-write period and a rollback plan; an incident is not the time. The scored answer diagnoses the *cause* of the skew first, because the cause determines whether re-sharding would even help, then walks a ladder of fixes ordered by invasiveness.

### The answer

**Diagnose the cause before re-sharding.** Four causes cover most real cases, and they need different responses:

- **A dominant tenant.** In a platform partitioned by city, one city can carry a large share of all trips - a dense metro, a tourist destination in season, a market where the platform is the leader. The shard key is fine in principle; the distribution is the problem.
- **A dense geospatial cell.** A stadium egress, an airport, a convention. Writes concentrate on one cell for ninety minutes and then disperse. This is a *time-shaped* skew, not a structural one, and re-sharding for it is like rebuilding a road because of one match day.
- **A sequential key.** Time-ordered identifiers (an auto-increment, a timestamp-prefixed UUID, a monotonically increasing sequence) put every new write on the last partition. The shard looks hot because the key is ordered, and no amount of re-sharding helps while the key stays ordered.
- **A naive shard key.** Sharding by city when one city dominates, or by `driver_id` when a small number of fleet accounts hold a large share of drivers, or by `rider_id` when a corporate account has thousands of riders under one billing entity.

**Diagnose with the distribution, not the latency graph.** The first query is the top-N share of writes (and reads) by shard key over the last hour, day and week. If the top key is a large multiple of the median, the skew is structural and you know which key it is. Then ask whether the hot key follows the clock (an event, a peak hour) or the calendar (growth, a new market) - the first is transient, the second will get worse. Then check whether the node is hot on CPU, IO or connections: CPU-bound points at computation, IO-bound at write amplification or index churn, connection-bound at a fan-out pattern. Those are three different problems that all present as "the shard is slow".

**The ladder of fixes, by invasiveness:**

1. **Verify the distribution before changing anything.** A surprising fraction of "hot shard" incidents are a query plan change: an index dropped, a scan introduced, a fan-out query that now touches every partition. If the key distribution is unchanged and the node is hot, the problem may be a query, not a key. This step costs minutes and prevents a re-shard that would not have helped.
2. **Isolate the hot tenant onto its own node.** Move the dominant city or the dominant account to a dedicated shard. This is the quick fix: it is reversible, needs no schema change, and it restores service. It does not fix the underlying skew - it buys time and makes the blast radius explicit.
3. **Add a read replica or a cache for the read path.** If the load is read-heavy, this is cheaper than any key change and often sufficient. It does nothing for write skew, so be honest about which one you have.
4. **Split the key by salting or bucketing.** Append a hash suffix (`city_id:0..n`) to spread one logical key across n physical partitions. This works, and it costs you specifically: **ordered scans and range queries break**, aggregations become scatter-gather across buckets, and any query that assumed "all rows for this city are contiguous" must be rewritten. Say the cost out loud, because the interviewer is listening for whether you know that salting is not free.
5. **Re-shard with a composite key**, chosen so that the dominant dimension is not the leading dimension: `hash(city_id) + time_bucket` for trip events, or `city_id + hash(driver_id)` for positions. This is the right fix and it is a project: dual-write, backfill, verify, cut over, keep the old path readable for a rollback window.

**The sentence to end the answer with: the quick fix is isolation; the right fix is the key; and re-sharding is a project, not a patch.** That ordering is the whole answer, and it is what distinguishes a candidate who has done this from one who has read about consistent hashing.

### The trade-off I would defend

I would defend **isolation now, key change later, scheduled with an owner and a window** - and I would push back on "let us re-shard tonight". A re-shard performed during an incident, by tired people, with a partial backfill and no verification, is how a hot shard becomes data loss. The cost of isolation is that the skew remains and the next dominant tenant will hit the same wall; I accept that because the next occurrence is a planned piece of work with a design review, and tonight is not.

The second trade-off, which is the more interesting one: **I would rather fix the key than add capacity**, even though capacity is faster. Adding a bigger node for the hot shard works until the growth continues, and then you are buying a bigger node every quarter for a design that will never be balanced. The cost of the key fix is the migration risk and the engineering time; the benefit is that the ceiling moves rather than the bill.

### What I would verify before committing

- **The top-1 and top-10 share of writes by shard key.** If one key is a large share of the total, the shard key is the problem and no amount of node capacity fixes it durably. If the distribution is flat and the node is still hot, the problem is elsewhere.
- **Whether the hot key is a tenant or a time bucket.** A time bucket means a sequential key; a tenant means a distribution problem. Different fixes.
- **The write amplification from secondary indexes.** A hot shard is sometimes a hot index, not a hot table, and dropping or restructuring an index is far cheaper than re-sharding.
- **The cost of dual writes during a migration**, including the extra load on the already-hot node. A migration that doubles the write load on a saturated shard is a migration that causes an outage.
- **The verification method for the backfill.** Row counts are not enough; you need a checksum or a sampled comparison, and a defined point at which the old path can be retired.
- **Whether the skew is seasonal.** A shard that is hot for six weeks a year needs a different answer (elastic isolation) from one that is hot permanently (key change).

---

## 14. R3.0 The Judgement Frame

### What this round is testing

Whether you understand that in a 24/7 product, decisions have to be made by the person who is awake, using criteria agreed when everyone was calm. This is not a question about courage or about escalation; it is a question about **pre-delegated authority** and about the difference between a feature and a promise. Candidates who answer with "I would escalate to the VP" are answering a different question, and the interviewer notices.

### The answer

**Pre-delegated authority is a written ladder, not a culture.** Three tiers, agreed in advance, documented in the runbook, and rehearsed:

- **Tier 1 - on-call may act alone.** Disable or degrade a non-money, non-safety feature; switch ETA to a cached or heuristic mode; lower a surge cap (never raise it); block a payment method or a provider that is causing failures; drain a cell; halt a rollout; enable a read-only mode. These are reversible, they are covered by section 8's ladder, and the cost of waiting for approval exceeds the cost of a wrong call.
- **Tier 2 - incident commander decides, with a second pair of eyes.** Cross-cell actions; disabling a service type in a city; a rollback that involves a schema change; anything that affects a regulator-visible commitment; customer compensation above a threshold.
- **Tier 3 - executive or legal, non-delegable.** Shutting a city down; anything that touches the safety path's guarantees; a public statement; a data-protection decision; a change to a price that has already been quoted at scale.

The tiers are not about seniority, they are about **reversibility and promise-breaking**. A decision that can be undone in five minutes belongs at Tier 1 no matter how important it feels. A decision that breaks a promise already made to a rider or a regulator belongs at Tier 3 no matter how small it looks.

**The difference between a promise and a feature.** A feature is something the platform ships and may change: a new matching rule, a recommendation surface, a promotions engine. A promise is something a user, a driver or a regulator has relied on: the fare that was quoted on screen, the pickup time that was committed, the safety commitment that an SOS will be answered, the regulatory cap on a multiplier, a driver's earnings statement. **Features may be degraded at Tier 1; promises may not be broken without a Tier 2 or Tier 3 decision, and even then the break must be visible and compensated.** This distinction is the single most useful thing to bring to a Round 3 conversation, because it turns a vague "should we turn this off" into a decidable question: is this a feature or a promise?

**Why degradation decisions must not be negotiable at 3am.** Three reasons, and they compound:

- **Negotiation costs minutes, and minutes are the currency of an incident.** A decision that takes fifteen minutes of calls has already spent the thing it was trying to protect.
- **The negotiation selects for the wrong decision-maker.** The person who answers the phone at 3am is not necessarily the person with the best judgement; they are the person with the most availability and often the strongest ownership bias. A structure that resolves by conversation favours confidence over correctness.
- **The outcome is unrecorded.** A decision made in a call leaves no artefact, so the same question is re-litigated at the next incident, and the postmortem cannot ask whether the ladder was right.

So the ladder is written, the triggers are metric-based, the decision is logged with the level, the trigger, the expected effect, the re-enable condition and the owner, and the log is reviewed. That is the whole frame.

### The trade-off I would defend

I would defend **giving on-call the authority to degrade a feature without approval, and withholding authority over anything that changes a price already quoted or a safety control.** The cost of the first is that some degradations will be unnecessary - a feature turned off for an hour that did not need to be - and the cost of the second is that some incidents wait longer than they should. I accept both, because the alternative trades a small amount of availability for a class of decision that should never be made quickly: a fare that changes after the rider agreed to it, or a safety capability switched off by someone under pressure who did not see the whole path.

I would also defend **making the ladder public inside the company**, including to the teams whose features are on it. The political cost is real - a product owner discovering that their feature is the first thing to go is an uncomfortable conversation - but the alternative is discovering it during the incident, which is worse.

### What I would verify before committing

- **That the ladder exists in the runbook and was used in the last incident.** An unused ladder is a document, not a control.
- **That the triggers are metric-based and observable by on-call without help**, and that the metric definitions are the same ones the product teams use (otherwise the argument at 3am is about definitions).
- **That the decision log exists and is reviewed**, with a named reviewer and a cadence.
- **Who holds Tier 3 authority out of hours, and how they are reached.** If the answer is "the escalation policy" and nobody has tested it, it is not a path.
- **Whether any of the ladder's steps change a promise**, in which case it is mis-tiered and needs to move up.

---
## 15. R3.1 Deciding to Degrade a Feature to Keep Rides Working

### What they are testing

Whether you can make an operational decision with criteria rather than with instinct, and whether you understand the organisational half: authority, logging, re-enable conditions, and the conflict of interest that appears when the person deciding owns the feature. This is a leadership question disguised as an availability question.

### The answer

**Four criteria, asked in order.**

1. **Is it on the money path or the safety path?** If yes, it is not a Tier 1 degradation (see section 14). Degrading a payment or a safety capability needs a second decision-maker, and some of it cannot be degraded at all. If no, continue.
2. **Does degrading it break a promise already made?** A quoted fare, a committed pickup time, a driver's accepted trip, an estimate the rider is looking at. Degrading a surface that has not yet made a promise is cheap; breaking one that has been made is expensive and visible.
3. **Is it reversible?** Can the feature be re-enabled by flipping a flag, and does re-enabling produce a thundering herd or a backlog that makes recovery worse? A degradation that is not cleanly reversible is a bigger decision than it looks.
4. **What is the blast radius of the degradation itself?** Which users, which cities, which downstream teams depend on the output. A "cosmetic" surface is often consumed by a partner or a regulator feed, and its removal is not cosmetic to them.

**Then the call, and the record.** The decision is logged as an incident action: who decided, at what time, which ladder level or which feature, which trigger, the expected effect, the re-enable condition, and the owner of re-enabling. That record is not bureaucracy; it is the only way to answer "why was this off for three hours" without reconstructing it from Slack.

**Then the communication.** Support and the status page need to know before the users do, in words that do not promise a restoration time nobody has. A degradation that is invisible to support becomes a queue of confused tickets and a set of agents improvising explanations.

**The organisational point, which is the actual answer:** **authority must be pre-delegated through a documented ladder so the call is not a negotiation at 3am.** Section 14 covers the tiers. What matters here is that the ladder is written *before* the incident, agreed with the product owners whose features are on it, and rehearsed. A ladder invented during the incident is a negotiation with extra steps.

**Name the conflict of interest.** The person deciding to degrade a feature is very often the person who owns its roadmap, its adoption metric or its launch date. That is not a character flaw, it is a structural bias, and it produces a predictable failure: the feature that is degraded last is the one whose owner is in the room. Two mitigations, both worth stating:

- **The ladder is ordered by user impact, not by ownership.** Which surface goes first is a decision made in advance, in writing, by people who are not currently on call. When the incident starts, the order is applied, not chosen.
- **Overriding the ladder upward is a deliberate act with a name on it.** Anyone may choose to keep a feature up longer than the ladder says, but they must record that they did so and why. The default is the ladder; the exception is attributed.

### The trade-off I would defend

I would defend **degrading the growth-facing surfaces first** - promotions, new-customer incentives, recommendations, personalisation, referral banners - and I would say so in the ladder in advance, knowing it is politically expensive. The cost is revenue and growth taking the hit before the trip experience does, and the argument inside the company will be that those surfaces are "revenue-critical". They are, in a normal week. In an incident, the platform's job is to move people, and a rider who cannot get a car does not care that the recommendation carousel is still up.

The second position: **I would rather degrade two features at Tier 1 than escalate one at Tier 2**, because the cost of escalation is time and the cost of an extra degradation is an hour of a non-critical surface being dark. I would defend that asymmetry explicitly, because interviewers often probe whether the candidate is too cautious. Caution that costs minutes in an incident is not caution, it is indecision.

### What I would verify before committing

- **What actually depends on the feature.** A "cosmetic" surface frequently shares a dependency, a database or a queue with a critical path; degrading it may not free the resource you think it frees. The dependency graph has to be real, not assumed.
- **Whether the degradation is visible and honest to the user.** A silently removed ETA is worse than a stated approximate one; a silently disabled promotion is fine.
- **Whether re-enabling is safe.** Recovery often causes a bigger spike than the original load (queued requests, retries, clients reconnecting). The re-enable plan needs a ramp, not a switch.
- **Whether the feature is on any regulator or partner commitment.** Some surfaces are contractually reported, and turning them off is a Tier 3 decision in disguise.
- **That the ladder's order was agreed by the owners of the features on it**, before the incident. If it was imposed, it will be argued with at the worst moment.

---

## 16. R3.2 An Incident on a Money or Safety Path

### What they are testing

Whether you can tell a story with judgement in it. This question is where candidates most often damage themselves, by inventing a dramatic incident with implausible details, or by telling a story in which they were right at every step. The interviewer is not checking the story's facts; they are checking whether the reasoning is yours and whether the reflection is real.

**A note before the template: this document cannot give you a real incident.** What follows is a template, and then a clearly labelled **illustrative and fictional** example to show the shape. Do not present the example as your own experience. A rehearsed fictional story is detectable - interviewers ask second-order questions ("who else was paged?", "what did the dashboard say at 03:10?", "what did you get wrong first?") and a story without a real memory behind it comes apart at the second question. Use the template on something that actually happened to you.

### The answer

The answer to this question is a story, and the only honest one is the story that actually happened to you. What the interviewer is scoring is not the incident but the reasoning inside it: the signal you trusted, the option you rejected, the cost you accepted, and the mechanism you left behind. So the answer is a structure applied to real material, and the structure has five moves. Build the structure first, then fill it from memory, then cut everything that is not one of the five moves.

#### The template (STAR, with the parts that carry the signal marked)

- **Situation.** The product surface, the scale, and your role - specifically what you were responsible for, not the team's responsibility. One or two sentences. The interviewer needs enough context to judge the decision, and no more.
- **What the monitoring showed.** The specific signals, in the order you saw them, and what they ruled out. This is where credibility is built: "capture-unknown rate rising while authorisation rate stayed flat" is a sentence that only someone who has seen a payment dashboard can produce. Name the panel, the metric, the shape of the curve, and the time.
- **The decision under uncertainty.** What you chose, what you did not know at the time, what the alternatives were, and why you rejected them. **This section must contain a real trade-off**, not a choice between good and bad. The strongest version names the option you rejected and the cost you accepted.
- **The outcome.** Includes the parts that were not good: the customers affected, the duration, the manual work. An outcome with no cost reads as a story.
- **The change that outlasted the incident.** The durable mechanism - an alert, a runbook, a reconciliation job, a design change, a policy - and evidence that it stuck. This is the part that separates a candidate who learned from one who recovered.

#### Illustrative example (fictional, not a real incident)

*This is constructed to demonstrate the shape. It is not the author's experience and must not be presented as the reader's.*

**Situation.** A payment capture service in one region, processing completed-trip captures for a set of cities. I was the on-call engineer for the money path that week, with the authority to halt a rollout and to switch the capture path into a deferred mode.

**What the monitoring showed.** At 02:47 the capture-unknown rate for the region rose from its baseline to a visible fraction of attempts within four minutes, while the authorisation success rate stayed flat. Provider latency was normal. The error mix was almost entirely timeouts, not declines. The trip-completion rate was unaffected, so riders were finishing rides that the platform had not yet collected for.

**The decision under uncertainty.** The unknown captures were not failures, and retrying them blind would have risked duplicate captures if the original calls had in fact succeeded. I halted the capture retry loop, switched the executor to a query-by-idempotency-key loop with backoff, kept rides running on authorisation-only with deferred capture, opened an exception queue for the unknown set, and paged the provider's support line. The alternative - rolling back the release - was rejected because the release had gone out six hours earlier and the unknown rate had been flat until 02:47, so the timing did not fit; and a rollback would have restarted the executor, losing the in-flight query state.

**The outcome.** No duplicate captures. A subset of trips were captured late, several hours after completion, and a support queue of riders who saw "payment pending" on their receipts. The provider's root cause was a certificate rotation on their side that failed one of their internal hops intermittently; it was not visible in their status page.

**The change that outlasted it.** Three things: an alert on capture-unknown rate as a first-class signal with its own runbook; a documented rule that a timeout is an unknown and the only permitted response is a query, encoded in the executor so it is not a matter of memory; and an hourly reconciliation pass for anything in an unknown state older than an hour, so a long-tail unknown cannot sit until the daily batch. The certificate expiry itself was added to a monitored inventory.

**What this example is doing, structurally.** It has a signal that ruled something out (provider latency normal), a decision with a rejected alternative and a named cost (late captures, support queue), an outcome that includes damage, and a durable change with three parts. Those moves, in that order, are the answer. The specifics must be yours.

#### What to substitute from your own experience

- **The trigger and the signal.** What you actually saw first, on which panel, and what it ruled out.
- **The trade-off.** The option you rejected, and the cost you accepted by choosing the other one. If you cannot name a rejected option, the incident was not a decision and you should pick a different one.
- **The number.** The scale of the impact - trips, customers, minutes, amount - as you actually know it. If you do not know it, say "I do not remember the exact number, it was on the order of..." rather than inventing precision.
- **The mistake.** One thing you got wrong in the first ten minutes. This is the highest-value sentence in the answer, because it is the only one that cannot be rehearsed convincingly without having lived it.
- **The durable change.** The mechanism that outlasted the incident, and how you know it stuck (it fired, it caught something, it was used in a later incident).

### The trade-off I would defend

I would defend **telling the interviewer what I got wrong first**, and naming the cost of the decision I made rather than presenting it as obviously correct. The cost is that it exposes a weakness at the exact moment I am being assessed. The benefit is that it is the only credible evidence of judgement: anyone can narrate a success, but the ability to say "I spent eleven minutes on the wrong hypothesis because I trusted the deploy marker" is a signal that cannot be faked, and interviewers weight it heavily for senior roles.

I would also defend **choosing a smaller, less dramatic incident** if that is what I actually have. A modest incident told with precision beats a dramatic one told with holes, and the interviewer can tell the difference within two follow-up questions.

### What I would verify before committing

- **Your own numbers before the interview**: duration, affected count, the amount, the number of people paged. Write them down; do not reconstruct them live.
- **The timeline of your own actions**, with times, because the interviewer will ask "and then what did you do" and a vague sequence reads as a composite story.
- **What the durable change actually was, and whether it is still in place.** "We added an alert" is weak if the alert was deleted six months later; the honest version of that is also a good answer.
- **Whether the incident is safe to discuss** under your employer's confidentiality rules, and anonymise accordingly. A candidate who leaks a customer's data while telling an incident story has failed a different test.

---
## 17. R3.3 Keeping On-Call Sustainable for a 24/7 Product

### What they are testing

Whether you have thought about the human system, not just the technical one. A ride-hailing platform has no maintenance window: there is a Friday night in every timezone, and the person holding the pager is part of the reliability design. The scored answer is specific about alert quality, escalation, error budgets and the metric that matters, and it does not treat burnout as a soft topic.

### The answer

**Alert quality over alert quantity, and the rule that makes it enforceable: every page must be actionable and tied to user-visible impact.** If a page does not require a human action, it is a ticket or a dashboard, not a page. If a page's condition cannot be connected to something a user experiences, it is a leading indicator at best - put it on a dashboard and let a person look at it when they are looking at things.

**The metrics that matter: pages per shift, and the fraction of pages that required an action.** These two numbers are the health of the rotation:

- **Pages per shift** is the load. A shift with more than a handful of pages is a shift where the responder cannot do anything else, and sustained load at that level produces the two failure modes that matter - missed pages because the responder has learned to triage by ignoring, and attrition.
- **The action rate** is the precision. A page that needed no action is a bug in the alerting, not a duty. Anything below a high action rate means the rotation is paying for the alerting team's uncertainty, and the fix is to delete or demote alerts, not to tell people to check more carefully.

**Tiered escalation with real timing.** Primary on-call, then secondary, then an incident commander for a declared incident, then the owning team for the service. Each tier has a documented response time and a documented authority level (section 14's tiers). The escalation must work without the primary being awake to trigger it: an unacknowledged page escalates automatically after a defined interval, because a person who is asleep, driving or in a tunnel cannot escalate.

**Error budgets so reliability and velocity are traded explicitly.** An SLO with a measured error budget, and a policy for what happens when the budget is spent: feature work pauses, reliability work takes priority, and the decision is made by policy rather than by whoever is most persuasive in the planning meeting. This is what prevents the failure mode where the platform accrues reliability debt silently until an incident forces a fire drill. The budget also gives the on-call a legitimate answer to "can we ship this": if the change threatens the budget, that is a measurable objection rather than a preference.

**Follow-the-sun for a global product.** A rotation that follows the working day - a region handing off to the next region as its day ends - means most pages land in someone's daytime and nobody is woken repeatedly at 3am local. The costs are real and should be named: handoff documentation, a consistent severity model across regions, and the risk that a regional team lacks context on another region's systems. That last risk is why follow-the-sun requires runbooks and a shared incident process, not just a rotation schedule. Where follow-the-sun is impossible (too few engineers, too few regions), the answer is a smaller night rotation with compensating time off, and an explicit acknowledgement that the night shift is a cost, not a norm.

**Compensation and time-in-lieu.** On-call is work. A rotation that expects a full working day after a night of pages is a rotation that will lose its senior engineers, and the people who remain will be the ones with the fewest alternatives. Time in lieu, a page-based allowance, or a follow-on rest day after a heavy night - the mechanism matters less than the acknowledgement that the hours are real.

**Blameless review with tracked actions.** Every significant incident gets a review that asks how the system allowed the error, not who made it. Actions have owners and deadlines, and the count of overdue actions is reviewed like any other metric, because an action list that nobody closes is a list of things the organisation has decided to live with. Blameless does not mean consequence-free for systems: the action is usually a mechanism (an alert, a guardrail, a test, a design change), not a reminder to be careful.

**Handoff discipline and runbooks.** A handoff is a structured message: what is open, what is being watched, what is fragile, what changed. Not "all quiet". A runbook is a tested procedure, not a paragraph; the test is whether someone who has never handled that incident can follow it at 3am without asking a question. Runbooks that have never been executed are fiction, and the way to find out is to run them in a game day.

### The trade-off I would defend

I would defend **deleting alerts aggressively and accepting a small risk of missing something**, because an exhausted on-call is a larger reliability risk than a missing page. The cost is real and I would name it: some incidents get detected by users before the platform, and the first report comes through support rather than monitoring. I accept that for the non-critical paths, and I do not accept it for the money and safety paths, where the alerting gets the investment and the review. The asymmetry is deliberate.

The second position, which is often the one interviewers push on: **I would pay for follow-the-sun even when the headcount math is uncomfortable.** The alternative is a permanent night shift carried by a subset of the team, which selects for people who will tolerate it and quietly loses everyone else. The cost is duplication of context and a heavier process; the benefit is a rotation that a senior engineer will stay in, which is the only thing that makes the pager sustainable over years rather than months.

### What I would verify before committing

- **Pages per shift and the action rate, measured over the last quarter**, not felt. Most teams are surprised by both numbers, and the surprises usually point at specific alerts to delete.
- **Time to acknowledge and time to escalate, measured**, not the documented target. A tier that takes twelve minutes to acknowledge is not a tier, it is a hope.
- **The overdue action count from postmortems**, and its trend. This is the clearest signal of whether the review process is real.
- **Whether the runbooks were used in the last three incidents**, and whether they were correct. A runbook that was wrong is worse than one that is missing, because it wastes the first five minutes confidently.
- **The distribution of pages by hour**, which tells you whether the rotation is follow-the-sun in name or in fact.
- **Who is excluded from the rotation and why** (contractors, new joiners, part-time staff), because the exclusion list is often where the sustainability problem hides.

---

## 18. Closing: The Through-Line and the Shelf

### 18.1 What all thirteen answers were actually doing

Strip away the topics and the thirteen answers are one argument made three ways.

**Round 1 is about ownership.** Every design answer reduces to who owns the trip, what they hold, and how the ownership is transferred or lost: the offer as a lease, the quoted price latched at request time, the connection registry keyed by trip, the cell ownership epoch, the idempotency key on every money call, the degradation ladder as a set of explicit rungs. In each case the specific mechanism differs and the shape is identical - a bounded, fenced, idempotent unit of authority with a defined failure mode. A candidate who can produce that shape under time pressure will pass Round 1 in any marketplace domain, not just ride-hailing.

**Round 2 is about evidence.** Every incident answer reduces to: the scope of the symptom is the first piece of evidence, the hypothesis must make a prediction, and the mitigation must not destroy the ability to diagnose. City-scoped means a cell boundary; cohort-scoped means a version or config boundary; dependency-scoped means a step in the path; shard-scoped means a storage boundary. The candidate who sorts the world by those boundaries does not need to have seen this exact failure.

**Round 3 is about promises.** Every judgement answer reduces to: a feature may be degraded, a promise may not; authority is delegated in advance so the decision is not a negotiation at 3am; and the record of the decision is part of the design. The on-call answer is the same argument applied to the humans - an alert that requires no action is a promise the platform made to itself and did not keep.

**The sentence that connects all three:** *the trip is the unit of ownership, the promise is the unit of trust, and the scope is the unit of diagnosis.* If you remember one line from this document, that is the one, and everything else in it is an elaboration.

### 18.2 How to practise with this document

- **Answer out loud, in the four-part shape, with a timer.** The shape is the point: the trade-off and the verification list are the parts that are usually missing, and they are the parts that are scored.
- **Pick one answer and argue the opposite position with yourself.** "Why not active-active for trip state?" is a much better exercise than re-reading section 6, because the interviewer will ask it.
- **Replace every figure with a measurement you would actually take**, and say what you would do if the measurement disagreed with the design. An answer with no measurement in it is a diagram, not a design.
- **Rehearse the incident story on something real**, using section 16's template, until the timeline is automatic and the mistake is easy to say.

### 18.3 The shelf

This document is the applied companion to the repo's system-design shelf. The disciplines it uses without re-teaching them:

- [nalsd_system_design_guide.md](nalsd_system_design_guide.md) - the concrete-numbers design method; the source of the "what I would verify" discipline used in every answer here.
- [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) - availability as a number and a budget, the deployment and data-layer mechanics behind sections 6 and 17.
- [distributed_systems_engineering_guide.md](distributed_systems_engineering_guide.md) - leases, fencing tokens, idempotency, the outbox and reconciliation, in depth; sections 3, 6 and 7 are applications of it.
- [system_design_interview_insiders_guide.md](system_design_interview_insiders_guide.md) and [google_system_design_interview_guide.md](google_system_design_interview_guide.md) - the loop structure and the rubric, including why the trade-off and verification parts of an answer are weighted.
- [grokking_system_design_companion_guide.md](grokking_system_design_companion_guide.md) - pacing a 45-minute answer, which is how the four-part shape fits into a real interview slot.
- [distributed_rate_limiter_guide.md](distributed_rate_limiter_guide.md) - the quota, budget and throttling mechanics used in sections 8 and 11.

The through-line back to the shelf: **the sibling guides teach the disciplines; this document is what those disciplines sound like when someone is asking you to decide, at speed, about a product that moves people.** The design is only as good as the promise it keeps, and the promise is only as good as the ownership behind it.
