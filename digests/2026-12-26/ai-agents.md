# OpenClaw 生态日报 2026-12-26

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-26 02:35 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates, project names, repository slugs, usernames, version tags, file paths, API/config identifiers verbatim
4. Keep issue/PR references like #12345 as-is
5. Use natural technical Chinese - the register of a Chinese developer newsletter

Let me translate this carefully, making it read naturally in Chinese while preserving all the technical elements.

Key terms to translate consistently:
- Project Digest → 项目速递 / 项目概览
- Overview → 概览
- Releases → 发版
- Project Progress → 项目进展
- Community Hot Topics → 社区热点
- Bugs & Stability → 缺陷与稳定性
- Feature Requests & Roadmap Signals → 功能需求与路线图信号
- User Feedback Summary → 用户反馈摘要
- Backlog Watch → 积压项关注
- Critical → 严重
- High Priority → 高优先级
- Regression → 回归
- Pain Points → 痛点
- Positive Signals → 正面信号
- Long-Unanswered → 长期未回应

Let me translate section by section.
</think>


# OpenClaw 项目速递 — 2026-12-26

## 1. 今日概览

OpenClaw 保持高活跃度，过去 24 小时内有 **500 个 issue 和 500 个 PR 有所更新**，其中 96 个 issue 和 158 个 PR 被关闭或合并。项目中各渠道活跃度健康，342 个开放 PR 待审。两个近期版本已发布（v2026.12.21 稳定版和 v2026.12.24-beta.1），其中 beta 版修复了升级失败时的回滚行为。社区正在积极排查插件加载和内存管理的性能回归问题，同时多项针对 WebUI Talk 功能的多部分 UI 改进正在推进中。

## 2. 发版

### v2026.12.24-beta.1
**主要变更：**
- **回滚安全性提升**：失败的升级现在会保留用户聊天记录并恢复 `HEARTBEAT.md` 状态，解决了升级失败时的数据丢失问题
- **聊天消息修复**：部分发送后的完整回答现在会被送达，包括文件附件
- 相关 issue：[#230670](https://github.com/openclaw/openclaw/issues/230670)、[#214099](https://github.com/openclaw/openclaw/issues/214099)

### v2026.12.21
**里程碑数据**：3,361 次提交 · 1,894 个 PR · 157 位贡献者

完整发版说明见 [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases)。

---

## 3. 项目进展

### 已合并/关闭的 PR（今日）
| PR | 描述 | 规模 |
|-----|------|------|
| [#233161](https://github.com/openclaw/openclaw/pull/233161) | fix(ci): await sidebar roster initialization | XS |
| [#233163](https://github.com/openclaw/openclaw/pull/233163) | fix(android): mark answer as read only when chat is on screen | L |
| [#228476](https://github.com/openclaw/openclaw/pull/228476) | fix: make Windows CLI commands faster when Gateway runs unattended | S |

### 推进中的活跃 PR
| PR | 描述 | 状态 |
|-----|------|------|
| [#232239](https://github.com/openclaw/openclaw/pull/232239) | fix: keep Talk messages in place during tool calls and interruptions | ⏳ waiting on author |
| [#232238](https://github.com/openclaw/openclaw/pull/232238) | feat: show live Talk speech below written answer in Chat | ⏳ waiting on author |
| [#222786](https://github.com/openclaw/openclaw/pull/222786) | feat: keep chatting while a request runs in background | ⏳ waiting on author |
| [#227813](https://github.com/openclaw/openclaw/pull/227813) | fix: keep chat channels connected when unrelated plugin reloads | ⏳ waiting on author |
| [#233127](https://github.com/openclaw/openclaw/pull/233127) | fix: find chats untouched for over 30 days by their words again | ⏳ waiting on author |
| [#233132](https://github.com/openclaw/openclaw/pull/233132) | fix: stop plugin reloads from freezing Gateway twice | 👀 ready for maintainer look |
| [#233109](https://github.com/openclaw/openclaw/pull/233109) | fix: reduce Linux CPU use while commands stay within memory budget | ⏳ waiting on author |
| [#233134](https://github.com/openclaw/openclaw/pull/233134) | fix: keep scheduled jobs on their saved subscription after upgrade | ⏳ waiting on author |

---

## 4. 社区热点

### 互动最活跃的 Issue（按评论数排序）

**1. [#160959](https://github.com/openclaw/openclaw/issues/160959)** — 捕获大型外部插件时 Gateway 阻塞数分钟 *(96 条评论)*
- **严重程度**：P0，2026.9.6 回归
- **核心问题**：插件生成捕获在启动时和模型运行时重发布时阻塞事件循环数分钟
- **影响**：崩溃循环，大依赖树场景下 UX 体验极差
- **标签**：`impact:crash-loop`，`clawsweeper:source-repro`

**2. [#185111](https://github.com/openclaw/openclaw/issues/185111)** — 大会话上下文读取在应用限制前扫描完整会话记录 *(42 条评论)*
- **严重程度**：P1，行为缺陷
- **核心问题**：包含 231,865 条事件的大会话，快照读取耗时 19–25 秒
- **影响**：UX 体验差，保留会话性能劣化
- **标签**：`impact:ux-friction`，`clawsweeper:source-repro`

**3. [#181662](https://github.com/openclaw/openclaw/issues/181662)** — npm update 导致 Gateway 在 activating 阶段停止约 19 分钟 *(30 条评论)*
- **严重程度**：P2，随发版恶化中的回归
- **核心问题**：更新流程在空闲主机上阻塞 Gateway 激活
- **影响**：停机时间延长，用户体验下降

**4. [#207162](https://github.com/openclaw/openclaw/issues/207162)** — SQLite WAL 损坏 → B-tree 损坏及 SIGKILL *(28 条评论，已关闭)*
- **严重程度**：P0，数据丢失 + 崩溃循环
- **核心问题**：运行中的 Gateway 下 WAL inode 被替换 → Linux ext4 上损坏
- **状态**：已关闭，修复进行中

**5. [#211588](https://github.com/openclaw/openclaw/issues/211588)** — 插件加载在 Gateway 主线程上每次都重新复制整个依赖包 *(22 条评论)*
- **严重程度**：P1，可能导致崩溃循环
- **核心问题**：每次 agent 运行都复制/哈希完整依赖闭包，无复用
- **影响**：macOS Node 26.14 上出现 2.5–11.7 秒阻塞

### 底层需求信号
头部 issue 揭示了反复出现的主题：
- **插件生命周期性能**：#160959 和 #211588 均源于插件加载效率问题
- **内存/资源管理**：#182369（RSS 增长）、#203897（npm 树半写入）
- **冷存储搜索**：#204970（归档聊天无法访问）正通过 [#233127](https://github.com/openclaw/openclaw/pull/233127) 解决

---

## 5. 缺陷与稳定性

### 严重级别（P0）
| Issue | 描述 | 状态 |
|-------|------|------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | 插件捕获期间 Gateway 事件循环阻塞数分钟 | Open，96 条评论 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL 损坏 → SIGKILL | 已关闭 |

### 高优先级（P1）
| Issue | 描述 | 修复 PR |
|-------|------|---------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 上下文限制应用前扫描完整会话记录 | — |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件加载每次运行都复制完整依赖闭包 | — |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) | Gateway RSS 堆外内存每小时增长约 0.1 GiB | — |
| [#162211](https://github.com/openclaw/openclaw/issues/162211) | 启动时阻塞事件循环 40–200 秒 → 重启循环 | — |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) | Signal 上工具调用前的 Assistant 文本被丢弃 | — |
| [#232621](https://github.com/openclaw/openclaw/issues/232621) | 使用 sessions_yield 时 A2A 任务丢失最终答案 | — |
| [#209745](https://github.com/openclaw/openclaw/issues/209745) | Telegram 语音预检在错误的 store 中解析媒体认证 | — |

### 回归关注
- **npm update 回归**：#181662 显示 Gateway 激活阻塞问题随发版加重
- **SQLite WAL 回归**：#207162 在 2026.11.10 上确认，已关闭待修复
- **插件捕获回归**：#160959 追溯至 2026.9.6 发版的 #144252

---

## 6. 功能需求与路线图信号

### 高互动功能需求

**1. 后台命令支持** — [#222786](https://github.com/openclaw/openclaw/pull/222786)
- 允许在请求后台运行期间继续聊天
- 状态：PR 进行中（规模 XL，等待作者响应）

**2. Talk 语音实时展示** — [#232238](https://github.com/openclaw/openclaw/pull/232238) + [#232239](https://github.com/openclaw/openclaw/pull/232239)
- Talk 响应期间在书面回答下方显示实时语音
- 属于语音交互 3 部分 UI 大改版

**3. 冷存储搜索** — [#233127](https://github.com/openclaw/openclaw/pull/233127)
- 恢复按关键词搜索 30 天以上未互动聊天的能力
- 直接解决 #204970 的用户痛点

**4. claude-cli 云端部署** — [#212070](https://github.com/openclaw/openclaw/issues/212070)
- 在 Gateway 主机外运行 Claude Code agent 轮次（如云端工作节点）
- 适用于 Raspberry Pi 5 小型主机部署场景

**5. LiteLLM 音频转录** — [#211988](https://github.com/openclaw/openclaw/issues/211988)
- 注册 LiteLLM 插件用于媒体理解音频转录

### 预计下一发版候选
基于 PR 成熟度和审阅状态：
- 插件重载冻结修复（[#233132](https://github.com/openclaw/openclaw/pull/233132)）— 等待维护者关注
- 定时任务订阅升级后保留（[#233134](https://github.com/openclaw/openclaw/pull/233134)）— P1 安全影响修复
- Linux CPU 优化适配内存预算（[#233109](https://github.com/openclaw/openclaw/pull/233109)）— 解决 #206082

---

## 7. 用户反馈摘要

### 痛点识别

**资源受限硬件上的性能问题**
- Raspberry Pi 用户报告 Gateway 启动耗时 168+ 秒，超过无头引导超时时间（[#200672](https://github.com/openclaw/openclaw/issues/200672)）
- 大会话操作耗时数分钟，产生"卡死"感知（[#203471](https://github.com/openclaw/openclaw/issues/203471)）

**升级/回滚问题**
- 升级失败导致数据丢失（聊天记录未保留）是主要关切；v2026.12.24-beta.1 已解决
- npm update 流程使 Gateway 长时间处于停止状态（[#181662](https://github.com/openclaw/openclaw/issues/181662)）

**跨平台不一致**
- Android：点击通知打开空白聊天而非对话（[#197221](https://github.com/openclaw/openclaw/issues/197221)）
- Windows：Gateway 无人值守运行时 CLI 命令较慢（[#228476](https://github.com/openclaw/openclaw/pull/228476)）
- Telegram：关联账号在 WebUI 和 Telegram 中显示的发送者外观不同（[#197730](https://github.com/openclaw/openclaw/issues/197730)）

**搜索与发现**
- 用户无法回忆一周前说过的内容，因为 7 天后默认进入冷存储（[#204970](https://github.com/openclaw/openclaw/issues/204970)）
- 会话搜索完全排除冷归档的对话记录

### 正面信号
- 社区积极贡献多部分 UI 改进 PR（[joelagnel](https://github.com/joelagnel)、[daniel-lxs](https://github.com/daniel-lxs)）
- Codex 工具选择插件生态扩展（[#233119](https://github.com/openclaw/openclaw/pull/233119)）
- 回滚改进表明对数据安全关切的响应速度

---

## 8. 积压项关注

### 长期未回应的重要 Issue

| Issue | 龄期 | 优先级 | 描述 | 最后更新 |
|-------|------|--------|------|----------|
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | 约 3.5 个月 | P2 | Android 通知体验：会话感知提醒 | 2026-12-25 |
| [#143973](https://github.com/openclaw/openclaw/issues/143973) | 约 3.5 个月 | P2 | view_image base64 导致会话记录臃肿（占存储 80%） | 2026-12-25 |
| [#111943](https://github.com/openclaw/openclaw/issues/111943) | 约 5 个月 | P3 | 学习型子系统模型 + 推理可配置 | 2026-12-25 |
| [#116176](https://github.com/openclaw/openclaw/issues/116176) | 约 5 个月 | P2 | Signal autoStart 守护进程绑定对齐 | 2026-12-26 |
| [#156072](https://github.com/openclaw/openclaw/pull/156072) | 约 3 个月 | P2 | 结构化执行退出事件中保留所属 run id | 2026-12-26 |

### 需要维护者关注的 Issue

| PR/Issue | 状态 | 描述 |
|----------|------|------|
| [#233132](https://github.com/openclaw/openclaw/pull/233132) | 👀 ready for maintainer look | 阻止插件重载两次冻结 Gateway |
| [#227654](https://github.com/openclaw/openclaw/pull/227654) | 👀 ready for maintainer look | 测试沙箱：测量已安装工作区升级 |
| [#233130](https://github.com/openclaw/openclaw/pull/233130) | 👀 ready for maintainer look | 在长聊天中更快读取已保存的工具排名 |
| [#156072](https://github.com/openclaw/openclaw/pull/156072) | 👀 ready for maintainer look | 结构化执行退出事件中保留所属 run id |
| [#232150](https://github.com/openclaw/openclaw/pull/232150) | 👀 ready for maintainer look | 显示目标正在等待什么 |

### 待决策的陈旧项
- [#143387](https://github.com/openclaw/openclaw/issues/143387)：Android 通知功能标记为"仅提案，暂不推进"
- [#192040](https://github.com/openclaw/openclaw/issues/192040)：Gateway 自有内存重索引功能请求，已关闭
- 多个 P2/P3 功能请求标记 `clawsweeper:needs-product-decision`，等待路线图优先级确定

---

*本速递基于 OpenClaw GitHub 数据生成。详情请访问 [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)。*

---

## 横向生态对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese, following specific rules:
- Output ONLY the translation, no preamble, no explanation, no markdown fences around the whole output
- Preserve the Markdown structure exactly
- Keep URLs, links, code, numbers, dates, project names, slugs, version tags, file paths, API/config identifiers as-is
- Use natural technical Chinese register - not literal word-for-word

Let me translate this carefully, maintaining all formatting and using appropriate Chinese technical terminology.

Let me go through section by section:

Title: "Personal AI Agent Open-Source Ecosystem: Cross-Project Comparison Report"
- 翻译: "个人AI Agent开源生态：跨项目对比报告"

Let me do this systematically and carefully.
</think>


# 个人AI Agent开源生态：跨项目对比报告
**报告日期：** 2026年12月26日 | **分析项目：** 4个

---

## 1. 生态全景

2026年12月末，个人AI助手与Agent开源生态正处于蓬勃但分化的发展阶段。OpenClaw在绝对规模上占据主导地位——issue和PR活跃度是其他项目的10倍——但同时背负着大型复杂代码库的维护负担，涵盖多会话、多渠道和插件加载等职责。Hermes Agent保持稳定的中等活跃度，以安全优先的姿态进行维护，并与Claude Cowork功能面积极对齐。QwenPaw虽然贡献者数量看似有限，但产出效率惊人，在console、runtime和plugin子系统中快速推送定向修复。ZeroClaw同样展示了高产出，以Rust原生架构瞄准无头（headless）和服务端部署场景。在四个项目中，核心主题高度一致：**会话和状态持久化**、**网关高负载下的可靠性**、**多渠道联邦**和**工具安全加固**——这表明整个生态已基本走完初期功能探索阶段，进入了更艰难的生产环境加固工程周期。

---

## 2. 活跃度对比

| 指标 | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **Issue更新量（24h）** | 500 | 50 | 1 | 11 | 39 |
| — open/活跃中 | 404 | 40 | 1 | 9 | 36 |
| — 已关闭 | 96 | 10 | 0 | 2 | 3 |
| **PR更新量（24h）** | 500 | 50 | 0 | 35 | 50 |
| — open | 342 | 44 | 0 | 31 | 49 |
| — 已合并/关闭 | 158 | 6 | 0 | 4 | 1 |
| **新发布版本（24h）** | 2 | 1 | 0 | 0 | 0 |
| **P0级紧急Bug（open）** | 2 | 1 | 1 | 0 | 5 |
| **P1级Bug（open）** | 7 | 2 | 0 | 1 | 7 |
| **安全漏洞（open）** | 1 | 2 | 0 | 2 | 2 |
| **大型功能PR（≥XL）** | 3 | 0 | 0 | 3 | 3 |
| **健康等级** | 🟢 第一梯队 | 🟢 第二梯队 | 🔴 第四梯队 | 🟡 第三梯队 | 🟢 第二梯队 |
| **主要语言** | TypeScript/Node | TypeScript | TypeScript | TypeScript/Python | Rust |

**评分方法：** 活跃度规模（40%）、发布频率（15%）、Bug修复速度（25%）、安全响应（20%）。梯队说明：第一梯队 = 高规模、高速度、多子系统并发推进。第二梯队 = 活跃度高，维护节奏清晰。第三梯队 = 聚焦型，精准定向开发。第四梯队 = 活动极低，存在单点关键问题。

---

## 3. OpenClaw的定位

### 相比同行的优势

| 维度 | OpenClaw的定位 | 与同行对比 |
|---|---|---|
| **社区规模** | v2026.12.21版本含157位贡献者、3,361次提交——贡献者数量和提交历史均为最大 | Hermes：团队更小、贡献者更少；QwenPaw/ZeroClaw：公开贡献者数量更少 |
| **发布节奏** | 24小时内发布2个版本（beta + stable），342个PR在推进中——吞吐量最高 | Hermes：canary发布；QwenPaw：补丁节奏；IronClaw/ZeroClaw：近期无发布 |
| **功能广度** | 覆盖桌面端、移动端（Android）、WebUI、Telegram、Signal、A2A协议、插件SDK、Codex集成 | 渠道覆盖最全面；Hermes专注桌面/移动端；ZeroClaw面向无头/服务端 |
| **文档深度** | `docs.openclaw.ai` 提供发布说明、迁移指南、插件SDK文档 | 仅OpenClaw和Hermes具备成熟文档体系 |
| **生态集成** | Codex工具、A2A任务协议、npm插件生态、网关守护进程架构 | 独有的Codex集成；A2A在其他项目中仍处于萌芽阶段 |

### 技术路线差异

**OpenClaw** 采用Node.js/TypeScript单体架构，网关守护进程负责会话状态管理，SQLite WAL模式做持久化，内建插件系统运行在进程内。架构以桌面端UX为首要目标，深耕操作系统集成（Android、Signal、Telegram、Web UI），对外暴露插件SDK，允许第三方工具在运行时注入。会话压缩和上下文管理由服务端处理，客户端侧流式返回。

**Hermes Agent** 技术路线与OpenClaw相近，但更聚焦桌面端，具备Claude Cowork兼容的功能集（敏感域名排除、黑名单机制），插件SDK暴露 `host.openSession` 和 `host.composer.submit` 接口。架构重心放在工具执行周围的审批和安全边界上，对审批卡片（approval card）和意图确认（intent-ack）子系统的强调更突出。

**ZeroClaw** 是Rust原生架构——一个根本不同的工程选择，反映了对内存安全、守护进程级性能和无头/服务端部署的重视。其 `cargo-audit`/`cargo-deny` CI流水线、子进程进程内存限制、二进制大小门控（64 MiB上限）表明这是一个生产服务端优先的设计思路，而非桌面端优先。ACP（Agent Communication Protocol）作为会话联邦层实现多渠道架构。

**QwenPaw** 混合使用Python和TypeScript，拥有强大的插件SDK和统一Console、渠道和后台任务会话消息的runtime。其类crontab任务调度器（`cron update` 保留字段）和 `zeroclaw acp` 服务器模式将其定位为自托管Agent中心。代码库优先考虑开发者体验（CLI工具、cron持久化、MCP OAuth）而非桌面端UX。

**IronClaw** 是规模最小的参与者，似乎充当围绕Anthropic API的薄封装或集成层，主要关注OAuth令牌生命周期管理。

### 社区规模对比

| 指标 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| 贡献者数量（发布基准） | 157 | 未公开 | 未公开 | 未公开 |
| 提交量（里程碑维度） | 3,361 | 未公开 | 未公开 | 未公开 |
| 推进中的PR | 342 | 44 | 49 | 31 |
| 活跃贡献者（24h issue+PR估算） | 约50–80人 | 约10–15人 | 约5–10人 | 约8–12人 |

OpenClaw相对次活跃项目10倍的活跃度比率，反映了其要么拥有大得多的贡献者群体，要么issue提交速度极高，抑或两者兼有。对于选择平台的AI Agent开发者而言，这意味着最强的文档、插件生态和社区支持——但同时也意味着最大的维护面和最多的open状态的bug。

---

## 4. 共享技术聚焦领域

以下需求在多个项目中均有出现，表明整个生态面临共同的工程压力：

### A. 会话状态持久化与恢复

| 项目 | 具体需求 |
|---|---|
| **OpenClaw** | 30天以上未操作的聊天无法通过冷存储搜索命中（#204970）；大会话上下文读取在达到限制前会扫描完整对话记录（#185111） |
| **Hermes Agent** | 移动端会话结束后仍显示"running"（#160581）；`/sessions all` 无法发现其他界面创建的会话（#158618）；重新打开已压缩聊天会丢失最早的若干条消息 |
| **ZeroClaw** | Budget超限的Code在会话恢复后丢失可见进度（#10659）；ACP会话中失败的turn在守护进程RPC路径上未做持久化（#10673） |
| **QwenPaw** | CronJobState（`last_run_at`、`last_status`、`last_error`）重启后无法保留（#9494）；ACP会话未出现在 `chats.json` 中（#9485） |

**影响：** 每个项目都在与同一个根本问题搏斗——跨越长时间周期、在重启、断连和压缩事件中存活的Agent会话。没有一个项目彻底解决了会话连续性问题。在此任一平台上构建的开发者都应预期遇到会话状态边界情况，并应规划明确的会话状态迁移和恢复逻辑。

### B. 网关 / Runtime可靠性

| 项目 | 具体需求 |
|---|---|
| **OpenClaw** | 插件捕获时网关事件循环阻塞数分钟（#160959，2026年9月6日引入的回归）；RSS每增长约0.1 GiB/h（#182369）；启动时阻塞事件循环40–200秒（#162211） |
| **ZeroClaw** | Budget enforcement模式（`warn`/`route_down`）被忽略，始终走阻断逻辑（#12500）；渠道turn在每条消息上都重新预填充完整对话（#13549） |
| **QwenPaw** | Cron update错误地覆盖未修改的字段（#6236 刚刚修复）；runtime写入的可执行测试fixture在并行门控下需要加固（#9965） |
| **Hermes Agent** | drain的FIFO读取期间队列取消导致队列悬空（#176615 刚刚修复）；`hermes update --no-gateway-restart` 仍然会停止整个集群（#131149） |

**影响：** "网关守护进程"模式——一个管理会话、工具调用和API路由的持久化后台进程——是普遍做法但成熟度不足。所有项目都在并发控制、内存管理和事件循环阻塞方面遇到runtime稳定性问题。这是整个生态中优先级最高的工程领域。

### C. 多渠道 / 多协议联邦

| 项目 | 具体需求 |
|---|---|
| **OpenClaw** | Signal在工具调用前的assistant文本会丢失（#101793）；Telegram语音预检在错误的store中解析媒体认证（#209745）；A2A任务使用 `sessions_yield` 时最终答案丢失（#232621） |
| **Hermes Agent** | Discord实时turn重定向显示回复失败并附带网关元数据（#165706）；群组聊天工作区切换器变更了私聊Bot Chat的工作目录（#175841） |
| **QwenPaw** | 渠道中 `/model` 命令无法覆盖固定的会话级模型（#8725，开放43天）；ACP服务器会话在Web Console中不可见（#9485） |
| **ZeroClaw** | 渠道来源信息在runtime准入和路由层需要保留（#10891）；WhatsApp Web忽略 `force_voice`（#11059）；Telegram渠道无法配置（#8505，开放6个月） |

**影响：** 跨渠道部署——单个Agent会话横跨Telegram、Discord、Signal、WhatsApp、飞书、钉钉、ACP和Web——是所有项目的既定目标，但没有一家完全解决了跨渠道状态、身份和路由问题。这是整个生态第二高的优先级。

### D. 工具安全加固

| 项目 | 具体需求 |
|---|---|
| **OpenClaw** | 长对话中工具调用排序查询性能下降（#233130）；`exempt_file_extensions` 剪枝需要检查 `ToolCallBlock.input`（#233093） |
| **ZeroClaw** | shell/skill_tool子进程缺少进程内存限制（#6916）；`find -delete` 绕过工具守卫（#5843）；shell `-c` 包装器绕过 `rm` 安全检查（#9492） |
| **Hermes Agent** | 审批系统：伪造的key标记隐藏命令（#176545 刚刚修复）；压缩将工具结果晋升为用户意图——安全边界违规（#161043） |
| **QwenPaw** | `find -delete` 被识别为危险操作（#5843 刚刚合并）；shell `-c` 包装器需要解包（#9492 已提交）；工具守卫加固持续推进中 |

**影响：** 工具安全是普遍关注点，尤其在shell命令注入（`find -delete`、`rm -rf`、`-c` 包装器）和工具结果边界执行（防止工具输出在压缩中成为用户意图）方面。社区正在收敛于一个共享的工具守卫分类体系。

### E. 身份认证与API集成

| 项目 | 具体需求 |
|---|---|
| **IronClaw** | 所有OAuth订阅请求因Anthropic Agent SDK marker要求返回429——完全认证阻断（#8183） |
| **OpenClaw** | Telegram语音预检在错误的store中解析媒体认证（#209745，安全问题）；npm更新网关认证处理 |
| **Hermes Agent** | 自动标题在NVIDIA integrate API上100%失败（#176318）；已存储OAuth profiles支持（#9420 进行中） |
| **QwenPaw** | MCP OAuth refresh token轮转未持久化（#8828）；无头部署场景下粘贴URL作为MCP登录备选（#13714） |

**影响：** OAuth和API密钥生命周期管理——令牌轮转、作用域执行、各provider特定癖好（NVIDIA的reasoning-off拒绝、Anthropic的SDK marker要求、OpenRouter流式输出清理）——是反复出现的痛点。各项目正在独立构建provider特定变通方案，目前尚未看到共享抽象层。

---

## 5. 差异化分析

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| **目标部署场景** | 桌面 + 移动 + 服务器 | 桌面优先 | 服务器/无头 | 自托管中心 |
| **主要语言** | TypeScript/Node | TypeScript | Rust | Python + TypeScript |
| **核心差异化** | 多渠道覆盖广度 + 插件SDK + Codex集成 | Cowork兼容安全模型 + 审批卡片UX | 内存安全 + 二进制大小管控 + ACP联邦 | Cron任务调度 + MCP OAuth + 开发者工具链 |
| **会话模型** | SQLite WAL、压缩、冷存储分层 | 内存+聊天列表持久化 | ACP会话注册表、守护进程RPC | SQLite记忆召回、Cron状态 |
| **安全姿态** | 工具守卫 + 插件沙箱 | 审批卡片 + 意图确认 + Cowork黑名单 | 子进程内存限制 + 工具守卫 + cargo-audit CI | 工具守卫 + Shell安全 + MCP OAuth作用域 |
| **独有能力** | A2A任务协议、Signal渠道、Android客户端、Codex工具、npm插件生态 | 真实资料浏览、敏感域名排除、插件SDK host API | Rust内存安全、64 MiB二进制门控、对等Agent中继链 | Cron任务调度器、ACP服务器模式、视频副本支持、时区感知截止时间 |
| **目标用户画像** | 追求全功能桌面+移动Agent体验的高级用户、开发者、自托管者 | 追求Cowork式体验同时希望插件可扩展的开发者 | 优先考虑安全性和资源效率的服务器运营商、自托管者 | 自托管Agent中心运营商、偏好Python可扩展性的开发者 |
| **Bug密度聚焦** | 网关阻塞、插件加载、内存增长、冷存储 | 桌面会话状态、模型选择持久化、审批UX | 安全漏洞修复、Telegram配置、ACP联邦 | Console渲染、Cron持久化、MCP OAuth |
| **社区治理** | 157位贡献者、规范发布节奏、结构化issue分类体系 | 团队精简、canary发布节奏、积极对齐Cowork | Rust聚焦贡献者活跃、多切片提案流程推进中（Goal V1） | 小团队高效率、定向修复PR、插件优先架构 |

**关键洞察：** 生态呈现清晰的**部署形态分裂**。OpenClaw和Hermes Agent以桌面端+移动端终端用户体验为优化目标，而ZeroClaw和QwenPaw以服务端、无头或自托管运营商场景为优化目标。IronClaw似乎是一个专业化集成层，而非完整Agent平台。

---

## 6. 社区动能与成熟度

### 活跃度梯队

| 梯队 | 项目 | 活跃度特征 |
|---|---|---|
| **第一梯队 — 高规模、高速度** | OpenClaw | 24小时内500条issue + 500个PR。贡献者群体庞大。24小时内发布2个版本。Bug数量多但大多有对应的修复PR。呈现快速迭代伴随可接受技术债务的特征。 |
| **第二梯队 — 活跃、稳定节奏** | Hermes Agent, ZeroClaw | 各24小时内50条issue + 50个PR。规律发布（Hermes：canary；ZeroClaw：pre-v0.9.1）。安全修复积极合并。维护姿态稳定，Bug归属清晰。 |
| **第三梯队 — 聚焦、定向** | QwenPaw | 24小时内11条issue + 35个PR。团队精简但效率极高——今日提交的大部分Bug已有对应修复PR。补丁发布节奏。稳定且可预期。 |
| **第四梯队 — 极简、单点** | IronClaw | 24小时内1条issue、0个PR。假期/低活动期或项目处于维护模式。关键OAuth Bug未解决。 |

### 快速迭代项目

| 项目 | 信号 | 证据 |
|---|---|---|
| **OpenClaw** | 迭代最快 | 24小时内合并/关闭158个PR；同日发布beta + stable版本；WebUI Talk功能（三段式PR）同步推进 |
| **QwenPaw** | 效率型迭代 | 11条issue中4个已合并PR；大部分Bug当天即提交对应修复PR；Console渲染Bug（LaTeX、波浪号、自动刷新）均在24小时内处理完毕 |
| **Hermes Agent** | 稳步迭代 | 合并6个PR含安全修复；关闭10个Bug；新诊断功能（doctor、维护面板）同步推进 |

### 趋于稳定项目

| 项目 | 信号 | 证据 |
|---|---|---|
| **ZeroClaw** | v0.9.1发布前的功能冻结 | 二进制大小门控距离上限0.7 MB；安全公告修复进行中；Bluesky渠道Bug刚刚修复；Goal V1提案各切片稳步推进——暗示向发布版本收敛 |

---

## 7. 趋势信号

以下信号从跨项目社区反馈中提取，对评估或基于此生态构建的AI Agent开发者具有参考价值：

### 信号1： "网关守护进程"模式正在成熟但仍脆弱
所有项目都使用持久化后台守护进程管理会话、工具调用和API路由。四个项目均有关于事件循环阻塞、内存增长和队列管理的Bug报告——表明守护进程架构是共同的脆弱来源。**对开发者的启示：** 将网关视为最高风险子系统；做好长期运行的部署不稳定性预期；规划重启和恢复策略。

### 信号2： 会话连续性在所有项目中均未解决
没有项目拥有能在模型弃用、服务器重启、压缩和冷存储过期中完全存活的会话模型。这是所有社区中用户感知最强的故障场景，也是需求最高的特性。**对开发者的启示：** 无论选择哪个平台，都需要自定义会话持久化逻辑。整个生态距离共享的、经过生产验证的解决方案还需12–18个月。

### 信号3： 多渠道是愿景而非可操作现实
所有项目都声称支持多渠道，但渠道特定Bug（Telegram配置失败、WhatsApp语音路由、Signal消息丢失、ACP会话不可见）表明跨渠道会话联邦在任何一个项目中都未达到可靠运行水平。**对开发者的启示：** 多渠道是一个有说服力的演示特性，但在任何平台上都不具备生产可用性。在稳定之前，坚持单渠道部署。

### 信号4： 工具安全正在被追溯加固
Shell命令注入（`find -delete`、`rm -rf`、`-c` 包装器）、压缩中的工具结果边界执行和审批欺骗都在被动打补丁。没有项目有正式威胁模型或公开发布的工具安全规范。**对开发者的启示：** 不要将内置工具守卫作为安全边界依赖而不做额外加固。默认将工具执行视为不可信。

### 信号5： Rust原生架构正在获得更多关注
ZeroClaw的Rust架构在以TypeScript/Python为主的生态中是一个异类。其 `cargo-audit` CI流水线、二进制大小门控和子进程内存限制能力反映了一种TypeScript项目难以匹配的生产服务端思维。**对开发者的启示：** 如果部署到资源受限或安全敏感的服务端环境，ZeroClaw的架构提供了结构层面的优势，而这些优势是TypeScript项目正在事后补救的。

### 信号6： 插件SDK是主要的扩展机制
OpenClaw的npm插件系统、Hermes Agent的插件SDK、QwenPaw的插件架构和ZeroClaw基于ACP的插件模型都在解决同一个问题：让第三方无需修改核心代码即可扩展Agent能力。**对开发者的启示：** 插件生态在各处都处于萌芽阶段。OpenClaw的最成熟；其他项目仍在定义SDK API。插件作者应做好接口breaking change的准备。

### 信号7： Anthropic API集成仍脆弱
在所有集成Anthropic API的项目（Claude、Kimi、NVIDIA）中，最常见的故障模式是provider特定的协议癖好：reasoning-off参数拒绝、OAuth marker要求、流式令牌处理和API版本漂移。**对开发者的启示：** 多provider抽象层并不可靠。准备好provider特定代码路径和主动维护负担。

### 信号8： 上下文窗口经济性正在驱动压缩投入
所有四个项目都在投资对话压缩、Token预算管理和上下文窗口优化——要么主动（ZeroClaw、OpenClaw），要么被动（QwenPaw、Hermes Agent）。这反映了随着Agent处理更长对话而产生的真实生产费用压力。**对开发者的启示：** 压缩不是内部优化——它直接影响成本和能力。Budget强制执行功能在各处都不成熟。

---

*报告数据来源于2026-12-26社区摘要。项目来源：OpenClaw（openclaw/openclaw）、Hermes Agent（NousResearch/hermes-agent）、IronClaw（nearai/ironclaw）、QwenPaw（agentscope-ai/QwenPaw）、ZeroClaw（zeroclaw-labs/zeroclaw）。所有issue/PR链接均指向各项目对应的GitHub仓库。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Keep URLs, links, code references, numbers, dates, etc. as-is
3. Preserve all Markdown structure exactly
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

---

# Hermes Agent 项目简报

**日期：** 2026年12月26日  
**项目：** NousResearch/hermes-agent  
**仓库：** https://github.com/NousResearch/hermes-agent

---

## 1. 今日概览

Hermes Agent 在过去24小时内展现了极高的开发活跃度，共有50个issue和50个PR更新。项目于昨日发布了 **canary.20261225T064627Z-v1.1.1**，今日合并/关闭了6个PR，涵盖网关、桌面客户端和文件工具等多个模块的稳定性修复。社区参与度依然旺盛，目前有40个活跃的open issue和44个open pull request。一个值得关注的安全相关PR（#176545）修复了伪造密钥标记隐藏命令的问题，同时多个P1/P2级别的bug——尤其是桌面会话状态和网关队列管理方面——正在被重点处理。

---

## 2. 版本发布

### canary.20261225T064627Z-v1.1.1
**发布日期：** 2026年12月25日  
**类型：** Canary 构建 (v1.1.1)

发布说明中未提供变更日志详情。Hermes Desktop 下载可用：

| 操作系统 | 架构 | 下载 |
|---|---|---|
| macOS | Apple Silicon (M系列) | DMG 可用 |

完整发布详情：https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1

---

## 3. 项目进展

### 今日合并/关闭的PR（6个）

| PR | 标题 | 组件 | 优先级 |
|---|---|---|---|
| #176615 | fix(gateway): drain期间FIFO读取时的取消不再导致队列挂起 | Gateway | P2 |
| #176612 | feat(doctor): 标记因未知准入而卡住的会话 | Gateway | P2 |
| #176609 | Web UI: 会话队列维护面板，用于清除卡住的（未知）准入项 | Web UI | P2 |
| #176545 | fix(approval): 防止伪造的密钥标记隐藏命令，并在密钥被掩盖时发出警告 | Terminal | P3 |
| #176350 | feat(connectors): Hermes监控已连接的应用并在发生事件时唤醒 | Connectors | P3 |
| #175228 | fix(prompt): 检查已安装的Hermes功能是否与本地版本匹配 | Prompt | P2 |

**关键进展：**
- **网关稳定性：** 改进了队列管理，防止取消操作导致消息挂起
- **诊断能力：** 新增"doctor"功能，可标记因未知准入而卡住的会话
- **Web UI 维护：** 会话页面新增管理员用

的会话队列维护面板
- **安全性：** 审批系统现在可以防止伪造密钥隐藏命令

### 活跃的PR（44个open）

主要工作中包括修复11张以上图片或BMP格式导致的图片发送失败问题、在实时订阅中暴露服务器端 `turn_started_at` 以改进会话追踪，以及处理导致定价功能静默崩溃的货币对象价格解析问题。

还有卡住重试被拒绝的工具调用的看板工作进程，以及 `/sessions all` 命令需要能够发现来自其他接口的会话。

社区热议话题中，#160581 是关于移动客户端的会话计时器在会话结束后仍在运行的问题——服务端已完成这些轮次，但客户端未进行重连协调；#145299 则涉及桌面客户端新建聊天时无法保留用户选择的推理努力设置。

此外还有自动标题生成在 NVIDIA API 上完全失败的问题，以及 Linux AppImage 在 `/home` 作为符号链接的系统上导致网关进入 203/EXEC 循环的问题。还有一个压缩相关的安全问题——工具结果中的内容被错误地提升为用户意图，这涉及潜在的安全边界违规。另外还有关于敏感应用屏蔽列表的功能请求。

计算机使用功能现已默认拒绝敏感应用（交易、加密钱包、密码管理器），这是在工具边界处确定的，在任何审批提示之前进行。还有一个实时档案浏览功能可以排除敏感域名（银行、电子邮件、SSO），使代理的快照中不包含这些内容。

稳定性方面，有一个关键级别的问题需要处理。

Linux AppImage 更新在 `/home` 作为符号链接的系统上导致 203/EXEC 重启循环。还有多个高优先级问题需要解决，包括移动/TUI 客户端的会话运行状态显示问题、新建聊天时的设置重置问题，以及 Web 应用接受超过 10 张图片后发送失败的问题。

此外还有网关中退役平台永久保持"已连接"状态的问题、压缩功能将工具结果内容提升为用户意图的安全隐患，以及 CLI/Gateway 中 `hermes update --no-gateway-restart` 仍然停止整个集群的问题。桌面端的"Working"过滤器也会错误显示最近5分钟前已结束的回复。

Windows 上的"Copy path"功能会重复添加反斜杠，Group Chat 的工作区选择器会改变私有 Bot Chat 的工作目录，而 Bot Chat 离开前台后预览浏览器标签页返回空值。Agent 的意图确认子字符串匹配会丢弃完整的网关回复，布局编辑器保存时会覆盖另一个名称不同的布局。还需要一个公共接口来支持多机器计算机使用工作流。

Discord 的实时轮次重定向会显示失败回复和网关元数据。中等优先级的问题包括 NVIDIA API 上的自动标题生成100%失败、桌面语音聊天的澄清卡片接受被否定的标签、桌面插件 SDK 无法聚焦待批准的卡片，以及 Linux 正常关机后报告不干净的退出。最近关闭的10个问题包括图片草稿恢复卡没有关闭按钮。

桌面端失败的提示会溢出聊天窗格，每个轮次都在429重试的回退模型上启动，文件预览会破坏非UTF-8文本，重新打开长压缩聊天会丢失最早的消息，保存文件编辑器会将CRLF改为LF，host.composer.submit会忽略busy_input_mode，第二次回车会再次中断运行中的轮次，点击文件标签后输入会丢失，Agent说明显示旧的SOUL.md。

特征需求中高价值的功能包括公开接口以支持第二台computer_use风格工具及其后端、桌面插件SDK允许host.openSession聚焦待批准的卡片，以及选择额外的Bot Screen而不替换配置文件的托管桌面。

Cowork启发的功能方面，社区正在积极移植Claude Cowork的功能，如敏感应用阻止列表和真实档案浏览排除敏感域名。基于issue密度和PR活动预测，桌面客户端稳定性将成为下一版本的重点。

多个P2级会话和聊天bug表明用户体验是主要摩擦点。网关诊断的新"doctor"功能和维护面板投资表明可观测性正在改善。多提供商支持方面，NVIDIA API失败和多机器计算机使用请求表明提供商多样化。安全加固方面，审批欺骗修复和压缩安全问题表明正在进行安全投资。

用户反馈中，桌面客户端的不稳定性是主要痛点，多个P2会话和聊天bug影响了核心用户体验。图片和文件处理的复杂性也是一个问题。平台多样性也带来了挑战。

Linux非标准配置和Windows环境存在平台特定故障。快速的问题解决、活跃维护和安全响应都是积极信号。

Cowork启发的功能表明社区关注竞争格局。网关改进表明架构投资正在进行。在长期未解决的重要问题中，intent-ack子字符串匹配问题约114天，P2优先级，`hermes update`命令在约86天前被阻止。

镜像更新无法重启网关的bug仍在开放中。桌面新聊天无法保留推理工作的问题已持续约61天。多机器计算机使用的公开接口问题约46天前出现。压缩将工具结果提升到用户请求的安全问题约29天前出现，需要立即审查。Web应用接受10张以上图片后被拒绝的问题已有修复PR。Linux AppImage更新导致的重启循环问题需要关注。

桌面稳定性问题如#160581和#145299直接影响核心用户体验，其中#160581已活跃31天。安全相关的压缩bug #161043涉及工具内容被错误提升为用户意图，需要立即处理。多个P2级issue如#101868和#131149已进入3-4个月的未解决状态，需要优先处理。

摘要基于GitHub数据生成，实时更新请访问：https://github.com/NousResearch/hermes-agent
</think>


# Hermes Agent 项目简报

**日期：** 2026年12月26日  
**项目：** NousResearch/hermes-agent  
**仓库：** https://github.com/NousResearch/hermes-agent

---

## 1. 今日概览

Hermes Agent 在过去 24 小时内展现了极高的开发活跃度，共有 50 个 issue 和 50 个 PR 更新。项目于昨日发布了 **canary.20261225T064627Z-v1.1.1**，今日合并/关闭了 6 个 PR，涵盖网关、桌面客户端和文件工具等多个模块的稳定性修复。社区参与度依然旺盛，目前有 40 个活跃的 open issue 和 44 个 open pull request。一个值得关注的安全相关 PR（#176545）修复了伪造密钥标记隐藏命令的问题，同时多个 P1/P2 级别的 bug——尤其是桌面会话状态和网关队列管理方面——正在被重点处理。

---

## 2. 版本发布

### canary.20261225T064627Z-v1.1.1
**发布日期：** 2026年12月25日  
**类型：** Canary 构建 (v1.1.1)

发布说明中未提供变更日志详情。Hermes Desktop 下载可用：

| 操作系统 | 架构 | 下载 |
|---|---|---|
| macOS | Apple Silicon (M系列) | DMG 可用 |

完整发布详情：https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1

---

## 3. 项目进展

### 今日合并/关闭的 PR（6个）

| PR | 标题 | 组件 | 优先级 |
|---|---|---|---|
| #176615 | fix(gateway): drain期间FIFO读取时的取消不再导致队列挂起 | Gateway | P2 |
| #176612 | feat(doctor): 标记因未知准入而卡住的会话 | Gateway | P2 |
| #176609 | Web UI: 会话队列维护面板，用于清除卡住的（未知）准入项 | Web UI | P2 |
| #176545 | fix(approval): 防止伪造的密钥标记隐藏命令，并在密钥被掩盖时发出警告 | Terminal | P3 |
| #176350 | feat(connectors): Hermes监控已连接的应用并在发生事件时唤醒 | Connectors | P3 |
| #175228 | fix(prompt): 检查已安装的Hermes功能是否与本地版本匹配 | Prompt | P2 |

**关键进展：**
- **网关稳定性：** 改进了队列管理，防止取消操作导致消息挂起
- **诊断能力：** 新增"doctor"功能，可标记因未知准入而卡住的会话
- **Web UI 维护：** 会话页面新增管理员用的会话队列维护面板
- **安全性：** 审批系统现在可以防止伪造密钥隐藏命令

### 活跃的 PR（44个 open）

主要工作中包括：
- **#176616** — 修复 11 张以上图片或 BMP 格式导致图片发送失败的问题 (P2)
- **#176617** — 在实时订阅中暴露 `turn_started_at`，便于更好地追踪会话 (P3)
- **#166582** — 修复货币对象价格解析静默崩溃定价功能的问题 (P2)
- **#170282** — 停止 Kanban worker 因被拒绝的工具调用而卡住重试 (P2)
- **#158618** — 修复 `/sessions all` 以发现来自其他接口的会话 (P2)

---

## 4. 社区热议话题

### 评论最多的 Issue（按评论数排序）

**#160581 — 移动/TUI 客户端的已完成会话持续显示"运行中"，计时器不停**  
*10 条评论 | P2 | Open*  
[Issue 链接](https://github.com/NousResearch/hermes-agent/issues/160581)

在 Hermes 移动/TUI 客户端上，已经结束数小时的会话仍然显示闪烁的"运行中"指示和永不停止的蓝色计时器。用户报告已完成会话的计时器显示 `9:08:52`。服务端已经完成这些轮次，但客户端没有进行重连协调。

**#145299 — 桌面客户端新建聊天不会保留我选择的推理投入**  
*7 条评论 | P2 | Open*  
[Issue 链接](https://github.com/NousResearch/hermes-agent/issues/145299)

用户创建新聊天、选择模型、账户和推理投入、运行聊天，然后开始另一个新聊天——新聊天会重置为默认设置。推理投入"经常出错"，有时模型和账户也会重置为设置默认值。

**#176318 — 自动标题在 NVIDIA integrate API 上 100% 失败**  
*6 条评论 | P3 | Open*  
[Issue 链接](https://github.com/NousResearch/hermes-agent/issues/176318)

当 provider 为 NVIDIA 时，`auxiliary.title_generation` 函数每次调用都会失败。标题调用禁用了推理（`reasoning_config={"enabled": false}`），但 NVIDIA profile 没有支持推理的处理逻辑，导致 422 "内容安全筛选"或 400 "不支持"错误，且没有重试降级。

**#176104 — Linux AppImage 更新导致网关进入 203/EXEC 循环**  
*4 条评论 | P1 | Open*  
[Issue 链接](https://github.com/NousResearch/hermes-agent/issues/176104)

在 `/home` 为符号链接的 Linux 系统（Bazzite/Silverblue）上，每次桌面 AppImage 更新都会使 `hermes-gateway.service` 进入无限 203/EXEC 重启循环。#168565 中的降级匹配逻辑在这些配置上永远不会成功。

**#161043 — 压缩将工具结果中引用的 steer 标记提升为最新用户请求**  
*4 条评论 | P2 | 安全 | Open*  
[Issue 链接](https://github.com/NousResearch/hermes-agent/issues/161043)

当压缩后压缩后的转录中没有真实的用户行时，`_ensure_compressed_has_user_turn` 错误地将包含 steer 标记的 `role=tool` 行提升为最新用户请求。这会造成潜在的安全边界违反，工具输出可能影响用户意图检测。

### 评论最多的 PR（按评论互动排序）

**#106438 — 计算机使用的敏感应用黑名单**  
[PR 链接](https://github.com/NousResearch/hermes-agent/pull/106438)

计算机使用现在默认拒绝敏感应用（交易、加密钱包、密码管理器）——确定性、在工具边界处、在任何审批提示之前。这与 Claude Cowork 的内置黑名单功能保持一致。

**#97561 — 真实档案浏览可以排除敏感域名**  
[PR 链接](https://github.com/NousResearch/hermes-agent/pull/97561)

真实档案浏览现在可以排除敏感域名（银行、电子邮件、SSO），使代理的快照中不包含这些内容，与 Cowork 默认保护这些登录不进入代理视野的策略相匹配。

---

## 5. Bug 与稳定性

### 关键级别 (P1) — 1 个 issue

| Issue | 组件 | 描述 | 修复 PR？ |
|---|---|---|---|
| [#176104](https://github.com/NousResearch/hermes-agent/issues/176104) | Desktop | Linux AppImage 更新在 /home 为符号链接时（Bazzite/Silverblue）导致 203/EXEC 重启循环 | 无 |

### 高优先级 (P2) — 18 个 open issue

| Issue | 组件 | 描述 | 修复 PR？ |
|---|---|---|---|
| [#160581](https://github.com/NousResearch/hermes-agent/issues/160581) | Mobile/TUI | 会话结束后显示"运行中"，计时器不停 | 无 |
| [#145299](https://github.com/NousResearch/hermes-agent/issues/145299) | Desktop | 新建聊天重置推理投入和模型选择 | 无 |
| [#161387](https://github.com/NousResearch/hermes-agent/issues/161387) | Webapp | 接受 10+ 张图片后发送时拒绝 | [#176616](https://github.com/NousResearch/hermes-agent/pull/176616) ✓ |
| [#142482](https://github.com/NousResearch/hermes-agent/issues/142482) | Gateway | gateway_state.json 中退役的平台永久保持"已连接" | 无 |
| [#161043](https://github.com/NousResearch/hermes-agent/issues/161043) | Agent | 压缩安全：工具结果内容被提升为用户意图 | 无 |
| [#131149](https://github.com/NousResearch/hermes-agent/issues/131149) | CLI/Gateway | `hermes update --no-gateway-restart` 仍然停止整个集群 | 无 |
| [#175950](https://github.com/NousResearch/hermes-agent/issues/175950) | Desktop | "Working"过滤器显示 5 分钟前已结束的回复 | 无 |
| [#175973](https://github.com/NousResearch/hermes-agent/issues/175973) | Desktop/Windows | "Copy path"双写反斜杠 | 无 |
| [#175841](https://github.com/NousResearch/hermes-agent/issues/175841) | Desktop | Group Chat 工作区选择器改变私有 Bot Chat 的工作目录 | 无 |
| [#175770](https://github.com/NousResearch/hermes-agent/issues/175770) | Desktop | Bot Chat 离开前台后预览浏览器标签页返回空 | 无 |
| [#101868](https://github.com/NousResearch/hermes-agent/issues/101868) | Agent | intent-ack 子字符串匹配丢弃完整网关回复 | 无 |
| [#175969](https://github.com/NousResearch/hermes-agent/issues/175969) | Desktop | 布局编辑器保存覆盖另一个名称不同的布局 | 无 |
| [#153269](https://github.com/NousResearch/hermes-agent/issues/153269) | Tools/Plugins | 请求：多机器计算机使用的公开接口 | 无 |
| [#165706](https://github.com/NousResearch/hermes-agent/issues/165706) | Discord | 实时轮次重定向显示失败回复和网关元数据 | 无 |

### 中优先级 (P3) — 4 个 open issue

| Issue | 组件 | 描述 | 修复 PR？ |
|---|---|---|---|
| [#176318](https://github.com/NousResearch/hermes-agent/issues/176318) | Agent | 自动标题在 NVIDIA integrate API 上 100% 失败 | 无 |
| [#176125](https://github.com/NousResearch/hermes-agent/issues/176125) | Desktop | 语音聊天澄清卡片接受被否定的标签 | 无 |
| [#176090](https://github.com/NousResearch/hermes-agent/issues/176090) | Desktop | 请求：桌面插件 SDK 聚焦待批准的卡片 | 无 |
| [#176444](https://github.com/NousResearch/hermes-agent/issues/176444) | Desktop | 正常 Linux 关机后报告不干净的退出 | 无 |

### 近期关闭的 Bug（今日关闭 10 个 issue）

- **#140835** — 图片草稿恢复卡片没有关闭按钮 ✓
- **#176477** — 桌面失败提示溢出聊天窗格 ✓
- **#174389** — 每个轮次都在 429 重试的回退模型上启动 ✓
- **#174736** — 文件预览破坏非 UTF-8 文本 ✓
- **#175033** — 重新打开长压缩聊天丢失最早的消息 ✓
- **#175944** — 保存文件编辑器将 CRLF 改为 LF ✓
- **#176216** — host.composer.submit 忽略 busy_input_mode ✓
- **#175890** — 第二次 Enter 再次中断运行中的轮次 ✓
- **#175888** — 点击文件 chip 后输入丢失 ✓
- **#175938** — Agent Instructions 显示旧的 SOUL.md ✓

---

## 6. 功能请求与路线图信号

### 高价值功能请求

**#153269 — 公开接口以支持第二个 computer_use 风格工具及其后端**  
*P2 | Open*  
[Issue 链接](https://github.com/NousResearch/hermes-agent/issues/153269)

插件无法在不导入私有内部模块的情况下提供第二个由自己后端支持的 `computer_use` 风格工具。`ctx.register_computer_use_provider` 是单选的。这限制了多机器工作流。

**#176090 — 桌面插件 SDK：让 host.openSession 聚焦待批准的卡片**  
*P3 | Open*  
[Issue 链接](https://github.com/NousResearch/hermes-agent/issues/176090)

桌面插件通过 `host.openSession(storedSessionId)` 可以打开关联聊天的会话，但无法自动聚焦待批准的卡片本身。用户希望批准卡片能够自动获得焦点。

**#173814 — 在不替换 profile 托管桌面的情况下选择额外的 Bot Screen**  
*P3 | Open*  
[Issue 链接](https://github.com/NousResearch/hermes-agent/issues/173814)

用户希望保留托管桌面，同时在同一个 profile 中打开第二个显示（例如，在单独托管的浏览器中完成登录）。

### Cowork 启发的功能（活跃开发中）

社区正在积极移植 Claude Cowork 的功能：

- **#106438** — 计算机使用的敏感应用黑名单（交易、加密、密码管理器）
- **#97561** — 真实档案浏览排除银行/邮件/SSO 域名

### 预测的下个版本重点

基于 issue 密度和 PR 活动：
1. **桌面稳定性** — 多个 P2 会话/聊天 bug 表明重点在桌面客户端可靠性
2. **网关诊断** — 新的"doctor"和维护面板 PR 表明可观测性投资
3. **多提供商支持** — NVIDIA API 失败和多机器计算机使用请求表明提供商多样化
4. **安全加固** — 审批欺骗修复和压缩安全问题表明持续的安全投资

---

## 7. 用户反馈总结

### 持续的痛点

**桌面客户端不稳定**
用户报告会话状态管理持续出现问题——新建聊天丢失设置、"Working"过滤器准确性、桌面崩溃报告。桌面相关 bug 在活跃 issue 中占比约 60%，表明这是主要的摩擦点。

**图片/文件处理复杂性**
围绕图片限制、文件编码和路径处理的多个 bug 表明用户在使用各种文件类型时遇到了问题：
- Webapp 接受 10+ 图片但网关拒绝它们（[#161387](https://github.com/NousResearch/hermes-agent/issues/161387)）
- 文件预览破坏非 UTF-8 文本（[#174736](https://github.com/NousResearch/hermes-agent/issues/174736)）
- Windows "Copy path" 生成格式错误的路径（[#175973](https://github.com/NousResearch/hermes-agent/issues/175973)）

**平台多样性挑战**
具有非标准配置的 Linux 系统（符号链接的 `/home`）和 Windows 环境展现出 macOS 上未见的平台特定失败。

### 积极信号

1. **快速 bug 解决** — 今日关闭 10 个 issue，表明积极维护
2. **安全响应** — 安全相关 issue（#161043、#176545）正在得到关注
3. **功能对齐** — Cowork 启发的功能（#106438、#97561）表明社区关注竞争格局
4. **网关改进** — 队列管理和诊断投资表明架构投资

---

## 8. 积压关注

### 长期未解决的重要 Issue

| Issue | 时长 | 优先级 | 描述 | 状态 |
|---|---|---|---|---|
| [#101868](https://github.com/NousResearch/hermes-agent/issues/101868) | 约114天 | P2 | intent-ack 子字符串匹配丢弃完整网关回复 | Open |
| [#131149](https://github.com/NousResearch/hermes-agent/issues/131149) | 约86天 | P2 | `hermes update --no-gateway-restart` 仍然停止集群 | Open |
| [#140835](https://github.com/NousResearch/hermes-agent/issues/140835) | 约70天 | P2 | 图片草稿恢复卡片没有关闭按钮 | **已关闭** ✓ |
| [#142482](https://github.com/NousResearch/hermes-agent/issues/142482) | 约67天 | P2 | gateway_state.json 保留退役平台为"已连接" | Open |
| [#145299](https://github.com/NousResearch/hermes-agent/issues/145299) | 约61天 | P2 | 桌面新建聊天不保留推理投入 | Open |
| [#153269](https://github.com/NousResearch/hermes-agent/issues/153269) | 约46天 | P2 | 多机器计算机使用的公开接口 | Open |
| [#161043](https://github.com/NousResearch/hermes-agent/issues/161043) | 约29天 | P2 | 压缩将工具结果提升为用户请求（安全） | Open |
| [#161387](https://github.com/NousResearch/hermes-agent/issues/161387) | 约28天 | P2 | Webapp 接受 10+ 图片后发送时被拒绝 | **有修复 PR** ✓ |

### 需要维护者关注的 PR

| PR | 时长 | 优先级 | 描述 | 阻塞问题 |
|---|---|---|---|---|
| [#106438](https://github.com/NousResearch/hermes-agent/pull/106438) | 约109天 | P3 | 计算机使用的敏感应用黑名单 | 未注明 |
| [#97561](https://github.com/NousResearch/hermes-agent/pull/97561) | 约120天 | P3 | 真实档案浏览排除敏感域名 | 未注明 |
| [#158618](https://github.com/NousResearch/hermes-agent/pull/158618) | 约36天 | P2 | /sessions all 发现其他接口的会话 | 未注明 |
| [#166582](https://github.com/NousResearch/hermes-agent/pull/166582) | 约18天 | P2 | 价格货币对象汇率导致定价崩溃 | 未注明 |

### 建议的优先行动

1. **安全：#161043** — 压缩 bug 将工具内容提升为用户意图；需要立即审查
2. **桌面稳定性：#160581、#145299** — 高评论 bug 影响核心 UX；#160581 已活跃31天
3. **平台：#176104** — P1 Linux 回归；影响 Bazzite/Silverblue 用户
4. **长期：#101868、#131149** — 两个 P2 issue 已接近 3-4 个月未解决

---

*简报基于 GitHub 数据生成。实时更新请访问：https://github.com/NousResearch/hermes-agent*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>I need to translate this entire English technical report into Simplified Chinese while following the rules:
- Output ONLY the translation, no preamble or explanation
- Preserve the Markdown structure exactly
- Keep URLs, numbers, dates, project names, issue numbers etc. verbatim
- Use natural technical Chinese register

Let me translate section by section:

Title: "IronClaw Project Digest — 2026-12-26"
→ "IronClaw 项目日报 — 2026-12-26"

Let me go through the content carefully and translate it naturally into Chinese technical language.

Key terms to translate consistently:
- "Overview" → "今日概览"
- "Releases" → "版本发布"
- "Project Progress" → "项目进展"
- "Community Hot Topics" → "社区热点"
- "Bugs & Stability" → "缺陷与稳定性"
- "Feature Requests & Roadmap Signals" → "功能需求与路线图信号"
- "User Feedback Summary" → "用户反馈摘要"
- "Backlog Watch" → "待办事项关注"
- "Summary Table" → "汇总表"
- "Issues" → "Issue"
- "PRs" → "PR"
- "open" → "开放" / "Open"
- "closed" → "已关闭"
- "merged" → "合并"
- "critical" → "严重"
- "severity" → "严重程度"
- "status" → "状态"
- "priority" → "优先级"

Let me translate the full document:
</think>


# IronClaw 项目日报 — 2026-12-26

## 1. 今日概览

IronClaw 在 2026-12-26 这一天**活跃度极低**，过去 24 小时内仅有 1 条 Issue 记录更新。没有 PR 被合并或关闭，也没有新版本发布。Issue 队列整体处于静止状态，仅有 1 条活跃的技术缺陷报告，涉及 Anthropic OAuth 令牌认证失败问题。总体来看，项目运行稳定，但节假期间外部贡献活动有限。

---

## 2. 版本发布

**今日无新版本发布。**

项目本日未发布任何版本更新。用户请继续使用最新可用版本（今日数据快照中未指定具体版本号）。

---

## 3. 项目进展

| 指标 | 数量 |
|--------|-------|
| PR 合并/关闭（24h） | 0 |
| Issue 关闭（24h） | 0 |
| 新开启的活跃 Issue | 1 |

**过去 24 小时内未记录任何代码变更或合并贡献。** 项目目前处于维护期，今日无功能推进或缺陷修复合并。

---

## 4. 社区热点

### 最活跃的 Issue

| #8183 | **[OPEN]** `anthropic_oauth`：所有订阅请求均返回 429 — Anthropic 将 OAuth 令牌置于 Agent SDK Marker 系统拦截背后 |
|--------|-------|
| **提交者** | digit1024 |
| **创建/更新时间** | 2026-12-25 |
| **反应** | 👍 0 |
| **评论** | 0 |
| **URL** | [nearai/ironclaw#8183](https://github.com/nearai/ironclaw/issues/8183) |

**分析：** 这是目前唯一活跃的 Issue，表明 IronClaw 与 Anthropic 的 OAuth 认证系统之间存在**严重的集成故障**。自 2026 年 12 月 23 日左右起，Claude Pro/Max OAuth 令牌在 Messages API 请求中被拒绝，返回 HTTP 429（速率限制）错误，除非请求的第一个 `system` 块中包含特定的 Agent SDK Marker。这一变化代表了第三方 API 行为的重大变更，直接影响了 IronClaw 的 Anthropic 集成能力。

**潜在需求：** 用户需要无缝的 Anthropic API 认证能力。当前需要一种解决方案（在 system 块前添加 Marker）在代码库中实现，以恢复基于 OAuth 的连接功能。

---

## 5. 缺陷与稳定性

### 已报告缺陷（按严重程度排序）

| 严重程度 | Issue | 状态 | 修复 PR？ |
|----------|-------|--------|---------|
| **高** | #8183 — OAuth 令牌在所有订阅请求中返回 429 错误 | Open | 无 |

**高严重程度：** Anthropic OAuth 认证缺陷（#8183）导致所有依赖 Claude Pro/Max OAuth 令牌的用户无法成功发起 API 调用。对于受影响用户而言，这是完全的**功能性阻断**。

---

## 6. 功能需求与路线图信号

过去 24 小时内未提交或更新任何明确的功能请求。

**隐含路线图信号：** OAuth Marker 要求表明 IronClaw 可能需要更新其 Anthropic SDK 集成，以适应 Anthropic 不断演进的 Agent SDK Marker 系统。后续版本应将认证层更新列为优先事项。

---

## 7. 用户反馈摘要

基于 Issue #8183，用户痛点包括：

| 痛点 | 影响 |
|------------|--------|
| OAuth 令牌被拒绝并返回虚假 429 错误 | 用户无法使用 Pro/Max OAuth 令牌向 Anthropic API 发起认证请求 |
| 第三方 API 行为变更无预警 | 现有集成在 2026 年 12 月 23 日前后静默中断 |
| 认证失败阻断所有 Claude 交互 | 受影响连接方式完全丧失功能 |

**满意度等级：** 不满意 — 用户正经历**严重的服务中断**，当前代码库中未提供明显的临时解决方案。

---

## 8. 待办事项关注

| Issue/PR | 存在时间 | 状态 | 优先级 |
|----------|-----|----------|---------|
| #8183 — OAuth 429 缺陷 | 1 天 | Open | **高** |

**需要维护者关注：**

- **Issue #8183** 虽刚开启（12 月 25 日），但描述了一个**严重的认证回退问题**。维护者应优先处理：
  1. 确认 Anthropic 文档中关于 Agent SDK Marker 的要求
  2. 在 `anthropic_oauth` 中实现 Marker 块前缀逻辑
  3. 为受影响用户提供补丁版本或热修复分支

---

## 汇总表

| 类别 | 数量 | 备注 |
|----------|-------|-------|
| 新版本发布 | 0 | — |
| 活跃 Issue | 1 | OAuth 认证缺陷 |
| PR 合并 | 0 | — |
| 严重缺陷 | 1 | #8183 |
| 功能需求 | 0 | — |

---

*本日报数据来源：[nearai/ironclaw](https://github.com/nearai/ironclaw) GitHub 数据 — 2026-12-26*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation, no preamble, no explanation
- Preserve the Markdown structure exactly
- Keep URLs, project names, issue numbers, version tags, file paths as-is
- Use natural technical Chinese

Let me translate this carefully while maintaining the structure and making it read naturally in Chinese.
</think>


# QwenPaw 项目日报 — 2026-12-26

## 1. 今日概览

QwenPaw 今日保持高度活跃，过去 24 小时内共有 35 个 PR 和 11 个 Issue 有所更新。项目发布了 post-release 补丁（v2.3.1.post1），包含时区修复和视频副本功能。今日焦点集中在 Console 稳定性问题——三个渲染 bug（美元金额被解析为 LaTeX、单个波浪线被当作删除线、自动刷新）均已有对应修复正在推进。ACP 服务器会话持久化和 CronJobState 状态管理缺口为新报告的问题，贡献者已提交了针对性的 PR。整体健康度指标为正向；大多数报告的问题都有对应 PR 在 review 中，说明社区维护响应及时。

## 2. 版本发布

**v2.3.1.post1**（最新版）

- **feat(creator):** 发布 2.1.0，包含视频副本和网关媒体功能（[#9192](https://github.com/agentscope-ai/QwenPaw/pull/9192)）
- **fix(crons):** 跨时区比较重复任务的截止时间（[#9245](https://github.com/agentscope-ai/QwenPaw/pull/9245)）—— 解决了 agent 或服务器跨越多个时区时的调度漂移问题

无破坏性变更，无需迁移说明。这是补丁回退版本。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 贡献者 | 摘要 |
|----|--------|---------|
| [#9487](https://github.com/agentscope-ai/QwenPaw/pull/9487) | rezian33 | **fix(console):** 停止将货币金额解析为 LaTeX——例如 `$5 a month` 不再被吞噬 |
| [#9488](https://github.com/agentscope-ai/QwenPaw/pull/9488) | pulkitchowdry | **fix(console):** 在聊天回复中以纯文本显示美元金额 |
| [#6429](https://github.com/agentscope-ai/QwenPaw/pull/6429) | manjieqi | 从 Chat 快捷面板中移除 `/new` 命令提示（UI 清理） |
| [#5843](https://github.com/agentscope-ai/QwenPaw/pull/5843) | manjieqi | **fix(tool_guard):** 将 `find -delete` 识别为危险 shell 命令 |
| [#6236](https://github.com/agentscope-ai/QwenPaw/pull/6236) | manjieqi | **fix(cli):** `cron update` 保留未修改的 runtime 和 request 字段 |
| [#8597](https://github.com/agentscope-ai/QwenPaw/pull/8597) | manjieqi | **fix(console):** 将 `view_audio` 添加到工具目录翻译 |

### 推进中的开放 PR

| PR | 规模 | 贡献者 | 摘要 |
|----|------|--------|---------|
| [#9495](https://github.com/agentscope-ai/QwenPaw/pull/9495) | S | tsumon | **fix(console):** 阻止单个 `~` 渲染为删除线——修复 `600~1500 t/s` 等数值范围被错误加删除线的现象 |
| [#9490](https://github.com/agentscope-ai/QwenPaw/pull/9490) | XL | zhijianma | **fix(console):** 在响应头到达之前立即清除输入框，解决发送后延迟消失的问题 |
| [#9491](https://github.com/agentscope-ai/QwenPaw/pull/9491) | M | krishna-bairagi | **fix(acp):** 将 ACP 服务器会话注册到 `chats.json`，使其在 Web Console 中可见 |
| [#9492](https://github.com/agentscope-ai/QwenPaw/pull/9492) | S | zhengqiuyang | **fix(security):** 展开 shell `-c` 包装器；在安全检查中处理带引号/多行的 `rm` 目标 |
| [#9493](https://github.com/agentscope-ai/QwenPaw/pull/9493) | S | zhengqiuyang | **fix(agents):** 检查 `ToolCallBlock.input` 中的 `exempt_file_extensions` 裁剪逻辑 |
| [#9482](https://github.com/agentscope-ai/QwenPaw/pull/9482) | L | wangfei010313 | **fix(platform):** 通过 build 号 ≥ 22000 检测 Windows 11（kernel 版本仍为 `10.0`） |
| [#9430](https://github.com/agentscope-ai/QwenPaw/pull/9430) | M | Jack4A | **fix(cli):** 在 uv 虚拟环境中使用 ensurepip 引导缺失的 pip |
| [#9429](https://github.com/agentscope-ai/QwenPaw/pull/9429) | S | Jack4A | **feat(console):** 支持按名称或最后更新时间排序技能池 |
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) | XXXL | Leirinlin | **feat(runtime):** 统一 Console、频道和后台任务的会话消息、导向和执行控制 |
| [#9444](https://github.com/agentscope-ai/QwenPaw/pull/9444) | XXXL | zhijianma | **feat(web-search):** 搜索提供商的插件化架构，支持第三方后端 |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | XXXL | jinglinpeng | **feat(harness):** 在对话中途切换 QwenPaw 和 Codex，适用于评审工作流 |
| [#9474](https://github.com/agentscope-ai/QwenPaw/pull/9474) | XL | BeiMu-new | **feat(plugins):** 添加 shape、depth 和 focus 主题令牌（承接 #8787） |

---

## 4. 社区热点话题

### 讨论最活跃的 Issue

**[#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)** — 5 条评论  
**会话级模型覆盖失效导致对话卡死**  
当保存的模型选择变为无效（提供商被禁用或模型被删除）时，对话陷入僵局——用户必须手动在 Console 中重新选择模型。这是 `meta.runtime_context.model` 的数据迁移缺口。

**[#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494)** — 4 条评论  
**CronJobState 重启后无法恢复**  
`last_run_at`/`last_status`/`last_error` 仅存在于内存中。重启后所有任务都显示"从未运行"。社区贡献者已提交 PR 建议从持久化的执行历史中回填状态。

**[#9484](https://github.com/agentscope-ai/QwenPaw/issues/9484)** — 4 条评论  
**Console 将两个 `$` 之间的文本渲染为 KaTeX 公式**  
已在 [#9487](https://github.com/agentscope-ai/QwenPaw/pull/9487) 和 [#9488](https://github.com/agentscope-ai/QwenPaw/pull/9488) 中修复。根本原因：`@ant-design/x-markdown` 2.9.0 的行内数学分词器贪婪匹配所有 `$...$` 模式。

**[#9481](https://github.com/agentscope-ai/QwenPaw/issues/9481)** — 3 条评论  
**Console Web UI 在流式响应过程中随机自动刷新**  
时间不规律；在发送消息后或助手回复流式输出时出现。暂无关联 PR。

### 需求信号

一周内出现三个 Console 渲染 bug（LaTeX、波浪线删除线、自动刷新），表明 markdown 渲染管道需要系统性审查。ACP 会话注册缺口（#9485 → #9491）反映了 ACP-as-server 模式采用的增长。决策模型压缩（#9496）报告压缩率为零——这是 ReMe 提示词工程问题，而非代码 bug。

---

## 5. Bug 与稳定性

| 严重程度 | 问题 | 状态 | 修复 PR |
|----------|-------|--------|--------|
| **高** | [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) — 模型覆盖失效导致对话卡死 | 开放 | 暂无 |
| **高** | [#9485](https://github.com/agentscope-ai/QwenPaw/issues/9485) — ACP 会话未写入 `chats.json` | 开放 | [#9491](https://github.com/agentscope-ai/QwenPaw/pull/9491) 已提交 |
| **中** | [#9481](https://github.com/agentscope-ai/QwenPaw/issues/9481) — Console 流式响应时随机自动刷新 | 开放 | 暂无 |
| **中** | [#9489](https://github.com/agentscope-ai/QwenPaw/issues/9489) — 输入框延迟 0.5–1s 才消失 | 开放 | [#9490](https://github.com/agentscope-ai/QwenPaw/pull/9490) 已提交 |
| **中** | [#9465](https://github.com/agentscope-ai/QwenPaw/issues/9465) — 范围值中的单个 `~` 被当作删除线 | 开放 | [#9495](https://github.com/agentscope-ai/QwenPaw/pull/9495) 已提交 |
| **中** | [#9484](https://github.com/agentscope-ai/QwenPaw/issues/9484) — 美元金额被渲染为 LaTeX | **已关闭** | [#9487](https://github.com/agentscope-ai/QwenPaw/pull/9487)、[#9488](https://github.com/agentscope-ai/QwenPaw/pull/9488) 已合并 |
| **中** | [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) — CronJobState 重启后未持久化 | 开放 | 暂无 |
| **低** | [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) — Windows 11 版本检测失效（Python 3.11） | 开放 | [#9482](https://github.com/agentscope-ai/QwenPaw/pull/9482) 已提交 |
| **安全** | [#5842](https://github.com/agentscope-ai/QwenPaw/issues/5842) — `find -delete` 绕过 tool guard | 已关闭 | [#5843](https://github.com/agentscope-ai/QwenPaw/pull/5843) 已合并 |
| **安全** | Shell `-c` 包装器绕过 `rm` 安全检查 | 开放 | [#9492](https://github.com/agentscope-ai/QwenPaw/pull/9492) 已提交 |

---

## 6. 功能需求与路线图信号

| 需求 | Issue/PR | 信号强度 | 说明 |
|---------|----------|-----------------|-------|
| **QwenPaw / Codex 切换** | [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | 高 — XXXL PR，活跃中 | 多模型对话控制台；评审人员可在对话中途切换模型 |
| **统一会话消息** | [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) | 高 — XXXL PR，活跃中 | 跨 Console、频道和后台任务统一执行控制 |
| **插件化网页搜索** | [#9444](https://github.com/agentscope-ai/QwenPaw/pull/9444) | 中 — XXXL PR | 通过 SDK 接入第三方搜索后端；兼容现有接口 |
| **决策模型压缩** | [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496) | 中 | ReMe 提示词问题；可能需要调整提示词而非修改代码 |
| **技能池排序** | [#9429](https://github.com/agentscope-ai/QwenPaw/pull/9429) | 低 — PR 已就绪 | UX 优化；支持按名称或最后更新时间排序 |
| **主题令牌（shape/depth/focus）** | [#9474](https://github.com/agentscope-ai/QwenPaw/pull/9474) | 低 — 审核中 | 承接 #8787 的颜色角色扩展；扩展组件主题化能力 |

**预测：** v2.3.2（或 2.4.0）预计将纳入会话统一（#9286）和多模型控制台（#9165）作为旗舰功能，Console 渲染修复将作为补丁发布。

---

## 7. 用户反馈摘要

### 痛点

- **模型选择脆弱性：** 在固定会话级模型后禁用提供商或删除模型，用户会面临对话卡死的问题（[#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)）。启动时没有自动回退或验证机制。
- **ACP 服务器不透明：** 通过 `qwenpaw acp` 创建的会话不会出现在 Web Console 聊天列表中（[#9485](https://github.com/agentscope-ai/QwenPaw/issues/9485)），导致无法通过 UI 审查对话记录。
- **Console UX 问题频发：** 一周内出现三个渲染问题——LaTeX 吞噬美元金额、性能范围中的波浪线消失、流式响应时页面随机刷新——说明 markdown 渲染管道需要加固。
- **频道内模型切换失效：** 消息频道（飞书、钉钉等）中的 `/model` 命令无法覆盖固定的会话级模型（[#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725)）；若固定模型不可用，用户无计可施。

### 正面信号

- 新贡献者（tsumon、krishna-bairagi、jiangtao69039、Jack4A）正在提交精准、边界清晰的安全和 UX 修复——这是健康的社区生态。
- `cron update` 字段保留修复（[#6236](https://github.com/agentscope-ai/QwenPaw/pull/6236)）解决了 CLI 行为中长期存在的不一致问题。
- Tool guard 对 `find -delete` 的检测（[#5843](https://github.com/agentscope-ai/QwenPaw/pull/5843)）封堵了一个安全缺口。

---

## 8. 待处理事项关注列表

需要维护者关注的事项：

| 事项 | 存在时间 | 优先级 | 重要性说明 |
|------|-----|----------|----------------|
| [#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725) — 频道内 `/model` 无法覆盖固定会话模型 | **43 天**（2026-11-13） | 高 | 影响消息集成生产用户；暂无变通方案 |
| [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) — Windows 11 版本检测失效 | **17 天**（2026-12-09） | 中 | 影响桌面构建；PR [#9482](https://github.com/agentscope-ai/QwenPaw/pull/9482) 已提交但尚未合并 |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) — QwenPaw/Codex 切换 | **17 天**（2026-12-09） | 高 | XXXL PR；阻塞用户对多模型工作流的期待 |
| [#8828](https://github.com/agentscope-ai/QwenPaw/pull/8828) — 持久化轮换的 MCP OAuth 刷新令牌 | **36 天**（2026-11-20） | 中 | 安全/采用率；首次贡献者 PR |
| [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496) — 决策压缩从未丢弃 | **1 天**（2026-12-25） | 中 | 决策模型功能缺口；可能是提示词层面而非代码层面问题 |

---

*日报生成日期：2026-12-26。数据来源：过去 24 小时内 GitHub API 活动。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me go through it carefully, translating all the content while preserving the structure, formatting, and technical accuracy. I need to use natural technical Chinese register.

Let me translate section by section:

1. Title and header
2. Today's Overview section
3. Releases section
4. Project Progress section
5. Community Hot Topics section
6. Bugs & Stability section
7. Feature Requests & Roadmap Signals section
8. User Feedback Summary section
9. Backlog Watch section
10. Footer

Key things to remember:
- Keep all markdown structure
- Keep URLs, code references, issue numbers
- Use natural Chinese technical register
- Don't be overly literal
- Preserve tables exactly

Let me start translating:
</think>


# ZeroClaw 项目日报 — 2026-12-26

---

## 1. 今日概览

ZeroClaw 仍处于高活跃度开发周期，过去 24 小时内共 **更新了 39 个 issue 和 50 个 PR**，表明多个子系统均保持广泛而持续的开发贡献。今日无新版本发布，唯一合并的 PR 是 Bluesky 频道的 thread-root 修复（#13713），另有 49 个 PR 处于开放状态，覆盖各领域。值得注意的是，**两个安全公告扫描失败**（RUSTSEC CVE，#13586 和 #13509）尚未解决，提示存在活跃的安全债务问题。项目正积极推进 v0.9.x 发布窗口——#11580 显示 Linux 二进制文件比 64 MiB 发布门槛低约 0.7 MB，且至少有 1 个标有 `release:v0.9.1` 标签的 issue（#11580）处于进行中状态。总体而言，项目健康状况反映出一个在多渠道、多 provider 扩展下持续成熟中的代码库，同时在安全加固和运维体验方面保持投入。

---

## 2. 版本发布

**今日无新版本**发布。项目在 `master` 分支上继续推进 v0.9.1，至少有 1 个 issue（#11580 — Linux 二进制大小门槛）与该版本相关联。目前无破坏性变更公告或迁移说明待发布。

---

## 3. 项目进展

### 已合并/已关闭的 PR（过去 24 小时）

| PR | 标题 | 领域 | 状态 |
|---|---|---|---|
| [#13713](https://github.com/zeroclaw-labs/zeroclaw/pull/13713) | fix(channels/bluesky): 在线程内回复时保留 thread root | channel | **已合并** |

此次唯一合入的修复解决了 Bluesky 频道中的一个回归问题：当在现有线程中回复时，入站帖子被错误地同时用作 root 和 parent，破坏了嵌套线程结构。

### 值得关注的开放 PR（过去 24 小时，高活跃度/高影响力）

| PR | 标题 | 规模 | 风险 |
|---|---|---|---|
| [#13693](https://github.com/zeroclaw-labs/zeroclaw/pull/13693) | feat(web): 添加统一 active-route 使用弹出提示 | XL | — |
| [#13714](https://github.com/zeroclaw-labs/zeroclaw/pull/13714) | feat(mcp-oauth): 添加粘贴 URL 回退方案及 `zeroclaw mcp signin\|status\|signout` 命令 | XL | — |
| [#12500](https://github.com/zeroclaw-labs/zeroclaw/pull/12500) | fix(runtime): 超预算时正确执行 `cost.enforcement.mode` | L | **高** |
| [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882) | feat(goal): 监督执行轮次和延迟控制 [Goal V1 提案 5/12] | XL | 高 |
| [#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881) | feat(goal): 添加可计量的 Goal 执行生命周期 [Goal V1 提案 4/12] | XL | 高 |
| [#9420](https://github.com/zeroclaw-labs/zeroclaw/pull/9420) | fix(anthropic): 支持存储的 OAuth 配置档 | XL | 高 |
| [#13708](https://github.com/zeroclaw-labs/zeroclaw/pull/13708) | fix(memory): 在 SQLite `memory_recall` 中正确应用 per-query `search_mode` | L | — |

**值得注意的进展：**

- **MCP OAuth**（#13714）为容器化环境添加了粘贴 URL 的回退方案，解决了浏览器无法访问 loopback 时无法完成 OAuth 授权的问题，消除了无头部署的一个障碍。
- **预算执行修复**（#12500）修正了一个回归问题：之前 `cost.enforcement.mode = warn` 和 `route_down` 被忽略，总是执行阻止行为——这是一个重要的运行时行为修复，标有 `risk:high`。
- **Goal V1 提案**（#11881、#11882）持续推进 Goal 执行生命周期的实现（已到 4/12 和 5/12 分片），表明 Goal 功能首个稳定实现正在稳步推进。
- **Memory recall 修复**（#13708）修正了一个静默 bug：SQLite 内存查询中 `search_mode` 虽已声明支持但实际被忽略。

---

## 4. 社区热点话题

### 按评论数排序的热门 Issue

| Issue | 标题 | 评论数 | 👍 | 优先级 | 链接 |
|---|---|---|---|---|---|
| #9965 | [Task]: 在并行运行时门控下加固运行时写入的可执行测试固件 | 16 | 0 | P1 | [#9965](https://github.com/zeroclaw-labs/zeroclaw/issues/9965) |
| #5600 | [Bug]: 在流式工具调用历史中保留 Kimi Code `reasoning_content` | 13 | 1 | P1 | [#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600) |
| #7952 | [Feature]: 与精简默认包一起发布可选的全渠道预构建包 | 9 | 0 | P2 | [#7952](https://github.com/zeroclaw-labs/zeroclaw/issues/7952) |
| #11580 | [Task]: x86_64 Linux 发布二进制文件比 64 MiB 大小上限低约 0.7 MB | 8 | 0 | P1 | [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) |
| #8519 | 协调 cargo-audit ignore 列表并修复 wasmtime-wasi CVE | 8 | 0 | P1 | [#8519](https://github.com/zeroclaw-labs/zeroclaw/issues/8519) |
| #8505 | [Bug]: Telegram 频道无法配置 | 7 | 0 | P1 | [#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505) |
| #10780 | 恢复主动式 token 预算上下文压缩 | 7 | 0 | P1 | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) |
| #6916 | feat: 对 shell/skill_tool 子进程执行施加进程内存限制 | 6 | 0 | P1 | [#6916](https://github.com/zeroclaw-labs/zeroclaw/issues/6916) |

### 深层需求分析

**#9965（16 条评论，进行中）：** 讨论最多的议题涉及在测试进程进入多线程后，加固那些写入可执行文件的测试固件。这是一个基础设施健壮性问题——贡献者们投入了大量讨论时间来确保并行测试运行器的安全性，表明测试可靠性是自信地进行重构的前提条件。

**#5600（13 条评论，P1，高风险）：** Kimi provider 的 `reasoning_content` bug 是一个活跃的流式保真度问题。使用 Kimi provider 的用户在流式传输时会丢失工具调用历史中的推理轨迹，阻碍了该 provider 上的可靠多轮智能体工作流。13 条评论反映了修复的复杂性，以及需要与 Kimi 的流式协议协调。

**#7952（9 条评论）：** 社区对在精简默认包之外提供"全渠道"预构建包的需求，反映了真实的运维摩擦——使用非标准渠道配置的用户被迫从源码构建，这为采用造成了障碍。`status:icebox` 标签表明维护者目前已将其搁置，可能会令贡献者失望。

**#10780（7 条评论，进行中）：** 自 v0.8.5 以来的上下文压缩回归问题正在阻碍依赖 token 预算感知的智能体。这追踪了一个设计回归：主动式基于 token 的裁剪被简化为基于消息数量的限制。这直接影响长时间运行的智能体会话。

**#6916（6 条评论，进行中）：** 为 shell/skill_tool 子进程添加进程内存限制，解决了一个生产环境 OOM 风险——当 LLM 回退到重量级 shell 命令（如 `wkhtmltopdf`）时观察到这一问题。这反映了真实生产部署场景，即无限制的子进程内存会导致容器崩溃。

---

## 5. Bug 与稳定性

### 按严重程度排序的活跃 Bug

| 严重程度 | Issue | 标题 | 风险 | 状态 | 链接 |
|---|---|---|---|---|---|
| **S1** | #5600 | 在流式工具调用历史中保留 Kimi Code `reasoning_content` | 高 | accepted | [#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600) |
| **S1** | #8505 | Telegram 频道无法配置 | 高 | accepted | [#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505) |
| **S1** | #10659 | 会话恢复后超出预算的 Code 轮次丢失可见进度 | 高 | accepted | [#10659](https://github.com/zeroclaw-labs/zeroclaw/issues/10659) |
| **S1** | #10673 | 在 daemon RPC 路径上持久化失败的 ACP 轮次（ZeroCode Code 面板） | 高 | accepted | [#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) |
| **S2** | #10780 | 无主动式 token 预算上下文压缩（回归） | 高 | 进行中 | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) |
| **S2** | #11059 | WhatsApp Web 忽略 `force_voice`，破坏语音路由 | 中 | 进行中 | [#11059](https://github.com/zeroclaw-labs/zeroclaw/issues/11059) |
| **S2** | #13549 | 频道轮次在每条消息时重新预填充整个对话 | — | open | [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) |
| **S2** | #10626 | TTS 逐字朗读 Markdown 和 emoji | 中 | accepted | [#10626](https://github.com/zeroclaw-labs/zeroclaw/issues/10626) |

### 安全公告

本周上报了两个 **未解决的 RUSTSEC 公告扫描失败**：

- **#13586**（2026-12-22）：标记了 11 条 RUSTSEC 公告（RUSTSEC-2026-0691 至 RUSTSEC-2026-0704 区间）
- **#13509**（2026-12-19）：标记了 3 条 RUSTSEC 公告（RUSTSEC-2026-0691 至 RUSTSEC-2026-0693）

这些与 `cargo-deny` 和 `cargo-audit` CI 失败相关联。#8519 追踪了 wasmtime-wasi CVE 在 `cargo-audit` ignore 列表与 `cargo-deny` 之间的协调问题。维护者应在下次发布前优先解决这些问题，以避免携带已知存在漏洞的依赖项发布。

### 待合并的修复 PR

| Bug | 修复 PR | 状态 |
|---|---|---|
| 预算执行模式被忽略 | [#12500](https://github.com/zeroclaw-labs/zeroclaw/pull/12500) | 开放 |
| Memory recall `search_mode` 被忽略 | [#13708](https://github.com/zeroclaw-labs/zeroclaw/pull/13708) | 开放 |
| Bluesky thread root 错误 | [#13713](https://github.com/zeroclaw-labs/zeroclaw/pull/13713) | **已合并** |
| OpenRouter 流式 HTTP 错误体未做清理 | [#13712](https://github.com/zeroclaw-labs/zeroclaw/pull/13712) | 开放 |
| OpenAI `reasoning_tokens` 在 Chat Completions 中丢失 | [#13711](https://github.com/zeroclaw-labs/zeroclaw/pull/13711) | 开放 |
| OpenAI `reasoning_tokens` 在 Responses API 中丢失 | [#13710](https://github.com/zeroclaw-labs/zeroclaw/pull/13710) | 开放 |

---

## 6. 功能请求与路线图信号

### 高互动功能请求

| Issue | 标题 | 评论数 | 优先级 | 预计纳入版本 | 链接 |
|---|---|---|---|---|---|
| #6916 | 对 shell/skill_tool 子进程执行施加进程内存限制 | 6 | P1 | v0.9.x | [#6916](https://github.com/zeroclaw-labs/zeroclaw/issues/6916) |
| #10780 | 恢复主动式 token 预算上下文压缩 | 7 | P1 | v0.9.x | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) |
| #9597 | 使对等智能体轮次可持久化且可溯源 | 6 | P2 | v0.10.x | [#9597](https://github.com/zeroclaw-labs/zeroclaw/issues/9597) |
| #10891 | 在运行时准入和路由中携带渠道来源信息 | 6 | P2 | v0.10.x | [#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) |
| #11119 | 追踪器：实现 RFC #11027 的接收方可酌情会话消息功能 | 5 | P2 | v0.10.x | [#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) |
| #13258 | 在 v0.9.2 中切换智能体模型并实时更新设置 | 2 | — | v0.9.2 | [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) |
| #12287 | 跨接收方轮次限制对等中继链（A → B → A） | 2 | — | 远期规划 | [#12287](https://github.com/zeroclaw-labs/zeroclaw/issues/12287) |

### 路线图信号

- **v0.9.1 即将发布：** 二进制大小门槛（#11580）、安全公告修复（#13586/#13509）和预算执行修复（#12500）均标记为下一版本。
- **v0.9.2 规划中：** 无需重启 daemon 即可为每个智能体切换模型的功能（#13258）已在开发中。
- **Goal V1**（多分片提案，目前 #11881/#11882 中已合并/待合并 5/12 个分片）是最大的功能投入，预计将作为 v1 旗舰功能发布。
- **智能体间消息传递**（#11119、#9597、#12287）代表了迈向多智能体会话联邦的重要架构方向，目前仍处于早期实现阶段。
- **功能矩阵**（#6810）仍为开放状态，标有 `priority:p3`——目前尚无面向用户的功能/支持矩阵文档，可能阻碍采用。

---

## 7. 用户反馈摘要

### 从 Issue 中识别出的痛点

**配置与上手体验摩擦：**

- Telegram 频道设置在运行 quickstart 和 `zerocode` 后静默失败（#8505）——S1 工作流阻断，7 条评论。用户反映 Telegram 机器人无响应，但 CLI 智能体运行正常。这是一个首次运行体验失败，直接阻碍新用户入驻。
- 首次运行设置的 E2E 覆盖缺失（#8766）——维护者承认 quickstart → zerocode → doctor → 启动这条链路没有自动化覆盖，意味着上手体验中的回归问题无法被检测到。

**运维可靠性：**

- 频道轮次在每条消息时重新预填充整个对话（#13549，2026-12-21 上报）——新上报的 S2 问题，表明在支持重放的后端上存在前缀缓存分歧。使用长对话历史的用户可能正在经历性能下降和 token 成本增加。
- WhatsApp Web 忽略 `force_voice`（#11059）——WhatsApp 上的语音路由损坏，影响依赖语音作为无障碍或偏好功能的用户。
- TTS 逐字朗读 Markdown 和 emoji（#10626）——降低自托管部署中 TTS 用户的声音输出质量。

**成本与资源管理：**

- shell 子进程缺少进程内存限制（#6916）——在生产环境中观察到，当 LLM 调用如 `wkhtmltopdf` 等内存无界的命令时，容器会发生 OOM。
- 预算执行模式被忽略（#12500 — PR 已提交）——`warn` 和 `route_down` 模式与 `block` 行为相同，无法实现优雅的成本管理。期望收到警告的用户得到的是硬失败。

### 满意度信号

- **Kimi provider** 处于活跃使用中（#5600），表明尽管存在流式 bug，该 provider 仍有真实用户采用。
- **MCP OAuth**（#13714）解决了一个容器/无头部署场景下的真实需求缺口，该 PR 在需求提出后 24 小时内即提交。
- **Goal V1** 功能集正在从多位贡献者（vrurg 等）持续获得多分片 PR 投入，表明社区对该设计方向高度认同。

---

## 8. 待办事项关注清单

因时效、评论量未解决或战略重要性而需要维护者关注的事项：

| Issue | 存留时间 | 评论数 | 风险 | 关注点 | 链接 |
|---|---|---|---|---|---|
| #8519 | 约 6 个月 | 8 | 高 | wasmtime-wasi CVE 在 `cargo-audit` 和 `cargo-deny` 间漂移；安全债务 | [#8519](https://github.com/zeroclaw-labs/zeroclaw/issues/8519) |
| #8505 | 约 6 个月 | 7 | 高 | Telegram 频道设置对新用户不可用；S1，无修复 PR | [#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505) |
| #7952 | 约 6 个月 | 9 | 高 | 尽管社区有需求，功能仍被搁置；要求双预构建包 | [#7952](https://github.com/zeroclaw-labs/zeroclaw/issues/7952) |
| #6810 | 约 7 个月 | 4 | 低 | 无功能/支持矩阵；采用摩擦 | [#6810](https://github.com/zeroclaw-labs/zeroclaw/issues/6810) |
| #8367 | 约 6 个月 | 5 | 高 | 智能体无实时能力发现功能；`status:icebox` | [#8367](https://github.com/zeroclaw-labs/zeroclaw/issues/8367) |
| #8626 | 约 6 个月 | 2 | 中 | ZeroCode 依据手写 RPC spec 而非 daemon spec 做验证；`status:icebox` | [#8626](https://github.com/zeroclaw-labs/zeroclaw/issues/8626) |
| #13586 / #13509 | 约 4–7 天 | 各 2 条 | 高 | 11 条 RUSTSEC 公告未解决；CI 构建不通过 | [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) / [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) |

### 重点待办关注

1. **安全债务积累：** #8519 已开放约 6 个月，追踪 CVE 协调问题，本周又新增两个公告扫描失败（#13586、#13509）。过去 24 小时内无安全修复 PR 合入可见，Rust 依赖 CVE 的攻击面正在扩大。

2. **用户面向功能被搁置：** 三个功能（#7952、#8367、#8626）标注了 `status:icebox`，但社区互动量较高。维护者应向社区说明搁置理由，以避免贡献者流失。

3. **Telegram 上手体验回归：** 持续 6 个月无修复 PR，#8505 是一个持续存在的首次运行阻断问题，很可能压制新用户留存。建议维护者进行一次评审，要么指定负责人，要么提供临时 workaround 并关闭。

---

*日报数据来源：zeroclaw-labs/zeroclaw GitHub 数据，2026-12-26。所有 issue/PR 链接指向 https://github.com/zeroclaw-labs/zeroclaw。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*