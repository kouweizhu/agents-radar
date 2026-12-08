# OpenClaw 生态日报 2026-12-08

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-08 07:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire English technical report into Simplified Chinese, following the rules specified. Let me translate it carefully, maintaining all the structure and formatting, using natural technical Chinese register.

Let me go through section by section.

1. Title and date
2. Overview section
3. Releases section with table
4. Project Progress with tables
5. Community Hot Topics with tables
6. Bugs & Stability with tables
7. Feature Requests & Roadmap Signals with tables
8. User Feedback Summary
9. Backlog Watch with tables
10. Footer

I need to keep everything in Simplified Chinese, natural technical register, preserve all formatting exactly.
</think>


# OpenClaw 项目速报 — 2026-12-08

---

## 1. 今日概览

OpenClaw 过去 24 小时依然保持极高的活跃度，共有 500 条 Issue 和 500 条 PR 发生更新——这一比例反映的是积极 triage 后的积压清理，而非失控的增长。新版 beta（**v2026.12.6-beta.2**）已发布，265 条 PR 被合并或关闭，合并效率相当可观。但 Issue 队列仍存有大量积压，其中 288 条处于 open/active 状态；多条 P0/P1 级别 bug（SQLite 数据损坏、心跳配置回归、内存回归）表明项目在年终周期中正面临稳定性压力。社区持续提交多渠道、多智能体及安全性相关的 Issue，说明部署覆盖面正在快速扩展。

---

## 2. 版本发布

### v2026.12.6-beta.2
**发布日期：** 2026-12-07

> **核心改进 — 重启后聊天上下文保持连续。** OpenClaw 现在可以在 Gateway 重启后保留已确认的跟进事项及子智能体结果，恢复的工作仍在原请求方的访问范围内。这直接解决了后台和定时触发的智能体长期存在的一个可靠性缺口。

| PR | 描述 | 贡献者 |
|---|---|---|
| #211352 | 重启后保留跟进事项 | @daniel-lxs |
| #212145 | 重启后保留子智能体结果 | @RomneyDa |
| #212137 | 恢复时还原请求方作用域访问 | @joshavant |

**迁移说明：** 无需迁移 schema 或配置，与现有状态数据库兼容。从该 beta 回退到 pre-211352 稳定版可能会丢失待处理的跟进状态。

---

## 3. 项目进展

### 今日合并/关闭的 PR（精选亮点）

| # | 标题 | 领域 | 影响 |
|---|---|---|---|
| **#215567** | `improve: 聊天导航期间保留未变更的侧边栏输入` | web-ui | UX 摩擦减少 — 侧边栏现中位延迟约 287 ms，之前 p95 为 421 ms |
| **#215529** | `fix(qa): 从运行时效率评分中排除失败任务` | qa-lab | 夜间回归报告准确性 |
| **#215552** | `chore(i18n): 刷新原生语言区域` | macOS | 在不绕过受保护分支检查的情况下同步语言区域 |
| **#215518** | `fix(test): 键盘收起前等待触摸反馈` | web-ui | 移动端测试稳定性 |
| **#214877** | `feat: 让 Knowledge 从你的 Notion 页面中学习` | knowledge | 重要功能 — Knowledge 插件支持 Notion 摄入 |
| **#215085** | `feat: 在聊天用量重置时调度重试` | web-ui, gateway | 在提供商用量边界自动定时重试 |
| **#215320** | `feat(knowledge): 为选定智能体导入已保存的 LanceDB 记忆` | knowledge | 跨提供商记忆可移植性 |
| **#203394** | `refactor(auth): 统一处理提供商登录失败、粘贴与恢复的主人身份` | auth | 涉及全渠道和扩展的大型 auth 重构 |

**等待维护者审核的开放 PR（亮点）：**

| # | 标题 | 状态 | 优先级 |
|---|---|---|---|
| #215574 | `fix: 在另一个会话运行期间回复你的聊天` | 👀 待审核 | P2，消息丢失 |
| #215464 | `fix: 让消息在 Claude CLI 智能体等待后送达其轮次` | ⏳ 等待维护者 | P2，消息丢失 |
| #215557 | `fix: 消息到达时保持 PostgreSQL 会话召回完整` | 👀 待审核 | P2，会话状态 |
| #215566 | `fix: 整会话 Stop 时清除等待中的定时任务` | 👀 待审核 | P2，会话状态 |
| #215210 | `fix: 首轮智能体回合遵守思考层级` | 👀 待审核 | P2，UX 摩擦 |
| #215081 | `fix: 阻止插件发送重复完成通知` | 👀 待审核 | P2，消息丢失 |
| #215504 | `fix: 切换回 ACP 模型时保留截图` | 👀 待审核 | P2，消息丢失 |

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| # | 标题 | 评论数 | 优先级 | 主题 |
|---|---|---|---|---|
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 在受限 ARM64 宿主机上降低 Gateway 启动内存占用 | 32 | P2 | 资源受限部署 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL inode 被替换 → B 树损坏 → SIGKILL | 25 | **P0** | **数据完整性 / 崩溃循环** |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | Beta 拒绝已废弃的 `agents.defaults.heartbeat` 配置项，在 stable 回退后删除该配置反而重新启用心跳 | 20 | **P0** | 配置迁移 / 升级路径 |
| [#181432](https://github.com/openclaw/openclaw/issues/181432) | 2026.10.5 中基础 RSS 过高（约 1.9 GB）且 SQLite 事务超时 | 18 | P1 | 内存回归 |
| [#155119](https://github.com/openclaw/openclaw/issues/155119) | 子智能体最终答案丢失（被 retention 截断）+ 重复 settle 事件 | 17 | P2 | 子智能体交付可靠性 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | 为前台 WebChat 运行提供可执行的检查点和有限让出 | 16 | P2 | 长时运行智能体 UX |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大会话上下文读取在应用模型上下文限制前扫描完整对话记录 | 16 | P1 | 性能 / 规模化 |
| [#160494](https://github.com/openclaw/openclaw/issues/160494) | 定时任务在会话轮换时的准入被拒绝，而非等待 | 15 | P2 | 调度器 / 会话生命周期 |

### 深层需求分析

- **资源受限问题：** #192547 和 #181432 均指向内存压力——这已是 ARM64 和低内存环境中的首要痛点。用户正在越来越受限的基础设施（容器、边缘设备）中部署 OpenClaw。
- **数据完整性：** #207162 是当前最严重的开放 Issue — 在 live ext4 上 WAL 文件 inode 被替换导致 B 树损坏并触发 SIGKILL。这是一起生产环境事故，目前尚未可复现地定位到根因。
- **多智能体 & 多渠道成熟度：** 多条高评论 Issue 涉及子智能体生命周期（#155119）、Claude CLI 团队（#164972）、Signal 渠道（#101793）和 Matrix E2EE（#196512），表明这些领域正在生产部署中遇到边界情况。
- **配置迁移脆弱性：** #200224 和 #211931（Control UI 更新在 npm 安装时失败）表明升级和更新路径对复杂配置场景仍存在风险。

---

## 5. Bug 与稳定性

### 关键 / P0 级 Bug

| # | 标题 | 更新于 | 修复 PR？ | 风险 |
|---|---|---|---|---|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL inode 被替换 → B 树损坏 → SIGKILL（Linux ext4） | 2026-12-08 | 无 | 数据丢失，崩溃循环 |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | Beta 拒绝已废弃的 `heartbeat` 配置键；stable 回退后删除该配置反而重新启用心跳 | 2026-12-08 | 无 | UX 发布阻断 |
| [#214065](https://github.com/openclaw/openclaw/issues/214065) | 功能需求：在 Control UI 连接提供商时提供匹配已保存密钥的选项 | 2026-12-08 | 无 | UX 摩擦 |
| [#178441](https://github.com/openclaw/openclaw/issues/178441) | 所有者 Telegram 会话被 `providerReview` 持有且无恢复操作 | 2026-12-07 | 无 | 会话状态，ux-release-blocker |

### 高优先级 / P1 级 Bug

| # | 标题 | 更新于 | 修复 PR？ | 影响 |
|---|---|---|---|---|
| [#181432](https://github.com/openclaw/openclaw/issues/181432) | 启动时基础 RSS 约 1.9 GB（ARM64，2026.10.5）；SQLite 超时 >1.5 s | 2026-12-07 | 无 | 崩溃循环，消息丢失 |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大会话上下文读取扫描完整对话记录（19–25 s）后才应用限制 | 2026-12-07 | 无 | UX 摩擦 |
| [#196512](https://github.com/openclaw/openclaw/issues/196512) | Matrix 启动期间 reload/stop 导致 E2EE 加密存储被拒绝 | 2026-12-07 | 无 | 数据丢失 |
| [#196820](https://github.com/openclaw/openclaw/issues/196820) | Control UI 在 `Element.getAnimations()` 循环中 CPU 占用 100%（macOS/Edge） | 2026-12-07 | 无 | 崩溃循环 |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) | Signal 渠道上工具调用前的助手文本被静默丢弃 | 2026-12-08 | 无 | 消息丢失 |
| [#133296](https://github.com/openclaw/openclaw/issues/133296) | 密钥应用将路由共享的 auth-profile 引用应用到智能体存储 | 2026-12-07 | 无 | 安全性，auth-provider |
| [#214279](https://github.com/openclaw/openclaw/issues/214279) | macOS 应用：启动后无菜单栏图标/窗口；Gateway 更新试用时启动中止 | 2026-12-08 | 无 | UX 发布阻断 |
| [#200148](https://github.com/openclaw/openclaw/issues/200148) | macOS `/restart`（SIGUSR2）在 gateway 关闭失败后永久挂起 | 2026-12-08 | 无 | 崩溃循环 |

### 值得关注的回归

| # | 标题 | 是否回归？ | 更新于 |
|---|---|---|---|
| [#196820](https://github.com/openclaw/openclaw/issues/196820) | 升级 2026.10.10 → 2026.11.2 后 Control UI 在 `Element.getAnimations()` 循环中卡死 | 是 | 2026-12-07 |
| [#210881](https://github.com/openclaw/openclaw/issues/210881) | 编辑隔离的 MEMORY.md/USER.md 在 2026.12.1 中不会将其恢复 | 是 | 2026-12-07 |

---

## 6. 功能需求与路线图信号

### 高互动功能需求

| # | 标题 | 评论数 | 标签 | 信号 |
|---|---|---|---|---|
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | 为前台 WebChat 运行提供可执行的检查点和有限让出 | 16 | `needs-product-decision` | 长时运行智能体可观测性 |
| [#187264](https://github.com/openclaw/openclaw/issues/187264) | 非所有者渠道请求的调用方作用域、同会话定时调度 | 12 | `needs-security-review` | 多租户 / 共享访问 |
| [#91676](https://github.com/openclaw/openclaw/issues/91676) | 可选开启 `skills.workshop.allowSandboxedAgents`，向沙盒智能体开放 skill_workshop | 11 | `needs-security-review` | 沙盒智能体可扩展性 |
| [#183966](https://github.com/openclaw/openclaw/issues/183966) | 恢复会话菜单中的"添加到工作台"；从会话标记中打开关联卡片 | 7 | `needs-product-decision` | UX 恢复 / 工作台集成 |
| [#214065](https://github.com/openclaw/openclaw/issues/214065) | 在 Control UI 连接模型或服务时提供匹配已保存密钥的选项 | 7 | `needs-product-decision` | UX 简化 |

### 路线图信号分析

综合来看，#138990（检查点机制）、#187264（调用方作用域调度）、#91676（沙盒智能体技能）以及活跃中的 PR #214877（Notion 知识导入）表明团队正在投资**长时运行智能体可靠性**和**知识/工作空间集成**。安全性敏感 Issue（#187264、#91676、#133296）则说明企业级部署需求正在增长。PR #215320（LanceDB 记忆导入）和 #214877（Notion）共同指向**知识图谱**作为近期功能集群的清晰定位。

---

## 7. 用户反馈摘要

### 痛点（反复出现的主题）

1. **受限宿主机上的内存问题** — 内存小于 1 GiB 的 ARM64 部署在 Gateway 启动时即触发 OOM，远在首个模型响应之前。这对边缘/容器用例是一个重大阻碍。
2. **Linux 上 SQLite WAL 脆弱性** — #207162 中的生产事故（WAL inode 替换 → 数据损坏）在资源压力下动摇了用户对状态数据库稳健性的信心。
3. **升级路径摩擦** — Beta → stable 升级时已废弃配置键导致失败（#200224）。Control UI 更新在 npm 安装时失败（#211931）。用户反馈配置迁移并非总是向后兼容。
4. **长会话性能劣化** — 超过 10,000 条事件或 64 MiB 上下文的会话，在预压缩内存刷新时失败（#212774）、上下文读取耗时 19–25 s（#185111）、内存膨胀至约 1.9 GB（#181432）。
5. **多智能体交付可靠性** — 子智能体最终答案被带有 `truncated-by-retention` 标记的存根丢失（#155119），重复的 settle 事件导致 `deliveryStatus` 始终为 `pending`。
6. **macOS 稳定性** — 两条 macOS 专属 bug（Control UI 动画循环、SIGUSR2 重启挂起）正在造成用户可见的干扰。

### 正面信号

- 重启后聊天连续性（#211352、#212145、#212137）是当前 beta 中深受好评的改进。
- PostgreSQL 会话召回修复（#215557）和恢复预算修复（#215562）解决了 PostgreSQL 后端部署的可靠性担忧。
- 侧边栏性能改进（#215567）将 p95 延迟从约 471 ms 降至约 287 ms，受到了广泛认可。

---

## 8. 积压关注

### 需要维护者关注的长期待回复 Issue

| # | 标题 | 积压时长 | 最后更新 | 优先级 | 缺口 |
|---|---|---|---|---|---|
| [#141017](https://github.com/openclaw/openclaw/issues/141017) | `sessions_spawn` dashboard-channel 子智能体继承父级工具授权绑定 → 始终失败 | 约 3 个月 | 2026-12-07 | P1，`needs-security-review` | 回复缺口 100%；100% 可复现 |
| [#141295](https://github.com/openclaw/openclaw/issues/141295) | 中断/取消的待处理输入的 TTL 或手动清除 — 主动破坏模型行为 | 约 3 个月 | 2026-12-07 | P2，`needs-live-repro` | `needs-live-repro` 标签可能形成阻塞；影响已有文档记录 |
| [#157182](https://github.com/openclaw/openclaw/issues/157182) | Control UI 将所有用户引导至 `/chat/main`，当环境主会话不可见时无限重试 | 约 2.5 个月 | 2026-12-07 | P1，`needs-security-review` | 安全性 + UX 摩擦；影响所有非所有者用户 |
| [#164972](https://github.com/openclaw/openclaw/issues/164972) | claude-cli 多智能体团队：`tree/all` 下端到端可见性矩阵失效 | 约 2 个月 | 2026-12-07 | P2，`needs-product-decision` | 复杂多智能体协调；2026.10.5 部分解决 |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) | Gateway 发起的运行无法声明回复可选；`NO_REPLY` 被回退文本替代 | 约 1 个月 | 2026-12-07 | P2，`needs-product-decision` | 需要对 `NO_REPLY` 语义作出产品决策 |
| [#211931](https://github.com/openclaw/openclaw/issues/211931) | Control UI 更新在 npm 安装时失败，提示"No Git release is available for this channel" | 约 4 天 | 2026-12-07 | P0，`maturity:stable` | 阻断 npm 用户的稳定版发布；CLI 有变通方案 |

---

*数据来源：OpenClaw 公开 GitHub 数据 — openclaw/openclaw — 2026-12-08*

---

## 横向生态对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the entire report while preserving the Markdown structure, tables, formatting, and technical terms. I should use natural technical Chinese register.

Let me translate section by section carefully.

Key things to remember:
- Keep URLs, version tags, repo slugs, PR/issue numbers as-is
- Use natural Chinese technical register
- Preserve all Markdown formatting (tables, headings, lists, bold, etc.)
- No preamble or explanation - just the translation

Let me go through it carefully.
</think>


# Personal AI Agent 开源生态——跨项目对比报告

*2026年12月8日*

---

## 1. 生态概览

个人 AI 助手和 Agent 开源生态正处于**快速架构分叉与收敛同步进行**的阶段。各项目正沿两条轴线分化：部署场景（本地/沙箱化 vs. 服务器/多租户）和协议理念（私有 ACP vs. 新兴 A2A 标准）。五个项目共同面临的技术痛点——SQLite 稳定性、上下文窗口管理、多渠道消息投递、凭证安全——表明整个领域共同撞上了同一道工程天花板。社区反馈闭环正在收紧，最活跃的项目中，用户报告在数小时内即可转化为可追踪的 PR。正在浮现的不是一个单一体"AI Agent"类别，而是一片高度碎片化的专业运行时阵列，每个项目解决同一个难题的不同切面：如何让自主 AI 行为在生产规模下做到可靠、可观测且可控。

---

## 2. 活跃度对比

| 指标 | **OpenClaw** | **Hermes Agent** | **IronClaw** | **QwenPaw** | **ZeroClaw** |
|---|---|---|---|---|---|
| **Issue 更新（24h）** | 500 | 50 | 1 | 18 | 11 |
| — 开启/活跃 | 288 | — | 1 | 14 | 11 |
| — 已关闭 | 212 | — | 0 | 4 | 0 |
| **PR 更新（24h）** | 500 | 50 | 12 | 45 | 50 |
| — 开启 | 235 | 38 | 0 | 35 | 48 |
| — 已合并/关闭 | 265 | 12 | 12 | 10 | 2 |
| **新版本发布（24h）** | 1 | 0 | 0 | 0 | 0 |
| — 最新版本 | v2026.12.6-beta.2 | v0.23.6 (canary 构建失败) | 1.4.1-rc.2 | 2.3.1-beta.2 | v0.9.0 (stable) |
| **PR 合并率** | 53.0% | 24.0% | **100.0%** | 22.2% | 4.0% |
| **Bug 报告（P0/P1）** | 7 个活跃 | 5 个活跃 | 0 个活跃 | 4 个活跃 | 5 个活跃 |
| **安全漏洞（开启）** | 0 | 0 | 0 | 2 | 2 |
| **健康度评分（综合）** | 🟡 中等偏上 | 🟡 中等 | 🟢 高 | 🟠 中等 | 🟡 中等 |

**评分说明：**
- **OpenClaw**：原始活跃度极高，但有 7 个高危/严重级别 Bug 处于开启状态，包括数据完整性和崩溃循环问题
- **Hermes Agent**：吞吐量适中；桌面端重设计引发的回归问题以及失败的 canary 构建影响了稳定性预期
- **IronClaw**：当日合并率最高（100%），但活跃量极低——小团队作业或聚焦冲刺阶段
- **QwenPaw**：活跃度高，但最新 beta 版存在回归问题，安全漏洞刚刚修复，对话记录膨胀问题尚未修复
- **ZeroClaw**：50 个 PR 中 48 个仍处于开启状态，表明存在审查瓶颈或有意积累功能待发布

---

## 3. OpenClaw 的定位

### 相比同类项目的优势

OpenClaw 拥有**显著的数量级优势**——其 24 小时活跃度（500 条 Issue + 500 个 PR）是第二活跃项目的 10 倍，表明其贡献者基数最大，或活动标签自动化程度最高。它也是**今日唯一发布新版本的项目**，展现出积极的发布节奏而非功能积压等待。其多渠道支持（Signal、Matrix、Discord、Telegram、Slack、飞书）比任何同类项目都更全面，今日还新增了 Signal 专属修复和 Matrix E2EE 工作。v2026.12.6-beta.2 中的对话连续性改进（跟进、子 Agent 结果通过重启保留请求者作用域访问）解决了一个没有哪个同类项目明确处理过的可靠性问题。

### 技术路线差异

| 维度 | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **状态后端** | SQLite（WAL 模式） | SQLite | SQLite | SQLite | SQLite |
| **沙箱策略** | Docker / Gateway | 独立 serve 进程 | 持久化 Pi 沙箱（默认） | ACP runner 隔离 | ACP runner 隔离 |
| **上下文策略** | 配置键（部分已失效） | 主动摘要 | 基于阈值的压缩 | Token 预算 | PR 中的回合末摘要 |
| **多 Agent** | 子 Agent 生命周期 + Claude CLI teams | 主动性路由 | MCP 内存提供者 | 每 runner 独立选模型 | A2A 协议抽取 |
| **多渠道** | Signal, Matrix, Discord, Telegram, Slack, 飞书, iOS, macOS, Web UI | 桌面 Shell、cron | CLI 为主 | 控制台 + Hub | 渠道面包屑系统 |
| **发布模式** | 滚动 Beta | Canary + Stable | RC 预发布 | Beta 带回归问题 | Stable + master 滚动 |

### 社区规模对比

OpenClaw 的单条 Issue 和 PR 评论数比同类项目高出 5–10 倍，渠道多样性（Signal、Matrix、Slack、Telegram、iOS、macOS、Web UI）表明其用户基础横跨消费者和企业部署场景。Hermes Agent 的桌面端重设计和插件目录表明其定位是桌面优先、开发者生态导向。IronClaw 活动精简、合并率 100% 表明核心团队规模小而纪律严明。QwenPaw 的活跃量主要由 CLI 和控制台用户在 beta 测试中反馈 Bug 驱动。ZeroClaw 的 48 个开启 PR 对比 2 个合并，表明贡献者生成 PR 的速度快于维护者审查速度。

---

## 4. 共同技术聚焦领域

### A. 上下文窗口管理——五个项目均有涉及

这是整个生态中讨论最集中的单一问题。五个项目均在处理或主动构建上下文压缩功能：

| 项目 | 机制 | 状态 |
|---|---|---|
| **OpenClaw** | 配置键（`context_compression.*`, `history_pruning.keep_recent`） | **已失效**——已知缺口，对 #10781 等效 Issue 有 6 条评论 |
| **Hermes Agent** | 上下文满时对早期回合进行摘要 | PR #12038（XL，风险等级高）进行中 |
| **IronClaw** | 基于阈值的压缩，根据模型窗口推导参数 | 4 个压缩相关 PR 全部于今日合并 |
| **QwenPaw** | Token 预算 + 探索模式 | Issue #9119 已提交；尚无 PR |
| **ZeroClaw** | 回合末摘要压缩，Token 预算主动压缩 | 两个 PR 进行中（#12038, #13123） |

整个生态共同认识到静态配置键方式已不够用，自适应、模型窗口感知的压缩才是正确方向。五个项目的收敛表明行业标准很可能从其中一个实现中率先诞生。

### B. SQLite 高压下稳定性——OpenClaw、ZeroClaw、QwenPaw

| 项目 | 问题 | 严重程度 |
|---|---|---|
| **OpenClaw** | WAL inode 替换 → B-tree 损坏 → SIGKILL（#207162） | P0 |
| **ZeroClaw** | 对话记录膨胀（最新版膨胀 30 倍，#9061） | P1 |
| **QwenPaw** | 对话存储从 203 MB 膨胀至 6 GB 的回归 | 高 |
| **IronClaw** | 工作区路径边界不一致 | 中 |

这些问题都不是 SQLite 的根本限制——而是 WAL 管理、压缩时机和沙箱环境中路径边界强制执行的操作层面问题。

### C. 凭证与安全加固——QwenPaw、ZeroClaw、OpenClaw

三个项目今日均有活跃的安全相关工作：

- **QwenPaw**：API 密钥在 Agent 输出中以明文暴露（#9122）→ 修复 PR #9132 已提交
- **ZeroClaw**：RUSTSEC-2026-0649 已修补，但固件锁文件仍存在漏洞（#13127）
- **OpenClaw**：Secrets apply 路由将 auth-profile 引用共享至 Agent store（#133296，`needs-security-review` 标签）

这是一个跨项目的信号：AI Agent 运行时正在处理越来越多的凭证材料，而输出清理尚未在整个生态中标准化。

### D. 多 Agent 协调——OpenClaw、ZeroClaw、Hermes Agent、QwenPaw

| 项目 | 方案 |
|---|---|
| **OpenClaw** | 子 Agent 生命周期、子 Agent 结果保留、Claude CLI teams |
| **Hermes Agent** | 主动性路由器、能力层级的 cron 作业审批 |
| **ZeroClaw** | A2A 协议抽取为独立 crate（#11712） |
| **QwenPaw** | 每 runner 独立选择外部 ACP Agent 的模型 |
| **IronClaw** | 通过 MCP 接入的可配置内存提供者 |

### E. 调度器与后台任务可靠性——OpenClaw、Hermes Agent、ZeroClaw

- **OpenClaw**：会话轮转时 cron 作业在准入阶段被拒绝（#160494）
- **Hermes Agent**：cron worker 遇到瞬态 WS 故障即退出（#157341）；Windows 上 lazy installs 失效（#166075）
- **ZeroClaw**：渠道回合在 max_iterations 触达后仍持续重复前导文本（#13130）

---

## 5. 差异化分析

### 目标用户与部署理念

| 项目 | 主要用户画像 | 部署模式 |
|---|---|---|
| **OpenClaw** | 高级用户、自托管玩家、多渠道通信者 | 服务端 + 消费者渠道桥接 |
| **Hermes Agent** | 桌面为中心的开发者和高级用户 | 桌面优先 + cron/调度器集成 |
| **IronClaw** | 安全意识强、沙箱化环境运维者 | 持久化 Docker 沙箱，CLI 为主 |
| **QwenPaw** | CLI 优先的开发者、Hub 平台用户 | ACP runners，控制台/Web 界面 |
| **ZeroClaw** | 多渠道企业部署、协议实现者 | 渠道抽象层，面向 A2A |

### 技术架构分化

**OpenClaw** 与 **ZeroClaw** 架构相似度最高——均使用 ACP（或变体），均运行 SQLite 支撑的状态管理，均支持多渠道路由——但在沙箱策略上分化明显：OpenClaw 将 Agent 运行在 Gateway 进程中，而 ZeroClaw 将其隔离在 ACP runner 内。

**IronClaw** 在架构上最具辨识度，将嵌入式 Pi 沙箱循环作为启动默认配置，通过 MCP 实现内存提供者的可插拔性。其工作区边界强制机制——尽管今日报告了 Shell 工具缺口——比任何同类项目都更严格。

**QwenPaw** 的差异化在于 Hub/平台概念（共享工作区、通过 SSH 访问远程 Agent），是唯一明确面向团队共享运行时环境而非个人或服务端部署的项目。

**Hermes Agent** 的差异化在于其插件生态（版本化插件发布的插件目录模式）和桌面 Shell 作为一等公民的用户体验界面，是五个项目中最具"应用感"的。

---

## 6. 社区动能与成熟度

### 活跃度层级

| 层级 | 项目 | 特征 |
|---|---|---|
| **超大规模** | **OpenClaw** | >500 事件/天，Bug 量高，发布节奏快，社区驱动 triaging |
| **高吞吐** | **Hermes Agent**、**QwenPaw**、**ZeroClaw** | 10–50 事件/天，PR 审查活跃，回归管理，特性管线 |
| **聚焦冲刺** | **IronClaw** | 1–12 事件/天，100% 关闭率，小而专注的团队，架构持续成熟 |

### 迭代成熟度评估

| 项目 | 发布节奏 | 回归处理 | Bug → PR 速度 |
|---|---|---|---|
| **OpenClaw** | 每周 Beta，按需 Stable | 活跃（多个 P0 跟踪中） | 数小时到数天 |
| **Hermes Agent** | Canary + Stable | 吃力（桌面重设计回归问题） | 数天 |
| **IronClaw** | RC 预发布 | 优秀（攻击面小） | 当日 |
| **QwenPaw** | Beta 伴随回归 | 薄弱（30 倍膨胀问题 4 天未修复） | 数天到数周 |
| **ZeroClaw** | Stable + master 滚动 | 尚可（数小时内完成安全补丁） | 数天 |

**趋于稳定：** IronClaw 和 OpenClaw 均表现出架构趋于稳定的迹象——OpenClaw 通过其全面的 Issue 生命周期管理，IronClaw 通过小团队纪律性交付。

**快速迭代中：** QwenPaw 和 Hermes Agent 处于积极重构阶段（桌面重设计、Beta 回归管理），态势健康但带来短期不稳定。

**架构拐点：** ZeroClaw 的 48 个开启 PR，包括三个 XL 级别重构（A2A 抽取、会话后端契约、上下文摘要），表明该项目正在逼近一个大版本边界。

---

## 7. 趋势信号

从跨项目社区反馈中提炼出以下模式，有望定义生态未来 6–12 个月的走向：

### 7.1 自适应上下文管理将成为标准功能

每个项目都在向模型窗口感知、动态上下文压缩的方向收敛。静态配置键驱动的压缩时代正在终结。先实现主动式、难度自适应的摘要功能的项目将定义标准。**ZeroClaw 和 Hermes Agent 目前最接近可生产化的实现。**

### 7.2 沙箱隔离已成为默认部署假设

从 IronClaw 的 Pi 沙箱默认配置，到 OpenClaw 的 Gateway 隔离，到 QwenPaw 的 ACP runner 模型，整个生态已集体转向进程外 Agent 执行。这带来了安全性与可靠性方面仍在解决中的影响（工作区边界缺口、资源压力、状态序列化）。

### 7.3 可插拔记忆与知识系统正在成为差异化要素

三个项目（Hermes Agent、IronClaw、OpenClaw）正在积极投入可插拔内存提供者——MCP 接入（IronClaw）、LanceDB 可导入（OpenClaw）、Notion 导入（OpenClaw）。这预示着一个未来：Agent 携带跨部署和跨提供商的可迁移持久知识图谱。

### 7.4 安全攻击面扩张速度快于缓解措施

五个项目同时在处理凭证暴露、认证 Profile 泄露和 E2EE 密钥管理问题。一个能读取消息、写入文件、调用工具、跨多渠道管理会话的 AI Agent，其攻击面扩张速度正在超过安全审查流程的速度。**这对生产部署而言是最高风险趋势。**

### 7.5 多 Agent 协议标准化即将到来

ZeroClaw 的 A2A crate 抽取、OpenClaw 的子 Agent 生命周期工作、QwenPaw 的每 runner 选模型，共同发出一个信号：生态需要一个共享的多 Agent 通信协议。A2A 标准（ZeroClaw 已引用）是最可能的候选，早期采用的项目将获得互操作性红利。

### 7.6 企业级调度仍是未被充分探索的领域

后台任务可靠性——能扛过会话轮转、瞬态网络故障和 Gateway 重启的 cron 作业——是三个项目的痛点，但在所有项目中结构性成熟度仍然不足。对于依赖定时自主行为的企业部署而言，这是一个重大缺口。

### 7.7 平台特定问题正在增多

macOS 专属 Bug（OpenClaw）、ARM64 滞后（QwenPaw）、Windows cron 问题（Hermes Agent）、UOS20/Edge 兼容性（QwenPaw）表明，生态正从纯服务端向多平台迁移的速度，比平台特定代码路径的成熟速度快得多。

---

*跨项目分析基于 openclaw/openclaw、NousResearch/hermes-agent、nearai/ironclaw、agentscope-ai/QwenPaw 及 zeroclaw-labs/zeroclaw 的公开 GitHub 数据。所有评估均反映截至 2026 年 12 月 8 日的 24 小时活动窗口。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the English technical report about Hermes Agent into Simplified Chinese. I need to:

1. Translate all the text content into natural, fluent Simplified Chinese
2. Preserve the exact Markdown structure (headings, tables, lists, etc.)
3. Keep technical identifiers, URLs, version numbers, issue numbers etc. as-is
4. Use a natural technical Chinese register appropriate for a Chinese developer newsletter
5. Output ONLY the translation, no preamble or explanation

Let me carefully translate this piece by piece, maintaining the structure and using appropriate Chinese technical terminology.

Key terms to translate consistently:
- Canary release → 金丝雀发布
- Issue/PR → Issue（保持英文，GitHub术语）
- Plugin → 插件
- Desktop → Desktop（保持英文，指项目名/界面名）
- Session → Session/SessionDB（保持英文，必要时加括号译名）
- Cron → Cron（保持英文，定时任务系统）
- Gateway → Gateway（保持英文）
- Webhook → Webhook（保持英文）
- Hot topic → 热门话题
- Bug → Bug（保持英文）
- Feature request → 功能请求
- Roadmap → 路线图
- Community → 社区
- Release → 版本/发布
- Merge → 合并
- PR → PR（保持英文）

Let me translate section by section carefully.
</think>


# Hermes Agent 项目日报 — 2026-12-08

---

## 1. 今日概览

Hermes Agent 项目保持**极高活跃度**，过去 24 小时内共有 50 个 Issue 和 50 个 PR 有所更新。当前项目正处于 Desktop 重新设计上线后的密集优化期（v0.23.6 已作为默认 Shell），这从多个回归问题跟踪和插件兼容性更新中可以佐证。今日最大的社区关注点是一场失败的金丝雀发布（v0.23.6，共 10 个红桩），与此同时维护团队正在积极合并 Desktop、cron 和插件目录相关的修复。总体健康评估：**开发活跃，存在稳定性问题，正在处理中**。

---

## 2. 版本发布

**今日无新版本。**

最近的稳定版本应为 **v0.23.6**（根据金丝雀发布追踪记录），不过该金丝雀运行以失败告终。等待正式版本发布的用户请关注 releases 页面。

---

## 3. 项目进展

### 今日合并/关闭的 PR（12 个）

| PR | 标题 | 领域 |
|----|------|------|
| [#166039](https://github.com/NousResearch/hermes-agent/pull/166039) | refactor(plugins): move google model-provider plugin to official catalog for v1.0.0 | Auth, Config |
| [#164687](https://github.com/NousResearch/hermes-agent/pull/164687) | plugin-catalog: add workouter | MCP, Auth |
| [#165587](https://github.com/NousResearch/hermes-agent/pull/165587) | plugin-catalog: bump enhance-prompt to 0.8.1 | Compression, Bugfix |

### 今日新建的 PR（38 个）—— 重点新增

| PR | 标题 | 影响范围 |
|----|------|----------|
| [#166078](https://github.com/NousResearch/hermes-agent/pull/166078) | fix(desktop): keep gateway group chat tabs distinct | Desktop UX |
| [#166076](https://github.com/NousResearch/hermes-agent/pull/166076) | fix(agent): don't read /models token limits as per-token pricing | Agent, Config |
| [#166075](https://github.com/NousResearch/hermes-agent/pull/166075) | fix(cron): disable lazy installs for Windows cron script trees | Cron, Windows |
| [#166073](https://github.com/NousResearch/hermes-agent/pull/166073) | perf(desktop): keep a long turn's bubbles on screen when it settles | Desktop 性能 |
| [#166079](https://github.com/NousResearch/hermes-agent/pull/166079) | feat(plugin-catalog): update data to 0.1.9 | 插件目录 |
| [#158289](https://github.com/NousResearch/hermes-agent/pull/158289) | feat(cron): approve model-made jobs by capability tier; cron.proactive switch | Cron, Proactivity |

**主题归纳**：Desktop UX 打磨、插件生态维护、cron 系统增强。

---

## 4. 社区热门话题

### 参与度最高的讨论

**1. 金丝雀发布失败 — Issue [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)**
- **评论数：** 46 | **状态：** OPEN | **优先级：** P2
- **摘要：** 金丝雀发布 `canary.20261208T064730Z-v0.23.6` 以 10 个红桩告终。自动化追踪 Issue 正在由社区共同调试。
- **潜在需求：** 发布流水线稳定性和 v0.23.6 推送信心。

**2. RFC：可插拔 SessionDB Provider — Issue [#23717](https://github.com/NousResearch/hermes-agent/issues/23717)**
- **评论数：** 30 | ** Reactions：** 👍 11 | **状态：** OPEN | **优先级：** P2
- **摘要：** 提议将目前仅支持 SQLite 的 `state.db` 改造为可插拔后端（PostgreSQL、MySQL），以避免多实例同时更新时的冲突问题。
- **潜在需求：** 生产级可靠性与多实例部署支持。

**3. Hermes 的主动性 — Issue [#158538](https://github.com/NousResearch/hermes-agent/issues/158538)**
- **评论数：** 21 | **状态：** OPEN | **优先级：** P3
- **摘要：** 让 Hermes 能够根据自然语言线索主动安排提醒/跟进任务，并通过用户审批卡片确认。
- **潜在需求：** 从被动响应转向预见性助手行为。

---

## 5. Bug 与稳定性

### 按严重程度排列的活跃 Bug

**P1 — 严重**
*（今日无）*

**P2 — 高**

| Issue | 标题 | 评论数 | 修复 PR？ |
|-------|------|--------|-----------|
| [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) | Canary release v0.23.6 is red (10 jobs) | 46 | — |
| [#157341](https://github.com/NousResearch/hermes-agent/issues/157341) | Cron worker exits on transient WS failure, leaves job paused | 8 | — |
| [#96715](https://github.com/NousResearch/hermes-agent/issues/96715) | `hermes config set` false warning on 242 runtime-read config keys | 7 | — |
| [#148581](https://github.com/NousResearch/hermes-agent/issues/148581) | session.resume fails for classes of stored sessions | 4 | — |
| [#166028](https://github.com/NousResearch/hermes-agent/issues/166028) | Power loss/in unclean restart loses conversations or fences behind unusable pause gate | 1 | — |
| [#166078](https://github.com/NousResearch/hermes-agent/pull/166078) | *(PR)* fix(desktop): keep gateway group chat tabs distinct | — | Open |

**P3 — 中**

| Issue | 标题 | 评论数 |
|-------|------|--------|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | Desktop redesign bugs, UX problems and regressions | 6 |
| [#164405](https://github.com/NousResearch/hermes-agent/issues/164405) | Gateway restart mid-turn pauses conversations indefinitely on messaging platforms | 1 |
| [#166023](https://github.com/NousResearch/hermes-agent/issues/166023) | Multiplex gateway: bare /webhooks/<route> scripts fail with UnscopedSecretError | 1 |

**重点回归追踪：**
- Issue [#164494](https://github.com/NousResearch/hermes-agent/issues/164494)：追踪 `feat(serve): run standalone serve/dashboard chats in the gateway by default` 合入后的回归问题（12 月 5 日合入）。

---

## 6. 功能请求与路线图信号

### 高参与度功能请求

| Issue | 标题 | 评论数 | 近期实现可能性 |
|-------|------|--------|----------------|
| [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) | RFC: Pluggable SessionDB Provider (PostgreSQL, MySQL) | 30 | 中 — RFC 进行中，需决策 |
| [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) | Proactivity in Hermes | 21 | 高 — PR #158289 进行中 |
| [#103504](https://github.com/NousResearch/hermes-agent/issues/103504) | CarPlay support for iOS companion app | 1 | 低 — 远期路线图 |
| [#166017](https://github.com/NousResearch/hermes-agent/issues/166017) | /reload prompt — rebuild system prompt without restart | 1 | 高 — 今日已关闭，即将合入 |

### 基础设施方向信号
- **插件生态扩张**：今日多个目录更新（data 0.1.9、whiteboard 0.1.11、voice-lab 0.6.0、toolsmith 1.0.2 等）
- **会话管理重构**：活跃讨论（#23717）及 Bug 修复（#148581、#141967）表明会话韧性改进即将到来
- **消息平台优化**：RFC [#166029](https://github.com/NousResearch/hermes-agent/issues/166029) 提议移除 Discord/Telegram 上 `unknown_execution` 的暂停门控

---

## 7. 用户反馈摘要

### 痛点

1. **Desktop 重新设计问题**（Issue [#163051](https://github.com/NousResearch/hermes-agent/issues/163051)）
   - 用户反馈重新设计上线后存在 UX 回归
   - 触摸/悬停行为未针对移动端 WebApp 适配

2. **会话可靠性**（Issues [#148581](https://github.com/NousResearch/hermes-agent/issues/148581)、[#166028](https://github.com/NousResearch/hermes-agent/issues/166028)）
   - 断电场景导致工作无声丢失
   - Resume 功能对多类会话失效

3. **配置项困惑**（Issue [#96715](https://github.com/NousResearch/hermes-agent/issues/96715)）
   - `hermes config set` 对合法配置键发出警告，引发用户困惑

4. **iOS 多行输入**（Issue [#156562](https://github.com/NousResearch/hermes-agent/issues/156562)）
   - 移动端 WebApp 用户无法输入多行消息（回车键直接发送）

### 正面信号
- 插件生态蓬勃发展，社区贡献活跃
- 性能改进（气泡停留修复 [#166073]）获得好评
- 功能丰富度获认可（语音、Kanban、OSINT 地图等集成）

---

## 8. 积压待办关注

### 长期未回应但重要的 Item

| Issue | 时长 | 标题 | 状态 |
|-------|------|------|------|
| [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) | ~7 个月 | RFC: Pluggable SessionDB Provider | OPEN，需决策 |
| [#103504](https://github.com/NousResearch/hermes-agent/issues/103504) | ~3 个月 | CarPlay support for iOS | OPEN，P3 |
| [#64662](https://github.com/NousResearch/hermes-agent/issues/64662) | ~5 个月 | llm_execution middleware blocking | OPEN，需 review |
| [#141967](https://github.com/NousResearch/hermes-agent/issues/141967) | ~1.5 个月 | recover_local_sessions restores ended sessions | OPEN，P2 |

### 待 Review/合并的 PR

| PR | 时长 | 标题 | 阻塞状态 |
|----|------|------|----------|
| [#158289](https://github.com/NousResearch/hermes-agent/pull/158289) | ~18 天 | feat(cron): approve model-made jobs by capability tier | 暂停中 |
| [#151746](https://github.com/NousResearch/hermes-agent/pull/151746) | ~29 天 | feat(catalog): add remote connection to openinvest | 需 review |
| [#165363](https://github.com/NousResearch/hermes-agent/pull/165363) | ~1 天 | feat(plugin-catalog): add Chatway plugin | 新提交 |

---

*本日报生成日期：2026-12-08。数据来源：NousResearch/hermes-agent GitHub 活动动态。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code, project names, repository slugs, usernames, version tags, file paths, API/config identifiers as-is
4. Use natural technical Chinese - not literal word-for-word
5. The register should be that of a Chinese developer newsletter

Let me translate this carefully:

---

# IronClaw Project Digest — 2026-12-08

## 1. Today's Overview

IronClaw (nearai/ironclaw) 在 2026-12-08 表现出强劲的开发活跃度，**12 个 pull requests 合并/关闭**，**零新版本发布**。项目持续在沙箱执行、内存可插拔性和消息压缩方面取得重要架构进展。今日合并的全部 12 个 PR 均由核心贡献者 serrrfirat 关闭/合并，表明项目正协调推进 v1.4.1 里程碑。有一个活跃的 issue 仍处于开放状态，揭示了工作区路径限制方面可能存在的文档缺口。

---

## 2. Releases

**无。** 今日无新版本发布。最近的版本活动记录为 PR #8110（2026-09-23），发布了候选版本 **1.4.1-rc.2**。

---

## 3. Project Progress

今日有十二个 PR 合并/关闭，涵盖多个功能领域：

| PR | 范围 | 概要 |
|----|-------|---------|


| [#7396](https://github.com/nearai/ironclaw/pull/7396) | channels | Slack 和 Telegram 的通用渐进式预览功能 |
| [#7455](https://github.com/nearai/ironclaw/pull/7455) | cli | 当 cwd 与 skill roots 重叠时回退到默认工作区（关闭 #7431） |
| [#7648](https://github.com/nearai/ironclaw/pull/7648) | runtime | 添加 ACP harness 执行器 |
| [#7661](https://github.com/nearai/ironclaw/pull/7661) | memory | 添加 MCP 支持的记忆系统 |

---

## 4. Notable Changes

今日的合并工作集中在增强平台的核心功能。Slack 和 Telegram 的集成得到了改进，而工作区管理逻辑也得到了优化，确保了更清晰的权限控制。执行器方面新增了 ACP harness，同时记忆系统现在支持 MCP 协议。

---

## 5. Memory & MCP Integration

内存插件系统现已支持 MCP 后端，允许通过配置文件进行绑定，而不再依赖工厂模式。这为用户提供了更灵活的内存配置选项。

---

## 6. Sandbox Security Improvements

沙箱隔离方面取得了显著进展。三项 PR 直接推进了持久性 Docker 沙箱策略，使 Pi agent-core worker 成为默认启动模式。

---

## 7. QA & Stability

最近的压缩修复解决了超大对话处理和摘要输入边界的问题，这些改进应该会增强长时间会话的可靠性。

---

## 8. Feature Requests & Roadmap

项目正在向 v1.4.1 迈进，主要方向包括：将 Docker 沙箱作为默认执行环境、通过配置文件启用 MCP 后端内存提供者，以及根据模型实际上下文窗口动态调整压缩阈值。

---

## 9. User Feedback

用户反馈主要围绕工具间安全边界的一致性期望。shell 工具和工作区限制之间的差异是用户关注的重点，这种不一致性可能影响用户对平台隔离能力的信任。

---

## 10. Backlog Watch

项目积压工作中，当前进度包括 #8175 的分流和修复、#8075 沙箱默认行为的验证，以及 #7431 问题的后续确认。

---

*IronClaw 项目 GitHub 数据摘要。所有链接指向 https://github.com/nearai/ironclaw。*
</think>


# IronClaw 项目摘要 — 2026-12-08

## 1. 今日概览

IronClaw (nearai/ironclaw) 在 2026-12-08 展现出强劲的开发活跃度，**合并/关闭了 12 个 pull requests**，**无新版本发布**。项目在沙箱执行、内存可插拔性和消息压缩方面持续推进重大架构演进。今日合并的全部 12 个 PR 均由核心贡献者 serrrfirat 关闭/合并，表明项目正协调推进 v1.4.1 里程碑。目前有一个活跃的 issue 仍处于开放状态，反映了工作区路径限制方面可能存在的文档缺口。

---

## 2. 版本发布

**无。** 今日无新版本发布。最近的版本动态是 PR #8110（2026-09-23），发布了候选版本 **1.4.1-rc.2**。

---

## 3. 项目进展

今日共有十二个 PR 合并/关闭，涵盖多个功能领域：

| PR | 范围 | 概要 |
|----|-------|---------|
| [#7396](https://github.com/nearai/ironclaw/pull/7396) | channels | Slack 和 Telegram 的通用渐进式预览功能 |
| [#7455](https://github.com/nearai/ironclaw/pull/7455) | cli | 当 cwd 与 skill roots 重叠时回退到默认工作区（关闭 #7431） |
| [#7648](https://github.com/nearai/ironclaw/pull/7648) | runtime | 新增 ACP harness 执行器 |
| [#7661](https://github.com/nearai/ironclaw/pull/7661) | memory | MCP 后端内存提供者 — 基于配置的绑定机制 |
| [#7908](https://github.com/nearai/ironclaw/pull/7908) | sandbox/loop | 在持久化用户沙箱中试验规范执行器 |
| [#7958](https://github.com/nearai/ironclaw/pull/7958) | learning | 新增共享评审路由器 |
| [#7974](https://github.com/nearai/ironclaw/pull/7974) | threads | 安全地为未标记的观察添加项目标签 |
| [#7975](https://github.com/nearai/ironclaw/pull/7975) | compaction | 强化超大回合截断逻辑 |
| [#7976](https://github.com/nearai/ironclaw/pull/7976) | compaction | 根据模型窗口动态推导压缩阈值 |
| [#7978](https://github.com/nearai/ironclaw/pull/7978) | compaction | 限制累积摘要器的输入长度 |
| [#8075](https://github.com/nearai/ironclaw/pull/8075) | sandbox | 将嵌入式 Pi 沙箱循环设为启动默认项 |
| [#8110](https://github.com/nearai/ironclaw/pull/8110) | release | 发布 1.4.1-rc.2 |

**核心主题：**
- **沙箱隔离**：三个 PR（#7908、#8075、#7648）共同推进持久化 Docker 沙箱策略，Pi agent-core worker 现已成为默认启动模式。
- **内存可插拔**：#7661 引入 MCP 后端内存提供者，通过配置文件而非代码变更实现绑定，开创了配置驱动内存系统的先河。
- **压缩硬化**：四个 PR（#7974–#7978）完善了消息截断、摘要器输入边界和模型窗口推导逻辑，显著提升长对话场景的稳定性。

---

## 4. 社区热点

### 最活跃 Issue

| Issue | 作者 | 状态 | 评论数 | 概要 |
|-------|--------|--------|----------|---------|
| [#8175](https://github.com/nearai/ironclaw/issues/8175) | Android-Login-Analysis | **开放** | 1 | Shell 工具在 write_file 拒绝的地方写出了工作区（文档未说明限制仅适用于文件工具） |

**分析：** 这是过去 24 小时内唯一更新的 issue。报告者指出了一个不一致性：`builtin__shell` 允许向工作区外部写入，而 `builtin__write_file` 则强制执行路径限制——但文档并未说明这一差异。这是一个**面向用户的文档缺口**，同时也暴露了工具实现之间潜在的安全边界不一致。目前有 1 条评论，尚未获得 maintainer 的回应。

---

## 5. Bug 与稳定性

### 活跃 Bug 报告

| Issue | 严重程度 | 领域 | 概要 |
|-------|----------|------|---------|
| [#8175](https://github.com/nearai/ironclaw/issues/8175) | **中** | 内置工具、沙箱 | Shell 工具绕过了 write_file 强制执行的工作区路径限制 |

**详情：**
- **环境**：本地（克隆 ironclaw），版本 b011eb3（v1.4.1）
- **QA 测试日期**：2026-11-26
- **根因假设**：`builtin__shell` 未强制执行与文件工具（`builtin__write_file`）相同的工作区边界限制，且这一差异在文档中未予说明。
- **修复状态**：尚无关联的 PR。这是一个 `fix(builtin)` PR 的候选。

**稳定性注记**：今日合并的压缩相关修复（#7975、#7976、#7978）直接解决了超大回合处理和摘要器输入边界方面的长期问题，将有效提升长时间运行会话的可靠性。

---

## 6. 特性请求与路线图信号

今日无新的特性请求 issue，但合并的 PR 清晰揭示了项目的演进方向——**v1.4.1**：

| 信号 | 证据 |
|--------|----------|
| **持久沙箱优先架构** | #7908、#8075、#7648 三者汇聚于 Docker 沙箱作为默认执行环境 |
| **可插拔内存系统** | #7661 通过配置文件启用 MCP 后端内存提供者，无需修改代码 |
| **自适应上下文管理** | #7976 根据模型实际上下文窗口动态推导压缩阈值 |
| **多渠道渐进预览** | #7396 新增 Slack/Telegram 预览能力 |

**下一版本预测（v1.4.1 稳定版）：**
- Pi 沙箱默认配置 GA
- MCP 内存提供者优化
- 完善工作区/工具边界文档（解决 #8175）

---

## 7. 用户反馈摘要

过去 24 小时内直接的用户反馈较少（1 个 issue，1 条评论）。然而，报告的 issue 性质揭示了一个用户痛点：

> **痛点**：用户期望所有内置工具的安全边界保持一致。Shell 工具能在文件工具拒绝的地方写入工作区外路径，这种差异造成了困惑，也可能引发安全配置错误。

**使用场景推断**：报告者很可能在多租户或沙箱化环境中使用 IronClaw，工作区路径强制执行是安全合规的要求。工具间的不一致性削弱了用户对平台隔离能力的信任。

**满意度信号**：合并 PR 的数量（12 个）表明维护者正积极解决技术债务和功能缺口，很可能是响应此前用户反馈循环的结果。

---

## 8. 待办事项

以下事项需要维护者关注：

| 事项 | 类型 | 龄期 | 状态 | 备注 |
|------|------|-----|--------|-------|
| [#8175](https://github.com/nearai/ironclaw/issues/8175) | Issue | 9 天 | 开放 | Shell 工具工作区绕过 — 需分流 + 修复 PR |
| [#7431](https://github.com/nearai/ironclaw/issues/7431) | Issue | 约 4 个月 | 已通过 #7455 关闭 | 工作区 cwd 重叠 — 已解决，需验证 |
| #7431（已解决） | — | — | — | 已在 #7455 中处理 |

**长期未响应事项**：过去 24 小时数据中未显示其他长期（30+ 天）未响应的 issue。待办列表健康，大多数事项均已关联到已合并的 PR。

**可执行事项**：
1. **分流 #8175** — 评估严重程度，确认 shell 工具是否应强制执行工作区限制，并优先安排修复或文档更新。
2. **验证沙箱默认行为** — 确保 #8075 的 Pi 沙箱默认配置已在发版说明和入门文档中体现。

---

*摘要基于 nearai/ironclaw GitHub 数据生成。所有链接指向 https://github.com/nearai/ironclaw。*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all text to Simplified Chinese
2. Preserve all Markdown structure exactly
3. Keep URLs, issue/PR numbers, project names, version tags, file paths, API/config identifiers as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: QwenPaw 项目日报 — 2026-12-08

Section 1: Today's Overview → 今日概况
Section 2: Releases → 版本发布
Section 3: Project Progress → 项目进展
Section 4: Community Hot Topics → 社区热点
Section 5: Bugs & Stability → Bug 与稳定性
Section 6: Feature Requests & Roadmap Signals → 功能需求与路线图信号
Section 7: User Feedback Summary → 用户反馈摘要
Section 8: Backlog Watch → 积压项关注

Let me carefully translate the content:

"QwenPaw shows **very high activity** on 2026-12-08, with 18 issues and 45 PRs updated in the last 24 hours. The project is actively addressing a mix of bug fixes, security improvements, and feature development. Two PRs were closed/merged today, and multiple high-priority security and stability issues are trending. The community is particularly engaged around database bloat, channel reliability, and credential exposure concerns. No new releases were published."

Translation:
QwenPaw 在 2026-12-08 表现出**极高活跃度**，过去 24 小时内有 18 个 issue 和 45 个 PR 有所更新。

The project maintains a healthy pace of development, balancing bug fixes, security patches, and new feature work. Two PRs reached completion today, while several high-priority security and stability concerns are drawing significant community attention. Discussions center on database growth, message delivery reliability, and credential handling issues.

No new releases have been shipped yet today. Looking at the merged and closed pull requests, I'm seeing fixes around preventing duplicate chat submissions and features for connecting to remote agents via SSH. Several open PRs are addressing security by redacting credentials in output and provider lists, fixing issues with message streaming and reading position preservation, recovering from interrupted model streams, and allowing model selection for external runners.

I'm also tracking some larger refactoring efforts like migrating the website from Vite SPA to Next.js static export and bounding diagnostic dump sizes to prevent temp file accumulation. The community discussions are revealing some clear patterns—users are asking for better visibility and diagnostics with features like toggleable channel notifications, improved CLI behavior, and storage management. There are also some critical bugs to address, including a 30× transcript storage bloat that's creating significant data concerns.

The security implications are serious too—API keys are showing up in plaintext outputs, and channel delivery errors are canceling entire agent turns without proper retry mechanisms. Beyond these urgent issues, I'm seeing medium-priority bugs around CLI flags being ignored, silent backend fallbacks, timestamp handling in legacy chats, and ARM64 performance problems. Some of the invalid or duplicate reports have already been closed out.

Looking at what's actually moving forward, feature requests like toggleable notifications and per-runner model selection are gaining traction. The pain points are becoming clearer—quota exhaustion is a real problem on free tiers, failures are happening silently without user feedback, and there are security concerns around credential exposure alongside platform-specific issues with terminal access. A few critical issues are aging without resolution, particularly the transcript bloat and security-related concerns that need immediate attention.
</think>


# QwenPaw 项目日报 — 2026-12-08

## 1. 今日概况

QwenPaw 在 2026-12-08 表现出**极高活跃度**，过去 24 小时内有 18 个 issue 和 45 个 PR 有所更新。项目当前正在集中处理 bug 修复、安全改进和功能开发。今日有两个 PR 被关闭/合并，同时多个高优先级的安全性和稳定性问题受到社区关注。社区讨论集中在数据库膨胀、通道可靠性以及凭证泄露等议题上。本日无新版本发布。

## 2. 版本发布

**本日无新版本发布。** 项目上一次发布的是 `2.3.1-beta.2`，似乎是多个回归问题的来源（见 §5）。

## 3. 项目进展

### 今日合并/关闭的 PR（2 个）
| PR | 标题 | 状态 |
|---|---|---|
| [#9123](https://github.com/agentscope-ai/QwenPaw/pull/9123) | fix(console): prevent duplicate chat submissions | ✅ 已关闭 |
| [#9111](https://github.com/agentscope-ai/QwenPaw/pull/9111) | feat(console): connect selected remote agents over SSH | ✅ 已关闭 |

### 今日取得进展的公开 PR
| PR | 标题 | 规模 | 关键变更 |
|---|---|---|---|
| [#9132](https://github.com/agentscope-ai/QwenPaw/pull/9132) | fix(security): redact credentials in agent output and provider lists | L | 解决 API key 泄露问题 (#9122) |
| [#9124](https://github.com/agentscope-ai/QwenPaw/pull/9124) | fix(chat): preserve streaming messages and reading position | XXXL | UI 稳定性修复 |
| [#9133](https://github.com/agentscope-ai/QwenPaw/pull/9133) | fix(providers): recover interrupted model streams | M | 部分流中断后重试 |
| [#9129](https://github.com/agentscope-ai/QwenPaw/pull/9129) | feat(acp): allow selecting a model for external runners | M | 呼应功能需求 #9128 |
| [#9110](https://github.com/agentscope-ai/QwenPaw/pull/9110) | refactor(website): migrate from Vite SPA to Next.js static export | XL | DevOps 现代化 |
| [#8678](https://github.com/agentscope-ai/QwenPaw/pull/8678) | fix(query-error-dump): bound diagnostic dumps and retention | XL | 防止临时文件膨胀 |

## 4. 社区热点

### 讨论最多的 Issue（按评论数排序）
| Issue | 标题 | 评论数 | 主题 |
|---|---|---|---|
| [#9107](https://github.com/agentscope-ai/QwenPaw/issues/9107) | Feature: Channel online/offline notifications (toggleable) | 4 | ux 体验提升 |
| [#8867](https://github.com/agentscope-ai/QwenPaw/issues/8867) | Memory backend silently falls back to ReMeLight on startup race | 3 | 插件可靠性 |
| [#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113) | `qwenpaw task --model` is silently ignored | 3 | CLI 可用性 |
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | Transcript store bloats legacy history ~30x | 3 | **数据存储回归** |

### 深层需求分析
讨论最多的 issue 揭示了三个反复出现的需求主题：

1. **可见性与诊断能力**：用户希望获得更清晰的状态信号（通道在线/离线），以及在静默失败时获得更好的调试信息（#8867）
2. **CLI  ergonomics**：命令行 `--model` 参数被静默忽略，削弱了 agent 部署工作流的可用性（#9113）
3. **存储治理**：2.3.1-beta.2 中 30 倍的 transcript 膨胀是一个影响长期运行实例的重大回归（#9061）

## 5. Bug 与稳定性

### 严重 / 高优先级
| Issue | 标题 | 严重度 | 修复 PR? |
|---|---|---|---|
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | Transcript store bloats 30× (203 MB → 6 GB) | 🔴 高 | — |
| [#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122) | API keys exposed in plaintext in agent responses | 🔴 高 | [#9132](https://github.com/agentscope-ai/QwenPaw/pull/9132) 今日已开 |
| [#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098) | Channel delivery errors cancel entire agent turn | 🔴 高 | — |
| [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) | StreamIdleTimeoutError terminates turn without retry | 🟠 中 | — |

### 中等优先级
| Issue | 标题 | 严重度 | 修复 PR? |
|---|---|---|---|
| [#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113) | `--model` CLI flag ignored, config reloads | 🟠 中 | — |
| [#8867](https://github.com/agentscope-ai/QwenPaw/issues/8867) | Memory backend silently falls back to ReMeLight | 🟠 中 | — |
| [#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024) | Legacy chat timestamps break session lookup | 🟠 中 | — |
| [#9116](https://github.com/agentscope-ai/QwenPaw/issues/9116) | ARM64/UOS20 Console UI extremely laggy | 🟠 中 | — |

### 无效 / 今日关闭
- [#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126) — Invalid: Iteration budget issue with steer (已关闭)
- [#9127](https://github.com/agentscope-ai/QwenPaw/issues/9127) — Invalid: Message queue bypass (已关闭)
- [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) — 已关闭: 飞书/Lark 通道重连失败（14 分钟宕机，无自动恢复）

## 6. 功能需求与路线图信号

| Issue | 标题 | 纳入可能性 | 备注 |
|---|---|---|---|
| [#9107](https://github.com/agentscope-ai/QwenPaw/issues/9107) | Toggleable channel online/offline notifications | 🟢 高 | 范围清晰、用户价值明确 |
| [#9128](https://github.com/agentscope-ai/QwenPaw/issues/9128) / [#9129](https://github.com/agentscope-ai/QwenPaw/pull/9129) | Per-runner model selection for external ACP agents | 🟢 高 | PR #9129 已开放 |
| [#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117) | Responses API续传 for bandwidth savings | 🟡 中 | 对图像密集型工作流有价值 |
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) | Agent "direct execute" mode to avoid pre-exploration | 🟡 中 | 解决免费额度耗尽问题 |
| [#9120](https://github.com/agentscope-ai/QwenPaw/issues/9120) | Adjust `llm_max_qpm` defaults to match free-tier limits | 🟡 中 | UX + 成本保护 |
| [#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130) | Hub team Runtime for shared workspace capabilities | 🟡 中 | 企业功能，已在其 fork 中实现 |

## 7. 用户反馈摘要

### 痛点
1. **免费层额度耗尽**：用户运行简单 CLI 任务时，25 步探索阶段消耗 40 requests/minute 限额，导致实际任务执行时已无额度可用（#9119）
2. **静默失败**：通道断开和后端竞争条件发生时没有任何可见提示，用户无法判断 agent 是"忙碌"还是"已死"（#9107, #8867）
3. **安全泄露**：API key 出现在对话日志和工具输出中，通过截图或转发存在凭证泄露风险（#9122）
4. **平台终端不可用**：Hub/Platform 用户无法使用内置终端，尽管官方文档称平台认证启用后应该可用（#9121）

### 正面信号
- **远程 agent 连接**：基于 SSH 的远程 agent 功能（#9111 已合并）满足了分布式部署场景的强烈需求
- **安全意识提升**：凭证脱敏（#9132）工作表明对安全报告的响应态度积极
- **PR 吞吐量大**：24 小时内 45 个 PR 有更新，表明开发活跃且社区贡献度高

## 8. 积压项关注

需要维护者关注但仍未得到响应或处理的 issue：

| Issue | 存续时间 | 状态 | 关注原因 |
|---|---|---|---|
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) — 30× transcript 膨胀 | 4 天 | 开放 | 2.3.1-beta.2 回归问题，尚无修复 PR |
| [#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122) — API key 明文 | 今日 | 开放 | 安全问题，PR #9132 已开 |
| [#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098) — 通道错误导致回合取消 | 2 天 | 开放 | 数据丢失风险 |
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) — 免费层额度耗尽 | 2 天 | 开放 | UX 不匹配，无官方回应 |
| [#9121](https://github.com/agentscope-ai/QwenPaw/issues/9121) — Platform 终端认证失效 | 今日 | 开放 | 文档与实现不一致 |
| [#9116](https://github.com/agentscope-ai/QwenPaw/issues/9116) — ARM64 UI 卡顿 | 1 天 | 开放 | 平台特定回归 |
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) — 飞书重连失败 | 8 天 | 已关闭 | 根本原因可能复现，需持续关注 |

---

*日报数据来源：QwenPaw (agentscope-ai/QwenPaw) GitHub 数据 • 2026-12-08*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this entire English technical report into Simplified Chinese. I need to:

1. Translate all the text content
2. Preserve all Markdown structure (headings, tables, lists, etc.)
3. Keep URLs, code spans, issue/PR references, version numbers as-is
4. Use natural technical Chinese
5. Output ONLY the translation, no preamble or explanation

Let me go through section by section:

**Section 1: Today's Overview**
- High activity day with 11 issues and 50 PRs updated
- Two PRs merged (security fix and transcript fix)
- 48 PRs still open
- Critical security vulnerability in serde_json addressed
- Firmware lockfile sync issues remain
- Major work on context management, A2A protocol, OpenAI reasoning

**Section 2: Releases**
- No new releases
- v0.9.0 is latest stable

**Section 3: Project Progress**
- Tables with PR info
- Key translations:
  - "Merged/Closed PRs" → "已合并/关闭的 PR"
  - "Notable In-Progress PRs" → "正在进行的重要 PR"
  - "feat" → "feat" (keep as is, it's a conventional commit prefix)
  - "fix" → "fix" (keep)
  - "refactor" → "refactor" (keep)
  - "Security" → "安全"
  - "Data Integrity" → "数据完整性"

**Section 4: Community Hot Topics**
- "Most Active Issues" → "最活跃的 Issue"
- "Context management dominates discussion" → contexts are being discussed

**Section 5: Bugs & Stability**
- Severity ratings
- S2 - High, S2 - Degraded descriptions

**Section 6: Feature Requests & Roadmap Signals**
- "High-Impact Feature Requests" → "高影响力功能请求"


- "Roadmap Predictions" → "路线图预测"
- Cluster analysis for next release priorities

**Section 7: User Feedback Summary**
- Documented pain points organized by frequency and severity
- Positive signals section highlighting community contributions

**Section 8: Backlog Watch**
- Long-unanswered items tracked with timestamps
- Priority action recommendations based on impact and effort

**Recommended Priority Actions**
- Immediate fixes for security and stability issues
- Short-term improvements for user experience
- Medium-term architectural refinements

Now I'll translate all tables and content into Simplified Chinese, maintaining the original structure and using proper technical terminology.
</think>


# ZeroClaw 项目摘要 — 2026-12-08

## 1. 今日概览

2026 年 12 月 8 日，ZeroClaw 保持了高强度的开发活跃度，过去 24 小时内共有 11 个 issue 和 50 个 PR 有更新。两个 PR 宣告完成（安全修复和转录时间戳修正），另有 48 个 PR 处于待审核状态。项目正在积极处理 serde_json 中的关键安全漏洞（RUSTSEC-2026-0649），通过 #13126 已完成修复，但固件 lockfile 同步问题尚未解决。核心架构工作持续推进，包括上下文管理优化、A2A 协议提取以及 OpenAI 推理算力（reasoning effort）集成，显示出下一个版本发布的强劲动力。

## 2. 版本发布

**今日无新版本发布。** 项目持续在 `master` 分支上增量交付变更，v0.9.0 仍为最新稳定版本。

---

## 3. 项目进展

### 已合并/关闭的 PR（过去 24 小时）

| PR | 标题 | 影响 |
|----|------|------|
| [#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) | fix(deps): update serde_json to 1.0.157 for RUSTSEC-2026-0649 and RUSTSEC-2026-0650 | **安全** — 修复了阻塞所有 PR CI 的依赖漏洞 |
| [#12839](https://github.com/zeroclaw-labs/zeroclaw/pull/12839) | fix(infra): keep created_at of retained rows when replacing an ACP transcript | **数据完整性** — 在转录 trim/restore 操作期间保留消息时间戳 |

### 正在进行的重要 PR

| PR | 标题 | 规模 | 风险 | 状态 |
|----|------|------|------|------|
| [#11712](https://github.com/zeroclaw-labs/zeroclaw/pull/11712) | feat(a2a): extract A2A protocol core into a dedicated zeroclaw-a2a crate | XL | 高 | 开放 |
| [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) | feat(agent): summarize older turns when the context window fills up | XL | 高 | 开放 |
| [#10412](https://github.com/zeroclaw-labs/zeroclaw/pull/10412) | feat(session): extract atomic session-ownership claim into shared SessionBackend contract | XL | 高 | 开放 |
| [#12940](https://github.com/zeroclaw-labs/zeroclaw/pull/12940) | refactor(gateway): retire unused voice duplex protocol and VAD trait | M | 高 | 开放 |
| [#12059](https://github.com/zeroclaw-labs/zeroclaw/pull/12059) | feat(providers): honor runtime-profile thinking for OpenAI | XL | — | 开放 |
| [#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124) | feat(runtime): pick thinking level from request difficulty | — | — | 开放 |
| [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) | feat(runtime): opt-in turn-end summary compaction | XL | — | 开放 |
| [#13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125) | feat(providers): send turn's thinking level as reasoning effort | — | — | 开放 |
| [#13131](https://github.com/zeroclaw-labs/zeroclaw/pull/13131) | fix(channels): keep max-iteration summary prompt out of channel transcript | — | — | 开放 |

---

## 4. 社区热点话题

### 最活跃的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 优先级 | 趋势 |
|-------|------|--------|--------|------|
| [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | Remove or implement inert context/history config keys | **6** | P2 | 活跃中 |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | Restore proactive token-budget context compaction | **5** | P1 | 活跃中 |
| [#12054](https://github.com/zeroclaw-labs/zeroclaw/issues/12054) | Honor runtime-profile thinking levels for OpenAI | **3** | — | 进行中 |

### 分析

**上下文管理占据讨论主导。** Issue [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) 和 [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) 合计 11 条评论，表明社区对 `context_compression.*`、`history_pruning.keep_recent`、`collapse_tool_results` 和 `keep_tool_context_turns` 配置项失效问题的高度关注。用户在 v0.8.5+ 版本中设置了这些参数期望降低 token 消耗，却发现毫无效果。团队已达成共识——[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) 标记为 `status:in-progress`，优先级 P1。

**OpenAI 推理算力集成正在获得关注。** 三个相关 PR（#12054、#12059、#13125）均涉及 OpenAI provider 的 runtime-profile thinking levels，表明这可能是多 Agent 共享同一 provider 部署场景下的路线图优先项。

---

## 5. 缺陷与稳定性

### 已报告的缺陷（按严重程度排序）

| 严重程度 | Issue | 标题 | 修复 PR? |
|----------|-------|-------|---------|
| **S2 - 高** | [#13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) | CI Advisory scan failed — RUSTSEC-2026-0649 (RawValue 反序列化漏洞) | ✅ #13126 已合并 |
| **S2 - 高** | [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) | Slack Socket Mode：缺少客户端存活检测（观察到 28 小时静默故障） | ❌ |
| **S2 - 降级** | [#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) | Channel turn 在 max_tool_iterations 处停止后仍保留重复前导文本 | ✅ #13131 开放中 |
| **S2 - 降级** | [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) | Channel breadcrumb 记录在首个历史行不再是 trim marker 后仍保持 `true` | ❌ |
| **低 → 关键**（2027 年 1 月 6 日） | [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) | OpenAI TTS provider 回退到 `tts-1`（已计划下线） | ❌ |
| **待处理** | [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) | 固件 lockfile 固定了旧版 serde_json（esp32、zeroclaw-fw-protocol） | ❌ |

### 关键观察

1. **安全修复已部署但尚不完整。** [#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) 已修复根目录 `Cargo.lock`，但两个固件工作区仍保留 1.0.149 版本（需要 1.0.157）。

2. **Slack Socket Mode 存活检测缺陷为新发且高风险。** [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) 报告了静默死连接问题——"read loop 永久阻塞"，有 28 小时故障记录。影响 v0.9.0 及当前 `main` 分支。需要维护者介入审查。

3. **OpenAI TTS 下线期限临近。** [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) 提醒 `tts-1` 将于 2027 年 1 月 6 日停用，届时启用 TTS 的用户将遭遇硬性故障。

---

## 6. 功能请求与路线图信号

### 高影响力功能请求

| Issue/PR | 标题 | 信号 |
|----------|-------|------|
| [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) | Summarize older turns when context window fills up | 上下文管理重大重构；XL 规模 |
| [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) | Opt-in turn-end summary compaction | #12038 的补充；基于阈值的压缩 |
| [#11712](https://github.com/zeroclaw-labs/zeroclaw/pull/11712) | Extract A2A protocol core into zeroclaw-a2a crate | 架构重构；影响 API、tools、gateway |
| [#12214](https://github.com/zeroclaw-labs/zeroclaw/issues/12214) | Outbound media markers cannot carry captions | WhatsApp/Telegram 用户体验问题 |
| [#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121) | Fold message text into outbound media captions | **解决 #12214**；审核中 |
| [#10412](https://github.com/zeroclaw-labs/zeroclaw/pull/10412) | Extract atomic session-ownership claim into SessionBackend contract | 安全性和多后端支持 |

### 路线图预测

基于 issue/PR 的聚类分析，**下一版本周期**可能聚焦于：

1. **上下文管理重构** — 基于摘要的压缩方案（替代失效的配置项）
2. **OpenAI 推理算力对齐** — OpenAI provider 的 runtime-profile thinking levels
3. **A2A 协议规范化** — 独立 crate 提取
4. **遗留代码清理** — 语音双工协议废弃（#12940、#12939）

---

## 7. 用户反馈摘要

### 已记录的用户痛点

| 痛点 | 来源 | 影响 |
|------|------|------|
| **配置项形同虚设** | [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | 用户配置了 `context_compression.*` 期望降低 token 消耗，却毫无效果。S3 级别但损害信任。 |
| **Canvas 状态重启丢失** | [#11428](https://github.com/zeroclaw-labs/zeroclaw/pull/11428) | 守护进程重启后清空 canvas，而 session 转录仍引用它——用户体验困惑。 |
| **媒体 + 文本分开发送** | [#12214](https://github.com/zeroclaw-labs/zeroclaw/issues/12214) | 文本 + 图片在 WhatsApp/Telegram 上作为两条消息发送；原生字幕不可用。 |
| **延迟工具列表不稳定** | [#12241](https://github.com/zeroclaw-labs/zeroclaw/pull/12241) | 工具激活时 system prompt 发生变更；PR 中已处理。 |
| **有界 agentic 工具审批绕过** | [#12409](https://github.com/zeroclaw-labs/zeroclaw/pull/12409) | 调用方的 `always_ask` 列表在委托给自动审批目标时被忽略；安全隐患。 |

### 正面信号

- PR [#12241](https://github.com/zeroclaw-labs/zeroclaw/pull/12241)（延迟工具稳定性）和 [#11990](https://github.com/zeroclaw-labs/zeroclaw/pull/11990)（channel excluded_tools）表明维护响应积极。
- 自动难度感知 thinking levels（[#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)）未收到负面反馈，表明用户对自适应 AI 行为有兴趣。

---

## 8. 待办事项关注

### 长期未响应的重要事项

| Issue/PR | 时长 | 标题 | 需要关注 |
|----------|-----|-------|---------|
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | 约 89 天 | Restore proactive token-budget context compaction | **P1，进行中** — 维护者审核进行中 |
| [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | 约 89 天 | Remove or implement inert context/history config keys | **P2，已接受** — 等待 #10780 解决后解锁 |
| [#10412](https://github.com/zeroclaw-labs/zeroclaw/pull/10412) | 约 104 天 | Extract atomic session-ownership claim | **高风险，XL** — 等待维护者审核 |
| [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) | 约 45 天 | Summarize older turns when context window fills up | **高风险，XL** — 需要架构评审 |
| [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) | 约 33 天 | Add async sessions_message | **高风险，XL** — RFC #11027 实现 |
| [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) | **新增** | Slack Socket Mode liveness detection | **高风险** — 未认领 |
| [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) | 1 天 | Firmware lockfiles need serde_json update | **安全** — 简单补丁即可 |

### 建议优先行动

1. **紧急：** 认领 [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133)（Slack Socket Mode 存活检测），并修复固件 lockfile [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127)。
2. **短期：** 完成上下文管理 PR（#12038、#13123），解锁 [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) 的解决。
3. **中期：** 评审 XL 架构 PR（#11712、#10412）以确定下一版本范围。

---

*摘要数据来源于 2026-12-08 ZeroClaw 活动记录。数据源：github.com/zeroclaw-labs/zeroclaw。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*