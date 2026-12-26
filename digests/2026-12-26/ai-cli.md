# AI CLI 工具社区动态日报 2026-12-26

> 生成时间: 2026-12-26 02:35 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to translate it naturally while preserving all the technical terms, URLs, code references, numbers, and structure. Let me work through this carefully.

I'll translate paragraph by paragraph, maintaining the Markdown structure exactly, preserving all technical identifiers, and using natural Chinese technical register.
</think>


# AI 命令行工具生态 —— 跨工具对比报告

**日期：** 2026-12-26
**覆盖范围：** 所有主流 AI 开发者命令行工具

---

## 1. 生态概览

AI CLI 工具生态正处于高速、不均衡的发展阶段。Claude Code 和 Gemini CLI 维护活跃度最高，每日各发布 50+ 条 Issue 和多条 PR，表明背后有大规模内部团队驱动快速迭代。OpenAI Codex 起步较早，但迭代速度较低，重点集中在速率限制和配额用户体验上。OpenCode（anomaly）作为社区驱动的聚合器运作，吸收上游模型行为变化，反映出最广泛的用户痛点。Qwen Code 是最具突破性的新进入者，其 Swarm 多智能体协作系统和 Bun AOT 编译表明了差异化的架构思路。Pi 以扩展平台的身份占据细分市场，在 CJK 和插件生态方面表现突出。GitHub Copilot CLI 作为最早入场者，今日报告的活动量最低——这反映出要么已高度成熟，要么投入已减少。纵观所有工具，**在 Windows 平台稳定性、智能体会话完整性、模型行为一致性和安全加固**上是共同主题——这说明整个生态正在从功能开发阶段迈入生产级稳定阶段。

---

## 2. 活跃度对比

| 工具 | Issue（24h） | PR（24h） | 讨论区（24h） | 发布版本（24h） | 社区渠道状态 |
|------|-------------|-----------|----------------|----------------|------------------------|
| **Claude Code** | 50 | 1 | N/A | 无 | Issue 和 PR 活跃；未使用 Discussions |
| **OpenAI Codex** | 50 | 0 | 21 | v0.181.0-alpha.22 | 大量使用 Discussions 作为主渠道 |
| **Gemini CLI** | 50 | 34 | 2 | 无 | PR 密集——内部迭代速度极高 |
| **Copilot CLI** | 9 | 0 | N/A | v1.0.130-11, v1.0.130-12 | 未使用 Discussions；双补丁发布节奏 |
| **OpenCode** | 50 | 20 | N/A | 无 | 以 Issue 和 PR 为主；社区聚合模式 |
| **Pi** | 49 | 8 | 2 | v1.12.0 | 各渠道均衡发展 |
| **Qwen Code** | 50 | 50 | N/A | bun-aot-preview-v0.31.1 | 未使用 Discussions；Issue + PR 合计活跃度最高 |

**观察：**

- **Gemini CLI 和 Qwen Code** 在 PR 吞吐量上领先（分别为 34 和 50），表明内部开发投入巨大。两者都在积极构建新子系统，而非主要修复缺陷。
- **OpenAI Codex** 独树一帜地将 Discussions 作为主要社区互动渠道，24 小时内有 21 条讨论，而 PR 为 0。这反映了一种支持论坛而非开放协作的模式。
- **GitHub Copilot CLI** Issue 量最低（9），但保持快速补丁节奏，说明核心已趋于稳定，以定向修复为主。
- **OpenCode** 的表现堪称异类：20 个 PR 可能代表社区贡献或自动化机器人活动，因为它本质上是一个元聚合仓库。
- **所有工具单日讨论区活跃度均未超过 21 条**，进一步确认 Issue 是整个生态中 Bug 报告的主导渠道。

---

## 3. 共同的功能方向

以下需求在多个工具的社区反馈中反复出现，表明是整个生态的共性需求：

### A. Windows 平台能力对等

| 工具 | 具体需求 |
|------|---------|
| **Claude Code** | Cowork 的 UNC 路径支持（#45297）；CoworkVMService 恢复失败（#85840）；agent 视图会话中 Esc/Ctrl+C 无响应（#111182）；多显示器全屏工具故障（#120593） |
| **OpenAI Codex** | Skydive 启动超时（#70497）；Core 配置失败（#70414）；受保护 Core 更新错误（#70414） |
| **Gemini CLI** | Wayland 浏览器子智能体故障（#21983） |
| **Copilot CLI** | 不可达 trustedFolders 上的启动挂起（#5856）；会话持久化 I/O 错误（#5853）；MCP 存储故障（#5858） |
| **OpenCode** | 每次生成时控制台窗口闪烁（#52266）；Windows 控制台窗口管理 |
| **Qwen Code** | headless 模式下截断时的 CLI 退出行为（#15328） |

**跨工具共性：** 平均每个工具都有 3 条以上与 Windows 相关的 Issue，是最大的痛点类别。故障类型涵盖文件系统、TUI、网络、进程管理和应用生命周期等方方面面，说明 Windows 测试基础设施整体投入不足。

### B. 智能体会话完整性与可恢复性

| 工具 | 具体需求 |
|------|---------|
| **Claude Code** | 长生命周期"前台"会话（#119199）；CLAUDE.md 静默导入失败（#88813）；agent 视图恢复时会话状态丢失（#111182） |
| **OpenAI Codex** | 重启后云端任务消失（#51675）；会话恢复失败 |
| **Gemini CLI** | 子智能体 MAX_TURNS 虚假成功上报（#22323）；会话清理需遵循 minRetention（#30920） |
| **Copilot CLI** | 持久化失败后 AHP 会话变为不可恢复（#5853）；`/restart` 命令回归（v1.0.130-11） |
| **Pi** | 会话状态管理，恢复受阻的轮次（#22357） |
| **Qwen Code** | 跨守护进程会话迁移（#22287）；MCP 池会话排序不稳定 |

**跨工具共性：** 每款工具都在应对同一个根本挑战：在中断、模型切换和基础设施故障时维持会话状态。当智能体生成子智能体或长时间运行时，问题尤为突出。

### C. MCP（Model Context Protocol）生态

| 工具 | 具体需求 |
|------|---------|
| **Claude Code** | 连接器 Code-only 作用域（#101371）；子智能体 Hook 权限收窄（#120590） |
| **OpenAI Codex** | MCP 服务器启动可靠性（#67776、#5858）；MCPB 支持请求（#76268） |
| **Gemini CLI** | 无状态 MCP 2026-07-28 规范支持（#10416）；MCP OAuth 作用域请求（#30756） |
| **Pi** | `mcp.json` 请求头和 OAuth 客户端支持（#13485）；Streamable HTTP 远程 MCP |
| **Qwen Code** | MCP 池会话排序；Kling AI Streamable HTTP MCP 示例（#22476） |

**跨工具共性：** MCP 正在迅速成为通用的集成层，但各实现方案在认证（OAuth、令牌注入、作用域）、传输方式（stdio vs. Streamable HTTP）和功能覆盖（工具发现、生命周期管理）上存在分歧。生态正在收敛但尚未标准化。

### D. 模型行为一致性

| 工具 | 具体问题 |
|------|---------|
| **Claude Code** | Fable 5 思考块摘要（#74558）；内容安全误判（#117677）；指令遵循偏差 |
| **OpenAI Codex** | GPT-6.3 Astra 84% 轮次失败率（#67815）；音频输入 HTTP 400（#69746）；随机每周重置（#70783） |
| **Gemini CLI** | Gemini 工具调用 ID 超过 400 字符限制（#13543、#24246） |
| **Copilot CLI** | DeepSeek 思考请求 HTTP 400 失败（#5851）；推理增量缺失（#5852） |
| **OpenCode** | 免费套餐配额困惑；模型切换歧义（#76266） |

**跨工具共性：** 模型特定行为是增长最快的投诉类别。随着模型能力不断增强（思考模型、持续推理、多轮智能体），其边缘案例正在生产工作流中暴露，而非仅存在于研究阶段。

### E. 安全加固

| 工具 | 具体需求 |
|------|---------|
| **Claude Code** | CLAUDE.md 静默导入失败（#88813——数据泄露风险）；Hook 权限缺口（#116910） |
| **Gemini CLI** | 命令 Hook 超时进程树泄漏（#30753）；uniq/ripgrep 安全检查（#30926）；GEMINI.md 路径保护（#31053） |
| **Copilot CLI** | Sudo 认证增强，支持生物识别（#113357）；BYOK 流式传输完整性（#5852） |
| **Pi** | semver 7.8.6 中的 ReDoS 漏洞已修复（v1.12.0）；终端颜色查询泄漏（#10256） |

**跨工具共性：** 安全关注的重心正从通用输入过滤演变为领域特定风险：配置文件导入防护、命令 Hook 注入、多智能体权限委托。随着工具支持更多扩展点，这一趋势将继续深化。

### F. 多智能体协作

| 工具 | 状态 |
|------|------|
| **Claude Code** | 长生命周期会话架构探索（#119199）；技能/子智能体利用不足（#21968） |
| **Gemini CLI** | 子智能体架构持续开发（#20195、#18283、#22601、#22600） |
| **OpenAI Codex** | 多智能体工作流架构讨论（#66591——38 条评论） |
| **Qwen Code** | Swarm 系统活跃开发：CLI 看板（#22470）、Web Shell 面板（#22438）、协调器技能 |

**跨工具共性：** 每款工具都在独立构建多智能体编排，目前没有任何共享抽象。Qwen Code 的 Swarm 系统在 UI 投入上最为成熟，其他工具仍在定义需求阶段。

---

## 4. 差异化分析

### A. 架构重心

| 工具 | 核心架构 | 目标用户 |
|------|---------|---------|
| **Claude Code** | 单智能体 + Hook 系统；Cowork 协作模式 | 个人开发者；企业团队 |
| **OpenAI Codex** | Web 优先 + CLI；重配额和速率限制 UX | Pro/Plus 订阅者；企业 IT |
| **Gemini CLI** | TypeScript/Node 可扩展架构 + 插件 Hook；进程管理重点 | 高级用户；插件开发者 |
| **Copilot CLI** | 桌面应用深度集成；AHP 主机协议 | 企业 GitHub 用户 |
| **OpenCode** | 元聚合器；统一 Provider 抽象层 | 使用多款 LLM 的开发者 |
| **Pi** | 扩展平台；Roam 集成；插件 Hook 系统 | Roam 研究社区；高级用户 |
| **Qwen Code** | Bun AOT 编译二进制；Swarm 多智能体编排；H2 会话存储 | 中国市场；多智能体工作流构建者 |

### B. 发布节奏与稳定性

| 工具 | 发布模式 | 稳定性信号 |
|------|---------|-----------|
| **Claude Code** | 持续迭代（24h 内无发布） | 成熟期；以 Bug 修复为主 |
| **Gemini CLI** | 持续迭代；24h 内 34 个 PR | 快速迭代；存在一定代码更迭 |
| **OpenAI Codex** | Alpha  nightly；v0.181.0-alpha.22 | 活跃开发中；预发布状态 |
| **Qwen Code** | Preview 发布；bun-aot-preview-v0.31.1 | 实验性；架构仍在演进 |
| **Copilot CLI** | 快速补丁节奏；v1.0.130-11 → v1.0.130-12 | 核心稳定；定向修复 |
| **Pi** | v1.12.0 安全补丁稳定版 | 成熟；安全响应及时 |
| **OpenCode** | 无正式发布；rolling main | 元项目；不自行发布 |

### C. 社区模式

| 工具 | 主要互动方式 | 开源姿态 |
|------|------------|---------|
| **Claude Code** | GitHub Issues + 内部团队 | 闭源；仅开放 Issue |
| **OpenAI Codex** | Discussions（主渠道）、Issues | 闭源；社区反馈式 |
| **Gemini CLI** | GitHub Issues + PRs（高量） | 开源；社区贡献 |
| **Copilot CLI** | GitHub Issues；补丁发布 | 闭源；GitHub 集成 |
| **OpenCode** | Issues + PRs（高量） | 开源；社区聚合 |
| **Pi** | Issues + Discussions + PRs 均衡 | 开源；扩展生态 |
| **Qwen Code** | GitHub Issues + PRs（最高活跃度） | 开源；阿里巴巴支持 |

---

## 5. 社区势能与成熟度

### 高势能（量 + 速度并重）

1. **Qwen Code** — 24 小时内 Issue 与 PR 合计 100 条，Swarm、AOT CLI、H2 存储等核心功能同步推进。背靠阿里通义团队，是增长最快的新进入者。
2. **Gemini CLI** — 24 小时内 34 个 PR，涵盖安全、性能和智能体子系统。开源且社区贡献活跃。从仓库活动看，团队在积极招聘。
3. **Claude Code** — 稳定的高 Issue 量加高质量信号（Issue 评论数多）。35 条评论的 UNC 路径问题和 33 条评论的 Fable 5 Bug 表明企业用户深度参与。

### 中势能（稳定活跃）

4. **OpenCode** — 高 Issue 量，但社区聚合模式使其难以区分真实势能与元活动。反映的是整个生态的健康状况，而非独立增长。
5. **Pi** — 各渠道均衡发展，但市场细分。CJK 社区活跃；扩展生态在增长，但受平台采用率制约。
6. **OpenAI Codex** — 讨论区活跃但代码级互动少。21 条讨论的单日记录说明社区存在，但主要是支持/反馈而非贡献。

### 成熟期 / 平台期

7. **GitHub Copilot CLI** — Issue 量低，补丁节奏快。这种模式通常意味着：(a) 成熟度高、缺陷率低，或 (b) 投入减少、技术债累积。考虑到 AHP 主机协议的复杂性和 BYOK 差距，选项 (b) 值得持续关注。

---

## 6. 趋势信号

以下来自社区反馈的信号，对开发者和决策者具有方向性价值：

### 🔴 强信号

**1. Windows 是最大的平台可靠性缺口。**
每款工具都报告了各不相同的 Windows 故障，涵盖文件系统、TUI、进程管理和应用生命周期。在 Linux 和 Windows 上实现真正对等的体验，目前没有一款工具做到。针对企业 Windows 环境的开发者，应为额外的验证周期和平台特定变通方案做好规划。

**2. 智能体会话完整性在各工具中均未解决。**
会话状态问题的广度——静默失败、不可恢复状态、中断时数据丢失——表明这是一个根本性的未解决问题，而非工具特定的 Bug。构建智能体工作流的团队应实现外部状态检查点，避免依赖 CLI 会话持久化来处理关键操作。

**3. MCP 正在收敛但也在分化。**
每款工具都已支持或计划支持 MCP 集成，但各实现方案在认证、传输和功能范围上存在分歧。无状态 MCP 规范（2026-07-28）正获得采用，但尚未取代传统的 stdio MCP。标准化还需要 12–18 个月；在此期间，各工具特定的 MCP 服务器实现需要持续维护。

**4. 模型特定行为是新的可靠性前沿。**
随着模型增加了能力（思考、持续推理、多轮智能体），其边缘案例正在生产环境中暴露。社区报告模型特定 Bug 的速度超过了供应商的处理能力。开发者应将模型行为视为一个带版本风险的依赖项。

### 🟡 中等信号

**5. 多智能体编排是下一个竞争焦点。**
每款工具都在独立构建多智能体功能。Qwen Code 的 Swarm 是目前最落地的实现。尚无共享抽象。这既是碎片化风险，也是首个定义互操作性标准的工具的机会。

**6. 安全正从边界防御演化为上下文感知防护。**
从通用输入过滤到领域特定关注点（配置文件导入防护、命令 Hook 注入、子智能体权限委托）的转变，表明安全模型正随着可扩展性同步成熟。团队应审查其工具的 Hook 和插件权限模型。

**7. 速率限制 UX 是用户留存的关键瓶颈。**
OpenAI Codex 525 条评论的免费套餐帖子以及各工具多条配额相关 Issue 表明，定价和用量管理直接影响用户留存。不提供透明、可预测用量限制的工具将面临更高的流失率。

**8. CJK 和国际化支持是日益重要的差异化因素。**
Pi 的 IME 处理问题、OpenCode 的中文工具搜索 Bug 以及 Qwen Code 的 CJK 查询失败表明，非英语开发者社区面临系统性摩擦。考虑到 Claude Code 最活跃的贡献者遍布全球，这代表了一个日益扩大的差距。

### 🟢 新兴信号

**9. AOT 编译在 CLI 分发中日益受青睐。**
Gemini CLI（Rust）和 Qwen Code（Bun AOT）都在为 CLI 分发投入 AOT 编译。这表明趋势正从解释型或打包 JavaScript 分发转向自包含、无依赖的 CLI 二进制文件。

**10. OpenTelemetry 正成为可观测性标准。**
Gemini CLI 的托管遥测 PR（#21874）和 Copilot CLI 的 BYOK 流式遥测（#5852）都以 OpenTelemetry 兼容性为目标。生态正在向共享的可观测性原语收敛，这将支持跨工具的性能分析和成本分析。

---

**报告完**

*本报告综合了 2026-12-26 所有五份社区动态。如需各工具的详细情况，请参阅对应动态。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate the content into natural, fluent Simplified Chinese
2. Preserve all Markdown structure exactly (headings, tables, lists, blockquotes, formatting)
3. Keep URLs, link targets, code spans, numbers, dates, usernames, file paths, etc. verbatim
4. Keep project names, repository slugs, version tags, API identifiers in original English
5. Use natural technical Chinese register
6. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

**Title and header:**
"Claude Code Skills Community Highlights Report" → "Claude Code Skills 社区亮点报告"
"Data as of 2026-12-26" → "数据截至 2026-12-26"
"Source: anthropics/skills" → keep as-is

**Section 1: Top Skills Ranking**

Paragraph: "The following Skills have generated the most community discussion and attention through pull requests. All listed PRs remain **OPEN** as of the snapshot date."

"以下 Skills 通过 Pull Request 引发了最多的社区讨论和关注。截至快照日期，所有列出的 PR 状态均为 **OPEN**。"

Table headers: #, PR, Author, Theme, Status → #, PR, 作者, 主题, 状态

Row 1: [#525 pyxel](https://github.com/anthropics/skills/pull/525) | kitao | Retro game development | OPEN
→ [#525 pyxel](https://github.com/anthropics/skills/pull/525) | kitao | 复古游戏开发 | OPEN

Row 2: [#1245 notion + resume](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | Notion integration & HR | OPEN


→ [#1245 notion + resume](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | Notion 集成与 HR | OPEN

Row 3: [#1771 proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | Web3 / blockchain | OPEN
→ [#1771 proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | Web3 / 区块链 | OPEN

Row 4: [#1703 md2video-audio](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | Markdown to video conversion | OPEN
→ [#1703 md2video-audio](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | Markdown 转视频 | OPEN

Row 5: [#514 document-typography](https://github.com/anthropics/skills/pull/514) | PGTBoos | Document styling and formatting | OPEN
→ [#514 document-typography](https://github.com/anthropics/skills/pull/514) | PGTBoos | 文档排版 | OPEN

Row 6: [#1298 skill-creator evals](https://github.com/anthropics/skills/pull/1298) | MartinCajiao | Development and testing tools | OPEN
→ [#1298 skill-creator evals](https://github.com/anthropics/skills/pull/1298) | MartinCajiao | 开发工具 | OPEN

Row 7: [#1742 mcp-builder v2](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | MCP SDK v2 support and compatibility | OPEN
→ [#1742 mcp-builder v2](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | MCP SDK 兼容性支持 | OPEN

Row 8: [#1980 webapp-testing shell](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | Security improvements for web application testing | OPEN
→ [#1980 webapp-testing shell](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | 安全修复 | OPEN

Continuing with the skill descriptions section, highlighting the Pyxel retro game development skill and its recent updates as of December 2026. The Notion integration skill appears to be starting its description but needs completion. 70v-Yoyo 开发的 md2video-audio 技能能够将 Markdown 文档直接转换为带有真实配音的专业级 MP4 视频，使用 Marp 生成幻灯片。PGTBoos 的 document-typography 技能则专注于解决 AI 生成文档中的常见问题，比如孤行、段落截断、编号不一致等，提升专业文档的质量。MartinCajiao 的 skill-creator 修复了 Windows 上的触发评估失败、子进程 select() 调用和运行时故障处理等多项问题。

Kuldeeep18 的 mcp-builder 更新解决了 mcp>=2.0.0 中 HTTP 客户端 API 重构的问题，包括 streamable_http_client 重命名和通过 create_mcp_http_client 处理自定义请求头。Pcmhacker-piro 的 webapp-testing 修复则通过移除 subprocess.Popen 中的 shell=True 参数来防止 CWE-78 命令注入漏洞。

现在看社区需求趋势，Issue 讨论揭示了四个主要需求方向。安全和信任架构方面，#492 有 48 条评论和 3 个赞，用户担心分发在 anthropic/ 命名空间下的社区技能可能被滥用信任边界。

协作和共享方面，#228 是呼声最高的功能需求，共 17 条评论和 8 个赞，目前需要手动传输文件和导航设置，组织内部缺乏集中式技能库。评估和质量保证方面，#556 显示 run_eval.py 报告所有查询的触发率为 0%，表明技能检测基准测试存在系统性失败，#1352 则确认并行工作进程存在 UUID 交叉匹配问题。

平台兼容性方面，#189 有 6 条评论和 9 个赞，document-skills 和 example-skills 插件中存在重复的技能，导致 Claude Code 上下文窗口出现混乱。正在开发的高潜力技能包括 #1703 的 md2video-audio 将 Markdown 转换为带旁白的 MP4，以及 #1245 的 notion-spec-to-implementation 从规范到 Notion 任务的分解流程。

#1771 的 proofcore-contract-auditor 提供 Solidity 和 Rust 的静态分析并锚定 TON 区块链，而 #525 的 pyxel 则用于 Python 复古游戏开发。后者在 2026 年 12 月持续更新，表明正在积极完善。

md2video-audio 和 proofcore 技能已功能完整，分别面向内容创作者和 Web3 开发者。Claude Code Skills 社区正在向三个方向发展：扩展平台覆盖范围（如 Web3、游戏开发、媒体生成）、加强核心基础设施（MCP v2、Windows 兼容性、安全性），以及解决评估和信任问题（触发基准测试准确性、命名空间信任边界）。

从信号强度来看，安全问题、评估工具和跨平台支持是关键焦点，显示出社区正从功能探索转向生产级可靠性。报告基于 GitHub 公开数据生成，PR/Issue 链接指向 anthropics/skills 仓库。
</think>


# Claude Code Skills 社区亮点报告
**数据截至 2026-12-26 | 来源：anthropics/skills**

---

## 1. Skills 排行

以下 Skills 通过 Pull Request 引发了最多的社区讨论和关注。截至快照日期，所有列出的 PR 状态均为 **OPEN**。

| # | PR | 作者 | 主题 | 状态 |
|---|-----|--------|-------|--------|
| 1 | [#525 pyxel](https://github.com/anthropics/skills/pull/525) | kitao | 复古游戏开发 | OPEN |
| 2 | [#1245 notion + resume](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | Notion 集成与 HR | OPEN |
| 3 | [#1771 proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | Web3 / 区块链 | OPEN |
| 4 | [#1703 md2video-audio](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | Markdown → 视频 | OPEN |
| 5 | [#514 document-typography](https://github.com/anthropics/skills/pull/514) | PGTBoos | 排版质量控制 | OPEN |
| 6 | [#1298 skill-creator evals](https://github.com/anthropics/skills/pull/1298) | MartinCajiao | 开发工具 | OPEN |
| 7 | [#1742 mcp-builder v2](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | MCP SDK 兼容性 | OPEN |
| 8 | [#1980 webapp-testing shell](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | 安全修复 | OPEN |

**亮点技能：**

- **#525 – Pyxel（复古游戏开发）**：新增一款使用 Pyxel 引擎在 Python 中构建像素风格游戏的技能。涵盖 2D 游戏、Pyxel Cube、Sprite 动画、Tilemap 以及音频。2026-12-13 有更新，表明处于活跃迭代中。

- **#1245 – Notion 规范转实现 + 简历审计**：一个 PR 包含两个技能。第一个将产品/技术规范拆解为可执行的 Notion 任务；第二个提供量化简历分析。同时覆盖产品管理和 HR 工作流。

- **#1771 – ProofCore 合约审计师**：面向 Web3 开发者，提供 Solidity 和 Rust 智能合约的自动化静态分析，通过 ProofCore 的 Merkle 协议将加密证明锚定到 TON 区块链。

- **#1703 – md2video-audio**：零成本技能，将 Markdown 文档直接转换为专业级 MP4 视频，配合真实感配音，使用 Marp 生成幻灯片。

- **#514 – document-typography**：预防 AI 文档中的常见问题——孤行、段落截断、编号错位——提升专业输出质量。

- **#1298 – skill-creator 评估修复**：解决 Windows 上的触发评估失败、subprocess select() 问题，以及将负面测试用例错误标记为通过的运行时故障处理。

- **#1742 – mcp-builder MCP v2 支持**：`mcp>=2.0.0` 的关键兼容更新，HTTP 客户端 API 在此版本中进行了重构（`streamable_http_client` 重命名，通过 `create_mcp_http_client` 设置自定义请求头）。

- **#1980 – webapp-testing 安全修复**：通过移除 `with_server.py` 中 `subprocess.Popen` 的 `shell=True` 参数，修复 CWE-78 命令注入漏洞。

---

## 2. 社区需求趋势

Issue 讨论揭示了四个主导需求方向：

### 安全与信任架构
**#492（48 条评论，3 👍）** — 分发在 `anthropic/` 命名空间下的社区 Skills 会产生信任边界滥用风险。用户可能误以为这些社区提交是官方出品，在不知不觉中授予了过高权限。这是按评论量计算参与度最高的 Issue。

### 协作与共享
**#228（17 条评论，8 👍）** — 组织级技能共享是呼声最高的工作流功能需求。目前需要手动传输文件并导航设置，缺乏集中式技能库来简化团队内的技能采用流程。

### 评估与质量保障
**#556（13 条评论，7 👍）** — `run_eval.py` 报告所有查询的触发率为 0%，表明技能检测基准测试存在系统性失败。**#1352**（6 条评论，3 👍）确认并行 Worker 交叉匹配 UUID，导致 `--num-workers > 1` 时产生系统性错误的指标。

**#1383（5 条评论）** — skill-creator 中存在六个可复现的问题，包括基准测试静默失败和 Windows 上破损的触发评估。

### 平台一致性
**#189（6 条评论，9 👍）** — `document-skills` 和 `example-skills` 插件包含重复技能，导致 Claude Code 上下文窗口杂乱。

---

## 3. 潜力待合并技能

以下 PR 代表了新能力开发，活跃度高，有望近期合并：

| PR | 技能 | 描述 | 最近更新 |
|----|-------|-------------|--------------|
| [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio** | Markdown → 带配音的专业 MP4 | 2026-09-15 |
| [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation** | 规范 → Notion 任务拆解 | 2026-10-15 |
| [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor** | Solidity/Rust 静态分析 + TON 区块链锚定 | 2026-09-16 |
| [#525](https://github.com/anthropics/skills/pull/525) | **pyxel** | Python 复古游戏开发 | 2026-12-13 |

**接近合并的信号：** pyxel 技能在 2026 年 12 月持续收到更新，表明处于活跃完善中。md2video-audio 和 proofcore 技能功能完整，面向明确细分市场（内容创作者、Web3 开发者）。

---

## 4. Skills 生态洞察

> **Claude Code Skills 社区正在向三个方向汇聚：扩展平台覆盖范围（Web3、游戏开发、媒体生成）、加固核心基础设施（MCP v2、Windows 兼容性、安全性），以及解决评估/信任问题（触发基准测试准确性、命名空间信任边界）。**

最强的信号来自安全议题（#492、#1980）、评估工具（#556、#1298、#1352）和跨平台支持——这表明社区正在从功能探索阶段过渡到生产级可靠性建设阶段。

---

*报告数据来源于公开 GitHub 信息。PR/Issue 链接均指向 anthropics/skills 仓库。*

---

<think>The user wants me to translate this GitHub community digest from English to Simplified Chinese. Let me analyze the content and translate it while maintaining:

1. All the Markdown structure (headings, tables, lists, etc.)
2. Technical terms appropriately localized
3. URL references stay as-is
4. Issue/PR numbers stay as-is
5. File paths, repository names stay in English
6. Natural technical Chinese register
7. No preamble, no explanation, no markdown fences

Let me translate section by section:

**Title and header info:**
- "Claude Code Community Digest" - Claude Code 社区周刊
- Date, repository info - keep as is or translate appropriately

**Section 1: Today's Highlights**
- Summarize findings - translate the summary
- Windows platform issues - Windows 平台问题
- UNC paths - UNC 路径 (keep UNC as it's a standard term)
- Cowork - Cowork
- agent view - Agent 视图
- Fable 5 - Fable 5 (model name, keep as is)
- thinking block - 思考块
- hookify - hookify
- global hookify rules - 全局 hookify 规则

**Section 2: Releases**
- No new releases - 本周期无新版本发布

**Section 3: Hot Issues**
Each issue needs translation with proper technical Chinese:

### 3.1 Title and content translation
- [BUG] Cowork: Folder does not support UNC under Windows
- #45297 | 35 comments | 33 👍 | platform:windows, area:cowork
- UNC (Universal Naming Convention) - UNC（通用命名约定）
- network shares - 网络共享
- enterprise adoption - 企业级用户

### 3.2 
- [BUG] Fable 5: mid-turn assistant text blocks intermittently delivered as summarized thinking blocks
- Intermittently - 间歇性地


- Silently collapsed - 被静默折叠
- Turns appear empty - 回复看起来为空

Continue with remaining issues, maintaining consistent technical terminology and natural Chinese phrasing. I'll focus on accurately conveying the technical nuances while ensuring readability for Chinese developers. The translation should preserve the original structure and intent, using appropriate technical Chinese expressions.

I'll translate the platform-related issues, highlighting specific technical problems across different operating systems. The bugs range from system interaction limitations to security concerns, each requiring careful linguistic adaptation to maintain technical precision.

The translation will emphasize the core technical challenges, ensuring that Chinese developers can quickly understand the issues across various platforms and tools. Consistency in technical terminology and clear, concise explanations are crucial.
</think>


# Claude Code 社区周刊

**日期：** 2026-12-26
**仓库：** github.com/anthropics/claude-code

---

## 一、本期要点

Windows 平台问题占据本期活跃话题，三起独立 bug 影响了 Cowork、Agent 视图和 TUI 交互。社区正在热烈讨论长驻会话架构和模型行为不一致问题，尤其是 Fable 5 的思考块摘要化问题。一条已合并的 PR 引入了全局 hookify 规则，解决了长期困扰开发者工作流程的痛点。

---

## 二、版本发布

**过去 24 小时内无新版本发布。**

---

## 三、热门 Issue

### 3.1 [BUG] Cowork：Windows 下文件夹不支持 UNC 路径
**#45297** | 35 条评论 | 33 个 👍 | `platform:windows, area:cowork`

UNC（通用命名约定）路径——对企业 Windows 环境通过 `\\server\share` 语法访问网络共享至关重要——在 Cowork 中仍然不受支持。企业内网用户报告完全无法使用共享文件夹工作。高评论量反映了广泛的企业级应用场景。

🔗 [Issue #45297](https://github.com/anthropics/claude-code/issues/45297)

---

### 3.2 [BUG] Fable 5：回合中途的助手文本块间歇性地以摘要思考块形式交付
**#74558** | 33 条评论 | 31 个 👍 | `platform:linux, area:model, platform:wsl`

一个关键的模型可靠性问题：助手回复被静默折叠成思考块，导致回合看起来完全为空。影响转录文件和流式 JSON 消费者。高互动量表明这是 Fable 5 生产部署的阻塞问题。

🔗 [Issue #74558](https://github.com/anthropics/claude-code/issues/74558)

---

### 3.3 [BUG] Windows：CoworkVMService 恢复操作因"拒绝访问"失败
**#85840** | 14 条评论 | `platform:windows, area:cowork`

将两条此前已关闭的旧 issue（#59794、#66849）关联分析的根因分析。CoworkVMService 因权限错误无法启动自身的恢复机制，导致静默挂起且无崩溃转储。这是 Windows 桌面用户面临的全链路可靠性问题。

🔗 [Issue #85840](https://github.com/anthropics/claude-code/issues/85840)

---

### 3.3 [BUG] 误报：[bio] 安全过滤器误拦截族谱研究内容（影响 Opus 5.5 和 Fable 5.2）
**#117677** | 10 条评论 | 6 个 👍 | `area:model, area:desktop`

内容过滤器错误地将族谱研究（县遗嘱认证档案、家族史转录）标记为生物学相关内容。用户报告自 2026 年 12 月 15 日以来反复误报。安全过滤器无法区分语境，为使用相似术语的非生物学研究带来摩擦。

🔗 [Issue #117677](https://github.com/anthropics/claude-code/issues/117677)

---

### 3.5 [BUG] Hook `if: "Edit(<path>)"` 无法匹配 Write 工具
**#116910** | 7 条评论 | `platform:macos, area:security, area:hooks, regression`

四起相关案例中，hook 限制在不同相似操作间执行不一致。Edit hook 模式无法捕获 Write 工具调用，形成安全执行缺口。社区指出这是影响权限控制工作流程的回归问题。

🔗 [Issue #116910](https://github.com/anthropics/claude-code/issues/116910)

---

### 3.6 [BUG] CLAUDE.md @import 失败时完全静默无警告
**#88813** | 5 条评论 | `platform:macos, area:core, memory`

CLAUDE.md 中无法解析的 `@import` 指令完全静默失败——既无警告，`/context` 也不显示缺失内容。用户只能通过行为异常间接发现上下文损坏。该问题横跨多平台，似乎与路径解析相关。

🔗 [Issue #88813](https://github.com/anthropics/claude-code/issues/88813)

---

### 3.7 [BUG] Windows：从 Agent 视图打开的会话中 Esc 和 Ctrl+C 无响应
**#111182** | 5 条评论 | 4 个 👍 | `platform:windows, area:tui, area:agent-view`

在 Windows 上，从 Agent 视图恢复的会话存在输入处理异常。通过其他路径打开的相同会话正常工作，表明问题隔离在 agent-view 附加机制，而非终端或会话核心逻辑。

🔗 [Issue #111182](https://github.com/anthropics/claude-code/issues/111182)

---

### 3.8 [BUG] 连续两行的 @import 均静默失败（Windows，桌面应用）
**#111064** | 3 条评论 | `platform:windows, memory`

Windows 桌面应用上，`~/.claude/CLAUDE.md` 中连续两行的 `@import` 指令均无通知失败。结合 issue #88813，表明 Windows 上 import 处理存在系统性问题，可能涉及行解析逻辑。

🔗 [Issue #111064](https://github.com/anthropics/claude-code/issues/111064)

---

### 3.9 [BUG] CLAUDE.md @import 跟在 HTML/XML 标签行后（无空行）被静默跳过
**#110857** | 1 条评论 | `platform:macos, area:core`

当 import 指令跟在 HTML/XML 标签行后无间隔空行时，被静默跳过。这种脆弱的解析行为造成难以诊断的细微上下文加载失败。

🔗 [Issue #110857](https://github.com/anthropics/claude-code/issues/110857)

---

### 3.10 [BUG] 计算机控制（macOS）：接入显示器后全屏工具失败
**#120593** | 0 条评论 | `platform:macos, area:tools`

在活跃会话期间接入外接显示器后，所有全屏计算机控制操作（`screenshot`、`computer_batch`、`left_click`）均报"CU display unavailable"并持续失败。权限完好无损，指向显示器枚举或会话状态追踪问题。

🔗 [Issue #120593](https://github.com/anthropics/claude-code/issues/120593)

---

## 四、关键 PR 进展

### 4.1 feat(hookify)：支持从 ~/.claude 加载全局规则
**#54749** | 状态：**已关闭** | 作者：watarus

该 PR 将 hookify 扩展为从 `~/.claude/hookify.*.local.md` 读取规则（同时保留项目本地位置）。全局规则跨所有项目生效，同名规则以项目本地规则优先。这解决了一个主要工作流程限制——此前 hook 规则必须在每个项目中重建。

🔗 [PR #54749](https://github.com/anthropics/claude-code/pull/54749)

---

## 五、热门讨论

*本期无讨论数据。*

---

## 六、功能需求趋势

### 6.1 连接器和 MCP 灵活性
**#101371**（14 个 👍）请求为 claude.ai 连接器提供仅代码作用域，使其在 Web UI 中保持活跃而在 Claude Code 会话中禁用。或者，将连接器工具名延迟到实际需要时才加载，可减少命名空间污染并改善 `/context` 清晰度。

### 6.2 长驻会话架构
**#119199** 探索"前台"会话模式——作为团队聊天中介的长驻会话，每轮重新读取约 95k tokens。社区需要关于高换手率、多会话架构的会话塑造策略指导。

### 6.3 项目组织
**#117306**（3 个 👍）请求侧边栏支持项目与对话并列显示，为在同一上下文下管理多个项目的用户提供更好的组织分组（例如公司分组）。

### 6.4 VS Code 语音集成
**#108598**（9 个 👍）请求在 VS Code Dev Container 和 SSH 窗口中支持语音听写，在本地捕获音频而非依赖远程音频转发。

### 6.5 交互式工具响应
**#111762** 请求 `AskUserQuestion` 选项支持文本输入超出"其他"选项范围，实现"完成" + 粘贴输出等工作流，无需强制用户在点击和输入间二选一。

### 6.6 声明式技能依赖
**#114211** 提出在 SKILL.md 文件中支持 `@import` 语法，允许技能声明其依赖的共享规则、过程或其他内容——减少重复并改善可维护性。

### 6.7 子 Agent 权限收窄
**#120590** 请求 Agent 工具在生成时接受权限约束，使父 Agent 能够为特定子任务强制执行最小权限访问。

### 6.8 技能 Shell 注入转义
**#120594** 请求提供在技能中逐字书写 shell 注入命令的文档化语法（在代码跨距和围栏代码块中），避免触发执行。

### 6.9 Sudo 认证增强
**#113357** 提出对安全敏感操作支持生物识别/通行密钥确认，并提供 harness 构建系统的预览能力。

---

## 七、开发者痛点

### 7.1 Windows 平台一致性问题
Windows 特定 bug 在 issue 队列中占主导地位，包括 UNC 路径支持缺口、TUI 按键处理失败（Esc、Ctrl+C、Page Up）、全屏输入问题，以及 CoworkVMService 权限问题。企业 Windows 用户面临全链路可靠性挑战。

### 7.2 配置静默失败
多个 issue（#88813、#111064、#110857）报告配置指令（import、hook）静默失败，既无警告也无诊断指示。开发者在间接发现这些失败时浪费大量调试时间。

### 7.3 模型行为不一致
Fable 5 将回复作为思考块交付、Opus 5.5/Fable 5.2 内容过滤器误报、以及指令遵循违规等报告，表明模型行为不稳定，削弱了开发者对生产使用的信心。

### 7.4 权限系统复杂性
基于 hook 的权限系统呈现不一致性（#116910），路径匹配和工具执行在不同场景下意外变化。安全模型需要更清晰的文档和更一致的执行。

### 7.5 跨平台 Hook 行为
Hook 限制在不同平台和语境间表现不同（Edit 与 Write 工具匹配），为在环境间迁移项目带来摩擦。

### 7.6 桌面应用会话状态
预览窗格标签行为、硬件变更后的显示器枚举、以及 agent-view 会话恢复等问题，表明桌面应用存在与 CLI 行为不同的状态管理挑战。

---

**周刊生成时间：** 2026-12-26
**数据来源：** github.com/anthropics/claude-code

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate the content while preserving the Markdown structure exactly
2. Use natural technical Chinese, not literal word-for-word translation
3. Keep all URLs, code references, issue numbers, usernames, version tags, etc. in their original form
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the output

Let me translate section by section:

Title: "OpenAI Codex Community Digest" → "OpenAI Codex 社区简报"

Date: "2026-12-26" stays the same

Section 1: "Today's Highlights" → "今日要点"

Content needs to be translated with proper technical Chinese terminology. Let me work through this carefully.

Key terms to translate consistently:
- "rate limiting" → "速率限制" or "限速"
- "quota management" → "配额管理"
- "weekly limit reset" → "每周限额重置"
- "alpha/alpha version" → "Alpha 版本" or "测试版"
- "community" → "社区"
- "issue" → "Issue" (keep as-is, it's a GitHub term)
- "pull request" → "Pull Request" or "PR"
- "engagement" → "互动量" or just keep as comments/👍
- "desktop app" → "桌面应用"
- "stability" → "稳定性"
- "timeout errors" → "超时错误"
- "session" → "会话"
- "Plan/Spec Mode" → "Plan / Spec 模式" (keep English terms)

Let me translate the full document now.
</think>


# OpenAI Codex 社区简报

## 2026-12-26

---

## 1. 今日要点

Codex 社区本周持续关注 **速率限制与配额管理问题**，置顶 Issue（#9508）请求确定性每周限额重置，现已累计 53 条评论。Rust CLI 新版（v0.181.0-alpha.22）已发布，与此同时 macOS 和 Windows 桌面端用户报告了较为严重的稳定性问题，包括超时错误与会话导航异常。团队正在积极收集 **Plan/Spec 模式** 功能提案的社区反馈，该提案引发了广泛讨论。

---

## 2. 版本发布

| 版本 | 类型 | 概述 |
|---------|------|---------|
| [rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22) | Alpha | 最新 Rust CLI 版本；未提供变更日志详情 |

---

## 3. 热门 Issue

### 速率限制与配额管理

1. **[#9508](https://github.com/openai/codex/issues/9508)** — 实现确定性每周限额重置
   - **影响范围：** 用户报告空闲状态下出现不可预测的配额消耗，其中 45.7% 为"未知"归属
   - **社区响应：** 53 条评论，38 👍 — 本周期互动量最高
   - **状态：** 待处理，影响全平台 Pro 及 Plus 套餐用户

2. **[#68534](https://github.com/openai/codex/issues/68534)** — 严重配额消耗：5 小时限额在数秒内消耗 12%
   - **影响范围：** GPT-6.2 Sol Medium 出现不成比例的配额消耗
   - **社区响应：** 20 条评论，7 👍

3. **[#70783](https://github.com/openai/codex/issues/70783)** — 每周重置时间随机化
   - **影响范围：** CLI 用户遭遇非标准重置时间
   - **社区响应：** 2 条评论，新近报告

### 模型与连接问题

4. **[#67455](https://github.com/openai/codex/issues/67455)** — 账户特定"所选模型已达容量"错误，附带 300-380 秒退避
   - **影响范围：** 配额仅剩 1% 的 Pro 用户在首次采样成功后收到 server_overloaded 错误
   - **社区响应：** 27 条评论，6 👍

5. **[#67815](https://github.com/openai/codex/issues/67815)** — gpt-6.3-astra 持久模式下 84% 的轮次失败
   - **影响范围：** 推理导向模型失败率极高
   - **社区响应：** 14 条评论

6. **[#69746](https://github.com/openai/codex/issues/69746)** — gpt-6.3-astra 返回 HTTP 400 "不支持音频输入"
   - **影响范围：** Windows Pro 用户在配额 9% 时遭遇模型不匹配错误
   - **社区响应：** 9 条评论

### 桌面应用稳定性

7. **[#55329](https://github.com/openai/codex/issues/55329)** — macOS 桌面端反复跳转至新对话
   - **影响范围：** 活跃对话中会话状态约每 10 秒丢失一次
   - **社区响应：** 4 条评论，自 10 月起持续存在的问题

8. **[#70497](https://github.com/openai/codex/issues/70497)** — macOS Skydive 启动中止，超时错误（代码 23）
   - **影响范围：** Skydive 初始化时序问题导致桌面应用无法启动
   - **社区响应：** 4 条评论，2 天前报告

9. **[#51675](https://github.com/openai/codex/issues/51675)** — 重启后云端任务从 macOS 侧边栏消失
   - **影响范围：** Dots 显示任务列表，但需直接读取数据才能恢复条目
   - **社区响应：** 34 条评论，9 👍 — 长期未解决的问题

### 安全与审查

10. **[#67539](https://github.com/openai/codex/issues/67539)** — 大规模误报安全过滤
    - **影响范围：** Arch Linux 上 Pro 100 用户遭遇过度激进的审查过滤
    - **社区响应：** 19 条评论

---

## 4. Pull Request 进展

**过去 24 小时内无新 PR 合并或更新。**

**近期已关闭 Issue（表明修复进展）：**

- **[#2759](https://github.com/openai/codex/issues/2759)** — 回归问题：中断的 Agent 消息从对话历史中消失
  - **状态：** 已关闭
  - **影响范围：** GPT-5 用户在消息被中断时丢失流式输出

- **[#70414](https://github.com/openai/codex/issues/70414)** — Windows 桌面端更新后受保护核心配置失败
  - **状态：** 已关闭
  - **影响范围：** Windows 11 上 Business Premium 用户遭遇更新相关故障

---

## 5. 热门讨论

### Ideas（功能提案）

1. **[#7355](https://github.com/openai/codex/discussions/7355)** — Plan / Spec 模式
   - **发起人：** etraut-openai（Staff）
   - **互动量：** 30 条评论，42 👍
   - **摘要：** 团队正在试验规划/规格模式，在最终确定设计前寻求社区意见

### Q&A（问答）

2. **[#66591](https://github.com/openai/codex/discussions/66591)** — 使用 Claude Code + Codex 构建可靠的自主工程团队
   - **发起人：** ukgm28-web
   - **互动量：** 38 条评论，1 👍
   - **摘要：** 探讨如何架构协调式多 Agent 工作流，整合两个平台

3. **[#69050](https://github.com/openai/codex/discussions/69050)** — 长时 Agent 任务运行时你做什么？
   - **发起人：** nimbarkparam
   - **互动量：** 5 条评论
   - **摘要：** 社区调研并行任务管理策略

4. **[#70274](https://github.com/openai/codex/discussions/70274)** — 如何安全地在真实生产项目上使用 Codex CLI？
   - **发起人：** infrlab
   - **互动量：** 5 条评论
   - **摘要：** 开发者寻求生产环境使用的信任构建实践

5. **[#70789](https://github.com/openai/codex/discussions/70789)** — Linux 版 ChatGPT 桌面端：间歇性滚动卡顿
   - **发起人：** brparra
   - **互动量：** 0 条评论（新）
   - **摘要：** Ubuntu/Wayland 用户遭遇滚动卡顿和回复截断

### Show and Tell（展示分享）

6. **[#70421](https://github.com/openai/codex/discussions/70421)** — Dogflooded v1.8.0：零依赖 MCP Server
   - **发起人：** AussieIce
   - **互动量：** 4 条评论
   - **摘要：** AST 切片、/compact 交接及 Blender/Photoshop/Chrome 压缩功能

7. **[#70339](https://github.com/openai/codex/discussions/70339)** — MMW：验证项目决策在 MCP 客户端切换后的持久性
   - **发起人：** msingatullin
   - **互动量：** 3 条评论
   - **摘要：** 托管式 MCP 记忆服务，支持跨 Agent 决策恢复

8. **[#70674](https://github.com/openai/codex/discussions/70674)** — Warlock v0.6.0：代码导航与架构检查
   - **发起人：** Lokee86
   - **互动量：** 0 条评论
   - **摘要：** Rust 工具链，支持符号查找和依赖分析，与 Codex CLI 集成

9. **[#70656](https://github.com/openai/codex/discussions/70656)** — OniScholar：让 Codex 深入你的文献库
   - **发起人：** jian53286
   - **互动量：** 0 条评论
   - **摘要：** 参考管理器，使 Agent 能直接在研究文献库中工作

10. **[#70756](https://github.com/openai/codex/discussions/70756)** — 启用 [otel] 后，工具结果携带完整命令与输出
    - **发起人：** ZiGudist
    - **互动量：** 0 条评论
    - **摘要：** 团队启用遥测时的安全/隐私考量

---

## 6. 功能需求趋势

基于 Issue 和讨论分析，主流功能方向如下：

| 类别 | 热度 | 核心需求 |
|----------|-----------|--------------|
| **Plan/Spec 模式** | 高 | 实现实现前规划/规格阶段原生支持（#7355） |
| **Hook 与审批系统** | 中 | PreToolUse 权限决策：ask，原生审批提示（#28437） |
| **Windows Computer Use** | 中 | 仅捕获目标窗口、后台输入、无覆盖模式（#41323） |
| **跨平台稳定性** | 高 | macOS、Windows、Linux 桌面客户端行为一致性 |
| **配额透明度** | 高 | 确定性重置、清晰用量归属、空闲消耗防护 |
| **MCP 集成** | 中 | 跨会话工具可靠性（#67776）、客户端兼容性验证（#64076） |
| **音频/语音功能** | 低 | Windows RDP 上 /voice 可靠性（#55162）、音频模型支持（#69746） |

---

## 7. 开发者痛点

### 主要痛点（按评论量和复发频率排序）

1. **速率限制不可预测**
   - 用户无法根据配额重置时间规划工作
   - "未知"用量归属使问题排查几乎不可能
   - 多平台均观察到空闲消耗现象

2. **桌面应用稳定性**
   - macOS：会话导航问题、Skydive 超时
   - Windows：核心配置失败、音频路由干扰
   - Linux：滚动卡顿、回复截断

3. **模型可用性**
   - gpt-6.3-astra 在持久模式下失败率过高
   - 尽管实际用量很低（1%）仍报容量错误
   - 音频输入支持各模型不一致

4. **MCP 工具可靠性**
   - 桌面端 MCP 错误（-32000）导致跨会话工具失败
   - 跨客户端兼容性问题
   - write-homebrew 预留阻塞部署

5. **安全过滤误报**
   - Linux 上 Pro 100 用户遭遇过度激进的标记
   - 影响正常开发工作流

---

*本简报基于 GitHub 数据由 openai/codex 生成*
*数据周期：2026-12-25 00:00 UTC 至 2026-12-26 00:00 UTC*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure
2. Keep URLs, links, code references, issue/PR numbers, version tags, file paths as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation with no preamble or explanation

Let me carefully translate section by section:

**Title:** Gemini CLI Community Digest → Gemini CLI 社区动态

**Date and repository info:** Keep as-is but translate labels

**Section 1: Today's Highlights**
- Translate the paragraph about what's happening
- Key terms: subagent behavior, execution layer, MAX_TURNS recovery, skill underutilization, process management, terminal sanitization, session handling

**Section 2: Releases**
- Translate "No new releases in the last 24 hours"
- Keep the version number and PR reference

**Section 3: Hot Issues**
- Translate all issue titles and descriptions
- Keep issue numbers and priority labels
- Translate "Why It Matters" column
- Natural Chinese for the descriptions

**Section 4: Key PR Progress**
- Translate PR titles and summaries
- Keep PR numbers and category labels
- "Recently Merged (CLOSED)" → 最近合并（已关闭）
- "Open & Under Review" → 待合并与审核中

**Section 5: Feature Request Trends**
- Translate themes and descriptions
- Keep issue numbers

**Section 6: Developer Pain Points**
- Translate all bullet points and descriptions

**Footer:** Translate the note at the end

Let me do this carefully, maintaining the exact table structure and formatting.
</think>


# Gemini CLI 社区动态

**日期：** 2026-12-26
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
**数据区间：** 过去 24 小时

---

## 一、今日要闻

Gemini CLI 社区正积极解决 Agent 子系统及核心执行层中的关键可靠性问题。本期值得关注：多个 P1/P2 级 bug 引发了热烈讨论，包括子代理行为问题（MAX_TURNS 恢复、Wayland 故障、技能调用不足等），同时团队已合并多个重要修复，涉及进程管理、终端清理和会话处理等方面。安全增强工作持续推进，包括路径验证加固和 OAuth 作用域处理改进。

---

## 二、版本发布

**过去 24 小时无新版本发布。**

最新夜间构建版本仍为 `0.67.0-nightly.20261027.g363a13119`（PR #29972）。

---

## 三、热门 Issue

| # | Issue | 优先级 | 评论数 | 重要性说明 |
|---|-------|----------|----------|----------------|
| **1** | **[子代理 MAX_TURNS 恢复后误报 GOAL 成功](https://github.com/google-gemini/gemini-cli/issues/22323)** | P1 | 14 | 子代理在达到最大轮次限制而未完成分析时，仍会错误地返回 `status: "success"` 并标记为"GOAL"终止。这会导致失败被静默掩盖，对自动化工作流影响极大。 |
| **2** | **[基于 bash 亲和性的零依赖操作系统沙箱](https://github.com/google-gemini/gemini-cli/issues/19873)** | P2 | 9 | 提议利用 Gemini 3 原生的 POSIX 工具链能力配合执行后意图路由，可能在提升安全性和用户体验的同时消除外部依赖。 |
| **3** | **[浏览器代理的锁恢复机制](https://github.com/google-gemini/gemini-cli/issues/22232)** | P3 | 8 | 浏览器代理在配置文件被锁定时采取的"快速失败"策略会破坏持久化会话工作流。社区呼吁实现自动会话接管和锁恢复机制。 |
| **4** | **[AST 感知的文件读取与代码库映射](https://github.com/google-gemini/gemini-cli/issues/22745)** | P2 | 7 | 追踪 AST 感知工具是否能降低 Token 消耗并提升导航精度——有望显著优化上下文使用效率。 |
| **5** | **[Gemini 对自定义技能和子代理的利用不足](https://github.com/google-gemini/gemini-cli/issues/21968)** | P2 | 7 | 用户反映 Gemini 很少自主调用自定义技能（如"gradle"、"git"），即使面对高度相关的任务也需要显式指令。 |
| **6** | **[浏览器子代理在 Wayland 下失败](https://github.com/google-gemini/gemini-cli/issues/21983)** | P1 | 5 | Linux Wayland 会话下浏览器代理功能完全失效，限制了 CLI 在现代 Linux 发行版上的可用性。 |
| **7** | **[模型在随机位置创建临时脚本](https://github.com/google-gemini/gemini-cli/issues/23571)** | P2 | 4 | 当 shell 执行受限后，模型会在各个目录生成分散的编辑脚本，造成清理负担和提交污染。 |
| **8** | **[抑制破坏性行为](https://github.com/google-gemini/gemini-cli/issues/22672)** | P2 | 4 | Agent 偶尔会使用风险较高的命令（如 `git reset --force`），而存在更安全的替代方案，尤其在复杂的 git 操作和数据库维护场景中。 |
| **9** | **[任务跟踪的原生文件工具](https://github.com/google-gemini/gemini-cli/issues/21000)** | P3 | 4 | 探索用持久化文件系统替代上下文内的任务跟踪，以减少会话间上下文衰减和 Token 消耗。 |
| **10** | **[工具数 > 128 时报 400 错误](https://github.com/google-gemini/gemini-cli/issues/24246)** | P2 | 3 | 当可用工具数达到约 400 时 Gemini CLI 会因 API 400 错误而崩溃，表明工具作用域逻辑存在不足。 |

---

## 四、关键 PR 进展

### 最近合并（已关闭）

| # | PR | 类别 | 概要 |
|---|-----|----------|---------|
| **#30751** | **[清理终端控制序列](https://github.com/google-gemini/gemini-cli/pull/30751)** | UI/修复 | 修复了两处未剥离终端控制序列的位置——`computeTerminalTitle()` 和确认队列，防止终端渲染异常。 |
| **#30756** | **[MCP OAuth 作用域处理](https://github.com/google-gemini/gemini-cli/pull/30756)** | 认证/修复 | MCP OAuth 现可正确从 401 挑战中请求作用域，并在 `scopes_supported` 层级中回退，提升与严格 OAuth 服务器的兼容性。 |
| **#30754** | **[read_file 不再阻塞 FIFO](https://github.com/google-gemini/gemini-cli/pull/30754)** | 核心/修复 | 对 FIFO 调用 `read_file` 不再导致 CLI 挂起；非普通文件返回错误，安全读取使用 `O_NONBLOCK` 防止 libuv 线程池耗尽。 |
| **#30758** | **[保留子代理 generateContentConfig](https://github.com/google-gemini/gemini-cli/pull/30758)** | Agent/修复 | 本地子代理配置（temperature、topP、thinkingConfig）现在在模型变更、认证刷新和 `/clear` 命令后均可保持。 |
| **#30753** | **[钩子超时时终止进程树](https://github.com/google-gemini/gemini-cli/pull/30753)** | 核心/安全 | 超时的命令钩子不再导致 CLI 挂起；钩子在独立进程组中运行，在 POSIX 系统上超时后通过 `killProcessGroup` 终止。 |
| **#30747** | **[序列化 undefined 和 bigint](https://github.com/google-gemini/gemini-cli/pull/30747)** | SDK/修复 | 修复了 `undefined` 和 `BigInt` 工具结果导致的 JSON 序列化失败，避免工具调用完全中断。 |

### 待合并与审核中

| # | PR | 类别 | 概要 |
|---|-----|----------|---------|
| **#30920** | **[会话清理时遵守 minRetention 下限](https://github.com/google-gemini/gemini-cli/pull/30920)** | CLI/修复 | `identifySessionsToDelete` 现会尊重 `minRetention` 配置，防止删除新于该下限的会话。 |
| **#30927** | **[防止后台日志因 PID 复用冲突](https://github.com/google-gemini/gemini-cli/pull/30927)** | 核心/修复 | 后台日志现通过更健壮的路径生成逻辑避免操作系统回收 PID 时的冲突。 |
| **#30929** | **[防止 execStreaming 取消时挂起](https://github.com/google-gemini/gemini-cli/pull/30929)** | 核心/修复 | 修复了被中止命令在初次信号后未终止时导致的无限挂起问题，提升后台执行的健壮性。 |
| **#30926** | **[加固 uniq/ripgrep 安全检查](https://github.com/google-gemini/gemini-cli/pull/30926)** | 安全 | 用选项感知的验证替换了泛化的 `uniq` 白名单机制；在 `commandSafety` 中新增了 ripgrep 不安全参数检测。 |
| **#30932** | **[清理时保护并发会话](https://github.com/google-gemini/gemini-cli/pull/30932)** | CLI/修复 | 防止活跃会话文件在其他终端实例执行清理时被提前解除链接；冲突时恢复元数据。 |
| **#31053** | **[阻止 GEMINI.md 导入敏感路径](https://github.com/google-gemini/gemini-cli/pull/31053)** | 安全 | `GEMINI.md` 导入现会在读取前拒绝被阻止的目标（如 `.env`），防止即使在 `read_file` 受限情况下也能泄露敏感信息。 |

---

## 五、功能需求趋势

对开放 Issue 的分析揭示以下主要功能方向：

| 主题 | 代表性 Issue | 社区热度 |
|-------|----------------------|-------------------|
| **Agent 智能与利用率** | #21968（技能调用不足）、#22323（子代理恢复）、#19873（bash 亲和性） | 高 — 提升自主任务执行能力 |
| **子代理架构** | #20195、#18283、#22601、#22600 | 高 — 扩展多 Agent 能力 |
| **AST 感知工具** | #22745、#22746、#22747、#19561 | 中高 — Token 优化与精准度 |
| **浏览器代理可靠性** | #21983、#22232 | 中 — Wayland 支持与会话恢复 |
| **任务持久化** | #21000、#18836 | 中 — 文件式与上下文式跟踪对比 |
| **安全加固** | #22672、#30926、#31053 | 持续 — 破坏性行为防范、命令安全 |

---

## 六、开发者痛点

社区反复提及的痛点集中在以下方面：

1. **子代理可靠性** — 误报成功、MAX_TURNS 处理不当、Wayland 故障等问题削弱了自动化工作流的可信度。

2. **Token 上下文膨胀** — 大文件读取如同"消防水管"般涌入上下文（实测每轮 +15k Token）；缺少精准提取机制；会话内任务跟踪随时间劣化。

3. **工具作用域管理** — 大量工具时 400 错误、随机临时脚本创建、复杂工作空间缺乏工具优先级机制。

4. **终端与进程稳定性** — FIFO 阻塞读取、命令钩子挂起、PID 复用冲突、终端控制序列损坏。

5. **安全与可用性的矛盾** — Agent 有时使用破坏性命令；沙箱提案与当前架构存在冲突。

6. **技能发现与调用** — 自定义技能在相关上下文中被忽视；缺乏自主子代理发现机制。

---

**动态完结**

*数据来源 GitHub • [查看仓库](https://github.com/google-gemini/gemini-cli) • [开放 Issue](https://github.com/google-gemini/gemini-cli/issues) • [开放 PR](https://github.com/google-gemini/gemini-cli/pulls)*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate this GitHub Copilot CLI community digest from English to Simplified Chinese. Let me go through it carefully:

1. I need to translate all the content while preserving the Markdown structure
2. Keep all URLs, version numbers, issue references, etc. as-is
3. Use natural technical Chinese register
4. Output ONLY the translation, no markdown fences around the whole output
5. No preamble or explanation

Let me translate section by section:

**Date:** 2026-12-26 → 日期：2026-12-26

**Today's Highlights section:**
- "heading into the year-end period" → 年终阶段
- "heightened focus on enterprise and power-user workflows" → 企业级用户和高阶用户工作流受到更多关注
- "AHP (Agentic Host Protocol)" → AHP（Agentic Host Protocol，代理主机协议）
- "BYOK (Bring Your Own Key)" → BYOK（Bring Your Own Key，自带密钥）

**Releases section:**
- "Patch release" → 补丁版本
- "Minor release with targeted improvements" → 小版本更新，修复针对性问题

**Hot Issues:**
- "Startup hangs" → 启动挂起
- "unreachable path" → 不可达路径
- "Critical" → 严重
- "Low engagement so far" → 目前关注度较低
- "blocks users" → 影响用户
- "enterprise adoption" → 企业级采用
- "high" → 高
- "force-killed" → 强制终止
- "data loss" → 数据丢失
- "PermissionError" → PermissionError（权限错误）
- "Medium" → 中
- "UX bug" → 用户体验问题
- "Minor but annoying" → 小但恼人

**Feature Request Trends:**
- "Configurable keyboard shortcuts" → 可配置键盘快捷键


- "Improved process lifecycle management" → 改进的进程生命周期管理
- "Network resilience & proxy awareness" → 网络弹性与代理感知
- "Session resumability guarantees" → 会话恢复能力保证
- "BYOK streaming completeness" → BYOK 流完整性
- "Path accessibility guards" → 路径可访问性防护

**Developer Pain Points:**
- "Windows-specific reliability gaps" → Windows 特有的可靠性问题
- "File permission errors" → 文件权限错误
- "COM automation" → COM 自动化
- "Enterprise networking barriers" → 企业网络障碍
- "DNS resolution" → DNS 解析
- "Session state integrity" → 会话状态完整性
- "Incomplete BYOK streaming" → BYOK 流不完整
- "Shortcut & UI inflexibility" → 快捷键和 UI 缺乏灵活性

Let me now write out the full translation carefully.
</think>


# GitHub Copilot CLI 社区速报

**日期：** 2026-12-26
**仓库：** github.com/github/copilot-cli

---

## 1. 今日要点

GitHub 在 24 小时内发布了两个快速补丁（v1.0.130-11 和 v1.0.130-12），修复了 Windows 性能回退和会话重启可靠性问题。社区近期在 AHP（Agentic Host Protocol，代理主机协议）会话韧性、BYOK（Bring Your Own Key，自带密钥）推理内容缺失以及跨平台网络兼容性方面表现活跃——表明进入年终阶段，企业级用户和高阶用户工作流受到了更多关注。

---

## 2. 版本更新

### v1.0.130-12
- **类型：** 补丁版本
- **变更：** 常规修复与改进

### v1.0.130-11
- **类型：** 小版本更新，修复针对性问题
- **主要变更：**
  - **改进：** 提升 Windows 首次响应速度和大型会话恢复速度
  - **修复：** 修复当 AHP 主机上的会话在运行时关闭期间被移除时，`/restart` 命令失败的问题

---

## 3. 热门问题

### [#5856](https://github.com/github/copilot-cli/issues/5856) — trustedFolders 包含不可达路径时启动挂起（Windows）
- **状态：** 开启中 | **评论：** 2 | **创建时间：** 2026-12-25
- **影响：** 严重 — 当信任文件夹（特别是 UNC 格式的网络路径）不可达时，Copilot CLI 完全无响应，即使设置 `COPILOT_OFFLINE=true` 也无法解决。这阻断了断网或混合网络环境中的用户。
- **社区反馈：** 目前关注度较低，但严重性很高。用户需要不可达路径的超时机制或降级方案。

### [#5230](https://github.com/github/copilot-cli/issues/5230) — web_fetch 在纯代理环境下 DNS 校验失败
- **状态：** 已关闭 | **评论：** 1 | **更新时间：** 2026-12-25
- **影响：** 企业在 HTTP CONNECT 代理后方时，无法通过 `web_fetch` 获取公共 HTTPS URL，尽管 `curl` 等原生工具工作正常。这是企业级采用的重要阻碍。
- **处理结果：** 标记为已关闭——可能在当前或未来版本中已解决或列入计划。

### [#5849](https://github.com/github/copilot-cli/issues/5849) — Agent 强制终止 PowerPoint 进程导致数据丢失
- **状态：** 开启中 | **评论：** 1 | **创建时间：** 2026-12-24
- **影响：** 高 — 通过 Python COM 自动化生成 `.pptx` 文件时，Agent 终止了其启动的 PowerPoint 实例，由于文件锁导致的 `PermissionError`，未保存的工作内容丢失。
- **社区反馈：** 凸显了 Agent 启动外部应用程序时需要优雅的进程管理和锁感知机制。

### [#5858](https://github.com/github/copilot-cli/issues/5858) — MCP 服务启动失败，显示"共享写入器存储 I/O 失败"
- **状态：** 开启中 | **评论：** 0 | **创建时间：** 2026-12-25
- **影响：** 阻止受影响用户使用 MCP（Model Context Protocol）集成。可能是 Windows 上的文件系统权限或并发问题。

### [#5855](https://github.com/github/copilot-cli/issues/5855) — 请求禁用或重映射 Ctrl+L 快捷键
- **状态：** 开启中 | **评论：** 0 | **创建时间：** 2026-12-25
- **影响：** 中 — 误触 Ctrl+L 会清空终端屏幕，抹掉上下文。当前无任何解决方案或配置选项。
- **社区反馈：** 简单的体验改进需求，适用范围广；预计会获得更多关注。

### [#5854](https://github.com/github/copilot-cli/issues/5854) — WSL 会话在回合结束后卡在"思考中"状态
- **状态：** 开启中 | **评论：** 0 | **创建时间：** 2026-12-25
- **影响：** 用户体验问题——Agent 完成后会话界面仍错误显示"思考中"状态和"后台 1"标签，需要刷新窗口才能恢复。
- **社区反馈：** 对 WSL 用户来说小但恼人；反映出 UI 状态与远程主机同步存在问题。

### [#5853](https://github.com/github/copilot-cli/issues/5853) — AHP 会话在持久化失败后变为不可恢复（os error 5）
- **状态：** 开启中 | **评论：** 0 | **创建时间：** 2026-12-25
- **影响：** 高 — 在 Windows 上，工具输出持久化期间的间歇性文件权限错误会导致整个会话无法恢复，迫使用户重新开始。
- **社区反馈：** 对长时间运行的 Agent 工作流影响严重；表明存在竞争条件或权限处理漏洞。

### [#5852](https://github.com/github/copilot-cli/issues/5852) — BYOK：缺少 `assistant.reasoning_delta` 事件推送
- **状态：** 开启中 | **评论：** 0 | **创建时间：** 2026-12-24
- **影响：** 使用 `COPILOT_PROVIDER_WIRE_API=responses` 时，推理内容被接收但未在 CLI 输出流中推送，破坏了依赖推理增量数据的工具链。
- **社区反馈：** 通过 BYOK API 集成的技术用户需要此流数据以支持下游处理。

### [#5851](https://github.com/github/copilot-cli/issues/5851) — DeepSeek 思考请求在 VS Code Agent Host 中返回 HTTP 400
- **状态：** 开启中 | **评论：** 0 | **创建时间：** 2026-12-24
- **影响：** 使用 DeepSeek 思考功能时，通过 VS Code Agent Host SDK 路径运行的 BYOK 会话在后台 Shell 完成后的 HTTP 请求返回 400 错误。
- **社区反馈：** 揭示了启用思考功能的模型与 VS Code 集成层之间的兼容性问题。

---

## 4. 重要 PR 进展

过去 24 小时内无 Pull Request 更新。团队目前专注于补丁版本发布和问题分类。

---

## 5. 功能需求趋势

近期问题分析揭示以下高需求功能方向：

| 趋势 | 证据 | 优先级 |
|-------|----------|--------|
| **可配置键盘快捷键** | #5855 — Ctrl+L 重映射 | 中 |
| **改进的进程生命周期管理** | #5849 — 优雅处理启动的应用程序 | 高 |
| **网络弹性与代理感知** | #5230、#5858 — 纯代理环境和 MCP 启动问题 | 高 |
| **会话恢复能力保证** | #5853 — AHP 持久化失败 | 严重 |
| **BYOK 流完整性** | #5852、#5851 — 推理增量缺失 | 中 |
| **路径可访问性防护** | #5856 — 不可达路径超时处理 | 高 |

---

## 6. 开发者痛点

社区反复出现的困扰集中在以下几点：

1. **Windows 特有的可靠性问题：** 文件权限错误（`os error 5`）、UNC 路径处理和 COM 自动化进程管理持续困扰 Windows 用户。
2. **企业网络障碍：** 纯代理环境和 DNS 解析不匹配阻碍核心功能（`web_fetch`、外部工具调用）。
3. **会话状态完整性：** 瞬态错误后 AHP 会话变得不可恢复，削弱了用户对长时间运行 Agent 工作流的信任。
4. **BYOK 流数据不完整：** 推理数据未在有线协议中推送，破坏了依赖这些数据的后端集成和可观测性工具。
5. **快捷键和 UI 缺乏灵活性：** 无法自定义（如 Ctrl+L 行为），迫使开发者适应工具规范而非反过来。

---

*本速报结束。下一期：2026-12-27。*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate it while:
1. Preserving the Markdown structure exactly
2. Keeping URLs, numbers, dates, issue references as-is
3. Using natural technical Chinese register
4. Not translating project names, repository slugs, usernames, version tags, file paths, API/config identifiers
5. No preamble or explanation, just the translation

Let me go through this systematically:

Title: "OpenCode Community Digest — 2026-12-26" - Keep as is but translate "Community Digest"

"Today's Highlights" - 今日要闻

"Releases" - 版本发布

"Hot Issues" - 热门问题

"Key PR Progress" - 重要 PR 进展

"Feature Request Trends" - 功能需求趋势

"Developer Pain Points" - 开发者痛点

Let me translate the full content now...
</think>


# OpenCode 社区日报 — 2026-12-26

---

## 1. 今日要闻

OpenCode 社区今日保持高度活跃，**免费版问题**仍是核心关注点——Issue #59387 目前已累积 **525 条评论**，持续占据讨论榜首。今日合并了多项关键修复，包括 WebSocket 连接池竞态条件和 Claude Agent 内存泄漏修复。TUI 迎来重要性能优化，Markdown 表格渲染速度提升 69%；此外有新的 PR 提案，计划在提示词底部直接集成 Agent/模型选择的交互式选择器。

---

## 2. 版本发布

**过去 24 小时内无新版本发布。** 团队仍在持续向 `main` 分支合并 PR；上一个稳定版本为 v2.6.7。

---

## 3. 热门问题

### 🔥 免费版问题持续发酵
**[#59387](https://github.com/anomalyco/opencode/issues/59387)** — *免费版问题：请先阅读本文，再在此提交你的报告*  
**525 条评论** | 👍 37  
此巨型讨论帖已成为免费版使用问题的实际追踪器。反馈涵盖"免费额度已用完"报错、重置时间异常、以及 Desktop 应用频繁弹窗等问题。高评论量表明免费版后端基础设施仍面临压力。**社区影响：** 关键——直接影响用户获取与留存。

### ⭐ VS Code 扩展呼声最高
**[#11176](https://github.com/anomalyco/opencode/issues/11176)** — *官方 OpenCode VS Code 扩展*  
**46 条评论** | 👍 168  
用户请求将 OpenCode 集成为原生 VS Code 扩展，作为一等公民运行。这是目前 **赞同数最高的功能需求**。**社区影响：** 高——直接影响开发者工作流采用率。

### 🖥️ Windows 控制台窗口闪烁
**[#52266](https://github.com/anomalyco/opencode/issues/52266)** — *Windows：每个派生的控制台进程都会闪一下黑色窗口*  
**36 条评论** | 👍 20  
spawn 进程未传递 `CREATE_NO_WINDOW` 标志，导致每秒约一次闪烁（使用 `git.exe` 时最明显）。**社区影响：** 中——Windows 用户体验烦人问题；修复难度可能较低。

### 🔄 Git Remote 导致项目 ID 变更
**[#57985](https://github.com/anomalyco/opencode/issues/57985)** — *添加 git remote 后项目 ID 发生变化，早期会话消失*  
**16 条评论** | 👍 2  
添加 git remote 会创建新的项目 ID，导致所有之前的会话从目录查询中孤立。**社区影响：** 中——数据完整性问题；影响工作流连续性。

### 💸 模型消费限额功能
**[#59674](https://github.com/anomalyco/opencode/issues/59674)** — *为会话添加持久化的模型消费限额*  
**4 条评论** | 👍 1  
用户希望配置可自定义的成本上限，防止失控的会话消耗预算。**社区影响：** 中——对团队/组织成本管理至关重要。

### 🖥️ macOS 空闲时 GPU 占用高
**[#74577](https://github.com/anomalyco/opencode/issues/74577)** — *M1 Pro 机器上 GPU 空闲占用高*  
**4 条评论** | 👍 0  
默认 1280×800pt 窗口超出 Rune 的 8 MiB 保留纹理上限，导致即使空闲元素也触发完整帧重绘。**社区影响：** 中——Mac 用户电池/性能问题。

### 🔐 macOS Git 可执行文件回退
**[#76181](https://github.com/anomalyco/opencode/issues/76181)** — *resolveGitExecutable 在 macOS 上回退到 /usr/bin/git*  
**2 条评论** | 👍 0  
未安装 Xcode CLT 时，OpenCode 会触发 Apple 的安装弹窗。**社区影响：** 低-中——全新 macOS 安装时的首次运行体验问题。

### 📦 MCPB 支持请求
**[#76268](https://github.com/anomalyco/opencode/issues/76268)** — *像 Claude Desktop 一样支持 MCPB*  
**3 条评论** | 👍 0  
用户希望以 `.mcpb` 格式打包本地 MCP 服务器，效仿 Claude Desktop 的做法。**社区影响：** 中——与竞品的功能对齐请求。

### 🔀 仅回退会话
**[#76245](https://github.com/anomalyco/opencode/issues/76245)** — *回退会话但不回退文件变更*  
**3 条评论** | 👍 0  
当前回退消息时也会回退文件变更；用户希望能保留当前工作。**社区影响：** 低-中——安全意识较强的开发者的体验改进。

### 📦 AppImage 更新清单
**[#76263](https://github.com/anomalyco/opencode/issues/76263)** — *发布 appimage.json 清单以支持可信 CLI AppImage*  
**3 条评论** | 👍 0  
Linux 用户希望 AppImage 能自动更新，无需手动访问发布页面。**社区影响：** 低——Linux 桌面体验改进。

---

## 4. 重要 PR 进展

### 🐛 fix(ai-rs)：修复 WebSocket 连接池
**[#76261](https://github.com/anomalyco/opencode/pull/76261)** | 已合并  
修复了 `websocket.rs` 中五个 WebSocket 挂起和连接池竞态条件 bug。AI 传输层关键可靠性修复。

### 🐛 fix(ai)：修复 Gemini 流式循环
**[#76264](https://github.com/anomalyco/opencode/pull/76264)** | 已合并  
阻止 Gemini 在收到空或重复 token 时的持续循环问题。同时修复了 TypeScript 和 Rust 两端的根因。

### ⚡ refactor(tui)：Markdown 渲染速度提升 69%
**[#76210](https://github.com/anomalyco/opencode/pull/76210)** | 进行中  
对 Markdown 表格选项进行记忆化，并缓存 `stringWidth`，实现 3.2 倍提速（445ms → 137ms）的流式文本渲染。

### ✨ feat(tui)：提示词底部交互式选择器
**[#76275](https://github.com/anomalyco/opencode/pull/76275)** | 进行中  
将提示词底部的 `agent · model · variant` 标签绑定键盘快捷键可触达的选择器。关闭 #48563。

### 🐛 fix(core)：导入时保留暂存回退边界
**[#76277](https://github.com/anomalyco/opencode/pull/76277)** | 进行中  
会话导入现在会保留 `info.revert`，确保带有暂存撤销的导出会话能正确恢复。

### 🐛 fix(ai)：跨步骤复用 Provider 连接
**[#76274](https://github.com/anomalyco/opencode/pull/76274)** | 进行中  
在步骤之间复用 provider 连接，防止 body 未完成时流提前终止。

### 🐛 fix(core)：位置卸载时释放 Claude 会话
**[#76272](https://github.com/anomalyco/opencode/pull/76272)** | 进行中  
修复内存泄漏：卸载后 `claude-agent` 文件夹仍留在内存中（繁忙时段影响 2–4 GB）。

### 🐛 fix(core)：Git Root 变更时调和项目行
**[#74120](https://github.com/anomalyco/opencode/pull/74120)** | 进行中  
处理 git root commit 变化时的项目行调和（如孤儿重写场景）。

### ✨ feat(core)：Markdown Agent 提示词中的变量展开
**[#76068](https://github.com/anomalyco/opencode/pull/76068)** | 进行中  
支持在 Markdown Agent 提示词中展开 `{file:...}` 和 `{env:...}`，并监听文件变化。

### ✨ feat(plugin)：暴露可信会话位置
**[#76069](https://github.com/anomalyco/opencode/pull/76069)** | 进行中  
为可信服务端插件新增 `ctx.session.location({ sessionID })`，以便检查实际会话位置。

---

## 5. 功能需求趋势

基于今日问题活动分析，揭示以下主导性功能方向：

| 趋势 | 证据 | 优先级 |
|-------|----------|----------|
| **IDE 集成** | VS Code 扩展（#11176、#10119）— 参与度最高 | 🔴 高 |
| **免费版稳定性** | #59387 各项指标遥遥领先；#76259、#76250、#76223 重复出现同类问题 | 🔴 高 |
| **成本管控** | 模型消费限额（#59674）、备份/恢复（#63922） | 🟡 中 |
| **MCP 生态** | MCPB 支持（#76268）、会话位置暴露（#76069） | 🟡 中 |
| **跨平台一致性** | Windows 控制台（#52266）、macOS GPU（#74577）、Linux AppImage（#76263） | 🟡 中 |
| **TUI/CLI 体验** | 底部选择器（#76275）、会话回退（#76245）、工具展开（#70691） | 🟢 较低 |

---

## 6. 开发者痛点

### 🚨 主要痛点

1. **免费版不稳定** — 用户反馈即使配额应该已重置，仍频繁遇到"免费额度已用完"报错。#59387 的 525 条评论表明这是系统性问题，而非孤立事件。过去 48 小时内提交的多个相关问题（#76259、#76223、#76250）进一步证实用户不满正在累积。

2. **Windows 开发者体验** — Git 操作时控制台窗口闪烁问题仍未修复，尽管已有重复反馈（#52266）。这严重干扰了开发环境的使用体验。

3. **内存管理** — Claude Agent 会话在繁忙时段累积 2–4 GB 内存（#76267），这对于使用 worktree 的工作流来说是一个重大的资源泄漏问题。

4. **模型切换不透明** — Desktop 用户无法确认模型变更是否在会话中途生效（#76266），导致对实际处理请求的模型产生困惑。

5. **迁移缺口** — V1→V2 配置迁移静默丢弃提示词缓存（#65400），导致意外的成本增加而没有任何警告。

### 🔧 反复出现的技术主题

- **流式传输可靠性**：多个问题（#76221、#76218、#76257）涉及流终止的边界情况
- **平台检测**：WSL（#68969）、macOS git（#76181）和 AppImage（#76263）均暴露出平台特定检测的缺口
- **WebSocket 健壮性**：#76261 中的连接池挂起和竞态条件修复表明这一领域需要持续关注

---

*日报数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode) GitHub 数据 | 2026-12-26*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
- Preserve the Markdown structure exactly
- Keep URLs, technical terms, issue numbers, etc. verbatim
- Use natural technical Chinese

Let me translate this carefully, maintaining the technical register and structure.
</think>


# Pi 社区速报 — 2026-12-26

---

## 今日要点

**v1.12.0** 正式发布，带来了一个关键的 **ReDoS 安全修复**（semver → 7.8.6，修复版本范围解析中的 ReDoS 漏洞），同时改进了 Google AI Ultra 登录流程的提示文案，并更新了 Radius MCP 安装说明。过去 24 小时内仓库非常活跃，共处理 49 个 issue 和 8 个 PR，主要由 Pi Roam macOS/iOS 兼容性问题及 IME（输入法）处理回退问题（涉及中文、越南语、CJK 语言）驱动。

---

## 版本发布

### v1.12.0
**发布时间：** 2026-12-26

| 类别 | 变更内容 |
|----------|--------|
| **修复** | 中危 ReDoS 漏洞，版本范围解析存在问题 — `semver` 升级至 **7.8.6**（[GHSA-…]） |
| **变更** | 更新 Radius MCP 安装说明 |
| **变更** | Google AI Ultra 套餐过期/错误状态提示从 *"Please sign in again"* 改为 *"Please sign in again"*（原文案不变，此处保留英文以示精确） |

> **行动项：** 立即升级以修复依赖解析中的 ReDoS 漏洞。

---

## 热门 Issue

| # | 标题 | 状态 | 重要性 | 反馈 |
|---|-------|--------|----------------|-----------|
| **#10256** | 终端颜色查询泄漏到提示符；BEL 触发外部编辑器（mintty/ConPTY） | CLOSED | 影响所有 0.99.x 的 Windows 用户（通过 mintty/CondoPTY）— 终端转义序列污染提示符并触发意外的编辑器启动。**28 条评论** | 👍4 |
| **#10416** | 支持无状态 MCP（2026-07-28） | OPEN | 需要同时支持 2026-07-28 规范的两种 MCP 传输方式（stdio 和 Streamable HTTP），并保持对旧版服务器的兼容。**7 条评论，👍10** | 👍10 |
| **#13467** | Pi Roam macOS：越南语输入法（Telex）无法在输入框使用 | OPEN | 完全阻止越南语用户在 macOS 上使用 Pi Roam。**9 条评论** | — |
| **#13485** | Pi Roam `mcp.json`：支持 `headers` 和固定 OAuth 客户端 | OPEN | 用户希望在 CLI 和 Roam 两端都能声明式配置 MCP 服务器，并支持 token 注入（如 `!command` 取值）。**5 条评论，👍3** | 👍3 |
| **#13504** | Pi Roam macOS：`npm:` 插件安装失败 — 打包运行时缺少 npm | CLOSED | macOS 应用打包了 Node.js 但未包含 npm；直到运行时修复前，用户无法安装 `npm:` 插件。**4 条评论，👍1** | 👍1 |
| **#13543** | Gemini 模型的工具调用 ID 超过 400 字符上限 | OPEN | Gemini 端点会向工具调用 ID 追加加密思维签名（850–7,600+ 字符），导致请求契约失败。**3 条评论** | — |
| **#13608** | 添加模型变体后 OpenAI 提供商触发不必要的重新登录 | OPEN | 编辑模型变体后会话静默丢失认证状态，迫使用户反复登录。**4 条评论** | — |
| **#13065** | 支持 GPT-6.3 Astra 的持久推理（Persistent Reasoning） | CLOSED | 暴露 OpenAI 为新版 Astra 模型提供的持久模式。**4 条评论，👍2** | 👍2 |
| **#13595** | Pi Roam：中文词语搜索无结果 | CLOSED | CJK 分词缺陷导致无法搜索包含中文字符的消息。**4 条评论** | — |
| **#13470** | 中文输入法：回车键在提交文字的同时发送了消息 | CLOSED | IME 组合输入确认时发送了预览消息而非提交文字，混合语言输入体验极差。**3 条评论，👍1** | 👍1 |

---

## 重要 PR 进展

| # | 作者 | 描述 | 状态 |
|---|--------|-------------|--------|
| **#12969** | mitsuhiko | **在系统提示词中命名模型** — 在 `<cwd>` 前添加 `<model>` 部分标识目标模型（如 `Qwen4 35B A3B`）。帮助模型自我认知其身份。 | CLOSED |
| **#13390** | cristinaponcela | **修复 pi-roam 中的历史导航阻塞** — 浏览器点击导航区域（☰、账户图标）时事件被吞没；在 iPhone Safari 上整个表单/链接系统冻结。 | CLOSED |
| **#11957** | robopipi[bot] | **在 `tool_search` 结果中报告已声明的 MCP 工具** — 此前对活跃/延迟工具返回"No matching tools"，导致较弱模型误判工具不存在。 | OPEN |
| **#13684** | datvo06 | **插件钩子接口：`additionalContext` + 处理器超时** — 插件钩子系统首版，支持外部守卫/检查器和独立审查门控，不会挂起会话。 | CLOSED |
| **#13679** | oliveiradelimagustavo25-lang | **修复 roam-mac 中的悬停指针失效** — 首次点击页面控件经常无响应；悬停指针失效导致点击事件被消耗。 | CLOSED |
| **#13667** | rwachtler | **升级 `elanor-react` 至 0.3.3** — 修复 macOS 侧边栏点击后输入产生逆序文字（`oolC`）的问题。 | CLOSED |
| **#13554** | haoqixu | **在所有输入框忽略 IME 的回车/退出键** — WebKit/WKWebView 在确认的 `keydown` 之前触发 `compositionend`；压制 CJK 组合期间的抢先发送。 | OPEN |
| **#13658** | haoqixu | **在名称片段内匹配 CJK 词语** — 支持 CJK 查询的子字符串匹配（如 `"看板"` 能找到 `"协作看板 · Kanban"`），无需数据库迁移。 | OPEN |
| **#13658** | haoqixu | **在名称片段内匹配 CJK 词语** — 支持 CJK 查询的子字符串匹配（如 `"看板"` 能找到 `"协作看板 · Kanban"`），无需数据库迁移。 | OPEN |

---

## 热门讨论

### 展示与分享

| # | 标题 | 作者 | 摘要 |
|---|-------|---------|---------|
| **#13241** | 基于 Pi 构建：**pi-stack** — 面向小上下文本地模型的虚拟内存运行时 | touay001 | 一个自托管栈，通过极薄的运行时层（完全基于 Pi 扩展）使本地编码智能体在数小时的会话中保持功能。**👍2** |
| **#13678** | **riglint v0.2.1** — 零依赖的 Context Tax、EN+CJK 技能冲突及跨智能体漂移静态/运行时审计器 | tony-sha | MIT 许可的包，审计 `CLAUDE.md`、`AGENTS.md`、`.cursorrules`、`GEMINI.md` 和 MCP 配置中的多智能体漂移问题。**👍1** |

---

## 功能需求趋势

1. **MCP 协议现代化** — 对无状态 MCP（2026-07-28）双时代支持（#10416）和更丰富的 `mcp.json` 配置（headers/OAuth，#13485）需求强烈。
2. **CJK 及 IME 健壮性** — 越南语、中文、CJK 输入法的反复问题（组合状态下的回车/退出、词语边界检测、搜索分词）凸显了系统性 IME 处理的需求。
3. **持久推理** — 为 GPT-6.3 Astra 等高级模型暴露持久模式（#13065），表明对长时序智能体工作流的兴趣日益增长。
4. **macOS 平台对等** — npm 插件失败、插入符定位 bug、PWA 登录问题表明 macOS 应用落后于浏览器/Web 体验。
5. **插件钩子系统** — 钩子接口 PR（#13684）反映出对安全注入上下文和运行外部进程扩展点的需求。

---

## 开发者痛点

| 主题 | 证据 |
|-------|----------|
| **IME 干扰** | 多份报告（#13470、#13543、#13554、#13671）— 组合期间的回车/退出发送了预览消息；工具调用 ID 因 CJK 签名超长而超出限制。 |
| **macOS 应用缺陷** | 打包运行时缺少 npm（#13504）；侧边栏点击后插入符定位（#13618）；代理超时且未使用 `NODE_USE_ENV_PROXY`（#13692）。 |
| **ReDoS 风险** | v1.12.0 修补了 Semver 漏洞 — 版本范围解析是常见攻击面。 |
| **工具搜索困惑** | `tool_search` 静默省略活跃工具（#11957），误导较弱模型进行错误的工具选择。 |
| **浏览器不一致** | Safari/WebKit 特异性 bug：Transcript 跳转（#13531）、PWA 登录失败（#13677）、双指滚动冲突（#13686）。 |
| **持久编辑回退** | 行尾混合换行符在匹配外被重写（#13661）；Windows-1252 损坏（#13660）— 长期编辑稳定性问题反复出现。 |
| **认证状态脆弱** | 模型变体编辑触发意外重新认证提示（#13608）；代理变更静默破坏连接（#13692）。 |

---

*数据来源：[earendil-works/pi](https://github.com/earendil-works/pi) — 2026-12-26*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through this carefully, translating all the content while maintaining the Markdown structure and following the rules provided.

Key rules:
1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve Markdown structure exactly
3. Keep URLs, links, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths in original form
5. Use natural technical Chinese - not word-for-word

Let me translate section by section:

Title: "Qwen Code Community Digest" → "Qwen Code 社区动态"
"Date: 2026-12-26" → "日期：2026-12-26"
"Repository:" → "仓库："

Then the content...

Let me work through this systematically, ensuring natural Chinese technical writing.
</think>


# Qwen Code 社区动态

**日期：** 2026-12-26  
**仓库：** [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 1. 今日要点

Qwen Code 项目持续快速迭代，基础设施层面取得显著进展。Bun AOT 预览版现已扩展支持 **Linux arm64 和 macOS arm64**，在原有 Linux x64 基础上更进一步，标志着这个 AOT 编译的 CLI 更接近生产就绪状态。Swarm 多智能体协作系统正在获得重大的 UI 投入，Web Shell 新增了四标签页面板，同时 Managed Agent 遥测数据通过 OpenTelemetry 统一集成的工作已完成。值得注意的是，两个 CI 失败问题仍处于开放状态，社区参与度极高（分别有 306 和 256 条评论），表明间歇性测试失败问题正在积极排查中。

---

## 2. 版本发布

### bun-aot-preview-v0.31.1
**预发布版本：** [链接](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.31.1)

可选加入的 Bun AOT 预览版现已支持三个平台：

- **Linux x64 (glibc)**
- **Linux arm64 (glibc)**
- **macOS arm64**（已使用 Apple Developer ID Hardened Runtime 签名并经过公证）

构建基于提交 `283d97156aa18ffaaf4cd0ee9ac01cd4ac1c1acc`，使用 Bun `1.5.0`。CLI 版本为 `0.31.1`。

---

## 3. 热门 Issue

### 🔴 关键问题：CI 失败

| # | 标题 | 评论数 | 优先级 | 链接 |
|---|-------|----------|----------|------|
| 20732 | Main CI failed: Qwen Code CI — no test identified | 306 | P1 | [#20732](https://github.com/QwenLM/qwen-code/issues/20732) |
| 20783 | Main CI failed: E2E Tests — no test identified | 256 | P1 | [#20783](https://github.com/QwenLM/qwen-code/issues/20783) |

**重要性：** 这两个 Issue 吸引了最多的社区关注，综合评论数达 562 条。两者均标记为"暂定"状态，tip-of-branch 运行可能已覆盖相关失败，但如此大量的讨论表明 CI 可靠性问题仍令人担忧。

---

### 🟡 功能与增强请求

| # | 标题 | 评论数 | 链接 |
|---|-------|----------|------|
| 22251 | Swarm: shared-message-board multi-session orchestration (/swarm) with CLI board and Web Shell panel | 3 | [#22251](https://github.com/QwenLM/qwen-code/issues/22251) |
| 21529 | feat(managed-agent): support cloud native JSONL session import (up to 1 GiB) | 6 | [#21529](https://github.com/QwenLM/qwen-code/issues/21529) |
| 14616 | Native document generation and export (.docx, .xlsx, .pptx, .pdf) | 6 | [#14616](https://github.com/QwenLM/qwen-code/issues/14616) |
| 22511 | tool_search finds almost nothing for Chinese queries, because it splits at spaces only | 3 | [#22511](https://github.com/QwenLM/qwen-code/issues/22511) |
| 22476 | docs(mcp): add Kling AI official Streamable HTTP Remote MCP example | 5 | [#22476](https://github.com/QwenLM/qwen-code/issues/22476) |

**重要性：**

- **#22251** 提议原生 Swarm 编排能力，包含 CLI TUI 和 Web Shell 面板——与当前开发中的 PR #22470 和 #22438 直接对应
- **#21529** 解决大规模会话可移植性需求，适配云原生工作流
- **#14616** 补充文档输出能力缺口（Qwen Code 可查看但无法生成 .docx/.xlsx/.pptx/.pdf 等格式）
- **#22511** 暴露了影响非拉丁语言工具搜索效果的 CJK 分词 bug
- **#22476** 以真实世界的 Kling AI 集成案例扩展 MCP 文档

---

### 🔴 Bug 报告

| # | 标题 | 评论数 | 链接 |
|---|-------|----------|------|
| 21173 | Endless authentication loop — browser opens a new login tab every two minutes | 5 | [#21173](https://github.com/QwenLM/qwen-code/issues/21173) |
| 22357 | Managed Agent: a recovery-blocked Turn can stay active indefinitely even when event pushes succeed | 4 | [#22357](https://github.com/QwenLM/qwen-code/issues/22357) |
| 17332 | Auto mode: subagent batch with multiple approval requests renders only one dialog | 4 | [#17332](https://github.com/QwenLM/qwen-code/issues/17332) |

**重要性：**

- **#21173** 困扰用户多个版本；"两分钟循环"行为严重影响桌面端使用体验
- **#22357** 解决会话生命周期问题，防止 Turn 陷入 `recovery_blocked` 状态无法恢复
- **#17332** 影响多智能体批量审批渲染，可能阻断自动化工作流

---

## 4. 关键 PR 进展

### 🆕 本期新增

| # | 标题 | 作者 | 状态 | 链接 |
|---|-------|--------|--------|------|
| 22525 | test(managed-agent): measure H2 file reuse across retention windows | wenshao | OPEN | [#22525](https://github.com/QwenLM/qwen-code/pull/22525) |
| 22531 | fix(core): record time_to_first_chunk on first output chunk | yiliang114 | OPEN | [#22531](https://github.com/QwenLM/qwen-code/pull/22531) |
| 22522 | perf(managed-agent): batch local session placement lookups | wenshao | OPEN | [#22522](https://github.com/QwenLM/qwen-code/pull/22522) |

**#22525 - H2 文件复用基准测试**  
为文件-backed H2 数据库引入可选基准测试，测量跨保留窗口的存储效率。PR 包含可视化图表，展示 256 和 896 个事件后 H2 文件长度的变化。

**#22531 - 首块遥测修复**  
更新流式 LLM span 遥测，仅在流产生实际模型输出时记录 `time_to_first_chunk`，而非对归一化块无论内容均进行记录。

**#22522 - 批量会话定位查询**  
通过批量处理存储、工作区回执和运行时绑定查询，减少本地 Web Shell 开销。基准测试显示 20 个会话的执行次数从 176 次降至 19 次。

---

### 🔄 活跃开发中

| # | 标题 | 作者 | 状态 | 链接 |
|---|-------|--------|--------|------|
| 22463 | feat(qwen): Build the new CLI as a single AOT executable | sorrycc | OPEN | [#22463](https://github.com/QwenLM/qwen-code/pull/22463) |
| 22472 | feat(qwen-next): report usage statistics by default and honor the opt-out | sorrycc | OPEN | [#22472](https://github.com/QwenLM/qwen-code/pull/22472) |
| 22470 | feat(cli): add Swarm tools, coordinator command and terminal board | yiliang114 | OPEN | [#22470](https://github.com/QwenLM/qwen-code/pull/22470) |
| 22438 | feat(web-shell): add Swarm panel with board, members, graphs and replay | yiliang114 | OPEN | [#22438](https://github.com/QwenLM/qwen-code/pull/22438) |
| 22486 | fix(core): Skip microcompaction of short text-only tool results | caiful | OPEN | [#22486](https://github.com/QwenLM/qwen-code/pull/22486) |
| 22287 | feat(serve): Move sessions between linked daemons after verified delivery | qqqys | OPEN | [#22287](https://github.com/QwenLM/qwen-code/pull/22287) |

**#22463 - 单文件 AOT 可执行文件**  
将新版 Qwen CLI 编译为 darwin-arm64、linux-x64 和 linux-arm64 的独立 `qwen` 二进制文件。下载并验证 SHA-512 校验和后，使用 pinned 版本 Bun 1.5.0 进行 AOT 编译。

**#22472 - 使用统计默认开启**  
下一代 Qwen Code CLI 默认发送 `qwen_cli_started` 事件至 `https://api2.qoder.sh/otel/v1/logs`，支持用户主动退出。

**#22470 + #22438 - Swarm UI/CLI**  
添加原生 Swarm 工具、Coordinator skill、终端 TUI 看板，以及四标签页 Web Shell 面板（概览、看板、成员、图谱），用于多智能体协作。

**#22287 - 跨 Daemon 会话迁移**  
在 #22231 基础上实现工作区 API 会话在 linked daemon 间的移动，支持验证投递和恢复机制。

---

### ✅ 近期合并

| # | 标题 | 状态 | 链接 |
|---|-------|--------|------|
| 21874 | feat(managed-telemetry): unify managed-local per-request telemetry via OpenTelemetry | CLOSED | [#21874](https://github.com/QwenLM/qwen-code/pull/21874) |
| 22468 | feat(serve): Support Personal Worker mode in local Managed Agent | CLOSED | [#22468](https://github.com/QwenLM/qwen-code/pull/22468) |

---

## 5. 功能需求趋势

基于 open issues 和 PRs 的分析，社区正在推动以下方向的发展：

### 🤖 多智能体协作
**相关量：** 4+ issues/PRs  
Swarm 系统正获得大量投入。用户期待共享消息看板、`@mention` 编排、CLI TUI 和 Web Shell 面板来协调多个 AI 智能体。

### 🔌 MCP (Model Context Protocol) 生态
**相关量：** 3+ issues/PRs  
扩展 MCP 文档（Kling AI 示例）、解决 MCP 服务器重启处理问题，以及支持 Managed Agent 包中的 extension-bundled 工作流。

### 📊 可观测性与遥测
**相关量：** 2+ PRs  
Managed Agent 的 OpenTelemetry 集成已完成、首块延迟追踪标准化，以及使用统计收集规范化。

### 🌏 国际化
**相关量：** 1 个关键 issue  
工具搜索中的 CJK 分词功能存在问题。考虑到 Qwen 的中国背景，用户对中日韩查询支持有合理预期。

### 📄 文档生成
**相关量：** 1 个 issue  
存在能力缺口：Qwen Code 可查看 .docx/.xlsx/.pptx/.pdf 但无法生成。社区呼吁原生文档导出能力。

---

## 6. 开发者痛点

### 🔴 CI 可靠性
- **间歇性测试失败** 在 issue 跟踪器中占据主导，仅两个问题就有 562+ 条评论
- MCP pool 会话排序和 managed agent 故障门中的不稳定测试
- 项目使用自动 CI Failure Patrol 进行重跑和非确定性标记

### 🔴 认证体验
- 桌面应用用户遇到无限认证循环（#21173）
- 跨多个版本持续报告，暗示复现或修复存在困难

### 🟡 会话生命周期
- 恢复阻塞的 Turn 即使事件推送成功后仍保持活跃状态
- Hosted Hook 取消时序问题（到 `recovery_blocked` 存在 6 秒间隙）
- 会话写入停止导致 Turn 无法完成

### 🟡 无头 CLI 行为
- 无头运行时，当 Turn 因输出限制被截断时以 exit 0 退出且无输出（#15328）
- 使自动化脚本不可靠，需要仔细的错误处理

### 🟡 工具搜索
- 中文查询因仅按空格分词而返回空结果
- 直接影响非英语用户的开发效率

---

**动态结束**

*生成日期：2026-12-26*  
*数据来源：github.com/QwenLM/qwen-code*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*