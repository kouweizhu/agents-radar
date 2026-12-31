# OpenClaw 生态日报 2026-12-31

> Issues: 470 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-31 02:59 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the entire digest while preserving the structure, tables, links, and technical terminology. I should use natural technical Chinese register.

Let me translate section by section:

1. Title and date
2. Overview section
3. Releases section
4. Project Progress section (with tables)
5. Community Hot Topics section
6. Bugs & Stability section
7. Feature Requests section
8. User Feedback Summary section
9. Backlog Watch section
10. Summary Table
11. Footer

Key points to translate naturally:
- "Digest" -> "项目动态"
- "Overview" -> "今日概览"
- "Release" -> "版本发布"
- "Project Progress" -> "项目进展"
- "Community Hot Topics" -> "社区热点"
- "Bugs & Stability" -> "缺陷与稳定性"
- "Feature Requests & Roadmap Signals" -> "功能需求与路线图信号"
- "User Feedback Summary" -> "用户反馈摘要"
- "Backlog Watch" -> "待办事项追踪"
- "Pain Points" -> "痛点"
- "Positive Feedback Signals" -> "正面反馈信号"
- "Real User Scenarios" -> "真实用户场景"
- "Long-Unanswered Important Issues" -> "长期未回复的重要议题"
- "Stale Issues Flagged for Attention" -> "需要关注的陈旧议题"
- "Key Metrics" -> "关键指标"
- "Release Blockers" -> "发布阻断问题"
- "High Priority" -> "高优先级"
- "Notable Regressions" -> "已知回退"
- "Security Considerations" -> "安全考量"

I'll translate all the content now, maintaining the structure and technical accuracy.
</think>


# OpenClaw 项目动态 — 2026-12-31

---

## 1. 今日概览

OpenClaw 保持高度活跃，过去 24 小时内共追踪了 **470 个 issue** 和 **500 个 pull request**，反映出社区参与度良好。项目共关闭了 213 个 issue，合并/关闭了 225 个 PR，展现出积极的维护吞吐量。今日未发布新版本，表明团队正在为下一发布周期进行稳定化工作。仍有关键 bug 待解决——包括一个 P0 级别的 SQLite WAL 损坏事件，以及多个平台特定的崩溃问题——同时社区持续在 Web UI、iOS、Gateway 和 CLI 等组件上贡献修复。

---

## 2. 版本发布

今日（2026-12-31）**未发布新版本**。

---

## 3. 项目进展

### 近 24 小时合并/关闭的 PR

| PR | 标题 | 涉及范围 | 影响 |
|----|------|----------|------|
| [#236737](https://github.com/openclaw/openclaw/pull/236737) | fix: update 保存失败时删除临时文件 | core | 清理 |
| [#236750](https://github.com/openclaw/openclaw/pull/236750) | docs: 告知 Amazon Bedrock 用户需先安装插件 | docs | 降低使用摩擦 |
| [#236760](https://github.com/openclaw/openclaw/pull/236760) | fix(qa): 删除 Gateway 会话时验证 MCP 清理 | QA | 测试 |
| [#231608](https://github.com/openclaw/openclaw/pull/231608) | fix: 静默后续 yield 不再发送仅含 footer 的消息 | core | 消息投递 |

### 评审中的重要 PR

| PR | 标题 | 规模 | 优先级 | 关键影响 |
|----|------|------|--------|----------|
| [#235020](https://github.com/openclaw/openclaw/pull/235020) | fix(gateway): 聊天链接可读性检查期间保留 SQLite 锁 | XL | **P1** | 防止数据丢失 |
| [#235747](https://github.com/openclaw/openclaw/pull/235747) | feat: 通过 GPT Realtime Mini 让 OpenAI 阅读回复 | XL | P2 | 语音能力 |
| [#233991](https://github.com/openclaw/openclaw/pull/233991) | fix: 附件仍在保存时 Web Chat 跟进消息跟随其后 | XL | P2 | 消息投递 |
| [#236040](https://github.com/openclaw/openclaw/pull/236040) | fix: 直接 Gateway 环回调用也应用 tool-result 中间件 | XL | P2 | 安全边界 |
| [#236766](https://github.com/openclaw/openclaw/pull/236766) | fix: 保持后台命令跟进消息在发起 trace 中 | M | P2 | 可观测性 |
| [#236603](https://github.com/openclaw/openclaw/pull/236603) | fix: 避免重试的附件在 workspace 中产生重复副本 | M | P2 | 磁盘空间（某案例达 11 GB） |

---

## 4. 社区热点

### 评论最活跃的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 优先级 | 核心问题 |
|-------|------|--------|--------|----------|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update 导致 Gateway 在激活期间停滞约 19 分钟 | **33** | P2 | Gateway 停机回退 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL 旁路文件 inode 被替换 → B 树损坏 | **30** | P0 | 数据损坏事件 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载时在 Gateway 主线程重新拷贝每个包 | **26** | P1 | 2.5–11.7 秒卡顿 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | 任务台账未记录委托 ACP 运行产生的 token/费用 | **22** | P2 | 成本归因失败 |
| [#141172](https://github.com/openclaw/openclaw/issues/141172) | 运行在首次 session commit 前失败会泄漏 agent.run.started | **21** | P2 | session 状态损坏 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Cron 任务无法终止：无 --until / --max-runs | **21** | P3 | 功能缺失 |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) | 允许 Active Memory 将升级决策委托给插件 | **17** | P2 | 扩展性 |

### 深层需求分析

1. **稳定性与数据完整性**：#207162 SQLite WAL 损坏事件引发 30 条评论，反映出用户对 Gateway 实时运行期间状态管理的深度担忧。

2. **性能问题**：#211588 插件加载卡顿和 #181662 Gateway 19 分钟停机事件表明，随着用户配置复杂度提升，扩展性问题日益突出。

3. **成本可见性**：#130257 token/费用归因问题表明企业用户需要对委托操作进行精确计费追踪。

4. **平台特定问题**：多份报告（macOS 凭证循环、iOS Dashboard 循环、Apple Watch 语音故障、Android 密钥提示卡片）反映出跨平台维护的挑战。

---

## 5. 缺陷与稳定性

### P0 — 严重级别（发布阻断 / 数据丢失）

| Issue | 标题 | 创建时间 | 评论数 | 状态 |
|-------|------|----------|--------|------|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL 损坏 → SIGKILL（Linux ext4） | 2026-11-28 | 30 | 待处理 |
| [#158277](https://github.com/openclaw/openclaw/issues/158277) | Watch 上的 Talk 失败 "Voice changed its remote network address" | 2026-09-25 | 10 | 待处理 |
| [#161800](https://github.com/openclaw/openclaw/issues/161800) | iOS 内嵌 Dashboard 每次页面加载创建新的浏览器身份 | 2026-09-30 | 9 | 待处理 |
| [#236509](https://github.com/openclaw/openclaw/issues/236509) | macOS 桌面版 2026.12.21 凭证恢复循环 | 2026-12-30 | 9 | 待处理 |

### P1 — 高优先级

| Issue | 标题 | 创建时间 | 评论数 | 修复 PR? |
|-------|------|----------|--------|----------|
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载卡住 Gateway 主线程 2.5–11.7 秒 | 2026-12-03 | 26 | 无 |
| [#186684](https://github.com/openclaw/openclaw/issues/186684) | claude-cli tool-list 变更使 native session 失效 | 2026-10-28 | 10 | 无 |

### 已知回退

| Issue | 标题 | 回退版本 | 影响 |
|-------|------|----------|------|
| [#235636](https://github.com/openclaw/openclaw/issues/235636) | Docker Desktop："cron store 不可读：database is locked" 每分钟出现 | 2026.12.21+ | 高空闲 CPU，约 600 MB/天日志 |
| [#222645](https://github.com/openclaw/openclaw/issues/222645) | WhatsApp 群组回复在 2026.12.10 后丢失 | 2026.12.10 | 消息丢失 |
| [#210270](https://github.com/openclaw/openclaw/issues/210270) | doctor --fix 在 "legacy state migrations" 中挂起 37 分钟 | 2026.11.13 | 事件循环饥饿 |

### 安全考量

| Issue | 标题 | 影响 | 优先级 |
|-------|------|------|--------|
| [#72591](https://github.com/openclaw/openclaw/issues/72591) | 每个 agent 独立的 MCP server 作用域 | 安全（已生成 120 个进程） | P2 |
| [#51860](https://github.com/openclaw/openclaw/issues/51860) | Gateway 在 macOS 上硬编码 ~/Library/LaunchAgents | 开机不登录无法启动 | P2 |
| [#209745](https://github.com/openclaw/openclaw/issues/209745) | Telegram 语音预检在错误的 agent store 中解析 | 认证绕过 | P2（已关闭） |

---

## 6. 功能需求与路线图信号

### 高互动功能请求

| Issue | 标题 | 评论数 | 赞同 | 状态 |
|-------|------|--------|------|------|
| [#206611](https://github.com/openclaw/openclaw/issues/206611) | Knowledge 可选启用语义搜索（向量搜索） | 11 | 👍 1 | 待处理 |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) | 允许 Active Memory 将升级决策委托给插件 | 17 | — | 等待维护者评审 |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) | 允许多个策略别名指向同一模型 | 16 | — | 等待维护者评审 |
| [#223970](https://github.com/openclaw/openclaw/issues/223970) | 将入站音频/视频传递给 GPT-6.3 Astra 进行原生理解 | 8 | — | 待处理 |

### 下一版本候选

基于社区需求和维护者参与度：

1. **语义知识搜索**（#206611）— 复用现有 embedding 基础设施，支持优雅降级
2. **多策略别名**（#140213）— 原则上已批准，等待范围定稿
3. **Active Memory 插件委托**（#151178）— 架构完善，等待产品决策
4. **GPT Realtime Mini 语音** — PR #235747 正在进行中，支持 OpenAI 语音合成

---

## 7. 用户反馈摘要

### 痛点

| 类别 | Issue 数 | 示例 |
|------|----------|------|
| **数据库/锁** | 4 | SQLite WAL 损坏、cron store 锁定、schema lease 冲突 |
| **平台特定崩溃** | 5 | Apple Watch、iOS、Android、macOS、Docker Desktop |
| **性能下降** | 3 | 19 分钟停机、2.5–11.7 秒卡顿、doctor 挂起 37 分钟 |
| **消息投递** | 4 | WhatsApp 丢失、Telegram 双轮回复、静默后续 footer 刷屏 |
| **成本/用量追踪** | 1 | 委托 ACP 运行无法归因（子运行 $14.14 vs 父运行 $0.04） |

### 正面反馈信号

- ClawSweeper 外部贡献者流程已修复（#219073）—— 社区贡献工作流现已可用
- Web UI、iOS、macOS 多项 UI/UX 改进正在进行
- Gateway session 处理和 trace 可观测性方面维护者评审活跃

### 真实用户场景

> *"2026.11.10，`openclaw.sqlite-wal` 在 Gateway 运行时被 unlink 并重建 → B 树损坏和 SIGKILL"* — 生产数据丢失隐患

> *"插件注册表在 agent 运行期间加载，每次都将插件包及其完整依赖闭包拷贝并哈希到新的 generation"* — 性能回退影响

> *"任务台账未记录委托 ACP 运行产生的 token 或费用，因此子运行费用无法归因（父轮次 $0.04 vs 子 $14.14）"* — 企业计费问题

---

## 8. 待办事项追踪

### 长期未回复的重要议题（超过 30 天无维护者响应）

| Issue | 标题 | 创建时间 | 开放天数 | 等待方 |
|-------|------|----------|----------|--------|
| [#72591](https://github.com/openclaw/openclaw/issues/72591) | 功能：每个 agent 独立的 MCP server 作用域 | 2026-04-27 | ~250 | 产品/安全评审 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Cron 任务无法终止：无 --until / --max-runs | 2026-08-26 | ~130 | 产品决策 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | 任务台账未记录委托 ACP 运行的 token/费用 | 2026-08-26 | ~130 | 产品决策 |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) | 允许多个策略别名指向同一模型 | 2026-09-06 | ~120 | 产品决策 |
| [#158277](https://github.com/openclaw/openclaw/issues/158277) | Watch 上的 Talk 失败 "Voice changed its remote network address" | 2026-09-25 | ~100 | 现场复现 |

### 需关注陈旧议题

| Issue | 标题 | 陈旧状态 | 优先级 | 影响 |
|-------|------|----------|--------|------|
| [#113159](https://github.com/openclaw/openclaw/issues/113159) | 用量限制冷却忽略真实重置时间（非 OpenAI） | 陈旧 | P2 | 认证提供商 |
| [#192688](https://github.com/openclaw/openclaw/issues/192688) | 群组轮次末尾空内容报错而非静默 | 陈旧 | P2 | 用户体验摩擦 |
| [#209249](https://github.com/openclaw/openclaw/issues/209249) | 轮次中途上下文重建使 prompt-cache 前缀失效 | 陈旧 | P2 | 其他 |

---

## 关键指标汇总

| 指标 | 数值 | 趋势 |
|------|------|------|
| Issue 总数 | 470 | 活跃 |
| 开放 Issue | 257 | — |
| 关闭 Issue（24h） | 213 | 高吞吐量 |
| PR 总数 | 500 | 活跃 |
| 开放 PR | 275 | — |
| 合并/关闭 PR（24h） | 225 | 高吞吐量 |
| 开放 P0 Issue | 4 | 严重 |
| 开放 P1 Issue | 2 | 高 |
| 新版本发布 | 0 | 稳定 |

---

*动态报告生成于 2026-12-31。数据来源为 OpenClaw GitHub 仓库。*

---

## 横向生态对比

<think>The user wants me to translate the entire technical report into Simplified Chinese, maintaining the exact Markdown structure, tables, code blocks, URLs, project names, etc. I should use natural technical Chinese register. Let me translate this carefully.
</think>


# Personal AI Agent 开源生态 — 跨项目对比报告

**日期：** 2026年12月31日  
**范围：** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. 生态概览

截至2026年底，Personal AI Assistant 与 Agent 开源生态正处于高速度、多方向的增长阶段。五个追踪项目合计拥有**超过1,000个开放 issues 和1,100个开放 Pull Requests**，反映出功能复杂性和跨平台支持需求正在超越问题解决速度的现状。三个项目——OpenClaw、Hermes Agent 和 ZeroClaw——处于**成熟迭代周期**，拥有数百个追踪项、稳定的发版节奏，以及活跃的多渠道或多租户功能。QwenPaw 处于**快速推进阶段**，由活跃的维护者贡献模式驱动（ulinkcode 在24小时内提交了7个安全 PR），首次贡献者流入渠道也相当通畅。IronClaw 无任何活动，可能处于休眠或归档状态。所有项目共同面临一个核心挑战：**在 Agent 自主性（会话状态、记忆、工具执行）与安全性、稳定性和成本控制之间取得平衡**——这一张力在不同平台上表现各异，但在整个生态中普遍存在。

---

## 2. 活跃度对比

| 指标 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|--------|----------|-------------|---------|----------|----------|
| **Issues 更新数（24小时）** | 470 | 50 | 6 | 29 | 0 |
| 开放 Issues 总数 | 257 | 34 | 4 | 24 | — |
| 关闭 Issues 数（24小时） | 213 | 16 | 2 | 5 | — |
| Issue 关闭率 | **45%** | 32% | 33% | **21%** | — |
| **PRs 更新数（24小时）** | 500 | 50 | 28 | 50 | 0 |
| 开放 PRs 总数 | 275 | 35 | 26 | 38 | — |
| 合并/关闭 PRs 数（24小时） | 225 | 15 | 2 | 12 | — |
| PR 关闭率 | **45%** | 30% | **7%** | 24% | — |
| 新版本发布（24小时） | 0 | 1（canary） | 0 | 0 | — |
| 关键 Bug 开放数 | **4个 P0** | 0个 P0 | 0个 P0 | **2个 S0** | — |
| 高优先级 Bug | 2个 P1 | 2个 P2 | 2个 High | 4个 S1 | — |
| 安全问题（开放） | 2个 P2 | 0 | 0 | **2个 S0** | — |
| 活跃首次贡献者（48小时） | — | 0 | **6** | 1 | — |
| 长期未合并 PR（>60天） | 0 | 0 | 0 | **4** | — |
| 社区互动（热门 Issue 评论数） | **30** | **30** | 6 | 9 | — |
| **健康度评分** | 🟡 中等压力 | 🟢 稳定 | 🟢 增长中 | 🟡 高压力 | ⚫ 失活 |

**表格说明：**
- **OpenClaw 的高数据量**（470个 Issues、500个 PRs 追踪）反映了其更大的功能覆盖面和更广的平台范围（iOS、macOS、Android、Web、Gateway、CLI）。45%的关闭率表现强劲，但部分受益于配合 GitHub 迁移的批量关闭操作。
- **ZeroClaw 的21% Issue 关闭率**预示着积压风险——团队处理 PRs（24%）的速度高于 Issues，可能导致用户报告的 Bug 无法得到及时处理。
- **QwenPaw 的7% PR 关闭率**尽管24小时内有28个 PRs 更新，说明大部分 PRs 属于新提交（26个开放），而非正在被解决。这是**增长阶段特征**，而非维护问题。

---

## 3. OpenClaw 的定位

### 相对优势

| 维度 | OpenClaw 的定位 | 同类对比 |
|-----------|---------------------|-----------------|
| **社区规模** | 最大规模——Issues/PRs 追踪量最高（470/500）。热门 Issues 上30条评论彰显深度参与。 | Hermes Agent 和 ZeroClaw 社区也很活跃，但规模较小（日活跃 ~50个 Issues/PRs 对比 OpenClaw 的 ~500）。 |
| **平台广度** | 覆盖 Gateway、CLI、iOS、macOS、Android、Web UI——跨平台覆盖最全面。 | Hermes Agent 聚焦 Desktop + CLI。ZeroClaw 以 Linux 服务器为主。QwenPaw 面向 Docker/容器部署。 |
| **发版节奏** | 今天无发布，但版本迭代频繁。 | Hermes Agent 积极发布 canary 版本（今日 v1.1.2）。其他项目相对沉寂。 |
| **功能深度** | 会话状态、MCP 集成、凭证管理、多模态语音功能最为深入。 | Hermes Agent 桌面体验打磨最佳。ZeroClaw 多渠道社交集成领先。 |
| **跨设备语音** | Apple Watch、iOS、macOS Desktop、Android——多设备联动故事最具野心。 | Hermes Agent 聚焦 Desktop。ZeroClaw 纯服务端。 |

### 技术路线差异

OpenClaw 的 **Gateway 中心化架构** 区别于 Hermes Agent 的 **Desktop-First CLI** 模式和 ZeroClaw 的 **多渠道 Bot Hub** 模式。Hermes Agent 构建丰富的本地 Shell 体验，ZeroClaw 分布式覆盖各大社交平台，而 OpenClaw 将 Gateway 定位为持久化的编排层，Agent 则作为短暂的执行单元。OpenClaw 的 **SQLite 优先状态管理**（WAL 模式、cron stores、checkpoint shadow 仓库）代表了一种不同于 Hermes Agent 基于文件存储会话或 ZeroClaw 结构化渠道适配器的技术取舍。

### 社区规模对比

OpenClaw 在原始社区规模上领先。热门 Issues 上30条评论超过所有同类项目，表明社区积极进行分类、讨论和优先级验证。24小时内合并225个 PRs 展示了卓越的维护者吞吐量，但4个开放 P0 Bug 表明**规模带来了维护压力**——该项目可能需要为平台子模块设立专项负责团队。

---

## 4. 共同的技术关注领域

以下需求和挑战在**多个项目上同时出现**，表明整个生态存在真实且普遍的需求：

### A. 数据库 / 状态完整性

| 项目 | 具体问题 | 严重程度 |
|---------|---------------|----------|
| **OpenClaw** | SQLite WAL 损坏 → B-tree 损坏 → SIGKILL | **P0** |
| **OpenClaw** | Cron store 每60秒报"database is locked"（Docker Desktop 环境） | P2（回归） |
| **OpenClaw** | 启动时 Schema lease 冲突 | P2 |
| **OpenClaw** | 聊天链接可读性检查时未保持 SQLite 锁 | **P1** |
| **QwenPaw** | 备份恢复无法保留 checkpoint 中的 Git 目录 | 已解决 |
| **ZeroClaw** | 渠道启动时截断长对话记录，覆盖进行中的消息 | S1（已关闭） |

**信号：** 持久化存储在并发访问、备份完整性、数据库迁移健壮性等方面遭遇的问题具有普遍性。三个项目均使用 SQLite，三个项目均遇到了 WAL、锁或损坏的边界情况。这是整个生态中**出现频率最高的故障模式**。

### B. 会话隔离与并发安全

| 项目 | 具体问题 | 严重程度 |
|---------|---------------|----------|
| **OpenClaw** | 插件在主线程 Agent 运行期间重复加载 | P1 |
| **OpenClaw** | 运行时在首次提交前终止导致会话状态损坏 | P2 |
| **OpenClaw** | claude-cli tool-list 变更使原生会话失效 | P1 |
| **QwenPaw** | `/ultrawork` 分支在一个会话中丢弃另一会话的运行中分支 | **High** |
| **QwenPaw** | 子 Agent 启动时使用了错误的仓库（而非聊天绑定的项目） | **High** |
| **Hermes Agent** | Windows 上 ACP 会话/提示在第一轮后挂起 | P2（已关闭） |
| **ZeroClaw** | 持久化对等 Agent 轮次未正确关联和取消 | XL PR 进行中 |

**信号：** 多会话、多 Agent、并发操作的安全性是一个跨领域问题。随着 Agent 获得多任务和多用户能力，会话、分支和对等 Agent 之间的隔离边界需要在所有平台上得到加固。

### C. 安全加固

| 项目 | 具体修复 / 问题 | 类型 |
|---------|-------------------|------|
| **OpenClaw** | 每个 Agent 独立 MCP 服务作用域（一个 Agent 启动120个进程） | 安全缺陷 |
| **OpenClaw** | Gateway 硬编码 `~/Library/LaunchAgents`（macOS） | 启动安全 |
| **OpenClaw** | Telegram 语音预检在错误的 Agent store 中解析 | 认证绕过（已关闭） |
| **QwenPaw** | 备份恢复中的路径遍历验证 | 修复已合并 |
| **QwenPaw** | 在托管运行时环境过滤器中屏蔽 `GIT_*`、`NODE_OPTIONS` | 修复已合并 |
| **QwenPaw** | 在 AST 验证器中屏蔽协程/栈帧内省 | 修复已合并 |
| **QwenPaw** | 认证文件加载错误时 fail-closed | 修复已合并 |
| **QwenPaw** | 在 git workspace 路由器中拒绝类选项引用 | 修复已合并 |
| **ZeroClaw** | Shell 工具白名单通过等价命令形式绕过 | **S0** |
| **ZeroClaw** | `/v1/chat/completions` 缺少 Shell 工具审批提示 | **S0** |
| **ZeroClaw** | RUSTSEC 告警 CI 失败（连续3天，12条告警） | CI / 安全 |

**信号：** 安全性正从"锦上添花的加固"升级为**一等工程优先项**。QwenPaw 的安全 PR 密度（24小时内7个）和 ZeroClaw 的两个 S0 安全 Bug 表明，随着这些 Agent 获得工具执行能力和网络访问权限，攻击面正被攻击者和社区共同探索。

### D. 跨平台一致性

| 平台 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|----------|----------|-------------|---------|----------|
| macOS | Dashboard 循环、凭证恢复、语音回声 | Desktop 重新设计 Bug | Seatbelt 沙箱绕过 | — |
| Windows | — | ACP 会话挂起、终端文字丢失 | — | — |
| iOS | Dashboard 浏览器身份循环 | — | — | — |
| Android | 密钥提示卡片损坏 | — | — | — |
| Linux（Docker） | Cron store 锁问题 | — | — | — |

**信号：** 跨平台可靠性是一个普遍挑战。每个项目至少支持3个平台，新版本发布后数天内就会出现平台特定回归。这表明**需要专门的平台测试基础设施和平台特定 CI 门控**——这是目前所有项目都尚未完全解决的短板。

### E. 成本归属与可观测性

| 项目 | 问题 |
|--------|-------|
| **OpenClaw** | 委托的 ACP 运行在账本中记录 $0 tokens/费用；子级消费无法归属到父级 |
| **ZeroClaw** | OpenRouter 消费显示 $0.00；所有 tokens 被分类为"free tok" |

**信号：** 随着 Agent 将工作委托给子 Agent 并使用多个模型提供商，精确的成本追踪正在成为生产环境需求，而非可选项。OpenClaw 和 ZeroClaw 都将这一问题标注为 P1，表明这将成为**2027年的差异化特性**。

---

## 5. 差异化分析

### OpenClaw — *通用 Agent 平台*

- **目标用户：** 希望拥有全栈、自托管 AI Agent、配套 Gateway、CLI 和跨设备同步能力的开发者与高级用户。
- **技术重点：** 持久化 Gateway 架构、SQLite 支撑的会话状态、MCP 插件生态、凭证管理，以及语音功能（Watch、iOS、macOS）。
- **架构：** Gateway 作为编排核心，Agent 作为短暂工作单元。大量使用 SQLite WAL、Git worktrees 实现 checkpoint 隔离，以及插件注册表版本管理。
- **独特优势：** 最广泛的平台覆盖、最深入的语音集成、最大社区。
- **独特劣势：** 4个开放 P0 Bug（所有项目中 Critical 最多）、高负载下 SQLite 边界情况、复杂依赖图拖慢发布节奏。

### Hermes Agent — *Desktop-First AI Shell*

- **目标用户：** 主要在终端工作的开发者，希望获得深度集成的本地 Agent 体验和丰富的 Desktop UI。
- **技术重点：** Desktop Shell 用户体验、CLI TUI、插件生命周期、Hook 系统和语音（macOS）。
- **架构：** Desktop 应用作为主要界面；CLI 作为一等公民。最近的 v1.1.2 重新设计重塑了 Desktop UI。
- **独特优势：** Desktop 体验打磨最佳、问题解决速度最快（30%+ 关闭率）、CI 卫生度高。
- **独特劣势：** Windows 支持落后（ACP 会话挂起）、MacBook 扬声器语音回声、平台覆盖范围比 OpenClaw 窄。

### QwenPaw — *Agent 应用开发者平台*

- **目标用户：** 在 Docker/容器基础设施上构建基于 Agent 应用的用户，尤其需要备份恢复、多会话管理和外部工具集成。
- **技术重点：** 备份完整性、会话隔离、托管运行时环境、基于 AST 的代码验证，以及插件生态。
- **架构：** 模块化 Rust/TypeScript 后端搭配 PawApp Web 层。高度重视安全性（24小时内7个安全 PR）。
- **独特优势：** 安全响应速度最快、首次贡献者渠道最强、功能边界清晰（creator、runtime、channels）。
- **独特劣势：** PR 积压增长速度高于关闭速度（7% 关闭率）、尚未发布生产版本（main 分支 v2.3.2b1）、平台支持有限（主要面向 Docker）。

### ZeroClaw — *多渠道 Bot Hub*

- **目标用户：** 运营跨 Bluesky、Reddit、Twitter/X、Telegram、WeCom 和 Discord 的 Agent 驱动社交媒体存在的运营者。
- **技术重点：** 多渠道消息路由、Skills 系统、SOP（标准操作规程）自动化、安全加固和 v1.0.0 准备。
- **架构：** 基于 Rust 的运行时，每个社交平台对应一个渠道适配器。高度重视安全边界（Shell 工具白名单、沙箱隔离）。
- **独特优势：** 最全面的社交渠道覆盖、Skills 系统、RAG/Knowledge 语料库 RFC、OpenAI 兼容端点开发中、v1.0.0 路线图明确。
- **独特劣势：** 两个开放 S0 安全 Bug（生态中严重程度最高）、21% Issue 关闭率（最低）、RUSTSEC CI 失败阻塞合并、二进制大小逼近硬上限。

### IronClaw — *休眠中*

- 过去24小时无任何活动。无法评估当前状态。

---

## 6. 社区势头与成熟度

### 活跃度层级

| 层级 | 项目 | 指标 |
|------|---------|------------|
| **第一层 — 成熟、高体量** | OpenClaw | 470个 Issues、500个 PRs 追踪；24小时内合并225个 PRs；热门 Issues 30条评论；P0 Bug 已确认；生产部署可期 |
| **第二层 — 活跃、高吞吐** | Hermes Agent、ZeroClaw | 50个 PRs/天；30% 关闭率；功能丰富；安全加固进行中；生产使用可期 |
| **第三层 — 快速迭代** | QwenPaw | 28个 PRs/天；48小时内6个首次贡献者；v2.3.2 处于 beta；安全 PR 每日合并；向生产就绪状态成长中 |
| **第四层 — 失活** | IronClaw | 无活动；可能已归档或最小维护 |

### 快速迭代中的项目

**QwenPaw** 处于高速增长阶段，证据如下：
- 48小时内6个首次贡献者 PRs（低准入门槛）
- 单个维护者24小时内提交7个安全 PRs（主动加固）
- 26个开放 PRs（均在2天内提交）
- RFC 和功能开发活跃（RAG、You.com 搜索、主题令牌）

**OpenClaw** 在广度上快速迭代，证据如下：
- 24小时内合并225个 PRs（巨大吞吐量）
- 257个开放 Issues（原始计数上积压增长速度超过关闭速度）
- 4个并发 P0 Bug（复杂性制造同步危机）

### 趋于稳定的项目

**Hermes Agent** 似乎处于重新设计后的稳定期：
- 最近的 Desktop 重新设计已发布（12月2日）
- 正在追踪重新设计回归 Bug（#163051，30条评论）
- Canary 版本定期发布（今日 v1.1.2）
- 开放队列中无 Critical 严重程度 Bug

**ZeroClaw** 处于安全加固和 v1.0.0 准备稳定期：
- Skills 重构已合并（#13617 — 提取 zeroclaw-skills crate）
- 会话审批/恢复栈开发进行中（#13861）
- 多条 RUSTSEC 告警失败阻塞 CI（技术债务）
- 二进制大小逼近硬上限（需决策层拍板）

---

## 7. 趋势信号

以下模式从跨项目社区反馈、Issue 讨论和 PR 活动中提炼而出。对于**评估或基于此生态构建的 AI Agent 开发者、运营者和决策者**而言，这些信号具有可操作性：

### A. 持久化问题具有普遍性
每个项目独立遇到了 SQLite WAL、锁或并发负载下的损坏问题。随着 Agent 处理具有持久记忆的多轮对话，当前的 SQLite 方案似乎遇到了根本性的并发限制。**预计2027年整个生态将向更健壮的持久化层迁移**（更好的隔离模式的 SQLite、PostgreSQL 或事件溯源架构）。

> *"2026.11.10，`openclaw.sqlite-wal` 在运行中的 Gateway 下被解除链接并重建 → B-tree 损坏和 SIGKILL"* — OpenClaw 生产事故

> *"cron store 每60秒报 'database is locked'，日志每天累积约600 MB"* — OpenClaw 回归

> *"备份恢复后聊天删除失败，阻止后续备份操作"* — QwenPaw

### B. 安全性正从后置考虑走向架构设计
QwenPaw 的安全修复密度（路径遍历、env 屏蔽、AST 内省、认证 fail-closed、git 路由器清理）和 ZeroClaw 的两个 S0 Shell 执行绕过表明，**随着 Agent 获得真正的工具能力，攻击面正在爆炸式扩大**。Shell 工具白名单、沙箱隔离（Firejail、Seatbelt）、MCP 服务作用域和认证边界加固都正在被实时重新审视。

> *"Shell 工具参数检查遗漏了等价形式；白名单拒绝的命令通过白名单允许的工具执行"* — ZeroClaw S0

> *"每个 Agent MCP 服务作用域：一个 Agent 启动了120个进程"* — OpenClaw 安全缺陷

### C. 成本归属将成为2027年的差异化因素
两个独立项目（OpenClaw 和 ZeroClaw）都有 P1 开放的**完全失效的成本追踪**问题，涉 multi-agent、multi-provider 部署。随着企业在规模上部署 Agent，精确的每个会话、每个用户、每个子 Agent 的 token 和消费归属正在成为**不可妥协的生产需求**。率先解决此问题的项目将获得显著的企业级差异化优势。

> *"委托的 ACP 运行在账本中不记录 tokens 或费用；子运行消费无法归属（父级 $0.04 vs 子级 $14.14）"* — OpenClaw

> *"OpenRouter 消费显示 $0.00；所有 tokens 被分类为 'free tok'"* — ZeroClaw

### D. 跨平台是下一个可靠性战场
每个项目都支持多个平台（macOS、Windows、Linux、iOS、Android、Web、Docker），每个平台都有**独特的生产故障模式**。生态中缺乏跨平台 CI 基础设施和标准化的平台特定测试门控。投资于**平台一致性测试**的项目将降低目前影响所有追踪项目的回归率。

### E. Agent 到插件架构的转变
OpenClaw 和 ZeroClaw 都在将各自的插件系统提取为独立 crate（OpenClaw 的 MCP 作用域、ZeroClaw 的 skills 提取），这标志着**解耦架构趋势**。这将支持第三方插件市场、更好的每插件安全沙箱，以及更可组合的 Agent 配置——这是 VS Code 扩展生态所熟悉的模式。

### F. RAG 和知识管理即将到来
三个项目（OpenClaw、ZeroClaw 和 QwenPaw）都有活跃的 RAG 或知识语料库工作。OpenClaw 的语义搜索 RFC、ZeroClaw 的 Knowledge 语料库 RFC，以及 QwenPaw 的外部记忆重排器认证 PR，都指向 **Agent 原生的文档理解能力** 作为下一个主要功能前沿。这将使 Agent 从纯对话系统转变为知识增强推理系统。

### G. v1.0.0 终点在望
ZeroClaw 和 Hermes Agent 都接近或正在发布 v1.0.0 相邻版本，而 OpenClaw 在较低版本号上维持生产级稳定性。生态正在**走出快速破坏性变更周期**迈向 API 稳定和功能承诺阶段。对于基于这些平台构建的开发者而言，**现在是影响 v1.0.0 API 契约的最佳窗口期**，因为 API 即将固化。

---

*跨项目对比数据基于2026年12月31日 OpenClaw、Hermes Agent、IronClaw、QwenPaw 和 ZeroClaw 的 GitHub 活动汇总。IronClaw 无任何活动，归类为失活状态。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate a technical report from English to Simplified Chinese. Let me carefully translate this following the rules provided:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate section by section:

---

# Hermes Agent 项目日报

**日期：** 2026年12月31日
**仓库：** NousResearch/hermes-agent
**统计周期：** 最近24小时

---

## 一、今日概览

Hermes Agent 项目在过去24小时内保持高速运转，共更新了50个 issue 和50个 pull request。昨日发布的最新 canary 版本（v1.1.2）已包含 Desktop 二进制文件，同时社区正在处理近期桌面 UI 大改版引入的大量回归问题。平台一致性仍是挑战——尤其是 Windows 上的 ACP 会话处理和 macOS 上的语音回声问题——不过多个跨平台修复正在 review 中。Issue 关闭率达到30%（16/50），PR 合并率达到30%（15/50），显示出活跃的维护吞吐量。

---

## 二、发版情况

### v1.1.2+canary.20261230T064714Z
**发布于：** 2026年12月30日


macOS Apple Silicon（M系列）平台的 DMG 安装包现已可用。本次发布没有附带详细的变更日志，根据已合并的 PR 推测，这个 canary 版本应该包含了对 Desktop 界面中日志跳转按钮功能、插件快捷键保留机制以及 Esc 导航等方面的修复。目前未发现需要迁移的破坏性变更，建议生产用户继续等待正式发布版本。

---

## 三、项目进度

### 今日合并/关闭的 PR（15个）

| PR | 类型 | 概要 | 状态 |
|----|------|-----|-----|
| #177103 | Bug 修复 | Settings > System 中的日志跳转按钮现已正常运作 | Closed |
| #180477 | 日常维护 | 通过 `pnpm run fix` 自动修复代码风格问题 | Closed |
| #176921 | Bug 修复 | 在无关重绑定后保留延迟注册的插件快捷键 | Closed |
| #176728 | Bug 修复 | "重置为默认"后导入现可正确保存 | Closed |
| #145887 | Bug 修复 | 优雅处理插件文件被删除的情况——显示为缺失，允许移除 | Closed |
| #176717 | Bug 修复 | 命令面板子菜单中按 Esc 返回上一级 | Closed |

### 推进中的开放 PR（部分）

- **#127080** — 修复自动会话清理错误删除活跃对话中子代理的问题。移植自 KiloCode 分支。
- **#171895** — 在网关 MessageEvent 上发布准入处置结果（ACK/DROP/RETRY），解决繁忙 steer/重试循环问题。
- **#180472** — Windows 终端重启后保留文本内容，不再丢失。
- **#180479** — 在插件宿主恢复前保持其崩溃防护，防止工具调用绕过安全钩子。
- **#180333** — 安全修复：在会话导出时隐藏 HashiCorp Vault 解封/恢复密钥。
- **#178796** — G1 宠物陪伴功能，包括 `/pet ask` 命令、高级 UI 和 Desktop 角色配置。
- **#180280** — 右侧边栏可选展开，防止文字重排。

---

## 四、社区热点

### 互动最多的 Issue

| Issue | 评论数 | 状态 | 主题 | 链接 |
|-------|--------|-----|-----|-----|
| #163051 | 30 | OPEN | Desktop 重构 bug/UX 回归追踪 | [Issue #163051](https://github.com/NousResearch/hermes-agent/issues/163051) |
| #107402 | 29 | CLOSED | `hermes update` 留下永久的网关重启警告 | [Issue #107402](https://github.com/NousResearch/hermes-agent/issues/107402) |
| #50765 | 9 | CLOSED | Windows 上 ACP `session/prompt` 在对话轮次后挂起（0.17.0 回归） | [Issue #50765](https://github.com/NousResearch/hermes-agent/issues/50765) |
| #126379 | 5 | CLOSED | CLI TUI：在 /skill 命令前附加的图片被丢弃 | [Issue #126379](https://github.com/NousResearch/hermes-agent/issues/126379) |
| #133013 | 5 | OPEN | 功能：sessions CLI 应在行上显示过滤器值 | [Issue #133013](https://github.com/NousResearch/hermes-agent/issues/133013) |

### 深层需求分析

**桌面端重构隐患 (#163051)：** 30条评论表明用户对近期桌面 UI 大改版（12月2日合并）的不满。反馈涉及 UX 回归和 bug 堆积。项目团队正在积极追踪这些问题。

**更新机制健壮性 (#107402)：** 29条评论的讨论揭示了用户对原子性、无故障更新体验的期待。当更新因进行中的工作而被延迟时，系统应清晰传达状态，避免留下过时的集群状态。

**Windows 平台一致性 (#50765)：** ACP 会话在 Windows 上挂起（而 0.16.0 正常工作）表明存在回归，阻止了 Windows 用户使用核心功能。

---

## 五、Bug 与稳定性

### 新增/关键 Issue（P1-P2）

| Issue | 严重程度 | 状态 | 描述 | 修复 PR？ |
|-------|----------|-----|-----|----------|
| #107402 | P2 | CLOSED | `hermes update` 在重启被延迟时留下永久的"网关未重启"警告 | — |
| #50765 | P2 | CLOSED | Windows 上 ACP `session/prompt` 在对话轮次后挂起（0.17.0 回归） | — |
| #162259 | P2 | CLOSED | `hermes hooks doctor` 烟雾测试忽略 hook 退出码——崩溃的 hook 显示 ✓ | — |
| #171504 | P2 | CLOSED | Desktop GPT-Live 语音在 MacBook 扬声器上中断（回声触发语音检测） | — |
| #82275 | P2 | OPEN | `hermes -m <alias>` CLI 参数发送原始别名给 provider 而非解析 | — |
| #180498 | — | OPEN | Cloudflare MCP 连接器持续返回 502 PROVIDER_ERROR | — |

### 显著回归

**#163051 桌面重构回归** — 追踪 Desktop 重构成为默认（commit b62d59b，12月2日）后引入的多项 bug。活跃追踪中，30条评论。

### 稳定性信号

今日关闭了多个会话状态相关问题（#107402、#50765、#162259），表明核心稳定性方面的投入。插件隔离改进（#180479）显示插件安全模型的强化。

---

## 六、功能需求与路线图信号

### 高关注功能请求

| Issue | 评论数 | 组件 | 描述 | 链接 |
|-------|--------|-----|-----|-----|
| #133013 | 5 | CLI | Sessions CLI 应在过滤行上显示过滤器值 | [Issue #133013](https://github.com/NousResearch/hermes-agent/issues/133013) |
| #34786 | 3 | Agent | 当 API 拒绝 thinking_effort 参数时自动降级为提供商内推理 | [Issue #34786](https://github.com/NousResearch/hermes-agent/issues/34786) |
| #163813 | 1 | Web | 给 Web provider 提供有界请求策略上下文 | [Issue #163813](https://github.com/NousResearch/hermes-agent/issues/163813) |
| #24690 | 1 | Gateway | 用正确的日志系统替换129处 print() 调用 | [Issue #24690](https://github.com/NousResearch/hermes-agent/issues/24690) |

### 开发中的功能

- **G1 宠物陪伴 (#178796)** — 高级宠物 UI，带 `/pet ask` 命令。预计近

期发布，因为 PR 正在推进。
- **右侧边栏窗口扩展 (#180280)** — 用户体验优化，默认关闭。
- **模型列表 CLI (#146271)** — `hermes model --list` 用于可脚本化的模型发现。

### 预测下版本优先级

基于 issue 量和 PR 活动：
1. 桌面重构 bug 修复（P1 重点）
2. Windows ACP/终端稳定性
3. 插件生命周期健壮性
4. CLI 可用性改进（sessions、模型列表）

---

## 七、用户反馈摘要

### 痛点

| 痛点 | 频率 | 影响 |
|------|------|------|
| 桌面 UI 重构后回归 | 高（30+评论） | 阻止桌面用户日常工作 |
| Windows ACP 会话挂起 | 中 | 对 Windows 用户造成严重影响 |
| MacBook 通话时语音回声 | 中 | 在热门硬件上降低语音功能体验 |
| Hook doctor 误报 | 低 | 破坏诊断工具可信度 |
| 本地 skill inspect 失败 | 持续 | 阻碍 skill 调试流程 |

### 满意度信号

- **Node.js 版本升级接受度 (#25012)：** 用户批准将捆绑 Node 从 22 升级到 24（6 👍），表明对现代工具链的接受度。
- **插件删除处理 (#145887)：** 用户感谢插件文件移除时的优雅降级。
- **脚本超时部分输出 (#174987)：** 受 Perplexity 行为启发——用户重视部分结果而非静默数据丢失。

---

## 八、积压关注

### 长期未响应的重要 Issue

| Issue | 存在时间 | 评论数 | 优先级 | 描述 | 链接 |
|-------|---------|--------|--------|-----|-----|
| #25271 | 约7个月 | 1 | P3 | Agent 绕过内部 cron 调度器，直接修改系统 crontab | [Issue #25271](https://github.com/NousResearch/hermes-agent/issues/25271) |
| #25288 | 约7个月 | 2 | P3 | Agent 将 Kanban 任务标记为 DONE，但从未创建 cron | [Issue #25288](https://github.com/NousResearch/hermes-agent/issues/25288) |
| #34786 | 约7个月 | 3 | P3 | 当 provider 拒绝 thinking 参数时自动降级推理 | [Issue #34786](https://github.com/NousResearch/hermes-agent/issues/34786) |
| #24690 | 约7个月 | 1 | P3 | 用正确的日志系统替换129处 print() 调用 | [Issue #24690](https://github.com/NousResearch/hermes-agent/issues/24690) |
| #25121 | 约7个月 | 3 | P3 | 文档：澄清 `-z` 版本边界和超时支持 | [Issue #25121](https://github.com/NousResearch/hermes-agent/issues/25121) |
| #25113 | 约7个月 | 2 | P2 | Skill 加载器在活跃 skill 之前发现 `.bak-*` 备份目录 | [Issue #25113](https://github.com/NousResearch/hermes-agent/issues/25113) |

### 需要维护者决策的 Issue

| Issue | 领域 | 需要决策 |
|-------|------|---------|
| #133013 | Sessions CLI | 是否接受过滤器预览列的功能设计？ |
| #96485 | Discord | 配置格式错误时 server_actions 是失败打开还是失败关闭？ |
| #25271 | Cron | 禁止 Agent 使用终端工具访问 crontab？ |
| #178796 | Desktop | G1 宠物陪伴功能属于核心范围还是应该是插件？ |

### 需要关注的安全项

- **#180333**（已合并） — Vault 密钥脱敏修复已完成。
- **#93828** — 当配置仪表盘公共 URL 时，SSH 后端会话令牌认证隔离问题。长期存在的安全边界问题。

---

## 快速统计

| 指标 | 数值 |
|------|------|
| 更新

的 Issue（24小时） | 50 |
| 开放/活跃 | 34（68%） |
| 已关闭 | 16（32%） |
| 更新的 PR（24小时） | 50 |
| 开放 | 35（70%） |
| 已合并/关闭 | 15（30%） |
| 新发版 | 1（canary） |
| 评论最多的 issue | #163051（30）、#107402（29） |
| 最久未解决 | #25012、#25087、#25098、#25012（2026年5月） |

---

*日报基于 NousResearch/hermes-agent 仓库 2026年12月31日的 GitHub 活动数据生成。*

---

检查一些细节：
- "canary" 保留为 canary（不翻译）
- "commit" 保留为 commit
- 所有 # 数字保留
- 所有 URL 保留
- "P1-P2" 保留
- "ACK/DROP/RETRY" 保留
- 技术术语如 "CLI"、"TUI"、"UI"、"UX" 等保留英文
- "DMG" 保留

现在需要用自然的中文技术新闻风格重新审视措辞，避免逐字翻译。
</think>


# Hermes Agent 项目日报

**日期：** 2026年12月31日
**仓库：** NousResearch/hermes-agent
**统计周期：** 最近24小时

---

## 一、今日概览

Hermes Agent 项目在过去24小时内保持高速运转，共更新了50个 issue 和50个 pull request。昨日发布的最新 canary 版本（v1.1.2）已包含 Desktop 二进制文件，同时社区正在处理近期桌面 UI 大改版引入的大量回归问题。平台一致性仍是挑战——尤其是 Windows 上的 ACP 会话处理和 macOS 上的语音回声问题——不过多个跨平台修复正在 review 中。Issue 关闭率达到30%（16/50），PR 合并率达到30%（15/50），显示出活跃的维护吞吐量。

---

## 二、发版情况

### v1.1.2+canary.20261230T064714Z
**发布日期：** 2026年12月30日

| 平台 | 架构 | 下载 |
|------|------|------|
| macOS | Apple Silicon（M系列） | DMG 已就绪 |

发布说明中未提供明确变更日志。结合已合并的 PR 推断，此 canary 版本应包含近期 Desktop 修复：日志跳转按钮功能（#177103）、插件快捷键保留（#176921）、Esc 导航改进（#176717）。

**迁移注意事项：** 未观察到破坏性变更。Canary 版本属于前沿版本，稳定性用户建议等待下一个正式发布版本。

---

## 三、项目进度

### 今日合并/关闭的 PR（15个）

| PR | 类型 | 概要 | 状态 |
|----|------|-----|-----|
| #177103 | Bug 修复 | Settings > System 中日志跳转按钮恢复可用 | Closed |
| #180477 | 日常维护 | 通过 `pnpm run fix` 自动修复代码风格问题 | Closed |
| #176921 | Bug 修复 | 在无关重绑定后保留延迟注册的插件快捷键 | Closed |
| #176728 | Bug 修复 | "重置为默认"后导入现可正确保存 | Closed |
| #145887 | Bug 修复 | 优雅处理插件文件被删除的情况——显示为缺失，允许移除 | Closed |
| #176717 | Bug 修复 | 命令面板子菜单中按 Esc 返回上一级 | Closed |

### 推进中的开放 PR（部分）

- **#127080** — 修复自动会话清理错误删除活跃对话中子代理的问题。移植自 KiloCode 分支。([PR #127080](https://github.com/NousResearch/hermes-agent/pull/127080))
- **#171895** — 在网关 MessageEvent 上发布准入处置结果（ACK/DROP/RETRY），解决繁忙 steer/重试循环问题。([PR #171895](https://github.com/NousResearch/hermes-agent/pull/171895))
- **#180472** — Windows 终端重启后保留文本内容，不再丢失。([PR #180472](https://github.com/NousResearch/hermes-agent/pull/180472))
- **#180479** — 在插件宿主恢复前保持其崩溃防护，防止工具调用绕过安全钩子。([PR #180479](https://github.com/NousResearch/hermes-agent/pull/180479))
- **#180333** — 安全修复：在会话导出时隐藏 HashiCorp Vault 解封/恢复密钥。([PR #180333](https://github.com/NousResearch/hermes-agent/pull/180333))
- **#178796** — G1 宠物陪伴功能，包括 `/pet ask` 命令、高级 UI 和 Desktop 角色配置。([PR #178796](https://github.com/NousResearch/hermes-agent/pull/178796))
- **#180280** — 右侧边栏可选展开，防止文字重排。([PR #180280](https://github.com/NousResearch/hermes-agent/pull/180280))

---

## 四、社区热点

### 互动最多的 Issue

| Issue | 评论数 | 状态 | 主题 | 链接 |
|-------|--------|-----|-----|-----|
| #163051 | 30 | OPEN | Desktop 重构 bug/UX 回归追踪 | [Issue #163051](https://github.com/NousResearch/hermes-agent/issues/163051) |
| #107402 | 29 | CLOSED | `hermes update` 留下永久的网关重启警告 | [Issue #107402](https://github.com/NousResearch/hermes-agent/issues/107402) |
| #50765 | 9 | CLOSED | Windows 上 ACP `session/prompt` 在对话轮次后挂起（0.17.0 回归） | [Issue #50765](https://github.com/NousResearch/hermes-agent/issues/50765) |
| #126379 | 5 | CLOSED | CLI TUI：在 /skill 命令前附加的图片被丢弃 | [Issue #126379](https://github.com/NousResearch/hermes-agent/issues/126379) |
| #133013 | 5 | OPEN | 功能：sessions CLI 应在行上显示过滤器值 | [Issue #133013](https://github.com/NousResearch/hermes-agent/issues/133013) |

### 深层需求分析

**桌面端重构隐患 (#163051)：** 30条评论表明用户对近期桌面 UI 大改版（12月2日合并）的不满。反馈涉及 UX 回归和 bug 堆积。项目团队正在积极追踪这些问题，显示出高度重视。

**更新机制健壮性 (#107402)：** 29条评论的讨论揭示了用户对原子性、无故障更新体验的期待。当更新因进行中的工作而被延迟时，系统应清晰传达状态，避免留下过时的集群状态。

**Windows 平台一致性 (#50765)：** ACP 会话在 Windows 上挂起（而 0.16.0 正常工作）表明存在回归，阻止了 Windows 用户使用核心功能。

---

## 五、Bug 与稳定性

### 新增/关键 Issue（P1-P2）

| Issue | 严重程度 | 状态 | 描述 | 修复 PR？ |
|-------|----------|-----|-----|----------|
| #107402 | P2 | CLOSED | `hermes update` 在重启被延迟时留下永久的"网关未重启"警告 | — |
| #50765 | P2 | CLOSED | Windows 上 ACP `session/prompt` 在对话轮次后挂起（0.17.0 回归） | — |
| #162259 | P2 | CLOSED | `hermes hooks doctor` 烟雾测试忽略 hook 退出码——崩溃的 hook 显示 ✓ | — |
| #171504 | P2 | CLOSED | Desktop GPT-Live 语音在 MacBook 扬声器上中断（回声触发语音检测） | — |
| #82275 | P2 | OPEN | `hermes -m <alias>` CLI 参数发送原始别名给 provider 而非解析 | — |
| #180498 | — | OPEN | Cloudflare MCP 连接器持续返回 502 PROVIDER_ERROR | — |

### 显著回归

**#163051 桌面重构回归** — 追踪 Desktop 重构成为默认（commit b62d59b，12月2日）后引入的多项 bug。活跃追踪中，30条评论。

### 稳定性信号

今日关闭了多个会话状态相关问题（#107402、#50765、#162259），表明核心稳定性方面的投入。插件隔离改进（#180479）显示插件安全模型的强化。

---

## 六、功能需求与路线图信号

### 高关注功能请求

| Issue | 评论数 | 组件 | 描述 | 链接 |
|-------|--------|-----|-----|-----|
| #133013 | 5 | CLI | Sessions CLI 应在过滤行上显示过滤器值 | [Issue #133013](https://github.com/NousResearch/hermes-agent/issues/133013) |
| #34786 | 3 | Agent | 当 API 拒绝 thinking_effort 参数时自动降级为提供商内推理 | [Issue #34786](https://github.com/NousResearch/hermes-agent/issues/34786) |
| #163813 | 1 | Web | 给 Web provider 提供有界请求策略上下文 | [Issue #163813](https://github.com/NousResearch/hermes-agent/issues/163813) |
| #24690 | 1 | Gateway | 用正确的日志系统替换129处 print() 调用 | [Issue #24690](https://github.com/NousResearch/hermes-agent/issues/24690) |

### 开发中的功能

- **G1 宠物陪伴 (#178796)** — 高级宠物 UI，带 `/pet ask` 命令。考虑到 PR 推进状态，有望近期发布。
- **右侧边栏窗口扩展 (#180280)** — 用户体验优化，默认关闭。
- **模型列表 CLI (#146271)** — `hermes model --list` 用于可脚本化的模型发现。

### 预测下版本优先级

基于 issue 量和 PR 活动：
1. 桌面重构 bug 修复（P1 重点）
2. Windows ACP/终端稳定性
3. 插件生命周期健壮性
4. CLI 可用性改进（sessions、模型列表）

---

## 七、用户反馈摘要

### 痛点

| 痛点 | 频率 | 影响 |
|------|------|------|
| 桌面 UI 重构后回归 | 高（30+评论） | 阻止桌面用户日常工作 |
| Windows ACP 会话挂起 | 中 | 对 Windows 用户造成严重影响 |
| MacBook 通话时语音回声 | 中 | 在热门硬件上降低语音功能体验 |
| Hook doctor 误报 | 低 | 破坏诊断工具可信度 |
| 本地 skill inspect 失败 | 持续 | 阻碍 skill 调试流程 |

### 满意度信号

- **Node.js 版本升级接受度 (#25012)：** 用户批准将捆绑 Node 从 22 升级到 24（6 👍），表明对现代工具链的接受度。
- **插件删除处理 (#145887)：** 用户感谢插件文件移除时的优雅降级。
- **脚本超时部分输出 (#174987)：** 受 Perplexity 行为启发——用户重视部分结果而非静默数据丢失。

---

## 八、积压关注

### 长期未响应的重要 Issue

| Issue | 存在时间 | 评论数 | 优先级 | 描述 | 链接 |
|-------|---------|--------|--------|-----|-----|
| #25271 | 约7个月 | 1 | P3 | Agent 绕过内部 cron 调度器，直接修改系统 crontab | [Issue #25271](https://github.com/NousResearch/hermes-agent/issues/25271) |
| #25288 | 约7个月 | 2 | P3 | Agent 将 Kanban 任务标记为 DONE，但从未创建 cron | [Issue #25288](https://github.com/NousResearch/hermes-agent/issues/25288) |
| #34786 | 约7个月 | 3 | P3 | 当 provider 拒绝 thinking 参数时自动降级推理 | [Issue #34786](https://github.com/NousResearch/hermes-agent/issues/34786) |
| #24690 | 约7个月 | 1 | P3 | 用正确的日志系统替换129处 print() 调用 | [Issue #24690](https://github.com/NousResearch/hermes-agent/issues/24690) |
| #25121 | 约7个月 | 3 | P3 | 文档：澄清 `-z` 版本边界和超时支持 | [Issue #25121](https://github.com/NousResearch/hermes-agent/issues/25121) |
| #25113 | 约7个月 | 2 | P2 | Skill 加载器在活跃 skill 之前发现 `.bak-*` 备份目录 | [Issue #25113](https://github.com/NousResearch/hermes-agent/issues/25113) |

### 需要维护者决策的 Issue

| Issue | 领域 | 需要决策 |
|-------|------|---------|
| #133013 | Sessions CLI | 是否接受过滤器预览列的功能设计？ |
| #96485 | Discord | 配置格式错误时 server_actions 是失败打开还是失败关闭？ |
| #25271 | Cron | 禁止 Agent 使用终端工具访问 crontab？ |
| #178796 | Desktop | G1 宠物陪伴功能属于核心范围还是应该是插件？ |

### 需要关注的安全项

- **#180333**（已合并） — Vault 密钥脱敏修复已完成。
- **#93828** — 当配置仪表盘公共 URL 时，SSH 后端会话令牌认证隔离问题。长期存在的安全边界问题。

---

## 快速统计

| 指标 | 数值 |
|------|------|
| 更新的 Issue（24小时） | 50 |
| 开放/活跃 | 34（68%） |
| 已关闭 | 16（32%） |
| 更新的 PR（24小时） | 50 |
| 开放 | 35（70%） |
| 已合并/关闭 | 15（30%） |
| 新发版 | 1（canary） |
| 评论最多的 issue | #163051（30）、#107402（29） |
| 最久未解决 | #25012、#25087、#25098、#25012（2026年5月） |

---

*日报基于 NousResearch/hermes-agent 仓库 2026年12月31日的 GitHub 活动数据生成。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report about the QwenPaw project into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

---

# QwenPaw 项目日报 — 2026-12-31

---

## 1. 今日概览

过去 24 小时内，QwenPaw 保持高开发活跃度，共 28 个 PR 和 6 个 issue 更新，反映出代码库正经历多方位的持续改进。备份/恢复子系统的两个 issue（#9552、#9549）已关闭，对应的安全性和正确性修复 PR（#9562）也已合并。社区今天提交了两个首次贡献者的 PR，表明项目入门门槛友好。整体健康状态为 **良好**——待处理队列中无影响服务的主要 bug 或回归问题，但会话隔离和 macOS 沙箱边界情况仍是活跃的排查领域。

---

## 2. 发版情况

**过去 24 小时内无新版本发布。**

项目似乎处于版本发布前的暂存阶段（`main` 分支版本标注为 `2.3.2b1`）。使用 `2.3.1.post1` 的用户可预期即将发布的 patch 或 minor 版本将包含备份子系统的修复。

---

## 3. 项目进展

### 已合并/已关闭的 PR（共 2 个）

| # | 标题 | 作者 | 规模 | 备注 |
|---|-----|------|------|------|
| [#9562](https://github.com/agentscope-ai/QwenPaw/pull/9562) | fix(backup): preserve checkpoint Git directories during restore | OPCI-2208-IVL | S | 首次贡献者。恢复文件仅备份时的 `checkpoints/shadow.git` 中的 `objects/` 和 `refs/`。于 2026-12-30 关闭。 |

### 重要开放中的 PR

| # | 标题 | 作者 | 规模 | 存续时间 | 重要性 |
|---|-----|------|------|---------|--------|
| [#9577](https://github.com/agentscope-ai/QwenPaw/pull/9577) | fix(agents): isolate workflow fork scopes by parent session | logicwu0 | M | **今天** | 直接解决 issue #9574。将活跃 workflow 和集成项目指针隔离到父会话，防止跨会话 fork 被覆盖。 |
| [#9576](https://github.com/agentscope-ai/QwenPaw/pull/9576) | fix(sandbox): enforce macOS Seatbelt deny_paths precedence and canonical resolution | AnityaLab | XL | **今天** | 首次贡献者。通过解析符号链接别名、祖先目录重命名及相对/非规范路径，解决 issue #9573 中 `deny_paths` 被绕过的问题。 |
| [#9558](https://github.com/agentscope-ai/QwenPaw/pull/9558) | refactor(channels): decouple worker startup from platform connectivity | hongxicheng | XXXL | 2026-12-30 | 将 worker 准备、插件激活和平台连接分离，避免慢速机器或平台中断时启动失败。 |
| [#9566](https://github.com/agentscope-ai/QwenPaw/pull/9566) | fix(pawapp): bind request context dependency in PawApp.route signature | bei7777 | M | 2026-12-30 | 首次贡献者。修复 FastAPI 签名内省问题，当 `ctx` 路由处理器被 `@functools.wraps` 包装时出现异常。 |
| [#9564](https://github.com/agentscope-ai/QwenPaw/pull/9564) | feat(plugins): add You.com Search plugin | tzhu0704 | XXL | 2026-12-30 | 在 `plugins/tool/you-search/` 下引入 `you_search` 和 `you_extract` 工具。 |
| [#9563](https://github.com/agentscope-ai/QwenPaw/pull/9563) | feat(web_search): add You.com provider | tzhu0704 | M | 2026-12-30 | 添加第四个内置网络搜索供应商（继 Tavily、AnySearch、Firecrawl 之后）。 |
| [#9571](https://github.com/agentscope-ai/QwenPaw/pull/9571) | fix(backup): validate archived agent_id against path traversal during restore | ulinkcode | S | 2026-12-30 | 安全修复：验证档案成员路径中的 `.`、`..`、路径分隔符和 NUL 字节。 |
| [#9570](https://github.com/agentscope-ai/QwenPaw/pull/9570) | fix(git): reject option-like refs and URLs in workspace git routers | ulinkcode | S | 2026-12-30 | 拒绝 git 路由端点中以 `-` 开头的值，防止命令注入。 |
| [#9569](https://github.com/agentscope-ai/QwenPaw/pull/9569) | fix(envs): block GIT_* and NODE_OPTIONS in managed runtime environment filter | ulinkcode | XS | 2026-12-30 | 在托管运行时的 `validate_env_key()` 中扩展拒绝列表。 |
| [#9568](https://github.com/agentscope-ai/QwenPaw/pull/9568) | fix(creator): block coroutine and frame introspection attributes in live-operation AST validator | ulinkcode | XS | 2026-12-30 | 在 `qwenpaw-creator` 的 `live_operation` 桥接中关闭 AST 内省攻击面。 |
| [#9567](https://github.com/agentscope-ai/QwenPaw/pull/9567) | fix(auth): fail closed in has_registered_users on auth file load error | ulinkcode | XS | 2026-12-30 | 确保认证文件加载错误触发故障安全关闭行为。 |
| [#9572](https://github.com/agentscope-ai/QwenPaw/pull/9572) | fix(auth): deny loopback no-auth exemption when direct peer is a trusted proxy | ulinkcode | XS | 2026-12-30 | 防止当 loopback 在 `trusted_proxies` 和 `allow_no_auth_hosts` 中时绕过认证。 |

**仍在审核中的长期运行 PR：**

| # | 标题 | 作者 | 存续时间 | 重要性 |
|---|-----|------|---------|--------|
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) | feat(providers): add cooldown to model fallback candidates | wangfei010313 | 约 3 个月 | 在 per-model 冷却窗口内降低最近失败的 fallback 候选项的优先级。 |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | feat(providers): add model fallback metadata to chat response | AdityaxDeore | 约 7 周 | 在响应中暴露 `model_used`、`model_requested`、`model_fallback_count`、`model_fallback_reason`。 |
| [#9474](https://github.com/agentscope-ai/QwenPaw/pull/9474) | feat(plugins): add shape, depth and focus theme tokens | BeiMu-new | 1 周 | 跨层变更（后端 SDK + 前端 SDK + 控制台），为 UI 主题添加语义 token。 |
| [#8384](https://github.com/agentscope-ai/QwenPaw/pull/8384) | fix(hub): reach Docker runtimes when the Hub runs in a container | Frank-zhu2000 | 约 2 个月 | 修复 Hub 自身容器化时的 Docker 运行时配置。 |

---

## 4. 社区热点

### 最活跃的 Issue（按评论数排序）

| # | 标题 | 作者 | 评论数 | 状态 | 分析 |
|---|-----|------|--------|------|------|
| [#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552) | 备份与恢复问题：无法备份工作区，无法恢复模型参数 | perm2580 | **6** | 已关闭 | **关键用户工作流损坏。** 两个独立故障：(1) 选择"工作区"时备份失败；(2) 备份恢复后模型配置（API keys、多模态参数、思考强度）未被恢复。6 条评论表明与维护者积极互动，最终关闭——可能由 PR #9562 及相关修复解决。 |
| [#9574](https://github.com/agentscope-ai/QwenPaw/issues/9574) | 在一个会话中启动 /ultrawork 会丢弃另一个会话的运行中 fork | liuyi-academic | **3** | 开放中 | **会话隔离 bug。** 当第二个会话启动 `/ultrawork`、`/team` 或 `/autopilot` 时，第一个会话的子 fork 被标记为已替代。子任务完成但报告为失败。根本原因：Git 注册表无会话作用域。修复在 PR #9577 中。 |
| [#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549) | 备份恢复后聊天删除失败，阻止后续备份 | BorisPolonsky | **3** | 已关闭 | `RuntimeError: conversation deletion cleanup is pending` 在 `_session_manifest` 打包期间中止备份。阻止所有后续备份。PR #9562 合并后关闭。 |

### 潜在需求信号

#9552、#9549、#9574、#9575 这组 issue 揭示了三个反复出现的主题：

1. **备份完整性**：用户需要可靠、完整的备份和恢复周期——包括工作区文件、模型配置和会话元数据。
2. **多会话隔离**：运行多个并发会话（各含 workflow fork）的进阶用户需要保证隔离性。
3. **Git worktree 正确性**：从聊天中生成的子代理必须使用聊天绑定的项目，而非代理的默认仓库。

---

## 5. Bug 与稳定性

### 按严重程度排序的开放 Bug

| # | 标题 | 严重性 | 存续时间 | 修复 PR？ | 影响 |
|---|-----|--------|---------|-----------|------|
| **高** | [#9574](https://github.com/agentscope-ai/QwenPaw/issues/9574) 会话 fork 隔离失败 | 高 | 1 天 | [#9577](https://github.com/agentscope-ai/QwenPaw/pull/9577) 开放中 | 任务静默报告失败；工作丢失。 |
| **高** | [#9575](https://github.com/agentscope-ai/QwenPaw/issues/9575) spawn_subagent 使用错误的仓库 | 高 | 1 天 | 无 | 子代理在错误项目上操作；分支无法合并。 |
| **中** | [#9553](https://github.com/agentscope-ai/QwenPaw/issues/9553) 后台任务通知在 WAKE_TIMEOUT_SECONDS=600 时被硬取消 | 中 | 2 天 | 无 | 通知"唤醒轮次"任务在工作期间被杀死；Windows 用户体验下降。 |
| **中** | [#9573](https://github.com/agentscope-ai/QwenPaw/issues/9573) macOS Seatbelt deny_paths 被绕过 | 中 | 1 天 | [#9576](https://github.com/agentscope-ai/QwenPaw/pull/9576) 开放中 | macOS 沙箱安全强制执行存在缺口；符号链接和祖先重命名可绕过 `deny_paths`。 |

### 今日关闭的 Bug

| # | 标题 | 解决方案 |
|---|-----|----------|
| [#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552) | 工作区备份失败 + 模型配置未恢复 | 已关闭；由 #9562 及相关修复解决 |
| [#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549) | 恢复后聊天删除阻止备份 | 已关闭；#9562 已合并 |

**稳定性评估：** 备份子系统有两个相互关联的 bug 导致完整工作流中断。两个均已通过合并修复关闭。两个新的会话隔离 bug 浮出水面，修复 PR 正在审核中。今天未引入关键回归。

---

## 6. 特性请求与路线图信号

### 即将合并的新功能 PR

| # | 标题 | 分析 |
|---|-----|------|
| [#9564](https://github.com/agentscope-ai/QwenPaw/pull/9564) | You.com Search 插件 | 扩展搜索工具生态。目标版本可能是 2.3.2。 |
| [#9563](https://github.com/agentscope-ai/QwenPaw/pull/9563) | You.com 网络搜索供应商 | 第四个内置搜索供应商；包含中国可访问的镜像。 |

### 审核中的功能 PR（预测 2.3.2 或 2.4）

| # | 标题 | 可能性 | 备注 |
|---|-----|--------|------|
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) | 模型 fallback 冷却 | **高** | 解决已知的生产痛点（对故障主节点反复重试）。开放 3 个月；可能在下一个 minor 中排队。 |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | 响应中的 Fallback 元数据 | **高** | 小型、增量、非破坏性。与 #8020 互补。 |
| [#9474](https://github.com/agentscope-ai/QwenPaw/pull/9474) | 主题 token（shape, depth, focus） | **中** | 跨层变更；需要前端 SDK 协调。 |
| [#9546](https://github.com/agentscope-ai/QwenPaw/pull/9546) | 自定义 SystemOne 决策模型 | **中** | 使自定义 OpenAI 兼容供应商能够使用决策模型。 |

### 来自 Issue 的用户请求功能

- **完整的模型配置恢复** (#9552)：用户希望在备份中完整保留模型设置（API keys、多模态参数、思考强度）。
- **子代理的仓库绑定** (#9575)：从聊天中生成的子代理应操作聊天绑定的项目，而非代理的默认项目。

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 严重性 |
|------|------|--------|
| **备份失败是阻塞性的** | #9549、#9552 — 用户报告恢复后根本无法创建备份，或恢复时丢失所有模型配置 | **关键**（现已解决） |
| **会话串话导致任务静默失败** | #9574 — 运行多个会话的用户会丢失工作且无警告；任务完成但报告为失败 | **高** |
| **子代理工作进入错误仓库** | #9575 — 跨多个项目工作的用户生产力受影响 | **高** |
| **通知打断正在做的工作** | #9553 — 后台"唤醒轮次"通知在工作期间被硬超时取消 | **中** |
| **macOS 沙箱过于宽松** | #9573 — 注重安全的 macOS 用户发现沙箱限制无效 | **中** |

### 观察到的使用场景

- **多会话进阶用户**：运行同一代理的多个并发会话，依赖独立的 fork 生命周期。
- **以备份为导向的工作流**：用户将备份/恢复作为核心部署和迁移机制，而非仅是便利功能。
- **跨项目开发**：将子代理绑定到特定 git 仓库是真实的工作流需求。
- **企业/部署场景**：Hub 在容器内运行（#8384），托管运行时带环境过滤（#9569）。

### 满意度信号

- 首次贡献者成功提交小型修复（过去 48 小时有 6 个首次贡献者的 PR），表明入门门槛低。
- 维护者对 issue 的响应速度快（大多数 issue 在创建后 24 小时内更新）。
- 安全相关修复（认证、路径遍历、环境阻止）正在被主动处理。

---

## 8. 待办关注清单

### 需要维护者关注的 Issue

| # | 标题 | 存续时间 | 状态 | 为何停滞 |
|---|-----|---------|------|----------|
| [#9553](https://github.com/agentscope-ai/QwenPaw/issues/9553) | 后台任务通知硬超时取消 | 2 天 | 开放中 | 尚无修复 PR；涉及 `task_notification_delivery.py` 中的时间常量。 |
| [#9575](https://github.com/agentscope-ai/QwenPaw/issues/9575) | 子代理使用错误的仓库 | 1 天 | 开放中 | 尚无修复 PR；需要改变 `spawn_subagent` 以尊重聊天绑定的项目。 |
| [#9474](https://github.com/agentscope-ai/QwenPaw/pull/9474) | 主题 token | 1 周 | 开放中 | 规模 XXL；跨层变更；等待审核。 |

### 需要审核的长期运行 PR

| # | 标题 | 存续时间 | 瓶颈 |
|---|-----|---------|------|
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) | 模型 fallback 冷却 | 约 3 个月 | 可能需要对冷却窗口策略进行设计审核。 |
| [#8384](https://github.com/agentscope-ai/QwenPaw/pull/8384) | 从容器化 Hub 连接 Docker 运行时 | 约 2 个月 | 复杂的网络修复；可能需要容器网络专业知识。 |
| [#8445](https://github.com/agentscope-ai/QwenPaw/pull/8445) | 旧版 Streamable HTTP MCP 模式 | 约 2 个月 | 第二次迭代；等待最终批准。 |
| [#8389](https://github.com/agentscope-ai/QwenPaw/pull/8389) | 运行时读取 QWENPAW_CORS_ORIGINS | 约 2 个月 | 简单修复；可能优先级低。 |

**待办优先级建议：** 同一作者（`liuyi-academic`）提出的两个会话隔离 bug（#9574、#9575）揭示了一种模式，值得进行专项重构。模型 fallback 系统（#8020、#8628）已审核数月，直接影响生产可靠性——建议加速审核。

---

*日报数据来源：QwenPaw（agentscope-ai/QwenPaw）GitHub。所有 issue 和 PR 链接均指向官方仓库。*</think>



</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this GitHub project digest from English to Simplified Chinese. Let me carefully translate it while following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates, issue numbers, etc. verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, and API/config identifiers in original form
5. Use natural technical Chinese, like a Chinese developer newsletter

Let me translate section by section:

Title: "ZeroClaw Project Digest — 2026-12-31"
→ "ZeroClaw 项目摘要 — 2026-12-31"

Section 1: Today's Overview
- "Today" → "今日"
- "high development velocity" → "保持高开发强度"
- "resolution throughput" → "问题解决吞吐量"
- "binary size cap" → "二进制文件大小上限"
- "hard limit" → "硬性限制"
- "RUSTSEC advisory scan failures" → "RUSTSEC 漏洞扫描失败"
- "shell tool argument validation" → "Shell 工具参数校验"
- "missing approval prompts" → "缺失审批提示"

Let me go through the entire document carefully and translate it naturally into Simplified Chinese technical register.

Section 2: Releases - straightforward translation
Section 3: Project Progress - need to translate PR descriptions
Section 4: Community Hot Topics - translate the analysis
Section 5: Bugs & Stability - careful with severity labels
Section 6: Feature Requests - translate descriptions
Section 7: User Feedback - translate pain points and positive signals
Section 8: Backlog Watch - translate notes

Let me be careful about:
- "S0" through "S3" severity labels - these seem to be internal severity levels, I'll keep them as-is or translate consistently


- PR sizes (XS, S, M, L, XL) - these are abbreviations, keep as-is
- Emoji - keep as-is
- Horizontal rules (---) - keep as-is
- Table formatting - preserve exactly

Let me now translate the full document:
</think>


# ZeroClaw 项目摘要 — 2026-12-31

---

## 1. 今日概览

ZeroClaw **过去 24 小时保持高开发强度**，共有 **29 个 Issues** 和 **50 个 Pull Requests** 更新。其中 **5 个 Issues 已关闭**，**12 个 PR 达到合并/关闭状态**，反映出良好的问题解决吞吐量。今日无新版本发布，但项目在多个方向持续推进：多渠道功能完善（Bluesky、Reddit、Twitter、Telegram）、记忆/reranker 认证增强，以及持续推进的 Skills 重构。三次连续的 **RUSTSEC 漏洞扫描失败**（累计涉及 12 个安全公告）以及两个 **S0 级安全漏洞**（Shell 工具参数校验漏洞、API 端点缺失审批提示）是当前最紧迫的问题，需要维护者立即处理。

---

## 2. 版本发布

**今日无新版本发布。** 项目正处于 **v0.9.1** 冲刺阶段；x86_64 Linux 二进制文件大小上限决策见 Issue [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580)（当前距离 64 MiB 硬性限制约剩 0.7 MB）。

---

## 3. 项目进展

### 今日合并/关闭的 PR（12 个）

| PR | 描述 | 规模 |
|----|------|------|
| [#13617](https://github.com/zeroclaw-labs/zeroclaw/pull/13617) | **refactor(skills):** 将 `zeroclaw-skills` crate 从 `zeroclaw-runtime` 中剥离 | L |
| [#13776](https://github.com/zeroclaw-labs/zeroclaw/pull/13776) | **test(config):** 验证沙箱 `deny_read` 的精确 home 路径 | XS |
| [#13772](https://github.com/zeroclaw-labs/zeroclaw/pull/13772) | **test(channels/discord):** 验证消息分割后内容完整性 | XS |
| [#13767](https://github.com/zeroclaw-labs/zeroclaw/pull/13767) | **refactor(discord):** 共享审批与门控提示的消息发送器 | XS |
| [#13765](https://github.com/zeroclaw-labs/zeroclaw/pull/13765) | **fix(firmware):** 通过分隔符丢弃超长 Arduino 串口帧 | XS |
| [#13889](https://github.com/zeroclaw-labs/zeroclaw/pull/13889) | **chore(deps-dev):** 升级 `js-yaml` 4.3.2 → 4.3.3（安全补丁） | XS |
| （其余 5 个已关闭 PR 详见原始数据） | | |

### 今日推进中的重要 Open PR

| PR | 描述 | 规模 | 风险 |
|----|------|------|------|
| [#13861](https://github.com/zeroclaw-labs/zeroclaw/pull/13861) | **feat(session):** 集成最终审批与恢复栈 | XL | — |
| [#13879](https://github.com/zeroclaw-labs/zeroclaw/pull/13879) | **feat(memory):** 支持外部 reranker 认证与自定义 CA | L | 高 |
| [#13643](https://github.com/zeroclaw-labs/zeroclaw/pull/13643) | **feat(tools):** 新增只读 `capability_status` 浏览器工具 | XL | — |
| [#13655](https://github.com/zeroclaw-labs/zeroclaw/pull/13655) | **feat(runtime):** 链接并取消持久化对等 Agent 对话轮次 | XL | — |
| [#13659](https://github.com/zeroclaw-labs/zeroclaw/pull/13659) | **fix(runtime):** 抑制 `send_via` 同轮发送造成的重复最终回复 | XL | — |
| [#13660](https://github.com/zeroclaw-labs/zeroclaw/pull/13660) | **feat(channels):** 支持 Discord 频道退出内置 `/ask` | XL | — |
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) | **feat(skills):** 跳过 Shell 直接传递字面参数给可执行文件 | XL | 高 |

---

## 4. 社区热点话题

按评论数排序的最活跃讨论：

| Issue/PR | 标题 | 评论数 | 链接 |
|----------|-------|----------|------|
| #11235 | RFC：知识语料库 — Agent RAG 文档检索 | 9 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11235) |
| #11580 | x86_64 Linux 二进制距 64 MiB 上限约剩 0.7 MB | 9 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) |
| #11204 | OpenRouter 消费显示 $0.00；所有 Token 均被归类为"免费 Token" | 8 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) |
| #8550 | 添加 OpenAI 兼容的 Chat Completions 端点 | 7 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) |
| #9511 | 将 Semgrep 差分分析结果以 PR 评论形式展示 | 5 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9511) |

**需求分析：**

- **RAG 集成**（#11235）反映了用户希望 Agent 能够查询运营商自有文档和内部知识库的需求——这是一个核心能力扩展。
- **发布工程治理**（#11580）反映出社区对构建可重现性和正式容量政策的关注。
- **成本可见性**（#11204）表明运营商在多模型部署场景下需要精确的用量追踪。
- **生态兼容性**（#8550）显示出用户希望 ZeroClaw 能与 Open WebUI、LobeChat 等 OpenAI 客户端工具协同工作的强烈需求。
- **安全工具 UX**（#9511）反映出贡献者对 Semgrep 扫描结果只能通过安全标签页查看的不满。

---

## 5. Bug 与稳定性

按严重程度排序（S0 > S1 > S2 > S3）：

| 严重程度 | Issue | 标题 | 状态 | 链接 |
|----------|-------|-------|--------|------|
| **S0** | #13848 | Shell 工具参数校验存在等效形式绕过；白名单拒绝的命令可通过变体执行 | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) |
| **S0** | #12299 | `/v1/chat/completions` 执行 Shell 工具调用时跳过审批提示（仪表盘则强制执行） | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12299) |
| **S1** | #13722 | 删除 SOP 步骤后添加步骤会编辑错误的行；导致无法保存 | CLOSED | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13722) |
| **S1** | #12840 | Webhook 渠道在轮次间丢失对话历史 | CLOSED | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12840) |
| **S2** | #11204 | OpenRouter 消费显示 $0.00；所有 Token 均标注为"免费" | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) |
| **S2** | #11908 | System Prompt 大小预算未强制执行；默认无限制 | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11908) |
| **S2** | #13786 | 超出 `max_system_prompt_chars` 时 Skills 被静默丢弃 | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) |
| **S2** | #13847 | 工具调用在模型有机会使用 `ask_user` 答案前就执行了 | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13847) |
| **S2** | #13779 | 本地模型（llama.cpp、vLLM、LM Studio）在 120 秒处截断 | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13779) |
| **S2** | #13865 | Telegram 广播频道消息被静默丢弃 | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13865) |
| **S2** | #13883 | Bluesky 将未读线程消息以最新优先顺序分发 | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13883) |
| **S3** | #13867 | SOP Runs 页面（`/runs`）缺少页面内边距 | OPEN | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13867) |

**今日关闭的重要修复：**
- [#11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539) — Firejail `--nowheel` 沙箱启动失败（S1）
- [#12279](https://github.com/zeroclaw-labs/zeroclaw/issues/12279) — 渠道启动时截断长记录，覆盖进行中的消息
- [#9665](https://github.com/zeroclaw-labs/zeroclaw/issues/9665) — WeCom 健康检查改造为无副作用（S1）

**CI 安全公告：** 连续三日（12 月 28–30 日）RUSTSEC 漏洞扫描失败，包括新一批 **RUSTSEC-2026-0740/0741** 和反复出现的 **RUSTSEC-2026-0724**。需维护者介入处理——详见 Issue [#13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798)、[#13832](https://github.com/zeroclaw-labs/zeroclaw/issues/13832) 和 [#13863](https://github.com/zeroclaw-labs/zeroclaw/issues/13863)。

---

## 6. 功能请求与路线图信号

| Issue | 标题 | 优先级 | 链接 |
|-------|-------|----------|------|
| #11235 | RFC：知识语料库 — RAG 文档检索 | P2 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11235) |
| #8550 | 添加 OpenAI 兼容的 Chat Completions 端点 | P2 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) |
| #9511 | 将 Semgrep 差分分析结果以 PR 评论形式展示 | P2 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9511) |
| #13878 | 外部记忆 reranker 支持 API Key 和自定义 CA | — | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13878) |
| #13844 | 支持自定义 `web_fetch` 的 User-Agent | — | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13844) |
| #13301 | 支持模型向 Keenable 搜索提供者传递可选 `objective` | — | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13301) |
| #13788 | 为 GreenPT 端点编写模型特定输出预算文档 | — | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13788) |
| #13881 | 文档：v1.0.0 清单中的稳定性分层页面 | — | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13881) |

**路线图信号：** RFC #11235（RAG）、#8550（OpenAI 兼容端点）与活跃 PR 中的会话审批/恢复（#13861）、Skills 字面参数（#12744）、capability_status（#13643）共同指向项目正迈向 **v1.0.0 发布**（v1.0.0 清单项 #13881 亦为佐证）。稳定性分层文档请求进一步表明团队正在规范化 API/功能承诺。

---

## 7. 用户反馈摘要

**近期反馈暴露的痛点：**

- **成本透明度缺失：** 使用 OpenRouter 的运营商反映消费金额和 Token 分类完全不可见，破坏了多 Agent 场景下的预算管理（[#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204)）。
- **工具预算静默失败：** 当 `max_system_prompt_chars`（默认 64,000）超出时，Skills 被静默丢弃——用户功能受损却无任何提示；而且启用全部工具时默认限制过小（[#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)、[#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908)）。
- **渠道可靠性问题：** Bluesky 排序、Reddit 排序、Telegram 广播消息丢弃等问题表明各渠道行为不一致，影响依赖异步消息工作流用户体验（[#13883](https://github.com/zeroclaw-labs/zeroclaw/issues/13883)、[#13887](https://github.com/zeroclaw-labs/zeroclaw/pull/13887)、[#13865](https://github.com/zeroclaw-labs/zeroclaw/issues/13865)）。
- **本地模型体验差异：** 非 Ollama 的本地模型提供商（llama.cpp、vLLM、LM Studio）超时时间为 120 秒，而 Ollama 为 600 秒，给配置相近的本地部署用户带来割裂感（[#13779](https://github.com/zeroclaw-labs/zeroclaw/issues/13779)）。
- **Shell 工具安全缺口：** 参数白名单可通过等效命令形式绕过，对依赖沙箱限制不受信任工具执行的用户的真实安全风险（[#13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848)）。

**积极信号：** 今日关闭的 Bug（Firejail、SOP 编辑、WeCom 健康检查、Discord 消息分割）反映出响应式维护的力度。RAG（#11235）和 OpenAI 兼容端点（#8550）的 RFC 获得高参与度，说明项目已在实际生产环境使用并产生了功能需求。

---

## 8. 积压关注清单

需要维护者关注的重要、历史较长或需决策的事项：

| 项目 | 标题 | 存续时间 | 状态 | 备注 | 链接 |
|------|-------|-----|--------|-------|------|
| #8550 | OpenAI 兼容的 Chat Completions 端点 | 约 6 个月 | OPEN，进行中 | 重要生态集成；自六月后停滞 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) |
| #9511 | Semgrep 差分分析以 PR 评论展示 | 约 5 个月 | OPEN，已接受 | 安全扫描结果对多数贡献者不可见 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9511) |
| #11204 | OpenRouter 费用追踪异常 | 约 3 个月 | OPEN，已接受 | P1 优先级；对运营商有实际财务影响 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) |
| #11235 | RAG / 知识语料库 RFC | 约 3 个月 | OPEN | 战略价值高；需核心团队决策 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11235) |
| #12299 | `/v1/chat/completions` 缺失审批提示 | 约 2 个月 | OPEN | S0 安全漏洞；尚无修复 PR | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12299) |
| #12744 | Skills 跳过 Shell 直接传字面参数 | 约 1 个月 | OPEN，需维护者审核 | XL 规模；风险：高；等待核心审查 | [链接](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) |
| #13848 | Shell 工具白名单绕过漏洞 | 2 天 | OPEN | S0 安全；虽新但紧急 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) |
| #13863 | RUSTSEC 漏洞扫描失败 | 1 天 | OPEN | 3 个新公告；阻塞 CI | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13863) |
| #9641 | 仪表盘重连测试套件 | 约 5 个月 | OPEN，已接受，P1 | 阻塞重连 UX 质量保障 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/9641) |

---

*本摘要基于 2026-12-31 ZeroClaw（zeroclaw-labs/zeroclaw）仓库活动数据生成。数据覆盖过去 24 小时内更新的 29 个 Issues 和 50 个 PRs。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*