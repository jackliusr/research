# Alternative Data in Credit Scoring: A Guide for Banks

*The modelling is the easy part — the hard part is lawful basis, proxy risk, and a reason a declined customer can read.*

**Series:** Banking & Financial Technology Guides — this is the credit-scoring companion to the risk-model canon in `risk_management_models_guide.md`. Where that guide teaches the model families (PD, LGD, EAD, scorecards, the expected-loss identity, the lifecycle at a Singapore bank), this guide takes one frontier — non-traditional data used to score credit — and works through the data rights, the fairness exposure, the evidence, the vendor contract, and the arithmetic of whether a pilot should ever go live. Byline: **Jack Liu Shurui, Solution Architect**.

**Audience:** Solution architects, credit-risk and decisioning engineers, model validators, product owners and compliance officers in a bank (the worked example uses a Singapore-incorporated bank, Cymbal Bank) who are asked to "use alternative data to approve more thin-file customers" and need to know what that request actually commits them to.

**How this guide is organised:** what counts as alternative data and which sense of the phrase this guide means (§2); the gap it claims to fill (§3); the strength of the published evidence (§4); source-by-source deep dives on cash-flow (§5), psychometrics (§6), telco/utility/rent reporting (§7), digital footprint and device data (§8), and SME/agricultural/trade data (§9); the modelling craft (§10); the fairness and legal frame (§11); data rights and the vendor contract (§12); the vendor landscape (§13); model risk management (§14); the case against and the case for, both at full strength (§15); a worked pilot at Cymbal Bank with the arithmetic shown (§16); and a claims audit, a "what could not be verified" list, a glossary and the close (§17). Every section ends with a source table.

**Scope note on verification:** every date, statistic, study and legal reference below was checked against a primary source during a research pass on **31 December 2026**; the page read is cited. Vendor material is labelled **vendor claim** and is never used as evidence of lift. Arithmetic that is the guide's own — chiefly §16 — is labelled and shown. Where a fact could not be verified at source it is flagged in the text and listed in §17 under "What Could Not Be Verified". A small number of source sites (Singapore PDPC/Statutes Online, Upstart, FICO, TransUnion, some government press-release URLs) were unreachable or 404 from this environment; those failures are recorded in §17 rather than papered over.

**One date correction worth stating up front:** the US interagency statement on alternative data was issued on **3 December 2019**, not 12 December 2019. The primary source is the statement page dated December 3, 2019 (`fdic.gov/news/speeches/2019/spdec0319.html`) and the joint press release `fdic.gov/news/press-releases/2019/pr19117.html`. The "12 December" date appears to come from the Federal Reserve's Regulation I press release of that date (`bcreg20191212a.htm`) — an unrelated rule about member-bank dividend thresholds. The guide uses the verified 3 December date and records the bad guess in §17.

**Cross-references:** `risk_management_models_guide.md` (owns the risk-model canon — §3 for PD/LGD/EAD and the model families, §11 for the PD model lifecycle at a Singapore bank; do not re-teach the model families here), `model_risk_management_guide.md` (owns validation discipline), `ai_risk_governance_control_functions_guide.md` and `../technology/ai_llm/ai_governance_framework_guide.md` (own AI governance), `ai_genai_banking_compliance_guide.md` (owns the genAI compliance map), `../technology/ai_llm/llm_agents_quantitative_finance_guide.md` (owns the trading/quant sense of alternative data — not this sense), `customer_behaviour_modeling_guide.md` (behavioural customer analytics), `cecl_guide.md` (provisioning), `penny_test_guide.md` (account verification via micro-deposits, not credit scoring), `supply_chain_finance_technologies_guide.md` (trade-finance data sources), `financial_risk_compliance_systems_guide.md` (systems and vendor landscape around risk), `../technology/adversarial_ml_attacks_guide.md` (adversarial attack surface), `../technology/quantitative_developer_skillset_guide.md` (engineering skills).

### Reading paths

- **Solution architects and decisioning engineers** — §1, §2, §10, §12, §13, §14 and the worked example in §16; then `risk_management_models_guide.md` §11 for the model lifecycle you are plugging into.
- **Risk and compliance** — §3, §4, §11, §12, §14, §15; `model_risk_management_guide.md` for validation and `ai_risk_governance_control_functions_guide.md` for AI governance.
- **Product and business** — §4 (evidence), §13 (vendors), §15 (case against/for), §16 (the arithmetic and the go/no-go rule).
- **Model validators** — §10, §14 and §17; the validation question list in §14 is written to be lifted into a terms of reference.

---

## Table of Contents

1. Overview: The Gap, the Boundary, the Thesis
2. What Counts as Alternative Data
3. The Problem It Claims to Solve: Thin-File and No-File Borrowers
4. The Evidence Base, and How Strong It Is
5. Cash-Flow and Transaction Data
6. Psychometric and Questionnaire Scores
7. Telco, Utility and Rent Reporting
8. Digital Footprint, Device and Behavioural Data
9. SME, Agriculture and Trade Data
10. Building the Model
11. Fairness and the Law
12. Data Rights, Consent and the Vendor Contract
13. The Vendor Landscape
14. Model Risk Management for an Alternative-Data Model
15. The Case Against, and the Case For
16. A Cymbal Bank Worked Example
17. The Claims Audit, What Could Not Be Verified, Glossary and Close

---

## 1. Overview: The Gap, the Boundary, the Thesis

There is no dedicated credit-scoring guide in this library. A measured search of the repository on 31 December 2026 found the literal phrase "alternative data" in **15 Markdown files**, **30 occurrences**, the largest single count being **5** in `ai_genai_banking_compliance_guide.md` (counting the hyphenated `alternative-data` as well gives **16 files / 40 occurrences**, largest **13** in `llm_agents_quantitative_finance_guide.md`); `risk_management_models_guide.md` mentions it 3 times; and `llm_agents_quantitative_finance_guide.md` carries 4 mentions of which the substance is the **investment/hedge-fund sense** of the phrase (satellite imagery, app download panels, web scraping for alpha). No file owns the credit-file sense of alternative data as a subject, and no file owns the modelling, evidence and data-rights argument that goes with it. This guide fills that gap. (Counts were taken with `grep -ril 'alternative data' --include='*.md' .` and `grep -roi 'alternative data' --include='*.md' . | wc -l` before this file was added.)

**What this guide owns, and what it does not.** This guide owns **alternative-data scoring models for credit** — the choice of non-traditional data, the lawful basis for using it, the construction and validation of a score that consumes it, and the decision to put that score in front of a customer. It does **not** own the risk-model canon: `risk_management_models_guide.md` owns the four model families, the expected-loss identity `EL = PD × LGD × EAD`, and the PD model lifecycle (its §3 and §11); do not re-teach those here. It does not own validation discipline — `model_risk_management_guide.md` does. It does not own AI governance (`ai_risk_governance_control_functions_guide.md` and `../technology/ai_llm/ai_governance_framework_guide.md`), the genAI compliance map (`ai_genai_banking_compliance_guide.md`), behavioural customer analytics (`customer_behaviour_modeling_guide.md`), provisioning (`cecl_guide.md`), account verification (`penny_test_guide.md` — micro-deposit verification is not credit scoring), trade-finance data (`supply_chain_finance_technologies_guide.md`), the systems landscape (`financial_risk_compliance_systems_guide.md`), the adversarial attack surface (`../technology/adversarial_ml_attacks_guide.md`), or the quant/trading use of alternative data (`../technology/ai_llm/llm_agents_quantitative_finance_guide.md`). Where those subjects touch this one, the text points rather than repeats.

**What is an alternative-data scoring model?** A credit scorecard or probability-of-default model whose inputs include information that is **not** in a consumer's credit-bureau file and not customarily given on an application. The US interagency statement defines alternative data as "information not typically found in the consumer's credit files of the nationwide consumer reporting agencies or customarily provided by consumers as part of applications for credit" (FDIC et al., 3 December 2019, footnote 1, quoting the CFPB's 2017 Request for Information). In practice the model ingests bank-account transactions, utility or telecom payment records, rental payment histories, psychometric questionnaire responses, device metadata or platform data, derives features (income regularity, residual balance, volatility, bill-payment consistency, a psychometric score), and blends them with, or substitutes them for, a bureau score. It is a scoring model because it outputs a rank or probability used to approve, decline, price or limit credit; it is alternative-data because of the input layer. Everything difficult about it lives in that input layer and in the sentence the bank must eventually send to a declined applicant.

**The thesis.** *Alternative-data scoring is a data-rights and fairness problem wearing the costume of a modelling problem.* The modelling is easy: a gradient-boosted model on transaction or telco features will separate risk; published studies find cash-flow-only AUCs in the 0.59–0.73 range on the samples tested (§4), and any competent data-science team can reproduce that shape. The hard part is that **every good alternative feature is a proxy for something the law (or the customer) would not let you use directly** — device model for income, geography for ethnicity, payment timing for household structure, social graph for class; that **the evidence for lift is mostly vendor-supplied and rarely out of sample**; and that **the bank has to explain the decision to a declined customer whose reasons must be understandable**. The projects that work begin with "which data do we have a lawful basis to use, and can we explain the reason?" and then model; the ones that fail begin with a demo. And the second half, which marketing never states: the marginal borrower you can now approve at a defensible default rate is one the bureau said no to for a reason, so the value must be measured **net of the selection** — the honest measurement is a **holdout**, not a lift report (§15, §16).

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| Repository search (`grep`) | 31 Dec 2026 | literal "alternative data": 15 files, 30 occurrences, largest 5; with `alternative-data` included: 16 files, 40 occurrences, largest 13 (`llm_agents_quantitative_finance_guide.md`); no dedicated scoring guide |
| [Interagency Statement on the Use of Alternative Data in Credit Underwriting](https://www.fdic.gov/news/speeches/2019/spdec0319.html) | 31 Dec 2026 | Definition of alternative data (fn. 1); date 3 Dec 2019 |
| [FDIC joint press release pr19117](https://www.fdic.gov/news/press-releases/2019/pr19117.html) | 31 Dec 2026 | Five agencies; 3 Dec 2019 |
| `risk_management_models_guide.md` | 31 Dec 2026 | Boundary: §3 PD/LGD/EAD, §11 lifecycle |

---

## 2. What Counts as Alternative Data

### 2.1 The two senses of the phrase

The phrase carries two unrelated meanings, and a guide that blurs them becomes useless.

- **Credit-file sense (this guide).** Non-financial payment reporting and other non-traditional data used to estimate a consumer's or small business's credit risk: utility, telecom and rent payments, bank transactions, psychometrics, device and platform signals. Wikipedia's article "Alternative data" is about this sense ("the inclusion of non-financial payment reporting data in credit files, such as telecom and energy utility payments") and points readers to a separate article for the other sense (read 31 Dec 2026).
- **Investment sense (not this guide).** Datasets bought by hedge funds and asset managers for alpha — satellite imagery of retail car parks, credit-card transaction panels, app downloads, shipping manifests. That sense is owned in this library by `../technology/ai_llm/llm_agents_quantitative_finance_guide.md`; do not import its arguments about alpha decay and unique-data pricing into a credit-scoring decision.

### 2.2 Taxonomy

| Data family | Examples | What it proxies for | Usual route in | Main hazard |
|---|---|---|---|---|
| Utility payment reporting | Electricity, gas, water, heating bills | Payment reliability, residential stability | Bureau tradeline (furnisher) or vendor score | Only positive data commonly reported; thin coverage; disputes |
| Telecom payment reporting | Mobile and landline bills | Payment reliability, tenure, address stability | Bureau tradeline or vendor score | Identity/account-matching errors; prepaid excluded |
| Rent reporting | Monthly rent paid to landlord or platform | Payment reliability, housing stability | Bureau tradeline (e.g. rental bureaux) or verification vendor | Only online/platform rent; cash rent invisible |
| Bank transaction / cash-flow | Deposits, balances, debits, residual income, volatility | Income regularity and capacity to pay | Customer-permissioned account access; aggregator API | Consent quality; categorisation error; explainability of derived features |
| Open-banking data | Regulated API access to accounts held elsewhere | Same as cash-flow, broader coverage | Open-banking framework or commercial aggregator | Legal basis and portability rules vary; US rule in flux (§12) |
| Payroll / employment verification | Payroll platform feeds, employer databases | Income level and stability | Vendor API | Coverage skews to formally employed |
| Psychometric questionnaires | Structured questions on attitudes, planning, personality | Willingness to repay, financial conscientiousness | In-application questionnaire | Gaming; cultural/language dependence; time cost; self-report bias |
| Device and digital footprint | Handset model, OS, app inventory, SMS metadata, battery/usage | Income, education, fraud, "digital sophistication" | App SDK or vendor | Proxy discrimination; consent quality; surveillance optics |
| Social graph | Contacts, call patterns, peer networks | Social capital, peer quality | Telco or platform vendor | Third-party data; consent; reputational and legal exposure |
| Geolocation | Location history, home/work detection | Stability, employment, fraud | App permissions or vendor | Sensitive inference; surveillance; proportionality |
| Satellite / imagery | Field boundaries, crop health, roof/building detection | Agricultural yield; SME asset base | Vendor analytics | Model error; interpretation; cost per decision |
| E-commerce / platform | Marketplace sales, ratings, order flow | SME revenue and demand | Platform data-sharing or vendor | Platform dependence; consent; accounting mismatch |
| Invoice / GST data | E-invoices, tax authority reporting, receivables | SME turnover and trading partner quality | Tax/regulatory data-sharing, accounting software | Jurisdiction-specific; data quality; permission |
| Accounting-platform data | Ledger feeds from accounting software | SME cash flow and profitability | Consent-based API | Coverage of formal SMEs only |

Two practical points follow. First, the **route in** matters more than the data family: the same utility payment can arrive as a bureau tradeline (FCRA/Regulation V furnishing duties attach) or as a vendor score (contractual duties attach instead), and the legal analysis is different. Second, the table is ordered roughly from **most explainable and financially proximate** (cash-flow, payment records) to **least explainable and most proxy-laden** (device, social graph, geolocation). The US agencies made the same ordering point in 2019: data "directly related to consumers' finances and how consumers manage their financial commitments may present lower risks than other data" (interagency statement, 3 Dec 2019).

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [Wikipedia, "Alternative data"](https://en.wikipedia.org/wiki/Alternative_data) | 31 Dec 2026 | Credit-file sense; list of data types |
| [Interagency Statement](https://www.fdic.gov/news/speeches/2019/spdec0319.html) | 31 Dec 2026 | Definition; relative-risk ordering of data types |
| `../technology/ai_llm/llm_agents_quantitative_finance_guide.md` | 31 Dec 2026 | Boundary: investment sense is owned elsewhere |

---

## 3. The Problem It Claims to Solve: Thin-File and No-File Borrowers

### 3.1 The global headline

The World Bank's Global Findex is the standard demand-side measure. **Global Findex 2021** (published June 2022, surveys of about 128,000 adults in more than 120 economies) reported that **76 percent of adults worldwide had an account** in 2021, up from 51 percent in 2011. The World Bank's own summary of the 2021 edition states the remaining gap as "**the 1.4 billion unbanked adults**" (World Bank blog, 29 June 2022). The **Global Findex 2025** (surveys of about 145,000 adults in 141 economies, collected in 2024) puts account ownership at **79 percent** and the number without an account at about **1.3 billion** (executive summary). The trend is real and slow; the "1.4 billion" is a 2021 figure, not a current one, and any deck that uses it in 2027 should date it.

An account is not a credit file, and the two gaps are not the same size. In the US, the CFPB's **Data Point: Credit Invisibles** (May 2015; first published 5 May 2015) is the canonical credit-file measure: using December 2010 data from a 1-in-48 sample of about 5 million de-identified credit records, it estimated **26 million consumers (11 percent of adults) were credit invisible** — no credit record at any of the three nationwide agencies — and a further **19 million (8.3 percent) had records treated as unscorable** (9.9 million with insufficient history, 9.6 million stale). The report also found almost 30 percent of consumers in low-income neighbourhoods were credit invisible.

### 3.2 The measurement is not settled, and the 2015 numbers were corrected

On **23 June 2025** the CFPB published a technical correction and update (`Technical correction and update to the CFPB's credit invisibles estimate`, June 2025). It reports that the 2015 estimate had omitted records containing only deferred student loans, collections or closed accounts (because of the panel it used), and had not filtered inquiry-only records. After correction:

- **2010 credit invisible:** revised down from **25.9 million (11.0%)** to **13.5 million (5.8%)**;
- **2010 unscorable (stale + insufficient):** revised up from **17.2 million (7.4%)** to **29.7 million (12.7%)**;
- **2020 credit invisible:** **7.0 million (2.7%)**;
- **share of adults with a scored record:** **81.6 percent in 2010 → 87.5 percent in 2020** (191.3m → 225.3m consumers).

So the honest statement is: **"26 million invisible and 19 million unscorable" was the 2015 estimate and has been superseded; the corrected 2010 figure is 13.5 million invisible and 29.7 million unscorable, and by 2020 the invisible group was 7 million.** The total "could not be scored" has still fallen by roughly a third over the decade (FinRegLab's 2025 paper puts the comparable figure at about 45 million in 2010 falling to about 32 million in 2020, and cites an Equifax 2022 estimate of 62 million thin-file consumers, implying about 69 million — 26.6% — thin or no file). This matters for the business case: **"no record" is shrinking and "thin record" is the bigger pool**, and they need different treatments. A thin-file applicant has a file with some history that is too short, stale or narrow to score; a no-file applicant has nothing to buy from a bureau. Cash-flow data can help both, but the no-file group is where a bureau score is unavailable rather than merely weak, and it is also where the alternative-data vendors' own reference class is smallest.

### 3.3 Why the bureau is silent, and the difference between "no record" and "thin record"

Bureaus hold records because lenders furnish them. A borrower who has never held a mainstream credit product has nothing to furnish; a borrower with utility or rent payments has payment behaviour but no credit tradeline to report it against; a borrower with a very new card has a file too short to score. Thus:

- **No record** — invisible to the bureau; no score exists at any price. The only way to score is an alternative input, and the population is by construction one the incumbent scoring systems have never seen. Selection and validation are hardest here.
- **Thin record** — a score may exist but is weak or based on few observations; the candidate use is an overlay or "second look" that adds alternative features to an existing score, not a replacement.

The interagency statement explicitly recognises the "Second Look" pattern — using alternative data "only for those applicants who would otherwise be denied credit" — as a way to improve credit opportunities while requiring compliance with consumer-protection law. "Second look" is a design choice with a legal consequence: it confines the alternative-data decision to a population that is, by definition, selected on bureau outcomes (§10.3, §15).

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [World Bank blog, "Unveiling the Global Findex database 2021 in five charts"](https://blogs.worldbank.org/en/developmenttalk/unveiling-global-findex-database-2021-five-charts) | 31 Dec 2026 | "1.4 billion unbanked"; 76% account ownership, 2021 |
| [Global Findex 2025 executive summary](https://openknowledge.worldbank.org/server/api/core/bitstreams/042c3272-9a73-43f3-b117-985482acd7f8/content) | 31 Dec 2026 | 79% account ownership; 1.3 billion without accounts (2024 data) |
| [CFPB, Data Point: Credit Invisibles (May 2015)](https://www.consumerfinance.gov/data-research/research-reports/data-point-credit-invisibles/) and [PDF](https://files.consumerfinance.gov/f/201505_cfpb_data-point-credit-invisibles.pdf) | 31 Dec 2026 | 26m / 19m figures; 1-in-48 panel; Dec 2010 data |
| [CFPB, Technical correction and update (23 Jun 2025)](https://www.consumerfinance.gov/data-research/research-reports/technical-correction-and-update-to-the-cfpbs-credit-invisibles-estimate/) and [PDF](https://files.consumerfinance.gov/f/documents/cfpb_update-credit-invisibles-estimate_2025-06.pdf) | 31 Dec 2026 | 13.5m / 29.7m corrected 2010; 7.0m 2020; scored share 87.5% |
| [FinRegLab 2025, Advancing the Credit Ecosystem](https://finreglab.org/wp-content/uploads/2025/06/FinRegLab_07-01-2025_Advancing-the-Credit-Ecosystem-Main.pdf) | 31 Dec 2026 | 45m → 32m unscored; 69m thin-or-no-file estimate |

---

## 4. The Evidence Base, and How Strong It Is

### 4.1 What is actually published

The strongest independent empirical work is FinRegLab's, a US non-profit innovation centre. It has two relevant studies, and they are different in design.

**FinRegLab 2019 — *The Use of Cash-Flow Data in Underwriting Credit: Empirical Research Findings* (July 2019).** FinRegLab retained Charles River Associates to analyse loan-level performance data from six non-bank providers that were using cash-flow variables and scores: **Accion, Brigit, Kabbage, LendUp, Oportun and Petal**. Five of the six provided loan-level data, covering **more than 90,000 originated loans overall**. Findings as printed: for four of the five participants whose loan-level data was analysed, cash-flow variables and/or scores were correlated with default, with **cash-flow-only model AUCs ranging from 0.592 to 0.725**; the fifth participant's AUC was 0.572, which the report attributes to a small number of delinquent loans in the period. For four participants, traditional-score AUCs were also computed; for three, cash-flow-only AUC was **at least as high as** traditional-only. The report is candid that "some of the sample sizes were relatively modest" and that results are for the participants' own populations and products. It also ran fair-lending analysis on the samples where data permitted, finding no apparent increased fair-lending risk in those samples (a result limited by race/ethnicity being proxied from name and census geography).

**FinRegLab 2025 — *Advancing the Credit Ecosystem: Machine Learning & Cash Flow Data in Consumer Underwriting* (1 July 2025).** This is a cleaner, larger, out-of-time design. FinRegLab built a series of models on an anonymised dataset combining one of the three nationwide credit bureaus with bank-account data compiled by a data aggregator, then compared predictions with actual performance on **new accounts opened in 2018–2019**. Sample construction, as printed in Table 3.1: **750,266** matched loan originations, reduced to **424,546** model observations after excluding records with no credit score (2,588), low-quality bank data (90,342) and insufficient primary checking-account history (232,790). Partitions: development 211,237 (2.23% default), validation 105,520 (2.27%), **out-of-time 107,789 (2.29%)**, where the out-of-time sample was originations in July 2018, November 2018 and March 2019 and was **not used in development or validation**. Models: logistic regression and XGBoost, on cash-flow only, bureau/score only, and hybrid. Headline results: baseline ROC-AUC 0.8653 (bureau LR) and 0.8662 (credit-score LR); machine learning added **+0.0178** AUC over the bureau LR baseline; adding cash-flow to bureau data added **+0.0029**; the combined ML+hybrid model added **+0.0201**. In simulations, ML models built on bureau data (alone or hybrid) raised approvals by **nearly 4 percent** and reduced approvals of consumers who went on to default by **at least 9 percent** relative to logistic-regression analogues at conservative thresholds; hybrid models raised approvals by **0.6 to 1.6 percent** with ROC-AUC **0.3 to 0.7 percent** higher than credit-only baselines. The paper's own limitation is important: the sample is skewed toward consumers with prime credit scores and larger incomes, which "prevents precise estimates of the impacts on consumers who are likely to see the largest gains" — consumers with little or no credit history.

### 4.2 Who paid, and what that does to the evidence

- The 2019 study was funded by **Flourish** (a venture of the Omidyar Group that had invested in alternative-data businesses and provided operating support to FinRegLab since its inception) with additional support from the **Milken Institute**; legal assistance came from Paul Hastings.
- The 2025 study was supported by **JPMorgan Chase & Co. and Capital One**; the project advisory board included Fifth Third Bank, Equifax and a FinRegLab advisor, with an FDIC observer; named reviewers included people from Prism Data, **Upstart**, Nova Credit, **Zest AI**, SolasAI, TransUnion and the University of Chicago.
- The 2019 participants were themselves alternative-data lenders with a commercial interest in the answer.

None of this makes the research wrong; it does mean the published evidence is **not a disinterested sample**. The correct reading is: the direction (cash-flow features carry real signal) is credible and replicated across two designs; the magnitudes come from samples shaped by interested parties and by data-access limitations; and there is **no published, bank-held, out-of-sample study** of the kind a validator would demand (a holdout of the bank's own applicants, randomised at the decision point). That study cannot be bought from a vendor; it can only be run (§16).

### 4.3 What a vendor lift report is worth

A vendor lift report typically compares a vendor score's rank-ordering against a bureau score on a historical sample the vendor already holds, or reports "approval rate up, loss flat" in a retrospective simulation. Three defects recur: (i) the sample is the vendor's own book, which is selected on the vendor's own prior underwriting; (ii) the comparison is rank-based (Gini/KS/AUC) rather than a decision-level test at the bank's actual cut-off; (iii) the "lift" is computed on the population the vendor already approved, not on the bank's declines. A lift report is a marketing document with numbers; it is not validation evidence. Ask for the out-of-time AUC, the sample definition, the default definition, the coverage rate (what share of the bank's applicants get a score at all), and whether the score can be produced for declined applicants — and treat the absence of the last item as the finding.

### 4.4 The base-rate trap

Lift claims are usually quoted in relative terms ("Gini up 20%", "approvals up 5%") without the base rate. At a 5% default rate, an improvement in AUC from 0.86 to 0.87 moves the number of approved accounts by tenths of a percentage point, not by "20%". FinRegLab's 2025 result is a useful calibration: a 4% relative increase in approvals on 2023 volumes equates to "roughly two million additional credit card accounts and 152,000 additional mortgages" — large in aggregate, but per bank it is a small change in the approval rate at a fixed cut-off, and it was produced by **machine learning** as much as by the data. Any business case that multiplies a headline percentage by the whole book, without the base rate, is wrong by an order of magnitude. §16 does the arithmetic for a 20,000-application book.

### 4.5 Academic and development-finance studies

- **Psychometric scoring in Peru.** Bailey Klinger, Asim Khwaja and Joseph LaMonte, *Improving Credit Risk Analysis with Psychometrics in Peru* (Inter-American Development Bank, 2013; DOI 10.18235/0009139) assesses a psychometric tool developed by Entrepreneurial Finance Lab for MSMEs without formal credit histories. A World Bank note, *Psychometrics as a tool to improve access to credit* (Rodolfo Stucchi, Miriam Bruhn, Irani Arráiz, March 2016), summarises a Peru pilot and reports that psychometric scoring increased access for small enterprises without raising default. (A "Klinger/Brown/Shapiro" paper was searched for and not verified; the verified authors are Klinger, Khwaja and LaMonte, and Stucchi, Bruhn and Arráiz. See §17.)
- **Digital footprints in Kenya.** Rajkamal Iyer, Asim Ijaz Khwaja, Erzo F. P. Luttmer and Kelly Shue, *Screening Peers Softly: Inferring the Quality of Small Borrowers* (Management Science 62(6):1554–1577; published online 12 August 2015; DOI 10.1287/mnsc.2015.2181), uses data from an online lending platform's peer-screening and finds that non-traditional signals and peer screening carry information about borrower quality. It is academic, peer-reviewed and out of the credit-bureau frame; it is not a bank pilot and its setting (small borrowers, platform lending) does not transfer to a licensed bank without re-validation.
- **Digital footprint more broadly** — mobile-phone metadata and app data have been shown in academic work to predict repayment (e.g. Bjorkegren and Grissen's South African mobile-money work), but the peer-reviewed literature is small relative to the vendor literature, and most papers pre-date the current GDPR/AI Act frame.

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [FinRegLab, Empirical Research Findings (Jul 2019)](https://finreglab.org/research/the-use-of-cash-flow-data-in-underwriting-credit-empirical-research-findings/) and [PDF](https://finreglab.org/wp-content/uploads/2023/12/FinRegLab_2019-07-25_Research-Report_The-Use-of-Cash-Flow-Data-in-Underwriting-Credit_Empirical-Research-Findings.pdf) | 31 Dec 2026 | Six participants; >90,000 loans; AUC 0.592–0.725; funding |
| [FinRegLab, Advancing the Credit Ecosystem (1 Jul 2025)](https://finreglab.org/research/advancing-the-credit-ecosystem-machine-learning-cash-flow-data-in-consumer-underwriting/) and [PDF](https://finreglab.org/wp-content/uploads/2025/06/FinRegLab_07-01-2025_Advancing-the-Credit-Ecosystem-Main.pdf) | 31 Dec 2026 | 424,546 model sample; out-of-time 107,789; AUC and approval results; funders; limitation |
| OpenAlex record for Klinger, Khwaja, LaMonte (2013) | 31 Dec 2026 | IDB psychometrics Peru |
| OpenAlex record for Stucchi, Bruhn, Arráiz (2016) | 31 Dec 2026 | World Bank psychometrics note |
| OpenAlex record for Iyer et al. (2015), Management Science | 31 Dec 2026 | Screening Peers Softly; DOI and volume |

---

## 5. Cash-Flow and Transaction Data

### 5.1 Why it is the strongest case

Cash-flow data is the alternative-data family with the best legal footing and the best evidence. Three reasons:

1. **It is the borrower's own money, observed directly.** Deposits, balances and debits are a record of income and obligations, not a proxy for them. The US agencies singled it out: "some firms are automating the use of cash flow data to better evaluate borrowers' ability to repay loans", and such data "are specific to the borrower and generally derived from reliable sources, such as bank account records, which may help ensure the data's accuracy" (interagency statement, 3 December 2019).
2. **Consent is obtainable and specific.** The same statement notes that "consumers can expressly permission access to their cash flow data, which enhances transparency and consumers' control over the data", and that "creditors' use of cash flow data can generally be explained and disclosed to the borrower, as may be required under the Equal Credit Opportunity Act and the Fair Credit Reporting Act" (with footnote references to 15 U.S.C. § 1681m(a)–(b) and 12 C.F.R. § 1002.9).
3. **It answers the question a bureau score cannot for the thin-file.** A thin-file applicant may have no credit tradelines but a perfectly regular salary deposit, stable rent outflows and a positive residual balance. The bureau sees nothing; the account sees the repayment capacity.

### 5.2 Mechanics

The raw material is a transaction ledger: date, amount, direction, counterparty descriptor, balance. The modelling work is **feature engineering**, and it is where most of the risk of error sits.

- **Categorisation.** Transactions are assigned to categories (salary, benefits, rent, utilities, loan repayments, transfers, gambling, cash withdrawals). Merchant descriptors are noisy, and errors propagate into every downstream feature. FinRegLab's 2025 appendix describes both basic cash-flow features and "advanced feature engineering" before a final feature set was fixed; the 2019 study saw one participant supply **24 cash-flow metrics** for each of 10,957 originated loans.
- **Income detection.** Identify recurring inflows consistent with salary or recurring revenue, separate them from transfers between the applicant's own accounts, and estimate a sustainable monthly income. A single irregular large deposit is not income.
- **Volatility and buffer.** Monthly balance volatility, residual balance after committed outflows, number of days in overdraft/negative balance, returned payments, and the share of income consumed by rent and debt service. These are the features that make cash-flow data predictive of **capacity** as distinct from **willingness**.
- **Trend and tenure.** Six-plus months of history allows a trend; the FinRegLab 2025 study required at least six months of history on a primary checking account, which excluded 31 percent of the raw matched sample — a reminder that coverage is not free.

Feature provenance must be recorded per feature: source field, transformation, window, and the data-aggregator version. A validator will ask for this, and a declined-customer explanation depends on it (§10.7).

### 5.3 Open banking as the delivery channel

Cash-flow data reaches a bank in one of four ways: (i) the applicant's account is **at the bank itself** (the bank already holds the data — the cheapest, best-covered and least-discussed case; the interagency statement notes banks have direct access for existing customers); (ii) a **screen-scrape** aggregator using the customer's credentials (fragile and credential-sharing); (iii) a **commercial API aggregator** such as Plaid, which on its own homepage claims 12,000 financial institutions across 20 countries and "over one million daily connections" (vendor claim, read 31 Dec 2026); or (iv) a **regulated open-banking API**, where the legal right of access is set by statute or regulation. The direction of travel in most jurisdictions is (iv), but the US federal rule intended to deliver it — the CFPB's Personal Financial Data Rights rule under Dodd-Frank §1033 — is in reconsideration, not settled (§12.4). A bank that builds on a commercial aggregator today should assume a regulated API will arrive and design the data layer so the source can be swapped.

### 5.4 What the model adds over a bureau score

The published answer is: **a modest but real increment, and more of it for the thin-file than for the thick-file**. FinRegLab's 2025 out-of-time results put hybrid (credit + cash-flow) AUC at **0.3–0.7 percent higher** than credit-only baselines and approval rates **0.6–1.6 percent higher** at a conservative threshold; the bigger gains in that study came from machine learning, not from the data. FinRegLab's 2019 study found cash-flow-only AUC of 0.592–0.725 on populations where traditional scores were absent or unreliable, and for three of four participants cash-flow-only AUC was at least as high as traditional-only. Read together: cash-flow is a **substitute** where there is no bureau score, and a **small incremental overlay** where there is one. It is not a licence to re-price the whole book.

The design that follows is a **thin-file overlay**: use the existing bureau scorecard for everyone it can score; route declines (and near-cut-off approvals) to a second-stage cash-flow model; keep the overlay's decision boundary separately documented and monitored. That is the "Second Look" pattern the US agencies described, and it is also the pattern that makes the selection problem in §15 sharpest.

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [Interagency Statement](https://www.fdic.gov/news/speeches/2019/spdec0319.html) | 31 Dec 2026 | Cash-flow benefits; consent; explainability; Second Look; existing-customer access |
| [FinRegLab 2025 PDF](https://finreglab.org/wp-content/uploads/2025/06/FinRegLab_07-01-2025_Advancing-the-Credit-Ecosystem-Main.pdf) | 31 Dec 2026 | Feature engineering; sample exclusion for six-month history; results |
| [FinRegLab 2019 PDF](https://finreglab.org/wp-content/uploads/2023/12/FinRegLab_2019-07-25_Research-Report_The-Use-of-Cash-Flow-Data-in-Underwriting-Credit_Empirical-Research-Findings.pdf) | 31 Dec 2026 | 24 metrics on 10,957 loans; AUC range |
| [Plaid homepage](https://plaid.com/) | 31 Dec 2026 | Vendor claim: 12,000 FIs, 20 countries, 1m daily connections |

---

## 6. Psychometric and Questionnaire Scores

### 6.1 How they work

A psychometric credit score is built from an applicant's answers to a structured questionnaire — typically measures of financial attitudes (planning, self-control, willingness to repay), numerical reasoning, and personality factors — scored into a single number and used alongside or instead of a bureau score. The commercial pioneer in the development-finance context was **Entrepreneurial Finance Lab (EFL)**, whose tool the World Bank note describes as "an alternative tool, based on psychometrics, which can potentially be used by lenders better to screen loan applicants" (Stucchi, Bruhn and Arráiz, 2016). The questionnaire is short relative to a full psychometric battery but long relative to a loan application; the score is not a behavioural record — it is a **statement about the person**, which is precisely why it is both powerful where no record exists and legally uncomfortable.

### 6.2 Evidence

- **IDB (2013), Klinger, Khwaja and LaMonte**, *Improving Credit Risk Analysis with Psychometrics in Peru*: assesses psychometric scoring for MSMEs without formal borrowing history in Peru.
- **World Bank (2016), Stucchi, Bruhn and Arráiz**: a Peru pilot reported that psychometric scoring increased access for small enterprises **without increasing default** at the lender.
- The evidence base is thin, concentrated in one country and one vendor's instrument, and the covariates are self-reported. There is no FinRegLab-equivalent out-of-time study of psychometric scoring inside a regulated bank, and the mechanism (a stable personality/attitude trait predicts repayment) is plausible but not well replicated across cultures.

### 6.3 Failure modes

| Failure mode | Mechanism | Mitigation |
|---|---|---|
| **Gaming** | Applicants learn or are coached on socially desirable answers; a paid coaching industry emerges, as it did for credit-repair | Consistency checks, timing/effort flags, multiple forms, monitor score-distribution shifts |
| **Cultural and language dependence** | Questions translated from one context carry different meaning; response styles (extreme vs middle) vary by culture | Local validation, cognitive testing, avoid literal translation |
| **Time cost and abandonment** | A long questionnaire raises application drop-off, hitting precisely the applicants with the least slack | Keep it short; measure abandonment by cohort; offer alternatives |
| **Privacy of the questions** | Questions about household, spending or mental state feel intrusive and may collect sensitive data | Minimise; justify each item; handle special-category data (§8.4) |
| **Self-report bias** | Answers describe aspiration, not behaviour; social-desirability and recall bias | Triangulate with behavioural data; do not use as sole basis for a decline |
| **Accessibility** | Literacy, disability or device constraints exclude some applicants | Assisted channels, alternative evidence routes |

The legal exposure is different from cash-flow: the inputs are not financial records but psychological inferences, which in the EU can touch **special categories of personal data** (GDPR Article 9) if the questions reveal health, ethnicity or similar, and which are hard to explain to a declined customer ("your answers indicated lower financial conscientiousness" is not a reason a bank wants in a letter). The safest use of psychometrics is as a **positive-side supplement** — a way to say yes to someone with no file — not as a decline reason. That design choice should be written down before the questionnaire is built.

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [OpenAlex: Klinger, Khwaja, LaMonte (IDB, 2013)](https://api.openalex.org/works?search=psychometric%20credit%20scoring%20Peru&per-page=5) | 31 Dec 2026 | Title, authors, date, DOI |
| [OpenAlex: Stucchi, Bruhn, Arráiz (2016)](https://api.openalex.org/works/W2298187452) | 31 Dec 2026 | EFL tool; Peru pilot; abstract claims |
| GDPR Article 9 (special categories) via [gdpr-info.eu](https://gdpr-info.eu/art-22-gdpr/) cross-reference | 31 Dec 2026 | Special-category data boundary referenced in §8.4 |

---

## 7. Telco, Utility and Rent Reporting

### 7.1 Two routes with different legal consequences

A telecom, utility or rent payment can enter credit scoring by two very different routes.

**Route A — bureau tradeline reporting.** The utility, telecom or landlord (or a specialist rental bureau) furnishes the payment record to a consumer reporting agency, and it becomes part of the credit file. This is the route Wikipedia's "Alternative data" article describes: US utilities and telecoms in several states reporting to credit reporting agencies, and Experian's purchase of **RentBureau** in June 2010 (Wikipedia, read 31 Dec 2026, which cites the company's rental payment histories covering over 7 million US residents and reports inclusion in consumer credit reports from January 2011). The plumbing is FCRA/Regulation V furnishing: accuracy, dispute and correction duties attach to the furnisher, and the consumer can see and contest the data. **Experian Boost** is the consumer-facing version of this route: Experian's own page (read 31 Dec 2026) says a consumer connects a bank account, Experian scans two years of payment history for qualifying bills (mobile and landline, rent, utility, telecom, insurance, internet, even video streaming) with at least three payments in the last six months including one in the last three, and adds them to the Experian credit file. Experian's own claimed average effect is an instant FICO Score increase of **13 points** for most people, with the explicit caveat that some consumers see no change or a decrease and can disconnect the accounts to revert (vendor claim). Note the design: the consumer opts in, the data is positive payment data, and the score effect is modest and reversible.

**Route B — vendor scoring.** A third party scores the applicant from telco, utility or rental data without furnishing a tradeline. No bureau file changes; the legal relationship is a contract between the bank and the vendor, plus the data-protection obligations of both. The vendor's coverage is its own, the score is not visible to the consumer, and the adverse-action explanation has to come from the bank's own explanation layer.

### 7.2 The US debate on rental and utility tradeline reporting

The argument for reporting is access: rental and utility payments are large, regular obligations paid by people who may have no credit card, and reporting them lets a payment history count. The argument against is that the data can also **hurt**: late rental or utility payments become negative tradelines, and a missed bill — often a cash-flow event rather than a credit decision — can lower a score. Wikipedia's article states the concern directly for rental data ("the danger with this, is that it will provide a further variable to damage credit scores of those that do not for example manage their rental payments on time"). The practical consequence for a bank considering a scoring overlay is asymmetry: **positive-only reporting** (as in Experian Boost) changes who can be scored; **full-file reporting** changes who gets declined. If a bank buys a telco/utility vendor score, it should ask whether the underlying furnishing is positive-only or full-file, because that determines whether the feature is a proxy for hardship rather than for creditworthiness.

### 7.3 Consent and verification problems

- **Consent is often indirect.** The consumer consents to a bank's use of "utility data", but the telecom or utility itself may not know the data is being used for credit decisions; the lawful basis chain has to be built, not assumed.
- **Account matching is weak.** Telco and utility accounts are matched on name, address and sometimes date of birth; prepaid mobiles, shared households, moved addresses and name variants create mis-matches and third-party data (a parent's account, a flatmate's bill).
- **Coverage is uneven by design.** Prepaid mobile customers — the population most likely to be thin-file — are commonly absent from postpaid billing data; cash-paid rent is invisible; council/utility accounts in shared housing are often in a landlord's name.
- **Recourse is thin.** In Route B the consumer may have no way to see or correct the underlying record, which weakens both the accuracy obligation and the fairness story.

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [Wikipedia, "Alternative data"](https://en.wikipedia.org/wiki/Alternative_data) | 31 Dec 2026 | RentBureau acquisition June 2010; 7m residents; Jan 2011 inclusion; negative-data risk |
| [Experian Boost page](https://www.experian.com/consumer-products/score-boost.html) | 31 Dec 2026 | Vendor claim: qualifying bills, average 13-point FICO increase, reversibility |
| [Interagency Statement](https://www.fdic.gov/news/speeches/2019/spdec0319.html) | 31 Dec 2026 | Relative-risk view of financial-commitment data |

---

## 8. Digital Footprint, Device and Behavioural Data

### 8.1 What is claimed, and what is knowable

The claims in this family outrun the published evidence. Vendors claim that handset model, OS version, app inventory, SMS metadata, call patterns, battery and charging behaviour, and social-graph features predict repayment and fraud. Some of that is knowable: device and app metadata are observable at scale through an app SDK, and a mobile-money or calling record carries real behavioural signal in populations where formal records are absent. But there is a large gap between "signal exists in a research dataset" and "this feature is a lawful, fair and explainable basis for declining a licensed bank's customer". Almost none of the published peer-reviewed work is a bank deployment; most of the vendor material is a claim page.

**Tala** illustrates the claims end of the market. Its homepage (read 31 Dec 2026; vendor claim throughout) describes a "Tala Ledger" of "proprietary", "ecosystem" and "mobile footprint" signals including "device & app inventory", "handset & network", "SMS metadata", "Android features", "airtime top-ups" and "on-chain wallet activity"; it claims models "trained on more than $10B in lending performance data across 90M+ credit decisions", "1B+ proprietary data signals", "99%+ of applications" decided automatically in one second, and that "our models have proven this data can underwrite better than transaction data alone". It also says Tala holds direct lending licences in Kenya, Mexico, the Philippines and India and operates across more than eight regulatory regimes. None of these figures is independently verified; the first three are scale claims, the last is a lift claim. A bank procuring such a product should treat all of it as a hypothesis to test on its own holdout, not as an input to the business case.

### 8.2 Proxy discrimination: the core risk

The features in this family are valuable precisely because they correlate with things the bank may not use directly.

- **Device model and price** correlate with income, and in some markets with ethnicity and neighbourhood.
- **App inventory** can reveal religion, sexual orientation, health conditions, political views — special-category data inferred from a proxy.
- **Geolocation** reveals residence, workplace, places of worship, medical visits.
- **Social graph** reveals race, class and community, and extends the data to people who never applied.
- **Language and SMS metadata** can reveal national origin and family structure.

Two consequences follow. First, **removing the sensitive attribute does not remove the discrimination**: a model trained on device model, app list and geography can reconstruct the protected characteristic closely enough to produce disparate impact. Second, **the explainability requirement bites**: "your handset model was older" is not a reason a declined customer can understand or contest, and is unlikely to satisfy a reason-code requirement (§10.7, §11.3). A defensible programme treats device and footprint features as **fraud and identity signals** (where the reason is "we could not verify your identity" and the customer can act) rather than as **creditworthiness** signals, and documents why that boundary sits where it does.

### 8.3 Consent quality

Consent for device data is usually collected through a mobile-app permission and a privacy notice. The quality questions are: was the permission freely given or bundled with access to the service; did the customer understand that the data would be used for **credit decisions**; is consent granular enough to separate fraud prevention from credit scoring; can it be withdrawn without losing the service; and is the data shared onward to a vendor with a different purpose? An app permission granted to a wallet app is not consent to a bank's credit model. In the EU, consent for special-category data (Article 9 GDPR) needs explicit consent or another Article 9(2) condition; in Singapore, the PDPA's consent and purpose-limitation obligations apply and a notice that buried the credit-scoring purpose would be a problem. The vendor contract must pass these obligations through (§12).

### 8.4 The EU frame: AI Act and GDPR Article 22

**The AI Act.** Regulation (EU) 2024/1689 entered into force on 1 August 2024, with obligations phased in over 6 to 36 months (Wikipedia, "Artificial Intelligence Act", read 31 Dec 2026). Two provisions matter here:

- **Annex III, point 5(b)** lists as high-risk "AI systems intended to be used to evaluate the creditworthiness of natural persons or establish their credit score, with the exception of AI systems used for the purpose of detecting financial fraud" (text as published in the Official Journal and reproduced by the AI Act Explorer, read 31 Dec 2026). A bank's alternative-data **credit-scoring** model is therefore high-risk; an **anti-fraud** device model is not, and the boundary between them must be documented. High-risk status brings risk management, data governance, technical documentation, logging, transparency, human oversight and accuracy obligations on providers, and a duty of scrutiny on deployers.
- **Article 5(1)(c)** prohibits AI systems "for the evaluation or classification of natural persons or groups of persons over a certain period of time based on their social behaviour or known, inferred or predicted personal or personality characteristics", where the resulting social score leads to (i) detrimental or unfavourable treatment "in social contexts that are unrelated to the contexts in which the data was originally generated or collected" or (ii) treatment "unjustified or disproportionate to their social behaviour or its gravity" (AI Act Explorer text, read 31 Dec 2026; the prohibition applies from 2 February 2025 according to the same source). The social-scoring ban is aimed at general-purpose scoring across unrelated contexts; a bank using transaction data to assess whether it should lend is not obviously "social scoring", but a model that scores people from social media, device or location behaviour for a purpose unrelated to the context in which the data was collected starts to look like it. A bank building a cross-product "customer score" from footprint data should get that analysis in writing.

**GDPR Article 22.** Article 22(1) gives a data subject "the right not to be subject to a decision based solely on automated processing, including profiling, which produces legal effects concerning him or her or similarly significantly affects him or her"; paragraph 2 permits exceptions for contract necessity, law, or explicit consent; paragraph 3 requires safeguards, "at least the right to obtain human intervention on the part of the controller, to express his or her point of view and to contest the decision"; paragraph 4 forbids decisions based on special-category data unless an Article 9(2)(a) or (g) condition applies (gdpr-info.eu, read 31 Dec 2026). A fully automated instant decline is the paradigm case. The practical mitigations are a human-review pathway, a contest mechanism, and a real (not nominal) explanation of the principal inputs; an automated decision built on psychometric or device features that no human could reconstruct fails the spirit of Article 22 even if the letter is met.

### 8.5 Reputational exposure for a bank

The reputational risk is not only "surveillance business model" criticism. It is that a bank's brand is built on a relationship with a customer, and a declined customer who learns that a telco or device signal decided the outcome — especially one derived from a data broker's shadow file — produces the kind of story that regulators read. The asymmetry is severe: the upside is a small lift in approval rate; the downside is a conduct finding, a data-protection complaint, or a parliamentary question, all of which cost more than the lift. That is the honest reason most banks should be conservative in this family, and it should be stated in the business case rather than left to communications.

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [Tala homepage](https://www.tala.co/) | 31 Dec 2026 | Vendor claims: signals, $10B/90M decisions, 1B signals, 99%+ automation, licences |
| [EU AI Act Annex III](https://artificialintelligenceact.eu/annex/3/) | 31 Dec 2026 | Point 5(b) creditworthiness high-risk; fraud-detection exception |
| [EU AI Act Article 5](https://artificialintelligenceact.eu/article/5/) | 31 Dec 2026 | Social-scoring prohibition text (1(c)); in force 2 Feb 2025 |
| [Wikipedia, "Artificial Intelligence Act"](https://en.wikipedia.org/wiki/Artificial_Intelligence_Act) | 31 Dec 2026 | In force 1 Aug 2024; phased application; risk categories |
| [GDPR Article 22](https://gdpr-info.eu/art-22-gdpr/) | 31 Dec 2026 | Automated decision-making; exceptions; human intervention; special categories |
| [Wikipedia, "Personal Data Protection Act 2012"](https://en.wikipedia.org/wiki/Personal_Data_Protection_Act_2012) | 31 Dec 2026 | PDPA obligations list; no automated-decision right in the list |

---

## 9. SME, Agriculture and Trade Data

### 9.1 Why SME economics differ from retail

SME and agricultural lending inverts several of the assumptions that make retail alternative-data scoring work:

- **The unit is a business, not a person, but liability is often personal.** The sole trader's personal bureau score and the business's cash flow are both relevant; the models must be joined carefully and the fairness analysis covers both the individual and the enterprise.
- **Tickets are larger and volumes are lower.** A bank may have tens of thousands of retail applications a month and a few hundred SME applications a year; sample-size arithmetic (§10.6) bites hard, and out-of-time validation spans whole economic cycles.
- **Seasonality is structural.** Agricultural income arrives in harvest lumps; a retail cash-flow model that reads a low-balance month as distress will misclassify half the farm book. Features must be seasonal-adjusted or annualised.
- **Data exists but is stale or informal.** Statutory accounts for a small company may be 18 months old and abbreviated; management accounts are unaudited; many micro-enterprises keep no accounts at all.
- **The alternative sources are different.** GST/e-invoice records, accounting-platform feeds, marketplace sales, receivables and purchase orders, payroll and supplier databases, and satellite or field imagery for agriculture. FinRegLab has published a small-business strand — *The Use of Cash-Flow Data in Underwriting Credit: Small Business Spotlight* and the more recent *Sharpening the Focus: Using Cash-Flow Data to Underwrite Financially Constrained Businesses* (described on its research page as an empirical paper using data from two fintech lenders serving a broad spectrum of customers). CGAP's open-finance work (e.g. *Implementing the Key Considerations for Open Finance*, drawing on 25 countries) covers the policy plumbing for SME data sharing; its homepage describes the focus on non-traditional data sources for small-business credit access (read 31 Dec 2026).

### 9.2 The source families

| Source | What it gives | Where it works | Where it fails |
|---|---|---|---|
| Satellite / aerial imagery | Field area, crop type and health, roof/building detection, storage, solar | Agriculture, rural SME; geographies with cloud-free imagery | Clouds; small plots; interpretation error; model cost; needs a ground-truth label |
| GST / e-invoice data | Turnover, trading partners, seasonality, invoice velocity | India (GST), China (invoice systems), Brazil, e-invoicing mandates | Requires a legal data-sharing route; tolerance to fraud; invoice inflation |
| Marketplace / platform data | Sales volume, ratings, returns, payout history | Sellers on established platforms | Platform dependence and platform-only coverage; a seller's rating is not a risk model |
| Accounting-platform feeds | Ledger, bank-feed transactions, payroll | Formal SMEs on cloud accounting | Informal micro-enterprises are absent |
| Trade data | Bills of lading, shipping and customs records, receivables | Import/export SMEs | Data ownership; double counting; fraud; belongs to the trade-finance stack (`supply_chain_finance_technologies_guide.md`) |
| Payroll / employment verification | Verified headcount, wage bill, tenure | SMEs using payroll platforms | Coverage; small firms pay cash |

The trade-finance data sources — bills of lading, customs, receivables and purchase orders — are owned by `supply_chain_finance_technologies_guide.md`; this guide treats them only as candidate credit-scoring inputs for an SME model and defers on sourcing and transaction-level mechanics to that guide.

### 9.3 The operating-model point

SME alternative-data models are usually delivered two ways: a **platform/partner model** (the accounting platform or marketplace supplies data and takes a fee per decision) or a **bank-owned model** (the bank buys data through a consent API and builds its own model). The first is faster and weaker on fairness and explainability, because the platform controls the feature definitions and the bank inherits them; the second is slower and stronger, because the bank owns the holdout. For a Singapore bank the practical compromise is a partner data route with contractual feature-definition and audit rights (§12), plus an internal holdout to test the partner's score before it is put into production.

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [FinRegLab research index](https://finreglab.org/research/) | 31 Dec 2026 | Existence and description of Small Business Spotlight and Sharpening the Focus |
| [CGAP homepage](https://www.cgap.org/) | 31 Dec 2026 | Open-finance reading deck (25 countries); SME financial-inclusion focus |
| `supply_chain_finance_technologies_guide.md` | 31 Dec 2026 | Boundary: trade-finance data sources owned there |

---

## 10. Building the Model

The point of this section is the deliverable a regulator or validator expects, not a modelling tutorial. For the model families themselves — logistic scorecards, GBM, the PD/LGD/EAD definitions, calibration and the expected-loss identity — read `risk_management_models_guide.md` §3 and §11; this section covers only what changes when the inputs are alternative data.

### 10.1 Target definition

Fix the **event** and the **horizon** before touching features. The conventional retail target is **default of 90+ days past due within 12 months** of origination (or an equivalent unlikeliness-to-pay trigger), aligned with the PD definition used in the bank's BASEL/IFRS 9 models (`risk_management_models_guide.md` §3; `cecl_guide.md` for provisioning use). Two alternative-data-specific traps:

- **Outcome window** — a cash-flow feature computed over the 12 months *after* origination is leakage. Every feature must be computed from data available **at application date** (FinRegLab's 2025 study explicitly aligns the feature window to the application to avoid this).
- **Defining "default" for a thin-file population** — early-stage loans that are never drawn, or written off at small balances, can dominate a thin-file target; define the treatment in the target document, not in the data pipeline.

### 10.2 Feature set and provenance

Keep a **feature dictionary** with, per feature: source field, transformation, time window, imputation rule, whether it is monotonic in risk, and the lawful basis for the source. Group features by family (income regularity, liquidity buffer, obligation burden, payment behaviour, identity/fraud) and record the grouping — it is how the explanation layer will aggregate reasons. Drop features whose provenance cannot be attested, however predictive; a feature you cannot explain in a validator meeting is a feature you cannot defend in a letter.

### 10.3 Reject inference

The training sample contains only **approved** applicants, whose outcomes are observed; declined applicants have no outcome. This is not a minor statistical inconvenience — it is the central bias of the entire enterprise, because the bank's own prior underwriting selected the sample. Standard remedies and their limits:

| Approach | How | Limitation |
|---|---|---|
| Parcelling / extrapolation | Infer performance from the approved sample's lower tail | Extrapolates beyond observed risk; sensitive to a single low-score cohort |
| Fuzzy augmentation | Assign inferred good/bad probabilities to rejects and re-weight | Doubles the data with assumptions; can amplify the prior model's bias |
| Reject-based augmentation | Use alternative-data features for rejects too and model the combined | Only works where the alternative data covers rejects — which is the coverage question |
| **Randomised holdout** | Approve a random slice of would-be declines and observe them | The only design that measures the actual incremental outcome; costs real credit losses and is slow |

The holdout is the only clean answer. If the bank cannot approve a random slice, it should say so in the validation report, and describe the reject-inference assumption explicitly in the model documentation. A model whose lift is measured only on the approved sample tells the bank what would have happened to people it already liked.

### 10.4 Blending with the bureau score

Three patterns:

- **Challenger/champion** — the alternative model runs in shadow against the bureau scorecard, scored on every application, with metrics compared monthly; champion stays the bureau score until the challenger proves a stable, explainable edge.
- **Thin-file overlay** — the bureau score decides for everyone it can score; the alternative model decides only for declines or near-cut-off applications (the "Second Look" design). This minimises exposure and explanation burden; it also makes the incremental value depend on the selection problem in §10.3.
- **Combination score** — a single scorecard with both bureau and alternative features (or a two-stage model). Highest potential but demands that the bank can explain the combined output, not two partial ones.

Whatever the pattern: report **both** the standalone rank metric (AUC/Gini/KS) and the **decision-level** metric at the bank's actual cut-off (approval rate at fixed default rate, or default rate at fixed approval rate). The rank metric is a vendor convention; the decision metric is what the P&L feels.

### 10.5 Monotonic constraints, binning and interpretability

For a regulated bank, a model that cannot be explained in a reason-code sentence is a liability. Practical tools, none of which requires abandoning gradient boosting:

- **Monotone constraints** on variables whose risk direction is known a priori (fewer returned payments should never increase predicted risk); this removes the pathological splines that create indefensible reason codes.
- **Weight-of-evidence binning** on the top 20–30 variables, with the GBM nested inside a transparent binning layer.
- **Feature grouping** so the explanation speaks in families ("income regularity", "obligation burden") rather than raw transaction codes.
- **SHAP or break-down attribution** for the per-applicant explanation; treat the output as approximate, especially with correlated features, and test stability across retrains.

### 10.6 Sample-size arithmetic for a thin-file book

The arithmetic is unforgiving and should be done before the pilot is approved. For a book of `N` funded loans and a default rate `d`, the observed number of defaults is `N × d`, and the standard error of the observed default rate is approximately `sqrt(d(1−d)/N)`. The number of defaults is what constrains any lift claim: a model comparison needs hundreds of defaults in the decision-relevant band, not thousands of good loans.

**Guide arithmetic (illustrative).** Suppose 20,000 applications, 40% approved and funded = 8,000 accounts, default rate 5% = **400 defaults**. The standard error of the default rate is `sqrt(0.05 × 0.95 / 8,000) = sqrt(0.0000059375) ≈ 0.00244`, i.e. **about 0.24 percentage points**, so a 95% interval on the default rate is roughly ±0.48pp. That is enough to detect a **10% relative** difference in default rate (0.5pp) only marginally, and not enough to prove a 5% relative difference. If the pilot is a thin-file overlay over the declined slice, the funded-and-observed subset may be half the book or less — so the defaults available for the lift test are in the low hundreds. That is why the holdout must be sized at design time, and why "we will see how it performs" is not a plan.

### 10.7 Reason codes from the explanation, not written afterwards

The adverse-action reason code must be a **model output**, generated at decision time from the same attribution layer that drives the score — not a retrospective narrative written by an analyst after looking at the decline. In practice this means:

- the explanation layer is a production component with its own testing and monitoring;
- the top negative contributions are mapped to **approved reason phrases** (a controlled vocabulary, e.g. "insufficient regular income recorded in your account");
- reason codes are retained with the decision record for the retention period, so the bank can reconstruct what was sent;
- the mapping is reviewed for **proxy leakage** (a phrase that effectively names age or ethnicity is a finding);
- the reason set is checked against FCRA/Reg B requirements in the US and equivalent conduct expectations elsewhere (§11).

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [FinRegLab 2025 PDF](https://finreglab.org/wp-content/uploads/2025/06/FinRegLab_07-01-2025_Advancing-the-Credit-Ecosystem-Main.pdf) | 31 Dec 2026 | Application-time feature windows; out-of-time design; sample size |
| `risk_management_models_guide.md` §3, §11 | 31 Dec 2026 | PD definition, model families, lifecycle boundary |
| `cecl_guide.md` | 31 Dec 2026 | Provisioning use of PD |
| [Reg B §1002.9](https://www.ecfr.gov/current/title-12/chapter-X/part-1002/subpart-B/section-1002.9) | 31 Dec 2026 | Specific-reasons requirement (§11.3) |

---

## 11. Fairness and the Law

### 11.1 Disparate impact and the proxy problem

The fairness test for an alternative-data model is not "did we use race?" — it is "does the model treat similarly situated applicants differently, and if so why?" Two mechanics:

- **Outcome testing** — compare approval rates and default rates by protected group (and by proxy such as census tract or surname/geography BISG) at the model's decision boundary, with the confidence intervals appropriate to the sample (§10.6).
- **Feature attribution testing** — identify which features contribute the disparity: if device model, app inventory or geography carries the disparate effect, the feature is the problem even if the protected attribute is absent.

The US legal backdrop changed in 2026 and must be described accurately. On **22 April 2026** the CFPB issued a final rule amending Regulation B to remove the "effects test" from the regulation and affirmatively state that ECOA does not recognise disparate-impact liability; the CFPB's semi-annual report for October 2024–December 2025 states that the Bureau "no longer uses disparate impact in its supervision and enforcement" and no longer consults on special purpose credit programs relying on race, national origin or sex. A Federal Register notice for that rule is dated 22 April 2026 and the CFPB page was read on 31 December 2026. **This is a supervisory-priority and regulatory-text change, not a repeal of the statute**: ECOA's text is unchanged, private litigants and state authorities may take a different view, and the fair-lending expectations of investors, correspondent banks and non-US regulators have not moved. Do not let a business case cite the 2026 US change as "fair lending is over".

In the EU, high-risk classification under the AI Act (Annex III 5(b)) brings **data-governance and bias-monitoring obligations**; GDPR Article 22 brings explainability and contestability; and anti-discrimination law applies independently. In Singapore, MAS's FEAT principles and the Veritas assessment methodology are the supervisory expectation (§11.4).

### 11.2 The proxy problem, stated plainly

Every feature in §2 derives from something. Transaction patterns proxy for household structure and employment type; device model proxies for income; geography proxies for ethnicity; psychometric responses proxy for education and culture. The law prohibits treating people differently on protected grounds; it does not prohibit you from using a feature that reconstructs the protected ground. The only defensible position is **empirical**: test the outcome by group, test the proxy features, and be able to show that the model's decision boundary does not widen a gap — which requires the protected-group data (or a documented, validated proxy) and a holdout on which to test it. Where the group data is unavailable (as in much of the EU), use the supervisory methodology (Singapore's Veritas fairness assessment is a published template; the US agencies' 2019 statement requires testing and monitoring as part of a compliance management programme).

### 11.3 US adverse-action law: FCRA and Regulation B

Two statutes, two duties, one letter.

- **FCRA, 15 U.S.C. § 1681m(a)**: where adverse action is taken based in whole or in part on a consumer report, the user must notify the consumer, disclose the **numerical credit score** used and related information, give the consumer reporting agency's details and a statement that the agency did not make the decision, and give the consumer the right to a free report and to dispute. **§ 1681m(b)** covers adverse action based on information from a third party **other than a consumer reporting agency** — which is exactly the alternative-data vendor case: on the consumer's written request within 60 days, the user must disclose the nature of the information (Cornell LII, read 31 Dec 2026).
- **Regulation B, 12 C.F.R. § 1002.9**: notification within 30 days; and for an adverse action a written notice containing the action taken, the creditor's details, the ECOA statement, the agency's details, and **either a statement of specific reasons for the action taken** or the disclosed-score route (eCFR, read 31 Dec 2026; §1002.9(a)(2)). The interagency statement's footnote 6 points to both §1681m(a)–(b) and 12 C.F.R. §1002.9, and to the official interpretation at Supplement I, §1002.9 ¶ 9(b)(2).

The practical implication for an alternative-data model: **specific reasons must be available at the individual level for a denial based on an alternative feature**. If the vendor score cannot produce a reason, the bank must either not use it for declines or wrap it in its own reason layer — and if it wraps it, the reason must reflect the vendor's contribution accurately, not a plausible story.

### 11.4 Singapore: PDPA and MAS FEAT

**PDPA.** Singapore's Personal Data Protection Act 2012 (as amended in 2020) imposes obligations on organisations: consent, purpose limitation, notification, access and correction, accuracy, protection, retention limitation, transfer limitation, accountability (openness), and (from the 2020 amendments) data-breach notification (Wikipedia's account of the Act, read 31 Dec 2026; the PDPC and Singapore Statutes Online sites could not be scraped from this environment, so section numbers are not cited). Two points matter for alternative data: (i) **consent must cover the credit-scoring purpose**, and a notice that buried it or a consent bundled into unrelated service terms is exposed; (ii) the PDPA's obligation list contains **no statutory right against solely automated decisions and no Article 22 equivalent** — Singapore's protections are regulatory-policy and conduct-based (FEAT, Veritas, and the PDPC's guidance framework, which this pass could not fetch; see §17). Do not import GDPR Article 22 into Singapore advice without saying it is not local law.

**MAS FEAT.** MAS "co-created with the financial industry in late 2018" the principles of **fairness, ethics, accountability and transparency (FEAT)** for the use of AI and data analytics, and the **Veritas** initiative lets institutions assess AI-and-data-analytics solutions against them (MAS Veritas page, published 26 Oct 2023, read 31 Dec 2026). Veritas Phase 1 (concluded 6 January 2021) had **credit risk scoring** as one of two banking use cases — UOB and Element AI on credit risk scoring, HSBC/IAG/Gradient Institute on customer marketing — and produced a FEAT fairness assessment methodology and case studies. Phase 2 (concluded 4 February 2022) produced the full FEAT assessment methodology and Veritas Toolkit v1; Phase 3 (concluded 26 June 2023) integrated it and released Toolkit v2 and further case studies. For a Singapore bank's alternative-data model, Veritas is the documented assessment template to complete: it forces the fairness metrics, the ethics and accountability questions, and the transparency (explainability) assessment into one record that a supervisor can read.

### 11.5 EU: high-risk classification and social scoring

As in §8.4: Annex III point 5(b) makes creditworthiness assessment high-risk (fraud detection excepted); Article 5(1)(c) prohibits scoring of persons over time based on social behaviour or personal characteristics with detrimental treatment in unrelated contexts or disproportionate to the behaviour (text from the AI Act Explorer reproduction of the Official Journal, read 31 Dec 2026). For a bank, the Annex III route is the operative one: the model is high-risk, which means documentation, data-governance, logging, transparency, human oversight and accuracy controls, and the deployer has obligations even where the provider is a vendor. A bank buying a vendor's "AI credit score" in the EU cannot contract out of being a deployer.

### 11.6 "Explainability versus accuracy", stated honestly

There is a real trade-off, but it is smaller than the vendor literature implies and larger than the modelling literature admits. FinRegLab's 2025 out-of-time results are the best public calibration: a logistic-regression baseline on bureau data reached AUC **0.8653** (credit-score baseline 0.8662), and XGBoost added about **1.8 AUC points** — a real improvement, not a revolution, and one that a constrained, monotone, binning-compatible model can capture much of. The honest formulation is: **never concede accuracy without measuring what the constraint costs**; but do not pretend an unconstrained black-box GBM is the only way to get the lift. A model that is one AUC point better and cannot generate a defensible reason code is not better for a regulated bank, because the reason code is a legal output, not a marketing one.

### 11.7 What a fair-lending lawyer would ask

1. What is the protected-group outcome of the model at the *actual* decision boundary, with confidence intervals, on an out-of-time sample?
2. Which features carry the disparity, and why was each retained after the test?
3. Is the alternative-data feature a proxy for a prohibited basis — and what evidence tested that?
4. Can you produce the **specific reasons** for this specific denial, from the model, not from a template?
5. Does the vendor score satisfy FCRA § 1681m(b) (third-party information) if it is not a consumer report? Who discloses the nature of the information, and on what request?
6. What did the bank do about applicants the model cannot score — were they declined for lack of data, and is that "lack of data" itself a fair-lending issue?
7. What is the **selection effect** of your "second look" design, and what would the fair-lending analysis look like if the model were applied to the full population?
8. Under the 2026 Regulation B text (no effects test) and the CFPB's stated supervisory priorities, what is your statutory exposure under ECOA and state law, and what is your investor/correspondent exposure?
9. For EU/UK customers: is the model high-risk under the AI Act, and has the fundamental-rights and human-oversight analysis been done?
10. What is the record retention period for the reason codes and the explanation layer, and can you reconstruct a 2024 decision in 2029?

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [CFPB final rule, Regulation B (22 Apr 2026)](https://www.consumerfinance.gov/rules-policy/final-rules/equal-credit-opportunity-act-regulation-b/) | 31 Dec 2026 | Effects-test removal; disparate-impact statement |
| [CFPB Semi-Annual Report, Oct 2024–Dec 2025](https://files.consumerfinance.gov/f/documents/cfpb_semi-annual-report_spring-2025.pdf) | 31 Dec 2026 | "no longer uses disparate impact"; supervisory priorities |
| [15 U.S.C. § 1681m](https://www.law.cornell.edu/uscode/text/15/1681m) | 31 Dec 2026 | FCRA adverse-action and third-party information duties |
| [12 C.F.R. § 1002.9](https://www.ecfr.gov/current/title-12/chapter-X/part-1002/subpart-B/section-1002.9) | 31 Dec 2026 | 30-day notice; specific reasons |
| [Interagency Statement](https://www.fdic.gov/news/speeches/2019/spdec0319.html) | 31 Dec 2026 | Compliance management; testing and monitoring; Second Look |
| [MAS, Veritas Initiative](https://www.mas.gov.sg/schemes-and-initiatives/veritas) | 31 Dec 2026 | FEAT (late 2018); Veritas phases; credit risk scoring use case |
| [Wikipedia, PDPA 2012](https://en.wikipedia.org/wiki/Personal_Data_Protection_Act_2012) | 31 Dec 2026 | Obligations list; 2020 amendments |
| [AI Act Annex III](https://artificialintelligenceact.eu/annex/3/) / [Article 5](https://artificialintelligenceact.eu/article/5/) | 31 Dec 2026 | High-risk creditworthiness; social-scoring ban |
| [GDPR Art. 22](https://gdpr-info.eu/art-22-gdpr/) | 31 Dec 2026 | Automated decisions; human intervention |
| [FinRegLab 2025 PDF](https://finreglab.org/wp-content/uploads/2025/06/FinRegLab_07-01-2025_Advancing-the-Credit-Ecosystem-Main.pdf) | 31 Dec 2026 | AUC baselines and ML increment |

---

## 12. Data Rights, Consent and the Vendor Contract

### 12.1 The controller question

In most bank deployments the **bank is the controller** of the credit decision and the vendor is a processor (or an independent controller for its own scoring product). That allocation is decided by the facts — who determines the purposes and means, who decides the decision boundary, who holds the customer relationship — not by the contract's label. A vendor that supplies a score and sets its own model thresholds, or that reuses the data for its own products, is likely a controller or joint controller for that processing, which changes the consent and notice obligations and the liability analysis. Write the allocation down, and make the contract match it; the bank is the one that receives the enforcement letter, not the vendor.

### 12.2 Consent, purpose limitation and notice

- **What the consent says.** The customer must have been told that their bank-account, telco, rent, device or psychometric data will be used **to make a credit decision**, who will receive it, and for how long. A consent to "improve our services" is not consent to credit scoring. In the US consumer-reporting frame, the FCRA's permissible-purpose and authorization rules apply to consumer reports; in Singapore, PDPA consent and purpose-limitation obligations apply; in the EU, a GDPR Article 6 lawful basis (contract necessity or consent) plus Article 9 where special-category data is inferred.
- **Purpose limitation.** Data collected for KYC or fraud may not be repurposed for credit scoring without a fresh basis. This is the single most common design failure: a bank's existing device-fingerprint or transaction-monitoring feed was collected for AML, and reusing it for underwriting requires a new notice, a new assessment and often a new consent.
- **Notice at the point of use.** The notice should say what data is used, what it is used for, who sees it, how long it is kept, and how to complain — in the customer's language, not the privacy policy's.

### 12.3 Cross-border transfer, retention and deletion

- **Cross-border transfer.** A vendor that scores in another jurisdiction transfers personal data (and may transfer it onward to affiliates or sub-processors). Singapore's PDPA has a transfer-limitation obligation; the EU has Chapter V transfer mechanisms; sectoral rules add more. Map the data flow at field level: where does the raw transaction data sit, where is the score computed, where is the model trained, where are the logs?
- **Retention and deletion.** The bank must be able to delete or return the data at contract end, and the vendor must delete its copies and certify it. Retention periods must be tied to a purpose (credit decision record, dispute, regulatory retention) and be enforceable by audit, not just stated.
- **Licence terms forbidding storage or redistribution.** Many vendor contracts prohibit the bank from storing the raw data or redistributing derived data. That is a real constraint on the bank's ability to build its own holdout, retrain its own model, or evidence what it used years later. Negotiate **retention of the decision inputs and the explanation for the statutory retention period**, and the right to use data for validation and fair-lending testing; if the vendor will not grant it, price that into the risk.

### 12.4 The CFPB §1033 open-banking rule: in flux

The CFPB finalised the Personal Financial Data Rights rule under Dodd-Frank §1033 in **October 2024** (Federal Register publication 18 November 2024, document 2024-25079, per the CFPB's semi-annual report). In **July 2025** the CFPB announced its plan to reconsider the rule; in **August 2025** it published an advance notice of proposed rulemaking seeking comment on four implementation issues (who may act as a "representative", fees, data-security threat and cost-benefit, and data-privacy threat). The CFPB's semi-annual report covering October 2024–December 2025 lists the rule among those "being reconsidered". It had not been vacated or rescinded on the sources verified for this guide (read 31 Dec 2026). **Treat the rule as finalised but unstable**: build to the API design it implies, but do not assume the compliance dates or the fee provisions will survive, and do not tell the board the US has settled open banking. (The status is recorded in §17 as a "could not fully verify" item because the guide could not confirm court dockets or the 2026 Federal Register.)

### 12.5 Clause checklist

| Clause | What the bank needs | Why it matters |
|---|---|---|
| Lawful basis and allocation | Named controller/processor; purposes; notice text approved by counsel | Determines who is liable and what consent is needed |
| Permitted use | Credit scoring only; no vendor reuse for its own products or model training without consent | Purpose limitation; avoids joint-controller surprises |
| Data minimisation | Only fields required; no credentials; no raw credential sharing | Security and data-protection risk |
| Retention and deletion | Statutory-retention carve-out for decision records; certified deletion at exit | Reconstructability; exit |
| Audit and inspection | Right to audit model, data provenance and controls; validator access | Model risk management (`model_risk_management_guide.md`) |
| Model change notice | Prior notice of model version changes; performance reporting | Champion/challenger governance |
| Accuracy and disputes | Error-correction SLA; dispute handling; consumer recourse route | FCRA/accuracy; fairness |
| Liability and indemnity | Indemnity for vendor breach; no cap below realistic exposure; insurance | "The bank gets the enforcement letter" |
| Termination and exit | Data return; transition assistance; source-code or model escrow | Concentration risk |
| Sub-processors and transfers | List of sub-processors; transfer mechanisms; location of processing | Cross-border compliance |

### 12.6 The enforcement asymmetry

Every clause above is written in the shadow of one fact: the customer's counterparty is the **bank**. The vendor supplies a score and can be sued for breach of contract; the bank took the decision, sent the decline, and is the regulated entity that a supervisor, a consumer-protection regulator or a class-action claimant will write to. A vendor contract is therefore not "risk transfer" — it is **cost allocation after the event**. The only real protection is to validate the model, hold the holdout, and keep the records (§14, §16).

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [CFPB Semi-Annual Report, Oct 2024–Dec 2025](https://files.consumerfinance.gov/f/documents/cfpb_semi-annual-report_spring-2025.pdf) | 31 Dec 2026 | 1033 final rule Oct 2024; July 2025 reconsideration; Aug 2025 ANPRM; four issues |
| [CFPB regulations and policy page](https://www.consumerfinance.gov/rules-policy/) | 31 Dec 2026 | "nullified or vacated" and reconsideration context |
| [Wikipedia, PDPA 2012](https://en.wikipedia.org/wiki/Personal_Data_Protection_Act_2012) | 31 Dec 2026 | Consent, purpose limitation, transfer limitation, retention |
| [Interagency Statement](https://www.fdic.gov/news/speeches/2019/spdec0319.html) | 31 Dec 2026 | Consumer permission and transparency in cash-flow access |

---

## 13. The Vendor Landscape

### 13.1 Categories

| Category | What they sell | Examples (names verified this pass) | Bank-side dependency |
|---|---|---|---|
| Bureau-owned | Tradeline furnishing (rent/utility), score boosts, bureau analytics | Experian (Boost page read 31 Dec 2026) | The bureau is the file; the bank buys a report or score |
| API aggregator | Account connectivity, transaction data, identity | Plaid (homepage read 31 Dec 2026) | Availability, latency, credential/consent model, pricing per call |
| Scoring-model vendor | An underwriting score or model build on the bank's or vendor's data | Zest AI (homepage read 31 Dec 2026), Tala (homepage read 31 Dec 2026) | Model governance, explainability, licence terms |
| Data marketplace / broker | Alternative-data attributes and scores | (not verified at source this pass) | Provenance, consent chain, reputational risk |

Other named vendors in this space — Upstart, FICO's Score XD and UltraFICO products, TransUnion's and Equifax's alternative-data products — are widely discussed but their own product pages were **blocked or 404** from this environment (see §17). Their claims are therefore not quoted; they should be obtained directly before any procurement.

### 13.2 Vendor claims, labelled

- **Zest AI** (homepage, read 31 Dec 2026; vendor claims): "AI-driven credit underwriting, fraud detection and lending intelligence, all in one platform"; "15+ years serving FINANCIAL INSTITUTIONS"; credit decisioning described as "tailored and explainable"; a "proof of concept tailored to your institution"; models "customized to your data". Its fairness/explainability positioning is a claim about product design, not a published out-of-sample result.
- **Tala** (homepage, read 31 Dec 2026; vendor claims): thin-file underwriting at scale; "more than $10B in lending performance data across 90M+ credit decisions"; "1B+ proprietary data signals"; "99%+ of applications" automated, "1 sec to decide"; licences in Kenya, Mexico, the Philippines and India and operations across "more than eight regulatory regimes"; "Our models have proven this data can underwrite better than transaction data alone." That last sentence is a lift claim without a published, independent, out-of-time test in the public domain.
- **Plaid** (homepage, read 31 Dec 2026; vendor claims): "1 in 2 banked adults in the U.S. use Plaid"; "12,000 financial institutions across 20 countries"; "over one million daily connections"; a product page for "credit scoring & underwriting that reflects real-time financial behavior"; customer stories citing "24-months of transactions" for a lender and "verified income in under 60 seconds". These are coverage and use-case claims, not accuracy claims.
- **Experian Boost** (read 31 Dec 2026; vendor claim): average **13-point** instant FICO Score increase for most users; qualifying bills include phone, rent, utilities, telecom, insurance, internet, streaming; requires two years of payment history and at least three payments in six months; some scores fall or do not change (reversible). This is a consumer-facing bureau product, not a bank underwriting model, but it is the clearest public example of the tradeline route (§7).

### 13.3 Public pricing shapes

None of the vendor pages read in this pass publishes a list price. The market's visible shapes are: **per-decision** fees (per score, per report, per API call), **platform/subscription** fees plus per-decision, **minimum volume commitments**, **revenue share** on incremental originations, and **build-and-license** fees for a custom model. The three economics questions to ask are: what is the fee per *application screened* (not per approved loan), what is the minimum commitment, and does the fee continue on declines and on applications the bank would have declined anyway. A vendor that charges per decision and sells into a declined slice can make the marginal unit of inclusion cost more than the credit margin it generates; that is a business-case question, not a pricing question.

### 13.4 Build-versus-buy arithmetic

The break-even condition is simple and is usually omitted from the vendor deck:

```
annual net benefit = (incremental approvals × contribution margin per loan × (1 − incremental loss)) − (per-decision fee × applications screened) − (fixed integration + validation cost)
```

**Guide arithmetic (illustrative).** Take the §16 Cymbal Bank book: 20,000 applications, per-decision fee of S$1.50 on every screened application = S$30,000 a year. If the overlay adds 150 approvals a year at a S$400 net margin per loan, and the incremental default cost is 20% of that margin, net contribution is 150 × 400 × 0.8 = S$48,000, leaving S$18,000 before validation and integration. Validation cost (a validator at S$15,000 a month for a 12-week build) is S$45,000 — more than the first-year benefit. Nothing here is a real quote; the point is the shape: **per-decision fees on the whole book plus one-off validation cost can consume the first two years of lift**. Run the arithmetic with the vendor's real numbers before the pilot, and require the vendor to price the pilot as a proof-of-value with success criteria, not as a licence signing.

### 13.5 Lock-in and concentration

- **Model lock-in** — the vendor owns the feature definitions and the score; the bank cannot rebuild it elsewhere without re-deriving the features from raw data it may not be licensed to store (§12.3).
- **Data-source lock-in** — the aggregator relationship determines coverage; if the bank switches aggregator, the historical feature set changes and the model's out-of-time validation is no longer reproducible.
- **Concentration** — using one vendor for the score, the data and the explanation creates a single point of failure for the credit policy; regulators increasingly ask for exit plans and substitutability evidence.
- **Mitigations** — require the feature dictionary, retain decision-time inputs, run a shadow challenger from the bank's own data, and write an exit clause with transition assistance (§12.5).

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [Zest AI homepage](https://www.zest.ai/) | 31 Dec 2026 | Vendor claims: platform, "15+ years", explainability, custom models |
| [Tala homepage](https://www.tala.co/) | 31 Dec 2026 | Vendor claims: volumes, signals, licences, automation |
| [Plaid homepage](https://plaid.com/) | 31 Dec 2026 | Vendor claims: coverage, connections, underwriting use case |
| [Experian Boost](https://www.experian.com/consumer-products/score-boost.html) | 31 Dec 2026 | Vendor claim: 13-point average; qualifying bills; reversibility |
| [FinRegLab 2019](https://finreglab.org/research/the-use-of-cash-flow-data-in-underwriting-credit-empirical-research-findings/) | 31 Dec 2026 | Participant list (vendor-type counterparties) |

---

## 14. Model Risk Management for an Alternative-Data Model

`model_risk_management_guide.md` owns validation discipline — independence, effective challenge, the inventory, and the finding-management workflow. This section lists only the questions a validator will ask that are **specific to an alternative-data model**, written so they can be lifted into a terms of reference. The US interagency statement itself notes that the federal banking agencies' model-risk guidance applies to models that leverage alternative data, citing SR 11-7, OCC Bulletin 2011-12 and FDIC FIL-22-2017 in its footnote 2 (statement, 3 Dec 2019); note that the model-risk guidance landscape moved in April 2026 (see `risk_management_models_guide.md` §9 and its glossary for SR 26-2), and the bank's current policy is what governs.

### 14.1 Validation questions

| # | Question | Evidence the validator should demand |
|---|---|---|
| 1 | **Feature provenance** — where did each field come from, and was it available at application time? | Feature dictionary (§10.2); source-to-feature lineage; application-date cut-off evidence; sample transactions re-derived |
| 2 | **Coverage** — what share of applicants can be scored, and is coverage different for protected groups? | Coverage table by channel, income band, group proxy; "no score" reasons |
| 3 | **Vendor stability** — what happens to the model when the vendor changes its data, model version or sub-processors? | Version history; change-notification clause; impact analysis for each change; feature drift logs |
| 4 | **Data-source outage** — what does the decision flow do if the aggregator or vendor is unavailable? | Documented fallback (decline? manual? bureau-only?); outage drill results; eligibility and fairness impact of the fallback |
| 5 | **Drift** — has the relationship between features and default drifted since development? | Population stability index on features and scores; out-of-time AUC by vintage; monitoring thresholds and escalation |
| 6 | **Explainability audit** — are reason codes accurate, stable and mapped to approved phrases? | Reason-code sample vs SHAP/break-down; stability across retrains; leakage review of phrases |
| 7 | **Fairness** — are disparities tested at the decision boundary and on the declined slice? | Testing methodology; protected-group or proxy data; outcomes; remediation log (§11.7) |
| 8 | **Reject inference** — what assumption is made about declined applicants, and how sensitive is the result? | Documented method; sensitivity analysis; holdout plan (§10.3) |
| 9 | **Out-of-time validation** — is performance on genuinely future, untouched vintages? | Vintage definitions; sample not used in development; period and macro conditions |
| 10 | **Challenger/champion governance** — who decides when the overlay becomes champion, and on what evidence? | Champion/challenger policy; metrics; sign-off; rollback plan |
| 11 | **Third-party model risk** — is the vendor model in the inventory, and who validates it? | Vendor model documentation; right-to-audit evidence; independent validation of vendor claims on bank data |
| 12 | **Documentation** — can a new analyst reconstruct a decision in five years? | Decision-time inputs, feature values, model version, score, reason codes, explanation, retention evidence |

### 14.2 Documentation package a validator will ask for

1. Model purpose, scope, population and decision use (including whether it is a decline reason or a positive-only supplement).
2. Target definition and outcome window, with alignment to the bank's PD definitions.
3. Data inventory and provenance, with lawful basis per source and a copy of the customer notice/consent text.
4. Feature dictionary, including windows, imputation, monotonicity and group.
5. Development and validation methodology, with out-of-time design and sample waterfall.
6. Reject-inference treatment and its sensitivity.
7. Performance results: rank metrics, calibration, decision-level results at the cut-off, subgroup results.
8. Fairness assessment and remediation.
9. Explainability layer design, reason-code vocabulary and stability tests.
10. Vendor due-diligence pack and contract clauses (§12.5).
11. Monitoring plan: metrics, thresholds, frequency, owners, fallback if the source fails.
12. Change log and revalidation triggers.

### 14.3 The three failure modes a validator should look for first

- **Leakage through the feature window** — a "current balance" or "recent transaction" feature computed after the decision date. It produces beautiful backtests and fails in production.
- **A cut-off moved after the fact** — the model is validated at one threshold and deployed at another, so the "approval lift" is really a risk-appetite change. Fix the threshold in the validation report.
- **A vendor score with no reason codes** — the bank can rank but cannot explain. If the score is used for declines, this is a finding, not a gap to be papered over by a template letter.

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [Interagency Statement](https://www.fdic.gov/news/speeches/2019/spdec0319.html) | 31 Dec 2026 | Footnote 2: SR 11-7, OCC 2011-12, FDIC FIL-22-2017 apply to alternative-data models |
| [FinRegLab 2025 PDF](https://finreglab.org/wp-content/uploads/2025/06/FinRegLab_07-01-2025_Advancing-the-Credit-Ecosystem-Main.pdf) | 31 Dec 2026 | Out-of-time design; sample waterfall |
| `model_risk_management_guide.md` | 31 Dec 2026 | Validation discipline owned there |
| `risk_management_models_guide.md` §9 | 31 Dec 2026 | Model-risk guidance landscape, incl. SR 26-2 |

---

## 15. The Case Against, and the Case For

This section states both sides at full strength. It does not declare a correct option; it lays out what a bank must believe to proceed and what it must be prepared to answer.

### 15.1 The case against

**Inclusion-washing.** The stated purpose — expanding credit to the thin-file and unbanked — is also the most effective sales argument for a product whose measured benefit is small and selective. The pattern is familiar: a bank runs a pilot on a sample selected by its own underwriting, reports the approval-rate increase, and calls it inclusion, while the applicants who remain unscoreable (the very poorest, the informally employed, those without smartphones or bank accounts) are left out of both the model and the narrative. The 2026 Findex still counts about **1.3 billion adults without an account**; the credit-invisible US population is smaller than the 2015 headline (7 million by 2020 on the corrected measure, not 26 million). A programme that claims to serve "the unbanked" while modelling only people who already have a bank account and a smartphone is doing something narrower than it says. The honest question: what share of the target population is **actually** scored by the new data, and who is still excluded by the requirement to have a digital footprint?

**The surveillance business model.** The data that makes the model work is data the customer did not create for this purpose: transaction histories, telco records, device fingerprints, app inventories, social graphs. The vendor's commercial model depends on accumulating such data and selling inferences; the bank becomes the distribution channel for that model. Consent is obtained through an app permission or a privacy notice that few read, and the customer cannot practically refuse without losing the loan. Once the data is in the vendor's ledger, the customer's relationship is with the bank but their data is in someone else's corpus — and the corpus gets richer with every loan, including the ones the customer never asked to be profiled for. The reputational and regulatory risk of being seen as a participant in this model is not hypothetical in the EU (GDPR, AI Act), in the UK (consumer duty, data protection), or in Singapore (PDPA enforcement, FEAT expectations, and public sensitivity to data sharing).

**Small lift, large validation cost.** The best public out-of-time evidence shows cash-flow data adding **0.3–0.7 percent** to ROC-AUC and **0.6–1.6 percent** to approvals at a conservative threshold (FinRegLab 2025), with the larger gains from machine learning rather than the data. Against that, a bank must fund feature engineering, a vendor contract, independent validation, a fairness assessment, explainability tooling, monitoring, and a holdout that costs real credit losses. §16's arithmetic shows a 2.5-percentage-point approval lift producing roughly break-even net contribution before the build cost, and a negative first year. If the bank's real objective is to serve more thin-file customers, a cheaper intervention — asking for income documents, raising a cut-off for a defined sub-population, or a simple positive-only data source — may beat the model on cost per incremental borrower. The burden of proof is on the model.

**Proxy and fair-lending exposure in a bank.** Alternative features are proxies (§8.2): device model, geography, app inventory, payment timing. A bank is a fair-lending target in a way a fintech lender is not: it has a large existing book, a CRA/community story, correspondent relationships, and supervisors who examine it. In the US, the 2026 Regulation B change and the CFPB's stated retreat from disparate-impact supervision reduce one enforcement channel, but the statute is unchanged, private litigation and state regulators remain, and the bank's own investors and partners still ask for fair-lending analysis. In the EU, creditworthiness scoring is **high-risk under Annex III 5(b)** and the fairness and data-governance obligations are explicit. In Singapore, MAS's FEAT and Veritas assessment is a supervisory expectation with a credit-risk-scoring use case built in. A bank that introduces a proxy-laden model to gain 0.5 of an AUC point is trading a small P&L gain for a large, hard-to-bound legal and reputational exposure.

**Proxy-pricing the decline.** The "second look" design creates a subtle pricing problem: the applicants who get through on alternative data are, by construction, those the bureau model rejected. Their observed default rate will be higher than the approved population, and the honest pricing of that risk means either a higher rate for the very people the programme claims to include, or a subsidy from the rest of the book. A programme that increases approvals but prices the incremental cohort at a higher rate has not solved inclusion; it has created a higher-cost segment and a fair-lending story ("you approve them, but at a higher price, based on data that correlates with ethnicity"). The bank must decide whether the incremental cohort is priced at par (a cross-subsidy), at its own risk (a fairness question), or not approved (status quo).

**The vendor licence gives no remedy if the model fails.** If the vendor's score underperforms, the bank cannot get its losses back; the contract caps liability, excludes consequential loss, and gives the bank a licence to a model it cannot inspect or rebuild. The bank owns the decline decisions, the complaints, the regulator's questions and the credit losses. Even a well-drafted indemnity is recovery after reputational and capital damage; it does not restore the book. The vendor's incentive is to protect the licence and the reference customers, not to make the bank's validation succeed. This is not an argument that vendors are bad actors; it is an argument that **the bank is the residual risk holder and should therefore hold the evidence** (the holdout, the feature dictionary, the decision logs).

**And the deeper objection: the problem may be the cut-off, not the data.** If the bank's approval rate for thin-file applicants is 40 percent because that is the risk appetite at a 5 percent default rate, no alternative-data model changes the fact that the 5 percent default rate is a policy choice. Alternative data can make the scoring more accurate at the margin; it cannot make a bank lend to people it has decided not to lend to. A programme that presents a modelling project as an inclusion strategy without changing the risk appetite, the pricing or the product design is, at best, an optimisation and, at worst, a way to avoid the actual decision.

### 15.2 The case for

**The unbanked and the thin-file are a real market, and the gap is not shrinking fast enough.** The Global Findex 2021 counted **1.4 billion unbanked adults**; the 2025 edition still counts about **1.3 billion** without an account and 79 percent account ownership. Credit invisibility in the US has fallen (corrected 2010: 13.5 million; 2020: 7.0 million), but about **32 million** consumers were still without a score on FinRegLab's 2025 comparison, and roughly **69 million** were thin or no file on its 2022 Equifax-based estimate. These are not rounding errors; they are people for whom the bureau's silence is a binding constraint. Cash-flow data, where the customer already has an account, is the cheapest lawful way to see them.

**Documented approvals are better than undocumented ones.** The status quo for a thin-file applicant is often a decline based on "insufficient credit history" — an explanation that is accurate but useless — and, in the worst case, a move to a high-cost alternative lender with less disclosure and less recourse. An alternative-data model can produce an approval with a documented rationale, a recorded consent, a complaint route and a reason code, inside a regulated bank's conduct framework. That is an improvement not because the bank is virtuous but because the regulated channel has better records and better recourse than the unregulated one. FinRegLab's 2019 and 2025 studies show that cash-flow features are predictive on the populations studied; the 2019 study's fair-lending analysis on its samples found no apparent increase in fair-lending risk. Those are reasons to run the experiment properly, not reasons to skip it.

**The direction of travel is open banking, and the plumbing is being built.** The CFPB's §1033 rule, notwithstanding its reconsideration, codifies the principle that a consumer should be able to direct their bank to share their data with an authorised third party; the EU's open-finance work and the UK's open banking regime are further along; CGAP's 25-country open-finance review documents the design choices. Once a regulated API exists, the cash-flow data comes with a lawful basis, a consent record and a portability right — which removes the worst of the surveillance critique and makes the model a normal credit input. A bank that builds the modelling, validation and explanation capability now will be ready when the data arrives lawfully; one that waits will buy a vendor's black box in a hurry.

**The market is moving, and being absent is also a choice.** Fintech lenders, neobanks and incumbents in other markets are already underwriting with these data. If a bank declines every thin-file applicant and a competitor approves a subset at a defensible default rate, the bank does not avoid the risk; it loses the customers and the CRA/community story, and it keeps a cohort that is, by selection, older and better-credit. A measured, holdout-tested overlay with a pre-agreed kill criterion is the only way to find out whether the incremental cohort is bankable — and the only way to prove it to a supervisor, a board or a fair-lending reviewer.

**The evidence, though imperfect, is better than the alternative's evidence.** There is no rigorous evidence at all for "decline everyone with no bureau score"; there are two independent, data-based studies suggesting cash-flow features carry signal and do not obviously increase fair-lending risk; and there is a public supervisory framework (the 2019 interagency statement, MAS FEAT/Veritas, the AI Act's high-risk regime) that tells the bank what a responsible programme looks like. The objection that the evidence is vendor-funded is fair, but the response is to **run the bank's own holdout**, not to refuse to look.

### 15.3 What both sides agree on

Both cases accept that: (i) the modelling is not the hard part; (ii) the value must be measured on a holdout, not on a lift report; (iii) the marginal cohort's default rate and pricing decision is where inclusion and fairness meet; (iv) the bank, not the vendor, owns the regulatory exposure; and (v) a pilot that cannot be killed by pre-agreed evidence is not a pilot. Where they differ is whether those conditions can be met at a cost the bank will bear for a benefit this size — and that is a governance decision, not a modelling one.

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| [FinRegLab 2019](https://finreglab.org/research/the-use-of-cash-flow-data-in-underwriting-credit-empirical-research-findings/) and [2025](https://finreglab.org/research/advancing-the-credit-ecosystem-machine-learning-cash-flow-data-in-consumer-underwriting/) | 31 Dec 2026 | Lift magnitudes; fair-lending analysis; sample limitations |
| [World Bank Findex blog](https://blogs.worldbank.org/en/developmenttalk/unveiling-global-findex-database-2021-five-charts) and [Findex 2025 executive summary](https://openknowledge.worldbank.org/server/api/core/bitstreams/042c3272-9a73-43f3-b117-985482acd7f8/content) | 31 Dec 2026 | 1.4bn (2021) and 1.3bn (2024) unbanked |
| [CFPB 2025 credit-invisibles update](https://files.consumerfinance.gov/f/documents/cfpb_update-credit-invisibles-estimate_2025-06.pdf) | 31 Dec 2026 | 7.0m invisible in 2020 |
| [Interagency Statement](https://www.fdic.gov/news/speeches/2019/spdec0319.html) | 31 Dec 2026 | Supervisory expectations; Second Look |
| [CFPB §1033 status](https://files.consumerfinance.gov/f/documents/cfpb_semi-annual-report_spring-2025.pdf) | 31 Dec 2026 | Reconsideration; open-banking direction |
| [CGAP, open finance](https://www.cgap.org/) | 31 Dec 2026 | 25-country open-finance design choices |

---

## 16. A Cymbal Bank Worked Example

*All figures in this section are **illustrative** and are the guide's own arithmetic, not a Cymbal Bank disclosure, a vendor quote, or a forecast. They exist to show the shape of the decision, and every assumption is printed so the reader can change it.*

### 16.1 The pilot

**Cymbal Bank**, a Singapore-incorporated bank, proposes a thin-file retail unsecured instalment-loan pilot:

| Assumption | Value | Note |
|---|---|---|
| Applications per year (pilot scope) | 20,000 | Retail unsecured, digital and branch |
| Bureau-only approval rate | 40% | Current policy at the 5% default cut-off |
| Accounts booked | 8,000 | 20,000 × 40% |
| Default definition | 90+ DPD within 12 months | Aligned with the bank's PD definition |
| Bureau-only default rate | 5.0% | 400 defaults on 8,000 accounts |
| Average exposure at default (EAD) | S$8,000 | Drawn balance at default |
| Loss given default (LGD) | 60% | Unsecured, post-recovery |
| Expected loss per loan (bureau) | S$240 | 0.05 × 0.60 × S$8,000 |
| Portfolio expected loss (bureau) | S$1.92m | 8,000 × S$240 |
| Net contribution per performing loan | S$600 | Interest and fees less funding, servicing and acquisition, over life; illustrative |
| Overlay: features | 12-month bank transaction features + verified income/rent | "Thin-file overlay": applied only to bureau declines and near-cut-off cases |
| Overlay: incremental approvals | **+2.5 percentage points** → 42.5% approval → **500 more loans** | Illustrative assumption to be tested |
| Overlay: default rate on incremental cohort | **7.0%** (vs 5.0% book average) | The marginal borrower is riskier; this is the point |
| Vendor fee | S$1.50 per screened application × 20,000 = **S$30,000/yr** | Illustrative; no vendor list price was verified (§13.3) |
| Validation cost | S$3,500 per validator-week; 2 validators × 12 weeks = **S$84,000** one-off | Independent validation, not vendor staff |
| Integration cost | **S$60,000** one-off | Data pipeline, explanation layer, monitoring |
| Ongoing validation | 1 validator × 8 weeks = **S$28,000/yr** | Annual revalidation |

### 16.2 The arithmetic

**Incremental expected loss (guide arithmetic).** Each incremental loan is expected to default at 7.0%, and a defaulting loan earns no margin, so:

```
EL per incremental loan = 0.07 × 0.60 × S$8,000 = S$336
500 incremental loans × S$336 = S$168,000 incremental expected loss
```

Compared with 500 loans at the book's 5.0% rate (`500 × S$240 = S$120,000`), the extra risk costs **S$48,000**. The selection effect is not a footnote; it is 29% of the incremental expected loss.

**Incremental contribution (guide arithmetic).** Of 500 incremental loans at 7.0% default, 465 are expected to perform (35 default):

```
Gross margin from performing loans = 465 × S$600 = S$279,000
Less expected loss                = S$168,000
Net contribution                  = S$111,000 per year
```

The earlier quick form — `500 × (600 − 336) = S$132,000` — overstates by S$21,000 because it credits the margin on the 35 defaulting loans. The correct per-origination net is `S$111,000 ÷ 500 = S$222`.

**Costs.**

```
First-year cost = vendor S$30,000 + validation S$84,000 + integration S$60,000 = S$174,000
First-year net   = S$111,000 − S$174,000 = −S$63,000
One-off build    = validation S$84,000 + integration S$60,000 = S$144,000
Steady-state annual cost (year 2+) = S$30,000 + S$28,000 = S$58,000
Steady-state net  = S$111,000 − S$58,000 = +S$53,000
Payback of the one-off build = S$144,000 ÷ S$53,000 ≈ 2.7 years (about month 32)
```

**Break-even.**

```
Break-even incremental approvals = S$58,000 ÷ S$222 = 261 loans per year
Break-even approval-rate lift = 261 ÷ 20,000 = 1.31 percentage points
```

The pilot at +2.5 percentage points clears the **running** cost (261 loans is 1.31pp) and produces about S$53,000 of steady-state net contribution — but it is **negative in year one** and takes about 2.7 years to repay the one-off validation and integration cost. It is a marginal project judged on margin alone. If the pilot finds only +1.5pp (300 loans), steady-state net falls to `300 × 222 − 58,000 = S$8,600` — essentially nothing for the risk taken.

**Sensitivity to the incremental cohort's default rate (guide arithmetic).** Per 500 incremental loans, with margin S$600 on each performing loan and EL of S$4,800 × default rate on each defaulting loan:

| Incremental default rate | EL per incremental loan | Net contribution per loan (incl. lost margin on defaulters) | Annual contribution (500 loans) | Break-even approvals (annual cost S$58k) | Break-even lift (of 20,000) |
|---|---|---|---|---|---|
| 5.0% (same as book) | S$240 | S$330 | S$165,000 | 176 | 0.88pp |
| 6.0% | S$288 | S$276 | S$138,000 | 210 | 1.05pp |
| **7.0% (base case)** | **S$336** | **S$222** | **S$111,000** | **261** | **1.31pp** |
| 8.0% | S$384 | S$168 | S$84,000 | 345 | 1.73pp |
| 9.0% | S$432 | S$114 | S$57,000 | 509 | 2.55pp |
| 10.0% | S$480 | S$60 | S$30,000 | 967 | 4.83pp |

The table is the whole argument in one page. If the incremental cohort defaults at the book average, the project is comfortably positive; at 8% it needs a 1.7-point approval lift to cover running cost; at 10% it needs 4.8 points, which is larger than anything in the published FinRegLab range; above 11.1% (600 ÷ 5,400) the marginal loan stops contributing at all. **The decision turns on a number — the default rate of the marginal cohort — that no vendor lift report can tell you.** Only the holdout can.

### 16.3 The holdout that would prove it

The design, written before the pilot starts:

1. **Frame.** Take all applications that the bureau-only model would decline, plus the near-cut-off band (e.g. bureau-approved at the margin), during the pilot window. These are the only applicants for whom the overlay changes the decision.
2. **Randomise at the decision point.** Randomly assign **50%** to the treatment arm (scored by the overlay; approve if the overlay passes its cut-off) and **50%** to control (current policy: decline). Randomisation must happen before any underwriter sees the file, and the random seed and assignment must be recorded.
3. **Sample size.** With 12,000 bureau declines a year, a 12-week pilot — a quarter of a year — gives about 3,000 declines; 1,500 in treatment; if the overlay approves 25% of them, that is **375 funded loans** for the test. At a 7% default rate that is about 26 defaults — enough for a wide confidence interval, not a precise one. **Size the pilot for the confidence interval you need** (§10.6): to rule out a default rate above 9% with reasonable confidence, plan for at least 800 funded treatment loans, i.e. a longer window or a wider band.
4. **What is measured.** Primary: 12-month default rate of the treatment-approved cohort (with a 95% interval), compared with (a) the overlay's predicted rate and (b) the book's 5% average. Secondary: approval-rate lift, time-to-decision, complaint and decline-reason volumes, subgroup approval rates, and the realised net contribution per treatment loan. Control estimates the status-quo loss (zero incremental loans) and nothing else — do **not** compare default rates of treated and control, because the control has no loans.
5. **What would bias it.** Underwriters overriding the randomisation; cherry-picking the treatment arm; changing the cut-off mid-pilot; letting the vendor change the model version mid-pilot. All four are monitored, and any breach invalidates the test.
6. **Legal and ethical boundary.** The control arm is the *current* policy (decline), so no one is worse off than today; the treatment arm is the only change. Fair-lending analysis is run on both arms by group/proxy; customer notice and consent cover the overlay; the reason-code layer is live from day one.

### 16.4 The go/no-go rule, set before the pilot

The pilot proceeds to a full rollout only if **all** of the following hold at the end of the measurement window; the rule is signed by the pilot sponsor, the chief risk officer and compliance **before** the first application is scored.

| # | Criterion | Threshold | Why |
|---|---|---|---|
| 1 | Approval-rate lift | ≥ 2.5 percentage points (≥ 500 loans/yr) | Clears the 1.31pp running break-even and the 2.7-year payback case; below 1.5pp is an automatic stop |
| 2 | Incremental cohort default (12m) | Point estimate ≤ 8.0%, and 95% upper bound ≤ 10.0% | Protects the 5% book default and the capital plan |
| 3 | Risk-adjusted net contribution | ≥ S$50,000/yr steady state, and cumulative net positive by month 36 | Pays for the build and the ongoing validation; base case gives S$53,000 and month 32 |
| 4 | Fair-lending | No protected-group approval-rate ratio below 0.85 vs the bureau baseline; no unexplained disparity in the decline reasons; assessment completed on the treatment arm | Legal and conduct exposure |
| 5 | Explainability | 100% of declines have a specific, model-derived reason code; reason codes stable across two retrains | FCRA/Reg B and consumer-recourse requirements |
| 6 | Data rights | Lawful basis documented; consent/notice live; retention, audit and exit clauses signed | PDPA/GDPR and vendor risk |
| 7 | Validation | Independent validation signed off; out-of-time performance reproduced on Cymbal Bank data | Model risk management |
| 8 | **Kill criteria** | Any of: 95% upper bound on incremental default > 10%; approval lift < 1.5pp; steady-state net contribution < S$25,000/yr; a supervisory or enforcement inquiry into the model; a material fairness finding; vendor withdrawal of audit rights | Stops the programme without a further committee debate |

Record the decision and the evidence in the model inventory, whatever the outcome. A "no-go" with a measured incremental default rate is a valuable result: it is the number the next business case — whether for a different data source, a different product, or a change in risk appetite — will be built on.

### Sources for this section

| Source | Date read | What it supports |
|---|---|---|
| This guide's arithmetic | 31 Dec 2026 | All figures in §16 are illustrative and derived in the text; no external numbers are used except the default definition convention (`risk_management_models_guide.md` §3) |
| [FinRegLab 2025](https://finreglab.org/research/advancing-the-credit-ecosystem-machine-learning-cash-flow-data-in-consumer-underwriting/) | 31 Dec 2026 | The published approval-lift range (0.6–1.6%) used as a reality check in §16.2 |
| `risk_management_models_guide.md` §11 | 31 Dec 2026 | PD model lifecycle the pilot plugs into |

---

## 17. The Claims Audit, What Could Not Be Verified, Glossary and Close

### 17.1 Claims audit

**Verified at source (page read on 31 December 2026 unless noted).**

| Claim | Verdict | Source |
|---|---|---|
| US interagency statement on alternative data exists; five agencies (Fed, CFPB, FDIC, NCUA, OCC) | **Verified** | [Statement](https://www.fdic.gov/news/speeches/2019/spdec0319.html); [pr19117](https://www.fdic.gov/news/press-releases/2019/pr19117.html) |
| Statement date is **3 December 2019** | **Verified** | Same; statement page header "December 3, 2019" |
| Definition of alternative data (credit-file/application sense) | **Verified** | Statement footnote 1 |
| Statement recognises "Second Look" programmes and cash-flow explainability/consent | **Verified** | Statement text |
| Statement footnote 2 applies SR 11-7 / OCC 2011-12 / FDIC FIL-22-2017 to alternative-data models | **Verified** | Statement footnote 2 |
| CFPB 2015: 26m credit invisible (11%), 19m unscorable (8.3%); based on Dec 2010 data; 1-in-48 panel | **Verified** | [Report page](https://www.consumerfinance.gov/data-research/research-reports/data-point-credit-invisibles/) and [PDF](https://files.consumerfinance.gov/f/201505_cfpb_data-point-credit-invisibles.pdf) |
| CFPB 2025 correction: 2010 invisible 13.5m (5.8%); unscorable 29.7m (12.7%); 2020 invisible 7.0m (2.7%); scored 87.5% | **Verified** | [June 2025 page](https://www.consumerfinance.gov/data-research/research-reports/technical-correction-and-update-to-the-cfpbs-credit-invisibles-estimate/) and [PDF](https://files.consumerfinance.gov/f/documents/cfpb_update-credit-invisibles-estimate_2025-06.pdf) |
| Findex 2021: 76% account ownership; "1.4 billion unbanked" | **Verified** | [World Bank blog, 29 Jun 2022](https://blogs.worldbank.org/en/developmenttalk/unveiling-global-findex-database-2021-five-charts); [executive summary](https://openknowledge.worldbank.org/server/api/core/bitstreams/0af7bd59-2366-5811-b755-aa9f64f7c256/content) |
| Findex 2025: 79% account ownership; ~1.3 billion without accounts (2024 data) | **Verified** | [Executive summary](https://openknowledge.worldbank.org/server/api/core/bitstreams/042c3272-9a73-43f3-b117-985482acd7f8/content) |
| FinRegLab 2019: six participants; five gave >90,000 loans; cash-flow-only AUC 0.592–0.725; fifth 0.572; CRA independent; Flourish/Milken funding | **Verified** | [Report page](https://finreglab.org/research/the-use-of-cash-flow-data-in-underwriting-credit-empirical-research-findings/) and [PDF](https://finreglab.org/wp-content/uploads/2023/12/FinRegLab_2019-07-25_Research-Report_The-Use-of-Cash-Flow-Data-in-Underwriting-Credit_Empirical-Research-Findings.pdf) |
| FinRegLab 2025: 750,266 → 424,546 sample; OOT 107,789 (2.29%); AUC 0.8653/0.8662; ML +0.0178; hybrid +0.0029; both +0.0201; ML approvals ~+4%, defaulters −≥9%; hybrid +0.6–1.6%; funders JPMorgan Chase and Capital One | **Verified** | [Page](https://finreglab.org/research/advancing-the-credit-ecosystem-machine-learning-cash-flow-data-in-consumer-underwriting/) and [PDF](https://finreglab.org/wp-content/uploads/2025/06/FinRegLab_07-01-2025_Advancing-the-Credit-Ecosystem-Main.pdf) |
| MAS FEAT co-created late 2018; Veritas Phase 1 credit-risk-scoring use case (UOB/Element AI), concluded 6 Jan 2021; Phase 3 concluded 26 Jun 2023 | **Verified** | [MAS Veritas page](https://www.mas.gov.sg/schemes-and-initiatives/veritas) |
| GDPR Article 22 text (automated decisions; exceptions; human intervention; special categories) | **Verified** | [gdpr-info.eu/art-22-gdpr](https://gdpr-info.eu/art-22-gdpr/) |
| AI Act Annex III 5(b): creditworthiness high-risk, fraud-detection exception | **Verified** | [AI Act Explorer](https://artificialintelligenceact.eu/annex/3/) |
| AI Act Art 5(1)(c) social-scoring prohibition text; in force 2 Feb 2025 | **Verified (as published by the Explorer)** | [AI Act Explorer](https://artificialintelligenceact.eu/article/5/) |
| AI Act in force 1 Aug 2024; phased application | **Verified** | [Wikipedia, AI Act](https://en.wikipedia.org/wiki/Artificial_Intelligence_Act) |
| FCRA §1681m(a) adverse-action notice; §1681m(b) third-party information on written request within 60 days | **Verified** | [Cornell LII](https://www.law.cornell.edu/uscode/text/15/1681m) |
| Reg B §1002.9: 30-day notice; statement of specific reasons | **Verified** | [eCFR](https://www.ecfr.gov/current/title-12/chapter-X/part-1002/subpart-B/section-1002.9) |
| CFPB Reg B final rule of 22 Apr 2026 removes effects test / states no disparate-impact liability; CFPB no longer uses disparate impact in supervision | **Verified** | [CFPB rule page](https://www.consumerfinance.gov/rules-policy/final-rules/equal-credit-opportunity-act-regulation-b/); [semi-annual report](https://files.consumerfinance.gov/f/documents/cfpb_semi-annual-report_spring-2025.pdf) |
| CFPB §1033 final rule Oct 2024; reconsideration announced Jul 2025; ANPRM Aug 2025 | **Verified** | [Semi-annual report](https://files.consumerfinance.gov/f/documents/cfpb_semi-annual-report_spring-2025.pdf); [rules page](https://www.consumerfinance.gov/rules-policy/) |
| Experian Boost: average 13-point FICO increase; qualifying bills; reversibility | **Verified as vendor claim** | [Experian Boost page](https://www.experian.com/consumer-products/score-boost.html) |
| Zest AI, Tala, Plaid homepage claims | **Verified as vendor claims** | Vendor pages read 31 Dec 2026 |
| Klinger, Khwaja, LaMonte (IDB, 2013) Peru psychometrics; Stucchi, Bruhn, Arráiz (World Bank, 2016); Iyer, Khwaja, Luttmer, Shue (Management Science, 2015) | **Verified bibliographically** | OpenAlex records (DOIs as quoted) |
| Repository counts: literal phrase 15 files / 30 occurrences (largest 5); with `alternative-data` 16 files / 40 occurrences (largest 13) | **Verified by measurement** | `grep` on the repository, 31 Dec 2026 |

**Flagged (true but needs a qualifier).**

| Flag | Explanation |
|---|---|
| "12 December 2019" interagency statement | Wrong date. The statement is 3 December 2019; 12 December 2019 is the Federal Reserve's Regulation I asset-size press release (a different document, at `bcreg20191212a.htm` — tested and read). |
| "llm_agents_quantitative_finance_guide.md has 12 mentions and is the largest" (a count in the dispatch note) | A pattern-definition difference rather than an error: the note counted lines matching `alternative data\|alt-data\|alt data` — 12 lines, 13 occurrences there — while §1 counts the literal phrase only, where that file has 4 and the largest is 5 (`ai_genai_banking_compliance_guide.md`). On the combined definition the largest is `llm_agents_quantitative_finance_guide.md` (13). The substance — that file owns the investment/hedge-fund sense — is correct. |
| "FinRegLab cash-flow research, 2021–2022" | The core empirical report is **July 2019**; the larger out-of-time study is **1 July 2025**. No 2021–2022 empirical report was verified; the 2021–2022 period corresponds to FinRegLab's machine-learning explainability/fairness work and policy reports. |
| "Klinger/Brown/Shapiro" psychometric Peru paper | Could not be verified. The verified papers are Klinger, Khwaja & LaMonte (IDB, 2013) and Stucchi, Bruhn & Arráiz (World Bank, 2016). |
| CFPB "26 million credit invisible / 19 million thin-file" | Correct for the 2015 report; **superseded** by the CFPB's own 23 June 2025 correction (13.5m invisible / 29.7m unscorable for 2010; 7.0m invisible for 2020). Guides quoting 26m as current are out of date. |
| "1.4 billion unbanked" | A **2021** Findex figure (76% account ownership). The 2025 edition reports 79% and about **1.3 billion** without an account (2024 survey). |
| Vendor lift claims (Tala, Zest, Plaid) | Quoted only as vendor claims; no independent out-of-sample verification exists in the public domain for these specific claims. |
| AI Act Article 5(1)(c) social-scoring scope | Quoted from the AI Act Explorer's reproduction of the Official Journal text; the official EUR-Lex PDF was not paged and the question of whether a private bank's cross-context scoring is caught (as opposed to Annex III 5(b) high-risk) is for counsel. |

**Rejected (do not use).**

| Rejected item | Why |
|---|---|
| `federalreserve.gov/newsevents/pressreleases/bcreg20191212a.htm` as the interagency statement | It is the Regulation I asset-size threshold release, 12 Dec 2019 |
| `fdic.gov/news/press-releases/2019/pr19068.html` as the alternative-data press release | It is "FDIC Makes Public June Enforcement Actions" (26 Jul 2019) |
| `occ.gov/news-issuances/news-releases/2019/nr-ia-2019-144.html` | 404 |
| `mas.gov.sg/development/fintech/feat-principles` | 404 (the FEAT material is reached via the Veritas page) |
| `finreglab.org/cash-flow-data-in-underwriting` (guessed path) | Does not resolve; use the research page or PDF links in §4 |
| `consumerfinance.gov/about-us/newsroom/cfpb-releases-report-on-credit-invisible-consumers/` | 404 |
| `consumerfinance.gov/data-research/research-reports/data-point-credit-invisible-and-thin-credit-files/` | 404 (correct slug: `data-point-credit-invisibles`) |
| `consumerfinance.gov/rules-policy/final-rules/required-rules-regarding-personal-financial-data-rights/` | 404; the CFPB's own listings link to the Federal Register (2024-25079) |
| Upstart, FICO Score XD, UltraFICO, TransUnion TruVision product pages | Blocked or unreachable; not quoted |
| "26 million credit invisible" as a current figure | Rejected as current; see flagged above |

### 17.2 Failed URLs and fetch failures (recorded)

Every URL that failed or returned wrong content during this research pass is listed here, so a reader following the same trail does not repeat the guesses. (Probed-but-wrong FDIC press-release numbers are grouped.)

| URL | Result |
|---|---|
| `fdic.gov/news/press-releases/2019/pr19068.html` | Live, wrong content (June 2019 enforcement actions) |
| `fdic.gov/news/press-releases/2019/pr19100.html` … `pr19116.html` (probed 19099–19116 during number search) | Live, wrong content; **pr19117** is the correct joint release |
| `federalreserve.gov/newsevents/pressreleases/bcreg20191212a.htm` | Live, wrong content (Regulation I) |
| `occ.gov/news-issuances/news-releases/2019/nr-ia-2019-144.html` | 404 |
| `mas.gov.sg/development/fintech/feat-principles` | 404 |
| `mas.gov.sg/schemes-and-initiatives/feat-principles` | 404 |
| `mas.gov.sg/regulation/guidelines/feat-principles` | 404 |
| `mas.gov.sg/-/media/mas-media-library/development/fintech/feat/feat-principles.pdf` | 404 |
| `mas.gov.sg/development/fintech/ai-and-data-analytics` | 404 |
| `mas.gov.sg/regulation/guidelines/guidelines-on-fairness-ethics-accountability-and-transparency` | 404 |
| `mas.gov.sg/-/media/mas/news-and-publications/monographs-and-information-papers/feat-principles.pdf` | 404 |
| `mas.gov.sg/news/media-releases/2018/mas-and-industry-partners-publish-principles-…` and `…-publish-feat-principles` | 404 |
| `abs.org.sg/docs/library/feat-principles.pdf` | Error page ("Something went wrong"); not used |
| `pdpc.gov.sg/` , `pdpc.gov.sg/overview-of-pdpa/the-legislation/personal-data-protection-act`, PDPC AI-guidance page and PDF | Blocked / scrape failure |
| `sso.agc.gov.sg/Act/PDPA2012` | Scrape failure |
| `fico.com/en/products/fico-score-xd` and `…/ultrafico-score` | Blocked (Incapsula) |
| `upstart.com/` and `upstart.com/about/` | Scrape failure |
| `transunion.com/product/truvision-credit` | Scrape failure |
| `consumerfinance.gov/about-us/newsroom/cfpb-releases-report-on-credit-invisible-consumers/` | 404 |
| `consumerfinance.gov/data-research/research-reports/data-point-credit-invisible-and-thin-credit-files/` | 404 |
| `consumerfinance.gov/rules-policy/final-rules/required-rules-regarding-personal-financial-data-rights/` | 404 |
| `consumerfinance.gov/rules-policy/final-rules/personal-financial-data-rights/` | 404 |
| `worldbank.org/en/news/press-release/2022/06/29/global-findex-database-2021` | 404 |
| `openknowledge.worldbank.org/bitstream/handle/10986/37578/9781464818974.pdf` | Scrape failure (used the entity page and executive summary instead) |
| `artificialintelligenceact.eu/annex/iii/` | 404 (correct path `/annex/3/`) |
| `nber.org/papers/w20941` (a guessed paper ID) | Live, wrong content ("Robots Are Us") — not used |
| `html.duckduckgo.com/html/?q=…` | Scrape failure; `bing.com/search?q=…` returned irrelevant results; `web_search` returned empty on every probe |

### 17.3 What Could Not Be Verified

- **CFPB §1033's current status beyond the CFPB's own account.** The final rule (October 2024), the July 2025 reconsideration announcement and the August 2025 ANPRM are verified from the CFPB's semi-annual report and rules page. This pass could not confirm (a) the status of any litigation challenging the rule, (b) whether a revised final rule had been issued by 31 December 2026, or (c) the current compliance dates. Treat the rule as in flux; verify before telling a board it is settled.
- **Vendor lift claims.** No independent, out-of-sample public study of Tala's, Zest AI's or Upstart's specific scores was located. Their homepage claims are reported as claims only. The FinRegLab 2019 and 2025 studies are the strongest public evidence, and they are not tests of the vendors' commercial products as sold to banks.
- **PDPC guidance and PDPA section numbers.** Singapore's PDPC website and Singapore Statutes Online could not be scraped from this environment (blocked/failed). The PDPA obligations and the absence of an Article 22-style statutory right are stated from the Wikipedia account of the Act, and the text deliberately avoids citing section numbers. The PDPC's 2024 guidance on personal data in AI recommendation and decision systems was sought but not verified; do not cite it without reading the official text.
- **Singapore-specific "alternative data" guidance.** MAS FEAT/Veritas is verified; a MAS or PDPC document specifically addressing alternative-data credit scoring was not found or verified in this pass.
- **FICO Score XD / UltraFICO, TransUnion, Equifax product claims.** Their pages were blocked or unfetchable; no claims are quoted. The bureau-owned category is evidenced only by Experian Boost.
- **The literal "1.4 billion" in the Findex 2021 report PDF.** The report PDF failed to scrape; the figure is verified from the World Bank's own 29 June 2022 summary blog, and 76% account ownership from the executive summary. The literal number in the PDF body was not read.
- **The exact wording of AI Act Article 5(1)(c) in the Official Journal.** The text is quoted from the AI Act Explorer's reproduction of the OJ text; the official EUR-Lex PDF was not paged in this pass. The scope question (private-sector cross-context scoring) is for counsel.
- **The "Klinger/Brown/Shapiro" attribution.** Not verified; the verified authors are Klinger, Khwaja and LaMonte (2013) and Stucchi, Bruhn and Arráiz (2016).
- **Line-level details of the FinRegLab 2019 participant-level models** (which participant had which AUC, the identity of the 24-metric participant) were not extracted beyond the report's aggregate statements.

### 17.4 Glossary

- **Alternative data** — information not typically found in a consumer's credit files at the nationwide consumer reporting agencies and not customarily provided on a credit application (US interagency statement, 3 December 2019, footnote 1). In this guide the credit-file sense, not the investment/hedge-fund sense.
- **Thin-file** — a credit record with some history but too little (or too stale) to generate a reliable score. FinRegLab's 2025 paper cites a 2022 Equifax estimate of 62 million thin-file US consumers.
- **Credit invisible** — a consumer with no credit record at any nationwide consumer reporting agency; estimated at 13.5 million (5.8%) for 2010 after the CFPB's 2025 correction, and 7.0 million (2.7%) for 2020.
- **Bureau score** — a score derived entirely from credit-bureau records (e.g. FICO, VantageScore), as distinct from a cash-flow or alternative score.
- **PD (probability of default)** — likelihood of default within a horizon (regulatory convention: 12 months) — see `risk_management_models_guide.md` §3.
- **LGD / EAD** — loss given default and exposure at default; `EL = PD × LGD × EAD` (owned by `risk_management_models_guide.md` §3).
- **Gini / KS** — rank-ordering metrics: Gini is twice the area between the ROC curve and the diagonal; KS is the maximum separation between the cumulative good and bad distributions. Both describe ranking, not decision-level value.
- **AUC (ROC-AUC)** — area under the receiver operating characteristic curve; the probability that a randomly chosen defaulter is ranked riskier than a randomly chosen non-defaulter.
- **Reject inference** — methods for estimating model performance on declined applicants, whose outcomes are unobserved (parcelling, fuzzy augmentation, etc.). None is as clean as a randomised holdout.
- **Holdout** — a sample set aside from development and not used for any tuning, used to measure out-of-time performance; in this guide, specifically a randomly approved slice of would-be declines used to observe the incremental cohort's default rate.
- **Champion/challenger** — governance pattern in which an incumbent model (champion) stays in production while a candidate (challenger) is scored in shadow and compared.
- **Second look** — using alternative data only for applicants who would otherwise be declined (US interagency statement, 3 Dec 2019); a selection design with fairness and pricing consequences.
- **Adverse action reason code** — the specific reason(s) disclosed to a declined applicant, required by FCRA/Reg B in the US and by conduct expectations elsewhere; must come from the explanation layer, not be written afterwards.
- **FCRA** — Fair Credit Reporting Act (US), 15 U.S.C. § 1681 et seq.; § 1681m governs adverse-action notices and third-party information.
- **ECOA / Regulation B** — Equal Credit Opportunity Act and its implementing regulation, 12 C.F.R. part 1002; § 1002.9 governs notifications and specific reasons.
- **Disparate impact / effects test** — the doctrine that a neutral practice with a disproportionate adverse effect may violate fair-lending law; removed from Regulation B by the CFPB's 22 April 2026 final rule and no longer used by the CFPB in supervision, though the statute and other enforcers are unchanged.
- **PDPA** — Singapore's Personal Data Protection Act 2012 (as amended 2020): consent, purpose limitation, notification, access/correction, accuracy, protection, retention limitation, transfer limitation, accountability, and data-breach notification obligations.
- **FEAT** — Fairness, Ethics, Accountability and Transparency: MAS's principles for AI and data analytics in the financial sector, co-created with the industry in late 2018; assessed through the Veritas methodology and toolkit.
- **AI Act high-risk** — the EU's classification (Regulation (EU) 2024/1689) bringing obligations for listed uses; Annex III point 5(b) lists AI systems used to evaluate creditworthiness or establish a credit score (fraud detection excepted).
- **Article 22** — GDPR Article 22: the right not to be subject to a decision based solely on automated processing producing legal or similarly significant effects, with exceptions and safeguards (human intervention, expression of views, contest).
- **Social scoring (AI Act Art. 5(1)(c))** — the prohibited practice of evaluating or classifying persons over time on social behaviour or personal characteristics where the score leads to detrimental treatment in unrelated contexts or disproportionate to the behaviour.
- **Psychometric score** — a score derived from structured questionnaire responses about attitudes, planning and personality, used as a credit input (notably in Peru/MSME pilots).
- **Cash-flow underwriting** — credit assessment from bank-account transaction data (income regularity, residual balance, volatility, obligation burden), via permissioned account access, aggregator or open-banking API.
- **Open banking / §1033** — regulated consumer-directed data sharing; the CFPB's Personal Financial Data Rights rule under Dodd-Frank §1033 (final October 2024) is in reconsideration as of this pass.
- **BISG** — Bayesian Improved Surname Geocoding: a proxy method for estimating race/ethnicity from surname and geography, used in fair-lending testing where self-reported data is unavailable.
- **SHAP / break-down** — per-applicant feature-attribution methods used to generate explanations; approximate in the presence of correlated features and must be tested for stability.
- **Monotone constraint** — a modelling restriction that a feature's effect on predicted risk must not change sign; improves explainability and reduces indefensible reason codes.
- **CAC** — customer acquisition cost; in §13.4/§16 the "CAC vs lift" question is whether the incremental margin from a small approval lift covers acquisition, vendor and validation costs.

### 17.5 Cross-references

- `risk_management_models_guide.md` — the risk-model canon: §3 (PD/LGD/EAD and the model families), §9 (model risk management including SR 26-2), §11 (a PD model lifecycle at a Singapore bank).
- `model_risk_management_guide.md` — validation discipline: independence, effective challenge, inventory, finding management.
- `ai_risk_governance_control_functions_guide.md` and `../technology/ai_llm/ai_governance_framework_guide.md` — AI governance: roles, risk appetite, model oversight.
- `ai_genai_banking_compliance_guide.md` — the genAI compliance map.
- `customer_behaviour_modeling_guide.md` — behavioural customer analytics (a different use of behaviour data).
- `cecl_guide.md` — provisioning; the destination of the PD a scoring model produces.
- `penny_test_guide.md` — account verification via micro-deposits (not credit scoring).
- `supply_chain_finance_technologies_guide.md` — trade-finance data sources (the SME/trade data family).
- `financial_risk_compliance_systems_guide.md` — the systems and vendor landscape around risk.
- `../technology/ai_llm/llm_agents_quantitative_finance_guide.md` — the investment/quant sense of "alternative data" (not this guide's sense).
- `../technology/adversarial_ml_attacks_guide.md` — adversarial attack surface for scoring models (gaming, poisoning, evasion).
- `../technology/quantitative_developer_skillset_guide.md` — engineering skills for the data and model stack.

### 17.6 The Close

The argument of this guide can be reduced to one sentence for a steering committee: **the model will work, and that is not the question.** A gradient-boosted model on transaction features will rank risk; the published evidence, with all its interest and selection problems, says cash-flow signal exists. What a bank has to decide is whether it can obtain the data on a lawful basis it can defend, explain the resulting decline to the person who receives it, price the marginal borrower honestly, and measure the value on a holdout that could just as easily say no. Those are data-rights, fairness and governance questions. Treat them as the project, and the modelling is the easy part.

*End of guide. Companion reading: `risk_management_models_guide.md` (the model canon this sits on), `model_risk_management_guide.md` (validation), `ai_risk_governance_control_functions_guide.md` and `../technology/ai_llm/ai_governance_framework_guide.md` (AI governance), `cecl_guide.md` (where the PD goes), `supply_chain_finance_technologies_guide.md` (SME/trade data), and `../technology/ai_llm/llm_agents_quantitative_finance_guide.md` (the other sense of the phrase).*
