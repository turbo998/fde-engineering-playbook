# AI-DLC 控制面改造微软 SDLC：价值、场景与切入点

> 🌐 **Language / 语言**: **中文 (Chinese)** | **[English](aidlc-microsoft-adaptation-faq.en.md)**
> 🔗 **样本**: [aws-samples/sample-ai-for-software-engineering-on-aws](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws) @ `57d49e3`（2026-12-21 深读）
> 🔗 **上一篇**: [选型 FAQ](aidlc-software-engineering-on-aws-selection-faq.md) 只回答「仓库里有什么」。本篇回答解决方案架构师要拍板的三件事：价值在哪一层、什么场景值得做、微软侧从哪一层接。
> 📌 **证据等级**: 控制面行为来自样本 README、`team-taoyuan-promo.json`、`gitwork.py` 的 overlay、`pp-check.test.js`。分钟数和 credits 是作者 2026-10 的运行记录，本页未复现。3.1 倍来自 `app/cto/history.json`，禁止写入客户方案。微软产品能力引自 2026 年公开文档，预览状态单独标注。

---

## 📌 核心结论速览（Executive Summary）

这个样本的价值不是「编码更快」，也不是 Kiro。它把企业 SDLC 里最贵的三段等待变成可执行的控制面：**澄清需求、按公司完成定义打回、发布前的业务裁决**。

1. **可辩护的价值在关键路径，不在倍数。** 促销实测里，8 个 agent 干活大约 7–10 分钟；13 分钟那次有 6 分钟在两个门禁等人，20 分钟那次有 11 分钟在等人，13 个 agent 的网页交付 67 分钟里有 27 分钟在等人。交付时间变成决策时间。这是机制，不是 3.1 倍的证据。
2. **完成定义必须同时存在于两处。** 知识库供 agent 查阅并引用规则号（如 PP-2）；同一条规则再变成编排器运行、agent 不拥有的检查。运行 1 里只读评审通过了代码，人仍在发布门禁退回，因为价保退差超过审批限额。代码评审代替不了业务门禁。
3. **微软侧不要移植 Kiro Crew 应用。** 先把公司检查放进受保护的 GitHub ruleset，人仍是发布批准人。单轨道够用时用 [Spec Kit](https://github.com/github/spec-kit) 的规格链和人工检查点。多角色并行再加薄编排器。企业系统那一页样本还没写出来，微软侧的入口是 Entra Agent ID、Agent 365 和 Azure API Management 上的受控 MCP，而不是再造一块看板。

成熟度没有变：样本自标 early development。下面的改造顺序是架构建议，不是已实施的客户落地。

---

## Q1：方案价值在哪一层，不在哪一层？

组织交付速度通常不卡在敲代码。样本 README 把等待拆成四段：需求澄清、等人决策、测试/评审/发布打回、公司规则靠人肉核对。Agent 团队搬走的是这四段之间的搬运，人留在决策上。

| 层 | 样本里实际发生的事 | 方案里可以怎么说 | 不能怎么说 |
| --- | --- | --- | --- |
| 决策延迟 | 实测等待占 13 分钟中的 6 分钟、20 分钟中的 11 分钟、67 分钟中的 27 分钟 | 试点要分开记 agent/CI 时间和门禁等待。等待主导，说明瓶颈在人，这是成功读数，不是失败 | 「编码快了 3.1 倍」 |
| 完成定义 | `standards.json` 给规则号和责任部门；`tests/enterprise` 由编排器执行。PP-2：价保退差超过 30 万必须 CFO 审批，不能直接上线 | 至少有一条代码评审会放过、检查会拦住的业务规则 | 把引用规则号当成已执行 |
| 有界返工 | `test_owners` 按 glob 把失败退回角色；`max_fix_rounds` 为 2，评审回合为 1。运行 2 第一次合并只过了 28 条公司检查中的 5 条，自动退回直到 40/40 | 失败有责任人，循环有上限，上限之后升给人 | 让 agent 无限自修 |
| 发布裁决 | 运行 1：评审通过代码，人因价保超限退回。样本把这次削减记为 CNY 206,100 | 这是样本签字单上的记录，说明业务门禁抓到了代码评审没抓的事。未在本环境复现，不能写成客户节省 | 把它当成已验证的收入或成本节约 |
| 采纳方法 | `docs/guided-rehearsal.md`：1–2 周准备，一天在自己的仓库上做一个真实小功能，对照自己的完成定义打分，领导签字。基线不是生产力声明，也不能跨团队比 | 试点的产出是签字基线、留在 CI 里的检查、以及决策记录 | 用 `history.json` 做业务案例 |

CTO 视图里的 445 → 1,359、29.8 → 6.8 天、缺陷 10.9 → 6.1 / 100、按每天毛利 CNY 1,000 估算的约 CNY 430 万，全部是模拟组织的公式。收入由使用方自己填每天毛利，样本不猜收入。微软方案沿用这个纪律：毛利是输入，不是输出。

---

## Q2：哪些不变量值得移植？

编排器不运行 AI-DLC workflow engine，也不运行它的插件。它做的是更窄、也更值得抄的一件事：团队是数据，阶段提示词来自 14 个专家定义原文，检查和门禁在编排器侧。

```mermaid
flowchart TB
    subgraph control [控制面 · 要移植]
        Team[团队 JSON：角色、依赖、可写路径、门禁、检查责任人]
        Gate[人逐题决策，写入后续任务和 decisions.md]
        Pack[公司检查由编排器运行，失败退回责任人，最多 2 轮]
        Review[只读评审读完整 diff]
        Sign[只有人签字才合并进该次运行自己的 main]
    end
    subgraph data [数据面 · 不带生产凭据]
        Repo[starter 或客户仓库的分支 / worktree]
        Know[知识文档，agent 查阅并引用规则号]
        Site[非生产部署。样本强制 127.0.0.1，监听所有网卡会被停掉]
    end
    Team --> Gate --> Repo
    Know -.->|引用不是执行| Pack
    Pack --> Review --> Sign
```

| 不变量 | 样本里怎么做 | 微软侧对应控制 | 不要误读 |
| --- | --- | --- | --- |
| 团队是数据 | `app/team/team-*.json`：`depends_on`、`writable`、`gate`、`test_owners`、`standards_always`、`keywords` | 仓库里的 `sdlc/team.json`，加上组织级 Copilot custom agent 配置文件。单轨道可先用 Spec Kit workflow，不必上编排器 | 不要把团队编译进一款新应用 |
| 知识与检查分离 | `standards.json` 指向规范文档和规则号。`OVERLAY_PARTS` 在运行仓库还没有这些目录时，拷入 `aidlc/official`、`aidlc/knowledge`、`tests/enterprise` | 知识可以在仓库或经批准的 MCP。执行靠 GitHub ruleset 的 required status check。`checks/` 和 `.github/workflows` 由 CODEOWNERS 保护 | 引用 PRC-1 不等于 PRC-1 已执行。样本的拷贝也不是锁：写范围在合并时检查，干活时拦不住 |
| 人在门禁上逐题作答 | 范围 / 启动 / 发布。可讨论、批准、退回。决定写入后续角色任务和 `docs/aidlc/decisions.md` | GitHub environment 的 required reviewers，或一份缺失就拒绝进入下一阶段的决策文件。发布分支不要让 Copilot 的 approving review 计入合并要求 | Agent Framework 的 permission handler 批的是工具调用，不是范围门禁或发布门禁 |
| 失败退回文件责任人 | `test_owners` 的 glob；促销包里 `pp-*` 归后端，`fe-campaign*` 归前端 | Required workflow 解析失败并叫对应 custom agent，两轮后升级给人 | 不要按关键词自动组队来做受监管变更。样本的关键词路由是演示级，门禁上可以改团队 |
| 只读评审在发布之前 | `aidlc-architecture-reviewer-agent` 读完整 diff，可以退回 | 去掉编辑工具的 custom agent。Copilot code review 可以附加，不能代替业务检查 | 运行 1 已经证明：评审通过，业务规则仍可失败 |
| 签字才合并 | 只有已交付的运行能签字。合并进的是该次运行自己的 `main`，并记录签字人和每条人工决定 | 人合并 PR。GitHub audit log 留痕。发布不要 auto-merge，也不要由 agent 身份合并进客户主干 | 样本合并的不是客户生产主干 |
| 沙箱与凭据 | 站点 `HOST=127.0.0.1`，`lsof` 发现监听所有接口或网卡地址就停。安装时若同意自动批准，agent 可以在这台 Mac 上跑 shell。要求这台机器没有生产凭据和客户数据 | 试点仓库不含生产机密。Agent 身份与人的生产角色分开。需要离开笔记本时，再评估 Foundry hosted agent 的每会话沙箱 | 不要把样本的自动批准 shell 原样搬到有生产订阅的构建机 |

14 个专家定义来自 [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)，许可证 MIT-0，可以在注明出处后当作角色提示词的起点。它们不是微软产品，编排器也没有把它们当成可执行工作流引擎。

---

## Q3：什么场景适合，什么场景不要接？

| 场景 | 判断 | 原因 | 从哪一层进 |
| --- | --- | --- | --- |
| 内部 Web / 业务功能，完成定义里仍有人肉核对 | 现在适合 | 和唯一能跑的样本同形：规格、检查、评审、非生产部署 | 切入点 0，然后 1 |
| 价格、个人信息展示、品牌、账号规则能写成确定性断言 | 现在适合 | PP-2 这类规则才是样本相对「多写几行代码」的增量 | 切入点 0，检查包先于 agent |
| 团队已在 GitHub Enterprise + Copilot，开发机是 Windows | 现在适合，但不要安装这个样本 | 样本只在 Apple silicon macOS 上测过，一次只能跑一个。微软路径就是试点本身 | 切入点 1 |
| 遗留服务、ERP、财务和供应链要让 agent 改数据 | 以后，单独立项 | AWS 这一页状态是 planned。价值是「每次调用可描述、可授权、可审计」，不是编码速度 | 切入点 3。先在合成数据上把检查跑通 |
| 固件烧录、iOS 上架 | 不要用本样本承诺演示 | 车载排练指南是草稿，烧录门禁在开发中，移动样本是 planned。不可逆动作要另一套门禁 | 不纳入本次改造范围 |
| 「14 个 agent 替换 SDLC，并承诺 3.1 倍」 | 拒绝 | 倍数是模拟。编排器不跑 workflow engine。仓库自标早期开发 | 不写进方案 |
| Agent 会话里放生产数据或生产凭据 | 拒绝 | 提示词、读到的代码和知识会送到模型服务。样本明确要求只用允许外发的数据 | 非生产或合成数据 |
| 让 Copilot 的批准满足发布分支的合并要求 | 拒绝 | 与「人在发布门禁批准」冲突。GitHub 文档允许打开该策略，发布分支应保持关闭 | Ruleset 显式关闭 |

一天排练的适用边界也要写进 SOW：功能真实、小到一天做完、代表平时工作；16–32 名工程师加一名熟悉样本的引导人是 AWS 文档的编制，不是微软试点的人头定额。微软试点可以更小，但基线仍须领导签字，且不得跨团队比完成定义。

---

## Q4：微软参考架构怎么划控制面和数据面？

不要建第二套 Kiro。控制面落在客户已经有的 GitHub 和身份系统上。数据面是仓库分支、经批准的知识和非生产部署。企业系统接入是第三条轨道，样本没有实现，不能画成已交付。

```mermaid
flowchart LR
    subgraph cp [控制面]
        Contract[sdlc/team.json 或 Spec Kit workflow]
        Agents[Copilot custom agents]
        Gates[GitHub environment required reviewers]
        Checks[Actions required status checks]
        Id[Entra Agent ID · 每角色一个身份]
    end
    subgraph dp [数据面]
        PR[每角色一条分支或一个 PR]
        KB[仓库 knowledge/ 或经批准的 MCP 文档]
        NonProd[非生产部署目标]
    end
    subgraph ent [企业系统 · 样本未实现 · 预览要单独标注]
        A365[Agent 365 清单与访问决定]
        APIM[Azure API Management 执行 MCP]
        Data[业务系统。禁止直连数据库]
    end
    Contract --> Agents --> PR
    Gates --> Checks
    Checks --> NonProd
    Id --> A365 --> APIM --> Data
    KB --> Agents
```

产品边界，按 2026-12 公开文档：

- **GitHub custom agents** 是可复用角色：Markdown + YAML frontmatter，可限制工具，可挂 MCP。组织级和企业级可共享。Cloud agent、Copilot CLI、VS Code 都能用，但同一配置在不同环境的行为不一定相同。IDE 里直接对话，和把任务委派给 cloud agent，是两件事。
- **Spec Kit** 把意图放在实现前面：规格、计划、任务、收敛。Workflow 可以把命令、脚本和人工检查点串起来，该停就停。Extension 用来加质量门禁。它是单轨道过程脚手架，不是带路径所有权和失败退回的多角色编排器。
- **Copilot code review** 可由用户、仓库或企业 ruleset 自动请求。文档同时允许「Copilot 批准计入合并要求」。发布门禁不要开。代码评审也代替不了 PP-2 那种确定性检查。
- **Microsoft Agent Framework 的 GitHub Copilot agent**（2026-08 宣布 .NET 与 Python 稳定）把 Copilot CLI/SDK 的工具循环套进统一的指令、工具、审批和 OpenTelemetry 表面。默认敏感动作不跑，由你提供的 permission handler 批准。这解决的是工具审批，不是 SDLC 门禁。
- **Foundry hosted agents** 在 Build 2026 被描述为每会话独立沙箱，并可带 Entra Agent ID。生产依赖前要核对当前生命周期，不要把 2026 年 6 月博客里的「未来 30 天 GA」写成今天的事实。
- **Agent 365 + Azure API Management**（2026-10-09 公开预览）：Agent 365 管清单和访问决定，APIM 在运行时执行。v2 层做到服务器级阻断；AI Gateway 层才有单工具阻断、工具活动可观测，以及 Defender 与 Purview 对工具请求和结果的评估。预览不能当唯一生产依赖，回退是 APIM 策略 + Entra，清单先放在受保护的仓库里。

身份反模式按 [MCP on Azure 安全指南](https://microsoft.github.io/mcp-azure-security-guide/adoption/enterprise/lessons-access-and-data/)：每个 agent 用自己的 Entra Agent ID；面向用户的调用走 On-Behalf-Of；`oid`、`upn`、角色只从已验证令牌取，不从调用参数取。一个共享服务主体把发起人藏起来，是样本「人签字」模型的反面。

---

## Q5：四个切入点，按什么顺序做？

顺序是约束，不是菜单。上一层没有退出标准，不要买下一层的平台。

### 切入点 0 — 完成定义先变成检查（1–2 周准备 + 1 天）

不建编排器，不接新模型。选一个真实、小、有代表性的功能。把完成定义写成 5–15 条 agent 不拥有的检查，其中至少一条是代码评审会放过的业务规则，用来复现 PP-2 的教训。`checks/` 和 workflow 设 CODEOWNERS。每条人工决定写入 `docs/aidlc/decisions.md`，后续角色的任务必须读它。

退出标准：业务负责人签字的完成定义基线。没有生产力数字。团队留下功能、CI 里的检查和规则。这与 AWS 排练文档同一纪律。

### 切入点 1 — GitHub 上的单轨道控制面（已有 Copilot 的团队，约 2–4 周）

- Spec Kit：规格 → 计划 → 任务 → 实现。Workflow 在规格和发布前暂停等人。
- 四个 custom agent 就够：产品、架构、实现、只读评审。质量角色可以是检查的主人，不必先做成第五个会写代码的 agent。
- Copilot cloud agent 开一个 PR。Required status check 跑公司检查包。
- 发布环境 required reviewers 是人。关闭「Copilot approvals count toward merge requirements」。
- 写范围先做成合并时的 detective control：required workflow 拒绝落在角色 glob 之外的路径。这和样本一样，不是会话内预防。若该角色的 custom agent 去掉了编辑工具，预防才成立。

退出标准：一个功能由人合并。记分卡有等待时间、公司检查首次通过率、退回次数和责任人。若等待主导，你复现了样本的发现，试点成立。不要为了「看起来更快」拆掉门禁。

### 切入点 2 — 多角色并行的薄编排器（只有记分卡证明需要时）

触发条件：切入点 1 的退回集中在不同文件责任人，或两个角色在同一个 PR 里互相覆盖。否则不要做。

编排器只做样本编排器做的事：读团队 JSON，依赖满足就派发，每角色一条分支或一个 worktree，合并后跑检查，按 `test_owners` 退回，两轮后升级。运行时用 Agent Framework 的 Copilot agent，而不是移植 Python 看板。安全不允许笔记本自动批准 shell 时，再把会话放到 Foundry 的每会话沙箱，并给每个角色单独的 Agent ID。编排器身份可以跑检查，不能合并主干。

退出标准：两个角色并行，中间分支不靠人合并；可写路径之外的变更让 required check 失败。

### 切入点 3 — 企业系统（样本未实现，单独安全评审）

AWS 企业样本计划的四步，微软侧有更具体的控制面，但仍是计划对计划，不是对已运行样本的迁移。

1. **描述。** Agent 读代码和流量样本，起草 OpenAPI。主人在门禁上回答开放问题并批准。
2. **治理。** 行级、列级或字段级规则写成 agent 改不了的检查。不要把这项检查说成 Microsoft Fabric 已等价实现；访问规则落在 API 过滤、数据库 RLS 或 OneLake 安全里，以客户现有控制为准。
3. **暴露。** 批准的操作经 APIM 作为 MCP 提供。Agent 365 做清单和访问决定，APIM 执行。预览期间保留非预览回退。
4. **交付。** Agent 只调用受控 MCP，使用调用人的 OBO 令牌。不发数据库连接串。工具请求和结果进审计。AI Gateway 层才有工具级可观测；只有 v2 时，不要承诺单工具阻断。

退出标准：安全负责人签工具清单，并有一条可审计的调用路径。在此之前不接生产 ERP。

---

## Q6：试点记分卡记什么？

沿用样本对「一次交付」的定义，替换掉模拟系数。一次交付在指名的人签字之后才计数。发布后缺陷只有在发布后真的过了时间才计数；样本自己也没有把实测运行算进缺陷率。

| 字段 | 从哪来 | 试点怎么用 | 禁止 |
| --- | --- | --- | --- |
| 端到端时间，以及其中等待人的时间 | 样本 `run.json` / `events.jsonl` 的读法 | 每个门禁一段 | 用 6.8 天代替实测 |
| 公司检查 / 团队自写检查，首次合并通过数，退回责任人 | 测试墙和 `test_owners` | 证明完成定义在执行 | 只报最终 40/40，隐瞒第一次 5/28 |
| 每角色的 Copilot 用量或 token | 样本记的是 Kiro credits，34–51 / 次 | 记实际用量。不换算成人天成本 | 使用 CNY 2,000 → 452 的模拟公式 |
| 人在门禁写下的风险 | 签字单 | 定性证据，例如价保超限 | 把 CNY 206,100 写成客户节省 |
| 完成定义得分 | 排练记分卡，领导签字 | 本团队以后对照的基线 | 跨团队排名 |

毛利每天多少，若业务方自己有数，作为输入留在记分卡外。样本的算法是 `提前个数 × 提前天数 × 每天毛利`。没有客户自己的毛利，这一格空着。

---

## 决策矩阵

| 客户现状 | 建议 | 不要建议 |
| --- | --- | --- |
| 完成定义在 Wiki，发布靠人记得看 | 切入点 0。检查包先于任何 agent | 先买多智能体平台 |
| 已有 GitHub Enterprise 和 Copilot，一次一个 PR | 切入点 1。Spec Kit + custom agents + ruleset | 安装 Kiro 样本当试点 |
| 一次变更明显跨前后端，且退回互相覆盖 | 切入点 2 的薄编排器 | 移植看板和 CTO 视图 |
| 安全要求 agent 碰现有业务系统 | 切入点 3 的受控 MCP，合成数据先行 | 给 agent 数据库账号 |
| 要用 3.1 倍做立项 | 拒绝。给记分卡字段，不给模拟历史 | 把 `history.json` 换皮成微软案例 |
| 系统记录在 Azure DevOps，不在 GitHub | 同样的不变量：agent 改不了的流水线检查，环境审批做人门禁 | 发明一套 ADO 多 agent 产品。本页没有把 ADO 当成已验证的编排器 |

---

## 架构师检查清单

- [ ] 方案正文没有 3.1 倍、6.8 天、44% 缺陷、CNY 430 万、CNY 452。
- [ ] 价值陈述写成「决策时间成为关键路径」和「业务规则在发布前被检查拦住」，并注明实测未在本环境复现。
- [ ] 试点功能真实、小、有代表性；数据是合成的或允许送到模型服务的。
- [ ] 至少一条业务检查是代码评审会放过的，类似 PP-2。
- [ ] `checks/` 与 workflow 有 CODEOWNERS；agent 身份不能推默认分支。
- [ ] 发布环境的 required reviewer 是人；Copilot 批准不计入合并要求。
- [ ] 人工决定落在后续任务必须读取的文件里，而不只留在聊天记录。
- [ ] 失败退回有责任人，修复回合有上限。
- [ ] 写范围的控制被写成合并时检查，除非该角色的工具集已经去掉编辑。
- [ ] 没有生产凭据在 agent 环境里。监听所有接口的部署会被拒绝，或等价控制已写明。
- [ ] 企业系统轨道单独标注「样本未实现」。APIM 与 Agent 365 集成若仍为预览，写了非预览回退。
- [ ] 记分卡没有跨团队生产力比较。基线由该团队领导签字。
- [ ] 若引用 AI-DLC 专家定义，保留 MIT-0 出处，且没有把它说成微软方法论或可执行引擎。

---

## 来源

- 样本 README、`docs/guided-rehearsal.md`、`samples/enterprise-application-and-data/README.md`，仓库 `57d49e3`。
- `app/team/team-taoyuan-promo.json`：`standards_always` 含 PRC、MGN、PP、BR；`max_fix_rounds` 2；`test_command` 为 `node tests/enterprise/_run.cjs`。
- `app/backend/team/gitwork.py`：`OVERLAY_PARTS = ("aidlc/official", "aidlc/knowledge", "tests/enterprise")`，目标已存在则不覆盖。
- `app/packs/taoyuan-promo/tests/enterprise/pp-check.test.js`：PP-2，退差超过 30 万需要 CFO，不能直接上线。
- [GitHub Spec Kit](https://github.com/github/spec-kit) 与 [Spec Kit 企业扩展说明](https://developer.microsoft.com/blog/from-spec-first-to-enterprise-ready-extending-github-spec-kit)（2026-10-07）。
- [GitHub custom agents](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/customizations/custom-agents)。
- [配置 Copilot 自动代码评审](https://docs.github.com/enterprise-cloud@latest/copilot/how-tos/use-copilot-agents/request-a-code-review/configure-automatic-review)，含批准是否计入合并要求。
- [Agent Framework 与 GitHub Copilot harness](https://devblogs.microsoft.com/agent-framework/build-production-ready-agents-with-the-github-copilot-harness-and-agent-framework/)（2026-08-04）。
- [Foundry Agent Service，Build 2026](https://devblogs.microsoft.com/foundry/agent-service-build2026/)。
- [Agent 365 与 Azure API Management 的 MCP 治理](https://techcommunity.microsoft.com/blog/integrationsonazureblog/microsoft-agent-365-and-azure-api-management-integration-for-mcp-governance/4563335)（2026-10-09，公开预览）。
- [MCP on Azure：访问控制](https://microsoft.github.io/mcp-azure-security-guide/adoption/enterprise/lessons-access-and-data/)。
