# AI CLI 工具社区动态日报 2026-12-27

> 生成时间: 2026-12-27 01:51 UTC | 覆盖工具: 7 个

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

1. Translate all the English text to Simplified Chinese
2. Keep all Markdown structure exactly as-is (headings, tables, lists, blockquotes, etc.)
3. Preserve URLs, links, code, numbers, dates, project names, repository slugs, usernames, version tags, file paths, API/config identifiers
4. Keep issue/PR references like #12345 as-is
5. Use natural technical Chinese register - like a Chinese developer newsletter
6. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me translate section by section carefully.

Key terms to handle consistently:
- "CLI tools" - CLI工具
- "ecosystem" - 生态
- "cross-tool comparison" - 跨工具对比
- "release cadence" - 发布节奏
- "SDK maturity" - SDK成熟度
- "multi-agent orchestration" - 多智能体编排
- "context efficiency" - 上下文效率
- "memory management" - 内存管理
- "session sync" - 会话同步
- "local model support" - 本地模型支持
- "Windows platform parity" - Windows平台一致性
- "cost & quota visibility" - 成本与配额可见性
- "plugin/extension extensibility" - 插件/扩展性
- "Community sentiment" - 社区情绪/反馈
- "Momentum" - 发展势头
- "Trend signals" - 趋势信号
- "Risk signals" - 风险信号

Let me translate the full report now.
</think>


# AI CLI 工具生态 — 跨工具对比报告

## 2026-12-27

---

## 1. 生态概览

AI CLI 工具生态持续分化，各路工具在开发者工作流中抢占差异化定位。当前的生态格局由三大力量主导：**平台一致性缺口**（Windows 和 Linux TUI 问题几乎困扰着每一款工具）、**多智能体编排需求**（Codex、Gemini CLI、Qwen Code 和 OpenCode 均有所涉及）以及 **SDK 成熟度竞赛**（OpenAI 单日合并 17 个 PR、Qwen 的内核重写、OpenCode 的 TypeScript 到 Rust 迁移，均表明 SDK 可靠性正在成为核心战场）。与此同时，**免费层可靠性**已成为整个生态的共同关切——OpenAI Codex 和 OpenCode 均面临社区对配额不可预测性的强烈不满，这种不满正在侵蚀开发者信任。发布频繁的工具（Qwen Code 今日 4 个版本、OpenAI Codex 合并 17 个 PR）往往也是社区摩擦最大的，这说明快速迭代伴随着集成风险。

---

## 2. 活跃度对比

| 工具 | 发布（24h） | Issue（开放/总数） | 合并 PR（24h） | Discussions 活跃度 | 社区渠道模式 |
|---|---|---|---|---|---|
| **Claude Code** | 0 | 50 总计 | 0 | *数据未采集* | Issues + Discussions，但今日摘要未收录 Discussions |
| **OpenAI Codex** | 2 个 alpha 版 | 50 总计 | **17** | 活跃（Ideas、Q&A、Show & Tell） | 完整双渠道 |
| **Gemini CLI** | 0 | 50 总计 | **16** | *数据未采集* | Issues + Discussions，但今日摘要未收录 Discussions |
| **GitHub Copilot CLI** | 0 | 10 / 13 总计 | 0 | *数据未采集* | Issues 为主；Discussions 使用率极低 |
| **OpenCode** | **1** | 50 总计 | **11** | 活跃（Ideas、Q&A、Show & Tell） | 完整双渠道 |
| **Pi** | 0 | 50 总计 | **3** | 1 条讨论 | Issues + Discussions |
| **Qwen Code** | **4** | 50 总计 | **10** | *数据未采集* | Issues 为主；Discussions 使用率极低 |

**关键发现：**

- **Qwen Code** 和 **OpenCode** 今日发布节奏领先，显示出向稳定性里程碑冲刺的积极态势。
- **OpenAI Codex** 在 PR 吞吐量上遥遥领先——24 小时内合并 17 个 PR，全部来自自动化工具，代表着一种大多数竞品难以复制的结构化工程节奏。
- **GitHub Copilot CLI** 和 **Qwen Code** 的 Discussions 活跃度极低，主要依赖 Issues 进行社区沟通。这使得 Issue 追踪器成为这两款工具**唯一**的社区信号源，在关键缺陷被高量反馈淹没时可能造成信息瓶颈。
- **Claude Code**、**Gemini CLI** 和 **GitHub Copilot CLI** 过去 24 小时内无发布或 PR 活动，说明这些团队可能采用更长的发布周期，或处于周末低活跃期。

---

## 3. 共同的功能方向

以下能力在多个工具社区中同时出现需求或正在积极开发，表明行业对开发者需求的认知趋于一致：

### 跨工具功能图谱

| 功能方向 | 涉及工具 | 具体需求 |
|---|---|---|
| **多智能体协调与编排** | Codex、Gemini CLI、OpenCode、Qwen Code、Pi | 跨会话通信（Codex #69040）、子智能体并行启动（Qwen Code #14410、Gemini CLI #21968）、共享工作区智能体（OpenCode #52297）、独立个人空间（Pi #13725） |
| **多设备 / 跨平台会话同步** | Claude Code、Codex、Copilot CLI、Qwen Code | 侧边栏分组同步（Claude Code #112743）、跨客户端会话锁定（Codex #44449）、WSL 会话持久化（Copilot CLI #5854）、ACP 子会话初始化（Qwen Code #22610） |
| **本地模型与 BYOK 支持** | OpenCode、Gemini CLI、Pi | llmman 内置 provider（OpenCode #75350）、零依赖 OS 沙箱（Gemini CLI #19873）、本地模型搜索/拉取工作流（三者均有） |
| **Windows 平台一致性** | Claude Code、Gemini CLI、Copilot CLI、OpenCode、Pi | 草稿纸累积（Claude Code #113268）、受信任文件夹卡顿（Copilot CLI #5856）、Windows 会话列表分页器（OpenCode #73378）、Wayland 浏览器失败（Gemini CLI #21983）、API 密钥粘贴失败（OpenCode #9922） |
| **成本与配额可见性** | Codex、Copilot CLI | 每周配额重置可预测性（Codex #68046、#68583）、ACP 协议中的 AI 积分使用（Copilot CLI #4363） |
| **上下文效率与内存管理** | Claude Code、Gemini CLI、Qwen Code、OpenCode | 长历史的分块压缩（Qwen Code #21805、Gemini CLI #19561）、AST 感知的文件读取（Gemini CLI #22745）、Token 预算管理（OpenCode #76405） |
| **CLI  ergonomics 与功能对齐** | Copilot CLI、OpenCode、Gemini CLI | 恢复 `-m` 根标志（OpenCode #56218）、重新添加 `--refresh` 标志（OpenCode #53682）、hook stdin 文档（Claude Code #96285）、统计数字格式化（OpenCode #76484） |
| **插件 / 扩展性** | Pi、Gemini CLI、OpenCode、Qwen Code | Tab 菜单贡献（Pi #13728）、MCP Server 可靠性（Gemini CLI #19873、OpenCode #5858）、本地插件热重载修复（OpenCode #60312）、Personal Worker 集成（Qwen Code #22632） |

---

## 4. 差异化分析

### 目标用户与使用场景聚焦

| 工具 | 主要用户画像 | 核心差异化 |
|---|---|---|
| **Claude Code** | 企业开发者、Anthropic 生态用户 | 深度智能体能力、强硬的安全姿态（密码输入硬阻断）、macOS 桌面集成 |
| **OpenAI Codex** | 专业开发者、多智能体团队 | SDK 成熟度（Python + TypeScript）、高频发布节奏、协作功能（远程控制、云端浏览器） |
| **Gemini CLI** | Google 生态开发者 | 原生 Google AI 集成、沙箱优先的安全模型、AST 感知的上下文工具 |
| **GitHub Copilot CLI** | GitHub 中心化开发者 | 紧密的 GitHub 集成、IDE 相邻工作流、熟悉的 GitHub Copilot 品牌 |
| **OpenCode** | 高级用户、自托管者、成本敏感型开发者 | Provider 无锁定、免费层、基于 Rust 的原生客户端、llmman 本地模型管理 |
| **Pi** | 研究人员、多模态工作流用户 | 视频/音频提示支持、MCP 可扩展性、基于 Web Shell 的架构 |
| **Qwen Code** | 自主工程团队、CI/CD 流水线 | 托管智能体、故障门测试、个人 Worker、高吞吐多智能体编排 |

### 技术路径分化

- **Qwen Code** 是唯一一款**重写内核**引入 Class-E 会话数据扩展的工具（分页转录本、轮次索引、回滚快照），定位企业级会话持久性。
- **OpenCode** 是唯一一款在积极从 TypeScript **迁移到 Rust** 的工具（opencode-native preview.10），押注性能与二进制分发。
- **OpenAI Codex** 通过 **SDK 深度** 差异化——其 Python 和 TypeScript SDK 现在提供结构化错误分类、多租户隔离测试和动态工具注册，是集成最友好的选项。
- **Claude Code** 对安全持最保守立场，密码输入硬阻断和 RTL 文本支持缺口被社区视为限制了国际化采用。
- **Gemini CLI** 最具研究导向，带有史诗级功能追踪（AST 感知读取、本地子智能体冲刺），表明其开发周期更长。

---

## 5. 社区发展势头与成熟度

### 速度排行

| 排名 | 工具 | 势头信号 | 成熟度信号 |
|---|---|---|---|
| 1 | **OpenAI Codex** | 17 PRs/天，3+ 条讨论/天，活跃的 Ideas + Show & Tell | SDK 稳定、功能丰富；社区正在构建工具（Collie、Tandem、Teleharness） |
| 2 | **Qwen Code** | 4 版本/天，10 PRs/天，v0.32.0 破坏性变更已发布 | 快速接近稳定态；CI 问题为主要拖累 |
| 3 | **OpenCode** | 1 版本/天，11 PRs/天，Rust 迁移进行中 | Preview 阶段，社区贡献活跃；能量很高 |
| 4 | **Gemini CLI** | 16 PRs/天，安全加固 CI 修复 | 成熟的 CLI，强劲的内部工程效率；社区通过 Issues 可见 |
| 5 | **Pi** | 3 PRs/天，1 条讨论/天 | 小众但活跃；扩展性和多模态能力突出 |
| 6 | **Claude Code** | 今日无发布/PR；Issues 仅模式 | 成熟产品，安装量大；低频率更新意味着稳定性优先于迭代速度 |
| 7 | **GitHub Copilot CLI** | 无发布/PR，13 个 Issues，10 个开放 | 社区活跃度低；Issues 主要是 Bug 而非功能讨论 |

### 健康度指标

- **Codex、OpenCode、Pi**：活跃的双渠道社区（Issues + Discussions）。社区正在构建工具（多智能体 Harness、Web UI）。信号表明生态健康发展中。
- **Gemini CLI、Qwen Code**：活跃但以 Issues 为中心。工程迭代速度快，但有机社区讨论有限。表明产品驱动而非社区驱动的开发模式。
- **Claude Code、Copilot CLI**：低频活动。Claude Code 的 Issue 量（50）主要是历史积压；Copilot CLI 的 Issue 数量少（13）可能意味着严格的产品管控或社区参与度下降。

---

## 6. 趋势信号

以下信号从今日社区数据中浮现，对开发者和决策者具有前瞻性参考价值：

### 🚀 新兴趋势

1. **多智能体原生架构** — 除 Copilot CLI 外，每款工具都在构建跨会话通信、子智能体编排或并行启动能力。这已不再是愿景，而是正在进行的工程.track。构建智能体流水线的开发者应优先选择多智能体原语最成熟的工具。

2. **SDK 即产品** — OpenAI Codex 17-PR 冲刺几乎全部聚焦 SDK 改进（结构化错误、多租户隔离、会话恢复、工具状态保留）。SDK 正在成为主要集成面，而非 CLI。预计其他提供商将跟进。

3. **Rust 成为 CLI 迁移目标** — OpenCode 的 opencode-native 和 Codex 的 rust-v0.181.0-alpha 版本表明，Rust 正在成为 CLI 性能关键路径的首选实现语言。TypeScript CLI 可能面临对冷启动延迟的越来越多审视。

4. **Windows 是新的前沿** — 在每款工具中，Windows 特定问题都主导着 Bug 报告：草稿纸累积、路径处理、PowerShell 兼容性、WSL 集成、API 密钥对话框失败。行业已基本解决 macOS 一致性问题；Windows 仍是参差不齐的平台。

5. **免费层即忠诚度引擎** — Codex 和 OpenCode 均因配额不可预测性面临强烈社区不满。能以透明、固定的重置周期和可见的积分追踪解决这一问题的工具，将比那些将免费层当作附赠品的工具赢得更强的开发者忠诚度。

6. **上下文效率成为一等公民** — AST 感知读取、精准代码发现、分块压缩、Token 预算管理在多个工具中被广泛提出需求。随着上下文窗口趋于稳定，效率优化正在成为竞争差异化要素。

### ⚠️ 风险信号

1. **CI 可靠性技术债** — Qwen Code 的 Main CI 失败 Issue 已有 315 条评论。Claude Code 近期的 CI 问题和 Codex 的 E2E 测试失败表明，快速迭代正在积累威胁发布信心的集成债。

2. **静默失败模式** — 多款工具存在操作看似成功但无结果产出的情况（Qwen Code 的并行子智能体启动、Gemini CLI 的工作区警告、OpenCode 的拒绝规则被静默忽略）。在自主智能体工作流中，这些尤其危险。

3. **插件/扩展热重载不稳定** — OpenCode 的本地插件过期 Bug 和 Gemini CLI 的沙箱 DEBUG 标志不一致表明，扩展性功能的添加速度超过了重载机制的加固速度。

4. **会话可恢复性缺口** — 在 Claude Code、Copilot CLI、Gemini CLI 和 Qwen Code 中，会话恢复都存在边界情况导致对话永久不可恢复。随着开发者构建长期运行的自主工作流，这成为关键可靠性风险。

---

*本报告基于 GitHub 社区数据编制，涵盖 Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、OpenCode、Pi 和 Qwen Code —— 2026-12-27*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the English text into Simplified Chinese
2. Keep all Markdown structure exactly as-is
3. Keep URLs, issue/PR references, usernames, file paths, etc. in their original form
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title:** Claude Code Skills Community Highlights Report

**Date/Source info:**
- Data as of: 2026-12-27
- Source: anthropics/skills (Official Claude Code Skills Repository)

Let me translate the whole document carefully, maintaining the technical register and all formatting.

I need to be careful about:
- Technical terms: API, SDK, token, skill, etc. - these can stay as-is or be translated appropriately
- Table formatting with column alignment
- Lists and nested lists
- Bold text (use ** in Chinese)
- Blockquotes (use >)
- Horizontal rules (---)
- URLs and links
- Code spans and blocks
- Numbers and dates

Let me start the translation:
</think>


# Claude Code Skills 社区亮点报告

**数据截止日期：** 2026-12-27  
**数据来源：** [anthropics/skills](https://github.com/anthropics/skills)（Claude Code 官方 Skills 仓库）

---

## 1. 热门 Skills 排行

评论热度最高的 Pull Request 涵盖了关键 bug 修复、安全加固和功能增强。所有列出的 PR 截至数据快照时仍为 **OPEN** 状态，表明社区贡献活跃，仍待 review 和合并。

| 排名 | PR | 标题 | 作者 | 核心功能 | 状态 |
|------|-----|-------|--------|-------------------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | `fix(mcp-builder)`：支持 MCP≥2.0 streamable_http_client 导入及自定义请求头 | Kuldeeep18 | 更新 MCP 客户端集成，适配重命名后的 `streamable_http_client` 模块及 `create_mcp_http_client` 的自定义 HTTP headers 配置。确保与 MCP v2+ SDK 的兼容性。 | **OPEN** |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) | `fix(skill-creator)`：隔离 trigger 评测、处理 Windows 兼容及运行时异常 | MartinCajiao | 修复 skill trigger 评测中的误判问题、Windows 上的子进程管道失败问题，以及来自无关工具的干扰。防止运行时错误被错误归类为非触发场景。 | **OPEN** |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) | 新增 `notion-spec-to-implementation` 和 `quantitative-resume-auditor` skills | mrdesouzaphd-cmyk | 两个新 skill：（1）将产品/技术规范转换为可执行的 Notion 任务；（2）提供简历内容的量化审计，优化 ATS 表现。 | **OPEN** |
| 4 | [#525](https://github.com/anthropics/skills/pull/525) | 新增 `pyxel` skill——复古游戏开发 | kitao | 使 Claude Code 能够使用 [Pyxel](https://kitao.dev/pyxel/) 构建、调试和测试复古游戏，涵盖像素画、精灵图、瓦片地图、音效和输入时序。 | **OPEN** |
| 5 | [#2019](https://github.com/anthropics/skills/pull/2019) | `fix(xlsx)`：修复工作表作用域命名在外部链接中的处理 | reginaldalfret | 修复外部链接检测的误报问题——当公式通过工作表作用域的命名名称间接引用链接（而非工作簿级别）时的遗漏场景。 | **OPEN** |
| 6 | [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing`：避免使用 `shell=True`（CWE-78） | Pcmhacker-piro | **安全修复。** 移除 `subprocess.Popen(..., shell=True)` 调用，防止在启动服务器命令时产生命令注入漏洞。 | **OPEN** |
| 7 | [#2215](https://github.com/anthropics/skills/pull/2215) | `fix(slack-gif-creator)`：修复 ndarray 帧的 RGB 转换 | AdityaxDeore | 修复 `GIFBuilder.add_frame()` 在接收 numpy RGBA 或灰度数组（而非仅 PIL Image 对象）时的崩溃问题，添加正确的 RGB 转换逻辑。 | **OPEN** |
| 8 | [#2214](https://github.com/anthropics/skills/pull/2214) | `fix(web-artifacts-builder)`：将 `react-resizable-panels` 锁定至 v3 主版本 | AdityaxDeore | 通过将依赖锁定在主版本 3 防止 react-resizable-panels v4+ 的破坏性变更，确保导出组件中使用的 `PanelGroup` API 兼容。 | **OPEN** |

**值得注意：** 作者 **AdityaxDeore** 提交了多个 PR（#2215、#2214、#2212、#2211），形成了一组协同的质量改进批量提交，涵盖 PDF、GIF 和 web-artifacts 等 skills——表明该贡献者专注于可靠性加固工作。

---

## 2. 社区需求趋势

Issues 揭示了社区的痛点和新功能诉求。讨论最活跃的主题集中在：

### 安全与信任

- **[#492](https://github.com/anthropics/skills/issues/492) — 48 条评论**（按评论数计为全数据集最高活跃度 issue）：以 `anthropic/` 命名空间分发的社区 skills 存在**信任边界漏洞**。用户可能误认为社区提交内容为官方出品，从而在不知情的情况下授予过高权限。这是整个数据集中讨论热度最高的话题。

### 开发者体验与工具链

- **组织级 skill 共享**（[#228](https://github.com/anthropics/skills/issues/228)，17 条评论）：请求内置共享 skill 库，而非手动分发文件。
- **Trigger 评测失效**（[#556](https://github.com/anthropics/skills/issues/556)，13 条评论；[#1352](https://github.com/anthropics/skills/issues/1352)，6 条评论）：`run_eval.py` 报告所有查询的 trigger 率均为 0%——skills 在自动化测试期间从未触发。
- **Skill 可靠性**（[#1383](https://github.com/anthropics/skills/issues/1383)，5 条评论）：记录了 `skill-creator` 中 6 个可复现的静默失败案例，包括评测布局不匹配和 Windows 支持缺陷。

### 内容与工作流自动化

- **新 skill 提案**：紧凑记忆表示法（[#1329](https://github.com/anthropics/skills/issues/1329)）、智能体治理模式（[#412](https://github.com/anthropics/skills/issues/412)）、推理质量门控流水线（[#1385](https://github.com/anthropics/skills/issues/1385)）。
- **插件冲突**（[#189](https://github.com/anthropics/skills/issues/189)，6 条评论）：`document-skills` 和 `example-skills` 安装了重复内容，污染了 Claude Code 的上下文。

### 平台与基础设施

- **Token 耗尽**（[#1487](https://github.com/anthropics/skills/issues/1487)，5 条评论）：`claude-api` skill 单次调用注入约 15.6 万 tokens，耗尽上下文窗口。
- **Windows 兼容性**（[#1120](https://github.com/anthropics/skills/issues/1120)，5 条评论）：`xlsx/recalc.py` 在 Windows 上崩溃，原因是 `socket.AF_UNIX` 无法访问。

---

## 3. 潜力待上线 Skills

以下 PR 代表**全新或重大增强的 skills**，基于 PR 成熟度和功能覆盖广度判断有望近期合并：

| PR | Skill | 作者 | 亮点 | 准备就绪度 |
|----|-------|--------|------------|-----------|
| [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor` | ProofCore-Protocol | 针对 Solidity/Rust 智能合约的静态分析 + 基于零存储 Merkle 协议锚定至 TON 区块链的加密审计证明。面向 Web3 开发者。 | **早期阶段**（1 条评论，1 次更新） |
| [#1703](https://github.com/anthropics/skills/pull/1703) | `md2video-audio` | 70v-Yoyo | 基于 Marp 幻灯片 + 拟真配音的零成本 Markdown 转 MP4 流水线。面向内容创作者和文档团队。 | **早期阶段**（1 次更新） |
| [#1245](https://github.com/anthropics/skills/pull/1245) | `notion-spec-to-implementation` + `quantitative-resume-auditor` | mrdesouzaphd-cmyk | 双 skill PR：规范至任务分解（面向 Notion）+ 简历 ATS 优化评分。覆盖两个不同市场细分。 | **中等活跃度**（更新持续至 2026 年 10 月） |
| [#525](https://github.com/anthropics/skills/pull/525) | `pyxel` | kitao | 复古游戏开发 skill，涵盖 2D 游戏、像素画、瓦片地图、音效。长期 open PR（自 2026 年 3 月起），持续更新至 2026 年 12 月。 | **成熟，有望近期合并** |

---

## 4. Skills 生态系统洞察

> **社区最集中的需求集中在可靠性加固：安全修复（尤其是信任边界问题）、跨平台兼容性（Windows）以及可复现的 skill trigger 评测——这表明社区正处于一个采纳速度超越基础健壮性建设的成熟化阶段。**

---

### 附录：快速参考链接

| 类别 | 链接 |
|----------|------|
| 仓库首页 | https://github.com/anthropics/skills |
| Open Issues | https://github.com/anthropics/skills/issues?q=is%3Aissue+is%3Aopen |
| Open PRs | https://github.com/anthropics/skills/pulls?q=is%3Apr+is%3Aopen |
| 安全 issue #492 | https://github.com/anthropics/skills/issues/492 |

*报告数据来源：GitHub 数据快照 2026-12-27。*

---

<think>I need to translate this GitHub digest from English to Simplified Chinese, maintaining the markdown structure exactly while using natural technical Chinese that sounds like a Chinese developer newsletter.

Let me translate section by section:

1. Title and date
2. "Today's Highlights" section
3. "Releases" section
4. "Hot Issues" section - these are the 10 key issues with links
5. "Key PR Progress" section
6. "Feature Request Trends" table
7. "Developer Pain Points" section with subsections

Key translations to consider:
- "Resets Disappeared" - "重置消失"
- "Hard block on typing passwords" - "密码输入硬性拦截"
- "dev/test workflows" - "开发/测试工作流"
- "RTL (Right-to-Left) text direction support" - "RTL（从右到左）文本方向支持"
- "scratchpad" - I'll keep this as "scratchpad" or use "临时暂存区"
- "hook stdin" - keep as technical term
- "VS Code" - keep as is
- "desktop app" - "桌面应用"
- "Pain Points" - "痛点"
- "Feature Request Trends" - "功能请求趋势"
- "Cross-Platform Parity" - "跨平台一致性"
- "Multi-Device Sync" - "多设备同步"
- "Accessibility" - "无障碍访问/辅助功能"
- "Project Management" - "项目管理"
- "Developer Experience" - "开发者体验"
- "Platform Reliability" - "平台可靠性"

Let me translate the whole thing now:
</think>


# Claude Code 社区日报

**日期：** 2026-12-27
**仓库：** github.com/anthropics/claude-code

---

## 今日要点

社区持续关注 Windows 平台的严重问题，其中临时 scratchpad 清理缺陷可能导致 625 GB 存储占用并造成系统登录延迟。密码输入的硬性拦截仍是热议焦点，获得 40+ 点赞；RTL 文本方向支持和一个项目移动命令的功能请求也引发了大量讨论。过去 24 小时内无新版本发布或 PR 合并。

---

## 版本发布

过去 24 小时内无新版本发布。

---

## 热门议题

### 1. **[重置功能消失** (macOS / 成本管理 Bug)](https://github.com/anthropics/claude-code/issues/120099)
**38 条评论 | 10 👍**
macOS 上一个关键 Bug：用户主动发起的重置操作会消失，导致开发者无法正常重启会话。这对于依赖会话重置来管理成本的工作流影响尤为严重。

### 2. **[密码输入硬性拦截破坏开发/测试工作流](https://github.com/anthropics/claude-code/issues/78160)
**31 条评论 | 40 👍**
Claude Code 坚决拒绝输入密码，即使是本地主机 localhost 上的公开测试凭证也不例外。社区强烈要求为可信的开发环境提供权限可控的 opt-in 选项。这已成为测试认证流程的开发者面临的主要痛点。

### 3. **[RTL（从右到左）文本方向支持](https://github.com/anthropics/claude-code/issues/37183)
**15 条评论 | 40 👍**
为使用 RTL 语言（阿拉伯语、希伯来语、波斯语）的 VS Code 用户提供的无障碍功能增强请求。当前 Claude Code 的 TUI 无法正确渲染 RTL 文本，限制了这些市场的采用。

### 4. **[功能：`claude project mv` — 项目状态重定向](https://github.com/anthropics/claude-code/issues/96018)
**10 条评论 | 4 👍**
请求一个命令来迁移项目状态文件（转录记录、记忆、提示历史、会话注册表、配置）。目录变更后无需手动迁移文件。目前手动迁移容易出错且耗时。

### 5. **[文档：Hook stdin 的 UTF-8 编码说明](https://github.com/anthropics/claude-code/issues/96285)
**8 条评论 | 0 👍**
文档缺失导致 Windows 上的 Python hook 作者因 ANSI 代码页解码而静默损坏非 ASCII 输入。修复需要明确说明 hook stdin 的 UTF-8 编码预期。

### 6. **[桌面应用 (macOS)：新对话未关联到本机](https://github.com/anthropics/claude-code/issues/116582)
**6 条评论 | 0 👍**
一个回归问题：macOS 上桌面应用的新对话与本地机器断开连接，导致内置浏览器在手动添加文件夹前不可用。

### 7. **[Linux TUI：行重绘时未清除到行尾](https://github.com/anthropics/claude-code/issues/84297)
**6 条评论 | 0 👍**
Linux 上的终端渲染 Bug：行被重写为更短内容时未清除到行尾，导致输出段落中途出现乱码，影响开发者体验。

### 8. **[Windows Scratchpad：2 天内累积 625 GB / 390 万文件](https://github.com/anthropics/claude-code/issues/113268)
**5 条评论 | 2 👍**
仅限 Windows 的关键 Bug：临时 scratchpad 目录在 48 小时内累积数百万文件（625 GB），导致 Windows 登录在"欢迎"界面卡住约 20 分钟。这是严重的系统稳定性问题。

### 9. **[跨桌面应用和移动端同步侧边栏分组](https://github.com/anthropics/claude-code/issues/112743)
**5 条评论 | 5 👍**
使用多设备的用户无法同步侧边栏组织（自定义分组、置顶、手动排序）。移动端应用也缺少重排序功能。

### 10. **[Windows 编辑/写入时文件被重命名为路径中的大小写](https://github.com/anthropics/claude-code/issues/100987)
**4 条评论 | 0 👍**
在 Windows 上，大小写不敏感但保留大小写的文件系统导致 Edit 和 Write 工具在提供路径使用与现有文件不同的大小写时重命名文件。

---

## PR 进展

过去 24 小时内无 PR 合并或更新。

---

## 功能请求趋势

分析议题积压揭示了几个主要功能方向：

| 类别 | 频率 | 热门请求 |
|----------|-----------|--------------|
| **跨平台一致性** | 高 | 密码输入 opt-in、文件处理一致性、bash 工具编码修复 |
| **多设备同步** | 中 | 跨桌面和移动端的侧边栏分组、置顶、会话排序 |
| **无障碍访问** | 中 | RTL 文本支持、更好的国际化 |
| **项目管理** | 中 | 项目移动/重定向命令、记忆自动清理 |
| **开发者体验** | 中 | Hook stdin 文档、更清晰的权限拒绝提示 |
| **平台可靠性** | 高 | Windows scratchpad 清理、日语编码、磁盘空间管理 |

---

## 开发者痛点

### Windows 平台不稳定
Windows 专属问题占据 Bug 报告主导地位，包括：
- Scratchpad 累积导致系统级卡顿（严重）
- 仅大小写不同的重命名
- Bash 输出 CP932/UTF-8 编码损坏
- Write/Edit 操作中的 8.3 短名称损坏

### 安全与可用性的矛盾
密码输入的硬性拦截虽然可以理解，但持续困扰使用本地主机可信测试凭证的开发者。社区寻求的是细粒度的权限系统，而非一刀切的禁止。

### 平台碎片化
Windows、macOS 和 iOS 上的桌面应用在会话关联、侧边栏同步和跨会话消息方面表现不一致。多设备用户反馈体验碎片化严重。

### 文档缺口
Hook stdin 编码要求等技术细节缺乏文档说明，导致国际开发者使用非 ASCII 字符集时出现静默失败。

---

*生成时间：2026-12-27 | 数据来源：github.com/anthropics/claude-code*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the entire English technical digest into Simplified Chinese. I need to:

1. Translate all the English text to Chinese
2. Keep all Markdown structure (headings, tables, lists, bold/italic, horizontal rules, emoji)
3. Keep URLs, issue/PR numbers, version tags, file paths, API identifiers as-is
4. Use natural technical Chinese appropriate for a developer newsletter
5. Output only the translation - no preamble, no explanation, no markdown fences around the whole output

Let me translate section by section:

Title and date stay the same essentially, but I'll translate the description parts.

Let me work through this carefully.
</think>


# OpenAI Codex 社区日报

**日期：** 2026-12-27  
**仓库：** [openai/codex](https://github.com/openai/codex)

---

## 今日要点

Codex SDK 团队今日向 Python 和 TypeScript SDK 推送了大量改进，重点加强了错误处理健壮性、线程恢复可靠性和配置安全性。在 Issue 方面，限流管理仍是痛点——两条独立 Issue（#68583、#68046）反映了用户遭遇不可预测的配额消耗，要求固定的配额重置周期。与此同时，社区正在积极构建协同工具，Collie 作为多会话远程管理的开源方案正在获得关注。

---

## 发版动态

过去 24 小时内，Rust 组件发布了两版 alpha：

| 版本 | 说明 |
|---|---|
| **0.181.0-alpha.24** | Rust SDK alpha 更新 |
| **0.181.0-alpha.23** | Rust SDK alpha 更新 |

这两次发布延续了为 CLI 和 App Server 提供底层支持的 Rust 组件的快速迭代节奏。

---

## 热门 Issue

### 1. [非活跃状态下周配额仍被消耗](https://github.com/openai/codex/issues/68583) — 🔥 25 条评论
**严重程度：** 高 | **标签：** `bug`、`rate-limits`  
用户反映 ChatGPT Plus 共享配额出现异常消耗，包括夜间闲置期间以及明确选择了免费模型的情况下。用户怀疑后台进程或 GPT-6.2 Sol 与免费版使用量之间的归属混淆。这是目前评论最多的 Issue，指向一个直接影响付费用户的计费或追踪漏洞。

### 2. [大规模误报安全扫描拦截](https://github.com/openai/codex/issues/67539) — 25 条评论
**严重程度：** 高 | **标签：** `bug`、`CLI`、`app`、`safety-check`  
Arch Linux 专业用户报告安全检查误拦截合法代码操作，导致工作效率严重下降。误报率已高到安全系统对部分工作流而言弊大于利。

### 3. [为 Composer 添加上下文感知的下一步建议](https://github.com/openai/codex/issues/42587) — 23 条评论
**严重程度：** 增强 | **标签：** `enhancement`、`TUI`、`CLI`  
一个获得大量支持的请求（25 👍）：在 Codex 完成一轮对话后添加智能"下一步"建议。社区认为这是对所有 Codex 界面（CLI、App、IDE 扩展）都有价值的体验提升。

### 4. [[已关闭] TUI 恢复失败：list_turns 尚不支持](https://github.com/openai/codex/issues/37754) — 18 条评论
**严重程度：** Bug | **标签：** `bug`、`TUI`、`CLI`、`app-server`  
该 Issue **已关闭**，可能已得到修复。它阻止了恢复现有 TUI 会话，因为 `thread/resume` 调用了不支持的 `list_turns` 方法。解决此问题后，长会话的连续性不再受阻。

### 5. [远程控制线程在守护进程中加锁；桌面端报"已有活跃写入者"](https://github.com/openai/codex/issues/44449) — 16 条评论
**严重程度：** Bug | **标签：** `bug`、`app`、`app-server`、`remote`  
使用远程控制的用户遇到了线程竞争问题——iOS 端锁住线程后桌面端被阻塞。这是一个影响跨设备工作流的多客户端同步问题。

### 6. [gpt-6.3-astra 持久模式下 84% 的轮次报"请求被拦截"](https://github.com/openai/codex/issues/67815) — 15 条评论
**严重程度：** 高 | **标签：** `bug`、`app`、`connectivity`  
对 Plus 用户而言，持久模式在最新版 gpt-6.3-astra 模型上基本不可用，失败率高达 84%。这破坏了持久化上下文感知会话的核心价值。

### 7. [macOS 侧边栏悬停/点击导致 UI 冻结 3–10 秒，FSEvents 监视器销毁时递归卡顿](https://github.com/openai/codex/issues/34376) — 13 条评论
**严重程度：** Bug | **标签：** `bug`、`app`、`performance`  
macOS 上出现性能回退：侧边栏交互触发 FSEvents 监视器清理时长时间冻结。在 Apple Silicon 机器上运行大型项目时影响明显。

### 8. [dot cloud 浏览器：Google Cloud Console 返回"站点不可用"](https://github.com/openai/codex/issues/49754) — 9 条评论
**严重程度：** Bug | **标签：** `bug`、`connectivity`、`browser`、`dots`  
云端浏览器模式无法访问 Google Cloud Console，阻塞了一个重要的开发者工作流。本地 Chrome 正常访问，说明是云端浏览器代理或证书问题。

### 9. [macOS Computer Use：RDP 结束后约 27 GiB 的 WindowServer 捕获面仍未释放](https://github.com/openai/codex/issues/48739) — 7 条评论
**严重程度：** Bug | **标签：** `bug`、`app`、`computer-use`、`performance`  
Computer Use 功能出现严重内存泄漏——RDP 会话结束后 WindowServer 捕获面未释放，无限期占用约 27 GB 内存。这是一个资源管理缺陷，会降低系统稳定性。

### 10. [停止不可预测的周配额重置，实现固定的重置周期](https://github.com/openai/codex/issues/68046) — 7 条评论
**严重程度：** 增强 | **标签：** `enhancement`、`rate-limits`、`app`  
用户要求配额重置的透明度和可预测性。当前行为——临时通知的周中重置和不固定的时间窗口——造成了计划困难，特别是对差旅中或管理团队配额的用户。

---

## 重要 PR 进展

SDK 团队在过去 24 小时内合并了 **17 个 PR**，均来自 `copyberry[bot]` 自动化：

### Python SDK 改进

| PR | 说明 |
|---|---|
| [#71014](https://github.com/openai/codex/pull/71014) | **结构化轮次失败** — `run()` 现在抛出 `TurnFailedError`（`CodexError` 的子类），包含分类和 HTTP 状态码，替代了不透明的 `RuntimeError` 字符串。 |
| [#71010](https://github.com/openai/codex/pull/71010) | **租户隔离测试** — 新增集成测试，验证冷线程恢复遵守工作区边界，不会泄漏租户上下文。 |
| [#71004](https://github.com/openai/codex/pull/71004) | **`thread_list` 支持部分标题匹配** — 启用模糊线程搜索，改善会话发现体验。 |
| [#71002](https://github.com/openai/codex/pull/71002) | **修复服务器版本解析** — 在解析 `userAgent` 前去除平台/客户端后缀，避免版本字符串损坏。 |
| [#71001](https://github.com/openai/codex/pull/71001) | **重试延迟上限受 `max_delay_s` 约束** — 抖动现于上限截断前应用，确保退避时间不超过配置限制。 |
| [#71000](https://github.com/openai/codex/pull/71000) | **延迟订阅者也能获取错过的最终答案** — 延迟订阅者现在可以在流式响应为空时从轮次摘要获取答案。 |
| [#70998](https://github.com/openai/codex/pull/70998) | **轮次控制示例中等待 `turn/started`** — `steer()` 和 `interrupt()` 示例现等待服务器确认轮次激活后再发送。 |

### TypeScript SDK 改进

| PR | 说明 |
|---|---|
| [#71015](https://github.com/openai/codex/pull/71015) | **`Thread.queueContext()`** — 收集下一轮提示的文本而不启动轮次；条目作为以空行分隔的用户文本预置。 |
| [#71013](https://github.com/openai/codex/pull/71013) | **线程恢复时动态注册工具** — 确保 App Server 知道哪个连接负责处理恢复线程的工具调用。 |
| [#71012](https://github.com/openai/codex/pull/71012) | **保留轮次错误分类** — 调用方现可区分 `unauthorized` 与 `usageLimitExceeded`，无需解析异常文本。 |
| [#71011](https://github.com/openai/codex/pull/71011) | **无效 `wait` 调用后待处理单元格请求保持有效** — 防止当 `JSON.parse` 因重复数字键而丢弃请求时重复分发工具调用。 |
| [#71003](https://github.com/openai/codex/pull/71003) | **转义 TOML 配置覆盖中的 DEL 字符** — 将 `U+007F` 编码为 `\u007f` 以生成合法 TOML 输出。 |
| [#70987](https://github.com/openai/codex/pull/70987) | **跨轮次保留 App Server 工具状态** — Code Mode 单元格、MCP 状态和子代理在轮次边界存活，对中断重试至关重要。 |
| [#70986](https://github.com/openai/codex/pull/70986) | **为辅助工具和 MCP 服务器保留匹配的 API 密钥** — `CODEX_API_KEY` 现选择性导出，避免破坏无关命令。 |
| [#70985](https://github.com/openai/codex/pull/70985) | **从调用方目录启动 App Server** — 确保相对路径的启动器能正确解析，且旧版服务器保留项目信任。 |
| [#70984](https://github.com/openai/codex/pull/70984) | **保持命令会话跨轮次存活** — 带有会话 ID 的命令不再在轮次之间终止，保留长期运行进程。 |

### CLI 与用户体验

| PR | 说明 |
|---|---|
| [#71006](https://github.com/openai/codex/pull/71006) | **余额不足 1 credit 时显示 `<1 credit`** — `/status` 现可区分 0.25 credit 和余额为零，改善配额可见性。 |
| [#70989](https://github.com/openai/codex/pull/70989) | **在系统文件管理器中打开 TUI 侧边栏目录** — 新增 `f` 快捷键或目录页脚操作，在 OS 文件浏览器中打开列表目录。 |

---

## 热门讨论

### 💡 思路

- [**.codex/config.toml 的加固思路**](https://github.com/openai/codex/discussions/69161) — 提议对 TOML 配置文件实施跨工具保护和基于内容哈希的项目信任机制。作者验证了现有 `PROTECTED_METADATA_PATH_NAMES` 保护机制并建议扩展。

- [**改善 Codex 中的长期项目知识和用户控制力**](https://github.com/openai/codex/discussions/70997) — 请求在会话间更好地保留共享 `AGENTS.md` 上下文，并提供更细粒度的 Codex 行为控制。

### ❓ 问答

- [**用 Claude Code 和 OpenAI Codex 构建可靠的全自动工程团队？**](https://github.com/openai/codex/discussions/66591) — 40 条评论（参与度最高）。作者正在架构一个协调两种代理作为软件工程团队的 AI 产品工作室 OS。关于多代理编排策略的丰富讨论。

- [**多个 Codex 会话之间如何相互通信？**](https://github.com/openai/codex/discussions/69040) — 10 条评论。用户注意到 Claude Code 支持会话间通信，正在寻找 Codex 的等效功能以协调并行代理。

- [**Codex CLI 0.180.0 遗留 Sigstore 捆绑包的官方签名验证指南**](https://github.com/openai/codex/discussions/70898) — 关于发布者签名验证流程的企业供应链安全问题。

### 🚀 作品展示

- [**Collie：在家用服务器上 24/7 运行多个 Codex 会话，手机端管理**](https://github.com/openai/codex/discussions/70106) — 一个开源、自托管的多代理并行管理 Web UI。作为跨项目运行 Codex 的实用工具正在获得关注。

- [**Tandem：多个 Codex 会话并排显示，统一审批队列**](https://github.com/openai/codex/discussions/70871) — 一款桌面应用，将多个代理会话（包括 Claude Code）平铺在一个窗口中，统一处理权限/请求。

- [**Teleharness：自托管 Web UI 和移动端 PWA，运行本地 Codex CLI 会话**](https://github.com/openai/codex/discussions/66922) — MIT 许可的 Node.js 项目，支持从手机远程监控和审批长时间运行的 Codex CLI 任务。

- [**Agent Kanban：跨 Codex 聊天追踪一个话题，为下一个任务选择推理投入等级**](https://github.com/openai/codex/discussions/70481) — 一个本地看板，用于追踪跨聊天对话并为每个任务选择推理投入等级。

- [**第二位写作者能在 Codex 持有检查点时启动吗？**](https://github.com/openai/codex/discussions/70936) — 作者构建了 AI Change Guard 以在并发写入冲突发生前捕获，在 Codex 的帮助下检测这类问题。

---

## 功能请求趋势

综合 Issue 和讨论，以下主题最为突出：

| 主题 | 证据 | 优先级 |
|---|---|---|
| **可预测的限流与计费** | #68583、#68046、#70667、#70827 | 🔴 紧急 |
| **多会话协同** | #69040、#70106、#70871、#66591 | 🟠 高 |
| **跨设备会话连续性** | #44449、#68363、#69341 | 🟠 高 |
| **上下文感知 Composer 建议** | #42587 | 🟡 中 |
| **持久模式可靠性** | #67815 | 🔴 紧急 |
| **内存/资源管理** | #48739、#34376 | 🟠 高 |
| **远程/居家开发工作流** | #66922、#70106、#70883 | 🟡 中 |
| **长期项目记忆** | #70997 | 🟡 中 |

---

## 开发者痛点

1. **配额不可预测** — 最频繁出现的问题。用户无法围绕配额计划工作，因为重置时间不一致、归属混淆、新模型上消耗速度可能快 4–9 倍（#71008）。社区要求固定的周配额周期、透明的归属说明和不过期的滚动配额。

2. **误报安全检查** — 安全扫描拦截了合法开发工作（#67539、#69962），让需要受限但不受约束文件系统访问的高级用户感到沮丧。

3. **跨客户端线程竞争** — 同时通过 CLI、桌面端和 iOS 运行 Codex 会导致线程锁定、"活跃写入者"冲突，以及无法跨设备继续对话（#44449、#69341）。

4. **SDK 错误处理缺口** — 直到今天的 PR 之前，Python 和 TypeScript SDK 都将服务器错误压缩为不透明的字符串，导致难以实现程序化重试逻辑和用户友好错误信息。新的 `TurnFailedError` 和错误分类 API 直接解决了这个问题。

5. **持久模式不稳定** — gpt-6.3-astra 持久模式 84% 的失败率（#67815）使得该功能在依赖长上下文窗口的生产用例中不可靠。

6. **Computer Use 资源泄漏** — RDP 会话后约 27 GiB 内存泄漏（#48739）和 FSEvents 监视器冻结（#34376）表明 macOS 特定性能优化工作有待加强。

---

*数据来源：[openai/codex](https://github.com/openai/codex) GitHub 数据 — 2026-12-27*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text while preserving the Markdown structure exactly
2. Keep URLs, issue/PR numbers, file paths, code blocks, numbers, dates as-is
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the whole output

Let me translate section by section:

**Section 1: Today's Highlights**
- "surge" - 大量
- "pull request merges" - PR 合并
- "core stability" - 核心稳定性
- "critical reliability issue" - 关键可靠性问题
- "data integrity concern" - 数据完整性问题
- "security-hardening CI fix" - CI 安全加固修复
- "restricts the `/patch` trigger to collaborators" - 将 `/patch` 触发器限制为协作者
- "Whisper model download integrity check" - Whisper 模型下载完整性校验

**Section 2: Releases**
- Simple, straightforward

**Section 3: Hot Issues**
Need to translate the descriptions of each issue accurately while keeping the technical terms. Let me go through them:

1. #22323 - subagent recovery, MAX_TURNS, GOAL status - translate descriptions
2. #27368 - chat session lost, --resume - translate descriptions
3. #19873 - Zero-Dependency OS Sandboxing - translate descriptions
4. #28826 - workspace scan warns, projects.json.lock - translate descriptions
5. #22232 - Browser agent resilience - translate descriptions
6. #22745 - AST-aware file reads - translate descriptions
7. #21968 - skills and sub-agents - translate descriptions
8. #28885 - DEBUG environment variable - translate descriptions
9. #21983 - browser subagent fails in Wayland - translate descriptions


10. #28894 - Mixed function-call model turns - translate descriptions

**Section 4: Key PR Progress**
Translate PR titles and descriptions, keeping PR numbers, file paths, and technical terms.

**Section 5: Feature Request Trends**
Translate the trend descriptions and evidence references.

**Section 6: Developer Pain Points**
Translate each pain point description, keeping technical terms and issue numbers as-is.

**End of digest**
Keep the footer text.

Let me write the translation now, making sure to use natural Chinese technical register:

标题：Gemini CLI 社区动态 - 2026年12月27日

## 1. 今日要闻
Gemini CLI 社区保持活跃，PR 合并数量大幅增长，核心稳定性问题得到修复。关键可靠性问题——subagent 在 MAX_TURNS 后恢复但误报 GOAL 状态——已在 #22323 中修复。数据完整性问题——使用 --resume 后聊天会话丢失——已在 #27368 中修复。CI 安全加固修复将 /patch 触发器限制为协作者，Whisper 模型下载完整性校验也已合并。

## 2. 版本发布
最近没有新版本发布。

## 3. 热门问题

### 1. subagent 恢复机制误报 GOAL 成功
**#22323** — P1 · 14 条评论
codebase_investigator subagent 在达到最大轮次限制但未完成分析时，仍错误地报告 `status: "success"` 和 `Termination Reason: "GOAL"`。这隐藏了中断信息，使用户难以信任任务完成信号。社区成员将此标记为关键可靠性问题。

### 2. 使用 --resume 后 /chat 列表中丢失最新聊天会话
**#27368** — P1 · 12 条评论
使用 `gemini --resume` 会导致最新的聊天会话在后续启动时从 `/chat` 列表中永久消失。数据似乎丢失或会话索引损坏。用户报告这可以持续重现，使其成为严重的数据完整性问题。

### 3. 零依赖操作系统沙箱与执行后意图路由
**#19873** — P2 · 9 条评论
一个大规模提案，利用 Gemini 3 的原生 bash 亲和力，通过零依赖操作系统沙箱和执行后意图路由。作者认为这将充分利用模型的

首选 POSIX 工具链能力，同时不损害用户安全。鉴于其与新兴代理工作流程的一致性，社区对此表现出高度兴趣。

### 4. 工作区扫描在 projects.json.lock 正常消失时发出警告
**#19873** — P1 · 8 条评论
Gemini CLI v0.55.1 在其隔离主目录也是作为项目扫描的目录时发出虚假的文件系统警告。PR (#30772) 已合并以抑制瞬态子目录的 `ENOENT` 警告。**已修复。**

### 5. 浏览器代理弹性：自动会话接管和锁恢复
**#22232** — P3 · 8 条评论
`browser_agent` 在遇到锁定的浏览器配置文件时采用限制性的"快速失败"策略。需要实现自动会话接管和锁恢复以提高持久会话模式的稳健性。

### 6. 评估 AST 感知文件读取、搜索和映射的影响
**#22745** — P2 · 7 条评论
一项追踪 AST 感知工具调查的史诗，调查这些工具是否能更精确地读取方法边界、减少错位读取的轮次，以及减少令牌噪音。这是更广泛优化上下文使用努力的一部分。

### 7. Gemini 不会充分利用技能和子代理
**#21968** — P2 · 7 条评论
一个虽然基于轶事但被广泛讨论的观察，Gemini CLI 很少自主调用自定义技能和子代理，即使任务高度相关。用户必须明确指示模型使用它们。这是一个核心 UX 和能力差距。

### 8. 沙箱将 DEBUG=false 和 DEBUG=0 视为已启用
**#28885** · 6 条评论
Gemini CLI 使用两个不同的 `DEBUG` 环境变量解释——CLI 配置检查 `true` 或 `1`，但沙箱入口点检查 `'true'` 或 `'1'` 字符串。这种不一致可能导致调试模式意外激活。

### 9. 浏览器子代理在 Wayland 下失败
**#21983** — P1 · 5 条评论
浏览器子代理在 Wayland 显示服务器上完全失败，过早终止。这将 Gemini CLI 的浏览器自动化能力限制为仅 X11 环境。

### 10. 混合函数调用模型轮次未被识别为工具轮次
**#28894** — P2 · 4 条评论
`isFunctionCall()` 要求模型轮次中的每个部分都包含 `functionCall`，遗漏了包含函数调用与思考或其他部分的混合轮次有效组合。这可能导致轮次分类错误，并可能跳过执行。

## 4. 关键 PR 进展

### 1. 保留显式 gemini-3-pro-preview 模型请求
**#30788** *(已关闭)*
修复了在 3.1 推广期间显式 `--model gemini-3-pro-preview` 请求被静默重写为 `gemini-3.1-pro-preview` 的问题。升级现在仅适用于 `auto`/`pro`/`auto-gemini-3` 别名，保留显式模型选择。

### 2. 从列表中读取 models-metadata 事实 (describedby)
**#30785** *(已关闭)*
从 `/models` 列表项中读取 `models-metadata` (`describedby`) 事实，并将其集成到 `tokenLimits` 和 `ModelConfigService` 中，改善模型元数据准确性。

### 3. 抑制消失子目录的 ENOENT 警告
**#30772** *(已关闭)*
修复 #28826。仅在 `rootPath` 或权限错误时发出 `debugLogger.warn` 的 `ENOENT`，防止瞬态子目录（如 `.gemini/projects.json.lock`）消失时产生虚假警告。

### 4. 当压缩摘要器或验证失败时进行优雅降级
**#30768** *(已关闭)*
用 `try/catch` 包装摘要器 LLM 调用，在瞬态错误时返回 `CompressionStatus.COMPRESSION_FAILED`，而不是因用户整个轮次的中止。

### 5. 在计划路由中跳过不可用模型
**#30795** *(已关闭)*
自动请求现在可以在计划批准后正确切换到 Flash，即使 Flash 最初被标记为不可用。计划路由现在在两个阶段都检查它实际选择的模型。

### 6. 加固 release-patch 工作流：将 /patch 限制为协作者
**#30789** *(已关闭)*
关键安全修复：将 `/patch` 触发器限制为仓库协作者，修复 `.github/workflows/release-patch-0-from-comment.yml` 中的模板注入漏洞。

### 7. 在 /auth signout 时清除存储的 Gemini API 密钥
**#30765** *(已关闭)*
修复 #30582。确保 `/auth signout` 同时清除 OAuth 凭据和 CLI 保存的 Gemini API 密钥，符合其记录的行为。

### 8. 在 untrustedContextTracker 中豁免标准虚拟设备路径
**#30769** *(已关闭)*
防止在标准 POSIX 虚拟设备路径（如 `/dev/null`）上出现误报安全确认提示，这些路径被错误地标记为高风险模式。

### 9. 使用 SHA-256 验证 Whisper 模型下载
**#30949** *(开放中)*
通过引入 SHA-256 校验和验证来提高 Whisper 模型下载的安全性和完整性，确保下载的模型与预期哈希值匹配。

### 10. 在 untrusted_context 中包装 MCP resource_link 块
**#30956** *(开放中)*
将 MCP `resource_link` 内容块包装在 `wrapUntrusted(...)` 中，与应用于 `text` 和 `resource` 块的现有不受信任边界保护保持一致。

## 5. 功能请求趋势

通过分析 issues 和 PRs，发现几个主导性的功能方向：

| 趋势 | 描述 | 证据 |
|---|---|---|
| **代理可靠性与恢复** | 改进子代理弹性、故障自动恢复和准确的状态报告 | #22323, #22232, #21968 |
| **上下文效率** | 通过 AST 感知读取、精确代码发现和改进压缩来减少令牌膨胀 | #22745, #19561, #30768 |
| **沙箱与安全** | 零依赖操作系统沙箱、安全模型下载、CI 加固 | #19873, #30789, #30949 |
| **会话与状态管理** | 稳健的聊天会话持久化、检查点命名、--resume 完整性 | #27368, #30961, #30582 |
| **浏览器自动化** | Wayland 支持、会话接管、锁恢复 | #21983, #22232 |
| **扩展与工具 API** | 用于提示输入绘制的进程内扩展运行时（Claude Code Mods 合约） | #29970 |
| **子代理架构** | 本地子代理执行、轨迹可见性、评估策略 | #20195, #22601, #22598 |

## 6. 开发者痛点

以下问题在 issues 和 PRs 中反复出现：

- **虚假警告与误报**：开发者报告不需要的文件系统警告 (#28826)、错误的安全提示 (#30769) 和调试模式误激活 (#28885)。
- **--resume 时数据丢失**：--resume 标志会损坏或丢失最新的聊天会话，这是迭代工作流程的阻碍 (#27368)。
- **子代理不透明**：子代理过早报告成功 (#22323)，不会自主使用可用技能 (#21968)，且其轨迹难以检查 (#22598)。
- **混合轮次误分类**：`isFunctionCall()` 逻辑遗漏有效混合轮次，导致潜在的工

具执行跳过 (#28894)。
- **临时脚本泛滥**：模型在随机目录中创建临时脚本，清理复杂 (#23571)。
- **模型选择冲突**：显式模型请求被静默重写，破坏可重现性 (#30788)。
- **API 密钥持久化**：/auth signout 未清除 API 密钥，导致凭据混淆 (#30582, #30765)。
- **浏览器子代理可移植性**：在 Wayland 上的完全失败限制了跨环境使用 (#21983)。

---

*动态结束。数据来源于 2026-12-27 的 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。*
</think>


# Gemini CLI 社区动态 — 2026-12-27

---

## 1. 今日要闻

Gemini CLI 社区保持高度活跃，大量 PR 合并主要聚焦于核心稳定性和安全问题的修复。值得注意的是，两个 P1 级 bug——一个是子代理在 `MAX_TURNS` 后恢复被误报为 `GOAL` 成功，另一个是使用 `--resume` 后最新聊天会话永久消失——引发了热烈讨论（分别为 14 和 12 条评论）。在 PR 方面，CI 安全加固修复将 `/patch` 触发器限制为协作者，而 Whisper 模型下载的 SHA-256 完整性校验也已合并。

---

## 2. 版本发布

过去 24 小时内无新版本发布。

---

## 3. 热门 Issues

### 1. [子代理在 MAX_TURNS 后恢复被报告为 GOAL 成功](https://github.com/google-gemini/gemini-cli/issues/22323) — P1 · 14 条评论
`codebase_investigator` 子代理在达到最大轮次限制但未完成分析时，仍错误地报告 `status: "success"` 且 `Termination Reason: "GOAL"`。这会向用户隐藏中断信息，使任务完成信号难以取信。社区成员将此标记为关键可靠性问题。

### 2. [使用 --resume 后 /chat 列表中丢失最新聊天会话](https://github.com/google-gemini/gemini-cli/issues/27368) — P1 · 12 条评论
使用 `gemini --resume` 会导致最新的聊天会话在后续启动时从 `/chat` 列表中永久消失。数据似乎丢失或会话索引被损坏。用户报告这可稳定复现，使其成为严重的数据完整性问题。

### 3. [零依赖操作系统沙箱与执行后意图路由](https://github.com/google-gemini/gemini-cli/issues/19873) — P2 · 9 条评论
一个大型提案，建议利用 Gemini 3 的原生 bash 亲和力，通过零依赖操作系统沙箱和执行后意图路由来实现功能。作者认为这将充分发挥模型首选 POSIX 工具链能力，同时不损害用户安全。鉴于其与新兴 agentic 工作流程的一致性，社区对此表现出高度关注。

### 4. [工作区扫描在 projects.json.lock 正常消失时发出警告](https://github.com/google-gemini/gemini-cli/issues/28826) — P1 · 8 条评论
Gemini CLI v0.55.1 在隔离主目录恰好也是被扫描的项目目录时，会发出虚假的文件系统警告。PR (#30772) 已合并以抑制瞬态子目录的 `ENOENT` 警告。**已修复。**

### 5. [浏览器代理弹性：自动会话接管和锁恢复](https://github.com/google-gemini/gemini-cli/issues/22232) — P3 · 8 条评论
`browser_agent` 在遇到锁定的浏览器配置文件时采用限制性的"快速失败"策略。请求实现自动会话接管和锁恢复，以提升持久会话模式的鲁棒性。

### 6. [评估 AST 感知文件读取、搜索和映射的影响](https://github.com/google-gemini/gemini-cli/issues/22745) — P2 · 7 条评论
一项追踪调查，探究 AST 感知工具是否能更精确地读取方法边界、减少因错位读取导致的轮次数量，以及减少 token 噪音。这是更广泛优化上下文使用工作的一部分。

### 7. [Gemini 不够充分使用技能和子代理](https://github.com/google-gemini/gemini-cli/issues/21968) — P2 · 7 条评论
一个虽属轶事性质但被广泛讨论的观察：Gemini CLI 很少自主调用自定义技能和子代理，即使任务高度相关。用户必须明确指示模型使用它们。这是一个核心 UX 与能力差距。

### 8. [沙箱将 DEBUG=false 和 DEBUG=0 视为已启用](https://github.com/google-gemini/gemini-cli/issues/28885) · 6 条评论
Gemini CLI 对 `DEBUG` 环境变量使用了两种不同的解释方式——CLI 配置检查 `true` 或 `1`，但沙箱入口点检查字符串 `'true'` 或 `'1'`。这种不一致可能导致调试模式意外激活。

### 9. [浏览器子代理在 Wayland 下失败](https://github.com/google-gemini/gemini-cli/issues/21983) — P1 · 5 条评论
浏览器子代理在 Wayland 显示服务器上完全失败，提前终止。这将 Gemini CLI 的浏览器自动化能力限制为仅 X11 环境。

### 10. [混合函数调用模型轮次未被识别为工具轮次](https://github.com/google-gemini/gemini-cli/issues/28894) — P2 · 4 条评论
`isFunctionCall()` 要求模型轮次中的每个 part 都包含 `functionCall`，遗漏了包含函数调用与思考或其他 part 的有效混合轮次。这可能导致轮次分类错误，进而可能跳过执行。

---

## 4. 关键 PR 进展

### 1. [#30788 — 保留显式 gemini-3-pro-preview 模型请求](https://github.com/google-gemini/gemini-cli/pull/30788) *(已关闭)*
修复了在 3.1 推广期间显式 `--model gemini-3-pro-preview` 请求被静默重写为 `gemini-3.1-pro-preview` 的问题。升级现在仅适用于 `auto`/`pro`/`auto-gemini-3` 别名，保留显式模型选择。

### 2. [#30785 — 从 listing 中读取 models-metadata 事实 (describedby)](https://github.com/google-gemini/gemini-cli/pull/30785) *(已关闭)*
从 `/models` listing 条目中读取 `models-metadata` (`describedby`) 事实，并将其集成到 `tokenLimits` 和 `ModelConfigService` 中，提升模型元数据准确性。

### 3. [#30772 — 抑制消失子目录的 ENOENT 警告](https://github.com/google-gemini/gemini-cli/pull/30772) *(已关闭)*
修复 #28826。仅在 `rootPath` 或权限错误时对 `ENOENT` 发出 `debugLogger.warn`，防止瞬态子目录（如 `.gemini/projects.json.lock`）消失时产生虚假警告。

### 4. [#30768 — 压缩摘要器或校验失败时优雅降级](https://github.com/google-gemini/gemini-cli/pull/30768) *(已关闭)*
用 `try/catch` 包装摘要器 LLM 调用，遇到瞬态错误时返回 `CompressionStatus.COMPRESSION_FAILED`，而不是因用户的整个轮次中止而崩溃。

### 5. [#30795 — 计划路由时跳过不可用模型](https://github.com/google-gemini/gemini-cli/pull/30795) *(已关闭)*
自动请求现在可以在计划批准后正确切换到 Flash，即使 Flash 最初被标记为不可用。计划路由现在在两个阶段都检查它实际选择的模型。

### 6. [#30789 — 加固 release-patch 工作流：将 /patch 限制为协作者](https://github.com/google-gemini/gemini-cli/pull/30789) *(已关闭)*
关键安全修复：将 `/patch` 触发器限制为仓库协作者，并修复 `.github/workflows/release-patch-0-from-comment.yml` 中的模板注入漏洞。

### 7. [#30765 — /auth signout 时清除存储的 Gemini API 密钥](https://github.com/google-gemini/gemini-cli/pull/30765) *(已关闭)*
修复 #30582。确保 `/auth signout` 同时清除 OAuth 凭据和 CLI 保存的 Gemini API 密钥，与文档描述的行为保持一致。

### 8. [#30769 — 在 untrustedContextTracker 中豁免标准虚拟设备路径](https://github.com/google-gemini/gemini-cli/pull/30769) *(已关闭)*
防止在标准 POSIX 虚拟设备路径（如 `/dev/null`）上产生误报安全确认提示，这些路径被错误地标记为高风险模式。

### 9. [#30949 — 使用 SHA-256 验证 Whisper 模型下载](https://github.com/google-gemini/gemini-cli/pull/30949) *(开放中)*
通过引入 SHA-256 校验和验证提升 Whisper 模型下载的安全性和完整性，确保下载的模型与预期哈希值匹配。

### 10. [#30956 — 在 untrusted_context 中包装 MCP resource_link 块](https://github.com/google-gemini/gemini-cli/pull/30956) *(开放中)*
将 MCP `resource_link` 内容块包装在 `wrapUntrusted(...)` 中，与已应用于 `text` 和 `resource` 块的现有 untrusted 边界保护保持一致。

---

## 5. 功能请求趋势

分析 issues 和 PRs 后，发现以下几个主导性的功能方向：

| 趋势 | 描述 | 相关Issue |
|---|---|---|
| **代理可靠性与恢复** | 提升子代理弹性、故障自动恢复和准确的状态报告 | #22323, #22232, #21968 |
| **上下文效率** | 通过 AST 感知读取、精确代码发现和改进压缩减少 token 膨胀 | #22745, #19561, #30768 |
| **沙箱与安全** | 零依赖操作系统沙箱、安全模型下载、CI 加固 | #19873, #30789, #30949 |
| **会话与状态管理** | 稳健的聊天会话持久化、检查点命名、--resume 完整性 | #27368, #30961, #30582 |
| **浏览器自动化** | Wayland 支持、会话接管、锁恢复 | #21983, #22232 |
| **扩展与工具 API** | 用于提示输入绘制的进程内扩展运行时（Claude Code Mods 合约） | #29970 |
| **子代理架构** | 本地子代理执行、轨迹可见性、评估策略 | #20195, #22601, #22598 |

---

## 6. 开发者痛点

以下问题在 issues 和 PRs 中反复出现：

- **虚假警告与误报**：开发者报告不需要的文件系统警告 (#28826)、错误的安全提示 (#30769) 和调试模式误激活 (#28885)。
- **--resume 时数据丢失**：--resume 标志会损坏或丢失最新的聊天会话，这是迭代工作流程的阻碍 (#27368)。
- **子代理不透明**：子代理过早报告成功 (#22323)，不会自主使用可用技能 (#21968)，且其轨迹难以检查 (#22598)。
- **混合轮次误分类**：`isFunctionCall()` 逻辑遗漏有效混合轮次，导致潜在的执行跳过 (#28894)。
- **临时脚本泛滥**：模型在随机目录中创建临时脚本，清理复杂 (#23571)。
- **模型选择冲突**：显式模型请求被静默重写，破坏可复现性 (#30788)。
- **API 密钥持久化**：`/auth signout` 未清除 API 密钥，导致凭据混淆 (#30582, #30765)。
- **浏览器子代理可移植性**：在 Wayland 上的完全失败限制了跨环境使用 (#21983)。

---

*动态结束。数据来源于 2026-12-27 的 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user asks: "Translate the following English technical report into Simplified Chinese."

We have an English digest already prepared. The user wants us to translate it into Simplified Chinese. The instructions: Output ONLY the translation. No preamble, no explanation, no markdown fences. Preserve the Markdown structure exactly: headings, tables, lists, etc. Keep URLs, etc. Keep issue references. Use natural technical Chinese.

We need to translate the whole digest into Simplified Chinese, preserving formatting.

We have to think about translating terms: "GitHub Copilot CLI Community Digest", "Today's Highlights", "Releases", "Hot Issues", "Key PR Progress", "Hot Discussions", "Feature Request Trends", "Developer Pain Points", etc. Use appropriate Chinese translation. Ensure the translation is natural.

We need to translate the table rows, bullet points, headings, etc. Keep numbers, issue numbers, URLs. Preserve markdown table syntax.

We need to be careful: The user wants the translation, not any extra commentary. So we output the Chinese translation.

Now let's translate step by step.

First, the title: "GitHub Copilot CLI Community Digest – 2026‑12‑27". In Chinese: "GitHub Copilot CLI 社区摘要 – 2026‑12‑27". Keep the dash.

Section 1: "Today’s Highlights". Chinese: "今日亮点". Keep heading with "##".

Section content: "The past 24 h saw **no new releases** and **no pull‑request activity**, but the issue queue remained busy with **10 open tickets** spanning installation failures, platform‑specific crashes, UI/UX requests, and session‑management bugs. The most talked‑about problems are an Intel‑Mac startup crash, Windows Trusted‑Folder hangs, and a missing Ctrl‑L customisation option."

Translate: "过去 24 小时**没有新版本**发布，也**没有拉取请求活动**，但问题队列依然繁忙，涌现出 **10 条未解决问题**，涉及安装失败、特定平台崩溃、UI/UX 请求以及会话管理缺陷。社区讨论最多的问题包括 Intel‑Mac 启动崩溃、Windows Trusted‑Folder 挂起以及缺失的 Ctrl‑L 自定义选项。"

Next: Section 2: "Releases". Chinese: "版本发布". Content: "**No releases** were published in the last 24 hours. The latest stable release remains **1.0.128** (Intel‑Mac binary is currently under investigation – see Hot Issue #5782)."

Translate: "过去 24 小时**未发布任何版本**。最新的稳定版本仍为 **1.0.128**（Intel‑Mac 二进制文件目前正在调查中 – 见热问 #5782）。"

Section 3: "Hot Issues (last 24 h)". Chinese: "热门问题（过去 24 小时）". Table headings: "#", "Issue", "Area", "Why it matters", "Community reaction". Keep these Chinese.

Need to translate each row:

Row 1: Issue title: "**#5782** – *Copilot CLI 1.0.128 fails to start with Intel Mac binary*". Chinese: "**#5782** – *Copilot CLI 1.0.128 在 Intel Mac 二进制文件中启动失败*". Area: "installation". Chinese: "安装". Why it matters: "Users on older Intel‑MacBooks (e.g., 2019 MBP) cannot launch the CLI at all due to a thread‑local storage error (`unsupported thread‑local, larger than 4 GB`). This is a **blocker for a non‑trivial segment of macOS users**." Chinese: "在老款 Intel MacBook（如 2019 MBP）上，由于线程本地存储错误（`unsupported thread‑local, larger than 4 GB`），用户根本无法启动 CLI。这对 macOS 用户的一个相当大的群体构成了阻碍。"

Community reaction: "4 comments, 1 👍". Keep as "4 条评论，1 个 👍". Or "4 条评论，1 👍". Keep numbers.

Row 2: #4363 – "Support session cost and AI‑credit usage in `copilot --acp`". Area: "non‑interactive". Chinese: "非交互". Why: "The ACP protocol already exposes token counts but omits cost/credit data. Adding this would give teams visibility into usage spend, essential for budgeting in enterprise environments." Chinese: "ACP 协议已经暴露了 token 计数，但缺少费用/配额数据。添加此功能可以让团队了解使用成本，对企业预算管理至关重要。"

Reaction: "2 comments, 4 👍". "2 条评论，4 个 👍".

Row 3: #5856 – "Startup hangs when `trustedFolders` contains an unreachable path (Windows)". Area: "permissions", "platform-windows". Chinese: "权限", "平台‑Windows". Why: "On Windows, if a trusted folder points to an offline NAS, the CLI freezes before any command runs. This breaks CI pipelines and remote workflows that rely on network‑mounted paths." Chinese: "在 Windows 上，如果受信任文件夹指向离线的 NAS，CLI 会在任何命令运行前冻结。这会破坏依赖网络挂载路径的 CI 管道和远程工作流。"

Reaction: "2 comments, 0 👍". "2 条评论，0 👍".

Row 4: #5855 – "Allow disabling or remapping the Ctrl+L (clear screen) shortcut". Area: "input-keyboard". Chinese: "输入‑键盘". Why: "Accidental Ctrl+L wipes the terminal, losing context. Users want a configurable binding to prevent accidental clears, especially in long interactive sessions." Chinese: "误按 Ctrl+L 会清空终端，失去上下文。用户希望能够自定义绑定以防止误清，特别是在长时间交互会话中。"

Reaction: "0 comments, 0 👍". "0 条评论，0 👍".

Row 5: #5854 – "WSL remote session stays “Thinking” and “Background” after turn ends". Area: "sessions", "platform-windows". Chinese: "会话", "平台‑Windows". Why: "When a Copilot session runs on a remote WSL host, the UI never leaves the “Thinking” state and the background chip persists, confusing users and cluttering the UI." Chinese: "当 Copilot 会话在远程 WSL 主机上运行时，UI 永远不会离开“思考”状态，背景标签卡持续显示，使用户困惑并使界面显得凌乱。"

Reaction: "0 comments, 0 👍". "0 条评论，0 👍".

Row 6: #5853 – "AHP session becomes non‑resumable after `copilot.toolOutputPersistenceFailed` (os error 5)". Area: "sessions", "platform-windows", "tools". Chinese: "会话", "平台‑Windows", "工具". Why: "Tool‑output write failures cause sessions to become unresumable, losing conversation history. This is especially painful for long‑running tasks where continuity is critical." Chinese: "工具输出写入失败会导致会话无法恢复，失去对话历史。对于需要连续性的长时间任务来说，这尤为痛苦。"

Reaction: "0 comments, 0 👍". "0 条评论，0 👍".

Row 7: #5859 – "`/diff` should open the current file in an external editor and return". Area: "triage". Chinese: "分流". Why: "The `/diff` command is great for reviewing changes, but developers often need to edit a file in their preferred editor without leaving Copilot. Adding an “open‑external” flow would streamline the review‑edit loop." Chinese: "`/diff` 命令在审阅变更时非常有用，但开发者经常需要在不离开 Copilot 的情况下使用自己喜欢的编辑器编辑文件。添加“外部打开”流程可以简化审阅‑编辑循环。"

Reaction: "0 comments, 0 👍". "0 条评论，0 👍".

Row 8: #5861 – "Issues Tab missing assigned issues". Area: "triage". Chinese: "分流". Why: "The CLI’s “Issues” tab does not surface issues assigned to the current user, forcing manual GitHub navigation. This undermines the “single‑pane‑of‑glass” promise of the CLI." Chinese: "CLI 的“Issues”选项卡没有显示分配给当前用户的问题，迫使用户手动在 GitHub 上导航。这削弱了 CLI “单窗格”体验的承诺。"

Reaction: "0 comments, 0 👍". "0 条评论，0 👍".

Row 9: #5862 – "Agent gets stuck when building an Automate flow". (Portuguese) . Area: "triage". Chinese: "分流". Why: "Users report the Copilot agent halts mid‑flow creation in Automate, never returning a result. The issue includes a complaint about credit loss, indicating a potential billing/UX gap." Chinese: "用户报告 Copilot 代理在 Automate 中创建流程时中途停止，从未返回结果。该问题还提到配额损失，表明可能存在计费/UX 缺口。"

Reaction: "0 comments, 0 👍". "0 条评论，0 👍".

Row 10: #5858 – "MCP server startup fails with “Shared writer storage I/O failed”". Area: "area:mcp". Chinese: "区域:mcp". Why: "Model‑Context‑Protocol servers fail to start when the underlying storage encounters I/O errors, preventing integration with custom tools." Chinese: "底层存储遇到 I/O 错误时，Model‑Context‑Protocol 服务器无法启动，导致无法集成自定义工具。"

Reaction: "0 comments, 0 👍". "0 条评论，0 👍".

After the table: "**Full links** (replace `<num>` with issue number): `https://github.com/github/copilot-cli/issues/<num>`". Chinese: "**完整链接**（将 `<num>` 替换为问题编号）：`https://github.com/github/copilot-cli/issues/<num>`". Keep as is.

Section 4: "Key PR Progress". Chinese: "关键 PR 进展". Content: "No pull requests were opened, updated, or merged in the last 24 hours." Chinese: "过去 24 小时内没有打开、更新或合并任何拉取请求。"

Section 5: "Hot Discussions". Chinese: "热门讨论". Since omitted, we can just skip. But the instructions say to preserve structure exactly: "Hot Discussions" heading and then "No discussion data was provided for this period – the section is omitted." We can keep it as a note: "暂无讨论数据 – 该部分已省略。" Or we can simply omit the heading. The instruction: "Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji." So we should preserve the heading. So we keep "### 5. Hot Discussions" and then maybe a paragraph: "该时段未提供讨论数据 – 该部分已省略。" Or we can leave it empty. However, preserving structure means include the heading and maybe a note.

Thus:

### 5. Hot Discussions
*暂无讨论数据 – 该部分已省略。*

Or use Chinese: "该时段未提供讨论数据 – 该部分已省略。". Keep it consistent.

Section 6: "Feature Request Trends". Chinese: "功能需求趋势". Table headings: "Theme", "Evidence". We need to translate the table content.

Theme: "Platform‑specific stability on Windows". Chinese: "Windows 平台特定稳定性". Evidence: list of issues numbers and descriptions. We'll translate evidence text.

Row 1: Theme: "Platform‑specific stability on Windows (trusted‑folder hangs, WSL session stalls, PowerShell ConstrainedLanguage compatibility)". Chinese: "Windows 平台特定稳定性（受信任文件夹挂起、WSL 会话卡顿、PowerShell ConstrainedLanguage 兼容性）". Evidence: "Issues #5856, #5854, #5679, #5853". Keep the numbers and translate the issue description but we can keep numbers. The evidence column includes the issue numbers and a brief description. Translate description: "受信任文件夹挂起、WSL 会话卡顿、PowerShell ConstrainedLanguage 兼容性问题". Keep the numbers.

Row 2: Theme: "Cost & credit visibility – users want real‑time AI‑credit consumption in ACP sessions". Chinese: "成本与配额可见性 – 用户希望实时查看 ACP 会话中的 AI 配额消耗". Evidence: "Issue #4363". Keep.

Row 3: Theme: "UI/UX customisation – shortcut rebinding (Ctrl+L), transcript rendering, external editor integration". Chinese: "UI/UX 自定义 – 快捷键重绑定（Ctrl+L）、转录渲染、外部编辑器集成". Evidence: "Issues #5855, #5427, #5859". Keep numbers.

Row 4: Theme: "Session reliability – resumability, error recovery for tool‑output persistence, handling of replay mismatches". Chinese: "会话可靠性 – 可恢复性、工具输出持久化的错误恢复、重放不匹配的处理". Evidence: "Issues #5735, #5853, #5854". Keep numbers.

Row 5: Theme: "Enterprise & security constraints – WDAC/AppLocker compatibility, constrained language mode, permission handling". Chinese: "企业安全约束 – WDAC/AppLocker 兼容性、受约束语言模式、权限处理". Evidence: "Issue #5679, #5856". Keep numbers.

Section 7: "Developer Pain Points". Chinese: "开发者痛点". List items.

1. **Startup crashes on legacy Intel Macs** – a binary incompatibility blocks a non‑trivial user base. Chinese: "旧款 Intel Mac 上的启动崩溃 – 二进制不兼容导致大量用户无法使用。"

2. **Unreachable trusted folders freeze the CLI on Windows** – CI pipelines and network‑mounted drives become unusable. Chinese: "不可达的受信任文件夹导致 Windows 上 CLI 冻结 – CI 管道和网络挂载驱动器无法使用。"

3. **PowerShell ConstrainedLanguage blocks execution** – enterprise security policies cause silent exits or error code 1. Chinese: "PowerShell ConstrainedLanguage 阻止执行 – 企业安全策略导致静默退出或错误代码 1。"

4. **Session state loss** – tool‑output write failures make sessions non‑resumable, losing context. Chinese: "会话状态丢失 – 工具输出写入失败导致会话无法恢复，失去上下文。"

5. **Missing shortcut customisation** – accidental Ctrl+L wipes the terminal, with no way to disable or remap it. Chinese: "缺失快捷键自定义 – 误按 Ctrl+L 清空终端，无法禁用或重新映射。"

6. **Incomplete cost/credit reporting** – teams cannot track AI spend in interactive sessions, limiting budgeting. Chinese: "成本/配额报告不完整 – 团队无法在交互会话中追踪 AI 费用，限制了预算管理。"

7. **MCP server startup reliability** – I/O errors on shared storage prevent custom tool integrations. Chinese: "MCP 服务器启动可靠性 – 共享存储的 I/O 错误阻止自定义工具集成。"

Then concluding paragraph: "These pain points indicate a strong demand for **cross‑platform robustness**, **greater observability (cost, errors)**, and **configurable UI/UX controls**. The community is actively filing issues, and the Copilot CLI team will need to prioritize fixes for the Intel‑Mac and Windows‑trusted‑folder bugs in upcoming releases."

Translate: "这些痛点表明社区对**跨平台健壮性**、**更强的可观测性（成本、错误）**以及**可配置的 UI/UX 控制**有强烈需求。社区正积极提交问题，Copilot CLI 团队需要在后续版本中优先修复 Intel‑Mac 和 Windows‑受信任文件夹的缺陷。"

Now ensure that we keep all markdown formatting, headings with `##`, `###`, bold with `**`, italic with `*`, tables with `|`. Use Chinese punctuation appropriate.

Now check for any leftover English terms that should stay original: GitHub, Copilot CLI, ACP, WSL, NAS, CI, MCP, API, etc. Those can remain as is.

Issue numbers, URLs remain unchanged.

Now produce the final output as a plain markdown with Chinese translation.

Now ensure the output is only the translation. No fences.

We should also preserve the bullet list style under "Feature Request Trends" as a table. Keep table format with header row, alignment row, and content rows.

Now check the original text for any potential issues: The table column alignment row: " | # | Issue | Area | Why it matters | Community reaction |". That row is for markdown table alignment. Should preserve. In Chinese translation we need to replace the header text with Chinese translations, but keep the alignment row unchanged (the dashes). So we will have:

| # | 问题 | 领域 | 为何重要 | 社区反应 |
|---|------|------|----------|----------|

That is the header and the alignment row. Then the rows.

Check the table formatting: It is important to ensure consistent spacing and alignment. The original uses `| # | Issue | Area | Why it matters | Community reaction |` with spaces after each `|`. We'll replicate.

Now for the "Feature Request Trends" table: header row: `| Theme | Evidence |`. Chinese: `| 主题 | 证据 |`. Keep alignment row: `|-------|----------|`.

Now for bullet list under "Developer Pain Points": we need to preserve the numbered list style. In original: "1. **Startup crashes on legacy Intel Macs** – a binary incompatibility blocks a non‑trivial user base." Use Chinese numbering "1.".

Now ensure all markdown bold/italic preserved: `**` for bold. In Chinese we may keep the English terms inside bold.

Now ensure that the Chinese translation uses appropriate punctuation: Chinese full stops "。" after sentences, Chinese commas "，".

Now let's write the final Chinese translation.

We must double-check that we haven't omitted any sections. The original includes:

1. Title
2. Section 1: Today's Highlights
3. Section 2: Releases
4. Section 3: Hot Issues (last 24 h)
5. Section 4: Key PR Progress
6. Section 5: Hot Discussions (with note omitted)
7. Section 6: Feature Request Trends
8. Section 7: Developer Pain Points

We have translated each.

Now we need to ensure the translation is natural technical Chinese, not literal. Let's read through each part:

Title: "GitHub Copilot CLI 社区摘要 – 2026‑12‑27". Good.

Section 1: "今日亮点". Good.

Paragraph: "过去 24 小时没有新版本发布，也没有拉取请求活动，但问题队列依然繁忙，涌现出 10 条未解决问题，涵盖安装失败、特定平台崩溃、UI/UX 请求以及会话管理缺陷。社区讨论最多的问题包括 Intel‑Mac 启动崩溃、Windows Trusted‑Folder 挂起以及缺失的 Ctrl‑L 自定义选项。" Good.

Section 2: "版本发布". Paragraph: "过去 24 小时未发布任何版本。最新的稳定版本仍为 1.0.128（Intel‑Mac 二进制文件目前正在调查中 – 见热问 #5782）。"

Section 3: "热门问题（过去 24 小时）". Table header: "| # | 问题 | 领域 | 为何重要 | 社区反应 |". Good.

Now rows:

Row 1: `| 1 | **#5782** – *Copilot CLI 1.0.128 在 Intel Mac 二进制文件中启动失败* | 安装 | 在老款 Intel MacBook（如 2019 MBP）上，由于线程本地存储错误（`unsupported thread‑local, larger than 4 GB`），用户根本无法启动 CLI。这对 macOS 用户的一个相当大的群体构成了阻碍。 | 4 条评论，1 👍 |`

Row 2: `| 2 | **#4363** – *支持在 `copilot --acp` 中显示会话成本和 AI 配额使用* | 非交互 | ACP 协议已经暴露了 token 计数，但缺少费用/配额数据。添加此功能可以让团队了解使用成本，对企业预算管理至关重要。 | 2 条评论，4 👍 |`

Row 3: `| 3 | **#5856** – *当 `trustedFolders` 包含不可达路径时启动挂起（Windows）* | 权限, 平台‑Windows | 在 Windows 上，如果受信任文件夹指向离线的 NAS，CLI 会在任何命令运行前冻结。这会破坏依赖网络挂载路径的 CI 管道和远程工作流。 | 2 条评论，0 👍 |`

Row 4: `| 4 | **#5855** – *允许禁用或重新映射 Ctrl+L（清屏）快捷键* | 输入‑键盘 | 误按 Ctrl+L 会清空终端，失去上下文。用户希望能够自定义绑定以防止误清，特别是在长时间交互会话中。 | 0 条评论，0 👍 |`

Row 5: `| 5 | **#5854** – *WSL 远程会话在回合结束后仍保持“思考中”和“后台”状态* | 会话, 平台‑Windows | 当 Copilot 会话在远程 WSL 主机上运行时，UI 永远不会离开“思考”状态，背景标签卡持续显示，使用户困惑并使界面显得凌乱。 | 0 条评论，0 👍 |`

Row 6: `| 6 | **#5853** – *`copilot.toolOutputPersistenceFailed`（系统错误 5）后 AHP 会话变为不可恢复* | 会话, 平台‑Windows, 工具 | 工具输出写入失败会导致会话无法恢复，失去对话历史。对于需要连续性的长时间任务来说，这尤为痛苦。 | 0 条评论，0 👍 |`

Row 7: `| 7 | **#5859** – *`/diff` 应在外部编辑器中打开当前文件并返回* | 分流 | `/diff` 命令在审阅变更时非常有用，但开发者经常需要在不离开 Copilot 的情况下使用自己喜欢的编辑器编辑文件。添加“外部打开”流程可以简化审阅‑编辑循环。 | 0 条评论，0 👍 |`

Row 8: `| 8 | **#5861** – *Issues 选项卡缺少分配给自己的问题* | 分流 | CLI 的“Issues”选项卡没有显示分配给当前用户的问题，迫使用户手动在 GitHub 上导航。这削弱了 CLI “单窗格”体验的承诺。 | 0 条评论，0 👍 |`

Row 9: `| 9 | **#5862** – *在构建 Automate 流程时代理卡住*（葡萄牙语） | 分流 | 用户报告 Copilot 代理在 Automate 中创建流程时中途停止，从未返回结果。该问题还提到配额损失，表明可能存在计费/UX 缺口。 | 0 条评论，0 👍 |`

Row 10: `| 10 | **#5858** – *MCP 服务器启动失败，显示“Shared writer storage I/O failed”* | 区域:mcp | 底层存储遇到 I/O 错误时，Model‑Context‑Protocol 服务器无法启动，导致无法集成自定义工具。 | 0 条评论，0 👍 |`

After table: "**完整链接**（将 `<num>` 替换为问题编号）：`https://github.com/github/copilot-cli/issues/<num>`". Good.

Section 4: "关键 PR 进展". Paragraph: "过去 24 小时内没有打开、更新或合并任何拉取请求。"

Section 5: "热门讨论". Paragraph: "该时段未提供讨论数据 – 该部分已省略。" Or "暂无讨论数据 – 该部分已省略。". Use "暂无讨论数据 – 该部分已省略。"

Section 6: "功能需求趋势". Table header: `| 主题 | 证据 |`. Row 1: `| Windows 平台特定稳定性（受信任文件夹挂起、WSL 会话卡顿、PowerShell ConstrainedLanguage 兼容性） | Issues #5856, #5854, #5679, #5853 |`. Row 2: `| 成本与配额可见性 – 用户希望实时查看 ACP 会话中的 AI 配额消耗 | Issue #4363 |`. Row 3: `| UI/UX 自定义 – 快捷键重绑定（Ctrl+L）、转录渲染、外部编辑器集成 | Issues #5855, #5427, #5859 |`. Row 4: `| 会话可靠性 – 可恢复性、工具输出持久化的错误恢复、重放不匹配的处理 | Issues #5735, #5853, #5854 |`. Row 5: `| 企业安全约束 – WDAC/AppLocker 兼容性、受约束语言模式、权限处理 | Issue #5679, #5856 |`.

Section 7: "开发者痛点". Numbered list items as above.

Concluding paragraph: "这些痛点表明社区对**跨平台健壮性**、**更强的可观测性（成本、错误）**以及**可配置的 UI/UX 控制**有强烈需求。社区正积极提交问题，Copilot CLI 团队需要在后续版本中优先修复 Intel‑Mac 和 Windows‑受信任文件夹的缺陷。"

Now check any missing formatting: The heading levels: The original uses "## GitHub Copilot CLI Community Digest – 2026‑12‑27". In Chinese we keep "## GitHub Copilot CLI 社区摘要 – 2026‑12‑27". Then "### 1. Today's Highlights". Use "### 1. 今日亮点". "### 2. Releases" -> "### 2. 版本发布". "### 3. Hot Issues (last 24 h)" -> "### 3. 热门问题（过去 24 小时）". "### 4. Key PR Progress" -> "### 4. 关键 PR 进展". "### 5. Hot Discussions" -> "### 5. 热门讨论". "### 6. Feature Request Trends" -> "### 6. 功能需求趋势". "### 7. Developer Pain Points" -> "### 7. 开发者痛点".

Make sure the heading order matches the original: The original uses "## GitHub Copilot CLI Community Digest – 2026‑12‑27" as the top heading (level 2). Then each section is "### 1. ..." (level 3). The user wants to preserve the structure exactly: the headings must be same level. We'll follow that.

Now ensure that we keep blank lines where appropriate: The original has blank lines before and after headings, but we can preserve typical markdown spacing. The user wants to preserve markdown structure exactly. So we should replicate the original spacing: Typically there is a blank line before heading, then heading line, then blank line, then content. We'll do that.

Let's reconstruct:

```
## GitHub Copilot CLI 社区摘要 – 2026‑12‑27

### 1. 今日亮点

过去 24 小时**没有新版本**发布，也**没有拉取请求活动**，但问题队列依然繁忙，涌现出 **10 条未解决问题**，涵盖安装失败、特定平台崩溃、UI/UX 请求以及会话管理缺陷。社区讨论最多的问题包括 Intel‑Mac 启动崩溃、Windows Trusted‑Folder 挂起以及缺失的 Ctrl‑L 自定义选项。

### 2. 版本发布

过去 24 小时**未发布任何版本**。最新的稳定版本仍为 **1.0.128**（Intel‑Mac 二进制文件目前正在调查中 – 见热问 #5782）。

### 3. 热门问题（过去 24 小时）

| # | 问题 | 领域 | 为何重要 | 社区反应 |
|---|------|------|----------|----------|
| 1 | **#5782** – *Copilot CLI 1.0.128 在 Intel Mac 二进制文件中启动失败* | 安装 | 在老款 Intel MacBook（如 2019 MBP）上，由于线程本地存储错误（`unsupported thread‑local, larger than 4 GB`），用户根本无法启动 CLI。这对 macOS 用户的一个相当大的群体构成了阻碍。 | 4 条评论，1 👍 |
| 2 | **#4363** – *支持在 `copilot --acp` 中显示会话成本和 AI 配额使用* | 非交互 | ACP 协议已经暴露了 token 计数，但缺少费用/配额数据。添加此功能可以让团队了解使用成本，对企业预算管理至关重要。 | 2 条评论，4 👍 |
| 3 | **#5856** – *当 `trustedFolders` 包含不可达路径时启动挂起（Windows）* | 权限, 平台‑Windows | 在 Windows 上，如果受信任文件夹指向离线的 NAS，CLI 会在任何命令运行前冻结。这会破坏依赖网络挂载路径的 CI 管道和远程工作流。 | 2 条评论，0 👍 |
| 4 | **#5855** – *允许禁用或重新映射 Ctrl+L（清屏）快捷键* | 输入‑键盘 | 误按 Ctrl+L 会清空终端，失去上下文。用户希望能够自定义绑定以防止误清，特别是在长时间交互会话中。 | 0 条评论，0 👍 |
| 5 | **#5854** – *WSL 远程会话在回合结束后仍保持“思考中”和“后台”状态* | 会话, 平台‑Windows | 当 Copilot 会话在远程 WSL 主机上运行时，UI 永远不会离开“思考”状态，背景标签卡持续显示，使用户困惑并使界面显得凌乱。 | 0 条评论，0 👍 |
| 6 | **#5853** – *`copilot.toolOutputPersistenceFailed`（系统错误 5）后 AHP 会话变为不可恢复* | 会话, 平台‑Windows, 工具 | 工具输出写入失败会导致会话无法恢复，失去对话历史。对于需要连续性的长时间任务来说，这尤为痛苦。 | 0 条评论，0 👍 |
| 7 | **#5859** – *`/diff` 应在外部编辑器中打开当前文件并返回* | 分流 | `/diff` 命令在审阅变更时非常有用，但开发者经常需要在不离开 Copilot 的情况下使用自己喜欢的编辑器编辑文件。添加“外部打开”流程可以简化审阅‑编辑循环。 | 0 条评论，0 👍 |
| 8 | **#5861** – *Issues 选项卡缺少分配给自己的问题* | 分流 | CLI 的“Issues”选项卡没有显示分配给当前用户的问题，迫使用户手动在 GitHub 上导航。这削弱了 CLI “单窗格”体验的承诺。 | 0 条评论，0 👍 |
| 9 | **#5862** – *在构建 Automate 流程时代理卡住*（葡萄牙语） | 分流 | 用户报告 Copilot 代理在 Automate 中创建流程时中途停止，从未返回结果。该问题还提到配额损失，表明可能存在计费/UX 缺口。 | 0 条评论，0 👍 |
| 10 | **#5858** – *MCP 服务器启动失败，显示“Shared writer storage I/O failed”* | 区域:mcp | 底层存储遇到 I/O 错误时，Model‑Context‑Protocol 服务器无法启动，导致无法集成自定义工具。 | 0 条评论，0 👍 |

**完整链接**（将 `<num>` 替换为问题编号）：`https://github.com/github/copilot-cli/issues/<num>`

### 4. 关键 PR 进展

过去 24 小时内没有打开、更新或合并任何拉取请求。

### 5. 热门讨论

暂无讨论数据 – 该部分已省略。

### 6. 功能需求趋势

| 主题 | 证据 |
|-------|----------|
| Windows 平台特定稳定性（受信任文件夹挂起、WSL 会话卡顿、PowerShell ConstrainedLanguage 兼容性） | Issues #5856, #5854, #5679, #5853 |
| 成本与配额可见性 – 用户希望实时查看 ACP 会话中的 AI 配额消耗 | Issue #4363 |
| UI/UX 自定义 – 快捷键重绑定（Ctrl+L）、转录渲染、外部编辑器集成 | Issues #5855, #5427, #5859 |
| 会话可靠性 – 可恢复性、工具输出持久化的错误恢复、重放不匹配的处理 | Issues #5735, #5853, #5854 |
| 企业安全约束 – WDAC/AppLocker 兼容性、受约束语言模式、权限处理 | Issue #5679, #5856 |

### 7. 开发者痛点

1. **旧款 Intel Mac 上的启动崩溃** – 二进制不兼容导致大量用户无法使用。
2. **不可达的受信任文件夹导致 Windows 上 CLI 冻结** – CI 管道和网络挂载驱动器无法使用。
3. **PowerShell ConstrainedLanguage 阻止执行** – 企业安全策略导致静默退出或错误代码 1。
4. **会话状态丢失** – 工具输出写入失败导致会话无法恢复，失去上下文。
5. **缺失快捷键自定义** – 误按 Ctrl+L 清空终端，无法禁用或重新映射。
6. **成本/配额报告不完整** – 团队无法在交互会话中追踪 AI 费用，限制了预算管理。
7. **MCP 服务器启动可靠性** – 共享存储的 I/O 错误阻止自定义工具集成。

这些痛点表明社区对**跨平台健壮性**、**更强的可观测性（成本、错误）**以及**可配置的 UI/UX 控制**有强烈需求。社区正积极提交问题，Copilot CLI 团队需要在后续版本中优先修复 Intel‑Mac 和 Windows‑受信任文件夹的缺陷。
```

Now ensure everything is correct. The markdown tables use proper alignment. The headings are correct. The bold and italic are preserved.

Potential issues: The Chinese translation of "Full links" should be "完整链接". Good.

Check that the table rows for Hot Issues include the correct number of columns: 5 columns. Yes.

Check that the table for Feature Request Trends has correct column count: 2 columns.

Now check the numbered list: "1. **旧款 Intel Mac 上的启动崩溃** – 二进制不兼容导致大量用户无法使用。" This matches.

Now check that the translation of "PowerShell ConstrainedLanguage blocks execution – enterprise security policies cause silent exits or error code 1." is correct: "PowerShell ConstrainedLanguage 阻止执行 – 企业安全策略导致静默退出或错误代码 1。" Good.

Now check that "Session state loss – tool‑output write failures make sessions non‑resumable, losing context." is "会话状态丢失 – 工具输出写入失败导致会话无法恢复，失去上下文。" Good.

Now "Missing shortcut customisation – accidental Ctrl+L wipes the terminal, with no way to disable or remap it." -> "缺失快捷键自定义 – 误按 Ctrl+L 清空终端，无法禁用或重新映射。" Good.

Now "Incomplete cost/credit reporting – teams cannot track AI spend in interactive sessions, limiting budgeting." -> "成本/配额报告不完整 – 团队无法在交互会话中追踪 AI 费用，限制了预算管理。" Good.

Now "MCP server startup reliability – I/O errors on shared storage prevent custom tool integrations." -> "MCP 服务器启动可靠性 – 共享存储的 I/O 错误阻止自定义工具集成。" Good.

Now check the concluding paragraph: "These pain points indicate a strong demand for **cross‑platform robustness**, **greater observability (cost, errors)**, and **configurable UI/UX controls**. The community is actively filing issues, and the Copilot CLI team will need to prioritize fixes for the Intel‑Mac and Windows‑trusted‑folder bugs in upcoming releases." Translated: "这些痛点表明社区对**跨平台健壮性**、**更强的可观测性（成本、错误）**以及**可配置的 UI/UX 控制**有强烈需求。社区正积极提交问题，Copilot CLI 团队需要在后续版本中优先修复 Intel‑Mac 和 Windows‑受信任文件夹的缺陷。" Good.

Now ensure no English stray words remain. The headings are Chinese. The URLs remain English. The issue numbers remain. The "ACP", "WSL", "NAS", "CI", "MCP", "API", etc. remain as is. The "PowerShell ConstrainedLanguage" is English. That is okay.

Now check the punctuation: Chinese uses full-width punctuation but code segments may be fine. In markdown, we can keep backticks as is.

Now ensure that the table rows for Hot Issues use Chinese punctuation at the end of sentences. For example: "在老款 Intel MacBook（如 2019 MBP）上，由于线程本地存储错误（`unsupported thread‑local, larger than 4 GB`），用户根本无法启动 CLI。这对 macOS 用户的一个相当大的群体构成了阻碍。" There's a period at end. That's okay.

Now check the alignment row for the Hot Issues table: In original, the header row had "Community reaction". We have "社区反应". The alignment row uses "------". That's fine.

Now check the table for Feature Request Trends: we have the header row "主题" and "证据". Good.

Now check the "Key PR Progress" section: "过去 24 小时内没有打开、更新或合并任何拉取请求。" Good.

Now check the "Hot Discussions" note: "暂无讨论数据 – 该部分已省略。" Good.

Now check the translation of "Issues Tab" -> "Issues 选项卡". That is fine.

Now check the translation of "Issues Tab missing assigned issues" -> "Issues 选项卡缺少分配给自己的问题". Good.

Now check the translation of "MCP server startup fails with “Shared writer storage I/O failed”" -> "MCP 服务器启动失败，显示“Shared writer storage I/O failed”". Good.

Now check the translation of "PowerShell ConstrainedLanguage mode (WDAC/AppLocker): wrapper forces exitCode=1 on every succeeding command" is #5679 (closed). Not in our list.

Now check the translation of "PowerShell ConstrainedLanguage blocks execution – enterprise security policies cause silent exits or error code 1." This is #5679, but it's not included in our list; we have a mention in the Feature Request Trends but not in the Hot Issues. That's okay.

Now check the translation of "Copilot app: session on WSL remote host stays on 'Thinking' and 'Background' after the turn ends" -> "WSL 远程会话在回合结束后仍保持“思考中”和“后台”状态". Good.

Now check the translation of "AHP session becomes non-resumable after copilot.toolOutputPersistenceFailed (os error 5)" -> "copilot.toolOutputPersistenceFailed（系统错误 5）后 AHP 会话</think>



</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate an English technical report into Simplified Chinese. Let me carefully translate this while following all the rules specified:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code, project names, issue references verbatim
4. Use natural technical Chinese register

Let me go through the document section by section and translate it.

Title: "OpenCode Community Digest — 2026-12-27" → "OpenCode 社区日报 — 2026-12-27"

Section 1: "Today's Highlights"
- This section talks about cross-platform bug fixes, Rust-based CLI improvements, llmman feature PR, and free tier issues.

Section 2: "Releases"
- opencode-native v0.1.0-preview.10 release info.

Section 3: "Hot Issues" - 10 issues with detailed descriptions.

Section 4: "Key PR Progress" - A table of PRs.

Section 5: "Feature Request Trends"

Section 6: "Developer Pain Points"

Let me translate this carefully, making sure to use appropriate technical Chinese terminology:

- "preview release" → "预览版"
- "terminal client" → "终端客户端"
- "hot issues" → "热门问题" or "高热度 Issue"
- "free tier" → "免费套餐" or "免费层"
- "local model" → "本地模型"
- "TUI" → keep as "TUI"
- "CLI" → keep as "CLI"
- "pull request" → "PR" or "拉取请求"
- "stream handling" → "流式处理"
- "session listing" → "会话列表"
- "stats number formatting" → "统计数据格式化"


- "anthropic stream" → "Anthropic 流"
- "bug fixes" → "错误修复"
- "cross-platform" → "跨平台"
- "Rust-based" → "基于 Rust"
- "local model search and pull provider" → "本地模型搜索与拉取提供商"
- "built-in" → "内置"
- "settings UI" → "设置界面"
- "free tier" → "免费套餐"
- "JSON parsing" → "JSON 解析"
- "API key" → "API 密钥"
- "command-line flag" → "命令行标志"
- "system prompt" → "系统提示词"
- "keep-alive" → "保持连接" or keep "keep-alive"
- "port conflict" → "端口冲突"
- "plugin" → "插件"
- "hot reload" → "热重载"
- "model selection race condition" → "模型选择竞态条件"
- "reproducible builds" → "可重现构建"
- "TypeScript" → keep "TypeScript"
- "WSL" → keep "WSL"
- "Nix" → keep "Nix"
- "HTTP/2" → keep "HTTP/2"
- "HTTP/1.1" → keep "HTTP/1.1"
- "ALPN" → keep "ALPN"
- "TUI" → keep "TUI"
- "Desktop" → keep "Desktop"
- "llmman" → keep "llmman"
- "opencode-native" → keep "opencode-native"
- "opencode/big-pickle" → keep "opencode/big-pickle"
- "opencode-ai" → keep "opencode-ai"
- "ReqwestTransport" → keep "ReqwestTransport"
- "big-pickle" → keep "big-pickle"
- "DeepSeek" → keep "DeepSeek"
- "Anthropic" → keep "Anthropic"
- "Galician" → keep "Galician"
- "GMT/UTC" → keep "GMT/UTC"

I'm working through the glossary of technical terms and their Chinese translations, deciding whether to keep certain brand names and protocol identifiers in English or translate them based on common usage in technical documentation.
</think>


# OpenCode 社区日报 — 2026-12-27

---

## 1. 今日要闻

OpenCode 项目今天迎来了一波跨平台 bug 修复潮，包括多项面向 Windows 会话列表、统计数据格式化以及 Anthropic 流处理的 Rust CLI 改进。一项重要的新功能 PR——**llmman**，一个内置的本地模型搜索与拉取 Provider——进入了评审阶段，将有望简化 TUI 和 Desktop 设置界面中的本地 LLM 管理。与此同时，社区目前最大的痛点依然是**免费套餐**，Issue #59387 已积累超过 530 条评论，大量用户反映无法正常使用服务。

---

## 2. 版本发布

### opencode-native v0.1.0-preview.10
全新的 Rust 终端客户端 `opencode-native` 发布第十个预览版本。该客户端使用与 TUI 相同的 OpenCode 后端服务（下载包中已内置）。CI 在 Linux 和 Windows 上完整验证了测试套件；macOS 覆盖率工作正在进行中。
🔗 https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.10

---

## 3. 热门 Issue

### 1. 🔴 免费套餐服务降级 — #59387
**531 条评论 · Open · 👍 38**

整个仓库中互动量最高的 Issue。用户报告收到 `Free usage exceeded` 错误、消息始终无法重置、完全无法使用 OpenCode Desktop。这实质上是所有免费套餐故障的官方汇总帖——社区将它作为所有免费层问题的集中爆发点。如此大量的反馈表明 OpenCode 正面临影响大量用户的系统性可用性或配额管理问题。
🔗 https://github.com/anomalyco/opencode/issues/59387

### 2. "Upstream response was not valid JSON" 导致会话崩溃 — #76221
**16 条评论 · Closed · 👍 0**

在 Provider 请求过程中，OpenCode 收到非 JSON 格式的上游响应，抛出一个 Provider 错误，但由于未记录 HTTP 状态码或响应体，单纯从日志中无法进行根因分析。已关闭，但日志记录缺口仍是隐患。
🔗 https://github.com/anomalyco/opencode/issues/76221

### 3. Windows 和 Ubuntu 上 /connect 后 API 密钥粘贴失效 — #9922
**15 条评论 · Closed · 👍 4**

在 Windows 和 Ubuntu 上执行 `/connect` 后，Ctrl+V、Ctrl+Shift+V 和右键粘贴均无法在 API 密钥输入框中正常工作。引导流程中也没有任何提示告知用户粘贴方法。这是一个长期存在的用户体验摩擦点，现已得到解决。
🔗 https://github.com/anomalyco/opencode/issues/9922

### 4. 新会话使用了错误的默认模型（opencode/big-pickle）— #66110
**13 条评论 · Open · 👍 5 · 已复现**

在 v2.4.1 中，新会话偶尔会忽略配置的 `model`，回退到 `opencode/big-pickle`，尽管标题正确反映了配置的 `small_model`。这表明模型选择逻辑与标题生成请求之间可能存在竞态条件。
🔗 https://github.com/anomalyco/opencode/issues/66110

### 5. v2 中 `opencode models --refresh` 标志被移除 — #53682
**10 条评论 · Open · 👍 11 · 已复现**

v1 中 `opencode models` 的 `--refresh` 标志（以及 `--verbose`）在 v2 中已无法使用；CLI 目前只接受 `--standalone` 和 `--server`。11 个赞同使其成为赞同数较高的 CLI 退化问题之一。
🔗 https://github.com/anomalyco/opencode/issues/53682

### 6. v2 中 `-m` / `--model` 标志在根命令上被拒绝 — #56218
**9 条评论 · Open · 👍 8**

在 v1 中，`opencode -m provider/model` 可以启动 TUI 并指定特定模型。在 v2 中该命令被拒绝，提示标志无法识别；该标志现在仅存在于子命令上，导致既有的工作流和肌肉记忆被打破。
🔗 https://github.com/anomalyco/opencode/issues/56218

### 7. 跨会话通信功能请求 — #52297
**9 条评论 · Open · 👍 7**

提议跨会话实现聊天和 Agent 别名机制——让一个会话调用或委托给另一个会话。反映出社区对 OpenCode 环境中多 Agent 编排能力的需求日益增长。
🔗 https://github.com/anomalyco/opencode/issues/52297

### 8. 本地插件在重建后卡在过期失败状态 — #60312
**5 条评论 · Open · 👍 0 · 已复现**

使用 `tsc` 重建的 TypeScript 插件会永久卡在"加载失败"状态，抛出 `SyntaxError`，但错误引用的代码在磁盘上已不存在。跨插件位置的并发重载似乎是触发原因。
🔗 https://github.com/anomalyco/opencode/issues/60312

### 9. 中断的会话无限重试进行中的 LLM 请求 — #76138
**2 条评论 · Open · 👍 0 · 已复现（模拟）**

使用本地 OpenAI 兼容 Provider 的会话在请求中途被中断时，会话在数据库中正确标记为 `"outcome":"interrupted"`，但孤立的重复循环会无限期继续——造成资源泄漏和使用体验隐患。
🔗 https://github.com/anomalyco/opencode/issues/76138

### 10. Nix desktop 发布构建因过期的 cargo Git hash 失败 — #72368
**3 条评论 · Open · 👍 0 · 已复现**

发布标签附带的 `Cargo.lock` 中包含 `nix/hashes.json` 中不存在的 git 修订版本，导致 Nix desktop 构建回退到 `lib.fakeHash` 并因固定输出哈希不匹配而失败。这是之前以 `not_planned` 关闭的 Issue 的再次复现，影响 Linux 和 Nix 用户。
🔗 https://github.com/anomalyco/opencode/issues/72368

---

## 4. 重要 PR 进展

| PR | 作者 | 类型 | 概要 |
|---|---|---|---|
| **#75350** | ericcurtin | ✨ Feature | 新增 **llmman** 作为内置本地 Provider，支持通过 `/pull-model`（TUI）和设置 → 模型（Desktop）进行模型搜索和拉取。关闭 #75310 和 #75307。 |
| **#76504** | qupe | 🐛 Fix | 使 Rust Desktop 合成器中的作曲家提示符水平内边距对称。关闭 #74290。 |
| **#76503** | qupe | 🐛 Fix | 在 `DiffDocument.Version()` 中包含布局状态，以支持自定义 diff（`Diff.FromPatch` / `Diff.FromFiles`）。关闭 #76242。 |
| **#76502** | daniel-amekpoagbe | ✨ Feature | 引入写专用（write-only）敏感表单字段用于敏感输入。原型正在等待设计反馈。 |
| **#76500** | rekram1-node | ✨ Feature | 收紧 Code Mode 批处理指导，使模型更积极地合并已知的独立调用（包括工具结果读取）。 |
| **#76497** | BeruCrypt02 | 🐛 Fix | 解析本地工具输入引用，避免命名字符串字段意外要求 freeform 工具返回对象。关闭 #65640。 |
| **#72715** | opencodejr[bot] | 🐛 Fix | 确保会话移动到另一个项目时，其自动化配置随之一同迁移。关闭 #72708。 |
| **#76342** | dearlyzin | 🐛 Fix | 将 DeepSeek 系统更新保留在 user-role 包装层中，以保留其提示词缓存（DeepSeek 在独立 `role: "system"` 消息上重新键控缓存）。关闭 #76312。 |
| **#73378** | jimmyallinai | 🐛 Fix | 从 System32 生成 Windows 会话列表分页器，以修复 TTY 中 `cmd.exe` 作为 shell 时的"参数过多"错误。关闭 #70357。 |
| **#76493** / **#76484** | opencodejr[bot] / Rishav5505 | 🐛 Fix | 修复 `opencode stats` 将接近单位边界的值打印为 `1000k`（应为 `1m`）和 `1000m`（应为 `1b`）的问题，通过正确选择/舍入单位实现。关闭 #76483。 |

**其他亮点：**
- **#76494** 在 `opencode-ai` 的默认 `ReqwestTransport` 上启用 HTTP/2 协商（通过 TLS ALPN，并自动回退到 HTTP/1.1）。
- **#76491 / #76489** 回滚 #75889，恢复 Anthropic Messages 流的 HTTP/1.1 keep-alive。
- **#76490** 修复 GMT/UTC 自动化时间解析，使 `Mon, 01 Feb 2027 14:30:00 GMT` 等时间在非 UTC 时区也能被正确调度。
- **#76487** 确保 Code Mode 工具签名在仅列出 `required` 字段的 `anyOf`/`oneOf` 组中同时显示属性。
- **#66581** 为 v2 添加完整的 Galician（`gl`）本地化。

---

## 5. 功能请求趋势

综合 open Issue 和 PR 中的信号，社区最集中的需求方向有以下四个：

1. **本地模型与自备密钥（BYOK）基础设施。** llmman Provider（#75350）、NVIDIA BYOK 图像模型修复（#76486）以及 `--pull-model` 工作流，都表明对一等本地和自托管模型支持有强烈需求。

2. **CLI 功能对等与 ergonomics。** 恢复 `-m` / `--model` 根命令标志（#56218）、重新添加 `--refresh`（#53682）、修复 stats 输出（#76483），都反映出用户对 v2 CLI 在未提供明确迁移指南的情况下偏离 v1 行为的不满。

3. **多 Agent 与跨会话编排。** 跨会话通信请求（#52297）和子 Agent 权限作用域（#63510）指向社区对 OpenCode 作为多 Agent 协作层的需求日益增长。

4. **免费套餐的可靠性和透明度。** #59387 的压倒性反馈量以及免费访问指示器请求（#76405）表明，用户既需要可靠性提升，也需要在 UI 中看到可见的配额/重置反馈。

---

## 6. 开发者痛点

过去 24-48 小时内最反复出现的困扰集中在：

- **免费套餐不可用** — 绝对的主导主题；用户被锁定且没有明确的重置时间表。
- **Anthropic 流处理损坏** — 一个退化问题（#76488）移除了 HTTP keep-alive，在一天内被捕获并在 TypeScript 和 Rust 两个代码库中同时回滚。
- **Windows 特定 UX 缺口** — API 密钥对话框中的粘贴失效、分页器从错误路径启动、以及 WSL 端口冲突（49374 在 Windows 保留端口范围内），整体表明 Windows 场景测试不足。
- **插件热重载陈旧** — TypeScript 插件热重载使会话处于损坏的"加载失败"状态，阻碍开发者迭代。
- **Nix 构建脆弱性** — 发布标签中 `Cargo.lock` 的过期 git hash 破坏了可重现构建，这是之前被打回的 Issue 的再次出现。
- **模型选择竞态条件** — 新会话有时会静默选择错误的模型，对于有特定 Provider 配置的用户来说这是一个隐蔽但影响重大的可靠性问题。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through it carefully and translate it while following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, code, numbers, dates, issue numbers as-is
4. Keep technical identifiers in English
5. Use natural technical Chinese register

Let me translate section by section:

---

# Pi Community Digest — 2026-12-27

# Pi 社区日报 — 2026-12-27

## Today's Highlights

## 今日要点

The Pi community closes out the year with significant platform improvements across the CLI, Pi Roam, and authentication layers. Three PRs landed addressing session preservation for hibernating hosts, extension event handling, and browser history traversal—demonstrating continued investment in robustness. Meanwhile, the community surfaces critical Windows compatibility concerns and a new OAuth token leakage vulnerability that warrants immediate attention.

Pi 社区在年底迎来了一系列重要的平台改进，涵盖 CLI、Pi Roam 和认证层等核心模块。三个 PR 解决了休眠主机的会话保持、扩展事件处理以及浏览器历史遍历等问题——体现了项目在稳定性方面持续投入。与此同时，社区也曝光了关键的 Windows 兼容性问题，以及一个需要立即处理的新 OAuth 令牌泄露漏洞。

---

## Releases

## 版本发布

No new releases in the last 24 hours.

过去 24 小时内无新版本发布。

---

## Hot Issues

## 热门议题

### 1. [Windows Support Coordination Gap](https://github.com/earendil-works/pi/issues/7547) — Issue #7547

### 1. [Windows 支持协调缺口](https://github.com/earendil-works/pi/issues/7547) — Issue #7547

A long-running meta-issue (106 comments) flags that Windows users face fragmented, poorly documented setup paths. The author argues the project should clarify supported methods versus community-contributed workarounds to focus development energy effectively. **Community reaction**: High engagement from Windows developers; calls for official guidance.

这条长期存在的元议题（106 条评论）指出，Windows 用户面临着文档分散、配置路径不清晰的困境。作者认为项目应该明确区分官方支持的方法与社区贡献的临时方案，以便更有效地集中开发资源。**社区反响**：Windows 开发者参与度高，强烈要求官方指导。

### 2. [Video/Audio in Prompt RPC](https://github.com/earendil-works/pi/issues/3200) — Issue #3200

### 2. [在 Prompt RPC 中支持视频/音频](https://github.com/earendil-works/pi/issues/3200) — Issue #3200

Requests extending the `prompt` RPC command to support video and audio alongside images, enabling multimodal model use (Gemma 4, GPT-4o). Currently only image input is supported. **Community reaction**: 13 👍; strong interest in multimodal workflows.

请求扩展 `prompt` RPC 命令以支持视频和音频输入，与图像一同实现多模态模型调用（如 Gemma 4、GPT-4o）。目前仅支持图像输入。**社区反响**：13 个👍；多模态工作流需求强烈。

### 3. [ChatGPT OAuth 403 Error](https://github.com/earendil-works/pi/issues/10605) — Issue #10605

### 3. [ChatGPT OAuth 403 错误](https://github.com/earendil-works/pi/issues/10605) — Issue #10605

Users with ChatGPT Plus subscriptions encounter `subscription_sharing_user_not_eligible` errors when Pi attempts OAuth. Affects users who expect their personal subscriptions to work. **Community reaction**: 15 comments; users seeking workarounds.

订阅了 ChatGPT Plus 的用户在使用 Pi 进行 OAuth 认证时遇到 `subscription_sharing_user_not_eligible` 错误。这影响了期望使用个人订阅的用户。**社区反响**：15 条评论；用户在寻求临时解决方案。

### 4. [OpenRouter Session ID Missing on Compaction](https://github.com/earendil-works/pi/issues/10022) — Issue #10022

### 4. [OpenRouter 压缩请求缺少 Session ID](https://github.com/earendil-works/pi/issues/10022) — Issue #10022

Compaction and branch-summary requests to OpenRouter omit `x-session-id`, causing session logs to show `session_id: null` and disabling sticky routing. **Community reaction**: 5 comments; impacts analytics and routing reliability.

向 OpenRouter 发送的压缩和分支摘要请求缺少 `x-session-id` 头，导致会话日志中 `session_id: null`，并使 sticky 路由失效。**社区反响**：5 条评论；影响分析功能和路由可靠性。

### 5. [Pi Roam mcp.json: Headers & OAuth Support](https://github.com/earendil-works/pi/issues/13485) — Issue #13485

### 5. [Pi Roam mcp.json：Header 与 OAuth 支持](https://github.com/earendil-works/pi/issues/13485) — Issue #13485

Requests declarative server configuration in Pi Roam's `mcp.json` with support for custom headers (including `!command` tokens) and fixed OAuth clients—aligning Roam's config with the CLI's capabilities. **Community reaction**: 7 comments; enables more flexible deployments.

请求在 Pi Roam 的 `mcp.json` 中添加声明式服务器配置，支持自定义 Header（包括 `!command` 令牌）和固定 OAuth 客户端——使 Roam 配置与 CLI 能力对齐。**社区反响**：7 条评论；支持更灵活的部署方式。

### 6. [OpenAI Codex Sign-In: Wrong Model Listings](https://github.com/earendil-works/pi/issues/12466) — Issue #12466

### 6. [OpenAI Codex 登录：模型列表错误](https://github.com/earendil-works/pi/issues/12466) — Issue #12466

ChatGPT OAuth uses a different model catalog than API keys, causing 36 of 47 listed models to fail on first request. **Community reaction**: 4 comments; user confusion around available models.

ChatGPT OAuth 使用的模型目录与 API Key 不同，导致 47 个列出的模型中有 36 个在首次请求时失败。**社区反响**：4 条评论；用户对可用模型感到困惑。

### 7. [JWT Decode Uses Raw `atob()`](https://github.com/earendil-works/pi/issues/12912) — Issue #12912

### 7. [JWT 解码使用原始 `atob()`](https://github.com/earendil-works/pi/issues/12912) — Issue #12912

Two JWT helpers decode Base64URL UTF-8 payloads with `atob()` instead of proper UTF-8 decoding, potentially mishandling non-ASCII characters. **Status**: Closed.

两个 JWT 辅助函数使用 `atob()` 解码 Base64URL UTF-8 载荷，而非正确的 UTF-8 解码方式，可能导致非 ASCII 字符处理错误。**状态**：已关闭。

### 8. [iOS PWA: Sign-In State Lost](https://github.com/earendil-works/pi/issues/13677) — Issue #13677

### 8. [iOS PWA：登录状态丢失](https://github.com/earendil-works/pi/issues/13677) — Issue #13677

Pi Roam as an installed Home Screen web app (PWA) on iOS loses sign-in state, showing a signed-out screen without interactive controls. **Status**: Closed.

Pi Roam 作为 iOS 上已安装的主屏幕 Web 应用（PWA）会丢失登录状态，显示未登录界面且无交互控件。**状态**：已关闭。

### 9. [Plugin Tab Menu Contributions](https://github.com/earendil-works/pi/issues/13728) — Issue #13728

### 9. [插件标签页菜单扩展](https://github.com/earendil-works/pi/issues/13728) — Issue #13728

Requests ability for Pi Roam plugins to add actions to pane tab menus (right-click and ⋯ menus), enabling richer document management. **Status**: Closed.

请求为 Pi Roam 插件提供在窗格标签页菜单（右键菜单和 ⋯ 菜单）中添加操作的能力，以实现更丰富的文档管理功能。**状态**：已关闭。

### 10. [Private Spaces & Messaging](https://github.com/earendil-works/pi/issues/13725) — Issue #13725

### 10. [私有空间与消息功能](https://github.com/earendil-works/pi/issues/13725) — Issue #13725

Proposes multi-user support: shared deployment with independent personal Pi instances, per-user conversation privacy by default, and messaging features. **Status**: Closed.

提议多用户支持：共享部署下各用户拥有独立个人 Pi 实例，默认对话隐私保护，以及消息功能。**状态**：已关闭。

---

## Key PR Progress

## 重要 PR 进展

### 1. [feat: preserve_session RPC Command](https://github.com/earendil-works/pi/pull/13737) — PR #13737

### 1. [feat：preserve_session RPC 命令](https://github.com/earendil-works/pi/pull/13737) — PR #13737

Adds `preserve_session` RPC command allowing hosts to hibernate idle conversations without extensions losing state. Enables clean hibernate/resume cycles for desktop/server integrations. **Status**: Closed.

新增 `preserve_session` RPC 命令，允许主机在空闲对话休眠时保持扩展状态不丢失。为桌面/服务器集成提供干净的休眠/恢复周期。**状态**：已关闭。

### 2. [fix: emitUserBash Handler Continuation](https://github.com/earendil-works/pi/pull/13703) — PR #13703

### 2. [fix：emitUserBash 处理器后续执行](https://github.com/earendil-works/pi/pull/13703) — PR #13703

Fixes extension handlers so that when a `{ operations }` result overrides execution, later `user_bash` handlers can still inspect the command and optionally provide a `{ result }` block. Previously, the first handler returned early. **Status**: Closed.

修复扩展处理器逻辑：当 `{ operations }` 结果覆盖执行时，后续的 `user_bash` 处理器仍可检查命令并可选地提供 `{ result }` 块。此前首个处理器会提前返回。**状态**：已关闭。

### 3. [fix: Browser History Traversal](https://github.com/earendil-works/pi/pull/13390) — PR #13390

### 3. [fix：浏览器历史遍历](https://github.com/earendil-works/pi/pull/13390) — PR #13390

Resolves a bug where an unanswered browser history traversal on mobile held every subsequent sheet and link, freezing the top bar (menu, account, tabs). **Status**: Closed.

修复移动端一个未响应的浏览器历史遍历会阻塞后续所有面板和链接的 bug，导致顶部栏（菜单、账户、标签）冻结。**状态**：已关闭。

---

## Hot Discussions

## 热门讨论

### Q&A

### 问答

- **[Pi Roam Plugin API: Isolated One-Shot Agent](https://github.com/earendil-works/pi/discussions/13718)** — A developer evaluates running untrusted external chat messages through a fresh, tool-free one-shot agent rather than the main agent. Seeks guidance on supported APIs.

- **[Pi Roam 插件 API：隔离式一次性 Agent](https://github.com/earendil-works/pi/discussions/13718)** — 开发者评估通过全新的无工具一次性 Agent 而非主 Agent 处理不可信的外部聊天消息，寻求有关受支持 API 的指导。

---

## Feature Request Trends

## 功能需求趋势

Analysis of recent issues reveals several convergent themes:

对近期议题的分析揭示了以下几个趋同性主题：

| Theme | Evidence |
|-------|----------|
| **主题** | **证据** |

| **多模态输入扩展** | 视频/音频提示支持 (#3200)；iPad 手写板 (#13724) |
| **多模态输入扩展** | 视频/音频提示支持 (#3200)；iPad 手写板 (#13724) |

| **Enterprise/Multi-User** | Independent personal spaces (#13725); headers & OAuth in mcp.json (#13485) |
| **企业/多用户** | 独立个人空间 (#13725)；mcp.json 中的 header 和 OAuth 支持 (#13485) |

| **Plugin Extensibility** | Tab menu actions (#13728); McpSignInSource contributions (#13719) |
| **插件扩展性** | 标签页菜单操作 (#13728)；McpSignInSource 贡献 (#13719) |

| **Platform Quality** | Windows documentation coordination (#7547); iPad keyboard handling (#13711); iOS PWA fixes (#13677) |
| **平台质量** | Windows 文档协调 (#7547)；iPad 键盘处理 (#13711)；iOS PWA 修复 (#13677) |

| **Provider Catalog Accuracy** | Model listing mismatches (#12466, #13706); Anthropic model discovery (#13733) |
| **供应商目录准确性** | 模型列表不匹配 (#12466, #13706)；Anthropic 模型发现 (#13733) |

---

## Developer Pain Points

## 开发者痛点

1. **Windows Experience is Fragmented**: No clear documentation on supported Windows execution paths creates confusion and support burden.

1. **Windows 体验碎片化**：缺乏对支持的 Windows 执行路径的清晰文档，造成用户困惑和额外的技术支持负担。

2. **OAuth & Subscription Edge Cases**: ChatGPT Plus users encounter 403 errors due to subscription sharing restrictions and catalog mismatches.

2. **OAuth 与订阅边界情况**：ChatGPT Plus 用户因订阅共享限制和目录不匹配而遇到 403 错误。

3. **Session Tracking Gaps**: OpenRouter compaction requests lose session context, breaking analytics and routing.

3. **会话追踪缺口**：OpenRouter 压缩请求丢失会话上下文，破坏分析和路由功能。

4. **JWT/Auth Encoding Bugs**: Raw `atob()` usage risks mishandling UTF-8 payloads in authentication flows.

4. **JWT/认证编码缺陷**：使用原始 `atob()` 存在风险，可能在认证流程中错误处理 UTF-8 载荷。

5. **iOS/iPadOS Platform Gaps**: PWA sign-in state loss, board stroke scrolling conflicts, and keyboard shortcut inconsistencies reduce mobile viability.

5. **iOS/iPadOS 平台缺口**：PWA 登录状态丢失、白板笔触滚动冲突以及键盘快捷键不一致等问题降低了移动端可用性。

6. **Extension Event Chaining**: Prior PRs required fixes to ensure extension handlers chain correctly rather than short-circuiting.

6. **扩展事件链**：此前的 PR 需要修复以确保扩展处理器正确链式执行，而非短路返回。

---

*Generated 2026-12-27 · Source: [earendil-works/pi](https://github.com/earendil-works/pi)*

---

*生成时间 2026-12-27 · 来源：[earendil-works/pi](https://github.com/earendil-works/pi)*</think>



</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate this technical report into Simplified Chinese. Let me translate it carefully while preserving all formatting, links, numbers, and technical terms. I need to maintain the natural Chinese technical register as described in the rules.

Let me go through section by section:

1. Title and date
2. Today's Highlights - summarize the main points
3. Releases - translate the release notes
4. Hot Issues - translate each issue description
5. Key PR Progress - translate each PR description
6. Feature Request Trends - translate the table and text
7. Developer Pain Points - translate each section

Key terms to handle consistently:
- Qwen Code - keep as-is (品牌名)
- CLI, SDK, E2E, CI, TTFT, OOM, ARM64 - keep as-is (standard abbreviations)
- Web Shell - keep as-is or translate as "Web Shell" (product name)
- Managed Agent - keep as-is
- Personal Worker - keep as-is
- breaking change - 技术变更/重大变更
- parallel batch launches - 并行批量启动
- silent failure - 静默失败
- cold-start - 冷启动
- chunked compaction - 分块压缩
- journal lease - 日志租约
- fault-gate - 故障门控
- model pool - 模型池

Let me translate now:
</think>


# Qwen Code 社区日报

## 2026 年 12 月 27 日

---

## 今日要闻

Qwen Code 项目发布了 **v0.32.0**，其中 Serve 组件引入了重大变更——Skills 现在不再每次轮次复制，而是从安装路径运行，从而保留了相对导入和正常的发现机制、权限及钩子。项目仍在持续应对 CI 稳定性问题，主 CI 失败追踪 issue #20732 已累积 315 条评论，开发者们正在寻求解决方案。Web Shell、Managed Agent 和 daemon 组件上线了多项新功能，包括 Personal Worker 目录浏览集成和 Goals 管理增强。

---

## 版本发布

### [v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0) — 正式发布
**重大变更：** Serve 不再在每次轮次复制 Skills，而是从安装路径运行，保留了相对导入和正常的发现机制、权限及钩子。([#22323](https://github.com/QwenLM/qwen-code/issues/22323))

### [v0.32.0-nightly.20261226.5f94f7f4](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0-nightly.20261226.5f94f7f4) — 每日构建版本

### [sdk-typescript-v0.1.62](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.62) — TypeScript SDK
捆绑的 CLI 版本：0.32.0

### [desktop-v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.32.0) — Qwen Code Desktop
包含无需凭证的集成测试 CI 门控改进，以及会话归档的性能边界约束。

---

## 热门 Issue

### 1. [主 CI 失败：Qwen Code CI — 未识别到测试](https://github.com/QwenLM/qwen-code/issues/20732) — 315 条评论
**状态：** 开启 | 优先级：未知 | **重要性：** 这是仓库中活跃度最高的 issue，表明持续存在的 CI 不稳定性正在影响所有开发工作。Bot 生成的 issue 显示状态为临时，等待更新的推送运行验证。

### 2. [E2E 测试失败 — 未识别到测试](https://github.com/QwenLM/qwen-code/issues/20783) — 309 条评论
**状态：** 已关闭 | **重要性：** 端到端测试失败会影响发布信心。高评论数表明需要大量调试工作。

### 3. [Managed Agent 循环验证失败](https://github.com/QwenLM/qwen-code/issues/17734) — 103 条评论
**状态：** 已关闭 | **重要性：** Managed Agent 核心循环验证的回归问题可能影响自主任务执行的可靠性。

### 4. [Managed Agent 门控 — concurrent409Retries 测试失败](https://github.com/QwenLM/qwen-code/issues/21246) — 90 条评论
**状态：** 已关闭 | **重要性：** `ManagedExtensionTransportTest` 中的并发 bug 可能在分布式场景下导致竞态条件。

### 5. [Subagent 并行批量启动静默产生空结果](https://github.com/QwenLM/qwen-code/issues/14410) — 10 条评论
**状态：** 开启 | 优先级：P2 | **重要性：** 关键静默故障模式：并行 subagent 启动后不产生结果、错误或通知。之后执行 `list_agents` 命令会显示空的智能体列表。只有单智能体启动能正常工作。

### 6. [历史记录超过模型窗口时的分块压缩](https://github.com/QwenLM/qwen-code/issues/21805) — 7 条评论
**状态：** 开启 | 优先级：P2 | **重要性：** 功能请求：当冷摘要请求超过模型上下文窗口时进行分阶段历史压缩，以防止截断问题。

### 7. [CI 发布工作区测试分片后性能下降](https://github.com/QwenLM/qwen-code/issues/21506) — 7 条评论
**状态：** 开启 | 优先级：P2 | **重要性：** Release Workspace Tests 从 3 个任务扩展到 9 个后，性能明显下降——CLI 4/4 测试步骤在最近的运行中耗时翻倍以上。

### 8. [恢复阻塞的 Turn 无限保持活跃](https://github.com/QwenLM/qwen-code/issues/22357) — 5 条评论
**状态：** 已关闭 | **重要性：** 当模型完成流式输出但未收到终结性 Turn 事件时，会话可能永久卡住，恢复尝试会在同一日志游标上循环。

### 9. [ACP 子进程在 macOS 上从未收到初始化请求](https://github.com/QwenLM/qwen-code/issues/22610) — 4 条评论
**状态：** 已关闭 | 优先级：P1 | **重要性：** macOS ARM64 用户在非主工作区打开固定会话时会遇到会话加载失败（504 超时），而 CLI serve 则正常工作。

### 10. [Subagent 后台任务通知仅出现在顶层智能体](https://github.com/QwenLM/qwen-code/issues/15748) — 5 条评论
**状态：** 开启 | 优先级：P2 | **重要性：** 后台任务完成后只通知顶层智能体，导致不必要的会话唤醒、困惑或 OOM 崩溃。

---

## 关键 PR 进展

### 1. [feat(web-shell): 从 Managed 收件箱聚焦精确的待处理操作](https://github.com/QwenLM/qwen-code/pull/22673)
通过会话和操作 ID 精确选择来打开 Managed Gateway 收件箱项目，即使所有者已打开也会刷新。

### 2. [feat(managed-agent): Personal Worker 目录浏览器](https://github.com/QwenLM/qwen-code/pull/22632)
将 Personal Worker 设备集成到工作区创建对话框中，允许用户浏览配对设备上的目录，并从本地或远程 worker 中选择。

### 3. [feat(qwen,acp-protocol): Class-E 会话数据扩展方法](https://github.com/QwenLM/qwen-code/pull/22608)
实现分页转录、轮次索引、回滚快照、会话级统计，以及从新内核进行的完整会话更新回放。

### 4. [feat(inbox): 有序模型池和观察模式维护](https://github.com/QwenLM/qwen-code/pull/22643)
添加有序模型池支持及确定性回退、观察模式维护建议，以及用于配置管理的 Web Shell 编辑器。

### 5. [feat(web-shell): 改进 Goals 管理和会话控制](https://github.com/QwenLM/qwen-code/pull/22676)
引入状态分组、搜索、工作区过滤、注意力优先和预算使用量排序，更清晰的 goal 卡片，以及可操作的停止引导。

### 6. [feat(worker,web-shell): worker roots/service CLI 命令](https://github.com/QwenLM/qwen-code/pull/22634)
添加 `qwen worker roots list`、`add` 和 `remove` 命令，以及回环 SSH 隧道配对指南。

### 7. [feat(serve,sdk,web-shell): 诊断视图中的有界 daemon 日志查看器](https://github.com/QwenLM/qwen-code/pull/21206)
Web Shell Daemon 状态诊断视图中新增只读、有界限制的 daemon 日志尾查看器，由专用端点支持。

### 8. [feat(managed-agent): trusted-local 启动验证](https://github.com/QwenLM/qwen-code/pull/22672)
添加可选的 `QWEN_MANAGED_AGENT_SECURITY_PROFILE=trusted-local` 检查，仅允许字面回环地址，排除 Channels 和 Worker Gateway。

### 9. [fix(daemon): 跨恢复持久化 per-session 推理力度](https://github.com/QwenLM/qwen-code/pull/22598)
工作区 daemon 会话现在记录显式推理层级，冷加载/恢复时会根据恢复后的模型检查选择。

### 10. [feat(tasks): 后台 shell 等待及跨关闭保留结果](https://github.com/QwenLM/qwen-code/pull/22147)
区分命令退出、信号和 daemon 关闭场景，现在在任务详情中显示"Signal 15"。

---

## 功能请求趋势

分析 open 状态的 issue 和 PR，揭示以下主导功能方向：

| 主题 | 频率 | 示例 |
|-------|-----------|----------|
| **多智能体编排** | 高 | 并行 subagent 批量启动 (#14410)、后台任务通知 (#15748)、工具发布容量管理 (#14518) |
| **性能优化** | 高 | 子秒级冷启动 TTFT (#22491)、CI 测试并行化 (#21506)、分块压缩 (#21805) |
| **Web Shell 体验** | 高 | Goals 管理 (#22676)、手机视口问题 (#14184)、登录前语言切换 (#22674) |
| **会话弹性** | 中 | 恢复阻塞的 turn (#22357)、会话存储中断处理 (#13413)、日志租约恢复 (#14674) |
| **Personal Workers** | 中 | 目录浏览 (#22632)、worker roots 管理 (#22634)、统一本地/远程工作区 (#22633) |
| **Token 管理** | 中 | 自动压缩 max_tokens bug (#21829)、分块压缩 (#21805) |
| **CI/CD 改进** | 中 | 分层 Java 门控 (#14392)、测试分片优化 (#21506)、无凭证发布 (#18909) |

---

## 开发者痛点

### 1. CI 可靠性危机
仓库显示有 6+ 个活跃的 CI 失败追踪 issue，合计数百条评论。开发者反映：
- 测试以"未识别到测试"失败（难以诊断）
- 不稳定的 E2E 测试阻塞合并
- 分片后发布工作区测试耗时翻倍

### 2. 静默故障模式
多个关键 bug 涉及**静默故障**——操作看似成功但实际产生空结果：
- 并行 subagent 批量启动 (#14410)
- 添加到 settings.json 的拒绝规则被静默忽略 (#22665)
- 跨会话消息重提交 1444 次且无退避 (#14409)

### 3. 会话卡死条件
尽管事件推送请求成功 (#22357) 或存储临时中断 (#13413)，会话仍可能永久卡住，严重影响开发者体验。

### 4. Token/上下文管理边缘情况
- 自动压缩可能导致 `max_tokens=1` 请求 (#21829)
- 历史记录超过模型窗口时需要分块压缩 (#21805)

### 5. 桌面端特有问题
macOS ARM64 用户在非主工作区会遇到会话加载超时 (#22610)，而手机视口用户无法使用添加工作区对话框 (#14184)。

---

*日报基于 github.com/QwenLM/qwen-code 在 2026-12-27 的活动数据生成*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*