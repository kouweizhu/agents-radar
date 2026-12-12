# AI CLI 工具社区动态日报 2026-12-12

> 生成时间: 2026-12-12 11:57 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text while preserving the Markdown structure exactly
2. Keep all URLs, link targets, code spans, code blocks, numbers, dates as-is
3. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
4. Keep issue/PR references like #12345 and their link text as-is
5. Use natural technical Chinese — not literal word-for-word
6. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me translate this carefully section by section.

Title: "Cross-Tool Comparison Report: AI CLI Tools Ecosystem" 
→ "跨工具对比报告：AI 命令行工具生态全景"

Report Date → 报告日期
Scope → 范围

Section 1: Ecosystem Overview
The ecosystem collectively prioritizes session management, cross-platform reliability, and MCP ecosystem expansion as the primary differentiation vectors.
→ 整个生态系统的核心差异化方向集中在会话管理、跨平台可靠性以及 MCP 生态扩展上。

Section 2: Activity Comparison
- Highest velocity → 最高活跃度
- Discussion-heavy → 讨论活跃型
- Release cadence contrast → 发布节奏对比

Section 3: Shared Feature Directions
- Session & Continuity Management → 会话与连续性管理
- Cross-Platform Reliability (Windows Focus) → 跨平台可靠性（聚焦 Windows）
- MCP Ecosystem Expansion → MCP 生态扩展
- Model Provider Flexibility → 模型提供商灵活性

Section 4: Differentiation Analysis
- Target User Profiles → 目标用户画像
- Technical Approach Divergence → 技术路线分化
- Unique Technical Focuses → 独特技术重心


- Community Momentum & Maturity → 社区活力与成熟度
- Velocity Rankings → 活跃度排名
- Maturity Indicators → 成熟度指标
- Trend Signals → 趋势信号

Now I'll translate the full report, maintaining consistent technical terminology throughout.
</think>


# 跨工具对比报告：AI 命令行工具生态全景

**报告日期：** 2026-12-12
**覆盖范围：** Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、OpenCode、Pi、Qwen Code

---

## 1. 生态全景

AI 命令行工具领域已步入成熟期，七款各具特色的产品在这一细分市场展开竞争。Anthropic 的 Claude Code 与 OpenAI 的 Codex 占据企业级赛道，凭借深度 IDE 集成和托管服务支持赢得大型团队青睐；Google Gemini CLI 和 Qwen Code 则面向成本敏感型开发者，提供开放权重模型的兼容性。社区驱动的 OpenCode 和 Pi 以插件架构和多提供商灵活性为卖点，走 extensibility-first 的路线。GitHub Copilot CLI 虽然发布节奏相对保守，但凭借与 GitHub 生态的深度绑定仍占据一席之地。整个生态的核心差异化方向集中在会话管理、跨平台可靠性以及 MCP 生态扩展上。

---

## 2. 活跃度对比

| 工具 | Issues（24h） | PRs（24h） | Discussions | Releases（24h） | 社区渠道模式 |
|------|-------------|-----------|-------------|----------------|------------------------|
| **Claude Code** | 50 | 0 合并 | 0 | v2.1.346（小版本） | Issues 为主 |
| **OpenAI Codex** | 50 | 20 | 19 | rust-v0.177.3（重大更新） | 全渠道活跃 |
| **Gemini CLI** | 50 | 20 | N/A | v0.75.0-nightly（修复） | Issues + PRs |
| **GitHub Copilot CLI** | 26 | 1 | 0 | v1.0.126-2（补丁系列） | Issues 为主 |
| **OpenCode** | 50 | 20 | N/A | 2 个版本（preview + daemon） | Issues + PRs |
| **Pi** | 41 | 21 | 2 | v1.10.0（重大更新） | 混合型 |
| **Qwen Code** | 50 | 20 | N/A | v0.29.10 | Issues + PRs |

**分析：**

- **最高活跃度：** Qwen Code 和 OpenCode 在 24 小时内 PR 数均达到 20+ 条，迭代速度惊人。
- **讨论最活跃：** OpenAI Codex 独树一帜地将 GitHub Discussions 作为主要社区渠道（19 个活跃讨论），反映出更偏向产品运营的社区运营思路。
- **发布节奏分化：** Claude Code 和 Gemini CLI 发布频率较低，以小幅补丁为主；而 Codex 和 Pi 则会推送更新默认模型和核心行为的大版本。
- **社区渠道多样性：** 大多数工具主要依赖 Issues；只有 Codex 和 Pi 实质性使用 Discussions，说明这两个社区已从单纯的 Bug 追踪演进到战略性对话层面。

---

## 3. 共性需求分析

以下需求在多个工具社区中反复出现，代表了整个行业共同面对的工程挑战：

### 会话与连续性管理
| 需求 | 相关工具 | 证据 |
|------|----------------|----------|
| 在不同执行者或设备间进行会话交接/迁移 | Claude Code（#11455、#98937）、Qwen Code（#13617）、OpenCode（#64367） | 跨工具对此达成共识 |
| 在临时环境中保持会话状态持久化 | GitHub Copilot CLI（#3021）、OpenCode（#64367） | Docker/CI 容器工作流 |
| 后台会话的容灾能力 | Claude Code（#103974）、GitHub Copilot CLI（#58297） | macOS 强制退出场景下的恢复能力 |

### 跨平台可靠性（聚焦 Windows）
| 需求 | 相关工具 | 证据 |
|------|----------------|----------|
| 抑制子进程窗口弹出 | OpenCode（#52266）、Gemini CLI（pre-SSE4.1 SIGILL） | `CREATE_NO_WINDOW`、CPU 兼容性 |
| 路径处理与大小写规范化 | OpenCode（#13027）、Claude Code（#60812） | Windows 工作区隔离 |
| TTY/控制台行为一致性 | OpenAI Codex（bracketed paste）、OpenCode（PTY 字节处理） | 终端交互保真度 |

### MCP 生态扩展
| 需求 | 相关工具 | 证据 |
|------|----------------|----------|
| 按项目/会话粒度开关 MCP 连接器 | Claude Code（#99407、#102436）、Gemini CLI（MCP discovery） | 企业多租户场景 |
| OAuth 令牌复用与刷新 | GitHub Copilot CLI（#4695、#5743）、Claude Code（#24103） | Meta Ads、Slack OAuth 故障 |
| MCP 超时边界控制 | Gemini CLI（#30775）、Claude Code（MCP Events） | Discovery 挂起、无限期等待 |

### 模型提供商灵活性
| 需求 | 相关工具 | 证据 |
|------|----------------|----------|
| 基于复杂度的分层路由（自动选择模型） | Gemini CLI（#30777）、Claude Code（default model） | 成本/质量平衡优化 |
| BYOK / 自定义提供商平权 | GitHub Copilot CLI（#5371）、Pi（llama.cpp） | 非专有模型使用 |
| Prompt 缓存可靠性 | Pi（#12965）、Claude Code（#12547） | 上下文复用正确性 |

---

## 4. 差异化分析

### 目标用户画像

| 工具 | 主要人群 | 次要人群 | 价格敏感度 |
|------|-----------------|-------------------|---------------------|
| **Claude Code** | 企业开发者（Anthropic 生态） | 需要合规与审计追溯的团队 | 低 — 绑定 Claude 订阅 |
| **OpenAI Codex** | Pro/Team 订阅用户 | Azure/Cloud 部署的企业用户 | 中 — 按模型能力分层 |
| **Gemini CLI** | 成本敏感型开发者 | 本地模型爱好者（Gemma） | 极低 — 免费层 + 开放权重 |
| **GitHub Copilot CLI** | GitHub 重度用户 | CI/CD 流水线集成者 | 低 — 绑定 Copilot 订阅 |
| **OpenCode** | 追求扩展性的用户 | 多提供商用户 | 极低 — 友好自托管 |
| **Pi** | 极简主义用户 | 本地模型运行者（llama.cpp） | 极低 — 轻量自包含 |
| **Qwen Code** | Qwen/阿里云生态用户 | 性能基准测试者 | 低 — Qwen 模型免费/商业 |

### 技术路线分化

| 维度 | Claude Code / Codex | Gemini CLI / Qwen Code | OpenCode / Pi | Copilot CLI |
|-----------|---------------------|------------------------|---------------|-------------|
| **模型绑定** | 专有优先 | 开放权重友好 | 多提供商无关 | GitHub models |
| **架构** | 单体（Electron） | 模块化 CLI（Node.js/Rust） | 插件可扩展 | 轻量 CLI |
| **Agent 范式** | 单一编排器 | 可配置子 Agent | 极简 harness | 任务驱动 |
| **MCP 集成** | 内置连接器 | CLI 原生 MCP | 扩展驱动 | 插件驱动 |
| **发布策略** | 慢大版本、快补丁 | Nightly + Stable 双轨 | Preview + Stable 双轨 | 增量补丁 |

### 独特技术重心

- **Claude Code：** 沙箱隔离（macOS `allowNewRepositories`）、插件生命周期管理、活动面板可靠性
- **OpenAI Codex：** 按订阅层级选择 TUI 模型、Guardian 审核体验、企业配额公平性
- **Gemini CLI：** AST 感知的工具发现、shell 解析 bash 兼容性、零依赖沙箱化
- **GitHub Copilot CLI：** 企业托管策略刷新、ACP 后续消息机制、MCP OAuth PKCE
- **OpenCode：** Rust 原生终端客户端、Nix 打包、Windows 进程派生（`CREATE_NO_WINDOW`）
- **Pi：** 启动时付费争议、Web Shell 语音/移动端、llama.cpp thinking levels
- **Qwen Code：** Managed Agent 故障门控、Git worktree 隔离、PR Watch 时间线系列

---

## 5. 社区活力与成熟度

### 活跃度排名

| 排名 | 工具 | PRs（24h） | 版本重要度 | 社区参与度 |
|------|------|-----------|---------------------|---------------------|
| 1 | **Qwen Code** | 20+ | v0.29.10（Web Shell 打磨） | 高 — 692 条评论的 CI issue 说明问题分类活跃 |
| 2 | **OpenAI Codex** | 20+ | GPT-6.3 Astra 设为默认 | 最高 — 19 个讨论 + 50 个 PR |
| 3 | **OpenCode** | 20+ | Rust 原生客户端预览 | 高 — Bug 报告多样、插件生态丰富 |
| 4 | **Gemini CLI** | 20+ | Nightly 修复 | 高 — 安全加固导向 |
| 5 | **Pi** | 21 | v1.10.0（重大模型支持） | 中 — 启动广告投诉获 53 赞同 |
| 6 | **GitHub Copilot CLI** | 1 | v1.0.126 补丁系列 | 中 — 企业导向，版本稳定 |
| 7 | **Claude Code** | 0 | v2.1.346（小版本） | 中 — 质量高但发布节奏慢 |

### 成熟度指标

| 工具 | Issue 响应速度 | PR 合并率 | 生态深度 |
|------|--------------------------|---------------|-----------------|
| **Claude Code** | 较慢（回归问题需数周） | 保守 | 深 — Claude.ai 集成 |
| **OpenAI Codex** | 快（关键问题 24-48h） | 活跃 | 深 — ChatGPT/Work/Team 集成 |
| **Gemini CLI** | 安全问题快，功能问题慢 | 活跃 | 成长期 — Gemini 生态 |
| **GitHub Copilot CLI** | 企业阻塞问题快 | 保守 | 深 — GitHub 生态 |
| **OpenCode** | 快（社区驱动） | 活跃 | 成长期 — 插件市场 |
| **Pi** | 快 | 活跃 | 小众 — 极简 harness 理念 |
| **Qwen Code** | 快（每日发布） | 非常活跃 | 成长期 — Qwen/阿里云集成 |

---

## 6. 趋势信号

### 开发者选型建议

1. **MCP 生态已成标配** — 所有工具都在 MCP 发现、OAuth 流程和按项目连接器管理上投入资源。预计 MCP 将成为通用扩展协议，评估工具时应关注 MCP 的性能表现（超时边界、scope 处理、OAuth 令牌复用），而非仅看是否存在 MCP 支持。

2. **跨平台仍是痛点** — OpenCode、Claude Code 和 Copilot CLI 的 Bug 追踪器中 Windows 相关问题占主导。如果你将 Windows 作为一等公民目标，大概率会遇到进程派生问题、Keychain 失败和 TTY 不一致等状况，可能需要临时方案或向供应商反馈。

3. **会话持久化是架构挑战** — 多款工具在临时会话状态管理上遇到困难。如果你的工作流需要支持重启、容器重建或崩溃后的会话恢复，应在上车前验证工具的会话序列化能力。

4. **企业功能趋于同质化** — 托管策略、配额公平性、基于角色的访问控制和审计追溯等功能已在 Claude Code、Codex 和 Copilot CLI 中广泛出现。这些正在从差异化卖点变为基线要求。

5. **模型路由灵活性正在兴起** — Gemini CLI 的可配置数值路由和 Codex 按订阅层级选模型的机制，表明精细化模型选择正在成为标准功能，有望帮助用户优化成本。

6. **社区项目面临可持续性拷问** — OpenCode 和 Pi 没有大厂背书，依赖活跃的维护者参与。在将其用于关键工作流前，评估维护者响应速度和 Issue 解决模式。

### 工具建设者的启示

1. **安全加固正在加速** — Gemini CLI 近期的 GIT_* 环境变量屏蔽、base64 路径校验和执行者授权强化，释放出安全期望提升的信号。应在沙箱化和命令注入防护上持续投入。

2. **CI 可靠性是信任信号** — Qwen Code 那条 692 条评论的 CI 故障 issue 表明，CI 不稳定比功能缺失更快速地侵蚀社区信心。自动化回归检测和快速测试套件已成为竞争性需求。

3. **性能回归追踪走向成熟** — Pi 将 13 分钟的测试套件缩短到 2 分钟、Codex 的 prompt 缓存分析，都说明性能已成为一等质量维度。应建立延迟、内存和 Token 消耗的遥测体系。

4. **用户付费反弹是真实存在的** — Pi 的启动广告引发 53 条赞同反对，说明社区对变现方式的容忍度有边界。任何打断用户工作流的新变现机制都会遭遇阻力。

---

*报告数据来源：七个 AI 命令行工具的 GitHub 社区数据 — 2026-12-12*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all text content while preserving the Markdown structure exactly
2. Keep all technical identifiers, URLs, numbers, dates as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me translate this carefully, section by section:

**Title and header:**
- "Claude Code Skills Community Highlights Report" → "Claude Code Skills 社区亮点报告"
- "Data as of 2026-12-12" → "数据截至 2026 年 12 月 12 日"
- "Source: github.com/anthropics/skills (official Claude Code Skills repository)" → "来源：github.com/anthropics/skills（Claude Code Skills 官方仓库）"

**Section 1: Top Skills Ranking**
- Keep the table structure
- Translate descriptions naturally
- Keep URLs and identifiers as-is

**Section 2: Community Demand Trends**
- Translate the issue descriptions
- Keep emoji and formatting

**Section 3: High-Potential Pending Skills**
- Keep table structure
- Translate descriptions

**Section 4: Skills Ecosystem Insight**
- Translate the quote/bullet points

Let me do this carefully:

"Top Skills Ranking" → "热门 Skills 排行"

"Top Skills Ranking" → "热门 Skills 排行"

"Top Skills Ranking" → "热门 Skills 排行"

"Top Skills Ranking" → "热门 Skills 排行"

"Top Skills Ranking" → "热门 Skills 排行"

"Top Skills Ranking" → "热门 Skills 排行"

"Top Skills Ranking" → "热门 Skills 排行"

"Top Skills Ranking" → "热门 Skills 排行"

"Top Skills Ranking" → "热门 Skills 排行"

"Top Skills Ranking" → "热门 Skills 排行"

Let me start the translation properly:

# Claude Code Skills 社区亮点报告

**数据截至 2026 年 12 月 12 日**  
*来源：github.com/anthropics/skills（Claude Code Skills 官方仓库）*

---

## 1. 热门 Skills 排行

以下 PR 代表了最受关注或最具影响力的 Skill 贡献。

需要说明的是，数据集中的评论数显示为"undefined"，但参与度可从讨论广度、安全严重程度和技术新颖性来推断。

| # | PR | 作者 | 领域 | 状态 | 核心要点 |
|---|-----|--------|------------|--------|----------------|
| 1 | **[fix(mcp-builder): 支持 mcp≥2 streamable_http_client](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | MCP 协议兼容性 | 进行中 | 修复 `mcp>=2.0.0` 的 API 变更；`streamable_http_client` 重命名为 `streamable_http_client`；自定义请求头现在需要 `create_mcp_http_client`。对外部 MCP 集成至关重要。 |
| 2 | **[webapp-testing: 避免 shell=True](https://github.com/anthropics/skills/pull/1980)** | Pcmhacker-piro | 安全修复 | 进行中 | 修补 `with_server.py` 中的 CWE-78 命令注入漏洞；将 `subprocess.Popen(shell=True)` 替换为更安全的 subprocess 处理方式。 |
| 3 | **[proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** | ProofCore-Protocol | Web3 / 智能合约 | 进行中 | 添加 Solidity/Rust 合约静态分析；通过零存储 Merkle 协议将加密审计证明锚定到 TON 区块链。创新的区块链集成方案。 |
| 4 | **[新增 notion-spec-to-implementation 和 quantitative-resume-auditor](https://github.com/anthropics/skills/pull/1245)** | mrdesouzaphd-cmyk | 生产力工作流 | 进行中 | 双向技能：产品规格转换为 Notion 任务计划；量化指标审计简历。 |
| 5 | **[新增 md2video-audio skill](https://github.com/anthropics/skills/pull/1703)** | 70v-Yoyo | 内容生成 | 进行中 | 基于 Marp 的零成本 Markdown 转 MP4，配有逼真配音；聚焦演示自动化。 |
| 6 | **[新增 pyxel skill](https://github.com/anthropics/skills/pull/525)** | kitao | 游戏开发 | 进行中 | 支持使用 Pyxel 进行 Python 复古游戏创建和调试；包含无头测试和帧检查功能。 |
| 7 | **[fix(docx): 将 LibreOffice 超时报告为错误](https://github.com/anthropics/skills/pull/1792)** | TINGyu123644 | 文档处理 | 进行中 | 修正 LibreOffice 挂起时的错误成功报告；验证输出 DOCX 中的修订标记（`w:ins`、`w:del`）。 |
| 8 | **[新增 document-typography skill](https://github.com/anthropics/skills/pull/514)** | PGTBoos | 文档质量 | 进行中 | 防止 AI 生成文档中的孤行/寡行文本和编号错位；确保通用排版质量。 |

---

## 2. 社区需求趋势

Issue 反映了三个主要需求方向：

### 🔴 关键：安全性与信任
**Issue #492**（46 条评论，3 👍）—— *安全：随 anthropic/ 命名空间分发的社区 Skills 存在信任边界滥用风险*  
一个高危漏洞，用户可能因误认为社区贡献的 Skills 来自 Anthropic 官方而授予其过高权限。这是该仓库中**讨论最多的 Issue**，反映了社区对 Skill 分发模式的广泛关注。

### 🟡 工作流与协作
- **Issue #228**（17 条评论，8 👍）—— 支持在 Claude.ai 中实现组织级 Skill 共享  
- **Issue #1385**（8 条评论）—— *提案：推理质量门禁管道* — 任务前校准、对抗性审查和交付验证  
- **Issue #1423**（8 条评论）—— *delivery-verification* skill — 会话结束质量门禁规范

### 🟢 开发者工具与可靠性
- **Issue #556**（13 条评论，7 👍）—— `run_eval.py: claude -p` 永不触发 Skills（触发率 0%）  
- **Issue #1352**（6 条评论，3 👍）—— 并行 worker 交叉匹配 Skill UUID，导致假阴性触发率  
- **Issue #1120**（5 条评论）—— `xlsx recalc.py` 因未受保护的 `socket.AF_UNIX` 访问在 Windows 上崩溃

### 概要：社区需要**安全加固、可在组织内部署的 Skills**，具备**可靠的触发机制**和**跨平台稳健性**——尤其在以下领域：工作流自动化（Notion、视频、文档）和新兴领域（Web3、游戏开发）。

---

## 3. 高潜力待合并 Skills

这些 PR 展示了活跃的开发状态，基于讨论活跃度和技术完整性，可能即将合并：

| PR | Skill | 潜在影响 | 关注理由 |
|----|-------|------------------|-----------|
| [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor` | ⭐⭐⭐ | 首个 Web3/区块链专用 Skill；独特的 TON 区块链集成 |
| [#1703](https://github.com/anthropics/skills/pull/1703) | `md2video-audio` | ⭐⭐⭐ | 创新的 Markdown 转视频零成本方案；广泛的创意应用前景 |
| [#525](https://github.com/anthropics/skills/pull/525) | `pyxel` | ⭐⭐ | 聚焦复古游戏细分领域；开发者社区关注度高 |
| [#1423](https://github.com/anthropics/skills/pull/1423) | `delivery-verification` | ⭐⭐⭐ | 质量门禁规范；契合 Issue #1385 的管道提案 |
| [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing`（安全修复） | ⭐⭐⭐ | 修复活跃的 CWE-78 漏洞；预计优先合并 |
| [#1245](https://github.com/anthropics/skills/pull/1245) | `notion-spec-to-implementation` | ⭐⭐ | 连接规格文档与 Notion 任务管理；聚焦生产力 |

---

## 4. Skills 生态系统洞察

> **社区最集中的需求是安全加固、可在组织内部署、具备可靠触发机制的 Skills——特别是在工作流自动化（Notion、视频、文档）和新兴领域（Web3、游戏开发）方向。**

---

### 关键观察

1. **安全话题主导讨论** — Issue #492（信任边界滥用）和 PR #1980（命令注入修复）表明安全是社区首要关注点。

2. **触发评估缺陷**是持续痛点 — 多个 Issue（#556、#1352、#1298）指向 `run_eval.py` 故障，损害了 Skill 质量保证。

3. **垂直领域 Skills 日益活跃** — Web3 审计（proofcore）、复古游戏（pyxel）和视频生成（md2video-audio）表明生态系统正在超越通用文档/代码 Skills 向专业领域扩展。

4. **组织级协作**是重大缺口 — 赞同最多的功能提案（#228，8 👍）请求原生组织级 Skill 共享，当前模型尚未支持。

5. **跨平台可靠性**仍有挑战 — xlsx、skill-creator 等工具中的 Windows 特定崩溃表明平台覆盖不均。</think>



---

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation, no preamble
2. Preserve Markdown structure exactly
3. Keep URLs, numbers, dates, code, version tags, issue numbers verbatim
4. Keep project names, repository slugs in original form
5. Use natural technical Chinese register

Let me translate section by section:

**Title and date/source:**
Claude Code 社区日报
日期：2026-12-12
来源：github.com/anthropics/claude-code

**Section 1: Today's Highlights**
The community's attention is dominated by a significant macOS regression (#114233) where Claude in Chrome is blocking all Amazon.com domains since December 5th, with 223 comments and 302 👍 reactions. Meanwhile, v2.1.346 shipped with a new sandbox.allowNewRepositories setting for macOS enabling git operations in sandboxed projects. The community continues to rally around session continuity and handoff features (#11455, #98937), which remain the most-voted enhancement requests with 58+ comments each.

社区今日焦点集中在一个重大 macOS 回归问题 (#114233)：自 12 月 5 日起，Chrome 中的 Claude 拦截了所有 amazon.com 域名，目前已积累 223 条评论和 302 个 👍，成为最高热度 bug。同期发布的 v2.1.346 新增了 `sandbox.allowNewRepositories` 配置项，允许在 macOS 沙箱项目中执行 git 操作。社区持续关注会话连续性和交接功能 (#11455, #98937)，这两项功能请求分别获得 58+ 条评论，是目前支持率最高的改进需求。

**Section 2: Releases**
Version v2.1.346 adds sandbox.allowNewRepositories for macOS to enable git repository operations within sandboxed projects, and includes a warning when plugin uninstallation may not fully clear saved options or secrets.

**Section 3: Hot Issues**
Critical issue #114233 (302 👍, 223 comments) affects Amazon.com access across Chrome and Claude interactions on macOS. Feature request #11455 (27 👍, 58 comments) addresses Session Handoff and Continuity Support. Platform-specific bugs include #112420 on Windows where the model ignores CLAUDE.md rules, #111239 on macOS where the Activity panel doesn't stay pinned, and #75905 on Linux where windows unexpectedly raise on hover. Additional issues track trailing whitespace stripping on Windows (#100296), Force Quit behavior affecting background sessions on macOS (#103974), and environment variable expansion problems with `${CLAUDE_PLUGIN_DATA}` on Windows (#116605).

CPU compatibility concerns emerge with SIGILL errors on older Intel hardware (#80443) and POPCNT crashes affecting Core 2 Duo systems (#109184).

The v2.1.346 release adds sandbox configuration options for macOS and improved plugin uninstall warnings. Hot discussions section has no data to display. Feature request trends show strong interest in session handoff and continuity features with combined comment engagement. MCP connector management and Events/streaming capabilities represent active development areas. Cross-platform agent coordination and remote control integration round out key feature directions. Developer feedback highlights platform-specific regressions on macOS affecting core workflows, CPU compatibility limitations for legacy hardware, and Windows-specific plugin and connector challenges. Token management, TUI scrollback issues, and permission approval UX represent additional friction points for users.

跨平台 agent 仪表板和远程控制集成是用户关注的重点功能方向。开发者反馈表明 macOS 平台回归问题影响了核心工作流程，CPU 兼容性限制了遗留硬件支持，Windows 特定的插件和连接器存在挑战。Token 管理、TUI 回滚问题和权限审批用户体验代表了用户摩擦的其他方面。

Token/cost optimization 通过计划性聊天转换、后台任务分离和 VS Code 缓存保持来降低成本。Remote Control 集成允许从移动应用批准计算机使用请求。

关于痛点，平台回归问题（特别是 macOS）频率高，对核心工作流程影响严重。Amazon.com 拦截、活动面板固定和后台会话终止等问题打断了用户的关键操作。CPU 兼容性是新兴问题，限制了旧硬件上的采用。Windows 特定问题（插件数据路径扩展、尾随空白符剥离、计划任务 UI 错误）属于中等频率。上下文/token 管理问题持续存在，长会话变得昂贵且脆弱，自动压缩可能导致数据丢失。连接器限制问题反复出现，Shopify 多店铺、Gmail 别名过滤、Google Docs 页面大小等企业用例支持不足。TUI 回滚损坏在基于 libghostty 的终端中频率中等，终端高度变化会损坏历史记录。权限审批 UX 问题虽然孤立但会阻止操作，远程控制移动应用缺乏计算机使用请求的允许/拒绝控制。

反馈和文档链接保持不变。

现在检查翻译的自然性和技术表达。确保术语一致——"沙盒"与"沙箱"，"回归"与"回归问题"，"连续性"等词汇选择准确。保持代码和命令原样，保留技术术语如 MCP、API、UX 等。验证日期和版本号保持原格式。确保表格格式完整，Markdown 结构保留。
</think>


# Claude Code 社区日报

**日期：** 2026-12-12
**来源：** [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 1. 今日焦点

社区今日焦点集中在一个重大 macOS 回归问题 (#114233)：自 12 月 5 日起，Chrome 中的 Claude 拦截了所有 amazon.com 域名，目前已积累 223 条评论和 302 个 👍，成为最高热度 bug。同期发布的 v2.1.346 新增了 `sandbox.allowNewRepositories` 配置项，允许在 macOS 沙盒项目中执行 git 操作。社区持续关注会话连续性和交接功能 (#11455, #98937)，这两项功能请求分别获得 58+ 条评论，是目前支持率最高的改进需求。

---

## 2. 版本发布

| 版本 | 变更内容 |
|------|---------|
| **v2.1.346** | **新增：** macOS 平台的 `sandbox.allowNewRepositories` 配置项——允许沙盒化命令在项目内克隆或创建 git 仓库。**新增：** 在 `claude plugin uninstall` 和 `/plugin` 命令中新增警告，提示插件的保存选项或密钥可能未被完全删除，并提供后续操作指引。 |

---

## 3. 热门 Issues

| # | Issue | 摘要 | 评论数 | 👍 |
|---|-------|---------|----------|-----|
| [#114233](https://github.com/anthropics/claude-code/issues/114233) | **严重：Amazon.com 在 macOS 上被拦截** | Chrome 中的 Claude 拒绝所有 amazon.com 地址，提示"因安全限制不允许访问"，自 12 月 5 日起受影响。涉及 Amazon Ads、KDP 报告、产品页面等。302 个 👍 使其成为支持率最高的 bug 报告。 | 223 | 302 |
| [#11455](https://github.com/anthropics/claude-code/issues/11455) | **会话交接 / 连续性支持** | 功能请求：实现跨上下文或跨团队的无缝会话转移。高度参与度表明工作流连续性需求强烈。 | 58 | 27 |
| [#112420](https://github.com/anthropics/claude-code/issues/112420) | **模型忽略 CLAUDE.md 规则** (Windows) | 桌面应用忽略关于禁止模拟和编写其他 agent 计划时不再询问权限的明确规则。影响多 agent 工作流。 | 13 | 0 |
| [#111239](https://github.com/anthropics/claude-code/issues/111239) | **活动面板固定失效 bug** (macOS) | 桌面应用的活动面板在打开分屏后不再保持固定。影响工作流可见性的回归问题。 | 12 | 28 |
| [#75905](https://github.com/anthropics/claude-code/issues/75905) | **鼠标悬停时窗口上浮** (Linux) | Claude Desktop 窗口在 LinuxMint/Cinnamon 环境下鼠标悬停时意外置顶，与其他 Electron 应用行为不同。 | 13 | 5 |
| [#100296](https://github.com/anthropics/claude-code/issues/100296) | **尾随空格静默删除** (Windows) | Write 和 Edit 工具会移除尾随空格；当 new_string 仅为空白时，替换操作会变成删除操作。数据完整性隐患。 | 3 | 1 |
| [#103974](https://github.com/anthropics/claude-code/issues/103974) | **强制退出会终止后台会话** (macOS) | 强制退出一个无关应用会同时终止后台会话守护进程及所有 17 个 `--bg` 会话。对后台工作流可靠性至关重要。 | 1 | 0 |
| [#116605](https://github.com/anthropics/claude-code/issues/116605) | **`${CLAUDE_PLUGIN_DATA}` 未展开** (Windows) | Windows 桌面应用 (MSIX) 未展开插件 MCP 参数中的 `${CLAUDE_PLUGIN_DATA}`，导致 chrome-devtools-mcp 无法正常工作。 | 1 | 0 |
| [#80443](https://github.com/anthropics/claude-code/issues/80443) | **Pre-SSE4.1 CPU 上出现 SIGILL** (Linux) | 二进制文件在旧款 Intel CPU 上执行不支持的 POPCNT 指令。请求提供更低基线版本。 | 4 | 0 |
| [#109184](https://github.com/anthropics/claude-code/issues/109184) | **Core 2 Duo T8100 上 POPCNT 崩溃** (Linux) | 与 #80443 相关——确认 Intel Core 2 系列 CPU 存在更广泛的兼容性影响。 | 1 | 0 |

---

## 4. 重要 PR 进展

*过去 24 小时内无 PR 合并或更新。*

---

## 5. 热门讨论

*本周期无讨论数据。*

---

## 6. 功能请求趋势

通过对 open 和 recently-closed issues 的分析，揭示以下主导功能方向：

| 主题 | 相关 Issues | 需求信号 |
|-------|----------------|---------------|
| **会话交接与连续性** | [#11455](https://github.com/anthropics/claude-code/issues/11455), [#98937](https://github.com/anthropics/claude-code/issues/98937) | 合计 67+ 条评论；最高优先级的增强功能 |
| **Agent 团队协作** | [#104568](https://github.com/anthropics/claude-code/issues/104568) | 基于 PR 的团队工作流，支持互审和编排式合并 |
| **MCP 连接器管理** | [#99407](https://github.com/anthropics/claude-code/issues/99407), [#102436](https://github.com/anthropics/claude-code/issues/102436), [#96832](https://github.com/anthropics/claude-code/issues/96832) | 按项目切换连接器；连接多店铺；定时启用连接器 |
| **MCP Events 与流式处理** | [#112602](https://github.com/anthropics/claude-code/issues/112602), [#115001](https://github.com/anthropics/claude-code/issues/115001) | SEP-3415 支持；MCP 事件触发 routine |
| **跨平台 Agent 仪表板** | [#115524](https://github.com/anthropics/claude-code/issues/115524), [#115353](https://github.com/anthropics/claude-code/issues/115353) | 跨 Claude Code、Codex、OpenCode、Pi 的统一视图 |
| **Token/成本优化** | [#116620](https://github.com/anthropics/claude-code/issues/116620) | 计划性聊天转换、后台任务分离、VS Code 缓存保活 |
| **远程控制集成** | [#99609](https://github.com/anthropics/claude-code/issues/99609) | 移动端 Remote Control 应用批准 computer-use 请求 |

---

## 7. 开发者痛点

| 痛点 | 频率 | 影响 |
|------------|-----------|--------|
| **平台回归问题（聚焦 macOS）** | 高 | Amazon.com 拦截、活动面板固定失效、后台会话终止——核心工作流受阻 |
| **CPU 兼容性** | 上升中 | Pre-SSE4.1 和 Core 2 Duo 用户无法运行 Linux 二进制；限制旧硬件上的采用 |
| **Windows 特定问题** | 中等 | 插件数据路径展开、尾随空格删除、计划任务 UI 错误 |
| **上下文/Token 管理** | 持续性 | 长会话变得昂贵且脆弱；自动压缩导致数据丢失 |
| **连接器局限性** | 反复出现 | Shopify 多店铺、Gmail 别名过滤、Google Docs 页面大小——企业用例支持不足 |
| **TUI 回滚损坏** | 中等 | 基于 libghostty 的终端中，终端高度变化会损坏历史记录 |
| **权限审批 UX** | 孤立但阻塞 | Remote Control 移动应用缺少 computer-use 请求的允许/拒绝控制 |

---

**📬 提交反馈或 issues：** [github.com/anthropics/claude-code/issues](https://github.com/anthropics/claude-code/issues)
**📖 文档：** [docs.anthropic.com/claude-code](https://docs.anthropic.com/claude-code)

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the markdown structure exactly
2. Keep all URLs, version tags, issue numbers, file paths, code identifiers as-is
3. Use natural technical Chinese suitable for a developer newsletter
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

**Title and date**: OpenAI Codex 社区简报 — 2026-12-12

**Today's Highlights**: The most significant update today... I need to translate this naturally.

Let me go through the entire document carefully, translating each section while maintaining the structure.

Key terms to translate consistently:
- Release → 发布
- Issue → Issue（工单）
- Pull Request → PR（拉取请求）
- Discussion → 讨论
- Comment/Comments → 评论
- Thumbs up/👍 → 👍 
- Feature → 特性/功能
- Bug → Bug（缺陷）
- Enhancement → 增强
- Community → 社区
- Default → 默认
- Bundled catalog → 捆绑目录
- UI options → UI 选项
- Telemetry → 遥测/遥测数据
- Workspace → 工作区
- Chat/thread history → 聊天/对话历史
- OAuth → OAuth（保持原样）
- MCP → MCP（保持原样）
- CLI → CLI（保持原样）
- TUI → TUI（保持原样）
- Desktop app → 桌面应用
- Regression → 回归
- Opt-out → 选择退出
- Subscription tier → 订阅层级
- Rollout → 滚动发布/会话
- Sandbox/Sandboxed → 沙箱/沙箱化
- Draft → 草稿
- Pagination → 分页


- Feature flag / toggle → 功能开关
- Config override → 配置覆盖
- Daemon → 守护进程
- Guardian → Guardian（保持原样）
- Token → Token（保持原样）
- Content moderation → 内容审核
- Rate limit → 速率限制

Now I'll translate the full document section by section, maintaining all formatting and technical terminology exactly as it appears.
</think>


# OpenAI Codex 社区简报 — 2026-12-12

---

## 今日要点

本周最重要的更新是 **GPT-6.3 Astra** 模型在捆绑目录、Amazon Bedrock 和 Google Vertex AI 上晋升为默认模型（rust-v0.177.3），同时 UI 也做了相应调整——将不支持的功能选项在云服务商侧隐藏而非报错。24 小时内有大量 PR 合并，共计 20 个，覆盖几乎所有子系统——最值得关注的是 TUI 模型选择逻辑的全面重构以及遥测桶边界的重新划分。在 Issue 侧，社区最关心的问题依然是 **VS Code 中聊天记录按工作区隔离**（153 👍，70 条评论），其次是跨平台可靠性问题：macOS 上的 computer-use 光标残留、Windows 可写根目录处理以及官方 Meta Ads MCP 的 OAuth 失败。

---

## 最新发布

| 版本 | 摘要 |
|---|---|
| **rust-v0.177.3** | **GPT-6.3 Astra** 在捆绑目录中晋升为默认模型，并在 **Amazon Bedrock** 和 **Google Vertex AI** 上启用。之前在 Bedrock/Vertex 上不可用的 Persistent reasoning 选项以及 Vertex 上的 Fast mode 选项，现在已改为隐藏而非向用户展示错误。 |

---

## 热门 Issue

1. **[#25319] 将 Codex VS Code 聊天限定在当前工作区/项目范围内** — 70 条评论 · 153 👍  
   呼声最高的功能需求，遥遥领先。 用户希望聊天/对话历史只保留在当前工作区，这样打开另一个项目时 Codex 的上下文不会被无关对话污染。该需求持续吸引跨平台关注，标签为 enhancement + extension + session。  
   🔗 https://github.com/openai/codex/issues/25319

2. **[#46182] 桌面应用：已归档的 Codex Cloud 任务没有删除操作，只能取消归档** — 31 条评论 · 20 👍  
   用户无法在桌面应用 UI 中永久删除已归档的任务。当前的"取消归档/归档"开关无法满足用户清理任务列表的需求。这是一个影响工作流整洁度的简单 UX 缺口。  
   🔗 https://github.com/openai/codex/issues/46182

3. **[#43803] request_user_input_async 的问题卡片在对话最终消息渲染时自动消失** — 26 条评论 · 18 👍  
   在 macOS + GPT-6-Astra 环境下，模型发起的问题卡片会在用户有机会回答之前就消失，导致无法响应。这是对依赖模型提问的交互式工作流的功能性回归。  
   🔗 https://github.com/openai/codex/issues/43803

4. **[#24103] 官方 Meta Ads MCP OAuth 登录失败，返回 invalid_client_metadata** — 19 条评论 · 11 👍  
   官方 `mcp.facebook.com/ads` 服务器在动态注册阶段返回 400 Bad Request。这阻断了呼声最高的企业级集成，社区也投入了大量调试精力。  
   🔗 https://github.com/openai/codex/issues/24103

5. **[#46847] [macOS 桌面版] Computer Use 任务结束后留下浮动光标残影** — 17 条评论 · 9 👍  
   Codex 完成 computer-use 任务后，UI 中残留着幽灵光标覆盖层。这既是视觉 bug，也可能影响后续交互的可用性。  
   🔗 https://github.com/openai/codex/issues/46847

6. **[#60812] Windows 桌面版未将附加的次级项目文件夹纳入可写根目录** — 16 条评论 · 5 👍  
   在 Windows 11 上，附加到主项目的次级源代码文件夹被排除在 Codex 的可写根目录之外，导致无法对这些文件夹执行文件操作。影响大型代码库中常见的多文件夹工作区配置。  
   🔗 https://github.com/openai/codex/issues/60812

7. **[#60370] [ChatGPT 网页版] 生成文件的下载链接返回 HTTP 404** — 12 条评论 · 0 👍  
   在 ChatGPT 网页版对话中生成的文件无法从内联链接下载（"Library file not found" 404），而同一文件从 ChatGPT Space 下载则正常。这是影响核心工作流的明确回归。  
   🔗 https://github.com/openai/codex/issues/60370

8. **[#66603] 账号特定的 Codex 访问失败：持续出现模型容量错误（HTTP 502）和 Cloud 授权错误（HTTP 403）** — 12 条评论 · 3 👍  
   五个测试账号中有四个在桌面版和网页版 Codex 上持续失败，而一个账号正常工作。这指向服务端按账号维度的路由或配额管理 Bug。  
   🔗 https://github.com/openai/codex/issues/66603

9. **[#67099] ChatGPT 项目和对话出现在 Windows 版 Codex 侧边栏中** — 12 条评论 · 5 👍  
   Windows 上激活 Codex 模式后，侧边栏仍然显示 ChatGPT 项目和普通对话，而非隔离展示 Codex 内容。预期行为是专用的 Codex 项目列表。  
   🔗 https://github.com/openai/codex/issues/67099

10. **[#64392] "对话已达最大长度"在第 16 条消息时出现，没有任何计数器或预警** — 6 条评论 · 2 👍  
    ChatGPT Work 线程的对话长度限制远早于文档所述出现（16 条 vs 之前的 26 条），且没有任何用户可见的计数器或警告。这严重影响了长时运行的开发会话。  
    🔗 https://github.com/openai/codex/issues/64392

---

## 关键 PR 进展

| PR | 摘要 |
|---|---|
| **#67380** — 按订阅方案选择 TUI 模型默认值并尊重升级选择退出 | TUI 现在对消费者/商业账号默认 `gpt-6.3-astra` + Light 投入度，对工作区账号默认 `gpt-6.2-sol` + Medium 投入度。同时尊重用户选择退出升级的偏好。 |
| **#67370** — 在 TUI 中提供仅限当前线程的 GPT-6.3 Astra 试用 | 引入了一个动画欢迎流程和简洁公告，让符合条件用户在单线程内试用 GPT-6.3 Astra，而无需更改全局默认设置。 |
| **#67359** — 升级 `rmcp` 至 3.12.1 并保持 MCP 客户端兼容性 | 更新 MCP 运行时，修复了 token 刷新时的 scope 处理问题，并添加了对缺少 capability 元数据的 MCP 服务器的支持。 |
| **#67365** — 跟踪 Command Center 订阅的可视 Cloud 线程 | Command Center 现在能根据渲染的任务标题正确识别哪些 Cloud 订阅是可访问的，改善了多账号导航。 |
| **#67361** — Cloud 连接过程中保持 TUI 草稿可编辑 | Cloud 连接过程中草稿输入保持可编辑状态，防止在中断的对话恢复时意外丢失数据。 |
| **#67360** — TUI 中预加载 Cloud 线程的按需历史分页 | 实现 Cloud 线程历史的懒分页，而非预加载全部内容，降低初始加载时间和内存占用。 |
| **#65812** — 默认从面向模型的目录中省略技能描述 | 将 `omit_skill_descriptions` 标记为稳定版并默认启用，从目录条目中移除人类可读的描述以减少 prompt 膨胀。 |
| **#65367** — 在 Windows TUI 中启用括号粘贴模式 | 修复了 Windows 控制台的粘贴处理——之前错误地将 Shift+Enter 转换为普通 Enter，改善了 Windows 上的多行编辑体验。 |
| **#67412** — 用 Bazel 构建沙箱化 V8 以支持 Code Mode host 的 Cargo 构建 | 当已提供预构建的 Code Mode host 时，防止包构建器下载 V8，简化 CI/CD 流程。 |
| **#67352** — 更新 Guardian 请求评分审查理由的时机 | Guardian 现在先让审查者评估 `p_deny`，只在否定概率超过 50% 时才请求理由，用动态阈值替代了之前的 90% 固定截止值。 |
| **#67348** — 验证 app-server 配置覆盖并保留已保存的守护进程功能开关 | CLI 现在验证显式配置覆盖，并容忍旧版启动器遗留的未知功能开关，防止守护进程重启失败。 |
| **#67347** — 从 Guardian 历史中排除父级推理密文 | 防止加密推理载荷占用 Guardian 的历史预算，为可审查的上下文释放空间。 |
| **#67328** — 用户在对话中途转向时保持 Apps 验证提示打开 | 当用户在对话中途转向时，MCP 提示不再阻塞工具结果，提升响应性。 |
| **#67324** — 掩盖完整凭证文件时保留尾部换行符 | 修复了一个掩盖 Bug：之前尾部 `\r`/`\n` 字节被错误地纳入凭证 token 并从文件内容中排除。 |

---

## 热门讨论

### 创意

| # | 标题 | 摘要 |
|---|---|---|
| **#341** | Codex CLI 的多会话管理 | 请求从 CLI 保存、命名、列出和切换多个 Codex 会话（rollout）。11 条评论 · 35 👍。项目并行工作流需求旺盛。 |
| **#22356** | 与其他 Codex 账号的线程共享和交接 | 在协作者之间共享线程和交接未完成工作的功能。与团队协作开发相关。 |
| **#67432** | 让推广性的 Codex 配额重置对所有订阅者公平 | 提议按比例重置配额，使未用完配额的用户不会相比已用尽的用户受到惩罚。 |

### 问答

| # | 标题 | 摘要 |
|---|---|---|
| **#66591** | 如何用 Claude Code 和 OpenAI Codex 构建可靠的全自动工程团队？ | 社区讨论如何将 Claude Code 和 Codex 编排为协调的双智能体工程团队。12 条评论。 |
| **#67310** | 同一个 GPT-6.3 Astra，同一个 High 设置，两只完全不同的鹈鹕 | 持续调查相同 GPT-6.3 Astra prompt 之间的 token 差异和确定性。 |
| **#67362** | GPT-6.3 Astra High，两个 Pro 账号，每次 12,224 个输入 token | Token 开销调查的跟进，使用 Astra。 |
| **#67329** | GPT-6.3 Astra 鹈鹕测试，第二轮 — 额外多出 1,358 个输入 token | 尝试找出重复生成中意外 token 开销的来源。 |
| **#67235** | rust-v0.174.0-alpha.17 的历史配置模式 | 针对特定预发布标签的来源研究。 |

### 展示与分享

| # | 标题 | 摘要 |
|---|---|---|
| **#67419** | AgentCost Local：处理重复的 Codex token 快照 | 一个本地用量仪表盘项目，展示如何对 Codex 事件中的 token_count 快照进行去重。 |
| **#59032** | Turnfeed：用 Codex 构建的社交动态，用于比较真实 AI 体验 | 一个托管在 ChatGPT Sites 上的公开社交动态，用 Codex 构建，用于分享 AI 交互体验。 |
| **#65840** | Codex 的 Worktree Overview 插件 | 一个桌面插件，在交互式图中可视化 Git 分支、提交、工作树及其关联的 Codex 对话。 |
| **#67277** | 一个 API 和 MCP 服务器背后的 35 个小型任务专用模型 | Great Work Labs 开源项目，将 35 个专业模型封装在统一 API 和 MCP 服务器后面。 |
| **#67265** | 一道在 AI 编码智能体开始工作前读取其计划与你的需求是否匹配的关卡 | 开源工具（`generalstaff spec check`），在执行前验证智能体计划是否符合原始需求。 |
| **#67264** | 在独立的 Git worktree 中运行独立的 Codex CLI 任务 | 一个 AWO 工具，将独立的 Codex CLI 任务分配到独立 worktree，预览计划并验证合并结果。 |
| **#67240** | 可选徽章：开源编码智能体排行榜上的 Codex CLI | TerminalBlog 的排行榜对开源编码智能体进行排名；Codex CLI 目前位列第二。 |

---

## 功能需求趋势

汇总 50 个 Issue 和 19 个讨论，最被需求的特性为：

| 趋势 | 频次 | 证据 |
|---|---|---|
| **工作区/项目隔离的聊天** | 主导 | #25319（153 👍）+ 多条侧边栏混淆报告（#67099、#63028） |
| **持久化对话管理** | 高 | #46182（删除归档）、#64392（长度限制 + 预警）、#58297（工作中排队中的提示） |
| **跨平台可靠性（聚焦 Windows）** | 高 | #60812、#67099、#56421、#65269、#63526、#58496、#63952 — 均为 Windows 标签的 bug |
| **移动端体验对等** | 增长中 | #59106（iOS/Android 上的朗读功能）、#32519（移动端 ↔ 桌面端交接） |
| **MCP/OAuth 可靠性** | 高 | #24103（Meta Ads）、#56421（Windows 上的 MCP） |
| **模型选择与配额透明度** | 增长中 | #67370（试用流程）、#67432（公平配额重置）、#66454（速率限制可见性） |
| **Computer use 打磨** | 稳定 | #46847（光标残影）、#58496（屏幕捕获精度） |
| **本地环境工具** | 稳定 | #49272（本地操作不可用）、#65269（Windows 上本地命令挂起） |

---

## 开发者痛点

以下问题在 Issue、PR 和讨论中反复出现：

1. **Windows 是二等公民**。前 30 个 Issue 中有七个是 Windows 专属的回归或缺失功能（次级文件夹可写根目录、VS Code 命令挂起、侧边栏渗透、Projects 中的语音模式、Chrome 扩展超时、Gmail 时间戳 Bug）。这一比例说明 Windows 集成测试是瓶颈。

2. **MCP OAuth 脆弱**。Meta Ads MCP 失败（#24103）并非孤例——多个 MCP 相关 Issue 都提到注册失败、动态注册边界情况和 scope 刷新问题。`rmcp` 3.12.1 升级（#67359）解决了一部分，但生态系统仍然错误频发。

3. **对话长度无反馈**。运行长时编码会话的开发者会遭遇"最大长度"限制墙，没有任何计数器、没有任何预警，也没有恢复路径（#64392）。在自动化工作流中尤其痛苦。

4. **账号级访问不一致**。五分之四的账号失败而一个正常工作（#66603、#67447），指向服务端按账号维度的路由或配额管理 Bug，用户难以诊断或绕过。

5. **TUI/CLI 草稿状态易丢失**。在今天的 PR（#67361、#67360）之前，Cloud 中断后的草稿恢复可能覆盖输入或重发已接受的消息——这种行为会破坏脚本化工作流。

6. **安全拦截对合法开发过度敏感**。构建数据库管理工具、CLI 工具和自动化脚本的开发者会遭遇误报内容审核（#66057、#67440），被迫采用降低体验的变通方案。

7. **遥测和可观测性缺口**。社区构建的工具如 AgentCost Local（#67419）和 BuildGrowth（#67364）不得不逆向工程 Codex 的 token 快照和磁盘占用模式，说明内置用量报告对高级用户而言不够用。

---

*简报数据来源：github.com/openai/codex · 2026-12-12*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese while preserving all the formatting rules specified.

Let me carefully translate this:

1. Title and subtitle
2. Today's Highlights section
3. Releases section
4. Hot Issues section (with all 10 issues)
5. Key PR Progress section (with all 10 PRs)
6. Feature Request Trends section (with table)
7. Developer Pain Points section (with list)
8. Footer

I need to:
- Use natural technical Chinese
- Preserve all Markdown formatting
- Keep URLs, code, numbers, IDs as-is
- Keep project names, usernames, etc. in original form
- Use Chinese punctuation throughout

Let me translate section by section:

Title: Gemini CLI Community Digest — 2026-12-12
Subtitle: Today's Highlights
- The community shipped... → 社区发布了 v0.75.0-nightly...，修复了 InvalidStream 处理和符号链接代理文件的检测问题。
- Meanwhile... → 与此同时，大量 PR 活动围绕代理可靠性展开，包括新的可配置数值路由系统（PR #30777）和多项针对命令注入的安全加固补丁。
- The issue tracker... → 问题跟踪器保持活跃，共有 50 个开放条目，反映出社区对路由灵活性、子代理健壮性和浏览器自动化可靠性的强烈关注。

Releases section:
- v0.75.0-nightly.20261212.g2ecf9dce4
- Fix (core) → 修复（核心）: Stopped → 阻止了 InvalidStream...
- Fix (core) → 修复（核心）: Added recognition → 新增了对符号链接代理 markdown 文件的识别...

Hot Issues section:
I'll translate each issue title and description carefully, maintaining the technical accuracy and preserving the original formatting. The translation will focus on conveying the technical nuances while using appropriate Chinese technical terminology.

The community has highlighted several critical issues affecting the system's reliability and functionality. The generalist agent experiences persistent hanging problems, even during straightforward tasks like folder creation. Subagent recovery mechanisms show misleading success reporting, masking potential underlying failures. Browser subagents encounter platform-specific challenges on Wayland environments. Bug reporting mechanisms lack comprehensive subagent context, potentially obscuring important diagnostic information.

Key concerns include tool limitation strategies, output hook stability, and advanced routing configurations that could enhance system flexibility. The issues span critical infrastructure components, requiring targeted improvements to ensure robust performance across different use cases.

Emerging development priorities involve complex routing mechanisms, security enhancements, and precise shell parsing alignments. Recent pull requests demonstrate a focused approach on mitigating potential vulnerabilities while maintaining system adaptability.

Security-related work includes strategic blocking of environment variables and rigorous input validation. Specific efforts target base64 option verification and improving shell interaction reliability. Timeout configurations and file handling represent critical areas of ongoing refinement.

The current development trajectory emphasizes granular control, robust security protocols, and more intelligent system interactions across multiple configuration dimensions.

Key focus areas include:
- Advanced routing mechanisms
- Subagent reliability
- Browser agent maturation
- Tool orchestration
- Shell sandboxing techniques

The trend analysis reveals a comprehensive strategy targeting system complexity, performance optimization, and nuanced tool management approaches.

Critical development challenges center on agent stability, observability, routing flexibility, and robust shell interactions. Specific pain points involve blocking behaviors, context transparency, and intelligent workspace management.

The report highlights strategic improvements in multi-agent workflow debugging, task-aware model selection, and platform-specific compatibility. Critical areas include preventing agent hangs, enhancing subagent context capture, and implementing flexible routing mechanisms.

Key priorities emerge around preventing unintended modifications, managing tool limitations, and creating more intelligent sandboxing strategies for shell interactions.

I'll investigate AST-aware tooling and dynamic tool scoping to optimize code analysis capabilities, focusing on surgical precision and adaptive tool selection strategies. This approach aims to improve overall development workflow efficiency and error prevention.
</think>


# Gemini CLI 社区日报 — 2026-12-12

## 今日要闻

社区发布了 **v0.75.0-nightly.20261212**，修复了 InvalidStream 处理和符号链接代理文件识别问题。与此同时，大量 PR 活动围绕代理可靠性展开——包括一套新的可配置数值路由系统（PR #30777）和多项针对命令注入路径的安全加固补丁。问题跟踪器保持活跃，共有 50 个开放条目，反映出社区对路由灵活性、子代理健壮性和浏览器自动化可靠性的强烈关注。

---

## 版本发布

### v0.75.0-nightly.20261212.g2ecf9dce4
- **修复（核心）**：阻止了 `InvalidStream` 和 hook 终止轮次错误地穿透到 `checkNextSpeaker`，解决了轮次序列中的一个边界情况。
- **修复（核心）**：新增了对符号链接代理 markdown 文件的识别，确保通过符号链接加载的代理定义能被正确发现。

---

## 热门议题

### 1. [P1] 通用代理无限挂起 (#21409)
**作者**：turmanticant | 8 条评论 | 👍 8  
通用代理在简单任务（如创建文件夹）上无限挂起，等待超过一小时仍未响应。禁用子代理委托可临时解决。这代表了生产环境使用中的一个关键可靠性阻塞问题。  
🔗 [议题 #21409](https://github.com/google-gemini/gemini-cli/issues/21409)

### 2. [P1] MAX_TURNS 后子代理恢复仍报告成功 (#22323)
**作者**：matei-anghel | 14 条评论 | 👍 2  
`codebase_investigator` 子代理在达到最大轮次限制仍未完成分析时，仍报告 `status: "success"` 并以 `Termination Reason: "GOAL"` 结束。这掩盖了真实的失败，导致对结果产生虚假的信心。  
🔗 [议题 #22323](https://github.com/google-gemini/gemini-cli/issues/22323)

### 3. [P1] 浏览器子代理在 Wayland 上失败 (#21983)
**作者**：sigmaSd | 4 条评论 | 👍 1  
浏览器子代理在 Wayland 会话中失败，限制了 Linux 桌面环境的使用。这是影响大量用户群体的平台兼容性缺口。  
🔗 [议题 #21983](https://github.com/google-gemini/gemini-cli/issues/21983)

### 4. [P1] Bug 报告缺少子代理上下文 (#21763)
**作者**：rkj | 2 条评论 | 👍 0  
`/bug` 命令仅捕获主会话上下文，遗漏了子代理活动。这严重削弱了复杂代理工作流调试时 bug 报告的效用。  
🔗 [议题 #21763](https://github.com/google-gemini/gemini-cli/issues/21763)

### 5. [P1] 工具超过 ~128 个时返回 400 错误 (#24246)
**作者**：gundermanc | 3 条评论 | 👍 0  
当可用工具超过约 128 个时，Gemini CLI 返回 400 错误崩溃。代理需要更智能的工具作用域管理来优雅地处理大型工具生态。  
🔗 [议题 #24246](https://github.com/google-gemini/gemini-cli/issues/24246)

### 6. [P1] 最终摘要期间 Output Hook 崩溃 (#22186)
**作者**：businesscasual98 | 3 条评论 | 👍 0  
`get-shit-done` 的 output hook 在最终摘要打印期间崩溃，损坏用户输出。这是高曝光功能中一个可复现的崩溃。  
🔗 [议题 #22186](https://github.com/google-gemini/gemini-cli/issues/22186)

### 7. [P2] 更可配置的数字路由 (#21805)
**作者**：rnett | 16 条评论 | 👍 0  
用户请求对数字路由阈值进行细粒度控制，允许分层模型选择（例如，简单任务用本地 Gemma、<80 分用 Flash、>80 分用 Pro）。这是参与度最高的议题，表明对成本/性能优化的强烈需求。  
🔗 [议题 #21805](https://github.com/google-gemini/gemini-cli/issues/21805)

### 8. [P2] Gemini 不够频繁使用技能/子代理 (#21968)
**作者**：rnett | 7 条评论 | 👍 0  
模型很少自主调用自定义技能或子代理，即使在明显相关的情况下也是如此。用户必须显式提示委派，降低了自动化效果。  
🔗 [议题 #21968](https://github.com/google-gemini/gemini-cli/issues/21968)

### 9. [P2] 模型在随机位置创建临时脚本 (#23571)
**作者**：galdawave | 4 条评论 | 👍 0  
当 shell 执行受限后，模型在任意目录生成多个编辑脚本，造成清理负担和工作空间污染。  
🔗 [议题 #23571](https://github.com/google-gemini/gemini-cli/issues/23571)

### 10. [P2] 代理应劝阻破坏性行为 (#22672)
**作者**：abhipatel12 | 4 条评论 | 👍 1  
代理偶尔使用不安全的命令如 `git reset --force`，而存在更安全的替代方案时可能未能充分尊重资源修改警告。  
🔗 [议题 #22672](https://github.com/google-gemini/gemini-cli/issues/22672)

---

## 关键 PR 进展

### 1. 功能：可配置的数字路由 (#30777) — OPEN
**作者**：HLenu | 优先级 P2，规模 L  
引入 `modelConfigs.numericalRouting`，使用户能够将复杂度分数路由到特定模型（例如，简单任务用 Flash Lite，复杂任务用 Pro）。这直接回应了议题 #21805，代表了重要的可扩展性增强。  
🔗 [PR #30777](https://github.com/google-gemini/gemini-cli/pull/30777)

### 2. 安全：阻止 .env 中的 GIT_* 环境变量 (#30773) — CLOSED
**作者**：Gaurav06Poddar | 规模 M  
阻止了 15+ 个影响执行的 GIT_* 环境变量（GIT_SSH、GIT_ASKPASS、GIT_EDITOR 等）在项目 .env 文件和 `getSafeGitEnv()` 中的使用，防止潜在凭证注入攻击。  
🔗 [PR #30773](https://github.com/google-gemini/gemini-cli/pull/30773)

### 3. 安全：验证 base64 选项和路径 (#30738) — OPEN
**作者**：jvargassanchez-dot | 优先级 P1，规模 XL  
在 `isSafeToCallWithExec` 和 `isDangerousCommand` 中实现了严格的 GNU/BSD/macOS `base64` 参数验证，防止通过 URL 解码路径进行路径遍历。  
🔗 [PR #30738](https://github.com/google-gemini/gemini-cli/pull/30738)

### 4. Shell 解析与 Bash 对齐 (#30748) — OPEN
**作者**：luisfelipe-alt | 规模 XL  
使用 `tree-sitter-bash` 将 shell 注释和行续解析与 bash 词边界对齐，正确处理换页、垂直制表符、回车和数组上下文。  
🔗 [PR #30748](https://github.com/google-gemini/gemini-cli/pull/30748)

### 5. MCP 发现超时限制为 30 秒 (#30775) — CLOSED
**作者**：Gaurav06Poddar | 规模 M  
添加了 `MCP_DISCOVERY_TIMEOUT_MSEC`（30,000ms）以防止 MCP 工具/提示发现时无限挂起，替代了之前 10 分钟的默认值。  
🔗 [PR #30775](https://github.com/google-gemini/gemini-cli/pull/30775)

### 6. 修复：在 read_file 中不阻塞 FIFO (#30754) — OPEN
**作者**：ThanhNguyxn07 | 规模 M  
非常规文件（FIFO、socket）现在立即返回错误，安全读取使用 `O_NONBLOCK` 以防止 libuv 线程池阻塞。  
🔗 [PR #30754](https://github.com/google-gemini/gemini-cli/pull/30754)

### 7. 保留 gemini-3-pro-preview 模型选择 (#30774) — CLOSED
**作者**：Gaurav06Poddar | 规模 S  
修复了 `resolveModel()` 不再静默将显式的 `gemini-3-pro-preview` 请求重写为 `auto-gemini-3`，尊重用户意图。  
🔗 [PR #30774](https://github.com/google-gemini/gemini-cli/pull/30774)

### 8. 将 GOOGLE_GENAI_API_VERSION 转发到沙箱 (#30780) — CLOSED
**作者**：Gaurav06Poddar | 规模 S  
确保 `GOOGLE_GENAI_API_VERSION` 被转发到 Docker/Podman 和 LXC 沙箱容器，与现有的 `GOOGLE_GENAI_USE_VERTEXAI` 和 `GOOGLE_GENAI_USE_GCA` 转发保持一致。  
🔗 [PR #30780](https://github.com/google-gemini/gemini-cli/pull/30780)

### 9. /patch release 前强制执行行动者授权 (#30779) — OPEN
**作者**：tang-ontheway | 规模 M  
在分派 patch release 工作流之前添加了 fail-closed 行动者授权检查，防止未经授权的工作流触发。  
🔗 [PR #30779](https://github.com/google-gemini/gemini-cli/pull/30779)

### 10. 抑制消失子目录的 ENOENT 警告 (#30772) — OPEN
**作者**：Gaurav06Poddar | 优先级 P1，规模 M  
消除了工作空间扫描期间临时子目录（如 `.gemini/projects.json.lock`）消失时的误报警告。  
🔗 [PR #30772](https://github.com/google-gemini/gemini-cli/pull/30772)

---

## 功能需求趋势

对 50 个开放议题的分析揭示了这些主导性功能方向：

| 主题 | 频率 | 关键议题 |
|-------|-----------|------------|
| **高级路由与模型选择** | 高 | 可配置数字路由、分层模型分配、模型特定优化 |
| **子代理可靠性** | 高 | MAX_TURNS 恢复、自主技能调用、bug 报告中的子代理上下文 |
| **浏览器代理成熟度** | 中 | Wayland 支持、会话接管、settings.json 覆盖、锁恢复 |
| **AST 感知工具** | 中 | 基于 AST 的文件读取、语法感知搜索、精准代码发现 |
| **Shell 沙箱化** | 中 | 零依赖 OS 沙箱、bash 亲和力利用、破坏性命令警告 |
| **工具作用域智能化** | 中 | 动态工具限制、>128 工具处理、作用域感知工具选择 |

---

## 开发者痛点

1. **代理挂起与无限阻塞**：通用代理和浏览器子代理经常挂起，迫使开发者取消并重启。MCP 发现和 FIFO 读取也表现出阻塞行为。

2. **子代理可观测性缺口**：Bug 报告、聊天分享和日志缺少子代理上下文，使得多代理工作流的调试极其困难。

3. **路由不灵活**：当前数字路由使用单一阈值。开发者希望细粒度、任务感知的跨多层模型选择，以优化成本/质量权衡。

4. **浏览器代理忽略设置**：浏览器代理不理会 `settings.json` 覆盖（例如 `maxTurns`），迫使开发者修改代码或接受默认行为。

5. **Shell 解析不兼容**：Bash 特定结构（在某些标记后的注释、行续、数组上下文）导致错误的命令分类，引发误报安全提示或漏掉危险命令。

6. **工作空间污染**：受限 shell 执行后模型在随机目录创建临时脚本，给清洁提交带来清理负担。

---

*生成时间：2026-12-12 | 数据来源：github.com/google-gemini/gemini-cli*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate the content while preserving the markdown structure
2. Keep URLs, code, numbers, dates, issue references as-is
3. Keep project names, repository slugs, version tags, file paths in original form
4. Use natural technical Chinese register

Let me translate this carefully, section by section.

The report is a GitHub Copilot CLI community digest with:
- 6 sections with numbered headings
- Tables (though I don't see actual tables in this one, just bullet points)
- Lists with bullet points and numbered items
- Blockquotes
- Bold/italic text
- Horizontal rules
- Emoji

Let me translate each section:

**Title and date line:**
GitHub Copilot CLI Community Digest
日期: 2026-12-12
仓库: github.com/github/copilot-cli

**Section 1: Today's Highlights**
Focus on the main updates and themes for the day.

**Section 2: Releases**
Technical changelog style, keep version numbers and specific fixes.

**Section 3: Hot Issues**
Important issues with labels, comments, reactions.

**Section 4: Key PR Progress**
Pull request updates and merges.

**Section 5: Feature Request Trends**
Community feature requests.

**Section 6: Developer Pain Points**
Common frustrations.

Let me write this out in proper Simplified Chinese technical writing style.
</think>


# GitHub Copilot CLI 社区动态

**日期:** 2026-12-12  
**仓库:** github.com/github/copilot-cli

---

## 1. 今日要闻

v1.0.126 补丁系列为企业管理场景带来了关键修复，解决了沙盒安全加固和托管策略刷新竞态条件问题——后者曾导致排队中的对话轮次停滞。v1.0.126-1 中的身份验证改进现可为 MCP 服务器连接失败提供更清晰的服务端错误解释，并消除了设备唤醒后的网络延迟。过去 24 小时内共有 26 个 issue 更新，社区围绕企业身份验证和会话管理问题展开了热烈讨论。

---

## 2. 版本更新

### v1.0.126-2 (2026-12-12)
**修复:**
- 修复了当托管设置刷新在策略加载前失败时，`--yolo` 已禁用状态下自动工具审批被意外禁用的问题
- 修复了重放包含长参数名的工具搜索时对话压缩失败的问题
- 修复了粘贴文件路径后立即按退格键会变成 `@` 符号的问题

### v1.0.126-1 (2026-12-12)
**修复:**
- 通过 `/mcp add` 添加远程 MCP 服务器时，现显示连接失败的服务端解释信息
- 减少了设备从睡眠或短暂断网恢复后下一条提示的延迟
- 从大型市场安装或更新插件不再失败

### v1.0.126-0 (2026-12-12)
**改进:**
- 沙盒错误信息现在会说明如何从不包含或空变量的被拒绝路径中恢复，编辑被拒绝路径时 `/sandbox` 会显示如何将字面量 `$` 转义为 `$$`
- 沙盒化 shell 现已在所有平台上始终隔离 `GH_CONFIG_DIR`（修复了 Windows 沙盒环境下 `gh --version` 无法运行的问题）

### v1.0.125 (2026-12-11)
- ACP 客户端现可在活跃轮次中向 Copilot 发送后续消息，无需取消或重启
- 在 macOS 上，沙盒设置允许按前缀允许 Mach 服务查找，并允许按名称或前缀注册全局 Mach 服务
- 在 `/config mcp` 的 Connector 上按 `i` 可查看详细的连接信息

---

## 3. 热门 Issue

### 🔴 严重 / 高优先级

**1. [Microsoft Entra 登录窗口在 macOS 上忽略键盘输入](https://github.com/github/copilot-cli/issues/5611)**  
`[area:authentication]` | 15 条评论 | 3 👍  
在 `/login` 中选择"您的组织 (Microsoft Entra)"后会打开微软的"登录"窗口，用户无法输入或粘贴文字。这完全阻断了受影响 macOS 用户的 企业身份验证流程。社区反馈表明此问题可在多个环境中复现。

**2. [Ubuntu keychain 支持已损坏](https://github.com/github/copilot-cli/issues/2165)**  
`[area:platform-linux, area:authentication]` | 9 条评论 | 24 👍  
Keychain 故障排除文档不正确，且在 Ubuntu 上回退到 `secret-tool` 的机制不可靠。用户反映这会导致 Linux 系统上的身份验证完全失败。

**3. [自动审批在大约 1 小时后停止工作](https://github.com/github/copilot-cli/issues/4764)**  
`[area:permissions]` | 8 条评论 | 1 👍  
在辅助权限模式下，自动审批在大约一小时后会变得无响应，需要启动新会话才能恢复功能。这严重影响了长时间运行的开发工作流。

**4. [ManagedSettings 刷新与借用的子智能体会话产生竞态](https://github.com/github/copilot-cli/issues/5750)**  
`[area:agents, area:enterprise, area:mcp]` | 3 条评论  
在使用派生的子智能体（`task`）的长时间交互式会话中，定期后台托管设置刷新将"已取代"(Superseded) 状态视为失败，并永久锁定 `policy_failed: true`，导致企业策略执行失效。

**5. [tgrep 在 Windows 上每分钟生成/退出约 30 个进程](https://github.com/github/copilot-cli/issues/5734)**  
`[area:platform-windows, area:tools]` | 2 条评论  
在 Windows 上，`CreateProcessW` 竞争 OS 推送锁，导致每次进程创建阻塞 3-5 秒（启用 tgrep 时）。多个并发会话会导致严重的性能下降。

### 🟡 值得关注的 Issue

**6. [在临时目录的项目下存储会话状态](https://github.com/github/copilot-cli/issues/3021)**  
`[area:sessions, area:configuration]` | 2 条评论  
会话状态存储在 `~/.copilot/` 下，这在 Docker 容器、devcontainer 和 CI runner 中会丢失。导致容器关闭后 `/session restore` 永久不可用，限制了 CLI 在容器化环境中的实用性。

**7. [BYOK 专用使用量仍会消耗高级请求/AI Credits 余额](https://github.com/github/copilot-cli/issues/5741)**  
`[area:models]` | 1 条评论  
当仅使用 BYOK/自定义提供商模型（Azure AI Foundry）时，账户的高级请求余额仍会随时间减少，尽管本地使用记录显示这些请求未被计费。

**8. [在 --host-environment 和 --server 模式下忽略自定义模型提供商](https://github.com/github/copilot-cli/issues/5371)**  
`[area:non-interactive, area:models]` | 1 条评论  
通过 `COPILOT_PROVIDERS_CONFIG` 或 `COPILOT_PROVIDER_*` 环境变量配置的自定义 BYOK 模型提供商在交互式 TUI 和 `-p` 提示模式下有效，但在无头执行模式中被忽略。

**9. [在 Copilot CLI 中加载 GitHub 组织自定义指令](https://github.com/github/copilot-cli/issues/5745)**  
`[area:enterprise, area:context-memory]` | 5 👍  
功能请求：与 IDE 客户端保持一致。GitHub 组织自定义指令（组织 Settings → Copilot → Custom instructions）未被 CLI 加载，导致 Copilot 产品间行为不一致。

**10. [LSP 工具对 grep/查看/编辑工作流支持过于有限](https://github.com/github/copilot-cli/issues/5746)**  
`[area:tools]` | 0 条评论  
LSP 工具仅暴露了语言服务器功能的一小部分，仅返回起始行而缺少符号范围、代码操作或诊断信息。这迫使开发者回退到传统的 grep 和文件读取方式。

---

## 4. 重要 PR 进展

### 待合并的 Pull Request

**1. [fix(install): 安装失败时保留现有二进制文件](https://github.com/github/copilot-cli/pull/5684)**  
`[fix/installation]`  
当前中断或失败的归档提取会在原地覆盖 `$PREFIX/bin/copilot`，将一个可用的安装替换为不完整的可执行文件。修复方案在目标文件系统的临时目录中暂存替换文件，验证其为非空常规文件并设置可执行权限后再进行原子替换。

### 最近已合并（从已关闭 issue 中可知）

**2. [MCP OAuth 令牌现在可可靠地复用](https://github.com/github/copilot-cli/issues/4695)** ✅  
修复了导致重复缓存键条目的 bug，该 bug 强制对使用 OAuth 的 HTTP 类型 MCP 服务器（PKCE，公共客户端）重复认证。令牌现在可在会话间正确复用。

**3. [Extension SDK 重连不再释放会话钩子处理器](https://github.com/github/copilot-cli/issues/4590)** ✅  
解决了多个扩展导致会话钩子处理器被错误释放的问题，消除了"Hook processor is not configured for session id"错误。

**4. [内置 Slack MCP 集成不再请求完整的超集权限](https://github.com/github/copilot-cli/issues/4935)** ✅  
OAuth 同意 URL 现仅请求实际使用的只读工具所需的作用域，而非包含写入作用域的完整超集。

**5. [Figma 令牌交换现可成功完成](https://github.com/github/copilot-cli/issues/4923)** ✅  
在 `-32601`/`server/discover` 致命失败 bug 修复后，Figma 远程 MCP 服务器现可成功完成 OAuth 流程。

**6. [托管策略刷新在未配置策略时优雅失败](https://github.com/github/copilot-cli/issues/5744)** ✅  
修复了空策略应用在未配置托管策略时（服务器返回 404）导致排队中的对话轮次保持暂停的问题。

**7. [周期性 /every 调度现可在 macOS 上可靠触发](https://github.com/github/copilot-cli/issues/5665)** ✅  
工作日调度现在可在后续日期正确分发，而不仅限于创建后的第一天。

**8. [重复的托管策略应用失败已解决](https://github.com/github/copilot-cli/issues/5752)** ✅  
修复了在未配置托管策略时策略应用中反复出现"已取代"/"失败"错误的问题。

---

## 5. 功能请求趋势

基于 issue 分析，社区正在请求：

### 企业与身份验证
- **多会话 Entra 令牌复用**: 确保 Entra broker MCP 登录在会话间复用（#5743）
- **组织自定义指令一致性**: 在 CLI 中加载 GitHub 组织 Copilot 设置以匹配 IDE 行为（#5745）
- **BYOK 计费透明度**: 使用自定义模型提供商时阻止高级余额减少（#5741）

### 会话与工作流管理
- **会话状态可移植性**: 在临时环境（Docker、CI、devcontainer）的 `.copilot/` 下存储状态（#3021）
- **消息书签**: 允许在长时间会话中书签提示/回复以快速导航（#5748）
- **移动端文件附件**: 从 GitHub Mobile 驱动 CLI 时启用文件/图片附件（#5117）

### 工具与开发者体验
- **增强 LSP 集成**: 在 LSP 工具中添加符号范围、代码操作和诊断（#5746）
- **模型选择可见性**: 在 Copilot Fusion 的 Critique 模式轮次中显示模型通知（#5749）
- **共享内存控制**: 暴露 MXC 的 `customPosixShm` 选项以控制沙盒环境（#5739）

### 上下文与记忆
- **提示缓存优化**: 修复 `/compact` 使用相同的 system_prompt 和 tool_choice 以复用缓存（#5751）
- **Windows 上的推理时间线**: 在交互式时间线中显示记录的推理摘要（#5742）

---

## 6. 开发者痛点

### 🔴 反复出现的严重问题

1. **Linux/macOS 上的身份验证失败** — Ubuntu keychain 支持和 Microsoft Entra 登录问题阻碍企业用户登录，这是最严重的阻塞性问题。

2. **托管策略刷新不稳定** — 企业用户遇到策略刷新"已取代"状态被视为失败的竞态条件，永久锁定 `policy_failed: true` 并暂停排队中的对话轮次。

3. **Windows 上进程生成性能问题** — 启用 tgrep 时，Windows 用户每分钟看到 30 次进程生成/退出，每次阻塞 3-5 秒，严重影响可用性。

### 🟡 高频痛点

4. **会话状态易失性** — Docker、CI 和 devcontainer 用户无法在容器关闭后恢复会话，因为状态存储在 `~/.copilot/` 中。

5. **MCP OAuth 令牌复用问题** — 虽然部分修复，Entra broker MCP 登录令牌仍无法在会话间复用，强制重复认证。

6. **自定义模型提供商限制** — BYOK/自定义提供商配置在无头执行模式（`--host-environment`、`--server`）中被忽略，限制了 CI/CD 集成。

7. **沙盒复杂性** — 用户在变量转义（`$$` 表示字面量 `$`）和理解被拒绝路径恢复机制方面存在困难。

8. **误报安全拦截** — HTTP 422 网络安全检测反复中断合法编码，且触发原因不明。

9. **插件/技能发现缺口** — 外部插件 MCP 服务器加载成功，但声明的技能未出现在 `/skills` 中，造成部分功能可用。

10. **调度可靠性问题** — `/every` 命令的周期性任务尽管会话活跃、系统唤醒，仍会错过触发时间。

---

*本动态基于 github.com/github/copilot-cli 2026-12-12 数据生成*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping Markdown structure
2. Keep URLs, code spans, numbers, dates, issue references (#xxxxx) verbatim
3. Keep project names, repository slugs, usernames, version tags, file paths as-is
4. Use natural technical Chinese - not literal word-for-word
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

Title: OpenCode Community Digest — 2026-12-12

Section 1: Today's Highlights
- The OpenCode project sees significant cross-platform activity with a new Rust-based native terminal client entering preview (v0.1.0-preview.6), while the team addresses critical Windows usability issues including persistent console window flashing during process spawning. Community-driven bug fixes are progressing rapidly, with 50 PRs merged or under review in the last 24 hours, spanning desktop, TUI, and core functionality improvements.

Section 2: Releases
2.1 process-daemon v0.6.1
2.2 opencode-native v0.1.0-preview.6

Section 3: Hot Issues - table
Section 4: Key PR Progress - table
Section 5: Feature Request Trends
Section 6: Developer Pain Points

Let me work through this carefully with proper technical Chinese.
</think>


# OpenCode 社区速报 — 2026-12-12

---

## 1. 今日要闻

OpenCode 项目跨平台工作取得重大进展，**全新 Rust 原生终端客户端** 进入预览阶段（v0.1.0-preview.6），同时团队正在修复关键的 Windows 可用性问题，包括进程派生时的控制台窗口持续闪烁。过去 24 小时内共有 50 个 PR 合并或进入审核阶段，涵盖桌面端、TUI 和核心功能改进。

---

## 2. 版本发布

### 2.1 `process-daemon` v0.6.1
**包**: `@opencode/pty@0.6.1` | [发布详情](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1)

进程守护组件的协议小幅更新（protocol 9），与 v0.6.x 版本主线保持兼容。

### 2.2 `opencode-native` v0.1.0-preview.6
**仓库**: [packages/cli-rs](https://github.com/anomalyco/opencode/tree/main/packages/cli-rs) | [发布详情](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.6)

Rust 驱动的终端客户端首次重要预览版本。原生二进制文件提供与 JavaScript 版相同的 TUI 功能，同时将 OpenCode 服务端直接打包在内。当前已在 **Linux x64** 上验证通过；macOS、Windows 及 Linux ARM64 构建版本可用，但标记为实验性。

---

## 3. 热门 Issue

| # | Issue | 摘要 | 评论数 | 👍 |
|---|-------|---------|----------|-----|
| **1** | [#52266](https://github.com/anomalyco/opencode/issues/52266) | **Windows：派生的控制台进程闪黑窗口** — Git.exe 触发约 1 次/秒的闪烁，原因是缺少 `CREATE_NO_WINDOW` 标志。这是两个历史 Issue 的重新提交，可追溯至数年前。 | 28 | 15 |
| **2** | [#28030](https://github.com/anomalyco/opencode/issues/28030) | **Desktop：无法删除项目** — 用户可以在 OpenCode Desktop 应用中创建和列出项目，但无法删除。 | 24 | 29 |
| **3** | [#36347](https://github.com/anomalyco/opencode/issues/36347) | **V2：权限提示在服务端重启后丢失** — 待处理的权限请求和表单是进程本地的；重启会销毁挂起的continuation，没有恢复路径。 | 12 | 2 |
| **4** | [#59664](https://github.com/anomalyco/opencode/issues/59664) | **TUI："已复制到剪贴板" toast 在未复制任何内容时仍会显示** — OSC52 失败被当作成功处理，在不支持剪贴板的终端（如 GNOME Terminal）中误导用户。 | 10 | 1 |
| **5** | [#58354](https://github.com/anomalyco/opencode/issues/58354) | **Server：shell 工具输出中的 NUL 字节导致会话崩溃** — Venice AI 及可能其他提供商拒绝包含 NUL 字节的请求（400 错误），导致会话不可用。 | 8 | 0 |
| **6** | [#47505](https://github.com/anomalyco/opencode/issues/47505) | **Windows：全局技能更新会终止共享服务** — 从独立进程更新 CLI 管理的全局技能时，非预期地终止了活跃的 V2 共享服务会话。 | 7 | 0 |
| **7** | [#69999](https://github.com/anomalyco/opencode/issues/69999) | **PWA 终端持续断开连接** — Web 端终端会话在活动后约 5 分钟内断开（如运行 `npm run watch`）。 | 5 | 0 |
| **8** | [#55678](https://github.com/anomalyco/opencode/issues/55678) | **Desktop：工具中断后权限弹窗卡住** — 中断的工具调用导致权限弹窗被钉住，阻塞了 composer，Den/Allow 点击后返回 404。 | 4 | 0 |
| **9** | [#70071](https://github.com/anomalyco/opencode/issues/70071) | **TUI：按 Esc 键会回退/删除输入而非中断** — 在发送 prompt 后短时间按 Escape 会触发 `session.revert` 而非中断当前轮次；消息被永久删除。 | 4 | 0 |
| **10** | [#64367](https://github.com/anomalyco/opencode/issues/64367) | **TUI：需要转录稿大纲以跳转到消息起始位置** — 长会话变得难以管理；PageUp/PageDown 导航需要扫描大量输出来定位特定轮次。 | 4 | 0 |

### 为什么这些值得关注

**跨平台可靠性** 在本周期占主导（#52266、#47505、#69999），Windows 特定的派生和服务生命周期 bug 引发用户明显不满。**权限和中断处理**（#36347、#55678、#70071）代表 V2 架构中进程本地状态在中断后无法保留的系统性缺陷。#28030 的高互动（29 👍）表明用户对基本桌面项目生命周期管理有强烈需求。

---

## 4. 重点 PR 进展

| # | PR | 作者 | 摘要 | 状态 |
|---|-----|--------|---------|--------|
| **1** | [#70381](https://github.com/anomalyco/opencode/pull/70381) | gandb | **将中断的权限请求公告为已拒绝** — 通过在工具执行通过 Esc、abort 或取消步骤中断时正确拒绝权限断言来修复 #55678。 | OPEN |
| **2** | [#70251](https://github.com/anomalyco/opencode/pull/70251) | jerome-benoit | **修复 Nix 包构建和运行** — 解决 desktop、CLI 和 TUI Nix 派生三年来的打包失败问题。 | OPEN |
| **3** | [#70379](https://github.com/anomalyco/opencode/pull/70379) | simonklee | **原生客户端配置重载失败时保留最后有效的配置** — 将 #70336 移植到 cli-rs；通过保留之前的有效状态防止无效编辑导致配置损坏。 | OPEN |
| **4** | [#70377](https://github.com/anomalyco/opencode/pull/70377) | heimoshuiyu | **添加 Console API 协议和媒体指南** — 仅文档：新增用户指南，包含 Responses WebSocket、图像生成和视频 API。 | CLOSED |
| **5** | [#65291](https://github.com/anomalyco/opencode/pull/65291) | archit15singh | **限制代码模式工具调用追踪数量** — 将追踪限制在最近 128 次嵌套调用加一次先前错误；防止长代码模式会话中内存无限增长。 | OPEN |
| **6** | [#70378](https://github.com/anomalyco/opencode/pull/70378) | ItsMaruma | **在 TUI 数据测试中持有重连事件流** — 通过防止事件流观察中的竞态条件修复 flaky 的重连测试（#70321）。 | OPEN |
| **7** | [#70375](https://github.com/anomalyco/opencode/pull/70375) | daierenao | **取消对浏览器截图的编辑权限门控** — `browser.screenshot` 是只读操作但曾要求编辑授权；现修正为正确作为捕获操作处理。 | OPEN |
| **8** | [#68945](https://github.com/anomalyco/opencode/pull/68945) | christianschmidt | **补全缺失的德语字符串** — 新增 240 个应用字符串和 18 个 UI 字符串，完成 #64205 之后新增功能的德语本地化。 | OPEN |
| **9** | [#69613](https://github.com/anomalyco/opencode/pull/69613) | dzzchao | **在相邻中文字符前渲染粗体** — 修复 `**粗体**后面接文字` 在粗体紧跟非拉丁字符时将星号显示为原文的问题。 | OPEN |
| **10** | [#69027](https://github.com/anomalyco/opencode/pull/69027) | unamedkr | **以 UTF-8 BOM 格式写入新的 PowerShell 脚本** — Windows PowerShell 5.1 要求非 ASCII 脚本携带 BOM；现使包含特殊字符的 agent 生成的 `.ps1` 文件包含 BOM。 | OPEN |

### 值得关注的趋势

**权限和中断处理** 是最活跃的修复领域（#70381 修复 #55678）。**打包和分发** 持续改进（#70251 修复 Nix）。**国际化** 工作正在进行中（#68945 完成德语翻译）。**内存和资源管理** 修复针对追踪的无限增长（#65291）。

---

## 5. 功能需求趋势

基于 Issue 和 PR 分析，社区正在请求：

### 桌面端体验
- **项目生命周期管理** — 删除项目，而非仅创建/列出（#28030，29 👍）
- **时间线滚动控制** — 流式输出时停止自动跟随的选项（#64578）
- **转录稿导航** — 长会话的大纲/跳转功能（#64367）

### 可靠性和安全性
- **步数/时间/成本限制** — 会话和子代理的默认限制，防止费用失控（#64733）
- **共享重试协调** — 跨并发会话的每个提供商断路器（#55075）
- **持久化权限** — 服务端重启后保留权限请求（#36347）

### 跨平台一致性
- **Windows 进程派生** — 正确的 `CREATE_NO_WINDOW` 标志（#52266）
- **剪贴板行为** — OSC52 剪贴板复制失败时提供准确反馈（#59664）
- **PowerShell 兼容性** — 非 ASCII 脚本的 UTF-8 BOM（#69027）

### 插件和提供商生态
- **自定义提供商文档** — 明确 API 密钥和设置（#60544）
- **模型头信息保留** — 外部 `ctx.model.transform` 头信息与规范模型一起保留（#70307）

---

## 6. 开发者痛点

### 高频困扰

1. **Windows 控制台窗口闪烁**（#52266） — 持续多年，Git 操作时约 1 次/秒。`CREATE_NO_WINDOW` 标志是已知的 Windows API 模式；这是派生处理中长期存在的缺陷。

2. **间歇性测试失败** — 今天多个 Issue 凸显了 Windows 和 Linux 上的 flaky 测试（#70321、#70318、#70327、#70320、#70315），导致 CI 不稳定。UI 更新和测试断言之间的竞态条件普遍存在。

3. **权限弹窗阻塞**（#55678、#36347） — 中断的工具调用使 UI 处于不一致状态。V2 权限请求的进程本地设计造成对中断的系统性脆弱性。

4. **插件重建时机**（#69988） — 本地插件开发工作流在插件重建触发实例重载、提供商重新发布前会导致模型不可用错误。

5. **内存/资源限制**（#64733、#65291） — 真实使用场景报告称会话运行 2–3.5 小时产生约 35 美元的子代理费用且无自动终止。代码模式追踪也会无限增长。

6. **NUL 字节处理**（#58354） — Shell 工具输出中的 NUL 字节导致某些提供商的会话崩溃。工具输出和提供商请求之间不存在清理层。

7. **配置重载失败**（#70379） — 原生 TUI 配置监视增量应用编辑；单个错误编辑会损坏状态，除非保留先前有效配置。

---

*本速报基于 [anomalyco/opencode](https://github.com/anomalyco/opencode) 的 GitHub 数据生成 | 2026-12-12*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the English text to Chinese
2. Preserve all Markdown structure exactly
3. Keep all URLs, version tags, issue numbers, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me carefully translate each section:

**Title**: Pi 社区周报 — 2026-12-12

**Today's Highlights section**: Translate naturally

**Releases section**: Keep version numbers and technical terms

**Hot Issues section**: Translate descriptions and comments

**Key PR Progress section**: Translate titles and impacts

**Hot Discussions section**: Translate summaries

**Feature Request Trends section**: Translate themes and descriptions

**Developer Pain Points section**: Translate descriptions

Let me go through each section carefully:

---

# Pi 社区周报 — 2026-12-12

---

## 今日要点

v1.10.0 版本随 GPT-6.3 Astra 一同发布，支持 OpenAI 提供商及 llama.cpp 推理等级。社区对全屏 Radius 启动广告的反响持续升温，issue #13002 已获得 53 个 👍。多个高影响力 bug 修复已合并——包括将 13 分钟的测试套件缩减至约 2 分钟，以及针对延迟注册工具的 prompt 缓存保持修复。

---

## 版本发布

| 版本 | 关键变更 |
|---------|-------------|
| **v1.10.0** | **GPT-6.3 Astra** 现已在 `openai` 和 `openai-codex` 提供商上可用。**llama.cpp 推理等级**现在从 chat template effort 值解析。详见[提供商文档](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md)。 |

---

## 热门 issue

| # | 标题 | 重要性 | 社区反馈 |
|---|-------|----------------|-----------------|
| [#13002](https://github.com/earendil-works/pi/issues/13002) | Pi 作为极简编程代理框架不应在启动时显示广告 | 全屏 Radius 启动广告违反了"极简框架"的理念；53 个 👍 使其成为反应最多的 issue。 | 🔥 高影响力用户体验投诉 |
| [#3200](https://github.com/earendil-works/pi/issues/3200) | 支持 prompt 命令中的视频/音频内容 | 通过 RPC 实现多模态工作流支持（Gemma 4、GPT-4o）；17 条评论表明强烈需求。 | 🚀 功能缺失阻碍工作流 |
| [#12965](https://github.com/earendil-works/pi/issues/12965) | **[P0]** google-ai-ultra: 46% 的 prompt 缓存未命中率 | 单账户会话频繁出现 0% 缓存命中率；影响成本和延迟。 | ⚠️ 关键性能回退 |
| [#12547](https://github.com/earendil-works/pi/issues/12547) | **[P0]** /reload 重排工具列表，破坏 prompt 缓存 | Anthropic 缓存在 `/reload` 后因工具顺序变化而未命中；修复 PR #13040 已合并。 | ✅ 已修复，待验证 |
| [#10259](https://github.com/earendil-works/pi/issues/10259) | 公共工具展示 API 或内置单行工具模式 | 扩展需要控制工具行渲染（内置、MCP、代码模式）。 | 💡 生态系统可扩展性差距 |
| [#12770](https://github.com/earendil-works/pi/issues/12770) | 释放共享 ModelRuntime 破坏虚拟模型 | 子代理扩展 ctx 在会话释放后变为过时；阻止多代理模式。 | 🐛 扩展作者痛点 |
| [#13034](https://github.com/earendil-works/pi/issues/13034) | Bedrock: GPT-6.2 Astra/Sol 从 max 到 xhigh 静默降级 | 推理努力值的静默降级；修复仅需一行配置更改。 | ✅ 通过变通方案关闭 |
| [#12996](https://github.com/earendil-works/pi/issues/12996) | qwen-token-plan: "off" 被限制为"low"；3.6/3.7 的推理未设上限 | 用户无法在 Qwen3.8 上禁用推理；PR #13023 修复了目录。 | ✅ 已修复 |
| [#8111](https://github.com/earendil-works/pi/issues/8111) | 代理循环重试长度截断的工具调用但没有界限 | 截断调用的无限重试风险；请求有界的恢复路径。 | 🛠️ 健壮性关注 |
| [#10650](https://github.com/earendil-works/pi/issues/10650) | codemode: 在 allSettled 输出中保留嵌套 Error 消息 | `Promise.allSettled` 错误序列化为 `{}`，丢失可操作信息。 | 🔧 错误处理的 DX 改进 |

---

## 关键 PR 进展

| # | 标题 | 影响 |
|---|-------|--------|
| [#13037](https://github.com/earendil-works/pi/pull/13037) | 更快的测试：13分钟 → 90-130秒 | 大幅改善 CI；Chord 测试现在等待 V8 编译而不是睡眠。 |
| [#13040](https://github.com/earendil-works/pi/pull/13040) | 工具延迟注册时保持转录工具顺序 | 修复 #12547；跨 `/reload` 保留 Anthropic prompt 缓存。 |
| [#12959](https://github.com/earendil-works/pi/pull/12959) | 增量解析流式 Markdown | 重新解析整个消息导致 40%+ 的帧成本；现在改为增量处理。 |
| [#13047](https://github.com/earendil-works/pi/pull/13047) | 将阻止的 npm 更新归因于 min-release-age，而非过时元数据 | 改进扩展更新失败时的错误提示。 |
| [#13042](https://github.com/earendil-works/pi/pull/13042) | 将扩展选择器适配终端高度 | 在受限终端上改善 UI；自动计算可用空间。 |
| [#13033](https://github.com/earendil-works/pi/pull/13033) / [#13028](https://github.com/earendil-works/pi/pull/13028) | @ 完成触发器处理 | 修复 #12758；防止 `@` 出现在工具路径中。 |
| [#13027](https://github.com/earendil-works/pi/pull/13027) | 按真实路径和平台大小写去重路径 | 修复 #13004；Windows AGENTS.md 加载两次的问题。 |
| [#13023](https://github.com/earendil-works/pi/pull/13023) | 允许在 Qwen Token Plan 上关闭推理并仅限制切换推理 | 修复 #12996；仅涉及目录更改。 |
| [#12936](https://github.com/earendil-works/pi/pull/12936) / [#12932](https://github.com/earendil-works/pi/pull/12932) | 在外部账户插件间共享凭证/登录生命周期 | 减少重复；实现一致的 OAuth 处理。 |
| [#13022](https://github.com/earendil-works/pi/pull/13022) | 共享登录并支持通过 HTTPS 管理 MCP OAuth | 整合认证流程；使 Pi 的 HTTPS 来源可用于 MCP OAuth 返回。 |

---

## 热门讨论

### 常规

| # | 标题 | 摘要 |
|---|-------|---------|
| [#12988](https://github.com/earendil-works/pi/discussions/12988) | v1.9.1 反馈：启动时全屏 Radius 优惠 | 37 个 👍。用户反对启动时劫持；理解盈利需求，但希望有非侵入式选项。 |
| [#13025](https://github.com/earendil-works/pi/discussions/13025) | Pi 1.6.1 在 128 GB 和 256 GB 本地层的性能：66 次分级运行 | 在 Strix Halo (128GB) 和 Mac Studio M5 Ultra 上的基准测试；实现了 99.8-99.9% 的前缀重用率。 |

---

## 功能请求趋势

| 主题 | 证据 | 优先级 |
|-------|----------|----------|
| **多模态内容支持** | #3200 (prompt RPC 中的视频/音频) | 高 |
| **工具展示控制** | #10259 (工具行渲染的公共 API) | 中 |
| **上下文窗口选择** | #13010 (UI 中可选的上下文大小) | 中 |
| **OAuth 凭证弹性** | #12931 (MCP OAuth 令牌轮换处理) | 中 |
| **本地模型目录同步** | #13048 (Nix 包缺少 GPT-6.3 Astra) | 低 |

---

## 开发者痛点

| 痛点 | 频率 | 代表性 issue |
|------------|-----------|----------------------|
| **Prompt 缓存不一致** | 反复出现 | #12965 (Google AI)、#12547 (工具重排) |
| **扩展上下文生命周期** | 频繁 | #12770 (共享 ModelRuntime 释放) |
| **Markdown 流式解析性能** | 已报告 | #12959 (重新解析整个消息) |
| **Windows 上的路径去重** | 多处 | #13004 (大小写差异)、#13027 (真实路径) |
| **测试不稳定/CI 速度** | 长期问题 | #13037 (13分钟→2分钟改进) |
| **推理等级配置** | 分散 | #12996 (Qwen)、#13034 (Bedrock) |
| **启动时盈利摩擦** | 增长中 | #13002 (53 个 👍)、#12988 (37 个 👍) |

---

*数据来源：GitHub [earendil-works/pi](https://github.com/earendil-works/pi) 仓库数据 — 2026-12-12*</think>



</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while preserving all formatting and structure exactly. Let me translate this carefully:

1. Keep all markdown structure: headings, tables, lists, blockquotes, etc.
2. Keep URLs, code spans, numbers, dates verbatim
3. Keep project names, repository slugs, usernames, version tags as-is
4. Keep issue/PR references as-is
5. Use natural technical Chinese register

Let me translate section by section:

**Title:**
Qwen Code 社区日报 → Keep as is since it's a proper name with the English name

**Date:** 2026-12-12

**Today's Highlights:**
- Web Shell PR listing improvements → Web Shell PR 列表改进
- Managed Agent gate → Managed Agent gate（保持英文）
- SDK TypeScript v0.1.51
- Desktop v0.29.10
- Git worktree isolation → Git worktree 隔离
- Web Shell performance optimizations
- perceived message latency → 感知消息延迟

**Releases:**
- Bundled CLI → 捆绑 CLI
- Web Shell PR Listing → Web Shell PR 列表
- summary badges → 摘要徽章
- Built from source → 从源码构建

**Hot Issues table:**
Need to translate the "Issue" descriptions and "Why It Matters" column carefully.

**Key PR Progress table:**
Translate PR summaries naturally.

**Feature Request Trends:**
- Session Handover → 会话交接
- Git Worktree Isolation → Git Worktree 隔离
- Cross-daemon Sub-sessions → 跨守护进程子会话
- Voice Integration → 语音集成
- Mobile Usability → 移动端可用性
- Adaptive Tables → 自适应表格
- Daemon Modularity → 守护进程模块化
- Latency Reduction → 延迟降低
- Startup Optimization → 启动优化


- Managed Agent Rollout → Managed Agent 推广
- Settings Consolidation → 设置整合

**Developer Pain Points:**
- CI/CD Reliability → CI/CD 可靠性
- Managed Agent Gate Failures → Managed Agent Gate 失败
- Test Flakiness → 测试不稳定性
- CodeQL Nightly Failures → CodeQL 夜间扫描失败
- Session State Issues → 会话状态问题
- RECOVERY_BLOCKED Stuck Sessions → RECOVERY_BLOCKED 卡顿会话
- Python SDK Shutdown → Python SDK 关闭
- Python SDK Fork Session → Python SDK Fork Session
- Path & Security Handling → 路径与安全处理
- Path Containment → 路径隔离
- Hooks & Context Management → 钩子与上下文管理
- PreToolUse Context Leakage → PreToolUse 上下文泄露
- PermissionRequest Hook → PermissionRequest 钩子
- Runtime Outcome Errors → 运行时结果错误

**Translation Rules:**
- Bold text in Chinese uses 「」or **text**
- Use Chinese punctuation
- Natural technical Chinese register
- Preserve all links and references
</think>


# Qwen Code 社区日报

**日期：** 2026-12-12
**仓库：** [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 1. 今日要闻

v0.29.10 版本带来了 Web Shell 改进，活动中的 PR 优先展示并附带摘要徽章。社区持续解决 CI 稳定性问题，Managed Agent Gate 失败和测试不稳定性相关议题超过 12 个。新增功能包括 Git Worktree 隔离子会话，以及针对感知消息延迟的 Web Shell 性能优化。

---

## 2. 版本发布

### [v0.29.10](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.10)（最新）

**CLI 与 SDK 版本**

- **Web Shell PR 列表：** 活动中的 Pull Request 现优先于已合并/已关闭的显示；摘要徽章中推送最新活动 PR
- **捆绑 CLI：** v0.29.10

### [sdk-typescript-v0.1.51](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.51)

- 捆绑 CLI 版本 **0.29.10**（从同一分支构建）
- 来源：CLI 源码构建

### [desktop-v0.29.10](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.10)

- 桌面应用更新至 v0.29.10
- 包含 Turn plan 声明的 Managed Agent 队列改进

---

## 3. 热门议题

| # | 议题 | 评论数 | 重要性说明 |
|---|-------|----------|----------------|
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | **[开启中]** Main CI failed: Managed Agent gate — no test identified | 692 | 持续性 CI 失败阻塞主分支；引用了多个测试标识符但未确认。严重影响开发效率。 |
| [#18258](https://github.com/QwenLM/qwen-code/issues/18258) | **[已关闭]** HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySql | 256 | MySQL 8.4 故障门限测试失败，存在 28+ 类似案例；影响托管运行时可靠性。 |
| [#14796](https://github.com/QwenLM/qwen-code/issues/14796) | **[开启中]** Main CI failed: Qwen Code CI — no test identified | 40 | macOS + Node 22.x 依赖安装失败；阻塞 macOS CI 流程。 |
| [#15712](https://github.com/QwenLM/qwen-code/issues/15712) | **[已关闭]** E2E Tests: tty-foreground-shell PTY bytes and composer drafts | 34 | 终端 PTY 处理回归，影响交互式 Shell 会话。 |
| [#18408](https://github.com/QwenLM/qwen-code/issues/18408) | **[开启中]** Nightly CodeQL scan did not finish | 17 | 安全扫描未完成；JavaScript CodeQL 腿被取消，导致安全标签页数据过时。 |
| [#13617](https://github.com/QwenLM/qwen-code/issues/13617) | **[开启中]** Session handover command feature request | 12 | 核心功能：跨执行者转移绑定 Session 的所有权。 |
| [#17383](https://github.com/QwenLM/qwen-code/issues/17383) | **[开启中]** Managed Runtime: session stuck in RECOVERY_BLOCKED after create timeout | 6 | broker_provisioning 超时后无用户恢复路径；会话永久阻塞。 |
| [#20115](https://github.com/QwenLM/qwen-code/issues/20115) | **[开启中]** Oversized image drops all images with "model does not support image input" | 4 | 视觉模型处理缺陷：单张超大图片导致整个请求失败。 |
| [#19476](https://github.com/QwenLM/qwen-code/issues/19476) | **[开启中]** Tracking: move qwen serve into its own package | 4 | 架构重构：将 `qwen serve` 从 CLI 包中解耦（197 个模块依赖）。 |
| [#17424](https://github.com/QwenLM/qwen-code/issues/17424) | **[开启中]** Tracker: managed extension and skill assets adoption defects | 4 | 端到端采用缺口：将真实部署接入 Managed Agent Server 时的 wiring 问题。 |

---

## 4. 关键 PR 进展

| # | PR | 作者 | 概要 |
|---|-----|--------|---------|
| [#20124](https://github.com/QwenLM/qwen-code/pull/20124) | **[性能]** Eliminate send-message perceived latency (P0+P1) | wenshao | 通过 Transcript 订阅和尾追加投影消除结构渲染延迟。 |
| [#20138](https://github.com/QwenLM/qwen-code/pull/20138) | **[修复]** Keep catalog annotation limits independent of read buffering | wenshao | 确保 64 KiB 注解限制不受 I/O 调优影响。 |
| [#20130](https://github.com/QwenLM/qwen-code/pull/20130) | **[新功能]** Isolate local sub-sessions in Git worktrees | wenshao | 新增 `isolation: "worktree"` 在调用方工作区内创建独立 Git 检出。 |
| [#20132](https://github.com/QwenLM/qwen-code/pull/20132) | **[新功能]** Show efficiency trends, turn history, execution timeline in Usage & Time | wenshao | 速度/延迟趋势、缓存指标、每分钟分析、Agent 时间线对比。 |
| [#20110](https://github.com/QwenLM/qwen-code/pull/20110) | **[修复]** Isolate commit attribution and Stop hook context usage per session | wenshao | 从进程级单例迁移到每会话运行时状态，用于文件编辑、提交、PR 归属。 |
| [#19974](https://github.com/QwenLM/qwen-code/pull/19974) | **[新功能]** Adaptive table column widths and mobile landscape fullscreen | wenshao | 内容自适应列宽，流式传输期间锁定宽度防止闪烁。 |
| [#19907](https://github.com/QwenLM/qwen-code/pull/19907) | **[性能]** Slim the daemon startup module graph | wenshao | 重写 barrel imports 为直接符号定义，减少启动评估时间。 |
| [#20063](https://github.com/QwenLM/qwen-code/pull/20063) | **[修复]** Allow scheduled task sessions in Split View | yiliang114 | 允许持久化定时任务产生的绑定会话出现在侧边栏和分屏选择器中。 |
| [#20009](https://github.com/QwenLM/qwen-code/pull/20009) | **[修复]** Keep tool validation retry counts across shared-loop batches | qqqys | 追踪模型重复拒绝的工具调用；第 3 次拒绝后向模型发出通知。 |
| [#20083](https://github.com/QwenLM/qwen-code/pull/20083) | **[新功能]** Show recorded autofix PR watch activity and fix outcomes | wenshao | PR Watch 第 3 期：最长 12 个修复事件的可展开时间线，支持 5 种语言本地化。 |

---

## 5. 功能需求趋势

### 会话管理
- **会话交接：** 跨执行者转移绑定 Session 的所有权（[#13617](https://github.com/QwenLM/qwen-code/issues/13617)）
- **Git Worktree 隔离：** 子会话可在独立 Git 检出中编辑（[#20130](https://github.com/QwenLM/qwen-code/pull/20130)）
- **跨守护进程子会话：** 支持跨关联守护进程的 sessionId 跟进（[#20137](https://github.com/QwenLM/qwen-code/issues/20137)）

### Web Shell 增强
- **语音集成：** 项目会话内的上下文 Live Voice（[#20136](https://github.com/QwenLM/qwen-code/issues/20136)）
- **移动端可用性：** 底部抽屉、持久化顶部上下文、草稿继承（[#19843](https://github.com/QwenLM/qwen-code/pull/19843)）
- **自适应表格：** 内容响应式列宽，支持横屏全屏模式（[#19974](https://github.com/QwenLM/qwen-code/pull/19974)）

### 性能与架构
- **守护进程模块化：** 将 `qwen serve` 拆分为独立包（[#19476](https://github.com/QwenLM/qwen-code/issues/19476)）
- **延迟降低：** 消除消息发送的 P0/P1 级感知延迟（[#20124](https://github.com/QwenLM/qwen-code/pull/20124)）
- **启动优化：** 精简守护进程模块图评估（[#19907](https://github.com/QwenLM/qwen-code/pull/19907)）

### 开发者体验
- **Managed Agent 推广：** Action Parking 覆盖阶段 0-5（[#20037](https://github.com/QwenLM/qwen-code/issues/20037)）
- **设置整合：** 合并模型默认值和提供商为统一列表（[#19801](https://github.com/QwenLM/qwen-code/pull/19801)）

---

## 6. 开发者痛点

### CI/CD 可靠性（严重）
- **Managed Agent Gate 失败：** 持续性测试标识符识别失败阻塞主分支（[#14724](https://github.com/QwenLM/qwen-code/issues/14724)，692 条评论）
- **测试不稳定性：** CI Failure Patrol 标记了 8+ 个需要重跑的议题（[#20120](https://github.com/QwenLM/qwen-code/issues/20120)、[#20099](https://github.com/QwenLM/qwen-code/issues/20099)、[#20094](https://github.com/QwenLM/qwen-code/issues/20094) 等）
- **CodeQL 夜间扫描失败：** 安全扫描不完整（[#18408](https://github.com/QwenLM/qwen-code/issues/18408)）

### 会话状态问题
- **RECOVERY_BLOCKED 卡顿会话：** broker_provisioning 超时后无恢复路径（[#17383](https://github.com/QwenLM/qwen-code/issues/17383)）
- **Python SDK 关闭：** 子进程退出后 stdout 未排空（[#17687](https://github.com/QwenLM/qwen-code/issues/17687)）
- **Python SDK Fork Session：** Fork 时忽略显式目标 ID（[#18889](https://github.com/QwenLM/qwen-code/issues/18889)）

### 路径与安全处理
- **路径隔离：** 裸 `startsWith('..')` 转义拼写在代码库中分散（[#19695](https://github.com/QwenLM/qwen-code/issues/19695)）
- **PR Catalog 合并：** 跨仓库同编号 PR 从列表中丢失（[#20098](https://github.com/QwenLM/qwen-code/issues/20098)）

### 钩子与上下文管理
- **PreToolUse 上下文泄露：** 在已取消的 Turn 上仍传递 AdditionalContext（[#20027](https://github.com/QwenLM/qwen-code/issues/20027)）
- **PermissionRequest 钩子：** 替换调用从不释放被替代的那个（[#20025](https://github.com/QwenLM/qwen-code/issues/20025)）
- **运行时结果错误：** Socket 导致错误类型信息丢失（[#20026](https://github.com/QwenLM/qwen-code/issues/20026)）

---

*生成日期：2026-12-12 | 数据来源：github.com/QwenLM/qwen-code*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*