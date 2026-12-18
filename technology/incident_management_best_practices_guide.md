# Production Incident Management: The First Fifteen Minutes

**The Operating-Practice Deep-Dive — an Incident Is an Organisational Event, the Cost Is Paid Before the Alert, the Declaration Right Is the Design — What Counts as an Incident, the Lifecycle as Nine Decisions, Detection and the First Minute, Severity and Declaration Authority, the Five Seats, Communication Cadence, Mitigation Before Diagnosis, Runbooks That Have Been Run, the Tooling Layer and Its Limits, Metrics That Lie, the Postmortem and the Action Graveyard, the Case Against All of It, a Cymbal Bank Payments Example on a Regulatory Clock, the Claims Audit, and What Could Not Be Verified**

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore
> **Series:** Technology / Reliability & Operations — the *operating practice* companion to the SRE, resilience and operational-support guides: what an organisation does between the alert and the close.
> **Audience:** on-call engineers and incident commanders who carry the pager; engineering managers who own the roster, the severity ladder and the declaration rights; and the architect in a regulated institution who has to answer a supervisor's question about what happened in the first fifteen minutes.
> **Context — and the boundary, stated up front:** This guide owns **detect → declare → command → communicate → mitigate → close → learn** as an operating practice. It deliberately does **not** re-teach what sibling guides own, and it links rather than restates:
> - **ITIL 4 practice theory, the practice catalogue, the SVS, the tiered L1/L2/L3 support model** — [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) owns these (its §3.1 is the incident-management practice itself: purpose, severity-ladder shape, the bridge, the ticket lifecycle). This guide assumes that section and does not rewrite it.
> - **What AI changes about SRE measurement, error budgets, toil, on-call and the postmortem** — [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) owns these (its §3–§5 measurement, error budget and toil; §6 on-call; §7 the postmortem). Where this guide touches the same ground it is the *human operating practice*, not the machine-measured one.
> - **BCP, DR, crisis management, impact tolerances, and the regulatory resilience regimes (DORA, MAS, PRA/FCA, BCBS)** — [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) owns these. This guide references **one** regulatory notification clock, in the worked example only, and links there for the regime detail.
> - **Deliberate fault injection and game days** — [chaos_engineering_guide.md](chaos_engineering_guide.md) owns these. This guide uses drills only as a runbook-verification and role-familiarity practice.
> - **DRI as a management concept** — [../management/directly_responsible_individual_guide.md](../management/directly_responsible_individual_guide.md) owns it. §6.4 here says what a DRI is *not* on an incident bridge and points there.
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Last Updated:** December 2026
> **Primary Sources for this pass (all extracted live on 18 December 2026 unless dated otherwise):** the Google SRE corpus at [sre.google](https://sre.google/) — *Site Reliability Engineering* chapters **13 (Emergency Response), 14 (Managing Incidents), 15 (Postmortem Culture), 6 (Monitoring Distributed Systems), 29 (Dealing with Interrupts)**; *The Site Reliability Workbook* chapters **5 (Alerting on SLOs), 9 (Incident Response), 10 (Postmortem Culture)**; and the public **Incident Management Guide** at sre.google/resources; the **FEMA National Incident Management System** doctrine and course material (the Incident Command System and its 1:5 span-of-control guideline); Richard Cook's **How Complex Systems Fail** (text at how.complexsystems.fail); **NIST SP 800-61 Rev. 3** (April 2025, publication record on csrc.nist.gov); **DORA** — Regulation (EU) 2022/2554 **Article 19** and the two delegated regulations that operationalise it: **Commission Delegated Regulation (EU) 2024/1772** of 13 March 2024 (classification criteria and materiality thresholds) and **Commission Delegated Regulation (EU) 2025/301** of 23 October 2024 (reporting time limits); **DORA's own metrics guide and metrics history** at dora.dev; the **PagerDuty Incident Response** public documentation index; and vendor documentation for **Atlassian Statuspage** and **Atlassian Opsgenie**.
> **Scope note on verification:** every DORA provision in this guide was read through a full-text mirror (`springlex.eu`) because **EUR-Lex refused automated extraction on 18 December 2026** — the same retrieval failure the sibling chaos guide recorded on 17 September 2026. The mirror reproduces article text and states that the authentic version is the one in the *Official Journal*. Read it on EUR-Lex in a browser before relying on it in a submission. Where extraction failed for a vendor page (PagerDuty's incident-response sub-pages now 404 and point at a new docs host), I record the failure in §16 rather than paraphrasing what I did not read.
> **Integrity convention:** ✅ = verified this pass against the cited source; ⚠ = flagged, partial, or dependent on a non-primary source; ❌ = rejected (asserted somewhere, found false or unsupported).
> **Illustrative figures:** Every number attributed to **Cymbal Bank** (the only bank persona in this repository) is **explicitly fictional and illustrative** — a worked shape, not a benchmark, not a survey result, and not a claim about any real institution. Where this guide gives a house-policy proposal (a rule I would write into a bank's incident policy), it is labelled **house-policy proposal** and is an argument, not a verified practice.

**How this guide is organised.** §1 draws the boundary and states the thesis, including the part of it that could be falsified. §2 asks what counts as an incident, and prints the live disagreement about customer-visible degradation. §3 turns the lifecycle into a table of decision rights — who may act, on what evidence, and what happens by default when nobody is around. §4 is detection and the first minute. §5 is the one that matters most: severity, declaration authority, and the asymmetry between escalating and de-escalating — including the fact that a bank runs **two** ladders, not one. §6 is the five seats and what command is not. §7 is communication and cadence discipline. §8 argues that mitigation before diagnosis is a practice with pre-authorised moves and rehearsed boundaries, not a slogan. §9 is the runbook and the playbook, and the quarterly-run rule. §10 is the tooling layer and the claim that tools encode rights rather than grant them. §11 is the metrics, including the metric DORA itself renamed. §12 is the postmortem and the action graveyard. §13 prints the case against everything above as strongly as it can be made. §14 is a Cymbal Bank payments incident that turns on a regulatory clock and an affected customer segment. §15–§17 are the claims audit, the honest gaps, the glossary, the cross-references and the close.

## Table of Contents

1. [The Overview, the Boundary and the Thesis](#1-the-overview-the-boundary-and-the-thesis) — 1.1 the claim · 1.2 what this guide does not own · 1.3 the decoder · 1.4 the falsifiable part
2. [What Counts as an Incident](#2-what-counts-as-an-incident) — 2.1 five words used as one · 2.2 the ladder nobody can decline · 2.3 the honest disagreement · 2.4 a test you can apply at 3 a.m.
3. [The Lifecycle as a Set of Decisions](#3-the-lifecycle-as-a-set-of-decisions) — 3.1 the decision-rights table · 3.2–3.6 stage by stage · 3.7 the pre-granted list
4. [Detection and the First Minute](#4-detection-and-the-first-minute) — 4.1 symptoms not causes · 4.2 SLO alerting in one screen · 4.3 alert volume as a behaviour modifier · 4.4 MTTD and its traps · 4.5 the metric I would rather have
5. [Severity and Declaration Authority](#5-severity-and-declaration-authority) — 5.1 two ladders · 5.2 who may declare · 5.3 what makes it major · 5.4 the re-grading asymmetry · 5.5 declaration latency is real
6. [Roles](#6-roles) — 6.1 the five seats · 6.2 command is not doing · 6.3 roles do not follow the org chart · 6.4 what a DRI is and is not · 6.5 span of control in a 20-person bridge · 6.6 relief
7. [Communication](#7-communication) — 7.1 who speaks for the bank · 7.2 the status page is not the comms · 7.3 cadence discipline · 7.4 the stakeholder map · 7.5 the client-notification tail
8. [Mitigation over Diagnosis](#8-mitigation-over-diagnosis) — 8.1 the order of operations · 8.2 the five pre-authorised moves · 8.3 a practice not a slogan · 8.4 where it is wrong
9. [The Runbook and the Playbook](#9-the-runbook-and-the-playbook) — 9.1 the difference · 9.2 what belongs · 9.3 how they rot · 9.4 the quarterly-run rule · 9.5 when the runbook does not hold
10. [The Tooling Layer](#10-the-tooling-layer) — 10.1 four tools · 10.2 paging · 10.3 channels · 10.4 dashboards · 10.5 timing · 10.6 tooling cannot grant authority · 10.7 the lifecycle risk of the tools
11. [Metrics That Inform and Metrics That Lie](#11-metrics-that-inform-and-metrics-that-lie) — 11.1 the five usual suspects · 11.2 Goodhart and DORA's own warning · 11.3 MTTR was redefined by its popularisers · 11.4 why a target produces early closure · 11.5 what to measure instead
12. [The Postmortem](#12-the-postmortem) — 12.1 blameless as practice · 12.2 timeline · 12.3 contributing factors · 12.4 the action list · 12.5 the action graveyard · 12.6 when not to write one · 12.7 the regulatory tail
13. [The Case Against These Best Practices](#13-the-case-against-these-best-practices) — 13.1 the strong version · 13.2 process theatre · 13.3 severity inflation · 13.4 the channel as performance · 13.5 documents only · 13.6 the burden on responders · 13.7 one person and a phone · 13.8 the empirical objection · 13.9 what survives
14. [A Cymbal Bank Worked Example](#14-a-cymbal-bank-worked-example) — 14.1 the setup · 14.2 the declaration decision · 14.3 the classification and the clock · 14.4 the comms cadence · 14.5 what each wrong decision costs · 14.6 the close and the final report · 14.7 what it does not prove
15. [Claims Audit](#15-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [Glossary, Cross-References, and The Close](#17-glossary-cross-references-and-the-close)

## 1. The Overview, the Boundary and the Thesis

### 1.1 The Claim

An incident is not a technical event that is managed as it happens. It is an **organisational** event, and most of its cost is paid in the first fifteen minutes — by whether anyone was **authorised** to declare, whether anyone **had the pager**, and whether the **channels and the information existed before the alert**. The practices that work decide those three things in advance. Incident management, on this reading, is a **decision-rights design, not a tooling purchase**: tools only encode the rights the organisation already granted.

Three consequences follow, and they are the spine of this guide:

- **If nobody may declare alone, the ladder is decoration.** A severity ladder that any single responder must ask permission to climb is not a ladder; it is a queue with a colour scheme. The right to declare is a *pre-granted* right or it is not a right (§5).
- **If the channel does not exist before the alert, the first ten minutes are spent building it.** The Google SRE Workbook's advice is explicit: decide and agree on a communication channel beforehand, because "no Incident Commander wants to make this decision during an incident" ✅ (sre.google, *Workbook* ch. 9, extracted 18 Dec 2026). Tools make this cheap; policy makes it automatic.
- **If the mitigation is not pre-authorised, the responder will diagnose instead.** "Restore first, root-cause later" is not a slogan an individual can hold under pressure; it is a list of moves the organisation agreed in advance were safe to take without asking (§8).

### 1.2 What This Guide Does Not Own

Being clear about this is not courtesy; it is what keeps four guides from telling four versions of incident management.

| Subject | Owner | This guide's relation to it |
| --- | --- | --- |
| ITIL 4 practice theory, the 34 practices, the SVS, the tiered L1/L2/L3 support catalogue, the ticket lifecycle | [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §2–§4, §3.1 | Assumes it. Does not restate the practice definitions or the tier model. Where this guide and ITIL use the word *incident* differently, §2 says so. |
| What AI changes about measurement, error budgets, toil, on-call and the postmortem | [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) §3–§7 | Links. This guide's on-call and postmortem material is the *human decision structure*, not the machine-measured one. |
| BCP, DR, crisis management, impact tolerances, the regulatory resilience regimes and their testing/assurance expectations | [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) | Links. Uses one notification clock in §14 as a worked mechanic and does not describe the regime. |
| Deliberate fault injection, game days, chaos experiments | [chaos_engineering_guide.md](chaos_engineering_guide.md) | Links. Uses drills only to verify runbooks and seat-familiarity. |
| DRI as a management concept (accountability, delegations, the management system) | [../management/directly_responsible_individual_guide.md](../management/directly_responsible_individual_guide.md) | Links. §6.4 says only what a DRI is *not* on a bridge. |
| Availability mathematics, SLO/error-budget machinery, deployment strategies, resilience patterns | [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) | Links. §8 names the mitigation moves and points there for the mechanics. |

### 1.3 The Decoder

Five words carry the whole argument. They are defined here so that §2 onwards can use them precisely.

- **Declare** — the act of an authorised person placing an event on the ladder and opening the response structure. It is a *status* change, not a judgement about fault, and it is reversible *upwards* more cheaply than downwards (§5.4).
- **Escalate** — moving a declared incident up the ladder, or calling in a role. Cheap, expected, and (in a working design) not a failure.
- **Command** — holding the high-level state and assigning roles, not applying technical fixes. Google's *SRE Book* is blunt about the default: "*de facto*, the commander holds all positions that they have not delegated" ✅ (ch. 14, extracted 18 Dec 2026).
- **Mitigate** — reduce customer impact. Distinct from *resolve* (the fault is gone) and from *diagnose* (you know why). The SRE canon's ordering is "Stop the bleeding, restore service, and preserve the evidence for root-causing" ✅ (ch. 14).
- **Regrade** — deliberately move a declared incident down (or up) the ladder, in writing, with a named approver. The hardest single act in this guide (§5.4).

### 1.4 The Falsifiable Part

A thesis that cannot lose is not a thesis. This one can. It would be weakened or wrong if:

1. **The first fifteen minutes were not where the cost sits.** If incident-cost data showed that most loss accrues an hour or more after detection — in the long tail of a badly-mitigated incident — then pre-granted declaration rights would be a second-order concern and the design effort should move to mitigation depth and failover. *I could not verify any dataset that answers this question* (see §16). The thesis's central empirical claim is therefore **unverified**, and §13.8 treats that as a serious objection rather than a footnote.
2. **Authority design were not the binding constraint.** If organisations with clear pre-granted rights still responded badly in measurable numbers, and organisations with muddled rights responded fine, then the decision-rights framing would be a story told after the fact. *No such comparison was found in this pass.*
3. **Incident discipline produced worse outcomes than improvisation at small scale.** This is a live argument, and §13.7 prints it.

What the thesis *can* claim without that data: the three things above are **design choices**, they are cheap to make, and organisations demonstrably fail to make them — the SRE literature is full of cases where the response structure existed and the declaration still arrived late (§5.5). The thesis is about where the leverage is, and the lever is real even if the cost curve is unmeasured.

## 2. What Counts as an Incident

### 2.1 Five Words That Get Used as One

Most disagreement about incident management is disagreement about the noun. The five words below are used interchangeably in meetings and mean materially different things at 3 a.m. The definitions are this guide's working usage; the ITIL practice definition of *incident* (an unplanned interruption to, or reduction in the quality of, a service) is the sibling's material and is not re-derived here — see [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §3.1 ✅.

| Word | Working definition (this guide) | What it obliges | The tell that it is this and not something else |
| --- | --- | --- | --- |
| **Incident** | An event that has been **declared** and is being responded to under the ladder. The word names a *response state*, not a fact about the world. | A declared owner, a channel, a cadence, a severity. | Somebody is accountable for the next update. |
| **Problem** | The underlying condition that produces incidents, whether or not another incident is open. | Investigation, a known-error record, a permanent fix through change. | It survives the restore: the incident is closed and the condition is not. |
| **Outage** | A service is unavailable to its users, in whole or in part, for a period. | Nothing by itself — an outage can be planned (maintenance), tolerated (inside an SLO), or an incident. | Availability, not response. An outage is a *measurement*; an incident is a *decision*. |
| **Degradation** | The service works, but worse: slower, partially failing, one channel or one segment affected. | The hardest judgement call on this page (§2.3). | Users can complete the task, but some cannot do it normally. |
| **Near-miss** | An event that would have caused impact but did not, or was caught before a customer saw it. | A record and a look — the cheapest learning available. | The only cost was the attention it consumed. The only reason to log it is that next time the guard may not hold. |

The distinction that does the most work is **outage versus incident**: availability is a measurement, declaration is a decision. An organisation that treats them as the same thing ends up with a ladder that classifies *the weather* instead of classifying *what it is doing about the weather* — and that produces the two failure modes in §2.2, simultaneously.

### 2.2 The Ladder Nobody Can Decline

**A ladder nobody can decline is a ladder nobody uses.** The sentence has two readings and both are true:

- **Nobody is required to use it.** If the declaration decision leaves no trace — no question in the postmortem, no line in the review, no consequence for under-declaring — then declining to declare is free, and people take free options. The ladder becomes a document that exists because an auditor asked for a document. A severity ladder has to be *used against* someone occasionally: the choice not to declare gets reviewed with the same seriousness as the choice to declare. That is uncomfortable and it is the point.
- **Nobody is allowed to refuse a rung.** The mirror failure: a ladder where the rung is imposed from above without the responder's agreement and without the tools to run it. Responders then comply in form ("SEV-1 declared") and behave as if SEV-3. A ladder that cannot be declined *by the person who has to operate it* is also a ladder nobody uses.

So the design target is not "make people declare more" or "make people declare less". It is: **make the declaration decision cheap, visible and reviewable.** Cheap means one person can do it without asking (§5.2). Visible means it has a timestamp, a name and a rung. Reviewable means the postmortem asks whether the rung was right and says so (§12.6).

There is a second, subtler property. A ladder that only goes up is not a ladder — it is a ratchet. Every rung above the true severity costs responders, executives and (in a bank) a regulator's attention; if there is no cheap way down, the rational responder picks a lower rung than they mean and the ladder collapses towards "everything is a SEV-2". §5.4 is about paying for the way down.

### 2.3 The Honest Disagreement: Is Customer-Visible Degradation Always an Incident?

It would be tidy to say yes and move on. The disagreement is real, it is not resolved in the literature I verified, and a guide that pretended otherwise would be selling a house style as a fact. Here is the case on both sides, printed at equal strength.

**The case for yes — customer impact is the only definition that matters.**

- The SRE canon's own declaration test includes it: "Is the outage visible to customers?" is one of the three criteria the *SRE Book* offers (with "Do you need to involve a second team?" and "Is the issue unsolved even after an hour's concentrated analysis?") ✅ (ch. 14, 18 Dec 2026). Visibility to a customer is, on this view, the operational definition of "matters".
- If customer-visible degradation does not count, the organisation is training its responders to discount the only signal that ultimately matters — and the discounting is invisible until the day a degradation that "did not count" turns into an outage nobody declared.
- Three of the five words in §2.1 collapse into this view: an outage is a customer-visible degradation, and a near-miss is one that was not visible yet.

**The case for no — an incident is a response decision, not a property of the world.**

- The same source is careful about cost: "Paging a human is a quite expensive use of an employee's time" ✅ (sre.google, *SRE Book* ch. 6, 18 Dec 2026), and pages that fire too often train people to skim or ignore them, "sometimes even ignoring a 'real' page that's masked by the noise" ✅ (same chapter). A design that declares on every customer-visible blip imports that noise into the *response* layer, where the cost is paid in executive attention, the on-call budget and the credibility of the next declaration.
- Much customer-visible degradation is **inside the SLO** — the budget exists precisely so that not every blip is a response event. The sibling *zero-downtime* guide's error-budget machinery is the arbiter here, and an organisation that declares an incident for every event that consumes budget is spending budget twice: once on the event, once on the response.
- Degradation is often **segment-specific**: one customer, one channel, one timezone. Counting it as an incident makes the ladder a customer-complaint log with a severity column.

**Where the disagreement actually lives — and the honest middle.** The two sides are answering different questions. "Is a customer-visible degradation always an incident?" is asking *whether the incident is the thing in the world* (side no) or *whether the incident is the thing the organisation does* (side yes). The literature I read does not settle it; Google's own criteria are three, and they are **"if any of the following is true"**, which means a customer-visible degradation that involves no second team and resolves within the hour *is* an incident on that reading ✅ — and the same chapter also says "It is better to declare an incident early and then find a simple fix and close out the incident" ✅. So the source leans yes on declaration and leans hard on cheapness. It does not tell you what your bank's ladder should say.

My position, offered as a position: **declare on customer visibility; grade on duration and scope; review the grade.** Declaration should be the cheap act (a state change, one person, reversible upward); the ladder rung should carry the cost and be argued about afterwards. That preserves the signal (nobody learns to ignore a customer) and controls the load (a 90-second blip is a SEV-3 and closes in ten minutes with an update to the status page). But this is a judgement, not a finding, and §13.2–§13.3 are the arguments against it.

### 2.4 A Test You Can Apply at 3 a.m.

The test below collapses §2.3 into four questions. The first three are the *SRE Book*'s criteria, quoted ✅. The fourth is a **house-policy proposal** for a regulated bank, not a verified practice.

| Question | If yes | If no |
| --- | --- | --- |
| Do you need to involve a second team in fixing the problem? | Declare. The second team cannot be assembled informally at 3 a.m. without a rung. | Stay in triage; keep it in the queue. |
| Is the outage visible to customers? | Declare (this is the §2.3 judgement, made in advance so it does not have to be made at 3 a.m.). | Keep looking; check the SLO. |
| Is the issue unsolved even after an hour's concentrated analysis? | Declare. An hour of one team's attention is already a response cost that a structure would amortise. | Perhaps it resolves; a near-miss record is enough. |
| **House-policy proposal:** has the affected customer segment, transaction volume or downtime crossed any regulatory classification threshold? | **Classify and start the clock** (§5.1, §14.3) — a separate act from declaring. | Record the calculation, so the decision is reviewable later. |

The fourth question is the one a bank adds and a non-bank does not have. It is deliberately separate from the first three: the internal ladder and the regulatory ladder answer to different definitions, and conflating them is the single most expensive mistake in §14.

## 3. The Lifecycle as a Set of Decisions

### 3.1 The Decision-Rights Table

This is the heart of the guide. For each stage: **who is authorised to act**, **what evidence they need**, and **what happens by default when nobody is around**. The third column is the one organisations never write down, and it is the one that decides how a Saturday night goes.

The table is a **house-policy proposal** in its specifics; the stages themselves and the roles named in it are the verified SRE/ICS material cited in §6 and §7.

| Stage | Who is authorised | Evidence they need | Default when nobody is around |
| --- | --- | --- | --- |
| **Detect** | The monitoring estate; any human who sees the symptom | A signal that crosses a threshold (SLO burn, error rate, queue depth, a customer call) | The on-call is paged. If the on-call does not acknowledge, the escalation policy pages the secondary — **on a timer, not on a conversation.** |
| **Triage** | The on-call | The signal plus the service's ownership record: what is affected, since when, how many | The on-call triages alone and is expected to spend **no more than a fixed ten minutes** before declaring at a low rung rather than continuing to investigate. |
| **Declare** | Any on-call engineer, **alone**; any incident commander on duty; any manager who can see customer impact | Nothing beyond the four questions of §2.4. No approver required. | **The event is declared** at the lowest rung that fits and upgraded on evidence. Silence is never the default — the ladder's cheapest rung is the default. |
| **Assemble** | The incident commander (the declarer, until handover) | The list of roles and the other services that depend on the affected one | The declarer calls the roles by name; if a role does not answer within its timer, **the IC performs or reassigns it** rather than waiting ("the commander holds all positions not delegated", ✅ ch. 14). |
| **Command** | The incident commander | A state document: what we know, what we are trying, what we are not doing | The declarer becomes IC by default. A handover is a **briefing**, not a message: incoming IC states what it is taking over. |
| **Communicate** | The communications lead; the IC if the CL seat is empty | An agreed channel, a template, and a next-update time | The IC posts the first update **within the declared interval** using the standing template. An update with no new information is still posted (§7.3). |
| **Mitigate** | The operations lead, acting within a **pre-authorised list** (§3.7) | A reversible action, and a record of what was changed and when | The on-call takes the **cheapest reversible action** on the list without asking. Anything outside the list requires the IC's explicit yes. |
| **Resolve** | The incident commander, on the operations lead's confirmation | Confirmation that the symptom is gone *and* that it has not moved (error rate, queue drained, a customer can complete the task) | The IC declares resolved, names the postmortem owner, and **starts nothing else** — resolution is a stop, not a launch. |
| **Review** | The postmortem owner (named at resolution, not later) | The scribe's timeline, the change record, the metric snapshots, the regulator-facing calculation if any | The draft is due within the review window or the action is escalated to the owning manager. The rule is: **a postmortem with no owner is an incident with no close.** |

### 3.2 Detect and Triage: The Default Is the On-Call

The first two stages are where automation and human judgement meet, and the design question is not "how do we detect faster" but **"what is the on-call allowed to do without asking"**. If triage requires consultation, the first fifteen minutes are spent in a group chat establishing whether this is worth a group chat. Google's *Workbook* is explicit that on-calls should be told they can "delegate and escalate during an incident" and that the response should be mitigation-first ✅ (ch. 9, 18 Dec 2026) — which is a statement about permission, not about skill.

### 3.3 Declare: The Only Irreversible-Feeling Act

Declaration feels irreversible and is not: the *SRE Workbook* devotes a whole section to the proposition that you should "declare incidents early and often", and treats declaring as the act that *creates* the tooling (the channel, the roles, the record) ✅ (ch. 9). The reason it feels irreversible is that it is the point at which other people's attention is spent. That cost is real; the answer is not a higher threshold but a cheaper low rung and a written way down (§5.4).

### 3.4 Assemble and Command

Assembly is a **roll-call against a pre-written list**, not an act of discovery. The *SRE Workbook*'s preparation checklist includes deciding the channel beforehand, preparing a contact list beforehand, and preparing two or three message templates beforehand — "No one wants to write these announcements under extreme stress with no guidelines" ✅ (ch. 9). Every one of those is a decision moved out of the first fifteen minutes.

Command is a *seat*, and §6.2 argues that filling it with the best debugger is the most common way to lose the incident. The *SRE Book*'s formulation — the commander holds all positions they have not delegated, so delegation is the commander's primary instrument ✅ — means the commander's job is to *give things away*, deliberately, by name.

### 3.5 Communicate and Mitigate

These two run in parallel, and the failure mode is making them sequential: the responders wait for a diagnosis before communicating, and the organisation waits for a communication before acting. §7 and §8 are separate treatments because they have separate decision rights — the comms lead owns the sentence, the operations lead owns the change to production, and the IC owns the conflict between them.

### 3.6 Resolve and Review

Resolution has a specific trap: **the symptom moved**. An error rate that falls because the traffic was shed, a queue that drains because the consumers were stopped, a dashboard that goes green because the metric stopped being emitted. The commander's confirmation is that the customer can complete the task, not that the graph is quiet. And the review owner is named *at* resolution — the *SRE Workbook*'s PagerDuty case study shows the discipline: the IC assigned the postmortem before closing the bridge ✅ (ch. 9, 18 Dec 2026).

### 3.7 The Pre-Granted List

The single most useful artefact an organisation can produce for this guide's thesis. **House-policy proposal:** a one-page list of actions any on-call may take without asking, at any hour, with the explicit note that the organisation will not second-guess them for taking one. The list is short, and each entry is chosen because it is *reversible* and *faster than asking*:

- roll back the most recent deployment of a service you own;
- turn off a feature flag you own (and only off);
- fail over to a standby that the DR plan already permits failover to (the mechanics belong to [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) §8);
- shed or throttle traffic to protect the core path;
- put a service into a documented degraded mode.

Everything else needs the IC. That boundary is what makes the list worth having: **authority that is granted to everyone is not authority, and authority that is granted to nobody is not a design.** The list is the design.
## 4. Detection and the First Minute

### 4.1 Symptoms, Not Causes

Google's public *Incident Management Guide* states the rule cleanly: "**Alert based on symptoms, not causes:** Alerts should be based on end-to-end measures of customer/client experience, not based on a system's internal behavior" ✅ (sre.google/resources, extracted 18 Dec 2026). The *SRE Book* says the same thing with the nuance that matters: monitoring "focuses primarily on symptoms for paging, reserving cause-oriented heuristics to serve as aids to debugging problems" ✅ (ch. 6, 18 Dec 2026).

The nuance is not decoration. The guide itself allows **preventive** alerts on internal metrics where a quota is about to expire, because a resource exhaustion can move a service "from 0% failure to 100% failure" ✅ — and then returns to the rule: "the general rule is to avoid alerting on a system's internal behavior as these alerts don't accurately map to user impact, and are fragile due to being closely bound to a service's implementation at the time the alert is defined" ✅.

Three practical consequences:

1. **A cause-based alert tells you what to think; a symptom-based alert tells you to look.** Cause alerts are seductive because they are specific and they page less. They are also wrong more often, and they go stale when the implementation changes.
2. **"Something seems a bit weird" is not an alert.** The *SRE Book* is categorical: "you should never trigger an alert simply because 'something seems a bit weird'" ✅ (ch. 6).
3. **An alert nobody can act on is noise with a timestamp.** The guide: "Alerts that cannot be acted upon by an on-caller generate noise" ✅. The *SRE Book* goes further in the other direction: "Pages with rote, algorithmic responses should be a red flag" ✅ — if the response is always the same, it should be automated, and the unwillingness to automate it "implies that the team lacks confidence that they can clean up their technical debt" ✅.

### 4.2 SLO-Based Alerting in One Screen

The sibling [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) §3–§4 owns what AI changes about measurement and error budgets; [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §2.3 owns the SLO/SLA/error-budget machinery. This section only states what the *alerting* decision is, because that decision is the front door of the lifecycle.

The *SRE Workbook*'s ch. 5 frames alert design on four properties ✅ (extracted 18 Dec 2026):

- **Precision** — the proportion of alerts that correspond to a significant event.
- **Recall** — the proportion of significant events that produce an alert.
- **Detection time** — how long it takes to notify, in various conditions.
- **Reset time** — how long an alert keeps firing after the issue is resolved ("long reset times can lead to confusion or to issues being ignored" ✅).

The chapter's own worked demonstration of why the naive design fails is worth quoting because the arithmetic is the argument: with a 99.9% SLO and a ten-minute window, alerting when the error rate reaches the SLO threshold means "a 0.1% error rate for 10 minutes would alert, while consuming only 0.02% of the monthly error budget", and at the extreme "you could receive up to 144 alerts per day every day, not act upon any alerts, and still meet the SLO" ✅. The chapter's conclusion is that multiwindow, multi-burn-rate alerting is "in most cases" the most appropriate technique ✅.

The operating consequence for this guide: **the alert tells you the budget is being spent, not that the system is broken.** Whether that becomes an incident is §2's decision, made by a person, on a ladder — not by the alert rule.

### 4.3 Alert Volume Is a Behaviour Modifier

This is the most consequential and least designed part of detection. The *SRE Book* states the mechanism: "When pages occur too frequently, employees second-guess, skim, or even ignore incoming alerts, sometimes even ignoring a 'real' page that's masked by the noise. Outages can be prolonged because other noise interferes with a rapid diagnosis and fix" ✅ (ch. 6). "Effective alerting systems have good signal and very low noise" ✅.

Volume drives behaviour in three ways that no dashboard shows:

- **It raises the declaration threshold.** A responder who has been paged nine times this shift for nothing calibrates "probably nothing" — and that calibration applies to the tenth page, which is the real one. This is precisely the cost §2.3's "case for no" is pointing at.
- **It trains the wrong skill.** Responders get good at dismissing alerts, not at triaging them. The *SRE Book*'s interrupt chapter lists the factors teams use to manage interrupts — expected response time (an SLO), the number usually backlogged, severity, frequency, and the number of people available ✅ (ch. 29) — and then notes that all of those metrics "are suited to meeting the lowest possible response time, without factoring in more human costs" ✅.
- **It hides the incidents that have no alert.** A team drowning in pages cannot notice that a class of failure has no monitoring at all. That class is the one whose detection time is "however long the customer took to call" (§4.5).

**House-policy proposal:** review page volume per shift as an input to the ladder, not as a monitoring-team metric. The *SRE Book* describes reviewing page-frequency statistics with management in quarterly reports ✅ (ch. 6). The addition here is that the review should ask the declaration question: *how many of these pages should have been incidents, and how many incidents were never a page?*

### 4.4 MTTD and Its Measurement Traps

Mean time to detect is the most-cited and least-well-defined number in this field. Five traps, each of which changes what the number means:

1. **Where does the clock start?** At the first affected request, at the deploy that caused it, at the first alert, at the first acknowledgement, or at the first human who *believed* it? The *SRE Workbook*'s alerting chapter defines detection time as "how long it takes to send notifications in various conditions" ✅ — which is a property of the monitor, not of the incident. An organisation can improve its MTTD by making alerts faster without detecting anything earlier.
2. **A customer-discovered incident has a detection time defined by the customer's patience.** The *SRE Book*'s postmortem triggers include "a monitoring failure (which usually implies manual incident discovery)" ✅ (ch. 15) — the book treats manual discovery as a trigger for review, which is an admission that this path is common enough to plan for. But an MTTD average that includes customer-discovered incidents is really measuring call-centre queueing and customer tolerance.
3. **Clock skew corrupts the timeline exactly when you need it.** PagerDuty's own published incident (6 October 2017) began with an alert that "PagerDuty internal NTP servers were exhibiting clock drift" ✅ (sre.google, *Workbook* ch. 9). The incident-response vendor's incident was a *time* incident; the incident lasted more than ten hours and had "very minimal customer impact" ✅. If your timeline is assembled from timestamps, time is part of your evidence chain — see §10.5.
4. **Survivorship.** The incidents with no alert never enter the MTTD average. The average therefore describes the easy half of the population and *improves* when you delete monitoring.
5. **The mean hides the tail.** One incident with no alert at all, or with a four-hour detection, is not visible in a mean of forty minutes. The tail is the part that costs.

### 4.5 The Metric I Would Rather Have

**Proposal (not a verified practice):** measure the **proportion of incidents first found by monitoring rather than by a customer, a partner or the support desk**, reported per service and per quarter, alongside a **declaration latency** (detected → declared) distribution. The second is the one this guide's thesis predicts will move first when declaration rights are fixed.

Why that pair and not MTTD:

- It answers a question a board can act on: *who is finding our failures?* An organisation whose incidents are mostly customer-found has a detection problem that no amount of faster paging will fix.
- It cannot be gamed by making alerts faster. It can be gamed by *failing to record* that a customer found it — which is why the postmortem template must ask the question in writing (§12.2).
- Declaration latency is the observable that the SRE literature's own examples show to be large. In the incident PagerDuty chose to publish as its worked example, the first clock-drift alert reached the SRE on-call at **7:53 p.m.** and the major incident was declared at **9:49 p.m.** — **1 hour 56 minutes** later ✅ (ch. 9, 18 Dec 2026). A second team's automated alert had arrived at 8:20 p.m. and a third at 9:17 p.m. ✅. That is one incident, published by the company as an example — not a statistic — and it is exactly the interval this guide is about: the alert fired, the responders were working, and the *structure* did not start for two hours.

The *SRE Workbook*'s postmortem analysis tooling reports "time to detect", "time to resolve" and "blast radius" as trends across postmortems ✅ (ch. 10) — so the raw material for these measures already exists in organisations that keep a postmortem corpus. The change is which number gets the management review.

## 5. Severity and Declaration Authority

### 5.1 Two Ladders, Not One

A bank runs at least two severity systems and they are not the same system. Conflating them is the most expensive error in this guide's worked example (§14.3), so the difference is worth stating as a table. Detail of the regulatory regime itself — its scope, its governance expectations, its testing obligations — belongs to [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) and is not restated here.

| | **The internal ladder (SEV-1…SEV-n)** | **The regulatory classification (a "major" incident)** |
| --- | --- | --- |
| What it measures | Impact, urgency, who needs to be in the room | Whether a defined set of criteria is met, applied to a defined set of counts |
| Who decides | The on-call, the IC, the duty manager | A named classification owner, on a written calculation — often compliance, risk or the incident-management function, not the on-call |
| What it triggers | The response structure: roles, channel, cadence | A **reporting clock**. Under DORA, a major ICT-related incident is reported to the competent authority in three stages — an initial notification, an intermediate report, and a final report ✅ (Reg. (EU) 2022/2554 Art. 19(4), read via mirror 18 Dec 2026). |
| What it grades on | Judgement, calibrated by house definitions | Arithmetic: affected clients and transactions, downtime, duration, geography, data, economic impact ✅ (Commission Delegated Regulation (EU) 2024/1772, Art. 9, read via mirror 18 Dec 2026) |
| Its shape | Graded and revisable by the bridge | Binary with thresholds — and the *timing* is fixed by the clock rather than by the response (see §14.3) |
| The common mistake | Treating SEV-1 as if it were the classification | Treating "not yet classified" as if it were "not reportable" |

The design point, which is this guide's and not a regulatory one: **the two ladders must be linked but not merged.** One incident can be a SEV-1 and not a reportable major; it can be a reportable major and not feel like a SEV-1 (a slow-burn data-event with no customer-visible outage is the classic case). If the ladder rungs *are* the regulatory criteria, the organisation stops grading on impact; if they are unrelated, the classification is discovered late, usually by someone in compliance asking a question after the fact.

**House-policy proposal:** the declaration form has two independent fields — *rung* and *classification candidate* — and the second has a default of "record the calculation, escalate the question" rather than "no".

### 5.2 Who May Declare

**The rule I would write:** any on-call engineer may declare, alone, at any rung, at any hour, without an approver; any incident commander on duty may declare; any manager may declare; **no manager may un-declare.** The declarer becomes the incident commander by default, because that is what the canon describes ("the person who declares the incident typically steps into the IC role" ✅, *SRE Workbook* ch. 9) and because handing the seat to someone who was not in the first minute loses the first minute.

The reasoning is a decision-rights argument, not a trust argument:

- **A right that requires a second person is not available at 3 a.m.** It is available whenever the second person happens to be awake — which is the failure mode, not the exception.
- **Declaration is cheap to reverse upwards and cheap to correct afterwards** (§5.4). The asymmetry of *declaring* versus *not declaring* is stark: a mistaken declaration costs attention and a regrade conversation; a missed declaration costs the structure that would have caught the thing.
- **The alternative concentrates authority in whoever holds the pager's escalation policy** — often a rota that nobody has reviewed, and in the gap, nobody. An organisation that requires approval to declare has effectively built a ladder whose lowest rung is "wait for morning".

The literature's justification is practice-based: "It is better to declare an incident early and then find a simple fix and close out the incident than to have to spin up the incident management framework hours into a burgeoning problem" ✅ (*SRE Book* ch. 14), and "declare incidents early and often" ✅ (*Workbook* ch. 9). Neither source makes the right conditional on seniority; the *Workbook*'s role material is explicit that on-calls must be told they can escalate ✅.

### 5.3 What Makes It Major

An internal definition of "major" should be a **list of any-one-triggers**, not a weighted score, because a weighted score is a debate at 3 a.m. and the debate is the cost. The candidate triggers, ordered by how often they are contested:

1. **Customer impact at scale** — a segment, a channel, or a transaction type, not a single customer.
2. **Breadth across services or regions** — anything that needs a second team is already past the §2.4 test.
3. **Duration** — anything unsolved after an hour of concentrated analysis.
4. **Integrity or data** — any data loss, any unauthorised change to money or state.
5. **Regulatory consequence** — a classification candidate (§5.1).
6. **External exposure** — press, a partner's incident, a sector-wide event.
7. **Money movement** — for a bank specifically: payments that are not where they should be. This is the trigger that converts an availability incident into a financial one, and it is the one a generic incident guide does not have.

Two design notes. First, **the triggers should be stated in customer terms**, because the responder's first evidence is customer-shaped. Second, **the list must be short enough to be recited**; a seven-trigger list that people have to look up is a list that gets replaced at 3 a.m. by instinct.

### 5.4 Re-Grading, and the Asymmetry

Escalation is cheap and de-escalation is expensive, and the asymmetry is structural rather than a personality flaw:

- **Incentives align upwards.** Escalating brings help; de-escalating takes help away and asserts a conclusion ("this is not as bad as we said"). Under time pressure, the upward error is cheap to make and cheap to forgive; the downward error is a claim about the future that the person making it may be wrong about, in public.
- **Public commitments raise the price.** Once the status page said "major outage", once executives were woken, once an initial notification was filed, the de-escalation has to be *explained*. Under DORA, the ordinary mechanism for a changed status is the intermediate report: the entity submits one after the initial notification "as soon as the status of the original incident has changed significantly or the handling of the major ICT-related incident has changed based on new information available" ✅ (Art. 19(4)(b)). There is no un-filing of an initial notification; there is a documented correction. That is the regulatory version of the design problem in this paragraph.
- **Nobody owns the way down.** The ladder usually has a declared owner; it rarely has an owner for the downward move, and the person who would have to make it is the one with the least information (the IC, mid-incident).

So de-escalation must be **paid for in design**, not left to character. **House-policy proposal:** three conditions, all cheap, all pre-agreed:

1. **A named approver for the way down** — one role, written into the policy, with the explicit note that approving a regrade is not a criticism of the declarer.
2. **A written reason, in the channel, at the time** — one line: what evidence changed. This is also the draft text of the regulator's intermediate report and the postmortem's "was the rung right" answer.
3. **A floor on the way down:** a regrade may not go below a rung that any single defined trigger still satisfies, and no regrade closes the incident. The bridge stands down only at resolution.

The cost of never using the way down is §13.3: inflation, fatigue, and a ladder whose top rung means "we are awake". The cost of using it too easily is §13.4: a response that looks like a performance because it is being stood down for the audience. The guide does not resolve that tension; it makes the trade-off explicit and visible, which is the most a document can do.

### 5.5 Declaration Latency Is Real

The claim that declaration arrives late is not a straw man. The *SRE Book*'s own admission is that "incident management proficiency atrophies quickly when it's not in constant use" ✅ (ch. 14), and its remedy is to use the framework routinely — including role-playing past incidents and applying the framework to change procedures ✅. The *SRE Workbook* adds the practice of "intentionally treating minor problems as major ones requiring a large-scale response" so the procedures and tools are exercised at lower stakes ✅ (ch. 9).

And the published example in §4.5 is the empirical shape: **alert at 7:53 p.m., major incident declared at 9:49 p.m., on a clock-drift incident that then ran more than ten hours** ✅. The source presents it as an incident handled *by* the process — the tone is not self-critical about the 116 minutes. That is the point worth taking: an organisation with a published incident-response process, an on-call rotation, and a dedicated tool for the job still took nearly two hours to start the structure. If your organisation believes it is faster than that because it has a process document, §14.2 is the chapter to read.
## 6. Roles

### 6.1 The Five Seats

The canon names three roles (Incident Commander, Communications Lead, Operations Lead ✅ *SRE Workbook* ch. 9) and the wider incident-response literature adds two more seats that a bank's bridge should assume (Scribe, Subject-Matter Expert ✅ — both appear as documented roles in PagerDuty's public incident-response guide index, extracted 18 Dec 2026). The five seats, and what each one is *for*:

| Seat | The job, in one sentence | The failure when the seat is empty | Who may hold it |
| --- | --- | --- | --- |
| **Incident Commander** | Holds the state: what we know, what we are trying, what we are not doing, who is doing it | Everything becomes urgent and nothing is ordered; the best debugger is also the only coordinator | Any trained responder; the declarer holds it by default |
| **Operations Lead** | Applies changes to the system to mitigate or resolve | Either nobody touches production, or three people do | The service's technical owner or a competent on-call; the only seat that should be modifying the system |
| **Communications Lead** | Owns the words: internal cadence, status page, stakeholder updates | The organisation narrates the incident to itself in fragments, and the first official word is a rumour | A trained responder, or the IC wearing the hat in a small incident |
| **Scribe** | Owns the timeline: decisions, times, actions, owners, in a document that survives | The postmortem is reconstructed from memory, and the regulatory narrative from chat scrollback | Any disciplined responder; the seat most often treated as optional |
| **Subject-Matter Expert** | Owns a slice of the diagnosis: the payment scheme, the queue, the database | Everyone guesses, or the IC becomes the SME and stops commanding | Anyone with relevant knowledge; **not** a command seat and **not** a spokesperson |

Two notes on the seats. First, the *SRE Book*'s summary of what the roles exist to prevent is worth quoting because it is a list of specific behaviours rather than abstractions: the unmanaged incident happens because of "sharp focus on the technical problem", "poor communication", and "freelancing" — where a colleague "didn't coordinate with his coworkers… His changes made a bad situation far worse" ✅ (ch. 14). Each seat is a countermeasure to one of those three. Second, the seats are **hats, not heads** — a small incident runs with the IC wearing comms; the rule is that the hat is explicitly put on ("I am Comms") or it is unowned.

### 6.2 Command Is Not Doing

The best sentence in the canon on this is the default rule: "*de facto*, the commander holds all positions that they have not delegated", and their job includes removing "roadblocks that prevent Ops from working most effectively" ✅ (*SRE Book* ch. 14). Delegation is the commander's instrument. A commander who is debugging has stopped delegating and started freelancing in the one seat they cannot vacate.

The corollary is a hard boundary on who touches production: "The operations team should be the only group modifying the system during an incident" ✅ (ch. 14). This sounds bureaucratic until you have watched a well-meaning expert roll back a change that was not the cause, during an incident where the cause was a certificate (§6.1's "freelancing"). It is also a **regulatory asset**: a single modification log, in one place, with timestamps, is the evidence a supervisor's question is answered from.

Command is not seniority either. Google's public guide says it directly: "Incident roles do not follow reporting chains and instead are based on knowledge and incident context" ✅ (sre.google/resources, 18 Dec 2026). A graduate on-call can command a bridge that includes a managing director as an SME, and the command seat is legitimate because the organisation said so in advance — not because of the org chart.

### 6.3 Roles Do Not Follow the Org Chart

Three practical consequences, each of which shows up as a failure in a bank:

1. **The escalation path and the command path are different paths.** Escalation is *who must know*; command is *who decides*. Merging them produces a bridge where the most senior person present accidentally commands by being present. The fix is a sentence in the first bridge message: "IC is X; Y (MD, Payments) is joining as SME for the scheme."
2. **The commander may need to be junior to the experts.** That is a training and culture problem, not a structural one — and it is why the *SRE Book* says to swap roles between incidents ("Were you incident commander last time? Take on a different role this time" ✅, ch. 14).
3. **A role accepted is a role that can be handed over.** The *SRE Workbook* treats a handover as normal (the IC may "hand off their role to someone else") ✅. NIMS makes the same point about command: the transfer process "should always include a briefing for the incoming IC/UC on all essential information for continuing safe and effective operations" ✅ (FEMA, *NIMS* characteristics, extracted 18 Dec 2026). A handover without a briefing is a second incident.

### 6.4 What a DRI Is and Is Not

The management concept — accountability for a service, delegations, how the role is appointed and reviewed — is owned by [../management/directly_responsible_individual_guide.md](../management/directly_responsible_individual_guide.md). On a bridge, three things are true and they are easy to get wrong:

- **A DRI is not a seat.** The DRI is accountable for the service's outcome in normal operation; the incident commander is accountable for the *response* for the duration of the incident. They are frequently different people and neither role derogates from the other.
- **A DRI who is on the bridge is an SME or the Ops Lead unless they hold the command seat.** If the DRI takes the keyboard, the seat is vacant — the usual failure is that a DRI joins, starts debugging, and the IC (a more junior engineer) is left unable to direct them. The pre-agreed sentence is: "DRI joining as SME; IC remains X."
- **A DRI cannot be "the incident's owner" without being given the ladder.** Accountability without the right to declare is the exact mismatch this guide is about. If the DRI is expected to answer for the incident, the declaration right is one of the things they must either hold or be able to delegate in advance.

### 6.5 Span of Control in a 20-Person Bridge

Twenty people in a channel is not a response team; it is an audience with a search bar. The incident-command tradition has a number for this: "The optimal span of control for incident management is one supervisor to five subordinates; however, the 1:5 ratio is only a guideline and effective incident management often calls for different ratios" ✅ (FEMA, *NIMS* characteristics, 18 Dec 2026), and where the span becomes unmanageable, "they can assign subordinate supervisors or redistribute subordinates… to regain a manageable span of control" ✅.

Applied to a 20-person bank bridge:

- **The IC talks to at most five people** — Ops Lead, Comms Lead, Scribe, and (for a payments incident) one or two specialist leads. Not twenty.
- **Each of those talks to at most five.** The Ops Lead with four engineers; the Comms Lead with the support-desk liaison and the status-page owner; the Scribe with the timeline tool.
- **The rest are not "just looking".** The *SRE Book*'s unmanaged incident has colleagues who "start poking around from their own terminals. 'Just looking,' they tell you" ✅ (ch. 14). A visitor on the bridge is an SME who has been given an assignment, or they are a reader — and readers belong on a read-only broadcast, not in the decision channel.

**House-policy proposal:** the bridge has two channels — a **decision channel** (IC, Ops, Comms, Scribe, named SMEs; posting is by role) and a **broadcast channel** (everyone else; read-only). The IC's job is to route information from the second into the first via the Comms Lead, not to answer questions from it.

### 6.6 Relief

The most quietly important line in PagerDuty's published incident account: "During this time, we rotated on-call engineers and the IC every four hours. Doing so encouraged engineers to get rest and brought new ideas into the response team" ✅ (*SRE Workbook* ch. 9, 18 Dec 2026). A ten-hour incident with the same IC produces a tired IC, and a tired IC makes the de-escalation and comms errors of §5.4 and §7.3. The *SRE Book*'s advice is similarly blunt about the human element: if you feel panicky or overwhelmed, "solicit more support" ✅ (ch. 14).

**House-policy proposal:** any incident expected to exceed four hours has a named relief for the IC and the scribe, and the relief is announced *before* it is needed. The clock is in the handover briefing.

## 7. Communication

### 7.1 Who Speaks for the Bank

One seat owns the sentence: the Communications Lead. Everyone else may be an SME; nobody else is a spokesperson. This is a rule about *authority*, not about media training, and it has a specific banking reason: an off-the-cuff remark about when payments will be restored is a statement about money, and statements about money are promises. A single voice means a single version of what has been promised, and one place where a correction can be made.

The IC owns the *decision*; the Comms Lead owns the *words*. When they disagree about what may be said, the IC decides what is known and the Comms Lead decides how to say it — and a sentence that says nothing new but says it on time beats a sentence that says something new and says it late (§7.3).

### 7.2 The Status Page Is Not the Communications Plan

Atlassian's Statuspage product page describes the category accurately: it is "the communication piece of your incident management process", keeping users in the loop "from 'investigating' through 'resolved'", with audience-specific pages for different sets of subscribers ✅ (atlassian.com, extracted 18 Dec 2026 — a vendor claim about its own product, so treat the capability claims as marketing and the category description as sound). What it does not do:

- **It does not replace the internal cadence.** A green-ish status page and a bridge that has gone quiet is how a bank ends up with executives learning the severity from a customer's tweet.
- **It does not replace the regulator.** The notification clock (§7.5) is a separate obligation with a separate owner and a separate record.
- **It is public and effectively permanent.** A sentence posted at 19:10 cannot be withdrawn; it can only be superseded. That is a reason to have a template and a named poster in advance, not a reason to wait for certainty.

The pre-arranged channel point from the canon applies exactly here: decide and agree the channel beforehand, "no Incident Commander wants to make this decision during an incident" ✅, and prepare two or three ready-to-use templates "making sure the on-call knows how to send them" ✅ (*SRE Workbook* ch. 9).

### 7.3 Cadence Discipline: An Update With No New Information Is Still an Update

The rule sounds like a slogan until you read why it is true. From the *SRE Workbook*: "Unless you acknowledge that an incident is happening and actively being addressed, people will automatically assume nothing is being done to resolve the issue. Similarly, if you forget to call off the response once the issue has been mitigated or resolved, people will assume the incident is ongoing. You can preempt this dynamic by keeping your audience informed throughout the incident with regular status updates" ✅ (ch. 9).

Read that carefully, because it makes an empirical claim about *interpretation*: silence is not neutral. Silence is read as either inaction or, worse, as the incident being over. Therefore:

- **The cadence is a promise, not a courtesy.** If the promise for a SEV-1 is an update every 30 minutes, the update is due at 30 minutes whether or not there is news. The cost of a "no change" update is one sentence; the cost of silence is a stakeholder who assumes the worst, or the best.
- **A no-change update must still be specific, or it trains people to stop reading.** The shape: *timestamp · current customer impact (one sentence) · what changed since the last update (or "no change") · what we are checking now · next update time.* "Still investigating" with no timestamp and no next time is not an update; it is a placeholder.
- **Update the cadence with the rung.** Comms cadence belongs to the severity ladder (§5), not to the mood of the bridge. A regrade is a cadence change and must be announced as one.
- **Call the response off explicitly.** The same quoted passage makes the mirror obligation: if you do not stand the response down, people assume it is ongoing. Resolution is an update like any other — and, per §5.4, standing down the bridge is not the same as de-escalating the rung.

### 7.4 The Stakeholder Map

The *SRE Workbook* recommends a prepared contact list ✅. A list of names is not enough; the cadence and the content differ by audience. The map below is a **house-policy proposal** in its specifics; the principle (different audiences need different things) is the part I would defend.

| Audience | Channel | Cadence | Owner | What they need, and nothing more |
| --- | --- | --- | --- | --- |
| Responders | Decision channel | Continuous | IC | What to do next; what has been ruled out |
| Executives / duty executive | Written update + call at declaration of SEV-1 | On rung change + every cadence interval | Comms Lead | Impact in customer terms, current mitigation, whether a regulatory clock is running, next update time |
| Customer support / call centre | Broadcast channel + script | On each cadence tick | Comms Lead | What to tell a caller, and what not to promise |
| Affected customers | Status page / notice | Per template | Comms Lead | Current impact, what is being done, when the next update is |
| Regulator | The report template | Per the clock (§7.5) | The classification owner | The reported facts, with estimates marked as estimates |
| Partners / payment schemes | Direct contact | On rung change | Ops Lead + Comms Lead | What is failing at the boundary, and what you need from them |
| Press | Only via the corporate press office | As decided | The bank's press office | Nothing improvised |

The column that does the work is the last one — *and nothing more*. A stakeholder update that includes speculation, an ETA, or a cause guess is a liability in every one of these rows, and it is the update a tired scribe writes by accident if the template has a blank for "root cause" and no instruction to leave it empty.

### 7.5 The Client-Notification Tail

One regulatory obligation deserves naming in a section about cadence, because it makes "we don't know yet" an insufficient answer in writing. Under DORA, where a major ICT-related incident "has an impact on the financial interests of clients", financial entities must "without undue delay as soon as they become aware of it, inform their clients about the major ICT-related incident and about the measures that have been taken to mitigate the adverse effects of such incident" ✅ (Reg. (EU) 2022/2554 Art. 19(3), read via mirror 18 Dec 2026). The scope, the entity types and how supervisors interpret it belong to [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md); this guide only states what it implies for the cadence design:

- **The trigger is awareness, not certainty.** "We knew at 18:40 and told clients at 09:00 the next day" is a sentence that has to be explained, whatever the merits of waiting for facts.
- **The clock and the cadence are different clocks.** Client notification runs on "without undue delay"; the report to the authority runs on fixed time limits (§14.3). A single "comms owner" who assumes the two are the same will miss one of them.
- **The template has to exist before the incident.** A client notice that has to be drafted by a bridge at 23:00 will either be late or will contain a promise. Both cost more than a template.

**House-policy proposal:** the client-notice template ships with the incident policy, with two fields the IC must fill (`impact on the segment`, `measures taken so far`) and one field that is pre-approved language (`what we are still establishing`). That way the only thing the bridge has to write is what it actually knows.
## 8. Mitigation over Diagnosis

### 8.1 The Order of Operations

The *SRE Book*'s first best practice for incident management is three clauses long, and the third is the one organisations drop: "**Prioritize.** Stop the bleeding, restore service, and preserve the evidence for root-causing" ✅ (ch. 14, extracted 18 Dec 2026). Google's public guide repeats the second clause as an instruction to management: "Encourage a mitigation-first response" ✅ (sre.google/resources, 18 Dec 2026).

Read as a decision rule, the sentence is precise about three things and silent about a fourth:

- **Stop the bleeding** — the first action is the one that reduces customer harm, not the one that explains it.
- **Restore service** — the objective is the *restoration*, not the diagnosis. Diagnosis is what you do when restoration is impossible or unsafe.
- **Preserve the evidence** — the mitigation must not make the postmortem, the root-cause analysis and (in a bank) the report impossible. This clause is why "restore first" is not "restart everything".
- **Silent on:** what to do when those three conflict. §8.4 is that case.

### 8.2 The Five Pre-Authorised Moves

The mechanics of each move belong elsewhere — rollback, flags and canary are [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) §3; failover and the DR mechanics are [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) §8; fault-injection rehearsal of any of them is [chaos_engineering_guide.md](chaos_engineering_guide.md). What this guide owns is the **decision rule** for each: *what the on-call may do alone, with what evidence captured first.*

| Move | What it buys | What it costs | May the on-call do it alone? (house-policy proposal) | Capture before you do it |
| --- | --- | --- | --- | --- |
| **Roll back the last deployment** | Removes the most recently introduced change from the causal path | Loses the chance to observe the failure *in situ*; can lose the state that caused it | **Yes**, if the change is yours and the rollback is to a known-good artefact | The failing version's logs/metrics snapshot; the deployment ID and time |
| **Turn a feature flag off** | Narrowest possible mitigation: one behaviour, one cohort | Loses the flag-on data; if the flag also gates the workaround, off is not "safe" | **Yes** — off only, for flags you own | The flag's state and the cohort it was on |
| **Fail over to standby** | Restores service when the primary is the problem | Moves load to a smaller system; may re-introduce the failure; is slow to reverse | **Only to a standby the DR plan already permits**; otherwise IC | Primary's state, the failover decision time, the standby's capacity headroom |
| **Graceful degradation** | Keeps the core path working by disabling non-core function | Some customers lose a feature that some of them need; support load rises | **Yes**, if the degraded mode is documented and tested | Which functions are off, and the message the customer sees |
| **Traffic shedding** | Protects the core from overload (the *SRE Book* ch. 21 material, cross-ref) | Deliberately failing some requests; for a payments service, shed requests can become dropped or duplicated transactions | **Yes for a defined threshold**; IC for anything above | The shed percentage, the segment shed, the queue state |

The row that a bank has to write differently from a SaaS company is the last one. Shedding a search request is a failed search; shedding a payment instruction can be a payment that never happens, or a payment that happens twice once the retry arrives. Money movement is not idempotent by default, and the decision rule for shedding on a payments path must be written by people who know that — which is a design decision made in advance, not a judgement call in the moment.

### 8.3 A Practice, Not a Slogan

"Restore first, root-cause later" is a slogan when it is a poster, and a practice when four things exist:

1. **A pre-authorised list** (§3.7, §8.2) — because a responder who has to ask is a responder who diagnoses while waiting.
2. **A rehearsal** — the move has been performed at least once, on purpose, by the person expected to perform it. Google's guide treats drills as the mechanism that keeps incident-response knowledge current and names "Wheel of Misfortune" as one such exercise ✅ (sre.google/resources, 18 Dec 2026). The sibling chaos guide owns game days; this point is only that an unrehearsed pre-authorisation is a permission without a muscle.
3. **A stop condition** — "we try the known mitigations, and if the symptom has not moved in N minutes we stop and think". The *SRE Book*'s best practice is "**Consider alternatives.** Periodically consider your options and re-evaluate whether it still makes sense to continue what you're doing or whether you should be taking another tack" ✅ (ch. 14). Mitigation-first does not mean mitigation-forever-with-the-same-mitigation.
4. **A methodical fallback when the runbook runs out.** PagerDuty's published incident is the illustration: "When the procedures in our runbooks didn't resolve the issue, the response team started trying new recovery options in a methodical manner" ✅ (*SRE Workbook* ch. 9) — eight hours of it, then a configuration change to the NTP servers at 5:33 a.m. ✅. *Methodical* is the operative word: one change at a time, each recorded by the scribe, each reversible.

### 8.4 Where It Is Wrong

The guide would be selling something if it stopped at §8.1. There are at least four classes of incident in which "restore first" is the wrong frame, and a responder needs to recognise them before the first fifteen minutes are spent on the wrong objective.

**1. When the mitigation destroys the evidence the harm will be judged by.** A rollback that overwrites the corrupted state, a restart that discards the queue, a failover that drops the in-flight transactions: these restore the *service* and make the *harm* unauditable. In a bank this is not a philosophical problem — the final report under DORA is due "when the root cause analysis has been completed, regardless of whether mitigation measures have already been implemented, and when the actual impact figures are available to replace estimates" ✅ (Reg. (EU) 2022/2554 Art. 19(4)(c), read via mirror 18 Dec 2026). "We restored the service and lost the records" is a filing that cannot be made accurately. The decision rule: **mitigate unless the mitigation would destroy the evidence needed to make the harm right.**

**2. When the mitigation is itself the fault.** A restart that re-triggers a poison-message loop; a failover to a standby with the same defect; a retry storm that turns a partial failure into a total one. The *SRE Book*'s emergency-response chapter documents the general shape — a test that was reviewed and thought well scoped, whose assumptions and actual results were "worlds apart" ✅ (ch. 13, 18 Dec 2026) — and one of its lessons was that "we failed to follow the incident response process" ✅. The failure to fear here is not "we mitigated instead of diagnosing"; it is "we mitigated repeatedly without noticing that each mitigation was a new instance of the cause".

**3. When restoration hides an ongoing harm.** Wrong balances displayed and then corrected by a fix; a mis-valuation in a risk calculation that a restart recomputes from good data; a duplicate payment that a reconciliation batch will silently net off. The customer impact is not the outage; it is the money, and "service restored" is a statement about the symptom. For this class the objective is **containment plus reconstruction of the harm**, which is a different runbook and a different owner (operations risk, not the bridge).

**4. When the incident is a security or integrity event.** The response frame changes — containment and forensics before restoration, and the regulatory and legal process may dictate the order. The sibling resilience guide owns the regime; the honest observation from this pass is that the incident-response standard NIST maintains has been restructured around a risk-management framework rather than a fixed lifecycle: **SP 800-61 Rev. 3** (April 2025) is a "CSF 2.0 Community Profile", superseding the 2012 Rev. 2 ✅ (csrc.nist.gov publication record, 18 Dec 2026). That is a signal that the security-incident literature has moved from "the phases" to "the recommendations, applied in context" — and this guide's §8.4 is a small, concrete instance of the same move.

**No correct option is declared.** In classes 1 and 3 the regulator's final report and the customer's remedy both argue for preserving state before restoring service; in class 2 the *SRE Book* argues for mitigating fast; and both are right in their own class. The design work is to make the *recognition* cheap — a line on the incident form ("is this class 1, 3 or 4? then the objective is containment, not restoration") and a person authorised to say so.

## 9. The Runbook and the Playbook

### 9.1 The Difference

The canon sometimes uses the two words interchangeably; this guide keeps them apart because the difference is a decision-rights difference.

| | **Runbook** | **Playbook** |
| --- | --- | --- |
| Answers | *"I know this symptom. What do I do, in what order?"* | *"I do not know what this is. How do I decide what to do?"* |
| Written for | A specific alert, symptom or failure mode | A class of incident, or a role |
| Content | Ordered steps, expected observations, stop conditions | Objectives, role assignments, decision rules, where to look first |
| Owner | The service team that owns the symptom | The incident-management function / the role holder |
| Fails when | The system changed and nobody updated it | The team treats it as a script and skips the judgement |
| Its authority | Pre-authorised *within* the §3.7 list | Grants nothing; it is a way of thinking |

The Google guide's phrasing covers both: "Having up to date playbooks with instructions on how to debug and mitigate issues can speed up incident response significantly. Note that oncallers need to be aware of the playbooks, and other training material, for it to be effective" ✅ (sre.google/resources, 18 Dec 2026). *Up to date* and *aware of* are the two failure modes in three words: rot and unread discovery.

### 9.2 What Belongs in a Runbook

A runbook that a tired person cannot use at 03:00 is a design document with a misleading title. Six things belong:

1. **The trigger.** Which alert, which symptom, which exact signal. If it is not the alert's own name, the person has already lost time matching.
2. **Preconditions and safety.** What must be true before step one (on-call in the right role? a change window? a second pair of eyes for a money-moving action?).
3. **The steps.** Three to seven. Each step states what you should *see* when it worked, not just what to type.
4. **The stop condition.** Where the runbook ends and the playbook begins: "if the queue has not drained in 15 minutes, stop and declare" — a runbook that never says when to stop inviting you to keep going.
5. **What not to do.** The two or three tempting actions that make it worse. This is the highest-value paragraph in most runbooks and the one most often missing.
6. **Provenance.** Last run (date, by whom, against which environment/version), owner, and the incident that created it.

What does not belong: the architecture diagram, the history of the service, the three alternative designs considered, the vendor's contact escalation tree in full. Those are linked, not included.

### 9.3 How They Rot

Runbooks rot silently and specifically. Four mechanisms, in order of how often I see them in a bank:

- **The system moved.** A host was decommissioned, a queue was renamed, a step now requires a role that no longer exists. The runbook did not change because nothing *told* it to.
- **The symptom moved.** A runbook written for the old failure signature still matches the alert name; the first step now produces a second failure mode.
- **The author left.** Provenance is empty, so the next owner will not know why step 4 exists and will delete it.
- **Nothing ever reads them.** The rot is invisible until a bad night, and then the runbook is *worse* than nothing because it spends the first fifteen minutes teaching a false model.

The cheap detectors are all provenance fields: **last-run date**, last-edited date, and last-use-in-an-incident. A runbook whose last-run date is older than the last architecture change is a guess. The *SRE Book*'s related point about tooling applies to documentation too: if a page always produces the same rote response, "the unwillingness on the part of your team to automate such pages implies that the team lacks confidence that they can clean up their technical debt" ✅ (ch. 6, 18 Dec 2026) — a runbook nobody has bothered to run is the same signal about the system.

### 9.4 The Quarterly-Run Rule

**"A runbook nobody has run this quarter is fiction."** The rule is a **house-policy proposal** — the *quarter* is a house cadence, not a verified standard anywhere in the sources I read — but the practice behind it is in the canon:

- The *SRE Book*: "Incident management proficiency atrophies quickly when it's not in constant use" ✅ (ch. 14).
- The *SRE Workbook*: drills are the final step of the incident management process, and "you can also practice incident response by intentionally treating minor problems as major ones requiring a large-scale response. This lets your team practice with the procedures and tools in a real-world situation with lower stakes" ✅ (ch. 9).
- Google's guide: regular practice through exercises such as "Wheel of Misfortune" keeps the knowledge current ✅.

The rule's mechanics matter more than the number:

- **The verification is a run, not a read.** Reading a runbook proves the prose is grammatical. Running it proves the steps still work — against today's system, in today's permissions.
- **The runner is not the author.** A runbook can only be verified by someone who would have to use it. If only the author can run it, it is a diary, not a runbook.
- **The run has a cost, and it is paid in advance.** This is the same trade as §2.3: a quarter's worth of runs costs hours and buys the first fifteen minutes of the next real incident. Organisations that will not pay it are choosing to pay it later, at the worst time. That is a claim I cannot quantify (§16) and I am not going to invent a number for it.
- **A failed run is the output.** A run that breaks at step 3 has earned its keep; the runbook is rewritten in the same week, by the runner, with the date recorded.

### 9.5 When the Runbook Does Not Hold

The honest evidence is that runbooks fail on novel failures — that is what "novel" means — and the response is not a longer runbook. From PagerDuty's published account: the team "completed the mitigation steps in relevant runbooks" at 7:53 p.m. ✅, and then "when the procedures in our runbooks didn't resolve the issue, the response team started trying new recovery options in a methodical manner" ✅ (*SRE Workbook* ch. 9).

Two conclusions. First, **the runbook's exit must be a door, not a wall**: step one of every runbook should say what to do when the runbook does not apply. Second, **the playbook is what you fall into**, and it is the reason the command seats (§6) are the durable part of the practice: the roles, the channel and the cadence work the same way on a failure nobody wrote down, which is the only kind that gets a postmortem with a *new* contributing factor.

### 9.6 What This Guide Does Not Rewrite

The ITSM-side material — problem records, known errors, change enablement, the tiered support model into which a runbook is slotted — is [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §3 (its §3.1 incident-management subsection, §3.2 problem management, §3.3 change enablement). The automation of the rote parts of a runbook is the *toil* portion of [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) §5 and the operations chapter of [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md). The rehearsal that keeps any of it true is [chaos_engineering_guide.md](chaos_engineering_guide.md), and §9.4's run is a sibling of a game day, not a substitute for one.
## 10. The Tooling Layer

### 10.1 Four Tools, One Decision Made in Advance

The tooling layer has four parts: **paging** (getting a human), **incident channels** (getting the humans into one place with a record), **dashboards** (getting the facts), and **timing** (knowing when things happened). None of them decides anything. All of them encode a decision the organisation already made — often years ago, often by someone who has left.

The channel answer is the one to settle first, and the canon is unusually direct about it: "Decide and agree on a communication channel (Slack, a phone bridge, IRC, HipChat, etc.) beforehand—no Incident Commander wants to make this decision during an incident. Practice using it so there are no surprises" ✅ (*SRE Workbook* ch. 9, extracted 18 Dec 2026). Anything a vendor sells you *after* that decision is an implementation of it.

### 10.2 Paging

A pager routes a signal to a person and, on a timer, to the next person. Both halves are policy:

- **The route** is a delegation: the schedule says *this person holds the right to act for this service tonight*. A schedule with one name and no secondary is a design in which the ladder has a single point of failure.
- **The timer** is the "default when nobody is around" column of §3.1, implemented. Without a timer, an escalation policy is a mailbox.

PagerDuty publishes an incident-response guide as a cut-down version of its internal documentation, and its index documents the seats this guide uses — Incident Commander, Scribe, Subject-Matter Expert, plus Customer Liaison and Internal Liaison ✅ (response.pagerduty.com, 18 Dec 2026). That is a verified fact about what a mature vendor publishes; it is not evidence that your organisation has delegated anything. **The pager cannot grant authority.** It can only notify someone the organisation has already authorised, or reveal that nobody was.

### 10.3 Incident Channels

The channel is a **ledger before it is a conversation**. PagerDuty's published practice is a dedicated channel as "a gathering place for all subject-matter experts and Incident Commanders", used "mostly as an information ledger for the scribe, who captures actions, owners, and timestamps" ✅ (*SRE Workbook* ch. 9). The *SRE Workbook* also recommends, as a footnote to its incident-response chapter, that when three or more people work on an incident the team start "a collaborative document that lists working theories, eliminated causes, and useful debugging information" ✅ — because that information "does get lost in the conversation" is the problem it solves.

Design consequences: the channel exists **before** the alert (created by a bot from the alert, not by a person naming it); it has a naming convention that makes it findable; it has a **decision channel** and a **broadcast channel** (§6.5); and the scribe's timestamps are the ones the postmortem and the regulatory narrative will use. The same source notes PagerDuty records all the phone calls involved in a major incident "so we can learn from the real-time communication feed" ✅ — a practice worth checking against your jurisdiction's recording-consent rules before adopting, which is a legal question this guide does not answer.

### 10.4 Dashboards

A dashboard is not a decision; it is a shared picture that stops five people from having five different ones. The failure mode at 03:00 is not "we have no dashboards" — it is "we have forty dashboards and nobody knows which four matter". The four that matter at declaration are: *is the customer affected, since when, how widespread, and is it getting worse.* The *SRE Book*'s four golden signals (latency, traffic, errors, saturation) are the technical substrate ✅ (ch. 6); the availability and monitoring chapters that explain them belong to [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md).

The operating rule: **the incident's state document is the dashboard for the incident.** The *SRE Book* ships an example incident state document as an appendix ✅ (Appendix C), and the reason it is an appendix and not an afterthought is that the document — not the dashboard — is what the IC reads out at handover (§6.3).

### 10.5 Timing

Timing is the tooling layer's quiet dependency, and it fails in the least convenient way. PagerDuty's own incident began with "clock drift" in its internal NTP servers ✅. Everything downstream of that moment — the timeline, the "since when", the duration, the regulatory clock calculation, the postmortem's forensic sequence — depends on timestamps being comparable.

Three design points:

1. **One time source for the record.** The scribe's timestamps should be taken from a synchronised source (the incident channel's own clock), not from whatever each responder's laptop says. The recovery from a clock incident is itself a clock change, so the moment when timestamps must be compared is the moment they are least trustworthy.
2. **The classification time is a controlled fact.** Where a reporting clock runs from classification (§5.1, §14.3), "when did we classify?" is not a recollection — it is a recorded timestamp with a name attached. If it is not recorded at the time, it becomes a reconstruction, and reconstructions drift towards whichever time suits the filing.
3. **Durations written in a postmortem should be computed, not estimated.** "About four hours" in a postmortem becomes "we do not know" in a supervisory conversation.

### 10.6 Tooling Cannot Grant Authority

This is the thesis in one sentence: **tools only encode the rights the organisation already granted.** The argument has three steps.

1. **Every tool's role model is a mirror.** A paging tool's escalation policy, an incident tool's "severity" field, a chat tool's channel permissions — each is a transcription of a decision someone made about who may act. The vendor ships the mechanism; the organisation supplies the permission. A tool with a SEV-1 button does not create a person entitled to press it.
2. **The canon's pre-decisions are policy, not features.** The channel, the contact list, the templates, the criteria for what constitutes an incident — all are decisions the *SRE Workbook* recommends making "beforehand" ✅. A tool can *host* a template; it cannot decide that a template exists or that the on-call may send it unapproved.
3. **Where the tool appears to grant authority, it is really exposing its absence.** A paging tool with an escalation timer that rolls to a manager because nobody else is scheduled has not given the manager emergency powers; it has documented that the organisation only authorised a manager at night. This is the failure §5.2 is about, wearing a user interface.

That is an argument, not a finding: no source I read tests it. But it is a testable one, and the test is cheap — ask the responders, not the vendor, "can you declare without asking anyone?" and then ask what the tool would have done if the answer were no.

### 10.7 The Lifecycle Risk of the Tooling Layer

Tools are dependencies with end-of-life dates, and the incident tool is a dependency whose failure happens during an incident. This pass verified one current, concrete instance: Atlassian's **Opsgenie** is being retired, with existing customers able to continue "until December 15, 2027" before the product is shut down and unmoved data deleted; the end-of-sale date was 4 June 2025, and the capabilities are being moved into Jira Service Management ✅ (atlassian.com/software/opsgenie FAQ, extracted 18 Dec 2026 — a vendor announcement about its own product, dated by the page). Atlassian sells **Statuspage** separately as "the communication piece of your incident management process" ✅ (a vendor description of its own product, 18 Dec 2026).

Three consequences, in the order a bank should care about them:

- **The exit plan is part of the incident design.** A paging tool that stops working in 2027 is an incident with no pager, and the migration window is not the incident window. The question "if this tool disappeared at 03:00 on a Saturday, who could still declare and how?" belongs in the policy, not in a procurement review.
- **"Configuration is the migration" applies to the incident layer.** Escalation policies, schedules, severity ladders, templates and runbook links *are* the operational knowledge. A migration that moves data and does not re-run the runbook verification of §9.4 has moved the paperwork and left the muscle.
- **Don't put the decision rights in the tool's configuration alone.** If the only record of "who may declare" is a field in a tool that is being replaced, the organisation has outsourced its policy to a vendor roadmap. Write it in the policy; then configure the tool to match.

## 11. Metrics That Inform and Metrics That Lie

### 11.1 The Five Usual Suspects

Every organisation reports some of these five. Each one is informative in the right context and misleading in the one it is usually used in.

| Metric | What it is | What it genuinely tells you | How it lies |
| --- | --- | --- | --- |
| **MTTD** (mean time to detect) | Mean age at detection | Rough shape of the monitoring's reach | The clock's start is undefined (§4.4); incidents with no alert are absent; a mean hides the never-detected tail |
| **MTTR** / time to restore | Mean time from declaration (or detection) to resolution | Response throughput in aggregate | Definition drift — DORA's own rename is the proof (§11.3); the mean hides the tail; the clock stops where the reporter says it stops |
| **Time-to-acknowledge** | Page → acknowledgement | Whether the pager reaches a human | An acknowledgement is a button, not a start. A team can improve it by pressing the button and going back to sleep |
| **Change failure rate** | "the ratio of deployments that require immediate intervention following a deployment" ✅ (dora.dev, 18 Dec 2026) | How often a change needed a rollback or hotfix | Attribution becomes the argument ("was that our change or the environment?"); DORA itself redefined a related metric precisely because the old definition did not distinguish change-initiated from external failure ✅ (§11.3) |
| **Incident counts** | Number of declared incidents in a period | Volume of declared response | No denominator; drops when people stop declaring; **rises when detection improves, which is good**; unstable definition of what counts (§2) |

The two structural problems shared by all five: **the population is the set of declared incidents** (so every metric improves if declaration becomes harder — the exact opposite of §2.2), and **the mean is reported where the tail is what hurts**.

### 11.2 Goodhart, and DORA's Own Warning

DORA's metrics guide names the failure mode directly, in a list of pitfalls for its own metrics: "**Setting metrics as a goal.** Ignoring Goodhart's law and making broad statements like, 'Every application must deploy multiple times per day by year's end,' increases the likelihood that teams will try to game the metrics" ✅ (dora.dev, last updated 5 January 2026). The same list includes "**Having one metric to rule them all**" and the recommendation that teams "identify multiple metrics, including some with a healthy amount of tension between them" ✅.

Two things follow for incident metrics. First, **a target on an incident metric is a target on the behaviour that produces the number**, and the behaviour is not the one you wanted — §11.4 is the specific mechanism. Second, **the fix is tension, not a better metric**: pair a speed measure with a quality measure (how many incidents were found by monitoring, how many reopened) so that improving one at the other's expense is visible.

### 11.3 MTTR Was Redefined by the People Who Popularised It

The strongest available evidence that "MTTR" is not a stable object is that the research programme which made it famous changed its definition. DORA's own history page records: the 2014 study began with four variables — deployment frequency, lead time for changes, **mean time to recover (MTTR)**, and change fail rate ✅; and in 2023 "the metric historically known as 'mean time to recover (MTTR)' or 'time to restore service' was renamed and redefined as **failed deployment recovery time**" ✅. The stated reason is precise: "previous definitions did not distinguish between a failure initiated by a software change and a failure caused by external factors, such as a data center outage", and the new definition "focused strictly on restoring service after a change to production caused an impairment" ✅ (dora.dev, "A history of DORA's software delivery metrics", 2 January 2026).

That is a definition problem, not a precision problem. A number that could mean "time to restore service after any cause" or "time to recover from a failed deployment" is not a number an organisation can set a target on and then be surprised that behaviour changes. The 2024 addition of a fifth metric — **deployment rework rate**, "the ratio of deployments that are unplanned but happen as a result of an incident in production" ✅ — is a further sign that incident-adjacent measures are still being defined. Anyone quoting an "industry benchmark MTTR" should be asked which definition, and which clock.

### 11.4 Why an MTTR Target Produces Early Closure and Re-Opening

The mechanism, stated as an argument (I found no dataset that measures it — see §16):

1. **The clock stops at the word "resolved".** If resolution is a declaration made by a human at the moment the symptom is quiet, then the cheapest way to improve the metric is to declare resolution at the moment the symptom is quiet — which is exactly the moment §3.6 warns about, when the symptom has *moved* rather than gone (the queue drains because consumers were stopped; the graph is flat because the metric stopped emitting).
2. **A re-open is a second data point, not a correction.** If reopening an incident restarts the clock (and might look like a new incident), the incentive is to leave the re-open in a ticket, or in a support queue, where it does not enter the mean. The incidents that come back are then not the incidents that failed — they are new incidents with new, short lives.
3. **The target attacks the denominator.** Incidents only count if declared. A team facing an MTTR target has a second, cheaper lever: declare fewer, later. That is the metric actively working against §2.2's ladder, and it is invisible in the report because the report is a number, not a list.
4. **The mean hides the tail, and the tail is where the harm is.** An organisation can improve its mean by being fast on the twenty trivial incidents and slow on the one that mattered. The mean will be pleased.
5. **Speed and safety can trade.** The fastest way to get a green graph is a restart; the right action might be to preserve state (§8.4). A target on restoration time does not distinguish the two and rewards neither.

This is why the *SRE Book*'s own summary of its incident-management programme claims a reduction in "mean time to recovery" ✅ (ch. 14) without offering it as a target to be managed — the value of the programme was the response structure, and the number moved as a consequence.

### 11.5 What to Measure Instead

**Proposals**, in order of how much I would defend them. Report distributions, not means; report them next to their denominators; and pair each speed measure with a quality measure (the "healthy tension" DORA recommends ✅).

| Measure | Why | Pair with |
| --- | --- | --- |
| **Proportion of incidents found by monitoring, not by a customer or partner** | The one measure a board can act on and a team cannot fake by paging faster (§4.5) | Percentage with no alert at all |
| **Declaration latency** (detected → declared) as a distribution | Directly measures the thing this guide is about; the SRE literature's own example makes it vivid (§4.5) | Regrade rate (how often the first rung was wrong) |
| **Time to first mitigation**, and **number of mitigations attempted before the symptom moved** | Measures the pre-authorised list's usefulness; a high count is a poor runbook or a wrong hypothesis, not a slow team | Re-open rate at 24 hours |
| **Re-open rate** (incidents reopened within 24 hours / 7 days) | Turns "resolved early" into a visible cost (§11.4) | Reported resolution time |
| **Postmortem action ageing** — open actions by age, and % closed by the promised date | Measures the only output that changes future incidents (§12.5) | Incidents recurring with a previously identified contributing factor |
| **Runbook freshness** — % of runbooks run in the last quarter (§9.4) | The cheapest leading indicator of a response that will work at 03:00 | Alerts whose escalation path ends in a person |

None of these is a benchmark, none has an industry norm I could verify, and every one of them can be gamed in time (which is §11.2's point, not an objection to reporting them). The claim I will defend is narrower: **these measures are harder to improve without improving the thing they name.** That is the most that can be asked of a metric.
## 12. The Postmortem

Let the sibling [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) §7 own what AI changes about the postmortem, and [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §3.2 own the problem-management record and the 5-Whys/RCA technique catalogue. This section owns the part that decides whether the postmortem changes anything: the **practice** — who writes, what is required, who is named, and how the actions are kept alive.

### 12.1 Blameless as a Practice, Not a Mood

Blamelessness is usually described as a tone. It is a set of mechanics, and the mechanics are what make it true. The canonical definition: "For a postmortem to be truly blameless, it must focus on identifying the contributing causes of the incident without indicting any individual or team for bad or inappropriate behavior. A blamelessly written postmortem assumes that everyone involved in an incident had good intentions and did the right thing with the information they had" ✅ (*SRE Book* ch. 15, extracted 18 Dec 2026). And the reason: "You can't 'fix' people, but you can fix systems and processes to better support people making the right choices when designing and maintaining complex systems" ✅ (same chapter).

Five mechanics that make it a practice:

1. **"Human error" is banned as a finding, not as an observation.** It is a starting point for the next question ("what made that action seem correct at the time?"), and a postmortem that ends there has stopped one question early.
2. **Names are used for ownership, not for causes.** The timeline says who did what (that is the record); the findings say what in the system made that a reasonable thing to do.
3. **The review asks what they knew, not what we now know.** Richard Cook's observation is the reason: "Knowledge of the outcome makes it seem that events leading to the outcome should have appeared more salient to practitioners at the time than was actually the case" ✅ (*How Complex Systems Fail*, observation 8, extracted 18 Dec 2026). The most common way a "blameless" postmortem becomes a blaming one is a reviewer with the outcome in hand.
4. **Blameless is a policy, not an atmosphere.** If incident involvement appears in a performance review as a negative, the postmortem is fiction and everyone knows it. The test is not the tone of the meeting; it is what happens to a person who declares an incident that turns out to be nothing (§2.2).
5. **Blameless does not mean consequence-free for wilful acts.** The canon's assumption is good faith; a just-culture distinction between error and recklessness is a different conversation, held elsewhere, and this guide takes no position on where a particular bank draws it.

### 12.2 The Timeline

The timeline is the scribe's product (§6.1) and the postmortem's spine. A useful timeline is a table with one row per *decision or event*, not per message, and it must contain, at minimum: first symptom, detection (and by whom — monitor or customer), declaration and rung, each role's arrival, each mitigation with its result, each communication, resolution, and the confirmation that the symptom stayed gone.

Two quality rules come from the *SRE Workbook*'s comparison of a bad postmortem against a good one ✅ (ch. 10, extracted 18 Dec 2026):

- **Numbers, even estimates.** The bad example "only ... provides is the duration of the problem", and the chapter's instruction is: "Even if there is no concrete data, a well-informed estimate is better than no data at all. After all, if you don't know how to measure it, then you can't know it's fixed!" ✅. The numbers are customers affected, duration, transactions or requests affected, and money where relevant.
- **The recovery efforts are part of the record.** The bad example left its Recovery Efforts section empty ✅. The reader needs to know what was tried, in what order, and what did not work — that is where the next responder learns.

And one question the template must ask in writing, because the metric in §4.5 depends on it: **how was this incident first found — monitoring, a customer, a partner, or a member of staff?**

### 12.3 Contributing Factors, Not a Single Root Cause

The phrase "root cause" is doing two different jobs and one of them is false. Cook's observation 7 is unambiguous: "Because overt failure requires multiple faults, there is no isolated 'cause' of an accident. There are multiple contributors to accidents. Each of these is necessarily insufficient in itself to create an accident" ✅. The *SRE Book* is not softer: "A given incident might have multiple root causes" ✅ (ch. 6) — note the plural — and its definition is pragmatic rather than metaphysical: "A defect in a software or human system that, if repaired, instills confidence that this event won't happen again in the same way" ✅.

The practical rewrite:

- **Trigger** — the event that started this instance (a deploy, a certificate expiry, a counterparty's change, a traffic shift).
- **Contributing factors** — the conditions that made the trigger sufficient: the missing guardrail, the alert that fired late, the runbook that was stale, the capacity that was not there, the permission that was not pre-granted.
- **Why it was not caught earlier** — the detection and prevention story, with the monitoring gap named.
- **What would have prevented it** — the action list, derived from the factors rather than from the trigger.

Rewriting "root cause" as "contributing factors" is not a semantic nicety. A single root cause produces a single action, usually "add a check" or "retrain the team", and single actions is how the action graveyard (§12.5) gets filled with things that do not prevent the next incident.

### 12.4 The Action List: Named Owner, Date

Google's own postmortem guidance is specific about what a bad action list looks like and what a good one requires: "Conduct sufficiently detailed root-cause analysis to drive action item planning"; "Ensure action items are vetted and approved by the technical leads of the service"; and the action items are filed as bugs in the central tracking system ✅ (*SRE Workbook* ch. 10). Google's public *Incident Management Guide* adds the governance: "Once SLOs for completion of action items are agreed with stakeholders, these feed back into the team's backlog. Teams balance these action items against feature work and prioritize informed by overall reliability" ✅ (sre.google/resources, 18 Dec 2026).

Four requirements for each action, all of them structural:

1. **A named person, not a team.** "The payments team will…" is unowned. The assignee is a human who can be asked next month.
2. **A date.** A date that has passed is a signal (§12.5); no date is no signal.
3. **A verifiable completion.** "Add monitoring" is not an action; "alert at X when error rate exceeds Y for 5 minutes, tested in the next drill" is. If completion cannot be observed, it will not be.
4. **A home in the real backlog.** Google's practice of filing them as bugs ✅ is the point: an action that lives in the postmortem document has no owner in the system of work. It is a wish with a citation.

**House-policy proposal:** no postmortem is "closed" when the document is published; it is closed when every action is either done or explicitly accepted as a risk by a named accountable person, with the acceptance recorded. The second half matters: some factors will not be fixed, and pretending otherwise is how a postmortem becomes theatre (§13.5).

### 12.5 The Action Graveyard and How to Detect It

The graveyard is not a metaphor; it is a measurable backlog. Six detectors, cheapest first:

| Detector | What it means |
| --- | --- |
| **Ageing** — count of open postmortem actions by age band | The single most diagnostic number. If the median open action is older than a quarter, the postmortem process is producing documents, not changes |
| **Closure rate vs due date** — fraction closed by the date promised | A promised date that nobody tracks is a promise that was never made |
| **Closed without a linked change** | An action marked complete with no commit, deploy, configuration change or ticket in the system of work is an assertion |
| **Repeat contributing factor** — the same factor named in two postmortems | The strongest evidence of a graveyard: the organisation already knows and has not acted |
| **Orphaned owners** — actions whose owner has left or changed role | The action was a name, not a commitment |
| **Document-to-action ratio** — postmortems published per quarter against actions closed per quarter | An organisation can be excellent at writing and poor at changing |

The mechanism that works, per the source that has published one: Google's postmortems are stored in a tool, action items are filed as bugs, "Consequently, we can monitor the closure of action items from each postmortem. With this level of tracking, we can ensure that action items don't slip through the cracks" ✅ (*SRE Workbook* ch. 10). Note what that is: **automated linkage**, not diligence. A quarterly spreadsheet of open actions assembled by hand is diligence, and diligence decays.

And the evidence that actions are worth tracking at all comes from the same chapter's case study: a rack-decommission automation incident erased disks globally; three years later a similar incident was "dramatically reduced" in blast radius and rate, and the authors attribute that to "the action items implemented from the original postmortem" ✅ (ch. 10). The counter-evidence — the same chapter's bad-postmortem example — is a postmortem whose action list omits the core characteristics of an actionable plan ✅. Both directions are in the canon.

### 12.6 When a Postmortem Should Not Be Written

Google's trigger list is explicit and worth copying: "User-visible downtime or degradation beyond a certain threshold; Data loss of any kind; On-call engineer intervention (release rollback, rerouting of traffic, etc.); A resolution time above some threshold; A monitoring failure (which usually implies manual incident discovery)" ✅ (*SRE Book* ch. 15) — and "any stakeholder may request a postmortem for an event" ✅. The *SRE Book* also notes the cost: the process "does present an inherent cost in terms of time or effort, so we are deliberate in choosing when to write one" ✅.

So the exceptions are deliberate, and I would state four:

1. **The cause is already documented and the action is already open.** Writing a second document is not the fix; finishing the action is. Record the recurrence against the existing postmortem (that is a data point for §12.5's detector, not a new document).
2. **The event is a problem, not an incident.** If nothing was restored and nothing was declared, the output is a problem record ([operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §3.2), not a postmortem.
3. **It was a false alarm with no customer exposure and no response failure.** A ticket is the right artefact. Writing a postmortem for every spurious alert manufactures the fatigue §4.3 warns about.
4. **The organisation cannot resource the actions.** An unactioned postmortem is worse than none: it teaches that postmortems are documents (§13.5). If no one will be assigned the actions, the honest output is a recorded risk acceptance, not a narrative.

The counterweight is real and should be stated in the same breath: an exception needs a **named person to take it**, and the default is to write. A rule that postmortems are optional is a rule that they stop happening. The Google approach — fixed triggers plus anyone-may-request — is the design I would copy, with the four exceptions above as a triage list for the postmortem owner rather than as a licence.

### 12.7 The Regulatory Tail

One paragraph, because it links §12 to §14. Under DORA the final report is due when "the root cause analysis has been completed, regardless of whether mitigation measures have already been implemented, and when the actual impact figures are available to replace estimates" ✅ (Reg. (EU) 2022/2554 Art. 19(4)(c), read via mirror 18 Dec 2026), and the classification regulation permits estimation where actual figures cannot be determined, "based on available data from comparable reference periods" ✅ (Commission Delegated Regulation (EU) 2024/1772, Art. 9(1), second subparagraph, read via mirror 18 Dec 2026).

Which means: in a bank, the postmortem **is a regulatory input**, and the timeline is the report's evidentiary base. Two design consequences. The postmortem template's figures section should be laid out in the fields the report needs, so that "actual figures replace estimates" is a copy, not a reconstruction. And the postmortem owner named at resolution (§3.1) is a person with a date attached to a filing obligation, not a volunteer with a wiki page — the regime detail and the filing mechanics belong to [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md).

## 13. The Case Against These Best Practices

A guide that only prints its own case is a brochure. This section is the strongest version of the argument against everything above, and it is written to be uncomfortable. §13.9 says what survives.

### 13.1 The Strong Version

Incident management, as described in this guide, is a **professionalised ritual**. Its artefacts — the severity ladder, the incident commander seat, the scribe, the cadence, the blameless postmortem with named owners — are a technology of *legitimacy*, and legitimacy is not reliability. What actually determines whether a payment fails at 19:00 on a Saturday is the architecture (does one queue depth take down the authorisation path?), the capacity (is the standby big enough?), the change process (did anybody test that configuration against a counterparty's certificate?), and the staffing (was anyone awake who understood the scheme?). None of those four is in §3's decision-rights table. An organisation that spends a year perfecting the table has fixed nothing it runs.

On this view, the guide's own evidence is the indictment: its sources are a handful of large technology firms publishing accounts of their own practice, chosen by themselves, after the fact. The PagerDuty example that §4.5 leans on is **published by PagerDuty** ✅. The Google chapters are Google's account of Google ✅. That is not a dataset; it is a corpus of self-description. The strongest single sentence in the guide against itself is its own: *the central empirical claim — that the first fifteen minutes carry most of the cost — could not be verified* (§1.4, §16).

### 13.2 Process Theatre

Process theatre is **cheaper than the alternative and looks similar from above**, and this is not a moral failing; it is an incentive structure.

Observe which parts of this guide cost money and which cost only attention. A pre-authorised mitigation list (§3.7) requires an engineering change, a risk conversation with change management, and an explicit decision that a human may act without approval. A severity ladder with five rungs, a bridge naming convention, a 30-minute cadence and a postmortem template cost a meeting and a wiki page. **The observable "best practice" and the load-bearing part are separable, and organisations reliably adopt the cheap half.** The result satisfies an audit and does not shorten a single incident. Worse: the presence of the apparatus *is used as evidence* that the practice exists — the ladder exists, therefore we are mature — which makes the absence of the pre-authorised list invisible.

The theatre is also comfortable. A bridge is a performance space in which everybody can be seen to be doing the right thing; the pre-authorised list is a document in which a manager has to sign something that might go wrong.

### 13.3 Severity Inflation

If declaration is free — one person, no approver, reviewable afterwards, "declare early and often" ✅ — then inflation is not deviance, it is the rational response to the incentive.

- **Inflation is individually rational.** A declarer who declares high receives attention, resources, and the protection of having escalated; a declarer who declares low and is wrong is the one asked why they did not escalate. The asymmetry runs one way.
- **Inflation is a commons problem.** The cost is paid by *others*: the executive who is woken, the on-call budget, the credibility of the next SEV-1. The declarer does not pay it, so it is over-supplied. This is the classic structure, not a character defect.
- **The guide's remedy may cost more than it saves.** The regrade mechanism of §5.4 requires an approver, a written reason, and a meeting of minds at the worst possible moment. In a large organisation that is a second bureaucracy layered on the first, and the predictable outcome is that nobody de-escalates and everyone knows the top rung is noise.
- **§2.3's "declare on customer visibility" is exactly the rule that produces the inflation.** This is the strongest internal criticism available: the guide recommends declaring on visibility and then worries about the volume that produces. It has not resolved that, and §2.3 says so.

### 13.4 The Incident Channel as Performance

An incident channel is a record, and a record is read by an audience — the postmortem author, the manager, the auditor, eventually the supervisor. Speech in a channel that will be read is not the same speech as speech that will not. Three observable distortions:

- **Urgency as status.** The bridge rewards visible decisiveness. A calm, well-reasoned "we should check X before doing anything" is less legible on a fast-moving channel than "rollback now", and it is the first one to be edited out by the audience.
- **The scribe writes a narrative.** "The scribe captures actions, owners, and timestamps" ✅ (PagerDuty's described practice, *SRE Workbook* ch. 9) — but the same document is the postmortem's spine and, in a bank, the regulator's evidentiary base (§12.7). A ledger kept by a human under pressure in a channel with an audience is a *narrative*, and narratives have protagonists.
- **Seniority reasserts itself through presence.** Roles may not follow the reporting chain (§6.3), but a managing director joining a channel does not stop being a managing director. The formal structure says the IC decides; the informal structure says the room waits to hear what the MD thinks. Every published framework is silent about this, which is why the frameworks look better than they are.

And blamelessness can be **performed**: an organisation can hold blameless reviews while continuing to allocate bonus, promotion and rotation on the basis of who was "involved in" incidents. The mood in the room is not the measurement.

### 13.5 Postmortems That Only Produce Documents

The failure is structural: **postmortems are easier to count than causes are to fix.**

- A postmortem has a visible artefact and a countable number; a fixed cause has a change, a review and a new failure mode. Reporting culture is cheap; reporting change is expensive and slow.
- The actions compete with everything else. Google's own framing is that teams "balance these action items against feature work and prioritize informed by overall reliability" ✅ (sre.google/resources) — in a bank they also compete with a regulatory change programme that has a deadline and a sponsor. The incident action has neither.
- The recipient of the work is the responder. The person who wrote the postmortem at 09:00 after a 00:00 incident is the person asked to close the actions. If the work is not resourced, the postmortem becomes a debt instrument issued by the tired to the tired.
- And the graveyard has a second-order effect: after a few quarters, responders learn that postmortems produce documents. The next postmortem is written with less honesty because the previous one changed nothing — which corrupts the only input the process has.

### 13.6 The Burden on Responders

Every practice in this guide is unpaid labour unless somebody budgets for it, and the canon is candid that its own measures ignore the cost: the interrupt-management metrics are "suited to meeting the lowest possible response time, without factoring in more human costs" ✅ (*SRE Book* ch. 29).

Count the hours in §3–§12: 24/7 coverage with a secondary and an escalation timer; a trained IC rota; a scribe on every major; a comms lead with templates; a four-hour relief rotation (which, as §6.6 notes, needs 2–3 people per seat if the rotation is to be real); a quarterly run of every runbook; a postmortem within the window; a claims-and-figures section for the regulator. A 20-person team can just about staff that. A 6-person team cannot, and the honest consequence is either that the roles are doubled until they collapse into one exhausted person doing everything, or that the process is "adopted" and quietly abandoned after two quarters.

The human cost is also a **reliability** cost: a rotation that is understaffed is a rotation that has someone on-call for 168 hours a week. That is not a process problem; it is a risk to the service, and it is the one the guide's own metrics would not show.

### 13.7 The Small-Org Case: One Person and a Phone

Consider a 30-person payments firm — or, more common in a bank, a 4-person team embedded in an organisation with a group-wide incident standard.

There is no incident commander rota, no communications lead, no scribe, and no audience of five stakeholder groups. What there is: one on-call, a phone, a deploy pipeline with a rollback button, a status page, and perhaps a weekly hour for looking at things. On that scale:

- **The full apparatus would be a net cost.** Five seats, a cadence and a postmortem queue would consume attention that the firm needs for the thing that caused the incident. "Declare early and often" ✅, in this firm, means the on-call declares ten times a week to an audience of themselves.
- **What transfers is the small stuff.** The pre-authorised action list, symptom-based alerting, a status page with a template, a declaration right that needs no permission, one owner and one date per action. Those are hours of work and they are the difference between a bad afternoon and a bad quarter.
- **What does not transfer is the ceremony.** Five rungs, a regrade process with an approver, a comms cadence to six audiences, a scribe seat. These exist because the co-ordination problem they solve exists; a firm with four engineers does not have that problem and should not import its answer.

The uncomfortable corollary for banks: **the small-org case is not a different size of company, it is a different size of *team*.** A four-person team inside a large bank, governed by a group-wide incident standard written for a 30-person bridge, is living in §13.7 while being measured against §3. That mismatch is the most common expensive failure I would expect to find, and no source I read addresses it: the frameworks are written by big organisations for big organisations, and the exception is left as an exercise.

### 13.8 The Empirical Objection to the Thesis Itself

Stated without softening:

- **The headline claim is unverified.** "Most of the cost is paid in the first fifteen minutes" has no dataset behind it in this guide (§1.4, §16). It is a plausible claim with a set of anecdotes attached. A plausible claim from a canonical source is still a claim.
- **The decision-rights claim is untested.** "Tools only encode the rights the organisation already granted" (§10.6) is an argument from mechanism. No source I read compares organisations with pre-granted rights to ones without, and outcomes.
- **The evidence base is self-reported and selected.** Google's chapters, PagerDuty's published incident, Atlassian's product pages. All three are primary sources *about themselves*. None is a controlled comparison. The strongest one — the PagerDuty 7:53→9:49 sequence — is a company choosing to publish an incident where their process worked, and the sequence itself shows the structure arriving two hours late ✅. A sceptic can read it as evidence *against* the practice's effectiveness.
- **The canon's own success claim is unquantified.** "We were able to reduce our mean time to recovery" ✅ (*SRE Book* ch. 14) — over what period, against what baseline, with what confounders? The chapter does not say, and citing it as proof is the same error this guide criticises in §11.
- **Appeal to authority cuts the other way.** The guide's prescriptions are derived from the practice of firms with unusual staffing, unusual engineering culture and a decade of investment. "Google does it" is not an argument that a bank coping with an intractable mainframe estate and a 2019 architecture should do it.

### 13.9 What Survives the Attack

The attack lands on the ceremony. It does not land equally on everything. My honest scorecard:

| Claim or practice | Survives? | Why |
| --- | --- | --- |
| A pre-authorised list of reversible mitigations (§3.7) | **Yes** | It is a permission, not a meeting. It costs one risk decision, it is testable, and it is the one thing that changes the first fifteen minutes without requiring an audience |
| One person may declare, alone, with a default to declare (§5.2) | **Yes** | It removes a dependency rather than adding one. The inflation objection (§13.3) is a cost, not a refutation |
| Alert on symptoms; alert volume changes behaviour (§4) | **Yes** | Verified mechanism, low cost, and independent of the org's size |
| Mitigation before diagnosis, with evidence preserved (§8) | **Yes, with §8.4 attached** | The class-1 and class-3 exceptions are real and the guide says so |
| One named owner and one date per action (§12.4) | **Yes** | Survives at every scale; the enforcement mechanism (§12.5) is where the cost is |
| A five-rung ladder, a regrade process, a scribe seat, a six-audience cadence | **No, not at every scale** | These solve co-ordination problems that only exist above a certain size. Importing them into a four-person team is §13.7 |
| The claim that the first fifteen minutes carry most of the cost | **Unproven** | §13.8. It remains the guide's bet, and a bet is not a finding |

**No correct option is declared.** If the thesis is right, the cheapest improvements are permissions and detection, and the ceremony is overhead to be minimised. If §13.1 is right, the cheapest improvements are architecture and staffing, and this entire guide is a distraction dressed in a cadence. The evidence to decide between them was not available in this pass; the value of printing both is that a reader can decide which bet their organisation is currently making — and whether it knows it is making one.
## 14. A Cymbal Bank Worked Example

> **Every figure in this section is fictional and illustrative.** Cymbal Bank is the only bank persona in this repository, and every number attributed to it — customers, transactions, minutes, amounts, staff, dates — is invented for the shape of the example. It is not a benchmark, not a survey result, and not a claim about any real institution. The **regulatory thresholds and time limits** quoted in §14.3 are *not* fictional: they are the verified provisions cited there, read on 18 December 2026. The regime itself is owned by [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md); this section uses one clock as a mechanic.

### 14.1 The Setup

**Fictional.** Cymbal Bank's EU subsidiary operates an instant account-to-account transfer service. On a Saturday evening in autumn, at **18:40**, the SLO burn-rate alert for that service fires: transfer success rate has fallen from a 99.5% objective to **96.8%**, and the failing subset is growing. The service has **4.2 million** active retail customers, and the bank's own daily-average transaction count for instant transfers on a Saturday is **900,000**.

The bank's incident policy has, in advance: a four-rung ladder; a declaration right held by any on-call alone; a pre-authorised mitigation list including "roll back the last deployment" and "refresh an expiring scheme certificate"; a duty roster with names against the IC, Ops, Comms and Scribe seats; a classification owner on call (duty compliance); and two independent fields on the declaration form — *rung* and *classification candidate* (§5.1). Whether that policy exists is the whole question of this example: nothing in the timeline below is heroic, and everything in it is a decision made before the alert.

### 14.2 The Declaration Decision, and What It Costs if It Is Wrong

**Fictional timeline (the well-designed version):**

| Time | Event |
| --- | --- |
| 18:40 | Symptom alert fires (success rate, SLO burn). No cause alert. |
| 18:43 | On-call acknowledges; ten-minute triage clock starts. |
| 18:46 | On-call **declares SEV-1 alone** — two questions of §2.4 are already yes — and takes the IC seat by default. |
| 18:52 | Bridge open: Ops Lead, Comms Lead, Scribe seated; the duty roster answers. |
| 18:58 | First internal update (template): impact, what is being checked, next update 19:28. |
| 19:05 | Status page: investigating. |
| 19:10 | Evidence: a scheme certificate rotated at 18:20; failures cluster on one sort-code range. |
| 19:15 | Pre-authorised rollback of the 18:05 config release — **no effect**. Recorded, one change, one result. |
| 19:30 | IC opens the classification field: "candidate — need the segment count." |
| 19:50 | Duty compliance classifies **major** and records the timestamp (§14.3). |
| 20:05 | Certificate refreshed with the scheme; success rate recovering. |
| 20:20 | Client notice issued to the affected segment (app inbox + status page). |
| 20:25 | IC confirms a customer can complete a transfer; **resolved**. Duration **1 hour 45 minutes**. |
| 20:40 | Bridge stood down; postmortem owner named (it is the IC's rota successor, not the IC). |

**What the declaration timing buys and costs.** The declaration did *not* decide the classification — those are two ladders (§5.1). What the 18:46 declaration decided was that a scoped, timestamped, customer-counted record began at 18:52 rather than whenever a human first saw a complaint. If the first customer call had been the trigger at **19:40** (fictional), the bridge would have opened at 19:45, the roles at 19:55, the segment evidence at 20:20, the classification at 20:40 and the certificate fix at roughly 21:15 — **about 50 minutes more customer impact**, a classification time 50 minutes later, and a report whose "awareness" time would have to be explained. This is the thesis's cost claim in fictional form; §14.7 says why it is not evidence.

**If declaration is too eager.** The same policy allows the on-call to declare at a low rung and upgrade on evidence. In the fictional case where the 18:40 alert turned out to be a **six-minute** dip (fictional) of no customer consequence: a SEV-1 declared at 18:46, a bridge, four seats and an executive wake-up for a dip that would have been a SEV-3. The cost is not the four seats — it is the tenth time, when someone declines to declare because "it's probably a dip". §2.2's ladder sanction and §5.4's regrade are the design answers, and §13.3 prints the objection.

### 14.3 The Classification Question and the Clock

This is the banking mechanic, and it turns on arithmetic that the on-call is not authorised to do alone.

**The verified thresholds** (Commission Delegated Regulation (EU) 2024/1772 of 13 March 2024, Art. 9, read via mirror 18 Dec 2026 — the authentic text is in the *Official Journal*):

| Dimension | Threshold (any one met) |
| --- | --- |
| Clients | more than **10%** of all clients using the affected service, **or** more than **100,000** affected clients |
| Financial counterparts | more than **30%** of all financial counterparts |
| Transactions | more than **10%** of the daily average number of transactions, **or** more than **10%** of the daily average value |
| Duration / downtime | duration longer than **24 hours**, **or** service downtime longer than **2 hours** for ICT services supporting critical or important functions |
| Geographical spread | impact in **two or more** Member States |
| Economic impact | costs and losses exceeding, or likely to exceed, **EUR 100,000** |
| Data losses | as defined in Art. 9(1)(5) — loss of availability, authenticity, integrity or confidentiality with adverse impact; unauthorised access |

*Where the actual numbers cannot be determined, the entity estimates them "based on available data from comparable reference periods"* ✅ (Art. 9(1), second subparagraph; Art. 1(5) of the same regulation).

**The fictional arithmetic at 19:50.** The bank's estimate, built from the failing sort-code range and the comparable Saturday reference period: **520,000 customers** unable to complete a transfer (12.4% of the 4.2 million on the service) and **14%** of the daily-average transaction count. Both cross the client thresholds and the transaction threshold. Meanwhile:

- downtime at classification: **1 hour 10 minutes** — *below* the two-hour threshold;
- duration at classification: **1 hour 10 minutes** — far below 24 hours;
- geographical spread: two Member States — met;
- economic impact: estimated above EUR 100,000 — met.

**The incident never met the "long outage" threshold and was still reportable.** That is the point of the example, and it is the single most likely mistake in a bank: a classification mental model built on "is the service down for long enough?" when the regulation counts *clients* and *transactions*. A bank that only escalates the classification question when an outage passes two hours would not have asked the question at 19:30 at all.

**Now the clock.** Under Commission Delegated Regulation (EU) 2025/301 of 23 October 2024, Art. 5 (read via mirror 18 Dec 2026):

- **initial notification**: "as early as possible, but in any case, within **four hours** from the classification of the ICT-related incident as a major ICT-related incident and no later than **24 hours** from the moment the financial entity has become aware of the ICT-related incident" ✅;
- **intermediate report**: at the latest within **72 hours** from the submission of the initial notification ✅, and an updated intermediate report "without undue delay, and in any case when the regular activities have been recovered" ✅;
- **final report**: no later than **one month** after the intermediate report or the latest updated intermediate report ✅;
- **late classification**: if the incident is classified major later than 24 hours after awareness, the initial notification is due within four hours from the classification ✅ (Art. 5(2));
- **weekend extension**: available in general — but "shall not apply … by credit institutions" ✅ (Art. 5(4)–(5)).

**Applied to the fictional incident:** classification at **19:50** on a Saturday → the initial notification is due **23:50 the same night** (four hours), with the 24-hour-from-awareness backstop at 18:40 Sunday being the later of the two. **No weekend extension applies to a credit institution**, so the "we'll do it Monday" reading is wrong on a Saturday night. The fictional bank files at **23:10**, fifty minutes inside the limit, using the pre-drafted template with estimates marked as estimates. The intermediate report falls due within 72 hours; the final report within a month after that, "when the root cause analysis has been completed … and when the actual impact figures are available to replace estimates" ✅ (Reg. (EU) 2022/2554 Art. 19(4)(c)).

**Three ways to get the clock wrong, with different costs:**

| Error | What actually happens | Cost |
| --- | --- | --- |
| **Classification waits for certainty** | The question goes to a meeting; the four-hour window is consumed by drafting, not by deciding | The filing is late. The only honest route is Art. 5(3): inform the competent authority "without undue delay, but no later than the respective time limits" and explain the reasons for the delay ✅ — which is a conversation, not a fix |
| **Classification is conflated with SEV-1** | Every SEV-1 becomes a filing; filings become routine; or worse, "not a SEV-1" becomes "not reportable" | Over-reporting devalues the record and multiplies the one-month final-report tail; under-reporting is a missed obligation |
| **Only complaints are counted** | 1,900 support calls (fictional) are used as the affected-client figure instead of the estimated segment | The arithmetic says "below threshold" when the true population is 520,000. The regulation requires an estimate from comparable reference periods precisely because the actual number is not knowable at that moment ✅ |

### 14.4 The Comms Cadence, and What It Costs if It Is Wrong

The fictional policy sets a **30-minute** internal cadence at SEV-1 and the standing template: *timestamp · current customer impact · what changed · what we are checking · next update time.*

- **18:58** — first update. **19:28** — second: "no change in impact; rollback at 19:15 had no effect; checking the scheme certificate; next update 19:58." The update contains no good news. It is still an update, and it is specific.
- **19:58** — third: classification made, certificate refresh in progress, client notice being issued, next 20:28.
- **20:25** — resolved. **20:40** — stood down.

**If the bridge waits for a cause before speaking** (the most common failure): the first update moves to ~20:10. For an hour and a half, the support desk has no script, the status page says nothing, executives hear from a customer before they hear from the bank, and — in a bank — the *client* notification obligation runs from awareness "without undue delay as soon as they become aware" ✅ (Art. 19(3)). The silence is not a gap in comfort; it is an exposure. The *SRE Workbook*'s formulation is why the cadence is a rule rather than a courtesy: people "will automatically assume nothing is being done to resolve the issue" ✅ (ch. 9).

**If the cadence is too rigid, hollow or self-important**: hourly updates that repeat the last one verbatim without a timestamp train the audience to stop reading, and at that point the cadence is worse than nothing because it produces false assurance. The discipline is the *promise* (a fixed next-update time, met) and the *specificity* (what changed, what is being checked), not the volume.

**And the fifth audience.** The regulator's cadence is not the 30-minute one; it is the 4-hour / 72-hour / one-month one (§14.3). Two clocks, two owners: the Comms Lead owns the internal and customer cadence; the classification owner owns the filing. A single "comms" bucket in the policy is how one of the two gets missed.

### 14.5 What Each Wrong Decision Costs — the Summary Table

| Decision | Wrong direction | Fictional cost in this example | Paid by |
| --- | --- | --- | --- |
| **Declare?** | Too late (customer-triggered at 19:40) | ~50 extra minutes of customer impact; a timeline with a hole; an "awareness" time to defend | Customers, then the bank's credibility with the supervisor |
| **Declare?** | Too eagerly (six-minute dip → SEV-1) | Four seats and an executive wake-up spent on nothing; the tenth declaration gets delayed | The next incident |
| **Classify?** | Late or never | A missed 4-hour window; the only honest route becomes an Art. 5(3) delay explanation | The entity, in a supervisory conversation |
| **Classify?** | On the wrong arithmetic (complaints, not segment) | Understated impact; a filing that has to be corrected by an intermediate report | The entity's credibility |
| **Classify?** | Assuming a weekend extension | The notification arrives Monday — late by the rules for a credit institution ✅ (Art. 5(5)) | The entity |
| **Comms cadence?** | Silence until a cause is known | 1h25m of unexplained customer impact; client-notice exposure from awareness ✅ (Art. 19(3)) | Customers, support desk, executives, and the regulator's read of the file |
| **Comms cadence?** | Hollow repetition | The audience stops reading; the next update is ignored | The next incident |
| **Client notice?** | Drafted during the incident without a template | Either late (wrong) or contains a promise about restoration (worse) | The bank |

### 14.6 The Close, the Postmortem, the Final Report

**Fictional.** The postmortem is drafted within five working days by the named owner. Its timeline is the scribe's; its figures use the same fields as the report; its contributing factors are three, not one: the certificate's expiry was not monitored (the trigger was known-unknown); the rollback was the only pre-authorised mitigation and it was the wrong one for a certificate fault; and the classification calculation depended on one person on the rota with no deputy.

Its actions (fictional): **owner and date each** — certificate-expiry alerting to the owning team; add "refresh scheme certificate" to the pre-authorised list; a duty deputy for the classification owner; a reconciliation of the 1,900 complaints against the 520,000 estimate, recorded because the estimate was the basis of a filing. The postmortem's closure condition is not publication; it is the actions being done or the residual risk accepted by name (§12.4).

The **final report** falls due one month after the latest intermediate report. Its root-cause section is the postmortem's contributing factors; its impact figures are the actuals that replace the 19:50 estimates. Which is why the fictional bank's scribe was not doing clerical work: the scribe was writing the evidence base for the filing.

### 14.7 What the Example Does Not Prove

- **It is fictional.** The 50-minute figure, the 520,000, the 1,900 calls, the 1h45m — all invented shapes. They demonstrate a mechanism; they are not evidence about the world, and no reader should quote them.
- **It does not prove the thesis's cost claim.** It *illustrates* it. The claim that most of the cost is paid in the first fifteen minutes remains unverified (§1.4, §16).
- **It is one regime.** The four-hour/72-hour/one-month clock is DORA's. Other supervisors have other clocks; the regime detail is [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md)'s, and a bank in another jurisdiction should not read this clock as universal.
- **It does not prove the fifth seat.** Nothing in this timeline needed a Customer Liaison or an Internal Liaison (the extra roles PagerDuty documents ✅). A larger incident might; this one did not, and the example should not be used to justify seats.
- **It does not settle §13.** A well-run incident is not evidence that incident management is where the leverage is; the counterfactual branch was written by the same hand as the successful one.
## 15. Claims Audit

Source quality: **P** = primary document (standard, regulation, official course material, the originating organisation's own publication); **P-m** = primary text read through a full-text mirror because the official host blocked automated extraction; **V** = a vendor's claim about its own product or its own lifecycle; **T** = third-party summary. All items were checked on **18 December 2026** unless otherwise noted.

| # | Claim | Verdict | Source | Quality | Checked |
| --- | --- | --- | --- | --- | --- |
| 1 | Google's incident management is based on the Incident Command System; the commander "*de facto*, holds all positions that they have not delegated"; "the operations team should be the only group modifying the system during an incident" | ✅ | *SRE Book* ch. 14 (Stribblehill) | P | 18 Dec 2026 |
| 2 | Declaration criteria are three: a second team needed; outage visible to customers; unsolved after an hour | ✅ | *SRE Book* ch. 14 | P | 18 Dec 2026 |
| 3 | "Stop the bleeding, restore service, and preserve the evidence for root-causing"; "Consider alternatives"; "Prioritize / Prepare / Trust / Introspect / Practice" | ✅ | *SRE Book* ch. 14 best-practice box | P | 18 Dec 2026 |
| 4 | "Incident management proficiency atrophies quickly when it's not in constant use" | ✅ | *SRE Book* ch. 14 | P | 18 Dec 2026 |
| 5 | Postmortem triggers include user-visible downtime, data loss, on-call intervention, resolution time, and "a monitoring failure (which usually implies manual incident discovery)"; any stakeholder may request one | ✅ | *SRE Book* ch. 15 | P | 18 Dec 2026 |
| 6 | Blameless = contributing causes "without indicting any individual or team"; assumes good intentions and "the right thing with the information they had"; "You can't 'fix' people, but you can fix systems and processes" | ✅ | *SRE Book* ch. 15 | P | 18 Dec 2026 |
| 7 | Alert on symptoms, not causes; some preventive internal-metric alerts are allowed; "you should never trigger an alert simply because 'something seems a bit weird'" | ✅ | sre.google *Incident Management Guide*; *SRE Book* ch. 6 | P | 18 Dec 2026 |
| 8 | Pages that fire too often make staff "second-guess, skim, or even ignore" alerts, "sometimes even ignoring a 'real' page that's masked by the noise"; pages with rote responses are "a red flag" | ✅ | *SRE Book* ch. 6 | P | 18 Dec 2026 |
| 9 | Alert design turns on precision, recall, detection time and reset time; the naive threshold alert at a 99.9% SLO/10-minute window would alert on a 0.1% error rate consuming 0.02% of the monthly budget and could deliver "up to 144 alerts per day … and still meet the SLO"; multiwindow multi-burn-rate is "in most cases" the most appropriate technique | ✅ | *SRE Workbook* ch. 5 (Thurgood et al.) | P | 18 Dec 2026 |
| 10 | "Declare incidents early and often"; the three Cs (coordinate, communicate, control); the declarer "typically steps into the IC role"; the IC may hand off | ✅ | *SRE Workbook* ch. 9 (Mace, Oertel, Thorne, Chakrabarti) | P | 18 Dec 2026 |
| 11 | Decide the communication channel beforehand ("no Incident Commander wants to make this decision during an incident"); prepare contact lists and two or three message templates beforehand | ✅ | *SRE Workbook* ch. 9 | P | 18 Dec 2026 |
| 12 | Absence of updates is read as absence of action: people "will automatically assume nothing is being done"; failing to call the response off makes people assume the incident is ongoing | ✅ | *SRE Workbook* ch. 9 | P | 18 Dec 2026 |
| 13 | PagerDuty's published incident (6 Oct 2017): clock-drift alert at 7:53 p.m., major incident declared 9:49 p.m., lasted more than 10 hours, "very minimal customer impact"; runbooks did not resolve it; on-call and IC rotated every four hours; call recordings kept | ✅ | *SRE Workbook* ch. 9 (PagerDuty's own account) | P | 18 Dec 2026 |
| 14 | The incident channel is used "mostly as an information ledger for the scribe, who captures actions, owners, and timestamps"; at 3+ responders, start a collaborative working document | ✅ | *SRE Workbook* ch. 9 and its footnote 1 | P | 18 Dec 2026 |
| 15 | Operational load is pages, tickets and ongoing work; pages have an expected response SLO; interrupt metrics are "suited to meeting the lowest possible response time, without factoring in more human costs" | ✅ | *SRE Book* ch. 29 (O'Connor) | P | 18 Dec 2026 |
| 16 | Incident roles "do not follow reporting chains and instead are based on knowledge and incident context"; "Encourage a mitigation-first response"; playbooks must be up to date and known to on-callers | ✅ | sre.google *Incident Management Guide* | P | 18 Dec 2026 |
| 17 | NIMS: optimal span of control 1:5, "only a guideline"; subordinate supervisors may be assigned to regain a manageable span; ICS has six functional areas (Command, Operations, Planning, Logistics, Intelligence/Investigations, Finance/Administration); command transfer "should always include a briefing" | ✅ | FEMA, *NIMS* doctrine components page and IS-0700.b lesson 3 | P | 18 Dec 2026 |
| 18 | "Post-accident attribution to a 'root cause' is fundamentally wrong … there are multiple contributors"; hindsight bias makes events seem more salient to practitioners at the time than they were | ✅ | R. Cook, *How Complex Systems Fail*, obs. 7 and 8 | P | 18 Dec 2026 |
| 19 | NIST SP 800-61 Rev. 3 (April 2025) is a "CSF 2.0 Community Profile", superseding Rev. 2 (2012) | ✅ | csrc.nist.gov publication record | P | 18 Dec 2026 |
| 20 | DORA: major ICT-related incidents are reported in three stages (initial notification, intermediate report, final report); intermediate report is due when the status changes significantly; final report when RCA is complete "and when the actual impact figures are available to replace estimates" | ✅ | Reg. (EU) 2022/2554 Art. 19(4) | P-m | 18 Dec 2026 |
| 21 | DORA: where a major incident impacts clients' financial interests, entities must inform clients "without undue delay as soon as they become aware of it" | ✅ | Reg. (EU) 2022/2554 Art. 19(3) | P-m | 18 Dec 2026 |
| 22 | Classification thresholds: >10% of clients using the affected service or >100,000 clients; >30% of financial counterparts; >10% of daily-average transaction count or value; duration >24h or downtime >2h for critical/important functions; two or more Member States; >EUR 100,000; data losses; estimate from comparable reference periods where actuals unknown | ✅ | Commission Delegated Regulation (EU) 2024/1772, Arts. 1(5), 9 | P-m | 18 Dec 2026 |
| 23 | Reporting time limits: initial within 4h of classification and no later than 24h from awareness; intermediate within 72h of the initial notification; final within one month after the intermediate/latest update; 4h from classification for late classification; weekend extension available generally but **not** to credit institutions | ✅ | Commission Delegated Regulation (EU) 2025/301, Art. 5(1)–(5) | P-m | 18 Dec 2026 |
| 24 | DORA software-delivery metrics: five metrics; MTTR renamed and redefined as "failed deployment recovery time" in 2023 because prior definitions "did not distinguish between a failure initiated by a software change and a failure caused by external factors, such as a data center outage"; deployment rework rate added in 2024 | ✅ | dora.dev, "A history of DORA's software delivery metrics" (2 Jan 2026) | P | 18 Dec 2026 |
| 25 | DORA's guide warns against "setting metrics as a goal", names Goodhart's law, warns against "one metric to rule them all", and recommends metrics "with a healthy amount of tension between them" | ✅ | dora.dev metrics guide (last updated 5 Jan 2026) | P | 18 Dec 2026 |
| 26 | Opsgenie: end of sale 4 June 2025; existing customers continue until **15 December 2027**, after which the product is shut down and unmoved data deleted; capabilities moving to Jira Service Management | ✅ | atlassian.com/software/opsgenie FAQ | V | 18 Dec 2026 |
| 27 | Statuspage is positioned as "the communication piece of your incident management process", tracking states from "investigating" through "resolved", with audience-specific pages | ✅ | atlassian.com/software/statuspage | V | 18 Dec 2026 |
| 28 | PagerDuty publishes its incident-response guide as a "cut-down version" of internal documentation, and its index lists Incident Commander, Deputy, Scribe, SME, Customer Liaison and Internal Liaison training | ✅ | response.pagerduty.com (index) | P (vendor's own) | 18 Dec 2026 |
| 29 | The four-hour clock runs from **detection** | ❌ rejected | Art. 5(1)(1) of Reg. (EU) 2025/301: four hours from *classification*, capped at 24 hours from *awareness* | P-m | 18 Dec 2026 |
| 30 | A weekend bank-holiday extension to the next working day is available to banks | ❌ rejected | Reg. (EU) 2025/301, Art. 5(5): paragraph 4 "shall not apply … by credit institutions" | P-m | 18 Dec 2026 |
| 31 | ITIL 4's incident-management purpose and severity-ladder shape | ⚠ deferred | Owned by [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) §3.1; not re-verified in this pass | T-sibling | 18 Dec 2026 |
| 32 | DORA Art. 18(1) classification criteria text | ⚠ not read | Cited by the RTS as its legal basis (2024/1772, Art. 1); I read the RTS, not Art. 18 | — | 18 Dec 2026 |
| 33 | Any statistic on how often incidents are change-caused, how much downtime costs, or the share of cost in the first 15 minutes | ⚠ none used | No primary source found; **deliberately excluded** (see §16) | — | 18 Dec 2026 |

**The highest-risk fact classes in this pass, and how they were handled.** (1) **Regulatory time limits** — the single most likely claim to be misquoted, which is why the four-hour clock is stated with both its start (classification) and its cap (24 hours from awareness), and why the weekend extension is stated with its carve-out for credit institutions. (2) **Metric definitions** — why §11 quotes the definitional change rather than an "industry average MTTR". (3) **Vendor lifecycle claims** — why the Opsgenie dates are attributed to the vendor's own FAQ and marked V. (4) **Canon quotations** — why every quoted phrase was taken from the extracted page on the date recorded, and why the PagerDuty sequence is described as "one incident, published as an example" rather than as a statistic.

## 16. What Could Not Be Verified

Stated plainly, because a negative finding is a finding:

- **Any dataset measuring where incident cost accrues.** No source was found for the claim that most of the cost is paid in the first fifteen minutes, nor for a cost curve by phase. §1.4, §13.8 and §14.7 say so; the thesis's headline is a **bet**, and the guide says "bet" rather than citing a number.
- **Any statistic on how often incidents are caused by change, or what an hour of downtime costs.** Targeted searches produced no primary source with a stated method or sample. Every such figure I encountered was a vendor or consultancy claim without a denominator, so **none is used anywhere in this guide**.
- **An industry benchmark for MTTD, MTTR or declaration latency.** None found. §11 offers proposals and says explicitly that they are not benchmarks.
- **DORA Article 18 as text.** I read Art. 19 and both delegated regulations, which is enough to state the reporting structure, the thresholds and the time limits — but the classification *criteria* in Art. 18(1) were read only through the RTS's references to them.
- **EUR-Lex as a direct source.** EUR-Lex refused automated extraction on 18 December 2026 (all engines failed), exactly as the sibling chaos guide recorded on 17 September 2026. Every DORA provision here was read on a full-text mirror that states the authentic text is the *Official Journal* version. Read it on EUR-Lex in a browser before relying on it.
- **PagerDuty's role definitions.** The incident-response guide's index is live and lists the roles ✅, but the sub-pages now return 404 with a notice that the documentation has moved to a new host. The role descriptions in §6.1 are therefore the canonical SRE/ICS roles plus the *existence* of PagerDuty's extra seats — not PagerDuty's own definitions. The seat descriptions in §6.1 are this guide's.
- **The date of Cook's *How Complex Systems Fail*.** The site carries the 18 observations and citation links but no publication date in the extracted text; the 1998 date is a common citation, and I have left it unverified rather than repeat it.
- **The treatment of "an update with no new information is still an update".** No source states the rule as a rule. §7.3 derives it from the SRE Workbook's claim about how silence is interpreted ✅; the rule itself is my formulation.
- **The span-of-control arithmetic for a 20-person bridge.** The 1:5 guideline is FEMA's ✅; the application to a software bridge (five sub-leads, a decision channel and a broadcast channel) is mine and untested.
- **Whether the 1:5 guideline has any empirical basis in software incident response.** No study found; it is emergency-management doctrine that Google's practice adapted ✅, not a finding about engineering teams.
- **Google's "we were able to reduce our mean time to recovery" claim.** No baseline, period or method is given in the chapter ✅ quoted. It is recorded here as a self-reported claim, not as evidence.
- **Any evaluation of incident-management training's effect on outcomes.** None found. "Declare early and often" ✅ is a practice recommendation, not a measured intervention.
- **A count of industry postmortem action completion rates.** None found; §12.5's detectors are proposed, not benchmarked.
- **ServiceNow and PagerDuty product pages.** Attempted for this pass; the ServiceNow incident-management page failed extraction and PagerDuty's incident-response product URL returned 404. No product capability claim in this guide rests on either.
- **The Atlassian Opsgenie dates as of a later date.** The 15 December 2027 end-of-support date is as published on the vendor's FAQ on 18 December 2026; vendor roadmaps move.

## 17. Glossary, Cross-References, and The Close

### 17.1 Glossary

| Term | Meaning in this guide |
| --- | --- |
| **Incident** | An event that has been *declared* and is being responded to under the ladder. A response state, not a fact about the world (§2.1) |
| **Declare** | The act of an authorised person placing an event on the ladder and opening the response structure |
| **Escalate** | Move up the ladder, or call in a role. Cheap, expected, not a failure |
| **Regrade** | Move a declared incident down (or up), in writing, with a named approver (§5.4) |
| **Incident Commander (IC)** | The seat that holds the state and assigns roles; "*de facto*" holds every seat not delegated |
| **Operations Lead (OL)** | The seat that applies changes to the system; in the canon, the only group modifying production during an incident |
| **Communications Lead (CL)** | The seat that owns the words: cadence, status page, stakeholder updates, and the client notice |
| **Scribe** | The seat that owns the timeline: decisions, times, actions, owners |
| **SME** | Subject-matter expert: a knowledge seat, not a command seat and not a spokesperson |
| **Pre-authorised list** | The short list of reversible mitigations any on-call may take without asking (§3.7, §8.2) |
| **Classification candidate** | The field on the declaration form that flags a possible regulatory-classification question, independent of the internal rung (§5.1) |
| **Classification owner** | The named role that makes the regulatory classification on a written calculation, and owns the filing clock |
| **Reporting clock** | The time limits for the initial notification, intermediate report and final report once an incident is classified major (§14.3) |
| **MTTD / MTTR / FDRT** | Mean time to detect (undefined start); mean time to recover/restore (definition drift); DORA's *failed deployment recovery time*, which replaced MTTR in its metric set in 2023 (§11.3) |
| **Change failure rate** | DORA's definition: "the ratio of deployments that require immediate intervention following a deployment" (§11.1) |
| **Action graveyard** | The measurable backlog of postmortem actions that were never closed, and the detectors for it (§12.5) |
| **Contributing factors** | The multiple conditions that made a trigger sufficient; replaces "the root cause" (§12.3) |
| **Blameless** | A practice: contributing causes without indicting a person, names used for ownership not causes, a policy rather than a tone (§12.1) |
| **Runbook / playbook** | An ordered procedure for a known symptom / the decision structure for the unknown (§9.1) |
| **DRI** | Directly Responsible Individual — a management concept owned by the management sibling; on a bridge it is not a seat (§6.4) |
| **Major ICT-related incident** | The regulatory classification under the regime owned by the banking sibling (§5.1, §14.3) |

### 17.2 Cross-References

**Siblings, same folder (plain filenames):**

- [operational_support_frameworks_guide.md](operational_support_frameworks_guide.md) — **the ITIL 4 and support-model owner.** Its §3.1 is the incident-management practice (purpose, severity-ladder shape, the bridge, the ticket lifecycle); §3.2 problem management and the RCA technique catalogue; §3.3 change enablement; §4 the L1/L2/L3 tiering. This guide assumes all of it and rewrites none of it.
- [sre_in_the_ai_age_guide.md](sre_in_the_ai_age_guide.md) — **the AI-and-SRE owner.** §3 measurement, §4 error budget, §5 toil, §6 on-call, §7 the postmortem. This guide's §11 and §12 are the human decision structure that sits underneath those.
- [chaos_engineering_guide.md](chaos_engineering_guide.md) — deliberate fault injection and game days; used here only for the rehearsal of roles and runbooks (§6.1, §9.4).
- [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) — the availability mathematics, the SLO/error-budget machinery (§2.3), the deployment strategies and mitigation mechanisms (§3), the resilience patterns (§8).
- [openshift_workload_availability_guide.md](openshift_workload_availability_guide.md) — the platform layer where a failover or a pod-drain is actually executed.

**Banking (`../banking/`):**

- [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) — **the regulatory owner:** BCP, DR, crisis management, impact tolerances and the regimes (DORA, MAS, PRA/FCA, BCBS). §14's clock is a mechanic from that regime; the regime is here.
- [../banking/payment_rails_guide.md](../banking/payment_rails_guide.md), [../banking/payments_hub_guide.md](../banking/payments_hub_guide.md), [../banking/nets_singapore_guide.md](../banking/nets_singapore_guide.md), [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md), [../banking/ibps_payment_connect_guide.md](../banking/ibps_payment_connect_guide.md) — the payment estates an incident like §14's would run on.

**Management (`../management/`):**

- [../management/directly_responsible_individual_guide.md](../management/directly_responsible_individual_guide.md) — DRI as a management concept; §6.4 is the bridge-only view.

**Primary sources cited:** sre.google — *SRE Book* chs. 6, 13, 14, 15, 29 and *SRE Workbook* chs. 5, 9, 10, plus the *Incident Management Guide* (all extracted 18 Dec 2026); FEMA *NIMS* components page and IS-0700.b lesson 3 (18 Dec 2026); how.complexsystems.fail (18 Dec 2026); NIST SP 800-61 Rev. 3 publication record, 25 Apr 2025 (18 Dec 2026); Regulation (EU) 2022/2554 Art. 19; Commission Delegated Regulation (EU) 2024/1772 Art. 9; Commission Delegated Regulation (EU) 2025/301 Art. 5 (all three read via a full-text mirror on 18 Dec 2026, EUR-Lex having blocked extraction); dora.dev metrics guide and metrics history (18 Dec 2026); response.pagerduty.com (18 Dec 2026); atlassian.com Statuspage and Opsgenie pages (18 Dec 2026).

**Further reading, in the order I would read it:** the *SRE Workbook*'s Incident Response chapter (the three Cs and the roles, in about forty lines of prose); the *SRE Book*'s Managing Incidents chapter (the unmanaged incident, which is the most useful page in the canon for persuading a manager); Cook's *How Complex Systems Fail* (eighteen observations, one page, and the best argument against "root cause" ever written); then your own last three postmortems, with §12.5's six detectors applied to them. The last is the one that will change something.

### 17.3 The Close

The argument of this guide is narrow, and it is worth restating without the hedges: **the first fifteen minutes of an incident are decided before the incident.** They are decided by whether one person held the right to declare without asking, by whether a list of reversible mitigations had been pre-approved, by whether the channel existed and the template was written, and by whether the monitoring reported the customer's experience or the system's internals. Everything else in incident management — the seats, the cadence, the postmortem, the metrics — is downstream of those four decisions, and most of it is the machinery that makes the four survive a large organisation without being quietly dropped.

Three conclusions I would defend, and one I would not.

**First, the load-bearing artefacts are short and boring.** A one-page pre-authorised list. A single declaration right. A template with `next update` in it. A classification calculation recorded even when it says "below threshold". These are the things that change a Saturday night, and they are the things that get cut from a programme in favour of a tool purchase, because they cannot be demonstrated on a slide.

**Second, in a bank the incident record is a filing.** Under the regime cited in §14, the final report is due when the root-cause analysis is complete and the actual figures are available ✅, the intermediate report is the channel for a changed status ✅, and the client notice runs from awareness ✅. That makes the scribe's timestamps, the classification time and the postmortem's figures part of a regulated record — which is an argument for the discipline that has nothing to do with engineering pride, and is, in my experience, the argument that gets it funded.

**Third, the ceremony is the part I would hold loosely.** A five-rung ladder, a regrade process with an approver, a six-audience cadence: these pay for themselves in a large organisation and are dead weight in a team of four. §13.7's small-org case is not an edge case; it is what most teams inside a large bank actually are, and a group standard written for a thirty-person bridge is a standard that a four-person team will either ignore or drown in.

**What I would not defend is the headline.** That most of the cost is paid in the first fifteen minutes is a bet, not a finding. I could not verify it, no dataset I found measures it, and the strongest examples in this guide are published by the organisations that practise the method. A reader who takes everything above and asks "show me the cost curve" is asking the right question, and §1.4 says the question is open. The practices are cheap enough to adopt while the question is open; that is not the same as proving they are where the leverage is, and the difference is the difference between a discipline and a belief.

*— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore. Decided in advance, or paid for in the first fifteen minutes.*
