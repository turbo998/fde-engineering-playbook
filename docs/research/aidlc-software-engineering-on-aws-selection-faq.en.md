# AI-DLC Software Engineering Sample: Selection FAQ

> 🌐 **Language / 语言**: **[中文](aidlc-software-engineering-on-aws-selection-faq.md)** | **English**
> 🔗 **Sample**: [aws-samples/sample-ai-for-software-engineering-on-aws](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws) @ `57d49e3` (read 2026-12-20)
> 📌 **Evidence**: Restated from the repository READMEs. Minute and credit figures for the promotion and internal-page runs are the sample authors' October 2026 records. The 3.1× throughput, 6.8-day cycle, and 44% defect drop come from a **simulated organization** shipped in the sample. This page did not reproduce them, and they are not a customer commitment.
> 🔗 **Next**: [Adapting the control plane to a Microsoft SDLC](aidlc-microsoft-adaptation-faq.en.md) — where the value sits, which scenarios fit, and the entry order from a GitHub check pack to governed MCP.

---

## 📌 Executive Summary

This repository answers an engineering question, not a cloud-product question: once a team already uses an AI coding assistant, how does it run a requirement through **its own toolchain and its own definition of done** to a validated release?

1. **Only one sample runs tonight.** `samples/agent-team-on-kiro-crew/` is a Kiro Crew app. On a Mac with Kiro Crew 0.8+ and Node.js 22, `bash setup.sh` takes about 10 minutes. A delivery spends Kiro Crew credits (34–51 in the authors' runs) and **creates no AWS resources**. The site listens on `127.0.0.1` only.
2. **Do not put 3.1× in a proposal.** The CTO view's 60 people, 12 weeks, 445 → 1,359 deliveries, 29.8 → 6.8 days for a large requirement, and 10.9 → 6.1 post-release defects per 100 features are simulated history in `app/cto/history.json`. The citable measurements are two promotion runs with 8 agents: 13 and 20 minutes, 40/40 checks (28 company-issued), 34 and 36 credits.
3. **Learn the control plane, not the brand.** Standards are documents the agents cite, and the same rules are checks the agents cannot change. People decide only at gates. Failures go back to the role that owns the file. A read-only reviewer reads the diff before the release gate. That boundary maps onto an existing enterprise SDLC. The customer does not have to move to Kiro.

Maturity, in the repo's own words: **early development**. For learning and evaluation, not production.

---

## Q1: What does the repository deliver, and what does it not?

Each sample tries to take one feature from a requirement to a validated release on a realistic toolchain. The suggested layout is:

```text
samples/<sample-name>/
├── knowledge/           Standards the agents look up and cite
├── checks/              Checks the agents do not control
├── mcp/                 Tool connectors with their own guardrails
├── reference-project/   A small project to practice on
└── rehearsal/           Guide and scorecard for a one-day rehearsal
```

The agent-team sample is a Kiro Crew app, so its layout differs: orchestrator, board, team JSON, starters, company check packs, and the 14 AI-DLC expert definitions copied unmodified from `awslabs/aidlc-workflows`.

It does **not** deliver a production AWS landing zone, a runnable enterprise sample on Bedrock or AgentCore, an iOS release train, or the AI-DLC workflow engine. The orchestrator follows the phases and uses the expert definitions. The README states that it does not run the AI-DLC workflow engine or its plugins.

```mermaid
flowchart LR
    Req[One-sentence requirement] --> Team[Keyword selects a team JSON]
    Team --> Gates[Person decides each open question]
    Gates --> Build[Roles work in parallel on their own branches]
    Build --> Checks[Orchestrator runs company checks]
    Checks -->|Fail| Owner[Back to the owning role]
    Checks -->|Pass| Review[Read-only reviewer reads the diff]
    Review --> Release[Person approves, local deploy, sign-off]
```

---

## Q2: How far along is each sample?

| Sample | Scenario | Status | What a solution architect may say |
| --- | --- | --- | --- |
| [AI-DLC agent team on Kiro Crew](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/tree/main/samples/agent-team-on-kiro-crew) | One sentence → human gates → company checks → independent review → local deploy → sign-off | **Installable** | The only sample that can show the control plane the same day. Requires a Mac, not a Windows laptop |
| [Embedded development](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/tree/main/samples/embedded-development) | C/C++ firmware and controllers; close the loop in simulation; hardware actions wait for a person | **Framework, open for contributions** | Teach the five blocks. Do not describe a productized embedded platform |
| In-vehicle dev server | Static-analysis fixes and a refactor, cross-built, checked on an emulated target against a baseline log | **Usable; rehearsal guide is a draft** | The mechanism is discussable. The scorecard is not yet a customer baseline template |
| Robot twin and flash gate | A twin judges the firmware; a person flashes; software updates take a separate path | **In development** | Do not book a flash demo |
| Enterprise application and data | Legacy services, ERP, finance and supply chain; OpenAPI, row/column access, governed MCP | **Planned** | The governance problem is real. The sample does not exist yet |
| Mobile, iOS first | Release trains, store review, EC2 Mac, Device Farm | **Planned** | Same constraint |

---

## Q3: How does one web delivery actually run?

Upstream AI-DLC 2.0 is 5 phases, 33 stages, and 14 agents. This sample uses the expert definitions verbatim as prompts and stops at human gates.

| Step | What happens | What the person does |
| --- | --- | --- |
| Form the team | Words in the requirement select a team file. The preview shows roles, applicable standards, and whether the knowledge base is ready | Confirm the team, or change the sentence |
| Ideation 1.1–1.4 | Intent, constraints against company rules, scope with open questions | **Scope gate**: answer each question, discuss, approve, or send back |
| Inception 2.3–2.8 | Architecture and interface contracts, work split, pages, acceptance criteria | **Build-start gate**: nothing is built before approval |
| Construction 3.2–3.6 | Security and compliance become checks; tests come from acceptance criteria; back-end, web, and mobile when in the split, each on its own branch | No approval here. The orchestrator sends each failing check to its owner |
| Review and operation 4.1 / 4.3 | A read-only reviewer reads the whole diff. After approval, deploy starts the site on `127.0.0.1` | **Release gate**, then sign-off. Signing merges the run branch into **that run's own** `main` |

Decisions are copied into later roles' tasks and into `docs/aidlc/decisions.md` on the run branch. The architect builds on what was decided, not on what the scope role guessed.

Three teams ship with the sample:

| Team file | Roles | Human gates | Starts from | Company checks | Default deploy |
| --- | --- | --- | --- | --- | --- |
| `team-taoyuan-promo.json` | 8 | Requirements, release | `starters/mall` | 28 (`packs/taoyuan-promo`) | `127.0.0.1:8090` |
| `team-aidlc.json` | 13 | Scope, build start, release | `starters/web` | 8 (`packs/taoyuan-web`) | `127.0.0.1:8085` |
| `team-bugfix.json` | 2 | None | A project folder you name | None | None |

The test wall also shows tests the team writes, so a run usually counts more checks than the table. If the default port is taken, deploy picks a free one. All 14 official experts are installed as Kiro Crew members. The example teams use a subset; the rest are there for a team JSON you write.

---

## Q4: Which numbers are simulated, and which were measured?

### Simulated organization (what a fresh CTO view opens on — not a result)

Source: `app/cto/history.json`, produced by `app/scripts/cto_history.py`. A delivery counts only after a person signs it off.

| Outcome | 12 weeks before | 12 weeks after | How the sample computes it |
| --- | --- | --- | --- |
| Deliveries, same 60 people | 445 | 1,359 | 3.1×; 37 → 113 a week |
| Cycle time, large / medium / small | 29.8 / 9.9 / 2.0 days | 6.8 / 2.5 / 0.8 days | Issue creation to release |
| Earlier release of new applications and features | — | 489, 8.8 days earlier on average | **Does not guess revenue.** You enter daily gross margin. At CNY 1,000 a day the example is about CNY 4.3 million over 12 weeks |
| Cost per person-day of work delivered | CNY 2,000 | CNY 452 | People-days × 2,000 + subscriptions (USD 40 per person per month) ÷ person-days delivered. About CNY 6.9 million less spend over 12 weeks, still simulated |
| Defects after release, per 100 new features | 10.9 | 6.1 | A fix that links back to what it fixes. A measured run has no post-release time yet, so it is **not** in this rate |

Work sizing: a small / medium / large delivery is worth 1 / 5 / 30 person-days. With the agent team, people's own effort is 0.25 / 1 / 7 person-days. Those coefficients are model assumptions.

### Measured runs (October 2026, authors' `run.json` / `events.jsonl`; not reproduced here)

| Run | Team | Requirement to deploy | Of which waiting | Credits | Checks at release | Sent back before release |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Promotion, 8 agents | 13 min | 6 min at 2 gates | 34 | 40/40, 28 company-issued | 1, by the person at release: the reviewer passed the code, but price-protection refunds were over the approval limit |
| 2 | Promotion, 8 agents | 20 min | 11 min at 2 gates | 36 | 40/40, 28 company-issued | 3, by checks: two failing acceptance tests back to developers, one wrong test back to the tester |
| 3 | New internal page, 13 agents | 67 min | 27 min at 2 gates | 48 | 26/26, 8 company-issued | 1, by checks |
| 4 | New internal page, 13 agents | A gate waited overnight; no end-to-end minutes | — | 51 | 26/26, 8 company-issued | 3 by checks; 2 rounds of discussion at the gates |

In run 2 the first merge passed 5 of 28 company checks. Failures went back to their owners until all 40 checks passed. In run 1 the send-back was a business rule, not style: the plan was cut before it went live. The CTO view records a CNY 206,100 reduction.

**How to read this:** on the promotion feature the agents needed about 7–10 minutes. The rest was a person deciding. Cycle time becomes decision time. That is the mechanism. It is not evidence that coding is 3.1× faster.

---

## Q5: When should a customer rehearsal use this sample?

```mermaid
flowchart TD
    Start[Customer wants AI to pass a definition of done] --> Q1{Need a runnable multi-agent delivery tonight?}
    Q1 -->|Yes, and they have a Mac plus Kiro Crew credits| Run[Run the agent-team sample<br/>local, no AWS resources, no production credentials]
    Q1 -->|No Mac| Read[Explain the control plane<br/>do not promise a live demo]
    Start --> Q2{Domain?}
    Q2 -->|Web feature; done means tests, review, release| Web[Agent-team sample or a team JSON of their own]
    Q2 -->|Firmware; the bench must not be touched unsupervised| Emb[Five embedded blocks<br/>simulation first, flash approved every time]
    Q2 -->|ERP, row and column access, governed MCP| Wait1[Sample is planned<br/>discuss the requirement, do not demo]
    Q2 -->|iOS store review is in the definition of done| Wait2[Sample is planned<br/>do not say EC2 Mac or Device Farm is wired up]
```

### Good fit

- The customer already has a coding assistant and is stuck on clarification, waiting decisions, test send-backs, and release approval.
- They have a Mac, Kiro Crew 0.8+ (authors ran 0.8.0.9, 0.9.0.4, and 0.11.2), Node.js 22, and accept the credit cost.
- An embedded team wants to discuss cited hardware facts, a simulation gate before hardware, per-action approval for flash and power cycle, and physical limits such as voltage and temperature.

### Not for

- Writing 3.1×, CNY 4.3 million, or a 44% defect drop into a business case. Those figures are simulated, and the revenue number depends on a daily margin the customer must enter.
- A live agent-team run on a Windows dev box, inside the customer's AWS account, or next to production credentials. Scripts and the app were tested on Apple silicon macOS only. If setup is allowed to auto-approve, agents can run shell on that Mac. Write scopes are checked at merge time, not blocked while the agent writes.
- Treating the enterprise or mobile pages as installable software. They say planned.
- Expecting the official AI-DLC engine or plugins to run. They do not.

---

## Q6: How is the embedded path different from the web path?

A failed web check is a red test and a send-back. A failed embedded action can damage a board. The framework adds three gates, not another coding agent:

| Gate | Rule |
| --- | --- |
| Quality | Nothing reaches hardware until checks pass in simulation or emulation |
| Action | Flash, power cycle, and bench writes wait for a person, every time |
| Physical | Battery, supply voltage, temperature, and similar limits refuse the action |

Five blocks: hardware knowledge with page citations; AI-DLC phases with people at the gates; checks before hardware; connectors that enforce their own guardrails (not `--trust-all-tools`); the agent next to the bench, with no automatic retry of a physical action. After an interruption, read the target's state before anything else runs.

The `hw` plugin adds stages and steps. It cannot rewrite a core stage. The in-vehicle scenario is usable. The robot scenario is still in development.

---

## Q7: Guardrails, limits, and the enterprise SDLC mapping

The sample enforces:

- A run stops at each gate until a person decides. On the expert team, nothing is built before the build-start gate.
- Company checks under `packs/<pack>/tests/enterprise/` are copied into every run and executed by the orchestrator. Agents cannot change them. Failures go back to the owning role, up to a fixed number of fix rounds.
- Each role has write paths. Changes outside them are recorded as violations at merge.
- A read-only reviewer can send work back.
- After deploy, `lsof` checks the listen address. A site on all interfaces or on a network address is stopped.
- Only a delivered run can be signed.

What it does not enforce, and how to run it safely:

- If you agree during setup, sessions the app opens auto-approve tool calls, including shell. **Use a user account with no production credentials and no customer data.**
- Prompts, code the agents read, and knowledge they look up are sent to the model service.
- The board, team definitions, briefs, and example data are in Simplified Chinese.
- One run at a time; macOS only.
- Kiro Crew 0.9 renamed the members page to Customize → Teammates. Some board hints still say 「代理」, the 0.8 name.

Mapping onto a control plane the enterprise already has (architecture correspondence, not a product replacement):

| Object in this sample | Usual enterprise counterpart |
| --- | --- |
| Knowledge base, agents cite rule IDs | Engineering standards, Agents.md, a searchable standards library |
| Company checks the agents cannot change | Required CI checks, branch protection, policy as code |
| Scope / build-start / release gates | Requirements approval, design approval, environment-protected deploy approval |
| Failure returned to the file owner | Test ownership and auto-assignment, not a dump back to "the AI" |
| Independent read-only review | A reviewer who did not write the change, reading the diff rather than the chat |
| Sign-off merges into that run's main | A named release owner, with the evidence on the sign-off sheet |

The one-day rehearsal in `docs/guided-rehearsal.md` uses the team's own repository and definition of done on one real, small feature. The team keeps the feature, its CI tests, and the knowledge and checks the agents worked under. The score is **that team's baseline**, not a productivity claim, and it should not be compared across teams.

---

## 📊 Solution architect decision matrix

| Customer question | Recommendation | Do not say |
| --- | --- | --- |
| The coding assistant is fast; releases are not | Use this sample to show waiting decisions and check send-backs, not to sell another coding model | "You will get 3.1×" |
| They want to see multi-agent delivery from one sentence to a local site tonight | Mac + Kiro Crew, promotion sample, person approves or sends back at two gates | "It also runs live on Windows" |
| A firmware team is afraid an agent will damage a board | Quality, action, and physical gates. Discuss in-vehicle. Do not demo a robot flash | "The agent can flash unattended" |
| Agents must change ERP, and finance data is visible per person | Write OpenAPI, row/column rules, and audited MCP as requirements. The sample is still planned | "The repo already has a governed ERP connector" |
| iOS releases keep failing store review | Put review rules in the definition of done and in checks. EC2 Mac and Device Farm are the planned connectors | "The sample already drives Device Farm" |
| Delivery stays on GitHub / Azure; they will not switch tools | Map knowledge, immutable checks, gates, and owner send-back. Kiro is this sample's runtime | "They must move to Kiro Crew" |

---

## ✅ Checklist after reading

- [ ] In any slide, label 3.1×, 6.8 days, 44% defects, and CNY 4.3 million as **simulated**, and note that revenue needs the customer's own daily margin.
- [ ] If citing speed, use only the four October 2026 runs, and say this page did not reproduce them. Run 4 has no end-to-end minutes.
- [ ] The demo machine has no production credentials and no customer data. If auto-approve is refused, every tool call waits in Kiro Crew.
- [ ] Do not treat the enterprise or mobile planned pages as installable software.
- [ ] For embedded work, separate evidence tiers: simulation pass ≠ bench pass ≠ device pass.
- [ ] Score a rehearsal against the customer's definition of done, not against the sample's simulated organization.
- [ ] Remove the install with `cleanup.sh`. It deletes only what `.install-state.json` recorded.

---

## Further reading in the repository

- Root [README](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/blob/main/README.md)
- [Agent-team README](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/blob/main/samples/agent-team-on-kiro-crew/README.md)
- [Embedded framework](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/blob/main/samples/embedded-development/README.md)
- [One-day rehearsal](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/blob/main/docs/guided-rehearsal.md)
- Upstream method: [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)
