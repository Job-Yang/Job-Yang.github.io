---
title: "agy 高阶命令实用指南"
description: "按开工前、开发中、收尾沉淀三个阶段，整理 agy 社区高频且有效的 10 个斜杠命令：用法、社区实践、边界、底层原理与跨 Harness 对照。"
publishedAt: 2026-12-01
category: "方法与工具"
tags: ["Antigravity", "agy", "AI Agent", "效率工具"]
draft: false
source: public-rewrite
---

在 `agy` 中，除 `/model`、`/usage` 等基础控制外，本文按研发阶段整理社区高频且有效的 10 个斜杠命令。每个命令主干只保留用法、作用与边界，底层机制折叠备查。

## 总览

| 阶段 | 命令 | 用途与适用场景 | 社区评价 |
| :--- | :--- | :--- | :--- |
| 开工前 | `/grill-me` | 模糊需求动工前，逐题反问对齐边界 | 常与 `/plan` 联用，减少脑补跑偏 |
| 开工前 | `/plan` | 多文件改造前只读调研并出计划 | 日常必备，常批注计划后放行 |
| 开发中 | `/btw` | 旁路快问快答，不写入主对话历史 | 零历史上下文负担，适合查 API 与语法 |
| 开发中 | `/compact` | 阶段切换时提炼摘要，清理旧噪音 | 主动带指令效果好；自动压缩偶丢约束 |
| 开发中 | `/fork` | 克隆已热身会话做方案对比 | 省去重读代码；注意不隔离本地文件 |
| 开发中 | `/goal` | 按可机检验收标准连续跑完 | 配单测有效；缺测试易改偏，超长运行偶卡住 |
| 开发中 | `/boost` | 面向单个难缠 Bug 深研与挑战验证 | 付费可用，解单点难题稳，耗时与消耗偏高 |
| 开发中 | `/swarm` | 拆分无写冲突模块并行开发与复核 | 提速约 `2x` 也约 `2x` 消耗，宽泛指令易耗尽额度 |
| 收尾沉淀 | `/browser` | 拉起独立浏览器代理实测页面与控制台 | 前端验收实用，依赖 Chrome 调试与端口就绪 |
| 收尾沉淀 | `/learn` | 将纠偏与流程沉淀为 Rules 或 Skill | 减少跨会话重复提醒，规则文件不宜堆长 |

---

## 开工前

### `/grill-me`（需求访谈）

- **用法**：输入 `/grill-me <需求描述>`，或与 `/plan` 联用为 `/plan /grill-me <需求描述>`。
- **作用与实践**：动笔前由 Agent 反向逐题追问隐藏约束与边界条件，附上推荐选项。Reddit（`r/google_antigravity`）用户常将其作为陌生技术栈或大功能的起手式，避免写到一半返工。
- **边界**：改动一两行的小需求无需开启。

<details>
<summary>原理：ask_question 单题渐进收敛</summary>

`/grill-me` 通过结构化提问工具（`ask_question`）执行单题渐进式收敛：每轮只挑架构分叉最大的问题发问，提供标注 `(Recommended)` 的推荐项，再依据回答动态裁剪后续问题树，在零代码改动成本阶段消除歧义。

</details>

### `/plan`（先规划再改动）

- **用法**：多文件改动前，在任务前加上 `/plan <需求描述>`。
- **作用与实践**：仅作只读调研并输出结构化方案，确认后才动手改代码。社区常见用法是把生成的计划当成在线文档划行批注，对齐改动边界后再放行。
- **边界**：涉及 1–2 个文件的小改直接指令更快；执行前需人工核对涉及的文件清单。

<details>
<summary>原理：写权限拦截与 Plan-Execute 分层交接</summary>

进入 Plan 模式后，宿主运行时在工具层与模型层同时施加约束：

- **写权限拦截**：编辑与写文件工具在运行时被直接拒绝，模型只能调用只读检索工具查清代码结构、接口契约与测试命令。
- **Plan-Execute 分层交接**：规划阶段由推理更强的规划模型制定方案、改动点、验收口径与 `Re-plan if` 熔断条件，经 `exit_plan_mode` 交由更快、低成本的执行模型落地；遇缺文件、连续两次验证失败或中途插话，执行模型通过 `enter_plan_mode` 或 `[plan review]` 交回规划模型裁决。

</details>

---

## 开发中

### `/btw`（旁路提问）

- **用法**：排障或编码途中需查询无关主线的概念时，输入 `/btw <问题>`。
- **作用与实践**：问答结果看完即收起，不写入当前主对话历史，因此既不打断排障上下文，也不会在后续几十轮里持续占用输入预算。
- **边界**：仅用于一次性快问快答；若需将结论用于后续改码，应在主对话中提出。

<details>
<summary>原理：旁路独立查询</summary>

`/btw` 发起一次独立的旁路查询，请求和回答均不写入主对话 transcript，既不打断当前推理焦点，也不会在后续几十轮中作为历史上下文重复计入输入消耗。

</details>

### `/compact`（上下文压缩，配合 `/context`、`/usage`）

- **用法**：里程碑切换或 `/context` 显示占用过高时，带保留指令执行，例如 `/compact 保留鉴权接口结论，清理前面编译报错日志，继续写单测`。
- **作用与实践**：清掉长会话积攒的废弃堆栈和过时 diff，恢复模型对当前目标的专注度并降低每轮输入体积。社区常在长任务中配合 `/context`（看窗口占用）与 `/usage`（看剩余配额）主动执行。
- **边界**：依赖系统自动触发压缩时，偶发会丢失「不要修改文件 X」类负向约束；发现异常时可用 `/rewind` 回退到上一节点。

<details>
<summary>原理：抑制 Context Rot 与定向 Checkpoint</summary>

长会话后半段判断力下滑通常源于上下文腐烂（Context Rot）：几十轮废弃报错堆栈和过时 diff 稀释了有效信息信噪比。

- **`/compact`**：将当前对话提炼为结构化语义 Checkpoint，携带指令可明确指定保留结论与丢弃过程。
- **`/usage`（别名 `/quota`）**：经本地内置 RPC 读取各模型池实时剩余比例与重置倒计时。

</details>

### `/fork`（克隆已热身会话）

- **用法**：读透复杂模块后需要试另一套改法时，输入 `/fork`（别名 `/branch`）切出平行会话；需回主线时执行 `/resume`。
- **作用与实践**：保留截至当前轮的完整阅读背景，省去新开空白会话重新喂文件的时间与 Token，社区常用于重构前的方案 A/B 对比。
- **边界**：**只克隆对话历史，不隔离本地文件与 Git 仓库。** 若分支需要修改代码，必须另切独立 `git branch` 防止覆盖工作区。

<details>
<summary>原理：会话消息树快照与目录共享</summary>

执行 `/fork` 时，运行时将截至当前轮的完整会话消息树克隆为独立新会话 ID，原会话保持静止。由于普通 `/fork` 仍共享同一份本地工作目录，只读比选可直接运行，涉及写文件则需另切 Git 分支或 worktree。

</details>

### `/goal`（按机检标准连续执行）

- **用法**：审定 `/plan` 且具备本地测试或类型检查时，执行 `/goal 按计划完成修改，直到 npm test 与 tsc 全部通过`。
- **作用与实践**：跳过每做两步就停下请示的默认节奏，自行完成编辑、跑测试、读报错与修正循环，适合边界清晰的批量迁移与修复。
- **边界**：必须提供机器可判定的验收条件，主观需求易导致大范围改偏并在测试失败时持续耗尽额度；社区亦偶有超长会话挂起（long-chat freeze）的反馈，卡住需重开会话。

<details>
<summary>原理：Edit-Verify-Fix 循环与闭源边界</summary>

开启 `/goal` 后，控制循环切至连续运行的 `Edit → Build/Test → Analyze → Fix`，自动读报错并重测直至达标。服务端控制续跑与判定无效空转的熔断阈值属平台闭源黑盒，因此需前置测试集或 `.agents/rules` 限制改动范围。

</details>

### `/boost`（单点难题深度攻坚，付费可用）

- **用法**：普通对话修两轮仍卡住的并发竞态、隐蔽状态缺陷或算法问题，带复现线索执行 `/boost <现象与相关文件>`。
- **作用与实践**：社区经验分工为「1 个难缠 Bug 用 `/boost`，多个独立文件用 `/swarm`」。在单点深水区问题上，定位与修复稳健度明显好过常规单轮追问。
- **边界**：仅付费订阅可用；单次耗时与额度消耗明显高于普通请求，常规开发无需开启。

<details>
<summary>原理：双管线路由与 Challenge Rounds</summary>

按公开平台文档，`/boost` 分两阶段运行：

- **定性路由**：Orchestrator 判断任务属性，路由至偏向编码的 `DeepCoder` 或偏向根因排查的 `DeepInvestigator` 管线。
- **挑战迭代**：Initial Worker 交出初版并跑测试后，Improvement Workers 发起多轮 Challenge Rounds 构造边界用例攻击缺陷并迭代修补，最后经 Orchestrator 独立复验输出 Diff。（服务端路由提示词与轮次上限未公开。）

</details>

### `/swarm`（多模块并行蜂群）

- **用法**：先用 `/plan` 切出互不重叠的文件清单，再执行 `/swarm 按计划并行修改 A、B、C 模块，并配一名验证员跑回归测试`。
- **作用与实践**：适合可无写冲突拆分的跨模块改造或多视角代码审查。Philipp Schmid（Google DeepMind Staff Engineer）于 2026-12-01 在 `philschmid.de` 发表的《What Are Agent Swarms?》给出了实测比例：约 4 个并行 Agent 耗时缩短约一半（`~2x` 提速），总 Token 消耗也约升至 `~2x`。
- **边界**：禁止下达「审查整个仓库」类无边界指令，Reddit（`r/google_antigravity`）大量反馈此类指令会让多个 Worker 全库扫描并在几分钟内耗尽 5 小时滚动配额。中等任务由强主模型（如 Gemini 4 Neon）单会话按序处理并要求独立复核通常更省额度。

<details>
<summary>原理：共享留言板、隔离副本与防死锁监控</summary>

Phil Schmid 在《What Are Agent Swarms?》中对比了它与传统多 Agent 的差异。传统模式为「主调度器带固定子树」，子 Agent 闷头做完后向父节点汇报，执行中发现新约束时无法横向互通。

`/swarm` 改为共享留言板架构，结合本地 `native_swarm`、`swarm_monitor`、`swarm_pane` 与 `swarm_narrator` 规范，其组件如下：

```mermaid
flowchart LR
    User["User"] <-->|"目标对齐与进度汇报"| Coord["Coordinator（只调度不写代码）"]
    Coord -->|"发布任务简报 / 切换模型"| Board["Shared Message Board（#seq / @mention / channels）"]
    Board <-->|"workspace: share 独立副本"| W1["Worker A（如 parser）"]
    Board <-->|"workspace: share / fork 复用"| W2["Worker B（如 ui）"]
    Board <-->|"workspace: inherit 只读验证"| Ver["Verifier（1:2 ~ 1:4 配置）"]
    Mon["Monitor（*/3 * * * * 巡检防死锁）"] -->|"读取状态与唤醒"| Board
    Board -->|"提炼 view.json / plan.json"| UI["Swarm Overview UI"]
```

- **`Coordinator` 与隔离 `Worker`**：`Coordinator` 只调度不写代码；写代码的 `Worker` 用 `workspace:"share"` 分独立工作副本（或 `"branch"` 隔离克隆），只读/验用 `inherit`，热启动复用历史可用 `fork:"<member>"`。
- **共享留言板**：引用前序结论只传序号 `#seq`（如 `@verifier check #4`），不复制摘要；`@name` 为点名唤醒，未被叫到时 `Worker` 在 `swarm_wait` 休眠且**零 Token 消耗**；超约 8 个成员可建领域频道。
- **`Verifier`、监控与切模型**：`Verifier`（`1:2 ~ 1:4`）只挑错不改代码；`swarm_monitor` 以 `*/3 * * * *`（`IsDaemon: true`）定时巡检防死锁；`swarm_pane`/`swarm_narrator` 投影视图；遇配额耗尽用 `swarm{action:"model"}` 原地切模型续跑。

</details>

---

## 收尾与沉淀

### `/browser`（真实页面验收）

- **用法**：确认本地服务已启动（如 `localhost:3000`），输入 `/browser 打开本地页面测试登录表单流程，检查控制台报错并截图`。
- **作用与实践**：用于前端或全栈交付前的端到端实测，能发现编译与单测覆盖不到的页面布局错位、交互卡死和异步控制台报错，且不污染主开发上下文。
- **边界**：纯后端开发用不上；依赖本地 Chrome 调试授权与端口可访问。

<details>
<summary>原理：Browser Subagent 上下文隔离</summary>

直接在主对话读取完整 DOM 树与连续截图，测试两三个页面即可消耗数万 Token。调用 `/browser` 时，主 Agent 派发独立上下文的 Browser Subagent，经 CDP 或内置浏览器处理页面交互与报错日志，仅回传精炼结果和关键截图。

</details>

### `/learn`（沉淀长期规则与技能）

- **用法**：纠正完项目规范（如「入参统一用 Zod 校验」）或跑通复杂构建脚本后，输入 `/learn` 将其持久化。
- **作用与实践**：避免每次新开会话重复嘱咐相同约束。社区常规做法是将简短硬规范存入 `AGENTS.md`，将多步骤工序沉淀为按需加载的 Skill。
- **边界**：`AGENTS.md` 等常驻规则每轮均计入输入，不宜将大段手册直接堆入其中。

<details>
<summary>原理：Rules 预算降级与 Skill 渐进式披露</summary>

`agy` 通过两套容量控制机制防止持久化知识挤满上下文：

1. **Rules 目录合并与预算降级**：`GEMINI.md` 或 `AGENTS.md` 从工作目录向上递归至仓库根目录收集并去重。单文件展开 `@` 引用上限 `24 KB`（`24,000` 字节），全局与常驻规则共享 `20,000` token 总预算（`defaultRulesBudget`），超额部分降级为文件路径指针按需读取。
2. **Skills 渐进式披露（Progressive Disclosure）**：多步骤流程存为 `skills/<name>/SKILL.md`。会话启动时主上下文仅注入 `name` 与 `description`，匹配任务时才加载正文与 `references/`、`scripts/`。

</details>

---

## 常用组合与范围说明

- **1–2 个文件的小改**：常规对话配 `/btw` 查零碎问题。
- **常规多文件功能**：`/plan` 审定范围 → 阶段切换用 `/compact` 清历史 → 前端加 `/browser` 实测 → 有新规范用 `/learn` 留存。
- **复杂或高风险任务**：`/plan /grill-me` 对齐需求 → `/fork`（另切 Git 分支）试方案 → 有单测配 `/goal` 自动跑通 → 单点难题用 `/boost`，可无冲突拆分模块时用 `/swarm`。

**计量与观察**：Antigravity 按实际工作量（上下文体积、Rules/MCP 规模、工具循环与并发子代理）计量而非按提问次数计费，指明精确文件路径并结合 `/context`、`/usage` 可减少无效消耗。

**未展开命令**：斜杠菜单中还有 `/teamwork`（面向跨天大改，社区普遍反馈消耗极猛且易在中途耗尽 5 小时配额触发锁定）与 `/schedule`（仅用于会话内定时唤醒，日常定时任务由跨会话的 `/automation` 承担），日常开发极少用到，本文不作展开。

---

## 跨 Harness 命令对照

下面列出这 10 个命令在 Claude Code、Codex CLI 与 Cursor 中的原生命令或等效方案，方便在不同 Harness 间迁移。

| `agy` 命令 | 通用程度 | Claude Code | Codex CLI | Cursor |
| :--- | :--- | :--- | :--- | :--- |
| `/plan` | 同名通用 | `/plan` | `/plan` | `/plan`（Plan 模式） |
| `/compact` | 同名通用 | `/compact`（配 `/rewind`） | `/compact` | `/summarize`（别名 `/compress`） |
| `/btw` | 同名通用 | `/btw` | `/btw`（或 `/side`） | 无同名内置 |
| `/fork` | 同名通用 | `/fork` | `/fork`（常配分支/worktree） | `/fork`（或 Duplicate Chat） |
| `/learn` | 思路通用 | `/memory`（`CLAUDE.md` / `.claude/rules/`） | `AGENTS.md` + Skill 目录 | `.cursor/rules` + Skill 目录 |
| `/grill-me` | 思路通用 | 社区 Skill（`grill-me`） | 社区 Skill（`grill-me-codex`） | 社区 Skill（`grill-me`） |
| `/goal` | 思路通用 | `/loop` 或社区 Ralph Loop | 外部循环脚本 / 子代理 | Cloud Agents（云端异步跑完提 PR） |
| `/browser` | 思路通用 | Playwright / DevTools MCP | Playwright / DevTools MCP | Cloud Agents 内置浏览器 |
| `/swarm` | 思路通用 | Agent Teams（Teammates + Mailbox） | 主控 + 自定义 TOML Subagents | `.cursor/agents/` 自定义子代理 |
| `/boost` | `agy` 专属 | 无内置等价，需自配多角色审查流 | 无内置等价，需自配子代理流 | 无内置等价，需自配子代理流 |

- **实现差异**：`/plan` 在 `agy` 中默认绑定宿主层只读拦截与双模型交接；`/browser` 与 `/swarm` 在 `agy` 中开箱做了独立子代理隔离与共享留言板封装，其他工具多需通过 MCP 或自定义代理配置组合实现。
- **平台专属**：`/boost`（以及未展开的 `/teamwork`）依赖平台闭源后端管线，其他 Harness 没有直接对应的内置命令。
