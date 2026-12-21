# AI-DLC 软件工程样本选型 FAQ

> 🌐 **Language / 语言**: **中文 (Chinese)** | **[English](aidlc-software-engineering-on-aws-selection-faq.en.md)**
> 🔗 **样本**: [aws-samples/sample-ai-for-software-engineering-on-aws](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws) @ `57d49e3`（2026-12-20 阅读）
> 📌 **证据等级**: 仓库 README 转述。促销/网页交付的分钟数与 credits 是样本作者在 2026-10 的实测记录；3.1 倍、6.8 天、缺陷下降 44% 是样本内置的**模拟组织**，不是本页复现，也不是客户承诺。
> 🔗 **续篇**: [控制面改造微软 SDLC](aidlc-microsoft-adaptation-faq.md) — 价值在哪一层、什么场景值得做、从 GitHub 检查包到受控 MCP 的切入顺序。

---

## 📌 核心结论速览（Executive Summary）

这个仓库回答的是一个工程问题，不是一个云产品问题：**已经在用 AI 编码助手的团队，怎样把「需求 → 公司自己的完成定义 → 发布」跑成可重复的 AI-DLC，而不是多写几行代码。**

1. **今晚能打开的只有一个样本。** `samples/agent-team-on-kiro-crew/` 是 Kiro Crew 应用。Mac + Kiro Crew 0.8+ + Node.js 22，`bash setup.sh` 约 10 分钟。一次交付消耗 Kiro Crew credits（作者记录 34–51），**不创建任何 AWS 资源**，站点只监听 `127.0.0.1`。
2. **3.1 倍不要写进方案。** CTO 视图里 60 人、12 周、交付 445 → 1,359、大需求 29.8 天 → 6.8 天、发布后缺陷 10.9 → 6.1 / 100，全部来自 `app/cto/history.json` 的模拟历史。可引用的实测是：8 个 agent 做促销功能，13 分钟和 20 分钟两次，检查 40/40（其中 28 条公司检查），credits 34 和 36。
3. **值得学的是控制面，不是 Kiro 品牌。** 公司标准写成可引用的知识，同一条规则再变成 agent 改不了的检查；人只在门禁上逐题决策；失败退回文件责任人；独立只读评审后才到发布门禁。这套边界可以映射到任何企业 SDLC，不必把客户迁到 Kiro。

成熟度：仓库自己标的是 **early development**，用于学习和评估，不是生产就绪。

---

## Q1：这个仓库交付什么，不交付什么？

每个样本试图把一条功能从需求做到「在团队自己的工具链上、按团队自己的完成定义、经过校验的发布」。建议布局是：

```text
samples/<sample-name>/
├── knowledge/           标准与引用文档，agent 查阅并引用
├── checks/              agent 不能改的检查
├── mcp/                 带护栏的工具连接器
├── reference-project/   用来练习的小项目
└── rehearsal/           一天引导排练的指南和记分卡
```

agent-team 样本是 Kiro Crew 应用，布局不同：编排器、看板、团队 JSON、starter、公司检查包、14 个 AI-DLC 专家定义（从 `awslabs/aidlc-workflows` 原样拷贝）。

它**不**交付：可上线的 AWS 落地架构、Bedrock/AgentCore 的可运行企业样本、iOS 发布列车、或 AI-DLC 工作流引擎本身。编排器「沿用阶段和专家定义」，README 写明它不运行 AI-DLC workflow engine 或其插件。

```mermaid
flowchart LR
    Req[一句话需求] --> Team[按关键词选团队 JSON]
    Team --> Gates[人在门禁逐题决策]
    Gates --> Build[角色并行，各写各的分支]
    Build --> Checks[编排器跑公司检查]
    Checks -->|失败| Owner[退回文件责任人]
    Checks -->|通过| Review[只读评审读完整 diff]
    Review --> Release[人批准后本地部署并签字]
```

---

## Q2：四个样本现在分别能用到什么程度？

| 样本 | 场景 | 状态 | 方案里可以怎么说 |
| --- | --- | --- | --- |
| [AI-DLC agent team on Kiro Crew](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/tree/main/samples/agent-team-on-kiro-crew) | 一句话需求 → 人工门禁 → 公司检查 → 独立评审 → 本机部署 → 签字 | **可安装运行** | 唯一能当晚演示控制面的样本。前提是 Mac，不是 Windows 笔记本 |
| [Embedded development](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/tree/main/samples/embedded-development) | C/C++ 固件与控制器；仿真先闭环，硬件动作走人审批 | **框架开放贡献** | 讲五块积木，不要讲成已产品化的嵌入式平台 |
| 其中 in-vehicle dev server | 开发服务器旁的车载软件：静态分析、重构、交叉编译、仿真目标对照基线日志 | **可用；排练指南是草稿** | 可讲机制，排练记分卡还不能当客户基线模板 |
| 其中 robot twin and flash gate | 数字孪生里先判断，人来烧录；软件更新走另一条路径 | **开发中** | 不要约客户做烧录演示 |
| Enterprise application and data | 遗留服务 / ERP / 财务供应链；OpenAPI、行列级权限、受控 MCP | **计划中** | 治理问题真实，样本还不存在 |
| Mobile, iOS first | 发布列车、商店审核、EC2 Mac、Device Farm | **计划中** | 同上 |

---

## Q3：一次 Web 交付实际怎么走？

AI-DLC 2.0 在上游是 5 个阶段、33 个 stage、14 个 agent。这个样本的编排器用专家定义原文当提示词，按阶段往下走，人在门禁停住。

| 步骤 | 发生什么 | 人做什么 |
| --- | --- | --- |
| 组队 | 需求里的词选择团队文件，预览角色、适用标准和知识库是否就绪 | 确认团队，或改一句需求换团队 |
| Ideation 1.1–1.4 | 意图、对照公司规则的约束、带开放问题的范围 | **范围门禁**：逐题作答，可讨论、批准或退回 |
| Inception 2.3–2.8 | 架构与接口契约、工作拆分、页面、验收标准 | **启动门禁**：不批准就不写代码 |
| Construction 3.2–3.6 | 安全合规变成检查；测试来自验收标准；后端/Web/必要时移动端并行，各占一个分支 | 不在这个阶段点头。检查失败由编排器退回责任人 |
| Review + Operation 4.1 / 4.3 | 只读评审读完整 diff；批准后部署角色在 `127.0.0.1` 拉起站点 | **发布门禁**，然后签字。签字才把运行分支合并进**该次运行自己的** `main` |

人的决定会写进后续角色的任务，并记到运行分支的 `docs/aidlc/decisions.md`。架构师接的是已经决定的事，不是范围角色的猜测。

三套随仓库附带的团队：

| 团队文件 | 角色 | 人工门禁 | 起点 | 公司检查 | 默认部署 |
| --- | --- | --- | --- | --- | --- |
| `team-taoyuan-promo.json` | 8 | 需求、上线 | `starters/mall` | 28（`packs/taoyuan-promo`） | `127.0.0.1:8090` |
| `team-aidlc.json` | 13 | 范围、启动、上线 | `starters/web` | 8（`packs/taoyuan-web`） | `127.0.0.1:8085` |
| `team-bugfix.json` | 2 | 无 | 你指定的项目目录 | 无 | 不部署 |

测试墙还会加上团队自己写的测试，所以一次运行的检查数通常多于上表。端口被占时部署角色会换空闲端口。14 个官方专家都装成了 Kiro Crew member；示例团队只用了其中一部分，其余留给自建团队 JSON。

---

## Q4：哪些数字是模拟，哪些是实测？

### 模拟组织（新安装打开 CTO 视图时看到的，不是结果）

来源：`app/cto/history.json`，由 `app/scripts/cto_history.py` 生成。一次交付在**有人签字之后**才计数。

| 结果 | 前 12 周 | 后 12 周 | 样本怎么算 |
| --- | --- | --- | --- |
| 同样 60 人的交付数 | 445 | 1,359 | 3.1 倍；周交付 37 → 113 |
| 周期：大 / 中 / 小 | 29.8 / 9.9 / 2.0 天 | 6.8 / 2.5 / 0.8 天 | 从 issue 创建到发布 |
| 新应用/功能提前上市 | — | 489 个，平均早 8.8 天 | **不猜收入**。你填每天毛利，它相乘。按每天 CNY 1,000 的例子约 CNY 430 万 / 12 周 |
| 每交付人天成本 | CNY 2,000 | CNY 452 | 人天 × 2,000 + 订阅（USD 40 / 人 / 月）÷ 交付的人天。约少花 CNY 690 万 / 12 周，仍是模拟 |
| 发布后缺陷 / 100 个新功能 | 10.9 | 6.1 | 发布后回报的修复，且能链回被修的交付。实测运行还没有发布后时间，**不计入**这个缺陷率 |

工作量折算：小/中/大交付值 1 / 5 / 30 人天；用了 agent 团队之后人自己的投入是 0.25 / 1 / 7 人天。这些系数是模型假设。

### 实测运行（2026-10，样本作者机器上的 `run.json` / `events.jsonl`，本页未复现）

| 运行 | 团队 | 需求到部署 | 其中等人 | Credits | 发布时检查 | 发布前退回 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 促销，8 agents | 13 分钟 | 2 个门禁等了 6 分钟 | 34 | 40/40，28 条公司检查 | 1 次，人在发布门禁退回：评审通过了代码，但促销方案的价保退款超过审批限额 |
| 2 | 促销，8 agents | 20 分钟 | 2 个门禁等了 11 分钟 | 36 | 40/40，28 条公司检查 | 3 次，检查退回：两条失败验收测试回到开发，一条错误测试回到测试 |
| 3 | 新内部网页，13 agents | 67 分钟 | 2 个门禁等了 27 分钟 | 48 | 26/26，8 条公司检查 | 1 次，检查退回 |
| 4 | 新内部网页，13 agents | 门禁过夜，无端到端分钟数 | — | 51 | 26/26，8 条公司检查 | 3 次检查退回；门禁讨论 2 轮 |

运行 2 里，第一次合并只过了 28 条公司检查中的 5 条，失败自动回到责任人，直到 40 条全过。运行 1 里人退回的不是代码风格，是业务规则：价保退款超限，方案改完才上线，CTO 视图记录削减了 CNY 206,100。

**读数方式：** 促销场景里 agent 干活大约 7–10 分钟，其余是人在门禁上决策。交付时间变成决策时间，这是这个样本真正想让你看见的机制。它不是「编码快 3.1 倍」的证据。

---

## Q5：什么时候拿它做客户排练，什么时候不要？

```mermaid
flowchart TD
    Start[客户想看 AI 如何走过完成定义] --> Q1{要当晚看到可运行的多 agent 交付?}
    Q1 -->|是，且有 Mac + Kiro Crew credits| Run[跑 agent-team 样本<br/>本机、无 AWS 资源、无生产凭据]
    Q1 -->|没有 Mac| Read[只讲控制面<br/>不要承诺现场演示]
    Start --> Q2{领域?}
    Q2 -->|Web 功能，完成定义=测试+评审+发布| Web[agent-team 或自建团队 JSON]
    Q2 -->|固件，台架不能被 agent 碰| Emb[嵌入式五块积木<br/>仿真先过，烧录每次人批]
    Q2 -->|ERP / 行列权限 / 受控 MCP| Wait1[样本计划中<br/>只讨论治理要求，不演示]
    Q2 -->|iOS 商店审核进完成定义| Wait2[样本计划中<br/>不把 EC2 Mac / Device Farm 说成已接通]
```

### 适合

- 客户已经有编码助手，卡在需求澄清、等待决策、测试退回和发布审批，想看「人只决策、检查不可改」长什么样。
- 有 Mac、Kiro Crew 0.8+（作者跑通过 0.8.0.9、0.9.0.4、0.11.2）、Node.js 22，并且接受 credits 成本。
- 嵌入式团队要讨论：数据手册事实要带来源页码、仿真不过不准上硬件、烧录/上下电每次人批、电压温度等物理门禁。

### 不适合

- 把 3.1 倍、CNY 430 万、缺陷下降 44% 写进商业论证。那是模拟，且收入取决于客户自己填的日毛利。
- 要在 Windows 开发机、客户 AWS 账号、或生产凭据旁边现场跑 agent-team。脚本和 app 只在 Apple silicon macOS 上测过；若 setup 时同意自动批准，agent 可以在这台 Mac 上跑 shell，写范围是合并时才检查，不是写的时候拦住。
- 把「企业应用与数据」「移动」当成可安装样本。页面自己写的是 planned。
- 期望它跑官方 AI-DLC 引擎或插件。它不跑。

---

## Q6：嵌入式和 Web 样本差在哪？

Web 样本的失败代价是一次检查红了、一次退回。嵌入式样本的失败代价可以是板子。所以框架多了三道门，而不是多一个编码 agent：

| 门禁 | 规则 |
| --- | --- |
| 质量门 | 仿真或仿真目标上的检查没过，不准上硬件 |
| 动作门 | 烧录、上下电、台架写操作，每一次都等人 |
| 物理门 | 电量、供电电压、温度等越界则拒绝动作 |

五块积木：带来源的硬件知识、AI-DLC 阶段加人决策、硬件前检查、连接器自己执行护栏（不依赖会话是否 `--trust-all-tools`）、agent 放在台架旁边但物理动作不自动重试。中断之后先核对目标状态。

`hw` 插件只加阶段和步骤，不能改写核心阶段。车载场景可用，机器人场景还在开发。

---

## Q7：护栏、限制，以及和企业 SDLC 的对照

样本强制的：

- 门禁不决策，运行不停在下一步。AI-DLC 专家团队在启动门禁之前不写实现。
- 公司检查从 `packs/<pack>/tests/enterprise/` 拷进每次运行的仓库，由编排器执行，agent 不能改。失败退回文件责任人，修复轮次有上限。
- 每个角色有可写路径；越界在合并时记为违规。
- 只读评审可以退回。
- 部署后用 `lsof` 核对监听地址；监听所有接口或网卡地址的站点会被停掉。
- 只有已交付的运行能签字。

样本不强制、必须靠运行方式补上的：

- 同意自动批准后，它打开的会话可以不询问就执行工具和 shell。**用没有生产凭据、没有客户数据的用户跑。**
- 提示词、读到的代码、查到的知识会送到模型服务。
- 看板、团队定义、任务简报、示例数据是简体中文。
- 一次只能跑一个；macOS only。
- Kiro Crew 0.9 把成员页改名为 Customize → Teammates，看板上有的提示还写着 0.8 的「代理」。

和企业里已经有的控制面对照（架构映射，不是产品替换）：

| 这个样本里的物件 | 企业 SDLC 里通常已经有的对应物 |
| --- | --- |
| 知识库，agent 引用规则编号 | 组织的工程标准、Agents.md、可检索的规范库 |
| agent 改不了的公司检查 | CI 必过检查、分支保护、策略即代码 |
| 范围 / 启动 / 发布门禁 | 需求批准、设计批准、环境保护的部署批准 |
| 失败退回文件责任人 | 测试归属和自动指派，而不是整包丢回「AI」 |
| 只读独立评审 | 不参与编写的评审者，读的是 diff 不是聊天记录 |
| 签字才合并进该次运行的 main | 发布责任人签字，证据留在交付单上 |

一天引导排练的用法也写在 `docs/guided-rehearsal.md`：用团队自己的仓库和完成定义做一条真实小功能，留下功能、CI 里的测试、以及 agent 工作时的知识与检查。记分卡是**这条团队自己的基线**，不是生产力声明，也不拿去和别的团队比。

---

## 📊 方案架构师选型矩阵

| 客户问题 | 建议 | 不要说的话 |
| --- | --- | --- |
| 编码助手写得很快，发布并没有变快 | 用本样本讲等待决策和检查退回，而不是再买一个编码模型 | 「上了就能 3.1 倍」 |
| 想今晚看多 agent 从一句话到本机站点 | Mac + Kiro Crew，跑促销样本，人在两个门禁点批准或退回 | 「Windows 上也能现场跑」 |
| 固件团队怕 agent 烧坏板子 | 质量门 / 动作门 / 物理门；车载场景可讲，机器人场景不要演示烧录 | 「agent 可以无人值守刷机」 |
| 要 agent 改 ERP，并且财务数据按人可见 | 把 OpenAPI、行列权限、审计过的 MCP 写成要求；样本仍是计划 | 「仓库里已经有受控 ERP 连接器」 |
| iOS 发布总被商店审核打回 | 把审核规则写进完成定义和检查；EC2 Mac / Device Farm 是计划中的接法 | 「样本已经接通 Device Farm」 |
| 客户在 GitHub / Azure 上交付，不想换工具 | 映射知识、不可变检查、门禁、责任人退回；Kiro 只是这个样本的运行时 | 「必须迁到 Kiro Crew」 |

---

## ✅ 读完可以做的检查清单

- [ ] 方案幻灯片里，3.1 倍、6.8 天、44% 缺陷、CNY 430 万都标成**模拟**，并注明收入要客户自己填日毛利。
- [ ] 若引用速度，只用 2026-10 的四次运行，并写明本页未复现；运行 4 没有端到端分钟数。
- [ ] 演示机没有生产凭据和客户数据；若不接受自动批准，就让每次工具调用停在 Kiro Crew 里等人。
- [ ] 不把 enterprise / mobile 计划页当成可安装软件。
- [ ] 嵌入式讨论先写清证据层级：仿真通过 ≠ 台架通过 ≠ 实机通过。
- [ ] 排练用客户自己的完成定义记分，不拿样本的模拟组织当基线。
- [ ] 清理用 `cleanup.sh`，它只删 `.install-state.json` 里记录的安装物。

---

## 延伸阅读（仓库内）

- 根 [README](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/blob/main/README.md)
- [agent-team README](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/blob/main/samples/agent-team-on-kiro-crew/README.md)
- [嵌入式框架](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/blob/main/samples/embedded-development/README.md)
- [一天排练](https://github.com/aws-samples/sample-ai-for-software-engineering-on-aws/blob/main/docs/guided-rehearsal.md)
- 上游方法：[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)
