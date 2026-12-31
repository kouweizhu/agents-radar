# AI CLI 工具社区动态日报 2026-12-31

> 生成时间: 2026-12-31 02:59 UTC | 覆盖工具: 7 个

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

1. Translate all English text to Simplified Chinese
2. Preserve the exact Markdown structure - headings, tables, lists, blockquotes, formatting
3. Keep technical terms, URLs, code, numbers, version tags, issue numbers, etc. as-is
4. Use natural technical Chinese register

Let me go through the document section by section and translate it.

**Title:**
AI CLI Tools Ecosystem — Cross-Tool Comparison Report
= AI 命令行工具生态 —— 跨工具对比报告

**Date and Scope:**
Date: 2026-12-31
Scope: Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code
= 日期：2026-12-31
= 范围：Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code

**Section 1: Ecosystem Overview**
The AI CLI tools landscape in late 2026 reflects a maturing but highly competitive market where six major providers are racing to capture developer toolchains.

2026年末的AI命令行工具领域呈现出一个成熟但竞争激烈的市场格局，六大主要供应商正争相抢占开发者的工具链。

The field has bifurcated along architectural lines: Anthropic, OpenAI, and Google pursue closed, opinionated platforms optimized for their own models, while OpenCode, Pi, and Qwen offer open or semi-open alternatives that prioritize multi-model routing, extensibility, and protocol interoperability.

该领域沿架构路线分化为两个阵营：Anthropic、OpenAI和Google走封闭、定制化平台路线，为自家模型优化；OpenCode、Pi和Qwen则提供开放或半开放的替代方案，注重多模型路由、可扩展性和协议互操作性。

All tools are converging on a shared feature set—multi-agent orchestration, MCP ecosystem support, session management, and permission controls—yet diverge significantly in implementation maturity, release cadence, and community engagement models.

所有工具都在向一套共同的功能集收敛——多智能体编排、MCP生态支持、会话管理和权限控制——但在实现成熟度、发布节奏和社区互动模式上存在显著差异。

The ecosystem is experiencing its first major wave of enterprise adoption, with credential isolation, billing reliability, and cross-platform consistency emerging as the primary friction points across all platforms.

该生态正经历第一波大规模企业采用，凭证隔离、计费可靠性和跨平台一致性成为所有平台的

主要痛点。

Now looking at activity comparison metrics across different tools. Claude Code, OpenAI Codex, and Gemini CLI show similar issue update volumes (50, 50, and ~30+ respectively), but diverge in their PR and release patterns. Claude Code has no PRs or releases, while OpenAI Codex similarly shows no recent releases despite high issue activity. Gemini CLI stands out with 6 closed and 7 open PRs alongside a nightly release, indicating more active development. GitHub Copilot CLI has lower issue engagement at 20 but maintains 2 releases, suggesting focused updates rather than broad activity.

The remaining tools show varied development models: OpenCode balances 10 PRs with 50 issues and 1 release, indicating steady maintenance. Pi focuses primarily on issues with 50 updates but minimal PR and release activity. Qwen Code appears to have the most aggressive release strategy with 8 releases despite moderate issue engagement of ~23, suggesting rapid iteration and deployment cycles.

Across the ecosystem, discussions serve different roles—OpenAI Codex leverages them heavily with 42 entries while others like Gemini CLI and GitHub Copilot CLI don't use them at all. Qwen Code leads in release frequency, publishing 8 versions in a single day, while OpenAI Codex and Pi rely on GitHub Discussions as their main community interaction channel. Windows-specific problems affect all tools, ranging from clipboard operations to symlink permissions and terminal configuration, with no tool achieving complete platform parity.

The next section appears to be examining additional shared directions across the codebase. 所有平台都报告了预连接MCP服务器带来的启动时间和内存开销问题，需求包括按需连接和优雅的延迟初始化。多智能体编排是最普遍的主题，但实现方式差异很大——从Qwen的首选守护进程优先 Swarm架构，到Codex的混合团队架构，再到Pi的会话间通信方式。会话归档和持久化在每个工具社区都是共同需求，涉及归档、恢复、按项目分组和检查点恢复等功能。跨平台可靠性在Windows上尤其成问题。

Claude Code、Codex、Copilot CLI、OpenCode和Pi都存在Windows特定的bug，涉及剪贴板处理、符号链接权限、终端多路复用和AppLocker策略冲突。钩子/插件系统增强需求涵盖preToolUse行为、跨压缩或会话恢复的钩子持久化，以及跨平台兼容性。

权限系统需要完善凭证隔离（尤其是CI/CD环境）、对工作区外shell命令的权限提示，以及细粒度的规则匹配。

各工具在主要模型选择、开放程度、发布频率和生态系统策略上存在显著差异。Claude Code、Codex和Copilot CLI采用封闭平台模式，而OpenCode、Pi和Qwen Code则提供更开放的方案，发布节奏从Qwen Code的每日8次发布到其他工具的稳定版本不等。

这些工具在技术实现上也各有侧重——从Claude Code的云端协作会话到Codex的多智能体团队架构，从Gemini CLI的零依赖操作系统沙箱到OpenCode的开源插件市场，再到Qwen Code的Bun AOT编译和混合Swarm模式。

社区规模方面，Claude Code、Codex和Pi都显示出很高的热度，特别是那些包含110多条评论的讨论帖子。Gemini CLI则通过活跃的社区拉取请求和夜间构建发布展现出高活跃度。

Copilot CLI、OpenCode和Qwen Code也都在不同维度上表现出强劲的社区参与度，其中OpenCode的展示工具和Qwen Code的快速发布周期都值得关注。

根据成熟度评估，Claude Code、Codex、OpenCode和Pi处于领先地位，拥有稳定的发布节奏和丰富的生态系统，而Gemini CLI、Copilot CLI和Qwen Code正在快速成长，以高发布频率和不断扩展的功能集为特点。

企业采用的关键信号在于凭证隔离成为各平台的首要安全优先级，同时计费可靠性和跨平台一致性也在推动生产环境的部署。

多智能体编排已成为行业标准功能，各个主要平台都在发布或规划相关功能。社区对这类协作功能的讨论热度已经超过了单一智能体的功能请求，表明市场正在向更复杂的协作系统演进。

MCP生态系统正在经历快速扩张，但标准化进程落后——认证机制、递归映射值处理和加密算法支持等方面都出现了兼容性问题。协议版本稳定性和合规性测试成为当前的关键需求。

会话管理正在成为差异化竞争的关键领域。各平台都在探索更先进的生命周期管理方式，包括归档、检查点恢复、跨会话上下文传递和会话分组等功能，这些都将成为用户体验的核心差异点。

基础设施也在向Rust核心演进。OpenCode和Gemini CLI的发布表明，行业正在向性能关键型CLI组件的Rust实现过渡。

对于CLI工具开发者来说，应该考虑用Rust构建核心模块以提升性能和内存效率，同时保持SDK的灵活性以支持扩展开发者。权限模型也在向更精细的方向发展，从简单的允许/拒绝二元模式转向基于上下文的细粒度控制系统。

各平台都在优化自己的权限框架——处理工作区外的shell命令、保持钩子的持久化、匹配复合命令前缀以及标记MCP中的破坏性操作——这些改进预计在2027年成为整个生态系统的优先事项。报告基于2026年12月31日的生成数据，涵盖24小时内的所有问题和拉取请求引用。

现在需要将所有问题链接到规范的GitHub仓库中。表格数据保持不变，但确保所有中文内容符合自然技术风格，同时保留URL、版本标签、问题编号和文件路径的原始格式。
</think>


# AI 命令行工具生态 —— 跨工具对比报告

**日期：** 2026-12-31
**范围：** Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code

---

## 1. 生态概览

2026年末的AI命令行工具领域呈现出一个成熟但竞争激烈的市场格局，六大主要供应商正争相抢占开发者的工具链。该领域沿架构路线分化为两个阵营：Anthropic、OpenAI和Google走封闭、定制化平台路线，为自家模型优化；OpenCode、Pi和Qwen则提供开放或半开放的替代方案，注重多模型路由、可扩展性和协议互操作性。所有工具都在向一套共同的功能集收敛——多智能体编排、MCP生态支持、会话管理和权限控制——但在实现成熟度、发布节奏和社区互动模式上存在显著差异。该生态正经历第一波大规模企业采用，凭证隔离、计费可靠性和跨平台一致性成为所有平台的主要痛点。

---

## 2. 活跃度对比

| 工具 | 24小时内更新的 Issue | 24小时内合并/关闭的 PR | 24小时内的 Release | Discussions | 备注 |
|------|---------------------|------------------------|-------------------|-------------|------|
| **Claude Code** | 50（按评论数取前30） | 0（无PR更新） | 0 | 未提供数据 | Issues 开放；未获取到 Discussions 数据 |
| **OpenAI Codex** | 50（按评论数取前30） | 0 | 0 | 42（按互动量取前40） | Discussions 是主要社区互动渠道；Issues 同样活跃 |
| **Gemini CLI** | ~30+ | 6 closed, 7 open | 1（nightly） | 0 | 开发活跃，采用 nightly 发布模式；Issues 和 PRs 双轨并行 |
| **GitHub Copilot CLI** | 20 | 0 | 2（补丁版本） | 0 | 补丁版本发布频率高；PR 管道活跃但今日未合并 |
| **OpenCode** | 50 | 10（混合 open/closed） | 1 | 0 | 活跃度最为均衡；PR 文化浓厚 |
| **Pi** | 50（按评论数取前30） | 2 closed | 0 | 0（未获取到 discussion 数据） | 以 Issues 为中心；Show & Tell 版块承载生态展示功能 |
| **Qwen Code** | ~23 | 10（全为 open；今日无 closed） | 8（多包发布） | 0 | 发布频率最高；PR 管道以功能分支为主 |

**关键观察：**
- **Qwen Code** 发布频率领先（24小时内8次 Release），反映出快速迭代和多包协同发布的节奏。
- **OpenAI Codex 和 Pi** 将 GitHub Discussions 作为核心社区互动渠道，其他工具则主要依赖 Issues。
- **Claude Code、OpenAI Codex 和 Pi** 均显示50条 Issues 更新，达到相近的社区参与规模。
- **Gemini CLI** 是唯一直接发布 nightly 构建的工具，体现出快于 stable 的发布策略。

---

## 3. 共同需求方向

以下能力需求在**五个及以上**工具社区中出现，代表了整个生态系统的共同诉求：

| 共同方向 | 涉及工具 | 具体表现 |
|-----------------|----------------|------------------------|
| **MCP Server 延迟/按需连接** | Claude Code (#63251), Gemini CLI, Copilot CLI (#5879), OpenCode, Pi, Qwen Code | 所有平台均反馈预连接 MCP Server 造成的启动延迟和内存开销。需求涵盖按需连接、优雅降级延迟初始化等方案。 |
| **多智能体编排** | Claude Code (#66010), Codex (#66591, #69040), Gemini CLI, OpenCode, Pi (#13899), Qwen Code (#23370) | 覆盖范围最广的主题。实现路径各异——Qwen 主推 Daemon-first Swarm，Codex 采用混合 Team 架构，Pi 通过会话间通信实现。 |
| **会话归档与持久化** | Claude Code (#67992, #90030), Codex (#50618), Gemini CLI, OpenCode (#73157), Pi, Qwen Code (#20068) | 每个工具社区都有用户请求更完善的会话生命周期管理——归档、恢复、按项目分组、检查点恢复。 |
| **跨平台可靠性（尤其是 Windows）** | Claude Code, Codex (#64663, #60807), Gemini CLI, Copilot CLI (#5882), OpenCode (#77602), Pi (#13872, #13891) | Windows 相关问题涵盖剪贴板处理、符号链接权限、终端复用器兼容性、AppLocker 策略冲突等多个层面。目前没有任何工具实现完整的 Windows 功能对等。 |
| **Hook/插件系统增强** | Claude Code (#109300), Codex (#5885), Copilot CLI (#5885), Gemini CLI, OpenCode, Pi | 需求涵盖 preToolUse/preToolUse 行为、跨 compaction 或会话恢复的 hook 持久化、跨平台 hook 兼容性等。 |
| **权限系统优化** | Claude Code, Codex (#5844), Copilot CLI, OpenCode (#76521, #64627), Qwen Code (#23195) | 凭证隔离（尤其是 CI/CD 环境）、工作区外 shell 命令的权限提示、细粒度规则匹配均为普遍痛点。 |

---

## 4. 差异化分析

| 维度 | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|-----------|------------|-------------|------------|-------------|----------|-----|-----------|
| **主用模型** | Claude（Anthropic） | GPT 系列 | Gemini（Google） | 多模型 | 多模型 | 多模型 | 通义千问系列 |
| **开放程度** | 封闭平台 | 封闭平台 | 封闭平台 | 半开放（GitHub App） | 开源 | 开源 | 半开放 |
| **发布节奏** | Stable，低频 | Stable，低频 | Nightly | 快速补丁 | Stable | Stable | 极高频（每日8次 Release） |
| **生态模型** | MCP 原生 | MCP + 插件 | MCP | GitHub 原生 MCP | 插件市场 | 扩展 + RPC | MCP + Bun 运行时 |
| **目标用户** | Claude 生态开发者 | OpenAI 生态开发者 | Gemini 生态开发者 | GitHub/Copilot 订阅用户 | 平台无关的高级用户 | 开源社区用户 | 通义千问/中文模型用户 |
| **技术路线** | 定制化，工具优先 | 定制化，模型优先 | 定制化，工具优先 | 定制化，集成优先 | 开放，协议优先 | 开放，模块化 | 开放，速度优先 |
| **核心差异化** | Cowork 云端协作会话、Projects beta | 多智能体 Team 架构 | 零依赖 OS 沙箱（基于 bash 亲和性） | GitHub 深度集成、VS Code 紧密联动 | 开放生态、桌面插件 API | RPC 协议、会话感知工具链 | Bun AOT、Hybrid Swarm、凭证隔离 |

**战略性差异化要点：**
- **Claude Code** 通过 Cowork（协作式云端会话）和 Projects beta 实现差异化，面向团队级 AI 协作工作流。
- **OpenAI Codex** 以多智能体编排为核心价值主张，社区对 Team 协作模式有大量实践探索。
- **Gemini CLI** 以零依赖 OS 沙箱（基于模型的 bash 亲和性）独树一帜，走安全优先路线。
- **OpenCode** 是唯一具备成熟插件市场和 GUI 桌面扩展能力的全开源平台。
- **Pi** 通过 RPC 协议面向高级用户，支持 BoxZ Office 等深度集成和会话感知工具链。
- **Qwen Code** 以 Hybrid Swarm（Daemon-first 多智能体编排）、Bun AOT（JavaScript/TypeScript 性能优化）和激进的凭证隔离为核心，面向企业安全需求。

---

## 5. 社区活力与成熟度

| 工具 | 社区规模信号 | Issue 互动质量 | 发布速度 | 生态活跃度 | 整体成熟度 |
|------|----------------------|------------------|------------------|-------------------|-----------------|
| **Claude Code** | 🔥 极高（110+ 评论的 Issues） | 高（多 Issue 30+ 评论讨论串） | 低（今日无 Release） | 高（MCP 生态、Skills） | 成熟 |
| **OpenAI Codex** | 🔥 极高（42 条 Discussions，545 条评论的 Codex Issue） | 高（多 Issue 50+ 评论讨论串） | 低（今日无 Release） | 极高（插件生态、Tools） | 成熟 |
| **Gemini CLI** | 🔥 高（社区 PR 活跃） | 中高 | 极高（nightly） | 中（MCP、沙箱） | 快速增长 |
| **Copilot CLI** | 🔥 高（快速补丁节奏） | 中（20 条 Issues） | 极高（今日2次 Release） | 高（GitHub 集成） | 快速增长 |
| **OpenCode** | 🔥 高（Show & Tell 生态展示） | 高（50 条 Issues，10 条 PRs） | 中 | 极高（插件、桌面） | 成熟 |
| **Pi** | 🔥 高（110条评论的 Windows Issue） | 高（50 条 Issues，高互动讨论串） | 低（今日无 Release） | 高（扩展、RPC 生态） | 成熟 |
| **Qwen Code** | 🔥 中高 | 中（23 条 Issues，10 条 PRs） | 极高（今日8次 Release） | 中（MCP、Bun 生态） | 快速增长 |

**成熟度排名：**
1. **成熟期** — Claude Code、OpenAI Codex、OpenCode、Pi（社区稳固、发布节奏稳定、生态丰富）
2. **快速增长期** — Gemini CLI、GitHub Copilot CLI、Qwen Code（发布频率高、功能快速扩展、生态正在形成）

**社区健康度信号：**
- 50+ 评论的 Issues（Claude Code、Codex、Pi）表明社区故障排查文化浓厚。
- PR 与 Issue 的高比例（Gemini CLI、OpenCode、Qwen Code）说明贡献管道健康。
- 生态展示类 Discussions（Pi 的 Show & Tell、OpenCode 的 Tools）表明外部开发者对核心平台有实质性投入。

---

## 6. 趋势信号

以下模式从所有工具社区的反馈中浮现，具有开发者评估或构建生态系统的参考价值：

### 6.1 企业采用带来的压力

**信号：** 凭证隔离是所有平台的首要安全优先级（Qwen Code Batch 4 P1、Claude Code、Copilot CLI）。计费可靠性（OpenCode #45278，65条评论）和跨平台一致性（所有六款工具）是阻塞生产部署的关键因素。

**启示：** 各工具在俘获企业合同前，必须在 CI/CD 安全加固、配额管理 UX 和 Windows/macOS/Linux 功能对等方面加大投入。

### 6.2 多智能体编排已成基础配置

**信号：** 每款主流平台都在发布或规划多智能体协调能力（Swarm、Cowork、Team、Hybrid Swarm）。关于智能体间通信的社区讨论（#69040、#66591）已超越单智能体功能请求。

**启示：** 单智能体 CLI 工具面临商品化压力。差异化转向编排质量、智能体间通信协议和共享上下文管理能力。

### 6.3 MCP 生态碎片化

**信号：** MCP Server 认证（#5844、#53658）、递归 map 值导致 provider 拒绝（#31203）、SHA-256 git 算法支持（#13715）等均表明生态系统增速已超过标准化进程。

**启示：** MCP 协议需要版本稳定性和一致性测试。提供无缝 MCP 集成的工具将俘获扩展开发者社区。

### 6.4 会话管理成为差异化因素

**信号：** 归档（#73157）、基于检查点的恢复（#20068）、跨会话上下文传递（#71762、#13897）和会话分组（#90030）在所有社区均有出现。

**启示：** 会话生命周期管理——会话如何创建、持久化、恢复、归档和共享——将成为高级用户的主要 UX 差异化维度。

### 6.5 Rust 核心基础设施正在兴起

**信号：** OpenCode 的 `cli-rs-v0.1.0-preview.11` 和 Gemini CLI 的 nightly 构建均表明行业向性能关键的 CLI 组件采用 Rust 的更广泛趋势，TypeScript/Python SDK 则层叠于其上。

**启示：** 构建 CLI 工具的开发者应考虑使用 Rust 构建核心以提升性能和内存效率，同时保持 SDK 灵活性以服务扩展开发者。

### 6.6 权限模型趋于收敛

**信号：** 每款平台都在精炼权限模型——工作区外 shell 命令（#23195）、hook 持久化（#5885）、复合命令前缀匹配（#64627）、MCP 破坏性操作提示（#76390）。

**启示：** 安全模型正从二元 allow/deny 演变为细粒度、上下文感知的权限系统。这是 2027 年整个生态系统的优先事项。

---

## 附录：数据来源

| 工具 | 摘要来源 | 仓库地址 |
|------|--------------|----------------|
| Claude Code | 本报告 | [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) |
| OpenAI Codex | 本报告 | [github.com/openai/codex](https://github.com/openai/codex) |
| Gemini CLI | 本报告 | [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) |
| GitHub Copilot CLI | 本报告 | [github.com/github/copilot-cli](https://github.com/github/copilot-cli) |
| OpenCode | 本报告 | [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) |
| Pi | 本报告 | [github.com/earendil-works/pi](https://github.com/earendil-works/pi) |
| Qwen Code | 本报告 | [github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) |

---

*报告生成日期：2026-12-31。所有 Issue 和 PR 引用均链接至规范 GitHub 仓库。活跃度统计反映截至摘要生成时为止的24小时窗口数据。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate an English technical report into Simplified Chinese. I need to preserve all formatting, URLs, code references, numbers, etc., while translating the prose into natural technical Chinese.

Let me translate section by section, keeping everything intact that should not be translated (URLs, numbers, usernames, etc.) and converting the English text to Chinese.

Let me work through this carefully:

Title: "Claude Code Skills Community Highlights Report" → "Claude Code Skills 社区亮点报告"
"*Data as of 2026-12-31 | Source: anthropics/skills*" → "*数据截至 2026-12-31 | 来源：anthropics/skills*"

Section 1: "Top Skills Ranking" → "热门 Skills 排行"

"The following PRs represent the most significant Skill contributions by activity level, technical impact, and community attention:" → "以下 PR 按活跃度、技术影响力和社区关注度，列为最具代表性的 Skill 贡献："

Tables need careful translation...

Let me translate the whole thing maintaining the exact structure.
</think>


# Claude Code Skills 社区亮点报告

*数据截至 2026-12-31 | 来源：anthropics/skills*

---

## 1. 热门 Skills 排行

以下 PR 按活跃度、技术影响力和社区关注度，列为最具代表性的 Skill 贡献：

| # | Skill | 作者 | 重点领域 | 状态 |
|---|-------|--------|-------|--------|
| 1 | `mcp-builder` MCP≥2 兼容性修复 | Kuldeeep18 | 运行时兼容重命名后的 `streamable_http_client` 并支持自定义 HTTP 头 | [OPEN](https://github.com/anthropics/skills/pull/1742) |
| 2 | `skill-creator` 触发评估隔离 | MartinCajiao | 跨 worker 竞态条件、Windows 子进程失败、评估评分误判 | [OPEN](https://github.com/anthropics/skills/pull/1298) |
| 3 | `notion-spec-to-implementation` + `quantitative-resume-auditor` | mrdesouzaphd-cmyk | 双 Skill 组合：基于产品规格生成 Notion 任务；结构化简历评分 | [OPEN](https://github.com/anthropics/skills/pull/1245) |
| 4 | `pyxel` 复古游戏开发 | kitao | 像素画、动画精灵、瓦片地图、声音与输入时序，专注 Python 2D 游戏 | [OPEN](https://github.com/anthropics/skills/pull/525) |
| 5 | `proofcore-contract-auditor` | ProofCore-Protocol | Solidity/Rust 智能合约静态分析，集成 TON 区块链审计锚定 | [OPEN](https://github.com/anthropics/skills/pull/1771) |
| 6 | `md2video-audio` | 70v-Yoyo | Markdown 转 MP4，通过 Marp 演示流程实现类人声旁白 | [OPEN](https://github.com/anthropics/skills/pull/1703) |
| 7 | 安全修复：`webapp-testing` shell 注入漏洞 | Pcmhacker-piro | 移除子进程中的 `shell=True`，消除 CWE-78 命令注入风险面 | [OPEN](https://github.com/anthropics/skills/pull/1980) |

**值得注意的模式：** 前三名 PR（#1742、#1980、#1298）均为维护/修复类 PR，涉及可靠性、安全加固和跨平台正确性——这表明社区在扩展新领域之前，正在优先夯实现有 Skill 的基础设施。

---

## 2. 社区需求趋势

综合评论量前 15 Issue 的分析：

| 趋势 | 证据 | 情绪 |
|-------|----------|--------|
| **信任与安全架构** | Issue #492（48 条评论）— 命名空间冒用导致权限提升 | 高紧迫性；仅 3 个 👍 但评论数达 48 条，说明技术层面引发高度警觉 |
| **组织协作** | Issue #228（17 条评论）— 组织级 skill 共享、直接分享链接 | 企业级工作流需求强烈 |
| **评估可靠性** | Issue #556、#1352、#1383 — `run_eval.py` 因并行 UUID 碰撞和 Windows 故障导致 0% 触发率 | 持续痛点；三个独立 Issue 均反映此问题 |
| **记忆与状态管理** | Issue #1329 — `compact-memory` skill 提案，用符号标记替代长程 agent 中的冗长描述 | 小众但对高级用户价值显著 |
| **质量治理** | Issue #1385 — 三门推理流水线（校准 → 对抗审查 → 交付验证） | 架构提案；反映部署期望日趋成熟 |
| **上下文窗口效率** | Issue #1487 — `claude-api` skill 单次调用注入约 156k tokens | 大规模 API 集成的关键瓶颈 |

**主导主题：** 社区重心正从 *Skill 创建* 转向 *Skill 可靠性、安全加固和企业部署考量*。

---

## 3. 高潜力待合并 Skills

以下活跃 PR 具有实质性技术深度，有望近期合入：

| Skill | 作者 | 合入理由 | 链接 |
|-------|--------|------------------|------|
| `mcp-builder` v2 升级路径 | Kuldeeep18 | 阻碍 MCP≥2 采用；API 迁移方案明确 | [#1742](https://github.com/anthropics/skills/pull/1742) |
| `pyxel` 游戏开发 | kitao | 实现成熟，持续更新 9+ 个月（自 2026-03-05 起）；切入细分创意领域 | [#525](https://github.com/anthropics/skills/pull/525) |
| `pdf` 可填字段修复 | AdityaxDeore | 修复 `/Kids` widget 解析错误导致表单提取失败 | [#2212](https://github.com/anthropics/skills/pull/2212) |
| `webapp-testing` 进程组清理 | mpena2099 | 解决 CI/重复测试场景下的开发服务器泄漏；自动化关键路径 | [#2045](https://github.com/anthropics/skills/pull/2045) |
| `xlsx` 外部链接解析 | reginaldalfret | 公式审计误报 bug；影响金融/企业电子表格 | [#2019](https://github.com/anthropics/skills/pull/2019) |

**观察：** `AdityaxDeore` 在前 20 条 PR 中以作者身份出现 4 次（均为 2026 年 12 月），显示出核心贡献者推动跨 Skill 质量提升的态势。

---

## 4. Skills 生态洞察

> **社区最集中的需求并非新 Skill 领域，而是将现有 Skills 推向生产级别——尤其是评估流程的可靠性、子进程处理的安全加固以及跨平台正确性；而最受关注的议题始终是 `anthropic/` 命名空间分发模型中信任边界的完整性。**

---

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the structure
2. Keep all URLs, issue numbers, code references, and technical identifiers as-is
3. Use natural technical Chinese register
4. Preserve all markdown formatting (headings, tables, lists, etc.)
5. No preamble, no explanation, no markdown fences

Let me translate section by section:

**Title and header info:**
- "Claude Code Community Digest" → "Claude Code 社区动态"
- "Date:" → "日期："
- "Source:" → "来源："
- Keep the URL as-is

**Today's Highlights:**
- "Today's Highlights" → "今日要点"
- "No new releases were published in the last 24 hours. However, the community remains active with 50 issues updated, including several high-impact bugs affecting authentication flows, MCP server performance, and cross-platform inconsistencies. The Projects beta feature continues to generate feedback, with the effort setting regression drawing significant attention." → need to translate naturally

**Releases:**
- "Releases" → "版本发布"
- "No releases in the last 24 hours." → "过去 24 小时无新版本发布。"

**Hot Issues:**
- "Hot Issues" → "热门 issue"
- The table headers stay the same format
- Translate descriptions naturally
- Keep # numbers and 👍 as-is

**Key PR Progress:**
- "Key PR Progress" → "关键 PR 进展"
- "No pull requests were updated in the last 24 hours." → "过去 24 小时无 PR 更新。"

**Feature Request Trends:**
- "Feature Request Trends" → "功能需求趋势"
- Keep the table structure

**Developer Pain Points:**
- "Developer Pain Points" → "开发者痛点"
- Translate each subsection title
- Keep all technical terms and issue numbers

**End of digest:**
- "End of digest. Next update:" → "本日报结束，下次更新："


- Now I'll render the complete translation with all sections, preserving the markdown structure and technical accuracy.
</think>


# Claude Code 社区动态

**日期：** 2026-12-31  
**来源：** [anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 今日要点

过去 24 小时无新版本发布。但社区依然活跃，共有 50 个 issue 获得更新，其中包括数个影响认证流程、MCP 服务器性能以及跨平台一致性的高影响力 bug。Projects 测试版功能持续收到反馈，其中 effort 设置回退问题引发了广泛关注。

---

## 版本发布

过去 24 小时无新版本发布。

---

## 热门 issue

| # | 标题 | 评论 | 👍 | 重要性说明 |
|---|-------|----------|----|----------------|
| [#66010](https://github.com/anthropics/claude-code/issues/66010) | **[BUG] GMail MCP 使用 Google 追踪参数重写 URL** | 32 | 23 | 隐私敏感问题，Gmail MCP 向 URL 注入 Google 追踪参数，影响用户隐私预期。自 6 月起持续讨论，尚未解决。 |
| [#89812](https://github.com/anthropics/claude-code/issues/89812) | **Linux Desktop：session_stale_relogin 强制每日重新登录** | 29 | 6 | Linux 上的关键认证 bug，导致强制重新认证并弹出重复的 Cowork 文件夹登录提示。已有确认的复现步骤。 |
| [#74902](https://github.com/anthropics/claude-code/issues/74902) | **claude-in-chrome MCP 无法区分 Chrome 配置** | 27 | 23 | 浏览器扩展返回通用的"浏览器 1/2"名称，存在误操作其他配置的风险——对于使用多配置的用户影响严重。 |
| [#107077](https://github.com/anthropics/claude-code/issues/107077) | **Cowork 云会话以"已废弃模式"启动** | 21 | 0 | 插件钩子和斜杠命令在一类会话模式中静默失败，而在另一类中正常工作，且没有向用户显示当前处于哪种模式。 |
| [#109300](https://github.com/anthropics/claude-code/issues/109300) | **Auto 模式下 PreToolUse 钩子返回 updatedInput 后拒绝工具调用** | 18 | 6 | 钩子修改输入后导致整批工具调用失效，破坏了 auto 模式下的常见自动化模式。 |
| [#106126](https://github.com/anthropics/claude-code/issues/106126) | **【回归】Projects：effort 设置被移除，coordinator 锁定为 Opus 5.5** | 15 | 15 | Projects 测试版回归问题，移除了用户对模型 effort 的控制权，强制执行更高成本的操作。影响每日使用测试版的用户。 |
| [#67992](https://github.com/anthropics/claude-code/issues/67992) | **计划任务会话在 Desktop 侧边栏中展示不一致** | 11 | 12 | 用户无法可靠地定位或区分计划任务会话，导致工作流中断和遗漏会话。 |
| [#63251](https://github.com/anthropics/claude-code/issues/63251) | **功能请求：MCP 服务器延迟/按需连接** | 11 | 7 | 性能改进请求，通过仅在需要时连接 MCP 服务器来减少启动时间和内存占用。 |
| [#90030](https://github.com/anthropics/claude-code/issues/90030) | **按项目对移动端和网页端会话列表中的会话进行分组** | 10 | 17 | 管理多个项目的用户高度请求的 UI 改进，可减少会话列表的混乱。 |
| [#119257](https://github.com/anthropics/claude-code/issues/119257) | **Desktop 语音通话：添加停止会话切换提示的设置** | 8 | 8 | Desktop 应用中的烦人交互摩擦，语音通话迁移提示会中断工作流，而对于从不想要该行为的用户来说毫无意义。 |

---

## 关键 PR 进展

过去 24 小时无 PR 更新。

---

## 功能需求趋势

根据 issue 分析，社区当前的主要需求包括：

| 趋势 | 热度 | 示例 |
|-------|-----------|----------|
| **MCP 服务器优化** | 高 | 延迟连接（[#63251](https://github.com/anthropics/claude-code/issues/63251)）、降低内存占用 |
| **会话管理 UX** | 高 | 按项目分组（[#90030](https://github.com/anthropics/claude-code/issues/90030)）、侧边栏一致性（[#67992](https://github.com/anthropics/claude-code/issues/67992)） |
| **语音通话改进** | 中 | 提示控制（[#119257](https://github.com/anthropics/claude-code/issues/119257)）、巴西葡萄牙语口音修复（[#121534](https://github.com/anthropics/claude-code/issues/121534)） |
| **浏览器扩展增强** | 中 | 多配置区分（[#74902](https://github.com/anthropics/claude-code/issues/74902)）、导航时性能（[#121458](https://github.com/anthropics/claude-code/issues/121458)） |
| **Projects 测试版完善** | 中 | Effort 控制（[#106126](https://github.com/anthropics/claude-code/issues/106126)）、线程可见性（[#112211](https://github.com/anthropics/claude-code/issues/112211)） |
| **钩子/插件系统** | 中 | PreToolUse 行为（[#109300](https://github.com/anthropics/claude-code/issues/109300)）、Cowork 模式（[#107077](https://github.com/anthropics/claude-code/issues/107077)） |

---

## 开发者痛点

### 认证与会话管理
- **Linux Desktop** 用户遭遇强制每日重新登录和重复认证提示（[#89812](https://github.com/anthropics/claude-code/issues/89812)）
- **WSL** 用户在某些账户上看到语音通话显示"Unknown mode"（[#118885](https://github.com/anthropics/anthropics/claude-code/issues/118885)）
- **Cowork** 云会话在不一致的模式中运行，影响插件行为（[#107077](https://github.com/anthropics/claude-code/issues/107077)）

### MCP 服务器性能
- 所有已配置的 MCP 服务器在启动时即建立连接，导致：
  - 启动时间变慢
  - 内存消耗增加
  - 资源分配冗余（[#63251](https://github.com/anthropics/claude-code/issues/63251)）

### 跨平台不一致
- **Windows 特有**：Chrome 扩展延迟（[#121458](https://github.com/anthropics/claude-code/issues/121458)）、bash 通配符行为导致数据丢失（[#121042](https://github.com/anthropics/claude-code/issues/121042)）
- **macOS 特有**：Desktop 应用内存处理导致系统崩溃（[#119876](https://github.com/anthropics/claude-code/issues/119876)）、工作目录外文件查看器问题（[#98975](https://github.com/anthropics/claude-code/issues/98975)）
- **插件系统**：Desktop 客户端回归阻止临时禁用（[#121657](https://github.com/anthropics/claude-code/issues/121657)）

### Projects 测试版缺陷
- Effort 设置被移除，无 UI 替代方案（[#106126](https://github.com/anthropics/claude-code/issues/106126)）
- 线程任务分发文本对所有者不可见（[#112211](https://github.com/anthropics/claude-code/issues/112211)）
- 预批准文件夹替换 bug（[#116899](https://github.com/anthropics/claude-code/issues/116899)）

### 钩子系统限制
- PreToolUse 返回 `updatedInput` 导致 auto 模式下的批处理失效（[#109300](https://github.com/anthropics/claude-code/issues/109300)）
- 技能在压缩后重放过时内容（[#116135](https://github.com/anthropics/claude-code/issues/116135)）

---

*本日报结束，下次更新：2026-01-01*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the entire OpenAI Codex Community Digest from English to Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve all Markdown structure exactly
3. Keep URLs, numbers, dates, project names, issue numbers, etc. verbatim
4. Use natural technical Chinese register

Let me translate section by section carefully.

Key terms to handle:
- "OpenAI Codex Community Digest" - keep as is or translate to something natural
- "Releases" - 发布
- "Hot Issues" - 热门议题
- "Hot Discussions" - 热门讨论
- "Q&A" - 问答
- "Ideas" - 创意
- "Show and Tell" - 作品展示
- "Feature Request Trends" - 功能需求趋势
- "Developer Pain Points" - 开发者痛点

Let me translate the full document:
</think>


# OpenAI Codex 社区日报

**日期：** 2026-12-31
**来源：** github.com/openai/codex

---

## 1. 今日要闻

进入 2026 年最后一天，Codex 社区围绕多智能体工作流和跨会话协作展现出强劲势头。MultiAgentV2 消息加密模块的一个关键回归问题（#28058，143 👍）已成为最紧迫的议题，开发者反映加密通信后失去了可审计的任务追踪链。生态系统持续快速成熟，今日活跃讨论达 42 条，多款社区开发的会话管理和配额优化工具陆续涌现。

---

## 2. 版本更新

过去 24 小时内无新版本发布。

---

## 3. 热门议题

| # | 议题 | 要点 | 热度 |
|---|-------|------------|------------|
| **#28058** | **【回归】加密的 MultiAgentV2 消息移除了可读的任务审计链** | 加密功能更新（PR #26210，2026-06-05 合并）后，加密多智能体会话的审计日志功能失效。开发者无法追踪加密载荷中的任务执行路径。 | 52 条评论，143 👍 |
| **#23200** | **支持通过 Codex 移动端控制无头远程 Linux 主机，无需桌面客户端** | 功能需求：Codex 移动端通过 SSH 连接控制常开 Linux 服务器，无需个人桌面机保持在线。 | 28 条评论，72 👍 |
| **#67707** | **【回归】为不支持 Persistent 的模型保留传统 Goal 模式** | 近期 PR #67314/#67315 在支持 Persistent 的模型上启用 Persistent 模式时移除了传统的 Goal 工作流，强制进行不必要的模型切换。 | 17 条评论，21 👍 |
| **#64663** | **【Windows】听写功能始终报"转录额度已用尽"** | Windows 桌面版听写功能在全新安装后仍然无法使用；同一 Pro 账号在移动端正常工作，疑为平台级配额处理差异。 | 17 条评论，0 👍 |
| **#53658** | **MCP 插件 `mcp.json` 中使用 `extensions.com.openai.auth` 被拒绝为"未知字段"** | 插件生态兼容性问题：使用认证扩展的 MCP 服务器在发现阶段被丢弃，阻断了基于插件的集成方案。 | 16 条评论，8 👍 |
| **#50618** | **Durable 云线程缺少 Delete 操作；app-server 拒绝 thread/delete** | 线程清理 API 端点缺失，导致长时间运行部署时存储持续累积、操作繁琐。 | 12 条评论，3 👍 |
| **#53799** | **嵌套 Linux Codex 沙箱执行失败：守护进程目录屏蔽与内部权限校验冲突** | 嵌套沙箱在执行任何命令前即因权限冲突而失败——外部沙箱的隐藏守护进程目录与内部沙箱严格的 0700 权限要求不兼容。 | 10 条评论，2 👍 |
| **#60807** | **【Windows→Mac】项目对话创建后在 Mac 上留下路径命名的幽灵对话** | 跨平台会话同步缺陷：Windows 桌面端创建的对话在 Mac 上以损坏的路径名标题持久化，无法清理。 | 8 条评论，0 👍 |
| **#43694** | **全局配额重置应改为累积式重置额度** | 建议将即时配额窗口重置改为累积额度形式，让用户能灵活规划使用时机。 | 8 条评论，7 👍 |
| **#66028** | **app-server v0.172：turn/moderationMetadata 的客户端契约（实验性）** | 第三方客户端收到实验性的 `turn/moderationMetadata` 通知，但其中 `final_answer_moderation.item_id` 不可识别，导致集成前景不明。 | 7 条评论，0 👍 |

**重要性说明：** 这些议题涵盖影响审计可追溯性的关键回归（#28058）、核心功能缺口（#67707、#53799）、跨平台可靠性（#64663、#60807）以及生态系统扩展性（#53658、#50618）。高参与度表明这些问题正在阻碍生产环境部署。

---

## 4. PR 进展

过去 24 小时内无新的 Pull Request 合并或更新。

---

## 5. 热门讨论

### 问答

| # | 主题 | 概要 | 热度 |
|---|-------|---------|------------|
| **#66591** | **【已解答】如何构建可靠的自主工程团队，整合 Claude Code 与 OpenAI Codex？** | 详细阐述 Claude Code 与 Codex 协同作为统一自主软件工程团队的架构设计，而非简单的并行代理。 | 46 条评论，1 👍 |
| **#69040** | **多个 Codex 会话之间如何相互通信？** | 与 Claude Code 的会话间通信功能对标；社区寻求类似的 Codex 原生协作机制。 | 15 条评论，1 👍 |
| **#71356** | **在中国大陆能否安装使用 Codex CLI，配合 DeepSeek API 或本地 Ollama？** | 区域访问问题；用户受网络访问和账号创建限制阻断。 | 7 条评论，1 👍 |
| **#71629** | **Codex App Server：临时客户端应如何解析待处理的审核元数据？** | 需要澄清在显示最终答案前如何处理值为 null 的 `turn/moderationMetadata`。 | 3 条评论，1 👍 |

### 创意

| # | 主题 | 概要 | 热度 |
|---|-------|---------|------------|
| **#64264** | **在探索相关主题时保持长时间 Codex 对话的连贯性** | 建议在复杂软件开发、研究和规划工作流中跨多轮维护对话方向管理的方案。 | 10 条评论，1 👍 |

### 作品展示

| # | 主题 | 概要 | 热度 |
|---|-------|---------|------------|
| **#70813** | **在同一笔记本上跨 Codex 会话共享构建队列** | 队列管理系统，防止四个并发 Codex 会话同时触发构建导致内存耗尽。 | 2 条评论，1 👍 |
| **#71614** | **两个 Codex 工作树，共用一个 Playwright 服务器——哪个 checkout 执行了测试？** | 通过 HTTP 服务器对比技术判断究竟是哪个工作树实际执行了测试。 | 2 条评论，1 👍 |
| **#70515** | **两个 Codex 对话，一部手机：测试哪个会话收到回复** | Telbox 消息插件，支持向特定 Codex 会话发送手机回复并处理延迟响应。 | 2 条评论，1 👍 |
| **#71762** | **IgniteForge：将未解决的决策带入下一个 Codex 会话** | 工具：将未完成的团队决策主动呈现给新的 Codex 会话，解决代理交接断层。 | 1 条评论，2 👍 |
| **#71861** | **Moirai：一款免费 Mac 应用，查找你的 Codex 线程生成的所有图片和文件** | Finder 工具，在 `~/.codex/generated_images` 中按线程 ID 整理 Codex 生成的图片。 | 0 条评论，1 👍 |
| **#71860** | **Codex 提示词缓存监控——零额外 AI 请求** | Cache Sentinel 工具，分析 Codex 会话期间的提示词缓存复用率。 | 0 条评论，1 👍 |

**值得关注的趋势：** 围绕会话协作（#70813、#71762）、配额管理（#71647 LimitNap）和多会话工作流（#71710 Lair、#71676 ThreadGlance）的社区工具正在快速增加。

---

## 6. 功能需求趋势

综合议题和讨论中的模式，揭示以下高需求方向：

| 类别 | 相关请求 | 描述 |
|----------|----------|-------------|
| **多会话协作** | #23200、#69040、#70813、#71762 | 会话间通信、共享构建队列、跨会话的决策继承 |
| **灵活模型路由** | #46366、#65710 | 自动成本感知模型选择；配额重置后任务自动续接 |
| **账户与技能同步** | #35430 | 个人技能库跨 ChatGPT 和 Codex 设备同步（类比浏览器书签） |
| **会话管理** | #38838、#47409 | 内置会话存储仪表盘、备份、批量清理；跨对话共享面板 |
| **配额管理** | #43694、#65710 | 累积重置额度、跨重置周期的持久任务续接 |

---

## 7. 开发者痛点

| 痛点 | 频率 | 影响范围 |
|------------|-----------|---------------------|
| **沙箱可靠性** | 高 | 嵌套沙箱失败（#53799）、自定义权限下的 bubblewrap 引导（#40433）、拒绝规则目录创建（#50336） |
| **Windows 特有缺陷** | 高 | 听写失败（#64663）、跨平台幽灵对话（#60807）、Word 签名拒绝（#45834）、Appshot 边框残留（#65456） |
| **配额与速率限制体验** | 中高 | 重置时间混乱（#70763）、重置后静默模型路由（#71696）、额度耗尽循环（#71677）、无上下文用量指示器（#43511） |
| **插件/MCP 生态缺口** | 中 | 认证扩展拒绝（#53658）、YAML 头部分解析（#13918）、技能加载器 UTF-8 BOM 处理 |
| **API 契约模糊** | 中 | 审核元数据处理（#66028、#71629）、线程删除端点缺失（#50618）、认证校验不一致（#70338） |
| **模型行为不一致** | 中 | Astra 推理/输出跨版本差异（#70780）、自定义线程标题生成失败（#71532） |

**社区情绪：** 开发者对生产级功能的需求强烈——特别是多智能体编排、会话持久化和跨平台可靠性。Codex 功能迭代速度与生产工作负载所需的可预测稳定行为之间的差距，是进入 2027 年的主要摩擦点。

---

*日报数据来源于 github.com/openai/codex 公开数据。所有链接指向原始 GitHub 资源。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the entire Gemini CLI Community Digest from English to Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Preserve all Markdown structure exactly (headings, tables, lists, etc.)
3. Keep URLs, usernames, version tags, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title**: Gemini CLI Community Digest → Gemini CLI 社区周报

**Section 1: Today's Highlights**
- This section talks about releases, bug fixes, and community engagement
- Need to translate naturally while preserving technical terms

**Section 2: Releases**
- Translate the release info and table

**Section 3: Hot Issues**
- Translate the table and issue descriptions

**Section 4: Key PR Progress**
- Translate the table and descriptions

**Section 5: Feature Request Trends**
- Translate the table and content

**Section 6: Developer Pain Points**
- Translate the descriptions

**Section 7: Metrics Snapshot**
- Translate the table

**Footer**: Translate the note at the bottom

Let me go through this carefully and produce the Chinese translation:
</think>


# Gemini CLI 社区周报

## 2026-12-31

---

### 1. 今日要闻

Gemini CLI 项目持续活跃开发，今日发布了 **v0.76.0-nightly.20261230**，本次更新包含 IDE 信任同步的关键修复以及子智能体执行的安全加固。过去 24 小时内社区围绕智能体可靠性问题展开了热烈讨论，尤其是子智能体在达到轮次上限后的恢复行为以及浏览器智能体在 Wayland 环境下的稳定性问题。此外还修复了 grep glob 语义、安全设置强制执行以及跨沙箱边界 UTF-8 字符保留等多个重要问题。

---

### 2. 版本发布

**v0.76.0-nightly.20261230.g4b0312ccb**（2026 年 12 月 30 日）

| 变更内容 | 作者 | PR |
|--------|------|-----|
| 在工作区信任评估前修复 IDE 信任同步 | @tadipavan | #30890 |
| 通过改进故障反馈加固本地子智能体执行 | @diegogodinezr | — |

---

### 3. 热门 Issue

| # | Issue 标题 | 优先级 | 评论数 | 影响说明 |
|---|-----------|--------|--------|----------|
| #22323 | 子智能体在达到 MAX_TURNS 后仍报告 GOAL 成功 | P1 | 14 | **关键 UX 缺陷**：子智能体在达到轮次限制时静默失败，将分析结果标记为成功——这会误导用户对任务实际完成状态的判断。 |
| #19873 | 基于模型 bash 亲和性的零依赖操作系统级沙箱 | P2 | 9 | 提出利用原生模型能力实现更安全的 shell 执行，无需外部依赖——有望显著提升安全态势。 |
| #22232 | 浏览器智能体自动会话接管与锁恢复 | P3 | 8 | 增强浏览器配置文件被锁定或存在孤立进程时的恢复能力，对持久会话工作流至关重要。 |
| #22745 | 支持 AST 感知的文件读取、搜索与映射评估 | P2 | 7 | 追踪 AST 感知工具能否减少 token 膨胀并改进精确代码导航——潜在的重大效率提升。 |
| #21968 | Gemini 不会主动使用技能和子智能体 | P2 | 7 | 用户反映模型即使在任务高度相关时也忽略自定义技能——削弱了可扩展架构的实用性。 |
| #21983 | 浏览器子智能体在 Wayland 下失败 | P1 | 5 | 平台兼容性问题，阻断了使用 Wayland 显示服务器的 Linux 用户。 |
| #23571 | 模型在随机目录创建临时脚本 | P2 | 4 | 当 shell 执行受限时会生成清理开销并污染工作区。 |
| #22672 | 抑制破坏性行为（git reset --force 等） | P2 | 4 | 当存在更安全的替代方案时，模型却选择了破坏性命令，这是安全方面的隐患。 |
| #24246 | 启用超过 128 个工具时返回 400 错误 | P2 | 3 | 在工具丰富的环境中（如 MCP 服务器）导致 API 调用失败。 |
| #22186 | get-shit-done 输出钩子导致崩溃 | P1 | 3 | 输出摘要过程中的间歇性崩溃——可复现的可靠性问题。 |

---

### 4. 关键 PR 进展

| PR | 标题 | 领域 | 规模 | 状态 |
|----|------|------|------|------|
| #31203 | 遵循 ripgrep glob 语义处理 include_pattern | core | M | Open |
| #31202 | 强制执行 security.blocked/allowedEnvironmentVariables | cli | M | Open |
| #31198 | 消除 Tab shell 失焦的冗余操作并隐藏 thinking 指示器 | cli | M | Open |
| #31035 | 在沙箱流分块中保留 UTF-8 编码 | core | M | Open |
| #31030 | 将 Gemini CLI 版本报告为遥测 service.version | enterprise | S | Open |
| #31022 | 在 /clear 后保留 SessionStart 的 additionalContext | cli | M | Open |
| #30875 | 截断工具输出时保留注入的音频/视频 | core | S | Closed |
| #30867 | 保持截断后 MCP 工具名称的唯一性 | core | M | Closed |
| #30866 | 解析绝对路径和波浪号的 customIgnoreFilePaths | core/cli | M | Closed |
| #30865 | 添加 Nano Banana 图像模型配置 | core | M | Closed |

**值得关注的已合并修复：**

- **#30862**：执行 `/clear` 时清除终端滚动缓冲区，同时保留 resize/render 滚动缓冲
- **#30861**：在 edit applyIndentation 中保留相对缩进以实现更灵活的匹配
- **#30860**：将 `GOOGLE_GENAI_API_VERSION` 转发至 Docker/Podman/LXC 沙箱

---

### 5. 功能需求趋势

对 50+ Issue 的分析揭示了以下主要功能方向：

| 主题 | 热度 | 关键 Issue |
|------|------|------------|
| **子智能体智能化** | 高 | #21968, #20195, #22601, #22598, #18287 |
| **AST 感知代码导航** | 高 | #22745, #22747, #22746, #19561, #19043 |
| **沙箱与安全加固** | 中 | #19873, #18397, #18062, #31202 |
| **浏览器智能体可靠性** | 中 | #22232, #21983 |
| **上下文效率优化** | 中 | #19561, #21000, #18836 |
| **后台/并行执行** | 中低 | #22741, #18287 |

---

### 6. 开发者痛点汇总

基于高频投诉模式分析：

1. **子智能体的可靠性与透明度**
   - 模型在达到限制后静默失败或误报成功状态（#22323）
   - 子智能体不会主动处理相关任务（#21968）

2. **工具与 Token 膨胀**
   - 大文件读取导致的上下文膨胀（观察到的每轮约 15k+ tokens）
   - 当 MCP 服务器推送的工具超过 128-400 限制时触发 400 错误（#24246）

3. **工作区污染**
   - Shell 受限时临时脚本散落在各目录（#23571）
   - 本应被忽略的文件因路径解析缺陷仍可被读取（#30866）

4. **平台兼容性**
   - 浏览器智能体在 Wayland 下失败（#21983）
   - 沙箱文件读取跨分块边界时 UTF-8 损坏（#31035）

5. **安全行为问题**
   - 在存在更安全替代方案时选择破坏性命令（#22672）
   - 安全环境变量设置被静默忽略（#31202）

---

### 7. 数据概览（过去 24 小时）

| 指标 | 数值 |
|------|------|
| 版本发布 | 1 |
| 新增 PR | 7 待审核，6 已合并 |
| Issue 更新 | 30+ |
| 活跃贡献者 | 15+ |
| Bot 版本更新 | 3 |

---

*数据来源：GitHub 公开数据 • Issue 和 PR 链接指向 `github.com/google-gemini/gemini-cli`*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate this technical report from English to Simplified Chinese. Let me translate it carefully, following the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate this section by section:

**Title:**
GitHub Copilot CLI 社区速报

**Section 1:**
"Today's Highlights" → "今日要点"

"GitHub shipped two rapid patch releases (v1.0.130-19/20) resolving critical regressions around conversation compaction and deferred MCP tool handling." → "GitHub 连续发布两个补丁版本（v1.0.130-19/20），修复了对话压缩和延迟 MCP 工具调用相关的关键回归问题。"

"Meanwhile, the community is flagging several high-impact pain points heading into year-end" → "与此同时，社区在年末之际提出了几个高影响的痛点"

"remote environment hosting remains blocked for Copilot Free users" → "Copilot Free 用户仍无法使用远程环境托管功能"

"billing-locked accounts inadvertently kill all local MCP servers" → "因计费锁定导致的账户意外终止所有本地 MCP 服务器"

"memory leak in the runtime server leaves zombie bash processes unreaped after ~15 hours" → "运行时服务器的内存泄漏导致约 15 小时后 bash 僵尸进程无法回收"

**Section 2 - Releases:**
"Both releases are rolling out via `gh copilot upgrade`." → "两个版本均通过 `gh copilot upgrade` 推送更新。"


"No breaking changes reported." → "暂无破坏性变更报告。"

**Section 3 - Hot Issues:**
I need to be careful with the issue titles and descriptions. Let me translate them naturally:

"#5283" → "#5283"
"Remote environment hosting blocked by remote-control policy on personal Copilot Free account" → "个人 Copilot Free 账户因 remote-control 策略被阻止使用远程环境托管"
- Note: "triage" is a label, keep as-is or translate as "分类"

"#5867" → "#5867"
"Skills loading regression remains in 1.0.129" → "技能加载回归问题在 1.0.129 中仍然存在"

"#5844" → "#5844"
"GitHub App installation tokens can't access models under default availability policy (400 `model_not_supported`)" → "GitHub App 安装令牌无法通过默认可用性策略访问模型（400 `model_not_supported`）"

"#5879" → "#5879"
"Billing-locked account (`is_mcp_enabled=false`) blocks ALL local stdio MCP servers" → "计费锁定账户（`is_mcp_enabled=false`）阻止所有本地 stdio MCP 服务器"

"#5887" → "#5887"
"`rubber-duck` subagent disabled with GPT parent models even when explicitly configured" → "即使明确配置，`rubber-duck` 子代理在使用 GPT 父模型时仍被禁用"

"#5881" → "#5881"
"Cannot select long context in a `--host-environment` session" → "在 `--host-environment` 会话中无法选择长上下文"

"#5886" → "#5886"
"Design defect: agents cannot execute their own CLI actions" → "设计缺陷：代理无法执行自己的 CLI 操作"

"#5885" → "#5885"
"Resuming a session drops what `preToolUse` hooks changed, losing prompt cache and Claude reasoning" → "恢复会话时丢失 `preToolUse` 钩子的更改，丢失提示缓存和 Claude 推理"

"#5884" → "#5884"
"Render LaTeX expressions in agent output" → "在代理输出中渲染 LaTeX 表达式"

"#5876" → "#5876"
"Runtime server (SDK, 1.0.126-4) never reaps bash tool shells → ~1,940 zombies, fork fails with EAGAIN" → "运行时服务器（SDK, 1.0.126-4）从不回收 bash 工具进程 → 约 1,940 个僵尸进程，fork 失败并返回 EAGAIN"

**Section 4 - Key PR Progress:**
"Note: No merged or closed PRs were recorded in the last 24 hours." → "注：过去 24 小时内无合并或关闭的 PR 记录。"

**Section 6 - Feature Request Trends:**
"MCP ecosystem expansion & reliability" → "MCP 生态系统扩展与可靠性"
"Remote & multi-machine workflows" → "远程与多机器工作流"
"Agent autonomy & tool execution" → "代理自主性与工具执行"
"Long-context model selection" → "长上下文模型选择"
"LaTeX rendering in output" → "输出中的 LaTeX 渲染"
"Voice dictation on Windows" → "Windows 语音听写"
"Next Action Prediction via ACP" → "通过 ACP 的下一步操作预测"
"Shell process lifecycle management" → "Shell 进程生命周期管理"

**Section 7 - Developer Pain Points:**
I'm working through the key issues affecting developers. The first major pain point involves billing-locked accounts silently breaking all local MCP servers when `is_mcp_enabled=false` blocks user-configured stdio servers with misleading policy errors. The second issue prevents Copilot Free users from accessing `--host-environment` due to `remote-control` policy restrictions despite UI indications. The third involves the SDK server's failure to reap child processes from tool execution, causing `EAGAIN` fork failures after roughly 15 hours that disrupt long-running pipelines.

Additionally, there have been two consecutive waves of frontmatter-related loading failures spanning v1.0.128 through v1.0.129, leaving custom plugin authors without a stable foundation. The rubber-duck subagent also fails silently when Claude isn't in the model catalog, breaking a core debugging workflow without user notification. Enterprise operators using GitHub App authentication receive `400 model_not_supported` errors when accessing models delegated to enterprise defaults, requiring manual per-model assignment instead. Session resumption additionally drops `preToolUse` hook contributions, which disrupts caching and removes Claude's reasoning traces—particularly damaging for extended debugging sessions.

Scientific and mathematical content suffers because LaTeX expressions render as plain text rather than properly formatted equations. Voice dictation fails on Windows systems with AppLocker or WDAC policies due to unsigned DLL runtime downloads, which enterprises with security hardening can't allow. Finally, Next Action Prediction remains exclusive to VS Code, blocking ACP clients and third-party editors from receiving `prompt_suggestions_update` events, severely limiting extensibility options.
</think>


# GitHub Copilot CLI 社区速报

## 2026-12-31

---

### 1. 今日要点

GitHub 连续发布了两个快速补丁版本（**v1.0.130-19/20**），修复了对话压缩和延迟 MCP 工具处理相关的关键回归问题。与此同时，社区在年末之际提出了几个高影响的痛点：Copilot Free 用户仍无法使用远程环境托管功能，因计费锁定而导致的账户会意外终止所有本地 MCP 服务器，以及运行时服务器约 15 小时后出现 bash 僵尸进程无法回收的内存泄漏问题。

---

### 2. 版本更新

| 版本 | 类型 | 摘要 |
|---------|------|------|
| **v1.0.130-20** | 修复 | 当启用的 MCP 工具定义了递归 map 值时，Gemini 不再拒绝提示（包括 Azure DevOps 工作项工具）。防止在首次请求前对延迟 MCP 工具的上下文过度陈述。抑制重复的图片拒绝错误。 |
| **v1.0.130-19** | 修复 | 提升了包含大量工具调用的对话在进行摘要压缩时的可靠性。Copilot Fusion 现在能正确保留用户在压缩轮次中发送的消息。修复了大段粘贴后 Enter 键无法提交提示的问题。 |

*两个版本均通过 `gh copilot upgrade` 推送。暂无破坏性变更报告。*

---

### 3. 热门 Issue

| # | 标题 | 领域 | 重要性 | 反应 |
|---|-------|------|----------------|----------|
| [#5283](https://github.com/github/copilot-cli/issues/5283) | 个人 Copilot Free 账户因 remote-control 策略被阻止使用远程环境托管 | `triage` | 个人 Free 套餐用户无法启用 CLI 远程访问，尽管 UI 显示入站连接已启用。这阻碍了合法的远程工作流场景。 | **19 👍**，11 条评论 |
| [#5867](https://github.com/github/copilot-cli/issues/5867) | 技能加载回归问题在 1.0.129 中仍未修复（#5774 修复之后） | `plugins` | v1.0.128 引入的第二波 frontmatter 相关加载失败持续到 1.0.129，导致在 1.0.127 中可用的自定义技能无法加载。 | **1 👍**，2 条评论 |
| [#5844](https://github.com/github/copilot-cli/issues/5844) | GitHub App 安装令牌在默认可用性策略下无法访问模型（400 `model_not_supported`） | `auth`，`enterprise`，`models` | 使用 `organization_copilot_requests: read` 的 GitHub App 认证企业部署无法到达设置为"委托给默认策略"的模型，被迫手动分配模型目录。 | **0 👍**，2 条评论 |
| [#5879](https://github.com/github/copilot-cli/issues/5879) | 计费锁定账户（`is_mcp_enabled=false`）阻止所有本地 stdio MCP 服务器 | `mcp` | 计费锁定的 Copilot 授权错误地限制了所有用户配置的 stdio MCP 服务器，显示误导性的"被托管策略阻止"错误。 | **0 👍**，1 条评论 |
| [#5887](https://github.com/github/copilot-cli/issues/5887) | 即使明确配置，`rubber-duck` 子代理在使用 GPT 父模型时仍被禁用 | `triage` | 在 Claude 模型不可用的账户上使用 GPT 系列模型（如 `gpt-6.1-sol`、`gpt-5.6-sol`）时，rubber-duck 子代理静默注册失败——破坏了关键的调试功能。 | 新建，0 条评论 |
| [#5881](https://github.com/github/copilot-cli/issues/5881) | 在 `--host-environment` 会话中无法选择长上下文 | `triage` | 附加到远程托管会话后，客户端无法切换到长上下文模型；在此上下文中的 `/model` 选择器 Enter 键无效。 | 新建，0 条评论 |
| [#5886](https://github.com/github/copilot-cli/issues/5886) | 设计缺陷：代理无法执行自己的 CLI 操作 | `triage` | 代理没有支持的路径来运行管理自己会话的命令（fork、列出语音模型等），限制了自动化场景。 | 新建，0 条评论 |
| [#5885](https://github.com/github/copilot-cli/issues/5885) | 恢复会话时丢失 `preToolUse` 钩子的更改，导致提示缓存和 Claude 推理丢失 | `triage` | 会话恢复会剥离历史中的钩子贡献，导致缓存未命中并丢失模型推理痕迹——对长时间调试会话影响尤为严重。 | 新建，0 条评论 |
| [#5884](https://github.com/github/copilot-cli/issues/5884) | 在代理输出中渲染 LaTeX 表达式 | `triage` | 包含 `$...$` 或 `$$...$$` LaTeX 定界符的代理输出以纯文本形式呈现，而非排版后的数学公式，降低了文档和科学输出的可读性。 | 新建，0 条评论 |
| [#5876](https://github.com/github/copilot-cli/issues/5876) | 运行时服务器（SDK, 1.0.126-4）从不回收 bash 工具进程 → 约 1,940 个僵尸进程，fork 失败并返回 EAGAIN | `non-interactive`，`tools` | `--server --stdio` 运行时无限积累已终止的 bash 进程；约 15 小时后进程耗尽 PID 表，fork 完全失败，破坏自动化工作流。 | **0 👍**，0 条评论 |

---

### 4. 重要 PR 进展

| # | 标题 | 状态 | 意义 |
|---|-------|--------|--------------|
| [#4770](https://github.com/github/copilot-cli/pull/4770) | 记录 WebSocket responses opt-out | **OPEN** | 新增关于在网络策略受限或引发"400 input item ID does not belong to this connection"错误时禁用 WebSocket 传输的指南。解决企业用户在严格代理环境下运行的一个已知操作痛点。 |

> **注：** 过去 24 小时内无合并或关闭的 PR 记录。流水线活跃，正在进行文档工作；本次窗口内无代码 PR 合并。

---

### 5. 热门讨论

*（数据源中未提供本期的讨论数据。此部分省略。）*

---

### 6. 功能请求趋势

以下主题在 open issue 中占主导地位，代表了社区最迫切需要的功能：

| 主题 | 证据 | 优先级信号 |
|-------|----------|----------------|
| **MCP 生态系统扩展与可靠性** | #5879（MCP 服务器门控 bug）、#5867（技能加载回归）、#5844（GitHub App 认证下的模型策略） | 高——多个独立报告 |
| **远程与多机器工作流** | #5283（Free 套餐远程托管受阻）、#5881（`--host-environment` 中的长上下文选择）、#5877（SDK 云会话超时） | 高——年末远程工作需求激增 |
| **代理自主性与工具执行** | #5886（代理无法控制自己的 CLI 会话）、#5885（恢复时 `preToolUse` 钩子丢失） | 中——新兴多代理用例 |
| **长上下文模型选择** | #5881、#5873（Fusion High Luna 耗尽 4K token 评判预算） | 中——上下文窗口管理缺口 |
| **LaTeX 渲染** | #5884（代理输出中渲染 LaTeX 表达式） | 中低——科技用户需求 |
| **Windows 语音听写** | #5882（无签名 ONNX DLL 被 AppLocker 阻止） | 中——企业安全合规性 |
| **通过 ACP 的下一步操作预测** | #5875（NAP 未转发到 ACP 客户端） | 中低——编辑器/集成可扩展性 |
| **Shell 进程生命周期管理** | #5876（僵尸 bash 进程）、#5823（异步通知延迟） | 高——生产稳定性 |

---

### 7. 开发者痛点

1. **计费锁定账户静默破坏所有本地 MCP 服务器。** `is_mcp_enabled=false` 标志错误地限制了用户定义的 stdio MCP 服务器，用令人困惑的策略错误掩盖真实原因，阻止了合法的本地工具链。

2. **Copilot Free 无法使用远程环境托管。** `remote-control` 策略阻止个人账户用户使用 `--host-environment` 功能，尽管 UI 显示已就绪。

3. **Bash 工具僵尸进程耗尽运行时资源。** SDK 服务器未能回收工具执行后的子进程，导致约 15 小时后 `EAGAIN` fork 失败，破坏了长时间运行的自动化管道。

4. **连续多个版本出现技能加载回归。** 两波 frontmatter 相关加载失败（v1.0.128 → 1.0.129）使自定义插件开发者失去了稳定的基准环境。

5. **Rubber-duck 子代理在 GPT 父模型下静默失败。** 当 Claude 不在模型目录中时，rubber-duck 子代理注册失败且无用户可见错误，破坏了核心调试工作流。

6. **GitHub App 服务器对服务器令牌无法访问默认策略模型。** 依赖 GitHub App 认证的企业运营商收到默认委托模型的 `400 model_not_supported` 响应，需要手动为每个模型分配权限。

7. **会话恢复丢失 `preToolUse` 钩子贡献**，导致缓存失效并丢失 Claude 的推理痕迹——对复杂多步骤调试任务影响尤为严重。

8. **LaTeX 表达式以纯文本形式呈现**，降低了需要正确排版的科学和数学内容输出质量。

9. **Windows AppLocker/WDAC 策略下语音听写失败**，原因是运行时下载了无签名 DLL，在安全加固的企业环境中无法采用。

10. **下一步操作预测仅限 VS Code**——ACP 客户端和第三方编辑器收不到 `prompt_suggestions_update`，可扩展性严重受限。

---

*本速报基于 2026-12-31 公开的 GitHub Copilot CLI 活动数据生成。Issue 和 PR 链接使用规范命名空间 `github.com/github/copilot-cli`。*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it maintaining the structure, markdown formatting, and using natural technical Chinese. I should keep all URLs, issue/PR numbers, version tags, usernames, file paths, and other technical identifiers in their original form.

Let me translate section by section:

1. Today's Highlights
2. Releases
3. Hot Issues
4. Key PR Progress
5. Feature Request Trends
6. Developer Pain Points

I'll preserve all the tables, headings, links, and formatting while translating the prose into natural Chinese technical language.
</think>


# OpenCode 社区速报 — 2026-12-31

---

## 1. 今日要点

OpenCode 项目发布了 **opencode-native v0.1.0-preview.11**，这是一款基于 Rust 的终端客户端，带来熟悉的 TUI 体验同时具备更佳的性能。团队在年底集中修复了大量问题——涵盖压缩（compaction）、MCP 协议协商、剪贴板处理和 Code Mode 稳定性等多个方面——同时贡献者也合入了若干插件 API 增强和权限系统改进。

---

## 2. 版本发布

| 版本 | 包 | 概要 |
|---------|---------|---------|
| **0.1.0-preview.11** | `opencode-native` | Rust 终端客户端的首个预览版本。基于内置服务端复现 `opencode` 的 TUI 功能。CI 在 Linux x64 验证通过，Linux 和 Windows 平台运行完整测试套件；macOS 支持推进中。 |

> 发布说明与二进制文件：[anomalyco/opencode Releases](https://github.com/anomalyco/opencode/releases)

---

## 3. 热门 Issue

| # | 标题 | 作者 | 评论数 | 重要性 |
|---|-------|--------|----------|----------------|
| [#59387](https://github.com/anomalyco/opencode/issues/59387) | Free tier issues: read this first | neriousy | **545** | 仓库中讨论量最高的 issue。用户反馈"免费额度已用尽"、重置失败以及桌面端版本不匹配等问题。社区正在该 issue 下逐一排查用户的具体报告。 |
| [#45278](https://github.com/anomalyco/opencode/issues/45278) | Payment Declined After 3 Months Despite No Issue With Card | haumannsvante | **65** | 一个持续影响长期订阅者的支付阻塞问题。同一张卡用了数月后突然开始扣款失败，而银行确认支付方式本身并无问题——暗示平台侧存在回归缺陷。 |
| [#47612](https://github.com/anomalyco/opencode/issues/45278) | Add Android to v2 npm package supported OS for Termux compatibility | DEAD1nsane | **20** | Android aarch64 上的 Termux 用户可以通过 musl loader 运行 v2，但 npm 会在安装阶段拒绝。`android` 加入 OS 列表后将解锁一个不断增长的移动开发用户群体。 |
| [#72162](https://github.com/anomalyco/opencode/issues/72162) | Let GUI plugins hide projects from Desktop's project lists | itsfinidi | **9** | 插件作者需要更细粒度的 UI 可见性控制。关系到 Psychoscript 等管理多项目工作流的插件。 |
| [#71923](https://github.com/anomalyco/opencode/issues/71923) | Expose composer editing and keyboard APIs for modal editing plugins | barreiroleo | **9** | `opencode-desktop-vim` 的维护者请求底层文本编辑 API，以便在桌面端 Rune 中构建真正的 Vim 按键映射层。 |
| [#73157](https://github.com/anomalyco/opencode/issues/73157) | Archived sessions tab on Desktop Home with Restore, and Archive/Restore in session context menu | m21-cerretti | **7** | 将五个独立需求整合为一个连贯的会话归档 UX 方案——这是用户呼声最高的生产力功能之一。 |
| [#73512](https://github.com/anomalyco/opencode/issues/73512) | core: compaction drops recent user image attachments and blob paths | balupton | **6** | 拖放到编辑器的截图在自动压缩后消失，导致会话连贯性断裂。在 macOS 上已复现；影响直接在编辑器中截图的用户。 |
| [#77527](https://github.com/anomalyco/opencode/issues/77527) | Signing in again with the same OAuth account adds a duplicate account | jmoor3 | **6** | 使用已绑定的 OAuth 提供商（ChatGPT、Google AI Ultra、Console）重新认证时会创建重复条目，而非复用已有账户。 |
| [#77361](https://github.com/anomalyco/opencode/issues/77361) | 配对失败Message: 无法连接到 OpenCode 服务器 | yym-2026 | **6** | 与 OpenTunnel 服务端点配对时连接超时——可能与免费层基础设施可靠性相关。 |
| [#77602](https://github.com/anomalyco/opencode/issues/77602) | desktop: pasting WeChat screenshot image does nothing on Linux in 2.7.0 | xinkeman1017-commits | **2** | 微信 for Linux 在剪贴板上声明 `image/png` 但实际提供 BMP 数据；2.7.0 的图片读取器无法处理这种不匹配。PR #77610 已修复此问题。 |

---

## 4. 关键 PR 进展

| # | 标题 | 作者 | 类型 | 影响 |
|---|-------|--------|------|--------|
| [#75527](https://github.com/anomalyco/opencode/pull/75527) | fix(core): serialize compaction tool calls as narrative, not call-shaped | cybernetamd | Bug 修复 | 修复压缩后会话进入空闲状态的问题——原因是模型输出了伪工具调用文本而非结构化的工具调用片段。关闭 #50814。 |
| [#77623](https://github.com/anomalyco/opencode/pull/77623) | fix(core): scan file() global for automation permissions | rekram1-node | Bug 修复 | 定时自动化任务此前仅检查 `fetch` 和 `Bun` 全局对象的权限；`file(path)` 调用存在静默绕过授权检查的漏洞。 |
| [#76521](https://github.com/anomalyco/opencode/pull/76521) | fix(core): stop prompting for scoped ask rules when creating code automations | rekram1-node | Bug 修复 | 移除在创建定时代码自动化时多余的权限提示（如 `read: *.env`），因为此类任务已继承了安全的作用域。 |
| [#77621](https://github.com/anomalyco/opencode/pull/77621) | fix(core): repair aliased direct tool calls against their direct schema | rekram1-node | Bug 修复 | 解决 `bash`/`Bash` 通过 `options.codemode` 直接调用时与 `execute` 工具并用出现的架构不匹配问题——确保正确的 schema 验证。 |
| [#77619](https://github.com/anomalyco/opencode/pull/77619) | feat(ai): declare protocol media support and replace unsupported tool media | rekram1-node | 新功能 | 在 `@opencode/ai` 和 `opencode-ai` 中为每个协议声明支持的输入媒体类型，并提供工具函数在工具结果中优雅替换不支持的媒体。 |
| [#77617](https://github.com/anomalyco/opencode/pull/77617) | fix(desktop): silence alert sounds for visible focused session | Brendonovich | Bug 修复 | 当聚焦窗口已显示相关会话时，不再播放完成/警报音效——避免双重通知造成的干扰。 |
| [#77605](https://github.com/anomalyco/opencode/pull/77605) | fix(desktop): close in-app browse tool and preview gaps | Hona | Bug 修复 | 全面修复：iframe 交互、控制台捕获、Web Worker 离线模式、`file://` 预览重载、本地文件对话框、工作区路径和侧边栏行为。 |
| [#76534](https://github.com/anomalyco/opencode/pull/76534) | fix(ai): stop retrying unknown provider failures by default | rekram1-node | Bug 修复 | 防止当 Open Responses 流以 `response.failed` 和空/缺失的 error 结束时出现无限重试循环——现已正确归类为提供商故障。关闭 #76229。 |
| [#77607](https://github.com/anomalyco/opencode/pull/77607) | fix(core): stop Code Mode snapshot cleanup from stalling the server | hearnadam | Bug 修复 | 共享快照缓存清理曾通过每个项目独立生成 worker 来执行，导致服务重启时可能发生卡顿。现已重构为集中式清理，避免相互干扰。 |
| [#77616](https://github.com/anomalyco/opencode/pull/77616) | feat(core): always enable full Code Mode runtime in code automations | rekram1-node | 新功能 | 定时 `code` 自动化现在始终使用 `mode: { full: true, agents: false }`，确保自动化上下文中 Code Mode 行为的一致性。 |

---

## 5. 功能需求趋势

结合 open 状态的 issue 和 PR，2026-12-31 的需求呈现以下集中趋势：

| 趋势 | 证据 | 优先级 |
|-------|----------|----------|
| **会话管理与归档** | #73157（归档会话标签页）、#70127（重新打开时恢复）、#60581（侧边栏过滤）、#77110（按项目时间过滤） | 🔥 高 |
| **插件与扩展 API** | #72162（从列表中隐藏项目）、#71923（编辑器/键盘 API）、#72921（按键 UI 节点的精确边界）、#74260（MCP `ui/message`） | 🔥 高 |
| **权限系统完善** | #76390（MCP destructiveHint/idempotentHint 驱动提示）、#64627（复合命令"始终允许"覆盖裸前缀）、#58775（规则匹配的大小写敏感性） | 🔥 高 |
| **跨平台可靠性** | #77602（微信 BMP 剪贴板 Linux）、#77394（Android 更新后首条消息异常）、#69904（macOS 上 `opencode run` 挂起）、#57310（mingw64 上 Git Bash 后备） | 中 |
| **RTL / 国际化** | #72471（TUI 中希伯来语 RTL 渲染损坏） | 中 |
| **Provider 与 API Key 处理** | #71760（`{file:...}` API key 偶发为空）、#77533（Zhipu 流空循环）、#55419（无效 MCP 条目被静默丢弃） | 中 |

---

## 6. 开发者痛点

社区反复反馈的痛点集中在五个方面：

1. **免费层稳定性问题（#59387 — 545 条评论）**
   用户遭遇严格的额度限制，却不清楚重置机制或恢复路径。该 issue 已演变为所有免费层问题的汇总收集点，暴露出系统对额度边界定义模糊的问题。

2. **支付与账单异常中断（#45278 — 65 条评论）**
   订阅者银行卡莫名扣款失败并被锁定——银行确认支付方式有效。指向后端重试逻辑脆弱或支付状态持久化的问题。

3. **自动化权限提示噪声（#76521 已合入，但 #64627 和 #58775 仍 open）**
   编写定时自动化的开发者面临大量无效或过度提示，规则匹配还依赖命令拼写的精确性——造成安全隐患和体验割裂。

4. **剪贴板与媒体处理碎片化（#77602、#73512、#77610）**
   Linux 上微信 BMP-as-PNG 的图片粘贴失败、压缩后附件丢失、大光栅图片预览失败——表明媒体管道在跨平台覆盖上存在不一致。

5. **OAuth 账户重复创建（#77527）**
   一个直接的账户去重缺陷：用户重新认证已绑定的 OAuth 提供商时会在账户列表中添加重复条目——严重程度低但恼人度高。

---

*速报完。所有链接均指向 GitHub 上的 [anomalyco/opencode](https://github.com/anomalyco/opencode)。*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English Pi Community Digest into Simplified Chinese, following specific rules about preserving structure and using natural technical Chinese. Let me translate this carefully, maintaining all the Markdown structure, tables, links, and technical terms while converting to natural Chinese technical language.

Key points to remember:
- Preserve all Markdown structure
- Keep URLs, links, issue numbers, file paths as-is
- Use natural technical Chinese (not literal word-for-word)
- No preamble or explanation, just the translation
- Maintain bold, italic, tables, lists, blockquotes, horizontal rules, emoji

Let me translate section by section:

# Pi 社区速报 — 2026-12-31

## 今日要点 (Today's Highlights)

The Pi community wraps up the year with active cross-platform development. Windows support remains the most-discussed topic, with Issue #7547 accumulating 110 comments seeking to understand Windows developer needs. Meanwhile, Pi Roam saw multiple bug fixes across macOS and Windows, and the ecosystem continues to expand with new integrations like BoxZ Office and tokenloop-pool. Two PRs were closed advancing RPC protocol capabilities and extension caching.

Pi 社区在跨平台开发中度过了活跃的一年。Windows 支持依然是讨论最多的话题，Issue #7547 收到了 110 条评论，旨在了解 Windows 开发者的需求。与此同时，Pi Roam 在 macOS 和 Windows 上修复了多个 bug，生态也在持续扩展，BoxZ Office 和 tokenloop-pool 等新集成不断涌现。两个 PR 已关闭，分别推进了 RPC 协议能力和扩展缓存功能。

---

## Releases

**过去 24 小时内无新版本发布。** 最新稳定版仍为 v1.12.0。

---

## 热门 Issue

| # | 标题 | 重要性 |
|---|-------|--------|
| [#7547](https://github.com/earendil-works/pi/issues/7547) | **[Windows] How do you use Pi on windows?** | 评论最多的 issue（110 条回复）。社区正凝聚力量汇总 Windows 使用场景，以明确工程投入方向。 |
| [#12076](https://github.com/earendil-works/pi/issues/12076) | **Compaction: Pi ends a tool loop silently instead of compacting** | Bug 导致 Pi 在上下文接近限制时静默退出循环而非触发压缩，导致长会话中上下文丢失。 |
| [#13872](https://github.com/earendil-works/pi/issues/13872) | **Pi Roam Windows: git plugin installs fail (EPERM symlink)** | Windows 用户因符号链接权限错误无法安装基于 git 的插件；需要处理 junctions。 |
| [#13896](https://github.com/earendil-works/pi/issues/13896) | **Windows Defender flags ui-test.ps1 as a trojan** | 20/61 个 VirusTotal 引擎报告了假阳性，影响贡献者信任度。 |
| [#13897](https://github.com/earendil-works/pi/issues/13897) | **No guard against degenerate no-op tool-call loops** | 某生产会话在 1 小时 45 分钟内发出约 4,270 次相同的 `bash: true` 调用直到提供商触发速率限制；缺乏防护机制。 |
| [#13893](https://github.com/earendil-works/pi/issues/13893) | **Early auto-compaction starts at ~50K tokens despite 98K context** | 压缩在上下文容量的约 50% 处触发，浪费了容量并增加了延迟。 |
| [#10638](https://github.com/earendil-works/pi/issues/10638) | **SessionManager keeps every entry in memory (127 MB session → 490 MB footprint)** | 内存低效导致大文件会话无法使用；附带了堆分析数据。 |
| [#13860](https://github.com/earendil-works/pi/issues/13860) | **stopReason "length" thinking-only turns are replayed and loop** | 推理模型在仅生成思考时耗尽输出预算，导致下次提示时出现重放循环。 |
| [#13715](https://github.com/earendil-works/pi/issues/13715) | **Pi Roam: Git plugin installation fails for SHA-256 repositories** | 使用 SHA-256 git 算法的仓库无法安装为插件。 |
| [#13891](https://github.com/earendil-works/pi/issues/13891) | **Mouse wheel does not scroll transcript inside psmux on Windows** | psmux 在 setRawMode 前写入 DECSET，导致鼠标滚动集成中断。 |

---

## 关键 PR 进展

| # | 标题 | 摘要 |
|---|-------|-------|
| [#13177](https://github.com/earendil-works/pi/pull/13177) | **fix(coding-agent): cache extension factories per cwd with a bounded LRU** | 通过按工作目录作用域缓存并使用 LRU 驱逐来防止无限制的内存增长。 |
| [#1762](https://github.com/earendil-works/pi/pull/1762) | **Expose session and tree browsing/editing to RPC protocol** | 向 RPC 协议添加会话发现和树结构导航，实现更丰富的工具集成。 |

---

## 热门讨论

### 展示与分享

| # | 标题 | 摘要 |
|---|-------|-------|
| [#13899](https://github.com/earendil-works/pi/discussions/13899) | **BoxZ Office — one back office for Pi and other AI coding tools** | MIT 许可的中间层，为 Pi、Claude Code 和 Codex 提供统一的角色、工作记录、评审、技能和 MCP 服务器管理。 |
| [#13629](https://github.com/earendil-works/pi/discussions/13629) | **PI Desk — lightweight Windows desktop client for Pi CLI (RPC)** | 最小化的 Windows 外壳封装 Pi 的 RPC 模式，在单一位置管理模型、凭证、会话和技能，无需额外的后端服务。 |
| [#13874](https://github.com/earendil-works/pi/discussions/13874) | **claude-proxy: local Anthropic Messages bridge for Claude Code** | MIT 许可的本地桥接，通过流式传输和并发会话支持将 Claude Code CLI 暴露于 Anthropic Messages API。 |
| [#13871](https://github.com/earendil-works/pi/discussions/13871) | **tokenloop-pool — hot-plug shared model providers** | 用于借用池化配额和借出闲置 Codex/Kimi 订阅配额的跨多 AI 编码工具扩展。 |
| [#13869](https://github.com/earendil-works/pi/discussions/13869) | **Discobox — runs Pi in its own box with Docker and browser** | 为 Pi 提供隔离环境，包含自己的仓库副本、sudo、Docker，以及可在标签页中访问的浏览器桌面。 |
| [#13767](https://github.com/earendil-works/pi/discussions/13767) | **pi-session-awareness — let Pi see its own session ID** | 在工具调用前向代理暴露 `PI_SESSION_ID` 和 `PI_SESSION_FILE`，压缩后尤为有用。 |
| [#10432](https://github.com/earendil-works/pi/discussions/10432) | **Threshold — project-rooted harness built on Pi** | 用于跨独立 Pi 会话继续软件项目的本地工具链，含检查点功能。 |
| [#13275](https://github.com/earendil-works/pi/discussions/13275) | **pi-n 3.0.1 — Pi extensions on desktop and same session on phone** | 本地优先的 AI 编码工作台，将 Pi 扩展带入 GUI，同时保持低工具链开销。 |

### 想法 / 问答

| # | 标题 | 摘要 |
|---|-------|-------|
| [#13575](https://github.com/earendil-works/pi/discussions/13575) | **Pi sessions in group chat where past messages can change** | 关于 Pi 会话管理边界与 Telegram 群聊等外部集成的讨论。 |

---

## 功能需求趋势

对 issues 和讨论的分析揭示了这些反复出现的主题：

| 主题 | 证据 |
|-------|------|
| **Windows 平台一致性** | Issue #7547（110 条评论）、#13872、#13766、#13891 — Windows 用户面临符号链接错误、UI 导航缺失和鼠标/滚动问题。 |
| **上下文与内存管理** | Issues #12076、#13893、#10638 — 压缩触发过早，内存随会话大小无限制增长。 |
| **插件生态扩展** | Issues #13715、#13872 — Git 插件在 SHA-256 仓库和 Windows junctions 上失败。 |
| **模型提供商优化** | Issues #13868、#13898、#13895 — 自定义提供商路由、思考层级映射和预算路径处理需要完善。 |
| **终端/TUI 改进** | Issues #13636、#13900 — OSC 8 超链接检测、Kitty 延迟 PNG 渲染。 |
| **工具循环防护** | Issue #13897 — 缺乏防止无意义循环的防护，导致 API 配额消耗。 |

---

## 开发者痛点

1. **Windows 工具链缺口**：符号链接权限错误阻碍插件安装，Home 按钮导航缺失，终端复用器中鼠标滚轮问题，以及 Windows Defender 对测试脚本的误报。

2. **压缩行为问题**：触发过早（98K 上下文下 ~50K tokens 触发），且静默退出循环而非压缩，导致上下文利用率不足。

3. **大规模场景下的内存压力**：SessionManager 将整个会话文件保留在内存中（127 MB 会话占用 490 MB），使长期项目难以为继。

4. **工具循环退化**：缺乏对无意义工具调用的防护，导致 API 调用失控和配额耗尽。

5. **Pi Roam 跨平台一致性**：macOS 上 PDF 预览白屏、文件路径碎片不可交互、Git 插件失败，各平台 UI 溢出问题表现各异。

6. **模型提供商集成摩擦**：思考层级映射在提供商间实现不一致，迫使用户静默降级为"高"。

---

*数据来源：earendil-works/pi GitHub 数据 — 2026-12-31*</think>



</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the entire English technical digest into Simplified Chinese. Let me translate it carefully, following all the rules provided:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates verbatim
4. Keep project names, repo slugs, usernames, version tags, file paths in original form
5. Issue/PR references stay as-is
6. Use natural technical Chinese - not literal word-for-word

Let me translate section by section:

Title and date:
"Qwen Code 社区日报" (or similar - "日报" for daily digest)
Date: 2026-12-31

Section 1 - Today's Highlights
The v0.35.1 release shipped with significant permission handling improvements for TypeScript and Python SDKs, now defaulting stream-JSON sessions to "Ask Permissions" mode on supporting CLIs.

v0.35.1 版本发布，TypeScript 和 Python SDK 的权限处理得到重大改进，在支持该功能的 CLI 上默认将 stream-JSON 会话设置为"请求权限"模式。

The security team is actively working on Batch 4 of CI/CD credential isolation (#20564), with a deployment constraint deadline of 2026-12-30.

安全团队正在积极推进 CI/CD 凭证隔离的第四批次工作（#20564），部署约束截止日期为 2026-12-30。

The Hybrid Swarm Wave 3 proposal (#23370) introduces dynamic workflows bridging and warm context forking, representing a major evolution of the daemon-first Swarm orchestrator.

Hybrid Swarm Wave 3 提案（#23370）引入了动态工作流桥接和热上下文分叉，标志着以守护进程为中心的 Swarm 编排器的一次重大演进。


Section 2 - Releases covers the v0.35.1 CLI release bundled with SDK TypeScript v0.1.66, where TypeScript and Python SDKs now default stream-JSON sessions to "Ask Permissions" on supporting CLIs, with explicit modes and settings still taking precedence. The Local daemon scheduling improvements for runtimes are also included in this release.

v0.35.0 is bundled with SDK TypeScript v0.1.65, introducing Runtime resources to Local service status so users can search, sort, and release idle runtimes individually, by workspace, or across matching pages. Managed Agent sessions also have improved runtime management. The Desktop v0.35.0 update includes FG8c held-Runtime backfill improvements across Broker restart and various serve improvements.

Bun AOT Preview v0.35.0 offers opt-in builds for Linux x64/arm64 (glibc) and macOS arm64 (signed/notarized) with an isolated tag that doesn't affect npm or classic Node.js installs. The next section covers hot issues, starting with a critical CI infrastructure problem (#20783) causing E2E test failures that's being actively monitored, and another similar CI failure (#20732) that's closed but marked as potentially covered. There's also a P1 priority item tracking remaining credential isolation work beyond high-priority fixes that have already landed.

The in-progress P1 work (#20564) focuses on separating untrusted build jobs from signing and publication publishers with a 2026-12-30 deadline. A P1 bug (#17479) affects long-running Linux deployments where two compounding defects create a reachable-but-unresponsive daemon. The Hybrid Swarm Wave 3 proposal (#23370) is a major roadmap item for the daemon-first Swarm orchestrator with dynamic workflows and warm context forking. There's also a P2 design proposal (#20068) for Hosted Session cold restore from verified recovery checkpoints and journal tails, and a P2 feature request (#8968) to migrate the MCP client from SDK v1 to MCP 2.

Additional issues include a gitignore respect problem (#1093) where setting it to false doesn't work as expected, and a P3 UI clarity issue (#23411) where VS Code chat displays two ambiguous "+" buttons. Key PR progress includes a fix for MCP server login prompts when credentials remain valid, a Web Shell feature for displaying parallel request paths with topic tabs and keyboard navigation, and a permissions fix for shell commands that require approval when accessing external paths.

The Qwen PR adds session compatibility for 0.x recordings in the new qwen serve with automatic conversion on load or resume, while the serve PR ensures user images are restored with their original turns and host file hints during session lifecycle operations. Another PR tightens relative path validation between isolated Swarm worker branches to prevent directory traversal. An upcoming feature will enable post-Swarm offline Dream consolidation that distills verified findings into Git-backed team memory. Additional improvements include workspace management for Personal Worker environments, a paperclip icon replacing the VS Code chat file-picker button, and a rotating activity indicator on the sidebar's Stop button with accessibility support for reduced motion and forced colors.

Looking at the feature landscape, security and compliance work spans multi-batch CI/CD credential isolation and permission model improvements. Performance and scalability focus on hosted session recovery through checkpoint-based cold restore and searchable runtime resource management. Multi-agent orchestration is evolving around Hybrid Swarm Wave 3 with dynamic workflows and warm context forking capabilities. Platform expansion includes Bun runtime migration evaluation and MCP 2026-07-28 support.

The main pain points center on CI/CD instability with multiple flaky test issues requiring a dedicated CI Failure Patrol bot for reruns, MCP server reliability problems where long-running stdio tool calls can irreparably kill servers in Channel mode, and session runtime management challenges including exhausted SSE listener caps and silent daemon duplication. Extension and skill system issues involve silently dropped pinned extension indices for standby-bound workspaces and non-functional gitignore respect settings. Voice/ASR integration is blocked because the pipeline hardcodes outdated model IDs.

The digest is complete and ready. All key sections have been translated—title, date, and all six major sections covering releases, hot issues, PR progress, feature trends, and developer pain points. The document maintains proper formatting with markdown structure, preserving all technical references like issue numbers and version tags in their original form, while using natural Chinese technical language appropriate for a developer newsletter.
</think>


# Qwen Code 社区日报

**日期：** 2026-12-31
**来源：** [github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 1. 今日要闻

v0.35.1 版本正式发布，TypeScript 和 Python SDK 的权限处理获得重大改进，在支持该功能的 CLI 上默认将 stream-JSON 会话设置为"请求权限"模式。安全团队正在积极推进 CI/CD 凭证隔离的第四批次工作（#20564），部署约束截止日期为 2026-12-30。Hybrid Swarm Wave 3 提案（#23370）引入了动态工作流桥接和热上下文分叉机制，代表着以守护进程为中心的 Swarm 编排器的一次重大演进。

---

## 2. 版本发布

### v0.35.1
**随 SDK TypeScript v0.1.66 捆绑发布**

- TypeScript 和 Python SDK 在支持该功能的 CLI 上默认将 stream-JSON 会话设置为"请求权限"模式；显式指定的模式与配置仍具有最高优先级（[#23178](https://github.com/QwenLM/qwen-code/pull/23178)）
- 本地守护进程调度优化

### v0.35.0
**随 SDK TypeScript v0.1.65 捆绑发布**

- 新增运行时资源管理功能：用户现在可以搜索、排序并单独、按工作区或跨分页批量释放闲置的运行时（[#22923](https://github.com/QwenLM/qwen-code/pull/22923)）
- 托管 Agent 会话运行时管理体验提升

### Desktop v0.35.0
- 包含 Broker 重启期间 FG8c 保留运行时回填改进（[#22801](https://github.com/QwenLM/qwen-code/pull/22801)）
- 多项 serve 稳定性改进

### Bun AOT Preview v0.35.0
- 为 Linux x64/arm64（glibc）和 macOS arm64（已签名/公证）提供可选构建
- 使用独立的 `bun-aot-preview-v*` 标签发布；不影响 npm 安装或传统 Node.js 环境

---

## 3. 热门 issue

### [#20783](https://github.com/QwenLM/qwen-code/issues/20783) — Main CI E2E 测试失败
**评论数：** 424 | **状态：** OPEN
CI 基础设施关键问题导致 E2E 测试失败。社区正在密切关注后续推送运行是否通过，以确认该问题是否已被覆盖。

### [#20732](https://github.com/QwenLM/qwen-code/issues/20732) — Main CI Qwen Code CI 失败
**评论数：** 371 | **状态：** CLOSED
类似的 CI 基础设施故障，371 条评论表明社区高度关注。暂定标记为可能被新推送覆盖。

### [#19346](https://github.com/QwenLM/qwen-code/issues/19346) — CI/CD 凭证隔离
**优先级：** P1 | **评论数：** 11
跟踪除已上线的紧急修复之外剩余的凭证隔离工作。涵盖通过 loopback 模型代理实现 fork 审查凭证隔离。

### [#20564](https://github.com/QwenLM/qwen-code/issues/20564) — 第四批次：生产构建隔离
**优先级：** P1 | **评论数：** 9 | **状态：** 进行中
将不受信任的构建任务与签名和发布发布者分离。部署约束截止日期为 2026-12-30。

### [#17479](https://github.com/QwenLM/qwen-code/issues/17479) — SSE 监听器上限耗尽缺陷
**优先级：** P1 | **评论数：** 6
`qwen serve` 中两个叠加的缺陷会导致守护进程处于存活状态但完全不可达。SSE 监听器上限可能耗尽，而显式指定 `--port` 会静默创建重复的守护进程。影响长期运行的 Linux 部署环境。

### [#23370](https://github.com/QwenLM/qwen-code/issues/23370) — Hybrid Swarm Wave 3 提案
**状态：** 评审中 | **评论数：** 5
重大路线图项目，提议演进以守护进程为中心的 Swarm 编排器，引入动态工作流桥接、热上下文分叉和离线 Dream 整合功能。将三个相互独立的孤岛式能力连接起来。

### [#20068](https://github.com/QwenLM/qwen-code/issues/20068) — 托管会话恢复设计
**优先级：** P2 | **评论数：** 14
从经过验证的恢复检查点和日志尾部实现托管会话冷恢复的设计提案。承接 #20035；有资格检查点的会话应能恢复到相同的持久状态。

### [#8968](https://github.com/QwenLM/qwen-code/issues/8968) — MCP 2026-07-28 支持请求
**优先级：** P2 | **评论数：** 4
将 Qwen Code MCP 客户端从 SDK v1 迁移到 MCP 2026-07-28 核心规范，并在守护进程 WebShell 中添加原生 MCP Apps 支持的功能请求。

### [#1093](https://github.com/QwenLM/qwen-code/issues/1093) — gitignore 规则未生效问题
**评论数：** 6
用户反馈设置 `respect gitignore: false` 后 Agent 仍然忽略 gitignore 文件。预期行为：Agent 应读取 gitignore 文件但遵守 qwenignore 规则。

### [#23411](https://github.com/QwenLM/qwen-code/issues/23411) — VS Code 聊天窗口出现两个 "+" 按钮
**优先级：** P3 | **评论数：** 3
UI 清晰度问题：VS Code 聊天窗口在文件名两侧各显示一个 "+" 按钮，导致用户不清楚哪个按钮可以添加文件。

---

## 4. 重要 PR 进展

### [#23182](https://github.com/QwenLM/qwen-code/pull/23182) — fix(mcp): 停止询问仍有有效期的登录凭证
修复当存储的凭证仍然有效时 MCP 服务器仍弹出登录提示的问题。取代范围已扩大的 #22856。

### [#23186](https://github.com/QwenLM/qwen-code/pull/23186) — feat(generated-ui): Web Shell 中的选项卡式技术图
支持 Web Shell 在一个 Generated UI 卡片中通过话题选项卡展示两条并行请求路径。提供键盘导航和小屏幕自适应堆叠支持。

### [#23195](https://github.com/QwenLM/qwen-code/pull/23195) — fix(permissions): 仅读 shell 命令访问工作区外路径时请求确认
仅执行读取操作的 shell 命令在访问工作区外的路径时现在需要确认，与文件工具行为保持一致。

### [#23253](https://github.com/QwenLM/qwen-code/pull/23253) — feat(qwen): 在新版 qwen serve 中继续 0.x 会话
新版 `qwen serve` 现在可以继续 0.x 记录的会话，加载或恢复时自动进行会话转换。

### [#23248](https://github.com/QwenLM/qwen-code/pull/23248) — fix(serve): 会话加载/唤醒时恢复用户图片
会话加载、恢复或唤醒时，现在会在原始轮次中恢复保存的用户图片，并附带主机文件提示供重新读取。

### [#23413](https://github.com/QwenLM/qwen-code/pull/23413) — fix(serve): 拒绝 Swarm 中的尾斜杠和通配符路径规范
收紧了隔离 Swarm 工作分支之间的相对路径验证，防止目录路径规范和通配符模式跨子目录展开。

### [#23404](https://github.com/QwenLM/qwen-code/pull/23404) — feat(serve): Swarm 结束后离线 Dream 整合
新增可选的异步 Swarm 结束后离线 Dream 整合功能，将经过验证的 Swarm 发现结果提炼到 Git 托管的团队记忆中。

### [#23359](https://github.com/QwenLM/qwen-code/pull/23359) — feat(web-shell): 个人 Worker 工作区操作
为个人 Worker 工作区添加专属工作区管理菜单和实时远程 Git 摘要，端到端贯穿 Web Shell、受管理的本地代理、Worker 网关和托管 Agent 控制平面。

### [#23416](https://github.com/QwenLM/qwen-code/pull/23416) — fix(vscode): 文件附加按钮使用回形针图标
将 VS Code 聊天撰写器文件选择按钮上的 "+" 图标替换为回形针图标，提升 UI 清晰度。

### [#23369](https://github.com/QwenLM/qwen-code/pull/23369) — feat(web-shell): 撰写器停止按钮上的活动指示环
在侧边栏停止按钮上添加视觉活动指示器（旋转的单色弧线），提供减少动画和强制色彩模式支持。

---

## 5. 功能需求趋势

通过对 open 的 issue 和 PR 进行分析，可以看出以下主要功能方向：

### 安全与合规
- **CI/CD 凭证隔离** — 分多批次将构建任务与签名/发布凭证分离（#19346、#20564）
- **权限模型改进** — 读取型 shell 命令访问工作区外路径时现需审批（#23195）

### 性能与扩展
- **托管会话恢复** — 基于检查点的冷恢复，实现更快的托管会话初始化（#20068、#20035）
- **运行时资源管理** — 支持搜索、排序并单独或批量释放闲置运行时（#22923）

### 多智能体编排
- **Hybrid Swarm Wave 3** — 动态工作流桥接、热上下文分叉和离线 Dream 整合（#23370）
- **Agent 团队通信** — ACP 托管会话中向领导者递送 teammate 报告（#18604）

### 平台扩展
- **Bun 运行时迁移** — 评估将 Bun 作为 CLI 运行时的可行性，同时保持 npm 兼容性（#11607、#23329）
- **MCP 2026-07-28 支持** — 将 MCP 客户端迁移到最新规范并集成 MCP Apps（#8968）

### UX/UI 改进
- **VS Code 扩展优化** — 修复双 "+" 按钮等界面歧义问题（#23411）
- **Web Shell 增强** — 选项卡式图表、技能卡片、活动指示器和空间徽章

---

## 6. 开发者痛点

### CI/CD 不稳定
多个高评论量 issue（#20783、#20732、#22686、#23363）报告 CI 失败，部分标记为"暂定"待新推送确认。测试不稳定性反复出现，需要 CI 故障巡逻机器人触发重跑。

### MCP 服务器可靠性
在 Channel 模式下，被取消的长时间 stdio 工具调用可能导致 MCP 服务器无法恢复（#11272）。此外，即使存储的凭证仍有效，登录提示也会出现（#23182）。

### 会话与运行时管理
- 在子目录 `workingDirs` 中启动的会话缺少工作区项目技能（#23284）
- SSE 可能耗尽监听器上限，并通过静默守护进程复制锁定 `/health`（#17479）
- 工具调用反复失败（21 次）时未被检测到，因为 `run_shell_command` 持续报错（#23330）

### 扩展与技能系统
- 当兄弟工作区写入全局扩展存储状态时，待机绑定工作区的 `compiledExtensionIndexV1` 会静默丢失（#23285）
- gitignore 尊重设置未按预期工作（#1093）

### 语音/ASR 集成
语音听写因管道硬编码旧模型 ID 而无法使用 Token Plan ASR 模型（#10932）。

---

*日报结束。更多详情请访问 [github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*