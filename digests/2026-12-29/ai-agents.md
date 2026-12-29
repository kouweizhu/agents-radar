# OpenClaw 生态日报 2026-12-29

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-29 04:22 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. Let me translate it carefully, following all the rules specified:

1. Only output the translation, no preamble
2. Preserve Markdown structure exactly
3. Keep URLs, links, numbers, dates as-is
4. Keep technical identifiers, usernames, version tags in original form
5. Use natural technical Chinese

Let me translate section by section:

**Title and Introduction:**
"OpenClaw Project Digest — 2026-12-29"
OpenClaw 项目简报 — 2026-12-29

"Today's Overview"
今日概览

"OpenClaw continues its rapid development pace with 500 issues and 500 pull requests updated in the last 24 hours, demonstrating a highly active repository. The project has shipped four releases in recent days, including a major stable release (v2026.12.22) with 292 commits and 82 contributors. The community shows strong engagement with multiple P1/P2 bugs receiving active attention and numerous UX improvements in flight across Android, iOS, web-ui, and gateway components. Security-related fixes are also progressing, including voice-call resource bounding and authentication improvements."

OpenClaw 保持着快速迭代的开发节奏，过去 24 小时内更新了 500 个 issue 和 500 个 pull request，仓库活跃度极高。项目近期已发布四个版本，包括一个包含 292 次提交、82 位贡献者的重大稳定版（v2026.12.22）。社区参与度高涨，多个 P1/P2 级 bug 正在被积极处理，同时 Android、iOS、web-ui 和 gateway 组件的 UX 改进也在推进中。安全相关的修复也在进展中，包括语音通话资源限制和身份验证增强。

**Releases section:**
"Key Fixes" - 关键修复
"Shared Gateway session isolation" - 共享 Gateway 会话隔离

Let me continue translating the rest carefully, maintaining the technical Chinese register.
</think>


# OpenClaw 项目简报 — 2026-12-29

## 1. 今日概览

OpenClaw 保持着快速迭代的开发节奏，过去 24 小时内更新了 500 个 issue 和 500 个 pull request，仓库活跃度极高。项目近期已发布四个版本，包括一个包含 292 次提交、82 位贡献者的重大稳定版（v2026.12.22）。社区参与度高涨，多个 P1/P2 级 bug 正在被积极处理，同时 Android、iOS、web-ui 和 gateway 组件的 UX 改进也在推进中。安全相关的修复也在进展中，包括语音通话资源限制和身份验证增强。

---

## 2. 版本发布

### v2026.12.24-beta.3
**关键修复：**
- 共享 Gateway 会话隔离：重连后现在会正确清除前一个账号保存的聊天记录；新会话仅显示您自己的最近会话（[#233714](https://github.com/openclaw/openclaw/issues/233714)）
- 修复由 @vyctorbrzezowski、@Marvinthebored、@jjjhenriksen 提交

### v2026.12.24-beta.2
**关键修复：**
- 设备聊天崩溃恢复：如果 Gateway 停止或更新中断了某个命令，未保存的文件将被保留（[#232076](https://github.com/openclaw/openclaw/issues/232076)、[#232378](https://github.com/openclaw/openclaw/issues/232378)）— 感谢 @daniel-lxs
- 长聊天摘要韧性：现在会话可以从失败的摘要中恢复，不会每条消息后都重复生成
- OpenClaw 现在会建议使用 `/compact` 来管理大型会话

### v2026.12.22（重大稳定版）
- **292 次提交** · **259 个 pull request** · **82 位贡献者**
- 完整发布说明请访问 [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases)

### v2026.11.35（Gateway LTS）
- 仅 Gateway 的 `extended-stable` 发布版本，等效于 LTS
- 包含关键安全更新、可靠性和性能修复以及新模型支持
- 推荐需要稳定 Gateway 部署环境的用户使用

---

## 3. 项目进展

### 最近合并/关闭的 PR

| PR | 组件 | 变更 | 状态 |
|----|------|------|------|
| [#235295](https://github.com/openclaw/openclaw/pull/235295) | web-ui | 修复 E2E 测试中定时测试里目标聊天输入框的定位问题 | CLOSED |
| [#235290](https://github.com/openclaw/openclaw/pull/235290) | gateway/agents | 不要猜测 shell 命令超时单位（防止 `12000` 被解析为 12 秒） | CLOSED |
| [#235100](https://github.com/openclaw/openclaw/pull/235100) | commands | 解释 Gateway 为何拒绝错放的 agent 文件夹 | CLOSED |

### 活跃的高优先级 PR

| PR | 组件 | 优先级 | 描述 |
|----|------|--------|------|
| [#234961](https://github.com/openclaw/openclaw/pull/234961) | voice-call | P1 | 限制入站通话和实时流的资源（安全） |
| [#235020](https://github.com/openclaw/openclaw/pull/235020) | gateway/agents | P1 | 检查/读取文件时保持 SQLite 锁（数据丢失风险） |
| [#232483](https://github.com/openclaw/openclaw/pull/232483) | android | P1 | 进程结束后恢复聊天而非崩溃 |
| [#234982](https://github.com/openclaw/openclaw/pull/234982) | web-ui | P1 | 要求 nativeControlAuth 与页面 Gateway 匹配（安全） |
| [#235286](https://github.com/openclaw/openclaw/pull/235286) | gateway/agents | P2 | 读取其他会话消息前让 agent 完成当前步骤 |

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 优先级 | 评论数 | 主题 |
|-------|--------|--------|------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | P1 | 47 | 大型会话的上下文读取在应用模型限制前会扫描完整对话记录（19-25 秒延迟） |
| [#209231](https://github.com/openclaw/openclaw/issues/209231) | P2 | 34 | 系统提示引用的文档版本与发布版本不一致 |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | P2 | 21 | 任务账本缺少委托 ACP 运行时的 token/费用追踪 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | P3 | 20 | Cron 任务没有结束条件（缺少 --until/--max-runs） |
| [#76493](https://github.com/openclaw/openclaw/issues/76493) | P2 | 16 | SecretRef 对象在 MCP server 环境 schema 中被拒绝 |

**分析：** 会话性能问题在讨论中占据主导地位，用户在使用大型 Telegram 会话时遇到了严重的延迟（19-25 秒）。社区还对跨版本文档准确性以及任务/cron 计费功能缺失问题反应强烈。

### 受关注最多的 PR（按评论数排序）

| PR | 评论数 | 主题 |
|----|--------|------|
| [#233868](https://github.com/openclaw/openclaw/pull/233868) | 评审中 | Android：用聊天活动说明替代显示工具名称 |
| [#226440](https://github.com/openclaw/openclaw/pull/226440) | 评审中 | Anthropic：插件重载后保留已知 no-fast-mode 模型 |
| [#235061](https://github.com/openclaw/openclaw/pull/235061) | 评审中 | 重置/压缩后在长聊天中更快响应 |

---

## 5. Bug 与稳定性

### 关键/高严重性（P0-P1）

| Issue | 严重性 | 影响 | 状态 | 修复 PR |
|-------|--------|------|------|----------|
| [#222470](https://github.com/openclaw/openclaw/issues/222470) | P1 | Gateway 在状态 DB WAL 损坏后重启循环 35 小时（8,190 次重启）；无恢复路径 | OPEN | — |
| [#223264](https://github.com/openclaw/openclaw/issues/223264) | P0 | iOS 应用每次 iPhone 重启后丢失 macOS Gateway token | OPEN | — |
| [#198802](https://github.com/openclaw/openclaw/issues/198802) | P1 | Gateway 堆内存因插件缓存保留每时增长约 90 MB | OPEN | — |
| [#170928](https://github.com/openclaw/openclaw/issues/170928) | P2（回归） | Windows gateway 需要 7-9 分钟才能就绪 | OPEN | — |

### 已合并的重要修复

- **SQLite 锁安全**：[#235020](https://github.com/openclaw/openclaw/pull/235020) 解决了文件操作可能释放 fcntl 锁导致的数据丢失问题
- **Android 崩溃恢复**：[#232483](https://github.com/openclaw/openclaw/pull/232483) 防止了从后台返回时应用崩溃
- **Shell 超时猜测**：[#235290](https://github.com/openclaw/openclaw/pull/235290) 修复了导致命令过早停止的超时计算错误

### 稳定性问题

- **插件缓存内存泄漏**（#198802）：进程插件缓存保留了已禁用插件的原生命名空间成员映射，每小时增长约 90 MB
- **状态 DB WAL 损坏**（#222470）：当 WAL 在活跃写入器下被替换时无恢复路径
- **Windows 启动回归**（#170928）：2026.10.2 升级后需要 7-9 分钟才能就绪

---

## 6. 功能需求与路线图信号

### 高影响力功能需求

| Issue | 优先级 | 功能 | 社区关注度 |
|-------|--------|------|------------|
| [#206611](https://github.com/openclaw/openclaw/issues/206611) | P2 | 使用向量嵌入为 Knowledge 提供可选的语义搜索 | 1 👍 |
| [#204824](https://github.com/openclaw/openclaw/issues/204824) | P2 | Gateway 范围的优先投递功能，用于 agent 协调 | — |
| [#187972](https://github.com/openclaw/openclaw/issues/187972) | P1 | Codex 原生回放：中继前保留安全的图片预算 | — |
| [#203793](https://github.com/openclaw/openclaw/issues/203793) | P2 | 隐藏 picker 中 model_not_found 的模型 | — |
| [#205064](https://github.com/openclaw/openclaw/issues/205064) | P2 | 为计算机工具配置截图分辨率/质量 | — |

### 预测的下一版本新增内容

基于活跃的 PR 和近期发布版本：
1. **改进的 agent 协调**：会话引导改进（[#235286](https://github.com/openclaw/openclaw/pull/235286)）
2. **长聊天性能**：水合优化（[#235061](https://github.com/openclaw/openclaw/pull/235061)）
3. **语音通话安全**：入站通话资源限制（[#234961](https://github.com/openclaw/openclaw/pull/234961)）
4. **模板/插件 UI 整合**：统一元数据栏（[#235288](https://github.com/openclaw/openclaw/pull/235288)）

---

## 7. 用户反馈摘要

### 痛点

**性能问题：**
- 包含 70,000+ 条会话事件的超长会话出现重复的慢速 SQLite 事务（[#209573](https://github.com/openclaw/openclaw/issues/209573)）
- 某些部署环境下每轮开销达到约 1.9 秒，存在双峰快照阶段（[#204744](https://github.com/openclaw/openclaw/issues/204744)）
- Gateway 堆内存增长使长时间运行的部署难以为继（[#198802](https://github.com/openclaw/openclaw/issues/198802)）

**可用性问题：**
- Android 在后台返回时崩溃（频繁报告，修复在 [#232483](https://github.com/openclaw/openclaw/pull/232483)）
- iOS 梦境日记功能文字换行失败（[#203191](https://github.com/openclaw/openclaw/issues/203191)）
- 浏览器扩展每次任务创建重复的标签组（[#203476](https://github.com/openclaw/openclaw/issues/203476)）

**文档问题：**
- 系统提示引用的 docs.openclaw.ai 实际提供的是 "main" 分支而非安装版本文档（[#209231](https://github.com/openclaw/openclaw/issues/209231)）
- 模型选择器显示不可用的模型（[#203793](https://github.com/openclaw/openclaw/issues/203793)）

### 正面反馈信号

- 近期 beta 版本的会话恢复改进获得社区好评
- 更新期间设备聊天文件保留功能按预期工作
- 长聊天摘要韧性成功防止了重复生成

---

## 8. 待办事项监控

### 长期未回复的重要 Issue

| Issue | 存在时长 | 优先级 | 主题 | 所需行动 |
|-------|----------|--------|------|----------|
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | 约 4 个月 | P2 | 任务账本缺少委托 ACP 运行时的 token 费用追踪 | 产品决策，维护者审核 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | 约 4 个月 | P3 | Cron 任务缺少 --until/--max-runs | 产品决策，维护者审核 |
| [#76493](https://github.com/openclaw/openclaw/issues/76493) | 约 7 个月 | P2 | SecretRef 对象在 MCP 环境 schema 中被拒绝 | 安全审核，产品决策 |
| [#144606](https://github.com/openclaw/openclaw/issues/144606) | 约 3.5 个月 | P2 | 有限自动化工具有请求失去作用域 | 安全审核，维护者审核 |

### 需要维护者关注的 PR

| PR | 规模 | 状态 | 主题 |
|----|------|------|------|
| [#235286](https://github.com/openclaw/openclaw/pull/235286) | L | 等待作者 | agent 完成步骤后再读取消息 |
| [#235020](https://github.com/openclaw/openclaw/pull/235020) | L | 等待作者 | SQLite 锁保留 |
| [#234961](https://github.com/openclaw/openclaw/pull/234961) | XL | 等待作者 | 语音通话资源限制 |
| [#234982](https://github.com/openclaw/openclaw/pull/234982) | XL | 等待作者 | nativeControlAuth 匹配 |
| [#230503](https://github.com/openclaw/openclaw/pull/230503) | L | 准备维护者审阅 | 无父级独立会话 |
| [#235061](https://github.com/openclaw/openclaw/pull/235061) | S | 等待作者 | 长聊天响应时间优化 |

---

**仓库地址：** [openclaw/openclaw](https://github.com/openclaw/openclaw)  
**生成日期：** 2026-12-29

---

## 横向生态对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the English content to Simplified Chinese
2. Preserve the Markdown structure exactly (headings, tables, lists, etc.)
3. Keep URLs, link targets, code spans, numbers, dates, project names, repo slugs, version tags, file paths, etc. in their original form
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate this carefully, section by section.

Key terms to translate consistently:
- "Cross-Project" → 跨项目
- "Ecosystem" → 生态
- "AI Agent" → AI Agent (keep as-is or use AI Agent)
- "Personal AI Assistant" → 个人AI助手
- "Open-Source Landscape" → 开源生态概览
- "Release" → 发布版本
- "Issue" → Issue (工单)
- "PR" → PR (Pull Request)
- "Community" → 社区
- "Memory" → 记忆/内存 (context-dependent)
- "Session" → 会话
- "Long-session" → 长会话
- "Performance" → 性能
- "Security" → 安全
- "Hardening" → 加固
- "Plugin" → 插件
- "Feature" → 功能
- "Bug" → 缺陷/漏洞
- "Contributor" → 贡献者
- "Release cadence" → 发布节奏
- "Architecture" → 架构
- "Platform" → 平台
- "Client" → 客户端
- "Gateway" → 网关


- "Daemon" → 守护进程
- "OIDC" → OIDC
- "MCP" → MCP
- "SSRF" → SSRF
- "ADB" → ADB
- "LTS" → LTS (长期支持版)
- "XXXL" → XXXL
- "ADR" → ADR
- "UX" → UX
- "Markdown" → Markdown
- "Matrix" → Matrix (keep as-is)
- "Telegram" → Telegram (keep)
- "iOS" → iOS
- "Android" → Android
- "macOS" → macOS

Now I'll work through the translation systematically, preserving all formatting and technical terminology.
</think>


# 跨项目生态报告：AI Agent 与个人 AI 助手开源生态

**报告日期：** 2026-12-29  
**覆盖项目：** OpenClaw、Hermes Agent、QwenPaw、ZeroClaw

---

## 1. 生态概览

个人 AI 助手与 Agent 开源生态正处于高速增长阶段，四个追踪项目的开发活动均十分活跃——过去 24 小时内合计处理了超过 **626 个 PR** 和 **592 个 Issue**。生态呈现出两种截然不同的架构理念：**客户端助手**（OpenClaw、Hermes Agent、QwenPaw）面向移动端和桌面端的终端用户部署，以及**基础设施层运行时**（ZeroClaw）定位为支持自托管、具有企业级安全要求的多 Agent 协调平台。跨项目共同面临的核心议题正在浮现：记忆系统可靠性、长会话性能、安全加固以及多渠道部署，这表明生态虽在各项目用例和目标受众上有所分化，但在工程挑战上正逐步收敛。

---

## 2. 活动对比

| 指标 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|-------------|---------|----------|
| **Issue 更新数（24h）** | 500 | 50 | 26 | 16 |
| **待处理 Issue** | 218 | 35 | 11 | 12 |
| **已关闭 Issue（24h）** | 282 | 15 | 15 | 4 |
| **PR 更新数（24h）** | 500 | 50 | 47 | 50 |
| **待合并 PR** | 295 | 41 | 30 | 27 |
| **已合并/关闭 PR** | 205 | 9 | 17 | 23 |
| **新发布版本（24h）** | 4 | 1 | 0 | 0 |
| **最新版本** | v2026.12.22 / v2026.11.35 (LTS) | canary.20261228T065539Z-v1.1.2 | v2.3.2-beta.1 (进行中) | v0.9.1 (即将发布) |
| **活跃关键缺陷** | 2 (P0-P1) | 2 (P1) | 1 (安全) | 1 (RUSTSEC) |
| **XXXL+ 特性 PR** | 2+ | 3+ | 3+ | 2+ |
| **社区活跃度（热门话题）** | 5 个 Issue（16–47 条评论） | 6 个 Issue（7–17 条评论） | 3 个 Issue（2–27 条评论） | 4 个条目（4–8 条评论） |

**注：** OpenClaw 的 Issue/PR 原始数据反映的是项目累积规模和活动量，而非纯 24 小时内的增量，直接数值对比意义有限。活动强度（按贡献者人均计算）和发布节奏是更可靠的对比指标。

---

## 3. OpenClaw 的定位

### 相对优势

- **最大的社区体量**：Issue 和 PR 追踪窗口内各有 500 条记录，反映了最广泛的社区参与度和贡献者活跃度。
- **最快的发布节奏**：追踪期内发布 4 个版本——包括一个主要稳定版（292 次提交、259 个 PR、82 位贡献者）和一个网关 LTS 等效版——展示了其他项目无法比拟的成熟发布工程能力。
- **最完善的移动端覆盖**：OpenClaw 保持活跃的 Android 和 iOS 开发，涵盖专门的崩溃恢复、后台处理和多设备会话管理，拥有最广泛的平台覆盖。

### 技术路线差异

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|-------------|---------|----------|
| **架构重心** | 客户端 + 网关，设备原生 | 客户端原生，移动优先 | 客户端 + 创作者工具 | 服务端运行时，守护进程 |
| **会话模型** | 多设备共享网关 | 单设备，配置隔离 | 分会话，多聊天 | 多 Agent，有界委托 |
| **插件生态** | MCP 服务器，网关 Agent | 插件目录（QQ、飞书） | 技能池，MCP 插件 | OIDC 关联、SMTP、pushover |
| **发布模式** | Beta → 稳定版 + LTS（网关） | Canary → 稳定版 | Beta → 稳定版 | ADR 跟踪发布 |

### 社区规模对比

OpenClaw 主要版本的 82 位贡献者数量约为其他项目近期版本贡献者密度的 **2–4 倍**。然而，Hermes Agent 和 QwenPaw 的贡献者增长势头同样明显，各自的摘要中均出现了首次提交 Issue 的作者，表明这两个生态正处于扩张期。

---

## 4. 跨项目共同技术关注点

以下工程挑战在多个项目中均有出现，表明生态在收敛到一组共同的技术难题：

### 记忆与上下文管理

| 项目 | 具体需求 | 严重程度 |
|---------|--------------|---------|
| **OpenClaw** | 大会话上下文读取需全量扫描会话记录（70k+ 事件时延迟 19–25 秒）— [#185111](https://github.com/openclaw/openclaw/issues/185111) | P1 |
| **QwenPaw** | 自动记忆召回无阈值（短消息触发 1.4K 无关上下文）；`recall_history` schema 重复占用 5.3K 字符 — [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361)、[#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540) | P1–P2 |
| **ZeroClaw** | 合并过程中记忆来源信息丢失；记忆召回产生错误/已保存的事实 — [#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)、[#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) | 高 |
| **Hermes Agent** | 恢复时会话记录泄露 — [#160525](https://github.com/NousResearch/hermes-agent/issues/160525) | P2 |

**收敛信号：** 每个项目都在记忆召回准确性、Token 预算管理和保存信息的溯源/正确性上遇到困难。生态正逐步向可配置的"记忆门控"、混合向量+关键词搜索（ZeroClaw 的 pgvector PR）和明确的预算强制执行机制收敛。

### 长会话性能

| 项目 | 问题 | 影响 |
|---------|-------|--------|
| **OpenClaw** | 每轮开销约 1.9 秒，快照阶段呈双峰分布 — [#204744](https://github.com/openclaw/openclaw/issues/204744) | 高 |
| **QwenPaw** | CJK 输入法延迟（90–360ms vs 基线 0–11ms）— [#167992](https://github.com/agentscope-ai/QwenPaw/issues/167992) | P2 |
| **Hermes Agent** | 330 万字符会话导致输入延迟——同类型问题 | 影响国际用户 |
| **ZeroClaw** | 系统提示词预算未强制执行；技能被静默丢弃 — [#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908)、[#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) | 高 |

**收敛信号：** 长会话性能退化是全生态普遍现象，表现为输入延迟、轮次开销、内存膨胀和预算耗尽。这是整个生态中最具交叉性的技术问题。

### 安全加固

| 项目 | 重心 | 详情 |
|---------|-------|---------|
| **OpenClaw** | 会话隔离、认证 | 语音通话资源边界管控（#234961），nativeControlAuth 匹配（#234982） |
| **Hermes Agent** | 容器权限 | 数据库权限扩大、文件模式保留（#178734–#178736） |
| **QwenPaw** | 沙箱、Provider | 通过 /tmp 竞态的 Landlock 逃逸（#9528），决策模型隔离（#9535） |
| **ZeroClaw** | SSRF、OIDC | Web 抓取溯源规则（#12882），OIDC 刷新授权（#12496） |

**收敛信号：** 安全是所有四个项目的一级关切。共同主题包括权限提升风险（文件系统、沙箱）、认证/授权缺口以及会话或配置间数据隔离。

### 多渠道与多设备

每个项目均维护 3+ 渠道支持（ Telegram、Matrix、桌面端、移动端、网页端），且全部面临跨设备会话一致性、渠道特定消息格式和通知投递可靠性的挑战。这是一项基础设施挑战，很可能向共享渠道抽象层演进。

---

## 5. 差异化分析

### 功能重心差异

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|-------------|---------|----------|
| **核心差异化** | 多设备共享网关 + LTS | 移动端可靠性 + 语音通话 | 创作者工具 + 中途可操控 | 多 Agent 编排 + OIDC |
| **主要用户** | 高阶用户、多设备家庭 | 移动优先的个人助手 | 在 AI 上构建的开发者、创作者 | 企业/自托管多 Agent 运维 |
| **标志性能力** | 网关 LTS、设备对话恢复 | iOS/Android 稳定性、VPN 面板 | Codex 风格引导、技能池 | 有界委托、ADR 治理 |
| **安全姿态** | 会话隔离、资源边界管控 | 容器加固 | 沙箱逃逸防护 | SSRF 防护、OIDC 刷新授权 |
| **UX 理念** | 跨设备无缝衔接 | 移动端原生可靠性 | 开发者优先、工具透明化 | 策略驱动、可审计 |

### 技术架构差异

**OpenClaw** 采用 **客户端-网关混合架构**：移动端/桌面端轻量客户端与持久化网关通信，由网关管理会话、插件和模型路由。这支持设备切换和共享上下文，但引入了网关生命周期管理复杂度。

**Hermes Agent** 遵循 **客户端原生模型**：助手主要运行在客户端设备上，配合本地守护进程，减少云端依赖。这适合隐私敏感型用户，但也带来了平台特定维护负担（体现在 iPad/macOS/Android 缺陷集群上）。

**QwenPaw** 在助手之上叠加了 **创作者层**：技能池、插件目录和中途修正工具使其成为构建自定义工作流最具可扩展性的平台。其 XXXL 特性 PR（语音聊天、Codex 切换、MLX 支持）表明该项目正在走平台化路线。

**ZeroClaw** 是 **最偏后端** 的项目：以守护进程方式运行，具有 OIDC 关联的客户端身份、有界委托范围和 ADR 跟踪的设计决策。其 pgvector 混合召回和多 Agent 会话范围将其定位为面向企业部署而非个人使用的平台。

---

## 6. 社区活力与技术成熟度

### 活动层级

| 层级 | 项目 | 特征 |
|------|---------|-----------------|
| **一级 — 快速迭代** | **OpenClaw** | 每周 4 个发布版本，82 位贡献者参与主要版本，500 条 Issue/PR 追踪窗口，LTS 支持。CI/CD 成熟，社区稳定。 |
| **一级 — 快速迭代** | **QwenPaw** | 24 小时 47 个 PR，17 个合并，多个 XXXL 特性同步推进，v2.3.2-beta 即将发布。贡献者速度高。 |
| **二级 — 活跃开发** | **Hermes Agent** | 24 小时 50 个 PR，9 个合并，canary 发布模式。安全加固活跃，移动端稳定性改善中。 |
| **二级 — 活跃开发** | **ZeroClaw** | 24 小时 50 个 PR，23 个合并。ADR 治理降低但稳定了决策速度。安全优先开发。 |

### 快速迭代中的项目

**QwenPaw** 展现了最激进的新功能速度——全双工语音聊天、模型间 harness 切换、MLX 独立支持、统一设置面板，代表了真正的新能力类别在单一 24 小时窗口内落地。该项目正处于功能扩张阶段。

**OpenClaw** 在可靠性上快速迭代：会话恢复、长对话韧性、网关安全修复以 Beta 周期发布。其追踪期内 4 个版本的发布节奏表明是持续改进而非功能扩张。

### 趋于稳定中的项目

**ZeroClaw** 通过 ADR（架构决策记录）流程呈现出稳定化迹象。OIDC 刷新授权（ADR-017）、pgvector 混合召回和会话范围组合代表了架构层面的投入，一旦落地将为上层功能提供稳固基础。v0.9.1 发布似乎是一个加固版本。

**Hermes Agent** 处于安全加固阶段，在快速增长之后。容器权限、文件模式和数据库权限修复的集中出现表明项目已发展到需要系统性安全审查的复杂度——这是一个成熟度指标。

---

## 7. 趋势信号

以下信号从跨项目社区反馈中提炼，为 AI Agent 开发者提供可操作的情报：

### 信号一：长会话可靠性是头号工程挑战

所有项目均报告长对话（数千条消息、数百万字符）出现性能下降。这不是模型问题——而是系统工程问题，涉及 SQLite 事务开销、会话记录扫描、提示词缓存未命中和 Token 预算管理。**基于这些平台构建的开发者应提前规划显式压缩、摘要和预算强制执行策略。** 预计生态将在 1–2 个季度内收敛到标准模式。

### 信号二：记忆系统需要护栏

自动记忆召回在所有项目中都过于激进。用户需要可配置的触发条件（最小查询长度、Token 预算、语义相似度阈值）、明确的来源追踪，以及记忆源失败或冲突时的优雅降级。**ZeroClaw 的 pgvector 混合召回**和**OpenClaw 的 `/compact` 建议**代表了早期探索。预计记忆门控将成为标准功能。

### 信号三：安全正从临时修复走向系统化

四个项目的安全相关 PR 总量——SSRF 防护、沙箱逃逸、容器权限、OIDC 刷新授权、nativeControlAuth 匹配——表明生态正在从被动打补丁转向主动加固。Landlock 沙箱逃逸（QwenPaw）和 RUSTSEC 公告级联（ZeroClaw）的出现意味着依赖项管理和容器安全将成为生产部署的门槛要求。

### 信号四：中途控制是一个差异化功能

QwenPaw 的 Codex 风格中途修正模式（#1775、#8774）和 OpenClaw 的中途发送能力解决的是同一个底层需求：用户希望在不失上下文的情况下纠正、引导或中断正在运行的 Agent 轮次。这是整个生态中信号强度最高的用户体验模式，预计在未来 6 个月内成为生产级助手的基本要求。

### 信号五：多渠道支持是基础设施，不是差异化点

四个项目均支持 Telegram、Matrix 和至少一个桌面平台。渠道 parity 现在是基线预期。差异化正在转向**渠道特定 UX 优化**（例如 OpenClaw 的设备对话恢复、Hermes Agent 的 VPN 面板访问、QwenPaw 的 Matrix Markdown blockquote 保留）。开发者应将 3+ 渠道支持作为默认规划，而非附加功能。

### 信号六：开发者工具正在成为一个独立品类

QwenPaw 的技能池、创作者工具和插件目录；OpenClaw 的 MCP 服务器生态；Hermes Agent 的插件目录（QQ、飞书）；以及 ZeroClaw 的有界委托模型，都代表了正在向类似 VS Code 扩展架构收敛的**可扩展性基础设施**。这是生态走向 Agent 插件市场的早期信号。

### 信号七：企业模式正在进入个人 AI 领域

ZeroClaw 的 OIDC 设备会话、有界委托、ADR 治理和可审计的记忆溯源代表了企业级需求正在渗透到个人 AI 助手领域。这暗示市场正在分叉：**消费级助手**（OpenClaw、Hermes Agent、QwenPaw）和**运营/企业助手**（ZeroClaw）。面向企业市场的开发者应研究 ZeroClaw 的架构模式；面向消费者的开发者应优先打磨 UX 和多设备可靠性。

---

*跨项目对比数据来源：OpenClaw (openclaw/openclaw)、Hermes Agent (NousResearch/hermes-agent)、QwenPaw (agentscope-ai/QwenPaw)、ZeroClaw (zeroclaw-labs/zeroclaw) GitHub 数据，2026-12-29 采集。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate the content while maintaining the exact Markdown structure
2. Keep all technical terms, URLs, issue numbers, code references, etc. in their original form
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output only the translation without any preamble or markdown fences

Let me translate section by section:

Title: "Hermes Agent Project Digest" → "Hermes Agent 项目简报"

Date: "2026-12-29" stays as is

Section 1 - Today's Overview:
- "Overview" → "今日概览"
- "maintains high development velocity" → "保持高速开发节奏"
- "canary v1.1.2" stays
- "security fixes" → "安全修复"
- "container configurations" → "容器配置"
- "mobile stability" → "移动端稳定性"
- "desktop performance" → "桌面端性能"
- "infrastructure security" → "基础设施安全"

Section 2 - Releases:
- "New Release" → "新版本发布"
- "Release Date" → "发布日期"
- "Platform" → "平台"
- "Architecture" → "架构"
- "Download" → "下载"
- "macOS" stays
- "Apple Silicon (M-series)" → "Apple Silicon (M系列芯片)"
- "DMG" stays
- "Changes" → "变更说明"
- "canary release" → "canary 版本"
- "standard stability improvements" → "标准稳定性改进"
- "breaking changes" → "破坏性变更"
- "migration notes" → "迁移说明"

Section 3 - Project Progress:
- "Merged/Closed PRs Today" → "今日合并/关闭的 PR"
- "Type" → "类型"


- "Description" → "描述"
- "Area" → "领域"

For the PR details, I need to preserve the technical descriptions while translating them into natural Chinese. The PR titles contain specific technical terms like "QQBot 2.0.5 and Feishu 2.2.1 plugin updates" which should become "QQBot 2.0.5 和 Feishu 2.2.1 插件更新", and "Auto-fix lint issues workflow" → "自动修复 lint 问题工作流". Technical terms like "Container config backups" need to be translated as "容器配置备份" to maintain clarity in the target language. The Gateway component's long-message splitting issue requires careful translation to convey the technical problem accurately. "修复桌面端模型选择器首次打开时滚动到当前模型"
- "Send role-typed turns to summarizer in legacy tail mode" → "在遗留尾模式中向摘要器发送带角色类型的轮次"
- "Check JS-autofix patch in push job" → "在推送任务中检查 JS 自动修复补丁"

"Key Advances" → "关键进展"
- "Security hardening" → "安全加固"
- "Unicode handling" → "Unicode 处理"
- "CJK IME" stays as is (technical term)
- "ZWJ emoji sequences" → "ZWJ 零宽连接符序列"

Section 4 - Community Hot Topics:
- "Most Active Issues" → "最活跃的 Issue"
- "Community" section continues with additional translation updates for issue titles and statuses

. "Hermes Mobile beta freezes on iPad Pro 12.9" (5th gen)" → "Hermes 移动端测试版在 iPad Pro 12.9 英寸（第5代）上冻结", with "OPEN, P1" staying as-is. Dashboard access through VPN/Tailscale is being translated as "为仪表板添加 --host 和 CORS 配置以启用 Tailscale/VPN 访问". Desktop typing lag in long sessions gets shortened to "桌面端长会话中输入法延迟（真实输入法对比合成输入法）", while macOS update failures without proper notifications become "macOS 更新在应用未正常退出时静默失败". There's a feature request about delivering messages into existing live sessions that's being noted.

Now looking at additional issues: the gateway has a critical vulnerability where it loads another profile's transcript during session restoration, marked as "P2" severity. Examining the underlying patterns, there's strong community interest in remote access capabilities for distributed workflows, mobile reliability is proving challenging as the iOS deployment matures, and CJK IME performance degradation is emerging as a significant bottleneck for international users. There's also discussion about multi-agent orchestration capabilities.

Several critical issues are being tracked: iPad Pro 12.9-inch devices are experiencing watchdog timeouts and freezes on the mobile side, macOS updates fail silently without proper error handling, the gateway has a profile transcript leakage vulnerability, desktop performance degrades noticeably during long typing sessions, and image turns are bypassing the prompt cache. A handful of bugs have been resolved, including misleading compression line output from the config show command and the setup wizard incorrectly pinning max_turns to 150 instead of respecting the unlimited default setting.

Security vulnerabilities are being addressed: tool-result credentials are persisting across durable object boundaries, deprecated dependencies need updating with safer alternatives like certifi, PyJWT, and cryptography packages, and the Docker image contains fixable critical and high-severity vulnerabilities. Feature requests are emerging around dashboard accessibility via Tailscale and VPN, live session message injection for multi-agent workflows, and scoped session search functionality.

New feature work includes previewing local versus remote compute fit and costs, adding ASKAN MCP plugin integration, and implementing agent self-wake capabilities for one-shot operations. Roadmap priorities appear focused on dashboard remote access given the strong community interest, optimizing long session performance, developing self-wake functionality, and refining MCP pagination. User pain points center on mobile reliability issues, particularly the UI freezing on iPadOS when the scene-update watchdog triggers, and desktop typing lag during extended sessions. 用户对项目的实际应用反馈很积极，特别是在生产环境中的表现令人满意。不过也反映出一些痛点：静默失败问题（更新、管道输入、MCP分页），平台间的不一致性，以及配置持久化的挑战。长期未解决的议题包括仪表板远程访问的决策，以及其他需要明确方向的请求。

会话搜索的默认范围、多路复用配置文件适配器的重启问题，以及会话管理中的阻塞任务都需要维护者关注。安全漏洞审查、缩短提示词以优化前沿模型的研究工作也在进行中。同时发现了一些已确认但尚未处理的技术债务，比如过时的模型路由逻辑和设置向导的版本兼容性问题。
</think>


# Hermes Agent 项目简报

## 日期：2026-12-29

---

## 1. 今日概览

Hermes Agent 保持高速开发节奏，过去 24 小时内有 **50 个 issue 和 50 个 PR** 更新。项目发布了 **canary v1.1.2**（12月28日），合并了 **9 个 PR**，其中包含多个针对容器配置和文件权限的安全修复。社区参与活跃，围绕移动端稳定性（iPad 冻结）、桌面端性能（输入延迟）和基础设施安全展开了热烈讨论。安全团队正在积极处理文件权限和备份相关漏洞，同时 CLI、桌面端和 Agent 功能开发持续推进。

---

## 2. 版本发布

### 新版本：canary.20261228T065539Z-v1.1.2

**发布日期：** 2026年12月28日

| 平台 | 架构 | 下载 |
|----------|--------------|----------|
| macOS | Apple Silicon（M系列芯片） | DMG |

**变更说明：** 这是 canary 版本，包含标准稳定性改进。未报告此版本有破坏性变更或需要迁移说明。

---

## 3. 项目进展

### 今日合并/关闭的 PR（9 个）

| PR | 类型 | 描述 | 领域 |
|----|------|-------------|------|
| [#178739](https://github.com/NousResearch/hermes-agent/pull/178739) | chore | QQBot 2.0.5 和 Feishu 2.2.1 插件更新 | 插件目录 |
| [#178737](https://github.com/NousResearch/hermes-agent/pull/178737) | fmt | 自动修复 lint 问题工作流 | CI/格式化 |
| [#178734](https://github.com/NousResearch/hermes-agent/pull/178734) | security | 容器配置备份不再丢失全局访问权限 | 安全 |
| [#117735](https://github.com/NousResearch/hermes-agent/pull/117735) | bugfix | 长消息分割不再截断 emoji 序列 | Gateway |
| [#178735](https://github.com/NousResearch/hermes-agent/pull/178735) | security | 恢复快照时不再扩大数据库权限 | 安全 |
| [#178736](https://github.com/NousResearch/hermes-agent/pull/178736) | security | 更新配置时保留文件权限模式 | 安全 |
| [#123542](https://github.com/NousResearch/hermes-agent/pull/123542) | bugfix | 模型选择器首次打开时滚动到当前模型 | 桌面端 |
| [#178624](https://github.com/NousResearch/hermes-agent/pull/178624) | fix | 在遗留尾模式中向摘要器发送带角色类型的轮次 | 压缩 |
| [#178715](https://github.com/NousResearch/hermes-agent/pull/178715) | security | 在推送任务中检查 JS 自动修复补丁 | CI |

### 关键进展

- **安全加固：** 三个 PR 修复了容器和备份中的文件权限问题（#178734、#178735、#178736）
- **Unicode 处理：** Gateway 现在可以正确处理长消息中的 ZWJ 零宽连接符序列、带重音字母和旗帜 emoji（#117735）
- **压缩修复：** 遗留尾模式现在会向摘要器发送带角色类型的轮次（#178624）

---

## 4. 社区热点

### 最活跃的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 👍 | 状态 | 链接 |
|-------|-------|----------|-----|--------|------|
| #164734 | Hermes 移动端测试版在 iPad Pro 12.9 英寸（第5代）上冻结 | 17 | 2 | 开启中，P1 | [查看](https://github.com/NousResearch/hermes-agent/issues/164734) |
| #10567 | 为仪表板添加 --host 和 CORS 配置以启用 Tailscale/VPN 访问 | 14 | 14 | 开启中，P3 | [查看](https://github.com/NousResearch/hermes-agent/issues/10567) |
| #167992 | 桌面端：长会话中的输入延迟（真实输入法 vs 合成输入法） | 12 | 1 | 开启中，P2 | [查看](https://github.com/NousResearch/hermes-agent/issues/167992) |
| #169598 | macOS 更新在应用未正常退出时静默失败 | 10 | 0 | 开启中，P1 | [查看](https://github.com/NousResearch/hermes-agent/issues/169598) |
| #103748 | 功能：向现有实时会话投递消息 | 9 | 1 | 开启中，P3 | [查看](https://github.com/NousResearch/hermes-agent/issues/103748) |
| #160525 | Gateway 恢复会话时加载了其他配置文件的对话记录 | 7 | 0 | 开启中，P2 | [查看](https://github.com/NousResearch/hermes-agent/issues/160525) |

### 深层需求分析

1. **远程访问（Issue #10567，14 👍）：** 社区对 VPN/Tailscale 仪表板访问需求强烈，表明用户希望将 Hermes 用于分布式或远程优先的工作流程。当前 localhost 绑定限制了自托管部署。

2. **移动端可靠性（Issue #164734）：** iPad Pro 冻结并触发 watchdog 超时，表明 iOS 部署仍在成熟阶段。对生产环境移动端用例至关重要。

3. **长会话性能（Issue #167992）：** CJK 输入法性能下降表明国际用户正在触及实际使用规模的上限。90-360ms 与 0-11ms 的差距非常明显。

4. **多 Agent 编排（Issue #103748）：** 用户希望向实时会话注入消息，表明 Hermes 正被采用为多 Agent 协调层。

---

## 5. Bug 与稳定性

### 待处理的严重/高优先级 Bug

| Issue | 标题 | 严重级别 | 平台 | 链接 |
|-------|-------|----------|----------|------|
| #164734 | iPad Pro 12.9 英寸冻结并触发 watchdog 超时 | P1 | iOS | [查看](https://github.com/NousResearch/hermes-agent/issues/164734) |
| #169598 | macOS 更新静默失败，回退到旧版本 | P1 | macOS | [查看](https://github.com/NousResearch/hermes-agent/issues/169598) |
| #160525 | 会话恢复时配置文件对话记录泄漏 | P2 | Gateway | [查看](https://github.com/NousResearch/hermes-agent/issues/160525) |
| #167992 | 桌面端长会话中 CJK 输入法延迟 | P2 | 桌面端 | [查看](https://github.com/NousResearch/hermes-agent/issues/167992) |
| #157583 | 图片轮次在下一轮错过提示词缓存 | P2 | Agent | [查看](https://github.com/NousResearch/hermes-agent/issues/157583) |

### 已关闭的重要 Bug（今日修复）

| Issue | 标题 | 修复 PR | 链接 |
|-------|-------|--------|------|
| #161421 | `hermes config show` 输出误导性的压缩行信息 | — | [查看](https://github.com/NousResearch/hermes-agent/issues/161421) |
| #177414 | 设置向导将 max_turns 固定为 150，覆盖了无限制默认值 | — | [查看](https://github.com/NousResearch/hermes-agent/issues/177414) |
| #126498 | 重新运行设置会重置压缩/max_turns | — | [查看](https://github.com/NousResearch/hermes-agent/issues/126498) |

### 安全问题

| Issue | 标题 | 严重级别 | 状态 | 链接 |
|-------|-------|----------|--------|------|
| #98753 | 工具结果中的凭据在持久化 sink 间残留 | P3 | 开启中 | [查看](https://github.com/NousResearch/hermes-agent/issues/98753) |
| #163949 | 已弃用依赖固定了存在漏洞的 certifi/PyJWT/cryptography | P2 | 已关闭 | [查看](https://github.com/NousResearch/hermes-agent/issues/163949) |
| #89097 | Docker 镜像包含可修复的 CRITICAL/HIGH 级别 CVE | P3 | 开启中 | [查看](https://github.com/NousResearch/hermes-agent/issues/89097) |

---

## 6. 功能请求与路线图信号

### 高互动功能请求

| Issue | 标题 | 评论数 | 👍 | 链接 |
|-------|-------|----------|-----|------|
| #10567 | 为仪表板添加 --host 和 CORS 配置（Tailscale/VPN） | 14 | 14 | [查看](https://github.com/NousResearch/hermes-agent/issues/10567) |
| #103748 | 向现有实时会话投递消息 | 9 | 1 | [查看](https://github.com/NousResearch/hermes-agent/issues/103748) |
| #10554 | session_search 应按当前聊天会话进行范围限定 | 2 | 0 | [查看](https://github.com/NousResearch/hermes-agent/issues/10554) |
| #178298 | 测试针对前沿模型的更短 Hermes 提示词 | 1 | 0 | [查看](https://github.com/NousResearch/hermes-agent/issues/178298) |

### 新功能 PR

| PR | 标题 | 领域 | 链接 |
|----|-------|------|------|
| #178738 | feat(evals)：预览本地 vs 远程计算适配度和成本 | 计费/评测 | [查看](https://github.com/NousResearch/hermes-agent/pull/178738) |
| #178731 | feat(plugin-catalog)：添加 ASKAN MCP 插件 | MCP | [查看](https://github.com/NousResearch/hermes-agent/pull/178731) |
| #133646 | feat(wake)：Agent 可以触发一次性自我唤醒 | Agent | [查看](https://github.com/NousResearch/hermes-agent/pull/133646) |

### 路线图预测

基于社区信号，近期可能优先处理：
1. **仪表板远程访问**（#10567）— 👍 数高，长期需求
2. **长会话优化**（#167992）— 规模化使用中越来越多地被反馈
3. **自我唤醒能力**（#133646）— PR 正在进行中，表明正在积极开发
4. **MCP 分页修复**（#135887）— 已合并，表明 MCP 生态正在投入

---

## 7. 用户反馈摘要

### 痛点报告

| 类别 | Issue | 用户反馈 |
|----------|-------|---------------|
| **移动端可靠性** | #164734 | "界面停止响应；iPadOS 用 scene-update watchdog 超时将其终止" |
| **桌面端性能** | #167992 | "长会话中（330 万字符，约 1,910 条消息）输入延迟严重" |
| **更新体验** | #169598 | "应用以旧版本恢复，但没有错误提示" |
| **配置问题** | #70647 | "通过管道输入到 `hermes -z` 的内容被静默丢弃" |
| **会话管理** | #150747 | "房间任务卡在 'stopping' 状态，永久阻塞了房间" |

### 正面信号

| Issue | 反馈 |
|-------|----------|
| #89097 | "非常感谢 hermes-agent，它在我们的生产环境中运行得很好。非常感谢你们的付出！🙏" |
| 社区 | 活跃的插件生态（QQ、Feishu、ASKAN MCP）表明第三方集成正在增长 |

### 不满意模式

- **静默失败：** 多个 Issue 报告操作失败时用户看不到错误提示（更新、管道输入、MCP 分页）
- **平台不一致：** iOS、Android、macOS 和桌面端各有不同的 Bug，影响类似功能
- **配置持久化：** 设置向导反复重置用户偏好

---

## 8. 待办事项关注

### 长期未回应但重要的 Issue

| Issue | 标题 | 时长 | 优先级 | 需求 |
|-------|-------|-----|----------|-------|
| #10567 | 仪表板 CORS/host 配置 | 8 个月以上 | P3 | 需要确定范围 |
| #10554 | session_search 应默认按范围限定 | 8 个月以上 | P3 | 需要做出决定 |
| #70647 | --oneshot 忽略管道输入 | 5 个月以上 | P2 | 需要调查 |
| #158631 | 多路复用的配置文件适配器未重启 | 1 个月以上 | P2 | 需要维护者关注 |
| #150747 | 房间任务卡在 'stopping' | 1 个月以上 | P2 | 需要维护者关注 |

### 需要决定/行动的 Issue

| Issue | 标题 | 阻塞因素 | 链接 |
|-------|-------|----------|------|
| #10567 | 仪表板远程访问 | 需要确定 CORS 范围 | [查看](https://github.com/NousResearch/hermes-agent/issues/10567) |
| #103748 | 实时会话消息注入 | 需要架构决策 | [查看](https://github.com/NousResearch/hermes-agent/issues/103748) |
| #98753 | 工具凭据跨 sink 持久化 | 需要安全审查 | [查看](https://github.com/NousResearch/hermes-agent/issues/98753) |
| #178298 | 针对前沿模型使用更短提示词 | 仅研究，等待基准测试数据 | [查看](https://github.com/NousResearch/hermes-agent/issues/178298) |

### 过时但未解决

| Issue | 标题 | 最后更新 | 状态 |
|-------|-------|--------------|--------|
| #98835 | smart_model_routing 是死代码 | 12月29日 | 已关闭（已确认） |
| #13024 | 设置向导对安装类型分类错误 | 12月29日 | 已关闭（已确认） |
| #51212 | v2026.5.16 镜像中的 CVE | 12月29日 | 已关闭（旧版本） |

---

*简报数据来源：NousResearch/hermes-agent GitHub，2026-12-29*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate all the content while:

1. Preserving the Markdown structure exactly
2. Keeping URLs, links, numbers, dates, code references as-is
3. Not translating project names, repository slugs, usernames, version tags, file paths, API/config identifiers
4. Using natural technical Chinese appropriate for a Chinese developer newsletter
5. Outputting ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section carefully.

Key terms to translate:
- "Project Digest" → 项目摘要
- "Overview" → 概述
- "Releases" → 发版
- "Project Progress" → 项目进展
- "Community Hot Topics" → 社区热点
- "Bugs & Stability" → Bug 与稳定性
- "Feature Requests & Roadmap Signals" → 功能需求与路线图信号
- "User Feedback Summary" → 用户反馈汇总
- "Backlog Watch" → 待办关注

Technical terms:
- "PR" → PR (keep as-is, standard in Chinese)
- "Issue" → Issue (keep as-is)
- "merged" → 已合并
- "closed" → 已关闭
- "open" → 待处理
- "under review" → 评审中
- "Critical" → 严重
- "High" → 高
- "Medium" → 中

Let me carefully translate each section:
</think>


# QwenPaw 项目摘要 — 2026-12-29

## 1. 今日概览

QwenPaw 过去 24 小时继续保持高开发活跃度，共更新了 **47 个 PR** 和 **26 个 Issue**。项目合并了 **17 个 PR**（其中包括 **v2.3.2-beta.1** 的版本号更新），并解决了 **15 个 Issue**，显示出进入年末仍强劲的维护节奏。值得注意的是，多项长期功能请求已达成里程碑（如中轮对话转向、轮内排队事件、后台任务通知），而安全问题和稳定性 Bug 则在新报告占据主导。目前有 30 个 PR 处于待评审状态，表明未来的功能管线储备充足。

---

## 2. 发版情况

**今日无新版本发布。** 最新版本仍为 **v2.3.2-beta.1**（今日在 [PR #9541](https://github.com/agentscope-ai/QwenPaw/pull/9541) 中更新版本号），当前生产环境版本为 v2.3.1+post.1。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 规模 | 作者 | 描述 |
|----|------|--------|-------------|
| [#9541](https://github.com/agentscope-ai/QwenPaw/pull/9541) | XS | cuiyuebing | **版本号更新至 2.3.2b1** |
| [#9414](https://github.com/agentscope-ai/QwenPaw/pull/9414) | XL | weweeeeee | **强化后台任务通知的所有权与策略** — 修复通知发错会话、新建聊天、强制关闭审批流程及泄露提示词等问题 |

### 待评审/开放中的重要 PR

| PR | 规模 | 领域 | 描述 |
|----|------|----------|-------------|
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | XXXL | harness | **通过编辑器选择器在同一对话中切换 QwenPaw 和 Codex** |
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | XXXL | console | **全双工语音通话** — 语音模型实时听/说，委托的工作走普通对话 |
| [#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356) | XXXL | creator | **发布 2.1.1** — 支持切分感知的规划与异步图片处理 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | XXXL | local-mlx | **MLX 独立 Provider 插件** — Apple Silicon MLX 支持 |
| [#9533](https://github.com/agentscope-ai/QwenPaw/pull/9533) | XXXL | console | **统一设置界面与改进的管理工作流** |
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) | XXL | wangfei010313 | **模型降级候选冷却机制** — 避免立即重试刚失败的候选 |
| [#9338](https://github.com/agentscope-ai/QwenPaw/pull/9338) | XL | niceIrene | **在单轮对话中为长工具链设置检查点** |
| [#9418](https://github.com/agentscope-ai/QwenPaw/pull/9418) | M | weweeeeee | **为 shell 命令注入每轮上下文到子进程环境变量** |
| [#9516](https://github.com/agentscope-ai/QwenPaw/pull/9516) | XL | ykakade | **在 QwenPaw Desktop 中打开/定位工作区文件** |
| [#9538](https://github.com/agentscope-ai/QwenPaw/pull/9538) | S | tsumon | **尊重 `supports_audio=false` 并识别 `input_audio` 拒绝**（修复 #9536） |
| [#9539](https://github.com/agentscope-ai/QwenPaw/pull/9539) | S | tsumon | **在系统只读路径下强制执行 `deny_paths`**（修复 #9537） |

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

1. **[#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)** — 面向插件的主题扩展点（27 条评论，已关闭）  
   - **需求：** 插件作者需要比 `colorPrimary` 更深层次的主题自定义能力。目前插件只能设置一个颜色值；期望能够像 VS Code 那样覆盖语义化 token 层。  
   - **信号：** 表明插件生态正在走向成熟。

2. **[#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361)** — 自动记忆召回的闸门与预算控制（7 条评论，待处理）  
   - **需求：** `auto_memory_search` 在每条消息上都触发，没有任何阈值限制，导致简短的确认类消息也被塞入约 1.4K 字符的不相关上下文。用户请求设置查询最小长度、Token 预算以及暴露可配置的召回参数。  
   - **信号：** 记忆系统需要可配置的防护机制。

3. **[#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)** — 过期的模型覆盖导致对话无法运行（5 条评论，待处理）  
   - **需求：** 当保存的模型 Provider 被禁用或删除时，对话将无法运行，必须手动重新选择。  
   - **信号：** 会话持久化需要优雅降级能力。

4. **[#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540)** — `recall_history` schema 中 usage 文档重复（待处理，2 条评论）  
   - **需求：** 工具 schema 嵌入了完整的 usage 文档（约 5.3K 字符），这些内容与滚动系统提示中的文档重复，造成不必要的 Token 消耗。  
   - **信号：** Token 效率与 schema 规范性问题。

### 讨论热度最高的 PR（按潜在讨论价值排序）

- **[#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)** — QwenPaw ↔ Codex 切换（XXXL，评审中）  
- **[#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)** — 全双工语音聊天（XXXL，评审中）  
- **[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)** — MLX Provider 插件（XXXL，评审中）

---

## 5. Bug 与稳定性

### 严重/新增的安全问题

| Issue | 严重程度 | 描述 | 状态 |
|-------|----------|-------------|--------|
| **[#9528](https://github.com/agentscope-ai/QwenPaw/issues/9528)** | 🔴 **严重** | **Landlock 沙箱逃逸** — 每命令执行脚本写入共享 `/tmp` 目录，导致可在非隔离环境中执行任意宿主代码（CWE-367）。影响 Linux 上的治理沙箱。 | 待处理（1 条评论） |

### 高优先级 Bug

| Issue | 描述 | 修复 PR | 状态 |
|-------|-------------|--------|--------|
| **[#9530](https://github.com/agentscope-ai/QwenPaw/issues/9530)** | Windows 上 `run_code` 中 Python 子进程因继承 stdin 而挂起 | — | 待处理 |
| **[#9537](https://github.com/agentscope-ai/QwenPaw/issues/9537)** | 系统只读路径的子路径未强制执行 `deny_paths` | [#9539](https://github.com/agentscope-ai/QwenPaw/pull/9539) 已合并 | 已修复 |
| **[#9536](https://github.com/agentscope-ai/QwenPaw/issues/9536)** | 忽略 `supports_audio=false`；音频阻塞永久破坏会话 | [#9538](https://github.com/agentscope-ai/QwenPaw/pull/9538) 已合并 | 已修复 |
| **[#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)** | 过期的模型覆盖导致对话无法运行 | — | 待处理 |
| **[#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086)** | 无限制的 `full_history=true` 导致后端饱和 | — | 待处理 |
| **[#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506)** | Web App 邮箱登录后进入循环 | — | 待处理 |

### 中等优先级 / 近期已修复

| Issue | 描述 | 修复 | 状态 |
|-------|-------------|-----|--------|
| **[#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412)** | 后台任务通知发错了会话 | [#9414](https://github.com/agentscope-ai/QwenPaw/pull/9414) 已合并 | 已修复 |
| **[#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)** | Windows 版本检测逻辑错误 | — | 已关闭 |
| **[#8616](https://github.com/agentscope-ai/QwenPaw/issues/8616)** | 2.3.0-beta.1 在 Windows 11 IoT LTSC 上无法启动 | — | 已关闭 |
| **[#9303](https://github.com/agentscope-ai/QwenPaw/issues/9303)** | 中轮发送时弹出 "no_active_turn" 提示 | — | 已关闭 |

---

## 6. 功能需求与路线图信号

### 用户请求的功能（待处理）

| Issue | 功能 | 信号强度 | 描述 |
|-------|---------|-----------------|-------------|
| **[#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361)** | 可配置的自动记忆召回闸门 | ⭐⭐⭐ 高 | 为 auto_memory_search 设置预算/阈值控制 |
| **[#9535](https://github.com/agentscope-ai/QwenPaw/issues/9535)** | 自定义 Provider 作为决策模型 | ⭐⭐⭐ 高 | 当前被 `unsupported_provider` 阻断 |
| **[#9358](https://github.com/agentscope-ai/QwenPaw/pull/9358)** | 自动生成聊天标题的专用模型 | ⭐⭐ 中 | 支持使用独立/更廉价的模型生成标题 |
| **[#9421](https://github.com/agentscope-ai/QwenPaw/pull/9421) | 解释 Scroll 压缩决策 | ⭐⭐ 中 | `/history compact` 命令以提高透明度 |

### 近期完成的功能（近期已关闭）

| Issue | 功能 | 影响 |
|-------|---------|--------|
| [#1775](https://github.com/agentscope-ai/QwenPaw/issues/1775) | Codex 风格的转向模式（中轮修正） | ⭐⭐⭐ |
| [#7461](https://github.com/agentscope-ai/QwenPaw/issues/7461) | 轮内排队事件（中工具消息） | ⭐⭐⭐ |
| [#8774](https://github.com/agentscope-ai/QwenPaw/issues/8774) | 正在运行对话的中轮转向 | ⭐⭐⭐ |
| [#7056](https://github.com/agentscope-ai/QwenPaw/issues/7056) | 后台任务回调机制 | ⭐⭐ |
| [#8442](https://github.com/agentscope-ai/QwenPaw/issues/8442) | Linux 桌面版 parity（deb + AppImage） | ⭐⭐ |

### 路线图信号

- **语音集成** 通过 [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) 全双工通话持续推进
- **多 Agent 切换**（QwenPaw ↔ Codex）见 [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)
- **Apple Silicon 支持** 通过 [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) 的 MLX 插件
- **记忆系统改造** 鉴于 [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) 的社区参与度，可能性较高

---

## 7. 用户反馈汇总

### 痛点

| 主题 | 频率 | 示例 Issue |
|-------|-----------|-------------------|
| **会话持久化失效** | 高 | #9377（过期模型）、#6542（崩溃数据丢失）、#9086（无限制历史） |
| **记忆/召回开销** | 高 | #9361（过多上下文）、#9540（schema 膨胀） |
| **平台特定问题** | 中 | #8616（Windows IoT）、#9530（Windows stdin）、#9176（Windows mypy） |
| **登录/认证流程** | 中 | #9506（Web App 循环） |
| **安全顾虑** | 中 | #9528（沙箱逃逸） |

### 满意度信号

- **功能完成势头：** 中轮修正、后台任务和 Linux 桌面版均已发布——社区请求正在得到响应
- **多平台推进：** 桌面功能（文件定位、语音）表明桌面应用正在加大投入
- **开发者体验：** 工具 schema 排序（[#6953](https://github.com/agentscope-ai/QwenPaw/pull/6953)）、pip 引导（[#9430](https://github.com/agentscope-ai/QwenPaw/pull/9430)）和技能池排序（[#9429](https://github.com/agentscope-ai/QwenPaw/pull/9429)）体现了对 DX 的重视

### 观察到的使用场景

- **长时任务修正：** 转向模式和中轮发送请求表明存在生产工作流使用场景
- **多渠道部署：** Issue 覆盖 Console、Telegram、Windows、Linux、macOS、Web App
- **企业/安全敏感场景：** 提及沙箱安全、Provider 隔离、审批级别

---

## 8. 待办关注

### 需要维护者关注的问题（3 天以上无活动，高影响）

| Issue | 历时 | 影响 | 描述 |
|-------|-----|--------|-------------|
| **[#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086)** | 23 天 | 高 | 无限制的 `full_history=true` 使后端饱和；会话无法恢复 |
| **[#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506)** | 3 天 | 高 | Web App 登录循环，阻止移动端用户 |
| **[#9530](https://github.com/agentscope-ai/QwenPaw/issues/9530)** | 1 天 | 中 | Windows 子进程 stdin 挂起 |
| **[#9535](https://github.com/agentscope-ai/QwenPaw/issues/9535)** | 1 天 | 中 | 自定义决策模型 Provider 无法保存 |

### 需要评审的陈旧 PR

| PR | 历时 | 规模 | 描述 |
|----|----|------|-------------|
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) | 91 天 | XXL | 模型降级冷却机制 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | 50 天 | XXXL | MLX Provider 插件（Apple Silicon） |
| [#6953](https://github.com/agentscope-ai/QwenPaw/pull/6953) | 139 天 | S | 工具 schema 排序以支持前缀缓存 |

### 安全事项

| Issue | 历时 | 严重程度 | 描述 |
|-------|-----|----------|-------------|
| **[#9528](https://github.com/agentscope-ai/QwenPaw/issues/9528)** | 1 天 | 🔴 严重 | 通过 `/tmp` 竞态条件的 Landlock 沙箱逃逸 |

---

## 汇总表

| 指标 | 数值 |
|--------|-------|
| Issue 更新（24h） | 26（11 待处理，15 已关闭） |
| PR 更新（24h） | 47（30 待处理，17 已合并/关闭） |
| 新版本发布 | 0 |
| 严重 Bug | 1（安全问题：#9528） |
| 高优先级 Bug | 6 |
| 修复 PR 合并数 | 3（#9538、#9539、#9414） |
| 活跃的功能 PR | 20+（包含多项 XXXL 级别的系统改造） |

---

*本摘要基于 QwenPaw（agentscope-ai/QwenPaw）2026-12-29 的数据生成*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the Markdown structure intact
2. Keep all URLs, numbers, code references, issue numbers, etc. unchanged
3. Use natural technical Chinese - the register of a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me go through this carefully section by section.

Key technical terms to consider:
- "ZeroClaw" - keep as-is (project name)
- "github.com/zeroclaw-labs/zeroclaw" - keep as-is
- "Release" - 版本发布
- "PR" - PR (Pull Request) - can keep as PR
- "Issue" - Issue/议题
- "Community" - 社区
- "Bugs & Stability" - 缺陷与稳定性
- "Feature Requests" - 功能请求
- "Roadmap" - 路线图
- "User Feedback" - 用户反馈
- "Backlog" - 待办事项/积压

Let me translate section by section:
</think>


# ZeroClaw 项目日报 — 2026-12-29

## 1. 今日概览

ZeroClaw 今日展现出极高的开发活跃度，过去 24 小时内有 50 个 PR 和 16 个 Issue 更新。项目在内存、Provider 和安全子系统中均表现出色。值得注意的是，v0.9.1 版本已处于发布分支，今日有 8 个 PR 被标记为该里程碑。不过，CI 流水线因 14 个 RUSTSEC 漏洞通告（RUSTSEC-2026-0691 至 RUSTSEC-0704、0724）而触发失败告警，需要立即处理依赖更新。整体健康状况良好——23 个 PR 已合并/关闭，多项功能取得进展——但漏洞告警扫描失败是最紧迫的问题，需要维护者立即关注。

---

## 2. 版本发布

**今日无新版本发布。** 上一个版本工作面向 v0.9.1，有多个 PR 以 `release:v0.9.1` 标签合并。使用早期版本的用户应关注即将发布的 v0.9.1，其中包含 OIDC 刷新令牌（ADR-017）、Windows 测试跳过修复和 SMTP 安全补丁。

---

## 3. 项目进展

### 今日合并/关闭的 PR（共 23 个）

| PR | 标题 | 影响范围 | 规模 |
|----|------|----------|------|
| [#12576](https://github.com/zeroclaw-labs/zeroclaw/pull/12576) | 有限授权委托的 Owner 平面路由文档 | 文档 | XS |
| [#13584](https://github.com/zeroclaw-labs/zeroclaw/pull/13584) | 模型输出中断后的安全恢复指南 | Agent/Runtime | S |
| [#12882](https://github.com/zeroclaw-labs/zeroclaw/pull/12882) | web_fetch 目标的可溯源规则（SSRF 防护） | 安全、工具 | XL |
| [#12644](https://github.com/zeroclaw-labs/zeroclaw/pull/12644) | 修复 Rust 1.99 兼容性的 Clippy lint | CI | S |
| [#12510](https://github.com/zeroclaw-labs/zeroclaw/pull/12510) | Windows 上跳过 reply-end write-deadline 测试 | Gateway | XS |
| [#12496](https://github.com/zeroclaw-labs/zeroclaw/pull/12496) | ADR-017：守护进程持有的 OIDC 刷新令牌 | 安全, v0.9.1 | XS |
| [#12552](https://github.com/zeroclaw-labs/zeroclaw/pull/12552) | SMTP 漏洞通告补丁（RUSTSEC-2026-0560 至 -0565） | 依赖 | XS |
| [#12352](https://github.com/zeroclaw-labs/zeroclaw/pull/12352) | 识别 Claude Opus 5.5 及仅自适应模型 | Provider | M |
| [#12105](https://github.com/zeroclaw-labs/zeroclaw/pull/12105) | 在 OpenAI Responses 请求中保留工具结果图片 | Provider | M |
| [#13681](https://github.com/zeroclaw-labs/zeroclaw/pull/13681) | 拒绝非整数 pushover priority | 工具 | XS |
| [#12671](https://github.com/zeroclaw-labs/zeroclaw/pull/12671) | 有限 Qwen 视频策略例外文档 | 文档 | XS |
| [#12584](https://github.com/zeroclaw-labs/zeroclaw/pull/12584) | 合并 fan-in 审批说明 | 文档 | XS |
| [#12589](https://github.com/zeroclaw-labs/zeroclaw/pull/12589) | 移除未链接的移动端入口 | Desktop | XS |

**重要进展：**
- **SSRF 防护增强**：PR #12882 为 `web_fetch` 目标添加了可溯源规则，当 `allowed_domains = ["*"]` 时可防止通过精心构造的 URL 实现数据泄露
- **Anthropic 模型支持**：PR #12352 为 Claude Opus/Sonnet/Haiku 4.7+ 启用了自适应思考功能
- **Rust 1.99 准备**：PR #12644 清除了 Clippy lint 问题，为工具链升级扫清障碍

---

## 4. 社区热点话题

### 最活跃的讨论

**Issue #10755 — 内存偏好溯源问题**（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)）  
- **活跃度**：8 条评论 | 状态：已接受 | 风险：高  
- **主题**：合并 typed `Preference` 幸存者时跳过分类，可能导致溯源元数据丢失  
- **信号**：反映出内存系统的深层复杂性；用户重视 AI 决策的审计追踪

**Issue #10884 — 流式响应 300 秒超时硬编码**（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)）  
- **活跃度**：5 条评论 | 状态：进行中 | 风险：中  
- **主题**：OpenAI 兼容的流式客户端无法提高空闲超时；`slow-first-token` 场景下会失败  
- **信号**：Provider 抽象层需要按部署场景配置超时

**Issue #11324 — 守护进程身份验证**（[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11324)）  
- **活跃度**：4 条评论 | 状态：被阻塞 | 风险：高  
- **主题**：将 CLI 守护进程客户端身份检查合并到 `call_local`；统一单次客户端  
- **信号**：多代理部署的安全加固；需要架构重构

**PR #13587 — pgvector 混合召回**（[链接](https://github.com/zeroclaw-labs/zeroclaw/pull/13587)）  
- **活跃度**：积极开发中 | 风险：高 | 规模：XL  
- **主题**：PostgreSQL 内存后端通过 pgvector 余弦相似度召回获得向量相似性搜索  
- **信号**：内存能力重大扩展；用户对混合搜索需求强烈

**PR #12316 — SimpleX 消息集成**（[链接](https://github.com/zeroclaw-labs/zeroclaw/pull/12316)）  
- **活跃度**：评审进行中 | 规模：XL  
- **主题**：添加 SimpleX 联系人配对、语音笔记和加密通话，无需手机号  
- **信号**：注重隐私的用户希望有无电话的通信渠道

---

## 5. 缺陷与稳定性

### 严重 / 高风险

| Issue | 标题 | 状态 | 需要的行动 |
|-------|------|------|------------|
| [#13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798) | **CI：漏洞告警扫描失败**（14 个 RUSTSEC 漏洞） | 打开 | **需要立即处理** |
| [#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) | 合并时内存溯源丢失 | 已接受 | 需要设计评审 |
| [#11324](https://github.com/zeroclaw-labs/zeroclaw/issues/11324) | call_local 中缺少守护进程身份验证 | 被阻塞 | 取决于 #10876、#11313 |

### 中等风险

| Issue | 标题 | 状态 | 是否有修复 PR |
|-------|------|------|---------------|
| [#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) | 流式响应 300 秒超时硬编码 | 进行中 | — |
| [#12504](https://github.com/zeroclaw-labs/zeroclaw/issues/12504) | Anthropic 重放未签名 thinking 块导致重试失败 | 已关闭 | 已解决 |
| [#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908) | 系统提示词大小预算未强制执行 | 进行中 | — |
| [#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) | 超过 max_system_prompt_chars 时技能被静默丢弃 | 打开 | — |

### 次要 / 今日已解决

| Issue | 标题 | 解决方案 |
|-------|------|----------|
| [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) | Piper TTS 向 Piper HTTP 服务器发送 OpenAI 风格请求 | **已修复** |
| [#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) | `untrusted_guard_sensitivity` 使 guard 和泄露检测器反向移动 | 已关闭 |
| [#11710](https://github.com/zeroclaw-labs/zeroclaw/issues/11710) | 截断的工作区文件给出矛盾指令 | 已关闭 |

**稳定性说明**：RUSTSEC 漏洞告警扫描失败（#13798）是最紧迫的阻塞项，涉及 14 个漏洞，包括 RUSTSEC-2026-0691 至 -0704、-0724。维护者应在 v0.9.1 版本最终确定前优先处理依赖更新。

---

## 6. 功能请求与路线图信号

### 高影响力功能 PR（打开状态）

| PR | 标题 | 就绪度 | 预计版本 |
|----|-------|--------|----------|
| [#13587](https://github.com/zeroclaw-labs/zeroclaw/pull/13587) | PostgreSQL 的 pgvector 混合召回 | 积极开发中 | 可能 v0.10.0 |
| [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) | 组合执行作用域，捕获审批回复 | 积极开发中 | v0.10.0 |
| [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884) | 暴露会话绑定的 Goal 命令（Goal Mode V1，第 7/17 阶段） | 草稿，7/17 阶段 | 多版本迭代 |
| [#13272](https://github.com/zeroclaw-labs/zeroclaw/pull/13272) | AI/ML API Provider + 网页搜索后端 | 需要作者操作 | v0.9.2+ |
| [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) | 异步 `sessions_message` 投递 | 需要作者操作 | v0.9.2+ |
| [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) | SimpleX 消息、语音笔记、加密通话 | 积极开发中 | v0.10.0+ |

### 用户请求的功能（Issue）

| Issue | 标题 | 需求信号 |
|-------|------|----------|
| [#13794](https://github.com/zeroclaw-labs/zeroclaw/issues/13794) | 将未绑定的 cron 结果显示为仪表盘通知 | 1 条评论 |
| [#13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761) | 官方支持 MySQL 8.4 LTS | 1 条评论，正式请求 |
| [#13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791) | Matrix 回复保留 Markdown 引用块 | 1 条评论，S2 严重性 |
| [#13822](https://github.com/zeroclaw-labs/zeroclaw/pull/13822) | 在用量中显示缓存报告覆盖率和推理 token | 今日 PR，M 规模 |

**路线图预测**：  
- **v0.9.1**（即将发布）：OIDC 设备会话连续性、Windows 修复、SMTP 补丁、Anthropic 模型更新  
- **v0.10.0**：pgvector 内存后端、会话作用域组合、SimpleX 渠道、Goal Mode 继续  
- **v0.10.0 之后**：守护进程身份验证（#11324）、MySQL 8 官方支持、流式响应超时配置

---

## 7. 用户反馈汇总

### 报告的痛点

**内存系统可靠性**  
用户反映内存召回时找不到已保存的事实、保存了错误的答案，以及修正后仍保留两个版本（[#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607)）。这影响了对话连续性和用户对内存持久化的信任。

**系统提示词预算危机**  
多个相关 Issue 指出 64000 字符的默认值不够用：技能被静默丢弃（[#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)），系统提示词预算未强制执行（[#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908)）。启用了大量工具的用户体验到代理能力下降，却没有明确的警告。

**流式 Provider 可靠性**  
慢首 token 场景（如复杂推理、工具调用）在 300 秒时超时，尽管已配置 `timeout_secs`（[#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)）。这影响了 OpenAI 兼容、OpenAI Responses 和 Codex Provider。

**Telegram/Matrix 渠道摩擦**  
Matrix 用户在回复中丢失了合法的 Markdown 引用块（[#13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791)）。加上截断的工作区文件给出矛盾指令（[#11710](https://github.com/zeroclaw-labs/zeroclaw/issues/11710)），多渠道用户会遇到令人困惑的代理行为。

### 正面信号

- Piper TTS 缺陷修复（[#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472)）解决了协议不匹配问题  
- Clippy/Rust 1.99 兼容性（[#12644](https://github.com/zeroclaw-labs/zeroclaw/pull/12644)）体现了维护的严谨性  
- OIDC 刷新令牌 ADR（[#12496](https://github.com/zeroclaw-labs/zeroclaw/pull/12496)）满足了企业设备会话需求

---

## 8. 积压事项关注

### 需要维护者关注的长期待回复重要事项

| 项目 | 时长 | 状态 | 阻塞 | 需要的行动 |
|------|-----|------|------|------------|
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) — OIDC 刷新令牌跟踪器 | 34 天 | 跟踪器，2 条评论 | ADR-017 实现 | 指定负责人，设置里程碑 |
| [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884) — Goal Mode V1（第 7/17 阶段） | 71 天 | 草稿 | 策略工作（#11885） | 等待策略 PR；继续后续阶段 |
| [#11324](https://github.com/zeroclaw-labs/zeroclaw/issues/11324) — 守护进程身份验证 | 89 天 | 被阻塞 | — | 通过解决依赖项解除阻塞 |
| [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) — sessions_message 异步化 | 53 天 | 需要作者操作 | — | 作者评审待定 |
| [#13272](https://github.com/zeroclaw-labs/zeroclaw/pull/13272) — AI/ML API Provider | 18 天 | 需要作者操作 | — | 作者评审待定 |

### 面临放弃风险的陈旧 PR

| PR | 标题 | 时长 | 状态 |
|----|-------|-----|------|
| [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) | sessions_message 异步化 | 53 天 | 需要作者操作 |
| [#13272](https://github.com/zeroclaw-labs/zeroclaw/pull/13272) | AI/ML API Provider | 18 天 | 需要作者操作 |

**建议**：维护者应联系停滞 PR 的作者，或考虑关闭并邀请其在准备就绪时重新打开。sessions_message 功能解决了真实的异步消息投递需求。

---

## 汇总表

| 指标 | 数值 |
|------|------|
| 活跃 Issue（24h） | 16（12 打开，4 关闭） |
| 活跃 PR（24h） | 50（27 打开，23 合并/关闭） |
| 版本发布 | 0（v0.9.1 即将发布） |
| 严重缺陷 | 1（RUSTSEC 扫描失败） |
| 高风险 Issue | 5 |
| 中风险 Issue | 4+ |
| 大型功能 PR（XL） | 5 |
| 社区热点 | 3 |
| 积压标记项 | 5 |

---

*日报数据来源于 ZeroClaw GitHub。所有链接：`https://github.com/zeroclaw-labs/zeroclaw/`*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*