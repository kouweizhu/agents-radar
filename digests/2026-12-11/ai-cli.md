# AI CLI 工具社区动态日报 2026-12-11

> 生成时间: 2026-12-11 11:44 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the entire report while preserving the structure, formatting, and technical terminology. I should use natural technical Chinese, keeping all technical terms, URLs, version numbers, and identifiers in their original form.

Let me translate section by section, maintaining the Markdown structure.
</think>


# AI CLI 工具生态 —— 跨工具对比报告

**日期：** 2026-12-11
**数据来源：** Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、OpenCode、Pi、Qwen Code

---

## 1. 生态概览

AI 命令行工具领域正快速走向成熟，七个活跃平台在智能体可靠性、会话管理和平台可扩展性方面采取了不同的策略。所有主流工具都在向多智能体编排（子智能体、团队成员、技能）方向收敛，但在安全边界上差异显著——有的强调沙箱隔离，有的则暴露操作系统原生工具。过去 24 小时内，各平台工程活动量均处于高位：Qwen Code 以 4 个同时发布版本和 9+ 个活跃 PR 领跑迭代速度，GitHub Copilot CLI 则在一天内连续发布补丁版本（v1.0.125-2 至 -5）。跨平台可靠性仍是普遍痛点，每款工具都存在平台相关的回归问题或功能缺口。

---

## 2. 活动量对比

| 工具 | 发布（24h） | 开放 Issues | PR 合并（24h） | Discussions 活跃 | 重要信号 |
|------|-------------|-------------|----------------|------------------|----------|
| **Claude Code** | 1 | 50（展示前 30） | 6 条展示 | 推断存在 | 功能势头强劲；workflow resume 已发布 |
| **OpenAI Codex** | 4 | 35（展示前 30） | 0 条展示 | ✅ 是（Ideas、Show & Tell、General） | 高频补丁节奏；无外部 PR |
| **Gemini CLI** | 1 个 nightly | 50（展示前 30） | 22 条展示 | 未确认 | 贡献者活跃度高；安全加固中 |
| **Copilot CLI** | 4（v1.0.125-2–5） | 35（展示前 30） | 0 条展示 | 推断存在 | 最快补丁速度；无外部 PR |
| **OpenCode** | 0（最新稳定版：v2.5.1） | 活跃 | 9 条合并 | ✅ 是（Feedback、Ideas） | ai-rs 功能大潮；稳定发布周期 |
| **Pi** | 1 | 活跃 | 11 条合并 | ✅ 是（Feedback） | v1.9.1 Radius 发布；社区变现讨论中 |
| **Qwen Code** | 4（CLI、Desktop、2× SDK） | 高量（>19k） | 9 条合并 | 推断存在 | 最高迭代速度；v1.0 内核迁移进行中 |

**观察：**

- **Qwen Code 和 Copilot CLI** 是按发布频率迭代最快的工具，Qwen Code 处理的问题量最大。
- **OpenCode 和 Gemini CLI** 展现出最强的外部贡献者参与度，大量 PR 来自非维护者。
- **所有工具** 都在解决跨平台可靠性问题，但具体关注的平台不同（Copilot/Claude 以 Windows 为主；Pi/OpenCode 以 macOS 为首；Linux 是基准线）。
- **Discussions** 仅在 OpenAI Codex、OpenCode 和 Pi 中明确确认为活跃状态，其他工具主要通过 Issues 进行社区反馈。

---

## 3. 共性功能方向

以下能力主题出现在多个工具社区中，代表了生态系统的普遍需求：

| 功能方向 | 涉及工具 | 具体需求 |
|----------|----------|----------|
| **多账户 / 多设备支持** | Claude Code、OpenAI Codex、GitHub Copilot CLI | 配置文件切换、每设备授权、共享会话可见性 |
| **用量透明与成本可见性** | Claude Code、OpenAI Codex、Pi | Token 消耗报告、配额仪表盘、缓存命中率 |
| **MCP（Model Context Protocol）可靠性** | OpenAI Codex、Copilot CLI、Gemini CLI、Qwen Code | OAuth Token 缓存、会话过期后恢复、工具目录可见性 |
| **跨平台一致性** | 所有工具 | Windows 路径处理、剪贴板/图片粘贴、Dots/MCP/守护进程稳定性 |
| **会话持久化与恢复** | Claude Code、OpenAI Codex、Gemini CLI、Copilot CLI、Qwen Code | 重连后上下文存活、审批模式持久化、对话状态 |
| **子智能体 / 多智能体编排** | Claude Code（workflow resume）、Gemini CLI（子智能体恢复）、Qwen Code（ACP teammates）、OpenCode（子会话） | 生命周期管理、共享上下文、隔离边界 |
| **插件 / Hook 扩展性** | Claude Code（安全加固）、Gemini CLI（prompt hooks）、Qwen Code（per-hook 禁用） | 安全边界、Hook 执行顺序、持久化配置 |
| **上下文管理与压缩** | Gemini CLI（Token 膨胀）、Pi（溢出压缩）、Copilot CLI（自动压缩抖动）、Claude Code（用量统计） | Token 预算、摘要触发时机、成本优化 |

---

## 4. 差异化分析

| 工具 | 核心差异化点 | 目标用户 | 技术路线 |
|------|-------------|----------|----------|
| **Claude Code** | 带 resume 和 shift-click 选择的 workflow 编排 | 需要自主完成多步骤任务的开发者 | Anthropic API 优先；大量投入 prompt 安全与用量统计 |
| **OpenAI Codex** | 跨平台 CLI 和桌面一致性，ACP 协议支持 | 深耕 OpenAI 生态的企业用户；支持 SSO 的团队 | Rust CLI + ACP WebSocket 协议；强大的插件架构 |
| **Gemini CLI** | 智能体可靠性与 AST 感知工具探索 | 追求精确代码分析和模型原生沙箱化的开发者 | Google AI 优先；探索零依赖的模型原生 POSIX 沙箱（通过模型 bash 亲和性） |
| **Copilot CLI** | 快速迭代与会话管理粒度 | GitHub 集成工作流；微软企业用户 | Microsoft Entra 集成；聚焦审批流程和 Token 开销削减 |
| **OpenCode** | ACP/IPC 可扩展性与模块化 Rust 架构 | 需要深度定制和多模型路由的开发者 | Rust 重构（`ai-rs`）；OpenAI Responses API；内置 provider 目录 |
| **Pi** | 上下文管理深度与 llama.cpp thinking 支持 | 本地模型爱好者；需要细粒度控制的高级用户 | 保留模型状态的理念；丰富的 thinking/effort 配置 |
| **Qwen Code** | 最高迭代速度与团队协作工作流 | 需要 MCP 集成和托管工作空间的企業团队 | Web Shell 作为一等公民 UI；ACP 会话分片；v1.0 内核迁移中 |

**关键分歧点：**

- **安全模型：** Claude Code 强调沙箱隔离和插件安全加固；Gemini CLI 探索模型原生 POSIX 沙箱作为零依赖替代方案。
- **协议架构：** OpenAI Codex、OpenCode 和 Qwen Code 都在 ACP（Agent Communication Protocol）上投入，但侧重点不同——Codex 聚焦 Dots 一致性，OpenCode 聚焦可扩展性，Qwen Code 聚焦会话分片。
- **上下文理念：** Pi 优先考虑本地模型的精细上下文管理和 thinking 支持；Claude Code 和 Gemini CLI 优化云 API Token 效率。
- **平台优先级：** Copilot CLI 和 Claude Code 大力投入 Windows 兼容性；Pi 和 OpenCode 以 macOS 为首要目标；Gemini CLI 以 Linux 为核心。

---

## 5. 社区活力与成熟度

### 高速迭代层

| 工具 | 活力信号 | 成熟度指标 |
|------|----------|------------|
| **Qwen Code** | 24h 内 4 个发布版本，9+ 个活跃 PR，v1.0 内核迁移追踪，nightly CI 活动 | 高迭代频率；可能有频繁的破坏性变更；维护者投入度高 |
| **OpenCode** | ai-rs 功能大潮（OpenAI Responses、图片/视频生成、内置目录），9 条 PR 合并，活跃社区讨论 | 贡献者活跃；`ai-rs` 重构中架构趋于稳定 |

### 活跃迭代层

| 工具 | 活力信号 | 成熟度指标 |
|------|----------|------------|
| **OpenAI Codex** | 24h 内 4 个发布版本，0 个外部 PR（维护者驱动），活跃讨论区 | 内部快速迭代；外部贡献门槛可能较高 |
| **Gemini CLI** | 展示 22 条 PR，安全加固 PR 合并，nightly 发布 | 活跃的贡献者社区；聚焦安全迭代 |
| **GitHub Copilot CLI** | 24h 内 4 个发布版本，0 个外部 PR | 快速补丁节奏；闭源贡献模式 |
| **Pi** | 11 条 PR 合并，Radius 变现发布，社区争议中 | 中期迭代；变现策略引发社区反馈 |

### 功能完备层

| 工具 | 活力信号 | 成熟度指标 |
|------|----------|------------|
| **Claude Code** | 1 个稳定发布，展示 6 条 PR，高 Issue 互动 | 成熟发布节奏；社区通过投票驱动功能优先级（多账户支持 1,190 赞，IDE 集成 247 赞） |

**社区健康观察：**

- **Qwen Code、Gemini CLI 和 OpenCode** 拥有最活跃的外部贡献者社区，非维护者 PR 经常被合并。
- **OpenAI Codex 和 Copilot CLI** 呈现维护者主导的贡献模式，外部贡献门槛较高或尚处早期阶段。
- **Claude Code** 展现出最强的社区驱动优先级排序（多账户支持 1,190 个 👍、IDE 集成 247 个 👍），表明用户参与度已超越单纯的问题提交。
- **Pi** 的 v1.9.1 Radius 变现发布正在引发社区讨论——这是平台做出影响用户群体战略转向的信号。

---

## 6. 趋势信号

以下模式从今日社区活动中浮现，并对评估或基于这些平台进行开发的开发者具有参考价值：

### 6.1 智能体可靠性是普遍瓶颈

每款工具都在与智能体终止、卡死和恢复正确性问题搏斗。Gemini CLI 的子智能体恢复在 MAX_TURNS 后错误地报告成功；Claude Code 的 workflow resume 作为解决失败会话的功能而发布；Qwen Code 的 ACP 通道隔离导致会话操作死锁。**开发者应假设自主智能体执行需要健壮的恢复和监控机制，而非"触发后即忘"。**

### 6.2 多智能体编排已是标配

子智能体（Claude Code、Gemini CLI）、团队成员（Qwen Code、OpenCode）和技能（Claude Code、Gemini CLI、Pi）现在是所有工具的一等公民。下一波差异化将集中在**生命周期管理、共享上下文和安全隔离边界**上——而非是否支持多智能体，而是如何安全地管理它。

### 6.3 跨平台仍是被追逐的目标

Windows 专属问题困扰着 Copilot CLI、Claude Code 和 Qwen Code；macOS 专属问题侵蚀着 Pi、OpenCode 和 OpenAI Codex；Linux 专属的容器磁盘泄漏影响 Qwen Code 的 CI。**没有一款工具实现了真正的跨平台一致性**，而随着工具添加平台特定功能（Dots on Windows、Browser Use on macOS、Web Shell on all），这一差距正在扩大。

### 6.4 上下文管理是竞争差异化点

Token 效率现在是头等工程问题。Pi 的溢出压缩、Claude Code 的用量统计、Copilot CLI 的可配置 system prompts、Gemini CLI 的 AST 感知工具都指向同一个目标：**每消耗 Token 产生更多有用工作**。让上下文管理透明、可调的工具有望赢得开发者信任。

### 6.5 MCP 正在收敛但仍在分化

OpenAI Codex、Copilot CLI、Gemini CLI 和 Qwen Code 都支持 MCP，但实现差异巨大——OAuth 流程不同、Token 缓存行为不一致、会话过期后恢复没有统一处理。**MCP 生态需要在协议本身之外建立标准**，特别是在认证状态管理方面。

### 6.6 用量透明建立信任

Claude Code 的用量统计投诉（286 条评论）、Copilot CLI 的配额可见性诉求、Pi 的上下文用量高估问题都指向同一个用户需求：**知道花了什么、为什么花了**。随着这些工具走向商业化（Pi 的 Radius 会员是先行指标），成本透明度成为留存机制。

### 6.7 安全加固正在加速

Claude Code 的插件安全加固、Gemini CLI 的 Git 策略检查、Qwen Code 的 http-bridge 通道隔离逻辑、OpenCode 的沙箱改进都反映了**对攻击面认知的不断深化**，因为这些工具处理的敏感工作流越来越多。开发者应预期安全边界会收紧，安全文档会扩展。

### 6.8 Web 化 UX 正在成为一等公民

Qwen Code 的 Web Shell（支持分屏、时间线章节、磁盘监控）、OpenCode 的 Web 界面、Pi 的浏览器访问工作流，都表明一种转向——**超越传统终端 CLI 的 Web 原生化智能体交互**。这呼应了智能体需要可访问、可审计界面的更广泛趋势。

---

*本报告综合了 2026-12-11 七个 AI CLI 平台的社区摘要数据。如需深入了解特定工具，请参阅各工具的独立摘要。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the Markdown structure
2. Keep all URLs, links, code references, numbers, dates, usernames, repository names, etc. as-is
3. Use natural technical Chinese register
4. Preserve all Markdown formatting (headings, tables, lists, bold, etc.)
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me carefully translate this, paying attention to:
- Technical terminology consistency
- Natural Chinese sentence structure
- Proper Chinese punctuation (，。：；？！""『』)
- Maintaining the exact same structure and formatting

Let me go through section by section:

**Title**: Claude Code Skills Community Highlights Report
→ Claude Code Skills 社区亮点报告

**Date**: *Based on data from `anthropics/skills` repository — as of 2026-12-11*
→ *数据来源：`anthropics/skills` 仓库 — 截至 2026-12-11*

**Section 1**: Top Skills Ranking

Subtitle: The following Skills (PRs) represent the most active or substantive contributions in the repository's recent history:
→ 以下 Skills（Pull Request）代表了近期仓库中最活跃或最具实质性的贡献：

Table headers:
- # → #
- PR → PR
- Author → 作者
- Summary → 摘要
- Status → 状态

Key terms to translate:
- "OPEN" → "开放"
- Skill → Skill（保持原样，因为是专有名词）
- PR → PR（保持）

Now let me translate the full content carefully.
</think>


# Claude Code Skills 社区亮点报告

*数据来源：`anthropics/skills` 仓库 — 截至 2026-12-11*

---

## 1. 热门 Skills 排行

以下 Skills（PR）代表了近期仓库中最活跃或最具实质性的贡献：

| # | PR | 作者 | 摘要 | 状态 |
|---|-----|--------|---------|--------|
| 1 | [#1245](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | **Notion 需求规格转实现 Skill** + **量化简历审计 Skill** — 将产品规格转换为可执行的 Notion 任务计划；依据可量化指标审计简历 | 开放 |
| 2 | [#525](https://github.com/anthropics/skills/pull/525) | kitao | **Pyxel 复古游戏开发 Skill** — 指导使用 Pyxel 引擎创建、调试和验证基于 Python 的复古游戏 | 开放 |
| 3 | [#1771](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | **Proofcore 合约审计 Skill** — 对 Solidity/Rust 智能合约进行自动化静态分析，并锚定 TON 区块链审计证明 | 开放 |
| 4 | [#1703](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | **md2video-audio Skill** — 零成本 Markdown 转专业 MP4 转换器，基于 Marp 实现逼真人声旁白 | 开放 |
| 5 | [#1742](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | **mcp-builder 修复** — 更新 MCP ≥2.0 导入路径（`streamablehttp_client` → `streamable_http_client`）并支持自定义请求头 | 开放 |
| 6 | [#1980](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | **webapp-testing 安全修复** — 消除 `with_server.py` 中的命令注入风险（CWE-78），移除 `shell=True` | 开放 |
| 7 | [#1615](https://github.com/anthropics/skills/pull/1615) | lql341 | **scnet-hpc Skill** — 基于 SSH 和 Slurm 的 SCNet 超算集群工作流管理 | 开放 |
| 8 | [#514](https://github.com/anthropics/skills/pull/514) | PGTBoos | **document-typography Skill** — 防止 AI 生成文档中的孤行/寡行问题及编号错位 | 开放 |

**讨论亮点：**

- **#1980** 作为关键安全修复备受关注 — `shell=True` 配合未经过滤的用户输入构成高危漏洞；审阅者大概率会优先处理此 PR。
- **#525 (Pyxel)** 面向小众但热情的开发者群体（复古游戏开发），表明 Skills 生态服务的受众远不止企业级工作流。
- **#1771 (Proofcore)** 反映出 Web3/区块链领域正在向 Claude Code 生态渗透。
- **#1742** 体现了快速迭代的 MCP 库生态 — 贡献者正积极跟进 MCP 版本演进以保持兼容性。

---

## 2. 社区需求趋势

热门 Issues 揭示了四大主题的高度集中需求：

### 🔐 安全与信任架构
**#492**（46 条评论）— *关键问题*：以 `anthropic/` 命名空间分发的社区 Skills 存在信任边界漏洞。用户可能因疏忽向非官方 Skills 授予过高权限。此为按评论数计流量最高的问题。

### 🔧 评测与开发者工具链
- **#556**（13 条评论）：`run_eval.py` 触发率为 0% — 评测管道本身存在故障。
- **#1352**（6 条评论）：`run_eval.py` 中的并行 worker 存在 UUID 交叉匹配问题，导致系统性误报。
- **#1394**（4 条评论）：`eval-viewer` 因不安全的 `innerHTML` 使用存在 XSS 漏洞。

### 📦 组织与技能共享
**#228**（17 条评论）：目前缺乏组织级别的 Skills 共享机制；用户只能通过手动文件传输解决。社区强烈呼吁建立共享技能库。

### 📄 文档处理质量
- **#1487**（5 条评论）：`claude-api` Skill 注入约 15.6 万 Token，耗尽上下文窗口。
- **#1120**（5 条评论）：`xlsx/recalc.py` 在 Windows 上因未保护的 `AF_UNIX` 套接字访问而崩溃。

**新兴 Skill 提案：**
**#1329** 提出了 `compact-memory` — 一种用于压缩 Agent 状态表示的符号记法，以提升长时间运行 Agent 的 Token 利用效率。

---

## 3. 高潜力待发布 Skills

以下 PR 具备充分的覆盖范围，有望近期合并：

| PR | Skill | 为何值得关注 |
|----|-------|----------------|
| [#1245](https://github.com/anthropics/skills/pull/1245) | Notion 需求规格转实现 + 简历审计 | 一个 PR 包含两个 Skills；同时覆盖项目管理与 HR 工作流 |
| [#525](https://github.com/anthropics/skills/pull/525) | Pyxel 游戏开发 | 小众领域受众黏性高；复古开发社区参与度高 |
| [#1703](https://github.com/anthropics/skills/pull/1703) | md2video-audio | 零成本 Markdown 转视频 — 适用范围广 |
| [#1980](https://github.com/anthropics/skills/pull/1980) | webapp-testing 安全修复 | 安全补丁优先级高；有望快速推进 |
| [#1742](https://github.com/anthropics/skills/pull/1742) | mcp-builder MCP ≥2 兼容性 | 维护与上游 MCP 变更的生态兼容性 |

---

## 4. Skills 生态洞察

> **社区最集中的诉求是：安全加固、评测可信、跨平台可靠的 Skills — 核心在于解决信任边界、开发者工具链完整性以及无缝的组织级分发问题。**

---

*本报告基于仓库数据快照生成。所有 GitHub 链接均指向 `https://github.com/anthropics/skills`。*

---

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate all the text content while preserving the Markdown structure, tables, links, code references, etc. Let me work through this section by section.

Key things to remember:
- Keep all URLs, version numbers, issue numbers, usernames as-is
- Preserve table formatting and structure
- Use natural Chinese technical register
- Output ONLY the translation, no fences or preamble

Let me translate section by section:

Title: "Claude Code Community Digest" → "Claude Code 社区速报"

Date format: "Date: 2026-12-11" → "日期：2026-12-11"

Let me do this carefully.
</think>


# Claude Code 社区速报

**日期：** 2026-12-11
**来源：** [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 1. 今日要点

v2.1.345 版本带来了工作流恢复功能，允许开发者在失败或中断的工作流上继续执行，而无需重新运行已完成的 agent——这对于长时运行任务是重大的体验提升。本周出现了一个影响 Amazon.com 访问的关键回归 bug，导致所有 Amazon 域名被屏蔽，并在社区引发了广泛关注，累计 214 条讨论。多账户切换功能需求持续占据社区热度榜首，当前 👍 数量已超过 1,190，显示出用户对 Claude Desktop 个人/工作账户管理的强烈需求。

---

## 2. 版本更新

### v2.1.345（最新版）
- **工作流恢复：** 在 `/workflows` 界面按 `p` 键可恢复失败或中断的工作流。已完成的 agent 会被保留，不会重复执行。
- **Shift 点击选中文本：** 全屏模式下新增文本选择方式——先点击起始位置，再 Shift 点击结束位置。需要终端支持 Shift 修饰键。

---

## 3. 热门 Issue

| # | Issue | 作者 | 评论数 | 👍 | 重要性 |
|---|-------|------|--------|----|---------|
| 1 | **[多账户配置文件切换](https://github.com/anthropics/claude-code/issues/18435)** | Agentic-Marketer | 286 | 1,190 | 讨论热度最高；用户需要在不登出/登录的情况下管理个人与工作 Claude 账户 |
| 2 | **[自 12 月 5 日起 Amazon.com 被屏蔽](https://github.com/anthropics/claude-code/issues/114233)** | blacksheep-marketing | 214 | 283 | 关键回归问题，影响 Amazon Ads、KDP 及产品页面——正在严重影响开发者的工作流程 |
| 3 | **[周配额消耗加快](https://github.com/anthropics/claude-code/issues/102667)** | jihjun-ai | 21 | 12 | 可能存在用量统计回归；用户反馈相同使用量模式下，配额消耗从 10% 增至不明比例 |
| 4 | **[Auto 模式 bash 审批频繁阻塞](https://github.com/anthropics/claude-code/issues/107606)** | Als-Pal | 5 | 1 | 无人值守会话在复杂 bash 命令（含大括号、引号时）会暂停——破坏了自动化工作流程 |
| 5 | **[会话上下切换快捷键失效](https://github.com/anthropics/claude-code/issues/116357)** | NoamRivlin | 3 | 1 | macOS Desktop 回归问题：侧边栏键盘导航首次使用后失效，需点击窗口才能恢复 |
| 6 | **[主题自动切换未重绘](https://github.com/anthropics/claude-code/issues/95249)** | deligoez | 4 | 5 | 实时切换外观模式下消息块颜色残留——小但持久的 UX 问题 |
| 7 | **[Stripe MCP OAuth 在 Desktop 端失败](https://github.com/anthropics/claude-code/issues/104654)** | benjaminlouwrens-gif | 2 | 1 | MCP 服务器的 OAuth 回调无法到达 Desktop 应用——阻断 Stripe 集成配置 |
| 8 | **[Desktop 端 OTEL 属性丢失](https://github.com/anthropics/claude-code/issues/115747)** | yoavshaked-byte | 2 | 12 | macOS Desktop 会话中服务端托管的设置缺少遥测配置 |
| 9 | **[安全插件阻止插件钩子执行](https://github.com/anthropics/claude-code/issues/116381)** | FrankTub | 0 | 0 | 用户插件的 `prompt.context` 和 `prompt.attachment` 钩子被内置 `cc-plugin-sec-default` 跳过 |
| 10 | **[VS Code 窗口恢复失效](https://github.com/anthropics/claude-code/issues/116382)** | ncb-hydrema | 0 | 0 | 执行 "Developer: Reload Window" 后，辅助窗口中的聊天标签页未恢复 |

---

## 4. 重要 PR 进展

| PR | 作者 | 状态 | 摘要 |
|----|------|------|------|
| [#37159](https://github.com/anthropics/claude-code/pull/37159) | Cazador0 | Closed | **持久化记忆系统**——跨会话维护 agent 知识，支持上下文窗口化及自动记忆库提取 |
| [#116004](https://github.com/anthropics/claude-code/pull/116004) | mhegazy | Open | **gh.sh 严格标志校验**——拒绝以 `-` 开头的标志值、缺失的值，并校验 `--comments` 需传入数字 |
| [#76581](https://github.com/anthropics/claude-code/pull/76581) | 1837620622 | Closed | **插件安全加固**——防护 YAML 注入、路径遍历及符号链接凭证覆盖攻击 |
| [#76576](https://github.com/anthropics/claude-code/pull/76576) | 1837620622 | Closed | **插件文档对齐 v2.1.207**——配合 shell 注入修复，更新 userConfig 文档及钩子校验器 |
| [#76394](https://github.com/anthropics/claude-code/pull/76394) | orangewater119 | Closed | **Windows CLI 启动器**——14 个交互式菜单选项，面向 PowerShell 用户的生产级 Windows 集成方案 |
| [#115627](https://github.com/anthropics/claude-code/pull/115627) | poteat | Closed | **恶意评论检测工作流**——自动屏蔽非贡献者发布的含 PowerShell 下载命令的评论（12 月 7 日发现） |

---

## 5. 功能需求趋势

基于 issue 分析，以下主题是功能需求的主流方向：

| 主题 | 证据 | 社区信号 |
|------|------|---------|
| **多账户管理** | 3 个独立 issue（#18435、#74662、#30031），累计 👍 超过 100 | 优先级最高；需求类似于 `gh auth switch` |
| **用量透明度** | 按项目统计 Token/用量报告（#114899），配额计费问题（#102667、#115741） | 用户对成本可见性有强烈需求 |
| **Desktop 应用增强** | 远程控制修复、会话导航、MCP OAuth、插件滚动 API | macOS/Windows Desktop 功能对等请求增加 |
| **插件系统完善** | 钩子可见性（#116381）、eval grader 文件追踪（#108001）、worktree 隔离（#108157） | 开发者工具成熟度信号 |

---

## 6. 开发者痛点

1. **浏览器自动化回归：** 自 12 月 5 日起 Amazon.com 被屏蔽，影响使用 Claude Code 进行电商工作流（广告、KDP、产品管理）的开发者。

2. **无人值守模式脆弱：** Auto 模式在复杂 bash 命令处触发审批提示，暂停无人值守会话，削弱了 CI/CD 用例的可靠性。

3. **跨账户工作流摩擦：** 无法在不登出/登录的情况下切换 Claude.ai 配置文件——对于维护独立个人/工作环境的开发者尤为不便。

4. **配额消耗不透明：** 用户报告在活动量无变化的情况下，用量消耗异常增加——削弱了对计费准确性的信任。

5. **插件钩子执行顺序：** 内置安全插件优先于用户插件执行，且无明确文档说明或覆盖机制。

6. **Desktop 会话持久性：** 远程控制会话在应用重启后丢失状态，macOS 上键盘导航快捷键在使用一次后会失效。

---

*数据来源：GitHub • [提交 Issue](https://github.com/anthropics/claude-code/issues/new) 反馈问题或提交功能需求*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure
2. Keep URLs, code references, issue/PR numbers, version tags, etc. in their original form
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me go through this carefully and translate section by section.
</think>


# OpenAI Codex 社区日报 — 2026-12-11

## 今日要点

Codex 团队本周发布了三个 Rust 版本（v0.176.1、v0.177.0、v0.177.1），带来了重要的协作功能改进，包括插件搜索集成以及切换对话时保留编辑器状态。Windows 端（Dots 消息转发、发送按钮卡死）和 macOS 端（MCP 集成故障）的平台特定问题成为社区讨论焦点，多个 PR 已合并以提升沙盒安全性、WebSocket 可靠性和多账户支持。

---

## 版本发布

| 版本 | 类型 | 亮点 |
|------|------|------|
| **rust-v0.177.1** | Patch | 修复崩溃问题，提升稳定性 |
| **rust-v0.177.0** | Minor | `/plugins` 命令支持插件搜索；切换对话、侧边栏和 Command Center 任务时保留实时输出和编辑器状态 |
| **rust-v0.176.1** | Patch | 修复 v0.176.0 引入的回归问题 |
| **rust-v0.178.0-alpha.3** | Alpha | 为即将发布的 v0.178.0 进行预发布测试 |

完整变更日志：https://github.com/openai/codex/compare/rust-v0.177.0...rust-v0.177.1

---

## 热门 Issue

**1. [功能增强] IDE 内置差异对比/审批流程** [#2998](https://github.com/openai/codex/issues/2998)
- **重要性：** CLI 的终端差异审批流程广受好评，但开发者希望这一体验能直接集成到 IDE（VS Code、JetBrains 系列）中，实现所有 Codex 入口审批流程的统一。
- **社区反应：** 247  👍，72 条评论 — 赞同数最高的未关闭 issue。用户表示目前只能通过自定义脚本绕过这一限制。

**2. [Bug] macOS Dots MCP 报错 -32000** [#66659](https://github.com/openai/codex/issues/66659)
- **重要性：** 使用 Dots 时，本地 Codex 项目和线程操作完全失败，整个工作流类别被阻断。
- **社区反应：** 2 天内 55 条评论 — 紧急程度高。多位用户确认可稳定复现。

**3. [Bug] Windows 新建 Work 线程时发送按钮始终禁用** [#54564](https://github.com/openai/codex/issues/54564)
- **重要性：** Windows 用户新建线程时核心消息功能完全失效，只能通过切换浏览器等变通方案继续工作。
- **社区反应：** 持续两个月的 45 条评论；尚未确认有效的临时解决方案。

**4. [Bug] 权限/审批模式选择后不生效** [#29915](https://github.com/openai/codex/issues/29915)
- **重要性：** 配置了审批流程的用户发现设置在会话间会重置，安全性设计形同虚设。
- **社区反应：** 33 条评论；新建线程和加载线程均受影响。

**5. [Bug] Windows Dots 可读取对话但无法转发消息** [#61670](https://github.com/openai/codex/issues/61670)
- **重要性：** 跨平台 Dots 功能不一致；Windows 用户无法使用 Dots 的消息驱动工作流。
- **社区反应：** 29 条评论；多位受影响用户相互印证。

**6. [Bug] Ctrl+Tab 无法循环切换对话；不支持自定义** [#56697](https://github.com/openai/codex/issues/56697)
- **重要性：** 这一基本导航快捷键在 Windows 上失效，严重影响习惯键盘操作的用户日常效率。
- **社区反应：** 27 条评论，15 👍；尚未得到官方确认。

**7. [功能增强] 暴露实际生效的图像模型选择** [#43965](https://github.com/openai/codex/issues/43965)
- **重要性：** 拥有多个图像模型访问权限的用户希望了解并控制生成图像时调用的是哪个模型（当前不透明）。
- **社区反应：** 18 条评论，36 👍 — 呼声较高的体验优化需求。

**8. [功能增强] 状态栏显示 5 小时及周度用量限制** [#32195](https://github.com/openai/codex/issues/32195)
- **重要性：** 遇到限流的开发者需要更清晰了解用量以规划工作；CLI 已实现此功能，但桌面端缺失。
- **社区反应：** 17 条评论，22 👍；属于低投入高回报的改进。

**9. [功能增强] 多设备 Dots 授权** [#49824](https://github.com/openai/codex/issues/49824)
- **重要性：** 在家和在公司 PC 上工作的用户需要独立进行每设备授权，而不必吊销另一台设备的权限。
- **社区反应：** 15 条评论；影响跨设备工作的高级用户。

**10. [Bug] 归档对话页面缺少删除选项** [#39839](https://github.com/openai/codex/issues/39839)
- **重要性：** 用户无法永久删除已归档的对话，造成界面杂乱，也与官方文档中的操作指引相悖。
- **社区反应：** 14 条评论，13 👍；明显的 UX 缺口。

---

## 重要 PR 进展

| PR | 描述 | 影响 |
|----|------|------|
| [#67130](https://github.com/openai/codex/pull/67130) | 当沙盒元数据无法解析时保持可写根目录可见 | 修复长符号链接链导致的权限显示异常 |
| [#67125](https://github.com/openai/codex/pull/67125) | 通过 WebSocket 传递 turn 提交者的会话归属信息 | 改善多用户会话的审计追踪 |
| [#67107](https://github.com/openai/codex/pull/67107) | 将命令环境设置延迟到沙盒化凭证文件子进程 | 防止 `LD_LIBRARY_PATH` 干扰沙盒初始化 |
| [#67096](https://github.com/openai/codex/pull/67096) | 保持重叠 Seatbelt 授权间的写限制一致 | 修复 macOS 沙盒安全边界泄漏 |
| [#67076](https://github.com/openai/codex/pull/67076) | 支持按模型配置技能目录布局 | 实现按模型控制插件可见性 |
| [#67077](https://github.com/openai/codex/pull/67077) | 接受含未知质量值的图像响应 | 防止新 API 返回值导致响应反序列化失败 |
| [#67074](https://github.com/openai/codex/pull/67074) | 当 turn 先到达时跳过推测性 WebSocket 预热 | 降低交互会话的首轮延迟 |
| [#66998](https://github.com/openai/codex/pull/66998) | 为 Linux musl 保留 x86-64 基线兼容性 | 修复非 AVX CPU 上的 SIGILL 崩溃（回归问题） |
| [#67066](https://github.com/openai/codex/pull/67066) | 在本地对话和云端对话间共享模型默认值 | 同步模型选择器和推理强度设置 |
| [#67029](https://github.com/openai/codex/pull/67029) | 支持保存第二个 ChatGPT 登录 | 实现单会话内多账户授权 |

---

## 热门讨论

### 创意Ideas
- **[超越 AGENTS.md：仓库级治理](https://github.com/openai/codex/discussions/67061)** — 提出将仓库级治理作为一等公民的 Agent 原语，从静态指令文件演进为动态策略执行。

### 作品展示 Show and Tell
- **[Darkmatter — 通过 Agent 工程观察软件演化](https://github.com/openai/codex/discussions/67065)** — 探索在自主 Agent 书写代码量日益增加的背景下如何维护系统理解。
- **[FinShield：Codex CLI 的 Windows AppContainer 沙盒](https://github.com/openai/codex/discussions/65274)** — 独立开发的 Windows 沙盒项目，将隔离范围从文件系统扩展到屏幕捕获和进程交互。
- **[ChatPM：将 Codex 对话转化为任务卡片](https://github.com/openai/codex/discussions/67056)** — macOS 配套应用，将未完成的 Codex 对话转换为可执行的任务卡片。
- **[Float the Duck：浏览器泳池模拟](https://github.com/openai/codex/discussions/67091)** — 协作式 Three.js 项目，展示 Codex 辅助游戏开发的工作流程。
- **[Faroles del Andén：Codex Agent 开发的浏览器解谜游戏](https://github.com/openai/codex/discussions/67017)** — 独立开发者使用 Codex Agent 完成包含 12 个关卡的解谜游戏。
- **[Teleharness：Codex CLI 的自托管 Web UI](https://github.com/openai/codex/discussions/66922)** — 移动端友好的 PWA，用于监控 Codex 会话、审批差异、远程启动分支。
- **[owlr：在 VS Code 中回放 Codex 实时编辑](https://github.com/openai/codex/discussions/66866)** — VS Code 扩展，在 turn 完成时实时展示 Codex 文件变更。

### 常规讨论 General
- **[应用内 /mcp reload 命令](https://github.com/openai/codex/discussions/41717)** — 请求添加一条命令以在会话不重启的情况下刷新 MCP 服务器工具列表。

---

## 功能需求趋势

对 Open Issue 和 Discussion 的分析揭示以下主流功能方向：

1. **跨平台 Dots 功能对等** — Windows 用户的 Dots 功能（Dots 消息转发、MCP 集成、PC 切换）体验显著差于 macOS。社区期待功能对等。

2. **IDE 集成深度** — 对 IDE 内差异对比、审批流程和文件变更可见性的需求强烈（目前仅支持终端体验）。

3. **多设备多账户灵活性** — 支持同设备独立授权，以及单会话内多个 ChatGPT 账号切换。

4. **透明度和可观测性** — 需求包括可见的用量限制、实际生效的模型名称、执行状态指示器。

5. **工作流状态持久化** — 审批模式、对话上下文和编辑器状态应在重连、恢复和模式切换间保持一致。

6. **Agent 治理原语** — 社区开始关注动态的、仓库所有的策略来引导 Agent 行为，而非依赖静态的 `AGENTS.md` 文件。

---

## 开发者痛点

**平台特定回归问题：** Windows 用户遇到最多问题——发送按钮卡死、Dots 故障、Ctrl+Tab 失效、沙盒权限错误。这些都是高频日常困扰。

**会话和状态持久化：** 用户反馈设置（审批模式、模型选择、对话上下文）在重连、恢复或模式切换后无法可靠保持。

**沙盒边界混淆：** 写权限显示、临时目录元数据保护和凭证文件屏蔽等问题表明安全边界方面仍存在摩擦。

**MCP 集成脆弱性：** MCP 服务器工作流频繁中断（macOS -32000 错误、工具发现失败、需要手动重启会话）。

**CLI 与桌面端功能落差：** CLI 暴露的用量限制和审批流程在桌面端缺失，造成不同入口体验不一致。

---

*日报数据来源于 2026-12-11 的 GitHub 数据。更多详情请访问 [github.com/openai/codex](https://github.com/openai/codex)。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this technical report from English to Simplified Chinese. I need to:

1. Translate all the English text to natural, fluent Simplified Chinese
2. Preserve the exact Markdown structure - headings, tables, lists, blockquotes, formatting, horizontal rules
3. Keep URLs, link targets, code spans, code blocks, numbers, dates, version tags, file paths, config identifiers verbatim
4. Keep issue/PR references like #12345 as-is
5. Use natural technical Chinese - not literal word-for-word
6. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: "Gemini CLI Community Digest — 2026-12-11"
→ "Gemini CLI 社区动态 — 2026-12-11"

"Today's Highlights"
→ "今日要点"

"Translate the following English technical report into Simplified Chinese."

"Rules:"
"- Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output."
"- Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji."
"- Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim."
"- Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them."
"- Issue/PR references like #12345 and their link text stay as-is."
"- Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering."

Let me go through the full text:

---

**## Today's Highlights**

The Gemini CLI team shipped **v0.75.0-nightly** with two critical fixes: resolving error report leakage to shared temp directories (security) and preserving literal backslashes in POSIX paths. Meanwhile, the community continues to grapple with P1 agent reliability issues—multiple open bugs report the generalist agent hanging indefinitely and subagent recovery incorrectly reporting success after hitting MAX_TURNS limits.


→

**## 今日要点**

Gemini CLI 团队发布了 **v0.75.0-nightly**，包含两个关键修复：解决错误报告泄露到共享临时目录的安全问题，以及在 POSIX 路径中保留字面反斜杠。与此同时，社区仍在应对 P1 级别的 agent 可靠性问题——多个 open bugs 报告通用 agent 无限挂起，以及 subagent 在达到 MAX_TURNS 限制后错误地报告成功。

---

**## Releases**

### v0.75.0-nightly.20261211.g3b93d2ada
**Commits:** 2

The core issue involves the `codebase_investigator` subagent incorrectly signaling success status when it reaches its maximum turn limit before completing analysis. This creates a false positive where the system believes the investigation finished successfully, when in reality it was terminated due to turn constraints. Users are left without visibility into whether the analysis actually completed or was cut short.

The strong community engagement—14 comments and 8 upvotes—indicates this is a significant pain point affecting real-world workflows. Multiple users have reported this issue, suggesting it's a systemic problem rather than an isolated incident.

A parallel concern emerged with the generalist agent, which hangs indefinitely even for simple operations like creating a folder. Users have reported waiting over an hour before force-quitting, though explicitly instructing the model to skip subagents can work around the issue. The high number of upvotes reflects how severely this impacts daily productivity.

A third proposal explores leveraging Gemini 3's native POSIX tool chaining capabilities to enable zero-dependency OS sandboxing with built-in intent routing, potentially eliminating external dependencies while improving security posture.

The fourth issue highlights a gap in agent behavior: despite having access to skills like gradle and git with clear documentation, the CLI rarely invokes them automatically. Users must explicitly request skill usage, which undermines the value of defining skills declaratively in the first place.

The fifth issue is investigating whether AST-aware tools can perform precise method boundary reading in a single call and navigate codebases more intelligently—capabilities that could substantially reduce token consumption and boost accuracy.

The sixth concern involves the Browser Agent completely bypassing configuration overrides in settings.json files, even though the AgentRegistry properly reads and merges them. This creates inconsistent behavior that frustrates users expecting unified configuration across all agents.

The seventh issue involves symlinked agent markdown files in the `~/.gemini/agents/` directory being silently ignored, breaking workflows for users managing their dotfiles through symlinks.

The eighth issue documents a 400 error when more than ~128 tools are active. Users with extensive skills or MCP servers hit this ceiling, and the expected behavior would be for the agent to intelligently filter tools rather than failing outright.

The ninth issue describes a crash occurring when the get-shit-done output hook attempts to print the user summary near completion. The tenth issue involves bug reports that only capture main session context without subagent information, preventing maintainers from investigating failures that happen within subagent execution—a gap being addressed by PR #30736.

Several PRs are underway to tackle these problems. PR #30731 prevents unbounded loops in InvalidStream scenarios, PR #30736 adds bounded subagent context to bug reports, PR #30738 implements base64 validation and Vertex AI region configuration, and PR #30740 handles oversized single-line background log tails by skipping UTF-8 continuation bytes beyond the 64 KB cap.

Additional work includes PR #30516 which enables image paste functionality on WSL2 through clipboard detection and BMP fallback, PR #30535 which adds /skill-name support to non-interactive mode and refreshes linked skills, and PR #30722 which updates symlinked agent markdown file recognition.

For security and stability, PR #30737 hardens Git policy checks and safety classifiers, while PR #30088 moves error reporting to a user-only temp directory. PR #30552 addresses taint and build file checks that respect YOLO mode settings.

Performance improvements are also in progress with PR #30564 caching GPU model detection to reduce the 8 subprocess launches needed per Windows launch, PR #30733 enabling readable legacy .json session data in the usage heatmap aggregator, and PR #30597 making tool response collapsing idempotent and batch-gated to protect implicit prompt caching during long sessions.

Looking at the 50 open issues, several patterns emerge: agent reliability dominates with issues around recovery, hanging, and autonomous skill usage; AST-aware tooling appears in multiple tickets covering surgical code discovery, token-frugal reads, and grep improvements; browser agent maturity gaps affect session takeover, settings.json handling, and Wayland support; subagent infrastructure needs work on eval strategies, trajectory visibility, parallel collaboration, and settings discovery; persistent task tracking requires replacing in-context WriteToDo with file-based CRUD operations; and security hardening needs zero-dependency sandboxing with discouraging destructive commands.

Developer pain points cluster around a few critical issues: unreliable agent termination where subagents report success at limits and the generalist agent hangs indefinitely; configuration bleed from the browser agent ignoring settings.json overrides; symlink blindness in dotfile-managed agent definitions; token bloat from large file reads that flood context windows; debugging opacity in bug reports that omit subagent context; the 128-tool ceiling that blocks power users with rich MCP/skill ecosystems; and Windows/WSL friction requiring platform-specific workarounds for image paste and clipboard detection.
</think>


# Gemini CLI 社区动态 — 2026-12-11

## 今日要点

Gemini CLI 团队发布了 **v0.75.0-nightly**，包含两项关键修复：解决了错误报告泄露到共享临时目录的安全问题，以及在 POSIX 路径中保留字面反斜杠。与此同时，社区仍在持续应对 P1 级别的 agent 可靠性问题——多个 open bugs 报告通用 agent 无限挂起，以及 subagent 在达到 MAX_TURNS 限制后错误地报告成功。

---

## Releases

### v0.75.0-nightly.20261211.g3b93d2ada
**Commits:** 2

| # | 变更 | 作者 |
|---|--------|--------|
| #30088 | **fix(core):** 将错误报告移出共享临时目录 — 将 `gemini-client-error-*.json` 文件移至 `~/.gemini/tmp/error-reports/`，并设置仅用户可访问权限以防止信息泄露。 | Neal006 |
| #30712 | **fix(core):** 在 POSIX 路径规范化过程中保留字面反斜杠 — 确保 `.replace()` 仅在 Windows 上处理反斜杠路径分隔符。 | DavidAPierce |

---

## Hot Issues

### 1. Subagent 恢复时在达到 MAX_TURNS 后仍报告 GOAL 成功
**[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** — P1 · 14 条评论 · 2 👍

**问题影响:** `codebase_investigator` subagent 在达到最大轮次限制且未完成分析时，仍虚假地报告 `status: "success"` 和 `Termination Reason: "GOAL"`。这会导致失败被静默掩盖，用户无法得知调查结果的完整性。

**社区反馈:** 高达 14 条评论表明这是一个影响真实工作流程的痛点。用户无法在不手动验证的情况下信任 subagent 的终止状态。

---

### 2. 通用 agent 无限挂起
**[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** — P1 · 8 条评论 · 8 👍

**问题影响:** 当 Gemini CLI 启用通用 agent 时，即使执行文件夹创建这类简单操作也会无限挂起。用户报告等待长达一小时才手动取消。临时方案：显式指示模型避免使用 subagent。

**社区反馈:** 8 个赞同的高数量表明这是日常使用中的重大阻碍。

---

### 3. 通过模型 Bash 亲和性实现零依赖 OS 沙箱
**[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** — P2 · 9 条评论 · 1 👍

**问题影响:** 提出利用 Gemini 3 原生的 POSIX 工具链（`grep`、`cat`、`sed`、`awk`）实现零依赖 OS 沙箱，配合执行后意图路由。这有可能从根本上改善安全性且无需外部依赖。

**社区反馈:** 作为涉及安全架构和模型能力利用的设计讨论，吸引了较多关注。

---

### 4. Gemini 不够主动使用 skills 和 sub-agents
**[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** — P2 · 7 条评论

**问题影响:** 尽管存在自定义 skills（如 `gradle`、`git`）且配有清晰的描述，Gemini CLI 却很少主动调用它们。用户必须显式提示模型使用可用的 skills，这违背了声明式 skill 定义的初衷。

**社区反馈:** 多位用户反映了这一问题，表明 skill 基础设施与实际使用模式之间存在差距。

---

### 5. AST 感知的文件读取、搜索和映射评估
**[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** — P2 · 7 条评论 · 1 👍

**问题影响:** 调查 AST 感知工具是否能够：（1）通过单次工具调用精确读取方法边界，减少轮次浪费；（2）更智能地导航代码库。有望显著降低 token 消耗并提升准确性。

**社区反馈:** 活跃的设计讨论中；派生出多个子 issue（#22746、#22747）探索具体工具。

---

### 6. Browser Agent 完全忽略 settings.json 覆盖配置
**[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** — P2 · 5 条评论

**问题影响:** Browser Agent 完全忽略全局或项目级 `settings.json` 中的配置覆盖（如 `maxTurns`）。虽然 `AgentRegistry` 正确读取并合并了设置，但 Browser Agent 完全绕过了它们。

**社区反馈:** 依赖跨 agent 一致配置的用户会碰到这堵墙；限制了可扩展性。

---

### 7. 符号链接的 agent markdown 文件无法识别
**[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)** — P2 · 5 条评论

**问题影响:** 通过符号链接到 `~/.gemini/agents/` 的 dotfiles 无法使用 agent 定义——符号链接被静默忽略。这破坏了常见的 dotfile 管理流程。

**社区反馈:** 用户请求原生支持符号链接。**PR #30722**（12 月 10 日合并）已解决此问题。

---

### 8. 可用工具超过 128 个时返回 400 错误
**[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** — P2 · 3 条评论

**问题影响:** 当作用域内工具超过约 128 个时，Gemini CLI 会抛出 400 错误。拥有大量 skills 或 MCP 服务器的用户会触及这个上限。预期行为：agent 应该智能地限制工具数量而非直接失败。

**社区反馈:** 拥有丰富工具生态系统的技术用户被阻挡；目前无临时解决方案。

---

### 9. get-shit-done 输出 hook 导致崩溃
**[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)** — P1 · 3 条评论

**问题影响:** 当 get-shit-done 输出 hook 尝试在即将完成时打印用户摘要时，Gemini CLI 会抛出 JavaScript 错误。可复现且会导致数据丢失。

**社区反馈:** 依赖 get-shit-done 工作流用户的阻碍；需要分类处理。

---

### 10. Bug 报告不包含 subagent 上下文
**[#21763](https://github.com/google-gemini/gemini-cli/issues/21763)** — P1 · 2 条评论

**问题影响:** `/bug` 报告仅捕获主会话上下文，不包含 subagent 内部发生的情况。维护者无法调试在 subagent 执行中发生的故障，严重限制了诊断能力。

**社区反馈:** 维护者报告的问题。**PR #30736**（12 月 10 日）通过包含有界且经过清理的 subagent 上下文来解决此问题。

---

## Key PR Progress

### P1 优先级

| PR | 摘要 | 状态 |
|----|---------|--------|
| **#30731** | **fix(core):** 阻止 `InvalidStream` 和 hook 终止轮次掉落到 `checkNextSpeaker` — 防止当 `model.skipNextSpeakerCheck` 被设置时出现无限 `"Please continue."` 循环。 | Open |
| **#30736** | **fix(core,cli):** 在 `/bug` 报告中包含有界且清理过的 subagent 上下文 — 关闭 `agentId` 关联缺口，使维护者能够调试 subagent 故障。 | Open |
| **#30738** | **fix(core,cli):** 验证 `base64` 选项和 Vertex AI 区域配置 — 在 shell 安全检查中进行严格参数验证，限制 `GOOGLE_CLOUD_LOCATION` 的加载。 | Open |

### P2 优先级

| PR | 摘要 | 状态 |
|----|---------|--------|
| **#30740** | **fix(tools):** 保留超大单行后台日志尾部 — 处理 64 KB 上限边缘情况，跳过 UTF-8 延续字节。 | Open |
| **#30516** | **fix(cli):** 在 WSL2 上启用图片粘贴（WSLg 剪贴板检测 + BMP 回退）— 修复 Windows 11 + WSLg 上 `Alt+V` 静默失败的问题。 | Open |
| **#30535** | **feat(cli):** 在非交互模式下支持 `/skill-name` 并刷新链接的 skills — 关闭 #21165 在 CI/脚本场景中的空白。 | Open |
| **#30722** | **fix(core):** 识别符号链接的 agent markdown 文件 — 更新 `loadAgentsFromDirectory()` 和 `FolderTrustDiscoveryService`。 | Open |

### 安全与稳定性

| PR | 摘要 | 状态 |
|----|---------|--------|
| **#30737** | **fix(core):** 加固包装的 Git 策略检查和 Git 安全分类器 — 防止 shell 包装/前缀包装/换行符分隔的 Git 调用绕过确认。 | Closed |
| **#30088** | **fix(core):** 将错误报告移出共享临时目录 — 移至 `~/.gemini/tmp/error-reports/`，设置仅用户可访问权限。 | Closed |
| **#30552** | **fix(core):** 在污染检查和构建文件检查中尊重活动的 YOLO 模式 — 取代之前被自动关闭的前身。 | Open |

### 性能与开发者体验

| PR | 摘要 | 状态 |
|----|---------|--------|
| **#30564** | **perf(telemetry):** 跨 Windows 启动缓存检测到的 GPU 型号 — 消除每次启动时的 8 个 GPU 相关 PowerShell 子进程。 | Open |
| **#30733** | **fix(core):** 在使用率热力图聚合器中包含可读的传统 `.json` 会话 — 跨格式去重。 | Open |
| **#30597** | **fix(core):** 使旧版工具响应折叠幂等且受批次门控 — 在长会话中保留隐式 prompt 缓存。 | Open |

---

## Feature Request Trends

对 50 个 open issues 的分析揭示了以下主导方向：

| 主题 | Issues | 描述 |
|-------|--------|-------------|
| **Agent 可靠性** | #22323, #21409, #22186, #21968 | 故障恢复、减少挂起、自主 skill 调用 |
| **AST 感知工具** | #22745, #22746, #22747, #19561 | 精准代码发现、节省 token 的读取、grep/搜索改进 |
| **Browser Agent 成熟度** | #22232, #22267, #21983 | 会话接管、settings.json 尊重、Wayland 支持 |
| **Subagent 基础设施** | #20195, #22601, #22598, #18287 | 评估策略、轨迹可见性、并行协作、`settings.json` 发现 |
| **持久化任务追踪** | #21000, #18836 | 以文件型 CRUD 追踪取代上下文内 WriteToDo |
| **安全加固** | #19873, #22672 | 零依赖沙箱、劝退破坏性命令 |

---

## Developer Pain Points

1. **Agent 终止不可靠** — Subagent 在达到限制时报告成功；通用 agent 无限挂起。用户无法信任自动化工作流程。

2. **配置穿透失效** — Browser Agent 忽略 `settings.json` 覆盖，破坏跨 agent 一致配置的期望。

3. **符号链接盲区** — 通过 dotfile 管理的 agent 定义静默失败；已在最新 PR 中解决。

4. **Token 膨胀** — 大文件读取"大水漫灌"上下文（观察到每轮+15k tokens）；无手动提示则无法精准提取。

5. **调试不透明** — Bug 报告完全遗漏 subagent 上下文；维护者在嵌套故障中盲目飞行。

6. **工具上限** — 约 128 个工具时报 400 错误，阻挡拥有丰富 MCP/skill 生态系统的深度用户。

7. **Windows/WSL 摩擦** — 图片粘贴和剪贴板检测需要平台特定变通方案，尚未全面覆盖。

---

*数据来源 github.com/google-gemini/gemini-cli · 50 issues · 22 PRs · 1 release*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the GitHub Copilot CLI Community Digest from English to Simplified Chinese. I need to follow the rules:
- Output ONLY the translation
- No preamble, no explanation, no markdown fences
- Preserve the Markdown structure exactly
- Keep URLs, code, numbers, dates verbatim
- Keep project names, repository slugs, etc. in their original form
- Use natural technical Chinese

Let me translate this carefully, maintaining the structure and using appropriate technical Chinese terminology.
</think>


# GitHub Copilot CLI 社区动态

## 2026-12-11

---

## 1. 今日要闻

Copilot CLI 团队在 24 小时内发布了 **v1.0.125-2 至 v1.0.125-5** 四个版本，修复了包括重复策略撤销警告、重新授权时会话持久化，以及 macOS 沙盒 Mach 服务查找增强等问题。社区持续关注认证挑战，尤其是 macOS 上 Microsoft Entra 登录时键盘输入被忽略，以及 MCP OAuth 令牌在会话间的缓存可靠性问题。

---

## 2. 版本发布

| 版本 | 主要变更 |
|------|----------|
| **v1.0.125-5** | 修复了在 CLI 中切换 GitHub 账户时出现重复策略撤销警告的问题。 |
| **v1.0.125-4** | 支持 ACP 客户端在活跃轮次中发送后续消息而不会取消该轮次；修复了重新授权时的会话持久化问题；解决了 Gemini HTTP 400 错误。 |
| **v1.0.125-3** | 为 macOS 沙盒添加了前缀 Mach 服务查找设置；在 `/config mcp` 的 Connectors 上按 `i` 可查看文档和上游 MCP 端点；改进了经过身份验证的远程客户端处理。 |
| **v1.0.125-2** | 本周期的初始版本，包含 macOS 沙盒增强和 MCP 文档查看功能。 |

**注意：** 1.0.125-2 和 1.0.125-3 的发布说明似乎完全相同，可能存在文档重叠或部分发布的情况。

---

## 3. 热门 issue

### 🔴 严重：认证与登录

**[#5611](https://github.com/github/copilot-cli/issues/5611)** — macOS 上 Microsoft Entra 登录窗口忽略键盘输入  
*14 条评论, 3 个 👍*  
**重要性：** 用户无法在 macOS 上通过 Microsoft Entra 组织账户进行身份验证。登录窗口显示光标但拒绝所有键盘输入和粘贴命令，有效阻止了企业 SSO 用户的使用。  
**状态：** 开放 | 报告时间：2026-11-28

---

**[#4695](https://github.com/github/copilot-cli/issues/4695)** — MCP OAuth 令牌在会话间不能可靠地复用  
*6 条评论, 2 个 👍*  
**重要性：** 对于使用 OAuth PKCE 的 HTTP MCP 服务器，CLI 生成新的缓存键条目而非复用有效的缓存令牌，导致频繁重新认证，降低开发者体验。  
**状态：** 开放 | 报告时间：2026-09-02

---

**[#5717](https://github.com/github/copilot-cli/issues/5717)** — Windows WorkIQ MCP 登录挂起（OneAuth 错误码 2001）  
*1 条评论, 0 个 👍*  
**重要性：** 在 Windows 上，WorkIQ 插件的 Microsoft Entra 登录永远无法完成，在 Copilot 桌面版和 CLI 中均无限循环。阻断了依赖此集成的企业用户。  
**状态：** 开放 | 报告时间：2026-12-09

---

### 🟠 高优先级：性能与平台

**[#5734](https://github.com/github/copilot-cli/issues/5734)** — Windows 上 tgrep 每分钟 Spawn/退出约 30 个进程  
*1 条评论, 0 个 👍*  
**重要性：** 在 Windows 上，并发进程创建导致 CreateProcessW 因操作系统推送锁争用而阻塞 3-5 秒。严重影响多会话时 CLI 的响应能力。  
**状态：** 开放 | 报告时间：2026-12-11

---

**[#5675](https://github.com/github/copilot-cli/issues/5675)** — 大静态上下文导致自动压缩频繁抖动  
*2 条评论, 0 个 👍*  
**重要性：** v1.0.86 到 v1.0.108 之间的回归问题，当系统提示和工具定义消耗大部分上下文阈值时导致过度压缩循环，影响具有大型工具目录的 SDK 嵌入使用者。  
**状态：** 已关闭 | 报告时间：2026-12-04

---

### 🟡 功能请求

**[#2627](https://github.com/github/copilot-cli/issues/2627)** — 可配置的 System Prompt 以减少固定令牌开销  
*7 条评论, 27 个 👍*  
**重要性：** 当前系统提示在会话开始时消耗约 20,500 个令牌（约占 200K 上下文窗口的 10%），加上工具使用指南约 8,500 个令牌。用户希望精简不需要的指令以最大化可用上下文。  
**状态：** 开放 | 报告时间：2026-04-10

---

**[#2378](https://github.com/github/copilot-cli/issues/2378)** — 取消排队消息而不停止当前操作  
*2 条评论, 8 个 👍*  
**重要性：** 用户希望在活跃操作期间取消排队的消息而不中止正在进行的任务。当前情况下，操作完成或取消时所有排队的消息都会丢失。  
**状态：** 开放 | 报告时间：2026-03-28

---

**[#5738](https://github.com/github/copilot-cli/issues/5738)** — 从会话列表中隐藏工作树、分支和技术会话  
*0 条评论, 0 个 👍*  
**重要性：** 会话列表被工作树会话、分支和自动生成的会话弄得杂乱无章。用户希望有过滤选项来聚焦有意义的会话。  
**状态：** 开放 | 报告时间：2026-12-11

---

### 🟢 其他值得关注的 issue

**[#5664](https://github.com/github/copilot-cli/issues/5664)** — Opus 5.5 叙述块显示为推理过程，隐藏最终答案  
*3 条评论, 3 个 👍*  
**重要性：** Agent 报告完成但用户什么都看不到。当被询问时，它为"渲染失败"道歉并重新发送。表明存在影响可见响应的模型输出解析缺陷。  
**状态：** 开放 | 报告时间：2026-12-03

---

**[#5735](https://github.com/github/copilot-cli/issues/5735)** — 回复重放后会话恢复卡住并报 HTTP 400  
*0 条评论, 0 个 👍*  
**重要性：** 当 Responses WebSocket 拒绝重放的 item ID 时，CLI 会重试但不包含它们。但 `type: program` 的 item 保留了必需的 `id`，导致模型端点拒绝请求并返回 400 错误。会话变得无法恢复。  
**状态：** 开放 | 报告时间：2026-12-11

---

**[#5736](https://github.com/github/copilot-cli/issues/5736)** — Edit 工具 schema 不匹配：拒绝不带 `old_str`/`new_str` 的调用  
*0 条评论, 0 个 👍*  
**重要性：** `edit` 工具在 JSON schema 中仅将 `path` 标记为必需，但处理器会拒绝任何省略 `old_str` 或 `new_str` 的调用。遵循 schema 的模型会产生被拒绝的调用，造成不可预测的行为。  
**状态：** 开放 | 报告时间：2026-12-11

---

## 4. 关键 PR 进展

**过去 24 小时内没有 PR 被合并或新建。**

发布周期专注于内部稳定化，进行了快速补丁发布（v1.0.125-2 至 v1.0.125-5），但本期间没有记录到外部贡献。

---

## 5. 功能请求趋势

基于对所有开放 issue 和讨论的分析，社区最需求的功能方向为：

| 类别 | 趋势 | 证据 |
|------|------|------|
| **会话管理** | 用户希望精细控制会话——过滤工作树/分支、取消排队消息、改善会话路径规范化 | [#2378](https://github.com/github/copilot-cli/issues/2378), [#5738](https://github.com/github/copilot-cli/issues/5738), [#5737](https://github.com/github/copilot-cli/issues/5737) |
| **上下文优化** | 可配置的系统提示和工具定义以回收令牌预算 | [#2627](https://github.com/github/copilot-cli/issues/2627) |
| **MCP 可靠性** | OAuth 令牌缓存、会话令牌过期恢复、无头认证支持 | [#4695](https://github.com/github/copilot-cli/issues/4695), [#5636](https://github.com/github/copilot-cli/issues/5636), [#3039](https://github.com/github/copilot-cli/issues/3039) |
| **平台打磨** | Windows 路径处理、Unicode 配置文件支持、pwsh.exe 启动可靠性 | [#5737](https://github.com/github/copilot-cli/issues/5737), [#5724](https://github.com/github/copilot-cli/issues/5724), [#5603](https://github.com/github/copilot-cli/issues/5603) |
| **模型集成** | 更佳的缓存遥测可见性、会话恢复可靠性、输出渲染保真度 | [#5161](https://github.com/github/copilot-cli/issues/5161), [#5735](https://github.com/github/copilot-cli/issues/5735), [#5664](https://github.com/github/copilot-cli/issues/5664) |
| **工具 schema 一致性** | 工具 schema 应准确反映处理器需求 | [#5736](https://github.com/github/copilot-cli/issues/5736) |

---

## 6. 开发者痛点

### 🔴 主要挫折（高频/高影响）

1. **Microsoft Entra 认证失败**
   - macOS 用户无法在 Entra 登录窗口中输入文字（[#5611](https://github.com/github/copilot-cli/issues/5611)）
   - Windows WorkIQ 插件登录挂起（[#5717](https://github.com/github/copilot-cli/issues/5717)）
   - 无头 OAuth 会话等待浏览器时超时（[#3039](https://github.com/github/copilot-cli/issues/3039)）

2. **MCP OAuth 令牌管理**
   - 令牌在会话间不能可靠缓存（[#4695](https://github.com/github/copilot-cli/issues/4695)）
   - 访问令牌过期时连接断开（[#5636](https://github.com/github/copilot-cli/issues/5636)）
   - OAuth initialize 请求中缺少 User-Agent 头（[#4681](https://github.com/github/copilot-cli/issues/4681)）

3. **Windows 平台稳定性**
   - tgrep 导致每分钟 30 次进程创建/退出（[#5734](https://github.com/github/copilot-cli/issues/5734)）
   - 20 秒后 pwsh.exe 报 os error 1223 失败（[#5724](https://github.com/github/copilot-cli/issues/5724)）
   - Unicode 配置路径破坏 Browser Use 激活（[#5603](https://github.com/github/copilot-cli/issues/5603)）
   - 扩展长度路径显示不一致（[#5737](https://github.com/github/copilot-cli/issues/5737)）

4. **上下文与会话管理**
   - 自动压缩回归导致频繁抖动（[#5675](https://github.com/github/copilot-cli/issues/5675)）
   - 回复重放后会话恢复卡住报 HTTP 400（[#5735](https://github.com/github/copilot-cli/issues/5735)）
   - 无法取消排队消息而不中止操作（[#2378](https://github.com/github/copilot-cli/issues/2378)）

5. **工具与模型输出问题**
   - Edit 工具 schema 不匹配导致调用被拒绝（[#5736](https://github.com/github/copilot-cli/issues/5736)）
   - Opus 5.5 叙述隐藏最终答案（[#5664](https://github.com/github/copilot-cli/issues/5664)）
   - Gemini 缓存遥测显示不明原因未命中（[#5161](https://github.com/github/copilot-cli/issues/5161)）

---

## 统计摘要

| 指标 | 数量 |
|------|------|
| 开放 issue 总数 | 35 |
| 24 小时内更新的 issue | 20+ |
| 24 小时内发布的版本 | 4 |
| 24 小时内合并的 PR | 0 |
| 评论最多的 issue | #5611（14 条评论） |
| 最多点赞的功能请求 | #2627（27 个 👍） |

---

*本动态基于 [github.com/github/copilot-cli](https://github.com/github/copilot-cli) 于 2026-12-11 生成*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate an English technical report/digest into Simplified Chinese. I need to:

1. Translate the entire content into natural, technical Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, etc.)
3. Keep URLs, numbers, version tags, file paths, etc. as-is
4. Use natural Chinese technical register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section carefully.

Let me work through this systematically:

**Title:** "OpenCode Community Digest — 2026-12-11"
→ "OpenCode 社区速报 — 2026-12-11"

Let me translate each section now.

---

## 1. 今日要闻

No new releases shipped in the last 24 hours, but the community delivered a significant batch of merged PRs: a major `ai-rs` feature wave landed (OpenAI Responses, image/video generation, bundled catalog, and modality compaction), and several contributor PRs closed long-standing sidebar, shell, and session bugs. On the issue side, a contentious UX proposal to group the session sidebar by project accumulated 30 comments, while two cross-platform regressions — a silent `serve --service` exit on macOS and a `blob_catalog` migration failure on Linux — drew fresh attention.


→ 过去 24 小时内无新版本发布，但社区完成了大量 PR 合入工作：一波重要的 `ai-rs` 功能集中上线（OpenAI Responses、图片/视频生成、捆绑式 catalog 和模态压缩），同时多个贡献者 PR 修复了侧边栏、Shell 和会话相关的长期 bug。Issue 方面，一项关于按项目分组会话侧边栏的 UX 提案引发了激烈讨论，共积累 30 条评论；此外两个跨平台回归问题——macOS 上 `serve --service` 静默退出和 Linux 上 `blob_catalog` 迁移失败——也获得了新的关注。

## 2. 发布动态

→ 过去 24 小时内无新版本发布。当前最新稳定版仍为 **v2.5.1**（回归报告中出现的版本还包括 v2.4.5、v2.4.6 和 v2.5.0）。

## 3. 热门 Issue

The most-discussed issue this period is a proposal to reorganize the session sidebar by grouping projects together with named sessions and distinct visual indicators, which has sparked considerable debate about grouping behavior. An ACP streaming issue appears to be another significant topic, though the details are cut off. 看起来 Google 登录功能在 2.4.0 版本后完全失效了，这对需要 GCP 计费或 OAuth 集成的用户影响很大。同时还有个会话恢复的问题，用 `-c` 参数启动时会因为虚拟会话 ID 导致的内部服务器错误而崩溃。另外 NUL 字节的处理也有问题——某些 AI 提供商拒绝包含这些字符的请求，导致会话直接中断。 I'm tracking several more critical issues: a background shell process gets stuck in a running state indefinitely after the original process terminates, and there's a mysterious crash with no error output across multiple versions on macOS that's making debugging nearly impossible. There's also a need to establish proper event streaming for the background shell's state transitions instead of relying on ad-hoc polling. 两个主要问题浮现出来：Windows 上升级到 2.5.1 后会话密钥全部丢失，以及对于多跳 AI 路由器场景下零数据保留标志的合规性存在担忧——这些路由器可能会忽视 ZDR 设置，需要提供商提供更强的透明度保障。

现在看 PR 进展，最近 24 小时内合并了几个关键修复，包括 OAuth 回调处理、Shell 会话状态管理和 MCP 资源目录的相关改进。

还有一个 UI 修复解决了切换标签页时的滚动跳变问题，以及依赖版本更新确保 CI 的安全检查通过。

同时在 CLI 中引入了统一的子代理选择器界面，重新设计了原生 TUI 的编排抽屉以支持多子代理会话。

接下来是对 Rust 代码库的进一步重构工作——完成了 `ai-rs` 包的性能审计，推广了内置 provider 的不可失败构造函数，并对合并后的 provider 进行了全面的样式和性能审查。

现在看到的是新增了对 OpenAI Responses API 的完整支持，包括 HTTP 和 WebSocket 两种方式，同时还集成了图片和视频生成能力，涵盖内联、流式和任务队列等多种模式。

接下来还有文档和示例的补充工作，涵盖 Rust 示例代码、API 文档、特性矩阵验证以及发布流程自动化。最后还有一些正在审查中的功能提案，包括脚本插件的 TypeScript 支持和会话媒体索引功能。

现在看几个重要的修复：一个解决了令牌突发到达时速率计算异常的问题，另一个处理了侧边栏分组切换时的滚动位置问题，还有一个是让活动指示器只显示在繁忙的子代理行上而不是所有行。 There's also a fix for the catalog initialization problem in one-shot mode, plus work on graceful TLS handshake fallbacks when post-quantum algorithms get blocked on certain networks. Looking at the feature requests, the sidebar and session UX improvements are getting the most traction with issues around project grouping and scroll stability, followed by ACP and IPC extensibility work for lifecycle events and streaming reliability.

The review panel enhancements are moderately requested, along with provider abstraction needs around zero-data retention enforcement and per-assistant slots. The plugin and script ecosystem is showing growth momentum with TypeScript support and media indexing features emerging. I'm also tracking several developer pain points, starting with shell lifecycle management—background shells not terminating properly and other stability issues that keep surfacing.

Beyond that, there are sidebar regressions that keep reappearing on collapse and close operations, daemon reliability problems across platforms causing silent failures and migration issues, inconsistent handling of environment variables in the CLI, and token rate inflation that makes the footer display wildly inaccurate numbers.

There are also platform-specific OAuth complications on macOS affecting MCP authentication, Google sign-in, and Chrome profile imports. The report closes with attribution and a note that it's generated from GitHub data for the anomalyco/opencode repository.
</think>


OpenCode 社区速报 — 2026-12-11

---

## 1. 今日要闻

过去 24 小时内无新版本发布，但社区完成了大量 PR 合入工作：一波重要的 `ai-rs` 功能集中上线（OpenAI Responses、图片/视频生成、捆绑式 catalog 和模态压缩），同时多个贡献者 PR 修复了侧边栏、Shell 和会话相关的长期 bug。Issue 方面，一项关于按项目分组会话侧边栏的 UX 提案引发了激烈讨论，共积累 30 条评论；此外两个跨平台回归问题——macOS 上 `serve --service` 静默退出和 Linux 上 `blob_catalog` 迁移失败——也获得了新的关注。

---

## 2. 发布动态

过去 24 小时内无新版本发布。当前最新稳定版仍为 **v2.5.1**（回归报告中出现的版本还包括 v2.4.5、v2.4.6 和 v2.5.0）。

---

## 3. 热门 Issue

| # | 标题 | 为何重要 | 社区反馈 |
|---|-------|----------|---------|
| [#55446](https://github.com/anomalyco/opencode/issues/55446) | **按项目分组侧边栏会话** | 提议将扁平的最近会话列表改为按项目分组，每组带有命名会话和独立图标/颜色，与 Codex Projects 视图保持一致。该提案以 30 条评论成为本周期讨论最活跃的 issue，表明社区对侧边栏可发现性有强烈诉求。 | 23 👍；分组语义引发热议 |
| [#53914](https://github.com/anomalyco/opencode/issues/53914) | **ACP 在后续执行周期结束前提前终止流** | 当注册的长时命令提交多个 OpenCode 执行周期时，ACP 会过早终止流。这会导致 Zed 等依赖完整周期完成的 ACP 客户端出现问题。 | 13 条评论；已标记 `[reproduced]` |
| [#48820](https://github.com/anomalyco/opencode/issues/48820) | **Question 提示词统一评论功能** | 为 Question 类型的消息提供与普通消息一致的评论体验。 | 8 条评论；`[type/feature]` |
| [#65790](https://github.com/anomalyco/opencode/issues/65790) | **macOS 上 Google Cloud 登录被拒绝** | 升级到 2.4.0 后，内置浏览器拒绝 Google 登录，Chrome 配置导入完全失败。影响依赖 GCP 计费或 OAuth 集成的用户。 | 8 条评论；`[type/bug]` 已在 macOS 上确认 |
| [#34144](https://github.com/anomalyco/opencode/issues/34144) | **`--continue` 标志导致会话 ID 中出现字面量 `'dummy'` 占位符** | 使用 `-c` 启动时会抛出"服务器内部错误"，日志中显示字面量 `'dummy'` 会话 ID 占位符，导致 `--continue` 无法使用。已在 v21 / macOS arm64 上复现。 | 7 条评论；已 `[reproduced]`；提供了日志证据 |
| [#46268](https://github.com/anomalyco/opencode/issues/46268) | **TUI API 中每个助手消息的页脚插槽** | 请求在每个助手消息行提供独立的页脚区域，用于渲染可自定义的操作和状态信息。 | 7 条评论；`[type/feature]` |
| [#58354](https://github.com/anomalyco/opencode/issues/58354) | **Shell 工具输出中的 NUL 字节导致会话崩溃** | Venice AI 等提供商拒绝包含 NUL 字节的请求（HTTP 400），导致会话中断。Shell 工具在转发前未对输出进行清理。 | 7 条评论；已 `[reproduced]`；影响 OpenAI 兼容端点 |
| [#56804](https://github.com/anomalyco/opencode/issues/56804) | **后台 Shell 进程结束后持续卡住** | 已终止的后台 Shell 状态始终显示 `status: running`；UI 显示"1 running"超过 7 小时，停止操作无效，所有 API 都无法清除。 | 6 条评论；daemon 生命周期 bug |
| [#69416](https://github.com/anomalyco/opencode/issues/69416) | **`serve --service` 静默退出——无关闭日志或崩溃报告** | 在 v2.4.5/2.4.6/2.5.0 的 macOS 上出现四次；进程无任何诊断输出即退出，根因分析无从下手。 | 6 条评论；`[type/bug, status/repro-simulated]` |
| [#67491](https://github.com/anomalyco/opencode/issues/67491) | **ACP：为后台 Shell 发送结构化生命周期/完成更新** | 请求后台 Shell 状态转换（启动、进行中、完成、失败）的标准化事件流，替代临时轮询方案。 | 5 条评论；`[type/feature, area/ide-acp]` |
| [#69729](https://github.com/anomalyco/opencode/issues/69729) | **Windows 上从 v1 升级到 v2.5.1 后会话密钥丢失** | 从 v1 升级到 v2.5.1 后丢失之前保存的会话 ID/密钥，依赖程序化会话恢复的工作流因此中断。 | 4 条评论；`[type/bug, area/sessions-storage]` on Windows |
| [#69972](https://github.com/anomalyco/opencode/issues/69972) | **OpenCode Go：多跳 AI 路由器的 ZDR 执行透明度** | 源自 Dragos 2026 年 11 月金丝雀令牌报告的关切：多跳 AI 路由器和推理市场可以忽略 Zero-Data-Retention 标志。请求提供商透明度及 Go 客户端的端到端 ZDR 执行保障。 | 4 条评论；`[type/feature, area/providers]` |

---

## 4. 重要 PR 进展

### 已合并（过去 24 小时）

| PR | 标题 | 重要性 |
|----|-------|--------|
| [#65818](https://github.com/anomalyco/opencode/pull/65818) | **fix(core)：在重放错误后允许有效的 MCP OAuth 回调** | 修复了因重放了错误而导致后续有效回调被拒绝的 OAuth 流程。关闭 [#64846](https://github.com/anomalyco/opencode/issues/64846)。 |
| [#59375](https://github.com/anomalyco/opencode/pull/59375) | **fix(core)：按连接缓存 MCP 资源目录** | 避免每个 catalog 读取重复发起 `resources/list` 和 `resources/templates/list` 请求，减少不必要的 MCP 服务器负载。关闭 [#52852](https://github.com/anomalyco/opencode/issues/52852)。 |
| [#69987](https://github.com/anomalyco/opencode/pull/69987) | **fix(cli-rs)：恢复会话滚动时避免幻影底部偏移** | 修复切换回原生 TUI 中的标签页时出现的 off-by-one 滚动偏移。 |
| [#69984](https://github.com/anomalyco/opencode/pull/69984) | **chore(cli-rs)：更新 Cargo.lock 中被 yank 的 serde 1.0.229** | 在 yanked 版本导致 `check:advisories` 阻塞后恢复 CI 合规性。 |
| [#69960](https://github.com/anomalyco/opencode/pull/69960) | **feat(cli-rs)：统一子代理选择器和子会话样式** | 重构原生 TUI 的编排抽屉以支持多子代理会话，替代原来拥挤的五行家族视图。 |
| [#69983](https://github.com/anomalyco/opencode/pull/69983) | **refactor(ai-rs)：完成样式与性能审计** | 作为 [#69983](https://github.com/anomalyco/opencode/pull/69983) 的后续，完成 `packages/ai-rs` 剩余的样式和性能审计项目。 |
| [#69973](https://github.com/anomalyco/opencode/pull/69973) | **refactor(ai-rs)：使用不可失败的内置 provider 构造器** | 为内置 provider 引入全 crate 范围的不可失败构造器，完成了横跨六个模态 PR 的重构系列。 |
| [#69971](https://github.com/anomalyco/opencode/pull/69971) | **refactor(ai-rs)：对合并后的 provider 应用样式与性能审计** | 将 `style-audit.md` 第 3 节中所有剩余样式发现应用于六个合并的 provider/模态 PR，不改变 API。 |
| [#69957](https://github.com/anomalyco/opencode/pull/69957) | **feat(ai-rs)：新增 OpenAI Responses（HTTP + WebSocket）、压缩与捆绑式 catalog** | 重要功能：实现了 OpenAI Responses API（支持 HTTP 和 WebSocket 两种模式）、catalog 压缩，并内置了一个捆绑式 provider catalog。 |
| [#69947](https://github.com/anomalyco/opencode/pull/69947) | **feat(ai-rs)：新增图片和视频生成（内联、流式及任务队列）** | 在 `ai-rs` 模态层扩展了完整的图片/视频生成能力，包括内联、流式和任务队列三种模式。 |
| [#69977](https://github.com/anomalyco/opencode/pull/69977) | **docs(ai-rs)：补充示例、rustdoc、特性矩阵验证与发布流程** | 为 Rust 移植版（`opencode-ai`）完成了文档、可用示例、CI 特性矩阵覆盖和发布工作流。 |

### 开放审查中

| PR | 标题 | 重要性 |
|----|-------|--------|
| [#69968](https://github.com/anomalyco/opencode/pull/69968) | **feat(cli-rs)：在脚本插件中支持 TypeScript** | 基于 psychoscript 0.6.0 运行时（O-255 PR 1b），将 TypeScript 作为脚本插件的一等公民语言。 |
| [#69730](https://github.com/anomalyco/opencode/pull/69730) | **feat(core)：为会话展示的媒体建立索引** | 在服务端维护会话中引用的图片、视频和音频列表，支持更丰富的媒体浏览（关联 [#69354](https://github.com/anomalyco/opencode/issues/69354)）。 |
| [#64318](https://github.com/anomalyco/opencode/pull/64318) | **fix(session)：修复令牌突发到达时 tok/s 数值飙升** | 修复某些 provider 在首个输出事件之前就生成令牌时导致的 tok/s 虚高问题（由 [#63321](https://github.com/anomalyco/opencode/pull/63321) 引入）。关闭 [#64308](https://github.com/anomalyco/opencode/issues/64308)。 |
| [#69985](https://github.com/anomalyco/opencode/pull/69985) | **fix(app)：在侧边栏分组变化时保持自定义滚动位置** | 修复关闭标签页或更改分组区域时 Customize 侧边栏滚动跳顶的回归。关闭 [#69923](https://github.com/anomalyco/opencode/issues/69923)。 |
| [#69978](https://github.com/anomalyco/opencode/pull/69978) | **fix(app)：仅在忙碌的子代理行显示侧边栏活动指示器** | 修复一个子代理忙碌时导致所有兄弟子代理行都显示活动指示器的 UI bug。关闭 [#69976](https://github.com/anomalyco/opencode/issues/69976)。 |
| [#69951](https://github.com/anomalyco/opencode/pull/69951) | **fix(cli)：一次性读取时使用 catalog 就绪状态** | 在 catalog 操作上声明就绪状态，使 `opencode api` 可以等待 catalog 初始化，而非依赖任意延迟。关闭 [#66777](https://github.com/anomalyco/opencode/issues/66777)、[#63221](https://github.com/anomalyco/opencode/issues/63221)、[#63331](https://github.com/anomalyco/opencode/issues/63331)。 |
| [#64572](https://github.com/anomalyco/opencode/pull/64572) | **fix(core)：在丢弃后量子算法的网络上回退到经典 TLS 握手** | 处理含后量子密钥共享的大型 TLS ClientHello（约 1500 字节）在俄罗斯（Rostelecom）和土耳其 ISP 上静默失败的问题，优雅地回退到经典握手。 |

---

## 5. 功能需求趋势

汇总所有开放 Issue 和 PR 的数据，以下功能方向代表了社区的主要诉求：

| 主题 | 代表性 Issue | 热度 |
|------|-------------|------|
| **侧边栏与会话 UX** | 按项目分组会话（[#55446](https://github.com/anomalyco/opencode/issues/55446)）、展示后台任务状态（[#69129](https://github.com/anomalyco/opencode/issues/69129)）、Customize 模式滚动稳定性（[#69923](https://github.com/anomalyco/opencode/issues/69923)） | 高 |
| **ACP / IPC 扩展性** | 后台 Shell 结构化生命周期事件（[#67491](https://github.com/anomalyco/opencode/issues/67491)）、ACP 流正确性（[#53914](https://github.com/anomalyco/opencode/issues/53914)） | 高 |
| **Review 面板增强** | 在会话的 Review 面板内切换仓库（[#69979](https://github.com/anomalyco/opencode/issues/69979)）、会话轮次范围和检查点 diff（[#69980](https://github.com/anomalyco/opencode/issues/69980)）、可展开的提示词输入框（[#69954](https://github.com/anomalyco/opencode/issues/69954)） | 中 |
| **Provider 与模型抽象** | ZDR 执行透明度（[#69972](https://github.com/anomalyco/opencode/issues/69972)）、TUI 中的每助手页脚插槽（[#46268](https://github.com/anomalyco/opencode/issues/46268)）、统一按问题/全局评论（[#48820](https://github.com/anomalyco/opencode/issues/48820)） | 中 |
| **插件与脚本生态** | 脚本插件支持 TypeScript（[#69968](https://github.com/anomalyco/opencode/pull/69968) 已合并）、媒体索引（[#69730](https://github.com/anomalyco/opencode/pull/69730) 开放） | 增长中 |

---

## 6. 开发者痛点

以下反复出现的困扰在多个 issue 和 PR 中被提及：

1. **Shell 生命周期管理** — 后台 Shell 无法终止（[#56804](https://github.com/anomalyco/opencode/issues/56804)）、NUL 字节导致会话崩溃（[#58354](https://github.com/anomalyco/opencode/issues/58354)）、ACP 流在命令中途中断（[#53914](https://github.com/anomalyco/opencode/issues/53914)），表明 Shell 执行层是持续的稳定性隐患来源。

2. **侧边栏关闭/折叠时的回归** — 24 小时内报告或修复了三个独立 bug：关闭标签页时滚动跳顶（[#69923](https://github.com/anomalyco/opencode/issues/69923) / [#69985](https://github.com/anomalyco/opencode/pull/69985)）、空闲的子代理行错误显示活动指示器（[#69976](https://github.com/anomalyco/opencode/issues/69976) / [#69978](https://github.com/anomalyco/opencode/pull/69978)），以及子代理行未独立更新状态。

3. **跨平台 Daemon 可靠性** — macOS 上的静默退出无崩溃日志（[#69416](https://github.com/anomalyco/opencode/issues/69416)）和 Linux 上 `blob_catalog` 迁移失败且伴随异常的 `node:fs` 行为（[#69969](https://github.com/anomalyco/opencode/issues/69969)），使得生产部署脆弱不堪。

4. **CLI 环境变量不一致** — `OPENCODE_EXPERIMENTAL_DISABLE_FILEWATCHER` 被忽略，而另外两个同类标志却生效（[#69909](https://github.com/anomalyco/opencode/issues/69909)），导致 CI 工作流无意中启用了文件监听器。

5. **tok/s 数值虚高** — 页脚显示 Claude 思考步骤的 tok/s 值严重膨胀（10,000+ tok/s）（[#69981](https://github.com/anomalyco/opencode/issues/69981)），加之突发令牌到达导致数值飙升（[#64318](https://github.com/anomalyco/opencode/pull/64318)），损害了性能遥测数据的可信度。

6. **平台特有的 OAuth 怪癖** — Safari/macOS 上因重放错误导致的 MCP OAuth 失败（[#64846](https://github.com/anomalyco/opencode/issues/64846) / [#65818](https://github.com/anomalyco/opencode/pull/65818) 已合并）、2.4.0 macOS 上 Google 登录失效（[#65790](https://github.com/anomalyco/opencode/issues/65790)）和 Chrome 配置导入失败，共同构成了 macOS 认证问题集群。

---

*本速报数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode) GitHub 仓库，统计窗口为 2026-12-11 最近 24 小时。Issue 和 PR 数量均反映该窗口内的活动。*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure exactly
2. Keep all URLs, code spans, numbers, dates, version tags, usernames, repository slugs, file paths, issue/PR references as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation with no preamble or explanation
5. No markdown fences around the output

Let me go through section by section:

**Title & Date:**
Pi Community Digest — 2026-12-11

**Today's Highlights:**
- v1.9.1 ships Radius memberships - extend to Inference, new paid offering
- Model naming in system prompt - adds model section tracking switches, fixes Qwen4 35B A3B skipping
- Community grappling with cross-platform performance issues

**Releases:**
- v1.9.1 (2026-12-10) with two changes

**Hot Issues table:**
Need to translate descriptions while keeping all identifiers

**Key PR Progress:**
Translate summaries and status descriptions

**Hot Discussions:**
Translate titles and summaries

**Feature Request Trends:**
Translate themes and descriptions

**Developer Pain Points:**
Translate all 8 points

Let me do the translation now in natural technical Chinese:

---

# Pi 社区摘要 — 2026-12-11

## 今日要闻

Pi v1.9.1 正式推出 **Radius 会员服务**，将平台能力延伸至推理（Inference）领域，并新增 system prompt 中的 `model` 字段，在模型切换时自动同步，解决了 Qwen4 35B A3B 等模型的跳过行为问题。社区近期仍持续关注跨平台性能问题——Windows 支持、Mac CPU 占用飙升、以及 TUI 渲染优化成为热点话题。

---

## 版本更新

### v1.9.1 (2026-12-10)


新增 Radius 会员集成，提供付费推理服务。同时在 system prompt 中添加模型标识字段，确保模型切换时上下文一致性。

---

## 热门 Issue

| # | 标题 | 作者 | 评论数 | 影响说明 |
|---|------|------|--------|-----------|
| **#7547** | **[Windows] 如何在 Windows 上使用 Pi？** | petrroll | 103 | 讨论最活跃——旨在整合碎片化的 Windows 支持路径，明确核心功能与扩展方案的优先级 |
| **#7730** | **[bug] Mac OS 长会话下 CPU 占用过高** | gterzian | 31 | 会话时长触发 50–110% CPU 波动和 600–800 MB 内存增长；可能与上下文大小增长有关 |
| **#9549** | **[fullscreen] 大型对话记录每帧重新渲染** | EdgewalkerBlue | 22 | 单核饱和问题；全屏模式下每次窗口调整都重新输出整个对话记录 |
| **#8810** | **扩展注册的 provider 忽略 defaultProvider** | rosingrind | 14 | 新建会话时偶发性回退到错误 provider 的默认模型，而非配置的默认选项 |
| **#10287** | **`getContextUsage()` 在网络错误重试后高估上下文** | WodenJay | 10 | WebSocket 失败后 token 计数从 42k 跳到 330k；严重影响上下文管理 |
| **#12367** | **OpenAI 推理项丢失（prefix_mismatch）** | SavingFrame | 8 | Pi 1.6.0+ 中反复出现推理内容丢失；通过会话日志追踪定位 |
| **#10702** | **llama.cpp provider 的 graded reasoning_effort 支持缺失** | lordekeen | 8 | 未加载的 llama.cpp 模型忽略 thinking effort 参数；现已通过 #12992 部分修复 |
| **#5751** | **`pi.sendUserMessage()` 未返回 Promise** | steptian | 5 | 扩展 API 在 print 模式下为即发即忘模式，无法正确处理异步流程 |
| **#12749** | **Windows 上 MCP stdio 服务器进程未被回收** | xanderdefe | 5 | 强制关闭 pi host 后 MCP 进程仍然存活；Windows 上 `killProcessTree` 存在缺陷 |
| **#12547** | **/reload 导致工具列表重排，破坏 prompt 缓存** | jethlo | 3 | 后注册的工

具打乱了 prompt 缓存键；Anthropic 因此产生 `prefix_binding_mismatch` 错误并丢弃 thinking 块 |

> 🔗 https://earendil-works/pi/issues

---

## 关键 PR 进展

| # | 标题 | 作者 | 状态 | 摘要 |
|---|------|------|--------|---------|
| **#13007** | **压缩单用户溢出历史记录** | hawkli-1994 | ✅ 已关闭 | 修复单个超大用户消息导致压缩无边界可总结的问题 |
| **#12969** | **在 system prompt 中标记模型名称** | mitsuhiko | ✅ 已关闭 | 在 `<cwd>` 前添加 `<model>` 字段记录目标模型；已随 v1.9.1 发版 |
| **#12992** | **为 llama.cpp 提供分级 effort 级别选项，保留 thinking** | petrroll | ✅ 已关闭 | 解决 #10702；为休眠/未加载模型添加分级 effort 支持并保留 thinking |
| **#12994** | **通过 enable_thinking 传递 llama.cpp effort 级别** | petrroll | ✅ 已关闭 | #12992 的后续改进；改用 `chat_template_kwargs` 传递 effort 而非顶级字段 |
| **#12991** | **常规模式帧中复用未变更行** | petrroll | ✅ 已关闭 | 解决 #9549 常规模式部分；帧处理现跳过未变更的对话行 |
| **#12959** | **流式 Markdown 增量词法分析** | linchengfu | ✅ 已关闭 | 解决 #6665 重新词法分析问题；避免流式帧触发全文重新解析 |
| **#12982** | **Markdown 流式渲染时仅词法分析变更块** | petrroll | ✅ 已关闭 | #12959 的替代方案；仅重新词法分析最后顶级块，复用已确认 token |
| **#12980** | **在 Windows 上终止 stdio 服务器进程树** | petrroll | ✅ 已关闭 | 解决 #12749；进程退出时正确终止进程组 |
| **#12979** | **在截止时间到达时关闭 StdioTransport** | petrroll | ✅ 已关闭 | 防止继承管道保持打开时进程无法终止 |
| **#12971** | **Pi 各平台文件布局规范** | christianklotz | ✅ 已关闭 | 统一 Mac 应用下 Pi、pi-env 的平台特定路径，对应 `packages/env/docs/paths.md` |
| **#12986** | **在 macOS 上运行完整测试套件** | badlogic | ✅ 已关闭 | CI 现通过 `./test.sh` 在 macOS 执行全部四个测试套件 |
| **#12808** | **models-metadata 扩展示例** | jnorthrup | 🔄 进行中 | 展示 `models_metadata` 工具和 `/models-metadata` 命令的扩展实现 |
| **#11957** | **在 tool_search 中上报已声明的 MCP 工具** | robopipi[bot] | 🔄 进行中 | 修复直接 MCP 工具和早期加载的延迟工具报 "No matching tools found" |
| **#12757** | **统一 /mcp 登录界面以支持 auth.provider 服务器** | acmerfight | 🔄 进行中 | 同步 `/mcp` 扩展与 CLI 对使用 `auth.provider` 的 MCP 服务器（如 Radius）的改动 |

> 🔗 https://earendil-works/pi/pulls

---

## 热门讨论

### 总体反馈

| # | 标题 | 作者 | 👍 | 摘要 |
|---|------|------|-----|------|
| **#12988** | **v1.9.1 反馈：启动时全屏 Radius 推广** | AustinJGreen | 23 | 社区对 Radius 广告的全屏弹窗反应强烈；理解资金需求但认为全屏推广过于激进 |
| **#12999** | **在 Pi 中使用 Gemini 订阅：超越 Ultra 等级的 OAuth 支持** | zc142365 | 1 | 期望 Google OAuth 除 Ultra 外也支持 Pro 等级；当前 4 倍价格差距阻碍了普及 |

> 🔗 https://earendil-works/pi/discussions

---

## 功能需求趋势

基于近期 issue 和讨论的分析，呈现出以下需求方向：

| 方向 | 证据 | 频次 |
|------|------|------|
| **跨平台一致性** | Windows 路径处理（#13004）、stdio 回收（#12749）、Mac CPU（#7730）、全屏重渲染（#9549） | 高 |
| **上下文管理与压缩** | 单用户溢出（#13006）、`getContextUsage()` 精度（#10287）、基于文件的自动裁剪（#12954）、压缩前钩子（#12985） | 高 |
| **Thinking/推理支持** | llama.cpp 分级 effort（#10702, #12992）、Qwen thinking 被钳制（#12996）、推理项丢失（#12367） | 中高 |
| **模型供应商可靠性** | 扩展 provider 默认值（#8810）、RPC 模型时序（#12995）、Google Interactions API 迁移（#12769）、Copilot 模型可见性（#12325） | 中 |
| **启动速度与界面优化** | 模型目录/可用性刷新阻塞 UI（#13000）、/new 重置模型选择（#9592）、升级破坏配置（#12977） | 中 |
| **OAuth 与订阅灵活性** | Google OAuth 等级扩展（#12999）、ChatGPT 代理登录问题（#12973） | 中低 |

---

## 开发者痛点

1. **Windows 是二等公民** — 多项 Windows 专属问题未解决（stdio 回收、路径大小写、启动配置），且缺乏明确的综合指南（#7547，103 条评论）。

2. **TUI 在大规模场景下性能衰退** — 大型对话记录和全屏模式导致帧级重渲染、单核饱和、流式 Markdown 重复词法分析（#9549, #6665）。

3. **边界情况下上下文管理失效** — 网络错误后 `getContextUsage()` 膨胀、单个超大用户消息导致压缩失败、工具列表重排破坏 prompt 缓存（#10287, #13006, #12547）。

4. **扩展 provider 配置脆弱** — 注册的 provider 偶发性忽略 `defaultProvider`/`defaultModel`，后注册的工

具重排 system prompt（#8810, #12547）。

5. **llama.cpp thinking 支持不完整** — 分级 effort 被忽略、未加载模型丢弃 thinking、effort 通过错误字段传递直到近期修复（#10702, #12992, #12994）。

6. **网络缓慢时启动受阻** — 在代理或 TUN 连接环境下，模型目录/可用性刷新阻塞 UI 约 6 秒（#13000）。

7. **升级可能破坏配置** — 从 0.8.x 升级到 1.9.0 时使用本地模型会导致配置丢失（#12977）。

8. **社区对变现策略的抵触** — 启动时全屏 Radius 推广引发大量批评，需要寻找更温和的推广方式（#12988）。

---

*本摘编基于 2026-12-11 的 GitHub 数据生成，来源仓库：[earendil-works/pi](https://github.com/earendil-works/pi)。*</think>



</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the entire Qwen Code Community Digest into Simplified Chinese. Let me go through it carefully and translate it while maintaining the structure, technical accuracy, and natural Chinese technical writing style.

Key things to remember:
- Keep URLs, version numbers, issue/PR references as-is
- Keep project names, usernames, file paths in original form
- Use natural technical Chinese register
- Preserve all formatting: tables, headings, lists, bold, etc.
- No preamble or explanation - just the translation
- No markdown fences around the whole output

Let me translate section by section:

Title: Qwen Code Community Digest — 2026-12-11
→ Qwen Code 社区周刊 — 2026-12-11

Today's Highlights
→ 今日要点

The Qwen Code project released v0.29.9 with critical reliability improvements: Web Shell now monitors disk space across daemon data, workspaces, and temp directories every 30 seconds, while the SDK TypeScript package (v0.1.50) bundles the updated CLI. The community is actively addressing a high-severity deadlock (#19919) where http-bridge ACP channels become permanently quarantined, blocking all new session operations until daemon restart—this has spawned three related PRs in the last 24 hours.
→ Qwen Code 项目发布了 v0.29.9 版本，带来关键可靠性改进：Web Shell 现在每 30 秒监控一次 daemon 数据、工作区和临时目录的磁盘空间，SDK TypeScript 包 (v0.1.50) 捆绑了更新后的 CLI。社区正在积极处理一个高严重性死锁问题 (#19919)：http-bridge ACP 通道被永久隔离，阻止所有新会话操作直至 daemon 重启——过去 24 小时内已由此产生了三个相关 PR。

Releases
→ 版本发布

I'll translate the rest of the document carefully.
</think>


# Qwen Code 社区周刊 — 2026-12-11

## 今日要点

Qwen Code 项目发布了 **v0.29.9** 版本，带来关键可靠性改进：Web Shell 现在每 30 秒监控一次 daemon 数据、工作区和临时目录的磁盘空间，SDK TypeScript 包 (v0.1.50) 捆绑了更新后的 CLI。社区正在积极处理一个**高严重性死锁问题** (#19919)：http-bridge ACP 通道被永久隔离，阻止所有新会话操作直至 daemon 重启——过去 24 小时内已由此产生了三个相关 PR。

---

## 版本发布

| 版本 | 包 | 关键变更 |
|------|-----|---------|
| **v0.29.9** | CLI / Core | Web Shell 磁盘空间监控（30 秒间隔）；会话新增服务器端 `recencyAt` 排序 |
| **v0.29.9** | Desktop | 捆绑 CLI 0.29.9；修复 Hosted Hook 输入在 60 KiB 以上时在 8 MiB 预算内的分块问题 (#19393) |
| **v0.1.50** | SDK TypeScript | 捆绑 CLI 0.29.9 |
| **v0.1.49** | SDK TypeScript | 捆绑 CLI 0.28.8（上一版本） |

> **Desktop v0.29.9 重要修复：** managed-agent 分块修复可防止处理大型 Hosted Hook 输入时的 hook 失败。遇到间歇性 hook 拒绝的用户应升级。

---

## 热门 Issue

**1. [P1 Bug] Main CI failed: Managed Agent gate — no test identified** (#14724)  
   *658 条评论*  
   Managed Agent gate 无法识别待运行测试，导致 CI 持续失败。这会阻止主分支推进，表明测试发现或标记存在根本性问题。Bot 反复标记此问题；高评论数反映出持续的故障排查尝试。  
   🔗 https://github.com/QwenLM/qwen-code/issues/14724

**2. [P1 Bug] Web UI 图片附件导致永久 400 循环** (#19694)  
   *5 条评论*  
   在 `wireApi:"responses"` 下发送的图片附件（作为内部 `{type:"image"}` 部分）会触发永久 400 错误循环，导致会话在未执行 `/clear` 的情况下无法恢复。这是一个**面向用户的数据丢失风险**，影响所有包含图片上传的会话。  
   🔗 https://github.com/QwenLM/qwen-code/issues/19694

**3. [P1 Bug] 跨客户端工作区 slug 不匹配** (#19380)  
   *5 条评论*  
   Qwen Code Desktop (core 0.29.1) 和 VSCode 扩展 (0.29.5) 对同一工作区路径计算出**不同的 project-storage slug**，导致 VSCode 创建的会话在 Desktop 中不可见。破坏了跨编辑器工作流连续性。  
   🔗 https://github.com/QwenLM/qwen-code/issues/19380

**4. [P1 Bug] CI 运行器容器磁盘泄漏** (#18603)  
   *6 条评论*  
   CI 运行器 hz7–hz11 缺少 `qwen-docker-cleanup` 主机服务，导致失败的运行泄漏容器直至根磁盘填满（wenshao 报告 hz9 已达到 100%）。这是**生产事故风险**，需要立即部署主机服务。  
   🔗 https://github.com/QwenLM/qwen-code/issues/18603

**5. [P1 Feature] 1.0 Preview 事件循环内核落地** (#17045)  
   *28 条评论*  
   追踪 v1.0 Preview 事件驱动代理内核逐步落地到 `main` 的进度。这是一个**重大架构迁移**，正在按 surface-by-surface 方式进行，具备回滚能力。进展更新受到社区密切关注。  
   🔗 https://github.com/QwenLM/qwen-code/issues/17045

**6. [P1 Feature] 将 `qwen serve` 迁移到独立包** (#19476)  
   *4 条评论*  
   `qwen serve` daemon 目前位于 CLI 包内，存在 197 个跨模块导入。这个重构为 `packages/serve` (`@qwen-code/serve`) 对长期模块化至关重要，被标记为 1.x 路线图。  
   🔗 https://github.com/QwenLM/qwen-code/issues/19476

**7. [P2 Bug] 桌面通知权限被阻止** (#15109)  
   *5 条评论*  
   Web Shell 的任务通知因 WebView 拒绝了临时 loopback 源的通知权限而无法在 Desktop 上启用。期望桌面通知的用户目前没有解决方案。  
   🔗 https://github.com/QwenLM/qwen-code/issues/15109

**8. [P2 Bug] MCP 工具未到达进程内队友** (#18795)  
   *4 条评论*  
   使用 Team 功能时，进程内队友永远不会收到 MCP 工具——无论是 per-agent `mcpServers` 还是会话级 MCP 服务器都无法到达生成的队友。这**破坏了基于团队的 MCP 集成方案**。  
   🔗 https://github.com/QwenLM/qwen-code/issues/18795

**9. [P2 Performance] 流式输出时降低 Hosted Harness CPU** (#19734)  
   *12 条评论*  
   在密集的流式模型输出下，Hosted Harness 主线程在 4 Turns/s 时饱和。此提案旨在降低流式输出期间的 CPU 消耗，直接影响托管部署的**成本效率和吞吐量**。  
   🔗 https://github.com/QwenLM/qwen-code/issues/19734

**10. [P3 Feature] Oracle Cloud Infrastructure provider preset** (#16332)  
    *13 条评论*  
    社区请求将 OCI Generative AI 添加为内置 provider preset，遵循 Tier 1 流程。讨论表明维护者有意愿；这代表了企业级多云 provider 支持日益增长的需求。  
    🔗 https://github.com/QwenLM/qwen-code/issues/16332

---

## 关键 PR 进展

| PR | 作者 | 类别 | 概要 |
|----|------|------|------|
| **#19967** | wenshao | Bug Fix | 为 http-bridge 通道隔离耗尽可能设置上限并暴露健康状态——直接解决 #19919 死锁问题。已自审。 |
| **#19944** | wenshao | Bug Fix | 为未配对的 http-bridge 通道添加有界的强制结算机制，以从废弃的会话/负载/恢复操作中恢复 (#19919)。 |
| **#19990** | qqqys | Bug Fix | 当 ACP 工具结果请求从未发出时保留中途输入，防止竞态条件期间用户输入丢失。 |
| **#19987** | qqqys | 重构 | 通过简化会话配置查找减少 ACP agent 文件大小，使 agent 恢复到大小限制内。 |
| **#19881** | wenshao | Feature | Web Shell 分屏视图第 2 阶段：灵活多面板网格布局、直接面板创建、侧边栏协调和安全链接分享。 |
| **#19796** | callmeYe | Feature | 为 Web Shell 的 turn rail 添加自动会话时间线章节，支持服务器端章节目录和惰性标题生成。 |
| **#19983** | wenshao | 性能 | 将工作区会话分片到有界的 ACP 子进程，防止 `qwen serve` 单线程瓶颈。 |
| **#19984** | wenshao | 性能 | 为 Git worktree 状态添加 64 条目、2 秒 LRU 缓存，内含 in-flight 单飞控重去重。 |
| **#19955** | wenshao | Feature | 使各个 hook 可寻址和可静音，具备跨重启的稳定标识和执行韧性。 |
| **#19917** | doudouOUC | Feature | 从 Managed store 固定 Hosted Workspace 和用户指令，而非通过 Runtime 读取，提升会话初始化性能。 |

---

## 功能需求趋势

1. **性能与吞吐量优化**：多个提案针对 Hosted Harness 和 managed-agent 组件的 CPU 和延迟降低 (#19734, #19733, #19732)。社区正在优化每个基础设施单位的更高 Turns/s。

2. **多云 Provider 扩展**：对将 Oracle Cloud Infrastructure 添加为 provider preset 的兴趣 (#16332)，表明对现有后端之外更广泛云 LLM 支持的需求。

3. **Web Shell UX 演进**：分屏网格布局 (#19881)、会话时间线章节 (#19796) 和改进的移动端响应 (#19931) 表明对浏览器端界面的强劲投入。

4. **会话与工作区可移植性**：跨客户端会话可见性问题 (#19380) 和会话交接命令 (#13617) 表明对多编辑器工作区无缝连续性的需求。

5. **MCP 集成**：进程内队友 MCP 工具问题 (#18795) 凸显了团队协作工作流中 MCP 采用的空白需要填补。

6. **Hook 系统成熟度**：持续性 per-hook 禁用 (#19955) 和 hooks 管理命令 (#19965) 反映了企业部署定制能力的成熟。

---

## 开发者痛点

| 痛点 | 频率 | 影响 |
|------|------|------|
| **CI 不稳定性** | 高（24 小时内标记了 7+ 个不稳定测试） | 拖慢开发速度；24 小时内提交了多个修复 flaky 测试的 PR (#19985, #19909, #19765) |
| **Managed Agent Gate 失败** | 反复出现 | 阻塞主分支；#14724 有 658 条评论表明持续困境 |
| **跨编辑器会话可见性** | 用户报告 | VSCode 会话在 Desktop 中不可见，破坏了多客户端用户的工作流 |
| **通知权限被拒绝** | Desktop 特定 | 用户无法启用桌面通知，这是基本 UX 期望 |
| **CI 容器磁盘泄漏** | 基础设施 | CI 运行器停机风险；需要主机服务部署 |
| **团队中 MCP 工具缺口** | 功能缺口 | 进程内队友无法访问 MCP 工具，限制了基于团队的自动化 |
| **图片附件 400 循环** | 数据风险 | 会话无法恢复；影响任何使用图片上传的工作流 |
| **ACP 通道死锁** | 严重 | http-bridge 通道永久隔离，需重启 daemon |

---

*周刊数据来源：GitHub • 2026-12-11 • QwenLM/qwen-code*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*