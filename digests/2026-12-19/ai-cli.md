# AI CLI 工具社区动态日报 2026-12-19

> 生成时间: 2026-12-19 01:36 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the content while preserving the Markdown structure exactly
2. Keep all project names, repository slugs, usernames, version tags, file paths, API/config identifiers, issue/PR numbers, URLs, and code spans as-is
3. Use natural technical Chinese register - not literal word-for-word
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the output

Let me carefully translate this report section by section.

Key terms to translate consistently:
- AI CLI tools → AI CLI 工具
- GitHub Issues → GitHub Issues（问题追踪）
- PRs → PR（Pull Request）
- Discussions → Discussions（讨论区）
- Release/Releases → 发布版本
- Activity → 活跃度
- Ecosystem → 生态
- Technical Architecture → 技术架构
- Community Momentum → 社区活力
- Trend Signals → 趋势信号
- Model Context Protocol (MCP) → MCP（模型上下文协议）
- Safety classifier → 安全分类器
- false positive → 误判
- cold-start → 冷启动
- token efficiency → Token 效率
- session persistence → 会话持久化
- plugin → 插件
- sandbox → 沙箱
- handoff → 交接
- multi-agent → 多智能体
- cross-session → 跨会话
- cost visibility → 成本可见性
- quota → 配额
- billing → 计费
- startup optimization → 启动优化
- nightly → 每日构建版
- alpha → 预发布版
- stable → 稳定版
- upstream → 上游
- footprint → 覆盖范围 / 生态规模


- signal-to-noise → 信噪比
- durability → 持久性
- compaction → 压缩
- pruning → 剪枝
- collision → 冲突
- credential → 凭据
- OAuth 2.1 DCR → OAuth 2.1 DCR（动态客户端注册）
- Windows parity → Windows 平台一致性
- TUI → 终端用户界面
- WebView → WebView 组件
- AOT → AOT（预编译）
- managed agent → 托管智能体
- per-turn overhead → 每轮开销
- subprocess lifecycle → 子进程生命周期
- taxonomy → 分类体系
- protocol → 协议
- conflict resolution → 冲突解决

现在开始逐段翻译。
</think>


# AI CLI 工具跨平台生态对比报告

## 2026年12月19日

---

## 1. 生态总览

AI CLI 工具生态在2026年底已到达一个重要的成熟度拐点。最初的简单 REPL 封装——围绕大语言模型构建的交互式命令行——已演变为具备丰富插件生态、沙箱执行能力和深度 IDE 集成的多智能体运行时环境。本报告追踪的六款工具， collectively 代表了专业开发者与 AI 结对编程能力交互的主要入口——每个工具都服务于 Anthropic、OpenAI、Google、GitHub 以及开源社区中不同但高度重叠的用户群体。所有平台面临的核心张力一致：**在日益自主的智能体行为与安全性、成本和可靠性之间寻求平衡**。与此同时，**MCP（模型上下文协议）** 已脱颖而出，成为事实上的集成层，六款工具均已实现、扩展或规划 MCP 支持。性能优化——尤其是冷启动延迟、Token 效率和会话持久化——已成为主要的工程角力场，其中 Qwen Code 和 Gemini CLI 正积极推进基于 Rust 的工具链路径。

---

## 2. 活跃度对比

| 工具 | Issues（总计 / 已展示） | PRs（过去24小时） | Discussions | Releases（过去24小时） | 发布频率 |
|------|----------------------:|---------------:|-------------|:-------------------:|----------|
| **Claude Code** | ~300 / 50 已展示 | 1 open | N/A | v2.1.353（1个） | 快（每周稳定版） |
| **OpenAI Codex** | ~120 / 50 已展示 | 22 merged + open | Active（5个热门话题） | 4个 alpha 版本（v0.180.0） | 快速（每日 alpha） |
| **Gemini CLI** | ~150 / 50 已展示 | 10 open | N/A | None | 慢（仅每日构建版） |
| **GitHub Copilot CLI** | ~80 / 50 已展示 | 0 | N/A | v1.0.129（1个）+ patch | 稳定（每月） |
| **OpenCode** | ~100 / 50 已展示 | 10 open | N/A | v2.6.4（1个） | 中等 |
| **Qwen Code** | ~100 / 50 已展示 | 20+ | N/A | None | PR 活跃，未打版本标签 |
| **Pi** | ~50 / 28 已展示 | 36 | N/A | None | 中等 |

> **关于"N/A"与"Inactive"的说明：** Claude Code、Gemini CLI、GitHub Copilot CLI、OpenCode、Qwen Code 和 Pi 均未将 GitHub Discussions 作为社区交流渠道。这些工具的活跃社区互动主要通过 Issues 和 PR 进行。OpenAI Codex 是本组中唯一拥有活跃、繁荣 Discussions 论坛的工具——这反映了其不同的社区文化，而非其他工具的沉寂。

---

## 3. 共同的技术方向

以下需求在多个工具社区中独立出现，彰显了行业层面的技术挑战，而非孤立的功能请求：

### MCP 生态系统标准化

| 工具 | MCP 现状 |
|------|---------|
| Claude Code | v2.1.353 中 MCP server skills GA；远程执行器的插件协调 |
| Gemini CLI | 已请求 OAuth 2.1 DCR 支持；凭据持久化和工具名冲突修复进行中 |
| GitHub Copilot CLI | v1.0.129 中支持加载 `.copilot/mcp-config` |
| OpenCode | MCP 子进程管理问题；插件/技能系统活跃开发中 |
| OpenAI Codex | 桌面应用中 MCP 工具调用失败（-32000 错误）；添加了 OAuth 刷新追踪 |
| Qwen Code | 提议为 Java SDK 提供进程内 MCP 运行时 |

**影响：** MCP 作为集成协议已胜出。剩余工作集中在可靠性、安全性（OAuth 2.1 DCR）和跨会话一致性上。

### 多智能体协作与交接

| 工具 | 具体需求 |
|------|---------|
| OpenAI Codex | `/handover` 命令（#64787）；会话间通信（#69040） |
| Claude Code | 多窗口并行智能体 |
| Pi | 在运行边界处的持久化扩展工作（#13258） |
| Qwen Code | ACP 协议扩展（表单征询） |

**影响：** 从单智能体到多智能体工作流的转变正在加速。工具需要结构化的交接原语、共享会话状态和跨会话通信 API。

### 成本与用量可见性

| 工具 | 具体缺口 |
|------|---------|
| Claude Code | 未归档的成本计量功能；用量限制重置失败 |
| GitHub Copilot CLI | 缺少 ACP `usage_update` 事件发送；请求1小时 prompt 缓存 TTL |
| Gemini CLI | Code Assist Standard 持续 429 RESOURCE_EXHAUSTED |
| OpenCode | 免费套餐配额重置循环；Bun 服务器内存膨胀 |

**影响：** 随着开发者将这些工具用于生产级工作流，账单透明度和配额管理已成为信任关键功能，而非锦上添花。

### 安全分类器可靠性

Claude Code 和 Gemini CLI 均报告安全分类器产生误判，导致：
- 合法网站（如 Amazon.com）被全局屏蔽
- 反馈放大引发的会话卡死循环
- 对无害内容重复注入180+次

**影响：** 为对话式 AI 设计的安全系统正被自主代码生成工作流强力考验，技术术语、构建输出和合法 API 调用定期触发误判。这需要领域感知的安全分类体系，而非简单的阈值调整。

### 跨会话与会话持久性

| 工具 | 请求 |
|------|------|
| Claude Code | 会话列表、多窗口、上下文压缩 |
| OpenAI Codex | 会话中途 `/add-dir`，多仓库上下文 |
| Gemini CLI | 会话列表命令（`--json` 等效） |
| Pi | 压缩摘要膨胀（17k → 164k 字符） |
| Qwen Code | 并发下的会话锁优化 |

**影响：** 所有工具都在发现长时会话的质量会逐渐下降。解决方案包括压缩算法、选择性上下文剪枝、AST 感知读取和结构化会话摘要格式。

---

## 4. 差异化分析

### 目标用户与生态系统

| 工具 | 主要用户画像 | 生态系统集成 |
|------|------------|------------|
| **Claude Code** | 专业开发者、Anthropic 生态用户 | 深度 Claude 模型集成、Anthropic 安全管道、Claude.ai 订阅 |
| **OpenAI Codex** | 高级用户、混合多智能体工作流 | OpenAI API、VS Code 扩展、移动端（iOS/Android）、混合 Claude/Codex 团队 |
| **Gemini CLI** | Google Cloud / Vertex AI 用户 | Google AI、Vertex、Gemini 3 原生能力、Android 集成 |
| **GitHub Copilot CLI** | GitHub 生态开发者 | GitHub、VS Code、ACP 协议、多编辑器（Zed 等） |
| **OpenCode** | 注重可扩展性的开发者 | 插件市场、MCP 生态、多提供商模型聚合 |
| **Qwen Code** | 性能敏感、中文语言用户 | Qwen/通义千问模型、中国云服务商、基于 Rust 的性能优化 |
| **Pi** | 本地优先、注重持久化的开发者 | 本地会话、pi-durable 架构、pi-roam 知识管理 |

### 技术架构

| 工具 | 核心语言 | 架构特色 |
|------|---------|---------|
| **Claude Code** | TypeScript/Node | 安全优先设计；Claude 特定推理提取 |
| **OpenAI Codex** | Rust | 基于 Rust 的运行时；ACP 作为一级协议；每日 alpha 发布节奏 |
| **Gemini CLI** | TypeScript | 智能体中心设计，含 skills/sub-agents；Android 远程控制 |
| **GitHub Copilot CLI** | TypeScript | ACP 原生；插件 skills；MCP server 配置加载 |
| **OpenCode** | Rust + TypeScript（桌面端） | 桌面应用 + 原生 TUI；插件/扩展市场；WebView |
| **Qwen Code** | Rust + Java | Rust CLI/工具层；Java 托管智能体服务器；1.0 内核重构 |
| **Pi** | TypeScript | 本地优先，pi-durable 持久化；pi-roam 知识图谱 |

### 功能重点向量

**性能：** Qwen Code（Rust 扫描器 worker、持久化 CLI worker、消除每轮开销）、Gemini CLI（沙箱加固、启动优化）、OpenCode（Rune 渲染、内存分析）

**智能体可靠性：** Claude Code（安全分类器、MCP skills GA）、Gemini CLI（subagent 恢复、会话隔离）、Qwen Code（托管智能体并发、JDBC 优化）

**协作：** OpenAI Codex（ACP 协议、多会话、混合 Claude/Codex 团队）、GitHub Copilot CLI（ACP + Zed、多编辑器集成）、Claude Code（多窗口进行中）

**可扩展性：** OpenCode（插件市场、技能系统）、Gemini CLI（MCP OAuth 2.1、skills/sub-agents）、GitHub Copilot CLI（插件 skills、`.copilot/mcp-config`）

**平台一致性：** OpenCode（Rune 桌面端）、OpenAI Codex（CLI + 移动端）和 Gemini CLI（Android 远程控制）在跨平台投入上最为显著，但所有工具均报告 Windows 存在差距。

---

## 5. 社区活力与成熟度

### 高频活跃社区

**🔵 OpenAI Codex** — 按提交密度衡量发布速度最快的工具。24小时内四个 alpha 版本，22个 PR 合并，活跃的 GitHub Discussions 论坛中有5个超过27条评论的热门话题。社区对跨工具集成的呼声最高（Claude Code + Codex 混合团队）以及 ACP 协议扩展性。成熟且信噪比高。

**🔵 Claude Code** — 社区规模最大，原始互动量最高（仅 Amazon 屏蔽回归问题就有261条评论）。每周稳定版发布。社区以生产场景为导向——报告真实工作流阻塞问题，而非探索性功能需求。成熟度和可靠性期望极高。

**🔵 Qwen Code** — 考虑到没有带版本标签的发布，活跃度出人意料地高。队列中20+个 PR，完整的1.0 内核重构正在落地，大量基于 Rust 的性能优化工作。社区规模较小但技术深度强，围绕工程实践展开讨论（Bun AOT、JDBC 分配裁剪、Rust walk 算子）。

### 活跃但聚焦的社区

**🟡 Gemini CLI** — PR 活跃度高（10+ open），但过去24小时无发布版本。社区聚焦于智能体可靠性（subagent 恢复、会话隔离、安全反馈循环）和 MCP 生态一致性。规模较小但技术参与度强。

**🟡 OpenCode** — 稳定的发布节奏，重要的上游 Rune 依赖管理，以及活跃的桌面 UI 工作。社区优先关注 UX（会话侧边栏、权限对话框、无障碍访问），而非后端架构。

**🟡 Pi** — 社区较小但贡献者（cristinaponcela）活跃，单日在 pi-roam 和 p4 上提交12+个 PR。社区专注于本地优先的持久化和 onboarding UX。

### 稳健型社区

**🟢 GitHub Copilot CLI** — 每月发布节奏，社区活跃但相对安静。功能请求详尽且面向生产场景（1小时缓存 TTL、ACP 一致性、Windows 凭据管理）。比 Codex 或 Gemini CLI 更少实验性；社区重视稳定性。

---

## 6. 趋势信号

### 1. MCP 作为通用集成层
本报告追踪的六款工具均已向 MCP 收敛以实现可扩展性。剩余的差异化在于可靠性（冲突处理、OAuth 支持、子进程生命周期），而非协议本身。为 MCP 服务器开发的开发者可以以最小适配量瞄准整个生态系统。

### 2. 安全系统正与自主工作流碰撞
为对话式 AI 设计的安全分类器在代码生成场景中失灵——合法的技术内容（Amazon API 调用、数据库查询、构建工具输出）会触发屏蔽。这是一个结构性问题，需要领域感知的安全分类体系，而非简单的阈值调整。Claude Code 和 Gemini CLI 均深受其扰。

### 3. Rust 是事实上的性能语言
六款工具中有三款（OpenAI Codex、OpenCode、Qwen Code）已在性能关键路径上采用或正在采用 Rust。Claude Code 和 Gemini CLI 仍保持 TypeScript 原生，但面临越来越大的冷启动和内存优化压力——而 Rust 能更自然地解决这些问题。这与行业范围内将热路径用 Rust 重写的趋势一致。

### 4. 多智能体工作流是下一个前沿
关于智能体间交接、共享会话状态和会话间通信的讨论出现在四个社区中。技术挑战是巨大的（状态隔离与共享的权衡、交接协议、冲突解决），但需求是明确的。率先干净地解决这一问题的工具将解锁团队级 AI 工程工作流。

### 5. Windows 仍是持续性痛点
每款工具都报告了 Windows 特定问题：凭据累积、阻止内部网络的沙箱限制、WSL 路径解析、孤儿进程和桌面应用一致性问题。Windows 开发者群体庞大，但在 macOS/Linux 面前服务严重不足。这是已知的战略缺口，没有工具在此全面突破。

### 6. 用量计费是信任关键功能
多款工具（Claude Code、Gemini CLI、GitHub Copilot CLI、OpenCode）的社区对不透明或损坏的配额系统感到沮丧。随着这些工具被采纳用于生产开发工作，账单透明度——实时用量、准确的重置、prompt 缓存计费——将成为竞争差异化因素。

### 7. 编译与冷启动延迟是一等公民问题
Bun AOT 评估（Qwen Code #21268）、持久化 Rust 扫描器 worker、冷启动分析，以及每日 alpha 发布都反映了同一个底层压力：开发者期望 CLI 工具近乎即时响应。现在在启动优化上投入的工具将在用户期望上升时拥有结构性优势。

---

*跨工具分析基于2026年12月19日六个仓库的 GitHub 活动数据。所有链接均指向各自的规范仓库。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following all the rules provided:

1. Output ONLY the translation, no preamble or fences
2. Preserve Markdown structure exactly
3. Keep all technical terms, URLs, usernames, PR/Issue numbers as-is
4. Use natural technical Chinese, register of a Chinese developer newsletter

Let me translate section by section:

Title and header:
- "Claude Code Skills Community Highlights Report" → "Claude Code Skills 社区亮点报告"
- "Data as of:" → "数据截止日期："
- "Source:" → "来源："

Section 1: Top Skills Ranking
- "Note:" → "注："
- "Comments: undefined" → "评论数：undefined"
- "skill ranking is based on engagement indicators" → "技能排名基于互动指标"
- "Security-Focused Skills & Fixes" → "安全相关技能与修复"
- "Open" → "开放" or keep as OPEN
- Table headers: PR, Author, Status, Description → PR、作者、状态、描述

Section 2: Community Demand Trends
- "Critical (High Comments)" → "紧急（高评论量）"
- "Feature Requests (Moderate Engagement)" → "功能请求（中等互动）"
- "Technical Debt & Bugs" → "技术债务与缺陷"

Section 3: High-Potential Pending Skills
- "High-Potential Pending Skills" → "高潜力待合并技能"
- "Category" → "分类"
- "Potential Value" → "潜在价值"

Section 4: Ecosystem Insight
- "Skills Ecosystem Insight" → "技能生态系统洞察"
- "trust, reliability, and enterprise-readiness" → "信任度、可靠性和企业级就绪程度"


- "bottleneck" → "瓶颈"

Now I'll render the complete translated document with all formatting and technical terminology preserved in natural Chinese.
</think>


# Claude Code Skills 社区亮点报告

**数据截止日期：2026-12-19**
**来源：github.com/anthropics/skills（Claude Code Skills 官方仓库）**

---

## 1. 热门技能排行

> **注：** 仓库共有 50 个 PR 显示"评论数：undefined"，因此技能排名基于互动指标（更新频率、活跃度）以及关联 Issues 的讨论热度。

### 1.1 安全类技能与修复

| PR | 作者 | 状态 | 描述 |
|-----|--------|--------|-------------|
| [#1980](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | OPEN | **webapp-testing: 避免 shell=True** — 通过移除 `with_server.py` 中未做清理的 shell 执行，消除命令注入风险（CWE-78） |
| [#1771](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | OPEN | **proofcore-contract-auditor** — 针对 Solidity/Rust 的智能合约静态分析，支持 TON 区块链审计证明 |

**讨论要点：** 安全类 PR（#1980）修复了一处关键漏洞，用户/代理的命令字符串被直接传入系统 shell。合约审计师技能反映了 Web3 开发者日益增长的需求。

---

### 1.2 文档处理与质量控制

| PR | 作者 | 状态 | 描述 |
|-----|--------|--------|-------------|
| [#1792](https://github.com/anthropics/skills/pull/1792) | TINGyu123644 | OPEN | **fix(docx): LibreOffice 超时上报为错误** — 验证输出 DOCX 不再携带修订标记 |
| [#1734](https://github.com/anthropics/skills/pull/1734) | rohitjain25 | OPEN | **检测孤立的 docx 批注** — 识别 Word 文档中未关联的批注 |
| [#514](https://github.com/anthropics/skills/pull/514) | PGTBoos | OPEN | **document-typography 技能** — 防止孤行单词、寡妇段落、编号错位等问题 |

**讨论要点：** 对文档保真和排版质量的重视，表明专业文档工作流是一个关键应用场景。

---

### 1.3 新增能力类技能

| PR | 作者 | 状态 | 描述 |
|-----|--------|--------|-------------|
| [#525](https://github.com/anthropics/skills/pull/525) | kitao | OPEN | **pyxel 技能** — Python 复古游戏开发（2D 游戏、像素画、瓦片地图、音效） |
| [#1703](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | OPEN | **md2video-audio 技能** — 通过 Marp 将 Markdown 转换为带真人语音旁白的 MP4 |
| [#1245](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | OPEN | **notion-spec-to-implementation + quantitative-resume-auditor** — 需求规格转任务执行 + 简历定量分析 |
| [#1615](https://github.com/anthropics/skills/pull/1615) | lql341 | OPEN | **scnet-hpc 技能** — HPC 集群操作的 SSH/Slurm 工作流 |

**讨论要点：** 新技能领域多元化：游戏、媒体制作、效率工具和高性能计算。

---

### 1.4 技能基础设施改进

| PR | 作者 | 状态 | 描述 |
|-----|--------|--------|-------------|
| [#1298](https://github.com/anthropics/skills/pull/1298) | MartinCajiao | OPEN | **skill-creator: 隔离触发器评估** — 修复 Windows 兼容性和子进程失败问题 |
| [#1742](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | OPEN | **mcp-builder: 支持 mcp>=2** — 处理重命名的 `streamable_http_client` 及自定义请求头 |
| [#1681](https://github.com/anthropics/skills/pull/1681) | Kuldeeep18 | OPEN | **skill-creator: 支持直接执行** — 启用独立的 `package_skill.py` 执行方式 |

---

## 2. 社区需求趋势

对 50 个 Issues 的分析揭示以下优先级主题：

### 🔴 紧急（高评论量）

| Issue | 作者 | 评论数 | 主题 |
|-------|--------|----------|-------|
| [#492](https://github.com/anthropics/skills/issues/492) | aliksir | **47** | **安全：** 社区技能冒充 `anthropic/` 命名空间下的官方技能 — 信任边界漏洞（3 👍） |
| [#228](https://github.com/anthropics/skills/issues/228) | ghost | **17** | **组织级技能共享** — 当前需手动下载/上传，亟需直接分享链接功能（8 👍） |
| [#556](https://github.com/anthropics/skills/issues/556) | dthau120391 | **13** | **评估触发失败** — `run_eval.py` 产生 0% 触发率；技能永远不触发（7 👍） |

### 🟡 功能请求（中等互动）

| Issue | 作者 | 评论数 | 主题 |
|-------|--------|----------|-------|
| [#1329](https://github.com/anthropics/skills/issues/1329) | WGlynn | 10 | **compact-memory 技能** — 用于紧凑型 agent 状态表示的符号记法（提案） |
| [#1385](https://github.com/anthropics/skills/issues/1385) | YuhaoLin2005 | 8 | **推理质量门控流水线** — 任务前校准、对抗性审查、交付验证 |
| [#1143](https://github.com/anthropics/skills/issues/1143) | Hiimdrew | 7 | **邮箱变更能力** — 防止工作区数据丢失（22 👍 — 赞同数最高） |

### 🛠️ 技术债务与缺陷

| Issue | 作者 | 评论数 | 主题 |
|-------|--------|----------|-------|
| [#1352](https://github.com/anthropics/skills/issues/1352) | liam-ai-reality | 6 | **并行 worker UUID 冲突** — 触发器评估中的静默失败 |
| [#1487](https://github.com/anthropics/skills/issues/1487) | DaKev | 5 | **claude-api 技能耗尽上下文** — 单次调用注入 156k tokens |
| [#1383](https://github.com/anthropics/skills/issues/1383) | zaesche | 5 | **六个可复现的 skill-creator 缺陷** — 布局错配、Windows 支持损坏 |

---

## 3. 高潜力待合并技能

以下活跃 PR 展现出强劲的社区价值，可能即将合并：

| 技能 | 分类 | 作者 | 潜在价值 |
|-------|----------|--------|-----------------|
| **proofcore-contract-auditor** (#1771) | Web3/安全 | ProofCore-Protocol | 将 Claude Code 接入区块链审计 — 尚未开拓的市场 |
| **pyxel** (#525) | 游戏 | kitao | 复古游戏开发 — 热门 Python 库，清晰的应用场景 |
| **md2video-audio** (#1703) | 媒体 | 70v-Yoyo | Markdown 转视频 + 语音旁白，零成本 — 高生产力吸引力 |
| **document-typography** (#514) | 质量控制 | PGTBoos | 解决通用文档生成问题 — 适用范围广 |
| **notion-spec-to-implementation** (#1245) | 效率工具 | mrdesouzaphd-cmyk | 桥接产品需求规格与 Notion 任务 — 企业工作流价值 |
| **scnet-hpc** (#1615) | HPC/科研 | lql341 | 科学计算接入 — 学术界/研究社区 |

---

## 4. 技能生态系统洞察

**社区最集中的需求是对稳健、生产级技能基础设施的追求** —— 证据是最高的 Issue 流量集中在安全治理（#492，47 条评论）、组织协作（#228）和评估可靠性（#556、#1352）—— 而非新技能能力。

这表明，尽管技能市场正在增长（游戏、媒体、Web3、HPC 等领域投稿多元），但生态系统的优先级瓶颈在于技能分发和执行框架本身的**信任度、可靠性和企业级就绪程度**。

---

*本报告基于 github.com/anthropics/skills 仓库活动数据生成。*

---

<think>The user wants me to translate an English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code references verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths in original form
5. Use natural technical Chinese register

Let me translate this carefully, maintaining all the formatting and translating the content into natural, fluent Simplified Chinese technical writing.

Let me go through section by section:

**Title**: Claude Code Community Digest — 2026-12-19
- This is the title, I should translate the English parts to Chinese naturally

**Today's Highlights**
- Translate to natural Chinese technical writing

**Releases**
- Table with English headers - translate headers to Chinese

**Hot Issues**
- Section headers and content
- Table-like structure for issues

**Key PR Progress**
- Table structure

**Feature Request Trends**
- Table structure

**Developer Pain Points**
- Numbered list

**Footer**
- Translate the footer text

Let me do this carefully:
</think>


# Claude Code 社区周报 — 2026-12-19

## 今日要闻

v2.1.353 版本将 **MCP Server Skills** 正式发布为 GA，帮助开发者通过 MCP 协议暴露和调用自定义技能。一个重大 macOS/Chrome 回归问题（#114233）已引发 261 条讨论——自 12 月 5 日起 Claude Code 错误地屏蔽了所有 amazon.com 域名，导致 Amazon Ads、KDP 报告和商品页面访问受阻。计费相关问题也呈上升趋势，多名用户反映遭遇异常用量消耗和重置失败。

## 版本发布

### v2.1.353（2026 年 12 月 18 日）

| 变更项 | 说明 |
|--------|-------------|
| **MCP Server Skills（正式可用）** | 来自 MCP Server 的 Skills 现已正式发布，完成了集成工作 |
| **JSON 模式下的 `earlier_results`** | `claude -p --output-format json` 现在会在后台任务生成后续轮次时包含早期轮次的回答 |
| **`ctrl+x d` 快捷键** | 拒绝被屏蔽的网站或命令后立即跳至下一条提示，不中断工作流 |
| `ima` | 新增功能（详见发布说明） |

[发布页面](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)

---

## 热门 Issue

### 🔴 严重 / 回归问题

**1. [BUG] 自 12 月 5 日起 Amazon.com 完全被屏蔽** — [#114233](https://github.com/anthropics/claude-code/issues/114233)
> 261 条评论 · 359 个 👍 · 平台：macOS · 领域：Chrome

Chrome 中的 Claude 拒绝访问所有 `amazon.com` 地址，提示"因安全限制不允许访问"。该回归问题始于 12 月 5 日，导致依赖 Claude Code 进行电商工作流（Amazon Ads、KDP 报告、商品页面）的用户受到影响。同一个会话在 12 月 4 日前一切正常。

**2. [BUG] 周度 all-models 用量限额未在 12/17 重置** — [#118503](https://github.com/anthropics/claude-code/issues/118503)
> 4 条评论 · 平台：macOS · 领域：计费

用户反映周四 12/17 上午 11 点（ET）其周度 all-models 限额未能重置。Fable 显示 4% 而 all-models 显示 96%——疑似后端同步故障。另一 Issue（#118501）报告在无任何活动的情况下用量突然达到 100%。

### 🟡 高影响

**3. [BUG] Linux 沙箱：.git/config.lock 泄露至宿主机** — [#116167](https://github.com/anthropics/claude-code/issues/116167)
> 1 条评论 · 平台：Linux · 领域：沙箱

沙箱错误地将 `/dev/null` 绑定到不存在的 `.git/config.lock` 文件上，在真实文件系统上创建一个只读文件，导致后续所有 git config 写入操作被系统级阻断。

**4. [BUG] 推理内容泄露至可见输出** — [#118619](https://github.com/anthropics/claude-code/issues/118619)
> 1 条评论 · 平台：Windows · 领域：模型

长会话中曾有一次，模型的推理内容出现在可见回答中而非 thinking 块内。此后该会话被 `reasoning_extraction` 安全分类器永久屏蔽。

**5. [BUG] 安全分类器在无害对话中触发 180+ 次** — [#118367](https://github.com/anthropics/claude-code/issues/118367)
> 1 条评论 · 领域：安全

一个进食障碍相关的安全分类器在两天对话中至少触发了 181 次，而对话中根本不含此类内容。反复注入的指令块可能反而诱导了它本应检测的行为——典型的安全系统反馈循环。

### 🟢 功能请求 / 增强

**6. FEATURE：Claude Code Desktop 多窗口支持** — [#30154](https://github.com/anthropics/claude-code/issues/30154)
> 86 条评论 · 296 个 👍 · 平台：macOS · 领域：Desktop

呼声最高的功能请求之一。Desktop 当前使用单一窗口模型，通过侧边栏切换会话。用户希望获得真正的多窗口支持，以并行处理多任务而无需在标签页间切换。

**7. 远程控制会话的 TTS 朗读 + 语音模式** — [#42700](https://github.com/anthropics/claude-code/issues/42700)
> 60 条评论 · 102 个 👍 · 领域：TUI · 领域：辅助功能

一项辅助功能增强请求，期望在远程控制会话中实现 Claude 回答的文本转语音朗读以及语音输入，以满足视障开发者的需求。

**8. [文档] 未记录的功能："Classify session states"** — [#60955](https://github.com/anthropics/claude-code/issues/60955)
> 4 条评论 · 25 个 👍 · 领域：文档 · 领域：隐私

设置中的"Classify session states"功能没有任何文档说明，但既影响用户隐私也涉及 API 成本。用户质疑哪些数据正在被分类和传输。

### 🔧 工具链 / 开发者体验

**9. [BUG] Windows：孤儿 bash 进程泄露系统句柄** — [#92583](https://github.com/anthropics/claude-code/issues/92583)
> 8 条评论 · 平台：Windows · 领域：Bash

Bash 工具命令在超时后被自动后台化，但会话结束时从不清理，导致孤儿进程持续占用系统句柄和内核池资源，可长达数天。#106483 针对 `tail -f | grep` 管道场景重新打开。

**10. [BUG] 插件 Skills 无法通过短名称调用** — [#118605](https://github.com/anthropics/claude-code/issues/118605)
> 1 条评论 · 平台：Windows · 领域：Skills

插件 Skills 仅在使用完整 `/plugin:skill` 语法时有效。短名称 `/skill` 虽然在自动补全中显示，但实际不会执行任何操作，造成用户对技能是否安装成功的困惑。

---

## 关键 PR 进展

| PR | 贡献者 | 状态 | 摘要 |
|----|--------|--------|---------|
| [#68423](https://github.com/anthropics/claude-code/pull/68423) | Osamaali313 | OPEN | **fix(scripts): 自动化清理脚本不再自动关闭已分配的 Issue** — 防止自动化清理脚本关闭仍有活跃 assignee 的 Issue，维护 maintainer 的工作所有权 |

---

## 功能请求趋势

对 Open Issue 和长期请求的分析揭示以下主导主题：

| 主题 | 代表性 Issue | 社区关注度 |
|-------|----------------------|-------------------|
| **Desktop 多窗口** | #30154 | 296 个 👍，86 条评论 |
| **辅助功能（TTS/语音）** | #42700 | 102 个 👍，60 条评论 |
| **移动端上下文/用量可见性** | #90559 | 持续请求状态指示器 |
| **计费透明度** | #60955, #90559 | 文档缺失、隐藏计量器 |
| **MCP Server 能力** | v2.1.353 发布 | 已 GA |

---

## 开发者痛点

1. **安全分类器过度拦截** — 对合法工作（Amazon、标准构建）的误报，加上分类器反馈循环导致错误放大
2. **Windows 资源泄露** — 孤儿 bash 进程和后台管道持续累积内核句柄
3. **计费可见性缺口** — 影响成本的功能无文档说明，重置行为不一致，用量指示器缺失
4. **插件/Skill 发现困难** — 自动补全提示短名称但实际不工作，损害开发者信心
5. **回归问题响应速度** — 核心浏览功能（Amazon）无预警损坏，两周仍未修复

---

*本周报基于 GitHub 数据生成 · 问题？请提交 [Issue](https://github.com/anthropics/claude-code/issues) 或搜索[现有讨论](https://github.com/anthropics/claude-code/discussions)。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
- Preserve the Markdown structure exactly
- Keep URLs, code, numbers, dates, etc. as-is
- Use natural technical Chinese

Let me translate this carefully.
</think>


# OpenAI Codex 社区日报 — 2026-12-19

---

## 1. 今日要点

Codex Rust 运行时在过去 24 小时内连续发布了四个 alpha 版本（v0.180.0-alpha.4 至 alpha.8），预示着下一个稳定分支正在积极推进中。社区方面，CLI 文件链接路由的长期 bug（#62732）已积累 35 条评论和 70 个 👍，成为最受关注的问题。与此同时，Guardian 审核系统本周集中收到了 8 个 PR，聚焦于转录处理、证据范围界定和审核员状态管理——这表明安全审核流程正在接近一个重要里程碑。

---

## 2. 版本发布

| 版本 | 标签 | 概要 |
|---|---|---|
| `rust-v0.180.0-alpha.8` | 0.180.0-alpha.8 | alpha 系列最新版本；发布说明中无详细变更日志 |
| `rust-v0.180.0-alpha.7` | 0.180.0-alpha.7 | 前一个 alpha 构建版本 |
| `rust-v0.180.0-alpha.5` | 0.180.0-alpha.5 | 前一个 alpha 构建版本 |
| `rust-v0.180.0-alpha.4` | 0.180.0-alpha.4 | 本批最早发布的版本 |

**背景：** 24 小时内连发四个 alpha 版本属于快速迭代节奏，暗示 v0.180 正式版正处于功能冻结和稳定化阶段。版本标题中未提及破坏性变更或新功能，详细差异请参阅各版本的 GitHub 发布页面。

---

## 3. 热门议题

| # | 标题 | 作者 | 评论数 | 👍 | 重要性说明 |
|---|---|---|---|---|---|
| **#62732** | CLI：本地文件链接在侧边栏查看器中打开，而非系统默认应用；`file_opener` 配置无效 | samuelhe52 | 35 | 70 | **按互动量排名第一。** 用户期望 `file_opener` 能按系统默认方式处理本地文件（如 `.pdf` → 浏览器，`.md` → 编辑器）。然而 Codex 拦截了所有链接并在其内置查看器中打开。影响 macOS、Linux 和 Windows 用户。70 个 👍 使其成为支持数最高的未解决议题。 |
| **#11956** | 多仓库支持 | mblode | 24 | 58 | 跨服务和 monorepo 工作流缺少多目录上下文支持就无法正常运作。该议题按评论数和 👍 数均排名第二。用户直接对标 Claude Code，后者的多仓库支持早已可用。这是一个高度需求的团队协作和高级用户功能。 |
| **#11747** | 新增 `/add-dir` 斜杠命令，支持在会话中途添加目录 | Deveshb15 | 14 | 58 | CLI 启动时支持 `--add-dir` 参数，但会话过程中无法扩展工作目录上下文。用户必须重启会话，这将丢失上下文。这与 #11956 形成自然的功能配套。 |
| **#62735** | [Windows][WSL] 自动迁移导致项目聊天记录消失，尽管 Windows 端历史记录完好 | Av1dity | 14 | 2 | Windows 原生环境和 WSL 代理环境之间的迁移逻辑会损坏聊天历史，导致数据丢失。影响 11 月 20 日更新的用户。👍 数低但评论活跃，说明该问题正在持续影响用户。 |
| **#40973** | [macOS][Android Remote][VS Code] 远程会话无法重新打开 VS Code 持有的线程，断连后 writer 持续占用 | mtamburrano | 13 | 8 | 远程会话锁 bug 导致 Android Remote 断连后无法重新打开 VS Code 线程，实际上将对话"锁死"了。这是一个跨平台远程工作流的阻断性问题。 |
| **#67411** | Windows 桌面应用未能像 iOS 和 Web 端那样主动生成智能 UI | AquaOvO3 | 12 | 7 | Windows 用户反馈桌面应用的智能 UI 功能相比 iOS 和 Web 版严重退化。这预示着桌面应用正在出现平台能力差距问题。 |
| **#46652** | 回归性缺陷：恢复的对话在多个窗口和多台设备间被单写者锁定 | kalil-j7 | 9 | 10 | 该回归问题引入于 CLI 0.155.1，导致无法从多个窗口或多台设备共享或恢复同一对话——这是一个核心协作工作流受阻的表现。值得注意的是这是一个被明确标记为回归的缺陷，而非新引入的问题。 |
| **#69243** | [Windows] Skydive 在配置文件 ACL 授予 FILE_DELETE_CHILD 时仍显示"无法加载已保存的任务" | ousugo | 8 | 3 | Skydive 在特定 Windows ACL 配置下无法持久化任务，即使权限看似已足够。这是一个沙箱安全边界的边缘案例。 |
| **#68316** | Skydive 安装界面未识别 macOS 27.3 上已启用的设备控制功能 | jdtiann | 8 | 0 | Skydive 的安装引导界面错误地报告设备控制功能未启用，即便已在系统设置 → 隐私与安全中完全开启。导致 macOS 用户首次安装流程受阻。 |
| **#67776** | 桌面应用 MCP 工具在跨会话场景下全面失败，报错 MCP -32000: Codex app tool request failed | ignat-ignatov | 7 | 0 | 桌面应用中 MCP 工具调用在跨会话场景下系统性失败，报错 -32000。这是一个影响 MCP 集成的跨会话可靠性问题。 |

---

## 4. 重要 PR 进展

| # | 标题 | 作者 | 变更内容 |
|---|---|---|---|
| **#69270** | 在 TUI 编辑器上方预览已折叠的问题 | copyberry[bot] | 改进 TUI 编辑器，在仅显示数量的基础上展示待处理问题的预览，防止意外覆盖草稿。 |
| **#69268** | 为已注册的远程执行器启用插件协调机制 | copyberry[bot] | 允许 `--remote` 执行器在启用插件时声明 `plugin/reconcile` 能力，修复了远程插件生命周期管理问题。 |
| **#69266** | 稳定化沙箱、审批和 Git 属性相关测试 | copyberry[bot] | 通过处理启动延迟和竞态条件，修复了沙箱、审批和 Git 属性相关测试的不稳定性。 |
| **#69262** | 在 TUI 中将悬停高亮范围扩展至整个包裹链接 | copyberry[bot] | 修复链接悬停高亮，使其覆盖所有样式化的 span 和包裹行，而非仅高亮鼠标所在的那一行。 |
| **#69257** | 在转录选择模式中为 Vim 计数支持 motions 和 yanks | copyberry[bot] | 新增 Vim 风格数字前缀支持（如 `10k`、`2w`），并在转录选择模式中对 yank 操作进行计数倍增。 |
| **#69252** | 在 Linux 沙箱中固定嵌套可写挂载点之间的目录 | copyberry[bot] | 通过 bind 挂载中间目录，防止项目元数据移动到受保护路径之外。 |
| **#69251** | 在符合条件的网络拒绝后允许一次性模型降级 | copyberry[bot] | 在特定终端失败条件下启用自动文本模型降级，提升仅文本轮次的容错能力。 |
| **#69250** | 重构子线程如何从快照继承环境 | copyberry[bot] | 将环境 ID 索引移入 `TurnEnvironmentSnapshot`，并优化子线程的执行器复用逻辑。 |
| **#69248** | 通过凭证持久化追踪 MCP OAuth 令牌刷新流程 | copyberry[bot] | 新增检测手段，追踪 OAuth 刷新在 HTTP 200 响应之后的凭证保存结果，确保凭证在验证后被正确持久化。 |
| **#69247** | 在信任执行器安装的工作区插件钩子前进行验证 | copyberry[bot] | 即使插件已由执行器安装，也重新下载并验证发布产物，防止信任过期的插件钩子。 |

*注：本期另有 8 个 PR（#69245、#69238、#69234、#69235、#69233、#69232、#69227、#69224、#69225）被关闭，均针对 Guardian 审核系统内部逻辑（转录重放、证据范围界定、光标保留、审核员状态）。这些 PR 合在一起构成了 Guardian 流程的一次重大重构。*

---

## 5. 热门讨论

### 💡 创意提案

| # | 标题 | 作者 | 评论数 | 👍 |
|---|---|---|---|---|
| **#64264** | 在探索相关主题的同时保持长程 Codex 对话的连贯性 | forgottenlab | 7 | 1 |
| **#67061** | 超越 AGENTS.md：将仓库级治理确立为一等公民的 Agent 原语 | alexhraber | 3 | 1 |
| **#64787** | [功能请求] /handover | etohimself | 3 | 1 |

> **#64264** 尤其值得关注：作者描述了在复杂工程任务中保持对话方向连贯的困难。这是一个反复出现的架构挑战——社区正在寻求更好的对话状态管理、会话摘要，或者在不丢失关键上下文的前提下进行中途上下文重置的方案。

### ❓ 问答

| # | 标题 | 作者 | 评论数 | 👍 |
|---|---|---|---|---|
| **#66591** | 如何用 Claude Code 和 OpenAI Codex 构建可靠的全自主工程团队？ | ukgm28-web | 27 | 1 |
| **#69040** | 多个 Codex 会话之间如何相互通信？ | nowang6 | 2 | 1 |
| **#12099** | 如何查看 Codex 最终发送给 OpenAI 的消息？ | RoySadaka | 1 | 1 |
| **#12361** | App Server — 模型不存在或您无权访问 | reidbarber | 1 | 1 |

> **#66591** 是本期互动量最高的讨论（27 条评论）。作者描述了将 Claude Code 和 Codex 作为协作 Agent 构建混合全自主工程团队的方案。这反映了社区中一个日益增长的趋势：同时使用多个 AI 编程助手协同工作，这与多仓库支持（#11956）以及 #69040 中提出的会话间通信需求形成了呼应。

### 🖥️ 作品展示

| # | 标题 | 作者 | 评论数 | 👍 |
|---|---|---|---|---|
| **#67065** | Darkmatter — 通过 Agent 工程观察软件的演化 | alexhraber | 3 | 1 |
| **#67919** | 我告诉 Codex 我们周四部署。Claude Code 记住了。 | yagcioglutoprak | 1 | 1 |
| **#69002** | Pairloom：Claude Code 起草交接文档，人发送后，新鲜的 Codex 会话通过一次 MCP 调用继续 | giancolif2030-ui | 1 | 1 |
| **#69130** | cacheburn：面向 Codex CLI 的实时 5h/7d 配额和提示缓存 HUD + 交互式缓存清理工具 | wojiaobulu | 0 | 1 |
| **#69053** | 我写了两个 Codex hooks：一个在压缩后恢复仓库规则，一个检查 diff | AuroCaffe | 0 | 1 |

> 亮点速览：**Darkmatter**（#67065）着力解决自主代码生成的观测问题——追踪 Agent 构建的软件随时间的演化。**cacheburn**（#69130）是一个零依赖的本地 HUD，直接读取 rollout 日志，为开发者提供实时缓存使用情况。**Pairloom**（#69002）通过一次 MCP 调用实现 Claude Code → Codex 的交接，打通了多 Agent 工作流的最后一环。

---

## 6. 功能需求趋势

综合议题和讨论区的信号，以下主题在社区中需求最为集中：

1. **多仓库 / 多目录上下文**（#11956、#11747、#69040）  
   需求最为持续的功能。用户需要 Codex 在会话过程中跨多个仓库或目录工作，与 Claude Code 保持一致的能力。`/add-dir` 斜杠命令和会话间通信能力将与之形成配套。

2. **对话持久性与交接**（#64264、#64787、#69002）  
   长程会话随上下文增长而质量下降。社区需要结构化的交接机制（类 `/handover`）、保留关键上下文的会话压缩，以及更好的多 Agent 协作能力。

3. **Agent 治理与可观测性**（#67061、#67065、#69161）  
   `AGENTS.md` 建立了项目级指令约定。下一波需求是仓库级治理原语、审计追踪，以及理解自主 Agent 随时间变更内容的工具。

4. **平台能力对等——Windows**（#67411、#62735、#63944）  
   多个议题指出 Windows 平台相比 macOS/iOS/Web 功能退化或功能失效。智能 UI 生成、WSL 迁移和沙箱配置是主要差距所在。

5. **MCP 生态成熟度**（#67776、#69211）  
   MCP 工具调用在桌面应用中跨会话可靠性问题频发（-32000 错误）。随着 MCP 采用率提升，需要更好的调试能力、OAuth 持久化和跨会话稳定性。

---

## 7. 开发者痛点

| 痛点 | 证据 | 影响 |
|---|---|---|
| **CLI 文件链接在侧边栏打开而非系统默认应用** | #62732（70 个 👍） | 用户无法在偏好的编辑器或浏览器中打开文件；`file_opener` 配置形同虚设。 |
| **会话锁定回归性缺陷** | #46652 | 恢复的对话在多窗口和多设备间被单写者锁定，协作工作流受阻。 |
| **Windows WSL 迁移损坏聊天历史** | #62735 | 在 Windows + WSL 环境下更新 Codex 后，用户丢失项目历史记录。 |
| **Skydive / Computer Use 在 Windows 上失败** | #69243、#57714、#68316 | Windows 上的任务持久化、光标恢复和设备控制检测均失败，使 Computer Use 功能不可靠。 |
| **桌面应用中 MCP 工具调用失败** | #67776、#69211 | 桌面应用跨会话 MCP 可靠性全面失效（-32000 错误），插件集成陷入停滞。 |
| **Linux 沙箱忽略 Full Access 权限** | #63944 | Linux 上的 ChatGPT Work 忽略 `Full Access` 权限，而 VS Code Codex 正确禁用了沙箱。两者行为不一致。 |
| **速率限制用户体验不佳** | #68973、#69263 | 用量耗尽后锁定现有会话并禁止切换模型，导致正在进行的任务中途无法继续。 |
| **Guardian 审核系统存在漏洞** | #69232、#69245 | 证据包含非用户授权的内容；持久化影子审核员遗漏操作者历史——近期 PR 已着手修复，但仍在稳定化过程中。 |

---

*日报数据来源：[openai/codex](https://github.com/openai/codex) GitHub 仓库，采集日期 2026-12-19。所有条目链接均指向 GitHub 上对应的 Issue、PR 或 Discussion。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this while following all the rules specified.
</think>


# Gemini CLI 社区日报 — 2026-12-19

---

## 1. 今日要点

社区正在积极梳理一系列长期存在的 Agent 可靠性问题，其中两个新 PR 关闭了沙箱配置对齐和并发会话保护相关的关键缺陷。与此同时，针对函数声明过多导致的 400 错误问题（issue #24246），PR #30934 已完成修复，为拥有大量 MCP 工具的用户移除了一块关键障碍。OAuth 及个人账户层级身份验证回退仍是最大的痛点，多个 issue 指出已弃用的 Google AI 登录流程留下了空缺。

---

## 2. 版本发布

**过去 24 小时内无新版本发布。**

当前待合并的最新夜间版本为 `0.66.0-nightly.20261019.ged96faedf`（PR #29821）。

---

## 3. 热门 Issue

| # | 标题 | 优先级 | 评论数 | 重要性 |
|---|-------|----------|----------|----------------|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | 子 Agent 在 MAX_TURNS 后恢复，却报告为 GOAL 成功 | P1 | 14 | 子 Agent 在触发轮次上限时静默返回成功，导致部分完成或失败的工作被掩盖——这对自主运行场景是严重的正确性问题。 |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | 零依赖操作系统沙箱与执行后意图路由 | P2 | 9 | 提议利用 Gemini 3 原生 bash 亲和性实现安全/UX 升级，无需外部依赖——一项影响广泛的大型功能增强。 |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | 浏览器 Agent：自动会话接管与锁恢复 | P3 | 8 | 浏览器子 Agent 在遇到已锁定的配置文件时采取快速失败策略，破坏了持久会话的连贯性——用户期望的是优雅恢复，而非直接崩溃。 |
| [#29811](https://github.com/google-gemini/gemini-cli/issues/29811) | RipGrepTool 超时返回部分/空结果，且无报错 | 待定 | 7 | 超时后静默吞掉结果（1–3 条匹配 → "未找到匹配项"），导致用户得出错误结论却完全看不到任何错误提示。 |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | 评估 AST 感知文件读取、搜索与映射的影响 | P2 | 7 | 追踪 AST 感知工具能否通过精确读取方法边界来减少 token 消耗和轮次——如可行，影响巨大。 |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | Gemini 对技能和子 Agent 的利用不足 | P2 | 7 | 尽管拥有自定义技能和子 Agent，模型几乎从不自主调用它们——这是一个根本性的 Agent 行为缺陷。 |
| [#29772](https://github.com/google-gemini/gemini-cli/issues/29772) | Gemini Code Assist Standard 持续收到 429 RESOURCE_EXHAUSTED | 待定 | 6 | 付费的 Code Assist Standard 订阅用户完全被配额错误阻挡，表明层级处理或 API 配置存在 bug。 |
| [#29109](https://github.com/google-gemini/gemini-cli/issues/29109) | MCP 服务器支持 OAuth 2.1 DCR | P3 | 5 | 较新的 MCP 服务器（如 Atlassian）需要 OAuth 2.1 动态客户端注册，阻断了与 Gemini CLI MCP 系统的集成。 |
| [#28796](https://github.com/google-gemini/gemini-cli/issues/28796) | 添加列出当前运行中 Gemini CLI 会话及其状态的方式 | P3 | 5 | 与 Claude Code 的 `claude agents --json` 功能对标的需求——社区希望具备多会话仪表盘能力。 |
| [#28890](https://github.com/google-gemini/gemini-cli/issues/28890) | 合规的标签化扩展未出现在扩展市场中 | P2 | 5 | 满足所有文档要求的扩展被静默排除在 `extensions.json` 之外，损害了扩展生态的可发现性。 |

---

## 4. 关键 PR 进展

| # | 标题 | 规模 | 领域 | 状态 | 意义 |
|---|-------|------|------|--------|--------------|
| [#30917](https://github.com/google-gemini/gemini-cli/pull/30917) | `fix(sandbox): 将文件夹信任应用于项目沙箱文件并调整启动默认值` | L | 核心 | **已合并** | 将容器沙箱配置来源与工作区文件夹信任对齐，修复了 Docker、Podman、runsc 和 LXC 后端之间行为不一致的问题。 |
| [#30934](https://github.com/google-gemini/gemini-cli/pull/30934) | `fix(core): 将函数声明上限设为 128，防止 Gemini API 400 错误` | L | Agent | 开放 | 直接解决 issue #24246——强制执行 API 硬上限，防止用户拥有超过 128 个活跃工具时崩溃。 |
| [#30867](https://github.com/google-gemini/gemini-cli/pull/30867) | `fix(core): 保持截断后的 MCP 工具名唯一 (#28970)` | M | 核心 | 开放 | 防止具有长全限定名的不同 MCP 工具因注册 ID 碰撞而静默相互覆盖。 |
| [#30866](https://github.com/google-gemini/gemini-cli/pull/30866) | `fix(core,cli): 解析绝对路径和 ~ 开头 customIgnoreFilePaths` | M | 核心 | 开放 | 修复了绝对路径/`~` 忽略路径被错误拼接到 `projectRoot` 上导致文件暴露的静默 bug。 |
| [#30851](https://github.com/google-gemini/gemini-cli/pull/30851) | `fix(core): 强化本地子 Agent 执行并改善失败反馈` | XL | Agent | **已合并** | 关键性强化，防止中途重试时历史记录损坏及聊天压缩失败；用结构化的可操作提示替代原始 JSON 错误转储。 |
| [#30890](https://github.com/google-gemini/gemini-cli/pull/30890) | `fix(cli): 在评估工作区信任前同步初始 IDE 信任` | XL | CLI | **已合并** | 修复从 IDE 终端启动时的启动竞态——CLI 在收到 IDE 上下文更新前就评估了工作区信任。 |
| [#30895](https://github.com/google-gemini/gemini-cli/pull/30895) | `fix(core): 按父会话和端点隔离远程 Agent 对话状态` | L | Agent | 开放 | 防止远程 A2A 对话 ID 跨父会话泄漏，对多会话工作流来说是正确性问题。 |
| [#30932](https://github.com/google-gemini/gemini-cli/pull/30932) | `fix(cli,core): 清理期间保护活跃的并发会话` | XL | 核心 | 开放 | 防止 `cleanupExpiredSessions()` 提前解除活跃 CLI 实例的会话文件链接，包括仅头部会话和恢复的会话。 |
| [#30927](https://github.com/google-gemini/gemini-cli/pull/30927) | `fix(core): PID 复用时防止后台日志碰撞` | L | 核心 | 开放 | 后台日志文件使用 PID 命名；操作系统 PID 复用导致输出丢失或读取过时数据——现已改用更安全的独占创建方式。 |
| [#30929](https://github.com/google-gemini/gemini-cli/pull/30929) | `fix(core): 防止 execStreaming 取消时的挂起` | L | 核心 | 开放 | 被中止的命令在子进程未在第一次信号时终止的情况下可能使异步生成器无限等待——现已使用正确的信号升级机制。 |

---

## 5. 功能需求趋势

对开放 Issue 语料的分析揭示了以下几个反复出现的方向：

1. **Agent 可靠性与自我认知** — 社区持续请求更好的 Agent 自我认知能力：准确的 flag/快捷键知识（#21432）、更自主的技能/子 Agent 调用（#21968）、以及中断后的优雅恢复（#22323）。这是当前最突出的主题。

2. **工具精确性** — 多个 issue 要求 AST 感知的文件读取和精准的代码导航（#22745, #19561），以对抗 token 膨胀（基线约 36k tokens/轮次）。RipGrep 超时正确性（#29811）和超长行处理（#30924）与此密切相关。

3. **安全与沙箱** — 利用模型 bash 亲和性实现操作系统级沙箱（#19873）和 MCP 的 OAuth 2.1 DCR 支持（#29109）表明了对更强、更符合标准的底层安全原语的需求。

4. **平台与身份验证体验** — 个人账户/AI Pro 账户的 OAuth 弃用（#29796, #29613）造成了关键空缺。社区正在积极请求通过 AI Studio OAuth 提供开发者登录流程作为替代方案。

5. **生态与可扩展性** — 扩展在市场中可发现性失败（#28890, #28809, #29819）和会话列表能力（#28796）表明平台层需要投入以支撑不断增长的扩展生态。

---

## 6. 开发者痛点

以下问题在各个 issue 和 PR 中反复出现：

- **工具数量超限崩溃** — 超过 128 个工具会引发静默的 400 错误，且没有面向用户的引导。#30934 已部分解决，但底层体验仍然很差。
- **会话管理竞态条件** — 多个并发终端相互干扰对方的会话文件，这是 #30932 试图解决但尚未在稳定版中修复的问题。
- **IDE 信任时序问题** — 从 IDE 终端启动 Gemini CLI 会因启动竞态导致不可预测的信任状态（#30890，已于近期合并）。
- **个人订阅用户 OAuth 失效** — 个人层级付费用户完全无法认证，实际上被锁定在 CLI 之外。
- **扩展可发现性不足** — 合规的扩展缺失于市场及 `extensions.json` 中，且没有向作者反馈的闭环机制。
- **浏览器子 Agent 脆弱** — 浏览器 Agent 在 Wayland 和已锁定配置文件上快速失败（#21983, #22232），没有恢复路径。
- **后台日志损坏** — PID 复用导致后台命令日志碰撞或读取过时数据（#30927, #30928）。

---

*日报数据来源：`google-gemini/gemini-cli` GitHub 仓库 — 2026-12-19。所有链接均指向源仓库。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese, maintaining all the Markdown structure, technical terms, and natural Chinese technical register. Let me translate this carefully.

Key things to preserve:
- All headings, tables, lists, blockquotes
- URLs, numbers, dates
- Issue references (#12345)
- Project names, repository slugs, usernames, version tags, file paths
- Code blocks and inline code
- Emoji
- Bold/italic formatting

I need to use natural technical Chinese, like a Chinese developer newsletter would use. Not literal word-for-word.

Let me translate section by section:

Title:
GitHub Copilot CLI 社区日报
Date: 2026-12-19
Repository: github.com/github/copilot-cli

1. 今日要闻
2. 版本发布
3. 热门 Issue
4. 关键 PR 进展
5. 热门讨论
6. 功能需求趋势
7. 开发者痛点

Let me translate each section carefully, maintaining the technical register and natural flow.
</think>


# GitHub Copilot CLI 社区日报

**日期：** 2026-12-19
**仓库：** github.com/github/copilot-cli

---

## 1. 今日要闻

v1.0.129 版本新增了持久化文件夹访问管理功能，通过 `/add-dir --save` 允许跨会话保存访问权限，同时支持从 `.copilot/mcp-config` 加载 MCP 服务器配置。社区方面，v1.0.128 中的一个回归问题影响了使用 VS Code 文档化 frontmatter 字段的插件技能加载，此外还报告了一个严重的 Windows 凭据累积漏洞，可能耗尽凭据管理器并影响其他无关应用。

## 2. 版本发布

| 版本 | 日期 | 关键变更 |
|---------|------|-------------|
| **v1.0.129** | 2026-12-18 | 新增 `/add-dir <dir> --save` 实现跨会话持久化文件夹访问；实现 `/list-dirs` 和 `/remove-dir` 进行访问管理。现在从 `.copilot/skills/` 加载项目技能，从 `.copilot/mcp-config` 加载 MCP 服务器。 |
| **v1.0.129-5** | 2026-12-18 | v1.0.129 后续补丁，包含修复和优化。 |

## 3. 热门 Issue

### 🔴 高优先级

**1. [Copilot Free 账户无法托管远程环境](https://github.com/github/copilot-cli/issues/5283)** *(OPEN)*
- **作者：** BM23294 | **评论：** 7 | **👍：** 12
- **问题：** 个人 GitHub 账号使用 Copilot Free 时无法启用 CLI 远程访问，尽管本地设置显示已启用。环境启动失败，报 `host.start` 错误，与 remote-control 策略相关。
- **影响范围：** 使用免费版但需要远程开发工作流的个人开发者。

**2. [Windows 凭据管理器耗尽](https://github.com/github/copilot-cli/issues/5473)** *(OPEN)*
- **作者：** robin-furner | **评论：** 5 | **👍：** 3
- **问题：** `copilot-keychain-chunk.*` 条目在 Windows 凭据管理器中不断累积，未被清理，最终填满每位用户的保险库，导致所有应用程序的凭据存储功能失效。
- **影响范围：** 影响 Windows 平台的凭据管理，可能引发其他工具的连锁故障。

**3. [v1.0.128 插件技能回归问题](https://github.com/github/copilot-cli/issues/5774)** *(OPEN)*
- **作者：** jdeboscker | **评论：** 4 | **👍：** 8
- **问题：** 升级到 v1.0.128 后，启用了 Agent Plugins 1.1 支持和严格的技能验证，但当 `SKILL.md` 包含 VS Code 文档化的 frontmatter 字段（`user-invocable`、`argument-hint`）时，插件绑定的技能无法加载。
- **影响范围：** 插件开发者的破坏性变更；阻止了新插件功能的应用。

**4. [Windows 沙盒阻止 TCP 连接](https://github.com/github/copilot-cli/issues/5580)** *(OPEN)*
- **作者：** dcolazin | **评论：** 4 | **👍：** 0
- **问题：** Copilot CLI 阻止了与内部服务器的直连 TCP 通信，尽管已添加主机名和 IP 白名单，仍报 `SocketErrorCode: AccessDenied`。
- **影响范围：** 企业用户无法连接内部基础设施，无法访问私有包仓库或数据库。

### 🟡 功能与可用性

**5. [请求 1 小时 Prompt 缓存 TTL](https://github.com/github/copilot-cli/issues/5220)** *(OPEN)*
- **作者：** mvanderbend-msoft | **评论：** 5 | **👍：** 29
- **问题：** Claude 的 prompt 缓存使用 5 分钟 TTL，在正常交互使用过程中就已过期。请求提供 1 小时 TTL 选项，以在自然的思考停顿期间保持缓存收益。
- **影响范围：** 社区需求强烈（29 👍）；直接影响 Claude 用户的成本和延迟。

**6. [在底部显示 Copilot Fusion 所用模型](https://github.com/github/copilot-cli/issues/5688)** *(OPEN)*
- **作者：** Danathar | **评论：** 1 | **👍：** 0
- **问题：** Fusion/Auto 模式下没有任何视觉指示当前是哪个模型在响应，用户无法了解路由行为。
- **影响范围：** 提升 AI 路由决策的透明度。

**7. [从终端查看个人记忆](https://github.com/github/copilot-cli/issues/5797)** *(OPEN)*
- **作者：** mmackenna | **评论：** 1 | **👍：** 0
- **问题：** 用户无法在无头 Linux 服务器或仓库上下文之外查看或管理个人记忆。
- **影响范围：** 支持服务器和 CLI 优先工作流的记忆管理。

**8. [ACP 缺少 `usage_update` 导致成本不可见](https://github.com/github/copilot-cli/issues/4363)** *(OPEN)*
- **作者：** DinahK-2SO | **评论：** 1 | **👍：** 3
- **问题：** ACP 模式提供 token 和上下文数据，但缺少成本信息，交互式 CLI 则有。
- **影响范围：** ACP 客户端（如 Zed 等）无法显示成本追踪。

**9. [辅助权限拒绝预批准操作](https://github.com/github/copilot-cli/issues/5783)** *(OPEN)*
- **作者：** philipjohn | **评论：** 2 | **👍：** 0
- **问题：** 在自动驾驶模式下，辅助权限会拒绝已预批准或在聊天中批准的命令，且不会提示重新批准。
- **影响范围：** 破坏自主工作流中预期的权限持久化行为。

**10. [未使用 WebMCP 工具](https://github.com/github/copilot-cli/issues/5765)** *(OPEN)*
- **作者：** hadarge | **评论：** 2 | **👍：** 0
- **问题：** Copilot CLI 绕过 WebMCP 工具（由 MCP 服务器暴露）而直接操作浏览器 UI。
- **影响范围：** 错失了更可靠、结构化浏览器自动化的机会。

## 4. 关键 PR 进展

**过去 24 小时内没有合并或新建的 Pull Request。**

**近期已关闭的 PR（根据 Issue 活动）：**
- [#4233](https://github.com/github/copilot-cli/issues/4233) — ACP `usage_update` 事件，支持上下文窗口和 AI 积分（CLOSED）
- [#3823](https://github.com/github/copilot-cli/issues/3823) — 推理强度 `xhigh` 静默降级为 `medium`（CLOSED）
- [#5198](https://github.com/github/copilot-cli/issues/5198) — ACP 中途转向支持（CLOSED）
- [#5517](https://github.com/github/copilot-cli/issues/5517) — PDF 上下文大小计算错误导致不必要的压缩（CLOSED）
- [#5655](https://github.com/github/copilot-cli/issues/5655) — `preToolUse` 和 `permissionRequest` 之间 MCP 工具名称不匹配（CLOSED）
- [#5712](https://github.com/github/copilot-cli/issues/5712) — 可信 VS Code 工作区跳过 MCP 文件夹信任提示（CLOSED）
- [#5804](https://github.com/github/copilot-cli/issues/5804) — 新任务会话首轮前的自动路由失败（CLOSED）
- [#4335](https://github.com/github/copilot-cli/issues/4335) — ACP `toolCall.title` 隐藏 shell 命令（CLOSED）

## 5. 热门讨论

**本周期未提供讨论数据。**

## 6. 功能需求趋势

根据 Issue 分析，社区优先关注以下方向：

| 趋势 | 描述 | 相关 Issue |
|-------|-------------|----------------|
| **ACP 功能对等** | 弥合交互式 CLI 与 ACP 模式之间的功能差距（用量数据、中途转向、插件可用性） | #4233, #4363, #5198, #2590 |
| **Windows 平台质量** | 解决凭据管理、沙盒限制和终端兼容性问题 | #5473, #5580, #3347 |
| **扩展上下文管理** | 更长的缓存 TTL、准确的大小估算、记忆管理工具 | #5220, #5517, #5797 |
| **插件生态** | 修复回归问题、支持新字段、确保 ACP 兼容性 | #5774, #2590 |
| **模型透明度** | Fusion/Auto 路由决策的视觉反馈 | #5688 |
| **权限系统改进** | 更好地处理预批准操作、主机批准持久化 | #5783, #5753 |

## 7. 开发者痛点

1. **Windows 凭据累积** — 过期条目不断累积并耗尽存储空间，影响所有系统应用程序。

2. **插件加载破坏** — v1.0.128 中的严格验证拒绝了之前有效的 VS Code 文档化 frontmatter，阻止了插件应用。

3. **ACP 功能缺口** — 交互模式的功能（用量追踪、中途转向、插件访问）在 ACP 模式中不可用，限制了编辑器集成。

4. **5 分钟缓存 TTL 过短** — Claude 用户在自然思考停顿期间失去 prompt 缓存收益，增加成本和延迟。

5. **权限持久化问题** — 预批准操作在自动驾驶模式下被拒绝；主机批准在 SDK 调用间未被记忆。

6. **网络限制** — Windows 沙盒阻止了白名单中的合法内部连接；企业开发者无法访问私有基础设施。

7. **Fusion 模式无模型可见性** — 自动路由模式下的用户无法了解当前是哪个模型在响应，降低了信任和控制感。

8. **记忆管理不可访问** — 个人记忆无法通过 CLI/无头环境查看或管理，迫使开发者使用 Web 浏览器。

---

*日报结束。数据来源：github.com/github/copilot-cli，统计周期 2026-12-19。*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate this OpenCode community digest from English to Simplified Chinese. I need to translate the content while:

1. Preserving all Markdown structure exactly
2. Keeping URLs, link targets, code spans, code blocks, numbers, dates, and version tags verbatim
3. Keeping issue/PR references like #12345 as-is
4. Using natural technical Chinese appropriate for a Chinese developer newsletter
5. Outputting ONLY the translation with no preamble or explanation
6. No markdown fences around the output

Let me translate section by section:

Title: OpenCode 社区速报 — 2026-12-19

Section 1: Today's Highlights
- The v2.6.4 release... sessions sidebar... layout system...
- Desktop development activity... 22 upstream Rune commits...
- performance optimizations... memory usage, rendering responsiveness, accessibility improvements...

Section 2: Releases
- v2.6.4
- Release Date: 2026-12-19
- The sessions sidebar has returned...

Section 3: Hot Issues
- Table with issue summaries

Section 4: Key PR Progress
- Table with PR summaries

Section 5: Feature Request Trends
- UI/UX Enhancements
- Platform & Integration
- Plugin & Extension System
- Performance & Reliability

Section 6: Developer Pain Points
- Free Tier Issues
- Desktop Memory Usage
- Android Web Regression
- Permission Prompt UX
- Long-Running Task Reliability
- WSL Integration Breakage

Let me do this carefully, maintaining the exact structure.
</think>


# OpenCode 社区速报 — 2026-12-19

---

## 1. 今日要闻

v2.6.4 版本恢复了会话侧边栏，并带来了全新的布局系统。本次桌面端开发活动十分密集，合并了 **22 个上游 Rune 提交**，同时推进了多项性能优化，涵盖内存占用、渲染响应速度以及原生客户端的无障碍访问改进。

---

## 2. 版本发布

### v2.6.4
**发布日期：** 2026-12-19

会话侧边栏强势回归，带来全面重新设计的布局系统。现在用户可以：
- 继续使用传统的 **顶部标签页** 界面，或
- 切换到 **侧边栏视图**，获得整洁的打开标签列表（支持自定义顺序），也可以查看所有最近会话
- **按项目分组打开的标签页**，包含共享区域和分组后的最近项目

[发布说明 →](https://github.com/anomalyco/opencode/releases/tag/v2.6.4)

---

## 3. 热门 issue

| # | Issue | 摘要 | 社区影响 |
|---|-------|---------|------------------|
| [#55446](https://github.com/anomalyco/opencode/issues/55446) | **按项目分组侧边栏会话** | 请求按项目折叠分组，支持完整项目路径标题、命名会话及不同图标/颜色——与 Codex 项目视图保持一致。 | **58 条评论，57 👍** — 参与度最高的 issue；用户强烈希望获得超越当前扁平列表的会话组织方式。 |
| [#72478](https://github.com/anomalyco/opencode/issues/72478) | **用量限制重置异常** | 免费档用户反映配额重置时间不断推迟，但访问权限未恢复，陷入死循环。 | **10 条评论** — 免费档用户体验的关键故障；疑似后端配额管理 bug。 |
| [#40689](https://github.com/anomalyco/opencode/issues/40689) | **在提示词中间自动补全技能调用** | 技能 Tab 补全仅在提示词开头生效；请求支持在提示词任意位置使用技能命令。 | **10 条评论，5 👍** — 提升工作效率的改进；让行为与典型开发者工作流程对齐。 |
| [#72972](https://github.com/anomalyco/opencode/issues/72972) | **Android Chrome 重新加载后卡在 Loading** | Android Chrome 在重新加载后偶发性地一直显示"Loading…"，但移动端 App 正常工作。 | **8 条评论** — 影响大量移动端用户的平台特定回归问题；标记为高优先级。 |
| [#72109](https://github.com/anomalyco/opencode/issues/72109) | **权限提示引导用户选择"始终允许"** | 桌面端权限对话框将"仅允许一次"隐藏在下拉菜单中，视觉上优先展示永久权限选项。 | **8 条评论，12 👍** — 安全 UX 隐患；用户感到被迫授予超出预期的权限。 |
| [#65390](https://github.com/anomalyco/opencode/issues/65390) | **WSL UNC 工作区生成无效的文件 URI** | 在 WSL UNC 工作区中 @ 提及路径会生成 `file:///wsl.localhost/...`（authority 为空），导致 400 错误。 | **7 条评论** — Windows 上 WSL 集成损坏；混合环境用户失去文件附件功能。 |
| [#65992](https://github.com/anomalyco/opencode/issues/65992) | **保留提供商分组中的模型 / 禁用"最近使用"** | 模型一旦移至"最近使用"就会从提供商分组中消失——用户希望获得持久化的组织选项。 | **7 条评论，5 👍** — 模型选择器 UX 改进；减少多提供商高级用户的使用摩擦。 |
| [#73275](https://github.com/anomalyco/opencode/issues/73275) | **过度引用导致聊天气泡溢出** | AI 回复被反复引用后渲染到气泡外部，直到删除外层引用才能编辑。 | **6 条评论** — 影响频繁引用 AI 回复用户的文本编辑 UI bug。 |
| [#73057](https://github.com/anomalyco/opencode/issues/73057) | **免费消息限额未重置**（俄语） | 每日免费消息限额持续显示"Вы израсходовали бесплатные сообщения на сегодня"，尽管已等待重置。 | **6 条评论** — 国际用户报告的相同配额重置 bug；证实影响范围覆盖免费档用户。 |
| [#72929](https://github.com/anomalyco/opencode/issues/72929) | **用户离开时工具调用卡住 100+ 分钟** | 已接受的工具调用仅在用户操作后才会执行，而非按原定时间提交。 | **6 条评论** — 长时间运行任务的可靠性问题；暗示后台执行或超时逻辑存在问题。 |

---

## 4. 重要 PR 进展

| # | PR | 类型 | 摘要 | 状态 |
|---|-----|------|---------|--------|
| [#73313](https://github.com/anomalyco/opencode/pull/73313) | **Bump Rune pin to 130728454cb** | Chore | 合并 22 个上游提交，涵盖滚动/绘制响应速度、GPU 上传效率及热路径内存分配改进。 | ✅ 已关闭 |
| [#73314](https://github.com/anomalyco/opencode/pull/73314) | **Hash remaining TextEdit view state** | Fix | 承接 #73298；确保提示词编辑器记忆化正确捕获 TextEdit 状态变更，防止不必要的重渲染。 | 🔄 进行中 |
| [#73312](https://github.com/anomalyco/opencode/pull/73312) | **Refuse keybinds in settings_set** | Fix | 禁止 `settings_set` MCP 工具修改快捷键；确保 Escape 在快捷键处理器之前正确拒绝权限提示。 | 🔄 进行中 |
| [#73311](https://github.com/anomalyco/opencode/pull/73311) | **Accessibility: timeline diffs, switcher, browser dialogs** | Fix | 修复四个桌面端无障碍访问缺陷：内联时间线差异图、命令/项目切换器焦点、窗格内浏览器的 `alertdialog` 焦点陷阱，以及停靠栏标签。 | 🔄 进行中 |
| [#73310](https://github.com/anomalyco/opencode/pull/73310) | **Gate no-op slot bumps, use FxHash for integer maps** | Perf | 消除悬停工具提示、标签页操作和插件交互期间不必要的 `StateSlots::get_mut` 调用——降低每帧 CPU 开销。 | 🔄 进行中 |
| [#73302](https://github.com/anomalyco/opencode/pull/73302) | **Outline non-El generics across feature crates** | Perf | 在 6 个桌面端 crate（`files`、`subagents`、`inbox` 等）中，将闭包、迭代器和谓词泛型用 `#[inline(never)]` 辅助函数提取为非内联。 | ✅ 已关闭 |
| [#73304](https://github.com/anomalyco/opencode/pull/73304) | **Cache WindowHandle, certify quiet polls** | Perf | 跨轮询缓存 `WindowHandle` 以减少每帧状态维护开销；强化时间线静默认证逻辑，防止虚假跳过。 | ✅ 已关闭 |
| [#73306](https://github.com/anomalyco/opencode/pull/73306) | **Route PerfPanel to RetainedSplice, FxHashSet** | Perf | 点击固定占用空间的 PerfPanel 控件时不再触发整窗脏标记；使用 `RetainedSplice` 实现精确更新。 | ✅ 已关闭 |
| [#73301](https://github.com/anomalyco/opencode/pull/73301) | **Isolate plugin sources behind PluginSourcesHost** | Refactor | 第 15 轮 W172 (1/2)：将插件源发现、GUI 包同步及信任提示隔离到对象安全的 trait 之后——插件系统架构改进。 | ✅ 已关闭 |
| [#73209](https://github.com/anomalyco/opencode/pull/73209) | **Stateless text generation for Code Mode llm()** | Refactor | 切换到无状态生成（禁用历史记录）以消除 Code Mode `llm()` 调用中的会话钩子干扰。 | 🔄 进行中 |

---

## 5. 功能需求趋势

对 50 个最新 issue 的分析揭示了以下主导功能方向：

### UI/UX 增强
- **会话组织** — 按项目分组侧边栏会话（#55446）以 57 👍 位居功能需求榜首
- **标签页自定义强调色**（#54364）— 为标签页设置独立颜色，实现视觉工作流分离
- **会话分屏视图**（#58245）— 类似 Claude Code Desktop 的多会话并排视图
- **用户消息着色**（#55439）— 将提交的提示词渲染为 Markdown 以保持一致性

### 平台与集成
- **提示词中间位置自动补全技能**（#40689）— 解除技能命令仅在提示词开头生效的限制
- **WSL 路径处理**（#65390）— 正确处理 Windows Subsystem for Linux 的 UNC 路径解析
- **模型选择器灵活性**（#65992）— 持久化的提供商分组，禁用"最近使用"区域

### 插件与扩展系统
- **TUI 转录本钩子**（#61697）— 允许插件自定义会话转录本渲染样式
- **Code Mode 文件 API 钩子**（#67067）— 将 `Bun.file`/`Bun.write` 路由至插件 `tool.execute` 钩子

### 性能与可靠性
- **MCP 子进程管理**（#37844）— 防止跨缓存位置导致子进程数量激增
- **VCS API 冷启动**（#66454）— 仅检查 git 状态时避免启动 MCP 服务器

---

## 6. 开发者痛点

### 免费档问题（高频率）
多个报告（#72478、#73057、#73062、#73063）均反映免费档用户的 **配额重置逻辑失效**。重置时间虽然推进，但访问权限未恢复，形成"等待到 X 点"的无限循环。这影响了跨平台用户（Windows、macOS），疑似后端服务问题而非客户端问题。

### 桌面端内存占用
v2.6.4 之后的报告（#73092）表明 **Bun 服务进程空闲状态下占用约 1.5 GB 内存**，此前仅约 500 MB。Windows 用户正在经历严重的资源开销，即使在没有任何活动会话的情况下。

### Android Web 回归
Android Chrome 重新加载后持续卡在"Loading…"（#72972、#73264），而移动端 App 正常工作。这个连续两个 issue 的情况表明，rune#9831 中首次修复的问题在 Web 端仍有残留。

### 权限提示 UX
当前权限对话框设计（#72109）将"仅允许一次"置于"始终允许"之下，用户认为这是引导性设计。对于企业部署而言，这既是 UX 问题，也可能带来安全风险。

### 长时间任务可靠性
工具调用在用户离开后卡住 100+ 分钟（#72929），直到用户操作才恢复执行。这破坏了无人值守自动化场景，暗示存在超时/断开逻辑或后台调度 bug。

### WSL 集成损坏
WSL UNC 路径的文件附件 URI（#65390）生成无效的 `file:///wsl.localhost/...` URL，完全破坏了使用 Windows + WSL 混合环境的开发者的 @-提及功能。

---

*生成时间：2026-12-19 | 数据来源：[github.com/anomalyco/opencode](https://github.com/anomalyco/opencode)*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate this English Pi community digest into Simplified Chinese. Let me carefully translate it following the rules:

1. Output ONLY the translation, no preamble, no explanation, no markdown fences
2. Preserve all Markdown structure
3. Keep URLs, numbers, dates, code references, issue numbers as-is
4. Use natural technical Chinese register

Let me translate section by section:

**Title and Date**: 
"Pi Community Digest — 2026-12-19" → "Pi 社区速报 — 2026-12-19"

**Today's Highlights**:
- "The Pi community sees a busy day" → "Pi 社区今天非常活跃"
- "UI/UX refinements" → "UI/UX 优化"
- "pi-roam" and "p4" → keep as-is
- "landing PRs" → "合并了多个 PR"
- "onboarding tour experience" → "新手指引体验"
- "provider management flows" → "服务商管理流程"
- "Radius integration" → "Radius 集成"
- "compaction summary bloat bug" → "压缩摘要膨胀问题"
- "exponentially" → "呈指数级增长"
- "actively discussed" → "引发热烈讨论"

**Releases**:
- "No new releases in the last 24 hours." → "过去 24 小时内无新版本发布。"

**Hot Issues**:
- Translate the table with proper Chinese technical terms
- "Impact" → "影响程度"
- "Community Notes" → "社区备注"
- "🔴 High" → "🔴 高"
- "🟡 Medium" → "🟡 中"


- "🟢 Enhancement" → "🟢 增强功能"
- "Long-running sessions" → "长时间运行的会话"
- "exponential summary growth" → "摘要呈指数级膨胀"
- "output tokens" → "输出 token"
- "actively triaged" → "正在积极排查"
- "subagents sharing parent's ModelRuntime" → "子代理共享父级的 ModelRuntime"
- "virtual model registrations" → "虚拟模型注册"
- "duplicate virtual model registrations" → "重复的虚拟模型注册"
- "stale" → "失效"

"extension ctx is stale" errors appear in multi-agent workflows, triggered by this registration issue. The bundled catalog in pi-ai 1.10.0 contains outdated models—it's missing newer versions like `deepseek-v4.1-flash-fast` and `muse-ember-1.1`, while still listing the free version. Users on the packaged provider catalog are affected by this staleness, and the issue has received some community feedback with one additional comment and reaction. Terminal resizing in fullscreen mode causes scroll position loss, disrupting the reading experience for message history. Scripts fail in the codemode sandbox due to missing `setTimeout` functionality, even though GLM models have it in their weights. Compaction attempts to preserve thinking blocks but encrypted reasoning signatures get sent repeatedly, unnecessarily inflating context. There's a feature request for Durable to handle extension work at run boundaries—allowing Git snapshot-based undo/redo for file changes when runs fail or Stop is pressed. Failed file reads during compaction are incorrectly logged as successful, which could lead models to skip them on subsequent attempts. The `pi -p` command exits successfully but produces no output when DeepSeek hits token limits, consuming all available tokens without returning results. `grep` and `find` handle `.gitignore` differently outside of git repositories, creating inconsistent behavior. Multiple PRs address issues: the pi-roam tour now correctly opens Coding mode at the final step, the "Show me around" tile is interactive without requiring a provider, intro animations prevent accidental interactions, and the p4 mac release generates deltas before publishing to optimize the pipeline.

The p4 mac build process detects Mach-O files through magic bytes instead of file command output, cutting detection time from 95 seconds to around 15 seconds on CI. Session defaults' "Continue" button appears standalone without redundant "Show me around" links. All built-in model providers receive models.dev logos for consistency. The add dialog is narrowed with a plugin header, skipping empty Sign in steps. MCP stdio servers run through the pi-env daemon on Windows to properly handle launcher exits like `npx`, `uvx`, and `.cmd` shims. The tour functions as a wizard where "Show me around" progresses only after steps complete, and Back no longer replays arrival animations while preserving state in addresses.

Feature requests cluster around several areas: durable object persistence with lifecycle hooks at run boundaries even during failures, model catalog currency for faster updates and new model integration, token and context management improvements, terminal compatibility with Zellij and scroll position preservation, tool consistency between `grep` and `find` for `.gitignore` handling, and Windows parity with git branch polling fallbacks to WSL. Developer pain points include compaction performance as the top-reported severity issue where summaries grow without limit and large sessions become unusable with 588-second compaction times and 75k output tokens, Model Runtime sharing corrupting parent session state in multi-agent workflows, catalog staleness where bundled provider catalogs lag behind actual releases, and cross-platform daemon issues.

MCP servers, git watchers, and file readers behave inconsistently across Windows and Unix, requiring platform-specific workarounds. Output handling edge cases exist where `pi -p` exits with 0 status but produces empty output on token limits with no debug visibility for connection errors. macOS release jobs spend 45% of time on delta generation and Mach-O detection. The digest is generated from GitHub data for earendil-works/pi on 2026-12-19.
</think>


# Pi 社区速报 — 2026-12-19

## 今日要闻

Pi 社区今天非常活跃，多位贡献者在 pi-roam 和 p4 上提交了大量 UI/UX 优化。cristinaponcela 合并了 12+ 个 PR，改进新手指引体验、服务商管理流程和 Radius 集成。与此同时，一个严重的压缩摘要膨胀缺陷（#12242）仍处于开放状态并引发热烈讨论——用户报告摘要大小在九次压缩中从 17k 字符飙升至 164k 字符，第九次压缩耗时 588 秒，消耗 75k 输出 token。

## 版本发布

过去 24 小时内无新版本发布。

## 热门 Issue

| # | 标题 | 影响程度 | 社区备注 |
|---|-------|--------|-----------------|
| [#12242](https://github.com/earendil-works/pi/issues/12242) | **压缩摘要每次更新都在膨胀（17k 到 164k 字符）** | 🔴 高 | 长时间运行的会话中摘要呈指数级膨胀；第九次压缩耗时 588 秒，消耗 75k 输出 token。更新提示词要求"保留所有现有信息"，但摘要未被正确压缩精简。8 条评论，正在积极排查。 |
| [#12770](https://github.com/earendil-works/pi/issues/12770) | **释放共享 ModelRuntime 的会话会破坏虚拟模型** | 🔴 高 | 子代理共享父级的 ModelRuntime 时会重新注册扩展，导致重复的虚拟模型注册覆盖父级的注册。这会在多代理工作流中触发"扩展上下文已失效"错误。5 条评论。 |
| [#13264](https://github.com/earendil-works/pi/issues/13264) | **pi-ai 1.10.0 中捆绑的 opencode-go 目录已过时** | 🟡 中 | 捆绑目录缺少 `deepseek-v4.1-flash-fast` 和 `muse-ember-1.1`，但仍包含 `muse-ember-1.1-free`。影响依赖捆绑服务商目录的用户。2 条评论，+1 点赞。 |
| [#13255](https://github.com/earendil-works/pi/issues/13255) | **全屏模式下终端大小改变会丢失滚动位置** | 🟡 中 | 在全屏模式下阅读历史消息时，终端宽度变化会导致阅读位置丢失，令人困惑。4 条评论。 |
| [#13099](https://github.com/earendil-works/pi/issues/13099) | **Codemode 沙箱中没有 setTimeout，脚本执行失败** | 🟡 中 | GLM 模型的权重中包含 `setTimeout`，但 codemode 的沙箱未提供该接口，导致脚本执行失败。3 条评论。 |
| [#12803](https://github.com/earendil-works/pi/issues/12803) | **使用 OpenAI Responses 时压缩保留的内容超过 keepRecentTokens** | 🟡 中 | `estimateTokens()` 按 `.thinking.length` 计量思考块大小，但加密推理内容在 `thinkingSignature` 中每次请求都会被发送，导致上下文不必要地膨胀。3 条评论。 |
| [#13258](https://github.com/earendil-works/pi/issues/13258) | **pi-durable：支持在运行边界执行持久化扩展任务** | 🟢 增强功能 | 功能请求：希望 Durable 在运行失败或用户按停止键时也能等待扩展任务完成，从而实现基于 Git 快照的文件变更撤销/重做。1 条评论。 |
| [#13304](https://github.com/earendil-works/pi/issues/13304) | **压缩摘要错误地包含读取失败的文件** | 🟡 中 | Pi 读取失败的文件（如 ENOENT 错误）被标记为"已读取"列入压缩摘要，可能导致模型在后续轮次中跳过这些文件。2 条评论。 |
| [#13319](https://github.com/earendil-works/pi/issues/13319) | **DeepSeek 达到 token 限制时 pi -p 退出码为 0 但无输出** | 🟡 中 | DeepSeek V4.1 Flash 返回 `stopReason: "length"`，但 `pi -p` 在 stdout/stderr 均无输出，尽管已耗尽全部 224 个输出 token 用于推理。2 条评论。 |
| [#13271](https://github.com/earendil-works/pi/issues/13271) | **grep 在非 Git 仓库中会忽略 .gitignore** | 🟡 中 | 在不含 `.git` 的目录中，`grep` 会搜索被 .gitignore 忽略的文件，而 `find` 却会隐藏它们，导致工具行为不一致。3 条评论。 |

## 重要 PR 进展

| # | 标题 | 摘要 | 状态 |
|---|-------|---------|--------|
| [#13354](https://github.com/earendil-works/pi/pull/13354) | **fix(pi-roam): 引导最后一步结束时打开 Coding** | 引导最后一步现在正确地在 Coding 模式下打开会话，而非 Home。 | ✅ 已合并 |
| [#13353](https://github.com/earendil-works/pi/pull/13353) | **fix(pi-roam): Show me around 瓦片在无服务商时也可打开引导** | Home 的"Show me around"瓦片现在从一开始即可交互；引导的第一步会自行添加服务商。 | ✅ 已合并 |
| [#13352](https://github.com/earendil-works/pi/pull/13352) | **fix(pi-roam): 介绍页或首次到达时不响应按压** | 防止在介绍页动画期间尝试交互导致冲突的 UI 状态。 | 🟡 开放 |
| [#13346](https://github.com/earendil-works/pi/pull/13346) | **feat: p4-mac-release 在发布前生成增量包** | 通过在发布前生成 Sparkle 增量包优化 macOS 发布流水线（此前发布步骤耗时 21 分钟，总计 53 分钟）。 | 🟡 开放 |
| [#13345](https://github.com/earendil-works/pi/pull/13345) | **fix: p4-mac 通过魔数定位 Mach-O 文件** | 用直接检测魔数的方式替代 `file(1)`，将 CI 上 Mach-O 检测耗时从 95 秒降至约 15 秒。 | 🟡 开放 |
| [#13341](https://github.com/earendil-works/pi/pull/13341) | **fix(p4): Session defaults 的 Continue 独立展示** | 移除已展示在地图瓦片上的冗余"Show me around"/"改为打开 Coding"链接。 | ✅ 已合并 |
| [#13339](https://github.com/earendil-works/pi/pull/13339) | **fix(p4): 所有内置模型服务商均使用 models.dev 徽标** | 为 Groq、Bedrock、Cerebras、Fireworks、Together、NVIDIA 等补齐缺失的 models.dev 徽标。 | ✅ 已合并 |
| [#13337](https://github.com/earendil-works/pi/pull/13337) | **fix(pi-roam): 带插件标题收窄添加对话框** | "所有模型服务商"对话框现在有正确标题，并跳过空的登录步骤。 | ✅ 已合并 |
| [#13333](https://github.com/earendil-works/pi/pull/13333) | **fix(env,pi-roam): 通过 pi-env 守护进程启动 MCP stdio 服务器** | Windows 上的 MCP 服务器现通过 pi-env 守护进程启动，以正确处理启动器退出（`npx`、`uvx`、`.cmd` 垫片）。 | 🟡 开放 |
| [#13350](https://github.com/earendil-works/pi/pull/13350) | **fix(pi-roam): Show me around 改为引导模式，到达动画只播放一次** | 引导现要求步骤完成后才可继续；返回不再重播到达动画；地址状态得以保留。 | ✅ 已合并 |

## 功能请求趋势

基于 Issue 分析，社区主要在请求：

1. **持久化对象生命周期** — 扩展希望在运行边界（即使失败或按停止键时）有生命周期钩子（#13258）
2. **模型目录时效性** — 请求更快的目录更新和模型添加流水线（#8393 请求接入 ModelScope，#13264 修复过时目录）
3. **更好的 Token/上下文管理** — 多个 Issue 涉及压缩行为、推理 token 计算和摘要膨胀问题（#12242、#12803、#13304）
4. **终端兼容性** — Zellij 原生终端 OSC 8 超链接支持（#13327）、调整大小后保持滚动位置（#13255）
5. **工具行为一致性** — `grep` 和 `find` 应统一处理 `.gitignore`（#13271）；通过设置暴露延迟工具（#13313）
6. **Windows 平台一致性** — Git 分支轮询回退仅限 WSL（#13311），Windows 上的 MCP 服务器生命周期（#13333、#13332）

## 开发者痛点

| 类别 | 详情 |
|----------|---------|
| **压缩性能** | 这是按严重程度排名第一的问题：压缩摘要无限膨胀，大型会话变得无法使用（压缩耗时 588 秒，消耗 75k 输出 token）。 |
| **ModelRuntime 共享** | 子代理扩展注册会破坏父会话状态，阻断多代理工作流。需要进行架构层面的审查。 |
| **目录过时** | 捆绑的服务商目录落后于实际模型发布；`deepseek-v4.1-flash-fast` 在 8 天前发布 1.10.0 时就已缺失。 |
| **跨平台守护进程** | MCP 服务器、Git 监视器和文件读取器在 Windows 与 Unix 上的行为不一致，需要平台特定的处理方案。 |
| **输出处理边缘情况** | `pi -p` 在 token 限制时退出码为 0 但无输出；连接错误无任何调试可见性（#3679、#13319）。 |
| **发布流水线缓慢** | macOS 发布任务 45% 的时间花在增量包生成和 Mach-O 检测上（#13346、#13345）。 |

---

*本速报数据来源于 earendil-works/pi GitHub 仓库，生成日期 2026-12-19。完整数据集请访问 https://github.com/earendil-works/pi。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me go through it carefully and translate it while following all the rules specified:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, issue/PR references, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers as-is
5. Use natural technical Chinese - not a literal word-for-word translation

Let me translate section by section:

Title: "Qwen Code Community Digest — 2026-12-19" → "Qwen Code 社区周报 — 2026-12-19"

Section 1 "Today's Highlights":
- This is a summary paragraph, translate naturally

Section 2 "Releases":
- Straightforward, translate naturally

Section 3 "Hot Issues":
- Table with headers, translate content naturally while keeping URLs, issue numbers, and special formatting

Section 4 "Key PR Progress":
- Similar table translation

Section 5 "Hot Discussions":
- Simple note

Section 6 "Feature Request Trends":
- Table translation

Section 7 "Developer Pain Points":
- Table translation

Footer:
- Keep as-is

Let me do the translation now, being careful with technical terminology:

- "digest" → 周报
- "hot issues" → 热门 issue
- "key PR progress" → 重要 PR 进展
- "feature request trends" → 功能需求趋势
- "developer pain points" → 开发者痛点
- "cold starts" → 冷启动
- "startup time" → 启动时间
- "performance optimizations" → 性能优化
- "CI failures" → CI 失败
- "automated bot" → 自动机器人
- "feature PRs" → 功能 PR


- "core refactoring" → 核心重构
- "loop kernel" → 循环内核
- "Managed Agent" → Managed Agent (keep as English term)
- "session locks" → 会话锁
- "provisional" → 临时/待定
- "re-runs" → 重新运行

I need to translate the content naturally while preserving all technical terms, URLs, issue numbers, and formatting exactly as they appear. The key is maintaining the structure and using appropriate Chinese technical terminology that developers would recognize.
</think>


# Qwen Code 社区周报 — 2026-12-19

## 1. 今日要点

Qwen Code 团队正在对代码库进行全面性能优化，多个 PR 聚焦于 Managed Agent 启动时间、CLI 冷启动延迟和会话管理性能。主要的架构跟踪 issue（#17045）持续推进 1.0 Preview 循环内核合入 main 分支的工作。CI 基础设施出现较多噪音，大量自动化的失败报告涌入，但大多数被标记为"待定"——待重新运行后确认。

## 2. 版本发布

过去 24 小时内无新版本发布。

## 3. 热门 Issue

| # | 标题 | 为何重要 | 社区反馈 |
|---|-------|----------------|-------------------|
| [#17045](https://github.com/QwenLM/qwen-code/issues/17045) | **tracking(core): 将 1.0 Preview 循环内核合入 main** | P1 级跟踪 issue，推进 `query()` 背后事件驱动内核的重构。这是影响所有 agent 交互面的 1.x 基础架构工作。 | 28 条评论，进行中 |
| [#20962](https://github.com/QwenLM/qwen-code/issues/20962) | **proposal(managed-agent): 对每次 Turn 的 Session 锁进行压测** | 提出先测量后优化的方法，识别 Managed Agent Server 在高并发下是否存在行锁和连接池饱和问题。 | 17 条评论，高优先级性能调研 |
| [#21254](https://github.com/QwenLM/qwen-code/issues/21254) | **perf(managed-agent): 减少流式回复之间的间隔** | 用户在排队消息加入活跃 Turn 时会感受到超过 1 秒的延迟——明显的用户体验回退。 | 5 条评论，P2 优先级 |
| [#21268](https://github.com/QwenLM/qwen-code/issues/21268) | **Evaluate Bun AOT for faster CLI cold starts** | 延续 #11607，评估 Bun 的 AOT 编译器是否能降低 CLI 和 ACP worker 的启动延迟与内存占用。 | 5 条评论，探索阶段 |
| [#21297](https://github.com/QwenLM/qwen-code/issues/21297) | **Unchanged-read dedup stubs ranged re-reads, non-thinking models loop** | 自 0.28.3 起，范围读取对未修改文件返回占位符而非内容，导致非 thinking 模型进入循环。 | 4 条评论，P2 bug |
| [#21136](https://github.com/QwenLM/qwen-code/issues/21136) | **feat(acp): 支持标准 ACP elicitation.form** | 为 `ask_user_question` 增加表单模式采集能力，扩展 ACP 能力层级。 | 4 条评论，集成功能 |
| [#21298](https://github.com/QwenLM/qwen-code/issues/21298) | **feat(sdk-java): 添加进程内 MCP 工具运行时** | 允许 Java 应用注册本地工具处理器，无需单独运行 MCP 服务器进程。 | 3 条评论，SDK 增强 |
| [#10908](https://github.com/QwenLM/qwen-code/issues/10908) | **CI test time bound by module import cost** | Release 运行中模块导入耗时超过断言执行时间（`cli` 工作区导入 2223s vs 测试 1372s）。 | 11 条评论，P2 改进 |
| [#19476](https://github.com/QwenLM/qwen-code/issues/19476) | **tracking(serve): 将 qwen serve 移至独立包** | 将 `qwen serve` 从 CLI 包重构到 `packages/serve`，以降低耦合（当前涉及 197 个模块）。 | 9 条评论，P1 重构 |
| [#19345](https://github.com/QwenLM/qwen-code/issues/19345) | **test(managed-agent): 添加 fail-closed 负向测试** | 承接 #19249，补充外部工作区委托测试和幂等性验证。 | 4 条评论，P2 测试 |

**CI 噪音说明**：#19676（140 条评论）、#20732（84 条评论）、#20106（31 条评论）等均为自动机器人报告。大多数被标记为"临时"——报告生成时 main 已前进至失败提交之后，后续运行可能通过。

## 4. 重要 PR 进展

| # | 标题 | 影响 |
|---|-------|--------|
| [#21343](https://github.com/QwenLM/qwen-code/pull/21343) | **feat(serve,web-shell): 通过多批次规划扩展 Inbox Copilot** | 将 AI 原生事件 Inbox Copilot 扩展至 24 条事件上限之外，为高并发守护进程提供有界并发批处理能力。 |
| [#21317](https://github.com/QwenLM/qwen-code/pull/21317) | **fix(managed-agent): 重试丢失的用户消息认领** | Hosted Turns 现在在瞬态失败后重试认领排队中的用户消息（最多 3 次），提升可靠性。 |
| [#21342](https://github.com/QwenLM/qwen-code/pull/21342) | **perf(core,cli): 不再为每个 Hosted Turn 构建本地工具** | 通过向 Config 请求空注册表，消除 Hosted Harness Turns 的冗余工具注册表构建。 |
| [#21278](https://github.com/QwenLM/qwen-code/pull/21278) | **perf(managed-agent): 精简 JDBC 绑定内存分配** | 五项针对性改进：消除 Java 持久层的浪费性 UTF-8 分配、空闲锁、空闲拉取心跳和投影泄漏。 |
| [#21293](https://github.com/QwenLM/qwen-code/pull/21293) | **perf(managed): 加速本地启动与关闭** | 移除 main 启动/关闭的主要瓶颈；Hosted Harness 的零等待首次和工作恢复轮询握手。 |
| [#21164](https://github.com/QwenLM/qwen-code/pull/21164) | **perf(cli): 启用持久化 Rust 扫描器 worker** | 交互式 CLI 和 Managed 工具 worker 的持久化复用，降低每次调用的开销。 |
| [#21165](https://github.com/QwenLM/qwen-code/pull/21165) | **perf(core): 添加 Rust walk-contained 操作符** | 用 Rust 实现的 globbing 替换 `worker_threads`，提升 Managed GlobTool 性能并保持一致性。 |
| [#21158](https://github.com/QwenLM/qwen-code/pull/21158) | **perf(core): 移除每 Turn 的 git 子进程调用** | 缓存 auto-memory 快照格式化，消除了每次 turn 的同步 git 子进程调用。 |
| [#21155](https://github.com/QwenLM/qwen-code/pull/21155) | **perf(core): 共享有界 auto-memory 扫描缓存** | 跨会话缓存 auto-memory 扫描结果，采用有界并发控制以降低 prompt 延迟。 |
| [#21219](https://github.com/QwenLM/qwen-code/pull/21219) | **perf(serve): 扩展 autofix-pr watches**（已关闭） | 为规模化 PR 监听引入增量 worktree 差量、热/冷分层和弱 ETag 304 支持。 |
| [#21097](https://github.com/QwenLM/qwen-code/pull/21097) | **perf(serve): 延迟 worktree standby 池**（已关闭） | 添加 worktree standby 池和本地 hooksPath 快速路径，加速会话创建。 |
| [#20555](https://github.com/QwenLM/qwen-code/pull/20555) | **feat(web-shell): 可视化 shell 队列、shell 模式 @ 路径辅助** | 流式 turn 期间的 shell 命令显示在可见队列中，支持移除和点击填充编辑。 |

## 5. 热门讨论

*本期无讨论数据。*

## 6. 功能需求趋势

社区关注点正在向以下几个宏观主题聚拢：

| 主题 | 证据 |
|-------|----------|
| **性能与延迟优化** | 多个 PR 聚焦冷启动（#21268 Bun AOT）、每 Turn 开销（#21342、#21158、#21155）和 Managed Agent 响应性（#21254、#20962）。 |
| **Managed Agent 可扩展性** | 会话锁优化（#20962）、JDBC 分配精简（#21278）、启动/关闭加速（#21293）和 Inbox Copilot 扩展（#21343）。 |
| **CLI 与工具链改进** | 持久化 Rust 扫描器 worker（#21164）、Bun AOT 评估（#21268）和 shell 队列用户体验（#20555）。 |
| **核心架构重构** | 1.0 Preview 内核合入（#17045）、`qwen serve` 包提取（#19476）。 |
| **SDK 可扩展性** | Java SDK 进程内 MCP 运行时（#21298）、ACP 表单采集（#21136）。 |
| **测试与 CI 效率** | 模块导入成本降低（#10908）、fail-closed 负向测试（#19345）、自动化的不稳定性测试。 |

## 7. 开发者痛点

| 痛点 | 详情 |
|------------|---------|
| **CI 不稳定性与噪音** | 自动机器人每天上报大量"待定"CI 失败 issue（部分超过 100 条评论），掩盖了真正的回归问题。 |
| **测试套件缓慢** | 模块导入耗时主导测试时间——`cli` 工作区导入 2223s 而实际测试仅 1372s（#10908）。 |
| **Managed Agent 延迟峰值** | 排队消息切换时流式回复间隔超过 1 秒（#21254）。 |
| **文件读取去重回退** | 范围读取对未修改文件返回占位符，导致非 thinking 模型循环（#21297）。 |
| **包耦合紧密** | `qwen serve` 涉及 CLI 包中 197 个模块，增加维护复杂度（#19476）。 |
| **会话锁竞争** | 每次 Turn 的 Session 锁在高并发下疑似导致资源饱和（#20962）。 |

---

*本周报基于 [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) 2026-12-19 的 GitHub 数据生成。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*