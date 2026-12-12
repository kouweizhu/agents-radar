# OpenClaw 生态日报 2026-12-12

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-12 11:57 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me follow the rules:
1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate section by section:

**1. Today's Overview** - Overview of today's activity
**2. Releases** - Release information
**3. Project Progress** - Merged PRs and ongoing work
**4. Community Hot Topics** - Most active discussions
**5. Bugs & Stability** - Critical and high-severity bugs
**6. Feature Requests & Roadmap Signals** - Feature requests
**7. User Feedback Summary** - Pain points and positive signals
**8. Backlog Watch** - Long-unanswered issues

Let me translate carefully with proper technical Chinese terminology.
</think>


# OpenClaw 项目动态 — 2026-12-12

---

## 1. 今日概览

OpenClaw 展现出极高的开发活跃度，过去 24 小时内有 500 个 Issue 和 500 个 PR 处于更新状态，表明项目迭代速度极快。共发布三个版本（v2026.12.9、v2026.12.10、v2026.12.12-beta.1），最新测试版引入了 Notion 学习能力和 Google AI Ultra 集成。社区合并/关闭了 174 个 PR，326 个仍处于开放状态。稳定性问题持续存在——多个 P0/P1 级问题涉及内存泄漏、崩溃循环以及 Windows 和 macOS 平台特有的回归问题，受影响用户数以百计。

---

## 2. 版本发布

### v2026.12.12-beta.1（最新测试版）
**亮点：**
- **Notion 知识学习：** 全新的"从 Notion 学习"Scribe 使知识系统能够从 Notion 页面中获取知识（[#214877](https://github.com/openclaw/openclaw/issues/214877)，相关 #206845）。感谢 @gisk0、@jalehman、@chapati23。
- **Google AI Ultra 集成：** Gemini 网页搜索现已面向 Google AI Ultra 订阅用户开放，无需单独配置 API Key。

### v2026.12.10
**亮点：**
- **GPT-6.3 Astra 支持：** 捆绑的 Codex 运行时现已支持识别 GPT-6.3 Astra，消除了"需要更新版 Codex"的报错（[#218618](https://github.com/openclaw/openclaw/issues/218618)）。感谢 @VictorSesma 和 @daniel-lxs。
- **扩展推理能力：** GPT-6.3 Astra 现可在工具调用间维持推理连贯性。

### v2026.12.9
- **历史版本**，包含 2,752 次提交、1,745 个 Pull Request、201 位贡献者。
- 完整发布说明详见文档。

---

## 3. 项目进展

### 已合并/关闭的 PR（过去 24 小时共 174 个）

**已落地的关键修复：**

| PR | 描述 | 影响范围 |
|----|------|----------|
| [#219216](https://github.com/openclaw/openclaw/pull/219216) | 在 Gateway 重启时保留 Swarm 结构化结果 | 会话状态 |
| [#219187](https://github.com/openclaw/openclaw/pull/219187) | 支持从粘贴的文本卡片启动目标 | 用户体验 |

**进行中的重要贡献（开放状态且有维护者关注）：**

| PR | 描述 | 风险等级 |
|----|------|----------|
| [#218875](https://github.com/openclaw/openclaw/pull/218875) | 在长 PostgreSQL 对话中保存子 Agent 结果而不崩溃 | 会话状态 |
| [#219258](https://github.com/openclaw/openclaw/pull/219258) | 在保存聊天附件时保持 Gateway 响应 | 崩溃循环 |
| [#219042](https://github.com/openclaw/openclaw/pull/219042) | 将经典 ACP 权限请求路由至审批代理 | 安全性、兼容性 |
| [#217712](https://github.com/openclaw/openclaw/pull/217712) | 为 WhatsApp 延迟跟进保留已准入的群上下文 | 会话状态 |
| [#218504](https://github.com/openclaw/openclaw/pull/218504) | 客户端提供会话密钥时保持 ACP 对话活跃 | 会话状态 |
| [#218452](https://github.com/openclaw/openclaw/pull/218452) | 允许选中的 Worker 保留请求者允许列表之外的工具 | 安全性、会话状态 |
| [#215381](https://github.com/openclaw/openclaw/pull/215381) | 从 OpenClaw 发行版中移除 Dreaming | 其他（重构） |

---

## 4. 社区热点话题

### 评论最多的 Issue（按评论数排序）

**#160959** — Gateway 在捕获大型外部插件时阻塞数分钟（92 条评论）
- **严重程度：** P0，diamond lobster
- **摘要：** 自 2026.9.6 上线插件生成捕获功能以来，包含大量外部/工作区插件的 Gateway 在启动时以及运行时发布事件时会阻塞事件循环数分钟之久。
- **URL：** https://github.com/openclaw/openclaw/issues/160959
- **信号：** 性能回归，影响所有依赖插件的用户

**#91588** — 关键 Gateway 内存泄漏（43 条评论）
- **严重程度：** P0，silver shellfish
- **摘要：** 内存占用在 2-3 天内从 350MB 飙升至 15.5GB，导致反复 OOM 崩溃和 `launchd-handoff` 重启循环。
- **URL：** https://github.com/openclaw/openclaw/issues/91588
- **信号：** 长时间运行的 Gateway 实例会变得不稳定

**#159662** — prepared-model-catalog.worker.js 无界内存泄漏（31 条评论）
- **严重程度：** P2，silver shellfish
- **摘要：** Worker 线程以独立于负载、提供商或插件配置的方式泄漏约 4-5 GB/小时。
- **URL：** https://github.com/openclaw/openclaw/issues/159662
- **信号：** 全平台资源耗尽问题

**#78308** — MCP 工具调用的通道式审批（20 条评论）
- **功能请求**
- **摘要：** 将 `/approve <id>` 审批流程扩展至 MCP 服务器，对变更操作进行统一的授权信封处理。
- **URL：** https://github.com/openclaw/openclaw/issues/78308
- **信号：** 安全意识较强的运营商希望对 MCP 工具进行治理

**#210901**（已关闭） — 非所有者轮次记录的策划内存被标记为不受信任（9 条评论）
- **摘要：** 定时任务和非所有者主体无法写入可信的 MEMORY.md/USER.md。
- **URL：** https://github.com/openclaw/openclaw/issues/210901
- **信号：** 多用户和自动化场景受阻

---

## 5. Bug 与稳定性

### P0 — 严重（崩溃循环 / 数据丢失）

| Issue | 标题 | 平台 | 修复 PR？ |
|-------|------|------|-----------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | 插件捕获时 Gateway 阻塞数分钟（2026.9.6 回归） | 全平台 | 无 |
| [#91588](https://github.com/openclaw/openclaw/issues/91588) | 内存泄漏：350MB → 15.5GB，OOM 崩溃 | 全平台 | 无 |

### P1 — 高（崩溃循环 / 会话状态 / 安全性）

| Issue | 标题 | 平台 | 修复 PR？ |
|-------|------|------|-----------|
| [#187900](https://github.com/openclaw/openclaw/issues/187900) | `doctor` 在 Linux 启动时无限挂起 | Linux | 无 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | `npm update` 使 Gateway 在激活阶段停止约 19 分钟 | Ubuntu | 无 |
| [#155563](https://github.com/openclaw/openclaw/issues/155563) | Agent 轮次结束后 Service-child 中继/锚点未释放 | 全平台 | 无 |
| [#196512](https://github.com/openclaw/openclaw/issues/196512) | Matrix 重载/停止后 E2EE 加密存储被拒绝 | 全平台 | 无 |
| [#182476](https://github.com/openclaw/openclaw/issues/182476) | Windows 更新修复失败（OPENCLAW_STATE_LEASE_LOST） | Windows | 无 |
| [#144809](https://github.com/openclaw/openclaw/issues/144809) | claude-cli 长轮次丢失整个生成的回复 | Ubuntu, macOS | 无 |
| [#181120](https://github.com/openclaw/openclaw/issues/181120) | macOS Gateway 因主线程阻塞停止响应 | macOS | 无 |
| [#166894](https://github.com/openclaw/openclaw/issues/166894) | Windows 多 Agent 场景下 Gateway 重启挂起 30+ 分钟 | Windows | 无 |
| [#157255](https://github.com/openclaw/openclaw/issues/157255) | 泳道超时后轮次声明未释放（90+ 分钟楔形卡死） | 全平台 | 无 |
| [#211784](https://github.com/openclaw/openclaw/issues/211784) | 冷启动转录选择每轮耗时 5-130 秒（仅 SQL） | 全平台 | 无 |
| [#209705](https://github.com/openclaw/openclaw/issues/209705) | 更新至 2026.11.12 在 Windows 上超时（超出 60 分钟预算） | Windows | 无 |
| [#132303](https://github.com/openclaw/openclaw/issues/132303) | claude-cli 后端未强制执行 `tools.deny`（安全性） | 全平台 | 无 |
| [#133296](https://github.com/openclaw/openclaw/issues/133296) | Secrets 应用路由将共享 auth-profile 引用应用到 Agent store | 全平台 | 无 |

### 平台专属问题

**Windows：** 4 个严重问题——更新修复失败、重启挂起、插件捕获缓慢
**macOS：** 2 个问题——MessagePort 阻塞、重装后 Git 版本不匹配
**Linux：** 1 个问题——doctor 命令挂起、SQLite 写事务持有

---

## 6. 功能请求与路线图信号

### 高互动功能请求

**#78308** — MCP 工具调用的通道式审批
- 用户希望对 MCP 变更操作（邮件写入、密码库写入等）实现统一的授权信封
- 20 条评论，安全性标签
- URL: https://github.com/openclaw/openclaw/issues/78308

**#209231** — Multi-PR 行为从未被文档化
- PR Review 和 Docs Agent 各执一词，行为漂移未被记录
- 11 条评论，P3
- URL: https://github.com/openclaw/openclaw/issues/209231

**#212013** — Gateway 通知路由设置
- 将维护 Agent 与默认流量所有者分离
- 6 条评论
- URL: https://github.com/openclaw/openclaw/issues/212013

**#209747**（已关闭） — 每个 MCP 服务器的污染控制
- 允许运营商将自运行服务器标记为不产生污染
- URL: https://github.com/openclaw/openclaw/issues/209747

### 预测的下一版本候选

基于 PR 就绪状态和社区需求：
1. **ACP 权限路由**（[#219042](https://github.com/openclaw/openclaw/pull/219042)）— 安全性改进，已就绪待审核
2. **Worker 工具允许列表扩展**（[#218452](https://github.com/openclaw/openclaw/pull/218452)）— 启用协调者/Worker 委托模式
3. **PostgreSQL 子 Agent 崩溃修复**（[#218875](https://github.com/openclaw/openclaw/pull/218875)）— 重度用户稳定性关键
4. **卡顿/慢速聊天实时诊断**（[#218595](https://github.com/openclaw/openclaw/pull/218595)）— 运维可见性提升

---

## 7. 用户反馈摘要

### 持续痛点

**内存与资源耗尽：**
用户报告 Gateway 在正常使用 2-3 天后因内存泄漏变得不可用（[#91588](https://github.com/openclaw/openclaw/issues/91588)、[#159662](https://github.com/openclaw/openclaw/issues/159662)）。重度插件用户遭遇数分钟级别的启动阻塞（[#160959](https://github.com/openclaw/openclaw/issues/160959)）。

**平台稳定性：**
Windows 用户面临更新超时、修复失败和重启挂起。Linux 用户报告 `doctor` 命令挂起。macOS 用户遭遇 Gateway 无响应和重装后 Git 状态不匹配。

**多 Agent 与自动化挑战：**
- 定时 cron 任务无法执行 exec 调用（[#162196](https://github.com/openclaw/openclaw/issues/162196)）
- 非所有者主体无法写入可信的策划内存（[#210901](https://github.com/openclaw/openclaw/issues/210901)）
- SQLite store 上限 64 个导致约 64+ Agent 的 Gateway 崩溃（[#162497](https://github.com/openclaw/openclaw/issues/162497)）

**安全隐患：**
- claude-cli 后端静默忽略 `tools.deny`（[#132303](https://github.com/openclaw/openclaw/issues/132303)）
- Secrets 应用路由将共享配置文件应用到错误 store（[#133296](https://github.com/openclaw/openclaw/issues/133296)）
- Mattermost 斜杠命令暴露可复用令牌（CVSS 7.6/8.6）（[#65624](https://github.com/openclaw/openclaw/issues/65624)）

### 积极信号

用户正在积极贡献修复（尤其 @daniel-lxs 今天提交了 6+ 个 PR），Notion 集成收到热烈响应，而知识系统重构（移除 Dreaming）解决了已知效率问题。

---

## 8. 待办事项监控

### 长期未响应的严重问题

| Issue | 时长 | 评论数 | 状态 | URL |
|-------|------|--------|------|-----|
| #91588 内存泄漏 | 约 6 个月 | 43 | 无修复 PR | [链接](https://github.com/openclaw/openclaw/issues/91588) |
| #160959 插件捕获回归 | 约 3 个月 | 92 | 无修复 PR | [链接](https://github.com/openclaw/openclaw/issues/160959) |
| #159662 Worker 内存泄漏 | 约 2.5 个月 | 31 | 无修复 PR | [链接](https://github.com/openclaw/openclaw/issues/159662) |
| #65624 Mattermost 令牌泄露 | 约 8 个月 | 9 | 安全审核待处理 | [链接](https://github.com/openclaw/openclaw/issues/65624) |
| #46786 tools.elevated 破坏 exec 路由 | 约 9 个月 | 9 | 安全审核待处理 | [链接](https://github.com/openclaw/openclaw/issues/46786) |
| #162636 关机永不完成 | 约 2.5 个月 | 7 | 陈旧，无修复 PR | [链接](https://github.com/openclaw/openclaw/issues/162636) |

### 需要产品决策的问题

| Issue | 摘要 | URL |
|-------|------|-----|
| #78308 | MCP 工具审批信封 | [链接](https://github.com/openclaw/openclaw/issues/78308) |
| #209747 | MCP 服务器污染控制（已关闭，实现待定） | [链接](https://github.com/openclaw/openclaw/issues/209747) |
| #210901 | 非所有者轮次的可信内存（已关闭，实现待定） | [链接](https://github.com/openclaw/openclaw/issues/210901) |

---

*本动态基于 2026-12-12 的 OpenClaw GitHub 数据生成。所有 Issue/PR 链接均指向 https://github.com/openclaw/openclaw。*

---

## 横向生态对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the content while keeping all the formatting, tables, code blocks, URLs, project names, issue numbers, etc. intact.

Let me translate this carefully, maintaining the technical register of a Chinese developer newsletter.

Let me go through section by section:

**Title**: Cross-Project Ecosystem Comparison Report — 2026-12-12
跨项目生态系统对比报告 — 2026-12-12

Let me translate this carefully now, section by section.

---

## 1. Ecosystem Overview
生态概览

The content talks about the personal AI assistant and agent open-source ecosystem experiencing vigorous, multi-vector growth. Projects are diverging in architectural focus while converging on shared infrastructure needs: reliable memory consolidation, multi-provider model routing, credential security, and platform adapter resilience. OpenClaw operates at the ecosystem's leading edge by volume, shipping new releases within hours of changes, while Hermes Agent invests in UI/UX maturity and ZeroClaw pursues architectural depth through the V5 model registry. QwenPaw demonstrates disciplined, targeted iteration with strong first-time contributor engagement. IronClaw shows no recent activity, raising questions about its maintenance status. Across all active projects, community feedback signals that silent failures, memory leaks, and credential exposure are the dominant pain points—reflecting a user base rapidly deploying these tools into production environments.

The ecosystem for personal AI assistants and agent frameworks is experiencing robust, multi-dimensional growth. Projects are diverging in their architectural approaches while converging on shared infrastructure requirements: reliable memory consolidation, multi-provider model routing, credential security, and platform adapter resilience. OpenClaw leads the ecosystem in activity volume, pushing new releases within hours of changes, while Hermes Agent focuses on UI/UX maturity and ZeroClaw pursues architectural depth through the V5 model registry. QwenPaw demonstrates disciplined, targeted iteration with strong engagement from first-time contributors. IronClaw shows no recent activity, raising questions about its maintenance status. Across all active projects, community feedback indicates that silent failures, memory leaks, and credential exposure are the dominant pain points—reflecting a user base rapidly deploying these tools into production environments.

---

## 2. Activity Comparison
活动对比

The table shows activity metrics across projects. OpenClaw leads significantly with 500 issues and 500 PRs updated in 24 hours, 3 releases, and the highest community engagement with 10+ high-comment issues, earning a "Rapid Iteration" health tier. Hermes Agent shows moderate activity with 50 issues and 50 PRs updated, 1 canary release, and active community tracking through the desktop redesign tracker, categorized as "Active Polish." ZeroClaw follows with 29 issues and 50 PRs updated, no recent releases, strong RFC and ADR processes, also "Active Polish." QwenPaw shows minimal activity with 11 issues and 10 PRs updated, no releases, and growing engagement with 3-comment maximums, classified as "Growing." IronClaw appears dormant with zero activity across all metrics.

OpenClaw's activity volume is roughly 10× that of the next most active project, suggesting either a much larger community or automated bot activity inflating the numbers—both explanations seem plausible and warrant closer verification. ZeroClaw maintains the highest PR-to-issue proportionality at 1.7:1, indicating a development model driven by pull requests rather than issues. QwenPaw's complete lack of merged PRs today points to a review bottleneck rather than development stagnation—10 PRs were submitted but none progressed through the review cycle.

OpenClaw demonstrates clear advantages across multiple dimensions: it releases three times faster than the next most active project, covers significantly more platforms including WhatsApp, Slack, Matrix, Mattermost, iOS, Android, and web interfaces, shows substantially higher community engagement with a 92-comment thread versus single digits for competitors, and maintains a broader feature scope spanning gateway, MCP, multi-agent, memory, voice, and plugin capabilities.

OpenClaw's gateway-centric architecture emphasizes horizontal scalability and multi-channel message routing for operators managing hundreds of concurrent agents across platforms. Hermes Agent takes a desktop-first approach, treating the daemon as a backend to a rich client for developer experience. ZeroClaw prioritizes the daemon itself with optional web interface, focusing on programmatic access and architectural decisions tracked in ADRs. QwenPaw's API-first design targets developers building custom interfaces rather than end-users. The project comparison table shows OpenClaw dominates in release velocity and platform breadth, while other projects like Hermes Agent focus on desktop UX, ZeroClaw emphasizes security and architecture, and QwenPaw prioritizes CLI and developer tools.

OpenClaw's 500 daily issues and pull requests suggest a community roughly ten times larger than Hermes Agent or ZeroClaw at 50 daily contributions, with QwenPaw's 11 daily issues indicating a smaller but engaged group. The table examining shared technical focus areas across projects reveals critical gaps—particularly around memory consolidation, where OpenClaw, Hermes Agent, and ZeroClaw all report significant issues with memory leaks, background subagent handling, and embedder failures. The critical bugs being resolved across all projects—message delivery retry storms, workspace startup failures, credential redaction, PIN masking, and silent MCP error masking—reveal a shared need for hardened reliability and security measures. These patterns suggest the entire ecosystem is converging on the same fundamental challenges around data integrity and system stability.

The platform adapter resilience section shows the same failure modes repeating across different messaging platforms. Both OpenClaw and Hermes Agent are struggling with identical reconciliation problems—adapters being replaced mid-replacement, missing thread replies, and approval workflows for tool calls. The fact that these issues span Telegram, Slack, WhatsApp, and Matrix indicates a systemic problem rather than platform-specific bugs.

The live model switching section demonstrates that all projects recognize the provider abstraction layer as a critical bottleneck, with ZeroClaw already implementing the architectural solution through its V5 model registry that separates connection management from model selection, while Hermes Agent and OpenClaw are actively working on similar approaches.

Looking at the four projects across their core paradigms, architectural strengths and weaknesses, and target user profiles reveals distinct positioning strategies. OpenClaw functions as a gateway-centric hub optimized for multi-channel horizontal scaling despite regression risks, while Hermes Agent prioritizes desktop UX as a competitive differentiator at the cost of slower core development. ZeroClaw leverages ADR-driven design for architectural rigor but trades feature velocity for security hardening, whereas QwenPaw takes an API-first approach that's extensible but demands integration work from users.

The tier analysis shows OpenClaw operating at startup velocity with multiple daily releases and hundreds of issues/PRs, though this pace comes with regression risk—multiple P0 bugs remain unresolved despite months of discussion, suggesting the team prioritizes new features over stability. Hermes Agent and ZeroClaw sit in an active polish phase, consolidating major features and triaging regressions with healthier PR-to-issue ratios. Hermes Agent maintains an actively tracked desktop redesign with 13 comments showing community investment in UX quality, while ZeroClaw's ADR process and security-focused PR queue signal architectural maturity. QwenPaw demonstrates healthy contributor growth with 10 PRs submitted today, indicating a review bottleneck rather than quality problems—the project is attracting new contributors but faces a queue backlog.

IronClaw shows zero activity, likely archived or heavily automated, making health assessment impossible with available data. Looking at maturity signals across projects, OpenClaw has semantic versioning and multiple release channels but shows long-unanswered critical issues. Hermes Agent implements semantic versioning and regression tracking. ZeroClaw demonstrates the most comprehensive maturity with semantic versioning, full ADR/RFC process, RUSTSEC security advisories, and multiple release channels. QwenPaw maintains semantic versioning but lacks ADR/RFC process or security advisory tracking. These patterns reveal that silent failures represent the ecosystem's primary UX killer, appearing in issues like OpenClaw's SOP loading failures, ZeroClaw's config migration dropping settings, and QwenPaw's MCP error handling problems.

Every project has experienced silent failure scenarios, and users tolerate noisy errors far better than systems that fail without warning—recommending explicit initialization and component loading signals throughout. Platform adapter reliability emerges as the ecosystem's largest unresolved challenge, with identical failure patterns recurring across Telegram, Slack, WhatsApp, and Matrix adapters in both OpenClaw and Hermes Agent, including adapter retirement mid-reconcile, teardown timeouts, and hot reload inconsistencies. A shared platform adapter testing framework would provide immediate value across the entire ecosystem. Memory consolidation represents an architecturally unsolved problem, as challenges around consolidation timing, injection correctness, and embedder dependencies are universal concerns.

The V5 model registry pattern shows promise as ZeroClaw's approach—decoupling connections from models and enabling multi-agent configurations—directly addresses pain points expressed in OpenClaw and will likely propagate to Hermes Agent and QwenPaw as their multi-model use cases mature. Security hardening is accelerating universally, with current PR queues showing investment in credential redaction, tools.deny enforcement, PIN masking, and MCP error transparency across projects, reflecting a user base transitioning from experimentation to production deployment where credential exposure creates regulatory and operational risk. Desktop UI investment signals a maturing user base as Hermes Agent's redesign and OpenClaw's sidebar/Gateway UI improvements indicate that developer-facing experience is becoming a competitive differentiator.

Projects lacking desktop clients like ZeroClaw's WebUI-only and QwenPaw's API-first approach may need to invest in richer interfaces to capture broader adoption. IPv6 readiness is emerging as a leading indicator of enterprise deployment, with QwenPaw's PR addressing network edge cases like bracket IPv6 hosts and empty ID handling, signaling production deployments on modern network infrastructure.

The cross-project analysis synthesizes GitHub activity from December 12, 2026, examining OpenClaw, Hermes Agent, IronClaw, QwenPaw, and ZeroClaw to provide actionable intelligence for AI agent developers and decision-makers.
</think>


# 跨项目生态系统对比报告 — 2026-12-12

---

## 1. 生态概览

个人 AI 助手和 Agent 开源生态系统正经历强劲的多维度增长。各项目在架构方向上逐渐分化，却在共享基础设施需求上趋于收敛：可靠的记忆层整合、多提供商模型路由、凭证安全以及平台适配器的稳定性。OpenClaw 以体量位居生态前沿，在变更后数小时内即可发布新版本；Hermes Agent 专注于 UI/UX 成熟度；ZeroClaw 通过 V5 模型注册表追求架构深度；QwenPaw 则以严谨、有针对性的迭代方式展现出强劲的首次贡献者参与度。IronClaw 近期无任何活动，其维护状态令人存疑。在所有活跃项目中，社区反馈一致指向三大痛点——**静默失败、内存泄漏和凭证泄露**——这反映出用户群正在快速将这些工具部署到生产环境。

---

## 2. 活动量对比

| 项目 | Issues 更新（24h） | PRs 更新（24h） | Open → Merged 拆分 | 发布版本（24h） | 社区信号 | 健康度层级 |
|---------|---------------------|---------------------|------------------------|---------------------|------------------|-------------|
| **OpenClaw** | 500 | 500 | 326 open / 174 merged | 3（v2026.12.9, .10, .12-beta.1） | 10+ 个高评论量 issue | 🚀 快速迭代 |
| **Hermes Agent** | 50 | 50 | 47 open / 3 merged | 1（canary v1.0.2） | Desktop redesign tracker 活跃 | 🔄 活跃打磨 |
| **ZeroClaw** | 29 | 50 | ~47 open / 3 merged | 0 | V5 注册表迁移，安全修复中 | 🔄 活跃打磨 |
| **QwenPaw** | 11 | 10 | 10 open / 0 merged | 0 | 首次贡献者活跃 | 📈 成长期 |
| **IronClaw** | 0 | 0 | — | 0 | 无活动 | ⚠️ 静默期 |

**观察：**
- OpenClaw 的活动体量是**第二活跃项目的 10 倍**，说明其社区规模显著更大，也可能存在自动化 bot 填充数据的情况。两种可能性都存在，该比例值得进一步核实。
- ZeroClaw 的 **PR 与 Issue 比例达 1.7:1**， proportionality 最高，表明其开发模式以 PR 驱动而非 Issue 驱动。
- QwenPaw 今日 **0 个 PR 被合并**，说明存在 review 瓶颈而非贡献不积极——提交了 10 个 PR 但无一完成 review 周期。

---

## 3. OpenClaw 的定位

### 相对竞品的优势

| 维度 | OpenClaw | vs. Hermes | vs. ZeroClaw | vs. QwenPaw |
|-----------|----------|------------|--------------|-------------|
| **发布速度** | 3 releases/24h | 1 canary release | 0 releases | 0 releases |
| **平台覆盖广度** | WhatsApp, Slack, Matrix, Mattermost, iOS, Android, Web | Desktop-first, Telegram, Slack | WebUI, daemon CLI | CLI, WebSocket, Console |
| **社区参与度** | #160959 达 92 条评论 | Redesign tracker 13 条评论 | Memory tracker 15 条评论 | 最高 3 条评论 |
| **功能范围** | 全栈：gateway、MCP、multi-agent、memory、voice、plugins | Desktop UX、agent 压缩、voice | 安全加固、V5 注册表、SOPs | 聚焦：CLI、providers、session storage |
| **架构模式** | 以 Gateway 为中心的插件系统 | Desktop-daemon 分离 | Daemon-first 加 WebUI | API 驱动，Console 前端 |

### 技术路线差异

OpenClaw 的 **Gateway 中心架构** 优先考虑水平扩展和多通道消息路由，适合管理数百个跨消息平台并发 Agent 的运维人员。Hermes Agent 的 **Desktop-first 设计** 优先考虑交互式开发者体验，将 daemon 视为富客户端的后端。ZeroClaw 的 **Daemon-first 模型** 加 WebUI 将界面视为可选项，强调程序化访问和 ADR 追踪的架构决策。QwenPaw 的 **API-first 设计** 将自身定位为构建自定义前端的底层基础设施，而非面向终端用户的产品。

### 社区规模对比

OpenClaw 的活跃 issue/PR 体量（500/天）表明其活跃贡献者基础约为 **Hermes Agent（50/天）或 ZeroClaw（50/天）的 10 倍**。QwenPaw 的 11 issues/天代表一个规模较小但参与度极高的社区。IronClaw 无活动记录，说明它要么已归档、严重依赖自动化，要么实际上已停止维护。

---

## 4. 共享的技术关注领域

以下需求正在**多个项目同步出现**，表明生态系统正在共同走向成熟：

### 4.1 记忆层整合系统

| 项目 | 状态 | Issue |
|---------|--------|-------|
| OpenClaw | 多处内存泄漏（P0/P1 级） | #91588, #159662 |
| Hermes Agent | 压缩静默跳过，后台子 Agent 回复处理有误 | #168523, #168367 |
| ZeroClaw | 无 embedder 时按轮记忆注入失败 | #13267 |
| QwenPaw | 尚无直接的记忆系统；session storage 插件化进行中 | #9154 |

**启示：** 所有实现了记忆层的项目都在与同一个核心问题搏斗——整合正确性、注入时机和边界情况（无 embedder、消息过短、后台子 Agent）。这是一个**共享的工程挑战**，跨项目协作或共享库可能加速解决。

### 4.2 凭证安全与错误处理

| 项目 | 举措 | PR |
|---------|------------|-----|
| OpenClaw | claude-cli 后端未执行 `tools.deny` 限制 | #132303 |
| ZeroClaw | 从错误信息中清除 Telegram bot token、WeCom/DingTalk/webhook 密钥 | #13288, #13289 |
| ZeroClaw | Provider 请求中的 PIN 脱敏 | #13287 |
| QwenPaw | MCP 错误屏蔽导致 4xx 响应不可见 | #8875（已关闭） |

**启示：** 安全加固是**横切关注点**，出现在每个项目的活跃工作中。从日志和错误中清除凭证、执行权限边界这一模式是通用的。

### 4.3 平台适配器稳定性

| 项目 | 问题 | 通道 |
|---------|-------|-------|
| OpenClaw | 插件捕获期间 Gateway 阻塞（2026.9.6 回归） | 全通道 |
| Hermes Agent | 插件加载后的平台协调在构建替代者前就已停用现有适配器 | Telegram, Slack |
| Hermes Agent | 热协调会丢弃未提及的 thread 回复 | Slack |
| OpenClaw | MCP 工具调用的通道级审批 | MCP |

**启示：** 平台适配器（Slack、Telegram、WhatsApp、Matrix）是整个生态系统中最脆弱的组件。每个平台在错误、重连和热重载场景下都有独特的行为，需要**平台特定的回归测试套件**。

### 4.4 实时模型切换与 Provider 抽象

| 项目 | 举措 | PR |
|---------|------------|-----|
| ZeroClaw | V5 模型注册表迁移（将连接与模型解耦） | #13283 |
| ZeroClaw | 回合间切换 Agent 模型，无需重启 daemon | #13290 |
| Hermes Agent | Dashboard 分别展示各 GPU 状态 | #168674 |
| OpenClaw | GPT-6.3 Astra 捆绑版 Codex 识别 | 发布 v2026.12.10 |

**启示：** 模型 Provider 抽象层是**近通用的架构需求**。各项目正在收敛于：模型与 Provider 绑定、运行时切换、处理 Provider 特定的错误码（上下文溢出返回 400、设备认证失败返回 404 等）。

---

## 5. 差异化分析

### 架构哲学

| 项目 | 核心范式 | 优势 | 劣势 |
|---------|--------------|----------|----------|
| **OpenClaw** | Gateway-as-hub | 多通道、水平扩展 | 复杂度高、回归风险面大 |
| **Hermes Agent** | Desktop-centric | 开发者 UX、丰富的客户端 | 受限于桌面端，核心开发节奏较慢 |
| **ZeroClaw** | ADR-driven daemon | 架构严谨、安全性高 | 功能发布节奏慢，设计文档密度大 |
| **QwenPaw** | API-first | 可扩展性、可构建自定义前端 | 需要集成工作，无消费级 UI |

### 目标用户画像

| 项目 | 主要用户 | 次要用户 |
|---------|-------------|----------------|
| **OpenClaw** | 管理多 Agent 部署的高级运维人员 | 基于插件系统构建的开发者 |
| **Hermes Agent** | 日常使用桌面客户端的开发者 | 需要桌面共享/会话持久化的团队 |
| **ZeroClaw** | 注重安全的企业级运维人员 | 需要 ADR 追踪架构决策的团队 |
| **QwenPaw** | 构建自定义 AI 界面的开发者 | 拥有现有基础设施、只需 API 集成的团队 |

### 功能聚焦向量

| 关注领域 | OpenClaw | Hermes | ZeroClaw | QwenPaw |
|------------|:--------:|:------:|:--------:|:-------:|
| 多通道消息 | ●●●● | ●● | ● | — |
| Desktop/富客户端 | ●● | ●●●● | ●● | — |
| 安全加固 | ●● | ● | ●●●● | ●● |
| 记忆系统 | ●● | ●● | ●●● | ● |
| MCP/插件架构 | ●●●● | ●● | ●● | ● |
| CLI 开发者工具 | ●● | ●● | ●●● | ●●●● |
| 架构 ADR | — | — | ●●●● | — |

---

## 6. 社区活力与成熟度

### 活跃度层级

**第一梯队 — 快速迭代（OpenClaw）**
OpenClaw 正以**创业公司般的速度**运转：每日多个版本、数百个 issue/PR、以及在 issue 评论中深度进行架构辩论的社区。#160959 上 92 条评论的讨论充分说明了高强度的技术参与。然而，这种速度伴随着**回归风险**——多个 P0 bug（内存泄漏、Gateway 崩溃）虽已讨论数月仍未解决，暗示团队在优先推进新功能而非稳定性加固。

**第二梯队 — 活跃打磨（Hermes Agent, ZeroClaw）**
两个项目均处于**整合阶段**：发布主要功能（Desktop redesign、V5 模型注册表）并排查回归问题。Hermes Agent 的 Desktop redesign tracker（#163051）维护活跃，13 条评论表明社区对 UX 质量有投入。ZeroClaw 的 ADR 流程和安全导向的 PR 队列（凭证清除、字面参数传递）彰显架构成熟度。两个项目的 PR 与 issue 比值也更健康（每周期合并数多于新建数）。

**第三梯队 — 成长期（QwenPaw）**
QwenPaw 呈现**健康的贡献者增长**：今日提交了 10 个 PR，0 个合并，但首次贡献者（lumpen-mya、niceIrene、blackirlsama）参与积极。合并数为零说明存在 review 瓶颈而非质量问题——这些修复看起来都很直接。社区规模较小但在单个 issue 上活跃度高（最高 issue 有 3 条评论）。

**第四梯队 — 静默期（IronClaw）**
IronClaw **报告期内零活动**。可能意味着已归档项目、极少更新的项目，或完全依赖自动化的项目。数据不足，无法评估健康状况。

### 成熟度信号

| 信号 | OpenClaw | Hermes | ZeroClaw | QwenPaw |
|--------|:--------:|:------:|:--------:|:-------:|
| 语义化版本控制 | ✅ | ✅ | ✅ | ✅ |
| ADR/RFC 流程 | 部分 | — | ✅ 完整 | — |
| 安全公告追踪（RUSTSEC 等） | — | — | ✅ | — |
| 回归问题追踪维护 | ✅ | ✅ | — | — |
| 多发布通道（stable/canary） | ✅ | ✅ | — | — |
| 关键 issue 长期无人响应 | ⚠️ 存在 | — | — | — |

---

## 7. 趋势信号

以下模式从跨项目社区反馈中浮现，为 **AI Agent 开发者和决策者提供可操作的参考：**

### 7.1 静默失败是 UX 杀手之首
每个项目都至少有一个**静默失败**案例：OpenClaw 的 SOP 不加载（#9779）、ZeroClaw 的配置迁移丢失设置（#13292）、QwenPaw 的 MCP 客户端屏蔽错误（#8875）。用户能容忍嘈杂的错误，但对静默失败的系统的信任会快速流失。**建议：** 每个子系统都应发出明确的"初始化完成"或"组件已加载"信号。

### 7.2 平台适配器可靠性是生态系统最大的未解决问题
OpenClaw 和 Hermes Agent 中的 Telegram、Slack、WhatsApp、Matrix 适配器正在经历**完全相同的故障模式**：适配器在协调中途被停用、拆卸超时、热重载不一致。没有一个项目拥有全面的平台适配器测试套件。**建议：** 一个共享的平台适配器测试框架将使整个生态系统受益。

### 7.3 记忆整合在架构上尚未解决
记忆系统的挑战——整合时机、注入正确性、embedder 依赖、后台子 Agent 处理——在**四个活跃项目中普遍存在**。这不是项目特定的 bug，而是生态系统尚未稳定的**基本架构模式**。**建议：** 各项目应相互关注对方的方案；一个项目中的解决方案可能适用于其他项目。

### 7.4 V5 模型注册表模式将向外传播
ZeroClaw 的 V5 模型注册表（将连接与模型解耦、支持同端点的多 Agent）直接回应了 OpenClaw 中表达的痛点（多 Agent 配置、实时模型切换）。这种架构模式——Provider 凭证与模型选择分离绑定——很可能会在 Hermes Agent 和 QwenPaw 的多模型用例成熟后被采纳。

### 7.5 安全加固正在全生态加速
今天的 PR 队列显示**普遍在投资**安全清理：ZeroClaw 的凭证清除（#13288, #13289）、OpenClaw 的 tools.deny 执行（#132303）、ZeroClaw 的 PIN 脱敏（#13287）、QwenPaw 的 MCP 错误透明度（#8875）。这反映出用户群已从实验阶段过渡到生产部署，**凭证在日志中的泄露是监管和运营风险**。

### 7.6 Desktop UI 投入标志着用户群的成熟
Hermes Agent 的 Desktop redesign 和 OpenClaw 持续改进的侧边栏/Gateway UI 表明**面向开发者的 UX 已成为竞争差异化因素**。用户已不再满足于仅限终端的界面，而是期待消费级的桌面体验。缺少桌面客户端的项目（ZeroClaw 仅 WebUI、QwenPaw API-first）可能需要投资更丰富的前端界面以争取更广泛的用户群。

### 7.7 IPv6 准备度正在显现
QwenPaw 的 PR #9224（括号包裹 IPv6 主机）和 PR #9223（空 ID 处理）触及了**网络边缘情况**，标志着在 IPv6 网络上部署生产环境的信号。这是企业级采用的领先指标——运维人员正在现代网络基础设施上部署 Agent。

---

*跨项目分析基于 2026-12-12 的 GitHub 活动数据综合整理。项目：OpenClaw、Hermes Agent、IronClaw、QwenPaw、ZeroClaw。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Keep all Markdown structure intact
3. Keep URLs, issue/PR numbers, code, version tags, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no fences, no preamble, no explanation

Let me translate section by section:

## 1. Today's Overview
- "Hermes Agent maintained high activity on December 12, 2026" - "2026年12月12日，Hermes Agent 保持高活跃度"
- "with 50 issues and 50 PRs updated in the last 24 hours" - "过去24小时内更新了50个 Issue 和 50 个 PR"
- "The project shipped **canary release v1.0.2+canary.20261212T065149Z**" - "项目发布了 **canary release v1.0.2+canary.20261212T065149Z**"
- "accompanied by ongoing refinement of the recently merged desktop redesign (#152168)" - "同步推进着最近合入的桌面重设计 (#152168) 的优化工作"
- "The community submitted multiple regression reports tied to the redesign" - "社区提交了多个与重设计相关的回归报告"
- "while several P2 bugs across gateway, plugins, and compression subsystems were disclosed" - "同时披露了跨 gateway、插件和压缩子系统的多个 P2 级别 bug"
- "Four PRs reached closed/merged state" - "4 个 PR 进入 closed/merged 状态"
- "including a terminal watch-pattern fix and documentation updates" - "包括一个终端 watch-pattern 修复和文档更新"
- "indicating continued progress on stabilization" - "表明稳定化工作持续推进"


## 2. Releases
- "Release Date" - "发布日期"
- "Tag" - "标签"
- "This canary build advances the Hermes Desktop release train" - "此 canary 构建推进了 Hermes Desktop 的发布流程"
- "No explicit changelog excerpt was provided in the release notes" - "发布说明中未提供明确的更新日志摘要"
- "users are advised to consult the releases page for detailed diffs" - "建议用户查阅 releases 页面获取详细变更"
- "Downloads available for" - "提供以下平台的下载"

## 3. Project Progress
- "Merged / Closed PRs" - "已合入/已关闭的 PR"
- "Open PRs Advancing Today" - "今日推进中的开放 PR"
- "Key merged fix" - "关键合入修复"
- "resolves a terminal notification bug where..." - "修复了终端通知 bug，当..."
- "could miss phrases arriving split across two reads" - "可能漏掉分两次到达的短语"
- "The `_check_watch_patterns` scanner now handles multi-read spans correctly" - "`_check_watch_patterns` 扫描器现在能正确处理多次读取的片段"

## 4. Community Hot Topics
- "Most Active Issues (by comment count)" - "最活跃的 Issue（按评论数排序）"
- "Underlying Community Needs" - "社区潜在需求"
- "Desktop UX parity" - "桌面端 UX 一致性"
- "Users expect the redesigned interface to match or exceed the classic shell's functionality" - "用户期望重新设计的界面能匹配或超越经典 shell 的功能"
- "Multiple regression reports indicate that the redesign introduced UI gaps" - "多个回归报告表明重设计引入了 UI 缺口"
- "Cross-platform reliability" - "跨平台可靠性"
- "Platform adapter issues are surfacing around hot reconcile scenarios" - "平台适配器问题在热重协调场景中浮现"
- "indicating that dynamic platform reconfiguration needs hardening" - "表明动态平台重配置需要加固"
- "Configurability" - "可配置性"
- "Feature requests signal demand for more user control" - "功能请求表明对更多用户控制的需求"

## 5. Bugs & Stability
- "High-Priority (P1/P2) Bugs Reported Today" - "今日报告的高优先级 (P1/P2) Bug"
- "Notable Desktop Redesign Regressions" - "值得关注的桌面重设计回归问题"
- "Resolved Today" - "今日已解决"
- "Stability Assessment" - "稳定性评估"
- "The desktop redesign continues to generate regression reports" - "桌面重设计持续产生回归报告"
- "with 9+ P2 bugs filed or updated today specifically mentioning the redesign" - "今天有 9+ 个 P2 bug 专门提到重设计"
- "The team appears to be actively triaging via issue #163051" - "团队似乎通过 issue #163051 积极进行分类"
- "Platform adapter stability during hot reconcile scenarios is a secondary concern" - "热重协调期间的平台适配器稳定性是次要关注点"

## 6. Feature Requests & Roadmap Signals
- "High-Engagement Feature Requests" - "高互动功能请求"
- "Notable Feature-Adjacent PRs" - "值得关注的关联功能 PR"
- "Roadmap Signal" - "路线图信号"
- "The clustering of desktop UX improvements suggests the team is investing in desktop polish" - "桌面端 UX 改进的聚集表明团队正在投入桌面端打磨"
- "The keyboard shortcut customization request has the highest reaction count among open feature requests" - "键盘快捷键自定义请求在开放功能请求中反应最高"
- "indicating strong user demand" - "表明强劲的用户需求"

## 7. User Feedback Summary
- "Pain Points" - "痛点"
- "Desktop Redesign Frustrations" - "桌面重设计的挫败感"
- "Multiple users report functional regressions" - "多个用户报告功能回归"
- "The tracking issue is accumulating these reports systematically" - "追踪 issue 正在系统性地积累这些报告"
- "Accidental Message Sends" - "意外发送消息"
- "Users contrast Hermes unfavorably with consumer messaging apps" - "用户将 Hermes 与消费者消息应用进行不利对比"
- "Platform Adapter Fragility" - "平台适配器脆弱性"
- "Telegram and Slack adapters are experiencing issues during hot reconcile and teardown scenarios" - "Telegram 和 Slack 适配器在热重协调和拆除场景中出现问题"
- "One user experienced a 20-minute Telegram outage" - "一个用户经历了 20 分钟的 Telegram 中断"
- "iOS Mobile Beta Quality" - "iOS 移动版 Beta 质量"
- "Landscape rotation causes screen shrink to half, keyboard overlap, and app freeze" - "横屏旋转导致屏幕缩小到一半，键盘重叠，应用冻结"
- "indicating the mobile app needs viewport/resize handling fixes before stable release" - "表明移动应用在稳定版发布前需要修复视口/调整大小处理"
- "Positive Feedback Indicators" - "正面反馈指标"
- "The reporter discovered the requested feature already existed" - "报告者发现请求的功能已经存在"
- "indicating the UI may be underselling available functionality" - "表明 UI 可能在低估已有功能"
- "The terminal watch-pattern fix addresses a subtle but real workflow blocker" - "终端 watch-pattern 修复解决了一个微妙但真实的工作流障碍"

## 8. Backlog Watch
- "Long-Standing Issues Needing Maintainer Attention" - "需要维护者关注的长期待处理问题"
- "Issues Without Active Fix PRs (P2+)" - "没有活跃修复 PR 的问题 (P2+)"
- "Backlog Assessment" - "积压评估"
- "The A2A long-task timeout issue has been open for months" - "A2A 长任务超时问题已开放数月"
- "with no apparent resolution path" - "没有明显的解决路径"
- "The profile config bloat issue represents a long-term data growth risk" - "配置文件膨胀问题代表了长期的

数据增长风险"
- "Maintainer engagement on these items would reduce community frustration" - "维护者参与这些问题将减少社区挫败感"

Now I'll systematically translate all content to Simplified Chinese, maintaining proper technical terminology and natural phrasing throughout the document.
</think>


# Hermes Agent 项目日报 — 2026年12月12日

## 1. 今日概览

2026年12月12日，Hermes Agent 保持高活跃度，过去24小时内更新了50个 Issue 和 50 个 PR。项目发布了 **canary release v1.0.2+canary.20261212T065149Z**，同步推进着最近合入的桌面重设计 (#152168) 的优化工作。社区提交了多个与重设计相关的回归报告，同时披露了跨 gateway、插件和压缩子系统的多个 P2 级别 bug。4 个 PR 进入 closed/merged 状态，包括一个终端 watch-pattern 修复和文档更新，表明稳定化工作持续推进。

---

## 2. Releases

### ✅ canary.20261212T065149Z-v1.0.2
**发布日期：** 2026年12月12日
**标签：** `canary.20261212T065149Z-v1.0.2`

此 canary 构建推进了 Hermes Desktop 的发布节奏。发布说明中未提供明确的更新日志摘要，建议用户查阅 [releases 页面](https://github.com/NousResearch/hermes-agent/releases) 获取详细 diff。

**支持的下载平台：**
- macOS Apple Silicon（M系列）：DMG 安装包
- 更多平台资源见 `https://hermes-assets.nousrese...`（源码中 URL 截断）

---

## 3. 项目进展

### 已合入 / 已关闭的 PR（4 项）

| PR | 标题 | 领域 | 状态 |
|----|------|------|------|
| [#168672](https://github.com/NousResearch/hermes-agent/pull/168672) | gh pr checkout 168672 — Revert 2 revert 1 patch 1 | meta/e2e | Closed |
| [#168670](https://github.com/NousResearch/hermes-agent/pull/168670) | REFRESH "test(install-e2e): update tests start from v1.0.0 at the earliest" | CI/testing | Closed |
| [#168663](https://github.com/NousResearch/hermes-agent/pull/168663) | Update canary-e2e.yml | CI | Closed |
| [#165879](https://github.com/NousResearch/hermes-agent/pull/165879) | fix(terminal): watch patterns match a line that arrives in two reads | terminal | Closed (merged) |

**关键合入修复：** PR [#165879](https://github.com/NousResearch/hermes-agent/pull/165879) 修复了一个终端通知 bug：使用 `terminal(background=true, notify=["SERVER READY"])` 时可能漏掉分两次到达的短语。`_check_watch_patterns` 扫描器现在能正确处理跨多次读取的片段。

### 今日推进中的开放 PR

| PR | 标题 | 优先级 | 领域 |
|----|------|--------|------|
| [#168678](https://github.com/NousResearch/hermes-agent/pull/168678) | Add hermes-usage-dashboard to plugin catalog | — | plugins |
| [#168676](https://github.com/NousResearch/hermes-agent/pull/168676) | fix(plugin-catalog): bump web-search-plus to 6.0.0 | P3 | plugins |
| [#168675](https://github.com/NousResearch/hermes-agent/pull/168675) | perf(dashboard): share gateway state across channel cards per request | P2 | dashboard |
| [#168674](https://github.com/NousResearch/hermes-agent/pull/168674) | feat(desktop): show each GPU separately in the system-resources statusbar | P3 | desktop |
| [#168673](https://github.com/NousResearch/hermes-agent/pull/168673) | fix(desktop): Escape in a group room no longer stops the chat beside it | P2 | desktop |
| [#168669](https://github.com/NousResearch/hermes-agent/pull/168669) | fix(desktop): the agent's focus_pane opens Review for the chat that asked | P2 | desktop |
| [#168668](https://github.com/NousResearch/hermes-agent/pull/168668) | plugin-catalog: bump hermes-officecraft to 0.3.2 | P3 | plugins |
| [#168667](https://github.com/NousResearch/hermes-agent/pull/168667) | Slack: unmentioned thread replies silently dropped after hot reconcile | P2 | Slack/platform |
| [#168665](https://github.com/NousResearch/hermes-agent/pull/168665) | fix(desktop): drag agent card New chat (+) into a split pane | P2 | desktop |
| [#168655](https://github.com/NousResearch/hermes-agent/pull/168655) | feat(gateway): opt-in plain-HTTP RoomLink on a private LAN | P2 | gateway |
| [#168647](https://github.com/NousResearch/hermes-agent/pull/168647) | fix(agent): say what is unfinished instead of ending a turn on a promise | P2 | agent |
| [#168637](https://github.com/NousResearch/hermes-agent/pull/168637) | fix(desktop): open the Terminal pane from the chat bar's View menu on a phone | P2 | desktop |
| [#165635](https://github.com/NousResearch/hermes-agent/pull/165635) | fix(compression): keep skill file_path in pruned markers and quote steer messages | P2 | compression |
| [#152542](https://github.com/NousResearch/hermes-agent/pull/152542) | fix(nix): apply the patchelf fix only to patchelf 0.19 | P2 | install/nix |

---

## 4. 社区热点话题

### 最活跃的 Issue（按评论数排序）

1. **[#125702](https://github.com/NousResearch/hermes-agent/issues/125702)** — 插件发现：`.muse-plugin` 未被跳过
   *14 条评论 | P2 | comp/cli, plugins*
   `superpowers` 插件日志中出现了 "unsupported Agent Plugins schema" 警告，因为 `.muse-plugin` 目录未被排除在插件发现流程之外。报告者指出之前针对 #101962 的修复不完整。

2. **[#163051](https://github.com/NousResearch/hermes-agent/issues/163051)** — 追踪：桌面重设计 bug、UX 问题、回归
   *13 条评论 | P2 | comp/desktop*
   自 2026-12-02 重新设计的界面成为默认配置以来所有回归问题的主追踪 issue。当前记录了多项功能缺失，包括运行中会话指示器丢失、侧边栏层级问题以及上下文用量显示被隐藏。

3. **[#49422](https://github.com/NousResearch/hermes-agent/issues/49422)** — [功能请求] 键盘快捷键自定义（Enter/发送 vs. 换行）
   *13 条评论 | P2 | desktop*
   社区对可自定义发送/换行行为的需求强烈（8 👍），用户以微信、QQ 和飞书作为参考案例。用户反映 Enter 默认作为发送键容易导致误触发。

4. **[#150690](https://github.com/NousResearch/hermes-agent/issues/150690)** — 回归：gateway 群聊从侧边栏消失
   *12 条评论 | P2 | comp/gateway, desktop*
   自 v0.22.6 起的回归问题，群聊在除创建者个人资料视图外的所有配置文件中从侧边栏消失。

5. **[#122813](https://github.com/NousResearch/hermes-agent/issues/122813)** — gateway_state.json 中 active_agents 在 cron/API-server 运行时不持久化
   *10 条评论 | P2 | comp/gateway, cron*
   `active_agents` 计数仅在 gateway 启动和入站 turn 边界时持久化，导致 cron 任务读取到 0 个活跃 agent，并在任务运行期间丢失计数。

### 社区潜在需求

- **桌面端 UX 一致性：** 用户期望重新设计的界面能匹配或超越经典 shell 的功能。多个回归报告（#163051、#167403、#168396）表明重设计引入了 UI 功能缺口。
- **跨平台可靠性：** 平台适配器问题（Telegram、Slack）在热重协调（hot reconcile）场景中浮现，表明动态平台重配置需要加固。
- **可配置性：** 键盘快捷键自定义（#49422）和等待状态可见性（#168662）等功能请求表明用户对 UI 行为控制的需求。

---

## 5. Bug 与稳定性

### 今日报告的高优先级（P1/P2）Bug

| Issue | 标题 | 严重级别 | 领域 | 修复 PR? |
|-------|------|----------|------|----------|
| [#168671](https://github.com/NousResearch/hermes-agent/issues/168671) | [Mobile iOS beta] 横屏旋转导致屏幕缩小、键盘重叠、应用冻结 | P2 | mobile/iOS | — |
| [#168661](https://github.com/NousResearch/hermes-agent/issues/168661) | Desktop chat pane: 上下文压缩后消息渲染为倒序 | P2 | desktop, compression | — |
| [#168600](https://github.com/NousResearch/hermes-agent/issues/168600) | Desktop re-attach 在未咨询 edge gate 的情况下逐出缓存 agent — 压缩从未运行 | P2 | desktop, compression | — |
| [#168667](https://github.com/NousResearch/hermes-agent/issues/168667) | Slack: 热重协调后未提及的线程回复被静默丢弃 | P2 | Slack | [#168667](https://github.com/NousResearch/hermes-agent/pull/168667) |
| [#168533](https://github.com/NousResearch/hermes-agent/issues/168533) | 插件加载的平台重协调在构建替换前退役实时适配器 | P2 | gateway, Telegram | — |
| [#168403](https://github.com/NousResearch/hermes-agent/issues/168403) | Telegram 适配器在拆除超时后卡在轮询状态；profile 被标记为 token_in_use_elsewhere | P2 | gateway, Telegram | — |
| [#168523](https://github.com/NousResearch/hermes-agent/issues/168523) | 当 SessionDB 缺少 cooldown raw-row reader 时压缩被静默跳过 | P2 | agent, compression | — |
| [#168367](https://github.com/NousResearch/hermes-agent/issues/168367) | 后台子 agent 返回 NO_REPLY 被存储为正常摘要，唤醒父 turn | P2 | agent | — |
| [#166471](https://github.com/NousResearch/hermes-agent/issues/166471) | Cron 任务在工具失败+模型回复 [SILENT] 时记录"上次运行正常"并屏蔽告警 | P2 | cron | — |

### 值得关注的桌面重设计回归

| Issue | 标题 | 评论数 |
|-------|------|--------|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | 桌面重设计追踪 — bug、UX 问题、回归 | 13 |
| [#167403](https://github.com/NousResearch/hermes-agent/issues/167403) | 新侧边栏丢失运行中会话指示器，添加第二级侧边栏，隐藏上下文用量 | 3 |
| [#168396](https://github.com/NousResearch/hermes-agent/issues/168396) | 新 Worktree / base-branch 选择器在重新设计的 Windows UI 中不可发现 | 1 |

### 今日已解决

| Issue | 标题 | 解决方案 |
|-------|------|----------|
| [#158689](https://github.com/NousResearch/hermes-agent/issues/158689) | Desktop: 切换 keep-alive 会话时 UI 冻结 1–2 秒（INP ~1141ms） | Closed |
| [#166715](https://github.com/NousResearch/hermes-agent/issues/166715) | Desktop group-chat Stop 存在但仅显示图标 | Closed（自我更正） |
| [#168657](https://github.com/NousResearch/hermes-agent/issues/168657) | Kanban 卡片自动移动到 triage 后 CLI 无出口 | Closed |
| [#167048](https://github.com/NousResearch/hermes-agent/issues/167048) | Desktop 重设计 — Skill 开关缺失，"Show more" 几乎不可见 | Closed |

**稳定性评估：** 桌面重设计持续产生回归报告，今天有 9+ 个 P2 bug 专门提到重设计。团队似乎通过 issue #163051 积极进行分类。热重协调期间的平台适配器（Telegram、Slack）稳定性是次要关注点。

---

## 6. 功能请求与路线图信号

### 高互动功能请求

| Issue | 标题 | 👍 | 优先级 | 领域 |
|-------|-------|---|--------|------|
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) | 可配置的 Enter/Ctrl+Enter 发送 vs. 换行 | 8 | P2 | desktop, UX |
| [#168662](https://github.com/NousResearch/hermes-agent/issues/168662) | 设置项：隐藏或最小化「正在等待 <model>」的等待状态 | 0 | P3 | desktop |
| [#168674](https://github.com/NousResearch/hermes-agent/pull/168674) | 在 system-resources statusbar 中单独显示每个 GPU | 0 | P3 | desktop |

### 值得关注的关联功能 PR

- **[#168655](https://github.com/NousResearch/hermes-agent/pull/168655)** `feat(gateway): opt-in plain-HTTP RoomLink on a private LAN` (P2) — 将在可信 LAN 上启用无需 TLS 的跨 gateway RoomLink，解决当前 `http://` 仅限 loopback 的限制。
- **[#168552](https://github.com/NousResearch/hermes-agent/pull/168552)** `feat(voice): Grok Voice in CLI and Discord voice channels` (P3) — 救活了 #163685，将连续对话能力带到终端和 Discord 语音频道。

**路线图信号：** 桌面端 UX 改进（分屏拖拽、手机宽度 Terminal 访问、GPU 逐卡显示）的聚集表明团队正在投入桌面端打磨。键盘快捷键自定义请求（#49422）在开放功能请求中反应数最高，表明强劲的用户需求。

---

## 7. 用户反馈摘要

### 痛点

1. **桌面重设计的挫败感：** 多名用户报告功能回归 — 丢失运行中会话指示器（#167403）、菜单不可发现（#168396）、无法将新聊天拖入分屏（#164317）。追踪 issue #163051 正在系统性地积累这些报告。

2. **意外发送消息：** Issue #49422 指出 Enter-to-send "极易被误触发"。用户将 Hermes 与消费级消息应用（微信、QQ、飞书）进行不利对比。

3. **平台适配器脆弱性：** Telegram 和 Slack 适配器在热重协调和拆除场景中出现问题（#168533、#168403、#168667）。有用户因插件导入失败触发适配器替换而经历了 20 分钟的 Telegram 中断。

4. **iOS 移动版 Beta 质量：** 横屏旋转导致 "屏幕缩小到一半、键盘重叠、应用冻结"（#168671），表明移动应用在稳定版发布前需要修复视口/调整大小处理。

### 正面反馈指标

- Issue #166715 被报告者自我关闭，因为报告者发现请求的功能（房间级 Stop）已存在，表明 UI 可能在低估已有功能而非真正缺失。
- 终端 watch-pattern 修复（#165879）解决了一个微妙但真实的后台进程监控工作流障碍。

---

## 8. 积压关注

### 需要维护者关注的长期待处理问题

| Issue | 标题 | 存在时间 | 评论数 | 状态 |
|-------|------|----------|--------|------|
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) | 键盘快捷键自定义（Enter/Ctrl+Enter） | 约6个月（2026-06-20） | 13 | Open |
| [#110339](https://github.com/NousResearch/hermes-agent/issues/110339) | Kanban CLI: --triage 卡片无支持的出口路径 | 约3个月（2026-09-13） | 5 | Open |
| [#78007](https://github.com/NousResearch/hermes-agent/issues/78007) | A2A: 长任务（约2+ 分钟）因客户端超时 vs. 服务器回复窗口而始终失败 | 约4个月（2026-08-03） | 9 | Open |
| [#122813](https://github.com/NousResearch/hermes-agent/issues/122813) | gateway_state.json active_agents 在 cron 运行时不持久化 | 约3个月（2026-09-25） | 10 | Open |
| [#125702](https://github.com/NousResearch/hermes-agent/issues/125702) | 插件发现：.muse-plugin 未被跳过 | 约2.5个月（2026-09-27） | 14 | Open |

### 无活跃修复 PR 的问题（P2+）

| Issue | 标题 | 领域 |
|-------|------|------|
| [#150690](https://github.com/NousResearch/hermes-agent/issues/150690) | 群聊在除创建者 profile 外的所有 profile 的侧边栏中消失 | gateway, desktop |
| [#150838](https://github.com/NousResearch/hermes-agent/issues/150838) | gateway.local_policy.v1 按会话存储完整 profile 配置（state_meta 膨胀） | gateway, perf |
| [#140265](https://github.com/NousResearch/hermes-agent/issues/140265) | 重复 profile 重协调移除缓存的惰性 MCP 工具但保留惰性标记 | tools, MCP |
| [#168523](https://github.com/NousResearch/hermes-agent/issues/168523) | 当 SessionDB 缺少 cooldown raw-row reader 时压缩被静默跳过 | agent, compression |
| [#168367](https://github.com/NousResearch/hermes-agent/issues/168367) | 后台子 agent NO_REPLY 被存储为正常摘要 | agent |

**积压评估：** A2A 长任务超时问题（#78007，9条评论）和 Kanban triage 出口路径问题（#110339）已开放数月，没有明显的解决路径。Profile 配置膨胀问题（#150838）代表了长期的数据增长风险。维护者参与这些问题将减少社区挫败感。

---

*日报数据来源：NousResearch/hermes-agent GitHub 仓库，2026-12-12。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate this entire English technical report into Simplified Chinese. I need to:
1. Translate all headings, body text, and content
2. Preserve the Markdown structure exactly (tables, lists, bold, etc.)
3. Keep URLs, issue/PR references, usernames, version tags, etc. in their original form
4. Use natural technical Chinese appropriate for a Chinese developer newsletter
5. Output ONLY the translation with no preamble or explanation
6. Use no markdown fences around the whole output

Let me translate section by section carefully:

Title: "QwenPaw Project Digest — 2026-12-12"
→ "QwenPaw 项目摘要 — 2026-12-12"

Section 1: Today's Overview
Let me translate this section by section, maintaining the technical register.

I need to be careful with:
- "Very active day with many new bug reports and PRs" - translate naturally
- "bug backlog" - 缺陷待办
- "PR queue" - PR 队列
- "first-time contributors" - 新贡献者
- "review cycles" - 审核周期
- "IPv6 handling" - IPv6 处理
- "WebSocket upgrades" - WebSocket 升级

Let me do this carefully and thoroughly...
</think>


# QwenPaw 项目摘要 — 2026-12-12

## 1. 今日概览

QwenPaw 保持高度活跃，过去 24 小时内共有 11 个 issue 和 10 个 pull request 有更新，展现出强劲的开发动力和社区参与度。今日无新版本发布。根据 issue 报告，项目当前版本应仍为 2.3.1b3。使用早期版本的用户应关注当前 PR 队列，以便考虑是否需要向后移植。

## 2. 版本发布

**今日无新版本发布。** 根据 issue 报告，项目当前版本应仍为 2.3.1b3。使用早期版本的用户应关注当前 PR 队列，以便考虑是否需要向后移植。

## 3. 项目进展

### 今日提交的 Pull Request

| PR | 标题 | 作者 | 规模 | 状态 |
|----|------|------|------|------|
| [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224) | fix(agents): bracket IPv6 hosts in the agent API base URL | lorenzozanee | XS | Open |
| [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) | fix(cli): don't send an empty id from inline chats create | lumpen-mya | XS | Open |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) | feat(console): support runtime base-path deployment | yaozy2020 | XXXL | Under Review |
| [#9217](https://github.com/agentscope-ai/QwenPaw/pull/9217) | fix(channels): preserve unknown outbound target errors | feiiiiii5 | S | Open |
| [#9210](https://github.com/agentscope-ai/QwenPaw/pull/9210) | fix(providers): recognize STRATA prompt-only context overflow 400s | lorenzozanee | S | Open |
| [#9214](https://github.com/agentscope-ai/QwenPaw/pull/9214) | fix(providers): classify memory-guard rejection as transient | lorenzozanee | S | Open |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | feat(chats): support pluggable session storage | niceIrene | XXL | Under Review |
| [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213) | docs(agents): guide parallel foreground delegation | blackirlsama | S | Open |
| [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) | fix(audio): find Homebrew ffmpeg for local Whisper on macOS | jinglinpeng | S | Open |
| [#9211](https://github.com/agentscope-ai/QwenPaw/pull/9211) | test(app): make symlink-dependent app tests capability-aware | lorenzozanee | S | Open |

**今日合并的 PR：** 0

### 推进中的功能与修复

- **IPv6 主机加括号**：PR #9224 直接解决 issue #9218，确保 IPv6 地址符合 RFC 3986 规范
- **CLI 空 ID 修复**：PR #9223 解决 issue #9222，防止 `chats create` 时的 HTTP 422 错误
- **出站错误保留**：PR #9217 修复了 issue #9216 中报告的 bug，即 `OUTBOUND_TARGET_UNKNOWN` 被错误降级
- **macOS ffmpeg 探测**：PR #9212 解决长期存在的 issue #6831，支持 Apple Silicon 上的 Homebrew ffmpeg
- **可插拔会话存储**：大型功能 PR #9154 引入存储扩展点
- **运行时 Base-Path 部署**：主要控制台功能 PR #8719 支持反向代理部署

## 4. 社区热点话题

### 最活跃的讨论

| 话题 | 类型 | 评论数 | 作者 | 关键洞察 |
|------|------|--------|------|----------|
| [#9134 多个聊天代理](https://github.com/agentscope-ai/QwenPaw/issues/9134) | 功能 | 3 | wheza99 | 用户希望在单次请求中并行执行多个代理 |
| [#9222 CLI 空 ID Bug](https://github.com/agentscope-ai/QwenPaw/issues/9222) | 缺陷 | 2 | yaozy2020 | 内联表单的 CLI 交互出现回归 |
| [#9219 WebSocket 500 错误](https://github.com/agentscope-ai/QwenPaw/issues/9219) | 缺陷 | 2 | yaozy2020 | Worker 与 Uvicorn 之间的 Date 头冲突 |
| [#8875 MCP 错误屏蔽](https://github.com/agentscope-ai/QwenPaw/issues/8875) | 缺陷 | 2 | kuailiaojie | **已关闭** - MCP 客户端将 4xx 错误屏蔽为"未连接" |
| [#9215 工作区启动失败](https://github.com/agentscope-ai/QwenPaw/issues/9215) | 缺陷 | 2 | hxx0611 | 孤立数据库行导致完全启动失败 |
| [#9191 MCP UX](https://github.com/agentscope-ai/QwenPaw/issues/9191) | 改进 | 2 | BorisPolonsky | 工具权限面板每次切换后都会关闭 |

### 潜在需求分析

1. **并行代理执行 (#9134)**：用户对 fire-and-forget 类型的代理委托功能表现出强烈兴趣，即多个聊天代理可以并发而非顺序执行。这反映了需要聚合专业代理响应的企业级用例。

2. **生产环境可靠性**：多个问题 (#9215, #9219, #9216) 突显了边缘情况下的错误处理缺口——孤立数据、头信息冲突、错误类型保留等问题。这表明项目在生产环境的部署正在增长。

3. **开发者体验 (#9191)**：用户发现当前的 MCP 工具和权限 UI 在批量操作时效率低下，表明需要更好的批量操作或持久化面板状态功能。

## 5. 缺陷与稳定性

### 按潜在影响排序的公开缺陷

| 优先级 | Issue | 标题 | 报告者 | 是否有修复 PR？ |
|--------|-------|------|--------|-----------------|
| **高** | [#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216) | OUTBOUND_TARGET_UNKNOWN 被降级，消息无限重试 | hxx0611 | [#9217](https://github.com/agentscope-ai/QwenPaw/pull/9217) |
| **高** | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | 工作区因孤立数据库行启动失败 | hxx0611 | 无 |
| **高** | [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | WebSocket 升级返回 HTTP 500 | yaozy2020 | 无 |
| **中** | [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) | `--port 0` 导致中继目标端口为 0 | yaozy2020 | 无 |
| **中** | [#9218](https://github.com/agentscope-ai/QwenPaw/issues/9218) | 独立 Agent 工具使用 IPv6 ::1 构建无效 API URL | yaozy2020 | [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224) |
| **中** | [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) | CLI 发送空聊天 ID 导致 HTTP 422 | yaozy2020 | [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) |
| **中** | [#9221](https://github.com/agentscope-ai/QwenPaw/issues/9221) | 模拟 Hub 留下虚假 API 端点 | yaozy2020 | 无 |
| **低** | [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) | 桌面版 Whisper 在 macOS 上显示 ffmpeg 禁用 | jackicy9736 | [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) |

### 已关闭的缺陷

- **[#8875] MCP streamable_http 客户端将服务器 4xx 屏蔽为"未连接"** — 解决后，社区报告暴露了导致会话意外拆除的错误消息误导性问题。

### 严重程度评估

最值得关注的模式是**消息投递可靠性** (#9216)。无法投递的消息被无限重试，代表生产环境中潜在的资

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate a technical GitHub project digest from English to Simplified Chinese. I need to:

1. Translate all English text to Simplified Chinese
2. Preserve all formatting (headings, tables, lists, etc.)
3. Keep technical terms, URLs, issue numbers, project names, etc. in their original form
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

**Section 1: Today's Overview**
- "Today's Overview" → "今日概览"
- "Very high development velocity" → "开发活跃度极高"
- "No releases shipped today" → "今日无版本发布"
- "V5 model registry migration" → keep as V5 model registry migration
- "cross-cutting architectural change" → "跨领域架构变更"
- "Security-focused bug fixes" → "安全类 bug 修复"
- "JordanTheJet" → keep as-is
- "redact credentials from error messages" → "隐匿日志和错误信息中的凭证"
- "Telegram, WeCom, DingTalk, and webhook channels" → "Telegram、WeCom、DingTalk 及 Webhook 渠道"
- "RFCs" → keep as-is (RFC is widely used)
- "tracker epics" → "追踪史诗"
- "persistent memory" → "持久化记忆"
- "v1.0.0 roadmap" → keep as-is
- "The project appears healthy" → "项目整体健康"
- "no regressions reported today" → "今日无回归问题报告"

**Section 2: Releases**
- "No new releases today" → "今日无新版本发布"
- "The last release activity predates this reporting window" → "距上次版本发布已超出本报告统计范围"


- "V5 model registry migration" remains untranslated as the PR is staged but not yet merged into the main branch

**Section 3: Project Progress**

The bug fixes merged today resolved several critical issues: the SOPs directory silent failure where daemon wasn't respecting documented `sops_dir` defaults so SOPs load without explicit configuration; glob_search pattern handling was fixed to properly gate absolute patterns; and install.sh dry-run mode was corrected to properly handle these scenarios.

Additional improvements include preventing preset installations and clone paths from accepting unknown features, enhancing ZeroCode configuration field labels with better access to full descriptions, and adding confirmation dialogs for consequential Config deletion and reset operations.

The active high-priority pull requests include a major migration effort to decouple connections from models in the V5 model registry, tools that re-read configuration through the proper migration chain, and changes to write every SOP step field while refusing lossy saves.

Other critical fixes address schema migration of peer groups and allowlists, enabling live model handoff without daemon reload, and redacting sensitive data like webhook tokens and bot tokens from error output and reqwest transport errors.

The community is actively tracking several key issues including persistent memory across curation, relevance, and operability planes, and a critical bug where SOPs silently fail to load when default settings are applied.

Notable discussions center on roadmap milestones toward v1.0.0, remote file tools with native host integration, and credential management in the WebUI. The community shows strong engagement around security hardening through scoped credential grants and V5 model registry features like the model picker. Critical stability concerns include per-turn memory injection failures without an embedder, and a web dashboard issue causing workflow context erasure.

The Gmail push notification acking problem stems from dropped webhooks still being acknowledged, which can cause message loss. Chrono dependency security advisories are being tracked as an open issue. New feature requests include privacy-focused personal identity number masking in provider requests, performance improvements for channel plugin polling, and the ability to change agent models without reloading the daemon.

The roadmap signals V5 model registry as the dominant architectural theme, with several PRs forming a coordinated rollout. ADR-017 implementation for daemon-held OIDC refresh grants is progressing, with slice 5 already merged. The next release is predicted to likely be a minor version (v0.11.x) bundling the V5 model registry, live model switching, and security patches, followed by persistent memory parity and personal identity masking in v0.12.

User feedback highlights several pain points: silent SOP failures erode configuration system trust, interrupted sessions lose context, and config migration drops settings—a data loss risk during upgrades. The Quickstart failure without `vi` has been resolved. On the positive side, there's active RFC engagement, demand for multi-channel parity including SimpleX integration, and a security-conscious operator base interested in personal identity masking and literal argument passing. Issues needing maintainer attention include the persistent memory tracker at 156 days old with no PR yet despite 15 comments, and the receiver-discretionary session messaging implementation at 78 days open.

Two additional open items require focus: dependency security advisories for chrono and chrono-tz with no safe upgrade path identified, and a contributor blocked by a maintainer-only action. The V5 stack PRs are stacked and blocking the registry rollout. PRs awaiting review include one for passing literal arguments to executables without shell and another for adopting canonical V5 registry with stacked dependencies. A SimpleX integration PR for messaging, voice notes, and encrypted calls has no blockers. Priority should go to the security improvement awaiting author action, the contributor-blocked issue needing maintainer intervention, and the V5 stack to unblock the rollout. The translation maintains natural technical Chinese register appropriate for a developer newsletter, preserving all formatting and keeping URLs and project identifiers in their original form.
</think>


# ZeroClaw 项目日报 — 2026-12-12

## 1. 今日概览

ZeroClaw 今日保持**极高开发活跃度**，过去 24 小时内有 29 个 Issue 和 50 个 PR 更新。今日无版本发布，但团队正深入推进 V5 model registry 迁移工作——这是一项跨领域的架构变更，涉及 Provider、Config、Runtime 和 Web UI 的联动改造。近期的 PR 以安全类 bug 修复为主，JordanTheJet 密集推送了多项补丁，在 Telegram、WeCom、DingTalk 和 Webhook 渠道的错误信息与日志中隐匿凭证信息。社区围绕 RFC 和追踪史诗展开了积极讨论，尤其是持久化记忆和 v1.0.0 路线图方向。项目整体健康，今日无回归问题报告。

---

## 2. 版本发布

**今日无新版本发布。** 距上次版本发布已超出本报告统计窗口。V5 model registry 迁移（PR #13283）已就绪待集成，但尚未合入主分支。

---

## 3. 项目进展

### 今日合入/关闭的 Bug 修复

| # | 项目 | 状态 | 摘要 |
|---|------|--------|---------|
| #9779 | SOPs 目录静默加载失败 | ✅ 已关闭 | 修复 daemon 未遵循 `sops_dir` 文档默认值的问题；SOPs 现已可在不显式配置的情况下正常加载 |
| #13116 | glob_search 路径模式 bug | ✅ 已关闭 | 修复绝对路径门禁对 `~/` 和 `C:\` 路径的错误跳过 |
| #13244 | install.sh 干跑模式绕过 | ✅ 已关闭 | 修复 `--preset full` 和 clone 路径接受未知 feature 的问题 |
| #11489 | Config 字段标签 | ✅ 已关闭 | 改进 ZeroCode 配置字段标签及完整描述的访问方式 |
| #11487 | 删除/重置确认 | ✅ 已关闭 | 为 Config 删除和重置等敏感操作添加确认对话框 |

### 今日推进中的高优先级 PR

| # | 标题 | 风险 | 规模 | 重点 |
|---|-------|------|------|-------|
| [#13283](https://github.com/zeroclaw-labs/zeroclaw/pull/13283) | Migrate provider profiles to V5 model registry | 高 | 超大 | 将连接与模型解耦；支持同端点双 Agent 配置 |
| [#13294](https://github.com/zeroclaw-labs/zeroclaw/pull/13294) | Read config.toml through the loader | 高 | 超大 | 工具通过正确的迁移链路重读 config |
| [#13293](https://github.com/zeroclaw-labs/zeroclaw/pull/13293) | Write every SOP step field; refuse lossy saves | 高 | 超大 | `render_steps` 现保留所有 bullet 字段 |
| [#13292](https://github.com/zeroclaw-labs/zeroclaw/pull/13292) | Stop saves/pairing from dropping config settings | 高 | 超大 | 修复 peer groups 和 allowlist 的 schema 迁移 |
| [#13290](https://github.com/zeroclaw-labs/zeroclaw/pull/13290) | Switch one agent's default model between turns | 高 | 大 | 支持在不重启 daemon 的情况下切换模型 |
| [#13289](https://github.com/zeroclaw-labs/zeroclaw/pull/13289) | Drop secret URLs from WeCom/DingTalk/webhook errors | 高 | — | 从错误输出中隐匿 webhook token 和 access token |
| [#13288](https://github.com/zeroclaw-labs/zeroclaw/pull/13288) | Keep Telegram bot token out of errors/logs | 高 | 大 | 从 reqwest transport error 中隐匿 bot token |
| [#13286](https://github.com/zeroclaw-labs/zeroclaw/pull/13286) | Bind device OIDC grants to provider incarnations | 高 | 超大 | Provider 绑定变更时持久化 grant 回收 |

---

## 4. 社区热点

### 评论最多的 Issue

| # | 标题 | 评论数 | 类型 | 信号 |
|---|-------|----------|------|--------|
| [#8891](https://github.com/zeroclaw-labs/zeroclaw/issues/8891) | Persistent memory tracker: wire curation, relevance, operability planes | 15 | 追踪史诗 | **记忆系统完整性**是旗舰项目；社区高度关注 |
| [#9779](https://github.com/zeroclaw-labs/zeroclaw/issues/9779) | SOPs silently never load if `sops_dir` defaults used | 11 | Bug | 运维人员对静默失败感到不满；现已关闭 |
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Stopping agent mid-work erases tool calls and thinking | 9 | Bug | **阻断工作流**的 UX 问题；急需分诊处理 |
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | Roadmap to v1.0.0 | 8 | 追踪史诗 | 社区高度关注发布节奏和功能范围 |
| [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) | RFC: Remote Files tool with native host integration | 7 | RFC | 文件操作的有限凭证授权是**高度期待的安全功能** |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | Write-only WebUI credential management | 7 | Feature | Secret UX 及有限引用；是 #12690 的前置依赖 |

### 有社区关注度的活跃 Feature PR

| # | 标题 | 规模 | 状态 | 社区关注度 |
|---|-------|------|--------|-------------------|
| [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) | Add SimpleX messaging, voice notes, encrypted calls | 超大 | 开放 | 新渠道对等；语音 + 加密通讯有需求 |
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) | Pass literal arguments to executables without shell | 超大 | 开放 | Skill 执行安全加固 |
| [#12453](https://github.com/zeroclaw-labs/zeroclaw/pull/12453) | Edit canonical registry; select exact model references | 超大 | 开放 | V5 registry UI；模型选择精确度 |
| [#12691](https://github.com/zeroclaw-labs/zeroclaw/pull/12691) | Show Codex subscription usage in web chat | 超大 | 开放 | 订阅用量可视化 |

**分析：** 社区参与度最高的方向是 (a) **记忆系统完整性**、(b) **安全与凭证有限授权**、以及 (c) **V5 model registry**——反映了需要多租户、多模型、强隔离保障的运维团队诉求。

---

## 5. Bug 与稳定性

### 按严重程度排序的开放 Bug

| 严重性 | # | 标题 | 风险 | 状态 |
|----------|---|-------|------|--------|
| **S1** | [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Agent 工作中途停止时工具调用和思考链从上下文中消失 | 高 | 开放 |
| **S2** | [#13267](https://github.com/zeroclaw-labs/zeroclaw/issues/13267) | 关闭 embedder 时每轮记忆注入返回空 | 高 | 开放 |
| **S2** | [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116) | `glob_search` 对 `~/` 和 `C:\` 跳过绝对路径门禁 | 中 | 已关闭 ✅ |
| **S3** | [#10828](https://github.com/zeroclaw-labs/zeroclaw/issues/10828) | OpenAI device-code 流程返回 404 | 高 | 开放 |
| **S3** | [#13246](https://github.com/zeroclaw-labs/zeroclaw/issues/13246) | 待处理标题时重置会话会存入旧 topic | 低 | 开放 |

### 稳定性风险

- **记忆整合静默失败** (#13267)：当 `embedding_provider = "none"` 时，整合过程会写入 `daily_*` 和 `core_*` 行，但这些记忆永远不会注入到后续对话轮次。这是影响所有未配置 embedder 用户的**默认行为退化 bug**。
- **Web Dashboard 工作流上下文丢失** (#8794)：中途停止 Agent 后，工具调用和推理过程从下一条用户消息中消失，导致中断的会话难以恢复。**目前尚无修复 PR。**
- **Gmail 推送通知确认问题** (#9661)：已丢弃的 Webhook 仍被确认，可能导致通知丢失。修复进行中。
- **依赖安全公告**：RUSTSEC-2026-0543（chrono）和 RUSTSEC-2026-0555（chrono-tz）被标注为停止维护；跟踪于 [#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505)。

---

## 6. Feature 请求与路线图信号

### 今日提交的新 Feature 请求

| # | 标题 | 领域 | 预计影响 |
|---|-------|--------|-----------------|
| [#13287](https://github.com/zeroclaw-labs/zeroclaw/issues/13287) | Opt-in masking of personal identity numbers in provider requests | 隐私/安全 | **高** — GDPR/合规要求 |
| [#13284](https://github.com/zeroclaw-labs/zeroclaw/issues/13284) | Poll channel plugin when HTTP request is answered | 性能 | 中 — 降低消息延迟 |
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | Change agent's model without reloading daemon | 易用性 | **高** — 运维需要动态切换模型 |
| [#13269](https://github.com/zeroclaw-labs/zeroclaw/issues/13269) | Record which memory keys consolidation stored; add `turn_id` to done frame | 可观测性 | 中 — 记忆流调试 |
| [#13268](https://github.com/zeroclaw-labs/zeroclaw/issues/13268) | Opt-out of memory consolidation via `/ws/chat`; skip short messages | 性能 | 中 — 减少不必要的整合开销 |

### 路线图信号

- **v1.0.0 路线图** (#12712) 维护状态活跃，共 8 条评论；社区密切关注发布时序和功能范围。
- **V5 model registry** 是当前主导架构主题。PR #13283、#13290、#13261、#13282、#12453、#12452 和 #12450 形成协同推出的态势。
- **ADR-017 实现** (#12707)：Device 会话的 Daemon 持有 OIDC refresh grant；第 5 片已合入，今日为 PR #13286。

**下一版本预测：** V5 model registry 将很可能随 live model 切换和安全补丁一同以小版本（v0.11.x）发布。持久化记忆对等 (#8891) 和个人身份信息掩码 (#13287) 可能进入 v0.12。

---

## 7. 用户反馈摘要

### 暴露的痛点

1. **SOP 静默加载失败** (#9779，现已修复)：依赖文档默认值的用户完全无法察觉 SOP 未加载。损害了对配置系统的信任。
2. **中断会话上下文丢失** (#8794)：停止 Agent 进行方向纠正时，所有中间推理过程丢失，必须从头重来。
3. **Config 迁移导致配置项丢失** (#13292，进行中)：Schema 1/2 用户保存配置后 peer groups 和 allowlist 丢失，属于升级期间的数据丢失风险。
4. **Quickstart 在无 `vi` 环境下失败** (#12890，现已修复)：未安装 `vi` 的新装 Linux 系统上 Quickstart 直接退出，即使系统已有 `nano`。

### 正面信号

- **RFC 流程参与度高**：Remote Files (#12690) 和 per-agent build runners (#12494) 表明运营商在贡献设计方案，体现了对平台的投入。
- **多渠道对等需求**：SimpleX 集成 (#12316) 反映了超越 Slack/Discord/Matrix 的协议多元化需求。
- **安全加固意愿强烈**：个人身份信息掩码 (#13287) 和字面参数传递 (#12744) 表明运营商群体安全意识较高。

---

## 8. 待办关注

### 需要 Maintainer 关注的 Issue

| # | 标题 | 存在时间 | 状态 | 重要性 |
|---|-------|-----|--------|-----------------|
| [#8891](https://github.com/zeroclaw-labs/zeroclaw/issues/8891) | Persistent memory tracker | 156 天 | 开放 | 旗舰史诗；社区等待中；15 条评论但尚无 PR |
| [#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) | Implement receiver-discretionary session messaging | 78 天 | 开放 | RFC #11027 实现；ADR 合规 |
| [#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505) | Track chrono/chrono-tz RUSTSEC advisories | 25 天 | 开放 | 依赖安全；尚无安全升级路径 |
| [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) | Track retirement of Python SSH task helper | 25 天 | 阻塞 | 贡献者被阻塞于仅维护者可执行的操作；需维护者介入 |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | Daemon-held OIDC refresh grants (ADR-017) | 17 天 | 开放 | 安全追踪；第 5 片已合入但完整推出进行中 |

### 待合入或待维护者 Review 的 PR

| # | 标题 | 存在时间 | 阻塞原因 |
|---|-------|-----|----------|
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) | Pass literal arguments to executables without shell | 16 天 | 需要作者操作 |
| [#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450) | Adopt canonical V5 registry and runtime model bindings | 27 天 | 依赖 #12457 |
| [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) | Add SimpleX messaging, voice notes, encrypted calls | 33 天 | 无阻塞 |

**建议优先处理：** #12744（安全改进，作者等待操作）、#12518（贡献者被维护者专属操作阻塞）、以及 V5 栈（#12450 → #12452 → #12453 → #13283）以解除 model registry 发版的阻塞。

---

*本日报基于 2026-12-12 的 ZeroClaw 活动数据生成。数据来源：GitHub API（zeroclaw-labs/zeroclaw）。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*