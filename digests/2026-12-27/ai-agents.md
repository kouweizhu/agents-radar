# OpenClaw 生态日报 2026-12-27

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-27 01:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me translate it carefully, following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, issue/PR references verbatim
4. Keep technical identifiers in original form
5. Use natural technical Chinese register

Let me translate section by section:

Title: "OpenClaw Project Digest" → "OpenClaw 项目动态"

Date, project info, category - straightforward translation.

Section 1: Today's Overview - translate naturally
Section 2: Releases - straightforward
Section 3: Project Progress - tables need careful translation
Section 4: Community Hot Topics - translate the descriptions and underlying needs
Section 5: Bugs & Stability - translate descriptions
Section 6: Feature Requests - translate
Section 7: User Feedback - translate pain points and positive signals
Section 8: Backlog Watch - translate summaries

Let me be careful with:
- Technical terms: Gateway RSS, A2A routing, MCP, FTS5, seccomp/Landlock, context budget, skip policy, etc.
- "Underlying need" sections should read naturally in Chinese
- Table headers and content
- Ensuring the Chinese reads like a developer newsletter, not a machine translation
</think>


# OpenClaw 项目动态

**日期：** 2026年12月27日  
**项目：** OpenClaw (github.com/openclaw/openclaw)  
**类别：** AI 智能体与个人 AI 助手（开源）

---

## 1. 今日概览

2026年12月27日，OpenClaw 表现出**高度活跃**状态，过去24小时内有500个 issues 和500个 PRs 产生更新。项目关闭了118个 issues 和168个 PRs，表明维护团队保持了强劲的响应速度。今日无新版本发布。社区围绕会话管理、上下文处理和跨平台稳定性积极反馈了大量问题，同时多项涉及安全敏感的变更正在 PR 流程中推进。当前最关键的问题集中在大型会话的内存管理和热重载后的 A2A 路由问题。

---

## 2. 版本发布

**今日无新版本发布。** 最新版本信息显示过去24小时内无新版本发布。

---

## 3. 项目进展

### 已合并/关闭的 Pull Requests（过去24小时内共168个）

| PR | 描述 | 作者 | 影响范围 |
|----|------|------|----------|
| [#232605](https://github.com/openclaw/openclaw/pull/232605) | **修复：无需重启 Gateway 即可应用新的 A2A 智能体路由** | kitiyeung | 会话状态，用户体验摩擦 |
| [#233685](https://github.com/openclaw/openclaw/pull/233685) | 修复：在追踪记录中保留定时任务通知和后台模型使用情况 | roboclaw-bot | 会话状态 |
| [#233545](https://github.com/openclaw/openclaw/pull/233545) | 修复：将重启后恢复的命令输出显示为折叠块 | daniel-lxs | 用户体验摩擦 |

### 今日重要进展：

- **A2A 路由修复** — PR #232605 关闭了 issue #232579，解决了配置热重载后 A2A 仍使用旧绑定进行路由的关键 bug
- **追踪能力增强** — 定时任务活动现已被正确记录到遥测数据中（#233685）
- **Web UI 稳定性** — 控制界面标签页现可在更新后正确刷新（#233782、#233545）

### 评审中的活跃 PRs（值得关注）：

| PR | 描述 | 作者 | 规模 |
|----|------|------|------|
| [#215616](https://github.com/openclaw/openclaw/pull/215616) | **修复：保持共享沙箱工作区相互隔离**（安全） | joshavant | 超大 |
| [#232214](https://github.com/openclaw/openclaw/pull/232214) | 功能：首次设置时引导用户测试并启用 Gateway 桌面控制 | roboclaw-bot | 超大 |
| [#233059](https://github.com/openclaw/openclaw/pull/233059) | 功能：使长对话的分支和侧边会话几乎瞬间打开 | jalehman | 超大 |
| [#233748](https://github.com/openclaw/openclaw/pull/233748) | 修复：允许恢复工具为丢失密钥的浏览器执行设置 | jalehman | 大 |

---

## 4. 社区热点

### 互动最频繁的 Issues（按评论数排序）：

**1. #185111** — *大型会话的上下文读取在应用模型上下文限制前会扫描完整对话记录*  
   作者：UHDPass | 评论46条 | **P1**  
   [https://github.com/openclaw/openclaw/issues/185111](https://github.com/openclaw/openclaw/issues/185111)  
   **核心诉求：** 拥有大量 Telegram/聊天历史的用户（20万+事件）在读取上下文时需等待19至25秒。社区迫切需要一个针对超大会话的官方跳过策略。

**2. #150238** — *为超大会话添加支持的上下文预算/跳过策略（Skill Workshop）*  
   作者：AS76 | 评论23条 | **P2**（已关闭）  
   [https://github.com/openclaw/openclaw/issues/150238](https://github.com/openclaw/openclaw/issues/150238)  
   **核心诉求：** 需在学习和训练工作流中处理上下文限制的功能请求。

**3. #183048** — *出站队列：缺少用于检查/处理 unknown_after_send 条目的 CLI*  
   作者：potterdigital | 评论23条 | **P2**  
   [https://github.com/openclaw/openclaw/issues/183048](https://github.com/openclaw/openclaw/issues/183048)  
   **核心诉求：** 运维人员需要能见度来追踪进入重试循环但缺少可操作错误详情的 Slack 投递失败事件。

**4. #143387** — *Android 通知体验：会话感知的智能提醒*  
   作者：pestelence2k | 评论21条 | **P2**（仅提案，未推进）  
   [https://github.com/openclaw/openclaw/issues/143387](https://github.com/openclaw/openclaw/issues/143387)  
   **核心诉求：** 移动端用户期望智能通知能感知会话上下文，并支持跨设备抑制。

**5. #182369** — *Gateway RSS 以约 0.1 GiB/小时的速度堆外增长，直至重启*  
   作者：jablated | 评论20条 | **P1**  
   [https://github.com/openclaw/openclaw/issues/182369](https://github.com/openclaw/openclaw/issues/182369)  
   **核心诉求：** 长时运行的 Gateway 部署存在内存泄漏，约每10小时需手动重启一次。

### PR 活动趋势：

- **安全修复**成为重点（沙箱隔离 #215616、嵌入隐私 #233781、桌面控制设置流程 #232214）
- **性能优化**聚焦于长对话处理（#233059 — 将分支创建时间从10至27秒降至近乎即时）
- **跨平台一致性**持续改进（Windows MXC 测试 #233783、Linux 沙箱重建 #233637）

---

## 5. Bug 与稳定性

### 关键 Bug（P0-P1）：

| Issue | 摘要 | 严重级别 | 状态 | 修复 PR |
|-------|------|----------|------|----------|
| [#152992](https://github.com/openclaw/openclaw/issues/152992) | Windows `openclaw update` 在超长路径前缀含 `?` 时报 ENOENT | P0 | 已关闭 | — |
| [#193979](https://github.com/openclaw/openclaw/issues/193979) | MCP 中继无法验证 ChatGPT 客户端元数据 | P0 | 待处理 | — |
| [#162211](https://github.com/openclaw/openclaw/issues/162211) | Gateway 启动时阻塞事件循环40至200秒，导致重启循环 | P1 | 待处理 | — |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) | Gateway RSS 内存泄漏约 0.1 GiB/小时 | P1 | 待处理 | — |
| [#194114](https://github.com/openclaw/openclaw/issues/194114) | Gateway 控制的 GPT-Live Talk 通话在首次委托后结束 | P1 | 待处理 | — |

### 高优先级 Bug（P2），涉及会话/崩溃影响：

| Issue | 摘要 | 影响范围 | 链接 |
|-------|------|----------|------|
| #141172 | Run 在首次会话提交前死亡会永久泄漏 agent.run.started | 会话状态 | [#141172](https://github.com/openclaw/openclaw/issues/141172) |
| #112638 | session.maintenance enforce 模式无法限制存储——条目不受回收约束 | 会话状态 | [#112638](https://github.com/openclaw/openclaw/issues/112638) |
| #232579 | 热重载后 A2A 仍使用旧绑定路由（已修复） | 消息路由 | [#232579](https://github.com/openclaw/openclaw/issues/232579) |
| #225697 | OpenShell 沙箱下 Agent DB schema 初始化失败（FTS5 CANTOPEN） | 崩溃 | [#225697](https://github.com/openclaw/openclaw/issues/225697) |
| #216716 | 长时运行的主会话对话记录无限增长 | 会话状态 | [#216716](https://github.com/openclaw/openclaw/issues/216716) |

### 稳定性信号：
- **内存管理**是反复出现的主题（#182369 RSS 泄漏、#185111 上下文膨胀）
- **容器安全**问题浮现（#225697 沙箱故障、#215616 工作区隔离）
- **Windows 平台**表现出摩擦（更新失败 #152992、轮次准备缓慢 #208720）

---

## 6. 功能请求与路线图信号

### 用户请求的功能（按社区需求排序）：

| Issue | 功能 | 优先级 | 评论数 | 链接 |
|-------|------|--------|--------|------|
| #150238 | 超大会话的上下文预算/跳过策略 | P2 | 23 | [#150238](https://github.com/openclaw/openclaw/issues/150238) |
| #151178 | Active Memory 委托至插件提供方 | P2 | 16 | [#151178](https://github.com/openclaw/openclaw/issues/151178) |
| #17840 | 可选的反应触发式智能体轮次 | P2 | 11 | [#17840](https://github.com/openclaw/openclaw/issues/17840) |
| #164965 | 语音通话语言设置超出 en-US 范围 | P2 | 13 | [#164965](https://github.com/openclaw/openclaw/issues/164965) |
| #204020 | macOS 深度链接路由至指定会话 | P2 | 10 | [#204020](https://github.com/openclaw/openclaw/issues/204020) |
| #218044 | iOS 应用 CarPlay 支持 | P3 | 5 | [#218044](https://github.com/openclaw/openclaw/issues/218044) |

### 下一版本的预测信号：
基于活跃 PRs 和 issue 趋势：

1. **即时对话分支** — PR #233059 是一个大型、评审良好的功能，目标是将侧边聊天创建时间从10至27秒降至近乎即时
2. **桌面控制设置流程** — PR #232214 表明官方桌面控制正在成为一级功能
3. **本地嵌入模型支持** — PR #233756 在 Labs 设置中启用本地 ONNX 嵌入模型
4. **语音通话语言灵活性** — 多项 issues 和 PR 活动围绕国际语音支持展开
5. **MCP 改进** — MCP 认证失败错误处理（#226361）和工具结果报告（#213710）持续优化

---

## 7. 用户反馈摘要

### 痛点（反复出现的主题）：

**1. 大型会话性能退化**  
拥有大量对话历史（20万+事件）的用户反映性能严重下降。上下文读取耗时19至25秒，且系统缺少官方支持的跳过策略。这影响到了长期使用 Telegram 或 Discord 集成的重度用户。

**2. 内存管理失效**  
Gateway 部署显示持续性内存增长（约 0.1 GiB/小时），需手动重启才能恢复。会话维护 enforce 模式静默超出配置的限额，因为线程/频道条目不受回收约束。

**3. 跨平台不一致**  
- Windows：更新失败，超长路径前缀被错误处理
- Windows：轮次准备耗时数分钟
- macOS：启动时事件循环阻塞导致重启循环
- Linux/OpenShell：在 seccomp/Landlock 沙箱下 DB schema 初始化失败

**4. 委托成本可见性**  
向子 ACP 运行委托工作的父智能体显示父级 $0.04 vs 子级 $14.14，但任务台账中无归属信息。

**5. Slack 集成缺口**  
失败的 Slack 投递进入重试循环，仅显示条目 ID，运维人员无法获得可操作的诊断信息。

### 正面信号：
- **社区参与度高** — 24小时内500个 issues/PRs 更新表明活跃的社区参与度
- **安全响应积极** — 多项安全敏感 PRs 持续推进（沙箱隔离、嵌入隐私）
- **性能工作持续** — 针对10至27秒分支时间大幅缩减的大型 PR 表明对用户体验的关注

---

## 8. 待办事项关注

### 长期未回应的重要 Issues（需维护团队关注）：

| Issue | 存在时间 | 优先级 | 状态 | 摘要 | 链接 |
|-------|----------|--------|------|------|------|
| #9637 | 约10个月 | P2 | 待处理 | 添加无障碍配置以禁用 TUI 中的表情符号 | [#9637](https://github.com/openclaw/openclaw/issues/9637) |
| #130247 | 约4个月 | P3 | 待处理 | 定时任务无法结束：缺少 --until / --max-runs | [#130247](https://github.com/openclaw/openclaw/issues/130247) |
| #95582 | 约6个月 | P2 | 待处理 | `backup create` 在强制终止后留下孤立临时目录 | [#95582](https://github.com/openclaw/openclaw/issues/95582) |
| #119222 | 约5个月 | P2 | 待处理 | 中止的智能体运行中，进行中的工具继续无关联执行 | [#119222](https://github.com/openclaw/openclaw/issues/119222) |
| #130257 | 约4个月 | P2 | 待处理 | 任务台账不记录委托 ACP 运行的 token/成本 | [#130257](https://github.com/openclaw/openclaw/issues/130257) |
| #101929 | 约5个月 | P2 | 待处理 | 上下文溢出估算器比计费结果多计 2.3 至 2.6 倍 | [#101929](https://github.com/openclaw/openclaw/issues/101929) |
| #137110 | 约4个月 | P3 | 待处理 | Telegram sendDice 支持消息工具 | [#137110](https://github.com/openclaw/openclaw/issues/137110) |
| #218044 | 约16天 | P3 | 待处理 | CarPlay 支持提案（寻求协作） | [#218044](https://github.com/openclaw/openclaw/issues/218044) |

### 需作者推动的停滞 PRs：

| PR | 存在时间 | 规模 | 状态 | 摘要 | 链接 |
|----|----------|------|------|------|------|
| #233583 | 1天 | 中 | 等待作者 | 保留 Codex 聊天的提示缓存当辅助函数返回结果时 | [#233583](https://github.com/openclaw/openclaw/pull/233583) |
| #233218 | 1天 | 大 | 需安全评审 | 语音通话：出站通话结束时允许请求的智能体继续 | [#233218](https://github.com/openclaw/openclaw/pull/233218) |
| #219078 | 15天 | 中 | 等待作者 | 插件替换后保护插件数据 | [#219078](https://github.com/openclaw/openclaw/pull/219078) |
| #231286 | 4天 | 中 | 等待作者 | 允许智能体查找并删除自己的调度任务 | [#231286](https://github.com/openclaw/openclaw/pull/231286) |

---

**动态生成日期：** 2026年12月27日  
**数据来源：** github.com/openclaw/openclaw  
**统计指标：** 过去24小时内500个 issues 更新、500个 PRs 更新、0个版本发布

---

## 横向生态对比

<think>The user wants me to translate this English technical report into Simplified Chinese. The instructions are very clear:
- Output ONLY the translation, no preamble or explanation
- Preserve the Markdown structure exactly
- Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
- Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
- Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate this carefully, maintaining all the structure and formatting.

Key points to translate:
- Headings
- Tables (with proper Chinese punctuation)
- Lists
- Bold/italic text
- Technical terms
- Narrative paragraphs

I need to be careful with:
- Column alignment in Markdown tables (keep the dashes and colons)
- Code blocks and inline code
- URLs and reference numbers
- Project names stay in English
- Emoji stay as-is

Let me go through it section by section.
</think>


# 跨项目生态报告

## AI Agent 与个人 AI 助手开源生态全景

**报告日期：** 2026 年 12 月 27 日
**覆盖范围：** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. 生态全景

截至 2026 年 12 月 27 日，个人 AI 助手与 Agent 开源生态保持高度活跃，五个追踪项目中有四个展现出显著的更新速度。整体格局正沿两条清晰的轴线分化：**协议级基础设施**（A2A 路由、MCP 集成、沙箱隔离）和**端用户体验**（语音对话、桌面稳定性、跨平台可靠性）。OpenClaw 和 ZeroClaw 在原始活动量上领先，Hermes Agent 和 QwenPaw 则更侧重于平台特定体验的打磨。IronClaw 是一个警示性案例——尽管拥有 v1.4.1 版本发布记录，却因治理缺口而实际上处于停滞状态。纵观所有项目，**会话管理、内存压缩与多渠道可靠性**是 Bug 报告中的主旋律，而**本地模型支持、语音交互和安全加固**则是功能开发的核心方向。整个生态共同传递出一个信号：2026–2027 年将属于生产级稳定性提升，而非实验性功能探索。

---

## 2. 活动量对比

| 项目 | Issue 更新（24h） | 开放/活跃 Issue | PR 更新（24h） | 开放 PR | 合并/关闭（24h） | 发布（24h） | 健康等级 |
|---------|---------------------|-------------------|---------------------|----------|---------------------|----------------|-------------|
| **OpenClaw** | 500 | 382 | 500 | ~332 | 168 | 0 | 🥇 一线 — 非常高 |
| **ZeroClaw** | 20 | 12 | 50 | 47 | 3 | 0 | 🥇 一线 — 高 |
| **Hermes Agent** | 50 | 48 | 50 | 48 | 2 | 2 个 canary | 🥈 二线 — 活跃 |
| **QwenPaw** | 12 | 12 | 17 | 10 | 7 | 0 | 🥈 二线 — 活跃 |
| **IronClaw** | 1 | 1 | 0 | ~0 | 0 | 0 | 🥉 三线 — 停滞 |

### 解读

- **OpenClaw** 和 **ZeroClaw** 在更新量上远超其他项目——大约是二线项目的 10 倍。这反映出更大的贡献者基数，或每个用户产生更高的 Issue 密度。
- **QwenPaw** 以 7/17 的合并率（41%）实现了超预期的影响力——高于 OpenClaw 的 34%，表明其代码评审流程聚焦且高效。
- **Hermes Agent** 是唯一在发布 canary 版本的项目，说明其具备持续交付流水线与 beta 测试基础设施。
- **IronClaw** 今日无任何开发活动，且存在已记录在案的治理失败案例（安全披露请求超过 5 个月未得到回应）。

---

## 3. OpenClaw 的定位

### 相对同行的优势

| 维度 | OpenClaw | 对比 Hermes | 对比 QwenPaw | 对比 ZeroClaw | 对比 IronClaw |
|-----------|----------|-----------|------------|-------------|-------------|
| **体量** | 500 issues/PRs/天 | 高出 10 倍 | 高出 40 倍 | 高出 25 倍 | 无限倍 |
| **会话广度** | 20 万+ 事件会话 | 有限 | 长会话（滚动卡顿） | 渠道会话（重新预填充 Bug） | — |
| **多 Agent** | 先进 A2A 路由 | 桌面端为主 | 多 Agent 反馈（21 个 issues） | 执行作用域（XL PR） | — |
| **平台覆盖** | 全主流平台 | iOS 为主（痛点多） | 微信、飞书、Discord | 8+ 服务商 | — |
| **社区互动** | 46 条评论的关键 Issue | 27 条评论的 Issue | 12 条评论的反馈 | 9 条评论的路线图 | 0 条评论 |

### 技术路线差异化

| 方面 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|-------------|---------|----------|
| **架构重心** | 会话优先、事件驱动 | 桌面端优先、语音原生 | 滚动上下文、压缩优先 | 服务商抽象、渠道多路复用 |
| **发布周期** | 今日无正式发布 | Canary 发布（v1.1.1） | 静态版本 | 静态版本 |
| **安全姿态** | 积极（沙箱隔离、嵌入隐私保护） | 积极（Token 脱敏） | 积极（伪装文本检测） | 积极（禁止路径、定时任务沙箱） |
| **性能优化方向** | 内存泄漏修复、上下文跳过策略 | 网关启动、SQLite 优化 | 压缩、MLX 引擎 | 流式超时、Token 计量 |
| **Bug 严重性模型** | P0–P3，含显式关闭 | P1–P3 | 高/中/低 | S1–S3 |

### 社区规模信号

以活动量作为代理指标，OpenClaw 的社区明显更大：其最活跃的 Issue 拥有 **46 条评论**，而 Hermes Agent 为 27 条、QwenPaw 为 12 条、ZeroClaw 为 9 条。OpenClaw 还处理体量更大的复杂对话（20 万+ 事件），这产生了小型项目中未曾遇到的独特工程挑战。

---

## 4. 跨项目共同技术聚焦

以下需求在多个项目中持续出现，揭示了整个生态的工程优先级：

### 4.1 会话上下文管理

| 项目 | 具体 Issue | 影响 |
|---------|---------------|--------|
| **OpenClaw** | #185111 — 大会话上下文读取在应用限制前需扫描完整对话记录 | 20 万+ 事件会话下延迟 19–25 秒 |
| **QwenPaw** | #9496 — 决策压缩始终不丢弃 | 上下文膨胀、Token 浪费 |
| **QwenPaw** | #9508 — 内联 base64 媒体不会单独驱逐，需整条消息一起驱逐 | 内存效率低下 |
| **ZeroClaw** | #13549 — 渠道重新预填充破坏前缀缓存回放 | 每条消息都重新发送完整对话 |
| **Hermes** | #150103 — 桌面端内联 session.create 时冻结 | UI 阻塞 |

**跨项目信号：** 五个项目都在大规模会话管理上苦苦挣扎。生态中缺少针对超大会话的共识性跳过策略。

### 4.2 本地模型 / 边缘推理

| 项目 | 功能/Issue | 描述 |
|---------|--------------|---------|
| **OpenClaw** | PR #215616 — 沙箱工作区隔离 | 本地工具执行安全 |
| **QwenPaw** | #8649（已合并）— llama.cpp GPU 控制 + 运行时自动更新 | Apple Silicon Metal GPU 卸载 |
| **QwenPaw** | #8647 — Apple Silicon 托管 MLX 引擎 | 官方 MLX 支持 |
| **QwenPaw** | #8648 — 控制台 GPU 控制界面 | 用户级 GPU 管理 |
| **Hermes** | #116500 — 从 GitHub 文件夹链接加载 Skills | 离线/本地 Skill 安装 |

**跨项目信号：** 本地模型支持正在加速，QwenPaw 在官方集成方面领先。Apple Silicon GPU 加速（Metal、MLX）是整个生态的优先方向。

### 4.3 安全加固

| 项目 | 功能/Issue | 描述 |
|---------|--------------|---------|
| **OpenClaw** | #215616 — 沙箱工作区隔离 | 防止跨会话数据泄露 |
| **OpenClaw** | #233781 — 本地模型的嵌入隐私保护 | 敏感数据嵌入问题 |
| **Hermes** | #176977 — Cloudflare Token 前缀脱敏 | 上下文中的凭证泄露 |
| **QwenPaw** | #9453 — 标记 Skills 中的伪装文本/远程载荷 | 提示词注入检测 |
| **ZeroClaw** | #12134 — 禁止路径覆盖范围 | WSL/Windows/UNC 路径保护 |
| **ZeroClaw** | #13327 — Cron 和 Skill 工具沙箱 | 运行时隔离 |

**跨项目信号：** 安全已成为一等公民工程。所有项目同时在推进隔离、脱敏和注入检测措施。

### 4.4 多渠道可靠性

| 项目 | Issues | 渠道痛点 |
|---------|--------|---------------------|
| **OpenClaw** | #193979、#194114 | MCP 中继、GPT-Live 委托 |
| **Hermes** | #118349、#173852 | Slack 回放、Windows Bot 投递 |
| **QwenPaw** | #9459（已合并）| 飞书 text_merge.v1 |
| **ZeroClaw** | #9718、#13472、#13738 | Telegram 重复消息、Piper TTS、WhatsApp 文档 |

**跨项目信号：** 渠道集成的扩张速度超过了可靠性工程的跟进能力。Telegram、Slack 和 iOS 收到的投诉最多。

### 4.5 语音交互

| 项目 | 功能 | 状态 |
|---------|---------|----------|
| **OpenClaw** | #164965 — 语音通话语言超出 en-US | P2 需求 |
| **Hermes** | #9417（XXXL PR）— 全双工语音对话与 Agent 转接 | 积极开发中 |
| **QwenPaw** | PR #9504 — 飞书 text_merge 减少通知骚扰 | 已合并 |
| **ZeroClaw** | #13472 — Piper TTS 协议错误 | Bug |

**跨项目信号：** 语音是一个汇聚性投入点。Hermes Agent 拥有生态中最大的活跃 PR，目标是实时语音。

---

## 5. 差异化分析

### 按目标用户

| 项目 | 主要用户 | 次要用户 |
|---------|-------------|-------------------|
| **OpenClaw** | 超大会话历史的高级用户；企业多 Agent 部署 | CLI 爱好者、自托管用户 |
| **Hermes Agent** | 桌面端用户；iOS 移动端用户 | 自托管网关运维人员 |
| **QwenPaw** | 微信/飞书/Discord 用户；Apple Silicon 本地模型用户 | 想要精细控制滚动上下文的开发者 |
| **ZeroClaw** | 多服务商用户；企业渠道集成商（Telegram、Mattermost、WhatsApp）| 定时任务/Skill 自动化用户 |
| **IronClaw** | — | — |

### 按技术架构

| 项目 | 核心架构 | 差异化设计 |
|---------|------------------|----------------------|
| **OpenClaw** | 会话优先、事件驱动 | A2A 跨 Agent 协议、网关架构 |
| **Hermes Agent** | 桌面端原生、网关中继 | 实时桌面副驾驶、进程外 Turn 执行 |
| **QwenPaw** | 滚动上下文、压缩优先 | 托管本地模型（MLX、llama.cpp）、Skill 池 |
| **ZeroClaw** | 服务商抽象、渠道多路复用 | 广泛的服务商多样性、禁止路径沙箱 |
| **IronClaw** | 未知（已停滞）| Reborn 运行时方向 |

### 按功能成熟度

| 功能 | OpenClaw | Hermes | QwenPaw | ZeroClaw |
|---------|----------|--------|---------|----------|
| 本地模型支持 | 基础（沙箱）| 基础（本地引擎）| **先进**（MLX + GPU UI）| 基础 |
| 语音交互 | 需求阶段 | **开发中**（XXXL PR）| 基础（飞书）| 基础（Piper TTS，有 Bug）|
| 会话上下文 | 承压（20 万+ 事件）| 桌面端优先 | 压缩持续推进 | 重新预填充 Bug |
| 安全沙箱 | **先进**（隔离 + 嵌入隐私）| Token 脱敏 | 提示词注入检测 | **先进**（禁止路径 + Cron）|
| 多渠道 | 全平台 | 桌面 + iOS | 微信、飞书、Discord | **广泛**（8+ 服务商）|
| MCP 集成 | 先进（A2A 路由）| 基础 | 基础（GitHub Issues）| 基础 |

---

## 6. 社区势能与成熟度

### 活跃度分级

**🥇 一线 — 大规模迭代（OpenClaw、ZeroClaw）**
这两个项目以工业级规模运转，每日 PR/Issue 更新量分别达到 500 和 50。OpenClaw 在 24 小时内合并 168 个 PR——这种节奏需要专门的 CI/CD 基础设施和自动化评审工具。ZeroClaw 保持大量开放 PR（47 个）的同时积极处理 Bug 分级。两个项目都展现出 **成熟的运营流程**：明确的严重性分级、格式规范的 Issue 模板，以及持续的安全加固工作。

**🥈 二线 — 聚焦开发（Hermes Agent、QwenPaw）**
这两个项目呈现深思熟虑、以质量换数量的开发模式。Hermes Agent 发布 canary 版本，表明其具备持续交付流水线。QwenPaw 尽管体量较小，但实现了 41% 的 PR 合并率，说明其代码评审流程高效。两者的投入方向都是 **独特的用户面向功能**（语音对话、MLX 引擎），而非基础设施的广度。它们代表着成熟的"深化"阶段。

**🥉 三线 — 停滞（IronClaw）**
IronClaw 在 24 小时内记录了零个 PR 更新，仅有一个与治理相关的 Issue。更关键的是，**有两条安全披露请求** 至少在 5 个月内未得到回应，且没有 `SECURITY.md` 文件。这代表了维护者参与度的失败，而非单纯的技术债务。IronClaw 是一个警示性案例，展示了没有治理基础设施的开源项目可以多快地陷入停滞。

### 成熟度指标

| 指标 | OpenClaw | Hermes | QwenPaw | ZeroClaw | IronClaw |
|-----------|----------|--------|---------|----------|----------|
| 明确的严重性分类体系 | ✅ P0–P3 | ✅ P1–P3 | ✅ 高/中/低 | ✅ S1–S3 | ❌ |
| 正式发布流程 | ⚠️ 今日无发布 | ✅ Canary 流水线 | ⚠️ 今日无发布 | ⚠️ 今日无发布 | ❌ |
| 安全政策 | ⚠️ 存在缺口 | ⚠️ Token 脱敏 | ✅ 提示词注入检测 | ✅ 禁止路径 | ❌ 无 SECURITY.md |
| 待办事项管理 | ⚠️ 8+ 个陈旧 Issue | ⚠️ 6+ 个陈旧 PR | ⚠️ 路线图追踪器 | ⚠️ 长期未解 Bug | ❌ |
| 社区互动 | ✅ 46 条评论的 Issue | ✅ 27 条评论的 Issue | ✅ 12 条评论的反馈 | ✅ 9 条评论的路线图 | ❌ |

---

## 7. 趋势信号

### 7.1 本地优先 AI 正在加速

三个项目（OpenClaw、QwenPaw、Hermes Agent）同时在建设本地模型基础设施。QwenPaw 以托管 MLX 引擎和 GPU 控制界面领先，但 OpenClaw 的沙箱隔离和 Hermes Agent 的本地引擎支持表明这是一次跨项目的协调投入。**启示：** 本地推理的隐私和成本优势正在驱动各竞争项目之间的协同功能开发。

### 7.2 会话管理是整个生态最大的未解难题

每个追踪项目都有与会话溢出、压缩失败或会话状态损坏相关的开放 Issue。目前没有任何项目解决了大规模会话的性能问题——OpenClaw 在 20 万+ 事件会话下 19–25 秒的延迟是最严重的，但 QwenPaw 的滚动卡顿、ZeroClaw 的重新预填充 Bug，以及 Hermes Agent 的桌面冻结都源于同一个根本原因：**缺乏关于上下文驱逐策略的共识**。这是一个具有商业影响的真正工程缺口。

### 7.3 语音是汇聚点

Hermes Agent 的 XXXL 全双工语音 PR（#9417）是五个项目中规模最大的单功能积极开发。OpenClaw 和 ZeroClaw 有相关需求但无积极开发。QwenPaw 通过飞书优化实现了基础语音支持。**启示：** 带有 Agent 转接的实时语音交互将成为 2027 年的差异化功能，Hermes Agent 有望取得领先地位。

### 7.4 安全已是基本门槛

五个项目同时在推进安全加固措施——沙箱隔离、凭证脱敏、提示词注入检测、禁止路径和 Cron 沙箱。这不是竞争差异化；这是**集体基础设施的成熟**。缺乏正式安全流程的项目（IronClaw）将面临日益增长的社区摩擦。

### 7.5 多渠道可靠性滞后于功能扩张速度

渠道集成（Telegram、Slack、WhatsApp、微信、iOS、桌面端）的扩张速度超过了可靠性工程的跟进能力。仅 Telegram 就在三个项目中产生 Bug 报告。**启示：** 未来 12 个月，各项目将围绕成熟的渠道集成进行整合，而非无限期维护可靠性不足的渠道。

### 7.6 治理决定存亡

IronClaw 的停滞——尽管拥有 v1.4.1 版本——表明**技术质量不足以替代治理**。未得到回应的安全披露请求代表着一种系统性失败，其侵蚀社区信任的速度比任何 Bug 都要快。相比之下，OpenClaw 和 ZeroClaw 通过持续的 Issue 分级维护着社区参与度，即使部分事项悬而未决长达数月。

---

## 附录：速查总览

| 维度 | 领先者 | 挑战者 | 落后者 |
|-----------|--------|-----------|---------|
| **活动体量** | OpenClaw | ZeroClaw | IronClaw |
| **发布节奏** | Hermes Agent（canary）| — | IronClaw |
| **本地模型支持** | QwenPaw（MLX + GPU UI）| OpenClaw（沙箱）| ZeroClaw（基础）|
| **语音能力** | Hermes Agent（开发中）| QwenPaw（基础）| OpenClaw（需求阶段）|
| **安全姿态** | ZeroClaw（禁止路径 + 沙箱）| QwenPaw（注入检测）| IronClaw（无政策）|
| **多渠道深度** | ZeroClaw（8+ 服务商）| OpenClaw（全平台）| Hermes Agent（桌面+iOS）|
| **治理健康度** | OpenClaw | QwenPaw | IronClaw |
| **Bug 关闭率** | OpenClaw（118 issues/天）| QwenPaw（PR 合并率 41%）| IronClaw（0%）|

---

*基于 2026-12-27 社区摘要数据生成的跨项目分析报告*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Translate all the English text to natural Simplified Chinese
2. Preserve the Markdown structure exactly (headings, tables, lists, etc.)
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths as-is
5. Use natural technical Chinese register
6. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

## 1. Today's Overview
- High activity -> 高活跃度
- Canary releases -> 先行版本
- v1.1.1 -> 保持不变
- Healthy but active contribution pipeline -> 贡献流程健康且活跃
- Community engagement -> 社区参与度
- Desktop and iOS platform issues dominate -> 桌面端和 iOS 平台问题占主导
- Feature requests for real-time desktop copilot capabilities are gaining traction -> 实时桌面副驾驶功能需求正在获得关注

Let me go through each section carefully and translate to natural technical Chinese.
</think>


# Hermes Agent 项目动态

## 日期：2026 年 12 月 27 日

---

## 1. 今日概览

Hermes Agent 过去 24 小时活动频繁，Issues 和 PRs 各有 50 条更新。12 月 26 日发布了两个 v1.1.1 先行版本，表明开发工作持续推进。当前有 48 个活跃 Issues 和 48 个开放 PRs，贡献流程健康且活跃。社区参与度保持高涨，多个长期未解的 bug 引发热烈讨论。桌面端和 iOS 平台问题持续占据 bug 报告的主导位置，而实时桌面副驾驶功能的需求正在获得关注。

---

## 2. 版本发布

### 新版本（12 月 26 日发布 2 个先行版本）

| 版本 | 发布日期 | 状态 |
|------|----------|------|
| `canary.20261226T205946Z-v1.1.1` | 2026-12-26 | Canary |
| `canary.20261226T064437Z-v1.1.1` | 2026-12-26 | Canary |

**版本类型：** v1.1.1 先行构建版本

**下载渠道：**
- **macOS（Apple Silicon M 系列）：** DMG 安装包
- 其他平台二进制文件可通过 Hermes assets CDN 获取

**备注：** 这些为开发分支的先行版本。此版本暂无破坏性变更或迁移说明文档。

---

## 3. 项目进展

### 已合并/关闭的 PRs（过去 24 小时 2 个）

根据 50 条 PR 更新记录，以下为近期推进的内容：

| PR | 类型 | 描述 | 状态 |
|----|------|------|------|
| [#144555](https://github.com/NousResearch/hermes-agent/issues/144555) | perf | MCP 初始连接重试时网关启动阻塞约 7 秒 | CLOSED |
| — | — | 其他已合并 PR 需从 commit 历史确认 | — |

### 推进中的活跃 PRs

| PR | 作者 | 类型 | 描述 |
|----|------|------|------|
| [#176907](https://github.com/NousResearch/hermes-agent/pull/176907) | kshitijk4poor | refactor | 废弃微压缩（`compression.micro_compact`）|
| [#176915](https://github.com/NousResearch/hermes-agent/pull/176915) | kshitijk4poor | refactor | 将 6 个压缩模块合并为 `agent.compaction.attempt` |
| [#147396](https://github.com/NousResearch/hermes-agent/pull/147396) | teknium1 | bug | 429 重试现遵循提供商的 `retry-after-ms` 响应头 |
| [#147542](https://github.com/NousResearch/hermes-agent/pull/147542) | smjhnsn | fix | 修复 Windows 启动器对网关的监控 |
| [#177016](https://github.com/NousResearch/hermes-agent/pull/177016) | teknium1 | bug | 单次意外服务器错误不再级联影响下一轮操作 |
| [#177002](https://github.com/NousResearch/hermes-agent/pull/177002) | teknium1 | perf | 每个启动周期仅下载一次插件目录，而非每个 Agent 下载一次 |
| [#176958](https://github.com/NousResearch/hermes-agent/pull/176958) | bmikaili | perf | Schema 未变化时跳过 drift 检查 |
| [#176957](https://github.com/NousResearch/hermes-agent/pull/176957) | bmikaili | perf | 单次 SQLite 查询加载长对话 |
| [#173684](https://github.com/NousResearch/hermes-agent/pull/173684) | leovenanciodaki | fix | 保留被带外行挤出的工具结果 |

---

## 4. 社区热点

### 互动最活跃的 Issues（按评论数排序）

| # | Issue | 作者 | 评论数 | 👍 | 优先级 | 概要 |
|---|-------|------|--------|----|----------|---------|
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) | iOS GPT-Live 音频正常但 Agent 无法交接 | MercuryHermes477 | 27 | 14 | P1 | iPhone 应用上 GPT-Live 能听到请求，但 Hermes 聊天窗口始终未收到任务 |
| [#131743](https://github.com/NousResearch/hermes-agent/issues/131743) | Codex 长任务首轮进度卡死 | yuzilongleif-collab | 17 | 0 | P2 | 工具密集型 Codex 会话中间歇性卡顿 300 秒 |
| [#171171](https://github.com/NousResearch/hermes-agent/issues/171171) | iOS 从 TestFlight 升级后推送通知重复 | ivcdigital26 | 11 | 5 | P2 | 升级后推送通知发送两次 |
| [#170370](https://github.com/NousResearch/hermes-agent/issues/170370) | 实时桌面副驾驶（语音 + 实时屏幕）| stefrogovskyi | 11 | 5 | P2 | 申请 Skydive 风格的实时副驾驶模式 |
| [#161059](https://github.com/NousResearch/hermes-agent/issues/161059) | 桌面聊天面板会话中途丢失最近轮次 | xuhuawork | 10 | 0 | P2 | 聊天面板消失，但 state.db 完好无损 |
| [#118349](https://github.com/NousResearch/hermes-agent/issues/118349) | Slack 线程父消息变更重启后重复播放 | shannon0430 | 10 | 1 | P3 | 网关重启后 Slack 消息事件作为新用户轮次重新播放 |

### 按点赞数排序的功能申请

1. **[#170370](https://github.com/NousResearch/hermes-agent/issues/170370)** — 实时桌面副驾驶（11 条评论，5 👍）
   - **需求：** 支持语音交互与实时屏幕观察和操作
   - **范围：** macOS、Windows、Linux，集成 computer use 能力

2. **[#114691](https://github.com/NousResearch/hermes-agent/issues/114691)** — 终端远程网关瘦客户端（6 条评论，9 👍）
   - **需求：** `hermes` / `hermes --tui` 作为终端瘦客户端连接远程网关
   - **对比：** 桌面端已支持远程网关连接

3. **[#163591](https://github.com/NousResearch/hermes-agent/issues/163591)** — 进程外 Agent 轮次执行（4 条评论）
   - **需求：** 重负载轮次不应阻塞多路复用的网关事件循环

### 趋势分析

**iOS 集成问题突出：** 热度前五的 Issue 中有三个涉及 iOS，表明这是用户痛点的集中区域。GPT-Live 交接问题（#171167）以 27 条评论和 14 👍 荣登社区最高优先级关注。

**桌面端稳定性堪忧：** 多个 Issues（#161059、#168079、#169095、#176993）指向桌面应用稳定性问题，影响用户体验。

---

## 5. Bug 与稳定性

### 严重问题（P1）

| # | 标题 | 创建时间 | 更新时间 | 状态 | 是否有修复 PR |
|---|-------|---------|---------|--------|---------------|
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) | iOS GPT-Live：音频正常但 Agent 无法交接 | 2026-12-16 | 2026-12-26 | OPEN | 无 |

**P1 摘要：** iPhone Hermes 应用连接自托管服务器时，GPT-Live 能接收音频，但选择 GPT-Live 后 Hermes 聊天窗口始终未收到任务。

### 高优先级问题（P2）

| # | 组件 | 问题描述 | 是否有修复 PR |
|---|------|---------|---------------|
| [#131743](https://github.com/NousResearch/hermes-agent/issues/131743) | Agent/Streaming | Codex 长工具密集型会话卡顿 300 秒 | 无 |
| [#161059](https://github.com/NousResearch/hermes-agent/issues/161059) | Desktop | 聊天面板会话中途丢失最近轮次 | 无 |
| [#161692](https://github.com/NousResearch/hermes-agent/issues/161692) | CLI/Windows | 桌面冷启动约 75 秒截止时间失败 | [#147542](https://github.com/NousResearch/hermes-agent/pull/147542) |
| [#175771](https://github.com/NousResearch/hermes-agent/issues/175771) | Agent/Compression | 压缩锁被未确认路径持有 | 无 |
| [#168079](https://github.com/NousResearch/hermes-agent/issues/168079) | Desktop | 群聊输入框每次按键延迟 400-1000ms | 无 |
| [#50798](https://github.com/NousResearch/hermes-agent/issues/50798) | Tools/Docker | Docker-compose 下沙箱 skill 挂载为空目录 | 无 |
| [#173852](https://github.com/NousResearch/hermes-agent/issues/173852) | Gateway/Windows | Bot-DM 投递失败，Exit 126 | 无 |
| [#169095](https://github.com/NousResearch/hermes-agent/issues/169095) | Desktop | "确认并继续"静默丢弃用户回答 | 无 |
| [#150103](https://github.com/NousResearch/hermes-agent/issues/150103) | Gateway/TUI | Desktop 在 session.create 内联运行时冻结 | 无 |
| [#175640](https://github.com/NousResearch/hermes-agent/issues/175640) | CLI/Auth | Codex "登录过期"重新登录后仍持续 | 无 |
| [#176799](https://github.com/NousResearch/hermes-agent/issues/176799) | Windows | 预推送超时后遗留子进程仍在运行 | 无 |
| [#176729](https://github.com/NousResearch/hermes-agent/issues/176729) | Gateway | GIL 持有期间看门狗无法触发 | 无 |
| [#176993](https://github.com/NousResearch/hermes-agent/issues/176993) | Desktop | 切换聊天后进行中的轮次步骤显示两次 | 无 |
| [#174739](https://github.com/NousResearch/hermes-agent/issues/174739) | Gateway | N+1 SQLite 查询导致空闲循环约 180 次/秒读取 | 无 |

### 中优先级问题（P3）

| # | 组件 | 问题描述 |
|---|------|---------|
| [#176977](https://github.com/NousResearch/hermes-agent/issues/176977) | Security | Cloudflare 令牌前缀未被脱敏 |
| [#118349](https://github.com/NousResearch/hermes-agent/issues/118349) | Slack | 线程消息变更重启后作为新用户轮次重放 |
| [#97347](https://github.com/NousResearch/hermes-agent/issues/97347) | TUI | 已删除的配置目录不断重新创建 |

### 安全问题

**[#176977](https://github.com/NousResearch/hermes-agent/issues/176977)** — 密钥脱敏功能未识别 Cloudflare 的前缀式 API 令牌（`cfat_`、`cfut_`、`cfk_`、`cfast_`）。令牌可能泄露至模型上下文和会话存储。

---

## 6. 功能申请与路线图信号

### 活跃的功能 PRs

| PR | 功能 | 作者 | 级别 | 备注 |
|----|------|------|------|------|
| [#177018](https://github.com/NousResearch/hermes-agent/pull/177018) | 音频可视化插件 | tony-simons-aiowa | P3 | macOS 桌面插件，对话时间轴动画 |
| [#177008](https://github.com/NousResearch/hermes-agent/pull/177008) | Cartesia 语音插件 | UtkarshDixit-py | P3 | 社区语音插件 |
| [#116500](https://github.com/NousResearch/hermes-agent/pull/116500) | 从 GitHub 文件夹链接安装 Skills | teknium1 | P3 | 支持接收浏览器复制的文件夹 URL |
| [#163591](https://github.com/NousResearch/hermes-agent/issues/163591) | 进程外 Agent 轮次执行 | kaching-ching[bot] | P3 | 提议重负载轮次不阻塞网关 |

### 高互动功能申请

| # | 申请 | 评论数 | 👍 | 近期纳入可能性 |
|---|------|--------|----|---------------|
| [#170370](https://github.com/NousResearch/hermes-agent/issues/170370) | 实时桌面副驾驶（语音 + 实时屏幕）| 11 | 5 | 中等——基于现有 computer use 能力 |
| [#114691](https://github.com/NousResearch/hermes-agent/issues/114691) | 终端瘦客户端远程网关 | 6 | 9 | 中等——桌面端已有远程支持 |

### 路线图信号

1. **压缩系统重构：** 压缩模块合并工作（#176907、#176915）持续推进，预示压缩系统现代化
2. **插件目录效率优化：** #177002 解决多 Agent 启动时的带宽问题——表明多 Agent 部署是重点用例
3. **Windows 平台对标：** 多个 Windows 专项修复（#147542、#161692、#173852）表明投入资源提升 Windows 桌面体验

---

## 7. 用户反馈摘要

### 痛点

| 类别 | 问题 | 证据 |
|------|------|------|
| **iOS 集成** | GPT-Live 交接失败 | 27 条评论，14 👍——互动最高的问题 |
| **桌面响应性** | 按键延迟（400-1000ms）| #168079——群聊输入框几乎不可用 |
| **Windows 冷启动** | 网关约 75 秒截止时间失败 | #161692——"几乎每次"失败模式 |
| **会话可靠性** | 轮次从 UI 中消失 | #161059——state.db 完好但聊天面板丢失 |
| **Docker 自托管** | 沙箱 skill 挂载为空目录 | #50798——文档部署模式失效 |

### 满意度信号

| 领域 | 证据 |
|------|------|
| **App Store 迁移** | iOS 应用从 TestFlight 升级时保留设置（#171171 评论上下文）|
| **功能质量** | computer use 和实时视图能力已存在（#170370）|
| **会话持久性** | state.db 完整性已验证，虽有 UI 问题（#161059）|

### 已识别的用例

- **多模态桌面助手：** 语音 + 实时屏幕操作
- **自托管部署：** Docker 化安装实现隐私管控
- **多 Agent 系统：** 每个 Agent 下载插件目录模式
- **跨平台 CLI：** 从终端访问远程网关

---

## 8. 积压关注

### 长期未响应的重要问题

| # | 历时 | 问题 | 优先级 | 关注原因 |
|---|-----|-------|----------|---------|
| [#50798](https://github.com/NousResearch/hermes-agent/issues/50798) | 约 6 个月 | Docker-compose 下沙箱 skill + 缓存目录挂载为空 | P2 | Docker 自托管部署失效 |
| [#164039](https://github.com/NousResearch/hermes-agent/issues/164039) | 约 3 周 | 网关串行下载每个配置的插件目录 | P2 | 显著阻塞启动流程 |
| [#53988](https://github.com/NousResearch/hermes-agent/issues/53988) | 约 6 个月 | signal-cli 独立容器时 Signal 附件失败 | P2 | 标准 Docker 部署失效 |
| [#118349](https://github.com/NousResearch/hermes-agent/issues/118349) | 约 3 个月 | Slack 消息变更重启后作为新用户轮次重放 | P3 | 数据完整性问题 |
| [#97347](https://github.com/NousResearch/hermes-agent/issues/97347) | 约 4 个月 | 已删除的配置目录不断重新创建 | P3 | 资源泄漏 |

### 需要维护者关注的问题

| # | 问题 | 开放天数 | 最近更新 | 优先级 |
|---|-------|-----------|-------------|----------|
| [#50798](https://github.com/NousResearch/hermes-agent/issues/50798) | Docker 挂载问题 | 约 186 天 | 2026-12-27 | P2 |
| [#53988](https://github.com/NousResearch/hermes-agent/issues/53988) | Signal 容器问题 | 约 182 天 | 2026-12-27 | P2 |
| [#97347](https://github.com/NousResearch/hermes-agent/issues/97347) | 配置目录重建 | 约 122 天 | 2026-12-27 | P3 |
| [#118349](https://github.com/NousResearch/hermes-agent/issues/118349) | Slack 重放问题 | 约 98 天 | 2026-12-26 | P3 |

### 需要审核/合并的 PRs

| # | PR | 历时 | 类型 | 描述 |
|---|-----|-----|------|-------|
| [#147396](https://github.com/NousResearch/hermes-agent/pull/147396) | 429 重试处理 | 约 57 天 | bug | 遵循提供商的 retry-after-ms |
| [#147542](https://github.com/NousResearch/hermes-agent/pull/147542) | Windows 监控 | 约 57 天 | fix | 从启动器监控 Windows 网关 |
| [#136373](https://github.com/NousResearch/hermes-agent/pull/136373) | 空凭据处理 | 约 78 天 | bug | 空保存时不清空密钥 |
| [#124596](https://github.com/NousResearch/hermes-agent/pull/124596) | 令牌计数格式化 | 约 92 天 | bug | 修复百万/K 舍入 |
| [#136374](https://github.com/NousResearch/hermes-agent/issues/136374) | 分页符行号 | 约 78 天 | bug | 修补 diff 和提示的行号 |
| [#140802](https://github.com/NousResearch/hermes-agent/pull/140802) | todo_list 状态重置 | 约 71 天 | bug | 处理 'done'、'complete' 状态 |

---

## 汇总指标

| 指标 | 数值 |
|------|------|
| **活跃 Issues 总数** | 48 个开放 |
| **活跃 PRs 总数** | 48 个开放 |
| **新版本发布** | 2 个（canary v1.1.1）|
| **互动最高 Issue** | #171167（27 条评论，P1）|
| **点赞最多 Issue** | #171167（14 👍）|
| **P1 问题** | 1 个 |
| **P2 问题** | 18+ 个 |
| **P3 问题** | 8+ 个 |
| **安全问题** | 1 个（#176977）|
| **Top 5 平均历时** | 约 32 天 |
| **关注列表中最老问题** | #50798（约 186 天）|

---

*本动态基于 2026-12-27 的 Hermes Agent 仓库数据生成*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this, preserving all Markdown structure, tables, formatting, and technical terms. I need to use natural technical Chinese that reads like a Chinese developer newsletter.

Key things to preserve:
- Markdown structure (headings, tables, lists, blockquotes, horizontal rules, emoji)
- URLs, link targets
- Code spans, code blocks
- Numbers, dates
- Project names, repository slugs, usernames, version tags, file paths
- Issue/PR references

Let me translate section by section:
</think>


# IronClaw 项目动态

**日期：** 2026-12-27
**仓库：** [nearai/ironclaw](https://github.com/nearai/ironclaw)
**报告频率：** 每日

---

## 1. 今日概览

2026-12-27 当日，IronClaw 项目活跃度极低，过去 24 小时内无任何 Pull Request 更新，仅有 1 个 Issue 新建。项目无新版本发布，社区也未通过 PR 或 Issue 评论产生任何技术讨论。唯一的活跃 Issue（#8184）提出的是治理与安全流程问题，而非技术问题，暴露出项目在漏洞披露机制上的缺失。总体而言，项目目前处于静默维护期，今日无明显的开发推进信号。

---

## 2. 版本发布

过去 24 小时内无新版本发布，本期无版本动态可报告。

> **注：** 社区讨论中提到的最新打标签版本为 **1.4.1**，该版本被报告者用于复现一个安全问题。

---

## 3. 项目进展

| 指标 | 数量 |
|---|---|
| PR 更新（过去 24h） | 0 |
| PR 合并/关闭 | 0 |
| Issue 更新（过去 24h） | 1 |
| Issue 关闭 | 0 |

**评估：** 今日无代码贡献、代码审查或合并记录。开发流水线基本处于停滞状态，公开活动中未见任何功能开发或缺陷修复进展。

---

## 4. 社区热点

### 最活跃 Issue

| # | 标题 | 状态 | 作者 | 创建时间 | Reactions | 链接 |
|---|---|---|---|---|---|---|
| 8184 | 需要一个私有渠道来报告安全问题 (1.4.1) | **OPEN** | 90ICEDA | 2026-12-26 | 👍 0 | [#8184](https://github.com/nearai/ironclaw/issues/8184) |

**分析：** 某用户在 Reborn 运行时（v1.4.1 上确认可复现）发现了一个可复现的安全漏洞，但找不到私密的披露渠道。关键观察如下：

- 仓库中缺少 `SECURITY.md` 文件。
- GitHub 的私有漏洞报告功能未开启。
- 此前提出同样诉求的 Issue（#6000，2026 年 7 月创建）至今未得到任何回应。
- 这暴露了一个**治理缺口**——项目目前没有成文的安全响应流程，对于考虑将 IronClaw 用于生产环境的用户而言，这是一个危险信号。

**潜在需求：** 贡献者和注重安全性的用户正在寻求一个规范的、私密的漏洞上报机制，以符合开源安全的标准实践。

---

## 5. 缺陷与稳定性

今日无新缺陷报告提交。无崩溃报告或回归问题是好兆头，但近期无版本发布使得评估代码库是否处于活跃维护状态存在困难。

---

## 6. 功能请求与路线图信号

今日无功能请求提交。唯一的社区信号——请求建立私密的漏洞上报渠道——并非功能请求，而是一个**治理/流程需求**，维护团队应当优先处理：

- 添加一份 `SECURITY.md` 文件，写明漏洞上报指引。
- 开启 GitHub 私有漏洞报告功能。

这是一项低投入、高产出的改进，无需改动产品技术路线图，即可满足真实运营需求。

---

## 7. 用户反馈摘要

**痛点：**

- **安全披露机制缺失：** 今日最突出的用户反馈是注重安全性的用户找不到安全的漏洞上报渠道。对于考虑在生产环境部署 IronClaw 的组织而言，这是一个阻碍性问题。
- **历史 Issue 无人回应：** Issue #6000（自 2026 年 7 月开放至今）未收到维护者回复，暗示可能存在 Issue 处理积压。

**满意度信号：**
今日无正面反馈或用例分享。社区互动仅限于一条治理相关的诉求。

---

## 8. 待处理事项关注

| Issue # | 标题 | 存在时长 | 状态 | 优先级信号 | 链接 |
|---|---|---|---|---|---|
| 6000 | 如何上报安全漏洞？ | 约 5 个月 | **OPEN** | 无人回应；与 #8184 诉求相同 | [#6000](https://github.com/nearai/ironclaw/issues/6000) |
| 8184 | 需要一个私有渠道来报告安全问题 | 1 天 | **OPEN** | 新建；尚无维护者回复 | [#8184](https://github.com/nearai/ironclaw/issues/8184) |

**建议维护者采取的行动：**

1. **高优先级：** 立即响应 #8184 和 #6000。承认安全上报机制的缺失，要么开启 GitHub 私有漏洞报告功能，要么发布一份包含联系方式的 `SECURITY.md`。
2. **可见性：** 这两个 Issue 代表了一个持续未解决、社区需求明确的空白，至少已存在五个月之久，若继续忽视可能损害社区信任。

---

## 摘要表

| 类别 | 状态 | 是否需要行动？ |
|---|---|---|
| 版本发布 | 🟢 今日无 | 否 |
| PR 活动 | 🟢 零 | 否 |
| Issue 活动 | 🟡 1 个新 Issue（安全治理） | **是** |
| 缺陷报告 | 🟢 无 | 否 |
| 功能请求 | 🟢 无 | 否 |
| 待处理事项 | 🔴 2 个未回复的安全相关 Issue | **是** |

---

*本报告基于 nearai/ironclaw 仓库 2026-12-27 的公开 GitHub 数据生成。*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this while following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, links, code, numbers, dates, technical identifiers as-is
4. Use natural technical Chinese register

Let me translate section by section:

Title: QwenPaw Project Digest
Date: 2026-12-27
Repository: github.com/agentscope-ai/QwenPaw

Let me translate this carefully, making sure to:
- Use Chinese punctuation appropriately
- Keep technical terms in their English form where commonly used (like PR, issue, API, etc.)
- Convert tables properly
- Use natural Chinese sentence structures
- Preserve all markdown formatting

Let me go through it section by section:

**Title & Header:**
- QwenPaw 项目日报 → QwenPaw Project Digest
- 日期 → Date
- 仓库 → Repository

**Section 1: Today's Overview**
- Strong development activity → 表现出强劲的开发活力
- merged/closed → 已合并/已关闭
- scroll/compaction improvements → 滚动/压缩功能改进
- Feishu channel integration → 飞书频道集成
- CLI security → CLI 安全
- plugin resilience → 插件容错能力
- llama.cpp GPU controls → llama.cpp GPU 控制
- console capabilities → 控制台功能
- XXXL, XXL, XL, L, M, S → these size indicators should stay as-is since they're standard

**Section 2: Releases**
- No new releases → 无新版本发布
- The most recent version → 最近的版本

**Section 3: Project Progress**
Let me translate the tables properly, keeping numbers, dates, and references as-is.

**Section 4: Community Hot Topics**
- Hot Topics → 社区热点
- Most Active Issues → 最活跃的 Issue
- Multi-agent deployment usage feedback → 多智能体部署使用反馈


- Context compaction → 上下文压缩
- MCP GitHub service connection errors → MCP GitHub 服务连接错误
- Skill pool sorting buttons → 技能池排序按钮
- Desktop may miss frontend plugins → 桌面版可能遗漏前端插件
- Hot PRs → 热门 PR

**Section 5: Bugs & Stability**
- Reported Bugs → 已报告的 Bug
- ranked by severity/impact → 按严重程度/影响排序
- Bugs Fixed Today → 今日修复的 Bug
- security fix → 安全修复
- credential leakage → 凭据泄露

**Section 6: Feature Requests & Roadmap Signals**
- Feature Requests → 功能需求
- Roadmap Signals → 路线图信号
- High-Priority Feature Requests → 高优先级功能需求
- Full-duplex voice chat → 全双工语音对话
- Unified chat with run recovery → 带运行恢复的统一对话
- Managed MLX engine → 托管 MLX 引擎
- Security: disguised text/payload detection → 安全：伪装文本/载荷检测
- Roadmap Signals from User Requests → 用户需求中的路线图信号
- Context management improvements → 上下文管理改进
- MCP reliability → MCP 可靠性
- Local model maturity → 本地模型成熟度
- Multi-platform voice → 多平台语音

**Section 7: User Feedback Summary**
- User Feedback Summary → 用户反馈总结
- Pain Points → 痛点
- Context compaction ineffective / fires too late → 上下文压缩无效/触发过晚
- MODEL_QUOTA_EXCEEDED errors → MODEL_QUOTA_EXCEEDED 错误
- Web App login loop → Web 应用登录循环
- MCP service connections fail → MCP 服务连接失败
- Scrolling issues → 滚动问题
- Positive Signals → 积极信号
- Use Cases Emerging from Feedback → 从反馈中涌现的使用场景
- Multi-agent production deployments → 多智能体生产部署
- Long-lived channel sessions → 长期频道会话
- Local model hosting → 本地模型托管
- MCP tool integration → MCP 工具集成

**Section 8: Backlog Watch**
- Backlog Watch → 待办事项追踪
- Issues Needing Maintainer Attention → 需要维护者关注的 Issue
- Stalled PRs → 停滞的 PR

**Summary Metrics**
- Summary Metrics → 摘要指标
- Issues updated → 更新的 Issue
- PRs updated → 更新的 PR
- PRs merged → 合并的 PR
- New releases → 新版本
- Critical bugs open → 待解决的严重 Bug
- High-priority issues → 高优先级 Issue
- Active feature PRs → 活跃的功能 PR

**Footer**
- Digest generated from → 日报生成依据

现在开始完整翻译，确保技术术语保留英文，保持中文的自然表达流畅。
</think>


# QwenPaw 项目日报

**日期：** 2026-12-27  
**仓库：** [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)

---

## 1. 今日概览

QwenPaw 在 2026-12-27 表现出强劲的开发活力，过去 24 小时内有 17 个 PR 和 12 个 Issue 更新。未发布新版本，但有 7 个 PR 已合并/关闭，表明在滚动/压缩功能改进、飞书频道集成、CLI 安全和插件容错方面取得了实质性进展。项目持续推进本地模型支持（llama.cpp GPU 控制已合并）和控制台能力建设。社区参与度保持高涨，多个多智能体部署反馈讨论持续活跃，语音对话和统一控制台体验功能也在积极开发中。整体项目健康状况良好，稳步推进 Bug 修复和功能迭代。

---

## 2. 版本发布

过去 24 小时内**无新版本发布**。Issue 讨论中提及的最新版本为 **v2.3.1.post1**。

---

## 3. 项目进展

### 今日合并/关闭的 PR（7 项）

| PR | 标题 | 影响程度 |
|----|------|----------|
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | feat(local-models): add llama.cpp GPU controls and runtime auto-update | **重大** — 在 Apple Silicon 上启用 Metal GPU 卸载；暴露运行时自动更新能力 |
| [#9503](https://github.com/agentscope-ai/QwenPaw/pull/9503) | feat(scroll): expose the compact trigger comparison and outcome | 压缩调试诊断改进 |
| [#9504](https://github.com/agentscope-ai/QwenPaw/pull/9504) | feat(feishu): expose channel.text_merge.v1 for non-streaming replies | 减少移动端通知骚扰 |
| [#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502) | fix(context): ask droppability instead of relevance in decision compaction | **修复** #9496 — 提升压缩有效性 |
| [#9499](https://github.com/agentscope-ai/QwenPaw/pull/9499) | feat(scroll): retry transient provider failures in continuation summary | 提升速率限制/5xx 错误期间的可靠性 |
| [#9498](https://github.com/agentscope-ai/QwenPaw/pull/9498) | fix(cli): mask persisted env values in qwenpaw env list | **安全修复** — 防止终端输出中 API 密钥泄露 |
| [#9497](https://github.com/agentscope-ai/QwenPaw/pull/9497) | fix(plugins): self-heal wiped plugin dependencies once at startup | 容器重建/升级后的插件自愈能力 |

### 正在开发中的 Open PR（10 项）

| PR | 标题 | 规模 | 状态 |
|----|------|------|------|
| [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) | feat(security): flag disguised text and remote payloads in skills | M | 审核中 |
| [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | feat(console): add opt-in unified chat with run recovery and per-chat tool isolation | XXXL | 审核中 |
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | feat(console): add full-duplex voice chat with agent handoffs | XXXL | 审核中 |
| [#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509) | fix(agents): fold completed-turn user inline media in scroll context | M | Open |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | feat(local-models): add managed MLX engine and runtime auto-update | XXL | Open |
| [#9321](https://github.com/agentscope-ai/QwenPaw/pull/9321) | fix(console): keep file cards for batched edits and guide shell delivery | L | Open |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | feat(console): add local engine, GPU, and auto-update controls | XL | Open |
| [#9421](https://github.com/agentscope-ai/QwenPaw/pull/9421) | feat(scroll): explain compaction decisions with /history compact | M | Open |
| [#9501](https://github.com/agentscope-ai/QwenPaw/pull/9501) | feat(mcp): answer MRTR input_required rounds in modern HTTP client | L | Open |
| [#9500](https://github.com/agentscope-ai/QwenPaw/pull/9500) | fix(skills): warn on broken SKILL.md frontmatter instead of failing silently | S | Open |

---

## 4. 社区热点

### 最活跃的 Issue（按评论数排序）

1. **[#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401)** — 多智能体部署使用反馈（12 条评论）
   - **概述：** 6 个月生产环境部署的综合反馈，包含 21 个平台问题与 5 个文档问题
   - **核心主题：** 行内 base64 图片处理、音频附件、token 估算、压缩行为、内存管理
   - **潜在需求：** 生产级多智能体可靠性与更清晰的文档

2. **[#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496)** — 决策模型压缩从不丢弃内容（11 条评论）
   - **概述：** ReMe 问题措辞导致决策模型保留而非丢弃已过时/重复的证据
   - **状态：** 已被 [#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502) 修复（从 relevance 改为 droppability）
   - **潜在需求：** 有效的上下文窗口管理

3. **[#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)** — MCP GitHub 服务连接错误（8 条评论）
   - **概述：** 连接 MCP GitHub 客户端时出现 503 错误（"已保存但尚未激活"）
   - **潜在需求：** 可靠的 MCP 集成

4. **[#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373)** — 技能池排序按钮（4 条评论）
   - **概述：** 功能请求，为技能库添加排序控件以应对大数据列表
   - **潜在需求：** 大量技能管理场景下的可用性

5. **[#9464](https://github.com/agentscope-ai/QwenPaw/issues/9464)** — 桌面版可能遗漏前端插件（4 条评论）
   - **概述：** 在初次启动扫描后加载的插件无法被桌面版检测到
   - **潜在需求：** 各平台一致的插件行为

### 热门 PR（按规模/关注度）

- **[#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)** (XXXL) — 带智能体交接的全双工语音对话
- **[#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425)** (XXXL) — 带运行恢复的统一对话
- **[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)** (XXL) — 托管 MLX 引擎（Apple Silicon）

---

## 5. Bug 与稳定性

### 已报告的 Bug（按严重程度/影响排序）

| 严重程度 | Issue | 概述 | 修复 PR |
|----------|-------|------|---------|
| **高** | [#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) | MODEL_QUOTA_EXCEEDED 错误完全阻止使用 | — |
| **高** | [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506) | Web 应用登录循环 — 邮箱登录成功但返回登录页 | — |
| **中** | [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | MCP GitHub 连接 503 错误 | — |
| **中** | [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505) | 长时间多日会话中滚动跳转到历史窗口边界 | — |
| **中** | [#9464](https://github.com/agentscope-ai/QwenPaw/issues/9464) | 桌面版可能遗漏启动后加载的前端插件 | — |
| **低** | [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508) | 行内 base64 媒体需整个轮次一起清除才被驱逐 | [#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509) |
| **低** | [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) | CronJobState 未在重启间持久化 | — |

### 今日修复的 Bug

- **#9498** — CLI env list 暴露 API 密钥（安全修复）
- **#9497** — 容器重建后插件自愈失败
- **#9502** — 决策压缩从不丢弃内容（relevance→droppability）
- **#9500** — 含损坏 frontmatter 的技能静默失败

---

## 6. 功能需求与路线图信号

### 高优先级功能需求

| 功能 | Issue/PR | 需求信号 | 近期纳入可能性 |
|------|----------|----------|----------------|
| 带智能体交接的全双工语音对话 | [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | XXXL PR 规模，活跃开发中 | **高** |
| 带运行恢复的统一对话 | [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | XXXL PR 规模，opt-in 方式 | **高** |
| 托管 MLX 引擎（Apple Silicon） | [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | XXL PR，基于已合并的 #8649 | **高** |
| 飞书 channel.text_merge.v1 | [#9459](https://github.com/agentscope-ai/QwenPaw/issues/9459) | 功能 PR 已合并，与微信对齐 | **已完成** |
| 技能池排序按钮 | [#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373) | Console + Skills 组件已标记 | **中** |
| 安全：伪装文本/载荷检测 | [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) | 审核中，对应 #9179 | **中** |
| 控制台 GPU/MLX 控制界面 | [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | 基于 #8647 叠加 | **高** |

### 用户需求中的路线图信号

- **上下文管理改进** — 多个 Issue（#9401、#9508、#9496）反映滚动/压缩痛点
- **MCP 可靠性** — #9410 和 #9501 表明 MCP 集成需要完善
- **本地模型成熟度** — 活跃开发（#8647、#8648、#8649）显示本地优先体验是重点方向
- **多平台语音** — #9417 表明语音能力是战略方向

---

## 7. 用户反馈总结

### 痛点

| 痛点 | 出现频率 | 影响程度 | 相关 Issue |
|------|----------|----------|------------|
| 上下文压缩无效 / 触发过晚 | 多份报告 | 高 — 导致会话卡顿 | [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401), [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496), [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508) |
| MODEL_QUOTA_EXCEEDED 错误 | 1 份报告但已阻塞 | 严重 — 无法使用产品 | [#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) |
| Web 应用登录循环 | 1 份报告 | 严重 — 阻塞移动端访问 | [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506) |
| MCP 服务连接失败 | 1 份报告 | 中 — 阻塞 GitHub 集成 | [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) |
| 长时间会话中的滚动问题 | 1 份报告 | 中 — 生产环境 UX 不佳 | [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505) |

### 积极信号

- **本地模型 GPU 控制**（#8649 已合并）— Apple Silicon 用户明确需要 GPU 可见性
- **语音对话**（#9417）— 大量开发投入表明用户需求强烈
- **安全改进**（#9453）— 对 Prompt 注入的主动防御受到认可
- **CLI 安全修复**（#9498）— 对潜在凭据泄露的快速响应

### 从反馈中涌现的使用场景

- **多智能体生产部署** — 运行协作式智能体系统的企业用户
- **长期频道会话** — 微信、飞书、Discord 上的长期对话
- **本地模型托管** — Apple Silicon MLX 和 llama.cpp 用户需要官方支持
- **MCP 工具集成** — GitHub、开发工作流自动化

---

## 8. 待办事项追踪

### 需要维护者关注的 Issue

| Issue | 存在时间 | 状态 | 优先级 | 需要采取的行动 |
|-------|----------|------|--------|----------------|
| [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) | 6 天 | Open，12 条评论 | **高** | 分流 21 个平台问题 + 5 个文档问题；考虑拆分为子 Issue |
| [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | 6 天 | Open，8 条评论 | **高** | 调查 MCP GitHub inactive 状态根本原因 |
| [#8646](https://github.com/agentscope-ai/QwenPaw/issues/8646) | 约 49 天 | Open | **中** | 随 PR #8647/#8648 一起跟进 |
| [#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) | 2 天 | Open | **严重** | 调查配额处理逻辑；用户无法使用产品 |
| [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506) | 1 天 | Open | **严重** | 移动端 Web 登录循环需要热修复候选 |

### 停滞的 PR

| PR | 存在时间 | 状态 | 阻塞原因 |
|----|----------|------|----------|
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | 约 49 天 | Open | 等待 #8649（现已合并）；合并顺序：#8647 → #8648 |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | 约 49 天 | Open | 等待 #8647 |
| [#9321](https://github.com/agentscope-ai/QwenPaw/pull/9321) | 11 天 | Open | 批量编辑的文件卡片处理 |

---

## 摘要指标

| 指标 | 数值 | 趋势 |
|------|------|------|
| 更新的 Issue（24h） | 12 | 持平 |
| 更新的 PR（24h） | 17 | ↑ 活跃 |
| 合并的 PR（24h） | 7 | ↑ 强劲 |
| 新版本发布 | 0 | — |
| 待解决的严重 Bug | 2 | ⚠️ 需关注 |
| 高优先级 Issue | 3 | ⚠️ 需分流 |
| 活跃的功能 PR | 10 | ↑ 管道健康 |

---

*日报依据 QwenPaw GitHub 2026-12-27 活动数据生成*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate an English technical report (a project digest) into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure
2. Keep all URLs, issue/PR references, code names, file paths, and technical identifiers in their original form
3. Use natural technical Chinese, not a literal word-for-word translation
4. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me go through the document and translate it section by section.

Key elements to preserve:
- Headings (# symbols)
- Tables with alignment
- Lists (ordered and unordered)
- Bold/italic text
- Horizontal rules (---)
- URLs and links
- Issue/PR references (#numbers)
- Code/project names
- Dates and numbers
- Emoji (📍, ✅)

Let me translate:

Title: "ZeroClaw Project Digest — 2026-12-27" → "ZeroClaw 项目摘要 — 2026-12-27"

Section 1: Today's Overview
- "ZeroClaw continues to show high development velocity with 50 PRs and 20 issues updated in the last 24 hours." → "ZeroClaw 在过去 24 小时内持续保持高开发强度，共有 50 个 PR 和 20 个 issues 发生更新。"
- "No new releases were published." → "本次未发布新版本。"
- "The project is actively addressing a mix of critical bugs (S1 severity workflow blockers) and incremental improvements across providers, channels, and the web dashboard." → "项目正在积极修复一系列关键 bug（S1 级别的流程阻断问题）以及 providers、channels 和 Web dashboard 的增量改进。"
- "Notably, 3 PRs reached merged/closed status, and multiple provider-specific fixes are in review." → "值得注意的是，有 3 个 PR 已合并或关闭，多个 provider 专项修复正在 review 中。"


- "The community remains engaged with 9-comment discussions on the v1.0.0 roadmap tracker, while several high-risk security and stability issues are actively being worked on." → "社区对 v1.0.0 路线图追踪器的讨论保持活跃（共 9 条评论），同时多个高风险的安全性和稳定性问题也在积极处理中。"

Section 2: Releases
- "No new releases today." → "今日无新版本发布。"
- "The project is tracking toward v1.0.0 via the active roadmap tracker (#12712)." → "项目正通过活跃的路线图追踪器 (#12712) 向 v1.0.0 推进。"

Section 3: Project Progress - Merged/Closed PRs Today
- A table with PRs and titles, needs careful translation of titles

Section 4: Community Hot Topics
- "Most Active Discussions" → "最活跃的讨论"
- "Central epic tracking order of releases and target dates" → "跟踪发布顺序和目标日期的中心 epic"
- "Replaces version plan in FND-001 foundational documentation" → "替换 FND-001 基础文档中的版本计划"
- "High community interest as project approaches major milestone" → "项目接近重要里程碑，社区关注度高"
- "Consolidation merge bypasses classification of incoming updates when typed Preference survivor exists" → "当存在类型化的 Preference 存留项时，合并操作会绕过对传入更新的分类处理"
- "Underlying need: predictable memory behavior during consolidation" → "核心需求：合并期间的内存行为可预测"
- "Model responses with both tool_calls AND content cause duplicate Telegram messages" → "模型响应中同时包含 tool_calls 和 content 时会导致 Telegram 消息重复"
- "Active development since August 2026" → "自 2026 年 8 月起持续开发"
- "STREAM_IDLE_TIMEOUT = 300s cannot be overridden via timeout_secs" → "STREAM_IDLE_TIMEOUT = 300s 无法通过 timeout_secs 覆盖"
- "Affects slow-first-token responses; causes false "provider timed out" errors" → "影响首 token 响应较慢的场景；导致误报 provider 超时错误"
- "Channel sessions re-prefill entire conversation on every message" → "Channel 会话在每条消息时重新填充整个对话"
- "Prefix-cache replay diverges at first user message" → "前缀缓存回放在首条用户消息处发散"
- "Affects Mattermost, Telegram, and all process_channel_message paths" → "影响 Mattermost、Telegram 和所有 process_channel_message 路径"

Section 5: Bugs & Stability - S1, S2, S3 classifications
- "Workflow Blocked (Must Fix)" → "流程阻断（必须修复）"
- "Degraded Behavior" → "功能降级"
- "Minor Issues" → "次要问题"
- "Fix PRs in Review" → "修复 PR 正在 review 中"

Section 6: Feature Requests & Roadmap Signals
- "Active Feature Development" → "活跃的功能开发"
- "Central planning document" → "中心规划文档"
- "Shipped — opt-in /v1/rerank endpoint" → "已发布——可选接入的 /v1/rerank 端点"
- "Parking lot; long-standing request" → "搁置区；长期需求"
- "Part of 12-part Goal V1 proposal" → "Goal V1 提案（12 部分）的一部分"
- "Part of Goal V1 proposal (5/12)" → "Goal V1 提案的一部分（5/12）"
- "Major runtime refactor" → "重大运行时重构"
- "New channel enhancement" → "新 channel 增强"
- "Likely Near-Term Inclusions" → "近期可能纳入"
- "Provider token accounting fixes" → "Provider token 计费修复"
- "Multiple PRs (#13750, #13749, #13746, #13745) address cache write/read token tracking across providers (Moonshot, Gemini, Bedrock, Azure)" → "多个 PR (#13750, #13749, #13746, #13745) 修复了跨 provider 的缓存写入/读取 token 追踪问题（Moonshot、Gemini、Bedrock、Azure）"
- "Security sandboxing for cron" → "Cron 安全沙箱"
- "Active development with comprehensive scope" → "全面范围内的活跃开发"

Section 7: User Feedback Summary
- "Pain Points Identified" → "用户痛点识别"
- "Users experiencing false "provider timed out" errors due to hard-coded 300s streaming timeout" → "用户因硬编码的 300s 流式超时设置而遭遇虚假的 provider 超时错误"
- "Telegram duplicate messages and channel session re-prefill issues causing confusion" → "Telegram 消息重复和 channel 会话重新填充问题引发困惑"
- "Consolidation logic produces unexpected results when merging typed preferences" → "合并逻辑在处理类型化偏好时产生意外结果"
- "Web dashboard issues with tool catalog staleness and chat_template_kwargs serialization problems" → "Web dashboard 存在工具目录陈旧和 chat_template_kwargs 序列化问题"
- "Default forbidden paths don't cover WSL mounts, Windows system drive, or UNC paths" → "默认禁止路径未覆盖 WSL 挂载、Windows 系统驱动器或 UNC 路径"
- "Multiple successful bug fixes released" → "多个 bug 修复成功发布"
- "Ongoing maintenance across 8+ provider integrations" → "持续维护 8+ 个 provider 集成"
- "Community remains engaged with 9 comments on roadmap" → "社区对路线图的讨论保持活跃（9 条评论）"

Section 8: Backlog Watch
- "Long-Running Issues Needing Maintainer Attention" → "需要维护者关注的长周期问题"
- "Parking lot status" → "搁置状态"
- "PRs Awaiting Review" → "待 review 的 PR"
- "OpenRouter HTTP error sanitization" → "OpenRouter HTTP 错误净化"
- "Cron/skill sandboxing" → "Cron/技能沙箱"
- "Session execution scopes" → "会话执行范围"
- "Matrix Goal controls" → "Matrix Goal 控件"

End of digest footer → 摘要结束 | 数据截至 2026-12-27 | zeroclaw-labs/zeroclaw

Now working through the PR titles from the tables, translating each one:

For the merged/closed PRs:
- "fix(web): keep SOP step numbers unique after deletion" → "fix(web): 删除后保持 SOP 步骤编号唯一"
- "Surface ACP TodoWrite plan persistence failures" → "暴露 ACP TodoWrite 计划持久化失败"
- "memory recall: external rerank stage" → "memory recall：外部重排阶段"
- "cost.enforcement.mode ignored" → "cost.enforcement.mode 被忽略"
- "default forbidden_paths coverage" → "默认 forbidden_paths 覆盖范围"
- "tool_search counts "the"/"a" like words" → "tool_search 将"the"/"a"等词计入"
- "Dashboard session list blank sessions" → "Dashboard 会话列表空白会话"
- "memory_recall ignores per-query search_mode overrides" → "memory_recall 忽略按查询的 search_mode 覆盖"

For the active PRs:
- "Matrix Goal controls at turn boundaries" → "Matrix Goal 在回合边界处的控件"
- "Compose execution scopes, capture approval replies" → "组合执行范围，捕获审批回复"
- "Confine cron jobs and skill tools" → "限制 cron 作业和技能工具"
- "Retime existing cron and heartbeat workers" → "重新调整现有 cron 和心跳 worker 的时间"
- "Goal execution epochs and deferred controls" → "Goal 执行轮次和延迟控件"

For the fix PRs in review:
- "Keep loop notes out of system prompt" → "将循环注释排除在系统提示词之外"
- "Sanitize HTTP error bodies on OpenRouter streaming path" → "在 OpenRouter 流式路径中净化 HTTP 错误体"
- "Read ElevenLabs 422 validation errors" → "读取 ElevenLabs 422 验证错误"
- "Read Moonshot cache tokens from usage" → "从 usage 中读取 Moonshot 缓存 token"
- "Keep Gemini thought/total token counts" → "保留 Gemini thought/total token 计数"
- "Count prompt cache reads/writes in Bedrock" → "计算 Bedrock 中的提示缓存读取/写入"
- "Keep cached/reasoning tokens for Azure OpenAI" → "为 Azure OpenAI 保留 cached/reasoning token"
- "Read tool calls from every Copilot response choice" → "从每个 Copilot 响应选择中读取工具调用"

For issues:
- "Memory: preference provenance bypass on consolidation" → "Memory：合并时偏好溯源绕过"
- "Telegram delivers duplicates on tool_call+content" → "Telegram 在 tool_call+content 时发送重复消息"
- "Channel re-prefill breaks prefix-cache replay" → "Channel 重新填充破坏前缀缓存回放"
- "Bot ignores DMs when reply pacing enabled" → "启用回复节奏控制时 Bot 忽略私信"
- "WebUI saves chat_template_kwargs as string vs object" → "WebUI 将 chat_template_kwargs 保存为字符串而非对象"
- "Tool catalog cache never invalidated after reload" → "重新加载后工具目录缓存永不过期"
- "Piper TTS sends OpenAI-style requests to wrong endpoint" → "Piper TTS 向错误端点发送 OpenAI 格式请求"
- "Bedrock repeats text when [IMAGE: marker unclosed" → "Bedrock 在 [IMAGE: 标记未关闭时重复文本"
- "WhatsApp document persistence" → "WhatsApp 文档持久化"
- "Matrix Goal controls" → "Matrix Goal 控件"
- "Goal execution epochs and deferred controls" → "Goal 执行轮次和延迟控件"
- "Compose execution scopes, capture approval replies" → "组合执行范围，捕获审批回复"
- "Confine cron jobs and skill tools" → "限制 cron 作业和技能工具"
- "Roadmap to v1.0.0" → "通往 v1.0.0 的路线图"
- "External rerank stage for memory recall" → "memory recall 的外部重排阶段"
- "MariaDB memory backend support" → "MariaDB memory 后端支持"
- "Streaming clients hard-code 300s idle timeout" → "流式客户端硬编码 300s 空闲超时"
- "SOP editor edits wrong row after deletion, blocks saving" → "SOP 编辑器在删除后编辑了错误的行，导致无法保存"

I need to ensure the Chinese version maintains a consistent technical tone, avoids awkward phrasing, and stays natural throughout. The key is using precise technical terminology while keeping the overall narrative flowing smoothly.
</think>


# ZeroClaw 项目摘要 — 2026-12-27

## 1. 今日概览

ZeroClaw 在过去 24 小时内持续保持高开发强度，共有 50 个 PR 和 20 个 issues 发生更新。本次未发布新版本。项目正在积极修复一系列关键 bug（S1 级别的流程阻断问题）以及 providers、channels 和 Web dashboard 的增量改进。值得注意的是，有 3 个 PR 已合并或关闭，多个 provider 专项修复正在 review 中。社区对 v1.0.0 路线图追踪器的讨论保持活跃（共 9 条评论），同时多个高风险的安全性和稳定性问题也在积极处理中。

---

## 2. 版本发布

**今日无新版本发布。** 项目正通过活跃的路线图追踪器（[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)）向 v1.0.0 推进。

---

## 3. 项目进展

### 今日合并/关闭的 PR
| PR | 标题 | 影响 |
|----|------|------|
| [#13723](https://github.com/zeroclaw-labs/zeroclaw/pull/13723) | fix(web): 删除后保持 SOP 步骤编号唯一 | Web dashboard 工作流修复 |
| [#11020](https://github.com/zeroclaw-labs/zeroclaw/issues/11020) | 暴露 ACP TodoWrite 计划持久化失败（已关闭） | Memory/配置可靠性 |
| [#12022](https://github.com/zeroclaw-labs/zeroclaw/issues/12022) | memory recall：外部重排阶段（已关闭） | Memory 增强已上线 |
| [#12477](https://github.com/zeroclaw-labs/zeroclaw/issues/12477) | cost.enforcement.mode 被忽略（已关闭） | 配置/运行时修复 |
| [#12134](https://github.com/zeroclaw-labs/zeroclaw/issues/12134) | 默认 forbidden_paths 覆盖范围（已关闭） | 安全加固 |
| [#13673](https://github.com/zeroclaw-labs/zeroclaw/issues/13673) | tool_search 将"the"/"a"等词计入（已关闭） | 搜索轻微修复 |
| [#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663) | Dashboard 会话列表存在空白会话（已关闭） | Web dashboard 轻微修复 |
| [#13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612) | memory_recall 忽略按查询的 search_mode 覆盖（已关闭） | Memory/SQLite 修复 |

### 正在推进的功能活跃 PR
| PR | 标题 | 规模 | 关注领域 |
|----|------|------|----------|
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | Matrix Goal 在回合边界处的控件 | XL | Agent/Goals |
| [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) | 组合执行范围，捕获审批回复 | XL | Session/运行时 |
| [#13327](https://github.com/zeroclaw-labs/zeroclaw/pull/13327) | 限制 cron 作业和技能工具 | XL | 安全/沙箱化 |
| [#13352](https://github.com/zeroclaw-labs/zeroclaw/pull/13352) | 重新调整现有 cron 和心跳 worker 的时间 | L | 运行时/Cron |
| [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882) | Goal 执行轮次和延迟控件 | XL | Agent/Goals |

---

## 4. 社区热门话题

### 最活跃的讨论

**1. 通往 v1.0.0 的路线图**（[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)）— 9 条评论，tracker
- 跟踪发布顺序和目标日期的中心 epic
- 替换 FND-001 基础文档中的版本计划
- 项目接近重要里程碑，社区关注度高

**2. Memory 偏好溯源 bug**（[#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)）— 5 条评论，高风险
- 当存在类型化的 `Preference` 存留项时，合并操作会绕过对传入更新的分类处理
- 核心需求：合并期间的内存行为可预测

**3. Telegram 消息重复**（[#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718)）— 4 条评论，进行中，高风险
- 模型响应中同时包含 `tool_calls` 和 content 时会导致 Telegram 消息重复
- 自 2026 年 8 月起持续开发

**4. 流式超时硬编码**（[#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)）— 4 条评论，进行中
- `STREAM_IDLE_TIMEOUT = 300s` 无法通过 `timeout_secs` 覆盖
- 影响首 token 响应较慢的场景；导致误报 "provider timed out" 错误

**5. Channel 重新填充 bug**（[#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549)）— 4 条评论
- Channel 会话在每条消息时重新填充整个对话
- 前缀缓存回放在首条用户消息处发散
- 影响 Mattermost、Telegram 和所有 `process_channel_message` 路径

---

## 5. Bug 与稳定性

### S1 — 流程阻断（必须修复）
| Issue | 标题 | 风险 | 状态 |
|-------|------|------|------|
| [#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) | 流式客户端硬编码 300s 空闲超时 | 高 | 进行中 |
| [#13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722) | SOP 编辑器在删除后编辑了错误的行，导致无法保存 | — | 开放 |

### S2 — 功能降级
| Issue | 标题 | 风险 | 状态 |
|-------|------|------|------|
| [#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) | Memory：合并时偏好溯源绕过 | 高 | 已确认 |
| [#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718) | Telegram 在 tool_call+content 时发送重复消息 | 高 | 进行中 |
| [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) | Channel 重新填充破坏前缀缓存回放 | — | 开放 |
| [#13632](https://github.com/zeroclaw-labs/zeroclaw/issues/13632) | 启用回复节奏控制时 Bot 忽略私信 | — | 待复现 |
| [#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683) | WebUI 将 chat_template_kwargs 保存为字符串而非对象 | — | 开放 |
| [#13698](https://github.com/zeroclaw-labs/zeroclaw/issues/13698) | 重新加载后工具目录缓存永不过期 | — | 开放 |
| [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) | Piper TTS 向错误端点发送 OpenAI 格式请求 | — | 开放 |

### S3 — 次要问题
| Issue | 标题 | 状态 |
|-------|------|------|
| [#13728](https://github.com/zeroclaw-labs/zeroclaw/issues/13728) | Bedrock 在 `[IMAGE:` 标记未关闭时重复文本 | 开放 |
| [#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663) | Dashboard 会话列表存在空白会话 | 已关闭 ✓ |
| [#13673](https://github.com/zeroclaw-labs/zeroclaw/issues/13673) | tool_search 将"the"/"a"等词计入 | 已关闭 ✓ |

### 正在 Review 中的修复 PR
- [#13742](https://github.com/zeroclaw-labs/zeroclaw/pull/13742) — 将循环注释排除在系统提示词之外
- [#13712](https://github.com/zeroclaw-labs/zeroclaw/pull/13712) — 在 OpenRouter 流式路径中净化 HTTP 错误体（高风险）
- [#13751](https://github.com/zeroclaw-labs/zeroclaw/pull/13751) — 读取 ElevenLabs 422 验证错误
- [#13750](https://github.com/zeroclaw-labs/zeroclaw/pull/13750) — 从 usage 中读取 Moonshot 缓存 token
- [#13749](https://github.com/zeroclaw-labs/zeroclaw/pull/13749) — 保留 Gemini thought/total token 计数
- [#13746](https://github.com/zeroclaw-labs/zeroclaw/pull/13746) — 计算 Bedrock 中的提示缓存读取/写入
- [#13745](https://github.com/zeroclaw-labs/zeroclaw/pull/13745) — 为 Azure OpenAI 保留 cached/reasoning token
- [#13743](https://github.com/zeroclaw-labs/zeroclaw/pull/13743) — 从每个 Copilot 响应选择中读取工具调用

---

## 6. 功能请求与路线图信号

### 活跃的功能开发
| Issue/PR | 标题 | 备注 |
|----------|------|------|
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | 通往 v1.0.0 的路线图 | 中心规划文档 |
| [#12022](https://github.com/zeroclaw-labs/zeroclaw/issues/12022) ✓ | memory recall 的外部重排阶段 | 已上线——可选接入的 `/v1/rerank` 端点 |
| [#4668](https://github.com/zeroclaw-labs/zeroclaw/issues/4668) | MariaDB memory 后端支持 | 搁置区；长期需求 |
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | Matrix Goal 控件 | Goal V1 提案（12 部分）的一部分 |
| [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882) | Goal 执行轮次 | Goal V1 提案的一部分（5/12） |
| [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) | Session 执行范围 | 重大运行时重构 |
| [#13738](https://github.com/zeroclaw-labs/zeroclaw/issues/13738) | WhatsApp 文档持久化 | 新 channel 增强 |

### 近期可能纳入
- **Provider token 计费修复** — 多个 PR（#13750、#13749、#13746、#13745）修复了跨 provider 的缓存写入/读取 token 追踪问题（Moonshot、Gemini、Bedrock、Azure）
- **Cron 安全沙箱** — #13327 限制 cron 作业和技能工具
- **Matrix Goal 控件** — 全面范围内的活跃开发

---

## 7. 用户反馈摘要

### 识别的痛点
1. **Provider 可靠性**：用户因硬编码的 300s 流式超时设置而遭遇虚假的 "provider timed out" 错误（[#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)）
2. **Channel 可靠性**：Telegram 消息重复和 channel 会话重新填充问题引发用户困惑（[#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718)、[#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549)）
3. **Memory 行为**：合并逻辑在处理类型化偏好时产生意外结果（[#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)）
4. **Web dashboard 体验**：工具目录重新加载后过期、chat_template_kwargs 序列化问题（[#13698](https://github.com/zeroclaw-labs/zeroclaw/issues/13698)、[#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683)）
5. **安全缺口**：默认 forbidden paths 未覆盖 WSL 挂载、Windows 系统驱动器或 UNC 路径（[#12134](https://github.com/zeroclaw-labs/zeroclaw/issues/12134)）— **现已修复**

### 积极信号
- 多个 bug 修复成功关闭（SOP 步骤编号、cost enforcement mode、memory search mode 覆盖、forbidden paths 覆盖）
- 跨 8+ 个 provider 集成的活跃维护
- 社区对路线图保持关注（v1.0.0 tracker 上 9 条评论）

---

## 8. 待办事项关注

### 需要维护者关注的长周期问题
| Issue | 时长 | 标题 | 风险 | 备注 |
|-------|------|------|------|------|
| [#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718) | ~5 个月 | Telegram 消息重复 | 高 | 进行中但未解决 |
| [#4668](https://github.com/zeroclaw-labs/zeroclaw/issues/4668) | ~9 个月 | MariaDB memory 支持 | 中 | 搁置状态 |
| [#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) | ~3.5 个月 | 硬编码流式超时 | 中 | 进行中 |
| [#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) | ~3.5 个月 | Memory 偏好溯源 | 高 | 已确认但未开始 |

### 待 review 的 PR
| PR | 规模 | 关注点 | 风险 |
|----|------|--------|------|
| [#13712](https://github.com/zeroclaw-labs/zeroclaw/pull/13712) | XS | OpenRouter HTTP 错误净化 | 高 |
| [#13327](https://github.com/zeroclaw-labs/zeroclaw/pull/13327) | XL | Cron/技能沙箱 | 高 |
| [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) | XL | Session 执行范围 | — |
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | XL | Matrix Goal 控件 | — |

---

**摘要结束** | 数据截至 2026-12-27 | [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*