# AI CLI 工具社区动态日报 2026-12-05

> 生成时间: 2026-12-05 03:47 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. Let me go through it carefully and translate it while preserving all formatting, tables, links, numbers, and technical terms.

Let me translate section by section:

1. Title and header
2. Section 1: Ecosystem Overview
3. Section 2: Activity Comparison (table)
4. Section 3: Shared Feature Directions
5. Section 4: Differentiation Analysis (table)
6. Section 5: Community Momentum & Maturity
7. Section 6: Trend Signals

I need to keep:
- URLs, slugs, usernames
- Version numbers
- Issue/PR references
- Code blocks and inline code
- Emoji
- Table structure
- Bold/italic text
- Chinese punctuation throughout

Let me do this carefully.
</think>


# AI CLI 工具生态——跨工具对比报告

**日期：** 2026-12-05  
**范围：** Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code

---

## 1. 生态总览

从当日的快照来看，AI CLI 工具领域正处于高速迭代精修阶段，而非范式转换期。七款工具中有六款发布了版本更新或重要的 PR 合入，OpenAI Codex 单在 48 小时内就发布了 13 个 alpha 版本。主导主题是**趋同**：每款工具都在独立解决子代理可靠性、多账号/认证对等性、Windows 平台差距，以及通过更智能的文件/工具作用域控制来实现 token 效率优化。差异化竞争的主战场已从原始模型能力转移到工作流体验——会话恢复、跨上下文连续性、权限模型交互设计，以及插件生态成为当前核心竞争维度。社区参与度整体健康但参差不齐：部分仓库维持高量级 issue 讨论，另一部分则主要依赖 PR 吞吐量和 Discussions 频道。

---

## 2. 活跃度对比

| 工具 | Issues（活跃/总数） | PRs（24小时内） | Discussions | Releases（24小时内） | 社区互动模式 |
|------|----------------------|----------------|-------------|---------------------|------------------------|
| **Claude Code** | 50 / — | 0 | 未报告 | v2.1.337 | 以 Issues 为中心；Discussions 较少 |
| **OpenAI Codex** | — / — | 10+ 合并 | 5 条活跃 | 13 个 alpha 版本 | PR 驱动；Discussions 活跃 |
| **Gemini CLI** | 50 / — | 32 条总计 | 未报告 | v0.73.0-nightly | Issues + PRs 双高量 |
| **Copilot CLI** | 45 / — | 1 条合并 | 未报告 | 3 个版本（v1.0.121–122-1） | 版本发布驱动节奏 |
| **OpenCode** | 50 / — | ~15+ 进行中 | 0 | v2.4.5 | Issues + PRs 均活跃 |
| **Pi** | 46 / — | ~15+ 进行中 | 1 条活跃 | 无 | Issues + PRs 均衡 |
| **Qwen Code** | — / — | ~10+ 进行中 | 0 | v0.29.4-nightly | PR 驱动；CI 失败占据 Issues 主流 |

> **关于"N/A"与"未报告"的说明：** 部分上游仓库禁用了传统的 Issues 或 PRs 追踪器，将所有社区互动迁移至 Discussions。当日数据显示，七款工具均维持了活跃的 Issues 和 PRs 频道，因此本报告期无需使用"N/A"标注。

---

## 3. 功能方向共性

以下需求在三个及以上工具社区中反复出现，表明这些是整个生态系统的共性痛点：

### 身份认证现代化

| 工具 | 证据 |
|------|----------|
| Claude Code | #84862 — Passkey/WebAuthn 登录（253  👍，57 条评论） |
| Copilot CLI | #5611 — macOS 上 Microsoft Entra 键盘输入损坏；#4378 — GHEC 数据主权失败 |
| Gemini CLI | `workspaceIndependent` MCP 标志；认证配置传播 |
| OpenCode | #48991 — 可配置模型回退；#59387 — 免费层认证/使用失败 |

**跨工具信号：** 每款工具都在应对认证复杂性。多账号工作流、Passkey 普及，以及会话级别的凭证作用域是普遍诉求。差异在于紧迫程度：Claude Code 用户已为 Passkey 动员了 250+ 投票，而其他工具则将认证问题作为 bug 修复附带处理。

### 子代理与多代理可靠性

| 工具 | 证据 |
|------|----------|
| Claude Code | #113588 — 侧会话被禁止写入 `.claude/`；#89785 — 多账号支持 |
| Gemini CLI | #22323 — 子代理在 MAX_TURNS 时报 GOAL；#21968 — 模型未能自主调用 skills |
| Copilot CLI | #105099 — 嵌套子会话的受信任会话；会话归档/恢复（#3518，12 👍） |
| OpenCode | #27110 — 并行子代理并发上限（45 👍，赞同数最高的功能请求） |
| Qwen Code | Managed Agent 门控在 28+ 测试中失败；handoff 稳定性待推进 |

**跨工具信号：** 子代理现已升级为一等公民，但可靠性参差不齐。三大核心问题是：（1）恢复状态误报（达到限制却显示成功）；（2）嵌套会话间的权限传播；（3）无限制并行耗尽资源。OpenCode 的可配置子代理并发上限（45 👍）极可能代表了各工具的普遍诉求。

### Windows 平台对等性

| 工具 | 证据 |
|------|----------|
| Claude Code | #113588、#102613、#82886 — 权限、窗口拖拽、TUI 鼠标选中方面的回归 |
| Codex | #62722 — 重启失败；#35940 — 沙箱泄漏 lsass；#34061 — 子代理磁盘占用 |
| Gemini CLI | #30516 — WSLg 图片粘贴修复；CRLF 规范化；node-pty 多阶段 Docker 构建 |
| Copilot CLI | #4683 — PowerShell ConstrainedLanguage 错误；#4468 — extension-host 进程泄漏 |
| OpenCode | ripgrep 权限抑制；请求队列stall序列化 |
| Pi | #9129 — bash timeout 孤儿进程；#12749 — MCP stdio 服务在 Windows 上永不回收 |
| Qwen Code | #19131 — pull_request_target 工作流失败；Managed Agent 门控不稳定 |

**跨工具信号：** Windows 代表了生态中平台体验最碎片化的区域。每款工具都有独特但重叠的 Windows 问题：进程生命周期泄漏、权限模型冲突、终端渲染差异，以及 CI/CD 集成缺口。这是跨工具一致性和持续性最高的单个痛点。

### Token 效率与上下文管理

| 工具 | 证据 |
|------|----------|
| Claude Code | Mod 面板滚动优化；可点击的文件路径减少冗余导航 |
| Gemini CLI | #19561 — 审慎提取（Tactful Extraction）实现 token 节约型读取；AST 感知文件读取调研 |
| OpenCode | 技能描述不暴露给模型目录（稳定默认值）；精简的网页搜索指令 |
| Qwen Code | #13113 — 256 MiB 转录本上限；file_history_snapshot 的 O(N²) 增长 |

**跨工具信号：** Token 经济性已上升为一线工程问题。工具们正在收敛于精准文件读取（AST 感知、按方法边界）、提示词卫生（剥离描述、精简提示），以及转录本生命周期管理（归档、压缩、硬上限）。

### 插件与扩展生态

| 工具 | 证据 |
|------|----------|
| Claude Code | `/plugin install <git 地址>` — 直接从 git 仓库安装 |
| Gemini CLI | #20079 — 符号链接 agents 无法识别；MCP 服务重连韧性 |
| Copilot CLI | HTTPS ZIP 插件安装带 SHA-256 校验；插件 OTel 溯源 |
| OpenCode | V2 TUI composer 对插件不可访问；Web UI 中的 MCP 工具可见性 |

**跨工具信号：** 插件安装体验正在成熟（git URL、ZIP 压缩包、版本校验），但插件与核心 UI/APIs 的集成深度仍显不足。访问内部状态（TUI composer、MCP 工具输入输出）的插件 API 面是反复出现的缺口。

---

## 4. 差异化分析

| 维度 | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|------|-------------|-------------|-----------|------------|----------|-----|-----------|
| **核心差异化** | Anthropic 模型集成 + mod 系统 | SDK 广度 + 企业托管能力 | Google 模型生态 + MCP 优先 | GitHub 集成 + 组织策略 | 开源中立 + 广泛 provider 支持 | 开发者体验 + CLI 优先 | 阿里/通义模型支持 + 端到端测试 |
| **目标用户** | 偏好 Anthropic 模型的开发者；插件作者 | 需要托管+本地选项的企业团队 | Google Cloud 用户；MCP 原生工作流 | GitHub Enterprise 组织 | provider 无关的开发者；开源贡献者 | CLI 深度用户；终端优先工作流 | 使用通义/阿里云的团队；E2E 验证工作流 |
| **子代理方案** | 侧会话共享上下文 | 带故障门控的 Managed Agent | Codebase Investigator 子代理；skill 调用 | Extension-host 子进程模型 | 实验性并发上限 | 持久运行时；AgentSession 支持 | 带容错测试的 Managed Agent |
| **认证模型** | 账号作用域，迫切需要多账号支持 | 逐 provider + Guardian 策略执行 | API key + MCP 服务认证 | 组织级 Entra/SAML | 模型回退 + 免费层问题 | Extension 生命周期认证钩子 | GitHub OAuth + provider token |
| **插件生态** | Mods 提供 TUI/Markdown/UI APIs | Agent Plugins 1.0 含 `.instructions.md` | Skill 发现 + MCP 服务注册表 | Marketplace ZIP + OTel 插件追踪 | V1 插件兼容缺口 | Extension 重注册生命周期 | Managed 外部 Workspace Skills |
| **发布节奏** | 稳定版；中速迭代 | 48 小时 13 个 alpha 版本（冲刺模式） | 以 nightly 为主；v0.73 里程碑 | 24 小时 3 个版本（快速补丁节奏） | 稳定版 + nightly | 发布节奏不明确 | nightly + CI 驱动的稳定性问题 |

**核心差异化详析：**

**Claude Code** 的差异化主要来自 mod 系统——允许开发者通过自定义 UI、提示词和键盘处理程序扩展 CLI。社区对 Passkey 和多账号支持的集中关注表明其用户群以注重安全性和身份灵活性的高级用户为主。Desktop 应用产生了不成比例的 issue 量，暗示 CLI 原生用户和 GUI 原生用户有着截然不同的痛点画像。

**OpenAI Codex** 是最具企业导向的工具，具备 Guardian 策略执行、MCP 服务生命周期管理，以及受保护操作的审批工作流。13 个 alpha 版本的冲刺节奏表明团队处于高强度功能集成模式。浏览器使用升级（0.3.0 支持 iframe 处理）标志着对网页自动化工作流的投入。

**Gemini CLI** 是最 MCP 原生的工具——每项功能似乎都围绕 MCP 服务集成设计视角展开（workspaceIndependent 标志、带 tool_call_id 的 before/after 工具钩子、按线程选择搜索后端）。Codebase investigator 子代理和 AST 感知文件读取调研表明其投入方向是代码理解而非单纯代码生成。

**Copilot CLI** 通过 GitHub 组织集成实现差异化——企业管理员策略、托管设置、GHEC 数据主权支持。24 小时内三个版本（v1.0.121–122-1）展现了反应式补丁模式。带 OTel 溯源的插件系统满足了企业可观测性需求。

**OpenCode** 占据 provider 中立的开源 niche。其最独特的特性是实验性子代理并发上限（响应社区诉求）、TUI composer 可扩展性（开发者面 API 缺口）和跨平台对等性工作。440 条评论的免费层 issue（#59387）表明有大量免费/轻度用户群体，其诉求有别于其他用户。

**Pi** 是最注重开发者体验的工具，具备 Rust 写的会话扫描器、macOS/BSD 的和弦进程锁，以及对 MCP 服务生命周期的精细控制。托管设置功能（管理员控制的全系统配置）在个人和企业用例之间架起了桥梁。CLI 优先的设计理念体现在对 GUI 依赖的最小化上。

**Qwen Code** 通过阿里/通义模型集成和自动化测试基础设施的厚重投入实现差异化（Managed Agent 故障门控、E2E 测试套件）。CI 可靠性危机（Managed Agent 门控在 28+ 测试中失败）既是痛点也是其宏大自动化验证目标的证据。E2E 测试导向表明其目标用户是需要高可靠性的大规模代码生成团队。

---

## 5. 社区势能与成熟度

### 高动能仓库

**OpenAI Codex** — 48 小时内 13 个 alpha 版本、10+ PR 合入、5 条活跃 Discussions，功能覆盖面广（MCP、TUI、Docker、OTel、企业 BYOK）。按版本数量计，这是迭代最快的仓库。Discussion 生态也最活跃，社区自发构建的工具（DDK mesh、Memlayer、Siftelo）正在有机涌现。

**Gemini CLI** — PR 总计 32 条，包含大量架构工作（Docker 多阶段构建、AST 感知工具调研、WSL2 剪贴板修复）。Codebase investigator 子代理和 schemaToType 修复表明在代码理解能力上的深度投入。

**Qwen Code** — 尽管 CI 不稳定，仍有 10+ PR 进行中，涵盖多代理协作、provider 扩展和性能优化。Managed Agent 故障门控测试框架在生态中独树一帜。

### 稳定节奏仓库

**Claude Code** — 过去 24 小时无 PR，但发布了含重要功能的稳定版（v2.1.337）。社区参与集中在 issues（Passkey 获 253 👍）而非 Discussions 或快速 PR 吞吐。这表明了一种更成熟、稳版本导向的开发模式。

**Copilot CLI** — 24 小时内三个版本，采用反应式补丁模式。CI 驱动的 issue 生成（自动化"主 CI 失败"issue）表明高自动化程度但功能开发相对聚焦，主要围绕认证、MCP 和终端渲染展开。

### 社区深度对比

| 工具 | Issue 参与度 | PR 多样性 | Discussion 生态 | 独特的社区信号 |
|------|-----------------|--------------|---------------------|--------------------------|
| **Claude Code** | 单 issue 赞同最高（253 👍） | 低（0 条 PR） | 稀少 | Passkey 诉求；Desktop 应用关注度 |
| **OpenAI Codex** | Issues/Discussions 均衡 | 高 | 丰富（DDK、Memlayer、Siftelo） | 多代理网格；handoff 忠诚度 |
| **Gemini CLI** | PR 驱动为主 | 非常高 | 稀少 | AST 感知工具；MCP 优先设计 |
| **Copilot CLI** | 中等 | 非常低（1 条 PR） | 稀少 | 组织策略；托管设置 |
| **OpenCode** | 高（子代理上限 45 👍） | 高 | 稀少 | 开源中立；免费层诉求 |
| **Pi** | 中等 | 高 | 1 条讨论 | 开发者体验；Windows 对等性 |
| **Qwen Code** | CI 失败主导 | 高 | 稀少 | E2E 测试；阿里生态 |

---

## 6. 趋势信号

### 1. 多代理编排已是标配——可靠性尚未到位

每款工具都已引入子代理或并行会话能力，但可靠性基础设施在整个行业都还不够成熟。子代理在 MAX_TURNS 时误报成功（Gemini CLI）、侧会话失去写入权限（Claude Code）、并行子代理耗尽资源（OpenCode）。社区诉求集中在：并发上限、恢复语义和跨代理层级的权限传播。**集成多代理工作流的开发者应预期会遇到边界情况，并在工具稳定之前自行构建防护栏。**

### 2. Windows 是新的"Linux 正常运行"问题

七款工具中有六款存在显著的 Windows 专属问题：进程泄漏、权限冲突、TTY/ConPTY 渲染、CRLF 处理和沙箱生命周期 bug。这与 Docker 和 WSL 采用时期 Linux-on-Windows 的历史摩擦如出一辙。**在 Windows 开发环境上标准化的团队应仔细评估工具支持情况——七款工具的 Windows 体验均显著落后于 macOS/Linux 对等性。**

### 3. 插件生态正在成熟但 API 面深度不足

插件安装体验正在收敛（git URL、ZIP 压缩包、版本校验），但核心 UI 和工作流组件的扩展 APIs 不一致。Claude Code 的 mod 系统、Gemini CLI 的 MCP 钩子、Copilot CLI 的 OTel 插件追踪，以及 OpenCode 无法访问的 TUI composer 都反映了同一个底层缺口：**插件作者无法深入触及宿主应用的状态来构建真正集成的体验。**

### 4. Token 经济是一线工程问题

从"上下文窗口作为无限资源"到"token 高效工作流作为功能特性"的转变在各工具中都有体现。AST 感知文件读取（Gemini CLI）、技能描述剥离（OpenCode）、精简搜索指令（OpenCode）、转录本归档/压缩（Qwen Code、Copilot CLI）都反映了同一经济现实。**开发者应预期工具将日益将 token 使用优化作为竞争差异化方向，"审慎提取"和精准文件读取等特性将成为标准配置。**

### 5. 企业认证是瓶颈

多账号支持诉求（Claude Code）、Entra 认证 bug（Copilot CLI）、GHEC 数据主权失败（Copilot CLI）和免费层不稳定（OpenCode）的集中出现表明，认证基础设施是企业采用的当前限制因素。Passkey/WebAuthn 支持、多账号会话管理和组织级策略传播是最高频诉求。**评估这些工具的企业买家应将认证对等性作为关键评估标准——当前状态差异悬殊，直接影响日常可用性。**

### 6. 社区构建的协调层正在涌现

OpenAI Codex 生态已催生 DDK（对等任务移交）、Memlayer（跨会话证据追踪）和 Siftelo（Git 感知项目移交验证）作为独立社区项目。这种模式——工具局限性催生社区解决方案——表明**对多会话、长期运行、协作式工作流的真实需求尚无任何工具在原生层面满足。**

---

*跨工具分析综合自 2026-12-05 的 GitHub 社区数据。各工具单独 digest 提供了更细致的仓库级细节，可供参考。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping technical terminology natural in Chinese
2. Preserve the Markdown structure exactly (headings, tables, lists, etc.)
3. Keep URLs, link targets, code spans, code blocks, numbers, dates, and identifiers verbatim
4. Keep issue/PR references (#12345) as-is
5. Use natural technical Chinese register
6. Output ONLY the translation, no preamble or fences

Let me translate section by section:

Title: "Claude Code Skills Community Highlights Report" - 翻译成中文
"Repository" - 仓库
"Data Snapshot" - 数据快照
"Analysis Scope" - 分析范围

Section 1: "Top Skills Ranking" - 热门技能排行

Section 2: "Community Demand Trends" - 社区需求趋势

Section 3: "High-Potential Pending Skills" - 高潜力待上线技能

Section 4: "Skills Ecosystem Insight" - 技能生态系统洞察

Let me translate carefully, maintaining the technical Chinese register:

---

# Claude Code Skills 社区亮点报告

**仓库：** [anthropics/skills](https://github.com/anthropics/skills)  
**数据快照：** 2026-12-05  
**分析范围：** 按互动量排名的前 20 个 PR、按评论数排名的前 15 个 Issues

---

## 1. 热门技能排行

以下 PR 代表了最活跃的技能开发讨论。它们当前均为 **OPEN** 状态，表明社区贡献和评审周期正在进行中。


| PR | 技能/组件 | 作者 | 状态 | 关键焦点 |
|----|----------------|--------|--------|-----------|
| [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing` | Pcmhacker-piro | OPEN | **安全修复 (CWE-78)**: 在 `with_server.py` 中消除 `shell=True` 命令注入风险。对测试基础设施的关键加固。 |
| [#2019](https://github.com/anthropics/skills/pull/2019) | `xlsx` | reginaldalfret | OPEN | **公式解析**: 修复工作表作用域定义名称和别名的外部链接检测误报。 |
| [#1792](https://github.com/anthropics/skills/pull/1792) | `docx` | TINGyu123644 | OPEN | **错误处理**: 将 LibreOffice 超时报告为错误并验证输出 DOCX 的修订标记。 |
| [#1730](https://github.com/anthropics/skills/pull/1730) | `academy-guide` | GISWLH | OPEN | **URL 维护**: 用权威 Academy 库链接替换 2 个已失效的文档 URL（已验证 HTTP 200）。 |
| [#1742](https://github.com/anthropics/skills/pull/1742) | `mcp-builder` | Kuldeeep18 | OPEN | **MCP 2.0 兼容性**: 适配重命名的 `streamable_http_client` 模块和更新的报头配置 API。 |
| [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor` | ProofCore-Protocol | OPEN | **Web3 工具**: Solidity/Rust 智能合约静态分析新技能，支持 TON 区块链审计锚定。 |
| [#1703](https://github.com/anthropics/skills/pull/1703) | `md2video-audio` | 70v-Yoyo | OPEN | **内容转换**: 零成本的 Markdown 到 MP4 管道，支持 Marp 幻灯片和 TTS 语音旁白。 |
| [#525](https://github.com/anthropics/skills/pull/525) | `pyxel` | kitao | OPEN | **复古游戏开发**: 用于创建和调试 Pyxel 游戏的技能，支持无头输入驱动运行和帧检查。 |

**值得注意的趋势:** 8 个 PR 中有 6 个是 bug 修复，只有 2 个是新功能提案。该生态系统表现出对可靠性和安全加固的强烈重视。

---

## 2. 社区需求趋势

Issues 讨论揭示了三个主要领域的集中需求：

### 安全与信任 (#492 — 46 条评论，参与度最高)
**Issue:** [社区技能使用 `anthropic/` 命名空间造成信任边界滥用](https://github.com/anthropics/skills/issues/492)  
用户可能授予社区技能提升的权限，却误认为它们是官方技能。这是数据集中最活跃的社区讨论。

### 平台基础设施
- **组织级技能共享** ([#228](https://github.com/anthropics/skills/issues/228), 17 条评论): 请求直接共享链接和共享库。
- **账户管理** ([#1143](https://github.com/anthropics/skills/issues/1143), 7 条评论, 21 👍): 需要更改邮箱以维持工作区连续性。
- **插件去重** ([#189](https://github.com/anthropics/skills/issues/189), 6 条评论): `document-skills` 和 `example-skills` 安装了相同内容。

### 开发者体验
- **触发评估可靠性** ([#556](https://github.com/anthropics/skills/issues/556), 13 条评论): `run_eval.py` 的触发率为 0%——评估框架本身存在问题。
- **并行工作线程 UUID 冲突** ([#1352](https://github.com/anthropics/skills/issues/1352), 6 条评论): 使用 `--num-workers > 1` 时出现系统性的假阴性。
- **上下文窗口耗尽** ([#1487](https://github.com/anthropics/skills/issues/1487), 5 条评论): `claude-api` 技能在单次调用中注入约 156k tokens。

### 提议的新技能方向
- **推理质量门控管道** ([#1385](https://github.com/anthropics/skills/issues/1385), 8 条评论): 任务前校准 → 对抗性审查 → 交付验证。
- **compact-memory** ([#1329](https://github.com/anthropics/skills/issues/1329), 10 条评论): 用于持久化 agent 状态的符号表示法。
- **agent-governance** ([#412](https://github.com/anthropics/skills/issues/412), 6 条评论): 策略执行、威胁检测、信任评分。

---

## 3. 高潜力待上线技能

这些活跃的 PR 代表了基于新颖性和实用价值最有可能合并的新功能：

| PR | 技能 | 作者 | 预估价值 | 链接 |
|----|-------|--------|------------|------|
| `proofcore-contract-auditor` | 智能合约静态分析 + TON 区块链审计锚定 | ProofCore-Protocol | Web3/DeFi 细分领域 | [#1771](https://github.com/anthropics/skills/pull/1771) |
| `md2video-audio` | Markdown 转 MP4 带 TTS 语音旁白 | 70v-Yoyo | 内容创作者 | [#1703](https://github.com/anthropics/skills/pull/1703) |
| `pyxel` | 复古游戏开发框架 | kitao | 游戏开发者、教育 | [#525](https://github.com/anthropics/skills/pull/525) |
| `notion-spec-to-implementation` | 规格转 Notion 任务分解 | mrdesouzaphd-cmyk | 项目管理 | [#1245](https://github.com/anthropics/skills/pull/1245) |
| `quantitative-resume-auditor` | 简历评分/分析 | mrdesouzaphd-cmyk | 人力资源/招聘 | [#1245](https://github.com/anthropics/skills/pull/1245) |
| `scnet-hpc` | HPC 集群 SSH/Slurm 工作流 | lql341 | HPC/学术 | [#1615](https://github.com/anthropics/skills/pull/1615) |

---

## 4. 技能生态系统洞察

**社区最集中的需求在于可靠性加固和评估工具**——46 条评论聚焦安全命名空间信任问题，以及评估框架本身的严重 bug（`run_eval.py` 成功率为 0%），这表明基础技能基础设施的健壮性是生态系统的首要痛点，优先于新功能需求。

---

*报告数据来源为公开 GitHub 数据。所有链接的 issues/PR 均可在 https://github.com/anthropics/skills 访问。*</think>



---

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the markdown structure intact
2. Keep URLs, numbers, issue references (#84862, etc.), version tags, file paths, etc. in their original form
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me translate section by section:

---

# Claude Code Community Digest

## December 5, 2026

---

## Today's Highlights

Claude Code v2.1.337 通过新的 `/plugin install <git address>` 命令实现了从 git 仓库直接安装插件的功能，支持 SSH、HTTPS 或简写 owner/repo 格式。与此同时，社区对 passkey 认证和多账户支持的呼声持续高涨，其中 passkey 功能请求在历经四个月讨论后已获得 253 个 👍。

---

## Releases

### v2.1.337
**发布日期：** 2026 年 12 月 5 日

| 组件 | 变更 |
|-----------|--------|
| **Terminal** | 新增 `/plugin install <git address>` 命令 — 支持 `git@`、`https://` 和 `owner/repo` 格式 |
| **Mod UI** | 为面板容器添加 `overflowY="scroll"` |
| **UI API** | 解绑 `ui.key` 中的组合键 |
| **Progress** | 运行中的 `Progress` 指示器现显示加载动画 |
| **Markdown** | Mod Markdown 内容中的文件路径现已可点击 |

**完整变更日志：** https://github.com/anthropics/claude-code/releases/tag/v2.1.337

---

## Hot Issues

### 1. [FEATURE] Passkey (WebAuthn) sign-in for Claude accounts


**#84862** · `enhancement, area:auth` · 57 条评论 · 253 👍 · [Open](https://github.com/anthropics/claude-code/issues/84862)

> **Why it matters:** This is the highest-voted open issue in the repository. Users want passwordless authentication via passkeys across every Claude Code surface (CLI, Desktop, VS Code extension, Chrome extension). The community sees this as a critical security and usability upgrade, especially for multi-account users who currently juggle multiple credentials.

---

### 2. [FEATURE] Multi-account support and account switching
**#89785** · `enhancement, area:tui, area:auth` · 15 comments · 19 👍 · [Open](https://github.com/anthropics/claude-code/issues/89785)

> **Why it matters:** Power users working across personal, work, and client accounts need seamless switching without repeated re-authentication. This is compounded by issue #102392 noting that the new Projects (beta) feature doesn't sync across accounts, making multi-account workflows even more cumbersome.

---

### 3. [BUG] Alt/AltGr key auto-shows hidden menu bar on Linux Desktop
**#93471** · `invalid` · 11 comments · 4 👍 · [Open](https://github.com/anthropics/claude-code/issues/93471)

> **Why it matters:** On Linux, the Alt/AltGr key (commonly used for IME toggling in non-Latin languages) conflicts with Claude Desktop's hidden menu bar behavior. This is a significant accessibility and internationalization issue affecting users who rely on alternative keyboard layouts.

---

### 4. [BUG] bypassPermissions mode not working in VS Code extension
**#20536** · `bug, has repro, platform:windows, platform:linux, area:security, area:ide, platform:vscode, area:permissions` · 11 comments · 21 👍 · [Closed](https://github.com/anthropics/claude-code/issues/20536)

> **Why it matters:** Users relying on configured `bypassPermissions` for automated workflows are blocked when using the VS Code extension. Every command triggers permission prompts, breaking CI/CD and scripting use cases. The security implications of a permission bypass mechanism failing silently warrant close attention.

---

### 5. [BUG] Code Block Snippet displaying as Inline Code in chat
**#62804** · `bug, platform:macos, area:ide, platform:vscode, area:ui` · 10 comments · 11 👍 · [Closed](https://github.com/anthropics/claude-code/issues/62804)

> **Why it matters:** A rendering bug causes code blocks to display as inline text instead of proper multi-line blocks. This is a formatting issue that breaks the readability of technical discussions, especially when sharing diffs or multi-line code samples.

---

### 6. [BUG] Desktop app: side sessions can no longer Write/Edit anything under `.claude/`
**#113588** · `bug, has repro, platform:windows, regression, area:permissions, area:desktop` · 6 comments · 4 👍 · [Open](https://github.com/anthropics/claude-code/issues/113588)

> **Why it matters:** This is a fresh regression from version 18.19841.1 that breaks session management features. Side sessions are now blocked from writing to seat occupancy files and other `.claude/` internals, indicating an overzealous permission enforcement change.

---

### 7. [Desktop] Activity panel no longer stays pinned with split pane open
**#111239** · `bug, platform:macos, regression, area:desktop` · 6 comments · 15 👍 · [Open](https://github.com/anthropics/claude-code/issues/111239)

> **Why it matters:** Users who rely on the Activity panel (Session Rail) alongside chat transcripts are losing this workflow. The regression particularly impacts users with narrow transcript widths who depend on the pinned view for session navigation.

---

### 8. [BUG] Desktop (macOS): dragging window by top bar often fails
**#102613** · `bug, platform:macos, area:desktop` · 6 comments · 1 👍 · [Open](https://github.com/anthropics/claude-code/issues/102613)

> **Why it matters:** A basic window interaction regression on macOS. The drag failure is inconsistent but frequent, with native apps dragging reliably on the same machine, indicating a Claude Desktop-specific issue.

---

### 9. [FEATURE] Trusted sessions: bypass Allow dialog for nested child sessions
**#105099** · `enhancement, platform:macos, area:permissions, area:desktop` · 6 comments · 15 👍 · [Open](https://github.com/anthropics/claude-code/issues/105099)

> **Why it matters:** Users running automated or chained session workflows need to eliminate permission friction. This feature would enable a "trusted sessions" mode similar to SSH agent forwarding — trusting specific session types to spawn children without interactive prompts.

---

### 10. [Bug] Fullscreen TUI renderer disables mouse text selection
**#82886** · `bug, platform:windows, area:tui` · 6 comments · 7 👍 · [Open](https://github.com/anthropics/claude-code/issues/82886)

> **Why it matters:** On Windows, enabling fullscreen TUI mode breaks mouse-based text selection, which conflicts with clickable prompt features. This undermines workflows that rely on terminal text interaction, particularly in Windows Terminal environments.

---

## Key PR Progress

*No pull requests were merged or opened in the last 24 hours.*

---

## Feature Request Trends

Analyzing the current issue queue reveals several concentrated feature themes:

| Theme | Representative Issues | Demand Signal |
|-------|----------------------|---------------|
| **Authentication & Identity** | #84862 (Passkey/WebAuthn), #89785 (Multi-account), #102392 (Projects sync) | ~300 combined 👍 |
| **Session Management** | #105099 (Trusted sessions), #108145 (Voice alerts on block) | Strong interest |
| **Platform Expansion** | #113919 (Linux ppc64), #79655 (Chrome on WSL), #89223 (WSLg image paste) | Niche but vocal |
| **UI/UX Refinements** | #99530 (Minimizable task chips), #82886 (TUI mouse selection) | Ongoing |
| **Accessibility** | #113257 (Read-aloud in Projects), #93471 (IME/AltGr on Linux) | Critical for affected users |

---

## Developer Pain Points

The issue activity highlights recurring friction for Claude Code power users:

### 1. Authentication Fatigue
Multiple issues stem from auth complexity: token scope mismatches (#113251), OAuth 403 errors on Windows (#93967), and the overarching demand for passkey support (#84862). Users want modern, seamless authentication that doesn't interrupt focused work.

### 2. Regression Velocity
At least **4 active regressions** were reported this cycle:
- `.claude/` write permissions broken for side sessions (#113588)
- Activity panel pinning regressed (#111239)
- Artifact comment wake not arming in 2.1.334 (#113677)
- Window drag failures on macOS (#102613)

### 3. Desktop App Instability
The Desktop app generates disproportionate issue volume across:
- Window management (#102613, #100743)
- Split pane behavior (#111239)
- Auto-updater loops (#111027)
- Permission enforcement (#113588)

### 4. Cross-Platform Gaps
WSL/WSLg workflows remain problematic with:
- Image paste failures (BMP vs PNG path handling) (#89223)
- Chrome extension support still incomplete (#79655)
- Domain allowlist inconsistencies in Cowork mode (#93677)

### 5. Permission Prompt Overload
The combination of #20536 (bypassPermissions failure), #105099 (trusted sessions request), and #101654 (repeated permission popups in Chrome) indicates that the current permission model creates friction for automated and advanced workflows.

---

*Data sourced from [anthropics/claude-code](https://github.com/anthropics/claude-code) · Generated 2026-12-05*</think>



</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through it carefully and translate each section while maintaining all the formatting, technical terms, and structure.

Let me translate section by section:

1. Title
2. Section 1: Today's Highlights
3. Section 2: Releases
4. Section 3: Hot Issues
5. Section 4: Key PR Progress
6. Section 5: Hot Discussions
7. Section 6: Feature Request Trends
8. Section 7: Developer Pain Points
9. Footer

Key things to remember:
- Keep URLs, code, numbers, version tags as-is
- Keep project names, slugs, usernames in original form
- Use natural Chinese technical register
- Preserve all Markdown structure
- No preamble or explanation
- No markdown fences around the whole output

Let me translate now:
</think>


# OpenAI Codex 社区日报 — 2026-12-05

---

## 1. 今日要闻

Codex Rust SDK 在过去 24 小时内连续发布了 13 个 alpha 版本（v0.176.0-alpha.2 至 v0.176.0-alpha.14），向着稳定版目标高速推进。桌面端方面，Windows 回归问题占据社区讨论主流——尤其是快速重启失败和沙盒权限流程问题——同时多个 PR 已合入，带来 TUI 状态栏、Guardian 报告和模型提示词优化等方面的体验提升。

---

## 2. 版本发布

**Rust SDK — v0.176.0-alpha.2 至 v0.176.0-alpha.14（共 13 个版本，2026-12-04/05）**

过去 48 小时内，v0.176.0 分支连续密集发布了一组 alpha 版本。单个版本未附带独立变更日志，但发布频率表明近期 PR 合入工作正在密集进行（详见 §4）。稳定版通道暂无更新记录。

- [github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.14)

---

## 3. 热门 Issue

### 🔴 高优先级 / 高互动量

**#62722 — [Windows] 快速重启失败，提示"Connection for host ID local not found"**
*38 条评论 · 10 👍 · Open · 平台：Windows*
Microsoft Store 版本（build 26.1117.31558）引入回归问题：本地会话处于活跃状态时，Codex 快速重启失败。用户普遍反映需要完全重启应用，影响工作流流畅性。该 Issue 以 38 条评论成为本周期互动量最高的讨论。
🔗 [Issue #62722](https://github.com/openai/codex/issues/62722)

**#62975 — [Windows][ChatGPT Desktop/Work] 权限选择器在第一条消息后消失；Work 主页强制 Cloud/TPP，无 Local 选项**
*37 条评论 · 15 👍 · Open · 平台：Windows 11 Home*
Windows 11 Home 用户在会话中发送第一条消息后，权限选择器静默消失，导致无法切换到 Local 模式。15 👍 使其成为本周期关注度最高的 open Issue 之一。影响订阅层级（ChatGPT Pro）。
🔗 [Issue #62975](https://github.com/openai/codex/issues/62975)

**#34061 — 子代理导致磁盘空间疯狂增长**
*25 条评论 · 6 👍 · Open · 平台：macOS*
子代理会话消耗了不成比例的磁盘空间——报告者的 Codex doctor 报告显示，一台使用频率不高的机器上产生了数 GB 的滚动文件积累。这是一项资源泄漏问题，威胁着长时间运行会话的可用性。
🔗 [Issue #34061](https://github.com/openai/codex/issues/34061)

**#35940 — Windows：`codex sandbox` 每次调用泄漏一个登录会话（lsass 持续膨胀直到重启）**
*23 条评论 · 4 👍 · Open · 平台：Windows 11 Pro*
每次 `codex sandbox` 调用都会生成一个从未被清理的 Windows 交互登录会话，导致 lsass.exe 进程无限膨胀。影响 codex-cli 0.144.3 和 0.146.0。对 Windows CI/开发机器的生产稳定性构成严重威胁。
🔗 [Issue #35940](https://github.com/openai/codex/issues/35940)

**#29922 — 功能请求：一个可被 agent 调用的 `monitor` 工具，用于在后台事件（日志、文件、构建、CI）时唤醒 Codex**
*26 条评论 · 12 👍 · Open · CLI & Desktop*
本周期互动量最高的功能请求（12 👍、26 条评论）。核心诉求：Codex 当前在两次对话之间处于空闲状态，无法对文件变更、日志事件或 CI 流水线信号作出反应。`monitor` 工具将实现事件驱动的非轮询响应式能力——这是一项重要的架构增强。
🔗 [Issue #29922](https://github.com/openai/codex/issues/29922)

**#48894 — 登录失败：workspace 路由发现超时**
*11 条评论 · 12 👍 · Open · 平台：Ubuntu*
影响 Linux 桌面用户的回归问题，导致登录时出现路由发现超时失败。多个版本（包括 stable）均受影响。高 👍 数量表明问题在 Linux 用户群体中有广泛影响。
🔗 [Issue #48894](https://github.com/openai/codex/issues/48894)

### 🟡 值得关注 / 反复出现

**#62442 — GPT-6.2 Astra 未出现在桌面 Codex 用量明细中**
*17 条评论 · 1 👍 · Open · 平台：macOS*
Codex Desktop 用量面板在账单明细中遗漏了 GPT-6.2 Astra 模型，导致用户无法追踪该模型的配额消耗情况。影响 ChatGPT Work 订阅用户。
🔗 [Issue #62442](https://github.com/openai/codex/issues/62442)

**#59686 — 功能请求：UNKNOWN 结果后重新协调原始 MCP 分发与一次性 Guardian 授权**
*17 条评论 · 0 👍 · Open · CLI*
当受保护的一次性 MCP 写入以一种无法被观察的方式完成时，Codex/Guardian 可能因先前的授权已被消耗而拒绝后续操作。该功能请求寻求为 UNKNOWN 状态提供显式的重试或重新协调路径。
🔗 [Issue #59686](https://github.com/openai/codex/issues/59686)

**#22860 — macOS 上的 Codex Desktop 在响应生成过程中生成的文本闪烁**
*9 条评论 · 6 👍 · Open · 平台：macOS*
macOS 桌面应用中，助手回复文本在流式输出过程中存在视觉上的刷新/重渲染，造成阅读体验不舒适。尽管评论数量适中，但 6 👍 表明用户实际感受较为强烈。
🔗 [Issue #22860](https://github.com/openai/codex/issues/22860)

**#29370 — 被阻塞的目标在用户恢复并由 agent 继续工作时不会重新转为活跃状态**
*5 条评论 · 4 👍 · Open · App*
用户手动阻塞的目标在用户解除阻塞并明确恢复后，在视觉和程序层面仍然保持阻塞状态。UI 页脚持续显示"Goal blocked"，恢复目标控件行为异常。
🔗 [Issue #29370](https://github.com/openai/codex/issues/29370)

---

## 4. 重要 PR 进展

| # | PR 标题 | 影响 |
|---|---|---|
| **#65817** | 将文件-backed 工具音频转录纳入 Guardian 上下文 | Guardian 审查日志现在可以捕获来自文件-backed 音频工具输出的转录内容，填补了报告盲区。 |
| **#65816** | 在 TUI 状态栏中显示已暂存 Cloud 模型选择 | TUI 状态栏现在即时反映暂存的模型和推理投入，并同步更新终端标题和状态栏 JSON。 |
| **#65815** | 允许 app-server 客户端按线程选择 Web 搜索后端 | 新的实验性参数 `useSearchMcp` 在 `thread/start`、`thread/resume` 和 `thread/fork` 接口上开放，使客户端能够精细控制搜索路由。 |
| **#65812** | 默认从模型可见目录中省略技能描述 | `omit_skill_descriptions` 升级为稳定功能并默认启用，通过剔除描述（保留名称和文件路径）来减少提示词载荷大小。 |
| **#65811** | 默认使用精简的独立 Web 搜索指令 | 精简非选中模型的 `web.run` 描述，减少 token 开销，同时为显式选中的模型保留完整提示。 |
| **#65810** | 允许已注册托管网关的账户使用经审批的推理提供商 | 管理员现在可以同时提供第三方推理提供商（连同已注册的托管网关一起用于策略下发）—— 解锁了企业 BYOK 部署场景。 |
| **#65808** | 将 TUI 转录历史编辑移入 `ThreadView` | 重构 TUI 状态管理：选中的对话小组件、转录内容、滚动缓冲区和展示状态现在集中在一个 `ThreadView` 中，降低顶层耦合。 |
| **#65807** | 在生命周期事件和历史记录中保留客户端 turn ID | Turn 生命周期记录现在携带调用方提供的 `client_turn_id`，使记录中的 turn 在恢复后能够可靠地与原始请求匹配。 |
| **#65786** | 支持 Windows 插件检出的长 Git 路径 | 在 Windows Git 调用时传入 `-c core.longpaths=true`，解决了插件仓库在 `CODEX_HOME` 下因 Windows `MAX_PATH` 限制而检出失败的问题。 |
| **#65782** | 允许在指标标签值中使用冒号 | 模型标识符如 `provider:model:rev`（含冒号）现在被接受用于指标标签，实现了会话遥测中完整的模型限定符。 |

---

## 5. 热门讨论

### 💡 创意点子

**#65704 — 在 Codex CLI 跨版本升级时保留底部"Worked for"完成时间戳**
*0 条评论 · 1 👍 · 作者：Shero7777777-cpu*
请求将 Codex CLI 输出末尾显示的工作耗时和完成时间戳（如 `Worked for 54s • 12:47`）作为稳定 UI 元素在版本升级时保留。目前该信息可能在升级后丢失或被重新格式化。
🔗 [Discussion #65704](https://github.com/openai/codex/discussions/65704)

### 🛠️ 作品展示

**#64655 — DDK Session Mesh：跨 Codex 会话的点对点任务交接与评审**
*2 条评论 · 1 👍 · 作者：qdxiao*
DDK 是一个第三方框架，使现有 Codex 会话能够递归地将任务委托给对等节点并逐级评审结果。人类向一个会话分配目标，该会话选取合适的对等节点处理子任务并仅传递相关上下文。代表了一种多 agent 协作的新兴模式。
🔗 [Discussion #64655](https://github.com/openai/codex/discussions/64655)

**#63534 — Memlayer v0.4.0-beta.1 为 Codex 添加跨会话源码溯源能力**
*1 条评论 · 1 👍 · 作者：chilayt*
Memlayer v0.4.0-beta.1 为 Codex 和 stdio MCP 客户端提供了证据工作流。当问题跨越多个历史会话时，Memlayer 检索原始源码摘录并附带引用；agent 选择相关证据。作为 Codex 之上的社区构建的记忆/检索层值得关注。
🔗 [Discussion #63534](https://github.com/openai/codex/discussions/63534)

**#65732 — Siftelo — 在恢复工作前对照 Git 检查项目交接文档**
*0 条评论 · 1 👍 · 作者：MdAbdurRazzaq*
Siftelo 是一个免费开源 CLI，用于对照 Git 仓库状态检查 Markdown 格式项目交接文档，在 AI 编程 agent 之间切换时标记过时信息。与 Codex 协作构建，聚焦于长线项目中的交接保真度问题。
🔗 [Discussion #65732](https://github.com/openai/codex/discussions/65732)

**#65702 — 2026 Codex 年度数字与图表**
*0 条评论 · 1 👍 · 作者：4thwithme*
来自 showoffer.tech 的社区分析文章，提供 Codex 月度活动图表和年度同比数据，对社区 Adoption 趋势有一定参考价值。
🔗 [Discussion #65702](https://github.com/openai/codex/discussions/65702)

---

## 6. 功能需求趋势

综合 Issues 和 Discussions 的信号，以下功能方向在社区中需求最为活跃：

| 趋势 | 证据 | 优先级 |
|---|---|---|
| **后台事件监控**（`monitor` 工具） | Issue #29922（26 条评论，12 👍）—— 事件驱动的 Codex，无需轮询 | 🔴 高 |
| **Windows 稳定性与会话生命周期管理** | Issues #62722、#62975、#35940、#34061 —— 会话泄漏、快速重启失败、权限 UI 回归 | 🔴 高 |
| **按线程选择搜索后端** | PR #65815 已合入；用户侧暴露和文档仍需跟进 | 🟡 中 |
| **MCP 一次性授权恢复机制** | Issue #59686 —— 需为未知 MCP 结果提供重试/重新协调路径 | 🟡 中 |
| **跨会话记忆与证据溯源** | Discussions #64655、#63534 —— 社区构建的会话互操作和源码引用工具 | 🟡 中 |
| **项目/云工作区一级分组** | Issue #58364 —— 统一的 Cloud/Local 项目侧边栏，含图标和命名分组 | 🟡 中 |
| **斜杠菜单中的技能列表** | Issue #63957 —— 在 `/` 自动补全菜单中显示已启用的本地和项目技能 | 🟢 新兴 |
| **用量透明度 / 账单明细** | Issue #62442 —— 用量面板缺失模型导致订阅信任受损 | 🟢 新兴 |

---

## 7. 开发者痛点

过去 24 小时的 issues、PRs 和讨论中，最集中的不满集中在四个主题：

1. **Windows 沙盒与会话生命周期** — `codex sandbox` 命令泄漏 Windows 登录会话（lsass 膨胀），快速重启失败提示"Connection for host ID local not found"，权限选择器在第一条消息后消失。这些都是影响日常使用可靠性的回归问题。

2. **子代理资源消耗** — 子代理导致的磁盘占用被描述为"疯狂"（#34061），子代理会话间的模型上下文继承可能远早于预期耗尽用量配额（#64133）。长时间运行的多 agent 会话缺乏足够的资源保护机制。

3. **Linux 桌面体验差距** — Ubuntu 上的登录失败（workspace 路由发现超时，#48894）表明 Linux 桌面版在稳定性上落后于 macOS/Windows。

4. **跨会话连续性和交接** — Siftelo 和 DDK 等社区工具的出现恰恰说明 Codex 缺乏内置的可靠项目交接、跨会话上下文共享和 Git 感知状态验证机制。管理长线项目或多 agent 工作流的开发者只能自行拼凑解决方案。

---

*日报数据来源：github.com/openai/codex 公开数据 · 2026-12-05*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, version tags, file paths as-is
4. Keep issue/PR references like #12345 as-is
5. Use natural technical Chinese register

Let me translate section by section:

Title: "Gemini CLI Community Digest — 2026-12-05"
-> "Gemini CLI 社区速报 — 2026-12-05"

Section 1: Today's Highlights
-> 今日要闻

Section 2: Releases
-> 版本发布

Section 3: Hot Issues
-> 热门议题

Section 4: Key PR Progress
-> 重要 PR 进展

Section 5: Hot Discussions
-> 热门讨论

Section 6: Feature Request Trends
-> 功能需求趋势

Section 7: Developer Pain Points
-> 开发者痛点

Let me translate the content:

"Today's Highlights" section:
- "The v0.73.0-nightly.20261205 release ships a major Docker refactor that ships a bundled CLI on a clean multi-stage Node 22 runtime, eliminating workspace tarballs and reducing container footprint. Meanwhile, the community is actively addressing critical agent reliability issues—including subagent recovery after MAX_TURNS and generalist agent hangs—while dependency maintenance continues with 65+ npm updates."
-> v0.73.0-nightly.20261205 版本带来了重大的 Docker 重构，通过多阶段 Node 22 运行时发布打包好的 CLI，移除了 workspace tarball，缩减了容器体积。与此同时，社区正在积极解决关键智能体可靠性问题——包括 MAX_TURNS 后的子智能体恢复和通用智能体挂起——同时依赖维护仍在推进，已更新 65+ 个 npm 包。

"Releases" section:
- The table content is mostly technical terms that stay as-is or minimal translation needed.

"Hot Issues" section:
- Translate issue titles to natural Chinese
- Keep all technical identifiers as-is
- Translate descriptions to natural Chinese

"Key PR Progress" section:
- Translate PR titles to natural Chinese
- Keep status, size, and identifiers as-is

"Feature Request Trends" section:
- Translate theme names and descriptions naturally

"Developer Pain Points" section:
- Translate numbered items naturally

Let me produce the final output now.
</think>


# Gemini CLI 社区速报 — 2026-12-05

---

## 1. 今日要闻

**v0.73.0-nightly.20261205** 版本带来了重大的 Docker 重构，通过多阶段 Node 22 运行时发布打包好的 CLI，移除了 workspace tarball，缩减了容器体积。与此同时，社区正在积极解决关键智能体可靠性问题——包括 MAX_TURNS 后的子智能体恢复和通用智能体挂起——同时依赖维护仍在推进，已更新 65+ 个 npm 包。

---

## 2. 版本发布

| 版本 | 概要 |
|---------|---------|
| **v0.73.0-nightly.20261205.g8ba1fdb29** | 重构为 3 阶段 Dockerfile，发布 esbuild 打包产物与预编译 `@lydell/node-pty` 原生模块，而非完整的 `node_modules`。同时包含 workspace 依赖更新和 sandbox 运行时版本锁定。 [[#30630](https://github.com/google-gemini/gemini-cli/pull/30630)] [[#30601](https://github.com/google-gemini/gemini-cli/pull/30601)] |

---

## 3. 热门议题

| # | 议题 | 优先级 | 评论 | 重要性 |
|---|-------|----------|----------|----------------|
| #22323 | [MAX_TURNS 后子智能体恢复被报告为 GOAL 成功](https://github.com/google-gemini/gemini-cli/issues/22323) | P1 | 14 | `codebase_investigator` 子智能体在达到最大轮次仍未完成分析时，仍报告 `status: "success"` 和 `Termination Reason: "GOAL"`。这掩盖了失败，导致静默数据丢失。 |
| #21409 | [通用智能体挂起](https://github.com/google-gemini/gemini-cli/issues/21409) | P1 | 8 | 当 Gemini CLI 交由通用智能体处理时，会无限挂起——即使执行文件夹创建等简单操作也不例外。存在 workaround 但影响可用性。 |
| #19873 | [零依赖 OS 沙箱化与执行后意图路由](https://github.com/google-gemini/gemini-cli/issues/19873) | P2 | 9 | 提出利用 Gemini 3 原生 bash 亲和力减少依赖，同时通过更智能的 OS 沙箱化提升安全性和用户体验。 |
| #21968 | [Gemini 不够主动使用 skills 和子智能体](https://github.com/google-gemini/gemini-cli/issues/21968) | P2 | 7 | 尽管存在自定义 skills（如 `gradle`、`git`），模型很少自主调用它们，需要用户显式指令。 |
| #22745 | [AST 感知的文件读取、搜索与映射](https://github.com/google-gemini/gemini-cli/issues/22745) | P2 | 7 | 调研 AST 感知工具能否减少轮次、降低 token 噪音，并为方法边界读取和代码库导航提供更高精度。 |
| #22267 | [浏览器智能体忽略 settings.json 覆盖配置](https://github.com/google-gemini/gemini-cli/issues/22267) | P2 | 5 | 浏览器智能体完全忽略全局或项目级 `settings.json` 中的配置覆盖（如 `maxTurns`）。 |
| #24246 | [工具数 > 128 时报 400 错误](https://github.com/google-gemini/gemini-cli/issues/24246) | P2 | 3 | 当可用工具超过约 128 个时，Gemini CLI 抛出 400 错误，缺少智能工具作用域划分。 |
| #22186 | [get-shit-done 输出钩子导致崩溃](https://github.com/google-gemini/gemini-cli/issues/22186) | P1 | 3 | 在 get-shit-done 输出钩子的最终摘要打印阶段崩溃，可在多个会话中复现。 |
| #21983 | [浏览器子智能体在 Wayland 下失败](https://github.com/google-gemini/gemini-cli/issues/21983) | P1 | 4 | 浏览器子智能体在 Wayland 环境下失败，即使执行未完成也显示 `Termination Reason: GOAL`。 |
| #20079 | [符号链接智能体无法识别](https://github.com/google-gemini/gemini-cli/issues/20079) | P2 | 5 | `~/.gemini/agents/filename.md` 符号链接无法被识别为子智能体，限制了智能体管理的灵活性。 |

---

## 4. 重要 PR 进展

| # | PR | 状态 | 规模 | 概要 |
|---|-----|--------|------|---------|
| #29859 | [在任务树中显示正在执行的子智能体工具调用](https://github.com/google-gemini/gemini-cli/pull/29859) | ✅ Closed | S | 修复子智能体工具调用在执行期间从任务树消失的问题，保留非根调度器更新的 `executing` 状态。 |
| #30601 | [Docker: 在干净的多阶段 Node 22 运行时上发布打包好的 CLI](https://github.com/google-gemini/gemini-cli/pull/30601) | ✅ Closed | M | 重构 Dockerfile 为 3 阶段，发布 esbuild 打包产物与预编译 `node-pty`，而非完整的 `node_modules`。 |
| #30628 | [npm 依赖更新: 65 项](https://github.com/google-gemini/gemini-cli/pull/30628) | Open | XL | 大规模依赖刷新，包含 `simple-git`、`@octokit/rest` 和 `@vitest` 等包。 |
| #30516 | [修复 WSL2 上的图片粘贴 (WSLg 剪贴板 + BMP 回退)](https://github.com/google-gemini/gemini-cli/pull/30516) | Open | L | 通过检测 `/mnt/wslg` 判断 WSLg 并添加 BMP 格式回退，修复 WSL2 Ubuntu 上 `Alt+V` 图片粘贴失败问题。 **寻求贡献者。** |
| #30535 | [在非交互模式下支持 /skill-name](https://github.com/google-gemini/gemini-cli/pull/30535) | Open | L | 在非交互模式下启用 `/skill-name` 激活及可选任务参数，补全技能激活功能缺口。 **寻求贡献者。** |
| #30491 | [在 BeforeTool 和 AfterTool 钩子中包含 tool_call_id](https://github.com/google-gemini/gemini-cli/pull/30491) | Open | S | 在钩子输入中添加 `tool_call_id`，实现可靠的 before/after 事件配对，不再依赖到达顺序。 |
| #30489 | [规范化 write_file diff 中的 CRLF 行尾](https://github.com/google-gemini/gemini-cli/pull/30489) | Open | M | 通过规范化 `\r\n` 为 `\n` 修复 Windows 上的 diff 计算问题，同时保留原始内容用于行尾检测。 |
| #30496 | [检查点恢复失败时保留历史记录](https://github.com/google-gemini/gemini-cli/pull/30496) | Open | M | 在检查点恢复失败时阻止 CLI 重放，保持当前 UI 和模型历史完整。 |
| #30609 | [在会话删除时传播非 ENOENT 错误](https://github.com/google-gemini/gemini-cli/pull/30609) | Open | M | 通过正确传播 `EACCES`/`EPERM` 等错误修复删除会话时的静默失败。 |
| #30594 | [更新 workspace 依赖和 sandbox 运行时版本](https://github.com/google-gemini/gemini-cli/pull/30594) | ✅ Closed | M | 同步 `package-lock.json`、workspace overrides 和 `NOTICES.txt` 以保持一致性。 |

---

## 5. 热门讨论

*此数据源未提供讨论数据。*

---

## 6. 功能需求趋势

跨议题汇总的最受期待改进方向：

| 主题 | 描述 | 关键议题 |
|-------|-------------|------------|
| **AST 感知工具** | 用 AST 分析替代朴素的文件读取和 grep，实现精准、节省 token 的操作 | #22745, #22746, #22747, #19561 |
| **子智能体可靠性** | 改进子智能体恢复、调用感知和轨迹可见性 | #22323, #21968, #22598, #21763 |
| **浏览器智能体增强** | 添加会话接管、锁恢复和 settings.json 合规性 | #22232, #22267, #21983 |
| **技能和子智能体发现** | 启用基于符号链接的智能体、本地智能体后台和 settings.json 发现 | #20079, #22741, #18285 |
| **Token 效率** | 通过"体贴式提取"和更智能的工具作用域减少上下文膨胀 | #19561, #24246 |
| **OS 和平台兼容性** | 改进 WSL2、Wayland 及跨平台剪贴板/文件处理 | #30516, #21983 |

---

## 7. 开发者痛点

社区最常反馈的困扰集中在：

1. **智能体可靠性**: 子智能体恢复误报（达到 MAX_TURNS 但显示 GOAL 成功）、通用智能体挂起，以及浏览器子智能体在非 X11 平台上失败。

2. **配置缺口**: 浏览器智能体忽略 `settings.json` 覆盖配置，符号链接的智能体文件无法被识别——限制了定制能力。

3. **工具作用域管理**: 作用域内工具超过 128 个时报 400 错误，以及模型在随机目录而非指定 workspace 创建临时脚本。

4. **Token 浪费**: 大文件读取"大水漫灌"式上下文（每轮约 36.6k baseline tokens），缺少方法边界读取的精准提取。

5. **构建和依赖摩擦**: npm 12 远程 tarball 限制和 Windows 上 CRLF 行尾问题导致 CI 失败。

---

*本速报数据来源于 [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)，数据日期 2026-12-05。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me analyze the content and translate it while following the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate this carefully:

---

# GitHub Copilot CLI 社区速递

## 2026-12-05

---

## 今日要闻

Copilot CLI 团队在过去 24 小时内发布了三个版本，**v1.0.122-1** 是本次的重头戏，引入了新的组织级全授权模式（必须启用沙箱强制执行）并将 **Browser Use 升级至 0.3.0**，改善了 iframe 和截图处理能力。社区反馈依然活跃，共有 45 个活跃 issue，同时关于远程 CLI 挂起和内存泄漏的关键会话管理问题（#5577）已被关闭。

---

## 版本更新

### v1.0.122-1 (2026-12-04)
**新增功能：**
- 组织现在可以启用全授权模式（仅强制执行沙箱），外部工具则另行授权

**改进：**
- Browser Use 升级至 0.3.0，prompt 中现包含浏览器配置文件名，iframe 和截图处理更加可靠，修复了后退/前进导航问题

### v1.0.122-0 (2026-12-04)
**新增功能：**
- MCP 配置中新增 `workspaceIndependent: true` 标志，使符合条件的本地 MCP 服务器工具能够更快地在不同工作区中共享使用


- 新增 `COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES` 环境变量，支持本地 OpenTelemetry 导出时按文件大小自动轮转（归档文件不会自动删除）

### v1.0.121 (2026-12-04)
**新增功能：**
- `/settings` 中新增 `transparentBackground` 设置，使用 GitHub 主题时可保留终端背景和透明度
- 支持从 HTTPS ZIP 归档安装 Marketplace 插件，可选启用 SHA-256 校验
- 改进了后续问题的展示机制

---

## 热门 Issue

### 1. [仅提问交互的 /ask 模式请求](https://github.com/github/copilot-cli/issues/92)
**作者：** jcubic | **评论：** 9 | **👍：** 10

用户需要 `/ask` 命令来查询 LLM，同时避免触发代码编辑或终端命令执行。当前 Copilot 始终以 Agent 模式运行，导致难以在不产生副作用的情况下获取答案。这是目前开放状态下呼声最高的功能请求。

### 2. [Agent Plugins 1.0 的 `.instructions.md` 和 `applyTo` 字段被静默忽略](https://github.com/github/copilot-cli/issues/5440)
**作者：** jdeboscker | **评论：** 7 | **👍：** 2

使用 Agent Plugins 1.0.0 格式打包插件时，Copilot CLI 会忽略 `.instructions.md` 文件和 `com.github.copilot/rules/` 中的 `applyTo` frontmatter。这破坏了自定义工作流的基于插件的规则强制机制。

### 3. [macOS 上 Microsoft Entra 登录窗口不响应键盘输入](https://github.com/github/copilot-cli/issues/5611)
**作者：** rmarable-inventivapharma | **评论：** 6 | **👍：** 0

一个影响 macOS 用户的关键认证 bug：通过 `/login` 使用 Entra 组织认证打开的 Microsoft"登录"窗口不接收键盘输入或粘贴命令，用户无法输入凭据，严重影响了企业身份验证流程。

### 4. [远程 CLI 会话切换挂起并伴随内存泄漏和认证日志风暴](https://github.com/github/copilot-cli/issues/5577)
**作者：** haroldrandom | **评论：** 6 | **👍：** 1 | **状态：** 已关闭

从本地 CLI 切换到另一台机器上的远程 Copilot CLI 会话时，出现无响应、持续内存增长直至本地机器不可用，并产生大量认证变更日志。**此问题已关闭**——可能已在近期版本中修复。

### 5. [PowerShell ConstrainedLanguage 模式产生虚假错误](https://github.com/github/copilot-cli/issues/4683)
**作者：** Lerri-Cofannos | **评论：** 5 | **👍：** 1

在启用了 AppLocker 或 WDAC 强制 PowerShell ConstrainedLanguage 模式的 Windows 机器上（企业环境中常见），每个 shell 命令都

会发出 `$host.SetShouldExit()` 错误。这会产生大量噪音输出，降低托管企业环境中的开发者体验。

### 6. [能够解档/恢复已归档的项目会话](https://github.com/github/copilot-cli/issues/3518)
**作者：** tjegbejimba | **评论：** 5 | **👍：** 12

用户需要一种方法来恢复意外归档的长期运行会话，这些会话作为编排器积累了上下文并生成了子会话。缺少解档功能会导致严重的工作流中断和潜在的数据丢失。

### 7. [MCP 重连通知淹没会话历史](https://github.com/github/copilot-cli/issues/4907)
**作者：** grantborthwick | **评论：** 5 | **👍：** 0 | **状态：** 已关闭

长期运行的会话会反复向会话中添加 MCP 生命周期消息，包括"连接耗时超过预期"和"已连接"等通知。空闲后返回时需要滚动浏览大量噪音。**现已关闭**——已添加 `mcp.showStatusNotifications` 设置。

### 8. [提示符输入中不支持 Shift+Arrow 和 Ctrl+A 文本选择](https://github.com/github/copilot-cli/issues/2644)
**作者：** mu88 | **评论：** 5 | **👍：** 3

Copilot CLI 输入行缺少标准的 GUI 风格文本选择快捷键。Shift+Arrow 键被忽略或移动光标而非选中文本，这是相对于标准终端模拟器的基本可用性差距。

### 9. [GHEC 数据驻留的云端代理 MCP 注册表策略获取失败](https://github.com/github/copilot-cli/issues/4378)
**作者：** CynthiaLuijkx | **评论：** 3 | **👍：** 0

在启用了数据驻留的 GitHub Enterprise Cloud 上，用户配置的 MCP 服务器在云端代理会话中被静默丢弃。

只有平台默认项（`github-mcp-server`、`playwright`）能被模型访问，破坏了企业 MCP 集成。

### 10. [Windows 上使用 `--server --stdio` 时扩展宿主进程永不释放](https://github.com/github/copilot-cli/issues/4468)
**作者：** bghgary | **评论：** 1 | **👍：** 0

当 `copilot.exe` 作为长期运行的服务器运行时（这是 Windows 桌面应用托管它的方式），每个会话都会生成四个扩展宿主子进程，这些进程在会话结束时永远不会被终止。进程数随会话数累积，造成资源泄漏。

---

## 关键 PR 进展

| PR | 作者 | 描述 | 状态 |
|----|--------|-------------|--------|
| [#5680](https://github.com/github/copilot-cli/pull/5680) | dependabot[bot] | Bumps debian base image from `a72b443` to `8aa5a7b` in `/container` | CLOSED |

*注：过去 24 小时内仅有一个 PR 更新。该 PR 专注于 Docker 依赖维护。*

---

## 功能请求趋势

对开放 issue 的分析揭示了这些主要功能方向：

### 1. **会话管理增强**
社区强烈需求：
- 意外归档会话的解档/恢复能力（#3518, 12 👍）
- 会话恢复/暂停工具（#5549）
- `/clear` 后保留 `/model` 和 `/mcp` 的更改（#5629）
- 从 git worktree 恢复会话（#5683）

### 2. **MCP（Model Context Protocol）改进**
- 工作区无关的 MCP 服务器可用性（#5440 修复于 v1.0.122-0）
- 插件、钩子和 MCP 配置的 OTel 溯源追踪（#5658, #5659）
- MCP 服务器传输详

情纳入遥测（#5659）
- 抑制冗长的 MCP 通知（通过新设置已解决）

### 3. **终端与 UI 体验**
- 推理完成后自动折叠"思考中..."块（#5531）
- 透明背景终端支持（已于 v1.0.121 发布）
- 提示符输入中的标准文本选择快捷键（#2644）
- 更清晰的一次性选择与多选字段区分（#5087）

### 4. **企业级与安全**
- PowerShell ConstrainedLanguage 模式兼容性（#4683, #5679）
- Azure BYOK 提供商改进（#5677）
- GHEC 数据驻留 MCP 注册表支持（#4378）

### 5. **智能体能力**
- 非编辑式提问交互的 `/ask` 模式（#92）
- 循环/定时命令支持长期监控（#2129）
- 子代理使用量纳入 OTel token 统计（#5650）

---

## 开发者痛点

### 🔴 关键问题

1. **macOS Microsoft Entra 认证失效（#5611）**
   - 企业用户无法通过其组织进行身份验证
   - 登录窗口中的键盘输入和粘贴完全失效

2. **Windows 桌面应用资源泄漏（#4468）**
   - 扩展宿主进程无限累积
   - 每个会话生成 4 个孤立进程

3. **PowerShell ConstrainedLanguage 模式错误（#4683, #5679）**
   - 每个命令都失败并显示 `$host.SetShouldExit()` 错误
   - 影响所有启用了 AppLocker/WDAC 的企业 Windows 环境

### 🟡 常见困扰

4. **会话丢失风险（#3518）**
   - 意外归档的会话无法恢复
   - 长期运行的编排器会话及其累积的上下文会丢失

5. **MCP 配置复杂性（#5440, #4378）**
   - 插件规则被静默忽略
   - 启用了数据驻留的 GHEC 云端代理丢弃用户 MCP 服务器

6. **内存与性能问题（#5577, #5675）**
   - 远程会话切换引发内存泄漏
   - 大静态上下文导致自动压缩频繁抖动

7. **命令间的上下文保持（#5629）**
   - `/clear` 后丢失 `/model` 和 `/mcp` 的设置
   - 无法在不影响全局配置的情况下设置会话级偏好

8. **插件安装体验（#5680）**
   - HTTPS ZIP 插件安装虽已支持但缺少流畅的工作流
   - SHA-256 校验为可选项，造成安全不一致

---

**速递结束** | 2026-12-05 生成 | 数据来源：[github.com/github/copilot-cli](https://github.com/github/copilot-cli)</think>



</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the entire OpenCode Community Digest from English to Simplified Chinese. I need to:

1. Translate all the text content to natural, fluent Simplified Chinese
2. Keep all technical terms, code references, URLs, version numbers, issue numbers, usernames, and repository slugs in their original form
3. Preserve the Markdown structure exactly - headings, tables, lists, bold text, etc.
4. Use natural technical Chinese that reads like a Chinese developer newsletter
5. Output ONLY the translation, no preamble or explanation

Let me go through this carefully section by section:

**Title and Date**: Straightforward translation

**1. Today's Highlights**:
- Translate the paragraph about v2.4.5 release and MCP server improvements
- Translate the paragraph about Windows fixes
- Translate the paragraph about free tier issues

**2. Releases**:
- v2.4.5 section title and description
- Keep the PR reference as-is

**3. Hot Issues**:
- 10 issues with their titles, comment counts, authors, descriptions
- Need to translate descriptions while keeping technical terms

**4. Key PR Progress**:
- The table with PR numbers, descriptions, and status
- Keep PR numbers, status text in English

**5. Feature Request Trends**:
- The table with themes, frequency, and notable issues

**6. Developer Pain Points**:
- 6 pain points with their descriptions

**Footer**: Keep as-is

Key considerations:
- "OpenCode" should stay as "OpenCode" or be localized? Based on the rules, project names should stay in original form
- Technical terms like "MCP server", "TUI", "PR", "API" - keep these in English or use common Chinese equivalents
- Version numbers like v2.4.5 stay as-is
- Issue/PR numbers like #59387 stay as-is
- URLs stay as-is
- Usernames stay as-is


- Now I'll proceed with the actual translation work.
</think>


# OpenCode 社区周刊 — 2026-12-05

---

## 一、本日要闻

v2.4.5 版本为 MCP 服务器带来了关键的韧性改进，确保在连接中断时工具仍可正常使用。社区正在积极解决 Windows 平台问题，共有 5 个新 PR 聚焦于桌面端修复，包括权限错误抑制、请求队列日志记录和分支校验。免费套餐问题持续占据讨论主导，已累计 440+ 条评论，推动对用量限制和重置机制的深入调查。

---

## 二、版本发布

### v2.4.5
**MCP 服务器可在连接中断后恢复**

当 MCP 服务器断开连接时，其工具现在会保持可用状态，并在下次调用时自动重连。新会话初始化时会使用各服务器保存的工具列表，而非等待连接完成。

- **PR：** [#67926](https://github.com/anomalyco/opencode/pull/67926)

---

## 三、热门 Issue

### 1. [免费套餐问题仍未解决](https://github.com/anomalyco/opencode/issues/59387)
**440 条评论** | 作者：neriousy

免费套餐故障的主要跟踪Issue，反映了持续存在的问题："超出免费使用额度"提示、重置计时器未能触发、桌面版报错等。尽管获得了大量关注（32 👍），该Issue仍处于开放状态，相关调查正在进行中。

### 2. [V2 TUI 编辑器对插件不可见](https://github.com/anomalyco/opencode/issues/51209)
**16 条评论** | 作者：luxass | 👍 9

V1 插件可通过 `client.tui.appendPrompt()` 向 TUI 编辑器追加文本，但 V2 缺乏等效的 API 暴露。插件开发者无法在不具备内部访问权限的情况下扩展编辑器功能。

### 3. [无法控制并行子代理数量](https://github.com/anomalyco/opencode/issues/27110)
**15 条评论** | 作者：Kangaroux | 👍 45

本地模型用户在并行子代理无限制生成时面临上下文/内存限制问题。得票最高的特性请求希望增加可配置的上限，以防止资源耗尽。

### 4. [切换会话后滚动位置丢失](https://github.com/anomalyco/opencode/issues/55699)
**11 条评论** | 作者：renzhizhang2003 | 👍 8

Windows 用户反馈，在会话间切换后返回时，时间线会跳到底部而非恢复之前的滚动位置。这影响了长对话中的工作流连续性。

### 5. [中文本地化存在机翻错误](https://github.com/anomalyco/opencode/issues/51868)
**8 条评论** | 作者：CHIMO23333

在 1,828 个英文词条中，有 93 个缺少中文翻译，导致回退显示英文。此外，壳牌、出口、个贝壳 等条目疑似直接机翻，需要人工审核。

### 6. [ACP 流式传输过早终止](https://github.com/anomalyco/opencode/issues/53914)
**8 条评论** | 作者：danyel117

注册的长运行命令会提交多个执行周期，但 ACP 在周期完成前就结束了流式传输。协议应持续到命令完全返回。

### 7. [还原提示词时粘贴剪贴板内容](https://github.com/anomalyco/opencode/issues/68312)
**6 条评论** | 作者：otto9due

点击提示词的"还原"按钮会触发自动剪贴板粘贴——有时甚至多次——而非恢复之前的提示词状态。这涉及安全性和用户体验问题。

### 8. [移动端 Web 体验下降](https://github.com/anomalyco/opencode/issues/7990)
**6 条评论** | 作者：Indosaram | 👍 1

水平滚动布局、刷新后底部留白、打开项目时自动跳至顶部等问题，导致移动端体验不佳。该Issue涵盖 Web 平台。

### 9. [错误时可配置模型回退](https://github.com/anomalyco/opencode/issues/48991)
**6 条评论** | 作者：AndyS77 | 👍 4

用户请求在临时错误或超时时自动回退到备选模型。该Issue取代了早期的提案，并吸纳了之前实现尝试中的经验教训。

### 10. [Caps Lock 触发 Ctrl+Shift 快捷键](https://github.com/anomalyco/opencode/issues/68237)
**5 条评论** | 作者：zovdev

在 Web UI 中，启用 Caps Lock 会导致 `Ctrl+<key>` 触发 `Ctrl+Shift+<key>` 快捷键（例如 Ctrl+A 切换自动接受权限）。Windows 平台键盘输入处理缺陷。

---

## 四、关键 PR 进展

| PR | 描述 | 状态 |
|----|------|------|
| [#68415](https://github.com/anomalyco/opencode/pull/68415) | **实验性限制并行子代理数量** — 新增 `experimental.subagent_concurrency` 设置来限制并发子代理数量，满足高需求特性 #27110 | Open |
| [#68414](https://github.com/anomalyco/opencode/pull/68414) | **使用 git check-ref-format 校验分支名** — `validateBranch` 现已与 `git check-ref-format` 规则对齐，拒绝 `topic/`、`topic.`、`topic//child`、`topic.lock` 等无效名称 | Open |
| [#68422](https://github.com/anomalyco/opencode/pull/68422) | **屏蔽 ripgrep glob/find 权限错误** — 屏蔽扫描受保护目录时的 Windows `Access is denied` 错误 | Open |
| [#68421](https://github.com/anomalyco/opencode/pull/68421) | **将请求队列stall日志序列化为字符串** — 通过正确序列化 stall 快照修复桌面端日志中的 `[object Object]` 问题 | Open |
| [#68416](https://github.com/anomalyco/opencode/pull/68416) | **卸载视口外的会话行** — 通过在调整大小时卸载视口外的行来优化会话渲染 | Open |
| [#68412](https://github.com/anomalyco/opencode/pull/68412) | **在命令面板中列出关闭终端选项** — 使 `terminal.close` 可通过命令面板访问（此前隐藏） | Open |
| [#68410](https://github.com/anomalyco/opencode/pull/68410) | **为裸 `--server` 主机推断协议** — 修复使用 `opencode --server example.com`（无协议前缀）时产生的误导性"无法到达服务器"错误 | Open |
| [#68413](https://github.com/anomalyco/opencode/pull/68413) | **在设置中显示 OpenCode Go 用量** — 在 `/usage` 显示前添加 `go_usage` dev flag（适用于本地/开发版本） | Open |
| [#66039](https://github.com/anomalyco/opencode/pull/66039) | **Windows 任务栏进度设置** — 在 General 设置中新增禁用任务栏进度指示器的选项（默认开启） | Open |
| [#67100](https://github.com/anomalyco/opencode/pull/67100) | **稳定化 Windows 存储写入、JSONL 互操作、ConPTY** — 贡献者 PR，修复多个 Windows 特定问题 | Open |

---

## 五、特性请求趋势

分析近期 Issue 和 PR 可发现以下高频主题：

| 主题 | 频率 | 相关 Issue |
|------|------|------------|
| **并发控制** | 高 | 并行子代理限制、会话资源管理 |
| **本地化** | 中 | 中文翻译、词条完整性、RTL 支持 |
| **平台一致性** | 中 | Windows/SSH/移动端不一致、键盘处理 |
| **插件/MCP 扩展性** | 中 | TUI 编辑器访问、工具在 Web UI 中的可见性 |
| **韧性与回退机制** | 中 | 错误时模型回退、连接恢复 |
| **UI/UX 打磨** | 中 | 滚动位置保持、终端控制、Markdown 渲染 |

---

## 六、开发者痛点

1. **免费套餐不可预测**：用户报告用量限制在不满足条件时被触发，重置机制也未能正常运作，导致开发工作流意外中断。

2. **Windows 平台差距**：多个问题——ConPTY 启动失败、系统目录权限错误、请求队列日志记录、分支校验——表明 Windows 平台仍存在技术债务。

3. **MCP 工具不透明**：插件和 MCP 工具调用在 Web UI 中无法展开，隐藏了输入输出信息，增加了调试难度。

4. **滚动位置失忆**：切换会话会丢失阅读位置，迫使开发者手动重新导航至长对话历史中的目标位置。

5. **剪贴板干扰**：提示词还原操作意外粘贴剪贴板内容，可能造成数据泄露和工作流中断。

6. **SSH 渲染退化**：TUI 在某些 SSH 连接（macOS→Linux）中变得难以阅读，影响远程开发工作流。

---

*生成日期：2026-12-05 | 数据来源：github.com/anomalyco/opencode*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate an English technical report (Pi Community Digest) into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure exactly
2. Keep all URLs, code references, numbers, dates, issue/PR numbers, usernames, file paths, API identifiers, etc. as-is
3. Use natural technical Chinese register - not literal word-for-word
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me go through the document section by section:

**Header section:**
- "Pi Community Digest" → "Pi 社区周报"
- Date and source stay as-is

**Today's Highlights:**
- Translate naturally, keeping technical terms appropriate for Chinese developers

**Releases:**
- Translate "No new releases in the last 24 hours." → "过去 24 小时无新版本发布。"

**Hot Issues table:**
- Translate titles and descriptions naturally
- Keep issue numbers, comment counts, status badges, URLs
- Key translations:
  - "Windows" → "Windows"
  - "How do you use Pi on windows?" → "Windows 上如何使用 Pi？"
  - "Most-active issue" → "热度最高的话题"
  - "cacheWarming" stays as-is
  - "idle" stays as-is
  - "stops silently" → "意外停止"
  - "wrapUIPromptContext" stays as-is
  - "loses ui prototype methods" → "丢失 ui 原型方法"
  - "Spread operator" → "展开运算符"
  - "Windows bash timeout leaves orphaned processes" → "Windows bash 超时导致进程残留"
  - "bash truncation notice reports 0B for >50KB lines" → "bash 截断提示对超过 50KB 的行报告 0B"
  - "schemaToType incorrect with prefixItems/items" → "schemaToType 处理 prefixItems/items 时不正确"
  - "JSON Schema draft 2020-12" stays as-is
  - "MCP" stays as-is
  - "Durable" stays as-is
  - "host coding-agent extensions" → "在 Durable 中托管 coding-agent 扩展"
  - "MCP server changes lost on extension re-register" → "扩展重新注册后 MCP 服务器配置丢失"
  - "MCP stdio servers never reaped on Windows" → "Windows 上 MCP stdio 服务器无法被回收"
  - "JSON mode exits 0 on agent error" → "JSON 模式在代理出错时退出码为 0"
  - "exit codes" → "退出码"
  - "stopReason" stays as-is

**Key PR Progress table:**
- "fix" → "修复"
- "feat" → "新功能"
- "feat(coding-agent): add managed settings for administrators" → "新功能(coding-agent)：为管理员添加托管设置"
- "System-wide settings" → "系统级设置"
- "MDM plist" stays as-is
- "feat(p4): restore Pi from backup through onboarding" → "新功能(p4)：通过初始设置向导从备份恢复 Pi"
- "fix(codemode): preserve sibling properties beside $ref" → "修复(codemode)：保留 $ref 旁的兄弟属性"
- "fix(chord,p3): process locks on macOS/BSDs are kernel locks" → "修复(chord,p3)：macOS/BSD 上的进程锁为内核锁"
- "socket-file locks" → "套接字文件锁"
- "flock()" stays as-is
- "stale lock files" → "陈旧锁文件"
- "Google AI Ultra plan" stays as-is
- "fix(ai): reject custom fetch in Bedrock adapter" → "修复(ai)：拒绝 Bedrock 适配器中的自定义 fetch"
- "fix(coding-agent): map pi-mcp/config-schema in examples tsconfig" → "修复(coding-agent)：在 examples tsconfig 中映射 pi-mcp/config-schema"
- "fix(coding-agent): warn when keybindings.json cannot be parsed" → "修复(coding-agent)：keybindings.json 解析失败时发出警告"
- "fix(coding-agent): don't install autoload:false deltas over global packages" → "修复(coding-agent)：不要在全局包上安装 autoload:false 的增量更新"

**Hot Discussions:**
- "Show and Tell" → "展示与分享"
- "2026 Pi year in numbers and charts" → "2026 Pi 年度数据与图表"
- "External analytics firm" → "外部数据分析机构"

**Feature Request Trends:**
- "Windows First-Class Support" → "Windows 一等公民支持"
- "Durable/Agent Runtime Extensions" → "Durable/Agent 运行时扩展"
- "Security Patching" → "安全补丁"
- "undici pinning" → "undici 固定版本"
- "CVE scanning" → "CVE 扫描"
- "Provider/Model Runtime Flexibility" → "Provider/模型运行时灵活性"
- "per-request hooks" → "单次请求钩子"
- "in-memory models config" → "内存中的模型配置"
- "JSON Schema 2020-12 Completeness" → "JSON Schema 2020-12 完整性"
- "Configuration Robustness" → "配置健壮性"
- "Silent failures" → "静默失败"

**Developer Pain Points:**
- "Silent Failures" → "静默失败"
- "Windows Process Management" → "Windows 进程管理"
- "bash timeouts" → "bash 超时"
- "MCP servers" → "MCP 服务器"
- "killProcessTree" stays as-is
- "Extension Lifecycle Bugs" → "扩展生命周期缺陷"
- "Memory/Performance on Long Sessions" → "长会话下的内存/性能问题"
- "emitBoundary()" stays as-is
- "cumulative overhead" → "累积开销"
- "Dependency Security Lag" → "依赖安全滞后"
- "Exact pins" → "精确锁定版本"
- "fresh installs" → "全新安装"
- "Cross-Platform Lock Behavior" → "跨平台锁行为"
- "macOS/BSD" stays as-is
- "stale files" → "陈旧文件"
- "crashes" → "崩溃"
- "kernel-level flock()" → "内核级 flock()"
- "Schema Generation Accuracy" → "Schema 生成准确性"
- "tuple types" → "元组类型"
- "combinator handling" → "组合器处理"

**Footer:**
- "Digest generated from GitHub data for 2026-12-05." → "本周报数据来源于 2026 年 12 月 5 日的 GitHub 数据。"
- "For real-time updates" → "获取实时更新，请访问"

Now let me write out the full translation:
</think>


# Pi 社区周报

**日期：** 2026-12-05
**来源：** github.com/earendil-works/pi

---

## 本期要点

社区对 Windows 兼容性的关注度持续走高——Issue #7547 已累积 101 条评论，围绕 Windows 上的 Pi 使用模式和挑战展开讨论。值得关注的是，两个重复问题 (#12834, #12835) 反映了 `undici` 被锁定在 8.12.4 版本而存在 13 条未修复安全公告的安全隐患，目前均已关闭。开发团队在过去 24 小时内合并了多个修复补丁，涵盖类型检查失败、配置解析警告以及 Bedrock 适配器 fetch 处理等问题。

---

## 版本发布

过去 24 小时无新版本发布。

---

## 热门 Issue

| # | 标题 | 评论数 | 状态 | 重要性 |
|---|-------|----------|--------|----------------|
| [#7547](https://github.com/earendil-works/pi/issues/7547) | [Windows] Windows 上如何使用 Pi？ | 101 | OPEN | 热度最高的话题；社区正在厘清 Windows 支持矩阵以及开发工作的优先级 |
| [#10956](https://github.com/earendil-works/pi/issues/10956) | cacheWarming "idle" 意外停止 | 20 | OPEN | 关键空闲预热功能在扩展处理 `turn_end` 收到自定义/压缩消息时失效；已记录 507 个受影响事件 |
| [#8829](https://github.com/earendil-works/pi/issues/8829) | wrapUIPromptContext 丢失 ui 原型方法 | 8 | OPEN | 展开运算符破坏类实例化 UI；影响 SDK 对非普通对象 UI 实现的扩展能力 |
| [#9129](https://github.com/earendil-works/pi/issues/9129) | Windows bash 超时导致进程残留 | 6 | OPEN | MSYS2 bash 上 `taskkill` 无法终止管道阶段；造成 Windows CI/CD 资源泄漏 |
| [#10015](https://github.com/earendil-works/pi/issues/10015) | bash 截断提示对超过 50KB 的行报告 0B | 5 | OPEN | 对以换行符结尾的大行输出报告错误的截断信息；影响调试和输出校验 |
| [#10740](https://github.com/earendil-works/pi/issues/10740) | schemaToType 处理 prefixItems/items 时不正确 | 4 | OPEN | JSON Schema draft 2020-12 元组处理产生错误的 `Array<never>`；破坏 MCP 工具类型生成 |
| [#10386](https://github.com/earendil-works/pi/issues/10386) | Durable：在 pi-durable 中托管 coding-agent 扩展 | 4 | OPEN | 功能请求：提供 AgentSession 支撑的 Durable 运行时或 ExtensionAPI 钩子对等能力；实现更深入的 IDE 集成 |
| [#12713](https://github.com/earendil-works/pi/issues/12713) | 扩展重新注册后 MCP 服务器配置丢失 | 2 | OPEN | 用户禁用的 MCP 服务器在扩展重新注册时重新启用（如 OAuth 令牌轮换时）；配置体验不佳 |
| [#12749](https://github.com/earendil-works/pi/issues/12749) | Windows 上 MCP stdio 服务器无法被回收 | 2 | OPEN | 强制关闭 pi host 后 MCP 服务器仍在运行；Windows 上 `close()` 永不触发且 `killProcessTree` 不够用 |
| [#12208](https://github.com/earendil-works/pi/issues/12208) | JSON 模式在代理出错时退出码为 0 | 2 | OPEN | 文本模式和 JSON 模式退出码不一致；JSON 模式应在收到 `error` stopReason 时返回非零值 |

---

## PR 进展

| # | 标题 | 作者 | 状态 | 摘要 |
|---|-------|--------|--------|---------|
| [#12837](https://github.com/earendil-works/pi/pull/12837) | fix(coding-agent)：削减随会话长度增长的单轮工作 | autopeasant | OPEN | 优化 `emitBoundary()` 避免重复创建 `SessionManager`；解决长会话 O(n) 增长问题 |
| [#12831](https://github.com/earendil-works/pi/pull/12831) | feat(coding-agent)：为管理员添加托管设置 | metrue | OPEN | 通过 `/Library/Application Support/pi/settings.json` 和 MDM plist 支持系统级设置；管理员可强制执行配置 |
| [#12825](https://github.com/earendil-works/pi/pull/12825) | feat(p4)：通过初始设置向导从备份恢复 Pi | cristinaponcela | OPEN | 支持在首次运行向导中从备份恢复全新的 Pi 安装 |
| [#12814](https://github.com/earendil-works/pi/pull/12814) | fix(codemode)：保留 $ref 旁的兄弟属性 | igrigorik | OPEN | 修复 JSON Schema draft 2020-12 下 MCP 工具 TypeScript 声明中的字段静默丢失问题 |
| [#12635](https://github.com/earendil-works/pi/pull/12635) | fix(chord,p3)：macOS/BSD 上的进程锁为内核锁 | christianklotz | OPEN | 将套接字文件锁迁移到 `flock()`；防止信号终止后产生陈旧锁文件 |
| [#12614](https://github.com/earendil-works/pi/pull/12614) | Google AI Ultra 方案 | davidbrai | OPEN | 新增 Google AI Ultra 定价层级支持 |
| [#12822](https://github.com/earendil-works/pi/pull/12822) | fix(ai)：拒绝 Bedrock 适配器中的自定义 fetch | robopipi[bot] | CLOSED | 当 `StreamOptions.fetch` 传入 Bedrock 适配器时正确报错，而非静默忽略 |
| [#12819](https://github.com/earendil-works/pi/pull/12819) | fix(coding-agent)：在 examples tsconfig 中映射 pi-mcp/config-schema | robopipi[bot] | CLOSED | 通过在 examples tsconfig 中添加缺失的路径映射修复 `npm run check` 失败 |
| [#12818](https://github.com/earendil-works/pi/pull/12818) | fix(coding-agent)：keybindings.json 解析失败时发出警告 | robopipi[bot] | CLOSED | 为格式错误的 `keybindings.json` 添加启动警告（此前为静默失败）；与 `settings.json` 行为保持一致 |
| [#12817](https://github.com/earendil-works/pi/pull/12817) | fix(coding-agent)：不要在全局包上安装 autoload:false 的增量更新 | robopipi[bot] | CLOSED | 当项目声明的 `autoload: false` 与全局包匹配时，避免重复安装包 |

---

## 热门讨论

### 展示与分享

| # | 标题 | 评论数 | 要点 |
|---|-------|----------|--------------|
| [#12829](https://github.com/earendil-works/pi/discussions/12829) | 2026 Pi 年度数据与图表 | 0 | 外部数据分析机构 (showoffer.tech) 发布月度及年度 Pi 使用统计，作为新年致谢回馈社区 |

---

## 功能需求趋势

通过对 open 状态的 issues 和 PRs 分析，当前功能方向呈现以下分布：

1. **Windows 一等公民支持** — 多个 issue 聚焦 Windows 特定问题（bash 超时进程残留、MCP stdio 回收、缩放控制、进程终止）。社区正在积极梳理 Windows 使用图谱以确定修复优先级。

2. **Durable/Agent 运行时扩展** — 对在 pi-durable 中托管 coding-agent 扩展 (#10386)、保存恢复工作 (#12306) 以及细粒度重试控制 (#12815) 有强烈需求。

3. **安全补丁提速** — undici 锁定版本问题 (#12834/#12835) 凸显了依赖更新周期加快和自动化 CVE 扫描的必要性。

4. **Provider/模型运行时灵活性** — 需求涵盖单次请求钩子 (#12748)、内存中的模型配置 (#12745)、托管设置 (#12831) 以及裸模型 ID 处理 (#12826)。

5. **JSON Schema 2020-12 完整性** — codemode 的 `schemaToType` 和兄弟属性处理 (#10740, #12814) 需要与最新草案规范对齐，以确保 MCP 工具生成的准确性。

6. **配置健壮性** — JSON 解析静默失败（keybindings.json、models.json）正在被修复；对更清晰的错误提示和验证机制的需求明确。

---

## 开发者痛点

1. **静默失败** — 配置文件（keybindings.json、models.json）中的无效 JSON 导致静默失败，令开发者困惑于配置为何不生效。

2. **Windows 进程管理** — bash 超时和 MCP 服务器在 Windows 上无法正常终止；`killProcessTree` 对 MSYS2 管道阶段不够用。

3. **扩展生命周期缺陷** — MCP 服务器用户偏好设置在重新注册时重置 (#12713)；扩展参与时缓存预热功能失效 (#10956)。

4. **长会话内存/性能问题** — `emitBoundary()` 的工作量随会话长度线性增长 (#12837)；社区正在追踪累积开销的根源。

5. **依赖安全滞后** — 精确锁定版本（如 `undici@8.12.4`）遗漏了 13 条已修复公告；全新安装时会拉取有漏洞的版本。

6. **跨平台锁行为差异** — macOS/BSD 上的套接字文件锁在崩溃后产生陈旧文件；正在迁移到内核级 `flock()`。

7. **Schema 生成准确性** — JSON Schema draft 2020-12 元组类型和组合器处理产生不正确的 TypeScript 类型，破坏 MCP 工具调用。

---

*本周报数据来源于 2026 年 12 月 5 日的 GitHub 数据。获取实时更新，请访问 [earendil-works/pi](https://github.com/earendil-works/pi)。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it naturally while preserving the structure, technical terms, and formatting. Let me go through this carefully.

Key things to remember:
- Keep all Markdown structure
- Preserve URLs, code spans, numbers, dates
- Keep issue/PR references and usernames as-is
- Use natural technical Chinese
- Output only the translation, no preamble or markdown fences

Let me translate section by section:
</think>


# Qwen Code 社区动态

**日期：** 2026-12-05  
**仓库：** github.com/QwenLM/qwen-code

---

## 今日要闻

Qwen Code 项目近期 CI 不稳定问题显著，Managed Agent 门禁在数十个测试场景中反复失败——主要集中在容错、Session 恢复和 MySQL 集成领域。一个 P1 级别的关键问题（#13113）浮出水面：转录文件超过 256 MiB 后 Session 将因硬编码索引限制而永久无法打开。社区正在积极推进 CI lint 和 worktree 保留机制的性能优化，最新每日构建版本（v0.29.4-nightly.20261204）已合入文档和 managed-agent 修复。

---

## 版本发布

### v0.29.4-nightly.20261204.dc0f3308
**发版说明：** 此每日构建包含两项变更：文档更新——将 Rust Session 扫描器设计标记为已实现（PR #19117），以及 managed-agent 激活流程的修复。这些改动改善了新贡献者的入门体验，并解决了一类边缘场景下激活流程被静默跳过的 bug。

**Commit：** `dc0f3308`  
**主要变更：**
- **docs(design):** @wenshao 将 Rust Session 扫描器设计正式标记为已实现
- **fix(managed-agent):** 修复了边缘场景下激活流程被跳过的行为

---

## 热门 Issue

### 1. #14724 — Main CI failed: Managed Agent gate — 未识别到具体测试 (546 条评论)
**状态：** CLOSED | **优先级：** — | **作者：** qwen-code-dev-bot  
**链接：** https://github.com/QwenLM/qwen-code/issues/14724

此 Issue 评论量最高，持续追踪一个反复出现的 CI 失败模式：Managed Agent 门禁测试失败但未定位到具体用例。社区成员记录了多个失败标记，正在与维护者协作改进门禁管道的测试识别机制。

### 2. #18342 — Main CI failed: E2E Tests — 未识别到具体测试 (229 条评论)
**状态：** CLOSED | **范围：** CI/CD | **作者：** github-actions[bot]  
**链接：** https://github.com/QwenLM/qwen-code/issues/18342

此自动报告的端到端测试失败已有临时解决方案——报告生成期间主分支已越过失败的头节点。失败暴露了 CI 可靠性持续存在的问题。

### 3. #18258 — Managed Agent 门禁失败 (169 条评论)
**状态：** OPEN | **范围：** CI/CD | **作者：** github-actions[bot]  
**链接：** https://github.com/QwenLM/qwen-code/issues/18258

报告了 `HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySql` 及相关故障门禁场景的 28+ 测试失败。这表明 managed agent 的容错机制存在系统性的不稳定问题，尤其在 MySQL 8.4 配置下表现突出。

### 4. #13113 — Session 无法打开："Transcript snapshot is too large to index" (13 条评论)
**状态：** OPEN | **优先级：** P1 | **分类：** 核心功能 | **作者：** Lookus84  
**链接：** https://github.com/QwenLM/qwen-code/issues/13113

**关键问题：** 长时间运行的 Session 访问大量文件后，其 `.jsonl` 转录文件无限增长，最终触发硬编码的 256 MiB 索引限制。一旦超过限制，该 Session 将完全无法打开——所有 `POST /session/:id/load` 请求均报错 "transcript snapshot is too large to index"。`file_history_snapshot` 中的二次方增长行为和硬编码限制构成了需要紧急解决的架构性缺陷。

### 5. #18489 — v0.28.7 worktree 保留机制导致事件循环冻结 6-8 分钟 (5 条评论)
**状态：** OPEN | **优先级：** P1 | **分类：** 性能 | **作者：** wenshao  
**链接：** https://github.com/QwenLM/qwen-code/issues/18489

**关键问题：** 将长时间运行的多工作区 `qwen serve` 守护进程（23 个注册工作区）升级到 v0.28.7 后，引入了反复的 6-8 分钟完整事件循环冻结，导致 `/health` 和所有其他路由全部饿死。根本原因是 O(N²) 复杂度：`regularFiles.includes` 在 30 万文件的 `.qwen` 快照上逐项查找。这是一个严重的生产级回归问题。

### 6. #18397 — 每日依赖 CVE 审计失败 (10 条评论)
**状态：** OPEN | **范围：** CI/CD | **作者：** github-actions[bot]  
**链接：** https://github.com/QwenLM/qwen-code/issues/18397

自动化 CVE 审计工作流执行失败，可能意味着发现了新的高危漏洞或 npm audit 接口不可用。这构成了安全治理风险，需要及时排查。

### 7. #19131 — 所有 pull_request_target 工作流启动时即失败 (4 条评论)
**状态：** CLOSED | **优先级：** P1 | **范围：** GitHub Actions | **作者：** wenshao  
**链接：** https://github.com/QwenLM/qwen-code/issues/19131

**关键问题：** 仓库内所有 `pull_request_target` 工作流连续数小时在启动阶段即告失败，阻断了全仓库自动化的评审和审批流程。运行记录中从未创建任何 job，导致无日志可供诊断。这严重损害了开发效能。

### 8. #19192 — WebShell 在审批通过但工具尚未返回结果时将工具标记为失败 (3 条评论)
**状态：** OPEN | **优先级：** P1 | **范围：** Web Shell | **作者：** yiliang114  
**链接：** https://github.com/QwenLM/qwen-code/issues/19192

用户在内嵌 WebShell 会话中审批一个 Shell 命令后，工具卡片立即显示"执行失败"，而运行时稍后实际记录的是成功。这种竞态条件造成了误导性的用户体验，削弱了审批工作流的可信度。

### 9. #19175 — Managed external Workspace Skill 缺少端点配置 (4 条评论)
**状态：** OPEN | **优先级：** P2 | **范围：** 扩展功能 | **作者：** yiliang114  
**链接：** https://github.com/QwenLM/qwen-code/issues/19175

在 Linux Managed Agent external Workspace 中加载的打包 Skill 由于缺少 `BFF_ENDPOINT` 配置，无法执行只读 SQL 探针。主机设置传递链路存在缺口，导致 Skill 无法发现数据源。

### 10. #16332 — feat(providers): Oracle Cloud Infrastructure (OCI) Generative AI provider 预设 (8 条评论)
**状态：** OPEN | **优先级：** P3 | **分类：** 集成 | **作者：** fede-kamel  
**链接：** https://github.com/QwenLM/qwen-code/issues/16332

社区请求为 OCI Generative AI 添加内置 provider 预设，按 CONTRIBUTING.md 中的 Tier 1 流程推进。此举将扩大平台支持的云服务商范围，降低 OCI 用户的接入门槛。

---

## 重点 PR 进展

### 1. #19212 — test(managed-agent): 稳定化 parked handoff 和 journal restore 门禁
**作者：** yiliang114 | **状态：** OPEN  
**链接：** https://github.com/QwenLM/qwen-code/pull/19212

在替换 Harness 之前，先将 parked approval fixture 与 durable placement 发布版本同步。通过允许对已提交事务进行独立读取（在页面内维持唯一性约束），提升了 journal 恢复场景的测试可靠性。

### 2. #19176 — feat(managed-agent): 为扩展子 agent 支持 approvalMode
**作者：** doudouOUC | **状态：** CLOSED  
**链接：** https://github.com/QwenLM/qwen-code/pull/19176

为 Managed Agent 添加了对扩展子 agent 可选 `approvalMode` frontmatter 字段的支持，基于 #19169 的扩展权限策略共享基础。扩展子 agent 现可声明平台识别的任意审批模式。

### 3. #19214 — perf(ci): 使用 bounded xargs -P 并行化 shellcheck 流水线
**作者：** yiliang114 | **状态：** OPEN  
**链接：** https://github.com/QwenLM/qwen-code/pull/19214

通过将 `scripts/lint.js` 中的调用从单批次 `xargs shellcheck` 改为 `xargs -P <jobs> -n 1 shellcheck`，并行化"Run shellcheck"流水线（#19159 第 2 项），其中 `jobs = min(availableParallelism(), 8)`。`-n 1` 标志对正确分配负载至关重要。

### 4. #19152 — feat(providers): 在 MiniMax 预设中添加 MiniMax-M4
**作者：** SaladDay | **状态：** OPEN  
**链接：** https://github.com/QwenLM/qwen-code/pull/19152

在内置 MiniMax provider 预设中首先列出 `MiniMax-M4`，上下文窗口 1,000,000 token，输出限制 131,072 token。支持文本、图片和视频输入，在上下文窗口表格和模态降级策略中视其为 M3 系列。

### 5. #19134 — fix(web-shell): 隔离阿拉伯语阈值，仲裁慢路由表，固定未测试分支
**作者：** wenshao | **状态：** OPEN  
**链接：** https://github.com/QwenLM/qwen-code/pull/19134

关闭了 #19110 过载诊断工作的七个非阻塞评审延期项。修复了四类问题，包括阿拉伯语阈值读取方向反转，以及未测试代码路径中缺失的断言覆盖。

### 6. #18858 — feat(verify-pr): 为 trusted-shared-kernel 轮次添加主机编排的 bwrap 后端
**作者：** wenshao | **状态：** OPEN  
**链接：** https://github.com/QwenLM/qwen-code/pull/18858

为 Linux 主机上分类为 `trusted-shared-kernel` 的 `/verify-pr` 轮次添加了一个可选的、由主机编排的 Bubblewrap（`bwrap`）轻量沙箱后端。为受控验证场景提供了容器隔离方案之外的替代选择。

### 7. #19156 — fix(cli): 独立安装时避免启动 npm 进行更新检查
**作者：** qq2514568380 | **状态：** OPEN  
**链接：** https://github.com/QwenLM/qwen-code/pull/19156

独立 Node 安装现在直接查询 npm registry，不再在 5 秒更新检查预算内启动 npm CLI 开销。npm 管理的安装继续使用 npm CLI。解决了 #18983 的性能顾虑。

### 8. #17276 — fix(web-shell): 当选择边界落在行装饰区域时也显示复制菜单
**作者：** 4ekuct25 | **状态：** OPEN  
**链接：** https://github.com/QwenLM/qwen-code/pull/17276

修复了一个边界情况：即使视觉上整行已被选中，当外部选择边界落在行装饰区域时，Web Shell 的复制菜单（复制纯文本 / 复制 Markdown）会被抑制。`getReplySelectionRange` 现将边界钳制到内容区域边缘。

### 9. #19209 — docs(web-fetch): 明确说明何时直接返回 Markdown，并通过 MCP server 展示抓取流程
**作者：** yogev-nimble | **状态：** OPEN  
**链接：** https://github.com/QwenLM/qwen-code/pull/19209

阐明了 `web_fetch` 何时直接返回 Markdown，何时会要求 fast model 回答提示。文档说明了调用方请求的格式与服务器实际返回的内容类型之间的差异，改善了开发者对 API 契约的理解。

### 10. #19206 — fix(build): 将 Rust 辅助源码排除在发布包之外
**作者：** yiliang114 | **状态：** CLOSED  
**链接：** https://github.com/QwenLM/qwen-code/pull/19206

防止 Session 扫描辅助工具的已提交 Rust 源码被包含在发布的 npm 包中。修复将不必要的 `.rs` 源文件从分发包中移除，减小了包体积并提升了安全态势。

---

## 功能请求趋势

基于 Issue 和 PR 分析，社区驱动的开发方向如下：

| 趋势 | 描述 | 依据 |
|-------|-------------|---------|
| **多 Provider 扩展** | 增加对新 AI 提供商的支持（OCI Generative AI、MiniMax-M4） | #16332、#19152 |
| **多 Agent 协作** | 在原生子 Session 指示器中显示远程会话 | #18776 |
| **性能优化** | 缩减 CI 时间（并行 lint）、修复 O(N²) 性能瓶颈 | #19159、#18489 |
| **转录文件可扩展性** | 解决 256 MiB Session 上限及二次方增长问题 | #13113、#18913 |
| **扩展框架** | 扩展子 agent 的审批模式、工作区 Skill 配置 | #19176、#19175 |
| **安全沙箱** | PR 验证的主机编排 bwrap 后端 | #18858 |
| **UI 打磨** | 复制菜单可见性、分屏视图中的浮动待办面板、Live Voice 作曲器变体 | #17276、#16612、#19182 |

---

## 开发者痛点

1. **CI 可靠性危机：** Managed Agent 门禁在数十个测试场景中持续失败，涉及容错、Session 恢复和数据库集成测试等多个领域。开发者对测试套件的信任度下降，变更验证面临延误。

2. **事件循环冻结（v0.28.7 回归）：** v0.28.7 中 worktree 保留机制在大型多工作区环境下导致 6-8 分钟的冻结，守护进程完全无响应。这是一个严重的生产级回归问题。

3. **256 MiB Session 天花板：** 长时间运行的 Session 一旦转录文件超过 256 MiB 即永久无法打开，硬编码索引限制与 file_history_snapshot 的二次方增长行为共同构成了系统性瓶颈。

4. **Webhook 工作流启动失败：** `pull_request_target` 工作流启动时即失败，阻断了全仓库自动化的评审和审批流程，严重损害了整个贡献者社区的开发效能。

5. **审批竞态条件：** WebShell 在审批通过但工具尚未执行完成时错误地将 Shell 工具标记为失败，造成误导性用户体验，削弱了安全模型的公信力。

6. **依赖 CVE 审计不稳定：** 自动化安全审计间歇性失败，可能掩盖真实漏洞并产生告警疲劳，使团队对安全警报变得麻木。

7. **扩展 Skill 配置缺口：** Managed external Workspace Skill 因缺少端点配置传递而无法发现数据源，限制了扩展框架的实际效用。

---

*本动态基于 2026-12-05 github.com/QwenLM/qwen-code 的 GitHub 数据生成*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*