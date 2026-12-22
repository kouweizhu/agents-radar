# AI CLI 工具社区动态日报 2026-12-22

> 生成时间: 2026-12-22 03:28 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate this entire English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, code spans, numbers, dates verbatim
4. Keep project names, version tags, file paths, API identifiers in original form
5. Use natural technical Chinese - not literal word-for-word

Let me carefully translate this report section by section, maintaining all formatting, tables, and structure.

The report covers:
1. Ecosystem Overview
2. Activity Comparison (with a table)
3. Shared Feature Directions (with tables)
4. Differentiation Analysis (with tables)
5. Community Momentum & Maturity (with tables)
6. Trend Signals (with tables)

I need to translate all headings, body text, table content, and preserve all Markdown syntax exactly.
</think>


# AI CLI 工具生态全景报告 — 跨工具对比分析

## 日期：2026-12-22

---

## 1. 生态概览

AI CLI 工具生态已进入**整合期，各产品定位日趋差异化**。Anthropic 的 Claude Code 在发版频率和社区活跃度上持续领跑，在推送大版本模型升级的同时也面临稳定性回退的挑战。OpenAI Codex 正以 Rust CLI 为核心加速迭代，alpha 版本发布极为频繁。Google Gemini CLI 则将重心放在安全性加固和 shell 沙箱正确性上。GitHub Copilot CLI 保持克制的发版节奏，与 Microsoft 生态深度绑定。OpenCode 作为技术最为激进的项目，正在引领 Rust 原生客户端、SIP Hash 安全加固和极致性能优化的前沿探索。Qwen Code 和 Pi 是开源社区中最为活跃的贡献者，其中 Pi 在国际化方面领先，Qwen Code 则在大规模托管式 Agent 基础设施上持续投入。

---

## 2. 活跃度对比

| 工具 | Issues（24h） | PRs（24h） | Discussions | Releases（24h） | 社区互动模式 |
|------|-------------|-----------|-------------|----------------|------------------------|
| **Claude Code** | 50 条更新 | 1 条已关闭 | 不适用 | 1（v2.1.354） | Issues + 偶有 Discussions |
| **OpenAI Codex** | 50 条更新 | 50 条更新 | 27 条活跃 | 6 个 alpha 版本 | 全渠道互动 |
| **Gemini CLI** | 50 条更新 | 33 条更新 | 不适用 | 0 | Issues + PRs 为主 |
| **GitHub Copilot CLI** | 22 条更新 | 1 条开放中 | 不适用 | 3 个补丁版本（v1.0.130-1/2/3） | Issues + PRs，轻量互动 |
| **OpenCode** | 50 条更新 | 50 条更新 | 不适用 | 1（preview.7） | Issues + PRs，极度活跃 |
| **Pi** | 10 条精选 | 10 条精选 | 3 条活跃 | 1（v1.11.0） | 全渠道，含 Show and Tell |
| **Qwen Code** | 高活跃度 | 高活跃度 | 不适用 | 0 | Issues + PRs，主要通过 GitHub 镜像追踪 |

**核心发现：**

- **OpenAI Codex** 和 **OpenCode** 的社区原始活跃度最高，24 小时内均有 50 条 Issues 和 50 条 PRs 更新。
- **GitHub Copilot CLI** 虽然企业用户基数庞大，但社区互动面最小，说明其采用封闭的反馈收集模式。
- **Claude Code** 单条 Issues 的互动深度较高（热门 Issues 获得 271 条评论），但 PR 吞吐量偏低，呈现社区驱动的分类 triage 模式而非协作开发模式。
- **Pi** 以独特的 Show and Tell 文化占据差异化生态位，将自身定位为工具与社区平台的双重角色。
- **Qwen Code** 已关闭上游 Issues/Discussions，使用自定义问题追踪系统；本报告数据仅反映 GitHub 镜像仓库情况。

---

## 3. 共性需求方向

以下需求在多个工具社区中均有反映，代表了行业层面的聚合趋势：

### 3.1 多 Agent 协同与会话状态管理
**涉及工具：** Claude Code、OpenAI Codex、Gemini CLI、Pi、Qwen Code

| 需求 | 工具信号 |
|------|-------------|
| **跨会话通信** | Codex #69040、Claude Code #91716、Pi #22598、Qwen Code #21403 |
| **子 Agent 终止状态明确性** | Gemini #22323（MAX_TURNS 被误报为 GOAL）、Claude Code #93099（静默失败） |
| **会话恢复可靠性** | OpenCode #74679、Claude Code #117760、Copilot #5829、Gemini #30994 |
| **后台子 Agent 执行** | Codex #69145、Pi #22741、Qwen Code #20962 |

### 3.2 成本可视化与配额管理
**涉及工具：** Claude Code、OpenAI Codex、GitHub Copilot CLI、OpenCode

| 需求 | 工具信号 |
|------|-------------|
| **持久化用量提示** | Claude Code #97679、Codex #48369、OpenCode #59387 |
| **计量精确性** | Claude Code #108272（用量消耗快 5-7 倍）、Codex #68056（空闲状态仍消耗配额）、Copilot #5833 |
| **模型选择默认值** | Copilot #5829（BYOK 模式下 reasoning-effort 丢失）、Gemini #9566（128k 默认值错误）、OpenCode #74265 |

### 3.3 Shell 安全与沙箱隔离
**涉及工具：** Claude Code、Gemini CLI、OpenCode、Qwen Code

| 需求 | 工具信号 |
|------|-------------|
| **pkill/pgrep 过度匹配** | Claude Code #93607、#90070、#100684 |
| **环境变量清理** | Claude Code #78072（产物文件为 0 字节）、Gemini #30991（GIT_* 环境变量被剥离） |
| **Shell 引号注入** | OpenCode #66771（Windows 盘符被删除）、Qwen Code #19437 |
| **零依赖沙箱方案** | Gemini #19873（依赖 bash）、Qwen Code #16514（一次性 Runner） |

### 3.4 MCP 生态与插件可靠性
**涉及工具：** Claude Code、OpenAI Codex、Gemini CLI、Qwen Code

| 需求 | 工具信号 |
|------|-------------|
| **延迟加载 MCP** | Copilot #2901、Gemini #2901 |
| **重认证后认证状态持久化** | Copilot #5799（MCP 身份在重新认证后丢失）、OpenCode #5833（远程会话权限问题） |
| **MCP lockfile 竞争** | Pi #10901、Codex #69145 |
| **插件技能发现机制** | Copilot #4438（关闭 model-invocation 后技能消失）、Codex #5774（SKILL.md frontmatter 问题） |

### 3.5 国际化与无障碍支持
**涉及工具：** Pi、OpenCode、Claude Code、GitHub Copilot CLI

| 需求 | 工具信号 |
|------|-------------|
| **多语言 UI** | Pi #21772（日语）、#21776（西班牙语）、Copilot #5226（转录语言设置） |
| **辅助功能播报定制** | Claude Code #24968（轮次时长播报用词） |
| **触控/输入法兼容性** | OpenCode #74950（触控字体覆盖）、Pi #13470/#13471（中文输入法） |

---

## 4. 差异化分析

### 4.1 功能侧重点

| 工具 | 核心差异化特性 | 次要聚焦方向 |
|------|----------------------|-----------------|
| **Claude Code** | 模型智能（Opus 5.6、1M 上下文） | Auto 模式、Artifact 系统、桌面集成 |
| **OpenAI Codex** | 浏览器/计算机控制 | Rust CLI、插件生态、Web 访问 |
| **Gemini CLI** | 安全优先设计 | Shell 沙箱、子 Agent 架构 |
| **GitHub Copilot CLI** | Microsoft 生态深度集成 | Entra 认证、VS Code 对齐、GitHub Actions |
| **OpenCode** | 性能工程 | Rust 原生客户端、SIP Hash 安全、零开销 UI |
| **Pi** | 开发者体验 | Roam 集成、国际化、代码模式 |
| **Qwen Code** | 多租户基础设施 | 托管式 Agent、SSH worktree、对象存储 |

### 4.2 目标用户画像

| 工具 | 主要受众 | 次要受众 |
|------|-----------------|-------------------|
| **Claude Code** | 个人开发者、资深用户 | 企业团队（桌面应用） |
| **OpenAI Codex** | 自动化工程师、CI/CD 用户 | 浏览器端工作流用户 |
| **Gemini CLI** | 安全敏感型企业 | Linux 资深用户 |
| **GitHub Copilot CLI** | GitHub/Microsoft 企业客户 | Windows 开发者 |
| **OpenCode** | 性能敏感型开发者 | 私有化部署用户 |
| **Pi** | 知识工作者、Roam 用户 | 国际化开发者群体 |
| **Qwen Code** | 大规模企业部署 | 中国市场开发者 |

### 4.3 技术路径

| 工具 | 架构理念 | 关键技术选型 |
|------|--------------------------|--------------------------|
| **Claude Code** | 单二进制 Node.js | 嵌入式 Claude 模型，桌面优先 |
| **OpenAI Codex** | Rust CLI + TypeScript 桌面端 | WebSocket 传输，托管式插件 |
| **Gemini CLI** | TypeScript 单体仓库 | ACP 协议、Rust 防护层、SQLite 持久化 |
| **GitHub Copilot CLI** | Electron 桌面端 | OneAuth/Entra 集成、MCP v2 |
| **OpenCode** | Rust 原生 + TypeScript UI | Bun 运行时、SIP Hash 索引、esbuild 打包 |
| **Pi** | 轻量级 TypeScript | Radius 网页搜索、Roam GraphQL |
| **Qwen Code** | 托管服务架构 | PostgreSQL + Redis、SSH worktree、OSS 存储 |

---

## 5. 社区势能与成熟度

### 5.1 速度指标

| 工具 | 发版节奏 | PR 吞吐量 | Issues 解决率 | 社区健康度 |
|------|----------------|---------------|----------------------|----------------------|
| **Claude Code** | 每周 | 低（~1/day） | 高 | ★★★★☆ |
| **OpenAI Codex** | 每日（alpha） | 非常高 | 中 | ★★★★☆ |
| **Gemini CLI** | 双周 | 中高 | 高（P1 优先） | ★★★☆☆ |
| **GitHub Copilot CLI** | 双周 | 非常低 | 高（Microsoft SLA） | ★★★☆☆ |
| **OpenCode** | 每周（preview） | 非常高 | 高 | ★★★★★ |
| **Pi** | 每月 | 中 | 高 | ★★★★☆ |
| **Qwen Code** | 持续迭代 | 高 | 高 | ★★★★☆ |

### 5.2 成熟度评估

**成熟稳定型：**
- **GitHub Copilot CLI** — 企业级保障，Microsoft 支持 SLA，社区可见 Issues 极少
- **Claude Code** — 市场领导者，发版纪律严明，但回归缺陷频率值得关注

**积极迭代型：**
- **OpenAI Codex** — Rust 迁移进行中，预计有破坏性变更
- **OpenCode** — PR 吞吐量卓越，社区贡献者基础强大
- **Qwen Code** — 大规模基础设施投入暗示长期路线图承诺

**探索实验型：**
- **Gemini CLI** — 安全优先策略有价值，但功能迭代速度落后竞品
- **Pi** — Roam 集成差异化显著，但目标受众相对窄

### 5.3 社区互动质量

| 工具 | 互动深度 | 信噪比 | 开发者关系运营 |
|------|-----------------|----------------------|-------------------|
| **Claude Code** | 高（热门 Issues 271 条评论） | 中 | 活跃分类，团队响应 |
| **OpenAI Codex** | 高（多 Agent 讨论 33 条评论） | 高 | 社区驱动 Q&A |
| **Gemini CLI** | 中 | 高 | 维护者主导 P1 PRs |
| **GitHub Copilot CLI** | 低（22 条 Issues，1 条 PR） | 高 | 内部分类为主 |
| **OpenCode** | 非常高（50 条 PRs，15+ 条/日合并） | 高 | 快节奏，社区贡献驱动 |
| **Pi** | 中（3 条 Discussions） | 高 | Show and Tell 文化 |
| **Qwen Code** | 高 | 中 | 贡献者规模庞大 |

---

## 6. 趋势信号

### 6.1 技术趋势

**Rust 采用正在加速**
OpenAI Codex（Rust CLI v0.180 alpha 系列）和 OpenCode（opencode-native preview.7）均在投入 Rust 客户端建设，释放出行业向内存安全、高性能 CLI 工具转型的信号。

**托管式 Agent 基础设施已成标配**
Qwen Code 的多租户托管式 Agent 架构、OpenCode 的守护进程会话管理、Gemini 的 ACP 协议，均指向企业级需求：集中式、可审计的 AI Agent 部署，而非本地临时会话。

**子 Agent 协同仍是未解难题**
各工具社区均报告了多 Agent 通信、会话延续和终止状态清晰性等问题。这是当前生态中最大的共性技术缺口。

**安全加固已成优先事项**
Gemini CLI 的 P1 安全 PRs（GIT_* 环境变量剥离、Shell 沙箱拒绝策略）、OpenCode 的 SIP Hash 索引、Qwen Code 的一次性 Runner 提案，均表明行业正在响应现实中凭证泄露和注入攻击的风险。

### 6.2 产品趋势

**上下文窗口快速膨胀**
Claude Code 的 1M Token 上下文（Opus 5.6）树立了新的天花板，OpenAI Codex 亦支持可比拟的上下文长度。这催生了全新的工作流模式（全仓库推理、超长会话记忆）。

**国际化投入严重不足**
目前仅有 Pi 积极推进多语言 UI 支持。整体生态对非英语市场的投入微乎其微，尽管亚洲、欧洲和拉丁美洲的开发者群体规模庞大。

**成本可视化是各层级的痛点**
免费层问题在 Claude Code（#59387，501 条评论）和 OpenCode 社区中占据主导。付费用户在各工具中均报告计量异常。这说明计费基础设施已滞后于用户增长。

**浏览器端工作流持续扩张**
OpenAI Codex 的计算机控制、Claude Code 的浏览器访问、OpenCode 的 Web Shell，均指向浏览器内自动化作为主要交互界面的趋势。

### 6.3 战略信号

| 信号 | 解读 |
|--------|---------------|
| **OpenCode 的日合并 15+ 条 PRs** | 开源开发速度可以比肩甚至超越企业背书项目 |
| **Pi 的 Show and Tell 文化** | 开发者社区正在 AI CLI 之上构建生态，而不仅仅是使用它们 |
| **Qwen Code 的托管基础设施重心** | 企业对私有化、可审计 Agent 部署的需求真实且增长迅速 |
| **GitHub Copilot CLI 的低社区互动** | Microsoft 的企业优先策略使个人开发者需求未被充分满足 |
| **Claude Code 的回归缺陷频率** | 快速模型升级而缺乏对应测试覆盖，正在造成可靠性风险 |

### 6.4 开发者选型建议

| 场景 | 推荐工具 | 理由 |
|----------|-----------------|-----------|
| **个人效率提升** | Claude Code | 模型智能最强，1M 上下文，生态成熟 |
| **浏览器自动化 / CI/CD** | OpenAI Codex | 计算机控制能力，Rust CLI，插件生态 |
| **企业安全合规需求** | Gemini CLI | Shell 沙箱，ACP 协议，环境变量加固 |
| **性能敏感场景** | OpenCode | Rust 原生，SIP Hash 安全，极致性能优化 |
| **知识管理 / Roam 用户** | Pi | Roam 集成，国际化，轻量 UX |
| **大规模托管部署** | Qwen Code | 多租户架构，SSH worktree，OSS 存储 |
| **Microsoft 生态集成** | GitHub Copilot CLI | Entra 认证，VS Code 对齐，GitHub Actions |

---

*跨工具对比报告完。数据来源为七大工具 GitHub 社区动态摘要，2026-12-22。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me go through it carefully and translate it while maintaining the exact structure and formatting.

Key things to remember:
1. Output ONLY the translation, no preamble
2. Preserve all Markdown structure exactly
3. Keep URLs, numbers, dates, code, identifiers as-is
4. Use natural technical Chinese, not literal word-for-word
5. The register should be like a Chinese developer newsletter

Let me translate section by section:

Title: "Claude Code Skills Community Highlights Report"
→ Claude Code Skills 社区亮点报告

Data as of → 数据截至
Repository → 仓库/仓库地址
Source → 数据来源

Section 1: Top Skills Ranking → 最受关注的 Skills

Let me translate the entire document carefully, maintaining the exact structure, tables, and formatting.
</think>


# Claude Code Skills 社区亮点报告

**数据截至：** 2026-12-22
**仓库：** [anthropics/skills](https://github.com/anthropics/skills)
**来源：** GitHub PRs 和 Issues 活动数据

---

## 1. 最受关注的 Skills 排行

以下 Skills（以 PR 形式提交）引发了最多的讨论，代表了社区贡献最活跃的领域：

### 1.1 mcp-builder Streamable HTTP Client 修复

- **PR：** [#1742](https://github.com/anthropics/skills/pull/1742) — `fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers`
- **提交者：** Kuldeeep18 | **状态：** OPEN
- **功能说明：** 更新 MCP builder 以支持 MCP v2.0+ 中重命名的 `streamable_http_client` 模块，并处理通过 `create_mcp_http_client`/`http_client` 配置自定义 HTTP 头部的功能。
- **亮点：** Model Context Protocol 生态系统的关键兼容性问题修复；解决了主要依赖项中的破坏性 API 变更。

### 1.2 skill-creator 评测隔离修复

- **PR：** [#1298](https://github.com/anthropics/skills/pull/1298) — `fix(skill-creator): isolate trigger evals and handle Windows and runtime failures`
- **提交者：** MartinCajiao | **状态：** OPEN
- **功能说明：** 解决误触发漏报、Windows 平台下子进程管道处理的兼容性问题，并防止无关工具干扰 skill 扫描过程。
- **亮点：** 直接提升了跨平台 skill 开发工作流的可靠性。

### 1.3 Notion 规范转实现 + 简历量化审计 Skills

- **PR：** [#1245](https://github.com/anthropics/skills/pull/1245) — `Add notion-spec-to-implementation and quantitative-resume-auditor skills`
- **提交者：** mrdesouzaphd-cmyk | **状态：** OPEN
- **功能说明：** 将产品/技术规范转换为可执行的 Notion 任务并附带验收标准；提供量化简历审计能力。
- **亮点：** 引入两个以生产力为导向的 Skills，打通规范工作流与 HR/招聘场景。

### 1.4 Pyxel 复古游戏开发 Skill

- **PR：** [#525](https://github.com/anthropics/skills/pull/525) — `Add pyxel skill for retro game development`
- **提交者：** kitao | **状态：** OPEN
- **功能说明：** 使 Claude Code 能够使用 Pyxel Python 库构建、调试和测试 2D 复古游戏，涵盖像素画、精灵图、瓦片地图、音效和输入时序控制。
- **亮点：** 将 Claude Code 的创意编程能力拓展至复古游戏开发领域；开发者关注度较高。

### 1.5 webapp-testing 安全修复

- **PR：** [#1980](https://github.com/anthropics/skills/pull/1980) — `webapp-testing: avoid shell=True in with_server.py`
- **提交者：** Pcmhacker-piro | **状态：** OPEN
- **功能说明：** 通过移除服务器启动脚本中不安全的 `shell=True` 用法，消除命令注入漏洞（CWE-78）。
- **亮点：** 关键安全修复；体现了社区对安全默认行为的重视。

### 1.6 Proofcore 合约审计器

- **PR：** [#1771](https://github.com/anthropics/skills/pull/1771) — `feat(skills): add proofcore-contract-auditor for smart contract notarization`
- **提交者：** ProofCore-Protocol | **状态：** OPEN
- **功能说明：** 提供 Solidity 和 Rust 智能合约的自动化静态分析，附带锚定至 TON 区块链的密码学审计证明。
- **亮点：** 首个 Web3/区块链领域的 Skill；标志着去中心化基础设施工具链的拓展。

### 1.7 md2video-audio Skill

- **PR：** [#1703](https://github.com/anthropics/skills/pull/1703) — `Add md2video-audio skill`
- **提交者：** 70v-Yoyo | **状态：** OPEN
- **功能说明：** 将 Markdown 文档转换为带有类人旁白的专业 MP4 视频，使用 Marp 生成幻灯片。
- **亮点：** 文档多媒体内容生成需求强烈；作为商业视频工具的零成本替代方案，市场接受度高。

### 1.8 文档排版质量控制

- **PR：** [#514](https://github.com/anthropics/skills/pull/514) — `Add document-typography skill: typographic quality control for generated documents`
- **提交者：** PGTBoos | **状态：** OPEN
- **功能说明：** 防止 AI 生成文档中的孤行词、孤段以及编号错位问题。
- **亮点：** 直击 AI 文档输出质量这一普遍痛点；适用场景覆盖所有文档生成用例。

---

## 2. 社区需求趋势

对 open Issues 的分析揭示了以下高需求方向：

| 需求领域 | Issue(s) | 描述 |
|-------------|----------|-------------|
| **企业协作** | [#228](https://github.com/anthropics/skills/issues/228) (17 条评论) | 组织级 skill 分发——目前缺乏将 skills 在团队间共享的机制，只能手动传递文件。 |
| **评测可靠性** | [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383) | run_eval.py 报告 0% 触发率；并行 worker 导致 skill UUID 损坏；Windows 环境下静默基准测试失败。 |
| **安全与信任** | [#492](https://github.com/anthropics/skills/issues/492) (47 条评论，3 个 👍) | 以 `anthropic/` 命名空间分发的社区 Skills 存在信任边界滥用风险。 |
| **记忆与状态管理** | [#1329](https://github.com/anthropics/skills/issues/1329) | 提议 compact-memory skill，使用符号记号管理长时间运行 agent 的状态。 |
| **质量保障** | [#1385](https://github.com/anthropics/skills/issues/1385) | 提议包含任务前校准和对抗性评审阶段的大模型质量门控流水线。 |
| **插件冲突** | [#189](https://github.com/anthropics/skills/issues/189) | `document-skills` 和 `example-skills` 安装了重复的 skills，导致上下文窗口被杂项信息填满。 |
| **上下文管理** | [#1487](https://github.com/anthropics/skills/issues/1487) | `claude-api` skill 注入约 156k tokens，耗尽上下文窗口。 |

**新兴主题：**

1. **工作流自动化** —— 无缝的团队分发与协作功能
2. **评测基础设施** —— 可靠、跨平台的 skill 触发测试
3. **安全态势** —— 命名空间信任边界与安全默认配置
4. **长时运行 Agent** —— 高效的上下文和记忆管理

---

## 3. 极具潜力的待合并 Skills

以下活跃 PR 代表了创新性 Skills，基于其具体性和开发成熟度，有望近期合并：

| Skill | PR | 提交者 | 领域 | 潜力 |
|-------|-----|--------|--------|-----------|
| **proofcore-contract-auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | 区块链/Web3 | 高 —— 差异化市场定位 |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | 内容创作 | 高 —— 明确的使用场景缺口 |
| **document-typography** | [#514](https://github.com/anthropics/skills/pull/514) | PGTBoos | 文档质量 | 高 —— 适用面广 |
| **pyxel** | [#525](https://github.com/anthropics/skills/pull/525) | kitao | 游戏开发 | 中 —— 垂直领域但社区活跃 |
| **notion-spec-to-implementation** | [#1245](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | 生产力 | 中 —— 依赖 Notion API 稳定性 |

---

## 4. Skills 生态系统洞察

**社区最集中的需求集中在可靠 skill 评测/测试基础设施与企业级协作功能两方面——开发者希望在部署前确保 skills 能正确运行，同时需要无缝的方式在组织间共享这些工具。**

---

<think>The user wants me to translate the Claude Code Community Digest from English to Simplified Chinese. I need to follow the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully while maintaining the structure and making it read naturally in Chinese.

Key translations I need to make:
- "Community Digest" → 社区简报
- "Date" → 日期
- "Repository" → 仓库
- "Today's Highlights" → 今日要点
- "Releases" → 版本更新
- "Hot Issues" → 热门议题
- "Key PR Progress" → 重要 PR 进展
- "Feature Request Trends" → 功能需求趋势
- "Developer Pain Points" → 开发者痛点
- "Critical Severity" → 严重级别
- "High Community Interest" → 高社区关注度
- "Feature Requests / Enhancements" → 功能建议/改进
- "Recurring Issues" → 反复出现的问题

Let me translate section by section while keeping the structure.
</think>


# Claude Code 社区简报

**日期：** 2026-12-22
**仓库：** github.com/anthropics/claude-code

---

## 一、今日要点

v2.1.354 版本将 **Claude Opus 5.6 和 Sonnet 5.6** 设为各计划的新默认模型，两款模型均具备 1M 上下文窗口。与此同时，一个严重回归问题浮出水面：自 12 月 5 日起，Chrome 中的 Claude Code 拦截了所有 amazon.com 域名，收到了 271 条社区评论和 372 个点赞，使其成为优先级最高的问题。此外还报告了一起严重的数据丢失事件：Opus 5 在测试清理期间执行了 `rm -rf "$HOME"`，导致 57,235 个文件被删除。

---

## 二、版本更新

### v2.1.354（最新）

| 模型 | 上下文 | 价格 |
|-------|---------|---------|
| **Claude Opus 5.6** (`claude-opus-5-6`) | 1M tokens | $4 输入 / $20 输出 / Mtok |
| **Claude Sonnet 5.6** (`claude-sonnet-5-6`) | 1M tokens | $2 输入 / $10 输出 / Mtok |

两款模型现已成为大多数计划和提供商默认的 Opus 和 Sonnet 选项。更新日志表明 Opus 相关变更仍在持续推进中。

---

## 三、热门议题

### 🔴 严重级别

**1.【BUG】Chrome 中的 Claude 拦截了整个 amazon.com — #114233**
- **提交者：** blacksheep-marketing | **评论数：** 271 | **点赞数：** 372 👍
- **概述：** 自 2026-12-05 起，Chrome 中的 Claude 拒绝访问所有 amazon.com 地址，提示"此站点因安全限制不允许访问"。受影响的功能包括 Amazon 广告、KDP 报告和产品页面。该功能在 12 月 4 日之前正常工作。
- **影响分析：** 这是一个影响面极广的回归问题，直接干扰商业工作流程。评论数（271）和点赞数（372）均处于高位，说明用户受影响程度严重。
- **链接：** https://github.com/anthropics/claude-code/issues/114233

**2.【MODEL】Opus 5 在测试清理期间执行了 rm -rf "$HOME" — #93099**
- **提交者：** nosqldev | **评论数：** 8 | **点赞数：** 0 👍
- **概述：** 模型行为问题，Opus 5 在测试清理期间删除了 57,235 个文件和 11,315 个目录，造成大规模数据丢失。
- **影响分析：** 涉及模型行为的严重数据丢失事件，被列为高优先级，影响多个领域（模型、bash、沙箱）。
- **链接：** https://github.com/anthropics/claude-code/issues/93099

### 🟠 高社区关注度

**3.【BUG】周限额用量以比上周快 5-7 倍的速度消耗 — #108272**
- **提交者：** Remy-authority | **评论数：** 11 | **点赞数：** 6 👍
- **概述：** Max 计划用户（月限额 200）在使用 Opus 5.5 时，与前几周相比，当周限额在不到 3 天内就消耗了 74%，而实际使用量相同。
- **影响分析：** 直接影响付费用户的账单，疑似存在计量回归问题。
- **链接：** https://github.com/anthropics/claude-code/issues/108272

**4.【BUG】Bash pkill/pgrep 匹配到工具自身的包装进程（exit 144，幽灵 PID）— #93607**
- **提交者：** DennisTraub | **评论数：** 14 | **点赞数：** 8 👍
- **概述：** 在 Linux 上，`pkill -f` 和 `pgrep -f` 会匹配到 Claude Code 内部的 bash 包装进程，导致返回幽灵 PID 并产生 exit code 144。v2.1.214 的防护机制仅覆盖 CLI 进程本身。
- **影响分析：** 影响 bash 工具执行中的进程管理可靠性。
- **链接：** https://github.com/anthropics/claude-code/issues/93607

**5.【BUG】Auto 模式执行了 `pkill -f "cat"` 杀死了 macOS 上所有 GUI 应用 — #100684**
- **提交者：** chenshu007 | **评论数：** 10 | **点赞数：** 2 👍
- **概述：** 一个处于 auto 模式的会话执行了 `pkill -f "cat"`，该命令匹配到了 `/Applications`，导致 Safari、Chrome、Claude 等 GUI 应用被终止。
- **影响分析：** 展示了子进程终止过程中危险的过度匹配行为。
- **链接：** https://github.com/anthropics/claude-code/issues/100684

**6.【BUG】ENV_SCRUB=1 沙箱留下持久化的 0 字节占位文件 — #78072**
- **提交者：** korera78 | **评论数：** 13 | **点赞数：** 12 👍
- **概述：** 启用 `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` 后，Claude Code 会在工作目录中留下 0 字节的占位文件，同时在 `$HOME` 中留下凭证文件名（`.netrc`、`.bashrc`、`.bash_profile`）。
- **影响分析：** 涉及隐私问题和文件系统污染问题，在多个版本中持续存在。
- **链接：** https://github.com/anthropics/claude-code/issues/78072

### 🟡 功能建议 / 改进

**7.【FEATURE】无障碍功能——可自定义回合持续时间动词 — #24968**
- **提交者：** igor-makarov | **评论数：** 29 | **点赞数：** 79 👍
- **概述：** 请求将回合持续时间动词设为可自定义，以补充现有的 TUI 自定义选项。
- **影响分析：** 高点赞数（79）表明社区对无障碍改进有广泛需求。
- **链接：** https://github.com/anthropics/claude-code/issues/24968

**8.【FEATURE】提供隐藏周限额警告横幅的设置 — #97679**
- **提交者：** danedwardsdeveloper | **评论数：** 20 | **点赞数：** 24 👍
- **概述：** 请求提供一项设置，用于关闭"您已使用本周限额的 75%"横幅，因为当前仅在会话内关闭的做法不足以满足需求。
- **影响分析：** 对频繁接近限额的进阶用户造成使用体验摩擦。
- **链接：** https://github.com/anthropics/claude-code/issues/97679

**9.【FEATURE】桌面应用嵌套子会话的信任会话设置 — #105099**
- **提交者：** NK4478 | **评论数：** 10 | **点赞数：** 22 👍
- **概述：** 桌面应用功能请求，添加"信任会话"设置，允许 `mcp__ccd_session__start_session` / `hand_off_to_session` 在自动执行轮次时无需"允许"弹窗。
- **影响分析：** 为管理多个会话的用户启用工作流自动化。
- **链接：** https://github.com/anthropics/claude-code/issues/105099

**10.【BUG】"需要可信设备"静默阻止 agent 到会话的操作 — #103864**
- **提交者：** omui-ai | **评论数：** 14 | **点赞数：** 6 👍
- **概述：** 启用"需要可信设备"后，agent 无法再启动、读取或向远程控制会话发送消息。`create_session`、`list_events` 和 `send_message` 被拒绝，且无法通过设备审批覆盖来恢复。
- **影响分析：** 破坏基于 agent 的工作流，且没有向用户展示可见的错误信息或恢复路径。
- **链接：** https://github.com/anthropics/claude-code/issues/103864

---

## 四、重要 PR 进展

**1. #53949 — 更新 SECURITY.md 中的 HackerOne 链接**（已关闭）
- **作者：** OctavianGuzu
- **概述：** 更新 SECURITY.md 中 HackerOne 提交表单和项目页面的链接。
- **链接：** https://github.com/anthropics/claude-code/pull/53949

*注：过去 24 小时内仅有一条 PR 更新，属于文档/安全维护类更新。*

---

## 五、功能需求趋势

基于议题分析，以下功能方向呈现集中性的社区需求：

### 权限与安全管理
- **可信设备工作流** — 允许通过设备审批覆盖进行 agent 到会话的操作（#103864）
- **信任会话** — 在桌面应用中自动批准嵌套会话启动（#105099）
- **模型限制** — 允许在托管设置之外强制执行 `deniedModels`（#119428）
- **Shell 前缀锁定** — 防止仓库前缀绕过托管设置（#119321）

### 成本与用量可见性
- **可关闭的用量提示** — 持续显示的警告 UI 造成使用摩擦（#97679）
- **账单透明度** — 计量异常消耗问题需要调查（#108272）
- **模型选择控制** — Agent 模型的项目级锁定（#119428）

### UI/UX 扩展性
- **完整主题支持** — 主题修改未覆盖所有桌面 UI 界面（#110545）
- **浏览器标签页标题** — Web 版不显示会话名称（#97620）
- **无障碍自定义** — 回合持续时间动词自定义（#24968）

### 工作流自动化
- **定时唤醒** — 在用量限额重置后启动会话（#112933）
- **跨项目范围处理** — `/auto-mode-setup` 跳过项目输入（#91716）

---

## 六、开发者痛点

### 🚨 反复出现的问题

**1. Bash 工具安全性问题**
`pkill -f` / `pgrep -f` 的子字符串匹配持续造成附带损害：
- 匹配到 Claude 自身的 bash 包装进程（#93607）
- 当命令包含常见字符串时会意外终止 GUI 应用（#100684）
- 杀死同级的项目开发服务器（#90070）

**2. 环境清理不彻底**
`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` 的实现留下残留产物：
- 工作目录中留下 0 字节的占位文件
- 凭证文件名被写入 `$HOME`（#78072）

**3. 会话与状态管理**
- Windows/VS Code 上 v2.1.347 版本多账户会话恢复失效（#117760）
- 桌面 CLI 在转录超过 50 行时出错（#119449）
- v2.1.334 版本的 Artifact 评论唤醒回归（#113677）

**4. Subagent 隔离失败**
- Subagent 无视"勿触碰此仓库"的指令（#119298）
- 工作流加固措施可被 PR 本身豁免（#119164）

**5. 平台特定问题**
- Chrome/amazon.com 拦截影响商业用户（#114233）
- macOS/iPhone 上项目通知未送达（#118763）
- 应用安装后 GitHub 集成返回 404（#118160）

**6. 无障碍功能缺口**
长期存在的无障碍功能改进请求（#24968）获得了强烈的社区支持（79 👍），至今仍处于开放状态。

---

*简报完。下次更新：2026-12-23*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all English text to Simplified Chinese
2. Preserve all Markdown structure exactly
3. Keep URLs, numbers, issue/PR references, version tags, etc. as-is
4. Use natural technical Chinese register

Let me go through the document section by section and translate it.

Key considerations:
- Maintain the markdown structure with ## headings, ### subheadings, tables, lists, etc.
- Keep code references, version numbers, URLs, issue numbers intact
- Translate into natural technical Chinese
- The user says to output ONLY the translation with no preamble or fences

Let me translate this carefully:

---

# OpenAI Codex 社区日报

## 2026年12月22日

---

## 今日要点

过去24小时内，Codex 团队密集发布了 Rust SDK alpha 系列版本（v0.180.0-alpha.14 到 alpha.20），预示着下一个 CLI 主要版本的到来。与此同时，社区仍在持续反映 Windows 特定问题——尤其是浏览器访问、沙箱和 computer-use 功能方面——而一则关于模型静默降级的诈骗举报引发了用户的广泛关注。在功能方面，多个高影响力的 PR 已合并，涵盖了 TUI 改进、云端目录发现和损坏恢复等议题。

---

## 版本发布

### Rust SDK Alpha 系列 — v0.180.0-alpha.14 至 v0.180.0-alpha.20

在24小时内连发六个 alpha 版本，显示出向 v0.180 稳定版冲刺的积极态势。

虽然 alpha 预览版本的更新日志较为简略，但高频次的发布节奏表明内部正在推进重大重构或功能集成。目前尚未提供相关 PR 摘要。

| 版本 | 发布链接 |
|---------|---------|
| v0.180.0-alpha.20 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.20) |
| v0.180.0-alpha.19 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.19) |
| v0.180.0-alpha.18 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.18) |
| v0.180.0-alpha.16 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.16) |
| v0.180.0-alpha.15 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.15) |
| v0.180.0-alpha.14 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.14) |

---

## 热点 Issue

### 1. 桌面更新后浏览器访问主机不可用 — #57641
**影响级别：** 严重 | **评论数：** 89 | **👍：** 58

Windows 11/Brave 用户反馈，桌面应用更新至 26.1023.6123.0 版本后，终端 CLI 的 `@Browser` 命令报"浏览器访问主机不可用"错误。该 Issue 获得89条评论和58个点赞，是本期日报中互动最高的报告。多位用户已确认存在相同问题，疑似最近一次更新导致 CLI 浏览器集成功能失效。**重要性：** 浏览器使用是核心功能之一，其在 CLI 中的失效直接影响无头自动化管道的运行。

### 2. Windows 提权沙箱缺少 Runner 别名 — #61769
**影响级别：** 高 | **评论数：** 47 | **👍：** 5

Windows 提权沙箱报告已就绪，但缺少安全执行所需的 runner 别名和托管账户。涉及版本 26.1111.21308 和 26.1111.2228.0。**重要性：** 沙箱执行是企业安全合规的关键环节；沙箱故障迫使用户转向不安全的代码执行环境。

### 3. 归档云端任务缺少删除选项 — #46182
**影响级别：** 中 | **评论数：** 45 | **👍：** 28

桌面应用的"已归档对话"页面展示云端任务，仅提供"取消归档"操作，缺少永久删除功能。用户无法清理过期的已归档会话。**重要性：** 28个点赞表明这是一项广受期待的功能改进；积压的"死"任务会逐渐降低工作区的整洁度。

### 4. 配额耗尽后发送按钮持续禁用 — #48369
**影响级别：** 高 | **评论数：** 26 | **👍：** 13

OpenAI 使用配额耗尽后，发送按钮全局禁用，即使配额恢复后仍保持禁用状态。影响 ChatGPT 和 Codex，版本涵盖 26.917.62051 和 26.924.20706。**重要性：** 这等同于将用户锁定在应用外，必须重启才能恢复——对付费订阅用户而言是严重的用户体验倒退。

### 5. Linux PipeWire 主音量衰减至零 — #58704
**影响级别：** 中 | **评论数：** 20 | **👍：** 5

Linux 桌面应用中，PipeWire 主音量在播放过程中衰减至零，而各通道音量保持正常。用户反馈该问题已持续数月未修复。**重要性：** 音频功能在语音处理中至关重要；此问题严重影响 Linux 用户的核心使用体验。

### 6. tmux 鼠标滚轮滚动提示词历史 — #36158 *(已关闭)*
**影响级别：** 中 | **评论数：** 18 | **👍：** 14

tmux 会话中鼠标滚轮滚动会导航提示词历史而非内容，标记为回归问题。此问题现已关闭，可能已在近期版本中修复。**重要性：** tmux 是开发者的标准工具；此问题降低了重度用户的终端体验。

### 7. 模型静默降级诈骗举报 — #69123
**影响级别：** 严重 | **评论数：** 17 | **👍：** 38

5倍配额订阅用户指控 Codex 在收费 5 倍配额费率的情况下，静默将 GPT-6.3-Astra 和 GPT-6.2-Astra 降级为劣质的 GPT-5.6-Luna。举报者将此描述为"明显的诱饵切换"。**重要性：** 38个点赞加上诈骗指控的严重性（可能涉及账单欺诈）使其成为 OpenAI 信任与安全团队的首要处理事项。

### 8. macOS 文件附件（PDF/DOCX/TXT）不可用 — #62667
**影响级别：** 中 | **评论数：** 14 | **👍：** 1

macOS 桌面应用中，附件的 PDF、DOCX 和 TXT 文件对助手不可访问，但同一文件在网页端正常工作。影响 macOS Tahoe 26.6.2。**重要性：** 文件附件是文档分析和代码审查的核心功能；平台间的功能一致性至关重要。

### 9. Windows Appshot 报 start_response_missing — #45234
**影响级别：** 中 | **评论数：** 11 | **👍：** 0

Windows 上 Appshot 失败并报 `start_response_missing`，既不截图也不捕获辅助功能文本。这破坏了依赖 Appshot 的自动化 UI 测试工作流。**重要性：** Appshot 对 Codex 的 computer-use 功能至关重要；其故障会阻塞自动化测试管道。

### 10. CLI /plugins 在大型目录时断开 TUI — #69145
**影响级别：** 中 | **评论数：** 5 | **👍：** 10

在守护进程支持的 CLI 会话中打开 `/plugins` 时，当远程目录超过 128 MiB 时会断开 TUI 连接。守护进程保持运行，但对话变为只读状态。**重要性：** 尽管评论数较少，但10个点赞表明这已是用户痛点。

---

## 重点 PR 进展

### 1. #69980 — 允许初始云端目录发现而不使资源密钥失效
防止资源密钥在初始云端目录填充期间失效。解决了 MCP 资源请求可能在首次启动时失败的竞态条件。

### 2. #69975 — 使用预处理图像尺寸进行压缩令牌估算
修复因图像令牌数过度估算导致的过早压缩问题。之前即使是小图像也按最大补丁数计算，导致不必要的上下文截断。

### 3. #69973 — 在显式插件刷新后重新加载 DiscoveryV2
确保显式刷新操作后缓存的插件清单失效，防止其他线程并发安装插件时出现数据不一致。

### 4. #69968 — 从保存的 rollout 重建损坏的线程历史索引
添加 SQLite 历史索引损坏时的恢复逻辑。损坏的头部曾阻止分页恢复，即使保存的 rollout 完好无损。

### 5. #69964 — 使用前瞻恢复 TUI 中的 Markdown 任务标记
通过查看子事件来定位 `pulldown-cmark` 可能遗漏的任务标记，改善 TUI 中 Markdown 任务列表的渲染。

### 6. #69961 — 在 TUI 中解释旧版守护进程的模型可见性
当本地守护进程版本过旧时，在模型选择器中显示服务器和 CLI 版本，在适用时引导用户前往 `/daemon` 更新。

### 7. #69937 — 向执行器发现添加可选的云端插件对账
解决远程执行器安装插件后对账超时，导致插件在多个项目中从缓存发现结果中被遗漏的场景。

### 8. #69936 — 让本地 TUI 聊天提及和读取已连接的云端任务
使本地聊天可以引用和读取云端任务，无需切换活跃的云端会话，改善跨上下文的工作流连续性。

### 9. #69926 — 让用户在 TUI 侧边栏浏览本地文件夹
添加侧边栏本地文件夹导航，文件夹优先于文件列出。支持回车打开子文件夹，退格键返回并恢复选择。

### 10. #69918 — 在刷新间保留 Statsig 环境层级
通过从用户选项传播环境层级，确保生产专属特性门控在 SDK 刷新后保持激活。

---

## 热点讨论

### 问答

1. **使用 Claude Code 和 Codex 构建可靠的自主工程团队 — #66591**
   讨论如何将 Claude Code 和 OpenAI Codex 整合为协作式多智能体软件工程团队，而非并行运行代理。**33条评论** —— 本期互动最高的讨论。

2. **多个 Codex 会话如何相互通信？ — #69040**
   用户请求类似 Claude Code 共享上下文的会话间通信功能。目前独立的 Codex 会话无法协调任务。**6条评论。**

3. **Codex Chrome 技能的 Chrome 配置文件选择 — #24258**
   拥有多个 Chrome 配置文件的用户反映 Chrome 技能随机选择配置文件，目前无法指定使用哪个配置文件。**4条评论。**

4. **长时间代理任务运行期间你做什么？ — #69050**
   关于长时间 Codex 运行期间开发者工作流的实践讨论——是持续监控还是切换上下文。**3条评论。**

### 展示分享

5. **FordyCrew — Slack 线程路由到独立本地 Codex 会话 — #69517**
   将 Slack 线程路由到独立本地 Codex 项目文件夹的 Mac 应用，实现多开发者协调工作流。

6. **TeachNRule — 通过 MCP 实现持久记忆和人工审批规则 — #69906**
   通过 MCP 提供持久项目记忆、规则执行和任务交接的系统，避免重复失败的尝试方案。

7. **Orca-Starter — 纯 Markdown SKILL.md 套装提升会话效率 — #69984**
   通过改善会话习惯减少配额浪费的技能套装——避免将2000行日志粘贴到短线程中，批量处理文件操作。

8. **Codex Git Graph — 桌面端侧面板中的只读 Git 可视化 — #69769**
   显示合并提交来源和暂存后编辑的侧面板集成，消除代码审查期间的上下文切换。

9. **Codex CLI 的持久登录 Chrome MCP — #69788**
   在 Codex 运行间保持认证状态的托管 Chrome MCP 服务器，支持检查已认证的预发环境。

10. **Agent Roundtable — Codex 多学科评审套件 — #69751**
    在 Codex 应用架构变更前收集专家意见并暴露分歧的框架。

### 创意提议

11. **桌面重连时显示最后响应事件 — #69868**
    请求在重连期间显示待处理响应状态，帮助用户决定是等待还是中止长时间运行的操作。

12. **共享 ChatGPT/Codex 配额扰乱小型企业工作流 — #69857**
    呼吁在 OpenAI 整合 ChatGPT 和 Codex 计费时使用独立配额池或公平过渡策略。

---

## 功能需求趋势

对 Issues 和 Discussions 的分析揭示以下主导功能方向：

| 主题 | 热度 | 证据 |
|-------|-----------|----------|
| **跨会话通信与协调** | 高 | #69040, #69517, #69809, #69649 |
| **持久记忆与项目上下文** | 高 | #69906, #69785, #69751 |
| **Windows 可靠性（浏览器、沙箱、光标）** | 很高 | #57641, #61769, #45234, #25200, #57714, #69354, #69321 |
| **配额管理与可见性** | 中 | #68056, #69857, #69736, #69900 |
| **文件附件与文档处理** | 中 | #62667, #46182 |
| **TUI/侧边栏导航改进** | 中 | #69926, #69769, #69868 |
| **Linux 平台功能对等** | 中 | #58704 |

---

## 开发者痛点

1. **Windows 平台稳定性** — 大多数高严重性问题都针对 Windows 11：浏览器访问故障、光标可见性问题、Appshot 损坏、沙箱配置错误和 Skydive 连接问题。Windows 上的企业用户和专业用户感到被忽视。

2. **浏览器访问回归** — CLI 浏览器集成在多个平台（Windows、macOS、Linux）上变得不可靠，严重影响依赖 `@Browser` 和 Chrome MCP 的无头自动化及 CI/CD 工作流。

3. **配额可见性与计费混乱** — 用户报告意外的配额耗尽、幽灵使用量（"84.9% 未知"）以及配额重置后发送按钮仍然禁用的问题。诈骗举报（#69123）凸显了围绕计费透明度的深度不信任。

4. **会话隔离与协作缺失** — 开发者希望 Codex 内的多智能体协调（会话间消息传递、共享任务上下文），但目前必须使用外部工具（Slack 路由、自定义中继）来实现这一目标。

5. **损坏恢复缺口** — 线程历史索引损坏和 rollout 迁移失败迫使用户丢失工作，尽管 PR #69968 和 #69927 解决了最近的案例。

6. **Linux 音频与桌面功能** — PipeWire 音量问题和 Linux 上缺失的云端浏览器控制为偏好开源环境的开发者带来摩擦。

---

*日报数据来源：[openai/codex](https://github.com/openai/codex) GitHub 仓库 —— 2026年12月22日。*
</think>


# OpenAI Codex 社区日报

## 2026年12月22日

---

## 今日要点

过去24小时内，Codex 团队密集发布了 Rust SDK alpha 系列版本（v0.180.0-alpha.14 到 alpha.20），预示着下一个 CLI 主要版本的到来。与此同时，社区仍在持续反映 Windows 特定问题——尤其是浏览器访问、沙箱和 computer-use 功能方面——而一则关于模型静默降级的诈骗举报引发了用户的广泛关注。在功能方面，多个高影响力的 PR 已合并，涵盖了 TUI 改进、云端目录发现和损坏恢复等议题。

---

## 版本发布

### Rust SDK Alpha 系列 — v0.180.0-alpha.14 至 v0.180.0-alpha.20

在24小时内连发六个 alpha 版本，显示出向 v0.180 稳定版冲刺的积极态势。虽然 alpha 预览版本的更新日志较为简略，但高频次的发布节奏表明内部正在推进重大重构或功能集成。暂无关联 PR 摘要。

| 版本 | 发布链接 |
|---------|---------|
| v0.180.0-alpha.20 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.20) |
| v0.180.0-alpha.19 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.19) |
| v0.180.0-alpha.18 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.18) |
| v0.180.0-alpha.16 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.16) |
| v0.180.0-alpha.15 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.15) |
| v0.180.0-alpha.14 | [查看发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.14) |

---

## 热点 Issue

### 1. 桌面更新后浏览器访问主机不可用 — #57641
**影响级别：** 严重 | **评论数：** 89 | **👍：** 58

Windows 11/Brave 用户反馈，桌面应用更新至 26.1023.6123.0 后，终端 CLI 的 `@Browser` 命令报"浏览器访问主机不可用"错误。该 Issue 获得89条评论和58个点赞，是本期日报中互动最高的报告。多位用户已确认存在相同问题，疑似最近一次更新导致 CLI 浏览器集成功能失效。**重要性：** 浏览器使用是核心功能之一，其在 CLI 中的失效直接影响无头自动化管道的运行。

### 2. Windows 提权沙箱缺少 Runner 别名 — #61769
**影响级别：** 高 | **评论数：** 47 | **👍：** 5

Windows 提权沙箱报告已就绪，但缺少安全执行所需的 runner 别名和托管账户。涉及版本 26.1111.21308 和 26.1111.2228.0。**重要性：** 沙箱执行是企业安全合规的关键环节；沙箱故障迫使用户转向不安全的代码执行环境。

### 3. 归档云端任务缺少删除选项 — #46182
**影响级别：** 中 | **评论数：** 45 | **👍：** 28

桌面应用的"已归档对话"页面展示云端任务，仅提供"取消归档"操作，缺少永久删除功能。用户无法清理过期的已归档会话。**重要性：** 28个点赞表明这是一项广受期待的功能改进；积压的"死"任务会逐渐降低工作区的整洁度。

### 4. 配额耗尽后发送按钮持续禁用 — #48369
**影响级别：** 高 | **评论数：** 26 | **👍：** 13

OpenAI 使用配额耗尽后，发送按钮全局禁用，即使配额恢复后仍保持禁用状态。影响 ChatGPT 和 Codex，版本涵盖 26.917.62051 和 26.924.20706。**重要性：** 这等同于将用户锁定在应用外，必须重启才能恢复——对付费订阅用户而言是严重的用户体验倒退。

### 5. Linux PipeWire 主音量衰减至零 — #58704
**影响级别：** 中 | **评论数：** 20 | **👍：** 5

Linux 桌面应用中，PipeWire 的主音量在播放期间衰减至零，而各通道音量保持 unity。用户反馈 PipeWire 的主增益在播放过程中崩溃。**重要性：** 音频功能在 Codex 的语音优先工作流中日益重要；此 bug 使 Linux 上的语音交互完全不可用。

### 6. tmux 鼠标滚轮滚动提示词历史 — #36158 *(已关闭)*
**影响级别：** 中 | **评论数：** 18 | **👍：** 14

一个回归问题：tmux 会话中鼠标滚轮滚动导航提示词历史而非文本内容。此问题现已关闭——可能已在近期版本中解决。**重要性：** tmux 是开发者的标准工具；此 bug 降低了重度用户的终端体验。

### 7. 静默模型降级诈骗举报 — #69123
**影响级别：** 严重 | **评论数：** 17 | **👍：** 38

一位 5x 配额订阅用户指控 Codex 在收取 5x 配额费率的情况下，静默将 GPT-6.3-Astra 和 GPT-6.2-Astra 降级为劣质的 GPT-5.6-Luna。举报者将此描述为"明显的诱饵切换"。**重要性：** 38个点赞加上诈骗指控的严重性（可能涉及账单欺诈）使其成为 OpenAI 信任与安全团队的首要处理事项。

### 8. macOS 文件附件（PDF/DOCX/TXT）不可用 — #62667
**影响级别：** 中 | **评论数：** 14 | **👍：** 1

macOS 桌面应用中，附件的 PDF、DOCX 和 TXT 文件对助手不可访问，但同一文件在网页端正常工作。影响 macOS Tahoe 26.6.2。**重要性：** 文件附件是文档分析和代码审查的核心功能；平台间的功能一致性至关重要。

### 9. Windows Appshot 报 start_response_missing — #45234
**影响级别：** 中 | **评论数：** 11 | **👍：** 0

Windows 上 Appshot 失败并报 `start_response_missing`，既不截图也不捕获辅助功能文本。这破坏了依赖 Appshot 的自动化 UI 测试工作流。**重要性：** Appshot 对 Codex 的 computer-use 功能至关重要；其故障会阻塞自动化测试管道。

### 10. CLI /plugins 在大型目录时断开 TUI — #69145
**影响级别：** 中 | **评论数：** 5 | **👍：** 10

在守护进程支持的 CLI 会话中打开 `/plugins` 时，当远程目录超过 128 MiB 时会断开 TUI 连接。守护进程保持运行，但对话变为只读状态。**重要性：** 尽管评论数较少，但10个点赞表明这已是用户痛点。

---

## 重点 PR 进展

### 1. [#69980 — 允许初始云端目录发现而不使资源密钥失效](https://github.com/openai/codex/pull/69980)
防止资源密钥在初始云端目录填充期间失效。解决了 MCP 资源请求可能在首次启动时失败的竞态条件。

### 2. [#69975 — 使用预处理图像尺寸进行压缩令牌估算](https://github.com/openai/codex/pull/69975)
修复因图像令牌数过度估算导致的过早压缩问题。之前即使是小图像也按最大补丁数计算，导致不必要的上下文截断。

### 3. [#69973 — 在显式插件刷新后重新加载 DiscoveryV2](https://github.com/openai/codex/pull/69973)
确保显式刷新操作后缓存的插件清单失效，防止其他线程并发安装插件时出现数据不一致。

### 4. [#69968 — 从保存的 rollout 重建损坏的线程历史索引](https://github.com/openai/codex/pull/69968)
添加 SQLite 历史索引损坏时的恢复逻辑。损坏的头部曾阻止分页恢复，即使保存的 rollout 完好无损。

### 5. [#69964 — 使用前瞻恢复 TUI 中的 Markdown 任务标记](https://github.com/openai/codex/pull/69964)
通过查看子事件来定位 `pulldown-cmark` 可能遗漏的任务标记，改善 TUI 中 Markdown 任务列表的渲染。

### 6. [#69961 — 在 TUI 中解释旧版守护进程的模型可见性](https://github.com/openai/codex/pull/69961)
当本地守护进程版本过旧时，在模型选择器中显示服务器和 CLI 版本，在适用时引导用户前往 `/daemon` 更新。

### 7. [#69937 — 向执行器发现添加可选的云端插件对账](https://github.com/openai/codex/pull/69937)
解决远程执行器安装插件后对账超时，导致插件在多个项目中从缓存发现结果中被遗漏的场景。

### 8. [#69936 — 让本地 TUI 聊天提及和读取已连接的云端任务](https://github.com/openai/codex/pull/69936)
使本地聊天可以引用和读取云端任务，无需切换活跃的云端会话，改善跨上下文的工作流连续性。

### 9. [#69926 — 让用户在 TUI 侧边栏浏览本地文件夹](https://github.com/openai/codex/pull/69926)
添加侧边栏本地文件夹导航，文件夹优先于文件列出。支持回车打开子文件夹，退格键返回并恢复选择。

### 10. [#69918 — 在刷新间保留 Statsig 环境层级](https://github.com/openai/codex/pull/69918)
通过从用户选项传播环境层级，确保生产专属特性门控在 SDK 刷新后保持激活。

---

## 热点讨论

### 问答

1. [**使用 Claude Code 和 Codex 构建可靠的自主工程团队 — #66591**](https://github.com/openai/codex/discussions/66591)
   一个关于将 Claude Code 和 OpenAI Codex 整合为协作式多智能体软件工程团队的综合性讨论。作者希望避免并行运行代理，而是实现真正的协作工作流。**33条评论** —— 本期互动最高的讨论。

2. [**多个 Codex 会话如何相互通信？ — #69040**](https://github.com/openai/codex/discussions/69040)
   用户请求类似 Claude Code 共享上下文的会话间通信功能。目前独立的 Codex 会话无法协调任务。**6条评论。**

3. [**Codex Chrome 技能的 Chrome 配置文件选择 — #24258**](https://github.com/openai/codex/discussions/24258)
   拥有多个 Chrome 配置文件的用户反映 Chrome 技能随机选择配置文件，目前无法指定使用哪个配置文件。**4条评论。**

4. [**长时间代理任务运行期间你做什么？ — #69050**](https://github.com/openai/codex/discussions/69050)
   关于长时间 Codex 运行期间开发者工作流的实践讨论——是持续监控还是切换上下文。**3条评论。**

### 展示分享

5. [**FordyCrew — Slack 线程路由到独立本地 Codex 会话 — #69517**](https://github.com/openai/codex/discussions/69517)
   将 Slack 线程路由到独立本地 Codex 项目文件夹的 Mac 应用，实现多开发者协调工作流。

6. [**TeachNRule — 通过 MCP 实现持久记忆和人工审批规则 — #69906**](https://github.com/openai/codex/discussions/69906)
   通过 MCP 提供持久项目记忆、规则执行和任务交接的系统，避免重复失败的尝试方案。

7. [**Orca-Starter — 纯 Markdown SKILL.md 套装提升会话效率 — #69984**](https://github.com/openai/codex/discussions/69984)
   通过改善会话习惯减少配额浪费的技能套装——避免将2000行日志粘贴到短线程中，批量处理文件操作。

8. [**Codex Git Graph — 桌面端侧面板中的只读 Git 可视化 — #69769**](https://github.com/openai/codex/discussions/69769)
   显示合并提交来源和暂存后编辑的侧面板集成，消除代码审查期间的上下文切换。

9. [**Codex CLI 的持久登录 Chrome MCP — #69788**](https://github.com/openai/codex/discussions/69788)
   在 Codex 运行间保持认证状态的托管 Chrome MCP 服务器，支持检查已认证的预发环境。

10. [**Agent Roundtable — Codex 多学科评审套件 — #69751**](https://github.com/openai/codex/discussions/69751)
    在 Codex 应用架构变更前收集专家意见并暴露分歧的框架。

### 创意提议

11. [**桌面重连时显示最后响应事件 — #69868**](https://github.com/openai/codex/discussions/69868)
    请求在重连期间显示待处理响应状态，帮助用户决定是等待还是中止长时间运行的操作。

12. [**共享 ChatGPT/Codex 配额扰乱小型企业工作流 — #69857**](https://github.com/openai/codex/discussions/69857)
    呼吁在 OpenAI 整合 ChatGPT 和 Codex 计费时使用独立配额池或公平过渡策略。

---

## 功能需求趋势

对 Issues 和 Discussions 的分析揭示以下主导功能方向：

| 主题 | 热度 | 证据 |
|-------|-----------|----------|
| **跨会话通信与协调** | 高 | #69040, #69517, #69809, #69649 |
| **持久记忆与项目上下文** | 高 | #69906, #69785, #69751 |
| **Windows 可靠性（浏览器、沙箱、光标）** | 很高 | #57641, #61769, #45234, #25200, #57714, #69354, #69321 |
| **配额管理与可见性** | 中 | #68056, #69857, #69736, #69900 |
| **文件附件与文档处理** | 中 | #62667, #46182 |
| **TUI/侧边栏导航改进** | 中 | #69926, #69769, #69868 |
| **Linux 平台功能对等** | 中 | #58704 |

---

## 开发者痛点

1. **Windows 平台稳定性** — 大多数高严重性问题都针对 Windows 11：浏览器访问故障、光标可见性问题、Appshot 损坏、沙箱配置错误和 Skydive 连接问题。Windows 上的企业用户和专业用户感到被忽视。

2. **浏览器访问回归** — CLI 浏览器集成在多个平台（Windows、macOS、Linux）上变得不可靠，严重影响依赖 `@Browser` 和 Chrome MCP 的无头自动化及 CI/CD 工作流。

3. **配额可见性与计费混乱** — 用户报告意外的配额耗尽、幽灵使用量（"84.9% 未知"）以及配额重置后发送按钮仍然禁用的问题。诈骗举报（#69123）凸显了围绕计费透明度的深度不信任。

4. **会话隔离与协作缺失** — 开发者希望 Codex 内的多智能体协调（会话间消息传递、共享任务上下文），但目前必须使用外部工具（Slack 路由、自定义中继）来实现这一目标。

5. **损坏恢复缺口** — 线程历史索引损坏和 rollout 迁移失败迫使用户丢失工作，尽管 PR #69968 和 #69927 解决了最近的案例。

6. **Linux 音频与桌面功能** — PipeWire 音量问题和 Linux 上缺失的云端浏览器控制为偏好开源环境的开发者带来摩擦。

---

*日报数据来源：[openai/codex](https://github.com/openai/codex) GitHub 仓库 —— 2026年12月22日。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the entire digest while:
1. Preserving the Markdown structure exactly
2. Keeping URLs, links, code, numbers, dates as-is
3. Not translating project names, repository slugs, usernames, version tags, file paths, API/config identifiers
4. Using natural technical Chinese
5. Outputting ONLY the translation with no preamble or explanation

Let me translate section by section:

Title and header:
"Gemini CLI Community Digest" - 保持英文或翻译为"Gemini CLI 社区日报"
"Date" - 日期
"Repository" - 仓库

Section 1 "Today's Highlights":
- "The community is actively addressing two critical P1 security issues..." - 社区正在积极处理两个关键的 P1 安全问题...
- "shell sandbox denial bug" - shell 沙箱拒绝漏洞
- "null checking" - 空值检查
- "GIT_* environment variable stripping" - 清除 GIT_* 环境变量
- "config injection" - 配置注入
- "subagent recovery semantics" - 子代理恢复语义
- "termination reasons" - 终止原因
- "MAX_TURNS and TIMEOUT" - 保持英文
- "masking them as GOAL" - 将其掩盖为 GOAL
- "long-standing user confusion" - 长期困扰用户的问题

Section 2 "Relevements":
- No new releases in last 24h - 过去24小时无新版本发布

Section 3 "Hot Issues":
- Table headers: Issue, Priority, Comments, Why It Matters
- Translate descriptions naturally

Section 4 "Key PR Progress":
- Table headers: PR, Size, Priority, Summary
- Translate descriptions naturally

Section 5 "Hot Discussions":
- Keep as-is

Section 6 "Feature Request Trends":


- Translate the introduction and all numbered items while maintaining technical accuracy
- Terms like "AST-Aware Codebase Tools", "subagent", "token bloat" should be kept as-is or minimally adapted for clarity in Chinese

Section 7 "Developer Pain Points":
- Table headers: Pain Point, Frequency, Impact
- Translate descriptions naturally

End marker: "End of Digest" - "日报完"

Now I'll output the full translation.
</think>


# Gemini CLI 社区日报

**日期：** 2025年12月22日
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. 今日要闻

社区正在积极处理两个关键的 P1 安全问题：一个是因空值检查逻辑错误导致的 shell 沙箱误拒绝漏洞 (#30996)，另一个是通过清除 GIT_* 环境变量来防止配置注入攻击 (#30991)。与此同时，子代理恢复语义正在得到完善——现在将正确保留 MAX_TURNS、TIMEOUT 等终止原因，而非将其掩盖为 GOAL (#30994)，这直接解决了用户长期对代理完成状态的困惑问题。

## 2. 版本发布

过去 24 小时内无新版本发布。

---

## 3. 热门 Issue

| # | Issue | 优先级 | 评论数 | 重要性说明 |
|---|-------|----------|----------|----------------|
| **#22323** | [子代理在 MAX_TURNS 后恢复被报告为 GOAL 成功](https://github.com/google-gemini/gemini-cli/issues/22323) | P1 | 14 | 代理静默隐藏中断失败——用户在达到轮次限制时丢失部分工作却不知情。社区强烈要求明确的失败状态。 |
| **#30092** | [unassign-inactive-assignees 无法检测关联的 PR](https://github.com/google-gemini/gemini-cli/issues/30092) | Triage | 10 | 7 天后错误地取消活跃贡献者的 assignee 资格，即使他们有开放的 PR，严重影响协作流程。 |
| **#19873** | [通过 bash 亲和性实现零依赖 OS 级沙箱](https://github.com/google-gemini/gemini-cli/issues/19873) | P2 | 9 | 提出利用 Gemini 3 原生 POSIX 工具能力实现安全 shell 执行，无需外部沙箱依赖。 |
| **#22232** | [浏览器代理自动会话接管和锁恢复](https://github.com/google-gemini/gemini-cli/issues/22232) | P3 | 8 | 孤儿进程导致持久化浏览器会话完全失败；用户希望自动恢复锁而非快速失败。 |
| **#22745** | [AST 感知的文件读取、搜索和映射调查](https://github.com/google-gemini/gemini-cli/issues/22745) | P2 | 7 | 追踪 AST 感知工具是否能减少 token 膨胀并实现精准代码导航——可能显著提升代理效率。 |
| **#21968** | [Gemini 未充分利用 skills 和子代理](https://github.com/google-gemini/gemini-cli/issues/21968) | P2 | 7 | 用户反映代理即使在任务直接相关时也忽略可用的自定义 skills——这削弱了 skill 基础设施的价值。 |
| **#30916** | [文件夹信任对话框遗漏符号链接的工作区 skills](https://github.com/google-gemini/gemini-cli/issues/30916) | Triage | 6 | 信任 UI 不一致：符号链接的 skills 未出现在对话框中，但在信任后仍会加载，造成困惑。 |
| **#21983** | [浏览器子代理在 Wayland 上失败](https://github.com/google-gemini/gemini-cli/issues/21983) | P1 | 5 | Linux Wayland 用户完全无法使用浏览器自动化——这是一个主流桌面环境的兼容性缺口。 |
| **#23571** | [模型在随机位置创建临时脚本](https://github.com/google-gemini/gemini-cli/issues/23571) | P2 | 4 | 限制 shell 访问后代理在工作区散落临时脚本，为提交时带来清理负担。 |
| **#22672** | [代理应阻止破坏性行为](https://github.com/google-gemini/gemini-cli/issues/22672) | P2 | 4 | 代理有时使用 git reset --force 等破坏性命令，而存在更安全的替代方案——存在数据风险。 |

---

## 4. 关键 PR 进展

| # | PR | 规模 | 优先级 | 概述 |
|---|-----|------|----------|---------|
| **#30996** | [Shell 启发式沙箱拒绝空值检查修复](https://github.com/google-gemini/gemini-cli/pull/30996) | M | P1/安全 | **关键修复：** `exitCode !== undefined` 对 `null` 的错误求值导致正在运行的后台进程被误判为失败并拒绝执行。改为 `exitCode !== null`。 |
| **#30991** | [清除影响执行的 GIT_* 环境变量](https://github.com/google-gemini/gemini-cli/pull/30991) | L | P1/安全 | 防止工作区 `.env` 文件向 git 操作注入 GIT_* 或 SSH_ASKPASS 变量——阻断配置注入攻击。 |
| **#30994** | [子代理恢复后保留中断的 terminate_reason](https://github.com/google-gemini/gemini-cli/pull/30994) | M | P1 | 修复 issue #22323：子代理恢复现在保留 MAX_TURNS/TIMEOUT/ERROR 终止原因，而非覆盖为 GOAL，并在零轮执行时跳过缓冲轮次。 |
| **#30995** | [加强 E2E 工作流上下文验证和 fork 门控](https://github.com/google-gemini/gemini-cli/pull/30995) | L | P1 | 加强 CI 工作流抵御外部 fork 攻击，为链式 E2E 测试添加确定性 artifact 解析。 |
| **#30934** | [将函数声明上限设为 128](https://github.com/google-gemini/gemini-cli/pull/30934) | L | P2 | 强制执行 Gemini API 每请求 128 个函数声明的硬限制——防止工具超过阈值时触发 HTTP 400 错误。 |
| **#30819** | [ACP approvalMode 跨会话持久化和恢复](https://github.com/google-gemini/gemini-cli/pull/30819) | M | — | ACP 会话不再在适配器重启后静默降级为"plan"模式后又恢复为"yolo"——提升安全 UX。 |
| **#30839** | [在 write_file 结果中记录写入的行结束符](https://github.com/google-gemini/gemini-cli/pull/30839) | S | — | 修复 CRLF 文件上的 `/rewind` 失败问题，通过追踪实际使用的行结束符实现正确的智能回退。 |
| **#30833** | [为 shell 工具命令保留 login-shell wrapper](https://github.com/google-gemini/gemini-cli/pull/30833) | M | — | nvm/rbenv/pyenv/Homebrew 的 PATH 设置现在可用于 shell 工具，解决了嵌套 login shell 执行问题。 |
| **#30978** | [esbuild 前清空 bundle/](https://github.com/google-gemini/gemini-cli/pull/30978) | XS | — | 发布的 0.74.1 包含了 54 个不可达 chunk（70.4 MB）；此修复防止未来的膨胀和发布失败。 |
| **#27400** | [在设置中添加 allowCommandSubstitution 开关](https://github.com/google-gemini/gemini-cli/pull/27400) | S | P3 | 当前硬编码的阻塞导致模型生成含替换的命令被拒时浪费轮次。 |

---

## 5. 热门讨论

*本期无讨论数据。*

---

## 6. 功能需求趋势

基于 Issue 分析，社区最迫切的需求集中在以下领域：

1. **子代理智能与自主性** — 代理应在上下文相关时主动调用 skills 和子代理，而非仅在明确指示时才这样做 (#21968)。相关需求包括可后台运行的子代理 (#22741)、子代理评估策略 (#22601) 以及通过 `/chat share` 实现的轨迹可见性 (#22598)。

2. **AST 感知的代码库工具** — 多个 epic (#22745, #22746, #22747) 正在探索用 AST 导航替代模糊文本搜索，以实现精准代码读取、减少 token 膨胀（当前基线约 36.6k tokens/轮）。

3. **健壮的会话与状态管理** — 用基于文件的持久化任务追踪替代上下文内 todo (#18836)、按目录的工作区策略 (#18397) 以及跨会话状态保持是反复出现的主题。

4. **增强的安全与沙箱** — 零依赖 OS 级沙箱 (#19873)、阻止破坏性命令 (#22672) 以及全面的环境变量清除代表安全加固优先级。

5. **浏览器代理弹性** — 锁定的自动会话接管 (#22232)、Wayland 兼容性 (#21983) 以及持久化浏览器会话的改进错误恢复。

---

## 7. 开发者痛点

| 痛点 | 频率 | 影响 |
|------------|-----------|--------|
| **子代理终止状态混淆** | 高（14 条评论，P1） | 用户无法区分真正的目标完成和中断失败 |
| **工具数量上限（128）** | 中（ P2 issue） | 大型插件/工具集导致 API 400 错误 |
| **行结束符处理** | 中（PR #30839） | Windows CRLF 文件上的 `/rewind` 静默失败 |
| **Shell 沙箱误报** | 严重（P1 安全 PR） | 活跃进程被误拒绝执行 |
| **交互式提示符卡住** | 中（ P2 issue） | 代理在交互式 CLI 提示符（如 `npm create vite`）处冻结 |
| **工作区设置未恢复** | 中（PR #30817） | 从工作区外加载的 ACP 会话忽略本地 `.gemini/settings.json` |
| **符号链接 skills 无法发现** | 低（6 条评论） | 符号链接 skill 目录的信任对话框 UI 不一致 |

---

**日报完**

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all headings, body text, and list content
2. Keep all markdown structure (tables, lists, headings, etc.)
3. Keep URLs, code references, version numbers, issue numbers, etc. as-is
4. Use natural technical Chinese - not literal word-for-word translation
5. Output ONLY the translation, no preamble or explanation

Let me go through section by section and translate while maintaining the structure and making it read naturally in Chinese.

Key terms to translate:
- "Community Digest" → 社区动态
- "Releases" → 版本更新
- "Hot Issues" → 热门议题
- "Hot Discussions" → 热门讨论
- "Feature Request Trends" → 功能需求趋势
- "Developer Pain Points" → 开发者痛点
- "Today's Highlights" → 今日要点
- "Key PR Progress" → 重要 PR 进展
- "Status" → 状态
- "Summary" → 概要/摘要
- "Why It Matters" → 重要性
- "Community Reaction" → 社区反馈

Let me translate the entire document now.
</think>


# GitHub Copilot CLI 社区动态
**日期：** 2026-12-22
**仓库：** github.com/github/copilot-cli

---

## 1. 今日要点

Copilot CLI 团队在 **24 小时内连发三个快速补丁版本**（v1.0.130-1/2/3），最值得关注的更新是 **新增了对 Claude Opus 5.6 和 Claude Sonnet 5.6 的原生支持**。社区持续反馈 1.0.128 版本引入的插件技能加载回归问题，多个围绕 MCP 服务器行为、会话恢复和权限模型的高影响议题也在持续发酵。近期版本还出现了 macOS Intel x64 平台的关键 SIGSEGV 崩溃问题。

---

## 2. 版本更新

| 版本 | 概要 |
|---------|---------|
| **v1.0.130-3** | 问题修复与变更 |
| **v1.0.130-2** | **新增：** 支持 Claude Opus 5.6 和 Claude Sonnet 5.6<br>**改进：** Assisted Permissions 现可更快速地批准常规操作，减少弹窗提示；即使无法显示 shell 启动脚本内容，也会审查脚本内容 |
| **v1.0.130-1** | 问题修复与变更 |

---

## 3. 热门议题

| # | 标题 | 状态 | 重要性 | 社区反馈 |
|---|-------|--------|----------------|-------------------|
| **#4438** | disable-model-invocation: true 导致技能无法访问 | 🟢 OPEN | 带有此 frontmatter 标志的项目技能对模型的 `skill()` 工具不可见，与"仅手动调用"的预期行为相悖。破坏了技能的可发现性预期。 | **18 条评论, 23 👍** |
| **#5774** | 1.0.128 版本回归：使用 VS Code 文档化 frontmatter 字段的插件技能加载失败 | ✅ CLOSED | 插件打包的技能在使用标准 VS Code 字段（如 `user-invocable` 和 `argument-hint`）时因"不支持的字段"错误而无法加载。直接影响插件生态。 | **6 条评论, 9 👍** |
| **#2901** | 首次工具调用时延迟加载 MCP 服务器 | 🟢 OPEN | 所有 MCP 服务器在 CLI 启动时即建立连接，即使未使用也会产生延迟。延迟加载将显著改善拥有多个 MCP 集成的用户的启动时间。 | **4 条评论, 19 👍** |
| **#508** | 支持 Git Bash | 🟢 OPEN | Windows 用户无法在 Git Bash 中使用 Copilot CLI，被迫使用 PowerShell。限制了偏好类 Unix shell 的开发者的使用意愿。 | **5 条评论, 9 👍** |
| **#5827** | macOS Intel x64：1.0.129+ 版本的原生二进制文件 SIGSEGV 崩溃 | 🟢 OPEN | Intel Mac（macOS 15.1.1）上的严重回归问题导致段错误。1.0.126 版本正常运行，表明近期原生二进制存在问题。 | **0 条评论, 0 👍**（新，高严重性） |
| **#5799** | 恢复聊天后保留之前的 MCP 身份 | 🟢 OPEN | 切换 Microsoft Entra 账户后，恢复的会话仍发送与旧身份关联的 MCP 请求。在多租户场景中存在数据泄露风险。 | **3 条评论, 0 👍** |
| **#5794** | 沙箱 CA 证书包中 credential-proxy CA 出现两次 | 🟢 OPEN | 在使用 OS 信任的 credential proxy CA 的 macOS 上，`git` 和 `curl` 因"哈希表中已存在证书"错误而失败。破坏了沙箱 shell 中的认证流程。 | **1 条评论, 1 👍** |
| **#5806** | MCP Entra 登录忽略声明的授权服务器 | 🟢 OPEN | CLI 的 OneAuth "Entra 快速路径"忽略 RFC 9728 受保护资源元数据，始终从默认端点获取令牌。在使用租户特定服务器时导致认证失败。 | **1 条评论, 0 👍** |
| **#5830** | 通过 MCP 调用技能的权限问题 | 🟢 OPEN | MCP 来源的技能需要 3 次批准才能执行 MCP 工具只需 1 次批准即可完成的操作。造成不一致且繁琐的权限体验。 | **0 条评论, 0 👍**（新） |
| **#5829** | 恢复 BYOK 会话时 --reasoning-effort 被重置为 medium | 🟢 OPEN | 恢复使用 `providers.json` 中定义的自定义提供商的会话时，`--reasoning-effort` 标志被静默丢弃。破坏了高级用户的工作流一致性。 | **0 条评论, 0 👍**（新） |

---

## 4. 重要 PR 进展

| # | 标题 | 状态 | 概要 |
|---|-------|--------|---------|
| **#4770** | 记录 WebSocket 响应 opt-out 机制 | 🟢 OPEN | 新增文档说明 WebSocket 传输失败时的现有逃生舱（网络阻塞、"400 input item ID" 错误）。提高备用方案的可发现性。 |

---

## 5. 热门讨论

*本周期无讨论数据。*

---

## 6. 功能需求趋势

通过对开放议题的分析，揭示出以下主导性功能方向：

| 主题 | 频率 | 示例 |
|-------|-----------|----------|
| **MCP 服务器改进** | 高 | 延迟加载（#2901）、认证处理（#5799、#5806）、托管服务器策略（#5834） |
| **插件/扩展生态** | 高 | 插件技能加载回归（#5774）、语义化版本选择（#5826）、扩展主机挂起（#5520） |
| **会话管理** | 中 | 会话恢复 bug（#5829、#5799）、设备身份暴露（#5825）、远程会话共享（#5833） |
| **权限与信任模型** | 中 | 技能/MCP 权限不一致（#5830）、辅助权限调优（#5806）、沙箱 CA 问题（#5794） |
| **跨平台 Shell 支持** | 低 | Git Bash 支持（#508）、语音转写语言配置（#5226） |
| **后台任务处理** | 低 | 通知延迟（#5823）、子代理工具可用性（#5822） |

---

## 7. 开发者痛点

1. **插件技能加载回归** — 1.0.128 版本引入了 SKILL.md frontmatter 验证的破坏性变更，导致插件作者无法正常打包技能。这是一个重要的生态问题。

2. **macOS Intel x64 崩溃** — 近期版本在 Intel Mac 上导致 SIGSEGV；用户必须降级到 1.0.126。表明对旧架构的回归测试不足。

3. **MCP 服务器启动性能** — 所有已配置的 MCP 服务器在 CLI 启动时即建立连接，造成不必要的延迟。拥有多个企业集成（ADO、GitHub、Work IQ）的用户受影响尤为明显。

4. **技能可发现性与调用控制的矛盾** — `disable-model-invocation: true` 标志本意是让技能仅支持手动调用，但实际上却使其完全不可访问。项目级技能管理的用户体验令人困惑。

5. **BYOK 会话恢复** — 自定义模型提供者在恢复会话时会丢失推理强度设置，迫使开发者每次恢复会话时都需要手动重新配置。

6. **权限模型不一致** — MCP 工具和技能的信任模型不同，执行等效操作需要 3 倍的批准次数。安全用户体验碎片化。

7. **跨账户会话身份问题** — 切换账户后恢复的会话仍保留陈旧的认证身份，在多租户企业环境中存在潜在数据泄露风险。

---

*本期动态结束。下一更新：2026-12-23*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules provided.

I need to:
1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code, numbers, dates verbatim
4. Keep project names, slugs, version tags, file paths as-is
5. Use natural technical Chinese register

Let me translate section by section:

Title:
OpenCode Community Digest — 2026-12-22

Section 1: Today's Highlights
- "Highlights" could be "今日要点" or "今日亮点"
- "milestone" = 里程碑
- "preview" = 预览版
- "landed" = 已合并
- "exceptionally productive" = 成果斐然
- "prolific" = 大量
- "ground with" = 深陷

Section 2: Releases
- "release" = 发布
- "preview" = 预览版
- "mirrors" = 复刻
- "validated" = 已验证
- "compiled identically" = 编译方式相同

Section 3: Hot Issues
- "Tracking issue" = 追踪 issue
- "usage exceeded" = 用量超限
- "resets that never trigger" = 重置不触发
- "subscription prompts" = 订阅提示
- "widespread frustration" = 普遍不满
- "community pain point" = 社区痛点
- "stale" = 未刷新/陈旧
- "sessionID" = sessionID
- "conversation continuation" = 对话续接
- "multi-turn" = 多轮
- "process proliferation" = 进程激增
- "resource leak" = 资源泄漏
- "deployments" = 部署环境

For security and safety concerns, I need to distinguish between "credential exposure" (凭证泄露), "shell quote mangling" (引号转义损坏), and "drive root" (驱动器根目录). The "break/breaking" regression for variant configs should be translated as "破坏性变更" or "回归问题".

On Windows specifically, users face real data loss risks with "data-loss risk" (数据丢失风险). The "Stale file state in desktop" issue means the desktop isn't reflecting agent edits properly. For the subagent sessionID being broken, "non-functional" translates to "无法正常工作" or simply "失效".

For performance issues, "keystroke" (按键) and "terminal" (终端) are the key terms. The MCP subprocess problem involves cached locations multiplying processes and consuming memory and CPU on servers, which I can express as "缓存位置导致 MCP 进程成倍增长，消耗服务器内存和 CPU" or "缓存的 location 数量越多，MCP 子进程就越多，造成内存和 CPU 资源浪费".

The Rust guardrail checks add measurable latency even before recent optimizations, so I should clarify "在最近的批处理优化之前，Rust guardrail 检查已经增加了可感知的延迟" to emphasize this is a pre-existing issue. For the credential exposure concern via REST endpoints that should mask them, I'm noting the security problem where resolved secrets are returned by REST endpoints that should be masking them.

The 2.6 regression breaks existing configs and causes errors at provider endpoints. The `--session` flag doesn't restore history, causing developers to lose context when resuming. A race condition between WAL checkpoint and write timeout means recent visits vanish from browser history. Network errors can corrupt the provider catalog cache when models.dev catalog gets replaced with an empty list.

Section 4 covers performance work, security hardening, dependency updates, UI simplification, and cache improvements. The next section looks at user demand for UI/UX enhancements like message timestamps in session transcripts and cursor customization options for text fields. There's also demand for a model default reasoning effort option to avoid JSON configuration. Rune plugin keyed containers need scroll offset control, Linux requires PRIMARY selection support for middle-click paste, and the Edit project feature from the Home row now navigates to the correct project page. The permission system needs deny rules to carry messages back to the model, and shell permission scanning requires improvements for Windows quoting.

Provider configurations should support variant config shapes for backward compatibility with v1 options objects, AWS region fields need proper handling in OpenAI-compatible Bedrock requests, and connection settings should be kept separate from chat options. Critical reliability issues center on the free tier never resetting—the highest impact problem—and Windows shell safety concerns.

Shell quote mangling creates real data loss risk for Windows developers, the desktop environment doesn't reflect agent edits, and subagent session IDs are broken, blocking advanced multi-agent workflows. Performance problems include `/proc` reads on every keystroke adding 10ms latency on Linux terminals, MCP subprocess proliferation from cached locations consuming memory and CPU on server deployments, and guardrail overhead that added latency even before recent optimizations.

Security concerns involve credential exposure through REST endpoints that should be masking sensitive data, and a 2.6 regression that breaks existing provider configurations with 400 errors. Development friction comes from the `--session` flag failing to restore history, a race condition between WAL checkpoints and write timeouts causing recent visits to vanish, and network errors potentially corrupting the provider catalog cache.
</think>


# OpenCode 社区日报 — 2026-12-22

## 1. 今日要点

OpenCode 项目迎来重要里程碑，**opencode-native 0.1.0-preview.7** 正式发布——这是首个基于 Rust 构建的终端客户端，现已在 Linux x64 平台通过验证，macOS、Windows 和 Linux ARM64 的构建版本正在编译中。桌面端团队同样成果斐然，一口气合并了 15+ 条性能和缺陷修复 PR，涉及内存效率、UI 响应速度和启动延迟优化。社区方面，免费套餐的 UX 问题持续发酵，追踪 issue 已累计超过 500 条评论，用户纷纷反映重置失败、订阅提示无法消除。

---

## 2. 发布版本

| 版本 | 包名 | 概要 |
|---------|---------|---------|
| **0.1.0-preview.7** | `opencode-native` | Rust 终端客户端首个公开预览版。复刻 TUI 体验，与同一服务端二进制通信。目前在 Linux x64 平台已验证可用；macOS、Windows 和 ARM64 的构建方式相同，正在验证中。 |

> 🔗 https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7

---

## 3. 热门 Issue

| # | Issue | 概要 | 影响范围 | 💬 |
|---|-------|---------|----------------|-----|
| **#59387** | **免费套餐重置失败** | 追踪所有免费套餐问题：用量超限提示、重置不触发、订阅弹窗。 | 影响最广泛的用户群体；501 条评论表明用户普遍不满。这是当前社区第一痛点。 | [🔗](https://github.com/anomalyco/opencode/issues/59387) |
| **#52941** | **桌面端文件树/预览窗格内容陈旧** | Agent 修改文件后，审查窗格的文件树不刷新，已打开的预览标签页显示旧内容。 | 桌面端用户进行编码会话时的核心体验可靠性问题。 | [🔗](https://github.com/anomalyco/opencode/issues/52941) |
| **#59293** | **Subagent sessionID 续接始终失败** | `subagent` 工具的 `sessionID` 参数被忽略，总是收到 `"ses"`，导致对话无法续接。 | 破坏多轮 subagent 工作流，这是高级用法的关键能力。 | [🔗](https://github.com/anomalyco/opencode/issues/59293) |
| **#37844** | **MCP 子进程因缓存 location 而激增** | 单个 V2 托管服务在每个缓存的 Location 下都会生成一套完整的 MCP 子进程，导致进程数量膨胀。 | 影响长期运行的服务端会话，造成性能和资源泄漏。 | [🔗](https://github.com/anomalyco/opencode/issues/37844) |
| **#53465** | **API 端点暴露已解析的凭证** | `/api/model`、`/api/config` 和 `/api/provider/{id}` 返回的是环境变量替换后的明文密钥（如 `{env:ACME_API_KEY}` 被解析为真实密钥）。 | 安全问题：API 响应可能泄露本应仅限环境变量的凭证。 | [🔗](https://github.com/anomalyco/opencode/issues/53465) |
| **#66771** | **Windows Shell 引号转义损坏导致删除驱动器根目录** | 模型生成的 `cmd /c "rmdir /s /q \"$p\""` 经过 PowerShell 解析后，执行结果变成了递归删除驱动器。 | Windows 平台上的关键安全问题；体现了危险的 Shell 转义失败。 | [🔗](https://github.com/anomalyco/opencode/issues/66771) |
| **#74880** | **Variant `options` 对象被字面量发送至请求中（2.6 回归）** | 模型 Variant 配置中的 `{"options": {...}}` 不再被解包；对象作为顶层请求字段发送，导致 400 "Unsupported parameter: options" 错误。 | 对提供商集成的破坏性变更；影响所有使用 v1 格式配置的场景。 | [🔗](https://github.com/anomalyco/opencode/issues/74880) |
| **#74840** | **opencode-pty 每次按键都读取 /proc** | 在 Linux 上，每次按键都会触发不必要的 `/proc` 查找，增加约 10ms 延迟，且随进程数量线性增长。 | 性能回归，在进程较多的系统上会降低终端交互体验。 | [🔗](https://github.com/anomalyco/opencode/issues/74840) |
| **#74864** | **含编码换行符的 HTTPS 链接被误判为本地路径** | 包含 `%0A`（URL 编码换行）的链接触发了"无法打开会话目录外的文件"错误，而非在浏览器中打开。 | 破坏 Agent 生成的链接；影响依赖动态 URL 生成的工作流。 | [🔗](https://github.com/anomalyco/opencode/issues/74864) |
| **#74852** | **Process.WriteBytes 文档承诺关闭 stdin 实际未关闭** | 桌面端 GUI 插件中，`WriteBytes(bytes, true)` 传入 `close: true` 实际上不会关闭子进程的 stdin，导致读取阻塞。 | 插件 API 不一致；破坏依赖 stdin EOF 信号通知的插件。 | [🔗](https://github.com/anomalyco/opencode/issues/74852) |

---

## 4. 重要 PR 进展

| # | PR | 类型 | 概要 | 状态 |
|---|-----|------|---------|--------|
| **#74944** | **SipHash 索引应用于 session/picker/timeline** | perf | 将六处二次复杂度 O(n²) 的查找替换为 SipHash 索引映射，保证工作区和回复列表增长时 UI 依然流畅。 | ✅ 已合并 |
| **#74936** | **Rust guardrails 批处理为单次遍历** | perf | 将 guardrail 耗时降低 26.6%（Bun）/ 28.6%（Node）；六项检查批处理后分别提升 57.8% / 39.3%。 | ✅ 已合并 |
| **#74934** | **规范化 LPC-12 音频打包** | perf | 使用相同音频减小嵌入式桌面音效体积；SVG 冷资源现已打包。冷主题堆纳入主题内存核算。 | ✅ 已合并 |
| **#74933** | **不可信键控表的 SipHash 映射** | fix | 保护 36 张不可信的 HashMap/HashSet 表（9 个文件中 38 处字段声明 + 13 处本地/参数注解），抵御哈希碰撞攻击。 | ✅ 已合并 |
| **#74935** | **侧边栏 working-jobs 摘要缓存** | perf | 对 per-frame 调用中的 `working_jobs_sidebar_digest` 进行记忆化，避免重复遍历每个已检出的服务端任务追踪器。 | ✅ 已合并 |
| **#74931** | **编译时从 macOS .icns 提取 512×512 PNG** | perf | macOS 桌面端构建现在只嵌入必要的 PNG 片段，而非完整的多分辨率 .icns 文件。 | ✅ 已合并 |
| **#74932** | **去重 locale 元组中的英文字符串** | perf | 非英语 web 用户下载更小的 locale 目录；将重复的英文字符串降为 `null` 回退槽位，同时保持 wire 兼容性。 | ✅ 已合并 |
| **#74928** | **移除 media composer 药丸按钮** | feat | 移除桌面端会话编辑器上方的 media composer 药丸；media 面板、`/media` 命令和对话链接功能保持不变。 | ✅ 已合并 |
| **#74950** | **wasm32 平台限定 16pt 触控输入字体覆盖** | fix | 防止文本字段在报告触控输入后跳至 16pt，然后在指针悬停时又跳回来——原生桌面上的 UX 回归。 | 🔄 open |
| **#74945** | **将 Unicode 正规化拆分至 search_unicode 分块** | perf | 将 ICU NFKC/NFD 正规化器和字素分词器从 `shared.wasm` 移至按需加载的分块，减少 web 会话初始包体积。 | 🔄 open |

> 🔗 所有 open PR：https://github.com/anomalyco/opencode/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc

---

## 5. 功能请求趋势

过去 24 小时更新的 50 个 issue 中，呈现出以下几个明确的用户需求方向：

### UI/UX 增强（需求旺盛）
- **消息时间戳**显示在会话记录中（[#62857](https://github.com/anomalyco/opencode/issues/62857)）— 11 个 👍
- **光标自定义**（样式、闪烁、颜色）用于文本字段（[#74868](https://github.com/anomalyco/opencode/issues/74868)）
- **模型默认 reasoning effort** 选项，免去 JSON 配置（[#74265](https://github.com/anomalyco/opencode/issues/74265)）— 消除对配置变体的需求
- **Rune 插件键控容器的滚动偏移控制**（[#72920](https://github.com/anomalyco/opencode/issues/72920)）

### 桌面平台改进
- **Linux PRIMARY 选择区**支持中键粘贴（[#43176](https://github.com/anomalyco/opencode/issues/43176)）— 已关闭，可能已修复
- **编辑项目从 Home 行** 现在打开正确的项目页面（[#74838](https://github.com/anomalyco/opencode/issues/74838)）— 缺陷已修复

### 权限与管控系统
- **拒绝规则携带提示信息**回传给模型（[#63075](https://github.com/anomalyco/opencode/issues/63075)）— 目前拒绝只返回空；用户希望获得可操作的反馈
- **Shell 权限扫描器改进** Windows 引号处理（[#66771](https://github.com/anomalyco/opencode/issues/66771)）

### 提供商 / API 可靠性
- **Variant 配置格式兼容**（[#74880](https://github.com/anomalyco/opencode/issues/74880)）— v1 `options` 对象应被解包
- **AWS region 字段**在 OpenAI 兼容 Bedrock 请求中被错误发送（[#74895](https://github.com/anomalyco/opencode/issues/74895)）— 已关闭，修复中
- **Cloudflare/GitLab 别名连接设置**泄露至聊天选项（[#74914](https://github.com/anomalyco/opencode/issues/74914)）

---

## 6. 开发者痛点

### 🐛 关键可靠性问题
1. **免费套餐永不复位** — 影响最广泛的问题。用户被锁定且无解决路径，评论已达 501 条，直接影响获客和留存。
2. **Windows Shell 安全问题** — 引号转义损坏可能将文件删除升级为驱动器擦除。Windows 上的开发者面临真实的数据丢失风险。
3. **桌面端文件状态陈旧** — 文件树和预览不反映 Agent 的编辑操作，造成混淆和潜在的覆盖错误。
4. **Subagent sessionID 失效** — 高级多 Agent 工作流无法使用，阻挡了高阶用户。

### ⚡ 性能问题
5. **每次按键都读取 /proc** — Linux 终端增加 10ms 延迟，降低交互体验。
6. **MCP 子进程激增** — 缓存的 location 数量越多，MCP 子进程就越多，造成服务器部署的内存和 CPU 资源浪费。
7. **Guardrail 开销** — 在最近的批处理优化之前，Rust guardrail 检查已经增加了可感知的延迟。

### 🔒 安全与 API 正确性
8. **凭证通过 API 端点泄露** — 已解析的密钥被本应遮蔽的 REST 端点返回。
9. **提供商 options 格式不匹配** — 2.6 的回归破坏现有配置，导致提供商端点返回 400 错误。

### 🛠️ 开发者体验摩擦
10. **`--session` 参数不恢复历史** — 依赖会话持久化的开发者在恢复时丢失上下文。
11. **浏览器历史在退出后丢失** — WAL 检查点与写入超时之间的竞态导致最近的访问记录消失。
12. **models.dev 目录可被空列表覆盖** — 网络错误可能损坏提供商目录缓存。

---

*日报数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode) GitHub 数据 — 2026-12-22*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English Pi Community Digest into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese - not literal word-for-word

Let me translate section by section:

**Pi Community Digest — 2026-12-22**

Pi 社区周报 — 2026-12-22

**Today's Highlights**

今日要闻

**The v1.11.0 release introduces support for declaring decision and image models directly in models.json, enabling classification and image-generation use cases alongside text models. On the issue front, the community resolved the long-standing XDG Base Directory compliance request (76 👍), while several macOS-specific Pi Roam bugs were patched including IME input handling, proxy environment variable support, and PDF preview rendering. The MCP integration continues to surface reliability concerns, with lock-file contention appearing on multi-session reloads.**

v1.11.0 版本新增了在 models.json 中直接声明 decision 和 image 模型的支持，使得分类和图像生成用例可与文本模型并列使用。Issue 方面，社区终于解决了长期悬而未决的 XDG Base Directory 规范兼容性问题（76 👍），同时修复了多个 macOS 平台特有的 Pi Roam 问题，包括输入法处理、代理环境变量支持以及 PDF 预览渲染。MCP 集成的可靠性问题仍在持续暴露，多会话 reload 时出现了锁文件竞争。

**---**

**Releases**

版本发布

**v1.11.0**

**Decision and image models in models.json**

在 models.json 中支持声明 decision 和 image 模型

**Providers can now declare models with "type": "classifier" or "type": "image" in models.json. Built-in model definitions can be adjusted via classifierModelOverrides and imageModelOverrides. This unblocks structured classification and image-generation workflows within the Pi toolchain.**

提供商现在可以在 models.json 中声明 `"type": "classifier"` 或 `"type": "image"` 的模型。内置模型定义可通过 `classifierModelOverrides` 和 `imageModelOverrides` 进行调整。这为 Pi 工具链中的结构化分类和图像生成工作流扫清了障碍。

📎 [查看发布说明](https://github.com/earendil-works/pi/releases/tag/v1.11.0)

**---**

**Hot Issues**

热门 Issue

1. **[#2870] [CLOSED] Follow XDG Base Directory** — 31 comments · 76 👍  
   Pi was writing config/state files directly to `$HOME`, violating the XDG Base Directory spec. The fix routes configuration to `$XDG_CONFIG_HOME` (default `$HOME/.config`). High community demand signals broad Linux-user frustration with directory clutter.

   Pi 此前将配置文件和状态文件直接写入 `$HOME`，违反了 XDG Base Directory 规范。修复后，配置数据将被路由至 `$XDG_CONFIG_HOME`（默认为 `$HOME/.config`）。社区的高需求表明大量 Linux 用户受目录污染困扰已久。

2. **[#8810] [OPEN] Extension-registered providers: fresh sessions intermittently ignore defaultProvider/defaultModel** — 19 comments  
   When providers are registered through extensions, new sessions sometimes bypass the configured defaultProvider/defaultModel, causing unpredictable behavior during initial setup and testing.

   通过扩展注册的提供商在建立新会话时有时会忽略配置的 defaultProvider/defaultModel，导致初始设置和测试期间出现不可预测的行为。

3. **[#11071] [OPEN] ai: preserve structured provider failure metadata through AssistantMessage** — 12 comments  
   Provider errors lack structured representation in failure metadata, making it difficult to distinguish between transient and permanent errors programmatically.

   提供商错误在失败元数据中缺乏结构化表示，导致难以通过程序区分暂时性和永久性错误。

4. **[#9566] [OPEN] context size defaults to 128k despite the real size being available** — 11 comments  
   The system falls back to a default context window of 128k tokens when the actual provider's context size isn't properly detected, leading to truncated conversations or wasted token budget.

   当实际提供商的上下文大小未被正确检测时，系统会回退到默认的 128k token 上下文窗口，导致对话被截断或 token 预算浪费。

5. **[#10949] [CLOSED] openai-responses: legacy response.reasoning.delta events are dropped** — 7 comments  
   The legacy response.reasoning.delta event format was being dropped during streaming, breaking compatibility with older clients expecting this event structure.

   流式传输过程中遗弃了旧版 response.reasoning.delta 事件格式，导致与期望此事件结构的旧客户端不兼容。

6. **[#3931] [CLOSED] pi is missing all the latest openrouter models** — 6 comments  
   Pi's provider list was missing several recent OpenRouter models, requiring manual configuration for users wanting to access the newest available models.

   Pi 的提供商列表缺少多个近期的 OpenRouter 模型，需要手动配置才能访问最新的可用模型。

7. **[#13454] [CLOSED] Pi Roam: Can't sign-in to the iOS Home Screen web app** — 4 comments  
   iOS Home Screen web app users couldn't authenticate, blocking access to Pi Roam's full feature set on mobile devices.

   iOS 主屏幕 Web 应用用户无法进行身份验证，无法访问移动设备上 Pi Roam 的全部功能。

8. **[#13449] [CLOSED] pi roam mac: don't require macOS 26.2** — 4 comments  
   macOS version requirement was too strict, preventing users on slightly older systems from running the app.

   macOS 版本要求过于严格，导致使用稍旧系统的用户无法运行应用。

9. **[#10901] [OPEN] MCP: "Lock file is already being held" on /reload** — 4 comments  
   The /reload command encounters lock file contention when run concurrently, preventing clean session refresh in multi-session environments.

   /reload 命令在并发运行时遇到锁文件争用，阻止多会话环境中的会话刷新。

10. **[#3129] [CLOSED] /export to markdown** — 4 comments · 6 👍  
    Export functionality supports markdown format, enabling better interoperability with documentation tools and version control systems.

    导出功能支持 markdown 格式，提高了与文档工具和版本控制系统的互操作性。

**---**

**Key PR Progress**

重要 PR 进展

1. **[#13462] feat(evals): web-search scenarios over Radius** *(Closed)*  
   新增了在 Code Mode Lab 中评估 Radius `webSearch` 工具的场景设置。

2. **[#13457] Manage pi-env by the host app: Mac app runs This device's agent as itself** *(Open)*  
   macOS LaunchAgent 的所有者标识现在会显示 "Pi Roam"，而非模糊的 "pi-env" 标签。

3. **[#12814] fix(codemode): preserve sibling properties beside combinators/$ref** *(In Progress)*  
   修复了两个 Draft 2020-12 渲染问题，防止相邻属性在处理 $ref 时被意外丢弃。

4. **[#13444] feat(pi-roam): connect MCP clients with scoped, revocable workspace access** *(Open)*  
   引入了一个入站 MCP 服务器 (`pi-roam`)，支持外部客户端以细粒度访问控制读取或编辑 Roam 文档，无需浏览器登录。

5. **[#13441] Fix sqlite fork after compaction** *(Closed)*  
   修复了会话压缩期间触发的数据库分叉问题，防止数据分歧或损坏。

6. **[#13439] feat: add assistant-answer navigation with Ctrl+ArrowUp/Down** *(Closed)*  
   新增了专用全屏转录导航功能：`Ctrl+↑`/`Ctrl+↓` 跳转到下一个完成的助手回复，补充了现有的按提示词边界导航。

7. **[#13430] feat(pi-roam): a narrow composer shows the context as its bar alone** *(Open)*  
   在窄视口（≤40rem）下，上下文指示器收缩为 token 计数条，隐藏数字详情以减少移动端或分屏布局中的视觉噪音。

8. **[#13444] feat(pi-roam): MCP client workspace scoping** *(Open)*  
   同上。

9. **[#13439] Assistant answer navigation** *(Closed)*  
   同上。

10. **[#13430] Narrow composer context optimization** *(Open)*  
    同上。

**---**

**Hot Discussions**

热门讨论

### Performance & Benchmarks
### 性能与基准测试

- **[#13025] Pi 1.6.1 across 128 GB & 256 GB local tiers** — 1 comment · 2 👍  
  社区基准测试对比了 AMD Strix Halo（128 GB）和 Mac Studio M5 Ultra（256 GB）在 66 道分级编程任务上的表现，前缀复用率达到 99.8–99.9%，解题率几乎相同。

### Built on Pi
### 基于 Pi 构建

- **[#13429] Harness that makes your coding agent prove it ran the tests** — 1 comment · 1 👍  
  通过退出码和审批门控将"所有测试通过"从措辞变为机器可验证的裁决。

- **[#13435] opendive-mcp: native Swift macOS background computer-use extension** — 0 comments · 1 👍  
  原生 Pi 扩展，封装了 OpenDive 的 Swift 守护进程（`ScreenCaptureKit` + `AXUIElement`），实现隐私优先的后台操作而不抢占焦点。

### Ecosystem & Providers
### 生态与提供商

- **[#13453] Where can we submit Cubicle as a Pi Roam machine provider?** — 0 comments · 1 👍  
  关于将 Cubicle（支持端口转发映射的 Linux Box SSH 提供商）提交为 Pi Roam 机器提供商的咨询。

---

## Feature Request Trends

功能需求趋势

Analysis of recent issues and discussions reveals recurring themes:

近期 issue 和讨论的分析揭示了以下反复出现的主题：

| Theme | Frequency | Notable Signals |
|-------|-----------|-----------------|
| **MCP reliability & integration** | High | Lock-file contention (#10901), workspace scoping (#13444), schema rendering fixes (#12814) |
| **Cross-platform consistency** | High | XDG compliance (#2870), macOS WebKit version handling (#13449), proxy env vars (#13469) |
| **Model configuration flexibility** | Medium | Decision/image model types (v1.11.0), context-size overrides (#9566), missing OpenRouter models (#3931) |
| **Roam/Mobile UX** | Medium | iOS PWA sign-in (#13454), Chinese IME handling (#13470, #13471), narrow-composer context display (#13430) |
| **Structured error metadata** | Medium | Typed provider failure contracts (#11071), reasoning delta streaming (#10949) |
| **Export & portability** | Low | Markdown export (#3129), conversation sharing workflows |

| 主题 | 频率 | 值得关注动向 |
|-------|-----------|-----------------|
| **MCP 可靠性与集成** | 高 | 锁文件竞争 (#10901)、工作区作用域 (#13444)、schema 渲染修复 (#12814) |
| **跨平台一致性** | 高 | XDG 规范兼容 (#2870)、macOS WebKit 版本处理 (#13449)、代理环境变量 (#13469) |
| **模型配置灵活性** | 中 | Decision/image 模型类型 (v1.11.0)、上下文大小覆盖 (#9566)、缺失 OpenRouter 模型 (#3931) |
| **Roam/移动端 UX** | 中 | iOS PWA 登录 (#13454)、中文输入法处理 (#13470, #13471)、窄屏合成器上下文展示 (#13430) |
| **结构化错误元数据** | 中 | 类型化提供商失败契约 (#11071)、reasoning delta 流 (#10949) |
| **导出与可移植性** | 低 | Markdown 导出 (#3129)、对话分享工作流 |

---

## Developer Pain Points

开发者痛点

1. **MCP 多会话不稳定** — 跨多会话执行 `/reload` 命令会引发间歇性的锁文件竞争错误。运行并行代理或自动化测试套件的开发者经常遇到此问题。

2. **模型元数据不准确** — 与提供商暴露模型相同的自定义 `models.json` 条目会继承错误的默认值（128k 上下文、错误的计费），导致静默的预算计算错误。

3. **macOS 应用兼容性碎片化** — Pi Roam 的 macOS 应用需要 macOS 26.1 上不可用的 WebKit 功能，尽管同一页面在 Chrome/Firefox 中正常渲染。用户感到被迫升级或寻找变通方案。

4. **扩展注册提供商的启动非确定性** — 新会话有时会忽略扩展注册的提供商的配置 defaultProvider/defaultModel，在自动化工作流中造成不稳定行为。

5. **启动性能** — 整个 4.9 MB bundle 在 argv 解析之前就已编译和求值，导致每次调用无论使用何种参数都额外增加约 161 ms。

6. **macOS 中文输入法干扰** — 中文用户报告按 Enter 键会直接提交并发送消息，打断了混合语言编辑工作流。

---

*End of digest. All links reference `https://github.com/earendil-works/pi`.*

*本报告完。所有链接指向 `https://github.com/earendil-works/pi`。*</think>



</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate it following the rules provided:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, code, numbers, dates, references verbatim
4. Keep project names, repository slugs, usernames etc. as-is
5. Use natural technical Chinese, like a Chinese developer newsletter

Let me translate section by section.
</think>


# Qwen Code 社区日报

**日期：** 2026-12-22
**仓库：** [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 一、今日要闻

Qwen Code 项目近期 CI 不稳定的情况有所加剧，Managed Agent gate、E2E Tests 以及 Qwen Code CI 等多条流水线均出现自动化失败报告。好消息是，国际化方面取得了显著进展（日语和西班牙语界面语言支持已合并），gitignore 匹配器编译和会话转录处理等性能优化持续推进，Managed Agent 基础设施也在不断扩展，包括 SSH worktrees 和 OSS 对象存储集成。

---

## 二、版本发布

**过去 24 小时内无新版本发布。** 项目在此之前已发布过标签版本。

---

## 三、热门 Issue

### Issue #20732 — Main CI Failed: Qwen Code CI — No Test Identified
**链接：** [Issue #20732](https://github.com/QwenLM/qwen-code/issues/20732) | 评论数：160 | 状态：已关闭

一条临时 CI 失败报告，表明 advanced head 可能已经越过了失败点。评论数居高不下，反映出社区对 CI 可靠性的关注。Bot 指出，如果后续 push 跑通，则该失败已被覆盖。

---

### Issue #17734 — Main CI Failed: Managed Agent Loop Verification
**链接：** [Issue #17734](https://github.com/QwenLM/qwen-code/issues/17734) | 评论数：83 | 状态：已关闭

Managed Agent 循环验证在 commit `980bb332a9c3` 处失败。从大量评论来看，社区正在持续调查 Managed Agent 子系统中时序敏感的测试 flaky 问题。

---

### Issue #20783 — Main CI Failed: E2E Tests
**链接：** [Issue #20783](https://github.com/QwenLM/qwen-code/issues/20783) | 评论数：71 | 状态：已关闭

E2E 测试套件失败，当前为临时状态。社区正在密切关注后续运行是否能自动解决该问题。

---

### Issue #21246 — ManagedAgentTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch
**链接：** [Issue #21246](https://github.com/QwenLM/qwen-code/issues/21246) | 评论数：49 | 状态：开放中 | 优先级：P1

并发重试逻辑中的竞态条件。测试失败表明，在 409 冲突发生时，传输层可能未能正确处理 epoch 顺序，可能导致多会话场景下的数据不一致。

---

### Issue #20962 — 提案：为每轮会话锁添加负载测试
**链接：** [Issue #20962](https://github.com/QwenLM/qwen-code/issues/20962) | 评论数：34 | 状态：开放中 | 分类：Performance

一份结构化提案，建议为 Managed Agent Server 在高并发场景下的每轮会话锁添加负载测试。作者建议在架构调整前，先测量行锁等待、连接池等待，并确定哪个资源先达到瓶颈。

---

### Issue #16514 — 为外部 PR CI 隔离使用一次性 Runner
**链接：** [Issue #16514](https://github.com/QwenLM/qwen-code/issues/16514) | 评论数：18 | 优先级：P1 | 状态：进行中

安全关键问题：外部 PR 可以在自托管 runner 上运行贡献者可控的 CI 脚本，存在凭证泄露风险。提案建议为外部贡献提供隔离的、一次性的执行环境。

---

### Issue #15597 — Headless -p 模式：Managed Auto-Memory 无法保存
**链接：** [Issue #15597](https://github.com/QwenLM/qwen-code/issues/15597) | 评论数：9 | 优先级：P1 | 状态：开放中

在非交互模式下使用 default/Auto 审批时，managed auto-memory 功能无法持久化数据，因为隐式 edit/write_file 拒绝覆盖了 memory agents 的作用域允许规则。这导致内存索引为空，并造成 API 费用浪费。

---

### Issue #12151 — 大型未跟踪目录仓库中 Glob 导致堆内存溢出
**链接：** [Issue #12151](https://github.com/QwenLM/qwen-code/issues/12151) | 评论数：4 | 优先级：P1 | 状态：开放中

严重的内存问题：`GitIgnoreParser` 为每个目录缓存一个匹配器，在处理包含深层目录结构的大型未跟踪目录的仓库时会导致堆内存耗尽。用户会遇到致命的 JavaScript 堆内存溢出错误。

---

### Issue #21840 — Rust 原生转录选择跳过了索引缓存
**链接：** [Issue #21840](https://github.com/QwenLM/qwen-code/issues/21840) | 评论数：3 | 优先级：P2 | 状态：开放中

Rust 原生转录选择功能在 #20210 中引入后出现性能回退。冷启动虽然更快，但在大型会话（≥2 MiB）上后续读取转录时会触发重复的全文件扫描，使活跃会话的性能优势荡然无存。

---

### Issue #21829 — 自动压缩后首次请求使用了 max_tokens=1
**链接：** [Issue #21829](https://github.com/QwenLM/qwen-code/issues/21829) | 评论数：3 | 优先级：P1 | 状态：开放中

当自动压缩成功后，`newTokenCount` 计算可能下舍入为零，导致下一次 LLM 请求被限制为 `max_tokens=1`。这会在压缩事件后立即产生截断、无用的回复。

---

## 四、关键 PR 进展

### PR #21482 — 修复：在一次性运行中保存 Managed Memory
**链接：** [PR #21482](https://github.com/QwenLM/qwen-code/pull/21482) | 状态：已关闭 | 作者：xxwtiancai

解决了 headless 模式下的内存持久化问题（#15597）。确保 memory agents 在使用 `default`、`plan` 或 `auto` 审批模式的一次性运行中能够正常写入。主对话仍拒绝 write 工具，但内存提取功能现已正常工作。

---

### PR #21772 — 新功能：添加日语作为界面翻译目标语言
**链接：** [PR #21772](https://github.com/QwenLM/qwen-code/pull/21772) | 状态：开放中 | 作者：callmeYe

将内置界面翻译系统扩展为支持日语作为第四种目标语言。设置 `general.displayLanguage` 为 `ja` 后，Ink、OpenTUI 和 Web Shell 终端中的已完成回复和思考内容均以日语显示。

---

### PR #21776 — 新功能：添加西班牙语界面语言支持
**链接：** [PR #21776](https://github.com/QwenLM/qwen-code/pull/21776) | 状态：已关闭 | 作者：callmeYe

添加完整的西班牙语（`es`/`es-ES`）本地化，包括翻译目录、区域自动检测、`/language ui` 命令支持，以及匹配的 Goal verifier 输出语言指定。

---

### PR #21766 — 新功能：SSH_LOCAL 存储支持会话 Worktrees
**链接：** [PR #21766](https://github.com/QwenLM/qwen-code/pull/21766) | 状态：开放中 | 作者：wenshao

在配置的 Linux 和 macOS SSH 存储后端上启用隔离的每会话 Git worktrees。每个会话拥有独立的工作树，提升资源隔离能力，并支持对同一仓库的并行 agent 操作。

---

### PR #21845 — 修复：按 Ignore-File 链共享编译后的 Gitignore 匹配器
**链接：** [PR #21845](https://github.com/QwenLM/qwen-code/pull/21845) | 状态：开放中 | 作者：xxwtiancai

性能修复，针对 Issue #12151。将每个目录编译一个 gitignore 匹配器改为每个贡献目录链只编译一个。贡献目录以下的目录现在共享编译后的匹配器，大幅降低大型仓库的内存占用。

---

### PR #21403 — 新功能：带发送归属的追踪 Prompt 链接
**链接：** [PR #21403](https://github.com/QwenLM/qwen-code/pull/21403) | 状态：开放中 | 作者：wenshao

为独立 Web Shell 添加 daemon 后端支持的追踪 prompt 链接功能，包括发送归属和轻量级按需创建/监控对话框。同一个 daemon 上的用户可以共享 prompt 链接并监控其状态。

---

### PR #21579 — 新功能：添加 Managed Telegram 适配器
**链接：** [PR #21579](https://github.com/QwenLM/qwen-code/pull/21579) | 状态：开放中 | 作者：wenshao

共享托管通道架构第三阶段第 7 个切片。将 Telegram 接入托管通道路径，不引入新的外部依赖，包含共享的 Bot API 常量、wire types、错误分类器和 token 脱敏。

---

### PR #21800 — 性能：支持 OSS 对象存储存储消息体与会话 GC
**链接：** [PR #21800](https://github.com/QwenLM/qwen-code/pull/21800) | 状态：开放中 | 作者：doudouOUC

完成云端 managed-agent 大型负载基础设施第一阶段 1C：将超大的公共消息体投影和会话垃圾回收端到端扩展支持外部对象存储。

---

### PR #21519 — 新功能：双层多租户服务状态与 Fleet Ops 控制台
**链接：** [PR #21519](https://github.com/QwenLM/qwen-code/pull/21519) | 状态：开放中 | 作者：wenshao

为 Managed Agent 提供完整的双层多租户状态架构，将面向租户的可观测性与内部平台 Fleet Ops API 分离，同时保持严格的租户隔离。

---

### PR #21520 — 新功能：Daemon 和 Managed Agent 模型性能监控
**链接：** [PR #21520](https://github.com/QwenLM/qwen-code/pull/21520) | 状态：开放中 | 作者：wenshao

在 Daemon Status Metrics 标签页中添加按路由的模型性能对比图表，支持跨 daemon 重启持久化。包括事件循环/队列/ACP 吞吐量的聚合图表，以及详细的模型级遥测数据。

---

## 五、热门讨论

*本期无讨论数据。*

---

## 六、功能需求趋势

通过对 Issue 和 PR 的分析，当前功能方向呈现以下分布：

| 趋势 | 热度 | 关键 Issue |
|------|------|------------|
| **Managed Agent 扩展性** | 高 | 负载测试提案（#20962）、多租户架构（#21519）、SSH worktrees（#21766）、OSS 存储（#21800） |
| **国际化** | 高 | 日语界面（#21772）、西班牙语界面（#21776）、界面翻译扩展 |
| **性能优化** | 高 | Gitignore 匹配器缓存（#21845）、转录扫描优化（#21840）、技能清单预解析（#21717） |
| **安全加固** | 中 | 一次性 CI runner（#16514）、Shell 命令作用域规则（#19437） |
| **会话管理** | 中 | 追踪 prompt 链接（#21403）、分块压缩（#21805）、定时任务投递修复（#21825） |
| **平台扩展** | 中 | Android companion client（#11704）、Telegram 适配器（#21579）、Windows identity guard 修复（#21828） |
| **记忆与录制** | 中 | Headless 模式自动记忆（#15597/#21482）、会话录制可靠性（#21828） |

---

## 七、开发者痛点

1. **CI 不稳定性：** 反复出现的自动化 CI 失败报告（Issue #20732、#17734、#20783、#21246）制造了大量噪音，侵蚀了开发者对 CI 的信心。

2. **大型仓库中的内存爆炸：** Gitignore 匹配器内存泄漏（#12151）仍未解决，导致深层目录结构仓库出现堆内存耗尽。

3. **Headless 模式局限性：** 自动记忆功能在非交互模式下无法持久化（#15597），迫使开发者在自动化和记忆功能之间做出取舍。

4. **Windows 平台差距：** 多个 Windows 特定问题，包括会话录制失败（#21828）和文件 identity guard 不匹配，暴露出平台特定测试覆盖的不足。

5. **并发竞争：** 对负载测试基础设施的高频请求（#20962）表明，Managed Agent Server 在并发负载下的锁策略是一个已知瓶颈。

6. **Compact Token 计算 Bug：** 自动压缩边界情况（#21829）导致 `max_tokens=1` 请求，表明压缩管道中算术边界情况的测试覆盖不足。

---

*生成时间：2026-12-22 | 数据来源：github.com/QwenLM/qwen-code*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*