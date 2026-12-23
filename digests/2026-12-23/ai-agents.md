# OpenClaw 生态日报 2026-12-23

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-23 02:50 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the content while preserving the Markdown structure
2. Use natural technical Chinese, not literal word-for-word translation
3. Keep URLs, code, numbers, version tags, etc. as-is
4. Keep issue/PR references and link text as-is
5. Output ONLY the translation, no preamble or explanation
6. No markdown fences around the whole output

Let me translate section by section:

**Title**: OpenClaw Project Digest — 2026-12-23

**Section 1**: Today's Overview
High activity, 500 issues and 500 PRs updated in 24 hours, 2 new releases, 3,088 commits, 2,221 PRs, 210 contributors. Community engagement intense.

**Section 2**: Releases
- v2026.12.21-beta.1: OpenClaw ID features, Side Chat
- v2026.12.18: 3,088 commits, 2,221 PRs, 210 contributors

**Section 3**: Project Progress
- Merged/Closed Activity (212 PRs)
- Table with categories
- Notable PRs

**Section 4**: Community Hot Topics
- Most Active Issues table

**Section 5**: Bugs & Stability
- P0-P1 Bugs table
- P2 Bugs table

**Section 6**: Feature Requests & Roadmap Signals
- High-Engagement Feature Requests table
- Roadmap signals

**Section 7**: User Feedback Summary
- Pain Points table
- Satisfaction Signals

**Section 8**: Backlog Watch
- Issues table
- PRs table

Let me translate this into natural technical Chinese.
</think>


# OpenClaw 项目日报 — 2026-12-23

## 1. 今日概况

OpenClaw 今日依然保持极高的活跃度——过去 24 小时内 **500 个 issue 和 500 个 PR 有所更新**。这种持续的高产出反映了社区的广泛参与和旺盛的开发动力。近期发布了两个新版本（v2026.12.18 稳定版及 v2026.12.21-beta.1），项目累计指标达到 **3,088 次提交、2,221 个 PR、210 位贡献者**。从开发吞吐量来看，项目运转健康，但 issue 区反映出几个持续性痛点：Gateway 的稳定性、会话状态管理，以及跨平台边界情况（Docker、Windows、macOS）的处理。多条 P0–P1 级别 bug 和功能 PR 同时需要维护者关注，资源协调压力不小。

---

## 2. 版本发布

### v2026.12.21-beta.1
**主要新功能：**
- **OpenClaw ID**：用户现可从 Control UI 选择加入 v2，升级远程访问时保留 claw 的地址，并将可读的恢复密钥保存到 1Password。（[#227612](https://github.com/openclaw/openclaw/issues/227612)、[#228979](https://github.com/openclaw/openclaw/issues/228979)、[#228982](https://github.com/openclaw/openclaw/issues/228982)、[#229753](https://github.com/openclaw/openclaw/issues/229753)）— 感谢 @jalehman。
- **Side Chat**：一种全新的对话模式，允许在主 agent 工作流旁边探索问题。

### v2026.12.18
**项目累计指标：**
- 3,088 次提交 · 2,221 个 PR 已合并 · 210 位贡献者

这似乎是目前的最新稳定版，详细发布说明和变更日志请参阅[官方文档](https://docs.openclaw.ai/releas)。

**提供的资料中未标注重大破坏性变更或迁移警告。**

---

## 3. 项目进展

### 已合并 / 已关闭的活跃度（212 个 PR 有更新）

日报数据中展示了 **30 个今日有推进的 PR**，主要围绕以下主题：

| 类别 | 数量（估算） | 代表性 PR |
|---|---|---|
| Bug 修复（用户体验摩擦） | ~12 个 | 端口冲突时给出建议（[#230924](https://github.com/openclaw/openclaw/pull/230924)）、Ctrl+C 退出窗口说明（[#230298](https://github.com/openclaw/openclaw/pull/230298)）、Node 更新时保留命令输出（[#230931](https://github.com/openclaw/openclaw/pull/230931)） |
| 渠道类修复 | ~5 个 | WhatsApp 删除联系人卡片处理（[#230923](https://github.com/openclaw/openclaw/pull/230923)）、Discord Token 错误提示（[#230925](https://github.com/openclaw/openclaw/pull/230925)）、Reef 审批后发送保留消息（[#230933](https://github.com/openclaw/openclaw/pull/230933)） |
| 平台 / 引导流程 | ~6 个 | Gateway 服务迁移到新版 Node（[#230921](https://github.com/openclaw/openclaw/pull/230921)）、引导成功时机（[#230620](https://github.com/openclaw/openclaw/pull/230620)）、插件缺失时给出安装提示（[#230927](https://github.com/openclaw/openclaw/pull/230927)） |
| 功能新增 | ~4 个 | 支持 Agent 监听本地 WAV/MP3 文件（[#230585](https://github.com/openclaw/openclaw/pull/230585)）、iOS 聊天壁纸（[#230917](https://github.com/openclaw/openclaw/pull/230917)）、Anthropic Messages 路由托管搜索（[#230825](https://github.com/openclaw/openclaw/pull/230825)） |
| 安全 / 执行策略 | 2 个 | 独立赋值和算术循环需审批（[#230900](https://github.com/openclaw/openclaw/pull/230900)）、Web 抓取后备方案选择（[#230911](https://github.com/openclaw/openclaw/pull/230911)） |

**今日推进显著的重点 PR：**
- [#230825](https://github.com/openclaw/openclaw/pull/230825) — *feat: use hosted web search on Anthropic Messages routes*（XL 规模，rating: 🐚 platinum hermit，等候维护者审视）
- [#230585](https://github.com/openclaw/openclaw/pull/230585) — *feat: let agents listen to local WAV and MP3 files*（XL 规模，涉及多 provider 扩展）
- [#229941](https://github.com/openclaw/openclaw/pull/229941) — *fix: run unused-skill cleanup on Codex only after 30 observed days*（rating: 🐚 platinum hermit，等候维护者审视）
- [#230899](https://github.com/openclaw/openclaw/pull/230899) — *fix: keep earlier chat messages available while history loads*（rating: 🐚 platinum hermit，等候维护者审视）
- [#228526](https://github.com/openclaw/openclaw/pull/228526) — *fix(install): reject overlapping local git and archive skill sources*（rating: 🐚 platinum hermit，防范数据丢失风险）

---

## 4. 社区热点话题

### 评论最活跃的 Issue（按评论数排序）

| # | Issue | 评论数 | 核心主题 |
|---|---|---|---|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update 导致 Gateway 激活过程中停止约 19 分钟 | **27** | Gateway 生命周期 / 更新可靠性 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载时在 Gateway 主线程重新复制所有包（卡顿 2.5–11.7 秒） | **18** | 性能回退（2026.12.1） |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) | 升级后 GitHub 发布失败：`verified_email_json` 列缺失 | **17** | Schema 迁移 Bug |
| [#190307](https://github.com/openclaw/openclaw/issues/190307) | Gateway 重启后大量 Agent 永久处于"降级"状态 | **17** | 会话恢复 / 接入超时 |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) | Gateway 启动的运行无法声明 NO_REPLY | **15** | 会话状态 / 轮次控制 |
| [#172031](https://github.com/openclaw/openclaw/issues/172031) | 延迟的 `modelPromptProjection` 使自定义上下文引擎接入失效 | **15** | 上下文引擎生命周期 |
| [#203582](https://github.com/openclaw/openclaw/issues/203582) | `chat.inject` 的 notes 永远无法到达 model | **13** | 消息注入盲区 |
| [#138260](https://github.com/openclaw/openclaw/issues/138260) | doctor `runtime-tool-schemas` 自检失败 | **11** | 诊断工具可靠性 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | 持久的 owner-native 执行溯源（用于安全中断恢复） | **11** | 外部控制中心集成 |

**潜在需求分析：**
- **更新可靠性**是反复出现的主题（#181662、#212040、#212874、#229544）—— 用户在 `npm update` 期间经历长时间停机或静默失败。
- **插件加载性能回退**（#211588）正在阻塞 macOS 上的生产用户。
- **会话状态完整性**问题占据榜首——上下文引擎接入、轮次所有权、恢复机制都出现了裂缝。
- 随着用户构建生产级部署，**外部监管器 / 控制中心**的集成需求（#181791、#152863）正在增长。

---

## 5. Bug 与稳定性

### P0–P1 级 Bug（严重 / 崩溃循环）

| # | Bug | 严重级别 | 平台 | 状态 | 是否有修复 PR？ |
|---|---|---|---|---|---|
| [#229992](https://github.com/openclaw/openclaw/issues/229992) | Docker Desktop bind mount 报告 `fsType: fakeowner` → SQLite WAL 回写被跳过 → SIGBUS + `openclaw.sqlite` 损坏 | **P0，🦞 diamond lobster** | macOS + Docker Desktop 2026.12.17 | 已关闭 | ✅ `clawsweeper:fix-shape-clear`、`clawsweeper:queueable-fix` |
| [#222571](https://github.com/openclaw/openclaw/issues/222571) | 所有非实时交互式运行（新 Agent、cron 任务、跨会话发送）的会话接入均失败——MCP 认证错误 | **P1，🦐 gold shrimp** | 全平台 | 待处理 | 暂无 |
| [#212156](https://github.com/openclaw/openclaw/issues/212156) | macOS 应用仪表板窗口冻结；WebContent rAF 循环内存涨至 19 GB | **P1，🦪 silver shellfish** | macOS app 2026.12.1 | 待处理 | 暂无 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载时在 Gateway 主线程同步复制所有包（卡顿 2.5–11.7 秒） | **P1，🦞 diamond lobster** | macOS Node 26.14 | 待处理 | `clawsweeper:no-new-fix-pr` |

### 高社区影响力的 P2 级 Bug

| # | Bug | 评论数 | 影响 |
|---|---|---|---|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update 激活过程中 Gateway 停止约 19 分钟 | 27 | 崩溃循环 / 停机 |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) | GitHub 发布失败：`verified_email_json` 列缺失 | 17 | 数据丢失 |
| [#190307](https://github.com/openclaw/openclaw/issues/190307) | Gateway 重启后 Agent 永久处于"降级"状态 | 17 | 会话状态 |
| [#210270](https://github.com/openclaw/openclaw/issues/210270) | `doctor --fix` 在旧版状态迁移中挂起 37 分钟（二次方复杂度的 `new Map()`） | 6 | 用户体验摩擦 / 崩溃循环 |
| [#230286](https://github.com/openclaw/openclaw/issues/230286) | `claude-cli` 错误地因"需要使用额度"而冷却整个 Profile | 5 | 认证 Provider |

**回退信号注意：**
- 多个 Bug 带有 `clawsweeper:source-repro` 和 `clawsweeper:no-new-fix-pr` 标签，表明已确认复现但没有活跃的修复 PR。
- 2026.12.1 上的插件加载回退（#211588）专门影响了依赖 MCP 目录的用户——这是一个不断增长的用例。

---

## 6. 功能需求与路线图信号

### 高参与度功能请求

| # | 请求 | 评论数 | 标签 | 近期纳入的可能性 |
|---|---|---|---|---|
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | 持久的 owner-native 执行溯源（用于安全中断恢复） | 11 | `needs-security-review`、`impact:security` | 🔵 中等 — 外部监管器用例 |
| [#211568](https://github.com/openclaw/openclaw/issues/211568) | 持久的 Goal 追求：运行失败后自主恢复 | 6 | `impact:session-state` | 🔵 中等 — 与 v2 ID 持久恢复工作一致 |
| [#213039](https://github.com/openclaw/openclaw/issues/213039) | 在已配置的 A2A 对等节点间添加有边界的托管会议 | 5 | `impact:other` | 🟡 较低 — 探索性 |
| [#213791](https://github.com/openclaw/openclaw/issues/213791) | Provider 内容过滤恢复（隔离后重试） | 4 | `impact:session-state` | 🔵 中等 — Provider 韧性 |
| [#213189](https://github.com/openclaw/openclaw/issues/213189) | 在标准化 Web 搜索中暴露 DeepSeek `authority` 和 `rerank_score` | 4 | P3 | 🟢 较高 — 直通的简单改动 |

**路线图信号：**
- **OpenClaw ID v2** 相关工作（出现在 v2026.12.21-beta.1 中）表明持久身份和恢复功能正在被积极优先开发。
- **A2A 对等节点通信**（#213039）暗示多 Agent 编排已在规划中。
- **Provider 韧性**功能（#213791、#209598）表明对多 Provider 可靠性的关注正在提升。

---

## 7. 用户反馈摘要

### 痛点（反复出现的主题）

| 主题 | 证据 | 严重程度 |
|---|---|---|
| **更新停机** | #181662（19 分钟冻结）、#212874（Windows CLI 静默停留在旧版本）、#229544（残留文件导致 EPERM） | 🔴 高 |
| **插件 / 扩展性能** | #211588（同步完整依赖复制，卡顿 2.5–11.7 秒） | 🔴 高 |
| **会话状态丢失** | #190307（降级 Agent）、#203582（注入盲区）、#213678（发件箱行静默丢弃） | 🔴 高 |
| **跨平台不一致** | Docker Desktop WAL（#229992）、macOS app 内存泄漏（#212156）、Windows 更新静默失败（#212874）、Android 通知导航（#197221） | 🟠 中高 |
| **CLI / 用户体验摩擦** | 端口冲突提示不友好（#230924）、Ctrl+C 退出窗口令人困惑（#230298）、Gateway 服务未同步更新 Node 路径（#230921） | 🟡 中等 |

### 满意度信号
- 活跃的 PR 产出（24 小时内 212 个 PR 合并/关闭）和 210 位贡献者表明社区健康、贡献活跃。
- **本地音频文件监听**（[#230585](https://github.com/openclaw/openclaw/pull/230585)）和 **iOS 壁纸个性化**（[#230917](https://github.com/openclaw/openclaw/pull/230917)）等新功能体现了对用户体验的打磨。
- **OpenClaw ID v2 可选加入**和 **1Password 恢复密钥**集成表明项目正在向企业级可用性迈进。

---

## 8. 待办积压关注

### 需要维护者关注的 Issue（>7 天未处理，P1–P2，无修复 PR）

| # | Issue | 积压时长 | 评论数 | 阻塞因素 |
|---|---|---|---|---|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update 激活过程中 Gateway 停止约 19 分钟 | ~61 天 | 27 | `clawsweeper:needs-maintainer-review` |
| [#190307](https://github.com/openclaw/openclaw/issues/190307) | Gateway 重启后 Agent 永久处于"降级"状态 | ~53 天 | 17 | `clawsweeper:needs-maintainer-review`、`clawsweeper:needs-live-repro` |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) | Gateway 启动的运行无法声明 NO_REPLY | ~45 天 | 15 | `clawsweeper:needs-maintainer-review`、`clawsweeper:needs-product-decision` |
| [#203582](https://github.com/openclaw/openclaw/issues/203582) | `chat.inject` 的 notes 永远无法到达 model | ~31 天 | 13 | `clawsweeper:needs-maintainer-review` |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载时重新复制所有包 | ~20 天 | 18 | `clawsweeper:needs-maintainer-review` |
| [#222571](https://github.com/openclaw/openclaw/issues/222571) | 非实时交互式运行的会话接入失败 | ~9 天 | 6 | `clawsweeper:needs-maintainer-review`、`clawsweeper:needs-info` |

### 待审 PR

| # | PR | 规模 | 评级 | 状态 |
|---|---|---|---|---|
| [#230825](https://github.com/openclaw/openclaw/pull/230825) | feat: use hosted web search on Anthropic Messages routes | XL | 🐚 platinum hermit | 👀 等候维护者审视 |
| [#229941](https://github.com/openclaw/openclaw/pull/229941) | fix: run unused-skill cleanup on Codex only after 30 observed days | M | 🐚 platinum hermit | 👀 等候维护者审视 |
| [#230900](https://github.com/openclaw/openclaw/pull/230900) | Exec: require approval for standalone assignments and arithmetic loops | S | 🐚 platinum hermit | 👀 等候维护者审视 |
| [#230899](https://github.com/openclaw/openclaw/pull/230899) | fix: keep earlier chat messages available while history loads | XL | 🐚 platinum hermit | 👀 等候维护者审视 |
| [#230761](https://github.com/openclaw/openclaw/pull/230761) | fix: help recover missing details from current conversation | L | 🦐 gold shrimp | 👀 等候维护者审视 |
| [#228526](https://github.com/openclaw/openclaw/pull/228526) | fix(install): reject overlapping local git and archive skill sources | M | 🐚 platinum hermit | 👀 等候维护者审视 |

**综述：** 项目在持续积极开发中，社区参与度良好，但 P1–P2 级会话状态和更新可靠性的 bug 积压需要维护者集中精力协调处理。数个高价值 PR（🐚 platinum hermit 评级）已可审阅，应优先处理以解除已知回退对用户的阻塞。

---

*日报数据来源：2026-12-23 OpenClaw GitHub 数据。所有 issue 和 PR 链接均指向 `https://github.com/openclaw/openclaw`.*

---

## 横向生态对比

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code spans, etc. verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Use natural technical Chinese register

Let me translate section by section carefully.

The document has:
- Title and date
- Section 1: Ecosystem Overview
- Section 2: Activity Comparison (table)
- Section 3: OpenClaw's Position (with comparison tables)
- Section 4: Shared Technical Focus Areas (with 4 subsections)
- Section 5: Differentiation Analysis (with table)
- Section 6: Community Momentum & Maturity
- Section 7: Trend Signals (with 6 subsections)
- Footer note

Let me translate this carefully, maintaining the exact markdown structure and using natural technical Chinese.

Key terms to translate consistently:
- Cross-Project Comparison Report → 跨项目对比报告
- Personal AI Agent Open-Source Ecosystem → 个人 AI Agent 开源生态
- Activity Comparison → 活动对比
- Health Score → 健康度
- Velocity Tier → 活跃度等级
- Hyperactive → 超高活跃
- Durable Session & Identity Recovery → 持久化会话与身份恢复
- Memory System Hardening → 内存系统加固
- Plugin / MCP Ecosystem Security → 插件 / MCP 生态安全


- Cross-Platform Desktop Reliability → 跨平台桌面稳定性
- Differentiation Analysis → 差异化分析
- Community Momentum & Maturity → 社区活力与成熟度
- Trend Signals → 趋势信号
- production readiness → 生产可用性
- multi-agent orchestration → 多智能体编排

Now I'll proceed with the translation, maintaining all formatting and technical precision while ensuring natural Chinese expression.
</think>


# 跨项目对比报告：个人 AI Agent 开源生态

## 2026-12-23

---

## 1. 生态总览

个人 AI 助手与 Agent 开源生态正处于高速扩张阶段。四个活跃开发中的项目——**OpenClaw**、**Hermes Agent**、**QwenPaw** 和 **ZeroClaw**——同时在推进重大功能迭代、强化安全边界、扩展多 Provider 模型支持。整个生态已从单一的 Agent 聊天机器人演进为面向**多智能体编排**、**持久化身份与会话恢复**以及**跨渠道部署**的成熟体系。目前没有任何一个项目在所有维度上全面领先，各项目在从面向消费者的桌面应用到企业级服务端部署的光谱上占据着各自的生态位。IronClaw (nearai/ironclaw) 近 24 小时无活动，需关注其是否处于休眠状态。

---

## 2. 活动量对比

| 项目 | Issues（24h） | PRs（24h） | Releases（24h） | 健康度 | 活跃度等级 |
|---------|:-----------:|:---------:|:--------------:|:------------:|:-------------:|
| **OpenClaw** | 500 | 500 | 2 | 🟢 超高 | **一级 — 超高活跃** |
| **Hermes Agent** | 50 | 50 | 1（canary） | 🟢 高 | **二级 — 活跃** |
| **QwenPaw** | 33 | 50 | 0 | 🟢 高 | **二级 — 活跃** |
| **ZeroClaw** | 19 | 50 | 0 | 🟡 中等 | **三级 — 开发中** |
| **IronClaw** | 0 | 0 | 0 | 🔴 未知 | **四级 — 休眠** |

**方法论说明：** 活动量数据基于 GitHub 追踪的更新记录；PR 数量包含 open 和 merged 状态。"健康度"由 PR 合并量与 Issue 提交量之比、关键 bug 修复时效以及维护活跃度综合推断。OpenClaw 单日 500/500 的比例反映了其庞大的贡献者基数和 Issue 体量，并不代表其代码质量信号必然优于绝对数值较低的同类项目。

---

## 3. OpenClaw 的定位

### 相比同类项目的优势

| 维度 | OpenClaw | 同类对比 |
|-----------|----------|-----------------|
| **社区规模** | 210 位贡献者，3,088 次提交 | 规模最大；Hermes 贡献者更少；QwenPaw 和 ZeroClaw 更小 |
| **功能成熟度** | OpenClaw ID v2、Side Chat、原生音频监听 | QwenPaw 语音聊天功能相当（PR #9417）；Hermes 缺乏等效的身份体系 |
| **发版节奏** | 周期内 2 个版本，稳定版 + beta 版 | Hermes 仅发布 canary；QwenPaw 和 ZeroClaw 专注稳定版 |
| **企业级信号** | 1Password 恢复套件、durable provenance RFC | ZeroClaw 的凭证 RFC（#12422）与此并行；其他项目尚无等效方案 |
| **Bug 修复速度** | 24 小时内合并 212 个 PR | 绝对数量最高；Hermes 10 个，QwenPaw 22 个，ZeroClaw 12 个 |

### 技术路径差异

| 方面 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|--------------|---------|----------|
| **架构** | Node.js + 插件目录 | Rust/Go 混合 | Python 主导（AgentScope） | Rust 优先，daemon 架构 |
| **部署目标** | 桌面 + 移动 + 服务端 | 桌面 + 移动 | 桌面 + 云端 | 服务端 + CLI + 桌面 |
| **身份模型** | OpenClaw ID v2，支持持久化恢复 | 基于会话 | 平台内嵌 | 运维托管凭证 |
| **安全边界** | Gateway 准入，Context Engine | MCP 认证，会话准入 | 插件生命周期隔离 | Sandbox 策略模式，紧急停止 |
| **多 Provider** | LLMMan、Claude、Ollama、DeepSeek 集成；Anthropic 路由托管 Web 搜索 | 多 Provider 支持 | AgentScope 多智能体 | Model Provider 槽位（AIGROW、Synap 等） |

### 社区规模对比

OpenClaw 的 **210 位贡献者和 2,221 个已合并 PR** 代表了一个规模约**5–10 倍**于 Hermes Agent、QwenPaw 或 ZeroClaw 单个项目的社区（以累计提交/PR 量衡量）。然而，OpenClaw 的 Issue 体量（24 小时 500 个）也意味着需要同步处理更多 bug 和维护摩擦。体量较小的同类项目则受益于更聚焦的社区，核心设计决策的共识周期更快。

---

## 4. 共性技术聚焦领域

以下需求在**多个项目同时出现**，表明这是生态层面的真实需求：

### 4.1 持久化会话与身份恢复
| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | OpenClaw ID v2，持久化恢复，provenance RFC（#181791） |
| **Hermes Agent** | 群聊恢复、会话准入修复、统一聊天中的运行恢复（#9425） |
| **QwenPaw** | Provider 切换后的非结构化会话状态（#7966）、过期会话覆盖（#9377） |
| **ZeroClaw** | 紧急停止强制执行（#12797）、Canvas 帧持久化（#11428） |

> **跨项目信号：** 每个项目都在独立发现会话持久性是生产可靠性的首要决定因素。这是整个生态中最关键的一项共性技术债务。

### 4.2 多 Provider 模型支持
| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | LLMMan、Claude、Ollama、DeepSeek 集成；Anthropic 路由托管 Web 搜索 |
| **Hermes Agent** | 带用量窗口的模型选择器（#173027），Provider 切换 |
| **QwenPaw** | 目录刷新中的 31 个 Provider 分片（#9398），结构化输出保真（#12999） |
| **ZeroClaw** | AIGROW、Synap、TrustedRouter Provider PR；轮次间模型切换（#13336） |

> **跨项目信号：** 整个生态正在向 **Provider 抽象化架构** 收敛，实现运行时模型切换、结构化输出保真和降级逻辑。QwenPaw 的超大型目录刷新（31 个 Provider 分片，#9398）是 Provider 管理上最具系统性的方案。

### 4.3 内存系统加固
| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | Codex 未使用 Skill 清理（#229941），Context Engine 准入（#172031） |
| **Hermes Agent** | 多查询精确历史（#8472），自动验证重排序 |
| **QwenPaw** | 内存单flight维护（#9313），门控/配额自动召回（#9361） |
| **ZeroClaw** | MariaDB 后端（#12807），PostgreSQL 向量/混合召回（#13585），召回遗漏 bug（#12607） |

> **跨项目信号：** 四个项目都在独立构建或加固内存后端，涵盖关键词召回、向量化召回、并发控制以及基于成本的召回限制。目前尚无项目形成统一的经典内存架构。

### 4.4 插件 / MCP 生态安全
| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | 插件加载性能（#211588），Skill 扫描器加固（#9179） |
| **Hermes Agent** | MCP 认证，设备码登录（#152050） |
| **QwenPaw** | 前端插件生命周期加固（#9397），插件主题扩展（#8071） |
| **ZeroClaw** | MCP Server 的 OAuth 2.1 + PKCE（#12449），规范 Sandbox 策略模式（#7821） |

> **跨项目信号：** 插件安全是普遍关注点。生态正集体向 PKCE OAuth 流程、沙箱化执行和插件生命周期隔离作为基线要求的方向演进。

### 4.5 跨平台桌面稳定性
| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | Docker Desktop WAL 损坏（#229992），macOS 内存泄漏（#212156），Windows 更新失败（#212874） |
| **Hermes Agent** | Linux TTS 杂音（#161007），Linux GPU 进程中止（#164692），AppImage Wayland 问题 |
| **QwenPaw** | 非 UTF-8 文件保存损坏，NAS 性能退化 |
| **ZeroClaw** | AppImage Wayland 失败（#13591），`/mnt` 默认值安全加固（#12136） |

> **跨项目信号：** 跨平台一致性是普遍痛点。Docker bind mount、Linux 音频管线、Wayland 兼容性以及 Windows 路径处理代表了最高摩擦的平台缺口。

---

## 5. 差异化分析

### OpenClaw
- **目标用户：** 追求功能丰富、插件生态完善、有深度定制需求的高级用户、开发者和企业
- **技术特色：** Node.js 插件架构搭配 Gateway、LLMMan Provider Hub、OpenClaw ID 持久化身份、广泛的渠道支持（Reef、WhatsApp、Discord 等）
- **短板：** 高 Issue 体量和回归节奏表明架构复杂性带来了维护负担

### Hermes Agent
- **目标用户：** 以 macOS 为重点的桌面用户，强调实时语音和协作功能
- **技术特色：** Rust/Go 混合架构带来强劲性能、Kanban 工作流集成、Cron/定时任务管理
- **短板：** 群聊可扩展性严重退化（约 2,300 条事件导致多分钟级响应）；仅发 canary 版本的模式削弱了稳定性信心

### QwenPaw
- **目标用户：** 中国开发者社区和 AgentScope 用户、多智能体编排部署场景
- **技术特色：** Python 主导的 AgentScope 基础、开发中的全双工语音聊天、创作者插件生态、每个聊天独立隔离工具的统一聊天架构
- **短板：** 多智能体部署反馈（21 个平台 Issue）表明生产级多智能体场景仍有粗糙之处；NAS 性能问题暗示资源管理存在隐患

### ZeroClaw
- **目标用户：** 服务端运维、CLI 高级用户、安全敏感型部署
- **技术特色：** Rust 优先架构搭配运维托管凭证、 Sandbox 策略模式、daemon 化紧急停止、MariaDB/PostgreSQL 内存后端、微信 iLink 支持
- **短板：** 四个活跃项目中社区体量最小；v1.0.0 尚未发布；大量关键安全 PR（紧急停止、Sandbox 策略）已开放数月

### IronClaw
- **状态：** 近 24 小时无活动。数据不足，无法评估当前状态。建议持续监控是否长期休眠或发布归档公告。

---

## 6. 社区活力与成熟度

### 活跃度分级

| 分级 | 项目 | 特征 |
|------|----------|-----------------|
| **超高活跃（1）** | OpenClaw | 每天 500 次 PR/Issue 更新；社区规模最大；企业级复杂度；在快速功能迭代的同时管理回归 backlog |
| **活跃（2）** | Hermes Agent、QwenPaw | 每天 50 次 PR 更新；聚焦功能交付；Bug 体量适中；核心领域功能趋于完整 |
| **开发中（3）** | ZeroClaw | 50 个 PR 但 Issue 较少；v1.0.0 路线图中；安全加固为主；社区小而内聚 |
| **休眠（4）** | IronClaw | 无近期活动；状态不明 |

### 快速迭代型项目

- **OpenClaw** — 仅其体量（24 小时内合并 212 个 PR）就无可比拟。OpenClaw ID v2、Side Chat、桌面/移动端应用和原生音频等领域持续大力投入，暂无减速迹象。
- **QwenPaw** — 三个超大型 PR（语音聊天、统一聊天、模型目录刷新）正在活跃开发中，标志着 v2.4+ 的大版本发布周期正在进行。

### 趋于稳定型项目

- **Hermes Agent** — 活动从超高活跃回归至平稳水平。核心平台稳定；重心从功能转向质量（群聊可扩展性、计费准确性、Linux 音频）。正接近自然稳定节点。
- **ZeroClaw** — v1.0.0 路线图（#12712）表明项目正在向功能完备状态收敛。安全工作是当前重点，对于 pre-1.0 项目而言定位合理。预计 1.0 发布后趋于稳定。

---

## 7. 趋势信号

以下信号来自多个项目的社区反馈，具有战略性意义，对 AI Agent 开发者具有重要参考价值：

### 7.1 持久化身份是生产可用性的门槛

四个活跃项目共同反映的**最大生产阻碍**是在重启、Provider 切换或网络中断后的会话/状态丢失。OpenClaw 的 OpenClaw ID v2、ZeroClaw 的运维托管凭证、Hermes Agent 的运行恢复以及 QwenPaw 的统一聊天都在解决同一问题的不同变体。在任何这些项目上构建的开发者，应将状态序列化、持久化标识符和恢复钩子作为一等公民（first-class）需求来规划。

### 7.2 多智能体编排已步入现实但仍在"踩坑"阶段

QwenPaw 的多智能体部署反馈（21 个平台 Issue）和 OpenClaw 的 A2A 对等通信 RFC（#213039）证实多智能体工作流正从实验走向生产。整个生态在以下方面尚缺经典模式：
- 智能体间通信协议（A2A 标准讨论中）
- 共享内存与隔离内存的边界定义
- 群聊中的领导者选举和路由
- 跨智能体身份认证与授权

### 7.3 插件安全正在从松散走向约束

OAuth 2.1 + PKCE（ZeroClaw）、插件生命周期加固（QwenPaw）、Sandbox 策略模式（ZeroClaw）以及 Skill 扫描器加固（OpenClaw、QwenPaw）的同步涌现，表明生态正集体加固插件边界。Skill 定义中的提示词注入、插件代码的凭证泄露以及 MCP Server 认证都是当前活跃议题。构建插件生态的开发者应从第一天起就优先考虑沙箱化、输入过滤和凭证隔离。

### 7.4 跨平台桌面仍是碎片化风险高发区

Docker bind mount 文件系统、Linux 音频管线、Wayland EGL 上下文以及 Windows 路径处理代表了四个项目都未能完全解决的反复出现的平台缺口。随着项目从服务端扩展到桌面，这种碎片化造成了不对称的测试需求和用户体验分化。生态亟需共享的跨平台抽象层。

### 7.5 Provider 抽象与降级已是标配

每个项目都在独立构建 Provider 切换、结构化输出保真和降级逻辑。这种收敛表明 Provider 抽象的经典模式正在形成。QwenPaw 的系统性目录刷新（31 个 Provider 分片、252 个模型）和 ZeroClaw 的 Provider 槽位模型代表了两种最成熟的方案。在开源项目上构建的开发者应设计为 Provider 无关架构，而非与单一 Provider 紧耦合。

### 7.6 内存将成为下一个竞争主战场

四个项目同时在内存后端上投入：PostgreSQL 向量检索、MariaDB 关键词召回、Codex 未使用 Skill 清理、多查询重排序、门控/配额召回控制。各方案百花齐放（SQL vs. 向量 vs. 混合；仅关键词、仅语义、混合），尚无经典解决方案出现。开发者在评估各项目内存架构时，应仔细对照其具体的召回精度和隐私需求。

---

*本报告基于 2026-12-23 各项目 GitHub 活动数据整理生成。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation, no preamble or explanation
2. Preserve all Markdown structure exactly
3. Keep URLs, numbers, dates, usernames, version tags, etc. verbatim
4. Use natural technical Chinese register

Let me translate this section by section, maintaining the structure.

Key terms I need to handle consistently:
- "Hermes Agent" - keep as-is
- "canary" - 保留英文或译为"金丝雀版本"
- "PR" - keep as-is or use "PR"
- "issue" - keep as-is or use "Issue"
- Technical terms like "gateway", "CLI", "TTS" - keep as-is
- Tables and their alignment markers
- Emoji - keep as-is

Let me translate:

标题: Hermes Agent 项目日报
日期: 2026-12-23

1. Today's Overview -> 今日概览
2. Releases -> 版本发布
3. Project Progress -> 项目进展
4. Community Hot Topics -> 社区热点
5. Bugs & Stability -> Bug 与稳定性
6. Feature Requests & Roadmap Signals -> 功能需求与路线图信号
7. User Feedback Summary -> 用户反馈摘要
8. Backlog Watch -> 积压事项关注

Let me go through the full translation now.
</think>


# Hermes Agent 项目日报

## 2026-12-23

---

## 1. 今日概览

Hermes Agent 在过去 24 小时内保持了极高的开发活跃度，共更新了 **50 个 issue 和 50 个 PR**，显示出强烈的开发动力。昨日发布了新的金丝雀版本（`v1.0.8+canary.20261222T064612Z`），社区持续推动重要的 bug 修复和功能开发。项目在桌面端、移动端、gateway 和 CLI 组件方面呈现出健康的参与度，不过围绕群组聊天和会话管理的几个性能问题已成为优先关注事项。总体稳定性良好，维护工作积极主动，社区贡献响应迅速。

---

## 2. 版本发布

### 金丝雀版本：`canary.20261222T064612Z-v1.0.8`

**发布日期：** 2026 年 12 月 22 日

**状态：** 金丝雀版本 / 预览版

此版本继稳定版 v1.0.8 发布周期之后，包含以下平台的构建产物：
- **Hermes Desktop：** 提供 macOS Apple Silicon DMG 安装包

发布说明中未提供详细的变更日志。金丝雀版本用户应预期比稳定版本更快的迭代速度和可能的稳定性波动。

**下载：** [Hermes Desktop DMG for macOS](https://hermes-assets.nousresearch/hermes-agent)

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 作者 | 描述 | 状态 |
|----|--------|-------------|--------|
| [#174973](https://github.com/NousResearch/hermes-agent/pull/174973) | shaun-noteloft | fix(kanban): prevent zero runtime worker termination | **CLOSED** |
| [#174862](https://github.com/NousResearch/hermes-agent/pull/174862) | teknium1 | feat(cron): choose which suggested jobs to save in chat | Open |
| [#174974](https://github.com/NousResearch/hermes-agent/pull/174974) | ItsHikachu | feat(desktop): stamp each sidebar session row with project and color | Open |
| [#174970](https://github.com/NousResearch/hermes-agent/pull/174970) | teknium1 | docs: Check the page before repeating a timed-out browser action | Open |
| [#174965](https://github.com/NousResearch/hermes-agent/pull/174965) | Mogeosh | perf(kanban): read config read-only and memoize the kanban platform-toolset gate | Open |
| [#174961](https://github.com/NousResearch/hermes-agent/pull/174961) | timvip-code | perf(files): reduce Linux read guard contention during parallel path checks | Open |
| [#174967](https://github.com/NousResearch/hermes-agent/pull/174967) | teknium1 | fix(vision): Keep the message when text-only image fallback fails locally | Open |
| [#174963](https://github.com/NousResearch/hermes-agent/pull/174963) | teknium1 | feat(skills): Speed up skill edits and first views in large libraries | Open |

### 重要进展

- **Kanban 稳定性：** 修复并合并了零运行时 worker 终止的 bug
- **Cron 改进：** 用户现在可以选择性保存建议的提醒，而非自动添加全部
- **Desktop 体验：** 会话侧边栏现在显示项目颜色，便于更好的视觉组织
- **性能优化：** 优化了 Linux 文件系统竞争和 kanban 配置读取

---

## 4. 社区热点

### 关注度最高的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 优先级 | 组件 |
|-------|-------|----------|----------|--------|
| [#101910](https://github.com/NousResearch/hermes-agent/issues/101910) | Add a universal continuation-capable before_final hook for retrieval and policy gates | **9** | P3 | agent, memory, policy |
| [#161007](https://github.com/NousResearch/hermes-agent/issues/161007) | [Bug]: Intermittent buzz during Desktop Read Aloud with streamed TTS on Linux | **9** | P2 | desktop, tts |
| [#99554](https://github.com/NousResearch/hermes-agent/issues/99554) | [Bug]: /v1/runs usage reports cache-inclusive input_tokens and never reports cached tokens | **8** | P2 | gateway, billing |
| [#152050](https://github.com/NousResearch/hermes-agent/issues/152050) | [Feature]: device-code sign-in for plugin oauth | **5** | P2 | cli, gateway, auth |
| [#40760](https://github.com/NousResearch/hermes-agent/issues/40760) | Hermes Desktop - Option to keep tool-call accordions permanently expanded | **5** | P3 | desktop, ui |

### 深层需求分析

1. **钩子系统扩展（#101910）：** 社区请求为内存提供者和策略插件提供更深入的集成点。这表明用户希望在响应生成阶段对代理行为拥有更多的编程控制权。

2. **Linux 桌面端音频质量（#161007）：** Linux 上的 TTS 音频伪影持续存在，暗示桌面应用的媒体管道需要平台特定的优化。

3. **计费准确性（#99554）：** 当缓存 token 被错误计算时，用户无法信任使用量报告。这对于企业成本追踪和预算管理至关重要。

4. **OAuth 灵活性（#152050）：** 当前的插件认证流程需要终端访问，限制了无头和远程使用场景。

---

## 5. Bug 与稳定性

### 严重 Bug（P2 优先级）

| Issue | 标题 | 严重程度 | 影响范围 | 修复 PR？ |
|-------|-------|----------|----------|---------|
| [#161007](https://github.com/NousResearch/hermes-agent/issues/161007) | Linux 桌面端朗读时 TTS 流式音频出现间歇性杂音 | P2 | desktop, tts | 无 |
| [#99554](https://github.com/NousResearch/hermes-agent/issues/99554) | /v1/runs 报告的 input_tokens 包含缓存且从未上报 cached tokens | P2 | gateway, billing | 无 |
| [#171596](https://github.com/NousResearch/hermes-agent/issues/171596) | [Bug][Mobile]: manage_connections 在没有审批卡片时挂起 | P2 | gateway, mcp, auth | 无 |
| [#159782](https://github.com/NousResearch/hermes-agent/issues/159782) | Hosted room info/history 在每次轮询时重新读取，导致循环延迟 10s+ | P2 | gateway, sessions | 无 |
| [#164692](https://github.com/NousResearch/hermes-agent/issues/164692) | Desktop Linux 自动更新：GPU 进程中止（SIGTRAP） | P2 | desktop, cli, install | 无 |
| [#174944](https://github.com/NousResearch/hermes-agent/issues/174944) | 群组聊天室在历史记录增长后变得不可用 | P2 | gateway | 无 |

### 值得注意的回归问题

| Issue | 标题 | 严重程度 | 说明 |
|-------|-------|----------|-------|
| [#136783](https://github.com/NousResearch/hermes-agent/issues/136783) | chat_completions: 在切换 provider 后存储的 reasoning 被回放给不同的 provider | P2 | Agent |

### 正在修复中的 Bug

| Issue | 修复 PR | 状态 |
|-------|--------|--------|
| [#174736](https://github.com/NousResearch/hermes-agent/issues/174736) | Desktop 文件预览在保存时破坏非 UTF-8 文本 | 暂无 PR |
| [#172541](https://github.com/NousResearch/hermes-agent/issues/172541) | [Android] GPT-Live 模式被拒绝：mute 的 invalid_value | 暂无 PR |

**稳定性提示：** 群组聊天性能退化（#174944）导致的数分钟响应时间和 UI 在约 2,300 个事件后冻结，是一个需要紧急处理的重大可扩展性问题。

---

## 6. 功能需求与路线图信号

### 高影响力功能请求

| Issue | 标题 | 投票数 | 优先级 | 实现可能性 |
|-------|-------|-------|----------|------------|
| [#101910](https://github.com/NousResearch/hermes-agent/issues/101910) | 为检索/策略提供 universal before_final hook | 1 👍 | P3 | 中 |
| [#40760](https://github.com/NousResearch/hermes-agent/issues/40760) | 保持工具调用折叠面板永久展开 | 1 👍 | P3 | 中 |
| [#152050](https://github.com/NousResearch/hermes-agent/issues/152050) | plugin oauth 的 device-code 登录方式 | 0 👍 | P2 | 高 |
| [#174942](https://github.com/NousResearch/hermes-agent/issues/174942) | 群组聊天室路由：lead 发现性 | 0 👍 | P3 | 低 |
| [#173027](https://github.com/NousResearch/hermes-agent/issues/173027) | 在 Desktop 模型选择器中支持多个用量窗口 | 0 👍 | P2 | 中 |

### 下个版本预测指标

基于活跃的 PR 和 issue：

- **会话管理改进**（#174971 修复进行中，修复显示读取问题）
- **Desktop UI 打磨**（会话标记、折叠面板设置）
- **Kanban 性能**（今日已合并配置记忆化）
- **Cron 增强**（选择性保存提醒）

---

## 7. 用户反馈摘要

### 痛点

| 领域 | 问题 | 用户影响 |
|------|-------|-------------|
| **Linux Desktop** | TTS 音频杂音、自动更新 GPU 崩溃 | 语音体验下降；更新失败 |
| **群组聊天** | 随规模扩大出现数分钟响应时间、UI 冻结 | 聊天室在约 300 条消息后变得不可用 |
| **计费** | 从未上报缓存 token | 无法准确追踪实际成本 |
| **OAuth** | 插件不支持无头登录 | 远程/自动化使用受阻 |
| **会话** | SSH 连接上的客户端不同步 | 远程桌面体验不可靠 |
| **文件处理** | 保存时破坏非 UTF-8 文本 | 数据丢失风险；无警告 |

### 观察到的使用场景

- **多代理协作：** 带有 lead 路由模式的群组聊天，用于团队工作流
- **远程办公：** 通过 SSH 连接云 VPS gateway 的 Windows 桌面端
- **企业计费：** 跨多 provider 的详细用量追踪
- **插件生态：** Gmail、Solana 等 OAuth 认证工具

### 满意度信号

- 活跃的社区贡献（24 小时内 19+ 个新 PR）
- Bug 修复快速响应（kanban 修复当日合并）
- Hermes Evolution R&D Factory 贡献多项改进

---

## 8. 积压事项关注

### 长期未回复的重要事项

| Issue | 存在时间 | 标题 | 优先级 | 需求 |
|-------|-----|-------|----------|-------|
| [#101910](https://github.com/NousResearch/hermes-agent/issues/101910) | 约 111 天 | Universal before_final hook | P3 | 决策 |
| [#99554](https://github.com/NousResearch/hermes-agent/issues/99554) | 约 114 天 | 缓存包含计费的 bug | P2 | 修复 |
| [#40760](https://github.com/NousResearch/hermes-agent/issues/40760) | 约 200 天 | 可展开的工具调用折叠面板 | P3 | 实现 |
| [#69882](https://github.com/NousResearch/hermes-agent/issues/69882) | 约 153 天 | 插件的认证 gateway 上下文 | P3 | 决策 |

### 需要维护者关注的 PR

| PR | 存在时间 | 标题 | 状态 |
|----|-----|-------|--------|
| [#174208](https://github.com/NousResearch/hermes-agent/pull/174208) | 2 天 | D7b bundle activation guards and updater rollback | Open |
| [#156775](https://github.com/NousResearch/hermes-agent/pull/156775) | 36 天 | Sandbox background kill stops whole job | Open |
| [#174476](https://github.com/NousResearch/hermes-agent/pull/174476) | 1 天 | Desktop turn client-surface toolsets fix | Open |

**建议维护者关注：**
- Issue #99554（114 天）— 关键计费准确性问题
- Issue #69882（153 天）— 安全边界功能请求
- PR #156775（36 天）— 跨平台终端后端修复

---

*日报数据来源于 2026-12-23 的 GitHub 活动。数据源：NousResearch/hermes-agent。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate this English technical report about QwenPaw GitHub data into Simplified Chinese. Let me carefully translate each section while preserving all formatting, tables, code, links, and technical terms exactly as they should be rendered in Chinese technical documentation.

Key things to preserve:
- All URLs, issue/PR numbers, usernames
- Table structure and alignment
- Markdown formatting (headings, bold, lists, etc.)
- Emoji (🎯, 📊, etc. if any)
- Code blocks and inline code
- Technical terms like WebSocket, MCP, DPoP, etc.

Let me translate section by section:
</think>


# QwenPaw 项目日报 — 2026-12-23

## 1. 今日概览

QwenPaw 今日展现出**极高的开发活跃度**，过去 24 小时内共有 50 个 PR 和 33 个 issue 产生更新。今日无新版本发布。最新的稳定版本为 **v2.3.1**（pip install），另有 **2.3.2b1** 等测试版本在流通。社区参与度极高，22 个 PR 已合并/关闭，且多个重要功能正在 review 中，包括一个刷新 provider 模型目录的超大 PR（XXXL）。安全性和稳定性问题在 bug 反馈中占主导地位，涉及远程访问（WebSocket/中继故障）和 MCP 集成等多个领域。随着插件生命周期加固工作的推进和主题扩展功能的讨论，项目的插件生态系统正在走向成熟。

---

## 2. 版本发布

**今日无新版本发布。** 在各 issue 中被引用到的最新稳定版本为 **v2.3.1**（pip install）。目前流通的测试版本包括 **2.3.2b1**。

---

## 3. 项目进展

### 已合并/关闭的 PR（22 个）
| PR | 作者 | 改动 | 规模 |
|----|------|------|------|
| [#9164](https://github.com/agentscope-ai/QwenPaw/pull/9164) | logicwu0 | 修复 markdown：CJK 强调修复时保留块引用中的围栏代码 | S |
| [#9342](https://github.com/agentscope-ai/QwenPaw/pull/9342) | lalaliat | 测试：Windows 下保留基础路径资源字节 | XS |
| [#9182](https://github.com/agentscope-ai/QwenPaw/pull/9182) | wangyajundoc | 修复 providers：为恢复的带标签工具调用分配唯一 ID | S |
| [#9438](https://github.com/agentscope-ai/QwenPaw/pull/9438) | Jack4A | 修复 skills：技能详情中格式错误 frontmatter 回退时发出警告 | S |
| [#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437) | Jack4A | 修复 creator：允许清除图像工具 API key 以触发环境回退 | — |
| [#9093](https://github.com/agentscope-ai/QwenPaw/pull/9093) | sslnv88 | 修复 console：侧边栏新建任务按钮样式统一为柔和强调色 | — |

### 活跃开发中（Review / Open）
| PR | 作者 | 规模 | 摘要 |
|----|------|------|------|
| [#9398](https://github.com/agentscope-ai/QwenPaw/pull/9398) | wangfei010313 | XXXL | **刷新内置模型目录** — 31 个 provider 分片，252 个默认模型；移除退役模型，更新免费层路由 |
| [#9397](https://github.com/agentscope-ai/QwenPaw/pull/9397) | BeiMu-new | XXXL | 加固前端插件生命周期及跨标签页安装 |
| [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | zhaozhuang521 | XXXL | **新增可选统一聊天** 支持运行恢复和按聊天隔离工具 |
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | jinglinpeng | XXXL | **新增全双工语音聊天** 支持 agent 交接 |
| [#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356) | xuanrui-L | XXL | **Creator 2.1.1 发布** — 剪辑感知规划、异步图片 |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | lecheng2018 | XXXL | 新增重排模型中心，支持多查询精确历史与自动校验 |
| [#9313](https://github.com/agentscope-ai/QwenPaw/pull/9313) | BeiMu-new | M | 修复 memory：使记忆索引维护变为单次飞行（single-flight） |
| [#9427](https://github.com/agentscope-ai/QwenPaw/pull/9427) | hybsgithub | S | 修复 remote-access：允许为嵌入 Console 配置 Platform 源站 |
| [#9441](https://github.com/agentscope-ai/QwenPaw/pull/9441) | sdxwmlyl | L | **MCP 征询支持** — 通过审批 UI 回答征询请求 |
| [#9442](https://github.com/agentscope-ai/QwenPaw/pull/9442) | rayrayraykk | L | 允许已登录用户在绑定新设备前断开旧节点 |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | AdityaxDeore | M | 为聊天响应添加模型回退元数据（首次贡献者） |

---

## 4. 社区热点话题

### 讨论量最多的 Issue

| Issue | 作者 | 评论数 | 主题 |
|-------|------|--------|------|
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | BeiMu-new | **22** | **【功能】面向插件的主题扩展点** — 插件作者希望在单一 `colorPrimary` 配置之外获得语义 token 覆盖层 |
| [#7966](https://github.com/agentscope-ai/QwenPaw/issues/7966) | Dingyi-lol | 6 | **【Bug】切换 provider 后会话损坏** — 切换模型 provider 后 `file://` 媒体 URL 被拒绝 |
| [#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) | linllyw | 6 | **【问题】NAS 性能下降** — 应用在 NAS 上越来越卡顿，疑似内存膨胀 |
| [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) | zsea2000 | 5 | **【反馈】多 agent 部署 21 个问题** — 关于内存、媒体、token 估算的综合反馈 |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | hxx0611 | 5 | **【Bug】容器重建导致插件依赖被清除** — 容器重建后 `qwenpaw-creator` 插件永久失败 |

**分析：** #8071（22 条评论）的讨论表明插件生态系统对更深入的主题定制能力有强烈需求。插件作者受限于当前单一的 `colorPrimary` API，期望访问为用户主题引入的完整 31 角色语义 token 系统。

### 开发 traction 最活跃的 PR

| PR | 规模 | 重要性 |
|----|------|--------|
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | XXXL | **全双工语音聊天** — 今日最大的功能 PR；支持带 agent 交接的实时语音通话 |
| [#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356) | XXL | **Creator 2.1.1** — 增量发布，包含剪辑感知规划和异步图片支持 |
| [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | XXXL | **统一聊天 UI** — 可选对话界面，支持运行恢复和按聊天隔离工具 |

---

## 5. Bug 与稳定性

### 严重/高优先级

| Issue | 严重性 | 描述 | 修复 PR？ |
|-------|--------|------|-----------|
| [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) | **高** | DPoP 验证后远程访问 Relay WSS 返回 503 — "添加到手机"流程中断（3  👍） | — |
| [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) | **高** | 2.3.1 回归：`_same_origin` 拒绝 Platform 嵌入 Console → 403 Invalid request origin | [#9427](https://github.com/agentscope-ai/QwenPaw/pull/9427) ⭐ |
| [#9327](https://github.com/agentscope-ai/QwenPaw/issues/9327) | **高** | Relay 节点 WSS 在有效 ticket + DPoP 后返回 HTTP 503；节点持续离线 | — |
| [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) | **高** | 过期的会话级模型覆盖（已禁用的 provider）导致对话完全不可用 | — |
| [#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435) | **高** | 工具配置中的敏感字段以明文暴露（安全问题） | [#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437) 已合并 |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | **中** | 容器重建导致 `qwenpaw-creator` 插件依赖被清除 | — |

### 已落地的修复
- **CJK Markdown bug 已修复**（[#9164](https://github.com/agentscope-ai/QwenPaw/pull/9164) → [#9163](https://github.com/agentscope-ai/QwenPaw/issues/9163)）：块引用内的波浪号围栏代码被错误地规范化，导致标点符号被移入字符串字面量内。
- **Creator API key 修复**（[#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437) → [#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435)）：已掩码的 key 被表单验证错误拦截，尽管系统支持环境回退。

### 反复出现的问题模式
多个**远程访问/中继 WebSocket 问题**（[#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362)、[#9327](https://github.com/agentscope-ai/QwenPaw/issues/9327)、[#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366)）表明移动端网页应用/"添加到手机"流程存在系统性的不稳定。PR [#9427](https://github.com/agentscope-ai/QwenPaw/pull/9427) 解决了其中一个问题根因（源站检查）。

---

## 6. 功能需求与路线图信号

### 高关注度需求

| Issue | 作者 | 赞同 | 描述 | 可能性 |
|-------|------|------|------|--------|
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | BeiMu-new | 0 | 插件主题扩展点 — 22 条评论的设计讨论 | **高**（正在设计中） |
| [#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) | yan-debuger | 0 | 加固技能扫描器抵御伪装提示注入和远程载荷脚本 | **高**（安全） |
| [#9341](https://github.com/agentscope-ai/QwenPaw/issues/9341) | weweeeeee | 0 | 将每轮上下文注入 shell 子进程环境 | 中 |
| [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) | feng183043996 | 0 | 门控与预算驱动的自动记忆召回 | 中 |
| [#1129](https://github.com/agentscope-ai/QwenPaw/issues/1129) | heyu3913 | 1 | 将技能路由到特定模型 | 低（自 2026-03 开放至今） |
| [#9411](https://github.com/agentscope-ai/QwenPaw/issues/9411) | feng183043996 | 0 | 节流检查点自动 `git gc` | 中 |

### 与需求对齐的开发中功能
- **MCP 征询**（[#9441](https://github.com/agentscope-ai/QwenPaw/pull/9441)）回应了 issue [#9439](https://github.com/agentscope-ai/QwenPaw/issues/9439) 中用户对 MCP 服务器用户确认流程的需求
- **记忆单次飞行**（[#9313](https://github.com/agentscope-ai/QwenPaw/pull/9313)）部分回应了记忆系统并发相关的顾虑
- **语音聊天**（[#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)）满足实时语音交互需求

---

## 7. 用户反馈摘要

### 痛点
1. **NAS/资源性能**（[#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056)）：中国用户反映应用在 NAS 上"越来越卡"；怀疑是功能膨胀和内存开销导致。暂无定论——可能需要性能分析。
2. **多 Agent 部署摩擦**（[#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401)）：用户经过数月多 agent 协作后提交了 21 个平台问题和 5 个文档问题，请求分类处理。重点包括：
   - 内联 base64 图片永久驻留在历史记录中，不受 `/compact` 压缩影响
   - 记忆召回在每个短查询时都触发，没有预算控制
   - 大型 shadow repo 的检查点 git gc 无界限
3. **MCP 集成失败**（[#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)）：多位用户无法连接 GitHub MCP 服务器；社区论坛反馈称其"奇葩"。
4. **ChatGPT 订阅缓存未命中**（[#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328)）：尽管请求字节完全相同，但缓存命中率为 0%，原因是缺少稳定的 `session-id` 请求头。

### 积极信号
- **Creator 插件 2.1.1**（[#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356)）表明插件生态系统维护活跃
- **语音聊天 PR**（[#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)）展示了对新型交互模态的投入
- **节点管理**（[#9442](https://github.com/agentscope-ai/QwenPaw/pull/9442)）直接回应了用户在新设备重装时报告的摩擦点

---

## 8. 积压关注

### 长期未回复的重要 Issue

| Issue | 时长 | 作者 | 主题 | 优先级 |
|-------|------|------|------|--------|
| [#1129](https://github.com/agentscope-ai/QwenPaw/issues/1129) | 约 9 个月 | heyu3913 | 技能到模型的路由（1 👍） | 功能 |
| [#8686](https://github.com/agentscope-ai/QwenPaw/issues/8686) | 约 1 个月 | BeiMu-new | 为插件提供文档化的数据目录 | 插件开发 |
| [#7966](https://github.com/agentscope-ai/QwenPaw/issues/7966) | 约 3 个月 | Dingyi-lol | 切换 provider 后会话损坏 | 稳定性 |
| [#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328) | 6 天 | ceragon | ChatGPT 订阅 0% 缓存命中率 | Provider |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 8 天 | hxx0611 | 容器重建导致插件依赖丢失 | Docker |

### 需要维护者关注的 PR

| PR | 时长 | 作者 | 规模 | 状态 | 阻塞 |
|----|------|------|------|------|------|
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | 约 2 个月 | lecheng2018 | XXXL | Open | 重排模型中心 |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | 约 1.5 个月 | AdityaxDeore | M | Open | 模型回退元数据（首次贡献者） |
| [#9313](https://github.com/agentscope-ai/QwenPaw/pull/9313) | 7 天 | BeiMu-new | M | Under Review | 记忆并发修复 |

---

**日报生成时间：** 2026-12-23  
**数据来源：** [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)  
**统计窗口：** 过去 24 小时

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate a technical report from English to Simplified Chinese. I need to:

1. Translate all the content accurately
2. Keep all Markdown structure (headings, tables, lists, etc.)
3. Keep URLs, code spans, numbers, dates, usernames, repository slugs, version tags as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

## Title: ZeroClaw Project Digest — 2026-12-23
ZeroClaw 项目日报 — 2026-12-23

## 1. Today's Overview
1. 今日概览

## 2. Releases
## 2. 发布情况

## 3. Project Progress
## 3. 项目进展

## 4. Community Hot Topics
## 4. 社区热点

## 5. Bugs & Stability
## 5. 缺陷与稳定性

## 6. Feature Requests & Roadmap Signals
## 6. 功能需求与路线图信号

## 7. User Feedback Summary
## 7. 用户反馈摘要

## 8. Backlog Watch
## 8. 待办事项关注

Let me go through carefully and translate all content:

---

## 1. Today's Overview

ZeroClaw maintains high velocity with **50 PRs updated** and **19 issues processed** in the last 24 hours. Activity is concentrated on the path toward **v1.0.0** (tracked in [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)), with significant movement on multi-provider support, security hardening, and memory backend expansion. No releases were published today. The community is particularly engaged around credential scoping, OAuth-enabled MCP servers, and cross-channel security refinements.

ZeroClaw 保持高开发速度，过去 24 小时内 **50 个 PR 更新**、**19 个 issue 处理**。活动集中在迈向 **v1.0.0** 的道路上（追踪于 [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)），多 provider 支持、安全加固和内存后端扩展均取得显著进展。

The project shows no releases today, with community focus on credential scoping, OAuth-enabled MCP servers, and cross-channel security improvements. 社区在凭证作用域、OAuth 支持的 MCP 服务器和跨通道安全改进方面尤为活跃。

## 2. Releases

**No new releases today.** The project remains on the v0.9.x series; v0.9.2 is anticipated as a near-term candidate based on PR #13336 targeting "v0.9.2 candidate".

**今日无新版本发布。** 项目仍维持在 v0.9.x 系列；基于 PR #13336 目标是 "v0.9.2 候选版"，预计 v0.9.2 将是近期候选版本。

## 3. Project Progress

### Merged / Closed PRs Today (12)

| PR | Author | Summary |
|----|--------|---------|
| [#13574](https://github.com/zeroclaw-labs/zeroclaw/pull/13574) | weare-linkrra | **feat(providers):** Added first-class `synap402` model-provider slot for Synap API |
| [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750) | RustLangLatam | **fix(channels/email):** Stopped automatic mail (auto-replies, bounces) from triggering agent turns and causing mail loops |

### 今日合并/关闭的 PR (12)

| PR | 作者 | 概述 |
|----|------|------|
| [#13574](https://github.com/zeroclaw-labs/zeroclaw/pull/13574) | weare-linkrra | **feat(providers):** 新增 Synap API 的 `synap402` 模型 provider 一级支持 |
| [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750) | RustLangLatam | **fix(channels/email):** 阻止自动邮件（自动回复、退信）触发 agent 对话轮次，避免邮件循环 |

### Active Development (Notable Open PRs)

### 活跃开发（值得关注的 Open PR）

| PR | Author | Scope | Risk |
|----|--------|-------|------|
| [#12449](https://github.com/zeroclaw-labs/zeroclaw/pull/12449) | chbgdn | **OAuth 2.1 + PKCE** for remote MCP servers | High |
| [#12999](https://github.com/zeroclaw-labs/zeroclaw/pull/12999) | NiuBlibing | **Structured model output** preservation across all providers | XL |
| [#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) | joalvaradon | **Emergency stop enforcement** in daemon (Phase 1 of #9390) | High |
| [#11286](https://github.com/zeroclaw-labs/zeroclaw/pull/11286) | IftekharUddin | **Gateway pairing tokens** bound to roster users | High |
| [#12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) | zhek | **MariaDB memory backend** with keyword recall | XL |
| [#12136](https://github.com/zeroclaw-labs/zeroclaw/pull/12136) | ump45nose | **Security hardening:** Forbid `/mnt`, `/media`, `/run/media`, Windows drive/UNC defaults | High |
| [#13592](https://github.com/zeroclaw-labs/zeroclaw/pull/13592) | guglielmo-io | **AIGROW** model provider addition | Medium |
| [#13057](https://github.com/zeroclaw-labs/zeroclaw/pull/13057) | philchacko | **TrustedRouter** model provider | Medium |
| [#13010](https://github.com/zeroclaw-labs/zeroclaw/pull/13010) | tidux | Desktop **RFC #7155 confirmation primitives** | Medium |
| [#13508](https://github.com/zeroclaw-labs/zeroclaw/pull/13508) | cqkking | **WeChat iLink** mid-turn steering | High |

| PR | 作者 | 范围 | 风险 |
|----|------|------|------|
| [#12449](https://github.com/zeroclaw-labs/zeroclaw/pull/12449) | chbgdn | **OAuth 2.1 + PKCE** 远程 MCP 服务器认证 | 高 |
| [#12999](https://github.com/zeroclaw-labs/zeroclaw/pull/12999) | NiuBlibing | 全 provider **结构化模型输出**保持 | 超大 |
| [#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) | joalvaradon | 守护进程**紧急停止强制执行**（#9390 第一阶段） | 高 |
| [#11286](https://github.com/zeroclaw-labs/zeroclaw/pull/11286) | IftekharUddin | 网关配对令牌绑定至花名册用户 | 高 |
| [#12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) | zhek | **MariaDB 内存后端**含关键词召回 | 超大 |
| [#12136](https://github.com/zeroclaw-labs/zeroclaw/pull/12136) | ump45nose | **安全加固：** 禁止 `/mnt`、`/media`、`/run/media`、Windows 盘符/UNC 默认路径 | 高 |
| [#13592](https://github.com/zeroclaw-labs/zeroclaw/pull/13592) | guglielmo-io | 新增 **AIGROW** 模型 provider | 中 |
| [#13057](https://github.com/zeroclaw-labs/zeroclaw/pull/13057) | philchacko | **TrustedRouter** 模型 provider | 中 |
| [#13010](https://github.com/zeroclaw-labs/zeroclaw/pull/13010) | tidux | 桌面端 **RFC #7155 确认原语** | 中 |
| [#13508](https://github.com/zeroclaw-labs/zeroclaw/pull/13508) | cqkking | **微信 iLink** 中途轮次转向 | 高 |

## 4. Community Hot Topics

## 4. 社区热点

### Most Active Issues (by comment volume)

### 评论最多的 Issue（按评论数排序）

1. **[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** — **RFC: Scoped use of operator-managed outbound credentials**
   - 30 comments | Author: CastelloBrancoTecnologia
   - **Signal:** Operators need to authorize agent tasks against services *without* exposing underlying credentials to the model, chat, or skill text. This RFC introduces a security layer/materiel change to the credential model.

1. **[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** — **RFC：操作员托管出站凭证的受限使用**
   - 30 条评论 | 作者：CastelloBrancoTecnologia
   - **信号：** 操作员需要对服务授权 agent 任务，但*不*向模型、对话或技能文本暴露底层凭证。此 RFC 为凭证模型引入了一层安全机制/物质变更。

2. **[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** — **Roadmap to v1.0.0**
   - 9 comments | Author: JordanTheJet
   - **Signal:** Community demand for transparency on release ordering and feature timelines. This tracker replaces the version plan in FND-001 §6.

2. **[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** — **v1.0.0 路线图**
   - 9 条评论 | 作者：JordanTheJet
   - **信号：** 社区要求发布顺序和功能时间线保持透明。此追踪器取代了 FND-001 §6 中的版本计划。

3. **[#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)** — **RFC: Remote Files tool with native host integration**
   - 8 comments | Author: CastelloBrancoTecnologia
   - **Signal:** Desire for an opt-in Rust-based Remote Files tool with operator-registered roots and scoped credential grants.

3. **[#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)** — **RFC：原生主机集成的远程文件工具**
   - 8 条评论 | 作者：CastelloBrancoTecnologia
   - **信号：** 需求一个可选的 Rust 实现远程文件工具，具备操作员注册的根目录和受限凭证授权。

4. **[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)** — **Write-only WebUI credential management**
   - 8 comments | Author: CastelloBrancoTecnologia
   - **Signal:** Dependency-linked to #12422; addresses bounded HTTP and agent-backed SSH foundations.

4. **[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)** — **WebUI 写操作凭证管理**
   - 8 条评论 | 作者：CastelloBrancoTecnologia
   - **信号：** 与 #12422 存在依赖关系；涉及受限 HTTP 和 agent 后端 SSH 基础设施。

5. **[#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672)** — **Workspace file and memory change history**
   - 7 comments | Author: dancingclaw | Priority: P2 | Risk: High
   - **Signal:** Long-standing request (open since March 2026) for change history tracking as agents frequently self-modify `SOUL.md`, `AGENTS.md`, etc.

5. **[#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672)** — **工作区文件和内存变更历史**
   - 7 条评论 | 作者：dancingclaw | 优先级：P2 | 风险：高
   - **信号：** 长期需求（自 2026 年 3 月开放至今），需要变更历史追踪功能，因为 agent 经常自我修改 `SOUL.md`、`AGENTS.md` 等文件。

## 5. Bugs & Stability

## 5. 缺陷与稳定性

Ranked by severity, all reported within the last 24 hours:

按严重程度排序，均为过去 24 小时内报告：

| Severity | Issue | Summary | Fix PR? |
|----------|-------|---------|---------|
| **S0 (?)** | [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) | Approval prompts on Slack, Discord, Lark, etc. render model-written arguments as markup (potential data loss/security risk) | — |
| **S1** | [#13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591) | AppImage fails to start on Wayland (`EGL_BAD_PARAMETER`) — workflow blocked | — |
| **S2** | [#11749](https://github.com/zeroclaw-labs/zeroclaw/issues/11749) | Email channel answers auto-replies/bounces, risking mail loops | [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750) ✅ 已合并 |
| **S2** | [#10373](https://github.com/zeroclaw-labs/zeroclaw/issues/10373) | Agent rename commits config before durable follower migrations complete | — |
| **S2** | [#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) | Memory recall misses saved facts, saves wrong answers, keeps both after correction | — |
| **CI** | [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | CI advisory scan failed (multiple RUSTSEC advisories: 2026-0691 through 2026-0704) | — |
| **High** | [#11644](https://github.com/zeroclaw-labs/zeroclaw/pull/11644) | Cron shell diagnostics leak to channels | Open PR |

| 严重级别 | Issue | 概述 | 修复 PR？ |
|----------|-------|---------|-----------|
| **S0（待定）** | [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) | Slack、Discord、飞书等渠道的审批提示将模型撰写的论证渲染为标记（潜在数据丢失/安全风险） | — |
| **S1** | [#13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591) | AppImage 在 Wayland 上无法启动（`EGL_BAD_PARAMETER`）—— 工作流受阻 | — |
| **S2** | [#11749](https://github.com/zeroclaw-labs/zeroclaw/issues/11749) | 邮件频道响应自动回复/退信，存在邮件循环风险 | [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750) ✅ 已合并 |
| **S2** | [#10373](https://github.com/zeroclaw-labs/zeroclaw/issues/10373) | Agent 重命名在持久跟随者迁移完成前提交配置 | — |
| **S2** | [#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) | 内存召回遗漏已保存事实、保存错误答案、修正后两者并存 | — |
| **CI** | [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | CI 安全通告扫描失败（RUSTSEC 通告：2026-0691 至 2026-0704） | — |
| **高** | [#11644](https://github.com/zeroclaw-labs/zeroclaw/pull/11644) | Cron shell 诊断信息泄漏至渠道 | Open PR |

**Key concern:** The S0-class markup rendering bug (#12922) warrants priority review; while exploitation requires attacker-controlled content read by the model first, the risk profile is non-trivial.

**关键关注点：** S0 级别的标记渲染缺陷（#12922）应优先审查；虽然利用需要攻击者控制的内容先被模型读取，但风险等级不容忽视。

## 6. Feature Requests & Roadmap Signals

## 6. 功能需求与路线图信号

### New Feature Requests Today

### 今日新增功能需求

| Issue | Title | Author |
|-------|-------|--------|
| [#13604](https://github.com/zeroclaw-labs/zeroclaw/issues/13604) | Honor configured fallback in `VoiceWakeChannel::new` | Audacity88 |
| [#13603](https://github.com/zeroclaw-labs/zeroclaw/issues/13603) | Validate `transcription.default_provider` against configured providers | Audacity88 |
| [#13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) | Vector and hybrid recall for PostgreSQL memory backend | zhek |
| [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | Add opt-in pre-turn decision model layer for routing | cqkking |

| Issue | 标题 | 作者 |
|-------|-------|--------|
| [#13604](https://github.com/zeroclaw-labs/zeroclaw/issues/13604) | `VoiceWakeChannel::new` 中遵循配置的备用方案 | Audacity88 |
| [#13603](https://github.com/zeroclaw-labs/zeroclaw/issues/13603) | 校验 `transcription.default_provider` 与已配置 provider 的一致性 | Audacity88 |
| [#13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) | PostgreSQL 内存后端支持向量和混合召回 | zhek |
| [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | 新增可选的事前轮次决策模型路由层 | cqkking |

### Likely Near-Term Additions (based on active PRs)

### 基于活跃 PR 的近期可能新增

- **Model providers:** AIGROW, Synap, TrustedRouter (all with open PRs)
- **Memory backends:** MariaDB (#12807), PostgreSQL vector search (#13585)
- **OAuth-enabled MCP:** PKCE flow for remote MCP servers (#12449)
- **WeChat iLink** mid-turn steering (#13508)
- **Desktop confirmation primitives** per RFC #7155 (#13010)
- **Emergency stop** daemon enforcement (#12797)

- **模型 provider：** AIGROW、Synap、TrustedRouter（均有 open PR）
- **内存后端：** MariaDB（#12807）、PostgreSQL 向量搜索（#13585）
- **OAuth 化 MCP：** 远程 MCP 服务器 PKCE 流程（#12449）
- **微信 iLink** 中途轮次转向（#13508）
- **桌面确认原语** 遵循 RFC #7155（#13010）
- **紧急停止** 守护进程强制执行（#12797）

## 7. User Feedback Summary

## 7. 用户反馈摘要

### Pain Points Reported

### 报告的痛点

1. **Mail loops from email auto-responses** — Reported by RustLangLatam; now fixed in [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750). Users experienced degraded behavior when auto-replies triggered agent turns and responses bounced back.

1. **邮件自动回复导致的邮件循环** — 由 RustLangLatam 报告；已于 [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750) 修复。用户遭遇自动回复触发 agent 对话轮次、退信反弹导致的降级行为。

2. **Memory recall unreliability** — User `jamesdwilson` (Telegram channel) reported that memory incorrectly misses saved facts, saves wrong answers, and keeps duplicates after correction. Impacts trust in the memory system.

2. **内存召回不可靠** — 用户 `jamesdwilson`（Telegram 频道）报告内存错误遗漏已保存事实、保存错误答案、修正后仍保留重复项。影响对内存系统的信任。

3. **AppImage Wayland incompatibility** — User `J-PC` blocked from using the desktop app on Wayland sessions; `EGL_BAD_PARAMETER` prevents WebKitWebProcess startup.

3. **AppImage 与 Wayland 不兼容** — 用户 `J-PC` 在 Wayland 会话中无法使用桌面应用；`EGL_BAD_PARAMETER` 导致 WebKitWebProcess 无法启动。

4. **Cron diagnostics leaking** — Shell command output (stdout/stderr) forwarded to delivery channels, potentially leaking command text and internal paths (#11644).

4. **Cron 诊断信息泄漏** — Shell 命令输出（stdout/stderr）被转发至投递渠道，可能泄漏命令文本和内部路径（#11644）。

5. **Approval prompt markup rendering** — Cross-channel issue (Slack, Discord, Lark) where model-written approval arguments render as raw markup rather than formatted content (#12922).

5. **审批提示标记渲染问题** — 跨渠道问题（Slack、Discord、飞书），模型撰写的审批论证被渲染为原始标记而非格式化内容（#12922）。

### Positive Signals

### 正面信号

- Strong community engagement on security architecture (credentials, pairing tokens, sandbox policies)
- Active RFC process with 30+ comments on critical security RFCs
- Multi-contributor provider expansion reflects growing ecosystem adoption

- 社区在安全架构方面高度活跃（凭证、配对令牌、沙箱策略）
- 关键安全 RFC 流程活跃，收到 30+ 条评论
- 多贡献者扩展 provider 反映出生态系统采用率不断增长

## 8. Backlog Watch

## 8. 待办事项关注

### Issues Requiring Maintainer Attention

### 需要维护者关注的 Issue

| Issue | Age | Priority | Title |
|-------|-----|----------|-------|
| [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) | ~9 months | P2 | Workspace file and memory change history |
| [#7821](https://github.com/zeroclaw-labs/zeroclaw/pull/7821) | ~6 months | High | Canonical `sandbox_policy` schema (security) |
| [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) | ~1 month | — | Track retirement of Python SSH task helper (maintainer action: set assignee) |
| [#12198](https://github.com/zeroclaw-labs/zeroclaw/pull/12198) | ~2 months | Medium | Transcription default_provider fallback (status: blocked) |
| [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | 1 day | High | CI advisory scan failures (RUSTSEC batch) |

| Issue | 存在时间 | 优先级 | 标题 |
|-------|---------|--------|-------|
| [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) | 约 9 个月 | P2 | 工作区文件和内存变更历史 |
| [#7821](https://github.com/zeroclaw-labs/zeroclaw/pull/7821) | 约 6 个月 | 高 | 规范化 `sandbox_policy` schema（安全） |
| [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) | 约 1 个月 | — | 追踪 Python SSH 任务辅助工具退役（需维护者操作：指定 assignee） |
| [#12198](https://github.com/zeroclaw-labs/zeroclaw/pull/12198) | 约 2 个月 | 中 | 转录 default_provider 备用方案（状态：阻塞） |
| [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | 1 天 | 高 | CI 安全通告扫描失败（RUSTSEC 批量） |

### Long-Standing Open PRs

### 长期存在的 Open PR

| PR | Age | Risk | Title |
|----|-----|------|-------|
| [#7821](https://github.com/zeroclaw-labs/zeroclaw/pull/7821) | ~6 months | High | Canonical `sandbox_policy` schema |
| [#11428](https://github.com/zeroclaw-labs/zeroclaw/pull/11428) | ~2.5 months | High | Canvas frame persistence across restarts |
| [#11741](https://github.com/zeroclaw-labs/zeroclaw/pull/11741) | ~2 months | Medium | Container `dist-broad` image variant |

| PR | 存在时间 | 风险 | 标题 |
|----|---------|------|-------|
| [#7821](https://github.com/zeroclaw-labs/zeroclaw/pull/7821) | 约 6 个月 | 高 | 规范化 `sandbox_policy` schema |
| [#11428](https://github.com/zeroclaw-labs/zeroclaw/pull/11428) | 约 2.5 个月 | 高 | Canvas 画布帧跨重启持久化 |
| [#11741](https://github.com/zeroclaw-labs/zeroclaw/pull/11741) | 约 2 个月 | 中 | 容器 `dist-broad` 镜像变体 |

---

**End of digest.** For real-time tracking, see [ZeroClaw Issues](https://github.com/zeroclaw-labs/zeroclaw/issues) and [Pull Requests](https://github.com/zeroclaw-labs/zeroclaw/pulls).

---

**日报结束。** 实时追踪请查看 [ZeroClaw Issues](https://github.com/zeroclaw-labs/zeroclaw/issues) 和 [Pull Requests](https://github.com/zeroclaw-labs/zeroclaw/pulls)。</think>



</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*