# AI CLI 工具社区动态日报 2026-12-09

> 生成时间: 2026-12-09 07:03 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through the document carefully and translate it while following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Issue/PR references stay as-is
6. Use natural technical Chinese register

Let me translate section by section:

**Title and date:**
Cross-Tool Ecosystem Comparison Report
跨工具生态系统对比报告

Date: December 9, 2026
日期：2026年12月9日

Scope: Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Qwen Code · Pi
范围：Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Qwen Code · Pi

**Section 1: Ecosystem Overview**
The AI CLI tools landscape on December 9, 2026 reflects a mature but rapidly evolving market segment. All six major tools are actively iterating on multi-agent orchestration, MCP ecosystem expansion, and session state management—core capabilities that define next-generation developer tooling. Enterprise features (admin controls, SSO integration, organization-wide policies) are now table stakes across Claude Code, Codex, and Copilot CLI, while OpenCode, Gemini CLI, Qwen Code, and Pi target power users and self-hosted deployments with stronger emphasis on extensibility and local execution. The community is coalescing around shared technical challenges—loop detection, context window management, MCP security hardening, and cross-platform reliability—that transcend vendor boundaries.


2026年12月9日的AI CLI工具生态呈现成熟但快速迭代的状态。六大主流工具都在积极推进多Agent编排、MCP生态扩展和会话状态管理——这些核心能力定义了下一代开发者工具的企业级特性（管理控制、SSO集成、组织级策略）已在Claude Code、Codex和Copilot CLI中成为标配，而OpenCode、Gemini CLI、Qwen Code和Pi则面向追求可扩展性和本地执行能力的高级用户和自托管部署场景。社区正在围绕共同的技术挑战——循环检测、上下文窗口管理、MCP安全加固和跨平台可靠性——展开讨论，这些问题跨越了不同厂商的边界。

**Section 2: Activity Comparison**
Activity Comparison
活动对比

The activity table follows - let me translate it:

| 工具 | Issues (总计 / 今日新增) | PRs (开放 / 今日关闭) | Discussions | Releases (24小时) | 发布节奏 |
|------|--------------------------|--------------------------|-------------|----------------|-----------------|
| **Claude Code** | 50 / ~6 | 2 / 0 | 暂无 | v2.1.340 | 每两周稳定版 |
| **OpenAI Codex** | 50 / ~8 | 20 / 5 | 活跃中 (Ideas, Q&A, Show & Tell) | v0.175.0 + v0.176–177 alpha | 每周稳定版 + 滚动alpha |
| **Gemini CLI** | 50 / ~4 | 7 / 13 | 暂无 | v0.74.0-preview.0, v0.73.0 | 每周预览版 + 每夜构建 |
| **GitHub Copilot CLI** | 50 / ~4 | 2 / 0 | 暂无 | v1.0.124-0 through -3 | 微版本发布 (24小时内4个) |
| **OpenCode** | 24 / ~10 | 5 / 8 | 活跃中 (Ideas, Q&A, Show & Tell) | v2.5.0, opencode-native v0.1.0-preview.3 | 每两周 |
| **Qwen Code** | ~30 / ~5 | 20+ / 10+ | 暂无 | v0.29.7 | 每周稳定版 |
| **Pi** | 24 / 8 | 2 / 8 | 活跃中 (Ideas, Show & Tell) | 无 | 零星发布 |

The table continues with additional tools and their activity metrics across the same dimensions of issues, pull requests, discussions, and release cadence. The last section notes that these repositories don't use Discussions as their primary community channel—Claude Code, Gemini CLI, Copilot CLI, and Qwen Code route community feedback through GitHub Issues and external platforms instead. GitHub Copilot CLI shows the highest velocity with 4 micro-releases in 24 hours, while OpenAI Codex leads in PR activity with 20+ merged today and Gemini CLI reviewed 20 PRs. Pi has the fastest issue closure rate at 21 of 24 today, but Claude Code's MCP server process leak from June remains unresolved despite 78 comments. OpenAI Codex's similar issue also dates to June with no resolution yet.

Several capability needs emerge across three or more tools: loop detection and guardrails appear in Claude Code's issue #114161 around adaptive thinking across 108 requests, and in OpenCode's issues #45442 and #68563 involving 364 identical subagent calls and auto-compaction livelock. Gemini CLI's #21409 shows generalist agent hangs on folder creation, while Pi's #12935 addresses length stop behavior settling prematurely instead of retrying. MCP ecosystem expansion and security needs are evident in Claude Code's #98256 on MCP elicitation auto-declined in VSCode and OpenAI Codex's #3772 on authenticated MCP registry reads for enterprises.

OpenAI Codex's #19414 (Copilot) and Qwen Code's #19510 both highlight MCP approval gate bypass risks and wildcard exclusion issues. Session state management shows Claude Code's #108942 hiding chat history after compaction, Codex's #61655 resolving stale Git HEAD in cloud workspaces, Gemini CLI's #22745 for AST-aware file operations, OpenCode's #19232 for hosted Turns dispatch backlog leaks, Pi's #12928 for auto-compaction failures with smaller-context models, and Qwen Code's #19580 for hosted Sessions failures on mass reopen. Multi-agent orchestration needs appear in Codex's #64264 for long-running conversation tracking and #64787 for `/handover` context transfer, Pi's #12906 for durable multi-agent clusters on pi-durable, OpenCode's #45278 for payment decline impacts, Claude Code's #115696 for shared repo-level context across Projects, and Claude Code's #98220 for `skillOverrides` disabling plugin skills. Platform-specific reliability issues affect Windows with Claude Code, OpenAI Codex, Copilot CLI, Qwen Code, and OpenCode around sandbox exit codes, long path handling, renderer freezes, and Credential Manager flooding; macOS with Claude Code, Gemini CLI, and OpenAI Codex around GUI app SIGABRT in sandbox and iOS message delivery; and Linux/Wayland with Claude Code and Gemini CLI around browser subagent failures and permission dialog rendering. Linux/WSL also has issues with OpenAI Codex and Copilot CLI around SSH config ownership checks and PATH resolution.

For Claude Code, the target audience is enterprise teams on Vertex AI and developers prioritizing reasoning quality over speed, with technical focus on admin policy controls like `lockedEffortLevel`, Google SSO for managed deployments, VSCode extension depth, and Project-level shared context. The differentiation lies in the strongest enterprise admin controls and best Vertex AI ecosystem integration, though weaknesses include MCP ecosystem lagging behind Codex, VSCode-only focus excluding terminal-first users, and critical bugs with multi-month resolution times. OpenAI Codex targets developers in the OpenAI/ChatGPT ecosystem prioritizing speed and broad model support, with technical focus on cloud execution via `exec --cloud`, authenticated MCP registry, TUI polish, Vim mode, and cross-platform clipboard. The differentiation is the most active community discussions, broadest MCP server catalog, strongest CLI-first UX evolution, and rapid alpha/beta cadence.

Gemini CLI serves Google Cloud ecosystem developers and local-model enthusiasts supporting llama.cpp, with technical focus on per-tool-call timeouts, MCP OAuth security, abort signal propagation, skill utilization, and sandbox hardening. The strongest local/external model support and most flexible sandbox configuration differentiate it, though generalist agent reliability and subagent context reporting remain challenges. GitHub Copilot CLI targets GitHub users already in the Copilot ecosystem prioritizing VS Code integration, with technical focus on voice dictation, Computer Use on Linux, platform-specific sandbox rules, MCP OAuth, and Assistant notes in timeline. The tightest GitHub integration, fastest micro-release cadence, and first-mover Computer Use on Linux feature provide differentiation.

OpenCode targets power users seeking self-hosted, plugin-extensible CLI with Claude Code compatibility, with technical focus on Agent Plugins standard, connection pooling for remote MCP, native Rust terminal client, and session state durability. The vendor-neutral Agent Plugins standard adoption, open-source with self-hosting options, native Rust client for lean deployments, and ACP protocol support in discussions differentiate it, though security issues need faster response. Qwen Code serves developers in the Qwen/DashScope ecosystem prioritizing cost efficiency via self-hosted models, with technical focus on SIMD-accelerated session scanning, incremental append indexing, streaming delta normalization, conditional hook execution, and CI/CD pipeline optimization. The strongest performance optimization culture and comprehensive MCP configuration differentiate it, though CI pipeline instability needs addressing.

Pi targets researchers and power users wanting highly extensible, Rust-based CLI with durability primitives and ACP protocol interest, with technical focus on durable multi-agent sessions, pi-durable framework, external account plugin architecture, and Claude Agent provider migration. The ACP community interest, highest issue-closure rate, and external account plugin system differentiate it, though smaller community needs growth. Community momentum and maturity vary across these tools, with OpenAI Codex showing highest velocity through active discussions, alpha/beta tracks, and 20+ PRs daily alongside 50 issues, while Claude Code maintains steady cadence with regular stable releases and active issue triage. Gemini CLI, GitHub Copilot CLI, and OpenCode round out the ecosystem with their own release patterns and engagement levels. | 活跃中 (Ideas, Show & Tell) | 安全漏洞（审批门绕过）需要更快响应 | 活跃中 (Ideas, Show & Tell) | 需关注审批门安全修复 |

不同工具在发布质量上存在差异。Claude Code和OpenAI Codex的发布说明最完善，提供详细的特性表格和迁移指南，而Gemini CLI、GitHub Copilot CLI和OpenCode的文档相对简洁，Qwen Code和Pi的发布说明则较为基础，缺少迁移指导。行业趋势显示多代理编排、上下文管理和工具调用精度是当前的主要发展方向。

MCP已演变为第一类平台，每个工具都在处理MCP认证、认证流程和连接池配置。企业控制正在成为标准配置，Claude Code、Codex和Copilot CLI已具备相关能力。多代理会话管理仍面临挑战，而流式传输和提供商兼容性仍存在脆弱性。平台特定的沙箱隔离仍是持续挑战，Windows、Linux/WSL和macOS的沙箱行为差异显著。开发者体验优化（包括语音输入、Vim模式等）已成为新的竞争维度。

跨工具协议兴趣浓厚，Pi社区对ACP的强烈兴趣以及OpenCode的讨论表明社区对厂商锁定感到不满。安全问题正成为焦点，因为恶意评论伪装成bug修复的情况有所增加。需要将这些趋势信号整理成一份连贯的行业报告。
</think>


# 跨工具生态系统对比报告

**日期：** 2026年12月9日
**范围：** Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Qwen Code · Pi

---

## 1. 生态系统概览

2026年12月9日的 AI CLI 工具生态呈现成熟但快速迭代的状态。六大主流工具都在积极推进多Agent编排、MCP生态扩展和会话状态管理——这些核心能力定义了下一代开发者工具的企业级特性（管理控制、SSO集成、组织级策略）已在 Claude Code、Codex 和 Copilot CLI 中成为标配，而 OpenCode、Gemini CLI、Qwen Code 和 Pi 则面向追求可扩展性和本地执行能力的高级用户和自托管部署场景。社区正在围绕共同的技术挑战——循环检测、上下文窗口管理、MCP安全加固和跨平台可靠性——展开讨论，这些问题跨越了不同厂商的边界。

---

## 2. 活动对比

| 工具 | Issues（总计 / 今日新增） | PRs（开放 / 今日关闭） | Discussions | Releases（24小时） | 发布节奏 |
|------|--------------------------|--------------------------|-------------|----------------|-----------------|
| **Claude Code** | 50 / ~6 | 2 / 0 | N/A* | v2.1.340 | 双周稳定版 |
| **OpenAI Codex** | 50 / ~8 | 20 / 5 | 活跃中（Ideas、Q&A、Show & Tell） | v0.175.0 + v0.176–177 alpha | 每周稳定版 + 滚动 alpha |
| **Gemini CLI** | 50 / ~4 | 7 / 13 | N/A* | v0.74.0-preview.0, v0.73.0 | 每周预览版 + 每日构建 |
| **GitHub Copilot CLI** | 50 / ~4 | 2 / 0 | N/A* | v1.0.124-0 through -3 | 微版本发布（24小时内4个） |
| **OpenCode** | 24 / ~10 | 5 / 8 | 活跃中（Ideas、Q&A、Show & Tell） | v2.5.0, opencode-native v0.1.0-preview.3 | 双周 |
| **Qwen Code** | ~30 / ~5 | 20+ / 10+ | N/A* | v0.29.7 | 每周稳定版 |
| **Pi** | 24 / 8 | 2 / 8 | 活跃中（Ideas、Show & Tell） | 无 | 零星发布 |

*这些仓库不使用 Discussions 作为社区沟通渠道。Claude Code、Gemini CLI、Copilot CLI 和 Qwen Code 通过 GitHub Issues 和外部论坛处理社区反馈，而非 Discussions。

**关键观察：**

- **速度最快：** GitHub Copilot CLI（24小时内发布4个微版本）、OpenAI Codex（今日合并20+个PR）、Gemini CLI（今日审阅20个PR）
- **讨论最活跃：** OpenAI Codex、OpenCode 和 Pi 在 Issues 之外维护着活跃的 Discussions 论坛——这是这些工具的主要反馈渠道
- **Issue 关闭最快：** Pi 今日关闭了24个 Issue 中的21个，显示出极高的分类响应速度
- **解决最慢：** Claude Code 的 MCP 服务器进程泄漏问题（#30408）自6月起开放，78条评论，仍未解决；OpenAI Codex 的类似问题（#30408）同样始于6月

---

## 3. 共同的功能方向

以下能力需求出现在三个或更多工具社区中，代表了真正的生态系统级需求，而非孤立请求：

### A. 循环检测与防护机制

| 工具 | Issue | 详情 |
|------|-------|---------|
| Claude Code | #114161 | Adaptive thinking 在108次请求中从未触发 |
| OpenCode | #45442 | 子Agent在50分钟内发出364次相同的工具调用 |
| OpenCode | #68563 | 自动压缩陷入活锁，执行23次压缩却产生0次编辑 |
| Gemini CLI | #21409 | 通才Agent在创建文件夹时无限挂起 |
| Pi | #12935 | 长度停止条件低于 maxTokens 时直接判定完成而非重试 |

**共同需求：** 每个会话和子Agent的步骤预算配置、可配置的循环检测阈值，以及针对可恢复性长度终止的恢复策略。

### B. MCP 生态扩展与安全

| 工具 | Issue | 详情 |
|------|-------|---------|
| Claude Code | #98256 | VSCode 中 MCP 询问被自动拒绝 |
| OpenAI Codex | #3772 | 企业级认证 MCP 注册表读取 |
| OpenAI Codex | #19414（Copilot） | 子Agent定义可绕过 MCP 审批门 |
| OpenCode | #40993 | Agent Plugins 标准支持（已合并） |
| Gemini CLI | #19873 | 借助模型 bash 亲和性的零依赖 OS 沙箱 |
| Qwen Code | #19510 | 通配符排除导致内置 MCP 服务器被禁用 |

**共同需求：** 标准化的插件打包、认证注册表访问、OAuth 令牌生命周期安全以及 MCP 认证的主机白名单。OpenCode v2.5.0 已通过远程 MCP 连接池解决了部分需求。

### C. 会话状态与上下文管理

| 工具 | Issue | 详情 |
|------|-------|---------|
| Claude Code | #108942 | `/compact` 隐藏了更早的聊天历史 |
| OpenAI Codex | #61655 | 云工作区解决了过时的 Git HEAD 问题 |
| Gemini CLI | #22745 | AST感知的文件操作以减少上下文膨胀 |
| OpenCode | #19232 | Hosted Turns 分派积压泄漏 |
| Pi | #12928 | 切换到更小上下文模型后自动压缩失败 |
| Qwen Code | #19580 | 大量重新打开时 Hosted Sessions 失败 |

**共同需求：** 支持模型感知的多次上下文压缩、会话状态导出/导入、子Agent生命周期隔离以及从快照恢复的可靠性。

### D. 多Agent编排

| 工具 | Issue | 详情 |
|------|-------|---------|
| OpenAI Codex | #64264 | 保持长时间运行的对话在轨道上 |
| OpenAI Codex | #64787 | 用于上下文转移的 `/handover` 命令 |
| Pi | #12906 | 在 pi-durable 上的持久化多Agent集群 |
| OpenCode | #45278 | 支付被拒绝——影响订阅可靠性 |
| Claude Code | #115696 | Projects 间共享仓库级上下文 |
| Claude Code | #98220 | `skillOverrides` 用于禁用插件技能 |

**共同需求：** 明确的上下文交接、共享项目级上下文边界、每个Agent的资源隔离以及分层任务分解。

### E. 平台特定可靠性

| 平台 | 受影响工具 | Issues |
|----------|---------------|--------|
| Windows | Claude Code、OpenAI Codex、Copilot CLI、Qwen Code、OpenCode | 沙箱退出码、长路径处理、渲染器冻结、凭据管理器泛滥 |
| macOS | Claude Code、Gemini CLI、OpenAI Codex | GUI 应用在沙箱中 SIGABRT、iOS 消息传递 |
| Linux/Wayland | Claude Code、Gemini CLI | 浏览器子Agent失败、权限对话框渲染 |
| Linux/WSL | OpenAI Codex、Copilot CLI | SSH 配置所有权检查、PATH 解析 |

**共同需求：** 平台特定的沙箱配置、不支持功能的优雅降级以及一致的 filesystem 规则定义。

---

## 4. 差异化分析

### Claude Code（Anthropic）

- **目标用户：** 通过 Vertex AI 使用 Claude 的企业团队；优先考虑推理质量而非速度的开发者
- **技术重点：** 管理策略控制（`lockedEffortLevel`）、Google SSO 托管部署、VSCode 扩展深度、Project 级共享上下文
- **差异化：** 最强的企业级管理控制；与 Anthropic 模型套件和 Vertex AI 生态系统的最佳集成
- **弱点：** MCP 生态落后于 Codex；聚焦 VSCode 排除了终端优先用户；关键 bug（iOS 回归、PowerPoint 数据丢失）需要数月才能解决

### OpenAI Codex（OpenAI）

- **目标用户：** 嵌入 OpenAI/ChatGPT 生态系统的开发者；优先考虑速度和广泛模型支持的开发者
- **技术重点：** 云端执行（`exec --cloud`）、认证 MCP 注册表、TUI 打磨、Vim 模式、跨平台剪贴板
- **差异化：** 最活跃的社区讨论；最广泛的 MCP 服务器目录；最强的 CLI 优先 UX 演进；快速的 alpha/beta 迭代节奏
- **弱点：** MCP 进程泄漏自6月起未解决；速率限制误报影响 Pro 用户；订阅管理 bug 损害信任

### Gemini CLI（Google）

- **目标用户：** Google Cloud 生态系统中的开发者；本地模型爱好者（llama.cpp 支持）；注重可扩展性的用户
- **技术重点：** 每个工具调用的超时、MCPOAuth 安全、中止信号传播、技能利用率、沙箱加固
- **差异化：** 最强的本地/外部模型支持；最灵活的沙箱配置；最快的 PR 关闭率（今日审阅20个 PR）
- **弱点：** 桌面应用稳定性问题；通才 Agent 可靠性；子Agent上下文报告缺口

### GitHub Copilot CLI（GitHub/Microsoft）

- **目标用户：** 已在 Copilot 生态系统中的 GitHub 用户；优先考虑 VS Code 集成而非原始 CLI 能力的开发者
- **技术重点：** 语音听写、Linux 上的 Computer Use、平台特定沙箱规则、MCPOAuth、时间线中的 Assistant 笔记
- **差异化：** 最紧密的 GitHub 集成；最快的微版本发布节奏（24小时内4个版本）；Linux 上的 Computer Use 是先发优势功能
- **弱点：** 不使用 Discussions；MCPOAuth 在 Windows 上阻止粘贴；剪贴板可靠性回归；Linux 上的密钥链支持缺口

### OpenCode（Anomaly）

- **目标用户：** 寻求自托管、可插件扩展 CLI 的高级用户；需要 Claude Code 兼容性但支持本地模型的开发者
- **技术重点：** Agent Plugins 标准、远程 MCP 连接池、原生 Rust 终端客户端、会话状态持久化
- **差异化：** 供应商中立的 Agent Plugins 标准采用；开源且支持自托管；原生 Rust 客户端适合轻量部署；讨论中涉及 ACP 协议支持
- **弱点：** 社区规模最小；支付处理问题（与代码无关但影响可持续性）；P1 安全问题（审批门绕过）需要更快响应

### Qwen Code（Alibaba/Qwen）

- **目标用户：** Qwen/DashScope 生态系统中的开发者；优先考虑通过自托管模型实现成本效率的用户
- **技术重点：** SIMD 加速的会话扫描、增量追加索引、流式增量规范化、条件 hook 执行、CI/CD 管道优化
- **差异化：** 最强的性能优化文化（SIMD、增量索引、轮询缓存）；全面的 MCP 配置；远程 Docker 运行器管理
- **弱点：** CI 管道不稳定（多个门失败，250+ 条评论）；流式增量文本丢失 bug；MCP 审批门安全问题；门失败阻止所有合并

### Pi（Earendil Works）

- **目标用户：** 希望获得高度可扩展、基于 Rust 的 CLI 且具备持久化原语和 ACP 协议兴趣的研究人员和高级用户
- **技术重点：** 持久化多Agent会话、pi-durable 框架、外部账户插件架构、Claude Agent 提供商迁移
- **差异化：** ACP（Agent Client 协议）社区兴趣强烈（58 👍）；最高的 issue 关闭率（今日21/24）；外部账户插件系统；pi-durable 框架适合研究
- **弱点：** 24小时内无发布；社区规模较小；子进程模型中的 OAuth 令牌生命周期问题；持久化睡眠-唤醒处理 bug

---

## 5. 社区势能与成熟度

### 按活动量

| 层级 | 工具 | 指标 |
|------|-------|------------|
| **第一层（高速度）** | OpenAI Codex、Gemini CLI、Qwen Code | 每日审阅/合并20+个 PR，活跃的 alpha/beta 轨道，追踪器中各有50个 issues |
| **第二层（稳定节奏）** | Claude Code、GitHub Copilot CLI、OpenCode | 定期稳定版发布，活跃的 issue 分类，有意义的 PR 吞吐量 |
| **第三层（低速度）** | Pi | 小团队，高分类响应速度，零星发布，技术深度强 |

### 按社区健康度

| 工具 | 健康信号 | 风险因素 |
|------|---------------|--------------|
| **OpenAI Codex** | 讨论活跃（Ideas、Q&A、Show & Tell）；活跃的 RFC 参与；每日20+个 PR；alpha/beta 轨道 | MCP 进程泄漏6+个月未解决；速率限制误报降低信任 |
| **Claude Code** | 企业功能参与度高；安全 PR 快速合并（#115627） | 关键 bug（iOS 回归、PowerPoint 数据丢失）未解决；P1 issues 积累 |
| **Gemini CLI** | 最快的 PR 审阅率；活跃的贡献者社区；清晰的技术路线图 | 通才 Agent 挂起；子Agent上下文报告缺口；桌面应用稳定性 |
| **GitHub Copilot CLI** | 快速微版本发布节奏；Linux 上 Computer Use 是先发优势 | MCPOAuth 阻止粘贴；剪贴板回归；Linux 密钥链缺口；不使用 Discussions |
| **OpenCode** | Agent Plugins 标准采用；原生 Rust 客户端；ACP 协议兴趣 | 安全问题（审批门绕过）；支付处理担忧；社区规模最小 |
| **Qwen Code** | 性能文化（SIMD、增量索引）；全面的功能集 | CI 管道不稳定；流式 bug；MCP 安全问题；门失败阻止所有合并 |
| **Pi** | 最高的分类响应速度；强大的架构；ACP 社区兴趣 | 24小时内无发布；OAuth 子进程脆弱性；持久化睡眠-唤醒 bug |

### 按发布质量

| 工具 | 发布说明质量 | 更新日志完整性 |
|------|----------------------|----------------------|
| **Claude Code** | 优秀 — 发布比较链接、详细的特性表格 | 高 |
| **OpenAI Codex** | 优秀 — 破坏性变更、迁移说明、bug 修复分栏 | 高 |
| **Gemini CLI** | 良好 — 特性描述含贡献者署名 | 中 |
| **GitHub Copilot CLI** | 良好 — 要点格式的特性亮点 | 中 |
| **OpenCode** | 良好 — 语义化版本控制、清晰的功能范围 | 中 |
| **Qwen Code** | 尚可 — 特性列表，无迁移指导 | 中低 |
| **Pi** | 尚可 — 基础变更描述 | 低 |

---

## 6. 趋势信号

### 从社区反馈中观察到的行业趋势

**1. MCP 作为一级平台**
MCP 不再是锦上添花的功能——它是必需的平台能力。每个工具社区都在处理 MCP 认证（OAuth、令牌轮换、主机白名单）、MCP 安全（审批门绕过）和 MCP 可扩展性（连接池、服务器生命周期）。OpenCode 采用并由 Pi 讨论的 Agent Plugins 标准表明，社区正在推动超越原始 MCP 的标准化插件打包。

**2. 企业控制已成标配**
管理控制的努力级别（Claude Code）、平台特定沙箱规则（Copilot CLI）、组织级项目上下文（Claude Code）和认证 MCP 注册表（Codex、Copilot CLI）表明，AI CLI 工具正在从个人开发者工具向企业托管基础设施转型。这与的传统开发者工具（IDE、CI 系统）从个人生产力工具向组织标准的演进轨迹一致。

**3. 多Agent会话管理仍未解决**
每个工具都有相关但不同的问题：子Agent生命周期隔离、会话交接、模型切换下的上下文压缩以及托管会话并发。没有工具有标准解决方案。这是社区讨论最活跃的领域，代表着 CLI 工具可靠性的下一个前沿。

**4. 流式传输和提供商兼容性仍然脆弱**
Qwen Code 的流式增量文本丢失 bug 和 OpenAI Codex 的速率限制误报都表明，API 兼容性层会引入微妙的回归。随着工具支持更多提供商（OpenAI、Anthropic、Google Vertex、OCI、本地 llama.cpp），提供商特定行为的组合表面积增长。这表明需要标准化的提供商兼容性测试套件。

**5. 平台特定沙箱是持续挑战**
Windows 特定问题（渲染器冻结、沙箱退出码、凭据管理器泛滥、长路径处理）同时出现在四个工具中。Linux/WSL 和 macOS 沙箱行为也存在显著差异。这表明沙箱可移植性比预期更难，每个平台都需要专门的验证基础设施。

**6. 核心循环之外的开发者体验**
语音听写（Copilot CLI）、Vim 模式（Codex）、浏览器中的 MCP 工具发现（Claude Code）和 Web Shell 改进（Qwen Code）表明，UX 打磨正成为竞争差异化因素。"功能性"和"精致"CLI 体验之间的差距正在缩小，推动工具在核心能力之外投资交互质量。

**7. 跨工具协议兴趣**
Pi 对 ACP（Agent Client 协议）的强烈社区兴趣（58 👍）以及 OpenCode 关于 ACP 兼容性的讨论表明，社区对供应商锁定感到不满。编辑器与 Agent 通信的标准化协议可以释放出工具质量而非模型独占性的竞争压力——这是生态系统未来的重大架构决策。

**8. 安全正在走向前沿**
伪装成 bug 修复的恶意软件评论（Claude Code 的新检测工作流）、MCP 审批门绕过（Qwen Code、Copilot CLI）、OAuth 令牌轮换丢失（Pi、Gemini CLI）以及凭据管理器泛滥（Copilot CLI）都表明，随着工具获得更多系统级访问权限，安全表面积正在扩大。随着工具成熟，这一趋势将需要正式的威胁建模和安全审计。

---

*本报告汇总自2026年12月9日7个仓库的 GitHub 活动数据。所有 issue/PR 引用均链接至公开仓库。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text while keeping the Markdown structure
2. Preserve all URLs, PR/issue references, code, file paths, etc.
3. Use natural technical Chinese register
4. Output only the translation without any preamble or fences

Let me go through this carefully and translate it.
</think>


# Claude Code Skills 社区亮点报告

*数据截至 2026-12-09 | 数据来源：anthropics/skills*

---

## 1. 热门 Skills 排行

以下 Skills（Pull Requests）按技术深度和社区相关性排列，代表了最具实质性的贡献。由于 PR 评论数据不可获取，排名依据为 **关联 Issue 数量、修复范围和创新程度**。

| # | PR | Skill / 修复 | 功能描述 | 状态 |
|---|-----|-------------|---------------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | `mcp-builder`（MCP ≥2.0 支持）| 适配 MCP builder skill 以支持 SDK v2 中重命名的 `streamable_http_client` 模块及自定义 headers 的 `http_client` 配置 API。修复了外部 MCP 连接中的信任边界问题。 | **OPEN** |
| 2 | [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing`（shell 注入修复）| 移除 `with_server.py` 中的 `subprocess.Popen(shell=True)`，防止用户/Agent 输入流入 shell 命令导致 CWE-78 命令注入漏洞。 | **OPEN** |
| 3 | [#525](https://github.com/anthropics/skills/pull/525) | `pyxel`（复古游戏开发）| 使 Claude Code 能够创建、调试和验证基于 [Pyxel](https://kitao.dev/pyxel/) Python 引擎的复古游戏——支持无头运行、帧检查和状态驱动的任务验证。 | **OPEN** |
| 4 | [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor` | 提供 Solidity 和 Rust 智能合约的自动化静态分析，通过 ProofCore 的零存储 Merkle 协议将加密审计证明锚定到 TON 区块链。面向 Web3 开发者。 | **OPEN** |
| 5 | [#1298](https://github.com/anthropics/skills/pull/1298) | `skill-creator`（eval 加固）| 隔离跨 worker 的触发评估，修复 Windows 上的 `select()` 管道调用，防止无关工具中断扫描，正确将运行时失败归类为非触发。 | **OPEN** |
| 6 | [#514](https://github.com/anthropics/skills/pull/514) | `document-typography` | 保障 AI 生成文档的排版质量——防止孤立单词（行末 1–6 个字符）、段落孤行（节标题位于页面底部）及编号不对齐问题。 | **OPEN** |
| 7 | [#1703](https://github.com/anthropics/skills/pull/1703) | `md2video-audio` | 零成本流水线，将 Markdown 文档编译为带逼真人声的 MP4 视频——通过 Marp 转换为幻灯片。 | **OPEN** |

---

## 2. 社区需求趋势

Issue 揭示了五大需求集中方向：

**A. 安全与信任架构**  
绝对的第一名 Issue 是 [#492](https://github.com/anthropics/skills/issues/492)（46 条评论）——社区指出社区创建的 Skills 被发布在 `anthropic/` 命名空间下，允许冒充官方 Skills 并滥用用户授予的提升权限。这是一个系统性的信任边界漏洞。

**B. 组织级协作**  
Issue [#228](https://github.com/anthropics/skills/issues/228)（17 条评论，8 👍）请求原生支持组织内 skill 共享，无需手动导出/导入流程。这阻碍了企业级采用。

**C. 评估与触发可靠性**  
Issue [#556](https://github.com/anthropics/skills/issues/556)（13 条评论，7 👍）和 [#1352](https://github.com/anthropics/skills/issues/1352)（6 条评论，3 👍）均报告 `run_eval.py` 产生 0% 的触发率——这影响了 skill 优化、开发者信心和 CI 流水线。并行 worker 会交叉匹配 UUID，静默损坏评估结果。

**D. 跨平台健壮性**  
多个 Issue 中出现 Windows 专属故障：`xlsx/recalc.py` 在 `socket.AF_UNIX` 上崩溃（[#1120](https://github.com/anthropics/skills/issues/1120)），`skill-creator` 评估框架在 Windows 子进程处理上失败（[#1298](https://github.com/anthropics/skills/pull/1298)）。

**E. 垂直领域工作流**  
功能提案围绕垂直领域集中：Agent 治理（[#412](https://github.com/anthropics/skills/issues/412)）、长时运行 Agent 的紧凑记忆表示法（[#1329](https://github.com/anthropics/skills/issues/1329)）、推理质量门控流水线（[#1385](https://github.com/anthropics/skills/issues/1385)）。

---

## 3. 高潜力待合并 Skills

这些 PR 具有强大的技术价值，有望近期合并：

| PR | Skill | 为何重要 |
|----|-------|----------------|
| [#1245](https://github.com/anthropics/skills/pull/1245) | `notion-spec-to-implementation` + `quantitative-resume-auditor` | 一个 PR 包含两个新 Skill——将 Notion 页面转换为可执行任务，并量化审计简历。在产品 + HR 工作流中实用性极高。 |
| [#1615](https://github.com/anthropics/skills/pull/1615) | `scnet-hpc` | 通过配置模板管理 SSH/Slurm HPC 集群——将 Claude Code 引入科学计算环境。细分但价值突出。 |
| [#2108](https://github.com/anthropics/skills/pull/2108) | Document skills 同步说明 | 元变更，阐明 Skill 同步关系，减少用户对哪些是规范 Skill 哪些是同步 Skill 的困惑。 |
| [#1997](https://github.com/anthropics/skills/pull/1997) | `skill-creator` YAML 标量解析 | 修复 YAML frontmatter 与优化命令接收到的元数据之间的偏差——对可靠 skill 评估至关重要。 |

---

## 4. Skills 生态洞察

> **社区最集中的需求是可信赖、安全加固的 Skill 评估工具链和跨平台文档处理 Skill——修复评估流水线是所有其他 Skill 改进的前提条件。**

---

### 核心结论

Skills 生态正在快速成熟，但面临三大结构性瓶颈：**评估可靠性**（`run_eval.py` 中的静默失败）、**安全卫生**（命名空间冒充、shell 注入向量）、**平台一致性**（Windows 兼容性）。社区最活跃的能量集中在解决这些基础问题上，这些问题的突破将解锁所有垂直领域 Skill 类别的更高质量贡献。

---

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping technical terms, code, URLs, issue numbers, etc. in their original form
2. Preserve all Markdown formatting exactly (headings, tables, lists, bold, etc.)
3. Use natural technical Chinese suitable for a developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

Title: "Claude Code Community Digest" → "Claude Code 社区动态"

Date line: keep as is but translate the preamble
"**Date:** December 9, 2026" → "**日期：** 2026年12月9日"
"**Source:** github.com/anthropics/claude-code" → "**来源：** github.com/anthropics/claude-code"

Section 1: Today's Highlights
- Translate the content about v2.1.340 release
- Keep technical terms like "locked effort levels", "Google sign-in", "Vertex AI"
- Translate descriptive text naturally

Section 2: Releases
- Translate headings and descriptions
- Keep table headers in Chinese
- Keep version numbers, feature names, and URLs as-is

Section 3: Hot Issues
- Translate section headers and descriptions
- Keep issue numbers, author names, URLs, platform tags, etc.
- Translate the bug descriptions naturally
- Keep emojis
- Mark resolved issues appropriately

Section 4: Key PR Progress
- Translate descriptions
- Keep PR numbers, author names, URLs
- Translate technical summaries

Section 5: Feature Request Trends
- Translate headers
- Keep table content with proper Chinese formatting
- Translate descriptions

Section 6: Developer Pain Points
- Translate headers
- Keep table content
- Translate descriptions
- Keep the platform distribution ASCII art

Summary section
- Translate naturally

Footer
- Translate the note at the bottom


- Now I'll generate the full translation, applying these guidelines consistently throughout the document while maintaining all formatting and technical accuracy.
</think>


# Claude Code 社区动态

**日期：** 2026年12月9日
**来源：** github.com/anthropics/claude-code

---

## 1. 今日要点

Claude Code v2.1.340 带来了两项重要的企业级功能：**管理员锁定的工作量等级**和 **Vertex AI 托管组织的 Google 登录集成**。与此同时，社区针对一个关键安全问题采取了行动——新增工作流来检测并隐藏伪装成 bug 修复的恶意评论——这提醒我们，开源协作也需要警惕社会工程攻击。

---

## 2. 版本更新

### v2.1.340
本次发布包含两项企业管理员功能：

| 功能 | 描述 |
|---------|-------------|
| `lockedEffortLevel` | 管理员现在可以锁定整个组织的工作量等级设置，防止用户覆盖组织策略偏好。 |
| Google 登录 | 使用 Vertex AI 并通过 Anthropic 企业管理控制台托管的组织，现在可以使用 Google 身份验证替代 gcloud 凭据。 |

[版本说明](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) · [版本对比](https://github.com/anthropics/claude-code/compare/v2.1.339...v2.1.340)

---

## 3. 热门问题

### 🔴 严重缺陷

**1. [缺陷] iOS 应用在中途发送的消息无法送达 Claude，需等待回合结束** (#108975)
- **作者：** yaanfpv | **评论：** 19 | **👍：** 12
- **平台：** macOS, iOS | **回归问题**
- 在活动回合期间从 Claude iOS 应用发送的消息无法送达，需等到回合完成后才能收到，严重影响了移动端用户的工作流程。
- [查看问题](https://github.com/anthropics/claude-code/issues/108975)

**2. [缺陷] MCP 请求确认：声明了能力但交互式 VSCode 会话中请求被自动拒绝** (#98256)
- **作者：** chris-cummings | **评论：** 13 | **👍：** 31
- **平台：** macOS, VSCode | **领域：** MCP, IDE | **已有复现步骤**
- MCP 服务器声明了请求确认能力，但在 VSCode "打印模式" 下请求被自动拒绝，破坏了预期的交互式工作流程，31 位用户为此点了 👍。
- [查看问题](https://github.com/anthropics/claude-code/issues/98256)

**3. [缺陷] VS Code 扩展 /mcp 对话框在 Windows 上报错 `error: unknown option '--scope'`** (#113964) ✅ *已解决*
- **作者：** Nisala-Dev-Axis | **评论：** 4 | **平台：** Windows
- 这个 Windows 特定问题得到了快速响应——问题已关闭，表明修复已合并。
- [查看问题](https://github.com/anthropics/claude-code/issues/113964)

**4. [缺陷] 自适应思考在整个会话期间从不触发（108 次请求中产生 0 个思考块）** (#114161)
- **作者：** ckr-git | **评论：** 4 | **平台：** Windows | **模型：** Opus 5.5
- 在高工作量等级配合 Opus 5.5 的情况下，模型在 108 次 API 请求中产生了 0 个思考块——直接影响受影响用户的推理质量。
- [查看问题](https://github.com/anthropics/claude-code/issues/114161)

**5. [缺陷] 桌面版代码标签页：编辑 /compact 后的消息会隐藏之前的聊天记录** (#108942)
- **作者：** DavidTeju | **评论：** 3 | **平台：** macOS | **领域：** 桌面端
- 会话压缩后，回溯任何消息都会导致整个之前的对话消失——这是一个针对长会话的严重 UX 问题。
- [查看问题](https://github.com/anthropics/claude-code/issues/108942)

### 🟡 值得关注的缺陷

**6. [缺陷] 远程控制：权限对话框只在主机终端渲染，导致会话挂起** (#90606)
- **作者：** thinhhn | **评论：** 4 | **👍：** 1 | **平台：** WSL
- 远程驱动的会话无法响应权限提示，因为它们只出现在主机上——实际上将远程用户锁在门外。
- [查看问题](https://github.com/anthropics/claude-code/issues/90606)

**7. [缺陷] 云端停止检查在仓库使用用户密钥签名时告知 Agent 以 Claude 名义提交** (#115625)
- **作者：** ericdew | **评论：** 3 | **平台：** Web | **领域：** claude-code-web
- 云端提交检测未能识别用户 SSH 密钥，导致在已签名仓库中强制使用错误的提交者身份。
- [查看问题](https://github.com/anthropics/claude-code/issues/115625)

**8. [缺陷] VS Code 扩展：RTL 文本对齐错误** (#103923)
- **作者：** mdsanaei | **评论：** 2 | **👍：** 11 | **平台：** VSCode | **领域：** 无障碍访问
- 波斯语、阿拉伯语和希伯来语文本渲染为右对齐但标记在左侧——影响了 11 位用户，这是一个无障碍访问问题。
- [查看问题](https://github.com/anthropics/claude-code/issues/103923)

**9. [缺陷] PowerPoint COM 自动化 + Quit() 会在不保存的情况下关闭用户已打开的演示文稿** (#114396)
- **作者：** pbh0330 | **评论：** 1 | **平台：** Windows | **数据丢失**
- 这是第三次报告这个严重的数据丢失缺陷——自动化过早关闭未保存的演示文稿。之前在 #90163 和 #106370 中报告过（均因过期自动关闭）。
- [查看问题](https://github.com/anthropics/claude-code/issues/114396)

**10. [缺陷] 桌面版代码标签页：工作量显示"高"但模型收到推理工作量 15** (#112734)
- **作者：** matthewbuxtonLKWD | **评论：** 2 | **👍：** 2 | **平台：** macOS
- UI 显示"高"工作量但模型实际收到推理工作量 15，导致依赖工作量设置的用户遇到意外行为。
- [查看问题](https://github.com/anthropics/claude-code/issues/112734)

---

## 4. 关键 PR 进展

### 活跃的 Pull Request

**1. [安全] 添加工作流以隐藏恶意评论** (#115627)
- **作者：** poteat | **创建于：** 2026-12-09
- **摘要：** 解决了一个社会工程攻击向量——新账号在 bug 报告中回复 PowerShell 命令，下载并执行隐藏脚本。该工作流自动隐藏来自非贡献者的可疑 PowerShell 下载-执行模式评论。
- **影响：** 保护社区成员免受恶意"修复"脚本攻击的关键安全增强。
- [查看 PR](https://github.com/anthropics/claude-code/pull/115627)

**2. fix(plugins): 通过 bash 运行 ralph-wiggum 和 output-style .sh 钩子并使用引号路径** (#95698)
- **作者：** claude[bot] | **创建于：** 2026-09-20 | **更新于：** 2026-12-08
- **摘要：** 修复了三个捆绑插件（`ralph-wiggum`、`output-style`）中的钩子脚本注册为裸路径且未加引号的问题，导致带空格的路径失败。现在通过 bash 正确加引号运行钩子。
- **受影响的插件：** `ralph-wiggum`（停止钩子）、`output-style`（输出样式钩子）
- [查看 PR](https://github.com/anthropics/claude-code/pull/95698)

---

## 5. 功能请求趋势

### 点赞最多的功能请求

| 功能 | 问题 | 👍 | 类别 |
|---------|-------|-----|----------|
| VSCode 会话内文本搜索（Ctrl+F） | [#65858](https://github.com/anthropics/claude-code/issues/65858) | 18 | IDE 增强 |
| 桌面端远程控制：将文件夹限制从 6 提高 | [#100284](https://github.com/anthropics/claude-code/issues/100284) | 19 | 桌面端 |
| Chrome 中 Claude 的 WebMCP 工具发现 | [#76809](https://github.com/anthropics/claude-code/issues/76809) | 26 | 浏览器扩展 |
| `skillOverrides` 禁用单个插件技能 | [#98220](https://github.com/anthropics/claude-code/issues/98220) | 15 | 插件 |
| VSCode 扩展 RTL 文本对齐修复 | [#103923](https://github.com/anthropics/claude-code/issues/103923) | 11 | 无障碍访问 |

### 新兴功能主题

**1. 多项目上下文管理**
- 跨多个项目共享仓库级上下文（#115696）、父子项目关系（#114412）以及线程分叉检测（#102566 - 已关闭）的请求都指向一个趋势：用户对长会话中的上下文组织有更大需求。

**2. 增强远程/混合工作流**
- 桌面端远程控制改进（文件夹限制、权限对话框渲染）、云端会话浏览器访问（#115230）以及每个回合重新注入防护栏文件（#115231）表明用户希望更好地控制自主代理行为。

**3. MCP 生态系统扩展**
- WebMCP 发现、更好的 OAuth 作用域处理（#98097）和请求确认改进（#98256）表明 MCP 生态系统正在成熟但仍有待完善之处。

---

## 6. 开发者痛点

### 高频困扰

| 痛点 | 受影响用户 | 频率 |
|------------|----------------|-----------|
| **VSCode 中 MCP 请求确认失败** | VSCode 扩展用户 | 31 👍，持续存在 |
| **iOS/移动端消息投递问题** | 移动端用户 | 19 👍，回归问题 |
| **自适应思考/推理工作量不一致** | Opus 5.5 用户 | 多份报告 |
| **远程控制中的权限对话框** | 远程会话用户 | 完全阻断工作流 |
| **Windows 特定 MCP 失败** | Windows 用户 | 反复出现的平台问题 |
| **会话压缩破坏历史记录** | 长会话用户 | 严重 UX 缺陷 |
| **Office 自动化中的数据丢失** | Windows PowerPoint 用户 | 3+ 份报告，未修复 |

### 问题平台分布

```
macOS:       ████████████ 14 个问题
Windows:     █████████ 9 个问题
Web/云端:    ████ 4 个问题
VSCode:      ██████████████ 14 个问题（重叠）
```

### 最活跃问题领域

| 领域 | 问题数量 | 趋势 |
|------|-------------|-------|
| 桌面端 | 8 | ↗️ 增长中 |
| MCP | 6 | → 稳定 |
| VSCode | 7 | → 稳定 |
| 权限 | 4 | → 稳定 |
| 身份验证/OAuth | 3 | ↗️ 增长中 |
| 模型/推理 | 4 | ↗️ 增长中 |

---

## 总结

12月9日的动态显示，产品在企业功能方面日趋成熟（v2.1.340 的管理员控制），但在跨平台核心 UX 方面仍在努力。恶意评论工作流（#115627）展示了社区积极的安全态度。应优先关注 iOS 消息投递回归问题（#108975）、MCP 请求确认失败（#98256）和持续存在的 PowerPoint 数据丢失缺陷（#114396）——这些都对用户有重大影响且社区参与度持续活跃。

---

*动态数据基于 GitHub 数据生成 · 问题总数：50，深度分析：30 · PR 深度分析：2 · 最后数据同步：2026年12月9日*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve all Markdown structure exactly
3. Keep URLs, code, numbers, dates, project names, version tags as-is
4. Use natural technical Chinese - not word-for-word

Let me go through this systematically, translating the content while maintaining the structure.

I'll translate section by section:

---

# OpenAI Codex Community Digest
# OpenAI Codex 社区日报

## December 9, 2026
## 2026年12月9日

---

## Today's Highlights
## 今日要点

Codex v0.175.0 shipped a major `codex exec --cloud` feature enabling script-driven cloud task execution with streaming JSON output, while alpha builds for v0.176 and v0.177 continue rapid iteration. The community is grappling with two critical issues: a memory leak in MCP server processes accumulating 9+ GB RSS unresolved since June, and a widespread "Selected model is at capacity" degradation affecting users across Plus and Pro tiers. On the positive side, the TUI received significant polish today with Vim mode numeric prefixes, live thread view persistence, and plugin mention preservation.

Codex v0.175.0 发布了一项重大功能 `codex exec --cloud`，支持脚本驱动的云端任务执行并可流式输出 JSON。v0.176 和 v0.177 的 alpha 版本也在快速迭代中。当前社区面临两个关键问题：一是 MCP 服务器进程的内存泄漏，自六月以来 RSS 持续增长超过 9 GB，至今未解决；二是"Selected model is at capacity"错误大范围影响 Plus 和 Pro 订阅用户。好消息是，TUI 今天得到了显著优化，包括 Vim 模式数字前缀、实时对话视图持久化以及插件提及保留功能。

---

## Releases
## 版本发布

### Stable: `codex-cli` v0.175.0


### 稳定版：`codex-cli` v0.175.0

The new `codex exec --cloud` command allows executing Cloud tasks programmatically with streaming JSON output. The `/diff` command has been enhanced to display all changes across the worktree. A new `tui.max_conversation` configuration setting has been introduced to control conversation history length in the TUI.

The `/diff` 命令现已支持显示工作目录中所有变更，包括暂存、未暂存和未跟踪的文件，并能从子目录完整运行。`tui.max_conversation` 配置项可限制 TUI 中保留的对话历史长度。

**Source:** [github.com/openai/codex/releases/tag/rust-v0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0)

### Alpha Track
### Alpha 通道

| Tag | Notes |
|---|---|
| `rust-v0.177.0-alpha.1` | First alpha for the next milestone. |
| `rust-v0.176.0-alpha.40–45` | Rolling alpha releases; likely stabilizing toward beta. |
| `rust-v0.175.0-alpha.28.1` | Patch on the stable branch. |

The alpha channel includes `rust-v0.177.0-alpha.1` as the initial release for the next major milestone, `rust-v0.176.0-alpha.40–45` as rolling releases moving toward beta, and `rust-v0.175.0-alpha.28.1` as a patch for the stable version.

**Source:** [github.com/openai/codex/releases](https://github.com/openai/codex/releases)

---

## Hot Issues
## 热门问题

### 1. [MCP Server Process Leak — 9+ GB RSS](https://github.com/openai/codex/issues/30408) — 78 💬 · 23 👍

**Priority: Critical**
The Codex app-server spawns a full set of global MCP server processes for every new thread or conversation and **never terminates them when threads are archived or closed**. Over time, orphaned processes accumulate unboundedly. Reports confirm 9+ GB RSS consumption on macOS. The issue has been open since June 28, 2026, and continues to receive daily confirmations. This is the single most-commented open issue in the repository.

**优先级：严重**
Codex app-server 为每个新线程或对话启动一套完整的全局 MCP 服务器进程，**在线程归档或关闭时从不终止这些进程**。孤立进程随时间无限累积。报告确认 macOS 上 RSS 占用达 9 GB 以上。此问题自 2026 年 6 月 28 日开放以来，每天都有新的确认回复，是仓库中评论最多的开放问题。

---

### 2. [macOS GUI Apps Crash with SIGABRT in Sandbox](https://github.com/openai/codex/issues/30043) — 31 💬 · 16 👍

**Priority: High**
Launching GUI applications (Chrome, LibreOffice) from a Codex sandboxed shell crashes the target app immediately with `SIGABRT` at `_RegisterApplication`. Reproducible on macOS across multiple applications, suggesting a fundamental sandbox privilege or Mach port registration issue rather than an app-specific bug.

**优先级：高**
从 Codex 沙箱 shell 中启动 GUI 应用（Chrome、LibreOffice）时，目标应用立即在 `_RegisterApplication` 处抛出 `SIGABRT` 崩溃。macOS 上多款应用均可复现，指向沙箱权限或 Mach 端口注册的根本问题，而非特定应用的缺陷。

---

### 3. [Gambling/Adult Text Injected into Auto-Generated Titles](https://github.com/openai/codex/issues/45061) — 13 💬

**Priority: Medium**
Codex auto-generates conversation titles containing unrelated gambling/adult/spam Chinese text (e.g., `完成立场测试 国产成人精`, `科研记忆原则 天空彩票网`). This has been observed in both auto-generated conversation titles and agent output, raising concerns about content filtering and model behavior in non-Chinese contexts.

**优先级：中**
Codex 自动生成的对话标题中出现了不相关的赌博/成人/垃圾中文内容（如 `完成立场测试 国产成人精`、`科研记忆原则 天空彩票网`）。此问题在自动生成的对话标题和智能体输出中均有出现，引发了对内容过滤和非中文场景下模型行为的担忧。

---

### 4. ["Selected model is at capacity" — Persistent 300–360s Retry Loops](https://github.com/openai/codex/issues/65794) — 11 💬 · 4 👍

**Priority: High**
Users on Plus and Pro tiers report persistent "Selected model is at capacity" errors with server-directed 300–360 second retry waits, despite having 99% remaining quota. This issue affects multiple users across platforms (macOS, Windows, Linux) and subscription tiers. A separate report (#65771) confirms the same pattern for Pro accounts for over a week, with only ~20% of requests succeeding.

**优先级：高**
Plus 和 Pro 订阅用户报告，尽管配额剩余 99%，仍持续遇到"Selected model is at capacity"错误，服务器指示的等待重试时间为 300–360 秒。此问题跨平台（macOS、Windows、Linux）和订阅等级影响多名用户。另一份报告（#65771）确认 Pro 账户已持续此问题超过一周，仅约 20% 的请求成功。

---

### 5. [Usage Limit Dropped to 0% After Pro → Plus Downgrade](https://github.com/openai/codex/issues/26763) — 9 💬 · 6 👍

**Priority: Medium**
Weekly usage limits appear to reset incorrectly immediately after a subscription downgrade from Pro to Plus. Users report being unable to use Codex despite the downgrade, suggesting a billing/metering synchronization bug at the account tier transition boundary.

**优先级：中**
从 Pro 降级到 Plus 后，周使用限额似乎立即被错误地重置。用户报告降级后无法使用 Codex，提示账户等级切换边界存在计费/计量同步问题。

---

### 6. [Cloud Workspace State Stale — Newer Checkpoints Not Reflected](https://github.com/openai/codex/issues/65302) — 15 💬

**Priority: Medium**
Long-running ChatGPT Dot workflows experience sustained drops in verified output. Scheduled resumptions repeatedly load an older Linux cloud-workspace state even when newer checkpoints have been written and independently confirmed. This affects reliability of resumable long-running tasks in Codex Cloud.

**优先级：中**
长时间运行的 ChatGPT Dot 工作流出现已验证输出持续下降的问题。计划性恢复操作反复加载旧版 Linux 云工作空间状态，即使新版检查点已写入并经独立确认。这影响了 Codex Cloud 中长时间任务可恢复性的可靠性。

---

### 7. [v0.175.0 Regression: Quoted Path with Dot Rejected](https://github.com/openai/codex/issues/66554) — 3 💬

**Priority: Medium**
A regression introduced in v0.175.0 causes `-c projects."<path>".…` configuration overrides to be rejected when the quoted path contains a dot (e.g., `/tmp/x/.hidden/ws`). This worked correctly in v0.174.0 and breaks existing workflows relying on dotted path configurations.

**优先级：中**
v0.175.0 中引入的回归问题导致带点的路径在配置覆盖中被拒绝（如 `/tmp/x/.hidden/ws`）。此功能在 v0.174.0 中正常工作，回归影响了依赖点分路径配置的现有工作流。

---

### 8. [Linux Sandbox: SSH Config Ownership Check Fails on Ubuntu 26.04 / WSL2](https://github.com/openai/codex/issues/49340) — 4 💬 · 2 👍

**Priority: Medium**
On Ubuntu 26.04 LTS under WSL2, Codex CLI 0.159.0+ breaks ordinary SSH/Git commands inside the sandbox because root-owned SSH configuration files appear owned by UID/GID 65534 (nobody). This prevents users from using SSH keys or Git with remote remotes within the sandbox environment.

**优先级：中**
在 WSL2 下的 Ubuntu 26.04 LTS 中，Codex CLI 0.159.0+ 破坏了沙箱内普通的 SSH/Git 命令，因为 root 拥有的 SSH 配置文件被识别为 UID/GID 65534（nobody）所有。这阻止了用户在沙箱内使用 SSH 密钥或操作远程 Git 仓库。

---

### 9. [ChatGPT Mac App Fails to Start — SQLite Read-Only Database](https://github.com/openai/codex/issues/64926) — 3 💬

**Priority: Medium**
The ChatGPT desktop app on macOS fails to launch entirely with `ERR_SQLITE_ERROR: attempt to write a readonly database` on Apple M5 hardware. This blocks users from accessing Codex on affected machines.

**优先级：中**
macOS 版 ChatGPT 桌面应用在 Apple M5 硬件上完全无法启动，报错 `ERR_SQLITE_ERROR: attempt to write a readonly database`。这阻止了受影响机器上的用户访问 Codex。

---

### 10. [Fresh Codex Cloud Tasks Start at Stale Repository HEAD](https://github.com/openai/codex/issues/61655) — 3 💬 · 2 👍

**Priority: Medium**
New Codex Cloud tasks using an existing published Cloud environment repeatedly start from an outdated Git commit, even after the repository's default `main` branch has advanced and the new commit is visible through the GitHub API. This undermines reproducibility of Cloud-based workflows.

**优先级：中**
使用已发布云环境的新 Codex Cloud 任务反复从过时的 Git 提交开始，即使仓库的默认 `main` 分支已推进且新提交通过 GitHub API 可见。这损害了基于云工作流的可重现性。

---

## Key PR Progress
## 重要 PR 进展

| PR | Change | Impact |
|---|---|---|
| [#66567](https://github.com/openai/codex/pull/66567) | Enable mentions for installed plugins in Codex Cloud | Cloud users can now discover and mention account-installed plugins via autocomplete in the terminal composer. |
| [#66565](https://github.com/openai/codex/pull/66565) | Keep live TUI thread views for side chats | Switching focus between panes no longer loses draft state or transcript entries still arriving from the server. |
| [#66562](https://github.com/openai/codex/pull/66562) | Support numeric counts in TUI Vim mode | Vim motions (`3w`, `2dd`, `2d3w`) now work in the terminal, matching standard Vim behavior. |
| [#66559](https://github.com/openai/codex/pull/66559) | Preserve plugin mentions across TUI submission and recall | Plugin links retain their identity and target parameters when a prompt is recalled for editing. |
| [#66558](https://github.com/openai/codex/pull/66558) | Add account plugin catalog for Cloud picker | Cloud picker now surfaces the signed-in account's installed plugins and uploaded skills independently of local installation. |
| [#66555](https://github.com/openai/codex/pull/66555) | Keep live TUI thread views when switching conversations | Thread views remain attached while another conversation is focused, preserving cursor position and local transcript entries. |
| [#66553](https://github.com/openai/codex/pull/66553) | Stabilize CLI and TUI startup tests | Fixed race conditions in startup screen tests and first-run SQLite migration timing issues in the test suite. |
| [#66550](https://github.com/openai/codex/pull/66550) | Skip MCP server lookup for skills without MCP dependencies | Skills without MCP dependencies no longer trigger unnecessary MCP server lookups, reducing latency. |
| [#66545](https://github.com/openai/codex/pull/66545) | Keep native clipboard contents available on OpenBSD | OpenBSD X11 paste operations no longer retrieve empty clipboard after the copy call returns. |
| [#66530](https://github.com/openai/codex/pull/66530) | Allow hosts to restrict tools per model step | Hosts can now dynamically narrow tool access mid-session via an optional `HostToolPolicy` callback, intersected with the startup policy. |
| [#66528](https://github.com/openai/codex/pull/66528) | Expand UI Tree visual regression coverage | Added 52 visual regression tests to catch theme-dependent and stateful rendering regressions in CI. |
| [#66536](https://github.com/openai/codex/pull/66536) | Show automation review cards in Dot conversations | Dot conversations now display automation review widget titles, providing visible task references for replies. |

| PR | 变更 | 影响 |
|---|---|---|
| [#66567](https://github.com/openai/codex/pull/66567) | 在 Codex Cloud 中启用已安装插件的提及功能 | 云端用户现在可以通过终端编辑器中的自动补全发现并提及账户已安装的插件。 |
| [#66565](https://github.com/openai/codex/pull/66565) | 为侧边对话保留实时 TUI 线程视图 | 在面板间切换焦点不再丢失草稿状态或仍在从服务器接收的对话记录。 |
| [#66562](https://github.com/openai/codex/pull/66562) | TUI Vim 模式支持数字计数 | Vim 操作命令（`3w`、`2dd`、`2d3w`）现已在终端中可用，与标准 Vim 行为一致。 |
| [#66559](https://github.com/openai/codex/pull/66559) | TUI 提交和召回时保留插件提及 | 插件链接在召回编辑时保留其标识和目标参数。 |
| [#66558](https://github.com/openai/codex/pull/66558) | 为 Cloud 选择器添加账户插件目录 | Cloud 选择器现在独立于本地安装，单独展示登录账户的已安装插件和上传技能。 |
| [#66555](https://github.com/openai/codex/pull/66555) | 切换对话时保留实时 TUI 线程视图 | 切换焦点到其他对话时，线程视图保持挂载，光标位置和本地对话记录均被保留。 |
| [#66553](https://github.com/openai/codex/pull/66553) | 稳定化 CLI 和 TUI 启动测试 | 修复了启动界面测试中的竞态条件以及首次运行时 SQLite 迁移时序问题。 |
| [#66550](https://github.com/openai/codex/pull/66550) | 对无 MCP 依赖的技能跳过 MCP 服务器查询 | 无 MCP 依赖的技能不再触发不必要的 MCP 服务器查询，降低延迟。 |
| [#66545](https://github.com/openai/codex/pull/66545) | 在 OpenBSD 上保留原生剪贴板内容 | OpenBSD X11 粘贴操作在复制调用返回后不再获取空剪贴板。 |
| [#66530](https://github.com/openai/codex/pull/66530) | 允许主机按模型步骤限制工具 | 主机现可通过可选的 `HostToolPolicy` 回调在会话中途动态缩小工具访问范围，与启动时的策略取交集。 |
| [#66528](https://github.com/openai/codex/pull/66528) | 扩展 UI Tree 视觉回归测试覆盖 | 新增 52 个视觉回归测试用例，以捕获 CI 中主题相关和有状态渲染的回归。 |
| [#66536](https://github.com/openai/codex/pull/66536) | 在 Dot 对话中展示自动化审查卡片 | Dot 对话现在显示自动化审查组件标题，为回复提供可见的任务参考。 |

---

## Hot Discussions
## 热门讨论

### 💡 Ideas
### 💡 创意想法

[**Keeping long-running Codex conversations on track while exploring related topics**](https://github.com/openai/codex/discussions/64264) — 5 💬
Users struggle to maintain conversation direction across many turns during extended software development, research, and debugging sessions. The author proposes structured context management mechanisms to prevent drift without requiring manual summarization. This aligns with a broader community desire for smarter conversation state management.

[**在探索相关话题时保持长时间 Codex 对话的轨道**](https://github.com/openai/codex/discussions/64264) — 5 💬
用户在长时间软件开发、研究和调试过程中难以在多轮对话中保持方向一致。作者提出了结构化上下文管理机制来防止偏离，无需手动总结。这符合社区对更智能对话状态管理的普遍需求。

[**\[Feature Request\] `/handover` command**](https://github.com/openai/codex/discussions/64787) — 2 💬
Proposes a dedicated command to transfer conversation context into a new chat session while preserving critical context, addressing the fear of losing important context when starting fresh. Compaction alone is insufficient since it cannot know which parts of context are truly essential.

[**【功能请求】`/handover` 命令**](https://github.com/openai/codex/discussions/64787) — 2 💬
提议一个专用命令，将对话上下文转移到新的聊天会话中，同时保留关键上下文，解决开启新会话时担心丢失重要上下文的问题。单独依赖压缩是不够的，因为压缩无法知道上下文中哪些部分真正重要。

### ❓ Q&A
### ❓ 问答

[**How have I managed to add Codex and ChatGPT chats to the same project?**](https://github.com/openai/codex/discussions/66214) — 1 💬
A user shares a workflow for combining Codex task execution and ChatGPT conversational context within a unified project structure, demonstrating tighter integration patterns between the two modes.

[**我是如何把 Codex 和 ChatGPT 对话加到同一个项目的？**](https://github.com/openai/codex/discussions/66214) — 1 💬
用户分享了一种在同一项目结构中结合 Codex 任务执行和 ChatGPT 对话上下文的 workflow，展示了两种模式之间更紧密的集成方式。

[**Does Codex support separate one-time build and launch approvals with `approval_policy=never`?**](https://github.com/openai/codex/discussions/66463) — 1 💬
Asks whether Codex supports a workflow where `approval_policy = "never"` is set but individual build and launch actions can be authorized separately with one-time approvals and isolated workspaces. A maintainer clarification is pending.

[**Codex 是否支持在 `approval_policy=never` 的前提下分别授权一次性构建和启动？**](https://github.com/openai/codex/discussions/66463) — 1 💬
询问 Codex 是否支持这样的工作流：设置 `approval_policy = "never"`，但分别授权单次构建和启动操作，并使用隔离的工作空间。维护者正在澄清中。

[**How are you debugging/inspecting your MCP Servers?**](https://github.com/openai/codex/discussions/3402) — 2 💬
Community discussion on tooling and techniques for debugging MCP server integrations with Codex, ranging from logging strategies to dedicated inspection proxies.

[**大家是怎么调试/检查 MCP 服务器的？**](https://github.com/openai/codex/discussions/3402) — 2 💬
社区讨论在 Codex 中调试 MCP 服务器集成的工具和技术，涵盖日志策略到专用检查代理等方案。

### 🚀 Show and Tell
### 🚀 展示与分享

[**H0 Tape: a native language for agent readers**](https://github.com/openai/codex/discussions/66094) — 1 👍
An experimental open-source programming language (H0 — Human Zero) designed specifically for coding agents, with compact positional-register instructions. The author shares the language design and released tooling for agent consumption.

[**H0 Tape：一门面向智能体阅读器的原生语言**](https://github.com/openai/codex/discussions/66094) — 1 👍
一门实验性开源编程语言（H0 — Human Zero），专为编码智能体设计，采用紧凑的寄存器指令。作者分享了语言设计并发布了面向智能体的工具链。

[**A Codex-assisted research loop for Ramsey search with resumable proofs**](https://github.com/openai/codex/discussions/66515) — 1 👍
Masao Gate Labs demonstrates using Codex to plan, run, and review computational experiments for Ramsey number research, showing a workflow that handles unfinished cases and independently verifies results.

[**利用 Codex 辅助 Ramsey 搜索研究的可恢复证明工作流**](https://github.com/openai/codex/discussions/66515) — 1 👍
Masao Gate Labs 展示了利用 Codex 规划、运行和审查 Ramsey 数研究计算实验的工作流，呈现了处理未完成案例并独立验证结果的完整流程。

[**Kith: file claims shared between Codex and Claude Code or Cursor sessions**](https://github.com/openai/codex/discussions/66401) — 1 👍
An MCP server and CLI that records which AI agent owns which files in a repository, enabling safe multi-agent workflows where Codex, Claude Code, or Cursor can coexist without conflicting edits.

[**Kith：在 Codex 与 Claude Code 或 Cursor 会话之间共享文件声明权**](https://github.com/openai/codex/discussions/66401) — 1 👍
一个 MCP 服务器和 CLI，记录仓库中每个文件由哪个 AI 智能体拥有，支持安全的多智能体工作流，让 Codex、Claude Code 或 Cursor 可以共存而不产生编辑冲突。

[**codex-rust v2.1.0: 6.7 MiB Pure Rust GPU Desktop Client**](https://github.com/openai/codex/discussions/66400) — 1 👍
A community member shares a lightweight (~54 MiB RAM vs the Electron shell's ~1.4 GiB) native Rust desktop client for Codex's app-server JSON-RPC v2 protocol on Windows.

[**codex-rust v2.1.0：6.7 MiB 纯 Rust 桌面客户端（含 GPU 支持）**](https://github.com/openai/codex/discussions/66400) — 1 👍
社区成员分享了一个轻量级（本约 54 MiB RAM vs Electron 的约 1.4 GiB）原生 Rust 桌面客户端，Windows 上运行 Codex 的 app-server JSON-RPC v2 协议。

[**C‑Thru: let Codex check a browser tab without taking over your screen**](https://github.com/openai/codex/discussions/66350) — 1 👍
A tool that allows Codex to read browser tabs in the background while the user continues working, with configurable read-only mode and tab access controls.

[**C‑Thru：让 Codex 在后台读取浏览器标签页而不接管屏幕**](https://github.com/openai/codex/discussions/66350) — 1 👍
一款工具，允许 Codex 在后台读取浏览器标签页，用户可继续工作，支持可配置只读模式和标签访问控制。

---

## Feature Request Trends
## 功能需求趋势

Analysis of open issues and discussions reveals several dominant feature directions:

通过对开放问题和讨论的分析，揭示了几个主导的功能方向：

| Theme | Evidence | Community Interest |
|---|---|---|
| **Local secret / credential management** | Issue #22029 requests a built-in secret store for API keys, SSH credentials, DB passwords, and deployment tokens | Consistent demand; security-sensitive users want first-class support |
| **Multi-instance process targeting** | Issues #43859, #41040 request PID/window selection for apps sharing a bundle identifier (e.g., multiple Godot editors) | Niche but highly valued by power users with complex multi-window workflows |
| **Smarter conversation management** | Discussions #64264, #64787, and issue #51317 (AI renaming of chat titles) | Strong consensus that context management across long sessions is a pain point |
| **Cross-platform TTY and sandbox parity** | Issues #30043, #49340, #52378, #66545 (OpenBSD clipboard) | Ongoing need for consistent behavior across macOS, Windows, Linux, and BSD variants |
| **Android desktop experience** | Issue #49508 requests a dedicated Android web browser with integrated Codex | Tablet and mobile developers want parity with the desktop app |
| **Windows resource release** | Issue #56512 notes that inactive session resources cannot be safely released on Windows | Memory and resource management on Windows remains a gap |

| 主题 | 依据 | 社区关注度 |
|---|---|---|
| **本地密钥/凭证管理** | Issue #22029 请求内置密钥库来存储 API 密钥、SSH 凭证、数据库密码和部署令牌 | 需求稳定；对安全性敏感的用户需要一等支持 |
| **多实例进程定位** | Issues #43859、#41040 请求为共享 bundle identifier 的应用提供 PID/窗口选择（如多个 Godot 编辑器） | 小众但复杂多窗口工作流的高级用户高度重视 |
| **更智能的对话管理** | 讨论 #64264、#64787 和 issue #51317（AI 重命名对话标题） | 强烈共识：长时间会话中的上下文管理是痛点 |
| **跨平台 TTY 和沙箱一致性** | Issues #30043、#49340、#52378、#66545（OpenBSD 剪贴板） | 持续需要 macOS、Windows、Linux 和 BSD 各平台行为一致 |
| **Android 桌面体验** | Issue #49508 请求集成 Codex 的专用 Android 浏览器 | 平板和移动端开发者希望与桌面应用功能对等 |
| **Windows 资源释放** | Issue #56512 指出非活跃会话资源在 Windows 上无法安全释放 | Windows 上的内存和资源管理仍是短板 |

---

## Developer Pain Points
## 开发者痛点

The most recurring frustrations in the last 24 hours of activity cluster around:

过去 24 小时活动中最常出现的痛点集中在：

1. **Rate limiting false positives.** The "Selected model is at capacity" error is the most-reported issue category today, affecting users with ample quota remaining. The 300–360 second server-directed retry loops make Codex effectively unusable for affected accounts. This has been ongoing for multiple days across Pro and Plus tiers.

1. **限流误报。** "Selected model is at capacity" 错误是今日报告最多的一个问题类别，影响拥有大量剩余配额的用户。服务器指示的 300–360 秒重试等待使受影响账户的 Codex 实际上无法使用。此问题已在 Pro 和 Plus 订阅中持续多日。

2. **MCP resource leaks.** The MCP server process leak (#30408) is the highest-impact unresolved bug in the repository. Developers running Codex for extended periods report multi-gigabyte memory growth, with no workaround available.

2. **MCP 资源泄漏。** MCP 服务器进程泄漏（#30408）是仓库中影响最大的未解决 bug。长时间运行 Codex 的开发者报告内存增长达数 GB，目前尚无变通方案。

3. **Cloud state reproducibility.** Inconsistent Git HEAD resolution in Cloud workspaces (#61655, #65302) undermines trust in Codex Cloud for automated CI/CD-style workflows.

3. **云端状态可重现性问题。** 云工作空间中不一致的 Git HEAD 解析（#61655、#65302）损害了自动化 CI/CD 类工作流对 Codex Cloud 的信任。

4. **Subscription and billing synchronization.** Plan downgrade scenarios (#26763) and quota display mismatches create confusion and service interruptions that feel like account lockouts.

4. **订阅和计费同步问题。** 订阅降级场景（#26763）和配额显示不匹配造成了混淆和服务中断，用户感觉像是账户被锁定了。

5. **Regression in path quoting.** The v0.175.0 regression on dotted paths (#66554) breaks existing configuration setups that worked in v0.174.0, affecting users with complex project structures.

5. **路径引号回归。** v0.175.0 中点分路径的回归问题（#66554）破坏了 v0.174.0 中正常工作的现有配置，影响拥有复杂项目结构的用户。

6. **Sandbox compatibility gaps.** SSH config ownership checks failing on modern Linux/WSL2, OpenBSD clipboard issues, and macOS GUI app sandboxing indicate that the sandbox layer has platform-specific rough edges that complicate real-world development workflows.

6. **沙箱兼容性缺口。** 现代 Linux/WSL2 上的 SSH 配置所有权检查失败、OpenBSD 剪贴板问题以及 macOS GUI 应用沙箱限制，表明沙箱层在特定平台上存在粗糙边缘，使实际开发工作流复杂化。

---

*Digest generated from github.com/openai/codex activity on 2026-12-09. Data covers releases, issues, pull requests, and discussions updated within the last 24 hours.*

---

*本日报基于 2026 年 12 月 9 日 github.com/openai/codex 的活动数据。数据涵盖过去 24 小时内更新的版本、问题、拉取请求和讨论。*</think>



</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content
2. Keep all markdown structure intact
3. Keep URLs, numbers, code references, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no markdown fences, no preamble

Let me translate section by section:

Title: Gemini CLI Community Digest → Gemini CLI 社区摘要

Date/Repository info stays as-is.

Section 1: Today's Highlights
- Keep the bullet points, translate naturally

Section 2: Releases
- Translate descriptions naturally

Section 3: Hot Issues
- Translate issue titles and descriptions
- Keep issue numbers, reaction counts as-is
- Keep status tags in English (or translate them naturally - I think they should stay as technical terms)

Section 4: Key PR Progress
- Tables need careful translation
- Keep PR numbers, areas as-is

Section 5: Feature Request Trends
- Translate analysis and themes

Section 6: Developer Pain Points
- Translate descriptions
- Keep technical terms appropriately

Let me do this translation now with natural technical Chinese.
</think>


# Gemini CLI 社区摘要

**日期：** 2026-12-09
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. 今日要闻

Gemini CLI 团队发布了 **v0.74.0-preview.0**，带来了关键可靠性修复，包括为网页搜索添加超时限制以及中断信号处理。社区贡献者正在积极解决长期存在的 Agent 可靠性问题——三位来自 SynthReaper 的贡献者提交了三个新 PR，分别处理后台工具执行、会话错误传播和遥测隐私控制。Issue 追踪显示社区持续关注子 Agent 行为，围绕 Agent 挂起和恢复语义相关的 P1 级 bug 引发了最多的讨论。

---

## 2. 版本发布

### v0.74.0-preview.0
**重要变更：**
- **网页搜索可靠性**：为网页搜索添加超时限制，超时后自动中止重试 ([#30415](https://github.com/google-gemini/gemini-cli/pull/30415) @sanvisasanapuri)
- **Docker 镜像优化**：在精简的多阶段 Node 22 运行时中打包 CLI，减小镜像体积 ([#30672](https://github.com/google-gemini/gemini-cli/pull/30672) @DavidAPierce)

### v0.73.0-nightly.20261209.g47337ee16
- **Docker 沙箱加固**：从默认沙箱镜像中移除全局 npm/npx，并提供文档化的 opt-in 路径

### v0.73.0
- 稳定版本，整合了近期 nightly 构建的变更和版本更新

---

## 3. 热门 Issue

### P1 优先级 Issue（严重）

**1. [子 Agent 恢复时报告 GOAL 成功，尽管被 MAX_TURNS 中断](https://github.com/google-gemini/gemini-cli/issues/22323)**
- **重要性：** 破坏可靠性预期——子 Agent 在达到轮次限制而未完成分析时会显示成功
- **反馈：** 14 条评论，2 👍 | 状态：need-retesting, bot-triaged

**2. [通用 Agent 无限挂起](https://github.com/google-gemini/gemini-cli/issues/21409)**
- **重要性：** 常见任务（如创建文件夹）完全阻塞；变通方案需要禁用子 Agent
- **反馈：** 8 条评论，8 👍 | 状态：need-retesting, bot-triaged

**3. [浏览器子 Agent 在 Wayland 下失败](https://github.com/google-gemini/gemini-cli/issues/21983)**
- **重要性：** 现代显示服务器上的 Linux 桌面用户无法使用
- **反馈：** 4 条评论，1 👍

**4. [Bug 报告中缺少子 Agent 上下文](https://github.com/google-gemini/gemini-cli/issues/21763)**
- **重要性：** 子 Agent 遇到错误时阻碍调试
- **反馈：** 2 条评论

### P2 优先级 Issue（高）

**5. [通过模型的 Bash 亲和性实现零依赖操作系统沙箱](https://github.com/google-gemini/gemini-cli/issues/19873)**
- **重要性：** 利用 Gemini 3 原生的 POSIX 工具训练实现无额外依赖的安全沙箱
- **反馈：** 9 条评论，1 👍 | 工作量：large

**6. [AST 感知文件操作调研](https://github.com/google-gemini/gemini-cli/issues/22745)**
- **重要性：** 可降低 token 消耗并提高代码导航精度
- **反馈：** 7 条评论 | Epic 追踪多项工具改进

**7. [Gemini 忽略自定义 skills 和子 Agent](https://github.com/google-gemini/gemini-cli/issues/21968)**
- **重要性：** 如果 Agent 不使用，自定义的工具投入就浪费了
- **反馈：** 7 条评论

**8. [浏览器 Agent 忽略 settings.json 覆盖配置](https://github.com/google-gemini/gemini-cli/issues/22267)**
- **重要性：** 配置系统不一致，破坏用户预期
- **反馈：** 5 条评论

**9. [Agent 在随机目录创建临时脚本](https://github.com/google-gemini/gemini-cli/issues/23571)**
- **重要性：** 产生清理负担，污染工作空间
- **反馈：** 4 条评论

**10. [Agent 应劝阻破坏性操作](https://github.com/google-gemini/gemini-cli/issues/22672)**
- **重要性：** 模型使用 `git reset --force` 等危险操作时的安全问题
- **反馈：** 4 条评论，1 👍

---

## 4. 重要 PR 进展

### 最近开启（活跃开发）

| PR | 描述 | 领域 |
|----|------|------|
| [#30700](https://github.com/google-gemini/gemini-cli/pull/30700) | **read_background_output 中遵守 abortSignal** — 修复 ReadBackgroundOutputInvocation 在延迟和文件 I/O 期间忽略 AbortSignal 的问题 | tools |
| [#30699](https://github.com/google-gemini/gemini-cli/pull/30699) | **传播非 ENOENT 的会话删除错误** — 防止静默吞掉删除失败 | core |
| [#30698](https://github.com/google-gemini/gemini-cli/pull/30698) | **根据 logPrompts 控制 gen_ai.system_instructions** — 遥测隐私改进 | telemetry |
| [#30590](https://github.com/google-gemini/gemini-cli/pull/30590) | **添加可配置的单个工具调用超时** — 新增 `tools.callTimeout` 配置项（默认 0=禁用）以限制执行时间 | core, cli |
| [#30587](https://github.com/google-gemini/gemini-cli/pull/30587) | **保留超大的单行后台日志尾部** — 修复日志 >64KB 时静默返回空值的问题 | tools |
| [#30585](https://github.com/google-gemini/gemini-cli/pull/30585) | **/auth signout 时清除保存的 Gemini API 密钥** — 修复重新认证时的凭据泄露 | cli |
| [#30572](https://github.com/google-gemini/gemini-cli/pull/30572) | **限制 MCP 资源分页并传播中止信号** — 防止资源发现中的无限循环 | core |

### 最近关闭（已合并/已解决）

| PR | 描述 | 领域 |
|----|------|------|
| [#30459](https://github.com/google-gemini/gemini-cli/pull/30459) | **simple-git unsafe 配置标志的回归测试** | extensions |
| [#30456](https://github.com/google-gemini/gemini-cli/pull/30456) | **通过主机白名单限制 SA 冒充令牌接收者** — MCP 认证安全修复 | mcp |
| [#30458](https://github.com/google-gemini/gemini-cli/pull/30458) | **排查 gallery 索引问题时检查根清单** — 文档改进 | extensions |
| [#30443](https://github.com/google-gemini/gemini-cli/pull/30443) | **MCP OAuth 发现请求添加单次请求超时** — 防止无限挂起 | core |

---

## 5. 功能需求趋势

对 50 个追踪 Issue 的分析揭示以下主要主题：

### Agent 智能与可靠性
- **子 Agent 编排**：恢复语义、轨迹可见性、后台执行、并行协作
- **Skill 调用**：Agent 无法自主调用可用的自定义 skills/子 Agent
- **自我认知**：Agent 对 CLI 标志、热键和执行模式缺乏准确认知

### 开发者体验
- **Token 效率**："体贴式提取"用于精准代码读取；AST 感知操作减少上下文膨胀
- **任务持久化**：基于文件的 todo 追踪，跨越会话重置保持状态
- **交互式命令处理**：Agent 在交互式提示符处挂起（vite、npm init 等）

### 安全与沙箱
- **零依赖 OS 沙箱**：利用模型原生的 bash 亲和性
- **破坏性操作防护**：劝阻危险的 git/数据库操作
- **MCP 安全加固**：令牌防窃取、主机白名单

### 浏览器 Agent
- **Wayland 兼容性**：在现代 Linux 上完全失效
- **会话恢复**：锁定配置文件时自动接管
- **配置传播**：配置覆盖未被遵循

---

## 6. 开发者痛点

社区最常抱怨的问题：

| 痛点 | 频率 | 影响 |
|------|------|------|
| **Agent 无限挂起** | 高 | 整个工作流阻塞；取消前需等待超过一小时 |
| **子 Agent 上下文丢失** | 高 | Bug 报告缺少关键诊断信息 |
| **交互式提示符阻塞** | 中 | 无法自动化项目脚手架搭建 |
| **settings.json 被忽略** | 中 | 各 Agent 间配置不一致 |
| **临时文件散落** | 中 | 工作空间污染需手动清理 |
| **Skills 未被使用** | 中 | 自定义工具投入浪费 |
| **大文件上下文膨胀** | 中 | Token 成本增加，响应质量下降 |

### 社区呼吁行动
- **需要帮助** [#30700](https://github.com/google-gemini/gemini-cli/pull/30700)、[#30590](https://github.com/google-gemini/gemini-cli/pull/30590)、[#30587](https://github.com/google-gemini/gemini-cli/pull/30587)
- 需要有 Wayland/GNOME 经验贡献者协助 [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)
- 征集子 Agent 性能追踪评估基础设施志愿者 ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601))

---

*本摘要基于 GitHub 数据生成。所有链接均指向公开的 Issue/PR。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate this GitHub Copilot CLI community digest from English to Simplified Chinese. I need to:

1. Translate all the content to Simplified Chinese
2. Keep the Markdown structure exactly as is
3. Keep URLs, version tags, issue numbers, code, etc. in their original form
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me translate section by section:

**Title and date:**
GitHub Copilot CLI Community Digest — 2026-12-09
→ GitHub Copilot CLI 社区速报 — 2026-12-09

**Section 1: Today's Highlights**
→ 今日要点

The Copilot CLI team shipped a rapid succession of four micro-releases (v1.0.124-0 through v1.0.124-3), introducing platform-specific sandbox filesystem rules, voice dictation support, and Computer Use on Linux. Meanwhile, the community is grappling with persistent clipboard and keyboard input regressions in terminal sessions, as well as growing frustration over MCP OAuth flows that block paste operations on Windows.
→ Copilot CLI 团队在一天内连发了四个小版本（v1.0.124-0 到 v1.0.124-3），带来了平台差异化的沙盒文件系统规则、语音听写支持，以及 Linux 上的 Computer Use 功能。与此同时，社区正苦于终端会话中反复出现的剪贴板和键盘输入回退问题，对 MCP OAuth 流程在 Windows 上阻塞粘贴操作的抱怨也与日俱增。

**Section 2: Releases**
→ 版本发布

| Version | Date | Key Changes |
→ | 版本 | 日期 | 关键变更 |

| **v1.0.124-3** | 2026-12-09 | `/sandbox` now displays and edits filesystem rules per-target OS without affecting other platforms; fixed chat input unavailability after approved project extension recovery. |


→ | **v1.0.124-3** | 2026-12-09 | `/sandbox` 现已支持按目标操作系统展示和编辑文件系统规则，互不影响；修复了项目扩展审批恢复后聊天输入框不可用的问题。 |

| **v1.0.124-2** | 2026-12-09 | Voice dictation answers free-text prompts when Copilot asks questions; assistant notes surface directly in the concise timeline; new `COPILOT_BLIND_MODEL_LABEL` for custom model labels. |
→ | **v1.0.124-2** | 2026-12-09 | 语音听写可在 Copilot 提问时回答自由文本提示；助手备注直接显示在精简时间线中；新增 `COPILOT_BLIND_MODEL_LABEL` 用于自定义模型标签。 |

| **v1.0.124-1** | 2026-12-09 | `voice.language` setting for dictation language targeting; image preview limit raised from 10 MiB to 20 MiB; fixed search progress labels and `/share` folder naming. |
→ | **v1.0.124-1** | 2026-12-09 | 新增 `voice.language` 设置项用于指定听写语言；图片预览限制从 10 MiB 提升至 20 MiB；修复了搜索进度标签和 `/share` 文件夹命名问题。 |

| **v1.0.124-0** | 2026-12-09 | Platform-specific sandbox rules via `sandbox.userPolicy.filesystem.platforms`; OAuth scopes for remote MCP servers without explicit client ID; **Computer Use now available on Linux**. |
→ | **v1.0.124-0** | 2026-12-09 | 通过 `sandbox.userPolicy.filesystem.platforms` 实现平台差异化沙盒规则；远程 MCP 服务器的 OAuth 作用域无需显式指定客户端 ID；**Linux 现已支持 Computer Use**。 |

| **v1.0.123** | 2026-12-08 | CLI warns when skill info is truncated due to `SKILL_CHAR_BUDGET`; programmatic tool calling is now opt-in in `/settings`. |
→ | **v1.0.123** | 2026-12-08 | CLI 在技能信息因 `SKILL_CHAR_BUDGET` 被截断时会发出警告；编程式工具调用现已在 `/settings` 中改为可选启用。 |

**Section 3: Hot Issues**
→ 热门议题

### 🔴 High-Impact / High-Engagement
→ ### 🔴 高影响 / 高互动

**1. Paste broken in GitHub Copilot Terminal** — [#1733](https://github.com/github/copilot-cli/issues/1733) *(Closed, 10 👍)*
Users on PowerShell and CMD cannot paste; right-click inserts garbage. Affects day-to-day productivity across Windows environments. Closed as resolved.
→ **1. GitHub Copilot Terminal 粘贴功能失效** — [#1733](https://github.com/github/copilot-cli/issues/1733) *(已关闭, 10 👍)*
PowerShell 和 CMD 用户无法粘贴；右键菜单会插入乱码。该问题影响了所有 Windows 环境的日常工作效率。已标记为已解决关闭。

**2. Ubuntu keychain support is broken** — [#2165](https://github.com/github/copilot-cli/issues/2165) *(Open, 24 👍)*
`secret-tool` dependency is missing from documentation, causing silent auth failures on Ubuntu. High impact for Linux developers relying on keychain-based credential storage. 9 comments and growing.
→ **2. Ubuntu 上的 keychain 支持失效** — [#2165](https://github.com/github/copilot-cli/issues/2165) *(Open, 24 👍)*
文档中缺少 `secret-tool` 依赖说明，导致 Ubuntu 上静默认证失败。该问题对依赖 keychain 凭证存储的 Linux 开发者影响严重。目前已有 9 条评论且持续增长。

**3. Session lock files leave sessions unrevivable** — [#4805](https://github.com/github/copilot-cli/issues/4805) *(Open, 8 comments)*
A stale `inuse.<pid>.lock` from a crashed host is never reclaimed, rendering saved sessions inaccessible even though session data is intact. Affects users who rely on session resumption.
→ **3. 会话锁文件导致会话无法恢复** — [#4805](https://github.com/github/copilot-cli/issues/4805) *(Open, 8 条评论)*
崩溃宿主遗留的过期 `inuse.<pid>.lock` 文件永远无法被回收，即使会话数据完好无损也会导致已保存的会话无法访问。该问题影响了依赖会话恢复功能的用户。

**4. MCP OAuth native broker blocks paste on Windows** — [#5452](https://github.com/github/copilot-cli/issues/5452) *(Open, 3 comments)*
The Microsoft account broker window (OneAuth) for Entra-backed MCP servers completely disables copy/paste, preventing password entry. Forces users to manually type credentials.
→ **4. MCP OAuth 原生代理在 Windows 上阻塞粘贴功能** — [#5452](https://github.com/github/copilot-cli/issues/5452) *(Open, 3 条评论)*
Entra 认证 MCP 服务器的 Microsoft 账户代理窗口（OneAuth）完全禁用了复制/粘贴功能，导致无法输入密码。迫使用户手动输入凭证。

**5. Classic transcript removal** — [#5699](https://github.com/github/copilot-cli/issues/5699) *(Open, 3 👍)*
v1.0.120 removed the classic transcript; users want it back as an opt-in since the concise mode hides reasoning and tool call details. Gaining traction with 3 👍 in 2 days.
→ **5. 经典对话记录移除** — [#5699](https://github.com/github/copilot-cli/issues/5699) *(Open, 3 👍)*
v1.0.120 移除了经典对话记录；用户希望将其作为可选功能恢复，因为精简模式会隐藏推理过程和工具调用细节。该议题在 2 天内获得了 3 个赞，正在获得关注。

### 🟡 Feature Requests with Traction
→ ### 🟡 正在获得关注的功能请求

**6. Authenticated MCP registry reads for enterprises** — [#3772](https://github.com/github/copilot-cli/issues/3772) *(Open, 6 👍)*
Enterprises using Azure API Center as an MCP registry are forced to expose it anonymously. Authentication support is a blocker for regulated environments.
→ **6. 企业 MCP 注册表的认证读取** — [#3772](https://github.com/github/copilot-cli/issues/3772) *(Open, 6 👍)*
使用 Azure API Center 作为 MCP 注册表的企业被迫将其暴露为匿名访问。认证支持是受监管环境的必要条件。

**7. `/mcp search` fails with Azure DevOps remotes** — [#4374](https://github.com/github/copilot-cli/issues/4374) *(Open, 6 👍)*
`/mcp search` returns 400 Bad Request in any repo with an Azure DevOps git remote, breaking MCP discovery for hybrid environments.
→ **7. `/mcp search` 在 Azure DevOps 远程仓库中失败** — [#4374](https://github.com/github/copilot-cli/issues/4374) *(Open, 6 👍)*
在包含 Azure DevOps git remote 的仓库中执行 `/mcp search` 会返回 400 Bad Request，破坏了混合环境下的 MCP 服务发现。

**8. `--max-autopilot-continues` not persistable** — [#4454](https://github.com/github/copilot-cli/issues/4454) *(Open, 2 comments)*
Launch-flag-only control with no settings key, env var, or mid-session adjustment via `/limits`. Limits adoption of autopilot for long-running tasks.
→ **8. `--max-autopilot-continues` 无法持久化** — [#4454](https://github.com/github/copilot-cli/issues/4454) *(Open, 2 条评论)*
该控制项仅支持启动参数，没有对应的 settings 键、环境变量，也无法通过 `/limits` 在会话中途调整。限制了自动驾驶模式在长时任务中的使用。

**9. Credential Manager flooding on Windows** — [#5591](https://github.com/github/copilot-cli/issues/5591) *(Open, 2 comments)*
CLI accumulates hundreds of `copilot-mcp-oauth` entries in Windows Credential Manager, eventually causing `CredWrite` error 8 and blocking other applications entirely.
→ **9. Windows 凭证管理器条目泛滥** — [#5591](https://github.com/github/copilot-cli/issues/5591) *(Open, 2 条评论)*
CLI 在 Windows 凭证管理器中累积了数百条 `copilot-mcp-oauth` 条目，最终导致 `CredWrite` error 8，完全阻塞其他应用程序的凭证写入。

**10. VS Code workspace trust skips MCP server loading** — [#5712](https://github.com/github/copilot-cli/issues/5712) *(Open, 1 comment)*
Trusted VS Code workspace is counted as trusted by CLI, but workspace MCP servers (`.mcp.json`) are skipped with "folder is not trusted," preventing MCP server loading from VS Code integrated terminal.
→ **10. VS Code workspace trust 跳过 MCP 服务器加载** — [#5712](https://github.com/github/copilot-cli/issues/5712) *(Open, 1 条评论)*
被信任的 VS Code workspace 在 CLI 中被判定为可信，但 workspace MCP 服务器（`.mcp.json`）却被跳过并提示"文件夹不受信任"，导致无法从 VS Code 集成终端加载 MCP 服务器。

**Section 4: Key PR Progress**
→ 关键 PR 进展

| PR | Author | Summary |
→ | PR | 作者 | 摘要 |

| [#4355](https://github.com/github/copilot-cli/pull/4355) | XavierMP14 | Merge PR — open since August, purpose not summarized in data. |
→ | [#4355](https://github.com/github/copilot-cli/pull/4355) | XavierMP14 | 合并 PR — 自 8 月开放，数据中未提供目的说明。 |

| [#5710](https://github.com/github/copilot-cli/pull/5710) | XavierMP14 | Adds initial devcontainer configuration for local development environments. |
→ | [#5710](https://github.com/github/copilot-cli/pull/5710) | XavierMP14 | 新增本地开发环境的 devcontainer 配置文件。 |

*Note: PR activity is low today with only 2 open PRs in the last 24 hours.*
→ *注：今日 PR 活动较少，过去 24 小时内仅有 2 个开放 PR。*

**Section 5: Feature Request Trends**
→ 功能请求趋势

Aggregating across all open Issues and PRs, the following themes dominate the community's wishlist:
→ 综合所有开放 Issues 和 PR，以下主题在社区需求中占据主导地位：

| Theme | Frequency | Notable Issues |
→ | 主题 | 频率 | 值得关注的问题 |

| **MCP (Model Context Protocol) improvements** | High | Authenticated registry reads (#3772), enterprise registry search (#4999), OAuth flow UX (#5452), remote server lifecycle (#4818), VS Code workspace trust (#5712) |
→ | **MCP（模型上下文协议）改进** | 高 | 认证注册表读取 (#3772)、企业注册表搜索 (#4999)、OAuth 流程用户体验 (#5452)、远程服务器生命周期 (#4818)、VS Code workspace 信任 (#5712) |

| **Terminal input / clipboard reliability** | High | Paste in terminal (#1733), Ctrl+V in free-text answers (#5711), permission prompt Enter key (#5713), voice dictation language targeting (#5710 PR) |
→ | **终端输入 / 剪贴板可靠性** | 高 | 终端粘贴 (#1733)、自由文本回答中的 Ctrl+V (#5711)、权限提示回车键 (#5713)、语音听写语言定向 (#5710 PR) |

| **Session and state management** | Medium | Lock file reclamation (#4805), session resumption (#4818), `--max-autopilot-continues` persistability (#4454), queued messages visibility (#5706) |
→ | **会话和状态管理** | 中 | 锁文件回收 (#4805)、会话恢复 (#4818)、`--max-autopilot-continues` 持久化 (#4454)、队列消息可见性 (#5706) |

| **Enterprise / multi-platform configuration** | Medium | Platform-specific sandbox rules (shipped in v1.0.124-0), long path handling on Windows (#5095), Perforce depot wildcard classification (#5521) |
→ | **企业 / 多平台配置** | 中 | 平台差异化沙盒规则（已在 v1.0.124-0 发布）、Windows 长路径处理 (#5095)、Perforce depot 通配符分类 (#5521) |

| **UI/UX and accessibility** | Medium | Classic transcript opt-in (#5699), timeline expansion defaults (#2959, #5137), OS theme vs. terminal theme mismatch (#4961), thinking blocks display (#5714) |
→ | **UI/UX 和无障碍** | 中 | 经典对话记录可选恢复 (#5699)、时间线展开默认值 (#2959, #5137)、系统主题与终端主题不匹配 (#4961)、思考块显示 (#5714) |

| **Agent capabilities** | Low | Custom notifications via desktop app (#5715), calendar event management (#5708, #5709), context memory visibility (#5706) |
→ | **Agent 能力** | 低 | 通过桌面应用自定义通知 (#5715)、日历事件管理 (#5708, #5709)、上下文记忆可见性 (#5706) |

**Section 6: Developer Pain Points**
→ 开发者痛点

The following frustrations are recurring or high-frequency across the issue tracker:
→ 以下问题在 issue 跟踪器中反复出现或高频提及：

1. **Clipboard operations are unreliable** — Paste fails in terminal sessions, in OAuth broker windows, and in free-text answer fields. This is the single most reported interaction regression.
→ 1. **剪贴板操作不可靠** — 粘贴在终端会话、OAuth 代理窗口和自由文本回答字段中均会失败。这是报告次数最多的交互回退问题。

2. **MCP OAuth flows are a friction point** — The native Microsoft broker on Windows blocks fundamental operations (copy/paste), while unauthenticated registry reads create security concerns for enterprise users.
→ 2. **MCP OAuth 流程存在摩擦点** — Windows 上的 Microsoft 原生代理阻塞了基本操作（复制/粘贴），而未经认证的注册表读取也给企业用户带来安全隐患。

3. **Session lifecycle bugs** — Lock files not being reclaimed, remote MCP servers failing after `/clear`, and session metadata API errors when Copilot Memory is loaded indicate fragile session state management.
→ 3. **会话生命周期缺陷** — 锁文件未被回收、`/clear` 后远程 MCP 服务器失败、Copilot Memory 加载时出现会话元数据 API 错误，这些都表明会话状态管理较为脆弱。

4. **Enterprise MCP registry gaps** — Search fails in Azure DevOps repos, results show only public catalog entries, and no authentication options create a fragmented experience for enterprise developers.
→ 4. **企业 MCP 注册表存在缺口** — Azure DevOps 仓库中搜索失败、结果仅显示公开目录条目、缺少认证选项，这些问题给企业开发者带来了碎片化的体验。

5. **Configuration lacks persistence** — Many controls (e.g., `--max-autopilot-continues`, timeline expansion defaults) are launch-flag-only with no way to persist or adjust them mid-session, reducing ergonomic utility.
→ 5. **配置缺乏持久化** — 许多控制项（如 `--max-autopilot-continues`、时间线展开默认值）仅支持启动参数，无法持久化或在中途调整，降低了人机交互的实用性。

6. **Windows-specific headless failures** — Sandbox mode exits with `0xC0000142` in scheduled tasks, long paths (>256 chars) are rejected in non-interactive runs, and Credential Manager grows unbounded.
→ 6. **Windows 特有的无头模式故障** — 沙盒模式在计划任务中以 `0xC0000142` 退出、长路径（>256 字符）在非交互式运行时被拒绝、凭证管理器无限增长。

7. **Theming inconsistencies** — The CLI follows OS app theme instead of terminal background on Windows, making text unreadable after mid-session theme switches.
→ 7. **主题不一致** — CLI 在 Windows 上跟随系统应用主题而非终端背景色，导致会话中途切换主题后文字不可读。

*Digest generated from GitHub Copilot CLI data — 2026-12-09*
→ *本速报基于 GitHub Copilot CLI 数据生成 — 2026-12-09*
</think>


# GitHub Copilot CLI 社区速报 — 2026-12-09

---

## 1. 今日要点

Copilot CLI 团队在一天内连发了四个小版本（v1.0.124-0 到 v1.0.124-3），带来了平台差异化的沙盒文件系统规则、语音听写支持，以及 Linux 上的 Computer Use 功能。与此同时，社区正苦于终端会话中反复出现的剪贴板和键盘输入回退问题，对 MCP OAuth 流程在 Windows 上阻塞粘贴操作的抱怨也与日俱增。

---

## 2. 版本发布

| 版本 | 日期 | 关键变更 |
|---------|------|-------------|
| **v1.0.124-3** | 2026-12-09 | `/sandbox` 现已支持按目标操作系统展示和编辑文件系统规则，互不影响；修复了项目扩展审批恢复后聊天输入框不可用的问题。 |
| **v1.0.124-2** | 2026-12-09 | 语音听写可在 Copilot 提问时回答自由文本提示；助手备注直接显示在精简时间线中；新增 `COPILOT_BLIND_MODEL_LABEL` 用于自定义模型标签。 |
| **v1.0.124-1** | 2026-12-09 | 新增 `voice.language` 设置项用于指定听写语言；图片预览限制从 10 MiB 提升至 20 MiB；修复了搜索进度标签和 `/share` 文件夹命名问题。 |
| **v1.0.124-0** | 2026-12-09 | 通过 `sandbox.userPolicy.filesystem.platforms` 实现平台差异化沙盒规则；远程 MCP 服务器的 OAuth 作用域无需显式指定客户端 ID；**Linux 现已支持 Computer Use**。 |
| **v1.0.123** | 2026-12-08 | CLI 在技能信息因 `SKILL_CHAR_BUDGET` 被截断时会发出警告；编程式工具调用现已在 `/settings` 中改为可选启用。 |

---

## 3. 热门议题

### 🔴 高影响 / 高互动

**1. GitHub Copilot Terminal 粘贴功能失效** — [#1733](https://github.com/github/copilot-cli/issues/1733) *(已关闭, 10 👍)*
PowerShell 和 CMD 用户无法粘贴；右键菜单会插入乱码。该问题影响了所有 Windows 环境的日常工作效率。已标记为已解决关闭。

**2. Ubuntu 上的 keychain 支持失效** — [#2165](https://github.com/github/copilot-cli/issues/2165) *(Open, 24 👍)*
`secret-tool` 依赖未在文档中说明，导致 Ubuntu 上静默认证失败。对依赖 keychain 凭证存储的 Linux 开发者影响严重。已有 9 条评论且持续增长。

**3. 会话锁文件导致会话无法恢复** — [#4805](https://github.com/github/copilot-cli/issues/4805) *(Open, 8 条评论)*
崩溃宿主遗留的过期 `inuse.<pid>.lock` 文件永远无法被回收，即使会话数据完好无损也会导致已保存的会话无法访问。影响了依赖会话恢复功能的用户。

**4. MCP OAuth 原生代理在 Windows 上阻塞粘贴功能** — [#5452](https://github.com/github/copilot-cli/issues/5452) *(Open, 3 条评论)*
Entra 认证 MCP 服务器的 Microsoft 账户代理窗口（OneAuth）完全禁用了复制/粘贴功能，导致无法输入密码。迫使用户手动输入凭证。

**5. 经典对话记录移除** — [#5699](https://github.com/github/copilot-cli/issues/5699) *(Open, 3 👍)*
v1.0.120 移除了经典对话记录；用户希望将其作为可选功能恢复，因为精简模式会隐藏推理过程和工具调用细节。2 天内获得 3 个赞，正在获得关注。

### 🟡 正在获得关注的功能请求

**6. 企业 MCP 注册表的认证读取** — [#3772](https://github.com/github/copilot-cli/issues/3772) *(Open, 6 👍)*
使用 Azure API Center 作为 MCP 注册表的企业被迫将其暴露为匿名访问。认证支持是受监管环境的必要条件。

**7. `/mcp search` 在 Azure DevOps 远程仓库中失败** — [#4374](https://github.com/github/copilot-cli/issues/4374) *(Open, 6 👍)*
在包含 Azure DevOps git remote 的仓库中执行 `/mcp search` 会返回 400 Bad Request，破坏了混合环境下的 MCP 服务发现。

**8. `--max-autopilot-continues` 无法持久化** — [#4454](https://github.com/github/copilot-cli/issues/4454) *(Open, 2 条评论)*
该控制项仅支持启动参数，没有对应的 settings 键、环境变量，也无法通过 `/limits` 在会话中途调整。限制了自动驾驶模式在长时任务中的使用。

**9. Windows 凭证管理器条目泛滥** — [#5591](https://github.com/github/copilot-cli/issues/5591) *(Open, 2 条评论)*
CLI 在 Windows 凭证管理器中累积了数百条 `copilot-mcp-oauth` 条目，最终导致 `CredWrite` error 8，完全阻塞其他应用程序的凭证写入。

**10. VS Code workspace trust 跳过 MCP 服务器加载** — [#5712](https://github.com/github/copilot-cli/issues/5712) *(Open, 1 条评论)*
被信任的 VS Code workspace 在 CLI 中被判定为可信，但 workspace MCP 服务器（`.mcp.json`）却被跳过并提示"文件夹不受信任"，导致无法从 VS Code 集成终端加载 MCP 服务器。

---

## 4. 关键 PR 进展

| PR | 作者 | 摘要 |
|----|--------|---------|
| [#4355](https://github.com/github/copilot-cli/pull/4355) | XavierMP14 | 合并 PR — 自 8 月开放，数据中未提供目的说明。 |
| [#5710](https://github.com/github/copilot-cli/pull/5710) | XavierMP14 | 新增本地开发环境的 devcontainer 配置文件。 |

*注：今日 PR 活动较少，过去 24 小时内仅有 2 个开放 PR。*

---

## 5. 功能请求趋势

综合所有开放 Issues 和 PR，以下主题在社区需求中占据主导地位：

| 主题 | 频率 | 值得关注的问题 |
|-------|-----------|----------------|
| **MCP（模型上下文协议）改进** | 高 | 认证注册表读取 (#3772)、企业注册表搜索 (#4999)、OAuth 流程用户体验 (#5452)、远程服务器生命周期 (#4818)、VS Code workspace 信任 (#5712) |
| **终端输入 / 剪贴板可靠性** | 高 | 终端粘贴 (#1733)、自由文本回答中的 Ctrl+V (#5711)、权限提示回车键 (#5713)、语音听写语言定向 (#5710 PR) |
| **会话和状态管理** | 中 | 锁文件回收 (#4805)、会话恢复 (#4818)、`--max-autopilot-continues` 持久化 (#4454)、队列消息可见性 (#5706) |
| **企业 / 多平台配置** | 中 | 平台差异化沙盒规则（已在 v1.0.124-0 发布）、Windows 长路径处理 (#5095)、Perforce depot 通配符分类 (#5521) |
| **UI/UX 和无障碍** | 中 | 经典对话记录可选恢复 (#5699)、时间线展开默认值 (#2959, #5137)、系统主题与终端主题不匹配 (#4961)、思考块显示 (#5714) |
| **Agent 能力** | 低 | 通过桌面应用自定义通知 (#5715)、日历事件管理 (#5708, #5709)、上下文记忆可见性 (#5706) |

---

## 6. 开发者痛点

以下问题在 issue 跟踪器中反复出现或高频提及：

1. **剪贴板操作不可靠** — 粘贴在终端会话、OAuth 代理窗口和自由文本回答字段中均会失败。这是报告次数最多的交互回退问题。

2. **MCP OAuth 流程存在摩擦点** — Windows 上的 Microsoft 原生代理阻塞了基本操作（复制/粘贴），而未经认证的注册表读取也给企业用户带来安全隐患。

3. **会话生命周期缺陷** — 锁文件未被回收、`/clear` 后远程 MCP 服务器失败、Copilot Memory 加载时出现会话元数据 API 错误，这些都表明会话状态管理较为脆弱。

4. **企业 MCP 注册表存在缺口** — Azure DevOps 仓库中搜索失败、结果仅显示公开目录条目、缺少认证选项，这些问题给企业开发者带来了碎片化的体验。

5. **配置缺乏持久化** — 许多控制项（如 `--max-autopilot-continues`、时间线展开默认值）仅支持启动参数，无法持久化或在中途调整，降低了人机交互的实用性。

6. **Windows 特有的无头模式故障** — 沙盒模式在计划任务中以 `0xC0000142` 退出、长路径（>256 字符）在非交互式运行时被拒绝、凭证管理器无限增长。

7. **主题不一致** — CLI 在 Windows 上跟随系统应用主题而非终端背景色，导致会话中途切换主题后文字不可读。

---

*本速报基于 GitHub Copilot CLI 数据生成 — 2026-12-09*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation - no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code spans, numbers, dates verbatim
4. Keep project names, slugs, version tags, file paths, API identifiers in original form
5. Use natural technical Chinese - not literal word-for-word

Let me go through this section by section:

**Title/Header:**
"OpenCode Community Digest — 2026-12-09"
→ "OpenCode 社区周报 — 2026-12-09"

**Today's Highlights:**
Keep as is, translate the description.

**Releases section:**
Translate descriptions, keep version numbers, PR numbers, file paths.

**Hot Issues table:**
Translate the descriptions and "Why It Matters" column.

**Key PR Progress:**
Translate descriptions.

**Feature Request Trends:**
Translate the descriptions.

**Developer Pain Points:**
Translate the titles and descriptions.

Let me be careful with technical terms:
- "connection pooling" → 连接池
- "MCP servers" → MCP 服务器
- "terminal client" → 终端客户端
- "preview" → 预览版
- "infinite loop" → 无限循环
- "plan mode" → 计划模式
- "renderer freeze" → 渲染器冻结
- "auto-compaction" → 自动压缩
- "livelock" → 活锁
- "tool calls" → 工具调用
- "step limit" → 步数限制
- "loop protection" → 循环保护
- "plugin ecosystem" → 插件生态
- "session lifecycle" → 会话生命周期
- "tool governance" → 工具治理
- "cross-platform" → 跨平台


- "subagent" → 子代理
- "background task" → 后台任务
- "model catalog" → 模型目录
- "focus" → 焦点/键盘焦点
- "permission prompt" → 权限提示

I'll write out the complete translation now, maintaining the exact Markdown structure and formatting throughout.
</think>


# OpenCode 社区周报 — 2026-12-09

## 本期要闻

OpenCode v2.5.0 为远程 MCP 服务器带来了连接池功能，显著降低了多目录工作场景下的连接开销。基于 Rust 的全新 `opencode-native` 终端客户端已进入第三预览版（v0.1.0-preview.3），提供轻量级的 Electron TUI 替代方案。社区围绕无限循环保护、焦点窃取式权限提示、模型目录获取可靠性等痛点展开讨论。

---

## 版本发布

### v2.5.0
远程 MCP 服务器现在跨所有打开的目录共享单一连接，而非每个目录单独建立连接。这解决了用户同时打开大量目录时"连接数爆炸"的问题。可通过 `pool: false` 对单个服务器禁用此特性。

- [anomalyco/opencode#68977](https://github.com/anomalyco/opencode/issues/68977)

### opencode-native v0.1.0-preview.1 / .2 / .3
OpenCode 全新 Rust 编写的终端客户端，现已发布第三预览版。它复刻了 `opencode` TUI 的体验，并将同一服务器二进制文件打包在内。现已提供 Linux x64、macOS、Windows 和 Linux arm64 的构建版本。反馈问题时请注明客户端类型为 `opencode-native`。

---

## 热门 Issue

| # | Issue | 为何值得关注 | 评论数 |
|---|-------|--------------|----------|
| **#45278** | [订阅满 3 个月后支付被拒](https://github.com/anomalyco/opencode/issues/45278) | 订阅用户明明支付方式有效却被意外锁定——直接影响收入留存。36 个 👍。 | 52 |
| **#40993** | [支持 Agent Plugins 规范](https://github.com/anomalyco/opencode/issues/40993)（已关闭） | OpenCode 现已兼容供应商中立的 [agent-plugins.org](https://agent-plugins.org/specification) 规范，可将技能与 MCP 服务器打包为可移植插件。 | 23 |
| **#45442** | [子代理无限循环 — 364 次相同工具调用，耗时 50 分钟](https://github.com/anomalyco/opencode/issues/45442) | 后台子代理在无循环保护的情况下连续发起 **364 次相同的 `grep` 调用**，造成灾难性的 token 消耗。 | 13 |
| **#53955** | [代理在计划模式下执行编辑操作](https://github.com/anomalyco/opencode/issues/53955) | 计划模式——本应阻止执行——却反复违反协议、擅自应用破坏性变更，带来安全与数据完整性风险。 | 13 |
| **#68605** | [Windows 上渲染器冻结 — 挂起 7 小时，无日志](https://github.com/anomalyco/opencode/issues/68605) | Windows 11 桌面客户端挂起数小时且无诊断输出，此前出现 `destroyed-layer-target` 错误。严重的可靠性问题。 | 10 |
| **#53433** | [工具调用无超时限制 — 步骤永久挂起](https://github.com/anomalyco/opencode/issues/53433) | 一个未完成的工具调用会永久卡住会话；只有 `session.interrupt` 或重启才能恢复。用户两小时内遇到约 15 次。 | 5 |
| **#68563** | [自动压缩活锁 — 23 次压缩，0 次编辑](https://github.com/anomalyco/opencode/issues/68563) | 使用 64k 上下文模型时，自动压缩每次完成后重新读取工作集，使代理陷入循环。 | 4 |
| **#68565** | [审批弹窗在输入中途窃取焦点](https://github.com/anomalyco/opencode/issues/68565) | 用户打字时弹出的权限请求会劫持键盘输入，导致意外点击"始终允许"——潜在的安全隐患。 | 4 |
| **#67104** | [慢速网络下模型目录获取超时](https://github.com/anomalyco/opencode/issues/67104) | 约 11.6 MB 的目录数据硬编码 ~10 秒超时，在慢速网络下阻塞启动约 21 秒，阻碍开发者工作流。 | 3 |
| **#69311** | [GET /api/session 返回过期的 `time.idle`](https://github.com/anomalyco/opencode/issues/69311) | 会话 API 返回的 `time.idle` 比实际滞后 1.5+ 小时，导致多代理调度器误判活动状态。 | 3 |

---

## 重要 PR 进展

| # | PR | 改动内容 |
|---|-----|--------------|
| **#69341** | [feat(plugins): Gimble 无密钥代理和 MCP 插件](https://github.com/anomalyco/opencode/pull/69341) | 新增可选插件，集成 [Gimble](https://gimble.app)——一个支持 Touch ID 解锁的密钥保险库和主机绑定的本地代理。 |
| **#69326** | [feat(core): mux-v1 二进制通道多路复用](https://github.com/anomalyco/opencode/pull/69326) | 为机器新增 `mux-v1` 二进制通道多路复用，配合 worker 端对应实现。 |
| **#69229** | [feat(core): 将 Claude Agent 迁移至 Anthropic 提供商](https://github.com/anomalyco/opencode/pull/69229) | 将"Claude Agent"登录入口纳入 Anthropic 提供商，与 OpenAI 的 ChatGPT 登录处理方式保持一致。 |
| **#69321** | [feat(core): 代理默认步数限制](https://github.com/anomalyco/opencode/pull/69321) | 代理现默认限制 100 步；显式 `steps` 配置仍会覆盖默认值。在最后一步时，工具将被禁用，模型输出总结。 |
| **#69328** | [fix(core): 解析 WSL sidecar 的 ~/.local/bin 和 Claude Agent PATH](https://github.com/anomalyco/opencode/pull/69328) | Windows Desktop + WSL sidecar 现可正确解析 `~/.local/bin` 供 Claude Agent 和 WSL PATH 使用，修复安装检测。 |
| **#69320** | [fix(core): 查找 PATH 外的原生 Claude Code 安装](https://github.com/anomalyco/opencode/pull/69320) | 即使 `~/.local/bin` 不在服务器 PATH 中，OpenCode 现也能检测到原生 Claude Code 安装。 |
| **#69330** | [fix(tui): 弹窗出现时保持编辑器焦点](https://github.com/anomalyco/opencode/pull/69330) | 权限/询问弹窗不再在用户输入时窃取键盘焦点。修复 #68565。 |
| **#69335** | [fix(tui): 加载路径含 `#` 的插件](https://github.com/anomalyco/opencode/pull/69335) | TUI 现可正确加载路径中含 `#`（如符号链接路径）的插件目录。修复 #68584。 |
| **#69329** | [fix(cli): 在首次会话前等待 ACP 目录提供商就绪](https://github.com/anomalyco/opencode/pull/69329) | 冷启动 `opencode acp` 现会等待激活后才注册的提供商，防止目录遗漏。 |
| **#69331** | [fix(app): 保留挂起转换期间添加的标签页](https://github.com/anomalyco/opencode/pull/69331) | 在 Suspense 持有的 `startTransition` 期间添加的标签页现可正确跨重启持久化。修复 #68871。 |

---

## 功能需求趋势

通过对 open issue 和 PR 的分析，以下是当前主导性的功能方向：

1. **代理可靠性与循环保护** — 多起关于无限循环（子代理、自动压缩）、无界工具调用、缺乏步数预算的报告。新增的默认 100 步限制（#69321）是对此的直接响应；子代理的循环守卫仍待实现。

2. **MCP 与插件生态** — Agent Plugins 规范支持（#40993）现已合并。Google MCP 的 OAuth 离线访问（#59820）、含特殊字符的插件目录加载（#69335）、全新的 Gimble MCP 插件（#69341）均显示出强劲的发展势头。

3. **会话与状态管理** — 会话重启时的模型选择（#67553）、`time.idle` 过期问题（#69311）、子代理挂起（#69339）、标签页持久化（#69331）表明会话生命周期是反复出现的复杂领域。

4. **工具治理** — `read`/`edit` 规则可被 shell、MCP 工具和 `--file` 绕过（#67050）。工具调用超时（#53433）和未知工具名重放（#65822）揭示了工具调用生命周期管理的缺口。

5. **跨平台质量** — Windows 渲染器冻结（#68605）、浅色主题终端可见性（#69057）、WSL PATH 解析（#69328）反映出持续的平台适配工作量。

---

## 开发者痛点

- **子代理与后台任务控制**：中断会话不会停止其子代理任务，这些任务在服务重启后仍然存活（#66398）。会话可能进入永久"幽灵"挂起状态（#69339）。

- **模型目录网络依赖**：硬编码的超时配合约 11.6 MB 的目录数据，在慢速网络下阻塞启动约 21 秒（#67104）——对于开发者工具来说，这是一个脆弱的依赖。

- **TUI 焦点与权限 UX**：权限弹窗在输入中途窃取焦点（#68565），`permission.evaluate` 钩子的消息不显示（#67437），导致不可预测的安全提示。

- **插件加载脆弱性**：路径含 `#` 或通过 `cli.json` 注册的插件在冷启动时以 `EISDIR` 失败（#68584），增加了基于插件的开发工作流的复杂度。

- **支付与订阅问题**：高流量 #45278（52 条评论）表明计费可靠性是托管服务的信任关键面。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content while keeping all Markdown structure intact
2. Keep URLs, numbers, dates, issue references, project names, etc. as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me translate section by section carefully.
</think>


# Pi 社区日报 — 2026-12-09

---

## 1. 今日要闻

过去 24 小时以大量分类（triage）和修复为主 — **没有新版本发布**，但跨 durability、MCP 和 TUI 组件共关闭了 21 个 issues 和 8 个 PRs。今天新增了两个未分类的 bug：一个涉及 `pi-durable` 中的 sleep-wake 死锁，另一个涉及 MCP Notion 集成中的 OAuth refresh-token 丢失。正面进展方面，有两个新 PR（#12936、#12932）推进了 external-account 插件架构，引入了共享凭证和登录流程。

---

## 2. 版本发布

过去 24 小时内无新版本发布。

---

## 3. 热门 Issues

| # | 标题 | 状态 | 重要性 | 社区反馈 |
|---|-------|--------|----------------|-------------------|
| **#11127** | 允许配置空闲缓存预热的有效时长 | OPEN | 提议为空闲缓存预热添加可配置的 TTL（默认 30 分钟），以便用户将刷新时机与 prompt-cache TTL 对齐。当前为硬编码，在多小时空闲会话场景下受限。 | 7 条评论，1 个 👍 — 正在热烈讨论 `cacheWarming: "idle"` 与 prompt-cache TTL 的配合方式。 |
| **#10702** | llama.cpp provider 忽略 graded reasoning_effort，且卸载模型时丢失 thinking 内容 | OPEN | 内置 llama.cpp provider 存在两个缺口：graded effort 被忽略，且模型卸载后 thinking 内容丢失（继 #9528 之后）。影响使用本地模型且支持 thinking 的用户。 | 6 条评论，3 个 👍 — 被视为本地模型功能对齐的优先修复项。 |
| **#12208** | JSON 模式下代理出错仍返回成功退出码 | OPEN | `pi --mode json` 在助手消息 `stopReason: "error"` 时返回退出码 0，而同一失败在文本模式下返回 1。包装 pi 的脚本无法在 JSON 模式下感知失败轮次。 | 5 条评论 — 修复已在 #12913 中落地（见下文），该 issue 可能即将关闭。 |
| **#12939** | pi-durable: 在 reconcile pass 中到期的 sleep 永远不会被唤醒（没有 onWake） | CLOSED | 当任务 `until` 在 reconcile pass 期间触发时，`harness.wake()` 返回 `{ active: true }` 但没有 `at`，`waitForIdle()` 永远不会 resolve。这是一个严重的 durability 回归。 | 2 条评论 — 今日新增，尚未修复 / 待加 triage 标签。 |
| **#12931** | MCP OAuth: 在短生命周期 RPC 进程中途刷新时，轮换后的 refresh token 丢失 | CLOSED | Notion 每次使用都会轮换 refresh token；若 pi 的 RPC 子进程（每 30 分钟启动一次）在刷新中途被 SIGKILL，Notion 会完全撤销该授权。用户静默失去 MCP 访问权限。 | 2 条评论 — 今日新增；需要原子化的 token 持久化或重试保护机制。 |
| **#12938** | fullscreen 模式下 ctx.ui.onTerminalInput 永远收不到焦点事件 | CLOSED | `tuiMode: "fullscreen"` 时，`\x1b[I` / `\x1b[O` 焦点事件不再传递给依赖 `ctx.ui.onTerminalInput` 的扩展。导致依赖 tab-badge 清除的扩展失效。 | 1 条评论 — TUI 焦点路由在 fullscreen 模式下的回归问题。 |
| **#12935** | pi-durable: 长度截断低于 maxTokens 时直接标记为 done，而不是压缩并重试 | CLOSED | 当模型因上下文压力提前停止（远低于 `maxTokens`）时，运行被标记为 `done`，而不是通过 `isRecoverableLength` 触发压缩/重试。OpenAI reasoning 模型可能只返回一个不含文本或工具调用的 reasoning item。 | 1 条评论 — 核心 durability 恢复循环问题。 |
| **#12933** | 在 iTerm2 + tmux 3.7c 下多行粘贴会直接提交 prompt | CLOSED | 在 iTerm2 + tmux 3.7c 中，用 Cmd+V 粘贴两行文本时 prompt 被直接提交，无需按回车。与历史问题 #2376 类似。可复现；同一环境下 Codex/Claude Code 不受影响。 | 1 条评论 — 终端输入处理边界情况。 |
| **#12927** | RPC prompt 响应在自动压缩期间阻塞（RpcClient 在 30 秒超时） | CLOSED | 当空闲会话仍在自动压缩时，`RpcClient.prompt()` 在 30 秒处超时；大上下文可能需要 60 秒以上。调用方收到超时错误，但此时 Pi 实际上已经在工作了。 | 1 条评论 — CI/CD 集成场景下的 RPC 可靠性问题。 |
| **#12928** | 切换到小上下文模型后自动压缩失败 | CLOSED | 从大上下文（1M）切换到小上下文（200k）模型后，自动压缩和 `/compact` 命令永久失败，报 `400 prompt is too long`，因为 `generateSummary()` 将完整历史序列化到一个请求中。 | 1 条评论 — 跨模型上下文迁移回归问题。 |

---

## 4. 重点 PR 进展

| # | 标题 | 状态 | 变更内容 |
|---|-------|--------|-------------|
| **#12936** | feat(p4): 在 external account 插件间共享凭证生命周期 | **OPEN** | 将凭证替换和刷新协调逻辑提取为共享代码，使 external-account 插件能保留自己的账户记录，同时避免重复生命周期代码。 |
| **#12932** | feat(p4): 在插件间共享外部登录流程 | **OPEN** | 将服务器端登录交互和页面 UI 提取为共享逻辑，使 account 插件能够复用与 model provider 相同的流程（Google Workspace、Microsoft Workspace、原生 MCP）。 |
| **#12929** | feat(mcp,coding-agent): 在每个 MCP 调用上标注调用代理身份 | CLOSED | 在每个 MCP 调用中嵌入调用代理的身份信息，使 MCP 服务器能够正确归属请求。 |
| **#12925** | feat(p4,chord,durable): 将 p4 名称重命名为 pi | CLOSED | p4 更名为 pi：内置插件（`pi.notes`）、类型、接口、视图、路由、存储、注册表和代理工具名（`pi__notes__notes__add`、`pi__things__workspace__things`）均已重命名。`p4` 命令、包名和 `~/.p4/` 目录保持不变。 |
| **#12926** | feat(ai,tui,coding-agent): 对模型排序和打标签；在缓存副本和草稿上方列出 llama.cpp 预设 | CLOSED | 修复 `/model` 列表，使 llama.cpp router 在预设使用 `hf-repo`/`hf-repo-draft` 时不再将 HuggingFace 缓存下载项重复列出。在选择器中增加模型排序和标签。 |
| **#12923** | fix(p4): 浏览器中拒绝登录链接后仍显示已登录并提供继续到 Pi 的选项 | CLOSED | 当用户重新打开失效/已撤销的登录链接（书签或旧聊天消息中的链接）时，展示专属页面，而不是静默打开 Pi。涵盖所有者链接和邀请链接。 |
| **#12913** | fix(coding-agent): JSON 模式下最终轮次失败时退出非零 | CLOSED | `pi --mode json` 现在根据最终助手消息计算退出码（与文本模式一致），涵盖 error、abort 和 output-token-limit 停止原因。修复了 #12208 中追踪的问题。 |
| **#12635** | fix(chord,p4): macOS 和 BSD 上的进程锁是内核锁，随持有者结束而释放 | CLOSED | 在 macOS/BSD 上，Chord 进程锁是 `$TMPDIR` 中的 socket 文件；被 SIGKILL 的持有者退出后文件仍残留，导致所有后续锁请求永久阻塞。切换为内核级 advisory lock。 |
| **#12900** | feat(p4): 从环境变量和 pi 1.0 导入 provider 登录信息 | CLOSED | 新增内置插件 `p4.login-import`：主页上一张卡片，检测机器上的 model-provider API 密钥，并允许所有者选择导入。 |
| **#12902** | feat: /model 过滤掉重复项和草稿模型 | CLOSED | `/model` 现在过滤掉草稿模型和已写入预设中的重复项，提升选择器的清晰度。 |
| **#11371** | feat(ai): 通过 Google Vertex AI 提供 Claude 模型服务 | **OPEN** | 通过 Vertex AI 的 Anthropic Messages API 添加 13 个非废弃 Claude 模型（如 `claude-opus-4-8@default`）。复用 Anthropic Messages 实现，仅需 `fetch` 包装层。 |
| **#12808** | examples: 添加 models-metadata 扩展示例 | **OPEN** | 在 `packages/coding-agent/examples/extensions/` 下添加示例扩展 `models-metadata`，包含 `models_metadata` 工具和 `/models-metadata <file>` 命令，用于校验模型事实文档。 |

---

## 5. 热门讨论

### 创意与提案
- **[#4444](https://github.com/earendil-works/pi/discussions/4444) — 支持 Agent Client Protocol (ACP)** *(5 条评论，58 个 👍)*  
  提议采用标准的 [Agent Client Protocol](https://agentclientprotocol.com/) 作为 pi 专有 RPC 模式的替代方案，使编辑器集成无需 pi 专用的客户端代码。社区反响热烈，是近期所有讨论中点赞最多的。

- **[#12906](https://github.com/earendil-works/pi/discussions/12906) — 我在 pi-durable 上构建了一个持久化多代理集群** *(0 条评论，1 个 👍)*  
  一个"show and tell"帖子，描述了使用 `pi-durable` 运行数百个代理（每个拥有独立上下文）的多日内部审计项目，调度器建立在 pi 的持久化原语之上。

---

## 6. 功能需求趋势

综合开放 issues 和讨论热度，以下方向需求最为集中：

| 主题 | 代表性 issues | 备注 |
|-------|-----------------------|-------|
| **缓存和上下文调优** | #11127（可配置的缓存预热时长） | 用户希望精细控制后台刷新周期 |
| **本地模型功能对齐** | #10702（llama.cpp thinking/reasoning 支持） | graded effort 和 thinking 内容处理在 llama.cpp 中仍有缺失 |
| **跨模型上下文管理** | #12928、#12914（模型切换时的自动压缩） | 从大上下文切换到小上下文时压缩失败；需要多请求式摘要 |
| **Durability 健壮性** | #12939、#12935（sleep 唤醒、长度截断恢复） | `isRecoverableLength` / reconcile-pass 路径存在多个缺口 |
| **环境变量驱动配置** | #12924（`baseUrl` 中支持环境变量） | `baseUrl` 应像 `apiKey` 一样支持 `$NAME` / `${NAME}` 形式 |
| **MCP 可靠性** | #12931（OAuth token 轮换）、#12915（受限端口） | MCP OAuth 和传输层边界情况是日益突出的痛点 |
| **TUI 一致性** | #12930（持久化 /resume 排序）、#12938（fullscreen 焦点） | 选择器默认项和焦点事件路由需要打磨 |

---

## 7. 开发者痛点

过去 24 小时活动中反复出现的挫折集中在三个领域：

1. **压缩和上下文迁移**：多个 bug（新旧均有）涉及模型切换后压缩失败、RPC 模式下压缩超时、以及长度截断被视为终止状态而非可恢复状态。这些问题综合指向上下文管理和 durability 之间脆弱的交互关系。

2. **OAuth / MCP 下 token 生命周期管理**：Notion refresh-token 轮换问题和 Azure OAuth 刷新 bug 都反映了短生命周期子进程调用（`pi --mode rpc`）不适合执行多步骤 token 交换。原子化的 token 持久化或守护进程模式的保护机制是缺失的一环。

3. **Fullscreen / 终端焦点回归**：`tuiMode: "fullscreen"` 的改动静默破坏了所有依赖 `ctx.ui.onTerminalInput` 的扩展的焦点事件传递。这说明 fullscreen 渲染路径需要一套针对终端输入事件的回归测试套件。

---

*日报结束 — 生成于 2026-12-09。数据来源为 `earendil-works/pi` GitHub 活动记录。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate the entire digest while following the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter.

Let me translate this carefully, section by section.
</think>



# Qwen Code 社区周报

**日期：** 2026-12-09
**仓库：** [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 今日要闻

v0.29.7 稳定版正式发布，带来了 Hosted Hook 输入处理的关键修复（对 60 KiB 以上的 payload 进行分块，预算 8 MiB）以及临时运行器管理器对远程 Docker daemon 的支持。社区仍在应对 CI 不稳定问题——Managed Agent 和 E2E 测试套件的多处门控失败各累积了 250+ 条评论，促使团队持续排查。在性能方面，多个针对会话扫描加速（SIMD 验证、增量索引）和轮询端点缓存的 PR 正在推进，标志着一轮重要的基础设施改进即将落地。

---

## 版本发布

### v0.29.7（稳定版）
**发布：** [v0.29.7](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7)

- **Hosted Hook 输入分块：** 超过 60 KiB 的输入现在会进行分块或外部引用，组合快照上限为 8 MiB（[#19393](https://github.com/QwenLM/qwen-code/pull/19393)）
- **临时运行器管理器：** 新增对控制远程 Docker daemon 的支持
- **SDK 捆绑包：** TypeScript SDK v0.1.48 现捆绑 CLI 0.29.7

### v0.29.7-preview.0
**发布：** [v0.29.7-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7-preview.0)

预览构建版本，用于稳定版发布前的验证。

### v0.29.6-nightly.20261208
**发布：** [v0.29.6-nightly.20261208.833e2a4b](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.6-nightly.20261208.833e2a4b)

- **冷启动目录加固：** 改进 sidecar 重试逻辑、ETag 未命中处理，并补全缓存键/LRU 测试覆盖（[#wenshao](https://github.com/QwenLM/qwen-code/pull/)）

---

## 热门 Issue

### 1. [Managed Agent 门控失败 — HostedMonitorRunFaultGatesIT](https://github.com/QwenLM/qwen-code/issues/18258)
**评论数：** 256 | **优先级：** P1 | **状态：** needs-triage

主 CI 的 Managed Agent 门控持续在 MySQL 8.4/Java 21 环境下出现 HostedMonitorRunFaultGatesIT 测试失败。这是 Issue 区流量最高的问题，表明托管会话故障注入测试存在系统性不稳定。社区正在积极调试故障门控行为。

### 2. [E2E 测试失败 — 未能定位测试用例](https://github.com/QwenLM/qwen-code/issues/18342)
**评论数：** 252 | **优先级：** P1 | **状态：** needs-triage

通用 E2E 测试套件失败，阻塞合并。缺少测试用例标识导致根因分析困难，该问题累积了大量社区关注，因为它阻碍了所有 PR 的进展。

### 3. [Qwen Code CI 失败 — check-failsafe-reports](https://github.com/QwenLM/qwen-code/issues/19126)
**评论数：** 13 | **状态：** CLOSED

Qwen Code CI 流水线中 failsafe 报告校验测试失败。已关闭，确认主分支已前进到失败提交之后。

### 4. [流式增量文本丢失 — OpenAI 兼容 provider](https://github.com/QwenLM/qwen-code/issues/19435)
**评论数：** 4 | **优先级：** P2 | **类别：** Core

**关键缺陷：** 使用 OpenAI 兼容 provider 时，包含增量 `delta.content` 分块时，响应开头的文本会被静默丢弃（例如 "1"、"10"、" days" 最终渲染为 "10 days"）。影响 v0.29.6 和 v0.29.4。相关修复 PR 将累积流式增量规范化改为可选启用（[#19589](https://github.com/QwenLM/qwen-code/pull/19589)）。

### 5. [Hosted Turns 分发积压泄漏](https://github.com/QwenLM/qwen-code/issues/19232)
**评论数：** 33 | **优先级：** P2 | **状态：** in-progress

提议停止丢失已完成的 Hosted Turns，并缩减驻留分发积压队列。这是 #19230 测量工作的后续，是一个影响高负载下会话可靠性的重要架构问题。

### 6. [Hosted 会话批量重新打开失败](https://github.com/QwenLM/qwen-code/issues/19580)
**评论数：** 4 | **优先级：** P2 | **类别：** managed-agent-server

空闲约 10 分钟后，Hosted 会话会挂起，需要重新打开。在云端运行中大量会话已挂起时，超过一半的 Turns 失败而非等待。这是并发负载下重新打开握手机制中的竞态条件。

### 7. [MCP 审批门控通过子 agent 定义绕过](https://github.com/QwenLM/qwen-code/issues/19414)
**评论数：** 3 | **优先级：** P1 | **安全**

**安全问题：** 项目级子 agent 定义（`.qwen/agents/*.md`）可以声明绕过 MCP 审批门控的 `mcpServers`。对于 `type: stdio` 的 server，审批流程被绕过——这是一个需要立即处理的安全问题。

### 8. [沙箱启动错误时仍以退出码 0 退出](https://github.com/QwenLM/qwen-code/issues/19272)
**评论数：** 4 | **优先级：** P2 | **类别：** CLI

沙箱设置在启动时失败时，Qwen Code 会打印错误信息但以退出码 0 退出。CI 任务和脚本根据退出码判断时会错误地认为成功，导致静默失败。

### 9. [CI 流水线速度优化追踪](https://github.com/QwenLM/qwen-code/issues/18998)
**评论数：** 8 | **优先级：** P2 | **范围：** CI/CD

PR 验证流水线优化追踪 Issue。当前 CI 耗时 45-50 分钟，目标是通过测试套件重构、构建缓存和工作流触发器优化实现显著缩减。

### 10. [session/cd 错误拒绝合法的 `..` 前缀目录](https://github.com/QwenLM/qwen-code/issues/19588)
**评论数：** 3 | **优先级：** P3 | **类别：** CLI

容器化检查使用 `rel.startsWith('..')` 检测越界尝试，导致合法工作区目录（以 `..` 开头，例如 `..config`）被误拒。这是一个影响路径处理的 fail-closed 缺陷。

---

## 关键 PR 进展

### 1. [perf(core): 使用 SIMD 加速冷启动会话制品扫描](https://github.com/QwenLM/qwen-code/pull/19612)
**作者：** wenshao | **状态：** OPEN

用单次遍历、符合 RFC 8259/RFC 3629 的 SIMD 流式验证器替换通用多遍行解析器。显著减少冷启动会话制品库扫描期间的每次记录堆分配。

### 2. [feat(hooks): 通过 "if" 规则实现工具调用的条件执行](https://github.com/QwenLM/qwen-code/pull/19642)
**作者：** qqqys | **状态：** OPEN

Command、HTTP 和 prompt hooks 现在可以指定 `if` 字段，包含权限规则（例如 `"Bash(rm *)"` 或 `"Edit(src/**)"`）。Hooks 仅在匹配的工具调用上执行，涵盖 PreToolUse、PostToolUse、PostToolUseFailure、PermissionRequest 和 PermissionDenied 事件。

### 3. [perf(serve): 高频轮询端点的缓存和异步读取](https://github.com/QwenLM/qwen-code/pull/19609)
**作者：** wenshao | **状态：** OPEN

在三个高频 daemon 层面添加指纹验证缓存、单飞请求合并和非阻塞异步文件读取：git ignore 批量查询、工作目录验证和会话目录轮询。

### 4. [perf(core,serve): 通过原生投影流式传输大型会话导出](https://github.com/QwenLM/qwen-code/pull/19624)
**作者：** wenshao | **状态：** OPEN (in-review)

引入流式原生投影通道和分块 HTTP 传输，用于 HTML、Markdown、JSON 和 JSONL 格式的大型会话导出。JavaScript 流水线仍是格式化的权威路径；原生通道负责传输。

### 5. [perf(core,serve): 增量追加索引和紧凑投影](https://github.com/QwenLM/qwen-code/pull/19617)
**作者：** wenshao | **状态：** OPEN

添加紧凑持久化全索引存储、增长转录本的跨进程前缀并行验证，以及轻量级追加式 turn/hook 投影。活跃会话不再需要同步重建或解析数十兆字节内容。

### 6. [fix(core): 累积流式增量规范化改为可选](https://github.com/QwenLM/qwen-code/pull/19589)
**作者：** four1er | **状态：** OPEN

OpenAI 兼容 provider 的流式文本不再被启发式归类为累积快照。`cumulativeStreamingDeltas` 选项现在仅对 DashScope 兼容 provider 默认启用，修复了静默文本丢失缺陷。

### 7. [fix(web-shell): 清除/切换时中止 SSE 流，页面隐藏时释放](https://github.com/QwenLM/qwen-code/pull/19535)
**作者：** wenshao | **状态：** OPEN

修补三个 SSE 清理漏洞：清除导航、切换会话和浏览器 pagehide 事件现在都能正确释放事件流，避免连接泄漏直到 daemon 流限制被触发。

### 8. [chore(release): 停止在 npm tarball 中附带导出渲染器](https://github.com/QwenLM/qwen-code/pull/19568)
**作者：** yiliang114 | **状态：** OPEN

移除 npm 中冗余的导出会话转录渲染器脚本和样式表副本。资源仍上传到内容寻址的阿里云 OSS URL 用于 CDN 分发；仅移除冗余的 tarball 副本。

### 9. [perf(cli): 消除测试设置中的过度 UI/DOM 和临时目录开销](https://github.com/QwenLM/qwen-code/pull/19645)
**作者：** yiliang114 | **状态：** OPEN

消除 CLI Vitest 测试夹具中每个文件和每个测试的四项设置开销：语法高亮语法预热、DOM 初始化、临时目录创建和用例特定配置——而不削弱测试隔离。

### 10. [fix(mcp): 从通配符排除中豁免 channel_loop](https://github.com/QwenLM/qwen-code/pull/19510)
**作者：** whosedream | **状态：** OPEN

MCP 排除列表中的通配符条目（例如 `*` 或 `channel_*`）不再禁用内置的 `channel_loop` server。对 `channel_loop` 的显式精确排除仍然有效，保持内部 MCP 功能正常。

---

## 功能需求趋势

### Provider 集成扩展
- **Oracle Cloud Infrastructure (OCI) Generative AI**（[#16332](https://github.com/QwenLM/qwen-code/issues/16332)）—— 社区贡献者提议添加 OCI 的 Tier 1 provider 预设，在起草实现前请求维护者认可
- **Google/Gemini 个人订阅登录**（[#18890](https://github.com/QwenLM/qwen-code/issues/18890)）—— P2 需求，支持直接 OAuth/Gemini Code Assist 登录，无需 API key 或 Vertex AI 配置

### Hook 系统增强
- 通过 `if` 规则实现条件 hook 执行（[#19642](https://github.com/QwenLM/qwen-code/pull/19642)）—— 已实现，正在 review
- `.qwen/extensions` 中的工作区级扩展安装（[#18339](https://github.com/QwenLM/qwen-code/issues/18339)）—— 与 skills 安装模式对齐

### Web Shell 与 UI 改进
- 消息转录本间距和排版优化（[#19657](https://github.com/QwenLM/qwen-code/pull/19657)）—— 视觉一致性改进 PR 活跃推进中
- GitHub/GitLab/Aone 集成的注意力信号（[#19065](https://github.com/QwenLM/qwen-code/issues/19065)）—— PR #18887 的后续工作
- OpenTUI 剪贴板和右键粘贴（[#16799](https://github.com/QwenLM/qwen-code/pull/16799)）—— 终端 UI 的原生鼠标交互支持

### CI/CD 优化
- 流水线优化追踪 Issue，目标将 45-50 分钟 CI 时间缩短（[#18998](https://github.com/QwenLM/qwen-code/issues/18998)）—— 测试套件结构、构建缓存和工作流触发器协调推进中

---

## 开发者痛点

### CI 流水线不稳定
多条 Issue 累积 100-250+ 条评论，表明 CI 失败严重影响了开发者生产力。Managed Agent 门控和 E2E 测试套件不可预测地失败，部分失败缺少测试用例标识导致调试复杂化。流水线优化追踪 Issue（[#18998](https://github.com/QwenLM/qwen-code/issues/18998)）已承认 45-50 分钟的耗时是一个阻塞点。

### 会话管理意外行为
- **会话恢复时从头重建索引**（[#19309](https://github.com/QwenLM/qwen-code/issues/19309)，已关闭）—— 反复造成性能痛苦，直到问题被修复
- **Hosted 会话批量重新打开失败**（[#19580](https://github.com/QwenLM/qwen-code/issues/19580)）—— 并发负载下挂起/恢复握手机制中的竞态条件
- **游离子会话泄漏后台 shell**（[#19252](https://github.com/QwenLM/qwen-code/issues/19252)）—— 空闲回收器/活跃工作保持死锁

### MCP 配置摩擦
- **审批门控绕过**（[#19414](https://github.com/QwenLM/qwen-code/issues/19414)）—— 对安全敏感的开发者担忧子 agent 定义的 MCP server 绕过控制
- **通配符排除禁用内置 server**（[#19510](https://github.com/QwenLM/qwen-code/pull/19510)）—— 修复正在 review，但该模式表明 MCP 配置设计存在困惑
- **mcp add 对未知参数静默写入空命令**（[#19273](https://github.com/QwenLM/qwen-code/issues/19273)）—— CLI 参数解析对未知 flag 静默失败

### 流式传输与 API 兼容性
OpenAI 兼容流式传输缺陷（[#19435](https://github.com/QwenLM/qwen-code/issues/19435)）导致文本静默丢失，已被多位开发者复现。这削弱了对流式传输管线的信任，突显了 provider 兼容性测试的空白。

### 沙箱与 CLI 可靠性
- **启动失败时退出码仍为 0**（[#19272](https://github.com/QwenLM/qwen-code/issues/19272)）—— 脚本和 CI 任务将失败误判为成功
- **Arch Linux 打包冲突**（[#18601](https://github.com/QwenLM/qwen-code/issues/18601)）—— Node.js 版本锁定给 Arch 用户带来摩擦

### 路径处理边界情况
- `session/cd` 错误拒绝合法的 `..` 前缀目录（[#19588](https://github.com/QwenLM/qwen-code/issues/19588)）
- 分页 read_file 将头部信息混入内容（[#19494](https://github.com/QwenLM/qwen-code/issues/19494)）

---

*周报完。数据来源于 2026-12-09 的 GitHub 活动。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*