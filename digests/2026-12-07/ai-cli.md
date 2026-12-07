# AI CLI 工具社区动态日报 2026-12-07

> 生成时间: 2026-12-07 03:45 UTC | 覆盖工具: 7 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/earendil-works/pi)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate the entire document, maintaining all the formatting, tables, markdown structure, and technical terminology. I need to preserve URLs, repository names, version tags, issue numbers, etc.

Let me translate section by section, making sure to use natural technical Chinese.
</think>


# AI 开发者工具生态全景报告 —— 跨工具对比分析

**日期：** 2026 年 12 月 7 日  
**范围：** Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code

---

## 1. 生态全景

AI 命令行工具领域正处于**快速成熟阶段**，七大平台当前均围绕子代理编排、会话持久化以及平台级可靠性进行迭代。三个明显的发展梯队浮现：Codex 和 Gemini CLI 以 nightly/alpha 构建高频发布，开发节奏极快；而 Copilot CLI 和 Pi 则依赖稳定发布节奏，覆盖面较小。各平台共同面临的痛点集中在配额/速率限制计费、跨平台 Shell 沙箱隔离以及代理输出期间的快捷键冲突——这说明整个行业正在共同攻克大规模构建可信自主编程代理的核心难题。

---

## 2. 活跃度对比

| 工具 | 仓库 | Issues（24h） | PRs（24h） | Discussions（24h） | Releases（24h） | 社区活跃度 |
|------|------|:---:|:---:|:---:|:---:|:---:|
| **Claude Code** | anthropics/claude-code | 50 | 0 | 不适用 | 无 | 中等 — 稳定节奏，Issue 积压较多 |
| **OpenAI Codex** | openai/codex | 50 | 11 条已合并 | 13 | 6 个 alpha 版本 | **高** — 夜间迭代节奏 |
| **Gemini CLI** | google-gemini/gemini-cli | 50 | 7 个开放 / 5 个已合并 | 不适用 | v0.73.0-nightly.20261207 | **高** — 激进的 nightly 迭代 |
| **Copilot CLI** | github/copilot-cli | 12 | 0 | 不适用 | 无 | 低 — 代码量小，功能稳定 |
| **OpenCode** | anomalyco/opencode | 50 | 10 条已合并 | 不适用 | 无 | **高** — 贡献者群体庞大 |
| **Pi** | earendil-works/pi | 25 | 4 | 1 | 无 | 中等 — 小众但活跃 |
| **Qwen Code** | QwenLM/qwen-code | ~50 | 50 | 不适用 | v0.29.5 stable + 1 个 nightly | **高** — 企业级发布节奏 |

> **关于"不适用"的说明：** Claude Code、Gemini CLI、OpenCode 和 Qwen Code 的 GitHub 仓库结构中未暴露 Discussions 标签页。这反映的是上游平台的产品决策，而非社区不活跃。这些工具以 Issue 和 PR 渠道为主要沟通方式。

---

## 3. 共同的技术方向

以下功能需求同时出现在**三个或以上**工具社区中，标志着行业层面的工程重点正在趋同：

### 子代理 / 多代理编排
- **Gemini CLI、OpenCode、Qwen Code、Claude Code** — 全部正在投入子代理生命周期管理：创建、中断级联、会话隔离以及跨会话状态共享。
- 具体需求包括：父代理中断信号传播（Gemini CLI #67302、OpenCode #67302）、子代理自动压缩时机（OpenCode #68782、Gemini CLI #22323）以及子代理模型选择灵活性（OpenAI Codex #66068、Qwen Code #12859）。

### Token 效率与上下文管理
- **Gemini CLI、OpenCode、Claude Code、Pi** — 全部社区都报告了会话压缩导致上下文丢失、工具 Schema token 膨胀以及 AST 感知读取优化需求。
- Gemini CLI 的"AST 感知文件读取"专题（#22745）与 OpenCode 的"超大型工具结果处理"（#11536）是针对同一根本问题的并行努力。

### 多账户 / 多供应商账号管理
- **Claude Code、Pi** — 两个社区都有长期悬而未决的 Issue（Claude #27302，Pi #8810），表现为供应商/账户注册无法跨会话类型持久化，导致静默回落到意外默认账户。

### Shell 沙箱隔离与安全
- **Gemini CLI、Qwen Code、OpenCode、Claude Code** — 四个平台并行推进操作系统级命令隔离、YOLO 模式防护栏（Gemini CLI #30552）、受限 Shell 配置（Qwen Code）以及 cross-spawn 漏洞修复（OpenCode #68513）。

### 平台可靠性 —— Windows 与 Linux
- **Claude Code、OpenAI Codex、OpenCode、Copilot CLI、Qwen Code** — 每款具备跨平台支持的工具都报告了 Windows 专属回归问题。最常见的包括：控制台窗口闪烁（OpenCode #52266、Copilot CLI）、ConPTY 进程泄漏（Qwen Code #11303）以及网络设置被覆盖（OpenAI Codex #62967、Copilot CLI #5686）。

### CLI / IDE 集成体验
- **所有工具** — 代理输出期间快捷键冲突、终端滚动行为、活动提示词期间的会话搜索功能以及 TUI 与 GUI 功能对等等问题，在整个生态中具有普遍性。

---

## 4. 差异化分析

| 维度 | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|-----------|-------------|--------------|------------|-------------|----------|----|-----------|
| **发布节奏** | 仅稳定版 | 夜间 alpha | Nightly | 稳定版 + 桌面同步 | 滚动发布 | 稳定版 | 稳定版 + nightly |
| **主要渠道** | GitHub Issues | Discussions + Issues | GitHub Issues | GitHub Issues | GitHub Issues | GitHub Issues | GitHub Issues |
| **目标用户** | 专业/企业开发者 | Pro 计划用户、Codex 订阅者 | Gemini 订阅者、AI 爱好者 | GitHub 用户、VS Code 用户 | 自托管 / 开源用户 | 追求 ACP 互操作性的开发者 | 中国市场、企业用户 |
| **核心差异化** | Anthropic 模型深度、Claude.ai 集成 | OpenAI 模型目录、ChatGPT Plus 集成 | Google 生态、Gemma 4、免费层 | GitHub 原生集成 | 可自托管、开源 | ACP 协议支持、协议无关 | Qwen 模型、中文支持、桌面应用 |
| **技术重点** | 可靠性、回归防控 | TUI 改进、配额计费 | 子代理架构、Token 效率 | 平台对等、Fusion 多模型 | 开源可扩展性、安全性 | 扩展提供商可靠性、多模态 | 托管代理、CI 可靠性、1.0 预览内核 |
| **安全模型** | 云优先、MCP 鉴权 | 云端配额制 | 云 + 本地 Ollama | 云优先 | 自托管、可配置 | 自托管、ACP 感知 | 云 + 自托管 |

### 战略定位
- **Claude Code** 以模型深度和集成深度（Claude.ai、Anthropic API）差异化，但发布节奏最为保守。
- **OpenAI Codex** 在迭代速度上领先（每天 6 个 alpha 构建），TUI 投入最大，定位为技术最敏捷的选择。
- **Gemini CLI** 追求最激进的架构（事件驱动内核、零依赖沙箱），代价是稳定性——目前有多个 P1 级挂起和回归问题待解。
- **Copilot CLI** 保持最小占用，通过 GitHub 生态锁定而非功能广度来竞争。
- **OpenCode** 独树一帜地占据自托管/开源细分市场，单个 PR 复杂度最高（安全加固、平台对等）。
- **Pi** 通过 ACP 协议支持实现差异化，定位为编辑器和代理后端之间的协议无关层。
- **Qwen Code** 在 CI 投入和托管代理基础设施上领先，面向企业级规模化部署。

---

## 5. 社区活跃度与成熟度评估

### 高活跃度（每日 / Nightly 迭代）
- **OpenAI Codex** 和 **Gemini CLI** 以接近创业公司的速度运转，每天合并 5–11 个 PR，持续发布 alpha/nightly 构建。风险：回归频繁引入；OpenAI Codex 的配额耗尽 Issue（#41220，117 条评论）部分可能源于发布节奏过快。
- **Qwen Code** 在所有工具中保持最高的原始提交量，追踪 50 个 PR 并设有专门的 CI 优化工作流。

### 中等活跃度（稳定节奏 + 集中爆发）
- **Claude Code、OpenCode、Pi** 发布稳定版本，但在特定功能上呈现集中式 PR 活动（例如 OpenCode 在安全性和 TUI 修复上某天合并了 10 个 PR）。
- 这些工具积累了大量未处理 Issue，表明产品路线图周期较长。

### 低活跃度（小覆盖面）
- **Copilot CLI** 活跃度较低，但维护着 12 个开放 Issue 队列，说明产品定位精准、覆盖面可控，缺陷面积极小。

### 社区规模信号

| 工具 | Issue 互动量（热门 Issue 评论数） | PR 总量 | 功能请求投票数 |
|------|:---:|:---:|:---:|
| **Claude Code** | #27302: 336 条评论，519 👍 | 低（今日 0） | 单 Issue 互动量最高 |
| **OpenAI Codex** | #41220: 117 条评论 | 高（11 条已合并） | 中等 |
| **OpenCode** | #59387: 443 条评论（免费层讨论帖） | 高（10 条已合并） | 高 |
| **Qwen Code** | #18258: 193 条评论 | 高（追踪 50 条） | 高 |
| **Gemini CLI** | #21409: 8 条评论 | 高（总计 12 条） | 中等 |
| **Pi** | #3200: 16 条评论 | 中等（4 条） | 中等 |
| **Copilot CLI** | #2165: 23 条评论 | 低（0） | 低 |

**Claude Code** 的 #27302（519 👍、336 条评论）是所有工具中单个 Issue 互动量最高的，表明其用户基数庞大且对特定功能的痛点反应强烈。

---

## 6. 趋势信号

### 社区反馈折射出的行业趋势

**1. 子代理架构已成标配**  
每款工具都在投入多代理编排——父子会话、中断级联和跨会话上下文共享。技术路线各异（Gemini CLI 的事件驱动内核、Qwen Code 的托管代理、Claude Code 的 MCP 子代理），但目标一致：将复杂任务可靠地分解为可委托的子任务。

**2. Token 效率成为下一个角力场**  
随着上下文窗口不断扩大，社区的关注点正从"我们能塞多少"转向"如何减少浪费"。AST 感知读取、精准 grep、按 Git 提交分摊 token（PromptBill）以及会话压缩改进，同时出现在四款工具中。

**3. 平台对等仍是遥不可及的目标**  
尽管跨平台开发已历时多年，每个工具的 Bug 队列中 Windows 专属问题仍占主导。控制台窗口闪烁、ConPTY 泄漏、钥匙串集成和沙箱行为差异在各平台上表现不一，没有任何工具实现完全对等。这是一个需要持续工程投入的领域。

**4. 安全性优先级持续上升**  
OpenCode 的 `cross-spawn` CVE、Gemini CLI 的 YOLO 模式防护栏以及 Qwen Code 的 CVE 审计自动化表明，随着这些工具走向成熟，安全加固正从可选项变为必选项。OpenCode SDK 中 `cross-spawn` 漏洞尤其值得注意——它影响下游使用者，后者可能尚未意识到自己携带了存在漏洞的间接依赖。

**5. ACP / 协议互操作性正在获得关注**  
Pi 的 ACP 协议支持（#4444，56 👍）和 OpenCode 对模型传输覆盖的兴趣（#68816）表明，生态圈正开始超越单体式 AI 集成思维，趋向协议级互操作。这有望在未来实现编辑器无关的代理后端和跨工具协作。

**6. 配额 / 速率限制计费是信任问题**  
OpenAI Codex 117 条评论的配额耗尽讨论串和 Claude Code 的 Amazon.com 屏蔽回归事件，都损害了用户对计费透明度的信任。随着这些工具向付费层级推进，账单准确性和用量可见性将成为竞争差异化因素。

**7. 桌面集成在走向成熟但仍脆弱**  
所有提供桌面应用的工具（Copilot CLI、Qwen Code、OpenCode）都报告了桌面专属功能的回归——沙箱配置超时、会话索引重建和 globalState 膨胀。桌面渠道比纯 CLI 部署更难稳定。

---

### 开发者参考建议

| 决策场景 | 建议 |
|---|---|
| **为团队选型** | 快速迭代需求优先选 **OpenAI Codex**；稳定性和模型深度优先选 **Claude Code**；自托管需求选 **OpenCode** |
| **开发插件/扩展** | 协议无关 ACP 集成目标选 **Pi**；开源扩展生态目标选 **OpenCode** |
| **评估长期维护** | **Qwen Code** 和 **Gemini CLI** 提交量最高——表明持续投入有保障 |
| **规避回归风险** | **Copilot CLI** 覆盖面最小；**Claude Code** 发布节奏最保守 |
| **安全敏感部署** | 等待 OpenCode 的 `cross-spawn` 修复（#68513）；持续关注 Gemini CLI YOLO 模式防护栏进展（#30552） |

---

*本报告综合自七大 GitHub 仓库的社区数据 · 2026-12-07*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate it accurately while preserving the Markdown structure, tables, links, and technical terminology. Let me carefully translate each section while maintaining natural Chinese technical writing style.

Key things to preserve:
- Tables with formatting
- Links and URLs
- Issue/PR references (#numbers)
- Code/technical terms
- Bold text
- The quote at the end

Let me translate section by section:

Title: "Claude Code Skills Community Highlights Report" → "Claude Code Skills 社区亮点报告"

I'll maintain the professional technical Chinese register throughout.
</think>


# Claude Code Skills 社区亮点报告

**数据来源：** github.com/anthropics/skills  
**报告日期：** 2026-12-07

---

## 一、热门 Skills 排行

由于数据集中未包含评论数统计，排行依据 PR 的新鲜度、覆盖范围及关联 Issue 交叉引用情况综合得出。

| # | Skill / PR | 功能概述 | 亮点 | 状态 |
|---|-----------|---------------|------------|--------|
| 1 | **[mcp-builder: MCP≥2.0 支持](https://github.com/anthropics/skills/pull/1742)** | 修复 `streamable_http_client` 导入命名及 MCP v2 自定义 HTTP Header 配置 | 关联 Issue #1668；解决了热门 Skill 的重大 API 变更兼容问题 | **OPEN** |
| 2 | **[notion-spec-to-implementation + quantitative-resume-auditor](https://github.com/anthropics/skills/pull/1245)** | 将产品规格/技术文档转换为 Notion 任务计划；按量化指标审核简历 | 双 Skill PR，涵盖项目管理与 HR 工具两个领域 | **OPEN** |
| 3 | **[proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** | 对 Solidity/Rust 智能合约进行静态分析；通过零存储 Merkle 协议将审计证明锚定至 TON 区块链 | 面向 Web3 开发者；开创性的区块链集成用例 | **OPEN** |
| 4 | **[md2video-audio](https://github.com/anthropics/skills/pull/1703)** | 将 Markdown 编译为带逼真人声的 MP4 视频，使用 Marp 实现 | 零成本 Skill；打通文档与演示工作流 | **OPEN** |
| 5 | **[pyxel: 复古游戏开发](https://github.com/anthropics/skills/pull/525)** | 使用 Pyxel 引擎在 Python 中创建、调试并验证复古游戏 | 长周期 PR（自 2026 年 3 月起）；无头测试与状态检查 | **OPEN** |
| 6 | **[webapp-testing: 移除 shell=True](https://github.com/anthropics/skills/pull/1980)** | 在 `with_server.py` 中消除 `subprocess.Popen(shell=True)`，防止 CWE-78 命令注入 | 关键安全修复；阻断未净化命令注入风险 | **OPEN** |
| 7 | **[document-typography](https://github.com/anthropics/skills/pull/514)** | 防止 AI 生成文档中出现孤行/寡行、编号错位等问题 | 解决所有文档生成类 Skill 的共性痛点 | **OPEN** |
| 8 | **[skill-creator: 隔离触发器评测](https://github.com/anthropics/skills/pull/1298)** | 修复评测脚本中的误触发、跨平台 `select()` 失败及多 worker 污染问题 | 复杂多平台兼容性修复；关联 Issue #1352 | **OPEN** |

---

## 二、社区需求趋势

从高互动量 Issue 分析可提炼出五大核心需求方向：

### 安全与信任边界建设
**46 条评论** — Issue #492 揭示了关键信任边界漏洞：`anthropic/` 命名空间下分发的社区 Skill 可能误导用户向非官方代码授予提升权限。这是该仓库内讨论热度最高的话题。

### 平台集成与共享机制
**17 条评论** — Issue #228 请求在 Claude.ai 中实现组织级 Skill 共享，消除通过 Slack/Teams 手动传输文件的需求。当前工作流的摩擦严重阻碍了企业级采用。

### 评测与测试可靠性
**13 条评论** — Issue #556 和 #1352 均指出 `run_eval.py` 在所有查询上产生 0% 触发率，使评测流水线从根本上失效。这削弱了 Skill 开发的质量保障体系。

### 开发者生产力提升
功能请求集中在：
- **智能合约审计**（ProofCore，聚焦 Web3）
- **从文档生成视频**（md2video-audio）
- **HPC 集群运维**（scnet-hpc skill）
- **企业邮件管理**（Issue #1143：21 个 👍 — 最高点赞数）

### 内容质量自动化
对以下 Skill 的需求：
- 文档排版与格式一致性
- Notion 项目跟踪集成
- 简历与 CV 量化审核

---

## 三、高潜力待发布 Skills

以下活跃 PR 覆盖范围广且关联多个活跃 Issue，预计未来合并概率较高：

| Skill | 来源 | 亮点 | 障碍 |
|-------|------|------|------|
| **compact-memory** | [Issue #1329](https://github.com/anthropics/skills/issues/1329) | 使用符号记号压缩 Agent 状态；降低长时运行 Agent 的上下文开销 | 提案阶段；需有负责人推进 |
| **agent-governance** | [Issue #412](https://github.com/anthropics/skills/issues/412) | AI Agent 的策略执行、威胁检测、信任评分与审计追踪 | 已关闭但仍被引用为未满足需求 |
| **scnet-hpc** | [PR #1615](https://github.com/anthropics/skills/pull/1615) | 基于配置的 SSH/Slurm 工作流，面向 HPC 集群 | 自 2026 年 8 月起处于停滞状态 |
| **theme-factory** | [Issue #2064](https://github.com/anthropics/skills/issues/2064) | Artifact 样式工具包；需改进描述清晰度 | 需完善文档 |
| **claude-api token 耗尽修复** | [Issue #1487](https://github.com/anthropics/skills/issues/1487) | 每次调用注入 156k tokens；耗尽上下文窗口 | 讨论活跃；尚未有 PR |

---

## 四、Skills 生态洞察

> **社区最集中的诉求是：安全加固、跨平台兼容的工具链——将 Claude Code 接入企业级和专业领域工作流（Web3、HPC、智能合约），同时解决当前影响 Skill 可靠性的信任边界和评测基础设施等根本性缺陷。**

---

*本报告数据基于 anthropics/skills 仓库截至 2026-12-07 的 50 个 PR 和 50 个 Issue（分别取前 20/15 条高优先级记录）生成。*

---

<think>The user wants me to translate the Claude Code Community Digest from English into Simplified Chinese. Let me go through the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully, maintaining the technical Chinese register and preserving all markdown structure.

Let me go through section by section:

Title: Claude Code Community Digest → Claude Code 社区速报

Date line: December 7, 2026 → 2026年12月7日
Source: github.com/anthropics/claude-code → stays as is

Section 1: Today's Highlights
- "The Claude Code community is experiencing a significant regression affecting Amazon.com access" → Claude Code 社区正遭遇一个严重的回归问题，Amazon.com 访问受到影响
- "Since December 5th" → 自12月5日起
- "multi-connector account support" → 多连接器账号支持

Section 2: Releases
- "No new releases were published in the last 24 hours." → 过去24小时内无新版本发布。

Section 3: Hot Issues
- 🔴 Critical Regression → 🔴 严重回归问题
- 🔐 Authentication & Security → 🔐 身份验证与安全


- ⚙️ Core Functionality → ⚙️ 核心功能
- 🐛 Other Notable Bugs → 🐛 其他值得关注的缺陷

Section 4: Key PR Progress
- "No pull requests were updated in the last 24 hours." → 过去24小时内无 PR 更新。

Section 5: Feature Request Trends
- "Analysis of open issues reveals these dominant feature directions:" → 通过分析公开的 issue，可以看出以下功能方向是社区的主要诉求

Section 6: Developer Pain Points
- 🚨 Immediate Concerns → 🚨 当前紧迫问题
- 🔄 Recurring Patterns → 🔄 反复出现的问题

Summary Statistics
- "Total Issues Tracked" → 跟踪的 Issue 总数
- "New Issues (24h)" → 新增 Issue（24小时）
- "Duplicate Amazon Reports" → Amazon 相关重复报告
- "Highest Engagement" → 最高互动量
- "Regression Reports" → 回归问题报告
- "Enhancement Requests" → 功能增强请求

Digest footer → 速报正文结束

Translation should be natural technical Chinese, maintaining the professional tone and format of a Chinese developer newsletter.
</think>


# Claude Code 社区速报

**日期：** 2026年12月7日
**来源：** github.com/anthropics/claude-code

---

## 1. 今日要闻

Claude Code 社区正遭遇一个严重的**回归问题**：自12月5日起，Amazon.com 的访问在 macOS、Windows 和 Chrome 平台均受到影响。该屏蔽问题引发了大量关注，用户提交了多份重复报告，社区互动活跃。与此同时，关于**多连接器账号支持**的功能请求仍然是仓库内讨论最多的 Issue，评论数达336条，收获519个 👍，反映出社区对更完善的账号管理功能的强烈需求。

---

## 2. 版本发布

过去24小时内无新版本发布。

---

## 3. 热门 Issue

### 🔴 严重回归问题：Amazon.com 屏蔽

**Issue #114233** | [macOS Chrome 回归问题](https://github.com/anthropics/claude-code/issues/114233)
- **状态：** Open | 148 条评论 | 181 👍
- **影响范围：** 自2026年12月5日起，Chrome 中的 Claude 会屏蔽所有 Amazon 域名（amazon.com、KDP、广告、产品页面），提示"由于安全限制不允许访问"
- **重要性：** 这是影响核心电商工作流的大范围回归，包括 AWS 控制台和 Kindle 出版平台

**Issue #114273** | [重复报告](https://github.com/anthropics/claude-code/issues/114273)
- **状态：** Open | 17 条评论 | 27 👍
- 确认该问题可复现，且仅限于 amazon.com（Walmart 等其他网站正常访问）

**Issue #114246** | [Windows 特定变种](https://github.com/anthropics/claude-code/issues/114246)
- **状态：** Open | 12 条评论 | 10 👍
- 包含 AWS 控制台屏蔽问题；approved sites/always-allow 设置无法覆盖

**Issue #114312** | [KDP 特定屏蔽](https://github.com/anthropics/claude-code/issues/114312)
- **状态：** Open | 7 条评论 | 5 👍
- Kindle Direct Publishing 功能自2026年12月5日起无法使用

---

### 🔐 身份验证与安全

**Issue #77473** | [macOS 不支持 Passkey/WebAuthn](https://github.com/anthropics/claude-code/issues/77473)
- **状态：** Open | 14 条评论 | 21 👍
- **影响范围：** 内置浏览器无法处理 Touch ID/passkey 身份验证，导致 GitHub 登录完全无法进行
- **重要性：** Passkey 正被越来越多主流平台采用，此问题阻塞了关键的身份验证工作流

**Issue #97299** | [SECRET 环境变量被静默忽略](https://github.com/anthropics/claude-code/issues/97299)
- **状态：** Open | 2 条评论 | 0 👍
- **领域：** MCP, 安全, 回归问题
- headersHelper 会静默忽略名称中包含"SECRET"的环境变量——若用户不知情，可能存在安全隐患

---

### ⚙️ 核心功能

**Issue #27302** | [多连接器账号支持](https://github.com/anthropics/claude-code/issues/27302)
- **状态：** Open | 336 条评论 | 519 👍
- **领域：** 身份验证, MCP, Claude Code Web, GitHub 集成
- **摘要：** 用户需要能够同时连接同一个连接器（如 GitHub）的多个不同账号
- **重要性：** 按社区互动量衡量，这是需求最高的特性；对于需要同时管理个人账号和工作账号的开发者来说至关重要

**Issue #85138** | [Skills 压缩后回放可选择退出](https://github.com/anthropics/claude-code/issues/85138)
- **状态：** Open | 12 条评论 | 2 👍
- **领域：** Skills
- Skills 缺少 frontmatter 选项来禁用压缩后的回放，导致 `$ARGUMENTS` 被重新执行，在实际场景中可能引发意外的 git push

---

### 🐛 其他值得关注的缺陷

**Issue #106330** | [Opus 5.5 忽略 CLAUDE.md/MEMORY.md 规则](https://github.com/anthropics/claude-code/issues/106330)
- **状态：** Open | 5 条评论 | 0 👍
- **领域：** 模型, Hooks (Windows)
- 模型频繁忽略显式的规则强制钩子，尽管配置了 PreToolUse/Stop

**Issue #102351** | [Auto 模式在 Edit/Write 时失败关闭](https://github.com/anthropics/claude-code/issues/102351)
- **状态：** Open | 5 条评论 | 2 👍
- **平台：** Windows | 2.1.299/2.1.300 中的回归问题
- Auto 模式分类器对工作目录中的 Edit/Write 操作返回无裁决，导致自动化工作流被阻塞

**Issue #110466** | [已禁用归属仍添加 Co-Authored-By](https://github.com/anthropics/claude-code/issues/110466)
- **状态：** Open | 3 条评论 | 0 👍
- 尽管配置了 `attribution.commit: ""`，提交 trailer 中的归属设置仍被忽略

**Issue #18047** | [更新提示在已完全更新时仍显示](https://github.com/anthropics/claude-code/issues/18047)
- **状态：** Open | 7 条评论 | 20 👍
- 持续的 UI 缺陷，导致用户已在最新版本时仍收到令人困惑的更新通知

---

## 4. 重要 PR 进展

过去24小时内无 PR 更新。

---

## 5. 功能需求趋势

通过对公开 Issue 的分析，可以看出以下功能方向是社区的主要诉求：

| 类别 | 示例 | 社区信号 |
|----------|----------|------------------|
| **多账号管理** | 多连接器账号支持 (#27302) | 519 👍, 336 条评论 |
| **Skills 可扩展性** | Frontmatter 退出选项 (#85138), 程序化上传 skill (#93163) | 持续关注 |
| **记忆持久化** | Web 与 CLI 共享内存 (#114453), 会话记忆未保存 (#114641) | 日益增长的诉求 |
| **语音/无障碍** | Projects 语音模式 (#114332) | 新需求 |
| **浏览器控制** | 智能打开标签页的静音控制 (#114384) | 小众但明确的需求 |

---

## 6. 开发者痛点

### 🚨 当前紧迫问题

1. **Amazon.com 屏蔽（12月5日回归）**
   - 影响 macOS、Windows、Chrome 集成
   - 阻塞 KDP、AWS 控制台、Seller Central 工作流
   - 社区正在提交重复报告——需要合并处理

2. **Passkey 身份验证失败**
   - 内置浏览器无法处理 WebAuthn/Touch ID
   - macOS 桌面用户完全无法登录 GitHub

### 🔄 反复出现的问题

1. **归属系统不一致**
   - 多份报告称禁用了 Co-Authored-By 仍出现
   - 会话提醒覆盖用户偏好设置

2. **指令遵循失败**
   - 模型忽略 CLAUDE.md、MEMORY.md 规则，尽管配置了强制钩子
   - 企业用户报告了跨项目上下文泄露

3. **Skills 压缩问题**
   - 压缩后回放导致陈旧参数被重新执行
   - 缺少退出机制，在生产环境中引发事故（意外的 git push）

4. **Remote Control 稳定性**
   - 网络短暂故障后会话被归档
   - Windows 上崩溃的服务器不会正确释放会话

5. **Auto 模式脆弱性**
   - 分类器对合法操作返回无裁决
   - 导致 Windows 上的工作流中断

---

## 汇总统计

| 指标 | 数值 |
|--------|-------|
| 跟踪的 Issue 总数 | 50 |
| 新增 Issue（24小时） | ~15 |
| Amazon 相关重复报告 | 4+ |
| 最高互动量 | #27302 (519 👍) |
| 回归问题报告 | 6+ |
| 功能增强请求 | 8+ |

---

*速报基于2026年12月7日 GitHub 活动数据生成*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate this English technical report about OpenAI Codex community digest into Simplified Chinese. I need to:

1. Translate all the text while preserving the exact Markdown structure
2. Keep all URLs, version tags, issue/PR numbers, code references exactly as-is
3. Use natural technical Chinese suitable for a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the whole output

Let me translate section by section, maintaining the formatting:

Title and date - straightforward translation
Section 1: Today's Highlights
Section 2: Releases - table
Section 3: Hot Issues - tables with links
Section 4: Key PR Progress - table
Section 5: Hot Discussions - list
Section 6: Feature Request Trends - table
Section 7: Developer Pain Points
Footer

Let me translate this carefully, making sure to use proper technical Chinese terminology and natural phrasing.
</think>


# OpenAI Codex 社区动态

**日期：** 2026-12-07
**期号：** 第 47 期

---

## 1. 今日要闻

Codex 团队在过去 24 小时内连续发布了六个 Rust alpha 版本（v0.176.0-alpha.24 至 v0.176.0-alpha.29），显示出快速的内迭代节奏。社区关注的焦点仍在配额耗尽问题上，跨报告追踪帖（#41220）已累计 117 条评论——较上周增长 3 倍，同时今天涌现了多份关于 Windows、macOS 和 CLI 平台"Selected model is at capacity"错误的最新报告。

---

## 2. 版本发布

| 版本 | 更新摘要 |
|---------|---------|
| **rust-v0.176.0-alpha.29** | alpha 系列最新版本；无变更日志 |
| **rust-v0.176.0-alpha.28** | — |
| **rust-v0.176.0-alpha.27** | — |
| **rust-v0.176.0-alpha.26** | — |
| **rust-v0.176.0-alpha.25** | — |
| **rust-v0.176.0-alpha.24** | — |

24 小时内发布六个 alpha 版本，表明迭代速度极为激进。公开渠道未提供变更说明，关注 Rust SDK 变更的用户应持续监控仓库的提交记录。

---

## 3. 热门 Issue

### 🔴 严重：配额与速率限制

**1. [元问题] 异常 Codex 用量/配额快速耗尽 (#41220)** — 117 条评论
社区首要关注事项。一个跨报告的汇总帖，收集了大量关于用量加速耗尽和账户计费不一致的报告。许多用户反映，与历史基准相比，积分消耗速度加快了 2–5 倍，但使用量并无相应增长。
- 🔗 https://github.com/openai/codex/issues/41220
- 👍 23

**2. 账户级持续性"Selected model is at capacity" (#66102)** — *今日新增*
配额使用率约 10% 的 Pro 计划用户，在 Desktop、CLI 和 ChatGPT Work 中均遭遇 300–374 秒的重试循环。这表明服务端容量限制可能与订阅等级存在错位。
- 🔗 https://github.com/openai/codex/issues/66102
- 👍 1

**3. HTTP 200 后流关闭，报错"Selected model is at capacity" (#64598)** — 28 条评论
六天内 Windows 平台成功率为 46%；重试延迟 300 秒。这指向服务端容量问题，而非用户侧问题。
- 🔗 https://github.com/openai/codex/issues/64598
- 👍 2

### 🟠 平台专项：macOS

**4. [macOS Desktop 26.1117.41037] 本地 Work 忽略网络设置 (#62967)** — 33 条评论
Codex 忽略用户启用的网络访问设置，强制应用 `CODEX_SANDBOX_NETWORK_DISABLED=1`。导致需要网络访问的本地开发工作流无法正常工作。
- 🔗 https://github.com/openai/codex/issues/62967
- 👍 9

**5. Cmd+Q 无确认弹窗 (#33052)** — 2 条评论，3 👍
长期存在的回归问题：macOS 用户按 Cmd+Q 后 Codex 直接退出，导致未保存的工作丢失。
- 🔗 https://github.com/openai/codex/issues/33052
- 👍 3

### 🟠 平台专项：Windows

**6. 数据丢失：CODEX_HOME 目录被删除 (#37419)** — 4 条评论
431 个会话线程中有 417 个丢失，且无任何错误日志。Windows 平台存在严重的数据完整性问题。
- 🔗 https://github.com/openai/codex/issues/37419

### 🟡 用户体验与工作流

**7. 归档聊天页面无删除选项 (#39839)** — 12 条评论，12 👍
用户无法删除归档会话——只能取消归档。这与官方文档描述不符。
- 🔗 https://github.com/openai/codex/issues/39839
- 👍 12

**8. [Bug] 网络安全/Daybreak 重复拦截 (#64217)** — 8 条评论
安全检查频繁打断工作流，且诊断信息有限；用户无法确认是什么触发了拦截。
- 🔗 https://github.com/openai/codex/issues/64217
- 👍 8

### 🟡 浏览器与计算机控制

**9. 浏览器发现超时，报 IAB 错误 (#62767)** — 3 条评论
macOS 用户在浏览器初始化时遇到 30 秒超时，以及任务所有权错误。
- 🔗 https://github.com/openai/codex/issues/62767
- 👍 1

**10. Codex Remote Control 持续转圈/不可用 (#62877)** — 6 条评论
授权设备上的远程 Codex 变得无响应；同时影响 iOS 和 macOS。
- 🔗 https://github.com/openai/codex/issues/62877
- 👍 2

---

## 4. 重要 PR 进展

过去 24 小时内的全部 11 个 PR 均由 `copyberry[bot]` 合并，聚焦于 TUI 改进：

| PR | 描述 |
|----|---------|
| **#66092** | 修复跨 TUI 面板切换时的会话历史分页问题 |
| **#66091** | 在 TUI 实验性菜单中暴露本地任务和云端任务 |
| **#66086** | 在 TUI 分离事件通道时保留当前显示的会话 |
| **#66071** | 更新 TypeScript SDK 构建工具链：切换至 `tsdown`，新增 `pnpm typecheck` |
| **#66068** | 新增按需 `list_agent_models` 工具，支持子代理模型选择 |
| **#66061** | 将排队的 TUI 帧请求合并为单次绘制 |
| **#66060** | 减少 TUI 补丁预览的渲染开销 |
| **#66037** | 在终端单元格尺寸变化时刷新 TUI 图片预览 |
| **#65973** | 在 TUI 中遵守模型所需的 Daybreak 访问权限 |
| **#65982** | 将设置更新示例改为任务级别配置 |
| **#65972** | 在角色说明中暴露可配置的代理并发限制 |

**亮点：** TypeScript SDK 迁移至 `tsdown` 并引入 Oxlint（#66071）改善了 SDK 消费者的开发体验。

---

## 5. 热门讨论

### 💡 创意点子

**1. 自主 GUI 测试与 Claude 对比 (#66048)**
提议为 Codex 添加自主图形界面测试功能，并比较其与 Claude 的能力差异。建议改进 Codex 的 GUI 自动化特性。
- 🔗 https://github.com/openai/codex/discussions/66048
- 👍 1

### ❓ 问答

**2. 设置了 `OPENAI_API_KEY` 但仍报错 (#66043)** — 1 条评论
用户反映 CLI 报错提示 API key 缺失，但已正确导出；`codex exec` 模式则正常工作。这表明两种运行模式对环境变量的处理存在差异。
- 🔗 https://github.com/openai/codex/discussions/66043
- 👍 1

**3. 技能文件夹应配置在哪里？(#9682)** — 4 条评论
用户期望有一个代理无关的文件夹来存放代理指令（类似 `Claude.md` 的用法）。目前仅限 `.codex` 文件夹。
- 🔗 https://github.com/openai/codex/discussions/9682
- 👍 1

**4. 如何在 VS Code 中查看 Codex 用量？(#4614)** — 1 条评论
Plus 计划用户希望在 IDE 中查看用量和账单信息。
- 🔗 https://github.com/openai/codex/discussions/4614
- 👍 4

**5. 大家是如何调试 MCP 服务器的？(#3402)** — 1 条评论
社区成员分享 MCP 服务器调试的工具和方法。
- 🔗 https://github.com/openai/codex/discussions/3402
- 👍 1

### 🛠️ 作品展示

**6. PromptBill：Git 仓库级本地 Token 追踪器 (#64945)** — 2 条评论
MIT 许可证的 CLI 和 MCP 服务器，解析 Codex 会话日志，将 Token 消耗归属到 Git 仓库，并生成客户端账单。
- 🔗 https://github.com/openai/codex/discussions/64945
- 👍 1

**7. DDK Session Mesh：P2P 任务交接 (#64655)** — 2 条评论
使 Codex 会话能够递归地将任务委托给对等节点，采用逐级审批的工作流。
- 🔗 https://github.com/openai/codex/discussions/64655
- 👍 1

**8. H0 Tape：面向代理阅读器的原生语言 (#66094)** — *今日新增*
一种实验性开源语言，专为编码代理设计，采用紧凑指令和位置寄存器。
- 🔗 https://github.com/openai/codex/discussions/66094
- 👍 1

**9. 超越 Token 压缩：确定性本地执行研究 (#66021)** — 1 条评论
实证研究探索确定性本地执行与大模型协作，以降低 Token 消耗。
- 🔗 https://github.com/openai/codex/discussions/66021
- 👍 1

**10. 通过不可变 Git 修订版稳定化插件市场 (#65497)** — 1 条评论
现场报告：使用不可变修订版解决插件指纹变更和钩子重新审批弹窗问题。
- 🔗 https://github.com/openai/codex/discussions/65497
- 👍 2

---

## 6. 功能需求趋势

对 50+ 个 issue 和 13 个讨论的分析揭示了以下主要主题：

| 趋势 | 热度 | 典型案例 |
|-------|-----------|---------|
| **可靠性与速率限制** | 🔥🔥🔥 | 配额耗尽、容量错误、重试循环 |
| **平台一致性** | 🔥🔥 | macOS 网络设置被忽略、Windows 会话删除、Linux 沙箱限制 |
| **上下文管理** | 🔥🔥 | 上下文压缩保留 187K 上下文、会话持久化 |
| **浏览器/计算机控制** | 🔥🔥 | 超时问题、沙箱配置、发现失败 |
| **CLI/TUI 改进** | 🔥 | 按需模型查询、并发限制、会话历史处理 |
| **插件/扩展生态** | 🔥 | 技能文件夹配置、MCP 服务器支持、市场稳定性 |
| **用量可视化** | 🟡 | 用量仪表盘、账单透明度、Token 归属 |

---

## 7. 开发者痛点

1. **配额耗尽不可预测** — 用户无法核对账单报告与实际用量的对应关系；#41220 追踪帖表明存在系统性计费问题。

2. **"模型容量满"循环** — 配额仍有大量剩余的 Pro 用户遭遇 300–374 秒重试延迟，暗示服务端存在 bug 而非真正的容量不足。

3. **平台级回归问题** — macOS 网络设置被忽略、Windows 会话丢失、Linux 沙箱限制等问题表明平台测试存在碎片化。

4. **浏览器自动化脆弱** — 云端浏览器初始化和发现超时破坏了自动化工作流。

5. **MCP 服务器调试不透明** — 生产环境中诊断 MCP 服务器失败的工具严重不足。

6. **技能/插件配置过于死板** — 用户期望代理无关的配置位置，目前被限制在 `.codex` 文件夹内。

7. **TUI 稳定性缺口** — 尽管本周有 11 个 PR 修复 TUI 问题，用户仍报告会话历史分页和事件通道处理方面的问题。

---

*动态正文完*

*数据来源：2026-12-07 github.com/openai/codex*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese, preserving all Markdown structure exactly, and using natural technical Chinese register. Let me translate this carefully.

Let me go through the document section by section:

1. Title and date
2. Section 1: Today's Highlights
3. Section 2: Releases (table)
4. Section 3: Hot Issues (with subsections for P1 and P2)
5. Section 4: Key PR Progress (table)
6. Section 5: Feature Request Trends (table)
7. Section 6: Developer Pain Points (numbered list)
8. Footer note

Let me translate this carefully, keeping the structure, URLs, numbers, etc. as-is, and converting to natural technical Chinese.

Key terms to consider:
- "Community Digest" - 社区动态
- "Highlights" - 今日要闻
- "Releases" - 发版动态
- "Hot Issues" - 热门议题
- "Key PR Progress" - 重要 PR 进展
- "Feature Request Trends" - 功能需求趋势
- "Developer Pain Points" - 开发者痛点
- "nightly build" - 夜间构建版
- "hangs" - 卡死/挂起
- "subagent" - 子代理
- "sandboxing" - 沙箱
- "token" - token（保持英文或翻译为令牌）
- "turns" - 轮次
- "hooks" - 钩子
- "settings.json" - settings.json
- "MCP" - MCP
- "AST-aware" - AST 感知型


- "CI mode" - CI 模式
- "workflow" - 工作流

Now I'll produce the full translation.
</think>


# Gemini CLI 社区动态 — 2026-12-07

---

## 1. 今日要闻

v0.73.0-nightly.20261207 夜间构建版于今日发布，过去 24 小时内 PR 活动显著增长 —— 共提交 7 个新 Pull Request，合并 5 个。议题方面，代理卡死行为与子代理恢复边界情况持续占据主导，其中两个 P1 级别 bug（#21409、#22323）引发了最多的社区讨论。今日新增的一个值得关注的 triage 项（#30664）暴露了 Windows 环境下 `~\\` 路径展开的回归问题。

---

## 2. 发版动态

| 版本 | 概要 |
|---|---|
| **v0.73.0-nightly.20261207.g8ba1fdb29** | 由机器人执行的自动化夜间版本递增。完整变更日志：[compare v0.73.0-nightly.20261206…20261207](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261206.g8ba1fdb29...v0.73.0-nightly.20261207.g8ba1fdb29) |

---

## 3. 热门议题

### 🔴 P1 — 严重 / 高优先级

**1. [通用代理（Generalist agent）无限卡死](https://github.com/google-gemini/gemini-cli/issues/21409)** *(14 👍 · 8 条评论 · P1)*
Gemini CLI 将任务委托给通用代理后，即使在创建文件夹等简单操作上也会无限卡死，等待一小时后仍无响应。变通方案：告知模型不要使用子代理可以解决。此问题严重影响核心工作流。

**2. [子代理在达到 MAX_TURNS 后仍报告 GOAL 成功](https://github.com/google-gemini/gemini-cli/issues/22323)** *(2 👍 · 14 条评论 · P1)*
`codebase_investigator` 子代理在达到最大轮次限制、尚未完成分析的情况下，仍报告 `status: "success"` 且终止原因为 `GOAL`。这会静默掩盖失败，对自动化流水线来说是一个严重的正确性问题。

**3. [browser 子代理在 Wayland 下失败](https://github.com/google-gemini/gemini-cli/issues/21983)** *(1 👍 · 4 条评论 · P1)*
浏览器代理在 Wayland 环境下存在特定的失败模式。跨平台可靠性问题，考虑到基于 Wayland 的 Linux 桌面用户群体在增长，这一点值得关注。

**4. [get-shit-done 输出钩子导致崩溃](https://github.com/google-gemini/gemini-cli/issues/22186)** *(0 👍 · 3 条评论 · P1)*
在 get-shit-done 钩子的最终总结输出阶段可复现地崩溃，具体发生在即将完成之前。

---

### 🟡 P2 — 中优先级

**5. [注册超过约 128 个工具时报 400 错误](https://github.com/google-gemini/gemini-cli/issues/24246)** *(0 👍 · 3 条评论 · P2)*
当可用工具数量超过约 400 个时，Gemini CLI 会抛出 HTTP 400 错误，表明模型上下文窗口或工具路由逻辑未能优雅地限制作用域。

**6. [浏览器代理忽略 settings.json 配置覆盖（如 maxTurns）](https://github.com/google-gemini/gemini-cli/issues/22267)** *(0 👍 · 5 条评论 · P2)*
浏览器代理完全绕过了全局及项目级的 `settings.json` 配置，使得项目级定制对该代理完全无效。

**7. [Gemini 不会主动使用 skills 和子代理](https://github.com/google-gemini/gemini-cli/issues/21968)** *(0 👍 · 7 条评论 · P2)*
模型几乎从不主动调用自定义 skills 或子代理，即使任务与已注册的 skill 描述直接相关。

**8. [符号链接的代理文件未被识别](https://github.com/google-gemini/gemini-cli/issues/20079)** *(0 👍 · 5 条评论 · P2)*
在 `~/.gemini/agents/` 中通过符号链接定义的代理会被静默忽略，限制了跨多个工作区管理代理定义的用户。

**9. [支持 AST 感知型文件读取、搜索与代码库映射](https://github.com/google-gemini/gemini-cli/issues/22745)** *(1 👍 · 7 条评论 · P2)*
一个 epic，追踪如何利用 AST 感知型工具减少 token 消耗、提升方法级读取和代码搜索的精度——这是一个重要的效率和质量杠杆。

**10. [通过模型 bash 亲和性实现零依赖 OS 沙箱](https://github.com/google-gemini/gemini-cli/issues/19873)** *(1 👍 · 9 条评论 · P2)*
提议利用 Gemini 3 原生的 bash 能力实现零依赖的操作系统沙箱和执行后意图路由，这是一个重要的安全/用户体验架构方向。

---

## 4. 重要 PR 进展

| PR | 作者 | 领域 | 概要 |
|---|---|---|---|
| [#30552](https://github.com/google-gemini/gemini-cli/pull/30552) — *在 YOLO 模式下尊重 taint/构建文件检查* | zhoulujue | 安全 | 确保在 taint 分析和构建文件检查阶段正确遵循活跃的 `--approval-mode=yolo` 标志，防止在可信工作流中出现意外的安检拦截。 |
| [#30660](https://github.com/google-gemini/gemini-cli/pull/30660) — *在非交互模式下跳过终端警告* | kirpajeet12 | cli | 使用 `--prompt` + `--output-format json` 无人值守运行时，抑制 256 色和终端兼容性警告，清理自动化流水线输出。 |
| [#30661](https://github.com/google-gemini/gemini-cli/pull/30661) — *支持删除短 ID/含连字符的会话* | rambollee | 核心 | 修复了 `--delete-session` 和 `/resume` 在会话名称少于 8 个字符或前 8 位包含连字符时失败的回归问题。 |
| [#30400](https://github.com/google-gemini/gemini-cli/pull/30400) *(已合并)* — *在 ACP 模式下沙箱执行前跳过 stdin 读取* | Raamia | cli | 通过在启用沙箱时跳过沙箱前的 stdin 读取，解决了 ACP 客户端挂起问题。 |
| [#30406](https://github.com/google-gemini/gemini-cli/pull/30406) *(已合并)* — *更正默认文件夹信任文档* | jipeng6036-del | 文档 | 修补了受信任文件夹指南，准确反映文件夹信任默认已开启。 |
| [#30533](https://github.com/google-gemini/gemini-cli/pull/30533) — *轮次取消时同步取消 media token 计数* | LetMeSleep8h | 核心 | 将轮次中止信号传播到 media token 计数请求，使 CLI 在用户取消时能立即停止生成。 |
| [#30528](https://github.com/google-gemini/gemini-cli/pull/30528) — *从子目录正确分类项目本地安装* | Lokesh0652H | cli | 修复了从 monorepo 子目录或 workspace 包启动时，将本地 Gemini CLI 安装误判为全局 npm 包的问题。 |
| [#30521](https://github.com/google-gemini/gemini-cli/pull/30521) — *在 stream-json 中报告失败 shell 命令的错误状态/退出码* | zsicheng0214 | cli | 在 `--output-format stream-json` 模式下，失败的 shell 命令现在正确报告 `"status"` 和非零退出码，而不是静默掩盖错误。 |
| [#30523](https://github.com/google-gemini/gemini-cli/pull/30523) — *在 migrate 时将钩子触发条件拆分合并为独立字面量条目* | ayam04 | 钩子 | 将 Claude SessionStart 正则触发条件（`startup\|resume\|clear\|compact\|fork`）拆分为独立字面量条目，使 Gemini 的钩子匹配器能正确触发。 |
| [#30524](https://github.com/google-gemini/gemini-cli/pull/30524) — *将 MCP 服务端 instructions 保留在 Tier 1 系统指令中* | cirwel | 核心 | 将 MCP `initialize.instructions` 移回 Tier 1 系统指令层，确保在交互模式下能触达模型，并在异步 MCP 启动期间保持同步。 |

---

## 5. 功能需求趋势

从过去 24 小时内所有更新的 50 个开放议题来看，社区需求集中指向四个主要方向：

| 趋势 | 关键议题 | 重要性 |
|---|---|---|
| **🔧 代理可靠性与恢复** | #21409, #22323, #21983, #22186, #21968 | 核心正确性：卡死、静默失败和子代理上下文缺失直接损害了自动化使用场景的信任度。 |
| **🛡️ 安全与沙箱** | #19873, #22672, #23571 | 对 OS 级沙箱、破坏性命令防护机制以及模型临时脚本写入位置管控的需求。 |
| **🧩 子代理架构** | #20195, #18282, #18283, #22601, #22598, #18287 | 对子代理模型的大量投入：发现机制、评估策略、轨迹可见性、并行协作，以及对 codebase investigator 的重命名。 |
| **⚡ Token 效率与 AST 感知** | #22745, #22747, #19561, #22746 | 多条并行探索线：AST 感知型读取、精确 grep 和代码映射，旨在对抗每轮约 36.6k token 的基线并减少上下文膨胀。 |
| **🌐 浏览器代理成熟度** | #22232, #22267, #21409 | 会话接管/韧性、配置覆盖传播和 Wayland 兼容性代表了一条专门的浏览器代理可靠性工作流。 |

---

## 6. 开发者痛点

社区数据揭示了使用 Gemini CLI 过程中的反复出现的摩擦点：

1. **代理卡死与静默失败** — 通用代理在简单操作上卡死，以及子代理在达到轮次上限后仍报告成功，是社区反馈最强烈的问题，直接影响真实编码场景中的工作效率。

2. **配置未生效** — `settings.json` 中的配置（如 `maxTurns`）被浏览器代理忽略，以及符号链接的代理文件无法识别，说明配置系统和发现机制存在缺口。

3. **工具规模触及上限** — 400 个工具的硬性上限导致 HTTP 400 错误，加上模型在多处创建临时脚本，表明工具作用域管理在大型 MCP/工具生态下还不够成熟。

4. **非交互 / CI 模式细节打磨** — 本轮中有多个 PR 着力解决非交互模式问题：多余的终端警告、stream-json 输出中缺失的错误码、沙箱启用时的 stdin 处理。这些对将 Gemini CLI 嵌入自动化流水线的开发者至关重要。

5. **子代理利用不足** — 尽管在子代理基础设施上投入了大量资源，用户反馈模型几乎从不主动调用 skills 或子代理，提示提示词或调度逻辑尚需调优。

---

*数据来源：github.com/google-gemini/gemini-cli · 数据窗口：2026-12-07 · 所有议题/PR 链接均使用完整 GitHub URL 以便直接跳转。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the entire content while preserving all Markdown formatting
2. Keep all technical terms, URLs, issue numbers, usernames, version tags, etc. in their original form
3. Use natural technical Chinese - not a literal word-for-word translation
4. Output ONLY the translation, no explanations or markdown fences

Let me go through the document carefully:

Title: "GitHub Copilot CLI Community Digest" → "GitHub Copilot CLI 社区简报"

Key terms to translate consistently:
- repository → 仓库
- releases → 发布版本 / 版本更新
- issues → Issue / 问题
- pull requests → Pull Request / PR
- hot issues → 热门 Issue
- critical → 关键 / 高优先级
- performance → 性能
- UX → 用户体验
- platform → 平台
- integration → 集成
- feature requests → 功能请求 / 特性请求
- triage → 待分类
- summary → 摘要 / 概要
- impact → 影响
- author → 作者
- comment → 评论
- blockquote → 阻止 / 阻断
- regression → 回归问题
- cold-start → 冷启动
- flag → 参数 / 标志
- schema → Schema / 结构定义
- validation → 验证
- race condition → 竞态条件
- timeout → 超时
- ANSI escape → ANSI 转义序列
- PTY → PTY（伪终端）
- sandbox → Sandbox / 沙箱
- keychain → 密钥链 / Keychain
- skill → Skill（技能）
- scroll → 滚动
- Auto-scroll → 自动滚动
- multi-model → 多模型
- routing → 路由
- debug → 调试
- transparency → 透明度 / 可观测性

Let me translate section by section, making sure the Chinese sounds natural and professional.
</think>


# GitHub Copilot CLI 社区简报

**日期：** 2026-12-07
**仓库：** github.com/github/copilot-cli

---

## 1. 今日要闻

Copilot CLI 社区本日在平台稳定性和用户体验改进方面表现活跃。围绕 Ubuntu 密钥链认证（23 个 👍）和桌面应用沙箱配置超时（回归问题）出现了多个关键问题。三个带有 triage 标签的新 Issue 涉及模型路由和 Fusion 模式可见性，表明社区对多模型 AI 功能的关注度持续上升。

---

## 2. 版本更新

**过去 24 小时内无新版本发布。**

当前稳定版本仍为 **1.0.119-3**（随桌面应用 1.6.1/1.6.2 捆绑）。

---

## 3. 热门 Issue

### 🔴 关键优先级

**#2165** — Ubuntu 密钥链支持失效 *(OPEN)*
- **作者：** AndreaPi | 23 👍 | 8 条评论
- **摘要：** 存在两个独立问题：(1) 官方故障排查文档错误地假设 Ubuntu 已预装 `secret-tool`，导致认证失败；(2) 密钥链集成本身功能失效。
- **影响：** 阻断 Linux 开发者的认证流程，影响 Ubuntu 系系统的使用普及。
- **链接：** [github/copilot-cli#2165](https://github.com/github/copilot-cli/issues/2165)

**#5686** — 桌面应用 1.6.x：新会话失败，显示 "Timed out applying the Sandbox configuration" *(OPEN — 回归问题)*
- **作者：** M1Les | 创建于：2026-12-06
- **摘要：** 自 1.5.0 自动更新至 1.6.1/1.6.2（CLI 1.0.115-7 → 1.0.119-3）后，约 50% 的新会话出现沙箱配置超时错误。
- **影响：** 影响 Windows 桌面用户的重大回归问题；重试通常成功，但表明存在竞态条件或超时配置错误。
- **链接：** [github/copilot-cli#5686](https://github.com/github/copilot-cli/issues/5686)

### 🟡 性能 / 用户体验

**#5685** — `copilot --version` 在解析 CLI 参数前解压 328 MB 到缓存 *(OPEN)*
- **作者：** blueberrycongee | 创建于：2026-12-05
- **摘要：** 在 HOME 为空的状态下运行 `--version` 会从 213 MB 的二进制文件中解压 328 MB（246 个文件），耗时约 0.98 秒，且发生在参数解析之前。
- **影响：** 冷启动性能低下；简单版本查询产生不必要的磁盘 I/O。
- **链接：** [github/copilot-cli#5685](https://github.com/github/copilot-cli/issues/5685)

**#5533** — 输出到达时已滚动的timeline会跳到前方 *(CLOSED)*
- **作者：** MattPD | 更新于：2026-12-06
- **摘要：** 当阅读较早的消息或推理过程（Ctrl+T）时，新的代理输出会导致视图自动滚动，打断阅读位置。
- **影响：** 长推理链场景下用户体验差；强制用户反复定位阅读位置。
- **链接：** [github/copilot-cli#5533](https://github.com/github/copilot-cli/issues/5533)

**#2103** — PTY 读取边界处 ANSI 转义序列剥离导致输出乱码 *(CLOSED)*
- **作者：** lambdageek | 更新于：2026-12-06
- **摘要：** Bash 工具的 ANSI 剥离逻辑在转义序列跨越 PTY 缓冲区边界时会产生损坏的输出；与 OSC 8 超链接混用时行为不确定。
- **影响：** 捕获命令时终端输出损坏，尤其是生成格式化/样式化文本的场景。
- **链接：** [github/copilot-cli#2103](https://github.com/github/copilot-cli/issues/2103)

### 🔵 平台 / 集成

**#5689** — `task` 工具启动后台代理时使用 Schema 中不存在的模型 *(OPEN)*
- **作者：** nima-ap | 创建于：2026-12-06
- **摘要：** `task` 工具接受不在自身 Schema 中定义的模型值，启动代理后约 50ms 以 "Model not found" 错误告终。
- **影响：** 用户体验困惑；表明工具配置中存在 Schema/验证缺口。
- **链接：** [github/copilot-cli#5689](https://github.com/github/copilot-cli/issues/5689)

**#3643** — `/skills reload` 并非总能列出新创建的 Skill *(CLOSED)*
- **作者：** greengooru | 更新于：2026-12-06
- **摘要：** 通过代理创建 Skill 后运行 `/skills reload`，报告的 Skill 数量 +1，但 `/skills list` 并不显示该 Skill。
- **影响：** Skill 子系统状态不一致；用户无法可靠地使用新创建的 Skill。
- **链接：** [github/copilot-cli#3643](https://github.com/github/copilot-cli/issues/3643)

### 🟢 功能请求 / 待分类

**#5688** — 页脚显示 Copilot Fusion (Auto) 当前使用的模型 *(OPEN)*
- **作者：** Danathar | 创建于：2026-12-06
- **摘要：** 请求在使用 Fusion Auto 模式时提供当前路由模型的可见指示器。
- **影响：** 提升多模型路由的透明度；帮助用户调试/理解 AI 行为。
- **链接：** [github/copilot-cli#5688](https://github.com/github/copilot-cli/issues/5688)

**#5690** — Gemini 4 Neon：`additionalProperties` 中数组内的对象传入为 null/false/数字 *(OPEN)*
- **作者：** torerik81 | 创建于：2026-12-06
- **摘要：** 包含 `additionalProperties` 的工具参数中，如果包含对象数组，会收到格式错误的数据（null、false、数字）而非正确的对象。
- **影响：** 使用 Gemini 4 Neon 模型时 `ask_user` 标记的选项功能失效。
- **链接：** [github/copilot-cli#5690](https://github.com/github/copilot-cli/issues/5690)

**#5687** — ACP 模式和非 ACP 模式的会话标题不一致 *(OPEN)*
- **作者：** julyware | 创建于：2026-12-06
- **摘要：** ACP 模式（`copilot --acp`）使用用户第一条提示词作为会话标题；非 ACP 模式（`--headless --stdio`）使用不同规则。
- **影响：** 不同调用模式间会话命名不统一，增加会话管理复杂度。
- **链接：** [github/copilot-cli#5687](https://github.com/github/copilot-cli/issues/5687)

---

## 4. 重要 PR 进展

**过去 24 小时内无 Pull Request 更新。**

---

## 5. 热门讨论

*本期无讨论数据。*

---

## 6. 功能请求趋势

分析开放 Issue 可见三大主导方向：

| 趋势 | 频率 | 典型案例 |
|-------|-----------|----------|
| **多模型透明度** | 高 | #5688（Fusion 模型可见性）、#5689（task 工具模型验证） |
| **平台稳定性** | 高 | #2165（Linux 密钥链）、#5686（沙箱超时） |
| **性能优化** | 中 | #5685（冷启动解压）、#2103（ANSI 剥离） |
| **Skill/会话管理** | 中 | #3643（Skill 重载）、#5488（Skill 截断警告）、#5687（会话标题） |
| **终端用户体验** | 中 | #5533（滚动行为）、#2145（聊天历史导航） |

**新兴主题：** 社区对 **Fusion/多模型工作流** 的关注度持续上升，社区成员期待更好地了解当前活跃的模型，并改善模型特定边缘场景的处理（如 Gemini 4 Neon 的 Schema 不匹配问题）。

---

## 7. 开发者痛点

本期暴露的以下反复出现的痛点值得关注：

1. **Linux 认证缺口** — Ubuntu 密钥链故障完全阻断该流行发行版上 CLI 的使用。

2. **桌面应用回归** — 1.6.x 版本的沙箱超时导致约 50% 的会话启动失败，可靠性严重下滑。

3. **冷启动臃肿** — 即使是 `--version` 这类简单命令也触发完整的二进制解压（约 1 秒，328 MB），表明参数解析顺序存在架构级低效。

4. **Skill 子系统不一致** — Skill 创建、重载与列表操作之间存在竞态条件，阻碍 Skill 的可靠使用。

5. **终端滚动用户体验** — 代理输出时的自动滚动打断阅读流程，长推理追踪场景下尤为严重。

6. **模型路由不透明** — Fusion/Auto 模式未提供视觉反馈当前由哪个底层模型处理请求，增加调试难度和信任成本。

---

**简报结束**

*生成日期：2026-12-07 | 数据窗口：24 小时 | 数据来源：github.com/github/copilot-cli*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate this English technical report about OpenCode into Simplified Chinese. I need to:

1. Translate all the text content while keeping all the technical elements (URLs, issue numbers, code references, etc.) intact
2. Preserve all markdown structure exactly
3. Use natural technical Chinese - not literal word-for-word translation
4. Output ONLY the translation, no preamble or explanation

Let me carefully translate this while maintaining the professional Chinese technical newsletter register.

Let me go through section by section:

**Section 1: Today's Highlights**
- Translate the narrative content
- Keep issue numbers, URLs as-is

**Section 2: Releases**
- Translate straightforwardly

**Section 3: Hot Issues**
- Translate descriptions and comments
- Keep issue numbers and URLs
- Translate labels like "Critical / High Priority", "Notable"

**Section 4: Key PR Progress**
- Keep the table structure
- Translate descriptions and status
- Keep PR numbers and URLs

**Section 5: Feature Request Trends**
- Translate section headers
- Keep issue numbers and URLs

**Section 6: Developer Pain Points**
- Translate section headers
- Keep issue numbers and URLs

Key translations to consider:
- "Hot Issues" → 热门议题
- "Key PR Progress" → 重要 PR 进展
- "Feature Request Trends" → 功能需求趋势
- "Developer Pain Points" → 开发者痛点
- "Merged" → 已合并
- "Open" → 进行中
- "Critical / High Priority" → 严重 / 高优先级
- "Notable" → 值得关注

Let me produce the full translation now.
</think>


# OpenCode 社区日报 — 2026-12-07

---

## 1. 今日要闻

OpenCode 社区今日迎来了 **10 个 pull request 合并**，其中包括子 agent 会话压缩和 TUI 回归问题的重要修复。一个关于 `cross-spawn` 依赖项存在已知漏洞版本的高危安全公告浮出水面。Windows 平台问题依然突出，终端窗口闪烁和原生应用连接问题引发了大量讨论。

---

## 2. 版本发布

**过去 24 小时内无新版本发布。** 最新稳定版仍为 v2.4.5。等待 v2.4.6 的社区成员请关注 [版本发布页面](https://github.com/anomalyco/opencode/releases)。

---

## 3. 热门议题

### 🔴 严重 / 高优先级

**#59387** — *免费版问题汇总：先阅读此帖，再在此反馈* (443 条评论)  
[Issue #59387](https://github.com/anomalyco/opencode/issues/59387)  
用户持续遇到「免费额度已用尽」错误提示，且重置功能无效。这个 443 条评论的帖子已成为免费版问题排查的核心枢纽。**建议：** 遇到免费版问题时，先查阅此帖再提交新报告。

**#52266** — *Windows：每次启动控制台进程都会闪烁黑色窗口* (23 条评论)  
[Issue #52266](https://github.com/anomalyco/opencode/issues/52266)  
Git 操作会触发可见的终端窗口（约每秒 1 次），原因是缺少 `CREATE_NO_WINDOW` 标志。这严重影响 Windows 用户的使用体验。社区正在讨论临时解决方案。

**#68216** — *TUI 的撤销和 staged undo 可能不可逆地提交回退（v2.4.4）* (6 条评论)  
[Issue #68216](https://github.com/anomalyco/opencode/issues/68216)  
当思考状态且编辑器为空时，连续按两次 Esc 键会永久删除会话消息且无法恢复。这个数据丢失漏洞影响正在进行的会话。

**#68782** — *子 agent 在第一步执行前就触发自动压缩，导致提示词丢失* (4 条评论)  
[Issue #68782](https://github.com/anomalyco/opencode/issues/68782)  
子 agent 在启动后 38 毫秒即触发压缩——远早于任何模型响应——导致任务上下文丢失。agent 看似正常运作，但返回的结果不相关。**修复方案已在 PR #68805 中处理。**

**#68513** — *@opencode-ai/sdk 将 cross-spawn 锁定在 7.0.6（涉及三个安全公告）* (3 条评论)  
[Issue #68513](https://github.com/anomalyco/opencode/issues/68513)  
SDK 将依赖项精确锁定在存在三个已发布安全公告的版本上。需要升级至 7.1.1。安全意识较强的用户应密切关注此议题。

### 🟡 值得关注

**#68725** — *Mac 原生应用无法添加 2.4+ 版本服务器* (4 条评论)  
[Issue #68725](https://github.com/anomalyco/opencode/issues/68725)  
回归问题导致 Mac 桌面用户无法连接运行 2.4.x 版本的服务器。连接失败并返回认证错误。

**#68745** — *问题提示工具激活时无法打开命令面板（回归问题）* (4 条评论)  
[Issue #68745](https://github.com/anomalyco/opencode/issues/68745)  
回归问题导致在问题工具显示时，`Ctrl+Space` 无法调出命令面板，同时还屏蔽了其他全局快捷键。

**#57441** — *桌面端代码审查 diff 区域对已修改文件显示空白* (2 条评论)  
[Issue #57441](https://github.com/anomalyco/opencode/issues/57441)  
已跟踪文件的 diff 显示为空白区域；未跟踪/新增文件则正常渲染。API 返回了有效的补丁数据，表明是渲染层问题。

**#64914** — *桌面端主进程在 KDE 上泄漏 inotify 实例* (2 条评论)  
[Issue #64914](https://github.com/anomalyco/opencode/issues/64914)  
Electron 进程在 KDE Plasma 上持续累积 inotify 监视器，直至耗尽用户级限制，导致代理错误。影响 Linux 桌面用户的资源泄漏问题。

**#68730** — *问题工具提示打开时，会话内搜索功能不可用* (3 条评论)  
[Issue #68730](https://github.com/anomalyco/opencode/issues/68730)  
会话搜索栏在问题工具提示激活时渲染在隐藏槽位中。**已在 PR #68815 中修复。**

---

## 4. 重要 PR 进展

| PR | 描述 | 状态 |
|----|------|------|
| [#68805](https://github.com/anomalyco/opencode/pull/68805) | **修复子 agent 在首次响应前触发自动压缩** — 防止会话压缩在初始化请求时错误统计工具定义 | ✅ 已合并 |
| [#68815](https://github.com/anomalyco/opencode/pull/68815) | **允许在问题表单打开时进行会话搜索** — 将 FindBar 与 Prompt 分支解耦，解决用户体验回归问题 | ✅ 已合并 |
| [#67302](https://github.com/anomalyco/opencode/pull/67302) | **将会话中断级联传播至子 agent 树** — 新增 `interrupt_cascade` 标志，确保中断父会话时停止所有子 agent | 🔄 进行中 |
| [#68804](https://github.com/anomalyco/opencode/pull/68804) | **支持 psychoscript 0.14.3 的并发 REPL 单元格** — 升级依赖以在 CodeMode REPL 中放宽 `hostsId` 限制 | 🔄 进行中 |
| [#68816](https://github.com/anomalyco/opencode/pull/68816) | **支持模型传输层覆盖** — 允许通过 `Model.Settings.transport` 为每个模型选择 `http` 或 `websocket` 传输方式 | 🔄 进行中 |
| [#68061](https://github.com/anomalyco/opencode/pull/68061) | **在权限提示中启用命令语法高亮** — 权限对话框的视觉改进（解决 #54700、#55486、#38526） | 🔄 进行中 |
| [#68632](https://github.com/anomalyco/opencode/pull/68632) | **加速会话搜索规范化** — ASCII 快速路径与批量行解码优化 | ✅ 已合并 |
| [#68803](https://github.com/anomalyco/opencode/pull/68803) | **为新会话解析链接位置** — 修复 `/cd` 目录解析与 CLI 启动时的不一致行为 | 🔄 进行中 |
| [#68433](https://github.com/anomalyco/opencode/pull/68433) | **在各路由上流式推送 reasoning_text 增量** — 此前仅由官方 OpenAI 路由处理 | 🔄 进行中 |
| [#67562](https://github.com/anomalyco/opencode/pull/67562) | **在边界消息处截断已提交的回退，而非 ID 顺序** — 修复 redo 支持的事务截断逻辑 | 🔄 进行中 |

---

## 5. 功能需求趋势

通过对开放议题和 PR 的分析，揭示了以下反复出现的产品方向：

### 模型与供应商配置
- **显式模型白名单** — 当前仅通过目录减法方式排除模型不够灵活（[#64560](https://github.com/anomalyco/opencode/issues/64560)）
- **桌面端模型选择器中的供应商分组折叠** — 社区呼吁更清晰的模型选择界面（[#68724](https://github.com/anomalyco/opencode/issues/68724)）
- **每个模型独立选择传输层** — HTTP 与 WebSocket 按模型配置（[#68816](https://github.com/anomalyco/opencode/pull/68816)）

### 子 Agent 与多 Agent 工作流
- **中断级联至子 agent** — 父会话中断时应停止所有子会话（[#67302](https://github.com/anomalyco/opencode/pull/67302)）
- **子 agent 完成竞态条件修复** — 父会话报告完成时子 agent 仍在运行（[#65316](https://github.com/anomalyco/opencode/issues/65316)）
- **工作区沙箱的会话机所有权** — 嵌入方可控制执行机（[#67367](https://github.com/anomalyco/opencode/issues/67367)）

### 平台与桌面端
- **Shell 命令的 MXC 沙箱** — 可选的执行沙箱化功能（[#68165](https://github.com/anomalyco/opencode/issues/68165)）
- **CLI 会话/模型列表错误处理** — 服务器工作目录不存在时的优雅错误提示（[#62682](https://github.com/anomalyco/opencode/issues/62682)）
- **每个会话的 worktree HEAD 控制** — 可选禁用 detached-HEAD worktree 行为（[#65784](https://github.com/anomalyco/opencode/issues/65784)）

### API 与 SDK
- **无状态生成端点增强** — 接受 `system`、`messages`、`generation` 参数（[#49549](https://github.com/anomalyco/opencode/issues/49549)）
- **视觉/图片输入支持** — 已关闭但表明存在需求（[#22469](https://github.com/anomalyco/opencode/issues/22469)）

---

## 6. 开发者痛点

### 🪟 Windows 平台问题
Windows 平台体验仍有差距：
- Git 操作时终端窗口闪烁（[#52266](https://github.com/anomalyco/opencode/issues/52266)）
- Mac 应用与 2.4+ 版本服务器连接中断（[#68725](https://github.com/anomalyco/opencode/issues/68725)）
- 自动发现的本地供应商（Ollama）无法断开（[#68731](https://github.com/anomalyco/opencode/issues/68731)）

### 📦 依赖项安全
- SDK 中的 `cross-spawn` 锁定在存在漏洞的 7.0.6 版本（[#68513](https://github.com/anomalyco/opencode/issues/68513)）
- 锁定版本涉及三个已发布的 CVE

### 🔄 会话与上下文管理
- **上下文压缩时机** — 子 agent 在首次响应前压缩，导致任务上下文丢失（[#68782](https://github.com/anomalyco/opencode/issues/68782)）
- **空 assistant 消息** — 发送无效的 `content: []` 给严格模式供应商（Bedrock、DeepSeek）（[#64771](https://github.com/anomalyco/opencode/issues/64771)）
- **配置目录解析** — `OPENCODE_CONFIG_DIR` 在 v1 和 v2 加载器中的处理不一致（[#32825](https://github.com/anomalyco/opencode/issues/32825)）

### 🖥️ 桌面端用户体验
- 已跟踪修改文件的 diff 区域显示空白（[#57441](https://github.com/anomalyco/opencode/issues/57441)）
- KDE 上的 inotify 实例泄漏耗尽系统限制（[#64914](https://github.com/anomalyco/opencode/issues/64914)）
- 主题透明度被钳制，破坏终端透明效果（[#61860](https://github.com/anomalyco/opencode/pull/61860)）

### ⌨️ TUI 快捷键冲突
- 问题工具提示屏蔽命令面板和其他全局快捷键（[#68745](https://github.com/anomalyco/opencode/issues/68745)、[#68730](https://github.com/anomalyco/opencode/issues/68730)）

---

*日报数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode) 的 GitHub 数据。如有问题或反馈，请在社区发起讨论。*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully, maintaining the structure and using natural Chinese technical register.
</think>


# Pi 社区日报 — 2026-12-07

## 今日要点

过去 24 小时，Pi 社区在 bug 修复、功能开发和基础设施层面均有显著进展。值得特别关注的是，**两个关键性能回退问题**得到了解决——一是大型 `models.json` 文件导致的二次方级启动时间（issue #12867），二是 SSE 流在 Pi 1.8.0 中精确在 900 秒处超时断开的问题（issue #12865）。与此同时，开放 issues 队列持续反映出社区对**多模态内容处理**和**扩展 provider 可靠性**的高度关注，其中两个长期存在的议题（#3200、#8810）积累了大量的社区反馈。本期未发布新版本，但有两个 PR 已合并修复，预计将在下次补丁中随版本发布。

---

## 版本发布

**过去 24 小时内无新版本发布。** 当前稳定版仍为 **Pi 1.8.0**。

---

## 热门 Issues

### 1. [prompt 命令中支持视频/音频内容](https://github.com/earendil-works/pi/issues/3200)
**优先级：高** | 8 👍 | 16 条评论

将 `prompt` RPC 命令扩展为支持视频和音频转发，在现有 `images` 基础上增加 `video`/`audio` 字段。由此解锁 Gemma 4、GPT-4o 及类似多模态模型在 Pi 管道中的使用。提案沿用现有 `{ type: "image", mimeType, data }` 模式处理 `video`/`audio` 条目。

### 2. [扩展注册的 providers：新会话间歇性忽略 defaultProvider](https://github.com/earendil-works/pi/issues/8810)
**优先级：Critical** | 9 👍 | 13 条评论

通过 `pi.registerProvider()` 注册的 providers，其启动的会话会静默回退到其他 provider 的默认值，而非遵循 `settings.json` 配置。这是个间歇性问题，难以复现，严重影响了扩展生态中行为的确定性。

### 3. [tui：相对路径 Markdown 文件链接发出相对路径的 OSC 8 目标](https://github.com/earendil-works/pi/issues/10993)
**状态：已关闭** | 6 条评论

Cmd 点击相对路径 Markdown 链接在 macOS 上报错 `The application can't be opened. -50`。修复方案确保生成绝对路径 `file:///...` URL。这是一个典型的跨平台 TUI 路径解析边界情况。

### 4. [llama.cpp provider 缺失 graded reasoning_effort 支持，且卸载时丢弃 thinking](https://github.com/earendil-works/pi/issues/10702)
**优先级：中** | 5 条评论

llama.cpp thinking 级别支持仍有两大缺口：`toPiModel()` 忽略了 graded effort 设置；`enable_thinking` 模板标志在模型卸载时导致 reasoning 丢失。这阻碍了本地模型用户与其他 providers 的功能对齐。

### 5. [pi-durable：允许 beforeRequest 拒绝请求](https://github.com/earendil-works/pi/issues/11055)
**优先级：中** | 3 条评论

`GenerationHooks.beforeRequest` 目前可以重写请求，但无法中止——抛出路由到 `onReport` 后请求仍会继续执行。若允许返回拒绝状态，将可实现请求门控、验证管道和具有真正控制流的审核 hooks。

### 6. [为 prompt 编辑器添加可配置的 redo 操作](https://github.com/earendil-works/pi/issues/12876)
**状态：已关闭** | 2 条评论

请求为 prompt 主编辑器增加 `Ctrl+Shift+Z` redo 绑定，同时保持默认快捷键不变，用户可通过重新绑定 `app.suspend` 自行选择是否启用。这是一个简单的体验改进。

### 7. [允许扩展选择器退出上报 OSC 7501 "blocked" 状态](https://github.com/earendil-works/pi/issues/12292)
**优先级：低** | 2 条评论

`select()` 始终通过 OSC 7501 上报会话为 blocked 状态，即使对于非决策类对话框也是如此。在 `ExtensionUIDialogOptions` 中增加 `blocked?: BlockedStatus | false` 字段，可让扩展自行管理 blocked 语义。

### 8. [启动时间随 models.json 规模呈二次方增长](https://github.com/earendil-works/pi/issues/12867)
**状态：已关闭** | 2 条评论

大型 `models.json` 文件（6,000+ 模型）在 Raspberry Pi 4 上导致启动耗时超过 3 分钟。CPU 性能分析追踪到瓶颈在 `applyModelsJson` → `findModelDefaults`，非 I/O 问题。很可能是某个算法回退，需要优化。

### 9. [Pi 1.8.0 中 openai-codex 直连 SSE 在约 900 秒处断开](https://github.com/earendil-works/pi/issues/12865)
**状态：已关闭** | 2 条评论

从 Pi 1.7.0 到 1.8.0 的回退：到 ChatGPT 订阅的 SSE 流在约 899 秒处关闭，无论内容如何。socket 以 `UND_ERR_SOCKET` 关闭——这是 1.8.x 系列引入的传输层超时或 keepalive 问题。

### 10. [输出长度达到上限时保留仅包含 reasoning 的 assistant 消息](https://github.com/earendil-works/pi/issues/12880)
**状态：已关闭** | 1 条评论

`openai-completions` 适配器在 `stopReason === "length"` 但无文本/工具调用时，会丢弃包含 `reasoning_content` 的 assistant 消息。这损失了宝贵的 reasoning 上下文，对后续轮次不利——尤其对于 reasoning 独立限流的 providers 影响更大。

---

## 重要 PR 进展

| # | PR | 状态 | 概要 |
|---|-----|--------|---------|
| #12877 | [fix(ai): 为 OpenAI Responses API 规范化工具结果输出](https://github.com/earendil-works/pi/pull/12877) | 已关闭 | 处理非数组或格式异常的 tool results，防止上游验证错误（`input/*/output` 必须为字符串或数组）。 |
| #12859 | [fix(subagent): 仅在子进程可解析的 providers 上启用 --model 转发](https://github.com/earendil-works/pi/pull/12859) | 已关闭 | 修复 subagent 示例无条件转发 `--model` 的问题；子进程以 `--no-extensions` 运行，扩展注册的 providers 不可解析，导致静默回退。 |
| #12825 | [feat(p4): 通过 onboarding 流程从备份恢复新的 Pi](https://github.com/earendil-works/pi/pull/12825) | 进行中 | 实现 Pi onboarding 过程中的确定性备份恢复（ERNDL-1160）。关联已批准设计方案；增加 backup-aware 会话重建的"things layer"。 |
| #12614 | [Google AI Ultra 方案](https://github.com/earendil-works/pi/pull/12614) | 进行中 | Google AI Ultra 套餐的 provider 配置 PR。未提供摘要；可能是为 Google AI provider 添加 Ultra 档位。 |
| — | [过去 24 小时已关闭 PR] | 16 项 | 包含依赖安全更新（#12870）、MCP OAuth 修复（#12873）、ANSI 序列解析（#12872）以及大量未分类修复。 |

---

## 热门讨论

### Ideas

| # | 主题 | 热度 |
|---|-------|------------|
| #4444 | [支持 Agent Client Protocol (ACP)](https://github.com/earendil-works/pi/discussions/4444) | 56 👍 · 5 条评论 |

**ACP 支持**是热度最高的讨论主题。Pi 现有的 headless RPC 模式可用，但是 pi 专属的——每个编辑器集成都需要一个定制客户端。[Agent Client Protocol (ACP)](https://agentclientprotocol.com/) 是 agent 到编辑器的厂商中立标准协议。采纳该协议将使 Pi 能以零定制代码的方式接入任何 ACP 兼容工具。

---

## 功能需求趋势

综合所有 issues 和讨论，社区愿望清单中以下主题最为突出：

| 主题 | 佐证 | 优先级 |
|-------|----------|----------|
| **多模态内容管道** | #3200（prompt 中视频/音频）、更广泛的流式 UI（#12871） | 高 |
| **扩展 API 成熟度** | #8810、#12292、#11055、#12861 | 高 |
| **Durable/hook 请求控制** | #11055（reject）、#12861（blocked 调用详情） | 高 |
| **本地模型功能对齐** | #10702（llama.cpp reasoning） | 中 |
| **备份/交接体验** | #12825（恢复）、#12866（无损归档交接） | 中 |
| **编辑器 UX 打磨** | #12876（redo）、#12862（回滚缓冲） | 低–中 |

---

## 开发者痛点

1. **扩展 provider 初始化竞态** — #8810 揭示了扩展注册的 providers 与会话启动默认值之间的不可预期交互，导致静默回退。构建 provider 扩展的开发者需要更强的保障机制。

2. **大型配置下的性能回退** — #12867（二次方启动时间）和 #12865（SSE 超时回退）均在 1.8.x 中引入，发布前未被发现。社区需要更好的规模场景压力测试覆盖（大型 `models.json`、长会话、高频工具调用）。

3. **MCP OAuth Token 处理** — #12873 暴露了一个 bug：授权码交换失败时会擦除有效的 token 并在未检查授权状态的情况下重试，从而掩盖了 `invalid_client` 错误。这是一个安全敏感领域，需要防御性编码。

4. **TypeScript 生态漂移** — #12875 由于 `@types/node` 移除了 `path.PlatformPath` 而导致 Node 25/26 用户编译失败。Pi 发布的 `.d.ts` 文件需要更宽泛的版本兼容性矩阵。

5. **Agent 循环稳定性** — #12879 记录了一个 390 次 grep 调用的循环，模型以不同表面形式重复相同搜索 390 次，连续相同判断保护仅触发一次。开发者需要更好的循环终止和去重机制。

---

*日报数据来源：[earendil-works/pi](https://github.com/earendil-works/pi) · 数据截至 2026-12-07*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. Let me analyze the content:

1. It's a community digest for Qwen Code (a GitHub repository)
2. Contains releases, issues, PRs, feature trends, and developer pain points
3. Uses Markdown with tables, headings, lists, etc.
4. Contains technical terms, version numbers, issue numbers, URLs

I need to:
- Translate everything to Simplified Chinese
- Keep URLs, version numbers, issue numbers, repository names as-is
- Use natural technical Chinese
- Preserve the exact Markdown structure
- No preamble or explanation, just the translation

Let me translate section by section:

**Title and date:**
"Qwen Code 社区速报" for "Qwen Code Community Digest"
Keep the date and repository URL

**Section 1 - Today's Highlights:**
- "Session-scoped QuickJS Runtime" → "会话级 QuickJS 运行时"
- "JavaScript REPL Tool Mode" → "JavaScript REPL 工具模式"
- "Hosted Agent Sessions" → "Hosted Agent 会话"
- "Managed Agent" → "托管 Agent"
- "CLI" - keep as CLI (common in Chinese)
- "barrel" in context of imports - use "barrel 导入" or "统一导出入口"
- "bundling overhead" → "打包体积开销"

**Section 2 - Releases:**
- Keep version numbers
- "Nightly" → "每日构建版" or keep "nightly"
- "bundles CLI v0.29.5" → "内置 CLI v0.29.5"
- "proxy routing fix" → "代理路由修复"
- "legacy transcript renderer fetches" → "旧版对话渲染器请求"


- "Session-scoped QuickJS Runtime" → "会话级 QuickJS 运行时"
- "CLI Barrel Migration" → "CLI barrel 迁移"
- "Rust Usage Replay + Token Ledger" → "Rust 用量回放 + Token 账本"
- "Hosted Request Deadline Fix" → "Hosted 请求截止时间修复"
- "VS Code Conversation Search" → "VS Code 对话搜索"
- "Mods Session Access" → "Mods 会话访问"
- "Multi-Version Workspace Extensions" → "多版本工作区扩展"
- "Remote SSH Docker Control" → "远程 SSH Docker 控制"
- "CVE Audit Fix" → "CVE 审计修复"
- "Managed Agent Turn Read Optimization" → "托管 Agent Turn 读取优化"
- "Artifact Library Rust Scanner" → "制品库 Rust 扫描器"

**Section 3 - Hot Issues:**
For the table, I need to translate issue titles while maintaining technical accuracy. Issue #1 about CI failure in the Managed Agent gate requires careful handling of technical context. Issue #2 references the 1.0 preview loop kernel landing.

For the remaining issues, I'll apply consistent translation patterns: "Hosted Turns 调度积压" for issue #3, "Windows ConPTY 进程泄漏" for issue #4, "Daemon 堆内存 OOM" for issue #5, "会话恢复时索引重建" for issue #6, "沙箱失败但退出码为 0" for issue #7, and "qwen mcp add 静默空命令" for issue #8.

For issue #9, the translation is "run_shell_command 空输出缺陷", and for issue #10, it's "GlobalState 增长至 75MB". In the Community Pulse section, I need to translate the CI reliability context, platform-specific issues, and production impact accordingly.

The Feature Request Trends section covers session management as a high-frequency use case, performance and latency considerations, Windows and platform reliability as medium-high priority, CLI usability, the extension ecosystem, and the 1.0 architecture roadmap. For the Developer Pain Points section, I'm translating the CI reliability crisis, memory management failures, shell command edge cases, and continuing with the remaining pain points.
</think>


# Qwen Code 社区速报

**日期：** 2026 年 12 月 7 日  
**仓库：** [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 一、本日要闻

Qwen Code 团队发布了 **v0.29.5**，带来了显著的运行时改进：JavaScript REPL 工具模式在 live session 中现在共享同一个 QuickJS 运行时，降低了初始化开销；Hosted Agent 会话新增可选的受限 Shell 配置档，实现命令执行隔离。在基础设施层面，托管 Agent 子系统修复了针对 Hosted Turn 调度积压的延迟问题，而 CLI 侧进行了大规模清理，将 157 个文件从 core 根级 barrel 中迁移出去，减少了打包体积。

---

## 二、版本发布

### v0.29.5（稳定版）
- **会话级 QuickJS 运行时：** JavaScript REPL 工具模式在同一 live session 的多次调用间共享一个 QuickJS 运行时，减少初始化开销（[#18997](https://github.com/QwenLM/qwen-code/pull/18997)）
- **受限 Shell 配置档：** 为 Hosted Agent 会话提供可选隔离，限制命令执行范围
- **托管 Agent 改进：** 为扩展子 agent 强制执行 `maxTurns`

### v0.29.5-nightly.20261206.ca374af9
- 集成最新 main 分支的每日构建版本

### SDK 和桌面端
- **sdk-typescript-v0.1.46** 内置 CLI v0.29.5
- **desktop-v0.29.5** 修复了旧版对话渲染器请求的代理路由问题

---

## 三、热点 Issue

| # | Issue | 优先级 | 影响范围 | 链接 |
|---|-------|----------|--------|------|
| 1 | **Main CI 失败：托管 Agent 门禁** | P1 | 193 条评论 — HostedMonitorRunFaultGatesIT 测试在 MySQL/Java 配置组合下持续不稳定 | [#18258](https://github.com/QwenLM/qwen-code/issues/18258) |
| 2 | **1.0 Preview 循环内核落地** | P1 | 24 条评论 — 按切片追踪事件驱动内核迁移至 main；核心架构转型 | [#17045](https://github.com/QwenLM/qwen-code/issues/17045) |
| 3 | **Hosted Turns 调度积压** | P2 | 21 条评论 — 请求已在 Harness journal 中 settle，但 Java 侧仍为 ACCEPTED；P95 延迟 130s vs 确认延迟 1.12s | [#19232](https://github.com/QwenLM/qwen-code/issues/19232) |
| 4 | **Windows ConPTY 进程泄漏** | P1 | 16 条评论 — conhost.exe 在 12 小时后累积 347 个进程 / 约 2.8 GB；影响 VS Code Companion | [#11303](https://github.com/QwenLM/qwen-code/issues/11303) |
| 5 | **Daemon 堆内存 OOM** | P1 | 6 条评论 — qwen serve daemon 堆内存无限增长；触发 VS Code 约 4GB 限制后崩溃 | [#15071](https://github.com/QwenLM/qwen-code/issues/15071) |
| 6 | **会话恢复索引重建** | P2 | 5 条评论 — 对话索引从零重建而非复用缓存；性能回退 | [#19309](https://github.com/QwenLM/qwen-code/issues/19309) |
| 7 | **沙箱失败但 Exit 0** | P2 | 5 条评论 — 无效沙箱配置输出错误但仍 exit 0；CI/脚本误报成功 | [#19272](https://github.com/QwenLM/qwen-code/issues/19272) |
| 8 | **qwen mcp add 静默空命令** | P2 | 4 条评论 — 命令前未知 flag 产生空配置条目而非校验错误 | [#19273](https://github.com/QwenLM/qwen-code/issues/19273) |
| 9 | **run_shell_command 空输出** | P1 | 4 条评论 — 非 PTY 路径在多个工具调用同时结束时返回空输出但 exit 0 | [#17093](https://github.com/QwenLM/qwen-code/issues/17093) |
| 10 | **GlobalState 增长至 75MB** | P2 | 5 条评论 — VS Code companion 将完整对话历史存在单个 globalState key 中；触发 VS Code 警告 | [#14262](https://github.com/QwenLM/qwen-code/issues/14262) |

**社区舆情：** Issue #18258 的 193 条评论表明开发者对 CI 可靠性深感不满。Windows ConPTY 泄漏（#11303）和 daemon OOM（#15071）代表了长期困扰生产用户的平台特定痛点。

---

## 四、关键 PR 进展

| # | PR | 类型 | 状态 | 摘要 | 链接 |
|---|-----|------|--------|---------|------|
| 1 | **CLI barrel 迁移** | perf | OPEN | 将 157 个 CLI 文件从 core 根级 barrel 导入迁移；ESLint allowlist 从 343 条减少至 186 条 | [#19353](https://github.com/QwenLM/qwen-code/pull/19353) |
| 2 | **Rust 用量回放 + Token 账本** | feat | OPEN | 用量仪表盘双轨快路径：Rust 加速对话回放和月度聚合 | [#19321](https://github.com/QwenLM/qwen-code/pull/19321) |
| 3 | **Hosted 请求截止时间修复** | fix | OPEN | Hosted 请求现等待存储的截止时间而非送达后再等完整超时 | [#19355](https://github.com/QwenLM/qwen-code/pull/19355) |
| 4 | **VS Code 对话搜索** | feat | OPEN | 会话历史下拉菜单通过工作区对话搜索 API 搜索持久化的消息内容 | [#19360](https://github.com/QwenLM/qwen-code/pull/19360) |
| 5 | **Mods 会话访问** | feat | OPEN | Mods 现可在所有 host 上调用 `$.session.messages()` 和 `$.session.identity()` | [#18973](https://github.com/QwenLM/qwen-code/pull/18973) |
| 6 | **多版本工作区扩展** | feat | OPEN | 不同工作区可安装/运行不同版本的同一扩展；全局安装不受影响 | [#18526](https://github.com/QwenLM/qwen-code/pull/18526) |
| 7 | **远程 SSH Docker 控制** | feat | OPEN | 临时运行器管理器通过 SSH 操作远程 Docker daemon；支持 macOS 主机 | [#19356](https://github.com/QwenLM/qwen-code/pull/19356) |
| 8 | **CVE 审计修复** | fix | CLOSED | 升级 tar 至 v8 并修复其他有漏洞依赖；清除高危/严重 CVE 漏洞 | [#19298](https://github.com/QwenLM/qwen-code/pull/19298) |
| 9 | **托管 Agent Turn 读取优化** | perf | CLOSED | Hosted Harness 事件摄入每次 push 只读取一次 Turn 而非三次 | [#19328](https://github.com/QwenLM/qwen-code/pull/19328) |
| 10 | **制品库 Rust 扫描器** | feat | OPEN | 零依赖的原生辅助工具加速冷会话制品库扫描；集成为双轨快路径 | [#19318](https://github.com/QwenLM/qwen-code/pull/19318) |

---

## 五、功能需求趋势

分析 open issue 和 PR，揭示以下高需求功能方向：

| 趋势 | 频次 | 示例 |
|-------|-----------|----------|
| **会话管理** | 高 | 自定义会话 ID（#2603）、关键词搜索（#6824）、链接 daemon 上的子会话（#19361） |
| **性能与延迟** | 高 | CI 管道优化（#18998）、会话索引缓存（#19309）、daemon 内存上限（#15071） |
| **Windows/平台可靠性** | 中高 | ConPTY 泄漏（#11303）、TLS 栈兼容性（#13234）、shell 命令边界情况（#17093） |
| **CLI 易用性** | 中 | 每周用量展示（#19337）、MCP 命令校验（#19273）、沙箱错误处理（#19272） |
| **扩展生态** | 中 | 多版本工作区（#18526）、Wally provider 预设（#16506）、Mods 能力（#18973） |
| **1.0 架构** | 战略性 | 事件驱动内核落地（#17045）、审批策略持久化（#11019） |

---

## 六、开发者痛点

1. **CI 可靠性危机：** Issue #18258 的 193 条评论揭示了托管 Agent 门禁测试的系统性不稳定，影响 PR 验证的开发者效率和信心。

2. **内存管理失效：** VS Code daemon（#15071）和 Windows ConPTY 子系统（#11303）均存在堆内存无限增长问题，长期运行后导致生产环境故障。

3. **Shell 命令边界情况：** `run_shell_command` 非 PTY 路径（#17093）静默返回空输出，沙箱启动失败（#19272）以 exit code 0 掩盖错误——这些隐性 bug 侵蚀了自动化脚本的可信度。

4. **会话索引性能：** 会话恢复时从零重建对话索引（#19309），尽管缓存基础设施已存在，说明缓存逻辑实现不完整。

5. **CLI 校验缺口：** `qwen mcp add` 等命令（#19273）静默接受格式错误的输入而非暴露校验错误，导致配置错误难以发现。

6. **GlobalState 膨胀：** VS Code companion 的单 key 存储方式（#14262）违反平台规范，且随对话增长严重劣化扩展性能。

---

*数据来源 GitHub • [Open Issues](https://github.com/QwenLM/qwen-code/issues?q=is%3Aissue+updated%3A%3E%3D2026-12-06) • [Open PRs](https://github.com/QwenLM/qwen-code/pulls?q=is%3Apr+updated%3A%3E%3D2026-12-06)*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*