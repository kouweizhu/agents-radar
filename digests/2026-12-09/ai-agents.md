# OpenClaw 生态日报 2026-12-09

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-09 07:03 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate this English technical report about OpenClaw project into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation
- No preamble, no explanation, no markdown fences
- Preserve the Markdown structure exactly
- Keep URLs, issue numbers, usernames, version tags, etc. as-is
- Use natural technical Chinese, not literal word-for-word

Let me translate section by section:

# OpenClaw Project Digest — 2026-12-09
→ OpenClaw 项目简报 — 2026-12-09

## 1. Today's Overview
→ 今日概览

OpenClaw demonstrates extremely high activity with 500 issues and 500 PRs updated in the last 24 hours.
→ OpenClaw 保持了极高的社区活跃度，过去 24 小时内有 500 个 issue 和 500 个 PR 获得更新。

The project has shipped three releases (v2026.12.5, v2026.12.6-beta.3, and v2026.12.6), with 227 PRs merged or closed.
→ 项目连续发布了三个版本（v2026.12.5、v2026.12.6-beta.3 和 v2026.12.6），其中 227 个 PR 已合并或关闭。

While the release team is actively pushing fixes, the community is flagging multiple P0 release blockers, particularly around SQLite WAL corruption and cross-platform update failures.
→ 虽然发布团队正在积极推进修复工作，但社区持续反馈多个 P0 级别的发布阻断问题，尤其集中在 SQLite WAL 损坏和跨平台更新失败这两个领域。

The contributor base of 217 continues to drive substantial pull request volume, though several critical bugs suggest underlying architectural stress around session state management and database handling.
→ 217 名贡献者持续推动大量 PR 的提交，但当前若干关键 bug 暴露出系统在会话状态管理和数据库处理方面存在架构层面的压力。


## 2. Releases
→ 发布版本

### v2026.12.6 (Stable)
**Repository:** [openclaw/openclaw](https://github.com/openclaw/openclaw) · **5,134 commits · 3,422 PRs · 217 contributors**

The latest stable release improves session reliability with better handling of queued turns in cloud sessions, proper child process cleanup, and pagination fixes for session listings. Gateway certificate renewal now gracefully serves the last valid certificate during renewal failures, preventing service interruptions.

### v2026.12.6-beta.3 (Beta)
→ Beta 测试版

The beta channel includes the same session reliability improvements as the stable release, with no additional changes in this build.

### v2026.12.5 (Stable)
→ 稳定版

This release focuses on Gateway certificate renewal enhancements that serve as prerequisite fixes for the v2026.12.6 improvements.

---

## 3. Project Progress
→ 项目进展

### Merged/Closed PRs Today (Top Highlights)
→ 今日合并/关闭的 PR（重点摘要）

The table lists notable contributions across different modules: a searxng search signal timeout fix, browser session dialog hooks for same-origin iframes, Android swarm worker queue management, Bun lease test improvements, automation alert retry logic, Web-UI shared account display, Claude subscription authentication integration, and llama-cpp large model loading optimizations for Linux GPU environments.

Additional work includes writable pull request branch rebasing from chat, finished parent session cleanup while subagents continue execution, and SQLite schema validation that rejects newer database formats before catalog reads.

The parent session memory leak was addressed by releasing finished parent agents while subagents continue streaming their responses. Claude subscription authentication is now accessible through the connection dialog. Linux GPU model loading received significant performance improvements, particularly for large models. iOS saw optimizations to avoid redundant session cache updates and repeated journal reads.

## 4. Community Hot Topics

### Most Active Issues (by Comment Count)

Post-install verification for WAL publication is a P0 issue that leaves the 11.3 update in a partially completed state, affecting npm upgrades and potentially leaving the Gateway in an inconsistent state. Another critical P0 concern involves SQLite WAL sidecar file inode replacement during live Gateway operation, which causes B-tree corruption and system crashes. A third P0 blocker relates to configuration issues in the 2026.11.5 beta version.

The 2026.11.5 beta rejects retired heartbeat configurations, and removing them re-enables the heartbeat system. A P2 priority item covers Android notification quality-of-life improvements like session-aware alerts, source labels, and cross-device notification suppression, though the team has decided not to pursue this. There's also a P2 request for caller-scoped scheduling within the same conversation for non-owner channel requests, which would enable shared Slack workspaces to initiate authorized tasks and receive notifications for completed child processes.

Underlying themes show recurring database reliability issues around WAL handling across Linux, Windows, and Android platforms, along with managed updates leaving systems in partially finalized states. Cross-platform inconsistencies—Windows ownership problems, Android database locks, Linux inode issues—point to gaps in platform-specific testing coverage.

Session state complexity emerges as another core issue, with subagent lifecycle management, parent-child session relationships, and cron job state retention creating architectural challenges. Five P0 release blockers currently exist in active development, including the post-install Doctor WAL verification failure, WAL inode replacement causing B-tree corruption on Linux, and the heartbeat configuration regression affecting beta upgrades.

Additional blockers span Windows update ownership detection for migrated npm installs, onboarding gateway lifecycle leases blocking the service gateway for over four minutes on first install, and setup accepting undersized local model contexts. A malformed SQLite state database is also blocking recovery on macOS. Critical regressions have been identified in the Android database lock behavior on Termux and a v2026.11.3 regression affecting photo and file handling on completion replies, with the latter already resolved in the main branch.

Performance bottlenecks are significant: CLI message delivery exceeds 17 seconds even with dry-run mode, Windows chat sessions spend over two minutes in turn preparation, and scheduled run writes create 6-12 second database holds on large agent databases. Feature requests include native Codex replay support preserving image budgets before relay and a P0 offer for matching saved secrets during model and service connections.

Additional requests span iOS keyboard shortcuts for sending, deferred remote MCP discovery, and a P2 browser status check for owner-approved tasks. Subscription integration work suggests native support priority, while PR workflow features and knowledge management improvements indicate ongoing platform enhancements.

Key pain points center on SQLite WAL stability—users encounter inode replacement causing corruption on Linux npm updates and permanent locks on Android Termux—plus cross-platform update failures where Windows npm installs lose ownership detection after migration and fresh installs leave onboarding gateways holding lifecycle leases that block the service gateway.

CLI performance lags significantly due to plugin preload and config preflight overhead, while session state complexity around subagent settlement, cron job retention, and cold transcript search creates user confusion. Error messages remain too generic, lacking context like logged causes or session identifiers to help with debugging.

On the positive side, the Gateway's certificate renewal behavior has been well-received—gracefully continuing to serve the last valid certificate during renewal attempts. Parent session memory management was recently improved, and the Web-UI error copy feature provides clearer distinctions between observations and unconfirmed actions.

Several long-standing issues have been addressed: Android notification improvements were abandoned as a proposal, Telegram and WebUI message identity consolidation remains unimplemented, session search cold transcript access is broken, and Mattermost authorization gaps persist across security-sensitive areas. Five-day-old issues involving Mattermost and Teams authorization bypasses need urgent review, along with root MEMORY.md exclusion visibility problems.

Twilio notify is causing playback restarts and call hangs, while recently closed items like the media rejection regression on completion replies, Android database lock, and fresh-state feature rejection all require verification that fixes have been deployed. The digest pulls from OpenClaw's GitHub activity on 2026-12-09, with full details available in the project repository.
</think>


# OpenClaw 项目简报 — 2026-12-09

## 1. 今日概览

OpenClaw 保持了极高的社区活跃度，过去 24 小时内有 500 个 issue 和 500 个 PR 获得更新。项目连续发布了三个版本（v2026.12.5、v2026.12.6-beta.3 和 v2026.12.6），其中 227 个 PR 已合并或关闭。虽然发布团队正在积极推进修复工作，但社区持续反馈多个 P0 级别的发布阻断问题，尤其集中在 SQLite WAL 损坏和跨平台更新失败这两个领域。217 名贡献者持续推动大量 PR 的提交，但当前若干关键 bug 暴露出系统在会话状态管理和数据库处理方面存在架构层面的压力。

---

## 2. 发布版本

### v2026.12.6 (Stable)
**Repository:** [openclaw/openclaw](https://github.com/openclaw/openclaw) · **5,134 commits · 3,422 PRs · 217 contributors**

**主要变更：**
- **会话可靠性提升：** 云端新会话保留队列中第一个待处理轮次，子进程在请求方结束后正确关闭，大型会话列表现在返回完整分页数据（Issues [#214186](https://github.com/openclaw/openclaw/issues/214186)、[#213880](https://github.com/openclaw/openclaw/issues/213880)、[#212095](https://github.com/openclaw/openclaw/issues/212095)）
- **Gateway 证书续期优化：** 当新的证书链无效、过期或不适用于服务端认证时，Gateway 继续提供上一个可用证书（Issues [#212733](https://github.com/openclaw/openclaw/issues/212733)、[#212837](https://github.com/openclaw/openclaw/issues/212837)、[#212941](https://github.com/openclaw/openclaw/issues/212941)、[#213287](https://github.com/openclaw/openclaw/issues/213287)、[#213851](https://github.com/openclaw/openclaw/issues/213851)、[#213953](https://github.com/openclaw/openclaw/issues/213953)）

### v2026.12.6-beta.3 (Beta)
- 会话可靠性改进内容与 stable 版相同

### v2026.12.5 (Stable)
- Gateway 证书续期增强（为 v2026.12.6 的基础修复）

---

## 3. 项目进展

### 今日合并/关闭的 PR（重点摘要）

| PR | 作者 | 领域 | 概要 |
|----|------|------|------|
| [#213814](https://github.com/openclaw/openclaw/pull/213814) | Alix-007 | searxng | 在预检 DNS 阶段尊重搜索信号和超时设置 |
| [#216620](https://github.com/openclaw/openclaw/pull/216620) | thomsjack | browser | 在同源 iframe 加载时为已有会话对话框挂载钩子 |
| [#216633](https://github.com/openclaw/openclaw/pull/216633) | daniel-lxs | android | 从聊天界面停止排队的 Swarm worker |
| [#216639](https://github.com/openclaw/openclaw/pull/216639) | roboclaw-bot | core | 停止让 Bun lease 测试持有自身的调用者 |
| [#216647](https://github.com/openclaw/openclaw/pull/216647) | roboclaw-bot | automation | 递送失败后重试自动化告警 |
| [#213343](https://github.com/openclaw/openclaw/pull/213343) | mushuiyu886 | web-ui | 在聊天模型选择器中显示备用的共享账号 |
| [#216242](https://github.com/openclaw/openclaw/pull/216242) | roboclaw-bot | auth | 连接 Claude 订阅时不替换 API 访问凭证 |
| [#216150](https://github.com/openclaw/openclaw/pull/216150) | turutupa | llama-cpp | 在 Linux GPU 服务器上大幅加速大型本地模型加载 |
| [#216511](https://github.com/openclaw/openclaw/pull/216511) | roboclaw-bot | agents | 从聊天中对可写 PR 分支进行变基 |
| [#216650](https://github.com/openclaw/openclaw/pull/216650) | daniel-lxs | agents | 在子 agent 仍在运行时释放已完成的父会话 |
| [#216654](https://github.com/openclaw/openclaw/pull/216654) | tideclaw-bot | sqlite | 在读取 catalog 前拒绝更新的 schema |

**值得关注的进展：**
- 修复父会话内存泄漏：已完成的父 agent 现在在子 agent 流式输出时即释放资源（[#216650](https://github.com/openclaw/openclaw/pull/216650)）
- Claude 订阅认证现已可在连接对话框中使用（[#216242](https://github.com/openclaw/openclaw/pull/216242)）
- Linux GPU 模型加载显著优化（[#216150](https://github.com/openclaw/openclaw/pull/216150)）
- iOS 性能改进：避免冗余的会话缓存更新（[#215708](https://github.com/openclaw/openclaw/pull/215708)）和重复的 journal 读取（[#215883](https://github.com/openclaw/openclaw/pull/215883)）

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

1. **[#197083](https://github.com/openclaw/openclaw/issues/197083)** — 42 条评论 | P0 🦐 gold shrimp
   - **主题：** 安装后 Doctor WAL 发布验证失败，导致 11.3 更新处于半完成状态
   - **用户诉求：** 稳定的托管式 npm 升级，避免 Gateway 陷入不一致状态

2. **[#207162](https://github.com/openclaw/openclaw/issues/207162)** — 26 条评论 | P0 🦪 silver shellfish
   - **主题：** 运行时 Gateway 下方 SQLite WAL 旁置文件 inode 被替换 → B-tree 损坏及 SIGKILL
   - **用户诉求：** Linux 上的生产级可靠性；数据完整性保障

3. **[#200224](https://github.com/openclaw/openclaw/issues/200224)** — 21 条评论 | P0 🦞 diamond lobster
   - **主题：** 2026.11.5 beta 拒绝已废弃的 `agents.defaults.heartbeat`，移除该配置后心跳恢复正常
   - **用户诉求：** 顺畅的 beta 版本升级，不破坏现有配置

4. **[#143387](https://github.com/openclaw/openclaw/issues/143387)** — 15 条评论 | P2
   - **主题：** Android 通知体验优化：会话感知告警、来源标签、跨设备抑制
   - **状态：** 仅为提案；团队暂不推进实现
   - **用户诉求：** 更好的移动端通知管理

5. **[#187264](https://github.com/openclaw/openclaw/issues/187264)** — 13 条评论 | P2
   - **主题：** 非所有者频道请求的调用方作用域、同会话调度
   - **用户诉求：** 共享 Slack 工作区可发起授权任务并接收私有子任务完成通知

### 深层问题

- **数据库可靠性：** WAL 处理在 Linux、Windows 和 Android 平台均为反复出现的痛点
- **更新/回滚完整性：** 托管更新导致系统处于半完成状态
- **跨平台一致性：** 各平台特有的 bug（Windows 所有权问题、Android 数据库锁、Linux inode 问题）表明平台专项测试存在缺口
- **会话状态复杂性：** 子 agent 生命周期、父子会话管理、cron 任务状态保留等问题暗示架构层面的挑战

---

## 5. Bug 与稳定性

### 正在处理的 P0 发布阻断问题（Active）

| Issue | 严重级别 | 平台 | 概要 | 是否有修复 PR？ |
|-------|----------|------|------|-----------------|
| [#197083](https://github.com/openclaw/openclaw/issues/197083) | 🦐 gold shrimp | npm | 安装后 Doctor WAL 验证失败 | 无 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | 🦪 silver shellfish | Linux | WAL inode 替换导致 B-tree 损坏 | 无 |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | 🦞 diamond lobster | beta | 心跳配置回归导致升级阻断 | 无 |
| [#213334](https://github.com/openclaw/openclaw/issues/213334) | 🦞 diamond lobster | Windows | 迁移后的 npm 安装更新所有权检测失败 | 无 |
| [#184773](https://github.com/openclaw/openclaw/issues/184773) | 🦪 silver shellfish | Linux | 首次安装：遗留的引导 Gateway 持有生命周期租约，阻塞服务 Gateway 约 4.5 分钟 | 无 |
| [#211005](https://github.com/openclaw/openclaw/issues/211005) | 🐚 platinum hermit | 全平台 | 安装程序接受上下文过小的本地模型，无法容纳首轮对话 | 无 |
| [#191010](https://github.com/openclaw/openclaw/issues/191010) | 🦞 diamond lobster | macOS | 损坏的 SQLite 状态数据库阻止恢复 | 无 |

### 关键回归

- **[#215546](https://github.com/openclaw/openclaw/issues/215546)**（已关闭）— Android（Termux）上状态数据库持续锁定，阻止频道添加
- **[#198386](https://github.com/openclaw/openclaw/issues/198386)**（已关闭）— v2026.11.3 拒绝完成回复中的照片/文件（在 main 分支已修复）

### 高影响性能问题

- **[#187355](https://github.com/openclaw/openclaw/issues/187355)** — CLI `message send` 即使使用 `--dry-run` 也需要约 17 秒；[#198322](https://github.com/openclaw/openclaw/pull/198322) 部分修复
- **[#208720](https://github.com/openclaw/openclaw/issues/208720)** — Windows 普通聊天在本地轮次准备阶段耗时数分钟（实测 153+ 秒）
- **[#208896](https://github.com/openclaw/openclaw/issues/208896)** — 在 3GB agent 数据库上，调度任务完成后数据库写入持有约 6-12 秒

---

## 6. 功能请求与路线图信号

### 用户请求的功能

| Issue | 优先级 | 主题 | 近期实现可能性 |
|-------|--------|------|----------------|
| [#187972](https://github.com/openclaw/openclaw/issues/187972) | P1 | Codex 原生回放：中转前保留安全图像预算 | 中等 — 解决中继 33MB 限制 |
| [#214065](https://github.com/openclaw/openclaw/issues/214065) | P0 | 连接模型/服务时提供匹配已保存的密钥 | 高 — 用户体验改进明确，已有相关 PR 进行中 |
| [#138614](https://github.com/openclaw/openclaw/issues/138614) | P2 | iOS：硬件键盘 Return/Cmd+Return 发送消息 | 中等 — 简单的 iOS 增强 |
| [#202199](https://github.com/openclaw/openclaw/issues/202199) | P2 | 延迟远程 MCP 发现直到需要使用工具时 | 中等 — 性能优化 |
| [#216151](https://github.com/openclaw/openclaw/issues/216151) | P2 | 所有者审批后检查浏览器状态，无需完整会话访问权限 | 低 — 需要安全相关的设计决策 |

### 路线图信号
- **订阅集成：** Claude 订阅认证相关工作（[#216242](https://github.com/openclaw/openclaw/pull/216242)）表明原生订阅支持已被列为优先事项
- **知识管理：** 知识抄写员检查点改进（[#215315](https://github.com/openclaw/openclaw/pull/215315)）显示对记忆/知识功能的持续投入
- **PR 工作流：** 从聊天中对 PR 分支进行变基的功能（[#216511](https://github.com/openclaw/openclaw/pull/216511)）表明 GitHub 集成正在扩展

---

## 7. 用户反馈摘要

### 痛点

1. **SQLite WAL 不稳定** — Linux（ext4）用户报告 inode 替换导致损坏和 SIGKILL。Windows 上 npm 托管更新使数据库处于不一致状态。Android（Termux）遇到永久性数据库锁。

2. **跨平台更新失败** — Windows npm 全局安装迁移后所有权检测错误。全新安装遗留引导 Gateway 持有生命周期租约，阻塞服务 Gateway 超过 4 分钟。

3. **CLI 性能** — 由于插件预加载和配置预检开销，`message send` 命令即使在 dry-run 模式下也需要 17 秒以上。

4. **会话状态复杂性** — 子 agent 结算问题、cron 任务状态保留和冷存储转录搜索限制使用户对会话历史感到困惑。

5. **错误提示不清晰** — 用户反馈错误消息过于笼统（"OpenClaw 无法完成此请求"），且无记录原因，难以排查。

### 满意度较高方面

- **证书续期行为：** 用户赞赏 Gateway 在续期期间继续提供上一个有效证书
- **父会话内存管理：** 近期修复（[#216650](https://github.com/openclaw/openclaw/pull/216650)）解决了长期以来的内存保留问题
- **平台 UI 改进：** Web-UI 错误复制功能已推广，提供了更清晰的操作观察与未确认操作区分

---

## 8. 待处理事项关注

### 长期未响应的重要 Issue

| Issue | 存在时间 | 优先级 | 主题 | 状态 |
|-------|----------|--------|------|------|
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | 约 3 个月 | P2 | Android 通知体验改进 | 团队放弃提案 |
| [#197730](https://github.com/openclaw/openclaw/issues/197730) | 约 2 个月 | P2 | 将关联的 Telegram 和 WebUI 消息显示为同一人 | 无修复 PR |
| [#204970](https://github.com/openclaw/openclaw/issues/204970) | 约 2 周 | P2 | 会话搜索无法访问冷存储转录 | 无修复 PR |
| [#211992](https://github.com/openclaw/openclaw/issues/211992) | 约 5 天 | P2 | Mattermost 按钮点击未授权即分发 | 安全相关，需审核 |

### 需要维护者关注的问题

- **[#211992](https://github.com/openclaw/openclaw/issues/211992)** — Mattermost 授权绕过（安全相关，5 条评论）
- **[#197338](https://github.com/openclaw/openclaw/issues/197338)** — 关联的 Teams 成员失去角色权限（安全，5 条评论）
- **[#213874](https://github.com/openclaw/openclaw/issues/213874)** — 根目录 MEMORY.md 排除行为不可观测（安全，4 条评论）
- **[#191214](https://github.com/openclaw/openclaw/issues/191214)** — Twilio notify 重启播放并挂断（用户体验问题，5 条评论）

### 需要确认的已关闭 Issue

- **[#198386](https://github.com/openclaw/openclaw/issues/198386)** — 回归：完成回复拒绝媒体文件（已关闭，验证修复已部署）
- **[#215546](https://github.com/openclaw/openclaw/issues/215546)** — Android 数据库锁（已关闭，验证修复已部署）
- **[#215021](https://github.com/openclaw/openclaw/issues/215021)** — 全新状态后首轮对话拒绝支持的功能（已关闭，验证修复已部署）

---

*简报数据来源：OpenClaw GitHub，2026-12-09。详情请访问 [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)。*

---

## 横向生态对比

<think>The user wants me to translate the technical report from English to Simplified Chinese. I need to:

1. Translate all the text content while preserving the markdown structure exactly
2. Keep all URLs, link targets, code spans, code blocks, numbers, dates, project names, repository slugs, usernames, version tags, file paths, API/config identifiers, issue/PR references as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me go through the document section by section.

Key terms to translate consistently:
- Cross-Project Comparison Report → 跨项目对比报告
- Personal AI Assistant → 个人AI助手
- Open-Source Ecosystem → 开源生态
- Activity → 活动量 / 活跃度
- Health Indicators → 健康指标
- Advantages vs Peers → 优势分析
- Technical Approach Differences → 技术方案差异
- Shared Technical Focus Areas → 共性技术关注点
- Differentiation Analysis → 差异化分析
- Community Momentum & Maturity → 社区活力与成熟度
- Trend Signals → 趋势信号

Let me translate this carefully, maintaining the technical register and natural Chinese expression.
</think>


# 跨项目对比报告：个人 AI 助手与 Agent 开源生态

**报告日期：** 2026-12-09  
**覆盖范围：** OpenClaw、IronClaw、QwenPaw、ZeroClaw

---

## 1. 生态总览

个人 AI 助手与 Agent 开源生态正处于蓬勃发展但各项目进度参差不齐的阶段。各项目在架构上趋于收敛——采用无状态 Agent 运行时配合持久化会话数据库、渠道集成（Telegram、Slack、Web）以及本地模型支持——但在功能范围、目标用户和技术成熟度上差异明显。OpenClaw 在绝对活动量和贡献者规模上占据主导地位；Hermes Agent 近期达成了 v1.0 重大里程碑；ZeroClaw 专注于企业级安全管控；QwenPaw 则聚焦于用户可感知的可靠性。整个生态中，数据库可靠性（尤其是 SQLite WAL 机制处理）、会话状态管理、跨平台一致性是三大核心挑战，亟需系统性解决。

---

## 2. 活动量对比

| 项目 | Issues (24h) | PRs (24h) | Releases (24h) | Contributors (总计) | Commits (总计) | 健康指标 |
|---------|:------------:|:---------:|:--------------:|:-------------------:|:---------------:|-------------------|
| **OpenClaw** | 500 | 500 | 3 | 217 | 5,134 | 🟢 非常活跃 — 含 10 个 P0 阻塞项，但 PR 合并速度强劲（227 个已合并/关闭） |
| **Hermes Agent** | 50 | 50 | 1 | ~150* | ~2,800* | 🟡 高活跃 — v1.0 里程碑达成，桌面端稳定性问题，测试豁免 |
| **QwenPaw** | 24 | 50 | 0 | ~80* | ~1,200* | 🟡 中等活跃 — 数据丢失隐患，系统性边缘用例发现 |
| **ZeroClaw** | 33 | 50 | 0 | ~60* | ~900* | 🟡 中等活跃 — 安全导向，文档完善，Lucid 后端退役 |
| **IronClaw** | 0 | 0 | 0 | 未知 | 未知 | 🔴 不活跃 — 24h 内无任何活动 |

*\*基于现有数据估算；具体数字未公开披露。*

### 健康度评分方法论

健康度评分基于以下指标推断：(a) 已关闭/已合并项与开放项的比例，(b) 关键 bug 的存在及其修复情况，(c) 发布频率，(d) 社区参与深度。

---

## 3. OpenClaw 的生态位

### 相对优势

**规模领先：** OpenClaw 的活动量是其他项目的 10 倍——每日更新 500 条 issues 和 500 条 PRs，而 Hermes Agent、QwenPaw、ZeroClaw 仅为 24–50 条。217 位贡献者和 5,134 次提交使其拥有生态中最深厚的社区基础。

**发布节奏：** OpenClaw 保持每周多次稳定版和 Beta 版的发布节奏，v2026.12.6 带来了会话可靠性改进和证书续期修复。这种快速迭代反映出成熟的 CI/CD 基础设施和活跃的 Beta 测试社区。

**功能广度：** OpenClaw 在平台覆盖和集成广度上无人能及——桌面端（原生）、移动端（iOS、Android）、Web 端（Web-UI）、网关服务、多 Agent 编排，且在每个方向上都有相当的深度。

### 技术方案差异

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|--------------|---------|----------|
| **架构** | Agent 即网关，会话持久化 | 多平台运行时，渠道抽象层 | SQLite 核心，每会话独立转录存储 | SOP 驱动任务执行，身份访问层 |
| **会话模型** | 云端同步会话，父子关系 | 桌面优先，会话管理 | 每会话转录文件，SQLite 持久化 | SOP 驱动任务会话，审批工作流 |
| **本地模型策略** | 通过 llama.cpp 和 MLX 插件 | 通过本地 Provider 配置 | GPU 控制 + 运行时自动更新（进行中） | OpenAI 兼容 Provider 支持 |
| **企业功能** | 订阅集成、Claude 认证 | Keycloak OIDC（进行中） | 不突出 | 运维托管凭证、SSRF 防护 |

### 社区规模对比

OpenClaw 的 217 位贡献者规模超出 Hermes Agent（估算约 150）、QwenPaw（估算约 80）和 ZeroClaw（估算约 60）1.4 倍到 3.6 倍。其 issue 和 PR 数量表明贡献者留存率具有优势，这很可能得益于更大的用户基数和更活跃的治理模式。

---

## 4. 共性技术关注点

以下需求在两个或以上项目中一致出现，表明这些是整个生态共同面临的技术挑战：

### 数据库可靠性与会话状态管理

- **涉及项目：** OpenClaw、QwenPaw、ZeroClaw
- **具体需求：**
  - **SQLite WAL 损坏处理**（OpenClaw：[#207162](https://github.com/openclaw/openclaw/issues/207162) — inode 替换导致 B-tree 损坏）
  - **瞬态故障恢复能力**（QwenPaw：今日多条关于读取失败导致数据擦除的 issue [#9156](https://github.com/agentscope-ai/QwenPaw/issues/9156)、[#9139](https://github.com/agentscope-ai/QwenPaw/issues/9139)）
  - **会话状态迁移**（ZeroClaw：配置迁移导致渠道丢失 [#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152)）
- **启示：** 生态需要共享 SQLite WAL 管理、瞬态故障处理、状态迁移的最佳实践规范。

### 本地模型支持

- **涉及项目：** OpenClaw、QwenPaw
- **具体需求：**
  - **GPU 控制用于 llama.cpp**（OpenClaw：llama.cpp GPU 模型加载优化；QwenPaw：GPU 分配控制，3-part PR [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)）
  - **Apple Silicon 的 MLX 支持**（QwenPaw：托管 MLX 引擎 [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)）
  - **运行时自动更新**（QwenPaw：本地模型运行时自动更新；OpenClaw：类似基础设施）
- **启示：** 本地模型支持正在成为基础期望。现在在此领域投入的项目将吸引重视数据隐私和离线能力的用户。

### 跨平台更新/安装完整性

- **涉及项目：** OpenClaw、Hermes Agent、QwenPaw
- **具体需求：**
  - **Windows 下 npm 全局安装失败**（OpenClaw：[#213334](https://github.com/openclaw/openclaw/issues/213334)）
  - **低权限启动器发布中止**（Hermes Agent：[#166617](https://github.com/NousResearch/hermes-agent/issues/166617)）
  - **Docker 探针失败**（QwenPaw：[#8359](https://github.com/agentscope-ai/QwenPaw/issues/8359)）
  - **Nix 构建报告版本 0.0.0**（Hermes Agent：[#144616](https://github.com/NousResearch/hermes-agent/issues/144616)）
- **启示：** 平台特定的打包和安装测试仍是一大痛点。共享的多平台发布 CI/CD 策略将惠及整个生态。

### 安全与凭证管理

- **涉及项目：** OpenClaw、Hermes Agent、ZeroClaw
- **具体需求：**
  - **Shell 路径注入防护**（OpenClaw：GHSA 修复已 backport；ZeroClaw：GHSA-c465-588p-7gpc 已修复）
  - **运维托管凭证，避免模型暴露**（ZeroClaw：RFC #12422；Hermes Agent：Keycloak OIDC）
  - **Claude 订阅认证**（OpenClaw：PR #216242）
- **启示：** 企业采用正在推动安全加固。缺乏身份访问控制的项目将面临竞争劣势。

### 上下文窗口管理

- **涉及项目：** OpenClaw、QwenPaw、ZeroClaw
- **具体需求：**
  - **对话轮次摘要**（ZeroClaw：PR #12038；OpenClaw：相关会话列表分页）
  - **上下文压缩**（QwenPaw：PR #98633；OpenClaw：会话可靠性改进）
  - **惰性配置项**（ZeroClaw：#10781；OpenClaw：类似配置清理）
- **启示：** 随着上下文窗口不断增长，高效的压缩和摘要能力将成为差异化特性。

---

## 5. 差异化分析

### 功能聚焦

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|--------------|---------|----------|
| **核心定位** | 通用 AI Agent 平台 | 多渠道 AI 助手 | 可靠的本地优先 AI 助手 | 企业级监督式任务执行 |
| **独特优势** | 规模、多 Agent 编排、云端同步 | 订阅/认证集成 | 本地模型 GPU 控制、启动性能 | SOP 驱动任务流、运维凭证托管 |
| **目标用户** | 追求全栈 Agent 的开发者和技术爱好者 | 需要多渠道接入的团队 | 重视隐私、想要本地模型的个人用户 | 需要审计追踪和审批流程的企业 |

### 技术架构分化

**OpenClaw** 采用云端同步的父子会话模型，Agent 可以派生子 Agent 并在设备间维持关系型状态。其技术复杂性在于会话同步、跨平台一致性和多 Agent 生命周期管理。

**Hermes Agent** 采用中心辐射模型，Telegram、Slack 等渠道接入统一 Agent 运行时。其复杂性在于跨多样渠道 API 的协议转换和通知投递。

**QwenPaw** 优先追求简洁和本地运行，采用每会话独立的 SQLite 转录存储而非统一会话数据库。其差异化在于启动性能（PR #8804）和本地模型支持。

**ZeroClaw** 实现监督者-操作者模式，标准操作流程（SOP）定义多步骤任务流，必须经过人工审批才能执行。其复杂性在于审批工作流、身份访问控制和合规导向的日志记录。

### 目标用户分化

- **OpenClaw：** 熟悉 CLI 配置的技术用户；运行云端托管 Agent 的团队
- **Hermes Agent：** 已有 Telegram/Slack 工作流的组织，需要原生集成
- **QwenPaw：** 无法使用云端同步方案的个人开发者和隐私敏感用户
- **ZeroClaw：** 需要审计追踪、凭证隔离和审批流程的企业安全团队

---

## 6. 社区活力与成熟度

### 活跃度分层

| 层级 | 项目 | 特征 |
|------|----------|-------------------|
| **第一层：高速迭代** | OpenClaw | 每日 500+ 项更新，每周多次发布，大型贡献者社区，活跃安全补丁 |
| **第二层：积极开发** | Hermes Agent、QwenPaw、ZeroClaw | 每日 50–100 项更新，偶尔发布，功能聚焦的贡献者社区，解决特定痛点 |
| **第三层：停滞/不活跃** | IronClaw | 24h 内无活动，维护状态不明 |

### 高速迭代项目

**OpenClaw** 展现出最快的迭代节奏，在同一天同时发布稳定版和 Beta 版的同时管理着大量 bug 队列。其 10 倍活动量使其能够在会话可靠性、本地模型支持、安全加固等多条线上同步推进。

### 稳定化项目

**Hermes Agent** 借助"Olympus Release"达成 v1.0.0 成熟度，标志着从快速功能迭代转向稳定性打磨。发布时的测试豁免表明存在已知的稳定性问题有待发布后解决。

**ZeroClaw** 同样处于稳定化阶段，清理技术债务（Lucid 内存后端退役）、完善文档、向稳定版 v0.9.1 分支 backport 安全修复。

### 增长型项目

**QwenPaw** 呈现增长轨迹指标：社区成员系统性发现边缘用例、首次贡献者提交 PR、重大功能 PR（本地模型 GPU 控制）处于活跃 review 阶段。其本地模型支持聚焦定位契合了日益增长的隐私敏感用户群体。

### 风险项目

**IronClaw** 在报告周期内无任何活动。虽然可能是有意暂停，但在开源生态中，持续不活跃通常意味着项目已处于废弃状态。

---

## 7. 趋势信号

### AI Agent 开发者视角

1. **本地模型支持已是基础标配** — 多项目正在投资 llama.cpp GPU 控制、MLX 支持和运行时自动更新。开发集成时应优先实现 OpenAI 兼容 Provider 接口和 GPU 内存管理能力。

2. **数据库可靠性模式正在成形** — SQLite WAL 处理、瞬态故障恢复、状态迁移是反复出现的挑战。预计生态将在 6–12 个月内收敛于共享库或规范模式。

3. **监督者-操作者模式正在流行** — ZeroClaw 的 SOP 工作流模型和 OpenClaw 的监督式任务执行表明，人工审批敏感操作的趋势正在形成。企业开发者应采用类似模式。

4. **上下文压缩成为差异化因素** — 随着上下文窗口持续增长，高效的对话摘要和压缩能力将区分高端 Agent 与大众化产品。ZeroClaw 的 PR #12038 和 QwenPaw 的上下文压缩工作是早期实践。

5. **跨平台打包仍是痛点** — 尚无项目实现可靠的多平台安装。这代表一个工具或共享基础设施的机会。

### 技术决策者视角

| 信号 | 启示 |
|--------|-------------|
| **OpenClaw 的 10 倍规模优势** | 若平台生态系统效应重要（插件、集成、社区支持），OpenClaw 的领先将形成自我强化 |
| **Hermes Agent 的 v1.0 里程碑** | 标志着评估生产级采用的团队可以认真考虑 |
| **ZeroClaw 的安全投入** | 定位为受监管行业的首选方案，需要凭证隔离和审计追踪 |
| **QwenPaw 的本地优先定位** | 捕获了无法使用云端同步解决方案的隐私敏感用户群体 |
| **社区对本地模型的强烈需求** | 用户越来越期望设备端推理能力；缺乏此路线图的项目将失去阵地 |

### 贡献者与开源战略视角

1. **安全修复赢得社区信任** — OpenClaw 和 ZeroClaw 及时 backport 安全公告的修复，展现了最佳实践；应采用类似的披露和修复工作流。

2. **文档投入有高回报** — ZeroClaw 的文档冲刺（cron 文档、惰性配置项、功能矩阵）解决了长期以来的社区痛点，降低了支持负担。

3. **分阶段 PR 策略实现更好评审** — QwenPaw 本地模型 GPU 控制的三段式 PR 策略（#8649 → #8647 → #8648）比单一大 PR 提供更清晰的评审边界。

4. **企业功能吸引专业贡献者** — ZeroClaw 的身份访问 RFC（#12422）引来了详细的企业安全提案；寻求专业贡献者的项目应为复杂功能开放 RFC 流程。

---

*本报告基于 2026-12-09 的 GitHub 活动数据整理。所有 issue 和 PR 引用均链接至对应项目仓库。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the content while preserving the exact Markdown structure
2. Keep all URLs, links, numbers, dates, code references, project names etc. as-is
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the whole output

Let me translate section by section:

Title and date - translate to Chinese
Section 1: Today's Overview
Section 2: Releases
Section 3: Project Progress
Section 4: Community Hot Topics
Section 5: Bugs & Stability
Section 6: Feature Requests & Roadmap Signals
Section 7: User Feedback Summary
Section 8: Backlog Watch
Quick Reference Links
Footer

I need to be careful with technical terms, keep consistent terminology, and make it read naturally in Chinese.
</think>


# Hermes Agent 项目简报 — 2026-12-09

---

## 一、今日概览

Hermes Agent（NousResearch/hermes-agent）展现出极高的开发活跃度，过去 24 小时内共有 **50 个 issue 和 50 个 PR 有所更新**。项目迎来了重要里程碑，发布了 **v1.0.0 "Olympus Release"**，标志着主版本号的大幅跃升。当前工作涉及多个组件——gateway、desktop app、plugins 和 CLI——重点兼顾 bug 修复（P2 优先级）与新功能开发。社区参与度高涨，今日关闭了 4 个 issue 并合并了 6 个 PR，另有 46 个 issue 和 44 个 PR 处于开放状态。桌面客户端稳定性、Telegram 集成与会话管理等问题需要持续关注。

---

## 二、版本发布

### 🎉 v1.0.0 — The Olympus Release
**发布时间：** 2026-12-09  
**测试状态：** 完整 CI 流水线 / Python 测试 / e2e（存在豁免记录）

> [!NOTE]
> 本版本发布时豁免了部分测试，原因如下：
> - 产品路径中的测试工具链红色告警（已确认：核心 Gemini e2e 预期 provider 已迁移至 google 插件，在 #166103 中移除）
> - 一次性 meta-ai 目录刷新网络抖动（#166114）
> - Windows x64 端内更新成功已验证

**意义：** 这是一个重要的主版本里程碑（"Olympus"），预示着重大架构变更或功能增强。从 v0.x 版本升级的用户应查阅 breaking changes 文档。

---

## 三、项目进展

### 今日合并/关闭的 PR（共 6 个）

| PR # | 标题 | 组件 | 状态 |
|------|-------|-----------|--------|
| [#166618](https://github.com/NousResearch/hermes-agent/issues/166618) | `coding_context`：marker 遍历越过 $HOME/temp-root | agent | CLOSED |
| [#166617](https://github.com/NousResearch/hermes-agent/issues/166617) | [Windows] 低完整性启动器发布以 WinError 5 中止 | cli | CLOSED |
| [#166615](https://github.com/NousResearch/hermes-agent/issues/166615) | 上下文压缩器：连续失败熔断 + prompt过长时摘要重试 | agent | CLOSED |
| [#105048](https://github.com/NousResearch/hermes-agent/issues/105048) | Bot Chat 的可选人工观察模式 | gateway | CLOSED |

### 推进中的功能 PR

| PR # | 标题 | 优先级 | 领域 |
|------|-------|----------|------|
| [#161084](https://github.com/NousResearch/hermes-agent/pull/161084) | Keycloak OIDC 登录 + 每次请求的 MCP 凭证路由 | P3 | dashboard-auth, tools |
| [#165747](https://github.com/NousResearch/hermes-agent/pull/165747) | 监听账户、批量分类变更、在日预算内唤醒 agent | P3 | awareness |
| [#155583](https://github.com/NousResearch/hermes-agent/pull/155583) | x_search：支持可选的自托管 gateway | P2 | xai, web |
| [#98633](https://github.com/NousResearch/hermes-agent/pull/98633) | 上下文：在消息数量压力下压缩 | P2 | agent, sessions |

**关键进展指标：**
- 安全改进稳步推进（Keycloak OIDC、env parser 重构）
- 资源感知与预算管理功能正在开发
- 上下文压缩与会话处理获得关注

---

## 四、社区热点话题

### 活跃度最高的 Issue（按评论数排序）

| Issue # | 标题 | 评论数 | 优先级 | 组件 |
|---------|-------|----------|----------|-----------|
| [#156504](https://github.com/NousResearch/hermes-agent/issues/156504) | Telegram getFile/send_voice 在陈旧连接池上反复超时 | 12 | P2 | gateway, plugins, telegram |
| [#94018](https://github.com/NousResearch/hermes-agent/issues/94018) | 回归：从普通 Desktop 会话恢复安全的 @bot 交接 | 10 | P2 | desktop, sessions |
| [#148923](https://github.com/NousResearch/hermes-agent/issues/148923) | 规范组忽略迁移后的 bot 头像密钥 | 9 | P2 | desktop, profiles |
| [#33512](https://github.com/NousResearch/hermes-agent/issues/33512) | 为桌面应用 UI 添加韩语（한국어）支持 | 9 | P3 | desktop, i18n |
| [#139377](https://github.com/NousResearch/hermes-agent/issues/139377) | 后台进程监视/心跳通知被拒绝进入桌面会话 | 7 | P2 | gateway, terminal |

### 深层需求分析

**Telegram 可靠性（#156504）：** 用户反映语音和照片下载失败，表明连接池存在严重的可靠性问题。这是影响 Windows 11 用户的 v0.23.1 以来的回归问题。

**桌面会话管理（#94018）：** @bot 提及回归问题暗示了 Agent 间通信机制出现故障，影响依赖 bot 交接功能的普通桌面会话用户。

**国际化（#33512）：** 对韩语支持的强烈社区需求反映出日益增长的非英语用户群体对本地化的期待。

**后台进程可见性（#139377）：** 运行后台终端进程的用户需要正确地将通知投送到桌面 GUI 会话——这打破了混合 CLI/GUI 工作流的用户体验预期。

---

## 五、Bug 与稳定性

### 关键/高优先级 Bug（P1-P2）

| Issue # | 标题 | 严重程度 | 组件 | 对应修复 PR？ |
|---------|-------|----------|-----------|---------|
| [#151379](https://github.com/NousResearch/hermes-agent/issues/151379) | 桌面客户端从不发送 `client.capabilities`，导致所有 clarify/approval/sudo 提示失效 | P1 | desktop, tui-gateway | 无 |
| [#166504](https://github.com/NousResearch/hermes-agent/issues/156504) | Telegram 语音/图片在陈旧连接池上重试超时 | P2 | gateway, telegram | 无 |
| [#144616](https://github.com/NousResearch/hermes-agent/issues/144616) | Nix 构建报告版本 0.0.0，homeassistant 插件无法加载 | P2 | cli, install-update | 无 |
| [#166580](https://github.com/NousResearch/hermes-agent/issues/166580) | Editor MCP 握手硬编码 5s 超时导致 `acp_mcp_discovery_failed` | P2 | gateway | 无 |
| [#141781](https://github.com/NousResearch/hermes-agent/issues/141781) | Email 适配器在次级配置文件中显示永久"需要重启" | P2 | gateway, email | 无 |
| [#163120](https://github.com/NousResearch/hermes-agent/issues/163120) | codex_app_server Kanban worker 无法持久化 `codex_thread_id` | P2 | agent, sessions | 无 |

### 回归问题指标

- **Bot 交接回归**（#94018）：@bot 提及在普通 Desktop 会话中不再生效
- **头像显示回归**（#148923）：Bot 头像在配置文件变更后未更新
- **Shopify 连接器回归**（#166190）：OAuth 初始化静默失败

### 稳定性备注

v1.0.0 版本在发布时豁免了部分测试，暗示存在潜在稳定性风险。测试失败涉及 provider 迁移和网络抖动，而非核心功能问题。

---

## 六、功能需求与路线图信号

### 社区请求且参与度最高的功能

| Issue # | 标题 | 👍 | 优先级 | 组件 |
|---------|-------|-----|----------|-----------|
| [#33512](https://github.com/NousResearch/hermes-agent/issues/33512) | 为桌面应用 UI 添加韩语（한국어）支持 | 1 | P3 | desktop, i18n |
| [#142317](https://github.com/NousResearch/hermes-agent/issues/142317) | 在 Mac 应用中为置顶聊天添加排序功能 | 1 | P3 | desktop, sessions |
| [#94018](https://github.com/NousResearch/hermes-agent/issues/94018) | 从普通 Desktop 会话恢复安全的 @bot 交接 | 3 | P2 | desktop, sessions |

### 进行中的功能开发（开放 PR）

| PR # | 功能 | 优先级 | 影响 |
|------|---------|----------|--------|
| [#161084](https://github.com/NousResearch/hermes-agent/pull/161084) | Keycloak OIDC 认证 + MCP 凭证路由 | P3 | 企业级可用性 |
| [#165747](https://github.com/NousResearch/hermes-agent/pull/165747) | 账户监听、批量分类、日预算内唤醒 | P3 | 资源管理 |
| [#155583](https://github.com/NousResearch/hermes-agent/pull/155583) | x_search 自托管 gateway 模式 | P2 | Provider 灵活性 |
| [#165398](https://github.com/NousResearch/hermes-agent/pull/165398) | MSG91 插件目录条目 | P3 | 插件生态 |

### 路线图信号分析

**近期可能的优先事项：**
1. 桌面客户端能力握手修复（#151379）——阻断核心审批流程
2. Telegram 连接可靠性（#156504）——影响大量用户
3. MCP 发现超时扩展（#166580）——影响开发者体验

---

## 七、用户反馈摘要

### 痛点识别

**1. 桌面应用稳定性**
- Telegram 语音/媒体失败（Windows 11）——"入站语音和照片经常丢失"
- 后台进程通知被拒绝进入——打破混合工作流
- Shopify OAuth 初始化静默失败——首次运行体验不佳

**2. 配置复杂性**
- Nix 构建报告版本 0.0.0——导致插件加载失败
- 次级配置文件的 Email 适配器显示永久"需要重启"
- 声明了配置的 MCP 服务器报告"未连接"

**3. 会话管理问题**
- Bot 会话在会话侧边栏中不可见——无法管理
- 普通 Desktop 会话中的 Bot @交接失效
- 非默认配置文件的托管 SSH 会话无法打开

### 正面信号

- v1.0.0 "Olympus Release" 表明项目正积极向成熟迈进
- 上下文压缩改进表明对资源管理的重视
- Keycloak OIDC 集成满足企业级认证需求
- 安全修复（审批卡片遮蔽、env parser）体现安全意识

---

## 八、积压待办关注

### 长期未回复的重要 Issue

| Issue # | 存在时长 | 标题 | 优先级 | 状态 |
|---------|-----|-------|----------|-----------|
| [#94018](https://github.com/NousResearch/hermes-agent/issues/94018) | 约 104 天 | 回归：从普通 Desktop 会话恢复安全的 @bot 交接 | P2 | OPEN，10 条评论 |
| [#33512](https://github.com/NousResearch/hermes-agent/issues/33512) | 约 196 天 | 添加韩语支持 | P3 | OPEN，9 条评论 |
| [#134809](https://github.com/NousResearch/hermes-agent/issues/134809) | 约 63 天 | Desktop 托管 SSH：非默认配置文件的会话无法打开 | P2 | OPEN，3 条评论 |
| [#134820](https://github.com/NousResearch/hermes-agent/pull/134820) | 约 63 天 | 在各自的远程配置文件上运行每个托管 SSH 配置范围 | P2 | OPEN PR |

### 需要维护者关注的 PR

| PR # | 存在时长 | 标题 | 优先级 | 阻塞因素 |
|------|-----|-------|----------|----------|
| [#127616](https://github.com/NousResearch/hermes-agent/pull/127616) | 约 71 天 | gateway_message_delivered 观察者 + platform_actions.set_message_buttons | P3 | 未见阻塞 |
| [#98633](https://github.com/NousResearch/hermes-agent/pull/98633) | 约 101 天 | 上下文：在消息数量压力下压缩 | P2 | CI 已审查？ |
| [#142517](https://github.com/NousResearch/hermes-agent/pull/142517) | 约 49 天 | 修复（relay）：hello 携带每个进程的 instance_id | P2 | 未见阻塞 |

### 需要优先审查的高影响项

1. **#151379**（P1）：桌面客户端从不发送 `client.capabilities`——阻断基础审批流程
2. **#156504**（P2）：Telegram 连接池超时——持续数据丢失
3. **#94018**（P2）：Bot 交接回归——核心 Agent 间通信中断

---

## 快速参考链接

- **代码仓库：** https://github.com/NousResearch/hermes-agent
- **最新版本：** https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0
- **开放 Issue：** https://github.com/NousResearch/hermes-agent/issues
- **开放 PR：** https://github.com/NousResearch/hermes-agent/pulls

---

*简报生成时间：2026-12-09 | 数据来源：过去 24 小时 GitHub 活动*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation
2. Preserve the Markdown structure exactly
3. Keep all technical terms, URLs, issue/PR numbers as-is
4. Use natural technical Chinese appropriate for a Chinese developer newsletter

Let me translate section by section:

Title: QwenPaw Project Digest — 2026-12-09
→ QwenPaw 项目摘要 — 2026-12-09

Section 1: Today's Overview
→ 今日概况

Section 2: Releases
→ 版本发布

Section 3: Project Progress
→ 项目进展

Section 4: Community Hot Topics
→ 社区热点话题

Section 5: Bugs & Stability
→ Bug 与稳定性

Section 6: Feature Requests & Roadmap Signals
→ 功能需求与路线图信号

Section 7: User Feedback Summary
→ 用户反馈摘要

Section 8: Backlog Watch
→ 积压事项追踪

Let me translate the full content now.
</think>


# QwenPaw 项目摘要 — 2026-12-09

## 1. 今日概况

QwenPaw 今日保持较高开发活跃度，过去 24 小时内有 24 个 issue 和 50 个 PR 更新，但未发布新版本。项目呈现多线并进的态势：关键 bug（Transcript 膨胀、数据丢失场景）持续吸引关注，同时本地模型支持（GPU 控制、MLX 集成）功能正通过分阶段 PR 推进。社区贡献活跃，有两位首次贡献者提交了 PR。Bug 队列以数据完整性和边界情况可靠性为主，表明项目正在向稳定性打磨阶段演进。

## 2. 版本发布

**今日无新版本发布。** 项目目前处于 beta 阶段（issue #9136 中提及 v2.3.1-beta.3），正积极开发下一个稳定版本。

## 3. 项目进展

### 已合并/关闭的 PR（过去 24 小时共 10 个）

| PR | 标题 | 影响范围 |
|----|------|----------|
| [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) | fix(media): 明确省略媒体说明并保留高长图截图 | **高** — 修复 #8629；解决媒体被剥离时仍显示误导性"Image loaded"文字的问题，保留高长图截图 |
| [#9164](https://github.com/agentscope-ai/QwenPaw/pull/9164) | fix(markdown): 在 CJK 强调修复过程中保留块引用中的 fenced code | 修复 #9163；防止代码示例中的标点符号被错误修改 |
| [#9162](https://github.com/agentscope-ai/QwenPaw/pull/9162) | fix(inbox): 读取错误时保留历史记录 | 修复 #9156；防止临时 I/O 故障导致收件箱内容被清空 |
| [#9159](https://github.com/agentscope-ai/QwenPaw/pull/9159) | fix(chats): 恢复遗留迁移并统一离线清理逻辑 | 修复被屏蔽对话的迁移恢复问题 |
| [#9161](https://github.com/agentscope-ai/QwenPaw/pull/9161) | fix(providers): 添加 GLM-5.3/5.4 上下文窗口并更新 Zhipu 目录 | 为 GLM-5.3/5.4 模型添加正确的上下文窗口配置 |
| [#9158](https://github.com/agentscope-ai/QwenPaw/pull/9158) | feat(providers): 将 qwen4-max 添加到打包的 DashScope 目录 | 新增最新 Qwen 旗舰模型，支持思维强度控制 |

### 活跃开发中的 PR（值得关注的 Open PR）

| PR | 标题 | 范围 | 状态 |
|----|------|------|------|
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | feat(local-models): 添加 llama.cpp GPU 控制和运行时自动更新 | 核心功能 | **优先级** — 本地模型功能三段式 PR 第一部分 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | feat(local-models): 添加托管 MLX 引擎和运行时自动更新 | 核心功能 | 堆叠在 #8649 之上 |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | feat(console): 添加本地引擎、GPU 和自动更新控制 | 控制台 UI | 堆叠在 #8647 之上 |
| [#8804](https://github.com/agentscope-ai/QwenPaw/pull/8804) | perf(startup): 加速启动后首次对话回复 | 性能 | 活跃中 — 延迟 SDK 导入，优化启动序列 |
| [#8012](https://github.com/agentscope-ai/QwenPaw/pull/8012) | fix(telegram): 在 HTML 中将每个 fenced code 块渲染为代码 | 频道集成 | Telegram markdown 渲染修复 |
| [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) | fix(providers): 在 OpenAI 兼容模型的发现逻辑中识别 max_input_tokens | Providers | 统一跨 Provider 类型的发现逻辑 |

## 4. 社区热点话题

### 讨论最多的 Issue（按评论数排序）

**1. #7850 — Driver Card 策略更新丢失**（6 条评论）
- **严重程度：** 高 — `DriverManager.reload_driver()` 中的竞态条件导致并发策略写入被覆盖
- **根本原因：** 读取和写入之间存在 handler 构建步骤的读-改-写循环
- **链接：** https://github.com/agentscope-ai/QwenPaw/issues/7850

**2. #9061 — Transcript 存储膨胀 30 倍**（4 条评论）
- **严重程度：** 严重 — 遗留 203 MB 的 history.db 在切换为每聊记录 Transcript 存储后膨胀至 6.0 GB
- **用户影响：** 长期运行实例在升级到 2.3.1-beta.2 后存储空间大幅增长
- **链接：** https://github.com/agentscope-ai/QwenPaw/issues/9061

**3. #8629 — 历史超大图片被重新发送**（4 条评论）
- **严重程度：** 中 — 媒体剥离相关问题，重试时仍显示误导性文字
- **状态：** PR #8934 已部分解决（今日已关闭）
- **链接：** https://github.com/agentscope-ai/QwenPaw/issues/8629

**4. #8359 — Docker 运行时 Readiness Probe 失败**（3 条评论）
- **严重程度：** 高 — 容器内 Hub 因 readiness probe 硬编码 127.0.0.1 而失败
- **背景：** 影响维护者推荐的嵌套容器部署场景
- **链接：** https://github.com/agentscope-ai/QwenPaw/issues/8359

**5. #8893 — 控制台模型设置无 Agent Scope**（3 条评论）
- **严重程度：** 中 — Agent 卡片快捷方式打开全局模型页面，无法配置单一 Agent
- **链接：** https://github.com/agentscope-ai/QwenPaw/issues/8893

### 功能需求趋势

**#9143 — QwenPaw 运行时的远程工具执行** 反映了企业用户的需求：
- 将 Agent 运行时与工具执行环境分离
- 在标准运行时和 Hub 托管运行时之间共享远程工具能力
- 该功能已在企业版 Platform 中实现，正寻求上游集成

**#9134 — 多 Chat Agent** 请求在单个请求中并行调用 Agent，涉及 Core、Console 和 Channels。

## 5. Bug 与稳定性

### 严重 Bug（数据丢失/损坏风险）

| Issue | 描述 | 严重程度 | 已有修复？ |
|-------|------|----------|------------|
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | 升级后 Transcript 存储膨胀 30 倍 | **严重** | 无 |
| [#9156](https://github.com/agentscope-ai/QwenPaw/issues/9156) | 读取失败后收件箱更新导致历史记录丢失 | **严重** | PR #9162 |
| [#7850](https://github.com/agentscope-ai/QwenPaw/issues/7850) | 并发重载导致 Driver Card 策略被覆盖 | **高** | 无 |
| [#9139](https://github.com/agentscope-ai/QwenPaw/issues/9139) | 临时读取错误导致关闭时 token 用量历史被清除 | **高** | 无 |
| [#9137](https://github.com/agentscope-ai/QwenPaw/issues/9137) | 频道投递失败后后续请求被丢弃 | **高** | 无 |

### 中等严重程度 Bug

| Issue | 描述 | 已有修复？ |
|-------|------|------------|
| [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) | Windows 11 上操作系统版本检测逻辑失败 | 无 |
| [#9163](https://github.com/agentscope-ai/QwenPaw/issues/9163) | CJK 强调归一化破坏块引用中的代码 | PR #9164 |
| [#9150](https://github.com/agentscope-ai/QwenPaw/issues/9150) | read_file 将尾部换行符计为额外一行 | 无 |
| [#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148) | 重新截断工具结果时跳过截断行剩余内容 | 无 |
| [#9140](https://github.com/agentscope-ai/QwenPaw/issues/9140) | 已取消的预调度调用仍消耗配额 | 无 |
| [#8359](https://github.com/agentscope-ai/QwenPaw/issues/8359) | Docker readiness probe 硬编码 127.0.0.1 | 无 |
| [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076) | Linux 浏览器检测将非浏览器错误识别为 Chromium | 无 |

### 回归模式

用户 @0204zll 今日提交了 8 个相关 issue（#9135–#9140、#9156、#9136），涵盖后端边界情况：
- 已取消操作的资源清理
- 临时故障处理
- 调度器状态一致性
- SQLite 连接管理

这表明系统性测试正在挖掘事务/状态边界问题。

## 6. 功能需求与路线图信号

### 近期可能纳入的功能

| 需求 | 描述 | 依据 |
|------|------|------|
| **本地模型 GPU 控制** | llama.cpp 的 GPU 分配和运行时自动更新 | 3 段式 PR（#8649/#8647/#8648）正在积极 review 中 |
| **Qwen4-Max 支持** | 内置目录中新增最新 Qwen 旗舰模型 | PR #9158 已提交 |
| **启动性能优化** | 加快启动后首次对话回复速度 | PR #8804 包含多个优化提交 |
| **GLM-5.3/5.4 支持** | 更新 Zhipu 上下文窗口 | PR #9161 已提交 |

### 社区请求的功能

| 需求 | 描述 | 可能性 |
|------|------|--------|
| **#9143 — 远程工具执行** | 企业模式寻求上游合并 | 中 — 有企业实践先例 |
| **#9134 — 多 Chat Agent** | 并行 Agent 调用 | 中 — 影响核心架构 |
| **#9144 — 文档更新** | 文档问题已提交，细节待定 | 高 — 投入较低 |

## 7. 用户反馈摘要

### 痛点

1. **存储膨胀焦虑：** 长期运行实例用户反映升级后存储增长 30 倍（#9061），造成迁移犹豫。单聊达到 5.7 GB 令人担忧。

2. **数据丢失恐惧：** 多个边界情况中，临时故障导致永久性数据丢失（收件箱 #9156、用量历史 #9139、孤立轮次 #9136），侵蚀用户信任。

3. **部署复杂度：** Docker-in-Docker 场景开箱即失败（#8359），影响遵循推荐部署模式的用户。

4. **Linux 浏览器集成：** Linux 上默认浏览器检测误触发（#9076），导致受影响用户完全无法使用浏览器工具。

5. **工具卡片 UI 抖动：** 执行多个命令时卡片高度明显跳动（#9063），批量操作时用户体验不佳。

### 积极信号

- 企业功能需求（#9143）表明已进入生产级使用场景，需要高级能力
- 多位首次贡献者（#9162、#8012）表明新手引导工作有成效
- PR #8934 一次性解决两个相关问题，说明开发工作有协调性

## 8. 积压事项追踪

### 长期未回复的严重 Issue

| Issue | 时长 | 状态 | 关注点 |
|-------|------|------|--------|
| [#7850](https://github.com/agentscope-ai/QwenPaw/issues/7850) | 约 82 天（自 2026-09-18 起） | Open | Driver 策略竞态条件；6 条评论但无修复 PR |
| [#8058](https://github.com/agentscope-ai/QwenPaw/issues/8058) | 约 70 天（自 2026-09-30 起） | Closed | 曾阻塞自定义 OpenAI 兼容 Provider |
| [#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629) | 约 31 天（自 2026-11-08 起） | Closed | 媒体剥离 UX 问题（通过 #8934 已解决） |

### 需要维护者回复的 Issue

| Issue | 时长 | 类型 | 所需 |
|-------|------|------|------|
| [#8359](https://github.com/agentscope-ai/QwenPaw/issues/8359) | 约 49 天 | Bug | 嵌套容器的 Docker 网络修复 |
| [#8893](https://github.com/agentscope-ai/QwenPaw/issues/8893) | 约 14 天 | UX Bug | 控制台模型作用域说明 |
| [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) | 约 1 天 | Feature | 维护者对远程工具执行架构的态度 |

### 停滞的 PR

| PR | 时长 | 状态 | 阻塞原因 |
|----|------|------|----------|
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | 约 30 天 | Open | 待 review/批准 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | 约 30 天 | Open | 堆叠在 #8649 之上 |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | 约 30 天 | Open | 堆叠在 #8647 之上 |

---

*摘要基于 2026-12-09 当日 QwenPaw（agentscope-ai/QwenPaw）GitHub 活动数据生成*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this English technical report about ZeroClaw project into Simplified Chinese. Let me translate it carefully, following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in original form
5. Use natural technical Chinese register

Let me translate section by section:

**Title and Overview**
- "ZeroClaw Project Digest — 2026-12-09" → "ZeroClaw 项目摘要 — 2026-12-09"
- "Today's Overview" → "今日概览"
- High development velocity → 保持高开发速度
- "The project is actively addressing technical debt through..." → 项目正积极通过...解决技术债务

Let me be careful with technical terms:
- "technical debt" → 技术债务
- "memory backend" → 记忆后端
- "backport" → 回移植/移植回旧版本
- "enterprise" → 企业级
- "context window" → 上下文窗口
- "turn" → 轮次（对话轮次）
- "SOP" → SOP（保持不变或翻译为标准操作流程）
- "OIDC" → OIDC（保持）
- "SSRF" → SSRF（保持）
- "GHSA" → GHSA（保持）

Let me translate the whole document now.
</think>


# ZeroClaw 项目摘要 — 2026-12-09

## 1. 今日概览

ZeroClaw 在过去 24 小时内保持高强度的开发节奏，共更新了 33 个 issue 和 50 个 pull request。项目正积极通过 Lucid 记忆后端退役工作解决技术债务，同时并行推进关键安全修复向 v0.9.1 的回移植工作。社区参与度持续高涨，尤其在身份访问控制和上下文管理配置方面。团队还在文档完善和仪表盘增强方面取得进展。

---

## 2. 版本发布

**今日无新版本发布。**

v0.9.1 补丁版本正处于发布前准备阶段，多个回移植 PR（#13157、#13158、#13160）正以此版本为目标。

---

## 3. 项目进展

### 已合并/关闭的 PR（共 21 个）

| PR | 标题 | 影响 |
|----|------|------|
| [#12838](https://github.com/zeroclaw-labs/zeroclaw/pull/12838) | test(runtime): pin per-path turn assembly behaviour | 为即将进行的轮次路径重构添加测试覆盖 |
| [#12986](https://github.com/zeroclaw-labs/zeroclaw/pull/12986) | feat(gateway): OIDC refresh-grant hand-off groundwork | 运营商管理凭证的身份访问基础 |
| [#13153](https://github.com/zeroclaw-labs/zeroclaw/issues/13153) | Update yanked Serde crates to 1.0.230 | 解决因 yanked 依赖导致的安全任务失败 |

### 推进中的开放 PR

- **[#13174](https://github.com/zeroclaw-labs/zeroclaw/pull/13174)** — Dashboard 对话主题标题（XL，gateway 功能）
- **[#12882](https://github.com/zeroclaw-labs/zeroclaw/pull/12882)** — Web fetch 来源规则（risk:high，XL）
- **[#13135](https://github.com/zeroclaw-labs/zeroclaw/pull/13135)** — 跟踪 web_fetch 重定向到其他主机（risk:high，需作者操作）
- **[#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038)** — 上下文窗口填满时压缩旧轮次（risk:high，XL）
- **[#12521](https://github.com/zeroclaw-labs/zeroclaw/pull/12521)** — 退役 Lucid 记忆后端（破坏性变更，XL）
- **[#13160](https://github.com/zeroclaw-labs/zeroclaw/pull/13160)** — 将 Lucid 退役回移植到 v0.9.1
- **[#13157](https://github.com/zeroclaw-labs/zeroclaw/pull/13157)** — 将 wasmtime/serde 等修复回移植到 v0.9.1
- **[#13158](https://github.com/zeroclaw-labs/zeroclaw/pull/13158)** — 将 GHSA-c465-588p-7gpc shell 路径修复回移植到 v0.9.1
- **[#13176](https://github.com/zeroclaw-labs/zeroclaw/pull/13176)** — 为懒加载资源保留 gateway prefix（dashboard 修复）
- **[#13143](https://github.com/zeroclaw-labs/zeroclaw/pull/13143)** — 补充 cron jobs、SOP cap、inert context keys 文档
- **[#13144](https://github.com/zeroclaw-labs/zeroclaw/pull/13144)** — 补充 history_pruning inert keys 配置文档

### 仍在推进的 Goal V1 提案

- **[#11878](https://github.com/zeroclaw-labs/zeroclaw/pull/11878)** — 持久化任务生命周期基础（提案 1/12）
- **[#11879](https://github.com/zeroclaw-labs/zeroclaw/pull/11879)** — Goal 配置与命令语法（提案 2/12）
- **[#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407)** — 持久化会话提示附件

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

**#12422 — RFC：运营商管理服务凭证的受限使用** *(19 条评论)*
📎 https://github.com/zeroclaw-labs/zeroclaw/issues/12422

CastelloBrancoTecnologia 提出的安全专项 RFC，请求实现代理任务对服务的授权能力，同时不向模型暴露底层凭证。这解决了一个重要的企业级安全问题——运营商需要细粒度的凭证委托，但不能暴露给模型。

**#10781 — 移除或实现 inert context/history 配置项** *(7 条评论)*
📎 https://github.com/zeroclaw-labs/zeroclaw/issues/10781

danieliyahu1 指出 v0.8.5 中多个已接受生效的配置项（`context_compression.*`、`history_pruning.keep_recent`、`collapse_tool_results`、`keep_tool_context_turns`）实际上是无效的，造成用户困惑。文档修复（#13144）和书籍更新（#13143）正在进行中。

**#9644 — 退役 Lucid 记忆后端** *(6 条评论)*
📎 https://github.com/zeroclaw-labs/zeroclaw/issues/9644

JordanTheJet 记录了 Lucid 封装 SQLite store 且每次操作都运行外部 `lucid` 命令，导致不必要的开销。PR #12521 实现了退役计划，并自动迁移到 SQLite。

**#7762 — Cron 文档缺失** *(5 条评论)*
📎 https://github.com/zeroclaw-labs/zeroclaw/issues/7762

touhidurrr 报告 cron 文档完全缺失，且无法为每个 cron job 指定模型。PR #13143 已补充 `agents/scheduled-jobs.md`。

### 社区深层需求

1. **企业级安全控制** — 多个 RFC 和安全修复（shell policy、OIDC、SSRF）表明企业级采用趋势明显
2. **文档同步** — 用户期望配置选项能按文档所述工作；无效配置项侵蚀信任
3. **记忆后端简化** — Lucid 后端的复杂性促使其退役
4. **上下文管理** — 需要上下文窗口填满时的轮次压缩（#12038）

---

## 5. Bug 与稳定性

### S0 严重级别 — 数据丢失 / 安全风险

| Issue | 标题 | 状态 |
|-------|------|------|
| [#12514](https://github.com/zeroclaw-labs/zeroclaw/issues/12514) | supervised SOP 在步骤 1 的 decide 问题回答为"否"时仍要求审批 | CLOSED |

### S2 严重级别 — 降级行为

| Issue | 标题 | 修复 PR |
|-------|------|---------|
| [#10114](https://github.com/zeroclaw-labs/zeroclaw/issues/10114) | max_tool_result_chars 固定为 50,000，与上下文窗口无关 | — |
| [#9902](https://github.com/zeroclaw-labs/zeroclaw/issues/9902) | sop.max_concurrent_total 静默覆盖各 SOP 的 max_concurrent | — |
| [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) | channel breadcrumb 记录在 trim marker 变更后仍保持 true | — |
| [#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) | 达到 max_tool_iterations 的 channel turn 仍保留重复的 preamble | CLOSED |
| [#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) | V2 配置使用 [channels_config] 后迁移时丢失 channels | — |
| [#13175](https://github.com/zeroclaw-labs/zeroclaw/issues/13175) | Dashboard 懒加载资源遗漏 gateway.path_prefix | [#13176](https://github.com/zeroclaw-labs/zeroclaw/pull/13176) |
| [#12139](https://github.com/zeroclaw-labs/zeroclaw/issues/12139) | default forbidden_paths 遗漏 macOS Keychains、dotfiles | CLOSED |
| [#13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094) | Tool schema 清理在 anyOf/oneOf 旁边丢失约束 | CLOSED |
| [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | config migrate 保留 channels 和 channels_config 两者 | CLOSED |
| [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) | openclaw 迁移将 memory 导入到 'default' agent | — |

### S3 严重级别 — 次要问题

| Issue | 标题 | 修复 PR |
|-------|------|---------|
| [#13170](https://github.com/zeroclaw-labs/zeroclaw/issues/13170) | sop_workshop 拒绝/隔离可能覆盖已应用的 SOP | [#13171](https://github.com/zeroclaw-labs/zeroclaw/pull/13171) |
| [#13166](https://github.com/zeroclaw-labs/zeroclaw/issues/13166) | SOP 审批超时取消被报告为已完成运行 | — |
| [#13168](https://github.com/zeroclaw-labs/zeroclaw/issues/13168) | paced channel 接收者在超时后仍保持"进行中" | — |
| [#11817](https://github.com/zeroclaw-labs/zeroclaw/issues/11817) | strict signature_mode 将未签名包报告为未安装 | CLOSED |
| [#11358](https://github.com/zeroclaw-labs/zeroclaw/issues/11358) | plugin migrate 移动包时不带锁 | CLOSED |

### 安全修复

- **[GHSA-c465-588p-7gpc](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-c465-588p-7gpc)** — Shell 路径修复通过 [#13158](https://github.com/zeroclaw-labs/zeroclaw/pull/13158) 回移植到 v0.9.1

---

## 6. 功能请求与路线图信号

### 高优先级功能请求

| Issue | 标题 | 信号 |
|-------|------|------|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | RFC：运营商管理服务凭证的受限使用 | 企业级需求，身份访问领域 |
| [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) | 上下文填满时压缩旧轮次 | 长期请求的上下文压缩功能 |
| [#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) | 为对话显示主题摘要 | Dashboard UX 改进 |
| [#12480](https://github.com/zeroclaw-labs/zeroclaw/issues/12480) | 设定默认 web 搜索提供方 | 隐私/UX 关注点 |
| [#6810](https://github.com/zeroclaw-labs/zeroclaw/issues/6810) | 添加功能与支持矩阵 | 文档缺口 |
| [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | 支持 Azure OpenAI 的身份认证 | Azure 企业级需求 |

### 路线图相关工作

- **Goal V1 提案**（#11878、#11879、#10407）表明持久化任务执行是主要路线图方向
- **Lucid 记忆后端退役** 表明简化趋势
- **会话提示附件**（#10407）实现持久化上下文

### 近期可能新增的功能

1. 上下文窗口填满时的轮次压缩（PR #12038，risk:high）
2. Dashboard 对话主题标签（PR #13174）
3. Cron 文档与调度器功能（PR #13143）
4. Web fetch 来源规则（PR #12882，risk:high）

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 |
|------|------|
| **配置迁移失败** | #13152、#12944 — 用户报告迁移时配置文件丢失 channel 定义 |
| **无效配置项** | #10781、#12396 — 用户设置配置项后没有预期的行为 |
| **文档缺口** | #7762 — cron 文档完全缺失；#6810 — 无功能矩阵 |
| **Shell 策略不透明** | #11799 — 拒绝时未说明原因；运营商希望有提示 |
| **记忆后端困惑** | #9644 — Lucid 比 SQLite 多出开销却没有收益 |

### 正面信号

- 功能矩阵刷新（#13173）解决了长期存在的文档请求
- Cron 文档补充（#13143）填补了一年前的空白
- 安全修复回移植到 v0.9.1 表明对稳定版本发布的承诺
- 多个 SOP 相关修复表明 supervised 工作流采用增长

---

## 8. 待办事项监控

### 需要维护者关注的 Issue

| Issue | 标题 | 存在时间 | 评论数 | 备注 |
|-------|------|----------|--------|------|
| [#9644](https://github.com/zeroclaw-labs/zeroclaw/issues/9644) | 退役 Lucid 记忆后端 | 约 4 个月 | 6 | PR #12521 已合并；v0.9.1 回移植待处理 |
| [#7762](https://github.com/zeroclaw-labs/zeroclaw/issues/7762) | Cron 文档缺失 | 约 6 个月 | 5 | PR #13143 已补充文档；模型选择仍开放 |
| [#10114](https://github.com/zeroclaw-labs/zeroclaw/issues/10114) | max_tool_result_chars 与上下文窗口无关 | 约 4 个月 | 3 | 优先级 P1，尚无修复 PR |
| [#9902](https://github.com/zeroclaw-labs/zeroclaw/issues/9902) | sop.max_concurrent_total 未文档化 | 约 4 个月 | 2 | 优先级 P1，尚无修复 PR |
| [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | Azure OpenAI 身份认证 | 约 6 个月 | 3 | 状态：accepted，尚无 PR |

### 待审查的 PR

| PR | 标题 | 风险 | 规模 | 阻塞项 |
|----|-------|------|------|--------|
| [#12882](https://github.com/zeroclaw-labs/zeroclaw/pull/12882) | Web fetch 来源规则 | high | XL | 需作者操作 |
| [#13135](https://github.com/zeroclaw-labs/zeroclaw/pull/13135) | 跟踪 web_fetch 重定向 | high | L | 需作者操作 |
| [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) | 压缩旧轮次 | high | XL | 需维护者审查 |
| [#11878](https://github.com/zeroclaw-labs/zeroclaw/pull/11878) | Goal V1 持久化任务生命周期 | high | XL | 长期推进中，活跃开发 |
| [#11879](https://github.com/zeroclaw-labs/zeroclaw/pull/11879) | Goal V1 配置语法 | high | XL | 长期推进中，活跃开发 |

---

*摘要基于 ZeroClaw（zeroclaw-labs/zeroclaw）GitHub 数据生成，时间范围：2026-12-09*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*