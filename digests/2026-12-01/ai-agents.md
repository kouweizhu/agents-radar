# OpenClaw 生态日报 2026-12-01

> Issues: 497 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-01 11:08 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all English text to Simplified Chinese
2. Preserve the Markdown structure exactly
3. Keep all URLs, numbers, dates, code references, version tags, usernames, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Section 1: Today's Overview**
- "OpenClaw maintains high development velocity with **497 issues and 500 PRs** processed in the last 24 hours." → "OpenClaw 保持高开发强度，过去 24 小时内处理了 **497 条 issue 和 500 个 PR**。"
- "The project is actively addressing critical stability issues, including SQLite WAL corruption on Linux, Windows startup regressions, and WhatsApp channel failures." → "项目正在积极解决关键稳定性问题，包括 Linux 上的 SQLite WAL 损坏、Windows 启动回退和 WhatsApp 频道故障。"
- "Two releases shipped today: stable **v2026.11.13** (706 commits, 511 PRs, 54 contributors) and beta **v2026.12.1-beta.3**." → "今日发布两个版本：稳定版 **v2026.11.13**（706 次提交，511 个 PR，54 位贡献者）和测试版 **v2026.12.1-beta.3**。"
- "Community engagement remains strong, with multiple P0/P1 bugs receiving rapid response and several cross-cutting features advancing through review." → "社区参与度保持高涨，多个 P0/P1 缺陷获得快速响应，多项跨领域功能正在推进审查。"

**Section 2: Releases**


- "Stable" → "稳定版"
- "Scope" → "规模"
- "Documentation" → "文档"
- "Status" → "状态"
- "Migration Notes" → "迁移说明"
- "Breaking changes" → "破坏性变更"
- "Highlights" → "亮点"
- "Related fixes" → "相关修复"

**Section 3: Project Progress**
- "Merged/Closed PRs (Selected)" → "已合并/已关闭 PR（精选）"
- "Description" → "描述"
- "Impact" → "影响"
- "Active PRs Advancing" → "推进中的活跃 PR"
- "P1" → "P1"
- "XL" → "XL" (keep as-is, it's a priority level)
- "CI efficiency" → "CI 效率"

**Section 4: Community Hot Topics**
- "Most Active Issues (by comment count)" → "最活跃 Issue（按评论数）"
- "Key Theme" → "关键主题"
- "Analysis" → "分析"
- "dominates discussion" → "主导讨论"
- "indicating strong community interest in" → "表明社区对...有强烈兴趣"
- "reflects production hardening needs" → "反映出生产环境加固需求"

**Section 5: Bugs & Stability**
- "P0 — Critical" → "P0 — 紧急"
- "Immediate Attention Required" → "需立即处理"
- "Status" → "状态"
- "Fix PR" → "修复 PR"
- "P1 — High Priority" → "P1 — 高优先级"
- "Platform" → "平台"
- "Notable Regressions" → "已知回退"
- "Active Fix PR" → "正在修复的 PR"

**Section 6: Feature Requests & Roadmap Signals**
- "High-Engagement Feature Requests" → "高参与度功能请求"
- "Reactions" → "反应数"
- "Priority" → "优先级"
- "Signals for Next Release" → "下版本信号"
- "Based on active PRs and issue trends" → "基于活跃 PR 和 Issue 趋势"

**Section 7: User Feedback Summary**
- "Persistent Pain Points" → "持续痛点"
- "Evidence" → "证据"
- "Severity" → "严重程度"
- "User Satisfaction Signals" → "用户满意度信号"
- "Positive" → "正面"
- "Request" → "请求"
- "Platform Breakdown" → "平台分布"

**Section 8: Backlog Watch**
- "Long-Unanswered Critical Issues" → "长期未响应关键 Issue"
- "Last Update" → "最后更新"
- "Barrier" → "阻碍"
- "Stale Issues" → "积压 Issue"
- "PRs Needing Maintainer Attention" → "需要维护者关注的 PR"
- "Status" → "状态"
- "Theme" → "主题"

Now I'll translate the full text while preserving the format.
</think>


# OpenClaw 项目速报 — 2026-12-01

---

## 1. 今日概览

OpenClaw 保持高开发强度，过去 24 小时内处理了 **497 条 issue 和 500 个 PR**。项目正在积极解决关键稳定性问题，包括 Linux 上的 SQLite WAL 损坏、Windows 启动回退和 WhatsApp 频道故障。今日发布两个版本：稳定版 **v2026.11.13**（706 次提交，511 个 PR，54 位贡献者）和测试版 **v2026.12.1-beta.3**。社区参与度保持高涨，多个 P0/P1 缺陷获得快速响应，多项跨领域功能正在推进审查。

---

## 2. 版本发布

### v2026.11.13（稳定版）
- **规模**：706 次提交 · 511 个 Pull Request · 54 位贡献者
- **文档**：发布说明见 [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases)
- **状态**：当前生产可用稳定版

### v2026.12.1-beta.3（测试版）
- **亮点**：Gateway 恢复改进（崩溃循环安全模式期间 webhook 可用）、Claude fork 的会话隔离
- **相关修复**：[#208356](https://github.com/openclaw/openclaw/issues/208356) — Gateway 恢复期间 webhook 投递；相关 [#208355](https://github.com/openclaw/openclaw/issues/208355)
- **贡献者**：@brandon-julio-t, @obviyus

**迁移说明**：测试版无破坏性变更报告。v2026.11.13 稳定版用户可继续生产使用；测试版用户应注意会话隔离功能持续优化中。

---

## 3. 项目进展

### 已合并/已关闭 PR（精选）

| PR | 描述 | 影响 |
|----|------|------|
| [#209928](https://github.com/openclaw/openclaw/pull/209928) | Google：使用 API Key 的用户在收到 402 时提示账单问题，而非 Ultra 方案 | 用户体验摩擦 |
| [#209947](https://github.com/openclaw/openclaw/pull/209947) | 在回退失败卡片中显示请求路由 | 用户体验摩擦 |
| [#208903](https://github.com/openclaw/openclaw/pull/208903) | 将助手文件链接转换为可下载附件 | 其他 |
| [#207717](https://github.com/openclaw/openclaw/pull/207717) | 简化 runner fixture 常量 | 其他 |
| [#209945](https://github.com/openclaw/openclaw/pull/209945) | 校准 hosted workflow 测试耗时预估 | CI 效率 |

### 推进中的活跃 PR

- **P1 - 配置迁移**：[#209939](https://github.com/openclaw/openclaw/pull/209939) — 升级后应用配置和自动化迁移（修复 Gateway 在 `doctor --fix` 期间绕过 `candidate-doctor` 迁移的问题）
- **P1 - Node 版本要求**：[#209665](https://github.com/openclaw/openclaw/pull/209665) — 要求 Node 版本支持使用映射的 WAL 索引重新打开 SQLite 数据库（修复 Windows 崩溃循环）
- **XL - UI/配置重构**：[#209955](https://github.com/openclaw/openclaw/pull/209955) — 基于解析器的默认值、一键重置、三态代码模式、准确的帮助摘要
- **XL - 安全**：[#209954](https://github.com/openclaw/openclaw/pull/209954) — 原子化密钥导入预览和独立的 allowed-hosts 编辑
- **XL - Telegram 通知**：[#209743](https://github.com/openclaw/openclaw/pull/209743) — 在 Telegram 中接收 OpenClaw 通知，并附带明确的拒绝原因

---

## 4. 社区热点话题

### 最活跃 Issue（按评论数排序）

| # | Issue | 作者 | 评论数 | 关键主题 |
|---|-------|------|--------|----------|
| [#204775](https://github.com/openclaw/openclaw/issues/204775) | 设计：prepared-release 更新（状态、所有权、计划） | @obviyus | 103 | 发布机制设计 |
| [#191944](https://github.com/openclaw/openclaw/issues/191944) | macOS gateway 停止/强制失败："Process ancestry could not be fully inspected" | @davidchyi-beep | 39 | macOS 服务检查 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 降低受限 ARM64 主机上的 Gateway 启动内存占用 | @vincentkoc | 30 | 内存优化 |
| [#200756](https://github.com/openclaw/openclaw/issues/200756) | Windows beta.2→beta.4 更新失败：package-swap 基线扫描失败 | @DonnieFi | 23 | Windows 更新回退 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL inode 被替换 → B 树损坏、SIGKILL（P0） | @alexph-dev | 22 | **关键数据完整性** |
| [#140010](https://github.com/openclaw/openclaw/issues/140010) | Windows 睡眠/恢复：WebSocket 重连失败 30-60 秒以上 | @TommyLei666 | 18 | Windows 生命周期管理 |

**分析**：发布机制设计（#204775，103 条评论）主导讨论，反映出社区对更新路径透明度的高度关注。ARM64 内存限制（#192547）和 SQLite 损坏（#207162）则体现生产环境加固需求。

---

## 5. 缺陷与稳定性

### P0 — 紧急（需立即处理）

| Issue | 标题 | 状态 | 修复 PR |
|-------|------|------|---------|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL sidecar inode 被替换 → B 树损坏，Linux ext4 上 SIGKILL | 开放 | — |
| [#203065](https://github.com/openclaw/openclaw/issues/203065) | macOS：应用绑定的内置 Gateway 停留在 2026.11.4，凭证恢复循环 | 开放 | — |
| [#137177](https://github.com/openclaw/openclaw/issues/137177) | `@wecom/wecom-openclaw-plugin@2026.7.2` 无法安装 | 开放 | — |
| [#158277](https://github.com/openclaw/openclaw/issues/158277) | Watch 版 Talk 失败："Voice changed its remote network address" | 开放 | — |

### P1 — 高优先级

| Issue | 标题 | 平台 | 修复 PR |
|-------|------|------|---------|
| [#209690](https://github.com/openclaw/openclaw/issues/209690) | WhatsApp 频道永久宕机，返回 405（client_too_old） | 跨平台 | — |
| [#209349](https://github.com/openclaw/openclaw/issues/209349) | Gateway 主线程在 Google OAuth / 插件重载期间停滞 19 秒 | Linux | — |
| [#140010](https://github.com/openclaw/openclaw/issues/140010) | Windows 睡眠/恢复：WebSocket 重连失败 30-60 秒以上 | Windows | — |
| [#131768](https://github.com/openclaw/openclaw/issues/131768) | Android Talk 在 agent 使用工具时断开实时会话 | Android | — |
| [#138272](https://github.com/openclaw/openclaw/issues/138272) | Android Talk（gateway-relay 模式）断开并报"no live response owner" | Android | — |
| [#140161](https://github.com/openclaw/openclaw/issues/140161) | Windows gateway 冷启动在 scheduled-task 模式下挂起 5-7 分钟以上 | Windows | — |

### 已知回退

- **Windows 启动回退**：v2026.10.2 启动耗时 320 秒，而 v2026.9.4 仅需 55 秒（[#171831](https://github.com/openclaw/openclaw/issues/171831)）
- **内存回退**：Gateway 峰值内存占用 10.3 GiB，chrome-devtools-mcp 进程存在内存泄漏（[#209350](https://github.com/openclaw/openclaw/issues/209350)）
- **更新阻断**：v2026.11.9→v2026.11.10 更新期间 candidate-doctor 迁移失败（[#205202](https://github.com/openclaw/openclaw/issues/205202)，[#205430](https://github.com/openclaw/openclaw/issues/205430)）

**正在修复的 PR**：[#209665](https://github.com/openclaw/openclaw/pull/209665) 解决 SQLite WAL 处理的 Node 版本要求问题（Windows 崩溃循环）。

---

## 6. 功能请求与路线图信号

### 高参与度功能请求

| Issue | 请求 | 点赞数 | 优先级 |
|-------|------|--------|--------|
| [#150238](https://github.com/openclaw/openclaw/issues/150238) | 支持超大会话的上下文预算/跳过策略（Skill Workshop） | 👍 1 | P2 |
| [#170997](https://github.com/openclaw/openclaw/issues/170997) | Memory FTS：添加 CJK 'bigram' 分词器（trigram 对 2 字中文词返回 0 匹配） | 👍 0 | P2 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram sendDice 支持动态骰子投掷 | 👍 0 | P3 |
| [#136271](https://github.com/openclaw/openclaw/issues/136271) | MS Teams：动态解析团队 SharePoint 站点以支持频道上传 | 👍 0 | P2 |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) | 允许多个策略别名指向同一已配置的模型 | 👍 0 | P2 |

### 下版本信号
基于活跃 PR 和 Issue 趋势：
- **配置 UX 重构**：基于解析器的默认值、一键重置、代码模式改进（[#209955](https://github.com/openclaw/openclaw/pull/209955)）
- **密钥管理**：原子化导入预览、独立的 allowed-hosts 编辑（[#209954](https://github.com/openclaw/openclaw/pull/209954)）
- **Telegram 通知**：原生收件箱通知，附带拒绝原因（[#209743](https://github.com/openclaw/openclaw/pull/209743)）
- **CI 加固**：schema reader 最低值强制（[#209950](https://github.com/openclaw/openclaw/pull/209950)）、耗时数据采集（[#209953](https://github.com/openclaw/openclaw/pull/209953)）

---

## 7. 用户反馈摘要

### 持续痛点

| 主题 | 证据 | 严重程度 |
|------|------|----------|
| **Windows 可靠性** | 启动挂起（5-7+ 分钟）、冷启动失败、Norton 360 误报、更新阻断 | 高 |
| **Android Talk 不稳定** | agent 使用工具或等待时持续断开；"no live response owner" 错误 | 高 |
| **内存限制** | ARM64 主机在内存 <1 GiB 时 agent 首轮响应前崩溃 | 高 |
| **macOS 服务管理** | Gateway 服务卡在旧版本、凭证恢复循环 | 高 |
| **SQLite 损坏风险** | WAL inode 替换导致 B 树损坏和 SIGKILL | 紧急 |

### 用户满意度信号
- **正面**：v2026.11.13 发布说明和变更日志一致性获好评
- **请求**：发布/更新机制设计透明度（#204775，103 条评论）
- **请求**：Google API 账单与 Ultra 方案混淆的错误提示改进（[#209928](https://github.com/openclaw/openclaw/pull/209928) 已合并）

### 平台分布
- **Windows**：8+ 个活跃 Issue；启动、更新和 Norton 360 兼容性担忧
- **macOS**：服务检查和内置 Gateway 版本卡住问题
- **Android**：Talk 可靠性（语音断开、工具使用失败）
- **Linux ARM64**：内存 <1 GiB 限制下启动时崩溃
- **跨平台**：SQLite WAL 处理、WhatsApp 版本截止问题

---

## 8. 待办积压监控

### 长期未响应关键 Issue（>7 天无更新，无修复 PR）

| Issue | 积压天数 | 最后更新 | 优先级 | 阻碍 |
|-------|----------|----------|--------|------|
| [#140010](https://github.com/openclaw/openclaw/issues/140010) Windows 睡眠/恢复 | ~87 天 | 2026-12-01 | P1 | 需现场复现 |
| [#131768](https://github.com/openclaw/openclaw/issues/131768) Android Talk 断开 | ~95 天 | 2026-11-30 | P1 | 需维护者审查 |
| [#138272](https://github.com/openclaw/openclaw/issues/138272) Android Talk relay 断开 | ~88 天 | 2026-11-30 | P1 | 需信息补充 |
| [#140161](https://github.com/openclaw/openclaw/issues/140161) Windows 冷启动挂起 | ~86 天 | 2026-12-01 | P1 | 需维护者审查 |
| [#134993](https://github.com/openclaw/openclaw/issues/134993) Gateway 在 2026.8.1 后进入忙轮询 | ~91 天 | 2026-11-30 | P1 | 需维护者审查 |
| [#158154](https://github.com/openclaw/openclaw/issues/158154) Telegram 子代理结果过期未投递 | ~67 天 | 2026-12-01 | P1 | 需维护者审查 |
| [#142116](https://github.com/openclaw/openclaw/issues/142116) Telegram 重启恢复时入口车道卡死 | ~84 天 | 2026-12-01 | P1 | 需信息补充 |

### 待整理 Issue（30+ 天，需分类或关闭）

| Issue | 积压天数 | 最后更新 | 主题 |
|-------|----------|----------|------|
| [#192496](https://github.com/openclaw/openclaw/issues/192496) 空闲技能刷新在 19-20 个 agent 处重新进入 | ~27 天 | 2026-12-01 | CPU 回退 |
| [#189206](https://github.com/openclaw/openclaw/issues/189206) 过期的 CLI 设备令牌无法清除 | ~31 天 | 2026-12-01 | 认证提供商 |
| [#172031](https://github.com/openclaw/openclaw/issues/172031) modelPromptProjection 在 before_agent_run 后使准入失效 | ~48 天 | 2026-11-30 | 会话状态 |
| [#139215](https://github.com/openclaw/openclaw/issues/139215) Cron 调度器自 2026.9.1 起静默丢弃 tick | ~87 天 | 2026-12-01 | 调度可靠性 |

### 需维护者关注的 PR

| PR | 积压天数 | 状态 | 主题 |
|----|----------|------|------|
| [#209939](https://github.com/openclaw/openclaw/pull/209939) 升级后应用配置/自动化迁移 | 当天 | ⏳ 等待作者 | P1 修复 |
| [#209743](https://github.com/openclaw/openclaw/pull/209743) Telegram 通知 | 当天 | ⏳ 等待作者 | 功能 |
| [#209674](https://github.com/openclaw/openclaw/pull/209674) 就绪设备在云端发现加载期间启动 | 1 天 | 开放 | UX 修复 |

---

**报告生成日期**：2026-12-01  
**数据来源**：[github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)  
**统计窗口**：截至 2026-12-01 的 24 小时

---

## 横向生态对比

<think>The user wants me to translate the English technical report into Simplified Chinese. They want me to output ONLY the translation, with no preamble, no explanation, no markdown fences around the whole output. I should preserve the Markdown structure exactly, keep all technical identifiers as-is, and use natural technical Chinese.

Let me translate this carefully, making it read like a Chinese developer newsletter.
</think>


# 个人 AI Agent 与助手开源生态 — 跨项目对比报告

**日期：** 2026 年 12 月 1 日  
**范围：** OpenClaw、Hermes Agent、IronClaw、QwenPaw、ZeroClaw

---

## 1. 生态概览

2026 年末的个人 AI Agent 与助手开源领域呈现出**高度碎片化但技术需求趋同**的特征。五个被追踪的项目中，四个保持活跃开发，一个（IronClaw）已基本陷入停滞。整个生态反映了行业从单体式 AI 聊天工具向**可组合、多渠道 Agent 平台**的整体转型趋势，其核心特征包括：插件架构、持久化会话状态以及按渠道 webhook/路由支持。跨所有活跃项目涌现的关键共性模式包括：在移动端（Android、iOS）、桌面端（Windows、macOS）和消息渠道（Telegram、Matrix、Feishu、WhatsApp、QQ）上的深度平台集成；自主工具执行与用户审批流程之间安全边界的日益重视；以及共同认识到基于 SQLite 的持久化方案存在扩展性瓶颈，亟需架构层面的重新思考。整个社区正在共同解决同样的硬核问题——重连可靠性、OAuth 令牌生命周期管理、Windows 上的非 ASCII 路径处理，以及多 Agent 会话隔离——这表明尽管实现路径各异，但整个生态正在向共享的最佳实践收敛。

---

## 2. 活跃度对比

| 指标 | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|--------|----------|-------------|----------|---------|---------|
| **Issue（24 小时）** | 497 总计 · 336 开放 · 161 已关闭 | 50 总计 · 26 开放 · 24 已关闭 | 0 | 5 总计 · 4 开放 · 1 已关闭 | 39 总计 · 35 开放 · 4 已关闭 |
| **PR（24 小时）** | 500 总计 · 294 开放 · 206 已合并 | 50 总计 · 40 开放 · 10 已合并 | 0 | 44 总计 · 26 开放 · 18 已合并 | 50 总计 · 49 开放 · 1 已合并 |
| **Release（24 小时）** | 2（stable + beta） | 2（canary） | 0 | 0 | 0 |
| **社区互动** | 极高（103 条评论的 issue） | 高（16 条评论的 issue） | 无 | 中等（每条 issue 2 条评论） | 高（16 条评论的 issue） |
| **P0/P1 Bug 开放数** | 4 个 P0，6 个 P1 | 2 个 P1 | 未知 | 0 个 P0，3 个 P2 及以上 | 2 个 P1，8+ 个 P2 |
| **PR 关闭率均值** | ~41%（206/500） | ~20%（10/50） | 不适用 | ~41%（18/44） | ~2%（1/50） |
| **安全相关 PR 活跃数** | 4（config、secrets、gateway） | 3（Windows DACL、credential） | 0 | 0 | 3（path security、tool schema、peer-group） |
| **生态健康度评分** | **8.4/10** | **7.6/10** | **N/A** | **5.8/10** | **6.2/10** |

> **健康度评分方法：** 综合 24 小时活跃量（25%）、发版频率（15%）、Bug 关闭率（25%）、安全响应速度（20%）和社区互动（15%）五项指标。IronClaw 因零活动标记为 N/A。

---

## 3. OpenClaw 的定位

### 相对于同类项目的优势

**规模与速度。** OpenClaw 以绝对量级领先所有被追踪的同类项目——单日 24 小时内 497 个 issue 和 500 个 PR，远超 Hermes Agent 的 50、ZeroClaw 的 50 以及 QwenPaw 的 44-50 之和。这一体量反映出更大的贡献者基数、更高的 issue 与 PR 比率，或两者兼具。这也意味着 OpenClaw 已跨越了社区化分诊和评审自我维持的临界点。

**发版规范。** OpenClaw 是被追踪项目中唯一一个维持双发版通道（stable + beta）且保持稳定节奏的项目。Hermes Agent 频繁发布 canary 版本，但缺少 stable 通道的确认。这使得 OpenClaw 成为需要可预测升级路径的团队的最佳选择。

**安全态势。** OpenClaw 的安全相关工作覆盖面最广：原子化 secrets 导入、独立 allowed-hosts 编辑、crash-loop 安全模式下的 gateway 恢复，以及 Claude 分支的会话隔离。项目中还出现了最严重的安全相关 Bug（P0 SQLite WAL 损坏导致数据丢失、P1 gateway 绕过 `doctor --fix`），说明该项目进行了充分的对抗性测试。

### 技术路径差异

| 维度 | OpenClaw | Hermes Agent | ZeroClaw |
|-----------|----------|-------------|---------|
| **发版模式** | Stable + Beta 双通道 | 仅 Canary | 无正式通道 |
| **Bug 分诊延迟** | P0/P1 当日响应 | P1 当日响应 | 不稳定（部分 P2 积压超 14 天） |
| **平台覆盖范围** | 广泛（Windows/macOS/Linux/Android；7+ 渠道） | 桌面端为主（CLI + Desktop） | 广泛（CLI、gateway、渠道） |
| **配置架构** | Resolver 驱动的默认值、Code Mode、三态配置 | 标准 env/CLI | WASM 插件生命周期 |
| **安全策略** | 配置级 secrets + 按渠道鉴权 | Credential 池可见性 | MITM 出站代理 RFC |

### 社区规模指标

OpenClaw 最新 stable 版本（v2026.11.13）的 54 位贡献者数量，是所有被追踪项目中单次发布记录的最高水平。发版机制设计讨论中 103 条评论的 issue（#204775）进一步表明，该项目拥有庞大且活跃的社区，对治理模式有强烈的自主意识——这是项目成熟度的标志，而不仅仅是活动量的体现。

---

## 4. 共享的技术重点领域

以下需求在多个项目中一致出现，表明了行业层面的共同挑战：

### 4.1 SQLite 规模化持久化
**受影响项目：** OpenClaw、Hermes Agent、ZeroClaw

三个项目均遭遇了 SQLite 相关的性能或损坏问题：

- **OpenClaw** 存在 P0 级别的 SQLite WAL 边车文件 inode 替换问题，导致 B-tree 损坏和 Linux ext4 文件系统上的 SIGKILL（#207162）
- **Hermes Agent** 面临无界的 `state.db` 增长（报告约 1 GB），因为已确认的 admission 结果从未被清理（#158976）
- **ZeroClaw** 正在推进一个四个并发工作流所依赖的会话持久化契约（#9600）

**启示：** SQLite 是这些 Agent 的默认持久化层，但尚未有项目解决无界增长或文件系统层面边缘情况的问题。在生产环境中使用 SQLite 的团队应规划定期压缩、WAL 检查点调优，以及跨文件系统 inode 稳定性处理。

### 4.2 平台可靠性：Windows
**受影响项目：** OpenClaw、Hermes Agent、ZeroClaw

所有多平台项目都面临 Windows 相关问题：

- **OpenClaw**：启动挂起（5-7 分钟以上）、冷启动失败、Norton 360 误报、更新拦截（#140010、#140161、#200756）
- **Hermes Agent**：DACL 强化权限阻止非提权访问（#122935）、whoami.exe PATH 解析（#157356）、非 ASCII 用户名处理（#151581、#148568）、glibc 主机上的 musl-libc 检测（#145469）
- **ZeroClaw**：发布了破坏性变更，禁止使用 `/mnt`、`/media`、`/run/media` 以及 Windows 盘符/UNC 默认路径（#12136）

**启示：** Windows 企业部署面临系统性摩擦。非 ASCII 用户名、PATH 解析冲突、安全描述符继承以及更新机制可靠性代表了整个生态系统的共同短板。面向 Windows 优先环境的开发者应在 Windows 安装/更新生命周期上投入大量 QA 工作。

### 4.3 渠道可靠性与重连状态机
**受影响项目：** OpenClaw、QwenPaw、ZeroClaw、Hermes Agent

跨所有活跃项目的 WebSocket 渠道集成均存在重连边缘情况：

- **OpenClaw WhatsApp**：永久不可用，报 405（client_too_old）——不进行手动重新配对则无法重连
- **QwenPaw Feishu**：服务端长连接轮转后经历 14 分钟的生产故障，14 分钟内未尝试重连（#8991）
- **QwenPaw QQ**：清理阶段抛出异常时，WebSocket 重连永久停止（#8963）
- **ZeroClaw MCP**：单次瞬时失败永久污染 MCP 连接——仅尝试一次恢复（#10807）
- **Hermes Agent OAuth**：xAI 的 403 "bad-credentials" 被归类为不可重试，导致长生命周期会话中断（#82052）

**启示：** 基于 WebSocket 的渠道集成共享一个共同的架构弱点：重连逻辑中的异常处理使连接处于"虚假就绪"状态。整个生态系统需要一个可复用的幂等重连模式，包括指数退避、有界重试次数和显式状态机重置触发器。

### 4.4 OAuth 令牌生命周期管理
**受影响项目：** Hermes Agent、OpenClaw、ZeroClaw

长期运行的部署需要可靠的 OAuth 令牌刷新机制：

- **Hermes Agent**（#82052）：xAI 访问令牌过期静默破坏会话；403 被归类为永久认证失败而非可重试的刷新场景
- **OpenClaw**：Google API Key 用户收到令人困惑的"Ultra 计划"提示，而非账单引导（#209928 — 已合并）
- **ZeroClaw**（#12001）：RFC 提议通过 MITM 出站代理处理 Agent 级访问控制和凭证轮换

**启示：** 提供短期令牌的所有 OAuth 提供商在整个生态系统中的处理方式都不佳。对于使用 xAI、Anthropic（Claude Code OAuth）和 Google 等提供商的多小时部署，没有令牌刷新能力的实现是不可靠的。这是一个已知缺口，目前尚无统一解决方案。

### 4.5 安全边界与审批工作流
**受影响项目：** OpenClaw、Hermes Agent、ZeroClaw

- **OpenClaw** 正在强化配置迁移以防止 gateway 绕过 `doctor --fix`（P1 PR #209939），发布原子化 secrets 导入（#209954），并从工具 schema 中移除自我审批能力（ZeroClaw 的等效 PR #12822）
- **Hermes Agent** 存在一个关键 Bug（#130890）：审批被阻止的命令仍然执行——这是一个具有现实影响的安 全边界违规
- **ZeroClaw** 正在修复 peer-group ignore 绕过（#12399）、工具 schema 自我审批披露（#12822）以及自主模式下的文件路径限制（#12136）
- **所有项目** 都在构建或改进面向用户的审批 UI，但各项目对实际将执行哪些命令的透明度参差不齐

**启示：** 审批门控安全模型正在整个生态系统被强化——此前发现了现实中的绕过漏洞后，各项目纷纷采取了行动。依赖自主模式运行的团队应验证当前版本，并持续关注版本说明中的安全修复公告。

### 4.6 JSON 提取与结构化输出可靠性
**受影响项目：** QwenPaw（主导）、OpenClaw（部分）

QwenPaw 在 JSON 提取鲁棒性方面展现出高度集中的投入：

- 带围栏代码块的 JSON 检测（#8917）、平衡 JSON 验证（#8915）、`allOf`/`anyOf`/`oneOf` schema 强制转换（#8911）、JSON Pointer 处理（#8907）、视频内存中的 null 强制转换（#8933）

这一模式表明 QwenPaw 正在优先提升结构化输出的可靠性，以支撑 Agentic 工具调用工作流——可能面向的是开发者导向的创作者和自动化使用场景。

---

## 5. 差异化分析

### OpenClaw — 通用型全能选手

**目标用户：** 需要大规模运行多渠道 AI 助手的 Power User、开发者和团队。七大以上的消息渠道集成（Telegram、WhatsApp、Matrix、Feishu、QQ 等）和双平台支持（桌面端 + 移动端）使 OpenClaw 成为部署范围最广的选择。

**架构：** 传统 Node.js 单体架构，配备 Resolver 驱动的配置、SQLite 持久化和插件系统。UI/配置大修 PR（#209955）表明正朝着更精密的配置抽象方向演进。

**差异化优势：** 渠道支持规模最大、双发版通道、最庞大的贡献者社区以支撑日均 500+ PR 的吞吐量。发版机制设计辩论（#204775）反映了治理层面的成熟度。

---

### Hermes Agent — 桌面端开发者工具

**目标用户：** 希望拥有具备强大 CLI 和桌面集成的本地 AI 助手的 Windows 和 macOS 开发者及 Power User。对 credential 池可见性、Claude Code 集成和 cron 可靠性的重视，表明其定位是开发者运维方向。

**架构：** Desktop + CLI 混合架构，配备包管理器（`pm`）、原生 gateway 服务和基于 OAuth 的提供商认证。审批和 bot 模块从 `tools/` 重构到独立包的举措（本日合并）标志着架构走向成熟。

**差异化优势：** 对 Windows 平台的高度投入（DACL、PATH、非 ASCII 修复均于今日合并）、CLI 优先的开发者工具链以及原生 macOS 应用分发。规模较小但单 PR 质量更高、平台相关 Bug 修复更快。

---

### ZeroClaw — 安全优先的架构革新者

**目标用户：** 对 WASM 插件隔离、细粒度出站控制和完善的会话持久化有需求的注重安全团队、企业和研究机构。v1.0.0 路线图（#12712）表明项目正朝着正式发布目标推进成熟化。

**架构：** 基于 WASM 的插件系统、WIT 世界定义（observer 生命周期）、RPC 命令暴露，以及 MITM 出站代理 RFC（#12001）。是被追踪项目中最具架构实验性的。

**差异化优势：** 唯一具备正式 WASM 插件架构和 observer 生命周期规范的项目。MITM 出站代理提案（#12001）代表了 Agent 访问控制方面最前沿的思考。然而，约 2% 的 PR 关闭率引发了对维护者带宽与涌入贡献量之间关系的担忧。

---

### QwenPaw — 渠道专精型选手

**目标用户：** 需要将 AI 助手与 Feishu（飞书）、QQ 等亚洲消息平台集成的团队。对飞书特定渲染 Bug、中文 JSON 提取和飞书代码块表格解析的关注，表明其用户群具有明确的地域和平台属性。

**架构：** Python 驱动的 Agent 框架，配备插件系统、渠道适配器以及创作者/自动化工具。对 JSON 提取鲁棒性的持续投入暗示了以结构化输出为核心的工作流。

**差异化优势：** 唯一一个深度集成飞书并支持中文工具的项目。较小的贡献者基数但在特定渠道的可靠性上投入精准。76 天的 XXXL PR（#7798，Record & Replay 插件）表明大型 review 存在贡献者疲劳风险。

---

### IronClaw — 停滞状态

报告窗口内零活动。现有数据不足以评估当前状态，但活动缺失表明项目可能已被放弃、处于功能冻结，或仅处于维护模式。

---

## 6. 社区动力与成熟度

### 活跃度层级

| 层级 | 项目 | 特征 |
|------|---------|----------------|
| **第一层 — 高速迭代** | OpenClaw | >500 PR/天，双发版通道，庞大贡献者群体，P0/P1 当日分诊，活跃的治理讨论 |
| **第二层 — 活跃开发** | Hermes Agent、ZeroClaw | ~50 PR/天，canary/滚动发布，活跃 Bug 修复，大量 PR 积压，架构重构进行中 |
| **第三层 — 稳定维护** | QwenPaw | 44 PR/天但 issue 后备量小，近期无发布，聚焦 Bug 修复，社区规模较小 |
| **第四层 — 停滞** | IronClaw | 未检测到活动 |

### 高速迭代项目

**OpenClaw** 展现出最强的吞吐量和社区互动，日均合并 206 个 PR 的速度代表了非凡的产出能力。多工作流并行推进（UI、安全、渠道集成、平台可靠性），且贡献者群体足够庞大以维持这一节奏。

**Hermes Agent** 展现出高质量的 Bug 修复能力，专注于平台可靠性——尤其是 Windows——表明项目处于稳定化阶段而非功能扩张阶段。

**ZeroClaw** PR 量高（日均 50），但关闭率极低（约 2%），说明瓶颈在 review/维护者容量而非贡献者供给。这是在接近架构复杂度极限的项目中常见的模式。

### 稳定化项目

**QwenPaw** 似乎处于稳定化阶段——今日无发布、多条后续版本号递增 PR 以及聚焦 Bug 修复（飞书表格卡片、Windows 备份竞态、附件预览分辨率）而非新功能。JSON 提取鲁棒性方面的投入代表了一次有意识的质量提升，而非范围扩张。

---

## 7. 趋势信号

### 面向 AI Agent 开发者的建议

以下信号从社区讨论和 issue/PR 活动中提取，对基于这些平台构建或进行选型评估的开发者具有实际指导意义：

**1. SQLite 可用于生产，但不足以支撑规模化场景。** 所有使用 SQLite 的项目（OpenClaw、Helmet Agent、ZeroClaw）在生产工作负载下都遇到了无界增长或损坏问题。对于连续运行超过 1-2 周或会话数据超过 500MB 的部署，应规划替代持久化后端或积极的压缩策略。

**2. WebSocket 渠道集成需要明确的重连契约。** Feishu、QQ、WhatsApp 和 MCP 渠道中重连失败的共同模式表明，一个可复用的重连状态机库将惠及整个生态系统。集成消息渠道的开发者应实现幂等重连，包括显式状态机重置和有界指数退避。

**3. 审批工作流正在被强化——预计会有破坏性变更。** 工具 schema 中的自我审批移除（ZeroClaw）、gateway 绕过修复（OpenClaw）以及审批被阻止的命令仍然执行的 Bug（Hermes Agent）表明，当前审批门控模型存在结构性弱点。使用自主模式的团队应关注即将发布的安全强化破坏性变更。

**4. 非 ASCII 环境仍然是未被充分测试的边缘场景。** OpenClaw、Hermes Agent 和 ZeroClaw 均在最近 24 小时内发布了非 ASCII 路径处理、非 ASCII 用户名和非 ASCII 控制台代码页的修复。这表明这些场景在 CI 中很少被测试，但在企业环境中经常遇到（中文、日文、韩文用户名；国际键盘布局）。开发者应添加非 ASCII 路径的 CI 覆盖。

**5. WASM 插件架构正在走向成熟。** ZeroClaw 的 observer 生命周期规范（#12823）和更广泛的 WIT 世界定义表明，基于 WASM 的插件隔离正在从实验阶段走向生产就绪。这一方法有望成为整个生态系统沙箱化工具执行的事实标准。

**6. OAuth 令牌生命周期是生产环境的缺口。** 使用 OAuth 提供商（xAI、Anthropic、Google）的长期部署会遇到静默认证失败。实现应包含在令牌过期前的主动刷新，而非在收到 401/403 后的被动重试。

**7. 跨平台发版流水线需要加强。** QwenPaw 插件版本递增后续 PR 和 OpenClaw 的 Windows 更新拦截问题表明，发布产物管理——尤其是不可变插件的管理——是系统性挑战。分发插件的团队应实现内容寻址版本控制或基于清单的完整性校验。

### 生态系统层面的发展轨迹

整个生态系统正在围绕一组共同的核心问题进行整合：**Windows 平台可靠性、数据库扩展性、OAuth 令牌生命周期以及安全边界执行**。能够以可复用模式解决这些问题的项目将影响整个生态。OpenClaw 的规模赋予其最多的贡献者来解决这些问题；ZeroClaw 的架构雄心可能产生最优雅的解决方案；Hermes Agent 对 Windows 的专注提供了最经实战检验的平台修复。QwenPaw 的渠道深度填补了更广泛项目均未覆盖的地域和平台细分场景。

---

*跨项目对比报告基于 2026-12-01 社区摘要数据生成。所有项目引用均链接至公开的 GitHub 仓库。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate it while preserving the Markdown structure, tables, formatting, URLs, code references, etc. The translation should be natural technical Chinese, suitable for a Chinese developer newsletter.

Let me translate section by section:

1. Today's Overview
2. Releases
3. Project Progress
4. Community Hot Topics
5. Bugs & Stability
6. Feature Requests & Roadmap Signals
7. User Feedback Summary
8. Backlog Watch
9. Summary Metrics

I need to maintain:
- Chinese punctuation throughout
- Proper Chinese heading hierarchy
- Tables with alignment
- Bold/italic formatting
- Horizontal rules
- Links and URLs
- Code references like #162378, PR numbers
- Version tags like canary.20261201T024413Z-v0.23.5
- File paths like tools/, approval/, bots/
- Technical terms: DACL, OAuth, UTF-8, musl-libc, glibc, etc.

Let me start translating:
</think>


# Hermes Agent 项目简报

**日期：** 2026年12月1日  
**仓库：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)  
**简报生成时间：** 2026-12-01

---

## 1. 今日概览

Hermes Agent 带着强劲的活跃度进入12月：过去24小时内有50个Issue和50个PR有更新，表明社区参与度高、开发迭代迅速。在报告周期内发布了两个 canary 版本（v0.23.5），标志着项目处于活跃迭代期。Bug 修复吞吐量健康，今日解决了多个 P1 级别回归问题，同时新工作聚焦于身份认证、平台稳定性（尤其是 Windows）和网关/数据库操作的性能优化。Open-to-closed Issue 比例（26/24）和大量待审 PR（40个 open）表明维护者正在积极 review，但尚未将积压队列清理得比增长更快。

---

## 2. 版本发布

### v0.23.5+canary.20261201T024413Z（2026年12月1日）
**Tag：** `canary.20261201T024413Z-v0.23.5`

该 canary 版本延续 v0.23.5 开发线，包含平台特定修复和改进。支持 macOS Apple Silicon（DMG）下载，以及多操作系统的桌面端构建。

### v0.23.5+canary.20261130T232922Z（2026年11月30日）
**Tag：** `canary.20261130T232922Z-v0.23.5`

v0.23.5 系列的上一版 canary 构建，为今天的版本奠定了基础。支持的桌面平台与新版 canary 相同。

> **迁移提示：** 两个版本均为 canary 构建。追求最新修复的用户如使用 stable 通道，应确认已启用 canary 频道。

---

## 3. 项目进展

### 今日合并/关闭的 PR（共计10个）

| PR | 组件 | 变更内容 | 优先级 |
|---|---|---|---|
| [#161765](https://github.com/NousResearch/hermes-agent/pull/161765) | pm/install | 在已安装 musl-libc 的主机上重新下载 glibc 运行时 | P1 |
| [#157257](https://github.com/NousResearch/hermes-agent/pull/157257) | install | 在非 ASCII 控制台代码页下解码 pinned git exec 路径 | P1 |
| [#158742](https://github.com/NousResearch/hermes-agent/pull/158742) | install | 读取 PT_INTERP 用于 uv 引导的 libc 探测 | P1 |
| [#157479](https://github.com/NousResearch/hermes-agent/pull/157479) | cli（Windows） | 从 System32 解析 whoami.exe 用于网关身份校验 | P1 |
| [#148568](https://github.com/NousResearch/hermes-agent/pull/148568) | install（Windows） | 将 git --exec-path 以 UTF-8 解码，用于非 ASCII 用户配置文件 | P1 |
| [#139480](https://github.com/NousResearch/hermes-agent/pull/139480) | tools/file | 当安全路径包含模式时保留用户编辑 | P1 |
| [#83995](https://github.com/NousResearch/hermes-agent/pull/83995) | cron | 从定时任务提示中省略 steer 标记引导 | P1 |

**主要主题：**
- **Windows 平台修复占主导** — 7个合并 PR 中有4个针对 Windows 特定问题（DACL 权限、whoami 解析、非 ASCII 路径处理、git exec-path 解码）
- **安装器健壮性** — 多个修复涉及包管理器的 libc 检测和安装前置条件
- **安全性/正确性** — 移除 cron steer 标记并在检查点中保留用户编辑

---

## 4. 社区热点

### 互动最活跃的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 状态 | 链接 |
|---|---|---|---|---|
| #122935 | [Windows] hermes update 之后 %HERMES%\tools\* 残留 hardened DACL | 16 | CLOSED | [链接](https://github.com/NousResearch/hermes-agent/issues/122935) |
| #158976 | Gateway：settled admission 导致 state_meta 永不删除（state.db ~1 GB） | 10 | OPEN | [链接](https://github.com/NousResearch/hermes-agent/issues/158976) |
| #82052 | xAI 403 unauthenticated:bad-credentials 被归类为不可重试 | 7 | CLOSED | [链接](https://github.com/NousResearch/hermes-agent/issues/82052) |
| #157356 | Windows：网关因 service_identity_unverified 失败（whoami.exe） | 6 | CLOSED | [链接](https://github.com/NousResearch/hermes-agent/issues/157356) |
| #145469 | PM 在已安装 musl-libc 的 glibc 主机上选择 musl target | 5 | CLOSED | [链接](https://github.com/NousResearch/hermes-agent/issues/145469) |

### 深层需求分析

**1. Windows 平台可靠性（#122935, #157356, #145469, #151581）**
Windows 问题在热门讨论中占主导地位。根本原因涉及：
- 更新后安全描述符（DACL）加固阻止非提升权限访问
- 捆绑 Git coreutils 与系统 PATH 解析冲突
- 跨编译环境检测（musl vs glibc）

**社区需求：** 在加入 AD 域的 Windows 机器上运行 Hermes Desktop 的企业用户，需要在更新周期中保持可预测的、非提升权限的操作体验。

**2. 数据库增长与性能（#158976, #154960）**
Gateway 的 `state.db` 无界增长（settled admission 结果永不删除），以及 tui-gateway 变更监听器每次 commit 重新扫描 sessions 表3-5次。这些问题在长期运行的部署中会不断累积。

**社区需求：** 将 Hermes 作为 7×24 服务器运行的重度用户，需要可预测的资源消耗和数周/数月的稳定性能。

**3. OAuth 令牌生命周期（#82052, #108122）**
xAI OAuth 长期会话在访问令牌过期时失败，因为刷新逻辑不会在 403 "bad-credentials" 归类时触发。

**社区需求：** 使用 SuperGrok 等基于 OAuth 的提供商的用户，需要可靠的自动重新认证，而无需手动干预。

### 互动最活跃的 PR（按评论活跃度排序）

| PR | 标题 | 状态 | 链接 |
|---|---|---|---|
| #162288 | 方向键不再破坏掩码后的 API key | OPEN（hold） | [链接](https://github.com/NousResearch/hermes-agent/pull/162288) |
| #162311 | 没有群组房间的 Profile 停止每5秒重新读取 room store | OPEN（ci-reviewed） | [链接](https://github.com/NousResearch/hermes-agent/pull/162311) |
| #161989 | Approval 门从 tools/ 迁移到 approval/（重构） | OPEN | [链接](https://github.com/NousResearch/hermes-agent/pull/161989) |
| #162003 | Bot Mode 和 Bot Desktop 从 tools/ 迁移到 bots/（重构） | OPEN | [链接](https://github.com/NousResearch/hermes-agent/pull/162003) |

**热点 PR 分析：** 两个重大重构 PR（#161989, #162003）正在重构代码库——将 approval 和 bot 功能从 `tools/` 迁移到专门的根目录包。社区正在积极参与这些架构变更的 review。

---

## 5. Bug 与稳定性

### P1（严重）— 活跃/Open Issue

| Issue | 标题 | 严重级别 | 链接 |
|---|---|---|---|
| #162378 | WhatsApp bridge 突然失败且无法重新配对 | P1 | [链接](https://github.com/NousResearch/hermes-agent/issues/162378) |
| #162381 | 被 suspend 拒绝的 Gateway 在最多一分钟内被读取为 asleep | P3 | [链接](https://github.com/NousResearch/hermes-agent/issues/162381) |
| #159600 | fix(persistence): 将移交给无标记子代理行的对话保留 | P1（PR open） | [链接](https://github.com/NousResearch/hermes-agent/pull/159600) |

**关键分析：**
- **WhatsApp 平台故障（#162378）：** 用户报告 WhatsApp bridge 完全失败，重新配对尝试返回405错误。这是一次影响活跃 WhatsApp 集成的平台级事件。
- **修复进行中：** #159600 解决了多代理场景下委托对话的持久化问题；可能同时解决了底层稳定性问题。

### P1 — 今日已解决（7个合并 PR）

今日合并的所有 P1 问题均与 Windows 平台和安装器相关：
- 更新后的 Windows DACL 权限（#122935 已关闭）
- whoami.exe PATH 解析（#157356 通过 #157479 关闭）
- glibc 主机上的 musl-libc 检测（#145469 通过 #161765 关闭）
- 非 ASCII 路径处理（#151581 通过 #157257 关闭）

### P2（高优先级）— 值得关注的活跃 Issue

| Issue | 标题 | 是否有修复 PR？ | 链接 |
|---|---|---|---|
| #158976 | state.db 增长至 ~1 GB（settled admission 永不删除） | 无 | [链接](https://github.com/NousResearch/hermes-agent/issues/158976) |
| #130890 | 标记为 Approval 阻断的终端命令仍然执行 | 无 | [链接](https://github.com/NousResearch/hermes-agent/issues/130890) |
| #152133 | Desktop 更新静默跳过本地源码补丁 | 无 | [链接](https://github.com/NousResearch/hermes-agent/issues/152133) |
| #161347 | 上下文压缩重新激活 bot 委托中的过时任务 | 无 | [链接](https://github.com/NousResearch/hermes-agent/issues/161347) |

**安全问题关注：** #130890 代表了一个严重的安全边界问题——报告给用户的已阻断命令实际上已经执行并产生副作用，造成了虚假的安全感。

---

## 6. 功能请求与路线图信号

### 有活跃开发中的用户请求功能

**1. 增强 CLI 安全体验（#162288, #162213）**
- 方向键和特殊字符不再破坏掩码后的 API key
- "Show full command" 显示完整的危险命令及描述
- **信号：** 用户希望在凭证管理和命令审批中获得更安全、更透明的 CLI 交互

**2. 改进凭证池可见性（#20675, #60106）**
- `hermes debug` 和 `hermes status` 应包含 credential_pool 中的 OAuth 令牌，而不仅仅是环境变量
- OpenRouter 凭证状态报告改进
- **信号：** 多提供商部署需要统一的凭证健康状态可见性

**3. Cron 可靠性改进（#162265, #133407）**
- Cron 崩溃脚本报告为脚本失败，而非提供商失败
- 即使进程树在运行期间移动，结束的运行也始终被记录
- **信号：** 依赖 Hermes 进行无人值守自动化的重度用户需要确定性的任务报告

**4. Claude OAuth 集成（#162223, #162226）**
- 在本地代理后方的 Claude 订阅登录保留 Claude Code 身份
- `hermes usage` 自动续期过期的 Anthropic 登录
- **信号：** 与 Claude Code 的开发者工作流集成是优先使用场景

### 路线图预测

基于 Issue 活跃度和 PR 主题，下一版本可能包含：
- **Approval 系统重构**（独立的 `approval/` 包）
- **Bot Mode 重构**（独立的 `bots/` 包）
- **Windows 平台稳定性** 改进（DACL、PATH、非 ASCII 处理已完成）
- **数据库维护** 功能，防止 state.db 无界增长
- **凭证池 UI/UX** 改进，支持多提供商配置

---

## 7. 用户反馈总结

### 痛点（高频出现）

| 痛点 | 证据 | 影响 |
|---|---|---|
| **Windows 安装/更新脆弱性** | 多个 P1 bug（#122935, #157356, #145469, #151581, #148568） | 阻碍 Windows 优先环境的采用 |
| **OAuth 令牌过期破坏长期会话** | #82052, #108122 | VPS/无人值守部署静默失败 |
| **数据库无界增长** | #158976（报告 1 GB state.db） | 7×24 部署性能下降 |
| **Approval UI 不透明** | #162213, #130890 | 用户无法验证将要执行什么命令 |
| **Android 键盘输入失败** | #137986（3个 👍 反应） | 移动用户无法在聊天中输入 |

### 观察到的使用场景

1. **7×24 VPS 后端** — 使用 xAI OAuth 的长期 Telegram Gateway；对令牌刷新失败感到沮丧
2. **Windows Desktop（AD 环境）** — 非 ASCII 用户名的企业用户；安装/更新损坏
3. **多 Profile Gateway** — 数百个空闲 Profile 每5秒重新读取 room store；看门狗重启
4. **Bot Mode 委托** — 多代理工作流；上下文压缩破坏委托状态
5. **WhatsApp 集成** — 平台桥接失败；影响通知/自动化管道

### 正面反馈信号

- **检查点回滚修复（#139480）** 因保留用户编辑而获得正面反馈
- **Approval 重构（#161989）** 引起社区关注（36个文件重构，保持向后兼容）
- **P1 快速修复** — 9-10月的 Windows 平台问题在单日内全部解决

---

## 8. 积压看板

### 长期未回应的重要 Issue（>14天，过去24小时无活动）

| Issue | 存在时间 | 优先级 | 标题 | 链接 |
|---|---|---|---|---|
| #86446 | ~3.5个月 | P2 | ~/.hermes/.env 中的凭证对辅助提供商解析器不可见 | [链接](https://github.com/NousResearch/hermes-agent/issues/86446) |
| #92124 | ~3个月 | P2 | 辅助 key_env 解析竞态导致发送未认证请求 | [链接](https://github.com/NousResearch/hermes-agent/issues/92124) |
| #95878 | ~3个月 | P2 | `hermes auth status openrouter` 错误报告已登出 | [链接](https://github.com/NousResearch/hermes-agent/issues/95878) |
| #119360 | ~2.5个月 | P2 | Desktop 应用内浏览器：GoHighLevel MFA 失败 | [链接](https://github.com/NousResearch/hermes-agent/issues/119360) |
| #137986 | ~7周 | P2 | Android Gboard 点击从未到达 PTY | [链接](https://github.com/NousResearch/hermes-agent/issues/137986) |

### 需要维护者关注的问题

**过时 Issue（无近期活动，未解决）：**
- #161544：Anthropic setup-token 措辞混淆（创建于11月29日）
- #156874：预更新备份静默跳过（创建于11月17日）
- #152072：Desktop 无法打开由 api_server 行持有的 Bot Chat（创建于11月9日）

**需要复现的问题：**
- #119360：Desktop 浏览器 MFA 问题（标记为 `needs-repro`）
- #86446：凭证可见性问题（标记为 `needs-repro`）
- #92124：Key 解析竞态（标记为 `needs-repro`）

**需要决策的问题：**
- #161544：Anthropic 认证措辞（`needs-decision`）

### 待 Review 的 PR（旧版，高价值）

| PR | 存在时间 | 优先级 | 标题 | 链接 |
|---|---|---|---|---|
| #159600 | 7天 | P1 | fix(persistence): 将移交给无标记子代理行的对话保留 | [链接](https://github.com/NousResearch/hermes-agent/pull/159600) |
| #162385 | 今日 | P3 | Codex/docker 模型配置同步 | [链接](https://github.com/NousResearch/hermes-agent/pull/162385) |

---

## 汇总指标

| 指标 | 数值 |
|---|---|
| 活跃 Issue（24小时） | 50 |
| 今日新增 Issue | ~26 |
| 今日关闭 Issue | ~24 |
| 活跃 PR（24小时） | 50 |
| 今日合并 PR | 7 |
| 新版本发布 | 2（canary v0.23.5） |
| 已解决的 P1 问题 | 7 |
| 新增 P1 问题 | 1（#162378 - WhatsApp） |
| 待合并的 Open PR | 40 |
| 社区参与度（热门 Issue 评论数） | 16 |

**整体健康评估：** 项目展现出强大的 bug 修复能力，单日解决了7个 P1 问题，主要聚焦于 Windows 平台可靠性。Approval/bot 包重构和身份认证 UX 的活跃开发表明团队注重长期代码质量。需要重点关注的主要领域包括 WhatsApp 平台稳定性、数据库增长管理以及长期部署的 OAuth 令牌生命周期。

---

*为 NousResearch/hermes-agent 于2026年12月1日编制的简报*  
*数据来源：过去24小时的 GitHub 活动记录*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate a technical report about the QwenPaw project from English to Simplified Chinese. Let me go through this carefully:

1. I need to preserve the Markdown structure exactly
2. Keep URLs, links, code, numbers, dates as-is
3. Keep project names, repository slugs, usernames, version tags as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Header:**
"# QwenPaw Project Digest — 2026-12-01"
→ "# QwenPaw 项目速报 — 2026-12-01"

**Section 1: Today's Overview**
- "high development velocity" → 高开发活跃度
- "merged or closed" → 已合并或已关闭
- "bug-fix hygiene" → 缺陷修复质量
- "release-artifact correctness" → 发布制品正确性

**Section 2: Releases**
- "stabilization sprint" → 稳定化冲刺
- "immutable-plugin conflicts" → 不可变插件冲突
- "release feed" → 发布动态
- "monitor" → 关注

**Section 3: Project Progress**
- Tables need careful translation
- "Oversized" → 尺寸过大
- "re-sent" → 重复发送
- "fenced code blocks" → 带语言标识的代码块
- "rendering bug" → 渲染缺陷
- "Windows backup restore" → Windows 备份恢复
- "directory swap" → 目录切换
- "PermissionError / WinError 5 or 32 races" → 权限错误 / WinError 5 或 32 竞态

**Section 4: Community Hot Topics**


- "Hot Topics" → 热门话题
- "Most Active Issues" → 最活跃 Issue
- "Key Concern" → 核心问题
- "silent failures under edge conditions" → 边界条件下的静默失败
- "media-rejection retry logic" → 媒体拒绝重试逻辑
- "race condition" → 竞态条件
- "reconnection state machine" → 重连状态机
- "fail-closed approvals" → 静默拒绝审批
- "auth UX bug" → 认证体验缺陷

**Section 5: Bugs & Stability**
- "user impact" → 用户影响
- "production downtime" → 生产环境故障
- "misleading logs" → 误导性日志
- "security-sensitive" → 安全敏感
- "CI/test reliability" → CI/测试可靠性

**Section 6: Feature Requests & Roadmap Signals**
- "Feature Requests" → 功能需求
- "Roadmap Signals" → 路线图信号
- "bundled native binaries" → 捆绑原生二进制文件
- "structured-output workflows" → 结构化输出工作流
- "agentic tool-calling" → Agent 工具调用
- "hard-coded allowlists" → 硬编码白名单

**Section 7: User Feedback Summary**
- "Pain Points" → 痛点
- "Satisfaction Signals" → 满意度信号
- "quick turnaround" → 快速响应
- "release pipeline" → 发布流水线
- "rendering correctness" → 渲染正确性

**Section 8: Backlog Watch**
- "Backlog Watch" → 待办关注
- "Needs triage" → 需要分诊
- "media rejection flow" → 媒体拒绝流程
- "P1 candidate" → P1 候选
- "CI hygiene" → CI 卫生
- "stacking a contributor" → 拖累贡献者

**Footer**
- "Digest generated from" → 本报告数据来源
- "public repository" → 公开仓库

Now I'll translate the full document while maintaining the structure and formatting.
</think>


# QwenPaw 项目速报 — 2026-12-01

## 1. 今日概览

QwenPaw 在 2026-12-01 呈现**高开发活跃度**，过去 24 小时内有 44 个 PR 更新，其中 18 个已合并或关闭。今日无新版本发布，但多个小型收尾 PR 因近期失败的发版流水线而被关闭，用于更新插件版本号。Issue 待处理积压量较小（5 个活跃 Issue），分诊压力可控。项目目前处于稳定化冲刺阶段，聚焦跨平台可靠性、飞书/Telegram 插件一致性以及 JSON 提取鲁棒性。维护者重心明显在缺陷修复质量和发布制品正确性上，而非大型功能开发。

---

## 2. 版本发布

**今日无新版本发布。**

项目可能正处于补丁验证循环中：PR #9001 和 #9003（今日均已关闭）是插件 ZIP 制品内容与同名 semver 标签下已发布包不一致后的跟进版本更新。这表明近期发版遭遇了不可变插件冲突。建议使用 2.3.1b2 之前版本的用户关注发布动态，等待即将到来的稳定版 2.3.1 tag。

---

## 3. 项目进展

### 今日合并/关闭的 PR（共 18 个）

| PR | 作者 | 变更内容 | 领域 |
|---|---|---|---|
| [#9003](https://github.com/agentscope-ai/QwenPaw/pull/9003) | zhijianma | 升级 Discord 和 Telegram 插件版本 | 插件 |
| [#9001](https://github.com/agentscope-ai/QwenPaw/pull/9001) | zhijianma | 升级 Agent Kanban 等 5 个插件版本 | 插件 |
| [#9000](https://github.com/agentscope-ai/QwenPaw/pull/9000) | zhijianma | 在引导消息中解析附件预览 | 控制台 |
| [#8946](https://github.com/agentscope-ai/QwenPaw/pull/8946) | shaojunying | 保护飞书表格卡片中的代码块完整性 | 飞书 |
| [#8997](https://github.com/agentscope-ai/QwenPaw/pull/8997) | wangfei010313 | 在 Windows 上恢复备份期间阻止 Agent 启动 | 备份 |

**重要进展：**

- **控制台附件预览** — 引导回执现在能通过预览端点正确解析本地附件路径，与聊天历史行为一致。
- **飞书代码块保护** — 带语言标识的代码块中的 `|` 行被错误解析为表格行的长期渲染缺陷已关闭（修复已在 PR #8946 中发布；对应的 Issue #8945 今日关闭）。
- **Windows 备份恢复** — 目录切换期间现阻止 Agent 启动，避免 `PermissionError` / `WinError 5 or 32` 竞态。

### 值得关注的开放 PR

| PR | 作者 | 规模 | 变更内容 | 领域 |
|---|---|---|---|---|
| [#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798) | jinglinpeng | XXXL | macOS 14+ 录制与回放插件 | 录制 |
| [#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963) | yaozy2020 | M | QQ WebSocket 清理出错后继续重连 | QQ |
| [#8999](https://github.com/agentscope-ai/QwenPaw/pull/8999) | rayrayraykk | M | 修复 Platform 二维码登录状态；优化手机号访问 | Platform |
| [#8998](https://github.com/agentscope-ai/QwenPaw/pull/8998) | Luohh5 | S | 从 prompt 链接预填充新聊天草稿 | 聊天 |

**录制与回放** PR (#7798) 是规模最大的开放工作 — 一款面向 macOS 的原生插件，提供通用的 `QwenPaw Recorder.app`。通过插件管理器可独立安装。其 XXXL 规模反映出捆绑了原生二进制文件。

---

## 4. 社区热门话题

### 最活跃 Issue

| Issue | 标题 | 评论数 | 核心问题 |
|---|---|---|---|
| [#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629) | 尺寸过大的历史图片在每次模型调用时被重复发送 | 2 | 提供商拒绝媒体；重试剥离了图片但保留了误导性的日志文本 |
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) | 服务端轮换长连接后飞书通道彻底失联 | 2 | 14 分钟内未尝试重连；需要手动恢复 |
| [#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002) | decision-model UI 接受任意提供商但解析器硬编码仅限 2 个 | 1 | JEV 静默降级为拒绝审批 |
| [#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945) | 飞书表格卡片将代码块内的行解析为表格 | 0 | [已关闭] |
| [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) | 遗留插件生命周期集成测试在 Windows 上超时 | 0 | 子进程截止时间不足 |

**分析：** 三个开放 Issue 均反映了**边界条件下的静默失败**：

1. **图片重发缺陷** (#8629) 表明媒体拒绝重试逻辑存在缺口 — 系统剥离了图片，但日志仍显示"图片已加载"，误导运维人员。
2. **飞书长连接故障转移** (#8991) 是生产可靠性问题。前三次轮换自动恢复；第四次未能恢复，暗示重连状态机存在竞态，而非硬崩溃。
3. **decision-model 白名单** (#9002) 揭示了 UI 与后端的契约不匹配 — 用户可配置完全有效的提供商，但解析器静默拒绝，导致审批系统静默降级为拒绝状态。

### 按关注度排序的热门 PR

**QQ WebSocket 重连** PR (#8963) 修复了断开后若清理抛出异常则永久停止重连的缺陷，使工作进程处于伪 `ready` 状态。这与飞书 Issue 模式一致 — 两个通道插件均存在重连边界情况。

**Platform 二维码登录** PR (#8999) 修复了二维码过期返回 401 时 QwenPaw 错误解读为登出事件的认证体验缺陷，导致已保存的账号名和登录按钮同时显示。

---

## 5. 缺陷与稳定性

### 开放缺陷（按用户影响排序）

| # | 缺陷 | 严重程度信号 | 修复 PR？ |
|---|---|---|---|
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) | 飞书长连接轮换导致 14 分钟故障且无自动重连 | **高** — 生产环境停机，无自动恢复 | 无 |
| [#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629) | 尺寸过大图片每次调用重复发送；日志显示"图片已加载" | **中** — API 调用浪费 + 日志困惑 | 无 |
| [#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002) | decision-model 白名单不匹配导致静默拒绝审批 | **中** — 安全敏感的静默降级 | 无 |
| [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) | 遗留插件集成测试在 Windows 上子进程超时 | **低** — 仅 CI/测试可靠性问题 | 无 |

### 近期修复（Issue 今日关闭）

- **#8945** — 飞书表格卡片将带语言标识的代码块内的 `|` 行错误解析为表格行。修复已在 PR #8946（今日关闭）中发布。

### 稳定性观察

两个通道重连缺陷同时出现（飞书 #8991、QQ #8963）表明跨通道插件的 WebSocket 重连状态机存在共性结构弱点。维护者可能需要对重连逻辑进行跨插件审查。

---

## 6. 功能需求与路线图信号

### 评审中的用户可见功能 PR

1. **录制与回放插件** — PR [#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798)（XXXL，jinglinpeng）  
   提供原生 macOS 应用（`QwenPaw Recorder.app`）用于会话录制与回放。可通过插件管理器独立安装 ZIP 插件。**目标平台：macOS 14+。**

2. **从 Prompt 链接预填充聊天草稿** — PR [#8998](https://github.com/agentscope-ai/QwenPaw/pull/8998)（S，Luohh5）  
   支持分享链接，预填充上下文到新聊天草稿中。

3. **Platform 二维码登录优化** — PR [#8999](https://github.com/agentscope-ai/QwenPaw/pull/8999)（M，rayrayraykk）  
   修复二维码过期处理逻辑，优化基于手机号的账号访问流程。

### 路线图信号

`qwenpaw-creator`、`video_memory`、`agents/utils` 和 `web_grounding` 中大量 JSON 提取鲁棒性相关修复（PR #8915、#8917、#8907、#8905、#8911、#8933、#8932）表明团队正在为更可靠的结构化输出工作流做准备 — 可能旨在支撑 Agent 工具调用和 Creator 工作流。`allOf`/`anyOf`/`oneOf` 模式强制转换修复（#8911）表明在加大对硬编码白名单之外灵活模型提供商支持的投资。

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 影响 |
|---|---|---|
| **飞书可靠性** | #8991: 14 分钟生产环境故障，无重连日志 | 高 — 业务关键通道 |
| **图片媒体拒绝体验** | #8629: 图片重复发送 + 误导性日志 | 中 — API 成本浪费，排错困难 |
| **decision-model 配置错误** | #9002: UI 允许任意提供商，后端静默拒绝 | 中 — 审批工作流损坏 |
| **Windows 测试不稳定** | #8993: 遗留插件测试子进程超时 | 低 — CI 可靠性 |

### 满意度信号

飞书代码块表格解析缺陷（Issue #8945，2026-11-26 提交，2026-12-01 修复合并）的快速响应表明渲染正确性方面维护响应良好。插件版本更新 PR（#9001、#9003）表明发版流水线在失败后正在被积极清理，显示出持续的发版纪律。

---

## 8. 待办关注

### 需要维护者处理的 Issue

| # | 标题 | 提交时间 | 状态 | 关注点 |
|---|---|---|---|---|
| [#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629) | 尺寸过大图片每次调用重复发送 | 23 天前 | 开放 | 需要分诊 — 媒体拒绝流程存在两个相关缺陷 |
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) | 飞书轮换后 14 分钟断开连接 | 1 天前 | 开放 | P1 候选 — 生产可靠性 |
| [#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002) | decision-model 白名单不匹配 | <1 天前 | 开放 | 需要澄清预期的提供商范围 |
| [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) | Windows 插件测试子进程超时 | 1 天前 | 开放 | CI 卫生 — 需要修复测试或增加超时时间 |

### 需要 Review 的 PR

| # | 标题 | 规模 | 作者 | 提交时间 | 状态 |
|---|---|---|---|---|---|
| [#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798) | 录制与回放插件（macOS） | XXXL | jinglinpeng | 约 76 天前 | 开放 |
| [#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963) | QQ WebSocket 清理出错后继续重连 | M | yaozy2020 | 约 4 天前 | 评审中 |
| [#8999](https://github.com/agentscope-ai/QwenPaw/pull/8999) | Platform 二维码登录状态修复 | M | rayrayraykk | <1 天前 | 开放 |

**积压关注：** PR #7798（录制与回放）开放约 76 天，规模 XXXL，捆绑了原生 macOS 应用。漫长的开放周期值得维护者介入 Review，要么合并并提供反馈，要么给出明确的拒绝或重写方向，以避免拖累贡献者。

---

*本报告数据来源：QwenPaw (agentscope-ai/QwenPaw) GitHub 2026-12-01 活动数据。所有链接均指向项目公开仓库。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the entire English technical report about ZeroClaw project into Simplified Chinese. Let me translate this carefully, following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve Markdown structure exactly
3. Keep URLs, links, code spans, numbers, dates as-is
4. Keep issue/PR references as-is
5. Use natural technical Chinese

Let me go through and translate this systematically.
</think>


# ZeroClaw 项目日报 — 2026-12-01

## 1. 今日概览

ZeroClaw 项目保持着高度的开发活跃度，过去 24 小时内有 **39 个 issue 和 50 个 PR 产生更新**，表明多个工作流正在同步推进。项目当前正围绕会话持久化、文件处理和运行时接入等架构问题展开工作，同时也在修复影响可观测性、工具可靠性和通道功能的一系列高优先级缺陷。今日未发布新版本，但合并队列显示多个安全和功能 PR 正待审阅。社区对 v1.0.0 路线图追踪器表现出较高关注，同时多个跨领域安全 RFC 也在积极讨论中。

---

## 2. 版本发布

过去 24 小时内**无新版本发布**。项目当前处于积极开发状态，v1.0.0 路线图由 [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) 追踪。

---

## 3. 项目进展

### 今日合并/关闭的 PR
| PR | 标题 | 影响范围 |
|----|------|---------|
| [#12406](https://github.com/zeroclaw-labs/zeroclaw/pull/12406) | feat(tools): add Parallel as an opt-in web search provider | 通过 MCP 客户端新增 Parallel 搜索集成 |

### 正在推进功能开发的显著 PR
| PR | 标题 | 规模 | 风险 | 备注 |
|----|------|------|------|------|
| [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884) | feat(rpc): expose Goal commands to RPC and ZeroCode clients | XL | 中 | Goal V1 提案 7/12 — 大型架构新增 |
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | feat(matrix): host Goal controls at foreground turn boundaries | XL | 中 | Goal V1 提案 6/12 — Matrix 集成 |
| [#12823](https://github.com/zeroclaw-labs/zeroclaw/pull/12823) | feat(plugins): define the observe-only turn completion WIT world | S | 低 | WASM 观察者生命周期 — 第一阶段实现 |
| [#12821](https://github.com/zeroclaw-labs/zeroclaw/pull/12821) | feat(api): distinguish literal text and opaque conversation file references | S | 低 | 为 #10526 定义的共享词汇 |
| [#12820](https://github.com/zeroclaw-labs/zeroclaw/pull/12820) | feat(api): validate stream-scoped cursors for session replay | S | 低 | #10526 的首个读取端契约 |
| [#12838](https://github.com/zeroclaw-labs/zeroclaw/pull/12838) | test(runtime): pin per-path turn assembly behaviour | L | 高 | #11012 重构前的行为特征刻画 |
| [#12224](https://github.com/zeroclaw-labs/zeroclaw/pull/12224) | fix(channels): post Matrix approval prompts in the turn's thread | M | 中 | 修复审批提示的线程上下文丢失问题 |

### 安全相关 PR
| PR | 标题 | 风险 | 备注 |
|----|------|------|------|
| [#12822](https://github.com/zeroclaw-labs/zeroclaw/pull/12822) | fix(runtime): stop advertising self-approval in tool schemas | 高 | 从 `schedule`、`cron_add`、`cron_update`、`cron_run` 中移除 `approved` 字段 |
| [#12136](https://github.com/zeroclaw-labs/zeroclaw/pull/12136) | fix(config)!: forbid /mnt,/media,/run/media and Windows drive/UNC defaults | 高 | **破坏性变更** — 修复全自主模式下的安全缺口 |
| [#12399](https://github.com/zerocclaw-labs/zeroclaw/pull/12399) | fix(runtime): honor peer-group ignore across groups in resolve_peer_set | 高 | 修复忽略名单绕过问题 |

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 优先级 | 主题 |
|-------|------|--------|--------|------|
| [#9600](https://github.com/zeroclaw-labs/zeroclaw/issues/9600) | [追踪器]：会话持久化契约的所有权归属与层级顺序 | 16 | P2 | 四个工作流竞争同一契约 — 需要指定负责人 |
| [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) | [Bug]：OpenRouter 消费显示 $0.00 — 所有 token 被分类为"free tok" | 7 | P1 | 成本追踪失效；处理 2.1M token 但无归属记录 |
| [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | [Bug]：Skill review 和 creation 从未在 channel/webhook/gateway 轮次中运行 | 7 | P2 | 非 CLI 入口点的学习闭环被禁用 |
| [#11336](https://github.com/zeroclaw-labs/zeroclaw/issues/11336) | [Bug]：`plugin info` 对运行时拒绝的插件仍报告为已加载 | 6 | P2 | CLI 验证通过但插件在 agent 中不可用 |
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) | [功能]：实时语音-host 通道（WS 客户端；参考 CrispASR） | 6 | P2 | 后端无关的语音输入/输出架构 |
| [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) | [Bug]：MCP 连接因一次失败的恢复而永久损坏 | 5 | P1 | 仅一次重置尝试；临时故障会导致工具调用永久失败 |
| [#11655](https://github.com/zeroclaw-labs/zeroclaw/issues/11655) | [Bug]：Core conflict supersede 隐藏了不相关的记忆 | 5 | P2 | 默认 `embedding_provider = "none"` 导致记忆整合失效 |

**分析**：会话持久化追踪器（#9600）讨论量最大，反映出项目面临复杂的多团队协作挑战。OpenRouter 成本可见性问题（#11204）和 MCP 连接损坏（#10807）均为 **P1 优先级**，属于关键生产问题。语音-host 功能（#7943）表明市场对实时语音交互的需求超出了当前基于文本的通道能力。

### 正在讨论的显著 RFC

| Issue | 标题 | 评论数 | 领域 |
|-------|------|--------|------|
| [#12001](https://github.com/zeroclaw-labs/zeroclaw/issues/12001) | RFC：MITM 出口代理以控制 agent 访问并隐藏密钥 | 2 | 安全 |

该 RFC 提议在出口层引入中间人代理架构 — 这是针对 agent 被入侵场景的重要安全架构增强。

---

## 5. Bug 与稳定性

### 严重级别（P1）— 阻塞工作流

| Issue | 严重度 | 状态 | 修复 PR | 影响 |
|-------|--------|------|---------|------|
| [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) | S1 | 修复中 | — | MCP 工具调用在任意临时网络问题后永久失败 |
| [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) | S2 | 已确认 | — | 所有 OpenRouter 成本显示 $0.00；token 被错误分类为"免费" |

### 高优先级（P2）— 降级行为

| Issue | 严重度 | 状态 | 修复 PR | 影响 |
|-------|--------|------|---------|------|
| [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | S2 | 已确认 | — | Matrix、webhook、gateway Web UI 的 skill 学习被禁用 |
| [#11336](https://github.com/zeroclaw-labs/zeroclaw/issues/11336) | S2 | 已确认 | — | 插件验证通过但运行时不可用 |
| [#11655](https://github.com/zeroclaw-labs/zeroclaw/issues/11655) | S2 | 修复中 | — | 默认 embedding 配置下记忆整合隐藏了不相关的事实 |
| [#10782](https://github.com/zeroclaw-labs/zeroclaw/issues/10782) | S2 | 开放 | — | Channel 回复意图预检丢弃 LLM 使用量和成本 |
| [#11771](https://github.com/zeroclaw-labs/zeroclaw/issues/11771) | S2 | 开放 | — | Bootstrap 文件大小限制不一致：gateway 20,000 vs channel 6,000 |
| [#12815](https://github.com/zeroclaw-labs/zeroclaw/issues/12815) | S2 | 开放 | — | 通道轮次被外部终止时工具循环丢失 usage |
| [#9883](https://github.com/zeroclaw-labs/zeroclaw/issues/9883) | S2 | 修复中 | — | WebP 转换在验证前无限制解码（安全） |

### 次要级别（S3）

| Issue | 严重度 | 概述 |
|-------|--------|------|
| [#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660) | S3 | Agent 卡片"本月"消费显示全时段数值 |
| [#12661](https://github.com/zeroclaw-labs/zeroclaw/issues/12661) | S3 | Dashboard 配对码 Generate 按钮始终返回 403 |

**回归关注**：MCP 连接损坏问题（#10807）是一个重大可靠性回归 — 临时故障会导致 MCP 工具在守护进程重启前永久失效。

---

## 6. 功能需求与路线图信号

### 正在开发的功能

| Issue/PR | 功能 | 状态 | 路线图关联 |
|----------|------|------|-----------|
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) | 实时语音-host 通道（WS 客户端） | 开放，无过时标记 | 暂存区 — 长期语音集成 |
| [#10574](https://github.com/zeroclaw-labs/zeroclaw/issues/10574) | WASM 观察者生命周期回调 | 已接受，暂存区 | #7822 第一阶段 — 现通过 #12823 推进 |
| [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884) | 通过 RPC 暴露 Goal 命令 | 开放 | Goal V1 提案 7/12 |
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | Goal 控制权在 Matrix 轮次边界托管 | 开放 | Goal V1 提案 6/12 |
| [#12181](https://github.com/zeroclaw-labs/zeroclaw/issues/12181) | Web 托管文档上传 | 开放 | #9488 第二阶段 Web 首个切片 |
| [#12001](https://github.com/zeroclaw-labs/zeroclaw/issues/12001) | MITM 出口代理 | RFC | agent 访问控制安全层 |
| [#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) | 通过 gateway WebSocket 进行自由式 ask_user | 已接受 | 用户交互体验改进 |

### 指导开发的架构追踪器

| Issue | 目的 | 关联 RFC |
|-------|------|---------|
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | v1.0.0 路线图 | — |
| [#9600](https://github.com/zeroclaw-labs/zeroclaw/issues/9600) | 会话持久化契约所有权 | — |
| [#11013](https://github.com/zeroclaw-labs/zeroclaw/issues/11013) | 统一文件摄入、解析器、交付 | RFC #9488 |
| [#11012](https://github.com/zeroclaw-labs/zeroclaw/issues/11012) | 运行时接入与适配器迁移 | RFC #9487 |

**预测**：基于活跃 PR（#12823、#11884、#11883）和追踪器优先级，下一版本可能包含：
- WASM 观察者生命周期第一阶段
- Goal V1 命令基础设施
- 文件路径和工具 schema 安全加固
- Matrix 线程上下文修复

---

## 7. 用户反馈摘要

### 痛点识别

1. **OpenRouter 成本可见性失效**（#11204）
   - 通过 OpenRouter 处理 2.1M token 后，仪表盘显示 $0.00
   - 所有 token 被错误分类为"免费" — 无法按模型、agent 或时间周期归因成本
   - **影响**：团队无法追踪 AI 支出或优化模型选择

2. **非 CLI 通道的 skill 学习静默失败**（#11332）
   - `skill_improvement` 和 `skill_creation` 通过 CLI/cron 工作，但对 Matrix、webhook 和 gateway Web UI 完全跳过
   - 无错误日志 — 用户不知道学习功能被禁用
   - **影响**：使用热门通道的 agent 永远不会从交互中改进

3. **网络抖动后 MCP 工具永久不可用**（#10807）
   - 单次临时故障（容器重启、笔记本休眠）会永久损坏 MCP 连接
   - 仅一次恢复尝试；后续尝试静默失败
   - **影响**：MCP 集成工作流的生成可靠性

4. **插件 CLI 验证给出虚假信心**（#11336）
   - `plugin info` 和 `plugin list --verify` 报告插件已加载
   - 运行时因缺少 `config_schema` 标签而拒绝注册
   - **影响**：用户无法诊断为何配置的插件不出现

5. **Web UI 缺少文档附件功能**（#12181）
   - Web 用户无法向对话附加文件
   - 对比：CLI 用户具备完整的附件能力
   - **影响**：Web 优先用户体验降级

### 满意度信号

- **#12660**（agent 消费显示 bug）仅收到极少互动（2 条评论）— 表明这是低影响的视觉问题
- **#7776**（通过 gateway WS 进行 ask_user）获得 1 个 👍，尽管处于暂存区 — 说明 Web UI 用户交互存在潜在需求
- v1.0.0 路线图追踪器（#12712）获得 1 个 👍 和 4 条评论 — 社区对发布时间表有投入

---

## 8. 积压事项关注

### 需要维护者关注的问题

| Issue | 存在时间 | 状态 | 优先级 | 阻塞原因 |
|-------|---------|------|--------|---------|
| [#9600](https://github.com/zeroclaw-labs/zeroclaw/issues/9600) | 4 个月以上 | 开放，无过时标记 | P2 | 四个工作流需要分配所有权 |
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) | 5 个月以上 | 开放，无过时标记，暂存区 | P2 | 后端无关语音架构需要设计评审 |
| [#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) | 5 个月以上 | 已接受，无过时标记，暂存区 | P2 | 需要与当前实现重新评估对比 |
| [#10574](https://github.com/zeroclaw-labs/zeroclaw/issues/10574) | 3 个月 | 已接受，无过时标记，暂存区 | P2 | WASM 观察者第一阶段现已推进 — 应移出暂存区 |
| [#11012](https://github.com/zeroclaw-labs/zeroclaw/issues/11012) | 2 个月以上 | 已接受，无过时标记 | P2 | 大型重构被 #12838 特征刻画阻塞 |
| [#12001](https://github.com/zeroclaw-labs/zeroclaw/issues/12001) | 5 周 | RFC | — | 安全 RFC 需要维护者回应 MITM 代理提案 |

### 需要审查的 PR

| PR | 存在时间 | 标签 | 优先级 |
|----|---------|------|--------|
| [#12399](https://github.com/zeroclaw-labs/zeroclaw/pull/12399) | 2.5 周 | needs-maintainer-review | 高 |
| [#12140](https://github.com/zeroclaw-labs/zeroclaw/pull/12140) | 4 周 | needs-maintainer-review | 高 |
| [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884) | 5 周以上 | — | 中 |
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | 5 周以上 | — | 中 |
| [#11084](https://github.com/zeroclaw-labs/zeroclaw/pull/11084) | 9 周以上 | needs-author-action | 低 |

**建议行动**：
- 为会话持久化契约（#9600）指定负责人以解除四个工作流的阻塞
- 将 WASM 观察者（#10574）移出暂存区鉴于 PR #12823 正在推进
- 优先审查安全 PR #12399 和 #12140（均标记为高风险）

---

*基于 ZeroClaw 项目数据生成 — 2026-12-01*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*