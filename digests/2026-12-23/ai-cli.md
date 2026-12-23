# AI CLI 工具社区动态日报 2026-12-23

> 生成时间: 2026-12-23 02:50 UTC | 覆盖工具: 7 个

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

1. Translate all the text content while preserving the Markdown structure exactly
2. Keep all URLs, link targets, code spans, code blocks, numbers, dates, project names, repository slugs, usernames, version tags, file paths, API/config identifiers, and issue/PR references as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me go through section by section carefully.
</think>


# AI 开发者 CLI 工具——跨工具对比报告
**日期：** 2026-12-23 | **范围：** 主要 AI CLI 生态系统的社区活跃度、功能趋同与战略定位

---

## 1. 生态系统总览

AI CLI 工具领域正在进入一个**整合阶段与平台专项化并行的时期**。六款主流工具——Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、OpenCode 和 Qwen Code——在功能面上已基本趋同（会话持久化、MCP 可扩展性、权限系统、远程执行），但在执行策略、目标平台和社区治理上正在显著分化。最值得注意的趋势是**多智能体编排**正在成为核心需求：每款工具的社区都在积极讨论跨智能体交接、会话共享和工作区委托等问题。与此同时，Windows 在所有工具中仍是最成问题的平台——凭证管理、控制台渲染和沙箱隔离失败在每份社区摘要中都有出现。

---

## 2. 活跃度对比

| 工具 | Issues（24h） | PR 合并数（24h） | Discussions | Releases（24h） | 社区活跃度 |
|---|---|---|---|---|---|
| **Claude Code** | 总计 50，约 15 个新提交 | 12 | N/A* | v2.1.356，v2.1.355 | 🔴 高速迭代 |
| **OpenAI Codex** | 总计 50，约 20 个新提交 | ~10 | 8 个活跃 | rust-v0.180.0 稳定版 + 3 个 alpha | 🔴 高速迭代 |
| **Gemini CLI** | 总计 50，约 10 个新提交 | 8 | N/A* | 无 | 🟡 中速 |
| **GitHub Copilot CLI** | 总计 26 | 1 | N/A* | v1.0.130-4/5/6（三版连发） | 🟡 中速 |
| **OpenCode** | 高频（500+ 评论的 issue） | 9+ | 活跃 | v2.6.7 + native 预览版 | 🔴 高速迭代 |
| **Qwen Code** | 总计 50，约 15 个新提交 | 10+ | N/A* | v0.31.0 稳定版 + nightly | 🔴 高速迭代 |

*\*这些仓库使用 Issues 作为主要社区渠道，而非 Discussions。*

### 关键发现

- **Claude Code、OpenCode 和 Qwen Code** 的 PR 合并量最高，反映出活跃的功能开发和社区贡献。
- **GitHub Copilot CLI** 尽管 24 小时内发布了 3 个版本，但 PR 活跃度很低——团队重心放在快速补丁发布而非社区驱动功能开发。
- **Gemini CLI** 没有新版本发布，但 Issue 提交量稳定，表明处于产品稳定期。
- **OpenAI Codex** 是唯一将 Discussions 作为一级社区频道并活跃运营的工具，能获取最丰富的用户工作流定性数据。

---

## 3. 功能趋同方向

以下需求出现在**至少三个工具社区**中，代表行业层面的设计压力：

### 跨智能体交接与编排
| 工具 | 具体需求 |
|---|---|
| **Claude Code** | Remote Control 设备分组，非 fork 子智能体转发时的选择性退出（#118552） |
| **OpenAI Codex** | Claude Code + Codex 组合的自主工程团队（#66591，33 条评论）；Pairloom 交接工具（#69002） |
| **Qwen Code** | 并发下的会话锁定；多租户公平调度（#21906） |
| **OpenCode** | `/goal` 后台任务；远程会话共享 |

**Claude Code ↔ Codex 跨工具工作流**作为 Codex 社区的头号讨论（33 条评论），是一个值得注意的生态系统信号——用户正在组合使用工具，而非选定其一。

### 会话状态与记忆连续性
| 工具 | 具体需求 |
|---|---|
| **Claude Code** | 压缩或 `/clear` 后"变傻"（#70555，21 条评论）；会话恢复时内容丢失（#5817，Copilot CLI 中） |
| **OpenAI Codex** | 恢复会话后 95.6% 的缓存未命中率（#68640）；非缓存请求时会话亲和性丢失 |
| **GitHub Copilot CLI** | 恢复时对话被重新写入 prompt 缓存（#5817）；推理力度重置（#5829） |
| **Gemini CLI** | `--resume` 后产物/计划丢失；任务追踪器消失 |

上下文压缩、会话恢复和长会话性能衰减是**所有工具中排名第一的可靠性投诉**。目前没有任何工具很好地解决了这个问题。

### Windows 平台一致性
| 工具 | 具体问题 |
|---|---|
| **Claude Code** | 控制台窗口闪烁（#14828，71 条评论——按讨论量排名第一） |
| **OpenAI Codex** | MSIX 安装失败（#53132），管理员令牌提升（#46018），更新死循环（#64577） |
| **Gemini CLI** | PTY/子进程回收（#75485），bash 超时追踪（#11613） |
| **GitHub Copilot CLI** | 凭据管理器泛滥（#5591，7 条评论），PowerShell 路径处理 |
| **OpenCode** | PTY 终止时误杀无关回收 PID 进程（#75485） |

Windows 在所有工具中都是问题最多的平台。控制台行为、凭据管理和 Shell 兼容性是持续的痛点，没有哪款工具完全解决过。

### MCP（Model Context Protocol）可靠性
| 工具 | 具体问题 |
|---|---|
| **Claude Code** | MCP 工具输出的误判安全拦截（#117677）；skill 调用失败 |
| **OpenAI Codex** | MCP 审批提示回归（#70070，9 条评论——最新回归）；工具调用 ID 上限从 256B 扩展至 16 KiB 的修复 |
| **Gemini CLI** | Shell 读取权限的执行缺口；跨提供商凭证隔离 |
| **GitHub Copilot CLI** | 重新认证后 MCP 身份保留（#5799）；MCP skill 权限不一致（#5830） |
| **OpenCode** | 外部工具的入站 MCP 客户端访问（#13444，待处理） |

### 推理粒度与成本控制
| 工具 | 具体功能 |
|---|---|
| **OpenAI Codex** | `--effort` 参数控制推理力度、服务层级、审批审查人（#68370，#68378） |
| **GitHub Copilot CLI** | `defaultProvider`/`defaultModel` 配置扩展注册的提供商 |
| **Claude Code** | Git worktree 基准分支选择（#23622，90 👍——本周期最高点赞） |
| **Gemini CLI** | 零依赖 OS 沙箱，通过模型 bash 亲和性实现（#19873） |

---

## 4. 差异化分析

### Claude Code（Anthropic）
**重心：** 开发者体验深度与智能体可靠性  
**目标用户：** 专业开发者、资深用户  
**技术路径：** Hookify 规则系统、Remote Control 多设备多智能体编排、斜杠命令可扩展性  
**差异化：** 最成熟的开发者定制化体系——hookify 规则、自定义斜杠命令和 Remote Control 多设备模型。Worktree 基准分支请求表明其野心已超越单智能体工作流。文档准确性是反复出现的问题（本周期多个 PR 修复 README 漂移）。

### OpenAI Codex（OpenAI）
**重心：** 远程执行、多租户生产级部署、自主智能体  
**目标用户：** 使用 OpenAI 模型的企业团队、CI/CD 流水线、自主智能体  
**技术路径：** Rust 守护进程、面向云原生的会话管理、MCP 一级集成  
**差异化：** 唯一以 Discussion 为一级社区频道的工具，形成最丰富的用户工作流定性数据。最积极推进自主多智能体团队协作。Rust 架构在 PR 中可见性能优化（#21785）。12 月 22 日的 MCP 审批回归（#70070）是需密切关注的关键回归。

### Gemini CLI（Google）
**重心：** 智能体可靠性、沙箱隔离、AST 感知工具设计  
**目标用户：** Google 生态内开发者、安全敏感型用户  
**技术路径：** 零依赖沙箱，通过模型 POSIX 亲和性实现；skill/子智能体系统  
**技术债务：** QuickJS 版 codemode 限制了生产级使用（CPU 预算强制执行、脚本快照化）。迁移至 djs（#12694）是所有工具中最重要的开放架构级 PR。

### GitHub Copilot CLI（GitHub/Microsoft）
**重心：** 紧密的 IDE 集成、Windows 优先体验  
**目标用户：** 已在 GitHub/Microsoft 生态中的开发者  
**技术路径：** PowerShell 核心、Azure DevOps/Entra 集成  
**差异化：** Windows 集成最强，但 Windows 特异性 bug 也最多。24 小时内三版连发（v1.0.130-4/5/6）表明是反应式补丁而非战略性开发。MCP skill 权限模型是所有工具中最复杂的。

### OpenCode（Anomaly / Anthropic 分支）
**重心：** 桌面端体验一致性、可扩展插件生态  
**目标用户：** 偏好 GUI 而非 TUI 的用户、插件开发者  
**技术路径：** 桌面优先，TUI 体验对标；Rust 终端客户端（`opencode-native`）  
**差异化：** 桌面应用体验最成熟。远程 GUI 插件打包（#74201）是生态系统中的架构首创。免费层级 issue（#59387，509 条评论）表明社区正在经历危机——所有工具中单一 issue 评论数最多的。

### Qwen Code（阿里巴巴/通义）
**重心：** 生产托管部署、多租户可扩展性  
**目标用户：** 大规模部署自主智能体的企业团队  
**技术路径：** Java 托管运行时、MySQL 8+ 支持、事件收件箱架构  
**差异化：** 唯一明确面向多租户生产级部署的工具，提供数据库支撑的会话管理。多租户公平调度、负载测试提案和事件收件箱架构代表了最接近生产服务运行时的技术路径。

---

## 5. 社区动能与成熟度

### 高动能
| 工具 | 信号 |
|---|---|
| **OpenCode** | 免费层级危机（#59387）调动大量社区参与；24h 内 9+ 个 PR；Rust 终端客户端以预览版发布 |
| **Claude Code** | 24h 内合并 12 个 PR；文档规范化工作进行中；hookify 开发者工具（#42886）解决了长期困扰的上手难题 |
| **OpenAI Codex** | 8 个活跃讨论；Pairloom/Dockazor 等生态工具涌现；自主工程团队讨论（#66591）已是生态系统级别话题 |
| **Qwen Code** | 10+ 个 PR 且附有可量化的性能数据；多租户公平提案（#21906）体现了生产级思维 |

### 中速动能
| 工具 | 信号 |
|---|---|
| **Gemini CLI** | Issue 提交稳定；djs 迁移（#12694）是高影响力开放 PR；24h 无版本发布，暗示处于稳定期 |
| **GitHub Copilot CLI** | 三版发布但均为补丁级；开放 PR 仅 1 个；相比安装量，社区参与度偏低——可能为内部团队在闭源 PR 中工作 |

### 社区健康预警
| 工具 | 隐患 |
|---|---|
| **Qwen Code** | 三个"未识别测试"CI 失败（400+ 条评论）是贡献者体验的紧急危机 |
| **OpenCode** | 509 条评论的免费层级 issue 摘要中未看到明确解决方案——社区不满情绪正在积累 |
| **Claude Code** | "变傻"问题（#70555）21 条评论，是长会话的根本性问题——用户在绕过它而非使用它 |
| **OpenAI Codex** | 速率限制确定性（#9508）51 条评论，开放超过一年仍无定论 |

---

## 6. 趋势信号

### 🔴 信号一：跨工具组合是下一个前沿
Codex 社区评论最多的讨论（33 条）是关于在自主工程团队中组合使用 Claude Code 和 OpenAI Codex。社区自建工具如交接工具 **Pairloom** 和 **Kith**、上下文压缩工具 **ZipVCC**、多会话管理工具 **Collie** 表明用户正在构建**工具无关的工作流**。目前没有哪家厂商提供一流支持。

### 🔴 信号二：会话连续性是第一可靠性问题
每个工具社区都提到了压缩、恢复或上下文压力后的会话衰减。这不是 bug——而是**模型上下文窗口与长时运行智能体工作流之间的根本性矛盾**。团队正在用外部工具绕过它，而非期待它被修复。第一款可靠解决此问题的工具将获得决定性竞争优势。

### 🟠 信号三：Windows 在所有地方都是二等公民
控制台渲染、凭据管理、Shell 兼容性和更新机制在每款工具上都有不同程度的损坏。考虑到 Windows 占据约 70% 的开发者桌面市场，这是一个巨大的未满足需求。社区的变通文化（如 OpenCode 的 Windows Update Doctor）表明需求远大于供给。

### 🟠 信号四：MCP 正在成熟但权限模型仍不成熟
MCP 的采用正在加速（Codex、Gemini、Copilot CLI、OpenCode 均使用），但权限语义差异巨大。Claude Code 用生物/密码分析安全规则拦截 MCP 工具输出。Gemini 存在权限执行缺口。Copilot CLI 存在 skill 与 MCP 权限不一致问题。在多提供商工作流变得可靠之前，生态系统需要一个**标准化的 MCP 权限模型**。

### 🟡 信号五：生产级多租户部署正在兴起
Qwen Code 的 MySQL 8+ 支持、多租户公平调度、负载测试提案和事件收件箱架构，标志着一个从"AI CLI 作为开发者工具"到"AI CLI 作为生产服务运行时"的转变。这是生态系统中最具技术成熟度的演进方向。

### 🟡 信号六：文档债是反复出现的模式
Claude Code 24 小时内提交了 4 个文档 PR 修复 README 漂移。OpenCode 持续存在 `codemode_shell_timeout` 标志描述错误。这表明**快速功能开发超出了文档维护能力**——在所有工具中都是如此，造成了上手摩擦和用户困惑。

### 🟢 信号七：Rust 架构是新工具的默认选择
OpenCode（opencode-native）和 OpenAI Codex（rust-v*）都在发布 Rust 原生实现。这既是性能选择，也是打包策略——Rust 二进制文件附带 WASM 运行时，减少了 Node.js 依赖开销。

---

*本跨工具对比报告数据来源为 2026-12-23 的 GitHub 社区数据。所有数据取自公开仓库活动。工具按类别分组内字母序排列。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter.

Let me translate section by section:

# Claude Code Skills Community Highlights Report
*Data as of 2026-12-23 | Source: anthropics/skills*

---

## 1. Top Skills Ranking

The following Skills (PRs) have attracted the most community attention through active development, discussion, and engagement:

→ ## 1. 热门 Skills 排名

以下 Skills（Pull Requests）通过活跃的开发、讨论和社区参与获得了最多关注：

| # | PR | Skill | Status | Key Focus |
|---|-----|-------|--------|-----------|
| 1 | [#525](https://github.com/anthropics/skills/pull/525) | **pyxel** | OPEN | Retro game development |
| 2 | [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation** + **quantitative-resume-auditor** | OPEN | Notion task generation + resume analysis |
| 3 | [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor** | OPEN | Smart contract auditing + TON blockchain |


| 4 | [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio** | OPEN | Markdown → MP4 video generation |
| 5 | [#514](https://github.com/anthropics/skills/pull/514) | **document-typography** | OPEN | Typographic quality control |
| 6 | [#1980](https://github.com/anthropics/skills/pull/1980) | **webapp-testing** security fix | OPEN | Command injection prevention |
| 7 |

I'll continue translating the table and remaining sections, focusing on technical Chinese translation while maintaining the document's structure and technical accuracy. I notice the PR #525 involves a skill for retro game development using Pyxel, a Python library. The pull request has been active since March 2026, with updates through December 2026. Key discussions center around 2D game creation, pixel art, sprites, tilemaps, sound, and input timing for retro-style games. The pull request #1245 introduces two innovative skills: a Notion specification-to-implementation transformer and a quantitative resume auditor. These skills aim to bridge workflow gaps between product specifications and task management. The third pull request, #1771, brings a Web3-focused skill for Solidity and Rust smart contract analysis, featuring cryptographic audit proofs and zero-storage Merkle protocol integration on the TON blockchain. Additionally, pull request #1980 addresses a critical command injection vulnerability in the `webapp-testing/scripts/with_server.py` by removing `shell=True` subprocess calls, which posed a potential security risk. 我注意到这里正在讨论社区对特定技能方向的需求趋势。这些需求主要集中在安全与信任、工作流自动化、评估与触发可靠性等方面。

技能需求显示了开发者在安全工具、协作平台和性能优化上的关注点。安全工具如安全修复和命令注入防护，工作流自动化涵盖组织和视频生成，评估工具则聚焦评估脚本和并行处理能力。

跨平台兼容性也成为关键挑战，特别是Windows系统上的性能问题。这些需求反映了技术社区对提升开发工具安全性和灵活性的持续追求。 开发者社区对Skills生态系统的核心需求集中在评估工具可靠性、安全加固以及跨平台工作流集成。他们期望获得针对生产环境优化的Skills，特别是在Web3审计、视频生成和企业文档等实际应用场景中。

技能开发生态呈现多元化和专业化趋势。关键观察包括安全风险的集中关注、评估工具的系统性问题，以及新兴技能类别的出现。跨平台兼容性和信任机制仍是当前技术生态面临的主要挑战。
</think>


# Claude Code Skills 社区亮点报告

*数据截至 2026-12-23 | 数据来源：anthropics/skills*

---

## 1. 热门 Skills 排名

以下 Skills（Pull Requests）通过活跃的开发、讨论和社区参与获得了最多关注：

| # | PR | Skill | Status | 核心方向 |
|---|-----|-------|--------|-----------|
| 1 | [#525](https://github.com/anthropics/skills/pull/525) | **pyxel** | OPEN | 复古游戏开发 |
| 2 | [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation** + **quantitative-resume-auditor** | OPEN | Notion 任务生成 + 简历分析 |
| 3 | [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor** | OPEN | 智能合约审计 + TON 区块链 |
| 4 | [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio** | OPEN | Markdown → MP4 视频生成 |
| 5 | [#514](https://github.com/anthropics/skills/pull/514) | **document-typography** | OPEN | 排版质量控制 |
| 6 | [#1980](https://github.com/anthropics/skills/pull/1980) | **webapp-testing** 安全修复 | OPEN | 命令注入防护 |
| 7 | [#2215](https://github.com/anthropics/skills/pull/2215) | **slack-gif-creator** 修复 | OPEN | NumPy 数组处理 |

**讨论亮点：**

- **#525（pyxel）**：新增一个基于 Python Pyxel 库构建复古游戏的 Skill，涵盖 2D 游戏、像素画、精灵图、瓦片地图、音效和输入时序等内容。2026 年 3 月上线，近期持续更新至 2026 年 12 月。
- **#1245**：提出两个新 Skill——Notion 规范转实现任务转换器，以及简历量化审计器。旨在弥合产品规格与任务管理之间的流程断点。
- **#1771**：引入 Web3 方向的 Skill，对 Solidity/Rust 智能合约进行静态分析，通过零存储 Merkle 协议将加密审计证明锚定到 TON 区块链。
- **#1980**：修复 `webapp-testing/scripts/with_server.py` 中的严重安全漏洞（CWE-78 命令注入），移除 `shell=True` 的子进程调用。

---

## 2. 社区需求趋势

Issues 显示社区在以下 Skill 方向上需求集中：

### 安全与信任
- **[#492](https://github.com/anthropics/skills/issues/492)**（47 条评论）——安全隐患：以 `anthropic/` 命名空间分发的社区 Skills 可能导致信任边界滥用，用户可能误以为这些是官方 Skill 从而授予过高权限。
- **[#1980](https://github.com/anthropics/skills/pull/1980)**——webapp-testing 中的命令注入风险修复。

### 评估与触发可靠性
- **[#556](https://github.com/anthropics/skills/issues/556)**（13 条评论）——`run_eval.py` 对所有查询均产生 0% 触发率，属于基础工具失效。
- **[#1352](https://github.com/anthropics/skills/issues/1352)**（6 条评论）——并行 worker 在技能 UUID 匹配时出现交叉错配，导致触发率假阴性。
- **[#1298](https://github.com/anthropics/skills/pull/1298)**——隔离触发评估逻辑，处理 Windows 和运行时失败场景。

### 工作流自动化
- **[#228](https://github.com/anthropics/skills/issues/228)**（17 条评论）——请求在 Claude.ai 中实现组织级 Skill 共享；目前需要手动下载上传。
- **[#1245](https://github.com/anthropics/skills/pull/1245)**——Notion 规范 → 实现任务流水线。
- **[#1703](https://github.com/anthropics/skills/pull/1703)**——Markdown 生成带配音的专业视频。

### Agent 记忆与状态
- **[#1329](https://github.com/anthropics/skills/issues/1329)**（10 条评论）——提出 `compact-memory` Skill，使用符号化表示法来优化长时间运行 Agent 的状态管理。

### 跨平台兼容性
- **[#1120](https://github.com/anthropics/skills/issues/1120)**（5 条评论）——`xlsx` 在 Windows 上因未做保护的 `socket.AF_UNIX` 访问而崩溃。
- **[#1298](https://github.com/anthropics/skills/pull/1298)**——Windows 特定触发评估修复。

---

## 3. 具备潜力的待上线 Skills

以下活跃 PR 对应的 Skills 具备较高的上线潜力，开发势头积极：

| Skill | PR | 作者 | 最近更新 | 亮点 |
|-------|-----|--------|-------------|---------|
| **pyxel**（复古游戏） | [#525](https://github.com/anthropics/skills/pull/525) | kitao | 2026-12-13 | 成熟，长期审核周期 |
| **md2video-audio**（Markdown→视频） | [#1703](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | 2026-09-15 | 独特的多媒体方向 |
| **proofcore-contract-auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | 2026-09-16 | Web3/去中心化审计细分领域 |
| **document-typography** | [#514](https://github.com/anthropics/skills/pull/514) | PGTBoos | 2026-03-13 | 填补 AI 生成文档质量缺口 |
| **webapp-testing 安全修复** | [#1980](https://github.com/anthropics/skills/pull/1980) | Pcmhacker-piro | 2026-11-01 | 关键安全补丁 |

---

## 4. Skills 生态系统洞察

> **社区最集中的需求在于构建稳健的评估工具链（触发可靠性、跨平台支持），以及安全加固的 Skills 来桥接 AI 工作流与真实生产环境（Web3 审计、视频生成、企业文档）。**

---

## 关键观察

1. **安全是首要关切** —— Issue #492（47 条评论，也是讨论量最多的条目）和 PR #1980 均聚焦安全边界和命令注入风险。

2. **评估工具存在系统性问题** —— 多个 Issues 和 PR 均指出 `run_eval.py` 及触发评估存在静默失败或结果错误的问题，尤其在并行 worker 和 Windows 环境下。

3. **新 Skill 品类涌现** —— 除传统的文档/代码 Skills 外，社区正在推进复古游戏开发（pyxel）、Web3 智能合约审计（proofcore）、多媒体生成（md2video-audio）等方向。

4. **跨平台兼容性问题持续存在** —— Windows 兼容性问题出现在 xlsx、skill-creator 和触发评估等多个模块，表明这仍是待解决的长期挑战。

5. **信任与命名机制存隐患** —— 以 `anthropic/` 命名空间冒充官方 Skills 的问题，凸显了对 Skill 来源验证机制的迫切需求。

---

<think>The user wants me to translate the English technical digest into Simplified Chinese. I need to:

1. Translate all the Chinese content back to Chinese (wait, no - the user is asking me to translate FROM English TO Simplified Chinese)
2. Preserve all Markdown structure
3. Keep URLs, issue numbers, version tags, etc. in their original form
4. Use natural technical Chinese register

Let me translate this carefully:

---

# Claude Code 社区日报 — 2026-12-23

---

## 一、今日要闻

2.1.356 版本发布，包含错误修复与稳定性提升，继续保持快速补丁节奏。社区的关注集中在两个痛点上：Windows 控制台窗口闪烁问题已累计 71 条评论和 39 个 👍，以及一个长期存在的工作状态连续性问题——长会话在上下文压缩或 `/clear` 后会"变傻"。同时，昨天有 12 个文档和插件修复合并，主要来自一位贡献者清理 README 中的错误信息和 hookify 配置问题。

---

## 二、版本发布

| 版本 | 变更说明 |
|------|----------|
| **v2.1.356** | 错误修复与稳定性提升 |
| **v2.1.355** | 错误修复与稳定性提升 |

过去 24 小时内的两个版本均为增量稳定性工作，无文档化变更日志。快速发布节奏表明团队正在积极监控回归问题。

---

## 三、热门 Issue

**#14828 — Windows 控制台窗口闪烁** *(71 条评论, 39 👍)*

Windows 平台上的一个持续性 UI 问题，当 Claude Code 执行工具时控制台窗口会闪烁。按评论数计算这是最活跃的开放 Issue，Windows 平台团队应优先处理。

🔗 https://github.com/anthropics/claude-code/issues/14828

**#23622 — Git Worktree 基础分支选择** *(23 条评论, 90 👍)*

新增功能请求，支持创建 git worktree 时选择基础分支，与 Codex 功能保持一致。获得 90 个 👍，是本快照中支持率最高的增强请求。与竞品工具的工作流一致性是反复出现的话题。

🔗 https://github.com/anthropics/claude-code/issues/23622

**#70555 — 压缩和 /clear 后的工作状态连续性** *(21 条评论)*

长会话在上下文压缩或 `/clear` 后丢失工作状态上下文，导致助手重新推导知识、遗忘进行中的线程、重复工作。这种"变傻"问题对运行扩展会话的高级用户来说是一个根本性的用户体验问题。

🔗 https://github.com/anthropics/claude-code/issues/70555

**#117677 — 基因族谱研究中的 [bio] 防护误报** *(8 条评论, 4 👍)*

Opus 5.5 和 Fable 5.2 错误地将基因族谱研究（县遗嘱认证记录）标记为生物学研究。展示了过度激进的

内容分类如何影响合法的学术工作流。

🔗 https://github.com/anthropics/claude-code/issues/117677

**#115040 — 繁体中文语音输入支持** *(4 条评论, 9 👍)*

Windows 上的语音听写在设置繁体中文（台湾）时仍输出简体中文。繁体中文用户必须手动转换每条听写内容，破坏了语音输入工作流。

🔗 https://github.com/anthropics/claude-code/issues/115040

**#118552 — 子代理非转发选项** *(4 条评论, 2 👍)*

用户希望控制消息是否转发到非 fork 子代理，目前缺乏这种机制。

多代理工作流中产生了不想要的委托行为。

🔗 https://github.com/anthropics/claude-code/issues/118552

**#91620 — Chrome 扩展多配置歧义** *(4 条评论, 3 👍)*

Claude in Chrome 扩展在多个 Chrome 配置中安装时，浏览器条目显示为不透明的"浏览器 1/2/3"，缺少标识信息。用户无法可靠地将项目绑定到特定 Chrome 配置。

🔗 https://github.com/anthropics/claude-code/issues/91620

**#111810 — VS Code 活动会话关闭警告** *(3 条评论, 3 👍)*

VS Code 扩展在 Claude 处于活动状态时缺乏保护机制来防止编辑器或会话标签页关闭，存在进度丢失风险。竞品 AI 编程助手中常见的安

全功能。

🔗 https://github.com/anthropics/claude-code/issues/111810

**#106291 — 线程面板中 Mods ui.render 和命令不可用** *(3 条评论, 5 👍)*

Projects（Beta）中自定义命令在线程会话和线程面板中不可用，打破了依赖自定义 UI 元素进行线程工作流的 mod 功能。

🔗 https://github.com/anthropics/claude-code/issues/106291

**#119776 — Opus 5.6 物理学术语误触发密码分析防护** *(0 条评论)*

Opus 5.6 在理论物理会话中错误地暂停了三次，触发了 `[cryptanalysis]` 防护。

即使工作仅涉及一维磁性的数学推导，这是过度敏感模型防护的又一个案例。

🔗 https://github.com/anthropics/claude-code/issues/119776

---

## 四、关键 PR 进展

**#79150 — 使 code-review README 与当前基于验证的命令保持一致**

修复文档中声称 `/code-review` 管道实现 git blame 分析、置信度评分和配置部分的错误——这些功能已不存在。对新用户引导至关重要。

🔗 https://github.com/anthropics/claude-code/pull/79150

**#79149 — 使 commit-push-pr README 与实际行为保持一致**

文档夸大了 `/commit-push-pr` 的功能。

它仅注入 `git status`、`git diff HEAD` 和分支名称，没有完整的历史分析或测试计划清单。README 现在与实际行为一致。

🔗 https://github.com/anthropics/claude-code/pull/79149

**#79148 — 为 hookify 示例规则文件名添加前缀**

hookify 加载器只能发现匹配 `.claude/hookify.*.local.md` 的规则，但所有附带示例都缺少必需的前缀。遵循文档的用户无法激活规则。

🔗 https://github.com/anthropics/claude-code/pull/79148

**#79140 — 使用 disable-model-invocation 处理 Ralph-Wiggum 命令**

`/ralph-loop` 和 `/ralph-interrupt` 依赖 `hide-from-slash-command-tool` 属性来隐藏命令，但 hookify 加载器不会读取该属性。这导致模型能够调用这些命令并触发无限循环。现在使用正确的 `disable-model-invocation` 键来处理。

🔗 https://github.com/anthropics/claude-code/pull/79140

**#79139 — 将 pr-review-toolkit 指向仓库内的 agents 目录**

贡献部分引用了 `claude-cli-internal`，这是一个公共贡献者无法访问的私有仓库。更新为指向开放的 `plugins/pr-review-toolkit` 目录。

🔗 https://github.com/anthropics/claude-code/pull/79139

**#79131 — 修复 validate-settings.sh 在无匹配 frontmatter 时退出的问题**

`validate-settings.sh` 在没有 frontmatter 键匹配其小写模式时以 exit 1 异常中止且无诊断信息，这是由于 `set -euo pipefail` 的严格错误处理导致配置调试困难。

🔗 https://github.com/anthropics/claude-code/pull/79131

**#54429 — 在版本化缓存解析中移除 hookify.* 导入前缀**

Hookify 的源脚本使用 `from hookify.core.X` 导入，但由于缺少 `hookify/` 包装目录，导入无法正确解析。通过移除导入前缀来修复版本化缓存中的路径问题。

🔗 https://github.com/anthropics/claude-code/pull/54429

**#54424 — 在清单中记录 repository 字段为纯字符串类型**

清单引用声称 `repository` 接受字符串和对象两种格式，但运行时模式仅支持字符串。对象输入在插件安装期间静默失败。

🔗 https://github.com/anthropics/claude-code/pull/54424

**#54103 — 在 commit-push-pr allowed-tools 中覆盖所有 Bash 调用**

`git diff HEAD`、`git branch --show-current`、`git checkout -b` 和 `git switch -c` 未被 `/commit-push-pr` 的 allowed-tools 覆盖，在严格权限下导致中间流程提示或失败。

🔗 https://github.com/anthropics/claude-code/pull/54103

**#42886 — 添加 hookify:doctor 和 hookify:test 命令**

新增 `/hookify:doctor` 来验证规则文件，以及 `/hookify:test` 来在实时会话前回放规则并测试样本输入。这解决了调试 hookify 规则缺乏官方方法的问题。

🔗 https://github.com/anthropics/claude-code/pull/42886

---

## 五、功能请求趋势

**多平台语音与输入改进**
- 繁体中文听写输出 (#115040)
- 宏键盘 F13–F24 按键支持 (#112279)
- iOS 上活动工作中的语音输入按钮行为 (#119800)

**Git 工作流增强**
- worktree 创建时的基础分支选择 (#23622) — 最高点赞数

**长会话记忆与连续性**
- 在上下文压缩和 `/clear` 中保持状态 (#70555) — 持续性痛点
- Artifact 评论审批疲劳 (#116187)

**远程与多设备工作流**
- Remote Control 设备分组/命名 (#111153)
- 跨设备权限通知传递 (#119801)
- 云会话列表 JSON 导出 (#102922)

**插件与 Mod 系统**
- 线程上下文中的 UI 渲染 (#106291)
- 桌面端 Projects 视图中的 Mod 主题支持 (#111224)
- Gmail 连接器别名选择 (#112221)

---

## 六、开发者痛点

| 痛点 | 频率 | 描述 |
|------|------|------|
| **Windows 控制台闪烁** | 高 | 工具执行触发视觉干扰；按评论数排名第一 |
| **模型防护误报** | 反复出现 | 密码分析和生物学分类器在合法学术/技术工作中错误触发 (#117677, #119776, #119797) |
| **文档漂移** | 高 | 本周期多个 PR 修复了偏离实际命令行为的 README 声明 |
| **Hookify 规则发现失败** | 持续 | 示例文件名缺少必需前缀时静默失败 |
| **VS Code 扩展 UX 缺陷** | 中等 | 活动 Claude 工作期间关闭时无警告；思维块展开错误 |
| **严格模式工具覆盖** | 反复出现 | `/commit-push-pr` 等命令缺乏完整工具覆盖，在严格权限下中途提示 |
| **跨设备权限 UX** | 新兴 | Remote Control 提示仅出现在主机端，需要物理在场 |
| **长会话降级** | 长期性 | 上下文压缩或 `/clear` 后"变傻"且无恢复机制 |

---

*日报数据来源于 GitHub [anthropics/claude-code](https://github.com/anthropics/claude-code) 仓库，采集日期 2026-12-23。*</think>



</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Preserve the Markdown structure exactly
3. Keep all URLs, link targets, code spans, code blocks, numbers, dates, version tags, file paths, API/config identifiers as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

**Title and date:**
OpenAI Codex Community Digest
日期：2026年12月23日
Repository: openai/codex

**Section 1: Today's Highlights**
The Codex team shipped rust-v0.180.0, introducing granular reasoning effort control via --effort flags in codex exec and codex review, plus new options for service tier, approval reviewer, web search, and memory read configuration. A new regression surfaced in the MCP GitHub connector (#70070) causing repeated approval prompts for routine actions—users report this broke unattended workflows on December 22. Meanwhile, the community continues to see high engagement around cross-agent workflows, with multiple tools emerging for Claude Code ↔ Codex handoffs.

Codex 团队发布了 rust-v0.180.0，引入了细粒度的推理强度控制功能，通过 codex exec 和 codex review 中的 --effort 参数实现，同时新增了服务层级、审批审核人、网络搜索和记忆读取的直接配置选项。MCP GitHub 连接器中出现了新的回归问题（#70070），导致常规操作也会触发重复审批提示——用户反映这破坏了 12 月 22 日的无值守工作流。与此同时，社区对跨 Agent 工作流的关注度持续高涨，Claude Code ↔ Codex 交接相关的工具正在大量涌现。

**Section 2: Releases**

### rust-v0.180.0 (Stable)
- **--effort flag for codex exec and codex review** — Set reasoning effort levels directly from CLI commands


- **Local run verbosity controls** — New --verbosity and --reasoning-summary options for local executions
- **Service tier & approval controls** — Direct CLI configuration for service tier, approval reviewer, web search, and memory reads
- *(PRs: #68370, #68374, #68378)*

新增本地运行详细程度控制选项，通过 --verbosity 和 --reasoning-summary 参数管理执行输出。同时提供直接的服务层级和审批控制配置，包括审批审核人、网络搜索和记忆读取的设置。（相关 PR：#68370、#68374、#68378）

### rust-v0.181.0-alpha.3 / .2 / .1
Pre-release testing versions for the next major iteration. Alpha channel subscribers can verify compatibility with existing workflows.

这些是下一个主要版本的预发布测试版本。Alpha 通道订阅者可以验证与现有工作流的兼容性。

**Release links:**
- [v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
- [v0.181.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.3)

**Section 3: Hot Issues**

| # | Title | Comments | Why It Matters |
|---|-------|----------|----------------|
| **#9508** | [Make Weekly Limit Reset Deterministic](https://github.com/openai/codex/issues/9508) | 51 | Long-standing pain point: users can't predict when their quota resets, disrupting CI/CD planning and team workflows. 36 👍 signal strong demand. |
| **#30043** | [macOS GUI Apps Crash with SIGABRT at `_RegisterApplication`](https://github.com/openai/codex/issues/30043) | 41 | Sandbox isolation breaks GUI app launches (Chrome, LibreOffice). Impacts developers testing macOS integrations. |
| **#53132** | [Windows 11 MSIX Installation Fails 0x80073CF6](https://github.com/openai/codex/issues/53132) | 25 | Stale packaged service registration blocks fresh installs on Windows 11—a blocker for new users. |
| **#68640** | [Persistent Caching: 95.6% Uncached Input on Resumed Sessions](https://github.com/openai/codex/issues/68640) | 14 | Massive cache inefficiency drives unexpected usage depletion. Affects users relying on conversation continuity. |
| **#68982** | [HTTP-409 ChatGPT Workspace Unavailable](https://github.com/openai/codex/issues/68982) | 13 | Tool calls fail with workspace errors on Windows 11 26H2, blocking automation workflows. |
| **#53251** | [Windows Desktop Sidebar Loses Local Projects After Update](https://github.com/openai/codex/issues/53251) | 11 | Post-update project grouping disappears; data intact but UI broken. Frustrating for project-based workflows. |
| **#70070** | **[Regression] MCP Approval Prompts for Routine Actions (Dec 22)](https://github.com/openai/codex/issues/70070)** | 9 | **Fresh regression**: Both custom MCP and official GitHub connector now require repeated approvals, breaking unattended Dots. |
| **#35657** | [Account Switching Shows Previous Account's Projects](https://github.com/openai/codex/issues/35657) | 8 | Auth/session leak: switching accounts retains previous user's project context—a data privacy concern. |
| **#43632** | [Scheduled Heartbeat Answers Wrong Request in Long Thread](https://github.com/openai/codex/issues/43632) | 7 | Automation fires correctly but executes the wrong task—silent data corruption in scheduled workflows. |
| **#69808** | [Rapid Usage Depletion: 100%→0% in 34 Minutes](https://github.com/openai/codex/issues/69808) | 7 | Another usage tracking anomaly; users report losing quota faster than actual API consumption. |

**关键 PR 进展**

| # | Title | Impact |
|---|-------|--------|
| **#70212** | [Preview Cloud Reply Files in TUI Sidebar](https://github.com/openai/codex/pull/70212) | Resolves file link context mismatch when opening replies from a different cloud computer than the active one. |
| **#70189** | [Fix Elevated Windows Sandbox Runner Over SSH](https://github.com/openai/codex/pull/70189) | Grants logon SID permissions for headless runners; fixes `USER32` initialization failures in SSH sessions. |
| **#70179** | [Allow Tool Call IDs Up to 16 KiB in Code Mode](https://github.com/openai/codex/pull/70179) | Increases gRPC tool call ID limit from 256 bytes to 16 KiB, preventing truncation of long provider-issued IDs. |
| **#70175** | [Timeout Stalled Directory Walks During Skill Discovery](https://github.com/openai/codex/pull/70175) | 60-second timeout prevents indefinite hangs on bad filesystems; healthy skills load reliably now. |
| **#70174** | [Use Process Window Station for Windows Sandbox Desktops](https://github.com/openai/codex/pull/70174) | Queries current window station dynamically instead of hardcoding `WinSta0`—fixes SSH session sandboxing. |
| **#70172** | [Read MCP Resource Links Using Returned Account](https://github.com/openai/codex/pull/70172) | Annotates resource URIs with account context, enabling correct auth when two accounts share identical URIs. |
| **#70171** | [Refresh Local Model Catalog on Client Reconnect](https://github.com/openai/codex/pull/70171) | Invalidates stale `model/list` cache when connections initialize; picks up `model_catalog_json` changes. |
| **#70158** | [Allow Opting Out of MCP Argument Truncation](https://github.com/openai/codex/pull/70158) | Adds `features.truncate_mcp_arguments` flag; large tool arguments now preserved in paginated history. |
| **#70157** | [Stage Remote Plugins Within Each Marketplace](https://github.com/openai/codex/pull/70157) | Avoids cross-filesystem renames by staging plugins per marketplace; resolves plugin installation failures. |
| **#70165** | [Use Local TUI Settings for MCP HTTP Clients](https://github.com/openai/codex/pull/70165) | Builds HTTP clients from `LocalSettings` with sensitive header protection; aligns MCP behavior with app network policy. |

**热点讨论**

### Ideas & Proposals
| # | Title | Summary |
|---|-------|---------|
| **#66048** | [Autonomous GUI Testing & Claude Comparison](https://github.com/openai/codex/discussions/66048) | Proposes automated GUI testing integration and structured comparison with Claude for regression detection. |
| **#69161** | [Cross-Tool Config Protection & Content-Hashed Project Trust](https://github.com/openai/codex/discussions/69161) | Suggests hardening `.codex/config.toml` with content hashing and cross-tool protection beyond current `PROTECTED_METADATA_PATH_NAMES`. |
| **#70184** | [Developer Contributor Program: Extended Usage for Evaluations](https://github.com/openai/codex/discussions/70184) | Proposes tiered usage grants in exchange for structured real-world feedback from complex project developers. |

### Q&A
| # | Title | Summary |
|---|-------|---------|
| **#66591** | [Building a Reliable Autonomous Engineering Team with Claude Code + Codex](https://github.com/openai/codex/discussions/66591) | 33 comments—community's top discussion. Architecting coordinated multi-agent teams with distinct responsibilities and handoff protocols. |
| **#67362** | [GPT-6.3 Astra: 12,224 Input Tokens Every Time](https://github.com/openai/codex/discussions/67362) | User debugging persistent token overhead; community investigating context tax patterns. |

### Show & Tell
| # | Title | Summary |
|---|-------|---------|
| **#68900** | [Dockazor: Multi-Agent Parallel Desktop App](https://github.com/openai/codex/discussions/68900) | Built with Claude (73.4%) + Codex (14.6%); uses both agents in parallel workflows. |
| **#69002** | [Pairloom: Claude→Codex Handoff in One MCP Call](https://github.com/openai/codex/discussions/69002) | Tool enabling seamless single-turn handoffs between Claude Code and Codex sessions. |
| **#69517** | [FordyCrew: Route Slack/Discord to Separate Codex Sessions](https://github.com/openai/codex/discussions/69517) | Routes conversation threads to dedicated project sessions automatically. |
| **#70148** | [ZipVCC: 99% Faster Compaction with Local Retrieval](https://github.com/openai/codex/discussions/70148) | Preserves conversation context locally instead of model summarization; dramatically reduces compaction overhead. |
| **#70211** | [Windows Update Doctor: Fixes "Update → Exit → Same Version" Loop](https://github.com/openai/codex/discussions/70211) | Community-built fix for the persistent Windows update failure (#70063); addresses MSIX reinstallation issues. |

**Feature Request Trends**

| Theme | Evidence | Priority |
|-------|----------|----------|
| **Rate limit transparency** | #9508 (51 comments), #69808, #67988, #65529 | 🔴 Critical |
| **Cross-platform parity** | #53251, #70078, #70063, #68824, #43632 | 🔴 High |
| **MCP reliability** | #70070, #29582, #56300, #70172 | 🔴 High |
| **Session persistence** | #66569, #67763, #67430, #67149 | 🟡 Medium |
| **Granular reasoning controls** | #40071, #17536 (implemented), #44463 | 🟡 Medium |
| **Handoff tooling** | #67862, #69002, #69423, #70206, #70210 | 🟢 Growing |

**Developer Pain Points**

1. **Unpredictable quota depletion** — Users report 100%→0% in under an hour with no explanation. Cache inefficiency (#68640, #61757) compounds the problem; users need per-request attribution and deterministic reset windows.

2. **Windows update & installation fragility** — MSIX failures, update loops, and elevated admin token issues make Windows a second-class experience. The community has started building workaround tools (#70211).

3. **MCP approval fatigue** — The December 22 regression (#70070) surfaced a deeper issue: approval prompts for routine read-only actions erode trust in unattended automation.

4. **Cross-agent handoff friction** — The emerging Claude Code ↔ Codex ecosystem lacks standard protocols. Developers are building ad-hoc solutions (Pairloom, Kith, Agent Canvas), signaling demand for first-class support.

5. **macOS sandbox limitations** — GUI apps aborting in sandboxes (#30043) block developers testing macOS-specific integrations; headless CI pipelines face similar constraints.

*Generated: 2026-12-23 | Data source: [github.com/openai/codex](https://github.com/openai/codex)*

I should now translate the entire document into Simplified Chinese while preserving all formatting, links, and code elements exactly as they are.

Key terms to translate:
- OpenAI Codex Community Digest → OpenAI Codex 社区周刊
- Today's Highlights → 今日要闻
- Releases → 版本发布
- Stable → 稳定版
- Alpha → Alpha 测试版
- Hot Issues → 热门问题
- Key PR Progress → 重要 PR 进展
- Hot Discussions → 热门讨论
- Ideas & Proposals → 创意与提案
- Q&A → 问答
- Show & Tell → 作品展示
- Feature Request Trends → 功能需求趋势
- Developer Pain Points → 开发者痛点
- Preview Cloud Reply Files in TUI Sidebar → 在 TUI 侧边栏中预览云端回复文件
- Fix Elevated Windows Sandbox Runner Over SSH → 修复 SSH 远程执行时的提权 Windows 沙箱运行器
- Allow Tool Call IDs Up to 16 KiB in Code Mode → 在代码模式下允许工具调用 ID 长达 16 KiB
- Timeout Stalled Directory Walks During Skill Discovery → 为技能发现中的卡顿目录遍历设置超时
- Use Process Window Station for Windows Sandbox Desktops → 为 Windows 沙箱桌面使用进程窗口站
- Read MCP Resource Links Using Returned Account → 使用返回的账户读取 MCP 资源链接
- Refresh Local Model Catalog on Client Reconnect → 客户端重连时刷新本地模型目录
- Allow Opting Out of MCP Argument Truncation → 允许退出 MCP 参数截断
- Stage Remote Plugins Within Each Marketplace → 在各市场内暂存远程插件
- Use Local TUI Settings for MCP HTTP Clients → 为 MCP HTTP 客户端使用本地 TUI 设置
- Autonomous GUI Testing & Claude Comparison → 自主 GUI 测试与 Claude 对比
- Cross-Tool Config Protection & Content-Hashed Project Trust → 跨工具配置保护与内容哈希项目信任
- Developer Contributor Program: Extended Usage for Evaluations → 开发者贡献者计划：用于评估的延长使用额度
- Building a Reliable Autonomous Engineering Team with Claude Code + Codex → 使用 Claude Code + Codex 构建可靠

的自主工程团队
- GPT-6.3 Astra: 12,224 Input Tokens Every Time → GPT-6.3 Astra：每次 12,224 个输入 Token
- Dockazor: Multi-Agent Parallel Desktop App → Dockazor：多 Agent 并行桌面应用
- Pairloom: Claude→Codex Handoff in One MCP Call → Pairloom：一次 MCP 调用完成 Claude→Codex 交接
- FordyCrew: Route Slack/Discord to Separate Codex Sessions → FordyCrew：将 Slack/Discord 路由到独立的 Codex 会话
- ZipVCC: 99% Faster Compaction with Local Retrieval → ZipVCC：本地检索实现 99% 更快的压缩
- Windows Update Doctor: Fixes "Update → Exit → Same Version" Loop → Windows Update Doctor：修复"更新→退出→同版本"循环
- Rate limit transparency → 速率限制透明度
- Cross-platform parity → 跨平台一致性
- MCP reliability → MCP 可靠性
- Session persistence → 会话持久化
- Granular reasoning controls → 细粒度推理控制
- Handoff tooling → 交接工具链
- Unpredictable quota depletion → 配额消耗不可预测
- Windows update & installation fragility → Windows 更新与安装脆弱性
- MCP approval fatigue → MCP 审批疲劳
- Cross-agent handoff friction → 跨 Agent 交接摩擦
- macOS sandbox limitations → macOS 沙箱限制
- Weekly Limit Reset Deterministic → 每周限额重置的确定性
- macOS GUI Apps Crash with SIGABRT at `_RegisterApplication` → macOS GUI 应用在 `_RegisterApplication` 处以 SIGABRT 崩溃
- Windows 11 MSIX Installation Fails 0x80073CF6 → Windows 11 MSIX 安装失败 0x80073CF6
- Persistent Caching: 95.6% Uncached Input on Resumed Sessions → 持久化缓存：恢复会话中 95.6% 的输入未被缓存
- HTTP-409 ChatGPT Workspace Unavailable → HTTP-409 ChatGPT 工作区不可用
- Windows Desktop Sidebar Loses Local Projects After Update → Windows 桌面侧边栏更新后丢失本地项目
- [Regression] MCP Approval Prompts for Routine Actions (Dec 22) → [回归] MCP 对常规操作重复弹出审批提示（12 月 22 日）
- Account Switching Shows Previous Account's Projects → 切换账户后仍显示前一个账户的项目
- Scheduled Heartbeat Answers Wrong Request in Long Thread → 定时心跳在长对话线程中响应错误请求
- Rapid Usage Depletion: 100%→0% in 34 Minutes → 用量快速耗尽：34 分钟内从 100% 降至 0%
- Why It Matters → 为何重要
- Impact → 影响
- Summary → 摘要
- Theme → 主题
- Evidence → 证据
- Priority → 优先级
- Comments → 评论数
- Critical → 紧急
- High → 高
- Medium → 中
- Growing → 增长中

---

Now let me write the full translation:
</think>


# OpenAI Codex 社区周刊

**日期：** 2026 年 12 月 23 日  
**仓库：** [openai/codex](https://github.com/openai/codex)

---

## 1. 今日要闻

Codex 团队发布了 **rust-v0.180.0**，引入了细粒度的推理强度控制功能，通过 `codex exec` 和 `codex review` 中的 `--effort` 参数实现，同时新增了服务层级、审批审核人、网络搜索和记忆读取的直接配置选项。MCP GitHub 连接器中出现了新的回归问题（#70070），导致常规操作也会触发重复审批提示——用户反映这破坏了 12 月 22 日的无值守工作流。与此同时，社区对跨 Agent 工作流的关注度持续高涨，Claude Code ↔ Codex 交接相关的工具正在大量涌现。

---

## 2. 版本发布

### rust-v0.180.0（稳定版）
- **`--effort` 参数适用于 `codex exec` 和 `codex review`** — 直接从 CLI 命令设置推理强度级别
- **本地运行详细程度控制** — 新增 `--verbosity` 和 `--reasoning-summary` 选项用于本地执行
- **服务层级与审批控制** — 支持通过 CLI 直接配置服务层级、审批审核人、网络搜索和记忆读取
- *（相关 PR：#68370、#68374、#68378）*

### rust-v0.181.0-alpha.3 / .2 / .1
下一个主要版本的预发布测试版本。Alpha 通道订阅者可验证与现有工作流的兼容性。

**版本链接：**
- [v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
- [v0.181.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.3)

---

## 3. 热门问题

| # | 标题 | 评论数 | 为何重要 |
|---|-------|----------|----------|
| **#9508** | [让每周限额重置时间可预测](https://github.com/openai/codex/issues/9508) | 51 | 长期痛点：用户无法预知配额重置时间，打乱了 CI/CD 规划和团队工作流。36 个 👍 表明需求强烈。 |
| **#30043** | [macOS GUI 应用在 `_RegisterApplication` 处以 SIGABRT 崩溃](https://github.com/openai/codex/issues/30043) | 41 | 沙箱隔离导致 GUI 应用启动失败（Chrome、LibreOffice）。影响测试 macOS 集成的开发者。 |
| **#53132** | [Windows 11 MSIX 安装失败 0x80073CF6](https://github.com/openai/codex/issues/53132) | 25 | 过时的打包服务注册阻止了 Windows 11 的全新安装——新用户的入门障碍。 |
| **#68640** | [持久化缓存：恢复会话中 95.6% 输入未被缓存](https://github.com/openai/codex/issues/68640) | 14 | 严重的缓存低效导致意外用量消耗。影响依赖对话连续性的用户。 |
| **#68982** | [HTTP-409 ChatGPT 工作区不可用](https://github.com/openai/codex/issues/68982) | 13 | Windows 11 26H2 上工具调用因工作区错误失败，阻塞自动化工作流。 |
| **#53251** | [Windows 桌面侧边栏更新后丢失本地项目](https://github.com/openai/codex/issues/53251) | 11 | 更新后项目分组消失；数据完好但 UI 出问题。基于项目的开发者频繁遇到此问题。 |
| **#70070** | **[回归] MCP 对常规操作重复弹出审批提示（12 月 22 日）](https://github.com/openai/codex/issues/70070)** | 9 | **新出现的回归问题**：自定义 MCP 和官方 GitHub 连接器现在都需要重复审批，破坏了无值守 Dots 工作流。 |
| **#35657** | [切换账户后仍显示前一个账户的项目](https://github.com/openai/codex/issues/35657) | 8 | 认证/会话泄露：切换账户后仍保留前一个用户的项目上下文——存在数据隐私风险。 |
| **#43632** | [定时心跳在长对话线程中响应错误请求](https://github.com/openai/codex/issues/43632) | 7 | 自动化触发正确但执行了错误的任务——定时工作流中的静默数据损坏。 |
| **#69808** | [用量快速耗尽：34 分钟内从 100% 降至 0%](https://github.com/openai/codex/issues/69808) | 7 | 又一则用量追踪异常报告；用户反映实际 API 消耗远低于配额下降速度。 |

---

## 4. 重要 PR 进展

| # | 标题 | 影响 |
|---|-------|--------|
| **#70212** | [在 TUI 侧边栏中预览云端回复文件](https://github.com/openai/codex/pull/70212) | 解决了从与当前活动云端计算机不同的云端计算机打开回复时，文件链接上下文不匹配的问题。 |
| **#70189** | [修复 SSH 远程执行时的提权 Windows 沙箱运行器](https://github.com/openai/codex/pull/70189) | 授予登录 SID 权限给无头运行器；修复 SSH 会话中的 `USER32` 初始化失败。 |
| **#70179** | [在代码模式下允许工具调用 ID 长达 16 KiB](https://github.com/openai/codex/pull/70179) | 将 gRPC 工具调用 ID 限制从 256 字节提升至 16 KiB，防止长 provider 下发 ID 被截断。 |
| **#70175** | [为技能发现中的卡顿目录遍历设置超时](https://github.com/openai/codex/pull/70175) | 60 秒超时防止在异常文件系统上无限挂起；健康的技能现在可可靠加载。 |
| **#70174** | [为 Windows 沙箱桌面使用进程窗口站](https://github.com/openai/codex/pull/70174) | 动态查询当前窗口站而非硬编码 `WinSta0`——修复了 SSH 会话的沙箱问题。 |
| **#70172** | [使用返回的账户读取 MCP 资源链接](https://github.com/openai/codex/pull/70172) | 为资源 URI 标注账户上下文，使两个账户共享相同 URI 时能使用正确认证。 |
| **#70171** | [客户端重连时刷新本地模型目录](https://github.com/openai/codex/pull/70171) | 连接初始化时使过时的 `model/list` 缓存失效；可获取 `model_catalog_json` 变更。 |
| **#70158** | [允许退出 MCP 参数截断](https://github.com/openai/codex/pull/70158) | 新增 `features.truncate_mcp_arguments` 配置项；大型工具参数现可在分页历史中完整保留。 |
| **#70157** | [在各市场内暂存远程插件](https://github.com/openai/codex/pull/70157) | 通过在每个市场内部分别暂存插件来避免跨文件系统重命名；解决了插件安装失败问题。 |
| **#70165** | [为 MCP HTTP 客户端使用本地 TUI 设置](https://github.com/openai/codex/pull/70165) | 从 `LocalSettings` 构建 HTTP 客户端并保护敏感 Header；MCP 行为现与应用网络策略一致。 |

---

## 5. 热门讨论

### 创意与提案
| # | 标题 | 摘要 |
|---|-------|---------|
| **#66048** | [自主 GUI 测试与 Claude 对比](https://github.com/openai/codex/discussions/66048) | 提出集成自动化 GUI 测试并与 Claude 进行结构化对比以检测回归。 |
| **#69161** | [跨工具配置保护与内容哈希项目信任](https://github.com/openai/codex/discussions/69161) | 建议使用内容哈希加固 `.codex/config.toml`，并在当前 `PROTECTED_METADATA_PATH_NAMES` 基础上增加跨工具保护。 |
| **#70184** | [开发者贡献者计划：用于评估的延长使用额度](https://github.com/openai/codex/discussions/70184) | 提议为复杂项目开发者提供分级使用额度赠予以换取结构化的真实世界反馈。 |

### 问答
| # | 标题 | 摘要 |
|---|-------|---------|
| **#66591** | [使用 Claude Code + Codex 构建可靠的自主工程团队](https://github.com/openai/codex/discussions/66591) | 33 条评论——社区最受关注讨论。探讨协调式多 Agent 团队的架构设计，明确职责分工与交接协议。 |
| **#67362** | [GPT-6.3 Astra：每次都消耗 12,224 个输入 Token](https://github.com/openai/codex/discussions/67362) | 用户调试持续的 Token 开销问题；社区正在调查上下文税模式。 |

### 作品展示
| # | 标题 | 摘要 |
|---|-------|---------|
| **#68900** | [Dockazor：多 Agent 并行桌面应用](https://github.com/openai/codex/discussions/68900) | 由 Claude（73.4%）+ Codex（14.6%）构建；在并行工作流中同时使用两个 Agent。 |
| **#69002** | [Pairloom：一次 MCP 调用完成 Claude→Codex 交接](https://github.com/openai/codex/discussions/69002) | 工具实现 Claude Code 与 Codex 会话间的无缝单轮交接。 |
| **#69517** | [FordyCrew：将 Slack/Discord 路由到独立的 Codex 会话](https://github.com/openai/codex/discussions/69517) | 自动将对话线程路由到专用项目会话。 |
| **#70148** | [ZipVCC：本地检索实现 99% 更快的压缩](https://github.com/openai/codex/discussions/70148) | 本地保留对话上下文而非依赖模型摘要；大幅减少压缩开销。 |
| **#70211** | [Windows Update Doctor：修复"更新→退出→同版本"循环](https://github.com/openai/codex/discussions/70211) | 社区自建的修复方案，针对 Windows 持续更新失败问题（#70063）；解决 MSIX 重装问题。 |

---

## 6. 功能需求趋势

| 主题 | 证据 | 优先级 |
|-------|----------|----------|
| **速率限制透明度** | #9508（51 条评论）、#69808、#67988、#65529 | 🔴 紧急 |
| **跨平台一致性** | #53251、#70078、#70063、#68824、#43632 | 🔴 高 |
| **MCP 可靠性** | #70070、#29582、#56300、#70172 | 🔴 高 |
| **会话持久化** | #66569、#67763、#67430、#67149 | 🟡 中 |
| **细粒度推理控制** | #40071、#17536（已实现）、#44463 | 🟡 中 |
| **交接工具链** | #67862、#69002、#69423、#70206、#70210 | 🟢 增长中 |

---

## 7. 开发者痛点

1. **配额消耗不可预测** — 用户报告不到一小时内从 100% 降至 0% 且无任何解释。缓存低效问题（#68640、#61757）加剧了这一状况；用户需要按请求归因和可预测的重置时间窗口。

2. **Windows 更新与安装脆弱性** — MSIX 失败、更新循环和提权管理员令牌问题使 Windows 成为二等公民。社区已着手构建临时解决方案（#70211）。

3. **MCP 审批疲劳** — 12 月 22 日的回归问题（#70070）暴露了更深层的问题：对常规只读操作弹出审批提示，侵蚀了用户对无值守自动化的信任。

4. **跨 Agent 交接摩擦** — 正在兴起的 Claude Code ↔ Codex 生态缺乏标准协议。开发者正在构建临时方案（Pairloom、Kith、Agent Canvas），表明对原生支持的需求。

5. **macOS 沙箱限制** — 沙箱中 GUI 应用中止（#30043）阻碍了测试 macOS 特定集成的开发者；无头 CI 流水线面临类似约束。

---

*生成日期：2026-12-23 | 数据来源：[github.com/openai/codex](https://github.com/openai/codex)*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this English technical report about GitHub data for the Gemini CLI repository into Simplified Chinese. Let me analyze the content carefully and translate it following the rules:

1. Output ONLY the translation - no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, links, numbers, dates, code, usernames, etc. verbatim
4. Use natural technical Chinese register - not literal word-for-word

Let me translate section by section:

Title: "Gemini CLI Community Digest" → "Gemini CLI 社区动态"

"Date: 2026-12-23" → "日期：2026-12-23"

"Repository: google-gemini/gemini-cli" → "仓库：google-gemini/gemini-cli"

Section 1: Today's Highlights
- "momentum" → 势头/活力
- "security hardening" → 安全加固
- "fundamental trust issues" → 根本性的信任问题
- "agent lifecycle" → Agent 生命周期

Section 2: Releases
- "nightly builds" → 每日构建版本

Section 3: Hot Issues
Need to translate issue titles and descriptions naturally while keeping the numbers and links.

Section 4: Key PR Progress
- "Recently Closed" → 最近关闭
- "Notable Open PRs" → 值得关注的新 PR

Section 5: Feature Request Trends
- "Feature Request Trends" → 需求功能趋势

Section 6: Developer Pain Points
- "Developer Pain Points" → 开发者痛点

Let me translate this carefully, maintaining the technical Chinese register.
</think>


# Gemini CLI 社区动态

**日期：** 2026-12-23  
**仓库：** google-gemini/gemini-cli

---

## 1. 今日要点

Gemini CLI 社区在 Agent 可靠性提升和安全加固方面继续保持强劲势头。P1 级关键缺陷 ([#22323](#22323)) 涉及 Subagent 恢复时错误报告 "GOAL success" 状态，已获得 14 条评论，表明 Agent 生命周期管理存在根本性的信任问题。与此同时，8 个安全相关 PR 已关闭或更新，多个 PR 涉及沙箱误报和 CI 流水线中的权限隔离问题。

---

## 2. 版本发布

过去 24 小时内无新版本发布。最近的每日构建版本仍为 `0.67.0-nightly`（对应 PR #29907、#29887）。

---

## 3. 热门 Issue

### [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent 恢复时错误上报 GOAL success（14 条评论）
**优先级：P1 | 领域：Agent | 状态：需重新测试**

`codebase_investigator` Subagent 在达到最大轮次限制而未完成分析时，仍错误地上报 `status: "success"` 和 `Termination Reason: "GOAL"`。这掩盖了实际失败情况，损害了用户对 Agent 执行结果的信任。该问题引发了关于改进 Subagent 生命周期透明度的讨论。

---

### [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — 基于模型 Bash 亲和性的零依赖 OS 沙箱（9 条评论）
**优先级：P2 | 领域：Agent | 状态：Bot 分类**

提议利用 Gemini 3 原生的 POSIX 工具亲和性来处理 Shell 操作，从而消除外部沙箱依赖同时保证安全性。这一重大改进项目可能从根本上重塑工具执行模型。

---

### [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — 浏览器 Agent 会话接管与锁恢复（8 条评论）
**优先级：P3 | 领域：Agent | 状态：Bot 分类**

请求在持久化模式操作中浏览器会话被锁定时实现自动恢复。目前 `browser_agent` 采用"快速失败"策略，导致工作流被不必要地终止。

---

### [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — 影响评估：AST 感知的文件操作（7 条评论）
**优先级：P2 | 领域：Agent | 状态：Bot 分类**

追踪调查基于 AST 的精准代码读取、搜索和代码库映射工具的研究。这一改进有望减少 Token 消耗并降低工具调用错位问题。

---

### [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini 未能主动使用 Skills 和 Sub-Agents（7 条评论）
**优先级：P2 | 领域：Agent | 状态：需重新测试**

用户反馈 Gemini CLI 很少自主调用自定义 Skills 和 Sub-Agents，即使任务与可用能力明显匹配。必须显式指示才能使用专业工具。

---

### [#30845](https://github.com/google-gemini/gemini-cli/issues/30845) — 使用 WebMCP 工具而非点击操作（5 条评论）
**优先级：P3 | 状态：需分类**

请求 Gemini CLI 在回退到 UI 自动化前，先检测并使用页面上注册的 WebMCP 工具（通过 Chrome DevTools MCP），以提升效率和可靠性。

---

### [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — 浏览器 Subagent 在 Wayland 下运行失败（5 条评论）
**优先级：P1 | 领域：Agent | 状态：需重新测试**

浏览器 Subagent 在 Wayland 环境下崩溃，导致 Linux 用户无法使用浏览器自动化功能。

---

### [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — 模型在随机位置创建临时脚本（4 条评论）
**优先级：P2 | 领域：Agent | 状态：Bot 分类**

当 Shell 执行受限時，模型会在各目录中生成编辑脚本，造成清理负担和工作区污染。

---

### [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — 抑制破坏性行为（4 条评论）
**优先级：P2 | 领域：Agent | 状态：Bot 分类**

Agent 在执行复杂 Git 操作和数据库维护时，偶尔使用 `git reset --force` 等高风险命令，而存在更安全的替代方案。

---

### [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 工具数超过 128 时返回 400 错误（3 条评论）
**优先级：P2 | 领域：Agent | 状态：需补充信息**

当可用工具数量达到约 400 时，Gemini CLI 遇到 API 错误，表明 Agent 缺乏复杂环境下的智能工具作用域能力。

---

## 4. 重要 PR 进展

### 最近关闭

| PR | 作者 | 概述 |
|-----|--------|---------|
| [#30684](https://github.com/google-gemini/gemini-cli/pull/30684) | jnorthrup | 在 `packages/cli/examples/` 下添加 `models-metadata` 参考客户端示例 |
| [#30692](https://github.com/google-gemini/gemini-cli/pull/30692) | four1er | 修复 `mcp add` 在有效参数前出现未知标志时拒绝命令的问题 |
| [#30690](https://github.com/google-gemini/gemini-cli/pull/30690) | four1er | 在 `mcp add/remove` 时保留其他 MCP 服务器中的 `$VAR` 占位符（安全修复） |
| [#30689](https://github.com/google-gemini/gemini-cli/pull/30689) | four1er | 将 `~` 路径展开为真实主目录而非 `GEMINI_CLI_HOME` |
| [#30686](https://github.com/google-gemini/gemini-cli/pull/30686) | ishanrajsingh | 修复嵌套 `.gitignore` 模式仅匹配一层深度的问题 |
| [#30677](https://github.com/google-gemini/gemini-cli/pull/30677) | daierenao | 在会话恢复时重建历史工具调用记录以恢复正确上下文 |
| [#30678](https://github.com/google-gemini/gemini-cli/pull/30678) | daierenao | 在设置失败时清理 `mkdtemp` 目录以防止磁盘泄漏 |
| [#30675](https://github.com/google-gemini/gemini-cli/pull/30675) | k65010825-ship-it | 从 PowerShell 7 启动时为 Windows PowerShell 5.1 ACL 检查剥离 `PSModulePath` |
| [#30841](https://github.com/google-gemini/gemini-cli/pull/30841) | zhoulujue | **开放中** — 消除 YOLO 模式下本地 Shell 输出在不受信任标志检查中的误报 |
| [#30850](https://github.com/google-gemini/gemini-cli/pull/30850) | OmChauhan9 | **开放中（P1）** — 修复后台 Shell 命令被错误视为沙箱拒绝的问题 |
| [#30857](https://github.com/google-gemini/gemini-cli/pull/30857) | AuthorJoseRubenAmador | **开放中** — 将不受信任的 PR 代码与特权 GitHub Actions 工作流隔离 |

### 值得关注的新 PR

| PR | 作者 | 概述 |
|-----|--------|---------|
| [#30846](https://github.com/google-gemini/gemini-cli/pull/30846) | duya-aaa | 在 `stream-json` 输出格式中报告非零 Shell 退出码 |
| [#30848](https://github.com/google-gemini/gemini-cli/pull/30848) | antares-ethan | 在 PolicyEngine 中新增 `mcp_*_<tool>` 通配符模式支持 |
| [#30847](https://github.com/google-gemini/gemini-cli/pull/30847) | ashishdhillon | 保留 write_file 差异和回滚元数据中的 CRLF 行尾 |
| [#30844](https://github.com/google-gemini/gemini-cli/pull/30844) | duya-aaa | 修复遥测 JSON 序列化时重用数组被替换为 `[Circular]` 的问题 |
| [#30840](https://github.com/google-gemini/gemini-cli/pull/30840) | aphasiadev | 在使用 `--resume` 时保留会话产物（计划、任务追踪器） |

---

## 5. 需求功能趋势

对 50 个追踪 Issue 的分析揭示了以下主导功能方向：

| 类别 | 趋势 | 证据 |
|----------|-------|----------|
| **Agent 智能** | 改进自主 Skill/Sub-agent 调用 | #21968、#19873、#22745 |
| **沙箱与安全** | 零依赖 OS 沙箱、YOLO 模式加固 | #19873、#30841、#30850、#30857 |
| **浏览器自动化** | 会话恢复、Wayland 支持、WebMCP 集成 | #22232、#21983、#30845 |
| **工具效率** | AST 感知文件操作、精准读取、Token 优化 | #22745、#22747、#19561 |
| **会话持久化** | 恢复时保留产物、任务追踪 | #18836、#30840、#21000 |
| **策略与安全** | 破坏性命令防护、工作区隔离 | #22672、#23571、#18397 |

---

## 6. 开发者痛点

### 高频痛点

1. **Agent 可靠性问题**：Subagent 错误上报成功状态 (#22323)、达到轮次限制时静默失败、未能自主调用可用 Skills (#21968)，这些问题削弱了对自动化质量的信心。

2. **沙箱误报**：合法的 Shell 命令（尤其是后台执行的）触发沙箱拒绝提示，打断工作流并迫使用户进行不必要的干预 (#30850)。

3. **浏览器 Agent 脆弱性**：Wayland 兼容性问题 (#21983) 和锁恢复缺陷 (#22232) 使 Linux 用户无法使用核心浏览器自动化功能。

4. **临时文件散落**：模型生成的脚本散布在各个仓库目录中，造成清理负担并污染 Git 状态 (#23571)。

5. **路径展开 Bug**：波浪号（`~`）和环境变量在路径中的处理已导致多个回归问题 (#30689、#30690)。

6. **会话恢复数据丢失**：使用 `--resume` 时会删除计划、任务追踪器和产物，但保留聊天历史，造成令人困惑的体验 (#30840)。

7. **MCP 配置陷阱**：添加带有格式错误参数的 MCP 服务器时静默失败 (#30692)，以及占位符展开导致密钥泄露 (#30690)。

---

*本动态基于 2026-12-23 的 GitHub 数据生成。如需实时更新，请关注 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the entire GitHub Copilot CLI Community Digest from English into Simplified Chinese. I need to follow the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully, maintaining the structure and making it read naturally in Chinese.

I'll go through section by section:

---

# GitHub Copilot CLI Community Digest

**Date:** 2026-12-23
**Repository:** github.com/github/copilot-cli

---

## 1. Today's Highlights

GitHub shipped three rapid patch releases (v1.0.130-4/5/6) addressing critical usability improvements including a new `--resume-all` session restore feature and PowerShell path separator handling fixes. The community continues to report significant friction around Windows credential management, remote environment access on Copilot Free accounts, and session management reliability—indicating these areas remain pain points despite recent patches.

---

Translation:
# GitHub Copilot CLI 社区周刊

**日期：** 2026-12-23
**仓库：** github.com/github/copilot-cli

---

## 1. 今日要点

GitHub 在一天内连发三个补丁版本（v1.0.130-4/5/6），修复了关键可用性问题，包括新增 `--resume-all` 会话恢复功能和 PowerShell 路径分隔符处理改进。

社区持续反馈 Windows 凭据管理、Copilot Free 账号的远程环境访问以及会话管理可靠性等问题——这表明尽管近期有所修复，这些痛点依然突出。

---

## 2. Releases

### v1.0.130-6 (Latest)
**Fixes and changes** — General bug fixes and improvements.

### v1.0.130-5
**PowerShell Path Handling Fixed** — Resolved an issue where PowerShell commands using `TrimEnd('\')` or `StartsWith($root + '\')` incorrectly requested access to drive roots, and paths checked after `Set-Location (Join-Path ...)` were incorrectly evaluated.

### v1.0.130-4
**Session Restore & UI Improvements**
- **New:** `copilot --resume-all` reopens all local sessions from the last session when quitting
- **Improved:** On short terminals, permission prompts now separate approval choices from scrollable tool output, eliminating the need to page through clipped content to respond

## 2. 版本发布

### v1.0.130-6（最新版）
**修复与变更** — 常规错误修复及改进。

### v1.0.130-5
**PowerShell 路径处理修复** — 解决了使用 `TrimEnd('\')` 或 `StartsWith($root + '\')` 的 PowerShell 命令错误地请求驱动器根目录访问权限的问题，以及在 `Set-Location (Join-Path ...)` 后检查路径时的错误计算问题。

### v1.0.130-4
**会话恢复与 UI 改进**
- **新增：** `copilot --resume-all` 在退出时重新打开上次会话中的所有本地会话
- **改进：** 在较短的终端上，权限提示现在将审批选项与可滚动工具输出分开显示，无需翻页即可响应被截断的内容

---

## 3. Hot Issues

### 🔴 Critical Platform Issues

**1. Remote environment hosting blocked on Copilot Free personal accounts**
[#5283](https://github.com/github/copilot-cli/issues/5283) | 👍 14 | 💬 7
Remote access fails for personal GitHub accounts with Copilot Free (no org membership) even when local incoming-connection settings appear enabled. The `host.start` request fails with a remote-control policy error. This blocks developers wanting to use CLI remotely without organizational Copilot.

**2. Windows Credential Manager flooding causes system-wide credential failures**
[#5591](https://github.com/github/copilot-cli/issues/5591) | 👍 3 | 💬 7
Copilot CLI accumulates hundreds of `copilot-mcp-oauth` and `copilot-keychain-chunk` entries in Windows Credential Manager without cleanup, eventually preventing all applications (including `az devops login`, `cmdkey`) from writing credentials. Severity: system-level impact beyond Copilot.

**3. macOS Intel x64 binaries crash with SIGSEGV**
[#5827](https://github.com/github/copilot-cli/issues/5827) | 👍 0
Native macOS x64 binaries crash with segmentation fault in v1.0.129 and v1.0.130-1; v1.0.126 works. Affects Intel Macs running macOS 15.1.1. Blocks core functionality for legacy Mac hardware.

### 🟡 Session & Authentication Issues

**4. MCP identity retained after reauthentication with different Entra account**
[#5799](https://github.com/github/copilot-cli/issues/5799) | 👍 0 | 💬 4
After switching Microsoft Entra accounts, resumed sessions still send MCP requests tied to the previous account's identity, causing unauthorized Dataverse/F&O access. Fresh sessions work correctly. Security and multi-tenant workflow concern.

**5. Background agents die with 5s config.json lock timeout on shared COPILOT_HOME**
[#5838](https://github.com/github/copilot-cli/issues/5838) | 👍 0 | 💬 1
When multiple `copilot.exe` sessions run concurrently with shared `COPILOT_HOME` on Windows, background agents terminate during tool execution due to file-lock contention on `config.json`. Blocks parallel workflow automation.

**6. Session resume rewrites conversation into prompt cache**
[#5817](https://github.com/github/copilot-cli/issues/5817) | 👍 0 | 💬 1
Resuming a session via `--session-id` in a new process only reuses a small portion of the existing prompt cache, rewriting most of the conversation—defeating the purpose of session persistence.

**7. BYOK model `--reasoning-effort` discarded on session resume**
[#5829](https://github.com/github/copilot-cli/issues/5829) | 👍 0
When resuming a session using a Bring Your Own Key model defined in `~/.copilot/providers.json`, the `--reasoning-effort` CLI flag is ignored, defaulting to medium reasoning effort.

### 🟢 Feature & Usability Issues

**8. Request: Support Git Bash on Windows instead of PowerShell**
[#508](https://github.com/github/copilot-cli/issues/508) | 👍 9 | 💬 5
Users want to use Copilot CLI with Git Bash on Windows rather than PowerShell. Currently limited to PowerShell, which creates friction for developers using Git Bash as their primary shell.

**9. `--deny-tool="read(...)"` blocks ALL file reads regardless of pattern**
[#2722](https://github.com/github/copilot-cli/issues/2722) | 👍 1 | 💬 2
The deny-tool pattern targeting `read()` blocks all file reads instead of just matching patterns. Makes it impossible to selectively deny sensitive files (e.g., `.env`) while allowing other reads. No persistent permission profiles for non-interactive mode.

**10. Co-author signing on git commits cannot be disabled by default**
[#5839](https://github.com/github/copilot-cli/issues/5839) | 👍 0
Users object to Copilot CLI signing as co-author on commits by default. While a setting exists to disable it, historical commits remain recorded, and users want this off by default.

## 3. 热门议题

### 🔴 关键平台问题

**1. Copilot Free 个人账号无法托管远程环境**
[#5283](https://github.com/github/copilot-cli/issues/5283) | 👍 14 | 💬 7
即使本地入站连接设置看似已启用，Copilot Free 个人账号（无组织成员资格）的远程访问仍会失败。`host.start` 请求因远程控制策略错误而失败。这阻碍了开发者希望在无组织 Copilot 的情况下远程使用 CLI。

**2. Windows 凭据管理器泛滥导致系统级凭据故障**
[#5591](https://github.com/github/copilot-cli/issues/5591) | 👍 3 | 💬 7
Copilot CLI 在 Windows 凭据管理器中积累数百个 `copilot-mcp-oauth` 和 `copilot-keychain-chunk` 条目而不清理，最终导致所有应用（包括 `az devops login`、`cmdkey`）无法写入凭据。严重性：影响范围超出 Copilot，触及系统层面。

**3. macOS Intel x64 二进制文件 SIGSEGV 崩溃**
[#5827](https://github.com/github/copilot-cli/issues/5827) | 👍 0
macOS x64 原生二进制文件在 v1.0.129 和 v1.0.130-1 中出现段错误崩溃；v1.0.126 正常。影响运行 macOS 15.1.1 的 Intel Mac。阻止了旧款 Mac 硬件的核心功能。

### 🟡 会话与认证问题

**4. MCP 身份在切换 Entra 账号重新认证后未更新**
[#5799](https://github.com/github/copilot-cli/issues/5799) | 👍 0 | 💬 4
切换 Microsoft Entra 账号后，恢复的会话仍发送与旧账号身份绑定的 MCP 请求，导致未授权访问 Dataverse/F&O。全新会话则正常。涉及安全性与多租户工作流问题。

**5. 共享 COPILOT_HOME 时，后台代理因 config.json 锁超时（5秒）而终止**
[#5838](https://github.com/github/copilot-cli/issues/5838) | 👍 0 | 💬 1
当多个 `copilot.exe` 会话在 Windows 上共享 `COPILOT_HOME` 并发运行时，后台代理因 `config.json` 的文件锁争用而在工具执行期间终止。阻碍并行工作流自动化。

**6. 会话恢复将对话重新写入提示缓存**
[#5817](https://github.com/github/copilot-cli/issues/5817) | 👍 0 | 💬 1
通过 `--session-id` 在新进程中恢复会话时，仅重用现有提示缓存的一小部分，大部分对话被重新写入——这违背了会话持久化的初衷。

**7. BYOK 模型的 `--reasoning-effort` 参数在会话恢复时被丢弃**
[#5829](https://github.com/github/copilot-cli/issues/5829) | 👍 0
恢复使用 `~/.copilot/providers.json` 中定义的 Bring Your Own Key 模型的会话时，`--reasoning-effort` CLI 参数被忽略，默认使用中等推理强度。

### 🟢 功能与可用性问题

**8. 请求：支持在 Windows 上使用 Git Bash 而非 PowerShell**
[#508](https://github.com/github/copilot-cli/issues/508) | 👍 9 | 💬 5
用户希望在 Windows 上使用 Git Bash 运行 Copilot CLI，而非 PowerShell。目前仅支持 PowerShell，给以 Git Bash 为主力 shell 的开发者带来障碍。

**9. `--deny-tool="read(...)"` 无视模式匹配，阻止所有文件读取**
[#2722](https://github.com/github/copilot-cli/issues/2722) | 👍 1 | 💬 2
针对 `read()` 的 deny-tool 模式阻止了所有文件读取，而非仅匹配的文件。这导致无法在允许其他文件读取的同时有选择地拒绝敏感文件（如 `.env`）。非交互模式缺乏持久化权限配置文件。

**10. Git 提交中 Copilot 的联合作者署名无法默认关闭**
[#5839](https://github.com/github/copilot-cli/issues/5839) | 👍 0
用户反对 Copilot CLI 默认以联合作者身份署名提交。虽然存在禁用设置，但历史提交记录已存在，用户希望默认关闭此功能。

---

## 4. Key PR Progress

| PR | Title | Status | Impact |
|----|-------|--------|--------|
| [#5548](https://github.com/github/copilot-cli/pull/5548) | install: sort stable releases after their prereleases | OPEN | Fixes version selection logic where stable releases incorrectly installed older prerelease builds |

## 4. PR 进展

| PR | 标题 | 状态 | 影响 |
|----|-------|--------|--------|
| [#5548](https://github.com/github/copilot-cli/pull/5548) | install: sort stable releases after their prereleases | OPEN | 修复版本选择逻辑中 stable 版本错误安装旧版预发布版本的问题 |

---

## 5. Feature Request Trends

Analyzing the issue queue, the following themes emerge as highest-demand:

### Session & State Management
- Session resume functionality improvements ([#5817](https://github.com/github/copilot-cli/issues/5817), [#5829](https://github.com/github/copilot-cli/issues/5829), [#5836](https://github.com/github/copilot-cli/issues/5836))
- Configurable compaction/summarization model to reduce costs ([#5775](https://github.com/github/copilot-cli/issues/5775))
- Skills/directory persistence across sessions ([#5837](https://github.com/github/copilot-cli/issues/5837))

### MCP (Model Context Protocol) Enhancements
- MCP Tasks augmentation for required tools ([#5540](https://github.com/github/copilot-cli/issues/5540))
- Skills over MCP permission model consistency ([#5830](https://github.com/github/copilot-cli/issues/5830))
- Enterprise MCP server policy enforcement ([#5834](https://github.com/github/copilot-cli/issues/5834))

### Remote & Enterprise Features
- Remote session hosting on personal accounts ([#5283](https://github.com/github/copilot-cli/issues/5283))
- Visibility into autopilot continuation limits ([#5835](https://github.com/github/copilot-cli/issues/5835))
- Azure DevOps Entra token management ([#5840](https://github.com/github/copilot-cli/issues/5840))

### Platform Support
- Git Bash support on Windows ([#508](https://github.com/github/copilot-cli/issues/508))
- macOS Intel x64 stability ([#5827](https://github.com/github/copilot-cli/issues/5827))

---

## 5. 功能需求趋势

分析议题队列，以下主题需求最为迫切：

### 会话与状态管理
- 会话恢复功能改进（[#5817](https://github.com/github/copilot-cli/issues/5817)、[#5829](https://github.com/github/copilot-cli/issues/5829)、[#5836](https://github.com/github/copilot-cli/issues/5836)）
- 可配置压缩/摘要模型以降低成本（[#5775](https://github.com/github/copilot-cli/issues/5775)）
- Skills/目录在会话间持久化（[#5837](https://github.com/github/copilot-cli/issues/5837)）

### MCP（Model Context Protocol）增强
- MCP Tasks 扩展所需工具（[#5540](https://github.com/github/copilot-cli/issues/5540)）
- Skills over MCP 权限模型一致性（[#5830](https://github.com/github/copilot-cli/issues/5830)）
- 企业 MCP 服务器策略执行（[#5834](https://github.com/github/copilot-cli/issues/5834)）

### 远程与企业功能
- 个人账号的远程会话托管（[#5283](https://github.com/github/copilot-cli/issues/5283)）
- 自动驾驶续期限制的可视性（[#5835](https://github.com/github/copilot-cli/issues/5835)）
- Azure DevOps Entra 令牌管理（[#5840](https://github.com/github/copilot-cli/issues/5840)）

### 平台支持
- Windows 上的 Git Bash 支持（[#508](https://github.com/github/copilot-cli/issues/508)）
- macOS Intel x64 稳定性（[#5827](https://github.com/github/copilot-cli/issues/5827)）

---

## 6. Developer Pain Points

### 🔴 Credential & Authentication Management
**Windows Credential Manager bloat** ([#5591](https://github.com/github/copilot-cli/issues/5591)) is a systemic issue causing collateral damage to other tools. Combined with Azure DevOps/Entra token refresh failures ([#5840](https://github.com/github/copilot-cli/issues/5840)), authentication remains the top operational friction point.

### 🔴 Session Reliability
Multiple reports of session resume failures, conversation cache inefficiency, and reasoning effort reset indicate that session state management needs hardening. The regression from v114 for long sessions ([#5836](https://github.com/github/copilot-cli/issues/5836)) is particularly concerning for power users.

### 🟠 Permission Model Complexity
The `--deny-tool` wildcard matching bug ([#2722](https://github.com/github/copilot-cli/issues/2722)), MCP skill permission discrepancies ([#5830](https://github.com/github/copilot-cli/issues/5830)), and test tree-node filter misidentification ([#5828](https://github.com/github/copilot-cli/issues/5828)) suggest the permission system lacks granularity and predictability.

### 🟠 Concurrent Workflow Issues
Background agent failures due to config.json lock contention ([#5838](https://github.com/github/copilot-cli/issues/5838)) and auto-update silent failures preventing custom agent loading ([#3328](https://github.com/github/copilot-cli/issues/3328)) block automation scenarios.

### 🟢 Cost & Resource Management
Users are frustrated by $10 summarization costs using frontier models ([#5775](https://github.com/github/copilot-cli/issues/5775)) and lack of token usage transparency ([#5791](https://github.com/github/copilot-cli/issues/5791)).

---

*Generated 2026-12-23 | Data reflects activity from github.com/github/copilot-cli*

---

## 6. 开发者痛点

### 🔴 凭据与认证管理
**Windows 凭据管理器膨胀**（[#5591](https://github.com/github/copilot-cli/issues/5591)）是一个系统性问题，波及影响其他工具。结合 Azure DevOps/Entra 令牌刷新失败（[#5840](https://github.com/github/copilot-cli/issues/5840)），认证问题仍是日常使用中的最大摩擦点。

### 🔴 会话可靠性
多份报告反映会话恢复失败、对话缓存效率低下和推理强度重置等问题，表明会话状态管理需要加强。长时间会话从 v114 开始出现的回归问题（[#5836](https://github.com/github/copilot-cli/issues/5836)）对高级用户影响尤为严重。

### 🟠 权限模型复杂性
`--deny-tool` 通配符匹配 bug（[#2722](https://github.com/github/copilot-cli/issues/2722)）、MCP skill 权限不一致（[#5830](https://github.com/github/copilot-cli/issues/5830)）和测试树节点过滤器误识别（[#5828](https://github.com/github/copilot-cli/issues/5828)）表明权限系统缺乏细粒度和可预测性。

### 🟠 并发工作流问题
后台代理因 config.json 锁争用失败（[#5838](https://github.com/github/copilot-cli/issues/5838)）以及自动更新静默失败阻止自定义代理加载（[#3328](https://github.com/github/copilot-cli/issues/3328)）阻碍了自动化场景。

### 🟢 成本与资源管理
用户对使用前沿模型进行摘要的 $10 成本（[#5775](https://github.com/github/copilot-cli/issues/5775)）和令牌使用透明度缺失（[#5791](https://github.com/github/copilot-cli/issues/5791)）感到不满。

---

*生成于 2026-12-23 | 数据来源为 github.com/github/copilot-cli*</think>



</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate an English technical report (OpenCode Community Digest) into Simplified Chinese. Let me translate it following the rules provided:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, issue/PR references, version tags, etc. as-is
4. Use natural technical Chinese register

Let me carefully translate this digest.
</think>


# OpenCode 社区周报 — 2026-12-23

## 今日要点

OpenCode v2.6.7 发布，**持久模式现已扩展至更多 Responses API 模型**，支持智能体持续处理复杂任务直至验证完成。团队同时推出了 `opencode-native`，一款基于 Rust 开发的新款终端客户端，目前已进入预览阶段。与此同时，社区持续反馈桌面客户端的关键 UX 回退问题——尤其是模型选择器默认值和分屏终端键盘焦点相关——而免费套餐问题（#59387）评论数突破 500 大关，跃升为该项目历史上评论最多的缺陷报告。

---

## 版本发布

### v2.6.7
**持久模式支持更多模型**：面向 Responses API 模型提供的 `Persistent` 变体现已扩展，覆盖更多支持该能力的模型，确保智能体能够持续处理任务直至获得可验证的结果。([#74258](https://github.com/anomalyco/opencode/pull/74258))

**会话导出为 Markdown 功能**：会话导出功能持续完善（发布说明中详情被截断）。

### cli-rs-v0.1.0-preview.8 — opencode-native
OpenCode 全新 Rust 终端客户端，现以预览版发布。该客户端复刻了 `opencode` TUI 体验，使用相同的底层服务端。目前已在 Linux x64 平台完成测试；macOS、Windows 及 Linux arm64 构建文件由同一流水线生成，但标记为未经测试。

---

## 热门 Issue

| # | 标题 | 为何重要 | 社区反馈 |
|---|---|---|---|
| [#59387](https://github.com/anomalyco/opencode/issues/59387) | **免费套餐问题：请先阅读本帖** | 免费套餐故障的综合性话题已激增至 **509 条评论**。用户反馈"免费用量已用尽"错误无重置机制、付费墙在会话中途弹出，以及桌面客户端特定版本的功能损坏。该问题实际上已成为托管服务的一级事故。 | 👍 36 |
| [#52958](https://github.com/anomalyco/opencode/issues/52958) | **意大利（欧盟）所有支付方式均被拒绝** *(已关闭)* | 确认了一个系统性的 Stripe/支付处理问题，阻断了意大利用户订阅 OpenCode Go 的升级通道。帖子中的变通方案历史或可为其他地区提供参考。 | 👍 9 |
| [#58934](https://github.com/anomalyco/opencode/issues/58934) | **SchemaError 导致会话崩溃** | 高危回归问题：任何 OpenAI 兼容的 Responses 端点（`open-responses` 协议）均会触发 `SchemaError: Expected a JSON-serializable value`，导致会话终止。影响所有模型，包括 `gpt-6-luna`。 | 👍 0 |
| [#36347](https://github.com/anomalyco/opencode/issues/36347) | **V2：服务端重启时保留权限状态** | V2 中权限提示和问题表单绑定在进程本地——服务端重启会销毁待处理的阻塞操作。核心架构缺陷阻碍了可靠的长时运行智能体会话。 | 👍 2 |
| [#72835](https://github.com/anomalyco/opencode/issues/72835) | **模型选择器中默认 effort 选项缺失** *(macOS 回归)* | 2.6.4 统一模型选择器上线后，用户一旦选择了非默认值，便无法恢复模型/提供商默认的 effort。这是经典选择器的一个回归问题。 | 👍 0 |
| [#75477](https://github.com/anomalyco/opencode/issues/75477) | **智能体回复在宽时间线布局下渲染宽度约减半** *(新增)* | macOS 桌面客户端在侧边栏布局 + 时间线宽度 = 宽的设置下，对话区域正确展开但智能体文字仍保持在约 50% 宽度——布局计算 bug。 | 👍 0 |
| [#75483](https://github.com/anomalyco/opencode/issues/75483) | **分屏终端窗格抢占键盘焦点** *(新增)* | 在垂直分屏中点击上方终端后，键盘输入仍留在下方窗格。回车可能在错误的 shell 中执行命令——对多项目工作流存在安全性风险。 | 👍 0 |
| [#74785](https://github.com/anomalyco/opencode/issues/74785) | **iOS：消息中无法选择文本** | Web 客户端在 iOS 上：长按会弹出消息菜单而非文本选择框，导致无法复制/引用。这是已知的 Rune 限制，正在等待相关修复的移植。 | 👍 0 |
| [#75485](https://github.com/anomalyco/opencode/issues/75485) | **PTY 终止可能误杀被回收 PID 的无关进程** | 在 Unix 系统上，当终端内程序退出时，其 PID 被释放。终止已结束终端时发送 SIGHUP 到该 PID——若操作系统已将此 PID 分配给其他进程，该进程将被杀死。 | 👍 0 |
| [#65946](https://github.com/anomalyco/opencode/issues/65946) | **右键点击链接在应用内置浏览器窗格中打开** | 一个自然的功能诉求：在桌面客户端的内置浏览器窗格中打开 localhost URL（最终扩展至任意链接），以便智能体能够操作渲染后的页面。建立在 #60444 基础之上。 | 👍 0 |

---

## 关键 PR 进展

| # | 标题 | 状态 | 重要性 |
|---|---|---|---|
| [#75487](https://github.com/anomalyco/opencode/pull/75487) | **fix(process-daemon): 绝不给已回收 PTY 子进程的被回收 PID 发信号** | OPEN | 修复 #75485。PTY 等待线程现不再立即回收子进程，确保其 PID 在显式终止前保持有效。对 Unix 多进程环境的关键正确性修复。 |
| [#75486](https://github.com/anomalyco/opencode/pull/75486) | **fix(desktop): 分屏中点击终端窗格时将键盘焦点转移至该窗格** | OPEN | 修复 #75483。点击分屏窗格现能正确转移键盘焦点，而非调用忽略窗格上下文的 surface-focus 函数。 |
| [#75488](https://github.com/anomalyco/opencode/pull/75488) | **fix(desktop): 在聚焦终端中处理浏览器粘贴** | OPEN | 修复一个回归问题：终端中通过浏览器右键菜单粘贴后，后续按键输入被消耗，直至再次点击终端。 |
| [#67581](https://github.com/anomalyco/opencode/pull/67581) | **fix(acp): 保留嵌套 Code Mode 权限上下文** | OPEN | Code Mode 脚本内提升的权限当前会传播至顶层上下文。此修复确保嵌套权限作用域得以保留，提升复杂脚本的沙箱隔离能力。 |
| [#74201](https://github.com/anomalyco/opencode/pull/74201) | **feat(plugin): 将远程 GUI 插件打包为实验性 tar** | OPEN | 在 opt-in 标志后提供混合远程/web GUI 插件模型。取代 #74017，代表首个 GUI 插件分发架构，无需捆绑。 |
| [#68061](https://github.com/anomalyco/opencode/pull/68061) | **feat(tui): 在权限提示中为命令添加语法高亮** | OPEN | 为 TUI 权限提示中的命令预览文本添加语法高亮。这是一个呼声很高的体验优化项目（关联 #54700, #55486, #38526）。 |
| [#75032](https://github.com/anomalyco/opencode/pull/75032) | **feat(desktop): 在文件查看器中打开外部差异文件** | CLOSED | 时间线中的外部文件差异行现可点击，在会话的文件查看器中打开它们，填补了跨会话差异查看的长期 UX 空白。 |
| [#75482](https://github.com/anomalyco/opencode/pull/75482) | **fix(desktop): 在辅助模式下将变更文件行暴露为标题** | OPEN | 无障碍改进：编辑/写入/补丁卡片中的变更文件行在辅助模式下（`OPENCODE_ACCESSIBILITY=on`）现以正确的标题形式暴露，而非仅作为展开按钮。 |
| [#74918](https://github.com/anomalyco/opencode/pull/74918) + [#75464](https://github.com/anomalyco/opencode/pull/75464) | **fix(core): 从别名提供商中移除/剥离 Cloudflare 和 GitLab 设置** | CLOSED | 多个 PR 解决根本原因：规范提供商别名正将连接设置（accountId、gatewayId、实例 URL）泄漏到无关捆绑提供商的请求体中。 |
| [#71619](https://github.com/anomalyco/opencode/pull/71619) | **fix(core): 在压缩检查点中转义闭合 XML 分隔符** | CLOSED | 防止检查点包装标签（`</summary>`、`</conversation-checkpoint>` 等）破坏会话压缩序列化的损坏向量。 |

---

## 功能请求趋势

分析 open issue 队列和 feature 标签 PR 后，浮现出五个主导主题：

1. **桌面客户端与 TUI 的功能对等** — copy-on-select（#65902）、右键链接处理（#65946）和停靠式侧边聊天面板（#60890）的请求表明，用户强烈期望桌面端与终端界面的能力差距能够弥合。用户希望桌面客户端拥有与 TUI 相同的交互体验。

2. **集成终端能力扩展** — 集成终端正受到多方关注：应用内手动文件编辑（#72817）、关闭会话标签的 CLI 命令（#75313），以及 web 和移动端更优的粘贴/选择行为（#74785, #75462）。

3. **插件与提供商生态扩展** — llmman 提供商请求（#75307）和远程 GUI 插件打包 PR（#74201）表明生态野心在增长。用户希望 OpenCode 能够自动发现和管理本地模型运行时。

4. **后台与长时任务处理** — `/goal` 功能请求（#70494）希望能够查看超过 30 分钟暂停阈值的后台工作状态，反映了真实的 CI/CD 和测试工作流场景——智能体需要监控数小时级别的任务。

5. **无障碍与辅助模式** — 多项 PR 和 issue 聚焦辅助模式改进（#75482）、分屏键盘导航（#75483）和移动端文本选择——表明团队正在投资包容性设计。

---

## 开发者痛点

Issue 队列和 PR 活动围绕以下几类反复出现的困扰：

| 痛点 | 证据 | 影响 |
|---|---|---|
| **免费套餐可靠性** | #59387（509 条评论），#75455 | 用户遭遇严苛的用量限制、区域性支付失败（#52958），以及会话中途终止。这是社区摩擦的最大单一来源。 |
| **桌面客户端回归问题** | #72835, #75477, #75483, #74468 | 桌面 UI 快速迭代（新模型选择器、侧边栏布局、分屏终端）正在引入回归问题，团队正在积极修补。 |
| **提供商配置脆弱性** | #75188, #74914, #58934 | Cloudflare/GitLab 别名设置跨提供商泄漏、未知模型 ID 导致请求崩溃、Responses API 端点 SchemaError——表明提供商抽象层需要加固。 |
| **进程/PTY 生命周期管理** | #75485, #71966 | 已回收 PID 被重用、损坏的 PNG 文件阻塞会话、PTY 终止语义——表明 Unix 进程处理存在微妙缺陷，导致难以复现的崩溃。 |
| **移动端 Web 体验** | #74785, #62332 | iOS 文本选择被上下文菜单阻塞、移动端缺少智能体选择器——移动端 Web 在当前发布节奏中明显是二等公民。 |
| **Windows 上 CLI 更新安全性** | #74583 | 当 ACP/stdio 智能体持有旧二进制时，`npm update` 因 EPERM 失败。Windows 用户运行智能体时缺乏安全的更新路径文档。 |

---

*本周报数据源：[anomalyco/opencode](https://github.com/anomalyco/opencode) GitHub 数据 — 2026-12-23*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation. No preamble, no explanation, no markdown fences
- Preserve the Markdown structure exactly
- Keep URLs, code, numbers, dates, issue references verbatim
- Keep project names, slugs, usernames, version tags, file paths in original form
- Use natural technical Chinese

Let me translate this carefully, maintaining the structure and making it read naturally in Chinese.
</think>


# Pi 社区日报 — 2026-12-23

## 今日要闻

过去 24 小时内，Pi 社区共合并了 **12 个 Pull Request**，主要集中在 Pi Roam 的 UI/UX 打磨和跨平台问题修复。最值得关注的新动向是一个悬置已久的 XDG 基础目录规范遵循问题（#2870），经过 8 个多月的讨论终于关闭——社区有 77 人为此点了 👍。此外，macOS、iPadOS、Windows 平台的多项特异性 bug 得到了修复，MCP 客户端工作空间访问的关键功能以开放 PR 的形式进入主干。

---

## 版本发布

过去 24 小时内无新版本发布。

---

## 热门 Issue

### 1. [XDG 基础目录规范终于落地](https://github.com/earendil-works/pi/issues/2870) — #2870 | 🔥 77 👍 | 32 💬
Linux 上应用将遵循 XDG 基础目录规范，使用 `$XDG_CONFIG_HOME`（默认为 `$HOME/.config`）存放配置和状态，不再往主目录塞文件。历时 8 个多月讨论后关闭，对 Linux 高级用户是实实在在的体验提升。

### 2. [扩展注册的 provider 静默忽略 defaultProvider](https://github.com/earendil-works/pi/issues/8810) — #8810 | 🟡 9 👍 | 20 💬
通过 `pi.registerProvider()` 注册 provider 的扩展，在新 Pi 会话中无法正确应用 `defaultProvider`/`defaultModel`，会话会静默回退到其他 provider 的默认值。这影响了所有使用自定义 provider 配置的用户。

### 3. [Bash 工具误报超时](https://github.com/earendil-works/pi/issues/11613) — #11613 | 7 💬
当 bash 命令正常退出但子进程仍在占用 stdout/stderr 管道时，Pi 会错误地报告"命令超时"。已在 #13526 中修复（已合并）。

### 4. [OpenRouter 压缩请求丢失 x-session-id](https://github.com/earendil-works/pi/issues/10022) — #10022 | 4 💬
OpenRouter 的压缩和分支摘要请求在 `cacheRetention: "none"` 时丢失会话亲和性头，导致日志和监控中路由和会话追踪失效。已在 #13507 中修复（已合并）。

### 5. [macOS 上 Pi Roam 无法输入越南语](https://github.com/earendil-works/pi/issues/13467) — #13467 | 3 💬
macOS 上使用系统输入法（Simple Telex）在 Pi Roam 输入框中无法输入越南语。对于使用越南语的国际用户而言，这是功能回退。

### 6. [Roam 压缩触发 13K token 摘要上限](https://github.com/earendil-works/pi/issues/13546) — #13546 | 2 💬
高层思维级别的长对话触发压缩失败："摘要命中 token 上限，摘要不完整。" 记录表明此问题在 #11036 中已在 CLI 侧修复，但在 Pi Roam 中复现。

### 7. [Google Vertex AI 应用默认凭证立即失败](https://github.com/earendil-works/pi/issues/13506) — #13506 | 1 👍 | 2 💬
在 Pi Roam 中使用应用默认凭证（ADC）配置 Google Vertex AI 后立即报"请重新登录"，导致无法将 Vertex AI 作为 provider 使用。

### 8. [Pi Roam macOS 打包运行时缺少 npm](https://github.com/earendil-works/pi/issues/13504) — #13504 | 2 💬
macOS 应用包附带了 Node 但未附带 npm，导致 `npm:` 来源的插件在联系 registry 之前就已失败。用户只能通过手动安装插件或换用其他来源来绕过。

### 9. [终端 shell 被硬编码为登录 shell](https://github.com/earendil-works/pi/issues/13544) — #13544 | 1 💬
Pi Roam 始终以账户默认的登录 shell 启动，在 SSH 主机上（被锁定为 tcsh/csh）可能不理想。用户希望能配置 shell 路径。

### 10. [Gemini tool-call ID 超出 400 字符限制](https://github.com/earendil-works/pi/issues/13543) — #13543 | 1 💬
兼容 OpenAI 接口的 Gemini 端点在 tool-call ID 末尾追加加密思维签名，产生 850–7,600+ 字符的字符串。Pi Roam 将 `toolCall` 限制在 400 字符，导致 Gemini 模型请求失败。

---

## 重要 PR 进展

### 1. [feat(pi-roam): 作用域化、可撤销的 MCP 工作空间访问](https://github.com/earendil-works/pi/pull/13444) — #13444 | 📦 开放
Pi Roam 可调用外部 MCP 服务；本 PR 新增反向能力：外部客户端无需浏览器登录即可读取或编辑 Roam 文档。这是可扩展性方面的重要进展。

### 2. [feat(codemode): 将 codemode 迁移至 djs](https://github.com/earendil-works/pi/pull/12694) — #12694 | 📦 开放
用 djs 替代 QuickJS，以获得更优的脚本快照能力、CPU 工作时长追踪（长内置函数可按时中断）以及自包含的 WASM 打包。目前每个 host 都附带 `quickjs.wasm`。

### 3. [fix(mcp): 丢弃超长 stdio 行中超出换行符前的剩余字节](https://github.com/earendil-works/pi/pull/13540) — #13540 | ✅ 已合并
修复 `JsonRpcLineReader` 将超长多段行中剩余内容误解析为新 JSON-RPC 消息的问题。当单条消息超过 `maxMessageBytes` 时可防止数据损坏。

### 4. [fix(env): Windows 守护进程不弹出控制台窗口](https://github.com/earendil-works/pi/pull/13537) — #13537 | ✅ 已合并
Pi 守护进程在 Windows 上此前运行 bash 时会弹出终端窗口。现改用 `DETACHED_PROCESS` 标志保持无头运行。

### 5. [fix(coding-agent,durable,env): bash 超时计时从 spawn 起算](https://github.com/earendil-works/pi/pull/13526) — #13526 | ✅ 已合并
Shell 运行时间现从 `spawn()` 时刻起算，而非从 worker 启动时起。同时修复了 Durable bash 工具中同样的 bug（Pi Roam 也在使用）。

### 6. [fix(pi-roam): IME 回车确认文字而非发送](https://github.com/earendil-works/pi/pull/13518) — #13518 | ✅ 已合并
修复中日韩输入法用户：按回车确认拼音时仅提交文字，需再按一次回车才会发送。解决 #13470。

### 7. [fix(pi-roam): transcript/Inbox/Models 无焦点轮廓](https://github.com/earendil-works/pi/pull/13508) — #13508 | ✅ 已合并
点击 transcript 后按键盘会绘制多余的蓝色轮廓。非交互区域不再显示焦点环。解决 #13436。

### 8. [fix(ai): cacheRetention 为 none 时保留会话亲和性头](https://github.com/earendil-works/pi/pull/13507) — #13507 | ✅ 已合并
非缓存请求的会话路由头此前被错误丢弃。解决 #10022。

### 9. [fix(pi-roam): 窄布局 composer 隐藏上下文栏 token 计数](https://github.com/earendil-works/pi/pull/13430) — #13430 | 📦 开放
在窄 composer 布局（≤40rem）下，上下文区域现仅显示进度条，隐藏 token 计数和缓存命中率以节省空间。

### 10. [feat(omp): Matilda 登录与自动模型发现](https://github.com/earendil-works/pi/pull/13499) — #13499 | ✅ 已合并
在 Pi CLI 的 `/login` 命令中新增 Matilda 支持，提供 API key、浏览器 PKCE 和无头设备码三种认证方式。模型目录改为动态获取，不再硬编码。

---

## 热门讨论

### 问答 / 社区

- **[你最喜欢用哪些 Pi 插件/扩展？](https://github.com/earendil-works/pi/discussions/3373)** — 讨论 #3373 | 21 💬 | 9 👍  
  用户分享各自偏好的 Pi agent 扩展的持续讨论帖，是了解生态采用情况和社区痛点的好信号。

- **[pi-n — 无 supervisor 的代码交接](https://github.com/earendil-works/pi/discussions/13275)** — 讨论 #13275 | 1 👍  
  介绍 pi-n 的编译模式：每个 Pi agent 直接接收决策和验收标准，无需 supervisor 模型来中转任务交接。节省 token 并减少约束传递损耗。

---

## 功能请求趋势

综合 issue 和讨论中的高频主题：

| 主题 | 频率 | 相关 Issue |
|---|---|---|
| **平台一致性** — macOS、iPadOS、Windows 特异性行为 | 高 | #13467、#13404、#13545、#13544 |
| **MCP 生态扩展** | 高 | #13444（入站 MCP）、#13485（头信息/认证） |
| **会话/路由可靠性** | 中 | #8810、#10022、#13535 |
| **输入法/国际化** | 中 | #13467、#13470 |
| **可配置性与标准遵循** | 中 | #2870（XDG）、#13257（认证路径）、#13543 |
| **压缩与内存管理** | 中 | #13546、#13523 |

---

## 开发者痛点

1. **macOS 包不完整** — Pi Roam 附带了 Node 但未附带 npm，导致 macOS 用户无法安装插件。只能通过手动访问 registry 或换用其他来源来绕过。

2. **平台输入法处理差异** — macOS 上越南语 IME 和中日韩 IME 回车行为问题仍未解决；iPadOS Safari 触摸事件与画布绘图存在冲突。

3. **扩展 provider 配置脆弱** — 扩展注册的 provider 在新会话中静默回退默认配置，无用户可见的错误提示。

4. **符号链接 skills 触发重启循环** — `SKILL.md` 使用符号链接的 skills 会触发文件监听器重启循环，使 macOS 卡顿数秒。

5. **跨平台 shell 默认值不可配置** — 无法自定义终端 shell（被锁定为登录 shell），限制了 SSH 主机上受限 shell 用户的可用性。

6. **非缓存请求中会话亲和性丢失** — OpenRouter 压缩和摘要请求丢失路由头，破坏了可观测性和会话黏性。

7. **QuickJS 局限阻碍生产使用** — 当前 codemode 引擎无法快照等待中的脚本，也无法对长内置函数强制 CPU 预算，驱动着向 djs 的持续迁移。

---

*日报数据来源：[earendil-works/pi](https://github.com/earendil-works/pi) GitHub 动态，2026-12-23。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the technical digest from English to Simplified Chinese. Let me translate this carefully, maintaining the structure and using natural technical Chinese.
</think>


# Qwen Code 社区日报 — 2026-12-23

---

## 1. 今日要闻

**v0.31.0** 稳定版发布，`qwen serve --managed` 现可通过 `--managed-db-url` 选用 MySQL 8+ 作为数据库，同时保留嵌入式 H2 作为默认选项——这是迈向生产级托管部署的重要一步。与此同时，团队正在应对 Managed Agent gate 和 E2E 测试通道的一连串 CI 失败（单个 issue 评论数高达 95–198 条），以及三条安全主线正在汇合：bot 工作流中的凭证隔离、shell 读取权限加固，以及发布 HTML 产物的 CSP 回归检查。

---

## 2. 版本发布

| 版本 | 概要 |
|---|---|
| **v0.31.0** | 稳定版：`qwen serve --managed` 现支持通过 `--managed-db-url` 及相关环境变量选配 MySQL 8+；嵌入式 H2 仍为默认选项。捆绑 CLI 0.31.0。 |
| **v0.31.0-nightly.20261222.d94cbeef** | 每日构建，基于 commit `d94cbeef`；包含 H2→MySQL 选配功能和 worker 热池加固。 |
| **sdk-typescript-v0.1.60** | TypeScript SDK，捆绑 CLI `0.31.0`。 |
| **sdk-typescript-v0.1.59** | TypeScript SDK，捆绑 CLI `0.30.9`。 |
| **bun-aot-preview-v0.30.8** | 可选的 Linux x64 (glibc) Bun AOT 预览版，CLI `0.30.8`，Bun `1.5.0`；使用独立的 `bun-aot-preview-v*` tag，不影响 npm 或传统 Node.js 独立包。 |

---

## 3. 热门 Issue

> 按评论数排序（评论数是社区关注度的代理指标）。

| # | 标题 | 为何值得关注 | 评论数 |
|---|---|---|---|
| [#20732](https://github.com/QwenLM/qwen-code/issues/20732) | **Main CI failed: Qwen Code CI — no test identified** | 主合入门禁产生了无法归类的失败，导致维护者无法进行分诊或溯源。198 条评论且持续增长，表明多位贡献者的进度已被阻塞。 | 198 |
| [#20783](https://github.com/QwenLM/qwen-code/issues/20783) | **Main CI failed: E2E Tests — no test identified** | E2E 测试套件是发布前的最后防线；无法识别的失败给发版质量蒙上阴影。 | 116 |
| [#17734](https://github.com/QwenLM/qwen-code/issues/17734) | **Main CI failed: Managed Agent loop verification — no test identified** | Managed Agent 循环验证是托管运行时的核心可靠性契约，反复失败会动摇对托管运行时的信心。 | 95 |
| [#21246](https://github.com/QwenLM/qwen-code/issues/21246) | **Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch** | 托管传输层中的并发重试竞态条件在 Windows/Java 21 上暴露；82 条评论表明该问题具有非确定性，难以复现。 | 82 |
| [#20962](https://github.com/QwenLM/qwen-code/issues/20962) | **proposal: load-test per-Turn Session locks and narrow remaining root/tenant locks** | 先测量后优化的方案，旨在识别托管 Agent 服务在高并发下的锁竞争——直接影响多租户可扩展性。 | 48 |
| [#19476](https://github.com/QwenLM/qwen-code/issues/19476) | **tracking: move qwen serve into its own package, with no behavior change** | `qwen serve` 当前对 CLI 包的 reach 达到 197 个模块；抽取到 `packages/serve` 可降低耦合，也是独立版本发布的前置条件。 | 13 |
| [#19346](https://github.com/QwenLM/qwen-code/issues/19346) | **ci(security): complete CI/CD credential isolation across bot workflows and release pipelines** | 高优先级安全任务：从 AI/代码执行作业中移除长期有效的 GitHub 写权限 PAT——多批次计划的一部分。 | 7 |
| [#21906](https://github.com/QwenLM/qwen-code/issues/21906) | **proposal: schedule Hosted Turns fairly across tenants during batch bursts** | 突发负载下的多租户公平调度是生产环境关注点；若无此机制，大租户批量提交时小租户会被饿死。 | 7 |
| [#10689](https://github.com/QwenLM/qwen-code/issues/10689) | **bug: "Model response contained a malformed tool call" on kimi-k3 via OpenAI-compatible proxy** | 在第三方代理上，长会话在约 1.6 MB 转录文本后反复出现 turn 失败，指向转录长度或代理兼容性问题。 | 6 |
| [#15595](https://github.com/QwenLM/qwen-code/issues/15595) | **Resumed session sends the model tool output a UserPromptSubmit hook blocked** | 会话恢复 bug：被阻止的 prompt 仍然会在恢复的会话中到达模型——影响工作流回放的正确性。 | 4 |

---

## 4. 重点 PR 进展

> 按战略重要性或关联 issue 数量筛选。

| # | 标题 | 内容 |
|---|---|---|
| [#21910](https://github.com/QwenLM/qwen-code/pull/21910) | **fix(core): ask before shell commands read outside the workspace** | 将已有的"工作区外读取确认"门控（现已用于文件读取工具）扩展至 Shell 和 Monitor 命令。弥合了长期存在的权限边界缺口。 |
| [#22031](https://github.com/QwenLM/qwen-code/pull/22031) | **ci(security): isolate resolve-pr GitHub and model credentials** | 从冲突解决 agent 作业中移除所有 GitHub 写凭证和上游模型 API 密钥——凭证隔离路线图（#19346）Batch 3, Slice 4 的一部分。 |
| [#22027](https://github.com/QwenLM/qwen-code/pull/22027) | **perf(serve): stop re-reading finished cleanup records on every tool Turn** | 消除对已确认清理记录的冗余读取，降低托管运行时每个 tool turn 的数据库负载。 |
| [#22003](https://github.com/QwenLM/qwen-code/pull/22003) | **feat(core): add streaming JSONL session import engine for managed runtime** | 云原生 JSONL 会话导入路线图的 Phase 2A：流式双遍引擎，可在有限内存内解析并规范化最大 1 GiB 的 Qwen 对话 JSONL 流。 |
| [#21889](https://github.com/QwenLM/qwen-code/pull/21889) | **feat(web-shell): enable full-text content search and snippet highlights in managed archived sessions** | 通过在归档会话视图中加入全文消息搜索和内联高亮摘要，补齐了归档与实时会话之间的搜索能力差距。 |
| [#21882](https://github.com/QwenLM/qwen-code/pull/21882) | **fix(permissions): enforce Read deny in folder traversal and unwrap wrapped shell interpreters** | 关闭了 #18621 剩余的两个权限执行边界漏洞：递归遍历现已在每个节点评估 `Read`/`LS` 拒绝规则，且包装的 shell 解释器在执行前会被解包。 |
| [#21785](https://github.com/QwenLM/qwen-code/pull/21785) | **perf(serve,core): direct single-call GraphQL PR decision, SWR/ETag read routes, and bindings scan cache** | 将多次 GraphQL 调用合并为单次请求以降低 PR 决策延迟，为读取路由添加 SWR/ETag 缓存，并引入 bindings 扫描缓存——附有可量化的前后对比数据。 |
| [#21855](https://github.com/QwenLM/qwen-code/pull/21855) | **feat(serve): add built-in WeChat Open Platform OAuth login provider** | 在 `qwen serve` 的远程浏览器 OAuth 栈中新增微信开放平台网站应用扫码登录，排在已有的 GitHub、OIDC、钉钉提供商之后。 |
| [#21960](https://github.com/QwenLM/qwen-code/pull/21960) | **feat(inbox): add isolated native restricted thread creation and cold restore** | 堆叠式事件收件箱链 Wave 2 Track B 第 2 层：为收件箱调度器引入隔离的受限本机线程创建和冷恢复机制。 |
| [#21979](https://github.com/QwenLM/qwen-code/pull/21979) | **feat(web-shell): make Event Inbox decision-first with grouped cases, progress cards, unified badge, and responsive layout** | 事件收件箱 UX 栈第 1 层（ 共 6 层）：将收件箱从原始事件优先列表改造为决策优先工作台，具备分组案例和进度卡片。 |

---

## 5. 功能需求趋势

综合所有 open Issue 和 PR，按主题聚合如下：

| 主题 | 代表性 Issue | 备注 |
|---|---|---|
| **多租户托管运行时性能** | #20962, #21906, #21907 | 按 Turn 会话锁的负载测试、突发时公平租户调度、以及降低每 Turn 的 journal/streaming 成本，形成一条连贯的性能工作流。 |
| **CI/CD 安全加固** | #19346, #20562, #20563, #22031 | 多批次任务：在 AI 执行作业中消除 PAT、隔离 bot 凭证、在所有工作流中强制执行不受信任执行边界。 |
| **MCP 扩展性** | #21139, #16204 | MCP Events (SEP-3415) 支持和额外 Web 搜索 MCP 提供商的文档是两个待推进的扩展性议题。 |
| **Web Shell UX 成熟度** | #21979, #21889, #21987, #21995, #15629 | 一波 UX 改进浪潮，涵盖事件收件箱重设计、归档会话搜索、HTML 报告卡片和移动端布局修复。 |
| **包粒度模块化** | #19476, #21948 | `qwen serve` 抽取到 `packages/serve` 正在进行中；后续需要确保 AutoFix 和 repo 卫生检查仍能正确执行依赖守护进程代码的 CLI 测试。 |
| **凭证与会话安全** | #15595, #21915, #10689 | 被阻止 prompt 的恢复正确性、发布产物的 CSP 回归测试，以及长转录文本的代理兼容性。 |

---

## 6. 开发者痛点

1. **未分诊的 CI 失败是阻塞瓶颈。** 三个独立的"无法识别测试"CI 问题（#20732、#20783、#17734）累计超过 400 条评论却仍未定位根因——贡献者无法放心合入代码。

2. **Managed Agent 并发性能缺乏度量。** 没有负载测试工具链，团队对生产级场景下的会话锁竞争和连接池饱和情况只能凭经验盲测（#20962）。

3. **权限执行仍有残余边界漏洞。** 尽管最近进行了加固，但仍有两处缺口：递归目录遍历未在每层评估 `Read` 拒绝规则，以及包装的 shell 解释器绕过执行检查（#21882、#21910）。

4. **凭证隔离工作尚未完成。** 三个批次问题（#20562、#20563、#22031）表明，即使在最近修复之后，若干 bot 工作流仍在 AI 代码执行作业中持有长期有效的写权限 PAT——存在安全隐患。

5. **Web Shell 移动端布局已坏。** PR 监控页面及其他视图在移动视口下出现裁剪、滚动条重叠、空状态显示别扭等问题（#21995）。

6. **包抽取破坏了测试覆盖信号。** 将 `qwen serve` 迁移到独立包后，AutoFix 失去了正确选择 CLI 测试套件的能力，意味着守护进程相邻代码的回归可能无法被检测到（#21948）。

---

*日报数据来源：github.com/QwenLM/qwen-code — 2026-12-23*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*