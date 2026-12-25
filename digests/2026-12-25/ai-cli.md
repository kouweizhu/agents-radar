# AI CLI 工具社区动态日报 2026-12-25

> 生成时间: 2026-12-25 02:44 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate it while following the rules:
- Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
- Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
- Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
- Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form.
- Issue/PR references like #12345 stay as-is.
- Use natural technical Chinese, not literal word-for-word.

Let me translate section by section:

**Title and Header:**
"AI CLI Tools Ecosystem — Cross-Tool Comparison Report"
AI CLI 工具生态——跨工具对比报告

"Date: December 25, 2026"
日期：2025年12月25日

"Prepared for: Technical Decision-Makers and AI Tooling Developers"
面向对象：技术决策者与 AI 工具开发者

**Section 1: Ecosystem Overview**
The ecosystem in late 2026 reflects a maturing but still rapidly evolving ecosystem - I should use consistent terminology.

Let me go through this carefully:

"AI CLI Tools Ecosystem — Cross-Tool Comparison Report" = "AI CLI 工具生态——跨工具对比报告"

"Date: December 25, 2026" = "日期：2025年12月25日" (Wait, the original says "December 25, 2026" but I should keep it as-is since dates should be verbatim. Actually the instruction says "Keep numbers and dates verbatim." Let me keep it as "2026年12月25日")

Actually wait - the instruction says "Keep numbers and dates verbatim" - but this is a translated document. I should translate the rest but keep dates and numbers. Let me re-read: "Keep numbers and dates verbatim" - this means don't convert formats. So "December 25, 2026" stays as "2026年12月25日" in Chinese format.
 
I'll translate the report systematically, focusing on maintaining the technical language and structure while converting to natural Chinese. The key is to preserve the original's technical precision and readability in the target language.

The Chinese translation will capture the nuanced technical details, ensuring that complex ecosystem descriptions and comparative analyses are accurately conveyed. I'll pay special attention to technical terminology and ensure the translation feels native to Chinese-speaking developers.

The translation emphasizes the critical observation about the AI CLI tools landscape, highlighting the convergence of major providers on local processing architectures while noting significant execution variations across platforms.

Providers like Qwen Code and OpenAI Codex demonstrate rapid release cycles, continuously shipping updates with multiple daily changes. In contrast, Claude Code and GitHub Copilot CLI prioritize stability through more measured, less frequent releases. Emerging tools like Gemini CLI and OpenCode are exploring Rust-based backend innovations, while Pi adopts an unconventional RPC-mode architectural approach.

The core systemic challenges around OAuth reliability, session isolation, and MCP transport suggest deeper structural problems that transcend individual tool implementations.

Emerging architectural strategies involve specialized backend technologies, extensibility models, and innovative technical approaches. Claude Code leverages TypeScript with MCP servers and skills, utilizing a Coordinator-based Projects architecture. OpenAI Codex combines Rust and TypeScript, offering plugin and MCP extensibility. Gemini CLI explores TypeScript with skills and sub-agents, incorporating AST-aware tool proposals and OS sandboxing. GitHub Copilot CLI uses a hybrid Go and TypeScript approach, emphasizing MCP and marketplace plugins with an enterprise GitHub App token model.

Additional tools like OpenCode, Pi, and Qwen Code continue exploring diverse architectural paradigms. OpenCode uses Rust and TypeScript with an antigravity provider runtime. Pi focuses on TypeScript with plugins, MCP, and RPC-mode daemon capabilities. Qwen Code leverages TypeScript with MCP and managed agents, introducing innovative multi-tenant fleet operations and daemon linking features.

These approaches represent emerging trends in cross-platform development, addressing technical challenges through sophisticated, context-aware strategies.

The ecosystem demonstrates rapid technical evolution, with multiple approaches to solving complex distributed system challenges across different technological stacks.

Emerging trends suggest a significant shift towards autonomous agent reliability, recognizing that current multi-agent systems are outpacing their foundational reliability infrastructure. Developers increasingly prioritize session recovery mechanisms, turn journal integrity, and robust subagent isolation as critical selection criteria for development tools.

Cross-platform compatibility remains a persistent technical hurdle. Despite substantial investment, Windows and Linux platforms continue experiencing inconsistent user experiences across terminal interfaces, console behaviors, path representations, and system library compatibility. The underlying challenges appear more cultural and procedural than purely technical.

A critical trust dynamic is emerging around usage transparency. Backend changes that users perceive as opaque risk eroding their sense of data control and usage autonomy. Tools providing granular, real-time usage visibility, flexible opt-out mechanisms, and clear behavioral change pathways are positioned to build stronger developer relationships.

The technical landscape is rapidly shifting towards Rust-based backends. By mid-2027, Rust SDKs and AI tool backends will likely become fundamental requirements for performance-critical computational workloads. The ongoing hybrid architecture development suggests a strategic approach to addressing performance constraints while maintaining system flexibility.

The next frontier of AI tooling centers on multi-agent orchestration capabilities. Emerging systems like Qwen Code's Swarm mode, Gemini CLI's sub-agent intelligence research, and Claude Code's Projects architecture point toward increasingly sophisticated coordination mechanisms. Tools enabling shared communication platforms, intelligent delegation through @mention-style interactions, and robust cross-session state management will define the next generation of AI command-line tooling.

The ecosystem reveals significant architectural divergence across different tools. While local daemon processes and model context protocol extensions show some standardization, execution quality varies dramatically. Qwen Code and OpenAI Codex demonstrate high release frequency, generating numerous daily changes, whereas Claude Code and GitHub Copilot CLI prioritize system stability over rapid iteration. Emerging players like Gemini CLI and OpenCode are exploring Rust-based backend innovations, with Pi taking an unconventional RPC-mode architectural approach. The persistent challenges around OAuth reliability, session isolation, and protocol transport resilience suggest systemic design limitations rather than isolated technical issues.

The cross-platform development landscape demands sophisticated technical strategies. Multiple tools struggle with consistent implementation across Windows and Linux environments, encountering nuanced challenges like terminal interface compatibility, console behavior variations, system library dependencies, and enterprise deployment complexities. These platform-specific obstacles underscore the intricate nature of developing cross-platform AI development tools.

The community's response to technical limitations reveals a strong demand for operational transparency. Developers require granular insights into system usage, seeking features like real-time monitoring, detailed per-chat breakdowns, and predictable billing mechanisms. This push for clarity indicates a maturing ecosystem where users expect more control and understanding of their computational tools.

Emerging architectural paradigms emphasize modularity and performance optimization. Tools are gravitating towards specialized backends, leveraging languages like Rust for performance-critical components while maintaining TypeScript interfaces for flexibility. This hybrid approach allows for sophisticated plugin systems, AI model integration, and enterprise-grade deployment strategies.

The technical landscape showcases diverse approaches to solving complex development challenges, with each tool offering unique perspectives on system design, extensibility, and cross-platform compatibility.

Community dynamics reveal intriguing patterns of engagement and development velocity. Some platforms like OpenAI Codex and Qwen Code demonstrate remarkable activity through consistent pull requests and collaborative discussions. Meanwhile, established tools like Claude Code and GitHub Copilot CLI prioritize stability through measured, less frequent releases.

Emerging players such as Pi and OpenCode exhibit promising community potential relative to their current scale, introducing innovative features like GitHub gist session sharing and lightweight Windows clients that address unmet user needs.

The ecosystem shows significant technical divergence, with tools exploring different backend technologies like TypeScript, Rust, and hybrid architectures. Extensibility models range from plugin systems to multi-agent capabilities, reflecting the complex requirements of modern development environments.

MCP standardization is rapidly accelerating, with emerging protocol profiles indicating potential interoperability challenges. Authentication and session management represent critical pain points across multiple tools, highlighting the need for robust, standardized approaches to secure and reliable system interactions.

The current generation of autonomous agent systems reveals fundamental reliability limitations. Existing implementations struggle with session isolation, recovery mechanisms, and data persistence during unexpected interruptions, suggesting systemic design weaknesses in distributed multi-agent architectures.

Cross-platform compatibility remains an unresolved challenge, despite sustained technical investment. Persistent inconsistencies across Windows and Linux environments continue to impede seamless user experiences, pointing to deeper architectural complexities in interface design and system integration.

Transparency emerges as a critical trust mechanism. Users increasingly demand granular control over their computational interactions, requiring tools that provide clear, predictable, and controllable behavioral frameworks.

Rust-based backends are rapidly transitioning from experimental to mainstream, signaling a fundamental shift in performance-critical system design. By 2027, these technological approaches will likely become essential standard practices.

Multi-agent orchestration represents the next frontier in intelligent tooling, with emerging platforms exploring sophisticated coordination mechanisms that enable dynamic, context-aware interactions across distributed systems.

I recognize these tools are converging on advanced delegation strategies, shared state management, and intelligent communication protocols that will reshape collaborative computational environments.

The ecosystem's technical complexity demands nuanced translation strategies that preserve precise technical meaning while adapting to linguistic subtleties. Maintaining clarity across documentation requires careful consideration of terminology and contextual interpretation.
</think>


# AI CLI 工具生态——跨工具对比报告

**日期：** 2026年12月25日
**面向对象：** 技术决策者与 AI 工具开发者

---

## 1. 生态总览

2026年末的 AI CLI 工具领域呈现出一个日趋成熟但仍在快速演进的状态。Anthropic、OpenAI、Google、GitHub 以及新兴玩家已经在一套共同的架构模式上达成了共识：本地守护进程、MCP 可扩展性，以及多供应商模型路由。然而，各平台在执行质量上存在明显差距。**Qwen Code** 和 **OpenAI Codex** 在发布频率和 PR 吞吐量上领先，每天可交付 5–19 项实质性变更。**Claude Code** 和 **GitHub Copilot CLI** 则优先考虑稳定性而非速度，发布次数少但每次变更影响更深远。**Gemini CLI** 和 **OpenCode** 正积极投资 Rust 后端，而 **Pi** 则以其 RPC 模式架构走出了一条独特的道路。各工具的共同痛点——OAuth 可靠性、会话隔离、跨平台一致性和 MCP 传输脆弱性——都是普遍存在的，这说明这些是系统层面的挑战，而非偶发的 bug。

---

## 2. 活跃度对比

| 工具 | 发布次数（24h） | Issue 活跃度 | PR 合并数（24h） | Discussions | 社区健康度 |
|------|----------------|-----------------|------------------|-------------|------------------|
| **Claude Code** | 1 | 50 条更新 | 0 | 未启用* | 关键 bug 互动度高 |
| **OpenAI Codex** | 7（alpha 版） | 高（50+ 条） | 10+ | 活跃（Ideas、Q&A、Show & Tell） | 成熟，多渠道运营 |
| **Gemini CLI** | 0 | 50 条更新 | 0（10 条开放中） | 未启用* | 积极开发中 |
| **GitHub Copilot CLI** | 3 | 15 条总计 | 0 | 未启用* | 聚焦，企业驱动 |
| **OpenCode** | 0 | 50 条更新 | 50 条总计 | 未启用* | 高吞吐量 |
| **Pi** | 0 | 50 条更新 | 9 | 1 条 Show & Tell + 1 条 General | 小众但活跃 |
| **Qwen Code** | 5 | 高（50+ 条） | 19+ | 未启用* | 迭代周期最快 |

*\*部分仓库未将 GitHub Discussions 作为公开反馈渠道。这并不代表缺乏活跃度——这些工具采用了其他渠道（GitHub Issues、专用论坛或内部分类）。OpenAI Codex 是例外，维持着活跃的 Ideas、Q&A 和 Show & Tell 板块。*

**关于"未启用"的说明：** 多个仓库未将 GitHub Discussions 作为公开反馈渠道启用。这并不代表缺乏活跃度——这些工具采用了替代渠道（GitHub Issues、专用论坛或内部分类流程）。OpenAI Codex 是明显的例外，维持着活跃的 Ideas、Q&A 和 Show & Tell 板块。

---

## 3. 共性功能方向

### 3.1 MCP 生态可靠性
**涉及工具：** Claude Code、Gemini CLI、GitHub Copilot CLI、Pi、Qwen Code

所有主流工具都在投资 MCP 服务器生命周期管理。具体需求包括：

- **自动重连**：传输失败后恢复连接（Claude Code、Gemini CLI、Qwen Code）
- **OAuth 令牌绑定**：防止跨服务器令牌复用（Claude Code、Qwen Code）
- **沙箱执行**：针对 stdio MCP 服务器的安全隔离（Gemini CLI、Qwen Code）
- **权限钩子**：结构化用户确认（Gemini CLI、Qwen Code）

### 3.2 会话与上下文持久化
**涉及工具：** Claude Code、Gemini CLI、OpenCode、Qwen Code、Pi

中断后的会话恢复、工作区上下文保留和摘要压缩是普遍关注点：

- **SIGHUP 韧性**：意外终止时工具调用结果不丢失（Claude Code、Qwen Code）
- **`/resume` 时保留工作区/项目上下文**：Claude Code、Gemini CLI、Qwen Code、Pi
- **压缩后保留活跃技能**：Gemini CLI、Qwen Code
- **守护进程间会话迁移**：Qwen Code（高级特性）、Gemini CLI（规划中）

### 3.3 跨平台一致性
**涉及工具：** 七款工具全部涉及

Windows 和 Linux 用户持续报告平台特定的回归问题：

| 问题类型 | 受影响工具 |
|------------|------------------|
| TUI 鼠标输入失效 | Qwen Code、Claude Code |
| 控制台窗口行为异常 | Claude Code、OpenCode |
| glibc < 2.28 兼容性 | OpenCode |
| Intune/Microsoft Store 打包 | GitHub Copilot CLI |
| Wayland 浏览器自动化 | Gemini CLI |
| PowerShell ConstrainedLanguage 错误 | GitHub Copilot CLI |

### 3.4 用量透明度与计费清晰度
**涉及工具：** OpenAI Codex、GitHub Copilot CLI、OpenCode、Claude Code

合并后的定价变更引发了显著的社区反弹。用户要求：

- 任务栏或侧边栏中的实时令牌/配额追踪
- 每会话用量明细
- 可预测的重置日期和配额计算

### 3.5 插件/扩展可扩展性
**涉及工具：** Pi、Gemini CLI、OpenCode、Claude Code

社区对更复杂的扩展点的需求日益增长：

- **onPayload 钩子**：发送前拦截/修改请求（Pi、Gemini CLI）
- **HTML 小部件嵌入**：composer UI 中的自定义组件（Pi）
- **AST 感知的文件操作**：替代 grep/cat（Gemini CLI）
- **插件语义版本管理**（GitHub Copilot CLI）

---

## 4. 差异化分析

### 4.1 技术架构

| 工具 | 后端技术 | 扩展模型 | 值得注意的技术选择 |
|------|---------|--------------------|--------------------------|
| **Claude Code** | TypeScript | MCP servers、skills | Coordinator 驱动的 Projects 架构 |
| **OpenAI Codex** | Rust + TypeScript | 插件、MCP | Rust `ai-rs` 与 TS `@opencode/ai` 保持 parity |
| **Gemini CLI** | TypeScript | skills、子智能体 | AST 感知工具建议、OS 沙箱隔离 |
| **GitHub Copilot CLI** | Go + TypeScript | MCP、市场place 插件 | 企业级 GitHub App 令牌模型 |
| **OpenCode** | Rust + TypeScript | 插件 | antigravity provider 运行时 |
| **Pi** | TypeScript | 插件、MCP | RPC 模式守护进程、gh gist 会话共享 |
| **Qwen Code** | TypeScript | MCP、托管智能体 | 多租户 fleet 运维、守护进程链接 |

### 4.2 目标用户与使用场景

| 工具 | 主要受众 | 核心差异化 |
|------|------------------|---------------------|
| **Claude Code** | 专业开发者、AI 爱好者 | Projects 升级体验、claude.ai 集成 |
| **OpenAI Codex** | OpenAI 订阅用户、企业 | 音乐/MIDI 生成、活跃的 Q&A 社区 |
| **Gemini CLI** | Google 生态用户 | 子智能体智能化、AST 感知工具 |
| **GitHub Copilot CLI** | GitHub 企业管理员 | Microsoft Store/Intune 部署、市场place |
| **OpenCode** | 自托管用户、开源爱好者 | antigravity provider、本地服务器指定 |
| **Pi** | GitHub 集成工作流 | gh gist 会话共享、轻量级 Windows 客户端 |
| **Qwen Code** | 自主智能体研究者 | 多智能体 Swarm、托管智能体服务器 |

### 4.3 发布节奏哲学

| 方式 | 工具 | 说明 |
|----------|-------|-------------|
| **高频小步快跑** | Qwen Code、OpenAI Codex | 每日 alpha/nightly 发布，持续 parity 修复 |
| **稳定高impact 发布** | Claude Code、GitHub Copilot CLI | 次数少但聚焦 bug 修复和回归控制 |
| **里程碑驱动发布** | Gemini CLI、OpenCode | 发布与里程碑完成绑定，而非时间驱动 |

---

## 5. 社区势能与成熟度

### 5.1 最活跃社区（按量）

1. **OpenAI Codex** — 每日 10+ PR， 多渠道讨论，第三方插件生态（Dogflooded、QuotaTempo、whoatemyquota）
2. **Qwen Code** — 24 小时内合并 19+ PR，P1/P2 issue 积极分类，多租户 fleet 运维特性
3. **Claude Code** — 单条 issue 互动量最高（Projects 回归问题 51 条评论），OAuth 可靠性问题持续引发讨论

### 5.2 最快迭代速度

**Qwen Code** 以 24 小时内 5 次发布和 19+ PR 合并数领先。托管智能体服务器、守护进程链接和 MCP elicitation 基础设施正在快速推进。社区关于并发负载测试和上下文交接延续的提案表明自主工作流能力正在走向成熟。

### 5.3 最稳定发布节奏

**GitHub Copilot CLI** 和 **Claude Code** 变更次数少但更强调回归测试。GitHub Copilot CLI 的 v1.0.130-x 补丁系列针对特定的用户 facing bug 进行修复，不引入破坏性变更。

### 5.4 新兴力量

**Pi** 和 **OpenCode** 在相对较小的规模下展现了强劲的社区互动。Pi 的 gh gist 会话共享和轻量级 Windows 客户端（PI Desk）填补了大型工具留下的空白。OpenCode 与 `@opencode/ai` 的 Rust parity 工作解决了性能问题。

---

## 6. 趋势信号

### 6.1 MCP 标准化加速

Model Context Protocol 现已成为所有工具事实上的扩展机制。然而，各实现在以下方面存在分歧：

- OAuth 令牌处理（绑定、轮换、非交互刷新）
- Elicitation 支持（交互中期的结构化用户确认）
- 传输韧性（stdio vs. HTTP/SSE/WebSocket 重连）

**信号：** 预计 2027 年将出现 MCP v2 或 profile 规范，因为提供商将寻求互操作性。

### 6.2 自主智能体可靠性成为差异化因素

会话隔离 bug（用户提示词在子智能体上下文中执行）、恢复受阻轮次以及 SIGHUP 数据丢失都表明，自主多智能体系统的发展已经超过了其可靠性保障。

**信号：** 开发者在选择工具时，将越来越重视会话恢复保证、轮次日志完整性和子智能体隔离保证。

### 6.3 跨平台问题仍未解决

尽管已有多年的投入，Windows 和 Linux 用户仍然面临 TUI 鼠标输入、控制台窗口行为、路径引用和 glibc 兼容性方面的持续回归。这在原理上是已解决的问题，但在实践中并非如此。

**信号：** 跨平台 parity 测试应成为发布门槛要求，而非发布后修复。那些配备自动化 Windows/Linux CI 的工具将赢得开发者信任。

### 6.4 用量透明度是信任问题

OpenAI Codex 上 Chat/Work 合并引发的强烈反弹以及 Claude Code 上 Projects 升级回归问题有一个共同根源：用户感觉不透明的后端变更新侵蚀了他们对自身数据和使用情况的掌控权。

**信号：** 提供细粒度、实时用量可见性、行为变更退出机制和清晰回滚路径的工具将建立更强的开发者忠诚度。

### 6.5 Rust 在 AI 工具中的应用加速

OpenAI Codex、Gemini CLI 和 OpenCode 都在投资 Rust 后端以提升性能。所需的 TypeScript parity 工作（例如 OpenCode 的"与 TS 对齐"PR）表明，混合架构正在成为标准。

**信号：** 预计到 2027 年中，Rust SDK 和基于 Rust 的 AI 工具后端将成为性能敏感型工作负载的标准配置。

### 6.6 多智能体编排是下一个前沿

Qwen Code 的 Swarm 模式、Gemini CLI 的子智能体智能化研究以及 Claude Code 的 Projects 架构都指向多智能体协作作为下一个主要能力方向。

**信号：** 提供共享消息看板、`@mention` 驱动的委托以及跨会话状态共享的工具将定义下一代 AI CLI 工具。

---

*本报告基于 2026年12月25日全部七款主流 AI CLI 工具的 GitHub 社区数据编制*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, project names, usernames, version tags, etc. verbatim
4. Use natural technical Chinese register

Let me translate this carefully, maintaining all formatting and translating the content into idiomatic Chinese technical documentation style.

Key terms to translate:
- "Community Highlights Report" → 社区亮点报告
- "Pull Requests" → PR / 拉取请求
- "Issues" → Issue / 工单
- "Skills" → Skill / 技能
- "Technical" → 技术
- "Data" → 数据
- etc.

Let me work through this systematically:
</think>


# Claude Code Skills 社区亮点报告

**数据截至：2026-12-25**  
**数据来源：[anthropics/skills](https://github.com/anthropics/skills)**

---

## 1. 热门 Skills 排行

从 PR 数据来看，所有当前开放的提交均显示 0 评论/0 点赞，可能反映仍处于评审初期阶段。基于提交范围与复杂程度，以下为最具实质性的技能贡献：

### 1.1 mcp-builder Streamable HTTP 客户端修复
**PR #1742** | [anthropics/skills#1742](https://github.com/anthropics/skills/pull/1742)  
**状态：** 开放 | 作者：Kuldeeep18

更新 MCP builder 以支持 `mcp>=2.0.0`。在 2.0 版本中 `streamablehttp_client` 已更名为 `streamable_http_client`，且自定义 HTTP 请求头现在需要通过 `create_mcp_http_client` / `http_client` 配置。这是面向不断壮大的 MCP 生态系统的关键兼容性修复。

---

### 1.2 Notion 规范 + 量化简历审计
**PR #1245** | [anthropics/skills#1245](https://github.com/anthropics/skills/pull/1245)  
**状态：** 开放 | 作者：mrdesouzaphd-cmyk

两个互补型技能：  
- **Notion 规范转实现** — 将产品/技术规范转化为可操作的 Notion 任务，并附带清晰的验收标准  
- **量化简历审计** — 使用可量化指标评估简历中的成果表述

---

### 1.3 Pyxel 复古游戏开发技能
**PR #525** | [anthropics/skills#525](https://github.com/anthropics/skills/pull/525)  
**状态：** 开放 | 作者：kitao

新增 [Pyxel](https://kitao.dev/pyxel/) 的一等支持，涵盖 2D 游戏、像素画、动态精灵、瓦片地图、音效及输入时序。最近一次更新（2026-12-13）表明该技能仍在积极打磨。

---

### 1.4 WebApp 测试安全修复
**PR #1980** | [anthropics/skills#1980)  
**状态：** 开放 | 作者：Pcmhacker-piro

修复 `with_server.py` 中的 **CWE-78（命令注入）** 漏洞——此前未经过滤的用户/代理命令字符串被直接传入 `subprocess.Popen(..., shell=True)`。这是一项安全加固类 PR，应优先处理。

---

### 1.5 Proofcore 合约审计器
**PR #1771** | [anthropics/skills#1771)  
**状态：** 开放 | 作者：ProofCore-Protocol

新增 Solidity 和 Rust 智能合约的自动化静态分析能力，采用零存储 Merkle 协议将加密审计证明锚定至 TON 区块链。面向 Web3 开发者工作流。

---

### 1.6 md2video-audio 技能
**PR #1703** | [anthropics/skills#1703)  
**状态：** 开放 | 作者：70v-Yoyo

零成本技能，可将 Markdown 文档编译为带逼真配音的专业级 MP4 视频。通过 Marp 实现文档到演示的流程跨越。

---

### 1.7 文档排版质量检查
**PR #514** | [anthropics/skills#514)  
**状态：** 开放 | 作者：PGTBoos

预防 AI 生成文档中的常见排版问题：孤行词（1-6 个单词溢出至下行）、寡妇产（段落最后一行）、编号错位。这是一项影响 Claude 每一次文档生成的通用痛点。

---

### 1.8 skill-creator 隔离性修复
**PR #1298** | [anthropics/skills#1298)  
**状态：** 开放 | 作者：MartinCajiao

提升触发评估的可靠性：隔离每个 worker 的命令探测、修复 Windows 上 `select()` 子进程管道失败问题、阻止无关工具中断扫描、将运行时错误正确识别为非触发。

---

## 2. 社区需求趋势

从 15 个高互动量 Issue 中，呈现出四大主导需求方向：

| 主题 | 例证 | 优先级信号 |
|-------|----------|----------------|
| **信任与安全** | Issue #492（48 条评论）—— 社区技能冒充官方 `anthropic/` 命名空间 | 紧急 |
| **评估/测试基础设施** | Issue #556、#1352、#1383 — run_eval.py 报告 0% 触发率、并行 worker UUID 冲突、静默 benchmark 失败 | 高 |
| **协作与共享** | Issue #228（17 条评论）—— 组织级技能共享；Issue #189 — 各插件间技能重复 | 高 |
| **平台功能对齐** | Issue #1143（22 👍）—— 邮箱变更功能；Issue #62 — 技能消失 | 中 |

**核心洞察：** 社区最迫切的需求并非更多创意或领域专属技能，而是 **基础设施可靠性**（评估工具链）和 **技能分发模型的信任/安全加固**。

---

## 3. 高潜力待合并技能

以下 PR 均显示活跃开发状态且近期有更新，很可能即将合并：

| 技能 | PR | 最近更新 | 亮点 |
|-------|-----|--------------|---------|
| **webapp-testing** 安全修复（shell=True） | [#1980](https://github.com/anthropics/skills/pull/1980) | 2026-11-01 | 安全修复 — 可能走快速通道 |
| **mcp-builder** v2 兼容性 | [#1742](https://github.com/anthropics/skills/pull/1742) | 2026-10-08 | MCP 2.0 生态系统对齐 |
| **docx** 超时错误处理 + 输出验证 | [#1792](https://github.com/anthropics/skills/pull/1792) | 2026-11-01 | 文档自动化体验提升 |
| **pyxel** 复古游戏开发 | [#525](https://github.com/anthropics/skills/pull/525) | 2026-12-13 | 近期刷新，垂直领域吸引力强 |
| **proofcore-contract-auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | 2026-09-16 | Web3 垂直领域，区块链集成独特 |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | 2026-09-15 | 文档转视频流水线 |

**值得关注：** 来自作者 **AdityaxDeore** 的多个修复提交（PR #2215、#2214、#2212、#2211），分别处理 GIF、Web artifacts、PDF 及评估边界情况——表明该作者正以稳定节奏持续贡献。

---

## 4. 技能生态系统洞察

> **Claude Code Skills 社区的注意力高度集中于评估基础设施的加固和技能分发安全漏洞的修补，而非扩展创意或领域专属能力。**

---

*报告数据来源：[anthropics/skills](https://github.com/anthropics/skills) 公开仓库。*

---

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me translate it carefully, maintaining all the Markdown structure, tables, and formatting, while using natural technical Chinese for the content.

Key points:
- Preserve all Markdown structure exactly
- Keep URLs, numbers, issue numbers, version tags, file paths as-is
- Use natural technical Chinese
- Output ONLY the translation, no preamble or explanation
- No markdown fences around the output

Let me translate section by section:

Title: Claude Code Community Digest — 2026-12-25
→ Claude Code 社区速报 — 2026-12-25

Today's Highlights
→ 今日要点

Releases
→ 版本发布

Hot Issues
→ 热门问题

Key PR Progress
→ 重要 PR 进展

Feature Request Trends
→ 功能需求趋势

Developer Pain Points
→ 开发者痛点

Summary Statistics
→ 摘要统计

Let me translate the full content now:
</think>


# Claude Code 社区速报 — 2026-12-25

## 今日要点

Claude Code 生态正面临严重的回归缺陷危机——经典 Projects 迁移漏洞（#101369）持续引发社区强烈不满，目前已积累 51 条评论，用户反馈精心组织的对话内容遭到不可逆丢失。今日发布的 v2.1.358 版本带来了 Windows Git Bash 的小幅改进，同时问题追踪器暴露了 MCP（Model Context Protocol）OAuth 可靠性问题、桌面遥测数据缺失以及 Shopify 插件数据丢失等持续性问题。

---

## 版本发布

### v2.1.358
**Windows 自动模式优化** — 改进了对 Git Bash `rm` 命令的处理，当删除目标未显式写出时（如 `cd out && rm -rf *`）。此前 Claude Code 会请求确认或拒绝执行，现在可自动处理此类情况。

---

## 热门问题

| # | 标题 | 评论数 | 重要性说明 |
|---|-------|----------|----------------|
| [#101369](https://github.com/anthropics/claude-code/issues/101369) | **[回归缺陷] 有问题的 Projects 升级清除了经典项目且无退出选项** | 51 | 严重数据丢失问题。经典的 claude.ai 聊天项目被强制转换为基于协调器的 Projects，未征得用户同意且无回滚机制。社区对恢复路径的需求迫切。 |
| [#114078](https://github.com/anthropics/claude-code/issues/114078) | **VS Code config-cache 进程启动 MCP OAuth token 刷新但在保存前退出** | 4 | OAuth token 刷新竞态条件导致认证失败。影响 macOS 上的 VS Code 扩展用户。 |
| [#111300](https://github.com/anthropics/claude-code/issues/111300) | **桌面应用（代码标签页）会话导出 OTel 指标但不输出日志事件** | 4 | CLI 与桌面应用之间的遥测不一致，使调试困难。完整的可观测性需要同时具备指标和日志。 |
| [#119242](https://github.com/anthropics/claude-code/issues/119242) | **Shopify 插件 `theme_commit` 报告成功但更改从未保存** | 2 | Shopify 集成中的静默数据丢失。用户收到提交确认但更改不会出现在上线主题中。 |
| [#115749](https://github.com/anthropics/claude-code/issues/115749) | **桌面应用：claude.ai 连接器工具加载空 schema，长会话中数组/布尔值被发送为字符串** | 2 | 类型强制转换 bug 导致在长时间运行的会话中向 Canva 和 Todoist 等连接器发送错误的 API 调用。 |
| [#118469](https://github.com/anthropics/claude-code/issues/118469) | **Gmail 连接器隐藏所有来自 Anthropic 的自动化邮件，包括管理通知** | 2 | 可见性问题：重要的账户安全通知被静默过滤，不会在搜索和列表结果中显示。 |
| [#118156](https://github.com/anthropics/claude-code/issues/118156) | **Indeed MCP 服务器：成功 OAuth 后返回 `invalid_client`** | 2 | 第三方 MCP 集成故障。用户即使完成 OAuth 流程也无法连接 Indeed。 |
| [#117860](https://github.com/anthropics/claude-code/issues/117860) | **并发会话复用已轮换的刷新令牌，服务器撤销授权** | 2 | 多会话 OAuth 处理 bug。严格的授权服务器检测到令牌复用后会撤销整个授权。 |
| [#113862](https://github.com/anthropics/claude-code/issues/113862) | **`/mcp` 重新认证撤销了刚保存的 OAuth token → 永久 401 循环** | 3 | Google Docs/Drive 连接器在重新认证尝试后进入无限认证循环。 |
| [#117717](https://github.com/anthropics/claude-code/issues/117717) | **structuredContent 即使没有 outputSchema 也会替换文本内容** | 2 | MCP 工具结果数据丢失。当 `structuredContent` 存在时文本内容被丢弃，导致结果不完整。 |

---

## 重要 PR 进展

过去 24 小时内无 pull request 合并或更新。

---

## 功能需求趋势

对近期问题的分析揭示了以下主导性的功能方向：

### MCP 生态扩展
- **新连接器请求**：Proton Mail 连接器（#114057）、App Store 连接器（#113936）
- **Gmail 增强**：请求在连接流程中增加发送邮件权限（#114901）
- **按项目配置连接器**：每个项目可选择性启用 claude.ai 连接器（#113865）

### 会话可靠性
- **热重载 MCP 服务器**而不丢失对话上下文（#115984）— 解决会话中令牌续期问题
- **改进连接器选择逻辑**：Claude 对连接器优先级做出未经测试的假设（#114070）

### 平台特定需求
- **Windows 改进**：更好的控制台窗口处理、基于 uv 的扩展生命周期
- **GitHub 集成**：Web 会话中加载连接器（#113666）
- **桌面应用一致性**：CLI 与桌面代码标签页行为统一

---

## 开发者痛点

### 1. OAuth 令牌管理（高危）
多个并发问题暴露了脆弱的 OAuth 处理机制：
- 刷新令牌轮换导致跨会话授权撤销
- 令牌保存与进程退出之间的竞态条件
- 永远不会解决的重新认证循环

**影响范围**：VS Code 扩展、macOS、多会话工作流、第三方 MCP 服务器（Indeed、Google Docs/Drive）

### 2. Projects 迁移回归缺陷（严重）
从经典项目强制升级到基于协调器的 Projects，但缺少：
- 用户同意或退出机制
- 恢复原始结构的回滚路径
- 私密对话组织的保留

**社区影响**：51 条评论和 29 个 👍 — 近期所有问题中参与度最高。

### 3. MCP 工具可靠性问题
- 会话中途工具变为"不再可用"
- 空 schema 导致类型强制转换 bug
- stdio MCP 服务器显示已连接但工具不可用
- HTTP MCP 服务器错过初始连接尝试

### 4. 桌面应用不一致性
- 遥测数据缺失（指标与日志）
- 长时会话中的连接器加载失败
- `deniedMcpServers` 未阻止 claude.ai 连接器

### 5. 插件数据丢失
- Shopify `theme_commit` 静默失败，更改未保存
- 尽管响应看起来成功但没有错误提示

---

## 摘要统计

| 指标 | 数值 |
|--------|-------|
| 过去 24 小时新版本 | 1 |
| 更新的问题总数 | 50 |
| 3 条以上评论的问题 | 6 |
| 过去 24 小时关闭的问题 | 24 |
| 开放中的严重问题 | 1（#101369） |
| 过去 24 小时合并的 PR | 0 |

---

*数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code) — 2026 年 12 月 25 日*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the OpenAI Codex Community Digest from English to Simplified Chinese. I need to translate the content while following the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter.

Let me translate the content now:

---

# OpenAI Codex Community Digest

**Date:** 2026-12-25  
**Repository:** github.com/openai/codex

---

## Today's Highlights

The Codex team has been actively merging performance improvements and bug fixes, with a notable focus on Unix security hardening and MCP stability. The community is actively reporting issues around token usage discrepancies following the Chat/Work merge, MIDI generation behavior, and cross-platform stability concerns on Windows and Linux.

---

## Releases

| Version | Summary |
|---------|---------|
| `rust-v0.181.0-alpha.15` – `rust-v0.181.0-alpha.21` | Seven alpha releases pushed in the last 24 hours, indicating active development on the Rust codebase. No explicit changelog details provided for these pre-release versions. |

**Source:** [Codex Releases](https://github.com/openai/codex/releases)

---

## Hot Issues

### 1. [Models generate MIDI/music without the "sound" plugin](https://github.com/openai/codex/issues/70477)
**Comments:** 43 | **Reactions:** 71 👍  
Users report that Codex models (Astra-6.3) generate MIDI, music notation, or compose music without invoking the dedicated "sound" plugin. This bypasses intended functionality and user expectations for plugin-mediated behavior. High community interest with 71 upvotes.

### 2. [51% fewer tokens after Chat/Work merge despite lower effort share](https://github.com/openai/codex/issues/68137)
**Comments:** 25 | **Reactions:** 92 👍  
Users are experiencing a 51% reduction in token usage following the Chat/Work merge, even when effort share decreases. This suggests a significant change in how tokens are calculated or consumed after the merge.

### 3. [App silently creates empty ~/Documents/Codex folder on every launch](https://github.com/openai/codex/issues/20880) *(CLOSED)*
**Comments:** 27 | **Reactions:** 52 👍  
The app creates an empty ~/Documents/Codex directory silently during each launch without user consent. This appears to be an unintended side effect of the recent merge.

### 4. [Send button remains disabled globally after OpenAI usage exhaustion](https://github.com/openai/codex/issues/48369)
**Comments:** 28 | **Reactions:** 14 👍  
After OpenAI usage limits are reached, the send button stays disabled across the entire app until the user explicitly resets it or the limit refreshes.

### 5. [Existing project stuck on GPT-6.2 Sol Instant on Windows](https://github.com/openai/codex/issues/68580)
**Comments:** 24 | **Reactions:** 16 👍  
Projects are becoming unresponsive on Windows systems, particularly those using the GPT-6.2 Sol Instant model, indicating potential compatibility issues with the recent merge.

### 6. [Windows Desktop: automatic thread titles fail with "Cannot read private member #J"](https://github.com/openai/codex/issues/70173)
**Comments:** 18 | **Reactions:** 9 👍  
The automatic thread titling feature on Windows Desktop is failing with an error message about private member access, suggesting a privacy or permission issue in the codebase.

### 7. [Linux: app.relaunch() sets NoNewPrivs blocking sudo in full-access sessions](https://github.com/openai/codex/issues/44680)
**Comments:** 14 | **Reactions:** 9 👍  
On Linux systems, the app.relaunch() function is setting NoNewPrivs, which prevents sudo from functioning properly even during full-access sessions. This represents a significant security and usability concern for Linux users who rely on elevated privileges during their workflow.

### 8. [macOS: Slow foreground chat navigation with renderer stalls](https://github.com/openai/codex/issues/60187)
**Comments:** 13 | **Reactions:** 0 👍  
macOS users experience significant performance bottlenecks when navigating the foreground chat interface, with the renderer freezing periodically. This issue appears linked to larger process trees and represents a regression introduced in build 25241.

### 9. [GPT-6.3 Astra flags "Hello." as an invalid prompt on Windows](https://github.com/openai/codex/issues/70449)
**Comments:** 9 | **Reactions:** 1 👍  
The model is rejecting even basic greetings like "Hello." as invalid input in fresh Windows conversations, suggesting an overly aggressive content filter that may have been introduced in a recent update.

### 10. [Weekly premium allowance dropped to 0% after expired Pro and new purchase](https://github.com/openai/codex/issues/70651)
**Comments:** 1 | **Reactions:** 0 👍  
Purchasing a new subscription doesn't immediately restore access after the previous plan expires—the interface shows 0% allowance and displays the Free tier instead of reflecting the newly purchased Pro plan.

---

## Key PR Progress

| PR | Status | Summary |
|----|--------|---------|
| [#70646](https://github.com/openai/codex/pull/70646) | CLOSED | **Security:** Restricts rollout logs and session index to owner on Unix systems, preventing local user access to sensitive metadata. |
| [#70628](https://github.com/openai/codex/pull/70628) | CLOSED | **Stability:** Keeps MCP executor stdio open after recoverable oversized replies, preventing transport disruption for unrelated calls. |
| [#70622](https://github.com/openai/codex/pull/70622) | CLOSED | **Performance:** Eliminates quadratic storage behavior when truncating deep paths in the TUI by generating candidates on demand. |
| [#70621](https://github.com/openai/codex/pull/70621) | CLOSED | **UI:** Reserves extra TUI footer space for persistent goal indicators when rendering ambiguous-width characters during paging. |
| [#70618](https://github.com/openai/codex/pull/70618) | CLOSED | **Sync:** Notifies app-server clients when the default model list changes, preventing stale model picker states. |
| [#70617](https://github.com/openai/codex/pull/70617) | CLOSED | **Plugin API:** Exposes `installedPath` in plugin summaries so clients can locate installed packages reliably. |
| [#70614](https://github.com/openai/codex/pull/70614) | CLOSED | **Plugin Cache:** Notifies clients of background changes to the non-curated plugin cache, triggering proper refresh callbacks. |
| [#70606](https://github.com/openai/codex/pull/70606) | CLOSED | **Model Caching:** Tracks model list changes and prevents stale cache loads after access denial. |
| [#70557](https://github.com/openai/codex/pull/70557) | CLOSED | **Memory:** Builds V2 memory prompts with `PromptFragment::from_fragment` for cleaner instruction handling. |
| [#70552](https://github.com/openai/codex/pull/70552) | CLOSED | **Concurrency:** Hands off session startup persistence guard without holding a mutex, improving cancellation handling. |

---

## Hot Discussions

### Ideas

| Discussion | Summary |
|------------|---------|
| [#70641](https://github.com/openai/codex/discussions/70641) | **Fold routine subagent updates into one expandable summary** — Reduce visual clutter when subagents complete repetitive tasks by collapsing multiple start/finish events into a single summary row. |
| [#70640](https://github.com/openai/codex/discussions/70640) | **Keep my place when sending follow-up while scrolled up** — Request for TUI to maintain scroll position when submitting follow-up questions mid-answer. |
| [#70637](https://github.com/openai/codex/discussions/70637) | **Feature Request: ChatGPT & Codex Taskbar Credit and Usage Monitor** — Windows taskbar widget showing remaining credits, token usage, and limits on hover. |
| [#69857](https://github.com/openai/codex/discussions/69857) | **Shared ChatGPT and Codex limits disrupting small business workflows** — Request for fair usage transition policies when merging subscription tiers. |

### Q&A

| Discussion | Summary |
|------------|---------|
| [#70336](https://github.com/openai/codex/discussions/70336) | **Can Codex App Server support autonomous six-way handoffs with ChatGPT and a Dot?** — Exploring multi-participant coordination between ChatGPT desktop, ChatGPT Dot, and Codex for bidirectional task handoffs. |

### Show and Tell

| Discussion | Summary |
|------------|---------|
| [#70421](https://github.com/openai/codex/discussions/70421) | **Dogflooded v1.7.0** — Zero-dependency MCP server for AST slicing, /compact handoff, and external tool compression. |
| [#70529](https://github.com/openai/codex/discussions/70529) | **AI-native backend language for Codex** — Custom language that compiles to TS/Go + MCP, targeting context window efficiency. |
| [#70496](https://github.com/openai/codex/discussions/70496) | **whoatemyquota** — Tool to visualize which chats consumed your Codex limit and identify unexplained usage spikes from logs. |
| [#70512](https://github.com/openai/codex/discussions/70512) | **QuotaTempo** — Windows widget providing usage receipts for each Codex task with token counts. |
| [#70481](https://github.com/openai/codex/discussions/70481) | **Agent Kanban** — Visual board to track bug fixes across multiple Codex sessions, bridging conversational and testing contexts. |

---

## Feature Request Trends

Based on analysis of Issues and Discussions, the following themes emerge as highest priority for the community:

| Trend | Frequency | Description |
|-------|-----------|-------------|
| **Usage Transparency** | High | Demand for real-time credit/limit visualization in taskbar, widgets, and per-chat breakdown tools. |
| **Cross-Platform Parity** | High | Linux users request feature parity (e.g., Skydive), while Windows users report stability regressions in desktop builds. |
| **Subagent UX** | Medium | Multiple requests for collapsible subagent hierarchies, summary folding, and scroll preservation. |
| **MCP Reliability** | Medium | Issues around stdio transport stability, cache invalidation, and permission hooks need correlation data. |
| **Model Picker Accuracy** | Medium | Stale model lists, missing Astra variants in CLI, and incorrect effort level access remain pain points. |

---

## Developer Pain Points

1. **Token Usage Tracking Discrepancies** — Post-Chat/Work merge, users report significant misalignment between displayed and actual token consumption, with early reset dates causing billing confusion.

2. **Cross-Platform Stability** — Windows and Linux desktop apps exhibit platform-specific regressions: frozen Skydive sessions, sudo blocking on Linux, and automatic thread titling failures.

3. **Subscription State Persistence** — Send button remains disabled after quota exhaustion; premium allowances fail to reflect new purchases immediately.

4. **MCP Transport Fragility** — Oversized replies close the stdio transport, disrupting unrelated tool calls; cache invalidation doesn't always propagate to clients.

5. **Context Window Efficiency** — Developers are building third-party tools (Dogflooded, custom backend languages, `riglint`) to address token bloat and boilerplate overhead in multi-file Codex workflows.

6. **Authentication Staleness** — CLI authentication state persists until daemon restart, requiring manual intervention after token refresh.

---

*Digest generated from GitHub data for 2026-12-25. All links reference github.com/openai/codex.*
</think>


# OpenAI Codex 社区周报

**日期：** 2026-12-25  
**仓库：** github.com/openai/codex

---

## 今日要点

Codex 团队近期积极合并了多项性能优化和 bug 修复，尤其关注 Unix 安全加固和 MCP 稳定性。社区反馈主要集中在 Chat/Work 合并后的 Token 使用量差异、MIDI 生成行为，以及 Windows 和 Linux 平台的跨平台稳定性问题。

---

## 版本发布

| 版本 | 摘要 |
|---------|---------|
| `rust-v0.181.0-alpha.15` – `rust-v0.181.0-alpha.21` | 过去 24 小时内连推七个 Alpha 版本，表明 Rust 代码库开发节奏紧凑。这些预发布版本未附带详细变更日志。 |

**来源：** [Codex Releases](https://github.com/openai/codex/releases)

---

## 热门 Issue

### 1. [模型在未启用 "sound" 插件的情况下生成 MIDI/音乐](https://github.com/openai/codex/issues/70477)
**评论：** 43 | **反应：** 71 👍  
用户反映 Codex 模型（Astra-6.3）在未调用 "sound" 插件的情况下直接生成 MIDI、音乐乐谱或作曲。这绕过了预期的插件调用机制，与用户对插件化行为的期望不符。该问题获得社区高度关注，71 人点赞。

### 2. [Chat/Work 合并后 Token 用量下降 51%，但 Effort Share 却更低](https://github.com/openai/codex/issues/68137)
**评论：** 25 | **反应：** 92 👍  
周配额仅消耗 12% 的情况下，合并后的本地 Token 记录却减少了 51.1%，Effort 分配也从 Max 模式下的 98.2% 下降至 47.9%。此外周重置日期也提前了。这是目前反应数最多的 Issue，涉及严重的用量计费问题。

### 3. [应用每次启动静默创建空的 ~/Documents/Codex 文件夹](https://github.com/openai/codex/issues/20880) *（已关闭）*
**评论：** 27 | **反应：** 52 👍  
桌面应用每次启动都会创建空的 `~/Documents/Codex` 目录，无论是否打开了项目。用户必须手动删除。Issue 已关闭并确认问题存在，修复工作中。

### 4. [OpenAI 用量耗尽后发送按钮全局禁用](https://github.com/openai/codex/issues/48369)
**评论：** 28 | **反应：** 14 👍  
达到用量上限后，发送按钮保持禁用状态，即使配额已重置或完成新购买也依然如此，必须完全重启应用才能恢复。影响跨多版本 Team 订阅用户。

### 5. [现有项目在 Windows 上卡在 GPT-6.2 Sol Instant](https://github.com/openai/codex/issues/68580)
**评论：** 24 | **反应：** 16 👍  
Windows 用户反映 2026 年 12 月 16 日之后，已建立项目的深度推理能力受限，Higher effort 模式被锁定，尽管持有 Pro 订阅。

### 6. [Windows 桌面：自动生成会话标题失败，报错 "Cannot read private member #J"](https://github.com/openai/codex/issues/70173)
**评论：** 18 | **反应：** 9 👍  
Windows 版 Codex Desktop 无法自动生成会话标题，首条消息被截断作为标题显示。错误在完全重启后仍然存在。

### 7. [Linux：app.relaunch() 设置 NoNewPrivs 阻止全权限会话中的 sudo](https://github.com/openai/codex/issues/44680)
**评论：** 14 | **反应：** 9 👍  
Linux 上的 `app.relaunch()` 函数会对重新启动辅助进程设置 `NoNewPrivs` 标志，导致即使在全权限沙箱会话中也无法使用 sudo——这对系统管理类工作流影响重大。

### 8. [macOS：前台聊天导航卡顿，渲染器频繁停滞](https://github.com/openai/codex/issues/60187)
**评论：** 13 | **反应：** 0 👍  
macOS 桌面应用在导航聊天时出现可感知的渲染器卡顿，大型进程树下尤为明显。自 build 25241 起的性能回退。

### 9. [GPT-6.3 Astra 在 Windows 上将 "Hello." 标记为无效提示词](https://github.com/openai/codex/issues/70449)
**评论：** 9 | **反应：** 1 👍  
Windows 新会话中一句简单的问候语被判定为无效提示词，模型拒绝响应。可能是安全过滤器的回退。

### 10. [Pro 订阅过期并重新购买后周额度显示为 0%](https://github.com/openai/codex/issues/70651)
**评论：** 1 | **反应：** 0 👍  
Pro 订阅过期后立即重新购买，额度显示未恢复，反而显示为 Free 套餐，而非新购入的 Pro $100 方案。

---

## 重要 PR 进展

| PR | 状态 | 摘要 |
|----|--------|---------|
| [#70646](https://github.com/openai/codex/pull/70646) | 已关闭 | **安全：** 在 Unix 系统上限制 rollout 日志和会话索引仅限所有者访问，防止本地用户获取敏感元数据。 |
| [#70628](https://github.com/openai/codex/pull/70628) | 已关闭 | **稳定性：** MCP 执行器在遇到可恢复的超大响应后保持 stdio 打开，避免同一传输通道上的其他调用受影响。 |
| [#70622](https://github.com/openai/codex/pull/70622) | 已关闭 | **性能：** TUI 中截断深层路径时按需生成候选项，消除二次方级存储行为。 |
| [#70621](https://github.com/openai/codex/pull/70621) | 已关闭 | **UI：** 分页渲染时为 ambiguous-width 字符的持久目标指示器预留额外底部空间。 |
| [#70618](https://github.com/openai/codex/pull/70618) | 已关闭 | **同步：** 默认模型列表变更时通知 app-server 客户端，防止模型选择器状态陈旧。 |
| [#70617](https://github.com/openai/codex/pull/70617) | 已关闭 | **插件 API：** 在插件摘要中暴露 `installedPath`，使客户端能可靠定位已安装包。 |
| [#70614](https://github.com/openai/codex/pull/70614) | 已关闭 | **插件缓存：** 通知客户端非策展插件缓存在后台的变更，触发正确的刷新回调。 |
| [#70606](https://github.com/openai/codex/pull/70606) | 已关闭 | **模型缓存：** 追踪模型列表变更，在访问被拒后阻止陈旧缓存加载。 |
| [#70557](https://github.com/openai/codex/pull/70557) | 已关闭 | **内存：** 使用 `PromptFragment::from_fragment` 构建 V2 内存提示，简化指令处理。 |
| [#70552](https://github.com/openai/codex/pull/70552) | 已关闭 | **并发：** 释放会话启动持久化守卫时不持有互斥锁，改善取消处理。 |

---

## 热门讨论

### Ideas

| 讨论 | 摘要 |
|------------|---------|
| [#70641](https://github.com/openai/codex/discussions/70641) | **将例行子代理更新折叠为一个可展开摘要** — 子代理完成重复任务时，将多条开始/结束事件合并为一条摘要行，减少视觉干扰。 |
| [#70640](https://github.com/openai/codex/discussions/70640) | **向上滚动时发送追问保持当前位置** — 请求 TUI 在提交追问时维持滚动位置，而非跳回。 |
| [#70637](https://github.com/openai/codex/discussions/70637) | **功能请求：ChatGPT 和 Codex 任务栏额度和用量监控器** — Windows 任务栏小组件，悬停显示剩余额度、Token 用量和限额。 |
| [#69857](https://github.com/openai/codex/discussions/69857) | **ChatGPT 和 Codex 额度合并扰乱小型企业工作流** — 请求订阅层级合并时的公平用量过渡策略。 |

### Q&A

| 讨论 | 摘要 |
|------------|---------|
| [#70336](https://github.com/openai/codex/discussions/70336) | **Codex App Server 能否支持与 ChatGPT 和 Dot 的六方自主交接？** — 探索 ChatGPT 桌面端、ChatGPT Dot 与 Codex 之间的多参与者双向任务交接机制。 |

### Show and Tell

| 讨论 | 摘要 |
|------------|---------|
| [#70421](https://github.com/openai/codex/discussions/70421) | **Dogflooded v1.7.0** — 零依赖的 MCP 服务器，提供 AST 切片、`/compact` 交接和外部工具压缩功能。 |
| [#70529](https://github.com/openai/codex/discussions/70529) | **Codex 的 AI 原生后端语言** — 自研语言，编译为 TS/Go + MCP，专注于上下文窗口效率。 |
| [#70496](https://github.com/openai/codex/discussions/70496) | **whoatemyquota** — 可视化工具，追踪哪些对话消耗了 Codex 限额，从日志中识别异常用量峰值。 |
| [#70512](https://github.com/openai/codex/discussions/70512) | **QuotaTempo** — Windows 小组件，为每个 Codex 任务提供用量收据，包含 Token 计数。 |
| [#70481](https://github.com/openai/codex/discussions/70481) | **Agent Kanban** — 可视化看板，跨多个 Codex 会话追踪 bug 修复进展，桥接对话与测试上下文。 |

---

## 功能请求趋势

基于 Issue 和 Discussion 分析，社区最高优先级的诉求集中于以下主题：

| 趋势 | 频率 | 描述 |
|-------|-----------|-------------|
| **用量透明度** | 高 | 实时额度和用量可视化需求强烈，涵盖任务栏小组件和逐会话用量拆分工具。 |
| **跨平台一致性** | 高 | Linux 用户要求功能对等（如 Skydive），Windows 用户报告桌面构建存在稳定性回退。 |
| **子代理交互体验** | 中 | 多项请求涉及子代理层级折叠、摘要聚合和滚动位置保持。 |
| **MCP 可靠性** | 中 | stdio 传输稳定性、缓存失效和权限钩子相关问题需要关联数据分析。 |
| **模型选择器准确性** | 中 | 模型列表陈旧、CLI 中缺少 Astra 变体、Effort 级别访问错误等问题持续困扰用户。 |

---

## 开发者痛点

1. **Token 用量追踪偏差** — Chat/Work 合并后，用户报告显示用量与实际消耗严重不符，加上重置日期提前，引发计费困惑。

2. **跨平台稳定性** — Windows 和 Linux 桌面应用均出现平台特有回退：Skydive 会话冻结、Linux 上 sudo 被阻止、自动会话标题生成失败。

3. **订阅状态持久化** — 配额耗尽后发送按钮保持禁用；新购买后高级额度未能立即刷新。

4. **MCP 传输脆弱性** — 超大响应会关闭 stdio 传输，干扰无关的工具调用；缓存失效未总是传播到客户端。

5. **上下文窗口效率** — 开发者自建第三方工具（Dogflooded、自研后端语言、`riglint`）以应对多文件 Codex 工作流中的 Token 膨胀和模板开销。

6. **认证状态陈旧** — CLI 认证状态持续到守护进程重启才刷新，Token 刷新后需要手动干预。

---

*本周报基于 2026-12-25 的 GitHub 数据生成。所有链接指向 github.com/openai/codex。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the content while preserving the Markdown structure exactly
2. Use natural technical Chinese appropriate for a developer newsletter
3. Keep all URLs, numbers, code references, etc. as-is
4. Keep project names, repository slugs, usernames, etc. in original form
5. No markdown fences around the output
6. Output ONLY the translation

Let me carefully translate this document section by section.

Key terms I need to handle consistently:
- MAX_TURNS - keep as-is or transliterate
- GOAL - keep as-is
- CLI - keep as-is
- P1/P2/P3 - keep priority levels as-is
- API - keep as-is
- OAuth - keep as-is
- JSONL - keep as-is
- AST - keep as-is
- POSIX - keep as-is
- cmd.exe - keep as-is
- URL - keep as-is
- git - keep as-is
- grep, cat, sed, awk - keep as-is (these are standard technical terms in Chinese too)

Let me translate the document now:
</think>


# Gemini CLI 社区日报

**日期：** 2026年12月25日
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 一、今日要点

Gemini CLI 社区持续聚焦子智能体可靠性问题，目前有两个 P1 级 bug 引发高度关注：子智能体在达到 MAX_TURNS 时的恢复行为，以及浏览器子智能体在 Wayland 环境下的崩溃问题。与此同时，维护团队近期合入了多个重要的会话管理和安全修复，包括改进的 MCP OAuth 令牌绑定以及 stdio MCP 服务器的沙箱强制执行。

---

## 二、版本发布

过去24小时内无新版本发布。

---

## 三、热门 Issue

### P1 优先级

**#22323** — [子智能体达到 MAX_TURNS 后仍报告 GOAL 成功，掩盖了中断事实](https://github.com/google-gemini/gemini-cli/issues/22323)
`codebase_investigator` 子智能体在达到最大轮次限制前未完成分析时，仍错误地报告 `status: "success"` 并显示 `Termination Reason: "GOAL"`。这掩盖了关键失败，让用户对任务是否真正成功产生困惑。**14条评论，2个 👍**

**#21983** — [浏览器子智能体在 Wayland 环境下崩溃](https://github.com/google-gemini/gemini-cli/issues/21983)
浏览器子智能体在 Wayland 环境下崩溃，导致 Linux 系统开发者无法使用浏览器自动化功能。这是一个重要的 Linux 用户阻塞问题。**5条评论，1个 👍**

### P2 优先级

**#19873** — [通过零依赖操作系统沙箱化利用模型的 bash 亲和性](https://github.com/google-gemini/gemini-cli/issues/19873)
提议利用 Gemini 3 原生的 POSIX 工具链能力（grep、cat、sed、awk），同时通过操作系统级沙箱维持安全性。这一增强功能可在无外部依赖的情况下大幅提升代码探索效率。**9条评论，1个 👍**

**#22745** — [评估 AST 感知文件读取、搜索和映射的影响](https://github.com/google-gemini/gemini-cli/issues/22745)
一个追踪 AST 感知工具调研的史诗级 issue，AST 感知工具可实现精确方法边界的精细化文件读取，减少 token 浪费和错位读取。**7条评论，1个 👍**

**#21968** — [Gemini 没有充分利用 skills 和子智能体](https://github.com/google-gemini/gemini-cli/issues/21968)
用户反映 Gemini CLI 即使任务明显与可用能力相关，也很少自主调用自定义 skills 或子智能体。只有在明确指示时模型才会使用它们。**7条评论，0个 👍**

**#24246** — [Gemini CLI 在工具数超过128个时遇到400错误](https://github.com/google-gemini/gemini-cli/issues/24246)
当用户启用超过128个工具时，CLI 收到 API 400 错误，表明智能体需要更智能的工具作用域机制。**3条评论，0个 👍**

### P3 优先级

**#22232** — [增强 browser_agent 韧性：自动会话接管和锁恢复](https://github.com/google-gemini/gemini-cli/issues/22232)
浏览器智能体当前在遇到浏览器配置文件被锁定时采用"快速失败"策略，需要用户手动终止孤立进程。请求添加自动恢复机制。**8条评论，0个 👍**

**#23571** — [模型经常在随机位置创建临时脚本](https://github.com/google-gemini/gemini-cli/issues/23571)
当被限制为仅执行 shell 时，模型会在各种目录中生成临时编辑脚本，给干净提交带来清理负担。**4条评论，0个 👍**

**#22672** — [智能体应停止/阻止破坏性行为](https://github.com/google-gemini/gemini-cli/issues/22672)
模型偶尔会使用不安全的命令（如 `git reset --force`），而存在更安全的替代方案，在复杂 git 操作和数据库维护时尤为突出。**4条评论，1个 👍**

**#21000** — [尝试使用原生文件工具来创建和维护任务跟踪器](https://github.com/google-gemini/gemini-cli/issues/21000)
提议用持久化文件 CRUD 操作替代上下文内的任务跟踪，以解决会话间上下文腐化和记忆丢失问题。**4条评论，0个 👍**

---

## 四、关键 PR 进展

### 近期合并

**#30732** — [在追加到未终止的 JSONL 会话文件前确保前导换行符](https://github.com/google-gemini/gemini-cli/pull/30732)
通过在追加到 JSONL 文件时前置换行分隔符（当文件最后一个字节不是换行符时）来修复会话文件损坏问题，防止可解析的拼接问题。

**#30735** — [延迟会话资源加载并添加 close()](https://github.com/google-gemini/gemini-cli/pull/30735)
通过在未使用会话中延迟核心 Config 构造并添加幂等 `close()` 方法来改进 SDK 资源管理，通过 `Config.dispose()` 释放资源。

**#30734** — [合并并发 GeminiCliSession.initialize() 调用](https://github.com/google-gemini/gemini-cli/pull/30734)
防止多个调用者同时调用 `initialize()` 时的重复初始化，确保认证设置、配置初始化、技能加载和工具注册只执行一次。

**#30723** — [在打开外部编辑器时为 cmd.exe 引用的参数加引号](https://github.com/google-gemini/gemini-cli/pull/30723)
修复 Windows 路径处理问题，包含空格的未加引号文件路径（如 `C:\Users\Jane Doe\prompt.md`）被 cmd.exe 错误解析。

**#30726** — [在初始化时清理孤立的 projects.json tmp 文件](https://github.com/google-gemini/gemini-cli/pull/30726)
清理 fast invocations（如 `gemini --version` 和 `--help`）留在 `~/.gemini/` 中的零字节临时文件。

### 开放中的 PR

**#31022** — [在 /clear 后保留 SessionStart 的 additionalContext](https://github.com/google-gemini/gemini-cli/pull/31022)
确保 SessionStart hooks 返回的 `additionalContext` 在 `/clear` 命令后保持一致，与启动和恢复行为匹配。

**#30883** — [沙箱化 stdio MCP 服务器并强制执行扩展启用限制](https://github.com/google-gemini/gemini-cli/pull/30883)
安全增强，对 stdio MCP 服务器和扩展启用强制执行用户限制，防止通过损坏条目或用户范围禁用绕过沙箱。

**#30877** — [在智能体清理工具中添加快速路径探测](https://github.com/google-gemini/gemini-cli/pull/30877)
性能优化，为良性 thought 和 error 文本添加廉价的子字符串探测以跳过正则表达式遍历，提高清理效率。

**#30910** — [将存储的 MCP OAuth 令牌绑定到其签发的服务器 URL](https://github.com/google-gemini/gemini-cli/pull/30910)
安全修复，通过将令牌绑定到原始颁发者 URL 来防止 OAuth 令牌在不同 MCP 服务器间重用。

**#30895** — [按父会话和端点隔离远程智能体会话状态](https://github.com/google-gemini/gemini-cli/pull/30895)
通过按 Config、会话 ID、智能体名称和端点隔离 `contextId` 和 `taskId` 来防止远程 A2A 会话 ID 泄漏到父会话。

---

## 五、功能请求趋势

**子智能体智能与利用率**
社区高度关注如何改进子智能体的调用时机。Issue #21968、#22745、#20195 和 #22601 都涉及子智能体评估、发现和自主调用模式。用户希望子智能体能在无需明确指示的情况下更智能地识别何时委托任务。

**AST 感知工具链**
多个史诗级 issue（#22745、#22746、#22747、#19561）探索用 AST 感知替代方案取代朴素的文件读取和 grep。目标是实现精准的代码发现——精确的方法边界、语法感知搜索和 token 高效的上下文管理。

**浏览器智能体可靠性**
Issue #21983、#22232 及相关 PR 工作表明，浏览器子智能体正向更韧性的方向发展，特别是针对持久会话和非标准环境（Wayland、锁定配置文件）。

**安全与沙箱化**
安全工作流活跃，包括 #19873（操作系统沙箱化）、#30883（MCP 沙箱化）和 #30910（OAuth 令牌绑定）。社区对生产级安全边界有明确需求。

**持久化任务与会话管理**
多个 issue（#21000、#18836、#22598）请求持久化、基于文件的任务跟踪和更好的会话状态可见性，摆脱随时间退化的上下文内记忆模式。

---

## 六、开发者痛点

**智能体决策失败**
最频繁的投诉是 Gemini CLI 不能自主利用其可用工具、技能和子智能体。用户必须不断微观管理并明确指示智能体，抵消了可扩展性功能的价值。

**会话与状态丢失**
清除上下文（`/clear`、`/rewind`）会丢失 hooks 中 `additionalContext` 等重要状态。会话文件偶尔因格式错误的 JSONL 写入而损坏。这些问题侵蚀了用户对长时工作流的信任。

**Windows 与跨平台不一致**
Windows 上的路径引号问题、Wayland 上的浏览器智能体崩溃以及符号链接处理差异给跨环境工作的开发者带来摩擦。

**工具作用域管理**
超过128个工具时的400错误揭示了智能体缺乏智能工具过滤能力。用户希望在不触发 API 限制的情况下获得细粒度控制。

**破坏性行为**
智能体偶尔会使用不可逆命令（`git reset --force` 等），而存在更安全的替代方案，引发了对自动化生产使用的担忧。

---

*数据来源：google-gemini/gemini-cli GitHub 数据，2026年12月25日*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the GitHub Copilot CLI community digest from English into Simplified Chinese. I need to follow the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully while maintaining the structure and using natural Chinese technical writing style.

The document is a technical newsletter/digest about GitHub Copilot CLI. I need to translate it into Simplified Chinese with:
- Proper Chinese punctuation (，。：；？！""『』)
- Natural technical terminology used in Chinese developer communities
- Preserved markdown structure
- Technical terms that are commonly used in Chinese (like MCP, OAuth, etc. which are usually kept in English or adapted)

Let me start translating section by section:

---

# GitHub Copilot CLI Community Digest

**Date:** December 25, 2026
**Repository:** [github.com/github/copilot-cli](https://github.com/github/copilot-cli)

This should be translated as:

# GitHub Copilot CLI 社区速报

**日期：** 2026年12月25日
**仓库：** [github.com/github/copilot-cli](https://github.com/github/copilot-cli)

Let me continue with the full translation:

---

## 1. 今日要点


The team released three consecutive patch versions (v1.0.130-7 through v1.0.130-9) with notable improvements in v1.0.130-7, including faster package cache initialization and reduced credit consumption for Assisted Permissions. The community is actively reporting issues related to model availability restrictions, prompt cache time-to-live constraints, and platform-specific problems affecting Windows and enterprise deployments.

---

## 2. 发版情况

| 版本 | 更新说明 |
|------|---------|
| **v1.0.130-9** | 修复与改进 |
| **v1.0.130-8** | 修复与改进 |
| **v1.0.130-7** | **改进：** 优化了包缓存为空时的 Copilot CLI 启动速度；Assisted Permissions 默认评判器现消耗更少的 AI 用量。**修复：** `copilot mcp list` 和 `copilot mcp get` 命令现已能正确发现企业托管插件中的服务器。 |

*来源：[Releases Page](https://github.com/github/copilot-cli/releases)*

---

## 3. 热门 issue

### 🔥 #5283 — Copilot Free 个人账户的远程环境托管功能受限
**状态：** Open | **评论：** 8 | **赞同：** 👍 15

个人 Copilot Free 用户即使在本地启用了传入连接设置，也无法启用 CLI 远程访问。代理程序抛出 `host.start` 错误，提示 GitHub 环境限制。这阻碍了开发者

在没有组织订阅的情况下测试远程开发工作流。

🔗 [查看 Issue #5283](https://github.com/github/copilot-cli/issues/5283)

---

### 🔥 #5220 — 建议：为 Claude 模型提供 1 小时 Prompt Cache TTL 选项
**状态：** Open | **评论：** 6 | **赞同：** 👍 30

Claude 默认的 5 分钟缓存 TTL 在典型交互式使用场景中会过期（包括阅读、思考、提问），导致对话需重新处理。用户呼吁提供可配置的 1 小时 TTL 以更贴合人工作流节奏。

这是目前赞同数最高的未处理功能请求。

🔗 [查看 Issue #5220](https://github.com/github/copilot-cli/issues/5220)

---

### #5844 — GitHub App 令牌在默认可用性策略下缺失模型
**状态：** Open | **评论：** 1 | **赞同：** 👍 0

拥有 `organization_copilot_requests: read` 权限的 GitHub App 安装令牌无法访问那些仅在企业"已发布模型的默认可用性"策略下可用的模型，返回 HTTP 400（`model_not_supported`）。这影响了依赖 GitHub App 认证的企业级自动化流程。

🔗 [查看 Issue #5844](https://github.com/github/copilot-cli/issues/5844)

---

### #5826 — 建议：支持 Marketplace 插件的语义化版本选择
**状态：** Open | **评论：** 1 | **赞同：** 👍 0

当前 Copilot CLI 无法为 Marketplace 插件指定或锁定特定版本，只能更新至最新版本。企业团队需要控制插件依赖版本，以确保环境可复现性并规避意外的破坏性变更。

🔗 [查看 Issue #5826](https://github.com/github/copilot-cli/issues/5826)

---

### #5848 — 远程 HTTP MCP 服务器 OAuth 在非交互模式下失败（v1.0.129）
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

在非交互模式（`copilot -p`）下，v1.0.129 忽略已保存的远程 HTTP MCP 服务器 OAuth 凭证，直接要求进行浏览器授权。v1.0.128 则正常处理此场景。这导致依赖无头 MCP 集成的 CI/CD 流程中断。

🔗 [查看 Issue #5848](https://github.com/github/copilot-cli/issues/5848)

---

### #5846 — Copilot CLI 对无关工具重复请求 MCP 技能授权
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

在加载 MCP 服务器技能后，Copilot CLI 会持续弹出"是否允许此 MCP 技能执行操作？"的授权提示，严重影响用户体验。

这在 v1.0.130-6 中首次出现，对长时间运行的代理会话造成显著干扰。

🔗 [查看 Issue #5846](https://github.com/github/copilot-cli/issues/5846)

---

### #5847 — Microsoft Store 安装包阻碍 Intune 部署
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

企业 IT 管理员在通过 Microsoft Intune 部署 Copilot CLI 时，采用 Microsoft Store 应用方式会遇到安装失败。Store 安装环境引发了权限和更新管理方面的冲突。Microsoft Intune 支持团队已确认此问题可复现。

🔗 [查看 Issue #5847](https://github.com/github/copilot-cli/issues/5847)

---

### #5841 — 非 ASCII Windows 配置文件路径导致语音模式异常
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

当 Windows 用户配置文件路径包含非 ASCII 字符时，语音模式无法加载 Nemotron 3.5 多语言 ASR 模型配置。这影响了使用国际语言用户名的开发者和相关环境。

🔗 [查看 Issue #5841](https://github.com/github/copilot-cli/issues/5841)

---

### #5849 — 代理程序强制终止 PowerPoint 进程，导致未保存工作丢失
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

通过 python-pptx 和 COM 自动化生成 `.pptx` 文件时，代理程序启动的 PowerPoint 实例会锁定文件。后续保存尝试触发 `PermissionError`，代理程序随即强制终止 PowerPoint，造成数据丢失。

🔗 [查看 Issue #5849](https://github.com/github/copilot-cli/issues/5849)

---

### #5852 — BYOK 模式缺失 `assistant.reasoning_delta` 事件
**Status:** Open | **评论：** 0 | **赞同：** 👍 0

启用 `COPILOT_PROVIDER_WIRE_API=responses` 后，CLI 能接收推理文本增量并存储，但未发送 `assistant.reasoning_delta` 事件。这破坏了依赖流式推理追踪的

下游工具链。

🔗 [查看 Issue #5852](https://github.com/github/copilot-cli/issues/5852)

---

## 4. PR 进展

过去 24 小时内无 pull requests 更新。

---

## 5. 功能请求趋势

以下是社区关注度最高的功能方向：

| 趋势 | 说明 | 相关 Issue |
|------|------|-----------|
| **Prompt Cache 配置** | 用户希望控制 Claude 默认 5 分钟以上的缓存 TTL | #5220 |
| **插件版本管理** | 对 Marketplace 插件的语义化版本、版本锁定及选择功能 | #5826 |
| **模型可用性灵活性** | GitHub App 令牌在企业默认可用性策略下的处理 | #5844 |
| **Windows/企业就绪** | Intune 部署、PowerShell ConstrainedLanguage、非 ASCII 路径问题修复 | #5847, #5841 |
| **MCP 服务器稳定性** | 无头环境 OAuth、无关工具权限提示、企业插件发现等问题 | #5848, #5846, #5283 |

---

## 6. 开发者痛点

1. **AI 用量消耗**：Assisted Permissions 审核和长时间会话中的用量过度消耗问题持续引发关注。

2. **MCP 集成不稳定性**：无头环境下 OAuth 认证失败、重复授权提示、跨版本服务器发现不一致等问题。

3. **Windows 平台缺陷**：ConstrainedLanguage 模式错误、COM 自动化冲突、Unicode 路径处理等问题仍困扰企业 Windows 用户。

4. **缓存 TTL 不匹配**：Claude 的 5 分钟 prompt cache TTL 与人类交互式工作流节奏存在偏差，导致重复 token 处理。

5. **企业身份认证障碍**：GitHub App 令牌和个人 Copilot Free 账户在企业策略下遭遇意外的模型访问限制。

---

*本简报结束 — 生成于 2026年12月25日*
</think>


# GitHub Copilot CLI 社区速报

**日期：** 2026年12月25日
**仓库：** [github.com/github/copilot-cli](https://github.com/github/copilot-cli)

---

## 1. 今日要点

Copilot CLI 团队在 24 小时内连发三个补丁版本（v1.0.130-7 到 v1.0.130-9），其中 v1.0.130-7 带来了显著的性能提升——包缓存为空时启动更快，Assisted Permissions 自动审核的默认评判器消耗更少的 AI 用量。社区同期也在持续反馈模型可用性策略、Prompt Cache TTL 限制以及影响 Windows 和企业环境的平台兼容性问题。

---

## 2. 发版情况

| 版本 | 更新说明 |
|------|---------|
| **v1.0.130-9** | 修复与改进 |
| **v1.0.130-8** | 修复与改进 |
| **v1.0.130-7** | **改进：** 优化了包缓存为空时的 Copilot CLI 启动速度；Assisted Permissions 默认评判器现消耗更少的 AI 用量。**修复：** `copilot mcp list` 和 `copilot mcp get` 命令现已能正确发现企业托管插件中的服务器。 |

*来源：[Releases Page](https://github.com/github/copilot-cli/releases)*

---

## 3. 热门 Issue

### 🔥 #5283 — Copilot Free 个人账户的远程环境托管功能受限
**状态：** Open | **评论：** 8 | **赞同：** 👍 15

个人 Copilot Free 用户即使在本地启用了传入连接设置，也无法启用 CLI 远程访问。代理程序抛出 `host.start` 错误，提示 GitHub 环境限制。这阻碍了开发者在没有组织订阅的情况下测试远程开发工作流。

🔗 [查看 Issue #5283](https://github.com/github/copilot-cli/issues/5283)

---

### 🔥 #5220 — 建议：为 Claude 模型提供 1 小时 Prompt Cache TTL 选项
**状态：** Open | **评论：** 6 | **赞同：** 👍 30

Claude 默认的 5 分钟缓存 TTL 在典型交互式使用场景中会过期（包括阅读、思考、提问），导致对话需重新处理。用户呼吁提供可配置的 1 小时 TTL 以更贴合人工作流节奏。这是目前赞同数最高的未处理功能请求。

🔗 [查看 Issue #5220](https://github.com/github/copilot-cli/issues/5220)

---

### #5844 — GitHub App 令牌在默认可用性策略下缺失模型
**状态：** Open | **评论：** 1 | **赞同：** 👍 0

拥有 `organization_copilot_requests: read` 权限的 GitHub App 安装令牌无法访问那些仅在企业"已发布模型的默认可用性"策略下可用的模型，返回 HTTP 400（`model_not_supported`）。这影响了依赖 GitHub App 认证的企业级自动化流程。

🔗 [查看 Issue #5844](https://github.com/github/copilot-cli/issues/5844)

---

### #5826 — 建议：支持 Marketplace 插件的语义化版本选择
**状态：** Open | **评论：** 1 | **赞同：** 👍 0

当前 Copilot CLI 无法为 Marketplace 插件指定或锁定特定版本，只能更新至最新版本。企业团队需要控制插件依赖版本，以确保环境可复现性并规避意外的破坏性变更。

🔗 [查看 Issue #5826](https://github.com/github/copilot-cli/issues/5826)

---

### #5848 — 远程 HTTP MCP 服务器 OAuth 在非交互模式下失败（v1.0.129）
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

在非交互模式（`copilot -p`）下，v1.0.129 忽略已保存的远程 HTTP MCP 服务器 OAuth 凭证，直接要求进行浏览器授权。v1.0.128 则正常处理此场景。这导致依赖无头 MCP 集成的 CI/CD 流程中断。

🔗 [查看 Issue #5848](https://github.com/github/copilot-cli/issues/5848)

---

### #5846 — Copilot CLI 对无关工具重复请求 MCP 技能授权
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

在加载 MCP 服务器技能后，Copilot CLI 会持续弹出"是否允许此 MCP 技能执行操作？"的授权提示，严重影响用户体验。v1.0.130-6 引入的此回归问题在长时间运行的代理会话中尤为扰人。

🔗 [查看 Issue #5846](https://github.com/github/copilot-cli/issues/5846)

---

### #5847 — Microsoft Store 安装包阻碍 Intune 部署
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

企业 IT 管理员在通过 Microsoft Intune 部署 Copilot CLI 时，采用 Microsoft Store 应用方式会遇到安装失败。Store 安装环境引发了权限和更新管理方面的冲突。Microsoft Intune 支持团队已确认此问题可复现。

🔗 [查看 Issue #5847](https://github.com/github/copilot-cli/issues/5847)

---

### #5841 — 非 ASCII Windows 配置文件路径导致语音模式异常
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

当 Windows 用户配置文件路径包含非 ASCII 字符时，语音模式无法加载 Nemotron 3.5 多语言 ASR 模型配置。这影响了使用国际化账户名的用户和企业环境。

🔗 [查看 Issue #5841](https://github.com/github/copilot-cli/issues/5841)

---

### #5849 — 代理程序强制终止 PowerPoint 进程，导致未保存工作丢失
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

通过 python-pptx 和 COM 自动化生成 `.pptx` 文件时，代理程序启动的 PowerPoint 实例会锁定文件。后续保存尝试触发 `PermissionError`，代理程序随即强制终止 PowerPoint，造成数据丢失。

🔗 [查看 Issue #5849](https://github.com/github/copilot-cli/issues/5849)

---

### #5852 — BYOK 模式缺失 `assistant.reasoning_delta` 事件
**状态：** Open | **评论：** 0 | **赞同：** 👍 0

启用 `COPILOT_PROVIDER_WIRE_API=responses` 后，CLI 能接收推理文本增量并存储，但未发送 `assistant.reasoning_delta` 事件。这破坏了依赖流式推理追踪的下游工具链。

🔗 [查看 Issue #5852](https://github.com/github/copilot-cli/issues/5852)

---

## 4. PR 进展

过去 24 小时内无 pull requests 更新。

---

## 5. 功能请求趋势

以下是社区关注度最高的功能方向：

| 趋势 | 说明 | 相关 Issue |
|-------|-------------|----------------|
| **Prompt Cache 配置** | 用户希望控制 Claude 默认 5 分钟以上的缓存 TTL | #5220 |
| **插件版本管理** | 对 Marketplace 插件的语义化版本、版本锁定及选择功能 | #5826 |
| **模型可用性灵活性** | GitHub App 令牌在企业默认可用性策略下的处理 | #5844 |
| **Windows/企业就绪** | Intune 部署、PowerShell ConstrainedLanguage、非 ASCII 路径问题修复 | #5847, #5841 |
| **MCP 服务器稳定性** | 无头环境 OAuth、无关工具权限提示、企业插件发现等问题 | #5848, #5846, #5283 |

---

## 6. 开发者痛点

1. **AI 用量消耗**：Assisted Permissions 审核和长时间会话中的用量过度消耗问题持续引发关注。

2. **MCP 集成不稳定性**：无头环境下 OAuth 认证失败、重复授权提示、跨版本服务器发现不一致等问题。

3. **Windows 平台缺陷**：ConstrainedLanguage 模式错误、COM 自动化冲突、Unicode 路径处理等问题仍困扰企业 Windows 用户。

4. **缓存 TTL 不匹配**：Claude 的 5 分钟 prompt cache TTL 与人类交互式工作流节奏存在偏差，导致重复 token 处理。

5. **企业身份认证障碍**：GitHub App 令牌和个人 Copilot Free 账户在企业策略下遭遇意外的模型访问限制。

---

*本简报结束 — 生成于 2026年12月25日*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to follow the rules provided:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly - headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering

Let me translate this carefully, maintaining the technical register and natural Chinese expression.

Title: OpenCode Community Digest — 2026-12-25
This should become: OpenCode 社区日报 — 2026-12-25

Let me translate section by section:

## 1. Today's Highlights
Section 1: 今天要闻

The community is actively addressing cross-platform stability issues, with multiple PRs targeting Linux CPU consumption and macOS image rendering bugs. A significant push is underway to align the Rust-based `ai-rs` package with the TypeScript `@opencode/ai`, with at least four parity PRs merged today. No new releases shipped in the last 24 hours.

社区正在积极修复跨平台稳定性问题，多个 PR 聚焦于 Linux CPU 占用和 macOS 图片渲染缺陷。当前正在大力推进 Rust 版 `ai-rs` 与 TypeScript 版 `@opencode/ai` 的对齐工作，今天已有至少四个 parity PR 合并。过去 24 小时内无新版本发布。

## 2. Releases
## 2. 版本发布

**None** — No new versions were published in the past 24 hours.

**无** — 过去 24 小时内无新版本发布。

## 3. Hot Issues
## 3. 热门 Issue

I need to preserve the table structure and translate the content while keeping the technical terms accurate.

Let me continue translating the rest of the content, maintaining the natural technical Chinese register and preserving all markdown structure. 我在整理关键问题和拉取请求的分类。这些问题涵盖了性能修复、核心功能增强以及代码一致性维护等方面。目前没有新的版本发布或社区讨论，但功能请求主要集中在本地服务器规范、插件文本转换和可点击的本地文件路径上。开发者对支付处理、macOS 图像渲染和代理思维循环等问题感到沮丧。

I see the community is actively addressing cross-platform stability issues, with multiple pull requests targeting Linux CPU consumption and macOS image rendering. There's a significant push to align the Rust-based ai-rs package with the TypeScript @opencode/ai, with at least four parity PRs merged today. No new releases were shipped in the last 24 hours.

The developer pain points are becoming clearer, with payment/billing regressions being the most frequent issue, followed by Linux stability problems and macOS rendering bugs. The free-tier agent loops and glibc compatibility are also causing challenges for the development team.

The next section seems to be setting up a comprehensive digest of the OpenCode community activity from December 25, 2026, with data covering 50 issues and 50 pull requests updated in the last 24 hours.

I'm translating the technical document about the project's latest developments, focusing on maintaining the precise formatting while converting the English text to Simplified Chinese. The translation requires careful attention to technical terminology and preserving the original document structure.

The next section will highlight the key technical issues and ongoing discussions within the OpenCode community, with a focus on cross-platform stability and performance improvements. 当前正大力推进 Rust 版 `ai-rs` 与 TypeScript 版 `@opencode/ai` 的对齐工作，今天已有至少四个 parity PR 合并。过去 24 小时内无新版本发布。

过去 24 小时内未发布任何新版本。

---

## 3. 热门 Issue

社区正在处理多个跨平台稳定性问题，重点关注 Linux 性能优化和 macOS 渲染缺陷。目前正在进行 Rust 与 TypeScript 版本的一致性对齐工作，最近已合并多个相关拉取请求。

The most discussed issues center around subscription payment failures affecting paid users, with 64 comments highlighting backend billing problems that could impact revenue and user trust. Plugin developers are seeking text transformation capabilities to enable more sophisticated user interface enhancements. macOS users are experiencing intermittent visual glitches with disappearing sidebar icons and thumbnails. AI agents are getting stuck in planning loops without executing tools, particularly on Windows. There's growing ecosystem demand for multi-provider support in the OpenCode platform.

Users are requesting a built-in antigravity provider through the `antigravity-acp` runtime, which was closed after being addressed or deferred. The desktop application is consuming excessive CPU resources on Linux even when idle, pointing to potential event loop or rendering process leaks. The platform needs to be refactored to support simple local server URLs for improved self-hosting flexibility. The bundled terminal component is failing on older Linux distributions due to incompatible library dependencies.

Permission settings for web search providers aren't being applied correctly, creating a security and user experience inconsistency that was subsequently fixed. The `/goal` feature relies on language model judgment for task completion, but users want more deterministic and predictable autonomous workflow behavior.

Four critical PRs are in progress: adding progress tracking and telemetry to the Rust SDK, preserving skill context during summarization, implementing model-specific context limits, and correcting model branding display.

Additional PRs address protocol alignment between Rust and TypeScript, security hardening for the custom protocol, improving machine communication reliability, and preventing resource exhaustion in the system bus.

The most requested enhancements center on three areas: expanding local hosting options, developing the plugin system with text transformation capabilities, and refining context management for reliable summarization and plugin interactions.

Critical pain points include persistent payment issues, Linux performance bottlenecks on macOS, and agent loop problems on the free tier, which together account for the majority of user-reported frustrations.
</think>


# OpenCode 社区日报 — 2026-12-25

---

## 1. 今天要闻

社区正在积极修复跨平台稳定性问题，多个 PR 聚焦于 Linux CPU 占用和 macOS 图片渲染缺陷。当前正在大力推进 Rust 版 `ai-rs` 与 TypeScript 版 `@opencode/ai` 的对齐工作，今天已有至少四个 parity PR 合并。过去 24 小时内无新版本发布。

---

## 2. 版本发布

**无** — 过去 24 小时内无新版本发布。

---

## 3. 热门 Issue

| # | Issue | 摘要 | 评论数 | 重要性 |
|---|-------|---------|----------|----------------|
| [#45278](https://github.com/anomalyco/opencode/issues/45278) | Payment Declined After 3 Months | 订阅付费持续失败，卡片和银行账户信息均有效，自 2026 年 8 月起持续至今。 | 64 | **互动最高** — 影响付费用户访问权限；billing 后端存在回归缺陷，可能损害收入和用户信任。 |
| [#53019](https://github.com/anomalyco/opencode/issues/53019) | Plugins Need Text Transform Hook | 插件无法拦截或重写 assistant 输出以实现展示/补全功能（v2 版本）。 | 14 | 支持更丰富的 UX 插件开发（上下文标记、语法高亮、自定义渲染）。 |
| [#75916](https://github.com/anomalyco/opencode/issues/75916) | macOS Icons & Thumbnails Disappear | macOS 上桌面侧边栏图标、favicon 和图片缩略图间歇性消失；滚动后可恢复。 | 8 | 日常可用性视觉回归；疑似 macOS 渲染或资源缓存缺陷。 |
| [#76038](https://github.com/anomalyco/opencode/issues/76038) | Agent Stuck in Thought Loop | 模型反复规划工具调用但不执行，需手动中断。 | 6 | 核心 agent 可靠性问题；在 free 套餐 Windows 推理中复现。 |
| [#65419](https://github.com/anomalyco/opencode/issues/65419) | Built-in Antigravity Provider | 请求通过 `antigravity-acp` 运行时提供内置 antigravity provider。 | 6 ✅ 已关闭 | 表明多 provider 支持的生态系统需求增长；已关闭——可能已解决或推迟。 |
| [#73557](https://github.com/anomalyco/opencode/issues/73557) | Linux High CPU (Browser Engine) | 桌面应用 + browser engine helper 在 Linux 空闲时合计占用约 70% CPU。 | 6 | Linux 性能消耗严重；指向事件循环或渲染进程泄漏。 |
| [#76012](https://github.com/anomalyco/opencode/issues/76012) | Local Server Specifier | 提议重构 OpenCode 以接受简单的本地服务器 URL。 | 6 | 将极大提升自托管灵活性；当前过度耦合云端端点。 |
| [#51796](https://github.com/anomalyco/opencode/issues/51796) | Terminal Fails on glibc < 2.28 | 绑定的 `opencode-pty` 动态链接 GLIBC_2.28/2.29，在旧版 distro 上无法运行。 | 5 | 阻断 RHEL 7、Debian 9 等 LTS 系统的使用。 |
| [#75935](https://github.com/anomalyco/opencode/issues/75935) | Auto-Accept Not Applied to Web Search | 权限自动接受在 Windows 上绕过 web search provider 提示。 | 5 ✅ 已关闭 | 安全/UX 不一致；已修复后关闭。 |
| [#67032](https://github.com/anomalyco/opencode/issues/67032) | Deterministic /goal Completion | `/goal` 使用 LLM 判断来决定完成时机；请求更确定的接受标准。 | 5 | 将使自主工作流更可预测、更易于测试。 |

---

## 4. 关键 PR 进展

| # | PR | 类型 | 摘要 | 状态 |
|---|-----|------|---------|--------|
| [#76059](https://github.com/anomalyco/opencode/pull/76059) | Rich queued-job progress + xai-video telemetry | **新功能** | 为 `ai-rs` 添加 progress 字段和 xai-video telemetry；移植了两个此前的 TS PR。 | 🟢 开放 |
| [#75804](https://github.com/anomalyco/opencode/pull/75804) | Preserve active skills after compaction | **Bug Fix + 功能** | 防止基于摘要的 compaction 剥离 skill 指令；修复 #48355。 | 🟢 开放 |
| [#75819](https://github.com/anomalyco/opencode/pull/75819) | Context thresholds (model-agnostic) | **新功能** | 重构 buffer 设置以支持 per-model 阈值；回应 #43703。 | 🟢 开放 |
| [#76065](https://github.com/anomalyco/opencode/pull/76065) | Show maker logos for MiMo, Muse | **Bug Fix** | 补全缺失的 model-to-maker 映射，使自定义模型显示正确的 logo 而非 provider logo。 | 🟢 开放 |
| [#75959](https://github.com/anomalyco/opencode/pull/76059) | Enforce opencode:// allowlist | **Bug Fix** | 在运行时强化 `opencode://` API 路由安全；在更广泛推广前修复安全漏洞。 | 🟢 开放 |
| [#67111](https://github.com/anomalyco/opencode/pull/67111) | Recoverable machine links | **Bug Fix + 功能** | 为实验性 machine 协议加固 opt-in relay 和 peer control 超时机制。 | 🟢 开放 |
| [#66291](https://github.com/anomalyco/opencode/pull/66291) | Bound Bus queues + recovery gaps | **Bug Fix** | 限制 Core Bus 订阅者队列以防止无界内存增长。 | 🟢 开放 |
| [#76053](https://github.com/anomalyco/opencode/pull/76053) | Align chat finish details + provider edges | **Bug Fix** | 消除 `ai-rs` 与 `@opencode/ai` 之间的 7 个 parity 缺口。 | ✅ 已合并 |
| [#76051](https://github.com/anomalyco/opencode/pull/76051) | Lower cache TTL on compaction | **Bug Fix** | 按 #76047 修复 compaction TTL 处理。 | ✅ 已合并 |
| [#76048](https://github.com/anomalyco/opencode/pull/76048) | Align compaction/responses parity | **Bug Fix** | 同步 Rust 和 TypeScript 实现间的 6 个协议行为。 | ✅ 已合并 |

---

## 5. 功能请求趋势

请求最多的增强功能围绕四个主题：

| 主题 | 证据 |
|-------|----------|
| **本地 / 自托管灵活性** | #76012（本地服务器规范器）、#68764（iOS HTML 预览面板） |
| **插件生态系统扩展** | #53019（文本转换钩子）、#65419（antigravity provider） |
| **上下文 & compaction 可靠性** | #75804（保留 skills）、#75819（上下文阈值）、#73512（compaction 时图片丢失） |
| **开发者体验** | #58242（本地文件路径可点击）、#67032（确定性 /goal） |

---

## 6. 开发者痛点

| 痛点 | 频率 | 案例 |
|------------|-----------|----------|
| **支付/billing 回归** | 高 | #45278（64 条评论，持续 4+ 个月） |
| **Linux 稳定性** | 高 | #73557（CPU）、#64464（插件重载竞态）、#76057（AppImage 元数据） |
| **macOS 渲染缺陷** | 中 | #75916（图标消失）、#66053（shell 重定向权限绕过）、#73512（图片丢失） |
| **Free 套餐 agent 循环** | 中 | #76038（思维循环）、#76055（配额 UX 混淆） |
| **glibc 兼容性** | 低但关键 | #51796（PTY 在旧版 distro 上失败） |
| **终端 UX 缺陷** | 持续存在 | #58242（路径不可点击）、#65883（环境变量泄漏）、#75508（焦点/滚动） |

---

*日报基于 anomalyco/opencode 于 2026-12-25 的活动数据。数据涵盖过去 24 小时内更新的 50 个 issue 和 50 个 PR。*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text while keeping the Markdown structure
2. Preserve all URLs, issue/PR numbers, code references, usernames, etc.
3. Use natural technical Chinese
4. Keep all formatting (tables, headings, lists, etc.)
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section, being careful with technical terminology and maintaining the tone of a Chinese developer newsletter.

Key translations to consider:
- "Pi Community Digest" → "Pi 社区周刊"
- "Today's Highlights" → "今日要点"
- "Hot Issues" → "热门议题"
- "Key PR Progress" → "重要 PR 进展"
- "Hot Discussions" → "热门讨论"
- "Feature Request Trends" → "功能需求趋势"
- "Developer Pain Points" → "开发者痛点"
- Technical terms like "cursor", "caret", "IME", "CJK", etc. - some should stay in English as they're commonly used in Chinese technical contexts

Let me translate this carefully, keeping the professional Chinese developer newsletter tone.
</think>


# Pi 社区周刊 — 2026-12-25

## 今日要点

Pi 社区在圣诞周尾声交出了一份活跃的答卷。macOS 版 Pi Roam 客户端在 issue 队列中占据主导地位，涌现出多个 UI/UX 回归问题——光标跳跃、滚动行为、输入法处理——而插件扩展性则作为未来开发的核心主题反复出现。在 PR 方面，针对模糊规范化的性能优化将批量编辑延迟降低了约 50%，同时 OAuth、凭证上报和 Windows 启动器兼容性等多个 bug 修复也已合入。

## Releases

过去 24 小时内无新版本发布。

---

## 热门议题

### 1. [pi-roam] 在 HTTPS 地址上打开自托管 Pi
**Issue [#13445](https://github.com/earendil-works/pi/issues/13445)** | 5 👍 | 5 comments

用户希望在 macOS 应用中增加原生的"文件 › 在指定地址打开 Pi…"功能，以支持通过 HTTPS 连接自托管实例。该功能会将发现的 Pi 添加到持久化的菜单区域中。社区反响强烈，表明对多实例工作流的迫切需求。

### 2. [bug] 在新会话中首次击键后光标跳回
**Issue [#13528](https://github.com/earendil-works/pi/issues/13528)** | 2 👍 | 3 comments

一个回归缺陷：创建会话后输入会导致光标跳至行首，使"你好"显示为"好你"。同时影响会话创建和内联编辑操作。标记为 `[inprogress]`，表示正在积极调查中。

### 3. [pi-roam] 消息编辑器中光标停留在输入字符左侧
**Issue [#13618](https://github.com/earendil-works/pi/issues/13618)** | 0 👍 | 3 comments

点击侧边栏后，光标在视觉上仍停留在新输入字符的左侧，造成困惑。可能与上述光标跳跃 bug 相关。

### 4. [pi-roam] 消息搜索无法找到中文字词
**Issue [#13595](https://github.com/earendil-works/pi/issues/13595)** | 0 👍 | 3 comments

搜索 CJK 字符（如"分数"）无结果返回，即使内容确实存在。英文搜索则正常工作。这对非拉丁语系用户来说是一个重大的国际化缺口。

### 5. [pi-roam] 添加模型变体触发意外登录提示
**Issue [#13608](https://github.com/earendil-works/pi/issues/13608)** | 0 👍 | 3 comments

在 OpenAI provider 中添加 Fast/Ultrafast 变体后，下一次回答会无预警地失败并提示"需要重新登录"。用户必须手动重新认证，打断了工作流程。

### 6. [pi-roam] 输入提示时对话内容向上滚动
**Issue [#13600](https://github.com/earendil-works/pi/issues/13600)** | 1 👍 | 3 comments

用户在使用长对话输入时会丢失滚动位置，迫使其不断重新导航。对于长时会话来说，这是非常影响体验的问题。

### 7. [untriaged] Windows 启动器在项目包含 `node.js` 时失败
**Issue [#13651](https://github.com/earendil-works/pi/issues/13651)** | 0 👍 | 2 comments

`pi.cmd` 包装脚本使用 `%node%` 变量，在包含该文件的目录中会被解析为 `node.js`，导致启动器故障。这是 Windows 上经典的变量名冲突问题。

### 8. [untriaged] 上下文溢出后 Summary 调用重新发送相同请求
**Issue [#13653](https://github.com/earendil-works/pi/issues/13653)** | 0 👍 | 2 comments

当 Pi 在摘要生成过程中检测到上下文溢出时，它会重试相同的请求而非处理溢出条件，浪费 token 和增加延迟。

### 9. [untriaged] `afterToolCall` 在 hook 返回 null 时保留陈旧的工具结果
**Issue [#13652](https://github.com/earendil-works/pi/issues/13652)** | 0 👍 | 2 comments

Hook 对 `structuredContent` 或 `details` 明确返回 `null` 时，无法覆盖之前的工具结果，限制了插件动态工具响应的灵活性。

### 10. [untriaged, pi-roam] 插件应能在发送前修改模型请求
**Issue [#13482](https://github.com/earendil-works/pi/issues/13482)** | 0 👍 | 2 comments

一位扩展作者构建了一个通过 `onPayload` 按模型补丁 `speed` 和 `service_tier` 的速度层插件，但这需要内部访问权限。暴露一个 `onPayload` 扩展点将赋能社区构建模型路由插件。

---

## 重要 PR 进展

| PR | Author | 摘要 |
|----|--------|------|
| [#13648](https://github.com/earendil-works/pi/pull/13648) | SI-RUI-ZHANG | **feat(coding-agent): 通过 gh gist list 使共享会话可被发现** — 支持从 GitHub Gist 列出共享会话，为 `pi-unshare` 等工具提供支持 |
| [#13554](https://github.com/earendil-works/pi/pull/13554) | haoqixu | **fix(pi-roam): 忽略 IME Enter 和 Escape 键** — 修复 WebKit/WKWebView 中各输入处理器之间的 compositionend 时序问题 |
| [#13541](https://github.com/earendil-works/pi/pull/13541) | petrroll | **fix(pi-roam): 使页面文本更清晰** — 修正诸如"在应用中签入 sign in in the app"等语法错误的字符串和截断的标签 |
| [#13635](https://github.com/earendil-works/pi/pull/13635) | IsmeetXD | **fix(coding-agent): 在 MCP oauth.clientId 中展开 env 和 command 引用** — 通过 `resolveConfigValueOrThrow` 惰性解析 `clientId` 和 `clientSecret` |
| [#13633](https://github.com/earendil-works/pi/pull/13633) | kuoruan | **fix(coding-agent): 使警告内边距与 outputPad 对齐** — 确保在配置 `outputPad: 0` 时警告信息与错误对齐 |
| [#13631](https://github.com/earendil-works/pi/pull/13631) | sergii4 | **每次调用计算一次模糊规范化，而非每次编辑计算一次** — 批量编辑延迟降低约 50%（32 MiB: 443→146ms） |
| [#13620](https://github.com/earendil-works/pi/pull/13620) | akshaytheflash | **coding-agent: 导出项目信任辅助函数** — 为外部 host 暴露 `resolveProjectTrusted` 和 `getProjectTrust` |
| [#13614](https://github.com/earendil-works/pi/pull/13614) | chamione | **fix(coding-agent): 上报超长行的实际大小** — 修复以 `\n` 结尾的行在 bash 输出截断时显示"行为 0B"的问题 |
| [#13612](https://github.com/earendil-works/pi/pull/13612) | shanchuan1 | **fix(ai): 报告缺少凭证而非"provider is not configured"** — 当 API key 无法解析时给出更具可操作性的错误提示 |

---

## 热门讨论

### 💡 Show and Tell

**1. [General] PI Desk — 面向原生 Pi CLI 的轻量级 Windows 桌面客户端**
**Discussion [#13629](https://github.com/earendil-works/pi/discussions/13629)** | 1 👍 | 2 comments

一位社区成员构建了"PI Desk"，一个包装 Pi RPC 模式（`@earendil-works/pi-coding-agent` ≥ 1.7.0）的最小化 Windows shell。Pi 完全掌控模型、凭证、会话和 MCP server，不存在重复后端。目前支持浅色模式和暖色调纸张美学。

---

### 💬 General / Q&A

**2. [General] 你最喜欢哪些插件、附加组件或扩展？**
**Discussion [#3373](https://github.com/earendil-works/pi/discussions/3373)** | 9 👍 | 23 comments

一个长期运营的社区帖子，收集各类插件偏好。用户讨论工作流扩展、自定义技能和 MCP server 集成。这是识别高价值扩展点的重要信号来源。

---

## 功能需求趋势

对 50 个 issue 和 2 个讨论的分析揭示了以下主导方向：

| 主题 | 证据 |
|-------|------|
| **插件扩展性** | 多个请求涉及 `onPayload` hook、HTML 挂件嵌入（#13572）、分页文件订阅（#13586）、provider 流事件（#13650）和远程 Pi 列表（#13563） |
| **多实例支持** | 在 HTTPS 地址打开 Pi（#13445）、绑定非回环接口（#13654）、私有网络远程 Pi 切换器 |
| **CJK/国际化** | 中文搜索失败（#13595）暴露了搜索索引缺少 CJK 规范化的问题 |
| **macOS 客户端打磨** | 光标 bug（#13528, #13618）、滚动行为（#13600, #13643）、未读状态跟踪（#13626）、减弱动效无障碍访问（#13576） |
| **UI 一致性** | 要求更沉稳、更一致的视觉设计（#13609）、更清晰的文案（#13541）、统一的按钮尺寸 |

---

## 开发者痛点

1. **Windows 启动器脆弱性** — `%node%` 变量与 `node.js` 文件名冲突，在常见的项目结构中破坏 `pi.cmd`

2. **macOS 光标/重绘 bug** — 多份报告涉及输入时光标位置和光标跳跃，影响文本输入质量

3. **滚动状态丢失** — 用户在输入或收到新输出时丢失对话位置

4. **IME 输入处理** — WebKit 组合事件错误触发，需要显式 `keyCode === 229` 变通方案

5. **错误信息不一致** — 凭证缺失时报"Provider is not configured"具有误导性；PR #13612 正在解决此问题

6. **无障碍访问缺口** — 减弱动效选项会完全隐藏流式文本，而非仅移除动画效果

7. **插件隔离限制** — Hook 无法置空之前的工具结果或访问 provider 流事件，限制了高级扩展能力

8. **搜索索引覆盖不足** — CJK 文本未被索引，破坏了国际用户的核心功能体验

---

*数据来源 [earendil-works/pi](https://github.com/earendil-works/pi) GitHub 仓库 | 2026-12-25*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it while maintaining:
- The Markdown structure exactly
- URLs, code spans, numbers, dates
- Issue/PR references
- Project names, usernames, version tags
- Natural technical Chinese register

Let me translate this carefully, section by section.
</think>


# Qwen Code 社区速报 — 2026-12-25

## 今日要闻

Qwen Code 团队发布了 **v0.31.1** 和 **desktop-v0.31.1**，在本地托管模式下为 `--channel` 提供了共享托管通道运行时支持。Web Shell 在侧边栏导航、表格布局保持和工作树会话管理方面带来了重要的用户体验改进。社区持续面临 CI 可靠性问题——托管代理门控中多处"未识别到测试"的失败引发了大量评论，表明测试发现和隔离机制需要改进。

---

## 版本发布

| 版本 | 类型 | 关键变更 |
|---------|------|-------------|
| **v0.31.1** | Stable | 本地托管模式下 `--channel` 共享托管通道运行时 |
| **desktop-v0.31.1** | Desktop | 强化了暖工作线程池补给的原子性和故障可观测性 |
| **sdk-typescript-v0.1.61** | SDK | 捆绑 CLI v0.31.1 |
| **v0.31.1-nightly** | Nightly | 预发布验证构建 |
| **v0.31.0-nightly** | Nightly | 上一夜构建基准 |

本周期无破坏性变更。

---

## 热门 Issue

### 1. [🔴 P1] SIGHUP 后会话工具调用报告"未记录"
[#15799](https://github.com/QwenLM/qwen-code/issues/15799) — stars-spark

当会话非正常终止时（并行调用期间关闭终端、SIGHUP），进行中的工具调用结果会丢失。恢复时开发者看到"工具执行结果未被记录——可能是网络故障、中止或进程退出导致的。请视为失败并重试"。这会破坏长时间运行的自主工作流，被标记为 P1。

### 2. [🔴 P1] Cron 任务在删除后重新投递提示词
[#21825](https://github.com/QwenLM/qwen-code/issues/21825) — rafael-ariascalles

使用 `cron_delete` 取消仅会话级循环 cron 任务后，提示词仍继续作为 user-role 消息重新投递（~20 分钟内 12+ 次），尽管 `cron_list` 显示无活动任务。调度子系统存在高影响的数据一致性问题。

### 3. [🔴 P2] CI 失败："未识别到测试"模式
[#20732](https://github.com/QwenLM/qwen-code/issues/20732)（284 条评论），[#20783](https://github.com/QwenLM/qwen-code/issues/20783)（218 条评论）

两个 issue 呈现相同模式：CI 运行失败但失败报告中未识别具体测试。机器人标注"临时"状态，暗示失败可能自行恢复，但合计 500+ 条评论表明社区对测试发现和失败溯源的挫败感。

### 4. [🟡 P2] `/resume` 后工作树会话上下文丢失
[#22026](https://github.com/QwenLM/qwen-code/issues/22026) — patchwiredispatch-tech

在 TUI 中通过 `/resume` 选择会话不会恢复其工作树上下文。模型不会收到 `[Resumed] Active worktree` 提醒，破坏了工作树感知工作流的开发者预期。

### 5. [🟡 P2] 用户提示词在子代理上下文中执行
[#15083](https://github.com/QwenLM/qwen-code/issues/15083) — alexanderPanfilovVallettasoftware

后台子代理运行时提交的用户提示词可能在子代理的 AsyncLocalStorage 上下文中执行。延迟的 tool_call 被拒绝（"无已验证的 schema 审查"），且该轮次在子代理的工具策略下运行。这是会话隔离的语义正确性问题。

### 6. [🟡 P2] 会话锁并发负载测试提案
[#20962](https://github.com/QwenLM/qwen-code/issues/20962) — doudouOUC

一份详细提案，建议添加多会话负载测试以测量行锁等待和高并发下的连接池饱和度。74 条评论表明社区对性能表征的强烈需求，聚焦托管代理服务器的每 Turn 会话锁可扩展性。

### 7. [🟡 P2] 恢复阻塞的 Turn 无限期保持活跃
[#22357](https://github.com/QwenLM/qwen-code/issues/22357) — doudouOUC

模型流式处理完成后，Turn 可能进入 `hosted_harness_recovery_blocked` 状态并无限期保持活跃，即使事件推送请求成功。在 11 分钟窗口内观测到。表明 journal 光标推进存在 bug。

### 8. [🟠 P3] 上下文交接延续功能请求
[#15545](https://github.com/QwenLM/qwen-code/issues/15545) — Michael-Logies

提议阈值触发的交接报告：在可配置的填充阈值处写入结构化交接报告，然后在新的上下文中继续。解决了长时间自主运行中原地摘要导致的静默质量衰减问题。

### 9. [🟠 P3] MCP 征询能力不支持
[#17316](https://github.com/QwenLM/qwen-code/issues/17316) — xxwtiancai

MCP 服务器可通过征询协议在交互中途请求结构化用户输入，但 qwen-code 的 MCP 客户端不支持。依赖征询的服务器会失败或静默降级。相关 PR #17358 已提供管道基础，但征询仍为可选项。

### 10. [🟠 P3] Windows 鼠标输入在 TUI 中失效
[#21459](https://github.com/QwenLM/qwen-code/issues/21459) — Alex-TV

在原生 Windows 上，交互式 TUI 中的鼠标滚轮和文本选择功能不可用，因为 `ENABLE_MOUSE_INPUT` 从未被设置。键盘操作正常。Windows 用户的平台一致性缺口。

---

## 关键 PR 进展

### Web Shell 与桌面用户体验
1. **[#22305](https://github.com/QwenLM/qwen-code/pull/22305)** — 平滑侧边栏过渡，统一导航和底部控件，支持自定义外观设置。 *作者：callmeYe*

2. **[#22304](https://github.com/QwenLM/qwen-code/pull/22304)** — 聊天撰写器消失时保持 Markdown 表格的排序、过滤和列布局，清除陈旧选择而非重建。 *作者：wenshao*

3. **[#22377](https://github.com/QwenLM/qwen-code/pull/22377)** — 从 Sources 面板打开委托会话，展示完整 ID 详情，关联会话路由到相应目标。 *作者：qqqys*

4. **[#22383](https://github.com/QwenLM/qwen-code/pull/22383)** — 对齐托管设置 UI，为新会话按用户持久化个人默认值，支持个人默认 + 工作空间覆盖层级。 *作者：wenshao*

### 托管代理与多租户运营
5. **[#21519](https://github.com/QwenLM/qwen-code/pull/21519)** — 双层面多租户服务状态架构，区分租户可观测性和内部 Fleet 运营 API。已通过大测试批准。 *作者：wenshao*

6. **[#17358](https://github.com/QwenLM/qwen-code/pull/17358)** — 为 MCP 客户端握手和拒绝处理器添加可选项征询管道，为未来征询支持奠定基础。 *作者：xxwtiancai*

### 会话管理与守护进程
7. **[#22287](https://github.com/QwenLM/qwen-code/pull/22287)** — 跨守护进程会话转移，经已验证投递。移动空闲会话至授权工作空间并验证断开后状态。 *作者：qqqys*

8. **[#22183](https://github.com/QwenLM/qwen-code/pull/22183)** — 支持跨工作空间移动工作树会话。之前，工作树绑定会话会隐藏移动菜单项。 *作者：wenshao*

9. **[#22147](https://github.com/QwenLM/qwen-code/pull/22147)** — 后台 shell 结果现在区分退出、信号和守护进程关闭情况，被终止的任务在 PID 旁显示"Signal 15"。 *作者：wenshao*

### MCP 与协议
10. **[#22087](https://github.com/QwenLM/qwen-code/pull/22087)** — 自动重连守护进程和 ACP 会话中断开的 MCP 服务器。远程服务器（HTTP、SSE、WebSocket）在 1 秒后重试。 *作者：qqqys*

### 安全与权限
11. **[#22329](https://github.com/QwenLM/qwen-code/pull/22329)** — 仅读取的 shell 命令若访问工作空间外路径则需审批，与文件工具行为保持一致。 *作者：qqqys*

### 性能
12. **[#22139](https://github.com/QwenLM/qwen-code/pull/22139)** — 预删除使用量回收时用增量内存覆盖索引替代全文件同步读取，消除事件循环阻塞和 V8 堆内存耗尽。 *作者：wenshao*

### CI/CD
13. **[#22382](https://github.com/QwenLM/qwen-code/pull/22382)** — lint 门禁新鲜度检查现在可识别 CI 试合并提交，针对试合并基准提交验证 lint 配置。 *作者：yiliang114*

---

## 功能请求趋势

分析 open issue 和 PR 后，呈现以下主导功能方向：

| 主题 | 描述 | 证据 |
|-------|-------------|----------|
| **多代理编排** | 基于 `@mention` 驱动的 Swarm 模式共享留言板，独立工作会话，以及 CLI/Web Shell 面板 | [#22251](https://github.com/QwenLM/qwen-code/issues/22251) |
| **上下文管理** | 阈值触发的结构化报告交接延续；避免静默质量衰减的改进型自动压缩 | [#15545](https://github.com/QwenLM/qwen-code/issues/15545) |
| **MCP 深度** | 完整征询支持、服务器重连和可选项能力声明 | [#17316](https://github.com/QwenLM/qwen-code/issues/17316)，[#22087](https://github.com/QwenLM/qwen-code/pull/22087) |
| **性能表征** | 会话锁并发负载测试；使用量回收优化 | [#20962](https://github.com/QwenLM/qwen-code/issues/20962)，[#22139](https://github.com/QwenLM/qwen-code/pull/22139) |
| **工作空间文件浏览** | Web Shell 中冲突安全的编辑，可视化验证前后对比 | [#22180](https://github.com/QwenLM/qwen-code/pull/22180) |
| **PR 智能** | 只读 PR 诊断、冲突检测、预检和提示词对齐 | [#22314](https://github.com/QwenLM/qwen-code/pull/22314)，[#21946](https://github.com/QwenLM/qwen-code/pull/21946) |

---

## 开发者痛点

1. **CI 可靠性**：托管代理门控中"未识别到测试"模式产生的评论量最高（合计 500+）。当失败无法溯源时，开发者对 CI 信号的信任受损。

2. **Windows 平台缺口**：TUI 中鼠标输入失效（`ENABLE_MOUSE_INPUT` 未设置）、构建脚本中的 `rm -rf`，以及 stdin 非终端检测失败为 Windows 开发者带来障碍。

3. **会话隔离 bug**：工作树上下文在 `/resume` 后未恢复、用户提示词在子代理上下文执行、恢复阻塞的 Turn 无限期保持活跃——会话管理边缘情况仍未完全处理。

4. **CLI 扩展 stdin 处理**：多个 issue（install、link、update、marketplace picker）在 stdin 非终端时静默失败或挂起——这是 CI 环境中的常见场景。

5. **Cron 任务状态一致性**：删除的 cron 任务提示词继续重新投递，尽管 `cron_list` 显示无活动任务——影响调度自动化的数据完整性。

6. **SIGHUP 和非正常终止**：会话非正常结束时工具调用结果未记录，强制重试并可能破坏自主工作流。

---

*数据来源：[github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) — 2026-12-25*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*