# Testing Bash in Large Organisations — Subtraction, Not Suites

> **Author:** Jack Liu Shurui, Solution Architect
> **Context:** Technology Research — shell-testing series. This guide answers the **organisational** question: *do big companies test their bash?* It is the fifth in a four-part neighbourhood. The siblings own the craft: [bats_core_guide.md](bats_core_guide.md) teaches how to write a bats test, [bash_script_testing_automation.md](bash_script_testing_automation.md) covers technique, linting and CI wiring, [shell_testing_frameworks_comparison_guide.md](shell_testing_frameworks_comparison_guide.md) compares frameworks and gives the decision matrix, and [bashcov_vs_kcov_guide.md](bashcov_vs_kcov_guide.md) covers coverage instrumentation. None of them asks what this file asks.
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Method:** every style guide, tool, CI configuration and quoted policy below was fetched and read at source during this pass, on **23 December 2026**. Where a claim could not be established from a public artefact it is marked ⚠ and appears again in §14 and §15. Nothing here is inferred from a vendor case study.
> **Last Updated:** December 2026

---

## Table of Contents

1. [Overview — The Gap, the Boundary, the Thesis](#1-overview--the-gap-the-boundary-the-thesis)
2. [What the Question Really Asks](#2-what-the-question-really-asks)
3. [The Evidence Base](#3-the-evidence-base)
4. [The Broad Policy — What Published Style Guides Actually Say](#4-the-broad-policy--what-published-style-guides-actually-say)
5. [Static Analysis as the Primary Gate](#5-static-analysis-as-the-primary-gate)
6. [What Is Actually Tested in Large Repositories](#6-what-is-actually-tested-in-large-repositories)
7. [The Test Harness in Practice](#7-the-test-harness-in-practice)
8. [Scale Mechanics — Five Subtractive Controls](#8-scale-mechanics--five-subtractive-controls)
9. [Ownership — An Unowned Script Is a Root Script](#9-ownership--an-unowned-script-is-a-root-script)
10. [The Container Era](#10-the-container-era)
11. [The Honest Counter-Case](#11-the-honest-counter-case)
12. [What the Observable Artefacts Actually Support](#12-what-the-observable-artefacts-actually-support)
13. [A Cymbal Bank Worked Example — The Cut-Off That Passed Lint](#13-a-cymbal-bank-worked-example--the-cut-off-that-passed-lint)
14. [Claims Audit](#14-claims-audit)
15. [What Could Not Be Verified](#15-what-could-not-be-verified)
16. [Glossary and Cross-References](#16-glossary-and-cross-references)
17. [The Close](#17-the-close)

### How to Read This Guide

Sections 1–3 establish what can be known. Sections 4–10 are the observable machinery, in the order it is applied to a real estate: policy, then the lint gate, then the thin residue of tests, then the mechanisms that keep the residue thin, then ownership, then containers. Section 11 attacks the thesis as hard as it can be attacked. Section 12 is the one table a sceptic should read first if they read only one. Section 13 turns it into a bank's problem. Sections 14–15 are the honesty ledger.

**What this guide will not do.** It does not teach you to write a bats test (_bats_core_guide.md_), does not compare frameworks (_shell_testing_frameworks_comparison_guide.md_), does not walk through linting setup or CI YAML (_bash_script_testing_automation.md_), does not measure coverage (_bashcov_vs_kcov_guide.md_), and is not a shell coding tutorial. If you want to know *how*, go one door down the corridor. This door is about *who decides, what they enforce, and what an outsider can actually see.*

---

## 1. Overview — The Gap, the Boundary, the Thesis

### 1.1 The gap

Ask an engineer at a large institution whether the company tests its shell scripts and the answers sort into three piles. The first: *"we don't test shell, we just don't let shell exist any more."* The second: *"ShellCheck runs in CI"* — offered as an answer, as though it were the same thing. The third: a pause, and then *"there's a legacy scripts directory, nobody goes in there."*

None of the three is a lie, and none of them is a description of a test suite. That is the gap this guide fills. There is a large amount of writing about how to test bash, and very little about the *organisational fact* that a shell-testing culture at scale usually looks nothing like a testing culture — it looks like a **subtraction programme with a static gate bolted to it**.

### 1.2 The thesis

> **Large organisations mostly do not test bash. They make bash small enough that testing it is cheap, and they gate what remains with a linter. The observable pattern is subtraction plus a hard static gate: fewer shell scripts, a published style guide that says when to leave shell, ShellCheck in CI, and small test suites that live beside the script they guard. Growth in scale correlates with a shrinking shell surface, not with larger shell suites.**

Five components, each separately checkable:

1. **A published policy that spends its effort on exit criteria, not test criteria.** Google's guide does not have a testing section. It has a line-count threshold and a rewrite instruction (§4.1).
2. **A hard static gate wired into the merge path.** Kubernetes runs shellcheck over the tree from a `hack/verify-*.sh` script that `make verify` calls (§5.2).
3. **A thin residue of tests at the glue boundary** — argument parsing, exit codes, generated files, rerun behaviour. Not business logic, because the business logic was moved somewhere else (§6).
4. **Subtractive mechanisms:** generated scripts, shared function libraries, presubmit lint, hot paths rewritten in Go/Python, and the "keep it under N lines" rule. Each of these *shrinks* what would need testing rather than *verifying* it (§8).
5. **The ladder runs downwards with scale.** The largest artefacts in the public record do not carry the largest shell suites. The clearest single observation in this pass: the `kubernetes/kubernetes` tree at `master`, checked 23 December 2026, contains **297 `*.sh` files, 52 `hack/verify*.sh` gate scripts, and zero `*.bats` files** (GitHub trees API, `truncated: false`). The shell surface is large, the static gate is large, the test suite is absent.

### 1.3 The evidence warning, in the same breath

The thesis above is drawn from **public artefacts**, and the public record of company practice is **thin, selected and often undated**. Three things must be said together, and this guide says them before it says anything else:

- **Thin.** Organisations publish style guides and CI scripts. They do not publish internal wikis, postmortems about shell incidents, or the honest answer to "who owns this script". What is visible is the *cheap-to-publish* surface: a Markdown file, a YAML file, a lint script. The expensive-to-publish surface — training, ownership, enforcement exceptions, the test suite somebody deleted in 2019 — is not visible at all.
- **Selected.** The organisations that publish shell policy are mostly organisations whose product *is* software: Google, GitLab, Kubernetes, OpenStack, Debian. A bank, an insurer or a logistics firm has no commercial reason to publish a shell style guide and generally has not. So the sample is biased toward engineering-led tech firms — and even within that sample, publication correlates with having a documentation culture, not with having good practice.
- **Often undated.** The Google Shell Style Guide carries no date on the page. Its text changes; the page does not say when. The dating evidence used in this guide is the underlying source file's commit history in `google/styleguide` (last commit to `shellguide.md` before this pass: **2026-11-03**, message "Automated export from internal guides"), which tells you when the *export* ran, not when the *policy* was decided.

**Consequence for the reader.** Every claim in this guide is separated into **observed** (I fetched the artefact and quoted it) and **claimed** (a vendor, a blog, a consultant or the artefact's own author says so). Where the two are adjacent, the text labels them. Section 12 is the table that makes the distinction operational: *what a public artefact can and cannot prove*.

### 1.4 What would change the thesis

A single public artefact would damage it: a large engineering organisation publishing a substantial, maintained shell test suite covering business logic in shell. Section 11 looks hard for that artefact, finds one genuine family of counter-examples (projects **whose product is written in bash** — `nvm-sh/nvm` and its urchin suite), and explains why those are not a rebuttal: when shell *is* the product, testing shell is product testing, not shell testing. The distinction is the whole argument, and §11.4 states exactly what would settle the question the other way.

---

## 2. What the Question Really Asks

### 2.1 "Big companies" is not a monolith

The question "do big companies test their bash?" is unanswerable as posed, because it averages over at least three populations that have almost nothing in common. The mistake is to treat them as one sample; the useful move is to say which one you mean.

| Population | What the shell is for | Typical shell population | What "testing" tends to mean |
|---|---|---|---|
| **A bank's estate** | Ops glue around vendor products: file drops, batch triggers, reconciliation, deployments to VMs and schedulers, disaster-recovery runbooks executed by hand | Hundreds to thousands of scripts, mostly old, mostly unowned, frequently edited under change pressure | Largely nothing; sometimes a smoke check in a change ticket; occasionally a script that asserts a file arrived |
| **A hyperscaler's platform** | Build and release scaffolding for a large polyglot monorepo; CI bootstrap; test harnesses; cluster lifecycle | Tens to low hundreds of scripts, densely reviewed, all in one repo | A hard lint gate in presubmit, plus targeted tests on the few scripts that are genuinely load-bearing |
| **A SaaS vendor's pipeline** | Deploy steps, container entrypoints, migration wrappers for customer environments | Dozens, high churn, often generated per release | Lint in CI plus integration tests that exercise the script's *effect* as part of a deploy test, not unit tests of the script |

The bank's population and the hyperscaler's population differ by an order of magnitude in *count*, an order of magnitude in *ownership clarity*, and in opposite directions on both. Averaging them produces a number that describes nobody.

### 2.2 The claim is really about the middle column, not the third

When someone says "big companies test their bash", the claim they are usually making is about the **hyperscaler platform** population — because that is where the published artefacts come from, and because the visible gate (`verify-shellcheck.sh`) is impressive. Their own observations, however, are usually taken from the **bank estate** population — because that is where most readers work.

This guide keeps the two apart. Where it says "the policy", it means a published style guide from a software-native organisation (§4). Where it says "the estate", it means the bank-shaped population of §13. Where it says "the gate", it means a mechanism a merge cannot bypass (§5). The failure mode in real engagements is importing the *vocabulary* of the first into the reality of the third: a team reads a style guide, adopts the words, and never adopts the gate, so the estate acquires a linter configuration and a policy document and still has thousands of unowned scripts.

### 2.3 Two questions hiding inside one

"It is tested" can mean either of these, and conflating them is the root of most of the confusion in this subject:

- **Q1 — Is the artefact verified?** Do we have evidence that this script does what it is supposed to do, in the conditions it will meet, on every change?
- **Q2 — Is the artefact gated?** Does a change that makes it worse get blocked before it merges?

A linter answers neither fully: it answers a *subset* of Q1 (the subset expressible as a static property of the text) and it answers Q2 forcefully. Most organisations that say "we test our bash" mean "we have a gate". That is not a cynical reading — a gate is a real, enforceable, auditable control, and in banking terms it is often the only control that survives an audit. But it is a different control from a test, and §5.3 states precisely what it does not cover.

### 2.4 Why this question is worth answering at all

Three reasons, and they are practical rather than academic:

1. **Audit and control evidence.** A regulator asks how a settlement-affecting script is change-controlled. "We lint it" is a static-analysis control; "we test it" is a verification control; "we do neither, but it has not failed in nine years" is an operational-risk finding. Knowing which of these you actually have is the difference between a true answer and an unknowable one.
2. **Change velocity.** Subtractive policy is the mechanism that keeps change cheap. Teams that discover this late try to retrofit test suites onto a shell estate and find the cost is prohibitive — the answer was to shrink the estate ten years earlier (§8).
3. **Knowing what is normal.** Without a baseline, an engineer who proposes "we should test all our shell scripts" cannot tell whether they are raising the bar or re-litigating a settled question. The public record suggests the second.

---

## 3. The Evidence Base

### 3.1 What is legitimately observable

Everything in this list was used in this pass, and everything here is a public artefact with a URL:

- **Public repositories and their CI configuration.** Workflow files, `Makefile` targets, `tox.ini`, presubmit scripts. This is the strongest class, because it is executable: if `make verify` calls `hack/verify-*.sh` and that script invokes shellcheck, the gate is not a claim, it is code.
- **Published style guides.** Organisation-level documents with an editorial owner. Quotable and dated-by-commit (§4).
- **`CONTRIBUTING` files and review policy documents.** Weak but real evidence of what reviewers are told to require.
- **Linter configuration.** `.shellcheckrc`, the disabled-lint list in a verify script, the severity threshold in a CI wrapper. This is where **enforcement versus advisory** is actually decided (§5.1) — the config is more honest than the prose.
- **Release and install scripts.** The entrypoint of a product is the shell the product's users actually run.
- **Commit history.** The only dating mechanism available for undated documents.

### 3.2 What is not observable

- **Internal wikis.** The overwhelming majority of internal shell policy lives here and is invisible.
- **Unrecorded practice.** The reviewer who always says "bash, rewrite it in Go" in code review, with no written rule. This is probably the single most common mechanism in the industry and it leaves no artefact at all.
- **Vendor case studies and consultant surveys.** They exist, they are marketing assets, and they have selection and survivorship problems that cannot be corrected from outside. This guide quotes **no** vendor adoption statistics, because none could be traced to a primary methodology.
- **Deleted test suites.** A repository with no tests may have had tests. Absence in a current tree is not absence in history, unless you check history. Where this guide asserts absence, it says so for a specific commit and date, and does not generalise backwards.
- **Numbers in vendor prose about their own products.** The distroless README states its smallest image is "around 2 MiB", "about 50% of the size of `alpine` (~5 MiB), and less than 2% of the size of `debian` (124 MiB)". That is a party reporting its own product's numbers (checked 2026-12-23). It is probably right. It is still a vendor claim, and it is labelled as such where used (§10.2).

### 3.3 Absence of evidence is not evidence of absence

State this plainly, because it is the most important limit in the file: **most of what big companies do with shell is invisible, and the invisible part is where testing would live if it existed.**

The reasoning cuts both ways, and honesty requires both cuts:

- I cannot conclude "bank X does not test its bash" from the absence of a public bats suite at bank X. I can conclude only that **no public artefact of bank X's shell testing was found in this pass**. That is a statement about my search, not about the bank.
- Equally, I cannot conclude "big companies test bash well" from the absence of public evidence of failures. Failures are even less published than practices.

### 3.4 What the sample actually is

Four named organisations dominate the verified material in this guide, and their biases should be read off the list:

| Organisation | What it publishes | Bias it introduces |
|---|---|---|
| **Google** | Shell Style Guide; the Deshell Playbook | Documentation-proud; the playbook is a migration memoir, so it describes what Google *wanted to remove*, not what it kept |
| **GitLab** | Shell scripting standards and style guidelines | Explicit about being mid-journey: its testing section says "This is a work in progress." |
| **Kubernetes** | `hack/verify-shellcheck.sh` and the verify harness | Infrastructure-as-code culture; its gate is unusually visible because the repo *is* the product |
| **Debian / OpenStack** | Debian Policy 10.4; `checkbashisms`; `bashate` | Packaging organisations, where the shell rule exists to protect *other* people's systems, so the rule is about portability, not testing |

Not one of these is a bank. That single sentence is the honest summary of the evidence base.

---

## 4. The Broad Policy — What Published Style Guides Actually Say

### 4.1 Google Shell Style Guide — the threshold and the rewrite rule

Primary source: <https://google.github.io/styleguide/shellguide.html>, fetched and read **23 December 2026**. Underlying file: `shellguide.md` in `google/styleguide`, last commit before this pass **2026-11-03** ("Automated export from internal guides"). The page itself carries no date or version string.

The section that matters for this guide is **"When to use Shell"**. Quoted exactly:

> "Shell should only be used for small utilities or simple wrapper scripts."

> "While shell scripting isn't a development language, it is used for writing various utility scripts throughout Google. This style guide is more a recognition of its use rather than a suggestion that it be used for widespread deployment."

The threshold and the rewrite rule, in the guide's own bullet:

> "If you are writing a script that is more than 100 lines long, or that uses non-straightforward control flow logic, you should rewrite it in a more structured language *now*. Bear in mind that scripts grow. Rewrite your script early to avoid a more time-consuming rewrite at a later date."

And the acceptance test for "is it shell":

> "When assessing the complexity of your code (e.g. to decide whether to switch languages) consider whether the code is easily maintainable by people other than its author."

Also verified, and relevant to §5: the guide's **entire** position on tooling is one sentence, and it is advisory.

> "The [ShellCheck project](https://www.shellcheck.net/) identifies common bugs and warnings for your shell scripts. It is recommended for all scripts, large or small."

The words are **"It is recommended."** Not required. Not enforced. Compare the guide's mandatory register elsewhere — "Bash is the only shell scripting language permitted for executables", "SUID and SGID are *forbidden* on shell scripts", "Maximum line length is 80 characters". Google knows how to write "must". For ShellCheck it wrote "recommended".

### 4.2 The Google Deshell Playbook — the exit, written down

The style guide links to a companion document: `google/deshell`, `playbook.md` (author: Mike Frysinger), fetched **23 December 2026**. This is the most candid primary artefact found in the entire pass, because it is a migration memoir rather than a policy aspiration. Quoted exactly:

> "Shell code in production is a liability."

> "Any code written in shell is a tacit agreement that 'this code is not tested', and any developers updating it most certainly have not performed complete regression/tests."

> "Shell code is inherently untestable, certainly not unit testable ([shUnit] notwithstanding), a security nightmare (being extremely difficult to get right), requires manual evaluation/QA by developers, is impossible to automatically validate ([ShellCheck] notwithstanding)…"

> "Anything over ~100 lines is like playing MK 200cc with a blue shell: it's a question of 'when', not 'if', it will all explode"

The playbook also carries worked migration records with sizes and durations — the closest thing to a quantitative public record of a large organisation's shell surface. All are ChromeOS migrations, per the document:

| Script | Size stated | Target | Duration stated |
|---|---|---|---|
| `crash_sender` | 800-line shell | C++ | ~10 months, ~7 OS releases |
| `dev-install` | 300-line shell | C++ | ~9 months, ~6 OS releases |
| `crosh` | 2000-line shell | Rust | 1.5+ years, ongoing |
| `clobber-state` | 600-line shell | C++ | ~3 months, ~2 OS releases |
| `board_specific_setup.sh` | 2600-line shell | Python | ~6 months |
| `chromeos_startup` | 1300-line shell | C++ | ~3 years, with a few smooth rollbacks |
| `periodic_scheduler` | 100-line shell | C++ | ~1 month |
| `minidiag` | 50-line shell | C++ | (duration not stated) |

Read this table for what it is. It is the strongest single piece of evidence for the thesis: at an organisation that publishes one of the world's best-known shell style guides, the response to a shell script of consequence was **rewrite, over months to years**, not **write a shell test suite**. The playbook's stated requirements for a migration include "Unittest coverage increases" — the tests appear *after* the rewrite, in the target language. ⚠ The durations are the author's own reporting from an internal tracker; they are not independently auditable. The line counts are the author's too.

### 4.3 GitLab — the most explicit "stay away" and the most honest testing section

Primary source: <https://docs.gitlab.com/development/shell_scripting_guide/> (GitLab Docs, page titled "Shell scripting standards and style guidelines"), fetched **23 December 2026**.

The guide opens with a section headed **"Avoid using shell scripts"**, annotated "This is a must-read section." Quoted exactly:

> "Having said all of the above, we recommend staying away from shell scripts as much as possible. A language like Ruby or Python (if required for consistency with codebases that we leverage) is almost always a better choice. The high-level interpreted languages have more readable syntax, and offer much more mature capabilities for unit-testing, linting, and error reporting."

> "Use shell scripts only if there's a strong restriction on project's dependencies size or any other requirements that are more important in a particular case."

The guide splits its obligations into a **"Code style and format"** section and a **"Testing"** section. The asymmetry is the point:

- **Linting** — "We're using the ShellCheck utility in its default configuration to lint our shell scripts." All projects with shell scripts "should use this GitLab CI/CD job", given as a full YAML block running `koalaman/shellcheck-alpine:stable`.
- **Formatting** — shfmt "is recommended", invoked as `shfmt -i 2 -ci -w scripts/**/*.sh`, with a CI job using `mvdan/shfmt:v3.2.0-alpine`.
- **Testing** — the section's entire body is:

> "This is a work in progress."
>
> "It is an ongoing effort to evaluate different tools for the automated testing of shell scripts (like BATS)."

And the review policy ties back to tooling rather than to tests:

> "The code review should be performed according to: ShellCheck Checks list, Google Shell Style Guide, Shfmt formatting caveats"
>
> "However, the recommended course of action is to use the aforementioned tools and address reported offenses. This should eliminate the need for code review."

A detail worth catching: GitLab's links to the Google guide point at `https://google.github.io/styleguide/shell.xml` — the legacy filename — rather than the current `shellguide.html`. Link rot in a published policy is a small thing, but it is the kind of thing that tells you the document is maintained for its *rules* and not for its *references*.

### 4.4 Debian — the packaging gate runs on portability, not testing

Primary source: Debian Policy Manual §10.4 "Scripts", <https://www.debian.org/doc/debian-policy/ch-files.html>, page banner version **v4.7.4.1**, fetched **23 December 2026**. Quoted exactly:

> "All command scripts, including the package maintainer scripts inside the package and used by `dpkg`, should have a `#!` line naming the shell to be used to interpret them."

> "Shell scripts (`sh` and `bash`) other than `init.d` scripts should almost certainly start with `set -e` so that errors are detected."

> "Every script should use `set -e` or check the exit status of *every* command."

> "Scripts may assume that `/bin/sh` implements the POSIX.1-2017 Shell Command Language plus the following additional features not mandated by POSIX.1-2017."

That last sentence is enforced by a linter, not a test: `checkbashisms(1)` from the `devscripts` package. Its man page (Debian testing, `manpages.debian.org`, fetched **23 December 2026**) describes it as a tool that "performs basic checks on `/bin/sh` shell scripts for the possible presence of bashisms", with exit values documented as `1` = a possible bashism detected, `2` = a file skipped, `4` = "No bashisms were detected in a bash script", and flags `--posix`, `--newline` and `--force` for stricter policy conformance. It is "based on one of the checks from the `lintian` system".

Note the direction: Debian's rule is the **opposite** of Google's. Google: bash only, no need to avoid bashisms. Debian: POSIX `sh` if it installs to `/bin/sh`, because your script runs on machines you do not own. Both organisations wrote a style guide. Both enforced it with a static tool. Neither wrote a testing policy. The unanimity is on the *lint* and the disagreement is on the *dialect*. That is the shape of the industry's shell governance.

### 4.5 OpenStack — bashate, a pep8 for bash

Primary source: `opendev.org/openstack/bashate` (`README.rst` as mirrored at `openstack/bashate`), fetched **23 December 2026**. Self-description, quoted:

> "A pep8 equivalent for bash scripts"
>
> "This program attempts to be an automated style checker for bash scripts to fill the same part of code review that pep8 does in most OpenStack projects."

The check list is stylistic and syntactic: `E001` trailing whitespace, `E002` tabs in indent, `E003` indent not a multiple of 4, `E005` no `#!`, `E006` line over 79 columns, `E010`–`E012` control-block structure, `E020` function declaration format — plus an "Obsolete, deprecated or unsafe syntax" group: `E041` `$[`, `E042` "local declaration hides errors", `E043` arithmetic compound return semantics, `E044` `[[` for `=~`. Note what is absent: there is no business assertion anywhere in that list. bashate is a formatting and defect-shape gate.

### 4.6 What the published policy has in common

Across four organisations, fetched independently on the same day:

| Policy artefact | Says "when to leave shell" | Names a size threshold | Mandates a linter in CI | Has a testing section that is substantive |
|---|---|---|---|---|
| Google Shell Style Guide | ✅ ("more than 100 lines … rewrite … *now*") | ✅ 100 lines | ⚠ advisory ("It is recommended") | ❌ none |
| Google Deshell Playbook | ✅ (the whole document) | ✅ "~100 lines" | ⚠ mentions ShellCheck only to say it is insufficient | ⚠ tests appear after rewrite, in the target language |
| GitLab shell standards | ✅ ("stay away … as much as possible") | ❌ none | ✅ "should use this GitLab CI/CD job" | ❌ "a work in progress" |
| Debian Policy §10.4 + `checkbashisms` | ⚠ scope-based (installed to `/bin/sh`) | ❌ none | ✅ packaging gate (`lintian`) | ❌ none |
| OpenStack bashate | ❌ | ⚠ 79 columns (line length, not script length) | ✅ tox env | ❌ none |

Four of four publish a style guide that constrains shell. Three of four have a static check in the merge or packaging path. Zero of four have a substantive shell testing policy. That row — the last one — is the finding, not the exception.
---

## 5. Static Analysis as the Primary Gate

### 5.1 Enforcement versus advisory — the distinction that decides the answer

Two words carry the entire difference between "we test our scripts" being true and false, so define them before looking at the tools.

- **Enforcement.** A change that fails the check **cannot merge**. The failure surfaces in a required status check, a presubmit job, or a packaging gate, and an approver cannot wave it through without changing the check itself. Enforcement is verifiable from outside: you can read the configuration and see a non-zero exit wired to a required gate.
- **Advisory.** The check exists, runs, reports, and can be ignored. It may be a pre-commit hook that a developer can skip, a formatter applied manually, a recommendation in a style guide, or a CI job that is not a required check.

Both are useful. Only one is a control. And the observable pattern in this pass is that the *prose* is advisory and the *script* is enforcing — organisations write "is recommended", then wire a hard gate, and the two statements live in different files.

### 5.2 Kubernetes: a lint gate you can read end to end

The clearest enforcing artefact found in this pass is `hack/verify-shellcheck.sh` in `kubernetes/kubernetes`, fetched **23 December 2026** (`raw.githubusercontent.com/kubernetes/kubernetes/master/hack/verify-shellcheck.sh`).

Verified properties of that file:

| Property | What the file says |
|---|---|
| Purpose | "# This script lints each shell script by `shellcheck`." |
| Authorship/date | "Copyright 2018 The Kubernetes Authors." |
| Tool version | `SHELLCHECK_VERSION="0.9.0"`, pinned to a Docker image by digest (`docker.io/koalaman/shellcheck:v0.9.0@sha256:f35e8987…`) — the version is not "latest", it is a fixed string, so the gate is deterministic |
| Scope | `find . -name "*.sh"` excluding `./_*`, `./.git*`, `./vendor*`, and `./third_party*` **except** `./third_party/forked*`; git-ignored files skipped via `git check-ignore` |
| Exceptions | Three lint codes disabled with reasons in comments: `1090` (non-constant source), `1091` (could not find sourced file — "it fails on lots of path dependent sourcing"), `2230` (`which` vs `command -v`) |
| Invocation | Host shellcheck if the exact version is present, otherwise the pinned Docker image; `--external-sources`; JUnit-report friendly output when `KUBE_JUNIT_REPORT_DIR` is set |
| Outcome | Non-zero exit on any finding; success message is "Congratulations! All shell files are passing lint :-)" |
| Escape hatch | Per-line shellcheck directives are permitted — the script's own failure text says "you can exempt this warning with a comment (if your reviewer is okay with it)" |

The gate is wired into the merge path, and this part is also verifiable rather than asserted:

1. `hack/make-rules/verify.sh` (copyright 2014) discovers checks with the glob `hack/verify-*.sh` and runs them: `kube::util::run-in"$module" run-checks "hack/verify-*.sh" bash`. `verify-shellcheck.sh` matches that glob.
2. `hack/verify-all.sh` states its own role: "This script runs all the verify scripts respectively, so we should run `hack/verify-all.sh` before submit a PR. It is equivalent to `make verify`." It also prints "NOTE: … has been replaced by 'make verify'" and calls the Makefile's `verify` target.
3. That is a **presubmit** gate in the ordinary sense: the documented instruction is to run it before submitting a pull request, and the CI harness runs the same glob.

What the gate is pointed at, measured directly: on **23 December 2026**, `kubernetes/kubernetes` at `master` contained **297 files ending in `.sh`**, of which **280** sit outside `vendor/`, `third_party/` and `_` (GitHub trees API, `truncated: false`). The repo also contained **52 files matching `hack/verify*.sh`** and **zero files ending in `.bats`**.

⚠ **Lead that failed verification.** The brief asked me to confirm `hack/verify-bashisms.sh` alongside the shellcheck script. It is **not there**. `raw.githubusercontent.com/kubernetes/kubernetes/master/hack/verify-bashisms.sh` returns **404**, as do the same path at tags `v1.28.0`, `v1.20.0` and `v1.9.0`; the GitHub commits API for that path returns **0 commits** (checked 23 December 2026). Either the file never existed at that path or it is long gone; a Kubernetes bashisms check is **not verified** and no claim in this guide rests on it. Recorded again in §14 and §15.

### 5.3 The tools, and what each one actually checks

Every tool below was fetched and read on **23 December 2026**.

| Tool | What it is | What it checks | Enforcement form observed |
|---|---|---|---|
| **ShellCheck** (`koalaman/shellcheck`) | Static analyser for shell scripts | Common bugs and pitfalls: unquoted expansions, `local x=$(cmd)` masking exit status, `[[ ]]` misuse, unreachable code, sourced-file problems | Any CI step; pinned version; the Kubernetes verify script above |
| **shfmt** (`mvdan/sh`, `cmd/shfmt`) | "A shell parser, formatter, and interpreter" — `shfmt` formats shell programs | Formatting only (`shfmt -i 2 -ci -d` for check mode) | GitLab CI job; super-linter's shell formatter; `scop/pre-commit-shfmt` |
| **shellharden** (`anordal/shellharden`) | "a tool to semi-automate the rewriting of scripts to ShellCheck conformance, mainly focused on quoting" | Quoting; it can apply the change rather than merely report: "Shellharden can do what Shellcheck can't: Apply the suggested changes." | Manual; `--transform` requires review, so it is rarely a blocking gate |
| **bashate** (`opendev/openstack/bashate`) | "A pep8 equivalent for bash scripts" | Style and obsolete-syntax classes (§4.5) | OpenStack tox env `bashate` |
| **checkbashisms** (`devscripts`) | POSIX-`sh` compliance checker for `/bin/sh` scripts | Bashisms; used by `lintian` | Debian packaging gate |
| **super-linter** (now `super-linter/super-linter`) | Aggregate bundling of many language linters | For **Shell**: ShellCheck plus an `executable bit check`; formatter **shfmt** | GitHub Actions or any OCI runtime |

### 5.4 The aggregate linter, and a small finding about its home

The brief pointed at `github/super-linter`. That is now a **fork stub**. Its README, fetched **23 December 2026**, reads in full:

> "# GitHub Super-linter fork"
>
> "This repository is a fork of [Super-linter][upstream]."
>
> "Direct all pull requests and issues to the upstream repository."
>
> "This fork might not be current."

The upstream is `super-linter/super-linter`. Its README's supported-tool table has one relevant row — **Shell** — listing ShellCheck and `executable bit check` as linters and shfmt as formatter. Its configuration surface confirms the enforcement shape: `VALIDATE_SHELL_SHFMT` defaults to `true`, `BASH_SEVERITY` defaults to "Shellcheck default severity" and accepts `error`, `warning`, `info`, `style` in descending severity, `BASH_FILE_NAME` defaults to `.shellcheckrc`, and `BASH_EXEC_IGNORE_LIBRARIES` exists because the executable-bit check otherwise fires on library files with no shebang. The severity knob is the advisory/enforcement dial in a single variable: raise it to `style` and the gate becomes draconian; lower it to `error` and it becomes mostly advisory while still showing green.

The stub finding matters for anyone citing this project: a guide that cites "github/super-linter" in 2026 is citing a redirect.

### 5.5 pre-commit hooks: enforcement that a developer can walk past

The pre-commit framework's shell hooks are the most common way these checks reach a developer's machine. Verified on **23 December 2026**:

- `shellcheck-py/shellcheck-py` — "A python wrapper to provide a pip-installable shellcheck binary"; README shows the hook block verbatim: repo `https://github.com/shellcheck-py/shellcheck-py`, hook id `shellcheck` (rev shown as `v0.12.0.1`).
- `pre-commit/pre-commit-hooks` — ships `check-executables-have-shebangs` and `check-shebang-scripts-are-executable`, plus general file hygiene (`trailing-whitespace`, `check-yaml`, `check-added-large-files` default 500 kB). Note what it **does not** ship: ShellCheck. The lint is a separate repo.
- `shfmt` — the `mvdan/sh` README's own references list `scop/pre-commit-shfmt` as the pre-commit route.
- GitHub Actions route: `ludeeus/action-shellcheck` — "GitHub action for ShellCheck", with `SHELLCHECK_OPTS` pass-through, `severity`, `ignore_paths`, `ignore_names`, `scandir`, `additional_files`, `format`, and a `version` input (example pins `v0.9.0`). Its README's sample workflow triggers on `push` to `master`.

Now the honest grading. A **pre-commit hook is advisory in the strict sense**, because `git commit --no-verify` exists and every engineer knows it does. A pre-commit hook becomes enforcement only in one of two ways: when the same check runs again in CI as a required status, or when the org uses a hosted service that runs the hooks server-side. The frequent configuration — hook locally, nothing in CI — is the "we lint our scripts" that an auditor should read as "we suggest linting to ourselves".

### 5.6 What the gate does not cover — the arithmetic of the claim

Take the strongest case in the public record, the Kubernetes shellcheck gate, and ask what it proves:

| The gate proves | The gate does not prove |
|---|---|
| The text parses and does not match 100+ known bug patterns | That the script behaves correctly |
| The text uses quoting the way a careful engineer would | That the argument parser rejects `--date` when `--date=` was meant |
| The text does not use features known to be non-portable (if `-s`/dialect is set) | That the script is POSIX-`sh` clean, unless run with the POSIX dialect |
| A human reviewed the exceptions, because disabling a lint is a visible diff | That the cut-off comparison uses the right calendar (§13) |
| The lint is deterministic and pinned | That a *new* class of bug — one ShellCheck has no rule for — cannot ship |

ShellCheck's own project describes its job as identifying "common bugs and warnings". That word *common* is doing a lot of work. A control that catches the common defect classes is genuinely valuable — most shell defects are common defects, which is exactly why the tool exists. But the claim "we test our scripts", if it means Q1 from §2.3, is not satisfied by it.

---

## 6. What Is Actually Tested in Large Repositories

### 6.1 The testable unit when the script is glue

When a shell script survives the policy of §4 (it is under 100 lines and mostly calling other utilities), what *is* there to test? The residue, in practice:

1. **Argument parsing.** Does `usage` fire on no arguments? Does an unknown flag exit non-zero rather than silently proceeding? Does a default apply when a flag is omitted? This is the cheapest thing in the script to make wrong and the cheapest to test — and also the thing a linter never looks at, because `getopts` handling is syntactically perfect even when the flags are wired to the wrong variables.
2. **Exit codes.** The interface a caller actually consumes. A script that does the right thing and exits `1` breaks a pipeline; a script that does nothing and exits `0` is the more dangerous failure (§13.4). Note that the *common* shell bug here — a final command whose status masks an earlier failure, a `local x=$(cmd)`, a pipeline that hides the failure of an earlier stage — is exactly what ShellCheck's SC2155 and shellcheck's pipeline diagnostics target, which is why the lint gate is not useless: it covers the *static* half of exit-code correctness.
3. **Generated config.** Many glue scripts emit a file: an env file, a YAML fragment, a properties file, a rendered template. This is a pure function of inputs and a golden-file test on it is genuinely valuable and genuinely cheap.
4. **Idempotency on rerun.** The property that a script run twice leaves the same state. This is the highest-value shell test in a banking context, because reruns are normal (a job fails, the operator reruns) and double-application is the classic incident. A linter has no concept of "second run".
5. **The zero-element case.** A glob that matches nothing, a file with zero records, an empty queue. Shell's failure mode here is quiet: the glob stays literal, `wc -l` prints `0`, the loop body never runs, the script exits `0`.

### 6.2 What a test cannot see in a script that only orchestrates

This is the limit that explains why even a *good* shell test suite is not an adequate control at scale.

- **The callee's semantics.** If the script calls `aws s3 cp`, `sqlplus @file`, a vendor batch scheduler or a settlement engine, the test can fake the call but cannot test whether that callee does what the script's author believed. The interesting defects live in that belief.
- **The environment the callee needs.** Business calendars, cut-off tables, ledgers, control totals and counterparty specs are not in the repository, so they cannot be in the fixture. A test that hard-codes the fixture has *blessed* the author's understanding rather than checked it.
- **Ordering and concurrency across scripts.** The estate's real risk is two scripts touching the same file, a cron ordering assumption, a lock that is not held across the whole operation. Per-script unit tests are structurally blind to this.
- **What the script is permitted to do.** Tests assert behaviour; they do not assert entitlement. Whether this script should be able to delete from that table is a policy question, not a test question — which is why §9 and §13 lean on ownership and controls rather than on assertions.
- **The absence of failure.** A test that runs the happy path on a synthetic fixture will never discover that the upstream file format changed three weeks ago.

Put bluntly: **a test of an orchestrator tests the orchestrator's bookkeeping, not the business outcome.** Organisations that understood this early moved the outcome logic out of shell (§8.4). Organisations that did not tend to have well-tested argument parsers and untested settlements.

### 6.3 The observable test-ish artefacts in large repositories

What does the public record actually contain, in the three populations of §2.1?

| Artefact class | Seen in this pass | Read it as |
|---|---|---|
| `hack/verify-*.sh` scripts that assert a property of the tree (lint, formatting, codegen freshness) | Kubernetes: **52** such scripts at `master`, 23 December 2026 | Gates. Counts as enforcement, not as shell testing |
| Shell test suites under `test/` in the shell-is-the-product projects | `nvm-sh/nvm` (§11.2) | Product tests. Real, large, and evidence *for* the counter-case |
| System/integration test suites invoking a built binary, with bash as the harness language | `containers/toolbox` `test/system`, 27 entries, `.bats` files (GitHub contents API, 23 December 2026) | Integration tests at the container/system boundary (§10.3), not unit tests of the shell |
| `.bats` files in a large platform monorepo | **Zero** in `kubernetes/kubernetes` at `master` | Consistent with the thesis; one repo is one data point |
| A published policy naming BATS as the standard | **None found.** GitLab names BATS only as "an ongoing effort to evaluate" | ⚠ The strongest public statement found is explicitly prospective |
| bats-core's own "Projects Using Bats" wiki list (page edited 24 May 2024, fetched 23 December 2026) | A long list of open-source projects, predominantly small CLI tools, shell libraries and Ruby-ecosystem tools | The bats ecosystem is real and its centre of gravity is small projects and tooling, not enterprise estates |

### 6.4 The honest reading of that table

The observable pattern is that **large repositories carry gates and boundary tests, and small-to-medium repositories carry shell unit suites**. There are two plausible explanations and this guide does not decide between them:

- **Explanatory reading A (favours the thesis):** at scale, shell is deliberately shrunk, so there is nothing left to unit test; what remains is checked statically and exercised at the boundary.
- **Explanatory reading B (favours the counter-case):** large repositories are polyglot, and their test tooling is chosen for the dominant language; a bash suite may exist under a different name, or the shell may be a thin veneer over a tested binary. In that reading, the tests exist and are simply not *shell* tests.

Both readings are consistent with the same artefacts. That is why §11 exists, and why §15 lists this as unresolved.

---

## 7. The Test Harness in Practice

### 7.1 Where a shell suite lives in a monorepo

From the artefacts examined, a shell suite lives in one of four places, and the choice is diagnostic:

1. **Beside the script** — `deploy.sh` and `deploy_test.bats` in the same directory. The advantage is ownership locality: the diff that changes the script can change the test. The disadvantage is discoverability and the tendency for the test to drift into being a copy of the script's assumptions.
2. **A shared `test/` tree** mirroring `scripts/` — conventional, requires a runner that knows the mapping.
3. **A separate "automation" repository** — common in banks, and the worst of the four: the test and the script have different review paths, different CI, and different owners. When the automation repo is archived, the scripts lose their tests without anyone noticing.
4. **Inside the lint harness as another `verify-*.sh`** — worth naming because it is what Kubernetes does: an assertion about the tree, expressed as a script in the verify glob. This is where a shell check *looks* like a test and is actually a gate.

Invocation is nearly always one of: `tox -e <env>` (OpenStack's `envlist = bashate`), a `Makefile` target, a CI job step calling `bin/bats <dir>`, or `npm test` where the project's tooling is JS-centric (nvm). Verified invocation examples: OpenStack devstack's tox command runs `bashate -v -iE006 -eE005,E042` over files matched by `*.sh`, `*rc`, `functions*`, `*/inc/*`, `*/lib/*`; bats-core's own README documents `bin/bats --tap test`; nvm's README documents `npm test`, `npm run test/fast`, `npm run test/slow`.

### 7.2 What it costs in CI minutes — and why I will not quote a number

⚠ **No verified figure.** I looked for a published CI-minute cost for a shell test suite and found none: no public telemetry, no vendor benchmark with a reproducible method. Any number offered here would be invented, so none is offered.

What can be said without inventing anything, from the mechanics visible in the artefacts:

- The **lint** gate is cheap in wall-clock terms relative to a compiled-language build, but it is not free: the Kubernetes script deliberately prefers a host binary of the exact pinned version and falls back to pulling a Docker image by digest. That fallback is a network pull in CI, and the script's own comments show the author cared about it enough to short-circuit it.
- The **verify** harness the shellcheck script lives in is a glob over dozens of checks (`52` scripts matching `hack/verify*.sh` at the measured commit). Its cost is the sum of its siblings, not the lint alone, and it includes exclude patterns for checks that "run in a separate job" — an explicit acknowledgement, in the file, that the total is too expensive to run in one lane.
- A **shell test suite that boots containers or systemd** — the `containers/toolbox` shape — is a different order of cost again, because each test needs a built image and a runtime. This is precisely why such suites are integration suites at the boundary rather than per-script units.

The structural point stands without a number: **a lint gate scales sub-linearly with the estate's hazard, and a behavioural shell suite scales linearly with the number of integration environments you can afford to boot.** That asymmetry, not any particular minute count, is why the industry settled where it settled.

### 7.3 How the suite degrades once the original author leaves

This is the mechanism that turns a shell suite into an artefact nobody can defend, and it is described identically in the migration literature and in ordinary experience:

- **The fixtures stop matching reality.** Shell fixtures are almost always literal files or literal expected outputs. The author knew why the fixture had that date in it. The successor copies it. Two years later the fixture asserts a behaviour that the business no longer has, and the suite is "green" against a world that has changed.
- **The tests document intent that has expired.** `# why: because the FX file has 3 header rows` — true when written, silently false after a vendor upgrade, and now the test *enforces* the wrong assumption.
- **The failures cost more than the fixes.** Once a suite is flaky (timing, locales, `date`, temp paths), the team learns to skip it. The Google playbook's own language for why this happens is unusually direct: "Bus factor" is defined in its references, and the playbook's migration patterns exist to move code *out* of the situation where only one person can maintain it.
- **Nobody can say what the suite was for.** This is the terminal state. A test suite whose purpose cannot be stated by the current owner is worse than no suite, because it consumes CI time and gives false assurance — the exact recipe §11.2 warns about.

The observable remedy at scale is **not** "write better shell tests". It is the pattern in §8: reduce the number of shell scripts so that the number of suites stays inside the number of people who understand them.

### 7.4 The harness nobody blogs about: the assertions that live in the pipeline

One form of testing is easy to miss because it is not in a test framework: **the deploy pipeline asserting the effect of the script**. The check happens in the next pipeline stage — a service health probe, a file-presence check, a row count in a warehouse, a subsequent stage's precondition. This is genuine verification of the script's effect, it survives the author leaving (because the pipeline is the product), and it is invisible in any discussion of "shell test suites".

Its limit is equally important: the feedback arrives **after** the change has been deployed, so it verifies the runtime, not the change. It is a detection control, not a prevention control. In a bank, that distinction determines whether the incident is a change failure or an outage.

---

## 8. Scale Mechanics — Five Subtractive Controls

The heart of the thesis is that the mechanisms which make shell testing feasible at scale are **subtractive**. They do not verify more; they leave less to verify. Each one below is named, described as a control, and given its observable evidence and its cost.

### 8.1 Generated scripts

**The mechanism.** Instead of hand-maintaining a script per target, a generator emits the scripts from a template plus structured data. The generated artefact is disposable, regenerated on every build, and marked "DO NOT EDIT".

**Why it is subtractive.** The hand-written surface collapses to one generator plus a data file. The number of artefacts a reviewer must reason about stops growing with the number of targets. The repository's real source of truth is structured data (a language whose tests exist and are cheap), not shell.

**Observable evidence.** Kubernetes' verify harness distinguishes "verify" scripts from "update" scripts — `hack/verify-gofmt.sh` says "Run `hack/update-gofmt.sh` to actually format sources", and `hack/make-rules/verify.sh` includes a `missing-target-checks` call, i.e. the harness checks that the verify/update pairs exist. The generated-not-edited discipline is visible in that convention.

**Cost.** The generator becomes critical infrastructure with its own ownership problem. A bug in the template now ships to every target at once — a blast radius the per-script world did not have.

### 8.2 Shared function libraries

**The mechanism.** Common shell logic — logging, retry, argument validation, "fail with a message" — moves into a sourced library that many scripts include, rather than being copied into each.

**Why it is subtractive.** Testing a library once is cheaper than testing the same logic in forty scripts, and the library is small enough to be testable at all. It reduces the number of *distinct* code paths in the estate even though the number of files may not fall.

**Observable evidence.** Debian's `checkbashisms` and Policy §10.4 exist precisely because shared shell code must be portable for everyone who sources it; bashate's `E042` targets `local` declarations that "hide errors" — a library-grade defect class, since it misfires for every consumer. The Kubernetes `verify-shellcheck.sh` disables SC1091 because "it fails on lots of path dependent sourcing" — a direct artefact of a large estate sourcing shared libraries by relative path.

**Cost.** Libraries create version skew and accidental coupling: every consumer inherits the library's bugs and its dialect choices. A shared library with an unstated interface is a worse problem than forty copies of a clear script.

### 8.3 Shell linting as presubmit

**The mechanism.** The gate of §5.3, run on every change, as a required check.

**Why it is subtractive.** It prevents the *growth* of the defect-prone classes. Every defect pattern it catches is a class of code that never enters the tree, so the size of the "needs testing" set stops growing. Enforcement mechanically caps one axis of the estate: the axis of *known, statically-expressible* defects.

**Observable evidence.** `hack/verify-shellcheck.sh` (§5.2), GitLab's mandatory CI job example (§4.3), Debian's `checkbashisms` in the packaging gate (§4.4), OpenStack's bashate tox env (§4.5), super-linter's `VALIDATE_SHELL_SHFMT` default of `true` (§5.4).

**Cost.** Lint gates do two things that damage teams if unmanaged: they generate "make the linter happy" diffs that are reviewed as trivia and hide the one semantic change in the noise, and they push authors to suppress codes rather than fix causes. The Kubernetes script's own failure text anticipates the second problem and asks for reviewer consent; that is the right instinct and it depends entirely on reviewers having time.

### 8.4 Moving hot paths to Go/Python

**The mechanism.** The script that is called often, or that must be correct, or that holds logic, is rewritten in a compiled or high-level language.

**Why it is subtractive.** The hot path leaves the shell population entirely. Its tests are now written in the language's test framework, run by the language's CI with the language's coverage tooling, owned by the language's team. The shell surface shrinks by one script *and by every defect class that script attracted*.

**Observable evidence.** The Deshell Playbook's worked migration table (§4.2) — eleven migrations listed, sizes from 50 to 2600 lines, targets C++, Rust and Python, durations from about a month to three years, plus a list of five in progress. The playbook's stated requirement "Unittest coverage increases" is the tell: the point of the migration is not the rewrite, it is that the code finally acquires tests it can never have in shell.

**Cost.** Time. The table is the honest evidence here: 1.5+ years for a 2000-line script, ~3 years for a 1300-line one. A rewrite strategy is a multi-year commitment that must survive reorganisation, and the playbook explicitly notes that timelines "leave the time table up to the maintaining teams".

### 8.5 The "keep it under N lines" rule

**The mechanism.** A published threshold above which the language changes.

**Why it is subtractive.** It is the *trigger* for §8.4 at the smallest visible scale. A 100-line ceiling caps the amount of logic any shell script may contain, which bounds the size of the test a script *could* need, which keeps the whole question of shell testing small enough to be answered by a linter plus a handful of assertions.

**Observable evidence.** Google Shell Style Guide: "more than 100 lines long … rewrite it in a more structured language *now*", and the Deshell Playbook's "Anything over ~100 lines is like playing MK 200cc with a blue shell". Note that the threshold is *not* universal: GitLab's guide names no size limit at all (§4.6); Debian's limit is scope-based (which shell can this path assume), not length; bashate's 79 is a *line-length* rule, not a *script-length* rule. ⚠ I found no public artefact showing a size rule being *enforced mechanically* — no CI job that fails on a 101-line script. The 100-line rule is a review norm, and review norms are advisory in the sense of §5.1.

**Cost.** A length rule measures the wrong thing at the margin (a 95-line script with a nested `if`/`case` maze is worse than a 130-line linear one), and a hard enforcement of length invites gaming: extracting functions into a second file does not reduce the shell surface, it hides it.

### 8.6 The five as one sentence

Each of these controls does the same thing in a different place: **it reduces the set of things that would otherwise need shell tests.** Generated scripts remove the hand-written surface; libraries remove duplication; the lint gate caps the defect classes; the rewrite removes whole scripts; the size rule forces the rewrite early. None of them is a testing mechanism. Together they explain why the estate can be defended by a linter plus a thin residue of assertions.
---

## 9. Ownership — An Unowned Script Is a Root Script

### 9.1 Who owns a shell script

Ask a repository who owns a script and the answer comes from one of four places, in decreasing order of reliability:

1. **`CODEOWNERS`** — a path-to-team mapping that the hosting platform can enforce as a required reviewer. Enforceable, visible, auditable: the strongest public artefact of ownership.
2. **A directory README naming a team** — advisory, rots silently when teams reorganise.
3. **A marker comment naming a person, or a commit-author convention** — a trace, not an assignment. Google's style guide devotes a section to such markers, requiring the marker "in all caps, followed by the name, e-mail address, or other identifier of the person with the best context about the problem referenced." That is a *pointer to a person who once knew*, which is a different thing from an accountable owner.
4. **Nothing.** Which is the most common answer in the estate population of §2.1, and which is the failure this section is about.

### 9.2 Why an unowned shell script is a root script

Not "is like" — *is*. The shell script in a mature bank estate is the artefact that runs as the service account, holds the credentials or can read them, has network reach the application does not, and is executed by a scheduler that nobody watches. The properties that make it useful are the properties that make it dangerous:

- **It runs with whatever privileges the invoker had.** There is no capability boundary inside a shell script. If the scheduler runs as a privileged account, the script has that account's ability.
- **It has no dependency declaration.** A Python service declares its imports and they are installed in an image. A shell script declares nothing: its dependencies are whatever happens to be on the host, at whatever version. A change on the host changes the script's behaviour with no diff anywhere (§10.1).
- **Its failure mode is often silence.** `set -e` is not universal (Debian Policy §10.4 says scripts "should almost certainly" use it — the word "almost" is doing real work for `init.d`-style scripts that must tolerate failure); a pipeline without `pipefail` hides the exit status of the first stage.
- **Its blast radius is scoped by the filesystem, not by a manifest.** Whatever the account can `rm`, the script can `rm`.

An unowned script with those properties is not a code-quality debt. It is an uncontrolled privileged automation whose only barrier to change is that nobody knows what it does. In an audit, "who approved this change to this script?" has an answer only if the script has an owner — otherwise the answer is "git history shows a service account committed it".

### 9.3 What happens at handover

The degradation path is observable in the artefacts discussed in §7.3 and can be stated as a sequence:

1. **Author leaves with the context.** The script continues; the *reason* for each branch stops being available.
2. **Change pressure vs. control pressure diverge.** A cut-off changes, so somebody edits the comparison. Nothing in the process tells them what the script was protecting (§13).
3. **Tests rot or are deleted.** A failing test whose purpose is unclear gets "fixed" by updating the expectation, or deleted. Deleting a test is a smaller diff than reading it.
4. **Ownership is reassigned by directory, not by knowledge.** The team inherits a folder. The folder contains no record of which script is load-bearing.
5. **The script becomes folklore.** It is now known only as "don't touch the 3am one". That sentence is the terminal state of §7.3 and a textbook operational-risk finding.

### 9.4 The mechanism that actually survives: ownership attached to the gate

The one ownership convention visible in these artefacts that scales is the one attached to the *check*, not to the file:

- In `hack/verify-shellcheck.sh`, the escape hatch is a **per-line directive with a reviewer condition** — "you can exempt this warning with a comment (if your reviewer is okay with it)". That encodes ownership in the exception: a person must be able to say yes.
- `CODEOWNERS` works because it makes the owner a required approver. Its weakness is that it assigns by path — an ownership claim about *location*, not about *function*.
- The style guide's "easily maintainable by people other than its author" (Google, quoted in §4.1) is the only ownership-adjacent *test* found in a policy document, and it is a question for a human reviewer, not an assertion a machine can check. This is worth noticing: the published policy's own criterion for whether shell is acceptable is not "does it have tests" but **"can a stranger maintain it"**. That is §7.3's failure mode, anticipated as the selection criterion.

---

## 10. The Container Era

### 10.1 What containers did to the shell population

Containerisation changed the shell population in three ways, and each one is a subtraction:

1. **The golden-image script died.** Where a VM was built by a shell script that installed packages, configured users, set sysctls and wrote config files, a container image is now declared (Dockerfile or build rule) and built from a pinned base. The script's *installation* role — the part that most needed to be idempotent and was therefore the part most worth testing — moved into a declarative build that is reproducible by construction.
2. **Host-version drift stopped mattering for the packaged parts.** A container's shell dependencies are in the image (§9.2's "no dependency declaration" problem, partially solved). The remaining shell is not what the environment provides, it is what the image provides.
3. **What was left is the entrypoint.** One short wrapper that renders a config from environment variables, waits for a dependency, then `exec`s the real program. That is a wrapper in exactly the sense Google's guide permits ("small utilities or simple wrapper scripts"), and it is where the surviving shell now lives.

### 10.2 Distroless: the shell removed at the base

Primary source: `GoogleContainerTools/distroless`, README, fetched **23 December 2026**. Quoted exactly:

> "\"Distroless\" images contain only your application and its runtime dependencies. They do not contain package managers, shells or any other programs you would expect to find in a standard Linux distribution."

> "Note that distroless images by default do not contain a shell. That means the Dockerfile `ENTRYPOINT` command, when defined, must be specified in `vector` form, to avoid the container runtime prefixing with a shell."

The README's own contrast pair is `ENTRYPOINT ["myapp"]` (works) versus `ENTRYPOINT "myapp"` (does not). It also notes that `ldd` "is not installed in the base image as it's a shell script", and that `:debug` tags "provide a busybox shell to enter" for diagnosis.

Vendor-stated size figures, same page (labelled as the project's own numbers, not independently verified): smallest image `gcr.io/distroless/static-debian13` "is around 2 MiB", "about 50% of the size of `alpine` (~5 MiB), and less than 2% of the size of `debian` (124 MiB)". The project also lists adopters, among them Kubernetes "since v1.15".

**What the no-shell principle does to the shell-testing question.** It removes the shell from the runtime, which means:

- The entrypoint script can no longer be *tested inside the image* by shell-based tooling, because the tooling's shell is absent. Any shell test of the wrapper must run in the build context or in a debug image, i.e. at a different boundary from the one that ships.
- A string-form `ENTRYPOINT` fails at run time, not at build time, unless something checks the image. The check that catches it is not a shell test — it is an image-level check (a lint on the Dockerfile, or a container structure test).
- The wrapper's job shrinks further: without a shell available, anything that would have been "run a shell command to fix up the config" must be done by the application itself. Then there is no shell left to test.

### 10.3 The tests that moved to the container boundary

The observable shift, consistent with the artefacts in §6.3 and §7.2:

| Before | After |
|---|---|
| Test the image-build script's idempotency | Rebuild the image from a pinned base; reproducibility replaces idempotency as the property under test |
| Test the config-rendering script's output | Start the container with env vars; probe the service; the container *is* the fixture |
| Test the shell that installed the package | Assert the image contents (a scan, a manifest check) — an image-level check, not a shell test |
| Unit-test the wrapper's argument parsing | The wrapper is now an entrypoint; there are no arguments to parse, only env vars to read. The test becomes a smoke start |

The `containers/toolbox` `test/system` suite (27 entries, `.bats` files, checked 23 December 2026) is a clean instance of the shape: bash and bats are the **harness language** wrapped around a real binary running in a real container. That is a boundary test. It says nothing about whether the project's shell code is unit-tested, and everything about where shell-tooling effort goes at the container boundary.

### 10.4 The counter-observation

Containers did not eliminate shell, they **concentrated** it. A Kubernetes cluster is arguably the largest shell-driven system ever built by humans, and the shell is in the CI/bootstrap/lifecycle layer — which is why `kubernetes/kubernetes` has 297 `.sh` files and 52 verify gates (§5.2) even while its *runtime* containers have no shell. The correct statement is: **containerisation moved shell from inside the runtime to the pipeline, and moved the tests to the boundary where the pipeline meets the runtime.** It did not reduce the total shell in the platform population. That is a genuine partial rebuttal and it belongs in §11.

---

## 11. The Honest Counter-Case

The thesis gets the strongest possible hearing here. Four arguments, each stated as well as I can state it, followed by what would settle each.

### 11.1 Argument: maybe large organisations test bash well, and it is simply not public

The weakest point in the thesis's evidence is not the artefacts, it is the sample (§3.4): five software-native organisations, none of them a bank. Meanwhile, the organisations with the most shell — the ones whose whole operating model runs on scripts, schedulers and file drops — publish the least. A bank with a mature, internally documented shell testing standard would be **invisible**, and there is no reason it cannot exist. Absence of evidence is not evidence of absence, and my search was a public-web search, not an audit.

**What would settle it.** One internal artefact, published or leaked with provenance: a bank's, insurer's or telco's shell testing standard with a CI configuration showing a behavioural suite as a required check. Or a survey with a disclosed sampling method. Neither was found (see §15).

### 11.2 Argument: linters are being mistaken for tests, by me as much as by anyone

I asserted that organisations conflate the two. The counter is that this reading is uncharitable, and that the conflation may be mine. A reviewer at an organisation with `verify-shellcheck.sh` in a required presubmit job might say, correctly: *"I never claimed that was a test. I said our shell is linted and reviewed, and our bash is small enough to read. The 'shell testing' question is one you brought."* That reading is entirely consistent with the artefacts — and it would mean the industry is not confused, only that the *literature* (including the literature this guide is arguing with) keeps answering using the wrong word.

**What would settle it.** Look at what the organisations themselves say next to their gates. Where found, they say "lint", not "test": GitLab's testing section says "a work in progress" (§4.3) and the Kubernetes harness is named `verify`, not `test`. The naming in the artefacts actually supports the counter-case: the industry calls its gate a gate.

### 11.3 Argument: shell suites are terrible because nobody owns them, not because shell is untestable

The strongest technical form of the counter-case. Bash *is* unit-testable — Bats exists, is maintained (the `bats-core` README documents the fork lineage: forked **19 September 2017** from `sstephenson/bats` at commit `0360811`; the original "archived by the owner and is now read-only" as of **29 April 2021**; TAP-compliant, `bin/bats --tap test`) — and the suite at nvm (§11.4) demonstrates that a large bash test suite is practical in the real world. If shell suites are rare at scale, that might be an **ownership** effect (§9) and a **tooling-culture** effect, not a property of shell.

Note that the rival primary source disagrees with this argument *in strong terms*: the Deshell Playbook says shell code is "inherently untestable, certainly not unit testable ([shUnit] notwithstanding)". But that is one organisation's position in a migration document — a document whose rhetorical purpose is to justify a rewrite. It would be credulous to take it as a neutral engineering assessment, and honest to say so.

**What would settle it.** Evidence that shell suites fail at scale *because* of churn or ownership rather than because of shell: e.g. a public repository with a large, maintained `.bats` suite and active maintenance over years. §6.3's wiki list shows a real ecosystem, but predominantly small projects. No large-estate longitudinal case was found.

### 11.4 Argument: the counter-example is not marginal — some products *are* bash

This is the strongest empirical rebuttal available, and it must be stated plainly.

**`nvm-sh/nvm`** is a bash program whose product is shell. Its README, fetched **23 December 2026**, divides its own test suite in two:

> "Tests are written in [Urchin]. Install Urchin (and other dependencies) like so: `npm install`"
>
> "There are slow tests and fast tests. The slow tests do things like install node and check that the right versions are used. The fast tests fake this to test things like aliases and uninstalling."
>
> "`npm run test/fast` … `npm run test/slow` … `npm test`"

Verified by listing the repository: `test/` contains `common.sh`, `fast/`, `slow/`, `fixtures/`, `mocks/`, `sourcing/`, `install_script/`, `installation_node/`, `installation_iojs/`, `xenial/`; the `test/fast` directory alone contains **54 entries** (GitHub contents API, 23 December 2026). The project is a widely used, long-lived bash codebase with a real suite and a fast/slow split that is more sophisticated than most shell test setups anywhere.

Second, smaller instance: `containers/toolbox` `test/system` (27 table entries, `.bats` files) — a Go program whose system tests are bats.

**Why this is a rebuttal and why it is bounded.** It is a rebuttal because it disproves the absolute claim "bash cannot be tested". It is bounded because of *what is being tested*: at nvm, **the shell is the product**, so testing the shell is product testing — the same category as any language's unit tests. At banks and platforms, the shell is *glue around something else*, and it is that glue whose testability is in question. A bank cannot test its way out of a 600-line settlement wrapper by pointing at nvm, because nvm's suite tests a version manager's stated behaviour, not a settlement calendar.

Still, the honest conclusion is uncomfortable for the thesis: **where an organisation decides that shell is the product, it does test shell, and it tests it well.** The thesis is about the other case — and in the other case, subtraction.

### 11.5 The version of the counter-case that would actually defeat the thesis

To be precise about what would change my mind: a public artefact showing a **non-shell-product** organisation (a bank, a platform team, a SaaS vendor's delivery pipeline) maintaining a **behavioural test suite for glue scripts** as a **required gate**, with evidence of survival over years. Nothing of that shape was found. What *was* found: gates everywhere, testing sections that say "work in progress", and test suites concentrated where shell is the product.

---

## 12. What the Observable Artefacts Actually Support

### 12.1 The claim-versus-artefact table

This is the table to read if you read only one. Right-hand column is the strict answer: what a public artefact of that type can and cannot prove.

| Claim made by an organisation (or by its advocates) | Artefact that would support it | What this pass found | What the artefact **can** prove | What it **cannot** prove |
|---|---|---|---|---|
| "We test our shell scripts" | A `.bats`/shunit suite in the repo + a CI job running it as a required check | No large-estate instance found; GitLab's testing section says "a work in progress" | That tests exist and are wired | That they cover the behaviour that matters, or survive ownership change |
| "All our shell is linted" | A verify script or CI job invoking ShellCheck; a pinned version | ✅ Kubernetes `hack/verify-shellcheck.sh`; GitLab CI job; super-linter shell row | That lint runs on every change and blocks on findings | That any behaviour is verified (see §5.6) |
| "We don't let shell grow" | A published threshold; a rewrite instruction | ✅ Google "more than 100 lines … rewrite … *now*"; Deshell Playbook "~100 lines" | That the org has a stated norm for when to leave shell | That the norm is enforced by a machine — no mechanical size check was observed |
| "We keep shell small" | Migration records, generated scripts, shared libraries | ✅ Deshell migration table (11 migrations, 50–2600 lines, months to years) | That at least one org spent years shrinking shell and could measure it | Current internal size of the estate; whether the policy is still live |
| "Our shell is POSIX-portable" | A dialect rule + a dialect linter in the gate | ✅ Debian Policy §10.4 + `checkbashisms`; ✅ OpenStack bashate | That portability is a packaging requirement, mechanically checked | Anything about behaviour |
| "We have no shell scripts" | Absence in a tree | ✅ Kubernetes runtime containers are distroless (project's own adopter list) while the repo carries 297 `.sh` files | That the *runtime* image has no shell | That the organisation has no shell — the platform layer is full of it (§10.4) |
| "Shell is untestable, rewrite it" | A migration document from a real org | ✅ Deshell Playbook, verbatim (§4.2) | That this is one serious org's stated engineering position | That the position is correct — it is an advocacy document for a rewrite programme |
| "Everyone is adopting bats / shell testing" | ⚠ Nothing traceable | ❌ No verifiable primary source; **no adoption statistics are cited in this guide** | — | — |
| "Banks are moving to shell test automation" | ⚠ Nothing traceable | ❌ Not found; no bank artefact found at all | — | — |

### 12.2 Three readings of that table, ranked by how much the evidence supports them

1. **Well supported.** Large software organisations lint their shell hard, on their own terms, and have a published norm about when shell stops being acceptable. Unanimous across the four policies examined.
2. **Moderately supported.** Their shell test suites, where they exist, are thin and boundary-shaped, and the largest repositories show gates rather than suites. Supported by Kubernetes (0 `.bats`, 52 verify scripts), by GitLab's "work in progress", and by the shape of bats usage in the wild.
3. **Not supported either way.** Whether *banks* test shell. No artefact. The thesis in §1.2 is written about the observable population, and it is honest to say the bank population is simply dark.

### 12.3 A note on the direction of inference

One inference the table does support, and it is worth stating because it is the practical lesson: **the absence of a shell test suite has not, in the observable record, prevented these organisations from operating enormous shell estates safely.** Kubernetes ships with 297 scripts and no bats suite and is not known as a shell-defect disaster area — because of owned code review, a deterministic lint gate, pinned versions, and a rewrite policy that keeps new logic out of shell.

The converse inference is the one nobody can make: we cannot measure the incidents that *did* happen because of the thinness of the shell testing. Those are not published. A bank's operational-risk history is precisely the thing that is invisible, and it is where the real cost of "lint instead of test" would show up. This is the strongest reason a bank should not copy the hyperscaler pattern wholesale: the hyperscaler's pattern is tuned for a population that includes rewrites, and a bank's estate population (§2.1) is the one population where rewrites do not happen.
---

## 13. A Cymbal Bank Worked Example — The Cut-Off That Passed Lint

*Cymbal Bank is a fictional institution used across this series for illustration. The control requirements below — an end-of-day settlement cut-off, a control total, a settlement calendar — are the ordinary shape of a banking batch control. The script is a composite of that shape, written for this guide, and the measurements reported here were executed on 23 December 2026 with ShellCheck 0.12.0 on Bash 5.x.*

### 13.1 The control requirement

Cymbal Bank's end-of-day settlement flow has three requirements that are not negotiable, and each one is a *control* rather than a feature:

1. **The cut-off.** A batch presented after the settlement cut-off must be **rejected and escalated**, not accepted for the next business day. The cut-off is expressed in the settlement calendar's time zone, against the **business date** — not the wall-clock date. The calendar knows about holidays and half-days.
2. **The control total.** Every batch carries a stated record count (and in the real flow, a hash or sum). The intake must verify the stated total against the delivered record count and **refuse to hand over** a batch that does not balance. A control total that is recorded but never compared is worse than none: it creates the appearance of a control.
3. **Single application.** A batch may be applied once. A rerun after a partial failure must not apply it again, and the rerun must be safe to perform at 02:00 by an operator who did not write the script.

### 13.2 The script that a linter loves

This is the whole of the script's control logic. It is not a strawman; every line is the sort of thing that appears in production estates, and every line is written the way a careful reviewer of shell would ask.

```bash
#!/usr/bin/env bash
set -euo pipefail

DROP_DIR="${DROP_DIR:-/srv/drop/inbound}"
INTAKE_DIR="${INTAKE_DIR:-/srv/settlement/intake}"
LOG_FILE="${LOG_FILE:-/var/log/eod_settlement_cutoff.log}"
CUTOFF="1700"

log() { printf '%s %s\n' "$(date +'%Y-%m-%dT%H:%M:%S%z')" "$*" >> "${LOG_FILE}"; }

now="$(date +%H%M)"
if [[ "${now}" -gt "${CUTOFF}" ]]; then
  log "REJECT: batch presented after cut-off"
  exit 1
fi

while IFS= read -r -d '' batch; do
  rows="$(wc -l < "${batch}")"
  log "INTAKE ${batch} rows=${rows}"
  cp "${batch}" "${INTAKE_DIR}/"
  rm -f "${batch}"
done < <(find "${DROP_DIR}" -maxdepth 1 -type f -name '*.csv' -print0)

log "COMPLETE"
```

Measured, not asserted:

```
$ shellcheck -s bash probe_eod.sh ; echo "exit=$?"
exit=0
$ shellcheck -s bash -S style probe_eod.sh ; echo "exit=$?"
exit=0
```

**Zero findings at the strictest severity.** Quoting is correct throughout; `set -euo pipefail` is present; the loop is NUL-delimited so filenames with spaces are safe; the glob is not relied upon for expansion; `find` is used rather than an unquoted `ls`. A reviewer who asked "is this script shellcheck-clean?" would get *yes*, and a merge gate requiring ShellCheck would pass this change without a human ever reading the arithmetic.

### 13.3 What the linter saw, and what the bank meant

| Line of control logic | What ShellCheck sees | What the bank's requirement is | Verdict |
|---|---|---|---|
| `now="$(date +%H%M)"` | Fine. Command substitution quoted, no warning | The cut-off is defined against the **business date** in the settlement calendar's time zone. `date` returns the host's local time | ❌ Passes lint, fails the control |
| `if [[ "${now}" -gt "${CUTOFF}" ]]` | Fine. Both operands quoted; no `SC2050` (comparison in `[ ]`), no quoting warning | Numeric comparison of a zero-padded HHMM string. Bash evaluates it as **octal** | ❌ Passes lint, and errors at run time for part of every day |
| `rows="$(wc -l < "${batch}")"` then `log "… rows=${rows}"` | Fine. Correct redirection; no `SC2046` | The header's stated record count must be **compared** to the delivered count; a mismatch must stop the handover | ❌ Recorded, never compared — an apparent control |
| `cp … ; rm -f …` with no ledger check | Fine. Quoted paths, no `SC2086` | A batch may be applied once. Rerun must be safe | ❌ Passes lint; rerun issues a second intake instruction |
| `done < <(find … -print0)` | Fine. Clean process substitution | If nothing arrived (a very bad day), the run must **fail visibly** | ❌ Passes lint; exits 0 having done nothing |
| `log "COMPLETE"` as the last statement | Fine | The completion message is the operator's only evidence | ❌ "COMPLETE" is printed after a no-op |

Two of those rows are worth expanding, because they are the ones an organisation cannot talk itself out of with a linter configuration.

**The octal cut-off.** Executed on 23 December 2026, Bash 5.x:

```
$ now=0830; if [[ "$now" -gt 1700 ]]; then echo REJECT; else echo ACCEPTED; fi
[[ 0830: value too great for base (error token is "0830")
ACCEPTED
$ now=0005; if [[ "$now" -gt 1700 ]]; then echo REJECT; else echo ACCEPTED; fi
ACCEPTED
$ now=1700; if [[ "$now" -gt 1700 ]]; then echo REJECT; else echo ACCEPTED; fi
ACCEPTED
```

Read what happened. Between 08:00 and 09:59, the comparison **errors** — a zero-padded `08xx` is not a valid octal literal — and the error makes the condition false, so the `if` **falls through to the accept path**. At 00:05, `0005` is a valid octal 5, which is less than `1700`, so a batch arriving minutes after midnight is **accepted as early** when it is eight hours late. And at exactly 17:00 the boundary is inclusive (`-gt`, not `-ge`), which is a policy decision nobody made. The script is rejected by no linter, because nothing about this is a syntax or quoting defect: it is a defect of *meaning*, and a linter is a machine for the grammar of a language, not of a settlement calendar.

**The silent zero.** Executed:

```
$ LOG_FILE=/tmp/eod2/log DROP_DIR=/tmp/eod2/drop INTAKE_DIR=/tmp/eod2/intake bash probe_eod.sh
exit=0
$ cat /tmp/eod2/log
2026-12-23T04:06:30+0000 COMPLETE
```

`find` exits 0 when it finds nothing, the loop body never runs, the script logs `COMPLETE` and returns 0. The overnight scheduler records a successful run. On the morning where the failure is that **no file arrived**, this script's evidence trail is a success.

### 13.4 The rerun, and the time zone

**Rerun.** Executed: with the same batch present again (the operator's rerun, or a partial failure between `cp` and `rm`), a second intake instruction is written:

```
$ grep -c 'INTAKE' /tmp/eod2/log
2
```

The downstream journal now contains two instructions for the same batch name. The script has no notion of a batch identity, no ledger lookup, no lock. On a name-based `cp` the file itself is overwritten, so the *file* looks fine — which is exactly what makes the duplicate journal entry so hard to find later, and so expensive in reconciliation.

**Time zone.** Executed:

```
$ TZ=Asia/Singapore date +%H%M
1206
$ date +%H%M
0406
```

Same instant, two answers, four to eight hours apart depending on the season. A containerised deployment of this script inherits the base image's time zone, which is usually UTC. The cut-off then fires eight hours late, every day, with no error anywhere. A test would have caught this in one line by injecting a clock; the linter cannot see a time zone because a time zone is not in the text.

### 13.5 What a test beside the script would have caught

The tests below are stated as *assertions and fixtures*, because the syntax belongs to [bats_core_guide.md](bats_core_guide.md) and the harness belongs to [bash_script_testing_automation.md](bash_script_testing_automation.md). Two of the four need the script to be *testable* — which is itself the organisational point of this section.

| Test | Fixture | Assertion | Control it defends | Needs |
|---|---|---|---|---|
| Cut-off, boundary | A fake clock at 16:59:59 / 17:00:00 / 17:00:01, business date 2026-12-23 | Rejected at and after the cut-off; the rejection exit code is the one the scheduler treats as "escalate" | §13.1 requirement 1 | A clock injection seam (`--now`, or an env var). The script has none |
| Cut-off, midnight | Fake clock at 00:05 on 2026-12-24, business date still 2026-12-23 | Rejected as *late for the prior business date*, not accepted as early | Requirement 1 | The same seam, plus the business date as an explicit input |
| Cut-off, holiday | Fake clock at 16:00 on a half-day the calendar closes at 12:00 | Rejected | Requirement 1 | A calendar; the script has no concept of one |
| Control total | A batch whose header states 3 records and delivers 2 | Non-zero exit, **no file in intake** | Requirement 2 | The header parse the script does not do |
| Control total, zero | A batch with a header and no data rows | Non-zero exit | Requirement 2 | Same |
| Idempotent rerun | Run twice against the same batch name | Exactly one intake instruction in the journal | Requirement 3 | A journal the test can read, and a batch id |
| Nothing arrived | An empty drop directory | Non-zero exit, and **no** `COMPLETE` line | The silent-zero failure | The script to treat "no work" as an error |

Seven tests, each between a handful and a few dozen lines. That is the entire shell-testing question in one example: the work is not large, it is *narrow and load-bearing*, and it needs a script with two seams (a clock and an identity) that the script does not have.

### 13.6 The organisational reading — and what actually happens

Now put the linter and the bank side by side and ask which controls the linter's green tick defends:

- **It defends none of the three requirements.** Not the cut-off (a calendar is not in the text), not the control total (a comparison that is absent is not a defect a linter can name), not single application (state across runs is not visible to a static analyser).
- **It defends the properties that make the failure clean rather than messy.** Quoting, exit-code hygiene, NUL-delimited iteration — those are real, and a script that is lint-clean fails *quietly and traceably* rather than catastrophically and randomly. That is worth something. It is not the same thing as a control.

So what would Cymbal Bank actually do, in the pattern this guide has documented? Three options, and the honest ranking:

1. **Subtract the script (§8.4, §8.5).** This script is ~25 lines and holds a control requirement. It is a classic candidate for the Deshell treatment: move the cut-off comparison, the control-total check and the idempotency key into the settlement service in the language that team actually tests, and leave shell as an `exec` wrapper that does nothing but hand over. Then the seven tests above become tests of the service, where the fixtures and the CI already exist. Cost: weeks to months, and a service team's roadmap — which is why it is option *one* for a new build and option *three* for a legacy one.
2. **Keep the script, add the seams, add the seven tests, and make the suite a required check (§6.1, §9.4).** Viable **only** if the suite has an owner. Without one, §7.3 applies: within a couple of years the fixtures assert a world that no longer exists, the suite is flaky, and the team learns to skip it. A shell suite with an owner is a control; without one it is a liability with a green tick.
3. **Keep the script, keep the linter, and write the requirement down as an operational procedure for the operator.** This is what most estates have, usually without the last clause. It is the weakest option and it is honest: the control is a human. State it as a human control in the risk register rather than pretending the pipeline enforces it.

**The finding.** In all three options the linter is present and does its job. In none of them does the linter substitute for the control. A bank that reports "the script is linted" as evidence for the cut-off has answered a different question — §5.1's advisory/enforcement distinction applied to §13.1's control requirement. And the failure mode is not a crash; it is a green tick over a settlement that was accepted eight hours late.

---

## 14. Claims Audit

Convention: ✅ verified at a primary source during this pass; ⚠ partly verified, or verified with a caveat; ❌ not verified, or wrong. All fetches **23 December 2026** unless stated.

| # | Claim | Verdict | Source and date checked |
|---|---|---|---|
| 1 | Google's Shell Style Guide states a size threshold and a rewrite rule | ✅ | `google.github.io/styleguide/shellguide.html`, §"When to use Shell", quoted verbatim in §4.1. Checked 2026-12-23. Underlying `shellguide.md` last committed 2026-11-03 ("Automated export from internal guides") |
| 2 | The threshold is **100 lines** | ✅ | "more than 100 lines long … rewrite it in a more structured language *now*". Same page, same date |
| 3 | Google's guide mandates ShellCheck | ⚠ **wrong as normally quoted** | The guide says ShellCheck "is recommended for all scripts, large or small" — advisory register, unlike its "forbidden"/"permitted"/"must" language elsewhere. Quoted in §4.1 |
| 4 | Google maintains a companion "Deshell" playbook for migrating shell out | ✅ | `raw.githubusercontent.com/google/deshell/main/playbook.md`. Author Mike Frysinger. Quoted in §4.2 |
| 5 | The playbook states shell code is "inherently untestable, certainly not unit testable" | ✅ | Same file, problem statement, quoted verbatim |
| 6 | Migration durations/sizes in the playbook (e.g. 800-line → C++ in ~10 months) | ⚠ | Author's own reporting from internal trackers; not independently auditable. Table in §4.2 |
| 7 | GitLab publishes a shell scripting standard recommending you avoid shell | ✅ | `docs.gitlab.com/development/shell_scripting_guide/`, "Avoid using shell scripts" / "This is a must-read section". Checked 2026-12-23 |
| 8 | GitLab's shell testing policy is a work in progress naming BATS as under evaluation | ✅ | Same page, "Testing": "This is a work in progress." / "ongoing effort to evaluate different tools … (like BATS)". Quoted in §4.3 |
| 9 | GitLab specifies ShellCheck and shfmt CI jobs for projects with shell scripts | ✅ | Same page, full YAML blocks; images `koalaman/shellcheck-alpine:stable` and `mvdan/shfmt:v3.2.0-alpine` |
| 10 | `kubernetes/kubernetes` has a presubmit shellcheck gate at `hack/verify-shellcheck.sh` | ✅ | Raw file fetched; copyright 2018; shellcheck pinned `0.9.0` with image digest; scope and three disabled codes verified |
| 11 | That gate is wired into the merge path | ✅ | `hack/make-rules/verify.sh` runs `hack/verify-*.sh`; `hack/verify-all.sh` says it "is equivalent to `make verify`" and "we should run … before submit a PR" |
| 12 | `kubernetes/kubernetes` has a `hack/verify-bashisms.sh` | ❌ **not verified** | 404 at `master`, `v1.28.0`, `v1.20.0`, `v1.9.0`; commits API for that path returns 0 commits. **No claim rests on it** |
| 13 | Kubernetes master carries 297 `.sh` files, 52 `hack/verify*.sh`, 0 `.bats` | ✅ | GitHub trees API, `truncated: false`, measured 2026-12-23. One commit, one date — not a trend |
| 14 | OpenStack's bashate exists and runs in OpenStack CI | ✅ | `opendev.org/openstack/bashate` README ("A pep8 equivalent for bash scripts"); devstack `tox.ini` has `envlist = bashate` running `bashate -v -iE006 -eE005,E042` |
| 15 | Debian requires `/bin/sh` scripts to be POSIX and provides `checkbashisms` | ✅ | Debian Policy §10.4 (manual v4.7.4.1); `checkbashisms(1)` man page, Debian testing. Both checked 2026-12-23 |
| 16 | `github/super-linter` is the aggregate linter bundling shellcheck/shfmt | ⚠ **moved** | Its README is now a fork stub redirecting to upstream. Upstream `super-linter/super-linter` lists Shell → ShellCheck + executable-bit check, formatter shfmt |
| 17 | pre-commit hooks exist for shellcheck and shfmt | ✅ | `shellcheck-py` README (hook id `shellcheck`); `pre-commit-hooks` ships shebang/executable checks but **not** ShellCheck; shfmt via `scop/pre-commit-shfmt` per `mvdan/sh` README |
| 18 | `ludeeus/action-shellcheck` provides a GitHub Action for ShellCheck | ✅ | Its README: `SHELLCHECK_OPTS`, `severity`, `ignore_paths`, `ignore_names`, `scandir`, `version` inputs; sample workflow triggers on push |
| 19 | Distroless images contain no shell, forcing vector-form `ENTRYPOINT` | ✅ | `GoogleContainerTools/distroless` README, quoted verbatim in §10.2 |
| 20 | Distroless size comparisons (2 MiB vs alpine ~5 MiB vs debian 124 MiB) | ⚠ | Party reporting its own product's numbers; quoted as a vendor claim only |
| 21 | Kubernetes uses distroless images since v1.15 | ⚠ | Stated in the distroless README's adopter list; the KEP link was not fetched in this pass |
| 22 | `nvm-sh/nvm` is a bash program with a large urchin test suite | ✅ | README "Tests are written in [Urchin]"; `npm test` / `test/fast` / `test/slow`; `test/fast` = 54 entries via contents API |
| 23 | Bats (bats-core) is maintained and TAP-compliant, run as `bin/bats --tap test` | ✅ | `bats-core/bats-core` README; fork lineage 2017-09-19, original archived 2021-04-29 |
| 24 | A large organisation runs bats as a required gate over its own glue scripts | ❌ **not verified** | Nothing found. `containers/toolbox` `test/system` (27 entries, `.bats`) is a system/container boundary suite, not glue-script unit testing |
| 25 | Any named bank tests, or does not test, its shell | ❌ **not verified either way** | No bank artefact of any kind was found. §2.1's bank column is a description of the *shape* of such an estate, explicitly not an attribution to a named bank |
| 26 | Adoption statistics for shell testing, bats, or linters across companies | ❌ **not verified — and nowhere used** | No primary-methodology source. This guide cites no percentage, no count of companies, no survey |
| 27 | The worked example in §13 passes ShellCheck at the strictest severity | ✅ **measured** | `shellcheck -s bash -S style probe_eod.sh` → exit 0, zero findings, ShellCheck 0.12.0, 2026-12-23 |
| 28 | The octal cut-off error, the silent-zero exit, the duplicate rerun entry, the time-zone skew | ✅ **measured** | Executed in Bash on 2026-12-23; transcripts in §13.3–§13.4 |
| 29 | Google enforces the 100-line rule mechanically | ❌ **not verified** | No public CI artefact found; the rule reads as a review norm. §8.5 flags this |
| 30 | A bank's `CODEOWNERS` makes shell ownership enforceable | ⚠ | The mechanism is standard in the hosting platform; no bank-specific artefact examined |

---

## 15. What Could Not Be Verified

Written per the series convention: what I looked for and did not find is a finding, not a gap to be filled from memory.

1. **Any named bank's shell testing or shell policy practice.** I searched the public web for a bank engineering handbook, shell style guide or CI policy and found none — the search returned Google's guide, GitLab's guide and university course material adapted from Google's. **What would settle it:** a published artefact from a bank, or a survey with a disclosed sampling method. Until then, no bank is named as evidence anywhere in this guide, and the §13 worked example is labelled fictional on purpose. ❌
2. **`kubernetes/kubernetes`'s `hack/verify-bashisms.sh`.** 404 at `master` and at three historical tags; zero commits at that path in the API. Either it never existed there or it is long gone. ⚠ The lead was dropped rather than asserted; a bashisms check in Kubernetes is unconfirmed.
3. **A large engineering organisation maintaining a behavioural bats suite over its glue scripts as a required gate.** Not found. Bats' own "Projects Using Bats" wiki (edited 2024-05-24) is dominated by small projects and shell libraries. **A single credible instance would materially weaken §1.2's thesis**, and §11.5 names it as the artefact that would settle the question.
4. **A longitudinal measure of shell surface shrinking at scale.** I could count `.sh` files at one commit of Kubernetes and compare against zero `.bats` files, which is a snapshot. I could **not** find a public series showing the number of shell scripts declining over releases after a rewrite policy. The Google playbook's migration table is the closest thing, and it lists individual programmes, not the total.
5. **CI-minute costs of shell suites.** No public telemetry or reproducible benchmark; §7.2 therefore carries no number at all.
6. **Whether Google (or any organisation) mechanically enforces a script-length limit.** No CI job found that fails on an over-length script. The threshold is a review norm, and calling it a control would be an overstatement.
7. **Kubernetes' distroless adoption date checked at source.** The distroless README states "since v1.15"; the linked KEP (sig-release 1729) was not fetched during this pass.
8. **Any vendor or consultant figure on shell-testing adoption.** Excluded by rule: none traces to a published methodology, so none is quoted. Any figure that appears elsewhere in the literature on this topic should be treated as marketing until its sampling frame is disclosed.
9. **The actual failure history.** The incidents that "lint instead of test" let through — in banks, platforms and vendors — are not published anywhere, which is exactly why the cost side of the argument cannot be quantified in this guide. This is the strongest single reason not to read the thesis as a recommendation.
10. **pre-commit adoption as an enforcement mechanism in practice.** The tooling is verified (§5.5); whether organisations require hooks server-side, and whether anyone uses `--no-verify`, is not observable.

---

## 16. Glossary and Cross-References

### 16.1 Glossary

| Term | Meaning as used here |
|---|---|
| **Shell surface** | The set of shell scripts in an estate, measured by count and by how much of the estate's behaviour they hold. The thesis is a claim about this quantity falling |
| **Subtractive control** | A mechanism that reduces what would need testing rather than verifying it: generated scripts, shared libraries, lint-as-presubmit, rewrites, size limits (§8) |
| **Enforcement** | A check whose failure blocks the merge or the package (§5.1) |
| **Advisory** | A check or recommendation that reports and can be bypassed (§5.1) |
| **Verify gate** | A script that asserts a property of a repository or tree — Kubernetes' `hack/verify-*.sh` family — run from the merge path |
| **Glue script** | A shell script that mainly coordinates other programs, with little data manipulation. Google's guide treats this as the *only* legitimate shell use |
| **Testable seam** | An injection point a test can control — a clock, an identity, an output path. §13's script has none, which is why it cannot be tested without being changed |
| **Control total** | A stated count (and typically a hash or sum) shipped with a batch so the receiver can verify completeness before processing |
| **Cut-off** | The time after which a batch is refused, defined against a business calendar and a time zone — never against a host's local clock |
| **Idempotency key** | A batch identity that lets a rerun discover it has already been applied |
| **Distroless** | An image built without a package manager or shell, so the string-form `ENTRYPOINT` breaks and any shell in the image had to be added deliberately |
| **urchin** | The test framework used by nvm for its bash suite (§11.4) |
| **Bats / bats-core** | TAP-compliant Bash test framework; the community fork since 2017 (§11.3) |
| **bashate** | OpenStack's "pep8 equivalent for bash scripts" — a style and obsolete-syntax checker |
| **checkbashisms** | Debian's `devscripts` tool that flags bashisms in `/bin/sh` scripts; also a `lintian` check |
| **shellharden** | A rewriting tool that applies ShellCheck-conformant quoting changes |
| **shfmt** | Formatter for shell from `mvdan/sh` |
| **CODEOWNERS** | Path-to-team ownership mapping the hosting platform can enforce as a required reviewer |

### 16.2 Cross-references, and where this guide stops

| If you want… | Read | This guide's limit |
|---|---|---|
| To write a bats test | [bats_core_guide.md](bats_core_guide.md) | §13.5 states assertions and fixtures only |
| Linting setup, CI wiring, technique | [bash_script_testing_automation.md](bash_script_testing_automation.md) | §5 quotes policy and identifies gates; it does not configure them |
| To choose a framework | [shell_testing_frameworks_comparison_guide.md](shell_testing_frameworks_comparison_guide.md) | §11 mentions bats and urchin only as evidence of what organisations do |
| Coverage measurement | [bashcov_vs_kcov_guide.md](bashcov_vs_kcov_guide.md) | Not addressed here; coverage is a measurement problem, this guide is a governance one |
| The banking control context around §13 | [../banking/nets_software_systems_guide.md](../banking/nets_software_systems_guide.md), [../banking/risk_management_models_guide.md](../banking/risk_management_models_guide.md) | §13 is a control-design illustration, not a settlement systems primer |
| Operational-risk framing of unowned automation | [../management/business_case_development_guide.md](../management/business_case_development_guide.md) | §9.2 states the risk; it does not cost it |
| Testability as a code property | [testable_code_guide.md](testable_code_guide.md), [test_orchestration_guide.md](test_orchestration_guide.md) | §10 stops at the container boundary |
| Enterprise architecture framing of the ownership question | [architecture/enterprise_architecture_guide.md](architecture/enterprise_architecture_guide.md) | §9 covers ownership of scripts only |

---

## 17. The Close

Four things are true at once, and the value of this guide is in holding all four at the same time rather than picking the comfortable one.

**First, the observable pattern is subtraction plus a static gate.** Google writes a 100-line ceiling and a rewrite instruction, and its migration playbook records rewrites taking months to years. GitLab writes "stay away from shell scripts as much as possible" and ships a ShellCheck CI job while calling its testing section "a work in progress". Kubernetes runs a pinned, digest-verified ShellCheck over 297 shell scripts from a glob of 52 verify gates, and has zero `.bats` files. Debian and OpenStack enforce a dialect with a linter. Five independent policies, one shared shape: constrain the shell, gate the constraints, and spend no prose on tests.

**Second, the gate is real, and it is not a test.** A linter defends the grammar and the common defect classes; it cannot defend a calendar, a control total, or a second run. The worked example in §13 passes ShellCheck at the strictest severity and accepts a batch eight hours late, logs `COMPLETE` after doing nothing, and hands the same batch to the downstream journal twice. None of those three failures is a shellcheck finding, and all three are banking controls. Calling the green tick "tested" is the error that this guide exists to name.

**Third, the counter-case is real and it is bounded.** Where shell is the product, organisations do test it, well and at scale — nvm's suite, split fast and slow, is an existence proof. That settles "bash is untestable" as false. It does not rescue the glue-script population, because the property being tested there is a version manager's contract, not a settlement calendar.

**Fourth, the record is thin, and the honest position is uncomfortable for everyone.** Not one bank artefact was found on either side of the question. Ten limits are recorded in §15 rather than smoothed over. A guide that reported "most enterprises now test their shell" would be inventing its evidence; a guide that reported "enterprises do not test their shell" would be over-reading its sample. What can be said without invention is narrower and more useful: **the organisations whose shell practice is visible defend it with subtraction and a static gate, and their own documents say, in their own words, that the testing part is unfinished.**

The practical instruction follows from that, and it is one sentence for an architect: *if you are proposing shell testing at scale, propose the subtraction first — the ceiling that forces the rewrite, the gate that blocks the new defect classes, the owner that keeps the residue alive — because the observable evidence is that the subtraction is what leaves a shell estate small enough to defend, and the linter is what keeps it from growing back.*

**The shell you can test is the shell you would not have needed to test.**

*— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore — December 2026*
