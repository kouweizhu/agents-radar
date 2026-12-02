# AI CLI 工具社区动态日报 2026-12-03

> 生成时间: 2026-12-02 17:47 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to translate all the text content while keeping the Markdown structure, tables, code snippets, URLs, version numbers, issue/PR references, and other technical identifiers unchanged.

Let me go through the report carefully and translate it into natural, fluent Simplified Chinese with proper technical terminology.

I'll need to be careful about:
1. Preserving all Markdown syntax
2. Keeping technical terms, URLs, version numbers, issue numbers as-is
3. Using proper Chinese technical terminology
4. Maintaining the tone of a Chinese developer newsletter
5. Keeping the table structure intact
6. Preserving bold, italic, and other formatting

Let me start translating section by section.
</think>


# AI CLI 工具生态全景报告——跨工具对比分析

**日期：** 2026 年 12 月 3 日
**覆盖范围：** Anthropic Claude Code、OpenAI Codex、Google Gemini CLI、GitHub Copilot CLI、OpenCode、Pi、Qwen Code

---

## 生态总览

当前 AI CLI 工具生态正处于高速成熟期。Anthropic、OpenAI 和 Google 三家以面向企业级场景的活跃产品占据市场主导地位，而独立项目（OpenCode、Pi）和区域性厂商（Qwen Code）则各具特色，瞄准细分市场。所有七款工具的核心主题只有一个：**MCP（Model Context Protocol）集成深度**——这一能力已从差异化亮点演变为基础设施层面的刚性需求。社区反馈强烈表明，用户对长时间运行工作流的持久性、企业级管控能力以及跨平台稳定性的诉求正在迅速升温。整个生态正在围绕共同的技术挑战（沙箱安全、会话持久化、多副本扩展）形成方向共识，同时各工具在用户体验、定价模式和平台生态上持续分化。

---

## 活跃度对比

| 工具 | 活跃 Issues | 活跃 PRs | 讨论区 | 24h 内 Releases | 发布节奏 |
|------|:-----------:|:--------:|:------:|:---------------:|:---------:|
| **Claude Code** | ~50 | 2 | 5 | v2.1.334 | 大约每月一次 + 紧急修复 |
| **OpenAI Codex** | ~50 | 42 | 5+ | rust-v0.173.0 + alpha | 持续夜间构建 |
| **Gemini CLI** | ~50 | 42 | 0 | v0.72.0、v0.73.0-preview.2、nightly | 每周稳定版 + 夜间版 |
| **GitHub Copilot CLI** | ~50 | 1 | 0 | v1.0.119 系列（4 个补丁） | 高频补丁迭代 |
| **OpenCode** | ~50 | ~50 | 0 | 无 | 不定期 |
| **Pi** | ~50 | 29 | 5 | 无 | 不定期 |
| **Qwen Code** | ~50 | ~50 | 0 | v0.29.2 + preview | 每两周稳定版 + 夜间版 |

**观察：**

- **OpenAI Codex、Gemini CLI 和 Qwen Code** 的 PR 吞吐量最高（42–50 个活跃 PR），说明feature 开发节奏快、贡献者生态活跃。
- **GitHub Copilot CLI** 在 24 小时内发布了 4 个补丁，迭代压缩程度极高，反映出一款相对较新产品正处于激进稳定性修复阶段。
- **OpenCode、Pi 和 Qwen Code** 未将 Discussions 作为主要社区互动渠道，其社区参与主要体现在 issues 和 PRs 上。
- **Claude Code** 在统计窗口内的 PR 活跃度极低，很可能采用更为集中的内部迭代模式，通过内部发版而非社区贡献的方式推进上游变更。

---

## 共同的技术方向

以下能力需求在三个及以上工具社区中反复出现，代表了整个生态的共识优先级：

### 1. MCP 可靠性与功能完整性

| 工具 | 报告的 MCP 痛点 |
|------|----------------|
| Claude Code | OAuth 会话过期、插件静默失败、MCP 认证文档缺失 |
| OpenAI Codex | 进程泄漏（9+ GB RSS）、工具数超过 128 时报 400 错误、OAuth Token 刷新 |
| Gemini CLI | Token 撤销处理、Windows 上 MCP stdio 生命周期、凭证代理证书 |
| GitHub Copilot CLI | discovery 报告"0 tools"、OAuth 流程失败、并发请求丢失 |
| OpenCode | 工具注册失败、重复 Server 堆积、恢复机制缺失 |

**共识需求：** 健壮的 MCP 生命周期管理，包括进程清理、凭证刷新、discovery 可靠性，以及在工具数量超出 Provider 限制时的优雅降级。

### 2. 持久化与不中断的工作流

**涉及工具：** Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI

OpenAI Codex 的"未完成工作的持久化"issue（#55485）和 Gemini CLI 的会话恢复修复（#63167、#67830）反映了用户对工作流能在中断、超时、中途终止后继续运行的普遍需求。GitHub Copilot CLI 的 Program Resume Protocol 支持和 Claude Code 的会话持久化请求都表明，用户期待 AI Agent 在断连、超时和会话中途终止时能保持上下文。

### 3. 企业级管控与自托管

**涉及工具：** Claude Code、OpenAI Codex、Gemini CLI、Qwen Code

组织级产物共享（Claude Code #78537）、独立用量追踪（OpenAI Codex #58530、#58742）、自托管 Projects（Claude Code #110582）以及多副本托管 Agent 扩展能力（Qwen Code #18945），都指向企业部署这一核心场景。共同的方向是 **自托管、多租户、配额治理** 的部署模式正从可选项变为刚性需求。

### 4. 沙箱安全与权限体系

**涉及工具：** Claude Code、Gemini CLI、OpenCode、Pi

Claude Code 严格沙箱模式下强制 Auto 模式使用提示（#94560）、Gemini CLI 损坏策略文件回退（#30579）、OpenCode 递归删除导致数据丢失（#67586）、Pi 的 Windows heredoc 解析漏洞，这些都暴露了 Agent 执行边界的安全隐患。整个生态正在向 **可预测、分层、可配置的权限模型** 收敛——在不同的审批模式下行为一致。

### 5. 跨平台一致性

**涉及工具：** 所有工具

Windows ARM 支持（Claude Code #108246）、Windows Entra 认证失败（GitHub Copilot CLI #5611）、Linux 沙箱优化（Claude Code #109895）、Wayland 兼容性（Gemini CLI #21983）以及 macOS TCC 权限问题（Claude Code #93747、GitHub Copilot CLI）都表明，**跨平台测试覆盖不足** 是一个长期存在的痛点。目前没有哪款工具实现了全平台功能完全对等。

---

## 差异化分析

| 维度 | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|------|-------------|--------------|------------|-------------|----------|----|-----------|
| **核心定位** | 多用户协作、代码产物 | 持久化工程工作流、终端体验 | Agent 自动化、可扩展 CLI | GitHub 集成开发、VS Code | 独立自主、插件中心 | 高度可扩展、终端原生 | 可扩展企业级、多副本部署 |
| **目标用户** | 团队、企业开发者 | 个人工程师、进阶用户 | 追求定制化的开发者 | GitHub 用户、VS Code 用户 | 独立开发者、插件作者 | 进阶用户、终端爱好者 | 中国市场 + 全球企业 |
| **变现模式** | Anthropic API + Teams 订阅 | OpenAI API + ChatGPT Pro | Google AI 订阅 | GitHub Copilot 订阅 | 自托管 / API Key | 开源 + API Key | 通义/阿里云 API |
| **扩展模式** | 插件、artifacts、Projects | MCP servers、自定义 providers | Skills、子 agent、hooks | 插件、MCP | 插件、Mod 系统 | 扩展、skills、MCP | Mods、扩展、API hooks |
| **发布节奏** | 大约每月一次 + 紧急修复 | 持续夜间构建 | 每周 + 夜间版 | 高频补丁 | 不定期 | 不定期 | 每两周 + 夜间版 |
| **社区模式** | 集中式、上游驱动 | 高贡献者活跃度 | 高贡献者活跃度 | 集中式 | 贡献者驱动 | 贡献者驱动 | 贡献者驱动 |
| **独特优势** | Artifact 共享、组织级管控 | 终端体验、Markdown 渲染、持久化任务 | AST 感知工具、子 agent 架构 | GitHub PR 集成、Program Resume Protocol | 插件生态、开源独立 | 终端原生、高度可扩展 | 多副本扩展能力、成本效率 |

**核心差异化观察：**

- **Claude Code** 的差异化体现在 **协作基础设施** 上（共享 artifacts、Projects、多用户会话），定位偏向团队协作场景，而非单纯追求编码能力。
- **OpenAI Codex** 在 **终端体验质量** 上投入大量精力（状态栏自定义、Markdown 渲染、TTY 集成）和 **持久性**（持久化任务、会话恢复、长时任务支持）。
- **Gemini CLI** 在 **开发者工具可扩展性** 上领先，hooks、AST 感知分析和子 agent 编排均作为一等公民（first-class）概念存在。
- **GitHub Copilot CLI** 深度绑定 **GitHub 生态**（PR 集成、Copilot workspace、Codespaces），专注于本地 CLI 到云端的流畅衔接。
- **OpenCode 和 Pi** 服务于希望 **自托管、避免平台绑定** 的独立开发者。
- **Qwen Code** 聚焦 **企业级规模** 场景，提供多副本部署支持和激进的 CI 优化，吸引力在于吞吐量而非个人便利性。

---

## 社区势能与成熟度

### 高速度工具（快速迭代、庞大贡献者基数）

**OpenAI Codex** — 42 个活跃 PR、5+ 个活跃讨论分区，在用量限制相关 issue 上获得了 110+ 的点赞，社区参与度高。贡献者提出的提案涵盖 plan/execute 模型分离、MCP 改进和持久化特性等多个方向。**成熟度信号：** rust-v0.173.0 稳定发布，TTY 集成成熟，支持多 providers。

**Gemini CLI** — 42 个活跃 PR，持续夜间构建，积极推进安全加固（OAuth 撤销处理、沙箱策略安全）。贡献者涵盖插件作者、企业用户和平台集成商。**成熟度信号：** v0.72–0.73 稳定版已具备成熟的 hooks API、MCP 生命周期管理和沙箱架构。

**Qwen Code** — ~50 个活跃 PR，CI 优化文化浓厚（将流水线从 45 分钟压到 15 分钟），重点关注多副本部署。**成熟度信号：** v0.29.2 稳定版具备成熟的托管 Agent 架构和托管 Harness 的拉取调度机制。

### 稳速迭代工具（节奏稳定、社区成熟）

**GitHub Copilot CLI** — 24 小时内发布 4 个补丁，说明正处于活跃稳定性修复期。与 GitHub 生态的深度集成提供了天然的用户基础。**成熟度信号：** v1.0.119 系列正在趋近核心 CLI 场景的功能完备状态。

**Claude Code** — 月度发版节奏，偶尔有紧急修复。社区规模大且成熟（issue 评论数和点赞数均处于高位）。**成熟度信号：** v2.1.x 稳定版，具备成熟的 artifact 系统、桌面应用和多用户功能。

### 萌芽/细分工具（发布不规律、聚焦社区）

**OpenCode** — 发布不规律，贡献者驱动的开发模式，插件生态强大。账单/支付相关 issue 表明付费订阅模式正在完善中。**成熟度信号：** v0.29.x 稳定版，但发布节奏不够稳定。

**Pi** — 发布不规律，扩展架构完善，终端原生理念清晰。用户社区规模小但参与度高，Show & Tell 项目活跃。**成熟度信号：** 稳定可用，但发布频率低，主要靠贡献者 PR 维持活跃状态。

---

## 趋势信号

### 1. MCP 已成通用基础设施

每款工具都在投入资源提升 MCP 健壮性——进程管理、OAuth 流程、discovery 可靠性、协议合规性。这说明 **MCP 已经赢得了集成协议之战**，现在是一个"必须有"的基础能力。缺乏 MCP 支持（或 MCP 功能有缺陷）的工具将面临直接的社区压力。

### 2. 持久性优于速度

OpenAI Codex、Gemini CLI 和 GitHub Copilot CLI 的社区反馈一致强调 **工作流可靠性** 而非单纯的速度。"未完成工作的持久化"、"安全恢复"、"会话持久化"和"重试 hooks"始终是热门议题。用户愿意牺牲部分速度，换取长时间任务不会丢失的保障。

### 3. 企业采纳带来的压力

多款工具都在响应 **组织级管控、自托管、多副本部署和配额治理** 的需求。这表明整个生态正在从个人开发者工具向团队/平台级基础设施演进——这是一个关键的成熟度转折点。

### 4. 跨平台一致性仍难以实现

目前没有哪款工具实现了 Windows、macOS 和 Linux 的完全功能对等。Windows ARM、Wayland、ConPTY/mintty 和 iOS Remote 始终是需要投入精力的领域。这是一个 **结构性技术债**，需要持续的工程投入才能解决。

### 5. CI/CD 优化成为一等公民

Qwen Code 明确提出 3 倍 CI 提速目标，OpenAI Codex 推进 lint gate 优化（Oxlint 双轨方案），说明 **内部开发者体验** 已成为社区可见的优先事项。随着这些工具成为开发流程的核心，其自身的构建/测试基础设施也正在接受审视。

### 6. 安全加固正在进行中

所有工具都出现了安全相关的 PR——OAuth 撤销处理（Gemini CLI）、凭证代理证书（GitHub Copilot CLI）、沙箱策略安全（Gemini CLI）、路径穿越防护（OpenCode）。这反映出随着 Agent 获得文件系统和网络访问权限，**安全意识正在全面觉醒**。

### 7. 语音输入与无障碍功能缺口

俄语语音输入（Claude Code #50214）、iOS 听写语言选择（Qwen Code #18971）以及 AirPods Pro 听写失败（OpenAI Codex #62725）都表明，**键盘以外的多模态输入** 是一个尚未被充分满足的领域，尤其对非英语用户影响更大。

---

**报告完**

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content maintaining all Markdown structure
2. Keep all URLs, link targets, code spans, numbers, dates, etc. verbatim
3. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
4. Keep issue/PR references as-is
5. Use natural technical Chinese, not literal word-for-word
6. Output ONLY the translation, no preamble, no markdown fences
7. Preserve all formatting: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji

Let me translate this carefully:

Title: Claude Code Skills Community Highlights Report
Subtitle: Based on data from github.com/anthropics/skills as of 2026-12-03

## 1. Top Skills Ranking

The first sentence: "The following Skills (PRs) represent the most significant contributions by scope, complexity, and potential impact to the ecosystem:"
- The following Skills (PRs) represent the most significant contributions by scope, complexity, and potential impact to the ecosystem
- 以下技能（PR）按范围、复杂度和生态影响力排列，代表最具意义的贡献

Table headers:
- # -> 排名 or keep as #
- PR -> PR (keep)
- Author -> 作者
- Status -> 状态
- Summary -> 概要

Let me translate row by row:

1. #1742 | Kuldeeep18 | OPEN | mcp-builder: MCP≥2.0 compatibility — Updates streamable_http_client import naming and custom header configuration for the new MCP protocol version.
- 排名 1742 | Kuldeeep18 | OPEN | mcp-builder：MCP≥2.0 兼容性修复 — 更新了新版 MCP 协议中 streamable_http_client 的导入名称和自定义 Header 配置。

2. #1980 | Pcmhacker-piro | OPEN | webapp-testing: security hardening — Eliminates shell=True in with_server.py to prevent command injection (CWE-78).
- 排名 1980 | Pcmhacker-piro | OPEN | webapp-testing：安全加固 — 移除 with_server.py 中的 shell=True 以防止命令注入（CWE-78）。

3. #1771 | ProofCore-Protocol | OPEN | proofcore-contract-auditor — Static analysis of Solidity/Rust smart contracts with TON Blockchain audit proof anchoring.
- 排名 1771 | ProofCore-Protocol | OPEN | proofcore-contract-auditor — 针对 Solidity/Rust 智能合约的静态分析，集成 TON 区块链审计证明锚定功能。

4. #1245 | mrdesouzaphd-cmyk | OPEN | Notion spec-to-implementation — Transforms product/tech specs into actionable Notion tasks with acceptance criteria and progress tracking.
- 排名 1245 | mrdesouzaphd-cmyk | OPEN | Notion 规范到实现方案 — 将产品规格或技术规范转化为可操作的 Notion 任务，包含验收标准和进度跟踪。

5. #1703 | 70v-Yoyo | OPEN | md2video-audio — Compiles Markdown into MP4 videos with AI voiceovers using Marp.
- 排名 1703 | 70v-Yoyo | OPEN | md2video-audio — 使用 Marp 将 Markdown 编译为带 AI 配音的 MP4 视频。

6. #525 | kitao | OPEN | pyxel — Retro game development skill for Python using the Pyxel engine with headless testing.
- 排名 525 | kitao | OPEN | pyxel — 基于 Pyxel 引擎的 Python 复古游戏开发技能，支持无头测试。

7. #514 | PGTBoos | OPEN | document-typography — Prevents orphan words, widow paragraphs, and numbering misalignment in AI-generated documents.
- 排名 514 | PGTBoos | OPEN | document-typography — 防止 AI 生成文档中的孤行、孤段和编号错位问题。

8. #1615 | lql341 | OPEN | scnet-hpc — Profile-based SSH and Slurm workflow management for SCNet HPC clusters.
- 排名 1615 | lql341 | OPEN | scnet-hpc — 面向 SCNet 超算集群的基于配置文件的 SSH 和 Slurm 工作流管理工具。

## 2. Community Demand Trends

Issues reveal concentrated demand in five areas:

**🔒 Trust & Security Infrastructure**
> [#492](https://github.com/anthropics/skills/issues/492) — Security: Community skills under `anthropic/` namespace enable trust boundary abuse (**46 comments**)

Users cannot distinguish official from community-submitted skills, leading to potential over-granting of permissions.

**🔒 信任与安全基础设施**
> [#492](https://github.com/anthropics/skills/issues/492) — 安全风险：`anthropic/` 命名空间下的社区技能被滥用，突破信任边界（**46 条评论**）

用户无法区分官方技能和社区提交，导致权限过度授予的风险。

**👥 Organizational Collaboration**
> [#228](https://github.com/anthropics/skills/issues/228) — Enable org-wide skill sharing in Claude.ai (**17 comments**)

No native mechanism exists to share skills across teams; manual upload/download is required.

**👥 组织协作**
> [#228](https://github.com/anthropics/skills/issues/228) — 启用 Claude.ai 中的组织级技能共享（**17 条评论**）

缺乏跨团队共享技能的内置机制，需要手动上传和下载。

**🧪 Evaluation Reliability**
> [#556](https://github.com/anthropics/skills/issues/556) — `run_eval.py` produces 0% trigger rate (**13 comments**)
> [#1352](https://github.com/anthropics/skills/issues/1352) — Parallel workers cross-match skill UUIDs (**6 comments**)

The skill evaluation framework is systematically broken for trigger testing.

**🧪 评估可靠性**
> [#556](https://github.com/anthropics/skills/issues/556) — `run_eval.py` 触发率为 0%（**13 条评论**）
> [#1352](https://github.com/anthropics/skills/issues/1352) — 并行 Worker 交错匹配 Skill UUID（**6 条评论**）

技能评估框架在触发率测试上存在系统性缺陷。

**💾 Agent Memory Efficiency**
> [#1329](https://github.com/anthropics/skills/issues/1329) — Proposing `compact-memory` skill for symbolic agent state notation

Long-running agents consume excessive context on prose notes; symbolic notation could reduce token usage significantly.

**💾 Agent 内存效率**
> [#1329](https://github.com/anthropics/skills/issues/1329) — 提议 `compact-memory` 技能以实现符号化 Agent 状态标注

长时间运行的 Agent 在文本笔记上消耗过多上下文；符号化标注可显著降低 Token 消耗。

**📐 Document Quality Assurance**
> [#514](https://github.com/anthropics/skills/pull/514) — document-typography skill

Addresses typographic issues (orphans, widows, misalignment) that affect every document Claude generates.

**📐 文档质量保证**
> [#514](https://github.com/anthropics/skills/pull/514) — document-typography 技能

解决 Claude 生成文档中的排版问题（孤行、孤段、错位等）。

---

## 3. High-Potential Pending Skills

These active PRs address critical gaps and appear ready for merge consideration:

## 3. 值得关注待合并技能

这些活跃的 PR 填补了关键空白，有望近期合并：

| PR | Skill | Readiness Signals |
|----|-------|-------------------|
| [#1742](https://github.com/anthropics/skills/pull/1742) | mcp-builder fix | Targets breaking change in MCP≥2.0; well-scoped fix |
| [#1980](https://github.com/anthropics/skills/pull/1980) | webapp-testing security | Eliminates active CWE-78 vulnerability; clear security rationale |
| [#1298](https://github.com/anthropics/skills/pull/1298) | skill-creator trigger eval fix | Addresses Windows compatibility and false-negative scoring |
| [#1792](https://github.com/anthropics/skills/pull/1792) | docx timeout handling | Adds error verification for LibreOffice failures |
| [#1703](https://github.com/anthropics/skills/pull/1703) | md2video-audio | Zero-cost Markdown-to-video pipeline; novel capability |
| [#2019](https://github.com/anthropics/skills/pull/2019) | xlsx external links fix | Resolves false negatives in worksheet-scoped formula detection |

| PR | 技能 | 就绪信号 |
|----|-------|-------------------|
| [#1742](https://github.com/anthropics/skills/pull/1742) | mcp-builder 修复 | 面向 MCP≥2.0 的破坏性变更；修复范围清晰 |
| [#1980](https://github.com/anthropics/skills/pull/1980) | webapp-testing 安全修复 | 消除活跃的 CWE-78 漏洞；安全理由充分 |
| [#1298](https://github.com/anthropics/skills/pull/1298) | skill-creator 触发评估修复 | 解决 Windows 兼容性和假阴性问题 |
| [#1792](https://github.com/anthropics/skills/pull/1792) | docx 超时处理 | 增加 LibreOffice 失败的错误验证 |
| [#1703](https://github.com/anthropics/skills/pull/1703) | md2video-audio | 低成本的 Markdown 转视频管道；创新功能 |
| [#2019](https://github.com/anthropics/skills/pull/2019) | xlsx 外部链接修复 | 解决工作表作用域公式检测的假阴性问题 |

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is for infrastructure reliability (security hardening, evaluation tooling, and cross-platform compatibility) rather than new capability domains**, with 60%+ of high-engagement issues focused on fixing systemic gaps in trust boundaries, evaluation accuracy, and organizational sharing mechanisms.

## 4. 技能生态洞察

**社区最迫切的需求在于基础设施可靠性（安全加固、评估工具和跨平台兼容性），而非新的能力领域**，高参与度的问题中有 60% 以上集中在信任边界、评估准确性和组织共享机制等系统性缺陷的修复上。

---

*Report generated from repository metadata. All PR/Issue links reference github.com/anthropics/skills.*

*报告基于仓库元数据生成。所有 PR/Issue 链接均指向 github.com/anthropics/skills。*
</think>


Claude Code Skills 社区亮点报告

*基于 github.com/anthropics/skills 仓库 2026-12-03 的数据*

---

## 1. 热门技能排行

以下技能（PR）按范围、复杂度和生态影响力排列，代表最具意义的贡献：

| 排名 | PR | 作者 | 状态 | 概要 |
|---|-----|--------|--------|---------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | OPEN | **mcp-builder: MCP≥2.0 兼容性修复** — 更新新版 MCP 协议中 `streamable_http_client` 的导入名称和自定义 Header 配置。 |
| 2 | [#1980](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | OPEN | **webapp-testing: 安全加固** — 移除 `with_server.py` 中的 `shell=True` 以防止命令注入（CWE-78）。 |
| 3 | [#1771](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | OPEN | **proofcore-contract-auditor** — 针对 Solidity/Rust 智能合约的静态分析，支持 TON 区块链审计证明锚定。 |
| 4 | [#1245](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | OPEN | **Notion 规范到实现方案** — 将产品规格或技术规范转化为可操作的 Notion 任务，包含验收标准和进度追踪。 |
| 5 | [#1703](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | OPEN | **md2video-audio** — 使用 Marp 将 Markdown 编译为带 AI 配音的 MP4 视频。 |
| 6 | [#525](https://github.com/anthropics/skills/pull/525) | kitao | OPEN | **pyxel** — 基于 Pyxel 引擎的 Python 复古游戏开发技能，支持无头测试。 |
| 7 | [#514](https://github.com/anthropics/skills/pull/514) | PGTBoos | OPEN | **document-typography** — 防止 AI 生成文档中的孤行、孤段和编号错位问题。 |
| 8 | [#1615](https://github.com/anthropics/skills/pull/1615) | lql341 | OPEN | **scnet-hpc** — 面向 SCNet 超算集群的基于配置文件的 SSH 和 Slurm 工作流管理。 |

---

## 2. 社区需求趋势

Issue 显示需求集中在五个领域：

**🔒 信任与安全基础设施**
> [#492](https://github.com/anthropics/skills/issues/492) — 安全风险：`anthropic/` 命名空间下的社区技能被滥用，突破信任边界（**46 条评论**）

用户无法区分官方技能和社区提交，导致权限过度授予的风险。

**👥 组织协作**
> [#228](https://github.com/anthropics/skills/issues/228) — 启用 Claude.ai 中的组织级技能共享（**17 条评论**）

缺乏跨团队共享技能的内置机制，需要手动上传和下载。

**🧪 评估可靠性**
> [#556](https://github.com/anthropics/skills/issues/556) — `run_eval.py` 触发率为 0%（**13 条评论**）
> [#1352](https://github.com/anthropics/skills/issues/1352) — 并行 Worker 交错匹配 Skill UUID（**6 条评论**）

技能评估框架在触发率测试上存在系统性缺陷。

**💾 Agent 内存效率**
> [#1329](https://github.com/anthropics/skills/issues/1329) — 提议 `compact-memory` 技能以实现符号化 Agent 状态标注

长时间运行的 Agent 在文本笔记上消耗过多上下文；符号化标注可显著降低 Token 消耗。

**📐 文档质量保证**
> [#514](https://github.com/anthropics/skills/pull/514) — document-typography 技能

解决 Claude 生成文档中的排版问题（孤行、孤段、错位等）。

---

## 3. 值得关注待合并技能

这些活跃的 PR 填补了关键空白，有望近期合并：

| PR | 技能 | 就绪信号 |
|----|-------|-------------------|
| [#1742](https://github.com/anthropics/skills/pull/1742) | mcp-builder 修复 | 面向 MCP≥2.0 的破坏性变更；修复范围清晰 |
| [#1980](https://github.com/anthropics/skills/pull/1980) | webapp-testing 安全修复 | 消除活跃的 CWE-78 漏洞；安全理由充分 |
| [#1298](https://github.com/anthropics/skills/pull/1298) | skill-creator 触发评估修复 | 解决 Windows 兼容性和假阴性问题 |
| [#1792](https://github.com/anthropics/skills/pull/1792) | docx 超时处理 | 增加 LibreOffice 失败的错误验证 |
| [#1703](https://github.com/anthropics/skills/pull/1703) | md2video-audio | 低成本的 Markdown 转视频管道；创新功能 |
| [#2019](https://github.com/anthropics/skills/pull/2019) | xlsx 外部链接修复 | 解决工作表作用域公式检测的假阴性问题 |

---

## 4. 技能生态洞察

**社区最迫切的需求在于基础设施可靠性（安全加固、评估工具和跨平台兼容性），而非新的能力领域**，高参与度的问题中有 60% 以上集中在信任边界、评估准确性和组织共享机制等系统性缺陷的修复上。

---

*报告基于仓库元数据生成。所有 PR/Issue 链接均指向 github.com/anthropics/skills。*

---

<think>The user wants me to translate an English technical report into Simplified Chinese. Let me translate this carefully, following all the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this piece by piece:

**Title:**
Claude Code Community Digest → Claude Code 社区周刊

**Date:** 2026-12-03 → keep as is
**Source:** github.com/anthropics/claude-code → keep as is

**Today's Highlights heading** → 今日要闻

**Paragraph about v2.1.334** - translate naturally

**Releases section** - translate

**v2.1.334 (Latest)** - translate naturally

**What's changed:** - 变更内容：

**Model Search Box:** - 模型搜索框
**Windows ARM Desktop:** - Windows ARM 桌面版
**Auto-compact improvements** - 自动压缩优化

**Hot Issues section** - 热门议题

**1. [Feature Request] Org-level default sharing for published artifacts** → [功能请求] 发布制品的组织和默认共享设置

**2. [BUG] Max subscriber login redirected to onboarding for existing accounts** → [BUG] Max 订阅用户登录时被重定向至新用户引导页


**3. [BUG] Plugins silently fail to load when enabled in settings but not installed** → [BUG] 插件在设置中启用但未安装时静默加载失败
**4. [Feature Request] Russian language support for voice input** → [功能请求] 语音输入的俄语支持
**5. [FEATURE] claude prune: clean up data from deleted project directories** → [功能] claude prune：清理已删除项目目录的数据
**6. [FEATURE] Support Code Mode in Agent SDK sessions** → [功能] 在 Agent SDK 会话中支持代码补全

I'll continue translating the technical content, focusing on maintaining the original meaning while adapting to natural Chinese technical writing. The key is to preserve the technical details while ensuring clarity and readability for Chinese developers. I'll translate the key points about the desktop computer use background mode issue, focusing on its implications for macOS file picker and full-screen mode.

The background mode for Claude Desktop's computer use on macOS has significant limitations. It prevents triggering the native file picker and forces full-screen mode, which disrupts remote collaboration workflows. Users are experiencing challenges with file selection and screen management that hinder productivity.

The system struggles with message generation, leaving users unable to interact with project features. MCP OAuth authentication also presents complications, with tools failing and reporting session expiration despite initial successful connection attempts.

The main PR aims to improve internal tooling by addressing pagination logic and enhancing debug verbosity controls for maintainers. The focus is on refining `markStale()` and `auto-close-duplicates.ts` to ensure smoother issue lifecycle management.

Feature request trends highlight key areas of community interest, including collaboration, platform expansion, and Agent SDK parity. The table reveals consistent demand across multiple technical domains, with collaboration and platform expansion showing particularly high engagement.

Developer pain points underscore critical user experience challenges. Authentication problems for paying Windows users, widespread silent failures, and sandbox mode undermining auto mode represent significant usability issues that require immediate attention.

Platform fragmentation and ecosystem gaps further complicate the user experience, with specific technical obstacles like path-scoped rule duplication and inadequate hook/rule context adding complexity to the development workflow.

The developer community has identified six key pain points that demand urgent resolution. These range from authentication breakdowns affecting paying customers to silent failures across different operational modes and platform-specific technical challenges.

Critical issues include silent system failures, authentication disruptions, and platform-specific complications that undermine user trust and productivity. The technical ecosystem shows signs of fragmentation, with gaps in artifact management, project collaboration, and sandbox mode implementation creating friction for developers.

Specific concerns center on broken user experiences like silent plugin failures, broken Projects functionality, and OAuth connection status misrepresentations. Platform-specific challenges emerge across macOS, Windows, and Linux environments, including permission problems, JIT crashes, and rendering inconsistencies in development tools.

The technical landscape reveals systemic issues in hooks, rules lifecycle management, and context provision for blocking actions, which significantly impact developer workflows.
</think>


# Claude Code 社区周刊

**日期：** 2026-12-03
**来源：** github.com/anthropics/claude-code

---

## 今日要闻

Claude Code v2.1.334 新增了模型搜索框功能——当 `/model` 命令的模型列表超过 25 条时会自动显示搜索框，同时扩展了 Windows ARM 平台对 `/desktop` 和 `claude --desktop` 的支持。社区近期热议的话题包括：制品的组织级默认共享设置、Agent SDK 中的 Code Mode 支持，以及 macOS/Windows 桌面端的多项体验问题——包括 TCC 权限、严格沙盒模式的行为逻辑，以及插件安装的静默失败问题。

---

## 版本发布

### v2.1.334（最新版）
**变更内容：**
- **模型搜索框：** 当模型列表超过 25 条时，`/model` 命令新增搜索框，支持按名称或模型 ID 匹配，↓ 键导航，数字键快速选择
- **Windows ARM 桌面版：** 在 ARM 架构的 Windows 电脑上新增 `/desktop` 命令和 `claude --desktop` 支持
- **自动压缩优化**（变更日志不完整）

---

## 热门议题

### 1. [功能请求] 发布制品的组织级默认共享设置
**Issue #78537** | 15 条评论 | 41 👍
用户希望组织管理员能够为制品设置默认的共享权限，无需逐个配置，从而简化合规性和知识产权管控流程。
**链接：** https://github.com/anthropics/claude-code/issues/78537

### 2. [BUG] Max 订阅用户登录时被重定向至新用户引导页
**Issue #97727** | 13 条评论 | Open
2026 年 9 月以来，Windows 平台的 Max 订阅用户遇到了认证故障——已有账户被重定向至 `/onboarding`（创建账户页面）而非正常登录。移动端应用则工作正常。截至目前已 7 天无人工回复，影响付费用户。
**链接：** https://github.com/anthropics/claude-code/issues/97727

### 3. [BUG] 插件在设置中启用但未安装时静默加载失败
**Issue #83422** | 11 条评论 | 5 👍 | macOS
将 `enabledPlugins` 写入 `.claude/settings.json` 后，如果 `installed_plugins.json` 中没有对应记录，插件不会加载且不会给出任何警告或自动安装提示。Marketplace 的自动更新也不会刷新已安装插件。
**链接：** https://github.com/anthropics/claude-code/issues/83422

### 4. [功能请求] 语音输入的俄语支持
**Issue #50214** | 8 条评论 | 28 👍 | Windows
尽管 Claude Code 拥有大量俄语开发者用户群体，桌面端却缺乏俄语语音输入支持。用户期望获得与其他语言同等的支持。
**链接：** https://github.com/anthropics/claude-code/issues/50214

### 5. [功能] claude prune：清理已删除项目目录遗留的数据
**Issue #105188** | 7 条评论 | CLI
项目文件夹被删除后，Claude Code 会留下孤立的数据目录。`claude prune` 命令可帮助开发者清理这些残留，保持环境整洁。
**链接：** https://github.com/anthropics/claude-code/issues/105188

### 6. [功能] 在 Agent SDK 会话中支持 Code Mode
**Issue #109679** | 7 条评论 | 26 👍 | Agent SDK
Code Mode（v2.1.323）目前仅在交互式 CLI 会话中可用，Agent SDK 驱动的 workflows 无法使用。将 Code Mode 扩展至 SDK 会话将解锁程序化的 AI 辅助编程自动化场景。
**链接：** https://github.com/anthropics/claude-code/issues/109679

### 7. [BUG] 严格沙盒模式在 Auto 模式下仍强制弹出权限提示
**Issue #94560** | 4 条评论 | 6 👍 | Linux
在严格沙盒模式下，即使 Claude 运行在 Auto 模式，非字面量文件路径仍会触发权限提示——这破坏了开发者所依赖的自动审批工作流。
**链接：** https://github.com/anthropics/claude-code/issues/94560

### 8. [BUG] 桌面端计算机使用后台模式无法调用 macOS 文件选择器
**Issue #96817** | 4 条评论 | macOS
Claude Desktop 的计算机使用功能在 macOS 后台模式下无法触发原生文件选择器，且全屏模式会占据整个显示器——使得远程协作工作流变得极为不便。
**链接：** https://github.com/anthropics/claude-code/issues/96817

### 9. [BUG] Projects：智能体不回复消息，未启动任何对话线程
**Issue #113558** | 1 条评论 | Open
新建 Projects 后完全无法生成智能体回复——没有回复、没有线程创建、也没有错误提示。用户完全无法使用 Projects 功能。
**链接：** https://github.com/anthropics/claude-code/issues/113558

### 10. [BUG] MCP OAuth 连接成功但工具调用报"会话已过期"
**Issue #113431** | 1 条评论 | macOS | MCP
执行 `claude mcp login` 后状态显示"Connected"，但任何工具调用都会立即失败并提示"OAuth session expired and could not be refreshed"——导致基于 OAuth 的 MCP 服务器完全不可用。
**链接：** https://github.com/anthropics/claude-code/issues/113431

---

## 重要 PR 进展

### 1. fix(scripts): 修正 markStale 中的提前返回并添加 --debug 标志
**PR #65344** | Open | 作者：FrancescoCastaldi
改进内部工具：修复 `markStale()` 中的分页终止逻辑，确保正确截断；为 `auto-close-duplicates.ts` 添加 `--debug`  verbosity 控制。帮助维护者更好地管理 Issue 生命周期。
**链接：** https://github.com/anthropics/claude-code/pull/65344

### 2. Claude/ai fitness optimization
**PR #34399** | Closed | 作者：WebWelho
对 claude.ai 平台内部逻辑的优化（已合并）。
**链接：** https://github.com/anthropics/claude-code/pull/34399

---

## 功能请求趋势分析

基于 Issue 和 PR 的分析，社区请求呈现以下主题分布：

| 主题 | 热度 | 关键 Issue |
|------|------|-----------|
| **协作与共享** | 高 | 制品组织级默认共享 (#78537)、Projects 多人协作 (#113352)、自托管 Projects (#110582) |
| **平台扩展** | 高 | 俄语支持 (#50214)、Windows ARM 桌面端、Linux 沙盒优化 |
| **Agent SDK 功能对等** | 中 | Code Mode SDK 支持 (#109679)、MCP 认证文档 (#113563) |
| **插件/扩展可靠性** | 中 | 插件静默加载失败 (#83422)、本地作用域更新路径解析 (#99631) |
| **CLI 工具增强** | 中 | `claude prune` (#105188)、Artifact 工具文件夹参数 (#111920) |
| **桌面端 UX 优化** | 中 | 自动压缩开关 (#108246)、会话级快速模式 (#110812)、TCC 权限 (#93747) |

---

## 开发者痛点汇总

1. **付费用户认证中断** — 自 9 月中旬起 Windows 平台的 Max 订阅用户无法登录；已 7 天无人工回复。对于付费用户而言，这是严重的信任危机。

2. **静默失败无处不在** — 插件配置错误不报警 (#83422)、Projects 坏了不报错 (#113558)、OAuth 状态显示"已连接"实则不可用 (#113431)。开发者花费大量时间排查实际上早就失败的工作流。

3. **沙盒模式架空 Auto 模式** — 严格沙盒模式对合法操作也强制弹出提示 (#94560)，破坏了开发者依赖的自动审批机制。用户需要可预测的信任代码库行为。

4. **平台碎片化** — macOS TCC 权限问题 (#93747)、Windows ARM 平台功能缺口、Linux JIT 崩溃 (#109895)、VS Code Webview 渲染空白 (#113328)——持续累积的平台技术债。

5. **制品与 Projects 生态缺口** — Artifact 工具缺少文件夹参数、无法协作编辑 Projects、缺乏组织级默认值、自托管方案不完善——制约企业级采用。

6. **Hook/规则生命周期 Bug** — 路径作用域规则被 hooks 注入后加载两次 (#113486)，PreToolUse hooks 缺少操作被阻止的上下文信息 (#112725)——使高级自动化配置复杂化。

---

*本期周刊结束。数据来源于 2026-12-02 的 GitHub 活动。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the technical report into Simplified Chinese. Let me carefully translate it while:
1. Preserving all Markdown structure
2. Keeping URLs, numbers, dates, code references as-is
3. Using natural technical Chinese
4. Keeping project names, version tags, issue numbers in original form
5. No markdown fences around the output
6. No preamble or explanation

Let me go through section by section:

**Title:** OpenAI Codex 社区日报 → OpenAI Codex 社区日报

**Date line:** "December 3, 2026" → 2026年12月3日
"Source: github.com/openai/codex" → 来源：github.com/openai/codex

**Section 1: Today's Highlights**
- "Terminal UI enhancements" → 终端 UI 增强
- "customizable status line alignment" → 可自定义状态栏对齐
- "expanded Markdown rendering for Mermaid diagrams and mathematical notation" → 扩展了 Mermaid 流程图和数学公式的 Markdown 渲染
- "December 2026 usage limit changes" → 2026年12月用量限制变更
- "merged ChatGPT/Codex quotas" → 合并后的 ChatGPT/Codex 配额
- "Plus subscribers" → Plus 订阅用户

**Section 2: Releases**
Table - keep version tags as-is, translate descriptions:
- "Custom status lines now support left/center/right alignment and spread layouts" → 状态栏现在支持左/中/右对齐以及 spread 布局
- "Terminal Markdown renders multiline labels on Mermaid flowchart arrows, labeled underbraces in display equations, and \widetilde over single characters" → 终端 Markdown 现支持在 Mermaid 流程图箭头上渲染多行标签、在行内公式中渲染带标签的下括号，以及在单个字符上渲染 \widetilde


- "Alpha preview releases for the next major cycle" → 下一代主要版本周期的 Alpha 预览版

**Section 3: Hot Issues**
Table - translate descriptions:
- "MCP Server Processes Leak" → MCP 服务器进程泄漏
- "Codex app-server spawns global MCP server processes per thread/conversation but never kills them when threads close" → Codex app-server 为每个对话/会话生成全局 MCP 服务器进程，但在对话关闭时从不终止它们
- "Unbounded memory growth (9+ GB RSS reported)" → 内存无界增长（用户反馈最高达 9 GB RSS）
- "Critical" → 严重
- "Affects long-running sessions; 75 comments indicate widespread occurrence" → 影响长时间运行的会话；75 条评论表明问题广泛存在

- "December 2026 Usage Limits" → 2026年12月用量限制
- "Community objection to merging ChatGPT High and Codex/Work usage into a single token allowance for Plus subscribers" → 社区反对将 ChatGPT High 与 Codex/Work 用量合并为单一令牌配额提供给 Plus 订阅用户
- "High" → 高
- "111 👍 with 74 comments; threatens developer accessibility" → 111 个 👍，74 条评论；威胁到开发者对产品的可及性

- "High CPU in WMI Provider Host" → WMI Provider Host 高 CPU 占用
- "Codex triggers persistent high CPU in Windows WMI Provider Host after startup" → Codex 在 Windows 启动后导致 WMI Provider Host 持续高 CPU 占用
- "Moderate" → 中
- "Fixed in this cycle (CLOSED)" → 本周期已修复（已关闭）

- "iOS Remote Empty Project/Task Lists" → iOS 远程项目/任务列表为空
- "After app relaunch, project and task lists are empty on iOS 1.2026.307; deep links to existing threads still work" → iOS 1.2026.307 中重启应用后，项目和任务列表显示为空；但深层链接到现有对话仍可正常访问
- "Breaks remote workflow UX on mobile" → 破坏了移动端的远程工作流程体验

- "Shared Projects Missing on macOS" → macOS 共享项目缺失
- "Shared Projects disappear from ChatGPT macOS app after update (version 26.707.62119)" → macOS 版 ChatGPT 更新至 26.707.62119 后共享项目消失
- "Affects team collaboration workflows" → 影响团队协作工作流程

- "AirPods Pro Dictation Fails" → AirPods Pro 听写功能失效
- "Dictation via AirPods Pro stopped working after November 20, 2026 desktop app update on macOS" → macOS 版桌面应用在2026年11月20日更新后，AirPods Pro 听写功能失效
- "Input method regression" → 输入方式回退

- "Cloud Computer Entry Missing" → 云电脑入口缺失
- "Cloud computer entry absent from Dot profile after Windows desktop app update" → Windows 桌面应用更新后 Dot 配置文件中缺少云电脑入口
- "UI regression in Windows build" → Windows 构建版本的 UI 回退

- "Preserve Separate Usage Trackers" → 保留独立用量追踪器
- "Plea to maintain distinct Chat and Codex/Work usage quotas rather than merging them" → 呼吁保持 Chat 与 Codex/Work 用量配额独立，而非合并
- "Community sentiment strongly opposed to consolidation" → 社区强烈反对合并

- "Flutter Test/Analyze No Response" → Flutter Test/Analyze 无响应
- "`flutter test` and `flutter analyze` commands in sandbox have no response" → 沙箱中 `flutter test` 和 `flutter analyze` 命令无响应
- "Blocks Flutter developers" → 阻塞 Flutter 开发者

- "Durable Unfinished Work" → 持久化未完成工作
- "Feature request for durable job state, safe resume, and workspace revalidation to survive interruptions" → 特性请求：持久化任务状态、安全恢复会话，以及工作区重新验证以应对中断
- "Core workflow reliability concern; aligns with long-running engineering use cases" → 核心工作流可靠性问题；符合长时间运行的工程用例

**Section 4: Key PR Progress**
Table - translate PR descriptions:
- "Rebuild Guardian classifier history when transcript profile changes" → 当转录配置文件变更时重建 Guardian 分类器历史记录
- "Ensures cursor evidence isn't skipped during catalog refreshes" → 确保在目录刷新期间不会跳过游标证据
- "Introduce `EnqueueRequest` for thread message enqueueing" → 引入 `EnqueueRequest` 用于对话消息入队
- "Consolidates thread ID, turn input, and client metadata into a single method" → 将线程 ID、轮次输入和客户端元数据整合到单一方法中
- "Enforce session ownership in V1 multi-agent tools" → 在 V1 多智能体工具中强制执行会话所有权验证
- "Security fix prevents cross-session agent access via thread IDs" → 安全修复阻止通过线程 ID 进行的跨会话代理访问
- "Correlate Guardian failure reports with review and response IDs" → 将 Guardian 故障报告与审核和响应 ID 关联
- "Improves auditability of multi-review denial reconsiderations" → 提升多审

核拒绝重审的可审计性
- "Continue MCP callback traces into Guardian reviews" → 将 MCP 回调追踪延续至 Guardian 审核
- "Maintains parent-child span relationships for approval elicitation" → 保持批准征询的父子跨度关系
- "Refresh TUI colors on terminal theme changes and focus regain" → 终端主题变更或焦点恢复时刷新 TUI 颜色
- "Fixes stale color rendering after terminal theme switches" → 修复终端主题切换后颜色渲染停滞的问题
- "Decouple local provider setup from `codex-core`" → 将本地 provider 配置从 `codex-core` 解耦
- "Enables TUI/exec to connect to Ollama/LM Studio independently" → 使 TUI/exec 能独立连接到 Ollama/LM Studio
- "Add configurable maximum width for TUI conversations" → 为 TUI 对话添加可配置的最大宽度
- "Improves readability on wide terminals via `tui.max_conversation_width`" → 通过 `tui.max_conversation_width` 改善宽终端的阅读体验
- "Add WebSocket fallback for OAuth SSH tunnels" → 为 OAuth SSH 隧道添加 WebSocket 后备方案
- "Improves connectivity in networks blocking HTTP/2/3 CONNECT" → 改善在被拦截网络中的连接性

我在梳理 TUI 对话显示的改进方案，包括可配置宽度和 WebSocket 后备机制来解决网络兼容性问题。接下来需要将网关消费数据纳入应用服务器的账户速率限制中，以提供更好的可见性。同时，关于使用不同模型进行规划与执行的讨论显示了用户对灵活性的需求。

用户期望在架构重构等规划阶段使用一个模型，在实现阶段使用另一个模型，这需要模型配置支持这种分离。此外，点击式用户提示导航和长对话管理也是重要的改进方向，前者允许在单个对话线程内导航，后者涉及维护跨多轮交互的方向一致性。

VS Code 扩展目前将本地会话历史限制在 50 条，用户需要分页功能来扩展这个限制。在诊断配置方面，Codex MCP 权限的选择性工具暴露存在配置复杂性，而云环境发布问题的诊断步骤在重建前至关重要。DevCanvas 等项目利用 Codex 的多模态能力进行项目管理和导航，提供了实际应用场景。

Windows AppContainer 沙箱允许精细的进程隔离，Chrome MCP Bridge 则通过支持新标签页或现有登录会话来扩展浏览器交互。Git 工作树隔离工具提供仪表板来追踪分支变更，Blender 技能则用于创建桌面伴侣应用。

跨多个 Issues 和讨论的功能主题包括持久化工作流支持（涉及任务状态持久化、中断安全恢复和工作区重新验证）、模型灵活性（特别是计划与执行阶段的模型分离）以及性能和资源管理（MCP 进程清理、CPU 优化、沙箱加固）。跨平台远程协作问题持续存在，包括 iOS 远程项目列表等。

用户对用量配额透明度有强烈需求，特别是在 Chat/Codex 追踪器的分离上。终端/CLI 方面需要完善宽度控制、颜色刷新和键盘布局处理。视觉研发团队的多智能体协调能力也是重要方向。

严重问题包括 MCP 进程泄漏导致无界内存增长，以及即将到来的十二月用量限制变更受到强烈反对。

iOS 远程功能持续出现故障，共享项目在更新后消失。用户在选择完全访问权限后仍遇到权限不匹配，429 速率限制导致静默超时，并发线程中出现多分钟的后退。多智能体协调方面存在工具暴露不完整的问题，沙盒限制与 Flutter/Node 工具链存在冲突。键盘布局兼容性在非拉丁字符集中出现问题。
</think>


# OpenAI Codex 社区日报

**日期：** 2026年12月3日  
**来源：** github.com/openai/codex

---

## 1. 今日要闻

Codex 团队发布了 **rust-v0.173.0**，带来了显著的终端 UI 增强，包括可自定义状态栏对齐方式以及 Mermaid 流程图和数学公式的扩展 Markdown 渲染。社区关注重点仍集中在即将到来的 **2026年12月用量限制变更**，两个主要议题各有 70+ 条评论——开发者正紧急寻求关于 ChatGPT/Codex 配额合并将如何影响 Plus 订阅用户的明确说明。

---

## 2. 版本发布

| 版本 | 关键变更 |
|---------|-------------|
| **rust-v0.173.0** | • 状态栏现在支持左/中/右对齐以及 spread 布局<br>• 终端 Markdown 在 Mermaid 流程图箭头上渲染多行标签、在行内公式中渲染带标签的下括号，以及在单个字符上渲染 `\widetilde` |
| **rust-v0.175.0-alpha.1–9** | 下一代主要版本周期的 Alpha 预览版本（暂无变更日志详情） |

---

## 3. 热门议题

| # | 议题 | 摘要 | 影响程度 | 链接 |
|---|-------|---------|--------|------|
| 1 | **[bug, mcp, app-server, performance]** MCP 服务器进程泄漏 | Codex app-server 为每个对话/会话生成全局 MCP 服务器进程，但在对话关闭时从不终止它们，导致无界内存增长（用户反馈最高达 9+ GB RSS）。 | **严重** — 影响长时间运行的会话；75 条评论表明问题广泛存在。 | [#30408](https://github.com/openai/codex/issues/30408) |
| 2 | **[enhancement, rate-limits]** 2026年12月用量限制 | 社区反对将 ChatGPT High 与 Codex/Work 用量合并为单一令牌配额提供给 Plus 订阅用户。 | **高** — 111 个 👍，74 条评论；威胁到开发者对产品的可及性。 | [#58530](https://github.com/openai/codex/issues/58530) |
| 3 | **[bug, windows-os, app, performance]** WMI Provider Host 高 CPU 占用 | Codex 在 Windows 启动后导致 WMI Provider Host 持续高 CPU 占用。 | **中** — 本周期已修复（已关闭）。 | [#29499](https://github.com/openai/codex/issues/29499) |
| 4 | **[bug, iOS, app-server, remote]** iOS 远程项目和任务列表为空 | iOS 1.2026.307 中重启应用后，项目和任务列表显示为空；但深层链接到现有对话仍可正常访问。 | **中** — 破坏了移动端的远程工作流程体验。 | [#60799](https://github.com/openai/codex/issues/60799) |
| 5 | **[bug, app]** macOS 共享项目缺失 | 共享项目在 ChatGPT macOS 应用更新后消失（版本 26.707.62119）。 | **中** — 影响团队协作工作流程。 | [#32810](https://github.com/openai/codex/issues/32810) |
| 6 | **[bug, app]** AirPods Pro 听写失败 | macOS 桌面应用在2026年11月20日更新后，AirPods Pro 听写功能失效。 | **低** — 输入方式回退。 | [#62725](https://github.com/openai/codex/issues/62725) |
| 7 | **[bug, windows-os, dots]** Dot 配置文件中云电脑入口缺失 | Windows 桌面应用更新后 Dot 配置文件中缺少云电脑入口。 | **低** — Windows 构建版本的 UI 回退。 | [#62673](https://github.com/openai/codex/issues/62673) |
| 8 | **[enhancement, rate-limits]** 保留独立用量追踪器 | 呼吁保持 Chat 与 Codex/Work 用量配额独立，而非合并。 | **高** — 社区强烈反对合并。 | [#58742](https://github.com/openai/codex/issues/58742) |
| 9 | **[bug, sandbox]** Flutter Test/Analyze 无响应 | 沙箱中 `flutter test` 和 `flutter analyze` 命令无响应。 | **中** — 阻塞 Flutter 开发者。 | [#15038](https://github.com/openai/codex/issues/15038) |
| 10 | **[enhancement, subagent, session]** 持久化未完成工作 | 特性请求：持久化任务状态、安全恢复，以及工作区重新验证以应对中断。 | **高** — 核心工作流可靠性问题；符合长时间运行的工程用例。 | [#55485](https://github.com/openai/codex/issues/55485) |

---

## 4. 重要 PR 进展

| PR | 描述 | 意义 |
|----|-------------|--------------|
| **#65299** | 当转录配置文件变更时重建 Guardian 分类器历史记录 | 确保在目录刷新期间不会跳过游标证据 |
| **#65297** | 引入 `EnqueueRequest` 用于对话消息入队 | 将线程 ID、轮次输入和客户端元数据整合到单一方法中 |
| **#65287** | 在 V1 多智能体工具中强制执行会话所有权 | 安全修复：阻止通过线程 ID 进行的跨会话代理访问 |
| **#65276** | 将 Guardian 失败报告与审核和响应 ID 关联 | 提升多审核拒绝重审的可审计性 |
| **#65254** | 将 MCP 回调追踪延续至 Guardian 审核 | 保持批准征询的父子跨度关系 |
| **#65238** | 终端主题变更或焦点恢复时刷新 TUI 颜色 | 修复终端主题切换后颜色渲染停滞问题 |
| **#65234** | 将本地 provider 配置从 `codex-core` 解耦 | 使 TUI/exec 能独立连接到 Ollama/LM Studio |
| **#65216** | 为 TUI 对话添加可配置的最大宽度 | 通过 `tui.max_conversation_width` 改善宽终端阅读体验 |
| **#65212** | 为 OAuth SSH 隧道添加 WebSocket 后备 | 改善被拦截 HTTP/2/3 CONNECT 的网络连通性 |
| **#65193** | 在 app-server 账户速率限制中暴露网关消费 | 提供网关账户消费和上限的可见性 |

所有列出的 PR：[github.com/openai/codex/pulls](https://github.com/openai/codex/pulls)

---

## 5. 热门讨论

### 💡 创意点子

| # | 主题 | 摘要 | 链接 |
|---|-------|---------|------|
| **#10628** | 规划与执行使用不同模型 | 提议在架构/重构（规划阶段）与实现（执行阶段）使用独立模型配置。13 个 👍。 | [#10628](https://github.com/openai/codex/discussions/10628) |
| **#28073** | 可点击的用户提示导航器 | 特性请求：在单个对话线程内进行对话导航。 | [#28073](https://github.com/openai/codex/discussions/28073) |
| **#64264** | 保持长程对话的连贯性 | 关于在演变中的多轮对话中维持方向的讨论。 | [#64264](https://github.com/openai/codex/discussions/64264) |
| **#44419** | VS Code 会话分页超过 50 条 | VS Code 扩展将本地会话历史限制为 50 条；请求分页功能。 | [#44419](https://github.com/openai/codex/discussions/44419) |

### ❓ 问答

| # | 主题 | 摘要 | 链接 |
|---|-------|---------|------|
| **#58905** | 配置 Codex MCP 权限以选择性暴露工具 | 如何在不使用通用页面检查的情况下允许通过 Playwright MCP 进行导航和点击。 | [#58905](https://github.com/openai/codex/discussions/58905) |
| **#65175** | 诊断 Codex 云环境发布问题 | 在重建非发布状态的云环境前寻求诊断步骤。 | [#65175](https://github.com/openai/codex/discussions/65175) |

### 🛠️ 作品展示

| # | 项目 | 摘要 | 链接 |
|---|---------|---------|------|
| **#65292** | DevCanvas | 项目管理工具（~90% 由 Codex 构建），用于可视化和导航大型 AI 编码项目。 | [#65292](https://github.com/openai/codex/discussions/65292) |
| **#65274** | FinShield | 基于 Windows AppContainer 的沙箱，用于运行 Codex CLI 并实现细粒度进程隔离。 | [#65274](https://github.com/openai/codex/discussions/65274) |
| **#65263** | Chrome MCP Bridge | 将 Codex 连接到 Chrome 标签页；支持新标签页或现有登录会话。 | [#65263](https://github.com/openai/codex/discussions/65263) |
| **#65209** | Pararepo | 基于 Git worktree 的任务隔离工具；仪表板显示变更何时到达分支。 | [#65209](https://github.com/openai/codex/discussions/65209) |
| **#65181** | Codex 萌宠工坊 | Blender 技能，用于创建 Codex 桌面萌宠并预览精灵图。 | [#65181](https://github.com/openai/codex/discussions/65281) |

---

## 6. 特性需求趋势

以下主题在 Issues 和 Discussions 中持续出现：

| 趋势 | 频率 | 示例 |
|-------|-----------|----------|
| **持久化/不间断工作流** | 高 | 持久化任务状态（#55485）、长程对话管理（#64264）、安全恢复 |
| **模型灵活性** | 高 | 规划/执行模型分离（#10628）、推理粒度对齐（#65291） |
| **资源与性能控制** | 高 | MCP 进程清理（#30408）、CPU 优化、沙箱加固 |
| **跨平台远程功能** | 中 | iOS 远程项目列表（#60799）、Windows Dot 配置（#62673）、Mac 端边栏分组（#49209） |
| **用量配额透明度** | 高 | 独立 Chat/Codex 追踪器（#58530、#58742、#62938） |
| **终端/CLI 打磨** | 中 | TUI 宽度配置（#65216）、颜色刷新（#65238）、键盘布局处理（#35599） |
| **多智能体协同** | 中 | 视觉研发团队（#65281）、点对点交接（#64655）、会话隔离 |

---

## 7. 开发者痛点

**🔴 关键问题**

1. **MCP 进程泄漏（#30408）：** 孤立的 MCP 服务器进程导致的内存无界增长是社区头号 bug。开发者反馈 RSS 最高可达 9+ GB。
2. **12月用量限制变更：** 社区强烈反对合并 ChatGPT/Codex 配额。开发者担心失去作为 Plus 订阅用户福利的实惠 Codex 访问。

**🟡 反复出现的困扰**

3. **远程工作流故障：** iOS 远程的项目/任务列表持续显示为空；macOS 更新后共享项目消失。
4. **沙箱权限不匹配：** 用户选择"完全访问"后仍收到 `workspace-write` 有效权限，阻止了合法的 SSH 和工具提权。
5. **429 速率限制静默卡顿：** 并发线程遭遇共享重试截止时间的静默数分钟回退，导致原因不明的卡顿。
6. **Flutter/Node 工具链缺口：** 沙箱中 `flutter test` 和 `flutter analyze` 无响应；混合代码模式下的 MCP 工具暴露不完整。
7. **键盘布局不兼容：** 在终端环境中，Ctrl+C 等快捷键在西里尔文或其他非拉丁布局下失效。

---

*日报结束*  
*生成日期：2026-12-03 | 数据窗口：最近 24 小时*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me analyze the content and translate it while following the rules:

1. Output ONLY the translation - no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, version tags, file paths, etc. as-is
4. Use natural technical Chinese register

Let me translate section by section:

**Title:** Gemini CLI 社区动态

**Date:** 2026-12-03
**Repository:** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

**Section 1: Today's Highlights**

过去 24 小时内，团队发布了四个版本，包括稳定版 v0.72.0 和预览版 v0.73.0-preview.2，修复了项目 ID 回退、ACP 会话处理和嵌套 `.gitignore` 模式等问题。在 issue 方面，围绕 subagent MAX_TURNS 恢复和通用 agent 挂起的 P1 级别 bug 持续引发热议，同时 contributors 正在积极推进超时控制、hook 扩展性和安全加固，42 个 PR 已开放。

**Section 2: Releases**

I'll translate the releases section...

Let me continue translating carefully, maintaining the technical register and natural Chinese expression.
</think>


# Gemini CLI 社区动态

**日期：** 2026-12-03
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. 今日要闻

过去 24 小时内，团队一口气发布了四个版本，包括稳定版 v0.72.0 和预览版 v0.73.0-preview.2，修复了项目 ID 回退、ACP 会话处理以及嵌套 `.gitignore` 模式等问题。在 issue 方面，围绕 subagent MAX_TURNS 恢复和 generalist agent 挂起的 P1 级 bug 持续引发热议，同时 contributors 正在积极推进超时控制、hook 扩展性和安全加固，共有 42 个 PR 待合并。

---

## 2. 版本发布

### v0.73.0-nightly.20261202.ge98c23e8a (Nightly)
- **修复：** core 和 CLI 中 `GOOGLE_CLOUD_PROJECT_ID` 回退逻辑保持一致 ([#30493](https://github.com/google-gemini/gemini-cli/pull/30493))
- **修复：** 实现 `session/close` 并在 ACP 中声明对应能力 ([#30568](https://github.com/google-gemini/gemini-cli/pull/30568))

### v0.73.0-preview.2 (Preview)
- 包含 v0.71.0 发版周期的更新日志 ([#30426](https://github.com/google-gemini/gemini-cli/pull/30426))
- 修复：core 中 IDE CLI 命令加引号

### v0.72.0 (Stable)
- 修复：处理 `dir/**` 模式下嵌套 `.gitignore` 的否定规则 ([#30370](https://github.com/google-gemini/gemini-cli/pull/30370))
- 修复：扩展 Windows ho… (详见完整更新日志)

### v0.72.0-preview.1 (Preview)
- 挑选修复版本补丁稳定化的 commit ([#30565](https://github.com/google-gemini/gemini-cli/pull/30565))

---

## 3. 热门 Issue

### P1 Bug

**[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** — Subagent 达到 MAX_TURNS 后仍报告 GOAL success (14 条评论, 2 👍)
> `codebase_investigator` subagent 在达到最大轮次限制而未完成分析时，仍报告 `status: "success"` 和 `Termination Reason: "GOAL"`。这掩盖了实际失败，让用户对 agent 执行结果产生误判。
- **影响程度：** 破坏了 agent 执行跟踪的可靠性，使超时场景的调试变得困难。
- **状态：** `need-retesting`, `bot-triaged`

**[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** — Generalist agent 挂起 (8 条评论, 8 👍)
> Gemini CLI 在转交给 generalist agent 时无限挂起，简单的操作如创建文件夹会卡住数小时。
- **影响程度：** 核心使用场景完全阻塞；临时解决方案是禁用 sub-agent。
- **状态：** `need-retesting`, `bot-triaged`

**[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)** — get-shit-done 输出 hook 导致崩溃 (3 条评论)
> 在打印用户摘要时，"get-shit-done" 输出频繁崩溃。
- **影响程度：** 在关键时刻丢失会话上下文，影响工作流完成。
- **状态：** `need-information`, `effort/medium`

**[#21763](https://github.com/google-gemini/gemini-cli/issues/21763)** — Bugreport 未提供 subagent 上下文 (2 条评论)
> `/bug` 报告遗漏了 subagent 上下文信息，使 subagent 特异性问题的调试变得困难。
- **影响程度：** 削弱了最复杂调试场景之一的诊断能力。

**[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** — Browser subagent 在 Wayland 下失败 (4 条评论, 1 👍)
> Browser subagent 在 Wayland 显示服务器上运行时会失败。
- **影响程度：** 阻塞了使用现代 Wayland 环境的 Linux 用户。

### P2 功能需求与改进

**[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** — 零依赖操作系统沙箱与执行后意图路由 (9 条评论, 1 👍)
> 提议利用 Gemini 3 原生 bash 亲和力，通过零依赖操作系统沙箱和执行后意图路由实现。
- **影响程度：** 可能在不引入外部依赖的情况下显著提升安全性和执行效率。

**[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** — 评估 AST 感知的文件读取、搜索和映射 (7 条评论, 1 👍)
> 追踪 AST 感知工具调研的 epic，涵盖精确方法边界、减少 token 噪声和改进代码库导航。
- **影响程度：** 有望降低工具调用次数并提升代码理解准确性。
- 相关：[#22746](https://github.com/google-gemini/gemini-cli/issues/22746)、[#22747](https://github.com/google-gemini/gemini-cli/issues/22747)

**[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** — Gemini 未能充分利用 skills 和 sub-agents (7 条评论)
> Agent 无法自主利用自定义 skills 和 sub-agents，需要用户显式指令。
- **影响程度：** 降低了用户定义的专业知识和自动化能力的价值。

**[#17110](https://github.com/google-gemini/gemini-cli/issues/17110)** — Agent 应在修改后运行验证 (6 条评论)
> 请求在应用修改后添加自验证循环，使 agent 能够验证自身修改的正确性。
- **影响程度：** 建立对自主代码修改信任的关键一步。

**[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** — Browser Agent 忽略 settings.json 覆盖 (5 条评论)
> Browser Agent 完全忽略 `settings.json` 中的配置覆盖，包括 `maxTurns`。
- **影响程度：** 用户无法按预期自定义 browser agent 行为。

---

## 4. 关键 PR 进展

### 稳定性与 Bug 修复

**[#30415](https://github.com/google-gemini/gemini-cli/pull/30415)** *(CLOSED)* — 为网络搜索添加时间限制，超时中止重试
> 解决了 `google_web_search` 工具卡死导致 agent 无限期挂起的问题。增加了截止时间处理和中止信号传递。
- **影响：** 防止 agent 在网络请求卡顿时困住数分钟。

**[#30590](https://github.com/google-gemini/gemini-cli/pull/30590)** — 添加可配置的逐工具调用超时 (`tools.callTimeout`)
> 引入 `tools.callTimeout` 配置项（秒，0 = 禁用），为单次工具调用执行时间设限。
- **影响：** 支持逐工具粒度的超时控制，防止失控操作。

**[#30591](https://github.com/google-gemini/gemini-cli/pull/30591)** — 剥离 thoughts 时保留合成的 binary ack turn 为纯文本
> 修复 [#30229](https://github.com/google-gemini/gemini-cli/issues/30229)：在 Gemini 2/3+ 模型上剥离 thoughts 时保留 binary ack turns。
- **影响：** 修复了通过 binary injection 路径读取音频/视频时的内容损坏问题。

**[#30587](https://github.com/google-gemini/gemini-cli/pull/30587)** — 保留过大的单行后台日志尾部
> 修复 `read_background_output` 在日志行超过 64 KB 时返回空内容的问题。
- **影响：** 防止长时间后台任务中静默丢失数据和输出混乱。

**[#30579](https://github.com/google-gemini/gemini-cli/pull/30579)** — 防止损坏的策略文件导致只读限制失效
> `SandboxPolicyManager` 在 `sandbox.toml` 无法读取时改为安全失败，而非静默应用默认策略。
- **影响：** 防止通过损坏的策略文件绕过安全限制。

### 安全加固

**[#30592](https://github.com/google-gemini/gemini-cli/pull/30592)** — MCP token 被撤销时中止 SDK OAuth DCR 回退
> 防止 `DynamicStoredOAuthProvider` 在 HTTP/SSE MCP server 以 401 拒绝凭据时触发无效的 RFC 7591 动态客户端注册。
- **影响：** 减少凭据重放场景的攻击面。

**[#30552](https://github.com/google-gemini/gemini-cli/pull/30552)** — 在污点检查和构建文件检查中尊重 YOLO 模式
> 在安全检查中尊重 `--approval-mode=yolo` 设置。
- **影响：** 让高级用户在保持安全默认的同时绕过重复确认。

### 开发者体验

**[#30509](https://github.com/google-gemini/gemini-cli/pull/30509)** — 将 403 CONSUMER_INVALID 转化为可操作的项目缺失提示
> 将含义模糊的 `403 PERMISSION_DENIED (CONSUMER_INVALID)` 转换为用户友好的"缺少项目"指导。
- **影响：** 减少 support 负担，改善新用户体验。

**[#30585](https://github.com/google-gemini/gemini-cli/pull/30585)** — /auth signout 时清除保存的 Gemini API 密钥
> `/auth signout` 现在正确清除 `HybridTokenStorage` 中的 API 密钥，而非仅清除 OAuth 凭据。
- **影响：** 确保登出时完整清理凭据。

### 扩展性

**[#30491](https://github.com/google-gemini/gemini-cli/pull/30491)** — 在 BeforeTool 和 AfterTool hook 输入中包含 `tool_call_id`
> 在 hook 事件中添加关联 ID，通过调用 ID 准确配对 before/after。
- **影响：** 支持基于 hook 的高级工具和监控。

**[#30584](https://github.com/google-gemini/gemini-cli/pull/30584)** — 在 ACP `_meta` 中向客户端传递账户配额
> ACP 客户端现在接收 Code Assist 账户配额信息。
- **影响：** 支持客户端侧配额感知和预算管理。

---

## 5. 热门讨论

*本次统计周期无讨论数据。*

---

## 6. 功能需求趋势

对 50 个近期 issue 的分析揭示了以下主导功能方向：

| 类别 | 趋势 | 相关 Issue |
|----------|-------|--------|
| **Subagent 智能化** | 改进自主调用、配置能力和后台执行 | [#21968](https://github.com/google-gemini/gemini-cli/issues/21968), [#17760](https://github.com/google-gemini/gemini-cli/issues/17760), [#17754](https://github.com/google-gemini/gemini-cli/issues/17754), [#15975](https://github.com/google-gemini/gemini-cli/issues/15975) |
| **代码库理解** | AST 感知的文件读取、搜索和映射，降低 token 消耗并提升准确性 | [#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747) |
| **Agent 自验证** | 自验证循环、破坏性行为防护和执行可信度 | [#17110](https://github.com/google-gemini/gemini-cli/issues/17110), [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) |
| **Browser Agent 可靠性** | 会话接管、锁恢复、Wayland 支持和设置覆盖尊重 | [#22232](https://github.com/google-gemini/gemini-cli/issues/22232), [#21983](https://github.com/google-gemini/gemini-cli/issues/21983), [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) |
| **工具可扩展性** | 处理 >128 个工具、超时控制和 workspace 整洁 | [#24246](https://github.com/google-gemini/gemini-cli/issues/24246), [#23571](https://github.com/google-gemini/gemini-cli/issues/23571), [#30590](https://github.com/google-gemini/gemini-cli/pull/30590) |
| **任务持久化** | 基于文件的 task tracker 替代上下文中的 todo，防止记忆丢失 | [#18836](https://github.com/google-gemini/gemini-cli/issues/18836) |

---

## 7. 开发者痛点

### 主要痛点（按评论量和优先级排序）

1. **Agent 挂起与无限等待** — 多个 issue（[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)、[#30415](https://github.com/google-gemini/gemini-cli/pull/30415)）报告 agent 冻结数分钟甚至数小时，需手动取消。网络搜索工具是已知诱因，正在修复中。

2. **Subagent 可靠性问题** — MAX_TURNS 报告成功（[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)）、Wayland 下浏览器失败（[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)）以及 bug 报告中缺失 subagent 上下文（[#21763](https://github.com/google-gemini/gemini-cli/issues/21763)）等问题。

3. **配置覆盖失效** — Browser Agent 忽略 `settings.json`（[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)）和符号链接 agent 未被识别（[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)）表明配置加载存在系统性问题。

4. **Workspace 污染** — 模型在随机目录创建临时脚本（[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)）为 clean commit 带来额外清理负担。

5. **凭据管理混乱** — `/auth signout` 未完全清除凭据（[#30585](https://github.com/google-gemini/gemini-cli/pull/30585)）和含义模糊的 403 错误（[#30509](https://github.com/google-gemini/gemini-cli/pull/30509)）表明认证流程存在 UX 缺口。

6. **工具调用数量限制** — 使用 >128 个工具时遇到 400 错误（[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)），表明复杂项目中工具作用域不足。

---

*数据来源：2026-12-03 GitHub 活动记录*
*完整更新日志：https://github.com/google-gemini/gemini-cli/blob/main/CHANGELOG.md*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate all the text content
2. Keep all Markdown structure intact
3. Preserve URLs, version numbers, issue numbers, etc.
4. Use natural technical Chinese
5. Output ONLY the translation, no preamble or fences

Let me translate section by section carefully.
</think>


# GitHub Copilot CLI 社区动态

**日期：** 2026-12-03
**仓库：** github.com/github/copilot-cli

---

## 1. 今日要点

v1.0.119 发布系列为程序恢复协议（Program Resume Protocol）带来了会话持久化的重大改进，支持兼容终端的自动恢复功能。关键修复涵盖 Windows 兼容性（pnpm 12、uv tools、dotnet 构建）、Shell 环境变量处理以及会话恢复行为。与此同时，社区正积极反馈 MCP 工具发现、BYOK 提供商配置和权限系统可靠性等方面的问题，值得关注。

---

## 2. 版本发布

### v1.0.119 系列（2026-12-02）

最新稳定版本及后续四个补丁版本包含以下变更：

| 版本 | 关键变更 |
|---------|-------------|
| **v1.0.119** | 初始版本，支持程序恢复协议实现会话自动恢复 |
| **v1.0.119-1** | 修复 pnpm 12、uv tools、dotnet 构建的 Windows 兼容性问题；故障时自动恢复后台代理 |
| **v1.0.119-2** | 精简转录将 Ctrl+C 显示为已取消；可靠加载 MCP 服务器；修复提示符位置 |
| **v1.0.119-3** | Shell `cd` 现在正确设置 `~-`、`$_` 和上一目录供后续命令使用；恢复未发送的提示词 |
| **v1.0.119-4** | 设置中新增"更改会话目录"工具；改进插件更新报告 |

**值得注意的新功能：** "更改会话目录"工具允许代理在会话中途将会话工具移动到现有目录，而无需重新加载项目配置——这对于复杂的多目录项目是重要的体验提升。

---

## 3. 热门 Issue

### 1. [后台 Shell 执行完成后返回 HTTP 400 `content[].thinking` 错误](https://github.com/github/copilot-cli/issues/4946) — #4946
**状态：** OPEN | 评论: 10 | 👍: 1

当后台 Shell 命令超出其轮次执行并在完成后，系统会发送 `system.notification`，触发包含 `content[].thinking` 字段的 HTTP 400 错误。这会破坏长时间运行的后台任务工作流。鉴于通知时序问题的复杂性，社区关注度较高。

### 2. [自动审批约 1 小时后失效](https://github.com/github/copilot-cli/issues/4764) — #4764
**Status:** OPEN | 评论: 6 | 👍: 1

辅助权限模式在大约一小时后降级，需要用户启动新会话来恢复功能。这对长时间编码会话造成了严重的生产力中断。多位受影响用户已确认此行为。

### 3. [Agent 插件 1.0：`.instructions.md` 和 `applyTo` 前置元数据被静默忽略](https://github.com/github/copilot-cli/issues/5440) — #5440
**Status:** OPEN | 评论: 6 | 👍: 2

插件开发者报告 Agent Plugins 1.0.0 格式忽略了 `.instructions.md` 文件和 `com.github.copilot/rules/` 中的 `applyTo` 前置元数据。这破坏了插件系统原有的可扩展性设计，导致条件规则静默失败。

### 4. [OSX Microsoft Entra 登录忽略键盘输入](https://github.com/github/copilot-cli/issues/5611) — #5611
**状态:** OPEN | 评论: 5 | 👍: 0

在 macOS 上选择 Microsoft Entra 组织登录后会打开一个窗口，但击键和粘贴命令均被忽略。用户无法输入凭据，严重影响企业身份验证。影响 v1.0.117。

### 5. [MCP 发现对已加载的命名空间报告"找到 0 个工具"](https://github.com/github/copilot-cli/issues/4773) — #4773
**状态:** OPEN | 评论: 5 | 👍: 2

重复进行模型端 MCP 工具发现会对已加载的命名空间产生误导性的"0 个工具"结果。代理错误地声明已集成的工作流程不可用，导致工作流失败。对 Windows 环境影响尤为明显。

### 6. [BYOK 自定义提供商强制贪婪采样导致推理模型退化](https://github.com/github/copilot-cli/issues/4950) — #4950
**状态:** OPEN | 评论: 5 | 👍: 1

CLI 1.0.81+ 强制对所有 BYOK/OpenAI 兼容请求设置 `temperature=0`，导致推理模型退化和上下文溢出时的静默挂起。小型思维模型（如通过 vLLM 使用的 qwen-2.7b）变得不可用。用户请求可配置的采样参数。

### 7. [CLI 向自定义端点发送错误的模型 ID](https://github.com/github/copilot-cli/issues/4680) — #4680
**状态:** OPEN | 评论: 5 | 👍: 0

使用带有非 OpenAI 模型名称的自定义 OpenAI 兼容端点时（例如 `mimo-v2.5`），CLI 在 API 请求体中发送 `gpt-5.4-nano` 而非配置的模型名称，导致自定义模型用户的会话中断。

### 8. [远程 CLI 会话切换挂起并伴随内存泄漏](https://github.com/github/copilot-cli/issues/5577) — #5577
**状态:** OPEN | 评论: 3 | 👍: 1

从本地 CLI 切换到远程 Copilot CLI 会话会导致本地机器因内存增长而无响应。会话永远无法恢复响应式交互终端。影响 v1.0.115。

### 9. [沙箱凭证代理证书缺少授权密钥标识符](https://github.com/github/copilot-cli/issues/5619) — #5619
**状态:** OPEN | 评论: 1 | 👍: 0

沙箱凭证代理生成的叶证书缺少授权密钥标识符扩展，导致 Python 3.13+ 拒绝接收，错误信息为 `VERIFY_X509_STRICT`。这阻碍了现代 Python 环境的secure凭证注入。

### 10. [计划模式阻止需要临时空间的只读调查任务](https://github.com/github/copilot-cli/issues/5645) — #5645
**状态:** OPEN | 评论: 0 | 👍: 0

计划模式无法执行需要临时文件进行产物检查的任务，使计划模式无法用于兼容性检查及类似工作流。明确请求检查的用户无法完成任务。

---

## 4. 重要 PR 进展

### [修订 LICENSE.md 添加法语翻译和更新](https://github.com/github/copilot-cli/pull/5634) — #5634
**状态:** OPEN | 作者: nkasuku

更新 GitHub Copilot CLI 许可证，添加法语版本以及魁北克法律的额外合规细节。本行政 PR 旨在满足加拿大市场的法律本地化需求。

---

## 5. 功能需求趋势

对 open 状态 issue 的分析揭示了几个主导性的功能方向：

| 类别 | 趋势指标 | 代表性 Issue |
|----------|------------------|----------------------|
| **会话持久化** | 程序恢复协议支持、跨 `/clear` 保持会话状态、远程会话可靠性 | #5637, #5629, #5577 |
| **MCP 生态系统** | OAuth 认证、工具发现可靠性、远程 MCP 令牌刷新 | #5632, #4773, #5636, #5568 |
| **BYOK/模型灵活性** | 可配置采样、稳定会话标识、自定义提供商支持 | #4950, #5630, #4680 |
| **企业管控** | 插件目录的托管设置、OTLP 时序性、凭证代理证书 | #5639, #5642, #5619 |
| **终端集成** | Kitty 图形协议、多行命令处理、时间线展开行为 | #5643, #5633, #5638 |

---

## 6. 开发者痛点

### 高频痛点

1. **权限系统可靠性**
   - 自动审批约 1 小时后失效（#4764）
   - 子代理对已批准的命令重复提示（#5628）
   - 扩展启动审批仅限于当前目录/仓库（#5635）

2. **MCP 集成不稳定**
   - 已加载服务器重复出现"找到 0 个工具"消息（#4773）
   - OAuth 令牌过期导致工具静默丢失（#5636）
   - Google Workspace MCP 客户端密钥处理损坏（#5632）

3. **Windows/特定平台问题**
   - pnpm 12 和 uv tool 兼容性问题（已在 v1.0.119-1 中修复）
   - macOS Entra 登录键盘输入被阻止（#5611）
   - Python 3.13+ 证书验证失败（#5619）

4. **自定义提供商限制**
   - 强制贪婪采样破坏推理模型质量（#4950）
   - 向端点发送错误的模型 ID（#4680）
   - BYOK 提供商缺少会话标识 header（#5630）

5. **工作流中断**
   - 远程会话切换时内存泄漏（#5577）
   - 计划模式无法使用临时空间（#5645）
   - Kitty 图形协议渲染损坏（#5643）

---

**动态完结**

*基于 2026-12-03 github.com/github/copilot-cli 活动生成*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through it carefully, translating the content while preserving all the formatting, tables, links, code references, and structural elements.

Key things to remember:
- Preserve all Markdown structure
- Keep URLs, numbers, dates, issue/PR references verbatim
- Keep project names, usernames, file paths as-is
- Use natural technical Chinese register
- No preamble or explanation
- No markdown fences around the output

Let me translate section by section:

**Title and Header:**
OpenCode 社区日报 → I should keep it as "OpenCode 社区日报" but actually looking at the title it's "OpenCode Community Digest" - this could be translated as "OpenCode 社区动态" or "OpenCode 社区日报"

**Date and Source:** Keep as-is essentially, just translate labels

**Today's Highlights:**
This section needs careful translation to sound natural in Chinese.

**Releases:** Simple section

**Hot Issues table:** Need to translate the descriptions and reasons, keep numbers and links

**Key PR Progress:** Translate descriptions, keep PR titles and numbers

**Feature Request Trends:** Translate content

**Developer Pain Points:** Translate and make it flow naturally in Chinese

Let me do this carefully:
</think>


# OpenCode 社区日报

**日期：** 2026年12月3日  
**来源：** github.com/anomalyco/opencode

---

## 今日要闻

**Windows 平台发生严重数据丢失事件**（#67586），用户在进行递归删除操作时丢失了超过 200GB 数据——包括无法恢复的个人照片。这暴露了危险操作缺乏安全防护的紧迫问题。计费和支付问题持续占据社区讨论主导地位，三个相关 issue（#45278、#52958、#67792）累计获得 89+ 条评论，多地区用户反映支付被拒。积极的方面是，贡献者们交付了多项可靠性修复，包括 MCP 会话恢复改进和重试钩子增强功能。

---

## 版本发布

**过去 24 小时内无新版本发布。**

---

## 热门 Issue

| # | Issue | 作者 | 评论数 | 👍 | 重要性说明 |
|---|-------|------|--------|----|------------|
| 1 | **[连续3个月支付失败，信用卡状态正常](https://github.com/anomalyco/opencode/issues/45278)** | haumannsvante | 50 | 36 | 长期订阅计费故障，影响付费用户，社区关注度高 |
| 2 | **[意大利（欧盟）所有支付方式均被拒](https://github.com/anomalyco/opencode/issues/52958)** | KurinY | 37 | 8 | 区域支付封锁，欧盟用户无法完成订阅；已测试多种支付方式 |
| 3 | **[严重数据丢失：Windows 递归删除导致 200+ GB 丢失](https://github.com/anomalyco/opencode/issues/67586)** | Julian-Jin9817 | 12 | 0 | **P0 级别** — 200+ GB 数据被删除含个人照片；暴露安全防护缺失 |
| 4 | **[PowerShell 中 service status 命令无法识别](https://github.com/anomalyco/opencode/issues/67591)** | amralmalki-spec | 12 | 0 | CLI 可用性缺陷；Windows 平台基础诊断命令不可用 |
| 5 | **[MCP 已连接 3 个工具，但工具未注册](https://github.com/anomalyco/opencode/issues/67415)** | odilergashev92-lgtm | 11 | 0 | Unreal Engine 用户 MCP 集成失效；工具可见但无法使用 |
| 6 | **[MCP 服务器重复累积（占用内存约 6GB）](https://github.com/anomalyco/opencode/issues/52965)** | Bittevoruk | 9 | 1 | 内存泄漏；长时间运行后产生 110 个进程占用 6.3GB RAM |
| 7 | **[Git remote 变更导致项目 ID 改变，早期会话不可见](https://github.com/anomalyco/opencode/issues/57985)** | platypusrex | 8 | 1 | 常见工作流破坏会话连续性；历史会话无法访问 |
| 8 | **["免费用量已达上限"，但同一模型在不同会话中表现不同](https://github.com/anomalyco/opencode/issues/67693)** | ygtkeskn | 6 | 0 | 免费套餐用量限制不一致；一个会话正常，另一个被阻止 |
| 9 | **[Token Lab API 密钥无效](https://github.com/anomalyco/opencode/issues/67726)** | scanligithub | 6 | 0 | Provider 认证回归；昨日可用，今日报错 |
| 10 | **[Stop 操作恢复提示符需要约 1 秒](https://github.com/anomalyco/opencode/issues/67809)** | latekvo | 5 | 0 | 桌面应用 UX 延迟；提示符恢复迟缓让用户感到响应迟钝 |

---

## 重要 PR 进展

| # | PR | 作者 | 类型 | 描述 |
|---|-----|------|------|------|
| 1 | **[feat(core): 为核心会话运行器添加 Tear 模型](https://github.com/anomalyco/opencode/pull/67834)** | jlongster | 新功能 | 新增 Tear 模型，涵盖核心会话运行器中的提示处理逻辑（`packages/core/models/`） |
| 2 | **[fix(codemode): 在不依赖类名的情况下检测 psychoscript HostWork](https://github.com/anomalyco/opencode/pull/67799)** | jlongster | Bug 修复 | 修复 #67798 — dev-1384 中打包构建失败并报"produced a vo"错误的回归问题 |
| 3 | **[fix(mcp): 会话恢复期间保留并发请求](https://github.com/anomalyco/opencode/pull/63167)** | remote-controlled-man | Bug 修复 | MCP 客户端在待处理调用完成前保持开放，防止恢复期间响应丢失 |
| 4 | **[feat(core): 支持 session.retry 钩子扩展耗尽的重试次数](https://github.com/anomalyco/opencode/pull/67830)** | rekram1-node | 新功能 | 插件现可扩展超出内置限制的重试计划（关闭 #54862） |
| 5 | **[fix(core): 通过超时限制 shell 进程启动时间](https://github.com/anomalyco/opencode/pull/63061)** | remote-controlled-man | Bug 修复 | Shell 不再无限挂起；遵守现有超时设置（修复 #61122） |
| 6 | **[fix(core): 生成期间正确执行重试钩子](https://github.com/anomalyco/opencode/pull/67821)** | rekram1-node | Bug 修复 | 会话重试钩子现可在会话生成期间运行（修复 #67818） |
| 7 | **[feat(app): 模型选择器优先展示最新版本模型](https://github.com/anomalyco/opencode/pull/67826)** | hearnadam | 新功能 | 模型选择器现优先展示最新版本（如 Opus 5.5 排于 4.6 之前） |
| 8 | **[fix(ai): 将 sensitive_words_detected 视为内容策略拒绝](https://github.com/anomalyco/opencode/pull/67585)** | opencodejr[bot] | Bug 修复 | TokenRouter 等代理现正确处理词汇过滤器拒绝（关闭 #67584） |
| 9 | **[feat: 在模型回复前中断时支持撤销](https://github.com/anomalyco/opencode/pull/65505)** | Tarquinen | 新功能 | 在发送后中断现可还原提示，而非留下中断消息 |
| 10 | **[fix(core,server): 强化远程图片路径和沙箱规则](https://github.com/anomalyco/opencode/pull/67632)** | kitlangton | 安全修复 | 修复 P0 路径穿越及远程机器和沙箱中的四个正确性/安全性问题 |

---

## 功能需求趋势

基于 issue 和 PR 分析，社区主要需求包括：

| 类别 | 需求热度 | 示例 |
|------|----------|------|
| **MCP 增强** | 高需求 | MCP Tasks 扩展支持（#49227）、远程 MCP 工具的文件上传（#66345） |
| **附件/文件处理** | 值得关注 | Web UI 中可供 Agent 访问的文件上传功能（#46173） |
| **平台适配** | 持续需求 | Android 语音识别语言选择器（#67819）、iPadOS 状态栏模糊修复（#56969） |
| **会话管理** | 反复出现 | 分页前按元数据过滤会话（#67732）、Context 面板 UX 改进（#61356） |
| **AI Provider 改进** | 跨领域需求 | Copilot Free 模型检测（#65464）、重试钩子可扩展性（#67830） |

---

## 开发者痛点

1. **计费/支付失败（持续性问题）** — 多名用户反映支付被拒，换用不同信用卡、PayPal 和 Apple Pay 均无果。意大利/欧盟等地区封锁导致新用户无法完成订阅。

2. **MCP 稳定性问题** — 工具注册失败、重复服务器累积导致的内存泄漏、会话恢复期间并发请求丢失等问题频发，表明 MCP 集成需要加强健壮性。

3. **跨平台一致性问题** — Windows 特定问题（递归删除安全、CLI 命令识别、使用 Linux 服务器时的路径处理）表明跨环境测试不足。

4. **免费套餐用量困惑** — 同一模型在不同会话中用量限制表现不一致，造成用户困惑并损害信任。

5. **内存/资源泄漏** — 单个会话累积 110 个进程（约 6.3GB RAM），表明长时间运行工作流的清理机制存在缺陷。

6. **回归问题时机** — 打包构建问题（#67798）出现在开发版本中，表明 CI/CD 流水线需要加强打包构建验证。

---

*本日报基于 anomalyco/opencode 于 2026 年 12 月 3 日的活动数据生成*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate all the content while maintaining the markdown structure and keeping technical terms, URLs, code references, etc. in their original form.

Let me translate this carefully, maintaining the tone of a Chinese developer newsletter while being technically accurate.

I'll go through each section:
- Title and date
- Today's highlights
- Releases
- Hot Issues (all 10 issues)
- Key PR Progress (all 10 PRs)
- Hot Discussions
- Feature Request Trends
- Developer Pain Points

Let me translate this now:
</think>


# Pi 社区周刊 — 2026-12-03

## 本期要闻

本期 Pi 社区在终端渲染修复和 Provider 集成改进方面活动频繁。影响 Windows 命令注入的跨平台安全漏洞（GHSA-ghv9-86vm-4v8m）已打补丁，多个 PR 落地，涵盖技能加载内存效率、Groq 兼容性及身份认证处理优化。社区还围绕 bash 语法高亮和新的桌面集成方案展开了讨论。

---

## 发版动态

过去 24 小时无新版本发布。

---

## 热门 Issue

### 1. 终端颜色查询泄漏到 Prompt（mintty/ConPTY）
**Issue [#10256](https://github.com/earendil-works/pi/issues/10256)** — OPEN · 26 条评论 · 👍 4  
在 0.99.x 版本中，Pi 的终端颜色查询响应（OSC 10/11、OSC 4）泄漏到 prompt 中，导致 BEL 触发外部编辑器打开。影响 Windows 上的 mintty 和 ConPTY。社区已积极定位，该问题在特定终端配置下可稳定复现。**状态：进行中。**

### 2. DeepSeek Flash 中途对话支持 System Messages
**Issue [#12658](https://github.com/earendil-works/pi/issues/12658)** — CLOSED · 6 条评论  
请求为 `deepseek/deepseek-flash` 保留中途对话的 `system` 消息。当前 Pi 会将这些消息折叠到前置 system prompt 中，导致指令变更时缓存前缀发生变化。**已解决。**

### 3. Kimi K2.7 Code 将 Thinking 内容输出为回复
**Issue [#10237](https://github.com/earendil-works/pi/issues/10237)** — CLOSED · 6 条评论  
通过 OpenCode Go 调用 Kimi K2.7 Code 时，有时会将整个推理链暴露在回复中，而非仅返回最终答案。虽然无法稳定复现，但一旦触发就会持续影响会话。**已解决。**

### 4. macOS：Bash 超时后 Playwright Chrome 进程残留
**Issue [#10797](https://github.com/earendil-works/pi/issues/10797)** — OPEN · 4 条评论  
macOS 上 Pi 内置 `bash` 超时时，Playwright Chrome 进程会保留在脱离的进程组中。通过 `pi -ne` 在 Paseo 内外均可复现。属于被中断的前台任务未正确清理的场景。

### 5. 压缩摘要阶段复用缓存的 Prompt 前缀
**Issue [#12664](https://github.com/earendil-works/pi/issues/12664)** — OPEN · 2 条评论  
编码智能体在压缩摘要阶段构建冷启动摘要请求时，无法复用会话的缓存 prompt 前缀。若能在压缩过程中保留 system prompt、tools 和 sessionId，可提升效率并减少冗余 token 消耗。

### 6. Pi-Durable 缺失认证时给出误导性错误
**Issue [#12779](https://github.com/earendil-works/pi/issues/12779)** — OPEN · 2 条评论  
缺失认证时，Pi-Durable 报错 "Provider is not configured: radius"，但实际上该 Provider 已配置——真正问题是缺少 API Key。应明确指出根本原因。

### 7. Pi-Env 看门狗在 hello 之前就触发
**Issue [#12648](https://github.com/earendil-works/pi/issues/12648)** — OPEN · 2 条评论  
30 秒静默检查在守护进程 hello 之前就启动了，导致合法的慢启动也会报 "pi-env connection timed out"，尽管 `START_TIMEOUT_MS` 允许 60 秒。

### 8. Session 释放后虚拟模型失效
**Issue [#12770](https://github.com/earendil-works/pi/issues/12770)** — OPEN · 2 条评论  
共享父级 `ModelRuntime` 的子智能体会重新注册相同的扩展，导致通过 `pi.registerVirtualModel()` 注册的虚拟模型覆盖了父级的注册。当子会话被释放后，父级的虚拟模型变为过期状态。

### 9. 从 MCP 服务器加载 Skills
**Issue [#12651](https://github.com/earendil-works/pi/issues/12651)** — OPEN · 2 条评论 · 👍 2  
请求支持 MCP skills 扩展（`io.modelcontextprotocol/skills`）。MCP 服务器提供的 skills 应与文件 skills 一同显示，可出现在 system prompt 中并通过 `/skill:<server>:<name>` 访问。

### 10. 扩展记录用量
**Issue [#12654](https://github.com/earendil-works/pi/issues/12654)** — OPEN · 1 条评论  
提议在扩展 API 中添加 `pi.appendUsage(kind, provider, model, usage, note?)`，使扩展能够贡献用量数据，页脚会计入这些数据并纳入总成本统计。

---

## 重要 PR 进展

### 1. 升级 cross-spawn 至 7.1.2（安全修复）
**PR [#12780](https://github.com/earendil-works/pi/pull/12780)** — CLOSED  
修复 **GHSA-ghv9-86vm-4v8m**：通过 cmd.exe 派生批处理文件时存在命令注入漏洞，危险等级为 Critical。`pi-coding-agent` 和 `pi-mcp` 均将 `cross-spawn` 锁定在 `7.0.6`，阻断了自动更新。

### 2. Auth Print --model 修复 Env/Models.json Key
**PR [#12783](https://github.com/earendil-works/pi/pull/12783)** — CLOSED  
修复 `pi auth print-api-key --model` 在 Key 来自环境变量或 `models.json apiKey` 而非 `auth.json` 时失败的问题。现在查找逻辑覆盖所有凭据来源。

### 3. 向 Groq 发送非严格模式的 Tools
**PR [#12782](https://github.com/earendil-works/pi/pull/12782)** — CLOSED  
Groq 目录错误地将所有模型标记为 `supportsStrictMode: true`，导致 Pi 为内置 tools 发送严格 schema。Groq 拒绝包含 `timeout` 和 `offset` 属性的 schema。现改为发送非严格 schema。

### 4. SKILL.md 内存保留修复
**PR [#12781](https://github.com/earendil-works/pi/pull/12781)** — CLOSED  
`loadSkillFromFile` 将 `name` 和 `description` 存为 V8 切片字符串，导致整个 SKILL.md 文件常驻内存。现显式复制这些值以断开对父字符串的引用。

### 5. /model 显示未加载的 Llama.cpp 模型
**PR [#12730](https://github.com/earendil-works/pi/pull/12730)** — CLOSED  
`/model` 现在列出 Hugging Face 缓存和 `--models-dir` 中未加载的模型，无需预设文件。路由器在首次请求时加载所选模型。使用 `/llama --no-models-autoload` 可改为手动加载。

### 6. 新增六个 Provider（DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow、StepFun）
**PR [#11370](https://github.com/earendil-works/pi/pull/11370)** — OPEN  
新增六大托管推理 Provider，提供 74+ 模型，由 models.dev 上的贡献者活跃度和社区请求驱动筛选。

### 7. 终端颜色响应修复（PR 版）
**PR [#12750](https://github.com/earendil-works/pi/pull/12750)** — OPEN  
作为 #10256 的替代方案，丢弃丢失起始标记的终端颜色响应（DA1）。不持有或延迟任何输入——从根源解决问题，不引入缓冲。

### 8. Llama 客户端向扩展暴露
**PR [#12754](https://github.com/earendil-works/pi/pull/12754)** — CLOSED  
暴露 llama 客户端及 `login`/`logout` 函数，使扩展能够管理自己的 llama 服务器连接并在本地模型间切换。

### 9. 导出 Session Header 计入全部用量
**PR [#12763](https://github.com/earendil-works/pi/pull/12763)** — OPEN  
导出 session header 此前仅汇总 `usage` 中 assistant 消息的用量。现包含缓存预热、tool 结果用量及压缩/分支摘要用量，与页脚统计口径一致。

### 10. Tool 路径保留 @ 前缀
**PR [#12759](https://github.com/earendil-works/pi/pull/12759)** — OPEN  
所有内置文件 tool 均使用 `resolveToCwd`，会丢弃前导 `@`（部分模型从 `@file` 引用中复制而来）。导致名为 `@` 的目录不可访问。现对已存在的目录保留 `@` 前缀。

---

## 热门讨论

### 想法 / 功能提案

**`bash` Tool 语法高亮**  
**Discussion [#12743](https://github.com/earendil-works/pi/discussions/12743)** · 👍 2  
用户指出 write、read、edit 等 tool 有语法高亮，但 `bash` tool 脚本缺乏高亮。这对检查智能体路径完整性和验证 bash 脚本至关重要——两者都是关键调试工作流。

**Package/Extension 的最低发布年龄**  
**Discussion [#12767](https://github.com/earendil-works/pi/discussions/12767)** · 👍 1  
请求通过最低包龄检查来缓解供应链攻击风险。该话题所有历史 issue 均以 "not planned" 关闭——社区寻求解释。

### 作品展示

**Pi Bot — 桌面多智能体应用**  
**Discussion [#12772](https://github.com/earendil-works/pi/discussions/12772)** · 👍 1  
基于 Pi 构建的开源桌面应用（macOS、Windows、Linux、Android）。用户创建命名的 Bot，可在单独聊天或群聊中协作执行任务。

**ppm — 会话内包管理器**  
**Discussion [#12753](https://github.com/earendil-works/pi/discussions/12753)** · 👍 1  
提供 `pi install`、`pi update`、`pi remove` 三合一面板，同时支持 Pi 目录搜索。安装方式：`pi install npm:pi-ppm`，然后使用 `/ppm`。

**Apptainer/Singularity 智能体包装器**  
**Discussion [#12766](https://github.com/earendil-works/pi/discussions/12766)** · 👍 1  
轻量级沙箱包装器，为智能体提供完整机器隔离和密钥隐藏。比同类项目（如 `coi`）设置更简单。

---

## 功能需求趋势

1. **Provider 持续扩张**：多个 PR 和 issue 请求支持新的托管推理 Provider（DeepInfra、Nebius、Ollama Cloud 等），以及跨 Provider 的身份认证流程改进。

2. **内存与性能优化**：多个修复涉及技能加载时的内存泄漏（SKILL.md 保留问题）以及压缩和模型加载的效率提升。

3. **MCP 集成深度**：从 MCP 服务器加载 skills、向扩展暴露内部客户端、Windows 上更好的 MCP 服务器生命周期管理等需求。

4. **终端兼容性**：持续修复 mintty/ConPTY、tmux、xterm 类终端的渲染问题，包括颜色查询和光标定位。

5. **扩展 API 扩展**：社区希望提供 `appendUsage()`、`ModelRuntime` 请求级钩子以及更多可注入的自定义扩展组件。

---

## 开发者痛点

1. **Windows 专属问题**：MCP stdio 服务器在强制关闭时无法回收、ConPTY 渲染漂移、批处理文件注入漏洞——Windows 挑战持续存在。

2. **技能加载开销**：SKILL.md 内存保留问题静默增加包含大量技能加载的会话的内存占用。

3. **身份认证困惑**：多个 issue 指出 API Key 缺失或来自非标准来源（环境变量、models.json）时报错信息误导性强。

4. **Provider 凭据查找不一致**：`pi auth` 命令对不同来源的凭据处理不一致，影响常见工作流。

5. **Groq 严格 Schema 不兼容**：带有 `timeout`/`offset` 属性的 tool schema 被 Groq 拒绝，尽管这些字段是可选的——需要调整 schema 定义。

6. **超时进程清理**：macOS 上 bash 超时后残留 Chrome 进程，说明子进程组管理不完整。

---

*本期周刊数据来源于 GitHub [earendil-works/pi](https://github.com/earendil-works/pi) 仓库，统计周期 2026-12-03。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while following specific rules about preserving formatting, keeping certain elements in English, and using natural technical Chinese.
</think>



# Qwen Code 社区日报 — 2026-12-03

## 1. 今日要点

**v0.29.2** 正式版发布，新增 Session Skills API（`GET /v1/agents/sessions/{sessionId}/skills`）以及 Web Shell Settings 中的逐模型 think 配置开关。Bug 方面，高危性能问题值得关注：`PermissionManager.evaluateCompoundCommand` 在处理大型 heredoc 时存在重复解析数百次的回归缺陷，导致 WASM 单核 CPU 跑满直至 SIGKILL。此外，社区反馈 OSS 镜像（主要自动更新源）在 **v0.28.4** 之后的所有 Release 缺失，**P1 阻塞**依赖该镜像且无法回源 GitHub 的用户。

---

## 2. Release

| 版本 | 类型 | 关键变更 |
|------|------|----------|
| **v0.29.2** | Stable | 新增只读 `GET /v1/agents/sessions/{sessionId}/skills` API；Web Shell Settings → Models 支持**逐模型 think** 开关 |
| **sdk-typescript-v0.1.43** | SDK | 打包 CLI **0.29.2** |
| **v0.29.2-preview.0** | Preview | CI 代理/路由修复（`#18678`）；传统 transcript 渲染器 fetch 改为经由 verified cache |

📌 [Release v0.29.2](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.2) | [SDK TypeScript v0.1.43](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.43)

---

## 3. 热门 Issue

| # | Issue | 优先级 | 重要性 | Reactions |
|---|-------|--------|--------|-----------|
| **#18985** | [OSS 镜像 v0.28.4 之后所有 Release 缺失（403 AccessDenied）](https://github.com/QwenLM/qwen-code/issues/18985) | **P1** | 独立安装包自动更新机制对 OSS 镜像用户完全失效——该镜像为首选下载源。GitHub 和 npm 上存在的 Release 在 OSS 上全部缺失。 | 2 👍 |
| **#18857** | [PermissionManager.evaluateCompoundCommand 对 heredoc 重复解析数百次，导致 ACP 卡死](https://github.com/QwenLM/qwen-code/issues/18857) | P2 | 单次 `run_shell_command` 若包含大型 heredoc（18 KB 脚本），会导致单核 CPU 100% 运行数分钟直至 SIGKILL。严重影响 `qwen serve` v0.29.1 上开发者的使用体验。 | 6 👍 |
| **#18999** | [Agent 持续尝试调用不存在的工具 'edit_file'](https://github.com/QwenLM/qwen-code/issues/18999) | **P2** | `edit_file` 占所有工具调用约 0.2%，且全部失败。很可能是遗留引用——实际工具名为 `edit`。清理工作对减少可观测性噪声很有必要。 | 2 👍 |
| **#18514** | [proposal(managed-agent)：为 Hosted Harness 启用 pull 调度](https://github.com/QwenLM/qwen-code/issues/18514) | P2 | 提议将 Hosted Harness 迁移到出站 HTTP 长轮询分发任务模式，替代静态 slot 分配，以实现弹性多租户部署。 | 25 💬 |
| **#17045** | [tracking(core)：将 1.0 Preview loop kernel 合入 main](https://github.com/QwenLM/qwen-code/issues/17045) | **P1** | 追踪事件驱动的 `v1.0.0-preview` agent kernel 逐步合入 `main` 的进度。此为 Qwen Code 会话管理架构重大升级的基础工作。 | 24 💬 |
| **#18776** | [Agent 协作：在原生子会话活动指示器中展示远端会话](https://github.com/QwenLM/qwen-code/issues/18776) | P3 | 建议将远端 Qwen 会话（通过 `experimental.agentCollaboration`）与 `create_sub_session` 一样展示在出站会话指示器中，改善分布式 Agent 工作流的 UX 可见性。 | 5 👍 |
| **#18998** | [追踪：E2E CI 流水线速度、效率及合入门优化](https://github.com/QwenLM/qwen-code/issues/18998) | P2 | 主动追踪 PR CI 时间从 **45–50 分钟压缩至 12–15 分钟**的进展，包括测试套件重组、构建缓存和门禁优化。社区呼声极高。 | 2 👍 |
| **#18970** | [bug(git)：启动时对 log.showSignature 产生 SIMPLE_GIT_UNLISTED_CONFIG 警告](https://github.com/QwenLM/qwen-code/issues/18970) | P3 | Qwen Code 在 git 仓库中每次启动都会因 `log.showsignature` 不在 simple-git 白名单中而触发 Node.js 警告。虽为小问题但很扰人。 | 3 👍 |
| **#18945** | [tracking(managed-agent)：外部 Runtime 多副本状态缺口追踪](https://github.com/QwenLM/qwen-code/issues/18945) | — | 追踪多 Managed Agent 副本共享同一 MySQL 目录时的进程本地状态问题，影响 `external-scratch` 和纯文本部署。 | 3 👍 |
| **#18984** | [延迟执行的独立更新挂起：qwen-update.bat 中 tasklist 等待循环在 PID 已消亡时阻塞](https://github.com/QwenLM/qwen-code/issues/18984) | P2 | Windows 上，`atomicReplace` 批处理循环会在 PID 已死亡后仍无限等待，因为 `tasklist | find` 仍能匹配（进程名被复用）。导致更新流程完全阻塞。 | 2 👍 |

---

## 4. 重点 PR 进展

| # | PR | Author | 概要 |
|---|-----|--------|------|
| **#18979** | [perf(managed-agent)：降低 Managed Session authority 常驻内存](https://github.com/QwenLM/qwen-code/pull/18979) | doudouOUC | 通过在三层层级间共享规范化的 session-key 和 activation-subject 引用，降低每个会话的 JS 堆内存占用——对高密度部署尤为关键。 |
| **#18887** | [feat(web-shell)：在会话徽章上展示 GitHub PR attention 信号](https://github.com/QwenLM/qwen-code/pull/18887) | wenshao | 在会话目录、概览、选择器行和详情页的 GitHub PR 徽章上添加实时合并冲突指示器。 |
| **#19002** | [feat(serve)：允许 Hosted Harness 接入 HTTP work 和 Session Store origin（可选）](https://github.com/QwenLM/qwen-code/pull/19002) | doudouOUC | 允许 Hosted Harness 在 pull 模式下向非 loopback 的内部 HTTP control-plane origin 轮询任务——这是编排式多副本部署的前置条件。 |
| **#18991** | [perf(lint)：采用 Oxlint 双轨 ESLint 并发及 CI 缓存](https://github.com/QwenLM/qwen-code/pull/18991) | yiliang114 | 以 Oxlint 替换单线程 ESLint 做快速路径 lint，配合精简 ESLint 做架构守卫。预期将显著缩短 lint 门禁耗时。 |
| **#18917** | [feat(web-shell,serve)：添加可点击的重载诊断、慢路由热点及非阻塞 autofix 监听扫描](https://github.com/QwenLM/qwen-code/pull/18917) | wenshao | 将侧边栏重载指示器改造为可点击的诊断入口，新增 HTTP 路由热点上报，并移除一个主线程阻塞事件。 |
| **#19001** | [fix(managed-agent)：在混合 Harness 版本下保留 Pull claim 可用性](https://github.com/QwenLM/qwen-code/pull/19001) | doudouOUC | 允许不同版本的 Harness 进程在纯 pull 部署中并排 claim Session，无需重启 Managed Agent server。 |
| **#18948** | [feat(managed-agent)：统一 Hosted Harness 至 pull 调度（P6.1–P6.3）](https://github.com/QwenLM/qwen-code/pull/18948) | doudouOUC | 通过移除遗留 push 模式栈、迁移所有 launcher、模板和测试用例，完成 Hosted Harness pull 调度的 P6.1–P6.3 切块工作。 |
| **#18883** | [fix(serve)：保留 parked 结果并中止完整 takeover batch](https://github.com/QwenLM/qwen-code/pull/18883) | yiliang114 | Takeover 取消时先停止所有待执行任务再轮询，从 broker response 中恢复原始结果，确保 durable intent。 |
| **#18754** | [fix(core)：以单射路径哈希作为项目内存 key](https://github.com/QwenLM/qwen-code/pull/18754) | yiliang114 | 修复此前路径展平映射的有损问题——该问题导致含 CJK 名称的同级 workspace 发生 key 冲突。现改用单射哈希确保唯一性。 |
| **#18973** | [feat(mods)：允许 Mod 读取会话消息和身份](https://github.com/QwenLM/qwen-code/pull/18973) | qqqys | 在所有宿主上下文中向 Mod 暴露 `$.session.messages()` 和 `$.session.identity()`——赋能更丰富的 Mod 驱动工作流。 |

---

## 5. 功能需求趋势

综合 Open Issue 和 PR 来看，社区最迫切的功能诉求集中于：

| 趋势 | 证据 |
|------|------|
| **Agent 协作与多 Agent** | `#18776`（远端会话可见性）、`#17045`（1.0 kernel 合入）、`#14248`（Turn 分发时钟偏移） |
| **CI/CD 性能** | `#18998`（目标：45–50 分钟降至 12–15 分钟）、`#18991`（Oxlint 双轨） |
| **Managed Agent 弹性扩展** | `#18514`（pull 调度）、`#18945`（多副本缺口）、`#18979`（内存优化）、`#19002`（HTTP work 轮询） |
| **Mod 扩展能力** | `#18973`（Mod 读取 session 消息/身份）、`#17666`（Qwen OAuth image_gen） |
| **Web Shell UX 打磨** | `#18887`（PR attention 信号）、`#18917`（重载诊断）、`#18922`（批量删除+全选） |
| **可靠性与正确性** | `#18999`（edit_file 工具）、`#18970`（git 警告）、`#18857`（heredoc 卡死）、`#18985`（OSS 镜像） |

---

## 6. 开发者痛点

1. **CI 不稳定（严重）** — 24 小时内自动创建了十几个 CI 失败 Issue，E2E Tests、Managed Agent gate 和 loop verification 套件均出现偶发性失败。团队正在积极推进去 flaky 化（`#18696`、`#17791`、`#15697`）。

2. **自动更新失效（P1）** — 依赖 OSS 镜像的独立安装用户在 v0.28.4 上被完全卡住，无法升级。Windows 用户还面临 `qwen-update.bat` 挂起的额外问题。

3. **CI 流水线耗时过长** — 45–50 分钟的合入门禁是最大摩擦点；团队已承诺制定激进的优化目标（`#18998`）。

4. **Heredoc 性能回归** — v0.29.1 中 `PermissionManager.evaluateCompoundCommand` 的 WASM 卡死问题是新鲜回归，任何涉及大型 shell heredoc 的开发者工作流均受影响。

5. **多副本 Managed Agent 状态不一致** — 共享 MySQL 目录的多副本生产部署会遇到状态不一致，尤其在使用 external Runtime 时。

6. **过时工具引用残留** — Agent 仍在尝试调用不存在的 `edit_file` 工具，说明代码中仍存在遗留引用需要清理。

---

*日报数据来源：github.com/QwenLM/qwen-code*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*