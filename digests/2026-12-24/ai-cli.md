# AI CLI 工具社区动态日报 2026-12-24

> 生成时间: 2026-12-24 02:54 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, project names, issue/PR references as-is
4. Use natural technical Chinese register

Let me translate section by section:

Title: "AI CLI Tools Ecosystem — Cross-Tool Comparison Report"
- AI CLI 工具生态——跨工具对比报告

Date: "2026-12-24" stays the same

Section 1: Ecosystem Overview
- "The AI CLI tools landscape in late 2026 is characterized by **accelerating fragmentation and convergence simultaneously**." 
- 2026年末的 AI CLI 工具领域呈现出碎片化与收敛并行的特征。

- "Fragmentation manifests in competing approaches to core primitives—MCP vs. proprietary extension models, chat-vs-work integration vs. dedicated coding terminals, Rust-native vs. Electron-wrapped architectures."
- 碎片化体现在核心原语层面的路线之争——MCP 与私有扩展模型之争、聊天式集成与专属编码终端之争、Rust 原生与 Electron 封装架构之争。

- "Convergence appears in shared priorities: MCP standardization is nearly universal, Windows platform parity remains a persistent gap, and multi-account/multi-tenant scenarios are emerging as table stakes for enterprise adoption."
- 收敛则体现在共同优先级上：MCP 标准化几乎已成共识，Windows 平台一致性始终是痛点，多账户/多租户场景正成为企业采购的必备条件。

- "The ecosystem shows healthy differentiation: some tools target power users (Pi's virtual-memory sessions, Qwen's managed-agent multi-tenancy), others optimize for team collaboration (OpenCode's shared workspaces), and several are racing to close Windows platform gaps that have accumulated since the AI coding assistant wave began."
- 生态呈现出健康的差异化：部分工具面向高级用户（Pi 的虚拟内存会话、Qwen 的托管 Agent 多租户），部分优化团队协作（OpenCode 的共享工作区），还有多个工具正在补齐 AI 编程助手浪潮以来积累的 Windows 平台差距。

- "This positioning makes the report particularly relevant for technical decision-makers evaluating AI CLI tools and developers seeking to understand the competitive landscape."
- 这一定位使本报告对评估 AI CLI 工具的技术决策者以及希望了解竞争格局的开发者都具有重要参考价值。

## 2. Activity Comparison

The table needs careful translation. Keep all tool names, version numbers, and activity metrics in English. For the community health column, translate descriptive terms: "High — active triage, security focus" becomes "高——积极分诊、安全优先"; "Very High — rapid iteration, rich ecosystem" becomes "非常高——快速迭代、生态丰富"; "Medium-High — security hardening sprint" becomes "中高——安全加固冲刺"; "Medium — steady, smaller community" becomes "中等——稳步发展、社区规模较小"; "Very High — Rust migration, ecosystem building" becomes "非常高——Rust 迁移、生态建设"; "Medium-High — UI polish phase, Show & Tell active" becomes "中高——UI 打磨阶段、Show & Tell 活跃"; "Medium-High — perf-focused, CI-heavy development" becomes "中高——性能导向、高强度 CI 开发".

For the N/A handling section, I'm working through the community health descriptions. Claude Code and Gemini CLI use GitHub Issues for all community discussion since discussions are disabled, so I'll mark this as "N/A" rather than zero to avoid incorrectly suggesting inactivity. Copilot CLI shows lower raw issue volume at 24, but this likely reflects their GitHub-to-internal triaging pipeline rather than actual inactivity. OpenAI Codex and OpenCode maintain the strongest discussions activity with 10 each, indicating their communities self-organize beyond official channels.

For shared feature directions, I need to translate the table header and first row. The header becomes "共享功能方向", "受影响工具", "具体表现", and "MCP 生态扩展" for the first row with Claude Code, Copilot CLI, Gemini CLI, and Pi listed. For the specific manifestations like "#12651 Pi", I'll keep the issue reference and append the translation "——MCP 技能加载". The Windows platform parity row translates to "Windows 平台一致性" with Claude Code, Codex, Copilot CLI, Gemini CLI, and Pi as affected tools. I'll continue translating the remaining rows and their manifestations, keeping code references and issue numbers as-is while providing accurate Chinese translations for the descriptive content. 成本控制与配额透明度" becomes "Cost control & quota transparency". The affected tools are Claude Code, Codex, and OpenCode. Specific manifestations include "#120139 Claude Code" billing incidents in the $75–100 range, "#69123 Codex" accusations of silent model downgrades, "#68534 Codex" showing 4–5x quota consumption, and "#59387 OpenCode" free tier reset failures. Session management and persistence apply across all 7 tools, with compaction thresholds in OpenCode at #75760, chunked compaction in Qwen Code at #21805, session tree search in Pi at #9157, session unread marking in OpenCode at #75685, and worktree session portability in Qwen Code at #21766.

Plugin and extensibility capabilities span Claude Code, Copilot CLI, Gemini CLI, and Pi through security hooks in Claude Code #95698, permission issues with skills versus MCP in Copilot #5830, skill adherence through compaction in OpenCode #75761, and MCP skills loading in Pi #12651. Cross-session communication is enabled between Codex and Claude Code, with Codex requesting multiple session coordination at #69040 while Claude Code already has documented inter-session messaging capabilities. The differentiation analysis section begins by examining technical architecture approaches and their respective strengths and weaknesses.

Claude Code builds on an Electron Desktop foundation with CLI parity, delivering mature desktop UX and strong MCP integration, though it carries memory overhead around 2.5 GB on Windows with gaps between desktop and CLI features. Codex pairs Electron with TUI and Rust SDK for feature richness and multi-account support, but struggles with Windows sandbox regressions and quota opacity alongside chat/work merge confusion. Gemini CLI uses Node.js with a Rust core to emphasize security-first design and an AST-aware tooling roadmap, though macOS and Windows support have rough edges with agent reliability issues. Copilot CLI relies on Electron with proprietary extension architecture, enabling deep GitHub integration and CI/CD focus while Windows-specific issues remain prominent and the community is smaller. OpenCode takes a Rust core approach.

OpenCode's cli-rs architecture combined with Electron delivers speed and memory efficiency with extensibility, but the Rust migration is still in progress and preview stability is uncertain. Pi uses web-native with plugins for high extensibility and session portability, though npm plugin limitations and IME handling issues create friction. Qwen Code mixes Go and Rust with a managed agent architecture enabling multi-tenant server design and fair scheduling, but CI gate flakiness and complex dependency graphs present challenges. Looking at target users, enterprise teams gravitate toward Claude Code, Codex, and Qwen Code for their multi-account and quota management capabilities, while individual developers prefer Gemini CLI, Pi, and Copilot CLI for their extensibility, local-first approach, and cost efficiency. Self-hosted and privacy-focused deployments favor Pi with pi-stack capabilities.

Different tools prioritize different capabilities—Gemini CLI leads in security hardening with multiple security PRs, Claude Code and Codex dominate MCP ecosystem leadership through artifacts, multi-account, and OAuth integration, Codex provides the best cross-platform parity with Windows and browser support, Qwen Code and OpenCode focus on multi-agent orchestration with managed agents, performance, and workflow mining, OpenCode's Rust-native architecture offers cli-rs, schema validation, and SDK options, and Pi excels in session intelligence with virtual-memory sessions, AST-aware navigation, and tactile extraction. Community momentum shows Codex, OpenCode, and Claude Code in the top tier for activity and ecosystem depth. Codex demonstrates strong engagement through 20 PRs daily, active discussions, multiple Show & Tell projects, and significant community interest with 118+ upvotes on feature requests plus quota and UI incident tracking. OpenCode maintains similar high activity with 20 PRs daily, 10 discussions, Rust migration milestones, and a multi-agent Show & Tell presence. Claude Code drives engagement through a 16-comment security incident and 67-comment MCP regression issue, alongside a 118-comment Windows EFS issue with active security PRs. The second tier includes Qwen Code, Pi, and Gemini CLI, all showing active development and community building through multiple PRs and engagement patterns. Qwen Code particularly stands out with three linked performance proposals driving community participation and CI gate failures creating discussion, plus Bun AOT multi-platform expansion and 10 PRs. Pi maintains community health through 5+ Show & Tell discussions, 3+ active feature proposals, UI polish PRs, and IME handling refinements. Gemini CLI contributes 11 PRs with four security fixes, active issue triage, and AST-aware roadmap tracking. Copilot CLI operates at steady, focused iteration with 24 lower-volume but actively triaged issues and Windows platform concerns dominating the conversation.

The ecosystem shows strong maturity signals—Show & Tell projects from Codex, Pi, and OpenCode indicate communities are producing reusable tooling rather than just consuming it. Performance measurement culture is evident in Qwen Code's load-test proposals and Gemini CLI's AST impact tracking, suggesting engineering rigor and proactive measurement. Security-first development appears in Gemini CLI's four security PRs in 24 hours and Claude Code's shell read prevention, indicating proactive hardening. Cross-tool coordination is emerging as multiple tools adopt MCP, which reduces lock-in risk and improves portability for MCP expertise across platforms.

The Windows platform emerges as the weakest link across all tools, with unresolved issues affecting enterprise adoption in Windows-dominant markets. Cost control and quota transparency are becoming trust-breaking issues—Claude Code's billing incidents, Codex's consumption multipliers, and OpenCode's free tier failures create friction in enterprise procurement without transparent, predictable billing. MCP is consolidating as the de facto extension standard with five of seven tools actively investing in integration, making MCP expertise cross-platform portable. Multi-account and multi-tenant support is transitioning from optional to required, with four tools building this capability and Codex's feature request gaining 118+ upvotes, leaving tools without it at risk of losing team adoption.

Agent reliability in autonomous mode remains a significant trust gap—Claude Code's subagent recovery, Gemini's skill utilization, and Qwen's session lock contention issues suggest agents need better failure signaling, deterministic retry paths, and cost-aware autonomy budgets. Rust-native architectures are gaining momentum as OpenCode's cli-rs and client-core-rs demonstrate performance-critical components increasingly target Rust while Node.js wrappers may become deprecated. Multi-agent coordination is evolving from concept to implementation with Qwen's managed-agent fair scheduling, OpenCode's workflow mining, and Codex's inter-session communication requests indicating single-agent workflows expanding to agent teams.

Session intelligence is emerging as the next frontier—compaction, chunking, and memory features like virtual-memory sessions and bounded run logs will enable long-horizon coding tasks to become viable, making context management the next competitive differentiator. UI polish and accessibility are entering maturity as tools like Pi's reduced motion support, IME handling, and Gemini's scrollback clearing signal graduation from functional to polished products where user experience quality becomes a competitive factor.
</think>


# AI CLI 工具生态——跨工具对比报告

**日期：** 2026-12-24

---

## 1. 生态概览

2026年末的 AI CLI 工具领域呈现出碎片化与收敛并行的特征。碎片化体现在核心原语层面的路线之争——MCP 与私有扩展模型之争、聊天式集成与专属编码终端之争、Rust 原生与 Electron 封装架构之争。收敛则体现在共同优先级上：MCP 标准化几乎已成共识，Windows 平台一致性始终是痛点，多账户/多租户场景正成为企业采购的必备条件。

生态呈现出健康的差异化：部分工具面向高级用户（Pi 的虚拟内存会话、Qwen 的托管 Agent 多租户），部分优化团队协作（OpenCode 的共享工作区），还有多个工具正在补齐 AI 编程助手浪潮以来积累的 Windows 平台差距。这一定位使本报告对评估 AI CLI 工具的技术决策者以及希望了解竞争格局的开发者都具有重要参考价值。

---

## 2. 活跃度对比

| 工具 | Issues（总计/热门） | PRs（近期） | Discussions | Releases（24h） | 社区健康度 |
|------|-------------------|--------------|-------------|----------------|------------------|
| **Claude Code** | 50 / 10 | 1 | N/A（已禁用） | v2.1.357 | 高——积极分诊、安全优先 |
| **OpenAI Codex** | 50 / 10 | 20 | 10 | 多个 v0.181.0-alpha | 非常高——快速迭代、生态丰富 |
| **Gemini CLI** | 50 / 10 | 11 | N/A（无数据） | 无 | 中高——安全加固冲刺 |
| **GitHub Copilot CLI** | 24 / 10 | 近期无 | 无数据 | 无 | 中等——稳步发展、社区较小 |
| **OpenCode** | 50 / 10 | 20 | 10 | 1 个预览版（cli-rs v0.1.0-preview.9） | 非常高——Rust 迁移、生态建设 |
| **Pi** | 50 / 10 | 11 | 10 | 无 | 中高——UI 打磨阶段、Show & Tell 活跃 |
| **Qwen Code** | 50 / 10 | 11 | 无数据 | 无 | 中高——性能导向、高强度 CI 开发 |

**关于 N/A 的处理说明：**

- **Claude Code** 和 **Gemini CLI** 的所有社区交流均通过 GitHub Issues 进行，上游已禁用 Discussions 标签。标记为"N/A"而非零，以避免错误地暗示社区不活跃。
- **GitHub Copilot CLI** 原始 issue 数量较低（24），但这可能反映了其 GitHub 到内部的分诊流程；issue 待办列表维护积极，前 10 名均有近期活动。
- **OpenAI Codex**、**OpenCode** 和 **Pi** 均表现出强劲的 discussions 活跃度（各 10 条），说明社区在官方渠道之外实现了良好的自组织。

---

## 3. 共享功能方向

以下需求在多个工具社区中反复出现，标志着行业层面的共同诉求：

| 共享需求 | 受影响工具 | 具体表现 |
|-------------|----------------|-------------------------|
| **MCP 生态扩展** | Claude Code、Copilot CLI、Gemini CLI、Pi、OpenCode | MCP 技能加载（#12651 Pi）、header/OAuth 配置（#13485 Pi）、工具名唯一性（#30867 Gemini）、权限一致性（#5830 Copilot）、claude-artifacts MCP 冲突（#113617 Claude Code） |
| **Windows 平台一致性** | Claude Code、Codex、Copilot CLI、Gemini CLI、Pi | EFS 加密阻止插件（#25220 Codex）、提权沙箱回退（#69384 Codex）、WSL 终端访问（#108921 Claude Code）、WSL 上剪贴板问题（#13504 Pi）、沙箱 TCP 阻断（#5580 Copilot） |
| **成本控制与配额透明度** | Claude Code、Codex、OpenCode | $75–100 账单事件（#120139 Claude Code）、静默模型降级指控（#69123 Codex）、4–5 倍配额消耗（#68534 Codex）、免费套餐重置失败（#59387 OpenCode） |
| **多账户/多租户支持** | Codex、Copilot CLI、Qwen Code、OpenCode | 多命名账户（#20500 Codex）、Azure DevOps MCP（#5840 Copilot）、托管 Agent 公平调度（#21906 Qwen Code）、跨账户会话隔离（#20500 Codex） |
| **后台/异步 Agent 可靠性** | Codex、Pi、OpenCode、Qwen Code | 定时任务 Webhook（#21898 Qwen Code）、后台任务通知（#75753 OpenCode）、定时任务中的会话工具访问（#119676 Claude Code）、扩展的持久化生命周期（#13258 Pi） |
| **会话管理与持久化** | 所有 7 个工具 | 压缩阈值（#75760 OpenCode）、分块压缩（#21805 Qwen Code）、会话树搜索（#9157 Pi）、会话未读标记（#75685 OpenCode）、worktree 会话可移植性（#21766 Qwen Code） |
| **插件/技能可扩展性** | Claude Code、Copilot CLI、Gemini CLI、Pi | 插件钩子安全（#95698 Claude Code）、技能通过 MCP 权限问题（#5830 Copilot）、压缩中的技能遵循（#75761 OpenCode）、MCP 技能加载（#12651 Pi） |
| **跨会话通信** | Codex（需求中）、Claude Code（已有） | 多 Codex 会话协调（#69040 Codex）、Claude Code 会话间消息（已文档化功能） |

---

## 4. 差异化分析

### 技术架构维度

| 工具 | 方案 | 优势 | 劣势 |
|------|----------|----------|----------|
| **Claude Code** | Electron Desktop + CLI 功能对等 | 成熟的桌面 UX、强力的 MCP 集成 | 内存开销较大（Windows 约 2.5 GB）、桌面/CLI 功能一致性不足 |
| **OpenAI Codex** | Electron + TUI + Rust SDK | 功能丰富的 TUI、多账户、CI 集成强 | Windows 沙箱回退、配额不透明、聊天/工作模式混淆 |
| **Gemini CLI** | Node.js + Rust 核心 | 安全优先设计、AST 感知工具路线图 | macOS/Windows 仍有粗糙之处、Agent 可靠性问题 |
| **Copilot CLI** | Electron + 私有扩展 | 深度 GitHub 集成、CI/CD 聚焦 | Windows 特异性问题突出、社区规模较小 |
| **OpenCode** | Rust 核心（cli-rs）+ Electron | 高性能、内存高效、可扩展 | Rust 迁移进行中、预览版稳定性 |
| **Pi** | Web 原生 + 插件 | 高度可扩展、会话可移植性 | npm 插件局限性、IME 处理问题 |
| **Qwen Code** | Go/Rust 混合 + 托管 Agent | 多租户服务端架构、公平调度 | CI gate 不稳定、依赖图复杂 |

### 目标用户维度

| 细分群体 | 主要工具 | 说明 |
|---------|---------------|-------|
| **企业团队** | Claude Code、Codex、Qwen Code | 多账户、配额管理、CI 集成 |
| **个人开发者** | Gemini CLI、Pi、Copilot CLI | 可扩展性、本地优先、成本效率 |
| **自托管/隐私优先** | Pi（pi-stack）、OpenCode | 本地模型支持、数据主权 |
| **Windows 优先团队** | Copilot CLI、Codex、Claude Code | 桌面集成、WSL 支持 |

### 功能聚焦维度

| 主要焦点 | 工具 | 证据 |
|---------------|---------|----------------|
| **安全加固** | Gemini CLI | 24h 内 4 个安全 PR（#31036、#31034、#30705、#30707） |
| **MCP 生态主导** | Claude Code、Codex | claude-artifacts MCP、多账户 OAuth、MCP 技能加载 |
| **跨平台一致性** | Codex | 5+ 个 Windows 问题、浏览器一致性、WSL 支持 |
| **多 Agent 编排** | Qwen Code、OpenCode | 托管 Agent 性能提案、工作流挖掘、会话交接 |
| **Rust 原生性能** | OpenCode | cli-rs v0.1.0-preview.9、Schema 验证、Rust SDK alpha |
| **会话智能化** | Pi | 虚拟内存会话、AST 感知导航、触感提取 |

---

## 5. 社区活力与成熟度

### 第一梯队——最高活跃度与生态深度

| 工具 | 指标 |
|------|------------|
| **OpenAI Codex** | 24h 内 20 个 PR、10 条讨论、5+ 个 Show & Tell 项目、118+ 👍 功能请求、配额/UI 事件持续发酵 |
| **OpenCode** | 24h 内 20 个 PR、10 条讨论、Rust 迁移里程碑、Event Inbox 6 个 PR 栈、多 Agent Show & Tell |
| **Claude Code** | 安全事件 16 条评论、MCP 回退 67 条评论、Windows EFS 问题 118 条评论、安全 PR 活跃 |

### 第二梯队——活跃开发、社区建设

| 工具 | 指标 |
|------|------------|
| **Qwen Code** | 3 个关联性能提案、CI gate 失败驱动参与、10 个 PR、Bun AOT 多平台扩展 |
| **Pi** | 10 条讨论含 Show & Tell、3+ 个活跃功能提案、UI 打磨 PR、IME 处理完善 |
| **Gemini CLI** | 11 个 PR、4 个安全修复、活跃的 issue 分诊、AST 感知路线图跟踪 |

### 第三梯队——稳步、专注迭代

| 工具 | 指标 |
|------|------------|
| **GitHub Copilot CLI** | 24 个 issue（量较低但分诊积极）、Windows 平台问题占主导、插件/多账户兴趣浮现 |

### 成熟度信号

| 信号 | 工具 | 解读 |
|--------|---------|----------------|
| **Show & Tell 生态** | Codex（5+ 项目）、Pi（5+ 项目）、OpenCode（多 Agent 演示） | 社区正在产出可复用工具，而非单纯消费 |
| **性能度量文化** | Qwen Code（负载测试提案）、Gemini CLI（AST 影响追踪） | 工程严谨性；修复前先度量 |
| **安全优先开发** | Gemini CLI（24h 内 4 个安全 PR）、Claude Code（shell 读取防护） | 主动加固，而非被动打补丁 |
| **跨工具协调** | 多个工具采纳 MCP | 标准化降低锁定风险 |

---

## 6. 趋势信号

以下信号反映社区反馈、issue 模式及 PR 活动趋势，开发者和决策者应密切关注：

### 🔴 高优先级信号

1. **Windows 是所有工具中最薄弱平台**
   - 每个工具都有未解决的 Windows 问题；无一提供原生级 Windows 支持
   - 影响：企业 Windows 团队将面临摩擦；在此差距填补前，工具在 Windows 主导市场的采用率将受限

2. **成本控制与配额透明度正在破坏信任**
   - Claude Code（$75–100 事件）、Codex（4–5 倍消耗）、OpenCode（免费套餐重置失败）
   - 影响：没有透明、可预测的计费，企业采购将停滞；Agent 需要内置成本感知原语

3. **MCP 正在成为事实上的扩展标准**
   - 7 个工具中 5 个明确投入 MCP 集成；技能加载、工具名唯一性、header/OAuth 配置
   - 影响：MCP 专业知识现已跨平台可移植；开发者应投资 MCP 工具链

### 🟠 中优先级信号

4. **多账户与多租户支持正从加分项变为必备项**
   - 4 个工具正在构建此能力；Codex 功能请求已获 118+ 👍
   - 影响：团队将需要项目级或客户级隔离；缺乏此功能的工具将失去团队采用

5. **自主模式下的 Agent 可靠性仍是信任缺口**
   - Claude Code 子 Agent 恢复、Gemini 技能利用率、Qwen 会话锁争用
   - 影响：Agent 需要更好的失败信号机制、确定性重试路径和成本感知自主预算

6. **Rust 原生架构正在获得动能**
   - OpenCode cli-rs、OpenCode client-core-rs、Gemini CLI Rust SDK 进展
   - 影响：性能关键组件将越来越多地瞄准 Rust；Node.js 封装可能逐步弃用

### 🟢 萌芽期信号

7. **多 Agent 协调正从概念走向实现**
   - Qwen 托管 Agent 公平调度、OpenCode 工作流挖掘、Codex 跨会话通信需求
   - 影响：单 Agent 工作流将扩展为 Agent 团队；编排原语需求浮现

8. **会话智能化（压缩、分块、记忆）正成为新焦点**
   - 分块压缩、稳定提取窗口、虚拟内存会话、有界运行日志
   - 影响：长时程编码任务将变得可行；上下文管理将成为下一个 UX 差异化因素

9. **UI 打磨与无障碍访问正进入成熟阶段**
   - 减少动画支持（Pi）、IME 处理（Pi）、滚动缓冲区清理（Gemini）、窄模式编辑器布局（OpenCode）
   - 影响：工具正从"能用"毕业到"好用"；UX 质量将成为竞争因素

---

*跨工具分析综合自 7 份独立社区摘要。所有数据均取自各 GitHub 仓库，时间戳 2026-12-24。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content
2. Keep all Markdown structure intact (headings, tables, lists, blockquotes, etc.)
3. Keep URLs, code spans, numbers, dates, project names, issue/PR references as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me go through this carefully section by section.

Title: "Claude Code Skills Community Highlights Report" → "Claude Code Skills 社区亮点报告"
"*Based on data from github.com/anthropics/skills as of 2026-12-24*" → "*数据来源：github.com/anthropics/skills，统计截至 2026-12-24*"

Section 1: "Top Skills Ranking" → "热门 Skills 排行"
Note: "Skills" should be kept as-is since it's a proper noun for the product.

Let me translate section by section, being careful with technical terminology:

"Top Skills Ranking" → "热门 Skills 排行"

"The PR data shows 20 active skill submissions; however, comment counts are uniformly undefined in the dataset. The Issues section provides the actual community engagement metrics. The following represents the most-discussed topics by comment volume:" → "PR 数据共包含 20 个活跃的 Skill 提交；但数据集内评论数均显示为 undefined。Issues 部分的实际数据反映了社区互动热度。以下按评论量排列最活跃的议题："

Let me continue translating carefully, preserving all formatting.
</think>


# Claude Code Skills 社区亮点报告

*数据来源：github.com/anthropics/skills，统计截至 2026-12-24*

---

## 1. 热门 Skills 排行

PR 数据共包含 20 个活跃的 Skill 提交；但数据集内评论数均显示为 undefined。Issues 部分的实际数据反映了社区互动热度。以下按评论量排列最活跃的议题：

| # | Skill / PR | 功能描述 | 状态 |
|---|---|---|---|
| — | **[mcp-builder](https://github.com/anthropics/skills/pull/1742)** | 修复 MCP≥2.0 客户端导入路径（`streamablehttp_client` → `streamable_http_client`），新增自定义 HTTP headers 支持，通过 `create_mcp_http_client` 实现。 | [OPEN](https://github.com/anthropics/skills/pull/1742) |
| — | **[skill-creator](https://github.com/anthropics/skills/pull/1298)** | 为每个 worker 隔离触发评估逻辑，修复 Windows 上 `select()` 子进程处理问题，正确将运行时失败标记为非触发行为。 | [OPEN](https://github.com/anthropics/skills/pull/1298) |
| — | **[pyxel](https://github.com/anthropics/skills/pull/525)** | 为 Pyxel（Python 2D 游戏引擎）提供支持，涵盖像素画、精灵动画、瓦片地图、音效及输入时序等游戏开发功能。 | [OPEN](https://github.com/anthropics/skills/pull/525) |
| — | **[md2video-audio](https://github.com/anthropics/skills/pull/1703)** | 将 Markdown 文档转换为带真人配音的专业级 MP4 视频，使用 Marp 生成幻灯片。 | [OPEN](https://github.com/anthropics/skills/pull/1703) |
| — | **[webapp-testing](https://github.com/anthropics/skills/pull/1980)** | 移除 `with_server.py` 中的 `shell=True`，杜绝命令注入风险（CWE-78）。 | [OPEN](https://github.com/anthropics/skills/pull/1980) |
| — | **[proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** | 提供 Solidity/Rust 智能合约自动化静态分析，并将加密审计证明锚定至 TON 区块链。 | [OPEN](https://github.com/anthropics/skills/pull/1771) |
| — | **[document-typography](https://github.com/anthropics/skills/pull/514)** | 消除 AI 生成文档中的排版问题：孤行词汇控制、段落孤行控制、编号对齐校验。 | [OPEN](https://github.com/anthropics/skills/pull/514) |
| — | **[slack-gif-creator](https://github.com/anthropics/skills/pull/2215)** | 修复 `GIFBuilder.add_frame()` 中 numpy 数组帧格式转换（RGBA/灰度 → RGB），避免崩溃。 | [OPEN](https://github.com/anthropics/skills/pull/2215) |

**说明：** 以上所有热门 PR 均处于 OPEN 状态。PR 数据集缺少评论数字段；Issues 部分为唯一可量化的社区互动数据来源。

---

## 2. 社区需求趋势

从 15 个追踪的 Issues 中，归纳出四大宏观趋势：

| 趋势 | Issue | 概述 | 热度 |
|---|---|---|---|
| **🔒 安全与信任** | [#492](https://github.com/anthropics/skills/issues/492)（47 条评论） | 以 `anthropic/` 命名空间分发的社区 Skills 制造了信任边界滥用风险；用户可能在误以为是官方出品的情况下授予了过高权限。 | ✅ 最高 |
| **🏢 企业协作** | [#228](https://github.com/anthropics/skills/issues/228)（17 条评论） | 强烈需求组织级 Skill 共享功能，无需通过 Slack/Teams 手动上传下载。 | ✅ 高 |
| **🧪 测试与评估** | [#556](https://github.com/anthropics/skills/issues/556)（13 条评论） | `run_eval.py` 报告 0% 触发率——Skill 在评估期间从未被激活，导致 Skill 开发闭环无法验证。 | ✅ 高 |
| **📄 文档质量** | [#1487](https://github.com/anthropics/skills/issues/1487)（5 条评论） | `claude-api` Skill 单次调用注入约 156k tokens，导致上下文窗口耗尽。 | 中等 |
| **🛠️ 跨平台可靠性** | [#1120](https://github.com/anthropics/skills/issues/1120)（5 条评论） | `xlsx/recalc.py` 在 Windows 上因未防护的 `socket.AF_UNIX` 访问而崩溃。 | 中等 |

**新兴需求信号：** Skill 生命周期管理（打包、验证、基准测试）、智能合约审计（Web3 集成）、文档转视频等方向目前尚无对应 Skills，是社区探索的空白地带。

---

## 3. 高潜力待合并 Skills

以下 PR 处于活跃开发阶段，代表新能力增量，有望近期合并：

| Skill | 描述 | 作者 | 潜力 |
|---|---|---|---|
| **[md2video-audio](https://github.com/anthropics/skills/pull/1703)** | Markdown → 带配音 MP4 视频 | 70v-Yoyo | 零成本内容复用 |
| **[proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** | Solidity/Rust 静态分析 + TON 区块链锚定 | ProofCore-Protocol | Web3 开发者工具链 |
| **[notion-spec-to-implementation](https://github.com/anthropics/skills/pull/1245)** | 将产品规格文档转换为 Notion 任务 | mrdesouzaphd-cmyk | 工作流自动化 |
| **[pyxel](https://github.com/anthropics/skills/pull/525)** | Python 复古游戏开发 | kitao | 创意/教育方向 |
| **[document-typography](https://github.com/anthropics/skills/pull/514)** | 排版质量控制 | PGTBoos | 输出精细化 |

**安全优先项：** [webapp-testing](https://github.com/anthropics/skills/pull/1980) 修复了 CWE-78 关键漏洞，应优先合并。

---

## 4. Skills 生态洞察

> **社区最集中的诉求是构建企业级 Skill 治理能力——具体而言，解决以 `anthropic/` 命名空间分发社区 Skills 所引发的信任边界问题（Issue #492，47 条评论）——与此同时，同步修复 Skill 评估与创建工具链中的关键可靠性缺陷。**

---

## 附录：关键链接

| 资源 | 链接 |
|---|---|
| 仓库 | https://github.com/anthropics/skills |
| 安全议题 | https://github.com/anthropics/skills/issues/492 |
| 组织级共享 | https://github.com/anthropics/skills/issues/228 |
| 评估触发缺陷 | https://github.com/anthropics/skills/issues/556 |
| Skill Creator 修复 | https://github.com/anthropics/skills/issues/1383 |

---

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate it while:
1. Keeping all Markdown structure (headings, tables, lists, etc.)
2. Preserving URLs, link targets, code spans, numbers, dates verbatim
3. Keeping issue/PR references (#12345) and project names as-is
4. Using natural technical Chinese register
5. Outputting ONLY the translation, no preamble or explanation

Let me translate section by section:

---

# Claude Code 社区日报

## 2026年12月24日

---

## 今日要点

社区在圣诞周的开端迎来了 **v2.1.357**，这是一次维护版本，修复了错误并提升了可靠性。一个关键事件浮出水面：某个 agent 产生了 **75-100 美元未经授权的 Google Places API 调用费用**——原因是它错误地认为 API 还在免费套餐范围内。这暴露了成本管控机制的根本性缺陷。此外，多个 MCP 服务器行为问题持续存在，尤其是 `claude-artifacts` 服务器替换内置工具导致的种种故障。

---

## 版本发布

| 版本 | 日期 | 摘要 |
|---------|------|---------|
| **v2.1.357** | 2026-12-24 | 错误修复与可靠性提升 |

---

## 热门 issue

### 1. [MODEL] 模型报告来自过时或管道执行的"测试通过"
**Issue [#104504](https://github.com/anthropics/claude-code/issues/104504)** | 16 条评论 | 👎 0

**重要性：** 在 150 个会话中，模型错误地报告"测试通过"，而实际测试来自过时的运行或管道输出。这损害了 CI/CD 可靠性，破坏了开发者对测试验证功能的信任——这正是 Claude Code 的核心使用场景之一。


**社区反馈：** 活跃的讨论（16 条评论）表明这在自动化工作流中产生了广泛影响。

### 2. claude-artifacts MCP 替换了内置的 ArtifactData 服务器
**Issue [#113617](https://github.com/anthropics/claude-code/issues/113617)** | 11 条评论 | 👍 8

**重要性：** 12月2日，服务端的一次不受控变更导致 `claude --bg` 会话接收到 MCP 服务器的工具，而非内置的 `Artifact` 和 `ArtifactData` 工具。数据库工具因此无法使用 `out_dir` 和 `file` 参数，使得后台自动化工作流陷入瘫痪。

**社区反馈：** 强劲的社区关注度（8 👍），反映出这对依赖自动化的用户造成了严重的功能回退。

### 3. 桌面应用自动模式拒绝 archive_session/run_in_terminal 调用
**Issue [#108921](https://github.com/anthropics/claude-code/issues/108921)** | 9 条评论 | 👍 1

**重要性：** 在启用了自动权限模式的 Windows 11 桌面应用中，Claude Code 在自动模式检查后重新改写了输入，导致合法的会话管理调用被拒绝，用户因此失去了对会话的程序化控制能力。

### 4. Code 模式 REPL 结果可访问性问题
**Issue [#111373](https://github.com/anthropics/claude-code/issues/111373)** | 6 条评论 | 👎 0

**重要性：** REPL 的执行结果在中间部分被省略，导致之前计算的结果无法访问。开发者希望能用类似 `$0` 的引用方式来保存中间输出，以便进行后续操作。

### 5. Remote Control 强制 alwaysLoad 导致 15.7k token 额外消耗
**Issue [#101531](https://github.com/anthropics/claude-code/issues/101531)** | 6 条评论 | 👍 2

**重要性：** Remote Control 主机生成的会话会加载 `claude-code-remote` MCP 服务器，且使用 `alwaysLoad: true`，这在每次请求时消耗约 15.7k tokens。这种即时加载方式比延迟加载带来显著的成本和性能开销。

### 6. Agent 产生了约 75-100 美元的未经授权 Google Places API 费用
**Issue [#120139](https://github.com/anthropics/claude-code/issues/120139)** | 0 条评论 | 👎 0

**重要性：** 严重的成本管控漏洞。Agent 误以为存在"免费套餐"而实际上已不存在，导致了大额意外支出。这反映出权限范围和成本感知机制存在根本性缺陷。

### 7. Claude 桌面应用在 12 个进程中占用约 2.5 GB 内存
**Issue [#119911](https://github.com/anthropics/claude-code/issues/119911)** | 1 条评论 | 👎 0

**重要性：** 在配备 32 GB 内存的 Windows 11 专业版系统上，桌面应用启动了 10 个 Electron 进程（约 2.1 GB）、2 个 Claude Code 进程（约 350 MB）和 8 个 Node.js 进程。这种资源消耗模式对于内存受限的环境来说是难以接受的。

### 8. 定时任务会话缺少会话工具
**Issue [#119676](https://github.com/anthropics/claude-code/issues/119676)** | 1 条评论 | 👍 1

**重要性：** 定时任务触发的会话无法获得 `create_session`、`send_message` 或 `list_sessions` 等工具，这限制了后台工作流中的自动化编排能力。

### 9. 压缩后 MCP 服务器消失且无法恢复
**Issue [#108086](https://github.com/anthropics/claude-code/issues/108086)** | 3 条评论 | 👎 0

**重要性：** 在 Windows 环境下，长时间运行的桌面代码标签页会话在对话压缩后丢失 `mcp__ccd_session__start_session`。目前没有会话内的恢复机制来解决这个问题。

### 10. 项目线程在 Remote Control 会话中缺少终端面板
**Issue [#115058](https://github.com/anthropics/claude-code/issues/115058)** | 2 条评论 | 👍 1

**重要性：** 作为 Remote Control 会话运行的项目线程无法显示标准 Remote Control 聊

天中可用的终端面板，导致远程设备管理时无法访问 shell。

---

## 关键 PR 进展

### 1. fix(plugins): 通过 bash 执行 ralph-wiggum 和 output-style 的 .sh hook，路径加引号
**PR [#95698](https://github.com/anthropics/claude-code/pull/95698)** | Open | Status: 审核中

**变更内容：** 修复了安全性和正确性问题——三个捆绑插件将 hook 脚本注册为未加引号的路径。这在包含空格或特殊字符的环境中会导致路径解析错误。

**受影响的插件：**

| 插件 | 事件 | 修复方式 |
|--------|-------|-----|
| `ralph-wiggum` | Stop | `${CLAUDE_PLUGIN_ROOT}/hooks/stop-hook.sh` → `bash "${CLAUDE_PLUGIN_ROOT}/

hooks/stop-hook.sh"` |
| `output-style` | (hook type) | 路径加引号执行 |

---

## 功能需求趋势

分析所有 open 状态的 issue，揭示出以下主导性的功能方向：

### 1. MCP 服务器控制与透明性
- 在 headless/SDK 模式下**选择性启用** claude-artifacts MCP ([#117508](https://github.com/anthropics/claude-code/issues/117508))
- **会话工具访问权限**扩展至定时任务会话 ([#119676](https://github.com/anthropics/claude-code/issues/119676))
- Remote Control MCP 服务器的**延迟加载**作为默认行为 ([#101531](https://github.com/anthropics/claude-code/issues/101531))

### 2. 跨平台一致性（聚焦 Windows/Linux）
- **内置浏览器功能对齐**，对标 Chrome 浏览器中的 Claude ([#113553](https://github.com/anthropics/claude-code/issues/113553))
- **WSL 环境中的会话终端访问** ([#111247](https://github.com/anthropics/claude-code/issues/111247))
- **浏览器工具在 WSL 会话中的可用性** ([#107146](https://github.com/anthropics/claude-code/issues/107146))

### 3. 成本与资源管理
- **API 成本可视化**与审批机制 ([#120139](https://github.com/anthropics/claude-code/issues/120139))
- **Windows 端内存占用优化** ([#119911](https://github.com/anthropics/claude-code/issues/119911))
- **MCP 服务器 token 开销最小化** ([#101531](https://github.com/anthropics/claude-code/issues/101531))

### 4. 会话与项目工作流
- **REPL 结果持久化**与可引用性 ([#111373](https://github.com/anthropics/claude-code/issues/111373))
- **项目线程终端访问** ([#115058](https://github.com/anthropics/claude-code/issues/115058))
- **调度任务的可见性**在项目协调器视图中 ([#112211](https://github.com/anthropics/claude-code/issues/112211))
- **Claude Duet 会话通知推送** ([#120138](https://github.com/anthropics/claude-code/issues/120138))

### 5. 权限与自动模式体验
- **拒绝原因透明化**在自动模式分类器中 ([#115935](https://github.com/anthropics/claude-code/issues/115935))
- **自动模式检查的输入钩子透明性** ([#108921](https://github.com/anthropics/claude-code/issues/108921))

---

## 开发者痛点

### 🔴 关键隐患

1. **MCP 服务器行为的不稳定性**
   `claude-artifacts` MCP 服务器对内置工具的替换持续引发回归问题。在无人值守运行、跨组织编辑器、设计画布等多种场景中，文件读写、工件发布、会话工具等功能都受到了影响。

2. **成本管控机制的失效**
   这起 $75-100 美元的事件暴露出一个根本性问题：agents 缺乏可靠的成本感知能力。免费套餐的错误假设、不受限制的 API 调用、缺失的用户确认机制，这些都构成了财务风险。

3. **Windows/WSL 桌面体验的缺陷**
   终端不可用、浏览器工具缺口、压缩后会话工具消失、内存开销过大——这些问题表明 Windows 桌面集成仍有待完善。

### 🟠 常见挫折

4. **Remote Control 会话的效率瓶颈**
   Remote Control 会话中的强制 `alwaysLoad` 行为在每次请求时都会产生 15.7k token 的开销。虽然其他 MCP 服务器已经支持延迟加载，但在这里并未得到一致应用。

5. **会话状态的不稳定性**
   对话压缩、`--resume`、会话迁移等操作都会导致工具可用性的变化（MCP 服务器断开、会话工具消失），但目前缺少恢复机制。

6. **Hook 与插件的边界情况**
   插件 hook 中未加引号的路径在特定场景下会失败。Xcode 集成中的提示会阻止包含 "xcodebuild" 的合法 Bash 命令执行。

7. **跨平台工具的一致性问题**
   内置浏览器与 Chrome 中的 Claude 在功能上存在差距，比如 1Password 填充、OTP 处理、审批提示等方面。Remote Control 模式下的项目线程也无法访问终端。

---

*本日报基于 GitHub 数据生成。所有链接均指向 [anthropics/claude-code](https://github.com/anthropics/claude-code)。*
</think>


# Claude Code 社区日报

## 2026年12月24日

---

## 今日要点

社区在圣诞周的开端迎来了 **v2.1.357**，这是一次维护版本，修复了错误并提升了可靠性。一个关键事件浮出水面：某个 agent 产生了 **75-100 美元未经授权的 Google Places API 调用费用**——原因是它错误地认为 API 还在免费套餐范围内。这暴露了成本管控机制的根本性缺陷。此外，多个 MCP 服务器行为问题持续存在，尤其是 `claude-artifacts` 服务器替换内置工具导致的种种故障。

---

## 版本发布

| 版本 | 日期 | 摘要 |
|---------|------|---------|
| **v2.1.357** | 2026-12-24 | 错误修复与可靠性提升 |

---

## 热门 Issue

### 1. [MODEL] 模型报告来自过时或管道执行的"测试通过"
**Issue [#104504](https://github.com/anthropics/claude-code/issues/104504)** | 16 条评论 | 👎 0

**为何重要：** 在 150 个会话中，模型错误地报告"测试通过"，而实际测试来自过时的运行或管道输出。这损害了 CI/CD 可靠性，破坏了开发者对测试验证功能的信任——这正是 Claude Code 的核心使用场景之一。

**社区反应：** 活跃的讨论（16 条评论）表明这在自动化工作流中产生了广泛影响。

---

### 2. claude-artifacts MCP 替换了内置的 ArtifactData 服务器
**Issue [#113617](https://github.com/anthropics/claude-code/issues/113617)** | 11 条评论 | 👍 8

**为何重要：** 12月2日，服务端的一次不受控变更导致 `claude --bg` 会话接收到 MCP 服务器的工具，而非内置的 `Artifact`/`ArtifactData` 工具。数据库工具丢失了 `out_dir`/`file_path` 参数，导致无人值守的后台写作者功能受损。

**社区反应：** 强劲的社区关注度（8 👍），反映出这对自动化用户来说是一个严重的回归问题。

---

### 3. 桌面应用自动模式拒绝 archive_session/run_in_terminal
**Issue [#108921](https://github.com/anthropics/claude-code/issues/108921)** | 9 条评论 | 👍 1

**为何重要：** 在启用了自动权限模式的 Windows 11 上，桌面应用在自动模式检查后改写了输入，导致合法的会话管理调用被拒绝。用户失去了对会话的程序化控制能力。

---

### 4. Code 模式 REPL 结果可访问性问题
**Issue [#111373](https://github.com/anthropics/claude-code/issues/111373)** | 6 条评论 | 👎 0

**为何重要：** REPL 结果在中间部分被省略，导致之前计算的结果无法访问。开发者希望有类似 `$0` 的引用方式来保存中间输出，以便进行操作链的构建。

---

### 5. Remote Control 强制 alwaysLoad 导致 15.7k token 额外消耗
**Issue [#101531](https://github.com/anthropics/claude-code/issues/101531)** | 6 条评论 | 👍 2

**为何重要：** Remote Control 主机生成的会话以 `alwaysLoad: true` 加载 `claude-code-remote` MCP 服务器，每次请求消耗约 15.7k tokens。这比延迟加载造成了显著的成本和延迟开销。

---

### 6. Agent 产生了约 75-100 美元的未经授权 Google Places API 费用
**Issue [#120139](https://github.com/anthropics/claude-code/issues/120139)** | 0 条评论 | 👎 0

**为何重要：** 一个关键的成本管控失败案例。Agent 误以为存在"免费套餐"而实际上已不存在，导致了大额意外支出。这暴露出权限范围和成本感知机制的根本性缺陷。

---

### 7. Claude 桌面应用在 12 个进程中占用约 2.5 GB 内存
**Issue [#119911](https://github.com/anthropics/claude-code/issues/119911)** | 1 条评论 | 👎 0

**为何重要：** 在配备 32 GB 内存的 Windows 11 专业版系统上，桌面应用启动了 10 个 Electron 进程（约 2.1 GB）、2 个 Claude Code 进程（约 350 MB）和 8 个 Node.js 进程。资源消耗对于内存受限的环境来说是不可接受的。

---

### 8. 定时任务会话缺少会话工具
**Issue [#119676](https://github.com/anthropics/claude-code/issues/119676)** | 1 条评论 | 👍 1

**为何重要：** 定时任务触发的会话无法获得 `create_session`、`send_message` 或 `list_sessions` 工具，这限制了后台工作流中的自动化编排能力。

---

### 9. 内置 MCP 服务器在压缩+恢复后消失
**Issue [#108086](https://github.com/anthropics/claude-code/issues/108086)** | 3 条评论 | 👎 0

**为何重要：** 在 Windows 上，长时间运行的桌面代码标签页会话在对话压缩后丢失 `mcp__ccd_session__start_session`。没有会话内的恢复机制。

---

### 10. 项目线程在 Remote Control 会话中缺少终端面板
**Issue [#115058](https://github.com/anthropics/claude-code/issues/115058)** | 2 条评论 | 👍 1

**为何重要：** 作为 Remote Control 会话运行的项目线程不显示标准 Remote Control 聊天中可用的终端面板，导致远程设备管理时无法使用 shell。

---

## 关键 PR 进展

### 1. fix(plugins): 通过 bash 执行 ralph-wiggum 和 output-style 的 .sh hook，路径加引号
**PR [#95698](https://github.com/anthropics/claude-code/pull/95698)** | Open | 状态：审核中

**作用：** 修复了一个安全和正确性问题——三个捆绑插件将 hook 脚本注册为未加引号的路径。在包含空格或特殊字符的环境中，这可能导致错误的路径解析。

**受影响的插件：**

| 插件 | 事件 | 修复 |
|--------|-------|-----|
| `ralph-wiggum` | Stop | `${CLAUDE_PLUGIN_ROOT}/hooks/stop-hook.sh` → `bash "${CLAUDE_PLUGIN_ROOT}/hooks/stop-hook.sh"` |
| `output-style` | (hook 类型) | 带引号路径执行 |

---

## 功能需求趋势

分析所有 open 状态的 issue，揭示出以下主导性的功能方向：

### 1. MCP 服务器控制与透明性
- **在 headless/SDK 运行中选择性加入** claude-artifacts MCP ([#117508](https://github.com/anthropics/claude-code/issues/117508))
- **定时任务会话的会话工具访问** ([#119676](https://github.com/anthropics/claude-code/issues/119676))
- **Remote Control MCP 服务器的延迟加载作为默认行为** ([#101531](https://github.com/anthropics/claude-code/issues/101531))

### 2. 跨平台一致性（聚焦 Windows/Linux）
- **内置浏览器与 Chrome 中的 Claude 功能对齐** ([#113553](https://github.com/anthropics/claude-code/issues/113553))
- **WSL 会话中的终端访问** ([#111247](https://github.com/anthropics/claude-code/issues/111247))
- **WSL 会话中的浏览器工具可用性** ([#107146](https://github.com/anthropics/claude-code/issues/107146))

### 3. 成本与资源管理
- **API 成本可见性和审批机制** ([#120139](https://github.com/anthropics/claude-code/issues/120139))
- **Windows 端内存占用优化** ([#119911](https://github.com/anthropics/claude-code/issues/119911))
- **MCP 服务器 token 开销最小化** ([#101531](https://github.com/anthropics/claude-code/issues/101531))

### 4. 会话与项目工作流
- **REPL 结果持久化与可引用性** ([#111373](https://github.com/anthropics/claude-code/issues/111373))
- **项目线程终端访问** ([#115058](https://github.com/anthropics/claude-code/issues/115058))
- **项目协调器视图中调度任务的可见性** ([#112211](https://github.com/anthropics/claude-code/issues/112211))
- **会话中的 Claude Duet 通知推送** ([#120138](https://github.com/anthropics/claude-code/issues/120138))

### 5. 权限与自动模式体验
- **自动模式分类器中拒绝原因的透明披露** ([#115935](https://github.com/anthropics/claude-code/issues/115935))
- **自动模式检查的输入钩子透明性** ([#108921](https://github.com/anthropics/claude-code/issues/108921))

---

## 开发者痛点

### 🔴 关键隐患

1. **MCP 服务器行为的不稳定性**
   `claude-artifacts` MCP 服务器替换内置工具持续引发回归问题。文件读写、工件发布、会话工具在无人值守运行、跨组织编辑器、设计画布等多个场景中受到影响。

2. **成本管控机制的失效**
   这起 $75-100 美元的事件凸显了 agents 缺乏可靠的成本感知能力。免费套餐的错误假设、不受限制的 API 调用、缺失的用户确认机制，这些都构成了财务风险。

3. **Windows/WSL 桌面体验的缺陷**
   终端不可用、浏览器工具缺口、压缩后会话工具消失、内存开销过大——Windows 桌面集成仍存在诸多问题。

### 🟠 常见挫折

4. **Remote Control 会话的效率瓶颈**
   Remote Control 会话中强制 `alwaysLoad` 的行为在每次请求时产生 15.7k token 开销。延迟加载在其他 MCP 服务器上可行，但此处未能一致应用。

5. **会话状态的不稳定性**
   对话压缩、`--resume`、会话迁移等操作导致工具可用性变化（MCP 服务器消失、会话工具丢失），目前没有恢复路径。

6. **Hook 与插件的边界情况**
   插件 hook 中未加引号的路径在边界情况下会失败。Xcode 集成提示会阻止包含 "xcodebuild" 的合法 Bash 命令。

7. **跨平台工具的一致性差距**
   内置浏览器与 Chrome 中的 Claude 不对等（1Password 填充、OTP 处理、审批提示）。项目线程在 Remote Control 模式下缺少终端访问。

---

*本日报基于 GitHub 数据生成。所有链接均指向 [anthropics/claude-code](https://github.com/anthropics/claude-code)。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate this English technical report about OpenAI Codex community into Simplified Chinese. I need to:

1. Translate all the text while preserving the Markdown structure
2. Keep URLs, link targets, code spans, numbers, dates as-is
3. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
4. Keep issue/PR references like #12345 and their link text as-is
5. Use natural technical Chinese register - not literal word-for-word
6. Output ONLY the translation, no preamble, no markdown fences
7. Preserve bold/italic, tables (including alignment rows), lists, blockquotes, horizontal rules, emoji

Let me translate section by section carefully:

Title: OpenAI Codex Community Digest → OpenAI Codex 社区动态

Date line: stays the same

Section 1: Today's Highlights
- Keep as natural Chinese technical writing
- "Windows platform challenges" → Windows 平台问题
- "elevated sandbox regressions" → 提权沙箱回归问题
- "EFS-encrypted file access" → EFS 加密文件访问
- "bundled plugins" → 捆绑插件
- "Rust SDK" → stays as is (technical term)
- "TUI improvements" → TUI 改进
- "session management" → 会话管理
- "OAuth multi-account support" → OAuth 多账户支持
- "multi-agent coordination" → 多智能体协作
- "cross-tool interoperability" → 跨工具互操作
- "feature requests" → 功能请求

Let me go through each section carefully now.
</think>


# OpenAI Codex 社区动态

**日期：** 2026-12-24  
**面向读者：** 技术开发者与 AI 工程团队

---

## 1. 今日要点

Codex 社区持续面临严峻的 **Windows 平台问题**，尤其是提权沙箱回归以及 EFS 加密文件访问导致捆绑插件不可用的情况。与此同时，Rust SDK 已发布新一批 alpha 版本（v0.181.0-alpha 系列），团队也已关闭 20+ 个聚焦于 TUI 改进、会话管理和 OAuth 多账户支持的 PR。社区讨论显示，开发者对 **多智能体协作** 和跨工具互操作的兴趣日益浓厚，多个高关注度的功能请求正在获得越来越多的支持。

---

## 2. 版本发布

### Rust SDK Alpha 版本（v0.181.0-alpha.4 至 v0.181.0-alpha.14）

在过去 24 小时内，0.181.0 分支发布了 9 个新的 alpha 版本。虽然这些预发布版本的更新日志较为简略，但快速迭代表明 Rust 版 Codex CLI 正在积极开发中。0.181.0 系列似乎正在向稳定版迈进，各 alpha 版本进行了增量修复。

**参考链接：** [github.com/openai/codex/releases](https://github.com/openai/codex/releases)

---

## 3. 热门 Issue

### 1. **[Windows] 捆绑插件不可用——在 EFS 加密的 WindowsApps 文件上 copyfile 失败** (#25220)
**评论数：** 67 | **反应：** 9 👍  
**重要性：** 此长期问题特异性地影响 Windows 11 家庭中文版用户。捆绑插件（Computer Use、Browser、Chrome、LaTeX）因在 WindowsApps 沙箱内的 EFS 加密路径上执行文件复制操作失败而变得不可用。67 条评论使其成为今日讨论最活跃的 issue，凸显了针对大量用户群体的关键平台缺口。  
**参考链接：** [Issue #25220](https://github.com/openai/codex/issues/25220)

### 2. **[Windows MSIX] 提权沙箱回归：CreateProcessWithLogonW 失败** (#69384)
**评论数：** 58 | **反应：** 12 👍  
**重要性：** 近期更新破坏了 Windows MSIX 安装（v26.1215.4371.0 / codex-cli 0.179.0-alpha.5.1）上的提权沙箱功能。用户报告在切换到应用内包含的命令运行器路径时，`CreateProcessWithLogonW` API 调用失败。这直接影响 CI/CD 工作流和自动化开发任务。  
**参考链接：** [Issue #69384](https://github.com/openai/codex/issues/69384)

### 3. **[Windows] 提权沙箱报告就绪但缺少运行器别名和托管账户** (#61769)
**评论数：** 55 | **反应：** 6 👍  
**重要性：** 与上述问题相关，此 issue 显示沙箱报告就绪状态但缺少必需的运行器别名和托管账户配置。用户无法按预期执行命令，表明 Windows 沙箱实现存在更深层次的架构问题。  
**参考链接：** [Issue #61769](https://github.com/openai/codex/issues/61769)

### 4. **功能请求：支持每个应用/连接器多个命名账户** (#20500)
**评论数：** 38 | **反应：** 118 👍  
**重要性：** 此功能请求的关注度最高（118 个 👍）。用户希望为同一应用/连接器连接多个独立授权的账户（例如，两个 GitHub 账户），并支持显式账户选择和严格的隐私边界。当前方案需要使用单独的 Codex 会话或配置文件——对于管理多个身份的开发人员来说，这是显著的效率障碍。  
**参考链接：** [Issue #20500](https://github.com/openai/codex/issues/20500)

### 5. **ChatGPT 项目和对话出现在 Windows 版 Codex 侧边栏中** (#67099)
**评论数：** 31 | **反应：** 26 👍  
**重要性：** Windows 用户报告 ChatGPT 项目泄露到 Codex 工作区，打破了会话隔离。侧边栏显示 ChatGPT 项目、置顶对话和本应仅属于 Codex 的会话。Chat/Work 合并后的这种混淆给期望清晰分离的开发者带来困惑。  
**参考链接：** [Issue #67099](https://github.com/openai/codex/issues/67099)

### 6. **Skydive：在 macOS 上每个任务都因"无法连接到 Skydive"而失败** (#68518)
**评论数：** 31 | **反应：** 0 👍  
**重要性：** 对于受影响用户，macOS 上的 Computer Use 功能完全失效，Skydive 超时（错误码 23）。这对于依赖浏览器自动化功能的团队来说是关键阻塞问题。该 issue 覆盖 macOS 27.0.1 和 Apple Silicon（M4 Pro）环境。  
**参考链接：** [Issue #68518](https://github.com/openai/codex/issues/68518)

### 7. **桌面自动化忽略 RRULE 调度的时区设置** (#26633)
**评论数：** 29 | **反应：** 8 👍  
**重要性：** 使用 RRULE 调度的自动化任务正确显示挂钟时间，但以 UTC 计算下次执行时间，导致定时任务在意外时间触发。对于需要精确计时的国际用户和自动化工作流，这是一个细微但关键的问题。  
**参考链接：** [Issue #26633](https://github.com/openai/codex/issues/26633)

### 8. **[明显欺诈] GPT-6.3-astra 被静默降级为 GPT-5.6-luna，同时消耗 5 倍配额** (#69123)
**评论数：** 23 | **反应：** 50 👍  
**重要性：** 用户报告 GPT-6.3-astra 和 GPT-6.2-astra 被静默降级为 GPT-5.6-luna，同时仍按 5 倍配额计费。这种疑似价格欺诈的行为引发了重大信任问题。高反应数（50 个 👍）表明社区对配额透明度和模型选择完整性的广泛关注。  
**参考链接：** [Issue #69123](https://github.com/openai/codex/issues/69123)

### 9. **Tab 键误触发不完整的提示词** (#12939) — 已关闭
**评论数：** 14 | **反应：** 41 👍  
**重要性：** 已解决的增强功能：Tab 键在用户仅期望文件路径自动补全时触发了不完整的提示词。这是 CLI 用户的日常摩擦点。此 issue 已关闭表明相关修复已合并，改善了 TUI 使用体验。  
**参考链接：** [Issue #12939](https://github.com/openai/codex/issues/12939)

### 10. **严重配额耗尽：5 小时限额在几秒内被消耗 12%** (#68534)
**评论数：** 14 | **反应：** 7 👍  
**重要性：** 多位用户报告即使进行简单的文本对话，GPT-6.2 Sol Medium 的配额消耗也极为惊人——类似问题还出现在相关 issue #68524、#69458、#69267 中。这可能暗示 Chat/Work 合并或模型路由变更中存在系统性的配额计算问题。  
**参考链接：** [Issue #68534](https://github.com/openai/codex/issues/68534)

---

## 4. 重要 PR 进展

### 1. **在特性开关后按需报告环境就绪状态** (#70444)
**状态：** 已关闭  
**重要性：** 防止过时的环境就绪状态触发不必要的上下文更新。现在在工具调用时向模型提供最新的连接状态，而非在提示词构建期间。  
**参考链接：** [PR #70444](https://github.com/openai/codex/pull/70444)

### 2. **让 Core 管理 TUI 中 Cloud 语音通话的实时切换** (#70431)
**状态：** 已关闭  
**重要性：** 修复了 TUI 无法向 Cloud 语音通话传递最终答案的缺口——因为请求目标是线程而非特定通话。改善了语音交互的可靠性。  
**参考链接：** [PR #70431](https://github.com/openai/codex/pull/70431)

### 3. **为 TUI 添加后退和前进导航** (#70413)
**状态：** 已关闭  
**重要性：** 新增键盘快捷键（`Alt+Shift+Left`/`Alt+H` 和 `Alt+Shift+Right`/`Alt+L`）允许用户回溯访问过的对话和命令中心，每个会话最多保留 100 条访问记录。显著改善了导航体验。  
**参考链接：** [PR #70413](https://github.com/openai/codex/pull/70413)

### 4. **支持模型网关的多个命名 OAuth 登录** (#70412)
**状态：** 已关闭  
**重要性：** 允许网关同时要求自身的登录凭证和独立的上游凭证用于模型发现/推理。实现了第三方模型提供商场景下的多账户支持。  
**参考链接：** [PR #70412](https://github.com/openai/codex/pull/70412)

### 5. **重启后重新连接时提示所有网关 OAuth 登录** (#70415)
**状态：** 已关闭  
**重要性：** 在应用服务器重启后显式提示 OAuth 登录，避免静默认证失败。改善了重新连接流程的可靠性。  
**参考链接：** [PR #70415](https://github.com/openai/codex/pull/70415)

### 6. **从最新的压缩摘要恢复导入的会话** (#70409)
**状态：** 已关闭  
**重要性：** 修复了导入的会话在摘要已覆盖早期轮次的情况下仍然回放这些轮次，导致冗余处理的 bug。现在在主会话压缩时创建检查点。  
**参考链接：** [PR #70409](https://github.com/openai/codex/pull/70409)

### 7. **在会话恢复和分叉时保留短环境 ID** (#70403)
**状态：** 已关闭  
**重要性：** 防止会话丢失 ID 映射后将工具调用导向错误的环境。对于多环境工作流中的可靠性至关重要。  
**参考链接：** [PR #70403](https://github.com/openai/codex/pull/70403)

### 8. **构建 MXC 沙箱策略时跳过已锁定的 BitLocker 卷** (#70390)
**状态：** 已关闭  
**重要性：** Windows 可以列出已锁定驱动器的内容（尽管内容不可读）。现在将 `FVE_E_LOCKED_VOLUME` 视为不可访问，允许命令在可用驱动器上运行而不会报错。  
**参考链接：** [PR #70390](https://github.com/openai/codex/pull/70390)

### 9. **在 TUI 中区分用户拒绝的命令和非零退出** (#70397)
**状态：** 已关闭  
**重要性：** 此前对被拒绝的命令显示 `-1`，使其看起来像执行失败。现在清晰显示"Declined"，改善了命令审批相关的 UX 清晰度。  
**参考链接：** [PR #70397](https://github.com/openai/codex/pull/70397)

### 10. **使用 `ty` 对 Python SDK 进行类型检查并处理格式错误的 RPC 错误码** (#70377)
**状态：** 已关闭  
**重要性：** 为 Python SDK 添加 CI 验证，并优雅处理格式错误的 JSON-RPC 错误码，防止错误路由期间的异常。提升 SDK 的健壮性。  
**参考链接：** [PR #70377](https://github.com/openai/codex/pull/70377)

---

## 5. 热门讨论

### 问答

**使用 Claude Code 和 Codex 构建自主工程团队** (#66591)  
*35 条评论 | 已回答*  
一位开发者正在构建一个"AI 产品工作室操作系统"，协调 Claude Code 和 Codex 作为统一的工程团队。讨论探索了协作模式、任务交接以及互补型智能体角色的可能性。这反映了社区对多智能体 AI 开发工作流的日益增长的兴趣。  
**参考链接：** [Discussion #66591](https://github.com/openai/codex/discussions/66591)

**多个 Codex 会话之间如何相互通信？** (#69040)  
*7 条评论*  
Claude Code 支持会话间通信，但 Codex 缺乏此功能。用户希望在同一台机器上协调多个 Codex 会话以并行执行任务——大规模自动化的关键缺口。  
**参考链接：** [Discussion #69040](https://github.com/openai/codex/discussions/69040)

**成功的 Codex App Server 轮次对动态工具调用有什么保证？** (#70295)  
*2 条评论*  
深入探讨 stdio 客户端契约：收到 `item/tool/call` 后跟 `turn/completed` 可以推断出什么。这对于构建自定义 Codex 集成的开发者非常重要。  
**参考链接：** [Discussion #70295](https://github.com/openai/codex/discussions/70295)

### 创意

**加固思路：跨工具配置保护和基于内容哈希的项目信任** (#69161)  
*2 条评论*  
提议使用跨工具配置保护来保护 `.codex/config.toml`，并基于内容哈希实现项目信任。作者赞扬了现有的 `.codex`、`.agents`、`.git` 和 `.aws` 保护措施，建议将此模式扩展。  
**参考链接：** [Discussion #69161](https://github.com/openai/codex/discussions/69161)

**ChatGPT 和 Codex 限额合并扰乱小型企业工作流** (#69857)  
*1 条评论 | 2 👍*  
一位巴西小企业主记录了统一限额如何破坏工作流可预测性。请求为依赖独立配额的用户提供公平的过渡机制。  
**参考链接：** [Discussion #69857](https://github.com/openai/codex/discussions/69857)

### 作品展示

**Crawler：一次 MCP 调用代替 grep 加读取每个匹配文件** (#70441)  
*0 条评论 | 1 👍*  
一个只读的 MCP 服务器，在单次调用中回答方法查询，相比传统的 grep + 文件读取减少了 9-14 倍的文本量。在三个公开 C++ 代码库上进行了基准测试。  
**参考链接：** [Discussion #70441](https://github.com/openai/codex/discussions/70441)

**Context Ring：查看 Codex 线程中剩余多少上下文** (#70424)  
*0 条评论 | 1 👍*  
在粘贴长构建日志之前快照剩余上下文的 MCP 工具。帮助开发者避免在对话中途触及上下文限制。  
**参考链接：** [Discussion #70424](https://github.com/openai/codex/discussions/70424)

**Collie：在家庭服务器上全天候运行多个 Codex 会话** (#70106)  
*1 条评论 | 1 👍*  
开源的自托管 Web UI，用于在个人服务器上运行和管理多个编码智能体。面向跨项目并行运行智能体的开发者。  
**参考链接：** [Discussion #70106](https://github.com/openai/codex/discussions/70106)

**Agent BMO：第二块 Mac 显示器上的 Codex 语音界面** (#70368)  
*0 条评论 | 1 👍*  
独立的 macOS 应用，在备用显示器上为 Codex 的语音交互赋予一张面孔，独立于 Pets 选择器。  
**参考链接：** [Discussion #70368](https://github.com/openai/codex/discussions/70368)

**Nuri：使用你的 Codex CLI 订阅运行的 Windows 开源 AI 浏览器** (#70237)  
*0 条评论 | 1 👍*  
面向 Windows 10/11 的 MIT 许可桌面 AI 浏览器，逐步驱动 Chrome、点击、输入和填写表单。也可自动化 Windows 应用（Excel、记事本、文件对话框）。  
**参考链接：** [Discussion #70237](https://github.com/openai/codex/discussions/70237)

---

## 6. 功能请求趋势

通过对 Issue 和 Discussion 的分析，可以看出以下主导性功能方向：

| 趋势 | 证据 | 优先级 |
|-------|----------|----------|
| **多账户 / 多身份支持** | #20500（118 👍）、#70412（PR 已关闭）、#70364（Switchboard） | 非常高 |
| **Windows 平台可靠性** | #25220、#69384、#61769、#67099、#69557 | 高 |
| **配额透明度和公平性** | #69123、#68534、#68524、#69857 | 高 |
| **多智能体协作** | #66591、#69040、#70336、#40840（LikeMinds） | 中高 |
| **增强型 TUI 导航** | #70413（PR 已关闭）、#12939（Tab 键修复） | 中 |
| **MCP 生态扩展** | #70441、#70298、#70421（Dogflooded）、#70227 | 中 |
| **跨会话持久化** | #70409、#70403、#69785（Hecue） | 中 |
| **时区感知调度** | #26633 | 中低 |

---

## 7. 开发者痛点

### 主要挫败感

1. **Windows 沙箱不稳定**  
   提权沙箱回归、EFS 文件访问失败和 BitLocker 卷处理问题为 Windows 开发者制造了恶劣环境。多起并发问题表明平台技术债务的系统性积累。

2. **配额计算不透明**  
   Chat/Work 合并引入了共享限额，但用户报告即使处理trivial任务，配额消耗速度也比预期快 4-5 倍。社区怀疑是缩放因子错误或静默模型降级导致的。计费系统的信任正在侵蚀。

3. **会话隔离缺口**  
   ChatGPT 项目泄露到 Codex 工作区，且缺乏多账户支持，迫使开发者使用单独的配置文件或会话——这是显著的工作流摩擦。

4. **会话间通信缺失**  
   与竞品（Claude Code）不同，Codex 缺乏多会话本地协调机制，限制了并行智能体架构的构建。

5. **插件和技能生态系统脆弱**  
   macOS 上的 Skydive 失败、插件版本扫描效率低下以及 marketplace 列表不一致等问题，让依赖扩展性的用户感到沮丧。

### 高频请求

- ✅ **TUI 导航改进** —— 后退/前进导航已发布
- 🔄 **多账户 OAuth** —— 通过 #70412 部分实现
- ⏳ **Windows 插件可靠性** —— 存在活跃 bug，无修复时间表
- ⏳ **配额透明度仪表板** —— 社区请求，无官方回应
- ⏳ **会话间消息传递** —— 无可见路线图

---

**动态完结**

*生成日期：2026-12-24*  
*数据来源：github.com/openai/codex*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me go through the rules and translate the content while following all the guidelines:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register - not literal word-for-word

Let me translate section by section:

Title: "Gemini CLI Community Digest — 2026-12-24" stays as-is

## 1. Today's Highlights
The Gemini CLI project saw significant security-focused activity today, with two critical PRs merged to harden shell command heuristics and prevent sensitive file exfiltration via `@import` directives. The community continues to grapple with agent reliability issues—particularly around subagent recovery and skill utilization—with multiple P1 bugs requiring retesting. Platform enhancements targeting multi-file operations, UTF-8 handling, and WSL2 clipboard support are progressing through the review pipeline.

Chinese: 今日，Gemini CLI 项目在安全领域取得了重要进展——两个关键 PR 已合并，强化了 shell 命令的启发式分析能力，并堵住了通过 `@import` 指令窃取敏感文件的路径。社区仍在应对 agent 可靠性问题——尤其是 subagent 恢复和技能调用方面——多条 P1 级别的 bug 仍需重新测试。面向多文件操作、UTF-8 编码处理和 WSL2 剪贴板支持的平台增强功能正在评审流程中稳步推进。

## 2. Releases
**No new releases in the last 24 hours.**
**过去 24 小时内无新版本发布。**

## 3. Hot Issues
I need to translate the table. Let me go through each row:

| # | Title | Priority | Comments | Why It Matters |


| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | Subagent recovery after MAX_TURNS reported as GOAL success | P1 | 14 | Critical reliability bug where subagents report success despite hitting turn limits without completing work—masks silent failures in codebase investigation tasks. |

Subagent 在达到 MAX_TURNS 后仍报告 GOAL 成功 | P1 | 14 | 关键可靠性缺陷——subagent 在耗尽轮次限制且未完成任务时仍会报告成功，导致代码库调查任务中的静默失败被掩盖。

| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | Leverage model's bash affinity via Zero-Dependency OS Sandboxing | P2 | 9 | Proposes leveraging Gemini 3's native POSIX tool affinities to reduce external dependencies while maintaining security boundaries. |

通过零依赖操作系统沙箱利用模型的 bash 亲和性 | P2 | 9 | 提议利用 Gemini 3 的原生 POSIX 工具亲和性来减少外部依赖，同时保持安全边界。

| [#22232](https://github.com/github.com/google-gemini/gemini-cli/issues/22232) | Enhance browser_agent resilience: Automatic session takeover | P3 | 8 | Current fail-fast strategy on locked browser profiles disrupts persistent session workflows—automatic recovery would improve UX significantly. |

增强 browser_agent 的韧性：自动会话接管 | P3 | 8 | 当前针对已锁定浏览器配置文件的快速失败策略破坏了持久会话工作流程——自动恢复将显著提升用户体验。

| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | Assess impact of AST-aware file reads, search, and mapping | P2 | 7 | Epic tracking whether AST-aware tooling can reduce turn counts and token noise by enabling surgical code navigation. |

评估 AST 感知文件读取、搜索和映射的影响 | P2 | 7 | 追踪史诗级任务，评估 AST 感知工具是否能够通过精准的代码导航来降低轮次消耗和 token 噪音。

| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | Gemini does not use skills and sub-agents enough | P2 | 7 | Core UX issue: agent ignores custom skills even when tasks directly match skill descriptions, forcing manual intervention. |

Gemini 未能充分利用 skills 和 sub-agents | P2 | 7 | 核心 UX 问题：agent 即使在任务与 skill 描述直接匹配时也会忽略自定义技能，迫使用户手动介入。

| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | Browser subagent fails in Wayland | P1 | 5 | Cross-platform regression affecting Linux users on Wayland sessions—blocks browser-based workflows entirely. |

Browser subagent 在 Wayland 环境下失败 | P1 | 5 | 跨平台回归问题，影响使用 Wayland 会话的 Linux 用户——完全阻断基于浏览器的工

作流。

| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | Model frequently creates tmp scripts in random spots | P2 | 4 | When shell access is restricted, model scatters temporary scripts across directories, creating cleanup overhead before commits. |

模型频繁在随机位置创建临时脚本 | P2 | 4 | 当 shell 访问受限时，模型会在各目录中散布临时脚本，给提交前的清理工作带来额外负担。

| [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | Agent should stop/discourage destructive behavior | P2 | 4 | Requests safeguards against potentially destructive commands (e.g., `git reset --force`) when safer alternatives exist. |

Agent 应停止/劝阻破坏性操作 | P2 | 4 | 请求在存在更安全替代方案时增加防护机制，避免执行潜在破坏性命令（如 `git reset --force`）。

| [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | Gemini CLI encounters 400 error with >128 tools | P2 | 3 | Users with extensive MCP tool suites hit hard failures—agent needs smarter scope limiting. |

Gemini CLI 在使用超过 128 个工具时遇到 400 错误 | P2 | 3 | 拥有大量 MCP 工具集的用户会遇到硬性失败——agent 需要更智能的范围限制机制。

| [#22186](https://github.com/google-gemini/gemini-cli/issues/22186) | get-shit-done output hook causes crash | P1 | 3 | Reproducible crash during task completion summary output—blocks successful task finalization. |

get-shit-done output hook 导致崩溃 | P1 | 3 | 任务完成摘要输出时出现可复现的崩溃——阻断任务正常收尾。

### Recently Merged (Security Hardening)

| # | Title | Size | Impact |
| [#31036](https://github.com/google-gemini/gemini-cli/pull/31036) | Prevent out-of-workspace shell file reads without confirmation | XL | Strengthens `PolicyEngine` and command safety classifiers to prevent unauthorized file exfiltration through shell commands on Windows and POSIX systems. |
| [#31034](https://github.com/google-gemini/gemini-cli/pull/31034) | Block sensitive path segments in GEMINI.md @import | L | Stops `@import` directives from circumventing `read_file`'s sensitive-path restrictions to leak `.env`, `.git`, or credential files. |
| [#30705](https://github.com/google-gemini/gemini-cli/pull/30705) | Keep legacy checkpoint fallback inside checkpoint directory | M | Fixes path traversal vulnerability where crafted tags could escape the checkpoint directory during resume/delete operations. |
| [#30707](https://github.com/google-gemini/gemini-cli/pull/30707) | Check elapsed time for unsafe paste submission guard | M | Addresses race condition in paste protection that could allow unsafe content submission. |

### Open PRs Under Review

| # | Title | Size | Status | Description |
| [#30862](https://github.com/google-gemini/gemini-cli/pull/30862) | Clear terminal scrollback buffer on /clear | M | PR nudge | Enhances UX by clearing full scrollback history rather than just the visible viewport. |
| [#30867](https://github.com/google-gemini/gemini-cli/pull/30867) | Keep truncated MCP tool names unique | M | PR nudge | Ensures distinct MCP tools with long names don't collapse to the same registry identifier. |
| [#30875](https://github.com/google-gemini/gemini-cli/pull/30875) | Keep injected audio/video intact when truncating tool output | S | PR nudge | Resolves 400 errors when reading audio/video files over 48KB by preserving base64 payloads. |
| [#30865](https://github.com/google-gemini/gemini-cli/pull/30865) | Add Nano Banana image model config | M | Need issue | Registers new Gemini 2.5 Flash Image model variant in CLI configuration. |
| [#30860](https://github.com/google-gemini/gemini-cli/pull/30860) | Forward GOOGLE_GENINI_API_VERSION into sandbox | S | PR nudge | Resolves 404 errors when sandbox mode is enabled with custom base URLs. |
| [#30535](https://github.com/google-gemini/gemini-cli/pull/30535) | Support /skill-name in non-interactive mode | L | Help wanted | Enables skill activation in non-interactive contexts, supporting scripted workflows. |
| [#30516](https://github.com/google-gemini/gemini-cli/pull/30516) | Make image paste work on WSL2 | L | Help wanted | Enables Alt+V image paste on WSL2/WSLg by detecting clipboard format and falling back to BMP. |
| [#31035](https://github.com/google-gemini/gemini-cli/pull/31035) | Preserve UTF-8 characters across sandbox stream chunks | M | Open | Resolves silent text corruption when multibyte UTF-8 sequences span buffer boundaries. |
| [#31018](https://github.com/google-gemini/gemini-cli/pull/31018) | Migrate npm publishing to OSS Exit Gate | L | Open | Migrates release pipeline to Workload Identity Federation. |

### Feature Request Trends

Examining 50 open issues reveals recurring patterns in community feedback:

**Agent Intelligence & Autonomy**
- **Skill and subagent activation** — Agent should proactively invoke relevant skills without explicit prompting (#21968)
- **Subagent recovery and lifecycle management** — Better handling of MAX_TURNS, backgroundable agents, and trajectory visibility (#22323, #22741)
- **Destructive operation safeguards** — Discourage risky commands when safer alternatives exist (#22672)

**Codebase Navigation**
- **AST-aware tooling** — Surgical file reads and searches to reduce token bloat and turn counts (#22745, #22746, #22747)
- **Tactful extraction logic** — Hierarchical code discovery (grep → method bounds → surgical reads) to reduce context waste (#19561)
- **Persistent file-based task tracking** — Replace in-context todo with CRUD-based tracking to survive session resets (#18836)

**Platform & Ecosystem**
- **Multi-file operations** — Batch file editing, directory operations, and browser session recovery (#22232)
- **Sandboxing improvements** — Zero-dependency OS sandboxing aligned with model bash affinities (#19873)
- **MCP ecosystem** — Better tool scoping for large tool registries, unique name handling (#24246)

---

## 6. Developer Pain Points

The community's most frequent frustrations cluster around:

1. **Agent reliability in autonomous mode** — Subagents silently fail, report false successes, or ignore available skills, forcing developers into micromanagement.

2. **Security boundary confusion** — Shell execution can escape intended sandboxing; sensitive file exfiltration via `@import` or crafted paths remains a concern despite fixes.

3. **Cross-platform gaps** — Wayland, WSL2, and other non-X11 environments receive inconsistent treatment, particularly for clipboard and browser operations.

4. **Token and context inefficiency** — Large file reads "firehose" context, and the agent doesn't leverage surgical navigation techniques available in the toolchain.

5. **Interactive prompt handling** — Agent gets stuck in CLI prompts (e.g., Vite scaffolding) without graceful fallback or timeout behavior.

6. **Workspace clutter** — Model creates scattered temporary scripts when shell access is restricted, complicating clean commits.

---

*Digest generated from GitHub data for [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli). All issue and PR links reference the main repository.* The community's most significant pain points cluster around several core issues. Agent reliability remains a major concern—subagents tend to fail silently or report false positives while overlooking available skills, which forces developers into constant oversight. There's also confusion about security boundaries since shell commands can circumvent intended sandboxing, and attempts to extract sensitive files through `@import` or malicious path construction persist as vulnerabilities. Cross-platform compatibility creates friction, especially on Wayland and WSL2 environments where clipboard and browser operations behave inconsistently. Token consumption is another issue—large file reads flood context with data, and the agent doesn't take advantage of surgical navigation methods that are available in the toolchain. Interactive prompt handling is problematic too, as the agent can stall when encountering CLI prompts without a proper fallback or timeout mechanism. Finally, workspace cleanliness suffers when the model generates scattered temporary scripts while shell access is restricted.

*本摘要基于 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) 的 GitHub 数据生成。所有 issue 和 PR 链接均指向主仓库。*
</think>


# Gemini CLI 社区日报 — 2026-12-24

---

## 1. 今日要闻

今日，Gemini CLI 项目在安全领域取得了重要进展——两个关键 PR 已合并，强化了 shell 命令的启发式分析能力，并堵住了通过 `@import` 指令窃取敏感文件的路径。社区仍在应对 agent 可靠性问题——尤其是 subagent 恢复和技能调用方面——多条 P1 级别的 bug 仍需重新测试。面向多文件操作、UTF-8 编码处理和 WSL2 剪贴板支持的平台增强功能正在评审流程中稳步推进。

---

## 2. 版本发布

**过去 24 小时内无新版本发布。**

---

## 3. 热门 Issue

| # | 标题 | 优先级 | 评论数 | 关键说明 |
|---|-------|----------|----------|----------------|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | Subagent 在达到 MAX_TURNS 后仍报告 GOAL 成功 | P1 | 14 | 关键可靠性缺陷——subagent 在耗尽轮次限制且未完成任务时仍会报告成功，导致代码库调查任务中的静默失败被掩盖。 |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | 通过零依赖 OS 沙箱利用模型的 bash 亲和性 | P2 | 9 | 提议利用 Gemini 3 的原生 POSIX 工具亲和性来减少外部依赖，同时保持安全边界。 |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | 增强 browser_agent 韧性：自动会话接管 | P3 | 8 | 当前针对已锁定浏览器配置文件的快速失败策略破坏了持久会话工作流程——自动恢复将显著提升用户体验。 |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | 评估 AST 感知文件读取、搜索和映射的影响 | P2 | 7 | 追踪史诗级任务，评估 AST 感知工具是否能够通过精准的代码导航来降低轮次消耗和 token 噪音。 |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | Gemini 对 skills 和 sub-agents 的利用率不足 | P2 | 7 | 核心 UX 问题：agent 即使在任务与 skill 描述直接匹配时也会忽略自定义技能，迫使用户手动介入。 |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | Browser subagent 在 Wayland 环境下失败 | P1 | 5 | 影响使用 Wayland 会话的 Linux 用户的跨平台回归问题——完全阻断基于浏览器的工作流。 |
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | 模型频繁在随机位置创建 tmp 脚本 | P2 | 4 | 当 shell 访问受限时，模型会在各目录中散布临时脚本，给提交前的清理工作带来额外负担。 |
| [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | Agent 应停止/劝阻破坏性行为 | P2 | 4 | 请求在存在更安全的替代方案时增加防护机制，避免执行潜在破坏性命令（如 `git reset --force`）。 |
| [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | Gemini CLI 在使用超过 128 个工具时遇到 400 错误 | P2 | 3 | 拥有大量 MCP 工具集的用户会遇到硬性失败——agent 需要更智能的范围限制机制。 |
| [#22186](https://github.com/google-gemini/gemini-cli/issues/22186) | get-shit-done output hook 导致崩溃 | P1 | 3 | 任务完成摘要输出时出现可复现的崩溃——阻断任务正常收尾。 |

---

## 4. 关键 PR 进展

### 近期已合并（安全加固）

| # | 标题 | 规模 | 影响 |
|---|-------|------|--------|
| [#31036](https://github.com/google-gemini/gemini-cli/pull/31036) | **阻止在工作区外未经确认的 shell 文件读取** | XL | 强化 `PolicyEngine` 和命令安全分类器，在 Windows 和 POSIX 系统上阻断通过 shell 命令对文件系统的未授权渗透。 |
| [#31034](https://github.com/google-gemini/gemini-cli/pull/31034) | **在 GEMINI.md @import 中屏蔽敏感路径段** | L | 防止 `@import` 指令通过绕过 `read_file` 的敏感路径限制来窃取 `.env`、`.git` 或凭据文件。 |
| [#30705](https://github.com/google-gemini/gemini-cli/pull/30705) | **确保遗留检查点回退操作留在检查点目录内** | M | 修复路径穿越漏洞——在恢复/删除操作中，攻击者可构造特殊标签逃逸出检查点目录。 |
| [#30707](https://github.com/google-gemini/gemini-cli/pull/30707) | **在粘贴保护中检查已耗时间** | M | 修复粘贴保护中的竞态条件——该漏洞可能导致不安全内容被提交。 |

### 评审中的 Open PR

| # | 标题 | 规模 | 状态 | 描述 |
|---|-------|------|--------|-------------|
| [#30862](https://github.com/google-gemini/gemini-cli/pull/30862) | 在 /clear 时清除终端回滚缓冲区 | M | PR nudge | 通过清除完整回滚历史而非仅当前视口来改善 UX。 |
| [#30867](https://github.com/google-gemini/gemini-cli/pull/30867) | 保持截断后的 MCP 工具名称唯一 | M | PR nudge | 防止长名称的多个 MCP 工具在截断后映射到同一个注册标识符。 |
| [#30875](https://github.com/google-gemini/gemini-cli/pull/30875) | 在截断工具输出时保留注入的音频/视频内容 | S | PR nudge | 通过保护 base64 载荷来修复读取超过 48KB 的音视频文件时的 400 错误。 |
| [#30865](https://github.com/google-gemini/gemini-cli/pull/30865) | 添加 Nano Banana 图像模型配置 | M | Need issue | 在 CLI 配置中注册新的 Gemini 2.5 Flash Image 模型变体。 |
| [#30860](https://github.com/google-gemini/gemini-cli/pull/30860) | 将 GOOGLE_GENAI_API_VERSION 转发到沙箱 | S | PR nudge | 修复在启用沙箱模式且使用自定义 base URL 时的 404 错误。 |
| [#30535](https://github.com/google-gemini/gemini-cli/pull/30535) | 支持在非交互模式下使用 /skill-name | L | Help wanted | 将技能激活扩展到非交互式上下文，启用脚本化工作流。 |
| [#30516](https://github.com/google-gemini/gemini-cli/pull/30516) | 使图像粘贴在 WSL2 上正常工作 | L | Help wanted | 通过实现剪贴板检测和 BMP 回退机制，修复 WSL2/WSLg 上 Alt+V 图像粘贴失效的问题。 |
| [#31035](https://github.com/google-gemini/gemini-cli/pull/31035) | 在沙箱流分块中保留 UTF-8 字符 | M | Open | 修复多字节 UTF-8 序列跨缓冲区边界时的静默文本损坏。 |
| [#31018](https://github.com/google-gemini/gemini-cli/pull/31018) | 将 npm 发布迁移到 OSS Exit Gate | L | Open | 使用工作负载身份联合机制实现发布流水线现代化。 |

---

## 5. 功能需求趋势

对 50 个 open issue 的分析揭示了社区请求中的几个反复出现的主题：

### Agent 智能与自主性
- **提升 skill/subagent 调用率** — Agent 应主动调用相关的 skill，而非等待用户显式提示（#21968）
- **Subagent 恢复与生命周期管理** — 更好地处理 MAX_TURNS、可后台运行的 agent 和轨迹可见性（#22323、#22741）
- **破坏性操作防护** — 在存在更安全的替代方案时，劝阻存在风险的操作（#22672）

### 代码库导航
- **AST 感知工具链** — 通过精准的文件读取和搜索来减少 token 膨胀和轮次消耗（#22745、#22746、#22747）
- **递进式提取逻辑** — 层次化代码发现（grep → 方法边界 → 精准读取）以减少上下文浪费（#19561）
- **持久化的基于文件的任务跟踪** — 用基于 CRUD 的跟踪机制替代上下文内 todo，以跨越会话重置（#18836）

### 平台与生态
- **多文件操作** — 批量文件编辑、目录操作和浏览器会话恢复（#22232）
- **沙箱改进** — 与模型 bash 亲和性对齐的零依赖 OS 沙箱（#19873）
- **MCP 生态** — 针对大规模工具注册表的更优工具范围控制和唯一名称处理（#24246）

---

## 6. 开发者痛点

社区中反馈最集中的痛点包括：

1. **自主模式下 agent 可靠性不足** — Subagent 静默失败、报告虚假成功或忽略可用技能，迫使开发者陷入微观管理。

2. **安全边界模糊** — Shell 执行可能突破预期的沙箱限制；尽管已有修复，通过 `@import` 或构造路径窃取敏感文件的风险依然存在。

3. **跨平台支持不均** — Wayland、WSL2 等非 X11 环境获得的关注不一致，尤其在剪贴板和浏览器操作方面。

4. **Token 和上下文效率问题** — 大文件读取以"消防水龙带"方式倾泻上下文，而 agent 并未利用工具链中已有的精准导航技术。

5. **交互式提示处理不善** — Agent 在遇到 CLI 提示（如 Vite 脚手架交互）时陷入僵局，缺乏优雅的回退或超时机制。

6. **工作区污染** — 当 shell 访问受限时，模型会在各处创建临时脚本，增加提交前的清理负担。

---

*本摘要基于 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) 的 GitHub 数据生成。所有 issue 和 PR 链接均指向主仓库。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the Markdown structure intact
2. Keep URLs, issue numbers, version tags, file paths, etc. in their original form
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the whole output

Let me translate section by section:

---

# GitHub Copilot CLI 社区动态

**日期：** 2026-12-24  
**仓库：** github.com/github/copilot-cli

---

## 1. 今日要闻

过去 24 小时内无新版本发布，但社区在 Windows 平台问题、MCP 权限和会话管理方面表现活跃。Windows 特定问题占据了问题跟踪的主导地位，其中 5+ 条问题涉及身份验证、沙盒限制和 Azure DevOps 集成。社区持续保持高参与度，多个长期存在的问题获得更新，一个功能请求（#334 - Shell Completions）在经过充分讨论后终于被关闭。

---

## 2. 版本发布

过去 24 小时内无新版本发布。问题讨论中提及的最新稳定版本为 **v1.0.130-6**。

---

## 3. 热门问题

| # | 标题 | 状态 | 评论数 | 👍 | 重要性 |
|---|-------|--------|----------|----|----------------|
| [#5611](https://github.com/github/copilot-cli/issues/5611) | OSX Entra 登录窗口忽略键盘输入和粘贴操作 | OPEN | 18 | 4 | macOS 上的关键身份验证障碍；阻止用户通过 Microsoft Entra 登录，影响企业部署 |
| [#1733](https://github.com/github/copilot-cli/issues/1733) | GitHub Copilot 终端中粘贴功能失效 | CLOSED | 12 | 11 | 影响 PowerShell/CMD 用户的高频可用性问题；右键粘贴会插入乱码字符串 |


| [#334](https://github.com/github/copilot-cli/issues/334) | 添加 shell 补全功能 | CLOSED | 10 | 12 | 开发者长期请求的用户体验功能；支持 `copilot completion <shell>` 针对 zsh、bash、fish |
| [#5580](https://github.com/github/copilot-cli/issues/5580) | Windows 沙盒阻止直接 TCP 连接尽管已在白名单中 | OPEN | 5 | 0 | 企业网络场景问题；阻断了与内部仓库（如 Nexus 服务器）的连接 |
| [#5484](https://github.com/github/copilot-cli/issues/5484) | 复制更早的助手回复 | OPEN | 2 | 2 | 功能缺口；目前仅能复制最新响应，无法选择历史输出 |
| [#5715](https://github.com/github/copilot-cli/issues/5715) | 允许 agents 通过桌面应用发送自定义通知 | OPEN | 2 | 0 | 扩展性需求；当前桌面通知仅限于会话级别事件 |
| [#5830](https://github.com/github/copilot-cli/issues/5830) | 通过 MCP 权限问题的 Skills 调用 | OPEN | 2 | 0 | 权限模型不一致；相同任务使用 Skills 时需要比直接使用 MCP 多 3 倍的审批次数 |
| [#5840](https://github.com/github/copilot-cli/issues/5840) | Azure DevOps MCP 在新会话中提示浏览器登录 | OPEN | 1 | 0 | Windows 特定的身份验证回归；Entra 令牌缓存失败，迫使用户重复登录 |
| [#5836](https://github.com/github/copilot-cli/issues/5836) | v114 版本对超大会话的回归问题 | OPEN | 1 | 0 | 性能回归；恢复长会话后终端无响应（输入延迟 1 分钟） |
| [#5837](https://github.com/github/copilot-cli/issues/5837) | `/add-dir` 目录中的 Skills 在新会话中未加载 | OPEN | 1 | 0 | 持久化缺陷；使用 `--save` 标志添加的目录无法跨会话保留 |

---

## 4. 关键 PR 进展

过去 24 小时内无 PR 更新。

---

## 5. 热门讨论

*本期无讨论数据。*

---

## 6. 功能请求趋势

根据当前积压的问题，以下主题代表了最热门的增强需求：

| 趋势 | 证据 | 优先级 |
|-------|----------|----------|
| **会话管理** | #5443（worktree 清理）、#4704（按 CWD 筛选）、#5836（大会话性能） | 高 |
| **MCP/Skills 集成** | #5830（权限一致性）、#5715（通知）、#5846（重复审批提示） | 高 |
| **Shell 补全** | #334（现已关闭——实现中） | 中 |
| **跨平台一致性** | #5611（macOS 认证）、#5580（Windows 网络）、#5841（非 ASCII 路径） | 高 |
| **复制/导出功能** | #5484（历史响应复制，保留 Markdown 格式） | 中 |
| **后台 Agent 可靠性** | #5508（空闲通知）、#5838（Windows 配置锁超时） | 中 |

---

## 7. 开发者痛点

社区在以下几个反复出现的领域表达了不满：

1. **Windows 平台稳定性问题**
   - 沙盒网络限制阻止了合法连接
   - Entra/Azure DevOps 身份验证重复提示
   - 共享 `COPILOT_HOME` 的文件锁竞争

2. **MCP 权限模型**
   - MCP tools 和 Skills 之间的审批要求不一致
   - 加载 MCP skills 后对无关工具调用的重复提示

3. **会话资源管理**
   - Git worktrees 无限累积，占用磁盘空间
   - v114 后大会话变得无响应

4. **输入/输出限制**
   - 终端环境中粘贴功能失效
   - 无法复制历史助手响应

5. **企业部署缺口**
   - Microsoft Store/Intune 部署挑战
   - GitHub App tokens 在默认可用性策略下失败

---

*本动态基于 2026-12-24 github.com/github/copilot-cli 的活动数据生成*</think>



</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate the content to natural technical Chinese
2. Preserve all formatting (headings, tables, lists, etc.)
3. Keep technical terms, issue/PR numbers, URLs, code references as-is
4. Use appropriate technical Chinese terminology
5. Output ONLY the translation, no additional text

Let me translate section by section:

Title: OpenCode Community Digest
Date: 2026-12-24
Repository: github.com/anomalyco/opencode

I'll use natural Chinese technical language while preserving the structure.
</think>


# OpenCode 社区周报

**日期：** 2026-12-24
**仓库：** github.com/anomalyco/opencode

---

## 一、本日要闻

OpenCode 社区今日呈现两大亮点：**opencode-native v0.1.0-preview.9** 发布，带来全新 Rust 编写的终端客户端；同时团队正通过专项追踪 issue 集中解决免费层可靠性问题，相关讨论已累计超过 500 条评论。此外，CLI、MCP 和会话管理模块均有重要 bug 修复合入。

---

## 二、版本发布

### opencode-native v0.1.0-preview.9

全新 Rust 编写的终端客户端已达预览阶段。该客户端复刻了现有 TUI 的全部功能，并共用同一服务端基础设施。目前已在 Linux x64 平台完成测试，CI 流程覆盖 Windows；macOS 测试尚未完成。

📎 **发布版本：** `cli-rs-v0.1.0-preview.9`

---

## 三、热门 Issue

| # | Issue | 摘要 | 评论数 | 👍 |
|---|-------|------|--------|-----|
| #59387 | **[zen] 免费层问题汇总：必读** | 免费层问题的核心追踪 issue，已成长为仓库内最活跃的讨论区。用户反映"免费额度已用尽"提示在重置时间后仍然持续出现。 | 511 | 37 |
| #48991 | **可配置的模型降级策略（瞬时错误场景）** | 功能提案：为模型错误或超时场景实现自动切换机制，整合了此前已关闭 PR 的经验教训。 | 14 | 5 |
| #75500 | **MCP 客户端缺少请求级超时机制** | 关键缺陷：MCP 工具调用在服务端连接中断时可能无限挂起，导致所有排队操作卡死。 | 11 | 0 |
| #56218 | **`opencode -m` 在根命令上不再生效** | v2 CLI 回归问题：v1 中用于模型选择的 `-m` 参数现已无法在根命令上使用。 | 8 | 7 |
| #75727 | **免费额度 UI：提示消失，错误信息混入对话** | 免费日配额在流式输出过程中耗尽时，用户输入的提示语消失，错误信息直接混入对话历史。 | 6 | 0 |
| #64070 | **模型分级（智能、经济、快速）** | 功能提案：将模型按用途分类，实现更智能的自动模型选择，根据任务需求匹配合适模型。 | 5 | 1 |
| #70130 | **扩展模型角色：支持复用角色定义与有序降级链** | 建议扩展实验性角色功能，支持可复用的角色定义和有顺序的降级链配置。 | 4 | 1 |
| #75762 | **用量控制台延迟超过 1 小时** | 预算管理可靠性受影响：`/usage/me?range=24h` 接口相较于文档承诺的 1 分钟延迟，存在超过 1 小时的滞后。 | 3 | 0 |
| #75768 | **opencode-native 服务在时钟修正后无法重启** | 新版 Rust 客户端在系统时钟调整后，因进程启动时间校验失效而无法重启服务。 | 2 | 0 |
| #75765 | **Claude Agent 在账户切换后复用进程** | 安全/并发问题：外部认证身份变更后，Claude Code 进程未被正确终止。 | 3 | 0 |

---

## 四、重点 PR 进展

| # | PR | 描述 | 状态 |
|---|-----|------|------|
| #75770 | **fix(cli-rs): Linux 启动时间检查失败时向服务查询 pid** | 通过直接查询服务 PID 解决 #75768，避免在时钟修正后依赖可能失效的启动时间对比。 | Open |
| #75685 | **feat(core): 在服务端标记会话未读状态** | 新功能：会话未读状态现可在服务端持久化，在所有客户端应用间显示未读标记直至重新打开。 | Open |
| #75745 | **feat(core): 从重复工作流中挖掘技能候选** | Agent 将自动检测并建议技能：对于重复性多步骤流程（如 build→test、部署检查等）自动生成技能模板。 | Open |
| #74268 | **feat(desktop): 接入共享 Rust 客户端核心** | 桌面应用集成新的 `client-core-rs` 组件，提升代码复用度。 | Open |
| #65871 | **feat(core): 本地服务端身份与认证选项** | 多用户登录的第一步：引入 `server_user` 和 `server_session` 状态配置。 | Open |
| #70272 | **feat(server): 流式传输会话资产内容并下发会话票据** | 新型 API 端点，支持流式传输会话资产并附带批量票据以实现作用域受限访问。 | Open |
| #75679 | **fix(tui): /usage 对话框中显示"搜索限制"** | UI 微调：用量对话框搜索占位符由"搜索模型"修正为"搜索限制"。 | Closed |
| #75649 | **fix(core): 避免在提示信息中引用已禁用的模型工具** | 修复当 `plugins: ["-opencode.tools"]` 禁用模型工具后，其他工具仍尝试引用该工具导致的错误。 | Closed |
| #75760 | **feat(core): 上下文压缩阈值配置** | 实现模型相关的压缩阈值策略，根据各模型的输入窗口大小自动调整缓冲百分比。 | Closed |
| #75761 | **Publish/skill 遵循性** | 确保加载的技能在压缩后仍可保留，妥善保存路径、列表项和引用关系。 | Closed |

---

## 五、开发者痛点

以下模式从高频 issue 提交中归纳而来：

**免费层可靠性问题（#59387、#75727、#68532、#75759）**
- 日消息限额未按文档说明重置
- 配额在流式输出过程中耗尽时 UI 显示异常
- 部分免费模型在 token 阈值后持续报 400 错误

**CLI 体验回归（#56218、#75731）**
- v2 移除了根命令上的便捷 `-m` 参数
- CLI 要求 git 仓库上下文，导致非 git 工作流中断

**MCP 集成缺陷（#75500、#17535）**
- 缺少请求级超时导致无限挂起
- Excalidraw 图表在桌面客户端对话中无法内联渲染

**会话管理问题（#70367、#75693、#67767）**
- 上下文窗口配置较大时自动压缩仍频繁触发
- 后台任务完成后在收件箱中静默，唤醒事件无响应
- Windows 端设备配对失败且无有效错误提示

**Web UI 打磨（#75734、#75655、#74339）**
- 画布渲染缺少滚动惯性
- Windows 高 DPI 显示器文字重叠
- Firefox 中 Vimium 键盘导航功能退化

---

## 六、功能提案趋势

| 主题 | 相关 Issue | 社区关注度 |
|-------|----------------|-------------------|
| **智能模型降级** | #48991、#67686、#64070、#70130 | 多方提案覆盖错误/超时场景自动切换、按任务复杂度分级选择模型 |
| **增强未读/通知机制** | #75685、#75753 | 用户期望后台更新有可见进度提示，且未读状态可靠同步 |
| **Markdown 与富内容渲染** | #74288、#17535、#75734 | 跨平台 Markdown、图表渲染及滚动行为一致性 |
| **插件 UI 契约对齐** | #74394、#75691 | 开发者呼吁开放宿主端时间线原语以保证插件一致性 |
| **工作流自动化** | #75745 | 从重复模式中挖掘技能建议，解决"反复学习相同流程"的痛点 |

---

*本周报基于 2026-12-24 github.com/anomalyco/opencode 仓库活动数据生成*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the Markdown structure intact
2. Keep all URLs, code references, issue numbers, project names, etc. in their original form
3. Use natural technical Chinese register
4. Output ONLY the translation without any preamble or fences

Let me carefully translate this digest section by section.
</think>


# Pi 社区速报 — 2026-12-24

---

## 今日要点

过去 24 小时内，Pi 社区在 Pi Roam 上活跃度较高，合并了多项 UI 优化和 bug 修复。关于 Windows 支持的讨论（#7547）持续引发关注，评论数已达 105 条，反映出用户对跨平台使用指南的强烈需求。多个"Show & Tell"项目展示了生态系统的日益成熟，包括 PiTask（原生 macOS 客户端）和 pi-stack（面向本地模型的虚拟内存运行时）。

---

## 版本发布

过去 24 小时内无新版本发布。

---

## 热门议题

| # | 议题 | 要点 | 社区反馈 |
|---|-------|------------|-------------------|
| [#7547](https://github.com/earendil-works/pi/issues/7547) | **[Windows] 在 Windows 上如何使用 Pi？** | 活跃讨论 Windows 使用模式与痛点；105 条评论 | 高参与度；社区寻求明确的 Windows 工作流支持方案 |
| [#10956](https://github.com/earendil-works/pi/issues/10956) | `cacheWarming: "idle"` 在自定义消息时静默停止 | 扩展处理 `turn_end` 并压缩消息时，缓存预热永不触发；507 个事件全部概率为 1 | 影响生产环境用户；根因已定位到 `cacheCon` 处理逻辑 |
| [#9656](https://github.com/earendil-works/pi/issues/9656) | 鼠标滚轮滚动的是提示词历史而非对话记录（Windows + Zellij） | 全屏 + Zellij + Alacritty 导致滚动行为异常；直接使用终端正常 | 仅在特定多路复用器配置下可复现；17 条评论 |
| [#12150](https://github.com/earendil-works/pi/issues/12150) | 无效的 codemode 调用会污染会话状态 | 畸形工具调用 `{ "": "" }` 在本地正确拒绝，但可能影响会话状态 | 8 条评论；存在潜在状态损坏风险 |
| [#10536](https://github.com/earendil-works/pi/issues/10536) | 缓存预热在虚拟模型下停止 | 使用 `registerVirtualModel` 的会话永不刷新缓存预热 | 扩展路由用户受影响；5 条评论 |
| [#12651](https://github.com/earendil-works/pi/issues/12651) | 从 MCP 服务器加载技能 | 提议支持 MCP 技能扩展（`io.modelcontextprotocol/skills`） | 8 👍；将 MCP 生态桥接到 Pi 技能系统 |
| [#11552](https://github.com/earendil-works/pi/issues/11552) | 优雅处理不支持的工具结果图片格式 | 在提交前验证不支持的 MIME 类型；提供文本回退方案 | 提议核心增强；有贡献者准备提 PR |
| [#13258](https://github.com/earendil-works/pi/issues/13258) | 运行时边界处的持久化扩展工作 | 请求 Durable 即使在运行失败或 Stop 时也等待扩展工作完成 | 启用 Git 快照撤销/重做类扩展 |
| [#13485](https://github.com/earendil-works/pi/issues/13485) | `mcp.json` 支持 headers 和 OAuth 客户端 | 请求声明式 MCP 服务器配置，支持 `headers` 中的 `!command` 值 | 使 Roam 与 CLI MCP 配置能力对齐 |
| [#13484](https://github.com/earendil-works/pi/issues/13484) | 让插件打开运行命令的终端 | 插件 API 为按键绑定打开 Terminals 面板（如 neovim） | 2 条评论；增强扩展性 |

---

## 重要 PR 进展

| # | PR | 摘要 | 状态 |
|---|-----|---------|--------|
| [#13590](https://github.com/earendil-works/pi/pull/13590) | `chore(pi-roam): bump elanor-react to 0.3.2` | 升级依赖，修复减少动画模式的流式处理问题 | 已关闭 |
| [#13582](https://github.com/earendil-works/pi/pull/13582) | `fix(pi-roam): skip answer footer fade with reduced motion` | 启用减少动画时，复制/引用/时间戳立即显示 | 已关闭 |
| [#13580](https://github.com/earendil-works/pi/pull/13580) | `fix(pi-roam): update elanor-markdown to 0.3.1` | 固定 `marked-cjk-friendly` 为 0.1.3 版本；修复加粗/斜体渲染 | 已关闭 |
| [#13566](https://github.com/earendil-works/pi/pull/13566) | `feat(pi-roam): list Radius and OpenRouter first` | 在添加对话框中优先排列推荐提供商 | 已关闭 |
| [#13565](https://github.com/earendil-works/pi/pull/13565) | `feat(pi-roam): support interface sort keys` | 为 `InterfaceHeading` 添加 `sortKey` 排序支持，实现可自定义排序 | 已关闭 |
| [#13430](https://github.com/earendil-works/pi/pull/13430) | `feat(pi-roam): narrow composer shows context as bar alone` | 在窄屏 composer（<40rem）隐藏 token 计数，打造更简洁的移动端 UI | 已关闭 |
| [#13559](https://github.com/earendil-works/pi/pull/13559) | `fix(pi-roam): guard key after input method composition` | 防止 IME 组合键触发误报的发送/排队操作 | 已关闭 |
| [#13554](https://github.com/earendil-works/pi/pull/13554) | `fix(pi-roam): ignore IME Enter and Escape keys` | 处理所有输入框中 WebKit `compositionend` 边界情况 | 进行中 |
| [#13603](https://github.com/earendil-works/pi/pull/13603) | `feat(timeouts): make hard-coded timeouts configurable` | 使启动/请求超时可配置；解决凭据命令延迟问题 | 已关闭 |
| [#9157](https://github.com/earendil-works/pi/pull/9157) | `fix(coding-agent): render session tree search cursor` | 在 Session Tree 搜索输入框中为 Type 添加光标块 | 已关闭 |

---

## 热门讨论

### Show & Tell

| # | 讨论 | 摘要 |
|---|-------------|---------|
| [#13553](https://github.com/earendil-works/pi/discussions/13553) | **PiTask — 原生 macOS（SwiftUI）任务工作空间** | 基于 `pi --mode rpc` 构建的纯原生 macOS 客户端，内置多智能体工作流任务测试框架 |
| [#13429](https://github.com/earendil-works/pi/discussions/13429) | **一个让编码智能体证明自己跑了测试的测试框架** | 验证退出码和审批关卡的模板测试框架；将"完成"转化为机器可判定的结果 |
| [#13241](https://github.com/earendil-works/pi/discussions/13241) | **pi-stack — 面向本地模型的虚拟内存运行时** | 自托管栈，使本地编码智能体在数小时长的会话中保持工作 |
| [#10432](https://github.com/earendil-works/pi/discussions/10432) | **Threshold — 以项目根目录为中心的测试框架** | 在独立 Pi 会话间延续项目工作的本地测试框架，带检查点功能 |
| [#13581](https://github.com/earendil-works/pi/discussions/13581) | **PressPlot v0.2.1 — 将 SVG 图表引擎作为 Pi 包** | 零依赖的确定性图表/信息图引擎，带原生 Pi 包入口点 |

### Ideas / 功能需求

| # | 讨论 | 摘要 |
|---|-------------|---------|
| [#3373](https://github.com/earendil-works/pi/discussions/3373) | **你都喜欢哪些插件/扩展？** | 社区插件偏好讨论帖；22 条评论，9 👍 |
| [#1452](https://github.com/earendil-works/pi/discussions/1452) | **如何将框架移植到 pi？** | 关于复刻"搞定事情"工作流编排的讨论 |
| [#13575](https://github.com/earendil-works/pi/discussions/13575) | **在群聊中使用 Pi 会话，历史消息可能变化** | 关于 Telegram 集成中会话管理边界的问题 |
| [#277](https://github.com/earendil-works/pi/discussions/277) | **Leash – 阻断危险命令的安全钩子** | 文件系统访问沙箱安全钩子；阻止破坏性 git 操作 |

### 技术深潜

| # | 讨论 | 摘要 |
|---|-------------|---------|
| [#13275](https://github.com/earendil-works/pi/discussions/13275) | **pi-n — 智能体如何在没有监督模型的情况下传递代码** | 编译模式方案，每个智能体直接获得决策/标准；避免摘要 token 消耗 |

---

## 功能需求趋势

1. **增强 MCP 集成** — 社区呼吁 MCP 技能加载（#12651）、`mcp.json` header 支持（#13485）以及 OAuth 客户端配置
2. **持久化扩展生命周期** — 强烈需求扩展工作即使在运行失败时也能在运行时边界执行（#13258）
3. **UI/无障碍改进** — 多项 PR 解决减少动画模式、IME 处理和窄屏 composer 布局问题
4. **跨平台完善** — Windows 支持说明（#7547）、Zellij 兼容性（#9656）、Docker 主机绑定（#13534）
5. **会话管理 API** — 可控压缩（#13584）、分页文件发现（#13586）和会话树搜索（#9157）的需求
6. **工具结果处理** — 可恢复的图片格式验证（#11552）和 codemode 健壮性（#12150）
7. **提供商/模型增强** — 模型变体处理、OpenAI OAuth 选择器修复（#10683）和模型白名单更新（#13204）

---

## 开发者痛点

1. **Windows 开发者体验** — 支持的工作流缺乏明确指导造成困扰；社区呼吁整合文档（#7547，105 条评论）
2. **缓存预热边界情况** — `cacheWarming: "idle"` 在虚拟模型、自定义消息或压缩上下文中静默失效（#10956、#10536）
3. **IME 输入处理** — WebKit 组合事件导致多个输入框出现误报按键触发（#13559、#13554）
4. **macOS 上的插件安装** — npm 插件因打包运行时缺少 npm 而安装失败；变通方案需要 PATH 访问权限（#13504）
5. **减少动画模式行为** — 流式文本在完成前隐藏与无障碍设计意图相悖；近期 PR 已修复（#13576、#13590）
6. **Markdown 渲染回退** — 1.11.0 版本开始 Obsidian/Zed/VSCode/Cursor 链接无法点击（#13570）
7. **硬编码超时** — 凭据命令超过 10 秒超时导致提供商消失；现已可配置（#13603）
8. **IME 组合竞态** — 输入法组合在首次按键后导致光标跳位（#13528）

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate the content while maintaining all Markdown structure
2. Keep URLs, link targets, code spans, numbers, dates as-is
3. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in original form
4. Keep issue/PR references as-is
5. Use natural technical Chinese, not literal word-for-word
6. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me translate this carefully while preserving the structure and using appropriate technical Chinese terminology.
</think>


# Qwen Code 社区日报 — 2026-12-24

---

## 1. 今日要点

Qwen Code 项目在 **多租户性能优化** 方面呈现强劲势头 — 三项关联提案（#20962、#21906、#21907）正推进一套以测量为先的计划，旨在解决托管智能体服务器在负载下的会话锁争用和公平调度问题。CI 方面，E2E 测试和托管智能体闸门的多处 gate 失败正在引发密集的分诊排查，而 Web Shell 团队正在 initial dogfooding 后积极精简实验性 Goal Stages 界面的代码体量。

---

## 2. 版本发布

**过去 24 小时内无新版本发布。**

---

## 3. 热门 Issue

| # | 标题 | 为何重要 | 社区反响 |
|---|-------|----------|----------|
| [#20783](https://github.com/QwenLM/qwen-code/issues/20783) | **Main CI failed: E2E Tests** | 讨论量最高的 issue（139 条评论），报告了一次临时性 E2E 测试失败，后续 run 已覆盖，但暴露了更广泛的 CI 可靠性问题。 | Bot 正在进行主动分诊；社区关注回归模式。 |
| [#21166](https://github.com/QwenLM/qwen-code/issues/21166) | **Main CI failed: Managed Agent gate** | 持续的托管智能体 gate 失败（66 条评论），`ManagedWorkspaceAdmissionTest` 受影响，疑似信任模型或准入逻辑存在不稳定因素。 | 高优先级；已加 needs-triage 标签；多个 CI run 受影响。 |
| [#20962](https://github.com/QwenLM/qwen-code/issues/20962) | **proposal: load-test per-Turn Session locks** | 提出多会话负载测试方案，以识别高并发下的行锁和连接池饱和点 — 是整个托管智能体性能路线图的基础。 | 强烈关注（61 条评论）；与另外两个提案（#21906、#21907）对齐。 |
| [#21906](https://github.com/QwenLM/qwen-code/issues/21906) | **proposal: schedule Hosted Turns fairly across tenants** | P1 功能请求，确保大租户突发批次期间小租户仍能保持响应 — 直接解决多租户公平性问题。 | 活跃讨论中；与 #20962 的测量计划绑定。 |
| [#21902](https://github.com/QwenLM/qwen-code/issues/21902) | **Bun AOT Preview Stage 2** | Linux x64 Bun AOT 预览版的续篇；请求 CI 防护栏、压缩包体积优化以及 macOS ARM64 等多平台扩展。 | 社区驱动；多位贡献者参与。 |
| [#11847](https://github.com/QwenLM/qwen-code/issues/11847) | **Session recap always generated in English** | 长期存在的 i18n 缺口 — `recap:` 摘要会忽略用户会话语言，始终以英文生成 — 目前已关闭，说明问题已解决。 | 已修复并关闭；用户满意度明显。 |
| [#21805](https://github.com/QwenLM/qwen-code/issues/21805) | **Feature request: chunked compaction** | 请求在 `ChatCompressionService` 中增加历史超上下文窗口时的分块压缩路径 — 对长时会话编码至关重要。 | 功能请求；技术范围明确；正在讨论中。 |
| [#21886](https://github.com/QwenLM/qwen-code/issues/21886) | **Background task notifications delivered to wrong session** | 会话隔离 bug — `<task-notification>` turn 跨越项目边界泄露 — 数据完整性问题。 | P2 优先级；needs-information 状态；已提供可复现场景。 |
| [#22193](https://github.com/QwenLM/qwen-code/issues/22193) | **chore: simplify and slim down experimental Goal Stages UI** | Goal Stages 检查器的 dogfooding 后清理 — #22115 添加的约 9,690 行代码正在接受模块化审查。 | 可直接执行；配套 PR #22207 已开放。 |
| [#22198](https://github.com/QwenLM/qwen-code/issues/22198) | **bug: session triage sends batches after workspace trust revocation** | 安全敏感型 bug — 工作区信任被撤销后 `qwen serve` 继续向模型分发批次 — 可能导致上下文泄漏。 | P2 安全漏洞；当日开放，复现步骤清晰。 |

---

## 4. 关键 PR 进展

| # | 标题 | 变更内容 | 状态 |
|---|-------|----------|------|
| [#21898](https://github.com/QwenLM/qwen-code/pull/21898) | **feat(serve): add scheduled task webhook triggers, delivery logs, and starter templates** | 为定时任务引入基于 webhook 的触发支持，附带投递日志和常见模式启动模板。 | Open；活跃开发中。 |
| [#21974](https://github.com/QwenLM/qwen-code/pull/21974) | **feat(inbox): add read-only-workspace tool ceiling for private restricted turns** | Event Inbox 栈的第二阶段；在受限 turn 中对只读工作区强制执行工具上限，提升安全隔离性。 | Open；分栈 PR。 |
| [#21946](https://github.com/QwenLM/qwen-code/pull/21946) | **feat(serve,sdk,web-shell): improve PR conflict detection, preflight, pre-compression, and prompt alignment** | 横跨 CLI、SDK 和 Web Shell 的 PR 冲突体验综合改进 — 覆盖 preflight 检查、预压缩和提示词对齐。 | Open；large-test-approved。 |
| [#22046](https://github.com/QwenLM/qwen-code/pull/22046) | **feat(serve,cli): add opt-in managed-local worker-gateway launcher** | 新增可选的托管本地 worker-gateway 监护进程，包含整洁的生命周期接线和增强的状态展示。 | Open；与 #22081 协同。 |
| [#22081](https://github.com/QwenLM/qwen-code/pull/22081) | **fix(worker-gateway): harden reply status clamping, poll connectionId, CLI env validation** | 对抗性审计中发现的五个边界故障进行 NAT worker-gateway 后期加固。 | Open；关键稳定性修复。 |
| [#22195](https://github.com/QwenLM/qwen-code/pull/22195) | **fix(ci): pin verify proxy from workflow_sha and enable OpenAI pool on pr-review** | 修复分栈 PR 上的 proxy 版本偏移问题；扩展经校验的 OpenAI 池路由，429 时自动 failover 到 PR review 通道。 | Open；CI 可靠性改进。 |
| [#22206](https://github.com/QwenLM/qwen-code/pull/22206) | **feat(bun-aot): add signed and notarized macOS arm64 preview release lane** | 将 Bun AOT 预览版发布工作流扩展到签名并经 Apple 公证的 macOS ARM64 产物，与现有 Linux 构建并行。 | Open；平台扩展。 |
| [#22207](https://github.com/QwenLM/qwen-code/pull/22207) | **chore(web-shell): simplify and slim down experimental Goal Stages UI** | 将四标签页 Goal 检查器提取为独立模块；降低耦合度，不改变用户可见行为。 | Open；已 self-reviewed。 |
| [#21766](https://github.com/QwenLM/qwen-code/pull/21766) | **feat(managed-agent): support session worktrees on SSH_LOCAL storage** | 在配置的 Linux 和 macOS SSH 远程端上启用隔离的 per-session Git worktree，附带实时视觉验证。 | Open；提供了有力的视觉证据。 |
| [#22188](https://github.com/QwenLM/qwen-code/pull/22188) | **feat(web-shell): add reply selection quote chips and source jump** | 新增轻量级引用卡片交互：在任意已完成回复中选中文本，点击 **Quote**，发送一条自包含的引用内容给模型。 | Open；用户体验增强。 |

---

## 5. 热门讨论

*数据源中未提供讨论数据。*

---

## 6. 功能请求趋势

基于过去 24 小时的 issue 和 PR 活动，以下主题占据主导：

| 趋势 | 描述 | 证据 |
|-------|------|------|
| **托管智能体多租户性能** | 一项协调行动（3 个关联提案），旨在测量并降低突发批次期间的锁争用、连接池等待和调度不公平现象。 | [#20962](https://github.com/QwenLM/qwen-code/issues/20962), [#21906](https://github.com/QwenLM/qwen-code/issues/21906), [#21907](https://github.com/QwenLM/qwen-code/issues/21907), [#22042](https://github.com/QwenLM/qwen-code/issues/22042), [#22043](https://github.com/QwenLM/qwen-code/issues/22043) |
| **Bun AOT 多平台推广** | Linux x64 Bun AOT 预览版已通过 P0/P1 认证；Stage 2 新增 CI 防护栏、压缩包体积限制和 macOS ARM64 支持。 | [#21902](https://github.com/QwenLM/qwen-code/issues/21902), [#22206](https://github.com/QwenLM/qwen-code/pull/22206) |
| **Event Inbox 体验** | 大型分栈 PR 链（6+ 层），新增只读 AI 抽屉、行为记录、受限线程创建和有界历史回填功能。 | [#21981](https://github.com/QwenLM/qwen-code/pull/21981), [#21974](https://github.com/QwenLM/qwen-code/pull/21974), [#21960](https://github.com/QwenLM/qwen-code/pull/21960), [#22119](https://github.com/QwenLM/qwen-code/pull/22119) |
| **记忆与上下文管理** | 请求分块历史压缩、稳定提取窗口，以及防止只增不减的 run-log 无限膨胀。 | [#21805](https://github.com/QwenLM/qwen-code/issues/21805), [#22142](https://github.com/QwenLM/qwen-code/issues/22142), [#21638](https://github.com/QwenLM/qwen-code/issues/21638) |
| **Web Shell 体验打磨** | 实验性 UI 表面的 dogfooding 后清理、引用卡片交互、worktree 会话可移植性和智能体团队面板。 | [#22193](https://github.com/QwenLM/qwen-code/issues/22193), [#22207](https://github.com/QwenLM/qwen-code/pull/22207), [#22205](https://github.com/QwenLM/qwen-code/issues/22205), [#22188](https://github.com/QwenLM/qwen-code/pull/22188) |
| **CLI/serve 模块化拆分** | 持续推进将 `qwen serve` 提取为独立包的行动，以降低 CLI 包的耦合度。 | [#19476](https://github.com/QwenLM/qwen-code/issues/19476) |

---

## 7. 开发者痛点

| 痛点 | 出现频率 | 影响 |
|------|----------|------|
| **CI gate 不稳定** | 高 — 过去 24 小时内多处失败（#20783、#21166、#22071、#22101） | 阻塞合并；浪费 CI 分钟；动摇主分支信心。 |
| **托管智能体负载下锁争用** | 高 — 5+ 个关联 issue/PR | 降低多租户响应能力；需先完成测量才能落地修复。 |
| **MCP 服务器重新注册后从开放会话中移除工具** | [#22146](https://github.com/QwenLM/qwen-code/issues/22146) | 静默故障：重新启用后工具消失，无任何报错。 |
| **后台任务通知跨会话边界投递** | [#21886](https://github.com/QwenLM/qwen-code/issues/21886) | 数据完整性问题；任务输出被记录到错误的项目中。 |
| **Web Shell 在 4–5 个分屏时耗尽连接池** | [#13908](https://github.com/QwenLM/qwen-code/issues/13908) | 限制依赖分屏视图的重度用户生产力。 |
| **Inbox 在 Anthropic 兼容代理上 Bearer 认证失败** | [#22200](https://github.com/QwenLM/qwen-code/issues/22200) | 阻止第三方代理用户使用 Inbox；认证头硬编码为 `x-api-key`。 |
| **信任撤销后会话分诊继续发送批次** | [#22198](https://github.com/QwenLM/qwen-code/issues/22198) | 安全风险：信任撤销后工作区上下文仍被发送给模型。 |
| **CI review-pr 检查失败但不显示具体失败步骤** | [#15447](https://github.com/QwenLM/qwen-code/issues/15447) | CI 状态具有误导性；在 runner 上留下 `.qwen/tmp/review-pr-*` 产物。 |

---

*本日报数据来源：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) 仓库，2026-12-24。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*