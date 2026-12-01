# AI CLI 工具社区动态日报 2026-12-01

> 生成时间: 2026-12-01 11:08 UTC | 覆盖工具: 7 个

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

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this while following the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences.
2. Preserve the Markdown structure exactly.
3. Keep URLs, code spans, numbers, dates, project names, version tags, etc. verbatim.
4. Use natural technical Chinese - not literal word-for-word.

Let me translate section by section carefully.

Key terms to translate consistently:
- "AI CLI Tools Ecosystem" → AI 命令行工具生态
- "Cross-Tool Comparison Report" → 跨工具对比报告
- "Ecosystem Overview" → 生态概览
- "Activity Comparison" → 活跃度对比
- "Shared Feature Directions" → 共性功能方向
- "Differentiation Analysis" → 差异化分析
- "Community Momentum & Maturity" → 社区活跃度与成熟度
- "Trend Signals" → 趋势信号
- "Critical Trends" → 关键趋势
- "Feature Trends" → 功能趋势
- "Strategic Trends" → 战略趋势
- "Summary for Decision-Makers" → 决策者摘要
- "Recommendation" → 建议
- "Leader" → 领先者
- "Challengers" → 追赶者

Let me go through the whole document carefully.
</think>


# AI 命令行工具生态 — 跨工具对比报告

**日期：** 2026年12月1日
**范围：** Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code

---

## 1. 生态概览

AI 命令行工具领域已从简单的聊天界面演化为复杂的智能体编排平台。当日活动显示三个明显的成熟度层级：Anthropic、OpenAI 和 Google 保持高频发布节奏，每周甚至每日都有版本更新；而开源替代方案（OpenCode、Pi、Qwen Code）在 commit 活跃度上毫不逊色，但在 CI 可靠性和平台覆盖方面面临更大挑战。整个技术领域的主导叙事围绕 **智能体可靠性**、**MCP 集成成熟度** 和 **上下文/Token 管理** 展开——反映出用户群体已从实验探索转向生产级依赖。安全加固正在加速，多个工具同时处理权限模型漏洞和沙箱逃逸问题。

---

## 2. 活跃度对比

| 工具 | Issues（24小时） | PRs（24小时） | Discussions | Releases（24小时） |
|------|:------------:|:---------:|:-----------:|:--------------:|
| **Claude Code** | 50（展示前30） | 2 | N/A* | ✅ v2.1.333 |
| **OpenAI Codex** | 50（展示前30） | 10 | 11 | ✅ 5个 alpha 版本（v0.174.0-alpha.10–14） |
| **Gemini CLI** | 50（展示前30） | 21 | N/A* | ✅ v0.73.0（2个 nightly 版本） |
| **Copilot CLI** | 27条更新 | 0 | N/A* | ✅ v1.0.118-3 |
| **OpenCode** | 50（展示前30） | 50（展示前20） | N/A* | ❌ 无 |
| **Pi** | 50（展示前30） | 30+ | N/A* | ❌ 无 |
| **Qwen Code** | 50（展示前30） | 20+ | N/A* | ✅ v0.29.1-nightly |

*这些仓库未启用 Discussions 功能，GitHub Issues 是唯一的社区交流渠道。*

**观察：**
- **Commit 速度最快：** Gemini CLI（21个 PR）、Pi（30+）、Qwen Code（20+）——尽管用户基数较小，但均展现出快速迭代能力。
- **社区讨论最活跃：** OpenAI Codex（11条 discussions）——是唯一一个将 GitHub Discussions 作为社区渠道与 Issues 并行运营的工具。
- **发布节奏：** OpenAI Codex 以24小时内5个连续 alpha 版本领先；Anthropic 保持稳定的周发布节奏；Google 则采用 nightly 构建。
- **CI 可靠性隐忧：** Qwen Code 有4个并发的"Main CI failed"问题，表明发布基础设施承压。

---

## 3. 共性功能方向

以下需求在多个工具社区中同时出现，反映出整个生态系统的共同优先事项：

| 功能方向 | 受影响工具 | 具体社区信号 |
|-------------------|---------------|---------------------------|
| **智能体可靠性与恢复** | Claude Code、Gemini CLI、Pi | Claude: MAX_TURNS 误报 (#22323)；Gemini: 子智能体挂起 (#21409)；Pi: EIO/EPIPE 终端终止 (#12317) |
| **MCP 集成成熟度** | Gemini CLI、Copilot CLI、OpenCode | Gemini: Token 泄露防护 (#30456)；Copilot: 重连通知泛滥 (#4907)；OpenCode: 服务器累积泄漏 (#52965) |
| **沙箱与权限控制** | Claude Code、Gemini CLI、OpenCode、Pi | Claude: IS_DEMO 未文档化的副作用 (#84728)；Gemini: YOLO 模式绕过修复 (#30552)；Pi: 本地工具权限处理 |
| **上下文与 Token 管理** | Claude Code、Copilot CLI、OpenCode、Pi、Qwen Code | Copilot: 推理模型压缩在30–40% (#5607)；OpenCode: 大型对话重渲染性能 (#9549)；Qwen: 超预算附件延迟处理 (#18848) |
| **Windows 平台一致性** | Claude Code、Gemini CLI、Copilot CLI、OpenCode、Pi | Claude: git 状态图标缺失 (#103896)；Gemini: Wayland 失败 (#21983)；Copilot: 控制台窗口闪烁 (#52266)；OpenCode: Git Bash 截断 (#12340)；Pi: 进程树终止 (#11878) |
| **多智能体编排** | Claude Code、Qwen Code、OpenCode | Claude: 工作流智能体控制（v2.1.333）；Qwen: ACP v1 试点 (#18849)；OpenCode: 子智能体生命周期管理 |
| **认证/OAuth 安全加固** | Gemini CLI、Copilot CLI、OpenCode、Qwen Code | Gemini: JWT 绑定 (#64942)；Copilot: Entra 键盘输入回归 (#5611)；Qwen: MCP OAuth 颁发者截断 (#18694) |

---

## 4. 差异化分析

| 工具 | 核心差异化特性 | 目标用户画像 | 技术路线 |
|------|----------------------|--------------------|--------------------|
| **Claude Code** | 基于 REVIEW.md 约定的工作流编排与多智能体控制 | 企业开发者；Anthropic 生态用户 | 约定优于配置；深度 Anthropic 模型集成 |
| **OpenAI Codex** | Rust SDK 深度；ACP 传输层；全面测试覆盖 | 高阶用户；API 优先开发者 | 协议驱动架构；多 Provider 抽象 |
| **Gemini CLI** | 安全优先策略与 MCP 协议深度 | 安全敏感团队；Google Cloud 用户 | 零依赖沙箱；全面的 MCP 工具链 |
| **Copilot CLI** | 简洁对话式 UX；GitHub 原生集成 | GitHub 生态用户；订阅用户 | 中心辐射模型；紧密 GitHub/Copilot 集成 |
| **OpenCode** | 会话管理广度；深度 TUI 定制 | 多账户用户；需要灵活性的高阶用户 | 会话中心设计；广泛的配置维度 |
| **Pi** | 轻量级占用；广泛的 Provider 覆盖 | 使用多模型服务的开发者 | Provider 无关架构；最小依赖 |
| **Qwen Code** | 多智能体 ACP 协议；中文本地化 | 国际团队；通义/Qwen 生态用户 | 智能体原生设计；外部 Worker 支持 |

**显著分歧：**
- **发布策略：** Anthropic 偏好稳定、功能丰富的版本；OpenAI Codex 采用快速迭代的 alpha 策略配合高测试覆盖率；Google 则发布 nightly 构建。
- **社区运营：** OpenAI Codex 独树一帜地维护活跃的 GitHub Discussions；其他工具仅依赖 Issues。
- **安全姿态：** Gemini CLI 安全导向最为明确（零依赖沙箱、Token 泄露防护、A2A 服务器加固）。Claude Code 的权限模型因不一致性受到社区最多批评。

---

## 5. 社区活跃度与成熟度

### 高活跃度工具

| 工具 | 活跃度指标 |
|------|---------------------|
| **OpenAI Codex** | 24小时内10个 PR + 11条 discussions；快速的 alpha 迭代；活跃的社区问答 |
| **Qwen Code** | 20+ 个 PR；CI 持续投入；ACP v1 试点；中文 i18n 推进 |
| **Gemini CLI** | 21个 PR；5个重大安全修复；活跃的 nightly 发布 |

### 稳定成熟工具

| 工具 | 成熟度指标 |
|------|---------------------|
| **Claude Code** | 成熟的发布节奏；大量已关闭 Issue 积累；157条反馈帖子表明深度用户参与 |
| **Copilot CLI** | 精致的 UX 功能（简洁对话模式）；较低的 PR 速度暗示功能已趋完善 |

### 成长型工具

| 工具 | 增长指标 |
|------|-------------------|
| **Pi** | 24小时内30+ 个 PR；跨平台安全补丁压力推进；活跃的 Provider 集成扩展 |
| **OpenCode** | 24小时内50个 PR；显著的 UI/UX 投入；外部 Worker 支持进行中 |

### 稳定性隐忧

- **Qwen Code：** 4个并发的"Main CI failed"问题，表明发布基础设施承压。
- **OpenCode：** CI 不稳定报告（#18252、#18258）暗示测试套件稳定性问题。
- **Pi：** 关键安全漏洞（GHSA-GHV9-86VM-4V8M）存在于间接依赖中，需要用户立即处理。

---

## 6. 趋势信号

### 🔴 关键趋势（需立即关注）

1. **安全加固加速**
   - Gemini CLI：3个并行安全 PR（#30552、#30417、#30456）处理 YOLO 模式绕过、A2A 认证和 MCP Token 泄露。
   - Pi：紧急修补 `cross-spawn` 命令注入漏洞。
   - OpenCode：`worktree_create` 权限修复（#66859）。
   - **信号：** 工具链正在集中应对一波安全发现，可能由生产级使用增加和对抗性关注驱动。

2. **智能体可靠性危机**
   - 每个工具都有开放 Issue 关于智能体挂起、静默失败或不可预测行为。
   - Claude Code：157条用户反馈文档；Gemini CLI：P1 子智能体挂起；Pi：仅推理终止；Copilot CLI：推理模型压缩。
   - **信号：** 随着智能体承担更多自主工作，失败模式的代价越来越高。可靠性工程是整个生态系统最紧迫的挑战。

### 🟡 功能趋势（塑造下一阶段能力）

3. **MCP 生态成熟**
   - MCP 采用已普及但集成质量参差不齐。常见痛点：OAuth 流程、重连可靠性、权限持久化和结构化内容处理。
   - **信号：** MCP 正成为标准扩展模型；提供最流畅 MCP 体验的工具将吸引插件开发者。

4. **多智能体编排**
   - Claude Code（工作流智能体）、Qwen Code（ACP v1）和 OpenCode（子智能体）正在独立开发智能体间通信协议。
   - **信号：** 生态系统正在向多智能体作为主要范式收敛。预计将出现标准化努力或互操作性压力。

5. **Windows 平台差距**
   - 每个工具都有开放的 Windows 特异性 Issue：控制台闪烁、进程终止、bash 截断、焦点管理、沙箱失败。
   - **信号：** Windows 开发者代表着一个大量未被满足的细分市场。弥合 Windows 一致性差距的工具将赢得企业用户。

### 🟢 战略趋势（长期方向）

6. **上下文管理精细化**
   - 对话渲染、Token 预算、压缩逻辑和会话恢复是所有工具的高优先级领域。
   - **信号：** 随着模型能力增长和对话长度增加，上下文窗口管理正成为关键差异化因素。

7. **国际化与无障碍**
   - Qwen Code 的中文 UI 推进（#18709）、Copilot CLI 的主题定制（#1504）和 Claude Code 的语法高亮主题（#104589）表明对多元用户群的投入。
   - **信号：** 非英语市场的重要性日益增长。

8. **供应链安全**
   - Qwen Code 的 action SHA 固定（#18846）、Gemini CLI 的依赖加固以及 Pi 的间接依赖修补指向日益严格的供应链审查。
   - **信号：** 企业级采用需要溯源和完整性保证，生态系统正开始提供。

---

## 决策者摘要

| 维度 | 领先者 | 追赶者 |
|-----------|--------|-------------|
| **发布速度** | OpenAI Codex（每天5个 alpha） | Gemini CLI（nightly）、Qwen Code（每日） |
| **社区深度** | OpenAI Codex（discussions） | Claude Code（157条反馈帖子） |
| **安全姿态** | Gemini CLI | Pi（快速修补）、Qwen Code（SHA 固定） |
| **Windows 支持** | OpenCode | 无（所有工具均有差距） |
| **多智能体能力** | Qwen Code（ACP） | Claude Code（工作流）、OpenCode（子智能体） |
| **MCP 生态** | Gemini CLI | OpenCode、Copilot CLI |
| **企业就绪度** | Claude Code | OpenAI Codex、Gemini CLI |

**建议：** 对于正在评估 AI 命令行工具的团队，当前优先级应为：
1. **试点项目：** Claude Code（工作流控制）或 Qwen Code（多智能体 ACP）。
2. **安全敏感环境：** Gemini CLI（零依赖沙箱、Token 泄露防护）。
3. **多 Provider 灵活性：** Pi（广泛 Provider 覆盖、轻量级占用）。
4. **GitHub 原生工作流：** Copilot CLI（简洁对话模式、紧密集成）。
5. **Windows 优先团队：** 暂缓采用，等待所有工具的平台一致性改进。

---

*跨工具分析基于七大 AI 命令行平台公开 GitHub 数据。数据反映2026年12月1日活动情况。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate all the text while keeping technical terms, URLs, code references, issue/PR numbers, and other identifiers in their original form
2. Preserve the Markdown structure exactly
3. Use natural technical Chinese register

Let me go through this carefully section by section.

**Title and Header:**
- "Claude Code Skills Community Highlights Report" → "Claude Code Skills 社区亮点报告"
- "Data as of: 2026-12-01" → "数据截至：2026-12-01"
- "Source: [anthropics/skills](...)" → "来源：[anthropics/skills](...)"

**Section 1: Top Skills Ranking**
- Keep the table structure
- Translate descriptions naturally
- Keep URLs, PR numbers, usernames as-is
- Translate column headers appropriately

**Section 2: Community Demand Trends**
- Translate the issue descriptions
- Keep emoji
- Translate the section headers

**Section 3: High-Potential Pending Skills**
- Keep table structure
- Translate naturally

**Section 4: Ecosystem Insight**
- Translate the quote block

Let me translate this now, being careful with technical terminology and natural Chinese expression.
</think>


# Claude Code Skills 社区亮点报告

**数据截至：2026-12-01**
**来源：[anthropics/skills](https://github.com/anthropics/skills)**

---

## 1. 热门 Skills 排行

讨论热度最高的 Pull Request 既包含关键 Bug 修复，也涵盖创新性 Skill 提案。截至快照日期，所有热门 PR 均处于 **OPEN** 状态。

| 排名 | PR # | Skill / 修复内容 | 作者 | 核心亮点 |
|------|------|------------------|------|----------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | **mcp-builder：MCP ≥2.0 兼容性** | Kuldeeep18 | 更新 `streamable_http_client` 导入命名及自定义请求头配置，适配 MCP v2 |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) | **skill-creator：触发评估隔离 & Windows 支持** | MartinCajiao | 修复触发器误判、Windows 子进程管道失败及运行时异常处理问题 |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation** | mrdesouzaphd-cmyk | 将产品/技术规格转化为可执行的 Notion 任务，含验收标准与进度追踪 |
| 4 | [#1980](https://github.com/anthropics/skills/pull/1980) | **webapp-testing：CWE-78 命令注入修复** | Pcmhacker-piro | **安全修复** — 移除 `shell=True` 以防止未过滤用户输入导致的命令注入 |
| 5 | [#1792](https://github.com/anthropics/skills/pull/1792) | **docx：LibreOffice 超时处理** | TINGyu123644 | 超时时返回正确错误；验证输出 DOCX 不含修订标记 |
| 6 | [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor** | ProofCore-Protocol | Solidity/Rust 智能合约静态分析，支持 TON 区块链审计证明锚定 |
| 7 | [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio** | 70v-Yoyo | 将 Markdown 编译为 MP4 视频，附带 AI 语音解说，使用 Marp 演示引擎 |
| 8 | [#525](https://github.com/anthropics/skills/pull/525) | **pyxel：复古游戏开发** | kitao | 支持基于 Pyxel 的 Python 游戏创建、调试及无头验证工作流 |

**讨论主题：**

- **安全态势：** PR #1980 修复了 CWE-78 漏洞，体现了社区的安全意识
- **跨平台可靠性：** 触发器评估在 Windows 上的兼容性问题（PR #1298）是长期痛点
- **垂直领域：** 智能合约审计（#1771）和复古游戏开发（#525）表明使用场景正在扩展

---

## 2. 社区需求趋势

从 Issue 讨论中可以看出，需求集中在四个方向：

### 🔒 安全与信任

**Issue [#492](https://github.com/anthropics/skills/issues/492)**（46 条评论，3 👍）— **高优先级**
> 以 `anthropic/` 命名空间分发的社区 Skills 存在信任边界被滥用的风险
- 用户可能因误认为社区 Skill 为官方出品而授予过高权限
- 呼吁建立命名空间区分或身份验证机制

### 🤝 组织协作流程

**Issue [#228](https://github.com/anthropics/skills/issues/228)**（17 条评论，8 👍）
> 在 Claude.ai 中启用组织内 Skill 共享
- 目前通过文件传输手动共享效率低下
- 需求：组织内共享 Skill 库或直接分享链接

### 🧪 评估与质量保障

**Issue [#556](https://github.com/anthropics/skills/issues/556)**（13 条评论，7 👍）
> `run_eval.py` 报告所有查询触发率为 0%
- **Bug：** Skill 评估期间从未触发调用
- 并行 worker 问题使情况更复杂（Issue [#1352](https://github.com/anthropics/skills/issues/1352)）

**Issue [#1385](https://github.com/anthropics/skills/issues/1385)**（8 条评论，1 👍）
> 提案：推理质量门控流水线
- 三重质量门控：任务前校准 → 对抗性审查 → 交付验证

### 📦 垂直领域 Skill 提案

- **compact-memory**（Issue [#1329](https://github.com/anthropics/skills/issues/1329)）：用于紧凑智能体状态的符号化表示
- **agent-governance**（Issue [#412](https://github.com/anthropics/skills/issues/412)）：AI 智能体系统安全模式

---

## 3. 高潜力待合并 Skills

以下 PR 参与度高，有望近期合并：

| Skill | PR | 作者 | 亮点 |
|-------|-----|------|------|
| **notion-spec-to-implementation** | [#1245](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | 打通产品规格到 Notion 任务；企业价值明确 |
| **proofcore-contract-auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | Web3/区块链细分领域；集成 TON 区块链 |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | 零成本 Markdown 转视频流水线，含语音解说 |
| **pyxel** | [#525](https://github.com/anthropics/skills/pull/525) | kitao | 长期未合并（自 2026 年 3 月起）；复古游戏开发细分 |
| **document-typography** | [#514](https://github.com/anthropics/skills/pull/514) | PGTBoos | 处理 AI 生成文档中的孤行/寡行问题 |
| **scnet-hpc** | [#1615](https://github.com/anthropics/skills/pull/1615) | lql341 | SSH/Slurm 高性能计算集群管理 Skill |

---

## 4. Skills 生态洞察

> **Claude Code Skills 社区最集中的需求在于提升 Skill 评估可靠性（触发率、Windows 兼容性）以及建立信任/安全边界——这反映出生态系统正从功能扩展期转入生产级稳健性建设阶段。**

---

**报告数据来源：** [github.com/anthropics/skills](https://github.com/anthropics/skills) | **分析 Issues 数：** 50 | **分析 PRs 数：** 50

---

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to translate it naturally while preserving all the formatting, URLs, issue numbers, code references, etc.

Let me translate section by section:

Title and header:
"Claude Code Community Digest" → "Claude Code 社区动态"
"Date:" → "日期："
"Source:" → "来源："

Section 1: Today's Highlights
- Translate naturally, keep the version number v2.1.333
- Translate "REVIEW.md" as REVIEW.md (keep as-is since it's a file name)
- Translate "workflow agent control" → 工作流代理控制
- Translate "Gateway error details" → 网关错误详情
- Translate "Opus Plan Mode" → Opus 计划模式
- Translate "MCP tool permission" → MCP 工具权限
- Translate "user feedback document" → 用户反馈文档

Section 2: Releases
- "Latest" → 最新
- "Change" → 变更
- "Description" → 说明
- Keep version number and feature names as-is
- Translate descriptions naturally

Section 3: Hot Issues
- "Open issues" → 活跃问题
- "Closed issues" → 已关闭问题
- Keep issue numbers and URLs
- Translate the titles and descriptions
- Keep emoji as-is
- Translate the explanations in italics

Section 4: Key PR Progress
- Translate "Note:" → 注：
- Translate "External contribution" → 外部贡献

Section 5: Feature Request Trends
- "Feature Request Trends" → 功能需求趋势
- "Analysis of open issues" → 对活跃问题和功能请求的分析
- Keep table structure

Section 6: Developer Pain Points
- "Developer Pain Points" → 开发者痛点
- "Recurring Frustrations" → 反复出现的问题

Let me now write out the full translation:
</think>


# Claude Code 社区动态

**日期：** 2026 年 12 月 1 日  
**来源：** [anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 今日要点

Claude Code v2.1.333 发布，带来重要的工作流改进，包括新增 REVIEW.md 支持用于本地代码审查，以及在多代理工作流中停止单个运行中代理的功能。社区持续反馈平台特定问题，尤其是 Opus 计划模式在 Windows 上的表现，以及 MCP 工具在计划模式下的权限处理——一份综合用户反馈文档已累计获得 157 条评论。

---

## 版本发布

### v2.1.333（最新）

| 变更 | 说明 |
|--------|-------------|
| **REVIEW.md 支持** | `/code-review` 现已遵循仓库默认分支根目录的 REVIEW.md 文件进行本地审查 |
| **工作流代理控制** | 支持在工作流中停止单个代理，同时其他代理继续运行 |
| **网关错误详情** | 增强了错误响应，包含 `error.details.error_code: spend_limit_rea...`（发布说明中已截断） |

---

## 热门问题

### 1. 综合性反复错误文档
**Issue [#69044](https://github.com/anthropics/claude-code/issues/69044)** | 🔴 开放 | 157 条评论  
*作者：klausrattenbacher | 平台：model*

一位每日使用 Claude Code 的用户在一份结构化的德语反馈文档中系统性地记录了数月来反复出现的错误、失败和模式。这是有记录以来仓库中单个用户反馈参与度最高的讨论，表明核心用户对稳定性的持续关注。

---

### 2. 模型选择器缺少 Opus 计划模式
**Issue [#89690](https://github.com/anthropics/claude-code/issues/89690)** | 🔴 开放 | 27 条评论  
*作者：urda | 平台：macOS | 有复现步骤*

模型选择器跳过了 `opusplan` 行，将其视为已由内置阵容覆盖——但内置阵容中在普通会话下并不包含 Opus 计划模式选项。这导致追加模式下用户无法通过 `/model` 选择器访问该模式。影响依赖显式模型选择工作流的用户。

---

### 3. 周限额重置时间控制
**Issue [#76272](https://github.com/anthropics/claude-code/issues/76272)** | 🟡 功能增强 | 16 条评论 | 👍 56  
*作者：Raiy-TW | 领域：cost*

用户请求对周限额重置日期进行配置，或采用按需累积模式（类似 Codex）。目前缺乏灵活性，强制用户按照固定账单周期运行。56 个 👍 表明团队管理员对成本管理控制的强烈需求。

---

### 4. Windows 上 Opus 计划模式"不支持的模型"错误
**Issue [#92007](https://github.com/anthropics/claude-code/issues/92007)** | 🔴 开放 | 14 条评论 | 👍 14  
*作者：zbig-u | 平台：Windows | 回归问题*

`/model opusplan` 突然失败，提示"不支持的模型"错误，尽管已正常运行数月。影响运行 Claude 桌面应用代码标签页的 Windows 11 用户。与 Issue #89690 关于 Opus 计划模式可靠性的担忧相互印证。

---

### 5. 左方向键使交互式会话进入后台
**Issue [#84068](https://github.com/anthropics/claude-code/issues/84068)** | 🔴 开放 | 5 条评论 | 👍 7  
*作者：ImplodingNebula | 平台：Windows | 有复现步骤*

在空提示符下按左方向键会静默地将交互式会话置于后台，分叉对话且无法返回原始状态。这是一个严重的用户体验问题，在使用 git worktree 的会话中尤其容易造成工作流中断。

---

### 6. MCP 工具"不再询问"在计划模式中失效
**Issue [#104446](https://github.com/anthropics/claude-code/issues/104446)** | 🔴 开放 | 4 条评论  
*作者：davi2td | 平台：Linux | 领域：MCP, permissions*

在计划模式下，MCP 工具每次调用都会弹出提示，即使选择了"是，不再询问"。允许规则保存到设置后却不生效，造成持续的权限循环。影响依赖 MCP 工作流的效率。

---

### 7. IS_DEMO 模式静默修改 CLI 行为
**Issue [#84728](https://github.com/anthropics/claude-code/issues/84728)** | 🔴 开放 | 3 条评论 | 👍 3  
*作者：ray-amjad | 领域：CLI | 文档*

`IS_DEMO=1` 静默移除了 `/subtask` 并将 `/fork` 功能回退，同时这也是隐藏账户信息的唯一保留方法。这种未记录在案的副作用给依赖演示模式进行演示的用户造成困扰。

---

### 8. 并行 MCP 启动导致 WSL 服务卡死
**Issue [#102714](https://github.com/anthropics/claude-code/issues/102714)** | ⚪ 已关闭（过期） | 3 条评论  
*作者：apollion69 | 平台：Windows/WSL*

同时启动所有 MCP 服务器的会话每个会话产生约 17 个 `wsl.exe` 进程。五个并发会话留下 205 个卡死进程，`wslservice.exe` 累计达到 2,085 个线程。需重启服务才能恢复。

---

### 9. 桌面会话无响应后被安全分类器阻断
**Issue [#104463](https://github.com/anthropics/claude-code/issues/104463)** | ⚪ 已关闭（过期） | 3 条评论  
*作者：grapegod200 | 平台：Windows*

桌面代码会话使用 Fable 5.1 模型长时间无输出，随后响应被安全分类器停止。用户报告在特定模型配置下出现不可预测的行为。

---

### 10. 会话启动审批卡片被提示栏遮挡
**Issue [#104324](https://github.com/anthropics/claude-code/issues/104324)** | ⚪ 已关闭（过期） | 3 条评论  
*作者：ArtemichG | 领域：Desktop*

桌面应用代码标签页中，会话启动的审批卡片和上下文窗口面板被提示栏遮挡，导致初始会话审批难以完成。

---

## 重要 PR 进展

> **注：** 过去 24 小时内仅有 2 个 pull request 有更新。以下为可用活动的覆盖。

### 1. 过期问题评论自动化
**PR [#112684](https://github.com/anthropics/claude-code/pull/112684)** | ✅ 已关闭  
*作者：bpasero-ant*

自动过期清理现已在添加过期标签时发布通知评论，每次运行最多处理 100 个问题。通过在问题被标记为过期前提供明确通知，提升社区管理效率。

---

### 2. 外部贡献：库存自动化
**PR [#82981](https://github.com/anthropics/claude-code/issues/82981)** | 🔴 开放  
*作者：Eduardo-neira*

外部贡献者提交了库存管理自动化功能（参考：w4n98s）。目前处于开放状态等待审核——代表了持续的社区功能开发兴趣。

---

## 功能需求趋势

对活跃问题和功能请求的分析揭示了以下主要主题：

| 趋势 | 频率 | 代表性问题 |
|-------|-----------|----------------------|
| **桌面应用 UX 改进** | 高 | Git 状态图标缺失（#103896）、语法高亮主题（#104589）、会话名称显示在标题栏（#104284） |
| **成本管理控制** | 中 | 可配置的周限额（#76272） |
| **MCP 工具增强** | 中 | 权限持久化（#104446）、目录插件安装（#104457） |
| **模型选择器可靠性** | 中 | Opus 计划模式可访问性（#89690, #92007） |
| **工作流/代理控制** | 中 | 单个代理停止功能（已在 v2.1.333 中发布） |

---

## 开发者痛点

### 反复出现的困扰

1. **Opus 计划模式不稳定**
   - 多份报告指出 `/model opusplan` 在各平台出现故障或无法访问
   - 影响依赖显式计划模式的开发工作流

2. **Windows 桌面应用体验差距**
   - Git 状态图标缺失、UI 遮挡问题、WSL 集成问题
   - macOS 与 Windows 桌面体验存在显著差距

3. **MCP 权限管理失效**
   - "不再询问"选项无法持久化，造成重复中断循环
   - 在自动化/定时工作流中问题尤为突出

4. **演示模式未记录的行为**
   - `IS_DEMO=1` 静默禁用了 CLI 功能却无文档说明
   - 阻碍演示/展示工作流

5. **会话状态丢失**
   - 方向键交互导致意外的会话分叉
   - 一旦进入后台状态无法恢复

6. **安全分类器过度干预**
   - 会话无响应后被安全系统阻断
   - 用户难以理解响应被阻断的原因

---

*本动态基于 GitHub 数据生成。获取完整上下文，请访问 [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me translate it carefully, preserving all the structure, formatting, and technical accuracy while making it read naturally in Chinese.

Key things to remember:
- Keep all markdown structure
- Keep URLs, numbers, dates, version tags, etc. as-is
- Keep project names and identifiers in original form
- Use natural technical Chinese
- No markdown fences around the output
- Only output the translation

Let me go through the document section by section.
</think>


# OpenAI Codex 社区日报

**日期：** 2026-12-01
**编制：** 技术分析团队

---

## 今日要点

Rust 代码库在 24 小时内发布了五个连续 alpha 版本（v0.174.0-alpha.10 至 v0.174.0-alpha.14），表明开发迭代正在加速。社区最关注的仍是 `/undo` 功能请求（#9203），获得了 509 个 👍，同时一个新出现的严重 bug（#64838）影响了 macOS 上的会话创建，原因是弹性令牌预算不匹配。PR 方面，JWT 认证沙箱加固和轮次里程碑可观测性方面的重要基础设施工作已经落地。

---

## 版本更新

### Rust SDK Alpha 更新（v0.174.0-alpha.10 → v0.174.0-alpha.14）

在 24 小时内发布了五个 alpha 版本，表明 Rust SDK 的开发正在快速推进：

| 版本 | 重点领域（根据 PR 上下文推断） |
|---------|----------------------------------------|
| **v0.174.0-alpha.14** | 系列最新版本 |
| **v0.174.0-alpha.13** | — |
| **v0.174.0-alpha.12** | — |
| **v0.174.0-alpha.11** | — |
| **v0.174.0-alpha.10** | — |

**影响：** Alpha 版本的快速连续发布表明核心基础设施方面正在进行积极开发。根据配套 PR（#64960、#64942、#64935），这些版本可能包含 JWT 认证加固、轮次里程碑可观测性以及命令审批处理改进。

**建议：** 使用 Rust SDK 的团队应关注稳定版发布公告，并审查 changelog 中的破坏性变更。

---

## 热门议题

### 1. [功能增强] 重新引入 `/undo` 命令用于非 Git 跟踪的变更
**议题：** [#9203](https://github.com/openai/codex/issues/9203) | 104 条评论 | 509 👍

**重要性：** 这是仓库中反响最高的议题，509 个 👍 遥遥领先。用户反映 Codex 会意外删除或修改未被 Git 跟踪的文件。`/undo` 功能之前存在但已被移除，导致开发者在未提交工作时没有安全网。

**社区反应：** 超过 100 名开发者参与讨论，分享了因缺少撤销功能而导致数据丢失的场景。该功能请求已成为 Codex 作为编程助手的可靠性讨论的焦点。

---

### 2. [政策] 为 Plus 订阅用户保留 ChatGPT High 和 Codex/Work 访问权限
**议题：** [#58530](https://github.com/openai/codex/issues/58530) | 70 条评论 | 103 👍

**重要性：** 社区针对 2026 年 12 月用量限制变更的联名响应，呼吁在现有 Plus 订阅下继续保留 GPT-6.1 Sol 和高级功能的访问权限。该议题已成为订阅等级问题的讨论中心。

**社区反应：** 开发者对 OpenAI 持续保持可访问性的努力表示感谢，同时也要求明确费率限制结构和现有订阅用户的过渡方案。

---

### 3. [Bug] 桌面端无法创建/恢复会话：令牌预算不匹配
**议题：** [#64838](https://github.com/openai/codex/issues/64838) | 49 条评论 | 24 👍 | *创建于 2026-12-01*

**重要性：** 新报告的严重 bug，macOS 桌面应用因"弹性令牌预算不匹配"错误（126000 vs 128000）而无法创建新会话或恢复现有会话。影响 macOS 27.2.1 上的 ChatGPT Plus 订阅用户。

**社区反应：** 用户反映完全无法使用桌面应用。令牌预算的微小差异表明最新版本（26.1120.50957）存在配置或状态同步问题。

---

### 4. [Bug] macOS GUI 应用在 Codex 沙箱中崩溃
**议题：** [#30043](https://github.com/openai/codex/issues/30043) | 27 条评论 | 14 👍

**重要性：** 从沙箱化 Codex Shell 中启动 macOS GUI 应用（Chrome、LibreOffice）会触发 `_RegisterApplication` 处的 `SIGABRT`。这阻碍了需要与沙箱内 GUI 应用交互的工作流程。

**社区反应：** 用户报告该问题影响更广泛的 CLI 集成场景，而非单一应用特有。多个应用均可复现表明是系统性的沙箱配置问题。

---

### 5. [Bug] GPT-6.1 Sol 用量限制消耗速度比以往更快
**议题：** [#60530](https://github.com/openai/codex/issues/60530) | 27 条评论 | 1 👍

**重要性：** 用户报告 GPT-6.1 Sol 五小时用量限制消耗显著加快，提示令牌计数、后端处理或速率限制执行可能存在效率问题。

**社区反应：** 受影响开发者指出难以围绕配额限制规划工作。这凸显了重度用户对成本可预测性的担忧。

---

### 6. [Bug] Linux 听写功能永久降低播放增益
**议题：** [#60537](https://github.com/openai/codex/issues/60537) | 25 条评论 | 7 👍

**重要性：** 在 Arch Linux 上，当流在听写结束前消失时，播放增益会被永久降低，即使 Codex 关闭后也不会恢复。这是一个持续的音频子系统副作用。

**社区反应：** 用户报告该问题可本地复现，表明 Linux 桌面客户端的音频流生命周期管理存在问题。

---

### 7. [Bug] 主页出现"ChatGPT 遇到问题"错误
**议题：** [#63869](https://github.com/openai/codex/issues/64838) | 23 条评论 | 11 👍

**重要性：** ChatGPT 桌面应用在加载主页后不久显示错误对话框，导致受影响用户无法使用应用。在 macOS 15.7.5 的 MacBook Pro（Intel）上观察到。

**社区反应：** Bug 的间歇性（无需任何更改就消失，然后再次出现）使调试变得复杂，影响用户对桌面体验的信任。

---

### 8. [Bug] Windows ARM64 启动崩溃：缺少 Scope 实例
**议题：** [#63783](https://github.com/openai/codex/issues/63783) | 17 条评论 | 14 👍

**重要性：** 更新到 26.1120.6357.0 版本后，Windows ARM64 上的 ChatGPT 桌面应用启动时崩溃，报告缺少 scope 实例。影响 Business 等级订阅用户。

**社区反应：** Business 用户报告完全失去桌面功能，崩溃发生在任何用户交互之前。

---

### 9. [Bug] GPT-6.2 Astra 和 Sol 行为回归
**议题：** [#63466](https://github.com/openai/codex/issues/63466) | 16 条评论 | 11 👍

**重要性：** 四个之前正常工作的应用在 GPT-6.2 Astra 和 Sol 下现在失败，执行不可靠且需要过多的人工介入。回归问题涉及 Windows 环境，影响核心开发工作流程。

**社区反应：** 开发者报告生产力下降和可靠性降低，尽管任务复杂度相似，模型却需要更频繁的干预。

---

### 10. [Bug] Linux 全局搜索返回 HTTP 404
**议题：** [#64114](https://github.com/openai/codex/issues/64114) | 12 条评论 | 3 👍

**重要性：** 在 Linux Mint 22.2 上，ChatGPT 和 Space 全局搜索返回 HTTP 404 错误，而内置浏览器搜索继续正常工作。这表明问题可能出在 Linux 版本的 API 路由或端点配置上。

**社区反应：** 用户注意到内置浏览器搜索（正常）和应用内搜索（失败）之间的差异，表明问题在于应用层搜索实现，而非网络连接问题。

---

## 重要 PR 进展

### 1. 处理多次命令审批拒绝后的 Stop 信号
**PR：** [#64960](https://github.com/openai/codex/pull/64960) | 状态：已关闭

防止多次命令审批拒绝导致 Stop 信号无法到达活动轮次的竞态条件。当用户快速拒绝多个审批时，这改善了可靠性。

---

### 2. 将 JWT Bearer Grants 绑定到 HTTPS 代理钩子
**PR：** [#64942](https://github.com/openai/codex/pull/64942) | 状态：已关闭

使沙箱化客户端能够通过将访客 bearer 别名交换为作用域限定到请求环境和精确资源路径的 JWT 来向 HTTPS 端点进行身份验证。这是沙箱隔离的关键安全改进。

---

### 3. 在 Code Mode 的 `ALL_TOOLS` 中暴露 TypeScript 签名
**PR：** [#64939](https://github.com/openai/codex/pull/64939) | 状态：已关闭

通过将 TypeScript 声明直接嵌入工具描述来改善开发者体验，无需脚本从描述字符串中解析声明。实现更好的类型内省。

---

### 4. 添加轮次里程碑的关键路径快照
**PR：** [#64935](https://github.com/openai/codex/pull/64935) | 状态：已关闭

通过 `codex-core-api` 暴露 `turn_milestones`，使主机能够测量中间事件的延迟，包含经过时间和关键路径数据。这对性能监控和调试至关重要。

---

### 5. 使用分页 TUI 历史恢复云端会话
**PR：** [#64932](https://github.com/openai/codex/pull/64932) | 状态：已关闭

允许在重新连接到云端会话时从部分转录扫描中恢复，即使完整历史超出初始扫描限制也能实现会话连续性。解决了会话持久化挑战。

---

### 6. 在代理概览中同时发现本地和云端任务
**PR：** [#64930](https://github.com/openai/codex/pull/64930) | 状态：已关闭

确保打开代理概览时从所有已连接的后端刷新任务，防止从本地会话访问概览时遗漏云端任务。

---

### 7. 记录 Responses WebSocket 回退到 HTTP 的原因
**PR：** [#64923](https://github.com/openai/codex/pull/64923) | 状态：已关闭

通过包含触发的 Codex 错误种类和 HTTP 状态为 WebSocket 回退事件添加诊断上下文。改善了传输层问题的调试能力。

---

### 8. 添加一次性轮次里程碑监视的 Crate
**PR：** [#64920](https://github.com/openai/codex/pull/64920) | 状态：已关闭

引入 `codex-turn-milestones` crate（支持 Cargo 和 Bazel 构建），实现对已发布助手文本的独立监视，以及基于文本候选匹配的直连 Apps 工具启动。

---

### 9. 追踪能力发现和云端目录刷新
**PR：** [#64917](https://github.com/openai/codex/pull/64917) | 状态：已关闭

为插件选择、主机技能发现和 V2 能力根快照添加追踪跨度。实现了发现管道的详细性能分析。

---

### 10. 稳定化 spawn 发布测试中的跨度断言
**PR：** [#64915](https://github.com/openai/codex/pull/64915) | 状态：已关闭

修复 SQLite 工作进程在写确认后保留跨度以及分页历史读取器保持 fork 跨度打开导致的间歇性测试失败。改善了测试可靠性。

---

## 热门讨论

### Ideas

**让长时间运行的 Codex 会话保持正轨**
[讨论 #64264](https://github.com/openai/codex/discussions/64264) | 4 条评论

用户在软件开发、技术研究和调试过程中，难以在多次对话轮次中保持会话方向。提出的想法包括会话里程碑、自动方向摘要以及支持分叉以进行延伸探索。

---

**功能请求：多隔离账户配置文件**
[讨论 #63399](https://github.com/openai/codex/discussions/63399) | 1 条评论 | 2 👍

在同一台机器上同时用于个人和工作的开发者请求无需完整退出/登录即可切换配置文件。主要关注点是账户之间的凭证、会话和上下文隔离。

---

**功能请求：`/handover` 命令**
[讨论 #64787](https://github.com/openai/codex/discussions/64787) | 0 条评论

提议的命令，用于在新会话中转移对话上下文，而无需粘贴完整转录。解决了上下文增长导致质量下降的问题，同时保留必要的上下文。

---

### Q&A

**"仍在运行"响应后待处理命令能否启动？**
[讨论 #62960](https://github.com/openai/codex/discussions/62960) | 3 条评论

关于当 `functions.wait` 返回"仍在运行"且没有终止时执行器行为的深度技术问题。探讨命令队列管理和结果传递语义中的边缘情况。

---

### Show and Tell

**NotebookLM 项目交接**
[讨论 #61681](https://github.com/openai/codex/discussions/61681) | 2 条评论

MIT 许可的 Codex skill，通过生成结构化交接文档在新的聊天中恢复项目工作。包括上下文保留和任务状态转移。

---

**XenoCI Box：从 Codex 运行 iOS 构建**
[讨论 #64971](https://github.com/openai/codex/discussions/64971) | 0 条评论 | 1 👍

CLI 工具，通过连接到远程 macOS 构建主机，使非 macOS 机器上的 Codex 能够运行 iOS 构建、测试和模拟器截图。

---

**Megaworking：编程代理之间的交接**
[讨论 #64966](https://github.com/openai/codex/discussions/64966) | 0 条评论 | 1 👍

Windows 工具，用于在 Codex 和 OpenCode 之间传输会话上下文，无需完整聊天回放，专注于必要的任务状态。

---

**PromptBill：每个 Git 仓库的本地令牌追踪器**
[讨论 #64945](https://github.com/openai/codex/discussions/64945) | 0 条评论 | 1 👍

MIT CLI 和 MCP 服务器，解析本地 Codex 会话日志，将令牌归属到 Git 仓库，并生成可用于客户端的用量发票。

---

**Codex App HUD**
[讨论 #64755](https://github.com/openai/codex/discussions/64755) | 0 条评论 | 1 👍

macOS 菜单栏叠加层，显示上下文用量、配额状态和工具活动，无需离开桌面编辑器。

---

**VIOLECT：GPU 优先级本地 AI 工作器**
[讨论 #64723](https://github.com/openai/codex/discussions/64723) | 0 条评论 | 1 👍

Windows 工具，管理游戏和 Codex 工作负载之间的 GPU 资源分配，在 GPU 空闲时间启用后台 AI 处理。

---

**Plainrail：将变更文件链接到任务上下文**
[讨论 #64853](https://github.com/openai/codex/discussions/64853) | 0 条评论 | 1 👍

供审查 AI 生成代码的开发者使用的工具，提供从变更文件回溯到原始任务会话的导航。

---

**WorkLedger：Codex CLI 的团队任务上下文**
[讨论 #64832](https://github.com/openai/codex/discussions/64832) | 0 条评论 | 1 👍

为跨多个会话和贡献者使用 Codex CLI 的团队提供共享任务上下文和用量可见性解决方案。

---

## 功能请求趋势

对议题和讨论的分析揭示了这些主要功能方向：

| 趋势 | 频率 | 关键证据 |
|-------|-----------|--------------|
| **撤销/恢复** | 高 | #9203 (509 👍)，会话恢复 PR |
| **多账户配置文件** | 中 | 讨论 #63399，认证相关议题 |
| **上下文管理** | 高 | #64264、#64787，上下文压缩议题 |
| **用量/速率限制透明度** | 高 | #58530、#60530、#61594 |
| **平台稳定性** | 高 | 跨 macOS、Windows 和 Linux 的多个 bug |
| **模型一致性** | 中 | #63466、#9372（行为回归） |
| **跨平台构建** | 中 | #64971 (iOS)，#30043（macOS 沙箱） |
| **团队协作** | 中 | #64832，多会话交接工具 |

---

## 开发者痛点

### 1. 无撤销功能导致数据丢失
最集中的抱怨。Codex 修改或删除未被 Git 跟踪的文件时没有恢复机制。开发者报告损失了数小时的工作进度。

### 2. 平台不稳定
macOS、Windows 和 Linux 上的频繁崩溃、启动失败和"遇到问题"错误削弱了用户对桌面体验的信任。版本特定的回归问题表明发布前测试不足。

### 3. 用量限制不透明
配额快速消耗而没有清晰的归因或细分，使开发者无法优化工作流程或预测可用性。

### 4. 沙箱限制
macOS 沙箱中 GUI 应用崩溃（#30043）和审批选择器回归（#64084）阻止开发者在 Codex 中完成真实的开发任务。

### 5. 模型不一致
GPT-6.2 回归（#63466）导致之前正常工作的应用失败，造成调试挑战，因为开发者无法区分代码问题和模型行为变更。

### 6. 会话持久性
云端会话恢复失败、已归档聊天损坏（#56642）和上下文压缩问题（#59866）中断了长时间运行的开发工作流程。

### 7. 认证复杂性
Windows 认证错误（#59410）、令牌预算不匹配（#64838）和代理认证问题（#64942）表明认证层持续存在摩擦。

---

**日报结束**

*数据来源：github.com/openai/codex，截至 2026-12-01*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all English text to Simplified Chinese
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, code references, version tags, etc. as-is
4. Use natural technical Chinese, appropriate for a Chinese developer newsletter
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

**Title:** Gemini CLI 社区日报

**Date:** 2026-12-01
**Repository:** google-gemini/gemini-cli (keep as-is)

Let me work through each section carefully, maintaining the table formatting and structure.

Key technical terms to translate appropriately:
- "digest" → 日报/简报
- "Highlights" → 今日要点
- "Releases" → 版本动态
- "Hot Issues" → 热门 issue
- "Key PR Progress" → 重要 PR 进展
- "Hot Discussions" → 热门讨论
- "Feature Request Trends" → 功能需求趋势
- "Developer Pain Points" → 开发者痛点
- "Nightly builds" → 夜间构建版本
- "release cadence" → 发布节奏
- "agent reliability" → Agent 可靠性
- "subagent hangs" → 子 Agent 挂起
- "security hardening" → 安全加固
- "token exfiltration" → Token 泄露
- "YOLO mode" → Keep as-is (it's a config name)
- "bypass" → 绕过
- "sandboxing" → 沙箱隔离
- "allowlist" → 白名单
- "path traversal" → 路径遍历
- "structured content" → 结构化内容
- "regression tests" → 回归测试
- "quote" (in programming context) → 转义/加引号


- "backgrounding" → 后台化
- "Epic" → (keep as-is, common agile term)
- "firehose reads" → 大水漫灌式读取
- "traction visibility" → 轨迹可见性
- "persistent mode" → 持久模式
- "approval-mode" → (config, keep as-is)

Now I'll translate the full report section by section, maintaining all formatting and technical accuracy.
</think>


# Gemini CLI 社区日报

**日期：** 2026-12-01
**仓库：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. 今日要点

项目连续发布两个夜间构建版本（v0.73.0），保持快速迭代节奏。当前焦点集中在 Agent 可靠性问题上——多个 P1 缺陷涉及子 Agent 挂起、恢复失败，以及 Browser Agent 在 Wayland 环境下的崩溃。安全加固是本轮迭代的重要主题：MCP Token 泄露风险修复、A2A 服务认证绕过修补，以及 YOLO 模式下文件安全检查绕过修复均已合入。

---

## 2. 版本动态

| 版本 | 概要 |
|---------|---------|
| **v0.73.0-nightly.20261201.g60f8082b1** | 最新夜间构建版本；CI 自动完成版本号递增 |
| **v0.73.0-nightly.20261130.g60f8082b1** | 前一夜间构建版本；包含 v0.71.0 变更日志、版本递增及 IDE CLI 引号转义修复 |

完整变更日志：https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261130.g60f8082b1...v0.73.0-nightly.20261201.g60f8082b1

---

## 3. 热门 Issue

| # | 标题 | 优先级 | 评论数 | 重要性说明 |
|---|-------|----------|----------|----------------|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | 子 Agent 在 MAX_TURNS 后恢复，错误报告为 GOAL 成功 | P1 | 14 | 子 Agent 在达到轮次上限时静默失败，却报告成功——导致代码库调研工作流中出现隐藏的中断。 |
| [#30494](https://github.com/google-gemini/gemini-cli/issues/30494) | 执行优先验证、可移植项目快照与移动端桥接 | — | 11 | 功能提案涵盖已验证代码生成、项目快照及移动端/Termux 支持——反映出对生产级工作流的需求。 |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | 基于模型 bash 亲和性的零依赖操作系统级沙箱隔离 | P2 | 9 | 提议利用 Gemini 3 原生 bash 能力结合沙箱实现更安全的 Agent 执行——涉及核心安全架构。 |
| [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) | 通用 Agent 无限期挂起 | P1 | 8 | 阻塞性问题：部署通用 Agent 导致永久挂起，仅禁用子 Agent 委派才能解决。 |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | 评估 AST 感知文件读取、搜索和映射能力 | P2 | 7 | 追踪是否可借助 AST 感知工具减少 Token 浪费并提升精准代码导航——对效率影响重大。 |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | Gemini 未能充分利用 skills 和子 Agent | P2 | 7 | 自定义 skills（git、gradle）除非显式提示否则不会被使用——限制了自动化对开发工作流的价值。 |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | Browser Agent 韧性：会话接管与锁恢复 | P3 | 6 | 提议持久模式下对锁定的浏览器配置改用优雅恢复而非快速失败——改善长时间会话的用户体验。 |
| [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) | Browser Agent 忽略 settings.json 覆盖配置 | P2 | 5 | maxTurns 等设置在 Browser Agent 中被静默忽略——破坏了预期的配置行为。 |
| [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) | ~/.gemini/agents/ 下 filename.md 符号链接未被识别 | P2 | 5 | 符号链接的 Agent 文件被静默忽略，破坏了常见的 Agent 管理组织方式。 |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | Browser 子 Agent 在 Wayland 下失败 | P1 | 4 | 在 Wayland 环境下可复现的失败限制了 Linux 桌面用户对 CLI 的使用。 |

---

## 4. 重要 PR 进展

| # | 标题 | 领域 | 规模 | 状态 | 重要性 |
|---|-------|------|------|--------|--------------|
| [#30552](https://github.com/google-gemini/gemini-cli/pull/30552) | fix(core): 在 YOLO 模式下污染检查和构建文件检查中尊重 active YOLO 设置 | 安全 | L | OPEN | 修复了 YOLO 模式（`--approval-mode`）跳过关键文件安全检查的安全漏洞——取代了此前被阻塞的 PR。 |
| [#30417](https://github.com/google-gemini/gemini-cli/pull/30417) | fix(a2a-server): 强制 HTTP 认证、强化 createTask 信任校验、防止 restore 路径遍历 | 安全 | L | OPEN | 修补三个漏洞：硬编码凭证、缺失认证强制执行、restore 操作中的路径遍历。 |
| [#30456](https://github.com/google-gemini/gemini-cli/pull/30456) | fix(mcp): 通过主机白名单限制 SA 模拟 Token 的接收方 | 安全 | L | OPEN | 通过验证接收方 URL 是否在白名单中，防止服务账号 Token 被泄露至外部。 |
| [#30415](https://github.com/google-gemini/gemini-cli/pull/30415) | fix(core): 为 Web 搜索添加超时限制，abort 时停止重试 | Agent | L | OPEN | 解决无限 Web 搜索重试导致的挂起问题；是保持 Agent 响应性的关键。 |
| [#30459](https://github.com/google-gemini/gemini-cli/pull/30459) | fix(extensions): 为 simple-git 不安全配置标志添加回归测试 | 扩展 | M | OPEN | 为 #30441 中 git 扩展配置漏洞修复补充测试覆盖。 |
| [#30557](https://github.com/google-gemini/gemini-cli/pull/30557) | fix(core): 后台化 shell 时包含有界初始输出和工具提示 | 核心 | M | OPEN | 修复 shell 命令后台化时的隐藏输出问题；可通过 Ctrl+B 暴露已捕获的输出。 |
| [#30390](https://github.com/google-gemini/gemini-cli/pull/30390) | fix(core): 在 Windows 上为 cmd.exe 转义 IDE CLI 命令路径 | 核心 | M | CLOSED | 解决 VS Code 安装路径包含空格时 Windows 上 `/ide install` 失败的问题。 |
| [#30312](https://github.com/google-gemini/gemini-cli/pull/30312) | fix(core): 准确描述所选 Windows shell | 核心 | M | CLOSED | 修复 Windows PowerShell 5.1 与其他 shell 的描述误导问题。 |
| [#30554](https://github.com/google-gemini/gemini-cli/pull/30554) | fix(core): 在 MCP 工具结果中保留 structuredContent | 核心 | M | OPEN | 保留 MCP 2025-06-18 结构化内容载荷而非丢弃——提升工具结果保真度。 |
| [#30538](https://github.com/google-gemini/gemini-cli/pull/30538) | fix(core): 加载符号链接的 .md 文件作为 Agent | 核心 | M | OPEN | 使 `~/.gemini/agents/` 下的符号链接 Agent 文件可被识别——解决 #20079。 |

---

## 5. 热门讨论

*（源数据中未提供讨论数据）*

---

## 6. 功能需求趋势

对 Open Issue 的分析揭示了社区请求中的反复出现的主题：

| 主题 | 证据 | 优先级 |
|-------|----------|----------|
| **Agent 可靠性与恢复** | 子 Agent 挂起（#21409）、MAX_TURNS 误报（#22323）、get-shit-done 输出时崩溃（#22186） | 紧急 |
| **子 Agent 智能化** | Skills/子 Agent 利用不足（#21968）、符号链接支持（#20079）、轨迹可见性（#22598） | 高 |
| **Browser Agent 改进** | Wayland 失败（#21983）、settings.json 被忽略（#22267）、会话锁恢复（#22232） | 中高 |
| **执行验证** | 带沙箱检查的执行优先模式（#30494）、AST 感知读取（#22745、#22747） | 高 |
| **安全加固** | OS 沙箱隔离（#19873）、Token 泄露防护（#30456）、YOLO 模式绕过（#30552） | 紧急 |
| **Token/上下文优化** | 精准提取（#19561）、AST 感知 grep（#22747）、减少大水漫灌式读取 | 中 |
| **移动端与跨平台** | Termux/移动端桥接（#30494）、Wayland 支持（#21983）、Windows shell 准确性（#30312） | 中 |
| **持久化任务追踪** | 基于文件的任务追踪（#18836）、工作区作用域策略（#18397） | 中低 |

---

## 7. 开发者痛点

| 痛点 | 频率 | 代表性 Issue |
|------------|-----------|----------------------|
| **Agent 挂起/死循环** | 高 | #21409、#30415、#29594（Web 搜索挂起） |
| **子 Agent 行为不透明** | 高 | #22323、#21763、#22598 |
| **配置不生效** | 中高 | #22267（settings.json）、#30238（模型别名） |
| **符号链接处理异常** | 中 | #20079、#30538 |
| **Browser Agent 不稳定** | 中 | #21983（Wayland）、#22232（会话锁） |
| **Token/上下文膨胀** | 中 | #19561、#22745 |
| **Git 扩展失败** | 中 | #30416（不安全配置路径） |
| **Windows 含空格路径上 IDE 安装失败** | 中低 | #30390 |

---

**页脚：** 本日报根据 GitHub Issue/PR 活动自动生成。实时动态请关注仓库 https://github.com/google-gemini/gemini-cli。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the markdown structure
2. Keep URLs, link targets, code spans, numbers, dates, project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
3. Keep issue/PR references as-is
4. Use natural technical Chinese register - not literal word-for-word
5. Output ONLY the translation, no preamble or explanation, no markdown fences

Let me carefully translate this content section by section.

The report is about GitHub Copilot CLI community digest. I'll translate the headings, body text, tables, etc. into Chinese while maintaining the exact markdown structure.
</think>


# GitHub Copilot CLI 社区简报

**日期：** 2026-12-01  
**来源：** [github.com/github/copilot-cli](https://github.com/github/copilot-cli)

---

## 1. 今日要点

最新版本 **v1.0.118-3** 引入了更清晰的会话视图，将工具调用的执行过程折叠为单行显示，显著提升了复杂多工具场景下的可读性。本周热门问题包括一个权限漏洞（允许静默执行破坏性 git 操作）、Google Workspace 和 Microsoft Entra 集成的 OAuth 认证失败，以及反复出现的 MCP 重连通知轰炸问题。

---

## 2. 版本发布

### v1.0.118-3 (2026-12-01)

| 变更类型 | 描述 |
|-------------|-------------|
| **新增** | 默认启用简洁会话视图：每次工具调用执行链现在会折叠为单行展示。使用 `Ctrl+O` 循环切换折叠、分组和详细三种视图模式。新增 `/settings timelineExpansion` 配置项控制默认行为。 |
| **新增** | SDK 会话新增选项，可排除会话自有扩展（session-owned extensions），同时保留其他扩展来源。 |

---

## 3. 热门 Issues

### 认证与 OAuth 故障

| # | 问题 | 提交者 | 👍 | 影响说明 |
|---|-------|--------|----|----------------|
| **#4606** | [Google Workspace MCP OAuth 在 accounts.google.com 带尾部斜杠的 issuer 上匹配失败](https://github.com/github/copilot-cli/issues/4606) | kimyu-ng | 3 | 原生 HTTP MCP 认证在浏览器流程启动前就已失败。所有依赖 MCP 集成的 Google Workspace 用户均受影响。 |
| **#5611** | [macOS 上 Microsoft Entra 登录窗口忽略键盘输入](https://github.com/github/copilot-cli/issues/5611) | rmarable-inventivapharma | 0 | **v1.0.117 回归问题**——用户无法在 Entra 登录对话框中输入或粘贴内容，导致组织认证流程完全阻塞。 |
| **#5366** | [远程 MCP OAuth token 过期后无法恢复](https://github.com/github/copilot-cli/issues/5366) | vikramgorla | 0 | Token 过期后，`mcp.list` 仍显示"已连接"状态，但实际调用失败。唯一恢复方式是 `restartServer`，不适合长时间运行的会话。 |

### MCP 协议与连接稳定性

| # | 问题 | 提交者 | 👍 | 影响说明 |
|---|-------|--------|----|----------------|
| **#4907** | [周期性 MCP 重连通知轰炸会话历史](https://github.com/github/copilot-cli/issues/4907) | grantborthwick | 0 | 空闲会话反复追加连接生命周期消息，导致历史记录无法使用，必须手动清理。 |
| **#5034** | [新增设置项以隐藏冗长的 MCP 状态通知](https://github.com/github/copilot-cli/issues/5034) | smritiy | 1 | 用户希望通过 `mcp.showStatusNotifications: false` 精细控制 MCP 连接/断开提醒。 |
| **#4935** | [Slack MCP 集成申请超出必要范围的权限集](https://github.com/github/copilot-cli/issues/4935) | rradillen | 4 | 即使只暴露读取类工具，OAuth 请求仍包含写入权限（chat:write、files:write 等），引发安全顾虑。 |
| **#4818** | [执行 /clear 后远程/HTTP MCP 服务器陷入"failed"状态](https://github.com/github/copilot-cli/issues/4818) | JensEggers | 0 | MCP 连接在会话交接时被断开且无法恢复，影响 Atlassian 等 HTTP 协议集成。 |

### UI/UX 与键盘交互

| # | 问题 | 提交者 | 👍 | 影响说明 |
|---|-------|--------|----|----------------|
| **#1481** | [SHIFT+ENTER 执行提示而非插入换行符](https://github.com/github/copilot-cli/issues/1481) | mithunshanbhag | 19 | **长期未解决的 bug（2026年2月）。** SHIFT+ENTER 是通用的聊天换行约定；当前行为迫使用户必须记住 CTRL+ENTER，导致频繁误触发提示执行。 |
| **#5624** | [无法选中最左侧文本；调整分隔条时产生干扰](https://github.com/github/copilot-cli/issues/5624) | zachbryant | 0 | 回归问题：会话列表面板的分隔条阻挡了左边缘的文本选择区域。 |

### 上下文与推理模型

| # | 问题 | 提交者 | 👍 | 影响说明 |
|---|-------|--------|----|----------------|
| **#5607** | [推理模型在窗口 30-40% 处即触发压缩](https://github.com/github/copilot-cli/issues/5607) | felipecrs | 0 | 上下文估算错误地将历史推理 token 计入总量，导致 107 分钟内触发 19 次压缩，会话性能严重下降。 |
| **#1504** | [新增自定义主题支持](https://github.com/github/copilot-cli/issues/1504) | logar16 | 26 | **得票最高的特性请求。** 用户希望支持通过 `/theme` 命令加载可分享的自定义主题，主题以 JSON 文件格式定义。 |

### 安全与权限

| # | 问题 | 提交者 | 👍 | 影响说明 |
|---|-------|--------|----|----------------|
| **#4156** | [破坏性 git 分支删除操作被错误分类，无需申请权限即可执行](https://github.com/github/copilot-cli/issues/4156) | toms-g2 | 0 | **关键漏洞：** `git push --delete` 会提示申请权限，但 `git branch -D` 却静默执行。导致用户不知情的情况下执行破坏性操作。 |

---

## 4. 关键 PR 进展

过去 24 小时内无任何 Pull Request 更新。开发团队当前聚焦于 issue 分流及 v1.0.118-3 版本的发布工作。

---

## 5. 特性需求趋势

基于 issue 分析，社区需求最集中的方向如下：

| 类别 | 相关 Issue 数 | 典型案例 |
|----------|----------|----------|
| **MCP 改进** | 7+ 个 | 冗长通知抑制 (#5034)、权限范围精简 (#4935)、Token 刷新处理 (#5366)、重连可靠性 (#4907, #4818) |
| **自定义与主题** | 2+ 个 | 自定义主题支持 (#1504)、键盘快捷键灵活性 (#1481) |
| **平台可靠性** | 4+ 个 | macOS Entra 认证 (#5611)、Windows AppContainer 沙箱 (#5623)、iTerm2 粘贴 (#4296)、Windows 插件钩子 (#5621) |
| **上下文管理** | 2+ 个 | 推理 token 计算修复 (#5607)、会话压缩控制 (#5607)、技能目录截断警告 (#5488) |
| **权限与安全** | 3+ 个 | 破坏性 git 操作分类 (#4156)、沙箱凭证证书合规 (#5619)、插件钩子强制执行 (#5615) |
| **非交互模式** | 2+ 个 | 编辑工具纳入无头模式 (#5620)、截断技能的警告提示 (#5488) |

---

## 6. 开发者痛点

### 高频痛点

1. **MCP 连接不稳定** — 重连风暴、通知轰炸、空闲后恢复失败等问题使得长时间运行的 MCP 集成会话不可靠。

2. **认证流程阻断** — Google OAuth issuer 匹配问题和 macOS 上 Microsoft Entra 键盘输入失效阻断了企业用户的工作流。

3. **权限判定不一致** — `git branch -D` 等破坏性操作绕过权限提示，存在安全隐患。`--allow-tool` 模式映射的文档说明也不够清晰。

4. **平台回归问题累积** — Windows 插件钩子自 1.0.114 起失效、iTerm2 粘贴异常、Windows AppContainer 沙箱故障，平台覆盖的差距正在扩大。

5. **推理模型上下文浪费** — BYOK 推理模型因 token 计数不准确而频繁触发压缩，迫使开发者频繁重启会话。

6. **SDK 会话配置漂移** — `sandbox`、`disabledSkills` 等设置对 SDK 会话和中途变更不生效，削弱了自设防护的有效性。

---

*简报数据来源于公开的 GitHub Copilot CLI 仓库。所有 issue 链接指向：https://github.com/github/copilot-cli/issues/*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate this carefully, maintaining the technical accuracy and natural Chinese flow.

Key terms to translate consistently:
- OpenCode - OpenCode
- free tier - 免费版/免费套餐
- community digest - 社区周刊/社区速递
- issues - Issue
- pull requests / PRs - PR
- hot issues - 热门 Issue
- releases - 版本发布
- feature request - 功能请求
- bug - Bug
- workspace - 工作区
- shell - Shell
- sandboxing - 沙箱化
- terminal - 终端
- UI/UX - UI/UX
- API - API
- PTY - PTY (pseudo terminal)
- MCP - MCP
- ACP - ACP
- TUI - TUI
- Windows - Windows
- macOS - macOS
- Linux - Linux

Let me translate section by section:

**Title**: OpenCode 社区周刊 — 2026-12-01

**Today's Highlights**: 今日要闻

**Releases**: 版本发布

**Hot Issues**: 热门 Issue

**Key PR Progress**: 重要 PR 进展

**Feature Request Trends**: 功能需求趋势

**Developer Pain Points**: 开发者痛点

Let me go through the full translation carefully...
</think>


# OpenCode 社区周刊 — 2026-12-01

## 今日要闻

社区持续关注**免费版用户体验问题**，围绕这一核心议题的追踪 Issue 已积累 429 条评论。影响 ChatGPT 订阅共享检测和 MCP 服务器可靠性的平台集成 Bug 也引发了广泛讨论。在 PR 侧，TUI 合成器、终端管理和桌面会话处理的多项优化表明核心用户体验仍在持续投入。

---

## 版本发布

过去 24 小时内无新版本发布。

---

## 热门 Issue

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387)** — 免费版问题汇总：必读，发帖前请先阅读本帖  
   **429 条评论** | 🔥 紧急  
   汇总免费版问题的追踪 Issue 仍是仓库中互动量最高的条目。报告涵盖 `Free usage exceeded` 错误、计时器重置失效以及 OpenCode Desktop 兼容性问题。高评论量表明该问题影响了大量用户群体。

2. **[#62529](https://github.com/anomalyco/opencode/issues/62529)** — OpenCode 2.2.5 中即使 ChatGPT 套餐尚有余额也报订阅共享限额错误  
   **19 条评论** | 👍 10  
   macOS 用户在 ChatGPT 使用页面显示仍有大量余额的情况下，却遇到 `subscription_sharing_usage_limit_exceeded` 错误。这指向 OpenCode 的套餐额度检测逻辑与 OpenAI API 的执行机制之间存在偏差。

3. **[#52266](https://github.com/anomalyco/opencode/issues/52266)** — Windows：每次生成的控制台进程都会闪烁黑色窗口（git.exe 约每秒一次）  
   **14 条评论** | 👍 8  
   一个长期存在的 Windows UX 问题：生成的控制台进程会创建可见窗口，因为生成时未传入 `CREATE_NO_WINDOW` 标志。git.exe 是最具干扰力的元凶，每秒约闪烁一次。

4. **[#55378](https://github.com/anomalyco/opencode/issues/55378)** — 助手回合仅以 reasoning 结尾（无文本、无工具调用、finish 为 "stop"）时静默终止 agent  
   **16 条评论** | 👍 4  
   当 LLM 响应以 `finish_reason: stop` 结束，但仅包含 reasoning 内容而没有可见文本或工具调用时，agent 会意外停止。OpenCode 1 中的此回归问题在 v2 中仍未解决。

5. **[#52965](https://github.com/anomalyco/opencode/issues/52965)** — 单个 opencode 进程下 MCP 服务器重复累积（5× mcp-reva，约 6GB 内存）  
   **7 条评论** | 👍 1  
   在 Windows 上，单个 opencode 会话可能累积 5 个以上重复的 MCP 服务器进程（每个 400MB–1.2GB），加上数十个孤立的 node.exe 和 pysemgrep.exe 实例。总计可达约 110 个进程和 6.3GB 内存。

6. **[#48411](https://github.com/anomalyco/opencode/issues/48411)** — 更完善的执行权限和沙箱机制  
   **20 条评论** | 👍 7  
   一项功能请求，旨在改进 OpenCode 的执行控制机制，涵盖三个方面：使权限模式更易于访问、增强代码执行的沙箱隔离、以及提供网络访问和文件系统操作的细粒度控制。

7. **[#56292](https://github.com/anomalyco/opencode/issues/56292)** — shell：Windows 上 PowerShell 输出中所有非 ASCII 字符显示为 U+FFFD  
   **5 条评论** | 👍 4  
   PowerShell 输出中的非 ASCII 文本（包括重音拉丁字符如 á、é、í、ó、ú、ñ）被替换字符 � 替代。这影响了所有使用扩展拉丁字符集的 Windows 区域设置。

8. **[#60268](https://github.com/anomalyco/opencode/issues/60268)** — tui：跨读取拆分的转义序列被输入到提示符中（鼠标报告、PageUp）  
   **9 条评论**  
   当终端转义序列以分片读取方式到达时，前导的 `ESC` 字节被当作独立按键处理，其余部分以字面文本形式出现在输入中。这会破坏提示符并产生乱码输入。

9. **[#28191](https://github.com/anomalyco/opencode/issues/28191)** — TUI 权限确认弹窗 — 可配置的默认高度和展开状态  
   **14 条评论** | 👍 2  
   用户请求在 `tui.json` 中添加配置选项，以控制权限/审批弹窗面板的最大高度和初始展开状态。当前硬编码为 15 行且始终从收起状态开始。

10. **[#56976](https://github.com/anomalyco/opencode/issues/56976)** — Linux 上 Shift+Alt 使 IDE OpenCode 窗口失去焦点  
    **5 条评论**  
    按下 Shift+Alt（Linux 上常用于键盘布局切换）会导致 OpenCode 丢失窗口焦点，打断工作流程。Alt+Shift 则正常工作，表明存在按键顺序敏感性。

---

## 重要 PR 进展

1. **[#67503](https://github.com/anomalyco/opencode/pull/67503)** — `fix(cli-rs): keep long subagent rows off the status and stop the hover cursor flickering`  
   修复了 composer 面板溢出问题：过长的 subagent 和 shell 行未被截断，直接延伸到了状态栏。同时修复了悬停交互时光标闪烁的问题。

2. **[#67506](https://github.com/anomalyco/opencode/pull/67506)** — `fix(cli-rs): don't scroll the tab rail when its tabs fit`  
   纵向标签栏现在会尊重视口边界，仅在内容实际溢出时才滚动，而非总是响应鼠标滚轮输入。

3. **[#67505](https://github.com/anomalyco/opencode/pull/67505)** — `fix(session-ui): show browser note selectors instead of repeating 'Browser annotation'`  
   修复了一个 UI 不一致问题：浏览器标注在每个拾取元素旁都重复显示 "Browser annotation"。

4. **[#66859](https://github.com/anomalyco/opencode/pull/66859)** — `fix(core): require edit permission for worktree_create`  
   修复了一个权限不一致问题：`worktree_create` 在 Plan 模式下能完整运行，而 `worktree_remove` 则正确地因 `Permission denied: edit` 而被拒绝。

5. **[#67312](https://github.com/anomalyco/opencode/pull/67312)** — `feat(tui): expose close_terminal over client MCP`  
   通过 MCP 暴露 `close_terminal` 工具，完成了终端管理循环，与现有的 `tui.open_terminal` 和 `tui.write_terminal` 形成配套。

6. **[#67502](https://github.com/anomalyco/opencode/pull/67502)** — `refactor(core): skip remote stat inside cwd and simplify environment and workspace`  
   消除了远程工作区内冗余的远程 `stat` RPC 调用，并简化了 `FileAccess`、`EnvironmentHost` 和 `Workspace` 的内部实现。

7. **[#67501](https://github.com/anomalyco/opencode/pull/67501)** — `refactor(core,server,sdk): simplify workerd host, sqlite adapter, and core build externals`  
   重构了 workerd SDK host、Durable Object SQLite adapter 和核心构建器 externals，同时保持所有公共 SDK 入口点的向后兼容。

8. **[#67499](https://github.com/anomalyco/opencode/pull/67499)** — `feat(app): close pinned tabs from their right-click menu`  
   为固定标签页的右键菜单补全了直接关闭的功能，无需先执行取消固定操作。

9. **[#67498](https://github.com/anomalyco/opencode/pull/67498)** — `feat(app): resize chat list and code blocks`  
   将 UI 调整大小的功能从免费版限制修复中剥离出来，以便独立审查。包含 21 个文件变更，新增 1028 行。

10. **[#62043](https://github.com/anomalyco/opencode/pull/62043)** — `fix(tui): auto-approve background tab permissions`  
    将自动权限审批逻辑从 TUI 层移出，为后台标签页权限工作流提供了更清晰的实现。

---

## 功能需求趋势

对近期 Issue 和 Discussion 的分析揭示了以下高需求的功能方向：

| 类别 | 热门需求 |
|----------|-------------|
| **桌面端 UX** | 按项目自动分组会话标签页 ([#44589](https://github.com/anomalyco/opencode/issues/44589))、深度链接直接打开指定会话 ([#44167](https://github.com/anomalyco/opencode/issues/44167))、可调整大小的会话列表和代码块 ([#67498](https://github.com/anomalyco/opencode/pull/67498)) |
| **MCP 集成** | MCP 工具执行的更佳沙箱隔离 ([#48411](https://github.com/anomalyco/opencode/issues/48411))、后台 Shell 命令的结构化生命周期通知 ([#67491](https://github.com/anomalyco/opencode/issues/67491))、会话启动时的上下文窗口报告 ([#66734](https://github.com/anomalyco/opencode/issues/66734)) |
| **TUI 定制** | 可配置的权限弹窗高度和展开状态 ([#28191](https://github.com/anomalyco/opencode/issues/28191))、后台标签页权限自动审批 ([#62043](https://github.com/anomalyco/opencode/pull/62043)) |
| ** Provider 灵活性** | 通过 ACP 运行时内置 Antigravity Provider ([#65419](https://github.com/anomalyco/opencode/issues/65419))、改进的 Copilot 响应处理 ([#66043](https://github.com/anomalyco/opencode/pull/66043)) |
| **移动端** | iOS：在同一个「最近」列表中显示所有配对服务器的会话 ([#65815](https://github.com/anomalyco/opencode/issues/65815)) |

---

## 开发者痛点

以下反复出现的问题代表了 OpenCode 用户面临的最大障碍：

1. **免费版稳定性问题** — 免费版对许多用户来说实际上无法使用，配额重置失败且错误信息缺乏指导意义。这是社区不满的最大单一来源。

2. **平台集成故障** — ChatGPT 订阅共享检测失效，导致虚假的使用限额错误。MCP 服务器注册在跨平台场景下不可靠。

3. **资源泄漏** — 重复的 MCP 服务器进程随时间累积，消耗数 GB 内存。过时的 Copilot 响应 ID 被回放，导致意外行为。

4. **Windows 体验差距** — 控制台窗口闪烁、PowerShell 输出中的非 ASCII 字符损坏、以及焦点管理问题导致 Windows 体验明显不如 macOS/Linux。

5. **TUI 输入处理** — 转义序列分片导致字面字符出现在提示符中。鼠标滚轮始终滚动 composer 而非尊重指针位置。Hook 设置的权限弹窗消息未被渲染。

6. **Shell/PTY 可靠性** — Linux 上 PTY 请求超时但命令仍在运行，管道文件描述符在守护进程中累积。后台 Shell 命令的生命周期对 ACP 不可见。

7. **权限模型混乱** — 操作间的权限执行不一致（例如 `worktree_create` vs. `worktree_remove`）产生意外的权限错误。TUI 权限弹窗具有用户无法定制的硬编码行为。

---

*周刊数据来源：[anomalyco/opencode](https://github.com/anomalyco/opencode) GitHub 仓库 — 2026-12-01*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly
3. Keep URLs, links, code, numbers, dates, project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
4. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate this section by section, maintaining the structure and making it read naturally in Chinese.

Let me go through it carefully:

---

# Pi 社区日报 — 2026-12-01

## 今日要点

`cross-spawn` 依赖项中发现了严重安全漏洞（GHSA-GHV9-86VM-4V8M），两个并发 PR（#12722、#12729）同时进行了修复。除了安全补丁外，社区还在积极解决 Windows 特有的终端问题——包括 Git Bash 命令截断、进程树终止失败，以及 shifted/CSI-u 按键的输入处理——体现了对 Windows 开发者体验的持续投入。值得关注的功能工作包括结构化 Provider 错误元数据保留（#11071）和 OpenCode Go 决策模型集成（#12484）。

---

## 发版动态

过去 24 小时内无新版本发布。

---

## 热门 Issue

**1. [大会话记录每帧都重新渲染 — 全屏；每次调整窗口大小都会重新发送整个会话记录](https://github.com/earendil-works/pi/issues/9549)** (21 条评论)  
*状态：OPEN | 优先级：P0*  
在配备 2 个逻辑核心的 Windows 11 上，大会话记录场景导致每帧都进行完整重渲染，每次调整窗口大小时都会重新发送整个会话记录，单核 CPU 满载。已确认是回归问题，使用 `pi -ne` 可稳定复现。报告者通过本地 pi agent 协作编写了 issue，表明这是一个深度诊断协作场景。

**社区影响：** 大对话历史用户面临严重性能下降。

**2. [OpenAI 登录失败，ChatGPT Business 可用但旧版 Codex 登录成功](https://github.com/earendil-works/pi/issues/10953)** (13 条评论)  
*状态：CLOSED | 结论：无操作*  
Pi 1.2.0 无法通过标准 OpenAI 订阅流程认证 ChatGPT Business 工作区，返回 `3p_delegated_access_policy_denied`。旧版"OpenAI Codex"选项使用相同凭证可成功登录。标记为无操作，指向上游或配置层面的根本原因。

**3. [ai：在 AssistantMessage 中保留结构化的 Provider 失败元数据](https://github.com/earendil-works/pi/issues/11071)** (9 条评论)  
*状态：OPEN*  
为终端错误事件和 `AssistantMessage` 提出共享的类型化契约，涵盖 HTTP 状态码、Provider 错误码和明确的可重试性。Cherry Studio Mobile 依赖此元数据进行重试逻辑。**社区影响：** 标准化跨 Provider 的错误处理，支持更健壮的客户端重试策略。

**4. [OpenAI 丢弃推理项目（prefix_mismatch）](https://github.com/earendil-works/pi/issues/12367)** (6 条评论)  
*状态：CLOSED*  
升级到 pi 1.6.0 后，用户观察到推理项目间歇性丢失，错误信息为 `OpenAI dropped 4 reasoning items: prefix_mismatch`。提供会话链接供复现。

**5. [codemode `only`：停用隐藏的直接工具时会重新声明它](https://github.com/earendil-works/pi/issues/11114)** (5 条评论)  
*状态：OPEN*  
使用 `codemode.mode: "only"` 时，停用直接工具会触发初始工具列表中的重新声明，导致提示缓存未命中。问题涉及 `prepareCodemodeLoadout` 和 `_installHiddenDeclarationsProjection` 使用过时的隐藏集过滤会话记录。**社区影响：** codemode 用户产生不必要的重复计算，性能下降。

**6. [gemini-4-neon 流式输出中途停止](https://github.com/earendil-works/pi/issues/12407)** (5 条评论)  
*状态：CLOSED*  
通过 OpenRouter 调用的 Gemini 4 在遇到 `MALFORMED_RESPONSE` 时中途停止。相关修复（#12622）扩展了重试逻辑到原生 `google-vertex` 和 `google-generative-ai` 端点。

**7. [为 deepseek-flash 启用对话中系统消息](https://github.com/earendil-works/pi/issues/12658)** (4 条评论)  
*状态：CLOSED*  
Pi 目前将对话中系统消息折叠到 deepseek-flash 的系统提示前缀中，导致指令变化时缓存前缀改变。修复将这些消息保留在原位置。

**8. [将机器写入的状态从 settings.json 移出到独立的状态文件](https://github.com/earendil-works/pi/issues/12158)** (4 条评论)  
*状态：OPEN | 👍: 4*  
建议将运行时状态（如 `lastChangelogVersion`、`deviceId`、`trackingId`）从 `settings.json` 分离到专用的 `state.json`，参照现有的 `auth.json` 模式。**社区影响：** 简化配置管理，降低用户误编辑机器管理键的风险。

**9. [Bedrock "令牌过多" 限制未自动重试](https://github.com/earendil-works/pi/issues/12573)** (2 条评论)  
*状态：OPEN*  
通过 Amazon Bedrock 的 Claude 请求失败并返回 `Throttling error: Too many tokens, please wait before trying again.`。与"请求过多"限制不同，此令牌限制不会自动重试。相关 PR（#12574）正在填补这一空白。

**10. [输入对话框和 /tree 搜索丢失 Shift 和 CSI-u 可打印键](https://github.com/earendil-works/pi/issues/12727)** (1 条评论)  
*状态：OPEN*  
在启用了 xterm `modifyOtherKeys` 的终端中（xterm、tmux、VSCode、GNOME Terminal、Apple Terminal），主编辑器中的 Shift 修饰可打印字符正常工作，但在输入对话框和搜索框中被静默丢弃。修复已在 PR #12728 中提供。

---

## 关键 PR 进展

**1. [fix(ai)：关闭共享 OAuth 回调服务器时清理剩余 socket](https://github.com/earendil-works/pi/pull/12725)**  
`startOAuthCallbackServer` 在回调响应中遗漏了 `connection: close`，导致预连接 socket 仍附加到已关闭的服务器。本 PR 确保正确的 socket 清理。

**2. [fix(tui)：在 @ 文件自动补全查询前用 -- 终止 fd 选项](https://github.com/earendil-works/pi/pull/12720)**  
修复 `@-test` 和 `@src/-config` 查询被解析为无效 `fd` 标志的问题，因为缺少 `--` 分隔符。

**3. [fix(tui,coding-agent)：在 Input 和 /tree 搜索中解码 Shift 和 CSI-u 可打印键](https://github.com/earendil-works/pi/pull/12728)**  
通过扩展 `decodePrintableKey()` 的覆盖范围，解决输入对话框按键丢失问题（#12727）。

**4. [fix(coding-agent)：将已在运行的运行中的提示入队](https://github.com/earendil-works/pi/pull/12708)**  
解决 #12186 — 空闲会话上的两个并发 `prompt()` 调用现在会排队而非同时触发运行。

**5. [fix(coding-agent)：在 Windows 上终止 bash 命令的完整进程树](https://github.com/earendil-works/pi/pull/11878)** （进行中）  
Windows 上的 `taskkill /T` 无法捕获孤立的子进程。本 PR 确保完整的进程树终止。

**6. [fix(env)：通过环境变量将 Windows bash 命令传递给守护进程 shell](https://github.com/earendil-works/pi/pull/12707)**  
通过环境变量传递命令来解决 Cygwin 运行时 8,186 字符参数截断和换行拆分问题。

**7. [fix(coding-agent)：通过环境变量传递 Windows bash 命令](https://github.com/earendil-works/pi/pull/12369)**  
关闭 #12340 — 解决 Windows 上的 Git Bash 命令截断问题。

**8. [fix(coding-agent)：清理并解释终端丢失时的退出行为](https://github.com/earendil-works/pi/pull/12701)**  
关闭 #12317 — 确保终端断开时的正确会话保存、扩展清理和子 agent 关闭。

**9. [fix(ai)：重试 Bedrock "令牌过多" 限制](https://github.com/earendil-works/pi/pull/12574)**  
将自动重试逻辑扩展到 Bedrock 令牌限制，与现有请求限制处理方式一致。

**10. [feat(mcp,coding-agent)：发布 mcp.json 的 JSON Schema](https://github.com/earendil-works/pi/pull/12706)**  
在 `https://pi.dev/schemas/mcp.schema.json` 发布 JSON Schema，完成 Pi 配置文件 schema 全覆盖。

---

## 功能需求趋势

1. **结构化错误元数据** — 多个需求（#11071、相关 issue）呼吁围绕 Provider 失败、HTTP 状态码和重试信号建立类型化契约，以实现健壮的客户端处理。

2. **Windows 开发者体验** — 一系列 issue（#12340、#12317、#12727、#12715、#12707、#12369、#11854）凸显了 Windows 上的痛点：bash 命令截断、进程终止、终端断开、输入处理和沙箱集成。

3. **模型目录同步** — Issue #12717 和 #12484 表明 Pi 的模型列表与上游 Provider（OpenCode Go、GitHub Copilot）之间存在漂移，呼吁建立自动同步机制。

4. **会话和状态管理** — 请求将机器写入的状态从 `settings.json` 分离（#12158）并修复压缩令牌估算问题（#12723、#12716）。

5. **流式输出和工具调用改进** — 请求改进 Google Vertex 上的流式工具参数处理（#12621）和 codemode 中解析错误报告（#12510）。

---

## 开发者痛点

1. **cross-spawn 严重安全漏洞**（GHSA-GHV9-86VM-4V8M）— `@earendil-works/pi-coding-agent` 和 `@earendil-works/pi-mcp` 均将 `cross-spawn` 固定在 7.0.6 版本，使 Windows 用户面临命令注入风险。需要立即升级到 7.1.x。

2. **Windows Git Bash 命令截断** — 长 RPC 命令（>8,186 字符）静默部分执行，返回成功退出码。虽然两个 PR 已解决，但这是 Windows 上的长期痛点。

3. **终端断开导致 Agent 终止** — 在 Windows 上，切换标签页、休眠/唤醒或 ConPTY 不稳定会触发 `EIO`/`EPIPE` 错误，立即终止 Agent，导致进行中的工作丢失。

4. **模型刷新数据陈旧** — 账户新获得的 GitHub Copilot 模型在 `pi update --models` 后仍然隐藏，原因是 `availableModelIds` 缓存陈旧。

5. **对话中系统消息处理问题** — DeepSeek Flash 用户在系统指令修改时遭遇缓存前缀变化，影响提示缓存效率。

6. **空推理块损坏** — 转发包含有效签名但为空 `thinking` 块的第三方代理会导致后续轮次的 Anthropic API 400 错误。

7. **模型切换后压缩令牌计算错误** — 从代理支持模型切换到更大上下文模型导致令牌高估，请求被拒绝。

---

*日报数据来源：[earendil-works/pi](https://github.com/earendil-works/pi) GitHub 数据 | 2026-12-01*</think>



</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese, maintaining all the formatting and technical terms exactly as specified. Let me translate this carefully, keeping the technical register appropriate for a Chinese developer audience.

Key things to remember:
- Keep all Markdown structure
- Keep URLs, numbers, version tags, issue numbers as-is
- Use natural technical Chinese
- No markdown fences around the output
- Preserve table alignment
- Keep bold/italic formatting
- Output only the translation

Let me translate section by section:

**Heading**: Qwen Code 社区日报 — 2026-12-01

**Section 1**: Today's Highlights → 今日要闻

**Section 2**: Releases → 版本发布

**Section 3**: Hot Issues → 热门 Issue

**Section 4**: Key PR Progress → 重要 PR 进展

**Section 5**: Feature Request Trends → 功能需求趋势

**Section 6**: Developer Pain Points → 开发者痛点

Let me work through the full translation now, ensuring natural Chinese technical language.
</think>


# Qwen Code 社区日报 — 2026-12-01

## 1. 今日要闻

Qwen Code 项目正在积极解决 CI 稳定性问题——Managed Agent 和 E2E 测试故障正在被逐一排查和修复。一个重要的基础设施改进正在进行中：将外部 GitHub Actions 固定到 commit SHA，提升供应链安全性。功能方面，Web Shell 持续获得 UI 优化——包括可点击的建议气泡、中文界面完善，以及运行中会话的 Generated UI 开关。

---

## 2. 版本发布

**v0.29.1-nightly.20261201.1948bd1f**（2026 年 12 月 1 日）
仅包含一项 CI 相关修复：修复了遗留转录渲染器请求通过代理、npm registry 镜像及缓存校验的路由问题。
- [Release 链接](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1-nightly.20261201.1948bd1f)

---

## 3. 热门 Issue

| # | Issue | 为何值得关注 | 评论数 |
|---|-------|----------------|----------|
| **#18342** | [Main CI failed: E2E Tests — 未识别到测试用例](https://github.com/QwenLM/qwen-code/issues/18342) | 活跃度最高的 Issue（152 条评论）——CI 检测机制存在漏洞，测试失败但自动化系统无法定位。紧急程度高，对可靠性影响大。 | 152 |
| **#18258** | [Managed Agent gate 失败 — HostedMonitorRunFaultGatesIT](https://github.com/QwenLM/qwen-code/issues/18258) | 79 条评论；指向托管故障门控测试在 MySQL/Java 21 环境下的不稳定问题——Managed Agent 核心稳定性隐患。 | 79 |
| **#18252** | [E2E 测试失败：cron-tools 注册问题](https://github.com/QwenLM/qwen-code/issues/18252) | 已 CLOSED——cron 工具注册回归问题，69 条评论。展示了高效的响应和处理速度。 | 69 |
| **#18264** | [Qwen Code CI — 未识别到测试用例](https://github.com/QwenLM/qwen-code/issues/18264) | 又一个 CI 检测漏洞（33 条评论），与 #18342 类似，但影响的是 Qwen Code 主 CI 流水线。 | 33 |
| **#18514** | [提案：Hosted Harness 拉取调度](https://github.com/QwenLM/qwen-code/issues/18514) | P2 功能：允许托管 Harness 实例通过外向 HTTP 长轮询拉取任务——重要的可扩展性设计方案。 | 20 |
| **#18781** | [Managed Agent gate：SessionRecoveryInitialStateTest 失败](https://github.com/QwenLM/qwen-code/issues/18781) | 13 条评论；会话恢复与绑定日志状态测试失败——影响会话生命周期管理的可靠性。 | 13 |
| **#15512** | [外部 Hosted Workspace profile（第二阶段）](https://github.com/QwenLM/qwen-code/issues/15512) | 路线图项目：支持在外部配置的工作节点上使用托管工具；继承前期阶段，影响多云部署场景。 | 9 |
| **#14019** | [Web Shell：完整的智能 UI](https://github.com/QwenLM/qwen-code/issues/14019) | 长期提案：实现完整的智能 UI 体验，包含交互式组件和可视化——而非仅展示代码片段。 | 9 |
| **#18694** | [MCP OAuth 登录失败：GitHub MCP 服务器](https://github.com/QwenLM/qwen-code/issues/18694) | P2 bug：DCR 重新发现时截断了遗留 issuer，导致 GitHub 官方远程 MCP 服务器（`api.githubcopilot.com/mcp/`）的 OAuth 认证失败。 | 4 |
| **#18841** | [Web Shell GFM 自动链接吞并 CJK 文本](https://github.com/QwenLM/qwen-code/issues/18841) | P3 bug：相邻的 CJK 文本被错误地吸收到 URL 链接中，导致链接失效。影响中文用户的本地化渲染。 | 3 |

---

## 4. 重要 PR 进展

| # | PR | 内容概要 |
|---|-----|---------|
| **#18849** | [feat(managed-agent): ACP v1 对话试点](https://github.com/QwenLM/qwen-code/pull/18849) | 引入 ACP v1（Agent Collaboration Protocol）对话试点——多 Agent 通信的关键一步。 |
| **#18856** | [feat(web-shell): 可点击的多选项后续建议气泡](https://github.com/QwenLM/qwen-code/pull/18856) | 通过 daemon/ACP follow-up 通道添加结构化可点击的后续建议气泡——直接提升交互体验。 |
| **#18818** | [feat(hooks): exec 形式运行带参数的命令钩子](https://github.com/QwenLM/qwen-code/pull/18818) | 支持命令钩子以显式参数列表执行，无需 shell 展开——更安全、更可预测的钩子行为。 |
| **#18820** | [feat(generated-ui): 将设置应用于运行中的会话](https://github.com/QwenLM/qwen-code/pull/18820) | Generated UI 开关现在可即时应用到运行中的会话，无需重建会话——运行时配置更灵活。 |
| **#18848** | [fix(web-shell): 超出预算的文本附件推迟为文件读取](https://github.com/QwenLM/qwen-code/pull/18848) | 当附件超出上下文预算时，发送文件引用而非完整文本，避免预算溢出——提升大文件处理能力。 |
| **#18846** | [ci: 将 release 和验证 actions 固定到 commit SHA](https://github.com/QwenLM/qwen-code/pull/18846) | 安全加固：将 54 个外部 action 引用固定到完整 commit SHA，包含 Rust 工具链 1.97.1。 |
| **#18709** | [feat(web-shell): 补全中文 UI 覆盖盲区](https://github.com/QwenLM/qwen-code/pull/18709) | 新增 8 处重新翻译和 3 处新增简体中文条目到 UI 目录——弥合 i18n 覆盖差距。 |
| **#18748** | [fix(core): 规范化 Gemini baseUrl 并提升裸工具媒体传递](https://github.com/QwenLM/qwen-code/pull/18748) | 修复三个 Gemini 传输 follow-up 问题，确保在传递给 `@google/genai` 前正确规范化 baseUrl。 |
| **#18851** | [feat(managed-agent): Spring Boot 消费者验收示例 + E2E 套件](https://github.com/QwenLM/qwen-code/pull/18851) | 为 Managed Agent starter 添加 Spring Boot 消费者示例，配合 Docker Compose E2E 验证——提升开发者入门体验。 |
| **#18847** | [fix(managed-agent): 固定定义、隔离共享工作区、MCP 关闭恢复](https://github.com/QwenLM/qwen-code/pull/18847) | 修复外部工作区扩展执行中的三个缺口，支持在外部工作节点上固定 Agent 定义和管理 MCP 服务器。 |

---

## 5. 功能需求趋势

综合 Issue 和 PR 中的需求，呈现出以下主导方向：

| 主题 | 详情 |
|-------|---------|
| **多 Agent 协作** | ACP v1 试点（#18849）、远程会话指示器（#18776）、团队 MCP 工具传播（#18795）——平台正在大力投入多 Agent 编排能力。 |
| **外部/自托管基础设施** | Hosted Harness 拉取调度（#18514）、外部工作区 profile（#15512、#18847）、外部工作节点上的固定 Agent 定义（#18844）——赋能部署灵活性，突破托管环境限制。 |
| **后台与定时自动化** | `/schedule` daemon 实现本地类 cron 定时任务（#6112）、多渠道投递目标（#18842）——用户对持续性、无人值守的任务执行需求强烈。 |
| **Web Shell UX 成熟化** | 智能 UI（#14019）、可点击建议气泡（#18856）、运行中会话的 Generated UI 开关（#18820）、CJK 链接渲染修复（#18841）——UI/UX 是高迭代频率领域。 |
| **安全与供应链** | Action SHA 固定（#18846）、PkgDiet 依赖守卫（#12572）、CVE 审计改进（#18397）——安全态势正成为越来越重要的优先级。 |

---

## 6. 开发者痛点

过去 24–48 小时内，以下问题出现频率最高：

| 痛点 | 证据 |
|------------|----------|
| **CI 不稳定与检测漏洞** | 多个 Issue（#18342、#18264、#18252、#18781）报告"未识别到测试用例"或 E2E/Managed Agent gate 随机失败——开发者对测试套件失去信任。 |
| **上下文预算管理** | 超预算文本附件引发问题（#18848）——处理大文件时超出限制，缺乏优雅降级方案。 |
| **MCP 集成体验粗糙** | GitHub MCP OAuth 认证失败（#18694）、进程内队友未收到 MCP 工具（#18795）——MCP 生态集成仍需打磨。 |
| **国际化覆盖盲区** | 中文 UI 翻译缺失（#18709）、CJK 自动链接 bug（#18841）——非英语开发者日常使用受阻。 |
| **Fork PR 审查可靠性** | Linux ECS 运行器上安全预检失败（#18812）——社区贡献者在审查自己 PR 时遇到障碍。 |
| **终端渲染回归** | 自 v0.29.0 起重复的工具调用行和多余空行（#18769）——TUI 输出质量可见性退化。 |

---

*日报数据来源：github.com/QwenLM/qwen-code，时间范围 2026-12-01。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*