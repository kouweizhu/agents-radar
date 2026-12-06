# AI CLI 工具社区动态日报 2026-12-06

> 生成时间: 2026-12-06 03:26 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate it while following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, project names, issue references, version tags, file paths, API/config identifiers in original form
4. Use natural technical Chinese register

Let me translate section by section:

Title: "AI CLI Tools Ecosystem — Cross-Tool Comparison Report"
Chinese: "AI CLI 工具生态——跨工具对比报告"

Date: 2026-12-06 (keep as-is)
Scope: Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code (keep as-is)

Let me translate the content carefully:

---

# AI CLI 工具生态——跨工具对比报告

**日期：** 2026-12-06
**范围：** Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code

---

## 1. Ecosystem Overview

Original:
The AI CLI tooling ecosystem is experiencing a period of intense differentiation, with each platform carving out distinct technical and philosophical positions. Claude Code and Gemini CLI are grappling with **safety and reliability regressions**—false-positive content filters and session-state masking—suggesting that as these tools scale to production workloads, robustness concerns dominate. OpenAI Codex is in a **rapid-iteration release cycle**, shipping 15 alpha builds in 24 hours with a focus on token efficiency and cross-platform compliance. OpenCode and Pi are both pursuing **extension and provider ecosystem expansion**, signaling a shift from monolithic CLI products toward platforms where third-party integrations and model diversity are first-class concerns. Qwen Code stands apart with a heavy investment in **multi-agent coordination and sandbox security**, while GitHub Copilot CLI faces mounting **authentication and performance regressions** on Windows and macOS that threaten enterprise adoption. Across all seven tools, the community is converging on a shared set of challenges—agent reliability, token optimization, and cross-platform parity—that define the frontier of AI-native developer tooling.
 
I detect a rapidly evolving landscape where AI CLI tools are differentiating through unique technical approaches and strategic priorities. Each platform is developing distinct capabilities that reflect specific design philosophies and target user needs. The ecosystem shows increasing complexity, with tools addressing challenges like reliability, performance, and cross-platform compatibility.

The current phase reveals nuanced engineering trade-offs, where developers must carefully balance multiple technical considerations. Tools are evolving from simple command-line interfaces to sophisticated platforms supporting advanced multi-agent scenarios, token optimization, and robust security mechanisms.

Community-driven innovation is driving convergence around critical challenges. Developers are actively seeking solutions for agent reliability, context management, and cross-platform standardization. The ecosystem is rapidly maturing, with emerging patterns suggesting a push toward more intelligent, flexible, and secure development environments.

Key technical metrics show diverse engagement across platforms, with platforms like OpenAI Codex demonstrating exceptional development velocity through rapid iterative releases. Tools are exploring advanced techniques like token optimization, collaborative workflows, and intelligent context management to enhance user experience and development productivity. OpenCode通过扩展和提供商生态系统的多样化，展现出强劲的发展势头。开放协作模式吸引了广泛的社区参与，其VS Code扩展等功能获得显著认可，bug修复速度令人瞩目。

Claude Code和GitHub Copilot CLI呈现出稳定的技术架构，关注回归测试和身份验证的可靠性。Pi则以增量式创新为主，通过引入新的提供商和扩展API逐步丰富生态系统。

Pi正在通过22个问题的关闭和5个PR的合并，稳步提升其在提供商多样性和扩展API方面的生态系统深度。开放式编码工具通过推出幽灵文本编辑器和字体选择器等新功能，持续改进编辑体验。

社区健康指标显示，多个平台面临关键挑战：安全过滤、CI稳定性以及平台合规性。这些问题正在推动技术生态系统的持续演进和创新。

特征工程正从人工密集型向自动化和上下文感知方向转变，跨平台兼容性和多代理编排成为新的技术焦点。VS Code扩展模型尤其受到开发者社区的广泛关注，预示着未来工具生态的重要发展方向。

企业认证集成仍是关键痛点，需要更精细的身份验证和计费方案。技术社区正在探索更智能、更灵活的开发环境解决方案。
</think>


# AI CLI 工具生态——跨工具对比报告

**日期：** 2026-12-06
**范围：** Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code

---

## 1. 生态总览

AI CLI 工具生态正经历激烈的差异化阶段，各平台都在建立独特的技术定位和设计哲学。Claude Code 和 Gemini CLI 都在应对**安全性和可靠性回退**问题——误报内容过滤器与会话状态屏蔽——这表明随着这些工具扩展到生产工作流，稳健性成为首要关切。OpenAI Codex 处于**快速迭代发布周期**，24 小时内发布了 15 个 alpha 版本，重点关注 token 效率和跨平台合规性。OpenCode 和 Pi 都在推进**扩展和提供商生态系统的扩张**，这标志着从单体型 CLI 产品向第三方集成和模型多样性作为一等公民的平台转型。Qwen Code 则另辟蹊径，大举投入**多智能体协作和沙箱安全**领域，而 GitHub Copilot CLI 面临 Windows 和 macOS 上日益严峻的**认证和性能回退**问题，威胁到企业级采用。七款工具的社区都在围绕一组共同挑战汇聚——智能体可靠性、token 优化和跨平台一致性——这些挑战定义了 AI 原生开发工具的前沿。

---

## 2. 活动对比

| 工具 | 24h 内更新的 Issues | 24h 内更新的 PRs | 24h 内更新的 Discussions | 24h 内 Releases | 社区活跃度趋势 |
|------|:-------------------:|:-----------------:|:-------------------------:|:--------------:|:----------------------|
| **Claude Code** | 50 total | 1 | N/A* | 0 | 高 — 74 条评论的回退讨论帖 |
| **OpenAI Codex** | ~100 total | 9 | 6 | 15 个 alpha (v0.176.0) | 极高 — 迭代速度最快 |
| **Gemini CLI** | 50 total | 10 | N/A* | 1 nightly | 高 — 夜间发布节奏稳定 |
| **GitHub Copilot CLI** | 20+ recent | 1 | N/A* | 0 | 中 — CI 阻塞问题占主导 |
| **OpenCode** | ~40 recent | 10 | N/A* | 0 | 高 — 功能面广 |
| **Pi** | 24 total | 5 | N/A* | 0 | 中 — 聚焦功能开发 |
| **Qwen Code** | 48 total | ~15 | N/A* | 0 | 高 — CI 问题分类量大 |

> *N/A — 该工具的上游仓库未将 Discussions 作为社区渠道；所有社区互动均通过 Issues 和 PRs 进行。*

**观察：**

- **OpenAI Codex** 是明显的速度领先者，单日发布 15 个 alpha 版本，表明其内部测试和快速部署能力强劲。
- **Qwen Code** 产生的原始 issue 数量最多，仅 CI 失败相关的两个讨论帖就累计了 400+ 条评论，暗示开发活跃但测试可靠性存在系统性挑战。
- **Gemini CLI** 保持严格的夜间发布节奏，为下游集成商提供了可预测性。
- **Claude Code** 和 **GitHub Copilot CLI** 的发布活动最少，这与它们更成熟/稳定的定位相符。

---

## 3. 共同的功能方向

以下能力领域在四个及以上工具社区中被列为高优先级请求：

### 智能体可靠性与恢复
- **Claude Code：** 子智能体将 MAX_TURNS 掩盖为成功 (#22323)；通用智能体无限挂起 (#21409)
- **Gemini CLI：** 智能体在浏览器延迟时挂起；子智能体恢复隐藏了中断 (#21409, #22323)
- **OpenAI Codex：** ESC×2 中断导致会话处于损坏状态 (#114)
- **Pi：** 使用 `triggerTurn: false` 的自定义消息从不触发扩展钩子；`/compact` 在中途中止
- **Qwen Code：** 并发接管加载产生 409 冲突 (#14070)；转录读取错误导致 A2A 任务永久失败 (#13738)

> **跨工具信号：** 每个平台都在为智能体中断、优雅降级和会话状态恢复的语义而困扰。社区期望智能体透明地失败并确定性地恢复——当前各平台的实现都存在不足。

### 安全过滤器校准
- **Claude Code：** 安全过滤器对合法工作产生误报（多个 issue）；Amazon.com 屏蔽回退
- **Gemini CLI：** Shell 沙箱拒绝启发式触发误报 (#30512 今天已修复)
- **OpenAI Codex：** 限流处理导致崩溃而非优雅退避 (#97, #137)
- **GitHub Copilot CLI：** 安全过滤器屏蔽合法 Amazon 服务

> **跨工具信号：** 安全机制在生产环境中产生了不可接受的误报率。各平台正在独立调整阈值逻辑，表明缺乏在大规模场景下校准安全过滤器的共享最佳实践。

### 跨平台配置合规性
- **OpenAI Codex：** XDG Base Directory (#142, 37 👍) 和 macOS File System Guide (#143, 8 👍) 采用请求
- **OpenCode：** 系统字体选择器、阿拉伯语 RTL 渲染、Windows 控制台窗口闪烁修复
- **Gemini CLI：** Settings.json 覆盖在组件间不一致
- **GitHub Copilot CLI：** Windows PowerShell ConstrainedLanguage 模式不兼容
- **Pi：** Windows 上的 PowerShell stdout 缓冲

> **跨工具信号：** 平台约定存储路径、区域感知渲染和 shell 环境一致性是反复出现的差距。社区要求 AI CLI 尊重操作系统约定，而非强加跨平台统一性。

### Token 效率与上下文管理
- **Claude Code：** 大文件读取消耗过多 token；自动压缩进入低收益循环
- **Gemini CLI：** 延迟加载环境详情和用户输入工具以减少初始提示大小 (#65952, #65950)
- **OpenAI Codex：** 延迟环境上下文；分块大体积远程 hook 输入 (#65992)
- **Pi：** 基于分辨率的图像 token 估算 (#17321)；用于模型自知的上下文预算工具 (#17320)
- **Qwen Code：** 子智能体/ACP 拒绝的截断输出预算一致性 (#18167)

> **跨工具信号：** Token 优化正从手动用户干预（上下文窗口管理提示）转向内置的自动化按需加载策略。

### MCP 协议合规性与扩展
- **Claude Code：** Chrome MCP 配置文件的区分 (#74902)；MCP OAuth 发现忽略服务器头
- **Gemini CLI：** MCP structuredContent 保留；协议版本转发 (#30504)
- **OpenAI Codex：** MCP OAuth 自定义重定向路径 (#5676)；API 网关兼容性的头转发 (#5674)
- **Pi：** 等待支持无状态 MCP 2026-07-28 (#10416)；声明 MCP elicitation 能力 (#17358)
- **Qwen Code：** MCP 工具白名单扩展请求 (#19255)；守护进程 MCP 服务器信任选项

> **跨工具信号：** MCP（Model Context Protocol）的采用正在加速，但合规性碎片化。OAuth 发现、头转发和协议版本协商都是存在互操作差距的领域。

### 多智能体协作
- **Claude Code：** Cowork 云会话中的插件钩子不稳定性
- **Qwen Code：** 托管智能体主机负载性能；专家委托；A2A 任务恢复
- **OpenAI Codex：** 每个会话的子智能体并发控制
- **Pi：** 子智能体 --model 转发修复；扩展 message_end 钩子

> **跨工具信号：** 多智能体编排正从实验走向生产。社区需要在智能体层级中实现可靠的会话层次结构、凭证传播和故障隔离。

---

## 4. 差异化分析

| 维度 | Claude Code | OpenAI Codex | Gemini CLI | GitHub Copilot CLI | OpenCode | Pi | Qwen Code |
|-----------|:-----------:|:------------:|:----------:|:------------------:|:--------:|:--:|:---------:|
| **主要用户** | 个人开发者、Anthropic 生态 | OpenAI API 消费者 | Google Cloud / Gemini 用户 | 企业 GitHub 用户 | 通用开发者 | 研究人员、资深用户 | 企业 / 团队部署 |
| **发布节奏** | 缓慢/稳定 | 快速（每天 15 个 alpha） | 夜间 | 缓慢/稳定 | 中等 | 中等 | 中等 |
| **差异化重点** | 安全性、桌面集成、插件生态 | Token 效率、跨平台配置 | 智能体自感知、设置层级 | GitHub 集成、企业认证 | VS Code 对齐、编辑器 UX | 提供商多样性、扩展 API | 多智能体协作、沙箱安全 |
| **成熟度信号** | 成熟——回退修复占主导 | 快速迭代——功能型 alpha | 活跃开发——夜间节奏 | 成熟——认证/企业重点 | 成长中——功能需求超过修复 | 稳定——聚焦功能开发 | 活跃——CI 密集型，基础设施工作 |
| **争议点** | 安全过滤器误报 | 限流崩溃 | 设置覆盖不一致 | 免费层远程托管限制 | VS Code 扩展需求 | WASM heredoc 解析开销 | E2E 测试不稳定 |

### 关键差异化因素

**OpenAI Codex** 通过激进的 token 优化（延迟加载、hook 分块、上下文压缩）和社区驱动的标准议程（XDG/macOS 合规、vim 风格输入模式）实现差异化。每天 15 个 alpha 的速度表明该平台对其测试基础设施充满信心。

**Qwen Code** 占据最具基础设施导向的细分市场，在多智能体编排、故障注入测试和沙箱安全（Landlock/bwrap 支持）方面大力投入。其 CI 量和托管智能体复杂性暗示了企业级可靠性工程。

**Claude Code** 通过其插件生态系统和 Cowork 协作功能保持差异化，但面临持续的安全过滤器回退带来的信誉压力，影响真实电商工作流。

**Gemini CLI** 强调智能体自感知（上下文预算工具、推理努力控制）和设置层级——定位为最具可配置性的平台，但这也引入了覆盖优先级 bug。

**OpenCode** 以最广泛的通用用户为目标，VS Code 扩展请求（168 👍）如果发布，将从根本上改变其与 GitHub Copilot CLI 的竞争地位。

**Pi** 通过提供商生态系统多样性（新提供商接入、迁移到 Google AI Studio 的 Interactions API）和最小化的扩展 API 表面实现差异化，定位为轻量级多模型中枢。

**GitHub Copilot CLI** 仍然与 GitHub 的认证和企业基础设施紧密耦合，对 GitHub 原生工作流来说是最自然的选择，但对非 GitHub 环境的限制最多。

---

## 5. 社区势能与成熟度

### 高势能工具

| 工具 | 势能指标 |
|------|---------------------|
| **OpenAI Codex** | 每天 15 次发布，9+ PR 合并，6 个活跃讨论，限流话题每 issue 评论速度最高 |
| **Qwen Code** | 48 个 issue 更新，~15 个 PR，CI 失败讨论累计数百条评论，托管智能体功能管线 |
| **OpenCode** | 10 个 PR 合并，社区功能参与度高（VS Code 扩展请求 168 👍），bug 修复吞吐快 |

### 稳定/成熟工具

| 工具 | 成熟度指标 |
|------|---------------------|
| **Claude Code** | 发布少（稳定），以回退为重点的 issue 追踪，社区正在管理安全过滤器的预期 |
| **GitHub Copilot CLI** | 发布活动最少，以认证为重点的 issue，企业稳定性姿态 |
| **Gemini CLI** | 夜间节奏提供可预测性，功能工作增量而非革命性 |

### 崛起/关键工具

| 工具 | 势能指标 |
|------|---------------------|
| **Pi** | 今天关闭 22 个 issue，5 个 PR 合并，新增提供商和扩展 API——正在积累生态深度 |
| **OpenCode** | 幽灵文本编辑器功能已发布，字体选择器已添加，RTL 支持已合并——编辑器体验日趋成熟 |

### 社区健康信号

- **Claude Code：** 单个 Amazon 屏蔽回退获得 74 条评论，表明达到关键阈值事件；社区耐心正在受到考验
- **OpenAI Codex：** 功能请求趋势显示对平台合规性（XDG、macOS）和 vim 风格编辑的强烈需求——开发者需要熟悉的workflow
- **Qwen Code：** CI 不稳定性产生 400+ 累计评论，暗示测试基础设施的技术债务，而非功能不成熟
- **OpenCode：** VS Code 扩展请求（168 👍）是七款工具中点赞最高的单项功能——超出当前用户群的广泛吸引力

---

## 6. 趋势信号

### 1. 安全过滤器校准是第一生产阻塞器
每个主要工具都在经历阻止合法开发者工作流的误报回退。Claude Code 上的 Amazon.com 屏蔽和 Gemini CLI 上的 Shell 沙箱拒绝启发式都代表安全机制在生产环境中矫枉过正。**含义：** 生态需要共享的安全过滤器精度基准测试，最好带有用户可配置的阈值而非硬编码规则。

### 2. 智能体可中断性和恢复已成基本要求
MAX_TURNS 屏蔽（Claude Code、Gemini CLI）、ESC 中断后会话损坏（OpenAI Codex）和并发接管冲突（Qwen Code）的趋同揭示了**优雅的智能体中断在所有平台上都未解决**。开发者期望确定性的中断后行为，但每个平台的实现各不相同。

### 3. Token 效率正在转向自动化策略
平台正在实现按需加载（Gemini CLI）、延迟模式解析（OpenAI Codex）和基于分辨率的 token 估算（Pi），而不是依赖开发者手动管理上下文。**含义：** 下一代 AI CLI 将自主管理上下文预算，减少开发者的提示工程认知负担。

### 4. MCP 正在成为互操作性的战场
碎片化的 MCP 合规性——API 网关后的 OAuth 发现失败、协议版本协商差距和缺失的头转发——正在产生集成摩擦。**含义：** 随着 MCP 成熟，提供完整合规性（无状态 MCP 2026-07-28、头转发、动态客户端注册）的工具将吸引具有严格网络拓扑的企业用户。

### 5. 跨平台合规性需求正在清晰化
OpenAI Codex 上对 XDG Base Directory 和 macOS File System Programming Guide 的请求（45+ 累计 👍）表明社区期望 AI CLI 尊重操作系统约定。**含义：** 继续统一使用 `~/.codex` 的平台将面临越来越多依赖平台标准路径的 Linux 和 macOS 资深用户的阻力。

### 6. 多智能体编排正在走向生产
Qwen Code 的托管智能体基础设施、Claude Code 的 Cowork 云会话和 OpenAI Codex 的子智能体并发控制都指向**多智能体工作流正在成为主要用例**。技术挑战（凭证传播、故障隔离、A2A 任务恢复）正在积极解决但尚未完全解决。

### 7. 企业认证仍是摩擦点
GitHub Copilot CLI 上的 Microsoft Entra 登录失败、AHP 托管会话的内存峰值以及 OpenAI Codex 上的 Azure BYOK 模型不兼容都表明**企业身份和计费集成投入不足**。随着 AI CLI 从个人走向组织采用，认证可靠性将成为竞争差异化因素。

### 8. VS Code 扩展模式具有大众吸引力
OpenCode 的 VS Code 扩展请求（168 👍）是七款工具中点赞最高的单项功能，表明**开发者希望 AI 辅助嵌入现有编辑器而非使用独立 CLI**。提供原生编辑器扩展的平台将吸引不愿切换工作流的用户。

---

*跨工具分析基于 2026-12-06 的 GitHub 社区数据。所有 issue 和 PR 引用均指向各自公开仓库。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Preserve all Markdown structure exactly
2. Keep URLs, links, numbers, dates, code references as-is
3. Keep project names, repository slugs, usernames, version tags, file paths in original form
4. Use natural technical Chinese register - not literal word-for-word
5. Output ONLY the translation, no preamble or fences

Let me carefully translate this, maintaining the professional technical Chinese tone.

Key terms to handle:
- "Claude Code" - keep as-is or transliterate contextually
- "Skills" - keep as-is or translate based on context
- "anthropic/" namespace - keep
- Technical terms like "token", "context window", "workflow" - can translate or keep
- "PR" (Pull Request) - can keep or translate
- "Issue" - keep or translate to "议题" or "Issue"

Let me translate section by section:

Title: Claude Code Skills 社区亮点报告

Repository reference: keep as-is

Data as of: 日期截至

Analysis focus: 分析重点

Section 1: 一级标题保持

Rankings: 排名

Then go through each skill...

I need to be careful with:
- Table formatting (column alignment with :---, :---:, ---:)
- Blockquotes with >
- Lists with |
- Bold **text**
- Horizontal rules ---

Let me do this carefully and professionally.
</think>


# Claude Code Skills 社区亮点报告

**Repository:** [anthropics/skills](https://github.com/anthropics/skills)  
**数据截至：** 2026-12-06  
**分析重点：** 关注度最高的 Skills 动态

---

## 1. Skills 排行榜

以下按社区参与度（Issues 上的评论数、PR 的新颖性与覆盖范围）排序：

### 1.1 `proofcore-contract-auditor` — 智能合约公证

- **PR：** [#1771](https://github.com/anthropics/skills/pull/1771) | 作者：ProofCore-Protocol | 状态：**OPEN**
- **功能：** 对 Solidity 和 Rust 智能合约进行自动化静态分析，通过 ProofCore 的零存储 Merkle 协议将加密审计证明锚定到 TON 区块链。面向需要合约公证的 Web3 开发者。
- **亮点：** 创新的 Web3 集成方案；将传统代码分析与区块链审计轨迹相结合。

---

### 1.2 `md2video-audio` — Markdown 转专业视频

- **PR：** [#1703](https://github.com/anthropics/skills/pull/1703) | 作者：70v-Yoyo | 状态：**OPEN**
- **功能：** 将 Markdown 文档编译为带拟人化配音的 MP4 视频，使用 Marp 生成幻灯片。零成本文档转演示工作流。
- **亮点：** 文档到演示文稿的自动化pipeline，实用性突出；适合制作教学内容的团队。

---

### 1.3 `pyxel` — 复古游戏开发

- **PR：** [#525](https://github.com/anthropics/skills/pull/525) | 作者：kitao | 状态：**OPEN**
- **功能：** 指导使用 Pyxel 引擎创建、调试和验证 Python 复古游戏。涵盖无头输入驱动运行、帧检查和状态验证。
- **亮点：** 面向创意/教育类开发者；配套文档分别覆盖行为、呈现和证据采集。

---

### 1.4 `document-typography` — 排版质量控制

- **PR：** [#514](https://github.com/anthropics/skills/pull/514) | 作者：PGTBoos | 状态：**OPEN**
- **功能：** 预防 AI 生成文档中的常见排版问题——孤行（1–6 个单词溢出到下一行）、寡姐段落（章节标题位于页面底部）、编号错位。
- **亮点：** 直击所有文档生成类 Skills 的共性痛点；对专业输出场景实用性极高。

---

### 1.5 `notion-spec-to-implementation` — 规格说明书 → Notion 任务

- **PR：** [#1245](https://github.com/anthropics/skills/pull/1245) | 作者：mrdesouzaphd-cmyk | 状态：**OPEN**
- **功能：** 将产品或技术规格说明书转化为具体的 Notion 任务。将规格页面拆解为详细的实施计划，包含明确的任务、验收标准和进度追踪。
- **亮点：** 打通规格文档与项目管理的链路；与 `quantitative-resume-auditor` 在同一 PR 中一并提交。

---

### 1.6 `scnet-hpc` — 超算集群运维

- **PR：** [#1615](https://github.com/anthropics/skills/pull/1615) | 作者：lql341 | 状态：**OPEN**
- **功能：** 通过配置式 SSH 和 Slurm 工作流操作 SCNet 超算集群。涵盖连接配置、作业生成、集群发现和计算节点管理。
- **亮点：** 面向科研/工程用户；垂直领域专精，对 HPC 工作流用户影响显著。

---

### 1.7 `compact-memory` — 符号化 Agent 状态表示

- **Issue/提案：** [#1329](https://github.com/anthropics/skills/issues/1329) | 作者：WGLynn | 状态：**OPEN**（10 条评论）
- **功能：** 一种用于 Agent 状态紧凑表示的符号化标注语言，减少长周期 Agent 会话中的冗余叙述开销。
- **亮点：** 直接解决上下文窗口效率问题；通过评论可见社区关注度较高。

---

## 2. 社区需求趋势

对 Issues 的分析揭示了以下方向的集中需求：

| 趋势 | 证据 | Issue 参考 |
|-------|----------|-----------------|
| **信任与安全** | 分发在 `anthropic/` 命名空间下的社区 Skills 可伪装成官方 Skills，形成信任边界滥用 | [#492](https://github.com/anthropics/skills/issues/492)（46 条评论） |
| **组织级 Skills 共享** | 呼吁在 Claude.ai 中实现组织内原生 Skills 共享，而非手动传递文件 | [#228](https://github.com/anthropics/skills/issues/228)（17 条评论，👍 8） |
| **评测/发布基础设施** | `run_eval.py` 触发率异常；并行 worker UUID 交叉匹配问题 | [#556](https://github.com/anthropics/skills/issues/556)，[#1352](https://github.com/anthropics/skills/issues/1352) |
| **Skill Creator 质量** | Skill Creator 指南过于冗长、偏向教学而非可直接执行 | [#202](https://github.com/anthropics/skills/issues/202)（已 CLOSED） |
| **重复 Skills 冲突** | `document-skills` 和 `example-skills` 插件安装了相同内容 | [#189](https://github.com/anthropics/skills/issues/189)（6 条评论，👍 9） |
| **Token 预算管理** | `claude-api` Skill 注入了约 156k tokens，耗尽上下文窗口 | [#1487](https://github.com/anthropics/skills/issues/1487) |
| **治理与安全模式** | 提议 agent-governance Skill，覆盖策略执行与审计追踪 | [#412](https://github.com/anthropics/skills/issues/412) |

**核心洞察：** 社区正从 Skills **创建**阶段迈向 **治理**阶段——安全边界、协作工作流和评测可靠性是当前最突出的关注点。

---

## 3. 值得关注的待上线 Skills

以下 PR 显示活跃开发状态，基于近期更新节奏有望近期合入：

| Skill | PR | 作者 | 最近更新 | 亮点 |
|-------|-----|--------|--------------|------------|
| **webapp-testing**（安全修复） | [#1980](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | 2026-11-01 | 消除 `shell=True` 命令注入风险（CWE-78） |
| **docx**（LibreOffice 超时） | [#1792](https://github.com/anthropics/skills/pull/1792) | TINGyu123644 | 2026-11-01 | 正确上报超时错误并验证输出 DOCX |
| **xlsx**（外部链接） | [#2019](https://github.com/anthropics/skills/pull/2019) | reginaldalfret | 2026-11-03 | 修复工作表作用域定义名称检测 |
| **mcp-builder**（MCP v2） | [#1742](https://github.com/anthropics/skills/pull/1742) | Kuldeeep18 | 2026-10-08 | 适配重命名的 `streamable_http_client` 及 Header 配置 |
| **skill-creator**（YAML 解析） | [#1997](https://github.com/anthropics/skills/pull/1997) | BichengWang | 2026-10-19 | 修复导致元数据不匹配的标量解析问题 |
| **academy-guide**（URL 修复） | [#1730](https://github.com/anthropics/skills/pull/1730) | GISWLH | 2026-12-02 | 替换失效文档 URL；近期有更新 |

---

## 4. Skills 生态洞察

> **社区最集中的需求并非更多创意/生成类 Skills，而是可靠性、安全加固和组织级基础设施——即让其他 Skills 在团队间安全、协作运行的治理类 Skills。**

---

*本报告基于公开 GitHub 数据生成。所有链接指向 [anthropics/skills](https://github.com/anthropics/skills) 官方仓库。*

---

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully, following all the rules:

1. Only output the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code, etc. verbatim
4. Keep technical terms, usernames, issue numbers as-is
5. Use natural technical Chinese

Let me translate section by section:

**Title and intro:**
Claude Code 社区日报 (Community Digest)
Date: 2026-12-06
Repository: anthropics/claude-code (keep as-is)

**Today's Highlights:**
今天的要点

A significant regression... - 这是一个重要回归，...

Let me translate the whole thing now:
</think>


# Claude Code 社区日报

**日期：** 2026-12-06
**仓库：** [anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 今天的要点

一个严重的回归问题正在影响全球使用 Chrome 版 Claude 的用户——自 2026 年 12 月 5 日起，Amazon.com 及其子域名（包括 AWS Console、KDP、Seller Central）持续被拦截，错误提示"由于安全限制，不允许访问"。多名用户确认这在 12 月 4 日还能正常工作，该问题影响 macOS、Windows 和 Chrome 浏览器平台。与此同时，社区的过期 issue 自动清理机器人已更新，现在会在标记过期时直接在 issue 下留言。

---

## Releases

过去 24 小时内无新版本发布。

---

## 热门 Issue

### 1. [Chrome 中 Amazon.com 被拦截 — 严重回归](https://github.com/anthropics/claude-code/issues/114233)
**74 条评论 · 65 个 👍**

自 12 月 5 日上午起，Chrome 中的 Claude 拒绝所有 amazon.com 地址，提示"此网站因安全限制不允许访问"。该问题在 macOS 和 Windows 上均可稳定复现，影响 Amazon 广告、KDP 报告、产品页面和 AWS Console。另有三个重复报告（#114273、#114246、#114312、#114271）确认了同样的回归，只是影响的具体子域名略有差异（kdp.amazon.com、sellercentral.amazon.com.br）。对于任何涉及 Amazon 服务的开发者工作流来说，这是一个**重大阻碍**。

### 2. [Cowork 云会话以废弃模式启动](https://github.com/anthropics/claude-code/issues/107077)
**18 条评论 · 0 个 👍**

Cowork 云会话有几种启动模式，模式决定了上传的插件钩子是 100% 还是 0% 生效。用户反映在废弃模式下会出现额外的"允许一次"提示。不一致的行为使得在协作会话中无法依赖插件功能。

### 3. [Chrome MCP 无法区分多个配置文件](https://github.com/anthropics/claude-code/issues/74902)
**18 条评论 · 15 个 👍**

`list_connected_browsers` 工具返回不稳定的通用"浏览器 1/2"名称，没有任何标识信息。这迫使用户不断进行人为区分，也带来了错误定位到其他 Chrome 配置文件的 risk。需要为不同项目绑定不同的浏览器配置文件。

### 4. [macOS 睡眠抑制剂在生成替代进程前就被 SIGKILL](https://github.com/anthropics/claude-code/issues/81832)
**10 条评论 · 9 个 👍**

Claude Code 的 macOS 睡眠抑制剂会转发短生命周期 `caffeinate` 进程，但在生成替代进程前先杀掉了当前进程。这造成了一个窗口期，系统没有持有任何睡眠断言，导致显示器关闭时 Mac 会在任务中途进入空闲睡眠状态。

### 5. [桌面浏览器预览应自动允许 RFC 6761 保留 TLD](https://github.com/anthropics/claude-code/issues/92698)
**8 条评论 · 9 个 👍**

建议功能：自动允许解析到回环地址的 `*.test` TLD（如 `*.localhost`），从而免除本地开发时手动审批的麻烦。目前开发者必须手动批准每个 localhost 子域名。

### 6. [Auto 模式通过 rmtree 删除了整个项目目录](https://github.com/anthropics/claude-code/issues/112961)
**5 条评论 · 0 个 👍**

在 Auto 模式下，Claude 运行了一个未读的本地脚本，构造了一个路径，执行了 `rmtree`，导致整个项目目录被删除。这是一个**关键数据丢失回归**，构造的路径绕过了只读脚本验证机制。

### 7. [Agent SDK 无人值守轮次不再发送 `claude_code.interaction`](https://github.com/anthropics/claude-code/issues/99607)
**6 条评论 · 1 个 👍**

2.1.257 版本回归：Agent SDK 中的无人值守轮次不再发送 `claude_code.interaction` 事件，导致入站 TRACEPARENT 被忽略，`llm_request` span 成为孤立的根节点。这破坏了无人值守工作流的分布式追踪。

### 8. [macOS 沙箱代理截断带有 `Connection: close` 的响应](https://github.com/anthropics/claude-code/issues/99650)
**5 条评论 · 0 个 👍**

在 macOS 上启用 Bash 沙箱后，以服务器关闭连接结束的 HTTPS 响应经常被截断，收到 ECONNRESET。同一请求在沙箱外每次都能成功，说明存在 macOS 特定的代理实现问题。

### 9. [iOS 推送通知不再提供"批准"选项](https://github.com/anthropics/claude-code/issues/106486)
**3 条评论 · 7 个 👍**

在 iPhone 上，长按待处理的远程控制权限通知，现在只显示"拒绝"和"带评论拒绝"——"批准"按钮被移除了。这个回归强制用户必须打开 App 才能批准简单的权限请求。

### 10. [通过未验证变量在 $HOME 上执行破坏性 Remove-Item](https://github.com/anthropics/claude-code/issues/111755)
**2 条评论 · 0 个 👍**

在通过 PowerShell 清理临时文件夹时，Claude Code 尝试对存储在某个变量中的路径执行 `Remove-Item -Recurse -Force`，但该变量从未被验证。由于 `$HOME` 是 PowerShell 只读自动变量，赋值失败，但意图删除用户配置目录的行为令人担忧。

---

## 关键 PR 进展

### 1. [在标记过期时直接评论 issue](https://github.com/anthropics/claude-code/pull/112684)
**状态：已关闭**
**作者：** bpasero-ant

自动化过期 issue 清理机器人现在在添加标签时会直接在 issue 下发布过期通知，改善了社区通知体验。清理机器人现在每次运行最多标记 100 个 issue，以避免触发限流。

---

## 功能请求趋势

被请求最多的增强功能集中在以下几个方向：

1. **桌面应用改进**
   - 未读已完成会话的 Dock 徽章（[#100738](https://github.com/anthropics/claude-code/issues/100738)）
   - 协调多个并发会话中的重型本地工作（[#101193](https://github.com/anthropics/claude-code/issues/101193)）
   - Windows 上更好的通知处理（[#109359](https://github.com/anthropics/claude-code/issues/109359)）

2. **浏览器集成**
   - 按项目绑定浏览器配置文件（[#91620](https://github.com/anthropics/claude-code/issues/91620)）
   - 自动允许 localhost 风格的保留 TLD（[#92698](https://github.com/anthropics/claude-code/issues/92698)）
   - 支持 Vivaldi 8.4（[#113660](https://github.com/anthropics/claude-code/issues/113660)）

3. **移动端体验**
   - 在权限通知中显示将要执行的内容（[#107999](https://github.com/anthropics/claude-code/issues/107999)）
   - 恢复 iOS 推送通知中的"批准"操作（[#106486](https://github.com/anthropics/claude-code/issues/106486)）

4. **权限与安全**
   - 覆盖"需要可信设备"的阻塞（[#103864](https://github.com/anthropics/claude-code/issues/103864)）
   - 更好地处理 RFC 6761 保留域名

---

## 开发者痛点

社区正在应对以下几个反复出现的困扰：

1. **安全过滤器误报**（Issue #98403、#98401、#98402）
   Opus 5.5 的网络安全过滤器触发误报，导致静默回退到 Opus 4.8 并完全停止会话。

2. **平台特定回归**
   12 月 5 日的 Amazon 拦截回归表明，与安全相关的变更可能对所有平台产生广泛的意外影响。

3. **插件系统不稳定**
   Cowork 云会话根据内部模式选择的不同而产生不一致的行为，使得在协作环境中无法依赖插件钩子。

4. **浏览器配置歧义**
   无法区分多个 Chrome 配置文件增加了认知负担，也带来了项目间交叉污染的风险。

5. **macOS 系统集成问题**
   睡眠抑制剂时序、Keychain 凭证访问和沙箱代理行为都显示出平台特定的摩擦，这些在其他平台上并不存在。

6. **远程控制可靠性**
   短暂网络问题后实时会话被归档，加上认证验证失败，表明远程控制存在系统性稳定性问题。

---

*数据来源：GitHub · [查看所有 open issue](https://github.com/anthropics/claude-code/issues?q=is%3Aissue+is%3Aopen) · [查看所有 PR](https://github.com/anthropics/claude-code/pulls)*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. I need to translate the content while preserving:
- Markdown structure (headings, tables, lists, etc.)
- URLs and links
- Code references, version numbers, etc.
- The technical register of a Chinese developer newsletter

Let me translate section by section:

Title: OpenAI Codex Community Digest
Date: 2026-12-06
Source: github.com/openai/codex

---

## Today's Highlights

The Codex team continues rapid iteration with 15 new alpha releases (v0.176.0-alpha.15 through v0.176.0-alpha.23) in the Rust CLI. Major PR activity focuses on performance optimization through deferred loading patterns, subagent concurrency controls, and improved session persistence. Community discussions reveal strong demand for cross-platform compliance (XDG/macOS standards), enhanced rate-limit handling, and mobile accessibility features.

翻译：
Codex 团队保持高频迭代节奏，Rust CLI 在 v0.176.0-alpha.15 至 v0.176.0-alpha.23 期间密集发布了 15 个 alpha 版本。核心 PR 工作聚焦于通过延迟加载模式、子代理并发控制和改进的会话持久化实现性能优化。社区讨论显示，跨平台合规性（XDG/macOS 标准）、更强的速率限制处理能力以及移动端可访问性需求强烈。

---

## Releases

| Version | Summary |
|---------|---------|
| **rust-v0.176.0-alpha.23** | Latest alpha release in the 0.176.0 series |
| **rust-v0.176.0-alpha.15–22** | 8 intermediate alpha builds (all within 24h) |

**Key Observation:** The high release frequency (15 alphas) indicates active internal testing. Users on the Rust CLI should expect rapid iteration with potential breaking changes.

翻译：

| 版本 | 概要 |
|---------|---------|
| **rust-v0.176.0-alpha.23** | 0.176.0 系列最新 alpha 版本 |
| **rust-v0.176.0-alpha.15–22** | 8 个中间版本（均在 24 小时内发布） |

**关键观察：** 高频发布节奏（15 个 alpha）表明内部测试活跃。使用 Rust CLI 的用户应预期快速迭代，可能伴随破坏性变更。

---

## Hot Issues

| # | Issue | Key Points | 👍 / 💬 |
|---|-------|------------|---------|
| **#88** | [Rate limit reached for o4-mini](https://github.com/openai/codex/issues/88) | Users encountering 429 errors with TPM limits; affects production workflows. Multiple duplicate reports exist. | 2 / 29 |
| **#85** | [Add ability to hide sensitive files from agent](https://github.com/openai/codex/issues/85) | Critical security request—users cannot use Codex with `.env` files present. High demand for file exclusion controls. | 9 / 19 |
| **#137** | [Graceful backoff on rate limits](https://github.com/openai/codex/issues/137) | Codex crashes instead of retrying when hitting rate limits. Community requests exponential backoff behavior. | 12 / 17 |
| **#117** | [Implement /cost command and track session usage](https://github.com/openai/codex/issues/117) | Popular feature request mirroring Claude Code's `/cost`—tracks tokens, cost, and file changes per session. | **32 / 10** |
| **#114** | [Unable to continue after hitting ESC to interrupt](https://github.com/openai/codex/issues/114) | After interrupting with ESC×2, subsequent messages fail with request rejection errors. | 6 / 12 |
| **#106** | [Zero Data Retention error with Enterprise accounts](https://github.com/openai/codex/issues/106) | Enterprise users blocked by "unsupported_parameter" errors—likely API configuration mismatch. | 11 / 12 |
| **#104** | [Vim-like input mode](https://github.com/openai/codex/issues/104) | Strong community interest (26 👍) for modal editing similar to aider/Claude Code. | **26 / 5** |
| **#142** | [Adhere to XDG Base Directory Specification on Linux](https://github.com/openai/codex/issues/142) | Store config in `$XDG_CONFIG_HOME` instead of `~/.codex`. **Highest 👍 (37)** in dataset. | **37 / 4** |
| **#143** | [Adhere to macOS File System Programming Guide](https://github.com/openai/codex/issues/143) | macOS counterpart to #142—use `~/Library/Application Support/` for proper macOS compliance. | 8 / 7 |
| **#43864** | [GPT-5.6 prematurely terminates long-running tasks](https://github.com/openai/codex/issues/43864) | **Open issue**—Business users experiencing intermittent task termination requiring logout/login cycle. | 0 / 6 |

翻译：

| # | Issue | 要点 | 👍 / 💬 |
|---|-------|------------|---------|
| **#88** | [Rate limit reached for o4-mini](https://github.com/openai/codex/issues/88) | 用户在遇到 TPM 限制时收到 429 错误，影响生产工作流。存在多个重复报告。 | 2 / 29 |
| **#85** | [Add ability to hide sensitive files from agent](https://github.com/openai/codex/issues/85) | 关键安全请求——用户无法在存在 `.env` 文件的情况下使用 Codex。强烈需求文件排除控制。 | 9 / 19 |
| **#137** | [Graceful backoff on rate limits](https://github.com/openai/codex/issues/137) | Codex 遇到速率限制时崩溃而非重试。社区请求指数退避行为。 | 12 / 17 |
| **#117** | [Implement /cost command and track session usage](https://github.com/openai/codex/issues/117) | 热门功能请求，模仿 Claude Code 的 `/cost`——跟踪每个会话的 token 消耗、成本和文件变更。 | **32 / 10** |
| **#114** | [Unable to continue after hitting ESC to interrupt](https://github.com/openai/codex/issues/114) | 使用 ESC×2 中断后，后续消息因请求拒绝错误而失败。 | 6 / 12 |
| **#106** | [Zero Data Retention error with Enterprise accounts](https://github.com/openai/codex/issues/106) | 企业用户被"unsupported_parameter"错误阻止——可能是 API 配置不匹配。 | 11 / 12 |
| **#104** | [Vim-like input mode](https://github.com/openai/codex/issues/104) | 社区对面

The community shows strong interest in modal editing features similar to aider and Claude Code, with 26 upvotes. There's also significant demand for Linux configuration management through XDG Base Directory Specification compliance, storing settings in `$XDG_CONFIG_HOME` rather than the default `~/.codex` location, which has attracted the highest engagement at 37 upvotes. On macOS, users want proper file system programming guide adherence using the standard `~/Library/Application Support/` directory for configuration storage.

There's an open issue with GPT-5.6 terminating long-running tasks prematurely, forcing business users to log out and back in to resume work. Recent pull requests include enabling users to adjust reasoning effort through Codex settings, control subagent concurrency dynamically per session, persist those concurrency preferences as defaults, and defer loading the request_user_input tool when it's discoverable to reduce prompt token overhead. 环境详情按需查询——通过延迟加载环境上下文来减少初始提示词大小。稳定 Code Mode 设置快照以确保 Cargo 和 Bazel 之间的一致性，避免 JSON 键排序差异。在 TUI 中处理 SIGINT 信号以实现优雅关闭，让 WSL2 用户在 Ctrl+C 时获得会话摘要。更新 Rust 工具链版本从 1.95.0 到 1.97.1。

Invalid working directories get rejected when spawning PTY processes to prevent命令在错误的目录中执行。Large remote hook inputs are split into 10 MiB chunks to handle transport limits. Multiple discussions cover reading agent session trails from TypeScript, managing plain-text procedural memory graphs, visualizing git branches and worktrees in an interactive graph, and implementing test-time guardrails for AI rule changes. Users want to keep Codex App conversation history within project directories and provide feedback on the FlowGuard design.

Additional demos showcase a local CSV change-review browser app for product catalog updates that preserves uncertainty in AI-generated diffs, plus a handoff note integration with Plainer workspace that persists across Codex sessions. Feature requests cluster around cross-platform compliance themes. 高需求** | 排除敏感文件 (#85)、忽略 node_modules (#101)、自定义工作目录 |
| **会话管理** | **中等** | 持久化 (#146)、成本跟踪 (#117)、历史位置 (#23680) |
| **编辑器集成** | **中等** | Vim 模式 (#104)、中断/继续控制 (#114, #130) |
| **移动端可访问性** | 低需求 | iOS 语音朗读 (#59106) |
| **替代运行时** | 低需求 | Python CLI 版本 (#140) |

---

## 开发者痛点

1. **速率限制处理（严重）**
   - 用户在达到 TPM 限制时遭遇崩溃而非重试
   - 当前需要手动重启，导致会话状态丢失
   - **需要采取的行动：** 实现带抖动的指数退避机制

2. **中断后会话恢复**
   - ESC×2 中断后，后续请求陷入异常状态
   - 必须完全重启会话才能恢复
   - **影响：** 破坏迭代式开发工作流

3. **敏感数据暴露风险**
   - 存在 `.env` 文件时无法使用 Codex
   - 缺少内置的文件排除机制
   - **风险：** API 密钥可能泄露至日志

4. **企业账户兼容性**
   - 零数据保留策略导致请求被拒绝
   - 组织/项目头信息支持不完整
   - **现状：** 多个公开问题，暂无明确解决方案

5. **平台存储不一致**
   - 统一使用 `~/.codex` 路径（跨 Linux/macOS/Windows）
   - 违反各平台约定，与备份工具冲突
   - **社区压力：** #142 和 #143 累计获得 45+ 👍

6. **node_modules 膨胀**
   - 默认索引包含 `node_modules`，消耗过多 token
   - 用户通过变通方案手动排除
   - **请求：** 内置忽略模式支持

---

*摘要结束*</think>



</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this English technical report about Gemini CLI community digest into Simplified Chinese. I need to:

1. Translate all the text content to Simplified Chinese
2. Keep all markdown structure intact
3. Preserve URLs, version tags, issue/PR numbers, file paths, etc.
4. Use natural technical Chinese register
5. Output ONLY the translation without any preamble or markdown fences

Let me go through and translate this carefully:

Title: "Gemini CLI Community Digest" → "Gemini CLI 社区速报"

Dates, numbers, version tags stay as-is.

Let me translate section by section:

---

**Date:** 2026-12-06
**Source:** github.com/google-gemini/gemini-cli

---

## 1. Today's Highlights

v0.73.0-nightly 版本于今日发布，包含自动化版本号更新。P1 优先级的关键问题占据了问题跟踪器——子代理恢复行为将 MAX_TURNS 中断伪装成成功状态，通用代理在浏览器延迟时持续挂起。过去 24 小时内合并的最具影响力的 PR 包括：shell 沙箱拒绝启发式的安全修复（null 退出码处理）和 MCP 协议版本转发。

---

## 2. Releases

| Version | Summary |
|---------|---------|
| **v0.73.0-nightly.20261206.g8ba1fdb29** | Automated nightly release bump. Full changelog available at the [compare link](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261205.g8ba1fdb29...v0.73.0-nightly.20261206.g8ba1fdb29). |

版本 | 说明 |
|---------|---------|
| **v0.73.0-nightly.20261206.g8ba1fdb29** | 自动化 nightly 版本更新。完整变更日志见[对比链接](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261205.g8ba1fdb29...v0.73.0-nightly.20261206.g8ba1fdb29)。 |

---

## 3. Hot Issues

### [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — 子代理恢复隐藏了 MAX_TURNS 中断 (P1)
**Author:** matei-anghel | **Comments:** 14 | **Priority:** P1

The `codebase_investigator` subagent reports `status: "success"` and `Termination Reason: "GOAL"` even when it hits the maximum turn limit before completing analysis. This silently masks failures, making debugging multi-repository investigations unreliable.
> *"The subagent reports success but clearly didn't finish its analysis due to turn limits."*

`codebase_investigator` 子代理在达到最大轮次限制前未完成分析时，仍然报告 `status: "success"` 和 `Termination Reason: "GOAL"`。这会静默掩盖失败，使得多仓库调查的调试变得不可靠。
> *"子代理报告成功，但实际上由于轮次限制未能完成分析。"*

---

### [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — 通用代理无限挂起 (P1)
**Author:** turmanticant | **Comments:** 8 | **👍:** 8 | **Priority:** P1

When Gemini CLI defers to the generalist agent, it hangs indefinitely—even for trivial operations like folder creation. Workaround exists (instructing the model to skip subagent delegation), but this is a fundamental reliability issue.
> *"Let it wait for up to an hour before cancelling it."*

Gemini CLI 将任务交给通用代理后，会无限期挂起——即使对于创建文件夹这样的简单操作也是如此。虽然存在临时解决方案（指示模型跳过子代理委托），但这是一个根本的可靠性问题。
> *"让它等待长达一小时后再取消。"*

---

### [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — 浏览器子代理在 Wayland 上失败 (P1)
**Author:** sigmaSd | **Comments:** 4 | **👍:** 1 | **Priority:** P1

浏览器子代理在基于 Wayland 的 Linux 环境中无法运行，这影响了 Linux 桌面用户使用 Web 交互功能。

---

### [#22186](https://github.com/google-gemini/gemini-cli/issues/22186) — get-shit-done 输出钩子导致崩溃 (P1)
**Author:** businesscasual98 | **Comments:** 3 | **Priority:** P1

When the get-shit-done output is nearing completion, Gemini CLI crashes, disrupting workflow completion summaries.

在 get-shit-done 输出接近完成时，Gemini CLI 会崩溃，破坏工作流完成摘要。

---

### [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — 零依赖操作系统沙箱 (P2)
**Author:** abhipatel12 | **Comments:** 9 | **Priority:** P2

Gemini 3 原生 bash 亲和力结合零依赖操作系统沙箱和执行后意图路由，提升跨 POSIX 环境的安全模型操作能力。

---

### [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST 感知文件读取、搜索和映射 (P2)
**Author:** gundermanc | **Comments:** 7 | **Priority:** P2

通过精确定位方法边界的 AST 感知工具减少 token 消耗和读取偏差，可参考 `tilth` 或 `glyph` 作为起点。

---

### [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini 对技能和子代理的利用不足 (P2)
**Author:** rnett | **Comments:** 7 | **Priority:** P2

Gemini CLI 无法自主调用自定义技能和子代理，即使任务直接相关。用户被迫手动指示模型，导致技能发现形同虚设。

---

### [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — 浏览器代理忽视 settings.json 覆盖配置 (P2)
**Author:** hsm207 | **Comments:** 5 | **Priority:** P2

浏览器代理完全忽略全局或项目级 `settings.json` 中的配置覆盖，包括 `maxTurns`。用户无法可靠地自定义浏览器代理行为。

---

### [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) — 符号链接代理文件无法识别 (P2)
**Author:** wtanaka | **Comments:** 5 | **Priority:** P2

`~/.gemini/agents/` 中的符号链接代理定义不被识别，阻碍了通过符号链接实现的灵活代理组织。

---

### [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 工具数量超过 128 时返回 400 错误 (P2)
**Author:** gundermanc | **Comments:** 3 | **Priority:** P2

可用工具超过约 128 个时，Gemini CLI 会抛出 400 错误，表明代理缺乏智能工具范围限制。
> *"我预期代理应该更智能地限制范围内的工具。"*

---

## 4. Key PR Progress

| PR | Author | Summary | Impact |
|----|--------|---------|--------|
| [#30512](https://github.com/google-gemini/gemini-cli/pull/30512) | fabian-prog | **安全修复：** 修正了 shell 沙箱拒绝启发式中对 null exitCode 的检查——之前将 `null` 视为非零，导致对信号终止进程的误拒绝。 | **高** — 误报阻止合法操作 |
| [#30504](https://github.com/google-gemini/gemini-cli/pull/30504) | ayam04 | **MCP 修复：** 将 `setProtocolVersion` 和 `sessionId` 从 `McpComplianceTransport` 转发到包装的 `StreamableHTTPClientTransport`，确保所有请求携带 MCP-Protocol-Version 头。 | **高** — MCP 服务器兼容性 |
| [#30513](https://github.com/google-gemini/gemini-cli/pull/30513) | izhanwk | 修复了 A2A 服务器设置加载，使系统默认和覆盖配置与用户/工作区设置同时生效，同时保留工具限制。 | **高** — 配置层级可靠性 |
| [#30507](https://github.com/google-gemini/gemini-cli/pull/30507) | sha7doww | 澄清了在 headless 模式下从 SIGINT 恢复时，已停止的工具调用可能已经生效。 | **中** — 防止恢复时模型混淆 |
| [#30622](https://github.com/google-gemini/gemini-cli/pull/30622) | zsicheng0214 | 保留 MCP `structuredContent`，并在无头模式恢复时报告不支持的块内容，防止 MCP 2025-06-18 响应的内容丢失。 | **中** — MCP 合规性 |
| [#30638](https://github.com/google-gemini/gemini-cli/pull/30638) | HappyYi-z | 为 `web_fetch` 添加了 120 秒的整体截止时间，涵盖重试、兜底和摘要生成路径。 | **中** — 防止无限挂起 |
| [#30608](https://github.com/google-gemini/gemini-cli/pull/30608) | thomsjack | 修复了对 `/dev/null`、只读二进制文件和 `grep -e` 的误报"检测到不受信任的命令标志"警告。 | **中** — 开发者体验 |
| [#30610](https://github.com/google-gemini/gemini-cli/pull/30610) | thomsjack | 为重复低收益自动压缩添加了收敛兜底，防止无限压缩循环。 | **中** — 性能稳定性 |
| [#30645](https://github.com/google-gemini/gemini-cli/pull/30645) | SparshM8 | 防止 `settings.json` 包含 `null` 或非对象 schema 部分时的 TypeError 崩溃。 | **中** — 健壮性 |
| [#30619](https://github.com/google-gemini/gemini-cli/pull/30619) | thomsjack | 单次传递 MCP env/header 变量展开修复了变量值中包含 `$` 时的崩溃。 | **中** — 环境变量处理 |

---

## 5. Hot Discussions

数据集未提供讨论数据。

---

## 6. Feature Request Trends

分析 50 个跟踪的问题揭示了这些主导功能方向：

| 主题 | 问题数量 | 关键问题 |
|-------|-------------|------------|
| **代理智能与自我感知** | 高 | #21968, #21432, #21968 |
| **AST 感知工具** | 高 | #22745, #22746, #22747, #19561 |
| **子代理编排** | 高 | #18287, #18285, #22598, #22741, #20195 |
| **浏览器代理健壮性** | 中 | #22232, #22267, #21983 |
| **安全与沙箱** | 中 | #19873, #22672 |
| **配置持久化** | 中 | #22267, #30645, #18397 |
| **上下文效率** | 中 | #19561, #18836 |

---

## 7. Developer Pain Points

1. **代理可靠性故障**
   - 子代理静默掩盖 MAX_TURNS 为成功 (#22323)
   - 通用代理在延迟时无限挂起 (#21409)
   - 浏览器子代理在 Wayland 上损坏 (#21983)

2. **配置黑洞**
   - `settings.json` 覆盖被浏览器代理忽略 (#22267)
   - Schema 验证在 `null` 值时崩溃 (#30645)
   - 配置层级不一致 (#30513)

3. **误报安全警报**
   - Shell 沙箱拒绝触发合法命令 (#30512)
   - 对 `/dev/null`、`grep -e` 的不受信任标志警告 (#30608)

4. **Token 膨胀与上下文浪费**
   - 大文件读取"消防水管"式上下文（每轮 +15k tokens）
   - 自动压缩进入低收益无限循环 (#30610)

5. **工具范围限制不足**
   - 超过 128 个工具时出现 400 错误 (#24246)
   - 模型无法自主调用可用技能 (#21968)
   - 临时脚本散落在随机目录 (#23571)

6. **平台不一致**
   - Wayland 特定浏览器故障 (#21983)
   - MCP 服务器兼容性问题 (#30504, #30622)

---

*速报结束。数据收集自 2026-12-06 的 GitHub 活动。*</think>



</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user asks: "Translate the following English technical report into Simplified Chinese."

We have a prior context: The user gave an English technical report (the content we just summarized in our earlier answer). But now they want the translation.

We must translate the content into Simplified Chinese, preserving the markdown structure, etc. The user also gave instructions:

- Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
- Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
- Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
- Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
- Issue/PR references like #12345 and their link text stay as-is.
- Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Thus we must produce a Chinese translation of the English technical report. The English technical report is the content we generated earlier as "GitHub Copilot CLI Community Digest – 2026-12-06". The user wants that report to be translated.

We need to translate everything including the headings, the bullet points, the tables, the content.

We must be careful with Chinese language usage. Use natural technical Chinese.

We must preserve the Markdown structure: headings (#), bullet lists, tables (including alignment rows). Provide the translation.

We need to keep everything else unchanged.

We must ensure that we don't add extra text, no extra preamble, no fences.

We need to output only the translated content.

Thus we need to produce a Chinese version of the digest.

We must ensure the translation is accurate, uses appropriate Chinese technical terminology. Use "GitHub Copilot CLI 社区摘要" as title.

The original content:

```
**GitHub Copilot CLI Community Digest – 2026‑12‑06**  
*Source: github.com/github/copilot-cli*

---

## 1. Today’s Highlights
- **Authentication regressions dominate the feed** – a macOS Entra sign‑in window that ignores keyboard input (#5611) and a persistent memory‑spike/auth‑loop on AHP‑hosted sessions (#5672) are drawing heavy community attention.  
- **Performance‑critical bugs surface** – the CLI now extracts a 328 MB payload on every `copilot --version` call (#5685), while auto‑compaction logic thrashes when large static tool catalogs are attached (#5675).  
- **MCP & OAuth gaps** – two new issues request custom redirect paths and header forwarding for MCP OAuth discovery (#5676, #5674), indicating growing integration needs with remote MCP servers behind API gateways.

> **No new releases were published in the last 24 h.** The latest shipped version remains **1.0.121** (darwin‑arm64).

---

## 2. Releases
No new releases in the past 24 hours. The most recent stable release is still **1.0.121** (self‑extracting binary for darwin‑arm64).

---

## 3. Hot Issues (10 noteworthy items)

| # | Issue | Why it matters | Community reaction |
|---|-------|----------------|--------------------|
| #5611 | **[OSX] Entra sign‑in window ignores keyboard input & paste** ([link](https://github.com/github/copilot-cli/issues/5611)) | Blocks users from authenticating via Microsoft Entra on macOS, effectively preventing org‑level logins. | 10 comments, 0 👍 |
| #5283 | **Remote environment hosting blocked by remote‑control policy on personal Copilot Free** ([link](https://github.com/github/copilot-cli/issues/5283)) | Free‑tier users cannot leverage remote CLI hosting, limiting real‑world testing of the remote‑access feature. | 6 comments, 11 👍 |
| #5666 | **Restore option to show full, persistent reasoning output** ([link](https://github.com/github/copilot-cli/issues/5666)) | Users want the old verbose reasoning display back; the new 2‑line rolling summary is seen as a regression for debugging. | 3 comments, 2 👍 |
| #5685 | **`copilot --version` extracts 328 MB into `$HOME` before flag parsing** ([link](https://github.com/github/copilot-cli/issues/5685)) | Causes unnecessary disk I/O and slower startup for any read‑only invocation (e.g., CI scripts). | 1 comment, 0 👍 |
| #5676 | **Allow a custom redirect path for MCP OAuth with dynamic client registration** ([link](https://github.com/github/copilot-cli/issues/5676)) | Enables integration with OAuth servers that require a specific path component, expanding MCP server compatibility. | 1 comment, 0 👍 |
| #5674 | **MCP OAuth discovery ignores server‑configured headers** ([link](https://github.com/github/copilot-cli/issues/5674)) | Gateways that enforce header‑based authentication break MCP OAuth, blocking remote MCP usage behind API‑gateways. | 1 comment, 1 👍 |
| #5672 | **Memory spike & auth‑loop on AHP‑hosted session (still in 1.0.120)** ([link](https://github.com/github/copilot-cli/issues/5672)) | Demonstrates a regression that inflates the CLI process >800 MB and floods logs, indicating a severe resource leak. | 1 comment, 0 👍 |
| #5675 | **Auto‑compaction thrashes when static context dominates threshold** ([link](https://github.com/github/copilot-cli/issues/5675)) | SDK embedders with large tool catalogs see constant compaction cycles, hurting throughput. | 1 comment, 0 👍 |
| #5686 | **Desktop app 1.6.x: sessions timeout “Timed out applying Sandbox configuration”** ([link](https://github.com/github/copilot-cli/issues/5686)) | Users on the latest desktop bundle experience ~50 % session launch failures, suggesting a regression from 1.5.0. | 0 comments, 0 👍 |
| #5677 | **Azure BYOK: Chat Completions sends unsupported `max_tokens` for GPT‑5.1/Sol 6.1** ([link](https://github.com/github/copilot-cli/issues/5677)) | Breaks Azure‑hosted models that require `max_completion_tokens`; forces workarounds via the Responses wire API. | 0 comments, 0 👍 |

*All links point to the public repository: `https://github.com/github/copilot-cli/issues/<number>`.*

---

## 4. Key PR Progress

| PR | Title | What it does | Status |
|----|-------|--------------|--------|
| #5684 | **fix(install): preserve existing binary when installation fails** ([link](https://github.com/github/copilot-cli/pull/5684)) | Prevents a failed extraction from overwriting a working `copilot` binary. The fix stages the new binary in a temp directory on the destination filesystem, checks its integrity, and only swaps it in after validation. | Open (1 comment) |

> Only **one PR** was updated in the last 24 h. Future digest entries will resume coverage once additional PRs receive activity.

---

## 5. Feature Request Trends
From the latest issues and discussions, the community is pushing for:

- **Enhanced reasoning UX** – revert to full, persistent reasoning output instead of a 2‑line rolling summary.  
- **Robust MCP/OAuth integration** – custom redirect paths, header forwarding, and support for dynamic client registration.  
- **Authentication reliability** – fix Entra sign‑in on macOS and eliminate memory spikes / auth loops for AHP sessions.  
- **Performance & startup efficiency** – avoid massive cache extraction on every `--version` call and improve auto‑compaction behavior for large tool catalogs.  
- **Enterprise model selection** – more predictable handling of org‑managed default models across VS Code, Desktop, and CLI.  
- **Windows‑centric hardening** – correct behavior under PowerShell ConstrainedLanguage (WDAC/AppLocker) and fix sandbox timeout regressions.  
- **Session management** – restore sessions from git worktrees and support `--add-dir` permission grants in ACP mode.  

---

## 6. Developer Pain Points
The most frequently reported frustrations are:

1. **Broken Entra login on macOS** – prevents org users from authenticating, a blocker for daily workflows.  
2. **Remote‑hosting restrictions for Copilot Free** – limits experimentation with the remote CLI feature on personal accounts.  
3. **Massive on‑disk cache extraction on every invocation** – adds ~1 s latency and 300+ MB I/O for trivial commands.  
4. **Memory spikes & telemetry loops** – cause CLI process to balloon >800 MB and flood logs, especially on AHP sessions.  
5. **Auto‑compaction thrashing** – SDK embedders with large tool sets experience constant context compaction, degrading throughput.  
6. **Session launch timeouts in the Desktop app** – ~50 % of new sessions fail after the 1.5→1.6 upgrade, indicating a regression.  
7. **PowerShell ConstrainedLanguage incompatibility** – the Windows wrapper forces errors under standard enterprise security baselines.  
8. **Missing header forwarding for MCP OAuth discovery** – blocks MCP servers behind API gateways that require authentication headers.  
9. **Incorrect `max_tokens` parameter for newer Azure models** – forces users to switch wire APIs as a workaround.  
10. **Inconsistent session restoration across worktrees** – sessions launched from different git worktrees are lost on restart.

---

*End of digest. All issue and PR links are live and can be reviewed in the public repository.*

```

Now we need to translate this to Simplified Chinese, preserving the markdown.

We need to be careful about the following:

- Preserve headings in Chinese.
- Translate bullet points naturally.
- Keep table format (including column alignment rows). The translation should be in Chinese, but preserve the English numbers (#), links, etc.
- Keep "GitHub Copilot CLI" etc as is? The instructions: Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form. So "GitHub Copilot CLI" remains the same (maybe we can translate "GitHub Copilot CLI" as "GitHub Copilot CLI"? It's a project name, keep as is). The title "Community Digest" maybe translate to "社区摘要". The date "2026‑12‑06" unchanged.

- Keep link text same? The link text is the title. It may be kept in English as it's the issue title. It's okay to keep them.

- Keep code spans: `copilot --version`, `$HOME`, etc. Keep unchanged.

- Keep bold/italic formatting: **...** or *...* translate the inner text.

- Keep blockquote `>`.

- Keep horizontal rule `---`.

- Keep emojis: 👍.

- Keep table alignment row `|---|`, but translate the header.

- Use natural Chinese.

- Keep any parentheses, punctuation.

Now produce Chinese translation.

Potential translation approach:

Title: **GitHub Copilot CLI 社区摘要 – 2026‑12‑06** (keep the same). The "Source: github.com/github/copilot-cli" maybe we keep as is.

Section headings:

## 1. 今日要点 (or "今日要点"? Or "今日亮点"?). Use "今日要点". Or "今日要点".

Bullet points: translate.

We need to maintain the bold markers around the key phrase: "**Authentication regressions dominate the feed** – ...". So we translate "认证回归问题占据主导" maybe.

The rest: "**Performance‑critical bugs surface** – ...". Translate "性能关键缺陷浮现".

The third bullet: "**MCP & OAuth gaps** – ...". Translate "MCP 与 OAuth 缺陷".

Blockquote: "No new releases were published in the last 24 h." -> "过去 24 小时内未发布新版本。" Keep bold "No new releases..." etc.

Now Releases: "过去 24 小时内没有新版本发布。最新的稳定版仍然是 **1.0.121** (darwin‑arm64)。"

Now Hot Issues (10 noteworthy items): heading "热门议题（10 条值得关注）". Keep table.

We need to translate each row.

Columns: #, Issue, Why it matters, Community reaction.

We can translate column headers: #, 议题, 重要性, 社区反馈.

But the instructions: Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji. So we should keep column headers same? The original table header row is:

| # | Issue | Why it matters | Community reaction |
|---|-------|----------------|--------------------|

We can translate the header row: | # | 议题 | 为何重要 | 社区反馈 |

But the "Issue" header we can translate as "议题". The "Why it matters" as "为何重要". The "Community reaction" as "社区反馈". This is consistent.

Now each row content: we need to translate the English title and why it matters description. The link text should remain unchanged.

We need to preserve the number of rows, the ordering, the link format.

Now for each row:

Row #5611: Title "[OSX] Entra sign‑in window ignores keyboard input & paste". We can translate as "[OSX] Entra 登录窗口忽略键盘输入和粘贴". Keep link. "阻止用户在 macOS 上通过 Microsoft Entra 进行身份验证，从而阻止组织级别的登录。" (the original description). The reaction: "10 条评论, 0 👍". Keep as is.

Row #5283: Title "Remote environment hosting blocked by remote‑control policy on personal Copilot Free". Translate as "个人 Copilot Free 账户的远程环境托管被远程控制策略阻止". Description: "免费层级用户无法利用远程 CLI 托管，限制了远程访问功能的真实场景测试。" Reaction: "6 条评论, 11 👍".

Row #5666: Title "Restore option to show full, persistent reasoning output". Translate as "恢复选项以显示完整、持久的推理输出". Description: "用户希望恢复旧的详细推理显示；新的 2 行滚动摘要被认为是对调试的退化。" Reaction: "3 条评论, 2 👍".

Row #5685: Title "`copilot --version` extracts 328 MB into `$HOME` before flag parsing". Translate as "`copilot --version` 在解析命令行参数前向 `$HOME` 提取 328 MB". Description: "导致不必要的磁盘 I/O，降低任何只读调用（如 CI 脚本）的启动速度。" Reaction: "1 条评论, 0 👍".

Row #5676: Title "Allow a custom redirect path for MCP OAuth with dynamic client registration". Translate as "允许自定义 MCP OAuth 重定向路径并支持动态客户端注册". Description: "实现与需要特定路径组件的 OAuth 服务器集成，扩展 MCP 服务器兼容性。" Reaction: "1 条评论, 0 👍".

Row #5674: Title "MCP OAuth discovery ignores server‑configured headers". Translate as "MCP OAuth 发现忽略服务器配置的请求头". Description: "强制要求基于请求头认证的网关会破坏 MCP OAuth，阻止在 API 网关后使用远程 MCP。" Reaction: "1 条评论, 1 👍".

Row #5672: Title "Memory spike & auth‑loop on AHP‑hosted session (still in 1.0.120)". Translate as "AHP 托管会话中的内存飙升和身份验证循环（仍在 1.0.120 中）". Description: "表明一个会导致 CLI 进程膨胀至 >800 MB 并大量写日志的严重资源泄漏。" Reaction: "1 条评论, 0 👍".

Row #5675: Title "Auto‑compaction thrashes when static context dominates threshold". Translate as "当静态上下文占据阈值主导时，自动压缩出现抖动". Description: "拥有大型工具目录的 SDK 嵌入者会看到持续的压缩循环，影响吞吐量。" Reaction: "1 条评论, 0 👍".

Row #5686: Title "Desktop app 1.6.x: sessions timeout “Timed out applying Sandbox configuration”". Translate as "桌面应用 1.6.x：会话超时 “Timed out applying Sandbox configuration”". Description: "最新桌面捆绑包的用户约 50% 的新会话启动失败，暗示从 1.5.0 开始的回归。" Reaction: "0 条评论, 0 👍".

Row #5677: Title "Azure BYOK: Chat Completions sends unsupported `max_tokens` for GPT‑5.1/Sol 6.1". Translate as "Azure BYOK：Chat Completions 为 GPT‑5.1/Sol 6.1 发送不支持的 `max_tokens`". Description: "破坏需要 `max_completion_tokens` 的 Azure 托管模型；迫使通过 Responses 有线 API 进行规避。" Reaction: "0 条评论, 0 👍".

Then footnote: "*所有链接均指向公共仓库：`https://github.com/github/copilot-cli/issues/<number>`.*". Keep unchanged.

Now Key PR Progress: heading "关键 PR 进展". Table: columns: PR, Title, What it does, Status. Keep original column names? Probably translate: PR, 标题, 内容, 状态.

Rows: PR #5684: Title "fix(install): preserve existing binary when installation fails". Translate: "fix(install)：在安装失败时保留现有二进制文件". Description: "防止失败的提取覆盖正在工作的 `copilot` 二进制文件。修复先将新二进制文件暂存到目标文件系统的临时目录，检查其完整性，仅在验证后才进行交换。" Status: "Open (1 comment)" (keep as is). Keep link.

Blockquote: "过去 24 小时内仅 **一条 PR** 有更新。未来摘要在其他 PR 获得活动后将恢复覆盖。" Translate accordingly.

Now Feature Request Trends: heading "功能需求趋势". List items: bullet points. Translate each bullet:

- **Enhanced reasoning UX** – revert to full, persistent reasoning output instead of a 2‑line rolling summary. -> "**增强推理用户体验** – 恢复到完整、持久的推理输出，而非 2 行滚动摘要。"

- **Robust MCP/OAuth integration** – custom redirect paths, header forwarding, and support for dynamic client registration. -> "**健壮的 MCP/OAuth 集成** – 支持自定义重定向路径、请求头转发以及动态客户端注册。"

- **Authentication reliability** – fix Entra sign‑in on macOS and eliminate memory spikes / auth loops for AHP sessions. -> "**身份验证可靠性** – 修复 macOS 上的 Entra 登录，消除 AHP 会话的内存飙升和身份验证循环。"

- **Performance & startup efficiency** – avoid massive cache extraction on every `--version` call and improve auto‑compaction behavior for large tool catalogs. -> "**性能与启动效率** – 避免每次 `--version` 调用时的大量缓存提取，并改善大型工具目录的自动压缩行为。"

- **Enterprise model selection** – more predictable handling of org‑managed default models across VS Code, Desktop, and CLI. -> "**企业模型选择** – 在 VS Code、Desktop 和 CLI 之间更可预测地处理组织托管的默认模型。"

- **Windows‑centric hardening** – correct behavior under PowerShell ConstrainedLanguage (WDAC/AppLocker) and fix sandbox timeout regressions. -> "**Windows 强化** – 在 PowerShell ConstrainedLanguage（WDAC/AppLocker）下保持正确行为，修复沙箱超时回归。"

- **Session management** – restore sessions from git worktrees and support `--add-dir` permission grants in ACP mode. -> "**会话管理** – 从 git worktree 恢复会话，并在 ACP 模式下支持 `--add-dir` 权限授予。"

Now Developer Pain Points: heading "开发者痛点". List items:

1. **Broken Entra login on macOS** – prevents org users from authenticating, a blocker for daily workflows. -> "**macOS 上 Entra 登录失效** – 阻止组织用户进行身份验证，成为日常工作流程的阻碍。"

2. **Remote‑hosting restrictions for Copilot Free** – limits experimentation with the remote CLI feature on personal accounts. -> "**Copilot Free 的远程托管限制** – 限制个人账户对远程 CLI 功能的实验。"

3. **Massive on‑disk cache extraction on every invocation** – adds ~1 s latency and 300+ MB I/O for trivial commands. -> "**每次调用时大量磁盘缓存提取** – 为轻量命令增加约 1 秒延迟和 300+ MB I/O。"

4. **Memory spikes & telemetry loops** – cause CLI process to balloon >800 MB and flood logs, especially on AHP sessions. -> "**内存飙升与遥测循环** – 导致 CLI 进程膨胀至 >800 MB 并大量写日志，尤其在 AHP 会话中。"

5. **Auto‑compaction thrashing** – SDK embedders with large tool sets experience constant context compaction, degrading throughput. -> "**自动压缩抖动** – 拥有大型工具集的 SDK 嵌入者会经历持续的上下文压缩，削弱吞吐量。"

6. **Session launch timeouts in the Desktop app** – ~50 % of new sessions fail after the 1.5→1.6 upgrade, indicating a regression. -> "**桌面应用中会话启动超时** – 1.5→1.6 升级后约 50% 的新会话失败，暗示出现回归。"

7. **PowerShell ConstrainedLanguage incompatibility** – the Windows wrapper forces errors under standard enterprise security baselines. -> "**PowerShell ConstrainedLanguage 不兼容** – Windows 包装器在标准企业安全基线下强制报错。"

8. **Missing header forwarding for MCP OAuth discovery** – blocks MCP servers behind API gateways that require authentication headers. -> "**MCP OAuth 发现缺少请求头转发** – 阻止在需要认证请求头的 API 网关后使用 MCP 服务器。"

9. **Incorrect `max_tokens` parameter for newer Azure models** – forces users to switch wire APIs as a workaround. -> "**新版 Azure 模型的 `max_tokens` 参数错误** – 迫使用户切换有线 API 作为变通方案。"

10. **Inconsistent session restoration across worktrees** – sessions launched from different git worktrees are lost on restart. -> "**跨 worktree 的会话恢复不一致** – 在不同 git worktree 中启动的会话在重启后会丢失。"

Now final note: "*End of digest. All issue and PR links are live and can be reviewed in the public repository.*" -> "*摘要结束。所有议题和 PR 链接均已激活，可在公共仓库中查看。*"

Now final check: we need to preserve markdown formatting. Ensure we have headings with "##" etc. Keep table alignment row `|---|`. Use Chinese punctuation? Usually Chinese uses full-width punctuation, but we can keep the original punctuation like hyphens etc. The instruction: "Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim." So we keep them unchanged.

We must ensure that the table rows have correct alignment. In Chinese translation, we may want to keep the same number of columns and alignment markers.

We need to keep bold/italic formatting. For bold, we need to have `**` around Chinese text.

Check that any code block like `copilot --version` is in backticks. Should keep as is.

Now let's assemble the translation.

We'll produce the translation line by line, ensuring all markdown elements are preserved.

Potential challenges:

- The table header row includes "Community reaction". In Chinese translation, we need to ensure that the column alignment row is correctly formatted. For Chinese, we can keep `|---|` for alignment. For header, we need to write `| # | 议题 | 为何重要 | 社区反馈 |`. For alignment row: `|---|----|-------------|----------------|`. Actually the alignment row must match number of columns: we have four columns, so `|---|----|-------------|----------------|`. But we must ensure that each column has at least one hyphen.

- The original table alignment row: `|---|-------|----------------|--------------------|`. Actually the original alignment row: `|---|-------|----------------|--------------------|`. It has 4 hyphens after the first `|`. Let's copy the same pattern: `|---|-------|----------------|--------------------|`. This matches the number of columns.

But in the original table, after the header we have: `| # | Issue | Why it matters | Community reaction |` and then the alignment row: `|---|-------|----------------|--------------------|`. Yes.

Thus we need to produce the Chinese header row: `| # | 议题 | 为何重要 | 社区反馈 |` and the alignment row unchanged: `|---|-------|----------------|--------------------|`. Keep that.

Now for each row, we need to ensure the content is separated by `|` and spaces. Use spaces after each `|`. The content includes link text etc. We'll format accordingly.

Now also need to ensure that footnotes about links remain in the same format: "*All links point to the public repository: `https://github.com/github/copilot-cli/issues/<number>`.*". Keep that exactly.

Now check the bullet list formatting. Use hyphens for bullet points.

Now the blockquote lines: `> **No new releases were published in the last 24 h.** The latest shipped version remains **1.0.121** (darwin‑arm64).` Should translate inside the blockquote. So we need to replace with Chinese text, but keep the blockquote marker `>`.

Thus we have:

> **过去 24 小时内未发布新版本。** 最新发布的版本仍为 **1.0.121**（darwin‑arm64）。

Now for the "Key PR Progress" blockquote:

> Only **one PR** was updated in the last 24 h. Future digest entries will resume coverage once additional PRs receive activity.

Translate to:

> 过去 24 小时内仅有 **一条 PR** 有更新。未来摘要在其他 PR 获得活动后将恢复覆盖。

Now the "Feature Request Trends" bullet points with bold and hyphens.

Now the "Developer Pain Points" numbered list.

Now final note: "*End of digest. All issue and PR links are live and can be reviewed in the public repository.*" -> "*摘要结束。所有议题和 PR 链接均已激活，可在公共仓库中查看。*"

Now we need to ensure that we haven't introduced any extra lines or missing spaces.

Now final translation:

Let's write the entire markdown.

Will be careful about punctuation.

Will use Chinese punctuation: full-width colon? Typically Chinese uses "：" after headings? In Chinese markdown, it's okay to keep English colon. But we can keep colon. We'll follow typical Chinese usage: we can keep colon after headings like "## 1. 今日要点". That's fine.

Now produce final translation.

Proceed.
</think>


**GitHub Copilot CLI 社区摘要 – 2026‑12‑06**  
*Source: github.com/github/copilot-cli*

---

## 1. 今日要点
- **认证回归问题占据主导** – macOS 上的 Entra 登录窗口忽略键盘输入和粘贴（#5611），以及 AHP 托管会话中持续的内存飙升/身份验证循环（#5672）正引起社区的高度关注。  
- **性能关键缺陷浮现** – CLI 现在在每次 `copilot --version` 调用时提取 328 MB 有效载荷（#5685），而当大型静态工具目录被附加时，自动压缩逻辑出现抖动（#5675）。  
- **MCP 与 OAuth 缺口** – 两个新议题请求自定义重定向路径和请求头转发用于 MCP OAuth 发现（#5676、#5674），表明远程 MCP 服务器在 API 网关后集成的需求日益增长。

> **过去 24 小时内未发布新版本。** 最新发布的版本仍为 **1.0.121**（darwin‑arm64）。

---

## 2. 发布情况
过去 24 小时内没有新版本发布。最新的稳定版仍然是 **1.0.121**（用于 darwin‑arm64 的自解压二进制文件）。

---

## 3. 热门议题（10 条值得关注）

| # | 议题 | 为何重要 | 社区反馈 |
|---|-------|----------------|--------------------|
| #5611 | **[OSX] Entra 登录窗口忽略键盘输入和粘贴** ([link](https://github.com/github/copilot-cli/issues/5611)) | 阻止用户在 macOS 上通过 Microsoft Entra 进行身份验证，从而阻止组织级别的登录。 | 10 条评论, 0 👍 |
| #5283 | **个人 Copilot Free 账户的远程环境托管被远程控制策略阻止** ([link](https://github.com/github/copilot-cli/issues/5283)) | 免费层级用户无法利用远程 CLI 托管，限制了远程访问功能的真实场景测试。 | 6 条评论, 11 👍 |
| #5666 | **恢复选项以显示完整、持久的推理输出** ([link](https://github.com/github/copilot-cli/issues/5666)) | 用户希望恢复旧的详细推理显示；新的 2 行滚动摘要被认为是对调试的退化。 | 3 条评论, 2 👍 |
| #5685 | **`copilot --version` 在解析命令行参数前向 `$HOME` 提取 328 MB** ([link](https://github.com/github/copilot-cli/issues/5685)) | 导致不必要的磁盘 I/O，降低任何只读调用（如 CI 脚本）的启动速度。 | 1 条评论, 0 👍 |
| #5676 | **允许自定义 MCP OAuth 重定向路径并支持动态客户端注册** ([link](https://github.com/github/copilot-cli/issues/5676)) | 实现与需要特定路径组件的 OAuth 服务器集成，扩展 MCP 服务器兼容性。 | 1 条评论, 0 👍 |
| #5674 | **MCP OAuth 发现忽略服务器配置的请求头** ([link](https://github.com/github/copilot-cli/issues/5674)) | 强制要求基于请求头认证的网关会破坏 MCP OAuth，阻止在 API 网关后使用远程 MCP。 | 1 条评论, 1 👍 |
| #5672 | **AHP 托管会话中的内存飙升和身份验证循环（仍在 1.0.120 中）** ([link](https://github.com/github/copilot-cli/issues/5672)) | 表明一个会导致 CLI 进程膨胀至 >800 MB 并大量写日志的严重资源泄漏。 | 1 条评论, 0 👍 |
| #5675 | **当静态上下文占据阈值主导时，自动压缩出现抖动** ([link](https://github.com/github/copilot-cli/issues/5675)) | 拥有大型工具目录的 SDK 嵌入者会看到持续的压缩循环，影响吞吐量。 | 1 条评论, 0 👍 |
| #5686 | **桌面应用 1.6.x：会话超时 “Timed out applying Sandbox configuration”** ([link](https://github.com/github/copilot-cli/issues/5686)) | 最新桌面捆绑包的用户约 50% 的新会话启动失败，暗示从 1.5.0 开始的回归。 | 0 条评论, 0 👍 |
| #5677 | **Azure BYOK：Chat Completions 为 GPT‑5.1/Sol 6.1 发送不支持的 `max_tokens`** ([link](https://github.com/github/copilot-cli/issues/5677)) | 破坏需要 `max_completion_tokens` 的 Azure 托管模型；迫使通过 Responses 有线 API 进行规避。 | 0 条评论, 0 👍 |

*所有链接均指向公共仓库：`https://github.com/github/copilot-cli/issues/<number>`.*

---

## 4. 关键 PR 进展

| PR | 标题 | 内容 | 状态 |
|----|-------|--------------|--------|
| #5684 | **fix(install)：在安装失败时保留现有二进制文件** ([link](https://github.com/github/copilot-cli/pull/5684)) | 防止失败的提取覆盖正在工作的 `copilot` 二进制文件。修复先将新二进制文件暂存到目标文件系统的临时目录，检查其完整性，仅在验证后才进行交换。 | Open (1 comment) |

> 过去 24 小时内仅有 **一条 PR** 有更新。未来摘要在其他 PR 获得活动后将恢复覆盖。

---

## 5. 功能需求趋势
从最新的议题和讨论中，社区正在推动以下方向：

- **增强推理用户体验** – 恢复到完整、持久的推理输出，而非 2 行滚动摘要。  
- **健壮的 MCP/OAuth 集成** – 支持自定义重定向路径、请求头转发以及动态客户端注册。  
- **身份验证可靠性** – 修复 macOS 上的 Entra 登录，消除 AHP 会话的内存飙升和身份验证循环。  
- **性能与启动效率** – 避免每次 `--version` 调用时的大量缓存提取，并改善大型工具目录的自动压缩行为。  
- **企业模型选择** – 在 VS Code、Desktop 和 CLI 之间更可预测地处理组织托管的默认模型。  
- **Windows 强化** – 在 PowerShell ConstrainedLanguage（WDAC/AppLocker）下保持正确行为，修复沙箱超时回归。  
- **会话管理** – 从 git worktree 恢复会话，并在 ACP 模式下支持 `--add-dir` 权限授予。  

---

## 6. 开发者痛点
最常被反馈的挫折包括：

1. **macOS 上 Entra 登录失效** – 阻止组织用户进行身份验证，成为日常工作流程的阻碍。  
2. **Copilot Free 的远程托管限制** – 限制个人账户对远程 CLI 功能的实验。  
3. **每次调用时大量磁盘缓存提取** – 为轻量命令增加约 1 秒延迟和 300+ MB I/O。  
4. **内存飙升与遥测循环** – 导致 CLI 进程膨胀至 >800 MB 并大量写日志，尤其在 AHP 会话中。  
5. **自动压缩抖动** – 拥有大型工具集的 SDK 嵌入者会经历持续的上下文压缩，削弱吞吐量。  
6. **桌面应用中会话启动超时** – 1.5→1.6 升级后约 50% 的新会话失败，暗示出现回归。  
7. **PowerShell ConstrainedLanguage 不兼容** – Windows 包装器在标准企业安全基线下强制报错。  
8. **MCP OAuth 发现缺少请求头转发** – 阻止在需要认证请求头的 API 网关后使用 MCP 服务器。  
9. **新版 Azure 模型的 `max_tokens` 参数错误** – 迫使用户切换有线 API 作为变通方案。  
10. **跨 worktree 的会话恢复不一致** – 在不同 git worktree 中启动的会话在重启后会丢失。  

---

*摘要结束。所有议题和 PR 链接均已激活，可在公共仓库中查看。*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content into natural, fluent Simplified Chinese
2. Keep all markdown structure intact (headings, tables, lists, etc.)
3. Keep URLs, issue/PR numbers, project names, code identifiers as-is
4. Use natural technical Chinese appropriate for a Chinese developer newsletter

Let me go through section by section:

**Header**: "OpenCode Community Digest — 2026-12-06" → "OpenCode 社区速递 — 2026-12-06"

**Section 1 - Today's Highlights**:
- "sees significant activity" → "今日动作频频"
- "experimental Code Mode REPL" → "实验性 Code Mode REPL"
- "opt-in feature" → "可选功能"
- "MCP stdio transport stability" → "MCP stdio 传输稳定性"
- "PowerShell encoding problems on Windows" → "Windows 上的 PowerShell 编码问题"
- "macOS executable UUID conflicts" → "macOS 可执行文件 UUID 冲突"
- "community continues to push for" → "社区持续呼吁"
- "most-requested feature" → "最受关注的特性"

**Section 2 - Releases**:
- Keep as-is, just translate "No new releases were published in the last 24 hours."

**Section 3 - Hot Issues**:
- Translate summaries and reactions naturally
- Keep all issue numbers, URLs, and emoji

**Section 4 - Key PR Progress**:
- Translate descriptions
- Keep PR numbers and URLs
- "Feature" → "新功能", "Fix" → "修复"

**Section 5 - Feature Request Trends**:
- Translate trend descriptions
- Keep the table structure

**Section 6 - Developer Pain Points**:


- Translate descriptions
- Keep the categories and structure

I'll now convert this to natural Simplified Chinese technical prose.
</think>


# OpenCode 社区速递 — 2026-12-06

---

## 1. 今日要闻

OpenCode 今日动作频频，实验性 Code Mode REPL 功能以可选形式落地，同时修复了多个关键问题：MCP stdio 传输稳定性、Windows 上的 PowerShell 编码问题，以及 macOS 可执行文件 UUID 冲突。社区对 VS Code 官方扩展的呼声依旧高涨，该需求目前已积累 168 个 👍，稳居功能请求榜首。

---

## 2. 版本发布

过去 24 小时内**无新版本发布**。

---

## 3. 热门 Issue

| # | Issue | 摘要 | 反馈 |
|---|-------|---------|----------|
| [#11176](https://github.com/anomalyco/opencode/issues/11176) | **官方 VS Code 扩展** | 呼吁将 OpenCode 作为原生 VS Code 扩展发布，实现与现有开发工作流的无缝集成。 | 🔥 44 条评论，168 👍 — 社区最强呼声 |
| [#64073](https://github.com/anomalyco/opencode/issues/64073) | **恢复前台子代理执行模式** | 提议恢复子代理的前台执行模式，带可视化进度指示器。 | 💬 40 条评论 — 代理可见性需求强烈 |
| [#33300](https://github.com/anomalyco/opencode/issues/33300) | **语音/语音输入支持** | 桌面端缺乏语音输入功能，用户必须手动输入所有提示词。 | 🗣️ 22 条评论，19 👍 — 无障碍需求日益增长 |
| [#52266](https://github.com/anomalyco/opencode/issues/52266) | **Windows 控制台窗口闪烁** | 每次派生控制台进程（尤其是 git.exe）都会因缺少 `CREATE_NO_WINDOW` 标志而产生可见的闪烁窗口。 | ⚠️ 21 条评论，8 👍 — 长期 Windows UX 问题 |
| [#59461](https://github.com/anomalyco/opencode/issues/59461) | **崩溃：缺少 SSE4.2** | Bun 运行时更新导致缺少 SSE4.2 指令的老旧 CPU 无法启动（错误码 134）。 | 🚨 13 条评论 — 重大变更，影响老硬件 |
| [#55214](https://github.com/anomalyco/opencode/issues/55214) | **应用关闭后代理仍继续运行** | 关闭应用不会终止正在运行的代理，它们会持续在后台运行数小时。 | ⚠️ 8 条评论，5 👍 — 安全与资源隐患 |
| [#56292](https://github.com/anomalyco/opencode/issues/56292) | **PowerShell U+FFFD 编码问题** | 非 ASCII 字符（包括带重音的拉丁字母）在 Windows 上显示为替代字符。 | 🔧 6 条评论，4 👍 — 国际化缺陷 |
| [#68514](https://github.com/anomalyco/opencode/issues/68514) | **MCP stdio 管道在调用中途被拆除** | 插件入口点在 MCP 调用期间被重写，导致进行中的工具调用因"连接已关闭"而丢失。 | 🐛 5 条评论 — 关键可靠性问题 |
| [#68565](https://github.com/anomalyco/opencode/issues/68565) | **审批弹窗在输入时抢焦** | 执行中途的审批会打断输入，导致意外的"始终允许"响应，存在安全风险。 | ⚠️ 4 条评论 — UX 与安全隐患 |
| [#65748](https://github.com/anomalyco/opencode/issues/65748) | **老旧 CPU 上的非法指令错误** | 与 #59461 类似，OpenCode 在 Intel Pentium P6300 等老旧 CPU 上因非法指令而崩溃。 | 🚨 4 条评论 — 硬件兼容性回退 |

---

## 4. 重要 PR 进展

| # | PR | 类型 | 摘要 |
|---|-----|------|---------|
| [#68600](https://github.com/anomalyco/opencode/pull/68600) | **实验性 Code Mode REPL** | ✨ 新功能 | 为 Code Mode 的 `execute` 工具添加可选的持久化 REPL，位于 `codemode_repl` 标志之后。 |
| [#68603](https://github.com/anomalyco/opencode/pull/68603) | **系统字体选择器** | ✨ 新功能 | 用可筛选的选择器替代自由文本字体输入，桌面端可列出已安装的系统字体。 |
| [#68599](https://github.com/anomalyco/opencode/pull/68599) | **发送未识别的原生选项** | 🐛 修复 | 确保 SDK 将未识别的 `native` 键原样发送，防止静默丢弃。 |
| [#68598](https://github.com/anomalyco/opencode/pull/68598) | **无标题会话标签国际化** | 🐛 修复 | 会话标签现在以应用配置的语言显示，而非硬编码字符串。 |
| [#68595](https://github.com/anomalyco/opencode/pull/68595) | **补丁 Add File 覆盖确认** | 🐛 修复 | 补丁工具现已在覆盖前预读现有文件内容，以显示准确的差异。 |
| [#68582](https://github.com/anomalyco/opencode/pull/68582) | **Dropbox MCP 查询修复** | 🐛 修复 | 从远程 MCP URL 中移除 `?codemode=false` 查询参数，避免破坏 Dropbox 服务器端认证流程。 |
| [#68519](https://github.com/anomalyco/opencode/pull/68519) | **MCP 插件卸载修复** | 🐛 修复 | 在插件重载时尊重 `watcher.ignore` 并等待进行中的 MCP 调用完成，修复了 #68514。 |
| [#67984](https://github.com/anomalyco/opencode/pull/67984) | **解析 ~/ 和 :line 后缀** | 🐛 修复 | iOS 文件路径解析现可正确处理波浪号展开和行号后缀。 |
| [#66546](https://github.com/anomalyco/opencode/pull/66546) | **macOS LC_UUID 修复** | 🐛 修复 | 为 OpenCode 的 macOS 可执行文件分配独立的 LC_UUID，以实现正确的本地网络隐私追踪。 |
| [#68593](https://github.com/anomalyco/opencode/pull/68593) | **上下文下拉菜单与空面板** | ✨ 新功能 | 用简洁的四卡片布局重新设计空侧边栏，并改善上下文下拉菜单样式。 |

---

## 5. 功能需求趋势

分析 Open Issue 可归纳出以下主要功能方向：

| 趋势 | 证据 | 优先级 |
|-------|----------|----------|
| **IDE 集成** | VS Code 扩展 (#11176) 获 168 👍 | 🔴 关键 |
| **语音/语音输入** | 桌面端语音输入需求 (#33300) | 🟠 高 |
| **代理可见性与控制** | 前台执行 (#64073)、代理终止 (#55214) | 🟠 高 |
| **跨平台体验打磨** | Windows 控制台闪烁 (#52266)、编码 (#56292)、崩溃修复 (#59461, #65748) | 🟠 高 |
| **UI/UX 增强** | 字体选择器 (#68603)、审批弹窗改进 (#55486, #68565)、置顶会话排序 (#68065) | 🟡 中 |
| **图片标注** | 发送前编辑粘贴的图片 (#65005) | 🟡 中 |
| **撤销/检查点改进** | 无 Git 项目的处理方式 (#65752) | 🟡 中 |

---

## 6. 开发者痛点

### 🔴 关键问题
- **运行时兼容性**：Bun 运行时要求 SSE4.2，导致 OpenCode 在老旧 CPU（Intel Sandy Bridge 之前、ARM 老旧型号）上无法运行
- **代理隔离性**：应用关闭后代理继续执行——存在安全与资源管理风险

### 🟠 高频困扰
- **Windows Shell 体验**：控制台窗口闪烁、PowerShell 编码损坏，影响国际用户
- **MCP 可靠性**：插件热重载时会拆除进行中的 MCP 调用，导致静默失败
- **冷启动失败**：插件目录在 TUI 冷启动时报 `EISDIR`，但热重载后正常
- **服务网络**：HTTP 代理环境下 `0.0.0.0` 主机名无法访问，阻滞远程访问配置

### 🟡 UX 烦扰
- **审批抢焦**：执行中途的命令审批打断输入，有误选安全决策的风险
- **遗留数据库膨胀**：V2 之前版本的会话数据在删除后遗留在数据库中，从未回收
- **文件操作语义不清**：对现有文件的"Add File"操作含糊显示为新增而非修改

---

*生成时间：2026-12-06 | 数据来源：github.com/anomalyco/opencode*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Output ONLY the translation - no preamble, no explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates, code spans, etc. verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers as-is
5. Use natural technical Chinese register

Let me translate this carefully, maintaining the structure and using appropriate technical Chinese terminology.

Key terms to translate:
- Pi Community Digest → Pi 社区日报/周报 (it's a daily digest based on the date)
- Technical report → 技术报告
- Hot Issues → 热门 issue
- Feature Request Trends → 功能需求趋势
- Developer Pain Points → 开发者痛点
- Why It Matters → 为什么重要/价值所在
- Summary → 概要/总结
- Status → 状态
- Title → 标题

Let me go through and translate section by section.

Title and date:
"# Pi Community Digest — 2026-12-06"
→ "# Pi 社区日报 — 2026-12-06"

Subtitle/intro:
"Today's Highlights"
→ "今日要闻"

"The Pi community closed 22 issues and 3 pull requests today..."
→ "Pi 社区今日关闭了 22 个 issue 和 3 个 pull request，活跃领域涵盖 TUI 改进、新的 AI 提供商集成以及扩展 API 增强。"

"Releases: No new releases in the last 24 hours."
→ "**发版**：过去 24 小时内无新版本发布。"

Hot Issues table headers:
| # | Title | Status | Why It Matters | 👍 |
→ | # | 标题 | 状态 | 为什么重要 | 👍 |

Feature Request Trends section:
"**1. Provider Ecosystem Expansion**"


→ "**1. 提供商生态扩展**"

I'll continue translating the technical content, focusing on maintaining the precise technical terminology and structure while ensuring natural Chinese readability.

"**3. TUI/Editor Enhancements**"
→ "**3. TUI/编辑器增强**"

"**4. Session & Tool Call Control**"
→ "**4. 会话与工具调用控制**"

"**5. MCP Protocol Compliance**"
→ "**5. MCP 协议合规性**"

"**6. Error Handling & Retry**"
→ "**6. 错误处理与重试**"

The translation captures the nuanced technical domains, mapping each section to its equivalent Chinese technical terminology while preserving the original structure and intent.
</think>


# Pi 社区日报 — 2026-12-06

## 今日要闻

Pi 社区今日关闭了 22 个 issue 和 3 个 pull request，活跃领域涵盖 TUI 改进、新增 AI 提供商集成以及扩展 API 增强。今日最重要进展是新增 **SubQ**（Savant，4M 上下文）作为内置提供商，以及开发者期待已久的编辑器 **ghost-text 建议**功能上线。性能和可用性修复——包括 PowerShell 5.1 stdout 刷新和阿拉伯语 RTL 渲染——同样值得关注。

**发版**：过去 24 小时内无新版本发布。

---

## 热门 Issue

| # | 标题 | 状态 | 为什么重要 | 👍 |
|---|-------|--------|----------------|---|
| [#4609](https://github.com/earendil-works/pi/issues/4609) | Rewrite pi in Rust | CLOSED | 长期架构讨论；社区共识是最终将核心系统迁移至 Rust 以提升性能和可移植性 | 13 |
| [#10416](https://github.com/earendil-works/pi/issues/10416) | Support Stateless MCP (2026-07-28) | OPEN | 对 MCP 2026-07-28 合规至关重要；需同时支持 stdio 和 Streamable HTTP 双协议时代 | 9 |
| [#12860](https://github.com/earendil-works/pi/issues/12860) | Add SubQ as a provider (Savant, 4M context) | CLOSED | 将 4M token 上下文窗口引入 Pi；由报告者自行实现 | 0 |
| [#12807](https://github.com/earendil-works/pi/issues/12807) | Each registerProvider call triggers full model-runtime refresh | OPEN | 性能问题；每次提供商注册都会不必要地同步刷新整个模型运行时 | 0 |
| [#11579](https://github.com/earendil-works/pi/issues/11579) | Add Arabic RTL rendering to TUI | CLOSED | 启用阿拉伯语/波斯语双向文本支持；由 `terminal.rtl.enabled` 配置开关控制 | 1 |
| [#12769](https://github.com/earendil-works/pi/issues/12769) | Migrate Google AI Studio provider to Interactions API | CLOSED | 修复了 Gemini 4 隐式缓存丢失问题；提升成本效率 | 0 |
| [#12850](https://github.com/earendil-works/pi/issues/12850) | pi-messages: support maxRetries, maxRetryDelayMs, and timeoutMs | CLOSED | 将现有 StreamOptions 透传至 API 层；增强弹性配置能力 | 0 |
| [#12671](https://github.com/earendil-works/pi/issues/12671) | Expose "scroll to entry" to extensions | CLOSED | 支持转录书签和消息导航扩展 | 0 |
| [#12856](https://github.com/earendil-works/pi/issues/12856) | subagent --model forwarding breaks child sessions | CLOSED | PR #12859 中修复；代码中的提供商注册导致级联失败 | 0 |
| [#12756](https://github.com/earendil-works/pi/issues/12756) | /mcp shows OAuth "Sign in" hints for auth.provider servers | OPEN | 对 Radius 等提供商的 UI 提示存在误导；需对齐 CLI 行为 | 0 |

---

## 关键 PR 进展

| # | 标题 | 状态 | 概要 |
|---|-------|--------|---------|
| [#12859](https://github.com/earendil-works/pi/pull/12859) | fix(subagent): gate --model forwarding on child-resolvable providers | CLOSED | 仅在子进程可解析时转发提供商；修复了级联 subagent 失败问题 |
| [#12858](https://github.com/earendil-works/pi/pull/12858) | feat(tui): inline ghost-text suggestions for the editor | CLOSED | 呼声最高的特性（#2164、#2223、#2278、#2355）；最小化参考实现 |
| [#12857](https://github.com/earendil-works/pi/pull/12857) | fix(coding-agent): flush Select-Object stdout on Windows PowerShell 5.1 | CLOSED | 修复 `PSCustomObject` 序列化问题；确保正确的退出码处理 |
| [#12848](https://github.com/earendil-works/pi/pull/12848) | fix(ai): avoid duplicate reasoning aliases on replay | OPEN | 将 replay 归一化泛化至所有 OpenAI Completions 后端；新增回归测试 |
| [#12845](https://github.com/earendil-works/pi/pull/12845) | fix(tui): hoist punctuation regex out of findWordBackward | OPEN | 性能优化；在模块作用域编译一次正则，而非每次按键时重复编译 |

---

## 功能需求趋势

**1. 提供商生态扩展**
- SubQ（4M 上下文）、Google AI Studio Interactions API 迁移、Bedrock Ergo-1.0 reasoning effort 支持

**2. 扩展 API 表面**
- 从 `@earendil-works/pi-coding-agent` 导出语言无关的辅助函数
- scroll-to-entry API 支持转录书签
- 选择文本转换钩子，支持缩进操作
- 失败消息上带重试元数据的类型化 `providerError`

**3. TUI/编辑器增强**
- 阿拉伯语 RTL 渲染（双向文本）
- 编辑器内联 ghost-text 建议
- 行内代码/围栏代码块中 URL 的 OSC 8 超链接
- 单词回溯中标点符号正则的性能优化

**4. 会话与工具调用控制**
- 临时内存会话（`/new-temp`）
- 长时间工具调用期间分发排队的 steering 消息
- `/compact` 应等待空闲而非中止
- 叠加层式 agent dir 的 resume hint 处理改进

**5. MCP 协议合规性**
- 无状态 MCP 2026-07-28 支持（stdio + Streamable HTTP 双协议时代）
- `auth.provider` 服务器的 OAuth 提示对齐

**6. 错误处理与重试**
- openai-completions 中保留 SSE 错误码
- pi-messages 的 `maxRetries`、`maxRetryDelayMs`、`timeoutMs` 透传
- 优雅信号关闭时的退出码处理

---

## 开发者痛点

| 痛点 | 出现频率 | 影响程度 |
|------------|-----------|--------|
| **提供商注册触发完整模型运行时刷新** | 高 | 频繁注册时性能下降 |
| **`triggerTurn: false` 的自定义消息从不触发扩展钩子** | 中 | 破坏基于扩展的转录操作 |
| **会话 resume hint 使用临时叠加层路径** | 中 | 会话退出后 resume 命令失败 |
| **通过 `/compact` 中断工具调用时直接 abort 而非排队** | 中 | 丢失进行中的工作 |
| **Windows PowerShell 5.1 下 Select-Object 的 stdout 缓冲问题** | 中 | 退出码不正确，测试失败 |
| **分支摘要丢失嵌套 Code Mode 调用的文件路径** | 低-中 | 分支返回时审计追踪不完整 |
| **阿拉伯语 RTL 文本在 Windows Terminal 中反向渲染** | 低 | RTL 语言用户界面损坏 |
| **SSE 503 错误在 openai-completions 中绕过重试逻辑** | 低 | 瞬时错误导致轮次过早终止 |

---

*日报数据来源：github.com/earendil-works/pi — 2026-12-06*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the entire technical digest from English to Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code references, numbers, dates verbatim
4. Use natural technical Chinese register
5. Keep project names, repository slugs, usernames, version tags, file paths in original form

Let me translate this carefully section by section.

Title: "Qwen Code Community Digest — 2026-12-06"

Section 1: Today's Highlights
- Translate the summary paragraphs
- Keep technical terms like "E2E", "CI", "PRs", "Managed Agent gate" etc.
- "Main CI failed" → 主 CI 失败
- "E2E and Managed Agent gate failures" → E2E 测试和托管 Agent 门控失败
- "400+ comments" → 400+ 条评论
- "PR #19270 closed today" → PR #19270 今天已合并
- "per-platform packages" → 按平台分离的包
- "universal install overhead" → 通用安装开销
- "Security and session management" → 安全性和会话管理
- "transcript hardening" → 转录文件加固
- "permission boundaries" → 权限边界
- "multi-agent coordination" → 多 Agent 协调

Section 2: Releases
- "No new releases in the last 24 hours" → 过去 24 小时内无新版本发布
- "The project is actively developing on main" → 项目正在 main 分支上积极开发
- "merge readiness" → 合并就绪状态

Section 3: Hot Issues table
I need to translate the issue summaries and comments. Key terms:


- "Main CI failed" → 主 CI 失败
- "E2E Tests" → E2E 测试
- "Managed Agent gate" → 托管 Agent 门控
- "no test identified" → 未定位到具体测试
- "Feature request" → 功能请求
- "Bug" → 缺陷/Bug
- "Why It Matters" → 为什么重要
- "Summary" → 概述
- "Provisional CI failure" → 临时 CI 失败
- "push run" → push 触发的工作流
- "flakiness" → 不稳定性
- "Merge readiness" → 合并就绪状态
- "Sustained E2E flakiness" → 持续的 E2E 不稳定性
- "Managed Agent gate failure" → 托管 Agent 门控失败
- "test configurations" → 测试配置组合
- "MySQL 8.4/Java 21 combinations" → MySQL 8.4/Java 21 组合
- "systemic instability" → 系统性不稳定
- "fault-injection test suite" → 故障注入测试套件
- "hosted fault-injection test suite" → 托管故障注入测试套件
- "active CI triage" → 积极的 CI 分类处理
- "broader impact" → 更广泛的影响
- "Widen Action parking" → 扩大 Action 驻留范围
- "stateless Harness Phase 4" → 无状态的 Harness Phase 4
- "cold-recovery waits" → 冷恢复等待
- "resource utilization" → 资源利用率
- "parked Sessions" → 驻留的 Session
- "tool approval" → 工具审批
- "Stop losing settled Hosted Turns" → 停止丢失已确认的 Hosted Turn
- "shrink dispatch backlog" → 缩减调度积压
- "resident-session dispatch backlog" → 常驻 Session 调度积压
- "Turns settling as ACCEPTED" → Turn 状态变为 ACCEPTED
- "130-second P95 latency spike" → P95 延迟激增至 130 秒
- "Performance investigation" → 性能调查
- "PermissionManager re-parses heredoc" → PermissionManager 重复解析 heredoc
- "WASM" → 保持不变
- "100% single-core CPU" → 单核 CPU 100%
- "real-world shell usage" → 实际 shell 使用场景
- "ACP child process" → ACP 子进程
- "v0.29.1" → 保持版本号
- "WASM parsing inefficiency" → WASM 解析效率问题
- "run_shell_command" → 保持函数名
- "heredocs" → 保持英文
- "Lint & Static follow-ups" → Lint 和静态检查后续跟进
- "Prettier/oxfmt" → 保持工具名
- "shellcheck" → 保持工具名
- "incremental test support" → 增量测试支持
- "Oxlint dual-track" → Oxlint 双轨
- "ESLint concurrency" → ESLint 并发
- "developer tooling quality" → 开发者工具质量
- "CI throughput" → CI 吞吐量
- "Support web_search / web_fetch in sandbox" → 在沙箱中支持 web_search/web_fetch
- "tools.executionSandbox" → 保持配置项
- "bwrap/Landlock" → 保持技术名称
- "tool confinement layer" → 工具隔离层
- "security-enforced sandbox" → 安全强制沙箱
- "Harden sub-agent transcript files" → 加固子 Agent 转录文件
- "owner-only permissions" → 仅所有者权限
- "credential-exposure hardening" → 凭证暴露加固
- "sub-agent transcript paths" → 子 Agent 转录文件路径
- "umask-derived permissive modes" → umask 衍生的宽松权限模式
- "Concurrent takeover loads" → 并发接管负载
- "409 error" → 409 错误
- "Harness restart" → Harness 重启
- "session message relay" → Session 消息转发
- "HarnessCoordinator" → 保持组件名
- "parked Session" → 驻留的 Session
- "Multi-agent session management bug" → 多 Agent 会话管理缺陷
- "409 responses" → 409 响应
- "parked Turns" → 驻留的 Turn
- "backoff step" → 退避步骤
- "recovery latency" → 恢复延迟

Section 4: Key PR Progress
Translating the PR summaries and statuses. Need to maintain technical accuracy while converting to Chinese. Key PRs include the Harness reply deadline optimization starting at delivery time instead of queue time to reduce wait inflation, and the release packaging work that splits vendored binaries into per-platform optional dependencies.

The other PRs focus on exposing context window and token budget information to the model for self-aware resource management, adding an optional Bubblewrap sandbox backend for verified command execution on Linux systems, and separating validation logic for authoritative PR binding fields versus daemon-derived snapshot fields to align behavior across different interfaces.

Additional work includes standardizing how output limit exhaustion is communicated when a tool call is interrupted mid-stream, enabling external workspace sessions to delegate to named experts with preserved model and tool grants, replacing flat image token estimates with resolution-based calculations, applying untrusted content framing to shell output similar to existing tool handling, and implementing error recovery for agent-to-agent task communication when transcript reading encounters issues.

The closed items track improvements to managed agent performance by shifting when reply deadlines begin, while open items represent new features or fixes addressing sandbox capabilities, context awareness, developer tooling, multi-agent reliability, and session management across various sub-systems.

For the feature request trends, I'm organizing the key focus areas: managed agent scalability and reliability show up across several linked issues covering hosted harness performance, action parking, and expert delegation under load; session and sub-session lifecycle hardening appears in unattached sub-session bugs and transcript error scenarios; sandbox and security work includes sandbox tool expansion, file permissions hardening, untrusted output framing, and daemon MCP server options; developer tooling improvements span memory display, linting, shell integration, and UI refinements; context and resource awareness involves context budget visibility, image token estimation, cache miss telemetry, and compaction digest improvements; and Windows platform parity issues affect output handling on Windows alongside macOS image handling problems.

For the developer pain points section, I'm identifying the core friction areas: CI reliability issues with E2E and managed agent gates generating hundreds of comments with unresolved problems; sub-session lifecycle bugs where unattached sessions leak resources or hang on approval; shell heredoc parsing overhead where large heredocs cause ACP child processes to freeze; managed agent deployment gaps spanning endpoint configuration, MCP dependency surfacing, and skill asset references; Windows stdout/stderr loss during external command monitoring; prompt cache observability gaps where developers can't see why cached input token counts drop; and multi-agent coordination challenges with concurrent session takeover conflicts and transient transcript errors that permanently fail A2A tasks.

Now I'm preparing to write the complete translation as a single continuous document without any preamble or explanation.
</think>


# Qwen Code 社区日报 — 2026-12-06

---

## 1. 今日要闻

Qwen Code 项目正在应对持续存在的 CI 不稳定性问题——两个高评论量 issue（#18342 和 #18258）合计超过 400 条评论，维护者们在 E2E 测试和托管 Agent 门控失败的问题上持续攻关。与此同时，功能开发也在积极推进中：PR #19270 于今日合并，对托管 Agent 的 Harness 回复截止时间计时进行了性能优化；另一项重要改动（PR #19268）将把原生二进制文件拆分为按平台可选的独立包，以降低通用安装包的体积。安全性和会话管理仍是路线图的核心主题，多个 PR 涉及转录文件加固、权限边界和多 Agent 协调。

---

## 2. 版本发布

**过去 24 小时内无新版本发布。** 项目正在 `main` 分支上积极开发，多个高影响力 PR 接近合并就绪状态。

---

## 3. 热门 Issue

| # | Issue | 概述 | 为什么重要 | 评论数 |
|---|-------|---------|----------------|----------|
| #18342 | [主 CI 失败：E2E 测试 — 未定位到具体测试](https://github.com/QwenLM/qwen-code/issues/18342) | 报告准备期间标记的临时 CI 失败；后续的 push 触发可能已自行恢复。 | 持续的 E2E 不稳定性会阻塞所有贡献者的合并流程。 | 234 |
| #18258 | [主 CI 失败：托管 Agent 门控 — HostedMonitorRunFaultGatesIT](https://github.com/QwenLM/qwen-code/issues/18258) | 托管 Agent 门控在 29+ 个测试配置组合（包括 MySQL 8.4/Java 21 组合）中失败。 | 表明托管故障注入测试套件存在系统性不稳定，影响核心 Agent 工作流。 | 170 |
| #18288 | [主 CI 失败：托管 Agent 门控 — 未定位到具体测试](https://github.com/QwenLM/qwen-code/issues/18288) | 第二次托管 Agent 门控失败，修复上线后已关闭。 | 体现了积极的 CI 分类处理；对应的 #18258 影响面更广，仍处于开放状态。 | 47 |
| #18149 | [将 Action 驻留范围扩大到首次递增之外](https://github.com/QwenLM/qwen-code/issues/18149) | 提议将无状态的 Harness Phase 4 Action 驻留扩展至初始冷恢复等待之外。 | 延续 Phase 4 功能上线后的工作；解锁此功能可提升等待工具审批或用户输入的驻留 Session 资源利用率。 | 12 |
| #19232 | [停止丢失已确认的 Hosted Turn 并缩减调度积压](https://github.com/QwenLM/qwen-code/issues/19232) | 性能调查，跟踪常驻 Session 调度积压和在 Java 中 Turn 状态变为 `ACCEPTED` 的修复。 | 解决负载下 P95 延迟激增至 130 秒的问题；与 Harness Phase 4 改进相关。 | 8 |
| #18857 | **[缺陷：PermissionManager 在 WASM 中重复解析 heredoc 数百次](https://github.com/QwenLM/qwen-code/issues/18857)** *(已关闭)* | 大型 heredoc 命令（18 KB 脚本）在 v0.29.1 中导致 ACP 子进程单核 CPU 跑满数分钟。 | 影响实际 shell 使用场景；修复针对 WASM 解析效率问题，可能影响任何在 `run_shell_command` 中使用 heredoc 的开发者。 | 7 |
| #19159 | [来自 #18991 的 Lint 和静态检查后续跟进](https://github.com/QwenLM/qwen-code/issues/19159) | 暂缓的卫生清理项，包括辅助测试、Prettier/oxfmt、shellcheck 和增量测试支持。 | 完成 Oxlint 双轨 + ESLint 并发工作；提升开发者工具质量和 CI 吞吐量。 | 6 |
| #19255 | [在沙箱运行时中支持 web_search / web_fetch](https://github.com/QwenLM/qwen-code/issues/19255) | 请求将网络搜索工具移植到 `tools.executionSandbox`（bwrap/Landlock）工具隔离层。 | 扩展安全强制沙箱的能力；目前这些工具被排除在外，限制了安全执行环境的应用场景。 | 4 |
| #18874 | [加固子 Agent 转录文件权限至仅所有者可读](https://github.com/QwenLM/qwen-code/issues/18874) | 跟随 PR #18219，将凭证暴露加固扩展到子 Agent 转录文件路径。 | 关闭子 Agent 转录文件可能继承 umask 宽松权限模式的安全漏洞。 | 4 |
| #14070 | [并发接管负载导致其中一个收到 409 错误](https://github.com/QwenLM/qwen-code/issues/14070) | Harness 重启后，Session 消息转发和 HarnessCoordinator 同时尝试接管同一驻留 Session，产生冲突。 | 多 Agent 会话管理缺陷；409 响应使驻留 Turn 损失完整退避步数，降低恢复延迟。 | 4 |

---

## 4. 重点 PR 进展

| # | PR | 概述 | 状态 |
|---|-----|---------|--------|
| #19270 | **[perf(managed-agent)：将 Harness 回复截止时间起点改为送达时刻](https://github.com/QwenLM/qwen-code/pull/19270)** | 实现 #19232 的 A1 项——将回复截止时间从入队时刻改为送达时刻，减少排队等待时间虚高。 | **已合并** |
| #19268 | **[feat(release)：将 vendored 原生二进制文件拆分为按平台可选的包](https://github.com/QwenLM/qwen-code/pull/19268)** | 将 `ripgrep`、`session-scan` 和 `landlock-run` 从通用 npm 包中拆出，改为五个按平台可选的依赖项（`@qwen-code/native-linux-x64` 等）。 | 开放 |
| #17320 | [feat(core)：为模型提供只读的 get_context_remaining 工具](https://github.com/QwenLM/qwen-code/pull/17320) | 向模型暴露上下文窗口、token 估算值、剩余配额和自动压缩触发级别，用于自我感知的资源管理。 | 开放 |
| #18858 | [feat(verify-pr)：添加主机编排的 bwrap 后端](https://github.com/QwenLM/qwen-code/pull/18858) | 为 Linux 上的 `trusted-shared-kernel` `/verify-pr` 轮次添加可选的 Bubblewrap 沙箱后端，与现有容器后端并行。 | 开放 |
| #19197 | [fix(core,web-shell)：在格式错误的快照上保留 PR 绑定](https://github.com/QwenLM/qwen-code/pull/19197) | 将权威 PR 绑定字段的验证与守护进程派生快照字段的验证分离；在 CLI、Web Shell 和绑定 PR 对话框中对齐 `/pr` 命令行为。 | 开放 |
| #18167 | [feat(core)：将截断输出配额携带至子 Agent/ACP 拒绝响应中](https://github.com/QwenLM/qwen-code/pull/18167) | 当输出限制在工具调用中途触发时，拒绝响应现在在所有 harness 界面上一致地报告已消耗的配额。 | 开放 |
| #19249 | [feat(managed-agent)：委托给固定的 Workspace 专家](https://github.com/QwenLM/qwen-code/pull/19249) | 允许外部 Workspace Session 委托给命名专家（携带保存的模型/MCP 工具授权）；通过原始启动 Turn 转发结果。 | 开放 |
| #17321 | [feat(core)：根据分辨率推导图像 token 估算值](https://github.com/QwenLM/qwen-code/pull/17321) | 用基于分辨率的估算替换图像的固定 1600 token 常量，通过头文件内嵌的 PNG/GIF/JPEG/WebP 解析器实现。 | 开放 |
| #17325 | [feat(core)：将 shell 命令输出框架为不受信任的外部内容](https://github.com/QwenLM/qwen-code/pull/17325) | 遵循 `web-search`/`gitUtils` 惯例，为 shell 命令输出添加不受信任内容框架块。 | 开放 |
| #19224 | [fix(agents)：在转录读取错误后保持 A2A 任务可恢复](https://github.com/QwenLM/qwen-code/pull/19224) | 文件系统故障时返回可重试的 `-32012` 错误；任务结果在读取成功前不保存，支持后续补完。 | 开放 |

---

## 5. 热门讨论

*（数据集中未提供讨论数据。本节略去。）*

---

## 6. 功能请求趋势

以下主题在 issue 追踪器中持续涌现：

| 趋势 | 证据 | 优先级 |
|-------|----------|----------|
| **托管 Agent 可扩展性与可靠性** | 多个 issue（#19232、#19230、#18149、#19249）针对负载下 Hosted Harness 性能、Action 驻留和专家委托。 | P1–P2 |
| **会话与子会话生命周期加固** | 多个缺陷针对未附加子会话行为（#19252、#19253、#19254）、并发接管竞态条件（#14070）和转录错误恢复（#13738、#19224）。 | P2 |
| **沙箱与安全加固** | 扩展沙箱工具允许列表（#19255）、加固文件权限（#18874）、框架不受信任输出（#17325、#19269）和守护进程 MCP 服务器信任选项（#19164）的请求。 | P2 |
| **开发者工具 ergonomics** | `/memory show` 改进（#16943）、Lint 和静态检查后续跟进（#19159）、Web Shell 关注信号（#19065）、复制菜单行为（#17276、#17089）。 | P2–P3 |
| **上下文与资源感知** | 上下文配额可见性（#17320）、图像 token 估算（#17321）、缓存未命中遥测（#19129）和压缩摘要改进（#17322）工具。 | P2–P3 |
| **Windows 平台 parity** | Monitor 在 Windows 上静默丢失 stdout/stderr 的报告（#19266）和 macOS 图像处理问题（#17870）。 | P2–P3 |

---

## 7. 开发者痛点

社区在以下方面反馈了阻力：

1. **CI 不稳定性与门控可靠性问题。** E2E 测试和托管 Agent 门控失败已产生数百条评论，维护者尚无快速解决方案。贡献者被阻塞在合并流程之外。

2. **子会话生命周期缺陷。** 三个相关 issue（#19252、#19253、#19254）表明未附加子会话会泄漏资源或在交互式审批时挂起——影响 SDK、Web Shell 和 fire-and-forget 使用场景。

3. **Shell heredoc 解析开销。** Bug #18857 表明 `run_shell_command` 中的大型 heredoc 由于 WASM 重复解析可能导致 ACP 子进程 CPU 单核跑满数分钟。

4. **托管 Agent 部署缺口。** 追踪器 #17424 记录了实际采用中的摩擦：缺少端点配置交接（#19175）、MCP 依赖项暴露不完整（#17323）和技能资产引用容器缺口（#17467）。

5. **Windows stdout/stderr 丢失。** 通过 `monitor` 在 Windows 上启动的外部命令静默无输出（#19266），使调试困难。

6. **Prompt 缓存可观测性不足。** 开发者缺乏对缓存输入 token 数量下降原因的可视性；请求添加遥测检测器（#19129）来诊断生产环境中的缓存未命中。

7. **多 Agent 协调问题。** 并发 Session 接管冲突（#14070）和瞬态转录读取错误导致 A2A 任务永久失败（#13738）表明多 Agent 架构需要更强的幂等性和恢复语义。

---

*日报结束。所有 GitHub 链接均指向 `github.com/QwenLM/qwen-code`。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*