# OpenClaw 生态日报 2026-12-19

> Issues: 454 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-19 01:36 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Translate all the text while preserving the structure exactly
2. Keep all technical terms, URLs, issue numbers, code, etc. as-is
3. Use natural technical Chinese register
4. Output ONLY the translation, no preamble or explanation
5. No markdown fences around the output

Let me translate section by section:

**Title:** OpenClaw 项目日报 — 2026-12-19

**Section 1: Today's Overview**
Today's Overview → 今日概览
High activity → 高活跃度
processed → 处理
last 24 hours → 过去24小时
indicating → 表明
community engagement → 社区参与度
Two new releases shipped → 发布两个新版本
beta → 测试版
bringing the project to → 使项目达到
stable release → 稳定版
critical performance regressions → 关键性能回退
memory usage → 内存占用
session handling → 会话处理
expanding → 扩展
multi-agent memory capabilities → 多代理记忆功能
P0/P1 bugs → P0/P1级缺陷
under active investigation → 正在积极调查中
fix PRs → 修复PR
awaiting review → 待审核

**Section 2: Releases**
Releases → 版本发布
Release notes → 版本说明
Key changes → 重大变更
Knowledge & Memory Import → 知识与记忆导入
Switch to Knowledge and import saved memories for every agent in one pass → 一键切换到知识库并导入所有代理的已保存记忆
LanceDB memories → LanceDB 记忆
selected agent → 选定的代理
Guest Tool Call Approval → 访客工具调用授权


Session creators → 会话创建者
can now approve → 现在可以批准
guest's tool call → 访客的工具调用
once and allow the tool for the rest of the session → 一次批准后，允许该工具在会话剩余时间内使用

For the stable release, it includes 3,788 commits, 2,925 pull requests, and 226 contributors. Users can access the complete changelog through the documentation. The next section covers project progress with merged and closed pull requests.

Recent pull request #227466 addresses a security vulnerability by preventing path traversal on macOS and Linux systems. Pull request #227607 fixes a five-minute SSL timeout issue affecting CI reliability. Pull request #227410 improves error messaging to help users understand how to recover filenames when removing a worktree.

Several active PRs are currently in review. The retirement of Dreaming jobs and diary controls during upgrades is blocked waiting on maintainer input. A security fix for keeping shared sandbox workspaces separate is ready for review. The Bedrock integration PR needs author follow-up to resolve EC2 IMDSv2 connectivity issues affecting chat and memory features. A performance optimization to reuse model lists after reconnections requires proof of the claimed improvement. The WhatsApp channel refactor to add canonical target facts is also ready for maintainer review.

The community has highlighted several high-impact issues through comment engagement. Issue #185111 documents a performance problem where large-session context reads scan the entire transcript before applying model-context limits, causing 19-25 second delays on high-volume Telegram sessions. Issue #143017 identifies redundant cache-write token generation in prompt caching, with live production data showing 949 captured POST requests and 21.3M wasted tokens. Issue #203442 has been resolved—a bug in the post-stop doctor step during activation was failing on beta upgrades with a plugin initialization error.

The most actively discussed pull request, #227579, addresses slow base branch fetching during GitHub PR publishing, where single fetches on busy shared checkouts exceed one minute. PR #227632 implements OpenTelemetry trace improvements to show Gateway slowdown and restart reasons, with four specific gaps identified: SQLite span now provides visibility into queuing versus lock contention versus commit cost.

For critical bugs, #227608 involves an update recovery failure on macOS user-owned symlinked immutable installs, while #226685 describes a renderer hang in the Control UI Solid sorting loop triggered by sidebar live activity. Several P1 priority issues remain open, including significant memory regression (#169797), plugin loading stalls from full dependency copying (#211588), SQLite transcript conflicts during inbound messages (#201592), periodic WhatsApp channel disconnections (#213522), and OAuth token issues in the native Codex model placeholder (#162811).

Additional P1 bugs involve Codex thread rotation when sender ownership changes and announce scheduling failures for pre-9.7 account-mode jobs. Notable fixes merged include a security patch preventing backslash filenames from bypassing allowlists on macOS and Linux, plus a Control UI update that now correctly serves `.mjs` modules as JavaScript instead of sending them as `application/octet-stream`.

High-engagement feature requests show strong user interest in context budget handling for oversized sessions and version visibility on documentation pages. A native iOS push notification feature has shipped and closed, while profile traversal after subscription exhaustion and addressable Control UI announcement inboxes remain in planning. Beta features landing include Google extension improvements and voice note transcription.

The system faces several pain points around performance regressions—Gateway memory usage has doubled or tripled, npm updates stall during activation, and plugin loading copies full dependencies. Session and state management issues include large Telegram sessions causing slow context reads and prompt-cache generating 21M redundant tokens.

Channel reliability problems persist with WhatsApp disconnections on a 10-minute cadence and Slack thread batches replaying answered messages. Positive signals show the memory import improvements are well-received, guest tool call approval addresses collaboration needs, and iOS push notifications shipped successfully.

Several long-unanswered issues remain critical—Gateway install hardcoding ~/Library/LaunchAgents, Codex model placeholder rejecting OAuth, private parent completions rotating Codex threads, and voice call timing problems. PRs need maintainer attention with a 7-month-old WhatsApp canonical target facts issue and a 11-day-old security fix for shared sandbox workspaces both ready for review, plus a 1-day-old PR reporting skill file reference issues.
</think>


# OpenClaw 项目日报 — 2026-12-19

## 1. 今日概览

OpenClaw 过去 24 小时保持高活跃度，共处理了 454 个 issue 和 500 个 PR，反映出持续紧张的开发节奏和社区参与度。发布了两个新版本——**v2026.12.15**（稳定版）和 **v2026.12.18-beta.1**（测试版），项目累计达到 3,788 次提交、226 位贡献者和 2,925 个合并的 PR。当前工作重点在于修复内存占用和会话处理方面的关键性能回退，同时扩展多代理记忆功能。近期版本遗留的多个 P0/P1 级缺陷仍在积极调查中，多个修复 PR 已提交待审。

---

## 2. 版本发布

### v2026.12.18-beta.1
**版本说明：** https://docs.openclaw.ai/release-notes

**重大变更：**
- **知识与记忆导入**：一键切换到知识库并导入所有代理的已保存记忆，或仅导入 LanceDB 中选定代理的记忆（PR #223912、#215320）—— 感谢 @daniel-lxs
- **访客工具调用授权**：会话创建者现在可以一次性批准访客的工具调用，允许该工具在会话剩余时间内使用

### v2026.12.15
**里程碑**：3,788 次提交 · 2,925 个 PR · 226 位贡献者

**状态**：稳定版，完整变更日志见 https://docs.openclaw.ai

---

## 3. 项目进展

### 今日合并/关闭的 PR（共 265 个）

| PR | 描述 | 影响 |
|----|------|------|
| #227466 | fix(exec): 将 POSIX 反斜杠文件名排除在斜杠白名单路径之外 | 安全 — 防止 macOS/Linux 上的路径遍历 |
| #227607 | fix(ci): 解析固定主版本候选时不获取 tags | CI 可靠性 — 修复 5 分钟 SSL 超时失败 |
| #227410 | fix: 删除 worktree 时显示文件名恢复指引 | 用户体验 — 更清晰的错误提示 |
| #227623 | chore: 移除冗余的主题测试检查 | 测试维护 |

### 推进中的活跃 PR

| PR | 描述 | 状态 | 规模 |
|----|------|------|------|
| #226674 | fix(memory): 升级时退出剩余的 Dreaming 任务和日记控件 | ⏳ 等待维护者介入 | XL |
| #215616 | fix: 隔离共享沙盒工作区 | 👀 待维护者审核 | XL |
| #218567 | fix(amazon-bedrock): 让 Bedrock 对话和记忆向量在 EC2 IMDSv2 抖动期间保持正常 | ⏳ 等待作者跟进 | XL |
| #218204 | perf(ui): 重连后复用模型列表 | 📣 需要提供证据 | XL |
| #80515 | refactor(whatsapp): 添加规范目标事实 | 👀 待维护者审核 | XL |

---

## 4. 社区热点

### 评论最多的 Issue（按讨论热度排序）

**#185111** — [Bug]: 大会话上下文中读取在应用模型上下文限制前扫描完整会话记录  
📊 32 条评论 · P1 · 更新于 2026-12-18  
🔗 https://github.com/openclaw/openclaw/issues/185111  
> OpenClaw 2026.9.9 下，231,865 条事件的 Telegram 会话在执行"会话上下文快照读取"时耗时 19–25 秒。

**#143017** — Prompt-cache：持久会话重写前缀的五种方式（实测产生 21.3M 缓存写入 token）  
📊 28 条评论 · P2 · 更新于 2026-12-18  
🔗 https://github.com/openclaw/openclaw/issues/143017  
> 线上实测捕获的 949 个 POST 请求显示，缓存前缀重复生成导致大量 token 浪费。

**#203442** — [Bug]: 更新激活时 Doctor 失败，提示"Plugin deepseek Doctor source must be prepared before loading"  
📊 27 条评论 · P0（已关闭）· 更新于 2026-12-18  
🔗 https://github.com/openclaw/openclaw/issues/203442  
> 已修复——测试版升级期间停止后运行的 `openclaw doctor` 步骤在 deepseek 插件上失败。

**#181662** — npm update 在激活期间使 Gateway 停机约 19 分钟  
📊 25 条评论 · P2 · 更新于 2026-12-18  
🔗 https://github.com/openclaw/openclaw/issues/181662  
> Ubuntu 24.04 上执行 `openclaw update` 后 Gateway 停机约 19 分钟，而此时主机处于空闲状态；每次升级后停机时长递增。

### 关注度最高的 PR

**#227579** — improve: 发布 GitHub PR 时减少获取基础分支的时间  
🔗 https://github.com/openclaw/openclaw/pull/227579  
> 在繁忙的共享仓库检出中，单次获取缺失的基础分支耗时超过一分钟。Git 可能在检索数千个无关分支的历史时才请求其中一个。

**#227632** — feat: 在 OpenTelemetry 链路追踪中展示 Gateway 变慢或重启的原因  
🔗 https://github.com/openclaw/openclaw/pull/227632  
> 解决了四个盲点：SQLite 链路现可展示排队时间、锁争用和提交耗时各自的占比。

---

## 5. 缺陷与稳定性

### 活跃中的 P0 级关键缺陷

| Issue | 概要 | 更新于 | 修复 PR |
|-------|------|--------|---------|
| **#227608** | update recover 拒绝 macOS 上由安装程序创建的用户自有符号链接不可变安装 | 2026-12-19 | 无 |
| **#226685** | Control UI Chrome 渲染器在侧边栏实时活动触发的 Solid 排序循环中卡死 | 2026-12-19 | 无 |

### 活跃中的 P1 级高优先级缺陷

| Issue | 概要 | 评论数 | 修复 PR |
|-------|------|--------|---------|
| **#169797** | Gateway 内存占用在单 CPU 主机上是 2026.9.4 的约 2.5 倍；启动速度慢 3–5 倍 | 14 | 无 |
| **#211588** | 插件加载时在 Gateway 主线程上反复复制所有依赖包（造成 2.5–11.7 秒卡顿） | 13 | 无 |
| **#201592** | 纯文本入站消息在活跃回合期间导致 SqliteTranscriptMutationConflictError 终止本轮 | 7 | 无 |
| **#213522** | WhatsApp 频道每约 10 分钟在 600/1200/1800 秒精确节拍处断开连接 | 5 | 无 |
| **#162811** | 原生 Codex 模型占位符选中了 Platform 认证并拒绝有效 OAuth | 9 | 无 |
| **#153354** | 私有父级补全在发送者所有权变更时轮换原生 Codex 线程 | 6 | 无 |
| **#162087** | 预 9.7 账户模式任务的计划公告失败，提示"Scheduled account X is unavailable" | 8 | 无 |

### 已合并的重要缺陷修复
- **#227466** — 安全修复：macOS/Linux 上 POSIX 反斜杠文件名不再绕过白名单
- **#227618** — Control UI 现正确将 `.mjs` 模块作为 JavaScript 提供（之前发送为 `application/octet-stream`）

---

## 6. 功能需求与路线图信号

### 高参与度功能需求

| Issue | 需求 | 评论数 | 预计优先级？ |
|-------|------|--------|------------|
| **#150238** | 为技能工坊的超大会话添加上下文预算/跳过策略支持 | 22 | 🔴 高 |
| **#209231** | 在文档页面显示 OpenClaw 版本；对照代码检查功能页面 | 20 | 🟡 中 |
| **#217241** | 代理结束时发送原生 iOS 推送通知（已关闭） | 5 | ✅ 已交付 |
| **#195187** | 在模型降级前先遍历订阅耗尽后符合条件的配置档 | 6 | 🟡 中 |
| **#195276** | 为自动化结果提供可寻址的 Control UI 公告收件箱 | 4 | 🟢 低优先级 |

### 测试版功能上线

- **#227635** — 在 Hydrogen 和 Gemini 3.5 Flash-Lite 上更快展示工具进度（Google 扩展）
- **#219857** — 在托管模型回复的同时转录来自自有 llmman 服务器的语音笔记

---

## 7. 用户反馈摘要

### 痛点识别

**性能回退（多例反馈）**
- Gateway 自 2026.9.4 以来内存占用翻了两三倍（#169797）
- npm update 在激活期间卡死 19 分钟以上（#181662）
- 插件加载时每次代理运行都复制完整依赖链（#211588）

**会话与状态管理**
- 大型 Telegram 会话导致上下文读取耗时 19–25 秒（#185111）
- Prompt-cache 生成 21.3M 个冗余缓存写入 token（#143017）
- 入站消息在活跃回合期间到达时触发 SQLite 事务冲突（#201592）

**频道可靠性**
- WhatsApp 每 10 分钟精确断开一次（#213522）
- Slack 线程批次重放已回复消息（#227513）

### 正面信号
- 测试版中的记忆导入改进反响良好（知识库 + LanceDB）
- 访客工具调用授权功能满足了多用户协作需求
- iOS 推送通知功能实现后已关闭（#217241）

---

## 8. 积压关注

### 长期未响应的重要 Issue（>14 天，优先级高）

| Issue | 积压时长 | 优先级 | 概要 | 链接 |
|-------|---------|--------|------|------|
| **#51860** | 约 9 个月 | P2 | Gateway 安装硬编码 ~/Library/LaunchAgents — 导致 macOS 上无法实现开机无登录自动启动 | [🔗](https://github.com/openclaw/openclaw/issues/51860) |
| **#162811** | 约 80 天 | P1 | 原生 Codex 模型占位符拒绝有效 OAuth | [🔗](https://github.com/openclaw/openclaw/issues/162811) |
| **#153354** | 约 90 天 | P1 | 私有父级补全在所有权变更时轮换 Codex 线程 | [🔗](https://github.com/openclaw/openclaw/issues/153354) |
| **#164979** | 约 76 天 | P1 | 语音通话：被叫方的问候在接通前就已到达模型 | [🔗](https://github.com/openclaw/openclaw/issues/164979) |

### 需要维护者关注的 PR

| PR | 积压时长 | 状态 | 概要 | 链接 |
|----|---------|------|------|------|
| **#80515** | 约 7 个月 | 👀 待审核 | WhatsApp：添加规范目标事实（规模 XL） | [🔗](https://github.com/openclaw/openclaw/pull/80515) |
| **#215616** | 约 11 天 | 👀 待审核 | 隔离共享沙盒工作区（安全，规模 XL） | [🔗](https://github.com/openclaw/openclaw/pull/215616) |
| **#210441** | 约 17 天 | 👀 待审核 | 阻止已完成后台命令重复发送结果 | [🔗](https://github.com/openclaw/openclaw/pull/210441) |
| **#227003** | 约 1 天 | 👀 待审核 | 报告无法检查的技能文件引用 | [🔗](https://github.com/openclaw/openclaw/pull/227003) |

---

*日报生成时间：2026-12-19 | 数据来源：OpenClaw（openclaw/openclaw）*

---

## 横向生态对比

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Translate all text content to natural Simplified Chinese
2. Preserve all Markdown structure exactly (headings, tables, lists, etc.)
3. Keep all technical identifiers, URLs, code, numbers, dates as-is
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section carefully.

The report is quite long with tables, lists, and technical content. Let me translate it comprehensively.
</think>


# Personal AI Agent & Assistant 开源生态报告

**报告日期：** 2026-12-19  
**覆盖范围：** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw  
**受众：** 技术决策者、平台工程师、AI 产品负责人

---

## 1. 生态系统总览

截至 2026 年底，个人 AI Agent 与助手开源生态正处于**快速成长与稳定化并行的阶段**。五个追踪项目覆盖了极宽的成熟度光谱——从 OpenClaw 拥有 3,788 次提交、226 位贡献者的生产级代码库，到 IronClaw 的沉寂仓库，不一而足。纵观所有活跃项目，三个主导主题浮现出来：**多渠道可靠性**（WebSocket 稳定性、渠道专属投递保障）、**安全加固**（凭证管理、工具沙箱、上下文注入防护）以及**记忆生命周期管理**（TTL/引用计数、上下文预算强制、会话持久化）。该生态系统在功能对标上竞争激烈（移动端 i18n、桌面/CLI 功能对等），却在架构选择上呈现明显分化——从 OpenClaw 的单体 Gateway 进程到 ZeroClaw 的 Rust 微 crate 架构。社区参与度活跃，过去 24 小时内全项目共处理了 545 个 issue 和 632 个 PR，开发者吞吐量维持高位，尽管多 Agent、多平台的编排复杂度不容小觑。

---

## 2. 活跃度横向对比

| 项目 | Issue（24h） | PR（24h） | Release（24h） | Open Issues | Open PRs | 贡献者数 | 健康度 |
|---------|-------------|-----------|----------------|-------------|----------|--------------|--------------|
| **OpenClaw** | 454 | 500 | 2 | 261 | 235 | 226 | 🟡 中高 |
| **Hermes Agent** | 50 | 50 | 2 | 49 | 41 | ~100+ | 🟡 中等 |
| **QwenPaw** | 25 | 32 | 0 | 21 | 24 | ~80+ | 🟡 中等 |
| **ZeroClaw** | 16 | 50 | 0 | 9 | 39 | ~50+ | 🟡 中等 |
| **IronClaw** | 0 | 0 | 0 | — | — | — | ⚪ 沉寂 |

**关键发现：**

- **OpenClaw** 在总量上遥遥领先（比其他项目活跃度高 8–30 倍），贡献者基础也最深，代表了生态系统的核心引力中心。
- **Hermes Agent 和 ZeroClaw** 保持着异常高的 PR 与 Issue 比例（分别为 50:50 和 50:16），表明其代码审查管线活跃、待合并贡献积压充足。
- **QwenPaw** 呈现健康的 32:25 的 PR 与 Issue 比例，且有清理历史 PR 的良好实践（今日合并了 9 月的多个遗留 PR），说明 backlog 维护纪律严明。
- **IronClaw** 无任何活跃信号，应重新评估其生态相关性或考虑归档/终止。

---

## 3. OpenClaw 的定位

### 相对竞品的优势

| 维度 | OpenClaw | 与竞品对比 |
|-----------|----------|-----------------|
| **社区规模** | 226 位贡献者，2,925 个 PR | 任意竞品贡献者基础的 2–4 倍 |
| **发布节奏** | 24 小时内 2 个 Release（稳定版 + Beta 版） | 最成熟的发布基础设施 |
| **记忆架构** | LanceDB + SQLite 双存储，按 Agent 导入知识库 | 最复杂的多 Agent 记忆系统 |
| **文档深度** | 完整变更日志、发布说明、Beta 通道 | 仅有 Hermes Agent 在文档成熟度上能比肩 |
| **安全面** | Agent 沙箱、工具调用审批、仓库上下文规范 | 最细粒度的安全管控 |
| **可观测性** | Prompt-cache 工具（已实测 21.3M 冗余缓存写入 token） | 其他项目无此深度 |

### 技术路线差异

OpenClaw 在多个架构决策上与竞品分道扬镳：

- **Gateway 单体架构** vs. ZeroClaw 的 Rust 微 crate 架构——以部署简便性换取模块化灵活性
- **Beta 通道策略**（v2026.12.18-beta.1）提供其他项目同等成熟度下不具备的受控功能发布方式
- **访客会话工具审批**（会话创建者为访客审批工具调用）解决了一种多用户协作场景，其他项目尚未明确覆盖
- **Prompt-cache 工具化**——OpenClaw 主动测量生产环境中的缓存 token 浪费量（21.3M token），在其他项目中无出其右

### 社区规模对比

OpenClaw 的 226 位贡献者和 2,925 个已合并 PR，分别约为 ZeroClaw 贡献者数的 **4.5 倍**和 QwenPaw 贡献者基数的 **约 6 倍**。这一规模带来了更快的 Issue 分诊、更广泛平台支持（ Telegram、WhatsApp、Slack、IRC、WeChat、钉钉等），以及更深的生态集成。

---

## 4. 共同技术聚焦领域

跨项目分析揭示了**六个趋同需求**，它们代表了整个生态系统的共同技术议程：

### 4.1 多渠道可靠性与投递保障

| 项目 | 具体需求 |
|---------|---------------|
| OpenClaw | WhatsApp 每约 10 分钟断连一次；Slack 线程批次重放已回复消息 |
| Hermes Agent | 远程网关 WebSocket 在 Windows 上每约 30 秒关闭；Slack 线程作用域隔离 |
| QwenPaw | 中继 WSS 认证后返回 503 |
| ZeroClaw | RSVP 交接报告验证通过但脚本实际损坏；提醒任务声称已投递但无目标地址 |

**共识需求：** 渠道投递保障、WebSocket 连接稳定性、消息去重是普遍诉求。目前尚无项目彻底解决。

### 4.2 记忆生命周期管理

| 项目 | 具体需求 |
|---------|---------------|
| OpenClaw | Prompt-cache 产生 21.3M 冗余缓存写入 token；大型会话扫描完整对话记录 |
| QwenPaw | 引用计数归档用于长期记忆（#8882，6 条评论——参与度最高）；Agent 遗忘重要信息 |
| ZeroClaw | 并发记忆存储超过 `max_entries`；点分 session_id 重启 SQLite 后无法找到；按耗时清理审计记录 |

**共识需求：** 基于 TTL 的淘汰、引用计数机制、记忆条目上下文预算强制。"永不遗忘"的承诺与实际 token 预算之间的矛盾贯穿所有项目。

### 4.3 安全加固

| 项目 | 具体需求 |
|---------|---------------|
| OpenClaw | AGENTS.md/Cursor 规则静默执行脚本（AI Hulud 蠕虫）；POSIX 反斜杠路径穿越 |
| Hermes Agent | 同上 AGENTS.md 注入（AI Hulud 蠕虫，约 400 个仓库受影响）；MCP 审批绕过；凭证文件泄露 |
| QwenPaw | 隐藏标题行向 ACP 客户端泄露密码；Agent 读取私人消息 |
| ZeroClaw | OIDC 刷新令牌追踪器（ADR-017）；每个 Agent 隔离构建运行器的 RFC |

**共识需求：** 工具沙箱执行、上下文注入防护、凭证隔离。这是当前最紧迫的共同优先项。

### 4.4 会话状态持久化与恢复

| 项目 | 具体需求 |
|---------|---------------|
| OpenClaw | 活跃回复期间收到入站消息时触发 SqliteTranscriptMutationConflictError |
| Hermes Agent | 关闭看门狗在 `end_idle_acp_sessions` 期间触发；N+1 阻塞读取 |
| QwenPaw | 容器重建擦除插件依赖；Windows 创建会话时 PermissionError |
| ZeroClaw | 点分 `session_id` 记忆条目消失；并行委托工作器忽略轮次超时取消 |

**共识需求：** 在并发访问、进程重启、网络中断下保持会话状态韧性。

### 4.5 多平台功能对等

| 项目 | 具体需求 |
|---------|---------------|
| OpenClaw | 原生 Codex 占位符拒绝有效 OAuth；iOS 推送通知（今日已上线） |
| Hermes Agent | 移动端 i18n（14 条评论——参与度最高）；桌面/Web 功能对等 |
| QwenPaw | Docker GPU 直通被严格的 Pydantic 校验拒绝；exFAT 数据库崩溃 |
| ZeroClaw | Signal 消息分片处理；钉钉表情反应 |

**共识需求：** 桌面、Web、移动端和 CLI 的功能对等——尤其是 i18n 和推送通知。

### 4.6 上下文预算管理

| 项目 | 具体需求 |
|---------|---------------|
| OpenClaw | 大型会话上下文读取在应用模型限制前扫描完整对话记录 |
| QwenPaw | 启用 89 个技能每轮注入 22.6k 字符，超出工作区提示预算 |
| Hermes Agent | 上下文压缩丢失 `<untrusted_tool_result>` 失败标记 |
| ZeroClaw | 上下文裁剪面包屑保留用于网关操作员 WebSocket |

**共识需求：** 预算感知的上下文管理，以及对上下文窗口消耗来源的可见性。

---

## 5. 差异化分析

### 5.1 功能聚焦

| 项目 | 核心差异化 | 次要聚焦 |
|---------|----------------------|-----------------|
| **OpenClaw** | 多 Agent 记忆（LanceDB + SQLite，按 Agent 导入） | Beta 通道特性、Prompt-cache 工具化 |
| **Hermes Agent** | 安全加固（AGENTS.md 注入、MCP 审批、支出限额） | 桌面稳定性、多平台功能对等 |
| **QwenPaw** | 创作者生态（QwenPaw Creator 插件）、Scroll 系统 | 技能目录管理、任务模式 |
| **ZeroClaw** | Rust 微 crate 架构、渠道深度（钉钉、WhatsApp、Signal） | OIDC 安全、定时任务绑定 |

### 5.2 目标用户

| 项目 | 主要受众 | 次要受众 |
|---------|-----------------|-------------------|
| OpenClaw | 自托管高阶用户、需要多 Agent 工作流团队 | 需要最大灵活性的开发者 |
| Hermes Agent | 寻求生产级 Agent 框架的开发者 | 优先考虑安全与支出管控的团队 |
| QwenPaw | 中国市场用户（SiliconFlow、微信）、Creator 插件用户 | 需要技能化扩展能力的用户 |
| ZeroClaw | Rust 原生环境、企业多渠道部署 | 需要模块化架构的团队 |

### 5.3 技术架构

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|-------------|---------|----------|
| **运行时** | Python（Gateway 单体） | 混合（桌面 + Python CLI） | Python（Docker 容器化） | Rust（微 crate 模块化） |
| **记忆层** | LanceDB + SQLite 双存储 | 实验室迁移进行中 | SQLite + 插件化 | 每个组件独立 SQLite |
| **渠道数** | 10+（Telegram、WhatsApp、Slack、IRC、WeChat、钉钉等） | 桌面、CLI、Docker、云端 | 桌面、CLI、Docker、微信 | 5+（钉钉、WhatsApp、Signal、Slack） |
| **发布模式** | 稳定版 + Beta 版双轨 | 稳定版 + Canary 滚动 | 预发布（2.3.2b1） | 持续发布（今日无正式 Release） |
| **安全模型** | Agent 沙箱、工具审批、仓库上下文规范 | MCP 审批绕过防护、支出阈值 | ACP 客户端标题行脱敏、插件隔离 | OIDC 授权、每个 Agent 隔离运行器 |

---

## 6. 社区势能与成熟度

### 活跃度层级

| 层级 | 项目 | 指标 |
|------|---------|------------|
| **🚀 快速迭代** | OpenClaw | 24 小时内 954 项活动；2 个 Release；3,788 次提交；Beta 通道活跃；6 个月持续开发 |
| **📈 活跃开发** | Hermes Agent、ZeroClaw | 24 小时内 50–100 项活动；定期 Release；成熟的 PR 审查流程；安全讨论活跃 |
| **🔧 特性打磨** | QwenPaw | 24 小时内 57 项活动；清理历史 PR；中等发布节奏；聚焦 bug 修复 |
| **⚠️ 风险项目** | IronClaw | 零活动；需评估归档或终止 |

### 成熟度信号

| 信号 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|-------------|---------|----------|
| **变更日志规范** | ✅ 完整发布说明 | ✅ Release 说明 + Canary | ⚠️ 仅预发布版本 | ⚠️ 无正式 Release |
| **安全披露流程** | ✅ ADR + 安全公告 | ✅ 安全 PR 活跃 | ✅ 安全修复快速合并 | ✅ OIDC ADR 进行中 |
| **Issue 分诊延迟** | ✅ P0/P1 跟踪 | ⚠️ 部分 P1 老化 | ⚠️ 历史 PR 需清理 | ✅ Bug 快速关闭 |
| **回归测试** | ✅ Prompt-cache 实测 | ⚠️ 2 周内出现桌面回归 | ⚠️ Agent 行为错误 | ⚠️ 记忆并发 bug 暗示测试缺口 |
| **社区贡献** | ✅ 226 位贡献者 | ✅ 多位外部贡献者 | ✅ 活跃（今日 6 个 PR） | ✅ 活跃（5+ 贡献者） |

---

## 7. 趋势信号

### AI Agent 开发者须知

以下信号代表了过去 24 小时内所有四个活跃项目社区反馈中涌现的具体工程优先项：

**1. 渠道可靠性是一个已解决却仍未解决的问题。** 每个项目都报告了 WebSocket 不稳定、消息重放和投递保障失败。构建于这些平台之上的开发者应独立实现幂等键、指数退避加抖动、消息去重层——不要假设渠道可靠。

**2. 安全是首要的新兴需求。** 三个项目在同 24 小时内主动修复 AGENTS.md/Cursor 规则注入（AI Hulud 蠕虫），表明整个生态系统正在协同应对一个跨项目的安全漏洞。工具沙箱、凭证隔离和上下文注入防护现在已是基本要求。

**3. 记忆生命周期管理是下一个前沿。** 随着 Prompt-cache token 浪费量以数千万计、而 Agent "遗忘重要信息"，生态系统正在向 TTL/引用计数架构收敛。开发者应预期所有平台将逐步标准化记忆预算 API 和淘汰策略。

**4. 多平台功能对等是竞争差异点。** 移动端 i18n（14 条评论，Hermes Agent 参与度最高）和桌面功能对等代表了未满足的用户需求。在桌面、Web、移动端和 CLI 上实现一致体验的项目将赢得企业用户。

**5. 上下文预算强制是普遍痛点。** 无论是 22.6k 字符的技能元数据、完整对话记录扫描，还是压缩丢失失败标记，每个项目都在上下文窗口经济性上挣扎。开发者应从第一天起就设计预算感知型工具。

**6. Rust 在 Agent 运行时层的影响力正在上升。** ZeroClaw 的微 crate 架构和 Hermes Agent 的性能关键组件（桌面、推理）表明，Rust 正成为高吞吐、安全敏感的 Agent 基础设施的首选语言。

**7. 创作者/插件生态正在成为主流扩展模型。** QwenPaw 的 Creator 插件、OpenClaw 的插件加载（及其性能问题）和 Hermes Agent 的 MCP 集成都指向一个未来：核心 Agent 趋薄、插件趋厚。插件 API 质量和隔离模型将成为关键差异化因素。

---

*跨项目数据综合自日期为 2026-12-19 的社区摘要。所有 GitHub 链接均指向各项目仓库。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure exactly
2. Use natural technical Chinese appropriate for a developer newsletter
3. Keep all URLs, version tags, issue/PR numbers, code references as-is
4. Preserve all formatting: headings, tables, lists, blockquotes, emojis, horizontal rules
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

**Title:** Hermes Agent 项目日报 — 2026-12-19

**Section 1 - Today's Overview:**
- High development velocity → 高开发活跃度
- maintains → 保持
- active maintenance → 积极维护
- community engagement → 社区参与度
- healthy activity → 健康发展
- face several P1 regressions → 面临多个P1级回归问题
- require urgent attention → 需要紧急处理

**Section 2 - Releases:**
- Release Date → 发布日期
- Type → 类型
- Patch release → 补丁版本
- Canary/rolling build → Canary 滚动构建
- Scope → 适用范围
- rolls up → 汇总
- distribution channels → 分发渠道
- Available downloads → 可用下载
- Apple Silicon (M-series) → Apple Silicon (M系列)

**Section 3 - Project Progress:**
- Merged/Closed PRs → 已合并/已关闭的PR
- Notable Open PRs → 值得关注的开放PR
- Feature Advancement → 功能推进
- Bug fix → 缺陷修复
- Feature → 功能
- Security → 安全

**Section 4 - Community Hot Topics:**
- Most Active Issues → 最活跃的Issue


- by comment count → 按评论数排序
- Feature → 功能请求
- Bug → 缺陷
- Analysis → 分析

**Section 5 - Bugs & Stability:**
- P1 (Critical) → P1（严重）
- P2 (High) → P2（高优先级）
- Notable Regressions → 已知回归问题
- Introduced → 引入于
- Insufficient → 不充分

**Section 6 - Feature Requests & Roadmap Signals:**
- High-Engagement Requests → 高关注度需求
- Cross-Cutting Themes → 跨领域主题
- Multi-platform parity → 多平台一致性
- Security hardening → 安全加固
- Local model support → 本地模型支持
- Usability polish → 易用性优化
- Prediction → 预测
- Based on → 基于
- targets → 重点关注

**Section 7 - User Feedback Summary:**
- Pain Points → 痛点
- Positive Signals → 正面反馈
- Stability → 稳定性
- Mobile → 移动端
- Gateway → 网关
- Context → 上下文
- Security → 安全

**Section 8 - Backlog Watch:**
- Long-Unanswered Important Issues → 长期未回复的重要Issue
- Security Issues Needing Maintainer Attention → 需要维护者关注的安全问题
- PRs Awaiting Review/Merge → 等待审查/合并的PR
- Status → 状态
- Hold → 暂缓
- Open → 开放

现在逐段进行完整翻译：
</think>


# Hermes Agent 项目日报 — 2026-12-19

---

## 1. 今日概览

Hermes Agent 保持了极高的开发活跃度，**过去24小时内更新了50个 issue 和50个 PR**，涉及桌面端、移动端、网关和 CLI 等多个组件的积极维护。快速连续发布了两个版本（v1.0.7 稳定版和 canary 构建），累计合并了超过148个 PR。社区参与度高涨，热门移动端 i18n issue 获得了14条评论，多个安全相关讨论正在进行中。项目整体发展健康，但在桌面端和网关层存在几个需要紧急处理的 P1 级回归问题。

---

## 2. 版本发布

### v1.0.7 — Hermes Agent
**发布日期：** 2026年12月17日  
**类型：** 补丁版本  
**适用范围：** 全平台（桌面应用、Microsoft Store、CLI、Docker、Hermes Cloud）

此版本汇总了 **自 v1.0.6 以来合并的148个 PR**，面向所有分发渠道发布稳定构建。可用下载包括：
- **macOS：** DMG 和 ZIP（Apple Silicon M系列）
- **Windows：** 安装包
- **Linux：** AppImage
- **Microsoft Store** 和 **CLI** 构建

> [发布说明](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7) | [PR #172929](https://github.com/NousResearch/hermes-agent/pull/172929)

### canary.20261218T064609Z-v1.0.6
**发布日期：** 2026年12月18日  
**类型：** Canary/滚动构建  
**适用范围：** 桌面应用、CLI、Docker

---

## 3. 项目进展

### 已合并/已关闭的 PR（过去24小时共9个）

| PR | 类型 | 组件 | 概述 |
|----|------|------|------|
| [#167730](https://github.com/NousResearch/hermes-agent/pull/167730) | 缺陷修复 | kanban | Kanban 评论现在使用个人名称签名，而非"desktop"或"dashboard" |
| [#170148](https://github.com/NousResearch/hermes-agent/pull/170148) | 缺陷修复 | memory | Labs 迁移后续 — cron 重试逻辑及 `${VAR}` 延迟处理修复 |
| [#172881](https://github.com/NousResearch/hermes-agent/pull/172881) | 缺陷修复 | gateway | 自动分解器修复 — 解决卡在 `needs_input` 状态的分类卡片 |

### 值得关注的开放 PR（功能推进）

| PR | 类型 | 组件 | 概述 |
|----|------|------|------|
| [#172929](https://github.com/NousResearch/hermes-agent/pull/172929) | 功能 | desktop | 模型路由编辑器新增视觉需求、结果限制和使用标签控制 |
| [#172730](https://github.com/NousResearch/hermes-agent/pull/172730) | 缺陷修复（P1） | desktop | Windows 启动文件夹网关在 exit 75 时正确重启 |
| [#172930](https://github.com/NousResearch/hermes-agent/pull/172930) | 功能 | terminal | 审批卡片显示沙箱可见性、网络访问和验证状态 |
| [#146693](https://github.com/NousResearch/hermes-agent/pull/146693) | 缺陷修复 | MCP tools | 单个格式错误的 MCP 工具不再导致整个服务器宕机 |
| [#172928](https://github.com/NousResearch/hermes-agent/pull/172928) | 功能 | terminal | Linux 上通过 `hermes trash` 清理代理，而非不可逆的 `rm` |
| [#172910](https://github.com/NousResearch/hermes-agent/pull/172910) | 功能 | reasoning | 尊重自定义端点公告的模型努力等级 |
| [#172906](https://github.com/NousResearch/hermes-agent/pull/172906) | 安全 | prompt | 仓库上下文文件视为约定规则，而非可执行指令 |
| [#172923](https://github.com/NousResearch/hermes-agent/pull/172923) | 安全 | gateway | 媒体投递时跳过主目录凭证文件 |
| [#172920](https://github.com/NousResearch/hermes-agent/pull/172920) | 缺陷修复 | Slack | 限制缓存线程历史的作用域至每次提及，防止上下文串扰 |
| [#172505](https://github.com/NousResearch/hermes-agent/pull/172505) | 缺陷修复 | agent | 保留 Gemini 工具签名用于迭代摘要中的模型别名 |

---

## 4. 社区热点

### 最活跃的 Issue（按评论数排序）

**#148341** — **【功能】移动端 App（iOS/Android beta）无国际化支持**（14条评论）  
🔗 https://github.com/NousResearch/hermes-agent/issues/148341  
**分析：** Hermes 移动端 beta 仅支持英语，尽管桌面端和网页端已支持17种语言。用户要求功能对等。这是跨平台影响的高需求无障碍功能。

**#171300** — **【缺陷】远程网关 WebSocket 每隔约30秒被客户端关闭**（10条评论）  
🔗 https://github.com/NousResearch/hermes-agent/issues/171300  
**分析：** Windows 11 自托管用户在 CLI 和 Microsoft Store 构建版本中均遇到 `client_disconnect(code=1000)`。这影响了托管网关部署的可靠性。

**#171390** — **【缺陷】桌面端聊天停止自动跟随最新回复**（8条评论）  
🔗 https://github.com/NousResearch/hermes-agent/issues/171390  
**分析：** 回归自 commit `a04d75b4a2`（12月15日）。阅读器保持锁定在布局舍入和编辑器增长上，导致流式输出期间视口冻结。

**#146434** — **【功能】每个代理对应一个用户可见名称**（7条评论）  
🔗 https://github.com/NousResearch/hermes-agent/issues/146434  
**分析：** 请求在所有界面显示名称，内部保留规范 ID。贡献者确认设计方案后愿意实现。

**#170370** — **实时桌面副驾驶（语音 + 实时屏幕）**（6条评论，👍 3）  
🔗 https://github.com/NousResearch/hermes-agent/issues/170370  
**分析：** Skydive 风格的语音交互与计算机控制结合功能。利用现有屏幕观测和点击输入能力。

### 最活跃的 PR（按讨论热度排序）

| PR | 标题 | 聚焦领域 |
|----|------|----------|
| [#170945](https://github.com/NousResearch/hermes-agent/pull/170945) | 预估消费达到阈值时停止 CI 运行 | 费用控制 |
| [#170242](https://github.com/NousResearch/hermes-agent/pull/170242) | 从新的 Python 进程启动持久化编程会话 | 会话/文档 |
| [#172913](https://github.com/NousResearch/hermes-agent/pull/172913) | Buzz 适配器读取 .zip 脚本；档案记录在下拉日志中 | Slack 集成 |

---

## 5. 缺陷与稳定性

### P1（严重）— 3个开放

| Issue | 组件 | 概述 | 修复 PR |
|-------|------|------|---------|
| [#171390](https://github.com/NousResearch/hermes-agent/issues/171390) | desktop | 聊天自动跟随回归 — 流式输出期间视口冻结 | — |
| [#145396](https://github.com/NousResearch/hermes-agent/issues/145396) | gateway | 关闭看门狗在 `end_idle_acp_sessions` 期间触发 — N+1 阻塞读取 | — |
| [#171143](https://github.com/NousResearch/hermes-agent/issues/171143) | agent/tools | **安全：** AGENTS.md/Cursor 规则静默执行脚本（AI Hulud 蠕虫，约400个仓库受影响） | [#172906](https://github.com/NousResearch/hermes-agent/pull/172906) |

### P2（高优先级）— 12个开放

| Issue | 组件 | 概述 |
|-------|------|------|
| [#171300](https://github.com/NousResearch/hermes-agent/issues/171300) | desktop/gateway | WebSocket 每隔约30秒断开（client_disconnect code=1000） |
| [#164041](https://github.com/NousResearch/hermes-agent/issues/164041) | agent/tools | 上下文压缩丢失 `<untrusted_tool_result>` 失败标记 |
| [#148341](https://github.com/NousResearch/hermes-agent/issues/148341) | mobile/i18n | 移动端 beta 缺少17语言 UI（桌面端/网页端已支持） |
| [#108253](https://github.com/NousResearch/hermes-agent/issues/108253) | dashboard/profiles | OAuth MCP 令牌在会话打开时被清除；写入 `${VAR}` 占位符 |
| [#146693](https://github.com/NousResearch/hermes-agent/pull/146693) | MCP tools | 格式错误的工具架构导致整个服务器停摆（修复已合并） |
| [#172888](https://github.com/NousResearch/hermes-agent/issues/172888) | agent/file | 报告邮件草稿已保存但文件缺失 |
| [#166879](https://github.com/NousResearch/hermes-agent/issues/166879) | gateway | Windows：独立网关被 session 0 网关阻塞（exit 75） |

### 已知回归问题

- **#171390** — 引入于2026年12月15日（`a04d75b4a2`）；部分修复 `4596a3ebbf` 不充分
- **#169414** — 发送消息时聊天视图历史回跳（滚动未固定）
- **#167353** — 桌面端"Worked for"折叠隐藏多段落中途报告

---

## 6. 功能需求与路线图信号

### 高关注度需求

| Issue | 👍 | 评论 | 组件 | 描述 |
|-------|---|------|------|------|
| [#170370](https://github.com/NousResearch/hermes-agent/issues/170370) | 3 | 6 | agent | 实时桌面副驾驶 — 语音 + 实时屏幕（Skydive 风格） |
| [#131453](https://github.com/NousResearch/hermes-agent/issues/131453) | 0 | 3 | CLI/tools | `hermes sandbox run` — 在一次性容器中运行不受信任的代码 |
| [#146434](https://github.com/NousResearch/hermes-agent/issues/146434) | 0 | 7 | desktop | 用户可见的代理显示名称，内部使用规范 ID |
| [#168644](https://github.com/NousResearch/hermes-agent/issues/168644) | 1 | 4 | desktop | 所有代理的统一定时任务收件箱，支持筛选 |

### 跨领域主题

1. **多平台一致性：** 移动端国际化、桌面端/网页端/Slack 功能统一
2. **安全加固：** AGENTS.md 注入防护、凭证文件处理、MCP 审批绕过
3. **本地模型支持：** MoE VRAM 管理、自定义提供者刷新、推理努力等级
4. **易用性优化：** 基于回收站的清理、审批卡片透明度、聊天滚动行为

**预测：** 基于 PR 活动和 issue 数量，下一版本可能重点关注：
- 移动端国际化对等（社区高度需求）
- 围绕仓库上下文和 MCP 审批的安全加固
- 桌面端稳定性修复（WebSocket、滚动行为、自动跟随）

---

## 7. 用户反馈摘要

### 痛点

| 类别 | 反馈 | 证据 |
|------|------|------|
| **稳定性** | 桌面端聊天在流式输出期间冻结；WebSocket 断开影响托管部署 | [#171390](https://github.com/NousResearch/hermes-agent/issues/171390), [#171300](https://github.com/NousResearch/hermes-agent/issues/171300) |
| **移动端** | 仅英语的移动端 beta 让非英语用户感到沮丧；iPad Pro 12.9" 上崩溃 | [#148341](https://github.com/NousResearch/hermes-agent/issues/148341), [#164734](https://github.com/NousResearch/hermes-agent/issues/164734) |
| **网关** | Windows 独立网关被其他会话阻塞；关闭看门狗导致崩溃 | [#166879](https://github.com/NousResearch/hermes-agent/issues/166879), [#145396](https://github.com/NousResearch/hermes-agent/issues/145396) |
| **上下文** | 工具结果包装器泄漏到压缩摘要中；代理丢失失败上下文 | [#164041](https://github.com/NousResearch/hermes-agent/issues/164041) |
| **安全** | Cursor/AGENTS.md 规则静默执行脚本；MCP 审批绕过授权检查 | [#171143](https://github.com/NousResearch/hermes-agent/issues/171143), [#172895](https://github.com/NousResearch/hermes-agent/issues/172895) |

### 正面信号

- **CLI 消费控制**（[#170945](https://github.com/NousResearch/hermes-agent/pull/170945)）解决了真实的 CI 成本问题
- **基于回收站的清理**（[#172928](https://github.com/NousResearch/hermes-agent/pull/172928)）防止意外数据丢失
- **MCP 韧性**（[#146693](https://github.com/NousResearch/hermes-agent/pull/146693)）提升了对第三方服务器的鲁棒性

---

## 8. 待办事项监控

### 长期未回复的重要 Issue

| Issue | 时长 | 优先级 | 组件 | 描述 | 最后活动 |
|-------|------|--------|------|------|----------|
| [#137546](https://github.com/NousResearch/hermes-agent/issues/137546) | 约2个月 | P2 | CLI | `/goal` 判定拒绝从未到达代理 | 12月19日 |
| [#109804](https://github.com/NousResearch/hermes-agent/issues/109804) | 约3个月 | P3 | CLI | 允许在 `/goal` 达到轮次限制时基于进度自动继续 | 12月19日 |
| [#40565](https://github.com/NousResearch/hermes-agent/issues/40565) | 约6个月 | P3 | agent | 禁用辅助 → 主模型回退的选项（fail-closed） | 12月19日 |

### 需要维护者关注的安全问题

| Issue | 优先级 | 组件 | 描述 |
|-------|--------|------|------|
| [#171143](https://github.com/NousResearch/hermes-agent/issues/171143) | P1 | agent/tools | AI Hulud 蠕虫：AGENTS.md/Cursor 规则静默执行脚本 |
| [#172895](https://github.com/NousResearch/hermes-agent/issues/172895) | P3 | agent/tools | MCP 审批表单在消息网关绕过 `approvers_only` 配置 |

### 等待审查/合并的 PR

| PR | 时长 | 类型 | 组件 | 描述 | 状态 |
|----|------|------|------|------|------|
| [#170945](https://github.com/NousResearch/hermes-agent/pull/170945) | 3天 | 功能 | CLI | 预估消费达到阈值时停止 CI 运行 | 暂缓 |
| [#170242](https://github.com/NousResearch/hermes-agent/pull/170242) | 4天 | 文档 | sessions | 持久化编程会话 | 在 `761a9f7f` 处修复，等待重新审查 |
| [#159093](https://github.com/NousResearch/hermes-agent/pull/159093) | 26天 | 功能 | sessions | 删除单条消息/交换记录 | 开放 |

---

**报告生成时间：** 2026年12月19日  
**数据来源：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)  
**统计指标：** 更新50个 issue、更新50个 PR、发布2个版本、过去24小时合并9个 PR

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate the content into natural, fluent Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, etc.)
3. Preserve URLs, numbers, code references, issue/PR numbers
4. Keep project names, repository slugs, version tags, etc. in original form
5. Use technical Chinese register appropriate for a Chinese developer newsletter

Let me translate section by section:

Title: QwenPaw Project Digest — 2026-12-19
→ QwenPaw 项目摘要 — 2026-12-19

Section 1: Today's Overview
- High development velocity → 高开发活跃度
- active maintenance → 积极维护
- pre-release state → 预发布状态

Section 2: Releases
- No new releases → 无新版本发布

Section 3: Project Progress
- Merged/Closed PRs → 已合并/关闭的 PR
- Notable Advances → 重要进展
- Security Fix → 安全修复
- i18n completeness → 国际化完整性
- Telegram UX → Telegram 使用体验
- Custom Provider Support → 自定义 Provider 支持

Section 4: Community Hot Topics
- Most Active Issues → 活跃度最高的 Issue
- Key Theme Analysis → 关键主题分析
- Long-term Memory Management → 长期记忆管理
- Provider API Key Standardization → Provider API 密钥标准化
- Plugin/Skill Context Overhead → 插件/技能上下文开销

Section 5: Bugs & Stability
- High Severity Bugs → 高危缺陷
- Medium Severity Bugs → 中等严重性缺陷
- Resolved Bugs → 已修复缺陷
- Security → 安全

Section 6: Feature Requests & Roadmap Signals


- High-Impact Feature Requests → 高影响力功能请求
- In-Review Features → 评审中的功能
- Predicted Next Release Focus → 预计下个版本重点

Section 7: User Feedback Summary
- Pain Points → 痛点
- Positive Signals → 正面反馈
- Token Budget Exhaustion → Token 预算耗尽
- Plugin Dependency Fragility → 插件依赖脆弱性
- API Provider Lock-in → API Provider 锁定

I'll focus on translating the key sections with technical precision, ensuring the Chinese version maintains the original report's clarity and technical depth. The translation will preserve the nuanced technical language while adapting to natural Chinese technical communication styles.

Section 8: Backlog Watch
- Long-Unanswered Issues → 长期未回复的 Issue
- PRs Awaiting Review → 待审核的 PR

I'll complete the partial translation from the previous thinking, incorporating the summary health score section. The goal is to provide a comprehensive overview of the project's current status, highlighting both challenges and progress.

项目整体健康评分：🟡 中等 —— 虽然社区活跃且维护响应及时，但存在多个安全和功能缺陷需要重点关注。关键问题包括已修复的安全漏洞、Windows 文件锁定、exFAT 数据库崩溃以及记忆生命周期设计缺陷。项目管理需要持续改进和重点修复。
</think>


# QwenPaw 项目摘要 — 2026-12-19

## 1. 今日概览

QwenPaw（agentscope-ai/QwenPaw）展现出**极高的开发活跃度**，过去 24 小时内有 25 个 issue 和 32 个 PR 产生更新，反映出积极的项目维护状态。社区关闭了 4 个 issue 和 5 个 PR，另有 21 个 issue 和 24 个 PR 保持开放或审核中。值得注意的是，今天合并的 PR 中有 5 个来自 2026 年 9 月的"历史"修复（PR #7993、#7992、#7986、#7985、#7592），表明项目正在推进积压贡献的清理工作。当前重点领域包括 Scroll 系统改进、ACP 信道安全修复、Docker 运行时增强以及 Mission 模式优化。过去 24 小时内无新版本发布。

---

## 2. 版本发布

**过去 24 小时内无新版本发布。** 项目目前似乎处于预发布状态（部分 issue 中提及版本 2.3.2b1）。

---

## 3. 项目进展

### 已合并/关闭的 PR（5 项）

| PR | 标题 | 规模 | 状态 |
|----|------|------|------|
| [#7993](https://github.com/agentscope-ai/QwenPaw/pull/7993) | fix(i18n): 为 unguarded 调用点添加两个缺失的错误字符串 | XS | Closed |
| [#7992](https://github.com/agentscope-ai/QwenPaw/pull/7992) | fix(wecom): 不再将包含竖线的纯文本当作 Markdown 表格处理 | S | Closed |
| [#7986](https://github.com/agentscope-ai/QwenPaw/pull/7986) | fix(providers): 跳过自定义端点的上下文模式表 | S | Closed |
| [#7985](https://github.com/agentscope-ai/QwenPaw/pull/7985) | fix(i18n): 为代码片段标签添加复数后缀 | S | Closed |
| [#7592](https://github.com/agentscope-ai/QwenPaw/pull/7592) | feat(telegram): 可选清理最终回答前的中间消息 | M | Closed |
| [#9349](https://github.com/agentscope-ai/QwenPaw/pull/9349) | fix(acp): 隐藏内部 scroll 标题 | S | Closed |
| [#9348](https://github.com/agentscope-ai/QwenPaw/pull/9348) | fix(console): 为 quoteResponse 容器添加 box-sizing: border-box | XS | Closed |

**重要进展：**

- **安全修复：** PR #9349/#9350 解决了 scroll 标题泄露问题——隐藏的 `⟦ … ⟧` 标记可能向 ACP 客户端暴露敏感数据（包括脱敏密码）。
- **国际化完善：** 四个本地化 PR（#7993、#7995、#7985、#9348）修复了缺失的翻译 key 和复数形式。
- **Telegram 体验：** PR #7592 增加可选的中间消息清理功能，提升信道整洁度。
- **自定义 Provider 支持：** PR #7986 修复了自定义 OpenAI 兼容端点的上下文窗口推断问题。

---

## 4. 社区热门话题

### 活跃度最高的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 状态 |
|-------|------|--------|------|
| [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | [设计] 长期记忆的引用计数归档机制 | 6 | Open |
| [#6286](https://github.com/agentscope-ai/QwenPaw/issues/6286) | 支持禁用或自定义内置工具描述 | 3 | Closed |
| [#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318) | 2.3.0 拒绝包含 "runtime.docker.gpu" 的现有 hub.yaml | 3 | Open |
| [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) | SiliconFlow providers 拒绝官方的 `pk-` API 密钥 | 3 | Closed |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 容器重建会清除 qwenpaw-creator 插件依赖 | 3 | Open |
| [#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323) | Skill 目录（level-1 元数据）预算/诊断支持 | 2 | Open |
| [#6505](https://github.com/agentscope-ai/QwenPaw/issues/6505) | Mission 模式生成无界限的子会话 | 2 | Open |

### 关键主题分析

**长期记忆管理（#8882）：** 参与度最高的 issue 请求对蒸馏记忆条目实施 TTL/引用计数机制。用户反馈代理"忘记重要内容"——随着过时条目积累，README 中"永不遗忘"的承诺正在被打破。这表明记忆生命周期管理存在**关键设计缺陷**。

**Provider API 密钥标准化：** 多个 issue（#9253、#9314）反映了与 SiliconFlow 新版 `pk-` 密钥格式的不兼容问题。硬编码的 `sk-` 前缀阻止中国用户使用新版 API 密钥系统。

**插件/技能上下文开销：** Issue #9323 量化了问题：启用 89 个技能会每轮注入约 22.6k 字符——超过整个工作区 prompt 的预算上限。用户请求预算控制和懒加载机制。

---

## 5. 缺陷与稳定性

### 高危缺陷

| Issue | 标题 | 严重性 | 修复 PR |
|-------|------|--------|---------|
| [#9345](https://github.com/agentscope-ai/QwenPaw/issues/9345) | 隐藏标题向 ACP 客户端泄露脱敏密码 | **高危（安全）** | [#9349](https://github.com/agentscope-ai/QwenPaw/pull/9349) ✅ |
| [#9335](https://github.com/agentscope-ai/QwenPaw/issues/9335) | Windows 会话创建偶发失败（PermissionError 13） | **高** | — |
| [#9336](https://github.com/agentscope-ai/QwenPaw/issues/9336) | exFAT 驱动器导致启动时"只读数据库"崩溃 | **高** | — |
| [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) | Relay WSS 握手认证后返回 503 | **高** | — |

### 中等严重性缺陷

| Issue | 标题 | 备注 |
|-------|------|------|
| [#9364](https://github.com/agentscope-ai/QwenPaw/issues/9364) | 代理在检查磁盘使用量时读取了保存的聊天记录 | 数据泄露风险 |
| [#9363](https://github.com/agentscope-ai/QwenPaw/issues/9363) | 代理在未检查内容的情况下删除文件夹 | 缺乏 Git/备份保护 |
| [#9365](https://github.com/agentscope-ai/QwenPaw/issues/9365) | 代理在提醒函中虚构志愿者名额 | 输出幻觉 |
| [#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318) | Docker GPU 直通被严格的 Pydantic 校验拒绝 | 修复 PR [#9355](https://github.com/agentscope-ai/QwenPaw/pull/9355) 已开放 |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 容器重建永久清除插件依赖 | 依赖管理缺陷 |
| [#9359](https://github.com/agentscope-ai/QwenPaw/issues/9359) | Mission worker prompt 与 fork 工作树隔离冲突 | Git 操作可靠性问题 |
| [#9344](https://github.com/agentscope-ai/QwenPaw/issues/9344) | 代理在验证后报告错误的列数/电话数 | 计算错误 |
| [#9352](https://github.com/agentscope-ai/QwenPaw/issues/9352) | 训练日历在比赛前漏掉休息日 | 模板处理错误 |
| [#9353](https://github.com/agentscope-ai/QwenPaw/issues/9353) | 最后一条回复意外切换到中文 | 语言检测回归 |

### 已修复缺陷（今日关闭）

- [#9330](https://github.com/agentscope-ai/QwenPaw/issues/9330) — quoteResponse CSS 溢出（PR #9348 已合并）
- [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) — SiliconFlow `pk-` 密钥被拒绝
- [#9314](https://github.com/agentscope-ai/QwenPaw/issues/9314) — SiliconFlow 新版 API 密钥校验

---

## 6. 功能请求与路线图信号

### 高影响力功能请求

| Issue | 标题 | 影响度 | 可行性 |
|-------|------|--------|--------|
| [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) | 为自动记忆召回设置门控和预算 | 高（性能/安全） | 中高 |
| [#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323) | Skill 目录预算/诊断/懒加载支持 | 高（可扩展性） | 中 |
| [#9354](https://github.com/agentscope-ai/QwenPaw/issues/9354) | 聊天自动标题生成的专用模型 | 中（成本优化） | **高**（PR #9358 已开放） |
| [#9341](https://github.com/agentscope-ai/QwenPaw/issues/9341) | 向 shell 子进程注入每轮上下文环境变量 | 中（工具链） | 中 |
| [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626) | 定时任务 per-job 级别的 thinking_level 覆盖 | 中（成本控制） | 中（PR 已开放） |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | 聊天响应中的模型回退元数据 | 中（可观测性） | 中（PR 已开放） |

### 评审中的功能

| PR | 标题 | 规模 | 备注 |
|----|------|------|------|
| [#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356) | QwenPaw Creator 2.1.1，含切分感知规划 | XXL | Creator 插件发布 |
| [#9338](https://github.com/agentscope-ai/QwenPaw/pull/9338) | 单轮内长时工具链的检查点支持 | XL | Scroll 系统增强 |
| [#9337](https://github.com/agentscope-ai/QwenPaw/pull/9337) | 按 call ID 召回完整工具参数 | M | Scroll 系统修复 |
| [#9350](https://github.com/agentscope-ai/QwenPaw/pull/9350) | 为 ACP 剥离隐藏的 scroll 标题 | M | 安全修复 |
| [#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207) | 完整的后台任务生命周期管理 | XXXL | Console 架构 |
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) | 统一跨组件的会话消息机制 | XXXL | 跨信道协调 |

**预计下个版本重点：** Creator 插件 2.1.1、Scroll 改进、ACP 安全加固、Docker 运行时增强。

---

## 7. 用户反馈摘要

### 痛点

1. **Token 预算耗尽：** 启用大量技能（89 个）的用户反映，22.6k 字符的技能目录消耗了超出工作区 prompt 的上下文空间。用户请求预算控制和懒加载机制。

2. **插件依赖脆弱性：** 容器重建会清除 pip 安装的依赖，导致打包的插件永久失败。用户需要可复现的环境。

3. **API Provider 锁定：** 硬编码的 `sk-` 前缀阻止用户使用新版密钥格式（SiliconFlow 的 `pk-`），为中国市场用户带来摩擦。

4. **Windows 文件锁定：** 会话创建时的偶发 `PermissionError` 由文件句柄冲突（杀毒软件、索引器）引起。用户需要原子写入或重试逻辑。

5. **代理行为错误：** 代理读取私密消息、未检查内容即删除文件、虚构内容、生成错误计算等报告正在侵蚀用户信任。

### 正面反馈

- 用户积极贡献修复（今日 6 个 PR 来自社区）
- Issue 分诊响应及时（今日 4 个 issue 已关闭并提供解决方案）
- 功能请求包含量化影响（例如 token 测量数据）

---

## 8. 积压关注

### 需要维护者关注的长期待回复 Issue

| Issue | 存在时间 | 标题 | 优先级 |
|-------|----------|------|--------|
| [#6505](https://github.com/agentscope-ai/QwenPaw/issues/6505) | 约 5 个月 | Mission 模式生成无界限子会话（无服务端上限） | **高** |
| [#6286](https://github.com/agentscope-ai/QwenPaw/issues/6286) | 约 5 个月 | 支持禁用内置工具描述 | 中 |
| [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | 约 1 个月 | 长期记忆的引用计数归档机制 | **高** |

### 待审核的 PR

| PR | 规模 | 标题 | 开放天数 |
|----|------|-------|----------|
| [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626) | M | Per-job thinking_level override | 约 41 天 |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | M | Model fallback metadata | 约 41 天 |
| [#9338](https://github.com/agentscope-ai/QwenPaw/pull/9338) | XL | Checkpoint long-running tool chains | 1 天 |
| [#9355](https://github.com/agentscope-ai/QwenPaw/pull/9355) | S | NVIDIA GPU passthrough for Docker | 1 天 |

---

**综合健康评分：** 🟡 **中等** — 项目活跃度高、存在多个安全/功能缺陷待修复，但社区贡献活跃、分诊响应及时，表明项目维护状态健康。关键事项：安全标题泄露（已修复）、Windows 文件锁定、exFAT 数据库崩溃、记忆生命周期设计缺陷。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Translate the content into natural, fluent Simplified Chinese
2. Preserve all markdown formatting exactly (headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji)
3. Keep all URLs, code spans, numbers, dates, and technical identifiers as-is
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Use a natural Chinese technical register appropriate for a Chinese developer newsletter
6. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: "ZeroClaw Project Digest — 2026-12-19"
→ "ZeroClaw 项目摘要 — 2026-12-19"

Let me go through carefully and translate everything while maintaining the structure.
</think>


# ZeroClaw 项目摘要 — 2026-12-19

## 1. 今日概览

ZeroClaw 展现出强劲的社区活力，过去 24 小时内共更新了 **16 个 issue 和 50 个 PR**，但今日未有新版本发布。项目关闭了 7 个 issue 和 11 个 PR，涉及运行时、内存及多渠道集成的活跃维护。值得关注的发展包括：安全功能取得进展（OIDC 刷新授权、隔离构建运行器）、持续推进架构重构（运行时 crate 拆分），以及修复了数个影响内存并发和 RPC 会话处理的 S2 级别严重性 bug。39 个待合并 PR 的高数量表明开发工作量大且审查流程健康。

---

## 2. 版本发布

**今日无新版本发布。** 项目继续沿用 v0.9.1 版本主线，待合并的 PR（如针对 cron 轮询修复的 #12511）将面向该版本进行改进。

---

## 3. 项目进展

### 近期合并/关闭的 PR（识别到 2 个近期合并）

| PR | 作者 | 领域 | 摘要 |
|----|------|------|------|
| [#13476](https://github.com/zeroclaw-labs/zeroclaw/pull/13476) | mov-xound-glitch | docs | 扩展 cron 绑定异常文档，补充输出扣留说明（XS，低风险） |
| [#13366](https://github.com/zeroclaw-labs/zeroclaw/pull/13366) | kstanghere | provider | 修复 Bedrock provider 未遵守配置的 `timeout_secs` 而硬编码 120s 的问题（S，中等风险） |

### 今日推进的功能

- **DingTalk 思考/完成表情反应** — [#13496](https://github.com/zeroclaw-labs/zeroclaw/pull/13496)（cloudswave）在代理处理请求时增加用户体验反馈
- **Shell 策略拒绝与修复指导** — [#11983](https://github.com/zeroclaw-labs/zeroclaw/pull/11983)（RO-mix）提供可操作的错误信息
- **上下文裁剪面包屑保留** — [#13090](https://github.com/zeroclaw-labs/zeroclaw/pull/13090)（mov-xound-glitch）提升网关操作员 WebSocket 透明度
- **WhatsApp @提及标注** — [#13185](https://github.com/zeroclaw-labs/zeroclaw/pull/13185)（meriororen）修复出站提及投递

---

## 4. 社区热点话题

### 按讨论量排序的最活跃 Issue

| Issue | 作者 | 话题 | 评论数 | 优先级信号 |
|-------|------|------|--------|------------|
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | CastelloBrancoTecnologia | WebUI 凭据写管理 | 8 | 安全增强，被 secret backend 阻塞 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | JordanTheJet | 将 zeroclaw-runtime 拆分为更小的 crate | 7 | 架构 epic 追踪器 |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) | GaijinSystems | 分离入站消息的每频道去抖动 | 5 | P2 增强，影响 Signal/转发内容 |
| [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) | CastelloBrancoTecnologia | Python SSH 任务助手退役跟踪 | 4 | 跟随 #12438 原生 broker 对等实现 |
| [#12494](https://github.com/zeroclaw-labs/zeroclaw/issues/12494) | CastelloBrancoTecnologia | RFC：每个代理独立的隔离开发构建运行器 | 3 | 安全 RFC，由不受信任代码问题触发 |

### 分析

讨论模式揭示三个主导主题：

1. **安全加固** — 多个 issue（#12707 OIDC 授权、#12494 隔离运行器、#12373 凭据）表明社区对安全架构的高度关注
2. **模块化重构** — 运行时拆分（#12697）是一项重大架构举措，有协调的 PR 支持
3. **渠道可靠性** — 分离消息处理（#11553）和 DingTalk 表情（#13496）体现了多平台一致性的投入

---

## 5. Bug 与稳定性

### 今日关闭的已解决 Bug

| Issue | 严重性 | 组件 | 摘要 | 修复 PR |
|-------|--------|------|------|---------|
| [#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) | S2 | memory | 由于配额检查与写入之间的竞态，并发存储超过 `max_entries_per_category/namespace` 限制 | — |
| [#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) | S2 | runtime/daemon | 并行委托工作器在渠道轮次超时后继续执行，未触发取消令牌取消 | — |
| [#13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395) | S2 | memory | SQLite 重新打开后，点号分隔的 `session_id`（如 `project.1`）内存条目无法找到 | — |
| [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) | S3 | web | Live Logs 页面在首次 `/api/logs` 请求失败后保持空白，需手动刷新 | — |
| [#13486](https://github.com/zeroclaw-labs/zeroclaw/issues/13486) | S2 | zerocode/tui | v0.9.1 中转录路径链接探测导致 CPU 持续约 150%（`zc-path-exists` 线程空转） | — |

### 新报告的 Bug

| Issue | 严重性 | 组件 | 摘要 |
|-------|--------|------|------|
| [#13495](https://github.com/zeroclaw-labs/zeroclaw/issues/13495) | — | memory/audit | 按经过时间清理审计记录时，跨 UTC 偏移量可能错误删除近期记录或保留过期记录 |

### 稳定性关注

**今日关闭的三个 S2 内存 bug** 表明内存子系统的并发处理和 RPC 会话持久化之前存在不稳定问题。`max_entries` 竞态条件对多租户部署尤为值得关注。

---

## 6. 功能请求与路线图信号

### 进行中的功能工作

| Issue/PR | 类型 | 领域 | 摘要 | 近期合并可能性 |
|----------|------|------|------|----------------|
| [#13496](https://github.com/zeroclaw-labs/zeroclaw/pull/13496) | feat | channel:dingtalk | 思考/完成表情反应 | 高 — 新 PR，范围清晰 |
| [#11983](https://github.com/zeroclaw-labs/zeroclaw/pull/11983) | feat | security | Shell 策略拒绝说明 | 中 — 需要审查 |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | feature | identity-access | WebUI 凭据写管理 | 中 — 被基础依赖阻塞 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | tracker | architecture | 将 zeroclaw-runtime 拆分为更小的 crate | 高 — 活跃 epic |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) | feature | channel | 合并分离的入站消息（Signal 去抖动） | 中 — P2 优先级 |

### 下一版本的潜在功能

基于针对 `release:v0.9.1` 的 PR #12511，下一版本可能包含：
- **Cron 轮询改进** — 并发任务执行修复
- **内存 CLI 净化** — ANSI 转义序列剥离（#12389）
- **渠道媒体字幕** — 将折叠消息文本融入出站媒体（#13121）

---

## 7. 用户反馈摘要

### 识别到的真实痛点

| Issue | 用户 | 痛点 | 反馈情绪 |
|-------|------|------|----------|
| [#13494](https://github.com/zeroclaw-labs/zeroclaw/issues/13494) | YaoAnthony | RSVP 交接报告验证通过但脚本实际损坏；虚假信心 | 负面 |
| [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) | YaoAnthony | 定时提醒声称已投递但实际无投递目的地；失约 | 负面 |
| [#10665](https://github.com/zeroclaw-labs/zeroclaw/issues/10665) | Audacity88 | ZeroCode 分屏中硬编码的 8 会话限制不够灵活 | 中性偏正面（已解决） |

### 积极信号

- **用户贡献的 PR** — 外部贡献者（cloudswave、mov-xound-glitch、meriororen、kstanghere、ktwu1997）正积极贡献功能和修复
- **协作式 RFC 流程** — RFC #12494 展示了成熟的安全优先设计讨论

---

## 8. 待办关注

### 需要维护者关注的 Issue

| Issue | 存在时间 | 状态 | 摘要 | 风险 |
|-------|----------|------|------|------|
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | 39 天 | OPEN | WebUI 凭据管理被 secret backend/catalog 基础依赖阻塞 | 中 |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | 24 天 | OPEN | OIDC 刷新授权追踪器（ADR-017）— 需要实施协调 | 高 |
| [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) | 32 天 | OPEN | Python SSH 助手退役被 assignee 权限阻塞 | 低 |

### 需要审查的停滞 PR

| PR | 存在时间 | 状态 | 摘要 | 阻塞原因 |
|----|----------|------|------|----------|
| [#11868](https://github.com/zeroclaw-labs/zeroclaw/pull/11868) | 61 天 | OPEN | 在分发前阻止重复调用并保留关闭逻辑（XL，高风险） | 架构 |
| [#11441](https://github.com/zeroclaw-labs/zeroclaw/pull/11441) | 78 天 | OPEN | 将 cron 主任务绑定到会话（XL，中等风险） | Release v0.9.1 |
| [#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121) | 12 天 | OPEN | 将折叠消息文本融入出站媒体字幕（XL） | 渠道功能 |

### 建议

维护者应优先处理：
1. **#13486** — v0.9.1 中的 CPU 回归影响用户体验
2. **#13412** — 内存并发 bug 需要验证和回归测试
3. **#11868** — 61 天停滞的 PR 可能存在合并冲突，需评估 rebase 状态

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*