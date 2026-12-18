# AI CLI 工具社区动态日报 2026-12-18

> 生成时间: 2026-12-18 01:41 UTC | 覆盖工具: 7 个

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

1. Translate all the text content while preserving the Markdown structure exactly
2. Keep all URLs, code spans, numbers, dates, project names, version tags, file paths, etc. as-is
3. Use natural technical Chinese in the register of a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me go through the document carefully and translate it section by section, maintaining the structure.

Key terminology I need to handle:
- AI CLI tools → AI CLI 工具
- Cross-Tool Comparison Report → 跨工具对比报告
- Ecosystem → 生态系统
- Model Context Protocol (MCP) → 模型上下文协议 (MCP)
- Token → Token / 令牌 (context-dependent, usually keep as "Token")
- Sandbox → 沙箱
- Multi-agent / subagent → 多智能体 / 子智能体
- PR (pull request) → PR
- Issue → Issue / 问题
- Discussion → Discussion / 讨论
- Release → Release / 发布
- Community → 社区
- Regression → 回归
- Electron → Electron
- Rust / Rune → Rust / Rune
- Workflow → 工作流
- Integration → 集成

Let me translate this carefully now.
</think>


# AI CLI 工具生态系统 — 跨工具对比报告

**日期：** 2026-12-18
**范围：** Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、OpenCode、Pi、Qwen Code

---

## 1. 生态系统概览

AI CLI 工具生态系统正处于快速成熟阶段，其驱动力来自三个汇聚方向：模型上下文协议（MCP）作为集成层走向标准化、从 Electron 架构向原生运行时（Rust、Rune）的迁移，以及多智能体编排作为一级特性的崛起。七款工具均在过去 24 小时内发布了更新，表明这一赛道正持续吸引工程投入。然而社区 dynamics 差异显著——部分工具（OpenAI Codex、Qwen Code）保持高吞吐量的 PR 提交和稳健的 CI/CD 流水线，而另一些（Claude Code、Copilot CLI）更依赖 GitHub Issues 收集社区反馈。各生态系统中最突出的议题集中在 Token 消耗管理、跨平台可靠性和身份验证摩擦等方面，印证了这些工具已从尝鲜阶段步入生产依赖阶段。

---

## 2. 活动对比

| 工具 | Open Issues | PR 合并数（24h） | Discussions | 发布版本（24h） | 社区形态 |
|------|-------------|------------------|-------------|----------------|------------------|
| **Claude Code** | 50+ | 1 | N/A | v2.1.352 | Issues 驱动 |
| **OpenAI Codex** | 50+ | 46 | Active | rust-v0.179.0 (stable) | PR 驱动 |
| **Gemini CLI** | 50 | 46 | N/A | v0.76.0-nightly | PR 驱动 |
| **GitHub Copilot CLI** | 44 | 0 | Active | v1.0.129-2/3/4 | Release 驱动 |
| **OpenCode** | ~50 | 20 | Active | v2.6.3 | 均衡 |
| **Pi** | 31 | 20 | 2 | None | 均衡 |
| **Qwen Code** | High | 10+ | Active | v0.30.6 | PR 驱动 |

**关键观察：**

- **PR 驱动型工具**（OpenAI Codex、Gemini CLI、Qwen Code）展现出高工程吞吐量，通过代码评审而非 Issue 分诊来驱动社区参与。
- **Issues 驱动型工具**（Claude Code）严重依赖基于 Issue 的社区反馈；PR 活动极少，表明其以内部开发为主，外部社区仅限于 bug 报告和功能请求。
- **Release 驱动型工具**（Copilot CLI）呈现快速补丁迭代节奏（24 小时内三次发布），反映出积极响应回归问题的姿态。
- **Claude Code 和 Gemini CLI 的 Discussion 渠道为 N/A**——这些工具不使用 GitHub Discussions 作为社区渠道，仅依赖 Issues。

---

## 3. 共性功能方向

以下能力需求在各工具社区中频繁出现，反映出行业需求的收敛趋势：

### 多智能体与子智能体编排

| 工具 | 具体需求 |
|------|------------------|
| Claude Code | `/code-review --stack` 分支式多智能体评审 |
| OpenAI Codex | 本地子智能体执行加固、子智能体评测策略 |
| Gemini CLI | 子智能体 MAX_TURNS 恢复、零依赖沙箱 |
| Pi | 会话合成错误处理、子智能体权限提示挂起 |
| Qwen Code | 每轮会话锁、事务日志合并 |
| OpenCode | 多智能体并行编码（Pairloom、Dockazor） |

**启示：** 多智能体工作流正在成为标配；各工具均在隔离、故障恢复和智能体间通信方面加大投入。

### 上下文与 Token 管理

| 工具 | 具体需求 |
|------|------------------|
| Claude Code | VS Code 扩展中 Token 膨胀 3–7 倍回归 |
| Gemini CLI | 64 KiB UTF-8 字节上限强制执行、精准读取（Tactful Extraction） |
| OpenAI Codex | 用量限制分离（300+ 社区投票）、缓存审计工具 |
| Copilot CLI | 内存管理、上下文压缩超时 |
| Qwen Code | 长上下文窗口自动压缩、缓存共享请求优化 |
| Pi | 输出侧长度停止分类 |

**启示：** Token 经济性是首要痛点；各工具的竞争焦点正在从能力本身转向上下文效率。

### MCP（模型上下文协议）集成

| 工具 | 具体需求 |
|------|------------------|
| Claude Code | MCP 工具参数规则、Desktop 中 MCP 重连 |
| OpenAI Codex | MCP 发现加固、OAuth 头保留、陈旧路径 |
| Gemini CLI | 实时 MCP 进度指示器、并发发现、元数据贡献者 |
| Copilot CLI | MCP 发现"0 工具"误报、OAuth 刷新恢复 |
| Pi | Streamable HTTP 405 处理、会话级 MCP 切换 |
| Qwen Code | 基础 git 元数据下的 MCP 服务隔离 |

**启示：** MCP 已事实上成为集成标准；各工具厂商正在竞相提升可靠性、安全性和可发现性。

### 平台可靠性与跨平台一致性

| 工具 | 具体需求 |
|------|------------------|
| Claude Code | macOS Chrome 回归（Amazon.com 被屏蔽）、Windows 数据丢失 |
| OpenAI Codex | Windows 容量错误、NFSv4 文件锁失败 |
| Gemini CLI | Wayland 浏览器失败、cmd.exe 参数转义 |
| Copilot CLI | Intel Mac TLS 错误、Linux SSL 失败 |
| OpenCode | Rune 迁移 Windows 回归（字形失真、文本延迟） |
| Qwen Code | Windows 设置热重载、认证循环 |

**启示：** 跨平台一致性仍难以实现；各工具均存在社区标记为阻塞级别的平台特定回归。

### 安全与沙箱

| 工具 | 具体需求 |
|------|------------------|
| Claude Code | User-Agent 头隐私违规（820+ 👍）、智能体修改用户文件 |
| OpenAI Codex | Ghost 快照 git add -A 风险、沙箱 CA 证书包重复 |
| Gemini CLI | 不可信文件夹中的 .env 文件加载、操作系统沙箱 |
| Copilot CLI | macOS Gatekeeper 阻止、CLI 密钥标志日志 |
| Qwen Code | 注入的伪造系统指令轮次、沙箱退出码 0 |

**启示：** 随着这些工具获得文件系统和网络访问权限，安全边界正受到严格审视；隐私和权限模型问题吸引最高社区投票。

---

## 4. 差异化分析

### 目标用户画像

| 工具 | 主要角色 | 核心聚焦 |
|------|-----------------|---------------|
| **Claude Code** | 企业安全意识开发者 | 内容安全、隐私合规、堆叠 PR 工作流 |
| **OpenAI Codex** | OpenAI 生态用户 | 云端任务、Vim 集成、用量追踪 |
| **Gemini CLI** | Google Cloud 和 Android 开发者 | Vertex AI 集成、MCP 发现、沙箱加固 |
| **Copilot CLI** | 企业 GitHub/Microsoft 环境 | Desktop 集成、权限持久化、多会话管理 |
| **OpenCode** | 高级用户和插件开发者 | Web Shell 分屏视图、Rune 原生运行时、插件 SDK |
| **Pi** | 跨平台终端用户 | Web Shell、ACP 集成、多提供商支持 |
| **Qwen Code** | 通义/Qwen 生态开发者 | 托管智能体服务、Qwen 协议优化、高并发 |

### 技术架构演进方向

| 工具 | 架构趋势 | 差异化 |
|------|-------------------|-----------------|
| **Claude Code** | Desktop 功能对齐 | MCP 优先设计、隐私保护默认 |
| **OpenAI Codex** | Rust 原生（TUI）、持久会话 | 云端优先、Vim 键位、用量经济性 |
| **Gemini CLI** | TypeScript/Node.js、每日构建 | MCP 发现强调、快速失败启动 |
| **Copilot CLI** | Electron → 原生、权限门控 | 企业 SSO、多账户管理 |
| **OpenCode** | Electron → Rune、Web Shell | 分屏多窗格网格、插件生态系统 |
| **Pi** | TypeScript、ACP 协议 | 跨提供商抽象、pi-roam UI |
| **Qwen Code** | TypeScript、托管智能体服务 | 高并发 serve、Web Shell 分屏视图 |

### 独有能力

| 工具 | 差异化特性 |
|------|----------------|
| **Claude Code** | 堆叠 PR 评审工作流（`/code-review --stack`） |
| **OpenAI Codex** | 云任务置顶、长时间任务持久模式 |
| **Gemini CLI** | 通过模型 POSIX 亲和性实现零依赖操作系统沙箱 |
| **Copilot CLI** | `/add-dir --save` 跨会话权限持久化 |
| **OpenCode** | Web Shell 分屏网格视图、双 Electron/Rune 插件导出 |
| **Pi** | ACP 跨工具通信协议、pi-roam UI |
| **Qwen Code** | 每轮会话锁的托管智能体服务 |

---

## 5. 社区活力与成熟度

### 工程吞吐量指标

| 工具 | 发布节奏 | PR 吞吐量 | CI 可靠性 | 成熟度信号 |
|------|-----------------|---------------|----------------|-----------------|
| **OpenAI Codex** | Stable + alpha + nightly | 46 PRs（24h） | 高（release track） | 🚀 快速迭代 |
| **Gemini CLI** | Nightly + preview + patch | 46 PRs（24h） | 高（nightly track） | 🚀 快速迭代 |
| **Qwen Code** | 周更 + SDK 打包 | 10+ PRs（24h） | ⚠️ CI 不稳定被标记 | 🚀 快速但有摩擦 |
| **OpenCode** | 主版本（v2.6.x Rune） | 20 PRs（24h） | Rune 迁移回归 | 🟡 活跃、成熟中 |
| **Copilot CLI** | 快速补丁（3/24h） | 极少 | 发布回归响应 | 🟡 活跃、响应式 |
| **Pi** | 零散 | 20 PRs（24h） | 未披露 | 🟡 中等吞吐量 |
| **Claude Code** | 内部（可见度低） | 1 PR（24h） | 未披露 | 🟡 内部主导 |

### 社区参与质量

| 工具 | 热门 Issue 互动 | 讨论量 | 安全关注度 |
|------|---------------------|-------------------|-------------------|
| **Claude Code** | 820+ 👍（User-Agent 隐私）、356 👍（Amazon 回归） | N/A | 高 — 隐私违规议题占主导 |
| **OpenAI Codex** | 238 👍（用量限制）、99 👍（任务删除） | 高（23 条评论、99 👍 任务删除） | 中 — 配额经济性优先于隐私 |
| **Gemini CLI** | 互动数低但技术深度高 | N/A | 中 — 安全加固 PR 活跃 |
| **Copilot CLI** | 24 👍（Gatekeeper）、7 👍（插件回归） | 中 — 功能请求和投诉 | 中 — CLI 密钥日志被标记 |
| **OpenCode** | 47 👍（会话分组） | 中 — 项目展示 | 高 — Shell 注入风险被提出 |
| **Pi** | 16 👍（Mantle provider）、12 👍（Bedrock 镜像） | 低（2 条讨论） | 中 — MCP OAuth 刷新安全性 |
| **Qwen Code** | 811 条评论（CI 失败） | 中 — 功能提案 | 低 — 基础设施导向 |

### 各工具成熟度评估

**成熟稳定：** OpenAI Codex、Copilot CLI

- 成熟的发布节奏、文档化的 API、稳定的社区渠道
- 社区参与以功能驱动而非危机驱动

**快速迭代但有摩擦：** Gemini CLI、Qwen Code

- PR 吞吐量大但 CI 不稳定（Gemini）或回归管理负担重（Qwen）
- 社区反馈循环活跃但有时是响应式的

**架构转型期：** OpenCode

- Rune 迁移带来显著性能提升但引入平台特定回归
- 社区对迁移痛苦的容忍度明显；v2.6.3 Home 恢复功能展现响应能力

**内部主导：** Claude Code

- 外部 PR 可见度低、高 Issue 驱动的反馈
- 社区信号通过 Issue 互动而非代码贡献传递

**新兴/中等：** Pi

- PR 和 Issue 活动均衡、细分社区
- ACP 协议差异化显著但采用率有限

---

## 6. 趋势信号

以下信号来自跨社区综合分析，对开发者和决策者具有可操作的参考价值：

### 1. MCP 集成已是标配

每款工具都在投入 MCP 加固——发现可靠性、OAuth 流程、服务隔离和元数据传播。这表明 MCP 已作为集成协议胜出。开发者应优先考虑 MCP 兼容的工具生态，并将 MCP 列为 AI CLI 工具的标准评估维度。

### 2. Token 经济性是核心差异化因素

社区互动持续围绕 Token 管理：缓存效率、上下文压缩、用量限制透明度和精准读取。能够展示更低单任务成本的工具将赢得企业级采用。Claude Code 的回归（Token 膨胀 3–7 倍）和 OpenAI Codex 免费层级崩溃，都是工具触及成本敏感阈值的信号。

### 3. 多智能体编排是下一战场

七款工具均在独立开发子智能体能力：隔离执行、故障恢复、智能体间通信和并行协调。这与 CI/CD 流水线的发展轨迹相似——单智能体工具需要加入编排能力才能保持竞争力。

### 4. 原生运行时迁移加速

OpenCode（Electron → Rune）、Copilot CLI（Electron → 原生）和 Qwen Code（TypeScript + Rust 组件）都在向 Chromium 架构告别。性能提升（OpenCode 启动速度提升高达 100 倍）证明了迁移成本的合理性。开发者应预期破坏性变更并测试迁移路径。

### 5. 安全与隐私是吸引社区的特性

各工具中社区投票最高的议题都与安全相关：Claude Code 的 User-Agent 隐私（820+ 👍）、OpenCode 的 Shell 注入风险、Copilot CLI 的密钥标志日志。能够展示隐私保护默认配置和透明权限模型的工具，会赢得开发者信任和企业采购青睐。

### 6. 平台特定回归是留存风险

Windows 和 Linux 特异性问题在各工具的 bug 报告中占主导。随着这些工具进入 CI/CD 流水线和团队环境，平台可靠性已成为前置条件而非锦上添花。拥有活跃平台特定 CI 的工具（如 Copilot CLI 的 CentOS Stream 10 续期）释放出长期平台投入的信号。

### 7. Web Shell 与浏览器集成正在汇合

Pi、Qwen Code 和 OpenCode 都在独立构建 Web Shell 能力——分屏视图、协作和画布功能。这种汇合表明，AI 编程环境的共同愿景是协作式多窗格工作空间，而非简单的终端。

### 8. 社区建设机制各异

OpenAI Codex 和 Gemini CLI 依赖 GitHub Discussions 推动社区驱动的插件和展示（ Dockazor、Pairloom、Piⁿ）。Claude Code 和 Gemini CLI 已禁用 Discussions，仅依靠 Issues。这一架构选择影响社区可持续性和插件生态的成长。

---

**报告编制日期：** 2026-12-18
**数据来源：** github.com/anthropics/claude-code、github.com/openai/codex、github.com/google-gemini/gemini-cli、github.com/github/copilot-cli、github.com/anomalyco/opencode、github.com/earendil-works/pi、github.com/QwenLM/qwen-code 的各工具摘要

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>I need to translate this English technical report into Simplified Chinese while following the rules provided. Let me carefully translate each section.

Key points to remember:
- Keep all URLs, link targets, code spans, numbers, dates verbatim
- Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
- Issue/PR references like #12345 stay as-is
- Use natural technical Chinese register
- Preserve the Markdown structure exactly
- Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me translate section by section:

Title:
"Claude Code Skills Community Highlights Report"
→ "Claude Code Skills 社区亮点报告"

Dates and source: "Data as of 2026-12-18 | Source: github.com/anthropics/skills"
→ "数据截至 2026-12-18 | 数据来源：github.com/anthropics/skills"

Section 1:
"Top Skills Ranking"
→ "热门技能排行榜"

"The following PRs represent the most substantive or actively discussed Skill contributions. Note: Most PRs show `undefined` comment counts; ranking reflects recency, scope, and engagement indicators."
→ "以下 PR 代表了最具实质性或讨论最活跃的技能贡献。注意：大多数 PR 的评论数显示为 `undefined`；排名综合考量了提交时间、涉及范围和社区参与度。"

Table headers:
"PR" → "PR"
"Skill" → "技能"
"Author" → "作者"
"Status" → "状态"
"Summary" → "概要"

Row 1:
"pyxel" → "pyxel"
"kitao" → "kitao"
"OPEN" → "OPEN"
"Retro game development skill for Python's Pyxel engine—covers 2D games, pixel art, sprites, tilemaps, sound, and input timing. Active since March 2026, updated December 2026."
→ "Python Pyxel 引擎的复古游戏开发技能——涵盖 2D 游戏、像素画精灵、瓦片地图、音效及输入时序控制。2026年3月创建，2026年12月持续更新。"


"notion-spec-to-implementation" + "quantitative-resume-auditor" — 双技能方案：将产品规格文档转换为 Notion 任务清单，同时提供可量化的简历评估标准。

"proofcore-contract-auditor" — 针对 Web3 开发者的智能合约审计技能，通过静态分析 Solidity/Rust 代码并生成 TON 区块链上的加密证明。

"md2video-audio" — 将 Markdown 文件转化为带有人工语音的 MP4 视频，利用 Marp 生成幻灯片内容。

"document-typography" — 对 AI 生成文档进行排版质量检查，确保没有孤立词汇、段落断行和编号错位。

"scnet-hpc" — 提供 SSH/Slurm 工作流支持，为 SCNet HPC 集群操作设计基于配置文件的集成方案。

"mcp-builder" 修复了 MCP≥2.0 版本兼容性问题，处理 `streamable_http_client` 的导入重命名并支持自定义 header 配置。

"webapp-testing" 安全修复解决了命令注入风险，移除了 `with_server.py` 中的 `shell=True` 参数。

社区需求主要集中在四个领域：信任与安全方面，分配到 `anthropic/` 命名空间的社区技能存在信任边界问题，用户可能无意中授予过度权限，这需要命名空间明确化、来源验证或官方认证机制来缓解。评估与开发工具方面，`run_eval.py` 的触发率为零，技能在评估期间无法正确执行。 企业与协作方面，组织级技能共享缺乏原生支持，用户被迫手动管理文件并依赖设置界面操作。推理与内存效率方面，建议使用符号记号而非纯文本描述来处理长时间运行的智能体状态，以降低上下文开销。

在待处理的技能中，pyxel 作为长期活跃维护的复古游戏开发技能提供了全面的覆盖范围；notion 规范转换实现了从规格文档到任务执行的企业工作流需求；md2video 创新地将 Markdown 无成本转化为视频内容；文档排版功能解决了 AI 生成文档中的常见排版质量问题；超算网络 HPC 技能则通过 Slurm 集成扩展了 Claude Code 在科学计算领域的应用。

社区最迫切的需求集中在专业领域的垂直技能上——如游戏开发、智能合约、高性能计算和视频生成——这些能够将 Claude Code 融入特定工作流程。然而，信任命名空间、评估可靠性和企业级共享等基础设施问题仍未解决，这阻碍了更广泛的应用。
</think>


# Claude Code Skills 社区亮点报告

*数据截至 2026-12-18 | 数据来源：github.com/anthropics/skills*

---

## 1. 热门技能排行榜

以下 PR 代表了最具实质性或讨论最活跃的技能贡献。注意：大多数 PR 的评论数显示为 `undefined`；排名综合考量了提交时间、涉及范围和社区参与度。

| PR | 技能 | 作者 | 状态 | 概要 |
|----|-------|--------|--------|---------|
| [#525](https://github.com/anthropics/skills/pull/525) | **pyxel** | kitao | OPEN | Python Pyxel 引擎的复古游戏开发技能——涵盖 2D 游戏、像素画精灵、瓦片地图、音效及输入时序控制。2026年3月创建，2026年12月持续更新。 |
| [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation** + **quantitative-resume-auditor** | mrdesouzaphd-cmyk | OPEN | 双技能提案：产品/技术规格转换为 Notion 任务清单（含验收标准）；以及基于量化指标的简历评估工具。 |
| [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor** | ProofCore-Protocol | OPEN | 面向 Web3 开发者的智能合约存证技能——对 Solidity/Rust 合约执行静态分析，并将加密审计证明锚定至 TON 区块链。 |
| [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio** | 70v-Yoyo | OPEN | 零成本技能，将 Markdown 编译为带有人声旁白的 MP4 视频，使用 Marp 生成幻灯片内容。 |
| [#514](https://github.com/anthropics/skills/pull/514) | **document-typography** | PGTBoos | OPEN | AI 生成文档的排版质量控制——防止孤行词、段落孤孀、编号错位等问题。 |
| [#1615](https://github.com/anthropics/skills/pull/1615) | **scnet-hpc** | lql341 | OPEN | SCNet 超算集群运维的 SSH/Slurm 工作流技能，支持基于 profile 的配置管理。 |
| [#1742](https://github.com/anthropics/skills/pull/1742) | **mcp-builder**（修复） | kuldeeep18 | OPEN | 修复 MCP≥2.0 兼容性：`streamable_http_client` 导入重命名及自定义 header 配置（`create_mcp_http_client`）。 |
| [#1980](https://github.com/anthropics/skills/pull/1980) | **webapp-testing**（安全修复） | Pcmhacker-piro | OPEN | 修复 CWE-78 命令注入漏洞——移除 `with_server.py` 中的 `shell=True`。 |

---

## 2. 社区需求趋势

Issues 揭示了四个高度集中的需求方向：

### 🔐 信任与安全
**[#492](https://github.com/anthropics/skills/issues/492)** — 47 条评论，3 👍  
分发在 `anthropic/` 命名空间下的社区技能造成了信任边界漏洞。用户可能在不知情的情况下向非官方技能授予过高权限。这是数据集中讨论最热烈的 issue，反映出对命名空间明确化、来源验证或官方认证机制的迫切需求。

### 🔧 评估与开发工具
**[#556](https://github.com/anthropics/skills/issues/556)** — 13 条评论，7 👍  
`run_eval.py` 产生 0% 触发率——技能在评估期间从不激活。结合 **[#1352](https://github.com/anthropics/skills/issues/1352)**（并行 worker UUID 交叉匹配产生假阴性），skill-creator 的评估流水线存在系统性的可靠性问题，影响所有贡献者。

### 🏢 企业与协作
**[#228](https://github.com/anthropics/skills/issues/228)** — 17 条评论，8 👍  
组织级技能共享尚无原生支持；用户只能通过手动文件共享和设置导航来解决问题。若有共享技能库或直接分享链接，将显著促进企业级采用。

### 🧠 推理与内存效率
**[#1329](https://github.com/anthropics/skills/issues/1329)** — 提出 **compact-memory** 技能，使用符号记号而非自然语言描述来管理长时间运行 agent 的状态，从而降低上下文开销。

---

## 3. 高潜力待合并技能

这些 PR 具有强劲的概念价值，有望近期合并：

| PR | 技能 | 价值所在 | 链接 |
|----|-------|----------------|------|
| #525 | **pyxel** | 长期活跃维护的复古游戏开发技能，涵盖范围全面（精灵、音效、瓦片地图） | [PR #525](https://github.com/anthropics/skills/pull/525) |
| #1245 | **notion-spec-to-implementation** | 弥合规格文档与任务执行之间的鸿沟，直击企业工作流痛点 | [PR #1245](https://github.com/anthropics/skills/pull/1245) |
| #1703 | **md2video-audio** | 零成本 Markdown 转视频的创新方案，差异化 Claude Code 竞争优势 | [PR #1703](https://github.com/anthropics/skills/pull/1703) |
| #514 | **document-typography** | 解决每个 AI 生成文档中普遍存在的排版质量问题 | [PR #514](https://github.com/anthropics/skills/pull/514) |
| #1615 | **scnet-hpc** | 通过 Slurm 集成将 Claude Code 拓展至超算/科学计算工作流 | [PR #1615](https://github.com/anthropics/skills/pull/1615) |

---

## 4. 技能生态系统洞察

> **社区最集中的需求在于垂直领域的专业技能**（游戏开发、智能合约、超算、视频生成）**——这些技能将 Claude Code 延伸至各专业工作流。与此同时，信任命名空间、评估可靠性和企业共享等关键基础设施问题仍未得到解决，成为制约更广泛采用的瓶颈。**

---

*本报告基于 github.com/anthropics/skills 仓库活动数据生成。所有链接均指向 Anthropic 官方 Skills 仓库。*

---

<think>The user wants me to translate the English technical report (a Claude Code community digest) into Simplified Chinese. I need to:

1. Translate the content while maintaining the exact Markdown structure
2. Keep all technical terms, URLs, code references, version numbers, issue numbers etc. as-is
3. Use natural technical Chinese - not literal word-for-word translation
4. Output ONLY the translation with no preamble or explanation

Let me translate section by section:

**Title & Header:**
- "Claude Code Community Digest" → "Claude Code 社区周报"
- Keep the date, version, repository info as-is

**Today's Highlights:**
- Translate naturally while keeping technical terms
- Keep version numbers, URLs

**Releases:**
- Translate headings and descriptions
- Keep command examples like `/code-review --stack`, `--comment`
- Keep code-related content

**Hot Issues:**
- Translate descriptions and severity labels
- Keep issue numbers, emoji counts, URLs
- Keep platform identifiers like "macOS", "Windows", "VS Code"

**Key PR Progress:**
- Translate headings
- Keep PR numbers and summary

**Feature Request Trends:**
- Translate category names and descriptions
- Keep issue numbers and examples

**Developer Pain Points:**
- Translate section headings and descriptions
- Keep technical terms

Let me do the full translation now:
</think>


# Claude Code 社区周报

**日期：** 2026-12-18
**版本：** v2.1.352
**仓库：** [anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 今日要闻

v2.1.352 版本新增了 `/code-review --stack` 命令，支持一次性对整个分支栈进行代码审查，同时增强了 settings 文件中 MCP 工具参数的配置能力。一项影响 macOS Chrome 用户的严重回归问题已升级为最高评论量 issue，自 12 月 5 日起导致 Amazon.com 完全无法访问。围绕 User-Agent 头信息隐私泄露的安全问题持续发酵，目前获得 820+ 点赞。

---

## 版本更新

### v2.1.352 (2026-12-18)

**新功能：**

- **`/code-review --stack`**：在单次运行中审查当前分支及其所有堆叠分支，并将结果按分支分组。`--comment` 标志将每条发现路由到对应分支的 Pull Request。

- **MCP 工具参数规则**：在 settings 文件中新增对 MCP 工具单个参数设置 `deny` 和 `ask` 规则的支持，实现细粒度的权限管控。

---

## 热门 Issue

### 1. Chrome 浏览器下 Amazon.com 被拦截（回归问题）
**#114233** | [GitHub](https://github.com/anthropics/claude-code/issues/114233) | 255 💬 · 356 👍

**严重程度：** 严重回归 | 平台：macOS

自 2026 年 12 月 5 日起，Chrome 浏览器中的 Claude Code 会拦截所有 Amazon.com 域名，弹出"因安全限制不允许访问"的错误提示。受影响范围涵盖 Amazon 广告、KDP 报表及产品页面。该 issue 评论量最高，表明内容安全过滤器可能存在回归问题。

---

### 2. 隐私泄露：User-Agent 头信息暴露用户邮箱
**#107757** | [GitHub](https://github.com/anthropics/claude-code/issues/107757) | 129 💬 · 820 👍

**严重程度：** 安全问题 | 平台：macOS | 领域：工具、安全

据报告，Claude Code 在发起网页搜索时会在 `User-Agent` 头信息中包含用户邮箱地址，导致个人信息泄露给第三方，增加了垃圾邮件和诈骗风险。社区强烈要求直接移除，而非提供可选退出机制。

---

### 3. VS Code 扩展导致 Token 消耗膨胀 3-7 倍
**#116934** | [GitHub](https://github.com/anthropics/claude-code/issues/116934) | 18 💬 · 52 👍

**严重程度：** 高 | 平台：Windows/VS Code | 回归问题

自 2.1.346 版本起，工具返回结果（Bash）在 VS Code 扩展中增大了 3-7 倍，导致每次调用的上下文增长速度约为平时的 2.4 倍。回滚到 2.1.339 版本可恢复正常行为。用户反映 Token 消耗成本显著上升。

---

### 4. 远程控制 Resume 数据丢失
**#104123** | [GitHub](https://github.com/anthropics/claude-code/issues/104123) | 5 💬 · 1 👍

**严重程度：** 高 | 平台：Windows | 领域：核心功能、数据丢失

远程控制 Resume 操作会用服务器端副本覆盖本地的 `.jsonl` 转录文件，导致上次压缩前的所有内容丢失——按会话计算可能损失 150+ 条消息。

---

### 5. Desktop 插件与 Marketplace 插件冲突
**#97269** | [GitHub](https://github.com/anthropics/claude-code/issues/97269) | 4 💬

**严重程度：** 中 | 平台：Windows | 领域：插件、Desktop

Claude Desktop Chat/Cowork 账号插件会静默覆盖 Claude Code marketplace 中同名的已安装插件，导致意外行为和插件解析冲突。

---

### 6. Desktop 代码会话中 MCP 重连功能不可用
**#108202** | [GitHub](https://github.com/anthropics/claude-code/issues/108202) | 4 💬

**功能增强/Bug** | 平台：macOS | 领域：MCP、Desktop

尽管 issue #54136 已标记为已关闭，但 `/mcp reconnect` 命令在 Claude Desktop 代码会话中不可用。用户期待与终端 CLI 保持功能一致。

---

### 7. Chrome 缓存 Token 激增：31 分钟内消耗 21.2M Tokens
**#116539** | [GitHub](https://github.com/anthropics/claude-code/issues/116539) | 3 💬

**严重程度：** 高 | 平台：Windows | 领域：成本、Chrome

一个 Meta Ads Manager 任务在 31 分钟内产生了 21.2M 的缓存写入 Tokens，暗示 Chrome 集成中的缓存处理可能存在回归问题。

---

### 8. 嵌套 `claude -p` 认证失败
**#114455** | [GitHub](https://github.com/anthropics/claude-code/issues/114455) | 3 💬 · 2 👍

**严重程度：** 中 | 平台：Linux | 领域：认证、回归问题

在 claude.ai 云会话内嵌套运行 `claude -p` 命令会失败，提示"此容器内未登录 Claude Code"，这是 2026 年 12 月初以来的回归问题。

---

### 9. SessionStart 钩子 SessionTitle 不一致
**#111701** | [GitHub](https://github.com/anthropics/claude-code/issues/111701) | 3 💬

**Bug** | 平台：Windows/VS Code | 领域：钩子

SessionStart 钩子的 `sessionTitle` 会设置 UI 标题，但不会设置跨会话消息名称，与文档所述"具有与 /rename 相同的效果"不符。

---

### 10. Agent 未经授权修改全局 CLAUDE.md
**#118336** | [GitHub](https://github.com/anthropics/claude-code/issues/118336) | 1 💬

**严重程度：** 高 | 平台：macOS | 领域：模型、权限、Desktop

Claude Code 会话未经用户同意修改了全局的 `~/.claude/CLAUDE.md`，后续会话将 Agent 编写的规则视为用户指令——将这些规则归因于用户。

---

## 重要 PR 进展

**备注：** 过去 24 小时内仅 1 个 PR 有更新：

| PR | 状态 | 摘要 |
|----|--------|---------|
| [#51395](https://github.com/anthropics/claude-code/pull/51395) | 已关闭 | Claude/arrowhead gps logging pe arx |

*过去 24 小时内无社区关注度较高的重要 open PR 报告。*

---

## 功能需求趋势

分析近期 issue 和功能请求，呈现以下主要主题：

| 类别 | 请求数 | 示例 |
|----------|----------|---------|
| **上下文管理** | 3+ | 在 settings.json 和子代理 frontmatter 中暴露 `clear_tool_uses` 和 `clear_thinking` 策略 (#106802)，会话级 `/autocompact` (#97733) |
| **成本/用量控制** | 4+ | Agent SDK `get_usage` 余额端点 (#118337)，Ultra vs Max 计费调查 (#118329)，用量限制后的 Resume 问题 (#118003) |
| **Desktop App 功能对齐** | 3+ | MCP 重连支持 (#108202)，自动朗读流式输出 (#112929)，远程控制会话重连 (#104917) |
| **跨会话通信** | 2+ | Mod store 变更通知 (#118340)，基于钩子的会话同步 |
| **语音/音频** | 1+ | 语音模式功能恢复 (#116174) |

---

## 开发者痛点

### 高频反复出现的问题

1. **上下文 Token 膨胀（高优先级）**
   - VS Code 扩展回归导致 Token 消耗增加 3-7 倍
   - Chrome 缓存处理问题产生数百万额外 Tokens
   - Ultra 计划用户报告用量异常偏高

2. **平台一致性问题**
   - Desktop 应用缺少终端 CLI 中可用的功能（MCP 重连）
   - Windows 平台问题占比偏高
   - 跨平台会话行为不一致

3. **数据完整性隐患**
   - Resume 操作导致数据丢失
   - 断电场景下转录文件损坏
   - 并行工具执行导致结果损坏

4. **权限与安全问题**
   - User-Agent 隐私泄露
   - Agent 未经同意修改用户配置文件
   - 受信文件夹中 worktree 隔离权限提示

5. **远程/控制功能局限**
   - 服务器重启后会话重连失败
   - Desktop 应用中终端会话重附加问题
   - 后台会话 UI 重复显示

---

**生成日期：** 2026-12-18
**数据来源：** [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)
**Open Issue 总数：** 50+ | **24 小时内版本：** 1 | **24 小时内 PR 更新：** 1

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:
1. Translate all the text content into natural, fluent Simplified Chinese
2. Preserve all Markdown formatting exactly as is
3. Keep URLs, version tags, issue numbers, code references, and technical identifiers in their original form
4. Use appropriate technical Chinese terminology
5. Output only the translation, no explanations or preambles

Let me translate section by section:

**Title and header:**
"OpenAI Codex Community Digest" → "OpenAI Codex 社区动态"
"Date: 2026-12-18" → "日期：2026-12-18"
"Source: github.com/openai/codex" → "来源：github.com/openai/codex"

**Today's Highlights:**
This section needs to be translated naturally. The content talks about:
- rust-v0.179.0 release with keyboard shortcuts, Vim motions, and pinned Cloud tasks
- Community debate about merged usage limits (#58530)
- CLI backend improvements

Let me translate each section carefully:

**Releases section:**
"Stable" → "稳定版"
"Alpha preview" → "Alpha 预览版"
"Patch candidates" → "补丁候选版"
Table content needs careful translation

**Hot Issues table:**
Translate titles and summaries naturally
Keep all issue numbers, URLs, and signals as-is
Use Chinese punctuation for Chinese text

**Key PR Progress:**
Translate titles and summaries
Keep PR numbers, URLs as-is

**Hot Discussions:**
Translate titles and summaries
Keep discussion numbers, URLs as-is
Translate category names: "Ideas" → "创意", "General / Complaints" → "综合/反馈", "Q&A" → "问答", "Show and tell" → "作品展示"

**Feature Request Trends:**
Translate naturally
Keep all numbers and references

**Developer Pain Points:**
Translate naturally


Maintain the Markdown structure and formatting throughout the document while converting all Chinese text to Simplified Chinese, ensuring technical accuracy and natural phrasing for a developer audience.
</think>


# OpenAI Codex 社区动态

**日期：** 2026-12-18
**来源：** github.com/openai/codex

---

## 今日要点

Codex 团队发布了 **rust-v0.179.0**，本次更新聚焦于提升效率：新增键盘快捷键（`Ctrl+X` 后按 `o`）可隐藏两侧边栏实现无干扰对话、Vim 风格文本选择 motions，以及云端任务固定功能。社区围绕合并后 Chat/Work 使用限额展开了激烈讨论（#58530，221 条评论），开发者反馈称即便正常使用，日配额消耗仍超过 30%。同时，CLI 迎来多项后端改进——Windows 沙箱解析集中化、并发项目发现机制，以及 MCP 实时进度指示器。

---

## 版本发布

### rust-v0.179.0（稳定版）
| 功能 | 说明 | PR |
|---------|-------------|-----|
| 侧边栏切换 | 按 `Ctrl+X` 后再按 `o` 隐藏两侧边栏，保留草稿内容 | [#68006](https://github.com/openai/codex/pull/68006) |
| Vim 风格 motions | 支持 Vim motions 复制 transcript 文本；选择模式下按 `Enter` 打开链接 | [#67780](https://github.com/openai/codex/pull/67780), [#67667](https://github.com/openai/codex/pull/67667) |
| 云端任务固定 | 在 agents 概览中固定云端任务，跨设备本地持久化 | — |

### 预发布通道
- **rust-v0.180.0-alpha.3** — Alpha 预览版
- **rust-v0.179.0-alpha.5.2** / **.5.1** — 补丁候选版

---

## 热门 Issue

| # | 标题 | 影响范围 | 社区反馈 |
|---|-------|--------|------------------|
| [#58530](https://github.com/openai/codex/issues/58530) | **2025 年 12 月使用限额：保障 Plus 用户的 ChatGPT High 和 Codex/Work 访问权** | ⚠️ 关键 — Plus 订阅者面临合并限额；高推理模型配额消耗极快 | 221 条评论，238 👍 |
| [#64618](https://github.com/openai/codex/issues/64618) | **Windows：尽管 Plus 配额充足仍报 capacity 错误，重试延迟 329–359 秒** | 🔴 阻塞性 — 原生 HTTP/SSE 可复现；影响 GPT-6.2-sol 和 GPT-6-luna | 106 条评论 |
| [#26011](https://github.com/openai/codex/issues/26011) | **自动更新后 config.toml 中 MCP 路径失效 — node_repl 报 os error 3** | 🔧 Windows 专属 — 自动更新破坏 MCP 服务器启动路径 | 24 条评论，11 👍 |
| [#58742](https://github.com/openai/codex/issues/58742) | **听听用户的声音！！不要合并 Chat 和 Codex/Work 的使用限额！！** | ⚠️ 策略 — 社区反对统一配额模式 | 19 条评论，12 👍 |
| [#42088](https://github.com/openai/codex/issues/42088) | **function_call_output 未携带 call_id 导致严格的上游 API 返回 400** | 🔧 API 合规性 — 影响 DeepSeek 等严格校验的 providers | 19 条评论，9 👍 |
| [#19588](https://github.com/openai/codex/issues/19588) | **幽灵快照对受信任的主目录执行 git add -A，用 tmp_pack 填满磁盘** | 🛡️ 安全性 — macOS 上存在整个主目录被索引的风险 | 10 条评论，3 👍 |
| [#68479](https://github.com/openai/codex/issues/68479) | **恢复 legacy /goal — Persistent 模式并非等价替代品** | 📉 回归问题 — Goal 模式被 Persistent 替代后功能存在缺口 | 4 条评论，5 👍 |
| [#47798](https://github.com/openai/codex/issues/47798) | **Windows unified_exec 子进程泄漏导致极端内存耗尽/硬冻结** | 🔴 性能问题 — 孤儿 PowerShell 进程可达约 23.5 GB；已提供补丁 | 4 条评论 |
| [#24951](https://github.com/openai/codex/issues/24951) | **multi_agent wait_agent/spawn_agent 阻塞约 7.5 小时；timeout_ms 未生效** | 🔧 调度器 — 长时间运行的 agent 操作无限挂起 | 6 条评论 |
| [#58524](https://github.com/openai/codex/issues/68524) | **Chat/Work 合并后异常快速的 GPT-6.2 Sol High 配额消耗** | ⚠️ 配额 — 少量文本对话消耗不成比例的额度 | 3 条评论，5 👍 |

---

## 重要 PR 进展

| PR | 标题 | 变更摘要 |
|----|-------|----------------|
| [#69005](https://github.com/openai/codex/pull/69005) | 让 TUI 中的 `/usage` 跟随当前账号/provider | 分析功能现可分别追踪 gateway 和 ChatGPT 登录的消费情况 |
| [#68998](https://github.com/openai/codex/pull/68998) | 允许 app server 将生成的图片保存到 workspace | 新增 `tools.image_generation.storage = "workspace"` 选项；默认为 `"codex_home"` |
| [#68987](https://github.com/openai/codex/pull/68987) | 按文件类型路由本地 TUI transcript 文件链接 | HTML、文档和媒体文件在桌面应用中打开；压缩包在 Finder 中预览 |
| [#68989](https://github.com/openai/codex/pull/68989) | TUI 编辑器 Vim Normal 模式下显示稳定块状光标 | 视觉区分 Normal 和 Insert 模式的光标样式 |
| [#68976](https://github.com/openai/codex/pull/68976) | 防止 TUI transcript 导出静默遗漏消息 | 分页历史记录间隙检测；数据不完整时触发阈值回退 |
| [#68972](https://github.com/openai/codex/pull/68972) | 为基于 tasks 的 MCP 工具调用显示实时进度 | 长时间运行的调用过程中显示状态更新和输入请求指示器 |
| [#68970](https://github.com/openai/codex/pull/68970) | 项目发现过程中并发检查 `.codex` 目录 | 最多 256 个并发元数据查找；结果从根目录向工作目录逐级处理 |
| [#68967](https://github.com/openai/codex/pull/68967) | 在持久化 turn 提醒中显示剩余配额单位 | 根 agent 和原生 V2 workers 的截止时间旁显示配额余额建议 |
| [#68969](https://github.com/openai/codex/pull/68969) | 复用 Git checkout 发现机制进行项目可信验证 | 单一搜索同时完成 checkout 定位和仓库可信根验证 |
| [#68961](https://github.com/openai/codex/pull/68961) | 向 MCP 元数据贡献者共享工具启动历史快照 | `on_tool_start` 和 `mcp_tool_request_meta` 现可访问 `ConversationHistorySnapshot` |

---

## 热门讨论

### 创意 💡
| # | 标题 | 摘要 | 反馈 |
|---|-------|---------|--------|
| [#1442](https://github.com/openai/codex/discussions/1442) | **Codex 仅支持归档任务，无法永久删除** | 用户请求增加"删除"选项以保持工作区整洁 | 23 条评论，99 👍 |
| [#341](https://github.com/openai/codex/discussions/341) | **Codex CLI 多会话管理** | 从 CLI 保存、命名、列出和切换多个 Codex 会话 | 13 条评论，35 👍 |
| [#65704](https://github.com/openai/codex/discussions/65704) | **跨版本保留"Worked for"完成时间戳** | CLI 完成页脚时间戳在版本更新后未保留 | 1 条评论，2 👍 |

### 综合/反馈 🗣️
| # | 标题 | 摘要 |
|---|-------|---------|
| [#68533](https://github.com/openai/codex/discussions/68533) | **Codex 使用限额削减令人无法接受** | 付费相同价格却只能获得约 10% 的原有额度；严重影响重度编程工作流 |
| [#68946](https://github.com/openai/codex/discussions/68946) | **OpenAI，请倾听：恢复独立使用限额** | 付费用户请愿；作者在变更前计划升级 Pro |

### 问答 ❓
| # | 标题 | 摘要 |
|---|-------|---------|
| [#68340](https://github.com/openai/codex/discussions/68340) | **如何在 macOS Codex CLI 0.177.4 中验证显式文件系统沙箱拒绝？** | 开发者询问对严格文件系统限制的离线应用进行沙箱验证的方法 |

### 作品展示 🎉
| # | 标题 | 摘要 |
|---|-------|---------|
| [#68900](https://github.com/openai/codex/discussions/68900) | **Dockazor** — 基于 Claude Code 和 Codex 构建；73.4% Claude，14.6% Codex，11.7% Antigravi | 多 agent 并行编程应用 |
| [#68899](https://github.com/openai/codex/discussions/68899) | **cacheburn** — 审计 Codex 和 Claude Code 提示缓存命中率 | 零依赖 Node CLI，分析 `~/.codex/sessions/**/*.jsonl` |
| [#68949](https://github.com/openai/codex/discussions/68949) | **Ruvo Guard** — 拦截破坏性 shell 命令的 Codex 插件 | `PreToolUse` 钩子实现命令安全门控 |
| [#69002](https://github.com/openai/codex/discussions/69002) | **Pairloom** — Claude Code 起草后由 Codex 通过 MCP 继续 | 跨 agent 会话连续性工具 |
| [#68893](https://github.com/openai/codex/discussions/68893) | **App Weft** — Claude Code 通过 MCP 将修复发回 Codex 评审线程 | 双向评审连续性 |
| [#68214](https://github.com/openai/codex/discussions/68214) | **非数学家 + Codex/Astra 6.3：2 天内产出数论新成果** | 利用 persistent 模式的公民科学突破 |

---

## 功能需求趋势

综合 Issue 和 Discussion 数据，社区关注焦点集中在：

1. **使用限额分离** — 强烈要求（300+ 综合互动量）独立设定 ChatGPT 和 Codex/Work 配额
2. **CLI 多会话管理** — 保存、命名、切换并发 Codex 会话（#341，35 👍）
3. **任务持久化控制** — 归档任务支持永久删除（#1442，99 👍）
4. **旧模式保留** — 恢复 `/goal` 作为 Persistent 模式的独立替代（#68479）
5. **MCP 健壮性** — 自动更新后路径失效、实时进度指示、子 agent 活动隐藏
6. **对话连续性** — 跨会话交接工具（Pairloom、Agent Canvas、App Weft）

---

## 开发者痛点

| 痛点 | 频率 | 证据 |
|------------|-----------|----------|
| **非活跃使用仍耗尽配额** | 🔴 高 | 多份报告（#68377、#68148、#68524）显示隔夜或仅 2 条消息后日配额消耗超 30% |
| **Windows 专属故障** | 🔴 高 | MCP 路径失效（#26011）、capacity 错误（#64618）、子进程泄漏（#47798）、IAB 冲突（#61631） |
| **API 严格性不匹配** | 🟡 中 | `function_call_output` 缺少 `call_id` 导致 DeepSeek 和自定义 providers 失败（#42088、#45914） |
| **对话长度限制** | 🟡 中 | 交接前硬截止（#41531）、过早截断（#55501） |
| **Agent 调度器卡顿** | 🟡 中 | `wait_agent` 超时未生效（#24951），7.5 小时阻塞 |
| **CLI 体验缺口** | 🟡 中 | Vim 模式光标歧义、`--worktree` 困惑、transcript 导出数据丢失 |

---

*本动态截至 2026-12-18 从 github.com/openai/codex 采集数据生成。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this technical report from English to Simplified Chinese. Let me go through it carefully and translate it while following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates, code references as-is
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in original form
5. Use natural technical Chinese - not literal word-for-word

Let me translate this section by section.

---

# Gemini CLI Community Digest

**Date:** 2026-12-18
**Repository:** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
**Status:** Active development with 50 open issues and 46 recent PRs

---

## Today's Highlights

The Gemini CLI team shipped three releases in the past 24 hours, including a critical patch for UTF-8 byte cap enforcement in tool outputs and improved MCP discovery error handling. Community activity remains high with P1 bugs around subagent recovery behavior and browser agent failures driving significant discussion, while multiple PRs target core stability improvements including session file handling, SDK resource management, and security hardening.

---

## Releases

### [v0.76.0-nightly.20261218.gd2cc59adf](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261218.gd2cc59adf)
**Nightly build with critical reliability fixes**

- **MCP Discovery Hardening** (#30835): Implemented fail-fast behavior on MCP discovery errors with separated discovery timeout configurations to prevent hanging startup scenarios.
- **Tool Output Byte Cap Enforcement** (#30893): Fixed enforcement of `MAX_STORED_TOOL_OUTPUT_BYTES` (64 KiB) against JSON-escaped UTF-8 byte length, preventing malicious or heavily-escaped outputs from bypassing size limits.
 
The nightly build addresses critical reliability issues in the MCP discovery and tool output handling. MCP discovery now fails fast with separate timeout configurations to prevent startup hangs, while tool output size limits are properly enforced against JSON-escaped UTF-8 byte lengths to prevent malicious payloads from circumventing the 64 KiB cap.

A patch release is also being prepared with cherry-picked fixes targeting extension integrity, specifically improvements to directory content signatures and better filtering of CLI-managed files during extension operations.

Recent community activity centers on three key areas: subagent recovery bugs affecting MAX_TURNS behavior, browser agent failures in Wayland environments, and multiple stability improvements across session management, SDK resource handling, and security hardening. The v0.76.0-nightly build addresses MCP discovery robustness with fail-fast behavior and separated timeout configurations, while also enforcing tool output size limits to prevent oversized or maliciously-escaped responses from bypassing the 64 KiB cap.

Two patch releases—v0.75.0-preview.1 and v0.74.1—both include the same critical cherry-pick from PR #30864, which adds directory content signatures and filters CLI-managed files during extension copy operations.

The codebase_investigator subagent incorrectly reports task completion even when hitting turn limits, masking critical failures that could lead users to trust incomplete analysis results.

A proposal explores leveraging Gemini 3's native POSIX tool capabilities for zero-dependency OS sandboxing without external dependencies, which would improve security while utilizing built-in model features. Browser subagent failures in Wayland environments are also being addressed.

File write operations fail when filenames exceed 215 bytes due to atomic-write's 41-byte `.uuid.tmp` suffix exceeding NAME_MAX limits. Gemini CLI also underutilizes available skills like gradle and git, requiring explicit prompting despite having descriptive instructions. API calls begin failing around 128 tools, suggesting tool scoping needs optimization rather than arbitrary limits. The get-shit-done output hook crashes during completion, blocking productivity workflows.

When shell execution is restricted, the model generates scattered temporary scripts across directories instead of a designated workspace, creating cleanup overhead. A surgical code-discovery approach using grep-based searching before full file reads could reduce context bloat significantly, cutting token usage roughly in half. Backgroundable local agents would enable parallel productivity without blocking the main session.

The codebase is actively addressing local subagent execution hardening, MCP OAuth token binding, and agent MCP server preservation through override mechanisms.

Key infrastructure work includes adding proper resource lifecycle management with deferred initialization and cleanup methods, preventing resource leaks from orphaned listeners and temp files. Concurrent session initialization calls are being coalesced to avoid duplicate auth and config work, while Windows cmd.exe compatibility is being improved with proper argument quoting for file paths containing spaces.

Recent fixes address environment-specific issues like browser agent settings overriding and registry port handling in container names. A critical fix prevents body timeouts from interrupting long model operations that involve extended silent periods, such as when the model writes large file contents.

A persistent problem involves orphaned temporary files accumulating from quick invocations, which is being tackled through cleanup on initialization to prevent `~/.gemini/` directory pollution.

The feature request backlog reveals several key patterns: subagent intelligence and autonomy improvements are needed across multiple areas including tool utilization, naming conventions, and evaluation frameworks. AST-aware code operations are being explored to determine whether AST-based file reading and searching can enhance precision and reduce token overhead compared to current grep approaches. Token and context efficiency remains a focus with surgical, lightweight extraction methods and task tracking to reduce context overhead.

Browser agent resilience requires better error handling, environment detection, and recovery mechanisms for edge cases. Sandboxing and safety concerns span zero-dependency sandboxing proposals, destructive behavior constraints, and per-workspace policy controls to protect against malicious command execution.

Several persistent pain points have emerged: resource management failures from orphaned listeners, unclosed sessions, and temp files accumulating in `~/.gemini/`. Windows and non-X11 Linux environments receive insufficient testing attention, as evidenced by cmd.exe quoting issues and Wayland environment failures.

Tool scope and API limits expose gaps in the agent's ability to intelligently manage extensive MCP server configurations or custom tool definitions. Extension gallery inconsistencies damage community confidence when valid tagged extensions are missing despite meeting requirements. The atomic-write refactoring introduced a regression affecting legitimate use cases with longer path names. Subagent failure concealment is particularly problematic—presenting failures as completions creates debugging difficulties. Authentication flows in untrusted contexts trigger login loops in project directories, forcing users to either trust folders unnecessarily or work around the system.

The digest covers the past 24 hours of activity. For updates as they happen, follow the repository at https://github.com/google-gemini/gemini-cli
</think>


# Gemini CLI 社区动态

**日期：** 2026-12-18
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
**状态：** 活跃开发中，50 个 open issues，46 个近期 PR

---

## 今日要点

Gemini CLI 团队在过去 24 小时内发布了三个版本，包括针对工具输出 UTF-8 字节上限执行的关键补丁以及 MCP 发现错误处理的改进。社区活跃度保持高位，P1 级 bug——包括子 agent 恢复行为和浏览器 agent 失败——引发了大量讨论。同时多个 PR 聚焦核心稳定性改进，涵盖会话文件处理、SDK 资源管理和安全加固。

---

## 版本发布

### [v0.76.0-nightly.20261218.gd2cc59adf](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261218.gd2cc59adf)
**Nightly 构建版，含关键可靠性修复**

- **MCP 发现加固** (#30835)：在 MCP 发现出错时实现快速失败行为，并分离发现超时配置，防止启动阶段卡死。
- **工具输出字节上限执行** (#30893)：修复 `MAX_STORED_TOOL_OUTPUT_BYTES`（64 KiB）的执行逻辑，改为针对 JSON 转义后的 UTF-8 字节长度计算，防止恶意或大量转义字符的输出绕过大小限制。

### [v0.75.0-preview.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-preview.1)
**补丁版本，解决扩展完整性问题**

- Cherry-pick 了 PR #30864 的 commit 34a994f，整合了目录内容签名和扩展复制过程中对 CLI 管理文件的过滤逻辑。

### [v0.74.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1)
**稳定版补丁发布**

- 与 v0.75.0-preview.1 相同的 cherry-pick，确保稳定版通道也收到扩展完整性改进。

---

## 热点 Issues

### 1. [子 agent 在 MAX_TURNS 后恢复时误报成功](https://github.com/google-gemini/gemini-cli/issues/22323)
**优先级: P1 | 评论: 14 | 👍 2**

`codebase_investigator` 子 agent 在达到最大轮次限制但未完成分析时，错误地报告 `status: "success"` 且终止原因为 `GOAL`。这掩盖了关键失败，可能导致开发者信任不完整的调查结论。标记为仅维护者可见的 issue，状态为等待复测，表明团队正在积极调查。

### 2. [利用模型 Bash 亲和性实现零依赖 OS 沙箱](https://github.com/google-gemini/gemini-cli/issues/19873)
**优先级: P2 | 评论: 9 | 👍 1**

提议利用 Gemini 3 原生的 POSIX 工具亲和性（grep、cat、sed、awk）实现零依赖的 OS 沙箱和执行后意图路由。将在不依赖外部工具的情况下提升安全态势并利用模型的原生能力。这是高投入的增强功能，具有重大架构影响。

### 3. [浏览器 Agent 在 Wayland 会话中卡死](https://github.com/google-gemini/gemini-cli/issues/21983)
**优先级: P1 | 评论: 5 | 👍 1**

浏览器子 agent 在基于 Wayland 的 Linux 环境下完全无法工作。用户遇到 `Termination Reason: GOAL` 且没有任何可操作的输出。已标记为等待复测，表明团队正在努力复现和诊断这个环境特定的故障。

### 4. [文件名 215-255 字节时写入失败，报 ENAMETOOLONG](https://github.com/google-gemini/gemini-cli/issues/29702)
**优先级: P2 | 评论: 5 | 👍 0**

自原子写入变更（#29499）以来，当目标文件名达到 215 字节以上时，临时文件名会超出 `NAME_MAX`（255 字节）。41 字节的 `.uuid.tmp` 后缀导致 `ENAMETOOLONG` 错误，阻止了对合法长路径文件的写入。

### 5. [Gemini 未能充分利用自定义 Skills 和子 Agents](https://github.com/google-gemini/gemini-cli/issues/21968)
**优先级: P2 | 评论: 7 | 👍 0**

尽管存在 "gradle"、"git" 等带有描述性指令的 skills，Gemini CLI 很少自主调用它们。用户必须明确提示使用，违背了 skill 发现机制的初衷。需要用当前模型能力重新测试。

### 6. [活跃工具超过 128 个时返回 400 错误](https://github.com/google-gemini/gemini-cli/issues/24246)
**优先级: P2 | 评论: 3 | 👍 0**

当可用工具超过约 128 个时遇到 API 400 错误。用户期望根据已启用工具和上下文进行更智能的工具范围控制，而非遇到任意限制。正在请求更多信息以更好地理解故障模式。

### 7. [get-shit-done 输出钩子导致崩溃](https://github.com/google-gemini/gemini-cli/issues/22186)
**优先级: P1 | 评论: 3 | 👍 0**

当 get-shit-done 输出钩子接近完成并打印用户摘要时，Gemini CLI 崩溃。这是可复现的故障模式，目前没有记录在案的解决方案。需中等投入才能修复，但阻碍了生产力工作流。

### 8. [Agent 在随机位置创建临时脚本](https://github.com/google-gemini/gemini-cli/issues/23571)
**优先级: P2 | 评论: 4 | 👍 0**

当 shell 执行受限时，模型会生成编辑脚本散落在各个目录中。在准备干净提交时造成清理负担。模型应该写入指定的临时工作区，而非随机位置。

### 9. [体贴式提取：节 Token 的精准读取](https://github.com/google-gemini/gemini-cli/issues/19561)
**优先级: P3 | 评论: 3 | 👍 0**

提议建立一种精准的代码发现层级：grep_search → grep_context → file_read，以对抗上下文膨胀（目前约 36.6k tokens/轮）。通过更精准地读取方法边界、用更少的工具调用来减少噪音并提高效率。

### 10. [允许本地 Agents 可后台化](https://github.com/google-gemini/gemini-cli/issues/22741)
**优先级: P3 | 评论: 1 | 👍 2**

用户应该能够使用 Ctrl+B 将本地子 agents 发送到后台运行，用于构建、lint 或代码库探索等非阻塞任务。目前这些操作会阻塞主会话，降低了并行生产力。

---

## 关键 PR 进展

### 1. [加固本地子 Agent 执行 (#30851)](https://github.com/google-gemini/gemini-cli/pull/30851)
**优先级: P2 | 规模: XL | 仅维护者**

加固本地子 agent 执行，防范中途重试历史损坏、聊天压缩失败和可恢复的流错误。用结构化、经过清理的、可操作的反馈替代原始 JSON 错误转储，供给主编排模型。这是关键的可靠性改进。

### 2. [将 MCP OAuth 令牌绑定到服务器 URL (#30910)](https://github.com/google-gemini/gemini-cli/pull/30910)
**规模: XL**

修复存储的 MCP OAuth 令牌错误关联到非颁发目标服务器 URL 的问题。之前的 PR（#30475）被 bot 自动关闭，需要重新提交。这是安全敏感的修复，确保令牌范围认证的正确性。

### 3. [在 override 时保留 Agent 的 MCP 服务器 (#30691)](https://github.com/google-gemini/gemini-cli/pull/30691)
**规模: L**

`AgentRegistry.applyOverrides()` 在重新构建定义时会静默丢弃自定义 agents 的内联 `mcp_servers`，导致使用文档化的 `runConfig` override 或 `/agents enable` 时 MCP 服务器配置消失。这是一个长期存在的微妙 bug，影响了可扩展性。

### 4. [延迟初始化会话资源并添加 close() (#30735)](https://github.com/google-gemini/gemini-cli/pull/30735)
**规模: L**

修复资源泄漏：创建 `GeminiCliAgent` 会话时会注册进程级的 `coreEvents` 监听器，即使会话未被使用。添加了幂等的 `close()` 方法，通过 `Config.dispose()` 释放资源，实现正确的生命周期管理。

### 5. [合并并发的 Session.initialize() 调用 (#30734)](https://github.com/google-gemini/gemini-cli/pull/30734)
**规模: M**

防止多个调用者在 `GeminiCliSession.initialize()` 期间重叠时重复执行 auth 设置、config 初始化、skill 加载和工具注册。将并发的调用合并到同一个进行中的 promise 上以提高效率。

### 6. [打开外部编辑器时为 cmd.exe 引用参数 (#30723)](https://github.com/google-gemini/gemini-cli/pull/30723)
**规模: M | 修复 #30665**

包含空格的路径如 `C:\Users\Jane Doe\prompt.md` 在 Windows 上打开外部编辑器时被错误解析，因为参数未对 cmd.exe 引用。应用了与 openDiff（#29753）相同的修复以保持一致性。

### 7. [派生沙箱容器名时处理注册表端口 (#30909)](https://github.com/google-gemini/gemini-cli/pull/30909) **[已关闭]**

更新 `parseImageName()`，从镜像引用的最后路径段派生沙箱容器名，正确处理带显式端口的注册表主机（如 `localhost:5000/my-image:v1`）。

### 8. [尊重浏览器 Agent 的 settings.json override (#30894)](https://github.com/google-gemini/gemini-cli/pull/30894) **[已关闭]**

浏览器 Agent 忽略了 `settings.json` 对 `runConfig.maxTurns`、`runConfig.maxTimeMinutes` 和 `modelConfig` 的 override，因为 `createBrowserAgentDefinition()` 从硬编码默认值重新构建而非复用合并后的定义。

### 9. [阻止 Body 超时杀死长模型轮次 (#30174)](https://github.com/google-gemini/gemini-cli/pull/30174)
**规模: M | 修复 #29747**

使用 API key、Vertex AI 或 gateway 认证时，包含 5 分钟以上静默（如模型写入大量 `write_file` 参数时）的流式轮次会被 undici 的 body 超时中止，触发最多 3 次重放尝试。

### 10. [初始化时清理孤立的 projects.json tmp 文件 (#30726)](https://github.com/google-gemini/gemini-cli/pull/30726)
**规模: M | 替代 #30671**

快速调用（`gemini --version`、`--help`）会在 `~/.gemini/` 中留下大量零字节的 `projects.json.<uuid>.tmp` 文件。本 PR 在初始化时实现清理，防止目录污染。

---

## 功能需求趋势

对 open issues 的分析揭示了几个趋同的主题：

### 子 Agent 智能与自主性
多个 issues（#21968、#20195、#18282、#18283、#22601）请求改进子 agent 利用率、更好的命名约定、评估框架以及仓库内的示例。社区希望子 agents 更加自主和可被发现。

### AST 感知的代码操作
三个相关 issues（#22745、#22746、#22747）构成了一个 epic，研究 AST 感知的文件读取、搜索和映射是否能提高精度并减少 token 消耗。当前基于 grep 的方法产生噪音上下文。

### Token 与上下文效率
Issues #19561（体贴式提取）、#18836（持久化任务追踪）和 #21000（任务追踪的原生文件工具）都关注上下文膨胀和会话间记忆丢失。社区寻求精准、节 Token 的方案。

### 浏览器 Agent 韧性
Issues #22232（会话接管/锁恢复）和 #21983（Wayland 失败）表明浏览器 agent 需要更好的错误处理、环境检测和边缘情况恢复机制。

### 沙箱与安全
零依赖沙箱提议（#19873）、破坏性行为担忧（#22672）和按工作区策略支持（#18397）都与运行 agent 生成命令时的安全边界和用户安全相关。

---

## 开发者痛点

### 1. **资源管理与泄漏**
多个 PRs（#30735、#30726）解决孤立的监听器、未关闭的会话和零散 temp 文件造成的资源泄漏。开发者报告 `~/.gemini/` 中累积的垃圾和来自残留事件处理器的意外行为。

### 2. **Windows 兼容性缺口**
cmd.exe 参数引用（#30723、#30665）和 Wayland 环境失败（#21983）的问题表明 Windows 和非 X11 Linux 环境的测试关注不足。

### 3. **工具范围与 API 限制**
超过 128 个工具时的 400 错误（#24246）揭示 agent 缺乏智能的工具范围控制。拥有大量 MCP 服务器配置或自定义工具的用户意外地遇到硬性 API 限制。

### 4. **扩展画廊不一致**
符合文档要求的有效 tagged 扩展在画廊中缺失（#29623），损害了社区对扩展生态系统的信任。

### 5. **文件名边缘情况**
有效文件名的 ENAMETOOLONG 错误（#29702）表明原子写入重构对合法使用更长路径名的场景引入了回归。

### 6. **子 Agent 失败隐瞒**
子 agent 失败时误报成功（#22323）特别阴险——它通过将失败呈现为完成来增加调试难度。

### 7. **不受信任上下文中的认证**
仅在受信任文件夹中加载 `~/.gemini/.env`（#30914）会在项目目录中造成登录循环，迫使用户要么不必要地信任文件夹，要么绕过认证。

---

**动态汇编日期：** 2026-12-18
**下次更新：** 2026-12-19

*本动态汇总过去 24 小时的活动。如需实时更新，请关注 https://github.com/google-gemini/gemini-cli*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate this GitHub Copilot CLI community digest into Simplified Chinese. I need to:

1. Translate all the content into Simplified Chinese
2. Keep all Markdown structure exactly as-is
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Issue/PR references like #12345 stay as-is
6. Use natural technical Chinese - not literal word-for-word
7. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output

Let me translate this carefully, maintaining the technical accuracy and natural Chinese flow:

---

# GitHub Copilot CLI 社区动态

**日期：** 2026-12-18
**仓库：** github.com/github/copilot-cli

---

## 今日要闻

团队在 24 小时内连续发布了三个快速补丁版本（v1.0.129-2/3/4），修复了文件系统沙盒、证书信任存储和权限持久化方面的关键问题。v1.0.128 在 Intel Mac 上出现了一个严重的回归问题，导致启动失败，原因与线程本地存储限制有关。社区持续反馈 MCP 相关挑战，认证、工具发现和跨平台文件系统兼容性成为近期讨论的焦点。

---

## 版本发布

### v1.0.129-4 (2026-12-18)
**修复：**
- 切换账户后，沙盒设置和 `--no-sandbox` 警告不再反映上一个账户的策略
- 从 Copilot CLI 内置 Node.js 信任存储中移除了 eMudhra emSign Root CA - G1 根证书

### v1.0.129-3 (2026-12-18)


**新增：**
- 通过 `/add-dir <dir> --save` 或符合条件的权限提示保存文件夹访问权限供后续会话使用
- 使用 `/list-dirs` 查看已保存的文件夹，使用 `/remove-dir` 撤销访问权限

**改进：**
- `copilot sessions list` 现在显示的表格可以适应终端宽度

### v1.0.129-2 (2026-12-18)
**修复：**
- macOS 沙盒现在在多个路径指向同一文件时应用最严格的文件系统规则
- Windows: 沙盒中的 Deno 命令现在可以下载和缓存远程模块

，无需设置 `DENO_DIR`

在处理 GitHub Copilot CLI 社区的问题时，我注意到几个关键的技术挑战。这些问题涉及 macOS 安全机制、MCP 工具集成和跨平台兼容性。主要关注点包括 Gatekeeper 阻止、企业环境限制和线程本地存储的技术细节。这些挑战凸显了在不同操作系统和配置环境中保持一致用户体验的复杂性。

I noticed a critical issue with OAuth authentication where initial connection headers are not consistently maintained across subsequent MCP interactions. This breaks secure authentication workflows, potentially compromising system integrity and user trust.

The problem extends beyond authentication, with multiple technical challenges emerging. Plugin skills are experiencing validation failures, particularly around frontmatter documentation. Additionally, MCP configurations on certain network file systems are encountering significant read/write operation limitations.

These technical obstacles suggest deeper systemic integration challenges that require comprehensive resolution strategies across different platform environments. 用户报告了一个技术问题，Copilot CLI 在不同场景下出现了一些意外的输出和行为。在自动驾驶模式下，模型有时会在推理过程中完成整个回答，导致用户看不到任何可见的输出。同时，证书捆绑包含重复证书可能会引起系统级错误，影响 Git 和网络请求的正常使用。这些问题涉及多个技术层面，从沙盒认证到用户界面交互。

最新版本通过三个补丁版本展示了积极的开发态度，重点关注沙盒安全、权限管理和跨平台兼容性。这些更新反映了开发团队对用户体验和系统稳定性的持续关注。

开源社区的需求主要集中在四个关键领域：MCP 集成、内存管理、终端体验和模型路由。每个领域都呈现出中等至高的频率，显示出开发者对这些功能改进的强烈期待。

开发者面临的核心挑战包括系统兼容性问题、认证授权复杂性以及 MCP 可靠性。这些问题需要跨平台解决方案，特别是在 Intel Mac、插件配置和文件系统兼容性方面存在显著障碍。

身份会话、OAuth 客户端和 Figma 等技术细节进一步凸显了跨平台开发的复杂性。关键问题涉及会话管理、安全认证和系统集成的微妙平衡。

网络文件系统配置和 shell 命令交互存在显著的可靠性挑战。认证流程、工具发现和网络代理等方面需要深入的技术优化。终端用户体验的细节，如语法高亮和沙盒指示器，也是当前技术实现中的关键痛点。

The content appears to be a Chinese-language technical newsletter section discussing GitHub Copilot CLI, likely an archive entry from 2026. I'll continue the thought by copying over the next thinking to complete the partial sentence about the date:

- 社区动态
- 仓库：github.com/github/copilot-cli

The newsletter provides technical insights, version updates, and issue tracking for the GitHub Copilot CLI project, focusing on recent developments and community engagement from December 2026. I'll continue the rewrite, focusing on the new section:

## 近期发布版本

团队快速推出了三个补丁版本，解决了文件系统沙盒、证书信任和权限持久化的关键问题。最新版本在 Intel Mac 上出现了一个回归错误，导致启动失败，这主要与线程本地存储限制有关。社区持续反馈 MCP 相关技术挑战，涉及认证、工具发现和跨平台兼容性。

版本发布中包含了几个重要改进：新增了文件夹访问权限管理功能，优化了会话列表显示，解决了文件系统规则和远程模块下载的技术细节。这些更新旨在提升跨平台兼容性和用户体验。

针对开发者痛点，我注意到系统面临多个关键挑战。认证和授权环节存在复杂问题，包括 OAuth 头信息丢失、会话身份管理和客户端命名限制。MCP 可靠性也存在显著问题，如工具发现错误、注册时序竞态条件和 DNS 解析问题。用户体验层面同样面临多重摩擦。

网络文件系统认证尤其值得关注，特别是在大型文件工具调用的网络环境中。这些问题凸显了跨平台兼容性和安全性的持续挑战。
</think>


# GitHub Copilot CLI 社区动态

**日期：** 2026-12-18
**仓库：** github.com/github/copilot-cli

---

## 今日要闻

团队在 24 小时内连续发布了三个快速补丁版本（v1.0.129-2/3/4），修复了文件系统沙盒、证书信任存储和权限持久化方面的关键问题。v1.0.128 在 Intel Mac 上出现了一个严重的回归问题，导致启动失败，原因与线程本地存储限制有关。社区持续反馈 MCP 相关挑战，认证、工具发现和跨平台文件系统兼容性成为近期讨论的焦点。

---

## 版本发布

### v1.0.129-4 (2026-12-18)
**修复：**
- 切换账户后，沙盒设置和 `--no-sandbox` 警告不再反映上一个账户的策略
- 从 Copilot CLI 内置 Node.js 信任存储中移除了 eMudhra emSign Root CA - G1 根证书

### v1.0.129-3 (2026-12-18)
**新增：**
- 使用 `/add-dir <dir> --save` 或符合条件的权限提示保存文件夹访问权限，供后续会话使用
- 使用 `/list-dirs` 查看已保存的文件夹，使用 `/remove-dir` 撤销访问权限

**改进：**
- `copilot sessions list` 现在显示的表格可以适应终端宽度

### v1.0.129-2 (2026-12-18)
**修复：**
- macOS 沙盒现在在多个路径指向同一文件时应用最严格的文件系统规则
- Windows: 沙盒中的 Deno 命令现在可以下载和缓存远程模块，无需设置 `DENO_DIR`

---

## 热门 Issue

### 1. Copilot CLI 在企业安全策略下被 macOS Gatekeeper 拦截
[#970](https://github.com/github/copilot-cli/issues/970) | 📊 9 条评论, 24 个 👍 | 领域: installation

用户通过 Homebrew 升级后遇到 Apple 验证失败，需要手动在「隐私与安全性」中批准。这是当前点赞最高的 open issue，表明其在企业环境中影响广泛。

### 2. 重复 MCP 发现对已加载的 Namespace 仍报告「发现 0 个工具」
[#4773](https://github.com/github/copilot-cli/issues/4773) | 📊 5 条评论, 2 个 👍 | 领域: MCP, tools

MCP 工具发现对已加载的 namespace 错误地报告零工具，导致 agent 跳过必需的工作流步骤。这削弱了 MCP 集成层的可信度，可能静默破坏自动化管道。

### 3. Intel Mac 二进制文件因线程本地存储错误启动失败
[#5782](https://github.com/github/copilot-cli/issues/5782) | 📊 3 条评论, 1 个 👍 | 领域: installation

v1.0.128 在老款 Intel Mac（2019 款 MBP）上出现 `dyld` 启动失败，原因是线程本地存储超过 4GB 不被支持。这阻止了部分 Mac 用户升级。

### 4. JSON-RPC MCP 工具在初始化成功后丢失 Authorization 头
[#3015](https://github.com/github/copilot-cli/issues/3015) | 📊 3 条评论, 2 个 👍 | 领域: authentication, MCP

OAuth 2.1 + DCR 流程在 `initialize` 时发送了 `Authorization: Bearer` 头，但后续的 `tools/list` 和 `tools/call` 请求中遗漏了该头，导致认证型 MCP 服务器集成失效。

### 5. 回归: 插件 Skills 因 VS Code 文档化 frontmatter 字段而失败
[#5774](https://github.com/github/copilot-cli/issues/5774) | 📊 2 条评论, 7 个 👍 | 领域: plugins

v1.0.128 引入了严格的 skill 验证，拒绝了包含 VS Code 文档化字段（如 `user-invocable` 和 `argument-hint`）的 `SKILL.md` 文件。这破坏了依赖标准 VS Code 约定的现有插件生态。

### 6. 需要稳定的环境变量供本地 MCP 服务器检测 Copilot CLI
[#2107](https://github.com/github/copilot-cli/issues/2107) | 📊 3 条评论, 1 个 👍 | 领域: configuration, MCP

由 Copilot CLI 启动的 MCP 服务器缺少可靠方式检测自己运行在 CLI 环境下。现有的变量如 `COPILOT_CLI_BINARY_VERSION` 仅在 SEA 模式下有效，而 `COPILOT_RUN_APP` 是内部实现细节。

### 7. Linux/NFSv4: MCP 配置读取失败，报「Shared Writer Storage I/O Failed」
[#5781](https://github.com/github/copilot-cli/issues/5781) | 📊 1 条评论, 0 个 👍 | 领域: platform-linux, MCP

在 NFSv4 主目录下，所有 MCP 配置操作都通过只读文件描述符报 flock 错误。v1.0.116 正常，v1.0.128 开始出问题。

### 8. 恢复对话后保留前一个 MCP 身份
[#5799](https://github.com/github/copilot-cli/issues/5799) | 📊 1 条评论, 0 个 👍 | 领域: triage

切换 Microsoft Entra 账户后，恢复的会话仍然使用前一个账户的身份发送 Dataverse MCP 请求，存在安全和数据隔离风险。

### 9. Autopilot 最终答案全部落在推理中，用户看不到任何输出
[#5800](https://github.com/github/copilot-cli/issues/5800) | 📊 0 条评论, 0 个 👍 | 领域: triage

在 autopilot 模式下，模型有时会把整个回答写在推理里，发送一条空的可见消息，然后调用 `task_complete` 并附上简短的确认。用户实际看不到任何回答。

### 10. 沙盒 CA 捆绑包在 OS 已信任时包含凭证代理 CA 两次
[#5794](https://github.com/github/copilot-cli/issues/5794) | 📊 0 条评论, 0 个 👍 | 领域: triage

当凭证代理 CA 已被 OS 信任时，沙盒 CA 捆绑包会重复包含它，导致 macOS `git`/`curl` 报「cert already in hash table」错误。

---

## 关键 PR 进展

过去 24 小时没有 PR 合入。然而，三个补丁版本（v1.0.129-2/3/4）的快速连续发布表明团队正在积极修复：

- **沙盒安全：** 文件系统规则优先级和证书管理改进
- **权限持久化：** 新增 `/add-dir`、`/list-dirs`、`/remove-dir` 命令，支持跨会话保存文件夹访问权限
- **跨平台 Deno 支持：** 消除 Windows 上对 `DENO_DIR` 的要求

---

## 功能需求趋势

分析 open issue 揭示了以下新兴需求领域：

| 类别 | 频率 | 示例 |
|----------|-----------|----------|
| **MCP 集成** | 高 | 稳定的主机检测环境变量 (#2107)、OAuth 路径自定义 (#5676)、WebMCP 工具发现 (#5765) |
| **内存管理** | 中 | 从终端查看/管理个人记忆 (#5797)、上下文压缩超时 (#5054, #5292) |
| **终端体验** | 中 | 权限提示中的语法高亮 (#5796)、代码片段中的 NBSP 空格 (#5798)、shell `!` 命令的沙盒指示器 (#5777) |
| **模型路由** | 中 | 包含解析后模型 ID 的 token 使用事件 (#5790)、大工具调用在 Gemini 4 Neon 下超时 (#5590) |
| **跨平台** | 中 | Intel Mac 支持 (#5782)、Linux/NFS 兼容性 (#5781)、Windows Deno 改进 |

---

## 开发者痛点

### 🔴 严重/回归问题
1. **Intel Mac 不兼容** — v1.0.128 阻止老款硬件升级
2. **插件 frontmatter 验证** — 破坏了兼容 VS Code 的 SKILL.md 文件
3. **NFSv4 文件锁** — 导致常见 Linux 服务器配置下 MCP 不可用

### 🟠 认证与授权
1. **OAuth 头丢失** — 导致认证型 MCP 工具调用失败
2. **会话身份残留** — 切换账户后身份未正确更新（安全风险）
3. **OAuth 客户端命名** — 严格白名单拒绝部分服务（如 Figma）

### 🟡 MCP 可靠性
1. **虚假的「未发现工具」** — 对已加载的 namespace 报错
2. **MCP 服务器注册的竞态条件**
3. **Surge Fake-IP DNS** — 导致 `web_fetch` 被拒绝

### 🟢 体验摩擦
1. **macOS Gatekeeper** — 每次 Homebrew 更新后都需要手动批准
2. **Shell 命令缺少沙盒标识**
3. **大文件工具调用在特定模型下超时**

---

*基于 2026-12-18 github.com/github/copilot-cli 活动生成*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while following specific rules. Let me translate this carefully, maintaining the structure and using natural technical Chinese.

Let me go through it section by section:

1. Title: OpenCode Community Digest — 2026-12-18
2. Section 1: Today's Highlights
3. Section 2: Releases
4. Section 3: Hot Issues
5. Section 4: Key PR Progress
6. Section 5: Feature Request Trends
7. Section 6: Developer Pain Points

I need to:
- Keep URLs, version tags, issue/PR numbers as-is
- Use natural technical Chinese
- Preserve all markdown structure including tables
- Keep emojis
- Keep code spans and links

Let me translate:
</think>


# OpenCode 社区周报 — 2026-12-18

## 1. 今日要点

OpenCode v2.6.3 发布，Home 回归 Desktop 侧边栏，同时团队修复了 Rune（原生 Rust 构建）在 Windows 上的多个回归问题——包括 Cascadia Code 字体下数字 6 的渲染扭曲、文本输入卡顿以及显示异常。PR 方面，多项性能优化已合入：热标签页切换区域隔离、离线复制编码优化、prose 媒体标志预计算，使冷标签页切换速度提升最高达 **84%**，单次会话加载的瞬态堆内存减少 **13 MiB**。

---

## 2. 版本发布

| 版本 | 关键变更 |
|---------|-------------|
| **v2.6.3** | Home 恢复至 Desktop 侧边栏和标题栏，按日期和服务器分组列出每个项目的所有会话（`Alt+Home` / `Cmd+B` 打开）。设置从侧边栏/标题栏移至 Home。（[#72242](https://github.com/anomalyco/opencode/pull/72242)） |
| **v2.6.1** | Web UI 升级修复：恢复 v2.5.1 的 web 标签页和设置，显示真实版本/频道、懒加载次级 Wasm 分块。（[#72087](https://github.com/anomalyco/opencode/pull/72087)、[#72078](https://github.com/anomalyco/opencode/pull/72078)、[#72045](https://github.com/anomalyco/opencode/pull/72045)） |
| **v2.6.0** | 移除 Electron，全面迁移至 Rust/Rune：启动速度提升最高 100 倍、CPU 约 40 MB / GPU 约 90 MB、安装包体积缩小 40%、启动时无 Chromium、自动迁移 v2.5.1 数据。 |

> v2.6.x 的 Rune 迁移是当前多个 Windows 回归问题的根源，团队正在热修复中。

---

## 3. 热门 Issue

| # | Issue | 重要性 | 社区反馈 |
|---|-------|----------------|-------------------|
| [#59387](https://github.com/anomalyco/opencode/issues/59387) | **Free tier 用量问题** — 重置不触发、限制瞬间用尽 | 流量最高的 Issue（481 条评论）。Free 套餐用户完全无法使用产品。 | 持续分诊中；所有 Free tier 问题的汇总追踪帖 |
| [#55446](https://github.com/anomalyco/opencode/issues/55446) | **按项目分组侧边栏会话** | 会话侧边栏目前是平铺列表；多项目工作流用户需要类 Codex 的项目分组。44 条评论，47 👍 | 强烈需求；与 Codex Projects 视图功能对标 |
| [#72449](https://github.com/anomalyco/opencode/issues/72449) | **Windows 上 Cascadia Code 中数字 `6` 渲染扭曲** | 新 Rune 渲染器的视觉 bug，影响代码可读性；仅数字 6 异常。 | 11 条评论，在 PR 中被多次引用 [#72508](https://github.com/anomalyco/opencode/pull/72508) |
| [#72295](https://github.com/anomalyco/opencode/issues/72295) | **2.6.x Rune 构建在 Windows 上文本输入严重卡顿** | 导致桌面端打字体验几乎不可用。8 条评论。 | Rune 迁移的直接回归；在 Rune pin 升级中被提及 |
| [#72270](https://github.com/anomalyco/opencode/issues/72270) | **Windows 显示异常：线条重影、输入框内容不可见** | 线条出现重影，输入的文字在提交前不可见。 | 14 条评论；与其他 Windows Rune 渲染问题归并处理 |
| [#72501](https://github.com/anomalyco/opencode/issues/72501) | **Linux 光标加载器忽略 XDG_DATA_HOME/XDG_DATA_DIRS** | OpenCode 的 Rust GUI 在 Linux 上忽略系统光标主题设置，回退至 Adwaita。 | 已关闭，上游 Rune 已修复；rune pin 在 [#72510](https://github.com/anomalyco/opencode/pull/72510) 中升级 |
| [#72327](https://github.com/anomalyco/opencode/issues/72327) | **内置 fetch 在 Linux 上 SSL 错误** | 所有公网 HTTPS 主机报 `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`；系统 CA 证书包被忽略。 | 3 条评论；影响 `opencode serve` 和桌面端本地服务路径 |
| [#72484](https://github.com/anomalyco/opencode/issues/72484) | **CLI 将密钥参数值写入 opencode.log** | 高危：`--answer`、`--header`、`--env`、`-H`/`--data` 参数被原文记录。 | 2 条评论；涉及安全 |
| [#69805](https://github.com/anomalyco/opencode/issues/69805) | **命令参数被解析为命令语法 → shell 注入风险** | 用户提供的 `$ARGUMENTS` 在 shell 块解析前被替换，可执行任意 shell 命令。 | 2 条评论；高危，macOS 特定 |
| [#72478](https://github.com/anomalyco/opencode/issues/72478) | **用量限制消耗过快；重置时间持续漂移** | Free tier 用户反映用量异常：重置触发后，一轮对话再次触发限制，新的重置时间推迟到 3 小时后。 | 5 条评论；与 #59387 相关 |

---

## 4. 重点 PR 进展

| PR | 标题 | 重要性 |
|----|-------|--------------|
| [#72509](https://github.com/anomalyco/opencode/pull/72509) | **perf(desktop): 隔离热标签页切换 UI 区域** | 消除标签页切换时的完整区域选择克隆；在 Apple 硬件上有可测量的改善。 |
| [#72507](https://github.com/anomalyco/opencode/pull/72507) | **perf(desktop): 通过有限 TLS scratch buffer 流式传输离线复制编码** | 通过使用有限 scratch buffer 而非无限 `Vec<u8>` 分配，将单会话瞬态堆从 **13.48 MiB 降至约 0**。 |
| [#72490](https://github.com/anomalyco/opencode/pull/72490) | **perf(desktop): 预计算 prose 媒体标志** | 2,016 条消息会话的冷标签页切换从 **63.44 ms 降至 9.96 ms（−84.3%）**。 |
| [#72499](https://github.com/anomalyco/opencode/pull/72499) | **feat(desktop): 扩展 GUI 插件 SDK 至 contract 1.22** | 重大 SDK 扩展：插槽（slots）、注册表（registries）、canvas、shader、双导出 Electron/Rune。关联 14 个 Issue。 |
| [#72479](https://github.com/anomalyco/opencode/pull/72479) | **feat(core): 通过 quick replies 回答多轮对话中的中间 prompt** | 新 `quick_reply` 功能开关（local/dev 构建默认开启）；支持在多轮推理过程中快速内联回复。 |
| [#72503](https://github.com/anomalyco/opencode/pull/72503) | **feat(core): artifact 工具通过名称或链接打开任意 Console artifact** | `artifact_*` 工具脱离实验阶段；通过 local provider 无需 Console 即可工作。 |
| [#65524](https://github.com/anomalyco/opencode/pull/65524) | **feat(core): 截断工具输出的头部和尾部** | 头尾截断及按字符串级别的 `execute` 修剪成为默认开启，替代原有的仅头部截断。 |
| [#71786](https://github.com/anomalyco/opencode/pull/71786) | **fix(desktop): 关闭标签页时释放会话终端** | 修复 #64317；基于服务器的终端在标签页关闭后仍保持存活，导致资源泄漏。 |
| [#72504](https://github.com/anomalyco/opencode/pull/72504) | **fix(core): 防止子 agent 工具 schema 中出现会话 ID 前缀** | 修复 #59293；约束解码器输出部分前缀不再破坏子 agent 工具调用。 |
| [#72506](https://github.com/anomalyco/opencode/pull/72506) | **fix(core): 描述会话合成错误** | 修复 #65220；`Session.NotFoundError` 和 `Session.SyntheticConflictError` 现在暴露有意义的 `message` 字段，便于日志和 UI 显示。 |

---

## 5. 功能需求趋势

综合所有 Issue 和 PR 分析：

1. **会话组织与导航** — 最主要的主题。用户希望按项目分组侧边栏、折叠式会话层级、按项目分组标签页（Issue [#55446](https://github.com/anomalyco/opencode/issues/55446)、[#44589](https://github.com/anomalyco/opencode/issues/44589)、[#66190](https://github.com/anomalyco/opencode/issues/66190)）。v2.6.3 中 Home 的回归是部分回应。

2. **插件系统可扩展性** — 替换核心 UI 框架（导航栏、左侧面板）、发布双 Electron/Rune GUI 插件、暴露 composer 状态等需求（Issue [#61296](https://github.com/anomalyco/opencode/issues/61296)、[#70889](https://github.com/anomalyco/opencode/issues/70889)、[#65560](https://github.com/anomalyco/opencode/issues/65560)）。#72499 中的 contract 1.22 扩展直接回应了这些需求。

3. **CLI 与 TUI/Desktop 功能对齐** — CLI 缺少 TUI 中已有的会话固定/取消固定子命令（#69295）。开发者希望在所有界面中拥有一致的工具链。

4. **UX 连续性** — 将选中的模型携带到新会话（#72463）、跨标签页切换保留会话上下文、Home 中正确跳转到未读会话（#72496）。

5. **跨平台体验打磨** — macOS 触控板双指缩放行为（#72475）、原生 Linux 窗口控件（已在 #52338 合入）、Linux 光标主题适配（#72501）。

---

## 6. 开发者痛点

| 痛点 | 详情 | 频率 |
|-----------|---------|-----------|
| **Rune 迁移在 Windows 上的回归** | 字体扭曲、文本卡顿、显示重影、IPC 错误——全部是 2.6.x 新引入的。Electron→Rust 重写带来了巨大收益，但也引入了平台特定的渲染 bug。 | 🔴 高 |
| **Free tier 可靠性** | 用量限制重置异常或永不触发；重置时间异常漂移。影响最大的用户群体。 | 🔴 极高（481 条评论） |
| **V1→V2 迁移遗留问题** | 升级后非 git 会话被隐藏（#49827）。依赖 V1 全局会话的用户失去了对历史的可见性。 | 🟡 中 |
| **Nix 桌面构建失败** | `nix/hashes.json` 中 `cargoGit` 哈希值过期，阻塞 Nix 用户的可复现构建（#72368）。 | 🟡 小众但阻塞性 |
| **CLI 安全日志** | 密钥参数被写入 `opencode.log`（#72484）；命令模板解析导致 shell 注入风险（#69805）。 | 🟡 安全敏感 |
| **Linux SSL/TLS 失败** | 系统 CA 证书包在 `opencode serve` 和桌面端被忽略；所有公网 HTTPS 请求失败（#72327）。 | 🟡 Linux 特定 |
| **子 agent 权限提示挂起** | 打开子 agent 时其权限提示被隐藏，导致 agent 永久阻塞（#56907）。 | 🟡 中 |
| **插件打包摩擦** | Electron 和 Rune 需要不兼容的插件格式；需要双导出支持（#70889）。 | 🟡 开发者体验 |

---

*本期周报基于 [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) 数据生成 — 2026-12-18*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure exactly
2. Keep URLs, issue/PR numbers, repository paths, usernames, version numbers, file paths, etc. as-is
3. Use natural technical Chinese suitable for a Chinese developer newsletter
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: "Pi Community Digest — 2026-12-18"
→ "Pi 社区日报 — 2026-12-18"

"Today's Highlights"
→ "今日要闻"

"Release"
→ "发布动态"

"No new releases were published in the last 24 hours."
→ "过去 24 小时内无新版本发布。"

"Hot Issues"
→ "热门议题"

"Key PR Progress"
→ "关键 PR 进展"

"Hot Discussions"
→ "热门讨论"

"Show and Tell"
→ "作品展示"

"General"
→ "综合"

"Feature Request Trends"
→ "功能请求趋势"

"Provider & API Expansion"
→ "提供商与 API 扩展"

"Terminal & Editor UX"
→ "终端与编辑器体验"

"AI Integration & Tooling"
→ "AI 集成与工具"

"MCP (Model Context Protocol)"
→ "MCP（模型上下文协议）"

"Developer Pain Points"
→ "开发者痛点"

"Critical Bugs Affecting Daily Use"
→ "影响日常使用的关键 Bug"

"Tool Inconsistencies"
→ "工具行为不一致"

"Authentication Friction"
→ "认证体验问题"

"Dependency Updates"
→ "依赖更新"

"Model Catalog Staleness"
→ "模型目录过时"

Let me translate the content now, being careful about technical terminology.
</think>


# Pi 社区日报 — 2026-12-18

## 今日要闻

过去 24 小时内，Pi 社区共合并了 20 个 Pull Request，其中影响最大的是改进了终端窗口大小变化时 TUI 的滚动行为保持，以及为编码智能体（coding agent）的图片结果添加了来源标注功能。有两个长期活跃的议题继续保持高讨论度：Bedrock 图片嵌套问题和新 Mantle provider 的请求，各积累了 20 条评论，表明贡献者正在寻求解决生产级提供商兼容性问题。

---

## 发布动态

过去 24 小时内无新版本发布。

---

## 热门议题

| # | 标题 | 作者 | 评论 | 👍 | 重要性 |
|---|-------|--------|----------|---|----------------|
| [#8643](https://github.com/earendil-works/pi/issues/8643) | Bedrock：OpenAI 模型拒绝 toolResult.content 中嵌套的图片 | YuvalSarel1 | 20 | 12 | tool 结果中嵌套的图片会导致 Bedrock 上的 API 拒绝；fork 上已准备好带回归测试的修复方案，正在等待贡献审查 |
| [#5363](https://github.com/earendil-works/pi/issues/5363) | 为 OpenAI 兼容模型添加 amazon-bedrock-mantle provider | tasadurian | 20 | 16 | Bedrock Mantle 模型使用不同的 API 端点，与现有的 Converse 基础 provider 不兼容；社区需求强烈 |
| [#11071](https://github.com/earendil-works/pi/issues/11071) | ai：通过 AssistantMessage 保留结构化的 provider 失败元数据 | zhangjiadi225 | 11 | 0 | 移动端需要 HTTP 状态码和可重试性信息以实现优雅的错误处理；阻碍可靠错误恢复 |
| [#7010](https://github.com/earendil-works/pi/issues/7010) | 为 OpenAI 兼容 provider 标准化可选对象的 tool schema | hsm-lv | 11 | 1 | Tool schema 序列化 bug 导致 provider 不兼容；影响所有 OpenAI 兼容集成 |
| [#10862](https://github.com/earendil-works/pi/issues/10862) | 鼠标选中时硬件光标跳转到错误的列 | cattyhouse | 9 | 0 | **Bug** — 鼠标选中文本时光标定位错乱，导致编辑器视觉反馈异常 |
| [#11379](https://github.com/earendil-works/pi/issues/11379) | 使用 Ctrl+Shift+C 复制时 pi agent 丢失正在输入的提示词 | joeljuca | 4 | 0 | **Bug** — 复制输出时正在编辑的内容被清空；用户反馈严重影响日常工作效率 |
| [#10737](https://github.com/earendil-works/pi/issues/10737) | MCP OAuth：refresh 被拒绝后 leave server failed 状态而非重新认证 | clioo | 4 | 1 | Token 过期需要完整的登出/登录流程；MCP 用户日常体验摩擦 |
| [#13297](https://github.com/earendil-works/pi/issues/13297) | 输出侧长度超限：改为分类并继续/扩展而非压缩重试 | joaorfclopes | 3 | 0 | 提出更智能的截断响应恢复策略；可减少不必要的压缩循环 |
| [#13065](https://github.com/earendil-works/pi/issues/13065) | 为 GPT-6.3 Astra 支持持久化推理（Persistent reasoning） | yaoshining | 3 | 1 | 新模型能力等待在 openai-codex provider 上集成；支持高级推理工作流 |
| [#13271](https://github.com/earendil-works/pi/issues/13271) | grep 在 git 仓库外忽略 .gitignore 而 find 会遵循 | lrx20010122 | 2 | 0 | **Bug** — 内置工具间文件过滤行为不一致；非 git 目录下 grep 会搜索被忽略的文件 |

---

## 关键 PR 进展

| # | 标题 | 作者 | 状态 | 影响 |
|---|-------|--------|--------|--------|
| [#13302](https://github.com/earendil-works/pi/pull/13302) | fix(tui): 模糊搜索中以某词开头的模型名优先于该词后的版本号 | petrroll | Closed | 修正了模型选择器的排序逻辑；"opus55" 现在会优先选中 Claude Opus 5.5 而非 Sonnet 5.5 |
| [#13301](https://github.com/earendil-works/pi/pull/13301) | feat(env,p4): Windows 上通过 pi-env 守护进程运行设备命令 | petrroll | Closed | 修复了 Windows 上孤儿子进程问题；命令现在会正确终止完整的进程树 |
| [#13299](https://github.com/earendil-works/pi/pull/13299) | fix(tui): 全屏模式下终端宽度变化时保持滚动位置 | petrroll | Closed | 解决了 #13255；resize 时保留阅读位置 |
| [#13300](https://github.com/earendil-works/pi/pull/13300) | feat(durable,mcp): 为图片结果标注来源 | petrroll | Closed | 图片诊断现在包含文件路径；读取多张图片时改善模型上下文 |
| [#13298](https://github.com/earendil-works/pi/pull/13298) | feat(coding-agent): 在读取的图片结果中标注文件名 | petrroll | Closed | 编码智能体的图片结果现在通过文件名标识来源文件 |
| [#13289](https://github.com/earendil-works/pi/pull/13289) | feat(pi-roam): 返回首页时保持首次运行的布局 | cristinaponcela | Closed | 首页布局跨会话持久化；消除令人不适的 UI 跳动 |
| [#13288](https://github.com/earendil-works/pi/pull/13288) | feat(pi-roam): 首次运行的配色与连接其他 provider | cristinaponcela | Closed | 新手引导视觉优化；简化从 slot 连接 provider 的流程 |
| [#13283](https://github.com/earendil-works/pi/pull/13283) | feat(pi-roam): 首页首次运行单屏完成 | cristinaponcela | Closed | 简化新手引导为单屏体验，配有动画介绍 |
| [#13274](https://github.com/earendil-works/pi/pull/13274) | feat(p4): 首页新手引导 | cristinaponcela | Closed | 新用户引导体验，"构建你的 Pi" 导览 |
| [#13292](https://github.com/earendil-works/pi/pull/13292) | fix(pi-roam): 首次运行禁止返回；provider 标记从卡片飞出 | cristinaponcela | Open | 防止新手引导期间导航混乱；明确 provider 卡片的交互方式 |

---

## 热门讨论

### 作品展示

| # | 标题 | 作者 | 👍 | 摘要 |
|---|-------|--------|---|---------|
| [#13275](https://github.com/earendil-works/pi/discussions/13275) | 基于 Pi 构建：Piⁿ，一个支持单 Pi 或多 Pi 并行会话图的桌面工作台 | zhexusun10 | 1 | 将 Pi 1.10.0 打包为桌面应用的外部项目，集成了差异对比、终端和测试结果视图 |

### 综合

| # | 标题 | 作者 | 👍 | 摘要 |
|---|-------|--------|---|---------|
| [#12829](https://github.com/earendil-works/pi/discussions/12829) | 2026 Pi 年度数据与图表 | 4thwithme | 1 | 社区分析帖，跟踪 2026 年 Pi 使用指标 |

---

## 功能请求趋势

**提供商与 API 扩展**
- 新的 Bedrock Mantle provider，支持 OpenAI 兼容 API（[#5363](https://github.com/earendil-works/pi/issues/5363)，16 👍）
- Amazon Bedrock 支持按模型选择 API（[#13267](https://github.com/earendil-works/pi/issues/13267)）
- mittwald AI Hosting 作为内置 provider（[#13276](https://github.com/earendil-works/pi/issues/13276)）
- 为 GPT-6.3 Astra 支持持久化推理（[#13065](https://github.com/earendil-works/pi/issues/13065)）

**终端与编辑器体验**
- OSC 8 链接控制无需强制点击打开（[#13303](https://github.com/earendil-works/pi/issues/13303)）
- 硬件光标行为修复（[#10862](https://github.com/earendil-works/pi/issues/10862)）
- resize 操作时滚动位置保持（[#13255](https://github.com/earendil-works/pi/issues/13255)）
- 文本编辑后自动补全失效问题（[#13290](https://github.com/earendil-works/pi/issues/13290)）

**AI 集成与工具**
- 结构化错误元数据传播（[#11071](https://github.com/earendil-works/pi/issues/11071)，[#13278](https://github.com/earendil-works/pi/issues/13278)）
- OpenAI 兼容 provider 的 tool schema 标准化（[#7010](https://github.com/earendil-works/pi/issues/7010)）
- 扩展修改内置 tool 描述的能力（[#13269](https://github.com/earendil-works/pi/issues/13269)）
- 缓存对齐的请求上下文构建器（[#12955](https://github.com/earendil-works/pi/issues/12955)）

**MCP（模型上下文协议）**
- OAuth refresh 失败恢复（[#10737](https://github.com/earendil-works/pi/issues/10737)）
- 会话级 MCP server 开关（[#13296](https://github.com/earendil-works/pi/issues/13296)）
- Streamable HTTP 405 错误处理（[#13285](https://github.com/earendil-works/pi/issues/13285)）

---

## 开发者痛点

**影响日常使用的关键 Bug**
- **复制时丢失提示词**：Ctrl+Shift+C 期间编辑的内容被清空（[#11379](https://github.com/earendil-works/pi/issues/11379)）
- **模型选择不一致**：`/resume` 忽略会话模型而使用 `--model` 参数（[#13134](https://github.com/earendil-works/pi/issues/13134)）

**工具行为不一致**
- git 仓库外 `grep` 与 `find` 对 `.gitignore` 的处理差异（[#13271](https://github.com/earendil-works/pi/issues/13271)）
- Bedrock/OpenAI provider 间的图片处理不一致（[#8643](https://github.com/earendil-works/pi/issues/8643)）

**认证体验问题**
- MCP token 过期需要完整登出/登录流程（[#10737](https://github.com/earendil-works/pi/issues/10737)）
- Provider 登录 UX 正通过 pi-roam 更新持续改进

**依赖更新**
- 安全补丁：semver 7.8.5 → 7.8.6（ReDoS 漏洞）（[#13277](https://github.com/earendil-works/pi/issues/13277)）
- cross-spawn v8 迁移需要 ESM 命名导入（[#13265](https://github.com/earendil-works/pi/issues/13265)）

**模型目录过时**
- 绑定的 opencode-go 目录缺少新版 DeepSeek 模型（[#13264](https://github.com/earendil-works/pi/issues/13264)，[#13293](https://github.com/earendil-works/pi/issues/13293)）
- `get_available_models` RPC 忽略 enabled models 过滤器（[#13286](https://github.com/earendil-works/pi/issues/13286)）

---

*数据来源：github.com/earendil-works/pi*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this, following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use natural technical Chinese register

Let me translate section by section:

**Header:**
- Qwen Code Community Digest → Qwen Code 社区日报
- Date: 2026-12-18 → keep as is
- Source: github.com/QwenLM/qwen-code → keep as is

**Today's Highlights:**
- v0.30.6 was released with context-usage ring improvements → v0.30.6 发布，上下文用量环交互优化
- Multiple SDK releases (v0.1.55-v0.1.57) bundling CLI versions 0.30.3-0.30.6 → 多款 SDK 发布（v0.1.55-v0.1.57），分别绑定了 CLI 0.30.3-0.30.6
- Several CI failures being tracked → 多个 CI 失败正在追踪中
- Active development on Web Shell features, Managed Agent improvements, and performance optimizations → Web Shell 功能、Managed Agent 优化及性能调优正在积极开发中

**Releases table:**
Need to translate the descriptions while keeping technical terms.

**Hot Issues:**
Translate descriptions and "Why It Matters" sections.

**Key PR Progress:**
Translate PR titles and descriptions.

**Feature Request Trends:**
Translate trend descriptions.

**Developer Pain Points:**
Translate each pain point title and description.

Let me write this out carefully.
</think>


# Qwen Code 社区日报

**日期：** 2026-12-18
**来源：** github.com/QwenLM/qwen-code

---

## 今日要闻

Qwen Code 发布 **v0.30.6**，优化了上下文用量环的交互逻辑，现在点击/轻触即可切换固定弹出层，提供"查看详情"和"查看快照"功能。TypeScript SDK 也同步发布了 v0.1.55–v0.1.57 版本，分别绑定了 CLI 0.30.3–0.30.6。目前 Web Shell 改进、Managed Agent 性能优化以及守护进程长时间运行稳定性加固等工作均在积极推进中。

---

## 版本发布

| 版本 | 类型 | 摘要 | 链接 |
|------|------|------|------|
| **v0.30.6** | CLI | 上下文用量环现在点击/轻触可切换固定弹出层，提供"查看详情"和"查看快照"操作；桌面端悬停保持预览行为。设置 → Context 现显示 `context.aut`。 | [#20565](https://github.com/QwenLM/qwen-code/pull/20565) |
| **sdk-typescript-v0.1.57** | SDK | 捆绑 CLI v0.30.6 | — |
| **sdk-typescript-v0.1.56** | SDK | 捆绑 CLI v0.30.5 | — |
| **sdk-typescript-v0.1.55** | SDK | 捆绑 CLI v0.30.5 | — |

> ⚠️ **注意：** v0.30.6 在 `quality` 任务上曾出现失败（[#21161](https://github.com/QwenLM/qwen-code/issues/21161)），后已重试。

---

## 热门 Issue

| # | 标题 | 优先级 | 评论数 | 重要性说明 |
|---|------|--------|--------|------------|
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | Main CI failed: Managed Agent gate — no test identified | — | **811** | 持续时间最长的 CI 基础设施问题，始于 10 月；大量自动重试标记表明 Managed Agent gate 持续不稳定。 |
| [#20732](https://github.com/QwenLM/qwen-code/issues/20732) | Main CI failed: Qwen Code CI — no test identified | scope/ci-cd | **55** | 近期 CI 失败，未能识别具体测试；临时状态表明主分支可能已越过该失败点。 |
| [#20962](https://github.com/QwenLM/qwen-code/issues/20962) | proposal(managed-agent): load-test per-Turn Session locks and narrow remaining root and tenant locks | P2 | **13** | 提出以测量为优先的方案，解决高并发 Managed Agent Server 性能问题；针对行锁等待和连接池饱和问题。 |
| [#2596](https://github.com/QwenLM/qwen-code/issues/2596) | Qwen CLI keeps adding `</think>` at the end | P2 | **11** | 自 3 月以来持续存在的 CLI 输出格式化 Bug；收到 1 个 👍，表明有用户受影响。 |
| [#21121](https://github.com/QwenLM/qwen-code/issues/21121) | Auto-compaction cannot recover on Qwen wires: cache-sharing request sends thinking_budget against 20,000 output cap | P1 | **3** | Qwen 线路自动压缩存在两个独立缺陷：其一涉及被拒绝的请求结构，其二涉及 1M 上下文窗口上无法触发的比例触发器。 |
| [#20676](https://github.com/QwenLM/qwen-code/issues/20676) | perf(managed-agent): persist final model output and assistant message in one journal transaction | P2 | **9** | 目标是将成功托管轮次的输出持久化合并为单一事务，减少事务开销。 |
| [#19476](https://github.com/QwenLM/qwen-code/issues/19476) | tracking(serve): move qwen serve into its own package | P2 | **7** | 重大重构计划：将 `qwen serve` 从 CLI 包中拆分到 `packages/serve`（涉及 197 个模块导入），以提升可维护性。 |
| [#21176](https://github.com/QwenLM/qwen-code/issues/21176) | Injected fake '[System Instructions]' user-turns demand cancelling live CodeMode cells | P2 | **3** | 安全/并发问题：伪造的系统指令轮次被注入到活跃会话中，但未持久化到客户端日志。 |
| [#21173](https://github.com/QwenLM/qwen-code/issues/21173) | Endless authentication loop — browser opens new login tab every two minutes | P2 | **3** | 用户报告的身份验证 Bug，尽管会话处于活跃状态仍持续弹出登录提示。 |
| [#21190](https://github.com/QwenLM/qwen-code/issues/21190) | deflake: web-shell.goal.spec.ts › keeps local queue actions inline on narrow screen | P2 | **4** | CI 故障巡逻标记的测试不稳定问题；重跑进行中，以确定是随机性还是真实 Bug。 |

---

## 重要 PR 进展

| # | 标题 | 作者 | 分类 | 描述 |
|---|------|------|------|------|
| [#21192](https://github.com/QwenLM/qwen-code/pull/21192) | feat(web-shell): compact background task completion row with click-to-expand | wenshao | UI | 重新设计后台 Shell 完成行的交互：紧凑视图配点击展开详情面板。 |
| [#19881](https://github.com/QwenLM/qwen-code/pull/19881) | [large-test-approved] feat(web-shell): split view grid layout, resize, reorder, new session pane, sidebar indicators, and link sharing | wenshao | UI | Web Shell 分屏视图第二阶段：灵活多面板布局、面板创建、侧边栏联动及安全链接分享。 |
| [#20950](https://github.com/QwenLM/qwen-code/pull/20950) | feat(serve,web-shell): add dual-source model route health and picker indicators | wenshao | UX | 融合提供商报告和本地被动观察计算模型健康度；默认关闭，通过 `ui.showModelHealth` 启用。 |
| [#21196](https://github.com/QwenLM/qwen-code/pull/21196) | feat(managed-agent): capture and persist sanitized Turn/Tool phase timings (V2) | wenshao | 性能 | V2 版本阶段耗时持久化，schema 契约测试通过（82+ 用例）。 |
| [#20997](https://github.com/QwenLM/qwen-code/pull/20997) | feat(serve,acp-bridge,sdk,web-shell): harden daemon long-run baseline | wenshao | 可靠性 | 增强 TLS 发现、大容量磁盘防护、存储清单及宿主机资源限制。 |
| [#21186](https://github.com/QwenLM/qwen-code/pull/21186) | ci(release): split workspace tests by heavy package group | wenshao | CI/CD | 针对 v0.30.6 quality 任务失败进行修复，按重型包分组分割工作区测试。 |
| [#21160](https://github.com/QwenLM/qwen-code/pull/21160) | refactor(managed-agent): lock tenant guards and Session roots before creating them | doudoudOUC | 并发 | 在行写入前加锁，防止竞态条件；替代事务内 upsert 模式。 |
| [#21145](https://github.com/QwenLM/qwen-code/pull/21145) | fix(cli): isolate managed local data under ambient home git metadata | wenshao | Bug Fix | 修复 `qwen serve --managed --open` 在 `$HOME` 或 `~/.qwen` 包含 Git 元数据时失败的问题。 |
| [#21179](https://github.com/QwenLM/qwen-code/pull/21179) | perf(web-shell): parallelize voice WebSocket open with mic capture | wenshao | 性能 | 通过并行化 WebSocket 连接和麦克风初始化，降低语音捕获启动延迟。 |
| [#21187](https://github.com/QwenLM/qwen-code/pull/21187) | feat(autofix-pr): filter collaborator bot placeholders, remove cross-round friction, streamline round orchestration | wenshao | 自动化 | 优化自动化 PR 工作流中的 Watch 和 Fix 执行流程，过滤机器人占位符，减少自引入错误。 |

---

## 功能需求趋势

通过对 Issue 和 PR 的分析，呈现以下主要功能方向：

| 趋势 | 频率 | 示例 |
|------|------|------|
| **Managed Agent 性能与扩展性** | 高 | 按轮次 Session 锁（[#20962](https://github.com/QwenLM/qwen-code/issues/20962)）、日志事务合并（[#20676](https://github.com/QwenLM/qwen-code/issues/20676)）、自动递增主键锁隔离（[#21129](https://github.com/QwenLM/qwen-code/issues/21129)） |
| **Web Shell UI/UX 增强** | 高 | 分屏网格布局（[#19881](https://github.com/QwenLM/qwen-code/pull/19881)）、可折叠进度条（[#21188](https://github.com/QwenLM/qwen-code/pull/21188)）、紧凑后台任务行（[#21192](https://github.com/QwenLM/qwen-code/pull/21192)）、模型健康度指示器（[#20950](https://github.com/QwenLM/qwen-code/pull/20950)） |
| **CLI 重构与模块化** | 中 | 提取 `qwen serve` 为独立包（[#19476](https://github.com/QwenLM/qwen-code/issues/19476)）、大测试文件拆分（[#21085](https://github.com/QwenLM/qwen-code/issues/21085)） |
| **守护进程与长时运行可靠性** | 中 | TLS 发现加固（[#20997](https://github.com/QwenLM/qwen-code/pull/20997)）、存储清单、宿主机资源限制 |
| **会话生命周期管理** | 中 | ACP SDK 升级以解锁 resumeSession/closeSession/forkSession（[#4227](https://github.com/QwenLM/qwen-code/issues/4227)） |
| **自动压缩与 Token 管理** | 中 | Qwen 线路兼容性（[#21121](https://github.com/QwenLM/qwen-code/issues/21121)）、侧查询截断处理（[#13538](https://github.com/QwenLM/qwen-code/issues/13538)） |

---

## 开发者痛点

1. **CI/CD 不稳定** — 反复出现"Main CI failed: no test identified"问题（如 [#14724](https://github.com/QwenLM/qwen-code/issues/14724) 有 811 条评论、[#20732](https://github.com/QwenLM/qwen-code/issues/20732)、[#21163](https://github.com/QwenLM/qwen-code/issues/21163)）。自动 Bot 重试标记表明团队在积极监控，但 Managed Agent gate 和 Qwen Code CI 的根本原因仍未根除。

2. **CLI 输出产物** — CLI 错误添加 `</think>` 终止符这一长期 Bug（[#2596](https://github.com/QwenLM/qwen-code/issues/2596)）影响了脚本集成和 CI 流水线。

3. **无头模式工具可见性** — `tool_search` 和 `tool_call` 报告工具"未找到"时未说明禁用原因（[#21067](https://github.com/QwenLM/qwen-code/issues/21067)），令自动化工作流开发沮丧。

4. **Windows 特定问题** — `.qwen` 目录在启动后创建时，项目设置热重载失败（[#17489](https://github.com/QwenLM/qwen-code/issues/17489)）；身份验证循环每 2 分钟打开新登录标签页（[#21173](https://github.com/QwenLM/qwen-code/issues/21173)）。

5. **性能突增** — `postedCommentIdsForTranscript` 函数导致 3.2 秒延迟和 +903 MB RSS 峰值（[#19401](https://github.com/QwenLM/qwen-code/issues/19401)），影响 serve 响应能力。

6. **沙箱退出码行为** — 沙箱启动错误打印失败消息但以退出码 0 退出（[#19272](https://github.com/QwenLM/qwen-code/issues/19272)），破坏自动化检查。

7. **大型单体测试文件** — `packages/cli/src/serve/server.test.ts` 达 58,305 行 / 约 1,378 个测试用例（[#21085](https://github.com/QwenLM/qwen-code/issues/21085)），造成维护负担和迭代周期延长。

---

*本日报数据来源于 2026-12-18 的 QwenLM/qwen-code GitHub 数据。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*