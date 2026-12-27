# The Basel Committee as an Institution: A Committee With No Power — Membership, Governance, Consultation, and the Scorecard That Made Basel III Real — A Comprehensive Guide

*Jack Liu Shurui, Solution Architect*

*A deep-research guide on the Basel Committee on Banking Supervision (BCBS) as an institution — not on what Basel III requires. The thesis: the Basel Committee has no treaty, no court and no sanction. It writes standards that are not law, for supervisors who adopt them voluntarily, and it monitors whether they did. Its entire authority is a consultation process and a peer-review programme — and that has been enough to change the capital of every large bank in the world. This guide therefore asks how a committee with no power produces compliance: membership as leverage, consultation as legitimacy, the Core Principles as the supervisor's own standard, and the Regulatory Consistency Assessment Programme (RCAP) as the audit nobody can fail but nobody wants to fail. It cross-references the [Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md) for the rules themselves (§1 its history table, §2–§6 the instruments, minimums, RWA, leverage ratio and the 2017 finalisation), the [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) for BCBS 239, the [Regulatory Reporting Chain Guide](regulatory_reporting_chain_guide.md) for the reporting chain, the [Operational Resilience Framework Guide](operational_resilience_framework_guide.md), the [MAS Regulations & Guidelines Guide](mas_regulations_guidelines_guide.md) for how a national supervisor transposes, the [Treasury & ALM Guide](treasury_alm_guide.md) for the liquidity ratios, the [Financial Risk & Compliance Systems Guide](financial_risk_compliance_systems_guide.md) for the systems context, and the [GRC in Banking Guide](grc_in_banking_guide.md) for the control framework. Every date, count, name, title and grade in this guide was read at bis.org or in the Committee's own documents during this pass; anything that could not be verified is marked ⚠ and listed in §17.*

> **Boundary — what this guide deliberately does not cover.** This guide owns **the Committee**: who is in it, how it is governed, how a standard is made, what it has issued, how it monitors adoption, and whether its output binds anyone. The **capital rules** belong to the [Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md): the instruments (CET1, AT1, Tier 2), the minimums and buffers, RWA (credit standardised and IRB, FRTB, the operational-risk standardised measurement approach), the leverage ratio, the 2017 finalisation's calibration and the 72.5% output floor, and the Cymbal capital calculation. Its §1 carries the Basel history table; this guide dates the Committee's own steps rather than re-teaching a ratio, and it does not restate a single calibration. **BCBS 239** belongs to the [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) (its 14 principles and their numbering). The **reporting chain** belongs to the [Regulatory Reporting Chain Guide](regulatory_reporting_chain_guide.md). The **PRA/MAS-style national transposition** belongs to the [MAS Regulations & Guidelines Guide](mas_regulations_guidelines_guide.md). What is left — and it has no other home in this series — is the institution: the committee that writes the text, the oversight body it reports to, the secretariat that drafts it, the consultation that legitimises it, and the assessment programme that gives it a grade.

> **A note on what "binding" means in this guide, repeated because the whole document turns on it.** The Committee says, in its own Charter and in every media release's "Note to editors": it "does not possess any formal supranational authority" and "its decisions do not have legal force" (bis.org/bcbs/charter.htm, §3, read 27 December 2026). Nothing in this guide treats a Basel standard as law. Where this guide says a standard "binds", it means binds through a member's commitment, a supervisor's adoption, a peer review and a market's expectation — never through a court. §9 sets out the consequences; §14 prints the case that the whole thesis is a flattering description of a suggestion.

**How to read this guide.** §1 states the gap, the boundary and the thesis. §2–§4 are the machine: where the Committee came from (1974), who is in the room (45 members, 28 jurisdictions, 9 observers), and the governance chain (Committee → GHOS → the Chair, the Secretariat, four groups). §5–§6 are output: the publication types and the consultation clock, then a dated timeline of what the Committee has actually issued, including the non-capital standards a reader may not expect. §7–§8 are the two products that make the thesis work — the Basel Framework for banks and the Core Principles for supervisors — and RCAP, the assessment programme that grades adoption. §9 answers the legal-force question and prints the counter-argument. §10 places the Committee among its neighbours. §11–§12 are the criticism and the implementation record, with the 2026 numbers. §13 is the agenda as it stands in December 2026. §14 is the case against the thesis, as strongly as the evidence allows. §15 is a Cymbal Bank worked example, labelled illustrative. §16 is the claims audit, §17 the honest gaps, glossary, cross-references and sign-off. Every section stands alone.

## Table of Contents

1. [Overview: The Gap, the Boundary, the Thesis](#1-overview-the-gap-the-boundary-the-thesis)
2. [Origin: 1974, Herstatt, and a Name That Changed](#2-origin-1974-herstatt-and-a-name-that-changed)
3. [Membership: Who Is in the Room](#3-membership-who-is-in-the-room)
4. [Governance: GHOS, the Chair, the Secretariat, Four Groups](#4-governance-ghos-the-chair-the-secretariat-four-groups)
5. [How a Standard Is Made](#5-how-a-standard-is-made)
6. [What It Has Issued: A Dated Timeline](#6-what-it-has-issued-a-dated-timeline)
7. [The Two Products: The Framework for Banks, the Core Principles for Supervisors](#7-the-two-products-the-framework-for-banks-the-core-principles-for-supervisors)
8. [RCAP: The Audit Nobody Can Fail](#8-rcap-the-audit-nobody-can-fail)
9. [Is It Binding? The Legal-Force Question](#9-is-it-binding-the-legal-force-question)
10. [The Neighbours: FSB, G20, IMF, IOSCO, IAIS, FATF](#10-the-neighbours-fsb-g20-imf-iosco-iais-fatf)
11. [The Criticism: A Competent Adversary's Case](#11-the-criticism-a-competent-adversarys-case)
12. [The Implementation Record in 2026](#12-the-implementation-record-in-2026)
13. [On the 2026 Agenda](#13-on-the-2026-agenda)
14. [The Case Against the Thesis](#14-the-case-against-the-thesis)
15. [A Cymbal Bank Worked Example: One Standard's Journey](#15-a-cymbal-bank-worked-example-one-standards-journey)
16. [Claims Audit](#16-claims-audit)
17. [What Could Not Be Verified, Glossary, Cross-References, The Close](#17-what-could-not-be-verified-glossary-cross-references-the-close)

---

## 1. Overview: The Gap, the Boundary, the Thesis

### 1.1 The gap

The series has a guide on Basel capital and it is thorough: instruments, minimums, buffers, RWA, leverage, the 2017 finalisation, the Cymbal capital calculation. It answers "what does the rule say". It does not answer a question a competent banker asks one level up, and which no file in this corpus owns: **who writes the rule, and why does anybody obey it?**

That question has a factual answer that is stranger than the rulebook. The Basel Committee on Banking Supervision has no treaty behind it. It is not an international organisation with legal personality; the Bank for International Settlements (BIS) hosts its secretariat, but the Committee is not the BIS and the BIS is not a regulator. Its standards are not law in any jurisdiction until a national authority makes them law, and a national authority is free not to (the Committee's own standards page says members "are committed to implementing and applying standards in their jurisdictions within the time frame established by the Committee" — a commitment, which is a promise, not a power). Yet the effect is close to universal: the capital, the liquidity and the disclosure of every large bank in the world are shaped by documents that a committee of central bankers agreed by consensus in Basel.

So the interesting object is not the ratio. It is the machinery that turns a committee's paper into a bank's capital calculation. That machinery has four parts, and each has a name and a date: **membership** (45 members from 28 jurisdictions — bis.org/committees/bcbs/overview, read 27 December 2026), **consultation** (normally 90 calendar days, compulsory for standards — Charter §17), **the Core Principles** (29 principles, April 2024, used by the IMF and World Bank as the benchmark for their Financial Sector Assessment Program), and **RCAP** (established 2012; four grades; a published report per jurisdiction).

### 1.2 The thesis

**The Basel Committee has no treaty, no court and no sanction. It makes standards that are not law, for supervisors who adopt them voluntarily, and it monitors whether they did. Its entire authority is a consultation process and a peer-review programme — and that is enough to have changed the capital of every large bank in the world.**

Four claims follow, and the rest of this guide is the evidence for them.

First, **membership is the leverage**. Being in the room means committing in advance to implement what the room agrees, within a timeframe the room sets: the Charter's §5 lists seven commitments members accept, including implementing standards "within the pre-defined timeframe established by the Committee", undergoing peer review, and promoting "the interests of global financial stability and not solely national interests". Fifteen jurisdictions that are not members sit on the Basel Consultative Group, and their supervisors are invited to a process that has already decided the shape of the answer. The excluded apply the rule anyway, because their banks compete with banks that do.

Second, **consultation is the legitimacy**. The Committee's public consultation is not a formality: it is compulsory for standards (Charter §17), it usually runs 90 days, and the responses are published. Consultation is how a committee with no electoral mandate earns the right to be described as a standard setter rather than a caucus. It is also why the Committee's output is so often a compromise: a draft read by the industry, the supervisors of non-members, the IMF and the World Bank comes back different — the 2024 Core Principles were changed in six named areas after a July 2023 consultation, and the Committee lists them.

Third, **the Core Principles are the supervisor's own standard**. The Basel Framework constrains banks; the Core Principles constrain supervisors. That inversion is the cleverest part of the design: the rules the Committee is least able to enforce (how a supervisor should behave) are the ones a second institution — the IMF and World Bank, through the Financial Sector Assessment Program — is paid to assess, country by country, with a published Detailed Assessment Report and a grade per principle. A supervisor in an IMF programme is graded against a standard written by a committee of its peers.

Fourth, **RCAP is the audit nobody can fail but nobody wants to fail**. The Regulatory Consistency Assessment Programme does not sanction. It grades, publishes, and schedules follow-ups ("Post RCAP follow up (self reporting)" in the page's own words). The grade is not a fine; it is a public comparison against a minimum standard, and the Committee publishes the methodology that makes the comparison reproducible: "Regulation is compliant", "largely compliant", "partially non-compliant", "non-compliant", each defined by the assessed impact of deviations on "financial stability or the international level playing field".

**Corollary, stated plainly because it is the sentence this guide exists to make:** *the Committee's most important output is not a rule but a scorecard, and its most contested question is not a ratio but who is in the room.*

### 1.3 What is the Basel Committee, in one paragraph a banker would accept

The Basel Committee on Banking Supervision is a standing committee of banking supervisors and central bankers from 28 jurisdictions and 45 institutions, founded at the end of 1974 by the central bank Governors of the Group of Ten and permanently seated at the Bank for International Settlements in Basel, whose secretariat drafts its papers. It writes the Basel Framework — the standards for capital, liquidity, large exposures, disclosures and the rest that national authorities turn into law — and the Core Principles for effective banking supervision, which grade the supervisors themselves. It reports to an oversight body of governors and heads of supervision (the GHOS), decides by consensus, and has no legal power over anyone: its decisions "do not have legal force" (Charter §3). Its authority is that its members promise to implement what it agrees, that non-members are consulted and invited to align, and that implementation is watched — by the Committee's own RCAP and by the IMF and World Bank's FSAP. It is, in its own words, "the primary global standard setter for the prudential regulation of banks" and "a forum for regular cooperation on banking supervisory matters" (bis.org/committees/bcbs/overview, read 27 December 2026). It is not a regulator. It has never supervised a bank.

### 1.4 What a banker should take from this, and what is new here

Nothing in this guide is invented. The dates, counts and quotations are the Committee's, its oversight body's and its assessors'. What is new is the assembly: the four-part mechanism of §1.2 read against the primary record, with the numbers as they stood on 27 December 2026 — 45 members, 28 jurisdictions, 9 observers, 14 standards in the Framework, 29 Core Principles, four grades, 820 publications on the site, 47% of member jurisdictions with the final Basel III package in force, and a Chair who says the Committee's regulatory outputs are searched "over 2,500%" more than its supervisory ones (30 September 2026).

Because the guide's argument is structural, it also has to print the case against itself: a committee with no power is a committee whose output is a suggestion, and a scorecard measures the adoption of text rather than the safety of institutions. §14 does that at length, and it does not resolve it.

---

## 2. Origin: 1974, Herstatt, and a Name That Changed

### 2.1 The founding sentence, and what it does not say

The Committee's own history page is one page long and starts with this sentence, which is the closest thing to an authoritative founding record that exists:

> "The Basel Committee - initially named the Committee on Banking Regulations and Supervisory Practices - was established by the central bank Governors of the Group of Ten countries at the end of 1974 in the aftermath of serious disturbances in international currency and banking markets (notably the failure of Bankhaus Herstatt in West Germany)."

(bis.org/bcbs/history.pdf, "History", read 27 December 2026.)

Three facts are in that sentence and worth separating. **The founding body was not the Committee**: it was the central bank Governors of the Group of Ten, who established a committee of their subordinates. **The date is "the end of 1974"**, not a day. **The original name was "Committee on Banking Regulations and Supervisory Practices"** — a committee about regulations *and* supervisory practices, which is exactly the pairing that later split into the two products of §7. The page also states the Committee is "headquartered at the Bank for International Settlements in Basel" and that "the Committee's first meeting took place in February 1975, and meetings have been held regularly three or four times a year since."

### 2.2 The proximate cause: Bankhaus Herstatt

The BIS names one failure: Bankhaus Herstatt, a Cologne bank, in West Germany. The mechanism the Committee's own page does not describe is the one every account of the founding gives — that Herstatt's closure was announced during the German banking day, after counterparties had paid Deutschmarks to it but before its dollar leg settled when New York opened, leaving banks on the other side of foreign-exchange trades with a paid-away leg and no delivery. ⚠ The BIS pages read in this pass confirm the failure and its role as the proximate cause but do not state the closure date or the settlement-timing mechanism; the frequently cited date of 26 June 1974 and the detailed mechanism are therefore flagged here and in §16, and are not relied on for any later claim.

What the BIS record does support is the structural point: the Committee was created to close a gap in **cross-border supervisory coverage**, not to set a capital ratio. That was the first job, and it produced the first output.

### 2.3 The first output: the 1975 Concordat, and its 1983 revision

> "At the outset, one important aim of the Committee's work was to close gaps in international supervisory coverage so that (i) no banking establishment would escape supervision; and (ii) supervision would be adequate and consistent across member jurisdictions. A first step in this direction was the paper issued in 1975 that came to be known as the 'Concordat'."

(bis.org/bcbs/history.pdf, "Laying the foundation".)

The Concordat "set out principles for sharing supervisory responsibility for banks' foreign branches, subsidiaries and joint ventures between host and parent (or home) supervisory authorities". It is the ancestor of everything: the home-host split that still governs cross-border bank supervision was a 1975 allocation of responsibility between supervisors who had no power to compel each other. In **May 1983** it was "revised and re-issued as *Principles for the supervision of banks' foreign establishments*". Three further steps are dated on the same page: an April 1990 supplement on *Exchanges of information between supervisors of participants in the financial markets*; **July 1992**, when certain Concordat principles were "reformulated and published as the *Minimum standards for the supervision of international banking groups and their cross-border establishments*" — and, in the sentence that shows the mechanism the thesis describes, "These standards were communicated to other banking supervisory authorities, which were invited to endorse them"; and **October 1996**, a report on *The supervision of cross-border banking* drawn up with non-G10 supervisors, "subsequently endorsed by supervisors from 140 countries".

Read that sequence again, because it is the whole method in miniature: a paper, then a revision, then a supplement, then a set of minimum standards circulated for endorsement, then a report endorsed by 140 countries. No treaty appears at any point.

### 2.4 The name: when "Supervision" replaced "Regulations and Supervisory Practices"

The history page says the Committee was "initially named the Committee on Banking Regulations and Supervisory Practices" and does not date the change. This pass could date it only between two documents, and the inference is worth stating precisely rather than repeating the folklore:

- The **July 1988** Basel I text is published under the cover **"Basle Committee on Banking Supervision"**, and its footnote 1 defines the Committee's membership as "representatives of the central banks and supervisory authorities of the Group of Ten countries (Belgium, Canada, France, Germany, Italy, Japan, Netherlands, Sweden, Switzerland, United Kingdom, United States) and Luxembourg" (bis.org, the 1988 Accord PDF, read 27 December 2026).
- The **1975 Concordat** and the **May 1983** revised Concordat are the documents of the earlier era; the brief's hypothesis of a 1975–1988 use of the old name is consistent with the 1988 evidence.

⚠ The precise date of the renaming was not found at bis.org; what is verified is the earlier name (history page), the later name on the 1988 Accord's cover, and the 1988 footnote's membership list. The Committee's own history page and the 1988 Accord are the two ends of the interval; the middle is not documented on the pages read. This is the first of several places where the guide refuses to invent a day.

### 2.5 Why the founding still matters in 2026

Two things from 1974 are still operative. The first is that **the Committee is a committee of a parent body** — then the G10 Governors, now the GHOS (§4) — and it seeks endorsement for major decisions. The second is that **its mandate was supervision, not regulation**. The current Chair made the point brutally in 2026: "This brings me back to the full name of the Basel Committee. We are not the Basel Committee on Banking Regulation. We are the Basel Committee on Banking Supervision." (Erik Thedéen, 30 September 2026, 24th International Conference of Banking Supervisors, Bali.) It is a useful corrective to a market that treats "Basel" as a synonym for a capital ratio.

### 2.6 The origin, dated

| Year | Step | Source |
|---|---|---|
| End of 1974 | Established by the central bank Governors of the Group of Ten, after "serious disturbances in international currency and banking markets (notably the failure of Bankhaus Herstatt)" | bis.org/bcbs/history.pdf |
| February 1975 | First meeting | bis.org/bcbs/history.pdf |
| 1975 | First output: the paper "that came to be known as the Concordat" | bis.org/bcbs/history.pdf |
| May 1983 | Concordat revised and re-issued as *Principles for the supervision of banks' foreign establishments* | bis.org/bcbs/history.pdf |
| July 1988 | Basel I, published under the name "Basle Committee on Banking Supervision" | 1988 Accord PDF, cover and footnote 1 |
| April 1990 | Supplement on exchanges of information between supervisors | bis.org/bcbs/history.pdf |
| July 1992 | *Minimum standards for the supervision of international banking groups and their cross-border establishments* | bis.org/bcbs/history.pdf |
| October 1996 | *The supervision of cross-border banking*, endorsed by supervisors from 140 countries | bis.org/bcbs/history.pdf |
| September 1997 | *Core Principles for effective banking supervision*, 25 principles | bis.org/bcbs/history.pdf |
| 2009 and 2014 | Membership expanded (see §3) | bis.org/committees/bcbs/governance |
| April 2024 | Core Principles revised to 29 principles | bis.org/bcbs/publ/d573.htm |

## 3. Membership: Who Is in the Room

### 3.1 The number, and the sentence that carries it

The overview page states it in one sentence:

> "The Basel Committee on Banking Supervision (BCBS) is the primary global standard setter for the prudential regulation of banks and provides a forum for regular cooperation on banking supervisory matters. Its 45 members comprise central banks and bank supervisors from 28 jurisdictions."

(bis.org/committees/bcbs/overview, read 27 December 2026.)

The governance page repeats it and adds the composition rule and the observers: "The Basel Committee comprises 45 members from 28 jurisdictions, consisting of central banks and authorities with formal responsibility for the supervision of banking business. Additionally, the Committee has nine observers including central banks, supervisory groups, international organisations and other bodies. The Committee expanded its membership in 2009 and again in 2014." (bis.org/committees/bcbs/governance, read 27 December 2026.)

One check a careful reader can run: the governance page's membership table lists **28 jurisdiction rows**, and the institutional representatives in those rows sum to **45**. The arithmetic is 14 jurisdictions represented by two institutions (Australia, Canada, China, the European Union, France, Germany, Indonesia, Japan, Korea, Mexico, Sweden, Switzerland, Türkiye, the United Kingdom), one represented by four (the United States: the Federal Reserve Board, the Federal Reserve Bank of New York, the OCC and the FDIC), and 13 represented by one — 14×2 + 4 + 13 = 45. *This guide counted the 28 rows and summed the institutional entries in the table read on 27 December 2026; the "45" in the overview page is therefore not a claim about 45 jurisdictions.*

### 3.2 How the list is composed: central banks *and* supervisors

The composition rule is the first thing to understand about the Committee, because it explains why the paper and the supervision of banks have never been separable in Basel. A member is either "a central bank" or "an authority with formal responsibility for the supervision of banking business" (Charter §4: "BCBS members include organisations with direct banking supervisory authority and central banks"). The membership table shows what that means in practice: Germany is the Bundesbank *and* BaFin; the United Kingdom is the Bank of England *and* the Prudential Regulation Authority; the United States is the Federal Reserve Board *and* the New York Fed *and* the OCC *and* the FDIC; the European Union is the ECB *and* the ECB's Single Supervisory Mechanism; China is the People's Bank of China *and* the National Financial Regulatory Administration; Singapore is the Monetary Authority of Singapore alone.

That composition is why the Committee can write a capital standard (for banks) and a supervisory standard (for supervisors) and expect both to land: the same delegation contains the people who make the rule and the people who inspect against it. It is also why the Committee can never be described as a club of finance ministries — no finance ministry sits on it.

### 3.3 From the Group of Ten to 27 to 28

The membership has been expanded twice by the Committee's own account (2009 and again in 2014), and the record lets a reader date the first expansion quite precisely without trusting a secondary source:

- The **July 1988** Basel I text defines the Committee as representatives of the central banks and supervisory authorities of the Group of Ten — "Belgium, Canada, France, Germany, Italy, Japan, Netherlands, Sweden, Switzerland, United Kingdom, United States" — *and Luxembourg* (1988 Accord, footnote 1). That is **11 jurisdictions**.
- The **12 September 2010** GHOS media release, describing the Basel III agreement, lists the Committee's membership as: "Argentina, Australia, Belgium, Brazil, Canada, China, France, Germany, Hong Kong SAR, India, Indonesia, Italy, Japan, Korea, Luxembourg, Mexico, the Netherlands, Russia, Saudi Arabia, Singapore, South Africa, Spain, Sweden, Switzerland, Turkey, the United Kingdom and the United States" — **27 jurisdictions** (bis.org media release, 12 September 2010, read 27 December 2026).

⚠ The familiar formulation "expanded from 12 to 27 jurisdictions in 2009" was not found in those words at bis.org in this pass. What is verified: the 1988 list of 11 jurisdictions; the governance page's "expanded its membership in 2009 and again in 2014"; and a 2010 GHOS release listing 27. The "11 → 27, with a 2009 expansion" is the inference from those three facts, not a quotation.

### 3.4 Who is not in the room

Membership is the leverage of §1.2, so the exclusion is the point. Read against the membership table of 27 December 2026, the following are **absent as members**: Ireland, Finland, Denmark, Norway, Austria, Poland, New Zealand, Israel, and Chinese Taipei; the United Arab Emirates, Malaysia and Chile appear as **observers**, not members. Several of the absent jurisdictions (Austria, Denmark, Israel, New Zealand, Norway, Poland) do appear in the Basel Consultative Group's institution table on the same page — the outreach body described in §4.5 — and Ireland and Chinese Taipei appear in neither table read.

This is stated as an observation about two lists read on one day, not as a judgement about who ought to be a member. But it is the empirical content of the guide's corollary: **the most contested question is not a ratio but who is in the room** — because the room's members committed in advance to implement what the room agrees (Charter §5), and the room's non-members did not.

### 3.5 The nine observers

The governance page lists the observers. They are a mixed bag of three central banks and six bodies, and the mix is itself informative:

- **Central banks / supervisors:** Chile (Banking and Financial Institutions Supervisory Agency), Malaysia (Central Bank of Malaysia), United Arab Emirates (Central Bank of the UAE).
- **Supervisory groups and other bodies:** the Bank for International Settlements; the Basel Consultative Group; the European Banking Authority; the European Commission; the Financial Stability Board; the International Monetary Fund.

⚠ The overview's "nine observers" resolves to three plus six on the governance page's two tables; this guide did not find a separate numbered list of observers at bis.org. Note what is **not** on the observer list: the World Bank (which is, however, an institution represented in the Basel Consultative Group), IOSCO, IAIS and FATF. The World Bank's role arrives through the FSAP and the Core Principles (§7, §10) rather than through an observer's chair.

### 3.6 The Committee and the G20: who mandates whom

The relationship is often described loosely, so it is worth stating only what the documents say.

- **The G20 does not appoint the Committee and cannot instruct it.** The Committee reports to the GHOS (Charter §6). Its work programme "is endorsed by the Group of Governors and Heads of Supervision and is developed under the direction of the Committee Chair" (bis.org/committees/bcbs/work-programme).
- **The G20 endorses, and receives reports.** The November 2010 G20 Leaders' Summit in Seoul endorsed the new capital and liquidity standards (history page); the September 2010 GHOS release said the reforms "will be presented to the Seoul G20 Leaders summit in November"; and the Committee "regularly updates the G20, through the Financial Stability Board (FSB), on member jurisdictions' progress towards implementing the Basel III standards" (bis.org/committees/bcbs/standards). RCAP's own handbook adds the political fact: full, timely and consistent implementation "has been repeatedly affirmed by the G20 leaders, and the Group of Central Bank Governors and Heads of Supervision since the Great Financial Crisis" (RCAP Handbook, November 2025, §1.1).
- **So the mandate is political, not legal.** G20 leaders endorse; GHOS directs and appoints; the Committee drafts and decides by consensus; national authorities legislate. No step in that chain is a treaty, and §9 explains why that matters.

### 3.7 The membership question as the Committee itself frames it

Two sentences on the governance page do more work than a page of commentary. First: "In accepting new members, due regard will be given to the importance of their national banking sectors to international financial stability. The Committee will make recommendations to its oversight body, the Group of Governors and Heads of Supervision, for changes in BCBS membership." (Charter §4.) A seat is therefore a function of the size of a national banking sector — a fact that both explains the 45 and is the strongest evidence for the criticism in §11 that the room is composed of the largest banks' home supervisors.

Second: "BCBS membership and observer status will be reviewed periodically" (Charter §4). The Committee's own charter contemplates that the room can change, and does not say how often.

---

## 4. Governance: GHOS, the Chair, the Secretariat, Four Groups

### 4.1 The chain

The governance page states the chain in two sentences: "The governance structure of the Basel Committee comprises a chair, standing groups focused on risk assessment, supervision, standard-setting and outreach, and the Secretariat hosted by the BIS. The BCBS reports to the Group of Central Bank Governors and Heads of Supervision (GHOS) - its oversight body - and seeks its endorsement for major decisions." (bis.org/committees/bcbs/governance.)

Four things sit under that sentence: the **Committee** ("the ultimate decision-making body of the BCBS", Charter §8), the **GHOS** (the oversight body, §6), the **Chair** (§10), and the **Secretariat** (§11). The BIS's own governance page describes the same chain from the other end: "The Group of Governors and Heads of Supervision (GHOS) provides oversight to the Basel Committee on Banking Supervision (BCBS). The GHOS comprises the central bank Governors and non-central bank heads of supervision from BCBS member jurisdictions." (bis.org/about/organisation/overview, read 27 December 2026.) The BIS hosts six committees; the GHOS oversees the BCBS; the FSB, IAIS and IADI are "BIS-hosted associations" with "a separate legal identity and its own governance arrangement" — a distinction that matters in §10.

### 4.2 The GHOS: what it is, what it is not, and what could not be dated

What the Charter gives the GHOS (§6): it "is the oversight body of the BCBS"; the BCBS "reports to the GHOS and seeks its endorsement for major decisions"; and the GHOS is looked to to (i) approve the Charter and amendments, (ii) "provide general direction for the BCBS work programme", and (iii) "appoint the BCBS Chair from among its members" — with a continuity rule: if the Chair ceases to be a GHOS member before the end of the term, a new Chair is appointed and "until a new Chair has been appointed, the Secretary General assumes the Chair's functions".

Who is in it: "central bank Governors and non-central bank heads of supervision from BCBS member jurisdictions" (BIS organisation overview; governance page). It therefore contains people who are *not* the Committee's delegates — heads of supervision who are not central bank governors, and governors — which is why it can overrule a drafting compromise the Committee could not settle. The record shows exactly that: the Basel III calibration was announced by the GHOS on 12 September 2010, with the GHOS Chairman (then Jean-Claude Trichet, President of the European Central Bank) and the Committee's Chairman (then Nout Wellink) each quoted on the same release.

Its own chair is distinct from the Committee's. In September 2010 the release names "Mr Jean-Claude Trichet, President of the European Central Bank and Chairman of the Group of Governors and Heads of Supervision"; a February 2022 GHOS release refers to beginning "the process for selecting the Chair of the Group of Governors and Heads of Supervision to succeed François Villeroy de Galhau"; and the March 2026 GHOS release's note states that "The Group of Central Bank Governors and Heads of Supervision is chaired by Tiff Macklem, Governor of the Bank of Canada."

⚠ Three things could not be pinned at bis.org in this pass and are stated as gaps rather than filled: (i) the **date the GHOS was established** — the charter, the governance page and the BIS organisation page all describe it without dating it, and the earliest GHOS media release located was the 12 September 2010 one; the commonly repeated "2009" pairing with the 2009 membership expansion is therefore flagged, not asserted; (ii) the **full list of past GHOS chairs**; (iii) the GHOS's own terms of reference (there is no separate GHOS charter page reachable from the pages read). The 2010 release calls the GHOS "the governing body of the Basel Committee" while the current pages call it "the oversight body" — a change of adjective with no dated document explaining it.

### 4.3 The Chair: appointments, terms, and a table with a gap

The Chair "is appointed by the GHOS for a term of three years that can be renewed once" (Charter §10.1; governance page). The responsibilities are convening and chairing meetings, monitoring the work programme and giving operational guidance between meetings, reporting to the GHOS "when appropriate", and being "the principal spokesperson for the BCBS" (Charter §10.2).

The current Chair is **Erik Thedéen, Governor of Sveriges Riksbank**. The appointment announcement is dated **13 May 2024**, and states that he "succeeds Pablo Hernández de Cos, who has chaired the Committee since March 2019" and that "Mr Thedéen's term starts on 11 June 2024 for three years, renewable once" (bis.org media release, 13 May 2024). The governance page's portrait caption reads "Erik Thedéen — Chair of the Basel Committee on Banking Supervision".

The Committee's own list of past chairs, reproduced as the governance page gives it (read 27 December 2026), is:

| Chair | Institution | Term |
|---|---|---|
| Sir George Blunden | Executive Director, Bank of England | 1974–1977 |
| Peter Cooke | Associate Director, Bank of England | 1977–1988 |
| Huib J Muller | Executive Director, Netherlands Bank | 1988–1991 |
| E Gerald Corrigan | President, Federal Reserve Bank of New York | 1991–1993 |
| Tom de Swaan | Executive Director, Netherlands Bank | 1993–1997 |
| William J McDonough | President, Federal Reserve Bank of New York | 1998–2003 |
| Jaime Caruana | Governor, Bank of Spain | 2003–2006 |
| Nout Wellink | President, Netherlands Bank | 2006–2011 |
| Stefan Ingves | Governor, Sveriges Riksbank | 2011–2019 |
| Pablo Hernández de Cos | Governor, Bank of Spain | 2019–2024 |

Three observations a careful reader should make, because they are facts about the record rather than about the Committee. First, the page prints Stefan Ingves's term as "2011-1019" — a typographical error on the live page for 2019, worth knowing if you cite it. Second, the table jumps from Tom de Swaan's term ending in 1997 to William McDonough's starting in 1998, leaving a gap the page does not explain. Third, **the names that circulate in some secondary histories — Alexandre Lamfalussy and Wim Duisenberg — do not appear on the Committee's list of past chairs**; this guide asserts no chair that the page does not name. The list also shows the Chair has been held by the Bank of England (1974–1988), the Netherlands Bank (1988–1991, 1993–1997, 2006–2011), the New York Fed (1991–1993, 1998–2003), the Bank of Spain (2003–2006, 2019–2024) and the Riksbank (2011–2019) — a rotation among a small set of large-central-bank governors that §11 returns to.

### 4.4 The Secretariat and the Secretary General

The Secretariat "is provided by the Bank for International Settlements (BIS)" and supports the Committee, the Chair and the groups (Charter §11; governance page). Its Charter-stated duties are operational: support and information flow, coordination across groups, "maintaining contact between BCBS members and non-member authorities", supporting cooperation with other institutions, maintaining the records and administering the website. The staffing rule is the interesting one: "The Secretariat is staffed mainly by professional staff, mostly on temporary secondment from BCBS members" (Charter §11). A secretariat on secondment from the institutions it writes standards for is a governance fact, not a footnote.

The Secretary General "reports to the Chair and directs the work of the Secretariat", manages its resources, and assists the Chair externally; he or she "is selected by the Chair on recommendation of a selection panel comprising BCBS and/or GHOS members and a senior representative of the BIS", for a term "typically three years with the potential to be extended" (Charter §11.2).

The current Secretary General is **Ben Gully**, who "became Secretary General of the Basel Committee on 14 August 2026"; before that he was Deputy Superintendent at Canada's Office of the Superintendent of Financial Institutions, and previously APRA's Chief Risk Officer (bis.org/author/ben-gully, read 27 December 2026). His predecessor, **Neil Esho**, is listed as "Former Secretary General, BCBS"; his author page records that he "joined the Basel Committee Secretariat in April 2006" and lists his last speech in the role as "Just get it done", 10 December 2025. ⚠ The Committee's pages do not publish a list of past Secretaries General, and this guide therefore names no Secretary General before Esho.

### 4.5 The four standing groups

The governance page is explicit that the permanent internal structure is four groups, supported by working groups:

- **Risks and Vulnerabilities Assessment Group (RVG)** — "leads the Committee's work on the monitoring and assessment of risks and vulnerabilities that could impact the resilience of the global banking system". Co-chairs: Cornelia Holthausen (European Central Bank) and Fabrizio López Gallo Dey (Bank of Mexico).
- **Supervisory Cooperation Group (SCG)** — "leads the Committee's work on strengthening supervision of banks worldwide and promoting strong and effective supervisory cooperation on cross-border banking issues". Co-chairs: Emmanuelle Assouan (Prudential Supervision and Resolution Authority, ACPR) and Todd Vermilyea (Board of Governors of the Federal Reserve System).
- **Policy and Standards Group (PSG)** — "leads the Committee's work on the development and implementation of common prudential standards with the aim of ensuring a level playing field among internationally active banks". Co-chairs: Arthur Yuen (Hong Kong Monetary Authority) and Sharon Donnery (European Central Bank Single Supervisory Mechanism). RCAP is overseen by the PSG, "which is responsible for developing and maintaining the assessment methodology described in this Handbook, with support from the Secretariat" (RCAP Handbook, November 2025, §1.1) — a fact that matters in §8.
- **Basel Consultative Group (BCG)** — "provides a forum for deepening the Committee's engagement with supervisors around the world on banking supervisory issues", gathering "senior representatives from various countries, international institutions and regional groups of banking supervisors that are not members of the Committee". Co-chairs: Denzel Bostander (South African Reserve Bank) and John Aspden (Group of International Finance Centre Supervisors).

The Charter names a wider vocabulary than the four groups: "groups, working groups, virtual networks and task forces" (§9), where working groups "consist of experts from BCBS members that support the technical work of BCBS groups", virtual networks "serve as an expert group that are called upon as needed" and whose "primary function is to monitor existing policies", and task forces are time-limited, sometimes at "high level" (Charter §9.1–9.4).

⚠ The brief for this guide anticipated named expert groups (accounting, audit, risk management, cross-border resolution, legal experts). The governance page read on 27 December 2026 names the four groups above and nothing else by name; an "Accounting Experts Group" or "Audit Experts Group" may exist inside the working-group layer, but was not found on the governance page in this pass and is not asserted here.

### 4.6 How the Committee decides, meets and plans

- **Consensus, not votes.** "Decisions by the Committee are taken by consensus among its members." (Charter §8.4.) This single sentence disposes of a great deal of the criticism in §11: there are no votes to publish. It also means a single member can, in principle, hold the table — a fact §14 uses against the thesis.
- **Three meetings a year, generally.** "The Committee generally meets three times every year. However, the Chair can decide to hold additional or fewer meetings as necessary." (Charter §8.2.) The history page records three or four a year since 1975; the difference is the Committee's own.
- **Who attends.** All members and observers "are entitled to appoint one representative"; representatives "should be senior officials of their organisations and should have the authority to commit their institutions", at the level of head of banking supervision, head of banking policy, central bank deputy governor or equivalent (Charter §8.3). The phrase "authority to commit their institutions" is the hinge of §9: the person in the room can bind the institution they come from, and the institution they come from has promised to implement.
- **A two-year work programme, endorsed by the GHOS.** "The Basel Committee maintains a two-year work programme that outlines the strategic priorities for its policy, supervisory and implementation activities. The programme is endorsed by the Group of Governors and Heads of Supervision and is developed under the direction of the Committee Chair." (work-programme page.) The 2025/26 themes are Basel III implementation; risk assessment and safeguarding resilience; digitalisation of finance; and liquidity (§13).
- **A wider conference.** The International Conference of Banking Supervisors (ICBS) is biennial since 1979 and is where the Core Principles revisions are endorsed: "Over 220 central bankers and banking supervisors representing more than 90 jurisdictions met on 24–25 April in Basel for the 23rd International Conference of Banking Supervisors" (bis.org media release, 25 April 2024) — the body that endorsed the 2024 Core Principles is not the 45-member Committee but a conference of 90-plus jurisdictions. That is the Core Principles' claim to universality, and §7 explains why it is the Committee's most effective instrument.

## 5. How a Standard Is Made

### 5.1 The vocabulary: ten publication types, and a ladder of verbs

The publications page does not just list documents; it publishes its own taxonomy — ten series with counts as they stood on 27 December 2026: BCBS Newsletters (25), BCBS Working Papers (40), Consultative documents (198), FAQs (31), Guidelines (99), Implementation reports (150), Others (82), QIS (50), Sound practices (48), Standards (94) — "Displaying 1-10 of 820". The statuses are a second taxonomy: Current (304), Superseded (221), Closed (196), Consolidated (74), Open (3), Consultative (2), Modified (2), Forthcoming (1) as they stood on 27 December 2026. A reader who wants to know whether a Committee document is a rule, a hint or a report has to read which series it sits in.

The page's own definitions are where the power is visible, because they are a ladder of verbs rather than a single word "binding":

- **Standards**: "designed to provide a common set of requirements in banking regulation and supervision for internationally active banks. **Full implementation of the Committee's standards by BCBS members is expected.** However, as BCBS standards constitute minimum requirements BCBS members may decide to go beyond them, including by applying them to a broader group of banks."
- **Guidelines**: "supplement standards in many areas, including risk management, corporate governance, anti money laundering and supervisory cooperation. BCBS members **are encouraged** to adopt guidelines, particularly with respect to internationally active banks."
- **Sound practices**: "describe observed practices to promote common understanding and improve supervisory or banking practices. Committee members and banks **are encouraged to compare** these practices with those applied in their own jurisdictions."
- **Implementation reports**: "progress being made to implement agreed reforms in accordance with the required timelines, detailed assessments of national regulations against agreed international standards and reviews of the consistency in the application of those regulations to individual banks."
- **FAQs**: "clarify the intended interpretation of the standards and promote their consistent global implementation."
- **Consultative documents**: "published by the Committee to seek feedback from interested parties on policy proposals."
- **QIS**: results of "data collection exercises conducted by the Committee to assess the impact on banks of its agreed or proposed standards".
- **Working papers**: "the views expressed in the working papers are those of their authors and do not represent the official views of the Committee, its member institutions or the BIS."

(bis.org/committees/bcbs/publications, "Description of publication types, statuses and timeline", read 27 December 2026.)

Note two things that surprise practitioners. First, **a "guideline" is a weaker instrument by the Committee's own vocabulary — and yet BCBS 239, the risk-data-aggregation standard whose implementation the ECB has examined bank by bank since 2016, is classified on bis.org as a Guideline** (bis.org/publ/bcbs239.htm: "Series: Guidelines", published 9 January 2013), as are the 2008 liquidity principles and the 2022 climate principles. The category name does not determine the bite. Second, **FAQs are where interpretation lives**: staff-level answers displayed under the very paragraph they interpret, which the consolidated version of the Framework shows inline.

### 5.2 The consultation clock, and two documents that prove it

The consultation rule is in the Charter, which is the closest thing the Committee has to a constitution:

> "The consultation period shall normally last 90 calendar days, but could exceptionally be shorter or longer. The consultation period for technical amendments to standards shall normally last 45 calendar days, but could exceptionally be shorter or longer. As a general rule, responses to public invitations for comments shall be published on the BCBS website, unless confidential treatment is requested by respondents. ... This process is compulsory for BCBS standards."

(Charter §17, bis.org/bcbs/charter.htm, read 27 December 2026.)

Two documents published in the last quarter of 2026 verify both clocks, and both are on the site:

- **The 90-day clock.** "Liquidity – Targeted review of the Principles for Sound Liquidity Risk Management and Supervision", published **8 December 2026**, status Open: "The Committee welcomes comments on the proposed changes set out in the consultative document **by 8 March 2027**." That is 90 days to the day. The consultation has four stated objectives: "(i) to reflect the risk associated with short-term acute liquidity shocks; (ii) to clarify the role of central bank liquidity facilities in liquidity risk management; (iii) to clarify the importance of operational readiness to access central bank facilities when they are included in liquidity risk management; and (iv) to highlight the importance of banks' capacity to monetise assets."
- **The 45-day clock.** "Various technical amendments", published **30 November 2026**, Consultative: "Technical amendment issued for comment by **14 January 2027**." That is 45 days.

A reader can therefore test the Committee's own claim about itself: it says 90 days for a policy proposal and 45 for a technical fix, and the two most recent consultations do exactly that. That is a small thing, but this guide's argument is that the Committee's authority is procedural, and the procedure is auditable.

### 5.3 The sequence: who approves what before publication

The pattern the record shows, in the order it happens:

1. **A work programme.** Two years, "endorsed by the Group of Governors and Heads of Supervision and ... developed under the direction of the Committee Chair" (work-programme page).
2. **A consultative document** (one of 198 on the site), with a stated deadline, usually 90 days, and usually a second or revised consultation if the first drew blood — the crypto standard had a June 2022 second consultation; the IRRBB standard was consulted in June 2015 and published in April 2016.
3. **Revisions after comments.** The Committee does not merely publish responses; it lists what it changed. The 2024 Core Principles list six areas amended after the July 2023 consultation, principle by principle ("CP1 ... CP8 and CP9 ... CP11 ... CP14 and CP28 ... CP15 ... CP20 ... CP23 ... CP24 ... CP25").
4. **GHOS endorsement for major decisions, before publication.** This is the step that is easy to miss. Three verified examples: the 2017 finalisation — "The post-crisis regulatory reforms were endorsed by the Group of Central Bank Governors and Heads of Supervision (GHOS), the Basel Committee's oversight body, on 7 December 2017"; the FRTB — "The adjustments to the market risk framework were endorsed by the GHOS on 14 January 2019"; the LCR — "the Committee issued the full text of the revised Liquidity Coverage Ratio (LCR) following endorsement on 6 January 2013 by its governing body". The crypto standard is the same pattern: the GHOS "endorse[d] global bank prudential standard for cryptoassets" on 16 December 2022, and the standard was published the same day.
5. **Publication** in one of the series, then — if it is a standard, guideline or sound practice — **consolidation into the Basel Framework** (or, since November 2026, into the consolidated guidelines site).

The consequence is that a Basel standard is a document with two parents: the Committee, which drafts and agrees by consensus, and the GHOS, which endorses. A critic who says "the Committee has no legitimacy" is talking about the first parent; the second parent is a room of governors and heads of supervision. Neither has a treaty.

### 5.4 The consolidated product: the Basel Framework

The Basel Framework is "the full set of standards of the Basel Committee on Banking Supervision (BCBS)" (bis.org/committees/bcbs/basel-framework). It is the product that made "Basel" navigable, and its structure is worth describing precisely because it is the structural answer to the question "what has the Committee actually issued?"

- **14 standards**, each with a three-letter code: **SCO** (Scope and definitions), **CAP** (Definition of capital), **RBC** (Risk-based capital requirements), **CRE** (Calculation of RWA for credit risk), **MAR** (Calculation of RWA for market risk), **OPE** (Calculation of RWA for operational risk), **LEV** (Leverage ratio), **LCR** (Liquidity Coverage Ratio), **NSF** (Net stable funding ratio), **LEX** (Large exposures), **MGN** (Margin requirements), **SRP** (Supervisory review process), **DIS** (Disclosure requirements), **BCP** (Core Principles for effective banking supervision). The full version PDF is **1,430 pages** (the page's own link text).
- **Chapters inside a standard**, numbered in tens: SCO10 Introduction, SCO30 subsidiaries, SCO40 G-SIBs, SCO50 D-SIBs, SCO60 cryptoasset exposures, SCO95 glossary; CRE20 to CRE99 in the credit standard; DIS10 to DIS99 in disclosure; BCP01–BCP99 including BCP20 "Assessment methodology" and BCP40 "The Core Principles and assessment criteria".
- **Versions inside a chapter.** A chapter may have a version in force today and a "next version" for a future date: the framework page's update panel on 27 December 2026 showed recent changes effective 30 November 2026 (CRE20) and 1 January 2026 (SCO60, DIS10, DIS55, SRP31) and future changes effective 1 January 2027 (SCO40, DIS10, OPE25, RBC30, DIS51).
- **The "effective as of" date is the implementation date the members agreed**, not a date the rule bites in any particular country: "The 'effective as of' date is the date by which the members of the BCBS have agreed to implement the standards. By default, this date is set to the launch date of the consolidated framework for standards that were already in force at the launch of the framework." Chapters of long-standing standards carry **15 December 2019** — e.g. SCO10, CAP30, CAP50, RBC30, CRE41, CRE70, LCR, NSF — which is how a reader can date the launch of the consolidated framework from its own pages. ⚠ This pass did not find a press release announcing the launch date; the date is read off the framework's own dating convention and the "15 December 2019" effective dates on pre-existing chapters. The framework's own tutorial video, "Navigating the Basel Framework", is dated 9 April 2019.
- **A "time traveller"**, cross-references, FAQs inline, a timeline of past and future changes, and a mapping table that "links each of the paragraphs of the BCBS's original published standards to their locations within the first published version [of] the framework" (bis.org/publications/consultative-document/framework-mapping.xlsx).

One further product appeared in 2026: the Committee "has finalised a new section of its website that sets out a consolidated version of its guidelines and sound practices for banks and supervisors" ("Consolidated guidelines – consequential amendments", 5 November 2026). The 8 December 2026 liquidity consultation cites the liquidity principles as module **LQY10** of that consolidated guidelines site — i.e., the hierarchy of §5.1 now has a second consolidation, distinct from the Basel Framework, for the softer instruments. That is a real change in how the Committee presents its own output, and it dates from November 2026.

### 5.5 What "made by consensus" means in the drafting room

The Charter's rules are few and operational: the Committee is "the ultimate decision-making body" (§8.1); "Decisions by the Committee are taken by consensus among its members" (§8.4); members' representatives "should have the authority to commit their institutions" (§8.3); the Secretariat drafts and supports; the groups report directly to the Committee (§9.1); the PSG holds the methodology power for assessments (§8, and §8 of this guide). What the rulebook does not contain is any voting formula, any list of delegations' voting weights, and any procedure for a member to be outvoted. Consensus means what it says: a standard is published when no member blocks it.

That is the structural explanation for two phenomena the guide will meet again: the long preparation time (Basel II followed "almost six years of intensive preparation", per the history page) and the famous last-minute compromises (the Basel III calibration was settled by the GHOS on 26 July and 12 September 2010, not by the Committee in plenary). It also produces the criticism in §11 that the Committee is a veto-ridden body calibrated to what its largest members will sign.

---

## 6. What It Has Issued: A Dated Timeline

### 6.1 The timeline, dated at bis.org

Every row below was read at bis.org during this pass. "Basel I/II/III" are market names for documents with other titles; where the Committee's own title differs, the title is given.

| Date | Document | In one line |
|---|---|---|
| 1975 | The Concordat | First output: home-host allocation of supervisory responsibility for foreign branches, subsidiaries, joint ventures |
| May 1983 | *Principles for the supervision of banks' foreign establishments* | The Concordat revised and re-issued |
| April 1990 | *Exchanges of information between supervisors ...* | Supplement to the 1983 Concordat |
| July 1992 | *Minimum standards for the supervision of international banking groups ...* | Concordat principles reformulated as minimum standards, circulated for endorsement |
| October 1996 | *The supervision of cross-border banking* | Report with non-G10 and offshore supervisors; endorsed by supervisors from 140 countries |
| 15 July 1988 | *International convergence of capital measurement and capital standards* (Basel I) | 8% of risk-weighted assets by end-1992; two tiers of capital; credit risk only |
| January 1996 | *Amendment to the Capital Accord to incorporate market risks* | Market-risk charge; internal (VaR) models permitted for the first time |
| September 1997 | *Core principles for effective banking supervision* | **25 principles**; the standard for supervisors |
| June 2004 | *International convergence of capital measurement and capital standards: a revised framework* (Basel II) | Three pillars: minimum requirements, supervisory review, market discipline |
| 25 September 2008 | *Principles for Sound Liquidity Risk Management and Supervision* | 17 principles; issued "in the same month that Lehman Brothers failed" |
| 13 July 2009 | *Enhancements to the Basel II framework* and *Revisions to the Basel II market risk framework* | The package the market calls "Basel 2.5" |
| 12 September 2010 | GHOS announces the higher global minimum capital standards | The calibration of Basel III, agreed by the oversight body |
| December 2010 | *Basel III: A global regulatory framework for more resilient banks and banking systems* (and the liquidity text) | CET1 4.5%, buffers, leverage, LCR/NSFR framework |
| 1 June 2011 | Basel III, revised version | The 2010 text updated |
| 6/7 January 2013 | *Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools* | LCR full text, after GHOS endorsement on 6 January 2013 |
| 9 January 2013 | *Principles for effective risk data aggregation and risk reporting* (BCBS 239) | 14 principles; classified as a **Guideline** |
| 15 April 2014 | *Supervisory framework for measuring and controlling large exposures* | 25% of Tier 1 to a single counterparty; 15% between G-SIBs; effective 1 January 2019 |
| 31 October 2014 | *Basel III: the net stable funding ratio* | NSFR as a minimum standard |
| 21 April 2016 | *Interest rate risk in the banking book* (IRRBB) | Replaces the 2004 principles; revised standardised framework; outlier threshold cut to 15% of Tier 1 |
| 7 December 2017 | *Basel III: Finalising post-crisis reforms* | Credit risk, operational risk, output floor (calibration in the sibling guide) |
| 14 January 2019 | *Minimum capital requirements for market risk* | FRTB, after GHOS endorsement the same day |
| 15 June 2022 | *Principles for the effective management and supervision of climate-related financial risks* | Climate principles |
| 16 December 2022 | *Prudential treatment of cryptoasset exposures* (SCO60) | Banks' crypto exposures; the standard was amended four times before it took effect |
| 25 April 2024 | *Core principles for effective banking supervision* (revised) | **29 principles**; endorsed at the 23rd ICBS |
| 30 November 2026 | *Risk weight for the Inter-American Investment Corporation* | A standard integrated into the consolidated Basel Framework (CRE20) |

⚠ Two notes on this table. (i) **"Basel 2.5"** is not a title the Committee uses; the two July 2009 documents are titled *Enhancements to the Basel II framework* and *Revisions to the Basel II market risk framework*, and the Committee's history page describes them as "a further package of documents to strengthen the Basel II capital framework". The label is market shorthand. (ii) The **1996 market-risk amendment** is dated January 1996 on the history page ("In January 1996 ... issued the Amendment to the Capital Accord to incorporate market risks, to take effect at the end of 1997"); the sibling capital guide places the market-risk charge at "the 1996 Amendment", and the two agree.

### 6.2 The standards a reader may not expect

A guide about the Committee's power has to widen the aperture past capital, because the Committee's authority is most visible where it writes about something a bank did not think was "Basel":

- **The Core Principles** (1997, revised 2012, revised April 2024) are the Committee's standards for **supervisors**, not banks — 29 principles, endorsed by supervisors from more than 90 jurisdictions, used by the IMF and World Bank in the FSAP. §7 treats them as one of the two products.
- **BCBS 239** (9 January 2013) is the risk-data-aggregation standard. Its own series is "Guidelines"; its 14 principles are numbered in a single sequence; the [Risk Data Aggregation Guide](risk_data_aggregation_guide.md) owns the principle text, and the [Regulatory Reporting Chain Guide](regulatory_reporting_chain_guide.md) owns the chain it constrains. Its existence is the clearest case of the Committee reaching inside a bank's plumbing rather than its balance sheet.
- **The liquidity principles** (25 September 2008, 17 principles) are under a targeted review opened on 8 December 2026 (§13). The precursor was the February 2000 *Sound Practices for Managing Liquidity in Banking Organisations*, now superseded.
- **IRRBB** (21 April 2016) is a standard that replaced a 2004 guideline, and on 9 November 2026 the Committee opened a consultation on "additional Pillar 2 guidance" on it, "responding to shortcomings identified in banks' management of IRRBB".
- **Large exposures** (15 April 2014) replaced 1991 sound practices with a standard — and its 2019 effective date is a useful reminder that Basel III's pieces landed at different times.
- **Cryptoasset exposures** (SCO60, 16 December 2022) has one of the most instructive version histories on the site: published 16 December 2022 (effective 1 January 2025); re-published 14 December 2023; 13 May 2024; 17 July 2024; and finally 27 November 2024, effective **1 January 2026**. Four intervening versions in two years, and a one-year delay, for a single chapter. If a reader wants to see how the Committee amends a standard — and how the "effective as of" date can slip — the SCO60 timeline is the example.
- **Climate**: the June 2022 principles for the effective management and supervision of climate-related financial risks (a Guideline), plus the 2024 Core Principles' introduction of a definition of "climate-related financial risks" and adjustments to scenario analysis and stress-testing requirements.
- **The digitalisation and third-party layer**: an analytical report on the digitalisation of finance approved for publication at the April 2024 meeting; "the Committee's recently finalised *Principles for the sound management of third-party risk*" (Chair, 30 September 2026); and an AML/CFT supervisory newsletter (BCBS Newsletter No 37, 19 October 2026) on a topic where the Committee has 20 publications on the site.
- **G-SIB methodology**: "Amendments to G-SIB framework to address window dressing", a standard published 16 October 2026, issued the same day as a consultation on a fuller "Global systemically important banks – methodology review".

### 6.3 What the Committee has never issued

No sanction. No directive. No list of prohibited exposures. No power to grant or withdraw a banking licence. No rule that a bank can be prosecuted for breaching. The publications page's categories contain standards, guidelines, sound practices, implementation reports, QIS, FAQs, working papers, newsletters and "others"; none of them is an order. Everything in §9 follows from that.

## 7. The Two Products: The Framework for Banks, the Core Principles for Supervisors

### 7.1 One institution, two addressees

Everything the Committee publishes has one of two addressees, and the distinction is the most useful thing in this guide for understanding why the Committee's authority works.

- **The Basel Framework** is addressed to **banks** (more precisely, to the national authorities who will apply it to "internationally active banks in their jurisdictions"). It says: hold this much capital against this risk, measure it this way, disclose it this way. It is the 14-standard consolidation of §5.4.
- **The Core Principles for effective banking supervision** are addressed to **supervisors**. They do not tell a bank to do anything; they tell a supervisor what powers, independence, resources, techniques and expectations it must have. Since 2024 the Core Principles are also chapter **BCP** of the Basel Framework — the 14th standard — with an "effective as of" date of 25 April 2024.

The Committee's own founding history makes the pairing explicit: the history page records that "The involvement of non-G10 supervisors also played a vital part in the formulation of the Committee's Core principles for effective banking supervision" (1997), and the current Foreword states that the Core Principles "are the de facto minimum standard for sound prudential regulation and supervision of banks and banking systems" (BCP01.1).

### 7.2 Twenty-nine principles, and where the new ones went

The 2024 revision took the Core Principles from **25 to 29**. The count is verified in the standard itself: "The Core Principles establish 29 principles that are needed for a supervisory system to be effective and can be categorised into two groups: 1. Principles 1 to 13 focus on the powers, responsibilities and functions of supervisors; 2. Principles 14 to 29 focus on prudential regulations and requirements for banks." (BCP40.1, bis.org Basel Framework, in force 25 April 2024.)

The 29 are, in the standard's own titles: 1 Responsibilities, objectives and powers; 2 Independence, accountability, resourcing and legal protection for supervisors; 3 Cooperation and collaboration; 4 Permissible activities; 5 Licensing criteria; 6 Transfer of significant ownership; 7 Major shareholders; 8 Supervisory approach; 9 Supervisory techniques and tools; 10 Supervisory reporting; 11 Corrective and sanctioning powers of supervisors; 12 Consolidated supervision; 13 Home-host relationships; 14 Corporate governance; 15 Risk management process; 16 Capital adequacy; 17 Credit risk; 18 Problem exposures, provisions and reserves; 19 Concentration risk and large exposure limits; 20 Transactions with related parties; 21 Country and transfer risks; 22 Market risk; 23 Interest rate risk in the banking book; 24 Liquidity risk; 25 Operational risk and operational resilience; 26 Internal control and audit; 27 Financial reporting and external audit; 28 Disclosure and transparency; 29 Abuse of financial services.

⚠ Two corrections to widely repeated summaries, both checked against the standard. (i) **Principle 16 is "Capital adequacy", not operational resilience**; the operational-resilience principle is **Principle 25**, whose title is "Operational risk and operational resilience". (ii) The revision did **not** hang its headline changes on a single new principle: the 2024 pack contains renamed and re-scoped principles (P25), new emphasis (macroprudential aspects in P8 and P9; the definition of "climate-related financial risks" in BCP10.1; business-model sustainability), and an upgrade of P15's additional criteria to essential criteria. The Committee's own summary of what changed after consultation lists six categories of amendment: supervisory powers and responsibilities; business model sustainability; corporate governance and risk management; climate-related financial risks; financial risks; and service providers and operational resilience (d573 PDF, Introduction).

### 7.3 The 2024 revision: dates, process, and the size of the room

- The review "commenced ... in 2022, with the objective of reflecting supervisory and regulatory developments, structural changes affecting the banking system and lessons learned since the last update in 2012" (bis.org media release, 25 April 2024).
- A consultation was issued in **July 2023** (bis.org/bcbs/publ/d551.htm).
- The revised Core Principles were "endorsed by banking supervisors and central bankers representing more than 90 jurisdictions at the 23rd International Conference of Banking Supervisors" on 24–25 April 2024 in Basel; over 220 supervisors attended (d573 Introduction; media release 25 April 2024).
- The standard was **published 25 April 2024** and noted as "effective immediately".
- The drafting vehicle was deliberately wider than the Committee: "The revised standard was developed by a task force comprised of both Committee and non-Committee member jurisdictions, as well as the IMF and World Bank" (media release, 25 April 2024; and BCP01.4: reviews "are conducted by a group composed of both Committee and non-Committee member countries and regional groups of banking supervisors, as well as the IMF and World Bank").

Read that against §3's membership list. A standard endorsed by supervisors from more than 90 jurisdictions, drafted by a task force that includes non-members, is not a 28-jurisdiction document wearing the word "universal". It is the one product whose legitimacy is not a function of who is on the Committee — and that is precisely why it is the instrument the Committee can use to reach supervisors it does not count as members.

### 7.4 How the two products are assessed — and the two different grade scales

Here the guide has to be precise, because this is where the thesis bites: **the same four words appear in two assessment regimes with two different third terms.**

**(a) The Core Principles are assessed by the IMF and the World Bank in the Financial Sector Assessment Program.** Two sentences of the standard confirm both the use and the vehicle: the Core Principles "are also used by the International Monetary Fund (IMF) and the World Bank as part of the Financial Sector Assessment Program (FSAP) to evaluate the effectiveness of countries' banking supervisory systems and practices" (d573, publication description; BCP01.3). The vehicle's template is the **Detailed Assessment Report (DAR)**, and the Committee even publishes the guidance for it: **BCP99**, "Structure and guidance for assessment reports prepared by the International Monetary Fund and World Bank", including the provision that "An ROSC is a mandatory attachment to the FSAP reports if a full DAR is not published", and that in a ROSC "the summary table in Section 6 should be amended to remove the 'grades' column" (BCP99.22).

The grading scale for external assessments is set in **BCP20** (Assessment methodology):

> "For assessments of the Core Principles by external parties, the following four-grade scale will be used. A 'not applicable' grading can be used under certain circumstances ... (1) **Compliant** – A country will be considered compliant with a principle when all essential criteria applicable for this country are met without any significant deficiencies. ... (2) **Largely compliant** – A country will be considered largely compliant with a principle if only minor shortcomings are observed that do not raise any concerns about the authority's ability and clear intent to achieve full compliance with the principle within a prescribed period of time. ... (3) **Materially non-compliant** – A country will be considered materially non-compliant with a principle if there are severe shortcomings (despite the existence of formal rules, regulations and procedures) and there is evidence that supervision has clearly not been effective ... (4) **Non-compliant** – A country will be considered non-compliant with a principle if there has been no substantive implementation of the principle, several essential criteria have not been complied with, or supervision is manifestly ineffective."

(BCP20.9, April 2024. Extracts abridged; the full text includes the note that "the 'gap' between 'largely compliant' and 'materially non-compliant' is wide, and ... the intention is to force the assessors to make a clear statement.")

BCP20 also records a voluntary overlay: a jurisdiction may "voluntarily choose to be assessed and graded against both the essential and the additional criteria", which "will provide incentives to jurisdictions, particularly those that are important financial centres, to lead the way in the adoption of the highest supervisory standards" (BCP20.8).

**(b) The Framework is assessed by the Committee itself, through RCAP** — and the third grade was renamed in 2025. The RCAP Handbook for jurisdictional assessments (November 2025, published 3 December 2025) sets out a four-grade scale for regulations: "Regulation is compliant", "largely compliant", "partially non-compliant" and "non-compliant", each defined by the assessed impact of deviations on "financial stability or the international level playing field". Footnote 16 to that table says: "The Committee revised the name of the third grade in 2025 to 'partially non-compliant', which was formerly called 'materially non-compliant'."

So a reader who has read an IMF DAR from 2019 and an RCAP report from 2026 is reading the same four-point scale with a renamed third rung: **"materially non-compliant" is the Core Principles/FSAP word, still in the April 2024 standard; "partially non-compliant" is the RCAP word since 2025.** The Handbook itself notes the scale "is consistent with the approach used for assessing countries' compliance with the Basel Committee's Core principles", with definitions "adjusted to take into account the different nature of the two exercises".

And the division of labour is stated in the Handbook, in the Committee's own words: "The RCAP focuses on regulatory implementation of the Basel Framework in terms of consistency and completeness, while the FSAP assessment of the Basel Core Principles takes into account the full range of supervisory practices and is carried out in the context of a wider financial stability risk analysis." (RCAP Handbook §1.1.)

### 7.5 What the DAR assesses that RCAP does not

This is the answer to the objection "why does the Committee write a supervisory standard it cannot enforce?" Because the enforcement is outsourced. The DAR is not a compliance certificate; it assesses whether the supervisor has the powers, the independence, the staffing, the methodology and the follow-through — and it is published by the IMF with the country's name on it. BCP99's prescription for the assessor's report is a warning to supervisors: the report should "not ... become the object of negotiations, and assessors and authorities should be willing 'to agree to disagree'" (BCP99.21). A committee that cannot fine a supervisor has found an institution that can publish its grade.

The Committee's own promotional framing of the 2024 revision (the media release of 25 April 2024) has one further sentence worth keeping: the Principles "are universally applicable and accommodate a range of banking systems and a broad spectrum of banks". The room of 90-plus jurisdictions is the claim; the FSAP is how the claim is tested.

---

## 8. RCAP: The Audit Nobody Can Fail

### 8.1 What it is, and when it started

> "Recognising the fundamental importance of implementation, the Basel Committee on Banking Supervision established the Regulatory Consistency Assessment Programme (RCAP) in 2012. All Basel Committee member jurisdictions contribute to the RCAP and participate in its monitoring and assessments."

(RCAP Handbook for jurisdictional assessments, November 2025, §1.1.)

The political trigger is dated on the Committee's own history page: "In January 2012, the GHOS endorsed a comprehensive process proposed by the Committee to monitor members' implementation of Basel III." Older BIS documents describe the same start: the 2012 *Analysis of risk-weighted assets for market risk* "is part of the wider Regulatory Consistency Assessment Programme (RCAP) initiated by the Committee in 2012" (bis.org/publ/bcbs240.pdf description). RCAP's own page adds the frame: "The Basel Committee and its governing body, the Group of Central Bank Governors and Heads of Supervision, have therefore set as a high priority the full and effective implementation of Basel standards within the globally agreed time frame." (bis.org/committees/bcbs/rcap.)

⚠ The brief for this guide anticipated a "three-level" RCAP framework (level 1 adoption, level 2 consistency, level 3 outcomes). The **current** description on bis.org and in the November 2025 Handbook is **two parts**, and this guide follows the current description rather than the older three-level shorthand:

1. **Timeliness** — "based on self-reporting and monitors the timely adoption of Basel standards". The vehicle is the RCAP Basel III implementation dashboard, with colour codes, "views by standard and jurisdiction", and "references and links to domestic implementation documents" (rcap page).
2. **Consistency** — "assesses the consistency and completeness of the adopted standards", and it "has two strands: regular jurisdictional peer reviews and, on an as-needed basis and as determined by the Committee, thematic assessments of regulatory outcomes" (Handbook §1.1).

The older vocabulary survives in the archive: the 2012 Japan report sits at a bis.org URL whose slug reads "…basel-iii-regulatory-consistency-assessment-level-2-report-japan", and the post-assessment self-reports are published under file names such as `rcap-l2-hk-followup-201903.pdf`. The "Level 2" label is therefore the historic name for the consistency strand, not a current tier; and the "thematic assessments of regulatory outcomes" are the strand that produced the Committee's RWA-variability analyses (e.g. the 2012 market-risk and credit-risk RWA analyses). A reader who quotes "levels 1, 2 and 3" from a vendor deck should know that the current pages do not use that taxonomy.

### 8.2 The grade, and what it is a grade of

A jurisdictional assessment "review[s] the extent to which domestic regulations in each member jurisdiction are aligned with the minimum regulatory standards agreed by the Committee", and "the results of each assessment are published in a separate report on the specific jurisdiction" (rcap page). The Handbook's definition of the exercise is precise about its limits: "The assessment is not expected to verify the actual implementation by banks if a regulation is compliant with the Basel provision" (Handbook §3). That single sentence is the strongest evidence for §14's critique that the scorecard grades text.

The four grades (Handbook Table 2, November 2025):

| Grade | Definition (Handbook Table 2, abridged) |
|---|---|
| **Compliant** | "No deviations are identified or in aggregate the identified deviations are assessed as having no impact on financial stability or international level playing field." |
| **Largely compliant** | "In aggregate, the identified deviations are assessed as having a limited impact on financial stability or the international level playing field." |
| **Partially non-compliant** | "In aggregate, the identified deviations are assessed as having a significant impact ..." (formerly "materially non-compliant"; renamed 2025, footnote 16) |
| **Non-compliant** | "The Basel standards have not been adopted or in aggregate the identified deviations are assessed as having a severe impact ..." |

Four features of the methodology are worth flagging, because they are what make the audit "unfailable" in a precise sense:

- **Materiality, not literalism.** Grades turn on "the assessed materiality and cumulative impact of the deviations", with a three-step method (quantifiable deviations, then non-quantifiable deviations, then expert judgement) — the Handbook's §3.6.2.
- **Super-equivalence does not offset.** "Assessment Teams must not use areas of super-equivalence to offset the impact of deviations from the Basel standards." (Handbook §3.6.2.) A jurisdiction that is stricter in one place cannot buy back a gap in another.
- **Grades can be "not applicable".** "Components that are not relevant to an individual jurisdiction may be assessed as non-applicable (eg components relating to advanced approaches that have not been implemented)." (Handbook Table 2, footnote.)
- **The press release positions the grade.** The Handbook prescribes the wording: the overall grade is reported as "compliant, which is the highest overall grade; largely compliant, which is one notch below the highest overall grade; partially non-compliant, which is one notch above the lowest overall grade; or non-compliant, which is the lowest overall grade" — because otherwise the difference between the third and fourth grades is misread (Handbook §3.6.1).

### 8.3 The process, and the people who sign

The Handbook sets out four phases: **preparatory** (scoping note, team composition, self-assessment by the authorities, information gathering); **assessment** (review of the self-assessment and the domestic texts, identification of deviations, materiality assessment, discussion with the authorities, determination of grades); **review** (a Review Team, the Policy and Standards Group where applicable, a Peer Review Board where applicable, and approval by the Basel Committee); and **publication and follow-up** (the report, the press release, and "follow-up actions taken by authorities", "follow-up reporting and assessments", "examination of interpretive issues").

Three governance facts sit inside that description. The process is **overseen by the Policy and Standards Group**, which "is responsible for developing and maintaining the assessment methodology described in this Handbook, with support from the Secretariat". The **Committee approves** the methodology and every assessment report. And the assessment team is composed of **peer** experts: "Typically, several jurisdictions will be assessed simultaneously by a single Assessment Team comprising four assessors in addition to the Team Leader" (Handbook §7.2, for the leverage-ratio round).

So RCAP is a committee of peers grading peers with a method its own standing group maintains, and publishing the result. There is no appeal, and there is no sanction; there is a report with a grade in it, on the website, next to the reports of every other member.

### 8.4 The schedule: what has been assessed, and what is still owed

The rcap page's own assessment schedule, read 27 December 2026:

- **Basel III capital regulations (2012–16)**: "all members' implementation of the risk-based capital framework has been reviewed."
- **G-SIB and D-SIB frameworks (2013)**: "assessment ... in the home jurisdictions of G-SIBs was completed in 2016."
- **Basel III liquidity regulations (2014–17)**: "all members' implementation of the liquidity coverage ratio (LCR) has been reviewed."
- **NSFR and large exposures (2018–25)**: "all members' implementation of the NSFR and the LEX has been reviewed."
- **Leverage ratio (LEV) and the Basel III revisions to RWA**: "started in 2025", with a timetable running to **Q2 2030** for the last RWA assessments.

The forward timetable is itself a small piece of evidence for the guide's thesis about pace: the **RCAP-LEV** assessments are scheduled Q4 2026 (Australia, Canada, Japan, Korea, United Kingdom, Switzerland), Q2 2027 (China, EU, Indonesia, United States), Q4 2027 (Argentina, Brazil, India, South Africa, Türkiye), Q2 2028 (Hong Kong, Mexico, Singapore, Saudi Arabia); the **RWA (credit and operational risk)** assessments are scheduled Hong Kong Q4 2026, Japan/Korea/Singapore Q4 2027, Saudi Arabia Q2 2028, Australia/Canada/UK/Indonesia Q4 2028, EU/Switzerland/United States **Q2 2029**, Argentina/Brazil/China/India Q4 2029, Mexico/South Africa/Türkiye **Q2 2030**. In other words, the audit of the 2017 finalisation's implementation will not be complete until 2030 — seven years after the standards were due to take effect on 1 January 2023.

And the coverage claim: "**Twenty-eight jurisdictions covering 90% of the world's banking assets**" — the rcap page's own heading for the list of completed assessments.

### 8.5 Two reports from the current round

Two assessments published in the current cycle show what the output looks like.

- **Hong Kong SAR, 15 December 2026 — Compliant.** The publication page states: "This report presents the Committee's assessment of Hong Kong SAR's implementation of the Basel III credit and operational risk weighted asset standards. Hong Kong SAR was assessed as compliant with the Committee's global standards." The press release is titled "Basel Committee finds Hong Kong SAR compliant with Basel III credit and operational risk standards". The report is 36 pages; the portfolio of HK reports on the rcap page now runs from March 2015 (risk-based capital and LCR) through March 2020 (NSFR and large exposures) to this December 2026 RWA assessment, with the post-assessment self-reports published in March 2017, 2018 and 2019.
- **Canada, 13 October 2026 — Largely compliant (leverage ratio).** "This report presents the Committee's assessment of Canada's implementation of the leverage ratio framework (LEV). Canada's leverage ratio regulations were assessed as largely compliant."

Two more from the same quarter: Australia's LEV assessment (October 2026), Japan's and Korea's LEV assessments (October 2026) appear in the same list. The grades on the current RWA/LEV round are thus already a mix of "compliant" (Hong Kong) and "largely compliant" (Canada), which is the ordinary shape of the output: most jurisdictions land at the top two rungs, which is exactly why the audit is described here as one nobody can fail and nobody wants to fail. It is not that failure is impossible — the scale has two rungs below "largely compliant" — it is that publication is the sanction, and the sanction is a comparison.

### 8.6 What RCAP is not

RCAP is not an audit of banks (the Handbook says so); not an assessment of supervisory effectiveness (the Handbook says "Examining issues relating to the functioning of regulatory frameworks and the effectiveness of implementation and supervisory frameworks is not the purpose of the RCAP" — §1.2); not an enforcement action; and not an IMF/World Bank FSAP (complementary, per §1.1). The evaluation of *effects* is a separate, newer activity: "After implementation, the Committee's focus is on evaluation. This encompasses the assessment of the effectiveness of the implemented Basel standards in achieving the intended goals as well as the identification of any unintended consequences." (rcap page.) That sentence is the Committee's answer to "you only measure adoption" — and §14 tests whether it is enough.

---

## 9. Is It Binding? The Legal-Force Question

### 9.1 The Committee's own answer

It is unusually direct. From the Charter:

> "**3. Legal status.** The BCBS does not possess any formal supranational authority. Its decisions do not have legal force. Rather, the BCBS relies on its members' commitments, as described in Section 5, to achieve its mandate."

(bis.org/bcbs/charter.htm, §3, read 27 December 2026.)

The same words appear in the boilerplate at the foot of every media release: "The Committee has no formal supranational authority, and its decisions have no legal force. Rather, the Committee relies on its members' commitments to achieve its mandate." (e.g. bis.org media release, 9 March 2026, "Note to editors"; same wording on the 25 April 2024 and 13 May 2024 releases.) This is not a concession extracted by critics; it is the Committee's own self-description, printed on its own pages since at least the 2013 Charter.

So the honest answer to "is it binding?" is a two-part one: **legally, no; operationally, nearly always — and the gap between the two is the subject of this guide.**

### 9.2 What "relies on its members' commitments" means: the seven commitments

Charter §5 is the load-bearing wall. "BCBS members are committed to: 1. work together to achieve the mandate of the BCBS; 2. promote financial stability; 3. continuously enhance their quality of banking regulation and supervision; 4. actively contribute to the development of BCBS standards, guidelines and sound practices; 5. **implement and apply BCBS standards in their domestic jurisdictions within the pre-defined timeframe established by the Committee**; 6. **undergo and participate in BCBS reviews** to assess the consistency and effectiveness of domestic rules and supervisory practices in relation to BCBS standards; and 7. promote the interests of global financial stability and not solely national interests, while participating in BCBS work and decision-making."

Commitment 5 is the promise; commitment 6 is the consent to be audited; commitment 7 is the waiver of a pure national-interest posture. A committee that can extract those three commitments from 45 institutions has, in effect, pre-consent to be graded. That is the mechanism by which a body with "no legal force" produces compliance: the obligation is created at the door, as a condition of the seat, and is enforced by publication rather than by a court.

### 9.3 The five transmission mechanisms

The evidence supports five channels by which a Basel standard reaches a bank's balance sheet. Each is dated or anchored in §1–§8.

1. **Membership commitment and timeframe.** Charter §5(5); and the standards page's sentence that "Members are committed to implementing and applying standards in their jurisdictions within the time frame established by the Committee". The timeframe is the "effective as of" date printed on every chapter of the Framework.
2. **National law, made nationally.** The Committee's text has no legal effect until a national instrument reproduces it. Two verified illustrations of the actual legal vehicle: **MAS Notice 637, "Risk Based Capital Adequacy Requirements for Banks Incorporated in Singapore"**, issued "pursuant to Banking Act 1970 sections 10(2), 10A(1), 10B(1) and 65(2)" (mas.gov.sg, last revised 15 December 2026); and the UK's and EU's own instruments, which the BIS dashboard records as national rules with their own effective dates. The Committee writes a standard; a parliament or a supervisor writes the law that says a bank must compute a ratio. §15 traces one standard through those layers.
3. **Peer review and publication (RCAP).** Charter §5(6); RCAP grades; publication of a report per jurisdiction. The sanction is a published grade.
4. **The FSAP and the Core Principles.** The IMF and World Bank assess supervisors against the Core Principles and publish a DAR; the Committee's own standard (BCP20) supplies the grades. The Committee cannot sanction a supervisor; the Fund can publish one.
5. **Market and supervisory expectation.** This is the least documented and most real. The Chair's own description of why the rules matter is an expectation, not an enforcement: "Banks have significantly increased their loss-absorbing capital positions. Since 2011, banks' Common Equity Tier 1 (CET1) risk-based ratio has increased by over 40% and now stands at 14%." (30 September 2026, for a balanced sample of 68 large internationally active banks.) No enforcement action produced that number; a standard, a timetable, a disclosure requirement and a market did.

### 9.4 The counter-argument, printed as the guide requires

**Soft law with hard effect is still soft.** The Committee cannot enforce a ratio on anyone who declines, and the current record contains a member that has declined, at least for now. From the BIS's own RCAP adoption-status workbook (period 30 November 2026), the **United States** is recorded as: market risk — "adoption in progress", "draft regulation published"; credit risk (standardised and IRB), operational risk and CVA — "adoption in progress", "draft regulation published"; **output floor — "not applicable"**; cryptoassets — "adoption not started". The same workbook records **Türkiye** with adoption "in progress" for the RWA standards and the leverage revisions, and **Australia** with market risk "adoption not started". A regulatory framework whose largest member has published proposals but not a final rule seven years after the standard is dated 1 January 2023 is not a framework with a sanction; it is a framework with a timetable.

The three other soft-law failures follow from the same fact:

- **No sanction means no consequence.** The Committee cannot revoke a seat (the Charter contains a review clause, not an expulsion clause); it cannot fine; it cannot direct a supervisor to act; it cannot invalidate a national rule it thinks is non-compliant. Its strongest published act is a grade.
- **Consensus means the lowest common denominator can bind.** Charter §8.4: decisions are taken by consensus. A member that would have to write a painful rule can, in principle, hold the table. The critic says this is not a hypothesis but the record: the 2010 calibration and the 2017 finalisation both landed where the largest members could bear them, and the brief argues the 2017 text was a compromise nobody defended. ⚠ The "compromise nobody defended" characterisation is an assertion from the critical literature, not a quotation from a BIS document; the verifiable record is that the GHOS endorsed the 2017 package on 7 December 2017 and that one member's implementation is still at the proposal stage in 2026 (§12).
- **What is graded is the text.** The Handbook says the assessor "is not expected to verify the actual implementation by banks if a regulation is compliant" (§8.2 above). A jurisdiction with a compliant rule and inert supervision earns the top grade.

**The Committee's answer to the counter-argument** is not a denial but a theory of change: that a published comparison among peers, repeated jurisdiction by jurisdiction and standard by standard, is a stronger instrument than a sanction nobody would use. §12 is the test of that theory as of 30 September 2026; §14 prints the case that the theory is a flattering description.

## 10. The Neighbours: FSB, G20, IMF, IOSCO, IAIS, FATF

### 10.1 The map, in one sentence each

A committee with no power sits inside a network of bodies that have some. The verified relationships are few and specific; this section states each one and marks what could not be read.

- **The Financial Stability Board (FSB).** The BCBS "is a member of the Financial Stability Board (FSB) and participates in the FSB's work to develop, coordinate and promote the implementation of effective regulatory, supervisory and other financial sector policies" (Charter §16). The Committee "regularly updates the G20, through the Financial Stability Board (FSB), on member jurisdictions' progress towards implementing the Basel III standards" (standards page). RCAP "supports the Financial Stability Board's (FSB) coordination framework for monitoring the implementation of agreed G20/FSB financial reforms" (Handbook §1.1). FSB also runs cross-sectoral evaluations "in collaboration with the standard setting bodies", on securitisation, central clearing, infrastructure finance, SME financing and the too-big-to-fail reforms (standards page, listing FSB evaluation reports from 2018 to 2025). The institutional fact: the BIS hosts the FSB as one of three "BIS-hosted associations" that "has a separate legal identity and its own governance arrangement" (bis.org/about/organisation/overview) — unlike the BCBS, which is a BIS committee with no separate legal identity. ⚠ The FSB's own creation date (commonly given as 2009) was not verified on a BIS or FSB page in this pass.
- **The G20.** Political authority, not legal authority: the G20 Leaders' Summit in Seoul in November 2010 endorsed the capital and liquidity standards; RCAP's mandate has been "repeatedly affirmed by the G20 leaders" (Handbook §1.1); the GHOS said its September 2010 package "will be presented to the Seoul G20 Leaders summit in November". The G20 does not appoint the Chair, approve the work programme, or sit on the Committee. It receives reports, through the FSB.
- **The IMF and the World Bank.** The IMF is a BCBS **observer**; the World Bank is not an observer but is represented in the Basel Consultative Group (governance page tables). Both are the assessors of the Core Principles through the FSAP (BCP01.3; BCP99), and the Committee's standard supplies their methodology and scale (BCP20). This is the single most important external relationship in the guide's argument: the Committee's standard for supervisors is administered by two institutions that can put a country's grade in a published report.
- **IOSCO.** The two documented joint works are dated: "Much of the preparatory work for the market risk package was undertaken jointly with securities regulators" (1996 amendment, history page); and "in close cooperation with the International Organization of Securities Commissions (IOSCO) ... the Committee published in July 2005 a consensus document governing the treatment of banks' trading books under the new framework" (history page; the Basel II trading-book/double-default text). IOSCO is not a BCBS observer.
- **The European Union's three seats and one observer.** The ECB and the ECB's Single Supervisory Mechanism are **members**; the European Banking Authority and the European Commission are **observers** (governance page). That is why EU implementation is a single national-level transposition for 27 countries and why the EU appears as one jurisdiction in the RCAP schedule.
- **IAIS and FATF.** ⚠ Neither appears on the BCBS observer list read in this pass. The IAIS is a BIS-hosted association (bis.org/about/organisation/overview); no joint BCBS–IAIS instrument was found. The Committee does publish AML/CFT material — an "Anti money laundering" topic with 20 publications on the site, a "BCBS Newsletter No 37" AML/CFT supervisory newsletter dated 19 October 2026, and Core Principle 29 "Abuse of financial services" — but this guide could not verify a formal BCBS–FATF relationship at bis.org and does not assert one.

### 10.2 Who owes what to whom

The accountability chain, as the documents state it:

1. **The Committee** reports to the GHOS "and seeks its endorsement for major decisions" (Charter §6).
2. **The GHOS** approves the Charter, gives "general direction for the BCBS work programme", and appoints the Chair (Charter §6). Its members are "central bank Governors and non-central bank heads of supervision from BCBS member jurisdictions" (BIS organisation overview).
3. **The GHOS itself** has no charter-level accountability to a legislature, a treaty or a court that this pass could find. Its members are, individually, governors and heads of supervision whose accountability is domestic. **This is where the chain stops**, and the guide says so rather than implying a further step.
4. **The BIS** supplies the Secretariat, hosts the Committee, and is governed by its own Statutes and General Meeting of 63 member central banks — a different chain from the BCBS's.
5. **The FSB** carries the G20's implementation-monitoring mandate and is the channel through which the Committee reports progress to the G20.

So the answer to "the Committee owes to the GHOS, and to whom does the GHOS owe accountability?" is: the first half is documented and the second half is not. That asymmetry is the factual core of the "club of central bankers" criticism in §11.

### 10.3 The network as a machine

Read the neighbour list functionally and the design appears. The Committee has **no** legal power, **no** audit power over banks, and **no** sanction. It has four neighbours that do: an IMF that grades supervisors, a World Bank that does the same in lower-income jurisdictions, an FSB that carries the G20's monitoring mandate and reports to leaders, and national authorities that legislate. The Committee's output is designed to plug into all four: standards with an "effective as of" date for national legislatures, a Core Principles standard with an assessment methodology for the IMF, a dashboard and peer-review grades for the FSB's coordination framework, and a two-year work programme endorsed by governors for its own direction.

---

## 11. The Criticism: A Competent Adversary's Case

This section is written as an adversary would write it — the strongest version of each charge — and then tested against the record. The guide takes no position on which critique wins; §14 pushes the case further.

### 11.1 "A club of central bankers, not accountable to a parliament"

**As put:** the Committee has no treaty, no legal personality, no legislative mandate and no minutes. It is a room of appointed officials who write rules that parliaments then ratify because there is no alternative text. Nothing it does can be voted out.

**What the record supports:** everything in that first sentence. Charter §3 ("does not possess any formal supranational authority", "decisions do not have legal force"); Charter §8.4 (consensus); §4.2 of this guide (composition: central banks and supervisors only); §4.4 (a Secretariat seconded from the members it regulates); §3.7 (seats weighted by "the importance of their national banking sectors"). The Committee publishes no minutes of its meetings on the pages read in this pass; the public record is outputs, not deliberations. The consultation is the only documented channel for non-members and the public, and its responses are published as a matter of general rule (Charter §17).

**Where the case is assertion:** "no accountability" is too strong. The members are accountable under their own national statutes — the MAS Notice 637 is issued under named sections of the Banking Act 1970; a US agency's capital rule is subject to notice-and-comment and judicial review; a parliament can and does legislate the text out of existence. The correct statement is **indirect and delayed accountability**: voters can change a supervisor's mandate, and supervisors can change their Basel posture, but only slowly, and never by voting on a Basel document. Whether that is "accountability" is a normative question, not a factual one, and the guide does not resolve it.

### 11.2 "Calibrated to the largest banks' interests"

**As put:** the room is made of home supervisors of the largest banks; the standards are drafted by seconded officials who negotiate with the largest banks; the calibrations are concessions to the biggest balance sheets; and the outcome is a rulebook that the largest banks can afford to implement and smaller banks cannot.

**What the record supports:** the membership rule is explicit that seats follow the size of the national banking sector (Charter §4); the United States has four seats and one vote-block in consensus; the 45 members represent 28 jurisdictions and the RCAP page notes that those 28 cover "90% of the world's banking assets". The Committee's own survey evidence is a hedged defence: "Since 2011, banks' Common Equity Tier 1 (CET1) risk-based ratio has increased by over 40% and now stands at 14%", for "a balanced sample of 68 large internationally active banks" (Chair, 30 September 2026).

**Where the case is assertion:** "capture" requires evidence that the calibration moved against the public interest in favour of named banks, and this pass found none in the Committee's own documents. What the record does support is a *structural* critique rather than a captured one: the Committee's own RWA-variability analyses (the RCAP thematic strand, e.g. the 2012 market-risk and credit-risk reports) found that modelled risk weights varied across banks for the same portfolio; that finding is the evidentiary basis for the 2017 constraints on internal models and the output floor, which the largest banks opposed. A captured committee does not usually constrain its largest members' models. ⚠ The claim that the biggest banks opposed the 2017 package is widely reported and consistent with the record, but no such statement by a named bank was verified in this pass, and the calibration itself is the sibling guide's subject ([Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md) §6).

### 11.3 "The votes are never published"

**As put:** no roll-call, no dissent, no record of who blocked what; the Committee is a black box that emits standards.

**What the record supports — and it is stronger than the critique knows:** there are **no votes**. "Decisions by the Committee are taken by consensus among its members." (Charter §8.4.) Consensus has a specific pathology: a single member can block, and no one can be recorded as having done so. The published record is the text, the consultation and the responses; the dissent is invisible by design. If a reader wants to know whether one jurisdiction held out in 2017, the documents read in this pass cannot tell them.

**What the record does not support:** the implication that the Committee hides a vote it took. There is no vote. "Never published" is the wrong description; "never taken" is the right one. And the consent that produces the text is a written commitment (Charter §5), not a whip count.

### 11.4 "It never sanctions — so its standards are honoured in the report and not in the ratio"

**As put:** the Committee cannot fine, revoke or direct. Its standards are honoured in a supervisor's report to Basel and broken in a bank's balance sheet. RCAP grades a rule that is already in national law; it does not look at the institution.

**What the record supports:** the Committee does not sanction (§6.3, §9.4); RCAP "is not expected to verify the actual implementation by banks if a regulation is compliant with the Basel provision" (Handbook §3); and the BIS's own dashboard shows the largest member's 2023 standards still at the proposal stage in the period ended 30 November 2026 (§12), with one member's market risk standard "adoption not started". In the ratio, this is what non-compliance looks like.

**Where the case is weaker:** the aggregate record is not "honoured in the report". By the Committee's own monitoring, implementation of the final Basel III package was "completed in 47% of the member jurisdictions", with the revised credit risk, operational risk and output floor standards effective in "around 85%", the CVA standard in "nearly 70%" and market risk in "more than 40%" (rcap page, "Basel III adoption progress summary (September 2026)"). A framework where the largest jurisdictions have legislated 19 of 27 (this guide's count from the workbook, §12) is not a paper framework. Whether the remaining gaps and the seven-year lag between the 2023 effective date and the 2030 RCAP schedule are "honoured in the report" is a matter of judgement the guide leaves to the reader.

### 11.5 Regulatory capture: the two-seat version

A distinct critique: the Committee's observer list contains the industry-facing bodies (the European Commission, the EBA, the IMF), and its consultation process is open to banks with more resources than any other respondent. The Committee's answer is procedural rather than statistical: consultation is compulsory for standards, 90 days long, and responses are published "unless confidential treatment is requested" (Charter §17). Publication of responses is a genuine anti-capture device — a bank's submission is on the record — but the Committee does not publish a balance sheet of who responds. This pass did not count respondents, and does not assert capture. It records the mechanism and its limits.

### 11.6 "Basel IV": a misnomer with a market

The Committee does not use the label. The current Chair said it out loud, and the phrase deserves quotation because it is the Committee's own evidence against the label's authority:

> "The Basel Committee is often associated with regulation. The first thing that often comes to mind is 'Basel III' or whatever trendy domestic variant labelling is preferred (which range from decimal tenths, including Basel 3.1 and Basel 3.5, to Basel IV or even apparent Hollywood blockbuster references). Online searches for the Committee's regulatory outputs exceed those of its supervisory ones by over 2,500%."

(Erik Thedéen, 30 September 2026, 24th ICBS, Bali.)

Three verified points follow: the 2017 package is formally *Basel III: Finalising post-crisis reforms*, published 7 December 2017; **"Basel IV" is not a BCBS title**; and national variants carry their own names — the Chair himself lists "Basel 3.1 and Basel 3.5" as domestic labels. The EU's and the UK's instrument names, and the specifics of each regime, belong to the [Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md) §7; this guide notes only that the naming is domestic, and that a reader should not attribute "Basel IV" to the Committee.

### 11.7 "The 2017 finalisation was a compromise nobody defended"

**As put:** the final package satisfied neither the industry nor the reformers; it was endorsed by the GHOS because something had to be endorsed; and the largest member has since spent years not implementing it.

**What the record supports:** the endorsement date and mechanism (GHOS, 7 December 2017); the long implementation tail (effective 1 January 2023, with a five-year phase-in for some elements; "expected to be nearly complete by the first half of 2027"; "with few exceptions, all member jurisdictions have publicly announced that banks must apply the standards by April 2027 or earlier" — rcap page); the United States at "adoption in progress" with draft rules as of 30 November 2026 (BIS workbook); and the Chair's own admission that "regulatory ratios did not cease to matter. But they did not tell the whole story" (30 September 2026).

⚠ "A compromise nobody defended" is an assertion from the critical literature. No BIS document read in this pass contains a member's or a Chair's statement that the 2017 package was unloved, and the guides's own reading is that the Chair's 2025 and 2026 speeches are defences of it ("It is therefore crucial that we implement all outstanding Basel III standards in full and consistently, and as soon as possible"). The guide prints the assertion, records the counter-evidence, and does not score the point.

### 11.8 What the criticism cannot say

One thing is worth stating because it is often glossed over: **the critics do not have an alternative mechanism.** No one proposes a treaty; no one proposes giving the Basel Committee sovereign power; no one has a different body that would set a minimum capital standard for banks that operate in 28 jurisdictions and produce a level playing field. The critique lands as a complaint about process, and the process is the only one that has ever produced the outcome. That is not a defence of the Committee; it is a fact about the argument, and §14 states the same point from the other side.

---

## 12. The Implementation Record in 2026

### 12.1 What the Committee says about itself, in its own numbers

Two dated snapshots, both from the Committee's own pages, and both worth keeping apart:

**The RCAP page, "Basel III adoption progress summary (September 2026)":**

- "As of 30 September 2026, three quarter of the member jurisdictions have published their rules adopting the final Basel III, ie *all* standards with an implementation date of 1 January 2023."
- "Since the last summary as of end-September 2025, three jurisdictions have published additional Basel III standards."
- "Overall, the implementation of the final Basel III standards is now completed in **47%** of the member jurisdictions."
- "The revised credit risk and operational risk standards, as well as the output floor, are effective in **around 85%** of the member jurisdictions, the CVA standard in **nearly 70%**, and the revised market risk standards in **more than 40%**."
- "the implementation of the final Basel III standards is expected to be nearly complete by the first half of **2027**. With few exceptions, all member jurisdictions have publicly announced that banks must apply the standards by **April 2027** or earlier."
- Footnote: "The status of implementation in Russia is not included in this summary or the accompanying dashboard as its progress has not been updated since end-September 2021."

**The GHOS, 9 March 2026:** "Members continue to make good progress with implementation. About **75%** of member jurisdictions have now implemented, or will shortly implement, the standards, and the remaining jurisdictions have communicated their plans to do so." The same release records the GHOS tasking the Committee "with continuing to monitor and assess the full and consistent implementation of Basel III", and endorsing targeted reviews of the cryptoasset standard and of the G-SIB assessment methodology.

Note the difference in verbs: the March 2026 GHOS counts "implemented, **or will shortly**"; the September 2026 page counts "**completed**" at 47%. Both are true at their own date and definition; a reader quoting either should quote the definition with it.

### 12.2 The jurisdiction-level record: what this guide counted from the BIS workbook

The rcap page publishes the raw data behind the dashboard: a workbook of adoption status by jurisdiction and standard, with reporting periods from 30 September 2011 to the latest period in the file, **30 November 2026** (Excel serial 46356). This guide downloaded it on 27 December 2026, counted the 27 jurisdictions present (Russia absent, per the footnote above) and counted the rows whose implementation status reads "final rule in force (published and implemented by banks)" for the six standards carrying a 1 January 2023 implementation date.

| Standard (1 Jan 2023 package) | Jurisdictions with final rule **in force**, of those to whom it applies | Of 27 |
|---|---|---|
| Revised standardised approach for credit risk | 23 of 27 | 85% |
| Revised operational risk framework | 23 of 27 | 85% |
| Revised IRB approach for credit risk | 20 of 24 (3 not applicable) | 83% of applicable |
| Output floor | 19 of 22 (5 not applicable) | 86% of applicable |
| Revised credit valuation adjustment framework (CVA) | 19 of 27 | 70% |
| Revised minimum requirements for market risk | 11 of 26 (1 not applicable) | 42% of applicable |
| *For comparison:* IRRBB | 25 of 27 | 93% |
| *For comparison:* LCR, NSFR, large exposures, risk-based capital | 27 of 27 each | 100% |
| *For comparison:* **cryptoassets** (SCO60, effective 1 Jan 2026) | **2** of 22 applicable (5 not applicable) | 9% of applicable |

Three things follow from the table, and they are the substantive findings of this section.

**First, the page's per-standard percentages reproduce exactly from the workbook once "not applicable" rows are excluded:** credit risk 23/27 = 85%, operational risk 23/27 = 85%, CVA 19/27 = 70%, market risk 11/26 = 42%. That is a strong cross-check: the summary's "around 85%", "nearly 70%" and "more than 40%" are literal counts of jurisdictions in the workbook, with the denominator being jurisdictions to which the standard applies.

**Second, one number does not reconcile.** The summary's headline "implementation of the final Basel III standards is now completed in 47% of the member jurisdictions" cannot be reproduced from this workbook at 30 November 2026: this guide finds **10 of 27 jurisdictions (37%)** — Canada, China, Hong Kong SAR, Indonesia, Japan, Korea, Saudi Arabia, Singapore, South Africa and Switzerland — with all six of the 1 January 2023 standards either in force or not applicable (and **9 of 27, 33%**, if "not applicable" is required to be "in force" instead). The difference is in the definition of "completed", which the page does not state; the two numbers are printed here side by side rather than reconciled. ⚠ This is a genuine open discrepancy, recorded in §16 and §17.

**Third, the market-risk standard is the structural lag.** Eleven of 26 applicable jurisdictions (42%) have the revised market-risk standard in force, two years after the Committee's own assessment of "more than 40%". For the credit and operational risk standards the figure is 85%; for market risk it is 42%. Whatever a reader concludes about the Committee's power, the gap between the strongest and weakest standard within the same package is the record's own evidence that implementation is uneven by subject matter, not by commitment to the framework as a whole.

### 12.3 Who is late, and what "late" looks like in the status column

The workbook's own labels, read on 30 November 2026, give the laggards without narrative:

- **United States.** Market risk, credit risk (SA and IRB), operational risk and CVA: "adoption in progress" — "draft regulation published". **Output floor: "not applicable".** Cryptoassets: "adoption not started". This is the only one of the 28 jurisdictions whose status for the core 2023 standards is a draft. The Committee's own pages do not explain the US position, and this guide does not narrate US domestic politics; the status column is the record.
- **Türkiye.** "Adoption in progress" — "draft regulation published" for the RWA standards and leverage revisions; the crypto standard "adoption not started".
- **Australia.** Market risk: "adoption not started" ("draft regulation not published"); cryptoassets "adoption not started". Australia's credit risk and operational risk standards are in force.
- **Indonesia** shows the 2023 standards in force and market risk in force (1 January 2024); its crypto status is "not applicable".
- **Cryptoassets, more broadly:** only **2 of 22** applicable jurisdictions report a final rule in force (Canada and Hong Kong SAR); 11 are "adoption in progress" with a draft published (including the EU, France, Germany, Italy, Luxembourg, Spain, Sweden, the Netherlands, Belgium, Brazil, Singapore); 9 are "adoption not started" (Australia, China, Japan, Korea, South Africa, Switzerland, Türkiye, United Kingdom, United States); 5 are "not applicable". The standard whose effective date slipped from 1 January 2025 to 1 January 2026 (§6.2) has the weakest adoption record of any in the Framework.

Two dates make the "late" column concrete for the largest jurisdictions: the workbook records the **United Kingdom** as having published final rules on 20 January 2026 to take effect **1 January 2027**, and the **European Union** as having published final rules on 4 June 2026 to take effect **1 January 2027** (for the market-risk standard; EU credit risk rules are recorded in force from 1 January 2025). India's revised credit risk rules are recorded as final rules published, notified to the Committee on 27 April 2026, with implementation **1 April 2027**; Mexico's output floor rule is recorded as a final rule published, notified on 26 March 2026, with implementation **1 January 2028**.

### 12.4 The jurisdictional assessments in this cycle

The assessment side of the record, dated, from the rcap page and the publication pages:

- **Hong Kong SAR, 15 December 2026 — compliant** (Basel III credit and operational risk weighted asset standards). 36 pages. Press release: "Basel Committee finds Hong Kong SAR compliant with Basel III credit and operational risk standards".
- **Canada, 13 October 2026 — largely compliant** (leverage ratio).
- **Australia, Japan, Korea — October 2026** (leverage ratio); **the RWA assessments** for Hong Kong were published in December 2026 (Q4 2026 slot), with Japan, Korea and Singapore scheduled for Q4 2027 and the EU, Switzerland and the United States for **Q2 2029**.

What the site does not report in text — and this is worth being explicit about — is a narrative account of any jurisdiction's *reasons* for delay. The dashboard is a colour-coded table; the workbook is the data; the reports grade what has been legislated. If a reader wants the politics of the US endgame, the UK's "Basel 3.1" timetable or the EU's CRR3, this site will give them dates and statuses and nothing else. The sibling [Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md) §7 carries the national regimes; the Committee's own record stops at the status column.

### 12.5 The Chair's own summary of what implementation bought

One paragraph from the Chair's 30 September 2026 speech belongs to the implementation record, because it is the Committee's claim of effect:

> "Banks have significantly increased their loss-absorbing capital positions. Since 2011, banks' Common Equity Tier 1 (CET1) risk-based ratio has increased by over 40% and now stands at 14%. ... at a system-wide level, the amount of debt in the global banking system relative to loss-absorbing capital has almost halved, from 30x to 17x. ... The share of high-quality liquid assets held by banks stands at over 20%, and banks rely significantly more on stabler sources of funding."

(Footnotes of the speech: the CET1 figure is "for a balanced sample of 68 large internationally active banks"; the leverage figure for "a balanced sample of 51".)

And he immediately qualifies it, in a passage that §14 uses: "Time and again, we saw that failed or distressed banks met their minimum capital requirements. ... the likes of Northern Rock, Banco Popular, Credit Suisse and Silicon Valley Bank were all deemed to have met capital (and in some cases, liquidity) requirements before becoming distressed."

## 13. On the 2026 Agenda

### 13.1 What the site's own front page says, dated

The overview page read on 27 December 2026 carries the most recent items, and the dates are the guide's evidence that the Committee is a live institution rather than a historical one:

- **15 December 2026**, implementation report: "Regulatory Consistency Assessment Programme (RCAP): Assessment of Basel III credit and operational risk weighted asset standards – Hong Kong SAR" (§8.5).
- **8 December 2026**, consultative, **status Open**: "Liquidity – Targeted review of the Principles for Sound Liquidity Risk Management and Supervision" (§13.2).
- **30 November 2026**, standards: "Risk weight for the Inter-American Investment Corporation", integrated into the consolidated Framework.
- **30 November 2026**, consultative: "Various technical amendments", comments by 14 January 2027.
- **9 November 2026**, consultative: "Interest rate risk in the banking book – additional Pillar 2 guidance", responding "to shortcomings identified in banks' management of IRRBB".
- **5 November 2026**: "Consolidated guidelines – consequential amendments", the new consolidated-guidelines section of the site (§5.4).
- **19 October 2026**: BCBS Newsletter No 37, AML/CFT supervisory newsletter.
- **16 October 2026**: a standard, "Amendments to G-SIB framework to address window dressing", published the same day as a consultation on a fuller "Global systemically important banks – methodology review".
- Speeches: **30 September 2026**, Erik Thedéen, "Strong and modern supervision in a fast-moving world" (24th ICBS, Bali); **10 December 2025**, Neil Esho, "Just get it done" (20th High-Level Meeting); **15 October 2025**, Thedéen, "Implementation, innovation and interconnections".

### 13.2 The liquidity consultation of 8 December 2026, quoted

This is the Committee's open consultation as of this pass, and it is interesting for three reasons: it is the first targeted review of the 2008 liquidity principles since their 2019 review was completed; it is written into the new consolidated-guidelines taxonomy (module **LQY10**); and its four objectives are all about the boundary between a bank's liquidity and a central bank's balance sheet:

> "The Basel Committee on Banking Supervision is consulting on targeted changes to the Principles for Sound Liquidity Risk Management and Supervision (LQY10). The Committee is updating the principles to reflect four objectives: (i) to reflect the risk associated with short-term acute liquidity shocks; (ii) to clarify the role of central bank liquidity facilities in liquidity risk management; (iii) to clarify the importance of operational readiness to access central bank facilities when they are included in liquidity risk management; and (iv) to highlight the importance of banks' capacity to monetise assets. The Committee welcomes comments on the proposed changes set out in the consultative document by 8 March 2027."

(Publication page, 8 December 2026; 38-page PDF; comments due 8 March 2027 — exactly 90 days.)

The four objectives are recognisably the Committee's response to the 2023 banking turmoil: acute short-term shocks (the deposit-run problem), central bank facilities (the lender-of-last-resort boundary), operational readiness (collateral pre-positioning), and asset monetisation (the hold-to-maturity illusion). The predecessor principles are the 17 principles of 25 September 2008, still marked "Current" on their own page; the 2019 review that "complet[ed] review of Principles for sound liquidity risk management and supervision" is dated 17 January 2019.

### 13.3 The Chair's 30 September 2026 speech, and why it matters to this guide

The speech is the best single document on the Committee's own view of what it is for, and it is unusually useful because it is a defence of *supervision* against the market's fixation on *regulation*. Five passages:

1. **On the label and the attention it gets:** "The Basel Committee is often associated with regulation. ... 'Basel III' or whatever trendy domestic variant labelling is preferred (which range from decimal tenths, including Basel 3.1 and Basel 3.5, to Basel IV or even apparent Hollywood blockbuster references). Online searches for the Committee's regulatory outputs exceed those of its supervisory ones by over 2,500%."
2. **On what supervision is that a ratio is not:** "A ratio tells us where a bank stands at a particular moment; it is a snapshot. But supervision is the film. Supervision asks how it got there, where it may be heading and how it is likely to respond when conditions change."
3. **On the three verbs:** "Supervisors must see risks early. They must say clearly what needs to change. And they must act when change does not happen. ... An unresolved supervisory finding is not an outcome. It is a record of unfinished business."
4. **On the name:** "We are not the Basel Committee on Banking Regulation. We are the Basel Committee on Banking Supervision."
5. **On the new subjects:** "Supervisors increasingly need to understand technology architecture, cloud dependencies, cyber security, data governance and AI. They need to follow the links between banks and non-bank financial intermediation. ... The supervisor of the future will need to speak at least three languages: finance, technology and human behaviour."

The speech also contains the three commitments the Chair asked of the supervisory community — "invest in our institutions", "invest in our people", "invest in trust" — and the line that gives the guide its §14 critique its title-level phrase: "When it fails, the results can be spectacular. When it succeeds, the results are often invisible. In financial stability, success is an orphan."

And it contains a sentence that a reader of §10 will recognise as the Committee's own account of its political environment: "the evolving political economy landscape is questioning the role of independent central banks and supervisory authorities."

### 13.4 The two-year work programme: four themes

"The Basel Committee maintains a two-year work programme that outlines the strategic priorities for its policy, supervisory and implementation activities. The programme is endorsed by the Group of Governors and Heads of Supervision and is developed under the direction of the Committee Chair." (work-programme page; the version read on 27 December 2026 is headed "Basel Committee work programme and strategic priorities for 2025/26".) Four themes, with the page's own detail:

1. **Basel III implementation** — "The full, timely and consistent implementation of Basel III continues to be the highest priority"; monitoring of adoption; completion of the NSFR/LEX jurisdictional assessments and initiation of "those related to the outstanding Basel III standards".
2. **Risk assessment and safeguarding resilience** — a "deep dive analytical investigation on banks' interconnections with non-bank financial intermediation"; a "twin-tracked response to the 2023 banking turmoil": "(i) strengthening supervisory practices; and (ii) assessing whether specific features of the Basel Framework performed as intended during the turmoil, such as liquidity risk and interest rate risk in the banking book".
3. **Digitalisation of finance** — "horizon scanning ... including on artificial intelligence-related issues"; monitoring "cryptoasset market developments and the implementation of its finalised cryptoasset prudential standard and related disclosure framework"; "digital fraud from a prudential perspective"; and supervisory initiatives including "the finalisation of the Committee' supervisory principles for the sound management of third-party risk and work on information and communication technology risk management".
4. **Liquidity** — "practical supervisory tools related to the supervision of banks' liquidity risk", with "potential additional measures aimed at revising the regulation of liquidity risk ... over the medium term".

⚠ The page read on 27 December 2026 still displays the 2025/26 programme; whether a 2026/27 programme has been published was not checked, and this guide does not assert its contents.

### 13.5 The GHOS instructions of 9 March 2026

Three items from the GHOS meeting of 9 March 2026, all dated and quotable:

- **Implementation:** "The GHOS took stock of the implementation status of the outstanding Basel III reforms. ... The GHOS tasked the Committee with continuing to monitor and assess the full and consistent implementation of Basel III."
- **Crypto:** "a review of specific elements of the Committee's prudential standard for banks' cryptoasset exposures in light of recent cryptoasset market developments" — the standard in question being the SCO60 chapter of §6.2, whose base text on the site is still the 16 December 2022 publication.
- **G-SIB methodology:** "a targeted review of the governance and transparency of the assessment methodology for global systemically important banks (G-SIBs), in line with the process of ongoing monitoring and review of the G-SIB framework" — and the October 2026 consultation on the G-SIB methodology review is the follow-through.

So the 2026 agenda, in the Committee's own dates, is: implement Basel III (with a 2027 end-date and an assessment programme running to 2030), finish the liquidity and IRRBB reviews opened in late 2026, review the crypto standard, review the G-SIB methodology, and keep watching digitalisation and AI.

---

## 14. The Case Against the Thesis

This section is printed as strongly as the evidence allows, as the guide's brief requires. It is not a rebuttal, and the guide does not declare a correct option. The four propositions below are the ones a competent adversary would put; each is stated in its strongest form, with the record that supports it.

### 14.1 "A committee with no power is a committee whose output is a suggestion"

The thesis says the Committee's authority is a consultation process and a peer-review programme. The adversary says: that is a description of a suggestion with a filing system.

Take the record. The Charter says the decisions "do not have legal force" (§3), which means a member that declines is not in breach of anything — there is no court, no arbitration, no sanction, no seat-forfeiture. The Committee's own strongest instrument is a grade written by peers against a rule the graded country wrote itself. And the largest member's own data says the 2023 package is at the draft-rule stage in the period ended 30 November 2026, with the output floor "not applicable" and the crypto standard "adoption not started" (BIS adoption-status workbook). If the largest balance sheet in the system can hold the standard at draft for four years, then "authority" is not the right word for what the Committee has.

The adversary's strongest evidence is not the US; it is **the crypto standard**. SCO60 was published on 16 December 2022, amended on 14 December 2023, 13 May 2024, 17 July 2024 and 27 November 2024, and given a new effective date of 1 January 2026. As of 30 November 2026 — eleven months after its effective date — **2 of 22 applicable jurisdictions** record a final rule in force. Nine, including the United Kingdom, Switzerland, Japan, Korea, China and the United States, record "adoption not started". A committee whose newest standard has been adopted by two jurisdictions, one year after its effective date, is a committee whose output is a suggestion — or a committee whose influence operates on a timescale of decades and should not be described in the vocabulary of compliance at all.

**The record the adversary must answer:** 47% completion of the final Basel III package, 85% for the credit and operational risk standards and the output floor, 100% for the LCR, NSFR, large exposures and the original risk-based capital framework; the 2017 package endorsed by the GHOS and then legislated in 19 of 22 applicable jurisdictions for the output floor. That is not a suggestion either. The two readings are both supported; the guide does not choose.

### 14.2 "The single most consequential banking rule of the century was written by people nobody elected"

The adversary's case is structural and, on the record, unanswerable in its narrow form: the people who wrote the 2010 calibration and the 2017 finalisation were appointed officials, sitting in a room composed by a rule that weights seats by the size of national banking sectors (Charter §4), served by a secretariat "mostly on temporary secondment from BCBS members" (Charter §11), deciding by consensus with no published minutes (Charter §8.4). No parliament voted on Basel III's calibration. The 2010 decision was taken by the GHOS — governors and heads of supervision — on 12 September 2010, and presented to the G20 in Seoul in November 2010 as a fait accompli for endorsement.

The stronger form of the critique is not "they were not elected" but "**the people who were elected could not have written this**". The calibration required data that only the supervisors had (the QIS results, referenced in the 12 September 2010 release as "preliminary results of the Committee's comprehensive quantitative impact study"); no legislature could have produced it, and no legislature can now amend it without amending its own supervisor's rules. The democracy deficit is not a gap in the Committee's procedure; it is the price of the standard existing at all.

**The record the adversary must answer:** the same officials are domestically accountable — the MAS notice is issued under named sections of the Banking Act 1970, the EU and UK instruments are made under their own statutory processes, and the IMF/World Bank grade the supervisors themselves. Accountability is not absent; it is indirect, slow and never exercised on a Basel document as such. Whether that is enough is the normative question the guide will not settle.

### 14.3 "The compliance is real but the process is a committee — the thesis flatters it"

The adversary's sharpest point is about **causation**. The thesis attributes the outcome to the process: membership commitments, consultation, peer review, the scorecard. But the observable compliance has other candidate causes, and they are not procedural:

- **The level playing field is a competitive fact, not a moral one.** The Committee's own founding: the 1988 Accord was designed "to remove a source of competitive inequality arising from differences in national capital requirements" (history page). A jurisdiction that does not implement is not sanctioned — it is out-competed, or its banks are, by competitors whose home state applies a stricter rule. The 2000s and 2010s are full of jurisdictions adopting Basel rules they did not vote for; the reason is competition for capital and for the right to be called a serious banking centre, not the consultation process.
- **The market is the enforcer.** The Chair's own numbers are market numbers: CET1 at 14%, debt-to-capital halved from 30x to 17x. No peer review produced 14% CET1; disclosure (Pillar 3), stress-test expectations and equity investors did.
- **The scorecard grades text.** The Handbook says the assessor "is not expected to verify the actual implementation by banks if a regulation is compliant with the Basel provision". So the observable compliance is compliance of *rules*, not of *banks* — and the thesis has been sliding between the two.
- **Procedures are cheap.** A 90-day consultation, 198 published consultative documents and 820 publications are a great deal of paper and almost no cost to the Committee. The adversary says the guide has mistaken a lot of activity for authority.

**The record the adversary must answer:** that attribution is also a story. If competition and markets were doing the work, the market-risk standard would not sit at 42% and the crypto standard at 9%; competitive pressure is uniform across standards and adoption is not. Something standard-specific is operating, and the Committee's own monitoring produces the only dataset that shows where it is not. The thesis does not claim the Committee causes compliance alone; it claims the committee's process is what turns a standard into a number in a national statute. The adversary is right that the causal weight is contested.

### 14.4 "The scorecard measures adoption of text, not safety of institutions"

This is the critique that carries the most weight with a supervisor, and the evidence is in the Committee's own documents.

- **The scope is the text.** RCAP reviews "the extent to which domestic regulations ... are aligned with the minimum regulatory standards"; the Handbook excludes "issues relating to the functioning of regulatory frameworks and the effectiveness of implementation and supervisory frameworks"; the assessor does not verify bank implementation if the regulation is compliant (Handbook §1.2, §3).
- **The Committee's own Chair names banks that met the ratios and failed.** "Time and again, we saw that failed or distressed banks met their minimum capital requirements. ... the likes of Northern Rock, Banco Popular, Credit Suisse and Silicon Valley Bank were all deemed to have met capital (and in some cases, liquidity) requirements before becoming distressed." (30 September 2026.) And: "The absence of a regulatory breach is therefore not evidence of the absence of risk."
- **The scorecard lags the risk by design.** The RWA and leverage-ratio assessments of the 2017 finalisation — the standards dated 1 January 2023 — run to **Q2 2030**. A jurisdiction can be compliant on the 2012 rules until 2016, compliant on the LCR until 2017, compliant on the NSFR until 2025, and not graded on the current credit-risk rules until 2029 or 2030. The audit arrives after the cycle it audits.
- **And the grade is likely to be a pass.** Hong Kong is "compliant"; Canada "largely compliant". The scale has two rungs lower but the distribution clusters at the top; a graded system with no sanction and a top-heavy distribution is a certificate, not a safety check.

**The record the adversary must answer:** the Committee knows, and has said so. The Chair's 30 September 2026 speech is, read in full, an argument that supervision (not regulation) is where safety lives, and that the Core Principles — which are assessed by the IMF and World Bank against supervisory practice, not against texts — are the point of the exercise. RCAP grades the rulebook; the FSAP grades the supervisor; the evaluation strand ("effectiveness of the implemented Basel standards in achieving the intended goals") is the Committee's third answer. Whether those three together measure safety rather than text is, on the record, an open question.

### 14.5 What the adversary would ask the next author to check

A short list, because honesty about the thesis includes honesty about what would falsify it: whether any jurisdiction has ever been denied something (a seat, a voice, an equivalence recognition) because of a Basel grade; whether a bank has ever been sanctioned because its home rule got a "largely compliant"; whether the FSAP's Core Principles grades correlate with subsequent bank failures; and whether the crypto standard's 2-of-22 adoption becomes 20 of 22 by 2028. If those answers come back in the Committee's favour, the thesis's strong form survives; if they come back negative, §1.2's four mechanisms are a description of a newsletter with a vocabulary of obligation.

The guide does not declare an option. It notes that the question is answerable only with the next decade of the same data — and that the Committee publishes it, which is the one authority it unambiguously has.

---

## 15. A Cymbal Bank Worked Example: One Standard's Journey

**The fictional parts of this section are the Cymbal Bank elements only — its internal dates, committees, cost figures and system names — and they are labelled ILLUSTRATIVE where they appear.** Every Basel, MAS and BIS date, notice and status in the three layers below is real and was verified in this pass. Cymbal Bank is a fictional Singapore-incorporated full bank, used throughout this series; it is subject to MAS Notice 637 for capital and to MAS's crypto-asset rules for crypto exposures.

### 15.1 The question the example answers

When the Committee publishes a standard, when does it reach a bank's books, and what is in between? Take the **cryptoasset standard (SCO60)** — because it is the worst-adopted standard in the Framework (§12.2), which makes the gaps easiest to see — and the **2017 finalisation** as it landed in Singapore, which makes the normal case visible.

### 15.2 Layer 0: the BCBS paper, dated

| Date | Event | Source |
|---|---|---|
| 16 December 2022 | *Prudential treatment of cryptoasset exposures* published, as new chapter SCO60; "the Committee has agreed to implement by 1 January 2025" | bis.org/bcbs/publ/d545.htm |
| 16 December 2022 | GHOS endorses the standard the same day | bis.org media release, 16 December 2022 |
| 14 December 2023 | SCO60 version re-published (effective 1 January 2025) | Basel Framework timeline, SCO60 |
| 13 May 2024 | SCO60 version re-published (effective 1 January 2025) | Basel Framework timeline, SCO60 |
| 17 July 2024 | SCO60 version re-published (effective 1 January 2026) | Basel Framework timeline, SCO60 |
| 27 November 2024 | SCO60 final version published, effective **1 January 2026** | Basel Framework timeline, SCO60 |
| 9 March 2026 | GHOS endorses "a review of specific elements of the Committee's prudential standard for banks' cryptoasset exposures" | bis.org media release, 9 March 2026 |

Five versions in twenty-three months, and a one-year deferral of the effective date. The layer-0 timeline alone is a refutation of any picture of the Committee as a body that publishes and forgets.

### 15.3 Layer 1: the national instrument — what MAS has, and has not, done

This is the layer that makes the Committee's "effective as of" date real or not, and the Committee's own data answers for Singapore:

- **In the BIS RCAP adoption-status workbook, period 30 November 2026**, Singapore's row for **Cryptoassets** reads: adoption status "adoption in progress"; implementation status "draft regulation published". (For contrast, Singapore's rows for the 2017 finalisation read: credit risk (SA and IRB), operational risk, output floor, CVA, market risk — "final rule in force (published and implemented by banks)", with the output-floor rule dated **1 July 2024** and the date of communication to the Committee recorded as **8 June 2023**.)
- **The national instrument for capital is verified and real:** MAS **Notice 637, "Risk Based Capital Adequacy Requirements for Banks Incorporated in Singapore"**, issued pursuant to Banking Act 1970 sections 10(2), 10A(1), 10B(1) and 65(2), applying to locally-incorporated full banks and wholesale banks, "last revised 15 December 2026" (mas.gov.sg). Its amendment history on the MAS page dates the final-Basel-III transposition precisely: a **new Notice 637 dated 20 September 2023 took effect on 1 July 2024**, cancelling the 2012 notice; amendments dated 25 November 2024 took effect 1 January 2025; amendments dated 9 October 2025 took effect 1 January 2026; and an amendment dated 15 December 2026 takes effect **1 January 2027**. The implementation timetable was announced in **PPD 08/2023, "Implementation Timeline for the Final Basel III Reforms in Singapore", dated 8 June 2023** — which is the same 8 June 2023 date the BIS workbook records as Singapore's date of communication.

Two independent records (MAS's notice history and the BIS workbook) therefore agree to the day on both the announcement (8 June 2023) and the effective date (1 July 2024). That is the cleanest evidence in this guide that the "layer" model is not a metaphor: the BIS dashboard is populated from national communications, and the national communication is a published circular.

The gap between layer 0 and layer 1 for the 2017 finalisation, in days:

- BCBS publication of the finalisation: **7 December 2017**; BCBS effective date **1 January 2023**.
- MAS implementation-timeline circular: **8 June 2023** — 2,009 days after the BCBS publication, and 158 days **after** the BCBS effective date.
- MAS Notice 637 effective: **1 July 2024** — 547 days after the BCBS effective date, i.e. 18 months late by the Committee's own clock.
- And for the crypto standard the gap is still open: BCBS effective date **1 January 2026**; Singapore status on **30 November 2026** "adoption in progress — draft regulation published"; the Committee's own dashboard carries no Singapore final-rule date for SCO60.

### 15.4 Layer 2: the supervisory expectation and the peer review

Two mechanisms touch Cymbal Bank at this layer.

**The MAS circular.** PPD 08/2023 is the instrument by which a Singapore bank learns the national timetable; it is also the datum the Committee's dashboard consumes. A bank that reads the BIS dashboard and the MAS circular sees the same date, and that is a feature: the dashboard's authority to a compliance function is that it is not the Committee's opinion but the supervisor's own publication re-published.

**RCAP.** Singapore's assessment history, as published on the rcap page: risk-based capital standards **March 2013** (a "Level 2" report); LCR **December 2016**; NSFR and large exposures **March 2020**; post-assessment self-reports in **March 2015, 2016, 2017, 2018 and 2019**. Its next assessments are scheduled: **RWA (credit and operational risk) Q4 2027**; **leverage ratio Q2 2028**. This guide did not open the Singapore reports to quote their grades; the dates and the schedule are the verified facts, and they are enough to make the point: the peer review of Singapore's implementation of the 2023 standards will be published **four to five years after those standards took effect**.

⚠ The RCAP view of Cymbal Bank's own jurisdiction is therefore *visible but late*: a Singapore bank in 2027 will be reading a 2013-vintage grade while its 2026 rulebook (Notice 637 as amended, effective 1 January 2027) has not yet been graded at all. That is §14.4's critique in a single sentence, and it is a fact about the schedule, not an opinion.

### 15.5 Layer 3: Cymbal Bank's books — ILLUSTRATIVE

*Everything in this subsection is invented for illustration. The dates are plausible, not real; no real bank's programme is described.*

Cymbal Bank's crypto-asset programme, as a compliance function would have run it, with the real dates above as anchors:

| When (illustrative) | What Cymbal did | Layer it was reacting to |
|---|---|---|
| Dec 2022 – Mar 2023 | Reading group on SCO60 (d545, 16 Dec 2022); first gap analysis against the bank's custody, trading and tokenised-deposit exposures; classification of each exposure into Group 1 (tokenised traditional assets, stablecoins meeting conditions) and Group 2 (unbacked crypto) | BCBS paper |
| Q2 2023 | Risk committee note: the standard's effective date (1 Jan 2025) is 18 months away; MAS has not yet legislated; Cymbal decides to build the classification and data capture but not to commit the capital model | BCBS date vs national silence |
| Dec 2023 – May 2024 | Programme pauses twice as SCO60 is re-published (14 Dec 2023, 13 May 2024); the infrastructure credit and stablecoin conditions move; the bank's vendor contract is re-scoped | SCO60 amendments |
| Jul – Nov 2024 | Third and fourth re-publications (17 Jul 2024, 27 Nov 2024): effective date moves to 1 Jan 2026; Cymbal re-baselines to the November version; the Group 2 exposure limit (the standard's concentration cap) is modelled on the bank's actual book | BCBS final version |
| Q1 2026 | 1 January 2026 passes: the BCBS effective date arrives with **no** MAS final rule. Cymbal's crypto book continues under its existing treatment; the bank's legal team records the position as "prudential standard adopted by the Committee; national implementation pending" | Gap between layers 0 and 1 |
| Q4 2026 (illustrative) | Cymbal's board risk committee asks the question this guide is about: "if we are not yet required to compute the Group 1/Group 2 capital charge, what is our exposure if the supervisor expects us to be ready?" The answer is a readiness pack — classification, data lineage, capital impact under the standard as written — because the supervisory expectation can run ahead of the rule | Layer 2 |

The cost, in the illustration: a corporate-and-documentary exercise in 2023, a paused build in 2024, a classification and data-lineage programme in 2025–26, and no final rule to comply with. The gap between the Committee's effective date (1 January 2026) and the national instrument is, for Cymbal, the single largest risk in the programme — not because the rule is hard, but because the rule is not yet the supervisor's rule.

### 15.6 The gap, assembled

| Layer | Document | Date | Lag from the BCBS effective date |
|---|---|---|---|
| 0 — BCBS | *Basel III: Finalising post-crisis reforms* | 7 Dec 2017; effective 1 Jan 2023 | — |
| 1 — national instrument | MAS PPD 08/2023 timeline; MAS Notice 637 (20 Sep 2023) | 8 Jun 2023; effective 1 Jul 2024 | +547 days |
| 2 — supervisory/peer review | RCAP Singapore RWA assessment scheduled Q4 2027 | Q4 2027 | +4.75 years (to 1 Oct 2027) |
| 0 — BCBS | SCO60 cryptoasset exposures, final version | 27 Nov 2024; effective 1 Jan 2026 | — |
| 1 — national instrument | Singapore: adoption "in progress", draft regulation published | status at 30 Nov 2026 | +333 days and counting |
| 2 — supervisory/peer review | no crypto-specific RCAP assessment scheduled on the current timetable | — | — |

The worked example's conclusion is narrow and does not depend on the thesis: **the Committee's effective date is not a date on which a bank must do anything.** The date on which a bank must do something is the date in its own supervisor's instrument; the Committee's date is the date by which the supervisor has promised the Committee it will have one. Cymbal Bank's crypto programme is the case where that promise is visibly late, and the capital programme is the case where it was kept — 18 months late, then kept.

## 16. Claims Audit

Every date, count, name, title, grade and quotation in this guide was checked at a source during this pass (27 December 2026). Verdicts: **verified** (read at the issuing body's own page or document), **flagged** (true but with a material qualification, or derived rather than quoted), **rejected** (asserted elsewhere, not supported by the source).

| # | Claim | Verdict | Source and date |
|---|---|---|---|
| 1 | BCBS has 45 members from 28 jurisdictions; central banks and authorities with formal responsibility for supervision | **Verified** | bis.org/committees/bcbs/overview and /committees/bcbs/governance, read 27 Dec 2026 |
| 2 | Nine observers: 3 central banks (Chile, Malaysia, UAE) + 6 bodies (BIS, Basel Consultative Group, EBA, European Commission, FSB, IMF) | **Verified** | governance page observer tables, read 27 Dec 2026 |
| 3 | The membership table's 28 rows sum to 45 institutions (14 × 2, 1 × 4, 13 × 1) | **Verified** by this guide's own count of the table | governance page, read 27 Dec 2026 |
| 4 | Membership expanded in 2009 and again in 2014 | **Verified** (quoted) | governance page |
| 5 | "Expanded from 12 to 27 jurisdictions in 2009" | **Flagged** — not found in those words; 1988 list = 11 jurisdictions (G10 + Luxembourg), Sept 2010 GHOS release lists 27 | 1988 Accord fn 1; bis.org media release 12 Sep 2010 |
| 6 | Established by the central bank Governors of the Group of Ten at the end of 1974, after "serious disturbances in international currency and banking markets (notably the failure of Bankhaus Herstatt)" | **Verified** (quoted) | bis.org/bcbs/history.pdf |
| 7 | Initial name "Committee on Banking Regulations and Supervisory Practices" | **Verified** (quoted) | bis.org/bcbs/history.pdf |
| 8 | Date the name changed to "Committee on Banking Supervision" | **Flagged** — not found at bis.org; interval only: the 1988 Accord (15 July 1988) is published under the new name | 1988 Accord PDF cover |
| 9 | Herstatt closure on 26 June 1974 and the FX settlement-timing mechanism | **Flagged** — BIS confirms the failure as proximate cause; date and mechanism not verified at bis.org in this pass | bis.org/bcbs/history.pdf |
| 10 | First meeting February 1975; meetings three or four times a year since | **Verified** (quoted) | bis.org/bcbs/history.pdf |
| 11 | First output 1975 "Concordat"; revised May 1983 as *Principles for the supervision of banks' foreign establishments* | **Verified** (quoted) | bis.org/bcbs/history.pdf |
| 12 | Core Principles first published September 1997 with 25 principles | **Verified** (quoted) | bis.org/bcbs/history.pdf |
| 13 | April 2024 revision: 29 principles; published 25 April 2024; endorsed at 23rd ICBS, 24–25 April 2024, supervisors from >90 jurisdictions | **Verified** | bis.org/bcbs/publ/d573.htm; media release 25 Apr 2024; BCP40.1 |
| 14 | "A new principle 16 on operational resilience" | **Rejected** — P16 is "Capital adequacy"; P25 is "Operational risk and operational resilience" | BCP40 chapter, 25 Apr 2024 |
| 15 | RCAP established in 2012; all member jurisdictions participate | **Verified** (quoted) | RCAP Handbook, Nov 2025, §1.1 |
| 16 | RCAP operates on three levels | **Rejected as current description** — the Handbook describes two parts (timeliness; consistency, with jurisdictional and thematic strands); "Level 2" survives only in archive URLs and follow-up file names | RCAP Handbook §1.1; rcap page links |
| 17 | RCAP four grades: compliant, largely compliant, partially non-compliant, non-compliant; third grade renamed in 2025 from "materially non-compliant" | **Verified** (quoted, incl. footnote 16) | RCAP Handbook Table 2 and fn 16, Nov 2025 |
| 18 | Core Principles/FSAP grades still use "materially non-compliant" | **Verified** (quoted) | BCP20.9, 25 Apr 2024 |
| 19 | Hong Kong SAR assessed **compliant** on Basel III credit and operational risk RWA standards, 15 Dec 2026 | **Verified** (quoted) | publication page, 15 Dec 2026; press release "Basel Committee finds Hong Kong SAR compliant…" |
| 20 | Canada leverage-ratio assessment **largely compliant**, 13 Oct 2026 | **Verified** (quoted) | publication page, 13 Oct 2026 |
| 21 | "The BCBS does not possess any formal supranational authority. Its decisions do not have legal force." | **Verified** (quoted) | Charter §3; repeated in media-release "Note to editors" (9 Mar 2026) |
| 22 | Committee decisions are taken by consensus; meets generally three times a year; representatives must have authority to commit their institutions | **Verified** (quoted) | Charter §8.2, §8.3, §8.4 |
| 23 | Consultation normally 90 days, 45 days for technical amendments, compulsory for standards | **Verified** (quoted) | Charter §17; 8 Dec 2026 consultation (comments 8 Mar 2027); 30 Nov 2026 technical amendments (comments 14 Jan 2027) |
| 24 | Ten publication series; 94 standards, 99 guidelines, 198 consultative documents, 150 implementation reports, 820 publications in total | **Verified** (counts on the page, read 27 Dec 2026) | bis.org/committees/bcbs/publications |
| 25 | BCBS 239 (9 January 2013) is classified as a **Guideline**, not a Standard | **Verified** | bis.org/publ/bcbs239.htm |
| 26 | Basel Framework has 14 standards, chapter codes SCO, CAP, RBC, CRE, MAR, OPE, LEV, LCR, NSF, LEX, MGN, SRP, DIS, BCP; full PDF 1,430 pages | **Verified** | bis.org/committees/bcbs/basel-framework |
| 27 | Consolidated framework launched 15 December 2019 | **Flagged** — inferred from the site's own convention ("by default, this date is set to the launch date of the consolidated framework") and the 15 Dec 2019 effective date on pre-existing chapters; no launch press release was located | basel-framework page; SCO10, CAP30, CRE41, CRE70, LCR, NSF |
| 28 | Basel I published 15 July 1988, 8% minimum, implementation by end-1992, credit risk only; membership G10 + Luxembourg | **Verified** | 1988 Accord page and PDF; history page |
| 29 | Market-risk amendment January 1996 (effective end-1997); first use of internal models | **Verified** | history page |
| 30 | Basel II June 2004; three pillars; ~six years of preparation | **Verified** | history page |
| 31 | "Basel 2.5" is not a Committee title; the July 2009 package is *Enhancements to the Basel II framework* (13 July 2009) and *Revisions to the Basel II market risk framework* | **Verified** | bis.org/publ/bcbs157.htm; history page |
| 32 | Liquidity principles 25 September 2008, 17 principles; IRRBB 21 April 2016; large exposures 15 April 2014 (effective 1 Jan 2019); climate principles 15 June 2022 | **Verified** | bis.org/publ/bcbs144.htm; bcbs/publ/d368.htm; publ/bcbs283.htm; bcbs/publ/d532.htm |
| 33 | Crypto standard published 16 Dec 2022, amended 14 Dec 2023, 13 May 2024, 17 Jul 2024, 27 Nov 2024; final version effective 1 Jan 2026 | **Verified** | Basel Framework SCO60 timeline |
| 34 | Thedéen appointed 13 May 2024, term from 11 June 2024 for three years renewable once; succeeds Hernández de Cos, Chair since March 2019 | **Verified** (quoted) | bis.org media release 13 May 2024 |
| 35 | Past chairs table as printed; page prints Ingves's term as "2011-1019"; gap 1997–1998; no Lamfalussy or Duisenberg | **Verified** as printed / by absence | governance page, read 27 Dec 2026 |
| 36 | Ben Gully became Secretary General on 14 August 2026; Esho "Former Secretary General", joined Secretariat April 2006; last listed speech in role 10 Dec 2025 | **Verified** | bis.org/author/ben-gully; /author/neil-esho |
| 37 | GHOS is the oversight body; comprises central bank Governors and non-central bank heads of supervision from BCBS member jurisdictions; chaired by Tiff Macklem (2026); chaired by Jean-Claude Trichet in 2010; predecessor Villeroy de Galhau named in 2022 | **Verified** | BIS organisation overview; Charter §6; GHOS releases 12 Sep 2010, 9 Feb 2022, 9 Mar 2026 |
| 38 | Date the GHOS was established (commonly 2009) | **Flagged** — not stated on any bis.org page read in this pass; earliest GHOS release located dated 12 Sep 2010 | bis.org pages, read 27 Dec 2026 |
| 39 | Four standing groups: RVG, SCG, PSG, BCG; no named accounting, audit or legal experts groups on the governance page | **Verified** | governance page; Charter §9 |
| 40 | Work programme is two-year, endorsed by GHOS, 2025/26 themes: Basel III implementation; risk assessment; digitalisation; liquidity | **Verified** | bis.org/committees/bcbs/work-programme |
| 41 | "Implementation of the final Basel III standards is now completed in 47% of the member jurisdictions" | **Verified as the page's statement** — but **not reconciled**: this guide's count from the BIS workbook at 30 Nov 2026 is 10 of 27 (37%), or 9 of 27 (33%) if "not applicable" is not counted as complete | rcap page, "September 2026" summary; basel-iii-adoptionstatus.xlsx |
| 42 | Per-standard adoption: credit risk 85%, operational risk 85%, output floor ~85% of applicable, CVA ~70%, market risk >40% | **Verified and reproduced** from the workbook: 23/27, 23/27, 19/22, 19/27, 11/26 | rcap page; workbook period 30 Nov 2026 |
| 43 | Cryptoassets: 2 of 22 applicable jurisdictions with a final rule in force; 9 "not started" | **Verified** by this guide's count | workbook period 30 Nov 2026 |
| 44 | United States: credit risk, operational risk, market risk, CVA "adoption in progress — draft regulation published"; output floor "not applicable"; crypto "adoption not started" | **Verified** (status column) | workbook period 30 Nov 2026 |
| 45 | Singapore: MAS Notice 637 issued under Banking Act 1970 ss 10(2), 10A(1), 10B(1), 65(2); notice dated 20 Sep 2023 effective 1 Jul 2024; amendments 2024/2025/2026; PPD 08/2023 dated 8 Jun 2023 | **Verified** | mas.gov.sg/regulation/notices/notice-637, read 27 Dec 2026 |
| 46 | BIS workbook records Singapore's output-floor rule implemented 1 Jul 2024, communicated 8 Jun 2023 — matching the MAS circular date | **Verified** | workbook period 30 Nov 2026 |
| 47 | "The BCBS is a member of the Financial Stability Board"; the FSB is a BIS-hosted association with separate legal identity | **Verified** (quoted) | Charter §16; bis.org/about/organisation/overview |
| 48 | FSB created in 2009 | **Flagged** — not verified at bis.org or fsb.org in this pass | — |
| 49 | IMF is a BCBS observer; World Bank is not an observer but sits in the Basel Consultative Group | **Verified** | governance page tables |
| 50 | IOSCO: joint work on the 1996 market-risk package; July 2005 trading-book consensus document | **Verified** (quoted) | history page |
| 51 | A formal BCBS–FATF or BCBS–IAIS relationship | **Flagged** — neither appears on the observer list; the Committee has an AML/CFT publication topic (20 items) and an AML/CFT newsletter dated 19 Oct 2026; no formal relationship verified | governance page; publications page |
| 52 | CET1 at 14%, up over 40% since 2011 (68 banks); debt-to-capital 30x → 17x (51 banks); HQLA over 20% | **Verified** (quoted, with the speech's sample footnotes) | Thedéen, 30 Sep 2026 |
| 53 | "Basel IV" is not a BCBS title; the Chair lists "Basel 3.1 and Basel 3.5 ... to Basel IV" as domestic labels | **Verified** (quoted) | Thedéen, 30 Sep 2026 |
| 54 | The 2017 finalisation was "a compromise nobody defended" | **Flagged** — assertion from the critical literature; the Committee's own Chair defends the package in 2025–26 speeches | Thedéen 30 Sep 2026; GHOS 7 Dec 2017 |
| 55 | Regulatory capture of the Committee | **Flagged** — not evidenced in this pass; the membership rule and consultation procedure are documented, the capture claim is not | Charter §4, §17 |
| 56 | "The Committee publishes no minutes of its meetings" | **Flagged** — no minutes were located on the pages read; absence of evidence, not evidence of absence | bis.org, read 27 Dec 2026 |
| 57 | 220+ supervisors from 90+ jurisdictions at the 23rd ICBS; ICBS biennial since 1979 | **Verified** (quoted) | media release 25 Apr 2024 |

---

## 17. What Could Not Be Verified, Glossary, Cross-References, The Close

### 17.1 What could not be verified

Ten honest gaps. Each is stated with what was attempted.

1. **The GHOS's establishment date and founding document.** Attempted: the Charter (describes the GHOS, does not date it), the governance page, the BIS organisation overview, the GHOS page path (`bis.org/committees/bcbs/ghos`, `bis.org/bcbs/ghos.htm`, `bis.org/about/bisih/topics/bcbs/ghos.htm` — all returned 404), and the GHOS media-release archive (earliest located: 12 September 2010). Consequence: §4.2 states the GHOS's role and membership and flags the commonly cited 2009 date as unverified.
2. **The Herstatt closure date and mechanism.** Attempted: the history page (names the failure, gives no date and no mechanism); searches of bis.org via an external index timed out. Consequence: §2.2 flags both and relies on neither.
3. **The date of the renaming from "Committee on Banking Regulations and Supervisory Practices" to "Committee on Banking Supervision".** Attempted: the history page (uses "initially named"), the 1988 Accord (new name on the cover), the Concordat pages. Consequence: §2.4 states an interval, not a date.
4. **A launch announcement for the consolidated Basel Framework.** Attempted: the framework page (gives the dating convention), the timeline, and a press-release search. Consequence: §5.4 infers 15 December 2019 from the effective dates carried by pre-existing chapters and says so.
5. **Reconciliation of the "47%" completion figure with the workbook.** Attempted: the workbook's jurisdictions and statuses at 30 November 2026 (10 of 27, 37%, or 9 of 27, 33%), and the page's per-standard percentages (which reproduce exactly). The difference must lie in the definition of "completed", which the page does not state. Consequence: §12.2 prints both numbers.
6. **Secretaries General before Neil Esho.** Attempted: the author pages for Esho and Gully, the governance page (which lists past chairs but no past Secretaries General), the Charter §11.2. Consequence: no predecessor is named anywhere in this guide.
7. **Named expert sub-groups (accounting, audit, risk management, legal, cross-border resolution).** Attempted: the governance page, which names four standing groups and refers to "a set of working groups with expertise in specific areas" without listing them; the Charter §9 (defines groups, working groups, virtual networks, task forces). Consequence: §4.5 names only the four groups and flags the rest.
8. **A 2026/27 work programme.** The page read on 27 December 2026 displays the 2025/26 programme; whether a successor exists was not checked. Consequence: §13.4 quotes the 2025/26 text and dates it.
9. **The grades in Singapore's earlier RCAP reports** (March 2013 risk-based capital; December 2016 LCR; March 2020 NSFR and large exposures). Attempted: the rcap page's Singapore table (dates and links retrieved). The reports themselves were not opened, so §15.4 quotes dates and the forward schedule, not grades.
10. **The Committee's deliberations.** No minutes of Committee meetings, and no record of individual members' positions, were located on the pages read. Consequence: §11.3 states the consensus rule and describes the consequence (dissent is invisible) without asserting that a particular member dissented on a particular text.

A further limitation of method should be stated: **the BIS adoption-status workbook is a live file**. The figures in §12 are a snapshot read on 27 December 2026 for the reporting period 30 November 2026, and a reader who downloads it later will get different numbers. The counts in §12.2 are this guide's own arithmetic on that file, not BIS-published statistics, and the script logic was: 27 jurisdictions present, statuses counted per standard, "final rule in force (published and implemented by banks)" as the test, "not applicable" excluded from the applicable denominator.

### 17.2 Glossary

- **Basel Framework** — the consolidated set of the Committee's 14 standards, chapter-coded (SCO, CAP, RBC, CRE, MAR, OPE, LEV, LCR, NSF, LEX, MGN, SRP, DIS, BCP), with versioned chapters and an "effective as of" date per chapter.
- **BCBS** — Basel Committee on Banking Supervision; 45 members from 28 jurisdictions; a BIS-hosted committee with no separate legal identity.
- **BCG (Basel Consultative Group)** — the Committee's outreach group, chaired jointly; its membership extends well beyond the 28.
- **Publication hierarchy** — the Committee's own ladder: standards ("full implementation ... is expected"), guidelines ("members are encouraged to adopt"), sound practices ("encouraged to compare").
- **Chapter code** — the three-letter prefix of a Basel Framework chapter (e.g. SCO60 = cryptoasset exposures, CRE20 = standardised approach: individual exposures).
- **Consensus** — the Committee's decision rule (Charter §8.4): no votes, no recorded dissent.
- **Consultative document** — a proposal published for comment; normally 90 days, 45 for technical amendments; compulsory for standards.
- **Core Principles for effective banking supervision** — the Committee's standard for supervisors; 29 principles since 25 April 2024; assessed by the IMF and World Bank through the FSAP.
- **DAR (Detailed Assessment Report)** — the IMF/World Bank FSAP report on a country's compliance with the Core Principles, with a grade per principle; BCP99 is the Committee's template.
- **Effective as of** — the date by which BCBS members have agreed to implement a chapter; not the date it binds any bank in any jurisdiction.
- **FSAP (Financial Sector Assessment Program)** — the IMF/World Bank programme that uses the Core Principles as its benchmark.
- **GHOS** — Group of Governors and Heads of Supervision (also written Group of Central Bank Governors and Heads of Supervision); the Committee's oversight body; approves the Charter, gives general direction, appoints the Chair; chaired by Tiff Macklem (2026).
- **ICBS (International Conference of Banking Supervisors)** — biennial since 1979; endorsed the 2024 Core Principles with supervisors from more than 90 jurisdictions.
- **Jurisdictional assessment (RCAP)** — a peer review of one member's regulations against the Basel Framework, graded and published.
- **PSG (Policy and Standards Group)** — the standing group that maintains the RCAP methodology and leads standard development.
- **RCAP** — Regulatory Consistency Assessment Programme, established 2012; two parts: timeliness (dashboard, self-reporting) and consistency (jurisdictional peer reviews plus thematic assessments of regulatory outcomes).
- **RCAP grades** — compliant / largely compliant / partially non-compliant / non-compliant (the third renamed in 2025 from "materially non-compliant").
- **ROSC (Report on Observance of Standards and Codes)** — the summarised FSAP module; where a full DAR is not published it is a mandatory attachment and the grades column is removed.
- **Secretary General** — head of the Secretariat, selected by the Chair on a panel's recommendation, typically three-year term; Ben Gully from 14 August 2026.
- **Super-equivalence** — a stricter national rule; under RCAP it cannot offset a deviation elsewhere ("must not be used ... to offset the impact of deviations").
- **Thematic assessment** — an RCAP strand examining regulatory outcomes across jurisdictions on an as-needed basis (e.g. RWA variability).
- **Work programme** — two-year statement of priorities, endorsed by the GHOS; 2025/26 themes: Basel III implementation; risk assessment; digitalisation; liquidity.

### 17.3 Cross-References in This Series

- **[Basel Regulatory Capital Guide](basel_regulatory_capital_guide.md)** — the rules this guide deliberately does not teach: §1 the Basel history table, §2 instruments (CET1/AT1/Tier 2), §3 minimums and buffers, §4 RWA (credit SA/IRB, FRTB, operational-risk SMA), §5 leverage ratio, §6 the 2017 finalisation and the 72.5% output floor, §7 national implementation (EU, UK, US, Singapore), §9 the Cymbal capital calculation.
- **[Risk Data Aggregation Guide](risk_data_aggregation_guide.md)** — BCBS 239 itself: its 14 principles in the official single-sequence numbering, the 2013 publication, the implementation record. This guide cites BCBS 239 only as an institutional fact (a Guideline with a bite).
- **[Regulatory Reporting Chain Guide](regulatory_reporting_chain_guide.md)** — the twelve links from source record to submitted return, and what BCBS 239 does to them.
- **[Operational Resilience Framework Guide](operational_resilience_framework_guide.md)** — the resilience side of Core Principle 25 and the Committee's operational-resilience work.
- **[MAS Regulations & Guidelines Guide](mas_regulations_guidelines_guide.md)** — how a national supervisor turns a BCBS standard into a notice; the framework in which MAS Notice 637 sits.
- **[Treasury & ALM Guide](treasury_alm_guide.md)** — the LCR and NSFR that the 2008 liquidity principles underpin and the 2026 consultation revisits.
- **[Financial Risk & Compliance Systems Guide](financial_risk_compliance_systems_guide.md)** — the systems that compute the ratios the Committee's standards define.
- **[GRC in Banking Guide](grc_in_banking_guide.md)** — the control framework that turns a national notice into a bank's obligations.
- **[Banks in Singapore Guide](banks_in_singapore_guide.md)** — the institutional setting of the worked example's jurisdiction.

### 17.4 The Close

The Committee has no treaty, no court and no sanction. It has a room, a rule that decisions are taken by consensus, a consultation that must run ninety days, a standard for supervisors that an IMF team grades country by country, and a scorecard that publishes a letter per jurisdiction. That is the whole apparatus. It has been enough to put a 14% CET1 ratio, a 3% leverage backstop, a 72.5% output floor and a 100% liquidity ratio into the statute book of jurisdictions that never signed anything (the calibrations are the sibling [capital guide](basel_regulatory_capital_guide.md)'s subject), and it is enough that the largest member's delay is recorded on the Committee's own website as a status rather than a breach.

The corollary is the thing to keep: **the Committee's most important output is not a rule but a scorecard, and its most contested question is not a ratio but who is in the room.** A reader who wants to know what Basel will do next should read the consultation clock, the work programme and the membership list before reading the ratio. And a reader who wants to know whether the thesis is right should read §14 again, because the case against it is strong, the evidence does not settle it, and the Committee publishes the data on which it will be settled — which is the one authority it unambiguously has.

*End of guide. The institution in one line: no treaty, no court, no sanction — a room, a consultation, a standard for the supervisors, and a published grade; and the grade, not the ratio, is what moved the capital.*

*Signed off — Jack Liu Shurui, Solution Architect, 27 December 2026.*
