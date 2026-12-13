# OpenClaw 生态日报 2026-12-13

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-13 09:45 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the headings, body text, and tables
2. Preserve the exact Markdown structure
3. Keep all technical identifiers, URLs, usernames, version tags as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

---

# OpenClaw 项目摘要 — 2026-12-13

---

## 1. 今日概览

OpenClaw 保持高度活跃，过去 24 小时内共有 500 个 Issue 和 500 个 PR 进行了更新。项目关闭了 191 个 Issue，合并了 273 个 PR，显示出强劲的开发力度。最新 beta 版本（v2026.12.12-beta.2）集成了 GPT-6.3 Astra 与 Codex 运行时。重点关注方向包括：内存管理（ARM64 启动限制、SQLite 大规模性能）、会话稳定性（事件循环阻塞、transcript 恢复）以及多渠道可靠性（Telegram、Discord、Feishu 消息投递）。社区参与活跃，P0/P1 缺陷讨论热烈，多个 iOS UI 改进 PR 正在等待审核。

---

## 2. 版本发布

### v2026.12.12-beta.2
**发布日期：** 2026-12-12

**主要更新：**
- 集成 **GPT-6.3 Astra** 模型及配套 **Codex 运行时**
- 在支持的 OpenClaw 路由上启用**持续推理**功能
- 修复的相关 Issue：#218671、#218618、#218616、#218626（相关：#218613、#218621）
- 贡献者：@VACInc、@VictorSes

**说明：** 此 beta 版本推进了 OpenClaw 的模型选择能力。本版本无破坏性变更。

---

## 3. 项目进展

### 今日合并/关闭的 PR
项目完成了大规模重构和清理工作：

| PR | 标题 | 领域 | 规模 |
|----|------|------|------|
| [#220579](https://github.com/openclaw/openclaw/pull/220579) | remove plugin API types and entrypoints (2 of 2) | 插件 | M |
| [#220577](https://github.com/openclaw/openclaw/pull/220577) | remove plugin API types and entrypoints (1 of 2) | 插件 | M |
| [#220575](https://github.com/openclaw/openclaw/pull/220575) | remove plugin runtime services (2 of 2) | 插件 | M |
| [#220573](https://github.com/openclaw/openclaw/pull/220573) | remove plugin runtime services (1 of 2) | 插件 | S |
| [#220569](https://github.com/openclaw/openclaw/pull/220569) | remove plugin runtime, scope, and lifecycle | 插件 | M |
| [#220615](https://github.com/openclaw/openclaw/pull/220615) | remove SDK shared helpers (2 of 2) | SDK | M |
| [#220614](https://github.com/openclaw/openclaw/pull/220614) | remove SDK shared helpers (1 of 2) | SDK | M |
| [#220613](https://github.com/openclaw/openclaw/pull/220613) | remove SDK test helpers (2 of 2) | SDK | M |
| [#220612](https://github.com/openclaw/openclaw/pull/220612) | remove SDK test helpers (1 of 2) | SDK | M |
| [#220611](https://github.com/openclaw/openclaw/pull/220611) | remove command, Gateway, and tool SDK (2 of 2) | SDK | M |
| [#220568](https://github.com/openclaw/openclaw/pull/220568) | remove plugin metadata and module loading (2 of 2) | 插件 | S |
| [#220567](https://github.com/openclaw/openclaw/pull/220567) | remove plugin metadata and module loading (1 of 2) | 插件 | S |
| [#220566](https://github.com/openclaw/openclaw/pull/220566) | remove plugin generation and instances | 插件 | M |
| [#220562](https://github.com/openclaw/openclaw/pull/220562) | remove provider runtime and policy (1 of 2) | 插件 | M |
| [#220452](https://github.com/openclaw/openclaw/pull/220452) | align guards after source cleanup | CI | XS |

**重要进展：** @vincentkoc 完成了大规模源代码清理，移除了插件、SDK 及相关子系统中

的冗余注释（#215294）。此次清理在不改变行为的前提下提升了代码可维护性。

### 待审核的开放 PR

| PR | 标题 | 领域 | 状态 | 优先级 |
|----|------|------|------|----------|
| [#220524](https://github.com/openclaw/openclaw/pull/220524) | stop cache prewarms on sessions with caching turned off | agents | OPEN | P2 |
| [#220544](https://github.com/openclaw/openclaw/pull/220544) | share memory index, Knowledge scribe and wiki test fixtures | extensions | 👀 maintainer 待审 | P2 |
| [#219831](https://github.com/openclaw/openclaw/pull/219831) | let users sign in to Kilo Gateway with OAuth | extensions: kilocode | 📣 待补充证明材料 | P2 |
| [#220570](https://github.com/openclaw/openclaw/pull/220570) | keep the exact text Telegram users quote when they reply | channel: telegram | OPEN | P2 |
| [#217798](https://github.com/openclaw/openclaw/pull/217798) | hand a Talk room a request and deliver its answer there | channel: nextcloud-talk | OPEN | P2 |
| [#220572](https://github.com/openclaw/openclaw/pull/220572) | share delivery and recovery for streamed replies | channel: feishu | OPEN | P2 |

**iOS UI 改进（均由 @vyctorbrzezowski 提交，等待作者处理）：**
- [#220543](https://github.com/openclaw/openclaw/pull/220543) — 在状态栏中显示失败回复的阻塞状态（P2）
- [#220540](https://github.com/openclaw/openclaw/pull/220540) — 将连接问题表单修复置于底部（P2）
- [#220516](https://github.com/openclaw/openclaw/pull/220516) — 在聊天状态栏中显示待创作者审批状态（P2）
- [#220505](https://github.com/openclaw/openclaw/pull/220505) — 每个斜杠命令单行显示（P2）
- [#220545](https://github.com/openclaw/openclaw/pull/220545) — Toast 消息不加句号（P3）

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 状态 | 优先级 |
|-------|------|--------|------|----------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway 在捕获大型外部插件时阻塞数分钟（2026.9.6 回归） | 92 | OPEN | P0 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 降低 Gateway 在受限 ARM64 主机上的启动内存占用 | 32 | OPEN | P2 |
| [#119720](https://github.com/openclaw/openclaw/issues/119720) | 同步 Agent 持久化在大规模场景下阻塞事件循环 | 30 | CLOSED | P1 |
| [#48003](https://github.com/openclaw/openclaw/issues/48003) | 引导模式下无法在单轮中注入主会话消息 | 22 | CLOSED | P1 |
| [#205007](https://github.com/openclaw/openclaw/issues/205007) | 关于设备接管的安

全问题 | 20 | CLOSED | P2 |

核心问题分析表明，#160959 是由于 2026 年 9 月引入的回归缺陷，导致拥有大型外部/工作区插件的用户在启动和模型运行时重新发布时出现阻塞。此外，ARM64 Linux 用户在 1 GiB cgroup 限制下也面临启动失败的困境。

#119720 和 #48003 已通过相关修复得到部分解决，验证了非阻塞会话管理的重要性。

---

## 5. 缺陷与稳定性

### 关键缺陷（P0）

| Issue | 标题 | 影响 | 状态 |
|-------|------|------|------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway 阻塞数分钟（插件捕获回归） | 崩溃循环 | OPEN |
| [#194664](https://github.com/openclaw/openclaw/issues/194664) | Codex 保护性续写阻止后续对话 | 发布阻塞 | CLOSED |
| [#213334](https://github.com/openclaw/openclaw/issues/213334) | Windows 上 npm 全局安装的权限检测失败 | 发布阻塞 | OPEN |

### 高优先级缺陷（P1）

| Issue | 标题 | 影响 | 状态 |
|-------|------|------|------|
| [#119720](https://github.com/openclaw/openclaw/issues/119720) | 同步 Agent 持久化阻塞事件循环 | 消息丢失、崩溃循环 | CLOSED |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) | Signal 渠道上工具调用前的助手文本被丢弃 | 会话状态 | OPEN |
| [#192524](https://github.com/openclaw/openclaw/issues/192524) | 2026.10.10 拒绝通过 aws-sdk 认证提供程序调度 agentTurn | 认证提供程序 | OPEN |
| [#200148](https://github.com/openclaw/openclaw/issues/200148) | macOS /restart 在 Gateway 关闭失败后挂起 | 崩溃循环 | OPEN |
| [#142610](https://github.com/openclaw/openclaw/issues/142610) | 会议语音咨询因"Gateway 正在引流"失败 | 消息丢失 | OPEN |
| [#206320](https://github.com/openclaw/openclaw/issues/206320) | 自 2026.11.10 起 Codex 线程忽略工作区规则 | 其他 | OPEN |
| [#218558](https://github.com/openclaw/openclaw/issues/218558) | 来自隐身会话的子 Agent 在推理前终止 | 会话状态 | OPEN |
| [#196358](https://github.com/openclaw/openclaw/issues/196358) | 人工修正需等待任务完成而非实时引导 | 会话状态 | OPEN |
| [#218384](https://github.com/openclaw/openclaw/issues/218384) | QwenCloud 400 "下载多模态文件超时" | 消息丢失 | OPEN |

### 值得注意的中等优先级缺陷（P2）

| Issue | 标题 | 渠道/领域 |
|-------|------|----------|
| [#209573](https://github.com/openclaw/openclaw/issues/209573) | 长会话累积 79k+ 条 transcript 事件 | 会话状态 |
| [#212210](https://github.com/openclaw/openclaw/issues/212210) | 慢速链接被心跳检测判定为死亡（产生高昂的重连循环） | Gateway |
| [#218632](https://github.com/openclaw/openclaw/issues/218632) | Discord 原生执行审批卡片从未发送 | Discord |
| [#202741](https://github.com/openclaw/openclaw/issues/202741) | Telegram 原生附件未投递至 Telegram | Telegram |
| [#204283](https://github.com/openclaw/openclaw/issues/204283) | Discord 提供程序自 2026.11.7 起无法到达客户端初始化 | Discord |

**待合并的缺陷修复 PR：**
- [#220524](https://github.com/openclaw/openclaw/pull/220524) — 缓存预热逻辑修复（agents）
- [#220570](https://github.com/openclaw/openclaw/pull/220570) — Telegram 引用文本保留

---

## 6. 功能请求与路线图信号

### 高影响力功能请求

| Issue | 标题 | 评论数 | 状态 |
|-------|------|--------|------|
| [#138279](https://github.com/openclaw/openclaw/issues/138279) | 为 aarch64 发行 Linux companion 构建（deb + AppImage） | 11 | CLOSED（已失效） |
| [#212209](https://github.com/openclaw/openclaw/issues/212209) | 允许运维在不关闭视觉的情况下关闭 Agent 桌面控制 | 4 | CLOSED |
| [#217293](https://github.com/openclaw/openclaw/issues/217293) | 在 iOS 原生聊天中内联链接旁显示网站图标 | 4 | CLOSED |
| [#203775](https://github.com/openclaw/openclaw/issues/203775) | 聚焦周 5：在 macOS 上显示 Agent 活动的桌面龙虾 | 3 | OPEN |

### 路线图信号

1. **ARM64 Linux 支持：** 对官方 aarch64 构建的需求强烈（#138279）。Windows ARM companion 已存在，期待实现对等支持。

2. **OAuth 认证：** Kilo Gateway OAuth PR（#219831）表明即将扩展扩展的身份验证选项。

3. **Nextcloud Talk 集成：** PR #217798 添加了可选的基于房间的请求/应答投递，标志渠道扩展。

4. **桌面可见性：** 功能请求 #203775 提议"桌面龙虾"Agent 状态指示器，解决"隐形 Agent"用户体验问题。

5. **内存管理：** Issues #192547 和 #209573 预示即将开展资源受限部署和长会话优化工作。

---

## 7. 用户反馈摘要

### 痛点

| 类别 | Issue | 用户影响 |
|------|-------|----------|
| **内存限制** | ARM64 启动失败（#192547） | 边缘设备/Raspberry Pi 用户无法可靠运行 OpenClaw |
| **会话规模** | 长会话累积 79k+ 事件（#209573） | 单轮延迟增长，/new 无法缓解 |
| **多渠道可靠性** | Telegram 附件未投递（#202741）、Discord 审批静默（#218632） | 用户在各消息平台遭遇静默失败 |
| **插件加载** | 大型插件导致 Gateway 阻塞数分钟（#160959） | 开发工作流中断 |
| **人工引导** | 修正需等待任务完成（#196358） | 无法实时修改任务 |

### 正面反馈指标

- Issues #119720 和 #48003 在部分/完全修复后关闭，显示积极的缺陷处理态度
- iOS UI 改进管线中多个项目（#220543、#220516、#220505）表明对移动体验的投入
- Kilo Gateway OAuth 支持（#219831）满足开发者身份验证需求
- Telegram 引用文本保留（#220570）提升对话保真度

---

## 8. 积压待办关注

### 长期未回复的重要 Issue

| Issue | 标题 | 时长 | 评论数 | 优先级 | 需求 |
|-------|------|------|--------|----------|------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway 阻塞数分钟（插件捕获） | ~3 个月 | 92 | P0 | maintainer review、source repro |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | ARM64 启动内存 | ~1.5 个月 | 32 | P2 | source repro |
| [#209573](https://github.com/openclaw/openclaw/issues/209573) | 长会话事件累积 | ~2 周 | 4 | P2 | needs-info |
| [#218558](https://github.com/openclaw/openclaw/issues/218558) | 隐身会话子 Agent 启动后消亡 | ~2 天 | 4 | P1 | needs-info |
| [#218384](https://github.com/openclaw/openclaw/issues/218384) | QwenCloud 多模态超时 | ~2 天 | 3 | P1 | needs-live-repro |

### 需要 Maintainer 关注的 PR

| PR | 标题 | 状态 | 优先级 |
|----|------|------|----------|
| [#220544](https://github.com/openclaw/openclaw/pull/220544) | share memory index, Knowledge scribe and wiki test fixtures | 👀 maintainer 待审 | P2 |
| [#219831](https://github.com/openclaw/openclaw/pull/219831) | let users sign in to Kilo Gateway with OAuth | 📣 待补充证明材料 | P2 |
| [#217798](https://github.com/openclaw/openclaw/pull/217798) | hand a Talk room a request and deliver its answer there | 📣 待补充证明材料 | P2 |

### 标记为失效的 Issue

- [#138279](https://github.com/openclaw/openclaw/issues/138279) — Linux ARM 构建（P3，已失效）
- [#190151](https://github.com/openclaw/openclaw/issues/190151) — macOS 状态菜单"打开会话日志"（P2，已失效）
- [#190153](https://github.com/openclaw/openclaw/issues/190153) — macOS 调试设置开关（P2，已失效）
- [#195927](https://github.com/openclaw/openclaw/issues/195927) — Android Wear 回复投射（P2，已失效）

---

*本摘要基于 OpenClaw 仓库数据生成 — 2026-12-13*</think>



---

## 横向生态对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese, preserving all Markdown structure, tables, formatting, and technical identifiers. Let me carefully translate this report section by section.

Key things to remember:
- Preserve all Markdown structure
- Keep all tables as-is
- Keep URLs, project names, version tags, issue numbers verbatim
- Use natural technical Chinese register
- No markdown fences around the output
- Output ONLY the translation

Let me translate this carefully, section by section.
</think>


# Personal AI Agent 开源生态 — 跨项目对比报告
**日期：** 2026-12-13 | **范围：** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. 生态概览

个人 AI 助手与 Agent 开源生态正处于**高速增长阶段**，五个被追踪的项目中，每个都在至少一个子系统中表现出活跃的开发状态。格局正在分化：**OpenClaw** 和 **Hermes Agent** 作为宽能力、多通道平台，拥有可观的社区基础；而 **QwenPaw** 和 **ZeroClaw** 则采用更加专业化的架构，分别面向开发者工具链和记忆优先范式。**IronClaw** 实际处于不活跃状态，其维护状态值得存疑。跨项目主题清晰浮现——记忆管理、多通道可靠性、OAuth 及身份提供者集成、非阻塞事件循环设计，同时出现在至少三个项目中。没有任何一个项目在所有维度上达到完整生产级稳定；每个项目都携带各自的风险面，这些风险反映了它们各自的架构权衡。

---

## 2. 活动量对比

| 指标 | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|------|----------|--------------|----------|---------|----------|
| **Issue 更新数（24h）** | 500 | 50 | 0 | 7 | 13 |
| **Issue 开放数** | 309 | 45 | 0 | 7 | 13 |
| **Issue 关闭数（24h）** | 191 | 5 | 0 | 0 | 0 |
| **PR 更新数（24h）** | 500 | 50 | 0 | 13 | 50 |
| **PR 开放数** | 227 | 41 | 0 | 10 | 47 |
| **PR 合并/关闭数（24h）** | 273 | 9 | 0 | 3 | 3 |
| **Release（24h）** | 1 个 beta | 1 个 stable + 2 个 canary（1 个 RED） | 0 | 0 | 0 |
| **最新 Release** | v2026.12.12-beta.2 | v1.0.3（stable） | — | v2.3.1b3（参考用） | — |
| **合并率（已关闭 PR / 总 PR）** | 54.6% | 18.0% | — | 23.1% | 6.0% |
| **活跃层级** | 第一梯队 | 第二梯队 | 不活跃 | 第三梯队 | 第二至三梯队 |

**观察：**

- **OpenClaw** 在原始体量上占据绝对主导——是次活跃项目 10 倍的 Issue 和 PR 活动量。其 54.6% 的合并率表明代码集成效率强劲，而非仅仅是讨论噪音。
- **Hermes Agent** 维持着稳定的发布节奏，v1.0.3 已发版，但 **RED canary** 表明 CI/CD 存在不稳定性，如不及时处理可能动摇用户信心。
- **ZeroClaw** PR 流量高（50 个），但合并率仅 6%——表明存在评审瓶颈或保守合并策略，而非低活跃度。
- **QwenPaw** Issue 体量最低（7 个），但实际合并的 bug 修复 PR 比例最高（3 / 13 = 23%），呈现出聚焦、质量优先于数量的开发模式。
- **IronClaw** 过去 24 小时**零活动**，应标记为可能已废弃或处于深度维护状态。

---

## 3. OpenClaw 的定位

### 相比同类项目的优势

| 维度 | OpenClaw | vs Hermes Agent | vs QwenPaw | vs ZeroClaw |
|------|----------|-----------------|------------|-------------|
| **社区规模** | 高出一个数量级 | ~10 倍体量 | ~70 倍体量 | ~40 倍体量 |
| **发布节奏** | 每周 beta | Stable + canary | 预发布周期 | 无标签 Release |
| **通道广度** | 10+ 通道（Discord、Slack、Matrix、Telegram、Signal、飞书、Lark、Web、iOS 等） | 多通道 | Console + CLI 为主 | 记忆 + Web 为主 |
| **模型灵活性** | OpenAI、Anthropic、xAI、QwenCloud、Azure、OpenRouter | Nous 自有技术栈 | SDK + API | SDK 优先 |
| **架构** | Monorepo，捆绑 Codex runtime | 网关二进制独立 | SDK + Web 组件分离 | Rust 相关，Python 优先 |

### 技术路线差异

- **OpenClaw** 捆绑了自己的 **Codex runtime**，将**持久化推理**作为一等特性，是五个项目中最垂直整合的平台。其插件架构虽然正在活跃重构（今日 6 个 PR 移除插件 API 类型和入口点），但覆盖面仍比同类项目更广。
- **Hermes Agent** 将网关二进制与 Agent 分离，支持无头部署和云原生模式。其优势在于 TUI 优先设计和 RoomLink 基础设施。
- **ZeroClaw** 以**记忆优先架构**作为差异化核心——整个设计围绕记忆隔离、合并策略和向量注入展开。这在架构层面与其他将记忆作为次要特性的项目有本质区别。
- **QwenPaw** 以**开发者自托管**为目标，提供 SDK 通道、本地 Turso 数据库预览和 WebSocket 原生通信，是最具开发者导向的选项。

### 社区规模对比

OpenClaw 的社区在原始参与度指标上最大（92 条评论的 P0 线程、24 小时内 273 个 PR 合并）。然而 **Hermes Agent** 的 v1.0.3 stable 发布表明其社区正在走向成熟，具备企业级稳定性预期。**ZeroClaw** 在安全方向有强劲的社区参与度（PII 脱敏、bearer header 清理、S0 记忆隔离 bug 均获得多名贡献者响应）。

---

## 4. 跨项目共同技术关注点

以下需求**在多个项目中同时出现**，表明整个生态存在共同的技术需求：

### A. 记忆管理与可扩展性

| 项目 | 具体需求 | 优先级 |
|------|----------|--------|
| **OpenClaw** | 同步 Agent 持久化期间事件循环阻塞（#119720），长期会话累积至 79k+ 事件（#209573） | P1 |
| **ZeroClaw** | SQLite 静默覆盖被取代的记忆（#13310），清理记忆时误删他人记忆（#13308，**S0**），预算淘汰未在写事务中序列化（#13307） | S0–S2 |
| **Hermes Agent** | 会话授权委托问题（#165749），转录本水合减速 | P1–P2 |
| **QwenPaw** | 备份中对话历史可选携带（#9233） | 功能需求 |

**启示：** 记忆管理是跨项目最常见的技术挑战。各项目的处理方式不同——OpenClaw 通过持久化推理、ZeroClaw 通过合并策略、Hermes Agent 通过转录本索引——但底层问题（并发、规模、隔离）是共通的。

### B. 非阻塞网关 / 事件循环设计

| 项目 | 具体需求 | 优先级 |
|------|----------|--------|
| **OpenClaw** | 大型插件捕获时网关阻塞数分钟（#160959），大规模下同步持久化阻塞事件循环（#119720） | P0–P1 |
| **Hermes Agent** | Agent 委托子节点超时时间 child_timeout_seconds 在 API 心跳时重置（#165749） | P1 |
| **ZeroClaw** | 配置刷新生涯条件可能覆盖并发写入（#9284） | S2，P1 |

**启示：** 异步事件循环是一个共享的架构脆弱点。各项目正在收敛于对非阻塞 I/O 模式、事务隔离和队列管理的需求，以避免对无关操作的全局串行化。

### C. 多通道可靠性

| 项目 | 具体需求 | 优先级 |
|------|----------|--------|
| **OpenClaw** | Telegram 附件未送达（#202741），Discord 原生 exec 审批卡片从未发送（#218632），Signal 在工具调用前丢失 Assistant 文本（#101793） | P1 |
| **Hermes Agent** | Cron 任务在 Bot Chat 投递已结算后仍保持"delivery_queued"状态（#134092） | P2 |
| **ZeroClaw** | Forgejo Git 通道在 PR 评论中丢失 @mention（#13305） | S2 |
| **QwenPaw** | SDK 通道 WebSocket 升级返回 HTTP 500（#9219），WebSocket 握手时重复 Date 头（#9226） | P2 |

**启示：** 多通道投递在所有项目中都是普遍挑战。具体的失败模式各异（WebSocket 协议冲突、原生通道协议差异、投递状态追踪漏洞），但底层需求——在异构传输层上实现可靠、有序、至少一次投递——是共同的。

### D. 身份提供者集成与安全

| 项目 | 具体需求 | 优先级 |
|------|----------|--------|
| **OpenClaw** | AWS SDK 身份提供者拒绝调度 AgentTurn（#192524），设备接管安全隐患（#205007，已关闭） | P1–P2 |
| **Hermes Agent** | 无头网关每 30 天因无恢复路径而终止（#135518） | P1 |
| **ZeroClaw** | Bearer header、URL 密码、凭证查询键未脱敏（#12553），模型请求中的 PII 脱敏（#13287） | S2，功能 |
| **QwenPaw** | 反向代理场景下的运行时 base-path 部署（#8719） | 功能 |

**启示：** 身份认证与安全正在成为收敛关注点。Bearer token 管理、凭证脱敏、OAuth 集成和长周期会话重新认证在各项目中均为活跃工作项。

---

## 5. 差异化分析

### 功能聚焦

| 项目 | 核心差异化 | 次要聚焦 |
|------|-----------|---------|
| **OpenClaw** | 多通道 Agent 平台，含持久化推理、Codex runtime 捆绑 | 插件生态、Steer 模式、桌面伴侣 |
| **Hermes Agent** | TUI 优先的 Agent 体验，含 RoomLink 基础设施、无头网关 | Cron 任务、协作工具、Nous Portal 云服务 |
| **QwenPaw** | 面向开发者自托管的 SDK，含 WebSocket 原生通道、CLI 工具 | 本地模型支持（llama.cpp）、Console Web UI |
| **ZeroClaw** | 记忆优先架构，含向量注入、合并策略 | Goal 系统、多 Agent 协作、隐私控制 |
| **IronClaw** | 未知（近期无活动） | — |

### 目标用户

| 项目 | 主要受众 | 部署模式 |
|------|---------|---------|
| **OpenClaw** | 高级用户、AI 爱好者、开发者 | 桌面端、移动伴侣、云端网关 |
| **Hermes Agent** | 开发者、TUI 爱好者、自托管用户 | CLI、无头网关、Nous Cloud |
| **QwenPaw** | 开发者、DevOps 工程师、自托管用户 | SDK 集成、Console Web、CLI |
| **ZeroClaw** | 注重隐私的用户、多 Agent 运营者 | Web、移动端、CLI |
| **IronClaw** | 未知 | — |

### 技术架构

| 项目 | 架构风格 | 持久化 | 向量策略 |
|------|---------|--------|---------|
| **OpenClaw** | Monorepo，捆绑 runtime | SQLite + 转录本目录 | 依赖模型 |
| **Hermes Agent** | 网关二进制独立，CLI + TUI | 基于会话，转录本索引 | GIL 优化读取 |
| **QwenPaw** | SDK + Console Web 分离 | 通过 Turso 使用 SQLite | SDK 通道 |
| **ZeroClaw** | 记忆优先，Rust 相关 Python | SQLite 含合并策略 | 可注入的向量管道 |
| **IronClaw** | 未知 | — | — |

---

## 6. 社区势能与成熟度

### 活跃层级

| 层级 | 项目 | 特征 |
|------|------|------|
| **第一梯队 — 高体量 / 快速迭代** | OpenClaw | 日均 500+ 条目，每周发版，大型社区，P0 bug 快速响应 |
| **第二梯队 — 活跃 / 中等速度** | Hermes Agent，ZeroClaw | 日均 50+ 条目，stable 发版，聚焦 bug 修复，路标规划中 |
| **第三梯队 — 聚焦 / 稳定开发** | QwenPaw | 体量低但修复率高，预发布，质量优先于数量 |
| **不活跃** | IronClaw | 零活动，可能已废弃或仅处于维护状态 |

### 快速迭代中的项目

- **OpenClaw：** 24 小时内合并 273 个 PR，表明 CI/CD 管道成熟且贡献者群体庞大。插件 API 重构（6 个 PR 移除类型、入口点和 runtime 服务）预示着 v1.0 或类似里程碑前的重大架构清理。
- **ZeroClaw：** PR 流量高（50 个，47 个开放），安全 bug 识别活跃。今日合并的 S0 记忆隔离漏洞（#13308）及多个 S2 修复表明正处于快速加固阶段。

### 趋于稳定中的项目

- **Hermes Agent：** v1.0.3 stable 发布，汇总 372 个 PR，标志着成熟化里程碑。隐患在于 **RED canary**——如果 CI/CD 可靠性下滑，将动摇 stable 标签的稳定性承诺。
- **QwenPaw：** 处于预发布状态，版本 v2.3.1b3。重点在 bug 修复（WebSocket、CLI、配置）而非新功能，表明正处于稳定版发布前的加固阶段。

---

## 7. 趋势信号

以下趋势从跨项目社区反馈中浮现，对 AI Agent 开发者和技术决策者具有参考价值：

### A. 记忆问题是普遍挑战
每个项目都在独立发现：**大规模 Agent 记忆管理是最难解决的未解决问题**。无论是 OpenClaw 的 79k 事件转录本累积、ZeroClaw 的 SQLite 合并混乱，还是 Hermes Agent 的转录本水合减速，底层问题都是一致的：**Agent 会话生成的状态量超出了当前架构的设计容量**。预计在未来 6–12 个月内，记忆管理 API、合并策略和分层存储将成为整个生态的标准特性。

### B. 非阻塞架构是基本要求
事件循环阻塞是所有项目中排名第一的可靠性投诉。生态正在收敛于对**全异步 I/O 模式**、**持久化层的事务隔离**和**避免全局串行化的队列管理**的需求。在这些平台上进行开发的工程师应预期异步优先 API 将成为主流。

### C. 多通道投递仍未解决
没有任何一个项目实现了跨所有消息通道的可靠、一致投递。失败模式多种多样——WebSocket 协议冲突、原生通道协议差异、投递状态追踪漏洞——但底层规律清晰：**构建一个真正多通道的 Agent 需要大量定制工程**，远超当前任何平台开箱即所能提供的。这既是差距，也是机会。

### D. 隐私与安全正在成为差异化因素
ZeroClaw 对 PII 脱敏（#13287）、bearer header 清理（#12553）和记忆隔离（S0 bug #13308）的关注，反映了**企业级和注重隐私的用户**对不向模型 API 泄露敏感数据的 Agent 平台日益增长的需求。随着 Agent 处理更多个人和组织数据，隐私保护架构将成为竞争差异化因素。

### E. OAuth 和企业级身份认证在各方均存在缺口
所有项目都有关于认证的活跃 Issue——从 Hermes Agent 的 30 天网关失效无恢复路径（#135518），到 OpenClaw 的 AWS SDK 身份提供者问题（#192524），再到 QwenPaw 的反向代理运行时 base-path 需求（#8719）。生态缺乏成熟的**企业级身份认证模式**（OAuth、OIDC、SSO、零宕机 token 刷新）。开发者应将身份认证视为反复出现的集成挑战。

### F. 本地模型支持优先级上升
QwenPaw 的 llama.cpp GPU 控制 PR（#8649）和 OpenClaw 的捆绑 Codex runtime 预示着一个趋势：**本地模型部署正成为一等用例**。随着模型成本上升和隐私要求收紧，支持本地模型（llama.cpp、Ollama、LM Studio、MLX）将从小众需求转向预期功能。

### G. IronClaw 的不活跃是一个警示
在快速迭代的生态中 24 小时零活动，表明要么已废弃，要么存在关键维护缺口。这强化了一个更广泛的生态趋势：**开源 AI Agent 项目需要持续的贡献者参与**才能保持可行性。IronClaw 留下的空白可能被社区参与度更强的竞争项目填补。

---

**报告生成时间：** 2026-12-13  
**数据来源：** OpenClaw（github.com/openclaw/openclaw）、Hermes Agent（github.com/nousresearch/hermes-agent）、IronClaw（github.com/nearai/ironclaw）、QwenPaw（github.com/agentscope-ai/QwenPaw）、ZeroClaw（github.com/zeroclaw-labs/zeroclaw）

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me go through it carefully and translate everything while following the rules:

1. Keep all Markdown structure
2. Keep URLs, version tags, issue numbers, etc. as-is
3. Use natural technical Chinese
4. Output only the translation, no preamble or fences

Let me translate section by section:

Title and date:
- "Hermes Agent Project Digest" → "Hermes Agent 项目简报"
- "Date:" → "日期："
- "Repository:" → "仓库："

Section 1 - Today's Overview:
- High velocity → 高迭代频率
- stable release (v1.0.3) dropped → 稳定版 (v1.0.3) 发布
- Desktop client → 桌面客户端
- session handling → 会话管理
- gateway component → 网关组件
- session authority → 会话授权
- state corruption → 状态损坏

Section 2 - Releases:
- Stable Release → 稳定版
- Patch release → 补丁版本
- Canary Releases → Canary 版本
- Status → 状态

Section 3 - Project Progress:
- Merged/Closed PRs → 已合并/已关闭 PR
- Notable merged contributions → 值得关注的合并贡献
- Keep...enabled → 保持...启用

Section 4 - Community Hot Topics:
- Most Active Issues → 最活跃的 Issue
- by comment count → 按评论数排序
- CI/CD Reliability → CI/CD 稳定性
- Desktop Performance → 桌面客户端性能
- Gateway Auth Expiration → 网关认证过期

Section 5 - Bugs & Stability:
- Critical Bugs → 严重缺陷
- High-Priority Bugs → 高优先级缺陷


- Notable Fixes Landed Today → 今日落地的修复
- GIL Contention → GIL 竞争

Section 6 - Feature Requests & Roadmap Signals:
- Active Feature Requests → 活跃的功能请求
- Roadmap Signal Analysis → 路线图信号分析
- Browser Extensions → 浏览器扩展
- Memory/kanban workflows → 看板/记忆工作流

Section 7 - User Feedback Summary:
- Pain Points → 痛点
- Use Cases Surfacing → 浮现的使用场景

Section 8 - Backlog Watch:
- Long-Unanswered Important Issues → 长期未回复的重要 Issue
- PRs Needing Maintainer Attention → 需要维护者关注的 PR

Section - Health Indicators:
- Health Indicators → 健康指标
- Elevated → 偏高
- Needs immediate CI investigation → 需要立即调查 CI 问题
- Auth expiration affecting production → 认证过期影响生产环境

Footer:
- Data source → 数据来源
</think>


# Hermes Agent 项目简报

**日期：** 2026年12月13日  
**仓库：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. 今日概览

Hermes Agent 项目在过去 24 小时内保持了高迭代频率，共更新了 50 个 Issue 和 50 个 PR。昨日发布了新的稳定版（v1.0.3），合并了自 v1.0.2 以来的约 372 个 PR，同时对应的 canary 版本也已可用。社区讨论主要集中在桌面客户端的缺陷，尤其是会话管理和 UI 响应相关问题；网关组件方面则围绕会话授权和状态损坏处理持续进行稳定性优化。社区参与度保持高涨，30 多个 Open Issue 中有活跃的讨论线程。

---

## 2. 版本发布

### v1.0.3（稳定版）
**发布日期：** 2026年12月12日  
**下载地址：** [Release 页面](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3)

- **补丁版本**，汇总了自 v1.0.2 以来合并的约 372 个 PR
- 全渠道发布：
  - 桌面应用（macOS .dmg/.zip、Windows 安装包、Linux AppImage）
  - Microsoft Store 应用
  - CLI
  - Docker
  - Hermes Cloud

### Canary 版本

| 构建版本 | 日期 | 状态 |
|---------|------|------|
| `canary.20261213T065224Z-v1.0.3` | 2026年12月13日 | ⚠️ **RED**（5 个失败任务） |
| `canary.20261212T203744Z-v1.0.3` | 2026年12月12日 | 可用 |

> ⚠️ **注意：** 最新 canary 构建有 5 个红色 CI 任务。详情见 [Issue #163973](https://github.com/NousResearch/hermes-agent/issues/163973)。

---

## 3. 项目进展

**过去 24 小时合并/关闭的 PR：** 9 个

今日值得关注的主要合并贡献：

| PR | 描述 | 领域 |
|----|------|------|
| [PR #169149](https://github.com/NousResearch/hermes-agent/pull/169149) | 支持 TIFF 图片的粘贴/上传，转换为 PNG | 桌面客户端 |
| [PR #169148](https://github.com/NousResearch/hermes-agent/pull/169148) | 保持 gpt-6.2-sol reasoning tier ladder 启用 | 推理 |
| [PR #169147](https://github.com/NousResearch/hermes-agent/pull/169147) | 将队列级别的锁持有移入 pendingInputs | TUI 重构 |
| [PR #169143](https://github.com/NousResearch/hermes-agent/pull/169143) | 批量上传解压失败时报告远程 tar 错误 | SSH 后端 |
| [PR #169141](https://github.com/NousResearch/hermes-agent/pull/169141) | 保持 offloaded 的 resume 读取不受 token 写入阻塞 | 网关 |
| [PR #169140](https://github.com/NousResearch/hermes-agent/pull/169140) | 在终端工具边界强制转换 string/float 类型的 timeout | 终端 |
| [PR #169139](https://github.com/NousResearch/hermes-agent/pull/169139) | 让 opt-in 的转录读取与 GIL 竞争隔离 | Web |
| [PR #169085](https://github.com/NousResearch/hermes-agent/pull/169085) | 将 HERMES_WEB_BUILD_LIGHT 应用于 Webapp 构建 | 安装/更新 |

---

## 4. 社区热点话题

### 最活跃的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 优先级 | 链接 |
|-------|------|--------|--------|------|
| #163973 | Canary 版本 canary.20261213T065224Z-v1.0.3 为红色状态 | 46 | P3 | [查看](https://github.com/NousResearch/hermes-agent/issues/163973) |
| #134092 | Bot Chat 投递完成后定时任务仍保持 "delivery_queued" 状态 | 12 | P2 | [查看](https://github.com/NousResearch/hermes-agent/issues/134092) |
| #96715 | 在 242 个运行时读取路径上 `hermes config set` 误报"不是有效的配置键" | 9 | P2 | [查看](https://github.com/NousResearch/hermes-agent/issues/96715) |
| #127684 | 桌面客户端 — 切换到长会话在首次渲染前阻塞数秒 | 6 | P2 | [查看](https://github.com/NousResearch/hermes-agent/issues/127684) |
| #135518 | Nous Portal 上的无头网关每 30 天宕机一次 | 5 | P1 | [查看](https://github.com/NousResearch/hermes-agent/issues/135518) |

### 分析

**CI/CD 稳定性 (#163973)：** 46 条评论的帖子表明社区对 canary 版本稳定性感到不满。用户正在积极追踪 CI 失败情况并要求提高透明度。

**桌面客户端性能 (#127684)：** 会话切换随应用运行时长而变慢，指向桌面客户端存在内存/资源泄漏——社区呼吁将其列为 v1.0.4 的优先事项。

**网关认证过期 (#135518)：** 6 个实例累计 9 次宕机且无任何恢复途径，是自托管部署的 **P1 可靠性问题**。

---

## 5. 缺陷与稳定性

### 严重缺陷（P1）

| 缺陷 | 概述 | 链接 |
|------|------|------|
| #135518 | 无头网关每 30 天宕机，无预警且无法恢复 | [查看](https://github.com/NousResearch/hermes-agent/issues/135518) |

### 高优先级缺陷（P2）

| 缺陷 | 组件 | 概述 | 修复 PR？ |
|------|------|------|----------|
| #134092 | Cron | Bot Chat 投递完成后任务仍保持 "delivery_queued" | — |
| #96715 | CLI | 配置校验器仅遍历 DEFAULT_CONFIG | — |
| #127684 | 桌面客户端 | 长会话切换阻塞数秒，随运行时长性能下降 | — |
| #145033 | 工具 | 全屏截图在 5K 显示器上忽略 max_image_dimension | — |
| #155907 | Cron | 正常多任务并发下出现 "database is locked" | — |
| #159591 | 网关 | 插件工具在桌面端聊天后端看到空的会话 surface | — |
| #165749 | Agent | delegation.child_timeout_seconds 在 API 心跳时重置 | — |
| #169128 | 网关 | State.db 损坏被误导性错误信息掩盖 | [PR #169137](https://github.com/NousResearch/hermes-agent/pull/169137) |
| #169095 | 桌面客户端 | 澄清卡片答案在点击"确认并继续"后静默丢失 | — |

### 今日落地的修复

- **TIFF 支持 (#169149)：** 桌面客户端现在支持剪贴板中的 TIFF 图片（macOS 上使用 Raycast 时常见）
- **推理层级修复 (#169148)：** gpt-6.2-sol 现已正确使用其 reasoning tier ladder
- **GIL 竞争优化 (#169139)：** 大型桌面历史记录读取不再阻塞 Python 线程

---

## 6. 功能请求与路线图信号

### 活跃的功能请求

| 请求 | 组件 | 投票数 | 链接 |
|------|------|--------|------|
| #149740 | 浏览器扩展 | — | [查看](https://github.com/NousResearch/hermes-agent/issues/149740) |
| #165985 | RoomLink HTTP 局域网 | 👍 1 | [查看](https://github.com/NousResearch/hermes-agent/issues/165985) |
| #93195 | 仪表盘认证（X-Remote-User） | 👍 1 | [查看](https://github.com/NousResearch/hermes-agent/issues/93195) |
| #165736 | 桌面客户端设置 UX 重新设计 | 👍 2 | [查看](https://github.com/NousResearch/hermes-agent/issues/165736) |
| #168390 | Neighbor → Palimpsest 2.2.0 目录更新 | — | [PR #168390](https://github.com/NousResearch/hermes-agent/pull/168390) |
| #169087 | Kanban per-write-scope 准入控制 | — | [PR #169087](https://github.com/NousResearch/hermes-agent/pull/169087) |

### 路线图信号分析

**浏览器扩展 (#149740)：** 创始愿景——"Agent 应该能做我能在相同网站、相同会话上做的事"——正在引发共鸣。考虑到项目的理念定位，这很可能是战略路线图的优先项。

**RoomLink 局域网支持 (#165985)：** 跨机器群组聊天在私有网络受阻，代表了自托管部署的一个缺口。预计将在下一个发布周期内修复。

**Kanban 改进 (#169087)：** per-write-scope 准入控制 PR 标志着正在消除全局序列化瓶颈的架构工作——这对多仓库工作流至关重要。

---

## 7. 用户反馈汇总

### 痛点

| 类别 | 问题 | 影响 |
|------|------|------|
| **桌面客户端 UX** | 会话切换缓慢，澄清卡片答案丢失 | 用户信任度和生产力 |
| **网关可靠性** | 30 天认证过期，无恢复路径 | 生产部署面临风险 |
| **CLI 配置** | 校验器拒绝有效的运行时配置键 | 开发者体验受损 |
| **Windows 安装** | 依赖项拼写错误导致 Python 3.11-3.13 安装失败 | 新用户入门受阻 |

### 浮现的使用场景

- **多机器自托管群组聊天** — 需要私有局域网部署（#165985）
- **认证反向代理** — 企业用户需要仪表盘的 X-Remote-User 支持（#93195）
- **真实浏览器集成** — 高级用户希望使用具有历史记录和 Cookie 的完整浏览器会话（#149740）
- **看板/记忆工作流** — Hermes 正被用于长期运行的项目管理任务

---

## 8. 待办事项关注

### 长期未回复的重要 Issue

| Issue | 存在时长 | 优先级 | 描述 | 链接 |
|-------|----------|--------|------|------|
| #135518 | 约 2 个月 | P1 | 无头网关每 30 天宕机 | [查看](https://github.com/NousResearch/hermes-agent/issues/135518) |
| #96715 | 约 4 个月 | P2 | 配置 set 校验器不完整 | [查看](https://github.com/NousResearch/hermes-agent/issues/96715) |
| #149740 | 约 1 个月 | P2 | 浏览器扩展功能请求 | [查看](https://github.com/NousResearch/hermes-agent/issues/149740) |
| #124733 | 约 2 个月 | P3 | Windows 安装拼写错误导致配置失败 | [查看](https://github.com/NousResearch/hermes-agent/issues/124733) |

### 需要维护者关注的 PR

| PR | 存在时长 | 描述 | 链接 |
|----|----------|------|------|
| #168390 | 约 1 天 | Neighbor → Palimpsest 目录更新（待审核） | [查看](https://github.com/NousResearch/hermes-agent/pull/168390) |
| #169087 | 约 1 天 | Kanban per-write-scope 准入控制（待审核） | [查看](https://github.com/NousResearch/hermes-agent/pull/169087) |
| #149251 | 约 1 个月 | 多聊天 Web 仪表盘插件（需要上游 status 路由） | [查看](https://github.com/NousResearch/hermes-agent/pull/149251) |

---

## 健康指标

| 指标 | 数值 | 评估 |
|------|------|------|
| Open Issue | 45 | ⚠️ 偏高——工作量持续高企 |
| Open PR | 41 | ✅ 与合并率相比比例健康 |
| Canary 状态 | RED | ⚠️ 需要立即调查 CI 问题 |
| P1 缺陷 | 1 | 🚨 认证过期影响生产环境 |
| 社区参与度 | 高 | ✅ 讨论活跃，氛围建设性 |

---

*生成时间：2026年12月13日*  
*数据来源：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content into natural Simplified Chinese
2. Preserve all Markdown structure exactly (headings, tables, lists, etc.)
3. Keep URLs, link targets, code spans, numbers, dates, version tags, issue/PR references as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

## 1. Today's Overview
QwenPaw demonstrates high development velocity...

## 2. Releases

## 3. Project Progress

## 4. Community Hot Topics

## 5. Bugs & Stability

## 6. Feature Requests & Roadmap Signals

## 7. User Feedback Summary

## 8. Backlog Watch

Let me translate carefully, maintaining the technical register.
</think>


# QwenPaw 项目日报 — 2026-12-13

## 1. 今日概览

QwenPaw 今日表现出**极高的开发活跃度**，过去 24 小时内共有 13 个 PR 和 7 个 Issue 更新。今日未发布新版本。项目呈现出积极的 Bug 修复态势，多个 WebSocket、CLI 和 Channel 相关修复已合并或处于评审中。一个值得注意的趋势是团队对边缘场景的鲁棒性投入——尤其是端口绑定、会话转录数据库恢复和 IPv6 主机处理——这表明项目正在深入解决生产部署层面的问题。社区参与度保持稳定，移动端 App 支持和可配置 AI 模型等特性请求获得了较高关注。

---

## 2. 版本发布

**今日无新版本发布。** 项目在 `main` 分支上继续开发，当前提交为 `daf4fbcc6ebaf3936bdf51ccac465cd2aa51932d`（Issue 报告中提及版本为 `2.3.1b3`）。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 标题 | 状态 | 影响 |
|----|------|------|------|
| [#9235](https://github.com/agentscope-ai/QwenPaw/pull/9235) | test(console): 稳定化 ToolsPage 加载恢复 dialog-close 测试 | Closed | 修复 Console CI 中 ToolsPage 加载恢复测试的间歇性超时 |
| [#9227](https://github.com/agentscope-ai/QwenPaw/pull/9227) | fix(chats): 容忍启动时缺失的会话级转录数据库 | Close-and-review-later | 防止 transcript_catalog.db 引用不存在的会话数据库时工作空间启动中止 |
| [#9226](https://github.com/agentscope-ai/QwenPaw/pull/9226) | fix(channels): 停止在 SDK WebSocket 升级时重复发送 Date | Close-and-review-later | 修复由 worker 和 Uvicorn 重复 Date 头导致的 WebSocket 握手失败 |

### 进行中的开放 PR

| PR | 标题 | 规模 | 关键变更 |
|----|------|------|----------|
| [#9233](https://github.com/agentscope-ai/QwenPaw/pull/9233) | feat(backup): 将会话历史设为可选 | L | 添加选项，在工作空间备份时排除大型会话历史 |
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | feat(local-models): 添加 llama.cpp GPU 控制和运行时自动更新 | L | 本地模型 GPU 支持三连 PR 的第一篇 |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) | feat(console): 支持运行时 base-path 部署 | XXXL | 无需重新构建 Console，即可通过反向代理在自定义路径下部署 |
| [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) | fix(cli): 在独立应用启动前发布绑定端口 | S | 修复 `--port 0` 场景下 Relay/Channel 读取到绑定前端口 0 的问题 |
| [#9229](https://github.com/agentscope-ai/QwenPaw/pull/9229) | fix(console): 保存时保持 MCP 工具权限面板打开 | S | 改进用户体验，在自动保存期间保持 MCP Tools & Permissions 面板开启 |
| [#9228](https://github.com/agentscope-ai/QwenPaw/pull/9228) | fix(channels): 避免 WebSocket 升级时重复 Date | XS | 防止 WebSocket 握手期间返回 HTTP 500 |
| [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224) | fix(agents): 在 agent API 基础 URL 中为 IPv6 主机加方括号 | XS | 按 RFC 3986 规范化 IPv6 URL（如 `[::1]:18765`）|
| [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) | fix(cli): 内联 chats create 不发送空 id | XS | 修复 `qwenpaw chats create` 内联表单返回 HTTP 422 |
| [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213) | docs(agents): 指导并行前台委托 | S | 在协作技能文档中补充并行 agent 委托说明 |
| [#9225](https://github.com/agentscope-ai/QwenPaw/pull/9225) | test(hub): 隔离 mock CLI 启动进程状态 | S | 改进 Hub CLI 启动测试的隔离性 |

---

## 4. 社区热点

### 最活跃的讨论

| Issue/PR | 标题 | 评论数 | 点赞数 | 分析 |
|----------|-------|--------|--------|------|
| [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) | [Feature]: 使滚动续写摘要模型可配置 | 2 | 0 | **用户需求：** 希望使用不同（更轻量/更快）的模型进行滚动摘要。目前硬编码为会话模型。 |
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) | 官方 QwenPaw 移动端 App | 2 | 1 | **用户需求：** 长期以来对 Android 移动端客户端的请求，用于安全连接自托管 QwenPaw。发起者提到已自行构建了临时解决方案。 |
| [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) | [Bug] `app --port 0` 导致 Relay 目标端口停留在 0 | 2 | 0 | **用户痛点：** 端口 0 自动分配失败导致内部路由中断 |
| [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) | [Bug]: 内联 `chats create` 返回 HTTP 422 | 2 | 0 | **用户痛点：** 文档中记录的使用方式实际无法工作 |
| [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | [Bug] SDK channel WebSocket 升级返回 HTTP 500 | 2 | 0 | **用户痛点：** SDK channel 测试在 WebSocket 升级时失败 |

### 深层主题

1. **CLI 可用性缺口**：多个 Issue（#9220、#9222、#9223）揭示了文档记录的 CLI 行为与实际实现之间的差异。
2. **生产环境加固**：WebSocket Date 头冲突（#9219、#9228、#9226）和会话转录数据库恢复（#9227）表明生产环境使用量在增长。
3. **移动端访问需求**：Issue #7976 自 2026 年 9 月开放至今，获得社区关注（1 个 👍），反映出对移动优先工作流的确切需求。

---

## 5. Bug 与稳定性

### 报告的 Bug（按严重程度/影响排序）

| Issue | 严重程度指标 | 修复 PR？ |
|-------|-------------|-----------|
| **#9219** — SDK channel WebSocket 升级返回 HTTP 500 | 影响 SDK channel 测试；Date 头冲突 | [#9228](https://github.com/agentscope-ai/QwenPaw/pull/9228) 开放中，[#9226](https://github.com/agentscope-ai/QwenPaw/pull/9226) 已合并 |
| **#9220** — `app --port 0` 导致 Relay 停留在端口 0 | 生产部署阻塞；内部路由中断 | [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) 开放中 |
| **#9222** — 内联 chats create 返回 HTTP 422 | CLI 可用性退化；文档记录的使用方式失败 | [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) 开放中 |
| **#9234** — AI Code Review 留下旧审批待处理 | 延迟 30 天的失败通知；CI 噪音 | 尚无 |
| **#9232** — ToolsPage 加载恢复测试超时 | CI 测试不稳定；间歇性失败 | [#9235](https://github.com/agentscope-ai/QwenPaw/pull/9235) 已合并 |

### 稳定性评估

**积极信号：**
- 今日合并 3 个 WebSocket 和启动可靠性相关 Bug 修复
- 测试基础设施修复（#9235、#9225）提升了 CI 信心
- 会话转录数据库恢复改进（#9227）防止启动失败

**需关注问题：**
- AI Code Review 工作流（#9234）产生过时失败通知，暴露工作流自动化缺口
- 多个 CLI Bug 表明文档不完整或实现漂移

---

## 6. 功能请求与路线图信号

### 新增功能请求

| Issue | 请求 | 可行性 | 备注 |
|-------|------|--------|------|
| [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) | 滚动续写摘要的 `summary_model` 可配置 | **高** | 扩展现有 `decision_model` 模式的清晰路径；解决资源优化问题 |
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) | 官方 Android 移动端 App | **中** | 长期需求；需要较大的维护投入 |

### 可能在下一版本发布的进行中功能

| PR | 功能 | 合并顺序 | 可预测性 |
|----|------|---------|---------|
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | llama.cpp GPU 控制 + 自动更新 | 1/3 | 三连 PR 链；阻塞后续功能 |
| [#9233](https://github.com/agentscope-ai/QwenPaw/pull/9233) | 备份时话历史设为可选 | 独立 | 打通轻量级工作空间迁移 |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) | 运行时 base-path 部署 | 独立 | 反向代理用户的重大 Console 增强 |

### 路线图信号

1. **本地模型支持**：PR 链（#8649 → #8647 → #8648）预示即将支持 llama.cpp/MLX 的 GPU 控制和自动更新
2. **部署灵活性**：Base-path 部署（#8719）+ IPv6 修复（#9224）表明团队正在关注多样化部署场景
3. **备份/迁移工具**：备份时话历史可选（#9233）满足企业工作空间可移植性需求

---

## 7. 用户反馈摘要

### 痛点

| 类别 | 证据 | 影响 |
|------|------|------|
| **CLI 文档缺口** | #9222：文档记录的内联 `chats create` 无法使用 | 用户对文档失去信任 |
| **生产端口绑定** | #9220：`--port 0` 破坏内部路由 | 阻塞容器环境中的动态端口分配 |
| **移动端访问** | #7976：用户自行构建了临时 App | 移动端工作流需求未得到满足 |
| **滚动摘要缺乏灵活性** | #9231：模型硬编码，限制资源优化 | 限制成本/性能调优空间 |

### 浮现的使用场景

- **企业反向代理部署**：Issue #8714 的解决方案为 #8719
- **轻量级工作空间迁移**：备份时不包含历史（#9233）
- **并行 Agent 委托**：文档更新 #9213 启用多 Agent 编排

### 满意度指标

- 社区贡献活跃：今日有 2 位首次贡献者（#9213、#9223）
- Bug 响应迅速：24 小时内完成 3 个 WebSocket 相关修复
- 测试稳定性投入：dialog-close 和 hub CLI 测试持续加固

---

## 8. 待办事项观察

### 需要维护者关注的 Issue

| Issue | 存在时间 | 状态 | 优先级信号 |
|-------|---------|------|-----------|
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) — 官方移动端 App | ~80 天 | 开放，1 个 👍 | 反复被提及；社区已有临时解决方案 |
| [#8714](https://github.com/agentscope-ai/QwenPaw/issues/8714) — Base-path 部署 | ~30 天 | 修复 PR #8719 开放中 | 大型 PR（XXXL）等待评审 |

### 停滞或长期搁置的 PR

| PR | 存在时间 | 状态 | 关注点 |
|----|---------|------|--------|
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) — llama.cpp GPU 控制 | ~34 天 | 评审中 | 三连 PR 第一篇；阻塞后续功能 |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) — 运行时 base-path | ~30 天 | 评审中 | 反向代理用户的关键需求；XXXL 规模可能拖慢评审 |

### 建议

1. **优先评审 #8649** — 本地模型 GPU 支持依赖于此 PR
2. **回应 #7976 的移动端路线图** — 社区期望官方表态
3. **评审 #8719 的 base-path 功能** — 大型 PR 处于评审状态；企业用户正等待

---

*日报基于 QwenPaw 仓库 2026-12-13 的活动数据生成。所有 GitHub 链接均指向 https://github.com/agentscope-ai/QwenPaw。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code, identifiers as-is
4. Use natural technical Chinese - not literal word-for-word

Let me translate this carefully, maintaining the professional technical Chinese register.

Key terms to translate properly:
- ZeroClaw project name - keep as-is
- "Project Digest" - 项目摘要
- "Today's Overview" - 今日概览
- "Releases" - 发版
- "Project Progress" - 项目进展
- "Community Hot Topics" - 社区热点
- "Bugs & Stability" - 缺陷与稳定性
- "Feature Requests & Roadmap Signals" - 功能请求与路线图信号
- "User Feedback Summary" - 用户反馈总结
- "Backlog Watch" - 积压事项关注

I need to be careful with:
- Issue/PR titles - translate meaning but preserve identifiers
- Technical terms like "race condition", "data loss", etc.
- Table formatting
- List formatting

Let me translate section by section:
</think>


# ZeroClaw 项目摘要 — 2026-12-13

## 1. 今日概览

ZeroClaw 今日开发活跃度较高，过去 24 小时内共有 63 项更新（13 个 issue + 50 个 PR）。所有活动均为开放状态；今日无发版或合并记录。项目正在积极修复关键稳定性问题——共有三个 S0/S2 严重级别 bug 被提交或修复，其中涉及内存处理中的数据丢失漏洞以及配置持久化的竞态条件。功能开发持续推进，覆盖内存、渠道和 Web UI 等模块，当前有 20+ 个 PR 在各子系统上并行推进。维护者的关注重点集中在高风险安全修复和 v1.0.0 路线图追踪上。

---

## 2. 发版

**今日无新版本。**

路线图追踪 (#12712) 显示 v1.0.0 规划正在进行中，但自上一版本周期以来尚未切出新的版本标签。

---

## 3. 项目进展

### 最近 24 小时合并/关闭的 PR

| PR | 描述 | 风险 |
|----|------|------|
| **#13306** | 将 Android dist 构建限制为 2 个并发任务，与其他 ARM64 构建流程保持一致 | 低 |

今日仅关闭一个 PR（已合并）。该 CI 修复用于规范化 Android ARM64 构建的资源限制。

### 正在推进功能的重要开放 PR

| PR | 类别 | 概要 |
|----|------|------|
| **#12784** | memory | 预览本地原生 Turso 支持，用于新建存储 *（draft，寻求设计反馈）* |
| **#12360** | cost | 在 ZeroCode Chat、Native Code 和 Web 聊天中显示对话运行费用估算 |
| **#11882** | goal | 监督执行轮次和延迟控制 *（Goal V1 提案 5/12）* |
| **#12995** | goal | 编辑目标并以暂停状态启动 *（Goal V1）* |
| **#13150** | providers | 仅在设置了 vision 时包装工厂构建的 provider |
| **#13303** | web | 添加"跳转到最新"按钮 |
| **#13304** | web | 展开隐藏聊天时自动跟随最新消息 |
| **#12206** | web | 固定聊天输入框，仅滚动消息区域（100dvh 修复） |

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 焦点 |
|-------|------|--------|------|
| **#12712** | [追踪] v1.0.0 路线图 | 8 | 路线图规划、版本时序 |
| **#9284** | 配置刷新可能覆盖并发写入 | 7 | RpcDispatcher 竞态条件 |
| **#12447** | 支持作用域凭证的 Wazuh 调查工具 | 5 | SIEM 集成需求 |

**分析：**

- **v1.0.0 路线图追踪**引发了较多讨论——社区成员关注版本时序和功能优先级。
- **配置刷新竞态条件** (#9284) 已有 7 条评论，表明正在积极调试。该 P1/高风险 bug 涉及三步刷新操作，可能导致并发写入损坏。
- **Wazuh SIEM 集成** (#12447) 反映了安全运营场景对工具链的需求，涉及授权复用和告警触发。

### 评论最多的 PR（按互动热度排序）

| PR | 标题 | 核心主题 |
|----|------|----------|
| **#9447** | 拒绝截断响应和无效的流终止符 | 安全性、Anthropic provider 可靠性 |
| **#12784** | 预览本地原生 Turso | 本地数据库后端、依赖策略 |
| **#13092** | 收集发布后修复 | Goal 系统稳定性 |
| **#12995** | 编辑目标并以暂停状态启动 | Goal 系统用户体验 |

---

## 5. 缺陷与稳定性

### 关键缺陷（S0–S1）

| Issue | 标题 | 严重级别 | 状态 | 修复 PR？ |
|-------|------|----------|------|-----------|
| **#13308** | `memory clear` 同时删除了另一个 agent 的同名 key 内存 | **S0**（数据丢失/安全问题） | 开放 | 无 |
| **#9284** | 配置刷新可能覆盖并发写入 | **S2**（降级，高风险） | 开放 | 无 |
| **#12553** | Bearer 认证头、URL 密码、凭证查询键未做脱敏处理 | 高风险 | PR #12553 开放 | 有 |
| **#13294** | 工具直接读取 config.toml 而未走迁移链 | 高风险 | PR #13294 开放 | 有 |
| **#13292** | 配置保存时丢失设置项 | 高风险 | PR #13292 开放 | 有 |

### 高/中优先级缺陷

| Issue | 标题 | 严重级别 | 修复 PR？ |
|-------|------|----------|---------|
| **#13305** | Forgejo Git 渠道静默丢弃 PR 评论中的 @mention | S2 | PR #13311 |
| **#13309** | 快照 key 标题将笔记拆分为两个 memory | S2 | 无 |
| **#13267** | 无 embedder（默认配置）时内存注入失败 | S2 | 无 |
| **#13310** | SQLite 静默覆盖被替代的 memory | — | PR #13310 |
| **#13307** | 写入事务中未对预算检查/驱逐操作做序列化 | — | PR #13307 |
| **#13223** | HardwareRag 中的 Unicode 切片越界 panic | 低 | PR #13223 |
| **#12174** | Lark UTF-8 边界 panic | 中 | PR #12174 |

**重点关注：** S0 缺陷 (#13308) 关于内存隔离问题影响严重——共享 SQLite 数据库的 agent 可能意外删除彼此的内存。需要维护者立即介入审查。

---

## 6. 功能请求与路线图信号

### 用户提交的功能请求（Issues）

| Issue | 标题 | 可能进入 v1.0.0？ |
|-------|------|-------------------|
| **#13287** | 在模型请求中对身份证号等个人身份信息进行选择性脱敏 | 高优先级（隐私） |
| **#12447** | 支持作用域凭证的 Wazuh 调查工具 | 可能 |
| **#12041** | 补齐 Gitea/Forgejo 与 GitHub 的功能差距 | 大概率 |
| **#13258** | 无需重启 daemon 即可切换 agent 的模型 | 强烈的用户体验诉求 |
| **#13268** | 可选择退出 /ws/chat 的内存整合操作 | 小众但合理 |
| **#13301** | 向 Keenable 搜索 provider 传递可选的 `objective` 参数 | 小幅增强 |

### 路线图契合度
路线图追踪 (#12712) 将决定最终纳入范围，但涉及**安全/隐私**（#13287）、**多 forge 对等性**（#12041）和**运维灵活性**（#13258）的功能通常符合 v1.0.0 完善阶段的目标。

---

## 7. 用户反馈总结

### 痛点归纳

1. **内存隔离失效** — 用户反馈共享 SQLite 存储的 agent 会意外覆盖或删除彼此的内存（#13308, #13310）。这是**多租户安全层面的隐患**。
2. **配置不稳定** — 多份报告指出设置在保存或配对操作时被静默丢弃（#9284, #13292, #13294）。升级或重新配置的用户可能丢失自定义设置。
3. **Forgejo/Gitea 差距** — 使用非 GitHub forge 的社区成员反馈 mention 检测缺失和功能不对等问题（#13305, #12041）。
4. **内存整合开销** — 高级用户希望对整合操作的执行时机有更精细的控制，特别是在 WebSocket 连接场景下（#13268）。

### 典型使用场景

- **安全运营团队** 希望集成 Wazuh 以支持调查工作流（#12447）。
- **注重隐私的用户** 请求在调用模型 API 前对个人身份信息进行脱敏（#13287）。
- **本地优先用户** 对原生 Turso 支持感兴趣，以规避依赖策略的限制（#12784）。

---

## 8. 积压事项关注

### 需要维护者关注的问题

| Issue | 存在时长 | 标题 | 优先级 |
|-------|----------|------|--------|
| **#9284** | 约 5 个月 | 配置刷新可能覆盖并发写入 | P1，高风险 |
| **#9447** | 约 5 个月 | 拒绝截断响应和无效的流终止符（Anthropic） | 高风险 |
| **#12041** | 约 2 个月 | 补齐 Gitea/Forgejo 与 GitHub 的功能差距 | 增强需求 |
| **#11701** | 约 2 个月 | 文档：有界提交 agent 重命名恢复异常 | 低（文档） |

### 停滞的 PR

| PR | 存在时长 | 标题 | 阻塞原因 |
|----|----------|------|----------|
| **#12784** | 约 2 周 | 预览本地原生 Turso | 等待设计反馈 |
| **#11882** | 约 2 个月 | Goal V1 提案 5/12 | 依赖 #11881 |
| **#12995** | 约 10 天 | Goal V1：编辑目标并以暂停状态启动 | 依赖 #12973 |
| **#13150** | 约 5 天 | 仅在设置了 vision 时包装 provider | 依赖 #12612 |

---

**链接汇总**

- 路线图：https://github.com/zeroclaw-labs/zeroclaw/issues/12712
- 配置刷新缺陷：https://github.com/zeroclaw-labs/zeroclaw/issues/9284
- 内存隔离 S0 缺陷：https://github.com/zeroclaw-labs/zeroclaw/issues/13308
- Bearer 头脱敏：https://github.com/zeroclaw-labs/zeroclaw/pull/12553
- Wazuh 功能：https://github.com/zeroclaw-labs/zeroclaw/issues/12447
- Gitea 对等性：https://github.com/zeroclaw-labs/zeroclaw/issues/12041
- PII 脱敏：https://github.com/zeroclaw-labs/zeroclaw/issues/13287
- 本地 Turso：https://github.com/zeroclaw-labs/zeroclaw/pull/12784
- Goal V1 提案：https://github.com/zeroclaw-labs/zeroclaw/pull/11882
- Anthropic 可靠性：https://github.com/zeroclaw-labs/zeroclaw/pull/9447

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*