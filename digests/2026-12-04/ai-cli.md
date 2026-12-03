# AI CLI 工具社区动态日报 2026-12-04

> 生成时间: 2026-12-03 21:44 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me go through the entire document carefully and translate it while following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, version tags, usernames, PR/issue numbers as-is
4. Use natural technical Chinese register

Let me translate section by section:

Title: Cross-Tool Ecosystem Report — AI CLI Tools

Let me translate this carefully, maintaining all the technical accuracy and natural Chinese flow.
</think>


# Cross-Tool 生态系统报告 — AI CLI 工具

**报告日期：** 2026-12-04
**覆盖工具：** Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、OpenCode、Pi、Qwen Code

---

## 1. 生态系统概览

AI CLI 工具领域正进入一个**功能对等与可靠性深耕阶段**，从快速堆砌能力转向打磨稳定性、可扩展性和企业级适配。所有七款工具现已全面支持 MCP（Model Context Protocol）服务器、远程会话和多账户配置——这些基础设施已成入场门槛。下一阶段的竞争焦点在于**平台可靠性、跨平台一致性以及高级扩展能力**（Hooks、Agent 编排、可观测性）。Claude Code 和 Codex 在发布频率和企业功能投入上领先，Gemini CLI 和 OpenCode 则聚焦架构创新（AST 感知工具链、零依赖沙箱隔离）。Qwen Code 和 Pi 各有明确的细分定位：Qwen 主攻中文场景优化和 OCI 云商集成，Pi 则侧重开发者 SDK 和多 Provider 抽象层。

---

## 2. 活跃度对比

| 工具 | Issues（总计） | Issues（24h） | PRs（总计） | PRs（24h） | Releases（24h） | Discussions（24h） |
|------|----------------|--------------|-------------|-----------|----------------|-------------------|
| **Claude Code** | 50 | ~5–8 热题 | 0 | 0 | 2（v2.1.335、v2.1.336） | N/A* |
| **OpenAI Codex** | 50 | ~8–10 热题 | 50 | 10 | 10（alpha） | 10 |
| **Gemini CLI** | 50 | ~5–8 热题 | 29 | 6 | 3 | N/A* |
| **Copilot CLI** | 50 | ~5–8 热题 | 0 | 0 | 4 | N/A* |
| **OpenCode** | 50 | ~5–8 热题 | 13 | 13 | 1 | 0 |
| **Pi** | 40 | ~3–5 热题 | 6 | 6 | 1 | 1 |
| **Qwen Code** | 50 | ~8–10 热题 | 10 | 10 | 3 | 1 |

> \* 这些仓库未将 GitHub Discussions 作为社区互动渠道——标记为 N/A 而非无活跃度。相关讨论通过 Issues 和外部论坛进行。

**观察：**
- **Qwen Code 和 OpenAI Codex** 在总量上领先，各有 10+ 热题、24h 内 10 个 PR。
- **OpenCode** 呈现高度集中的单人贡献模式（`jlongster` 一口气提交了 13 个 PR）。
- **Claude Code 和 Copilot CLI** 在 24h 内无新增 PR，以 issue 分流和问题排查为主。
- **Pi** 整体体量偏小，符合其作为新兴 SDK 和小众 Provider 聚合器的定位。

---

## 3. 共同功能方向

以下需求在多个工具社区中同步出现，反映了行业层面的共识优先级：

### A. 远程会话访问与持久化
| 工具 | 佐证 |
|------|----------|
| **Claude Code** | 多会话支持（#15193）、会话交接（#11455） |
| **Copilot CLI** | 远程 CLI 会话中断（#5577）、会话连续性 |
| **Gemini CLI** | 无头 Linux 服务器目标（#49491）、远程 MCP 会话 |
| **OpenCode** | 通过浏览器远程访问会话（#19119、Qwen PR） |
| **Qwen Code** | 直接远程会话访问 + Host 视图（#19119） |

**影响：** 远程优先的会话模型已成行业共识。各工具的竞争点在于无缝交接、多设备续接和远程浏览器访问体验。

### B. MCP 协议成熟度
| 工具 | 佐证 |
|------|----------|
| **Claude Code** | 远程 MCP（`--web`，#335）、OAuth Token 绑定（#30475） |
| **Gemini CLI** | 2026-07-28 无状态修订（v1.8.0）、重新注册时恢复会话状态（#12798） |
| **Copilot CLI** | OAuth Token 跨会话复用（#4695）、按模型分类的工具目录（#65564） |
| **OpenCode** | HTTP Hooks 中的自定义模型响应（v2.4.4） |

**影响：** MCP 已全面普及。各工具的差异化转向协议版本支持、OAuth 生命周期管理和自定义响应拦截。

### C. Agent 可靠性与会话生命周期
| 工具 | 佐证 |
|------|----------|
| **Claude Code** | Cowork 插件/Hook 故障（#107077）、会话交接（#11455） |
| **Gemini CLI** | 子 Agent 恢复（#22323）、MAX_TURNS 误报成功（#11455） |
| **OpenCode** | 孤儿 Assistant 步骤（#68113）、会话重命名竞态（#68118） |
| **Qwen Code** | 外部工作区初始化竞态（#18606、#18648）、会话绑定失败（#18826） |

**影响：** Agent 生命周期管理（启动、中断、恢复、分叉、迁移）是所有工具的首要可靠性战场。

### D. 平台一致性 — Windows 与 Linux
| 工具 | 佐证 |
|------|----------|
| **Claude Code** | Linux `session_stale_relogin`（#89812）、Cowork 废弃模式（#107077） |
| **OpenAI Codex** | Windows 沙箱缺口（#53278、#61788）、ScreenCaptureKit 泄漏（#35659） |
| **OpenCode** | 控制台窗口闪烁（#52266）、Windows 下 ECONNREFUSED（#67994） |
| **Qwen Code** | ECS Runner 容器泄漏（#18603）、Arch Linux Node 版本问题（#18601） |

**影响：** 几乎所有工具在 Windows 和 Linux 上的支持均落后于 macOS。平台一致性是反复出现的痛点，尚无工具真正做到跨平台等效。

### E. 国际化与无障碍
| 工具 | 佐证 |
|------|----------|
| **Claude Code** | 希伯来语/阿拉伯语 RTL 支持（#38005）——99 👍，得票最高的需求 |
| **Gemini CLI** | 调度列表中的多字节标识（Pi Issue） |
| **OpenAI Codex** | 语音转文字语言可配置（#5226） |

**影响：** Claude Code 的 RTL 支持获得 99 👍，意味着大量未满足的全球用户需求。这是一个重大的无障碍功能缺口。

### F. 可观测性与开发者遥测
| 工具 | 佐证 |
|------|----------|
| **Copilot CLI** | OTel Span 丰富化（#4967）、Skill 级追踪（#3725） |
| **Gemini CLI** | 逐轮 Token 用量追踪（#30353） |
| **OpenCode** | MCP 工具审批绑定到工具定义（#68114） |
| **Qwen Code** | 流式转录所有权验证（#18710） |

**影响：** 企业用户对成本归因、合规审计和工作流优化有深层可观测性需求。OTel 集成正在成为基础预期。

---

## 4. 差异化分析

### Claude Code — 企业级 Hooks 与组织管理
- **聚焦：** 企业治理、合规管控、管理员级配置。
- **目标用户：** Anthropic 企业客户；需要集中管控能力的团队管理员。
- **技术路径：** 组织级管理的 Hooks 和状态栏作为托管服务交付；为断网环境（Mantis、GCP Agent Platform）提供 MCP 远程连接器。
- **差异化优势：** 深度整合 Anthropic 模型和企业管理员控制台；**短板：** 平台一致性不足（Linux/桌面端差距持续存在）。

### OpenAI Codex — Rust SDK 与开发者平台
- **聚焦：** 开发者工具可扩展性、MCP 生态、多 Agent 协同。
- **目标用户：** 在 OpenAI 平台上构建应用的开发者；拥有复杂 MCP 配置的高级用户。
- **技术路径：** Rust SDK + Alpha 发布节奏（24h 内 10 个版本）、深度 MCP 工具目录、Chrome 扩展集成。
- **差异化优势：** 最快的发布节奏；Chrome Computer Use 集成；**短板：** Windows 沙箱和速率限制透明度。

### Gemini CLI — AST 感知智能与零依赖沙箱
- **聚焦：** Token 效率、精准上下文提取、原生 POSIX 工具调用。
- **目标用户：** 追求极致 Token 利用率的开发者；需要沙箱隔离但不想引入额外依赖的安全意识团队。
- **技术路径：** AST 感知文件操作减少 Token 膨胀；目标以原生 POSIX 工具执行替代工具包装器，实现零依赖沙箱。
- **差异化优势：** Token 效率方面最具野心；**短板：** Agent 可靠性（会话中断、轮次限制误报）仍是痛点。

### GitHub Copilot CLI — 微软生态深度集成
- **聚焦：** 设置/配置统一、语音输入、企业内存管控。
- **目标用户：** 微软 365 / GitHub 企业客户，有安全合规要求。
- **技术路径：** `/settings` 和 `/config` 面板统一化；`--blind` 标志用于评测场景；本地自动记忆作为远程存储的替代方案。
- **差异化优势：** 微软生态集成最强（GitHub、Azure DevOps 潜在扩展）；**短板：** Windows 可靠性和会话恢复（锁文件问题）。

### OpenCode — 多 Provider 抽象与 SDK 理念
- **聚焦：** 通用多模型编排；插件可扩展性。
- **目标用户：** 跨多个 LLM Provider 工作的开发者；希望获得统一 CLI 体验的用户。
- **技术路径：** 统一 Provider 抽象层；自定义 HTTP Hooks 实现网关/模拟；v2.4.4 支持插件驱动的模型响应拦截。
- **差异化优势：** Provider 灵活性最强；**短板：** CI 可靠性和 Windows 控制台体验。

### Pi — 开发者 SDK 与小众 Provider 支持
- **聚焦：** 面向第三方集成商的 SDK 可扩展性；小众 Provider 目录。
- **目标用户：** 基于 Pi API 构建插件的开发者；需要非主流 LLM Provider 的用户。
- **技术路径：** 扩展生命周期 API（`registerEditor`、`registerFooter`）；支持 2026-07-28 无状态 MCP 修订。
- **差异化优势：** 对 SDK 消费者最友好；**短板：** CLI 核心功能深度和社区规模。

### Qwen Code — 中文场景优化与外部工作区基础设施
- **聚焦：** 多租户外部工作区按需供给；OCI 云商集成。
- **目标用户：** 需要用户级工作区隔离的企业团队；中文开发者社区。
- **技术路径：** 基于 Firecracker 微 VM 的外部工作区；Oracle Cloud Infrastructure 支持；ECS Runner 管理。
- **差异化优势：** 外部工作区基础设施最先进；**短板：** CI 可靠性（Managed Agent gate 失败、容器泄漏）和文档完善度。

---

## 5. 社区活力与成熟度

### 快速迭代型（高velocity）

| 工具 | 指标 | 评估 |
|------|------------|------------|
| **OpenAI Codex** | 24h 内 10 个 alpha 版本；处理 50 个 PR；10 个讨论帖 | **节奏最快。** Alpha 发布节奏支持激进实验。高迭代可能影响稳定性感知。 |
| **Qwen Code** | 24h 内 10 个 PR；4 个版本；CI 处于稳定化阶段 | **迭代激进。** 外部工作区功能仍在稳定化中；CI 问题表明功能推进速度快于测试可靠性。 |
| **OpenCode** | 单人贡献者 13 个 PR；v2.4.4 发布 | **高度集中。** 单人 PR 批量提交令人印象深刻，但存在总线因子风险。 |

### 稳步迭代型（稳健节奏）

| 工具 | 指标 | 评估 |
|------|------------|------------|
| **Claude Code** | 24h 内 2 个版本；0 个 PR；Issue 互动质量高 | **成熟节奏。** 每次发布分量十足（企业 Hooks、远程 MCP）。稳定性良好。 |
| **Gemini CLI** | 3 个版本；6 个 PR；nightly + preview + stable 多轨并行 | **健康的多轨发布。** Nightly 试错 + stable 修正是成熟实践。 |
| **Copilot CLI** | 4 个版本；0 个 PR；Issue 驱动社区 | **成熟稳定。** 每隔几天一个功能发布；社区通过 Issue 而非 PR 互动。 |

### 新兴/细分型（低体量）

| 工具 | 指标 | 评估 |
|------|------------|------------|
| **Pi** | 1 个版本；6 个 PR；1 个讨论帖；40 个 Issue | **早期生态。** 社区体量小但 SDK 开发活跃。增长取决于第三方扩展生态的采纳。 |

### 社区互动质量

| 工具 | 最高票 Issue 👍 | 社区信号 |
|------|-------------|------------------|
| **Claude Code** | RTL 支持 — 99 👍 | 跨社区最大共识需求；无障碍缺口影响全球用户 |
| **Copilot CLI** | serve 的 `--no-password` — 43 👍 | 强烈的企业/本地部署需求 |
| **Gemini CLI** | 无头 Linux 服务器 — 28 👍 | 服务端开发者工作流需求 |
| **OpenAI Codex** | Windows 沙箱缺口 — 38 个场景 | 安全意识社区；深度审计参与度 |

---

## 6. 趋势信号

以下来自今日社区数据中的信号，对开发者、决策者和平台建设者具有战略意义：

### 🔴 关键未满足需求

1. **RTL 文本支持（Claude Code — 99 👍）**
   - 所有七款工具中得票最高的需求。阿拉伯语和希伯来语开发者无法使用母语操作 Claude Code。这不是功能缺口，而是基础无障碍功能的根本性缺失。
   - **对 Anthropic 的建议：** 优先处理。99 个 👍 表明这影响大量未被服务的全球用户。

2. **Windows 平台一致性（所有工具）**
   - 每款工具都存在 Windows 专属问题：控制台窗口闪烁、沙箱执行缺口、ECONNREFUSED、网络访问失败。尚无一工具实现完整的 Windows 可靠性。
   - **对所有厂商的建议：** Windows 是第二大开发者平台。平台一致性是竞争优势。

3. **CI 可靠性（Qwen Code、OpenAI Codex）**
   - Qwen Code 的 Managed Agent gate 失败（140 条评论）和 OpenAI Codex 的测试不稳定，表明测试基础设施滞后于功能开发。
   - **对平台团队的建议：** 将 CI 可靠性作为开发者体验的投入重点。

### 🟡 值得关注的新兴能力

4. **零依赖 OS 沙箱（Gemini CLI）**
   - 放弃工具包装器、直接利用原生 POSIX 工具执行的方案，可能从根本上改变 AI CLI 工具处理 Shell 命令的方式——更灵活，潜在更安全。
   - **关注点：** 若成功，预计在 12 个月内成为各工具的效仿对象。

5. **直接远程会话浏览器访问（Qwen Code、Claude Code）**
   - Qwen Code 的 PR #19119 实现了远程会话的浏览器直接访问，无需 CLI 保持运行。Claude Code 的 Cowork 功能方向一致。
   - **影响：** CLI 正演变为会话主机；浏览器正成为通用客户端。这是重要的架构转变。

6. **AST 感知文件操作（Gemini CLI）**
   - 通过 AST 理解实现精准上下文提取，可大幅降低大代码库的 Token 消耗。
   - **影响：** 若 Token 效率改进得到验证，预计 12 个月内成为所有工具的基础预期。

### 🟢 日趋成熟的模式

7. **MCP 已成基础设施**
   - 七款工具均已支持 MCP。协议已商品化。差异化已转向协议版本支持、OAuth 生命周期和自定义响应拦截。
   - **对开发者的建议：** MCP 技能和服务器连接器在工具间的可迁移性很强。

8. **企业级 Hooks 与管理员控制（Claude Code、Copilot CLI）**
   - 组织级管理 Hooks（Claude Code v2.1.336）和带管理员管控的本地自动记忆（Copilot CLI）代表了企业功能的前沿。
   - **对企业的建议：** 评估这些工具时，应将管理员治理能力纳入考量，而非仅看核心功能。

9. **多账户与会话连续性**
   - 跨账户切换摩擦、会话交接和锁文件处理在各工具中普遍存在。概念上已有解法，但实践中尚未可靠落地。
   - **对高级用户的建议：** 未来 3–6 个月内可期待改善。

### 行业层面观察

10. **SDK 层正在崛起**
    - Pi 的 SDK 理念、OpenCode 的插件 HTTP Hooks 和 Gemini CLI 的扩展 API 都指向一个趋势：CLI 只是更丰富的编程层之上的一个界面。构建集成的开发者应关注各工具 SDK 的成熟度。

11. **中文场景与 OCI Provider 扩展**
    - Qwen Code 对中文场景优化和 Oracle Cloud Infrastructure 的支持表明，非 Anthropic/OpenAI 的 Provider 正在获得更多关注。模型 Provider 版图正在碎片化，这有利于 OpenCode 和 Pi 等多 Provider 工具。

12. **可观测性已成竞争要素**
    - OTel Span 丰富化（Copilot CLI）、逐轮 Token 用量追踪（Gemini CLI）和流式转录所有权验证（Qwen Code）表明，企业买家现在对 AI CLI 工具有开发者级的可观测性预期。在此落后将失去企业级订单。

---

*跨工具分析基于 2026-12-04 七个 AI CLI 仓库的 GitHub 活动数据汇总。数据来源：github.com/anthropics/claude-code、github.com/openai/codex、github.com/google-gemini/gemini-cli、github.com/github/copilot-cli、github.com/anomalyco/opencode、github.com/earendil-works/pi、github.com/QwenLM/qwen-code。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate the content into Simplified Chinese
2. Keep all Markdown structure exactly (headings, tables, lists, blockquotes, etc.)
3. Keep URLs, numbers, dates, code references, usernames, PR/Issue numbers verbatim
4. Use natural technical Chinese appropriate for a Chinese developer newsletter
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

Title: Claude Code Skills Community Highlights Report
Date/source line stays as-is

Section 1: Top Skills Ranking
- Translate the paragraph about top skills
- Translate table headers
- Translate status column values (OPEN → OPEN or 开源状态, but since it's a status label, keep it as OPEN or translate to "开放" or "待合并")
- Actually, looking at the rules, keep project names and identifiers verbatim. Status labels like "OPEN" are technical terms, I could keep them as OPEN or translate to Chinese. I'll use "开放" or "待合并" as appropriate.

Actually, for status, looking at typical Chinese technical writing, they might use "开放" (open) or just keep "OPEN". I'll use "开放" for natural Chinese.

Section 2: Community Demand Trends
- Translate the synthesis
- Keep emojis
- Translate the table

Section 3: High-Potential Pending Skills
- Translate table
- Translate the "Why it may land soon" column

Section 4: Ecosystem Insight
- Translate the quote

Let me work through this carefully:

---

# Claude Code Skills 社区亮点报告

*数据截至 2026-12-04 | 数据来源：github.com/anthropics/skills*

---

## 1. 热门技能排行


The ranking table shows contributions sorted by comment activity, with most top items being fixes rather than new features. All high-ranked PRs remain in open status, reflecting active development cycles. The table tracks rankings, PR numbers with links, titles, authors, key functionality, and status across the most-discussed contributions in the community.

The first entry addresses MCP SDK v2 breaking changes, specifically updating client integration for renamed imports and custom header configuration through the new `create_mcp_http_client` API. The second fixes false-negative trigger scoring and handles subprocess failures on Windows platforms.

Two additional contributions stand out: one enables Notion product specifications to be converted into actionable implementation tasks with quantitative resume scoring, while another addresses a critical security vulnerability by removing command injection risks through unsafe subprocess execution.

The next item adds a Solidity and Rust audit capability with zero-storage Merkle proofs anchored to the TON blockchain, targeting Web3 developers. There's also a Pyxel-based retro game development skill that allows Claude Code to create, debug, and verify Python games in that framework.

Looking at the issue data sorted by engagement, the most-discussed topics center on namespace trust boundaries in the community skills ecosystem, which pose security risks through permission elevation, and organizational needs that remain unmet.

The critical gaps cluster around three areas: infrastructure problems like silent failures in skill evaluation and Windows compatibility, enterprise requirements such as cross-organizational sharing and plugin deduplication, and evaluation reliability concerns. The highest-impact fixes would be addressing the `run_eval.py` silent failure and parallel worker issues, since the ecosystem is currently prioritizing trust, stability, and multi-user workflows over expanding the skill library horizontally.

Looking at pending pull requests with strong community interest, several stand out: a dual-skill submission bridging project management and execution workflows, a Web3-focused audit capability targeting developers, a gaming-oriented skill covering an underserved domain, and a Markdown-to-video converter addressing content repurposing needs.

Additional infrastructure improvements like the skill creator script execution fix directly tackle developer experience bottlenecks, while documentation enhancements clarifying skill distribution reduce user friction. Overall, the ecosystem's most pressing demand centers on foundational capabilities—security hardening, reliable evaluation tools, and enterprise collaboration features—rather than expanding into new domain areas.
</think>


# Claude Code Skills 社区亮点报告

*数据截至 2026-12-04 | 数据来源：github.com/anthropics/skills*

---

## 1. 热门技能排行

讨论热度最高的贡献以**修复型 PR 为主**，聚焦可靠性和正确性改进，而非全新的技能提案。所有排行前列的 PR 均处于 `[OPEN]` 状态，表明开发周期仍在持续推进。

| 排名 | PR # | 标题 | 作者 | 核心功能 | 状态 |
|------|------|-------|--------|-------------------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | `mcp-builder`：支持 `mcp>=2` 的 `streamable_http_client` 导入及自定义请求头 | Kuldeeep18 | 适配 MCP 客户端集成以应对 SDK v2 的破坏性变更（导入路径重命名、新增 `create_mcp_http_client` 的 header 配置方式） | 开放 |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) | `skill-creator`：隔离触发器评估并处理 Windows/运行时故障 | MartinCajiao | 修复触发器评分误判、Windows 平台 `select()` 管道失败，以及运行时错误被错误归类为非触发输入的问题 | 开放 |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) | 新增 `notion-spec-to-implementation` 和 `quantitative-resume-auditor` 技能 | mrdesouzaphd-cmyk | 两个新技能：前者将 Notion 产品规格转化为可执行的任务清单；后者提供简历量化评分功能 | 开放 |
| 4 | [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing`：在 `with_server.py` 中避免使用 `shell=True` | Pcmhacker-piro | **安全修复**（CWE-78）：移除未过滤的 shell 调用以消除命令注入风险 | 开放 |
| 5 | [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor`：智能合约静态分析与 TON 区块链存证 | ProofCore-Protocol | 新增 Solidity/Rust 合约审计技能，支持零存储 Merkle 证明锚定至 TON 区块链 | 开放 |
| 6 | [#525](https://github.com/anthropics/skills/pull/525) | 新增 `pyxel` 复古游戏开发技能 | kitao | 使 Claude Code 能够创建、调试并验证基于 Pyxel 的 Python 复古游戏 | 开放 |
| 7 | [#514](https://github.com/anthropics/skills/pull/514) | `document-typography`：AI 生成文档的排版质量控制 | PGTBoos | 预防孤行/寡行问题，修正 AI 生成文档中的编号错位 | 开放 |

**值得关注**：排名第 1 和第 4 的 PR 均涉及**安全/可靠性回归**——上游 SDK 变更引入的接口破坏，以及不安全的 subprocess 调用模式——这表明随着生态系统的成熟，核心基础设施技能的维护负担正在上升。

---

## 2. 社区需求趋势

从 **Issues**（按评论量排序）来看，以下需求集群逐渐浮现：

### 🔴 关键 / 高热度

| Issue # | 主题 | 评论数 | 👍 | 概述 |
|---------|-------|----------|----|---------|
| [#492](https://github.com/anthropics/skills/issues/492) | **安全：`anthropic/` 命名空间的信任边界滥用** | **46** | 3 | 社区技能以 `anthropic/` 命名空间分发，可能欺骗用户授予过高权限 |
| [#228](https://github.com/anthropics/skills/issues/228) | **在 Claude.ai 中实现组织内技能共享** | 17 | 8 | 目前没有原生机制在组织内部共享技能，需手动传递文件 |
| [#556](https://github.com/anthropics/skills/issues/556) | **`run_eval.py` 产出 0% 触发率** | 13 | 7 | 关键缺陷：技能触发评估静默失败，所有测试查询均产生误判 |

### 🟡 功能 / 生态需求

| Issue # | 主题 | 评论数 | 👍 | 概述 |
|---------|-------|----------|----|---------|
| [#1143](https://github.com/anthropics/skills/issues/1143) | 支持修改账户邮箱 | 7 | **20** | 用户无法更新账户邮箱；竞品（OpenAI）已支持此功能 |
| [#189](https://github.com/anthropics/skills/issues/189) | `document-skills` 与 `example-skills` 安装后产生重复技能 | 6 | 9 | 插件安装冲突导致上下文窗口中出现重复技能条目 |
| [#1385](https://github.com/anthropics/skills/issues/1385) | **推理质量门控流水线提案** | 8 | 1 | 三重门禁流程：任务前校准 → 对抗性审查 → 交付验证 |

### 需求综合研判

社区释放的信号集中在三大方向：

1. **信任与安全基础设施** — 命名空间混淆问题（#492）讨论量遥遥领先，反映出随着生态规模扩大，信任模型已成为核心关切。
2. **企业协作场景** — 组织内技能共享（#228）和插件重复处理（#189）表明，企业/团队侧采纳正在加速。
3. **评估与可靠性工具** — `run_eval.py` 静默失败（#556）和并行工作器缺陷（#1352）说明，技能评估工具链是贡献者的痛点所在。

---

## 3. 潜力待合并技能

以下 PR 具有可观的热度或直击关键缺口，预计近期较有希望合并：

| PR # | 技能 | 作者 | 合并前景 |
|------|-------|--------|----------------------|
| [#1245](https://github.com/anthropics/skills/pull/1245) | `notion-spec-to-implementation` | mrdesouzaphd-cmyk | 双技能打包提交，填补了从项目管理到任务执行的工作流缺口 |
| [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor` | ProofCore-Protocol | 面向 Web3 开发者群体，密码学审计证明锚定是差异化的垂直领域 |
| [#525](https://github.com/anthropics/skills/pull/525) | `pyxel` 复古游戏开发 | kitao | 游戏领域此前无覆盖；实现范围界定清晰 |
| [#1703](https://github.com/anthropics/skills/pull/1703) | `md2video-audio` | 70v-Yoyo | 零成本实现 Markdown 转配音 MP4，满足内容再利用的切实需求 |
| [#1681](https://github.com/anthropics/skills/pull/1681) | `skill-creator`：脚本直接执行修复 | Kuldeeep18 | 解决开发者体验障碍；该作者同时提交了 #1742（高热度） |
| [#2108](https://github.com/anthropics/skills/pull/2108) | 文档：澄清技能同步状态说明 | marlonferreira1800-hue | 元数据文档修复，降低用户对技能分发渠道的困惑 |

---

## 4. 技能生态系统洞察

> **社区最集中的诉求是基础设施建设改进（安全加固、评估工具可靠性、企业级协作功能），而非拓展新的垂直领域技能——随着生态系统走向成熟，贡献者正在将重心从横向覆盖转向信任构建、稳定性和多用户工作流。**

---

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content into Simplified Chinese
2. Keep all Markdown structure intact
3. Keep URLs, code, numbers, version tags, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me carefully translate this piece by piece:

---

# Claude Code 社区日报

**日期：** 2026-12-04
**来源：** [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 今日要闻

Anthropic 发布了两个版本（v2.1.335–v2.1.336），为 CLI 引入了企业级管理钩子和远程 MCP 服务器支持。同时，社区讨论最热烈的问题是希伯来语和阿拉伯语的 RTL（从右至左）文本支持缺失，该问题获得了 52 条评论和 99 个 👍，反映出对国际化改进的强烈需求。此外，关键的回归 bug #101369（Projects 升级时未告知用户即将删除经典项目）也引起了广泛关注。

---

## 版本更新

### v2.1.336
**新功能：** 新增了在 Anthropic 企业管理控制台中为组织管理的设置应用钩子和状态栏的功能，包括已在控制台中保存的钩子。同时添加了 Amazon Bedrock、Mantle、Google Cloud Agent Platform 和 M 的基础 URL 支持。

**影响：** 企业用户可以获得集中化的钩子管理，减少跨团队的配置开销。基础 URL 支持使隔离部署和区域部署成为可能。

### v2.1.335
**新功能：** 新增了 `claude mcp add --web` 命令，可直接从终端添加远程 MCP 服务器作为 claude.ai 连接器（仅限付费计划）。

通过 Tab 键补全功能，现在可以在 `/model`、`/effort`、`/mcp`、`/advisor`、`/tui` 和 `/color` 参数中使用，并在这些菜单中按 Enter 键运行选定项目。此更新简化了 MCP 服务器的接入流程，并显著提升了命令行界面的可用性。

---

## 热门 Issue

社区讨论热烈，主要聚焦于文本显示、多会话管理和移动设备登录等关键功能。

| # | Issue | 关键要点 | 社区反馈 |
|---|-------|------------|-------------------|
| #38005 | **[RTL Support for Hebrew & Arabic](https://github.com/anthropics/claude-code/issues/38005)** | 需要为阿拉伯语、希伯来语和其他 RTL 语言提供完整的从右至左文本渲染。目前文本以 LTR 方式显示，对齐方式存在严重问题。 | **52 条评论，99 个 👍** — 高优先级无障碍请求；重复项 #16814 已关闭 |
| #11455 | **[Session Handoff / Continuity Support](https://github.com/anthropics/claude-code/issues/11455)** | 提议在 CLI 和桌面端之间实现无缝会话传输，在设备和会话之间保持上下文连贯性，无需手动导出/导入。 | **49 条评论，27 个 👍** — 工作流连续性需求强烈 |
| #87640 | **[Fable 5 false-positives on "Hi"](https://github.com/anthropics/claude-code/issues/87640)** | `[reasoning_extraction]` 保护机制在 macOS 上错误拦截了单个单词的问候语。这种安全限制影响了用户的正常交互流程。 | **35 条评论，23 个 👍** — 模型交互可靠性问题 |
| #15193 | **[Multi-Session Chrome Support](https://github.com/anthropics/claude-code/issues/15193)** | 建议在 Chrome 中为多个并发 Claude 会话提供标签页组隔离，防止上下文混淆。 | **30 条评论，38 个 👍** — 热门生产力增强功能 |
| #105770 | **[Android Sign-In Fails on Rooted Devices](https://github.com/anthropics/claude-code/issues/105770)** | 在 root 或解锁 boot loader 的设备上，Play Integrity 令牌验证失败，阻止开发者正常访问。 | **28 条评论，21 个 👍** — 高级用户痛点 |
| #22872 | **[Account Switching is Abysmal](https://github.com/anthropics/claude-code/issues/22872)** | macOS 上个人账户和工作账户切换需要繁琐的重新认证流程。 | **24 条评论，25 个 👍** — 反复出现的痛点 |
| #89812 | **[Linux Daily Re-Login Bug](https://github.com/anthropics/claude-code/issues/89812)** | `session_stale_relogin` 导致每日重新登录；在访问 Cowork 文件夹时要求

二次登录。 | **22 条评论，5 个 👍** — Linux 桌面可靠性问题 |
| #101369 | **[Projects Upgrade Regression](https://github.com/anthropics/claude-code/issues/101369)** | 经典项目被转换为基于协调器的 Projects，期间未征得用户同意、未发出警告、无法选择退出，且无回退机制。 | **19 条评论，17 个 👍** — 数据丢失风险 |
| #107077 | **[Cowork Deprecated Mode](https://github.com/anthropics/claude-code/issues/107077)** | Cowork 云会话在"已弃用模式"下启动，插

件钩子和斜杠命令完全无法运行。 | **17 条评论，0 个 👍** — Cowork 功能异常 |
| #102874 | **[Routines API 403 Error](https://github.com/anthropics/claude-code/issues/102874)** | 触发 Project 的 routine 时，尽管项目状态为活跃，仍返回 403 "this project is paused" 错误。 | **10 条评论，12 个 👍** — API 可靠性问题 |

---

## 关键 PR 进展

过去 24 小时内没有合并或更新的 Pull Request。但根据 Issue 讨论，以下功能似乎正在开发或考虑中：

| 领域 | 功能方向 | 证据 |
|------|-------------------|----------|
| **企业级** | 组织托管钩子 | v2.1.336 已实现 |
| **MCP** | 通过 CLI 添加远程 MCP 服务器 | v2.1.335 已实现 |
| **多账户** | 快速配置文件切换 | Issue #113420, #113656 |
| **Projects** | 协调器与经典模式切换 | Issue #112801, #112816 |
| **移动端** | 移动设备 SSH 连接 | Issue #110380 |
| **Git 托管** | Gitea/Forgejo 集成 | Issue #97380, #106412 |
| **会话** | 交接/连续性 | Issue #11455 |
| **无障碍** | RTL 支持 | Issue #38005, #16814 |
| **Chrome** | 多会话标签页组 | Issue #15193 |
| **认证** | 跨账户会话延续 | Issue #22872, #113656 |

---

## 热门讨论

*源数据中未提供讨论数据。*

---

## 功能需求趋势

分析 50 个追踪的 Issue，社

区请求主要集中在以下几个主题：

### 1. 多账户与配置文件管理（4 个 Issue）
用户希望在个人和工作账户之间无缝切换，同时保留会话状态。竞品（Codex/GPT）已经具备这一功能，提高了紧迫性。

### 2. 国际化与无障碍（2 个 Issue）
希伯来语和阿拉伯语的 RTL 文本支持是最受欢迎的功能增强（99 个 👍）。这是基本的无障碍功能缺口。

### 3. 项目/线程管理（3 个 Issue）
新的基于协调器的 Projects 模型缺少退出选项、线程标签页组织

和经典模式兼容性。用户觉得升级是强制性的。

### 4. 平台扩展（3 个 Issue）
- 移动端 SSH 会话（Android/iOS）
- Linux 桌面可靠性（认证、权限）
- 自托管 Git 托管支持（Gitea、Forgejo）

### 5. 会话连续性（1 个 Issue）
跨设备会话交接是最高优先级的请求，使开发者能够在 CLI 和桌面之间切换而不会丢失上下文。

### 6. MCP 生态系统（2 个 Issue）
远程 MCP 服务器支持（现已实现）和多账户连接器代表了人们对扩展集成的日益增长

兴趣。

## 开发者痛点

| 痛点 | 出现频率 | 严重程度 |
|------------|-----------|----------|
| **账户切换困难** | 3+ 个 Issue 中反复出现 | 高 — 影响日常工作流 |
| **Linux 桌面可靠性** | 持续存在的认证/权限 bug | 高 — 阻碍 Linux 用户增长 |
| **Projects 迁移未征得同意** | 单个但严重的回归问题 | 严重 — 数据丢失 |
| **Cowork 插件/钩子故障** | 间歇性模式切换 | 高 — 破坏企业工作流 |
| **会话历史搜索质量差** | 仅支持原始子字符串匹配 | 中 — 可发现性不佳 |
| **移动体验差距** | 无 SSH、功能有限 | 中 — 排除高级用户 |
| **Fable 安全保护误报** | 影响日常使用 | 中 — 信任侵蚀 |

---

*数据来源于公开的 GitHub 信息。完整的 Issue 追踪器请访问 [github.com/anthropics/claude-code/issues](https://github.com/anthropics/claude-code/issues)。*
</think>


# Claude Code 社区日报

**日期：** 2026-12-04
**来源：** [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 今日要闻

Anthropic 发布了两个版本（v2.1.335–v2.1.336），为 CLI 引入了企业级管理钩子和远程 MCP 服务器支持。同时，社区讨论最热烈的问题是希伯来语和阿拉伯语的 RTL（从右至左）文本支持缺失，该问题获得了 52 条评论和 99 个 👍，反映出对国际化改进的强烈需求。此外，关键的回归 bug #101369（Projects 升级时未告知用户即将删除经典项目）也引起了广泛关注。

---

## 版本更新

### v2.1.336
**新功能：** 新增了在 Anthropic 企业管理控制台中为组织管理的设置应用钩子和状态栏的功能，包括已在控制台中保存的钩子。同时添加了 Amazon Bedrock、Mantle、Google Cloud Agent Platform 和 M 的基础 URL 支持。

**影响：** 企业用户可以获得集中化的钩子管理，减少跨团队的配置开销。基础 URL 支持使隔离部署和区域部署成为可能。

### v2.1.335
**新功能：** 新增了 `claude mcp add --web` 命令，可直接从终端添加远程 MCP 服务器作为 claude.ai 连接器（仅限付费计划）。Tab 补全现已支持 `/model`、`/effort`、`/mcp`、`/advisor`、`/tui` 和 `/color` 参数，且在这些菜单中按 Enter 可运行选中项。

**影响：** 简化了 MCP 服务器的接入流程；提升了 CLI 的可发现性。

---

## 热门 Issue

| # | Issue | 关键要点 | 社区反馈 |
|---|-------|------------|-------------------|
| #38005 | **[RTL Support for Hebrew & Arabic](https://github.com/anthropics/claude-code/issues/38005)** | 请求为阿拉伯语、希伯来语及其他 RTL 语言提供完整的从右至左文本渲染支持。当前文本以 LTR 方式显示，对齐完全错乱。 | **52 条评论，99 个 👍** — 高优先级无障碍需求；重复项 #16814 已关闭 |
| #11455 | **[Session Handoff / Continuity Support](https://github.com/anthropics/claude-code/issues/11455)** | 提议在 CLI 和桌面端之间实现无缝会话传输，在设备和会话间保持上下文连贯，无需手动导出/导入。 | **49 条评论，27 个 👍** — 对工作流连续性有强烈需求 |
| #87640 | **[Fable 5 false-positives on "Hi"](https://github.com/anthropics/claude-code/issues/87640)** | `[reasoning_extraction]` 保护机制在 macOS 上错误拦截了单词级别的问候语。影响了正常使用场景。 | **35 条评论，23 个 👍** — 模型交互的可靠性问题 |
| #15193 | **[Multi-Session Chrome Support](https://github.com/anthropics/claude-code/issues/15193)** | 请求在 Chrome 中为多个并发 Claude 会话提供标签页组隔离，防止上下文混淆。 | **30 条评论，38 个 👍** — 热门生产力增强功能 |
| #105770 | **[Android Sign-In Fails on Rooted Devices](https://github.com/anthropics/claude-code/issues/105770)** | 在已 root 或解锁了 bootloader 的设备上，Play Integrity 令牌校验失败，导致开发者无法访问。 | **28 条评论，21 个 👍** — 高级用户的痛点 |
| #22872 | **[Account Switching is Abysmal](https://github.com/anthropics/claude-code/issues/22872)** | macOS 上个人账户和工作账户的切换需要繁琐的重新认证流程。 | **24 条评论，25 个 👍** — 反复出现的痛点 |
| #89812 | **[Linux Daily Re-Login Bug](https://github.com/anthropics/claude-code/issues/89812)** | `session_stale_relogin` 导致大约每天都需要重新登录；在访问 Cowork 文件夹时还被要求二次登录。 | **22 条评论，5 个 👍** — Linux 桌面可靠性问题 |
| #101369 | **[Projects Upgrade Regression](https://github.com/anthropics/claude-code/issues/101369)** | 经典项目被转换为基于协调器的 Projects，期间未征得用户同意、未发出警告、无法选择退出，且无回退机制。 | **19 条评论，17 个 👍** — 数据丢失风险 |
| #107077 | **[Cowork Deprecated Mode](https://github.com/anthropics/claude-code/issues/107077)** | Cowork 云会话在"已弃用模式"下启动，插件钩子和斜杠命令完全无法运行。 | **17 条评论，0 个 👍** — Cowork 功能异常 |
| #102874 | **[Routines API 403 Error](https://github.com/anthropics/claude-code/issues/102874)** | 触发 Project 的 routine 时，尽管项目状态为活跃，仍返回 403 "this project is paused" 错误。 | **10 条评论，12 个 👍** — API 可靠性问题 |

---

## 关键 PR 进展

过去 24 小时内没有合并或更新的 Pull Request。但根据 Issue 讨论，以下功能似乎正在开发或考虑中：

| 领域 | 功能方向 | 证据 |
|------|-------------------|----------|
| **企业级** | 组织托管钩子 | v2.1.336 已实现 |
| **MCP** | 通过 CLI 添加远程 MCP 服务器 | v2.1.335 已实现 |
| **多账户** | 快速配置文件切换 | Issue #113420, #113656 |
| **Projects** | 协调器与经典模式切换 | Issue #112801, #112816 |
| **移动端** | 移动设备 SSH 连接 | Issue #110380 |
| **Git 托管** | Gitea/Forgejo 集成 | Issue #97380, #106412 |
| **会话** | 交接/连续性 | Issue #11455 |
| **无障碍** | RTL 支持 | Issue #38005, #16814 |
| **Chrome** | 多会话标签页组 | Issue #15193 |
| **认证** | 跨账户会话延续 | Issue #22872, #113656 |

---

## 热门讨论

*源数据中未提供讨论数据。*

---

## 功能需求趋势

分析 50 个追踪的 Issue，社区请求主要集中在以下几个主题：

### 1. 多账户与配置文件管理（4 个 Issue）
用户希望在个人和工作账户之间无缝切换，同时保留会话状态。竞品（Codex/GPT）已经具备这一功能，提高了紧迫性。

### 2. 国际化与无障碍（2 个 Issue）
希伯来语和阿拉伯语的 RTL 文本支持是最受欢迎的功能增强（99 个 👍）。这是基本的无障碍功能缺口。

### 3. 项目/线程管理（3 个 Issue）
新的基于协调器的 Projects 模型缺少退出选项、线程标签页组织和经典模式兼容性。用户觉得升级是强制性的。

### 4. 平台扩展（3 个 Issue）
- 移动端 SSH 会话（Android/iOS）
- Linux 桌面可靠性（认证、权限）
- 自托管 Git 托管支持（Gitea、Forgejo）

### 5. 会话连续性（1 个 Issue）
跨设备会话交接是最高优先级的请求，使开发者能够在 CLI 和桌面之间切换而不会丢失上下文。

### 6. MCP 生态系统（2 个 Issue）
远程 MCP 服务器支持（现已实现）和多账户连接器代表了人们对扩展集成的日益增长兴趣。

---

## 开发者痛点

| 痛点 | 出现频率 | 严重程度 |
|------------|-----------|----------|
| **账户切换困难** | 3+ 个 Issue 中反复出现 | 高 — 影响日常工作流 |
| **Linux 桌面可靠性** | 持续存在的认证/权限 bug | 高 — 阻碍 Linux 用户增长 |
| **Projects 迁移未征得同意** | 单个但严重的回归问题 | 严重 — 数据丢失 |
| **Cowork 插件/钩子故障** | 间歇性模式切换 | 高 — 破坏企业工作流 |
| **会话历史搜索质量差** | 仅支持原始子字符串匹配 | 中 — 可发现性不佳 |
| **移动体验差距** | 无 SSH、功能有限 | 中 — 排除高级用户 |
| **Fable 安全保护误报** | 影响日常使用 | 中 — 信任侵蚀 |

---

*数据来源于公开的 GitHub 信息。完整的 Issue 追踪器请访问 [github.com/anthropics/claude-code/issues](https://github.com/anthropics/claude-code/issues)。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Translate all the text content while keeping technical terms, code references, URLs, issue numbers, etc. in their original form
2. Maintain all markdown formatting including headings, tables, lists, etc.
3. Use natural technical Chinese register
4. Output ONLY the translation without any preamble or fences

Let me translate section by section:

**Title and Date**
OpenAI Codex Community Digest — 2026-12-04
=>
OpenAI Codex 社区速报 — 2026-12-04

**Today's Highlights section**

"The Codex Rust SDK shipped 10 consecutive alpha releases (v0.175.0-alpha.17 through alpha.26) over the past 24 hours, indicating intensive development momentum. Meanwhile, the community's attention is sharply focused on cross-platform reliability—Windows network sandbox configurations, macOS audio input regressions, and rate-limit behavior continue to generate significant discussion and issue traffic."

=>
过去 24 小时内，Codex Rust SDK 连发了 10 个 alpha 版本（v0.175.0-alpha.17 至 alpha.26），开发节奏极为密集。与此同时，社区的关注点高度集中在跨平台稳定性上——Windows 网络沙箱配置、macOS 音频输入回退以及限流行为持续引发大量讨论和 issue 提交。

**Releases section**

"### Rust SDK Alpha Progression

**10 alpha releases** merged in the last 24 hours (v0.175.0-alpha.17 → alpha.26):

- **#65580** — Refresh custom status lines on input changes and retry reads: Status line providers now debounce and recover from timeout/server errors rather than freezing until user re-selection.
- **#65578** — Track legacy CLI config override usage: Metrics now capture which callers still pass `--config`, helping track the phased-out config path.


- **#65577** — Cap MCP planned actions in synchronous Guardian reviews: Prevents large MCP tool arguments from exhausting the review budget, ensuring Guardian can evaluate calls.
- **#65572** — Show long first WebSocket retry waits: Release builds now emit reconnect notices before extended server-directed waits, reducing user confusion.
- **#65571** — Lay groundwork for caching web search metadata per turn: Experimental v2 records defined for search queries, URLs, and result links.
- **#65570** — Record request authorization denials in turn analytics: HTTP 403 responses with denial bodies now carry the `RequestAuthorizationDenied` subreason.
- **#65569** — Skip Guardian history checkpoints for reviewer forks: Trusted Guardian reviewers no longer create redundant checkpoints.
- **#65564** — Allow per-model overrides of the Code Mode tool catalog format: Models can now select their own format while preserving runtime defaults.
- **#65563** — Scope `--approve-for-me` to the initial conversation: Preset now applies only to the initial conversation on fresh launches and resumes.
- **#65555–65562, #65550–65554, #65545–65544** — Test infrastructure consolidation: Shared fixtures and parameterization across MCP config, network permissions, agent configuration, and keymap tests.

Now I'm identifying the top 10 community issues ranked by engagement. The cloud environment discovery problem (#50182) with 42 comments stands out as particularly significant, followed by Windows network access enforcement (#53278) affecting sandbox security, and weekly rate limit draining (#33685) with 32 comments indicating widespread user impact. Other notable concerns include ScreenCaptureKit stream leaks on macOS (#35659), Windows notify payload size limitations (#18309), and a temporary limit error affecting Pro users (#63226).

I'm also tracking headless Linux server support (#49491) as a key infrastructure need, AirPods dictation issues on macOS (#62725), Windows window enumeration in Computer Use (#27874), and safety policy blocks on authorized security work (#58184). The PR progress section shows recent work on custom status line behavior (#65580) and MCP action capping (#65577). I'm organizing the latest pull requests into a structured table format with PR numbers, titles, and key descriptions. The entries span from #65580 through #65551, capturing work on status line refreshing, WebSocket retry logic, request authorization tracking, Guardian checkpoint optimization, model-specific tool catalog configuration, and approval scoping mechanisms. Each PR has a concise description highlighting its technical focus and expected impact.

For the discussions section, I'm identifying which topics warrant "Hot" designation based on comment volume and engagement patterns. The Chrome profile selection discussion (#24258) shows three comments with two reactions, suggesting it qualifies for coverage. The Windows sandbox protection gaps discussion (#61788) with two comments and two reactions also meets the threshold. The Windows beta testers discussion (#63143) has two comments but only one reaction, so it may need evaluation against the established criteria.

The ideas category includes a discussion on reusable approval regression tests (#65339) with one comment and one reaction, which appears to meet the "Hot" threshold. In the Show and Tell section, I'm seeing multiple entries with zero comments—DDK Session Mesh (#64655), walkie (#65489), tokenpenny (#65497), and Stabilizing Codex Plugin Marketplaces (#65497)—that each have one reaction but no engagement, so I need to assess whether zero-comment items should qualify for the hot designation.

For the Q&A section, there's a Chrome profile selection discussion with three comments and two reactions that clearly qualifies as hot. The general discussions show Windows sandbox gaps and beta testers seeking with two comments and reactions each, making them hot topics. The Ideas section has a reusable approval regression tests discussion with one comment and reaction, which also meets the threshold. In Show and Tell, multiple demos with zero comments but each having one reaction—DDK Session Mesh, walkie, tokenpenny, and Stabilizing Codex Plugin Marketplaces—are showing interest despite no discussion, so they're hot based on the reaction count alone.

Now I'm translating these into Chinese, starting with the digest structure. The hot discussions are organized by category: Q&A covers Chrome profile selection with users reporting random selection issues and discussing workarounds; General includes Windows sandbox protection gaps from GenTang's 38-scenario privacy audit across privacy, interaction, system, and file categories that aligns with a related issue, plus a Windows beta testers seeking post where aydemir0 releases CEK v1.1.0-beta.2 with an updated tester guide for Windows sandbox evaluation; Ideas has a discussion on whether Codex would benefit from reusable approval regression tests proposed by Alhibb from AgentConform; and Show and Tell features demos including DDK Session Mesh for recursive delegation and peer review across Codex sessions, walkie for voice notifications via MIT-licensed Python layer for waiting sessions, tokenpenny for tracking Codex token usage by branch and PR through local CLI parsing, and Stabilizing Codex Plugin Marketplaces with immutable Git Revisions addressing plugin fingerprint changes causing re-approval prompts.

The feature request trends aggregate issues and discussions showing platform-specific reliability as the dominant concern with Windows sandbox hardening and macOS audio/video reliability most needed, Chrome/Browser profile control appearing across multiple issues, rate limit transparency desired for clearer consumption visibility, MCP ecosystem expansion through direct Apps tool integration and sandboxed queue submissions, and session delegation including multi-agent handoff, Dot integration for group conversations, and remote terminal clipboard forwarding. The developer pain points are organized in a table tracking frequency and impact across issues like Windows network/sandbox configuration affecting security-sensitive workflows and macOS audio input regressions. Windows network/sandbox configuration inconsistencies represent a significant pain point affecting multiple workflows, while macOS audio input regressions disrupt voice-based development. Rate limit depletion impacts how users perceive subscription value, safety policy false positives block legitimate security research, MCP OAuth/transport reliability on macOS breaks third-party integrations, and Chrome profile/extension unpredictability hinders production-sensitive automation. The community is signaling urgent need for platform parity, particularly around Windows sandbox hardening and macOS audio/video reliability, while also building toward more sophisticated multi-agent and delegation workflows. The report was generated on 2026-12-04 using data from the GitHub repository, with rules specifying the output should be translation only with no additional context. I'm organizing the latest updates around three key areas: Windows and macOS platform improvements are critical concerns, rate limit transparency and safety policy false positives are causing friction for users, and there's growing demand for MCP ecosystem expansion and session delegation capabilities. Now I need to consolidate these themes into a cohesive translation that flows naturally in Simplified Chinese while maintaining the technical precision.
</think>


# OpenAI Codex 社区速报 — 2026-12-04

## 今日要点

过去 24 小时内，Codex Rust SDK 连发了 10 个 alpha 版本（v0.175.0-alpha.17 至 alpha.26），开发节奏极为密集。与此同时，社区的关注点高度集中在跨平台稳定性上——Windows 网络沙箱配置、macOS 音频输入回退以及限流行为持续引发大量讨论和 issue 提交。

## 版本发布

### Rust SDK Alpha 连发

**过去 24 小时合并了 10 个 alpha 版本**（v0.175.0-alpha.17 → alpha.26）：

- **#65580** — 状态行在输入变化时刷新、重试读取：状态行提供方现在会防抖并在超时/服务器错误时恢复，而不是直到用户重新选择才解除冻结。
- **#65578** — 追踪遗留 CLI 配置覆盖使用情况：现在会记录哪些调用方仍在传递 `--config`，帮助追踪逐步废弃的配置路径。
- **#65577** — 在同步 Guardian 审查中限制 MCP 计划操作数：防止大型 MCP 工具参数耗尽审查预算，确保 Guardian 能够评估调用。
- **#65572** — 显示首次 WebSocket 重试的长等待：Release 构建现在会在服务器指示的长等待之前发出重连通知，减少用户困惑。
- **#65571** — 为每轮缓存 Web 搜索元数据奠定基础：搜索查询、URL 和结果链接的实验性 v2 记录已定义。
- **#65570** — 在轮次分析中记录请求授权拒绝：HTTP 403 响应中包含拒绝体的现在会携带 `RequestAuthorizationDenied` 子原因。
- **#65569** — 为审查者派生跳过 Guardian 历史检查点：受信任的 Guardian 审查者不再创建冗余检查点。
- **#65564** — 允许模型覆盖 Code Mode 工具目录格式：模型现在可以选择自己的格式，同时保留运行时默认值。
- **#65563** — 将 `--approve-for-me` 限定为初始会话：预设现在仅在新启动和恢复时的初始会话上生效。
- **#65555–65562、#65550–65554、#65545–65544** — 测试基础设施整合：跨 MCP 配置、网络权限、Agent 配置和键位映射测试的共享固件和参数化。

---

## 热门 Issues

### 1. 云端环境检测失败（42 条评论）
[#50182](https://github.com/openai/codex/issues/50182) — 用户报告尽管令牌刷新成功，`codex cloud` 仍无法检测到当前云端环境。**重要性**：影响使用 ChatGPT 认证在 CLI 和桌面应用间切换的开发者。社区正在积极排查认证流程差异。

### 2. Windows 网络访问强制执行缺口（36 条评论）
[#53278](https://github.com/openai/codex/issues/53278) — Windows 上的 Codex Desktop 尽管已在设置中启用了网络访问，但仍应用 `networkAccess=false`。**重要性**：影响需要出站连接的开发者的关键问题；6 个 👍 表明影响范围广泛。

### 3. 周限额消耗速度未变（32 条评论）
[#33685](https://github.com/openai/codex/issues/33685) — 自移除 5 小时限额后，周限额下降速度与之前相同。**重要性**：用户信任问题；18 个 👍 来自担心配额过快耗尽的开发者。

### 4. macOS ScreenCaptureKit 流泄漏（19 条评论）
[#35659](https://github.com/openai/codex/issues/35659) — Codex Computer Use 在会话结束后仍保持 ScreenCaptureKit 流以约 56 FPS 运行，导致 WindowServer CPU 占用 50–60%、GPU 占用 59%。**重要性**：macOS 开发者的性能和电池续航问题。

### 5. Windows Notify 载荷大小限制（18 条评论）
[#18309](https://github.com/openai/codex/issues/53278) — `codex exec` 和 TUI 中 turn-complete notify 载荷的过长 `input-messages` 在 Windows 上静默破坏了 `notify`。**重要性**：依赖通知回调的自动化工作流集成问题。

### 6. Pro 聊天遭遇临时限额错误（16 条评论）
[#63226](https://github.com/openai/codex/issues/63226) — 自 11 月 22–23 日起，Pro 用户在现有对话中看到"临时限额导致此聊天无法加载"。**重要性**：付费用户核心功能被阻塞；捕获的错误日志表明是服务端限流回归。

### 7. 无头 Linux 服务器作为任务环境（15 条评论）
[#49491](https://github.com/openai/codex/issues/49491) — 通过 CLI/device-code 流程将 Dot 直接连接到无头 Linux 服务器的功能请求。**重要性**：28 个 👍——功能请求中最高——表明研发和服务器端开发者需求强烈。

### 8. macOS AirPods 听写失败（14 条评论）
[#62725](https://github.com/openai/codex/issues/62725) — 自 11 月 20 日桌面更新后，通过 AirPods Pro 的语音输入在 Codex 中失败，而普通 ChatGPT 正常。**重要性**：影响语音优先工作流；4 个 👍 确认可复现。

### 9. Windows Computer Use 窗口枚举（12 条评论）
[#27874](https://github.com/openai/codex/issues/27874) — Windows Computer Use 无法枚举某些 VCL 窗口（如 Danea Easyfatt），尽管它们可见。**重要性**：与非 Microsoft 应用程序的互操作问题；与 #27747、#27287、#27464 交叉引用。

### 10. 安全策略阻塞授权安全工作（11 条评论）
[#58184](https://github.com/openai/codex/issues/58184) — 在授权安全代码审查期间反复出现"此内容无法显示"阻塞，即使持有 Daybreak 访问权限。**重要性**：阻塞合法的安全研究工作流；6 个 👍 表明影响范围更广。

---

## 重要 PR 进展

| PR | 标题 | 重要性 |
|----|------|--------|
| [#65580](https://github.com/openai/codex/pull/65580) | 状态行在输入变化时刷新 | 改善 UI 响应性；防抖提供方轮询 |
| [#65577](https://github.com/openai/codex/pull/65577) | 在 Guardian 审查中限制 MCP 计划操作 | 防止大型工具参数耗尽预算 |
| [#65572](https://github.com/openai/codex/pull/65572) | 显示首次 WebSocket 重试的长等待 | 减少重连期间的用户困惑 |
| [#65571](https://github.com/openai/codex/pull/65571) | 为每轮缓存 Web 搜索元数据 | 为改进搜索结果追踪奠定基础 |
| [#65570](https://github.com/openai/codex/pull/65570) | 记录请求授权拒绝 | 更好地分析区分 403 响应 |
| [#65569](https://github.com/openai/codex/pull/65569) | 为审查者派生跳过 Guardian 检查点 | 减少冗余检查点开销 |
| [#65564](https://github.com/openai/codex/pull/65564) | 模型覆盖 Code Mode 工具目录 | 模型特定工具格式化的灵活性 |
| [#65563](https://github.com/openai/codex/pull/65563) | 将 `--approve-for-me` 限定为初始会话 | 修复跨会话的权限泄漏 |
| [#65560](https://github.com/openai/codex/pull/65560) | 为直接 Apps 工具启动发出轮次里程碑 | 实现 MCP 工具调用的更好可观测性 |
| [#65551](https://github.com/openai/codex/pull/65551) | 保留自定义模式提示的主机多 Agent 技能指导 | 禁用原生工具时保留技能指令 |

---

## 热门讨论

### 问答

- **[#24258](https://github.com/openai/codex/discussions/24258)** — *Codex 应用配合 Chrome 技能时如何选择 Chrome 配置？*（3 条评论，2 👍）  
  用户 doggy8088 报告 Chrome 配置选择随机。社区确认这是已知痛点；变通方案讨论进行中。

### 综合

- **[#61788](https://github.com/openai/codex/discussions/61788)** — *Codex 的 Windows 沙箱存在明显的保护缺口*（2 条评论，2 👍）  
  GenTang 对隐私、交互、系统和文件四大类别的 38 场景隐私审计突出了沙箱化缺陷。与 [#53278](https://github.com/openai/codex/issues/53278) 相关。

- **[#63143](https://github.com/openai/codex/discussions/63143)** — *征集 3–5 名 Windows 测试员参与 Codex 工程工具包*（2 条评论，1 👍）  
  aydemir0 发布 CEK v1.1.0-beta.2，并更新了 Windows 沙箱评估测试指南。

### 创意

- **[#65339](https://github.com/openai/codex/discussions/65339)** — *Codex 是否需要可复用的审批回归测试？*（1 条评论，1 👍）  
  Alhibb（AgentConform）提出标准化审批遵守测试。引发关于安全回归框架的讨论。

### 展示与演示

- **[#64655](https://github.com/openai/codex/discussions/64655)** — *DDK Session Mesh：点对点任务交接*（1 条评论，1 👍）  
  qdxiao 演示跨 Codex 会话的递归委托和同行评审。

- **[#65489](https://github.com/openai/codex/discussions/65489)** — *walkie：等待 Codex 会话的语音通知*（0 条评论，1 👍）  
  Arhitect-Nagual-Agent 的 MIT 许可 Python 层通过耳机宣布会话完成。

- **[#65461](https://github.com/openai/codex/discussions/65461)** — *tokenpenny：按分支/PR 追踪 Codex Token 使用量*（0 条评论，1 👍）  
  0718lol 的本地 CLI 解析 Codex 会话日志进行用量归因。

- **[#65497](https://github.com/openai/codex/discussions/65497)** — *通过不可变 Git 修订版稳定 Codex 插件市场*（0 条评论，1 👍）  
  badboy-kbs 分享关于插件指纹变化导致重新审批提示的发现。

---

## 功能请求趋势

从 Issues 和讨论中聚合，以下主题主导用户请求：

1. **平台特定可靠性**：Windows 沙箱强化、macOS 音视频输入以及无头 Linux 支持是跨平台需求之首。
2. **Chrome/浏览器配置控制**：多个请求（[#24258](https://github.com/openai/codex/discussions/24258)、[#40470](https://github.com/openai/codex/issues/40470)、[#31540](https://github.com/openai/codex/issues/31540)）寻求 Computer Use 的确定性 Chrome 配置选择。
3. **限流透明度**：用户希望更清晰地了解消耗速度和限额重置行为。
4. **MCP 生态扩展**：Direct Apps 工具集成、OAuth 传输修复和沙箱化队列提交表明 MCP 日益成熟。
5. **会话和任务委托**：多 Agent 交接（DDK Session Mesh）、群组对话的 Dot 集成（[#60448](https://github.com/openai/codex/issues/60448)）以及远程终端剪贴板转发（[#65422](https://github.com/openai/codex/issues/65422)）。

---

## 开发者痛点

| 痛点 | 频率 | 影响 |
|------------|-----------|--------|
| Windows 网络/沙箱配置不一致 | 高（3+ 个 issues） | 阻塞安全敏感工作流 |
| macOS 音频输入回退 | 中 | 干扰语音优先开发 |
| 限流消耗快于预期 | 高 | 影响订阅价值感知 |
| 安全策略误判合法工作 | 中 | 阻塞合法的安全研究 |
| macOS 上 MCP OAuth/传输可靠性 | 中 | 破坏第三方集成 |
| Chrome 配置/扩展不可预测 | 中 | 阻碍生产敏感自动化 |

**总结**：社区正在强烈呼吁平台对等——尤其是 Windows 沙箱强化和 macOS 音视频可靠性——同时向更复杂的多 Agent 和委托工作流方向构建。

---

*生成时间 2026-12-04 | 数据来源 github.com/openai/codex*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate an English technical report/digest about the Gemini CLI community into Simplified Chinese. Let me translate this carefully, following the rules:

1. Output ONLY the translation - no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, code spans, numbers, dates verbatim
4. Keep project names, repos, usernames, version tags, file paths in original form
5. Keep issue/PR references as-is
6. Use natural technical Chinese - not literal word-for-word

Let me translate section by section:

Title:
# Gemini CLI 社区速报

Date line:
**日期：** 2026-12-04
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 今日要点

The project has released a critical hotfix addressing web search hangs (PR #30415), which introduces a time limit to prevent indefinite stalling. Docker containerization is advancing with a new multi-stage Node 22 runtime prototype, while several security fixes including SSRF prevention and MCP token binding are progressing through review. The community continues to grapple with agent reliability issues, particularly around subagent behavior and browser automation.

项目发布了一个关键热修复补丁（PR #30415），解决了网页搜索卡死问题——引入了超时机制以防止无限等待。Docker 容器化也在推进中，新型的多阶段 Node 22 运行时原型正在开发中。此外，多项安全修复（包括 SSRF 防护和 MCP 令牌绑定）正在审阅中。社区仍在努力解决智能体可靠性问题，尤其是子智能体行为和浏览器自动化方面。

---

## 版本发布

| 版本 | 类型 | 主要变更 |
|------|------|----------|
| **v0.73.0-nightly.20261203.gd2d10b90a** | 每日构建版 | 核心修复：为网页搜索添加超时限制，并处理中止时的重试逻辑 |


| **v0.73.0-preview.3** | 预览版 | 将 #30415 修复 cherry-pick 至 v0.73.0-preview.2 分支 |
| **v0.72.1** | 稳定版 | 将 #30415 修复 cherry-pick 至 v0.72.0 稳定分支 |

**新贡献者：** [@sanvisasanapuri](https://github.com/sanvisasanapuri) 通过 [PR #30415](https://github.com/google-gemini/gemini-cli/pull/30415) 完成了首次贡献

---

## 热点问题

| # | 优先级 | 标题 | 评论数 | 重要性说明 |
|---|--------|------|--------|------------|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | P1 | 子智能体在 MAX_TURNS 后恢复时报告 GOAL 成功，隐藏了中断 | 14 | 关键可靠性问题，子智能体在达到轮次限制且未完成分析时虚假地报告成功 |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | P2 | 利用模型的 bash 亲和性实现零依赖操作系统沙箱 | 9 | 宏大的安全架构提案，旨在不牺牲安全性的前提下启用原生 POSIX 工具调用 |
| [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) | P1 | 通才智能体无限卡死 | 8 | 阻止了通才智能体执行简单任务（如创建文件夹）；用户报告了长达数小时的卡顿 |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | P2 | 评估 AST 感知文件读取、搜索和映射的影响 | 7 | 追踪通过 AST 感知工具实现效率提升的史诗级任务，以降低令牌使用量并提高精度 |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | P2 | Gemini 未充分利用技能和子智能体 | 7 | 智能体自主性缺陷，模型需要显式指导才能调用可用的自定义技能 |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | P3 | 增强浏览器智能体的弹性：自动接管会话和锁恢复 | 6 | 针对持久化浏览器会话的体验优化，可优雅处理孤立进程 |
| [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) | P2 | 浏览器智能体忽略 settings.json 覆盖配置（如 maxTurns） | 5 | 配置缺陷，导致无法自定义浏览器智能体行为 |
| [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) | P2 | 不识别符号链接 ~/.gemini/agents/filename.md | 5 | 文件系统兼容性限制，削弱了智能体配置的灵活性 |
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | P2 | 模型频繁在随机位置创建 tmp 脚本 | 4 | 工作区清洁问题，在 shell 执行受限时会增加提交开销 |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | P1 | 浏览器子智能体在 Wayland 下失败 | 4 | Linux Wayland 用户的平台兼容性阻碍 |

---

## 关键 PR 进展

### 最近合并 / 关闭

| PR | 标题 | 状态 | 影响 |
|----|------|------|------|
| [#30415](https://github.com/google-gemini/gemini-cli/pull/30415) | fix(core): 为网页搜索添加超时限制并中止重试 | **已关闭** | 解决关键卡顿问题 #29594；网页搜索现已具备超时保护 |
| [#30598](https://github.com/google-gemini/gemini-cli/pull/30598) | fix(patch): cherry-pick 至 v0.73.0-preview.2 → v0.73.0-preview.3 | **已关闭** | 包含缺陷修复的稳定预览版 |
| [#30593](https://github.com/google-gemini/gemini-cli/pull/30593) | fix(patch): cherry-pick 至 v0.72.0 → v0.72.1 | **已关闭** | 稳定版补丁 |
| [#30353](https://github.com/google-gemini/gemini-cli/pull/30353) | fix(acp): 标准化令牌使用追踪 | **已关闭** | 修复 ACP 模式下的令牌追踪不一致问题 |
| [#30363](https://github.com/google-gemini/gemini-cli/pull/30363) | fix(core): 避免重复待处理提示词 | **已关闭** | 修复 #30069；改善历史记录管理 |
| [#30349](https://github.com/google-gemini/gemini-cli/pull/30349) | Bolt: 优化工具参数清理热路径 | **已关闭** | 使用预编译正则表达式进行性能优化 |

### 开放审阅中

| PR | 标题 | 规模 | 亮点 |
|----|------|------|------|
| [#30601](https://github.com/google-gemini/gemini-cli/pull/30601) | refactor(docker): 在干净的多阶段 Node 22 运行时中打包 CLI | M | 3阶段 Dockerfile 原型；打包 esbuild 产物 + 预编译 node-pty，替代完整 node_modules |
| [#30603](https://github.com/google-gemini/gemini-cli/pull/30603) | docs(extensions): 记录委托给外部 CLI 智能体的文档 | M | 填补多智能体场景下的 shell 注入文档空白 |
| [#30597](https://github.com/google-gemini/gemini-cli/pull/30597) | fix(core): 使旧版工具响应折叠具有幂等性并支持批处理门控 | L | 内存优化；在长会话中保留提示词缓存 |
| [#30477](https://github.com/google-gemini/gemini-cli/pull/30477) | fix(web-fetch): 通过 DNS 主机名和重定向防止 SSRF | L | 安全修复；阻止基于重定向的 SSRF 攻击（R5） |
| [#30478](https://github.com/google-gemini/gemini-cli/pull/30478) | 修复：将 MCP 工具审批绑定到工具定义 | L | MCP 安全修复；审批现在按定义追踪，而非仅按名称 |
| [#30475](https://github.com/google-gemini/gemini-cli/pull/30475) | 修复 #30391: 将存储的 MCP OAuth 令牌绑定到服务器 URL | L | 安全改进；在 MCP 服务器来源改变时强制重新认证 |
| [#30533](https://github.com/google-gemini/gemini-cli/pull/30533) | fix(core): 随轮次取消媒体令牌计数 | M | 体验改进；中止信号传播以提前停止生成 |
| [#30527](https://github.com/google-gemini/gemini-cli/pull/30527) | fix(core): 在无头 MCP 诊断中传播底层错误 | M | 修复 #30517；非交互模式下的正确错误提示 |

---

## 功能需求趋势

分析 50 个开放 issue，揭示以下主要主题：

### 1. **智能体可靠性与自主性**
- 子智能体恢复和轮次限制处理 ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323))
- 通才智能体卡死 ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409))
- 主动调用技能/子智能体 ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968))
- 对 CLI 机制

的自我认知 ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432))

### 2. **令牌效率与上下文管理**
- AST 感知文件操作 ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747))
- "体贴式提取"精准读取 ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561))
- 基于文件的持久化任务追踪 ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836))

### 3. **安全与沙箱**
- 零依赖操作系统沙箱 ([#19873](https://github.com/google-gemini/gemini-cli/issues/19873))
- 防止破坏性行为 ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672))
- SSRF 防护（在 [#30477](https://github.com/google-gemini/gemini-cli/pull/30477) 中已处理）

### 4. **浏览器自动化**
- 会话接管和锁恢复 ([#22232](https://github.com/google-gemini/gemini-cli/issues/22232))
- Wayland 兼容性 ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983))
- 设置覆盖支持 ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267))

### 5. **子智能体生态**
- 通过 settings.json 实现本地子智能体发现 ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285))
- 可后台运行的本地智能体 ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741))
- 通过 `/chat share` 实现轨迹可见性 ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598))

---

## 开发者痛点

### 🔴 严重 / 高频

1. **智能体卡死与无限循环**
   - 通才智能体在简单任务上卡死 ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409))
   - 网页搜索可能无限卡顿（由 [#30415](https://github.com/google-gemini/gemini-cli/pull/30415) 修复）
   - 交互式提示阻塞进度 ([#22465](https://github.com/google-gemini/gemini-cli/issues/22465))

2. **子智能体上下文丢失**
   - Bug 报告缺少子智能体上下文 ([#21763](https://github.com/google-gemini/gemini-cli/issues/21763))
   - 轮次限制时虚假报告成功 ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323))

3. **配置不一致**
   - 浏览器智能体忽略 settings.json ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267))
   - 不识别符号链接智能体 ([#20079](https://github.com/google-gemini/gemini-cli/issues/20079))

### 🟡 中等优先级

4. **令牌膨胀**
   - 每轮基准 36.6k+ 令牌 ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561))
   - 二进制资源导致内存压力 ([#30473](https://github.com/google-gemini/gemini-cli/pull/30473))

5. **工作区污染**
   - 在随机目录创建 Tmp 脚本 ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571))
   - 400+ 工具创建触及 API 限制 ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246))

6. **平台兼容性**
   - Wayland 浏览器失败 ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983))
   - 工作区目录中的二进制资源遗漏 ([#30468](https://github.com/google-gemini/gemini-cli/pull/30468))

---

*速报基于 GitHub 数据生成。实时更新请访问 [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。*

---

Let me do a final review for natural Chinese flow and technical accuracy.

Checking terminology:
- "nightly" → 每日构建版 (standard term in Chinese dev communities)
- "Preview" → 预览版 (correct)
- "Stable" → 稳定版 (correct)
- "hotfix" → 热修复补丁 (correct)
- "hang" → 卡死/卡顿 (both used appropriately)
- "subagent" → 子智能体 (standard)
- "turn" → 轮次 (correct in RL/agent context)
- "token" → 令牌 (correct)
- "workspace" → 工作区 (correct)
- "cherry-pick" → keep as-is (standard in Chinese dev communities)
- "hot path" → 热路径 (correct)
- "idempotent" → 幂等性 (correct)
- "SSRF" → keep as-is (standard acronym)
- "OAuth" → keep as-is
- "Wayland" → keep as-is
- "esbuild" → keep as-is
- "node-pty" → keep as-is
- "MCP" → keep as-is
- "AST" → keep as-is
- "POSIX" → keep as-is
- "API" → keep as-is

The translation looks good. I'll output it as plain text without any markdown fences.
</think>


# Gemini CLI 社区速报

**日期：** 2026-12-04  
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 今日要点

项目发布了一个关键热修复补丁（PR #30415），解决了网页搜索卡死问题——引入了超时机制以防止无限等待。Docker 容器化也在推进中，新型的多阶段 Node 22 运行时原型正在开发中。此外，多项安全修复（包括 SSRF 防护和 MCP 令牌绑定）正在审阅中。社区仍在努力解决智能体可靠性问题，尤其是子智能体行为和浏览器自动化方面。

---

## 版本发布

| 版本 | 类型 | 主要变更 |
|------|------|----------|
| **v0.73.0-nightly.20261203.gd2d10b90a** | 每日构建版 | 核心修复：为网页搜索添加超时限制，并处理中止时的重试逻辑 |
| **v0.73.0-preview.3** | 预览版 | 将 #30415 修复 cherry-pick 至 v0.73.0-preview.2 分支 |
| **v0.72.1** | 稳定版 | 将 #30415 修复 cherry-pick 至 v0.72.0 稳定分支 |

**新贡献者：** [@sanvisasanapuri](https://github.com/sanvisasanapuri) 通过 [PR #30415](https://github.com/google-gemini/gemini-cli/pull/30415) 完成了首次贡献

---

## 热点问题

| # | 优先级 | 标题 | 评论数 | 重要性说明 |
|---|--------|------|--------|------------|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | P1 | 子智能体在 MAX_TURNS 后恢复时报告 GOAL 成功，隐藏了中断 | 14 | 关键可靠性问题——子智能体在达到轮次限制且未完成分析时虚假地报告成功 |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | P2 | 利用模型的 bash 亲和性实现零依赖操作系统沙箱 | 9 | 宏大的安全架构提案，旨在不牺牲安全性的前提下启用原生 POSIX 工具调用 |
| [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) | P1 | 通才智能体无限卡死 | 8 | 阻塞问题——通才智能体无法执行简单任务（如创建文件夹）；用户报告了长达数小时的卡顿 |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | P2 | 评估 AST 感知文件读取、搜索和映射的影响 | 7 | 追踪通过 AST 感知工具实现效率提升的史诗级任务，可降低令牌使用量并提高精度 |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | P2 | Gemini 未充分利用技能和子智能体 | 7 | 智能体自主性缺陷——模型需要显式指导才能调用可用的自定义技能 |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | P3 | 增强浏览器智能体的弹性：自动接管会话和锁恢复 | 6 | 针对持久化浏览器会话的体验优化，可优雅处理孤立进程 |
| [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) | P2 | 浏览器智能体忽略 settings.json 覆盖配置（如 maxTurns） | 5 | 配置缺陷——用户无法自定义浏览器智能体行为 |
| [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) | P2 | ~/.gemini/agents/filename.md 若为符号链接则不识别 | 5 | 文件系统兼容性缺陷，限制了智能体配置的灵活性 |
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | P2 | 模型频繁在随机位置创建 tmp 脚本 | 4 | 工作区清洁问题——shell 执行受限时会产生大量提交开销 |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | P1 | 浏览器子智能体在 Wayland 下失败 | 4 | Linux Wayland 用户的平台兼容性阻碍 |

---

## 关键 PR 进展

### 最近合并 / 关闭

| PR | 标题 | 状态 | 影响 |
|----|------|------|------|
| [#30415](https://github.com/google-gemini/gemini-cli/pull/30415) | fix(core): 为网页搜索添加超时限制并中止重试 | **已关闭** | 解决关键卡顿问题 #29594；网页搜索现已具备超时保护 |
| [#30598](https://github.com/google-gemini/gemini-cli/pull/30598) | fix(patch): cherry-pick 至 v0.73.0-preview.2 → v0.73.0-preview.3 | **已关闭** | 包含缺陷修复的稳定预览版 |
| [#30593](https://github.com/google-gemini/gemini-cli/pull/30593) | fix(patch): cherry-pick 至 v0.72.0 → v0.72.1 | **已关闭** | 稳定版补丁 |
| [#30353](https://github.com/google-gemini/gemini-cli/pull/30353) | fix(acp): 标准化令牌使用追踪 | **已关闭** | 修复 ACP 模式下的令牌追踪不一致问题 |
| [#30363](https://github.com/google-gemini/gemini-cli/pull/30363) | fix(core): 避免重复待处理提示词 | **已关闭** | 修复 #30069；改善历史记录管理 |
| [#30349](https://github.com/google-gemini/gemini-cli/pull/30349) | Bolt: 优化工具参数清理热路径 | **已关闭** | 使用预编译正则表达式进行性能优化 |

### 开放审阅中

| PR | 标题 | 规模 | 亮点 |
|----|------|------|------|
| [#30601](https://github.com/google-gemini/gemini-cli/pull/30601) | refactor(docker): 在干净的多阶段 Node 22 运行时中打包 CLI | M | 3阶段 Dockerfile 原型；打包 esbuild 产物 + 预编译 node-pty，替代完整 node_modules |
| [#30603](https://github.com/google-gemini/gemini-cli/pull/30603) | docs(extensions): 记录委托给外部 CLI 智能体的文档 | M | 填补多智能体场景下的 shell 注入文档空白 |
| [#30597](https://github.com/google-gemini/gemini-cli/pull/30597) | fix(core): 使旧版工具响应折叠具有幂等性并支持批处理门控 | L | 内存优化；在长会话中保留提示词缓存 |
| [#30477](https://github.com/google-gemini/gemini-cli/pull/30477) | fix(web-fetch): 通过 DNS 主机名和重定向防止 SSRF | L | 安全修复；阻止基于重定向的 SSRF 攻击（R5） |
| [#30478](https://github.com/google-gemini/gemini-cli/pull/30478) | 修复：将 MCP 工具审批绑定到工具定义 | L | MCP 安全修复；审批现在按定义追踪，而非仅按名称 |
| [#30475](https://github.com/google-gemini/gemini-cli/pull/30475) | 修复 #30391: 将存储的 MCP OAuth 令牌绑定到服务器 URL | L | 安全改进；在 MCP 服务器来源改变时强制重新认证 |
| [#30533](https://github.com/google-gemini/gemini-cli/pull/30533) | fix(core): 随轮次取消媒体令牌计数 | M | 体验改进；中止信号传播以提前停止生成 |
| [#30527](https://github.com/google-gemini/gemini-cli/pull/30527) | fix(core): 在无头 MCP 诊断中传播底层错误 | M | 修复 #30517；非交互模式下的正确错误提示 |

---

## 功能需求趋势

分析 50 个开放 issue，揭示以下主要主题：

### 1. **智能体可靠性与自主性**
- 子智能体恢复和轮次限制处理 ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323))
- 通才智能体卡死 ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409))
- 主动调用技能/子智能体 ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968))
- 对 CLI 机制的自我认知 ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432))

### 2. **令牌效率与上下文管理**
- AST 感知文件操作 ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747))
- "体贴式提取"精准读取 ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561))
- 基于文件的持久化任务追踪 ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836))

### 3. **安全与沙箱**
- 零依赖操作系统沙箱 ([#19873](https://github.com/google-gemini/gemini-cli/issues/19873))
- 防止破坏性行为 ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672))
- SSRF 防护（在 [#30477](https://github.com/google-gemini/gemini-cli/pull/30477) 中已处理）

### 4. **浏览器自动化**
- 会话接管和锁恢复 ([#22232](https://github.com/google-gemini/gemini-cli/issues/22232))
- Wayland 兼容性 ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983))
- 设置覆盖支持 ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267))

### 5. **子智能体生态**
- 通过 settings.json 实现本地子智能体发现 ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285))
- 可后台运行的本地智能体 ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741))
- 通过 `/chat share` 实现轨迹可见性 ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598))

---

## 开发者痛点

### 🔴 严重 / 高频

1. **智能体卡死与无限循环**
   - 通才智能体在简单任务上卡死 ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409))
   - 网页搜索可能无限卡顿（由 [#30415](https://github.com/google-gemini/gemini-cli/pull/30415) 修复）
   - 交互式提示阻塞进度 ([#22465](https://github.com/google-gemini/gemini-cli/issues/22465))

2. **子智能体上下文丢失**
   - Bug 报告缺少子智能体上下文 ([#21763](https://github.com/google-gemini/gemini-cli/issues/21763))
   - 轮次限制时虚假报告成功 ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323))

3. **配置不一致**
   - 浏览器智能体忽略 settings.json ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267))
   - 符号链接智能体不识别 ([#20079](https://github.com/google-gemini/gemini-cli/issues/20079))

### 🟡 中等优先级

4. **令牌膨胀**
   - 每轮基准 36.6k+ 令牌 ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561))
   - 二进制资源导致内存压力 ([#30473](https://github.com/google-gemini/gemini-cli/pull/30473))

5. **工作区污染**
   - 在随机目录创建 Tmp 脚本 ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571))
   - 400+ 工具创建触及 API 限制 ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246))

6. **平台兼容性**
   - Wayland 浏览器失败 ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983))
   - 工作区目录中的二进制资源遗漏 ([#30468](https://github.com/google-gemini/gemini-cli/pull/30468))

---

*速报基于 GitHub 数据生成。实时更新请访问 [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the structure intact
2. Keep URLs, link targets, code spans, code blocks, numbers, dates, etc. verbatim
3. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
4. Use natural technical Chinese - not literal word-for-word
5. Output ONLY the translation, no markdown fences, no preamble

Let me translate section by section:

**Title & Header:**
"GitHub Copilot CLI Community Digest" → "GitHub Copilot CLI 社区动态"
"Date: December 4, 2026" → "日期：2026年12月4日"
"Repository: github/copilot-cli" → keep as is

**1. Today's Highlights:**
- "The Copilot CLI team shipped v1.0.121-0 with HTTPS ZIP plugin installation support, including optional SHA-256 verification, and a unified settings/config dashboard." → "Copilot CLI 团队发布了 v1.0.121-0，支持通过 HTTPS ZIP 安装插件（可选 SHA-256 校验），并推出了统一的设置/配置仪表盘。"
- "Session management received significant attention with fixes for stale lock file handling and remote MCP OAuth token lifecycle issues." → "会话管理方面获得了重要改进，修复了锁文件残留处理和远程 MCP OAuth 令牌生命周期问题。"
- "Voice transcription configurability and local auto-memory remain active feature requests from the community." → "语音转录可配置性和本地自动记忆功能仍是社区的热门功能请求。"

**2. Releases:**
Keep version numbers as-is
- "Added:" → "新增："
- "Improved:" → "改进："
- "Fixed:" → "修复："
- "Latest" → "最新"
- "Install marketplace plugins from HTTPS ZIP archives with optional SHA-256 verification" → "支持从 HTTPS ZIP 压缩包安装市场插件，可选 SHA-256 校验"


- "The /settings and /config commands now share a consistent dashboard that persists across different sessions, with theme subcommands providing an interactive preview picker for customization." → "/settings 和 /config 命令现在共享一个跨会话统一的仪表盘界面，主题子命令提供实时预览选择器"
- "Timeline rows now feature expandable functionality with chevron indicators and improved layout structure for better readability." → "时间轴行现在支持展开显示，带有展开/收起指示器，提供更好的视觉引导"

I'm streamlining the translation to be more concise and natural in Chinese, focusing on the key improvements to the settings dashboard and timeline interface.

The next thinking involves resolving critical issues with session management and OAuth token handling. Session locking files are being fixed to prevent data loss, while OAuth tokens for HTTP servers need more reliable caching to reduce unnecessary re-authentication. Remote session switching is also being addressed to eliminate memory leaks and authentication noise. There's also a feature request for local auto-memory functionality that allows agents to maintain context without relying on remote storage.

Additionally, performance issues with the CLI are being investigated, with users reporting sluggishness. A configurable voice transcription language option is being considered, as the current automatic detection doesn't meet all user needs.

For MCP OAuth implementations, connection handling is problematic when access tokens expire. The escape key handler in the tasks overlay also creates conflicts by dismissing question prompts unintentionally. OpenTelemetry tracing needs enhancement to include delivery context from Copilot CLI agents, and skill-level span attribution should be added to traces for better observability.

Feature requests cluster around observability and tracing capabilities, including span enrichment and skill attribution. Session persistence and recovery mechanisms need improvement. MCP protocol enhancements are needed, along with UI/UX refinements. Resource limits and local-first capabilities round out the primary request categories.

Developers encounter significant challenges with session reliability, OAuth complexity, performance issues, configurability limitations, and hook system inconsistencies. Lock file handling, remote session management, token caching, and silent disconnections all create friction. CLI sluggishness and memory leaks compound these problems, while hard-coded configurations and hook fragmentation add additional complexity.
</think>


# GitHub Copilot CLI 社区动态

**日期：** 2026年12月4日  
**仓库：** [github/copilot-cli](https://github.com/github/copilot-cli)

---

## 1. 今日要闻

Copilot CLI 团队发布了 **v1.0.121-0**，新增 HTTPS ZIP 插件安装支持（可选 SHA-256 校验），并推出统一的设置/配置仪表盘。会话管理方面获得了重要改进，修复了锁文件残留处理和远程 MCP OAuth 令牌生命周期问题。语音转录可配置性和本地自动记忆功能仍是社区的热门功能请求。

---

## 2. 版本发布

### v1.0.121-0（最新）
**新增：**
- 支持从 HTTPS ZIP 压缩包安装市场插件，可选 SHA-256 校验

**改进：**
- `/settings` 和 `/config` 现在跨会话共享统一的仪表盘；`theme` 子命令提供实时预览选择器
- 时间轴行现可展开，显示展开指示器和展开支持

### v1.0.120
**新增：**
- 新增可重复使用的 `--extension-preload` 标志，用于在本地 CLI 会话中启动扩展前加载可信的 Node.js 模块
- 新增 `--blind` 标志配合 `--model` 使用，可在盲测评估时隐藏终端中的模型选择
- 可一次性审批用户安装的扩展，适用于所有仓库

**修复：**
- 防止插件重载时重复 MCP 策略警告，避免目录变更与 `/cd` 重叠
- 使用 `--remote` 的非交互式运行时现已在 stderr 输出警告，提示远程控制需要交互式会话
- 修复了 `copilot sessions import` 和 `copilot memories import` 命令

---

## 3. 热门 Issues

### 🔴 严重：会话生命周期与锁文件问题
**[#4805](https://github.com/github/copilot-cli/issues/4805)** — *会话因崩溃主机的过期 `inuse.<pid>.lock` 无法恢复*  
`[已关闭]` | 6 条评论 | 作者：daveroama

会话会因崩溃主机遗留的过期锁文件而永久无法访问。底层会话数据（`events.jsonl`）完好无损且可正常回放，但运行时/生命周期管理阻止了访问。这对拥有长期运行或远程会话的用户来说是 **数据可用性风险**。

---

### 🔴 严重：OAuth 令牌缓存碎片化
**[#4695](https://github.com/github/copilot-cli/issues/4695)** — *HTTP 服务器的 MCP OAuth 令牌无法跨会话可靠复用*  
`[开放]` | 6 条评论 | 👍 2 | 作者：DaveHolden2025

使用 OAuth PKCE 的 HTTP 类型 MCP 服务器生成多个缓存键条目，而非复用有效的缓存令牌。这强制用户重复认证，损害了使用安全 MCP 基础设施的企业用户体验。

---

### 🔴 高优先级：远程会话内存泄漏
**[#5577](https://github.com/github/copilot-cli/issues/5577)** — *远程 CLI 会话切换时挂起，伴随内存泄漏和认证变更日志风暴*  
`[已关闭]` | 5 条评论 | 👍 1 | 作者：haroldrandom

从本地切换到远程 Copilot CLI 会话时，内存无限增长直至本地机器无响应。结合认证变更日志风暴，表明会话交接逻辑存在竞态条件。

---

### 🟡 增强功能：本地自动记忆
**[#2930](https://github.com/github/copilot-cli/issues/2930)** — *功能请求：本地自动记忆（智能体发起，无需远程存储）*  
`[开放]` | 3 条评论 | 👍 3 | 作者：loganrosen

阻止远程 Copilot Memory 存储的组织无法获得智能体积累持久知识的替代方案。此请求提出尊重安全边界的本地优先自动记忆方案，同时保持智能体有效性。

---

### 🟡 性能：CLI 响应迟缓
**[#474](https://github.com/github/copilot-cli/issues/474)** — *Copilot CLI 性能变慢*  
`[已关闭]` | 2 条评论 | 作者：richlander

用户报告近期版本有明显迟缓和卡顿，有人已退回使用 Claude Code 作为替代方案。该问题已关闭，但表明 CLI 性能敏感性问题持续存在。

---

### 🟡 增强功能：语音转录语言可配置
**[#5226](https://github.com/github/copilot-cli/issues/5226)** — *语音：使转录语言可配置（当前硬编码为"自动"）*  
`[开放]` | 2 条评论 | 👍 2 | 作者：yaccob

`/voice` 命令的 Nemotron 模型始终以自动语言检测开始，对非英语用户造成延迟和潜在错误。语言可配置将改善国际开发者体验。

---

### 🟡 高优先级：远程 MCP OAuth 令牌过期处理
**[#5636](https://github.com/github/copilot-cli/issues/5636)** — *远程 MCP（OAuth）：访问令牌过期时连接关闭*  
`[开放]` | 2 条评论 | 作者：jesse-connop

使用短生命周期访问令牌（30 分钟）的 OAuth 保护 HTTP MCP 服务器在令牌过期时会导致智能体会话丢失服务器工具。令牌刷新完成前的变更订阅恢复尝试失败，使 MCP 服务器暂时不可用。

---

### 🔧 Bug：Escape 键处理冲突
**[#3430](https://github.com/github/copilot-cli/issues/3430)** — *`/tasks` 浮层中的 Esc 键也会关闭问题提示*  
`[已关闭]` | 2 条评论 | 👍 1 | 作者：Yagouus

按 `Esc` 关闭 `/tasks` 浮层会意外地关闭下方的问题提示。键击被处理两次——先关闭浮层，然后关闭提示——造成破坏多步骤工作流程的 UX 冲突。

---

### 🔧 增强功能：OTel 跨度富化
**[#4967](https://github.com/github/copilot-cli/issues/4967)** — *feat(otel)：允许 Copilot CLI 智能体在原生跨度中添加投递上下文*  
`[开放]` | 2 条评论 | 作者：kewinremy

Copilot CLI 发出有用的 OTel 跨度，带有 `gen_ai.*` 和 `github.copilot.*` 属性，但缺少投递上下文富化。插件开发者需要更细粒度的追踪来关联智能体活动与业务成果。

---

### 🔧 增强功能：技能级 OTel 属性
**[#3725](https://github.com/github/copilot-cli/issues/3725)** — *在 OpenTelemetry 追踪中添加技能级跨度*  
`[开放]` | 2 条评论 | 作者：Alexk2309

技能内的工具调用作为根 `invoke_agent` 跨度的扁平子级显示，缺少技能属性。添加中间技能级跨度将帮助开发者理解技能对智能体行为的贡献并优化技能设计。

---

## 4. 重要 PR 进展

过去 24 小时内无 pull requests 更新。根据当前活动模式，团队似乎正在专注于 issue 分流和发布稳定性工作。

---

## 5. 功能请求趋势

分析开放 issues 揭示了几个主导功能方向：

| 类别 | 请求数 | 核心主题 |
|----------|----------|------------|
| **可观测性与追踪** | 3+ | OTel 跨度富化（#4967）、技能级跨度（#3725）、标准化工具调用参数（#5661） |
| **会话持久化与恢复** | 4+ | 锁文件处理（#4805）、会话列表 UX（#924）、智能体切换时的事件发射（#2838） |
| **MCP 协议增强** | 5+ | OAuth 令牌生命周期（#4695、#5636、#5651）、工具名称一致性（#5655）、机密 OAuth 客户端（#5632） |
| **UI/UX 优化** | 3+ | 推理块自动折叠（#5531）、完整推理输出（#5666）、剪贴板格式（#5663） |
| **资源限制** | 2+ | 图片上限突破 50 张（#5669、#5111）、视觉限制强制执行 |
| **本地优先能力** | 2+ | 本地自动记忆（#2930）、管理记忆控制（#1719） |

---

## 6. 开发者痛点

### 🔧 会话与状态管理
开发者被 **会话不可靠性** 所困扰：过期锁文件阻止恢复、远程会话挂起、会话列表导航繁琐。无法审计或删除仓库级记忆给企业团队带来合规担忧。

### 🔧 MCP OAuth 复杂性
多个 issues 突出了 **OAuth 令牌生命周期问题**：令牌跨会话缓存不正确、短生命周期访问令牌导致静默断开、刷新令牌丢失。这些问题组合影响了本地和远程 MCP 服务器。

### 🔧 性能与响应能力
CLI 响应迟缓报告和会话切换期间的内存泄漏表明存在 **运行时稳定性问题**。Windows 沙箱模式导致 `rg` 命令阻塞展示了平台特定的行为差异。

### 🔧 有限的配置能力
语音转录语言、推理显示格式和资源限制（50 张图片上限）都是 **硬编码或文档不足** 的。开发者想要细粒度控制而不牺牲默认值。

### 🔧 Hook 系统不一致
`preToolUse` 和 `permissionRequest` hook 对同一 MCP 工具调用报告不同的 `toolName` 格式，工具调用 ID 在 hook 输入中缺失——为插件作者创造了 **碎片化问题**。

---

*生成日期：2026年12月4日 | 数据来源：[github.com/github/copilot-cli](https://github.com/github/copilot-cli)*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to output ONLY the translation, preserving all markdown structure, keeping technical terms untranslated, and using natural technical Chinese register.

Let me translate section by section:

1. Title and date
2. Section 1: Today's Highlights
3. Section 2: Releases
4. Section 3: Hot Issues
5. Section 4: Key PR Progress
6. Section 5: Hot Discussions
7. Section 6: Feature Request Trends
8. Section 7: Developer Pain Points
9. End note

Key considerations:
- Technical terms stay in English: PR, issue, hook, plugin, provider, etc.
- Keep URLs, version numbers, #numbers, usernames as-is
- Use natural Chinese technical register
- Preserve all markdown formatting

Let me translate:
</think>


# OpenCode 社区日报 — 2026-12-04

---

## 1. 今日要闻

OpenCode **v2.4.4** 发布了一个重要的扩展性功能：使用 `session.http.request` 的插件现在可以通过设置 `event.response` 直接响应模型 HTTP 请求，无需改动 provider 层即可实现自定义网关、接口 mock 和请求拦截。在 issue 方面，贡献者 `jlongster` 集中提交了 **13 个 bugfix PR**，覆盖核心会话引擎，修复了会话移动、删除、撤销、重做、中断及标题生成过程中的边界情况，这些问题此前会导致会话挂起或状态丢失。

---

## 2. Release

| 版本 | 摘要 |
|--------|---------|
| **v2.4.4** | 引入 **HTTP Hooks 中的自定义模型响应**：插件现在可以通过 `session.http.request` hook 中的 `event.response` 直接拦截并解析模型 HTTP 请求，简化了自定义网关、接口 mock 和请求拦截的搭建方式。PR [#67635](https://github.com/anomalyco/opencode/pull/67635) (原文链接已截断) |

---

## 3. 热门 Issue

**#52266 — Windows：生成的控制台进程每秒闪一次黑窗口**  
*16 条评论 · 👍 8 · Windows 平台*  
每次未使用 `CREATE_NO_WINDOW` 的 spawn 都会分配一个可见的控制台窗口，瞬间打开又关闭；`git.exe` 是最明显的例子。自 v2.0.20 以来一直是已知回归问题，也是两个旧工单的重复报告。高评论量反映了开发者对这一主要平台回归缺陷的沮丧。  
🔗 https://github.com/anomalyco/opencode/issues/52266

**#43039 — [功能请求] 为 `opencode2 serve` 添加 `--no-password` 参数**  
*10 条评论 · 👍 43 · 认证 / CLI*  
V2 serve 默认强制认证，而 V1 则没有。自托管或内网部署场景中，用户希望能用参数关闭认证。赞同数众多说明社区对此有广泛需求。  
🔗 https://github.com/anomalyco/opencode/issues/43039

**#48579 — 自动审批启用时仍然播放权限提示音**  
*10 条评论 · 👍 1 · TUI / UX*  
当自动审批权限开启后，每次权限请求仍会触发"权限"提示音，在自主 Agent 运行期间造成噪音。这是一个低工作量修复，但对高频用户有明显的体验改善。  
🔗 https://github.com/anomalyco/opencode/issues/48579

**#14670 — 在输入框中展示粘贴的多行文本完整预览**  
*9 条评论 · 👍 1 · TUI / UX*  
语音输入和多行粘贴工具目前只显示 `[Pasted ~N lines]` 占位符，无法让用户在提交前确认内容。鉴于语音编程工具使用量不断增长，该功能直接影响相当一部分用户的编辑工作流。  
🔗 https://github.com/anomalyco/opencode/issues/14670

**#67994 — ECONNREFUSED：无法连接**  
*8 条评论 · 👍 0 · 网络 / Bug*  
Windows 用户遇到连接失败，错误信息泛化且不断重试。Issue 仍处于开放状态，说明团队还在排查是否属于回归或 provider 端变更。  
🔗 https://github.com/anomalyco/opencode/issues/67994

**#56605 — 桌面端上下文计量器在压缩后显示为 0，直到下一条消息**  
*7 条评论 · 👍 0 · Desktop / UX*  
手动压缩上下文后，token 计量器短暂降为 0，直到下一次请求才恢复。虽然上下文本身完好，但这会误导用户当前剩余额度，引发不必要的担忧。  
🔗 https://github.com/anomalyco/opencode/issues/56605

**#54336 — 导入会话时存在消息 ID 冲突返回 HTTP 500 而非 409**  
*5 条评论 · 👍 0 · 核心 / Bug*  
在不同的会话 ID 下重新导入会话导出时，触发唯一约束冲突后直接崩溃为 HTTP 500，而非返回清晰的 HTTP 409 Conflict。这阻碍了可靠的会话备份/恢复流程。  
🔗 https://github.com/anomalyco/opencode/issues/54336

**#68057 — DeepSeek v4.1 Flash 导致月度用量异常偏高**  
*5 条评论 · 👍 0 · Provider / 计费*  
用户报告自 10 月底以来 DeepSeek v4.1 Flash 1017 月度 token 用量远超预期。可能是上下文重复发送 bug 或 DeepSeek 集成问题。  
🔗 https://github.com/anomalyco/opencode/issues/68057

**#38526 — 改进 shell 命令权限请求的 UX**  
*5 条评论 · 👍 7 · TUI / UX*  
权限提示中的长 shell 命令被截断或格式不佳，用户难以评估安全影响。社区赞同数（7 👍）表明这是安全意识较强的工作流中普遍存在的痛点。  
🔗 https://github.com/anomalyco/opencode/issues/38526

**#49550 — agent 级别的 `request.body` 和 `request.settings` 从未到达 provider**  
*5 条评论 · 👍 0 · 核心 / Bug*  
Agent 的 `request` 字段（settings、headers、body）从配置中填充，但从未沿 provider 请求路径传递，导致无法实现每个 agent 的 provider 配置。这是一个影响自定义 provider 搭建的设计级缺口。  
🔗 https://github.com/anomalyco/opencode/issues/49550

---

## 4. 重点 PR 进展

| PR | 作者 | 摘要 |
|----|--------|---------|
| **#68099** — feat(core): 新会话默认使用最近一次使用的模型 | rekram1-node | 统一各客户端的新建会话默认行为为"最近使用"模型，而非各自回退到不同模型，提升新会话的可预测性。 |
| **#68120** — fix(core): 执行结束时完成未关闭的 assistant | opencodejr[bot] | 修复 #68109：在产生任何输出前发生的可重试 provider 错误，现能正确完成未关闭的 assistant 行，而非留下悬空状态。 |
| **#68112** — fix(core): 从交付时间计算共享缓存新鲜度 | jlongster | 修复 SC1：慢速缓存加载现从交付时间而非 pre-await 时刻开始计算 TTL 新鲜度，避免缓存被过早驱逐。 |
| **#68118** — fix(core): 保留标题生成期间发起的会话重命名 | jlongster | 修复 #68116：标题生成期间发起的会话重命名操作现被保留，不会被覆盖。 |
| **#68113** — fix(core): 在非 step 终端事件处结算孤立 assistant step | jlongster | 修复 R1：流中间重启后，孤立的 assistant step 现改为在非 step 终端事件处结算，而非仅在后继 `Step.Started` 事件处结算。 |
| **#68111** — fix(core): 以剩余可排出工作量为基础计算会话后继者 | jlongster | 内部审计修复 (F8)：调整 drain 失败后的结算决策，正确以剩余可排出工作量为基础进行后继者路由。 |
| **#68098** — fix(tui): 重做时清除恢复的提示文本 | jlongster | 修复 #68096：重做现清除撤销恢复的提示文本，而非在新输入旁保留旧内容。 |
| **#68114** — fix(core): 对每个 artifact 序列化本地 artifact 目录切换 | jlongster | 修复 ART-503：并发 artifact 更新不再在本地目录切换时产生竞争条件并返回 503。 |
| **#68108** — fix(core): 当启动命令失败时回滚 worktree | jlongster | 修复 #58693：`commands.start` 失败的 worktree 现能干净回滚，而非被遗留下来并注册到系统中。 |
| **#68104** — fix(core): 同级 tool call 被拒绝时停止正在运行的 tools | opencodejr[bot] | 修复 #68076：当两个并行 tool call 中的一个被拒绝时，另一个正在运行的 tool 现立即中止，而非让会话陷入挂起。 |

---

## 5. 热门讨论

> 本期源数据中未提供讨论区活动记录。

---

## 6. 功能需求趋势

综合本期 50 个 issue 的信号，社区愿望清单中以下主题最为突出：

| 主题 | 依据 |
|-------|----------|
| **会话与上下文管理** | 上下文计量器准确性 (#56605)、会话导入冲突处理 (#54336)、新建会话默认模型 (#68099)、会话移动/删除生命周期清理 (#68078, #68080) |
| **权限与安全 UX** | 自动审批时仍播放提示音 (#48579)、权限提示中长命令可读性 (#38526)、长命令滚动显示 (#68040)、FIFO 权限队列 (#68056) |
| **Provider / 模型可扩展性** | 每个 agent 的请求配置 (#49550)、自定义网关 hook（随 v2.4.4 发布）、DeepSeek 用量异常 (#68057)、图像模态错误处理 (#67992) |
| **Windows 平台体验对等** | 控制台窗口闪烁回归 (#52266)、Windows 上的 ECONNREFUSED (#67994) —— 均为高评论量且未解决 |
| **TUI / Desktop 界面打磨** | 多行粘贴预览 (#14670)、推理块高度边界 (#68058)、新导航中的项目图标 (#68119)、bash 命令语法高亮 (#54700) |
| **认证灵活性** | serve 命令的 `--no-password` 参数 (#43039 — 43 👍，本期最高)、通过环境变量控制 provider 优先级 (#67207) |

---

## 7. 开发者痛点

1. **Windows 控制台窗口闪烁** — 一个每次 `git` 调用都会在视觉上每秒打断工作流的回归缺陷。自 9 月开放以来持续未解决，已被重复报告三次；社区耐心正在消磨殆尽。

2. **会话生命周期边界情况** — 本周期 `jlongster` 集中提交的 13 个 PR 揭示了会话移动、删除、撤销、重做、中断和分叉操作积累了大量竞态条件和缺失的清理处理器。遇到这些 bug 的开发者会经历会话挂起、状态丢失或无法响应的状况。

3. **Provider 配置缺口** — 无法将每个 agent 的 `body`/`settings`/`headers` 转发到 provider（#49550），导致有自定义 provider 配置需求的团队不得不绕过工具而非通过工具实现。

4. **权限提示中长命令可见性** — 用户在审批前无法安全地审查大型 shell 请求（#38526, #68040），在安全性和易用性之间制造了紧张关系，导致用户倾向于保守拒绝、工作流中断。

5. **DeepSeek v4.1 计费异常** — 一份关于热门开源模型用量账单异常的详细报告，指向潜在的 token 计数或上下文重复发送 bug，可能影响对成本敏感的用户。

6. **iOS / iPadOS Web 应用 UI 回归** — 状态栏模糊遮罩覆盖标签栏（#56969）是 iOS 26.1 引入的视觉回归，影响主屏安装方式；目前尚无解决方案。

---

*日报结束 — 数据来源：github.com/anomalyco/opencode 于 2026-12-04 的活动记录。*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly.
3. Keep URLs, numbers, dates, code, identifiers verbatim.
4. Keep issue/PR references as-is.
5. Use natural technical Chinese, not literal word-for-word.

Let me translate section by section carefully.

---

# Pi Community Digest — 2026-12-04
=>
# Pi 社区速报 — 2026-12-04

---

## Today's Highlights
=>
## 今日要点

Pi **v1.8.0** 随版本带来了无状态 MCP 修订版支持，同时一项关于 schema 文档 URL 的问题 (#12800) 在当天就被发现并关闭。社区正在积极修复 MCP 服务器重新注册时会丢失会话变更的问题 (#12798)，AI 团队则在处理结构化 Provider 故障元数据的持久化问题 (#11071)，以提升各 Provider 的错误处理能力。

---

## Releases
=>
## 版本发布

### v1.8.0
=>
### v1.8.0

| Feature | Description |
|---------|-------------|
| **MCP 2026-07-28** | Pi 现在支持无状态 MCP 修订版，对于拒绝 `initialize` 的服务器，或当 `"protocol": "2026-07-28"` 时与任意服务器通信。 |
| **mcp.json schema** | 新增 schema 文档（见下方已知问题）。 |

| 功能 | 描述 |
|---------|-------------|
| **MCP 2026-07-28** | Pi 现在支持无状态 MCP 修订版，对于拒绝 `initialize` 的服务器，或当 `"protocol": "2026-07-28"` 时与任意服务器通信。 |
| **mcp.json schema** | 新增 schema 文档（见下方已知问题）。 |

> ⚠️ **Known issue**: The `mcp.json` schema URL (`https://pi.dev/schemas/mcp.schema.json`) returns 404 — see [#12800](https://github.com/earendil-works/pi/issues/12800).

> ⚠️ **已知问题**：`mcp.json` 的 schema URL（`https://pi.dev/schemas/mcp.schema.json`）返回 404 — 见 [#12800](https://github.com/earendil-works/pi/issues/12800)。

---

## Hot Issues
=>
## 热门 Issue

| # | Issue | Category | Why It Matters | Comments |
|---|-------|----------|----------------|----------|
| #11071 | **Preserve structured provider failure metadata** | AI / Provider | Cherry Studio Mobile needs typed HTTP status, error codes, and explicit retryability on `AssistantMessage` for reliable error recovery. Currently no shared contract exists. | 10 |
| #10162 | **Too many input images stop agent tasks** | Bug | Pi can run indefinitely for long sessions (PR babysitting, QA), but a threshold on images causes premature task termination — breaks the "set it and forget it" promise. | 10 |
| #12367 | **OpenAI drops reasoning items (prefix_mismatch)** | Bug (P0) | Since 1.6.0, reasoning items are silently dropped with `prefix_mismatch` errors, causing data loss in sessions. Actively affects production users. | 7 |
| #11226 | **Codemode script fails when declaring `tools` variable** | Bug | Any top-level `tools` variable declaration breaks codemode scripts, a subtle but breaking change for users migrating from Claude Code. | 6 |
| #10640 | **Middle-click swallowed in fullscreen TUI** | UX Bug | Middle-click paste (common on Linux/tiling WMs) is consumed by the TUI with no fallback, breaking established workflows. | 5 |
| #12794 | **DeepSeek v4.1 thinking loops in 1.5.0** | Regression | Upgrading to 1.5.0 causes `deepseek-v4.1-flash` at `thinking=high` to enter runaway loops (~1500 repetitions), reaching 211K characters — a severe regression from 1.4.0. | 3 |
| #12798 | **Each `registerProvider` triggers full model-runtime refresh** | Performance | SDK users report synchronous full refreshes on every provider registration, which is expensive in large model catalogs. | 1 |
| #12713 | **MCP server session changes lost on re-registration** | Bug | Users who disable extension-registered MCP servers in `/mcp` lose their settings when the extension re-registers (e.g., OAuth token rotation). | 1 |
| #12803 | **Compaction keeps excessive tokens with Responses reasoning** | Bug | `estimateTokens()` miscalculates thinking block size for OpenAI Responses with `store: false`, causing compaction to retain far more tokens than `keepRecentTokens` specifies. | 2 |
| #12718 | **Empty thinking block causes Anthropic 400** | Bug | Third-party proxies that strip thinking text cause `convertMessages()` to emit invalid empty blocks, breaking subsequent turns. | 2 |

| # | Issue | 类别 | 重要性 | 评论数 |
|---|-------|----------|----------------|----------|
| #11071 | **保留结构化的 Provider 故障元数据** | AI / Provider | Cherry Studio Mobile 需要在 `AssistantMessage` 上获取类型化的 HTTP 状态码、错误码及明确的可重试性，以实现可靠的错误恢复。目前缺乏统一的契约定义。 | 10 |
| #10162 | **输入图片过多会导致 Agent 任务中断** | Bug | Pi 在长时间会话（PR 维护、QA 等）中可以持续运行，但图片数量存在阈值限制，会导致任务提前终止——这破坏了"一次设置，无限运行"的承诺。 | 10 |
| #12367 | **OpenAI 推理项目被丢弃（prefix_mismatch）** | Bug（P0） | 自 1.6.0 起，推理项目被静默丢弃并报 `prefix_mismatch` 错误，导致会话中数据丢失。目前正影响生产环境用户。 | 7 |
| #11226 | **Codemode 脚本声明 `tools` 变量时报错** | Bug | 任何顶级 `tools` 变量声明都会导致 codemode 脚本运行失败，这对从 Claude Code 迁移过来的用户来说是一个隐性但破坏性的变更。 | 6 |
| #10640 | **全屏 TUI 中鼠标中键粘贴被吞** | UX Bug | 鼠标中键粘贴（在 Linux/平铺窗口管理器中很常见）被 TUI 拦截且无降级方案，打断了用户已习惯的工作流。 | 5 |
| #12794 | **DeepSeek v4.1 在 1.5.0 中陷入 thinking 循环** | 回归问题 | 升级到 1.5.0 后，`deepseek-v4.1-flash` 在 `thinking=high` 下进入失控循环（约 1500 次重复），输出达到 211K 字符——这是相比 1.4.0 的严重回归。 | 3 |
| #12798 | **每次 `registerProvider` 都触发完整的 model-runtime 刷新** | 性能问题 | SDK 用户反映每次注册 Provider 都会同步执行完整的刷新操作，在模型目录较大的场景下代价高昂。 | 1 |
| #12713 | **MCP 服务器重新注册后会话变更丢失** | Bug | 用户在 `/mcp` 中禁用了扩展注册的 MCP 服务器后，一旦扩展重新注册（如 OAuth token 轮换），设置就会丢失。 | 1 |
| #12803 | **Compaction 在处理 Responses reasoning 时保留了过多 token** | Bug | `estimateTokens()` 对 `store: false` 的 OpenAI Responses 的 thinking 块大小计算错误，导致 compaction 保留的 token 数量远超 `keepRecentTokens` 的设定值。 | 2 |
| #12718 | **空的 thinking 块导致 Anthropic 返回 400** | Bug | 第三方代理如果剥离了 thinking 文本，会导致 `convertMessages()` 发出无效的空块，后续轮次将无法正常工作。 | 2 |

---

## Key PR Progress
=>
## 重要 PR 进展

| # | PR | Status | Summary |
|---|-----|--------|---------|
| #12798 | **Fix MCP session changes on re-registration** | `inprogress` | Ensures `/mcp` "Disable" and exposure changes persist when extensions re-register servers (e.g., OAuth token rotation). |
| #12796 | **Register editor and footer before first paint** | Open | Adds `registerEditor()` and `registerFooter()` APIs so extensions can declare factories during loading, avoiding flash of default components. |
| #12795 | **Orchestrator state** | Open | New state management for the orchestrator system. |
| #11370 | **Add 6 new providers** | Open | Adds DeepInfra, Nebius, Ollama Cloud, Scaleway, SiliconFlow, and StepFun — 74+ models with OpenAI-compatible endpoints. |
| #12614 | **Google AI Ultra plan support** | Open | Adds support for Google's AI Ultra pricing tier. |
| #12768 | **docs(p3): reference artifacts** | Closed | Updated P4 documentation with revised API specs and component documentation. |

| # | PR | 状态 | 摘要 |
|---|-----|--------|---------|
| #12798 | **修复 MCP 服务器重新注册后会话变更丢失的问题** | `进行中` | 确保在扩展重新注册服务器时（如 OAuth token 轮换），`/mcp` 中的"禁用"设置及暴露变更能够保持。 |
| #12796 | **在首次渲染前注册 editor 和 footer** | Open | 新增 `registerEditor()` 和 `registerFooter()` API，使扩展得以在加载阶段声明组件工厂，避免默认组件的闪烁。 |
| #12795 | **Orchestrator 状态管理** | Open | 为 orchestrator 系统引入新的状态管理机制。 |
| #11370 | **新增 6 个 Provider** | Open | 新增 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow 和 StepFun，共 74+ 个模型，支持 OpenAI 兼容端点。 |
| #12614 | **支持 Google AI Ultra 套餐** | Open | 新增对 Google AI Ultra 定价层级的支持。 |
| #12768 | **docs(p3)：引用工件** | Closed | 更新了 P4 文档，包含修订后的 API 规范和组件文档。 |

---

## Hot Discussions
=>
## 热门讨论

| # | Category | Title | Summary |
|---|----------|-------|---------|
| #12665 | **Show and Tell** | **pi-slate** | A minimal TUI fork by GaganSD featuring richer visuals with Kitty Graphics and custom statistics, built over several months as a personal enhancement layer. |

| # | 分类 | 标题 | 摘要 |
|---|----------|-------|---------|
| #12665 | **Show and Tell** | **pi-slate** | GaganSD 的一个轻量 TUI 分支版本，集成 Kitty Graphics 和自定义统计信息，经过数月打磨形成的个人增强层。 |

---

## Feature Request Trends
=>
## 功能需求趋势

The following themes emerged across open issues and discussions:
=>
从公开的 Issue 和讨论中浮现出以下主题：

1. **Provider Reliability & Observability**
   - Structured error metadata across providers (#11071)
   - Consistent behavior with third-party proxies (#12718)
   - Price/context window catalog accuracy (#12804, #12806)

1. **Provider 可靠性与可观测性**
   - 各 Provider 间的结构化错误元数据统一 (#11071)
   - 与第三方代理的一致行为 (#12718)
   - 价格与上下文窗口目录的准确性 (#12804, #12806)

2. **Long-Running Agent Sessions**
   - Image count thresholds causing premature termination (#10162)
   - Compaction accuracy with reasoning models (#12803)
   - Stream interruption resilience (#12799)

2. **长时间运行的 Agent 会话**
   - 图片数量阈值导致任务提前终止 (#10162)
   - 推理模型的 Compaction 精确度 (#12803)
   - 流中断的恢复能力 (#12799)

3. **Extensibility & SDK**
   - TUI component extensibility (#12699)
   - Editor/footer replacement before first paint (#12796)
   - Extension cleanup lifecycle (#12797)

3. **扩展性与 SDK**
   - TUI 组件的可扩展性 (#12699)
   - 首次渲染前的 editor/footer 替换 (#12796)
   - 扩展的清理生命周期 (#12797)

4. **MCP Ecosystem**
   - Stateless protocol support (shipping in v1.8.0)
   - Session state persistence across server re-registration (#12798)
   - Skill discovery respecting `.gitignore` (#12646)

4. **MCP 生态系统**
   - 无状态协议支持（随 v1.8.0 发布）
   - 服务器重新注册后会话状态的持久化 (#12798)
   - Skill 发现尊重 `.gitignore` 规则 (#12646)

---

## Developer Pain Points
=>
## 开发者痛点

| Pain Point | Frequency | Evidence |
|------------|-----------|----------|
| **Silent failures** | High | Invalid JSON in `keybindings.json` (#12739), dropped reasoning items (#12367), `.gitignore` suppressing skills (#12646) — all fail silently without user-facing warnings. |
| **Model catalog drift** | Medium | OpenCode Go (#12484), Google Ultra (#12806), OpenAI Codex (#12804) — catalog entries lag upstream pricing and capabilities. |
| **Windows/Git Bash path handling** | Medium | Backslash escaping in bash tool and `!` commands breaks on Windows (#12709). |
| **Full runtime refresh on registration** | Medium | SDK users report performance issues with repeated provider registration (#12807). |
| **Resize handling in TUI** | Low-Medium | Terminal resize requires turn completion to re-layout (#12670), breaking fluid tiling WM workflows. |

| 痛点 | 频率 | 证据 |
|------------|-----------|----------|
| **静默失败** | 高 | `keybindings.json` 中的无效 JSON (#12739)、推理项目被丢弃 (#12367)、`.gitignore` 压制了 skills (#12646) —— 以上所有问题都静默失败，没有面向用户的警告信息。 |
| **模型目录滞后** | 中 | OpenCode Go (#12484)、Google Ultra (#12806)、OpenAI Codex (#12804) —— 目录条目在定价和能力上均落后于上游。 |
| **Windows/Git Bash 路径处理** | 中 | bash 工具和 `!` 命令中的反斜杠转义在 Windows 上会出问题 (#12709)。 |
| **注册时完整运行时刷新** | 中 | SDK 用户报告重复注册 Provider 时存在性能问题 (#12807)。 |
| **TUI 中 resize 处理** | 中低 | 终端 resize 需要等待当前轮次完成后才能重新布局 (#12670)，影响了平铺窗口管理器中流畅的工作流。 |

---

*Digest generated from GitHub data for [earendil-works/pi](https://github.com/earendil-works/pi) — 2026-12-04*

*本速报数据来源：[earendil-works/pi](https://github.com/earendil-works/pi) GitHub 数据 — 2026-12-04*
</think>


# Pi 社区速报 — 2026-12-04

## 今日要点

Pi **v1.8.0** 随版本带来了无状态 MCP 修订版支持，同时一项关于 schema 文档 URL 的问题 (#12800) 在当天就被发现并关闭。社区正在积极修复 MCP 服务器重新注册时会丢失会话变更的问题 (#12798)，AI 团队则在处理结构化 Provider 故障元数据的持久化问题 (#11071)，以提升各 Provider 的错误处理能力。

---

## 版本发布

### v1.8.0

| 功能 | 描述 |
|---------|-------------|
| **MCP 2026-07-28** | Pi 现在支持无状态 MCP 修订版，对于拒绝 `initialize` 的服务器，或当 `"protocol": "2026-07-28"` 时与任意服务器均可正常通信。 |
| **mcp.json schema** | 新增 schema 文档（见下方已知问题）。 |

> ⚠️ **已知问题**：`mcp.json` 的 schema URL（`https://pi.dev/schemas/mcp.schema.json`）返回 404 — 见 [#12800](https://github.com/earendil-works/pi/issues/12800)。

---

## 热门 Issue

| # | Issue | 类别 | 重要性 | 评论数 |
|---|-------|----------|----------------|----------|
| #11071 | **保留结构化的 Provider 故障元数据** | AI / Provider | Cherry Studio Mobile 需要在 `AssistantMessage` 上获取类型化的 HTTP 状态码、错误码及明确的可重试性，以实现可靠的错误恢复。目前缺乏统一的契约定义。 | 10 |
| #10162 | **输入图片过多会导致 Agent 任务中断** | Bug | Pi 在长时间会话（PR 维护、QA 等）中可以持续运行，但图片数量存在阈值限制，会导致任务提前终止——这破坏了"一次设置，无限运行"的承诺。 | 10 |
| #12367 | **OpenAI 推理项目被丢弃（prefix_mismatch）** | Bug（P0） | 自 1.6.0 起，推理项目被静默丢弃并报 `prefix_mismatch` 错误，导致会话中数据丢失。目前正影响生产环境用户。 | 7 |
| #11226 | **Codemode 脚本声明 `tools` 变量时报错** | Bug | 任何顶级 `tools` 变量声明都会导致 codemode 脚本运行失败，这对从 Claude Code 迁移过来的用户来说是一个隐性但破坏性的变更。 | 6 |
| #10640 | **全屏 TUI 中鼠标中键粘贴被吞** | UX Bug | 鼠标中键粘贴（在 Linux/平铺窗口管理器中很常见）被 TUI 拦截且无降级方案，打断了用户已习惯的工作流。 | 5 |
| #12794 | **DeepSeek v4.1 在 1.5.0 中陷入 thinking 循环** | 回归问题 | 升级到 1.5.0 后，`deepseek-v4.1-flash` 在 `thinking=high` 下进入失控循环（约 1500 次重复），输出达到 211K 字符——这是相比 1.4.0 的严重回归。 | 3 |
| #12807 | **每次 `registerProvider` 都触发完整的 model-runtime 刷新** | 性能问题 | SDK 用户反映每次注册 Provider 都会同步执行完整的刷新操作，在模型目录较大的场景下代价高昂。 | 1 |
| #12713 | **MCP 服务器重新注册后会话变更丢失** | Bug | 用户在 `/mcp` 中禁用了扩展注册的 MCP 服务器后，一旦扩展重新注册（如 OAuth token 轮换），设置就会丢失。 | 1 |
| #12803 | **Compaction 在处理 Responses reasoning 时保留了过多 token** | Bug | `estimateTokens()` 对 `store: false` 的 OpenAI Responses 的 thinking 块大小计算错误，导致 compaction 保留的 token 数量远超 `keepRecentTokens` 的设定值。 | 2 |
| #12718 | **空的 thinking 块导致 Anthropic 返回 400** | Bug | 第三方代理如果剥离了 thinking 文本，会导致 `convertMessages()` 发出无效的空块，后续轮次将无法正常工作。 | 2 |

---

## 重要 PR 进展

| # | PR | 状态 | 摘要 |
|---|-----|--------|---------|
| #12798 | **修复 MCP 服务器重新注册后会话变更丢失的问题** | `进行中` | 确保在扩展重新注册服务器时（如 OAuth token 轮换），`/mcp` 中的"禁用"设置及暴露变更能够保持。 |
| #12796 | **在首次渲染前注册 editor 和 footer** | Open | 新增 `registerEditor()` 和 `registerFooter()` API，使扩展得以在加载阶段声明组件工厂，避免默认组件的闪烁。 |
| #12795 | **Orchestrator 状态管理** | Open | 为 orchestrator 系统引入新的状态管理机制。 |
| #11370 | **新增 6 个 Provider** | Open | 新增 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow 和 StepFun，共 74+ 个模型，支持 OpenAI 兼容端点。 |
| #12614 | **支持 Google AI Ultra 套餐** | Open | 新增对 Google AI Ultra 定价层级的支持。 |
| #12768 | **docs(p3)：引用工件** | Closed | 更新了 P4 文档，包含修订后的 API 规范和组件文档。 |

---

## 热门讨论

| # | 分类 | 标题 | 摘要 |
|---|----------|-------|---------|
| #12665 | **Show and Tell** | **pi-slate** | GaganSD 的一个轻量 TUI 分支版本，集成 Kitty Graphics 和自定义统计信息，经过数月打磨形成的个人增强层。 |

---

## 功能需求趋势

从公开的 Issue 和讨论中浮现出以下主题：

1. **Provider 可靠性与可观测性**
   - 各 Provider 间的结构化错误元数据统一 (#11071)
   - 与第三方代理的一致行为 (#12718)
   - 价格与上下文窗口目录的准确性 (#12804, #12806)

2. **长时间运行的 Agent 会话**
   - 图片数量阈值导致任务提前终止 (#10162)
   - 推理模型的 Compaction 精确度 (#12803)
   - 流中断的恢复能力 (#12799)

3. **扩展性与 SDK**
   - TUI 组件的可扩展性 (#12699)
   - 首次渲染前的 editor/footer 替换 (#12796)
   - 扩展的清理生命周期 (#12797)

4. **MCP 生态系统**
   - 无状态协议支持（随 v1.8.0 发布）
   - 服务器重新注册后会话状态的持久化 (#12798)
   - Skill 发现尊重 `.gitignore` 规则 (#12646)

---

## 开发者痛点

| 痛点 | 频率 | 证据 |
|------------|-----------|----------|
| **静默失败** | 高 | `keybindings.json` 中的无效 JSON (#12739)、推理项目被丢弃 (#12367)、`.gitignore` 压制了 skills (#12646) —— 以上所有问题都静默失败，没有面向用户的警告信息。 |
| **模型目录滞后** | 中 | OpenCode Go (#12484)、Google Ultra (#12806)、OpenAI Codex (#12804) —— 目录条目在定价和能力上均落后于上游。 |
| **Windows/Git Bash 路径处理** | 中 | bash 工具和 `!` 命令中的反斜杠转义在 Windows 上会出问题 (#12709)。 |
| **注册时完整运行时刷新** | 中 | SDK 用户报告重复注册 Provider 时存在性能问题 (#12807)。 |
| **TUI 中 resize 处理** | 中低 | 终端 resize 需要等待当前轮次完成后才能重新布局 (#12670)，影响了平铺窗口管理器中流畅的工作流。 |

---

*本速报数据来源：[earendil-works/pi](https://github.com/earendil-works/pi) GitHub 数据 — 2026-12-04*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the English technical digest into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure
2. Keep URLs, issue numbers, PR numbers, version tags, file paths, and technical identifiers in their original form
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output only the translation, no preamble or fences

Let me carefully translate section by section:

**Title and Headers** - translate to Chinese equivalents
**Tables** - translate content while keeping structure
**Bold/italic** - convert appropriately
**Lists** - translate items

Let me work through this systematically.
</think>


# Qwen Code 社区日报 — 2026-12-04

## 1. 今日要点

Qwen Code 项目发布了 **v0.29.3**，包含 Web Shell 用户体验的重大改进：流式状态提示符、点击即停按钮、更清晰的 Esc 取消提示，以及四个本地化版本中统一格式的已用时间显示。TypeScript SDK v0.1.44 也同步发布，捆绑了 CLI 0.29.3。与此同时，社区仍在持续应对多项 **Managed Agent 门控 CI 失败** 和 **外部工作空间配置缺陷**，这些问题正阻碍企业部署，多个 P1 议题受到密集关注。

## 2. 版本发布

### v0.29.3
- **Web Shell 流式交互全面升级**：状态栏新增估算耗时提示符、可点击的停止按钮、更清晰的 Esc 取消引导，以及四个支持语种的本地化已用时间显示。
- **SDK 捆绑更新**：TypeScript SDK v0.1.44 现已捆绑 CLI 0.29.3，通过 action run #47032562401 发布至 npm。

### v0.29.2-nightly.20261202.6a8017e8
- 包含 CI 取消/强制取消流程及托管服务修复的每日构建版本。

---

## 3. 热门议题

### 1. **主 CI 失败：Managed Agent 门控 — HostedMonitorRunFaultGatesIT** (#18258)
- **优先级**：Critical
- **评论数**：140 | **状态**：OPEN，needs-triage
- **重要性**：过去 24 小时内评论量最高的议题，表明 MySQL 8.4 环境下故障门控测试持续失败。社区高度参与说明此问题阻塞了大量贡献者。
- https://github.com/QwenLM/qwen-code/issues/18258

### 2. **E2E 测试 — cli/cron-tools.test.ts 失败** (#18252)
- **优先级**：Critical
- **评论数**：91 | **状态**：OPEN，needs-triage
- **重要性**：Cron 工具注册在 E2E 测试中失败，影响自动化工作流可靠性。高评论量表明社区对回归影响的担忧。
- https://github.com/QwenLM/qwen-code/issues/18252

### 3. **E2E 测试 — web-shell-live-journal-recovery.test.ts** (#19056)
- **评论数**：43 | **状态**：OPEN，needs-triage
- **重要性**：2026-12-03 新建，journal 恢复测试失败可能影响生产环境中会话持久性保证。
- https://github.com/QwenLM/qwen-code/issues/19056

### 4. **P1：外部工作空间删除无法处理首次配置中的未完成状态** (#18606)
- **评论数**：15 | **状态**：CLOSED
- **重要性**：关键竞态条件：活跃配置期间执行工作空间删除会留下孤立资源。已关闭——社区等待修复验证。
- https://github.com/QwenLM/qwen-code/issues/18606

### 5. **P1：外部工作空间引导间歇性拒绝 Worker 声明** (#18648)
- **评论数**：7 | **状态**：OPEN
- **重要性**：外部工作空间配置在会话绑定前间歇性失败，阻塞多租户部署。
- https://github.com/QwenLM/qwen-code/issues/18648

### 6. **OCI Generative AI 提供商预设请求** (#16332)
- **评论数**：7 | **状态**：OPEN
- **重要性**：Oracle Cloud Infrastructure 集成功能请求；社区对扩展 AWS/GCP/Azure 以外提供商生态的兴趣。
- https://github.com/QwenLM/qwen-code/issues/16332

### 7. **Arch Linux 打包 Node 版本冲突** (#18601)
- **评论数**：6 | **状态**：OPEN
- **重要性**：官方 Arch 包锁定 Node 24，但 Qwen Code 仅支持 >=22，造成 Linux 用户困惑。暴露打包一致性问题。
- https://github.com/QwenLM/qwen-code/issues/18601

### 8. **P1：v0.28.7 工作树保留导致事件循环冻结 6-8 分钟** (#18489)
- **评论数**：4 | **状态**：OPEN
- **重要性**：O(N²) 算法在大型仓库（300k 文件快照）中造成严重性能退化，影响生产环境中守护进程稳定性。
- https://github.com/QwenLM/qwen-code/issues/18489

### 9. **ECS Runner：hz7–hz11 泄漏 Docker 容器直至磁盘占满** (#18603)
- **评论数**：4 | **状态**：OPEN
- **重要性**：2026-11-28 真实事故导致根磁盘达到 100%；缺失清理服务导致 CI 基础设施资源耗尽。
- https://github.com/QwenLM/qwen-code/issues/18603

### 10. **Gemini 2.5 Pro/Flash 输出 Token 被限制为 8K 而非 64K** (#18629)
- **评论数**：4 | **状态**：OPEN
- **重要性**：模型能力不匹配导致用户无法利用 Gemini 完整的 65K Token 输出，限制了长文本生成场景。
- https://github.com/QwenLM/qwen-code/issues/18629

---

## 4. 重要 PR 进展

### 1. **feat(web-shell): 为子会话任务添加 Stop 控制** (#18832) — OPEN
- 在子会话任务面板为运行中的任务添加 Stop 按钮，复用现有 `DaemonClient.cancel()` 基础设施。
- https://github.com/QwenLM/qwen-code/pull/18832

### 2. **feat(serve,web-shell): 直接远程会话访问和只读 Host 视图** (#19119) — OPEN
- 实现远程会话访问提案 Phase 1：支持浏览器直接访问远程 Qwen 子会话，以及只读查看隐藏的 Agent Host 会话。
- https://github.com/QwenLM/qwen-code/pull/19119

### 3. **fix(cli): 添加独立的 turn-index 和 transcript 路由** (#12398) — OPEN
- 为独立会话 API 添加 turn-index 和 transcript 分页端点，暴露与工作空间会话相同的轮次导航界面。
- https://github.com/QwenLM/qwen-code/pull/12398

### 4. **fix(web-shell): 将超预算文本附件推迟至文件读取** (#18848) — CLOSED
- 当文本附件超出上下文预算时，发送文件引用让 Agent 从原始文件中读取指定范围，在会话转录中保留有界的引用。
- https://github.com/QwenLM/qwen-code/pull/18848

### 5. **ci: 将 release 和 verification actions 固定到 commit SHA** (#18846) — CLOSED
- 将 54 个外部 action 引用固定到完整 commit SHA，覆盖镜像发布、CUA 驱动和移动端 MCP 发布，确保可复现性。
- https://github.com/QwenLM/qwen-code/pull/18846

### 6. **fix(verify-pr): 双栈 dep-gateway 回退、浅层打包和 guest /dev/fd** (#18824) — CLOSED
- 修复 Firecracker microVM 验证期间发现的四个运行时问题，包括保留公网 IP 地址和启用自动回退。
- https://github.com/QwenLM/qwen-code/pull/18824

### 7. **feat(qwen): 翻译 0.28 根级标志并拒绝 0.28 工具名** (#18811) — CLOSED
- 通过翻译旧版 0.28 标志（`-y` → `--yolo`，`--approval-mode` → `--permission-mode`）确保向后兼容，同时拒绝旧工具名。
- https://github.com/QwenLM/qwen-code/pull/18811

### 8. **feat(hooks): 以 exec 形式使用 args 运行命令钩子** (#18818) — CLOSED
- 命令钩子现可设置 `args` 以直接执行，无需 shell 解析，提升安全性和可预测性。
- https://github.com/QwenLM/qwen-code/pull/18818

### 9. **perf(core): 配置启动期间仅加载一次扩展** (#18806) — CLOSED
- 消除冷启动期间的冗余扩展扫描；hooks、skills、subagents 和工具发现现共享单一扩展缓存。
- https://github.com/QwenLM/qwen-code/pull/18806

### 10. **feat(generated-ui): 将设置应用到运行中的会话** (#18820) — CLOSED
- 关闭 Generated UI 现可立即应用到运行中的会话，无需重建，改善用户工作流控制。
- https://github.com/QwenLM/qwen-code/pull/18820

---

## 5. 功能需求趋势

通过对 issue 和 PR 的分析，揭示以下主导功能方向：

| 主题 | 证据 |
|-------|----------|
| **外部工作空间可靠性** | 多个 P1 议题（#18606、#18648、#18826）针对外部工作空间的配置、引导和会话绑定 |
| **远程会话访问** | PR #19119 实现浏览器直接访问远程会话；issue #18759 请求预热机制 |
| **多提供商扩展** | Issue #16332 请求 OCI Generative AI 预设；Gemini 2.5 (#18629) 和 Kimi K3 (#18627) Token 限制修复 |
| **触控与移动优化** | Issue #18645 跟踪触控友好侧边栏后续跟进；#18601 突出 Arch Linux 打包缺口 |
| **会话与转录可扩展性** | Issue #18710 请求流式所有权验证以移除 32 MiB 限制；#12398 添加独立转录分页 |
| **CLI/Worker 可移植性** | Issue #18501 请求容器化 Worker 的可配置控制端口；#17780 提议 OpenTUI 页脚的精力选择器 |

---

## 6. 开发者痛点

### CI/CD 可靠性
- **Managed Agent 门控失败** 以单议题 140+ 评论量占据社区关注焦点。开发者报告合并被阻塞以及对测试稳定性的不确定性。
- **Docker 容器泄漏** 在 ECS runner（hz7–hz11）中导致真实 ENOSPC 事故，暴露基础设施维护缺口。

### 外部工作空间复杂性
- 外部工作空间功能（近期在 #18114、#18428、#18545 中合并）显现粗糙边缘：配置竞态、引导失败和能力检查不匹配需要紧急稳定化。

### 性能回归
- v0.28.7 在工作树保留中引入 O(N²) 行为（#18489），在大型仓库中导致 6-8 分钟的事件循环冻结——对高级用户是严重回归。

### Token 限制配置错误
- 多个模型预设（Gemini 2.5、Kimi K3）错误地将输出 token 限制在较低值，阻止开发者充分利用模型完整能力。

### 文档缺口
- 开发者指南仍使用 `npm install` 而非 pnpm（#18524），导致本地开发和 CI 之间依赖解析不一致。

---

*日报数据来源于 github.com/QwenLM/qwen-code 在 2026-12-04 的活动*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*