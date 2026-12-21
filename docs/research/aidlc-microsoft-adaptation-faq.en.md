# Adapting the AI-DLC control plane to a Microsoft SDLC

> 🌐 **Language / 语言**: **[中文](aidlc-microsoft-adaptation-faq.md)** | **English**
> 🔗 **Sample**: [aws-samples/sample-ai-for-software-engineering-on-aws](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws) @ `57d49e3` (deep read 2026-12-21)
> 🔗 **Previous**: the [selection FAQ](aidlc-software-engineering-on-aws-selection-faq.en.md) answers what is in the repository. This note answers the three architecture decisions: where the value sits, which scenarios fit, and where a Microsoft estate should connect.
> 📌 **Evidence**: control-plane behavior is from the sample README, `team-taoyuan-promo.json`, the overlay in `gitwork.py`, and `pp-check.test.js`. Minutes and credits are the authors' October 2026 run records and were not reproduced here. The 3.1× figure comes from `app/cto/history.json` and must not enter a customer proposal. Microsoft capabilities are cited from public 2026 documentation. Preview status is labeled.

---

## 📌 Executive Summary

The value of this sample is not "faster typing," and it is not Kiro. It turns the expensive waits in an enterprise SDLC into an executable control plane: clarifying the requirement, sending work back against the company's definition of done, and making the business call before release.

1. **The defensible value is on the critical path, not in a multiple.** In the measured promotion runs, eight agents needed about 7–10 minutes of work. Six of the 13 minutes, and 11 of the 20 minutes, were a person at two gates. On the 13-agent web delivery, 27 of 67 minutes were waiting. Elapsed time becomes decision time. That is a mechanism, not evidence for 3.1×.
2. **The definition of done has to exist twice.** A knowledge base lets agents look up and cite a rule id such as PP-2. The same rule is a check the orchestrator runs and the agents do not own. In run 1 the read-only reviewer passed the code, and a person still sent the release back because price-protection refunds were over the approval limit. Code review does not replace a business gate.
3. **Do not port the Kiro Crew app.** Put company checks behind a protected GitHub ruleset first, and keep a person as the release approver. Use the [Spec Kit](https://github.com/github/spec-kit) artifact chain and human checkpoints while one track is enough. Add a thin orchestrator only for parallel roles. The enterprise-systems page is still unwritten in the sample. The Microsoft entry there is Entra Agent ID, Agent 365, and governed MCP on Azure API Management, not another board.

Maturity is unchanged: the repository labels itself early development. The sequence below is an architecture recommendation, not a delivered customer landing.

---

## Q1: Where does the value sit, and where does it not?

Delivery speed is usually not limited by typing. The sample README splits the wait into four parts: clarifying the requirement, waiting for a decision, rework from test, review and release, and checking company rules by hand. The agent team moves the hauling between those points. People stay on the decisions.

| Layer | What the sample actually did | What a proposal may say | What it must not say |
| --- | --- | --- | --- |
| Decision latency | Measured waits were 6 of 13 minutes, 11 of 20, and 27 of 67 | A pilot records agent/CI time separately from time waiting at gates. If waiting dominates, the bottleneck is human. That is a successful reading, not a failure | "Coding got 3.1× faster" |
| Definition of done | `standards.json` names rule ids and owning departments. `tests/enterprise` is executed by the orchestrator. PP-2: price-protection refunds over CNY 300,000 need CFO approval and cannot launch | At least one business rule that code review would pass and a check would fail | Treating a citation of a rule id as execution |
| Bounded rework | `test_owners` routes a failure by glob. `max_fix_rounds` is 2 and review rounds are 1. In run 2 the first merge passed 5 of 28 company checks and was sent back until 40/40 | Failures have an owner, the loop has a cap, and the cap escalates to a person | An unbounded agent repair loop |
| Release judgment | Run 1: review passed the code; a person sent it back for a price-protection limit. The sample recorded a cut of CNY 206,100 | That figure is on the sample's sign-off record. It shows a business gate catching what code review missed. It was not reproduced here and is not a customer saving | A verified revenue or cost saving |
| Adoption method | `docs/guided-rehearsal.md`: one to two weeks of preparation, one day on the team's own repository, scored against the team's own definition of done, signed by leadership. The baseline is not a productivity claim and must not be compared across teams | The pilot output is a signed baseline, checks left in CI, and a decision record | A business case built from `history.json` |

The CTO-view figures — 445 → 1,359 deliveries, 29.8 → 6.8 days, defects 10.9 → 6.1 per 100, and about CNY 4.3 million at an example gross margin of CNY 1,000 a day — are formulas over a simulated organization. The view does not guess revenue. A Microsoft proposal keeps that discipline: margin is an input, not an output.

---

## Q2: Which invariants are worth porting?

The orchestrator does not run the AI-DLC workflow engine or its plugins. It does something narrower and more worth copying: the team is data, phase prompts come from the 14 expert definitions verbatim, and checks and gates stay on the orchestrator side.

```mermaid
flowchart TB
    subgraph control [Control plane to port]
        Team[Team JSON: roles, dependencies, writable paths, gates, check owners]
        Gate[A person answers each question. Decisions go into later tasks and decisions.md]
        Pack[The orchestrator runs company checks, routes failures, and stops at 2 rounds]
        Review[A read-only reviewer reads the whole diff]
        Sign[Only a person's sign-off merges into that run's own main]
    end
    subgraph data [Data plane, no production credentials]
        Repo[Branches or worktrees of a starter or the customer repo]
        Know[Knowledge documents the agents search and cite]
        Site[Non-production deploy. The sample forces 127.0.0.1 and stops a listener on every interface]
    end
    Team --> Gate --> Repo
    Know -.->|citation is not execution| Pack
    Pack --> Review --> Sign
```

| Invariant | How the sample does it | Microsoft control | Do not misread it |
| --- | --- | --- | --- |
| The team is data | `app/team/team-*.json`: `depends_on`, `writable`, `gate`, `test_owners`, `standards_always`, `keywords` | A repo `sdlc/team.json` plus organization Copilot custom-agent profiles. A single track can start as a Spec Kit workflow and does not need an orchestrator | Do not compile the team into a new application |
| Knowledge and checks are separate | `standards.json` points at documents and rule ids. `OVERLAY_PARTS` copies `aidlc/official`, `aidlc/knowledge`, and `tests/enterprise` into a run repo that does not already have them | Knowledge may live in the repo or behind an approved MCP server. Execution is a required status check on a GitHub ruleset. CODEOWNERS protects `checks/` and `.github/workflows` | Citing PRC-1 does not mean PRC-1 ran. The sample copy is not a lock: write scope is checked at merge, not while the agent works |
| A person answers each gate question | Scope, build start, release. Discuss, approve, or send back. Decisions are written into later tasks and `docs/aidlc/decisions.md` | Required reviewers on a GitHub environment, or a decision file whose absence refuses the next stage. On the release branch, do not let a Copilot approving review count toward merge requirements | An Agent Framework permission handler approves tool calls, not a scope gate or a release gate |
| Failures return to the file owner | Globs in `test_owners`. In the promotion pack, `pp-*` belongs to the back end and `fe-campaign*` to the front end | A required workflow parses the failure and calls the owning custom agent, then escalates after two rounds | Do not use keyword routing for a regulated change. The sample's keyword router is demo-grade, and the gate can change the team |
| Read-only review before release | `aidlc-architecture-reviewer-agent` reads the whole diff and can send work back | A custom agent with edit tools omitted. Copilot code review may be additional. It cannot replace the business check | Run 1 already shows review passing while a business rule fails |
| Sign-off is the merge | Only a delivered run can be signed. The merge target is that run's own `main`, with the signer and every human decision recorded | A person merges the pull request. The GitHub audit log is the record. No auto-merge on release, and no agent identity merging into the customer's trunk | The sample does not merge into a customer production trunk |
| Sandbox and credentials | The site uses `HOST=127.0.0.1`. If `lsof` shows a listener on every interface or on a network address, the site is stopped. If setup is allowed to auto-approve, agents can run a shell on that Mac. The machine must not hold production credentials or customer data | The pilot repo has no production secrets. Agent identities are separate from human production roles. Leave the laptop only after evaluating a Foundry hosted-agent per-session sandbox | Do not copy the sample's auto-approve shell onto a build machine that has a production subscription |

The 14 expert definitions come from [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) under MIT-0. They may be a starting point for role prompts if the attribution stays. They are not a Microsoft product, and the orchestrator does not execute them as a workflow engine.

---

## Q3: Which scenarios fit, and which should be declined?

| Scenario | Judgment | Why | Entry |
| --- | --- | --- | --- |
| Internal web or line-of-business feature whose definition of done is still partly manual | Fit now | Same shape as the only runnable sample: spec, checks, review, non-production deploy | Entry 0, then 1 |
| Pricing, personal-data display, brand, or account rules that can be deterministic asserts | Fit now | A rule like PP-2 is the increment over "write a few more lines of code" | Entry 0. The check pack comes before the agents |
| Team is already on GitHub Enterprise and Copilot, on Windows laptops | Fit now, but do not install this sample | The sample was tested on Apple silicon macOS only, one run at a time. The Microsoft path is the pilot | Entry 1 |
| Agents must change legacy services, ERP, finance, or supply chain | Later, as its own case | The AWS page is planned. The value is a call that is described, permitted, and audited, not coding speed | Entry 3, after the check pattern works on synthetic data |
| Firmware flash or iOS store release | Do not promise a demo from this sample | The in-vehicle rehearsal is a draft, the flash gate is in development, and the mobile sample is planned. Irreversible actions need a different gate design | Out of scope for this adaptation |
| "Replace the SDLC with 14 agents and commit to 3.1×" | Refuse | The multiple is simulated. The orchestrator does not run the workflow engine. The repo is early development | Do not put it in a proposal |
| Production data or production credentials in the agent session | Refuse | Prompts, code read, and knowledge go to the model service. The sample requires data you are allowed to send | Non-production or synthetic data only |
| Let a Copilot approval satisfy merge requirements on the release branch | Refuse | It conflicts with a person approving the release. GitHub documents the policy. Leave it off on the release branch | Ruleset explicitly disables it |

The one-day rehearsal boundary belongs in the statement of work: a real feature, small enough for one day, representative of normal work. The AWS guide's 16–32 engineers plus a facilitator is a staffing note for that rehearsal, not a headcount quota for a Microsoft pilot. A Microsoft pilot may be smaller. The baseline still needs a leadership signature, and definitions of done are still not comparable across teams.

---

## Q4: How should the Microsoft reference architecture split control plane and data plane?

Do not build a second Kiro. The control plane sits on the GitHub and identity systems the customer already has. The data plane is repository branches, approved knowledge, and a non-production deploy. Enterprise-system access is a third track. The sample does not implement it, so it must not be drawn as delivered.

```mermaid
flowchart LR
    subgraph cp [Control plane]
        Contract[sdlc/team.json or a Spec Kit workflow]
        Agents[Copilot custom agents]
        Gates[GitHub environment required reviewers]
        Checks[Actions required status checks]
        Id[Entra Agent ID, one identity per role]
    end
    subgraph dp [Data plane]
        PR[One branch or pull request per role]
        KB[Repo knowledge/ or an approved MCP document source]
        NonProd[Non-production deploy target]
    end
    subgraph ent [Enterprise systems, not implemented in the sample, preview labeled separately]
        A365[Agent 365 inventory and access decisions]
        APIM[Azure API Management enforces MCP]
        Data[Business system. No direct database connection]
    end
    Contract --> Agents --> PR
    Gates --> Checks
    Checks --> NonProd
    Id --> A365 --> APIM --> Data
    KB --> Agents
```

Product boundaries, from public documentation as of December 2026:

- **GitHub custom agents** are reusable roles: Markdown with YAML frontmatter, optional tool restrictions, optional MCP. They can be shared at organization and enterprise scope. Cloud agent, Copilot CLI, and VS Code can use them, but the same profile does not behave identically in every environment. Chatting with an agent in an IDE is not the same as delegating work to the cloud agent.
- **Spec Kit** puts intent ahead of implementation: specification, plan, tasks, convergence. A workflow can chain commands, scripts, and human checkpoints, and it can pause. Extensions add quality gates. It is single-track process scaffolding. It is not a multi-role orchestrator with path ownership and owner-routed failures.
- **Copilot code review** can be requested automatically from user settings or from repository, organization, or enterprise rulesets. The same docs allow Copilot approvals to count toward merge requirements. Do not enable that on a release gate. Code review also does not replace a deterministic check such as PP-2.
- **The GitHub Copilot agent in Microsoft Agent Framework**, announced stable for .NET and Python on 4 August 2026, wraps the Copilot CLI/SDK tool loop in a common surface for instructions, tools, approval, and OpenTelemetry. Sensitive actions do not run by default. A permission handler you provide approves them. That is tool approval, not an SDLC gate.
- **Foundry hosted agents** were described at Build 2026 as a per-session sandbox, with Entra Agent ID available. Confirm the current lifecycle before a production dependency. Do not treat the June 2026 phrase "general availability in the next 30 days" as a fact about today.
- **Agent 365 + Azure API Management**, public preview on 9 October 2026: Agent 365 owns inventory and access decisions. API Management enforces them at runtime. The v2 tiers provide server-level blocking. Per-tool blocking, tool-activity observability, and Defender plus Purview evaluation of tool requests and results are on the AI Gateway tier. A preview must not be the only production dependency. The fallback is API Management policy plus Entra, with the inventory in a protected repository first.

The identity anti-pattern in the [MCP on Azure security guide](https://microsoft.github.io/mcp-azure-security-guide/adoption/enterprise/lessons-access-and-data/) matches the sample's sign-off model from the other direction: each agent gets its own Entra Agent ID; user-facing calls use On-Behalf-Of; `oid`, `upn`, and roles come only from a validated token, never from caller parameters. One shared service principal that hides the initiating person is the opposite of a named sign-off.

---

## Q5: Four entry points, in order

The order is a constraint, not a menu. Do not buy the next platform until the previous exit criterion is met.

### Entry 0 — Turn the definition of done into checks (1–2 weeks of preparation + 1 day)

No orchestrator and no new model. Pick a feature that is real, small, and representative. Write 5–15 checks the agents do not own. At least one must be a business rule code review would pass, so the pilot reproduces the PP-2 lesson. Put CODEOWNERS on `checks/` and on workflows. Write every human decision to `docs/aidlc/decisions.md`, and require later roles to read it.

Exit criterion: a definition-of-done baseline signed by the business owner. No productivity number. The team keeps the feature, the checks in CI, and the rules. That is the same discipline as the AWS rehearsal guide.

### Entry 1 — A single-track control plane on GitHub (teams that already have Copilot, about 2–4 weeks)

- Spec Kit: specification, plan, tasks, implementation. The workflow pauses for a person before the spec is accepted and before release.
- Four custom agents are enough: product, architect, implementer, read-only reviewer. The quality role can own the checks without first becoming a fifth agent that writes code.
- Copilot cloud agent opens one pull request. A required status check runs the company pack.
- Required reviewers on the release environment are people. Turn off "Copilot approvals count toward merge requirements."
- Write scope starts as a detective control at merge: the required workflow rejects paths outside the role globs. That is the same point as the sample, not prevention inside the session. Prevention holds only if that custom agent's tool set has editing removed.

Exit criterion: one feature merged by a person. The scorecard has wait time, first-pass rate of company checks, send-back count, and owner. If waiting dominates, the pilot has reproduced the sample's finding. Do not remove a gate to make the chart look faster.

### Entry 2 — A thin orchestrator for parallel roles (only if the scorecard says so)

Trigger: entry 1 send-backs cluster on different file owners, or two roles overwrite each other in one pull request. Otherwise do not build it.

The orchestrator does only what the sample orchestrator does: read the team JSON, dispatch when dependencies are settled, one branch or worktree per role, run checks after merge, route by `test_owners`, escalate after two rounds. The session runtime is the Agent Framework Copilot agent, not a port of the Python board. If security will not allow an auto-approve shell on a laptop, put the session in a Foundry per-session sandbox and give each role its own Agent ID. The orchestrator identity may run checks. It may not merge to trunk.

Exit criterion: two roles work in parallel without a person merging the intermediate branches, and a change outside the writable paths fails the required check.

### Entry 3 — Enterprise systems (not implemented in the sample; separate security review)

The four steps on the planned AWS enterprise page have a more concrete Microsoft control plane. This is still a plan mapped to a plan, not a migration of a running sample.

1. **Describe.** Agents read code and traffic samples and draft OpenAPI. Owners answer open questions and approve at a gate.
2. **Govern.** Row, column, or field rules become checks the agents cannot change. Do not claim this check is already equivalent to a Microsoft Fabric feature. Place the rule in API filtering, database row-level security, or OneLake security, whichever control the customer already has.
3. **Expose.** Approved operations are served as MCP through API Management. Agent 365 holds inventory and access decisions. API Management enforces them. Keep a non-preview fallback while the integration is in preview.
4. **Deliver.** Agents call governed MCP with the caller's On-Behalf-Of token. No database connection string. Tool requests and results are audited. Per-tool observability is an AI Gateway capability. On v2 alone, do not promise per-tool blocking.

Exit criterion: a security owner signs the tool inventory, and one call path is auditable. Do not connect a production ERP before that.

---

## Q6: What does the pilot scorecard record?

Keep the sample's definition of a delivery, and drop the simulated coefficients. A delivery counts when a named person signs. A post-release defect counts only after there has been time after release. The sample itself does not put the measured runs into the defect rate.

| Field | Source of the idea | How the pilot uses it | Forbidden |
| --- | --- | --- | --- |
| End-to-end time, and the part spent waiting for a person | How the sample reads `run.json` / `events.jsonl` | One segment per gate | Substituting 6.8 days for a measurement |
| Company checks versus team-written checks, first-merge pass count, owner of each send-back | The test wall and `test_owners` | Shows the definition of done is executing | Reporting only the final 40/40 and hiding the first 5/28 |
| Copilot usage or tokens per role | The sample records Kiro credits, 34–51 per delivery | Record actual usage. Do not convert it to a person-day cost | The simulated CNY 2,000 → 452 formula |
| Risk a person wrote at a gate | The sign-off sheet | Qualitative evidence, such as a price-protection limit | Writing CNY 206,100 as a customer saving |
| Definition-of-done score | The rehearsal scorecard, signed by leadership | The baseline this team compares itself with later | A cross-team ranking |

If the business has its own gross margin per day, leave it as an input outside the scorecard. The sample's algorithm is `count released earlier × days earlier × margin per day`. Without the customer's own margin, that cell stays empty.

---

## Decision matrix

| Customer situation | Recommend | Do not recommend |
| --- | --- | --- |
| The definition of done is a wiki page, and release depends on someone remembering to look | Entry 0. The check pack comes before any agent | Buying a multi-agent platform first |
| GitHub Enterprise and Copilot are already in place, one pull request at a time | Entry 1. Spec Kit, custom agents, ruleset | Installing the Kiro sample as the pilot |
| One change clearly crosses front end and back end, and send-backs overwrite each other | The thin orchestrator in entry 2 | Porting the board and the CTO view |
| Security requires agents to touch existing business systems | Governed MCP in entry 3, synthetic data first | A database account for the agent |
| The business case needs 3.1× | Refuse. Offer scorecard fields, not simulated history | Repainting `history.json` as a Microsoft case |
| The system of record is Azure DevOps, not GitHub | The same invariants: pipeline checks the agent identity cannot edit, and environment approvals for human gates | Inventing an Azure DevOps multi-agent product. This note does not treat Azure DevOps as a verified orchestrator |

---

## Architect checklist

- [ ] The proposal body does not contain 3.1×, 6.8 days, a 44% defect drop, CNY 4.3 million, or CNY 452.
- [ ] The value statement says decision time becomes the critical path, and that a business rule is caught by a check before release, and it says the measured runs were not reproduced here.
- [ ] The pilot feature is real, small, and representative. Data is synthetic or allowed to be sent to the model service.
- [ ] At least one business check is one that code review would pass, in the spirit of PP-2.
- [ ] `checks/` and workflows have CODEOWNERS. The agent identity cannot push the default branch.
- [ ] Required reviewers on the release environment are people. A Copilot approval does not count toward merge requirements.
- [ ] Human decisions land in a file later tasks must read, not only in chat history.
- [ ] Failures have an owner, and fix rounds have a cap.
- [ ] Write-scope control is described as a merge-time check, unless that role's tool set already omits editing.
- [ ] No production credentials are in the agent environment. A deploy that listens on every interface is rejected, or the equivalent control is written down.
- [ ] The enterprise-systems track is labeled "not implemented in the sample." If the API Management and Agent 365 integration is still in preview, a non-preview fallback is written down.
- [ ] The scorecard has no cross-team productivity comparison. Leadership of that team signs the baseline.
- [ ] If AI-DLC expert definitions are quoted, the MIT-0 attribution remains, and they are not described as a Microsoft method or as an executable engine.

---

## Sources

- Sample README, `docs/guided-rehearsal.md`, and `samples/enterprise-application-and-data/README.md`, repository `57d49e3`.
- `app/team/team-taoyuan-promo.json`: `standards_always` includes PRC, MGN, PP, and BR; `max_fix_rounds` is 2; `test_command` is `node tests/enterprise/_run.cjs`.
- `app/backend/team/gitwork.py`: `OVERLAY_PARTS = ("aidlc/official", "aidlc/knowledge", "tests/enterprise")`. An existing destination is not overwritten.
- `app/packs/taoyuan-promo/tests/enterprise/pp-check.test.js`: PP-2, refunds over CNY 300,000 need a CFO and cannot launch.
- [GitHub Spec Kit](https://github.com/github/spec-kit) and [extending Spec Kit for the enterprise](https://developer.microsoft.com/blog/from-spec-first-to-enterprise-ready-extending-github-spec-kit) (2026-10-07).
- [GitHub custom agents](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/customizations/custom-agents).
- [Configure automatic Copilot code review](https://docs.github.com/enterprise-cloud@latest/copilot/how-tos/use-copilot-agents/request-a-code-review/configure-automatic-review), including whether an approval counts toward merge requirements.
- [Agent Framework and the GitHub Copilot harness](https://devblogs.microsoft.com/agent-framework/build-production-ready-agents-with-the-github-copilot-harness-and-agent-framework/) (2026-08-04).
- [Foundry Agent Service at Build 2026](https://devblogs.microsoft.com/foundry/agent-service-build2026/).
- [Agent 365 and Azure API Management MCP governance](https://techcommunity.microsoft.com/blog/integrationsonazureblog/microsoft-agent-365-and-azure-api-management-integration-for-mcp-governance/4563335) (2026-10-09, public preview).
- [MCP on Azure: access control](https://microsoft.github.io/mcp-azure-security-guide/adoption/enterprise/lessons-access-and-data/).
