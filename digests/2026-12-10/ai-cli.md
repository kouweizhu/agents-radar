# AI CLI 工具社区动态日报 2026-12-10

> 生成时间: 2026-12-10 10:42 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the technical report into Simplified Chinese. Let me translate it carefully, maintaining the markdown structure and keeping technical terms, URLs, code references, etc. in their original form.

Let me work through this systematically:

1. Title and date
2. Section headers
3. Tables - need to translate content but keep formatting
4. Lists
5. Blockquotes
6. Bold/italic
7. URLs, code, numbers stay as-is
8. Project names, version tags stay as-is

Let me translate:
</think>


# AI CLI 工具生态 — 跨工具对比报告

**日期：** 2026-12-10

---

## 1. 生态概览

AI CLI 工具领域正在进入**后采纳期的成熟阶段**：所有主要厂商都已跨越"最小可用 Agent"的门槛，当前竞争焦点转向可靠性、可扩展性和企业就绪程度。当前最核心的张力来自两种不同理念的分化——Anthropic、Google 和 OpenAI 各自维护着专有的 Agent 协议和云集成层，而 OpenCode、Pi 和 Qwen Code 等偏开源的项目则在探索开放的扩展模型。纵观所有工具，社区发出的信号很明确：**Agent 可靠性、跨平台一致性和生态可扩展性**已经成为基础门槛，而模型原始能力则越来越被视为理所当然。

---

## 2. 活跃度对比

| 工具 | Issue（24h） | PR（24h） | 讨论区（24h） | 发布状态 | 备注 |
|------|-------------|-----------|----------------|----------|------|
| **Claude Code** | ~50 | 4 | N/A | v2.1.341（stable） | Issue 和 PR 通道正常；讨论区数据未在摘要中体现 |
| **OpenAI Codex** | ~50+ | 21 merged | 10 | 7 个 alpha 版本 | 综合活跃度最高；社区论坛活跃 |
| **Gemini CLI** | ~50 | ~43 | N/A | v0.75.0-nightly | 夜间版发布节奏；PR 吞吐量高 |
| **Copilot CLI** | 33 | 0 | N/A | v1.0.125-1（stable） | 24h 内无 PR 合并；仅推进稳定版发布 |
| **OpenCode** | ~20 | ~10 | N/A | v2.5.1 + cli-rs-preview.5 | 活跃的 bugfix 和 Rust TUI 开发 |
| **Pi** | ~15 | ~13 | 0 | v1.9.0（stable） | 讨论区存在但今日零活动 |
| **Qwen Code** | ~50+ | ~10 | N/A | v0.29.8（stable）+ nightly | 内部 PR 活动密集；CI/CD 相关讨论居多 |

**解读：** OpenAI Codex 在社区体量上领先，受益于广泛的消费者和企业用户群。Gemini CLI 和 Qwen Code 的 PR 与 Issue 比例最高，表明内部开发活跃。Copilot CLI 出现零 PR 的情况值得关注。Pi 今日讨论区为零，属于异常值——社区论坛存在但今日静默。

---

## 3. 共同的功能方向

以下需求在**四个及以上工具社区**中出现，表明这是整个生态系统的真实需求，而非个别现象：

| 共同需求 | 涉及工具 | 具体证据 |
|-------------|----------------|----------------|
| **多 Agent / 子 Agent 编排** | Claude Code、Codex、Gemini CLI、Qwen Code | Claude（#111722 远程控制）、Codex（ACP 协议、Fusion 层）、Gemini（#21968 技能调用、#22741 后台 Agent）、Qwen（#17045 事件总线内核迁移） |
| **跨平台 Windows 可靠性** | 全部 7 个工具 | Claude（Cowork 崩溃、EFS 路径）、Codex（TCP 阻塞、DLL 重定位、protoc）、Gemini（Wayland、cmd.exe 引号处理）、Copilot（Entra 认证、沙箱）、OpenCode（Smart App Control、更新签名）、Qwen（ConPTY 色彩处理） |
| **MCP 生态成熟度** | Claude Code、Gemini CLI、Copilot CLI | Claude（#105428 深度链接、插件 LSP 合规）、Gemini（#30478 工具审批绑定、#30475 OAuth 令牌绑定、#30592 DCR 撤销）、Copilot（#5354 ACP Fusion 可见性） |
| **云端 / 远程会话能力** | Claude Code、Codex、Gemini CLI | Claude（#115230 浏览器访问、#106521 SSH/VM）、Codex（#66591 多 Agent 工作室、远程结对）、Gemini（#19873 零依赖沙箱） |
| **企业级身份认证** | Claude Code、Codex、Gemini CLI、Copilot CLI | Claude（customHeadersHelper）、Codex（OAuth 刷新韧性）、Gemini（托管网关速率限制报告）、Copilot（Entra ID 登录、GHE 令牌错误） |
| **会话韧性与持久化** | Claude Code、Gemini CLI、Copilot CLI、Qwen Code | Claude（#61172 会话命名、#111722 重新接入）、Gemini（#22323 MAX_TURNS 恢复）、Copilot（#4805 陈旧锁文件）、Qwen（#19799 有限 detached 保留） |
| **性能：流式与 TUI 响应** | Gemini CLI、Pi、Qwen Code、Copilot CLI | Gemini（#12959 增量 Markdown 词法分析）、Pi（#6665 Intl.Segmenter 阻塞）、Qwen（#18489 O(N²) worktree 冻结）、Copilot（v1.0.125-1 标签页性能） |
| **Token / 上下文优化** | Claude Code、Gemini CLI、Pi | Claude（#22745 AST 感知读取、#19561 体贴式提取）、Gemini（#22747 AST 搜索）、Pi（#10956 缓存预热、#12572 CJK token 估算） |

---

## 4. 差异化分析

| 工具 | 核心差异化 | 目标用户 | 技术路线 |
|------|----------------------|-------------|-------------------|
| **Claude Code** | **Cowork 协作会话**及会话所有权模型；Anthropic "设计即原则" 的 UX 理念 | 偏好引导式、理念鲜明工作流的开发者；需要会话共享能力的企业团队 | 专有 Cowork VM，内置 Plan9 挂载、云端会话 SSH 访问、内置 Skills 注册中心 |
| **OpenAI Codex** | **ACP（Agent 通信协议）** 和 **Copilot Fusion** 层；最广泛的模型阵容；深度 GitHub 集成 | 已深度投入 OpenAI 生态的开发者和企业；GitHub 原生工作流 | ACP 作为开放多 Agent 协议；Fusion 层增强推理能力；app-server 作为一等公民扩展面 |
| **Gemini CLI** | **零依赖沙箱**愿景；每个工具调用的超时配置；AST 感知文件操作路线图 | 需要对工具行为和沙箱边界进行细粒度控制的开发者 | 模型驱动的 bash 亲和性实现沙箱；事件总线内核实现可靠性；Rust TUI（基于 opencode）为跨平台基线 |
| **Copilot CLI** | **深度 GitHub/Microsoft 365 集成**；键盘优先的 TUI；组织级 Entra ID SSO | 已融入 Microsoft/Entra 生态的企业开发者；GitHub Actions 集成 | Microsoft 优先认证（Entra OAuth）；GitHub App 实现仓库级自动化；ACP 兼容性保障 Fusion 可见性 |
| **OpenCode** | **开放扩展模型**，含 `gui-experimental` 插件；跨 OpenAI、Anthropic、Gemini、本地模型的多模型路由 | 想要厂商无关、可插拔 AI 编码环境的开发者 | 插件化扩展架构；多提供商路由；XDG 标准配置；Rust TUI（cli-rs）为未来方向 |
| **Pi** | **持久化对话** 和 **订阅感知上下文**（Google AI Ultra、Claude Max 等）；Prompt 缓存集成 | 需要跨提供商管理多订阅上下文的开发者 | 订阅层级感知的会话管理；带接续概率的缓存预热；XDG 目录支持 |
| **Qwen Code** | **事件驱动内核架构**（1.0 Preview）；RocketMQ 可观测性；激进的性能优化 | 需要可观测性和低延迟流式处理的大规模部署 | 事件总线内核迁移替代命令式循环；OpenTelemetry Phase 2 链路追踪；delta 快照 worktree 保留 |

---

## 5. 社区势能与成熟度

**高势能工具：**

- **OpenAI Codex** — 社区参与度最强（10 个活跃讨论、21 个合并 PR、150+ 条 Issue 评论）。讨论区真正成为了创新中心：多 Agent 编排实验、跨厂商 Agent 技能和基准测试报告在自然生长。社区成熟，信号噪声比健康。
- **Gemini CLI** — PR 吞吐量惊人（数据集内约 43 个 PR），夜间版发布节奏稳健。安全方面发力（SSRF 防护、OAuth 令牌绑定、MCP 审批绑定）表明团队在功能和安全性之间有良好平衡。社区参与度低于 Codex，但内部迭代速度很快。
- **Qwen Code** — 内部开发密集：事件总线内核迁移（#17045）和性能工作（#19834 delta 快照）代表了重大的架构投入。CI/CD 讨论（#14724 上 620 条评论）表明团队正在解决规模化问题。

**中势能工具：**

- **Claude Code** — 稳定、专业的迭代节奏。`customHeadersHelper` 功能和 Cowork 改进体现了对企业需求的刻意优先级排序。社区声音大（#61172 上 37 个 👍），但音量低于 Codex。
- **OpenCode** — 贡献者社区活跃，生产跨平台修复和 Rust TUI 工作。跨平台对等性推进（Windows 更新签名、XDG 目录、ConPTY 处理）表明工具正在走向成熟。
- **Pi** — 专注于缓存预热、压缩和订阅集成的开发。今日零讨论，可能属于单日异常。

**低势能 / 稳定期工具：**

- **Copilot CLI** — 24 小时内零 PR，3 个版本范围较窄（仅 TUI 改进、语音听写、沙箱 OS 规则）。社区以 Issue 驱动为主。认证 bug（#5611 Entra、#5571 GHE）是最急迫的痛点。开发节奏看起来处于维护/慢迭代阶段。

---

## 6. 趋势信号

以下信号代表整个生态系统尚未被任何单一工具完全满足的需求——它们是**行业级机会**：

1. **多 Agent 协调标准** — 7 个工具中有 5 个在独立构建多 Agent 原语。ACP 协议（Codex）和事件总线内核（Qwen Code）代表了同一个问题的两种不同解法。社区层面的 Agent 间通信标准可以解锁跨工具协作。

2. **Windows 作为一等公民平台** — 每个工具都报告了 macOS/Linux 上不存在或轻微的 Windows 特有 bug。具体失败模式各异（EFS 加密、ConPTY 色彩处理、Plan9 挂载可靠性、Smart App Control 拦截、DLL 重定位），但模式是普遍性的。这表明生态圈整体对 Windows 测试基础设施投入不足。

3. **AST 感知操作的 Token 效率** — 三个工具（Claude、Gemini、Pi）独立提出了通过 AST 分析实现精准代码读取、而非全文件上下文注入的诉求。这是一个收敛的功能方向，可以由共享工具实现，而非各工具独立实现。

4. **企业身份认证碎片化** — Entra ID、OAuth 刷新流程、MCP 令牌绑定和自定义网关头部分别代表企业身份认证需求，每个工具都在独立解决。共享的认证抽象（通过 MCP 的 OAuth2 支持或许是路径）可以减少重复工作。

5. **可靠性成为新的前沿** — 整个生态系统赞同数最高的 Issue 是可靠性 bug（会话不可恢复、静默失败、无限重试循环、陈旧锁文件），而非功能缺失。这标志着成熟度拐点：用户已有足够的能力，现在要求的是信任。

6. **Rust 作为迁移目标** — OpenCode（cli-rs）和 Qwen Code 都在投资基于 Rust 的终端客户端。这种收敛表明 Rust TUI 框架（很可能是基于 Ratatui/Iced）正在成为 AI CLI 工具的事实标准，取代 TypeScript/Electron 方案。

7. **订阅层级上下文感知** — Pi 的订阅感知缓存和 Claude 在 statusLine 中的速率限制可见性都指向一个更广泛的需求：工具应该根据用户的计费层级（而非将所有会话一视同仁）来调整自身行为（上下文窗口使用、缓存策略、工具选择）。

---

*跨工具分析综合自 2026-12-10 的各社区摘要。数据来源为全部 7 个仓库的 GitHub 活动记录。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me go through it carefully and translate it while following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve all Markdown structure: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Issue/PR references stay as-is
6. Use natural technical Chinese - the register of a Chinese developer newsletter

Let me translate section by section:

# Claude Code Skills Community Highlights Report
# Claude Code Skills 社区亮点报告

**Data as of 2026-12-10 | Source: anthropics/skills**
**数据截至 2026-12-10 | 数据来源：anthropics/skills**

---

## 1. Top Skills Ranking
## 1. 热门技能排行

The following PRs represent the most-active Skill contributions by discussion volume and development momentum:
以下 PR 按讨论量和开发活跃度排列，代表最活跃的技能贡献：

| # | PR | Author | Status | Highlights |
|---|-----|--------|--------|------------|
| 1 | **[fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | Open | Adapts the MCP builder to `mcp>=2.0.0` API changes, including renamed modules (`streamablehttp_client` → `streamable_http_client`) and revised header configuration via `create_mcp_http_client`. Critical compatibility fix for the MCP ecosystem. |


| 1 | **[fix(mcp-builder)：支持 mcp>=2 的 streamable_http_client 导入及自定义请求头](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | Open | 使 MCP builder 适配 `mcp>=2.0.0` API 变更，包括模块重命名（`streamablehttp_client` → `streamable_http_client`）以及通过 `create_mcp_http_client` 重新配置请求头。这是 MCP 生态的关键兼容性修复。 |

| 2 | **[新增 notion-spec-to-implementation 与 quantitative-resume-auditor 技能](https://github.com/anthropics/skills/pull/1245)** | mrdesouzaphd-cmyk | Open | 提出两个新技能：(a) 将产品规格/技术文档转化为可操作的 Notion 任务，(b) 提供结构化评分的定量简历审核。展现了多技能捆绑提交的方式。 |

| 3 | **[新增 md2video-audio 技能](https://github.com/anthropics/skills/pull/1703)** | 70v-Yoyo | Open | 零成本方案，通过 Marp 将 Markdown 文档编译为带 AI 配音的 MP4 视频。面向内容创作者和文档团队。 |

| 4 | **[新增用于复古游戏开发的 pyxel 技能](https://github.com/anthropics/skills/pull/525)** | kitao | Open | 集成 Pyxel 用于创建、调试和验证 Python 复古游戏，包含无头输入驱动运行和帧检查功能。 |

| 5 | **[功能增强：新增 proofcore-contract-auditor 用于智能合约公证](https://github.com/anthropics/skills/pull/1771)** | ProofCore-Protocol | Open | 面向 Web3 开发者，提供 Solidity/Rust 智能合约自动化静态分析，通过零存储默克尔协议将加密证明锚定到 TON 区块链。 |

| 6 | **[新增 scnet-hpc 技能](https://github.com/anthropics/skills/pull/1615)** | lql341 | Open | 支持基于配置文件的 SSH 和 Slurm 工作流，覆盖 SCNet HPC 集群，支持作业生成、集群发现和加速器指导。 |

| 7 | **[新增 document-typography 技能：排版质量控制](https://github.com/anthropics/skills/pull/514)** | PGTBoos | Open | 解决 AI 生成文档中的孤立词、行首孤

The community is requesting features across multiple domains—documentation automation with video generation, specialized tooling for retro game development, Web3 smart contract auditing, and high-performance computing support. These contributions show interest in both practical utilities and niche technical workflows.

孤、行尾孤以及编号不对齐问题。直接提升所有文档生成工作流的输出质量。 |

| 8 | **[功能：新增 delivery-verification — 会话结束质量门禁](https://github.com/anthropics/skills/pull/1423)** | YuhaoLin2005 | Open | 提出会话结束质量门禁规范，支持 JSONL 日志记录。仅提供规范；采用者自行实现门禁、写

The document typography skill addresses quality control by resolving orphaned words and misaligned numbering in AI-generated outputs. A delivery verification feature is also proposed to establish session-end quality gates with JSONL logging capabilities.

器与读取器。 |

---

## 2. Community Demand Trends
## 2. 社区需求趋势

Issues 分析揭示驱动社区请求的三大主导主题：

### 🔒 Security & Trust Infrastructure
### 🔒 安全与信任基础设施
- **[#492](https://github.com/anthropics/skills/issues/492)** (46 comments, 3 👍) — **Critical**: Community skills distributed under `anthropic/` namespace create trust boundary abuse. Users may grant elevated permissions to unofficial skills believing them official. This is the highest-discussion issue in the ecosystem.
- **[#492](https://github.com/anthropics/skills/issues/492)** (46 条评论, 3 👍) — **关键**：以 `anthropic/` 命名空间分发的社区技能造成信任边界滥用。用户可能因误认为其

是官方技能而授予其更高权限。这是生态系统中讨论量最高的问题。

- **[#1394](https://github.com/anthropics/skills/issues/1394)** (4 comments, 2 👍) — XSS vulnerability in `eval-viewer` via unsafe `innerHTML` usage; demonstrates need for security review workflows.
- **[#1394](https://github.com/anthropics/skills/issues/1394)** (4 条评论, 2 👍) — `eval-viewer` 存在 XSS 漏洞，因不安全使用 `innerHTML`；表明需要建立安全审查工作流。

### 🔧 Tooling & DevEx Quality
### 🔧 工具链与开发者体验质量
- **[#556](https://github.com/anthropics/skills/issues/556)** (13 comments, 7 👍) — `run_eval.py` 在所有查询中均报告 0% 触发率，导致技能评估失效。
- **[#1352](https://github.com/anthropics/skills/issues/1352)** (6 comments, 3 👍) — `run_eval.py` 中的并行工作进程存在交叉匹配问题。

并行工作器在 `run_eval.py` 中交叉匹配技能 UUID，产生系统性误报。

- **[#1120](https://github.com/anthropics/skills/issues/1120)** (5 comments) — `xlsx recalc.py` 在 Windows 上因 `socket.AF_UNIX` 未受保护而崩溃。

### 🚀 Workflow & Organization Features
### 🚀 工作流与组织功能
- **[#228](https://github.com/anthropics/skills/issues/228)** (17 comments, 8 👍) — 需

要组织级技能共享功能；目前需手动分发文件。

- **[#1385](https://github.com/anthropics/skills/issues/1385)** (8 comments) — 提出三门禁管道：任务前校准 → 对抗性审查 → 交付验证。

- **[#1143](https://github.com/anthropics/skills/issues/1143)** (7 comments, 22 👍) — 获得最多赞同票：支持修改账号邮箱以防止工作区数据丢失。

---

## 3. High-Potential Pending Skills

## 3. 高潜力待定技能

These PRs have active development or demonstrate mature proposals likely to merge soon:

以下 PR 处于活跃开发状态，或展现了成熟提案，有望近期合并：

| Skill | PR | Key Differentiator | Status |
|-------|-----|-------------------|--------|
| **proofcore-contract-auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | Web3/Blockchain integration; cryptographic audit anchoring | Open |
| **proofcore-contract-auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | Web3/区块链集成；加密审计锚定 | Open |
| **delivery-verification** | [#1423](https://github.com/anthropics/skills/pull/1423) | Session-end quality gates; JSONL logging spec | Open (最近更新于 2026-12-09) |
| **delivery-verification** | [#1423](https://github.com/anthropics/skills/pull/1423) | 会话结束质量门禁；JSONL 日志规范 | Open（最近更新于 2026-12-09） |
| **notion-spec-to-implementation** | [#1245](https://github.com/anthropics/skills/pull/1245) | Spec → Notion task pipeline; productivity vertical | Open |
| **notion-spec-to-implementation** | [#1245](https://github.com/anthropics/skills/pull/1245) | 规格 → Notion 任务流水线；生产力垂直场景 | Open |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 with voiceovers; content automation | Open |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → 带配音 MP4；内容自动化 | Open |
| **compact-memory** | [#1329](https://github.com/anthropics/skills/issues/1329) | Symbolic notation for agent state; context optimization | Proposed via Issue |
| **compact-memory** | [#1329](https://github.com/anthropics/skills/issues/1329) | 智能体状态的符号化表示；上下文优化 | 通过 Issue 提案 |

---

## 4. Skills Ecosystem Insight

## 4. 技能生态洞察

> **The community's most concentrated demand is for production-grade DevOps/security tooling** — evidenced by the highest-comment issue (#492 on trust boundaries), multiple skill-creator evaluation bugs, and cross-platform compatibility fixes — indicating a maturation phase where users expect Claude Code Skills to operate reliably in enterprise and security-sensitive environments rather than merely providing novel workflow abstractions.

> **社区最集中的需求是生产级的 DevOps/安全工具**——证据包括评论量最高的问题（#492 关于信任边界）、多个 skill-creator 评估缺陷，以及跨平台兼容性修复——这表明社区正经历一个成熟阶段，用户期望 Claude Code Skills 在企业级和安全敏感环境中可靠运行，而不仅仅是提供新

颖的工作流抽象。

---

I need to verify the terminology is accurate in context. The technical terms like "quality gate," "JSONL logging spec," and "zero-storage Merkle protocol" need careful handling to ensure they read naturally in Chinese technical writing. "Trust boundary abuse" should be rendered as "信任边界滥用" to maintain precision. The horizontal rules should be preserved with three or more dashes on their own lines. For the blockquote, I'll use the Chinese opening quotation mark with a space after it, as is conventional in Chinese typography. I should also double-check that all URLs and technical identifiers remain untouched throughout the translation.
</think>


# Claude Code Skills 社区亮点报告

**数据截至 2026-12-10 | 数据来源：anthropics/skills**

---

## 1. 热门技能排行

以下 PR 按讨论量和开发活跃度排列，代表最活跃的技能贡献：

| # | PR | Author | Status | Highlights |
|---|-----|--------|--------|------------|
| 1 | **[fix(mcp-builder)：支持 mcp>=2 的 streamable_http_client 导入及自定义请求头](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | Open | 使 MCP builder 适配 `mcp>=2.0.0` API 变更，包括模块重命名（`streamablehttp_client` → `streamable_http_client`）以及通过 `create_mcp_http_client` 重新配置请求头。这是 MCP 生态的关键兼容性修复。 |
| 2 | **[新增 notion-spec-to-implementation 与 quantitative-resume-auditor 技能](https://github.com/anthropics/skills/pull/1245)** | mrdesouzaphd-cmyk | Open | 提出两个新技能：(a) 将产品规格/技术文档转化为可操作的 Notion 任务，(b) 提供结构化评分的定量简历审核。展现了多技能捆绑提交的方式。 |
| 3 | **[新增 md2video-audio 技能](https://github.com/anthropics/skills/pull/1703)** | 70v-Yoyo | Open | 零成本方案，通过 Marp 将 Markdown 文档编译为带 AI 配音的 MP4 视频。面向内容创作者和文档团队。 |
| 4 | **[新增用于复古游戏开发的 pyxel 技能](https://github.com/anthropics/skills/pull/525)** | kitao | Open | 集成 Pyxel 用于创建、调试和验证 Python 复古游戏，包含无头输入驱动运行和帧检查功能。 |
| 5 | **[功能增强：新增 proofcore-contract-auditor 用于智能合约公证](https://github.com/anthropics/skills/pull/1771)** | ProofCore-Protocol | Open | 面向 Web3 开发者，提供 Solidity/Rust 智能合约自动化静态分析，通过零存储默克尔协议将加密证明锚定到 TON 区块链。 |
| 6 | **[新增 scnet-hpc 技能](https://github.com/anthropics/skills/pull/1615)** | lql341 | Open | 支持基于配置文件的 SSH 和 Slurm 工作流，覆盖 SCNet HPC 集群，支持作业生成、集群发现和加速器指导。 |
| 7 | **[新增 document-typography 技能：排版质量控制](https://github.com/anthropics/skills/pull/514)** | PGTBoos | Open | 解决 AI 生成文档中的孤立词、行首孤、行尾孤以及编号不对齐问题。直接提升所有文档生成工作流的输出质量。 |
| 8 | **[功能：新增 delivery-verification — 会话结束质量门禁](https://github.com/anthropics/skills/pull/1423)** | YuhaoLin2005 | Open | 提出会话结束质量门禁规范，支持 JSONL 日志记录。仅提供规范；采用者自行实现门禁、写入器和读取器。 |

---

## 2. 社区需求趋势

Issues 分析揭示驱动社区请求的三大主导主题：

### 🔒 安全与信任基础设施

- **[#492](https://github.com/anthropics/skills/issues/492)** (46 条评论, 3 👍) — **关键**：以 `anthropic/` 命名空间分发的社区技能造成信任边界滥用。用户可能因误认为其是官方技能而授予其更高权限。这是生态系统中讨论量最高的问题。
- **[#1394](https://github.com/anthropics/skills/issues/1394)** (4 条评论, 2 👍) — `eval-viewer` 存在 XSS 漏洞，因不安全使用 `innerHTML`；表明需要建立安全审查工作流。

### 🔧 工具链与开发者体验质量

- **[#556](https://github.com/anthropics/skills/issues/556)** (13 条评论, 7 👍) — `run_eval.py` 在所有查询中均报告 0% 触发率，导致技能评估失效。
- **[#1352](https://github.com/anthropics/skills/issues/1352)** (6 条评论, 3 👍) — `run_eval.py` 中的并行工作器交叉匹配技能 UUID，产生系统性误报。
- **[#1120](https://github.com/anthropics/skills/issues/1120)** (5 条评论) — `xlsx recalc.py` 在 Windows 上因 `socket.AF_UNIX` 未受保护而崩溃。

### 🚀 工作流与组织功能

- **[#228](https://github.com/anthropics/skills/issues/228)** (17 条评论, 8 👍) — 组织级技能共享需求；目前需手动分发文件。
- **[#1385](https://github.com/anthropics/skills/issues/1385)** (8 条评论) — 提出三门禁管道：任务前校准 → 对抗性审查 → 交付验证。
- **[#1143](https://github.com/anthropics/skills/issues/1143)** (7 条评论, 22 👍) — 赞同数最高：支持修改账号邮箱以防止工作区数据丢失。

---

## 3. 高潜力待定技能

以下 PR 处于活跃开发状态，或展现了成熟提案，有望近期合并：

| Skill | PR | Key Differentiator | Status |
|-------|-----|-------------------|--------|
| **proofcore-contract-auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | Web3/区块链集成；加密审计锚定 | Open |
| **delivery-verification** | [#1423](https://github.com/anthropics/skills/pull/1423) | 会话结束质量门禁；JSONL 日志规范 | Open（最近更新于 2026-12-09） |
| **notion-spec-to-implementation** | [#1245](https://github.com/anthropics/skills/pull/1245) | 规格 → Notion 任务流水线；生产力垂直场景 | Open |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → 带配音 MP4；内容自动化 | Open |
| **compact-memory** | [#1329](https://github.com/anthropics/skills/issues/1329) | 智能体状态的符号化表示；上下文优化 | 通过 Issue 提案 |

---

## 4. 技能生态洞察

> **社区最集中的需求是生产级的 DevOps/安全工具**——证据包括评论量最高的问题（#492 关于信任边界）、多个 skill-creator 评估缺陷，以及跨平台兼容性修复——这表明社区正经历一个成熟阶段，用户期望 Claude Code Skills 在企业级和安全敏感环境中可靠运行，而不仅仅是提供新颖的工作流抽象。

---

<think>The user wants me to translate the entire English technical digest into Simplified Chinese. Let me go through this carefully and translate it while:

1. Preserving the exact Markdown structure
2. Keeping all technical identifiers, URLs, version numbers, issue/PR numbers as-is
3. Using natural technical Chinese in a developer newsletter style
4. Not adding any preamble or explanation
5. Not wrapping the output in markdown fences

Let me translate section by section:

**Title and header:**
"Claude Code Community Digest" → "Claude Code 社区动态"
"Date:" → "日期："
"Source:" → "来源："

**Today's Highlights section:**
Keep the essence but make it natural Chinese.

**Releases section:**
Translate the description while keeping version numbers and technical terms.

**Hot Issues section:**
Translate descriptions while keeping issue numbers, emojis, and engagement metrics.

**Key PR Progress section:**
Similar approach - translate descriptions, keep status indicators and IDs.

**Feature Request Trends section:**
Translate category names and descriptions.

**Developer Pain Points section:**
Translate categories and descriptions.

**Footer:**
Translate the footnote-style text.

Let me do this carefully:

---

# Claude Code 社区动态

**日期：** 2026-12-10
**来源：** [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 今日要点

v2.1.341 版本新增了 `customHeadersHelper` 配置项，支持在模型请求中注入 HTTP 请求头，主要用于网关认证场景。同时修复了一个回归问题——此前会话在设置了顶级 `"defaultMode": "default"` 时会错误地以 auto 模式启动。目前社区共有 50 个 issues 在追踪中，包括今天新开的协调器能力缺陷（#116074），以及关于 Cowork 在 Windows 平台稳定性和云会话限制的持续讨论。

---

## 版本发布

### v2.1.341
**更新内容：**
- **新增：** `customHeadersHelper` 配置项——通过执行外部命令向模型请求注入 HTTP 请求头，适用于需要短期令牌的网关认证场景
- **修复：** 解决了在用户或托管配置的顶级设置 `"defaultMode": "default"` 时，会话错误地以 auto 模式启动的回归问题

**影响范围：** 需要令牌认证的网关用户和企业部署现在可以通过此配置简化请求流程。

---

## 热门 Issues

| # | Issue | 摘要 | 关注度 |
|---|-------|---------|------------|
| [#61172](https://github.com/anthropics/claude-code/issues/61172) | **/clear 继承会话名称导致重复** | 缺陷导致 `/clear` 保留了之前的会话名称，在 `/resume` 时产生同名重复会话。社区关注度高，共获得 37 个 👍 和 23 条评论。 | 🔥 Critical |
| [#116074](https://github.com/anthropics/claude-code/issues/116074) | **项目协调器无法正确判断自身处理能力** | 协调器反复提示用户启动新的对话线程来处理本可以自行完成的任务。今天新开。 | 🆕 New |
| [#104517](https://github.com/anthropics/claude-code/issues/104517) | **Windows 桌面端队列消息丢失** | 消息在 Code 标签页队列中无限期等待而不被发送——Windows 平台用户输入静默丢失。 | ⚠️ Platform |
| [#96543](https://github.com/anthropics/claude-code/issues/96543) | **企业用户 statusLine 缺失 rate_limits 信息** | Linux 用户通过 Claude.ai 企业账号登录后，statusLine 中没有 `rate_limits` 和 `subscription_type` 信息，尽管 `/usage` 显示有额度。 | 💼 Enterprise |
| [#111722](https://github.com/anthropics/claude-code/issues/111722) | **远程控制重复接管不活跃的预创建会话** | 远程控制持续重连到一个已失效的预创建会话而非替换它，破坏了自动化工作流。 | 🤖 Automation |
| [#115230](https://github.com/anthropics/claude-code/issues/115230) | **云会话中浏览器访问编辑器/图形界面** | 在云端或沙箱会话中，用户请求可见代理环境的图形访问。 | ☁️ Cloud |
| [#95646](https://github.com/anthropics/claude-code/issues/95646) | **Cowork 沙箱磁盘配额 10 GiB 上限** | Cowork 的虚拟磁盘配额为 10 GiB，每隔 1-2 周就会耗尽，导致 bash 命令失败并显示"设备空间不足"，且没有自动恢复机制。 | 💾 Cowork |
| [#106465](https://github.com/anthropics/claude-code/issues/106465) | **插件语言服务器不遵循 CLAUDE_CODE_SHELL_PREFIX** | 基于 LSP 的插件无法识别 shell 前缀配置，对重视安全性的用户造成行为不一致。 | 🔧 Plugins |
| [#101459](https://github.com/anthropics/claude-code/issues/101459) | **pptx/docx/xlsx 技能因权限错误失败** | Office 文件技能在 Chat 标签页中因 MCP 权限拒绝而失败，仅显示原始错误信息而无具体说明。 | 📄 Skills |
| [#94798](https://github.com/anthropics/claude-code/issues/94798) | **Chat/Cowork 合并后模式标识混乱** | 合并后的主界面将对话线程和 Cowork 会话混在一起展示，各有不同的功能权限且无明显的模式切换提示。 | 🏠 UX |

---

## 关键 PR 进展

| # | PR | 状态 | 说明 |
|---|-----|--------|-------------|
| [#115627](https://github.com/anthropics/claude-code/pull/115627) | **恶意评论检测工作流** | 🟢 Open | 通过自动化工作流识别并隐藏伪装成问题修复的 PowerShell 命令，这些命令实际在下载和执行隐藏脚本。安全性的关键改进。 |
| [#116004](https://github.com/anthropics/claude-code/pull/116004) | **验证 gh.sh 中的参数值** | 🟢 Open | 增强 `scripts/gh.sh` 的参数校验：拒绝以 `-` 开头的值，验证必选参数的有效性，确保 `--comments` 参数为数字类型。 |
| [#26056](https://github.com/anthropics/claude-code/pull/26056) | **修复 code-review 插件的 GitHub 提交** | ✅ Closed | 强化了安全检查，当缺少 `--comment` 参数时，确保模型在终端输出处停止。 |
| [#106521](https://github.com/anthropics/claude-code/pull/106521) | **云会话中 SSH/访问环境 VM** | ✅ Closed | 允许会话所有者直接 SSH 登录或与云/沙箱环境中的 VM 进行交互。 |
| [#99303](https://github.com/anthropics/claude-code/pull/99303) | **Cowork Windows WSL 文件夹连接** | ✅ Closed | 支持将位于 WSL 内部的文件夹连接到 Windows 上的 Cowork。 |
| [#105428](https://github.com/anthropics/claude-code/pull/105428) | **MCP 深度链接的"添加到 Claude"功能** | ✅ Closed | 通过深度链接协议一键安装自定义 MCP 连接器。 |
| [#101213](https://github.com/anthropics/claude-code/pull/101213) | **Cowork 中的 Draw mod UI** | ✅ Closed | Draw 模式的 UI 组件（工具栏、面板、加载动画）现在可以在 Cowork 中正常渲染，与 Code 标签页保持一致。 |
| [#82981](https://github.com/anthropics/claude-code/pull/82981) | **库存管理自动化** | ✅ Closed | 库存管理的自动化脚本（国际社区贡献）。 |

---

## 功能需求趋势

通过对 open issues 和已合并 PR 的分析，以下功能方向获得最多关注：

### 1. **云/沙箱会话能力增强**
- 云会话中基于浏览器的编辑器/GUI 访问（#115230）
- 云会话所有者的 SSH/交互式 VM 访问（#106521—✅ 已交付）
- 远程控制会话管理优化（#111722）

### 2. **企业级与高级配置**
- 用于网关令牌注入的 `customHeadersHelper`（v2.1.341—✅ 已交付）
- 企业用户在 statusLine 中的额度可见性（#96543）
- Pro 用户禁用内置 mcp__widgets__*（#105486）

### 3. **跨平台与 WSL 集成**
- Cowork Windows 平台的 WSL 文件夹挂载（#99303—✅ 已交付）
- 各 Windows 版本 Plan9 挂载的稳定性改进

### 4. **MCP 生态扩展**
- MCP 连接器的"一键添加到 Claude"深度链接（#105428—✅ 已交付）
- 自定义 MCP 连接器的安装工作流

### 5. **开发者体验与插件**
- 插件语言服务器对 shell 前缀的合规性（#106465）
- Code 标签页与 Cowork 的 Mod UI 功能对齐（#101213—✅ 已交付）

---

## 开发者痛点

### 🔴 长期未解决的问题

**Windows/Cowork 稳定性**
- Plan9 挂载失败和 `device_bash` 无响应问题在多个 Windows 版本中反复出现
- 磁盘配额限制（10 GiB）定期导致 Cowork 服务中断且无自动恢复机制
- ASCII 路径处理在商业用户的 OneDrive 文件夹访问场景下出现问题

**会话管理混乱**
- `/clear` 会话命名回归导致重复会话（#61172）
- 远程控制预创建会话的重复接管问题影响自动化（#111722）
- Chat/Cowork 模式共存时缺少视觉区分

**权限与安全摩擦**
- Office 文件技能因 MCP 权限拒绝而失败，错误信息不友好
- 插件语言服务器绕过 shell 安全前缀
- 社区评论中存在伪装成"修复"的安全风险（#115627 正在处理）

### 🟡 体验缺陷

**企业可见性**
- StatusLine 缺少活跃企业订阅的 `rate_limits` 数据
- `spend_limit.used_percentage` 和 `resets_at` 缺少实时显示

**平台一致性**
- Chat 和 Cowork 之间的键盘快捷键支持存在差异
- 桌面模式间的 Mod UI 渲染不统一

### 🟢 积极进展

社区在安全相关 PR（#115627 恶意评论工作流）、跨平台集成（#99303 WSL 支持）和 MCP 生态扩展（#105428 深度链接）方面表现出强劲的参与度。v2.1.341 的 `customHeadersHelper` 解决了网关认证这一长期需求。

---

*本动态基于 GitHub 数据生成。实时更新请访问 [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)。*</think>



</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate all text content while preserving the Markdown structure
2. Keep URLs, code, version tags, issue references, etc. as-is
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or explanation

Let me translate section by section carefully.

Note: This appears to be a report about OpenAI Codex's GitHub activity. I should translate it into natural Simplified Chinese technical language.

Let me go through it carefully:
</think>


# OpenAI Codex 社区日报 — 2026-12-10

---

## 1. 今日要闻

今天最紧迫的问题是 **rate-limit 和容量错误** 的大规模爆发，Codex Desktop 和 CLI 均受影响——即便是配额使用量为零的 Pro 订阅用户也中招。Issue #58530 单条就获得了 147 个 👍 和 112 条评论。工程侧方面，团队在 24 小时内合并了 21 个 PR，主要集中在 TUI、MCP 集成、Windows 沙箱权限以及 app-server 元数据暴露等领域。社区端则持续在 agent skills 和基准测试上创新，其中包括一份报告称通过执行层限流实现了 5.75 倍的吞吐量提升。

---

## 2. 发版动态

过去 24 小时内发布了 7 个预发布版本：

| 版本 | 备注 |
|---|---|
| `rust-v0.177.0-alpha.6` | 0.177 alpha 系列最新 |
| `rust-v0.177.0-alpha.5` | — |
| `rust-v0.177.0-alpha.4` | — |
| `rust-v0.177.0-alpha.2.1` | 对 0.177.0-alpha.2 的补丁 |
| `rust-v0.177.0-alpha.3` | — |
| `rust-v0.177.0-alpha.2` | — |
| `rust-v0.176.0-alpha.10.1` | 上一系列的补充发布 |

稳定版通道今天没有发布。Alpha 版本的密集发布节奏表明下一代 Rust CLI 正在积极开发中，但今日数据集未包含提交级变更日志。建议关注未来几天内是否有稳定版推送。

---

## 3. 热门 Issue

**1. [2026 年 12 月用量限制：保留 ChatGPT High 和 Codex/Work 的 Plus 访问权限](https://github.com/openai/codex/issues/58530)**
🔴 *112 条评论 · 147 个 👍*
这是今日关注度最高的 issue。一位 Plus 订阅用户恳请 OpenAI 不要在新的 2026 年 12 月分级计费政策下取消 ChatGPT High 和 Codex/Work 的访问权限。社区反响极为强烈——反映出广泛的用户焦虑，担心即将到来的计费变更将剥夺最广泛使用订阅档位的核心能力。团队尚未回应。

**2. [[Windows] 捆绑插件不可用 — 在 EFS 加密的 WindowsApps 文件上 copyfile 失败](https://github.com/openai/codex/issues/25220)**
🟠 *52 条评论 · 8 个 👍*
Windows 11 家庭中文版用户无法使用任何捆绑插件（Computer Use、Browser、Chrome、LaTeX），原因是商店安装路径经过 EFS 加密，Codex 沙箱无法将文件复制到该路径。这是一个长期存在、可以稳定复现的阻塞性问题，影响特定的 Windows 配置。尽管自五月就已开放，该问题持续有新受影响用户涌入。

**3. [文档化 app-server 客户端如何发现并附加到活动 Codex Desktop 线程](https://github.com/openai/codex/issues/25914)**
🟡 *19 条评论 · 3 个 👍*
一位开发者请求官方提供外部客户端如何附加到活动 Codex Desktop 线程的一等（first-class）文档和受支持的 API 路径——并非为了改变模型行为，而是为了启用本地集成和安全交接。这对 app-server 生态而言是一项基础性需求。

**4. [[Windows] Codex Desktop 间歇性卡死，频繁重连并提示"Selected model is at capacity"](https://github.com/openai/codex/issues/63779)**
🟠 *18 条评论 · 2 个 👍*
一个跨多个 issue 显现的模式：使用完全合法 Pro 账户的 Windows 用户遭遇持续卡死、长时间重连循环和虚假容量错误。该 issue 正在积极分诊中，似乎与更广泛的 rate-limit 浪潮（#58530、#65901、#66833）相关。

**5. [Windows/WSL：permission path cannot be represented losslessly 导致所有本地工具执行失败](https://github.com/openai/codex/issues/48443)**
🟠 *16 条评论 · 0 个 👍*
Codex 一次更新后，Windows/WSL 用户失去了所有本地工具执行能力，因为沙箱无法无损耗地表示 WSL Unix 风格路径。这是 Windows/Linux 混合环境中开发者的严重回归问题。

**6. [[macOS][回归] 切换到 ChatGPT Work 后聊天模式消失，无法切回](https://github.com/openai/codex/issues/54143)**
🟡 *13 条评论 · 1 个 👍*
macOS 上的回归 bug：ChatGPT 对话可能自发转变为"ChatGPT Work"模式且无法还原。用户失去切换回来的能力，打断了既有的工作流。

**7. [[macOS][Dots] 本地 Codex 项目和线程操作以 MCP -32000 错误失败](https://github.com/openai/codex/issues/66659)**
🟡 *11 条评论 · 13 个 👍*
macOS 上一个新鲜的 MCP 相关回归：Dots（本地项目/线程操作）以 MCP -32000 错误失败，报告时间就在昨天。尽管评论数不高，但 👍 比例和时效性表明这个问题可能在扩散中。

**8. [App-server 会话需要稳定的 prompt-cache key 以支持相同的启动上下文](https://github.com/openai/codex/issues/21796)**
🟡 *9 条评论 · 14 个 👍*
一个外部多会话编排器需要在跨独立 Codex app-server 会话时获得稳定、可复现的 prompt-cache key。没有这一点，编排器就无法高效地预热会话，导致不必要的重复计算。

**9. [Codex Desktop/CLI 账户级别"Selected model is at capacity"（约 300–374 秒退避）——配额使用量 0%](https://github.com/openai/codex/issues/65901)**
🟡 *8 条评论 · 0 个 👍*
又一位配额使用量 0% 的 Pro 订阅用户遭遇容量错误。这与 #63779 和 #58530 中的模式一致：服务端在独立于实际用量计数器的情况下施加退避。

**10. [在桌面应用线程 UI 中添加始终展开全部的检查模式](https://github.com/openai/codex/issues/16415)**
🟢 *6 条评论 · 27 个 👍*
一个用户呼声极高的 UX 增强请求。用户希望有一种模式能自动展开线程检查器中所有编辑/代码变更块，这样在进行中的编码会话中无需手动点击即可监督 agent 的工作。极高的 👍 比例说明这是广泛存在的痛点。

---

## 4. 重要 PR 进展

| PR | 主题 | 变更内容 |
|---|---|---|
| [#66839](https://github.com/openai/codex/pull/66839) | 子 agent 压缩 | 抑制独立子 agent 在未回答父 agent 的情况下压缩时产生的虚假完成报告。 |
| [#66831](https://github.com/openai/codex/pull/66831) | TUI 响应性 | 线程重命名现在即时反映在 TUI 中，无需等待服务端往返。 |
| [#66830](https://github.com/openai/codex/pull/66830) | 测试可靠性 | 修复 app-server 测试中的 JSON-RPC 响应匹配逻辑，防止 ID 冲突或 RPC 错误时发生 panic。 |
| [#66826](https://github.com/openai/codex/pull/66826) | 云端 TUI skills | 用户现在可以在云端 TUI 线程中选择和使用已上传的 skills；技能目录在后台加载。 |
| [#66818](https://github.com/openai/codex/pull/66818) | 工具预审批 | 主机现在可以禁用 app 工具预审批，恢复在 app 偏好已预批准时仍进行正常审批检查。 |
| [#66812](https://github.com/openai/codex/pull/66812) | MCP 可观测性 | App-server turn 元数据现在暴露 MCP 工具调用信息，客户端可据此显示读取/创建/更新了哪些外部资源。 |
| [#66798](https://github.com/openai/codex/pull/66798) | 缓存复用 | 线程恢复响应现在包含可选的 `itemsRevision` 令牌，客户端可据此检查预取的歷史页面是否仍为最新。 |
| [#66789](https://github.com/openai/codex/pull/66789) | TUI 状态持久化 | 子 agent 和侧边聊天视图现在在切换线程后仍然保留，防止仍在流式输出但尚未持久化的内容丢失。 |
| [#66784](https://github.com/openai/codex/pull/66784) | Windows 沙箱 | 在 Windows 沙箱初始化时尊重配置的读取根路径——此前全盘策略仍会跳过显式配置的路径。 |
| [#66783](https://github.com/openai/codex/pull/66783) | Rate-limit 报告 | 托管网关配置现在通过 `account/rateLimits/read` 暴露用量和限额信息，使自定义提供商的配额可见性得到保障。 |

---

## 5. 热门讨论

### 创意点子

*今日无新增纯创意讨论帖。功能方向讨论已在下方 Feature Request Trends 部分收录。*

### 问答

**1. [如何用 Claude Code 和 OpenAI Codex 构建可靠的自主工程团队？](https://github.com/openai/codex/discussions/66591)**
🔵 *7 条评论*
一位开发者正在构架一个"AI 产品工作室 OS"，将 Claude Code 和 Codex 编排为协作工程团队——不是并行独立 agent，而是有明确交接协议的协作系统。讨论正在探索多 agent 协调模式、职责划分和通信契约。这反映出一种越来越普遍的趋势：将 Codex 作为多 agent 工作流中的一个角色来使用。

**2. [Codex GitHub App 能否在 check_suite.completed 事件上触发部署？](https://github.com/openai/codex/discussions/66726)**
🔵 *1 条评论*
一个问题：Codex GitHub App 能否在 `check_suite.completed` 事件上为没有打开 PR 的分支触发 Vercel Preview 部署。答案可能取决于 GitHub App 的权限范围以及 Codex 当前集成覆盖的事件类型。

### 作品展示

**3. [为 Codex CLI 构建的智能体技能：查询中国公募基金组合并执行下单，附带两步人工确认](https://github.com/openai/codex/discussions/66806)**
一个生产级真实案例，使用 `ThsFund-Skill`（同花顺 iFund SDK）进行中国场外公募基金组合查询和下单，并在任何交易执行前有强制性的两步人工确认流程。展示了 Codex 在特定领域金融工具上的可扩展性。

**4. [iCloud AI Todo：在 iPhone 上查看 Codex 运行产生的 Task Master 任务（macOS）](https://github.com/openai/codex/discussions/66805)**
一个巧妙的工作流，通过 iCloud 将 Codex 的 Task Master 输出桥接到 Apple 备忘录，使长时间运行的 agent 会话结果在 iPhone 和 Apple Watch 上可见，无需写回 Task Master。展示了开发者如何解决"我不在场时运行结束了"的问题。

**5. [PPHTML-BD：在 PowerPoint 幻灯片中嵌入实时 HTML 页面——面向 Codex、Claude Code 和 Gemini CLI 的 agent 技能](https://github.com/openai/codex/discussions/66757)**
一个跨厂商 agent 技能，可将实时、可交互的 HTML（图表、动画、演示）直接嵌入 PowerPoint 幻灯片。展示了 AI 生成演示文稿不必是静态的。

**6. [跨 JetBrains 项目的 Codex CLI 会话队列](https://github.com/openai/codex/discussions/66747)**
一个集成在 JetBrains 中的"AI Agent 仪表盘"，带有队列视图，可显示跨多个打开项目中哪个终端会话需要关注——解决了当 Codex 运行在深层嵌套的终端标签页中时容易丢失会话追踪的问题。

**7. [两个 Codex UI 技能：首次用户表单测试，然后修复它（无需重新设计）](https://github.com/openai/codex/discussions/66745)**
来自 Grandma-proof/Dona Maria 项目的两个窄范围技能：一个是引导 Codex 从新用户视角识别可用性问题，另一个在不改变视觉设计的前提下修复具体问题。展示了受限的、任务明确的 prompt 比宽泛的重构请求更有价值。

**8. [[基准测试] 通过执行层上下文和配额限流（ZenithCore）将 OpenAI Codex Token 消耗降低 91.67%（吞吐量提升 5.75 倍）](https://github.com/openai/codex/discussions/66671)**
一份第三方基准测试，显示在 Codex 之上叠加 ZenithCore 的执行层限流后，在相同时间窗口内完成的任务量提升了 5.75 倍（300 秒内 161 vs 28 个任务），Token 消耗降低 91.67%。该结果在不同任务类型上是否可复现，尚待社区验证。

**9. [你的本地模型能应对 Codex 代码评审吗？](https://github.com/openai/codex/discussions/66658)**
"Magnitude Subagent" MCP 插件的作品展示：将 Codex 的一次只读代码评审任务委托给在 Magnitude 中本地运行的模型。展示了 MCP 插件生态在混合云/本地推理工作流上的成长。

**10. [Codex 辅助评审员如何决定下一步验证 OpenAI Family 266 预印本中的哪些内容](https://github.com/openai/codex/discussions/66786)**
一个学术用例：Codex 辅助审阅一篇关于互无偏基（mutually unbiased bases）的预印本，其中最有价值的贡献是：在初步结果与论文结论一致后，Codex 辅助识别了评审员应优先验证哪些步骤。

---

## 6. 功能需求趋势

综合 Issue 和 Discussion 的信号，社区持续关注的需求如下：

| 主题 | 证据 | 优先级 |
|---|---|---|
| **可靠、确定的容量 / rate-limit 行为** | #58530（147 个 👍）、#65901、#63779、#66833、#64103 | 🔴 紧急 |
| **一等（first-class）的 app-server 附加 API** | #25914、#21796 | 🟠 高 |
| **MCP 生态成熟度** | #66659、#66812、#46787 | 🟠 高 |
| **Windows 插件和沙箱可靠性** | #25220、#48443、#66784 | 🟠 高 |
| **TUI / 线程 UI 展开性和检查能力** | #16415（27 个 👍）、#66831、#66789 | 🟡 中 |
| **多 agent 编排原语** | Discussion #66591 | 🟡 中 |
| **App-server 契约文档** | #25914、#52780 | 🟡 中 |
| **跨平台技能目录一致性** | #66826 | 🟡 中 |
| **通过 MCP 集成本地模型** | Discussion #66658 | 🟢 萌芽期 |

---

## 7. 开发者痛点

1. **有效账户遭遇容量错误。** 最尖锐的痛点——配额使用量为零的 Pro 和 Plus 订阅用户正被施以 300–374 秒的退避和"Selected model is at capacity"错误。Desktop 应用和 CLI 均受影响，覆盖 Windows 和 macOS，且似乎是一个与服务端相关、与个人用量计表无关的问题。

2. **Windows 商店 / EFS 路径导致插件损坏。** EFS 加密的 WindowsApps 安装路径使所有捆绑插件对特定 Windows 配置失效，且没有文档化的解决路径。该问题已开放数月。

3. **MCP 可靠性回归。** macOS 上 Dots 操作以 MCP -32000 失败，以及 app-server turn 元数据中 MCP 工具调用的可观测性缺口——均指向 MCP 集成层正处于活跃开发中，可能存在脆弱性。

4. **WSL 路径表示导致工具执行中断。** 一次更新后，沙箱无法在 Windows 上无损耗地表示 WSL Unix 路径，令混合环境开发者完全丧失本地工具执行能力。

5. **TUI 切换时线程状态丢失。** 切换线程时子 agent 实时视图和侧边聊天编辑器状态被静默丢弃——已于今日 PR #66789 修复，但该问题存在时间足够长，已引发社区投诉。

6. **安全系统对合法 DBMS 工作的误报。** 多份报告显示只读状态检查、DBMS 开发和 DevOps 工作流被"Potentially unintended activity"拦截，暗示安全分类器在过度拟合关键词而非实际风险。

7. **云端环境 Git HEAD 过期。** 新鲜的 Codex Cloud 任务即使在仓库默认分支已更新的情况下仍反复从过时的 Git 提交开始，导致使用过时的代码库上下文。

---

*日报数据来源：GitHub.com/openai/codex 2026-12-10 活动概况。数据涵盖此前 24 小时内有更新的版本、issue、PR 及讨论。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation
- No preamble, no explanation, no markdown fences around the whole output
- Preserve the Markdown structure exactly
- Keep URLs, numbers, dates, version tags, file paths, etc. verbatim
- Use natural technical Chinese

Let me translate this carefully, maintaining the structure and making it read like a Chinese developer newsletter.
</think>


# Gemini CLI 社区日报

**日期：** 2026-12-10  
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 一、今日要闻

项目发布了 **v0.75.0-nightly.20261210**，包含自动化版本管理；同时合入了多个安全修复，包括 SSRF 防护和 MCP OAuth 令牌绑定优化。通用智能体（Generalist Agent）挂起问题和子智能体 MAX_TURNS 恢复问题仍是活跃的高优先级 issue，产生了大量社区讨论，需要进行回归测试。

---

## 二、版本发布

| 版本 | 类型 | 说明 |
|------|------|------|
| **v0.75.0-nightly.20261210.g35ffa2f5c** | Nightly | 通过 CI 流水线自动化版本号递增 |
| **v0.74.0-preview.0** | Preview | 变更日志已在 [#30693](https://github.com/google-gemini/gemini-cli/pull/30693) 中发布 |
| **v0.73** | Stable | 变更日志已在 [#30693](https://github.com/google-gemini/gemini-cli/pull/30693) 中发布 |

发布节奏保持稳定，nightly 版本持续向 0.75 里程碑推进。Preview 版本表明功能正在稳定化，以供更广泛测试。

---

## 三、热门 Issue

### 紧急 Issue（需要立即处理）

| # | 标题 | 优先级 | 评论数 | 影响 |
|---|------|--------|--------|------|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | 子智能体在 MAX_TURNS 后恢复时报 GOAL 成功 | P1 | 14 | **严重** — 子智能体在达到轮次限制后仍虚假报告成功，导致用户无法察觉其中断 |
| [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) | 通用智能体挂起 | P1 | 8 | **严重** — 智能体在委托给子智能体时无限挂起（长达 1 小时）；临时解决方法是禁用子智能体 |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | 浏览器子智能体在 Wayland 下失败 | P1 | 4 | **严重** — 在 Wayland Linux 环境下浏览器自动化功能损坏 |
| [#22186](https://github.com/google-gemini/gemini-cli/issues/22186) | get-shit-done output hook 导致崩溃 | P1 | 3 | **严重** — CLI 在生成输出摘要时崩溃 |
| [#21763](https://github.com/google-gemini/gemini-cli/issues/21763) | Bugreport 不提供子智能体上下文 | P1 | 2 | **高** — `/bug` 报告缺乏子智能体活动可见性，阻碍调试工作 |

### 高优先级 Issue（功能缺陷显著）

| # | 标题 | 优先级 | 评论数 | 影响 |
|---|------|--------|--------|------|
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | 零依赖操作系统沙箱化（通过模型 bash 亲和性） | P2 | 9 | **战略性** — 利用原生 bash 能力实现无依赖沙箱化的提案 |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | Gemini 不够频繁使用 skills/子智能体 | P2 | 7 | **用户体验** — 模型无法自主调用相关技能，尽管技能描述已存在 |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | AST 感知的文件读取、搜索和映射 | P2 | 7 | **效率** — 追踪代码精准发现功能的史诗级（Epic）需求，可降低 token 消耗 |
| [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | 工具数 > 128 时返回 400 错误 | P2 | 3 | **可靠性** — 当工具数量超过 API 限制时 CLI 崩溃 |

### 值得关注的增强请求

| # | 标题 | 优先级 | 评论数 | 社区关注度 |
|---|------|--------|--------|------------|
| [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) | 符号链接的 agent 文件无法识别 | P2 | 5 | **高** — 限制了 dotfiles 工作流组织方式 |
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | 模型在随机位置创建 tmp 脚本 | P2 | 4 | **用户体验** — 生成的脚本造成工作区混乱 |
| [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | 抑制破坏性行为 | P2 | 4 | **安全性** — 模型有时不必要地使用 `git reset --force` |

---

## 四、关键 PR 进展

### 已合并（Closed）PR

| PR | 标题 | 影响 | 状态 |
|----|------|------|------|
| [#30464](https://github.com/google-gemini/gemini-cli/pull/30464) | 新增 `/fork` 命令和 fork 回退选项 | **重大** — 实现非破坏性对话分支，通过共享 `ChatRecordingService.forkAsync()` API | Closed |
| [#30477](https://github.com/google-gemini/gemini-cli/pull/30477) | 通过 DNS 主机名和重定向防止 SSRF | **安全** — 修复 R5 漏洞，重定向可绕过私有 IP 检查 | Closed |
| [#30478](https://github.com/google-gemini/gemini-cli/pull/30478) | 将 MCP 工具授权绑定到工具定义 | **正确性** — 仅按名称授权导致工具重新注册时覆盖范围静默丢失 | Closed |
| [#30475](https://github.com/google-gemini/gemini-cli/pull/30475) | 将存储的 MCP OAuth 令牌绑定到服务器 URL | **安全** — 防止服务器 URL 变更后令牌被重用；需要重新认证 | Closed |
| [#30473](https://github.com/google-gemini/gemini-cli/pull/30473) | 从字节预算中排除已驱逐的二进制载荷 | **内存** — 修复历史压缩 bug，大型二进制读取使预算膨胀 | Closed |
| [#30468](https://github.com/google-gemini/gemini-cli/pull/30468) | 对所有工作区目录匹配二进制资源 | **回归修复** — 恢复对包含目录的 `read_many_files` 功能 | Closed |
| [#30470](https://github.com/google-gemini/gemini-cli/pull/30470) | 添加 gemini-2.5-flash-image 模型配置 | **模型支持** — 新增图片生成模型别名，支持 TEXT/IMAGE 模态 | Closed |
| [#30467](https://github.com/google-gemini/gemini-cli/pull/30467) | 保留 Markdown 代码围栏边界 | **用户体验** — 修复带围栏代码块的终端渲染问题 | Closed |
| [#30724](https://github.com/google-gemini/gemini-cli/pull/30724) | 安全 PoC：fork-PR CI 执行测试 | **安全研究** — 经授权的 Google OSS VRP 良性测试 | Closed |

### 正在评审的 Open PR

| PR | 标题 | 影响 | 说明 |
|----|------|------|------|
| [#30722](https://github.com/google-gemini/gemini-cli/pull/30722) | 识别符号链接的 agent markdown 文件 | **用户体验** — 支持 agent 定义的 dotfiles 工作流 | 修复 #20079 |
| [#30723](https://github.com/google-gemini/gemini-cli/pull/30723) | 在 cmd.exe 中打开编辑器时转义参数 | **Windows** — 修复带空格的路径被错误拆分的问题 | 修复 #30665 |
| [#30212](https://github.com/google-gemini/gemini-cli/pull/30212) | 添加可配置的每工具调用超时 | **可靠性** — 新增 `tools.callTimeout` 配置项用于可恢复的超时错误 | 求助 |
| [#30671](https://github.com/google-gemini/gemini-cli/pull/30671) | 在初始化时清理孤立的 projects.json tmp 文件 | **清理** — 防止快速调用产生的 tmp 文件堆积 | 修复 #30652 |
| [#30579](https://github.com/google-gemini/gemini-cli/pull/30579) | 防止损坏的策略文件丢弃限制规则 | **安全** — 确保 `readonly` 和 `allowOverrides` 不会被静默丢弃 | |
| [#30591](https://github.com/google-gemini/gemini-cli/pull/30591) | 将合成二进制确认轮次保留为纯文本 | **Bug 修复** — 修复 #30229 的二进制读取确认处理 | |
| [#30585](https://github.com/google-gemini/gemini-cli/pull/30585) | 在 /auth signout 时清除保存的 Gemini API 密钥 | **正确性** — 确保登出时完全清理凭据 | 修复 #30582 |
| [#30684](https://github.com/google-gemini/gemini-cli/pull/30684) | 添加 models-metadata 参考客户端 | **示例** — `packages/cli/examples/models-metadata/` 下新增示例 | |
| [#30592](https://github.com/google-gemini/gemini-cli/pull/30592) | 在撤销的 MCP 令牌上中止 SDK OAuth DCR | **安全** — 存储的凭据被拒绝时阻止无效的 DCR | |

---

## 五、功能请求趋势

基于 issue 分析，以下主题是功能请求的主流：

### 1. **智能体智能与自主性**（需求最高）
- 自主调用技能/子智能体（[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)，7 条评论）
- AST 感知的文件操作实现精准读取（[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)、[#22747](https://github.com/google-gemini/gemini-cli/issues/22747)）
- "得体提取"实现 token 节约型上下文管理（[#19561](https://github.com/google-gemini/gemini-cli/issues/19561)）

### 2. **子智能体系统成熟度**
- 并行子智能体协作（[#18287](https://github.com/google-gemini/gemini-cli/issues/18287)）
- 通过 `/chat share` 实现子智能体轨迹可见性（[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)）
- 本地智能体后台执行能力（[#22741](https://github.com/google-gemini/gemini-cli/issues/22741)）
- 子智能体评测策略（[#22601](https://github.com/google-gemini/gemini-cli/issues/22601)）

### 3. **安全与沙箱化**
- 通过模型 bash 亲和性实现零依赖操作系统沙箱（[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)）
- 抑制破坏性操作（[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)）
- 每个工作区独立策略支持（[#18397](https://github.com/google-gemini/gemini-cli/issues/18397)）

### 4. **工具和工作流增强**
- 持久化基于文件的进度追踪替代上下文内 todos（[#18836](https://github.com/google-gemini/gemini-cli/issues/18836)）
- 每工具调用超时配置（[#30212](https://github.com/google-gemini/gemini-cli/pull/30212)）
- 智能体对 CLI 参数和快捷键的自我感知（[#21432](https://github.com/google-gemini/gemini-cli/issues/21432)）

---

## 六、开发者痛点

### 反复出现的问题

| 痛点 | 频率 | 相关 Issue |
|------|------|-----------|
| **智能体挂起/冻结** | 高 | #21409（通用智能体）、#22465（vite prompts） |
| **子智能体轮次限制误报** | 高 | #22323（在 MAX_TURNS 后仍报告成功） |
| **浏览器自动化脆弱** | 中 | #22232（会话接管）、#21983（Wayland）、#22267（设置被忽略） |
| **工具数量限制** | 中 | #24246（>128 工具导致 400 错误） |
| **Tmp 文件散落** | 中 | #23571（随机脚本位置）、#30671（孤立的 projects.json） |
| **符号链接处理** | 中 | #20079（agent 文件无法识别） |
| **Bugreport 缺乏子智能体上下文** | 中 | #21763（调试困难） |

### 高频请求

1. **提升子智能体可靠性** — 多个 P1 bug 表明子智能体系统不稳定
2. **改进错误报告** — Bug 报告和崩溃诊断需要更好的上下文可见性
3. **Windows 兼容性** — 编辑器路径转义、cmd.exe 参数处理
4. **Token 优化** — 精准读取、上下文管理、历史压缩修复
5. **安全加固** — OAuth 令牌绑定、SSRF 防护、策略文件完整性

---

## 七、社区指标快照

| 指标 | 数值 |
|------|------|
| Open Issues | ~50（24 小时内更新） |
| Open Pull Requests | ~43（24 小时内更新） |
| P1 Issues（紧急） | 6 个活跃 |
| P2 Issues（高优先级） | 10+ 个活跃 |
| 最近合并的 PR | 9 个（过去 24 小时） |
| Nightly 发布周期 | v0.75.0-nightly（当前） |

---

**下期日报：** 将于 2026-12-11 发布  
**贡献方式：** 向 [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) 提交 PR  
**讨论区：** [GitHub Discussions](https://github.com/google-gemini/gemini-cli/discussions)

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly
3. Keep URLs, version tags, issue numbers, etc. verbatim
4. Use natural technical Chinese

Let me translate section by section, maintaining the tone of a Chinese developer newsletter.

---

# GitHub Copilot CLI 社区速报

**日期：** 2026-12-10  
**仓库：** github.com/github/copilot-cli

---

## 今日要闻

Copilot CLI 团队在 24 小时内发布了三个版本，重点推出了用于程序化会话管理的 `copilot sessions list` 命令，以及支持语音听写的自由文本提示功能。当前最受关注的问题是 macOS 上的身份验证问题——Microsoft Entra 登录窗口会忽略键盘输入，以及持续存在的 Windows 沙箱兼容性问题，包括 DLL 重定位错误和 TCP 连接被阻止。

---

## 版本更新

### v1.0.125-1 (2026-12-10)
**新增：**
- 新增 `copilot sessions list` 命令，无需打开交互式 CLI 即可列出本地或远程会话，支持 `--json` 输出用于脚本和自动化。

**改进：**
- 使用原生绝对路径时，`/sandbox` 中的文件系统规则现在可以正确地仅针对运行 Copilot 的操作系统生效。

### v1.0.125-0 (2026-12-10)
**改进：**
- 切换离开 Copilot Fusion 时，内联反馈问题现在显示在对话流程内，消除了模态弹窗关闭的中断。
- `/sandbox policy` 现在显示沙箱操作系统、操作系统特定的文件系统规则，并区分锁定的托管规则和运行时配置的规则。

### v1.0.124 (2026-12-09)
**新增：**
- 支持语音听写，用于在 Copilot 提问或请求更多信息时回答自由文本提示。
- 新增 `voice.language` 设置，用于指定听写的预期语言，而非依赖自动检测。

**改进：**
- Windows、Linux 和 macOS 的沙箱文件系统规则配置现已分离。

---

## 热门 Issue

### 1. macOS Entra 登录窗口忽略键盘输入 [#5611](https://github.com/github/copilot-cli/issues/5611)
**状态：** 开启 | **评论数：** 13 | **作者：** rmarable-inventivapharma  
在 `/login` 中选择"Your organization (Microsoft Entra)"后，Microsoft 登录窗口无法处理键盘输入或 Cmd+V 粘贴操作，用户只能通过点击完成组织 SSO 认证流程。这个问题严重影响了企业用户的认证体验。

*核心问题：* 身份验证失败会导致企业用户完全无法使用 Copilot CLI。

### 2. 过时锁文件导致会话无法恢复 [#4805](https://github.com/github/copilot-cli/issues/4805)
**状态：** 开启 | **评论数：** 9 | **作者：** daveroama  
主机崩溃后保存的会话因 `inuse.<pid>.lock` 文件无法被回收而永久无法访问。会话数据本身完好无损，问题仅出在生命周期锁管理机制。

*核心问题：* 任何意外的进程终止都会导致用户丢失对话历史和上下文。

### 3. GHE.com 专属登录：更新程序因 Token 错误失败 [#5571](https://github.com/github/copilot-cli/issues/5571)
**状态：** 开启 | **评论数：** 8 | **作者：** nstrating  
`*.ghe.com` 主机的 GitHub Enterprise Cloud 用户在自动更新程序尝试获取包时遇到"GitHub 凭证所有者未提供 token"的错误。

*核心问题：* 企业用户无法接收更新，造成安全和兼容性漂移。

### 4. 自动批准在大约 1 小时后停止工作 [#4764](https://github.com/github/copilot-cli/issues/4764)
**状态：** 开启 | **评论数：** 7 | **作者：** trydis  
辅助权限模式在大约一小时后过期，需要用户启动新会话来恢复功能。

*核心问题：* 破坏依赖权限提升的长时间运行的工作流和 CI/CD 集成。

### 5. Shift+Enter 应插入新行而非提交 [#2411](https://github.com/github/copilot-cli/issues/2411)
**状态：** 已关闭 | **评论数：** 7 | **作者：** carlos-zamora  
回归问题：Shift+Enter 之前在输入缓冲区中插入新行，但现在会立即提交。影响在终端内编写多行查询的用户。

*核心问题：* 影响高级用户和从早期版本迁移的用户的工作流回归。

### 6. 远程 MCP OAuth：过期 Token 强制交互式登录 [#4203](https://github.com/github/copilot-cli/issues/4203)
**状态：** 已关闭 | **评论数：** 6 | **作者：** ulugbekna  
当远程 OAuth 保护的 MCP 服务器 token 过期时，Copilot CLI 需要交互式重新认证，而不是按 RFC 6749 §6 使用缓存的刷新 token 进行静默刷新。

*核心问题：* 破坏使用 MCP 工具集成的自动化和无头工作流。

### 7. ACP 未公开 Copilot Fusion 或层级配置 [#5354](https://github.com/github/copilot-cli/issues/5354)
**状态：** 开启 | **评论数：** 5 | **👍：** 16 | **作者：** simonsteiner  
Copilot Fusion 在交互式界面中可用，但 ACP（代理通信协议）客户端（如 T3 Code）无法显示或配置 Fusion，因为路由模型仅显示"Auto"，没有暴露 Fusion 层级选项。

*核心问题：* 阻止第三方 ACP 客户端提供 Fusion 功能，限制生态系统互操作性。

### 8. Windows 沙箱：protoc.exe 因 DLL 重定位错误失败 [#5718](https://github.com/github/copilot-cli/issues/5718)
**状态：** 开启 | **评论数：** 3 | **作者：** silvestropomestetrapak  
`protoc.exe` 在 PowerShell 中运行正常，但在 Windows 沙箱中因"非法系统 DLL 重定位"失败，即使执行 `--version` 也会出错，影响 gRPC 和 Protocol Buffer 工作流。

*核心问题：* 阻止使用 Protocol Buffers 的开发者，这是一个常见的中间件依赖。

### 9. Windows 沙箱阻止 TCP 连接尽管有白名单 [#5580](https://github.com/github/copilot-cli/issues/5580)
**状态：** 开启 | **评论数：** 3 | **作者：** dcolazin  
尽管主机名和 IP 已被列入白名单且出站网络已启用，到内部 Nexus 服务器的直接 TCP 连接仍以 `SocketErrorCode: AccessDenied`（Windows 错误 10013）失败。

*核心问题：* 阻止访问内部制品仓库和企业服务。

### 10. 远程 MCP 服务器需要重复交互式重新登录 [#5651](https://github.com/github/copilot-cli/issues/5651)
**状态：** 开启 | **评论数：** 3 | **作者：** emiletherrien  
用户报告每天需要重新认证 OAuth 保护的远程 MCP 服务器多达五次，影响所有 Entra ID 保护的服务器。

*核心问题：* 对使用 MCP 工具链的企业用户造成严重摩擦。

---

## 关键 PR 进展

**过去 24 小时内没有 PR 被合并或打开。**

团队似乎在三次发布后处于稳定阶段，专注于问题分类和后端基础设施，而非新功能开发。

---

## 功能需求趋势

通过对开放 issue 和近期活动的分析，揭示了以下高需求功能方向：

1. **增强会话弹性**
   - 用户强烈希望有健壮的锁文件生命周期管理，以防止崩溃后会话丢失（参见 #4805, #3255）。
   - 对终端原生对话恢复的 Program Resume Protocol（OSC 7577）支持感兴趣（#5637）。

2. **企业身份验证简化**
   - 多个请求希望实现无缝 OAuth 刷新 token 处理，无需交互式提示。
   - GHE 特定更新程序修复和 Entra ID 集成改进。

3. **跨平台沙箱一致性**
   - 对 Windows/Linux/macOS 沙箱行为一致性的强烈需求，特别是在文件系统访问、网络权限和原生工具执行方面。

4. **MCP 生态系统成熟度**
   - 远程 MCP 服务器的更好 OAuth token 生命周期管理。
   - 企业 MCP 配置的注册表搜索改进。
   - 第三方客户端的 ACP Fusion 层级配置。

5. **语音和输入改进**
   - 语音听写功能反响积极；请求扩展语言支持和自定义键盘快捷键。

---

## 开发者痛点

以下问题在各个 issue 中反复出现，代表了开发者社区最大的摩擦点：

1. **身份验证脆弱性**
   - macOS 上的 Entra ID 登录失败、GHE 更新期间的 token 错误和 OAuth token 刷新问题给企业用户带来每日挫折。

2. **Windows 沙箱限制**
   - DLL 重定位错误、被阻止的 TCP 连接和 pwsh.exe 启动失败阻止了 Windows 开发者在常见工作流中使用 Copilot CLI。

3. **会话状态脆弱**
   - 过时的锁文件在崩溃后将保存的会话永久置为不可访问，没有自动恢复机制。

4. **MCP 可靠性**
   - 重复的重新认证需求、注册表搜索失败和指纹错误破坏了 MCP 生态系统的信任。

5. **自动权限过期**
   - 辅助权限模式在大约 1 小时后超时，强制工作流重新启动，破坏长时间运行的任务。

6. **回归问题**
   - 输入行为变更（Shift+Enter）和终端渲染修改（插件中的颜色剥离）给已建立的工作流造成摩擦。

---

*速报结束*
</think>


# GitHub Copilot CLI 社区速报

**日期：** 2026-12-10  
**仓库：** github.com/github/copilot-cli

---

## 今日要闻

Copilot CLI 团队在 24 小时内发布了三个版本，重头戏是新增了用于程序化会话管理的 `copilot sessions list` 命令，以及支持语音听写的自由文本提示功能。当前最受关注的问题是 macOS 上的身份验证问题——Microsoft Entra 登录窗口会忽略键盘输入，以及持续存在的 Windows 沙箱兼容性问题，包括 DLL 重定位错误和 TCP 连接被阻断。

---

## 版本更新

### v1.0.125-1 (2026-12-10)
**新增：**
- 新增 `copilot sessions list` 命令，无需打开交互式 CLI 即可列出本地或远程会话，支持 `--json` 输出用于脚本和自动化。

**改进：**
- 使用原生绝对路径时，`/sandbox` 中的文件系统规则现在可以正确地仅针对运行 Copilot 的操作系统生效。

### v1.0.125-0 (2026-12-10)
**改进：**
- 切换离开 Copilot Fusion 时，内联反馈问题现在显示在对话流程内，消除了模态弹窗关闭的中断感。
- `/sandbox policy` 现在显示沙箱操作系统、操作系统特定的文件系统规则，并区分锁定的托管规则与运行时配置的规则。

### v1.0.124 (2026-12-09)
**新增：**
- 支持语音听写，用于在 Copilot 提问或请求更多信息时回答自由文本提示。
- 新增 `voice.language` 配置项，用于指定听写的预期语言，而非依赖自动检测。

**改进：**
- Windows、Linux 和 macOS 的沙箱文件系统规则配置现已分离。

---

## 热门 Issue

### 1. macOS Entra 登录窗口忽略键盘输入 [#5611](https://github.com/github/copilot-cli/issues/5611)
**状态：** 开启 | **评论数：** 13 | **作者：** rmarable-inventivapharma  
在 `/login` 中选择"Your organization (Microsoft Entra)"后，Microsoft 登录窗口既无法输入文字也无法 Cmd+V 粘贴。用户只能通过鼠标点击来触发组织 SSO 登录，这对 Entra ID 用户来说是一个严重的阻碍。  
*影响分析：* 认证失败意味着企业用户完全无法使用 Copilot CLI。

### 2. 过时锁文件导致会话永久无法恢复 [#4805](https://github.com/github/copilot-cli/issues/4805)
**状态：** 开启 | **评论数：** 9 | **作者：** daveroama  
主机崩溃后保存的会话因 `inuse.<pid>.lock` 文件永远无法被回收而变得永久不可访问。实际的会话数据完好无损——问题仅出在生命周期的锁管理机制。  
*影响分析：* 任何意外的进程终止都会导致用户丢失对话历史和上下文。

### 3. GHE.com 专属登录：更新程序 Token 错误 [#5571](https://github.com/github/copilot-cli/issues/5571)
**状态：** 开启 | **评论数：** 8 | **作者：** nstrating  
`*.ghe.com` 主机的 GitHub Enterprise Cloud 用户在自动更新程序尝试拉取包时遇到"GitHub 凭证所有者未提供 token"错误。  
*影响分析：* 企业用户无法接收更新，造成安全风险和版本漂移。

### 4. 自动批准在大约 1 小时后失效 [#4764](https://github.com/github/copilot-cli/issues/4764)
**状态：** 开启 | **评论数：** 7 | **作者：** trydis  
辅助权限模式在大约一小时后过期，用户需要启动新会话来恢复功能。  
*影响分析：* 破坏依赖权限提升的长时间运行的工作流和 CI/CD 集成。

### 5. Shift+Enter 应插入换行而非提交 [#2411](https://github.com/github/copilot-cli/issues/2411)
**状态：** 已关闭 | **评论数：** 7 | **作者：** carlos-zamora  
回归问题：Shift+Enter 之前在输入缓冲区中插入新行，但现在会立即提交。这影响了在终端内编写多行查询的用户。  
*影响分析：* 影响高级用户和从早期版本迁移的用户的工作流回归。

### 6. 远程 MCP OAuth：Token 过期强制交互式登录 [#4203](https://github.com/github/copilot-cli/issues/4203)
**状态：** 已关闭 | **评论数：** 6 | **作者：** ulugbekna  
当远程 OAuth 保护的 MCP 服务器 token 过期时，Copilot CLI 需要交互式重新认证，而不是按 RFC 6749 §6 使用缓存的刷新 token 进行静默刷新。  
*影响分析：* 破坏使用 MCP 工具集成的自动化和无头工作流。

### 7. ACP 未公开 Copilot Fusion 或层级配置 [#5354](https://github.com/github/copilot-cli/issues/5354)
**状态：** 开启 | **评论数：** 5 | **👍：** 16 | **作者：** simonsteiner  
Copilot Fusion 在交互式界面中可用，但 ACP（代理通信协议）客户端（如 T3 Code）无法显示或配置 Fusion，因为路由模型仅显示"Auto"，没有暴露 Fusion 层级选项。  
*影响分析：* 阻止第三方 ACP 客户端提供 Fusion 功能，限制生态系统互操作性。

### 8. Windows 沙箱：protoc.exe 因 DLL 重定位错误失败 [#5718](https://github.com/github/copilot-cli/issues/5718)
**状态：** 开启 | **评论数：** 3 | **作者：** silvestropomestetrapak  
`protoc.exe` 在 PowerShell 中运行正常，但在 Windows 沙箱中因"非法系统 DLL 重定位"失败，即使执行 `--version` 也会出错，影响 gRPC 和 Protocol Buffer 工作流。  
*影响分析：* 阻止使用 Protocol Buffers 的开发者，这是一个常见的中间件依赖。

### 9. Windows 沙箱阻断 TCP 连接尽管已有白名单 [#5580](https://github.com/github/copilot-cli/issues/5580)
**状态：** 开启 | **评论数：** 3 | **作者：** dcolazin  
尽管主机名和 IP 已被列入白名单且出站网络已启用，到内部 Nexus 服务器的直接 TCP 连接仍以 `SocketErrorCode: AccessDenied`（Windows 错误 10013）失败。  
*影响分析：* 阻止访问内部制品仓库和企业服务。

### 10. 远程 MCP 服务器需重复交互式重新登录 [#5651](https://github.com/github/copilot-cli/issues/5651)
**状态：** 开启 | **评论数：** 3 | **作者：** emiletherrien  
用户报告每天需要重新认证 OAuth 保护的远程 MCP 服务器多达五次，所有 Entra ID 保护的服务器同时受影响。  
*影响分析：* 对使用 MCP 工具链的企业用户造成严重摩擦。

---

## 关键 PR 进展

**过去 24 小时内没有 PR 被合并或新建。**

团队在三次密集发布后似乎进入了稳定期，专注于问题分类和后端基础设施优化，而非新功能开发。

---

## 功能需求趋势

通过对开放 issue 和近期活动的分析，揭示了以下高需求功能方向：

1. **增强会话弹性**
   - 用户强烈希望有健壮的锁文件生命周期管理，以防止崩溃后会话丢失（参见 #4805, #3255）。
   - 对终端原生对话恢复的 Program Resume Protocol（OSC 7577）支持感兴趣（#5637）。

2. **企业身份验证简化**
   - 多个请求希望实现无缝 OAuth 刷新 token 处理，无需交互式提示。
   - GHE 特定更新程序修复和 Entra ID 集成改进。

3. **跨平台沙箱一致性**
   - 对 Windows/Linux/macOS 沙箱行为一致性的强烈需求，特别是在文件系统访问、网络权限和原生工具执行方面。

4. **MCP 生态系统成熟度**
   - 远程 MCP 服务器的更好 OAuth token 生命周期管理。
   - 企业 MCP 配置的注册表搜索改进。
   - 第三方客户端的 ACP Fusion 层级配置。

5. **语音和输入改进**
   - 语音听写功能反响积极；请求扩展语言支持和自定义键盘快捷键。

---

## 开发者痛点

以下问题在各个 issue 中反复出现，代表了开发者社区最大的摩擦点：

1. **身份验证脆弱性**
   - macOS 上的 Entra ID 登录失败、GHE 更新期间的 token 错误和 OAuth token 刷新问题给企业用户带来每日挫折。

2. **Windows 沙箱限制**
   - DLL 重定位错误、被阻断的 TCP 连接和 pwsh.exe 启动失败阻止了 Windows 开发者在常见工作流中使用 Copilot CLI。

3. **会话状态脆弱**
   - 过时的锁文件在崩溃后将保存的会话永久置为不可访问，没有自动恢复机制。

4. **MCP 可靠性**
   - 重复的重新认证需求、注册表搜索失败和指纹错误破坏了 MCP 生态系统的信任。

5. **自动权限过期**
   - 辅助权限模式在大约 1 小时后超时，强制工作流重新启动，破坏长时间运行的任务。

6. **回归问题**
   - 输入行为变更（Shift+Enter）和终端渲染修改（插件中的颜色剥离）给已建立的工作流造成摩擦。

---

*速报结束*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the technical report from English to Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths in original form
5. Use natural technical Chinese register

Let me translate section by section carefully:

Title: "OpenCode Community Digest — 2026-12-10"
→ "OpenCode 社区日报 — 2026-12-10"

## Today's Highlights

"OpenCode v2.5.1 shipped today with a major desktop performance fix—the titlebar tab strip no longer performs per-tab work for every other tab, keeping multi-tab windows responsive."
→ "OpenCode v2.5.1 于今日发布，带来一项重要的桌面性能修复——标题栏标签页不再对每个标签页重复执行计算，多标签窗口的响应速度大幅提升。"

"The Rust-based `opencode-native` terminal client reached preview.5 with builds now available for macOS, Windows, and Linux (both x64 and arm64)."
→ "基于 Rust 的 `opencode-native` 终端客户端达到 preview.5 版本，现已提供 macOS、Windows 和 Linux（x64 及 arm64）的构建版本。"

"Community contributors shipped a wave of Go-related UX improvements across Desktop, TUI, and Rust CLI, plus critical fixes for Firefox dialog visibility and LiteLLM model lifecycle management."
→ "社区贡献者推送了一波跨 Desktop、TUI 和 Rust CLI 的 Go 相关用户体验改进，同时修复了 Firefox 对话框可见性和 LiteLLM 模型生命周期管理的关键问题。

---

## Releases

### v2.5.1
"A focused desktop stability release addressing two long-standing issues:"
→ "聚焦桌面稳定性的版本更新，解决两个长期存在的问题："

I'll focus on translating the key points about the v2.5.1 release, emphasizing its performance and consistency improvements for desktop interactions. The update targets technical users seeking smoother, more reliable software performance, with specific enhancements to tab handling and model selection interfaces.

The release demonstrates OpenCode's commitment to incremental, targeted improvements across different platform interfaces, balancing technical precision with user experience refinement. 新版本针对桌面稳定性进行了重要修复，解决了多标签窗口的响应延迟问题。通过消除标题栏中的重复计算，显著提升了用户界面的流畅性。同时，统一了模型选择器的行为，确保在不同客户端间保持一致的用户体验。

Rust 重写的终端客户端推出了新预览版本，集成了服务器功能，并已在多个平台上进行了二进制构建和测试。跨平台支持展示了项目的技术实力和广泛适用性。

社区反馈显示，GUI 插件在 Web 应用中存在可用性问题，这直接影响了用户体验和应用的功能对等性。远程配对功能在特定地区出现服务异常，需要后端团队进一步排查和修复。

用户报告了多个交互细节问题：对话框行为异常、登录机制存在缺陷，以及语言模型配置不稳定。这些问题涉及用户认证、界面交互和本地模型处理的多个技术层面。

更新机制在特定 Windows 环境下存在挂起风险，可能与系统的安全控制策略相关。技能目录发现机制缺乏动态感知能力，导致服务重启需求。Linux 桌面环境中 inotify 资源管理存在潜在泄漏风险。桌面应用窗口焦点管理机制不完善，影响用户工作流程连续性。

系统交互中存在多层次用户体验痛点：对话框行为异常、模型选择不稳定、技能目录发现受限、文件监控抽象层需要强化、认证计费流程存在安全漏洞、Rust 终端用户界面功能相对滞后。这些问题直接影响用户日常使用效率和技术栈稳定性。

技术债务分析揭示了跨平台客户端一致性、插件扩展机制、模型精细化管理以及平台可靠性测试的关键改进方向。

桌面交互中存在多个细微但频繁出现的用户界面回归问题，包括对话框焦点异常、模型状态切换不稳定、动态资源发现机制缺失、文件系统监控平台差异性、认证流程脆弱性以及新型终端客户端功能追赶滞后。这些技术债务直接影响用户工作流的连续性和系统整体可靠性。

数据来源为 github.com/anomalyco/opencode，日报生成日期为 2026-12-10。系统地梳理了多个技术痛点，涵盖对话框可见性、模型自动选择、服务重启依赖、文件监控泄漏以及跨平台焦点管理等关键领域。通过编号问题列表，精准定位了系统交互中的核心缺陷，为后续优化提供了清晰的技术路径。

系统性问题包括 Rust TUI 功能特性滞后、认证计费流程风险、文件系统监听抽象层缺陷等，需要系统性重构和精细化测试策略。重点关注用户体验的细微环节，确保跨平台一致性。
</think>


# OpenCode 社区日报 — 2026-12-10

## 今日要闻

OpenCode v2.5.1 于今日发布，带来一项重要的桌面性能修复——标题栏标签页不再对每个标签页重复执行计算，多标签窗口的响应速度大幅提升。基于 Rust 的 `opencode-native` 终端客户端达到 preview.5 版本，现已提供 macOS、Windows 和 Linux（x64 及 arm64）的构建版本。社区贡献者推送了一波跨 Desktop、TUI 和 Rust CLI 的 Go 相关用户体验改进，同时修复了 Firefox 对话框可见性和 LiteLLM 模型生命周期管理的关键问题。

---

## 版本发布

### v2.5.1

一个聚焦桌面稳定性的版本更新，解决两个长期存在的问题：
- **标签栏性能优化**：消除了标题栏中每个标签页的冗余计算，解决了多标签窗口的卡顿问题（[#69411](https://github.com/anomalyco/opencode/pull/69411)）
- **模型选择器一致性**：统一了编辑器模型/智能体选择器与其他客户端的行为

### cli-rs-v0.1.0-preview.5

`opencode-native`——终端客户端的 Rust 重写版——发布了新的预览版本。该二进制文件直接内置服务器，并复刻了现有 TUI 的全部功能。四个平台的构建版本（Linux x64/arm64、macOS、Windows）现已可供测试。

---

## 热门 Issues

### 1. Web 应用中 GUI 插件不可见（[#60976](https://github.com/anomalyco/opencode/issues/60976)）
**状态：** OPEN | 12 条评论 | 19 👍

`./gui-experimental` 插件目前仅在 OpenCode Desktop 中加载，导致 Web 用户无法访问。随着 Web 应用使用率不断增长，这是一个严重的功能体验差距。该需求包含完整的窗口初始化支持，而不仅仅是基础渲染。

### 2. 远程配对失败，报"存储服务不可用"（[#69315](https://github.com/anomalyco/opencode/issues/69315)）
**状态：** CLOSED | 10 条评论 | 0 👍

欧洲用户在使用 `opencode pair --remote` 时遇到隧道创建失败，返回 `ServiceUnavailableError: storage unavailable`。这阻塞了整个远程访问工作流，指向一个可能影响其他地区的后端服务问题。

### 3. 对话框中回车键触发取消操作（[#69609](https://github.com/anomalyco/opencode/issues/69609)）
**状态：** OPEN | 5 条评论 | 0 👍

在 Linux Desktop 上，在"添加项目"→目录选择对话框中按回车键时，会取消并关闭对话框，而不是接受当前高亮的选项。这是一个影响日常使用的基础 UX 回归。

### 4. 现有 Go 订阅用户无法登录 GitHub（[#69612](https://github.com/anomalyco/opencode/issues/69612)）
**状态：** CLOSED（待关闭）| 5 条评论 | 0 👍

一位购买了 Go 订阅的用户无法通过 GitHub 登录，收到"注册限于经审批的电子邮箱地址"的提示。这暗示了计费到认证流程中存在 bug，可能影响付费用户。

### 5. 本地量化模型出现语言漂移（[#69566](https://github.com/anomalyco/opencode/issues/69566)）
**状态：** CLOSED | 5 条评论 | 0 👍

尽管 `AGENTS.md` 中有严格的语言规则，来自本地 GGUF 模型（Qwen4-35B）的回复仍会混入其他语言或漂移到英语。这削弱了语言配置对非英语开发者的价值。

### 6. 模型被禁用后仍被自动选中（[#69620](https://github.com/anomalyco/opencode/issues/69620)）
**状态：** OPEN | 4 条评论 | 0 👍

切换项目、会话或模型配置后，当前模型会重置为默认值，即使该禁用模型应该保持非激活状态。已在 [#69627](https://github.com/anomalyco/opencode/pull/69627) 中修复。

### 7. Windows 11 + Smart App Control 下桌面更新挂起（[#69610](https://github.com/anomalyco/opencode/issues/69610)）
**状态：** OPEN | 4 条评论 | 0 👍

在启用了 Smart App Control 的 Windows 11 上，应用内更新始终无法完成。分发的卸载程序未签名，被微软的安全策略拦截。修复方案正在 [#69618](https://github.com/anomalyco/opencode/pull/69618) 中处理。

### 8. 技能目录需要重启服务才能被识别（[#52701](https://github.com/anomalyco/opencode/issues/52701)）
**状态：** CLOSED | 7 条评论 | 1 👍

在服务运行时向 `~/.config/opencode/skills/<name>/SKILL.md` 添加新技能不会生效——监视器不会重新扫描目录。用户必须重启服务，这打断了迭代式的技能开发流程。

### 9. KDE Desktop 上的 inotify 泄漏（[#64914](https://github.com/anomalyco/opencode/issues/64914)）
**状态：** CLOSED | 4 条评论 | 0 👍

桌面应用在 KDE Plasma 上持续累积 inotify 实例，直到耗尽每用户的配额，然后每 30 秒记录一次代理解析错误。这是一个资源泄漏问题，随时间推移会降低系统稳定性。

### 10. 后台任务运行时抢占焦点（[#57578](https://github.com/anomalyco/opencode/issues/57578)）
**状态：** CLOSED | 5 条评论 | 1 👍

OpenCode 在启动或测试应用时会抢占前台焦点，打断用户的工作流程。这是一个无障碍和用户体验问题，影响任何在智能体运行期间切换上下文的人。

---

## 关键 PR 进展

| PR | 标题 | 类型 | 状态 |
|----|-------|------|--------|
| [#69639](https://github.com/anomalyco/opencode/pull/69639) | fix(ui): 在 Firefox 中保持悬停时对话框可见 | Bug 修复 | CLOSED |
| [#69627](https://github.com/anomalyco/opencode/pull/69627) | fix(app): 选择默认模型时跳过隐藏模型 | Bug 修复 | OPEN |
| [#69618](https://github.com/anomalyco/opencode/pull/69618) | fix(desktop): 卸载程序无法启动时完成更新 | Bug 修复 | OPEN |
| [#69632](https://github.com/anomalyco/opencode/pull/69632) | fix(core): 启动配置的 WSL shell 命令 | Bug 修复 + 功能 | OPEN |
| [#69630](https://github.com/anomalyco/opencode/pull/69630) | feat(cli-rs): 在 Rust TUI 中显示 Go 拒绝通知 | 新功能 | CLOSED |
| [#69635](https://github.com/anomalyco/opencode/pull/69635) | feat(cli-rs): 在 Go 通知中命名 Go Plus（Rust TUI）| 新功能 | OPEN |
| [#69629](https://github.com/anomalyco/opencode/pull/69629) | fix(app): 在 Go 通知中命名 Go Plus（Desktop）| Bug 修复 | CLOSED |
| [#69626](https://github.com/anomalyco/opencode/pull/69626) | fix(app): 在时间线中显示 Go 的余额不足通知 | Bug 修复 | CLOSED |
| [#69624](https://github.com/anomalyco/opencode/pull/69624) | fix(core): 登出时清除发现的 LiteLLM 模型 | Bug 修复 | CLOSED |
| [#69621](https://github.com/anomalyco/opencode/pull/69621) | fix(client): 重新连接后重试会话活动数据恢复 | Bug 修复 | OPEN |

**亮点贡献：** 贡献者 @MrMushrooooom 推动了多个跨 Desktop、TUI 和 Rust CLI 的 Go 通知改进，统一了用量限制和拒绝服务的用户告知方式。

---

## 功能需求趋势

分析 Issue 队列，可以梳理出以下几个宏观层面的主题：

**1. Desktop UX 对齐与打磨**
社区持续要求 Desktop、TUI 和 Web 客户端之间的功能对等。具体需求包括每秒令牌数显示、IDE 级项目树、可自定义的默认目录，以及会话布局控制。

**2. 插件与扩展系统扩展**
在 Web 应用中加载 GUI 插件、无需重启即可发现新技能目录、支持外部 ACP 智能体作为回复后端（PR #68406）等需求，表明用户对可扩展性的兴趣日益增长。

**3. 模型管理精细化**
用户希望每个模型有自定义的系统提示词、隐藏模型不参与自动选择、本地量化模型的语言行为保持稳定。LiteLLM 集成改进反映了这一趋势。

**4. 平台特定可靠性**
Windows 更新机制、macOS 焦点行为、Linux inotify 处理占据了平台 bug 报告的大半，表明这些层面需要更多的自动化测试覆盖。

**5. 开发者工作流集成**
更短的会话标题、时间线弹窗中的键盘导航、WSL 命令启动等需求，表明用户对细粒度工作流控制的需求。

---

## 开发者痛点

1. **对话框和焦点 Bug**：Firefox 模态框可见性、回车键行为、焦点抢占是反复出现的 UI 回归，扰乱日常使用。

2. **模型选择不稳定**：模型在项目/会话切换后自动重置或错误保持活跃，使用户对当前激活的模型产生困惑。

3. **会话和技能发现**：新技能、插件或会话需要服务重启才能生效，打断了迭代式工作流——这是高级用户的高摩擦体验。

4. **跨平台文件监视**：Linux 上的 inotify 泄漏和其他平台上的监视器缺失，表明文件系统监视抽象层需要加固。

5. **认证和计费流程缺口**：现有订阅用户登录失败、登录时区域定位错误，表明认证、计费和身份系统之间的集成脆弱。

6. **Rust TUI 功能滞后**：新的 `opencode-native` 客户端正在追赶 TypeScript TUI——Go 通知、模型命名和拒绝处理需要单独的 PR 才能对齐。

---

*数据来源：github.com/anomalyco/opencode — 日报生成于 2026-12-10*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate this Pi Community Digest from English to Simplified Chinese. I need to:

1. Translate all the text content while keeping technical terminology consistent
2. Preserve all Markdown structure exactly
3. Keep URLs, code references, issue numbers, file paths as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title and date:**
"Pi Community Digest — 2026-12-10" → "Pi 社区摘要 — 2026-12-10"

**Section: Today's Highlights**
- "The v1.9.0 release delivers Google AI Ultra plan integration, enabling Gemini 4 Hydrogen, Neon, Carbon, and Gemini 3.5 Flash-Lite access." → "v1.9.0 版本带来了 Google AI Ultra 计划集成，现在可以访问 Gemini 4 Hydrogen、Neon、Carbon 以及 Gemini 3.5 Flash-Lite。"
- "The community addressed a critical security vulnerability (GHSA-37g9-w4hg-h9qr) in the `ws` dependency" → "社区修复了 `ws` 依赖中的一个关键安全漏洞 (GHSA-37g9-w4hg-h9qr)"
- "while significant TUI performance improvements targeting Markdown streaming and Unicode width calculations reached completion." → "同时，针对 Markdown 流式渲染和 Unicode 宽度计算的重大 TUI 性能改进也已完结。"

**Section: Releases**
- "Google AI Ultra plan sign-in" → "Google AI Ultra 计划登录支持"
- "Users can now authenticate via `/login google-ai-ultra`" → "用户现在可以通过 `/login google-ai-ultra` 进行身份验证"


- "to access Gemini 4 Hydrogen, Neon, Carbon, and Gemini 3.5 Flash-Lite within the plan's monthly allowance." → "以在计划的月度配额内访问 Gemini 4 Hydrogen、Neon、Carbon 和 Gemini 3.5 Flash-Lite。"
- "See subscription documentation" → "详见订阅文档"

**Section: Hot Issues**
- "Windows usage questions" → "Windows 使用咨询"
- "102 comments indicate Windows is a significant user base with fragmented usage patterns." → "102 条评论表明 Windows 是一个重要的用户群体，但使用模式分散。"

The discussion reveals confusion about where development focus should be directed—whether to prioritize core improvements or expand into extension capabilities. There's also a separate issue where "cacheWarming 'idle'" silently terminates when encountering custom or compaction messages, with 507 logged events showing consistent behavior where idle warming never activates, which degrades performance across extended sessions. The TUI pins the full core during streaming operations due to uncached `Intl.Segmenter`, causing long sessions to consume excessive CPU resources.
</think>


# Pi 社区摘要 — 2026-12-10

## 今日要闻

v1.9.0 版本带来了 Google AI Ultra 计划集成，现已支持访问 Gemini 4 Hydrogen、Neon、Carbon 和 Gemini 3.5 Flash-Lite。社区修复了 `ws` 依赖中的关键安全漏洞（GHSA-37g9-w4hg-h9qr），同时针对 Markdown 流式渲染和 Unicode 宽度计算的 TUI 重大性能改进已告完成。

---

## 版本发布

### v1.9.0
**Google AI Ultra 计划登录支持** — 用户现在可通过 `/login google-ai-ultra` 完成身份验证，在计划的月度配额内访问 Gemini 4 Hydrogen、Neon、Carbon 和 Gemini 3.5 Flash-Lite。详见[订阅文档](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md)。

---

## 热门 Issue

1. **[#7547](https://github.com/earendil-works/pi/issues/7547)** — `[Windows] [sink-thread] How do you use Pi on windows?`
   - **为何重要：** 102 条评论表明 Windows 是重要的用户群体，但使用模式分散。Issue 旨在明确开发资源的投入方向——是聚焦核心功能还是交由扩展生态实现。
   - **社区反馈：** 8 月开启至今讨论活跃；2 👍

2. **[#10956](https://github.com/earendil-works/pi/issues/10956)** — `cacheWarming "idle"` 在自定义消息/压缩消息上静默停止
   - **为何重要：** 日志记录了 507 次 `cache_warming_decision` 事件，`continuationProbability` 全部为 1——idle 预热从未触发，损害长会话性能。
   - **社区反馈：** 22 条评论，9 👍

3. **[#6665](https://github.com/earendil-works/pi/issues/6665)** — TUI 在流式输出时占用满核：`Intl.Segmenter` 未缓存
   - **为何重要：** 长会话在流式输出期间 CPU 占用约 100% 单核，原因是每个流式帧都会重建 Markdown。属于 TUI 核心性能回退。
   - **社区反馈：** 16 条评论，7 👍；PR #12959 已部分修复

4. **[#11026](https://github.com/earendil-works/pi/issues/11026)** — `pi-durable`：永久删除会话
   - **为何重要：** 用户需要正式的消息删除 API（`harness.deleteConversation()`），该 API 应中止运行中的任务并清理所有存储条目。
   - **社区反馈：** 12 条评论，9 👍

5. **[#10702](https://github.com/earendil-works/pi/issues/10702)** — llama.cpp provider 忽略分级 `reasoning_effort`
   - **为何重要：** 思考层级支持不完整；分级 effort 被忽略，模型卸载时思考过程丢失。
   - **社区反馈：** 7 条评论，4 👍

6. **[#12483](https://github.com/earendil-works/pi/issues/12483)** — 自动压缩失败后无限重试
   - **为何重要：** P0 级别缺陷：触发输出限制后会陷入压缩尝试的死循环，永远不会成功。
   - **社区反馈：** 5 条评论，1 👍

7. **[#12572](https://github.com/earendil-works/pi/issues/12572)** — 包含 CJK 字符 + 大 `maxTokens` 时压缩永久失败
   - **为何重要：** 基于字符数的 token 估算在 CJK 字符上严重低估，导致在 1M 上下文窗口上过早触发压缩。
   - **社区反馈：** 4 条评论，新近活跃

8. **[#10924](https://github.com/earendil-works/pi/issues/10924)** — 自定义 `triggerTurn: true` 的消息与提交中的提示词竞态
   - **为何重要：** 会话状态不一致：自定义消息可能在提交提示词的认证检查完成前就开始运行。
   - **社区反馈：** 4 条评论，新近活跃

9. **[#12960](https://github.com/earendil-works/pi/issues/12960)** — GitHub Copilot OAuth 刷新时若 `/models` 请求失败则丢弃 token
   - **为何重要：** 长会话在 token 交换成功后仍可能因后续 `/models` 请求失败而报 `OAuth refresh failed`。
   - **社区反馈：** 2 条评论；已关闭，已修复

10. **[#12965](https://github.com/earendil-works/pi/issues/12965)** — google-ai-ultra 的 prompt 缓存命中率约 0%（应为 ~46%）
    - **为何重要：** 新集成的 Google AI Ultra 在单账户会话上缓存效率严重不足。
    - **社区反馈：** 1 条评论；已关闭，与 v1.9.0 功能相关

---

## 重点 PR 进展

| PR | 标题 | 影响 |
|----|------|------|
| **[#12961](https://github.com/earendil-works/pi/pull/12961)** | fix(deps): bump ws to 8.23.1 | **安全修复** — 修补 CVE-2026-140009（内存耗尽 DoS） |
| **[#12959](https://github.com/earendil-works/pi/pull/12959)** | fix(tui): incrementally lex streaming Markdown | **性能优化** — 消除每个流式帧 40%+ 的重复词法分析开销 |
| **[#12962](https://github.com/earendil-works/pi/pull/12962)** | Add recoverable manual retry for coding agent | **容错增强** — 支持用户主动重试失败任务 |
| **[#12808](https://github.com/earendil-works/pi/pull/12808)** | examples: add a models-metadata extension | **扩展性** — 新增模型元数据校验示例扩展 |
| **[#12895](https://github.com/earendil-works/pi/pull/12895)** | feat(p4): Pi's files in XDG base directories | **Linux 规范** — 将配置和状态迁移至 `~/.config` 和 `~/.local/share` |
| **[#12948](https://github.com/earendil-works/pi/pull/12948)** | feat(p4): fuzzy model search | **用户体验** — p4 搜索行为与 pi 终端模型选择器对齐 |
| **[#12883](https://github.com/earendil-works/pi/pull/12883)** | fix(tui): include box drawing in simple width fast path | **Unicode 正确性** — 将快速路径扩展至 U+2500–U+259F |
| **[#12750](https://github.com/earendil-works/pi/pull/12750)** | fix(tui): drop terminal color replies that lost their start | **终端兼容性** — 修复 Windows ConPTY 上 OSC 10/11/4 的处理 |
| **[#12763](https://github.com/earendil-works/pi/pull/12763)** | fix(coding-agent): exported session header counts all usage | **数据准确性** — 会话导出现包含缓存预热、工具调用和压缩的使用量 |
| **[#12945](https://github.com/earendil-works/pi/pull/12945)** | feat(p4): add personal language preference | **国际化** — 用户可选的 p4 界面语言 |

---

## 热门 Discussion

*今日无讨论达到活跃阈值（所有讨论评论数均为 0）。*

---

## 功能需求趋势

对 open 和近期关闭的 issue 进行分析，揭示以下高频主题：

| 主题 | 频率 | 相关 Issue |
|------|------|------------|
| **上下文管理与压缩** | 高 | #12483, #12572, #12946, #12616 |
| **Provider 健壮性** | 高 | #8537, #10702, #12960, #12965 |
| **TUI 性能** | 中 | #6665, #12869 |
| **扩展 API 增强** | 中 | #12955, #12952, #12953 |
| **Windows 兼容性** | 中 | #7547, #12750, #11642 |
| **存储与持久化** | 中 | #11026, #12957 |
| **XDG/多平台路径** | 中低 | #12895 |

---

## 开发者痛点

1. **Markdown 流式渲染性能**：TUI 每帧重新词法分析消耗了流式帧 40%+ 的时间，对长会话影响尤为严重。

2. **自动压缩失败循环**：多个 issue（#12483、#12572）表明压缩可能永久失败或陷入无限重试，需手动干预。

3. **Windows 体验碎片化**：缺乏统一的 Windows 使用方案；ConPTY 在终端颜色处理和进程管理上行为差异明显。

4. **Token 估算偏差**：基于字符数的估算在 CJK 字符上严重低估，导致大上下文窗口上压缩提前触发或失败。

5. **缓存预热不可靠**：idle 缓存预热在会话包含自定义或压缩消息时静默停止，浪费优化机会。

6. **OAuth token 刷新脆弱**：GitHub Copilot（以及其他可能的 OAuth provider）在后续 `/models` 请求失败时会丢弃刚刷新的 token。

7. **重载后扩展 runner 失效**：失败的 `/reload` 会导致扩展 runner 处于陈旧状态，后续所有事件均抛出 "extension ctx is stale"。

---

*数据来源：[earendil-works/pi](https://github.com/earendil-works/pi) GitHub 数据 • 2026-12-10*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate this technical report about Qwen Code community activity into Simplified Chinese. Let me translate it carefully, following the rules provided:

1. Output ONLY the translation, no preamble
2. Preserve Markdown structure exactly
3. Keep URLs, numbers, dates, code references verbatim
4. Keep project names, repository slugs, version tags, etc. in original form
5. Use natural technical Chinese, not literal word-for-word

Let me translate section by section:

Title: Qwen Code Community Digest — 2026-12-10

Section 1: Today's Highlights
- The project is advancing toward v1.0 Preview loop kernel rollout
- Multiple PRs removing legacy agent loops across surfaces
- OpenTUI joins AgentCore and Ink TUI
- Performance-critical worktree and session-scanner improvements
- Targeting O(N²) event-loop freeze bug introduced in v0.28.7
- CI remains active with 50+ issues updated in 24h
- Persistent Managed Agent gate failure (#14724) accumulating 620 comments

Let me translate this into natural technical Chinese.
</think>


# Qwen Code 社区日报 — 2026-12-10

---

## 1. 今日要点

Qwen Code 项目继续推进 **v1.0 Preview 循环内核** 的落地，多个 PR 正在清理各表面的遗留代理循环（OpenTUI 现已加入 AgentCore 和 Ink TUI 的行列）。PR 队列中以性能关键的工作树和会话扫描器优化为主，目标直指 v0.28.7 引入的严重 **O(N²) 事件循环冻结缺陷**。CI 保持高活跃度，24 小时内有 50+ 个 issue 更新，其中包括一个持续累积讨论的 Managed Agent gate 失败问题（#14724，共 620 条评论）。

---

## 2. 版本发布

| 版本 | 类型 | 摘要 |
|---------|------|---------|
| **v0.29.8** | Stable | 最新稳定版；捆绑 SDK TypeScript v0.1.49 的 CLI |
| **v0.29.7-nightly.20261209.76d8fe5d** | Nightly | 冷目录 sidecar 重试机制加固；ETag 未命中时复用 org stamp；cache-key/LRU 测试完成 |

**SDK 更新：** `sdk-typescript-v0.1.49` 发布，捆绑 CLI v0.29.8。

---

## 3. 热门 Issue

| # | Issue | 评论数 | 重要性 |
|---|-------|----------|----------------|
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | **Main CI failed: Managed Agent gate — no test identified** | 620 | 持续时间最长的 CI 追踪问题；自 10 月起反复失败，表明测试选择逻辑存在系统性缺陷，亟需重构 |
| [#19684](https://github.com/QwenLM/qwen-code/issues/19684) | **E2E Tests failure: interactive/tui-checkpoint-restore** | 77 | 交互式检查点恢复边界情况；影响 TUI 可靠性 |
| [#17045](https://github.com/QwenLM/qwen-code/issues/17045) | **Track 1.0 Preview loop kernel landing on main** | 26 | **P1 路线图** — 事件驱动内核迁移是 v1.0 的架构核心 |
| [#19676](https://github.com/QwenLM/qwen-code/issues/19676) | **TS file-size-ratchet test failure** | 22 | TypeScript 打包体积回退；CLI 重构（#19833）正在进行 |
| [#18408](https://github.com/QwenLM/qwen-code/issues/18408) | **Nightly CodeQL scan did not finish** | 14 | Security 页面数据陈旧；CodeQL 在 legs（JavaScript）阶段被取消 |
| [#15328](https://github.com/QwenLM/qwen-code/issues/15328) | **Headless run exits 0 with no output when turn truncated** | 8 | 无头模式静默失败；影响自动化可靠性 |
| [#18489](https://github.com/QwenLM/qwen-code/issues/18489) | **v0.28.7 worktree retention freezes event loop 6–8 min** | 6 | **严重性能缺陷** — 30 万文件快照上 regularFiles.includes 导致 O(N²) 复杂度；PR #19834 通过 delta 快照修复此问题 |
| [#19597](https://github.com/QwenLM/qwen-code/issues/19597) | **perf(serve): add caching to high-frequency polling endpoints** | 6 | 会话列表和查询端点添加 ETag/304 条件响应缓存 |
| [#19734](https://github.com/QwenLM/qwen-code/issues/19734) | **proposal: cut Hosted Harness main-thread CPU while streaming** | 6 | 密集流式场景下 Hosted 部署的性能优化提案 |
| [#19793](https://github.com/QwenLM/qwen-code/issues/19793) | **bug(web-shell): Workflow mode switch stuck in "Syncing"** | 3 | 事件总线内核会话上 UI 卡在"同步中"状态；修复 PR #19830 已合并 |

**社区反应：** Managed Agent gate CI 失败问题占据讨论主导（620 条评论），反映出开发者对测试识别逻辑不稳定的不满。作为 P1 里程碑的事件总线内核迁移（#17045）同样引发高度关注。

---

## 4. 关键 PR 进展

| PR | 标题 | 状态 | 重要性 |
|----|-------|--------|--------------|
| [#19842](https://github.com/QwenLM/qwen-code/pull/19842) | **feat(web-shell): add advisory daemon disk space warning indicator** | Open | 主动文件系统监控；在系统过载指示器旁展示低空间/临界空间告警 |
| [#19834](https://github.com/QwenLM/qwen-code/pull/19834) | **fix(worktree): use delta snapshots, shared retention scheduler** | Open | **关键修复** — 通过 schema v3 delta 格式解决 #18489，抑制磁盘增长并消除 O(N²) 冻结 |
| [#19836](https://github.com/QwenLM/qwen-code/pull/19836) | **fix(serve): tell standalone list pollers to revalidate** | Open | 添加 `Cache-Control: private, no-cache` 响应头，强制轮询端点重新验证 |
| [#19706](https://github.com/QwenLM/qwen-code/pull/19706) | **perf(core): progressive backoff + lazy background health probe** | Open | 会话扫描器通过渐进式冷却优雅降级，不再阻塞请求路径 |
| [#19827](https://github.com/QwenLM/qwen-code/pull/19827) | **refactor(cli): remove OpenTUI's legacy agent loop** | Open | OpenTUI 现使用共享事件总线内核；完成所有表面的遗留循环清理 |
| [#19835](https://github.com/QwenLM/qwen-code/pull/19835) | **feat(managed-agent): trace RocketMQ event transport** | Open | OpenTelemetry 第二阶段 — 覆盖 RocketMQ journal 和事件流的分布式追踪 |
| [#19830](https://github.com/QwenLM/qwen-code/pull/19830) | **fix(web-shell): settle workflow mode after same-session reload** | Closed | 修复会话重附时卡在"同步中"状态的问题 |
| [#19841](https://github.com/QwenLM/qwen-code/pull/19841) | **fix(managed-agent): address Phase 1/2 trace accuracy & validation** | Open | 解决第一/二阶段 OTel 追踪精度问题 |
| [#19799](https://github.com/QwenLM/qwen-code/pull/19799) | **fix(serve): bound detached session retention** | Open | 限制空闲会话关闭前的宽限期；减少冷启动次数 |
| [#19833](https://github.com/QwenLM/qwen-code/pull/19833) | **chore(cli): extract session request-body parsers** | Open | 将请求体解析器提取为路由本地辅助函数，使 TS 文件大小回归到阈值以下 |

---

## 5. 热门讨论

*数据源未提供讨论区数据。*

---

## 6. 功能需求趋势

分析 issue 和 PR 语料，以下功能方向占据主导：

| 趋势 | 描述 | 证据 |
|-------|-------------|---------|
| **性能与延迟优化** | 降低 Hosted/Managed 部署的 CPU 占用；会话扫描器退避策略；轮询端点缓存 | [#19734](#19734), [#19733](#19733), [#19732](#19732), [#19597](#19597), [#19706](#19706) |
| **可观测性增强** | OpenTelemetry 第二阶段全面覆盖各 managed-agent 子系统、RocketMQ 追踪 | [#19578](#19578), [#19835](#19835), [#19841](#19841) |
| **1.0 内核架构** | 事件总线内核逐表面落地；遗留循环清理 | [#17045](#17045), [#17284](#17284), [#19827](#19827), [#19476](#19476) |
| **Web Shell 用户体验** | Workflow 模式稳定性、对话中 PR 状态展示、移动端决策界面、磁盘空间告警 | [#19842](#19842), [#19800](#19800), [#19820](#19820), [#19747](#19747) |
| **工具权限交互体验** | 允许附带模型反馈理由拒绝工具权限请求 | [#12055](#12055) |
| **会话管理** | 持久化工作区子会话的创建来源；限制分离态会话保留期限 | [#19658](#19658), [#19799](#19799) |

---

## 7. 开发者痛点

1. **CI 不稳定 / 测试识别失败** — Managed Agent gate 持续无法定位触发失败的测试用例（#14724，620 条评论）。开发者强烈要求自动化根因分析，而非手动二分排查。

2. **无头模式静默失败** — 输出被截断时无头运行仍以退出码 0 结束（#15328），导致 CI 自动化无法区分成功与静默截断。

3. **TypeScript 打包体积回退** — CLI 文件大小阈值违规（#19676）迫使开发者不断重构（#19833）。有机增长面前工具链较为脆弱。

4. **工作树保留性能问题** — v0.28.7 引入的回归（#18489）在生产环境中导致 6–8 分钟的事件循环冻结。Delta 快照修复（#19834）备受期待。

5. **夜间 CodeQL 扫描缺失** — 安全扫描被取消（#18408），Security 页面数据陈旧。对企业用户存在合规风险。

6. **会话扫描器韧性不足** — Native 扫描器瞬时故障会阻塞请求路径；渐进式退避（#19706）是呼声很高的韧性改进。

7. **Web Shell 内核同步问题** — 事件总线内核会话上 Workflow 模式卡在"同步中"超过 20 秒（#19793）；自 ACP 内核成为默认后出现的 UX 回归。

---

*日报数据来源：GitHub 数据，采集时间 2026-12-10。所有 issue/PR 链接均指向 `QwenLM/qwen-code` 仓库。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*