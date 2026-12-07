# Modern Cyber Defence Methodologies: A Catalogue Is Not a Strategy

**The Decoder and the Measured Inversion; the Three-Way Distinction Between a Catalogue, a Framework and a Methodology; Five Models and the Blind Spot Each One Cannot See (the Kill Chain, ATT&CK, Defence in Depth, Zero Trust, Assume Breach); Detection Engineering as a Discipline With Owners, Versioning and Tests; Threat Hunting as Falsification and the Triage Masquerade That Replaces It; Purple Teaming and Why Findings Do Not Become Rules; Resilience as Architecture Rather Than Tooling; the SOC Operating Model and Its Economics; the Metrics That Lie (Heatmaps, Coverage Percentages, MTTD, MTTR) and the Goodhart Problem Inside Each; Depth Versus Breadth and Where the Money Actually Goes; the Regulatory Overlay and the Risk Acceptance as the Only Honest Artefact; Six Failure Modes; the Cymbal Bank Worked Example; the Claims Audit; and What Could Not Be Verified - the Final Word: A Catalogue Tells You What an Adversary Can Do, a Methodology Tells You What You Will Do**

> **Author:** Jack Liu Shurui, Solution Architect
> **Series:** Technology Guides
> **Audience:** Security architects, detection engineering leads, SOC managers, red and purple team staff, and the risk and technology-governance people who have to decide which of the two hundred things on the coverage slide will actually be built - the people who own the detection rather than the diagram.
> **Repo:** https://github.com/jackliusr/research
> **Primary Sources (read this pass, 7 December 2026):** attack.mitre.org for the ATT&CK homepage, which describes itself as "a globally-accessible knowledge base of adversary tactics and techniques based on real-world observations" and as "a foundation for the development of specific threat models and methodologies" ✅ - a vendor saying in its own words that it is the input to a methodology and not one; the same site's Enterprise matrix, which on the day of reading presented **15 tactic columns** with their identifiers ✅; and attack.mitre.org/tactics/TA0005/, which on the same day presented **TA0005 titled "Stealth"**, created 17 October 2018, last modified 12 May 2026, ATT&CK version **v20**, with **Defense Impairment (TA0112)** now a separate tactic column ✅ - the dated, checkable demonstration that the catalogue moves; lockheedmartin.com for the white paper *Intelligence-Driven Computer Network Defense Informed by Analysis of Adversary Campaigns and Intrusion Kill Chains* (Hutchins, Cloppert, Amin), which defines the intrusion kill chain as "reconnaissance, weaponization, delivery, exploitation, installation, command and control (C2), and actions on objectives" ✅ and observes that conventional tools "focus on the vulnerability component of risk, and traditional incident response methodology presupposes a successful intrusion" ✅ (the paper's **2011** publication year is widely cited but was not printed in the extractable text ⚠); the same company's Cyber Kill Chain page, which states the framework is "part of the Intelligence Driven Defense model" and that the seven steps "identify what the adversaries must complete in order to achieve their objective" ✅; nist.gov/cyberframework for **CSF 2.0**, document **NIST CSWP 29**, DOI **10.6028/NIST.CSWP.29** ✅; csrc.nist.gov for **NIST SP 800-207, Zero Trust Architecture**, published **August 2020**, DOI **10.6028/NIST.SP.800-207**, whose abstract states that zero trust "assumes there is no implicit trust granted to assets or user accounts based solely on their physical or network location" ✅; and github.com/SigmaHQ/sigma, which describes Sigma as "a generic and open signature format that allows you to describe relevant log events in a straightforward manner" ✅.
> **Last Updated:** December 2026

*The operating companion to the governance guide: what an organisation actually does when it decides what to defend, how it detects, and how it knows whether either worked. The subject is not any tool and not any framework. It is the chain of decisions between a taxonomy of adversary behaviour and a rule that fires on a console at three in the morning with somebody accountable for what happens next. The guide covers the vocabulary that this field uses loosely and then argues about; the distinction between a catalogue, a framework and a methodology and why only the third can be wrong in a way that costs money; five defensive models and the blind spot built into each; detection engineering as versioned, owned, tested code; threat hunting as a falsifiable hypothesis rather than a renamed alert queue; purple teaming as a loop that must end in a rule diff; the shift from prevention to containment and why resilience is bought with architecture; the SOC's economics and the structural reason its cheapest tier burns out; the specific metrics - heatmaps, coverage percentages, mean time to detect, mean time to contain - that can be improved without improving defence; the depth-versus-breadth trade; the regulatory overlay and the risk acceptance as the only artefact that turns a bet into a decision; six failure modes; a worked example at Cymbal Bank; a claims audit; and an honest ledger of what this pass could not verify. It is deliberately short on product names and long on the part everybody skips: naming what you decided not to protect.*

**Series / boundary:** this guide is the **operating discipline**, and the division of labour is stated once, here, and honoured in every section that follows.

[Cybersecurity Governance Frameworks](cybersecurity_governance_frameworks_guide.md) is the **governing companion** and the parent discipline - 1,025 lines on what each framework is for, the crosswalk and where it loses information, the policy hierarchy, risk appetite, first line versus second line, what a board can govern, control libraries and evidence, regulatory obligation mapping, KRIs, and framework drift. This guide cites it and does not repeat it: when a question is "who signs this" or "which obligation does this satisfy", that guide is the answer and this one is silent.

[Cybersecurity](cybersecurity_guide.md) (670 lines) is the **survey** - threat landscape, security operations, offensive security, organisation, the frameworks map, the domains map. It is breadth. This guide is the argument about one band of that breadth. [Threat Modeling](threat_modeling_guide.md) owns **design-time** reasoning about what can go wrong in a system before it is built; this guide owns the run-time question of what you do about it afterwards, and the two meet only at the point where a threat model produces a detection requirement. [Zero Trust Network Architecture](zero_trust_network_architecture_guide.md) and [Beyond Zero](beyond_zero_enterprise_security_guide.md) own **zero trust architecture** - the reference designs, the policy engine and policy administrator, the segmentation patterns; this guide treats zero trust as one of five models with a blind spot and does not re-derive the architecture. [AI Red Teaming](ai_llm/ai_red_teaming_guide.md) owns **adversarial testing of AI systems**; this guide uses the red team as a role in a loop and says nothing about model attack surfaces. [SecOps](secops_guide.md) (551 lines) owns **the operating stack** - SIEM, EDR, SOAR, MDR, threat intelligence, vulnerability management, the tier anatomy in its section 2, and the metric definitions in its section 8. That distinction matters and is worth stating flatly: **secops_guide.md describes the stack and the metric family; this guide argues about what those metrics fail to measure, and why the discipline is not the tooling.** Where this guide needs tier anatomy it cross-references secops section 2 rather than inventing a second org chart.

**Scope note on verification.** Every fact below carries a mark and, where it matters, a date. ✅ means verified this pass at a primary source, which for the purposes of this guide means the issuing body's own page, the paper's own text, or the repository's own file system. ⚠ means plausible, widely documented, and **not** primary-verified in this pass. ❌ means contradicted by something read. The marks are not decoration: a guide about measurement that blurs its own measurements has destroyed its subject.

This guide states **no invented statistic of any kind**. No breach percentage, no mean-time-to-detect figure, no mean-time-to-recover figure, no dwell time, no cost of breach, no cost per incident, no vendor efficacy or false-positive rate, no "X per cent of organisations". Where a number would make a paragraph more persuasive, the paragraph says the number is not quoted here and why. The only numbers in the file are the repository measurements in section 1.3, dates, ATT&CK identifiers, and counts of things actually read (seven kill chain phases, fifteen tactic columns, four unowned rules). There is exactly **one institution** in any worked example - **Cymbal Bank**, fictional and illustrative - and no real bank, no vendor ranking and no product evaluation appears anywhere. No model is called correct: a guide that ends "use zero trust" has failed the brief, because the whole point is that every model is a bet with a blind spot and the job is to know which bet you made.

### Reading paths

- **Security architects and heads of security engineering** - section 1 (decoder and inversion), section 2 (the three-way distinction), section 3 (models and blind spots), section 7 (resilience as architecture), section 10 (depth versus breadth), section 13 (the worked example).
- **Detection engineers and SOC leads** - section 4 (detection engineering), section 5 (hunting versus triage), section 6 (the purple loop), section 8 (SOC economics), section 9 (the metrics).
- **CISOs and technology risk** - section 1, section 3, section 9, section 10, section 11 (regulatory overlay and risk acceptance), section 12 (failure modes).
- **Red and purple team staff** - section 3, section 6, section 9, section 12, section 14 (what the claims audit says about argument quality).
- **Auditors, assurance and model-validation staff** - section 9 (why the metrics do not evidence what they claim), section 11 (the risk acceptance as artefact), section 14, section 15.
- **General readers** - section 1, section 2, section 13, section 16.

---

## Table of Contents

1. [The Overview, the Decoder, the Measured Inversion and the Thesis](#1-the-overview-the-decoder-the-measured-inversion-and-the-thesis)
2. [Catalogue, Framework, Methodology: The Three-Way Distinction](#2-catalogue-framework-methodology-the-three-way-distinction)
3. [The Models and What Each Cannot See](#3-the-models-and-what-each-cannot-see)
4. [Detection Engineering as a Discipline](#4-detection-engineering-as-a-discipline)
5. [Threat Hunting: Hypothesis, Falsification, and the Triage Masquerade](#5-threat-hunting-hypothesis-falsification-and-the-triage-masquerade)
6. [Purple Teaming: The Loop, and Why Findings Do Not Become Rules](#6-purple-teaming-the-loop-and-why-findings-do-not-become-rules)
7. [From Prevention to Containment: Resilience Is Bought With Architecture](#7-from-prevention-to-containment-resilience-is-bought-with-architecture)
8. [The SOC Operating Model and Its Economics](#8-the-soc-operating-model-and-its-economics)
9. [Metrics That Lie](#9-metrics-that-lie)
10. [The Cost Argument: Depth Versus Breadth](#10-the-cost-argument-depth-versus-breadth)
11. [The Regulatory Overlay, Briefly](#11-the-regulatory-overlay-briefly)
12. [The Failure Modes](#12-the-failure-modes)
13. [The Cymbal Bank Worked Example](#13-the-cymbal-bank-worked-example)
14. [The Claims Audit](#14-the-claims-audit)
15. [What Could Not Be Verified](#15-what-could-not-be-verified)
16. [The Glossary, the Cross-References and the Closing Summary](#16-the-glossary-the-cross-references-and-the-closing-summary)

---

## 1. The Overview, the Decoder, the Measured Inversion and the Thesis

### 1.1 What This Guide Is, and Why It Exists Now

A cyber defence methodology is a set of decisions under constraint: which assets matter more than others, which failure you are betting against, which failure you are accepting, who is woken up when a rule fires, and what they are authorised to do at that hour. Almost nothing written about cyber defence is about that. Almost everything is about a catalogue.

This guide exists because of a measurement, taken over this repository on 7 December 2026, and because the measurement is embarrassing in a specific and useful way. The repository is not a security repository. It is a general technology and finance research library of several hundred guides, and it mentions the adversary taxonomy in **217 files** while discussing the defensive discipline in three or four. It cites ATT&CK 2,711 times and the kill chain four times in total. There is more written here about what attackers do than about what defenders should do, by two orders of magnitude, in a corpus that contains a guide to CephFS alternatives and a guide to air traffic management.

That imbalance is not unique to this repository. It is a fair sample of how the field writes, because a catalogue is easy to produce, easy to illustrate, and easy to sell, while a methodology requires somebody to name what they are not going to defend. This guide is the correction, in one file, with the measurement printed rather than asserted.

### 1.2 The Decoder - Eleven Terms This Guide Will Not Use Loosely

The vocabulary of this field is worse than overloaded; several of its central terms are used to mean the opposite of what they mean here. The decoder fixes the sense in which each term is used for the rest of the file. Section 16 carries the full glossary.

| Term | What it means here | The trap it invites |
|---|---|---|
| **Catalogue** | An enumeration of things that exist or can occur, organised for lookup. It answers "what is there?" and nothing else | Treating enumeration as prioritisation. A complete list of everything an adversary can do is a complete list of what you have not defended |
| **Framework** | A structured set of outcomes or objectives that lets an organisation organise and assess its posture. It answers "what should be true?" and stops there | Assuming an organised set of outcomes chooses between them. A framework that ranks nothing has not spent your budget for you |
| **Methodology** | A set of decisions, resourced and owned, about what will be done, by whom, at what cost, and what will deliberately not be done | Calling a document a methodology. A methodology has a budget line and a name attached, or it is a preference |
| **Kill chain** | A stage model of an intrusion - seven phases from reconnaissance to actions on objectives - used to reason about where an intrusion can be interrupted | Reading it as a description of how intrusions actually proceed. It is a model of what an adversary must accomplish, not a trace of what one did |
| **ATT&CK** | A knowledge base of adversary tactics and techniques observed in the wild, organised by tactic, with identifiers, used as a common labelling scheme | Using it as a defence plan. It labels behaviour; it does not tell you which behaviour matters in your estate |
| **Detection engineering** | The discipline of building, versioning, testing, owning and retiring the logic that turns telemetry into an alert | Treating rule-writing as a side task of the analyst who happened to notice something |
| **Threat hunting** | A hypothesis-driven search through data for activity that no existing detection covers, structured so that it can fail | Renaming alert triage. If it started from an alert, it is triage |
| **Purple team** | The collaborative loop in which offensive action and defensive detection are run against each other so that the finding becomes a rule | A workshop. A purple team that produces a report and no rule has produced a document |
| **Defence in depth** | The arrangement of independent controls so that the failure of one does not imply the failure of the next | Counting layers. Layers that share a vendor, an identity provider or an administrator are one layer wearing several hats |
| **Assume breach** | A design stance that treats the estate as already containing an adversary, and spends accordingly on detection, containment and blast-radius reduction | Using it as a slogan while funding only prevention, which is the opposite of the stance |
| **MTTD / MTTR** | Mean time to detect and mean time to respond or recover: averages of elapsed time across incidents, from some defined start to some defined end | Quoting the mean with no distribution and no definition of the start. Both are trivially improvable by moving the clock |

Three further terms recur and are fixed once: **telemetry** (the raw recorded events a detection reads, as distinct from the alert it produces), **artefact** (a document, a slide, a heatmap or a percentage that describes defence rather than performing it), and **coverage** (the claim that some behaviour would be detected, which is a claim about a mapping until a rule fires on a real attempt).

### 1.3 The Measured Inversion

These counts were taken by the parent of this writing pass on 7 December 2026 over `/home/ubuntu/research`, case-insensitive, across `*.md`, whole repository. They are string matches, not judgements, and the caveat below matters as much as the table.

| Topic | Files matching |
|---|---|
| bare `ATT&CK` | **217** (2,711 total mentions) |
| `zero trust` | 29 |
| `defence in depth` / `defense in depth` | 16 |
| `NIST CSF` / `cybersecurity framework` | 10 |
| literal string `MITRE ATT&CK` | 8 |
| `cyber defence` / `cyber defense` | 6 |
| `threat hunting` | 4 |
| `purple team` | 4 |
| `detection engineering` | 4 |
| `kill chain` | 3 |
| `honeypot` / `deception technolog` | 2 |

The density is concentrated where the taxonomy is used as a labelling scheme rather than as a basis for a decision:

| File | ATT&CK mentions |
|---|---|
| technology/adversarial_ml_attacks_guide.md | 231 |
| technology/csrf_guide.md | 136 |
| technology/llm_development_risks_security_guide.md | 103 |
| banking/mitigant_guide.md | 94 |
| technology/ai_llm/ai_red_teaming_guide.md | 83 |

And the kill chain - the one model in this guide that is explicitly about interruption rather than enumeration - lives in exactly **three** files, none of which is a defence guide: `technology/c4isr_guide.md` (2 mentions), `technology/scada_guide.md` (1), `technology/threat_modeling_guide.md` (1). The seven-phase model whose entire purpose is to tell a defender where to break an intrusion appears in a command-and-control guide, an industrial control guide, and a design-time threat modelling guide, and in no operational defence guide at all. That is the inversion in one sentence.

**The caveat, stated before anyone else states it.** These are crude counts and crude counts mislead in both directions. `cyber` and `security` are broad false friends: a naive search for security material also hits `technology/secure_red_hat_openshift_guide.md`, which is a product guide, and `technology/singapore_security_clearance_guide.md`, which is about personnel clearance and has nothing to do with this subject. The literal-phrase count understates adoption badly - 8 files contain the string "MITRE ATT&CK" while 217 contain "ATT&CK", because authors write the short form - so the phrase count is a floor, not a measure. The counts above are of the defence-methodology sense only, filtered by reading the matches. They support one conclusion and no other: **the repository, like the field, writes far more about the adversary than about the defence.** They do not measure quality, and a file that mentions ATT&CK 231 times may be a better guide than one that mentions it twice.

### 1.4 The Thesis

> **Modern cyber defence is not a set of tools but a set of bets about which layer will fail first - and the artefacts people cite most, ATT&CK above all, are catalogues rather than strategies. A catalogue tells you what an adversary can do. A methodology tells you what you will do when they do it, and - the part nobody writes down - what you have decided not to protect. Every defence posture contains an explicit or implicit decision to accept risk somewhere, and a methodology that cannot name where it accepted risk is decoration.**

Four claims sit inside that paragraph and each is argued in a named place. *A set of bets about which layer will fail first* is section 3, which takes five models and states what each one cannot see, because a bet you cannot describe the downside of is not a bet, it is a habit. *Catalogues rather than strategies* is section 2, which separates the three artefact types and shows that only the third can be wrong in a way that costs money. *What you will do when they do it* is sections 4 through 8, which is where detection, hunting, purple teaming, containment and the SOC's economics live. *What you have decided not to protect* is sections 9 through 13, which is where measurement, budget, regulation and the worked example show what happens when the acceptance stays unwritten.

The last clause carries the sting. Decoration is not a metaphor. A heatmap with every cell coloured is a decorative object; it hangs on a wall, it is admired in a quarterly meeting, and it changes no decision. The test for decoration is not aesthetic. It is whether the artefact names a thing you are not doing.

### 1.5 The Boundary, Restated as a Rule

The division of labour in the front matter is not etiquette, it is a rule this guide follows in every section. The governance guide owns obligation, ownership and evidence. The survey owns breadth. The threat modelling guide owns design time. The zero trust guides own the architecture. The secops guide owns the stack and the metric family. This guide owns one thing: **the conversion of a catalogue and a framework into resourced decisions about detection, containment, and accepted risk, and the reasons those decisions are usually not made.**

Where that boundary is crossed, it is crossed by citation and marked as such. Section 8 argues about SOC tiering and cross-references secops section 2 for the tier anatomy rather than inventing a second one. Section 11 names MAS TRM, FSM-N05 and DORA without re-deriving their obligations, because the governance guide has already mapped them. The rule is simple: if a reader could get the material from a neighbouring guide, this guide points and moves on.

---
## 2. Catalogue, Framework, Methodology: The Three-Way Distinction

### 2.1 The Distinction, and Why It Is Not Semantic

Three artefact types get called "frameworks" in ordinary security conversation, and the confusion is expensive because each one carries a different kind of authority and a different failure mode.

A **catalogue enumerates**. It is an organised list of things that exist or can occur: techniques, tactics, malware families, vulnerabilities, indicators. Its virtue is completeness and its grammar is the lookup - given a behaviour, what is it called, what is its identifier, what does the literature say about it. ATT&CK is a catalogue (checkmark - attack.mitre.org, read 2026-12-07). So is CVE, so is the MITRE software and group inventory, so is any indicator feed. A catalogue is at its best when you already know what you are looking for and need the name.

A **framework organises**. It takes a domain and arranges its concerns into a structure that lets an organisation describe and assess itself: functions, categories, outcomes. Its grammar is the assessment - against this arrangement, where are we weak? NIST CSF 2.0 is a framework (checkmark for version and document number - nist.gov/cyberframework, read 2026-12-07: CSF 2.0, NIST CSWP 29, DOI 10.6028/NIST.CSWP.29). It organises outcomes under six functions - Govern, Identify, Protect, Detect, Respond and Recover - with Govern new in the 2.0 revision and the document released on 26 February 2024 (warning mark for the six-function structure and the release date: both are carried on this repository's governance ledger, verified 2026-11-29; the nist.gov page read this pass presents CSF 2.0 and its profiles but records neither in its extractable text, so both are cross-references rather than primary reads). A framework is at its best when an organisation needs a shared vocabulary for posture across functions that do not otherwise talk to each other. It is a real achievement to have one.

A **methodology converts both into decisions under constraint**. It takes the enumeration and the arrangement and answers the questions neither can answer: what will we do first, what will we not do, who owns it, what does it cost, and how would we know it failed? Its grammar is the decision - given two defensible options and one budget, which one, and who signed.

The distinction matters because the three carry different authority. A catalogue carries the authority of completeness, which is real for labelling and worthless for prioritisation. A framework carries the authority of consensus, which is real for legitimacy and worthless for allocation. Only a methodology carries the authority of a commitment, and only a commitment can be broken.

### 2.2 The Same Sentence, Three Ways

Take one sentence that appears in almost every security strategy document ever written: *we should improve our detection*.

As a **catalogue statement** it reads: "we should improve our detection coverage across ATT&CK techniques." This is unfalsifiable and free. It cannot be wrong, because no technique set is named, no threshold is set and no resource is committed. It is also, in the ordinary sense, true - everyone should improve detection. A statement that no evidence could contradict is not a plan.

As a **framework statement** it reads: "under CSF 2.0's Detect function we assess ourselves as partially implemented, and we intend to move to largely implemented." This is better: it has a reference point, it can be assessed, and an auditor can ask what changed. It is still not a decision, because the framework does not say which of the eleven things under Detect matters most, and "largely implemented" is a grade awarded by the assessed party. A framework statement can be wrong in the sense of being self-flattering, but it cannot be wrong in the sense of having spent money badly.

As a **methodology statement** it reads: "we will build three detections for credential-access behaviour on the privileged identity tier, owned by the detection engineering lead, tested against two positive and two negative fixtures each, reviewed quarterly; to fund it we are not building the eleventh SIEM dashboard and we are not extending log retention beyond ninety days; the residual risk is that a Kerberoasting attempt against the service-account estate would go undetected until quarter three, and that risk is accepted by the CISO with a review date." This statement can be **wrong**, and it can be wrong in a way that costs money and leaves a named person exposed. It commits resource, it names a refusal, it has an owner, and it can be falsified - a test injection in quarter three either fires or does not.

Only the third is a methodology. Only the third can fail.

### 2.3 The Four Properties a Catalogue Lacks

A methodology has four properties that no catalogue and no framework possesses, and the absence of any one of them is diagnostic.

**It allocates scarce resource.** A catalogue has no budget and a framework has no budget. A methodology says: this analyst, this quarter, this much engineering time, and therefore not that. Allocation is the point at which a document becomes a decision, and it is the point at which somebody can disagree with you in a way that matters.

**It names what it will not do.** This is the property that separates a methodology from an aspiration, and it is the one nobody writes down. Every real programme has a list of things it has decided not to defend, not because the list was chosen but because the budget ran out somewhere. A methodology writes the list down while there is still time to argue about it. A programme that cannot produce the list has not made the decision consciously; it has made it by exhaustion, which means the decision was made by the calendar rather than by a person.

**It has an owner.** Not a team, not a function, not "the SOC" - a name, attached to a specific commitment, who answers when it does not happen. Catalogues are owned by nobody, which is partly why they are so popular. Frameworks are owned by a committee, which is a way of being owned by everybody and therefore by nobody. This is the material the governance guide covers in its sections on first and second line and who signs a risk acceptance; it is cited here and not re-derived.

**It can be falsified.** A methodology makes a prediction of the form "if this behaviour occurs, this fires, and this person acts". A test injection can contradict that prediction. A catalogue makes no predictions. A framework makes predictions only at the level of assessment grades, which the assessor awards to itself.

### 2.4 Where ATT&CK Actually Sits

ATT&CK is the most cited artefact in this field and the most frequently mistaken for a strategy. Its own description settles the question. It is "a globally-accessible knowledge base of adversary tactics and techniques based on real-world observations", and it is offered as "a foundation for the development of specific threat models and methodologies" (checkmark - attack.mitre.org, read 2026-12-07).

Read the second quotation slowly. MITRE says it is a **foundation for** methodologies. A foundation is what you build on, not what you build. The vendor of the most important catalogue in the discipline has stated, in the first paragraph of its own homepage, that it is the input rather than the output. Every coverage slide that presents ATT&CK as the strategy is therefore not merely a simplification; it is a contradiction of the source it cites.

This does not diminish ATT&CK. A common labelling scheme across an industry is a genuine public good, and the discipline would be poorer without it - it is how a detection engineer in one bank and a red teamer in another can discuss the same behaviour without a shared incident. The problem is not the catalogue. The problem is that the catalogue is easier to complete than the methodology, so organisations complete the catalogue and believe they have done the work.

---

## 3. The Models and What Each Cannot See

### 3.1 The Rule for This Section

Five models dominate practice: the kill chain, ATT&CK, defence in depth, zero trust, and assume breach. Each is useful. Each is a **bet about which layer will fail first**, and a bet has a downside that its proponents do not advertise. This section states each model's blind spot in plain terms, because **adopting a model without knowing its blind spot is how coverage theatre starts** - the organisation acquires the model's vocabulary, applies it everywhere, and never notices the class of failure the model cannot represent.

No model here is declared correct. A reader looking for a recommendation will not find one, because the recommendation is conditional on the estate, the threat, the budget and the appetite, and this guide does not know four of those things about the reader's organisation.

### 3.2 The Kill Chain - Linear, and Weak on the Intrusion That Never Arrives

The intrusion kill chain defines seven phases: "reconnaissance, weaponization, delivery, exploitation, installation, command and control (C2), and actions on objectives" (checkmark, verbatim - Lockheed Martin white paper, read 2026-12-07). It is explicitly a model of what the adversary **must complete**, not a trace of what one did: the seven steps "identify what the adversaries must complete in order to achieve their objective" (checkmark - lockheedmartin.com cyber-kill-chain page, read 2026-12-07).

Its blind spots are three, and the first two are serious.

It is **linear and attacker-stage-centric**. Real intrusions loop: an adversary who fails at exploitation returns to reconnaissance, a ransomware operator who buys access skips the first three phases entirely, and an insider never delivers anything. A model built as a sequence cannot represent iteration without treating each loop as a new chain, which loses the fact that it is the same adversary.

It is **weak on the intrusion that was not an intrusion**. The most damaging cases in most estates involve no delivery at all, because the credentials were valid from the beginning - a service account in a configuration file, a contractor's session, a help-desk reset given to the wrong caller. The kill chain has phases for these only by stretching "exploitation" past its meaning.

And it **invites "break the chain" thinking**, which sounds rigorous and assumes something false: that you can hold every link. A defence posture organised around breaking the chain at any point implies that holding five of seven links is a success. In practice an adversary needs to pass each link once, while the defender must hold every link every time. The asymmetry is in the model's structure and it is not stated in the model.

### 3.3 ATT&CK - Technique-Centric, and Silent on What Matters Here

ATT&CK's strength is that it is a technique-level vocabulary, which makes it the best coverage-mapping instrument available. Its blind spot is that technique-level coverage is not the same as defence, and the gap between the two is where most coverage reporting lives.

ATT&CK is **silent on business impact**. A technique is a behaviour, not a consequence. "Data from Information Repositories" and "Exfiltration Over C2 Channel" may both be mapped and both be coloured green on a heatmap while one of them touches the payment switch and the other touches a wiki nobody reads. The catalogue cannot tell you which, because it does not know your estate.

It is **silent on ordering and likelihood**. Techniques are not ranked by how often they are used against an organisation like yours, by how cheap they are to execute, or by how much of your estate they would reach. The tactic columns are a rough ordering of an intrusion's progress, not a prioritisation of your work (checkmark for the columns and their count - attack.mitre.org Enterprise matrix, read 2026-12-07: fifteen tactic columns from Reconnaissance TA0043 to Impact TA0040).

And it is **a moving artefact**, which is the point section 3.4 makes with a date on it.

### 3.4 The v20 Problem - a Column Changed Under the Coverage Report

On 7 December 2026 the live Enterprise matrix presented **Stealth** as tactic **TA0005**, created 17 October 2018, last modified **12 May 2026**, in ATT&CK version **v20** (checkmark - attack.mitre.org/tactics/TA0005/, read 2026-12-07). Its own description of Stealth techniques is that they "reduce the likelihood of detection by blending in with legitimate activity or minimizing observable signals" without "modifying security controls or compromising collection and monitoring feeds". The techniques that **do** modify security controls are now a separate tactic column, **Defense Impairment (TA0112)** (checkmark - same read).

The consequence is not subtle. Material written before that date, and a great deal of material written since, describes TA0005 as **Defense Evasion** and describes the matrix as having fourteen tactic columns. A detection rule, a coverage report, a heatmap and a threat model mapped to TA0005 in March 2026 and one mapped to TA0005 in December 2026 are referring to **different sets of behaviour**. An organisation whose coverage of TA0005 slipped a little between two quarters has not necessarily regressed at all; it may have had the denominator changed underneath it by a third party, with no announcement to the people holding the number.

This is a dated, checkable demonstration of something the discipline keeps forgetting: **the catalogue is a moving target, and "covered" is a statement about a mapping that was true against one version of a document on one day.** A strategy does not get revised because a taxonomy's maintainers re-cut a column. A catalogue does, on its own schedule, in its own version numbering, for its own reasons - and the reader of this guide should note honestly that the *reason* for the change was not read this pass; only the dates and the resulting structure were (see section 15).

The practical guardrail is dull and effective: **record the ATT&CK version alongside every coverage number**, the way a financial statement records the accounting standard. A coverage figure without a version is a number without a unit.

### 3.5 Defence in Depth - Layer-Centric, and Blind to Correlated Failure

Defence in depth arranges controls in layers so that the failure of one does not imply the failure of the next: perimeter, network, endpoint, identity, application, data. It is the oldest idea in the field and the most intuitive to explain to a board.

Its blind spot is that **it assumes the layers are independent, and they usually are not**. Layers built from the same vendor share the same vulnerability disclosure calendar. Layers that authenticate through the same identity provider share the same compromise. Layers administered by the same three engineers share the same mistake, made three times, because it was the same person's habit. The honest consequence is uncomfortable and worth stating flatly: **defence in depth counts layers, not independent failure modes.** Six layers that fail together are one layer with six purchase orders.

This is not an argument against layering. It is an argument against using the layer count as a risk measure. The question that matters is not "how many layers" but "which failures would take out more than one layer at once", and that question is not answerable from an architecture diagram, because the shared dependency is usually organisational rather than technical.

### 3.6 Zero Trust - Identity-Centric, and Useless Against the Valid Session

Zero trust moves the decision point from the network perimeter to the request: authenticate and authorise the subject and the device before a session to a resource is established. NIST's formulation is exact about what it assumes: zero trust "assumes there is no implicit trust granted to assets or user accounts based solely on their physical or network location" and treats "authentication and authorization (both subject and device)" as "discrete functions performed before a session to an enterprise resource is established" (checkmark, verbatim - csrc.nist.gov SP 800-207, published August 2020, DOI 10.6028/NIST.SP.800-207, read 2026-12-07).

That is a strong idea and it is the correct response to a world where the network boundary has dissolved. Its blind spot is the case it was not designed for: **an endpoint the attacker already holds, with valid credentials**. Zero trust authenticates the request. A stolen session is an authentic request. A user who is phished for a token, or an endpoint with a live session cookie, satisfies every check the policy engine performs, because the checks are about the identity and the device and both of them are legitimately what they claim to be. The model's entire vocabulary - least privilege, micro-segmentation, policy decision point - has no word for "the request is genuine and the human behind it is not".

The corollary is that zero trust is at its weakest exactly where the modern estate concentrates its value: the workstation of a privileged user, holding live sessions to the systems that matter, with an identity provider that will happily issue more.

### 3.7 Assume Breach - Consequence-Centric, and It Assumes You Can See

Assume breach says: treat the estate as already compromised, and spend on detecting, containing and limiting the blast radius rather than on keeping the adversary out. It is the most honest of the five models, because it starts from the observation that prevention is probabilistic. It shifts budget toward detection and containment, which is where this guide's centre of gravity sits.

Its blind spot is that it **assumes you can reason about blast radius before you know what the breach is**. Blast radius is a property of a specific intrusion path through a specific estate; you cannot scope containment until you know what the adversary touched, and knowing what they touched is the detection problem the model has just finished deferring to. Assume breach tells you to prepare for the intrusion you cannot see, and gives you no method for seeing it.

It also **quietly accepts that prevention failed**, which is a defensible position and an indefensible one depending on what was given up to adopt it. An organisation that adopts assume breach as a slogan while continuing to fund only prevention has taken the model's name and none of its consequences - which is failure mode three in section 12, and one of the most common things this guide describes.

### 3.8 The Five Blind Spots in One Table

| Model | Centre of gravity | Its bet | What it cannot see |
|---|---|---|---|
| Kill chain | Attacker stages | That intrusion is a sequence you can interrupt | Insiders; the intrusion with no delivery; looping and bought access; that the defender must hold every link while the attacker needs one |
| ATT&CK | Techniques | That a shared vocabulary makes coverage measurable | Business impact; likelihood for *this* estate; its own version drift |
| Defence in depth | Layers | That independent layers fail independently | Correlated failure through shared vendor, identity provider or administrator |
| Zero trust | Identity and request | That authenticating the request is the same as trusting the requester | The valid session on a compromised endpoint; the human behind a genuine token |
| Assume breach | Consequence | That containment planning reduces harm | That blast radius requires detection to scope; that it presumes prevention already failed |

Read the table as a menu of things to be honest about, not a ranking. An estate needs several of these at once, and the point is that it needs to know which one it is currently relying on for which asset.

## 4. Detection Engineering as a Discipline

### 4.1 The Unit of Work Is the Rule, and the Rule Is Code

Most organisations do not have a detection engineering function. They have detection **activity**: an analyst notices something during an investigation, writes a query, saves it in a console with a title like "check for that thing again", and it runs forever. That is not engineering, and the difference is not snobbery - it is the difference between a thing that can be maintained and a thing that cannot.

Engineering implies five properties, and each of them is missing from the saved-query model. A rule has a **version** and a change history, so that when it starts firing wrongly at 2 a.m. somebody can see what changed. It has an **owner**, a named person who answers for its behaviour and its noise. It has **tests**, in the sense section 4.4 defines. It has a **declared data source**, so that the rule fails visibly rather than silently when that source is decommissioned. And it has a **lifecycle**, which means it is expected to be retired one day and the retirement is a deliberate act rather than an oversight.

The versioning point is worth a sentence more than it usually gets. Detection content is the only class of production code in most enterprises that is routinely deployed with no review, no test, no version control and no rollback, by people who would not accept those conditions for a change to a pricing table. That asymmetry is not because detection is unimportant; it is because detection lives in a console rather than a repository, and consoles do not have pull requests.

There is a partial remedy and it is worth naming, because it shows the shape of the problem without solving it. Sigma is "a generic and open signature format that allows you to describe relevant log events in a straightforward manner" (checkmark - github.com/SigmaHQ/sigma, read 2026-12-07), and its stated purpose is to give analysts "a structured form in which researchers or analysts can describe their once developed detection methods and make it shareable with others". A vendor-neutral rule format is a genuine advance: it makes content portable between platforms, reviewable as text, and diffable in a repository. But the format is the **container**. It says nothing about whether the logic is right, whether the data source still exists, or whether anybody reads the output. Portability is not ownership, and a well-formatted rule that nobody owns is detection debt with better syntax.

### 4.2 Precision, Recall and the Attention Budget

A detection has a precision and a recall. **Precision** is the share of its alerts that correspond to real activity of the kind it claims to detect; **recall** is the share of the real activity of that kind that it catches. These trade against each other, and no rule achieves both completely - the more narrowly a rule is written, the more precisely it fires and the more it misses.

The standard treatment stops there, and it is the wrong place to stop, because it treats the cost of an imprecise detection as the analyst time per alert. The real cost is structural, and it is best expressed as an **attention budget**.

An analyst has a fixed number of alerts they can genuinely examine in a shift. That number does not scale with the size of the detection library. It is the hardest constraint in the SOC, harder than the log budget and harder than the tooling budget, because it cannot be bought at short notice and it degrades under load. Every detection draws from it.

From that, one economic fact follows and it is the most important sentence in this section: **a detection that fires too often is worse than one that never fires, because it consumes the finite attention that every other detection depends on.** A silent rule costs nothing but the opportunity it represents. A noisy rule costs the analyst attention that would otherwise have gone to the one alert that mattered, and it does so every day, compounding. It also teaches the analyst, correctly, to ignore the queue - and that lesson is not reversible when the noisy rule is finally fixed.

The second consequence is that a detection's **value is marginal, not absolute**. What a new rule is worth is what it adds beyond the rules already firing, not what it would be worth in an empty estate. Two rules that fire on the same behaviour, one of which the analyst already triages and understands, are not twice the coverage; the second is duplication with a maintenance cost. This is why detection libraries grow while detection capability does not: the marginal analysis is never done, because the library is measured by count (section 9).

### 4.3 Detection Debt

Technical debt has a well-understood shape and detection has its own version of it, which is rarely named.

**Detection debt** is the accumulated set of rules that are enabled, consuming attention or compute, and are not doing the job they appear to be doing. It has four characteristic forms.

*The retired-but-still-enabled rule.* The threat it addressed has gone, the business process it watched has changed, and nobody turned it off, because turning it off requires an owner to make a decision and nobody owns it. It fires occasionally, gets triaged as noise, and is closed with the same three words each time.

*The untested rule.* Written against an assumption about the telemetry that was never checked. It has never fired and nobody knows whether that is because the behaviour is absent or because the field is misspelled. It will be counted as coverage in every report.

*The rule whose data source was decommissioned.* The log pipeline was migrated, the index was renamed, the agent was replaced. The rule now queries a source that returns nothing, and it returns nothing silently, which is indistinguishable from "no adversary present" unless somebody checks. This is the most dangerous form, because the rule is not merely useless - it is a false assurance with a version number.

*The rule nobody can explain.* It was written before the current team, it references fields that no longer exist under those names, and the query is long enough that nobody has read it in years. It fires rarely. It is counted.

Debt in detection accumulates faster than debt in software because there is no compiler and no test suite to complain. A rule that no longer works does not break the build. It just stops being true.

### 4.4 What a Detection Test Actually Is

A test is not "it fired in production once". That sentence describes an observation, not a test: it establishes that the rule can fire, on one occasion, on data whose provenance nobody recorded, without establishing that it fires on the behaviour it claims to detect or that it stays quiet on the behaviour it should ignore. A rule that fires on everything passes that bar.

A detection test has three components, and all three are required.

A **positive fixture**: a recorded or synthesised event set that contains the behaviour, against which the rule must fire. The fixture is the specification made concrete. If the team cannot construct one, they do not know what the rule detects.

A **negative fixture**: an event set that is superficially similar and legitimately benign, against which the rule must stay silent. This is the component everyone skips, and it is the one that catches the noisy rule before the analyst does. The negative fixture for a credential-access rule is not "no events"; it is the ordinary administrative activity that looks like credential access, because that is what the rule will actually meet on a Tuesday.

A **statement of the data source**, in sufficient detail that a later reader can tell whether it still exists: which log, which fields, which pipeline, which retention. Without it the test passes forever while the rule detects nothing, which is the third form of detection debt arriving through the front door.

The test is the artefact that lets a rule be **owned**. Without a test, "the rule works" is an opinion held by whoever last looked, and opinions are not transferable. With a test, a new engineer can change the rule, run the fixtures, and know within a minute whether they have broken it.

---

## 5. Threat Hunting: Hypothesis, Falsification, and the Triage Masquerade

### 5.1 The Definition That Excludes Most Practice

Threat hunting is a **hypothesis-driven search for activity that no existing detection covers**, conducted so that the hypothesis can be refuted.

Every clause in that sentence is load-bearing. *Hypothesis-driven* means the hunt begins with a statement about the world that could be false. *No existing detection covers* means the hunt is looking where the rules do not, because hunting the space the rules already cover is a slow way of running the rules. *So that it can be refuted* means the hunt is designed to be able to come back negative and to have that count as a result.

Most of what is called threat hunting fails the first and third clauses, and it does so in a way that is invisible in the reporting. The hunt begins with an alert - "let us go hunting around this suspicious login" - which is triage conducted at greater length. It cannot fail, because any outcome is success: activity found becomes an incident, activity not found becomes "nothing suspicious, good visibility". The output is a report. Nothing durable changes.

### 5.2 Anatomy of a Real Hunt

A hunt that satisfies the definition has six parts, and a reader can audit any claimed hunt against them in about two minutes.

**The hypothesis.** A specific, falsifiable claim about adversary behaviour in this estate: "an adversary holding a valid service account would attempt Kerberos service ticket requests against the SQL estate, and our current rules would not fire because they key on interactive logon." It names the behaviour, the target, and the reason existing coverage misses it.

**The refutation condition.** Stated in advance: "if this behaviour occurred in the last ninety days, the service-ticket request events would show a requesting account outside the four service accounts known to use this pattern; a search returning zero such events refutes the hypothesis for this window." Written before the search, so that the search cannot redefine success.

**The data requirement.** Which telemetry, over what window, at what retention. If the data does not exist, that is the hunt's first finding and it is a valuable one: a detection cannot be built on telemetry that is not collected, and "we would have needed this log" is a procurement argument.

**The execution.** The search, run honestly, including the boring middle where the results are ambiguous and the analyst has to decide what counts as a match.

**The artefact.** This is where hunting dies in practice. The output of a hunt is not a report; it is one of three things: a **new detection** (the behaviour is real and uncovered), a **detection gap with a named owner and a date** (the behaviour is real and the data or the engineering does not exist yet), or a **documented negative result** (the behaviour is not present, the hypothesis is refuted for this window, and here is the query so that the next person can re-run it). The third is the most common and the least often written down, which is why the same hunts are run repeatedly by different analysts.

**The review date.** A negative result expires. The behaviour absent in the first quarter may be present in the third, and a hunt that is never re-run is a hunt that has quietly become an assumption.

### 5.3 The Triage Masquerade

The substitution is so common that it deserves a name. **The triage masquerade** is alert triage conducted under the title of hunting, and it has three identifying marks.

It **starts from an alert** rather than from a hypothesis. The trigger is a queue item, so the scope of the investigation is set by whatever the rule happened to key on rather than by a claim about adversary behaviour.

It **cannot fail**. There is no refutation condition, so every outcome is absorbed as a success. The analyst who finds nothing reports "no evidence of compromise", which is both true and empty - the search was never capable of producing evidence of anything in particular.

It **produces no artefact**. No rule, no gap, no query saved, no negative result recorded. The next analyst starts from zero, on the same alert, with the same absence of method.

Why it persists is not laziness. Hunting is expensive and its results are invisible; triage is urgent and its results are visible as a falling queue. Under load, the queue wins, and the hunting slot in the rota is quietly filled with triage because the triage has to happen anyway. The masquerade is an organisational adaptation to an attention shortage, and it will reoccur whenever the shortage does.

### 5.4 The Test

There is a single question that separates hunting from everything that calls itself hunting, and it costs nothing to ask:

**Could this hunt have come back negative?**

If the answer is no - if any result would have been reported as a successful hunt - then it was not a hunt. It was a review, a triage, a compliance exercise or a training session, and all four of those are legitimate activities that should be named honestly, because naming them honestly is what makes room for the hunt that could have failed.

A hunt that could not have come back negative was not a hunt. That sentence is the whole of section 5, and it is the reason the discipline is rare: it requires an organisation willing to spend analyst days producing a document that says "we looked and found nothing, and here is the proof that we looked properly", which is a hard artefact to put on a slide.

## 6. Purple Teaming: The Loop, and Why Findings Do Not Become Rules

### 6.1 The Loop as It Is Drawn, and as It Runs

The purple team loop is drawn as a circle: red executes a technique, blue observes whether it was detected, the result feeds back into detection, and the next iteration tests the improved detection. It is a good diagram. It is also, in most organisations, a diagram of something that has never once completed a circuit.

The reason is structural and has nothing to do with skill on either side. A red team's output is a **narrative**: a report describing what was done, in what order, with what result, written for an audience of executives and remediated by a list of recommendations. A detection is **engineering**: a rule with a data source, a logic expression, a test and an owner. Between the narrative and the engineering there is a translation that no one in the loop is assigned to perform.

So the report is delivered. The recommendations are accepted. Some of them are prevention recommendations (patch this, disable that), which the infrastructure team can action because they own the systems. The detection recommendations are the ones that die, because they are addressed to nobody: the red team does not write rules, the SOC does not read red team reports in detail, and the detection engineering function - if it exists - was not in the room.

### 6.2 The Three Translations

Converting an offensive finding into a durable detection requires three translations in sequence, and the loop only works when all three happen. Each has a characteristic point of failure.

**Finding to testable statement of observable behaviour.** The finding is "we achieved domain admin". The testable statement is "a workstation account requested a directory replication operation against the domain controller, outside the two hosts that legitimately do so, at 14:07 on a Tuesday". The translation turns an outcome into an **observable**, and it requires somebody who knows both what the attacker did and what the telemetry records. This is the translation that fails most often, because the red team knows the first and the detection engineer knows the second, and they are rarely the same person having the same conversation.

**Observable behaviour to detection content.** The observable becomes a rule, a query or a log requirement. If the telemetry does not exist, the output is a log requirement with a ticket, not a rule - and this is the point at which most loops terminate silently, because a log requirement is a procurement and engineering request that takes a quarter and has no owner in the security team.

**Detection content to owner and review date.** The rule exists in a console, or better in a repository, with a named owner and a date at which somebody will ask whether it still fires. This translation is administrative and is skipped because it feels like paperwork, which is exactly why the rule is untested and unowned three months later.

### 6.3 The Rule Diff, Not the PDF

The correct output of a purple team exercise is a **rule diff**: a set of changes to the detection repository, each traceable to a specific technique that was executed, each with its positive fixture drawn from the exercise itself. The exercise generated the exact telemetry that a positive fixture needs; throwing that away and writing a report instead is the single most wasteful act in the discipline.

This is not a rhetorical preference. A rule diff is **checkable**: either the rule exists, or it does not. A PDF is not checkable, and a recommendation list is checkable only by asking people whether they did something, which produces a yes. The diff also carries its own evidence of quality, because a rule added with a fixture taken from a real execution has been tested against the behaviour it claims to detect, on the day it was written.

The honest corollary is uncomfortable for the red team's own reporting: **a red team that reports "we got domain admin" has told you nothing you can build on until somebody writes the five lines that would have caught it.** The achievement is real and it is evidence of a gap, but a gap is not a control. The five lines are the deliverable, and they belong to whoever owns detection, not to whoever found the hole.

### 6.4 What the Loop Owes Each Side

The purple team's value is not that it finds gaps - a vulnerability scanner finds gaps, and a red team finds better ones. Its value is that it **tests detections against real behaviour rather than against the rule author's imagination**. That is a rare and specific service, and it is only delivered if the exercise is scoped to end in content.

Practically, this means three commitments. The exercise has a **detection hypothesis for each technique before execution** - "if we run this, rule X should fire" - because a detection that was expected to fire and did not is a more valuable finding than one nobody expected to fire. The **telemetry is retained** from the exercise, indexed by technique, so that fixtures can be cut from it. And the **output format is agreed in advance** as a diff against the repository, with a named owner for merging it.

Where those three commitments are absent, the purple team becomes an expensive way of producing a document, and the organisation learns that its detection does not work without learning which detection to fix. That is worse than not testing, because it converts a real finding into a false assurance that something was done about it.

---

## 7. From Prevention to Containment: Resilience Is Bought With Architecture

### 7.1 The Two Variables That Actually Matter

Once prevention is accepted as probabilistic, the operative variables become **mean time to detect** and **mean time to contain**. Not because those numbers are meaningful in the abstract - section 9 argues that they are usually measured in a way that makes them meaningless - but because the harm from an intrusion is, to a first approximation, a function of how long the adversary operates unobserved and how much of the estate they can reach before somebody stops them.

The two variables have very different cost structures, and confusing them is a common planning error. Time to detect is bought with **telemetry and detection content**, both of which are relatively cheap to acquire and expensive to maintain. Time to contain is bought with **architecture**, which is expensive to acquire and cheap to maintain, because a well-segmented network does not need a team to keep it segmented while it also keeps doing its day job.

The consequence is that a programme which improves detection without improving containment spends money to learn about incidents it cannot stop. That is not a useless outcome - knowing is a precondition for stopping - but it is half a programme, and it is the half that gets funded because it is demoable.

### 7.2 Tool Versus Architecture

The distinction is easy to state and consistently blurred, so it is worth stating with examples on both sides.

**A tool** is something you buy, deploy, and rely on to behave as its documentation says. Endpoint detection and response is a tool. A SIEM is a tool. An XDR platform is a tool. Tools are necessary and none of them is architecture. A tool's failure mode is that it is present, licensed, dashboarded, and not producing the outcome it was bought for - and because it is present, nobody investigates why.

**Architecture** is a property of how the estate is arranged, such that harm is limited by the arrangement rather than by a product's behaviour. Network segmentation is architecture: after the compromise of a workstation, the adversary's reach is set by the rules, not by the speed of the response team. **Credential tiering** is architecture: if administrative credentials for the crown jewels are never present on a workstation, a compromised workstation cannot yield them, and the entire class of attack that depends on harvesting them is removed rather than detected. **Immutable backups** are architecture. **A tested restore** is architecture, and it is the one that is most often claimed and least often performed, because an untested backup is a belief about a backup.

The test for which side of the line something falls on is this: **if the product were removed tomorrow and the arrangement stayed, would the harm still be limited?** If yes, it was architecture. If no, it was a tool, and its protection left with the licence.

### 7.3 The Arithmetic of Prevention Failure Without Inventing Numbers

It is possible to make the central argument without quoting a single statistic, and this guide does so deliberately.

Prevention is probabilistic. Any given preventive control - a patch, a filter, a blocklist entry, a hardened configuration - fails some of the time, for reasons that are ordinary: an unpatched system, a misconfiguration, a user who clicks, a supplier with an exception. The probability of an individual failure is low and it is not zero.

An estate contains a large number of paths by which an adversary can attempt entry, and adversaries choose paths adaptively rather than at random. As the number of attempts rises, the probability that at least one preventive control fails approaches certainty - not because the controls are bad, but because "at least one failure in many independent trials" is what a non-zero per-trial probability produces. This is arithmetic, not pessimism, and it does not require a breach rate to be true.

So the question a mature programme asks is not **"can we prevent"**. It is **"what happens in the sixty minutes after we fail to".** That question has an answer that can be designed, tested and evidenced: who is alerted, what they can see, what authority they have at 3 a.m., what the adversary can reach from the point of compromise, and whether the restore works. A programme that cannot answer it has bet everything on the left side of a probability it does not control.

### 7.4 What the Sixty Minutes Contains

The sixty minutes is a useful frame because it is short enough to be concrete and long enough to contain the whole failure. In that hour, the following must happen, and each item is an architectural or organisational property rather than a product.

**Somebody is told.** An alert reaches a human who is awake and empowered, which is a staffing and routing question, not a detection question.

**Somebody can see.** The telemetry needed to scope the incident exists and is queryable within the hour - which sets a retention and indexing requirement, and is the real argument for the log budget that always looks excessive until the hour arrives.

**Somebody can act.** The responder has standing authority to isolate a host, disable an account or block a destination without a change-management meeting. An organisation that requires approval for containment at 3 a.m. has decided, implicitly, that the adversary gets the night.

**The adversary cannot move far.** Segmentation and credential tiering determine this in advance. Nothing done in the hour changes it, which is why containment is architecture.

**The data can be recovered.** Immutable backups and a restore that has been performed, not merely designed.

Five properties, none of them a product category, all of them purchasable only with design work and rehearsal. This is what "resilience" means when it is not a slogan, and it is why the honest statement about dwell time is that **no dwell-time statistic is quoted in this guide** - the figures that circulate are survey-derived, inconsistently defined, and would be doing rhetorical work that the architecture argument does not need.

## 8. The SOC Operating Model and Its Economics

### 8.1 What the Tier Structure Is For, in One Paragraph

The tiered SOC exists because the work is not homogeneous: some events need a decision in three minutes and almost no judgement, and some need a day and a great deal of judgement, and doing both in the same queue means the second is destroyed by the first. [SecOps](secops_guide.md) section 2 carries the tier anatomy and the role definitions, and this guide does not re-derive them. What matters here is the economic consequence of the arrangement rather than its org chart.

The consequence is that the tiers are **not a career ladder, they are a filter**, and a filter's quality is measured by what it removes rather than by what it processes. A tier-one function that escalates everything has not filtered; it has relayed. A tier-one function that escalates nothing has not filtered either; it has absorbed, which is worse, because the absorption is invisible in the escalation statistics.

### 8.2 Why Automation Pays at Tier One First

Automation investment is finite and it should go where three conditions coincide. Tier-one triage is the only place in the SOC where all three do.

**The volume is highest.** Tier one sees the whole alert stream, which is far larger than the escalation stream. Any percentage improvement at tier one is a large absolute saving; the same percentage at tier three is a rounding error.

**The judgement per event is lowest.** This is the condition people resist, because it sounds like an insult to tier-one analysts. It is not. It is a statement about the distribution of event types: most alerts are resolved by a small number of deterministic checks - is this host known, is this account expected to be doing this at this hour, is this hash on the approved list - and deterministic checks are exactly what automation is good at. The judgement that tier one contributes is real and it is concentrated in the minority of events that the deterministic checks cannot resolve, which is precisely the set that should be escalated.

**The measurement is easiest.** Whether an automated triage decision was right can be checked, because the analyst's decision on the escalated subset provides a comparison. At tier three, the work is so bespoke that measuring whether the automation helped requires a research design, and nobody builds one.

The corollary is that automation at tier one **does not remove analysts; it changes what they look at**. If the headcount falls and the queue does not, the automation has been used to reduce cost rather than to buy attention, and the attention budget (section 4.2) stays exactly where it was.

### 8.3 The Retention Problem, and the Knowledge It Destroys

There is a structural problem at the bottom of the tier stack that no tooling decision fixes.

The cheapest tier is where the queue is worst: highest volume, most repetitive, most exposure to the noise that other tiers generate, least autonomy over the work. It is also where the pay is least and the status is lowest, and where shift work lands. That combination - worst work, least pay, least control - is a textbook recipe for turnover, and the turnover is not evenly costly.

Tier-one analysts hold something that is not written down anywhere: **the estate's normal**. They know that the finance team's batch job generates a burst of authentication failures at 02:00 on month-end, that the three developers in the payments squad log in from an unusual geography on Mondays, that the printer on the fourth floor does something strange every time the network team runs a change. That knowledge is what makes triage accurate, and it takes months to acquire. When the analyst leaves, it leaves with them, and the replacement rebuilds it by producing false positives - which the detection team then suppresses by narrowing rules, which reduces recall, which is invisible.

So the true cost of tier-one turnover is not recruitment. It is **a slow, unmeasured decline in detection quality**, arriving through rule suppression, caused by a pay structure. No dashboard shows it, and the metric that would show it - the false-positive rate of rules after suppression - is not one anyone collects.

### 8.4 The Economics Nobody Puts in the Business Case

Three costs are systematically omitted when a SOC is funded, and all three are large.

**The maintenance cost of detection content.** Every rule has a running cost: it must be re-tested when the data source changes, tuned when the estate changes, and retired when the behaviour stops mattering. A library of four hundred rules is a maintenance obligation of a fraction of an engineer per hundred rules, forever. Programme cases fund the build and not the maintenance, which is why libraries rot (section 4.3).

**The log and retention cost, which is a security decision disguised as an infrastructure one.** Retention determines what can be investigated, and investigations are retrospective: the question arrives after the events, and the answer depends on whether the events are still there. Cutting retention is a decision to be unable to answer certain questions, and it is usually made in a different meeting, by different people, with no reference to the security consequence.

**The attention cost of growth.** Each new detection consumes part of a fixed budget (section 4.2). A programme that grows the library by fifty rules a year without growing the analyst capacity is not improving coverage; it is diluting attention, and the dilution is invisible because every individual rule looks reasonable.

---

## 9. Metrics That Lie

### 9.1 The General Problem

The metrics in this section share one defect: **they measure an artefact rather than an outcome**. An artefact is a thing that exists in the security function - a heatmap, a percentage, an average. An outcome is a thing that happens in the estate - an intrusion detected, an adversary stopped, a loss avoided. Artefacts can be improved without improving outcomes, and the improvement is usually cheaper, faster and more visible. That asymmetry is why these metrics survive.

Three of them are near-universal, and each is examined below with the question that should replace it.

### 9.2 The Heatmap

An ATT&CK heatmap colours each technique by whether the organisation claims coverage. It is the most persuasive single image in security reporting and the least informative.

The colour is a property of a **mapping spreadsheet**, not of the estate. Somebody - often a consultant, often under time pressure - decided that each technique maps to "a control that exists somewhere". That decision is a judgement about a document, and it is recorded as a colour. The heatmap then displays the judgement with the visual authority of a measurement.

The gaming mechanism is straightforward: the cheapest way to change a cell from amber to green is to find an existing control anywhere in the estate that plausibly relates, and record the mapping. No detection is built, no telemetry is added, no rule is written. The map improves; the estate does not. This is coverage theatre in its purest form, and section 12 makes it failure mode one.

**The replacement question:** *which technique has a rule that fired on a real attempt and was actioned?* That question cannot be answered from a spreadsheet. It requires an incident record, and the number it produces will be far smaller and far more useful than the count of green cells.

### 9.3 The Coverage Percentage

A stated ATT&CK coverage percentage should be treated as a claim about a mapping exercise until proven otherwise, for four reasons.

**It rewards breadth over quality.** A single weak rule mapped to fifty techniques raises the percentage by more than fifty strong rules mapped to fifty techniques, if the weak rule's mapping is generous. The metric is indifferent to whether any of them fire.

**It is gamed by mapping generously.** One rule for "suspicious command-line activity" can plausibly be mapped to a dozen execution and discovery techniques. The mapping is defensible in a meeting and worthless in operation.

**It has no denominator that means anything.** Coverage of what, against whom, in which estate, at which ATT&CK version (section 3.4)? A percentage whose denominator moves when a third party edits a document is not a measurement.

**It never decreases for a good reason.** Organisations do not report coverage falling because they retired forty noisy rules and kept the twelve that work. They report it rising, because rising is the direction that gets funded.

**The replacement question:** *what did we fail to detect last quarter?* That question has an answer - a list of incidents, near-misses or red team findings that no rule covered - and the list is actionable in a way a percentage is not.

### 9.4 MTTD and MTTR

Mean time to detect and mean time to respond are the two most quoted numbers in security operations and the two most easily improved without improving defence.

**Mean time to detect** is the elapsed time from some defined start to the moment of detection. The definition of the start is doing all the work. If the clock starts when the first alert fires, MTTD measures alert latency and nothing else. If it starts at first evidence of compromise, it measures something real and is much harder to compute, which is why the first definition is more popular. An organisation can improve MTTD substantially by changing the start definition, with no change to the estate.

**Mean time to respond** has the same property on the other end, plus a second: it can be improved by **selecting easier incidents**. If the measurement population is "incidents we handled", and the hard ones are reclassified as projects, investigations or false positives, the average falls. Nobody has to lie; the taxonomy does the work.

Both are **means**, which is the deeper problem. A mean over a distribution with a long tail reports the middle and conceals the tail, and the tail is where the harm is: the incident that took three weeks is the one that matters, and it moves the mean by a rounding error while representing most of the risk. A mean is the right statistic only if the distribution is well-behaved, and incident duration distributions are not - they are heavy-tailed by nature, because an incident that is not caught quickly tends to become one that is caught very late indeed.

**The replacement question:** *what is the distribution, and what is the tail?* Report the ninetieth percentile and the worst case alongside the mean, and define the start and end points in writing, or the number is a property of the definition rather than of the capability.

### 9.5 Goodhart, Named

The general law was stated by Charles Goodhart in the context of monetary policy and is usually paraphrased as: **when a measure becomes a target, it ceases to be a good measure.** The mechanism is not dishonesty. It is optimisation: people and organisations optimise the thing they are measured on, and any measure that is cheaper to improve than the underlying outcome will be improved instead of the outcome. All three metrics above are cheaper to improve than the outcome, which is why they persist.

The attribution to Goodhart is by name only; the original formulation is in the monetary-policy literature and is not quoted here (documented practice, not read this pass).

### 9.6 The Three Replacements, and One More

| Metric | What it actually measures | How it is improved without improving defence | The question to ask instead |
|---|---|---|---|
| ATT&CK heatmap | A mapping spreadsheet's generosity | Find an existing control that plausibly relates and colour the cell | Which technique has a rule that fired on a real attempt and was actioned? |
| Coverage percentage | Breadth of mapping | Map one weak rule to many techniques; keep the denominator vague | What did we fail to detect last quarter? |
| MTTD | Alert latency, if the clock starts at the alert | Move the start point later | What is the distribution, and what is the tail? |
| MTTR | Time on the incidents that were classified as incidents | Reclassify the hard ones | What is the distribution, and which incidents were reclassified out? |

### 9.7 A Metric With No Owner and No Decision Is a Ritual

There is a simpler test than any of the above, and it applies to every number in a security report.

**Does this metric have an owner, and does a decision depend on it?** If the number moves, does somebody do something different? If the answer is no, the metric is a ritual: it is produced because it was produced last quarter, it is presented because it was presented last quarter, and it is consumed by nobody. Ritual metrics are not harmless, because they occupy the space where a decision-useful measure would go and they lend the report an appearance of rigour that suppresses questions.

The discipline that follows is small and unpopular: **delete the metrics nobody acts on.** A shorter report in which every number has a decision attached is worth more than a dashboard, and it is the only way to make room for the numbers in section 9.6, which are harder to produce and considerably less flattering.

## 10. The Cost Argument: Depth Versus Breadth

### 10.1 The Two Ways to Spend the Same Money

Given a fixed budget, a security programme can buy **breadth** or **depth**, and the choice is almost never made explicitly.

**Breadth** is coverage of more things: more asset classes instrumented, more techniques mapped, more log sources ingested, more policies written, more frameworks satisfied. Its unit of progress is "we now cover X as well as Y", and it is measurable, demoable and easy to explain upward.

**Depth** is the ability to act on one alert: the telemetry is complete enough to investigate, the rule is precise enough to believe, the analyst has time to look, and the response is authorised and rehearsed. Its unit of progress is "we can now investigate this properly", which is hard to demonstrate and impossible to put on a slide as a number.

Breadth buys **the appearance of coverage**. Depth buys **the ability to act on one alert**. Most budgets buy breadth, and the reason is not stupidity - it is that breadth is demoable and depth is not. A coverage slide shows a coloured map. Depth shows up as an incident that took two hours instead of two weeks, and the second is invisible to everyone who was not in the room, including most of the people who approved the budget.

### 10.2 The Misallocation a Heatmap Cannot Show

The characteristic failure of a breadth-heavy programme is a specific and describable misallocation, and this is the section's central claim:

**Spending on the fifth layer of a well-defended asset while a crown-jewel path has one unowned detection is a misallocation, and no heatmap will show it.**

The mechanism is that heatmaps and coverage reports are organised by **technique**, while the misallocation is organised by **path**. A technique-centric view shows that a technique is covered somewhere, which is true, because the well-defended asset has five layers and one of them covers it. The crown-jewel path is covered by nothing, but the technique is coloured green, so the gap is invisible. The map has no axis for "which asset". It is a different coordinate system from the one in which the risk lives.

The fifth layer is also where marginal returns collapse. If an asset already has four independent controls that would each stop a given behaviour, a fifth stops the same behaviour a fifth time. The marginal reduction in expected loss may be real and it is small. The same money spent on the unowned detection on the payment path removes a failure mode entirely rather than reducing the probability of one that was already low.

### 10.3 The Cheapest Credible Control per Crown-Jewel Path

The alternative allocation heuristic is not sophisticated and it is much better than a coverage map.

For each crown-jewel path - the specific sequence of systems, identities and data flows that an adversary would have to traverse to cause the loss you actually care about - ask: **what is the cheapest control that would credibly interrupt this path, and do we have it?**

"Cheapest credible" is doing real work in that sentence. It forces three judgements that a coverage exercise avoids. *Cheapest* forces comparison, so a control that costs a quarter of engineering and interrupts the path scores better than one that costs three engineers and interrupts nothing. *Credible* forces evidence, so a control that "should" work but has never been tested against the path does not count. And *per path* forces the analysis to be about this estate rather than about a taxonomy.

Applied honestly, this heuristic produces a list that is embarrassing in a useful way: the crown-jewel paths usually have gaps that are cheap to close - an unmonitored service account, a jump host with no logging, a backup restore nobody has performed - and those gaps sit unaddressed while the programme funds the fifth layer of something that already works, because the fifth layer appears on the coverage map and the gap does not.

### 10.4 What Depth Actually Costs

Depth is not free and the trade should be stated with its price. Depth consumes engineering time rather than licence budget, and engineering time is the scarcer of the two in most organisations. It also produces no artefact that a board can see: the output of depth is a faster investigation, a rule that fires accurately, a restore that works.

The honest position is that **breadth is not wrong, it is just not sufficient and it is systematically overbought**. An estate needs enough breadth that no crown-jewel path is entirely unwatched, and it needs enough depth that the watches are believable. The specific error this section names is buying breadth with the money that would have bought depth on the paths that matter, and then reporting the breadth as though it were the depth.

---

## 11. The Regulatory Overlay, Briefly

### 11.1 What Regulators Actually Ask

The interaction between regulation and a methodology built on bets is short enough to state in one paragraph, and the governance guide carries the obligation mapping in full.

A supervisor asks, in various phrasings: **show me that your controls work.** The request presumes a control can be shown to work, which presumes that the thing being controlled is stable enough to be tested. A methodology built on uncertainty cannot show that a bet was right. It can show only that the bet was **made deliberately, resourced, and reviewed** - which is a different and, properly presented, more defensible claim.

The named regimes in this jurisdiction are **MAS TRM** and its notices, of which **FSM-N05** is the relevant one for technology risk, and **DORA** for European financial entities. They are named here and not described, because [Cybersecurity Governance Frameworks](cybersecurity_governance_frameworks_guide.md) has already mapped what each requires; re-deriving that mapping would be the duplication this guide's front matter forbids.

### 11.2 The Reconciliation: Risk Acceptance as the Artefact

The reconciliation between "show me your controls work" and "we are operating under uncertainty" is a single artefact, and it is the one this guide has been building toward since section 2.

**The risk acceptance is what turns a bet into a demonstrated decision.** It records: the risk, stated specifically enough to be wrong; the decision taken, including what was not done; the owner who took it; the resourcing that followed; the review date; and the residual exposure. It is the difference between "we chose not to monitor the payment path's service accounts" - which is a failure of governance - and "the CISO accepted, on this date, that service-account anomaly detection on the payment path would be deferred to quarter three, with the residual exposure described, and here is the review" - which is a decision.

The distinction is not documentary pedantry. A regulator, an auditor and a board can all work with the second. Nobody can work with the first, because there is nothing to examine: an undocumented acceptance is indistinguishable from an oversight, and an oversight is what the supervisor is looking for.

This is also why the governance guide's material on who signs a risk acceptance is load-bearing here and cited rather than repeated. The methodology produces the bet; the governance machinery produces the signature. A programme with a methodology and no acceptance mechanism produces decisions nobody has made, and a programme with an acceptance mechanism and no methodology produces signatures on things nobody has analysed.

### 11.3 What Regulation Does Not Fix

One honest observation belongs here, because it is the reason the governance guide and this one are separate files. **Regulation does not improve detection.** It improves the documentation of detection, the accountability for detection and the reporting around detection, all of which are real goods. But a supervisory requirement to demonstrate control cannot produce a rule that fires accurately on a real attempt; it can only produce the demand that somebody be able to show one. Organisations that treat the obligation as the objective end up with excellent evidence about a detection estate that has not changed, which is the regulatory form of coverage theatre and belongs in section 12 with the rest.

---

## 12. The Failure Modes

### 12.1 The Table

Six failure modes account for most of what goes wrong in this discipline, and each has a symptom visible from outside, a mechanism that explains why it recurs, and a guardrail that is cheap if applied early.

| Failure | Symptom | Mechanism | Guardrail |
|---|---|---|---|
| **1. Coverage theatre** | A fully coloured heatmap; nobody can name the rule behind a given cell | Mapping to "a control that exists somewhere" is cheaper than building a detection, and the map is what gets reviewed | Require, for every green cell, a rule identifier and the date it last fired on a real attempt |
| **2. The detection nobody owns** | Rules exist that no one can explain; changes to them are made by whoever is on shift | Writing a rule is interesting; owning it is administrative, and the administrative part is not assigned | Every rule has an owner field, populated, and an owner who knows they are the owner |
| **3. Buying the layer you can demo** | A new platform in the stack each year; the same incidents as last year | Procurement is visible and architecture is not; a product demonstration is more persuasive than a segmentation project | Ask of every purchase: if this were removed tomorrow, what arrangement would still limit harm? |
| **4. The catalogue adopted as a strategy** | The security strategy document is organised around ATT&CK tactics | The catalogue is complete, authoritative and available; a strategy requires naming what will not be defended | The strategy must contain a written list of accepted risks; if it has none, it is a catalogue |
| **5. Purple teaming that reports** | Thick reports after each exercise; the detection library unchanged | The finding is a narrative and the fix is engineering, and nobody owns the translation (section 6.2) | The agreed output format is a rule diff; a report is a by-product |
| **6. Measuring detection count** | The library grows every quarter; the alert queue grows with it | Count is easy to produce and impossible to falsify; marginal value is hard to compute (section 4.2) | Report detections that fired and were actioned, not detections that exist |

Two further modes are common enough to name without a full row. **The untested rule** - content deployed with no fixture, which is a special case of failure mode two and the most common single instance of detection debt. And **the metric nobody acts on** - the ritual metric of section 9.7, which is not a failure of detection but a failure of the reporting that is supposed to govern it.

### 12.2 Which Is Most Common, and Why

Failure mode **one, coverage theatre**, is the most common, and the reason is structural rather than moral.

It is the only failure mode that requires no decision by anybody. Building a detection requires an owner to accept maintenance, a data source to exist, a test to be written and a rule to be reviewed - four acts of will. Colouring a cell requires a mapping judgement, made once, in a workshop, by people who are motivated to find the mapping and are not accountable for what happens after. The path of least resistance produces a coloured map, and the map then becomes the evidence that the work was done.

Failure mode **four, the catalogue adopted as a strategy**, is the most consequential, because it is upstream of the others. An organisation whose strategy is a taxonomy will naturally measure itself against the taxonomy, which produces the heatmap, which produces the theatre, which produces the unowned rules. The order matters: fix the strategy and the metrics follow; fix the metrics and the strategy remains a catalogue with better reporting.

And failure mode **two, the detection nobody owns**, is the one that most often turns a real capability into a nominal one. It is also the cheapest to fix, which makes its persistence the clearest evidence that the organisation is optimising for the appearance of detection rather than for detection.

## 13. The Cymbal Bank Worked Example

### 13.1 The Bank, Briefly

Cymbal Bank is fictional and appears here as the only institution in any example in this guide. It is a mid-sized bank with a retail estate, a small corporate book, and a payment capability that connects to the domestic rails through a gateway it operates itself. It has a security function of reasonable size, a SIEM, endpoint detection, a vulnerability programme, and a threat intelligence subscription that nobody has opened in a while. It has no detection engineering function. It has one person who is good at writing queries, and everyone knows who that person is.

The example is deliberately unremarkable. Nothing in it requires a sophisticated adversary, a negligent executive or a product failure. It requires only the ordinary sequence of decisions that a competent organisation makes when it is busy.

### 13.2 The Artefact

In the first quarter, Cymbal Bank produced an ATT&CK coverage assessment. A consultancy was engaged for six weeks, and the deliverable was a heatmap: every Enterprise technique, coloured by coverage, with an accompanying narrative explaining the methodology.

The methodology was honest as these exercises go. For each technique, the consultant worked with the bank's architects to identify whether a control existed somewhere in the estate that would address it. If yes, the technique was coloured covered. If partially, partially. If no control could be identified, it was left uncoloured, and the narrative noted these as areas for future investment.

The output was a fully coloured heatmap with a small number of amber and grey cells. The narrative described a mature detection posture with targeted gaps. A slide was presented to the technology risk committee. The committee, which had been asking for evidence of the security programme's effectiveness, was satisfied, because for the first time it had a picture rather than an assurance.

The colour was real. It was derived from a documented mapping, reviewed by the bank's own architects, and defensible line by line. It was also meaningless, and the reason is worth stating precisely: **the mapping recorded that a control existed, not that a detection existed, not that the detection was tested, and not that anybody would see its output.** A firewall rule that blocked a technique counted as coverage of that technique. A configuration setting counted. A control that had been in place since 2019 and whose logs went to a pipeline that was decommissioned in 2024 counted.

### 13.3 The Estate

At the same time, the actual detection estate on the crown-jewel path consisted of four rules in the SIEM. All four had been written by the analyst who was good at queries, and not one of them had an owner recorded in its metadata - the field existed in the rule schema and had never been filled. They covered privileged identity anomalies, anomalous data access on the payment gateway, a specific pattern of service-account misuse, and an unusual outbound connection pattern from the card management segment. They were not sophisticated rules. They were the four rules that somebody had looked at and decided mattered.

The rest of the SIEM held several hundred rules of assorted provenance - vendor content, contractor work, tuned defaults, rules written for an audit two years earlier - but none of it constituted a detection programme and nobody would have called it one. The four were the estate on which the bank's own belief about its detection capability actually rested, and the bank had no document that said so.

The four fired a handful of times a week. Their output went to a folder rather than into the documented triage queue, because they had been written by an analyst rather than designed into the operating model, and the documented triage queue was built around the vendor content. The rota that cleared that queue, staffed by two analysts shared with the infrastructure monitoring team, never saw them.

### 13.4 The Two Weeks

In the second quarter, the analyst who had written the four rules took two weeks of leave. This was not hidden; it was recorded in the rota. Nobody covered the rules, because nobody had been asked to.

The reason is instructive and has nothing to do with competence. The four rules were not part of the documented triage procedure, because they had been written by an analyst rather than designed into the operating model. They produced alerts that went to a folder the analyst watched. When the analyst was away, the folder filled. When the analyst returned, they worked through it, found nothing that required escalation, and said nothing, because from their perspective nothing had gone wrong.

For fourteen days, the bank's four most considered detections produced output that no human read. The heatmap was unchanged. The coverage percentage was unchanged. No metric in the bank's reporting could have detected the gap, because every metric the bank possessed measured the existence of content rather than the reading of it. The artefact was complete. The capability had a two-week hole in it that was discovered only because this example is being written.

### 13.5 What the Colours Cost

Nothing in this example cost Cymbal Bank any money, which is the point. No incident occurred during the period described. No loss was suffered. The bank's posture was, by every measure it possessed, unchanged and adequate.

The cost was entirely in the **information the bank did not have about itself**. It believed it had coverage of the techniques on its heatmap. It had, in fact, coverage of a subset, with a two-week outage in the subset, and no way to know either fact. The gap was not in the estate; it was in the bank's model of the estate, and a model that is wrong in a direction that flatters is more dangerous than no model, because it stops the asking.

There is a second cost, quieter and larger. The committee that received the heatmap had asked a good question - "show me this works" - and had been given an answer that closed the question without answering it. The next time the question was asked, it was asked with less energy, because the committee remembered that it had been answered. Coverage theatre does not merely fail to inform; it consumes the appetite for being informed.

### 13.6 The Lesson and the Amended Thesis

The lesson is one sentence and it is the whole of the example: **the artefact was complete while the capability was not.**

Everything else follows from it. The heatmap was not a lie in any individual cell; it was an answer to a question nobody had asked, presented as an answer to the question that had been asked. The four rules were not a detection programme; they were one person's judgement, unowned in the metadata, unrostered, and unavailable for a fortnight. The several hundred rules around them were not coverage; they were vendor content and tuned defaults that happened to be catalogued. And the single analyst was not a single point of failure in the way that phrase usually means, because a single point of failure is at least visible in a resilience review. This one was invisible, because the operating model did not record that the rules depended on a person.

Now the thesis, amended as section 1.4 promised it would be: **a methodology that cannot name where it accepted risk is decoration.** Cymbal Bank had accepted a risk and had not named it, so the acceptance was made by nobody, reviewed by nobody, and resourced by accident.

So name it, as this guide has asked throughout. Cymbal Bank had accepted that its crown-jewel payment path - the gateway, the payment rails connection and the privileged identities that operate them - was protected by **four detections maintained by one person, none of them carrying an owner in its metadata and none with roster cover**, that a fortnight of unread alerts on that path was possible at any time, and that the bank's own reporting could not have detected it. That is the acceptance. It is uncomfortable to write, it is specific enough to be argued with, and it would have taken one paragraph in the risk register to make it a decision rather than an oversight.

The bank did not write the paragraph. That, and not the heatmap, is the finding.

The payment-path specifics are kept generic here on purpose: the shape of the example - a gateway, a rails connection, privileged identities, a single detection, a rota gap - is the transferable part, and any reader who substitutes their own crown-jewel path for the payment path will find the same structure with different nouns. The neighbouring guides carry the obligation mapping ([Cybersecurity Governance Frameworks](cybersecurity_governance_frameworks_guide.md)) and the stack anatomy ([SecOps](secops_guide.md)) that a real remediation would need; this section is the argument that the remediation starts with a sentence in a register, not with a purchase.

---
## 14. The Claims Audit

Every claim of consequence, with its verdict, the section that uses it, and the basis for the verdict. Kinds: **published standard** (a document issued by a standards body), **vendor documentation** (the issuing organisation's own description of its own artefact), **documented practice** (widely described, not attributable to a primary source read this pass), **inference** (this guide's argument), **illustrative** (the Cymbal Bank example), **measurement** (a count taken over this repository). Verification pass: **7 December 2026**.

| Claim | Where cited | Verdict | Verification basis and its quality (source, date, version, kind) |
|---|---|---|---|
| ATT&CK describes itself as "a globally-accessible knowledge base of adversary tactics and techniques based on real-world observations" and as "a foundation for the development of specific threat models and methodologies" | 2.4 | ✅ | attack.mitre.org homepage, read 2026-12-07. Vendor documentation. Direct quotation of the issuing body's own self-description; the strongest single citation in the guide because it is the catalogue limiting its own authority |
| The Enterprise matrix presents **15 tactic columns**, from Reconnaissance (TA0043) to Impact (TA0040), with the identifiers listed in section 3.3 | 3.3 | ✅ | attack.mitre.org Enterprise matrix, read 2026-12-07. Vendor documentation. Counted on the page, not recalled. No ATT&CK version recorded on the matrix view itself |
| TA0005 is titled **Stealth**, created **17 October 2018**, last modified **12 May 2026**, at ATT&CK **v20**; Stealth techniques "reduce the likelihood of detection by blending in with legitimate activity or minimizing observable signals" without "modifying security controls or compromising collection and monitoring feeds"; **Defense Impairment (TA0112)** is a separate tactic column | 3.4, 9.3 | ✅ | attack.mitre.org/tactics/TA0005/, read 2026-12-07. Vendor documentation. Version, both dates and both quotations taken from the page. The **reason** for the change was not read - see section 15 |
| Writers commonly list TA0005 as "Defense Evasion" and the matrix as having fourteen tactics | 3.4 | ⚠ | Documented practice. Widely reflected in material written before May 2026; no specific pre-2026 source was read this pass, and the claim is about the literature rather than about ATT&CK |
| NIST CSF 2.0 is the current version; the framework document is **NIST CSWP 29**, DOI **10.6028/NIST.CSWP.29** | 2.1 | ✅ | nist.gov/cyberframework, read 2026-12-07. Published standard. Version and DOI read; the page carries 2024 publication imagery |
| CSF 2.0 was released **26 February 2024** | 2.1 | ⚠ | Cross-reference to the repository's governance ledger (cybersecurity_governance_frameworks_guide.md section 1), verified 2026-11-29. Published standard. Exact release date not stated on the page read this pass |
| CSF 2.0 organises outcomes under six functions - Govern, Identify, Protect, Detect, Respond, Recover - with **Govern** new in 2.0 | 2.1 | ⚠ | Cross-reference to the same ledger. The nist.gov page read this pass presents CSF 2.0 and its profiles but does not enumerate the six functions in the extractable text |
| The intrusion kill chain comprises "reconnaissance, weaponization, delivery, exploitation, installation, command and control (C2), and actions on objectives" - **seven phases** | 1.2, 3.2 | ✅ | Lockheed Martin white paper *Intelligence-Driven Computer Network Defense Informed by Analysis of Adversary Campaigns and Intrusion Kill Chains*, read 2026-12-07. Published paper. Verbatim quotation of the phase list |
| That paper's authors are **Eric M. Hutchins, Michael J. Cloppert, Rohan M. Amin, Ph.D.**, of Lockheed Martin Corporation | 3.2 | ✅ | Same PDF, read 2026-12-07. Published paper. Author block read from the document |
| The paper observes that conventional tools "focus on the vulnerability component of risk, and traditional incident response methodology presupposes a successful intrusion" | 3.2 | ✅ | Same PDF, abstract, read 2026-12-07. Published paper. Verbatim quotation |
| The kill chain paper was published in **2011** | 3.2 | ⚠ | Widely cited. The publication year was **not printed in the extractable text** of the PDF read on 2026-12-07. Do not rely on it for citation without checking the venue record - see section 15 |
| The Cyber Kill Chain "is part of the Intelligence Driven Defense model" and the seven steps "identify what the adversaries must complete in order to achieve their objective" | 3.2 | ✅ | lockheedmartin.com cyber-kill-chain page, read 2026-12-07. Vendor documentation. Direct quotation |
| Zero trust "assumes there is no implicit trust granted to assets or user accounts based solely on their physical or network location" and treats authentication and authorisation as "discrete functions performed before a session to an enterprise resource is established" | 3.6 | ✅ | csrc.nist.gov SP 800-207 (Zero Trust Architecture), published **August 2020**, DOI 10.6028/NIST.SP.800-207, read 2026-12-07. Published standard. Verbatim from the abstract |
| **Assume breach** is a stated design principle of zero trust | 3.7 | ⚠ | Documented practice. The phrase does not appear in the SP 800-207 abstract read this pass; the principle is conventionally attributed to the document's tenets, which were not read. Treated as practice, not as quotation |
| Sigma is "a generic and open signature format that allows you to describe relevant log events in a straightforward manner", with rules that are shareable across platforms | 4.1 | ✅ | github.com/SigmaHQ/sigma, read 2026-12-07. Vendor documentation. Direct quotation of the repository's own description |
| **217 files** match bare `ATT&CK` (2,711 mentions); 8 match the literal `MITRE ATT&CK`; `kill chain` 3; `threat hunting` 4; `purple team` 4; `detection engineering` 4; `cyber defence`/`defense` 6; `defence in depth`/`defense in depth` 16; `zero trust` 29; `NIST CSF`/`cybersecurity framework` 10 | 1.3 | ✅ | Measurement taken by the parent of this pass over /home/ubuntu/research on 2026-12-07, case-insensitive, `*.md`, whole repository. Kind: measurement. String matches, not semantic judgements - see the caveat in 1.3 and section 15 |
| ATT&CK density top five: adversarial_ml_attacks_guide.md 231, csrf_guide.md 136, llm_development_risks_security_guide.md 103, banking/mitigant_guide.md 94, ai_llm/ai_red_teaming_guide.md 83 | 1.3 | ✅ | Same measurement. The concentration in attack catalogues and red-team guides is the evidential basis for the "labelling scheme, not defensive basis" reading |
| The kill chain appears in exactly three files, none of them a defence guide: c4isr_guide.md (2), scada_guide.md (1), threat_modeling_guide.md (1) | 1.3 | ✅ | Same measurement. Kind: measurement. Files inspected to confirm none is an operational defence guide |
| The kill chain is **linear and weak on insiders and non-linear intrusion**, and invites break-the-chain thinking that assumes every link can be held | 3.2 | Inference | This guide's argument, reasoned from the model's structure and the paper's own framing. Not a published finding, and not presented as one |
| ATT&CK is **silent on business impact, on likelihood for a specific estate, and on which techniques matter here** | 3.3 | Inference | This guide's argument. The absence is a property of a technique taxonomy, not something ATT&CK claims otherwise |
| Defence in depth **counts layers rather than independent failure modes**, and hides correlated failure through shared vendor, identity provider or administrator | 3.5 | Inference | This guide's argument. The correlated-failure mechanism is a design observation, not a measured result |
| Zero trust is **near-useless against an endpoint already held with valid credentials**, because it authenticates the request and a stolen session is an authentic request | 3.6 | Inference | This guide's argument, built on the SP 800-207 abstract's own framing of authentication as a pre-session check |
| Assume breach **assumes blast radius can be reasoned about before the breach is known**, and quietly accepts that prevention failed | 3.7 | Inference | This guide's argument |
| A noisy detection is **worse than a silent one** because it consumes the finite attention other detections depend on, and a detection's value is its **marginal** contribution | 4.2, 12.1 | Inference | This guide's economic argument. No false-positive rate, alert volume or analyst-capacity figure is quoted anywhere, deliberately |
| MTTD and MTTR can both be improved **without improving defence**, by moving the start point or reclassifying the hard incidents out of the population | 9.4 | Inference | This guide's argument. No MTTD, MTTR or dwell-time figure is quoted in this guide |
| "When a measure becomes a target, it ceases to be a good measure", attributed to **Charles Goodhart** | 9.5 | Documented practice | Attributed by name only. The original monetary-policy formulation was not read this pass; the paraphrase is the common one, not a quotation |
| Cymbal Bank, its fully coloured heatmap, its four unowned detections, its single analyst and the two-week gap | 13 | Illustrative | Fictional worked example. No real institution, vendor, regulator finding, headcount total or currency figure is asserted. The counts are properties of the example, not data |

### 14.1 What the Audit Shows

Three patterns are worth naming, because an audit that is only a table has not done its job.

**The strongest claims are the primary-source metadata and the measurements.** Every quotation from ATT&CK, NIST, Lockheed Martin and Sigma was taken from the issuing body's own page on one day, and the repository counts were taken over the file system rather than recalled. The TA0005 row is the strongest single row in the table, because it carries a created date, a modified date, a version number and two quotations that together establish something no summary could: that the catalogue changed under the coverage reports. A reader who wants to trust one part of this guide and check the rest should trust that.

**The weakest claims are the blind spots.** All five are marked *inference* and they are arguments, not findings. None of them was measured, none is a published result, and a reader who disagrees with one is disagreeing with this guide's reasoning rather than with a fact - which is the correct relationship between a reader and an argument. The reason they are marked rather than softened is that a blind-spot claim dressed as a finding is exactly the failure this guide is about.

**The argumentative claims are labelled as arguments throughout, and that labelling is the point.** The detection-economics claim, the depth-versus-breadth claim, the Goodhart application and the "catalogue as strategy" diagnosis are all this guide's position. They are stated with reasons so they can be attacked with reasons. What the guide does not do, anywhere, is attach a number to them to borrow authority it has not earned - and section 15 lists what that refusal cost.

---

## 15. What Could Not Be Verified

An honest ledger, in the order a reader is likely to need it. Each entry states what was sought, why it was not obtained, and what the reader should do.

**1. The kill chain paper's 2011 publication year and venue.** Sought: the year and the conference or journal of record, so the citation could be given in full. Not obtained: the year is not printed in the extractable text of the PDF read on 2026-12-07 - the document's header material did not render as text, and the widely cited "2011" is a secondary-source fact. What the reader should do: if the citation matters for publication, check the venue record or an indexed copy before citing 2011 as verified. The seven phases, the authors and the abstract quotations are verified and can be cited freely.

**2. Any MTTD, MTTR or dwell-time benchmark.** Sought: nothing, deliberately. This guide quotes no benchmark of this kind, and the omission is a decision rather than a failure. The sources that produce such figures are survey-based, use inconsistent definitions of the start and end of an incident, and would have been doing rhetorical work that the architectural argument in section 7 does not need. What the reader should do: if a figure is required for a business case, obtain it from a source whose population and definitions are visible, and state both alongside the number.

**3. The zero trust tenets, including assume breach, at source.** Sought: the enumeration of zero trust design principles in NIST SP 800-207, so that "assume breach" could be quoted rather than attributed. Partially obtained: the publication metadata (August 2020, DOI 10.6028/NIST.SP.800-207) and the abstract were read, and the abstract's statement about implicit trust is quoted in section 3.6 with a checkmark. The tenets themselves sit in the document body, which was not read this pass, so the claim that assume breach is a stated principle of the document carries a warning mark. What the reader should do: treat the assume-breach description in section 3.7 as documented practice and read the tenets directly if the distinction is load-bearing.

**4. The rationale for the TA0005 change.** Sought: a published changelog or release note explaining why Defense Evasion became Stealth with Defense Impairment split out, and when. Not obtained: the tactic page was read and it carries a creation date, a last-modified date of 12 May 2026 and a version of v20; the changelog was not read. What the reader should do: the guide asserts only what the page shows - the dates, the titles, the identifiers and the split - and does not assert a cause or a precise change date beyond the last-modified field. Anyone building a version-pinned coverage report should read the release notes for v20 directly.

**5. Any vendor's detection-efficacy or false-positive claims.** Sought: nothing, deliberately. No vendor efficacy figure, no false-positive rate and no comparative detection result is quoted anywhere in this guide, and no product is ranked, praised or disparaged. What the reader should do: treat any such figure encountered elsewhere as a claim about a test population, and ask what the population was before using it to justify a purchase.

**6. The repository's own counts as semantic judgements.** Sought: an accurate picture of how much this repository writes about defence versus adversary behaviour. Obtained, with a real limitation: the counts are string matches. A file that mentions ATT&CK once in a link list is counted in the 217 exactly as a file that discusses it for two hundred lines, and the density table mitigates this without removing it. A file could mention the kill chain in a passing aside and be counted among the three. What the reader should do: read the counts as an order-of-magnitude signal about where a corpus puts its words, which is what section 1.3 claims for them and no more.

**7. Whether the "fourteen tactics" framing was ever the official count.** Sought: a dated statement that the matrix previously comprised fourteen tactic columns. Not obtained: the live matrix shows fifteen, and the prior state was not read at source. The guide therefore says that earlier material commonly lists Defense Evasion as TA0005 and describes the matrix differently, without asserting a specific prior column count as verified. What the reader should do: if a coverage report's baseline depends on the count, pin the ATT&CK version rather than the count.

**8. Any relationship between detection maturity and loss.** Sought: nothing, because nothing of the kind could be established from the sources read, and the field's attempts to establish it rest on data this guide did not examine. The guide's claims about what improves defence are arguments about mechanism - attention budgets, ownership, architecture - not measured effects. What the reader should do: treat every "detection maturity reduces loss by X" statement encountered elsewhere as unverified until the population, the comparison and the definitions are visible.

The pattern across all eight is the same, and it is the pattern this guide has argued for: **the things that could be verified were verified at the issuing body, and the things that could not were marked and left in the text rather than removed.** A guide that deletes its uncertain claims reads more confidently and teaches less.

---
## 16. The Glossary, the Cross-References and the Closing Summary

### 16.1 The Glossary

Terms are defined in the sense this guide uses them. Where a term has a second common meaning that this guide rejects, the rejected sense is named.

| Term | Definition |
|---|---|
| **Catalogue** | An enumeration of things that exist or can occur, organised for lookup. Answers "what is there?" and nothing else |
| **Framework** | A structured set of outcomes or objectives for assessing posture. Answers "what should be true?" without choosing between the outcomes |
| **Methodology** | Decisions under constraint: what will be done, by whom, at what cost, and what will deliberately not be done. Has an owner and can be falsified |
| **Kill chain** | A seven-phase model of what an adversary must accomplish: reconnaissance, weaponization, delivery, exploitation, installation, command and control, actions on objectives |
| **ATT&CK** | A knowledge base of adversary tactics and techniques based on observed behaviour, with stable identifiers, maintained by MITRE. A catalogue |
| **Tactic** | The adversary's goal at a stage of an intrusion - the "why". The matrix's column headings, each with a TA identifier |
| **Technique** | A specific way of achieving a tactic - the "how". The matrix's rows, each with a T identifier |
| **Sub-technique** | A narrower variant of a technique, with a decimal identifier. The level at which detection content usually lives |
| **Detection engineering** | The discipline of building, versioning, testing, owning and retiring the logic that turns telemetry into an alert |
| **Detection-as-code** | Detection content held in a repository with review, tests and a deployment pipeline, rather than edited in a console |
| **Precision** | The share of a rule's alerts that correspond to real activity of the kind it claims to detect |
| **Recall** | The share of the real activity of that kind that the rule catches. Trades against precision |
| **False positive** | An alert on activity that is not what the rule claims to detect. The currency in which detection cost is paid |
| **Alert fatigue** | The degradation of analyst attention under alert volume, ending in correct-but-unconscious ignoring of the queue |
| **Threat hunting** | A hypothesis-driven, falsifiable search for activity no existing detection covers, producing an artefact |
| **Hypothesis** | A specific claim about adversary behaviour in this estate, with a stated condition under which it would be refuted |
| **Purple team** | The collaborative loop in which offensive action and defensive detection are run against each other so the finding becomes a rule |
| **Red team** | Adversary-simulation activity conducted to test the estate. Its output is a finding; the detection is somebody else's deliverable |
| **Defence in depth** | The arrangement of controls in layers so that one failure does not imply the next. Counts layers, not independent failure modes |
| **Zero trust** | A stance that removes implicit trust based on network location and authenticates and authorises subject and device before each session |
| **Assume breach** | A design stance treating the estate as already containing an adversary, and spending on detection, containment and blast radius |
| **MTTD** | Mean time to detect: the average elapsed time from a defined start to detection. Meaningless without the start definition and the distribution |
| **MTTR** | Mean time to respond or recover: the average elapsed time from detection to resolution. Improvable by reclassifying the hard cases |
| **MTTA** | Mean time to acknowledge: the average time from alert to a human taking ownership. A queue metric, not a security metric |
| **Containment** | The act of limiting an adversary's reach and dwell once present. Bought with architecture and standing authority, not with tools |
| **Blast radius** | The extent of what an adversary can reach from a given point of compromise. A property of arrangement, and scopable only once the compromise is known |
| **Coverage theatre** | The production of coverage artefacts - heatmaps, percentages - whose improvement does not correspond to any change in the estate |
| **Goodhart's law** | When a measure becomes a target, it ceases to be a good measure, because the measure is cheaper to optimise than the outcome |
| **Risk acceptance** | A recorded decision to carry a specific residual exposure, with an owner, a rationale and a review date. The artefact that turns a bet into a decision |

### 16.2 The Cross-References

The guides below are the ones this file depends on. Each owns something this guide uses and does not re-derive, and the boundary statement in the front matter is the contract.

- [Cybersecurity Governance Frameworks](cybersecurity_governance_frameworks_guide.md) - the **governing companion**, and the relationship is worth stating exactly: **that guide is the governing discipline; this one is the operating discipline.** It owns what each framework is for, the crosswalk and where it loses information, the policy hierarchy, risk appetite, first line versus second line and who signs a risk acceptance, control libraries and evidence, the regulatory obligation mapping, KRIs and framework drift. Sections 2.3 and 11 of this guide cite it rather than repeat it.
- [Threat Modeling](threat_modeling_guide.md) - design-time reasoning about what can go wrong in a system. It is the upstream of this guide's work: a threat model that names an attack path is the input to a detection requirement, and the kill chain appears there once, which section 1.3 notes.
- [Zero Trust Network Architecture](zero_trust_network_architecture_guide.md) - the architecture this guide treats as one of five models with a blind spot. Read it for the reference designs, the policy engine and the segmentation patterns, not for the argument about what zero trust cannot see.
- [Cybersecurity](cybersecurity_guide.md) - the survey: threat landscape, security operations, offensive security, organisation, the frameworks map and the domains map. Breadth, against this guide's single band.
- [SecOps](secops_guide.md) - the operating stack (SIEM, EDR, SOAR, MDR, threat intelligence, vulnerability management), with the **tier anatomy in section 2** and the **metric definitions in section 8**. The relationship is the one stated in the front matter: that guide describes the stack and the metric family; this guide argues about what those metrics fail to measure and why the discipline is not the tooling.
- [Beyond Zero](beyond_zero_enterprise_security_guide.md) - the second half of the zero trust material, and the place to go when the question is what comes after the perimeter is gone rather than which model to bet on.
- [AI Red Teaming](ai_llm/ai_red_teaming_guide.md) - adversarial testing of AI systems. This guide uses the red team as a role in a loop and says nothing about model attack surfaces; that guide owns them, and it is also the densest ATT&CK user in the repository after the attack catalogues (section 1.3).

### 16.3 The Closing Summary

The argument, in the order it was made.

A **catalogue enumerates** and a **framework organises**, and neither chooses. ATT&CK says so itself: it is a foundation for methodologies, not one (checkmark - attack.mitre.org, read 2026-12-07). A **methodology converts both into decisions under constraint**, and it has four properties the others lack - it allocates scarce resource, it names what it will not do, it has an owner, and it can be falsified. Only the third artefact type can be wrong in a way that costs money, which is why it is the one that gets skipped.

This repository, like the field, writes enormously more about the adversary than about the defence: 217 files cite ATT&CK and three mention the kill chain, none of them a defence guide. That imbalance is the reason this file exists, and the counts are string matches rather than judgements, which is stated in section 1.3 and again in section 15.

There are five models and each is a **bet about which layer will fail first**. The kill chain cannot see the intrusion that never arrives. ATT&CK cannot see impact, likelihood or its own version drift - and in May 2026 its own matrix presented Stealth and Defense Impairment as separate columns where earlier material has Defense Evasion, so a coverage report mapped to TA0005 before and after that date means two different things. Defence in depth counts layers, not independent failures. Zero trust authenticates the request, and a stolen session is an authentic request. Assume breach defers to detection and then assumes the detection can scope the blast radius. **Adopting a model without knowing its blind spot is how coverage theatre starts**, and no model here is declared correct.

The operating disciplines follow from that. Detection is **code**: versioned, owned, tested with positive and negative fixtures, and retired deliberately. Its cost is its false-positive load and its value is marginal, because analyst attention is the fixed budget every rule draws on. Hunting is **falsification**: a hypothesis, a refutation condition, and an artefact - and a hunt that could not have come back negative was not a hunt. Purple teaming is **translation**: finding to observable, observable to rule, rule to owner, with a rule diff as the output rather than a PDF. Resilience is **architecture**: segmentation, credential tiering, immutable backups and a tested restore, because prevention is probabilistic and the question is what happens in the sixty minutes after it fails.

The measurement section is the credibility section. Heatmaps measure a spreadsheet. Coverage percentages reward mapping breadth. MTTD and MTTR can both improve while the estate worsens. Goodhart explains why, and the replacement questions - which rule fired on a real attempt and was actioned, what did we fail to detect last quarter, what is the distribution and what is the tail - are harder to answer and worth answering. A metric with no owner and no decision attached is a ritual, and deleting it makes room for one that is not.

The money goes to breadth because breadth is demoable, and the misallocation that follows is invisible on a heatmap: the fifth layer of a well-defended asset is funded while a crown-jewel path has one unowned detection. The regulator asks to see that controls work; a methodology built on bets can show only that the bet was made deliberately, resourced and reviewed - and the artefact that makes that showing possible is the **risk acceptance**, which is the only document in this discipline that turns a bet into a decision somebody signed.

Cymbal Bank had a fully coloured heatmap, four detections on its crown-jewel path, none of them owned, and one analyst. The **artefact was complete while the capability was not**, and the acceptance - one detection with one owner and no roster cover on the payment path - was real, was made by nobody, and was written down nowhere. That is the finding.

The thesis, unchanged from section 1.4 and amended in section 13.6: modern cyber defence is a set of bets about which layer will fail first, and the artefacts cited most are catalogues rather than strategies. A methodology that cannot name where it accepted risk is decoration. So name it.

a catalogue tells you what an adversary can do; a methodology tells you what you will do when they do it, and what you have decided not to protect.
