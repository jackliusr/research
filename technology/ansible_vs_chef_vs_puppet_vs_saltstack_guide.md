# Ansible vs Chef vs Puppet vs SaltStack — Four Answers to One Question: Where Is Desired State Computed, and Who Applies It

> **Author:** Jack Liu Shurui, Solution Architect
> **Generated:** 2026-12-15
> **Scope:** A systems-level head-to-head of **Ansible, Puppet, Chef and SaltStack** — not a language comparison. The thesis is that one design decision separates them: *where the desired state is computed, who applies it, and how it reaches the node*. Scale, failure model, security surface, cost, migration cost and 2026 viability are consequences of that decision, not independent features. Every acquisition date, licence term, product name and release claim below was checked against a primary source (vendor page, press release, SEC filing, project repository or official documentation) during December 2026 and dated inline; where a date in common circulation turned out to be wrong, §15 says so explicitly. Unverified items are either labelled as planning assumptions or listed in §16.

**Related guides in this series:** [configuration_management_languages_guide.md](configuration_management_languages_guide.md) (the language comparison: YAML+Jinja, the Puppet DSL, Ruby recipes, SLS) · [lightweight-config-mgmt-analysis.md](lightweight-config-mgmt-analysis.md) (the lighter-than-Ansible question, including Salt-ssh) · [ansible_vs_ansible_tower_guide.md](ansible_vs_ansible_tower_guide.md) (ansible-core vs AWX/Tower/AAP, the control-plane story) · [audit_as_code_guide.md](audit_as_code_guide.md) (compliance-as-code and InSpec profiles) · [iac_best_practices_guide.md](iac_best_practices_guide.md) (general IaC practice and pipeline design) · [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) (operational-resilience anchor)

---

## Table of Contents

1. [The Four, the Gap, and the Boundary](#1-the-four-the-gap-and-the-boundary)
2. [The Design Decision That Separates Them](#2-the-design-decision-that-separates-them)
3. [Ansible: Push, SSH, and Borrowed Trust](#3-ansible-push-ssh-and-borrowed-trust)
4. [Puppet: The Catalog, the Agent, and the Compile Tier](#4-puppet-the-catalog-the-agent-and-the-compile-tier)
5. [Chef: Ruby, Convergence, and the Long Goodbye to the Server](#5-chef-ruby-convergence-and-the-long-goodbye-to-the-server)
6. [SaltStack: The Bus, the Master, and the Minion](#6-saltstack-the-bus-the-master-and-the-minion)
7. [The Head-to-Head Table](#7-the-head-to-head-table)
8. [Scale and Performance: What Is Actually Knowable](#8-scale-and-performance-what-is-actually-knowable)
9. [The Security Model](#9-the-security-model)
10. [Cost and Licensing in 2026](#10-cost-and-licensing-in-2026)
11. [The 2026 State of Play](#11-the-2026-state-of-play)
12. [The Case Against All Four](#12-the-case-against-all-four)
13. [Migration Reality](#13-migration-reality)
14. [A Cymbal Bank Worked Example](#14-a-cymbal-bank-worked-example)
15. [Claims Audit](#15-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [Glossary, Cross-References, and The Close](#17-glossary-cross-references-and-the-close)

---

## 1. The Four, the Gap, and the Boundary

Four tools, one problem: a machine is in the wrong state, and someone has to put it right — repeatedly, at scale, with evidence. Ansible, Puppet, Chef and SaltStack all solve that problem, all predate the container era, and all remain in production in 2026. They are not variations on a theme. They are four different answers to a question that most comparisons never ask out loud:

> **Where is the desired state computed, who applies it, and how does it get there?**

Ansible computes a sequence of tasks on a control node and pushes them through SSH, one connection at a time, applying them on the target. Puppet has a central master compile a per-node catalog from the manifest and facts, which the node fetches and applies to itself. Chef lets a Ruby program on the node — driven by a run-list fetched from a server — decide and converge. Salt broadcasts commands and state from a master over a persistent message bus to minions that subscribe to it. Every other difference in this guide — the failure model in §8, the security surface in §9, the licensing story in §10, the migration cost in §13 — follows from that fork in the road.

### 1.1 What this guide owns, and what it deliberately does not

This guide owns the **operational head-to-head of the four as systems**: the agent model, transport, control plane, ordering and idempotence model, failure model, security surface, scale ceiling, cost, 2026 ownership, and migration reality.

Three adjacent subjects are owned by companions in this series, and I am not going to redo them:

- **The languages.** YAML+Jinja, the Puppet DSL, Ruby recipes and SLS syntax, the declarative/imperative spectrum and the newer config languages are covered in [configuration_management_languages_guide.md](configuration_management_languages_guide.md). This guide refers to those languages as properties of the system ("this system makes ordering explicit because its language is a task list") without teaching syntax.
- **The tools lighter than Ansible.** CFEngine, Fabric, Rex, Salt-ssh and single-binary tools are covered in [lightweight-config-mgmt-analysis.md](lightweight-config-mgmt-analysis.md). Salt-ssh appears below because Salt-ssh is a *mode* of one of our four systems, not a separate tool; the comparison of Salt-ssh against Fabric and Rex belongs there.
- **Ansible versus its own enterprise platform.** The ansible-core / AWX / Tower / Automation Platform narrative, features and pricing boundary are covered in [ansible_vs_ansible_tower_guide.md](ansible_vs_ansible_tower_guide.md). Here, AAP is only a variable in the cost and control-plane argument.

### 1.2 The gap this fills

The language guide has a four-row table at §4.4 and a twelve-language master table at §9.1; the lightweight guide has Salt-ssh as a headline act and omits Chef and Puppet from its matrix; the Ansible-vs-Tower guide mentions Salt once, in a link line. None of them asks the systems question — *what does the architecture force you to operate, to trust, and to pay for?* That question is the whole of this document.

A note on dates, because they matter here more than usual. Ownership is part of the operational argument: it determines whether the code you standardise on will still be developed in 2030. The two dates most commonly misremembered in this space — Red Hat's Ansible acquisition and VMware's SaltStack acquisition — are both wrong in common circulation, and both were re-verified from filings for this pass. Red Hat announced the Ansible agreement on **16 October 2015** and its 10-Q for the quarter ended 30 November 2015 records the acquisition as completed on **15 October 2015** — not 2014/January 2015. VMware's SaltStack deal was announced **29 September 2020** and closed in **Q3 FY2021**, not 2019. The details and sources are in §3, §6 and §15.

### 1.3 The rule I hold myself to

No benchmark, percentage, community count or download figure appears in this guide unless it is a named, dated, linked measurement. Architectural scale ceilings are discussed in §8 in terms of *what binds first*, with no invented throughput numbers. Where a number is a planning assumption — a TCO range, a migration effort band — it is labelled as such in the sentence that contains it. This guide does not declare a winning tool; §12 prints the strongest case against all four, and §17 closes with the decision procedure rather than a verdict.

### 1.4 How to read this guide

| If your question is… | Read |
|---|---|
| "Which one am I actually choosing between?" | §2 (the decision), then §7 (the table) |
| "How does each one work as a system?" | §§3–6, one section per tool |
| "Will it scale to my estate?" | §8 — which component binds, and what to measure |
| "What will the security team and the auditor say?" | §9, then §14 |
| "What will it really cost?" | §10 (and why any figure must be a range) |
| "Is this thing still alive in 2026?" | §11, with §15 for the receipts |
| "Should I be doing this at all?" | §12 |

---

## 2. The Design Decision That Separates Them

Strip away the DSLs and the modules and each product reduces to four choices: where state is computed, who applies it, how it travels, and when it happens.

| Tool | Where state is computed | Who applies it | How it travels | When it happens |
|---|---|---|---|---|
| **Ansible** | Control node, per task, in play order | Target host executes a module | SSH (or WinRM); agentless | When a playbook is run |
| **Puppet** | Puppet Server compiles a catalog from the manifest | A resident agent on the node | HTTPS pull; agent-initiated | Every agent run (default 30m) |
| **Chef** | Node: chef-client compiles the recipe collection, then converges | A resident chef-client on the node | HTTPS pull from Chef Infra Server (or a policy archive) | Every chef-client run / scheduled interval |
| **SaltStack** | Master produces a job; minion executes it | Resident minion, commanded over a bus | ZeroMQ pub/sub (publish 4505, return 4506) | On command, on schedule, or on an event |

### 2.1 The two axes: push/pull and execute/converge

It is tempting to file the four into "push" (Ansible) and "pull" (the other three). That is crude but useful, provided the second axis is added: **execute versus converge**.

- **Ansible executes.** A play is an ordered list of tasks. The engine runs task 1 on all targeted hosts, then task 2, and so on. Ordering is explicit and human-authored. Idempotence is a property of the *module*, not of the engine: `ansible.builtin.package` checks state and does nothing if the package is present, but `ansible.builtin.shell` runs whenever it is reached. The engine cannot tell the difference. This is the design's greatest strength (any automation, not just configuration) and its greatest liability (a playbook full of shell tasks is a script with YAML around it).
- **Puppet converges.** The manifest describes resources; the compiler turns resources and their dependencies into a **resource graph**; the agent walks the graph, asking each resource's provider whether the node matches and correcting it if not. Ordering is derived from the graph, not from the order the author typed. A task-like "run this command" is possible (`exec`) but constrained — it needs explicit refresh or unless/onlyif guards — because the model resists non-idempotent steps.
- **Chef converges from code.** A recipe is Ruby. The chef-client does a compile phase (evaluating recipes into a resource collection) and then a converge phase (executing the collection, with resources and their providers). Because the language is a general-purpose one, the author can compute anything during compile, including side effects; discipline, not the engine, bounds what happens. `--why-run` shows what would change.
- **Salt executes with a state engine layered on top.** The master is a remote-execution engine first: `salt '*' cmd.run` is a first-class operation across every minion simultaneously. States (SLS) add idempotent declarations with requisites. Salt is therefore closer to Ansible's execute model at the CLI and closer to Puppet's converge model in `state.apply` — with a transport that looks like neither.

### 2.2 The architecture in one diagram

```text
Ansible (push, execute)      Puppet (pull, converge)       Chef (pull, converge)        SaltStack (bus, execute/state)

 control node                 manifest (git)                cookbook (git)                master
     |                             |                             |                           |
     | ssh / winrm                 v                             v                      publish (4505)
     v                         Puppet Server                 Chef Infra Server               |
 target host                      ^                             ^                           v
   module runs                    | catalog (HTTPS)             | policy (HTTPS)          minion (all at once)
   no agent                       |                             |                           |
                               agent ----> node              chef-client --> node        minion ----> node
                               applies catalog               compiles + converges        returns on 4506
```

### 2.3 Why the rest follows

This is the consequence chain the guide keeps returning to:

1. **Push needs trust to flow outward from the control node.** Whoever holds the SSH keys can change every host. There is no resident authority to say no. The blast radius of a compromised control node is the union of its inventory. (Ansible mitigates with privilege separation, vaults and AAP's RBAC; the underlying model remains "the pusher has the keys".)
2. **Pull needs a PKI and a compile tier.** Each node holds a certificate; the master is the CA and the policy compiler; nodes ask for state rather than waiting to be told. This makes inbound SSH unnecessary and gives continuous enforcement for free — and it makes the master a Tier-0 service whose CPU is consumed every time a catalog is compiled.
3. **A bus needs its broker to be trustworthy and reachable.** Salt's speed comes from persistent connections and a publish/subscribe fabric; so does its concentration of authority. The master can command every minion, and the minions accept the master's word. The record bears this out: the 2020 Salt vulnerabilities were in that default communication channel (§9).
4. **The ordering model is the language's shadow.** Ansible's task list lets an operator script anything but gives no engine-level promise that running it twice is safe. Puppet's graph promises convergence but makes procedural work awkward. Chef gives full procedural power and pushes the idempotence burden to the cookbook author. Salt gives both a CLI-shaped execute path and a state path, which is why Salt estates tend to use it for both remote execution and configuration.
5. **Failure is local to the model.** In Ansible, a failed task stops the play for that host and the operator decides what to do next; the run is an event. In Puppet, a failed resource fails its dependent resources and the agent reports; the next run tries again in 30 minutes. In Chef, an exception aborts the run and leaves the node partially converged. In Salt, a minion that does not answer is visible in the job return, and the master may not know why.
6. **The learning curve is the language plus the model.** Ansible asks for YAML and SSH intuition; Puppet asks for graph-and-resource thinking; Chef asks for Ruby; Salt asks for YAML, the bus, and a large module surface.

Every one of the four can impersonate the others. Ansible has `ansible-pull` (nodes pull a playbook from git on a timer) and can be driven by a scheduler. Puppet has Bolt, an agentless push runner. Salt has `salt-ssh`, an agentless mode that drives a target over SSH. None of these emulations remove the consequence of the underlying design: `ansible-pull` still gives you a script, not a catalog; `salt-ssh` still lacks the bus; Bolt does not give Puppet's agent-managed enforcement. That is the point of the chain — you buy the architecture, not the feature checklist.

### 2.4 One change, four paths

The cleanest way to see the difference is to trace a single change — "install the current OpenSSL package on the web tier" — through each system. No syntax, only movement.

| Step | Ansible | Puppet | Chef | SaltStack |
|---|---|---|---|---|
| **1. Intent is recorded** | Playbook change in git, run by an operator or platform | Manifest change in git; environment deployed | Cookbook/policy change in git; policy uploaded | SLS change in git, applied from the master |
| **2. State is computed** | On the control node, task by task, as the play runs | On Puppet Server, per node, into a catalog | On the node, by chef-client, into a resource collection | On the master, as a job; state logic on the minion |
| **3. Transport** | New SSH connection per task per host | Agent's HTTPS request for its catalog | Client's HTTPS request for policy | Publish on the bus to subscribed minions |
| **4. Application** | Module checks and acts on that host | Agent's providers check and correct resources | Client's providers check and correct resources | Minion's state functions check and correct |
| **5. Report** | Task result in the job log | Per-node run report | Per-run report to the server | Return on the request channel |
| **6. After the run** | Nothing enforces until the next invocation | The next 30-minute run re-checks and reverts drift | The next run re-checks | Nothing until the next job or scheduled highstate |

Read row 6 first. It is the row that determines what you have to operate, what evidence you hold between changes, and how the security model has to be designed.

### 2.5 Five misconceptions this chain corrects

- **"Agentless means no software on the target."** Ansible still ships a module and needs a Python interpreter on most targets (the `raw` module is the exception). "Agentless" means *no resident process and no enrolment*, not *no runtime dependency*.
- **"Pull is always more secure than push."** Pull removes inbound access to nodes but concentrates authority in a CA and a compiler that every node trusts. The security posture is different, not strictly better; §9 compares the compromises.
- **"These tools are idempotent."** All four are idempotent only where the author wrote idempotent resources. The engine's ordering model changes how easy it is to violate that, not whether it can be violated.
- **"The tool is its language."** YAML, the Puppet DSL, Ruby and SLS are the authoring surfaces; the systems behaviour comes from the transport, the apply loop and the trust model. The language comparison is [configuration_management_languages_guide.md](configuration_management_languages_guide.md)'s job; it does not settle the architecture question.
- **"Agent-based tools are obsolete."** They are being confined to the layer where they remain correct — the long-lived, stateful, evidenced estate — not replaced. §12 argues the confinement case at full strength.

---

## 3. Ansible: Push, SSH, and Borrowed Trust

Ansible's design bet is that the least invasive way to manage a machine is to borrow the trust you already have. There is no agent to install, no certificate to enrol, no server to run in the default model. There is an SSH key, an inventory, and a Python interpreter on the target. A control node opens a connection, copies a module, executes it, and discards it. The target's state before and after is inferred by the module, not by a central model.

### 3.1 What the model actually does

- **Transport.** SSH by default; WinRM for Windows hosts ([Windows Remote Management docs](https://docs.ansible.com/ansible/latest/os_guide/windows_winrm.html), checked 2026-12-15). The control node must reach the target; unless `ansible-pull` is used, there is no inbound path from the target to any management service.
- **Ordering.** A play is an ordered list of tasks. Tasks run in written order across the targeted hosts; `serial` and `strategy` control batching and concurrency. Ordering is therefore an authoring decision, not a derived property of dependencies. (Puppet users read this as a downgrade; Ansible users read it as the whole point.)
- **Idempotence.** Enforced by modules, not by the engine. Every built-in module is written to check current state first; the engine has no notion of "already compliant" for a `command` or `shell` task. The practical consequence is that Ansible estates are only as idempotent as their review discipline, and shell escapes are the first thing a new team writes.
- **Dry run.** `--check` runs modules in check mode and reports what would change ([check-mode docs](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html), checked 2026-12-15). Modules must support check mode; shell and command tasks typically cannot predict anything and need `changed_when`/`creates` guards to behave.
- **Secrets.** Ansible Vault encrypts values at rest with a password (and optional vault IDs); decryption happens in memory on the control node ([Vault docs](https://docs.ansible.com/ansible/latest/vault_guide/vault.html), checked 2026-12-15). The control node necessarily sees every decrypted secret it deploys.
- **Parallelism.** The documented default for `forks` is **5** (verified in `lib/ansible/config/base.yml`, `DEFAULT_FORKS`, 2026-12-15). It is configurable; the figure matters because it is the shipped default, not because it is a ceiling. The architectural constraints are connection setup, remote CPU for module execution, and the control node's own capacity.

### 3.2 The control plane is the product

With no target-side control, everything of consequence lives on the control node: the inventory, the SSH keys, the Vault password material, the logs of what ran. `ansible-core` is the engine and CLI; the enterprise control plane (Ansible Automation Platform, with AWX as the upstream community project) adds scheduling, RBAC, credentials brokering, job history and an automation mesh. That boundary — and whether a bank should cross it for four-eyes control and central job records — is the subject of [ansible_vs_ansible_tower_guide.md](ansible_vs_ansible_tower_guide.md). I will not re-argue it here. What matters for this guide is that **the architecture makes the control plane a Tier-0 system whether or not you buy one**: without AAP, the control node's filesystem *is* the control plane, and its SSH keys are the crown jewels.

### 3.3 Ownership and the 2015 date

Red Hat bought Ansible, and the filing removes the ambiguity that has settled into blog posts:

- Red Hat's press release, dated **16 October 2015**, announced a definitive agreement to acquire Ansible, Inc. and said the transaction was expected to close in October 2015 ([Red Hat press release](https://www.redhat.com/en/about/press-releases/red-hat-acquire-it-automation-and-devops-leader-ansible), checked 2026-12-15).
- Red Hat's Form 10-Q for the quarter ended 30 November 2015 (filed 8 January 2016) states: "On October 15, 2015 the Company completed its acquisition of all of the shares of Ansible, Inc." ([SEC filing](https://www.sec.gov/Archives/edgar/data/1087423/000119312516424883/d23109d10q.htm), checked 2026-12-15).

So the deal was announced and completed in October 2015. The frequently repeated "announced October 2014, closed January 2015" sequence is not supported by the filing, and §15 records it as wrong. (The one-day oddity — 10-Q says 15 October, press release says 16 October — is in the filing itself; I report both rather than harmonise them.) Red Hat, now an IBM company, remains the owner.

### 3.4 Maintenance signal, 2026

`ansible-core` **2.22.1** was published on **30 November 2026** ([GitHub release](https://github.com/ansible/ansible/releases/tag/v2.22.1), checked 2026-12-15), and releases for the 2.21 and 2.20 branches were published the same day. The repository's licence is GPLv3 (verified in `COPYING`, 2026-12-15). The engine is actively maintained; the commercial platform has its own cadence, which the sibling guide tracks.

### 3.5 What the design implies

- **Strengths.** No SDK to install, no certificate enrolment, no agent version skew; works the same on a 15-year-old appliance you cannot install software on; a task list is legible to auditors; the trust path (SSH) is one your security team already understands and already monitors.
- **Costs.** Scale is a function of outbound connection handling and per-host execution; drift can only be found when a play runs; sequencing and idempotence are author disciplines; the control node's credentials are a single high-value target; and per-host audit evidence must be captured by the platform or it lives only in shell history.

### 3.6 Execution semantics under failure

Ansible's failure model is the most operator-visible of the four, and it is worth stating exactly:

- A failed task marks that host as failed and removes it from the rest of the play; other hosts continue.
- Linear strategy puts a barrier between tasks, so a host that is slow or unreachable delays the whole batch unless it is excluded.
- There is no rollback. A play that fails at task 8 of 12 leaves seven tasks applied and four not, and the operator decides what to do next. `serial` and `max_fail_percentage` limit the blast radius; they do not undo it.
- Handlers run at the end of the play (or on `meta: flush_handlers`), which means a service restart can be deferred across the entire change unless the author plans for it.
- Because the run is an event, a host that is in an unknown state after a failure stays that way until a human or a scheduler runs the play again. That is the failure mode a change-window culture finds comfortable — the blast radius is bounded by the invocation — and the reason continuous-enforcement programmes find it unsatisfactory.

---

## 4. Puppet: The Catalog, the Agent, and the Compile Tier

Puppet makes the opposite bet: the node should not be told what to do, it should ask what it should be, and then enforce that itself. The manifest is a declaration; the server compiles it — with facts about that specific node — into a **catalog**; the agent fetches the catalog over HTTPS and applies it, reporting what it changed. The node is a closed loop. Once the agent is installed, the operator never needs to reach in.

### 4.1 Manuscript, catalog, node

- **Facts first.** Facter collects node facts (OS, networking, hardware, custom facts) and sends them when requesting a catalog. Compilation is therefore per-node: the catalog is not a static document shared by a class of hosts.
- **The resource graph.** Puppet compiles resources and their declared dependencies into a directed graph. Ordering is derived, not authored; idempotence is a property of the resource/provider pair, not of a task script. If a resource is already in the desired state the provider no-ops and the agent reports "unchanged".
- **Convergence on a timer.** The agent's `runinterval` default is **30 minutes** (verified in `lib/puppet/defaults.rb`, `:runinterval => "30m"`, 2026-12-15). This is an architectural fact, not a tuning tip: Puppet is a *continuously enforcing* system. A change made by hand is reverted at the next run; evidence of compliance accumulates run by run.
- **Data separation.** Hiera separates data (per-node, per-role, per-environment) from the manifest. Hiera data lives on the server, so the master holds whatever secrets the manifests resolve; the community `hiera-eyaml` plug-in adds per-key encryption for data at rest. (Hiera is a Puppet component; `hiera-eyaml` is a community project in the Vox Pupuli orbit — do not assume it is a Perforce-supported product.)
- **Dry run.** `puppet agent --noop` reports the changes a run would make without applying them; it is the closest analogue to `ansible --check`.

### 4.2 The compile tier is the scaling story

Puppet's design moves work *onto the master*. Every agent run asks for a catalog; compiling a catalog is CPU and JVM work on Puppet Server (a Clojure service hosting the Ruby compiler), and the results are stored in PuppetDB for reporting and queries. The consequences are structural:

- The master is on the critical path of every node's 30-minute cycle (plus a splay to spread load). If it is down, nodes keep their last catalog and continue enforcing it, but no new policy lands.
- Scaling is a matter of compile capacity and PuppetDB capacity; the agent side is cheap and self-throttling. This is the inverse of Ansible, where the control node's cost is outbound connections and the target does the work.
- Running an "apply" locally (`puppet apply`) is possible and common for testing, but it steps outside the model: the node's state is no longer the master's catalog.

### 4.3 Product naming in 2026: Puppet Enterprise and Puppet Core

Puppet's naming has moved twice and is still moving. As of December 2026:

- **Puppet Enterprise** is the commercial platform ([product page](https://www.puppet.com/products/puppet-enterprise), checked 2026-12-15).
- **Puppet Core** is the free entry point: "Puppet Core offers free access to Puppet desired state automation (up to 25 nodes) through secure, reliable software builds backed by Perforce" ([community page](https://www.puppet.com/community), checked 2026-12-15). The documentation site brands itself "Perforce Puppet Core 8.22.4" and describes it as "an enterprise-ready, hardened platform built on the foundations of open source Puppet" ([docs](https://docs.puppet.com/puppet/8/configuration.html), checked 2026-12-15). Note the drift in that wording: "open source Puppet" is now the upstream foundation, and "Puppet Core" is the vendor-backed build of it.
- **Open source Puppet** remains Apache 2.0 — the licence on the source repository was not changed — but the binaries and packages were moved to a private, hardened repository under an End-User Licence Agreement in early 2025 ([Puppet blog, 7 November 2024](https://www.puppet.com/blog/open-source-puppet-updates-2025), checked 2026-12-15). The same post confirms free developer access "up to 25 nodes" and states that higher capacity "will require a Puppet Labs Support Commercial License".
- **Bolt** remains Puppet's agentless task runner, listed alongside the Puppet Development Kit on the community page ([puppet.com/community](https://www.puppet.com/community), checked 2026-12-15). It is a separate execution path from the catalog/agent model: useful for one-off tasks and orchestration, it does not put the node under continuous enforcement.

### 4.4 Perforce ownership

Perforce announced its acquisition of Puppet in **April 2022** and completed it on **18 May 2022**: "Perforce Software … announced today that it has completed the acquisition of infrastructure automation leader Puppet, initially announced last month" ([Perforce press release, 18 May 2022](https://www.perforce.com/press-releases/perforce-completes-acquisition-puppet), checked 2026-12-15). The April announcement date is consistent with press coverage of 11 April 2022, which I did not use as a primary source for the completion claim.

Perforce's stewardship is the background to the 2025 change and to the fork described next. Perforce's own explanation in the November 2024 post was security hardening (a 2024 misconfiguration in some GitHub repositories), a smaller team, and a desire to spend engineering on commercial products; the post also says "There will be no license changes for the open source version of Puppet" and "the Puppet Labs license will remain on the Apache 2.0 license".

### 4.5 OpenVox: the fork, verified

The community response is real and I verified it at source rather than repeating it from secondary coverage:

- **It exists.** The repository is `OpenVoxProject/openvox` on GitHub, created **17 October 2024**, with commits through **14 December 2026** and releases `9.5.0` and `8.34.0` published **19 November 2026** ([GitHub](https://github.com/OpenVoxProject/openvox), checked 2026-12-15).
- **Who backs it.** Vox Pupuli — the collective of long-standing Puppet module and tooling maintainers — forked the last open releases; the project site describes itself as "run by and for the community" and lists Vox Pupuli and OpenVox contributors ([openvoxproject.org/about](https://openvoxproject.org/about.html), checked 2026-12-15). Overlook InfraTech is named in the timeline as the party that first republished packages and provided the initial packaging pipeline.
- **First release.** **21 January 2025**, announced as "the first release of OpenVox … OpenVox 8.11 is functionally equivalent to Puppet and should be a drop-in replacement" ([Vox Pupuli blog](https://voxpupuli.org/blog/2025/01/21/openvox-release/), checked 2026-12-15). That first announcement also warned that the early packages should not be used in critical production without tolerance for rough edges.
- **What it is.** A soft fork: same language, same modules, same agent/server model, Apache 2.0, versioned to continue where "open source Puppet left off". The project now ships its own server, DB (OpenVoxDB), fact engine (OpenFact) and Bolt variant (OpenBolt). In October 2026 it shipped OpenVox 9.0, a platform catch-up moving the agent to current Ruby and OpenSSL lines, and it has continued with security releases ([Vox Pupuli blog index](https://voxpupuli.org/blog/), checked 2026-12-15).

The honest summary: a Puppet estate in 2026 has two provenance paths for the same model — vendor-built Puppet Core/Enterprise, or community-built OpenVox. They are not the same product operationally: OpenVox has no vendor SLA that I could find (§16), and Puppet's commercial modules and PE features are not part of it.

### 4.6 What the design implies

- **Strengths.** Continuous enforcement with no operator in the loop; per-node, fact-aware catalogs; an ordering model that resists sloppy procedural code; inbound SSH can be closed; run-level reports give an auditable compliance trail.
- **Costs.** A Tier-0 compile master and CA; certificate lifecycle; a DSL that is a real learning curve; graph-compilation latency at scale; and a 2025–2026 provenance question that every regulated buyer now has to ask in writing.

### 4.7 Convergence semantics under failure

- A failed resource fails the resources that depend on it; unrelated resources still converge. The agent reports the failure and exits non-zero; the next run retries — there is no rollback and no "pause on failure" by default.
- Because the catalog is recomputed per run, a node that half-converged is usually repaired on the next cycle, provided the failure was transient. A persistent failure (a bad package source, a permission problem) shows up as the same resource failing every 30 minutes until someone fixes the manifest or the node.
- `--noop` is per-run, not a staged plan: Puppet computes the catalog and reports divergence, but it does not give you a Terraform-style "plan" that a human approves and then applies. The approval point is the code merge and environment deployment, not the run.
- Environments (and code-manager deployments) are the usual way to stage policy; the agent's environment determines which catalog it is entitled to. This is also the attack surface: whoever can deploy to the production environment can change every node's desired state on the next run.
- The CA is a live service: certificate autosigning, revocation and renewal are operational procedures with their own failure modes. A master that cannot sign a replacement certificate after a node rebuild stops converging that node at the next run.

---

## 5. Chef: Ruby, Convergence, and the Long Goodbye to the Server

Chef's bet was that operators are programmers, and the best configuration language is the one they already know. A recipe is Ruby; a cookbook is a package of recipes, attributes, files and templates; a run-list is the ordered set of recipes (and roles) a node should apply. The chef-client fetches its policy, compiles the recipe collection into a resource collection, and converges the node resource by resource. The engine is declarative at the resource level and procedural everywhere above it. That combination is Chef's distinctive power and its distinctive hazard: a recipe can compute, branch, loop, call an API and mutate anything while it is being compiled.

### 5.1 The model

- **Recipes, roles, run-lists, policies.** The classic model is a run-list of recipes and roles stored on the Chef Infra Server. The modern model is a **policyfile**: a lock file and a bundle of cookbooks shipped as an archive, which makes the set of code a node runs explicit and reproducible ([Policyfile docs](https://docs.chef.io/policyfile/), checked 2026-12-15).
- **chef-client.** A Ruby agent that runs locally, either on demand or on a schedule. It authenticates to the server with a client key, fetches cookbooks/policy, compiles, converges, and reports. `chef-client --why-run` (Chef's dry-run mode) reports what would change without changing it.
- **Chef Infra Server.** The stateful hub: cookbook storage, node objects, search, policy, and the API that clients authenticate against. Chef Infra Server 15.10.114 was released **25 June 2026** ([Chef release announcement](https://discourse.chef.io/t/chef-infra-server-15-10-114-released/24899), checked 2026-12-15), so the server product was still shipping in mid-2026 even as its successor was announced.
- **Compliance.** **Chef InSpec** is the compliance-as-code engine: executable profiles that test a node against a benchmark and emit evidence ([InSpec docs](https://docs.chef.io/inspec/), checked 2026-12-15). It is a separate product from the configuration agent and, importantly for banks, it survives a change of configuration tool. The compliance-as-code pattern itself is covered in [audit_as_code_guide.md](audit_as_code_guide.md).
- **Naming, 2026.** "Progress Chef" is the brand. The pieces are *Chef Infra* (Client, Server, Workstation), *Chef Automate*, *Chef InSpec*, *Chef Habitat*, and the platform now fronted as **Chef 360** ([Chef products](https://www.chef.io/products), checked 2026-12-15). "Chef Automate" is still described as the data aggregation and validation layer over Chef Infra ([Chef Infra product page](https://www.chef.io/products/chef-infra), checked 2026-12-15).

### 5.2 Progress ownership, 2020

Progress Software announced a definitive agreement to acquire Chef on **8 September 2020** and closed on **6 October 2020**:

- "Progress Announces Acquisition of Chef … BEDFORD, Mass., Sept. 8, 2020 … entered into a definitive agreement to acquire Chef" and "Progress will acquire Chef for $220 million in cash" (Form 8-K exhibit 99.1, [SEC filing](https://www.sec.gov/Archives/edgar/data/876167/000087616720000123/chefpressrelease.htm), checked 2026-12-15).
- "Progress Completes Acquisition of Chef … October 6, 2020 … Progress announced the proposed acquisition on September 8th" (Form 8-K exhibit 99.1, [SEC filing](https://www.sec.gov/Archives/edgar/data/876167/000087616720000151/progress_chefclosing.htm), checked 2026-12-15).

### 5.3 The 2026 development that matters most: the server's end

On **26 November 2025**, Progress published "The End of an Era: Chef Infra Server Transitions to Chef 360 Platform" ([Chef blog](https://blog.chef.io/blog/chef-infra-server-transitions-to-chef-360-platform), checked 2026-12-15). The title is the claim. The Cinc project — the community that publishes Apache-2.0 builds of Chef's open-source projects — states the same thing from the outside: "Server is being retired in favor of Chef 360" ([Cinc about](https://cinc.sh/about/), checked 2026-12-15). Chef 360 is a platform with a SaaS deployment (the Chef docs navigation lists a "Chef 360 SaaS" section alongside self-hosted deployment guidance, checked 2026-12-15).

I could not find a formal end-of-sale or end-of-support date in the announcement or in the documentation I checked; that is recorded in §16. What is verifiable is the direction: the classic "server + client" product is being replaced by a platform that offers a hosted (SaaS) control plane alongside self-hosted deployment. For an estate that runs Chef on-premises behind a bank's network boundary, that is not a cosmetic rename. It changes where the control plane can live, what the data-residency conversation is, and what a five-year support commitment means. A Chef estate in 2026 should have that conversation with the vendor in writing before renewing.

### 5.4 Licence

The source repository `chef/chef` is Apache 2.0 (verified in `LICENSE`, 2026-12-15). Chef's own distributed packages are a separate matter from the source licence; the Cinc project exists precisely to publish Apache-2.0 binaries of the same open-source projects and describes its goal as "100% free distributions of Chef's open source projects" ([cinc.sh](https://cinc.sh/about/), checked 2026-12-15). The practical point for licensing review is that "Chef Infra is Apache 2.0" is a statement about the source, not a guarantee about the package your vendor ships. Check the licence of the artifact, not of the repository.

### 5.5 Maintenance signal, 2026

Chef Infra Client **19.3.15** was announced on **22 May 2026** ([Chef release announcement](https://discourse.chef.io/t/chef-infra-client-19-3-15-released/24794), checked 2026-12-15); Chef Infra Server 15.10.114 followed on 25 June 2026. Chef 360 has an active blog cadence through 2026 (governance, drift detection, AI-assisted authoring). The product is being maintained and repositioned at the same time — which is a different risk profile from a product in maintenance mode and a different one from a product with a stable roadmap.

### 5.6 What the design implies

- **Strengths.** Full programming power where it is genuinely needed (orchestration inside the converge, computed attributes); a mature compliance story in InSpec; resource-level idempotence with a dry run; strong Windows support; policyfiles make the code set reproducible.
- **Costs.** Ruby capability is now a hiring and review requirement; non-engineer review of a cookbook is hard; the control plane is being repositioned onto a platform with a SaaS option; and the community's centre of gravity (Cinc, Chef 360 migration posts) is visibly shifting.

### 5.7 Convergence semantics under failure

- Chef has two failure points that matter: an exception during the **compile** phase (before any resource runs) and an exception during **converge** (after some resources have already run). The first is clean; the second leaves a partially converged node, exactly as in Puppet and Ansible.
- There is no rollback. The run report shows which resources converged and which did not; the next run retries the whole resource collection.
- `--why-run` is a dry run, not a plan with an approval gate; it evaluates resources and reports intended actions, and resources must implement why-run support for it to be meaningful.
- Search and attributes are part of the execution model: recipes can query the server for other nodes' attributes, which is powerful and makes the server a read-dependency of every run (and a source of surprising coupling between nodes).
- The transition to Chef 360 changes the failure domain, not just the deployment model: when the control plane is a hosted platform, a loss of connectivity to that platform is an estate-wide pause for policy fetches and reports, and the bank's resilience testing must include it.

---

## 6. SaltStack: The Bus, the Master, and the Minion

Salt's bet is speed through a persistent, authenticated message bus. A master publishes jobs; every minion subscribed to the right target executes and returns. There is no per-host SSH handshake, no agentless copying: the minions are already connected. On top of that remote-execution engine Salt layers states (SLS files), grains (facts), pillars (targeted data, including secrets), a reactor that triggers jobs on events, and returners that send results anywhere. It is the only one of the four whose primary identity is a remote-execution framework with configuration management as a feature.

### 6.1 The model

- **Master and minion.** Minions hold a key pair and are authenticated to a master; the master holds the matching keys and its own key pair. The default transport is **ZeroMQ**, with a TCP transport that supports TLS and a WebSocket transport ([Salt transports](https://docs.saltproject.io/en/latest/topics/transports/index.html), checked 2026-12-15). The master's publication interface defaults to port **4505** ([Salt master configuration](https://docs.saltproject.io/en/latest/ref/configuration/master.html), checked 2026-12-15); results return on the request server, 4506. RAET, an experimental transport from Salt's earlier history, no longer appears in the current transport documentation (checked 2026-12-15).
- **Grains and pillars.** Grains are facts about the minion (OS, interfaces, custom data) and are cached; pillars are data targeted at minions, resolved on the master, and delivered to the minion. Pillars are where secrets usually live, which makes the master's pillar tree a secret store and the master itself the highest-value asset in the estate.
- **State SLS.** States declare resources (`pkg.installed`, `file.managed`, `service.running`) with requisites (`require`, `watch`, `onchanges`). `state.apply` is a converge; `test=True` is Salt's dry run ([Salt state testing](https://docs.saltproject.io/en/latest/ref/states/testing.html), checked 2026-12-15).
- **Salt-ssh.** An agentless mode that drives a target over SSH using a thin bootstrap ([Salt-ssh user guide](https://docs.saltproject.io/salt/user-guide/en/latest/topics/salt-ssh.html), checked 2026-12-15). It is the escape hatch for appliances and network devices, not the main design — the bus is the main design, and the lighter-than-Ansible comparison of Salt-ssh belongs to [lightweight-config-mgmt-analysis.md](lightweight-config-mgmt-analysis.md).
- **Events.** The master's event bus feeds the reactor, so Salt can respond to a minion event (a service fails, a file changes) by launching a job. None of the other three ships an equivalent in the core model.

### 6.2 The VMware phase, corrected

The commonly cited "2019" date for VMware's acquisition of SaltStack is wrong. VMware's own publication is titled "Intent to Acquire SaltStack" and sits under the 2020 path; the earliest Wayback capture of that page is **29 September 2020** ([VMware, archived](https://web.archive.org/web/20210128032135/https://www.vmware.com/company/news/updates/2020/intent-to-acquire-saltstack.html), checked 2026-12-15). VMware's Form 10-K for fiscal 2021 then records the close and the price: "During the third quarter of fiscal 2021, VMware completed the acquisition of SaltStack, Inc. … The total purchase price, net of cash acquired, was $51 million" ([SEC filing](https://www.sec.gov/Archives/edgar/data/1124610/000112461021000015/vmw-20210129.htm), checked 2026-12-15). VMware's fiscal Q3 2021 ended 30 October 2020. A VMware 8-K filed 24 November 2020 also lists "VMware acquired SaltStack" among the quarter's events ([SEC filing](https://www.sec.gov/Archives/edgar/data/1124610/000112461020000058/pressreleasefinancials.htm), checked 2026-12-15).

### 6.3 Broadcom, and what Salt looks like in 2026

Broadcom completed its acquisition of VMware on **22 November 2023** ("Broadcom Completes Acquisition of VMware", Form 8-K exhibit 99.1, [SEC filing](https://www.sec.gov/Archives/edgar/data/1730168/000114036123054354/ef20015100_ex99-1.htm), checked 2026-12-15). Salt thus passed under Broadcom without a separate transaction. The project's subsequent state is best read from its own release record, which I checked directly:

- The Salt Project site is live and still presents Salt as "an open-source automation framework" ([saltproject.io](https://saltproject.io/), checked 2026-12-15).
- **3008** shipped as a new LTS line: 3008.0 on **27 May 2026**, with point releases through 3008.6 on **1 December 2026** ([GitHub releases](https://github.com/saltstack/salt/releases), checked 2026-12-15).
- On **1 December 2026** the project shipped 3006.31 LTS, 3007.18 STS and 3008.6 LTS, described as security releases fixing **22 CVEs** ([Salt Project blog](https://saltproject.io/blog/), checked 2026-12-15).
- Broadcom's commercial edge is visible in the product surface: the "Salt for VCF" component APIs in VMware Cloud Foundation 9.1.1 expose Salt to customers for managing the VCF stack ([Salt for VCF tooling, 4 November 2026](https://saltstack.github.io/salt-for-vcf), checked 2026-12-15). That is a Broadcom productised use of Salt, not a community fork.
- I found **no OpenVox-style community fork** of Salt in this pass, and no widely publicised governance revolt surfaced in the sources I checked. That is a negative finding, not proof of absence; §16 records it as such. The continuing releases are the stronger signal: the project was not abandoned.

### 6.4 Licence

Apache 2.0 (verified in `LICENSE`, 2026-12-15), unchanged. Commercial support and the VCF-specific packaging sit with Broadcom.

### 6.5 What the design implies

- **Strengths.** A single command reaches the whole estate at once; event-driven automation is native; the bus is efficient for high-frequency, many-target jobs; salt-ssh covers the agentless edge; states give idempotence when written with requisites.
- **Costs.** The master is a concentration of authority and a high-value target; the estate's trust is asymmetric and total (a minion accepts its master); the module surface is huge, which is power and patch burden; the security record includes a critical bus vulnerability (§9); and the project's corporate home is a semiconductor and infrastructure-software company whose commercial attention is on VCF.

### 6.6 Execution semantics under failure

- Salt returns a job result per minion. A minion that is down or unreachable simply does not return; the master reports the missing return rather than a failure, and the operator has to notice the gap. That is a different evidence model from a run report per node: presence of a return is the health signal.
- State runs honour requisites; a failed requisite blocks the dependent states, but independent states on the same minion still run. `state.apply test=True` gives a dry run, and `--retcode-passthrough` controls how failures surface to a pipeline.
- There is no rollback; a partially applied state leaves a partially configured minion until the next highstate.
- The reactor can launch jobs in response to events, which means failures can trigger automation — and automation can trigger more events. Salt estates need guards against loops and against a single minion's event storm affecting the master's event bus.
- At large scale a syndic (a master of masters) is the standard answer to master fan-out; that adds a tier whose failure partitions the estate's reach, and whose trust model needs the same treatment as the master.

---

## 7. The Head-to-Head Table

The table is split in two because ten columns in one row is unreadable, and because the first five columns are architectural while the second five are operational outcomes. Read the first table as *what the system is*; the second as *what you get for it*.

### 7.1 Architecture

| Tool | Agent model | Transport | Language | Ordering | Model | First thing that binds at scale |
|---|---|---|---|---|---|---|
| **Ansible** | None by default; a module is copied and executed per task | SSH (WinRM on Windows); push from control node | YAML playbooks + Jinja2 | Authored task order; per-task barrier across the batch | Execute | Outbound connections and control-node capacity (default forks: 5) |
| **Puppet** | Resident agent; pulls a compiled catalog | HTTPS, agent-initiated | Puppet DSL | Derived from the resource graph | Converge | Catalog compilation and PuppetDB capacity |
| **Chef** | Resident chef-client; pulls policy, compiles locally | HTTPS, client-initiated | Ruby (resource DSL) | Resource collection order (as compiled) | Converge | Chef Infra Server fan-in, database and search |
| **SaltStack** | Resident minion; commanded over a bus | ZeroMQ pub/sub (TCP/WebSocket alternatives) | YAML SLS + Jinja2 | State requisites; CLI jobs run in parallel | Execute + converge | Master bus, key management and return handling |

### 7.2 Operational outcomes

| Tool | Idempotency guarantee | Testability | Windows | Secrets | Dry run / plan |
|---|---|---|---|---|---|
| **Ansible** | Per module, not per engine; `shell`/`command` break it unless guarded | Check mode; lint and Molecule in the ecosystem | WinRM; native modules | Ansible Vault (shared password, optional vault IDs) | `--check` (module-dependent) |
| **Puppet** | Engine-level: provider compares and corrects each resource | `--noop`; rspec-puppet and acceptance tests in the ecosystem | First-class agent and providers | Hiera data on the master; `hiera-eyaml` community plug-in for encryption | `puppet agent --noop` |
| **Chef** | Per resource, with Ruby able to step outside it | Why-run; ChefSpec, Test Kitchen, InSpec | First-class client | Encrypted data bags (shared secret) or external secret stores | `chef-client --why-run` |
| **SaltStack** | Per state module; requisites express dependency; `cmd.run` escapes | `test=True`; module tests in the project | Supported minion | Pillar (targeted data held on the master) | `state.apply test=True` |

Two things are worth saying plainly, because the table flatters everyone. First, **"idempotent" is a property of the code, not the product**, in all four. Puppet and Chef can be made non-idempotent by an `exec` or a `ruby_block`; Ansible can be made reliably idempotent by review and `creates`/`changed_when` guards. The architecture only changes how hard the default is to violate. Second, **"testability" is mostly an ecosystem fact**. Ansible has lint and Molecule; Puppet has rspec-puppet and a long acceptance-testing tradition; Chef has the deepest built-in test chain (ChefSpec, Test Kitchen, InSpec); Salt's state testing is the weakest of the four when measured by tooling I could verify, although its module test suite is real. None of these observations are benchmark claims; they are about what ships.

---

## 8. Scale and Performance: What Is Actually Knowable

I am going to refuse the usual table. There are no honest, portable node-count ceilings in this space, because the answers depend on what a run does, how long it takes, how many changes it makes, the hardware, the network latency, and whether the run is a no-op. A number quoted without those parameters is marketing. What I can do is say **which component binds first** for each architecture, and what a serious evaluation should measure.

### 8.1 Where each architecture binds

- **Ansible binds on connections and on the control node.** Every task on every host is an SSH connection (unless connection reuse or pipelining is configured), and a play has a barrier between tasks: the next task starts only after the batch finishes the previous one. A slow host therefore stretches the play, and a large batch multiplies connection setup. The shipped `forks` default is 5; operators raise it, and the control node's file descriptors, CPU and memory become the limit. Scale-out means more control nodes (or an automation mesh) and partitioning inventory. The architecture scales horizontally by adding pushers; it does not distribute the work the way a pull design does.
- **Puppet binds on catalog compilation.** Every agent run compiles a catalog per node — per-node, because facts are in the input. Compilation is CPU-bound JVM work on Puppet Server, and PuppetDB adds storage and query load. The agent side is deliberately boring, which is why Puppet estates scale by adding compile capacity and adjusting the run interval/splay. The 30-minute default cycle and splay exist precisely to spread that load.
- **Chef binds on the Infra Server.** The server is the stateful hub: cookbook/policy artifacts, node objects, search, and the API. Chef Infra Server 15 runs on Erlang with a database behind it. Client runs fan in to the server for policy and report results; the server's ability to serve many concurrent runs and answer searches is the constraint. Unlike Puppet, most of the convergence compute is on the node, not the server — but the server is still on the critical path for every run that fetches policy.
- **Salt binds on the master and its bus.** Fan-out is the design: one publish reaches every targeted minion. That is extremely efficient for many-target, short jobs and much less so for per-host sequential work with large per-host payloads. The master must hold and validate minion keys, publish jobs, and collect returns; very large estates use a syndic hierarchy to fan out masters, which is itself an operational cost. The bus also means a failure of the master is an estate-wide stop for *new* work, even though minions keep running.

### 8.2 What to measure in a proof of concept

If a decision matters, run a proof of concept on your hardware, your network and a representative node profile — and define "representative" as the slowest, most change-heavy node you actually have, not a no-op. Measure:

1. **Time to converge a change** on one node and on a 1% cohort, including the scheduling latency of a pull model.
2. **No-op run duration** at the target cadence (this is the steady-state cost, and it is usually what saturates a master).
3. **Control-tier saturation point**: connections and CPU on the Ansible control node; compile latency and JVM/CPU on Puppet Server; API latency and database load on Chef Infra Server; publish/return throughput and master memory on Salt.
4. **Failure behaviour under partial connectivity** — what happens to the run and to the report when 10% of targets stop answering mid-run.
5. **Upgrade and certificate operations** — how long a CA rotation or a major-version upgrade blocks changes.
6. **Evidence volume** — how much per-run report data you retain, for how long, because in a regulated environment that is a storage and e-discovery decision, not a nicety.

That is the honest substitute for a node-count table. It costs a few weeks and it is the only way to answer the question for an estate that matters.

### 8.3 A note on the numbers you will see elsewhere

Vendor datasheets, conference talks and blog posts quote node counts. Some are supported by published test parameters; many are not. In this guide I have kept the two documented defaults that matter — Ansible's `forks = 5` and Puppet's `runinterval = 30m` — because both are shipped defaults verifiable in the repositories, and both are *architectural signals* (default concurrency, default enforcement cadence), not performance claims. Anything slower or faster than that, for your estate, is a measurement you have to take.

### 8.4 Fit by workload shape

Architectures are not "faster" or "slower" in general; they fit job shapes. This table is a qualitative reading of §8.1, not a benchmark.

| Workload shape | Usual fit | Why |
|---|---|---|
| Many short, parallel jobs across the whole estate ("run this now") | Salt | One publish reaches all subscribers; no connection setup per host |
| Long per-node convergence with per-node facts | Puppet or Chef | Work is on the node; the server only compiles/serves |
| Heterogeneous, low-agent-tolerance estate, orchestration and network devices | Ansible | SSH is the only common denominator; nothing to install |
| Continuous drift enforcement on long-lived VMs | Puppet (or Chef with a schedule) | The agent's recurring run is the enforcement loop |
| Event-driven response (react to a failure or a change) | Salt | The event bus and reactor are core, not an add-on |
| Bounded, auditable, operator-initiated change | Ansible | The run is the change event, and it is bounded by invocation |

---

## 9. The Security Model

Configuration management is, by construction, a system that can change every host it manages. The security question is not "is it secure" but **where the authority lives, what each node trusts, and what one compromise buys an attacker**. The four models answer that differently, and the differences matter more in a regulated bank than any feature.

### 9.1 The trust map

| Tool | Trust anchor | What a node holds | Compromise of the control tier yields | Inbound path to nodes | Where secrets live |
|---|---|---|---|---|---|
| **Ansible** | SSH credentials on the control node | Authorised key (or password) for the automation user; `sudo` rights | Command execution on every reachable host as the automation user; all Vault secrets | SSH/WinRM from control node to targets | Vault (encrypted at rest); decrypted on control node |
| **Puppet** | The master is the certificate authority | Agent certificate and private key | Ability to issue certificates and serve catalogs to all agents: estate-wide enforcement control | None required from the control tier (agents dial out) | Hiera on the master; plaintext unless encrypted with eyaml |
| **Chef** | Chef Infra Server plus client keys; a shared validation credential for bootstrapping | Client private key; the validation key at build time | Register rogue nodes and serve policy: estate-wide control | None required (clients dial out) | Encrypted data bags (shared secret); node attributes on the server |
| **SaltStack** | The master's key and the accepted minion keys | Minion key; the master's public key | Command execution on every accepted minion | Bus ports 4505/4506 to the master | Pillar, resolved and held on the master |

### 9.2 What each model means in practice

**Ansible: the blast radius is the key ring.** The control node holds credentials for everything it can reach. That is simple, auditable in principle (one place to look) and catastrophic in failure: a compromised control node, or a stolen laptop with the SSH key and the Vault password, is a path to every host in the inventory. Mitigations are real but operational: dedicated automation users, per-inventory keys, privilege escalation limited to specific commands, Vault IDs separating environments, and — if you buy the control plane — credential brokering so that SSH keys never sit on the operator's workstation. Without the control plane, the security posture is exactly the posture of your SSH key management, and most organisations' SSH key management is the least governed part of their privileged access story. Agentless means no agent to patch and no certificate to revoke; it also means the trust relationship is the one you have had since 1995 and rarely audit.

**Puppet: a private PKI is the security model.** Each agent has a certificate; the master is the CA; the agent initiates the connection, so no inbound port is needed. That is a stronger network posture than push: a node behind a firewall can be managed without opening a hole to it. The corresponding risk is concentrated in the CA. If the master is compromised, the attacker can issue certificates and serve arbitrary catalogs, and every node will converge to the attacker's desired state at its next run. Puppet's mitigations are certificate autosigning policies (which must be restrictive), certificate revocation, and protecting the master as a Tier-0 system. The catalog also contains the resolved values from Hiera, so secrets that reach a node's manifest pass through the master's memory and disk.

**Chef: the server is a node-identity authority.** Clients authenticate with per-node keys to the Infra Server; the server authorises policy and stores node data. The much-discussed weak point is the bootstrap: a validation key shared across a fleet lets anyone who obtains it register a node. Operationally, the validation key must be rotated, scoped, and retired, and policyfiles reduce but do not eliminate the need. Encrypted data bags use a secret that must be distributed to nodes; any node with the secret can decrypt any bag it can fetch, so the encryption protects data at rest on the server and in transit to nodes, but not against a compromised node. The 2026 transition of the control plane to the Chef 360 platform adds a new question: which data leaves the bank's network boundary, and under which residency commitments.

**Salt: the bus is the authority.** Minions accept commands from the master they are accepted by; the master is the only source of truth. That is the most centralised model of the four and the most efficient. It also means the master is a single point whose compromise is total, and whose exposure to a network is a direct path to every minion. The 2020 record is the illustration: **CVE-2020-11651** (CVSS 9.8, critical) and **CVE-2020-11652** (CVSS 6.5) were in the default ZeroMQ communication channel; both were published on 30 April 2020 ([NVD 11651](https://nvd.nist.gov/vuln/detail/CVE-2020-11651), [NVD 11652](https://nvd.nist.gov/vuln/detail/CVE-2020-11652), checked 2026-12-15). Salt's own advisory notes that the vulnerability was "easily exploitable if a Salt Master is exposed to the open internet" ([Salt Project advisory](https://saltproject.io/blog/2020-04-21-advisory/), checked 2026-12-15). The lesson is not that Salt is uniquely insecure — it is that a master which can command an estate must never be reachable from an untrusted network, and that a bus protocol is a security boundary like any other. Salt's lighter-than-Ansible advocates rarely lead with this.

### 9.3 Secrets handling, compared

- **Ansible Vault** encrypts values with a password; everyone who runs the playbook needs the password (or a vault identity). Rotation is a re-key of the vault, and the blast radius of the password is every secret in that vault. Fine for small teams, awkward for separation of duties; the enterprise control plane's credential store is the usual answer.
- **Puppet Hiera + hiera-eyaml** keeps data on the master and encrypts individual keys with a keypair, so the master can hold ciphertext and only the node that needs a value gets it — but the master still resolves and transmits it. Hiera's own data can be plaintext YAML; "we use Hiera" is not a secrets-control statement.
- **Chef encrypted data bags** encrypt bag items with a shared secret (a file on each node). It is simple and widely deployed; its weakness is the shared secret and the fact that any node with the secret can decrypt any item it can fetch. External secret managers (Vault, cloud secret stores) are the modern alternative.
- **Salt pillar** is targeted data computed on the master and delivered to matching minions; it is the most centralised secret store of the four and the one most dependent on master integrity. A targeting mistake in the top file, or a compromised master, exposes pillar data; the pillar tree is a crown-jewel file system.

### 9.4 What this means for a regulated bank

Four implications follow for any bank, and they are the same four regardless of which tool is chosen:

1. **The control tier is a Tier-0 system and must be run as one.** It should sit in the privileged-access schema, have a named owner, be covered by the bank's change-management policy, be logged to the SIEM, and have a tested break-glass procedure. A control server that can reconfigure every host is more sensitive than most of the hosts.
2. **Segregation of duties must be enforced by identity, not by convention.** The person who authors the change, the person who approves it and the identity that executes it should be three distinguishable actors. Ansible can express this only with the control plane's RBAC; Puppet with environment deployment rights; Chef with policy upload rights; Salt with the master's access — and in the agentless case, with the SSH keys, which is the weakest link.
3. **The evidence trail is part of the security control.** For an audit you need to show who changed what, when, with what authority, and what the node looked like after. A run report is evidence only if it is retained, time-stamped and tamper-evident. This is where pull models have an inherent advantage: a report per node per run is a continuous record, while a push model's evidence is a job log per execution and silence between executions.
4. **Certificate and key lifecycle is a control, not a chore.** Puppet's CA, Chef's client keys and validation key, Salt's master/minion keys and Ansible's SSH keys all have rotation, revocation and escrow requirements. The bank's key-management standard should name the control tier explicitly; most do not.

### 9.5 Four compromise scenarios

The trust map becomes concrete when you ask "what does the attacker do next?" These are design consequences, not predictions.

| Scenario | Ansible | Puppet | Chef | Salt |
|---|---|---|---|---|
| **Control tier is compromised** | The key ring gives execution on reachable hosts; Vault material decrypts secrets at the point of use | The CA can issue certificates and the server can serve catalogs; every agent converges to the attacker's state at its next run | The server can serve policy and register nodes; node keys and data bags are exposed | The master can command every accepted minion; pillar data is readable |
| **One node is compromised** | The node holds an authorised key (if the same automation key is reused) and any secrets it was sent | The node holds its own certificate and its latest catalog (with resolved Hiera values) | The node holds its client key, possibly the validation key, and data-bag secrets | The node holds its minion key and its pillar |
| **Bootstrap credential leaks** | An SSH password or a shared key lets the attacker reach hosts directly | An autosign policy that is too broad lets the attacker enrol a rogue node | The validation key lets the attacker register rogue nodes | A leaked minion key lets the attacker impersonate that minion to the master |
| **Supply chain** | A malicious collection or module runs with the playbook's privileges | A malicious module or a compromised master build | A malicious cookbook, cookbook dependency, or gem | A malicious state/execution module or a compromised master package |

The mitigations are architectural, not product features: separate credentials per environment and per function; no shared validation key or autosign wildcard; short-lived credentials where the control plane supports them; log every control-tier action to a SIEM the control tier cannot edit; and rehearse the "master is down or compromised" runbook.

---

## 10. Cost and Licensing in 2026

Licence cost is the smallest number in most of these business cases, and the one most likely to be quoted out of context. The larger numbers are people, control-plane infrastructure, and the audit and evidence machinery. This section gives the licence facts that can be verified, then states why any total-cost figure here must be an order-of-magnitude planning range.

### 10.1 What is actually open source, and under what licence

| Tool | Source licence (verified 2026-12-15) | Free tier in 2026 | Commercial tier | What the commercial tier adds |
|---|---|---|---|---|
| **Ansible** | GPLv3 (`ansible/ansible` `COPYING`) | `ansible-core` engine and CLI | Red Hat Ansible Automation Platform (subscription) | Control plane, RBAC, credential brokering, scheduling, job records, support, certified content |
| **Puppet** | Apache 2.0 (`puppetlabs/puppet` `LICENSE`) | Puppet Core, free up to 25 nodes under an EULA; OpenVox (community, Apache 2.0) | Puppet Enterprise | Enterprise features, compliance content, support, higher node counts |
| **Chef** | Apache 2.0 (`chef/chef` `LICENSE`) | Source is open; Cinc publishes Apache-2.0 builds; commercial distributions follow Progress terms | Chef 360 platform (SaaS and self-hosted) | Platform features, compliance, support, hosted control plane |
| **SaltStack** | Apache 2.0 (`saltstack/salt` `LICENSE`) | Upstream Salt Project | Broadcom commercial support and Salt for VCF | VCF-integrated APIs, support, productised packaging |

Three clarifications, because licence claims in this space are routinely overstated:

- **"Apache 2.0" describes source, not every binary.** Puppet changed the distribution model for its own builds in 2025 (private hardened repository, EULA, 25-node free cap) while leaving the repository licence at Apache 2.0. Chef's source is Apache 2.0; the Cinc project exists to publish Apache-2.0 binaries of the same projects because the commercial line sits alongside them. The correct licence review question is "which artifact, under which terms", not "which project".
- **GPLv3 for ansible-core has different consequences from Apache 2.0.** GPLv3 is a copyleft licence: using ansible-core internally to manage your own infrastructure is not distribution, but redistributing a modified ansible-core triggers source obligations. Most banks never distribute it; they should confirm that their internal "platform" does not. Collections have their own licences and must be checked individually.
- **Open source is not a support model.** OpenVox, Cinc and the Salt Project are community-maintained or vendor-influenced projects with no bank-grade SLA that I could find in this pass (§16). If a regulator asks who is accountable for a patch timeline, the answer is a contract, not a repository.

### 10.2 What the free tiers actually gate

Puppet's 25-node cap is the sharpest example: "Puppet Core offers free access to Puppet desired state automation (up to 25 nodes)" ([puppet.com/community](https://www.puppet.com/community), checked 2026-12-15), with higher capacity requiring a commercial licence per the November 2024 announcement. A 500-node Puppet estate that previously ran the open-source packages for free is now, in practice, either a Puppet commercial customer or an OpenVox estate. That is a real and deliberate change in the cost curve, and it is why a Puppet renewal in 2026 is a different conversation from 2019.

For Chef, the free/commercial boundary is less about node counts and more about which product is the control plane: the classic Chef Infra Server is being transitioned to Chef 360, which is a commercial platform. The retirement trajectory is the cost event to model, not a list price.

### 10.3 Why a TCO figure must be a planning range

There are no public list prices for the enterprise tiers that I could verify, and even if there were, the quote depends on node count, terms, and the bundle. More importantly, licence fees are usually a minority of the real cost. The cost drivers, in order of how often they are underestimated:

1. **Engineering time to author and review configuration** — the DSL learning curve, plus the review discipline that keeps idempotence true. This is the largest line and it never appears in a vendor quote.
2. **Control-tier infrastructure and its resilience** — Puppet compile masters and PuppetDB, Chef Infra Server and its database, a HA Salt master, Ansible control nodes or AAP's mesh. These are Tier-0 systems and get Tier-0 treatment (patching, backup, DR, monitoring).
3. **Identity, PKI and secrets** — certificate lifecycle, key custody, vault operations, privileged access management. Pull models force this to be designed; push models let it be neglected until audit.
4. **Evidence and reporting** — retention, SIEM integration, auditor access, re-certification cycles.
5. **Upgrade cadence** — each tool releases security fixes on its own schedule (Salt shipped a 22-CVE release in December 2026; Ansible shipped point releases for its 2.20, 2.21 and 2.22 branches on 30 November 2026; Chef and Puppet both ship clients and servers). Windows, appliances and custom modules make each upgrade a project.
6. **Migration and dual-running**, which is the subject of §13.

So: if a business case contains a five-year TCO for any of these, the number must be labelled **"planning range, not a quote"**, with the assumptions written down — node count, control-tier hardware, FTE allocation, support tier, migration scope. I am not going to print a currency figure I cannot source; doing so would make this guide less useful, not more.

### 10.4 A licence and provenance checklist for procurement

Before any of these goes on a bank's approved-software list, the following should be answered in writing, because in 2026 the licences are the stable part and the distribution and ownership are not:

1. **Which artifact is licensed, under which instrument?** Repository licence, package EULA and support agreement are three different documents. Name the one that governs the binary you will run.
2. **What is the free-tier limit, and what happens when you exceed it?** Puppet Core has an explicit 25-node cap in 2026; Chef and Salt terms are less publicly stated, which is itself a reason to ask.
3. **Who is the maintainer of the version you are pinning, and where is the source?** For Puppet, the answer determines whether you are on a vendor build or OpenVox; for Chef, whether you are on Progress's build or Cinc's.
4. **What is the escalation path and the patch SLA?** "Community" is not an SLA. Ask for the committed time-to-patch for a critical CVE and the named escalation contact.
5. **What changes on acquisition or divestiture?** Two of the four have changed owners twice in a decade. Ask for the assignment clause and the escrow terms.
6. **Does the commercial control plane require data to leave the bank's network?** This is the Chef 360 question, and it should be answered before the architecture is chosen, not after.

---

## 11. The 2026 State of Play

Ownership is a proxy for the question every architect is really asking: *will the thing I standardise on be maintained on the same terms in five years?* Here is the timeline, every date checked at source.

| Date | Event | Source |
|---|---|---|
| 16 Oct 2015 | Red Hat announces agreement to acquire Ansible | [Red Hat press release](https://www.redhat.com/en/about/press-releases/red-hat-acquire-it-automation-and-devops-leader-ansible) |
| 15 Oct 2015 | Red Hat completes the Ansible acquisition | [Red Hat 10-Q](https://www.sec.gov/Archives/edgar/data/1087423/000119312516424883/d23109d10q.htm) |
| 9 Jul 2019 | IBM closes its acquisition of Red Hat | [IBM Form 8-K exhibit](https://www.sec.gov/Archives/edgar/data/51143/000095014219001515/eh1900893_ex9901.htm) |
| 8 Sep 2020 | Progress announces agreement to acquire Chef for $220M | [Progress 8-K exhibit](https://www.sec.gov/Archives/edgar/data/876167/000087616720000123/chefpressrelease.htm) |
| 29 Sep 2020 | VMware announces intent to acquire SaltStack | [VMware page, archived](https://web.archive.org/web/20210128032135/https://www.vmware.com/company/news/updates/2020/intent-to-acquire-saltstack.html) |
| 6 Oct 2020 | Progress completes the Chef acquisition | [Progress 8-K exhibit](https://www.sec.gov/Archives/edgar/data/876167/000087616720000151/progress_chefclosing.htm) |
| Q3 FY2021 (ended 30 Oct 2020) | VMware completes the SaltStack acquisition, $51M | [VMware 10-K](https://www.sec.gov/Archives/edgar/data/1124610/000112461021000015/vmw-20210129.htm) |
| Apr 2022 | Perforce announces agreement to acquire Puppet | [Perforce completion release](https://www.perforce.com/press-releases/perforce-completes-acquisition-puppet) (refers to the April announcement) |
| 18 May 2022 | Perforce completes the Puppet acquisition | [Perforce press release](https://www.perforce.com/press-releases/perforce-completes-acquisition-puppet) |
| 22 Nov 2023 | Broadcom completes its acquisition of VMware | [Broadcom 8-K exhibit](https://www.sec.gov/Archives/edgar/data/1730168/000114036123054354/ef20015100_ex99-1.htm) |
| 7 Nov 2024 | Puppet announces private binaries, EULA, 25-node free cap for 2025 | [Puppet blog](https://www.puppet.com/blog/open-source-puppet-updates-2025) |
| 21 Jan 2025 | First OpenVox release (8.11), Vox Pupuli fork | [Vox Pupuli blog](https://voxpupuli.org/blog/2025/01/21/openvox-release/) |
| 26 Nov 2025 | Chef announces Chef Infra Server transition to Chef 360 | [Chef blog](https://blog.chef.io/blog/chef-infra-server-transitions-to-chef-360-platform) |
| 2026 | Ansible 2.22.1 (30 Nov), Chef Infra Client 19.3.15 (22 May), Puppet Core docs 8.22.4, Salt 3008 LTS (27 May) and 3008.6 (1 Dec), OpenVox 9.5.0 (19 Nov) | linked in §§3–6 |

### 11.1 Ansible: steady, with the platform doing the evolving

`ansible-core` remains on a regular, multi-branch release cadence: 2.22.1 on 30 November 2026, with releases for the 2.21 and 2.20 branches published the same day ([GitHub releases](https://github.com/ansible/ansible/releases), checked 2026-12-15). Ownership is stable (Red Hat, inside IBM since 2019). The ongoing question is not whether the engine survives — it is whether an organisation should run the engine alone or the Automation Platform, which is a cost and governance question rather than a survival question, and is owned by [ansible_vs_ansible_tower_guide.md](ansible_vs_ansible_tower_guide.md).

### 11.2 Puppet: two provenance paths

This is the most changed of the four. The public `puppetlabs/puppet` repository's most recent release is still **8.10.0, 22 October 2024** ([GitHub releases](https://github.com/puppetlabs/puppet/releases), checked 2026-12-15), which is consistent with the announced slowdown in public commits; meanwhile the Puppet Core documentation is at **8.22.4** (checked 2026-12-15), because vendor builds moved to a private repository. A buyer now chooses between vendor Puppet Core/Enterprise and community OpenVox — a fork with a first release in January 2025, a 9.x line since October 2026, active security releases, and no vendor SLA. Both are the same model and the same language; they are not the same supply chain. For a bank, that is a board-level question about software provenance, not an engineering preference.

### 11.3 Chef: maintenance plus repositioning

Chef Infra Client 19.3.15 (22 May 2026) and Chef Infra Server 15.10.114 (25 June 2026) show a maintained product line. The November 2025 announcement that Chef Infra Server is transitioning to Chef 360, and the Cinc project's statement that the server is being retired in favor of Chef 360, show a repositioning of the control plane. A Chef customer should read those two facts together: the engine is alive, the server's future is a platform migration, and the platform is commercial.

### 11.4 SaltStack: alive under Broadcom, commercially pointed at VCF

The Salt Project shipped a new LTS line (3008) in May 2026 and a 22-CVE security release across three branches on 1 December 2026; the project site is live. Broadcom's Salt activity is concentrated in VMware Cloud Foundation ("Salt for VCF" APIs in VCF 9.1.1, November 2026). There is no OpenVox-style fork that I could find. The honest reading is: the project is maintained, the community release process works, and the commercial gravity has moved to Broadcom's private-cloud stack. An enterprise using Salt outside VCF should confirm support terms directly.

### 11.5 What I am deliberately not measuring

I have not quoted download counts, GitHub stars, forum post volumes or "community size". They are easy to find, hard to date, trivial to game, and they do not answer the operational question. Release records, repository activity and named filings do.

### 11.6 Supply-chain questions for 2026

For each vendor and each community project, the questions I would put in the file are:

- **Who controls the release artifact?** Puppet: Perforce (Puppet Core/Enterprise) or Vox Pupuli/OpenVox contributors. Chef: Progress (commercial) or Cinc (community build). Salt: Broadcom-controlled upstream. Ansible: Red Hat.
- **Where does the source live, and does the release map to it?** The Puppet gap between the public repo's 8.10.0 and the vendor's 8.22.x is the concrete case to ask about.
- **How fast were the last three critical security releases, and who signed them?** Salt's public 22-CVE advisory and OpenVox's security blog posts are checkable examples.
- **Is there a fork, and what would trigger it?** Puppet already answered this question in practice; the others have not.
- **What is the exit plan if the vendor changes terms again?** For Puppet, OpenVox is the plan; for Chef, Cinc; for Salt and Ansible, there is no equivalent fallback I could verify.

---

## 12. The Case Against All Four

A comparison guide that cannot argue against its own subject is a brochure. So here is the strongest case that, for an increasing share of estates, the correct answer to "Ansible vs Chef vs Puppet vs SaltStack?" is **none of them**.

### 12.1 The immutable-infrastructure argument

If a server is a build artifact — an image produced by a pipeline, tested, signed and deployed — then converging it at runtime is a category error. You bake the image (Packer, or a container image), you replace the instance when it drifts or when a patch lands, and you never let anything mutate it in place. In that world the configuration management tool has two possible roles: a build-time provisioner (running inside the image build, where it competes with shell scripts and cloud-init) or a runtime agent (which you should not install, because the node is read-only by policy).

This is not a fringe view. It is the operating model of most container platforms and a large share of cloud-native VM fleets. Where it applies, the honest verdict is that **a runtime convergence agent is overhead you are choosing to carry**: a control plane to patch, a CA to run, a 30-minute cycle enforcing a state that should have been baked. Ansible's agentless model fares best here, because a build-time playbook is a legitimate use and leaves nothing resident; but even Ansible's value shrinks to the bake.

### 12.2 The Kubernetes argument

Kubernetes ships a reconciliation loop. A controller watches desired state (usually a CRD), compares it with observed state, and acts; operators extend that pattern to databases, queues and appliances. Add admission control and policy engines and you have declarative configuration, continuous enforcement, drift detection, and an API for change — inside the platform, with no SSH, no agent, no catalog compiler, and no run-list.

For anything that runs in Kubernetes, a node-level CM tool is the wrong layer. It cannot reason about a Pod's desired state, it has no admission hook, and its agents would be managing the node underneath a scheduler that is already managing the workload. The CM tool's remaining job is the node fleet itself — and if that fleet is managed by the cloud provider's node images and a bootstrap token, the job is close to zero.

### 12.3 The GitOps argument

GitOps (Flux, Argo CD, and their cousins) makes git the source of truth and a controller the applier, with continuous drift detection and reconciliation. It is, in effect, the pull model taken to its conclusion: the thing that applies state is always running, always comparing, and always reporting — and the change record is a commit with a review and a signature. For application and cluster configuration, this is a better fit than any of the four: the unit of change is a manifest, the evidence is the git history plus controller events, and the operator never runs a playbook by hand.

GitOps does not cover the OS layer, and the four tools still have a role on the node. But it removes the largest historical use case for "configuration management as deployment": shipping application configuration via Chef, Puppet or Ansible runs. Where GitOps is the deployment mechanism, the CM tool is reduced to node baseline and patching — a smaller, less strategic footprint.

### 12.4 The serverless argument

Serverless has no host to converge. The runtime is managed, the scaling unit is an invocation, and configuration is code plus IaC plus platform policy. None of the four has a meaningful role. Where a bank's new workloads are functions and managed services, the CM estate is legacy surface, not future surface.

### 12.5 Where each is now the wrong default

Said bluntly, and each statement is conditional on the estate described:

- **Ansible is the wrong default** when the requirement is *continuous drift enforcement* on a large, long-lived Linux fleet and nothing but Ansible. It can be scheduled, but a task list run on a cron is not a convergence engine: it finds drift only when it runs, and it reports only what it looked for. Ansible is the right default for orchestration, network devices, one-off and break-glass operations, and heterogeneous estates with low agent tolerance — not for "keep 10,000 VMs in a known state at all times".
- **Puppet is the wrong default** for a Kubernetes-native estate with immutable images. You would be running a compile master, a CA and a 30-minute cycle to enforce state on nodes that should be replaced rather than repaired. It is also the wrong default where the organisation cannot staff a Ruby/DSL review function, because a Puppet failure mode is a catalog that compiles and does the wrong thing everywhere.
- **Chef is the wrong default** where there is no Ruby capability and the workload is image-based. The 2026 control-plane transition makes it additionally wrong for an organisation that cannot accept a SaaS control plane or a platform migration in the next two years. It remains a strong default where complex, computed orchestration inside convergence is the requirement, and where InSpec compliance evidence is central.
- **SaltStack is the wrong default** where the estate does not need event-driven remote execution at scale, and where the master cannot be defended as a Tier-0 system. The bus is its advantage and its exposure; if you are not using the reactor and the fan-out, you are carrying the risk without the payoff. It remains compelling for large, homogeneous, high-frequency operations and for VCF-centric estates.

### 12.6 The counter-case, printed with equal weight

The case against all four is strong for greenfield, cloud-native, image-based estates. It is weak for the part of the bank that actually runs the bank: the core banking platform on VMs, the database clusters, the AIX and Solaris estates, the network appliances, the branch servers, the middleware that predates containers, and the regulatory obligation to produce a per-node record of configuration state. Those systems are not going to be rebuilt as operators because a platform team prefers GitOps. They will be patched, configured, audited and re-certified for years, and they need a system that can do that with evidence. The four tools are not obsolete; they are being confined to the layer where they remain the right answer — and the mistake is to apply the cloud-native verdict to the whole estate, or the legacy verdict to the new one.

### 12.7 The estate-type shortcut

This is not a selection guide — §17's decision procedure is the selection guide — but it is the shortest honest summary of where the anti-case bites:

| Estate type | Are the four still the right layer? | Consequence |
|---|---|---|
| Kubernetes-native applications, immutable images, managed nodes | Mostly no | GitOps and operators; the four are at most a build-time tool |
| Cloud VMs built from images and replaced on patch | Partly | Bake with a provisioner; runtime agents only for the exceptions |
| Long-lived Linux VMs, databases, middleware, appliances | Yes | Convergence plus evidence remains the correct pattern |
| Windows-heavy estate with legacy dependencies | Yes | Agent-based models (Puppet/Chef) have the stronger story; Ansible's WinRM is viable |
| Branch and edge estate, constrained network, no inbound | Yes, if pull | The agent dials out; Salt-ssh or Ansible for the appliances |
| Estate with a regulator asking for per-node configuration evidence | Yes | Pull models have the evidence advantage; plan retention |

---

## 13. Migration Reality

Migrations between these tools are usually sold as syntax conversion. Syntax is the easy part. The hard parts are the invariants the old system provided silently: ordering, idempotence, continuous enforcement, secrets resolution, certificate identity and the audit record. A migration that ports the files but not the invariants produces an estate that looks converted and behaves worse.

### 13.1 The paths that actually happen

| Path | What is rewritten | What is lost unless replaced | The trap |
|---|---|---|---|
| **Puppet → Ansible** | Manifests to plays/roles; Hiera to vars; Facter to facts; graph order to explicit ordering | Continuous enforcement; the resource graph; catalog-level reporting | A thin playbook that runs a script loses the per-resource "unchanged" evidence that auditors relied on |
| **Puppet → OpenVox** | Little: packages, paths, certificates, module sources | Vendor support, PE-only features, the vendor's compliance content | It is a supply-chain change, not a re-architecture; test certificate and package channels first |
| **Chef → Ansible or Puppet** | Recipes to roles/manifests; custom resources; run-lists; attributes | InSpec is usually kept — it is a separate product; Ruby-in-converge logic must be refactored or dropped | Custom Ruby resources are where the real logic lives; they are the bulk of the effort, not the recipe files |
| **Chef → Chef 360** | The control plane and its integration, not the cookbooks | Self-hosted server operations; the old reporting model | This is a platform migration with data-residency questions; treat it like a SaaS onboarding, not an upgrade |
| **Salt → Ansible** | States to plays; pillar to vars; grains to facts; reactors to event-driven automation elsewhere | The bus and event reactivity; the single-command estate-wide fan-out | The reactor is often load-bearing and has no direct equivalent; find it before you commit |
| **Ansible → Puppet or Chef** | Task lists to resources; explicit order to a graph or a compiled collection | Flexibility to script arbitrary steps | Moving *towards* convergence is harder than moving away from it: every shell task must be justified or replaced |

### 13.2 What is always underestimated

1. **The idempotence audit.** Every `shell`, `command`, `exec` and `ruby_block` in the old estate has to be classified: genuinely idempotent with guards, or a one-way action that needs a different design. This is manual, slow, and cannot be automated reliably.
2. **Secrets re-placement.** Vault → Hiera → data bags → pillar are not equivalent stores; the access model changes, and every secret has to be re-issued or re-encrypted. Certificate and key rotation is usually entangled with this.
3. **Inventory and CMDB reconciliation.** The old tool's view of the estate (nodes, groups, roles) is rarely the CMDB's view. Reconciling them is a data project.
4. **Ordering and dependency semantics.** Puppet's graph, Chef's compile order and Ansible's task order are different mental models; "port the manifest" usually means "rediscover the ordering".
5. **Windows and appliances.** The 5% of the estate that is not Linux consumes a disproportionate share of the migration effort — WinRM quirks, service restarts, old agents, appliances that only support Salt-ssh or SSH.
6. **Audit and compliance mapping.** Each control has to be re-mapped to the new tool's evidence; a control that said "Puppet reports show X" has to say something new. This is a GRC project, not an engineering one.
7. **Dual-running and cutover.** For a period both systems manage the same nodes, and they must agree. The standard pattern is: inventory and read-only discovery, then a parallel run in report-only mode, then cohort cutover, then decommission. The parallel period is where the schedule slips.
8. **The change model.** A push tool fits a change window; a pull tool fits a continuous-enforcement model. The bank's change-management process has to be renegotiated either way, because the old CAB ritual will not map cleanly onto the new evidence.

### 13.3 A planning range, labelled as such

For a mid-sized estate (a few thousand nodes) migrating between two of these tools, a **planning range of six to eighteen months** of elapsed time, with two to four engineers plus part-time compliance and security involvement, is the band I would use to start a conversation — **a planning assumption, not a measurement**, and heavily dependent on the count of custom Ruby/Puppet code, Windows coverage and the number of control owners. Any vendor or consultancy quoting a shorter band should be asked to show the idempotence audit and the compliance re-mapping in the plan.

### 13.4 Migration readiness checklist

Before committing to a date, a migration team should be able to answer "yes" to each of these. A "no" is not a veto; it is an unpriced risk.

- Inventory reconciled: every node in the old tool is in the CMDB, and every node in the CMDB is accounted for or explicitly out of scope.
- Custom code counted: number of custom resources/modules, shell escapes, and template functions that have no direct equivalent.
- Idempotence classified: every non-idempotent step either guarded, redesigned, or accepted as a one-way action.
- Secrets re-issued: a plan for each secret store, and a rotation window for credentials that cross the boundary.
- Windows and appliances scoped: a named owner and a tested path for the 5%.
- Evidence mapped: each control re-mapped to the new tool's report, with the retention period agreed.
- Parallel run designed: report-only mode, cutover cohorts, and a rollback that does not rely on the old tool still being authoritative.
- Change model agreed: does the bank's change window govern declarations or every convergence? (See §14.)
- Exit criterion written: what "migration complete" means, and who signs it.

---

## 14. A Cymbal Bank Worked Example

The following is an **illustrative scenario**, not a case study of a real institution. Cymbal Bank is a fictional mid-sized bank with a conventional regulated estate: a few thousand Linux VMs running core and channel systems, a few hundred Windows servers, a set of database clusters and network appliances, and a change-management regime that no platform team is allowed to bypass. The estate numbers below are illustrative planning assumptions, not measurements.

### 14.1 The estate and the mechanic

Cymbal Bank's production web tier — 180 Linux nodes behind a load balancer — must receive an OpenSSL patch and a configuration baseline change (cipher policy) in the same change. The bank's policy sets a **weekly production change window, Tuesday 02:00–04:00**, outside which production changes require an emergency change record. Segregation of duties requires that the **author**, the **approver** and the **executor** be different identities. The regulator's expectation (and the internal audit standard that operationalises it) is that the bank can produce, on request, evidence that every production change was authorised, applied to the intended scope, and verified — and that the production baseline held between changes.

Two of the four tools are asked to do the same job: **Ansible** (agentless push) and **Puppet** (catalog pull). Everything else about the estate is held constant.

### 14.2 Cymbal Bank on Ansible

**The change.** An engineer authors a playbook change (patch the package, write the cipher policy, validate the listener, restart the service), opens a merge request, and the change is approved in the bank's normal change process. At 02:15 on Tuesday, the executor runs the play from the automation control node (or AAP) against the web-tier inventory, in batches, with `--check` output attached to the change record beforehand. The job log shows per-host task results; a post-change compliance scan (InSpec or an internal check) produces the verification evidence. The evidence bundle is: approved change record, git commit, job log, post-change scan.

**Segregation of duties.** It is expressible: the author cannot approve, the approver cannot execute, and the executor uses a dedicated automation account rather than a personal login. But the authority that makes it real is the SSH key (or the control plane's credential store). If the executor also holds the key on a workstation, the separation is procedural, not technical. Cymbal Bank's auditors will ask to see the key custody and the PAM session logs, and they will ask who else can assume the automation account.

**The window.** Ansible fits a window well: it runs when it is invoked, finishes on completion, and the change is bounded by the invocation. The failure mode is the opposite one: **nothing happens between invocations**. A hand edit on Tuesday afternoon persists until the next scheduled run, and if the playbook is not on a schedule, it persists until someone notices. The bank therefore needs a second mechanism — a scheduled read-only compliance scan — to produce the "baseline held between changes" evidence, and that scan is a separate control with its own drift-detection gaps.

**Break-glass.** An engineer with the key can run a playbook immediately. That is operationally valuable at 03:00 during an incident, and it is also the control's weakest point: the emergency change record is created after the fact, the key holder could have done anything, and the SSH session log is the only record. Cymbal Bank's answer has to be PAM with session recording and a two-person rule for break-glass, not Ansible itself.

### 14.3 Cymbal Bank on Puppet

**The change.** The same change is a manifest/environment change merged to the production environment, approved by the change process, and deployed through the environment deployment path. Agents in the 180-node tier request their catalogs on their normal run cycle (default 30 minutes, with splay) and converge: the package resource patches, the file resource writes the cipher policy, the service resource restarts only where it changed. The evidence is a **report per node per run**, showing each resource's outcome (changed/unchanged/failed), retained in PuppetDB and exported to the bank's evidence store.

**Segregation of duties.** Structurally stronger: the author merges code, the approver approves, and the deployment identity publishes to the production environment. No engineer needs an inbound path to the node, and no human holds a per-host credential. The authority sits in the master's CA and the environment deployment rights, which means the master must be run as a Tier-0 system with its own privileged-access controls — a different control, not a weaker one.

**The window is the hard part.** A 30-minute convergence cycle does not respect a two-hour window neatly. A deploy at 02:00 reaches some agents at 02:00 and some at 02:29; a node that fails convergence will retry at its next run, possibly at 02:45 and possibly at 03:15 — the second attempt is still the same approved declaration, but it lands after the window closes. Cymbal Bank has two honest options: treat the *baseline* as a standing approved change (so convergence outside the window is expected and is not a change), or freeze the environment (disable agents or pin the environment) outside the window — which stops enforcement and creates a different evidence gap. This is a real tension between continuous convergence and window-based change control, and it is where many Puppet programmes in banks quietly accumulate policy exceptions.

**Break-glass.** Running `puppet apply` locally on a node is possible and breaks the invariant that only the master's catalog defines state: the node will be reverted at its next run, and the local change may be invisible in the run reports. A disciplined bank either forbids it or requires an explicit "disable puppet + incident record" step, with re-enable before the change closes. Both are controls; neither is free.

**Between-window evidence.** This is Puppet's strongest card for Cymbal Bank's regulator: because agents run continuously, the bank holds a run-by-run record of the baseline, not a snapshots-at-audit-time record. Retention is then a choice and a cost: PuppetDB is not an infinite archive, so the bank must export and retain the reports it needs for the audit period.

### 14.4 What changes when the tool changes

| Banking mechanic | Ansible (push) | Puppet (pull) |
|---|---|---|
| Change record | Job invocation plus attachment of playbook diff and check output | Environment deployment plus the merge and approval trail |
| Segregation of duties | Enforced by control-plane RBAC or procedural; SSH key custody is the real control | Enforced by code-approval and environment-deploy rights; no per-host credential in human hands |
| Window compliance | Natural: the run is bounded by the invocation; nothing happens outside it | Awkward: convergence continues outside the window unless the baseline is a standing change or the environment is frozen |
| Between-change drift evidence | Requires a separate scheduled scan; gaps between scans | Native run-by-run record; requires retention policy and export |
| Break-glass | Immediate with the key; risk is unilateral authority; needs PAM and session recording | Local `puppet apply` or environment override; risk is silent divergence until next run |
| Auditor question: "show me node 137 at 03:00 on the change night" | Job log shows the task result; node state after the run needs a scan | Run report shows each resource's outcome at the relevant run |
| Residual risk | Drift between runs; key blast radius | Master compromise; retry outside window; report retention |

The point of the worked example is not that one column wins. It is that the same bank policy — change window, segregation of duties, evidenced compliance — lands differently on the two architectures. Cymbal Bank on Ansible is buying **bounded, authorised execution** and must add continuous scanning and key custody controls. Cymbal Bank on Puppet is buying **continuous enforcement and per-run evidence** and must renegotiate what "change window" means for a system that enforces continuously, and defend the master as Tier-0. Neither is free, and the bank's control framework — not the preference of the platform team — should decide which set of controls it can actually operate.

### 14.5 The auditor's afternoon

An auditor does not ask "which tool do you use". They ask: *"Show me that every production web node had the approved cipher policy at 03:00 on the change night, and that it stayed that way until the next approved change."* The two estates answer differently, and the difference is the architecture again.

- **The Ansible estate** produces the job log for the run, the approved change record, and the post-change scan. If the scan ran at 03:10, the bank can show the state at 03:10, not at 03:00, and it cannot show continuity between 03:10 and the next scan. To answer the "and it stayed that way" half, Cymbal Bank must have a scheduled compliance scan (with its own log) or must accept an evidence gap. That is a control design question, and it is answerable — but it is not answered by the tool.
- **The Puppet estate** produces a run report per node per cycle, so it can show that node 137 reported the cipher policy unchanged at 02:30, 03:00 and 03:30, and that the next change was the only one that altered it. The "stayed that way" half is native. The gaps are retention (does the bank keep those reports for the audit period, and can it query them?) and the retry-outside-window problem: a node that failed at 02:30 and converged at 03:15 appears in the record as a change outside the approved window unless the baseline is documented as a standing change.
- **Neither answer is "the tool proves compliance."** The evidence is only as good as the control that defines what "approved" means, the retention policy that preserves the record, and the human review that checks anomalies. A run report is a data source for audit; it is not an audit opinion.

This is the practical meaning of the thesis in §1: the architecture decides what evidence exists by default, and the bank's control framework has to fill the gap either way.

---

## 15. Claims Audit

Every factual claim below was checked during this pass (December 2026). "Wrong" means the claim as commonly stated is not supported by the primary source. Where the source is a filing, the filing is linked.

| # | Claim | Verdict | Source and date checked |
|---|---|---|---|
| 1 | "Red Hat announced the Ansible acquisition in October 2014 and closed in January 2015" | **Wrong** | Announced 16 Oct 2015 ([Red Hat press release](https://www.redhat.com/en/about/press-releases/red-hat-acquire-it-automation-and-devops-leader-ansible)); completed 15 Oct 2015 per [Red Hat 10-Q](https://www.sec.gov/Archives/edgar/data/1087423/000119312516424883/d23109d10q.htm); checked 2026-12-15 |
| 2 | "Red Hat announced the Ansible acquisition on 16 October 2015" | Verified | Same press release; checked 2026-12-15 |
| 3 | "IBM acquired Red Hat in 2019" | Verified | [IBM Form 8-K exhibit 99.1, 9 July 2019](https://www.sec.gov/Archives/edgar/data/51143/000095014219001515/eh1900893_ex9901.htm); checked 2026-12-15 |
| 4 | "Progress acquired Chef in 2020 for $220 million" | Verified | Announced 8 Sept 2020 ([8-K exhibit](https://www.sec.gov/Archives/edgar/data/876167/000087616720000123/chefpressrelease.htm)); completed 6 Oct 2020 ([8-K exhibit](https://www.sec.gov/Archives/edgar/data/876167/000087616720000151/progress_chefclosing.htm)); checked 2026-12-15 |
| 5 | "VMware acquired SaltStack in 2019" | **Wrong** | Announced 29 Sept 2020 ([archived VMware page](https://web.archive.org/web/20210128032135/https://www.vmware.com/company/news/updates/2020/intent-to-acquire-saltstack.html)); completed in Q3 FY2021 (quarter ended 30 Oct 2020), $51M ([VMware 10-K](https://www.sec.gov/Archives/edgar/data/1124610/000112461021000015/vmw-20210129.htm)); checked 2026-12-15 |
| 6 | "Perforce announced Puppet in April 2022 and completed in May 2022" | Verified | Completed 18 May 2022, "initially announced last month" ([Perforce press release](https://www.perforce.com/press-releases/perforce-completes-acquisition-puppet)); checked 2026-12-15 |
| 7 | "Broadcom acquired VMware in 2023" | Verified | Completed 22 Nov 2023 ([Broadcom 8-K exhibit 99.1](https://www.sec.gov/Archives/edgar/data/1730168/000114036123054354/ef20015100_ex99-1.htm)); checked 2026-12-15 |
| 8 | "Puppet Core is free up to 25 nodes" | Verified | [puppet.com/community](https://www.puppet.com/community) and [Puppet blog, 7 Nov 2024](https://www.puppet.com/blog/open-source-puppet-updates-2025); checked 2026-12-15 |
| 9 | "Perforce moved Puppet binaries to a private repository and an EULA in early 2025, while the source stayed Apache 2.0" | Verified | [Puppet blog, 7 Nov 2024](https://www.puppet.com/blog/open-source-puppet-updates-2025); checked 2026-12-15 |
| 10 | "A community fork of Puppet exists" | Verified | OpenVox, `OpenVoxProject/openvox`; repo created 17 Oct 2024; first release announced 21 Jan 2025 ([Vox Pupuli](https://voxpupuli.org/blog/2025/01/21/openvox-release/)); checked 2026-12-15 |
| 11 | "OpenVox has active 2026 releases" | Verified | 9.5.0 and 8.34.0 published 19 Nov 2026 ([GitHub](https://github.com/OpenVoxProject/openvox)); 9.0 shipped Oct 2026 ([Vox Pupuli blog](https://voxpupuli.org/blog/)); checked 2026-12-15 |
| 12 | "The public `puppetlabs/puppet` repo's latest release is 8.10.0 (Oct 2024)" | Verified | [GitHub releases](https://github.com/puppetlabs/puppet/releases); checked 2026-12-15 |
| 13 | "Chef Infra Server is being retired in favour of Chef 360" | Verified | Announced [Chef blog, 26 Nov 2025](https://blog.chef.io/blog/chef-infra-server-transitions-to-chef-360-platform); corroborated by [Cinc](https://cinc.sh/about/); no formal EOL date found (see §16); checked 2026-12-15 |
| 14 | "Chef Infra Client 19.3.15 and Server 15.10.114 shipped in 2026" | Verified | Client 22 May 2026 ([announcement](https://discourse.chef.io/t/chef-infra-client-19-3-15-released/24794)); server 25 June 2026 ([announcement](https://discourse.chef.io/t/chef-infra-server-15-10-114-released/24899)); checked 2026-12-15 |
| 15 | "SaltStack's 2020 CVEs were rated as high as 10" | **Wrong** | NVD rates CVE-2020-11651 at 9.8 and CVE-2020-11652 at 6.5 ([NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-11651)); checked 2026-12-15 |
| 16 | "Salt 3008 LTS shipped in 2026, with a 22-CVE release on 1 Dec 2026" | Verified | 3008.0 on 27 May 2026; 3008.6/3006.31/3007.18 on 1 Dec 2026 ([GitHub](https://github.com/saltstack/salt/releases); [Salt Project blog](https://saltproject.io/blog/)); checked 2026-12-15 |
| 17 | "ansible-core 2.22.1 shipped 30 Nov 2026" | Verified | [GitHub release](https://github.com/ansible/ansible/releases/tag/v2.22.1); artifacts named `ansible_core-2.22.1`; checked 2026-12-15 |
| 18 | "ansible-core is GPLv3; Puppet, Chef and Salt source are Apache 2.0" | Verified | `COPYING`/`LICENSE` in each repository, raw files fetched 2026-12-15 |
| 19 | "Ansible's default forks is 5" | Verified | `lib/ansible/config/base.yml`, `DEFAULT_FORKS`; checked 2026-12-15 |
| 20 | "Puppet's default runinterval is 30 minutes" | Verified | `lib/puppet/defaults.rb`, `:runinterval => "30m"`; checked 2026-12-15 |
| 21 | "Salt's default master publish port is 4505" | Verified | [Salt master configuration docs](https://docs.saltproject.io/en/latest/ref/configuration/master.html); checked 2026-12-15 |
| 22 | "The Salt Project is still branded and released as 'Salt Project' under Broadcom" | Verified | [saltproject.io](https://saltproject.io/) live; releases through 1 Dec 2026; "Salt for VCF" docs reference VMware/Broadcom APIs; checked 2026-12-15 |
| 23 | "OpenVox is backed by Vox Pupuli" | Verified | [openvoxproject.org/about](https://openvoxproject.org/about.html) and the [Vox Pupuli announcement](https://voxpupuli.org/blog/2025/01/21/openvox-release/); checked 2026-12-15 |
| 24 | "Chef 360 has a SaaS deployment" | Verified | Chef documentation navigation lists a "Chef 360 SaaS" section and self-hosted deployment guidance; checked 2026-12-15 |

---

## 16. What Could Not Be Verified

An honest list, with what I tried.

1. **Formal end-of-sale or end-of-support dates for Chef Infra Server.** Chef's 26 November 2025 post announces the transition to Chef 360, but the article body did not render in my fetches (only the title, author, date and listing page), and neither the Chef documentation index nor the Cinc page carries a date. I could verify the announcement and the direction, not the timetable. *Tried:* direct fetch of the blog URL, the Chef blog index, `docs.chef.io/server/`, and Cinc's about page.
2. **Puppet Core and Puppet Enterprise list pricing above the 25-node free tier.** No public price list was found; Perforce directs buyers to sales. *Tried:* puppet.com pricing, community and product pages, the November 2024 blog.
3. **Chef's current free-tier node limit and the licence terms of its commercial binaries.** Chef's source is Apache 2.0 and Cinc's builds are Apache 2.0; I did not locate a current, unambiguous statement of the free-tier terms for Chef's own packages. *Tried:* chef.io products and infra pages, docs.chef.io, Cinc, and the 2019 announcement URL (which now redirects to the blog index).
4. **Broadcom's commercial terms for Salt outside VMware Cloud Foundation.** I confirmed "Salt for VCF" APIs and the continued open-source release cadence; I did not find a public support/packaging price or entitlement document for Salt in general enterprise use. *Tried:* saltproject.io, the VCF tooling site, Broadcom's developer docs references.
5. **Whether a Salt community fork exists.** I found none, but absence of evidence is not proof; I did not exhaustively search GitLab, Codeberg or private mirrors. Treat "no fork" as "none surfaced in this pass".
6. **Exact completion date for VMware's SaltStack acquisition.** The 10-K states only "during the third quarter of fiscal 2021" and gives the $51 million price; the 8-K filed 24 November 2020 lists the acquisition among the quarter's events. *Tried:* VMware 10-Q, 10-K and 8-K; the announcement page.
7. **The one-day discrepancy in the Red Hat/Ansible dates.** The 10-Q says completion on 15 October 2015; the press release is dated 16 October 2015. Both are primary sources; I report both rather than resolve them.
8. **Any quantitative scale or performance claim.** Deliberately not verified and not printed. Every architecture description in §8 says what binds, not what throughput it achieves. Any figure would need a named, dated, reproducible benchmark on a stated hardware and workload profile; I found none that met that bar for all four tools.
9. **Community size, download counts, GitHub stars, survey adoption.** Not used. They are not reliable at the date of checking and do not answer the operational question.
10. **Support/SLA arrangements for OpenVox and Cinc.** Both are community projects; OpenVox's first-release post pointed to third-party migration services and Cinc explicitly says it offers no formal support. No bank-grade SLA was located for either.
11. **Puppet Core's exact relationship to "open source Puppet" in the 8.22.x line.** The docs describe Perforce Puppet Core as built on the foundations of open source Puppet; the public repo's last release is 8.10.0. The version gap suggests the vendor builds have diverged, but I could not obtain a public changelog mapping 8.10 → 8.22 in this pass. *Tried:* docs.puppet.com release notes entry points and the public GitHub releases.
12. **Whether Broadcom markets a standalone "VMware Tanzu Salt" product in 2026.** I found the Salt Project site, Broadcom's "VMware Salt for VCF Components API" documentation and the community "Salt for VCF" tooling site; I did not find a current Tanzu-branded Salt product page in the sources checked. It may exist behind the Broadcom support portal; I could not confirm it from public pages.

---

## 17. Glossary, Cross-References, and The Close

### 17.1 Glossary

| Term | Meaning in this guide |
|---|---|
| **Agent** | A resident process on the managed node that receives or fetches policy and applies it. Ansible has none by default; Puppet, Chef and Salt do. |
| **Agentless** | Management without a resident agent — for these four, SSH/WinRM execution (Ansible) or Salt-ssh. |
| **Catalog** | The per-node compiled document Puppet's agent applies, produced from manifests plus that node's facts. |
| **Compile master** | The Puppet Server tier that turns manifests and facts into catalogs; the scaling bottleneck of the pull model. |
| **Converge** | Drive a node to a declared state, correcting whatever differs, and report what changed. |
| **Drift** | A difference between declared state and actual state; the thing continuous enforcement is for. |
| **Facter / grains** | Fact-collection systems (Puppet / Salt) that describe the node to the policy layer. |
| **Hiera** | Puppet's data-lookup layer, separating per-node/environment data from manifests. |
| **Idempotence** | Running an operation twice has the same effect as running it once. In all four tools this is a property of the resource/module, not an engine guarantee. |
| **Inventory** | The list of targets and their grouping used by Ansible (and, loosely, by any of the four). |
| **Noop / check / why-run / test** | Dry-run modes: Puppet `--noop`, Ansible `--check`, Chef `--why-run`, Salt `test=True`. |
| **Pillar** | Salt's targeted data store, resolved on the master and delivered to matching minions; where secrets usually live. |
| **Policyfile** | Chef's lock-and-archive model for the exact set of cookbooks a node runs. |
| **Push / pull** | Who initiates: the control node connects to nodes (push), or nodes fetch from a central service (pull). |
| **Resource graph** | Puppet's dependency graph of resources; the source of its derived ordering. |
| **Run-list** | Chef's ordered list of recipes/roles a node applies. |
| **SLS** | Salt State files: YAML declarations applied by Salt's state system. |
| **Tier-0** | The control tier that can change everything else; treated as critical infrastructure. |
| **Splay** | A random delay applied to agent runs so that a fleet does not hit the master at the same moment. |
| **Syndic** | Salt's master-of-masters tier, used to fan out very large estates. |
| **Reactor** | Salt's event-driven mechanism for launching jobs in response to events on the bus. |
| **Validation key** | Chef's shared bootstrap credential used when registering a new node; a classic audit finding if left in use. |
| **Environment** | Puppet's code-and-data staging boundary; the agent's environment selects the catalog it receives. |
| **Run report** | A per-node record of a convergence run: which resources changed, which were already compliant, which failed. |
| **Code Manager** | Puppet's deployment path for getting code from git into environments. |

### 17.2 Cross-references in this series

- [configuration_management_languages_guide.md](configuration_management_languages_guide.md) — the language comparison this guide deliberately does not repeat (§4.4 and §9.1 have the four-tool rows).
- [lightweight-config-mgmt-analysis.md](lightweight-config-mgmt-analysis.md) — the lighter-than-Ansible analysis, including its Salt-ssh section.
- [ansible_vs_ansible_tower_guide.md](ansible_vs_ansible_tower_guide.md) — ansible-core versus AWX/Tower/AAP; the control-plane-and-licensing boundary.
- [audit_as_code_guide.md](audit_as_code_guide.md) — compliance-as-code, InSpec profiles and evidence automation.
- [iac_best_practices_guide.md](iac_best_practices_guide.md) — IaC structure, testing, state and pipelines.
- [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) — the operational-resilience anchor for the Cymbal Bank scenario.

### 17.3 The Close

The four tools are often compared as if they were four dialects of one language. They are not. They are four architectures, and the architecture decides what you must operate: a key ring and a scheduling problem (Ansible), a private PKI and a compiler (Puppet), a Ruby review function and a server that is now becoming a platform (Chef), a message bus with a master at its centre (Salt). Every strength and every failure mode in this guide is downstream of that.

So the decision procedure is not "which is best". It is, in order: **What is the estate made of — long-lived VMs and appliances, or replaceable images and managed platforms? Does the policy require continuous enforcement and per-run evidence, or bounded, authorised execution? Can the organisation run the control tier as Tier-0, with the identity, PKI and audit controls that implies? And does the 2026 ownership and provenance position of each tool survive the bank's software-supply-chain review?**

Answer those four honestly and the shortlist usually selects itself. Answer them badly — pick the tool the team already likes, then retrofit the control model — and the same tool that looked cheap becomes the largest audit finding of the year. In 2026 the strongest architectural position is not "Ansible" or "Puppet" or "Chef" or "Salt"; it is **a deliberate split between the declarative platform layers (Kubernetes, GitOps, cloud IaC) and the systems layer that still needs a convergence engine, with the boundary written down and the control tier designed once.** The four tools are still the answer for that second layer. They are not the answer for everything, and they are not interchangeable.

---

*Jack Liu Shurui, Solution Architect — 15 December 2026*
