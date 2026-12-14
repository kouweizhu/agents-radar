# AI CLI 工具社区动态日报 2026-12-14

> 生成时间: 2026-12-14 10:09 UTC | 覆盖工具: 7 个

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

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, version tags, issue numbers, code spans, etc. verbatim
4. Use natural technical Chinese register

Let me translate section by section:

Title: "AI CLI Tools Ecosystem — Cross-Tool Comparison Report" → "AI CLI 工具生态 — 跨工具对比报告"

I need to be careful about:
- Technical terms that have established Chinese equivalents
- Tables with proper Chinese formatting
- Maintaining the formal technical tone
- Keeping all code/project names in English
- Proper Chinese punctuation

Let me translate the full document:
</think>


# AI CLI 工具生态 — 跨工具对比报告

**日期：** 2026-12-14
**编制人：** 高级技术分析师
**用途：** 面向技术决策者和开发者的战略概览，帮助评估 AI CLI 工具格局

---

## 1. 生态概览

AI CLI 工具生态正处于高速成熟阶段，所有主流平台同时在可靠性、可扩展性和跨平台支持上快速迭代。Claude Code、Gemini CLI 和 Qwen Code 在社区活跃度上处于领先，而 GitHub Copilot CLI 和 OpenCode 则保持着更为稳健但有针对性的发布节奏。从 24 小时快照来看，**Agent 持久化、记忆管理、多供应商路由和本地执行**正成为行业明确的收敛方向——但各厂商追求这些目标的方式存在显著差异。Windows 平台支持和 MCP 生态集成是整个生态系统中两个最活跃的摩擦点，表明市场迫切需要填补这些关键缺口。

---

## 2. 活跃度对比

| 工具 | 发布（24h） | Issues 更新（24h） | PRs 更新（24h） | Discussions 更新（24h） | 发布节奏 |
|------|------------|-------------------|----------------|------------------------|---------|
| **Claude Code** | 0 | 50 | 0 | 不适用 | 滚动夜间版 |
| **OpenAI Codex** | 0 | 50 | 21 | 15 | 稳定版 + 内置 CLI |
| **Gemini CLI** | 1 个夜间版 | 50 | 31 | 不适用 | 滚动夜间版 |
| **GitHub Copilot CLI** | 1 个稳定版 | 16 | 0 | 不适用 | 稳定版发布 |
| **OpenCode** | 0 | 50 | 50 | 不适用 | 滚动夜间版 |
| **Pi** | 0 | 50 | 24 | 1 | 滚动夜间版 |
| **Qwen Code** | 3 个（CLI+SDK+Desktop） | 50 | 50 | 不适用 | 滚动夜间版 |

**关键观察：**

- **近 24 小时 PR 吞吐量最高：** OpenCode 和 Qwen Code（各 50 个 PR），表明开发速度极为激进
- **Discussions 活跃度最高：** OpenAI Codex（15 条），是唯一将 Discussions 作为主要社区渠道的工具——这对无法提交 Issues 的用户很有价值
- **发布节奏差异：** GitHub Copilot CLI 采用稳定版发布模式，受到企业客户的青睐；其他工具均为滚动夜间版
- **活跃度最低：** GitHub Copilot CLI（16 个 Issues，0 个 PR），但这反映的是其闭源、企业导向的模式，而非停滞

---

## 3. 共同的功能方向

多个工具社区一致出现了一些能力需求，表明市场存在普遍性需求：

### 跨机器同步与可移植状态
**涉及工具：** Claude Code、Gemini CLI、OpenCode、Pi

Claude Code (#81391) 和 Gemini CLI 都面临记忆与会话状态以绝对路径作为 key 的问题，导致跨机器状态碎片化。OpenCode (#18836) 和 Pi 都在寻求会话持久化和迁移能力。这是跨平台需求中呼声最高的单项功能。

**具体需求：** 稳定的项目身份标识、项目目录本地状态存储，以及原生的同步机制。

### 可配置的内存管理
**涉及工具：** Claude Code、Gemini CLI

Claude Code 用户希望可配置 MEMORY.md 大小限制 (#79217)，而 Gemini CLI 正在解决无限制会话文件加载导致的堆内存耗尽问题 (#30781)。两者面临的是同一个根本问题：当前的自动记忆系统存在用户无法调节的硬性限制。

**具体需求：** 可调节的内存预算、每个项目独立的记忆存储，以及内存压力下的优雅降级机制。

### MCP 生态强化
**涉及工具：** Claude Code、OpenAI Codex、Pi、Qwen Code

MCP 集成问题在多个平台都有出现：注册表认证（Copilot CLI #5568）、第三方 MCP 服务器故障（Copilot CLI #4647、Pi #12428）以及 MCP 服务器路由回归（Qwen Code）。MCP 协议正在成为事实标准，但其实现细节仍存在碎片化问题。

**具体需求：** 一致的 OAuth token 刷新处理、符合企业 WAF 要求的 User-Agent 头，以及跨厂商 MCP 服务器兼容性。

### Windows 平台一致性
**涉及工具：** 全部六款工具

每款工具都报告了 Windows 特有 bug：Claude Code（快速模式开关、控制台闪烁）、OpenAI Codex（容量错误、模型选择器）、Gemini CLI（进程清理、沙箱）、Copilot CLI（沙箱 CreateProcess 错误、审批 UI）、OpenCode（引号延迟、设置污染）、Qwen Code（Intel Mac 崩溃与 Windows 稳定性问题交织）。

**具体需求：** 平台感知的特性开关、跨 Windows 构建版本的可靠沙箱，以及跨操作系统的一致 API 行为。

### Agent 可靠性与恢复
**涉及工具：** Claude Code、Gemini CLI、Pi、Qwen Code

子 Agent 失败却报告成功（Gemini CLI #22323、Claude Code #85906）、通用模式下的会话挂起（Gemini CLI #21409）以及审批流程中的竞态条件（Qwen Code #19192）都指向同一个根本挑战：Agent 状态机对部分失败不够健壮。

**具体需求：** 明确的终止原因传递、工具部分失败时的自动恢复，以及长时间运行任务后会话检查点/恢复能力。

---

## 4. 差异化分析

### 架构理念

| 工具 | 方案 | 目标用户 |
|------|------|---------|
| **Claude Code** | 本地优先、CLI 原生、每个项目独立的记忆 | 希望完全掌控的个人开发者 |
| **OpenAI Codex** | 集成桌面端 + CLI、云优先 | 优先考虑无缝 IDE 集成的微软生态用户 |
| **Gemini CLI** | Agent 通信协议（ACP）作为一等公民协议 | 需要多 Agent 协作和基于 RPC 的编排的团队 |
| **GitHub Copilot CLI** | 企业托管、稳定版发布模式 | 有合规要求和中控管理需求的组织 |
| **OpenCode** | 多供应商聚合（OpenAI Go、Claude、Gemini 等） | 希望跨模型路由、统一访问的开发者 |
| **Pi** | 本地模型支持（Ollama）、codemode 脚本 | 运行本地模型或构建自定义 Agent 管道的开发者 |
| **Qwen Code** | 托管 Agent 基础设施、Qwen 特定优化 | 使用阿里巴巴 Qwen 模型系列、需要托管会话功能的团队 |

### 独特的技术差异化

**Gemini CLI** 是唯一将 ACP（Agent 通信协议）作为一等公民协议的工具，用于多 Agent 协作，在团队协作型 Agent 工作流方面具有独特优势。

**OpenCode** 通过在单一 CLI 接口下聚合多个供应商（OpenAI、Anthropic、Google 等）实现差异化，让用户无需切换上下文即可跨模型路由请求。

**Pi** 提供原生 Ollama/本地模型支持，在本次对比中是唯一专为完全离线操作和自托管模型设计的工具。

**Qwen Code** 拥有最成熟的托管 Agent 基础设施，具备启动边界写入租约、会话检查点恢复和无损转录压缩等功能——这些功能专为生产级 Agent 部署设计。

**GitHub Copilot CLI** 专注于与 GitHub 生态系统的集成（GitHub Mobile 远程控制、仓库级钩子），而非底层 CLI 功能的打磨。

### 发布与稳定性模式

**GitHub Copilot CLI** 以稳定版发布模式独树一帜——企业客户获得的是经过版本控制和测试的发布版本，而非夜间构建版本。其他工具均为滚动夜间版，自动化测试覆盖率参差不齐。

---

## 5. 社区势头与成熟度

### 高节奏社区（活跃开发）

| 工具 | 指标 | 评估 |
|------|------|------|
| **Qwen Code** | 24 小时内 50 个 PR、3 个同步发布（CLI+SDK+Desktop）、活跃的 CI 管道开发 | 发展最快；滚动发布配合激进的特性迭代节奏 |
| **Gemini CLI** | 24 小时内 31 个 PR、带有清晰变更日志的夜间发布、活跃的 ACP 协议开发 | 势头强劲；ACP 协议开发表明长期架构投入 |
| **OpenCode** | 24 小时内 50 个 PR、多供应商聚合、活跃的插件架构工作 | 高节奏；在构建平台而非单一工具 |
| **Pi** | 24 小时内 24 个 PR、本地模型支持、codemode 脚本演进 | 稳扎稳打；聚焦可扩展性和可靠性 |

### 成熟但专注的社区

| 工具 | 指标 | 评估 |
|------|------|------|
| **OpenAI Codex** | 21 个 PR、15 条 Discussions、稳定的桌面集成 | 活跃但偏企业向；Discussions 是主要社区渠道 |
| **Claude Code** | 50 个 Issues、24 小时内 0 个 PR（可能走内部开发） | Issue 处理活跃但 PR 透明度较低；可能使用私有开发渠道 |

### 成长中的社区

| 工具 | 指标 | 评估 |
|------|------|------|
| **GitHub Copilot CLI** | 16 个 Issues、稳定版 v1.0.126-4、无可见的公开 PR 活动 | 企业导向；透明度有限暗示闭源开发或 GitHub 内部流程 |

### 社区健康信号

- **Issue 解决率：** Gemini CLI、Qwen Code 和 Pi 正在积极关闭 Issues 并配有明确的修复 PR。Claude Code 存在大量过时 Issues 积压（多个标记为 `stale`）。
- **Discussions 论坛采用：** OpenAI Codex 是唯一将 Discussions 作为主要社区渠道的工具——这是面向无法提交 Issues 的用户的刻意选择。
- **Bug 报告质量：** OpenCode 的 Issues 附有最详细的复现步骤和错误诊断；Copilot CLI 的 Issues 通常较短且偏向支持类请求。

---

## 6. 趋势信号

### 从社区反馈看行业走向

**1. MCP 协议正在成为基础设施**

MCP 集成已不再是可选项。每款主流 CLI 工具都在投资 MCP 服务器支持、OAuth 处理和注册表连接。Token 刷新行为、User-Agent 要求和服务器路由方面的碎片化表明，MCP 规范需要更清晰的合规指导。预计 MCP 在 2026 年将成为 AI 工具的标配。

**2. 跨机器和项目本地状态是最大的痛点**

关于绝对路径作为记忆 key、碎片化会话状态、跨机器无法同步的抱怨高度集中，这释放了一个强烈信号：开发者需要可移植的、项目作用域的 Agent 状态，能随代码库一起流转。这与 `.gitignore`、`node_modules` 和其他项目本地约定的演进轨迹一致。

**3. Windows 是最薄弱环节**

尽管 Windows 是开发者占比最高的桌面操作系统，但本次对比中的每款工具都报告了 Windows 特有 bug——从沙箱故障到 UI 冻结再到认证问题。整个生态集体在 Windows 测试上投入不足。这是一个战略性的缺口。

**4. 本地模型支持正在成为差异化因素**

Pi 的原生 Ollama 集成和 Qwen Code 的本地基准测试展示（Mac mini M4 Pro 运行 Qwen4-35B-A3B 达到 84 tok/s）表明，本地模型推理已达到实际可用水平。这将支持完全离线的 AI 编码工作流，并减少对 API 配额的依赖。

**5. Agent 可靠性是核心工程挑战**

围绕子 Agent 失败、会话挂起、编辑丢失和审批流程竞态条件的大量 Issues 表明，当前这代 AI CLI 工具已达到其可靠性架构的极限。下一波开发将聚焦于让 Agent 可恢复、可确定和可审计，而非新增特性。

**6. 稳定版 vs. 滚动夜间版反映目标市场细分**

GitHub Copilot CLI 的稳定版发布模式与其他工具的滚动夜间版并非偶然——这反映了企业市场与个人开发者市场的细分。企业客户愿意为稳定性保障支付溢价；个人开发者则偏好快速获取新特性。

---

## 决策者摘要

| 考量因素 | 推荐工具 |
|---------|---------|
| **有合规要求的企业** | GitHub Copilot CLI（稳定版发布、托管部署） |
| **多供应商灵活性** | OpenCode（聚合 OpenAI、Anthropic、Google 等多供应商） |
| **多 Agent 团队协作** | Gemini CLI（ACP 协议）、Qwen Code（托管 Agent 基础设施） |
| **完全离线 / 本地模型使用** | Pi（原生 Ollama 支持） |
| **Anthropic 生态集成** | Claude Code（原生 Claude 支持、每个项目独立的记忆） |
| **Windows 优先环境** | 目前暂无——各工具 Windows 支持均为最弱；建议关注 Gemini CLI 和 Qwen Code 的改进动态 |

---

*本报告基于六款主流 AI CLI 工具的 24 小时 GitHub 活动快照生成。数据来源为 2026-12-14 的公开仓库。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate this technical report from English to Simplified Chinese. Let me go through it carefully:

1. I need to preserve all Markdown structure
2. Keep URLs, code, numbers, etc. as-is
3. Use natural technical Chinese register
4. Output only the translation, no preamble or fences

Let me translate section by section:

**Title and intro:**
- "Claude Code Skills Community Highlights Report" → "Claude Code Skills 社区亮点报告"
- "Data as of" → "数据截至"
- "Source" → "来源"

**Section 1: Top Skills Ranking**
- "The following Skills (PRs) represent the most active development areas, ranked by significance of functionality and engagement" → These are active development areas
- Keep all PR numbers, usernames, status labels as-is
- Translate descriptive text naturally
- "Pixel art, sprites, tilemaps, sound for Python 2D games" → "像素画、精灵图、瓦片地图、Python 2D 游戏音效"
- "Spec-to-Notion task transformation; resume scoring" → "规格说明书转 Notion 任务；简历评分"
- "Solidity/Rust static analysis + TON blockchain audit anchoring" → "Solidity/Rust 静态分析 + TON 区块链审计锚定"
- "Markdown → MP4 with realistic voiceovers via Marp" → "Markdown 转 MP4，通过 Marp 实现逼真人声旁白"
- "SCNet HPC cluster operation via SSH/Slurm" → "通过 SSH/Slurm 操作 SCNet HPC 集群"
- "Orphan/widow control, numbering alignment for AI docs" → "孤行/寡行控制，AI 文档编号对齐"
- "CWE-78 mitigation: removed `shell=True` injection risk" → "CWE-78 缓解：移除 `shell=True` 注入风险"


- Bug fix PRs describe patches for MCP compatibility issues, DOCX timeout handling, and XLSX defined name edge cases.

**Section 2: Community Demand Trends**
- Security and trust concerns dominate discussions, particularly around community skills impersonating official offerings, which users may trust without realizing they're unofficial.

**Section 3: High-Potential Pending Skills**
- Notable mentions include notion-spec-to-implementation for transforming specs into Notion tasks with acceptance criteria and progress tracking, quantitative-resume for evaluating resumes against job requirements, and md2video for converting Markdown to video content.
- Additional tools in the pipeline cover smart contract auditing with TON blockchain verification, HPC cluster operations through SSH and Slurm, and typography controls for AI-generated documents.
- A security fix addressing shell injection vulnerabilities requires re-review before final approval.

**Section 4: Skills Ecosystem Insight**
- Community focus centers on strengthening evaluation tooling and security hardening—particularly around trigger reliability, trust boundaries, and preventing command injection vulnerabilities.
- The ecosystem is shifting from rapid feature development toward building production-grade reliability.
</think>


# Claude Code Skills 社区亮点报告
**数据截至 2026-12-14 | 来源: github.com/anthropics/skills**

---

## 1. Skills 排行榜

以下 Skills（PR）代表最活跃的开发领域，按功能重要性和社区参与度排序：

| PR | Skill | 作者 | 状态 | 核心方向 |
|----|-------|------|------|----------|
| [#525](https://github.com/anthropics/skills/pull/525) | **pyxel**（复古游戏开发） | kitao | OPEN | Python 2D 游戏的像素画、精灵图、瓦片地图、音效 |
| [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation** + quantitative-resume-auditor | mrdesouzaphd-cmyk | OPEN | 规格说明书转 Notion 任务；简历评分 |
| [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor** | ProofCore-Protocol | OPEN | Solidity/Rust 静态分析 + TON 区块链审计锚定 |
| [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio** | 70v-Yoyo | OPEN | Markdown 转 MP4，通过 Marp 实现逼真人声旁白 |
| [#1615](https://github.com/anthropics/skills/pull/1615) | **scnet-hpc** | lql341 | OPEN | 通过 SSH/Slurm 操作 SCNet HPC 集群 |
| [#514](https://github.com/anthropics/skills/pull/514) | **document-typography** | PGTBoos | OPEN | AI 文档的孤行/寡行控制、编号对齐 |
| [#1980](https://github.com/anthropics/skills/pull/1980) | **webapp-testing** 安全修复 | Pcmhacker-piro | OPEN | CWE-78 缓解：移除 `shell=True` 注入风险 |

**获得较多关注的 Bug 修复 PR：**

- [#1742](https://github.com/anthropics/skills/pull/1742)：MCP builder 适配 `mcp>=2.0.0` API 变更（streamable_http_client 重命名）
- [#1792](https://github.com/anthropics/skills/pull/1792)：DOCX 现将 LibreOffice 超时报告为错误并验证输出
- [#2019](https://github.com/anthropics/skills/pull/2019)：XLSX 外部链接检测现已处理工作表作用域的已定义名称

---

## 2. 社区需求趋势

对 Issues 的分析揭示了四个高度集中的需求领域：

### 🔴 安全与信任（#492 — 46 条评论，活动量最高）
**Issue：**社区技能以 `anthropic/` 命名空间分发，造成信任边界滥用
> 用户可能误以为某社区技能是 Anthropic 官方发布，从而授予其过高权限。

这是讨论量最高的话题，表明命名空间治理或来源验证亟需推进。

### 🔄 组织级工作流（#228 — 17 条评论，8 👍）
**请求：**在 Claude.ai 中启用组织级技能共享
> 当前需要在 Slack/Teams 间手动下载上传循环。用户希望有共享技能库或直接分享链接。

### 🐛 评测基础设施（#556 — 13 条评论，7 👍）
**Bug：**`run_eval.py` 使用 `claude -p` 时对所有查询的触发率为 0%
> 评测工具静默失败，导致无法进行技能触发优化。相关 Issue [#1352](https://github.com/anthropics/skills/issues/1352) 确认并行 workers 会破坏技能 UUID 匹配。

### 📄 文档处理质量（#189 — 6 条评论，9 👍）
**Bug：**`document-skills` 和 `example-skills` 安装了相同内容
> 导致 Claude Code 上下文窗口中出现重复技能。指向技能市场打包/分发环节的问题。

### 💡 新技能提案（趋势方向）
- **紧凑记忆表示法**（[#1329](https://github.com/anthropics/skills/issues/1329)）：用于长时间运行会话的符号化代理状态
- **推理质量门控管道**（[#1385](https://github.com/anthropics/skills/issues/1385)）：任务前校准 + 对抗性审查 + 交付验证流程
- **代理治理**（[#412](https://github.com/anthropics/skills/issues/412)，CLOSED）：策略执行、威胁检测、信任评分模式

---

## 3. 潜力待发布技能

以下 PR 包含完整实现的技能，等待合并——有望近期上线：

| PR | Skill | 亮点 |
|----|-------|------|
| [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation** | 将产品规格转化为 Notion 任务，含验收标准和进度追踪 |
| [#1245](https://github.com/anthropics/skills/pull/1245) | **quantitative-resume-auditor** | 基于职位描述对简历进行评分 |
| [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio** | 零成本 Markdown 转 MP4，带类人声旁白 |
| [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor** | 智能合约静态分析 + TON 区块链存证 |
| [#1615](https://github.com/anthropics/skills/pull/1615) | **scnet-hpc** | SSH/Slurm HPC 集群工作流 |
| [#514](https://github.com/anthropics/skills/pull/514) | **document-typography** | 防止 AI 生成文档出现孤行/寡行 |

**阻碍合并的安全修复：** [#1980](https://github.com/anthropics/skills/pull/1980)（webapp-testing 移除 `shell=True`）可能需要重新审查后才能合并。

---

## 4. Skills 生态洞察

> **社区最集中的需求是可靠的评测工具链和安全加固**——触发评测可靠性（[#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)）、信任边界完整性（[#492](https://github.com/anthropics/skills/issues/492)）以及命令注入防护（[#1980](https://github.com/anthropics/skills/pull/1980)、[#1394](https://github.com/anthropics/skills/issues/1394)）相关话题占据主导，表明生态系统正在从功能扩展阶段向生产级可靠性演进。

---

*报告数据来源：github.com/anthropics/skills 公开信息*

---

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the entire content while preserving:
- Markdown structure (headings, tables, lists, blockquotes, etc.)
- URLs and link references
- Code-related terms like issue numbers, repository names, file paths
- Numbers, dates, and technical identifiers
- The natural technical Chinese register

Let me translate this carefully:

**Title**: Claude Code 社区日报 → Claude Code 社区日报 (keeping the title as is)

**Section 1: Today's Highlights**
- Replace "Claude Code community" with "Claude Code 社区"
- "Major themes emerge around" → "主要议题集中在"
- "widespread demand" → "广泛需求"
- "no new releases or pull requests" → "过去 24 小时内无新版本发布或 PR 合并"

**Section 2: Releases**
- Translate "No new releases in the last 24 hours" → "过去 24 小时内无新版本发布"

**Section 3: Hot Issues**
- Translate the intro sentence
- For each issue, translate the description naturally while keeping the technical terms

**Section 4: Key PR Progress**
- Translate the note about no PRs

**Section 5: Feature Request Trends**
- Translate section headers and bullet points

**Section 6: Developer Pain Points**
- Translate the table structure and content
- Translate the subsections

**Footer**: Translate the footer note

Let me write this out properly:
</think>


# Claude Code 社区日报

**日期：** 2026-12-14
**来源：** [anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 1. 今日要闻

过去 24 小时内，Claude Code 社区共有 50 条 issue 更新，开发者活跃度依旧。核心议题集中在 **内存管理配置**、**跨设备状态同步**以及 **Windows 桌面端体验优化** 三个方面。用户对于用量限制的可见性以及自动内存系统缺乏可配置限制的问题反应尤为强烈。

过去 24 小时内无新版本发布，亦无 PR 合并。

---

## 2. 版本发布

过去 24 小时内无新版本发布。

---

## 3. 热门 Issue

以下 10 个 Issue 引发了最多的社区讨论：

### Issue #79217 — MEMORY.md 索引大小限制应支持配置
**作者：** zzelner | **评论数：** 15 | **👍：** 5
**标签：** enhancement, memory, area:core, platform:macos, stale
**链接：** [Issue #79217](https://github.com/anthropics/claude-code/issues/79217)

目前用户无法自定义自动内存索引的 200 行/25KB 限制。对于大型 memory 文件的项目，这成为一个显著的痛点，迫使用户不得不手动筛选条目。高评论数反映了社区对此配置选项的广泛需求。

---

### Issue #92080 — Fable 5.1 周限额未在 CLI 中显示
**作者：** gmantova | **评论数：** 12 | **👍：** 1
**标签：** enhancement, platform:windows, area:cost, area:statusline, duplicate
**链接：** [Issue #92080](https://github.com/anthropics/claude-code/issues/92080)

Fable 5.1 有独立的周用量限制，但用户完全无法感知——statusline 没有钩子、`/usage` 无输出、也无 API 端点。订阅用户无法监控剩余配额，导致在活跃使用过程中遭遇意外中断。

---

### Issue #96018 — `claude project mv` 命令用于项目迁移
**作者：** likemusic | **评论数：** 9 | **👍：** 4
**标签：** enhancement, area:cli, stale
**链接：** [Issue #96018](https://github.com/anthropics/claude-code/issues/96018)

移动项目目录会破坏 Claude Code 的状态追踪（转录记录、memory、提示词历史、会话注册表、profile）。该功能请求建议提供专用命令，在目录迁移后重新定位所有项目状态——这是开发者重构工作区时的实际需求。

---

### Issue #81391 — 稳定的项目标识 + 跨设备同步
**作者：** Rapsody0 | **评论数：** 6 | **👍：** 4
**标签：** area:core
**链接：** [Issue #81391](https://github.com/anthropics/claude-code/issues/81391)

自动 memory 按绝对路径作为索引，导致同一项目在不同设备上（如 `/home/user/...` vs `/Users/user/...`）会生成独立、互不关联的 memory 存储。用户期望稳定的项目标识，以及 auto-memory 和 portable profile 状态的一级跨设备同步支持。

---

### Issue #90394 — 将 per-project memory 存储在项目目录内
**作者：** gmantova | **评论数：** 6 | **👍：** 2
**标签：** enhancement, memory
**链接：** [Issue #90394](https://github.com/anthropics/claude-code/issues/90394)

当前 per-project memory 存储在 `~/.claude/projects/<路径哈希>/` 下，导致其与设备绑定。对于通过 Dropbox 等工具同步共享仓库或使用同一代码库的用户，期望将项目级 memory 与代码一起存储在项目目录中。

---

### Issue #107819 — 桌面端侧边栏：显示最近活动及实时状态
**作者：** delaius77 | **评论数：** 5 | **👍：** 0
**标签：** enhancement, area:desktop, stale
**链接：** [Issue #107819](https://github.com/anthropics/claude-code/issues/107819)

同时运行多个 Claude Code 会话的高级用户需要可视化的会话状态指示器（工作中、等待中、空闲中），无需逐一打开每个会话即可了解状态。当前的侧边栏仅显示标题，用户只能手动探索各会话的状态。

---

### Issue #106064 — 项目概览页面展示正在处理的工作状态
**作者：** Thenewmanator15 | **评论数：** 5 | **👍：** 1
**标签：** enhancement, area:ui, area:desktop, stale
**链接：** [Issue #106064](https://github.com/anthropics/claude-code/issues/106064)

用户期望一个项目概览仪表板，一目了然地展示所有活跃会话及其当前工作状态——减少在侧边栏手动分组会话的需求。

---

### Issue #85906 — 支持删除单个会话
**作者：** raytry | **评论数：** 5 | **👍：** 4
**标签：** enhancement, area:tui, area:core, stale
**链接：** [Issue #85906](https://github.com/anthropics/claude-code/issues/85906)

目前仅存在 `claude project purge` 命令，会删除项目的所有状态。用户期望精细化控制，能够仅删除某个孤立的会话而不至于清空整个项目的历史记录。

---

### Issue #100998 — Windows 上 Fast 模式切换提示不准确
**作者：** igayowai | **评论数：** 5 | **👍：** 1
**标签：** bug, platform:windows, area:ui, area:desktop
**链接：** [Issue #100998](https://github.com/anthropics/claude-code/issues/100998)

在 Windows 上，Claude Desktop 显示 "Fast" 模式已启用，但实际上会话无法享受该模式（因 `sdk_opt_in_required` 和 `extra_usage_disabled`）。用户看到的 UI 状态与实际行为不一致，造成误导。

---

### Issue #92081 — statusline 中 rate_limits 键缺失而非返回 null
**作者：** gmantova | **评论数：** 5 | **👍：** 0
**标签：** bug, platform:windows, area:statusline
**链接：** [Issue #92081](https://github.com/anthropics/claude-code/issues/92081)

当某个 rate-limit 时间窗口无数据时，该键会被从 statusline 钩子负载中省略而非设为 `null`。这导致状态栏实现无法区分"未知"与"已用 0%"——这是一个微妙但对监控集成至关重要的 bug。

---

## 4. 重要 PR 进展

过去 24 小时内无 PR 合并或更新。

---

## 5. 功能请求趋势

从全部 30 条 issue 的分析来看，以下功能方向占据主导：

### 内存与状态管理（主导主题）
- MEMORY.md 大小限制可配置 ([#79217](https://github.com/anthropics/claude-code/issues/79217))
- 项目目录内的 per-project memory ([#90394](https://github.com/anthropics/claude-code/issues/90394))
- 稳定的项目标识与跨设备同步 ([#81391](https://github.com/anthropics/claude-code/issues/81391))
- 目录迁移用的 `claude project mv` 命令 ([#96018](https://github.com/anthropics/claude-code/issues/96018))

### 桌面应用与 UI 增强
- 侧边栏会话状态指示器 ([#107819](https://github.com/anthropics/claude-code/issues/107819))
- 项目概览仪表板 ([#106064](https://github.com/anthropics/claude-code/issues/106064))
- Agent 视图主/从布局分割 ([#109379](https://github.com/anthropics/claude-code/issues/109379))
- Remote Control 主题渲染问题 ([#110383](https://github.com/anthropics/claude-code/issues/110383))

### 成本与用量可见性
- Fable 5.1 周限额展示 ([#92080](https://github.com/anthropics/claude-code/issues/92080))
- 计划用量在 scheduled runs 中的读取 ([#115971](https://github.com/anthropics/claude-code/issues/115971))
- 准确的 statusline rate limit 处理 ([#92081](https://github.com/anthropics/claude-code/issues/92081))

### CLI 与会话管理
- 删除单个会话的能力 ([#85906](https://github.com/anthropics/claude-code/issues/85906))
- GitHub issue 搜索集成 ([#101815](https://github.com/anthropics/claude-code/issues/101815))
- 响应回滚的键盘导航 ([#109339](https://github.com/anthropics/claude-code/issues/109339))

---

## 6. 开发者痛点

社区反复出现的困扰集中在：

| 痛点 | 频率 | 代表性 Issue |
|------------|-----------|----------------------|
| **内存限制无法配置** | 高 | #79217, #90394 |
| **跨设备状态隔离** | 高 | #81391, #90394 |
| **Fable 用量限制不可见** | 中高 | #92080, #115971 |
| **Windows 平台稳定性问题** | 中 | #100998, #92081, #112145, #112137 |
| **无法删除单个会话** | 中 | #85906 |
| **桌面应用 UX 局限** | 中 | #107819, #106064 |
| **Statusline 数据不一致** | 中 | #92081 |
| **恢复会话时 prompt cache 效率低** | 中低 | #111435, #105564 |

### 关键平台问题
多个 Windows 特定 bug 表明平台一致性工作仍需推进：
- Remote Control 断连 ([#112145](https://github.com/anthropics/claude-code/issues/112145))
- VS Code 扩展 rm 权限误报 ([#112137](https://github.com/anthropics/claude-code/issues/112137))
- Fast 模式切换状态误导 ([#100998](https://github.com/anthropics/claude-code/issues/100998))

### 性能问题
用户反映在恢复会话或启动新进程时 prompt cache 效率低下，约 17k tokens 被不必要地重新写入 ([#105564](https://github.com/anthropics/claude-code/issues/105564), [#111435](https://github.com/anthropics/claude-code/issues/111435))。

---

*本日报数据来源为 [anthropics/claude-code](https://github.com/anthropics/claude-code) 仓库，生成于 2026-12-14。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me analyze the content and translate it carefully, following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Issue/PR references stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

Title and intro:
"OpenAI Codex Community Digest" → "OpenAI Codex 社区摘要"
"Date: 2026-12-14" → "日期：2026-12-14"
"Repository: github.com/openai/codex" → "仓库：github.com/openai/codex"

Section 1: Today's Highlights
"the Codex community reports" → "Codex 社区报告"
"Windows-specific reliability issues" → "Windows 特定可靠性问题"
"capacity errors" → "容量错误"
"model availability inconsistencies" → "模型可用性不一致"
"Connectivity problems" → "连接问题"
"Plus and Pro subscribers" → "Plus 和 Pro 订阅用户"
"team continues shipping TUI improvements" → "团队持续交付 TUI 改进"
"performance optimization" → "性能优化"
"voice session handling" → "语音会话处理"
"developer experience enhancements" → "开发者体验增强"

Section 2: Releases
"No new releases in the last 24 hours." → "过去 24 小时内无新版本发布。"
"The last release activity appears in earlier builds" → "最后发布的版本活动出现在早期构建版本中"
"bundled CLI versions ranging 0.164.0–0.177.4" → "捆绑的 CLI 版本范围为 0.164.0–0.177.4"


"in issue reports" → "在问题报告中"

Now for the Hot Issues table. I'll preserve the structure and translate the content while keeping technical terms and identifiers in English:

| # | Title | Author | Comments | Why It Matters |
|---|-------|--------|----------|----------------|
| [#64618](https://github.com/openai/codex/issues/64618) | **[Windows] Repeated capacity errors and 329–359s retry delays** | jingyihu818 | 77 | Most-discussed issue; Plus users face unusable Codex with excessive backoff despite available quota. Reproduced across multiple GPT-6 variants. |

I'll focus on translating the key technical concepts while maintaining the table structure. The critical elements are the issue title, author, comment count, and the significance of the issue. I'll ensure technical terms remain in English, as they are likely familiar to the Chinese developer community reading this newsletter. I'll continue the thought about platform reliability issues affecting Plus and Pro users, noting the specific technical challenges around model availability and connectivity. The problem spans multiple operating systems, with Windows users experiencing particularly severe delays in retry attempts, while subscribers encounter persistent access limitations despite available quotas.

Windows users face critical reliability challenges, with capacity errors causing 300-second delays that render the service effectively unusable. Model availability remains inconsistent across platforms, creating frustrating user experiences for paid subscribers. These connectivity and access issues suggest underlying infrastructure strain that impacts professional workflow productivity. The Composer prediction system has stopped functioning, with server sampling rates dropping to zero for Pro subscribers at $200. A feature request for secure environment variable passing to hooks has gained traction, receiving 15 upvotes and addressing important security and isolation concerns. Windows desktop users report console window disruptions during idle periods, while critical capacity issues are blocking Plus users across multiple accounts. Model availability discrepancies are emerging, with newer models disappearing from the Windows interface.

Recent development efforts focus on improving the Terminal User Interface, introducing Vim-style editing motions and enhancing system sleep detection. Key improvements include showing the selected model in the slash menu, optimizing project file reloading, and implementing SQLite incremental auto-vacuum for Windows. Cloud voice call handling and archive prompt unification are also underway, with progress on propagating turn metadata to standalone web search remaining open.

The community is exploring long-running conversation maintenance and hierarchical project structures, with developers seeking ways to improve deterministic local execution and reduce token consumption through multi-agent coordination.

Emerging developer tools include an offline usage report, workspace diff detection for Claude Code handoffs, and deterministic engineering guardrails. Projects like AgentForge, cli-anything-pc, and ai-orchestrator are expanding agent coordination capabilities, while security-focused tools like FinShield are addressing hidden instruction vulnerabilities.

These initiatives highlight a growing trend toward more robust, controlled, and secure AI agent development across multiple platforms and use cases.

Developers are grappling with critical platform-specific reliability challenges. Windows users experience severe connectivity problems with excessive retry delays and model picker inconsistencies. macOS and Linux users face unique regressions like message blocking and system-specific usability issues. Voice session instability and model availability gaps further complicate cross-platform development.

Token consumption remains a significant concern, with rapid quota depletion despite increased limits. Prediction UI failures and safety check false positives create additional friction in the development workflow, potentially blocking legitimate use cases.

I'm generating a summary that highlights key platform-specific challenges and user-reported issues in the Codex community. The translation focuses on capturing the technical nuances of reported problems, from token consumption to prediction system failures. The goal is to provide a concise overview of critical technical pain points experienced by users across different platforms.

The text reflects ongoing community discussions about technical limitations, with emphasis on reproducibility, security considerations, and agent coordination challenges. These issues represent significant points of friction for developers working with Codex's advanced AI capabilities.
</think>


OpenAI Codex 社区摘要

**日期：** 2026-12-14
**仓库：** github.com/openai/codex

---

## 一、今日要点

Codex 社区报告了严重的 Windows 特定可靠性问题，多个高评论量 issue 均围绕容量错误、模型可用性不一致以及影响 Plus 和 Pro 订阅用户的连接问题展开。同时，团队持续交付 TUI 改进——过去 24 小时内合并了六个 PR，聚焦于性能优化、语音会话处理以及 macOS、Linux 和 Windows 跨平台开发者体验增强。

---

## 二、版本发布

**过去 24 小时内无新版本发布。** 最新发布活动出现在早期构建版本中（issue 报告中涉及的捆绑 CLI 版本范围为 0.164.0–0.177.4）。

---

## 三、热门 Issue

| # | 标题 | 作者 | 评论数 | 重要性说明 |
|---|-------|--------|----------|----------------|
| [#64618](https://github.com/openai/codex/issues/64618) | **[Windows] 反复出现容量错误且重试延迟 329–359 秒** | jingyihu818 | 77 | 评论最多的 issue；Plus 用户面临 Codex 几乎不可用的状况，尽管配额充足却遭遇过度退避。已在多个 GPT-6 变体上复现。 |
| [#60537](https://github.com/openai/codex/issues/60537) | **[Linux 桌面版] 听写取消后播放增益永久降低** | baob-zhang | 35 | 音频生命周期缺陷导致听写会话异常结束后播放音量持续下降。 |
| [#37231](https://github.com/openai/codex/issues/37231) | **macOS 锁定计算机使用在密码字段出现前就退出** | danieltty | 22 | macOS 显示器睡眠解锁回归问题阻止自动化工作流；行为偶发增加了调试难度。 |
| [#51667](https://github.com/openai/codex/issues/51667) | **[macOS VM] 更新至 26.1002.52244 后 Codex 消息被屏蔽** | iamwavecut | 21 | Pro 订阅用户更新后完全无法使用 Codex；疑似安全检查回归问题。 |
| [#67455](https://github.com/openai/codex/issues/67455) | **账户特定容量错误，server_overloaded 退避 300–380 秒** | MOVIBALE | 15 | Pro 用户使用率仅 1% 却遭遇容量问题，收到极端退避；报告的模型与实际不匹配（gpt-6.3-astra 下报告 gpt-6-luna）。 |
| [#57103](https://github.com/openai/codex/issues/57103) | **Composer 预测停止工作——服务器采样率为 0** | zhangzhenguo-it | 11 | Pro $200 用户的内联预测功能失效；影响多轮编码会话的服务器端采样问题。 |
| [#44902](https://github.com/openai/codex/issues/44902) | **为应用服务器启动的钩子提供 Hook 作用域客户端环境变量白名单** | sding3 | 10 | 安全功能请求（15 👍），支持向钩子安全传递作用域环境变量——解决安全和隔离问题。 |
| [#34266](https://github.com/openai/codex/issues/34266) | **[Bug] Windows 桌面应用闪烁可见的控制台窗口** | coka19911115 | 8 | 内部 git/taskkill 子进程的控制台窗口在空闲期间也会打断输入并干扰窗口焦点。 |
| [#56373](https://github.com/openai/codex/issues/56373) | **[严重] 两个账户的 Codex 均不可用——模型处于容量状态** | hoanacantincus-cmd | 4 | 跨账户容量问题导致 Plus 用户完全无法使用 Codex。 |
| [#67357](https://github.com/openai/codex/issues/67357) | **[Windows 桌面版] 捆绑 CLI 0.177.1 中选择器缺少 GPT-6.3 Astra** | YudachiL | 4 | 模型目录不匹配导致新版模型从 Windows 选择器中消失；有用户提到使用独立 CLI 目录作为临时方案。 |

---

## 四、关键 PR 进展

| # | 标题 | 状态 | 影响 |
|---|-------|--------|--------|
| [#67878](https://github.com/openai/codex/pull/67878) | 在 TUI 斜杠菜单中 `/model` 旁显示当前选中的模型 | CLOSED | 无需打开选择器即可显示当前模型，改善模型选择体验 |
| [#67809](https://github.com/openai/codex/pull/67809) | 路由缓存命中时避免重新加载项目文件 | CLOSED | 减少网络驱动器延迟；防止共享路由键的其他会话被阻塞 |
| [#67796](https://github.com/openai/codex/pull/67796) | 重连 Cloud 时丢弃被替代的部分回复 | CLOSED | 修复 steer 中断后 TUI 显示陈旧文本与新答案混杂的问题 |
| [#67795](https://github.com/openai/codex/pull/67795) | Windows 上默认 SQLite 为增量自动 vacuum | CLOSED | 单事务 WAL 设置改善 Windows 数据库初始化性能 |
| [#67791](https://github.com/openai/codex/pull/67791) | MXC 沙箱中跳过空驱动器和无法识别的卷 | CLOSED | 防止沙箱化命令在无介质的驱动器上阻塞 |
| [#67780](https://github.com/openai/codex/pull/67780) | 为 TUI 添加 Vim 风格的复制动作 | CLOSED | `yy`、`yw`、`y$` 等支持高效复制转录内容，不打断光标和滚动 |
| [#67749](https://github.com/openai/codex/pull/67749) | Ctrl+C 和 `/archive` 使用相同侧边栏存档提示 | CLOSED | 统一跨输入方式的存档确认体验 |
| [#67747](https://github.com/openai/codex/pull/67747) | 保持 Cloud 语音通话绑定到所属后端和账户 | CLOSED | 防止 TUI 在语音会话期间显示错误后端 |
| [#67745](https://github.com/openai/codex/pull/67745) | 在 macOS 上检测 TUI 通话期间的系统睡眠 | CLOSED | 处理唤醒/断开竞争条件；改善 macOS 语音会话可靠性 |
| [#31911](https://github.com/openai/codex/pull/31911) | 将回合元数据传播到独立网页搜索 | OPEN | 启用扩展工具的逐回合元数据转发；包含回归测试 |

---

## 五、热门讨论

### Ideas（想法）

| # | 标题 | 作者 | 评论数 | 概要 |
|---|-------|--------|----------|---------|
| [#64264](https://github.com/openai/codex/discussions/64264) | **保持长时间运行的 Codex 对话不偏离轨道** | forgottenlab | 5 | 提出多轮软件开发、研究和规划会话中的对话方向维护机制 |
| [#66171](https://github.com/openai/codex/discussions/66171) | **超越嵌套文件夹：支持指令继承的层级化项目** | forgottenlab | 1 | 请求支持策略覆盖和可复用指令集的嵌套项目结构，用于治理 |

### Show and Tell（展示）

| # | 标题 | 作者 | 概要 |
|---|-------|--------|---------|
| [#66021](https://github.com/openai/codex/discussions/66021) | **超越 Token 削减：确定性本地执行与 LLM 协作** | forgottenlab | 通过确定性本地执行模式减少 Token 消耗的实证研究 |
| [#67419](https://github.com/openai/codex/discussions/67419) | **AgentCost Local：Codex Token 快照离线使用报告** | longint2 | v0.6.0 发布，新增 `--check` 诊断标志用于图表日期验证 |
| [#67862](https://github.com/openai/codex/discussions/67862) | **Agent Canvas：当 Codex 技能不同时预览 Claude Code 交接** | tianyurx | 追踪编码智能体间的任务交接与工作区差异检测 |
| [#67861](https://github.com/openai/codex/discussions/67861) | **Clean Code v3.1.0：Codex 的确定性工程防护栏** | osvfelices | 阻止绕过 lint 规则、调试输出和不必要注释；与 Claude Code 兼容 |
| [#67834](https://github.com/openai/codex/discussions/67834) | **Built with Codex：捕获简历文件名用在错误的求职申请上** | FloatingPegasus | 使用回归测试捕获文件混淆问题的找工作项目 |
| [#67778](https://github.com/openai/codex/discussions/67778) | **两个测试通过、一个编辑丢失——NoNudge 可复现 Codex 示例** | lilcipherx | 演示智能体生成差异中的编辑丢失检测挑战 |
| [#67771](https://github.com/openai/codex/discussions/67771) | **AgentForge & cli-anything-pc：多智能体测试框架和 Rust CLI for Codex** | leehogwang | Worker + Evaluator 开放源码框架（npm 发布 53+ 次），用于 `codex exec` |
| [#67742](https://github.com/openai/codex/discussions/67742) | **macOS 应用和 CLI：协调其他智能体在配额耗尽时接替 Codex** | cilesizemre | ai-orchestrator 在主智能体耗尽配额时管理智能体交接 |
| [#67706](https://github.com/openai/codex/discussions/67706) | **Flyer Carousel：Codex 图形设计技能** | OmerFarukOruc | 通过 HTML/CSS + Chromium 使用 Codex 进行产品发布图形、宣传单和社交媒体轮播设计 |
| [#67705](https://github.com/openai/codex/discussions/67705) | **Codex 能诊断两个源文件导致的保存消失吗？** | PatrykDIA | Bug 报告者 → Codex 交接场景的 Reprocast MCP 测试 |
| [#67629](https://github.com/openai/codex/discussions/67629) | **FinShield 如何阻止隐藏指令发送抵押贷款文件** | GenTang | 演示文档处理工作流中的提示词注入防御 |

---

## 六、功能请求趋势

**跨会话和多智能体协调** 成为突出主题，请求支持独立会话之间的发现、通讯和活动协调（[#67642](https://github.com/openai/codex/issues/67642)）。

**本地执行和沙箱增强** 包括：
- Hook 作用域环境变量白名单，实现安全变量传递（[#44902](https://github.com/openai/codex/issues/44902)）
- 改进沙箱安全事件持久化（[PR #22866](https://github.com/openai/codex/pull/22866)）

**模型选择器和可用性改进**：
- 桌面版、CLI 和网页界面的模型可用性一致性
- 模型元数据传播到网页搜索和扩展工具（[PR #31911](https://github.com/openai/codex/pull/31911)）

**工作流和会话管理**：
- 支持指令继承和可复用策略的层级化项目（[#66171](https://github.com/openai/codex/discussions/66171)）
- 长时间跨智能体可靠性改进（目标漂移、决策循环、工作流复用）（[#67675](https://github.com/openai/codex/issues/67675)）

**开发者工具**：
- TUI 的 Vim 风格编辑动作（已在 [#67780](https://github.com/openai/codex/pull/67780) 中交付）
- 线程菜单中与存档并列的删除操作（[#25753](https://github.com/openai/codex/issues/25753)）

---

## 七、开发者痛点

| 类别 | 详情 |
|----------|---------|
| **Windows 可靠性** | 反复出现容量错误，重试延迟 300–360 秒（[#64618](https://github.com/openai/codex/issues/64618)、[#67455](https://github.com/openai/codex/issues/67455)）；可见控制台窗口闪烁（[#34266](https://github.com/openai/codex/issues/34266)）；模型选择器不一致（[#67357](https://github.com/openai/codex/issues/67357)、[#67886](https://github.com/openai/codex/issues/67886)） |
| **平台特定回归** | macOS VM 更新后消息屏蔽（[#51667](https://github.com/openai/codex/issues/51667)）；锁定计算机使用退出时机（[#37231](https://github.com/openai/codex/issues/37231)）；Linux 听写音频降级（[#60537](https://github.com/openai/codex/issues/60537)） |
| **语音会话不稳定** | macOS、Linux 和 Windows 上的系统睡眠处理差距；断开事件延迟导致的会话时长膨胀 |
| **模型可用性缺口** | 重新认证后 GPT-6.2 消失（[#62313](https://github.com/openai/codex/issues/62313)）；跨平台模型不一致（[#67886](https://github.com/openai/codex/issues/67886)） |
| **上下文和速率限制管理** | GPT-6.3 Astra 缓存 Token 消耗过高（[#67551](https://github.com/openai/codex/issues/67551)）；配额增加三倍仍快速耗尽 |
| **Composer 和预测失败** | 服务器采样率降至 0（[#57103](https://github.com/openai/codex/issues/57103)）；预测 UI 静默失效 |
| **安全检查误报** | Astra 6.3 在合法安全复现任务上持续失败（[#67402](https://github.com/openai/codex/issues/67402)）；影响授权工作的错误屏蔽 |

---

*本摘要根据 github.com/openai/codex 的 GitHub 数据生成——2026-12-14*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me translate it carefully, following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code, file paths, issue/PR numbers as-is
4. Use natural technical Chinese - not literal word-for-word
5. The register should be like a Chinese developer newsletter

Let me translate section by section:

---

# Gemini CLI Community Digest — 2026-12-14

→ # Gemini CLI 社区日报 — 2026-12-14

## Today's Highlights

→ ## 今日要闻

The latest nightly build (v0.75.0-nightly.20261214) ships a critical fix aligning shell comment and line-continuation parsing with bash word boundaries, addressing potential command injection edge cases. A newly reported memory crash issue (#30781) is drawing attention—headless runs exhaust JavaScript heap memory once the `chats/` directory grows beyond ~10,000 session files, as the session cleanup routine loads all files into memory simultaneously. Several PRs focused on ACP (Agent Communication Protocol) stability landed today, improving workspace settings persistence, approval mode restoration, and proper resource cleanup on connection closure.

→ 最新夜间构建版本 (v0.75.0-nightly.20261214) 带来了一个关键修复：将 shell 注释和行续接的解析与 bash 词边界对齐，从而解决潜在的命令注入边缘情况。新报告的内存崩溃问题 (#30781) 正在引发关注——当 `chats/` 目录积累到约 10,000 个会话文件时，后台运行会耗尽 JavaScript 堆内存，因为会话清理程序会同时将所有文件加载到内存中。今日有多个聚焦于 ACP（Agent Communication Protocol，智能体通信协议）稳定性的 PR 合并，改善了工作区配置持久化、审批模式恢复以及连接关闭时的资源清理。
 
---

## Releases

→ ## 版本发布

### v0.75.0-nightly.20261214.g1ae374fd5

**What's Changed:**
- **fix(core):** Aligned shell comment and line-continuation parsing with bash word boundaries ([#30748](https://github.com/google-gemini/gemini-cli/pull/30748)) — Resolves parsing inconsistencies that could cause unexpected behavior when processing shell scripts with inline comments or multi-line commands.

→ **变更内容：**
- **fix(core):** 将 shell 注释和行续接解析与 bash 词边界对齐 ([#30748](https://github.com/google-gemini/gemini-cli/pull/30748)) — 解决了处理含内联注释或多行命令的 shell 脚本时可能出现的解析不一致问题。

[Full Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261213.g2ecf9dce4...v0.75.0-nightly.20261214.g1ae374fd5)

→ [完整变更日志](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261213.g2ecf9dce4...v0.75.0-nightly.20261214.g1ae374fd5)

---

## Hot Issues

→ ## 热门 issue

### 1. [Subagent reports GOAL success despite hitting MAX_TURNS limit](https://github.com/google-gemini/gemini-cli/issues/22323) — P1
**Comments:** 14 | **Author:** matei-anghel

The `codebase_investigator` subagent incorrectly reports `status: "success"` and `Termination Reason: "GOAL"` even when it has exhausted its turn limit without completing analysis. This masks failures and can lead developers to trust incomplete results. Community reaction is strong—14 comments indicate this is a high-impact reliability issue affecting production workflows.

→ ### 1. [子智能体在达到 MAX_TURNS 限制时仍报告 GOAL 成功](https://github.com/google-gemini/gemini-cli/issues/22323) — P1
**评论数：** 14 | **作者：** matei-anghel

`codebase_investigator` 子智能体在耗尽轮次限制而未完成分析时，仍错误地报告 `status: "success"` 和 `Termination Reason: "GOAL"`。这掩盖了失败，可能导致开发者信任不完整的结果。社区反响强烈——14 条评论表明这是一个影响生产工作流的高可靠性问题。

### 2. [Generalist agent hangs indefinitely](https://github.com/google-gemini/gemini-cli/issues/21409) — P1
**Comments:** 8 | **Author:** turmanticant | **👍:** 8

When Gemini CLI defers to the generalist agent, the process hangs indefinitely—even simple operations like folder creation can stall for hours. Users have found a workaround by explicitly instructing the model not to use sub-agents. The high 👍 count (8) signals widespread pain with this blocker.

→ ### 2. [通才智能体无限挂起](https://github.com/google-gemini/gemini-cli/issues/21409) — P1
**评论数：** 8 | **作者：** turmanticant | **👍：** 8

当 Gemini CLI 委托给通才智能体时，进程会无限挂起——即使是简单的操作（如创建文件夹）也可能卡住数小时。用户发现了一个临时解决方案：明确指示模型不要使用子智能体。高 👍 数（8）表明这个阻塞问题影响范围广泛。

### 3. [Memory crash: "JavaScript heap out of memory" at startup](https://github.com/google-gemini/gemini-cli/issues/30781) — NEW (Dec 12)
**Comments:** 4 | **Author:** aviadshiber

Headless executions in long-running loops crash once the `chats/` directory accumulates ~10,000 session files. The root cause is session cleanup reading every file into memory at once rather than streaming. This is particularly critical for CI/CD pipelines and automated workflows.

→ ### 3. [内存崩溃：启动时 "JavaScript heap out of memory"](https://github.com/google-gemini/gemini-cli/issues/30781) — 新 (12月12日)
**评论数：** 4 | **作者：** aviadshiber

在长时间循环的后台执行中，当 `chats/` 目录积累到约 10,000 个会话文件时会崩溃。根本原因是会话清理程序一次性将所有文件读入内存而非流式处理。这对 CI/CD 管道和自动化工作流影响尤其严重。

### 4. [AST-aware file reads, search, and mapping investigation](https://github.com/google-gemini/gemini-cli/issues/22745) — P2
**Comments:** 7 | **Author:** gundermanc

An epic tracking whether AST-aware tooling could reduce turn counts, token waste, and misaligned file reads. If implemented, developers could get surgical code navigation with precise method boundaries in a single tool call—potentially a significant efficiency gain.

→ ### 4. [AST 感知文件读取、搜索和映射调研](https://github.com/google-gemini/gemini-cli/issues/22745) — P2
**评论数：** 7 | **作者：** gundermanc

一个 epic，追踪 AST 感知工具是否能减少轮次数量、降低 token 消耗并纠正错位的文件读取。若实现，开发者可以在单次工具调用中获得精确方法边界的精确代码导航——这可能带来显著的效率提升。

### 5. [Gemini does not use skills and sub-agents autonomously](https://github.com/google-gemini/gemini-cli/issues/21968) — P2
**Comments:** 7 | **Author:** rnett

Despite having custom skills (e.g., "gradle", "git") with clear descriptions, Gemini rarely invokes them without explicit user instruction. The community is asking for smarter on-the-fly skill activation based on detected context.

→ ### 5. [Gemini 不会自主使用 skills 和子智能体](https://github.com/google-gemini/gemini-cli/issues/21968) — P2
**评论数：** 7 | **作者：** rnett

尽管有自定义 skills（如 "gradle"、"git"）且配有清晰的描述，Gemini 很少在没有用户明确指示的情况下调用它们。社区呼吁实现更智能的按需技能激活机制，基于检测到的上下文自动触发。

### 6. [Zero-Dependency OS Sandboxing via model's bash affinity](https://github.com/google-gemini/gemini-cli/issues/19873) — P2
**Comments:** 9 | **Author:** abhipatel12

Proposes leveraging Gemini 3's native POSIX tool affinity for zero-dependency OS sandboxing with post-execution intent routing. This could enhance security without requiring external sandboxing libraries—ambitious but high-value for enterprise users.

→ ### 6. [通过模型的 bash 亲和性实现零依赖 OS 沙箱](https://github.com/google-gemini/gemini-cli/issues/19873) — P2
**评论数：** 9 | **作者：** abhipatel12

提议利用 Gemini 3 原生的 POSIX 工具亲和性实现零依赖的 OS 沙箱，并配备执行后意图路由。这可以在不依赖外部沙箱库的情况下增强安全性——虽然野心勃勃，但对企业用户价值很高。

### 7. [Browser Agent ignores settings.json overrides](https://github.com/google-gemini/gemini-cli/issues/22267) — P2
**Comments:** 5 | **Author:** hsm207

The Browser Agent completely ignores configuration overrides in `settings.json` (e.g., `maxTurns`). While `AgentRegistry` correctly merges settings during initialization, the Browser Agent does not consume them, limiting customization.

→ ### 7. [浏览器智能体忽略 settings.json 中的配置覆盖](https://github.com/google-gemini/gemini-cli/issues/22267) — P2
**评论数：** 5 | **作者：** hsm207

浏览器智能体完全忽略 `settings.json` 中的配置覆盖（如 `maxTurns`）。虽然 `AgentRegistry` 在初始化时正确合并了配置，但浏览器智能体并未消费这些配置，限制了定制能力。

### 8. [Browser Agent: automatic session takeover and lock recovery](https://github.com/google-gemini/gemini-cli/issues/22232) — P3
**Comments:** 7 | **Author:** hsm207

Currently, a locked browser profile causes the Browser Agent to fail fast. Users want automatic session takeover and lock recovery to improve resilience in persistent mode.

→ ### 8. [浏览器智能体：自动会话接管和锁恢复](https://github.com/google-gemini/gemini-cli/issues/22232) — P3
**评论数：** 7 | **作者：** hsm207

目前，浏览器配置文件被锁定时，浏览器智能体会快速失败。用户希望实现自动会话接管和锁恢复，以提高持久模式下的韧性。

### 9. [Agent creates tmp scripts in random directories](https://github.com/google-gemini/gemini-cli/issues/23571) — P2
**Comments:** 4 | **Author:** galdawave

When restricted to shell execution, the model generates edit scripts scattered across various directories, creating cleanup overhead before commits. The community wants centralized temp script management.

→ ### 9. [智能体在随机目录中创建临时脚本](https://github.com/google-gemini/gemini-cli/issues/23571) — P2
**评论数：** 4 | **作者：** galdawave

当被限制为 shell 执行时，模型生成的编辑脚本散落在各个目录中，在提交前造成了额外的清理负担。社区呼吁集中化的临时脚本管理。

### 10. [Agent should discourage destructive behavior](https://github.com/google-gemini/gemini-cli/issues/22672) — P2
**Comments:** 4 | **Author:** abhipatel12

The model sometimes uses risky commands like `git reset --force` when safer alternatives exist. Users request more conservative behavior, especially for database operations and complex git workflows.

→ ### 10. [智能体应劝阻破坏性行为](https://github.com/google-gemini/gemini-cli/issues/22672) — P2
**评论数：** 4 | **作者：** abhipatel12

模型有时会使用有风险的命令（如 `git reset --force`），而存在更安全的替代方案。用户请求更保守的行为，特别是在数据库操作和复杂的 git 工作流中。

---

## Key PR Progress

→ ## 重要 PR 进展

### 1. [fix(acp): load workspace settings when session is loaded](https://github.com/google-gemini/gemini-cli/pull/30817) — ACP Stability
Fixes an issue where workspace `.gemini/settings.json` was honored on `session/new` but silently dropped on `session/load` when the ACP client started outside the session's workspace.

→ ### 1. [fix(acp): 在加载会话时加载工作区配置](https://github.com/google-gemini/gemini-cli/pull/30817) — ACP 稳定性
修复了一个问题：在 `session/new` 时工作区 `.gemini/settings.json` 会被正确应用，但在 `session/load` 时，如果 ACP 客户端在工作区外部启动，配置会被静默丢弃。

### 2. [fix(core,cli): persist and restore ACP approvalMode across session/load](https://github.com/google-gemini/gemini-cli/pull/30819) — ACP Stability
Prevents sessions downgraded to `plan` mode from silently reverting to `yolo` after an adapter restart by persisting the active `approvalMode` in session metadata.

→ ### 2. [fix(core,cli): 在 session/load 前后持久化和恢复 ACP approvalMode](https://github.com/google-gemini/gemini-cli/pull/30819) — ACP 稳定性
通过在会话元数据中持久化活跃的 `approvalMode`，防止被降级为 `plan` 模式的会话在适配器重启后静默恢复到 `yolo`。

### 3. [fix(acp): dispose agent when stdio connection closes on EOF](https://github.com/google-gemini/gemini-cli/pull/30818) — ACP Stability
Resolves a hang issue where the `gemini --acp` process and stdio MCP server children hung indefinitely when the ACP stdio pipe closed without first sending `session/close`.

→ ### 3. [fix(acp): 在 stdio 连接 EOF 时销毁智能体](https://github.com/google-gemini/gemini-cli/pull/30818) — ACP 稳定性
解决了一个挂起问题：当 ACP stdio 管道在未先发送 `session/close` 的情况下关闭时，`gemini --acp` 进程和 stdio MCP 服务器子进程会无限挂起。

### 4. [fix(sdk): scan past filename prefix match in resumeSession](https://github.com/google-gemini/gemini-cli/pull/30813) — Session Management
Fixes "Session with ID … not found" errors when the session filename doesn't contain the first 8 characters of its ID due to an unrelated file sharing that prefix.

→ ### 4. [fix(sdk): 在 resumeSession 中跳过文件名前缀匹配](https://github.com/google-gemini/gemini-cli/pull/30813) — 会话管理
修复了当会话文件名因其他无关文件共享前缀而不包含其 ID 前 8 个字符时出现的"Session with ID … not found"错误。

### 5. [fix(core): suppress ENOENT warning for vanished subdirectories](https://github.com/google-gemini/gemini-cli/pull/30772) — Workspace Scanning
Prevents false warning logs when transient subdirectories (e.g., `.gemini/projects.json.lock`) disappear during workspace scans.

→ ### 5. [fix(core): 抑制已消失子目录的 ENOENT 警告](https://github.com/google-gemini/gemini-cli/pull/30772) — 工作区扫描
防止在工作区扫描期间瞬态子目录（如 `.gemini/projects.json.lock`）消失时产生误报的警告日志。

### 6. [fix(core): degrade gracefully when compression summarizer fails](https://github.com/google-gemini/gemini-cli/pull/30768) — Error Handling
Wraps `ChatCompressionService.compress()` auxiliary LLM calls in try/catch, preventing transient compression errors from aborting the user's entire turn.

→ ### 6. [fix(core): 压缩摘要器失败时优雅降级](https://github.com/google-gemini/gemini-cli/pull/30768) — 错误处理
将 `ChatCompressionService.compress()` 的辅助 LLM 调用包装在 try/catch 中，防止瞬态压缩错误中断用户的整个操作轮次。

### 7. [fix(core): cap total_max_matches and clarify context overflow message](https://github.com/google-gemini/gemini-cli/pull/29822) — P2 | Help Wanted
Addresses context window overflow from broad `SearchText` queries by capping matches at 100 (hard-enforced via streaming break) and adding clearer user messaging.

→ ### 7. [fix(core): 限制 total_max_matches 并明确上下文溢出消息](https://github.com/google-gemini/gemini-cli/pull/29822) — P2 | Help Wanted
通过将匹配数硬性限制在 100（通过流式中断强制执行）并添加更清晰的用户消息，解决了宽泛 `SearchText` 查询导致的上下文窗口溢出问题。

### 8. [fix(cli): report error status and exit code in stream-json for failed shell commands](https://github.com/google-gemini/gemini-cli/pull/30521) — CLI Reliability
In headless `--output-format stream-json` mode, non-zero exit codes are now properly reported instead of being silently swallowed.

→ ### 8. [fix(cli): 在 stream-json 中报告失败 shell 命令的错误状态和退出码](https://github.com/google-gemini/gemini-cli/pull/30521) — CLI 可靠性
在后台 `--output-format stream-json` 模式下，非零退出码现在会被正确报告，而非被静默吞没。

### 9. [fix(cli): classify project-local installs from subdirectories correctly](https://github.com/google-gemini/gemini-cli/pull/30528) — Installation Detection
Fixes misclassification of project-local Gemini CLI installations as global npm installations when launched from subdirectories or monorepo workspace packages.

→ ### 9. [fix(cli): 正确分类子目录中的项目本地安装](https://github.com/google-gemini/gemini-cli/pull/30528) — 安装检测
修复了当从子目录或 monorepo workspace 包启动时，将项目本地的 Gemini CLI 安装错误分类为全局 npm 安装的问题。

### 10. [fix(build): allow remote tarballs for npm ci on npm 12](https://github.com/google-gemini/gemini-cli/pull/30526) — Build/Dev Experience
Sets `allow-remote=root` in `.npmrc` to resolve `EALLOWREMOTE` errors on npm 12, which defaults to blocking remote tarballs.

→ ### 10. [fix(build): 在 npm 12 上允许 npm ci 使用远程 tarball](https://github.com/google-gemini/gemini-cli/pull/30526) — 构建/开发体验
在 `.npmrc` 中设置 `allow-remote=root` 以解决 npm 12 上的 `EALLOWREMOTE` 错误，因为 npm 12 默认阻止远程 tarball。

---

## Feature Request Trends

→ ## 功能需求趋势

Analysis of recent issues and PRs reveals several dominant feature directions:

→ 对近期 issue 和 PR 的分析揭示了几个主要的功能方向：

| Theme | Frequency | Representative Issues |
|-------|-----------|----------------------|
| **Subagent Intelligence** | High | #21968 (autonomous skill activation), #22323 (MAX_TURNS recovery), #22601 (subagent eval strategy) |
| **Memory & Performance Optimization** | High | #30781 (heap exhaustion), #29822 (context overflow), #19561 (tactful extraction for token frugality) |
| **Browser Agent Reliability** | Medium | #22232 (session takeover), #22267 (settings ignored), #21983 (Wayland failure) |
| **Sandboxing & Safety** | Medium | #19873 (OS sandboxing), #22672 (destructive behavior prevention) |
| **AST-Aware Tooling** | Medium | #22745, #22746 (AST-aware reads, search, mapping) |
| **Session/Persistence Management** | Medium | #18836 (persistent task tracking), #22598 (subagent trajectory visibility) |

→ | 主题 | 频率 | 代表性 issue |
|-------|-----------|----------------------|
| **子智能体智能化** | 高 | #21968 (自主技能激活), #22323 (MAX_TURNS 恢复), #22601 (子智能体评估策略) |
| **内存与性能优化** | 高 | #30781 (堆内存耗尽), #29822 (上下文溢出), #19561 (优雅提取以节省 token) |
| **浏览器智能体可靠性** | 中 | #22232 (会话接管), #22267 (配置被忽略), #21983 (Wayland 失败) |
| **沙箱与安全** | 中 | #19873 (OS 沙箱), #22672 (破坏性行为预防) |
| **AST 感知工具** | 中 | #22745, #22746 (AST 感知读取、搜索、映射) |
| **会话/持久化管理** | 中 | #18836 (持久化任务跟踪), #22598 (子智能体轨迹可见性) |

---

## Developer Pain Points

→ ## 开发者痛点

1. **Memory crashes in long-running headless loops** — The session cleanup mechanism loads all session files into memory, causing OOM crashes after ~10,000 headless runs. This directly impacts CI/CD reliability.

→ 1. **长时间后台循环中的内存崩溃** — 会话清理机制将所有会话文件加载到内存中，导致约 10,000 次后台运行后 OOM 崩溃。这直接影响 CI/CD 的可靠性。

2. **Agent hangs in generalist mode** — The generalist agent indefinitely hangs on simple operations, forcing developers to explicitly disable sub-agents—a significant productivity blocker.

→ 2. **通才模式下的智能体挂起** — 通才智能体在简单操作上无限挂起，迫使开发者明确禁用子智能体——这是一个严重的生产力障碍。

3. **Silent failures in subagent execution** — Subagents report GOAL success even after hitting turn limits, masking incomplete work and eroding trust in automated results.

→ 3. **子智能体执行中的静默失败** — 子智能体在达到轮次限制后仍报告 GOAL 成功，掩盖了不完整的工作，侵蚀了对自动化结果的信任。

4. **Settings override inconsistency** — Browser Agent and other components inconsistently honor `settings.json` overrides, forcing workarounds and reducing configurability.

→ 4. **配置覆盖不一致** — 浏览器智能体和其他组件对 `settings.json` 配置覆盖的支持不一致，迫使开发者采用变通方案，降低了可配置性。

5. **Context overflow from broad searches** — Large `grep`/`ripgrep` queries can exceed context windows; the current 100-match cap helps but lacks clear user feedback.

→ 5. **宽泛搜索导致的上下文溢出** — 大规模 `grep`/`ripgrep` 查询可能超出上下文窗口；当

前 100 条匹配的上限有所帮助，但缺乏对用户的清晰反馈。

6. **Scattered temp scripts** — When restricted to shell execution, the model creates temporary scripts in unpredictable locations, complicating cleanup before commits.

→ 6. **临时脚本散落各处** — 当被限制为 shell 执行时，模型在不可预测的位置创建临时脚本，在提交前增加了清理复杂度。

7. **CI/build failures on newer npm versions** — npm 12's stricter remote tarball policy breaks `npm ci` without configuration changes.

→ 7. **新版 npm 上的 CI/构建失败** — npm 12 更严格的远程 tarball 策略会在不修改配置的情况下破坏 `npm ci`。

---

*Data sourced from [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — 2026-12-14*

→ *数据来源：[github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — 2026-12-14*

---
</think>


# Gemini CLI 社区日报 — 2026-12-14

## 今日要闻

最新夜间构建版本 (v0.75.0-nightly.20261214) 带来了一个关键修复：将 shell 注释和行续接的解析与 bash 词边界对齐，从而解决潜在的命令注入边缘情况。新报告的内存崩溃问题 (#30781) 正在引发关注——当 `chats/` 目录积累到约 10,000 个会话文件时，后台运行会耗尽 JavaScript 堆内存，因为会话清理程序会同时将所有文件加载到内存中。今日有多个聚焦于 ACP（Agent Communication Protocol，智能体通信协议）稳定性的 PR 合并，改善了工作区配置持久化、审批模式恢复以及连接关闭时的资源清理。

---

## 版本发布

### v0.75.0-nightly.20261214.g1ae374fd5
**变更内容：**
- **fix(core):** 将 shell 注释和行续接解析与 bash 词边界对齐 ([#30748](https://github.com/google-gemini/gemini-cli/pull/30748)) — 解决了处理含内联注释或多行命令的 shell 脚本时可能出现的解析不一致问题。

[完整变更日志](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261213.g2ecf9dce4...v0.75.0-nightly.20261214.g1ae374fd5)

---

## 热门 issue

### 1. [子智能体在达到 MAX_TURNS 限制时仍报告 GOAL 成功](https://github.com/google-gemini/gemini-cli/issues/22323) — P1
**评论数：** 14 | **作者：** matei-anghel

`codebase_investigator` 子智能体在耗尽轮次限制而未完成分析时，仍错误地报告 `status: "success"` 和 `Termination Reason: "GOAL"`。这掩盖了失败，可能导致开发者信任不完整的结果。社区反响强烈——14 条评论表明这是一个影响生产工作流的高可靠性问题。

### 2. [通才智能体无限挂起](https://github.com/google-gemini/gemini-cli/issues/21409) — P1
**评论数：** 8 | **作者：** turmanticant | **👍：** 8

当 Gemini CLI 委托给通才智能体时，进程会无限挂起——即使是简单的操作（如创建文件夹）也可能卡住数小时。用户发现了一个临时解决方案：明确指示模型不要使用子智能体。高 👍 数（8）表明这个阻塞问题影响范围广泛。

### 3. [内存崩溃：启动时 "JavaScript heap out of memory"](https://github.com/google-gemini/gemini-cli/issues/30781) — 新 (12月12日)
**评论数：** 4 | **作者：** aviadshiber

在长时间循环的后台执行中，当 `chats/` 目录积累到约 10,000 个会话文件时会崩溃。根本原因是会话清理程序一次性将所有文件读入内存而非流式处理。这对 CI/CD 管道和自动化工作流影响尤其严重。

### 4. [AST 感知文件读取、搜索和映射调研](https://github.com/google-gemini/gemini-cli/issues/22745) — P2
**评论数：** 7 | **作者：** gundermanc

一个 epic，追踪 AST 感知工具是否能减少轮次数量、降低 token 消耗并纠正错位的文件读取。若实现，开发者可以在单次工具调用中获得精确方法边界的精确代码导航——这可能带来显著的效率提升。

### 5. [Gemini 不会自主使用 skills 和子智能体](https://github.com/google-gemini/gemini-cli/issues/21968) — P2
**评论数：** 7 | **作者：** rnett

尽管有自定义 skills（如 "gradle"、"git"）且配有清晰的描述，Gemini 很少在没有用户明确指示的情况下调用它们。社区呼吁实现更智能的按需技能激活机制，基于检测到的上下文自动触发。

### 6. [通过模型的 bash 亲和性实现零依赖 OS 沙箱](https://github.com/google-gemini/gemini-cli/issues/19873) — P2
**评论数：** 9 | **作者：** abhipatel12

提议利用 Gemini 3 原生的 POSIX 工具亲和性实现零依赖的 OS 沙箱，并配备执行后意图路由。这可以在不依赖外部沙箱库的情况下增强安全性——虽然野心勃勃，但对企业用户价值很高。

### 7. [浏览器智能体忽略 settings.json 中的配置覆盖](https://github.com/google-gemini/gemini-cli/issues/22267) — P2
**评论数：** 5 | **作者：** hsm207

浏览器智能体完全忽略 `settings.json` 中的配置覆盖（如 `maxTurns`）。虽然 `AgentRegistry` 在初始化时正确合并了配置，但浏览器智能体并未消费这些配置，限制了定制能力。

### 8. [浏览器智能体：自动会话接管和锁恢复](https://github.com/google-gemini/gemini-cli/issues/22232) — P3
**评论数：** 7 | **作者：** hsm207

目前，浏览器配置文件被锁定时，浏览器智能体会快速失败。用户希望实现自动会话接管和锁恢复，以提高持久模式下的韧性。

### 9. [智能体在随机目录中创建临时脚本](https://github.com/google-gemini/gemini-cli/issues/23571) — P2
**评论数：** 4 | **作者：** galdawave

当被限制为 shell 执行时，模型生成的编辑脚本散落在各个目录中，在提交前造成了额外的清理负担。社区呼吁集中化的临时脚本管理。

### 10. [智能体应劝阻破坏性行为](https://github.com/google-gemini/gemini-cli/issues/22672) — P2
**评论数：** 4 | **作者：** abhipatel12

模型有时会使用有风险的命令（如 `git reset --force`），而存在更安全的替代方案。用户请求更保守的行为，特别是在数据库操作和复杂的 git 工作流中。

---

## 重要 PR 进展

### 1. [fix(acp): 在加载会话时加载工作区配置](https://github.com/google-gemini/gemini-cli/pull/30817) — ACP 稳定性
修复了一个问题：在 `session/new` 时工作区 `.gemini/settings.json` 会被正确应用，但在 `session/load` 时，如果 ACP 客户端在工作区外部启动，配置会被静默丢弃。

### 2. [fix(core,cli): 在 session/load 前后持久化和恢复 ACP approvalMode](https://github.com/google-gemini/gemini-cli/pull/30819) — ACP 稳定性
通过在会话元数据中持久化活跃的 `approvalMode`，防止被降级为 `plan` 模式的会话在适配器重启后静默恢复到 `yolo`。

### 3. [fix(acp): 在 stdio 连接 EOF 时销毁智能体](https://github.com/google-gemini/gemini-cli/pull/30818) — ACP 稳定性
解决了一个挂起问题：当 ACP stdio 管道在未先发送 `session/close` 的情况下关闭时，`gemini --acp` 进程和 stdio MCP 服务器子进程会无限挂起。

### 4. [fix(sdk): 在 resumeSession 中跳过文件名前缀匹配](https://github.com/google-gemini/gemini-cli/pull/30813) — 会话管理
修复了当会话文件名因其他无关文件共享前缀而不包含其 ID 前 8 个字符时出现的"Session with ID … not found"错误。

### 5. [fix(core): 抑制已消失子目录的 ENOENT 警告](https://github.com/google-gemini/gemini-cli/pull/30772) — 工作区扫描
防止在工作区扫描期间瞬态子目录（如 `.gemini/projects.json.lock`）消失时产生误报的警告日志。

### 6. [fix(core): 压缩摘要器失败时优雅降级](https://github.com/google-gemini/gemini-cli/pull/30768) — 错误处理
将 `ChatCompressionService.compress()` 的辅助 LLM 调用包装在 try/catch 中，防止瞬态压缩错误中断用户的整个操作轮次。

### 7. [fix(core): 限制 total_max_matches 并明确上下文溢出消息](https://github.com/google-gemini/gemini-cli/pull/29822) — P2 | Help Wanted
通过将匹配数硬性限制在 100（通过流式中断强制执行）并添加更清晰的用户消息，解决了宽泛 `SearchText` 查询导致的上下文窗口溢出问题。

### 8. [fix(cli): 在 stream-json 中报告失败 shell 命令的错误状态和退出码](https://github.com/google-gemini/gemini-cli/pull/30521) — CLI 可靠性
在后台 `--output-format stream-json` 模式下，非零退出码现在会被正确报告，而非被静默吞没。

### 9. [fix(cli): 正确分类子目录中的项目本地安装](https://github.com/google-gemini/gemini-cli/pull/30528) — 安装检测
修复了当从子目录或 monorepo workspace 包启动时，将项目本地的 Gemini CLI 安装错误分类为全局 npm 安装的问题。

### 10. [fix(build): 在 npm 12 上允许 npm ci 使用远程 tarball](https://github.com/google-gemini/gemini-cli/pull/30526) — 构建/开发体验
在 `.npmrc` 中设置 `allow-remote=root` 以解决 npm 12 上的 `EALLOWREMOTE` 错误，因为 npm 12 默认阻止远程 tarball。

---

## 功能需求趋势

对近期 issue 和 PR 的分析揭示了几个主要的功能方向：

| 主题 | 频率 | 代表性 issue |
|-------|-----------|----------------------|
| **子智能体智能化** | 高 | #21968 (自主技能激活), #22323 (MAX_TURNS 恢复), #22601 (子智能体评估策略) |
| **内存与性能优化** | 高 | #30781 (堆内存耗尽), #29822 (上下文溢出), #19561 (优雅提取以节省 token) |
| **浏览器智能体可靠性** | 中 | #22232 (会话接管), #22267 (配置被忽略), #21983 (Wayland 失败) |
| **沙箱与安全** | 中 | #19873 (OS 沙箱), #22672 (破坏性行为预防) |
| **AST 感知工具** | 中 | #22745, #22746 (AST 感知读取、搜索、映射) |
| **会话/持久化管理** | 中 | #18836 (持久化任务跟踪), #22598 (子智能体轨迹可见性) |

---

## 开发者痛点

1. **长时间后台循环中的内存崩溃** — 会话清理机制将所有会话文件加载到内存中，导致约 10,000 次后台运行后 OOM 崩溃。这直接影响 CI/CD 的可靠性。

2. **通才模式下的智能体挂起** — 通才智能体在简单操作上无限挂起，迫使开发者明确禁用子智能体——这是一个严重的生产力障碍。

3. **子智能体执行中的静默失败** — 子智能体在达到轮次限制后仍报告 GOAL 成功，掩盖了不完整的工作，侵蚀了对自动化结果的信任。

4. **配置覆盖不一致** — 浏览器智能体和其他组件对 `settings.json` 配置覆盖的支持不一致，迫使开发者采用变通方案，降低了可配置性。

5. **宽泛搜索导致的上下文溢出** — 大规模 `grep`/`ripgrep` 查询可能超出上下文窗口；当前 100 条匹配的上限有所帮助，但缺乏对用户的清晰反馈。

6. **临时脚本散落各处** — 当被限制为 shell 执行时，模型在不可预测的位置创建临时脚本，在提交前增加了清理复杂度。

7. **新版 npm 上的 CI/构建失败** — npm 12 更严格的远程 tarball 策略会在不修改配置的情况下破坏 `npm ci`。

---

*数据来源：[github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — 2026-12-14*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully, maintaining the structure and using appropriate Chinese technical terminology.
</think>


# GitHub Copilot CLI 社区动态

**日期：** 2026-12-14
**仓库：** github.com/github/copilot-cli

---

## 今日要点

Copilot CLI 团队发布了 **v1.0.126-4**，带来了 Browser Use 0.4.0，包含更快的脚本执行、更可靠的导航以及保留的浏览器授权。同时，针对无头服务器环境修复了一个关键的 OAuth 会话复用问题。与此同时，社区在过去 24 小时内报告了 16 个 issue，Windows 沙箱故障和 MCP 注册表问题成为新的痛点。

---

## 版本更新

### v1.0.126-4（最新版）
- **改进：** 更新 Browser Use 至 0.4.0，包含更快的脚本执行、更可靠的导航以及跨更新保留的浏览器授权
- **修复：** 无头服务器模式下的 Copilot CLI 现在可以正确地在共享 `COPILOT_HOME` 的进程间复用 MCP OAuth 登录

**发布链接：** [v1.0.126-4](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4)

---

## 热门 Issue

### 1. 会话卡死：Task 子代理提示词配额错误
**Issue [#5219](https://github.com/github/copilot-cli/issues/5219)** | 状态: CLOSED | 评论: 5

长时间运行的交互式会话在主代理将任务委托给 `task` 子代理时失败，抛出提示词配额错误，尽管主上下文未超过其限制。这似乎与使用特定 `model` id 的 `task` 调用回退到 128k 默认配额并超出预算有关。

**重要性：** 破坏了多代理工作流——这是高级用户的核心使用场景。

---

### 2. Linux 上升级后 Copilot 二进制文件语法错误
**Issue [#997](https://github.com/github/copilot-cli/issues/997)** | 状态: OPEN | 评论: 7

升级后，Copilot 在 Linux 上完全无法运行，出现：mise/node 下二进制文件路径中的 `Syntax error: ")" unexpected`。

**重要性：** 阻塞了 mise 用户在 Node 22.21.1 上的整个工作流。

---

### 3. 自 v1.0.81 起 MCP 与 chroma-mcp 兼容性问题
**Issue [#4647](https://github.com/github/copilot-cli/issues/4647)** | 状态: OPEN | 评论: 5

v1.0.80 → v1.0.81 更新破坏了与 chroma-core/chroma-mcp 服务器的兼容性，影响向量数据库集成。

**重要性：** 生态系统破损影响了依赖 MCP 检索增强生成管道的用户。

---

### 4. GitHub Mobile 和 github.com 上的远程控制失败
**Issue [#5468](https://github.com/github/copilot-cli/issues/5468)** | 状态: OPEN | 评论: 4 | 👍: 2

AHP 会话远程控制在 GitHub Mobile（Android）和 github.com 上均失败，出现中继连接错误：`"sealed value must bind this connection's challenge"`。

**重要性:** 严重限制了移动设备对 Copilot CLI 会话的访问。

---

### 5. MCP 注册表请求缺少 User-Agent（企业版）
**Issue [#5568](https://github.com/github/copilot-cli/issues/5568)** | 状态: OPEN | 评论: 2 | 👍: 2

MCP 注册表验证请求缺少 User-Agent 头，导致企业环境中 AWS WAF 拦截。在 CLI 1.0.115 中复现。

**重要性:** 阻塞了使用标准 AWS 安全规则集的企业部署。

---

### 6. /compact 使提示词缓存失效
**Issue [#5317](https://github.com/github/copilot-cli/issues/5317)** | 状态: CLOSED | 评论: 1

压缩后，系统提示词中的检查点列表发生变化，迫使其在下次调用时完全重写提示词缓存。

**重要性:** 性能回退影响令牌效率和延迟。

---

### 7. BYOK -p 运行且无 GitHub 登录时未写入 OTel 文件
**Issue [#5583](https://github.com/github/copilot-cli/issues/5583)** | 状态: CLOSED | 评论: 1 | 👍: 1

1.0.115 中的回退：使用无 GitHub 登录的 BYOK 提供商运行无法静默写入 OTel 文件。

**重要性:** 破坏了 BYOK 用户的可观测性和调试能力。

---

### 8. macOS 上无法选择"是"批准
**Issue [#5723](https://github.com/github/copilot-cli/issues/5723)** | 状态: OPEN | 评论: 1

macOS（v1.0.122）上的权限提示拒绝所有批准输入——点击"是"、方向键或数字快捷键均失败。

**重要性:** 用户无法批准命令，阻塞了工作流。

---

### 9. 第二个 CLI 进程无法启动主机或列出会话
**Issue [#5758](https://github.com/github/copilot-cli/issues/5758)** | 状态: OPEN | 评论: 0

在 Windows 上，当第一个进程拥有发布目录时，第二个 Copilot CLI 进程无法启动远程托管或列出 AHP 会话。

**重要性:** 阻止了多实例调试和编排场景。

---

### 10. Windows 沙箱：CreateProcessSecurityEnvironment 失败
**Issue [#5755](https://github.com/github/copilot-cli/issues/5755)** | 状态: OPEN | 评论: 0

每个沙箱化 shell 命令在 Windows 11 26H2（build 26300.10248+）上失败，报错 `CreateProcessSecurityEnvironment failed (HRESULT = 0x80070005)`。

**重要性:** 在最新 Windows 版本上沙箱安全完全失效。

---

## 关键 PR 进展

过去 24 小时内没有 Pull Request 更新。

---

## 功能需求趋势

基于 issue 分析，社区提出了以下需求：

1. **增强通知** — 代理应通过桌面应用发送自定义、面向用户的通知，而不仅仅是会话级别的事件（#5715）

2. **多实例支持** — 允许多个 CLI 进程并发运行而不产生目录冲突（#5758）

3. **企业 OIDC 集成** — 更好地支持通过 OIDC 使用 GitHub Enterprise Managed Users（#5759）

4. **仓库限制覆盖** — 仓库级钩子和 URL 限制在 `-p` 和 ACP 模式下被忽略（#5756）

5. **平台弹性** — 改进对平台特定变更的处理（Windows 构建版本、Linux 环境）

---

## 开发者痛点

| 类别 | 频率 | 描述 |
|----------|-----------|-------------|
| **平台兼容性** | 高 | Windows 沙箱故障、Linux 二进制错误、平台特定回退 |
| **MCP 生态系统** | 高 | 注册表认证问题、第三方集成破损（chroma-mcp、Datadog）、企业 WAF 缺少 User-Agent 头 |
| **会话管理** | 中 | 远程/AHP 故障、多实例冲突、会话发布错误 |
| **可观测性** | 中 | OTel 文件生成失败、BYOK 遥测缺失 |
| **权限 UX** | 中 | "是"批准不可选、沙箱安全故障阻塞命令 |

---

*生成日期：2026-12-14 | 数据来源：github.com/github/copilot-cli*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it following the rules specified:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate the content now.
</think>


# OpenCode 社区周报 — 2026年12月14日

## 今日要闻

OpenCode 社区在本周收官阶段交出了一份亮眼的成绩单：多 项 Desktop 性能优化上线，重点针对标签页管理和滚动渲染进行了深度改进。核心模块维护同样成果斐然：7 个 PR 合并，解决了 Unicode 规范化、会话迁移、TUI 状态隔离等长期困扰的 bug。Issue 方面，支付扣款异常和 XML/DSML 工具调用输出格式错误持续牵动社区神经，其中支付问题评论数已突破 50 条，用户反映服务中断时间较长。

---

## 版本发布

**过去 24 小时内无新版本发布。**

---

## 热门 Issue

### 1. [订阅满 3 个月后突然扣款失败，但银行卡和银行端均无异常](https://github.com/anomalyco/opencode/issues/45278)
**严重程度：** 客服工单 | **评论数：** 53 | **👍：** 36
多位订阅用户反映，在连续正常扣费数月后突然出现支付失败，而银行和支付方式均确认正常。该 issue 获得了大量社区共鸣，引发了对后端支付处理流程是否存在回归性问题的担忧。53 条评论的数量，使其成为本周期内互动热度最高的 issue。

### 2. [OpenCode Go 模型输出的 XML/DSML 工具调用格式错误](https://github.com/anomalyco/opencode/issues/50206)
**严重程度：** 高 | **评论数：** 22 | **👍：** 2
OpenCode 托管模型在工具调用时输出的 XML/DSML 类内容格式不合规，无法生成有效的工具调用载荷，导致工具执行失败。这直接影响了自动化工作流的可靠性，是影响生产环境的核心推理质量问题。

### 3. [TUI：本地服务器和远程服务器的已保存标签页发生混淆](https://github.com/anomalyco/opencode/issues/47998)
**严重程度：** Bug | **评论数：** 11 | **👍：** 6
连接远程服务器时，本地服务器的会话标签页被错误地恢复到了当前会话中，反之亦然。相关修复（[#70890](https://github.com/anomalyco/opencode/pull/70890)）已合并，现已按服务器上下文隔离标签页状态。

### 4. [Desktop：引用长段落时评论框出现严重卡顿甚至假死](https://github.com/anomalyco/opencode/issues/66562)
**严重程度：** Bug | **评论数：** 9 | **👍：** 0
Windows 桌面客户端在包含长引用段落（605 字符以上）的评论框中输入时出现无响应。性能随引用长度线性下降，疑似渲染层或 diff 算法存在效率问题。

### 5. [Zen 模型禁用开关在网关层未生效](https://github.com/anomalyco/opencode/issues/41697)
**严重程度：** 功能/Bug | **评论数：** 6 | **👍：** 1
OpenCode Go（Zen）订阅用户在设置中禁用了 Zen 模型后，Codex 桌面端仍然自动将请求路由至 `gpt-5.6-luna`，导致用户意外被按 Go 订阅计费。网关层未正确执行用户偏好设置。

### 6. [会话压缩功能的撤销/恢复机制及更细粒度撤销](https://github.com/anomalyco/opencode/issues/54294)
**严重程度：** 功能 | **评论数：** 5 | **👍：** 2
会话压缩操作会将详细的调试状态（约 244K tokens）不可逆地压缩为模糊的文本描述（约 2K tokens）。用户迫切请求为压缩操作提供撤销功能，因为这是一种潜在的单向数据丢失风险。

### 7. [项目级 Experimental 配置块会屏蔽所有全局 Experimental 选项](https://github.com/anomalyco/opencode/issues/60410)
**严重程度：** Bug | **评论数：** 3 | **👍：** 1
在项目配置中设置任何 experimental 选项后，该项目下所有全局 experimental 设置都会被静默禁用。`Config.latest()` 的合并逻辑未进行字段级合并，导致功能开关行为不符合预期。

### 8. [GLM "0 天 / 不用于训练" 隐私声明缺乏可验证机制](https://github.com/anomalyco/opencode/issues/50357)
**严重程度：** 文档/信任 | **评论数：** 3 | **👍：** 0
OpenCode Go 隐私表中声称 GLM 模型不使用用户数据进行训练，保留期为 0 天，但上游供应商 Zhipu AI 的 API 服务条款明确表示用户数据可用于模型改进。社区成员呼吁官方澄清或提供可验证的技术机制。

### 9. [V2 文档过时、信息缺失、导航体验不如 V1](https://github.com/anomalyco/opencode/issues/50683)
**严重程度：** 文档 | **评论数：** 3 | **👍：** 1
opencode.ai/v2/docs 上的 v2 文档在内容完整性和导航便利性上均大幅落后于 v1 文档。用户反映关键信息存在空白，现有内容也难以定位，与旧版文档体验差距明显。

### 10. [nix-eval 从不执行构建，导致破损的 Nix 产物可绕过检测合并入主线](https://github.com/anomalyco/opencode/issues/52863)
**严重程度：** CI/CD | **评论数：** 3 | **👍：** 0
`nix-eval` 工作流仅对派生路径进行求值而从不构建，导致破损的 Nix 包可以在不被检测的情况下合并入 v2 分支。这是一个 CI 质量缺口，可能将构建错误引入发布分支。

---

## 重点 PR 进展

### 1. [perf(desktop)：缓存 Tab::uid 并收窄 TabStrip 记忆化哈希范围](https://github.com/anomalyco/opencode/pull/70905) — *OPEN*
消除标签页数量众多时每次提交重复计算的标签页条带分配和元数据哈希。对于开启 100+ 标签页的用户，未变更的提交将显著加快。

### 2. [perf(desktop)：在滑动切换时保持侧边区域热状态](https://github.com/anomalyco/opencode/pull/70902) — *OPEN*
将虚拟化 Markdown 预览中的每行 `Live<f32;4>` 互斥锁绑定移除，防止水平面板滑动时每帧写入数十个 `Arc<Mutex>` 矩形数据。目标是改善桌面端滚动性能。

### 3. [fix(desktop)：处理仅含 CR 的换行符及 CSV 预览中引用空行](https://github.com/anomalyco/opencode/pull/70906) — *OPEN*
修复 CSV/TSV 预览解析器的两个 bug：裸 `\r` 被错误跳过，以及引用字段中的空行导致解析失败。关闭 #66510 和 #65435。

### 4. [fix(plugin)：在 Promise 方法中返回公开的缺失会话错误](https://github.com/anomalyco/opencode/pull/70874) — *CLOSED* ✓
使用 Promise 风格方法的插件无法通过 `isSessionNotFoundError` 检测缺失会话，因为返回的是内部 `Session.NotFoundError` 而非公开的 `SessionNotFoundError`。关闭 #61235。

### 5. [fix(core)：在 Patch 上下文中匹配规范等价的 Unicode](https://github.com/anomalyco/opencode/pull/70876) — *CLOSED* ✓
Patch 操作在文件和 patch 中的重音编码不同时（ NFC vs NFD），无法匹配到 `café` 等词汇。现已改为在比较前规范化到同一形式。关闭 #62247。

### 6. [fix(core)：保持 Web 搜索描述跨年份稳定](https://github.com/anomalyco/opencode/pull/70877) — *CLOSED* ✓
Web 搜索工具描述在模块加载时捕获了当前年份，导致每次跨年时提示词缓存条目失效。现已改为使用动态年份占位符。关闭 #62548。

### 7. [fix(core)：在本地写入前恢复会话序列号](https://github.com/anomalyco/opencode/pull/70879) — *CLOSED* ✓
缺失或回绕的会话计数器导致新消息重用已被占用的序列号，触发 `UNIQUE constraint failed` 错误。关闭 #62523。

### 8. [feat：将提示词历史记录限定在实验分支后的会话范围内](https://github.com/anomalyco/opencode/pull/67531) — *OPEN*
此前方向键上/下在编辑器中遍历的是跨所有会话共享的全局提示词历史。本 PR 将历史记录按当前会话隔离，防止跨会话提示词泄露。关闭 #52154。

### 9. [fix(tui)：按服务器隔离标签页和终端选择区状态](https://github.com/anomalyco/opencode/pull/70890) — *CLOSED* ✓
远程服务器连接会错误恢复前一个服务器的标签页，并可能修改本地布局。现已将标签页和终端选择状态按服务器上下文隔离。关闭 #47998。

### 10. [fix(core)：在升级过程中保留 V1 API 会话历史](https://github.com/anomalyco/opencode/pull/70892) — *CLOSED* ✓
通过 v1.19 的 `/api/session` 端点创建的会话，在 v1→v2 迁移过程中丢失了全部消息。导入器现已正确处理仅写入 `session_message` 的历史记录。关闭 #58543。

---

## 功能需求趋势

通过对 open issue 和已合并 PR 的分析，以下几个方向呈现明显的聚簇态势：

| 类别 | 趋势 | 佐证 |
|----------|-------|----------|
| **插件架构** | 多 GUI 插件打包、会话面板 API、重试钩子 | [#70889](https://github.com/anomalyco/opencode/issues/70889)、[#68457](https://github.com/anomalyco/opencode/issues/68457)、多个面板相关 bug |
| **桌面端性能** | 标签页哈希优化、区域热状态保持、滚动渲染 | [#70905](https://github.com/anomalyco/opencode/pull/70905)、[#70902](https://github.com/anomalyco/opencode/pull/70902) |
| **撤销/恢复** | 压缩撤销、更细粒度的会话历史恢复 | [#54294](https://github.com/anomalyco/opencode/issues/54294)、会话迁移修复 |
| **模型接入** | 新增 Go 档位模型（GPT-6.3 Astra、Claude Fable 5.2）、Zen 开关强制生效 | [#70376](https://github.com/anomalyco/opencode/issues/70376)、[#41697](https://github.com/anomalyco/opencode/issues/41697) |
| **配置/层级** | 项目级 experimental 选项应为合并而非覆盖全局选项 | [#60410](https://github.com/anomalyco/opencode/issues/60410) |
| **可观测性** | 插件中断日志、类型化错误字符串化 | [#65220](https://github.com/anomalyco/opencode/issues/65220) |

---

## 开发者痛点汇总

1. **支付扣款异常** — 订阅用户在连续正常扣费数月后遭遇不明原因的扣款失败，issue 讨论中尚无明确的解决路径。

2. **XML/DSML 输出格式错误** — 模型推理产生不合规的工具调用载荷，破坏自动化工具执行流程。这暴露了 OpenCode Go 服务在可靠性方面的差距。

3. **会话迁移脆弱性** — v1→v2 迁移已产生多个边界情况：消息丢失（[#58543](https://github.com/anomalyco/opencode/issues/58543)）、根会话缺失（[#51144](https://github.com/anomalyco/opencode/issues/51144)）、序列号冲突（[#62523](https://github.com/anomalyco/opencode/issues/62523)）。

4. **文档更新滞后** — V2 文档在社区感知中显著落后于 V1，为新用户造成困扰，也使现有功能难以被发现和学习。

5. **桌面端响应迟滞** — Windows 端引用长段落时出现 UI 假死；Markdown 预览滚动性能在最近优化之前持续不佳。

6. **配置合并语义** — 项目级配置选项会覆盖而非合并全局设置，导致 experimental 开关等场景下出现非预期行为。

7. **隐私声明可验证性** — 社区成员对 Go 订阅文档中第三方模型隐私承诺的可验证性提出质疑。

---

*本周报数据源为 anomalyco/opencode GitHub 仓库，时间范围 2026年12月14日。所有 issue 和 PR 链接均指向 anomalyco/opencode 仓库。*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while preserving the exact structure and formatting. I need to translate naturally but technically, keeping all code, URLs, issue numbers, and identifiers in their original form.

Let me go through the document and translate it carefully:

**Title:** Pi Community Digest — 2026-12-14

**Today's Highlights:** 今日要闻

Let me translate the rest section by section...

I need to maintain:
- Headings hierarchy
- Bold text
- Links (keep URLs as-is, translate link text naturally)
- Code blocks and inline code
- Tables (including alignment rows)
- Lists (bullet points and numbered)
- Horizontal rules
- Emoji
- Blockquotes
- Numbers, dates, version numbers

Let me translate:

---

## Today's Highlights / 今日要闻

The Pi community sees significant activity around model reliability and Windows support. The long-standing openai-codex connection reliability issue (#4945) remains the most discussed item with 88 comments, highlighting ongoing challenges with streaming in the interactive TUI. Multiple P0 issues were resolved, including OAuth token refresh bugs and a critical Windows key vault regression, while new work on Windows filesystem path handling and codemode improvements continues to ship.

Pi 社区在模型可靠性和 Windows 支持方面活动频繁。长期存在的 openai-codex 连接可靠性问题（#4945）仍是最受关注的话题，共 88 条评论，凸显了交互式 TUI 中流式输出的持续挑战。多个 P0 问题已解决，包括 OAuth 令牌刷新缺陷和关键的 Windows 密钥库回归问题，同时 Windows 文件系统路径处理和 codemode 改进的新工作仍在持续推进。

---

## Releases / 版本发布

No new releases in the last 24 hours.

过去 24 小时内无新版本发布。

---

## Hot Issues / 热门 issue

...

I need to continue translating the rest of the document section by section, maintaining all formatting, code, URLs, and technical identifiers exactly as they appear. I'll work through each section systematically, preserving the structure while converting to natural Simplified Chinese technical language.
</think>


# Pi 社区日报 — 2026-12-14

## 今日要闻

Pi 社区在模型可靠性和 Windows 支持方面活动频繁。长期存在的 openai-codex 连接可靠性问题（#4945）仍是最受关注的话题，共 88 条评论，凸显了交互式 TUI 中流式输出的持续挑战。多个 P0 问题已解决，包括 OAuth 令牌刷新缺陷和关键的 Windows 密钥库回归问题，同时 Windows 文件系统路径处理和 codemode 改进的新工作仍在持续推进。

---

## 版本发布

过去 24 小时内无新版本发布。

---

## 热门 Issue

**1. [openai-codex 连接可靠性问题](https://github.com/earendil-works/pi/issues/4945) — 88 条评论**

该 issue 活跃度遥遥领先。用户反映 `openai-codex` / `gpt-5.5` 可能导致交互式 TUI 卡在 `Working...` 状态，既无流式文本输出，也无工具调用，更无可见错误提示。恢复需要按 Escape 键，但这会记录为一次中止的助手轮次。最近几天此问题反复发生。Issue 状态为 `[inprogress]`，正在积极调查中。

**2. [输入图片过多会导致智能体任务中断](https://github.com/earendil-works/pi/issues/10162) — 12 条评论**

当处理大量输入图片时，Pi 智能体可能会卡住。对于依赖 Pi 执行 PR 看护和 QA 测试等长时间运行任务的用户来说，这个问题尤为突出——他们期望智能体能持续无限期运行，并使用自动压缩工具。

**3. [google-ai-ultra 单账户会话中频繁出现 0% 提示词缓存命中率](https://github.com/earendil-works/pi/issues/12965) — 9 条评论 | P0**

影响 `google-ai-ultra/gemini-4-neon` 会话的关键性能问题。用户观察到整体提示词缓存命中率仅约 46%，这显著增加了成本和延迟。该 issue 标记为 `[prio:p0]` 和 `[inprogress]`，表明受到紧急关注。

**4. [RPC 进程在启动期间的目录刷新中被停止时 OAuth 刷新令牌丢失](https://github.com/earendil-works/pi/issues/11692) — 6 条评论 | P0 | 已关闭**

用户遭遇 OpenAI OAuth 登录失效，错误为 `invalid_grant`。多个 PR（#13085、#13088）已解决该问题的各个方面，现已关闭。在 T3 Code 中运行 Pi 的用户受影响尤为严重。

**5. [Pi Durable：为 CodingTools 添加独立工具调用批处理指南](https://github.com/earendil-works/pi/issues/12471) — 5 条评论**

一项功能请求，旨在改进 Pi Durable 的 `CodingTools` 行为。当多个工具调用的输入已知且相互独立时，模型应在单次响应中发出，而非顺序发出。这可显著提升某些工作流的吞吐量。

**6. [移除 codemode 中的工具截断](https://github.com/earendil-works/pi/issues/11699) — 4 条评论**

用户认为，codemode 的杀手级特性——链式工具调用并在工具命中智能体前处理结果——需要完整的工具输出而无需截断。当前的截断行为限制了 codemode 在复杂管道中的实用性。

**7. [RPC 模式：session_start 期间的扩展对话框无法响应](https://github.com/earendil-works/pi/issues/12147) — 4 条评论**

在 `--mode rpc` 中，`session_start` 期间显示的扩展对话框永远无法得到响应。Pi 发送 `extension_ui_request`，不读取客户端响应便提前退出，阻断了 RPC 模式下某些基于扩展的工作流。

**8. [MCP OAuth：刷新失败的令牌会在每次工具调用时重试](https://github.com/earendil-works/pi/issues/12428) — 3 条评论**

当 MCP 服务器的存储访问令牌已过期且刷新失败时，Pi 保留过期令牌，并在每次工具调用时重试刷新。这导致不必要的 API 调用和潜在的限流问题。

**9. [使用 google 子账号从 Neon 获取畸形响应](https://github.com/earendil-works/pi/issues/12987) — 3 条评论 | 已关闭**

用户报告使用 Google 订阅时从 Neon 模型收到不一致的畸形响应。Issue 建议为该错误模式实现重试逻辑。现已关闭。

**10. [plan-mode 示例：修复 /plan 命令并重建 todo、questionnaire 和 subagent 扩展](https://github.com/earendil-works/pi/issues/13094) — 3 条评论 | 已关闭**

该 issue 衍生出四个 PR（#13096、#13097、#13098，以及父 issue），解决了 plan-mode 示例扩展中积累的技术债务。手写的机械逻辑造成了持续的维护负担。

---

## 重要 PR 进展

**1. [feat(p4): HTML 页面 (ERNDL-1642)](https://github.com/earendil-works/pi/pull/13132) — 开放中**

分片推进 p4 的 HTML 页面，每片独立 review。首片（页面类型和存储）已完成，后续还会有更多。

**2. [fix(p4): 防止移动或删除保险库迁移目标](https://github.com/earendil-works/pi/pull/13129) — 已关闭**

固定每个新的保险库迁移目标，防止其在成为主保险库后被意外移动或删除。

**3. [fix(coding-agent): 更改链接和通知设置时保持实时聊天输出可见](https://github.com/earendil-works/pi/pull/13123) — 开放中**

修复了在 `/settings` 中更改**显示链接 URL**或**通知**时，重建聊天导致流式回复或运行中工具部分输出丢失的问题。

**4. [feat(p4): 新 Pi 的首次启动以 Pi Roam 介绍动画开场 (ERNDL-1752)](https://github.com/earendil-works/pi/pull/13075) — 已关闭**

为新安装的 Pi 添加了 Home 页面约 3 秒的入门动画，然后再展示首次使用卡片，改善了新用户引导体验。

**5. [perf(tui): 流式传输时复用已稳定的 markdown token](https://github.com/earendil-works/pi/pull/12978) — 已关闭**

重要性能改进：流式 markdown 现在仅重新词法分析最后一个顶级块，并复用其前的 token。100 KB 消息的每次追加开销从约 8 ms 降至约 0.7 ms。

**6. [fix(agent): prepareArguments shim 在工具调用参数的副本上工作](https://github.com/earendil-works/pi/pull/13118) — 开放中**

修复一个回归问题：`edit` 的参数 shim 重写了 transcript，导致后续请求重放模型从未发送过的参数。这导致 `api.anthropic.com` 上的请求饥饿。

**7. [fix(env): 在 Windows 上通过独立的作业对象终止每个 exec 命令](https://github.com/earendil-works/pi/pull/13110) — 开放中**

通过确保每个 `exec` 命令拥有独立的作业对象，提高 Windows 可靠性，防止 Git Bash 进程在被终止时逃脱清理。

**8. [chore(env): 使用 Rust 1.100.1 构建 pi-env 守护进程](https://github.com/earendil-works/pi/pull/13107) — 已关闭**

将 pi-env 守护进程的 Rust 工具链从 1.96.0 升级至 1.100.1，获得最新稳定版改进。

**9. [fix(mcp): 被限速的令牌端点每次刷新代价为一次，而非每次工具调用一次](https://github.com/earendil-works/pi/pull/13106) — 已关闭**

当 MCP 服务器的 OAuth 令牌端点对刷新请求返回限速（HTTP 429）时，先前的实现会丢弃 `Retry-After` 头并在每次工具调用时重试。现已正确尊重 retry-after 并缓存结果。

**10. [feat(p4-windows): -PiDataDirectory 选择应用显示的 Pi](https://github.com/earendil-works/pi/pull/13101) — 已关闭**

将 Windows 行为与 macOS 对齐：`-PiDataDirectory` 参数现在正确选择应用显示的 Pi，而非总是显示默认的。

---

## 热门讨论

**Show and Tell:**

- **[感谢 pi：在 Mac mini M4 Pro 上用本地 Qwen4-35B-A3B 跑 Terminal-Bench 2.1](https://github.com/earendil-works/pi/discussions/13076)** — 0 条评论
  社区分享了一个成功案例：使用 pi 1.7.0 作为 coding-agent 框架，在 64 GB 内存的 Mac mini M4 Pro 上对本地 Qwen4-35B-A3B 服务端运行 30 任务的 Terminal-Bench 2.1 切片，**完全离线情况下达到 19/30 @ 84 tok/s**。这一测试还暴露了多个仅在智能体式使用模式下才会显现的真实问题。

---

## 功能请求趋势

通过对开放和近期关闭 issue 的分析，揭示以下主导功能方向：

1. **模型可靠性与流式传输** — 跨提供商（openai-codex、google-ai-ultra、Neon）的连接中断、TUI 卡住和畸形响应问题。用户期望确定性的、可恢复的行为。

2. **Codemode 增强** — 移除工具截断、在沙箱中添加 `setTimeout` 支持、改进 MCP 服务器路由准确性等请求。Codemode 正从实验性功能演进为核心工作流。

3. **跨平台 Windows 体验对等** — Windows 路径处理、密钥库权限、shell 缓存和进程管理方面的重大持续工作。社区正在推动与 macOS/Linux 的功能对等。

4. **提供商目录完整性** — 某些提供商的模型缺失问题（github-copilot 中 GPT-6.3 Astra、Nix 包遗漏）。表明需要更稳健的目录生成和同步机制。

5. **长时间运行智能体稳定性** — 用户希望 Pi 智能体能可靠处理长时间会话，包括优雅处理图片密集型输入、提示词缓存优化和会话迁移。

6. **SDK 可扩展性** — 导出 MCP 主机内部结构、支持本地设置文件、改进 RPC 模式中的扩展对话框处理等请求，表明 SDK 生态系统正在成长。

---

## 开发者痛点

1. **OAuth 令牌管理** — 令牌刷新时机、会话替换和重启时凭证持久化方面的持续问题。需要多个 P0 issue 来覆盖边缘情况。

2. **Windows Shell 性能** — Windows 上的 shell 查询很慢（每条命令 105–150ms），某些 shell（如 Git Bash）的进程清理不可靠。社区正在积极优化。

3. **MCP 服务器路由** — 近期提交引入的回归：codemode 在服务器名称相似时（`docs-api` vs `docsapi`）会静默调用错误的 MCP 服务器。这是数据损坏风险。

4. **流式 Markdown 性能** — 在近期优化之前，流式传输大消息每 100 字节追加产生 8ms 开销，降低了交互体验。

5. **Plan-Mode 技术债务** — plan-mode 示例扩展积累多个补丁修复，因为它手写了兄弟扩展已提供的功能。这种模式表明需要更好的共享基础设施。

6. **目录生成不一致** — 同一版本的 Nix 包和 npm 构建产生不同的模型目录，原因在于目录快照固定 vs. 重新生成。这造成了令人困惑的用户体验。

---

*日报数据来源：[earendil-works/pi](https://github.com/earendil-works/pi) 2026-12-14 活动记录。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me analyze the content and translate it while following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates, code references as-is
4. Use natural technical Chinese register

Let me translate section by section:

**Title and date:**
Qwen Code Community Digest — 2026-12-14
→ Qwen Code 社区日报 — 2026-12-14

**Section 1: Today's Highlights**
The v0.30.0 release is live...
→ v0.30.0 版本正式发布...

Let me go through the entire document carefully.

Key terms to consider:
- CLI → CLI（命令行界面）
- Web Shell → Web Shell（保持英文是常见做法）
- sidebar → 侧边栏
- release → 发布
- issue → Issue（GitHub 问题）
- PR (Pull Request) → PR（拉取请求）
- merge → 合并
- CI (Continuous Integration) → CI（持续集成）
- ratchet → ratchet（机械式棘轮，在技术语境中通常保留英文，指渐进式限制）
- bug → Bug
- smoke test → 冒烟测试
- Desktop → Desktop（桌面客户端）
- workspace → workspace（工作区）
- session → session（会话）
- settings → settings（设置）
- transcript → transcript（转录/对话记录）
- Hooks → Hooks（钩子）
- ACP method → ACP 方法
- tool card → 工具卡片
- approval → 审批/授权
- sandbox → sandbox（沙箱）
- image proxy → 图像代理


- daemon → daemon（守护进程）
- barrel imports → barrel imports（桶式导入）
- Vitest → Vitest（测试框架名）
- token limit → token 限制
- shard → shard（测试分片）

Now let me translate the entire document carefully:
</think>


# Qwen Code 社区日报 — 2026-12-14

---

## 1. 今日要闻

v0.30.0 正式发布，Web Shell 侧边栏迎来重大 UX 改进：新增"按需生成标题"按钮，可为条目生成标题供用户审阅，而不会覆盖已有标题。PR [#20484](https://github.com/QwenLM/qwen-code/pull/20484) 修复了一个关键 Bug：解决了 session model 持久化导致全局设置被污染的问题，该问题曾静默破坏独立会话中的用户配置。与此同时，CI 流水线仍持续报红：`daemon/types.ts` 文件大小超出 ratchet 限制（6,854 行 vs. 6,846 行上限）。

---

## 2. 版本发布

| 版本 | 包 | 关键变更 |
|---------|---------|-------------|
| **v0.30.0** | CLI | Web Shell 侧边栏新增按需 AI 标题生成；Hooks 支持逐钩子独立禁用；多项冒烟测试改进 |
| **v0.1.52** | SDK TypeScript | 捆绑 CLI 0.30.0 |
| **v0.30.0** | Desktop | 与 CLI 同步；release 配置生成于 `3f562bcce7ecc95052c95df5db58cab09c91e7fb` |

---

## 3. 热门 Issue

| # | Issue | 优先级 | 重要性 | 评论数 |
|---|-------|----------|----------------|----------|
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | Main CI 失败：Managed Agent gate — 未定位到测试用例 | — | 持续集成可靠性问题，729 条评论；当该检查触发时会阻断合并 | 729 |
| [#19676](https://github.com/QwenLM/qwen-code/issues/19676) | TS file-size-ratchet 失败：`ts-file-size-ratchet.test.js` | needs-triage | TypeScript lint gate 持续失败；表明不断增长的文件需要更新 ratchet 限制 | 121 |
| [#20307](https://github.com/QwenLM/qwen-code/issues/20307) | E2E 测试失败：`cli/qwen-serve-session-scan-worker.test.ts` | needs-triage | Worker 并发突发测试不稳定 | 83 |
| [#20439](https://github.com/QwenLM/qwen-code/issues/20439) | `session/set_model` 覆盖全局 `~/.qwen/settings.json` | P2 | ACP 方法静默修改全局设置，污染后续独立会话——正确性 Bug | 4 |
| [#20504](https://github.com/QwenLM/qwen-code/issues/20504) | Web Shell workspace session 使用非默认模型时失败 | P1 | v0.30.0 新问题：使用非默认模型创建 workspace session 时抛出"Per-call modelServiceId is only supported for standalone session creation" | 3 |
| [#19192](https://github.com/QwenLM/qwen-code/issues/19192) | WebShell 在审批完成前就标记工具为失败 | P1 | 竞态条件：工具卡片在审批后立即显示"Execution failed"，即使运行时尚未记录成功 | 3 |
| [#19272](https://github.com/QwenLM/qwen-code/issues/19272) | Sandbox 启动失败但 exit code 为 0 | P2 | CI/脚本检查 exit code 时会误认为成功 | 5 |
| [#20115](https://github.com/QwenLM/qwen-code/issues/20115) | 单张超大图片导致 400-media 请求中所有图片被丢弃 | P2 | 支持视觉的本地模型在多图轮次中任意一张图片过大时报"model does not support image input" | 5 |
| [#16683](https://github.com/QwenLM/qwen-code/issues/16683) | Qwen Code Desktop 0.27 在 Intel Mac x64 上崩溃 | P1 | Node.js 运行时在 macOS Intel 上致命崩溃；影响老硬件用户 | 5 |
| [#20442](https://github.com/QwenLM/qwen-code/issues/20442) | Main 报红：`daemon/types.ts` 达到 6,854 行，超过 6,846 的上限 | P2 | ratchet 上限已过期；全量 PR 都会触发三个检查变红 | 3 |

---

## 4. 重点 PR 进展

| PR | 标题 | 类型 | 重要性 |
|----|-------|------|--------------|
| [#20463](https://github.com/QwenLM/qwen-code/pull/20463) | lossless transcript compaction with read-side 413 self-heal | feat | 新增超大 session transcript 压缩路径；读取侧在压缩上限被突破时能自动修复 |
| [#19964](https://github.com/QwenLM/qwen-code/pull/19964) | hooks management API, hot-reload broadcast, and Web Shell management UI | feat | 将 Web Shell hooks 对话框从只读列表升级为完整管理界面，支持 daemon HTTP API |
| [#20484](https://github.com/QwenLM/qwen-code/pull/20484) | default `session/set_model` to session-scoped persistence | fix | 修复 [#20439](https://github.com/QwenLM/qwen-code/issues/20439)；通过元数据 opt-in 为第一方调用方保留 workspace/user 默认值 |
| [#20482](https://github.com/QwenLM/qwen-code/pull/20482) | wait for the tool result after a neutral permission resolution | fix | 修复 [#19192](https://github.com/QwenLM/qwen-code/issues/19192)；工具卡片在审批后保持活跃并等待结果返回 |
| [#20456](https://github.com/QwenLM/qwen-code/pull/20456) | enforce diff-scoped file size guards without early exit | feat | 将全量 TS 行数限制改为增量检测；超过 5,000 行的变更文件直接阻断 |
| [#20474](https://github.com/QwenLM/qwen-code/pull/20474) | migrate lightweight core barrel imports off root entry (wave 2) | perf | 第二轮 Vitest 优化；27 个 CLI 模块迁移到叶子级子路径，避免加载完整 core 图 |
| [#20473](https://github.com/QwenLM/qwen-code/pull/20473) | balance web-shell Linux unit shards with weighted sequencer | perf | 启用 web-shell workspace 加权测试排序器；避免字母序分片不均衡 |
| [#20479](https://github.com/QwenLM/qwen-code/pull/20479) | take boot-bounded writer leases on the Hosted Harness | feat | Harness 侧 boot lease 特性；控制平面从 work poll 续期 lease 并广播 `bootLease` |
| [#20486](https://github.com/QwenLM/qwen-code/pull/20486) | reuse cached Managed tool details when reopening a card | fix | Web Shell 按 session 缓存成功加载的工具详情；折叠后重新展开的工具卡片即时加载 |
| [#18630](https://github.com/QwenLM/qwen-code/pull/18630) | give Gemini 2.5 its 64K output limit | fix | 将 Gemini 2.5 Pro/Flash/Flash-Lite 的输出 token 限制从 8,192 修正为 65,536 |

---

## 5. 功能方向趋势

Issue 和 PR 揭示以下主导功能方向：

1. **CI 流水线优化** — 多项 Issue（[#18998](https://github.com/QwenLM/qwen-code/issues/18998)、[#20456](https://github.com/QwenLM/qwen-code/pull/20456)、[#20473](https://github.com/QwenLM/qwen-code/pull/20473)）致力于将 PR 验证时间从 45–50 分钟降低、改善测试分片均衡性、将粗粒度文件大小检查替换为 diff 范围检测。

2. **Hosted Session 可靠性** — Checkpoint 冷启动恢复（[#20068](https://github.com/QwenLM/qwen-code/issues/20068)）、boot-bounded writer leases（[#20479](https://github.com/QwenLM/qwen-code/pull/20479)）和 Java↔Harness 通道成本裁剪（[#20215](https://github.com/QwenLM/qwen-code/issues/20215)）的提案表明正推动 session 持久化达到生产级标准。

3. **Hooks 系统成熟化** — PR [#19964](https://github.com/QwenLM/qwen-code/pull/19964) 将 hooks 从只读列表升级为支持热重载的完整管理 API，表明 hooks 正成为一等扩展机制。

4. **Web Shell Artifact 渲染** — Issue [#19918](https://github.com/QwenLM/qwen-code/issues/19918) 追踪在 `qwen serve` 和嵌入式后端中渲染 turn-attributed session artifacts 和 Managed Agent 交付物。

5. **多模型供应商完善** — Gemini 2.5 输出限制（[#18630](https://github.com/QwenLM/qwen-code/pull/18630)）、视觉请求健壮性（[#20115](https://github.com/QwenLM/qwen-code/issues/20115)）和 session model 作用域（[#20484](https://github.com/QwenLM/qwen-code/pull/20484)）的修复，显示多供应商支持持续打磨中。

---

## 6. 开发者痛点

1. **Main CI 不稳定** — 最显著的痛点。Managed Agent gate 失败（[#14724](https://github.com/QwenLM/qwen-code/issues/14724)，729 条评论）、TS ratchet 违规（[#19676](https://github.com/QwenLM/qwen-code/issues/19676)、[#20442](https://github.com/QwenLM/qwen-code/issues/20442)）和 E2E 测试不稳定（[#20307](https://github.com/QwenLM/qwen-code/issues/20307)）意味着合并门槛不可靠，迫使开发者反复重建并提交跟踪 Issue。

2. **ACP 方法污染全局设置** — `session/set_model` Bug（[#20439](https://github.com/QwenLM/qwen-code/issues/20439)）静默写入 `~/.qwen/settings.json`，破坏独立 session 状态。这是一个难以诊断的正确性问题。

3. **Web Shell 竞态条件** — 两个 Bug（[#19192](https://github.com/QwenLM/qwen-code/issues/19192)、[#20504](https://github.com/QwenLM/qwen-code/issues/20504)）在 v0.30.0 新增的 workspace session 功能中暴露，表明审批和模型选择路径需要加固。

4. **File Size Ratchet 疲劳** — TypeScript 文件大小检查频繁触发，迫使维护者手动更新上限。PR [#20456](https://github.com/QwenLM/qwen-code/pull/20456) 和 [#20453](https://github.com/QwenLM/qwen-code/pull/20453) 直接回应了这一摩擦。

5. **Intel Mac Desktop 崩溃** — Intel x64 Mac 上的 P1 崩溃（[#16683](https://github.com/QwenLM/qwen-code/issues/16683)）阻断了整个用户群体使用桌面客户端。

---

*日报数据来源：github.com/QwenLM/qwen-code 2026-12-14 活动记录*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*