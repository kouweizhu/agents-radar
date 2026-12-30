# OpenClaw 生态日报 2026-12-30

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-30 02:57 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate it while:
1. Preserving the Markdown structure exactly
2. Using natural technical Chinese
3. Keeping URLs, references, code, and identifiers in their original form
4. Not translating project names, repository slugs, etc.

Let me translate section by section, using natural Chinese technical terminology.

Key translations I need to consider:
- "Release Notes" → "版本说明" or "发布说明"
- "Digest" → "项目摘要" or "项目速览"
- "Overview" → "概览"
- "Active Development" → "活跃开发" or "开发进展"
- "Community Hot Topics" → "社区热点"
- "Bugs & Stability" → "缺陷与稳定性"
- "Feature Requests" → "功能请求" or "功能建议"
- "User Feedback Summary" → "用户反馈摘要"
- "Backlog Watch" → "积压工作关注" or "待办事项关注"
- "Pain Points" → "痛点"
- "Satisfaction Signals" → "正面信号" or "满意度信号"
- "Maintenance Debt" → "维护债务"
- "Priority" → "优先级"
- "Status" → "状态"
- "Metrics" → "指标"
- "Title" → "标题"
- "Area" → "领域"
- "Key Theme" → "关键主题"
- "Impact" → "影响"
- "Category" → "类别"
- "Signals" → "信号" or "迹象"
- "Regression" → "回归"
- "blockers" → "阻塞因素"

Let me translate this carefully while maintaining the structure.
</think>


# OpenClaw 项目摘要 — 2026年12月30日

## 1. 今日概览

OpenClaw 保持高活跃度，过去24小时内有 **500 个 issue 和 500 个 pull request** 更新。当前有 288 个 open issue 和 305 个 open PR 待审查，项目的积压处理工作持续进行。最新版本 **v2026.12.23** 包含了来自 69 位贡献者的 209 次提交和 183 个 PR 的合并，表明项目保持着快速的迭代节奏。当前维护者的主要精力集中在若干 P0/P1 级别的缺陷上——尤其是会话管理、内存管理和安全相关的问题——同时，agents、channels 和平台集成等功能的开发也在推进。

---

## 2. 发布动态

### v2026.12.23 已发布

**版本说明：** [https://docs.openclaw.ai/releases/2026.12.23](https://docs.openclaw.ai/releases/2026.12.23)

| 指标 | 数值 |
|--------|-------|
| 提交数 | 209 |
| 合并的 Pull Request | 183 |
| 贡献者 | 69 |

此版本延续了月度发布节奏，重点关注稳定性改进和性能优化。建议用户查阅完整更新日志以了解详细的行为变更。

---

## 3. 开发进展

### 活跃中的 PR

| PR | 标题 | 领域 | 优先级 | 状态 |
|----|-------|------|----------|--------|
| [#235806](https://github.com/openclaw/openclaw/pull/235806) | fix(exec): renew older saved command approvals on macOS/Linux | 安全 | P1 | ⏳ 等待作者 |
| [#234273](https://github.com/openclaw/openclaw/pull/234273) | fix: keep subagent waiting on background command when fetching file | Gateway/Agents | P1 | 📣 需要验证 |
| [#235985](https://github.com/openclaw/openclaw/pull/235985) | fix: keep sub-agent's private result out of automation messages | 安全 | P1 | Open |
| [#235020](https://github.com/openclaw/openclaw/pull/235020) | fix(gateway): keep SQLite locks when checking/reading files | Gateway | P1 | ⏳ 等待作者 |
| [#232287](https://github.com/openclaw/openclaw/pull/232287) | fix: long chats wait minutes for memory flush before compaction | Agents | P2 | 👀 待维护者处理 |
| [#233652](https://github.com/openclaw/openclaw/pull/233652) | fix(codex): enforce sandbox read policy on directory listings | 安全 | P1 | ⏳ 等待作者 |
| [#233850](https://github.com/openclaw/openclaw/pull/233850) | feat: make channel/provider timeout defaults configurable | 扩展 | P2 | Open |
| [#129388](https://github.com/openclaw/openclaw/pull/129388) | feat(continuation): context-pressure-aware continuation | Agents | P2 | 📣 需要验证 |
| [#233763](https://github.com/openclaw/openclaw/pull/233763) | fix(agents): keep rejected input out of transient retry signals | Agents | P2 | ⏳ 等待作者 |
| [#233745](https://github.com/openclaw/openclaw/pull/233745) | chore(deps): bump actions group with 11 updates | 依赖项 | P2 | Open |

**今日合并的重构：**
- [#235990](https://github.com/openclaw/openclaw/pull/235990) — QA Lab 性能优化：611 场景基准测试中，结果搜索渲染从 2.46ms 降至 0.70ms
- [#235986](https://github.com/openclaw/openclaw/pull/235986) — OpenCode 活动检查现在只需读取一次会话文本（1,000 条消息导出耗时从 1.006ms 降至 0.319ms）
- [#235987](https://github.com/openclaw/openclaw/pull/235987) — Gateway 后台压缩检查间隔从 16 分钟缩短至 5 分钟

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| # | 标题 | 评论数 | 严重级别 | 核心问题 |
|---|-------|----------|----------|-----------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大型会话的上下文读取在应用模型上下文限制前会扫描完整对话记录 | 47 | P1 | 大型 Telegram 会话（231K 事件）性能回退 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update 使 Gateway 停止约19分钟无法激活 | 32 | P2 | 更新/安装回退，主机空闲停机时间 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载在 Gateway 主线程上反复拷贝每个包（2.5–11.7秒卡顿） | 25 | P1 | 插件注册表性能，主线程阻塞 |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | 2026.11.5 beta 拒绝已废弃的 agents.defaults.heartbeat（P0） | 22 | P0 | Beta 升级阻塞器，心跳配置 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | 任务台账未记录委托 ACP 运行的 token/费用 | 22 | P2 | 成本归因缺口（父 $0.04 vs 子 $14.14） |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Cron 任务无法结束：无 --until/--max-runs，无累积计数器 | 21 | P3 | 调度器缺少结束条件 |
| [#156571](https://github.com/openclaw/openclaw/issues/156571) | model-catalog worker 每分钟泄漏 1-3 GB 磁盘空间 | 16 | P1 | tmp 目录磁盘空间泄漏 |

### 评论最多的 PR（按评审关注度排序）

| # | 标题 | 优先级 | 核心问题 |
|---|-------|----------|-----------|
| [#233850](https://github.com/openclaw/openclaw/pull/233850) | 使 channel/provider 超时默认值可配置 | P2 | 跨通道可配置性 |
| [#235806](https://github.com/openclaw/openclaw/pull/235806) | 续期较旧保存的命令授权（macOS/Linux） | P1 | 安全加固 |
| [#234273](https://github.com/openclaw/openclaw/pull/234273) | 保持子 agent 在后台命令执行时等待 | P1 | 子 agent 状态管理 |

### 潜在需求分析

1. **会话可扩展性**：#185111、#209573、#216716 都涉及无限制的对话记录增长——运行长时间会话的用户需要更好的内存管理和压缩策略。
2. **插件性能**：#211588 和 #156571 揭示了插件系统效率问题，导致严重卡顿和磁盘泄漏。
3. **更新可靠性**：#181662、#164800、#197910 显示更新/安装失败在多个平台（npm、macOS APFS）反复出现。
4. **安全加固**：#235806、#235985、#233652 表明命令执行和沙箱策略的安全改进工作持续进行。

---

## 5. 缺陷与稳定性

### P0 问题（严重 — 发布阻塞）

| # | 标题 | 影响 | 状态 |
|---|-------|--------|----------|
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | 2026.11.5 beta 拒绝已废弃的 agents.defaults.heartbeat | 用户体验发布阻塞 | Open，等待维护者 |
| [#173204](https://github.com/openclaw/openclaw/issues/173204) | 控制台"添加 agent"按钮在 2026.10.3 上无限旋转 | 用户体验发布阻塞 | Open，等待维护者 |
| [#152252](https://github.com/openclaw/openclaw/issues/152252) | 配置写入时间戳导致 Gateway 硬失败（退出码 78） | 崩溃循环 | Open，批量提交 |
| [#228040](https://github.com/openclaw/openclaw/issues/228040) | macOS 应用 Reload 无法清除 WKWebView 缓存 | 崩溃/功能受阻 | Open |

### P1 问题（高优先级）

| # | 标题 | 影响 | 类别 |
|---|-------|--------|----------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大型会话上下文读取扫描完整对话记录 | 用户体验摩擦 | 性能回退 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载阻塞 Gateway 主线程 2.5–11.7秒 | 崩溃循环 | 性能回退 |
| [#156571](https://github.com/openclaw/openclaw/issues/156571) | model-catalog worker 每分钟泄漏 1-3 GB | 磁盘空间 | 内存泄漏 |
| [#164979](https://github.com/openclaw/openclaw/issues/164979) | GPT-Live 呼出：被叫方问候语在开场白之前到达 | 消息丢失 | 语音通话 |
| [#142610](https://github.com/openclaw/openclaw/issues/142610) | 会议语音咨询始终以"Gateway is draining"失败 | 消息丢失 | 语音通话 |

### 报告的回归问题

| # | 标题 | 回归版本 | 状态 |
|---|-------|-----------------|----------|
| [#213334](https://github.com/openclaw/openclaw/issues/213334) | 更新所有权检测在 Windows npm→托管迁移时失败 | 可能为 2026.12.x | Open |
| [#208665](https://github.com/openclaw/openclaw/issues/208665) | CUA `computer` 工具在 provider 错误后被移除 | 近期变更 | Closed |
| [#197910](https://github.com/openclaw/openclaw/issues/197910) | macOS 更新修复在 APFS 重编号后失败，ENOENT | 2026.11.3 | Closed |

### 可用于修复严重缺陷的 PR

- [#232287](https://github.com/openclaw/openclaw/pull/232287) — 解决长对话内存刷新延迟（待审查）
- [#235020](https://github.com/openclaw/openclaw/pull/235020) — 保持文件检查期间的 SQLite 锁（P1，等待作者）

---

## 6. 功能请求与路线图信号

### 高票功能请求

| # | 标题 | 评论数 | 优先级 | 信号 |
|---|-------|----------|----------|---------|
| [#164965](https://github.com/openclaw/openclaw/issues/164965) | voice-call：呼叫语言设置支持 en-US 以外的语言 | 13 | P2 | 国际用户需要非英语 TTS/STT |
| [#162164](https://github.com/openclaw/openclaw/issues/162164) | iOS/macOS 上可选的个人身份标识 | 12 | P2 | 个人安装支持 |
| [#56349](https://github.com/openclaw/openclaw/issues/56349) | 不可绕过的出站策略强制执行 | 11 | P2 | 安全导向用户需要发送前保证 |
| [#232077](https://github.com/openclaw/openclaw/issues/232077) | deep_research 在 Codex 模型上返回 0 条结果 | 5 | P2 | 深度研究能力缺口 |

### 进行中的功能 PR

| # | 标题 | 影响 | 信号 |
|---|-------|--------|---------|
| [#233850](https://github.com/openclaw/openclaw/pull/233850) | 使 channel/provider 超时默认值可配置 | 跨平台 | 通用可配置性需求 |
| [#129388](https://github.com/openclaw/openclaw/pull/129388) | 上下文压力感知的延续机制 | Agents | 高级自动化用例 |
| [#235772](https://github.com/openclaw/openclaw/pull/235772) | 让 Antigravity 对话暂停直到辅助程序完成 | 用户体验 | 后台任务感知 |

### 路线图预测

基于 PR 活动和 issue 模式：
- **近期**：插件隔离增强（安全）、改进的会话压缩、可配置超时
- **中期**：国际语音支持、个人身份标识功能、更好的 cron 任务生命周期管理
- **长期**：统一的出站策略强制执行、高级委托成本追踪

---

## 7. 用户反馈摘要

### 痛点（反复出现的主题）

1. **更新/安装失败**：多名用户报告 19 分钟以上的更新卡顿（#181662）、Gateway 卡在"激活中"状态，以及 macOS 上 APFS 重命名和设备重命名问题。这些问题跨越多个版本和平台。

2. **会话性能退化**：长时间运行的会话（Telegram 私信 50K+ 条消息、79K+ 事件）导致：
   - 上下文快照读取需要 19-25 秒
   - 数据库写入持有 6-12 秒
   - Windows 上本地回合准备需要几分钟

3. **语音通话可靠性**：呼出（#164979）和会议咨询（#142610）语音功能都表现出竞态条件，音频完成或问候语到达顺序错乱。

4. **控制台问题**："添加 agent"挂起（#173204）、工作板显示"No cards match this view"但实际有数据（#206018）、Android 实时 Talk 忽略选定的对话（#183304）。

5. **插件系统开销**：agent 运行期间加载插件会在主线程上同步拷贝完整的依赖闭包，导致 2.5–11.7 秒的卡顿。

### 正面信号

- **深度研究工具**：PR #232077 显示正在修复 Codex 模型兼容性
- **安全加固**：多个安全相关 PR（#235806、#235985、#233652）表明命令执行和沙箱安全的持续投入
- **性能重构**：QA Lab 和 OpenCode 优化表明对开发者体验的关注

---

## 8. 积压关注

### 长期未回复的重要 Issue（超过30天无修复 PR）

| # | 标题 | 时长 | 优先级 | 阻塞因素 |
|---|-------|-----|----------|----------|
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | 任务台账未记录委托 ACP 运行的 token | 约4个月 | P2 | 需要产品决策，源复现 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Cron 任务无法结束：无结束条件 | 约4个月 | P3 | 需要产品决策 |
| [#155271](https://github.com/openclaw/openclaw/issues/155271) | 语音通话在实时告别音频完成前挂起 | 约3个月 | P2 | 关联 PR #137895 已修复；需要验证 |
| [#159799](https://github.com/openclaw/openclaw/issues/159799) | 字节上限历史水合滑动对话窗口 | 约3个月 | P2 | 等待维护者 |
| [#164800](https://github.com/openclaw/openclaw/issues/164800) | Gateway 停止后 Doctor 的托管更新卡住 | 约3个月 | P0 | 复杂恢复场景 |
| [#200060](https://github.com/openclaw/openclaw/issues/200060) | 流式自动化阻止协作式 gateway 挂起 | 约1.5个月 | P2 | 需要产品决策 |

### 等待维护者审查的 PR

| # | 标题 | 状态 | 时长 |
|---|-------|--------|-----|
| [#232287](https://github.com/openclaw/openclaw/pull/232287) | fix: long chats wait minutes for memory flush | 👀 待维护者处理 | 6天 |
| [#202589](https://github.com/openclaw/openclaw/pull/202589) | fix: preserve agent IDs in Doctor's session store | 👀 待维护者处理 | 约1个月 |

### 维护债务

- **SQLite 锁定**：#235020（P1）解决文件操作可能释放 SQLite fcntl 锁的关键问题——需要紧急审查
- **磁盘泄漏**：#156571（每分钟 1-3 GB 泄漏）自九月开放至今，需要维护者关注
- **配置迁移**：#152252 显示旧版 gateway 在新版配置键上硬失败——向后兼容性问题

---

*本摘要基于 OpenClaw GitHub 数据（github.com/openclaw/openclaw）生成于 2026年12月30日*

---

## 横向生态对比

<think>The user wants me to translate this entire technical report from English to Simplified Chinese. I need to:

1. Translate all the text content into Simplified Chinese
2. Preserve all markdown structure (headings, tables, lists, blockquotes, horizontal rules, etc.)
3. Keep URLs, issue/PR numbers, code references, version tags, project names, etc. in their original form
4. Use natural technical Chinese appropriate for a developer newsletter

Let me translate section by section carefully.

**Section 1: Ecosystem Overview**
"Personal AI Assistant" → 个人 AI 助手
"personal AI agent" → 个人 AI 智能体
"ecosystem" → 生态
"high-velocity maturation phase" → 高速成熟期
"active development" → 活跃开发
"strong community engagement" → 社区参与度高
"distinct positions" → 不同定位
"capability-maturity spectrum" → 能力成熟度谱系
"OpenClaw leads in..." → OpenClaw 凭借...领先
"largest contributor base" → 最大贡献者规模
"69 contributors" → 69 位贡献者
"ZeroClaw prioritizes" → ZeroClaw 侧重于
"security-first design" → 安全优先设计
"Hermes Agent demonstrates" → Hermes Agent 展现了
"rapid security iteration" → 快速安全迭代
"QwenPaw shows" → QwenPaw 呈现
"aggressive feature expansion" → 激进的功能扩展
"converging needs" → 共同需求
"diverges significantly" → 存在显著差异
"architectural philosophy" → 架构理念
"target user profiles" → 目标用户画像

**Section 2: Activity Comparison table headers**
"Activity Comparison" → 活跃度对比
"Issues Updated (24h)" → 过去 24 小时更新的 Issues


"PRs Updated (24h)" → 过去 24 小时更新的 PRs
"New Releases" → 新版本发布
"Open Issues" → 开放 Issues
"Open PRs" → 开放 PRs
"Health Score" → 健康度

Table notes:
"Notes:" → 注：
"OpenClaw's 500-issue/PR count reflects..." → OpenClaw 的 500 issue/PR 数量反映了...
"largest community and broadest scope" → 最大社区规模和最广范围
"Hermes at 50/50" → Hermes 的 50/50
"aggressive feature development" → 激进的功能开发
"Strong security focus" → 强调安全性
"Active security focus, Goal Mode development" → 安全和目标模式并行发展
"Unknown/low" → 未知/低活跃度

Notes section:
"QwenPaw demonstrates the highest PR-to-issue ratio..." → QwenPaw 显示最高的 PR 与 issue 比率...
"indicating rapid feature expansion" → 表明快速功能扩展
"ZeroClaw shows balanced PR-to-issue ratio..." → ZeroClaw 显示平衡的 PR 与 issue 比率...
"Strong security focus" → 安全为重点
"IronClaw shows no activity..." → IronClaw 没有活动...
"Potentially archived, deprecated, or in maintenance-only mode" → 可能已归档、弃用或仅维护模式
"Hermes Agent and ZeroClaw both show concentrated security PR activity..." → Hermes Agent 和 ZeroClaw 都表现出集中的安全 PR 活动...

**Section 3: OpenClaw's Position**

"Advantages vs Peers" → 相对优势
"Comparison" → 对比

"Technical Approach Differences" → 技术路线差异

"OpenClaw" vs "Hermes" → OpenClaw 采用整体式单体架构，集成 channels；而 Hermes 采用更模块化的 agent-core 架构。OpenClaw 通过插件强调可扩展性，ZeroClaw 则强调基于 scoped credential 的安全设计。OpenClaw 面向自托管 server/gateway 部署，QwenPaw 则优先考虑桌面端体验和 Console 界面。OpenClaw 在公开 GitHub 上活跃维护，而 IronClaw 近期无活动。

Community Size Comparison → 社区规模对比

"Estimated Active Contributors" → 预估活跃贡献者
"Issue Comment Velocity" → Issue 评论活跃度
"Community Forum" → 社区论坛
"Official docs" → 官方文档
"GitHub + NousResearch" → GitHub + NousResearch
"GitHub + AgentScope" → GitHub + AgentScope
"GitHub + RFC process" → GitHub + RFC 流程

**Section 4: Shared Technical Focus Areas**

"Voice Capabilities" → 语音能力
"All Projects Mentioning" → 所有提及项目

Voice Focus Area → 语音重点领域
"Voice call race conditions" → 语音通话竞态条件
"language settings beyond en-US" → en-US 以外的语言设置
"realtime farewell audio timing" → 实时告别音频时序
"Browser-side microphone capture" → 浏览器端麦克风捕获
"native audio fast-path for voice notes" → 语音笔记原生音频快速路径
"STT detection awareness" → STT 检测感知

Real-time voice routing for PawLive → PawLive 实时语音路由
"full-duplex voice chat with agent handoffs" → 全双工语音聊天与智能体切换
"audio support flag fixes" → 音频支持标志修复
"No direct voice issues" → 无直接语音相关 issue

"Converging Need" → 共同需求
"All projects with voice features face..." → 所有具备语音功能的项目都面临...
"audio timing, streaming synchronization" → 音频时序、流式同步
"platform-specific microphone access" → 平台特定的麦克风访问
"cross-project pain point" → 跨项目痛点
"requiring shared architectural patterns" → 需要共享的架构模式

**Session Scalability & Compaction** → 会话扩展与压缩

"Large-session context reads scan full transcript" → 大会话上下文读取扫描完整会话记录
"19-25 second reads" → 19-25 秒读取时间
"Mobile transcript stops at compaction boundary" → 移动端会话记录在压缩边界停止
"pre-compaction history missing" → 压缩前的历史记录缺失
"Deferred Markdown renderer for empty chats" → 空聊天的延迟 Markdown 渲染
"optimization for large sessions" → 大会话优化
"Session transcript rewrites causing data loss" → 会话记录重写导致数据丢失
"under concurrent load" → 在并发负载下

**Converging Need** → 共同需求

All projects face similar challenges with voice features—timing inconsistencies, streaming sync issues, and platform-specific microphone access create architectural friction across the board. Session management shows related problems: large context reads scan entire transcripts (taking 19-25 seconds), mobile breaks at compaction boundaries, and concurrent loads cause data loss through transcript rewrites.

**Security Hardening** → 安全加固

Projects are converging on credential protection as a critical concern. Command approval renewal, sandbox policy enforcement, and subagent private result protection need careful handling. Credential masking is particularly aggressive—seven concurrent PRs tackle logs, HAR files, terminal output, and error text. ZeroClaw's scoped credentials RFC and shell tool argument bypass fixes address chat completions security bypasses. QwenPaw's config file migration and credential handling in provider management also require attention.

**Backup & Data Portability** → 备份与数据可移植性

npm update Gateway stalls when managed updates fail to repair properly. QwenPaw's backup system breaks when workspaces are included or model configs aren't restored, with chat deletion blocking the process entirely. Windows Desktop updates hang in multiple projects, while config file migration remains an ongoing challenge across the board.

All projects struggle with backup and restore reliability in production—data portability directly impacts user trust, so migration paths need thorough testing.

**Feature Focus Comparison** → 特性重点对比

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|--------------|---------|----------|
| **Primary Focus** | 全栈智能体平台 | 插件生态、渠道集成 | 安全与凭证管理 | 内存系统、语音输入 | 桌面 UX、提供商生态 | 语音功能、实时语音路由 | 自动化、文档检索 | — |
| **Secondary Focus** | 安全、凭证管理 | 内存系统、语音输入 | 桌面 UX、提供商生态 | 语音功能、实时语音路由 | 安全优先架构 | — |
| **Distinctive Capability** | 最广泛的平台支持（Telegram、微信、飞书、语音） | 激进式凭证掩蔽（7 个并发 PR） | 多 harness 切换、Maritaca/Qianwen 提供商 | 范围凭证 RFC、DocumentRag、RUSTSEC 建议 | — |

**Target Users** → 目标用户

| Project | Primary User | Use Case |
|---------|--------------|----------|
| **OpenClaw** | 自托管运营商、开发者 | 多渠道个人助手、企业部署 |
| **Hermes Agent** | 安全意识用户、开

发者 | 本地优先的个人 AI，隐私保护 | 桌面用户、中国市场 | 面向消费者的 AI 助手，提供商灵活性 | 安全团队、自动化工程师 | 结构化智能体工作流、凭证管理 | — |

**Technical Architecture Differences** → 技术架构差异

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|----------|----------|--------------|---------|----------|
| **Language** | Python（主要） | Python | Python | Rust + Python |
| **Architecture** | 模块化设计 | 微服务架构 | 插件系统 | 事件驱动 |
| **Deployment** | Kubernetes | Docker | Kubernetes | 云原生 |
| **Security Model** | 插件沙箱、命令审批 | 凭证掩蔽 | 配置迁移 | 范围凭证、沙箱 |
| **Storage** | SQLite、文件系统 | SQLite、内存提供商 | 会话存储 | SQLite + Rust 异步 |

**Community Momentum & Maturity** → 社区动力与成熟度

**Activity Tiers** → 活跃度层级

**Tier 1 — High Velocity / Major Project** → 第一梯队 — 高速 / 核心项目
**Tier 2 — Active Development / Growing** → 第二梯队 — 活跃开发 / 成长期
**Tier 3 — Inactive / Unknown** → 第三梯队 — 不活跃 / 未知

Monthly stable releases with established community support through docs and changelogs. Focus shifts from new features to P0/P1 bug fixes and backlog management. Canary releases enable rapid iteration on security—7 concurrent security PRs and active issue tracking show momentum. Feature velocity is high with XXXL PRs, new providers, and voice features in development. Goal Mode multi-slice rollout with cron extraction and security hardening cycle. One tier 3 project shows zero activity and requires investigation.

Rapid iteration is evident in tier 2 across all projects. Canary releases, multiple concurrent PRs, new provider integrations, voice features, and RFC-driven development all indicate growth. ZeroClaw's structured PR dependencies and IronClaw's inactivity suggest varying development approaches within the same tier.

**Maturity Indicators** → 成熟度指标

Mature: Established documentation, changelogs, stable APIs, and community support. Maturing: Security-first methodology with structured releases. Growing: Desktop UX, provider ecosystem, and feature velocity. Unknown/Inactive: Requires independent verification.

**Trend Signals** → 趋势信号

**For AI Agent Developers** → 面向 AI 智能体开发者

**Trend** → 趋势
**Evidence** → 证据
**Implication** → 影响

**Voice is a top priority** → 语音是首要优先级
**4/5 projects have active voice issues/PRs** → 5 个项目中有 4 个存在活跃的语音 issue/PR
**Invest in audio infrastructure, WebRTC patterns, platform-specific microphone handling** → 投资音频基础设施、WebRTC 模式、平台特定的麦克风处理

**Security is non-negotiable** → 安全是不可妥协的
**All projects with activity show security PRs** → 所有有活动的项目都有安全相关的 PR
**Credential masking, scoped permissions, sandbox isolation are baseline expectations** → 凭证掩蔽、范围权限、沙箱隔离是基本期望

**Session compaction is a hard problem** → 会话压缩是一个难题
**All projects report performance degradation with long sessions** → 所有项目都报告了长会话的性能下降
**Design for bounded memory from the start; compaction APIs should be first-class** → 从一开始就设计有界内存；压缩 API 应该是第一类的

**Backup/restore reliability is critical** → 备份/恢复可靠性是关键
**QwenPaw and OpenClaw both have active backup bugs** → QwenPaw 和 OpenClaw 都有活跃的备份 bug
**Data portability affects production trust; test migration paths thoroughly** → 数据可移植性影响生产信任；彻底测试迁移路径

**Provider ecosystem drives adoption** → 提供商生态推动采用
**QwenPaw adding Maritaca, Qianwen; OpenClaw plugin registry** → QwenPaw 新增 Maritaca、Qianwen；OpenClaw 插件注册表
**Modularity and provider abstraction increase platform value** → 模块性和提供商抽象增加平台价值

**Goal Mode / automation is emerging** → 目标模式/自动化正在兴起
**ZeroClaw Goal Mode V1, OpenClaw cron jobs, QwenPaw background tasks** → ZeroClaw 目标模式 V1、OpenClaw 定时任务、QwenPaw 后台任务
**Structured automation with quality gates is a differentiated capability** → 带质量门控的结构化自动化是一种差异化能力

**Industry Trends Extracted** → 提炼的行业趋势

1. **Desktop-first vs Server-first**: QwenPaw leads Desktop UX; OpenClaw leads server/gateway deployment. Both patterns are viable but require different architectural decisions.
2. **Rust adoption for performance**: ZeroClaw's Rust core suggests performance-critical components are increasingly being rewritten in Rust, even in Python-heavy ecosystems.
3. **Multi-account is a missing feature**: OpenClaw #15602 (17 👍), Hermes #15602 (17 👍) — both communities requesting multi-account support indicates this is a near-universal need.
4. **RFC-driven security architecture**: ZeroClaw's RFC #12422 with 32 comments shows security decisions benefit from structured community review.
5. **Windows parity gaps**: QwenPaw (#9545 subprocess hang), OpenClaw (#164800 update repair), Hermes (#119174 update hang) — all platforms struggle with Windows-specific behaviors.
6. **Provider lock-in mitigation**: QwenPaw's provider ecosystem expansion indicates users want portability across AI providers; OpenAI compatibility (#8550) is a specific high-demand signal.

**Value for Decision-Makers** → 面向决策者的价值

| Signal | Decision Value |
|--------|----------------|
| **OpenClaw's scale** | 最适合需要广度和社区支持的组织 |
| **Hermes' security focus** | 最适合隐私敏感型部署 |
| **QwenPaw's UX** | 最适合面向最终用户的桌面应用 |
| **ZeroClaw's architecture** | 最适合安全优先的自动化管道 |
| **IronClaw's inactivity** | 避免或在投入前调查 |

---

*Cross-project analysis synthesized from 2026-12-30 community digest data. IronClaw status requires independent verification due to inactivity.* → *跨项目分析综合自 2026-12-30 社区文摘数据。由于缺乏活动，IronClaw 状态需要独立核实。*

---

Now let me compile this into a coherent Chinese translation, paying careful attention to:
1. Natural technical Chinese register
2. Preserving all markdown structure exactly
3. Keeping all identifiers in original form
4. Consistent terminology throughout

Let me verify a few key translations:
- "agent" → 智能体 (more common in Chinese tech context than 代理)
- "channel" → 渠道 (standard term for messaging platforms)
- "gateway" → Gateway (technical term, keep as-is)
- "canary" → canary (release model term, keep as-is)
- "provider" → 提供商 (for AI model providers)
- "harness" → harness (technical term for testing/evaluation frameworks)
- "RFC" → RFC (keep as-is, widely used in Chinese)
- "RUSTSEC" → RUSTSEC (keep as-is)
- "DocumentRag" → DocumentRag (keep as-is)
- "Goal Mode" → Goal Mode (keep as-is in technical context)
- "PawLive" → PawLive (keep as-is)
- "Maritaca" → Maritaca (keep as-is)
- "Qianwen" → Qianwen (keep as-is)
- "STT" → STT (Speech-to-Text, keep as-is)
- "WebRTC" → WebRTC (keep as-is)
- "SQLite" → SQLite (keep as-is)

Let me also make sure table alignment rows are preserved:
```
| Project | Issues Updated (24h) | PRs Updated (24h) | New Releases | Open Issues | Open PRs | Health Score |
|---------|---------------------|-------------------|--------------|-------------|----------|--------------|
```
becomes
```
| 项目 | 过去 24 小时更新的 Issues | 过去 24 小时更新的 PRs | 新版本发布 | 开放 Issues | 开放 PRs | 健康度 |
|---------|---------------------|-------------------|--------------|-------------|----------|--------------|
```

And similarly for all other tables.

Let me finalize the translation now.
</think>


# 跨项目对比报告：个人 AI 智能体开源生态

## 1. 生态概览

截至 2026 年底，个人 AI 助手与智能体开源生态正处于**高速成熟期**。所有追踪的项目均呈现活跃开发态势，社区参与度高，但各自的定位在能力成熟度谱系上差异显著。OpenClaw 凭借 69 位贡献者（最新版本数据）在规模和贡献者数量上领先，ZeroClaw 则侧重于安全加固和结构化自动化（Goal Mode V1）。Hermes Agent 展现了快速的安全迭代能力（7 个并发凭证掩蔽 PR），QwenPaw 则通过提供商生态扩展和语音功能实现激进的功能扩张。整体来看，生态内各项目共同关注语音交互、会话扩展性、多账号支持和凭证安全等需求，但在架构理念和目标用户画像上存在显著分化。

---

## 2. 活跃度对比

| 项目 | 过去 24 小时更新的 Issues | 过去 24 小时更新的 PRs | 新版本发布 | 开放 Issues | 开放 PRs | 健康度 |
|---------|---------------------|-------------------|--------------|-------------|----------|--------------|
| **OpenClaw** | 500 | 500 | ✅ v2026.12.23 | 288 | 305 | 🔴 高（积压较多） |
| **Hermes Agent** | 50 | 50 | ✅ canary.20261229-v1.1.2 | 46 | 46 | 🟡 健康 |
| **IronClaw** | 0 | 0 | ❌ 无 | 未知 | 未知 | ⚫ 不活跃 |
| **QwenPaw** | 13 | 23 | ❌ 无 | ~10+ | 21 | 🟢 高速 |
| **ZeroClaw** | 26 | 50 | ❌ 无 | 21 | 46 | 🟡 活跃 |

**注：**

- OpenClaw 的 500 issue/PR 数量反映了其作为核心参考实现的角色，拥有最大社区规模和最广范围
- QwenPaw 的 PR 与 Issue 比率最高（23 PR / 13 issues），表明正在激进地进行功能开发
- ZeroClaw 的 PR 与 Issue 比率平衡（50/26），且安全重点突出
- IronClaw 无任何活动——可能已归档、停止维护或仅处于维护模式
- Hermes Agent 和 ZeroClaw 本周期均表现出集中的安全相关 PR 活动

---

## 3. OpenClaw 的定位

### 相对优势

| 维度 | OpenClaw | 对比 |
|-----------|----------|------------|
| **社区规模** | v2026.12.23 版本 69 位贡献者 | 最大贡献者规模；Hermes（~30-50），其他不确定 |
| **发布节奏** | 月度稳定版本 | 与 Hermes 持平（canary）；QwenPaw/ZeroClaw 频率较低 |
| ** Issue 容量** | 500 issues + 500 PRs | 是最接近竞品（Hermes 50/50）的 10 倍 |
| **广度** | 全栈：智能体、渠道、扩展、语音、桌面 | 功能覆盖最全面 |
| **文档** | docs.openclaw.ai 含完整变更日志 | 建立了其他项目未完全复制的文档模式 |

### 技术路线差异

- **OpenClaw** vs **Hermes**：OpenClaw 采用整体式 monorepo，渠道集成一体化；Hermes 采用更模块化的 agent-core 架构
- **OpenClaw** vs **ZeroClaw**：OpenClaw 强调通过插件实现可扩展性；ZeroClaw 强调基于 scoped credential 的安全设计
- **OpenClaw** vs **QwenPaw**：OpenClaw 面向自托管 server/gateway 部署；QwenPaw 强调 Desktop 优先的用户体验和 Console 界面
- **OpenClaw** vs **IronClaw**：OpenClaw 在公开 GitHub 上活跃维护；IronClaw 无近期活动

### 社区规模对比

| 项目 | 预估活跃贡献者 | Issue 评论活跃度 | 社区论坛 |
|---------|------------------------------|------------------------|-----------------|
| OpenClaw | 69（最新版本） | 高（置顶 issue 47 条评论） | 官方文档 |
| Hermes Agent | ~30-40（推断） | 中（置顶 issue 8 条评论） | GitHub + NousResearch |
| QwenPaw | ~15-25（推断） | 中（置顶 issue 4 条评论） | GitHub + AgentScope |
| ZeroClaw | ~20-30（推断） | 中（RFC 32 条评论） | GitHub + RFC 流程 |
| IronClaw | 未知 | 无 | 未知 |

---

## 4. 共同的技术重点领域

### 语音能力（所有提及的项目）

| 项目 | 语音重点领域 |
|---------|------------------|
| **OpenClaw** | 语音通话竞态条件（#164979、#142610）、en-US 以外的语言设置（#164965）、实时告别音频时序 |
| **Hermes Agent** | 浏览器端麦克风捕获（#54352）、语音笔记原生音频快速路径（#102947）、STT 检测感知（#165030） |
| **QwenPaw** | PawLive 实时语音路由（#9559）、全双工语音聊天与智能体切换（#9417）、音频支持标志修复（#9536） |
| **ZeroClaw** | 无直接语音相关 issue，但 Goal Mode 架构支持语音交互场景 |

**共同需求：** 所有具备语音功能的项目都面临音频时序、流式同步和平台特定的麦克风访问等可靠性挑战。这是需要共享架构模式的**跨项目痛点**。

### 会话扩展与压缩

| 项目 | Issue |
|---------|-------|
| **OpenClaw** | #185111：大会话上下文读取扫描完整会话记录（231K 事件），读取耗时 19-25 秒 |
| **Hermes Agent** | #179476：移动端会话记录在压缩边界停止，压缩前的历史记录缺失 |
| **QwenPaw** | #9550：空聊天的延迟 Markdown 渲染，大会话优化 |
| **ZeroClaw** | 会话记录重写（#13620）在并发负载下导致数据丢失 |

**共同需求：** 所有处理长生命周期会话的项目都面临无界内存增长和压缩策略挑战。在超过 50K-200K 事件后性能显著下降。

### 安全加固

| 项目 | 安全重点 |
|---------|------------------|
| **OpenClaw** | 命令审批续期（#235806）、沙箱策略执行（#233652）、子智能体私有结果保护（#235985） |
| **Hermes Agent** | 7 个并发 PR 在日志、HAR 文件、终端输出、错误文本中进行凭证掩蔽 |
| **ZeroClaw** | RFC #12422 范围凭证、Shell 工具参数绕过（#13848）、聊天补全安全绕过（#12299） |
| **QwenPaw** | 配置文件迁移（#13815）、提供商管理中的凭证处理 |

**共同需求：** 所有项目都将凭证泄露识别为关键风险。具体模式包括：在日志中掩蔽敏感信息、防止模型访问凭证、Shell 执行沙箱隔离。

### 备份与数据可移植性

| 项目 | Issue |
|---------|-------|
| **OpenClaw** | npm 更新 Gateway 卡顿（#181662）、托管更新修复失败 |
| **QwenPaw** | 包含工作区时备份失败（#9552）、模型配置未恢复（#9552）、聊天删除阻塞备份（#9549） |
| **Hermes Agent** | Windows Desktop 更新挂起（#119174） |
| **ZeroClaw** | 配置文件迁移（#13815） |

**共同需求：** 备份/恢复可靠性是影响生产信任的跨项目痛点。用户期望无缝迁移和配置持久化。

---

## 5. 差异化分析

### 特性重点对比

| 项目 | 主要重点 | 次要重点 | 差异化能力 |
|---------|---------------|-----------------|------------------------|
| **OpenClaw** | 全栈智能体平台 | 插件生态、渠道集成 | 最广泛的平台支持（Telegram、微信、飞书、语音） |
| **Hermes Agent** | 安全与凭证管理 | 内存系统、语音输入 | 激进式凭证掩蔽（7 个并发 PR） |
| **QwenPaw** | 桌面 UX、提供商生态 | 语音聊天、PawLive 自动化 | 多 harness 切换、Maritaca/Qianwen 提供商 |
| **ZeroClaw** | 安全优先架构 | Goal Mode 自动化、cron 提取 | 范围凭证 RFC、DocumentRag、RUSTSEC 建议 |
| **IronClaw** | 未知 | — | — |

### 目标用户

| 项目 | 主要用户 | 使用场景 |
|---------|--------------|----------|
| **OpenClaw** | 自托管运营商、开发者 | 多渠道个人助手、企业部署 |
| **Hermes Agent** | 安全意识用户、开发者 | 本地优先的个人 AI，隐私保护 |
| **QwenPaw** | 桌面用户、中国市场 | 面向消费者的 AI 助手，提供商灵活性 |
| **ZeroClaw** | 安全团队、自动化工程师 | 结构化智能体工作流、凭证管理 |
| **IronClaw** | 未知 | — |

### 技术架构差异

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|----------|----------|--------------|---------|----------|
| **语言** | Python（主要） | Python | Python | Rust + Python |
| **架构** | 整体式 monorepo | 模块化 agent-core | Desktop 优先、Console UI | Rust crates + Python CLI |
| **部署** | Gateway/服务器 | 本地 Gateway | 桌面应用 | CLI + Gateway |
| **安全模型** | 插件沙箱、命令审批 | 凭证掩蔽 | 配置迁移 | 范围凭证、沙箱 |
| **存储** | SQLite、文件系统 | SQLite、内存提供商 | 会话存储 | SQLite + Rust 异步 |

---

## 6. 社区动力与成熟度

### 活跃度层级

**第一梯队 — 高速 / 核心项目：**

- **OpenClaw**：每日 500 issues/PRs 更新。成熟的发布节奏。大量积压管理。每次发布 69 位贡献者。有完善的文档和社区。当前重点从新功能转向会话管理和安全加固，而非新功能开发。

**第二梯队 — 活跃开发 / 成长期：**

- **Hermes Agent**：每日 50 issues/PRs 更新。Canary 发布模式。安全重点突出。置顶 issues 2-8 条评论。社区成长中。凭证管理快速迭代。
- **ZeroClaw**：每日 26 issues、50 PRs 更新。RFC 驱动开发。Goal Mode V1 多 slice 推出。安全加固活跃。结构化 PR 依赖关系。
- **QwenPaw**：每日 13 issues、23 PRs 更新。功能丰富版本。Desktop 优先重点。提供商生态扩展。Windows 稳定性工作进行中。

**第三梯队 — 不活跃 / 未知：**

- **IronClaw**：过去 24 小时无活动。可能已归档、停止维护或被同级项目取代。

### 快速迭代 vs 稳定化

| 项目 | 趋势 | 证据 |
|---------|-------|----------|
| **OpenClaw** | 稳定化 | 月度稳定版本，聚焦 P0/P1 缺陷修复，积压管理 |
| **Hermes Agent** | 快速迭代 | Canary 发布，7 个并发安全 PR，活跃的 issue 提交 |
| **QwenPaw** | 快速迭代 | XXXL PRs（#9559、#9425、#9417），新提供商，语音功能 |
| **ZeroClaw** | 快速迭代 | Goal Mode slices，cron 提取，安全加固周期 |
| **IronClaw** | 不活跃 | 零活动 |

### 成熟度指标

- **OpenClaw**：成熟（文档、变更日志、API 稳定、成熟社区）
- **Hermes Agent**：趋于成熟（安全优先方法、结构化发布）
- **QwenPaw**：成长期（桌面 UX、提供商生态、功能速度）
- **ZeroClaw**：成长期（RFC 流程、Rust 基础、安全架构）
- **IronClaw**：未知/不活跃

---

## 7. 趋势信号

### 面向 AI 智能体开发者

| 趋势 | 证据 | 影响 |
|-------|----------|-------------|
| **语音是首要优先级** | 5 个项目中有 4 个存在活跃的语音 issues/PRs | 投资音频基础设施、WebRTC 模式、平台特定的麦克风处理 |
| **安全是不可妥协的** | 所有有活动的项目都有安全相关的 PRs | 凭证掩蔽、范围权限、沙箱隔离是基本期望 |
| **会话压缩是一个难题** | 所有项目都报告了长会话的性能下降 | 从一开始就设计有界内存；压缩 API 应该是第一类的 |
| **备份/恢复可靠性是关键** | QwenPaw 和 OpenClaw 都有活跃的备份 bug | 数据可移植性影响生产信任；彻底测试迁移路径 |
| **提供商生态推动采用** | QwenPaw 新增 Maritaca、Qianwen；OpenClaw 插件注册表 | 模块性和提供商抽象增加平台价值 |
| **目标模式/自动化正在兴起** | ZeroClaw Goal Mode V1、OpenClaw cron jobs、QwenPaw 后台任务 | 带质量门控的结构化自动化是一种差异化能力 |

### 提炼的行业趋势

1. **Desktop 优先 vs Server 优先**：QwenPaw 主导桌面 UX；OpenClaw 主导服务器/Gateway 部署。两种模式都可行，但需要不同的架构决策。

2. **Rust 在性能关键组件中的应用**：ZeroClaw 的 Rust 核心表明，即使在 Python 主导的生态中，性能关键组件也越来越多地用 Rust 重写。

3. **多账号是缺失的功能**：OpenClaw #15602（17 👍）、Hermes #15602（17 👍）——两个社区都在请求多账号支持，表明这几乎是普遍需求。

4. **RFC 驱动的安全架构**：ZeroClaw 的 RFC #12422 有 32 条评论，表明安全决策受益于结构化的社区审查。

5. **Windows 对齐差距**：QwenPaw（#9545 子进程挂起）、OpenClaw（#164800 更新修复）、Hermes（#119174 更新挂起）——所有平台都在 Windows 特定行为上遇到困难。

6. **提供商锁定缓解**：QwenPaw 的提供商生态扩展表明用户希望跨 AI 提供商的可移植性；OpenAI 兼容性（#8550）是明确的高需求信号。

### 面向决策者的价值

| 信号 | 决策价值 |
|--------|----------------|
| **OpenClaw 的规模** | 最适合需要广度和社区支持的组织 |
| **Hermes 的安全重点** | 最适合隐私敏感型部署 |
| **QwenPaw 的 UX** | 最适合面向最终用户的桌面应用 |
| **ZeroClaw 的架构** | 最适合安全优先的自动化管道 |
| **IronClaw 的不活跃** | 避免或在投入前调查 |

---

*跨项目分析综合自 2026-12-30 社区文摘数据。由于缺乏活动，IronClaw 状态需要独立核实。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this technical project digest from English to Simplified Chinese. I need to:
1. Translate all the content while maintaining the Markdown structure
2. Use natural technical Chinese register
3. Keep URLs, numbers, code references, usernames, etc. as-is
4. Preserve all formatting (tables, lists, headings, etc.)
5. Output ONLY the translation with no preamble or explanation

Let me go through and translate this carefully.
</think>


# Hermes Agent 项目摘要 — 2026-12-30

## 1. 今日概览

2026年12月30日，Hermes Agent 项目活跃度**较高**，过去24小时内有50个 issue 和 50 个 PR 发生更新。目前有 46 个 open issue 和 46 个 open PR，同时各有 4 个 issue 和 PR 被 merged 或 closed。昨天（12月29日）刚刚发布了新的 canary 版本（v1.1.2+canary.20261229T064713Z），社区正在积极提交 issue（多个功能请求获得了4到8条评论）。从合并的 PR 来看，安全相关工作占据了主导地位，表明项目正在有意识地加强凭证处理和敏感信息脱敏。项目整体健康，维护者正在积极 review 并合并贡献。

---

## 2. Releases

### ✅ Canary Release: `canary.20261229T064713Z-v1.1.2`
- **发布日期：** 2026年12月29日
- **平台：** macOS Apple Silicon（M系列）DMG 可用
- **说明：** 这是一个 canary（预发布）版本。Release notes 中未提供详细的 changelog，但版本号递增表明可能在下一个稳定版发布前引入了增量改进或修复。Apple Silicon Mac 用户可直接下载 Desktop DMG。

---

## 3. 项目进展

### 已合并/已关闭的 PR（4个）
| PR | 作者 | 描述 |
|---|---|---|
| [#169012](https://github.com/NousResearch/hermes-agent/pull/169012) | teknium1 | **fix(vision): 当图像或视频分析被截断时通知 agent** — Agent 之前会收到不完整的 vision 模型输出而不知其被截断；现在 agent 会收到明确的截断通知及如何获取完整结果的指引。 |
| [#119174](https://github.com/NousResearch/hermes-agent/issues/119174) | mhk94mhk | **Windows Desktop 应用内更新卡住** — 修复了 Windows 11 Desktop 应用在更新过程中会冻结的问题——无 hand-off 日志、无结果文件，gateway 也会停止运行。 |
| [#15664](https://github.com/NousResearch/hermes-agent/issues/15664) | unstoppablesssss | **macOS Terminal.app 上 /copy 命令失效** — Terminal.app 不支持 OSC 52 剪贴板转义序列；现已修复为优雅降级。 |
| [#80397](https://github.com/NousResearch/hermes-agent/issues/80397) | Ramadas108 | **update --branch 可能丢弃仅存在于远程的目标分支** — 分支切换时现在能正确处理目标分支仅在 origin 上存在的情况。 |
| [#133892](https://github.com/NousResearch/hermes-agent/issues/133892) | DresvyanskiyDenis | **spill 文件仅以 tool_call_id 命名会相互覆盖** — 重复 ID 不再导致 spill 文件桩被损坏。 |

### 推进中的 Open PR（值得关注的）
| PR | 作者 | 描述 | 涉及范围 |
|---|---|---|---|
| [#179582](https://github.com/NousResearch/hermes-agent/pull/179582) | naumanAhmed3 | 修复自动化状态加载器在持久化 JSON 损坏时泄漏 JSONDecodeError | Automation |
| [#178987](https://github.com/NousResearch/hermes-agent/pull/178987) | c2h5oh | 在 A2A 审计日志中脱敏凭证信息 | Security/Auth |
| [#163204](https://github.com/NousResearch/hermes-agent/pull/163204) | teknium1 | 在 JSON dumps 和 HAR 文件中脱敏 token | Security/Auth |
| [#179112](https://github.com/NousResearch/hermes-agent/pull/179112) | c2h5oh | 将密钥排除在失败的 `hermes doctor` 连接检查之外 | Security/Auth |
| [#163109](https://github.com/NousResearch/hermes-agent/pull/163109) | teknium1 | Approval 卡片在脱敏后的密钥旁仍保留 shell 操作符 | Security/Terminal |
| [#179579](https://github.com/NousResearch/hermes-agent/pull/179579) | c2h5oh | 在 gateway 错误文本中脱敏凭证信息 | Security/TUI |
| [#179057](https://github.com/NousResearch/hermes-agent/pull/179057) | c2h5oh | 在终端输出中脱敏 NAME=value 行 | Security/Terminal |
| [#144804](https://github.com/NousResearch/hermes-agent/pull/144804) | teknium1 | 自有密钥值在日志、debug share、MCP 错误中保持脱敏 | Security |
| [#179574](https://github.com/NousResearch/hermes-agent/pull/179574) | unsupportedpastels | 修复内存 provider 的 `plugins.disabled` 标志在 pip 安装时的处理 | Memory |
| [#153848](https://github.com/NousResearch/hermes-agent/pull/153848) | teknium1 | 修复 cron 归档长度帧使 `context_from` 能正确找到答案 | Cron/Agent |
| [#179567](https://github.com/NousResearch/hermes-agent/pull/179567) | BearHuddleston | Desktop 聊天历史刷新时保持已保存命令可见 | Desktop |
| [#179587](https://github.com/NousResearch/hermes-agent/pull/179587) | unsupportedpastels | 在调用方自己的 store 中保留不可读 facts.json 的副本 | PM |

**安全类 PR 统计：** 本周期有 7 个 open PR 涉及安全（凭证脱敏、敏感信息清除），反映出对安全加固的高度重视。

---

## 4. 社区热点话题

### 按互动量排序的活跃 Issue

| Issue | 作者 | 评论数 | 👍 | 话题 | 优先级 |
|---|---|---|---|---|---|
| [#15602](https://github.com/NousResearch/hermes-agent/issues/15602) | jscholz | 8 | 17 | **Google Workspace 多账户支持** | P3 |
| [#28056](https://github.com/NousResearch/hermes-agent/issues/28056) | wakaka6 | 7 | 0 | **cron/agent 运行的质检门（quality gates）** | P3 |
| [#72716](https://github.com/NousResearch/hermes-agent/issues/72716) | Adolanium | 6 | 0 | **optimize-storage 导致 FTS 永久为空**（bug） | P2 |
| [#54352](https://github.com/NousResearch/hermes-agent/issues/54352) | styles01 | 6 | 3 | **Web dashboard 浏览器端麦克风采集** | P2 |
| [#102947](https://github.com/NousResearch/hermes-agent/issues/102947) | artile | 5 | 2 | **入站语音笔记的原生音频快速通道** | P3 |
| [#15793](https://github.com/NousResearch/hermes-agent/issues/15793) | kevin8978 | 4 | 0 | **文档内嵌 AI 助手** | P3 |

### 深层需求分析

1. **多账户支持**（#15602）— 获得社区最强支持，17个 👍。同时拥有个人和工作用 Google Workspace 账户的用户需要无缝切换上下文。目前 token 被硬编码到单一路径。这反映了企业用户和自由职业者的常见痛点。

2. **自动化质检门**（#28056）— 7条评论说明对定时任务/agent 运行的可靠性有强烈需求。用户希望有明确的完成标准和有界的重试机制，而不是把"模型有输出"当作任务完成的标志。

3. **语音输入体验改善**（#54352、#102947）— 多个相关 issue 表明对更好的语音体验的需求：浏览器端麦克风采集、原生音频快速通道、STT 错误感知。对于远程/部署式使用场景，这是一个不断增长的用例。

4. **文档内嵌 AI 助手**（#15793）— 用户认为文档内容全面但难以快速定位。文档上的 chatbot 能改善 onboarding 和功能发现。

---

## 5. BUG 与稳定性

### 按优先级排序的活跃 BUG

| Issue | 优先级 | 组件 | 描述 | 修复 PR？ |
|---|---|---|---|---|
| [#179476](https://github.com/NousResearch/hermes-agent/issues/179476) | P2 | Mobile/CLI | Hermes Mobile 语音转录在压缩边界处停止——Android 上 compaction 前的历史缺失 | — |
| [#72716](https://github.com/NousResearch/hermes-agent/issues/72716) | P2 | Sessions/CLI | `optimize-storage` 在中断的 demote 操作后可能使 FTS 永久为空 | — |
| [#162694](https://github.com/NousResearch/hermes-agent/issues/162694) | P3 | Memory/Agent | 脚本化会话以错误的 `agent_context="primary"`（应为其他值）到达内存 provider | — |
| [#15715](https://github.com/NousResearch/hermes-agent/issues/15715) | P3 | Vision/MiniMax | MiniMax VLM 使用了错误的 API 端点 | — |
| [#123787](https://github.com/NousResearch/hermes-agent/issues/123787) | P3 | Email | 邮件附件在文件名包含空格、分号或非 ASCII 字符时丢失文件名 | — |
| [#165998](https://github.com/NousResearch/hermes-agent/issues/165998) | P2 | Desktop | 远程 gateway 设置探测在收到代理 404 响应 /api/status 时失败 | — |
| [#158117](https://github.com/NousResearch/hermes-agent/issues/158117) | P2 | Desktop/Windows | 远程 Desktop 后端更新不检查状态就重新执行完整更新，导致 dashboard 反复停止 | — |
| [#127918](https://github.com/NousResearch/hermes-agent/issues/127918) | P2 | Tools/Delegate | 异步委托在 owner 已退出时触发，而 worker 仍存活；替换的 worker 共享 worktree | — |
| [#179359](https://github.com/NousResearch/hermes-agent/issues/179359) | P2 | Automation | 自动化状态加载器在持久化 JSON 损坏时泄漏 JSONDecodeError | [#179582](https://github.com/NousResearch/hermes-agent/pull/179582) ✅ |
| [#123484](https://github.com/NousResearch/hermes-agent/issues/123484) | P3 | CLI | `pm/shell.py` docstring 中的无效转义序列在 Python 3.12+ 上触发 SyntaxWarning | — |
| [#146661](https://github.com/NousResearch/hermes-agent/issues/146661) | P2 | Desktop | 竞态条件：新聊天手势与 session 草稿 minting 之间的冲突 | — |
| [#120873](https://github.com/NousResearch/hermes-agent/issues/120873) | P3 | Memory | 配置中的布尔值格式错误会导致整个 provider 列表返回 500 | — |

**注意：** FTS 压缩 BUG（#72716）是一个数据完整性问题，可能永久性破坏历史消息的搜索能力。如受影响的用户，此问题严重性高。

**今日新引入的回归：** Issue #179476（Mobile 语音转录在压缩处截断）于2026年12月30日创建，代表了 Android 用户的新回归问题。

---

## 6. 功能请求与路线图信号

### 高价值功能请求

| Issue | 👍 | 组件 | 请求内容 |
|---|---|---|---|
| [#15602](https://github.com/NousResearch/hermes-agent/issues/15602) | 17 | Skills/Google | Google Workspace 技能的多账户支持 |
| [#15801](https://github.com/NousResearch/hermes-agent/issues/15801) | — | Sessions/Gateway | 将 session 压缩作为结构化 API 原语对外暴露 |
| [#52130](https://github.com/NousResearch/hermes-agent/issues/52130) | — | Gateway/CLI | 跨平台 session 镜像——CLI 实时看到 gateway 消息 |
| [#15726](https://github.com/NousResearch/hermes-agent/issues/15726) | 5 | TTS/OpenRouter | 添加 OpenRouter 作为 TTS provider（支持 GPT-4o Mini TTS、Voxtral、Gemini 3.1 Flash TTS） |
| [#15621](https://github.com/NousResearch/hermes-agent/issues/15621) | — | Gateway | 将存储门与 LLM 调用门分离（群聊"只观察不调用"模式） |
| [#15872](https://github.com/NousResearch/hermes-agent/pull/15872) | — | Agent | 通过在每个 turn 注入当前时间来防止时间戳感知过时 |
| [#177464](https://github.com/NousResearch/hermes-agent/pull/177464) | — | Desktop | Kanban Specify/Decompose 操作 + model 菜单触摸修复 |

### 路线图预测

基于 issue 量和 PR 活跃度，**下一个版本（或几个版本）很可能优先处理：**

1. **安全加固** — 7个以上安全相关 open PR；很可能在近期版本中批量合入
2. **语音/音频改善** — 多个 issue 和 PR 涉及浏览器麦克风、原生音频快速通道、STT 感知
3. **会话管理** — 压缩 API、镜像和移动端语音转录修复表明会话处理正在优化
4. **多账户支持** — 社区需求强烈（17个 👍）的 Google Workspace 多账户；可能为企业采用而优先处理

---

## 7. 用户反馈摘要

### 报告的痛点

| 类别 | Issue | 用户反馈 |
|---|---|---|
| **远程语音访问** | #54352 | 远程用户（例如笔记本连接到无头 Mac mini）无法使用语音输入，因为 PortAudio 在服务端运行，麦克风在远程侧。用户希望浏览器端采集能解决这个问题。 |
| **Docker 环境** | #45792 | Docker 容器内的 Hermes Agent 无法检测到自己的容器化环境，导致配置路径问题。 |
| **文档可发现性** | #15793 | 文档内容详尽但层级过深；找到特定细节需要大量时间。 |
| **macOS 登录项** | #15636 | `hermes gateway install` 后，macOS 的登录项中显示"python"而非"hermes"——对用户造成困惑。 |
| **Profile wrapper 帮助** | #15698 | 自定义 profile 别名在帮助文本中显示"hermes"而非实际别名。 |
| **Dashboard session 计数** | #15722 | Dashboard 始终显示 `active_sessions: 0`，即使 CLI/微信/飞书等会话正处于活跃状态。 |

### 正面信号

- 社区活跃度高（多账户功能获得17个 👍，表明需求强烈）
- BUG 修复活跃（今日关闭了4个 issue，包括 Windows 和 macOS Terminal 修复）
- 安全导向的开发受到好评

---

## 8. 积压关注区

### 需要维护者关注的长期待回复重要 Issue

| Issue | 存在时长 | 作者 | 优先级 | 描述 |
|---|---|---|---|---|
| [#15636](https://github.com/NousResearch/hermes-agent/issues/15636) | 约8个月 | serejaris | P2 | macOS launchd 在登录项中注册"python"而非"hermes"——UX 混乱，仅2条评论 |
| [#15836](https://github.com/NousResearch/hermes-agent/pull/15836) | 约8个月 | nanckh | P2 | Telegram sticky-IP 恢复 + Slack thread targeting — 大型 PR 停滞，需要决策 |
| [#15715](https://github.com/NousResearch/hermes-agent/issues/15715) | 约8个月 | NICSHLIU | P3 | MiniMax VLM 使用了错误的 API 端点——provider 集成损坏，但评论数低 |
| [#15850](https://github.com/NousResearch/hermes-agent/pull/15850) | 约8个月 | RufusLin | P3 | TextInput 中的软换行感知导航——小 UX 改进但 open 已8个月 |
| [#48967](https://github.com/NousResearch/hermes-agent/pull/48967) | 约6个月 | LeonSGP43 | P3 | Slack token 迁移修复——停滞中，仅1条评论 |
| [#15872](https://github.com/NousResearch/hermes-agent/pull/15872) | 约8个月 | quinnmacro | P3 | 每 turn 注入时间戳——open 已8个月，行为变更影响需要决策 |
| [#52130](https://github.com/NousResearch/hermes-agent/issues/52130) | 约6个月 | superniker | P3 | CLI 与 gateway 之间的 session 镜像——仅1条评论，无维护者回复 |
| [#15821](https://github.com/NousResearch/hermes-agent/issues/15821) | 约8个月 | jscholz | P3 | Profile wrapper 帮助显示硬编码的"hermes"而非别名——互动量低但问题明确 |

**⚠️ 需要关注：** Issue #15636（macOS 登录项）和 #15836（Telegram/Slack 修复）已 open 8个月且为 P2 优先级，很可能正在困扰用户。#15836（Telegram/Slack PR）尤其值得注意——它捆绑了两个独立的修复但带有 blast-massage、mixed-scope 等风险标签，可能因此导致 review 犹豫。

---

*摘要生成日期：2026-12-30。数据来源：NousResearch/hermes-agent GitHub 活动记录。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the entire technical report/digest from English to Simplified Chinese. I need to:

1. Translate all the text content while keeping the Markdown structure intact
2. Preserve all URLs, issue/PR references, code snippets, numbers, dates, etc.
3. Use natural technical Chinese suitable for a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me go through section by section and translate:

**Title:**
"QwenPaw Project Digest — 2026-12-30"
→ "QwenPaw 项目摘要 — 2026-12-30"

**Section 1: Today's Overview**
This is high development velocity with 23 pull requests and 13 issues active in the last 24 hours → 高开发活跃度，今日有 23 个 Pull Request 和 13 个 Issue 处于活跃状态

Let me translate the whole thing carefully, maintaining all the technical accuracy and the newsletter style.
</think>


# QwenPaw 项目摘要 — 2026-12-30

## 1. 今日概览

QwenPaw（agentscope-ai/QwenPaw）在 2026 年 12 月 30 日呈现出**高开发活跃度**，过去 24 小时内有 23 个 Pull Request 和 13 个 Issue 处于活跃状态。今日无新版本发布，但团队已合并或关闭 2 个 PR，另有 21 个 PR 仍处于开放审查状态。今日工作重点集中在**用户可见的缺陷修复**（Windows 子进程卡死、MCP 布局错位、Telegram 格式问题）、**服务商生态扩展**（Maritaca 接入、 Qianwen AI Token Plan）以及**性能优化**（会话时间戳格式化器缓存、延迟 Markdown 渲染）。多个 PR（#9425、#9417）代表了面向下一发布周期的重要功能工作，预示着 QwenPaw 2.3.2 正处于积极开发中。

---

## 2. 版本发布

**今日无新版本发布**（2026-12-30）。当前稳定版本仍为 **2.3.1.post1**，根据 Issue 关联信息，开发中的 beta 版本为 **2.3.2b1**。

---

## 3. 项目进展

### 已合并/已关闭的 PR（2 个）
虽然具体合并状态需 GitHub 验证，但数据显示今日有 2 个 PR 达到了合并或关闭状态。

### 值得关注的活跃 PR（推进功能/修复）

| PR | 规模 | 标题 | 状态 | 关联 Issue |
|----|------|-------|--------|------------|
| [#9559](https://github.com/agentscope-ai/QwenPaw/pull/9559) | XXXL | feat(pawlive)：添加实时语音路由并改进 PawLive 桌面自动化 | 开放 | — |
| [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | XXXL | feat(console)：默认启用 ChatNext，支持运行恢复和逐会话工具隔离 | 开放 | — |
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | XXXL | feat(console)：添加全双工语音对话及 Agent 交接 | 开放 | — |
| [#9558](https://github.com/agentscope-ai/QwenPaw/pull/9558) | XXXL | refactor(channels)：解耦 Worker 启动与平台连接 | 开放 | — |
| [#9533](https://github.com/agentscope-ai/QwenPaw/pull/9533) | XL | feat(console)：统一设置界面并改进管理工作流 | 开放 | — |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | XXXL | feat(harness)：在同一 Console 会话中切换多个 Harness | 审核中 | — |
| [#9555](https://github.com/agentscope-ai/QwenPaw/pull/9555) | L | feat(providers)：添加 Qianwen AI Token Plan 及按量付费预设 | 开放 | 修复 #8759 |
| [#9556](https://github.com/agentscope-ai/QwenPaw/pull/9556) | L | feat(memory)：拒绝从 Agent 间共享的目录中检索 | 开放 | 关联 #8881 |
| [#9546](https://github.com/agentscope-ai/QwenPaw/pull/9546) | L | fix(providers)：支持自定义 SystemOne 决策模型 | 开放 | 修复 #9535 |
| [#9545](https://github.com/agentscope-ai/QwenPaw/pull/9545) | XS | fix(code-mode)：防止 Python 子进程在 Windows 上卡死 | 开放 | 修复 #9530 |
| [#9548](https://github.com/agentscope-ai/QwenPaw/pull/9548) | S | fix(mcp)：对齐卡片高度及底部操作按钮 | 开放 | 修复 #9544 |
| [#9551](https://github.com/agentscope-ai/QwenPaw/pull/9551) | S | perf(console)：延迟默认 Markdown 代码渲染器至首次使用时初始化 | 开放 | 解决 #9550 |
| [#9557](https://github.com/agentscope-ai/QwenPaw/pull/9557) | S | perf(console)：缓存会话时间戳格式化器并记忆化切换菜单 | 审核中 | — |
| [#9515](https://github.com/agentscope-ai/QwenPaw/pull/9515) | L | 添加 Maritaca 作为内置服务商 | 开放 | — |

**重要进展：**

- **语音能力扩展**，通过 #9559（实时语音路由）和 #9417（全双工语音对话）
- **服务商生态增长**，Maritaca 接入和 Qianwen AI Token Plan
- **Windows 稳定性**改善，#9545 修复子进程卡死问题
- **控制台性能**提升（#9557、#9551）

---

## 4. 社区热点话题

### 互动最活跃的 Issue（按评论数排序）

1. **[#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552)** — 备份/还原关键故障（4 条评论）
   - **问题：** 包含工作区时备份失败；模型配置未在还原后恢复
   - **根本需求：** 可靠的数据迁移和配置持久化

2. **[#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540)** — recall_history 工具 Schema 臃肿（4 条评论）
   - **问题：** 工具 schema 包含完整的使用文档（每次请求约 5.3K 字符），造成不必要的 Token 消耗
   - **根本需求：** 成本优化和 API 设计精简

3. **[#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549)** — 备份还原后聊天删除失败（3 条评论）
   - **问题：** `RuntimeError: conversation deletion cleanup is pending` 导致备份被阻塞
   - **根本需求：** 备份系统可靠性

4. **[#8759](https://github.com/agentscope-ai/QwenPaw/issues/8759)** — Qianwen AI 平台服务商预设（2 条评论）
   - **功能请求：** 原生支持 Qianwen AI Token Plan 及按量付费
   - **状态：** 由 PR #9555 解决（已合并/待关闭）

5. **[#9553](https://github.com/agentscope-ai/QwenPaw/issues/9553)** — 后台任务通知超时问题（2 条评论）
   - **问题：** 在 Agent 仍在工作时唤醒通知在 600 秒时被取消
   - **根本需求：** 可靠的后台任务处理

### 高热度 PR（高活跃度/高关注度）

| PR | 规模 | 话题 | 重要性 |
|----|------|-------|--------------|
| [#9559](https://github.com/agentscope-ai/QwenPaw/pull/9559) | XXXL | PawLive 实时语音路由 | 重大功能扩展 |
| [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | XXXL | ChatNext 作为默认选项并支持运行恢复 | 用户体验范式转变 |
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | XXXL | 全双工语音对话 | 通信能力增强 |

---

## 5. Bug 与稳定性

### 报告的 Bug（按严重程度/影响排序）

**高严重性：**

1. **[#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549)** — 还原后备份系统故障
   - `RuntimeError: conversation deletion cleanup is pending`
   - 用户无法创建新备份
   - **影响版本：** 2.3.1.post1

2. **[#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552)** — 备份/还原双重故障
   - 无论选择什么，工作区备份均失败
   - 模型配置在备份还原后未恢复
   - **影响版本：** 2.3.1.post1

3. **[#9536](https://github.com/agentscope-ai/QwenPaw/issues/9536)** — 音频块永久破坏会话
   - `supports_audio=false` 被忽略，错误码 3209 未被识别
   - 单次音频输入后会话变为不可用

**中等严重性：**

4. **[#9530](https://github.com/agentscope-ai/QwenPaw/issues/9530)** — Windows 子进程卡死
   - 代码模式下 Python 子进程在继承 stdin 时卡死
   - **修复 PR：** [#9545](https://github.com/agentscope-ai/QwenPaw/pull/9545) 已存在

5. **[#9553](https://github.com/agentscope-ai/QwenPaw/issues/9553)** — 后台任务在超时时强制取消
   - 通知在 WAKE_TIMEOUT_SECONDS=600 时被取消，但 Agent 仍在工作
   - **修复 PR：** 开发中

6. **[#9544](https://github.com/agentscope-ai/QwenPaw/issues/9544)** — MCP 卡片布局错位
   - **修复 PR：** [#9548](https://github.com/agentscope-ai/QwenPaw/pull/9548) 已存在

7. **[#9535](https://github.com/agentscope-ai/QwenPaw/issues/9535)** — 自定义服务商决策模型无法保存
   - **修复 PR：** [#9546](https://github.com/agentscope-ai/QwenPaw/pull/9546) 已存在

**较低严重性：**

8. **[#9542](https://github.com/agentscope-ai/QwenPaw/issues/9542)** — Telegram 行内代码格式丢失
9. **[#9554](https://github.com/agentscope-ai/QwenPaw/issues/9554)** — 已删除聊天的通知隐藏有效调用方
10. **[#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508)** — 滚动上下文中 Base64 媒体未被清除

---

## 6. 功能请求与路线图信号

### 用户请求的功能

| Issue | 请求内容 | 社区关注度 | 纳入可能性 |
|-------|---------|--------------------|-------------------------|
| [#8759](https://github.com/agentscope-ai/QwenPaw/issues/8759) | 原生支持 Qianwen AI 平台 | 中等（2 条评论） | ✅ **已交付** via PR #9555 |
| [#9550](https://github.com/agentscope-ai/QwenPaw/issues/9550) | 空会话时延迟 Markdown 渲染器 | 低（1 条评论） | ✅ **进行中** via PR #9551 |
| [#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540) | recall_history schema/文档开关 | 中等（4 条评论） | 很可能纳入下一版本 |
| [#8881](https://github.com/agentscope-ai/QwenPaw/issues/8881) | Agent 间内存目录隔离 | — | ✅ **进行中** via PR #9556 |

### 路线图信号（来自活跃 PR）

**ChatNext 默认化**（#9425）、**全双工语音**（#9417）、**多 Harness 切换**（#9165）和**统一设置**（#9533）的组合表明 **2.3.2** 版本将重点强调：

- **Console 用户体验全面革新**，配备恢复功能
- **增强型语音通信**
- **多 Agent 工作流支持**
- **设置界面一致性**

---

## 7. 用户反馈摘要

### 痛点

| 类别 | 问题 | 出现频率 |
|----------|-------|--------|
| **数据迁移** | 备份系统故障阻断关键工作流 | 3 个相关 Issue（#9552、#9549、#9097） |
| **Windows 稳定性** | 代码模式在 Windows 上因子进程卡死无法使用 | 1 个高影响 Issue（#9530） |
| **成本控制** | recall_history schema 臃肿，每次请求增加约 5.3KB | 1 个已记录 Issue（#9540） |
| **服务商灵活性** | 自定义决策模型无法保存 | 1 个 Issue（#9535） |

### 正面信号

- **服务商生态增长**（Maritaca、Qianwen AI）表明社区需求旺盛
- **Bug 修复响应迅速** — 多个 Issue 在 1-2 天内即有对应修复 PR
- **性能优化意识** — 控制台渲染层面有可见的优化工作（#9557、#9551）
- **语音能力**正获得重大投入（#9417、#9559）

### 不满情绪主题

1. **备份可靠性** — 多名用户报告备份完全失败；似乎存在系统性问题
2. **模型配置持久化** — 还原后设置丢失是重大摩擦点
3. **Windows 平台一致性** — 子进程/stdin 处理的反复问题表明存在技术债务

---

## 8. 积压事项关注

### 长期未处理的重要 Issue

| Issue | 存续时间 | 话题 | 需要维护者关注 |
|-------|---------|-------|----------------------------|
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | 约 51 天 | llama.cpp 加速器状态 UI | 自 11 月 9 日起 PR 审核中；依赖于 #8649 |
| [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508) | 约 4 天 | Base64 媒体清除失败 | 随着上下文增长风险上升 |
| [#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540) | 约 2 天 | recall_history schema 臃肿 | 影响所有用户；成本影响显著 |

### 需要审核/关注的 PR

| PR | 存续时间 | 规模 | 话题 | 阻碍因素 |
|----|---------|------|-------|----------|
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | 约 21 天 | XXXL | 多 Harness 切换 | 审核中 |
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) | 约 92 天 | XXL | 模型降级冷却机制 | 长期存在；影响系统韧性 |

---

## 摘要表

| 指标 | 数值 |
|--------|-------|
| **活跃 Issue** | 13 |
| **活跃 PR** | 21 |
| **已合并/已关闭 PR** | 2 |
| **新版本发布** | 0 |
| **Bug 报告** | 10 |
| **功能请求** | 3 |
| **已有修复 PR** | 6（#9545、#9546、#9548、#9551、#9547、#9555） |
| **关键路径 Issue** | 2（备份系统故障） |

---

*本摘要基于 2026-12-30 GitHub agentscope-ai/QwenPaw 仓库数据生成*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the entire project digest from English to Simplified Chinese. Let me carefully translate each section while following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, links, issue numbers, code, numbers, dates as-is
4. Keep project names, repository slugs in original form
5. Use natural technical Chinese register

Let me go through the document section by section:

**Header/Title:**
"ZeroClaw Project Digest — 2026-12-30" → "ZeroClaw 项目摘要 — 2026-12-30"

**Section 1 - Today's Overview:**
- "Overview" → "今日概览"
- "high development velocity" → "保持高开发强度"
- "26 issue updates and 50 PR updates" → "26 个 issue 更新，50 个 PR 更新"
- "The project is actively addressing security concerns" → "项目正在积极处理安全问题"
- "Multiple high-priority security bugs and CI advisory scan failures" → "多个高优先级安全漏洞和 CI 安全扫描失败"
- "The 'Goal Mode V1' initiative is progressing" → "'Goal Mode V1' 计划正在推进"
- "RFC on operator-managed credential scoping" → "关于操作员托管凭证作用域的 RFC"
- "No new releases were published today" → "今日未发布新版本"

**Section 2 - Releases:**
- "No new releases today." → "今日无新版本发布。"

**Section 3 - Project Progress:**
- "Merged/Closed Items Today" → "今日合并/关闭事项"
- "Features Advanced via Open PRs" → "通过开放 PR 推进的功能"


- Goal Mode V1 的多个 PR 正在推进中
- "Session & Approval Refinements" → "会话与审批改进"
- "DocumentRag Pipeline" → "DocumentRag 管道"
- "Cron Scheduler Extraction" → "Cron 调度器抽取"

**Section 4 - Community Hot Topics:**
- "Most Active Discussions" → "最活跃讨论"
- "Underlying Needs Analysis" → "深层需求分析"
- "Interoperability" → "互操作性"
- "Security Architecture" → "安全架构"

I should continue translating the remaining sections, maintaining the same technical register and preserving all formatting elements like headers, tables, and bullet points. The goal is to produce a natural Chinese version that reads as if it were originally written in that language.
</think>


# ZeroClaw 项目摘要 — 2026-12-30

## 1. 今日概览

ZeroClaw 继续保持高开发强度，过去 24 小时内共有 26 个 issue 更新和 50 个 PR 更新。项目正在积极处理安全问题——多个高优先级安全漏洞和 CI 安全扫描失败（RUSTSEC-2026-0691/0692/0693/0699 系列、RUSTSEC-2026-0724）正等待解决。"Goal Mode V1" 计划持续推进，多个 PR 正在进行文档编写和一致性测试。关于操作员托管凭证作用域的 RFC 引发了大量讨论（32 条评论），社区参与度保持高涨。今日未发布新版本，表明团队当前重点仍在进行中的功能和缺陷修复上。

---

## 2. 版本发布

**今日无新版本发布。**

---

## 3. 项目进展

### 今日合并/关闭事项

| 类型 | 数量 | 重要项目 |
|------|-------|----------|
| 已关闭 Issue | 5 | #9965（运行时测试固件的加固）、#12373（WebUI 凭证管理）、#11075（agy_cli 功能）、#13791（Matrix blockquote 剥离）、#10763（X 公告长度验证） |
| 已合并/关闭 PR | 4 | （50 个更新中有 4 个合并/关闭） |

### 通过开放 PR 推进的功能

- **Goal Mode V1 第 11-13 阶段**：PR [#11888](https://github.com/zeroclaw-labs/zeroclaw/pull/11888)、[#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) 和 [#12973](https://github.com/zeroclaw-labs/zeroclaw/pull/12973) 持续系统化推进 Goal Mode 的文档编写、一致性测试以及 Anthropic 拒绝回退处理。

- **会话与审批改进**：PR [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) 组合了执行作用域，并在 RPC、WebSocket 和 channel 接口间捕获审批回复。

- **DocumentRag 管道**：PR [#13851](https://github.com/zeroclaw-labs/zeroclaw/pull/13851) 用基于 FTS5 + 向量 + 重排的混合搜索的通用型 `DocumentRag` 替换了硬件专用的 `HardwareRag`。

- **Cron 调度器抽取**：PR [#13488](https://github.com/zeroclaw-labs/zeroclaw/pull/13488) 将 cron 重构为带有前置条件门控的独立 `zeroclaw-cron` crate。

---

## 4. 社区热点话题

### 最活跃讨论

| 项目 | 类型 | 评论数 | 活动焦点 |
|------|------|--------|----------|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | Issue (RFC) | 32 | **操作员托管出站凭证的受限作用域** — 安全 RFC，建议一种新的凭证授权模型，允许操作员授权代理而不向模型披露底层凭证。影响身份访问设计的重大架构讨论。 |
| [#9965](https://github.com/zeroclaw-labs/zeroclaw/issues/9965) | Issue | 16 | **运行时测试固件加固** — 追踪在并行运行时门控下保护可执行测试桩的工作。近期已关闭。 |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | Issue | 9 | **只写 WebUI 凭证管理** — 依赖 RFC #12422 的功能实现，现已关闭，基础工作已合并。 |
| [#8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) | Issue | 6 | **OpenAI 兼容的聊天补全端点** — 社区对标准 API 兼容性有强烈需求，可与 Open WebUI、LobeChat 和自定义集成对接。 |

### 深层需求分析

- **互操作性**：对 OpenAI 兼容端点 (#8550) 的强烈需求表明，用户希望将 ZeroClaw 与现有工具生态系统集成。
- **安全架构**：RFC #12422 表明操作员需要在不向 AI 模型暴露密钥的情况下进行细粒度的凭证委托。
- **外部工具集成**：agy_cli 功能 (#11075) 显示用户对支持除 Claude Code 和 Gemini CLI 之外的其他 CLI 编码助手的兴趣。

---

## 5. 缺陷与稳定性

### 关键安全漏洞（P0-P1，风险等级：高）

| Issue | 严重程度 | 描述 | 状态 | 修复 PR |
|-------|----------|-------------|--------|---------|
| [#12299](https://github.com/zeroclaw-labs/zeroclaw/issues/12299) | S0 / 风险：高 | `/v1/chat/completions` 绕过仪表板聊天强制的审批提示 | 开放 | — |
| [#13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) | S0 / 风险：高 | Shell 工具参数检查遗漏等效形式，允许白名单工具运行受限命令 | 开放 | [#13849](https://github.com/zeroclaw-labs/zeroclaw/pull/13849) |
| [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) | S0 / 风险：高 | 会话转录在并发写入时重写行（数据丢失） | 开放 | — |
| [#11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539) | S1 / 风险：高 | Firejail 沙箱在 `--nowheel` 报错误，导致 Linux 上 shell 工具无法使用 | 开放 | — |
| [#11538](https://github.com/zeroclaw-labs/zeroclaw/issues/11538) | S1 / 风险：高 | Firejail 沙箱报"无效的私有目录"错误 | 开放 | — |
| [#10379](https://github.com/zeroclaw-labs/zeroclaw/issues/10379) | S0 / 风险：高 | ZeroClaw Desktop 中取消按钮不可用；无消息排队 | 开放（陈旧） | — |

### 功能性缺陷（P2-P3）

| Issue | 严重程度 | 描述 | 修复 PR |
|-------|----------|-------------|---------|
| [#13847](https://github.com/zeroclaw-labs/zeroclaw/issues/13847) | 功能性 | `ask_user` 后跟允许的操作在用户响应"No"前就已执行 | [#13854](https://github.com/zeroclaw-labs/zeroclaw/pull/13854) |
| [#13830](https://github.com/zeroclaw-labs/zeroclaw/issues/13830) | S3 | 仪表板会话标签页在 channel 轮次后不刷新 | — |
| [#13309](https://github.com/zeroclaw-labs/zeroclaw/issues/13309) | S2 | 内存快照键标题在恢复期间错误拆分笔记 | — |

### CI/依赖问题

多个 CI 安全扫描失败已记录：
- [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) — 12 条 RUSTSEC 告警（2026-12-22）
- [#13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798) — 13 条 RUSTSEC 告警（2026-12-28）
- [#13832](https://github.com/zeroclaw-labs/zeroclaw/issues/13832) — RUSTSEC-2026-0724（2026-12-29）

---

## 6. 功能请求与路线图信号

### 高影响力功能请求

| Issue | 描述 | 优先级 | 近中期纳入可能性 |
|-------|-------------|----------|------------------|
| [#8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) | OpenAI 兼容的聊天补全端点 | P2，高风险 | 高 — 正在进行中 |
| [#13844](https://github.com/zeroclaw-labs/zeroclaw/issues/13844) | 使 `web_fetch` 的 User-Agent 可配置 | 增强功能 | 中 — PR 范围较小 |
| [#12772](https://github.com/zeroclaw-labs/zeroclaw/issues/12772) | 支持在 MCP 工具包内排除单个工具 | S0 / 高 | 中 — 解决安全/控制需求 |
| [#13855](https://github.com/zeroclaw-labs/zeroclaw/issues/13855) | Wagent, LLC 模型提供商的 企业 CLA | 行政事务 | 已确认 — 待 CLA 提交 |

### 待合并的已实现功能

- **DocumentRag** (#13851)：通用文档搜索，替换硬件专用变体
- **`--pass-env` 安装选项** (#13853)：服务安装时环境变量透传
- **Memory recall 嵌入泄露** (#13852)：文档修复，警告查询传输风险
- **Web 搜索 Keenable objective** (#13856)：可选的 objective 参数转发
- **轮次摘要** (#13652)：超出会话历史上限的对话压缩

### 路线图信号

活跃中的 RFC #12422 和依赖功能 #12373 表明，以安全为重点的凭证管理是战略优先级。Goal Mode V1 多阶段实现表明此功能将作为主要能力发布。Cron 抽取 (#13488) 迈向独立 crate 表明了模块化目标。

---

## 7. 用户反馈摘要

### 痛点

1. **取消/停止功能失效** (#10379)：ZeroClaw Desktop 用户无法取消正在运行的 AI 进程，UI 在处理过程中冻结。当用户无法中断不想要的操作时存在数据丢失风险。

2. **Linux 沙箱故障** (#11539, #11538)：Firejail 沙箱错误导致 Linux 系统完全无法使用 shell 工具，阻断了 Linux 用户的核心工作流。

3. **WebUI 凭证暴露** (#12422, #12373)：用户希望只写凭证管理，以便 AI 模型无法读取敏感凭证——这是企业/团队使用场景的关键需求。

4. **仪表板刷新延迟** (#13830)：会话标签页在 channel 轮次后不更新，导致用户对会话状态感到困惑。

5. **MCP 工具粒度** (#12772)：用户无法禁用 MCP 工具包中的特定工具，限制了对 AI 能力的控制。

### 满意度信号

- **OpenAI 兼容性需求** (#8550)：6+ 条评论表明用户对标准 API 兼容性有强烈需求，当前的协议兼容性是采用的障碍。
- **企业贡献意向** (#13855)：Wagent, LLC 寻求贡献模型提供商，表明外部生态系统正在增长。

---

## 8. 积压关注

### 需要维护者关注的长期待回复重要项目

| 项目 | 存在时间 | 状态 | 关注点 |
|------|---------|--------|--------|
| [#8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) | 约 6 个月 | 进行中 | OpenAI 兼容性是生态系统集成的重大障碍 |
| [#10379](https://github.com/zeroclaw-labs/zeroclaw/issues/10379) | 约 4 个月 | 陈旧 | 影响 Desktop 用户的 S0 取消/停止问题 |
| [#11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539) | 约 3 个月 | 开放 | Firejail 完全阻断 Linux shell 工具 |
| [#11538](https://github.com/zeroclaw-labs/zeroclaw/issues/11538) | 约 3 个月 | 开放 | 相关 Firejail 问题 |
| [#11953](https://github.com/zeroclaw-labs/zeroclaw/issues/11953) | 约 2 个月 | 开放 | WebSocket 地址上限任务，提升可靠性 |
| [#12299](https://github.com/zeroclaw-labs/zeroclaw/issues/12299) | 约 2 个月 | 开放 | API 端点的安全绕过问题 |
| [#12421](https://github.com/zeroclaw-labs/zeroclaw/issues/12421) | 约 1.5 个月 | 开放 | Cron 任务缺少 prompt-cache 亲和性 |

### 待审查的堆叠 PR

- **Goal Mode V1 第 4、11、12、13 阶段**：PR [#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881)、[#11888](https://github.com/zeroclaw-labs/zeroclaw/pull/11888)、[#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889)、[#12973](https://github.com/zeroclaw-labs/zeroclaw/pull/12973) — 大型 XL 规格 PR，存在依赖堆叠
- **技能字面量参数** (#12744)：需要维护者审查
- **Cron 抽取** (#13488)：高风险重构，需要安全审查

---

*本摘要基于 ZeroClaw GitHub 数据生成。统计反映 2026-12-29 至 2026-12-30 的活动。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*