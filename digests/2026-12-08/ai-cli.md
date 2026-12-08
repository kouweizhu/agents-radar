# AI CLI 工具社区动态日报 2026-12-08

> 生成时间: 2026-12-08 07:51 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Issue/PR references like #12345 stay as-is
6. Use natural technical Chinese - the register of a Chinese developer newsletter

Let me carefully translate this report while maintaining all formatting and technical accuracy.

Let me go through section by section:

Title: AI CLI Tools Ecosystem — Cross-Tool Comparison Report → AI CLI 工具生态：跨工具对比报告

I'll translate while being careful about technical terms:
- CLI (keep as CLI or translate contextually)
- MCP (keep as MCP)
- GitHub, repository, issue, PR (keep in English or use standard Chinese equivalents)
- "ecosystem" → 生态
- "release cadence" → 发布节奏
- "throughput" → 吞吐量
- "regression" → 回归问题
- "capacity errors" → 容量错误
- "audit trail" → 审计追踪
- "turn budget" → 轮次预算
- "credential management" → 凭据管理
- "sandbox" → 沙箱
- "throughput" → 吞吐量
- "stewardship" → 治理

Let me translate the full report now carefully.
</think>


# AI CLI 工具生态：跨工具对比报告

## 2026-12-08

---

## 1. 生态全景

AI CLI 工具生态正处于高速成熟阶段，六大主流平台在过去 24–48 小时内均有重大更新释出。整体格局反映三种不同的战略定位：Anthropic、Google 和 OpenAI 将 CLI 工具定位为其云平台（Bedrock、Vertex、Azure Foundry、GitHub）的一等开发者产品；而 OpenCode 和 Pi 则走开源、模型无关路线，将可扩展性作为核心差异点；Qwen Code 则占据了一个专业化细分生态位，优化中文工作流和大企业级部署场景。整个生态中最突出的跨工具共性问题是 **Windows 平台可靠性**，它以回归问题、认证失败和凭据管理缺陷的形式贯穿所有支持该平台的工具。

---

## 2. 活跃度对比

| 工具 | 代码仓库 | Issues 更新 (24h) | PR 合并/关闭 (24h) | Discussions 活跃 | Releases (24h) | Release 版本 |
|------|-----------|:-------------------:|:----------------------:|:-------------------:|:-------------------:|----------------------------|
| **Claude Code** | `anthropics/claude-code` | 50 | 2 | N/A | 1 | v2.1.339 |
| **OpenAI Codex** | `openai/codex` | 41 | 15 | 12 | 8 (alpha) | rust-v0.176.0-alpha.32–39 |
| **Gemini CLI** | `google-gemini/gemini-cli` | 24 | 15 | N/A | 2 | v0.73.0-nightly, v0.72.1 |
| **GitHub Copilot CLI** | `github/copilot-cli` | 28 | 7 | N/A | 3 | v1.0.123-0/1/2 |
| **OpenCode** | `anomalyco/opencode` | 50 | 15 | N/A | 1 | v2.4.6 |
| **Pi** | `earendil-works/pi` | 24 | 15 | 3 | 0 | — |

**观察：**

- **OpenAI Codex** 的发布速度远超其他工具——24 小时内有 8 个 alpha 版本释出，表明其正在以 nightly CI 流水线积极推进 Rust 核心的稳定化工作。这是整个生态中最为激进的发布节奏。
- **Claude Code**、**OpenCode** 和 **Pi** 均未开启 Discussions 功能，上游社区完全依赖 Issues 作为反馈渠道。
- **OpenCode** 和 **Pi** 是规模较小的项目，绝对活跃量偏低，但社区响应度比例上非常强——Pi 在仅 24 个更新的 issues 基础上关闭了 15 个 PR，合并吞吐量与来量之比相当突出。
- **GitHub Copilot CLI** 和 **Gemini CLI** 同样未使用 Discussions；**OpenAI Codex** 是唯一一个活跃着 Show & Tell、Q&A 和 Ideas 等多类讨论帖的工具，表明其社区内容运营更为成熟。

---

## 3. 跨工具共性功能方向

以下需求在多个工具社区中同步出现，反映了真实的全生态级需求：

### 跨账户 / 多身份管理

| 工具 | 信号 | 具体需求 |
|------|--------|-----------------|
| Claude Code | #18435 获得 1,166 个 👍 | 应用内切换身份，无需登出/登入循环 |
| Copilot CLI | #4082 获得 19 个 👍 | CLI 与 Desktop App 之间的跨应用会话同步 |
| OpenCode | #31657 获得 6 个 👍 | 清除上下文时不创建新的会话 ID |

**意义：** 每款工具的用户都需要同时处理个人、工作和客户账户。会话断裂带来的摩擦是整个生态中点赞数最高的单项需求。

### Windows 平台可靠性

| 工具 | Issue | 问题类型 |
|------|-------|--------|
| Claude Code | Amazon.com 屏蔽回归问题 | 内容过滤器误报 |
| OpenAI Codex | 选中的模型容量已满，307–374 秒退避重试 | 容量路由失败 |
| Copilot CLI | Credential Manager 洪泛 | 系统资源耗尽，影响其他无关应用 |
| Gemini CLI | Browser 子 agent 在 Wayland 下失败 | 平台兼容性 |
| OpenCode | MSYS2 zsh PATH 污染，UNC 路径拒绝 | Shell 环境集成 |
| Pi | mintty/ConPTY 下终端颜色查询导致提示符损坏 | 终端查询序列泄漏 |

**意义：** 企业开发者以 Windows 用户为主，认证、沙箱和终端集成中的平台专属 bug 为最高价值用户群带来了不成比例的摩擦。

### MCP 安全加固

| 工具 | 具体行动 |
|------|-----------------|
| Claude Code | 跨会话 agent 命名的持久身份插件 |
| Gemini CLI | 每个工具独立的信任摘要，新工具版本需首次确认同意 |
| Copilot CLI | 沙箱执行策略，外部工具单独授权 |
| OpenCode | MCP 服务器信任验证，接受工具定义前执行 |
| Codex | Guardian 中的加密工具审查（人工介入解密流程） |

**意义：** MCP 正在成为标准的扩展接口，每款工具都在独立发现服务端级 `trust: true` 过于宽松。这是一个收敛中的安全模式。

### Agent 稳定性与终止透明度

| 工具 | Issue |
|------|-------|
| Claude Code | 后台会话以新的会话 ID 重复创建 (#87984) |
| Gemini CLI | 子 agent 报告 GOAL 成功但实际已达 MAX_TURNS (#22323)；通才 agent 无限挂起 (#21409) |
| Copilot CLI | 推理过程停滞，无可见进度 (#5704)；引导请求排队等待调用完成 (#5703) |
| Pi | 失败自动压缩无限重试 (#12483, P0)；压缩摘要无限增长 (#12242) |

**意义：** 误报自身状态、静默挂起或进入死循环的 agent 是最主要的信任杀手。所有工具都在加强对终止信号和轮次预算的投入。

### 长会话性能衰减

| 工具 | 具体劣化现象 |
|------|---------------------|
| Copilot CLI | 226k 条目会话后每个按键延迟 314ms（页脚重算） |
| Gemini CLI | 9 号会话 75k 输出 token 压缩耗时 588 秒 |
| OpenAI Codex | "cached_tokens = 0" 与真正未命中之间无诊断区分 |
| OpenCode | 17k→164k 字符压缩摘要线性增长 |
| Qwen Code | 超过 80% 的列表延迟来自同步目录枚举 |

**意义：** 高级用户是对这些工具投入最深的群体，也对会话长度劣化最为敏感。长程会话既是价值最高的工作发生场景，也是工具最常静默失效的时刻。

---

## 4. 差异化分析

### 模型集成策略

| 工具 | 策略 | 目标用户 |
|------|----------|-------------|
| **Claude Code** | 独家 Anthropic 模型集成；最快采纳新模型层级（Haiku 5.5 跨 Bedrock/Vertex/Foundry 同步上线） | 专业开发者；Anthropic 生态用户 |
| **OpenAI Codex** | 广泛支持 OpenAI + Azure + OpenAI 兼容 API；GPT-6 Astra 为旗舰模型 | 跨 OpenAI/Microsoft/Azure 技术栈的开发者 |
| **Gemini CLI** | Google Cloud 原生，Bedrock/Vertex 对等；agent 中心编排 | Google Cloud 开发者；多 agent 工作流构建者 |
| **Qwen Code** | Qwen 系列模型，企业级性能优化；托管 agent 基础设施 | 中文开发者；Qwen 生态用户 |
| **Copilot CLI** | GitHub 深度集成；Copilot Desktop 配套工具 | GitHub 生态用户；VSCode 邻近工作流 |
| **OpenCode / Pi** | 模型无关；专为 OpenAI 兼容 API 和本地模型设计 | 开源开发者；自托管基础设施 |

### 功能优先级向量

| 工具 | 核心差异点 | 次级聚焦 |
|------|------------------------|-----------------|
| **Claude Code** | 企业级可靠性；安全回归追踪；Haiku/Gemini 平权支持 | 多身份管理（受规模制约） |
| **OpenAI Codex** | MCP 生态深度；企业计费集成；nightly 稳定化 | 跨平台平权；容量管理 |
| **Gemini CLI** | Agent 编排；沙箱安全；GCP 基础设施 | Browser agent；AST 感知工具链 |
| **Copilot CLI** | GitHub 集成；Skill 系统；ACP 协议 | Windows 可靠性；凭据管理 |
| **OpenCode** | 可扩展性；透明度（Somnia，会话日志）；模型无关 | 会话连续性；跨客户端同步 |
| **Pi** | 会话持久性；紧凑转录；Unix 哲学 CLI 设计 | 长会话性能；提供商生态 |
| **Qwen Code** | 企业级性能优化；托管 agent 基础设施 | 扩展生态；MCP 成熟度 |

### 技术架构模式

- **Claude Code、Gemini CLI、Copilot CLI、Qwen Code** 为闭源核心的专有工具，发布节奏更快，拥有专职工程团队。
- **OpenCode 和 Pi** 为社区治理的开源项目，规模较小但响应度高，更强调透明度和自托管能力。
- **OpenAI Codex** 的 alpha 发布节奏异常激进（24 小时 8 个版本），暗示其采用自动化 staging 流水线而非人工策划的发布流程。

---

## 5. 社区动能与成熟度

### 社区活跃度最高

1. **OpenAI Codex** — 尽管存在重大回归问题（配额耗尽、容量错误），其 Issue 追踪器保持着最高的原始体量（41 issues、15 PRs、12 discussions），单 issue 评论密度也最为密集（配额追踪帖 119 条评论）。nightly 发布节奏表明持续有工程投入。

2. **Claude Code** — 单个功能请求获得 1,166 个 👍，是整个生态中社区需求验证最高的项目，说明用户基数大且投入度高。Amazon.com 屏蔽回归问题是当前整个生态中紧迫度/修复比最高的单项 issue。

### 快速迭代中

3. **Qwen Code** — 24 小时内 15 个 PR，显示专注的性能冲刺（#19442、#19458、#19474）。向 `serve` 作为独立包的架构重构（#19476）表明团队正在有条不紊地为 1.0 做准备。

4. **Gemini CLI** — PR 合并吞吐量强（15 个关闭/合并），安全加固为主线。子 agent MAX_TURNS 问题（#22323）和通才 agent 挂起（#21409）属于 P1 优先级，正在积极处理中。

### 稳健 / 社区响应型

5. **OpenCode** — 信噪比良好，50 个 issues 基础上关闭了 15 个 PR，优先级清晰（安全 #19413、性能：会话目录）。社区规模较小但响应比例到位。

6. **Copilot CLI** — 24 小时内三段式发布（v1.0.123-0/1/2），表明积极迭代。Windows 回归（Credential Manager、沙箱创建）是主要社区摩擦点。

### 细分 / 成熟中

7. **Pi** — 24 小时内无新 release，但关闭了 15 个 PR，说明维护者在消化 PR 而非推送新功能。社区 Show & Tell 贡献（#12906，的生产级多 agent 审计集群）表明存在真实的现实世界使用场景，而不仅仅是 Issue 报告。

---

## 6. 趋势信号

### 🔴 营收相关：计费透明度危机
Claude Code（#41220）和 OpenAI Codex（#41220）均有 100+ 评论的社区 issue，用户反映配额异常消耗无法与自身 token 计费对上。这是整个生态最关键的信任信号：开发者对账单准确性正在失去信心。任何引入透明、实时成本归属的工具都将拥有决定性的竞争优势。

### 🟠 Windows 作为企业级主战场
六款工具中有五款存在活跃的 Windows 专属问题。问题模式集中在三种失败模式：（1）认证和凭据管理，（2）沙箱和权限策略冲突，（3）终端和 Shell 集成。在 Windows 优先可靠性测试上投入的工具，将拿下 Windows 企业开发者这一绝对数量最大的专业开发者群体。

### 🟡 Agent 编排是下一个主战场
每款工具都在独立地收敛到同一个架构问题：如何定义子 agent、管理其上下文继承、实施轮次预算并准确报告终止状态。具体机制各异（Claude Code 的 `maxTurns` 声明、Gemini 的子 agent 恢复逻辑、Codex 的 ACP 协议、Qwen 的托管 agent 基础设施），但底层需求完全相同。发布最可靠、可观测且可组合的多 agent 编排方案的工具，将定义下一个行业标准。

### 🔵 MCP 正在从扩展功能演变为基础设施
各工具的 MCP 工具链已从"能否调用外部服务器"演进到"如何在大规模场景下安全、审计和管理 MCP 访问"。逐工具信任摘要（Gemini CLI）、OAuth 作用域发现（Codex）、人工介入解密的加密工具审查（Codex）以及沙箱执行策略（Copilot CLI）都代表了同一成熟路径。MCP 不再是一个功能特性——它是基础设施。

### ⚪ 会话持久性作为差异化因素
Pi 对会话持久性和转录压缩的专注，结合 OpenCode 的 Somnia 会话规则持久化，表明对 **跨会话持久记忆** 的真实需求信号超出了简单的对话历史范畴。开发者希望规则、上下文和身份能够跨会话边界延续。这一需求目前在所有工具中都处于供给不足状态。

### 🟣 配额 / 容量错误处理决定可靠性预期
"选中的模型容量已满"伴随 5–6 分钟退避重试的报错（Codex #66251）以及 Claude Code 的容量路由失败，是整个生态中可见度最高的可靠性故障。Pro 订阅用户在长时间无法使用产品的情况下会选择退订。实时容量感知、备选路由和优雅降级是任何商业层级的基线预期。

---

*本报告基于六大代码仓库的公开 GitHub 数据编译。活跃度指标反映截至 2026-12-08 23:59 UTC 的 24 小时窗口。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, project names, usernames, version tags, file paths, API identifiers, issue/PR references as-is
4. Use natural technical Chinese in the register of a Chinese developer newsletter

Let me translate section by section:

Title: "Claude Code Skills Community Highlights Report" → "Claude Code Skills 社区动态亮点报告"

Then the metadata: Keep as-is except translate "Data snapshot" → "数据快照"

Section 1: Top Skills Ranking → "一、热门 Skills 排行"

Section 2: Community Demand Trends → "二、社区需求趋势"

Section 3: High-Potential Pending Skills → "三、待合并高潜力 Skills"

Section 4: Skills Ecosystem Insight → "四、Skills 生态洞察"

Let me translate each section carefully, maintaining natural Chinese technical register.

Tables need careful translation - keeping the content but making it read naturally in Chinese.

Let me go through it:
</think>


# Claude Code Skills 社区动态亮点报告

**仓库：** [anthropics/skills](https://github.com/anthropics/skills)  
**数据快照：** 2026-12-08

---

## 一、热门 Skills 排行

以下 PR 按贡献范围和技术深度筛选，代表了 50 个最受关注的 pull requests 中的最具价值贡献：

| # | PR | 作者 | 状态 | 亮点 |
|---|-----|---------|--------|------------|
| 1 | **[fix(mcp-builder): 支持 mcp≥2 的 streamable_http_client 导入及自定义请求头](https://github.com/anthropics/skills/pull/1742)** | Kuldeeep18 | OPEN | 适配 SDK v2.0 的破坏性变更；修复 `streamable_http_client` 重命名问题及通过 `create_mcp_http_client` 配置请求头。解决了 issue #1668。 |
| 2 | **[新增 notion-spec-to-implementation 和 quantitative-resume-auditor skills](https://github.com/anthropics/skills/pull/1245)** | mrdesouzaphd-cmyk | OPEN | 二合一 PR：可将产品规格/技术文档转换为 Notion 任务计划（含验收标准）；同时提供简历定量审计功能，赋能招聘工作流。 |
| 3 | **[fix(skill-creator): 隔离 trigger 评估并处理 Windows 及运行时故障](https://github.com/anthropics/skills/pull/1298)** | MartinCajiao | OPEN | 强化评估框架——修复了并行 worker 间的子进程冲突、Windows 上的 `select()` 失败，以及避免无关工具中断扫描流程等问题。 |
| 4 | **[webapp-testing: 在 with_server.py 中移除 shell=True](https://github.com/anthropics/skills/pull/1980)** | Pcmhacker-piro | OPEN | 安全修复（CWE-78），移除 `subprocess.Popen(..., shell=True)` 调用，规避在传递未做安全处理的用户名/UA 字符串时可能产生的命令注入风险。 |
| 5 | **[feat(skills): 新增 proofcore-contract-auditor 用于智能合约存证](https://github.com/anthropics/skills/pull/1771)** | ProofCore-Protocol | OPEN | 引入 Web3 开发者工具集：对 Solidity/Rust 合约进行静态分析，并通过零存储 Merkle 协议将审计证明锚定至 TON 区块链。 |
| 6 | **[新增 md2video-audio skill](https://github.com/anthropics/skills/pull/1703)** | 70v-Yoyo | OPEN | 零成本的 Markdown 转 MP4 方案：通过 Marp 将文档转换为演示幻灯片并配以拟真配音。 |
| 7 | **[新增 pyxel skill 用于复古游戏开发](https://github.com/anthropics/skills/pull/525)** | kitao | OPEN | 指导 Pixi.js/Pyxel 游戏引擎的实现、headless 输入驱动运行、帧状态检查及任务特定状态验证。 |
| 8 | **[新增 document-typography skill：AI 生成文档的排版质量控制](https://github.com/anthropics/skills/pull/514)** | PGTBoos | OPEN | 防止孤行/寡行问题、编号错位——系统性地解决每个 AI 生成文档都会面临的排版瑕疵。 |

---

## 二、社区需求趋势

Issues 揭示了四个高度集中的需求方向：

| 趋势 | 佐证 | Issue |
|-------|----------|-------|
| **安全与信任边界** | 安全漏洞：分发在 `anthropic/` 命名空间下的社区 skills 可冒充官方技能。 | [#492](https://github.com/anthropics/skills/issues/492) — 46 条评论 |
| **工作流共享机制** | 组织级技能共享功能缺失；用户需手动分发 `.skill` 文件。 | [#228](https://github.com/anthropics/skills/issues/228) — 17 条评论，👍8 |
| **评估可靠性** | `run_eval.py` 报告所有查询触发率为 0%；`claude -p` 始终无法触发 skills/commands。 | [#556](https://github.com/anthropics/skills/issues/556) — 13 条评论，👍7 |
| **跨平台健壮性** | 并行评估 worker 的 UUID 交叉匹配导致误报；Windows `AF_UNIX` 崩溃；YAML 标量解析不一致。 | [#1352](https://github.com/anthropics/skills/issues/1352)，[#1120](https://github.com/anthropics/skills/issues/1120) |

**新兴提案方向**（来自 issue 提案）：

- **Agent 记忆优化**：紧凑的符号化表示法，以降低长时运行 Agent 的上下文开销。 | [#1329](https://github.com/anthropics/skills/issues/1329)
- **推理质量门禁**：任务前校准 → 对抗性审查 → 交付验证的完整流程。 | [#1385](https://github.com/anthropics/skills/issues/1385)

---

## 三、待合并高潜力 Skills

这些 PR 具有活跃的技术价值，有望近期合并：

| Skill / 修复 | PR | 亮点 |
|-------------|-----|-----------------|
| **proofcore-contract-auditor**（Web3 智能合约分析 + TON 区块链锚定） | [#1771](https://github.com/anthropics/skills/pull/1771) | 全新领域；覆盖 Web3 审计与存证工作流。 |
| **md2video-audio**（Markdown → 带配音 MP4） | [#1703](https://github.com/anthropics/skills/pull/1703) | 零成本内容再利用；文档团队高实用价值。 |
| **pyxel**（复古游戏开发） | [#525](https://github.com/anthropics/skills/pull/525) | 面向创意/教育细分领域；作者本人即 Pyxel 维护者。 |
| **notion-spec-to-implementation**（规格文档 → Notion 任务计划） | [#1245](https://github.com/anthropics/skills/pull/1245) | 打通产品规格与项目管理之间的壁垒。 |
| **document-typography**（孤行/寡行控制） | [#514](https://github.com/anthropics/skills/pull/514) | 影响面极广——所有 AI 生成文档都存在此类问题。 |
| **scnet-hpc**（通过 SSH/Slurm 操作 HPC 集群） | [#1615](https://github.com/anthropics/skills/pull/1615) | 面向 HPC/科学计算用户；支持 profile 化工作流。 |

---

## 四、Skills 生态洞察

> **社区最集中的诉求在于生产级加固**——安全强化（shell 注入防护、命名空间信任边界）、跨平台可靠性（Windows 兼容性、并行评估正确性）以及评估工具链的完整性——**这表明 Claude Code skills 正从功能扩展阶段转向生态稳健性建设。**

---

*本报告数据来源于公开 GitHub 数据（anthropics/skills）。状态截至 2026-12-08。*

---

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the Markdown structure intact
2. Keep URLs, version numbers, issue numbers, code references as-is
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or explanation

Let me go through and translate section by section:

**Header**: "Claude Code Community Digest" → "Claude Code 社区日报"

**Date**: "December 8, 2026" → "2026年12月8日"

**Today's Highlights section**:
- "v2.1.339" stays as-is
- "rolls out Haiku 5.5 support across AWS Bedrock, Vertex AI, and Azure Foundry" → "正式支持 Haiku 5.5，覆盖 AWS Bedrock、Vertex AI 和 Azure Foundry"
- "expanding model options for developers" → "为开发者拓展了模型选项"
- "The release also introduces..." → "此次更新还引入了..."
- "a multi-account continuity prompt" → "多账户连续性提示"
- "when sessions detect account changes" → "当会话检测到账户变更时"
- "However, a **critical regression** is affecting users" → "然而，一个**严重回归问题**正影响用户"
- "since December 5th" → "自12月5日以来"
- "Claude Code's Chrome extension" → "Claude Code 的 Chrome 扩展程序"
- "is blocking all Amazon.com domains" → "正在屏蔽所有 Amazon.com 域名"
- "including critical business tools" → "包括重要的业务工具"
- "with 'not allowed due to safety restrictions' errors" → "报错'由于安全限制不允许访问'"

**Releases section**:
- "Release Date" → "发布日期"


- The table content needs translation

**Hot Issues section**:
- "🔥 Critical Bugs" → "🔥 严重缺陷"
- "The most-upvoted feature request by far" → "迄今为止获得最多投票的功能需求"
- "Users want seamless switching" → "用户希望在不同账户之间无缝切换"
- "Why it matters" sections need to be translated naturally

**Key PR Progress section**:
- "Notable" → "值得注意的是"
- Table content translation

**Feature Request Trends section**:
- "Analyzing the issue queue reveals" → "分析 Issue 队列可发现"
- "these dominant themes" → "以下主导主题"

**Developer Pain Points section**:
- Structure the pain points in natural Chinese, starting with the most critical issue affecting users

. The Amazon.com blocking crisis represents the most urgent concern, impacting e-commerce developers, AWS users, and those depending on Amazon services, requiring immediate attention. Multi-account management friction compounds this, as developers managing both personal and work accounts encounter constant logout cycles that disrupt workflow. Additionally, auth system synchronization failures create a catch-22 scenario where legitimate users get locked out despite successful Trust & Safety verification.
</think>


# Claude Code 社区日报

## 2026年12月8日

---

## 今日要闻

**v2.1.339** 正式支持 Haiku 5.5，覆盖 AWS Bedrock、Vertex AI 和 Azure Foundry，为开发者拓展了模型选项。此次更新还引入了多账户连续性提示——当会话检测到账户或组织变更时，终端会发出提醒。不过，一个**严重回归问题**正在影响用户：自12月5日起，Claude Code 的 Chrome 扩展程序屏蔽了所有 Amazon.com 域名，包括 Seller Central、KDP 报告等关键业务工具在内，均报错"由于安全限制不允许访问"。

---

## 版本发布

### v2.1.339
**发布日期：** 2026年12月8日

| 更新项 | 说明 |
|--------|------|
| **Haiku 5.5 支持** | 在 Bedrock、Vertex 和 Foundry 提供商的 `/model` 中新增 Haiku 5.5 |
| **多账户提示** | 当会话检测到账户或组织变更时，终端现在会发出警告，提供退出、切换登录或复制选项 |
| **不再询问选项** | 提示中新增了持久化忽略选项 |

**下载地址：** [github.com/anthropics/claude-code/releases/tag/v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

---

## 热门 Issue

### 🔥 严重缺陷

**1. [BUG] Claude in Chrome 屏蔽了整个 amazon.com（12月5日回归）**
Issue [#114233](https://github.com/anthropics/claude-code/issues/114233) | 178 条评论 | 201 个 👍

自12月5日以来，Claude Code Chrome 扩展程序屏蔽了所有 Amazon 域名，波及 Amazon Ads、KDP 报告和产品页面。Windows 专用变体（#114393，19条评论）证实该问题同时影响两个平台。**影响范围：** 对电商开发者和小卖家影响严重。社区正在积极调试中，尚未定位根本原因。

**2. [BUG] 账户经 Trust & Safety 恢复后认证仍阻止登录**
Issue [#51588](https://github.com/anthropics/claude-code/issues/51588) | 15 条评论 | 11 个 👍

成功申诉解封的用户仍然无法登录，表明 T&S 系统与认证系统之间存在同步问题。**影响范围：** 使已解决争议的合法用户被拒之门外。

---

### 💡 功能需求

**3. [FEATURE] Claude Desktop 应用内多账户管理**
Issue [#18435](https://github.com/anthropics/claude-code/issues/18435) | 274 条评论 | 1,166 个 👍

迄今为止获得最多投票的功能需求。用户希望在 Desktop 应用中直接在多个 Claude 账户/配置文件之间无缝切换。**为何重要：** 同时管理个人、工作和客户账户的资深用户面临频繁登出/登入的困扰。v2.1.339 的多账户提示解决了部分问题，但应用内配置文件管理仍有需求。

**4. [FEATURE] 在所有入口支持 Passkey（WebAuthn）登录**
Issue [#84862](https://github.com/anthropics/claude-code/issues/84862) | 69 条评论 | 263 个 👍

请求使用平台安全密钥（YubiKey、Face ID、Touch ID）实现无密码认证。**为何重要：** 安全意识强的开发者和企业用户需要抗钓鱼、无摩擦的登录体验。

**5. [FEATURE] Desktop 侧边栏：可配置的会话分组上限**
Issue [#104506](https://github.com/anthropics/claude-code/issues/104506) | 11 条评论 | 16 个 👍

用户希望能控制每个分组在折叠成"展开更多"前显示的会话数量。**为何重要：** 对于并发项目较多的用户，可改善导航体验。

**6. [FEATURE] 将超出范围发现捕获为待办，到达目标后停止**
Issue [#112120](https://github.com/anthropics/claude-code/issues/112120) | 9 条评论 | 11 个 👍

建议自动捕获偏离主题的发现，而非询问"要不要顺便修复……？"**为何重要：** 减少中断疲劳，确保在专注会话中不会遗漏任何发现。

**7. [FEATURE] 侧边栏会话状态颜色标识**
Issue [#89531](https://github.com/anthropics/claude-code/issues/89531) | 4 条评论 | 6 个 👍

当前状态指示器仅显示繁忙/空闲/休眠。用户希望直观区分"已完成""等待我操作"和"已卡住"等状态。**为何重要：** 一目了然地改善会话管理。

**8. [FEATURE] 开放整个 Desktop UI 供 Mod 主题定制**
Issue [#110545](https://github.com/anthropics/claude-code/issues/110545) | 3 条评论 | 8 个 👍

当前主题 Mod（`$.theme.set`）不会应用到聊天标签页等区域。**为何重要：** 投入定制主题的用户期望一致的视觉体验。

---

### 🐛 值得关注的问题

**9. [BUG] 尽管设置了日语语言规则，回复仍漂移为英语**
Issue [#96326](https://github.com/anthropics/claude-code/issues/96326) | 27 条评论 | 45 个 👍

尽管 CLAUDE.md 规则要求日语回复，模型在读取英语工具输出后仍会切换回英语。**为何重要：** 破坏国际化工作流程；纠正不会持续生效。

**10. [BUG] 后台会话在新会话 ID 下继续运行**
Issue [#87984](https://github.com/anthropics/claude-code/issues/87984) | 10 条评论 | 4 个 👍

使用左箭头将会话置于后台会创建带有新 ID 的重复会话。`--resume` 同时显示两者，造成混乱。**影响：** 破坏用户对会话连续性的预期。

---

## 重要 PR 进展

**过去24小时内合并/关闭的2个 Pull Request：**

| PR | 作者 | 摘要 | 状态 |
|----|------|------|------|
| [#25879](https://github.com/anthropics/claude-code/pull/25879) | hrishikeshs | **persistent-identity 插件**——跨 Claude Code 实例的命名和记忆 | Closed |
| [#65286](https://github.com/anthropics/claude-code/pull/65286) | tianming-1996 | 修复插件发现——为 `plugin-dev` 补充缺失的 `plugin.json` 清单 | Closed |

**值得注意：** persistent-identity 插件使 Magnus（Emacs）等编排工具能够为每个 AI Agent 赋予持久化名称和记忆文件，从而支持并行多 Agent 工作流。

---

## 功能需求趋势

分析 Issue 队列可发现以下主导主题：

| 趋势 | 热度 | 代表 Issue |
|------|------|-----------|
| **多账户/配置文件管理** | 极高 | #18435（1,166 👍） |
| **认证现代化**（Passkey、SSO） | 高 | #84862（263 👍） |
| **UI/UX 定制化**（主题、侧边栏、状态标识） | 中高 | #89531、#110545、#104506 |
| **后台任务改进** | 中 | #115064（自动合并）、#113956（空闲压缩） |
| **跨平台一致性** | 中 | Amazon 屏蔽问题影响 macOS/Windows/Linux |
| **语言/模型行为一致性** | 中 | #96326（日语漂移） |
| **远程/移动端同步** | 中低 | #112743、#114361 |
| **无障碍功能** | 低 | #109207（屏幕阅读器支持） |

---

## 开发者痛点

1. **🔒 Amazon.com 屏蔽危机**
   12月5日的回归问题是最紧迫的痛点——波及电商开发者、AWS 用户和所有依赖 Amazon 集成的用户。社区迫切需要紧急修复。

2. **🔄 多账户切换摩擦**
   同时管理个人/工作账户的开发者面临频繁登出登入的困扰。功能需求（#18435）已积累超过1,100个赞同，表明这是许多人工作流中的阻塞性问题。

3. **🔐 认证系统同步失败**
   已通过 Trust & Safety 审核的用户仍然无法登录（#51588）。这制造了一个尴尬的困境——合法用户被拒之门外。

4. **🌍 语言/规则一致性**
   模型行为漂移（工具输出后切换为英语，尽管设置了日语规则）损害了开发者对 Claude Code 国际化工作流程的信心。

5. **🧩 插件生态缺口**
   硬编码路径（#31388）、清单缺失（#65286）、Windows 大小写敏感性 bug（#85786）等揭示了插件开发体验中的摩擦点。

6. **📱 Desktop 与移动端体验差距**
   设备间侧边栏同步（#112743）和远程控制可靠性（#114361）显示跨平台体验仍有差距。

---

*日报基于 2026年12月8日 [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) 的活动数据生成*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate this entire English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure
2. Keep URLs, link targets, code spans, code blocks, numbers, dates, issue numbers, PR numbers, version tags, file paths, and API/config identifiers in their original form
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the whole output

Let me translate section by section:

**1. Today's Highlights**

"The Codex team shipped a rapid-fire sequence of eight `rust-v0.176.0-alpha.*` releases in the last 24 hours, signaling an active stabilization push on the Rust core. Community attention is dominated by two compounding problems: a cross-account **quota-depletion anomaly** now tracking 119 comments, and a wave of **"Selected model is at capacity"** errors hitting Pro-tier users on Windows and macOS with 300–374s backoff delays. On the PR side, a cluster of `copyberry[bot` pull requests landed — notably adding Windows MCP named-pipe support, loopback-HTTP gateway URLs, encrypted MCP tool review in Guardian, and Vertex AI Lite/tool-mode preservation — indicating meaningful progress on enterprise and cross-platform scenarios."

**2. Releases**

"8 alpha releases — `rust-v0.176.0-alpha.32` through `rust-v0.176.0-alpha.39`"
"All eight releases carry the same tag description (`Release 0.176.0-alpha.*`). The rapid cadence (mean ~3 h between tags) points to an active nightly or CI-driven push on the Rust component of Codex CLI. No breaking changes or feature tags are advertised in the release notes; users are encouraged to pin to a known-good release if encountering regressions. ([Release list](https://github.com/openai/codex/releases))"

**3. Hot Issues**


Now I'm looking at the top issues by engagement. Issue #41220 involves abnormal quota depletion with cross-account implications, marked as high priority affecting all subscription tiers. Issue #57641 covers Terminal CLI `@Browser` failures on Windows 11 after a recent desktop update, impacting developers using browser-based workflows, with a workaround of downgrading available. Issue #64238 involves Codex stopping tasks with "Extra care for cybersecurity" without clarity on what triggered the safety check, affecting macOS Darwin 25.5.0 and Linux VPS users.

Continuing through the remaining issues: #62732 shows CLI local file links opening in the sidebar viewer instead of the OS default application despite `file_opener` configuration, breaking standard dev workflows. #43163 has GPT-6 Astra consistently returning `invalid_prompt` errors for benign prompts on Windows, suggesting a server-side validation issue. #57620 shows worktree icons missing from the sidebar after a desktop update on Apple Silicon macOS, indicating a UI regression. #63818 presents a blank last turn diff after successful edits while Unstaged displays `+1 −1`, a rendering regression on macOS. #59410 involves "Account authentication unavailable" errors on Windows where `chatgpt_account_id` is missing from tokens.

Moving forward, #60379 has intermittent zero `cached_tokens` reported on stable persistent WebSocket connections despite identical prompts, creating observability gaps. #66251 generates Pro 500 errors across three models with 300-374 second retry delays on Windows, likely tied to broader capacity issues. On the PR side, #66340 adds support for Enterprise consumption plans with proper workspace plan recognition for auth and rate-limiting, while #66328 enables Cloud CLI connections with local execution requirements by relaxing CLI restrictions on managed settings.

The remaining PRs handle infrastructure improvements: #66319 allows loopback HTTP for gateway URLs to support local development environments, #66317 extends MCP named-pipe support to Windows with listener verification, #66316 fixes exit resume behavior for parent-owned sub-agents, #66315 streamlines consecutive Dot replies in the terminal UI, and #66314 ensures async messages are retained in Guardian review history.

Later PRs address encryption and platform-specific issues: #66308 enables Guardian to review encrypted MCP tool calls, #66300 stabilizes exec-server, network proxy, and TUI tests with race condition fixes, and #66296 applies Windows sandbox read permissions before launch to prevent elevated command failures.

For discussions, there's a proposal for hierarchical project structures with instruction inheritance and reusable policies, a question about recovery workflows for Codex Desktop failures, and clarification that the CLI requires `OPENAI_API_KEY` to be set.

On the showcase side, a Codex Engineering Kit beta is seeking Windows testers, a CSV comparison tool demonstrates robust test design, an invoice reconciliation app built with Codex detects reference-level mismatches, and Somnia provides local memory persistence for conversation rules.

The main feature gaps are around context and project inheritance transparency—developers need to see what instructions and policies apply to their tasks—and improvements to the Command Center interface.

Looking at the broader pain points, quota accounting opacity is the biggest issue with 119 comments, followed by model capacity errors affecting Pro users, Windows authentication problems, inconsistent CLI link resolution, gaps in encrypted tool review for enterprises, and insufficient observability in streaming and caching systems.

I'm translating this into natural technical Chinese while keeping the structure and key terminology intact.
</think>


# OpenAI Codex 社区日报 — 2026-12-08

---

## 1. 今日要闻

Codex 团队在过去 24 小时内密集发布了 8 个 `rust-v0.176.0-alpha.*` 版本，表明 Rust 核心代码正处于积极的稳定化推进阶段。社区关注焦点集中在两个相互叠加的问题上：一是跨账户**配额异常消耗**现象，相关追踪讨论已达 119 条评论；二是大量 Pro 档用户在 Windows 和 macOS 上遭遇 **"Selected model is at capacity"** 错误，重试间隔长达 300–374 秒。在 PR 侧，一批来自 `copyberry[bot` 的合并请求集中落地——其中包括新增 Windows MCP 命名管道支持、loopback-HTTP 网关 URL、Guardian 加密 MCP 工具审查以及 Vertex AI Lite/tool-mode 配置保持等功能，标志着企业级和跨平台场景取得了实质性进展。

---

## 2. 版本发布

> **8 个 alpha 版本 — `rust-v0.176.0-alpha.32` 至 `rust-v0.176.0-alpha.39`**

全部 8 个版本的标签描述一致（`Release 0.176.0-alpha.*`）。发布节奏之快（平均约每 3 小时一个 tag）表明 Codex CLI 的 Rust 组件正在接受持续的 CI 或夜间构建推送。发布说明中未披露破坏性变更或功能特性标记；建议遇到回退问题的用户锁定一个已知可用的版本。([发布列表](https://github.com/openai/codex/releases))

---

## 3. 热门 Issue

| # | Issue | 为何重要 | 社区信号 |
|---|-------|---------|---------|
| **#41220** | [配额异常消耗与用量核算不一致（跨报告追踪）](https://github.com/openai/codex/issues/41220) | 这个元级追踪帖现已汇总了数十份独立报告，反映 Codex 消耗订阅配额的速率远超用量指标或 Token 计数所能解释的水平。这是仓库中活跃度最高的 Issue（119 条评论，23 个 👍），Pro 和 Plus 档用户均报告在会话中途配额突然耗尽，却无对应 API 活动记录。 | 高优先级；影响所有订阅档位。社区成员正在大规模分享 `codex doctor` 诊断结果。 |
| **#57641** | [Windows 11 桌面更新 `26.1023.6123.0` 后 Terminal CLI `@Browser` 报"browser access host unavailable"](https://github.com/openai/codex/issues/57641) | 近期桌面应用更新引入的回归问题，导致 Windows 11（Brave + pwsh）上 CLI 的 `@Browser` 工具失效，70 条评论、52 个 👍。该工具对于自动化浏览器工作流的开发者至关重要。 | 用户已在全新安装环境确认该回归；当前变通方案是降级桌面应用版本。 |
| **#64238** | [Codex 以"Extra care for cybersecurity"理由停止任务——未说明是哪项操作触发了审查](https://github.com/openai/codex/issues/64238) | 安全检查在未披露具体触发原因的情况下阻止任务执行，导致开发者无法自我修正也无法提交精准的 Bug 报告。报告环境为 macOS Darwin 25.5.0；同样影响 Linux VPS 工作流。 | 安全反馈的不透明性是社区反复提及的痛点；用户需要可操作的错误提示。 |
| **#62732** | [CLI 本地文件链接在侧边栏查看器中打开，而非系统默认应用——`file_opener` 配置无效](https://github.com/openai/codex/issues/62732) | 在 macOS（Ghostty 1.4.1）上点击 TUI 中的本地文件链接会打开 Codex 内置查看器，而非操作系统指定的应用程序，尽管 `file_opener` 配置已正确设置。35 个 👍 表明用户对正确链接解析的需求强烈。 | 破坏了标准的开发工作流（用 `less` 打开日志、用预览应用打开 PDF 等）。 |
| **#43163** | [GPT-6 Astra 对 Windows 上无害提示词返回 `invalid_prompt`](https://github.com/openai/codex/issues/43163) | GPT-6 Astra 在 Windows 上持续对正常提示词返回 `invalid_prompt`，涉及多台不同 PC 与同一账号。影响了众多 Pro 用户所依赖的旗舰模型。 | 模型行为回归；跨设备可复现性表明问题根源在服务端验证逻辑，而非本地配置。 |
| **#57620** | [桌面更新 `26.1023.50603` 后 macOS 工作树图标从侧边栏消失](https://github.com/openai/codex/issues/57620) | 桌面应用更新后在 Apple Silicon macOS 上工作树在侧边栏中的可视化消失。这对通过 Codex 管理多分支 Git 工作流的用户影响较大。 | 19 个 👍；在特定构建版本中引入，表明是近期的 UI 回归。 |
| **#63818** | [Codex 辅助编辑成功后最后轮次 diff 为空白，但 Unstaged 显示 `+1 −1`](https://github.com/openai/codex/issues/63818) | 在 macOS 上 Codex 辅助代码编辑后，diff 显示面板中最后一轮次显示为空白，而 Unstaged 面板正确反映了 `+1 −1` 的变更。这阻碍了 AI 辅助变更的审查和确认。 | diff 渲染管线中的 UI 回归；间歇性但可复现。 |
| **#59410** | [Windows 上报"Account authentication unavailable"——`chatgpt_account_id` 缺失，workspaceRouting 为 null](https://github.com/openai/codex/issues/59410) | 在 Windows（Microsoft Store MSIX，Codex CLI `0.166.0-alpha.5.1`）上认证失败，报告 `tokens lack chatgpt_account_id`，尽管 ChatGPT 网页端工作正常。影响 Free 档用户，指向 CLI 认证路径的分叉问题。 | CLI 路径上的认证回归；影响新用户引导和非 SSO 用户群体。 |
| **#60379** | [持久 WebSocket 连接上稳定请求出现间歇性 `cached_tokens` 为零](https://github.com/openai/codex/issues/60379) | 持久化 Codex WebSocket 连接在结构完全相同的重复请求下报告 `cached_tokens` 为零。缓存诊断数据始终不可用，影响成本可见性和性能调优。 | 缓存层可观测性缺口；用户无法区分缓存命中与未命中。 |
| **#66251** | [Pro 500 在 3 个模型上均报"Selected model is at capacity"，Windows 重试延迟 307–373 秒](https://github.com/openai/codex/issues/66251) | Pro 500 订阅者在 Windows 上看到全量 3 个可用模型均报容量错误，重试窗口长达 5–6 分钟，使 Codex 实际不可用。2026-12-07 开立，目前已累计 7 条评论。 | 可能与 #41220 追踪的更广泛的容量错误波相关；紧急程度高。 |

---

## 4. 重要 PR 进展

| PR | 标题 | 变更内容及意义 |
|----|-----|-------------|
| **#66340** | [支持企业消费计划（Consumption Plans）](https://github.com/openai/codex/pull/66340) | 在认证和速率限制响应中识别 `hc_consumption`、`law` 和 `finserv` 工作区计划，使企业档位的托管配置和线程用量报告得以启用。 |
| **#66328** | [允许在有本地执行要求时建立 Cloud CLI 连接](https://github.com/openai/codex/pull/66328) | 移除当托管设置限制了本地执行模式（沙箱、Web 搜索等）时 CLI 对 Cloud 连接的拒绝逻辑，因为 Cloud 会独立选择其任务策略。 |
| **#66319** | [允许网关基础 URL 使用 loopback HTTP](https://github.com/openai/codex/pull/66319) | 将 `gateway.base_url` 的 HTTPS 限制放宽，允许接受 loopback HTTP（`http://127.0.0.1`、`http://localhost`），以支持本地网关注册和气隙环境开发。 |
| **#66317** | [在 Windows 上支持启动器提供的 MCP 命名管道](https://github.com/openai/codex/pull/66317) | 将启动器提供的 MCP 端点接受机制扩展至 Windows（此前仅支持 Unix），新增一种本地传输方式，使 Codex 能够在发送 MCP 流量前验证监听器。 |
| **#66316** | [修复父进程拥有的子代理的退出恢复提示](https://github.com/openai/codex/pull/66316) | 嵌入式服务器关闭后，父进程拥有的子代理现通过根会话重新打开，而非将用户导向已失效的子代理视图。 |
| **#66315** | [简化 TUI 中连续 Dot 回复的展示](https://github.com/openai/codex/pull/66315) | 在同一 Dot 交换的连续消息中隐藏冗余的父级引用，减少对话记录的视觉噪音。 |
| **#66314** | [在 Guardian 审查历史中保留已投递的异步消息](https://github.com/openai/codex/pull/66314) | Guardian 审查现保留已回复的异步消息，防止孤立的"Yes/No"回复在审查记录中失去上下文。 |
| **#66308** | [为 Guardian 准备加密 MCP 工具调用的审查能力](https://github.com/openai/codex/pull/66308) | 用资格标志对加密 MCP 工具进行门控，并将原始工具调用和 Schema 传递给 Guardian，使 OpenAI Responses 能够解密参数供人工审查。 |
| **#66300** | [稳定化 exec-server、网络代理和 TUI 测试](https://github.com/openai/codex/pull/66300) | 修复了 exec-server keepalive tick、网络代理 `CONNECT` 和中继背压测试中的竞态条件，以及 TUI 启动相关问题。 |
| **#66296** | [在启动前应用所需的 Windows 沙箱读取权限](https://github.com/openai/codex/pull/66296) | 在提升权限的 Windows 沙箱启动前尽力重新读取 ACL，防止后台 ACL 读取辅助进程忙碌时第一条命令执行失败。 |

---

## 5. 热门讨论

### Ideas
| # | 标题 | 摘要 |
|---|-----|-----|
| **#66171** | [超越嵌套文件夹：支持指令继承、覆盖与可复用策略的层级化项目结构](https://github.com/openai/codex/discussions/66171) | 提议一种层级化项目结构，使父级指令能够级联至子任务，并支持覆盖能力和可复用策略块——直击 issue #65595 提出的上下文继承缺口。 |

### Q&A
| # | 标题 | 摘要 |
|---|-----|-----|
| **#64176** | [Codex Desktop 这两类故障有哪些官方恢复和诊断步骤？](https://github.com/openai/codex/discussions/64176) | 作者整合了两个活跃的 Bug 报告并请求官方恢复工作流指引；反映出亟需更好的公开诊断文档。 |
| **#66043** | [[已解答] Codex 提示 `Missing environment variable: OPENAI_API_KEY`，但该变量明明存在](https://github.com/openai/codex/discussions/66043) | CLI 报告 `OPENAI_API_KEY` 缺失，但该变量已正常导出；`codex exec` 正常工作，指向主 CLI 入口点中的变量作用域问题。 |

### Show and Tell
| # | 标题 | 摘要 |
|---|-----|-----|
| **#63143** | [征集 3–5 名 Windows 测试人员：独立 Codex Engineering Kit](https://github.com/openai/codex/discussions/63143) | 作者发布 CEK v1.1.0-beta.2 for Windows 版本，征集测试人员参与独立 Codex Engineering Kit 的开发——社区工具正在获得更多关注。 |
| **#64869** | [当供应商同时移动行和列时，测试 CSV 比较工具](https://github.com/openai/codex/discussions/64869) | 演示 Codex 辅助的离线 CSV 比较工具，附带三行 fixture 测试；展示了针对结构性变更的鲁棒测试设计方法。 |
| **#66254** | [用 Codex 构建：总额相等的电子表格仍可能隐藏两张发票/付款的差异](https://github.com/openai/codex/discussions/66254) | 演示一款浏览器本地运行的发票/付款对账应用（v1.3.2），即使净总额相等也能捕捉对账级差异——完全使用 Codex 构建。 |
| **#66147** | [Somnia：在聊天中记住你说过规则的本地记忆工具（开源）](https://github.com/openai/codex/discussions/66147) | 一位 19 岁学生构建的开源工具，能将每次对话中声明的规则（"使用 pnpm，不用 npm"）持久化为本地记忆，有机地解决了跨会话上下文丢失问题。 |

---

## 6. 功能需求趋势

从 Issues 和 Discussions 中聚合的高频信号：

| 主题 | 证据 |
|------|------|
| **上下文与项目继承透明度** | Issue #65595（"显示每个 Codex 任务继承了哪些项目上下文"）和 Discussion #66171 均要求明确展示任务携带了哪些指令、策略和来源——尤其在工作树和远程工作区之间。 |
| **Command Center UX 改进** | 两个同步的类 PR 请求（#66336、#66337）呼吁提供切换开关，在聊天选择后自动关闭 Command Center 侧边栏，减少两步式关闭的重复操作。 |
| **可操作的安全/阻断提示** | Issue #64238（及大量其他 issue 呼应）反复要求安全阻断消息明确指出*哪项操作*触发了审查，而非仅返回泛化的警告。 |
| **集成 Codex 的 Android 浏览器应用** | Issue #49508 请求开发集成 Codex 的专用 Android 网页浏览器——反映出移动优先 AI 编码工作流的市场需求。 |
| **每次对话的规则持久化** | Discussion #66147（Somnia）和社区普遍反馈均指出，在聊天中声明的项目规则在下一次会话中就会丢失——这一缺口目前 Codex 内置的记忆功能尚未填补。 |

---

## 7. 开发者痛点

1. **配额核算不透明** — 配额异常消耗追踪帖（#41220，119 条评论）是最清晰的信号：开发者无法将 Codex 报告的用量与自己统计的 Token 数量或 API 日志进行核对，动摇了对计费模型的信任。
2. **规模化场景下模型容量错误** — 多条 issue（#66251、#66178、#65901、#66277）均报告 Pro 档用户在 macOS、Windows、Linux 上收到全模型"Selected model is at capacity"错误，重试间隔 300–374 秒。问题跨越多个操作系统和网络环境，指向服务端限流或账户路由层面的问题。
3. **Windows 认证回归** — 多条 issue（#59410、#63967、#52874）集中暴露了 Windows 特有的认证失败问题，包括 FIDO2/Advanced Account Security 冲突和工作区设置验证阻断，表明 Windows 认证路径的测试覆盖不如 macOS 充分。
4. **CLI 链接解析不一致** — 本地文件链接在 Codex 侧边栏查看器中打开而非系统默认应用（#62732）是反复出现的交互体验投诉，目前尚无变通方案。
5. **加密 MCP 工具审查缺口** — 新合并的 PR #66308 承认 Guardian 若无 Schema 上下文则无法审查加密的 MCP 工具调用——这是企业级部署必须解决的安全可观测性缺口。
6. **流式传输与缓存的可观测性缺口** — Issue #60379 和 #64124 揭示，泛化的"stream disconnected"和"cached_tokens = 0"消息掩盖了多种截然不同的失败模式，使自定义 Provider 环境下的调试困难重重。

---

*日报数据来源：公开 GitHub 数据 — github.com/openai/codex — 2026-12-08*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through it carefully and translate while preserving all the formatting, technical terms, and structure.

Key things to remember:
- Output ONLY the translation, no preamble or explanation
- Preserve all Markdown structure
- Keep URLs, code, numbers, dates verbatim
- Keep project names, issue numbers, file paths as-is
- Use natural technical Chinese register
- Translate the Chinese user request at the bottom too (the rules section), but the user says "Output ONLY the translation" - so I should translate the report content itself. The rules at the bottom are in English, but they're part of the source material to translate.

Wait, looking at the rules section at the bottom - those are in English and appear to be additional instructions to me about how to format the output. But the user says "Output ONLY the translation" - so I should translate the entire document including those rules.

Let me translate this section by section:

1. Title and intro paragraph
2. Releases section with table
3. Hot Issues (10 items)
4. Key PR Progress (10 items)
5. Feature Request Trends with table
6. Developer Pain Points (8 items)
7. Footer/digest note
8. Rules section

Let me do this carefully:
</think>


# Gemini CLI 社区速报 — 2026-12-08

## 今日要点

团队发布了 **v0.72.1** 作为补丁版本，并将夜间构建推进至 **v0.73.0-nightly.20261208**，新增了 GCP 沙箱镜像生命周期标记功能。问题追踪器中充斥着关键智能体稳定性问题：子智能体恢复逻辑、通用智能体挂起、以及浏览器子智能体失败均标记为 P1。PR 方面，围绕 MCP 信任验证的重大安全加固和新的按工具超时配置正在积极审查中。

---

## 版本发布

| 版本 | 类型 | 摘要 |
|---------|------|---------|
| **v0.73.0-nightly.20261208.g1de1add13** | Nightly | 自动版本更新；包含已废弃沙箱镜像的 GCP 生命周期标记 |
| **v0.72.1** | Patch | 从 `#30268` 精选修复 cherry-pick 至 `release/v0.72.0-pr-30415` 分支，修复了一个回归问题 |

> **完整变更日志**: https://github.com/google-gemini/gemini-cli/compare/v0.72.0...v0.72.1

---

## 热门议题

### 1. 子智能体达到 MAX_TURNS 后仍报告 GOAL 成功 [#22323](https://github.com/google-gemini/gemini-cli/issues/22323)
**优先级: P1 | 评论: 14 | 👍 2**

`codebase_investigator` 子智能体在达到最大轮次限制而未完成分析时，仍错误地报告 `status: "success"` 且 `Termination Reason: "GOAL"`。这掩盖了真实的失败状态，损害了智能体输出的可信度。社区正在积极调试此行为。

### 2. 通用智能体无限挂起 [#21409](https://github.com/google-gemini/gemini-cli/issues/21409)
**优先级: P1 | 评论: 8 | 👍 8**

每当 Gemini CLI 委托给通用智能体时，它就会无限挂起——即使执行文件夹创建这类简单操作也是如此。用户曾等待长达一小时。手动指示模型避免使用子智能体可临时解决问题，暗示问题出在智能体编排层面。

### 3. 基于模型 Bash 亲和性的零依赖 OS 沙箱 [#19873](https://github.com/google-gemini/gemini-cli/issues/19873)
**优先级: P2 | 评论: 9 | 👍 1**

一个雄心勃勃的提案，利用 Gemini 3 原生的 bash 能力实现无需外部依赖的 OS 级沙箱。这可以通过 POSIX 工具链直接路由执行意图来提升安全性并减少工具调用开销。

### 4. AST 感知的文件读取、搜索和映射 [#22745](https://github.com/google-gemini/gemini-cli/issues/22745)
**优先级: P2 | 评论: 7 | 👍 1**

一个追踪调查的 epic，研究 AST 感知工具（如 AST grep）以实现精准代码发现——减少全文件读取带来的 token 膨胀并提升导航精度。

### 5. Gemini 不够频繁使用技能和子智能体 [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)
**优先级: P2 | 评论: 7 | 👍 0**

用户反映 Gemini 会忽略自定义技能（如 `gradle`、`git`），即使任务与其直接相关。模型只在明确指示时才会调用它们，限制了自动化效果。

### 6. 浏览器智能体忽略 settings.json 覆盖配置 [#22267](https://github.com/google-gemini/gemini-cli/issues/22267)
**优先级: P2 | 评论: 5 | 👍 0**

浏览器智能体完全忽略全局或项目级 `settings.json` 中的配置覆盖，导致用户的自定义期望（如 `maxTurns`）无法生效。

### 7. 智能体在随机位置创建临时脚本 [#23571](https://github.com/google-gemini/gemini-cli/issues/23571)
**优先级: P2 | 评论: 4 | 👍 0**

当 shell 执行受限时，模型会在多个目录中生成编辑脚本，给干净提交带来额外的清理负担。

### 8. 智能体应劝阻破坏性行为 [#22672](https://github.com/google-gemini/gemini-cli/issues/22672)
**优先级: P2 | 评论: 4 | 👍 1**

请求在模型考虑 `git reset --force` 等破坏性命令时提供更安全的默认值，尤其是复杂的 git 操作和资源管理场景。

### 9. Bug 报告缺少子智能体上下文 [#21763](https://github.com/google-gemini/gemini-cli/issues/21763)
**优先级: P1 | 评论: 2 | 👍 0**

通过 `/bug` 生成的 bug 报告只捕获主会话，遗漏了子智能体上下文。这阻碍了多智能体工作流的调试。

### 10. 浏览器子智能体在 Wayland 下失败 [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)
**优先级: P1 | 评论: 4 | 👍 1**

浏览器子智能体在基于 Wayland 的 Linux 环境中无法运行，限制了跨平台可用性。

---

## 重点 PR 进展

### 1. MCP 安全加固：按工具信任摘要 [#30669](https://github.com/google-gemini/gemini-cli/pull/30669) *(仅维护者)*
**规模: M | 领域: 核心*

服务器级 MCP `trust: true` 不再盲目跳过所有工具的确认。跳过逻辑现以按工具定义摘要（SHA-256）为键值，新工具版本需首次授权确认。

### 2. 按工具调用超时配置 [#30590](https://github.com/google-gemini/gemini-cli/pull/30590)
**规模: L | 领域: 核心/CLI | 需要帮助**

新增 `tools.callTimeout` 配置项（秒，默认为 `0` 即禁用），用于限定单个工具的执行时间。超时时返回可恢复的 `TOOL_CALL_TIMEOUT` 错误，同时保留部分结果。

### 3. 污染检查和构建文件检查尊重 YOLO 模式 [#30552](https://github.com/google-gemini/gemini-cli/pull/30552)
**规模: L | 领域: 核心**

确保 `--approval-mode=yolo` 在污染分析和构建文件检查中被正确遵守，修复了一个已废弃 PR 带来的回归。

### 4. 修复超大单行后台日志尾部的读取问题 [#30587](https://github.com/google-gemini/gemini-cli/pull/30587)
**优先级: P2 | 规模: M | 领域: 智能体 | 需要帮助**

修复 `read_background_output` 在日志包含超过 64 KB 的单行时静默返回空载荷的问题，防止缓冲区边界处的输出截断。

### 5. /auth 登出时清除保存的 API Key [#30585](https://github.com/google-gemini/gemini-cli/pull/30585)
**规模: M | 领域: CLI**

`/auth signout` 现可正确清除从 CLI 保存的 Gemini API Key，而不仅仅是 OAuth 凭证。

### 6. 修复符号链接智能体检测 [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) *(PR 待提交)*
**优先级: P2 | 领域: 智能体**

通过 `~/.gemini/agents/` 中的符号链接定义的智能体无法被识别。需要在智能体发现阶段解析符号链接目标。

### 7. Docker：默认沙箱镜像中省略全局 npm/npx [#30672](https://github.com/google-gemini/gemini-cli/pull/30672)
**规模: L | 领域: Docker**

默认设置 `INCLUDE_NPM=false`，使沙箱镜像附带 Node.js 22 和绑定的 `gemini` CLI，而不预装全局 `npm`/`npx`。添加了可选启用的文档说明。

### 8. 清理 orphaned 的 projects.json 临时文件 [#30671](https://github.com/google-gemini/gemini-cli/pull/30671)
**规模: M | 领域: 核心**

快速调用（`--version`、`--help`）会在 `~/.gemini/` 中留下零字节的 `projects.json.<uuid>.tmp` 文件。本 PR 在初始化时添加清理逻辑。

### 9. 在 MCP 工具结果中保留 structuredContent [#30554](https://github.com/google-gemini/gemini-cli/pull/30554)
**规模: M | 领域: 核心**

修复 MCP 2025-06-18 规范中 `structuredContent` 载荷被丢弃的问题——当 `content` 字段被省略时曾导致解析错误。

### 10. CLI 帮助智能体基于运行时参考数据 [#29382](https://github.com/google-gemini/gemini-cli/pull/29382)
**规模: L | 领域: 智能体 | 仅维护者*

解决 #21432：`cli_help` 子智能体之前存在幻觉 CLI 参数的问题（如将 `--yolo` 错报为 `--approval-mode=yolo`），因为它依赖静态 markdown 文档。现改为使用运行时参考数据以实现准确的自知能力。

---

## 功能需求趋势

对所有开放议题的分析揭示了以下主要功能方向：

| 主题 | 描述 | 频率 |
|-------|-------------|-----------|
| **子智能体智能化** | 提升自主子智能体调用、技能使用和上下文共享能力 | 高 |
| **智能体稳定性** | 修复挂起、崩溃和错误的终止状态报告 | 高 |
| **浏览器智能体** | 增强 Wayland 支持、弹性、会话接管和配置合规性 | 中高 |
| **AST 感知工具** | 利用 AST grep 等工具实现精准文件读取和搜索 | 中 |
| **安全与沙箱** | OS 级沙箱、破坏性命令防护和 MCP 信任加固 | 中 |
| **Token 效率** | "得体提取"和可配置超时以减少上下文膨胀 | 中 |
| **后台智能体** | 允许子智能体在后台运行（Ctrl+B） | 中低 |
| **持久任务跟踪** | 以文件级 CRUD 跟踪替代上下文内待办事项 | 中低 |

---

## 开发者痛点

1. **智能体挂起与静默失败**：通用智能体无限挂起和子智能体错误报告成功的问题正在阻塞生产工作流。用户需要可靠的终止信号。

2. **配置被忽略**：浏览器智能体不遵守 `settings.json` 覆盖配置是一个反复出现的挫败点——用户无法按预期自定义行为。

3. **工具调用限制**：在 >128 个工具激活时遇到 400 错误，表明智能体在大型工具环境中缺乏智能作用域控制。

4. **临时文件污染**：快速调用在 `~/.gemini/` 中留下孤立的 tmp 文件，污染了目录并增加了维护负担。

5. **Bug 报告缺少上下文**：子智能体的执行轨迹未在 `/bug` 报告中捕获，使多智能体调试变得困难。

6. **子智能体发现异常**：`~/.gemini/agents/` 中基于符号链接的智能体被静默忽略，限制了组织的灵活性。

7. **交互式提示符卡住**：智能体在交互式提示符处（如 Vite CLI）卡住，需要手动变通解决。

8. **认证状态持久化**：API Key 在 `/auth signout` 后仍然存活，造成用户对当前活跃凭证的困惑。

---

*本速报基于 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) 的 GitHub 数据生成。所有议题和 PR 链接均指向此仓库。*

---

规则：
- 仅输出翻译内容。不加前言、不加解释、不用 markdown 代码块包裹整个输出。
- 完全保留 Markdown 结构：标题、表格（含对齐行）、列表、引用块、粗体/斜体、分隔线、emoji。
- URL、代码片段、代码块、数字和日期保持原样。
- 项目名称、仓库路径、用户名、版本标签、文件路径和 API/配置标识符保持原样——不翻译。
- 议题/PR 引用如 #12345 及其链接文本保持原样。
- 使用自然的技术中文风格，中文开发者技术通讯的语域——而非逐字直译。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate the content while following the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

**Title and date:**
GitHub Copilot CLI 社区日报
2026-12-08

**Today's Highlights:**
The Copilot CLI team shipped **v1.0.123** across three patch releases, introducing an opt-in programmatic tool calling feature and improved skill budget warnings. Community activity remains intense with 28 issues updated in the last 24 hours—critical regressions around Windows sandbox permissions, Credential Manager flooding, and session hooks are drawing significant attention, while feature requests for cross-app session sync and classic transcript restoration signal strong demand for improved workflow continuity.

翻译：
Copilot CLI 团队在三次补丁发布中完成了 **v1.0.123**，引入了可选的程序化工具调用功能和改进了技能预算警告。过去 24 小时内有 28 个 issue 有所更新，社区活跃度居高不下——Windows 沙箱权限、Credential Manager 溢出和会话钩子等关键回归问题引发了广泛关注，同时跨应用会话同步和经典转录恢复的功能请求表明用户对工作流连续性有强烈需求。

**Releases section:**
Let me translate each release note carefully, maintaining the structure.

For v1.0.123-2:
**Improvements**


- On supported Windows hosts, Copilot CLI now retries sandbox creation with narrower permissions when IT policy blocks it—addressing a major enterprise deployment pain point.
- When a sandbox blocks a command mid-execution, users can add the problematic path and resume without re-running completed steps, with Copilot notified of the context.

在受支持的 Windows 主机上，Copilot CLI 现在会在 IT 策略阻止沙箱创建时重试，缩小权限范围——这解决了一个重要的企业部署痛点。当沙箱在命令执行中途阻止操作时，用户可以添加有问题的路径并恢复执行，而无需重新运行已完成的步骤，Copilot 会获知上下文信息。

**Fixes**
- Content filter "no content" notices now appear once instead of repeating redundantly.
- Distinct pytest warnings and tracebacks are preserved in compacted shell output.

修复了内容过滤器"无内容"通知重复显示的问题，现在仅出现一次。pytest 警告和错误追踪也保持完整，即使在精简的 shell 输出中也能清晰呈现。

**Additions**
- Copilot CLI now warns when skill information is shortened or omitted due to prompt budget limits, directing users to `SKILL_CHAR_BUDGET` for adjustment.
- New opt-in programmatic tool calling available via `/settings` (disabled by default; requires restart).

Copilot CLI 现在会在技能信息因提示词预算限制被截断或省略时发出警告，并引导用户调整 `SKILL_CHAR_BUDGET` 设置。新的程序化工具调用功能可通过 `/settings` 启用（默认关闭；需重启后生效）。

Organizations can now restrict allow-all mode to enforce sandbox isolation while maintaining external tool permissions. MCP configurations support faster workspace switching with `workspaceIndependent: true`, and local session handling has been refined.

The release highlights focus on Windows-specific improvements around sandbox creation and credential management, MCP server authentication challenges, and session stability across the CLI and Desktop App.

These issues impact SDK module resolution, skill budget handling, UNC path compatibility, and session continuity features like classic transcript restoration and cross-app synchronization.

Token attribution for individual tool calls, supply-chain verification during package installation, PII detection in prompts, and handling of long file paths over 256 characters represent technical refinements needed across different operating systems and environments.

Windows UNC path restrictions introduced a regression affecting file system access, while sandbox and disabledSkills configurations aren't consistently enforced in SDK sessions, creating potential security gaps. The TOKEN environment variable redaction mechanism incorrectly applies globally even to short values, and WebSocket response opt-out documentation requires clarification.

Code-mode replay diverges after two sequential waves of concurrent MCP calls, breaking session restoration. Remote MCP servers force repeated OAuth re-authentication, compounding user friction. The Gitup credential system lacks proper token handling for GHE.com-only configurations, and the sessionEnd hook fails to trigger when ACP sessions terminate. Scheduled prompts using cron or every scheduling modes don't persist through macOS system sleep, while free tier Unix CLI users encounter model availability issues. The skill information is shortened or omitted due to prompt budget limits, directing users to `SKILL_CHAR_BUDGET` for adjustment. Organizations can now restrict the allow-all mode to enforce sandbox isolation while maintaining external tool access. MCP configurations support faster workspace switching with `workspaceIndependent: true`, and local session handling has been refined. The latest release improves Windows sandbox creation by retrying with narrower permissions when IT policies block access—a key enterprise pain point. Users can also add blocked paths directly from sandbox blocks to resume execution without restarting from the beginning.

Session Log Viewer canvases are now more interactive, letting agents navigate and inspect them dynamically. Content filter warnings appear just once instead of repeatedly, and pytest warnings retain their detailed formatting in compact output. The platform now alerts users when skill information gets truncated due to prompt budget constraints, pointing them to `SKILL_CHAR_BUDGET` for tuning. Organizations using allow-all mode can enforce mandatory sandbox restrictions. MCP tool loading is faster with `workspaceIndependent: true` configurations. Key issues emerging involve cross-app session sync limitations across CLI and Desktop App, Windows Credential Manager overflow with OAuth entries causing system-wide failures, GHE.com-only authentication problems blocking updates, and persistent re-authentication demands for remote MCP servers. 用户希望恢复之前的会话行为。当沙箱执行中阻止命令时，用户可以添加有问题的路径并恢复执行，无需重新运行已完成的步骤。v1.0.123-2 在受支持的 Windows 主机上实现了这一功能，解决了企业部署中的一个关键痛点。

现在，Copilot CLI 会在 IT 策略阻止沙箱创建时重试，缩窄权限范围来尝试解决限制。这直接回应了企业用户面临的主要障碍。

内容过滤器的"无内容"通知现在只显示一次，而不是重复冗余地出现。pytest 警告和追踪信息在紧凑的 shell 输出中得到保留。

Copilot CLI 新增了两项功能：当技能信息因提示词预算限制被缩短或省略时会发出警告，并引导用户调整 `SKILL_CHAR_BUDGET` 设置；同时在 `/settings` 中提供了可选的程序化工具调用功能，默认关闭，需要重启后生效。

组织现在可以限制 allow-all 模式，仅在强制执行沙箱时允许，同时保持外部工具的独立授权。MCP 配置支持 `workspaceIndependent: true`，使工具加载更快，本地会话也得到了改进。

关键问题中，CLI 和桌面应用之间的跨应用会话同步最为突出——macOS 用户无法在两个工具间共享或访问会话。

这破坏了需要在终端和 GUI 上下文间切换的工作流程。Windows Credential Manager 则存在更严重的问题：Copilot CLI 在其中堆积了数百个条目却从不删除，最终导致 CredWrite 错误 8，阻塞其他应用如 `az devops login` 和 `cmdkey`，这是一个影响系统级和其他无关应用的副作用问题。

GitHub Enterprise Cloud 用户在 *.ghe.com 主机上无法更新 Copilot CLI，在 v1.0.115-4 到 v1.0.115-8 版本中反复遇到"GitHub 凭证所有者未提供令牌"的错误。远程 MCP 服务器的 OAuth 重新认证频率过高，用户每天面临 5 次以上的 Entra ID 受保护 MCP 服务器认证请求，导致已保存的凭证失效。

令牌刷新授权丢失，严重影响工作效率。转录功能在 1.0.120 版本中移除了经典模式，用户无法再查看实时推理和完整工具调用历史，新版本提供的简洁转录缺乏这些关键能力，用户期望能恢复原有的功能选项。Windows 平台上 Copilot CLI 1.0.114 开始拒绝处理 UNC 路径的 shell 工具调用。

用户遇到访问被拒绝的错误提示，这是从 1.0.108 版本开始的回归问题，阻碍了企业环境中的合法文件访问需求。此外，安全配置如沙箱和 disabledSkills 在 SDK 会话中被绕过，且在会话中途修改时无法生效，这构成了安全合规风险。

preToolUse 钩子在超时或输出格式错误时也会失效打开。环境变量 TOKEN 处理存在缺陷——即使值很短（如 `1`）也会触发过度激进的脱敏机制，破坏了 `result.sessionId` 并导致 `--session-id resume` 功能无法正常工作。

高推理努力模型（如 Claude Opus 5.5）中存在另一个问题：代理可能进行数分钟的无工具调用推理，随后确认自己陷入了循环，但 UI 仅显示"思考中..."，无法提供进度或循环检测的可见性。在 `--acp` 模式下，`sessionEnd` 在每次提示后都会触发并显示 `"reason": "complete"`，但永远不会在会话本身结束时执行——无论是通过 `session/close`、客户端断开还是 SIGTERM，导致无法执行每次会话一次的清理钩子。WebSocket 响应端点的备用方案仍未被记录，当网络阻止 WebSocket 或会话因"400 输入项 ID 不属于此连接"而失败时，用户无法找到解决方案。同步 shell 命令被错误地后台化了，这是 1.0.86 版本以来的回归问题。

当 JavaScript 程序等待两波 MCP 调用时，第二波快照有时会失败并显示"代码模式重放偏离"错误，但现已解决。内置插件现在可以获得稳定的运行时轮次 ID，解决了 MCP 工具调用与用户标签声明之间的 turn 标识符关联问题。GitHub Enterprise Cloud 实例中的用户配置 MCP 服务器在数据驻留期间被静默丢弃，只有平台默认值会传递给模型。

自定义服务器因策略获取时的 401/403 错误而被阻止，现在已修复。1.0.113 版本中 SDK 从 `@github/copilot-sdk` 重命名为 `@microsoft/copilot-sdk` 导致模块解析失败，扩展程序无法正常工作，现已解决。自定义 OpenAI 兼容提供商返回的结构化 403 错误现在能正确显示错误消息和错误代码。

从开放 issue 的分析来看，几个主要的功能方向浮现出来。跨应用会话同步、session hooks 和计划任务等功能反映了用户对多上下文工作流无缝衔接的强烈需求。经典转录回放、token 使用归因和推理过程中的循环检测等特性表明高级用户需要更深层的可见性。PII 检测、供应链验证和沙箱强制执行等安全合规功能的需求正在增长。

Windows 平台的稳定性问题在企业用户中尤为突出——Credential Manager 溢出、UNC 路径回归和长路径处理持续带来困扰。新型号的互操作性也是一个持续的主题——Gemini 4 Neon 的数组处理、推理过程中的引导机制和令牌使用归因等方面需要更多关注。

权限系统也在不断演进——preToolUse 上下文丰富、TOKEN 环境变量脱敏等特性在开发者中引起了中等程度的关注。

企业级 Windows 环境面临的核心挑战包括沙箱创建被 IT 策略阻止、Credential Manager 耗尽影响无关应用以及 UNC 路径回归等问题。v1.0.123-2 版本通过缩小沙箱权限范围来缓解这些限制。

MCP 服务器的 OAuth 凭证持久化机制存在可靠性问题，结合 Windows Credential Manager 的缺陷，形成了当前发布周期中最主要的摩擦来源。SDK 从 `@github/copilot-sdk` 迁移到 `@microsoft/copilot-sdk` 的过程中出现了无声重命名问题。

扩展程序因此中断，而发布说明中缺乏迁移指导，这损害了开发者信任。此外，UNC 路径处理自 1.0.108 版本引入回归，TOKEN 环境变量脱敏在 1.0.121 中出现问题，WebSocket 引导后台化问题则自 1.0.86 起存在，表明变更风险评估不足。

高推理强度模型的使用暴露了用户界面的不足：长时间推理时缺乏进度反馈、循环检测机制缺失，引导消息在当前调用完成前无法中断。这些问题随着具有扩展思考能力模型的采用而浮现。

现在需要验证中文版本是否完全保留原文的所有链接、编号、表格格式和技术术语，同时确保语言表达符合中文技术文档的规范。

所有标题应保持一级标题格式，表格结构和列对齐标记完整无误。代码片段、配置名称、API 标识符和版本号需要精确对应，URL 和日期保持原样。接下来逐行检查表格内容确保列对齐：主题栏列出跨应用同步、会话钩子、计划任务、经典转录、令牌归因、推理检测、沙箱执行、PII 检测、供应链检查、TOKEN 脱敏、UNC 路径和长路径处理；代表性问题的链接引用准确无误；社区兴趣等级划分清晰；功能请求部分的主题翻译恰当反映用户需求；开发者痛点部分的标题表述符合中文技术文档习惯。

现在检查后续内容是否完整。Windows 平台不稳定、MCP 认证脆弱、SDK 迁移中断、回归速度、推理模型用户体验缺口等主题都已涵盖，英文格式标记如 #12345 保持原样。检查发现所有必要的内容都已包含且格式统一。 现在需要确保术语使用的一致性。对于"Copilot CLI"这类产品名称应保持不变，而像"sandbox"和"hook"这样的技术术语在开发者文档中已有通用的中文对应词。"Token"在编程语境中通常保留英文形式。我应该按照技术写作的标准来翻译这些内容，保持专业性和一致性。 考虑将"hook"译为"钩子"以提高可读性。对于"steer"、"turn"、"resume"和"blocking"等技术术语，需要在保持准确性的同时确保中文表达自然流畅。检查标题格式是否需要调整，特别是"##"级别的标题层级。关键是要在保持专业性的基础上，让中文版本更易读，同时确保所有技术细节和功能描述都能准确传达。
</think>


# GitHub Copilot CLI 社区日报

## 2026-12-08

---

## 今日要点

Copilot CLI 团队在三次补丁发布中完成了 **v1.0.123**，引入了可选的程序化工具调用功能和改进了技能预算警告。过去 24 小时内有 28 个 issue 有所更新，社区活跃度居高不下——Windows 沙箱权限、Credential Manager 溢出和会话钩子等关键回归问题引发了广泛关注，同时跨应用会话同步和经典转录恢复的功能请求表明用户对工作流连续性有强烈需求。

---

## 版本发布

### v1.0.123-2 (2026-12-08)
**改进**
- 在受支持的 Windows 主机上，Copilot CLI 现在会在 IT 策略阻止沙箱创建时以更严格的权限重试——这解决了一个主要的企业部署痛点。
- 当沙箱在命令执行中途阻止操作时，用户可以添加有问题的路径并恢复执行，无需重新运行已完成的步骤，Copilot 会获知上下文信息。

### v1.0.123-1 (2026-12-08)
**改进**
- Agent 现在可以加载、检查、配置、选择和导航会话日志查看器的画布，启用更丰富的调试工作流。

**修复**
- 内容过滤器的"无内容"通知现在只出现一次，不再冗余重复。
- 不同的 pytest 警告和回溯在压缩后的 shell 输出中被保留。

### v1.0.123-0 (2026-12-07)
**新增**
- 当技能信息因提示词预算限制被缩短或省略时，Copilot CLI 现在会发出警告，引导用户调整 `SKILL_CHAR_BUDGET`。
- 新增可选的程序化工具调用，可通过 `/settings` 启用（默认关闭；需要重启）。

### v1.0.122 (2026-12-07)
- 组织现在可以在强制执行沙箱的同时允许外部工具的独立授权，限制仅在强制沙箱模式下使用全部允许模式。
- MCP 配置支持 `workspaceIndependent: true`，可更快地跨工作区加载工具。
- 本地会话改进（发布说明中内容截断）。

---

## 热门 Issue

### 1. [CLI 与 Desktop App 之间的跨应用会话同步](https://github.com/github/copilot-cli/issues/4082) — 19 👍
**重要性：** 在 macOS 上同时运行 Copilot CLI 和 Desktop App 的用户无法跨工具共享或访问会话。这种碎片化破坏了需要在终端和 GUI 上下文之间切换的工作流。
**状态：** Open | 5 条评论

### 2. [Windows Credential Manager 被 OAuth 条目淹没](https://github.com/github/copilot-cli/issues/5591) — 关键
**重要性：** Copilot CLI 在 Windows Credential Manager 中累积了数百个条目且从不删除，最终导致 `CredWrite error 8`，阻塞**其他应用程序**（如 `az devops login`、`cmdkey`）。这是一个影响无关工具的系统级副作用。
**状态：** Open | 2 条评论

### 3. [GHE.com 专用登录的更新器失败](https://github.com/github/copilot-cli/issues/5571) — 企业关键
**重要性：** GitHub Enterprise Cloud 上 `*.ghe.com` 主机上的用户无法更新 Copilot CLI，在 v1.0.115-4 到 v1.0.115-8 版本中持续收到"GitHub 凭证所有者未提供令牌"错误。
**状态：** Open | 7 条评论

### 4. [远程 MCP 服务器需要重复登录](https://github.com/github/copilot-cli/issues/5651) — 高优先级
**重要性：** 用户每天面临 5 次以上的 Entra ID 保护 MCP 服务器的 OAuth 重新认证。持久化的凭证变得不可读，缓存的刷新授权丢失，严重影响工作效率。
**状态：** Open | 2 条评论

### 5. [恢复经典转录作为可选功能](https://github.com/github/copilot-cli/issues/5699) — 2 👍
**重要性：** 1.0.120 版本移除了经典转录功能，该功能可实时显示完整推理过程和每次工具调用。新的简洁转录缺乏这些能力，用户希望能够恢复之前的交互方式。
**状态：** Open | 1 条评论 | 创建于：2026-12-07

### 6. [内容排除策略拒绝 UNC 路径（回归）](https://github.com/github/copilot-cli/issues/5586) — Windows 回归
**重要性：** 在 Windows 上，Copilot CLI 1.0.114 拒绝引用现有 UNC 路径（如 `\\localhost\C$\Temp\plain`）的 shell 工具调用，显示"访问被拒绝"错误。这是自 1.0.108 以来的回归，阻断了合法的企业文件访问模式。
**状态：** Open | 1 条评论

### 7. [SDK 会话中沙箱和禁用技能被忽略](https://github.com/github/copilot-cli/issues/5615) — 安全/合规
**重要性：** 用户配置的 `~/.copilot/settings.json` 中的限制（`sandbox`、`disabledSkills`）在 SDK 会话中以及会话中途更改时被静默绕过。此外，超时或格式错误的输出会导致 `preToolUse` 钩子失效打开，造成安全漏洞。
**状态：** Open | 2 条评论

### 8. [名称含 TOKEN 的短环境变量被全局脱敏](https://github.com/github/copilot-cli/issues/5692) — 回归 1.0.121
**重要性：** 名称中包含 `TOKEN` 且值很短（如 `1`）的环境变量触发过度激进的脱敏，破坏 `result.sessionId` 并破坏 `--session-id resume` 功能。
**状态：** Open | 创建于：2026-12-07

### 9. [检测停滞或循环推理](https://github.com/github/copilot-cli/issues/5704) — 新
**重要性：** 对于高推理投入模型（如 Claude Opus 5.5），Agent 可以推理数分钟而不调用工具，然后确认自己陷入了循环。UI 只显示"思考中…"，无法看到进度或循环检测。
**状态：** Open | 创建于：2026-12-08

### 10. [ACP 模式下 sessionEnd 钩子从不触发](https://github.com/github/copilot-cli/issues/5702) — 新
**重要性：** 在 `--acp` 模式下，`sessionEnd` 在每次提示后触发并显示 `"reason": "complete"`，但在会话本身结束时（通过 `session/close`、客户端断开或 SIGTERM）从不触发。这阻止了每次会话一次的清理钩子执行。
**状态：** Open | 创建于：2026-12-08

---

## 重要 PR 进展

### 1. [#4770 - 记录 WebSocket 响应退出选项](https://github.com/github/copilot-cli/pull/4770) — 文档
**摘要：** 提议记录当 WebSocket 响应端点导致问题时的逃生舱（网络阻止 WebSocket，或会话因"400 输入项 ID 不属于此连接"而失败）。
**状态：** Open | 作者：1fanwang | 创建于：2026-09-08

### 2. [#5697 - send({ mode: "immediate" }) 导致同步 Shell 后台化](https://github.com/github/copilot-cli/issues/5697) — 已关闭 ✓
**摘要：** 修复了自 1.0.86 以来的回归，其中通过 `session.send({ mode: "immediate" })` 向主 Agent 发送转向消息会错误地将后台 Agent 中运行的同步 shell 命令后台化。

### 3. [#5693 - 两波并发 MCP 调用后代码模式重放偏离](https://github.com/github/copilot-cli/issues/5693) — 已关闭 ✓
**摘要：** 修复了当 JavaScript 程序等待四步并发 MCP 调用的一波然后是第二波时，代码模式间歇性失败。第二波快照之前失败并显示"代码模式重放偏离"错误。

### 4. [#5487 - 向内置插件暴露稳定的运行时轮次 ID](https://github.com/github/copilot-cli/issues/5487) — 已关闭 ✓
**摘要：** 解决了 Browser Use 的集成问题，其中 MCP `tools/call` 和用户标签声明之间的轮次身份关联缺失。

### 5. [#4378 - GHEC 数据驻留时 MCP 注册表策略获取失败](https://github.com/github/copilot-cli/issues/4378) — 已关闭 ✓
**摘要：** 修复了 GitHub Enterprise Cloud 实例上用户配置的 MCP 服务器被静默丢弃的问题。只有平台默认值到达模型；自定义服务器被策略获取时的 401/403 错误阻止。

### 6. [#5492 - SDK 重命名为 @microsoft/copilot-sdk 导致扩展模块错误](https://github.com/github/copilot-cli/issues/5492) — 已关闭 ✓
**摘要：** 解决了 1.0.113 版本中导入 `@github/copilot-sdk` 的扩展在 SDK 重命名后出现模块解析失败的模块问题，没有别名或发布说明。

### 7. [#5436 - CLI 屏蔽了结构化 OpenAI 403 错误消息](https://github.com/github/copilot-cli/issues/5436) — 已关闭 ✓
**摘要：** 修复了误导性错误报告，其中自定义 OpenAI 兼容提供商返回的结构化 403 错误（包含 `error.message` 和 `error.code`）被显示为通用认证失败。

---

## 功能请求趋势

对 open issue 的分析揭示了这些主要功能方向：

| 主题 | 代表性 Issue | 社区关注度 |
|-------|----------------------|-------------------|
| **会话连续性** | 跨应用同步 (#4082)、会话钩子 (#5702)、计划任务 (#5701) | 高 – 用户需要无缝的多上下文工作流 |
| **透明度和调试** | 经典转录 (#5699)、Token 归属 (#5695)、停滞推理检测 (#5704) | 高 – 高级用户需要更深入的可见性 |
| **安全与合规** | PII 检测 (#5698)、供应链检查 (#5694)、沙箱强制执行 (#5615) | 增长中 – 企业采用推动安全加固 |
| **Windows 平台质量** | Credential Manager 溢出 (#5591)、UNC 路径回归 (#5586)、长路径 (#5095) | 持续痛点 – Windows 企业用户占比过高 |
| **模型互操作性** | Gemini 4 Neon 数组处理 (#5690)、推理期间转向 (#5703) | 中等 – 新模型的早期采用暴露边缘情况 |
| **权限系统增强** | preToolUse 上下文丰富 (#5696)、TOKEN 环境变量脱敏 (#5692) | 中等 – 钩子开发者需要更丰富的输入数据 |

---

## 开发者痛点

### 1. Windows 平台不稳定
企业 Windows 环境持续产生不成比例的摩擦：IT 策略阻止沙箱创建、Credential Manager 耗尽影响无关应用、UNC 路径回归。v1.0.123-2 对更严格沙箱权限的重试修复直接回应了这一问题集群。

### 2. MCP 服务器认证脆弱
远程 MCP 服务器的 OAuth 凭证持久化不可靠，强制重复交互式重新认证。结合 Windows Credential Manager 问题，认证问题在当前发布周期中代表了最大的摩擦类别。

### 3. SDK 迁移中断
1.0.113 中 SDK 从 `@github/copilot-sdk` 静默重命名为 `@microsoft/copilot-sdk` 导致扩展破坏，没有迁移路径文档。这种没有向后兼容性或发布说明披露的 SDK 变更模式侵蚀了开发者信任。

### 4. 回归速度
近期版本中引入了多个回归（UNC 路径自 1.0.108、TOKEN 环境变量脱敏在 1.0.121、WebSocket 转向后台化自 1.0.86），表明变更风险升高。社区正在积极标记这些问题，表明发布节奏可能超出回归测试覆盖范围。

### 5. 推理模型 UX 差距
高推理投入模型暴露了 UI 差距：扩展推理期间无可见进度、无循环检测、转向消息排队直到当前调用完成而非中断。这些随着具有扩展思考能力的模型被采用而成为新兴痛点。

---

*日报数据来源：github.com/github/copilot-cli | 2026-12-08*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve all Markdown structure: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese - the register of a Chinese developer newsletter

Let me translate section by section:

## Title and Header
OpenCode Community Digest
日期: 2026-12-08
仓库: github.com/anomalyco/opencode

## Section 1: Today's Highlights
OpenCode **v2.4.6** shipped with native audio/video file reading support for Gemini APIs, featuring dedicated rolling media budgets and compaction size estimates. The community remains active with 50 issues and PRs updated in the last 24 hours, including several high-impact bug fixes addressing session management, tool call parsing, and cross-platform shell compatibility issues.

Let me translate this into natural technical Chinese:
OpenCode **v2.4.6** 正式发布，新增 Gemini 原生 API 音频/视频文件读取支持，配备独立的滚动媒体预算和压缩大小估算功能。社区保持高度活跃，过去 24 小时内共有 50 个 issue 和 PR 更新，包括多个针对会话管理、工具调用解析和跨平台 shell 兼容性的高影响力修复。

## Section 2: Releases
Let me continue translating...

I'll make sure to:
- Use Chinese punctuation throughout (，。：；？！""『』)
- Keep technical terms consistent
- Use natural Chinese sentence structures
- Maintain the professional tone of a developer newsletter


- Translate the content accurately while preserving all formatting and structure

Now I'll produce the complete translation in Simplified Chinese.
</think>


# OpenCode 社区双周报

**日期：** 2026-12-08
**仓库：** github.com/anomalyco/opencode

---

## 1. 本期要点

OpenCode **v2.4.6** 正式发布，新增 Gemini 原生 API 音频/视频文件读取支持，配备独立的滚动媒体预算和压缩大小估算功能。社区保持高度活跃，过去 24 小时内共有 50 个 issue 和 PR 更新，包括多个针对会话管理、工具调用解析和跨平台 shell 兼容性的高影响力修复。

---

## 2. 版本发布

### v2.4.6
**发布日期：** 2026-12-08

- **音视频文件读取：** `read` 工具现已支持直接在 Gemini 原生 API（`generate-content` 和 `interactions`）上读取支持的音频和视频文件，配备独立的滚动媒体预算和压缩大小估算功能。
- **Code Mode REPL 默认启用：** REPL 功能现已在 local 和 dev 构建中默认启用（PR #69037）。
- **会话有效期改进：** 配对的服务器会话现在将保持有效直至密码轮换，取消了此前 30 天过期限制（PR #69039）。

---

## 3. 热门 Issue

### 🔴 高优先级

**1. [功能] 在 OpenCode Desktop 中添加删除项目的能力** [#28030](https://github.com/anomalyco/opencode/issues/28030) *(已关闭)*
- **重要性：** 用户可以列出、创建和更新项目，但无法删除——这是项目生命周期管理中的根本性缺陷。
- **社区反馈：** 26 👍，23 条评论。长期讨论后已解决。

**2. [severity:high] OpenCode Go 模型输出的 XML/DSML 工具调用格式错误** [#50206](https://github.com/anomalyco/opencode/issues/50206) *(开放中)*
- **重要性：** 许多托管模型输出 XML/DSML 格式的内容而非有效的工具调用载荷，导致工具执行失败。这会破坏自动化工作流。
- **社区反馈：** 21 条评论，2 👍。正在积极调查中。

**3. [已复现] ACP 在后续执行周期完成前就结束了注册命令的流式传输** [#53914](https://github.com/anomalyco/opencode/issues/53914) *(开放中)*
- **重要性：** ACP 客户端（如 Zed）无法正确流式传输需要提交多个执行周期的长命令，破坏了集成的可靠性。
- **社区反馈：** 11 条评论，2 👍。

### 🟡 中优先级

**4. [已复现] 提交 prompt 后使用 Home/End 键无法将光标移动到行首或行尾** [#56890](https://github.com/anomalyco/opencode/issues/56890) *(开放中)*
- **重要性：** 光标导航键起初正常工作，但在提交 prompt 后停止功能，反而意外滚动输出。相关 PR #68264 正在修复此问题。
- **社区反馈：** 14 条评论，2 👍。

**5. [功能] 在不创建新会话的情况下清除会话上下文** [#31657](https://github.com/anomalyco/opencode/issues/31657) *(开放中)*
- **重要性：** 目前 `/new` 会创建新的会话 ID。用户希望获得类似 `/clear` 的行为，在保持会话历史连续性的同时清除上下文。
- **社区反馈：** 7 条评论，6 👍。

**6. execute: 每次调用都失败，提示"工具输入无法解析为 JSON"** [#64404](https://github.com/anomalyco/opencode/issues/64404) *(开放中)*
- **重要性：** 所有 Code Mode 执行都因 `code` 参数末尾被错误附加了 `{}` 而失败——这阻止了所有代码执行。
- **社区反馈：** 6 条评论，1 👍。

**7. web: 已删除的会话目录导致所有 location 端点返回 404** [#68941](https://github.com/anomalyco/opencode/issues/68941) *(已关闭)*
- **重要性：** 当会话的工作目录被外部删除时，每次 API 调用都返回 404，web UI 的命令列表静默失败。
- **社区反馈：** 7 条评论。已修复。

**8. [功能] 在输入框中支持 Markdown** [#54737](https://github.com/anomalyco/opencode/issues/54737) *(开放中)*
- **重要性：** 用户在编写长篇内容时希望在 prompt 编辑器中获得原生 Markdown 格式支持。
- **社区反馈：** 4 条评论，6 👍。

**9. desktop: 在 KDE 上主进程泄漏 inotify 实例** [#64914](https://github.com/anomalyco/opencode/issues/64914) *(开放中)*
- **重要性：** 在 KDE Plasma 上，Electron shell 累积 inotify 实例直到系统限制耗尽，导致代理解析错误。
- **社区反馈：** 3 条评论，0 👍。仅限 Linux 但对该平台至关重要。

**10. [Windows] PersistentPty 启动 MSYS2 zsh 时缺少 -l（非登录模式），导致 PATH 中缺少 /usr/bin** [#66973](https://github.com/anomalyco/opencode/issues/66973) *(开放中)*
- **重要性：** Windows MSYS2 zsh 会话缺少正确的 PATH 配置，导致内置终端中许多命令执行失败。
- **社区反馈：** 2 条评论，0 👍。

---

## 4. 重要 PR 进展

### 新功能

| PR | 描述 | 状态 |
|----|-------------|--------|
| [#67208](https://github.com/anomalyco/opencode/pull/67208) | **feat(session):** 添加实验性消息来源元数据和时间线卡片，用于自动化/会话溯源 | 开放中 |
| [#68406](https://github.com/anomalyco/opencode/pull/68406) | **feat(core):** 支持外部 ACP 代理作为轮次后端，从 Antigravity 开始 | 开放中 |
| [#66148](https://github.com/anomalyco/opencode/pull/66148) | **feat(bedrock):** 支持 AWS Bedrock 原生 Chat Completions、Responses 和 Anthropic Messages API | 开放中 |
| [#68526](https://github.com/anomalyco/opencode/pull/68526) | **feat(app):** 当模型拒绝或限制请求时，在 Desktop/web 中显示 OpenCode Go 下一步建议 | 开放中 |
| [#68523](https://github.com/anomalyco/opencode/pull/68523) | **feat(tui):** 在 TUI 中当遇到使用限制时显示 OpenCode Go 下一步建议 | 开放中 |
| [#69039](https://github.com/anomalyco/opencode/pull/69039) | **feat(server):** 保持配对会话有效直至密码轮换（取消 30 天过期限制） | 开放中 |

### Bug 修复

| PR | 描述 | 状态 |
|----|-------------|--------|
| [#68264](https://github.com/anomalyco/opencode/pull/68264) | **fix(tui):** 将页面和缓冲区 home/end 键移至聚焦输入框（修复 #56890） | 开放中 |
| [#68956](https://github.com/anomalyco/opencode/pull/68956) | **fix(ui):** 在 Markdown 中渲染括号显示数学公式 `\[...\]` | 开放中 |
| [#68961](https://github.com/anomalyco/opencode/pull/68961) | **fix(util):** 在补丁更新中保留 CRLF（修复行尾符损坏） | 开放中 |
| [#69049](https://github.com/anomalyco/opencode/pull/69049) | **fix(gui-plugins):** 位置插件激活时重新加载评审差异 | 开放中 |
| [#69046](https://github.com/anomalyco/opencode/pull/69046) | **fix(server):** 在响应 VCS 请求前等待插件激活 | 开放中 |
| [#68962](https://github.com/anomalyco/opencode/pull/68962) | **fix(core):** 目录读取越界时返回最后一页（与文本读取保持一致） | 开放中 |
| [#69043](https://github.com/anomalyco/opencode/pull/69043) | **fix(codemode):** 在 fetch 中遵守 `redirect: "manual"` 和 `redirect: "error"` | 已关闭 |
| [#62511](https://github.com/anomalyco/opencode/pull/62511) | **fix(app):** 在 desktop 评审中使用解析后的分支基准（修复堆叠 PR 差异） | 已关闭 |

### 重构与维护

| PR | 描述 | 状态 |
|----|-------------|--------|
| [#69037](https://github.com/anomalyco/opencode/pull/69037) | **feat(codemode):** 在 local 和 dev 构建中默认启用 codemode_repl | 已关闭 |
| [#69036](https://github.com/anomalyco/opencode/pull/69036) | **refactor(codemode):** 解析错误时跳过保存 REPL 快照 | 已关闭 |

---

## 5. 功能需求趋势

通过对开放中的 issue 和 PR 的分析，揭示了以下主导功能方向：

### 桌面端与用户体验改进
- **项目生命周期管理：** 删除项目、将会话组织到目录、移动会话功能（[#28030](https://github.com/anomalyco/opencode/issues/28030)、[#69013](https://github.com/anomalyco/opencode/issues/69013)）
- **Markdown 输入支持：** 用户希望在 prompt 框中获得富文本编辑功能（[#54737](https://github.com/anomalyco/opencode/issues/54737)）
- **对话导航：** 在长会话中跳转到消息起始位置（[#64367](https://github.com/anomalyco/opencode/issues/64367)）

### 会话与状态管理
- **不重置会话的情况下清除上下文：** 在保持会话 ID 的同时清除上下文（[#31657](https://github.com/anomalyco/opencode/issues/31657)）
- **结构化输出：** V2 Session API 支持 JSON Schema（[#65530](https://github.com/anomalyco/opencode/issues/65530)）
- **延长会话有效期：** 取消配对会话的过期上限（[#69039](https://github.com/anomalyco/opencode/pull/69039)）

### 代理与工具改进
- **多代理缓存隔离：** 防止主代理/子代理在并行执行时互相驱逐缓存（[#61318](https://github.com/anomalyco/opencode/issues/61318)）
- **工具注册灵活性：** 允许 `codemode: true` 的工具同时支持代理模式调用（[#69003](https://github.com/anomalyco/opencode/issues/69003)）
- **外部 ACP 代理：** 支持 Antigravity 等外部轮次后端（[#68406](https://github.com/anomalyco/opencode/pull/68406)）

### 平台扩展
- **AWS Bedrock 原生 API：** Chat Completions、Responses 和 Anthropic Messages（[#66148](https://github.com/anomalyco/opencode/pull/66148)）
- **iOS 语音改进：** 修复朗读时的双声音重叠问题（[#69053](https://github.com/anomalyco/opencode/issues/69053)）

---

## 6. 开发者痛点

### 🚨 阻塞工作的关键问题

1. **工具调用输出格式错误**（[#50206](https://github.com/anomalyco/opencode/issues/50206)）：Go 模型输出无效的 XML/DSML 而非工具载荷，完全破坏自动化。

2. **代码执行失败**（[#64404](https://github.com/anomalyco/opencode/issues/64404)）：代码参数末尾被错误附加 `{}`，阻止所有 Code Mode 执行。

3. **切换模型后缺少函数调用输出**（[#68981](https://github.com/anomalyco/opencode/issues/68981)）：切换到 Responses-API 模型后会话永久卡住。

### ⚠️ 高频困扰

4. **Windows 上的 Shell 兼容性问题：** Git Bash 和 MSYS2 会修改命令，导致静默失败（[#57278](https://github.com/anomalyco/opencode/issues/57278)、[#66973](https://github.com/anomalyco/opencode/issues/66973)）

5. **ACP 流式传输对长命令失效：** 具有多个执行周期的注册命令无法正确流式传输（[#53914](https://github.com/anomalyco/opencode/issues/53914)）

6. **图片累积超出提供商限制：** 会话意外触发 50 张图片上限（[#47721](https://github.com/anomalyco/opencode/issues/47721)）

7. **HTTP 413 恢复缺口：** 上下文溢出恢复未对通用载荷拒绝正确触发（[#53107](https://github.com/anomalyco/opencode/issues/53107)）

### 🔧 用户体验摩擦点

8. **光标导航回归：** Home/End 键在提交 prompt 后失效（[#56890](https://github.com/anomalyco/opencode/issues/56890)）

9. **Web UI 静默失败：** 已删除的会话目录导致 404 但未通知用户（[#68941](https://github.com/anomalyco/opencode/issues/68941)）

10. **Linux KDE 上 inotify 泄漏：** Desktop 应用耗尽系统文件监视器限制（[#64914](https://github.com/anomalyco/opencode/issues/64914)）

11. **TUI 鼠标点击问题：** 右键菜单破坏了后续左键功能（[#58138](https://github.com/anomalyco/opencode/issues/58138)）

---

*双周报完*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the content into natural, fluent Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, bold, etc.)
3. Keep URLs, link references, issue/PR numbers, version tags, file paths, and identifiers in their original form
4. Use natural technical Chinese appropriate for a developer newsletter
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me carefully translate this piece by piece, maintaining the exact structure and using appropriate technical terminology in Chinese.

Key terms to handle consistently:
- "digest" → 文摘/速递
- "releases" → 版本发布
- "issues" → Issue/工单
- "pull requests" → PR/拉取请求
- "comments" → 评论
- "thumbs" → 👍
- "status" → 状态
- "hot issues" → 热门 Issue
- "key PR progress" → PR 进展速览
- "discussions" → 讨论
- "feature request trends" → 功能请求趋势
- "developer pain points" → 开发者痛点

Let me translate this now.
</think>


# Pi 社区文摘 — 2026-12-08

## 今日要闻

Pi 社区今日围绕会话可靠性和性能问题呈现显著活跃。影响压缩行为的严重 bug（#12483，P0 级别）被报告——失败的自动压缩会无限重试；而长会话下的输入延迟回归问题（#12899）因过度重算 footer 而引发关注。功能方面，从环境变量导入 provider 登录信息的新插件（#12900）进入评审阶段，XDG 基础目录迁移（#12895）持续推进，朝着标准化文件路径布局迈进。

---

## 版本发布

过去 24 小时内无新版本发布。

---

## 热门 Issue

| # | Issue | 状态 | 反应 | 重要性 |
|---|-------|------|------|--------|
| [#10256](https://github.com/earendil-works/pi/issues/10256) | 终端颜色查询泄露到 prompt & BEL 触发编辑器（mintty/ConPTY） | **已关闭** | 27 评论, 4 👍 | 影响 0.99.x 的 Windows mintty 用户；0.87.1 不受影响。终端查询序列污染 prompt，需降级作为临时方案。 |
| [#10956](https://github.com/earendil-works/pi/issues/10956) | `cacheWarming: "idle"` 在自定义/压缩消息时静默停止 | **开启** | 21 评论, 7 👍 | 会话上下文变化时 idle 预热永不触发，降低缓存效率。已记录 507 个事件，100% 继续生成概率。 |
| [#7885](https://github.com/earendil-works/pi/issues/7885) | npm 搜索未索引新发布的 pi-packages | **已关闭** | 19 评论, 1 👍 | 8 月起包发现功能损坏；`pi.dev/packages` 画廊镜像 npm 搜索结果，新包对用户不可见。 |
| [#7855](https://github.com/earendil-works/pi/issues/7855) | "响应在完成前被截断" 错误 | **已关闭** | 9 评论, 8 👍 | 随机截断强制手动继续 prompt。影响任意 OpenAI 兼容 API，包括本地 VLLM。 |
| [#12242](https://github.com/earendil-works/pi/issues/12242) | 压缩摘要无限增长（17k→164k 字符） | **开启** | 7 评论 | 每次压缩保留所有历史内容；第 9 次压缩耗时 588 秒，消耗 75k 输出 token。存在内存和成本隐患。 |
| [#12483](https://github.com/earendil-works/pi/issues/12483) | **[P0]** 失败的自动压缩无限重试 | **开启** | 4 评论, 1 👍 | 压缩命中 128k 输出限制时陷入无限循环。进程继续正常工作，立即触发下一次压缩尝试。 |
| [#12208](https://github.com/earendil-works/pi/issues/12208) | JSON 模式下出错仍返回退出码 0 | **开启** | 3 评论 | 错误处理不一致：文本模式在失败时返回退出码 1；JSON 模式掩盖错误。修复方案已在 PR #12908 中提供。 |
| [#12749](https://github.com/earendil-works/pi/issues/12749) | Windows 强制关闭时 MCP stdio 服务器从未被回收 | **开启** | 3 评论 | Pi 终止后孤立的 MCP 服务器及孙进程持续存在。`killProcessTree` 在强制关闭后无效。 |
| [#12807](https://github.com/earendil-works/pi/issues/12807) | 每次 `registerProvider` 调用都触发完整的模型-运行时刷新 | **开启** | 4 评论 | 每次注册/注销时的同步刷新为扩展密集型配置带来性能开销。 |
| [#12899](https://github.com/earendil-works/pi/issues/12899) | 长会话下输入延迟（每次按键 314ms） | **已关闭** | 2 评论 | Footer 在每次渲染时重新计算上下文用量和总计。在 226k 条目会话（428MB，513 次压缩）上测得。 |

---

## 重点 PR 进展

| # | PR | 状态 | 摘要 |
|---|-----|------|------|
| [#12900](https://github.com/earendil-works/pi/pull/12900) | 从环境变量导入 provider 登录信息 & pi 1.0 | **开启** | 新增内置 `p4.login-import` 插件，可发现并导入机器上的模型 provider 密钥。 |
| [#12908](https://github.com/earendil-works/pi/pull/12908) | JSON 模式下最终轮次失败时非零退出 | **已关闭** | 修复 #12208；JSON 模式下助手消息 `stopReason: "error"` 时现在返回退出码 1。 |
| [#12902](https://github.com/earendil-works/pi/pull/12902) | /model 过滤重复和草稿模型 | **开启** | 改进 `/model` 命令，对结果去重并排除草稿模型。关闭 #12711。 |
| [#12903](https://github.com/earendil-works/pi/pull/12903) | 在无存储凭证时刷新 llama.cpp 目录 | **已关闭** | 允许通过 `LLAMA_BASE_URL`/`LLAMA_API_KEY` 环境变量触发目录刷新；对齐 hook 行为。 |
| [#12614](https://github.com/earendil-works/pi/pull/12614) | 支持 Google AI Ultra 计划 | **开启** | 集成 Google AI Ultra 计划的 provider。 |
| [#11370](https://github.com/earendil-works/pi/pull/11370) | 新增 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow、StepFun | **开启** | 新增六个托管推理 provider，共 74+ 模型；堆叠于 #11369 之上。 |
| [#12895](https://github.com/earendil-works/pi/pull/12895) | Pi 文件采用 XDG 基础目录 | **开启** | 将配置、数据、状态和缓存迁移至 `$XDG_CONFIG_HOME`、`$XDG_DATA_HOME`、`$XDG_STATE_HOME`、`$XDG_CACHE_HOME`。ERNDL-1538。 |
| [#12825](https://github.com/earendil-works/pi/pull/12825) | 通过初始配置向导从备份恢复 Pi | **已关闭** | 使新 Pi 实例能在初始化期间从备份恢复。ERNDL-1160。 |
| [#11854](https://github.com/earendil-works/pi/pull/11854) | 在 Windows 上终止 bash 命令的完整进程树 | **进行中** | 当前 `taskkill /T` 无法杀死孤儿孙进程；新方案处理僵尸进程。 |
| [#10528](https://github.com/earendil-works/pi/pull/10528) | 重构 Nix 打包 | **进行中** | 使用 `makeBinaryWrapper`，跳过版本检查，清理 `package.nix`。 |

---

## 热门讨论

### 作品展示
- **[#12906](https://github.com/earendil-works/pi/discussions/12906)** — 基于 pi-durable 构建的生产级多智能体内审集群。分阶段流水线（S1 规划 → S2 领域拆分 → S3 执行 → S4 证据收集），压力测试 pi-durable 后产出了公开工具包和两枚上游补丁。

### 想法 / 功能请求
- **[#1712](https://github.com/earendil-works/pi/discussions/1712)** — 在 pi-tui 中支持备用屏幕缓冲区。tmux 用户报告使用 TUI 复制模式时滚动历史混乱；备用屏幕缓冲区可防止渲染伪影。
- **[#12896](https://github.com/earendil-works/pi/discussions/12896)** — 无模型 Pi SDK 配方：H0 技能发现和原生 ZIP 工具调用。记录了在 Windows 上使用 `@earendil-works/pi-coding-agent` 1.8.0 SDK 测试原生命令配方的外部技能。
- **[#12894](https://github.com/earendil-works/pi/discussions/12894)** — 支持 MCP Skills Extension（SEP-2640）。重复 issue #12651；社区对采用 Model Context Protocol 技能规范有兴趣。

---

## 功能请求趋势

对 Issue 和讨论的分析揭示了以下反复出现的主题：

1. **会话可靠性和完整性** — 多份报告涉及会话文件损坏、并发访问问题（#8300、#12266）和压缩边界情况。用户期望更强的会话状态保障。

2. **Provider 和模型管理** — Provider 生态持续扩展（#11370、#12614）、登录导入自动化（#12900）以及模型目录刷新行为（#12903、#12902）的改进。

3. **跨平台一致性** — MCP 服务器生命周期（#12749）、进程树终止（#11854）和终端行为（#10256）在 Windows 上的问题凸显了持续的差距。

4. **长会话性能** — 输入延迟（#12899）、无界压缩摘要（#12242）和缓存预热失败（#10956）均在持续使用场景下暴露。

5. **扩展 API 成熟度** — 编辑器/footer 工厂注册（#12885）、provider 刷新优化（#12807）以及浏览器/Worker 安全的会话辅助函数（#12911）的请求。

---

## 开发者痛点

- **无限重试循环**：失败的自动压缩（#12483）产生无限重试周期，消耗资源且用户无法介入。
- **压缩成本攀升**：压缩摘要随会话时长线性增长（#12242），使长会话成本高昂且处理缓慢。
- **包发现故障**：npm 搜索索引问题（#7885）阻止新包出现在画廊中，抑制生态系统增长。
- **Windows MCP 生命周期**：强制关闭 Pi 留下孤立的 stdio 服务器（#12749），造成资源泄漏，需手动清理。
- **退出码不一致**：JSON 模式掩盖代理错误（#12208），使脚本和 CI/CD 集成复杂化。
- **Nix 集成摩擦**：持续的重构工作（#10528）表明 Nix 用户的打包体验仍有摩擦；模型目录固定版本频繁变更（#12891、#12890）增加维护负担。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it accurately while maintaining all the Markdown structure, tables, formatting, and technical details exactly as they are. I should preserve all code references, issue numbers, URLs, version tags, etc.

Let me carefully translate this while maintaining the technical register appropriate for a Chinese developer newsletter.
</think>



# Qwen Code 社区日报 — 2026-12-08

## 今日要点

**v0.29.6** 版本正式发布，带来了一项关键可靠性改进：扩展子代理现在支持声明编译时验证的 `maxTurns` 限制，并将其作为每轮模型调用的上限强制执行，从而防止代理陷入无限循环。同时，团队正在解决守护进程会话目录中的严重性能债务——性能分析显示，在大型工作区中，超过 80% 的列表延迟源于同步目录枚举和缓存抖动，PR #19458 和 #19474 正在针对这一问题进行修复。

---

## 版本发布

### v0.29.6
**CLI、Desktop、SDK TypeScript v0.1.47**

- **feat(managed-agent)**：扩展子代理现在可以声明编译时验证的 `maxTurns` 限制，作为每轮模型调用的上限强制执行（[#19280](https://github.com/QwenLM/qwen-code/pull/19280)）
- **perf(managed-agent)**：Hosted Harness 可靠性改进；死会话持有者现在会立即关闭排队的提示
- 捆绑 CLI 版本：0.29.6（SDK TypeScript）和 0.29.5（Desktop）

### v0.29.6-nightly.20261207.38f7c8bf
基于 2026-12-07 提交周期的每日构建；无独立发布说明，遵循标准配置。

---

## 热门 Issue

| # | Issue | 优先级 | 重要性 | 评论数 |
|---|-------|----------|----------------|----------|
| [#18258](https://github.com/QwenLM/qwen-code/issues/18258) | Main CI failed: Managed Agent gate — `HostedMonitorRunFaultGatesIT` 在 MySQL 上崩溃 | P1 Bug | 阻塞 managed-agent 门控；28+ 变体失败表明 Hosted Harness 存在系统性故障处理问题 | 223 |
| [#18252](https://github.com/QwenLM/qwen-code/issues/18252) | Main CI failed: E2E Tests — cron 工具注册 | Bug | E2E 测试在基础工具注册断言上出现不稳定，削弱了 CI 置信度 | 116 |
| [#18264](https://github.com/QwenLM/qwen-code/issues/18264) | Main CI failed: Qwen Code CI — 未识别到测试 | CI/CD | 跨多次运行反复出现的未诊断 CI 失败模式；没有根因难以分诊 | 104 |
| [#19413](https://github.com/QwenLM/qwen-code/issues/19413) | **安全**：项目级子代理定义可通过 executor 字段执行任意命令而无需确认 | P1 安全 | 如果仓库中包含恶意的 `.qwen/agents/*.md`，存在任意代码执行风险；在生成子进程前无用户确认提示 | 3 |
| [#19442](https://github.com/QwenLM/qwen-code/issues/19442) | perf(serve)：消除活动工作区会话目录缓存抖动 | P1 性能 | 大型工作区（6,751 个文件 / 5.33 GiB）列表延迟超过 80% 由缓存抖动导致；直接影响到会话切换体验 | 4 |
| [#19312](https://github.com/QwenLM/qwen-code/issues/19312) | Desktop 自动更新卡在 0.28.4：OSS 镜像同步失败，返回 403 | P1 Bug | 自 11 月下旬以来，所有使用自动更新的 Desktop 用户都被冻结在 0.28.4；阿里云 OSS 凭证已过期 | 4 |
| [#18985](https://github.com/QwenLM/qwen-code/issues/18985) | OSS 镜像缺失 v0.28.4 之后的所有版本（403 AccessDenied） | P1 Bug | 独立更新器的主要镜像已损坏；无法访问 GitHub 回退的用户无法更新 | 4 |
| [#19499](https://github.com/QwenLM/qwen-code/issues/19499) | fix(managed-agent)：完成后回收外部 Shell 捕获通道 | P1 Bug | Managed Agent Worker 在 64 次调用后停止接收新的 shell 命令；通道耗尽 | 2 |
| [#19476](https://github.com/QwenLM/qwen-code/issues/19476) | tracking(serve)：将 qwen serve 移至独立包 | 1.x 追踪 | 将 serve 从 CLI 解耦的架构重构；减少 197 个模块的导入耦合 | 2 |
| [#19380](https://github.com/QwenLM/qwen-code/issues/19380) | 跨客户端工作区 slug 不匹配：VSCode 会话在 Desktop 中不可见 | P2 Bug | Core 0.29.1 和 Extension 0.29.5 计算出不同的存储 slug；在不同客户端创建的会话相互不可见 | 5 |

---

## 关键 PR 进展

| # | PR | 分类 | 摘要 |
|---|-----|----------|---------|
| [#19496](https://github.com/QwenLM/qwen-code/pull/19496) | feat(managed-agent)：支持按 MCP 服务器粒度选择工具 | 扩展开发 | Managed Agent 扩展现在可以通过 `includeTools` 过滤 MCP 服务器工具；发现阶段仅发布所选名称与广告名称的交集 |
| [#19458](https://github.com/QwenLM/qwen-code/pull/19458) | perf(serve)：消除活动工作区会话目录缓存抖动 | 性能 | 移除大型工作区中的同步目录枚举、目录缓存抖动和提示时冗余重新计算 |
| [#19474](https://github.com/QwenLM/qwen-code/pull/19474) | perf(serve)：分页会话读取走目录快速路径 | 性能 | 分页会话读取现在使用与整理视图相同的目录快速路径，消除每次请求的同步 stat 调用 |
| [#19497](https://github.com/QwenLM/qwen-code/pull/19497) | perf(managed-agent)：在事件接入的 Turn 读取中检查 Turn 租约 | 性能 | 将 Turn 读取和数据库时间租约检查合并为一条语句；减少事件接入的数据库往返 |
| [#18526](https://github.com/QwenLM/qwen-code/pull/18526) | feat(extensions)：支持单存储多版本工作区扩展 | 扩展 | 不同工作区可以运行同一扩展的不同版本；全局安装与工作区本地版本共存 |
| [#19459](https://github.com/QwenLM/qwen-code/pull/19459) | perf(serve)：一步完成工作区会话初始化 | 性能 | Git worktree 会话现在在验证后的 worktree 目录中一步直接初始化 |
| [#19469](https://github.com/QwenLM/qwen-code/pull/19469) | feat(release)：将导出转录渲染器托管至阿里云 OSS | 基础设施 | 将导出的 HTML 转录渲染器从 unpkg 迁移至内容寻址的阿里云 OSS，并启用子资源完整性；一年不可变缓存 |
| [#19488](https://github.com/QwenLM/qwen-code/pull/19488) | fix(core)：在重定位 QWEN_HOME 下保留 dotfiles output-style 配置 | Bug 修复 | 用户输出样式现在可以在 `QWEN_HOME` 重定位后正确解析；修复了文档中的 dotfiles 配置说明 |
| [#19493](https://github.com/QwenLM/qwen-code/pull/19493) | feat(serve)：在调试模式下计量 Hosted Turns 至首个模型事件的时间 | 调试 | 启用 `QWEN_SERVE_DEBUG` 后，Hosted Harness 向 stderr 写入每次提示的计时行：路由、MCP、Hooks 和模型事件延迟 |
| [#19381](https://github.com/QwenLM/qwen-code/pull/19381) | feat(web-shell)：从回复选中内容解释或分支 | 用户体验 | 在 Web Shell 的文本选中弹出菜单中添加"解释选中内容"和"从选中内容分支"操作 |

---

## 功能请求趋势

**1. 核心性能与延迟**
大型工作区的会话列表和转录扫描性能投入巨大。团队正在系统性地消除热路径中的同步 I/O：目录缓存抖动（#19442）、导致 3.2 秒延迟和 903 MB RSS 峰值（#19401）的转录归属扫描，以及 worktree 会话初始化开销（#19459）。

**2. 扩展与 MCP 精细化控制**
对细粒度 MCP 控制的需求不断增长：按服务器选择工具（#19496）、多版本工作区扩展（#18526），以及 Managed Agent 与 Daemon ACP 端点之间的协议对齐（#19386）。

**3. 跨平台 Desktop 可靠性**
Linux 打包问题持续存在：AppImage WebKitGTK 库缺失（#16030）、Mesa EGL 渲染失败（#18486）、Windows 中文 IME 输入处理（#16430）。OSS 镜像故障后，Desktop 自动更新基础设施也需要加固。

**4. v1.0 架构**
活跃追踪 1.0 Preview 循环内核在主分支上的落地（#17045），以及 serve 包提取（#19476）作为大版本边界的前置重构。

**5. 安全加固**
对子代理 executor 字段（#19413）和项目级定义安全性的关注度提升；社区正在推动在执行任意命令前添加明确的确认流程。

---

## 开发者痛点

**1. CI 不稳定阻塞发布**
E2E Tests、Managed Agent 门控和单元分片上同时出现五项 Main CI 失败，造成发布瓶颈。许多失败被标记为"临时性"（后续运行通过），表明是竞态条件而非系统性缺陷——但噪音很大。

**2. 自动更新基础设施故障**
阿里云 OSS 镜像故障已连续数周将 Desktop 自动更新冻结在 0.28.4，影响所有无法访问 GitHub 回退的用户。独立更新器同样受到影响。这是分发可靠性问题，而非产品缺陷。

**3. 大型工作区的会话目录性能**
拥有大量活跃工作区文件（6,751+ 文件、1,738 个转录、5+ GiB）的开发者在切换会话时会遇到数秒延迟。性能分析数据清晰：超过 80% 的列表时间浪费在同步枚举和缓存抖动上——修复方案正在评审中，但尚未合并。

**4. 跨客户端会话可见性**
VSCode 扩展和 Desktop 为同一工作区路径计算出不同的存储 slug，导致在一个客户端创建的会话在另一个客户端不可见。影响同时使用两个客户端的开发者工作流。

**5. Managed Agent 通道耗尽**
外部 Shell 捕获通道在完成后未被回收，导致 Worker 在约 64 次调用后停止接收新的 shell 命令。长时间运行的代理工作流会遇到硬性上限。

---

*日报结束。数据来源：2026-12-08 github.com/QwenLM/qwen-code 活动记录。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*