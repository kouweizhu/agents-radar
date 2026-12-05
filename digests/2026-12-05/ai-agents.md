# OpenClaw 生态日报 2026-12-05

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-05 03:47 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Keep issue/PR references like #12345 and their link text as-is
6. Use natural technical Chinese - the register of a Chinese developer newsletter

Let me translate this carefully section by section, maintaining all formatting and technical accuracy.

Key terms to translate consistently:
- "Overview" - 概览
- "Releases" - 发布版本
- "Key Changes" - 关键变更
- "Project Progress" - 项目进展
- "Community Hot Topics" - 社区热点话题
- "Most Active Issues" - 最活跃的议题
- "Bugs & Stability" - Bug 与稳定性
- "Feature Requests & Roadmap Signals" - 功能请求与路线图信号
- "User Feedback Summary" - 用户反馈摘要
- "Pain Points Reported" - 痛点反馈
- "Positive Feedback Indicators" - 正面反馈指标
- "Dissatisfaction Themes" - 不满意主题
- "Backlog Watch" - 积压事项关注
- "Long-Unanswered Critical Issues" - 长期未回复的关键问题
- "Issues Needing Maintainer Review" - 需要维护者审查的问题
- "Stale Issues at Risk of Closure" - 可能被关闭的陈旧问题
- "Critical" - 严重
- "High Priority" - 高优先级
- "Regression" - 回归问题


- "Bug" - Bug
- "Feature Request" - 功能请求
- "Security" - 安全
- "Performance" - 性能
- "Data Loss" - 数据丢失
- "Crash Loop" - 崩溃循环
- "UX Release Blocker" - UX 发布阻断
- "Session State" - 会话状态
- "Message Loss" - 消息丢失
- "Merged/Closed PRs Today" - 今日合并/关闭的 PR
- "Active PRs Ready for Review" - 待审查的活跃 PR
- "Notable Advancements" - 值得注意的进展

现在可以开始翻译。
</think>


# OpenClaw 项目日报 — 2026-12-05

## 1. 今日概览

OpenClaw 在过去 24 小时内展现出强劲的开发活力，共更新了 500 条 issues 和 500 条 PRs，其中关闭了 237 条 issues，合并/关闭了 323 条 pull requests。今日发布了两个新版本——稳定版 v2026.12.3（改进了插件安装安全性）和 beta 版 v2026.12.6-beta.1（引入了会话共享功能并重新设计了 iPhone 端控件）。社区参与活跃，30+ 条 PR 等待 review，多个高严重性 Bug 正在积极调查，特别是 SQLite 损坏、内存占用和 Windows 稳定性相关问题。项目健康状态良好，合并活动稳定，issue 分流响应及时。

## 2. 发布版本

### v2026.12.3（稳定版）
**发布日期：** 2026-12-03

**关键变更：**
- **插件安装安全性**：来自中断安装的插件在获得能力审批前无法加载 (#211376)
- **消息访问规则**：WhatsApp 和 Matrix 现在可以在允许列表没有可用条目时正确拒绝消息
- **发送方关联改进**：增强了拒绝消息场景下的发送方识别能力

**参考链接：** https://github.com/openclaw/openclaw/releases/tag/v2026.12.3

### v2026.12.6-beta.1（Beta 版）
**发布日期：** 2026-12-05

**关键变更：**
- **会话共享**：用户现在可以根据角色限制，邀请他人在单个会话中进行阅读、建议或发送操作
- **管理界面**：可通过 Control UI 和 iPhone 应用进行访问管理 (#204899, #204920, #210195, #210552, #210571)
- **iPhone UI 重构**：部分重新设计，改善移动端体验

**参考链接：** https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1

---

## 3. 项目进展

### 今日合并/关闭的 PRs

| PR | 标题 | 影响范围 |
|----|------|---------|
| [#212837](https://github.com/openclaw/openclaw/pull/212837) | 证书回滚后保持 Gateway 连接正常工作 | Gateway |
| [#212822](https://github.com/openclaw/openclaw/pull/212822) | 启动时读取打开的会话后即可搜索该会话 | Gateway |
| [#212773](https://github.com/openclaw/openclaw/pull/212773) | 在长消息深处显示聊天搜索匹配结果 | Web UI |
| [#212847](https://github.com/openclaw/openclaw/pull/212847) | 刷新 Control UI 语言包 | Web UI |
| [#212824](https://github.com/openclaw/openclaw/pull/212824) | 在模型请求前截断转录内容复制 | Performance |

### 待 Review 的活跃 PRs

| PR | 标题 | 优先级 | 关键影响 |
|----|------|--------|---------|
| [#212835](https://github.com/openclaw/openclaw/pull/212835) | 将私密命令输出隔离于无关对话轮次 | P1 | 安全, 消息丢失 |
| [#212403](https://github.com/openclaw/openclaw/pull/212403) | 让定时自动化任务使用 Agent 的凭证 | P1 | Auth Provider |
| [#212834](https://github.com/openclaw/openclaw/pull/212834) | 隔离 Worker 结果暂存区 | P1 | 安全 |
| [#212396](https://github.com/openclaw/openclaw/pull/212396) | 保存超过 PostgreSQL 搜索限制的会话备注 | P2 | 数据丢失, 消息丢失 |
| [#212391](https://github.com/openclaw/openclaw/pull/212391) | 在新版发布后完成首次切换到 dev | P2 | 会话状态 |
| [#212529](https://github.com/openclaw/openclaw/pull/212529) | 在句子中查找短 CJK 文本 | P2 | 会话状态 |

### 值得注意的进展

- **安全修复**：多条 PR 处理私密输出泄漏、证书处理和凭证委托问题
- **跨平台稳定性**：修复 Windows 定时任务、Discord 语音对话和证书回滚相关问题
- **性能优化**：转录内容复制优化和 CJK 文本搜索改进
- **依赖更新**：cross-spawn 更新至 7.1.2，解决了 3 个 Windows 安全漏洞

---

## 4. 社区热点话题

### 最活跃的 Issues

1. **[#207162](https://github.com/openclaw/openclaw/issues/207162)** — 运行中的 Gateway 下 SQLite WAL 侧边文件的 inode 被替换 → B 树损坏（23 条评论）
   - **严重程度：** P0，数据丢失，崩溃循环
   - **需求：** 需要生产环境事故分析，定位 Linux ext4 下 WAL 处理根本原因

2. **[#205007](https://github.com/openclaw/openclaw/issues/205007)** — 安全疑虑：涉及 Go 许可证的设备接管声明（20 条评论）
   - **严重程度：** P2，安全
   - **需求：** 安全评审，回应用户关于 BSD 许可证影响的担忧

3. **[#205456](https://github.com/openclaw/openclaw/issues/205456)** — 内存溯源将 MEMORY.md/USER.md 标记为不可信（19 条评论）
   - **严重程度：** P2，会话状态，安全
   - **需求：** 提供溯源标记后重新信任文件的清晰路径

4. **[#200224](https://github.com/openclaw/openclaw/issues/200224)** — Beta 版拒绝已停用的 agents.defaults.heartbeat 配置（19 条评论）
   - **严重程度：** P0，UX 发布阻断
   - **需求：** 为禁用心跳配置的用户提供迁移路径

5. **[#140010](https://github.com/openclaw/openclaw/issues/140010)** — Windows 休眠/唤醒导致 WebSocket 重连失败（18 条评论）
   - **严重程度：** P1，崩溃循环
   - **需求：** 休眠/唤醒后可靠的恢复机制

### 点赞最多的 Issues

| Issue | 标题 | 👍 点赞 | 类别 |
|-------|------|--------|------|
| [#151766](https://github.com/openclaw/openclaw/issues/151766) | 缺少德语召回意图模式 | 2 | 功能请求 |
| [#205456](https://github.com/openclaw/openclaw/issues/205456) | 溯源标记后重新信任 MEMORY.md | 1 | Bug |
| [#92473](https://github.com/openclaw/openclaw/issues/92473) | 模型回退通知泄漏到外部 | 1 | Bug |
| [#103067](https://github.com/openclaw/openclaw/issues/103067) | 集中化聊天会话命名 | 1 | 功能请求 |

### 互动最多的 PRs

| PR | 标题 | 状态 |
|----|------|------|
| [#212785](https://github.com/openclaw/openclaw/pull/212785) | 让 2026.9.9 的更新在更新程序持有 DB 时完成 | Ready for Review |
| [#212845](https://github.com/openclaw/openclaw/pull/212845) | 保持 Codex 沙箱命令跨轮次正常工作 | Ready for Review |
| [#212763](https://github.com/openclaw/openclaw/pull/212763) | 保持发布者检出的浅克隆 | Ready for Review |

---

## 5. Bug 与稳定性

### 严重（P0）待处理 Issues

| Issue | 标题 | 影响 | 更新时间 |
|-------|------|------|---------|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | Linux 上 SQLite WAL 损坏 | 数据丢失，崩溃循环 | 2026-12-04 |
| [#210913](https://github.com/openclaw/openclaw/issues/210913) | Google AI Ultra OAuth 被阻止（应用未验证） | UX 发布阻断 | 2026-12-04 |
| [#211931](https://github.com/openclaw/openclaw/issues/211931) | Control-UI 更新失败，npm 上无目标 | UX 发布阻断 | 2026-12-04 |
| [#207930](https://github.com/openclaw/openclaw/issues/207930) | 发布版 2026.12.1 缺少启动修复 #207500/#207502 | 崩溃循环 | 2026-12-04 |
| [#140085](https://github.com/openclaw/openclaw/issues/140085) | ask_user 工具从不向 Telegram 投递消息 | UX 发布阻断 | 2026-12-04 |

### 高优先级（P1）待处理 Issues

| Issue | 标题 | 影响 | 是否有修复 PR？ |
|-------|------|------|----------------|
| [#181432](https://github.com/openclaw/openclaw/issues/181432) | ARM64 Linux 上 RSS 内存约 1.9 GB | 崩溃循环 | 否 |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | Beta 版拒绝已停用的心跳配置 | UX 发布阻断 | 否 |
| [#140010](https://github.com/openclaw/openclaw/issues/140010) | Windows 休眠/唤醒后 WebSocket 卡死 | 崩溃循环 | 否 |
| [#193028](https://github.com/openclaw/openclaw/issues/193028) | Gateway OOM 被杀（RSS 约 5.5 GiB） | 崩溃循环 | 否 |
| [#196820](https://github.com/openclaw/openclaw/issues/196820) | Control UI 在 100% CPU 下卡死（getAnimations 循环） | 回归问题 | 否 |
| [#140161](https://github.com/openclaw/openclaw/issues/140161) | Windows 定时任务冷启动挂起 5-7+ 分钟 | 崩溃循环 | 否 |

### 回归问题

| Issue | 标题 | 引入版本 | 状态 |
|-------|------|---------|------|
| [#196820](https://github.com/openclaw/openclaw/issues/196820) | Control UI CPU 循环 | 2026.11.2 | 待处理 |
| [#139468](https://github.com/openclaw/openclaw/issues/139468) | Norton 360 在启动时杀掉 gateway | 2026.9.1+ | 待处理 |
| [#192442](https://github.com/openclaw/openclaw/issues/192442) | 云端 Worker 轮次失败：运行时配置未就绪 | 2026.10.10 | 已关闭 |

### 更新/安装失败

今日新增两条更新失败报告：
- [#212040](https://github.com/openclaw/openclaw/issues/212040) — v2026.11.3 上 Package-doctor 失败
- [#210520](https://github.com/openclaw/openclaw/issues/210520) — v2026.12.1 上更新失败

---

## 6. 功能请求与路线图信号

### 社区关注的功能请求

| Issue | 标题 | 优先级 | 评论数 | 是否可能进入路线图？ |
|-------|------|--------|--------|-------------------|
| [#103067](https://github.com/openclaw/openclaw/issues/103067) | 集中化聊天会话命名 | P2 | 15 | 可能 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | 前台 WebChat 的强制检查点 | P2 | 14 | 考虑中 |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) | 一个模型多个策略别名 | P2 | 12 | 考虑中 |
| [#187972](https://github.com/openclaw/openclaw/issues/187972) | Codex 原生回放图像预算 | P1 | 7 | 可能 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram sendDice 支持 | P3 | 12 | 优先级较低 |
| [#189815](https://github.com/openclaw/openclaw/issues/189815) | WhatsApp 进度草稿 | P2 | 7 | 可能 |
| [#179685](https://github.com/openclaw/openclaw/issues/179685) | IMAP 持久化处理交接 | P2 | 11 | 考虑中 |

### 从近期发布版本中获得的信号

Beta 版（v2026.12.6-beta.1）重点强调**会话共享**和**移动端体验**，表明：
- 多用户协作功能是重点方向
- 移动端优先的 UI 改进正在进行
- 基于角色的访问控制增强正在开发中

---

## 7. 用户反馈摘要

### 痛点反馈

1. **更新可靠性**：用户反映在多个版本（2026.11.3、2026.12.1）上遇到更新失败，部分用户报告 Control-UI 触发的更新失败但 CLI 方式成功

2. **Windows 稳定性**：定时任务、休眠/唤醒行为和杀毒软件误报导致的 gateway 启动问题反复出现

3. **资源消耗**：大内存占用（基准 1.9 GB）在 ARM64 和资源受限环境下导致 OOM 被杀

4. **内存溯源**：v2026.11.10 后 MEMORY.md 和 USER.md 文件被标记为不可信，导致自动上下文失效

5. **会话恢复**：会话在工具结果往返完成前变为"Unknown"，特别是 Talk 实时对话中

### 正面反馈指标

- Beta 版中的会话共享功能获得积极响应
- UI 修复响应迅速（角色编辑、聊天搜索、光标命令）
- 安全问题得到及时处理（私密输出泄漏、语音工具策略）

### 不满意主题

- **陈旧 issue 处理**：多个标记为 `stale` 的 issue 仍未解决
- **Beta/稳定版渠道混淆**：心跳配置和插件降级问题
- **冷存储限制**：会话搜索无法触达归档的转录内容

---

## 8. 积压事项关注

### 长期未回复的关键问题

| Issue | 时长 | 标题 | 最近活动 |
|-------|------|------|---------|
| [#140010](https://github.com/openclaw/openclaw/issues/140010) | 约 90 天 | Windows 休眠/唤醒 WebSocket 失败 | 2026-12-04 |
| [#140161](https://github.com/openclaw/openclaw/issues/140161) | 约 90 天 | Windows 定时任务冷启动挂起 | 2026-12-04 |
| [#140085](https://github.com/openclaw/openclaw/issues/140085) | 约 90 天 | ask_user 工具从不向 Telegram 投递 | 2026-12-04 |
| [#138972](https://github.com/openclaw/openclaw/issues/138972) | 约 90 天 | Talk 实时对话工具结果前显示"Unknown session" | 2026-12-04 |
| [#139082](https://github.com/openclaw/openclaw/issues/139082) | 约 90 天 | 更新后重启健康检查假阴性 | 2026-12-04 |

### 需要维护者审查的问题（高优先级）

| Issue | 标签 | 标题 |
|-------|------|------|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | needs-maintainer-review, P0 | SQLite WAL 损坏 |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | needs-maintainer-review, P0 | 心跳配置回归 |
| [#181432](https://github.com/openclaw/openclaw/issues/181432) | needs-maintainer-review, P1 | 1.9 GB 内存消耗 |
| [#196505](https://github.com/openclaw/openclaw/issues/196505) | needs-maintainer-review, P2 | 内存索引因容量错误中止 |

### 可能被关闭的陈旧问题

| Issue | 变为陈旧日期 | 标题 |
|-------|-------------|------|
| [#92473](https://github.com/openclaw/openclaw/issues/92473) | 2026-06-12 | 模型回退通知泄漏到外部 |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | 2026-09-09 | Android 通知体验改进 |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) | 2026-09-17 | 活跃内存委托 |
| [#179685](https://github.com/openclaw/openclaw/issues/179685) | 2026-10-21 | IMAP 持久化处理 |

---

*生成日期：2026-12-05 | 数据来源：OpenClaw GitHub 仓库*

---

## 横向生态对比

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. Let me go through it carefully and translate it while maintaining the structure, technical terms, and natural Chinese technical register.

Key things to preserve:
- All headings
- All tables (including alignment rows)
- All lists
- Blockquotes
- Bold/italic formatting
- Horizontal rules
- Emoji
- URLs
- Code spans and code blocks
- Numbers and dates
- Project names, repo slugs, usernames, version tags
- Issue/PR references like #12345
- Technical terms

I need to write in natural technical Chinese, like a Chinese developer newsletter. Not literal word-for-word.

Let me translate section by section:

Title: Cross-Project Comparison Report — Personal AI Assistant & Agent Open-Source Ecosystem
翻译: 跨项目对比报告——个人AI助手与Agent开源生态

Date: 2026-12-05
保持不变

Section 1: Ecosystem Overview
生态系统总览

Content: The personal AI assistant and agent open-source ecosystem is **highly active and architecturally diverse** as of late 2026. Five projects dominate the landscape: OpenClaw, Hermes Agent, ZeroClaw, QwenPaw, and IronClaw. These projects collectively shipped **3 releases**, updated 588 issues and 636 PRs in a single 24-hour period, and are converging on shared concerns: security hardening (particularly around credential scoping and tool description sanitization), cross-platform stability on Windows, session management reliability, and CI/CD maturity. However, the ecosystem is **not uniform** — projects target fundamentally different deployment models (standalone desktop agent vs. daemon-based multi-user system vs. embedded framework), reflecting a market still exploring optimal form factors for personal AI.


进入2026年末，个人AI助手与Agent开源生态呈现出**高度活跃且架构多样**的态势。五个项目在这一领域占据主导地位：OpenClaw、NousResearch/hermes-agent、ZeroClaw、QwenPaw和IronClaw。在短短24小时内，这些项目共发布了3个版本，更新了588个issue和636个PR，正朝着共同方向汇聚：安全加固（尤其是凭证作用域划分和工具描述净化）、Windows跨平台稳定性、会话管理可靠性以及CI/CD成熟度。但生态并非铁板一块——各项目瞄准了根本不同的部署模式（独立桌面Agent、基于守护进程的多用户系统或嵌入式框架），这反映出市场仍在探索个人AI的最佳形态。

接下来是一份对比表格，涵盖了活跃度、Issue处理、发布频率和社区参与等多个维度。OpenClaw以500个Issue和PR的更新量领先，QwenPaw则保持在较低的18-36个范围内。

ZeroClaw在PR吞吐量上达到50，但合并率仅3个，显示出工作流程中的瓶颈。IronClaw目前无活动记录，这可能意味着项目已停止维护或开发重心已转移。

健康度评分采用加权综合指标，涵盖PR关闭率（40%权重）、Issue关闭率（30%权重）、版本发布频率（20%权重）和开放Issue的活跃度（10%权重）。

IronClaw的数据无法获取，需要进一步确认。OpenClaw的生态系统采用10倍活动倍增器，相比其他项目更具竞争力。

凭借500条Issue和PR的每日更新频率，这表明要么拥有庞大的贡献者群体，要么高度依赖自动化管理。关键差异包括插件生态系统的成熟度、Desktop优先的架构设计，以及在安全和部署模式上的专注程度。

现在我需要完成对ZeroClaw和QwenPaw的分析，包括它们各自的语言选择、并发模型、架构特点和安全态势的对比。

继续比较各项目的目标用户、部署模型和技术架构，特别是安全模型、插件系统和发布管理方式。

现在要分析各项目的活动层级，从生态系统领导者到活跃贡献者再到稳定开发的项目，并评估它们的快速迭代信号。

接下来需要识别几个关键趋势信号：首先，运营商模式正在成为主导的安全范式；其次，会话状态成为新的数据完整性竞争焦点；第三，Windows平台带来新的跨平台挑战；第四，CLI优先的设计造成了渠道平衡的债务；第五，CI质量门禁正在成为差异化因素；最后，桌面重新设计浪潮正在进行中。

现在我需要将这些趋势信号编译成一份报告，涵盖OpenClaw、Hermes Agent、ZeroClaw、QwenPaw和IronClaw在过去24小时内的GitHub活动数据。
</think>


# 跨项目对比报告——个人AI助手与Agent开源生态

## 2026-12-05

---

## 1. 生态系统总览

截至2026年末，个人AI助手与Agent开源生态呈现出**高度活跃且架构多样**的态势。五个项目在这一领域占据主导地位：OpenClaw、NousResearch/hermes-agent、ZeroClaw、QwenPaw和IronClaw。在短短24小时内，这些项目共发布了3个版本，更新了588个issue和636个PR，正朝着共同方向汇聚：安全加固（尤其是凭证作用域划分和工具描述净化）、Windows跨平台稳定性、会话管理可靠性以及CI/CD成熟度。但生态并非铁板一块——各项目瞄准了根本不同的部署模式（独立桌面Agent、基于守护进程的多用户系统或嵌入式框架），这反映出市场仍在探索个人AI的最佳形态。

---

## 2. 活动量对比

| 指标 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw | IronClaw |
|---|---|---|---|---|---|
| **Issue更新量（24小时）** | 500 | 50 | 20 | 18 | 0 |
| **PR更新量（24小时）** | 500 | 50 | 50 | 36 | 0 |
| **新发布版本** | 2 | 1 | 0 | 0 | 0 |
| **本周期发布** | v2026.12.3 (stable), v2026.12.6-beta.1 (beta) | canary.20261204T064749Z-v0.23.6 | — | v2.3.1-beta.2 验证中 | — |
| **开放issue** | 263 | 32 | 19 | 16 | — |
| **合并/关闭的PR（24小时）** | 323 | 26 | 3 | 8 | 0 |
| **社区活跃度** | 非常高（活跃榜前5） | 高 | 中等 | 中等 | **不活跃** |
| **健康度评分** | **91.3** | **73.0** | **70.7** | **58.6** | **N/A** |

**健康度评分方法：** 综合加权指标，涵盖PR关闭率（40%）、issue关闭率（30%）、发布频率（20%）、开放issue新鲜度（10%）。

> **IronClaw** 在所有追踪维度上均无活动记录。这表明该项目可能处于休眠状态、已归档，或其主要活动不在GitHub上进行。缺乏进一步说明的情况下无法进行有意义的对比。

---

## 3. OpenClaw的定位

### 相对同行的优势

OpenClaw以**10倍于所有其他项目**的活动倍数运行。相比同行，其每日500条issue和500条PR的更新量对于任何开源项目而言都极为突出，表明要么拥有非常庞大的贡献者群体，要么高度依赖自动化的issue/PR管理流程。核心差异包括：

- **发布节奏领先**：今日同步开通两条发布通道（stable + beta），是唯一保持实时beta流水线的项目。
- **插件生态成熟度最高**：OpenClaw是唯一一个建立了成熟插件安装安全模型、结构化插件目录和明确插件生命周期治理的项目。
- **社区issue吞吐能力**：24小时内关闭237个issue、合并323个PR，其review和合并吞吐量是任何同行都难以企及的。

### 技术路线差异

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| **语言** | 未披露 | 未披露 | **Rust** | 未披露 |
| **并发模型** | 未披露 | 未披露 | **Tokio / 原生async** | 未披露 |
| **架构** | 桌面优先，session为核心 | 桌面重构，LSP原生 | Daemon-gateway架构，operator所有 | Channel适配器，平台无关 |
| **安全姿态** | 工具策略隔离，sandbox命令 | 私有命令输出隔离 | **作用域凭证体系（RFC驱动）** | MCP工具描述净化 |
| **UI重心** | 移动端（iPhone重构进行中，beta通道） | **桌面重构（刚上线）** | TUI + Web仪表盘 | Web核心配桌面伴侣 |
| **平台侧重** | 跨平台，Windows为关键痛点 | 跨平台 | 服务器/Daemon部署 | Windows密集型（大多数bug都是Windows特有的） |

### 社区规模对比

OpenClaw的issue/PR体量（每日各500条）是第二活跃项目（ZeroClaw/Hermes Agent各50条）的**10倍**。这表明要么社区规模大得多，要么issue生成自动化程度高得多。从*有意义的互动*（以评论数量和RFC参与度衡量）来看，各项目规模更为接近：

| 项目 | 置顶issue评论数 | 总讨论体量 | 活跃贡献者信号 |
|---|---|---|---|
| OpenClaw | 23 | 高 | 30+ PR待review |
| Hermes Agent | 129（RFC） | 中等 | CI工具贡献者 |
| ZeroClaw | 17（RFC） | 中等 | 安全方向贡献者 |
| QwenPaw | 5 | 低 | 平台适配器贡献者 |
| IronClaw | — | 无 | 无 |

---

## 4. 共同的技术关注方向

五个跨项目需求正在同时浮现：

### 4.1 安全：凭证作用域划分与工具描述净化

**涉及项目：** ZeroClaw、OpenClaw、QwenPaw

生态系统正在集体解决**来自外部插件/MCP服务器的不可信工具描述**这一根本问题。ZeroClaw最为领先，其关于operator托管作用域凭证的RFC（#12422，17条评论）和MCP描述净化工作（#12950）。OpenClaw为每个工具维护工具策略规则。QwenPaw的MCP工具描述工作（#12950）与ZeroClaw的方法直接平行。

**共同需求：** 一种模型无关的凭证引用系统，使operator能够在不让模型或用户级工具看到实际密钥的情况下，向Agent授予服务凭证的访问权限。

### 4.2 会话状态管理

**涉及项目：** OpenClaw、ZeroClaw、Hermes Agent

三个活跃项目均在积极重构会话管理：

- **ZeroClaw**：六个协调PR（#13063–#13071）引入跨daemon、gateway、RPC和channel层的`NativeSessionHub`，以修复Tokio task-local边界问题。
- **OpenClaw**：会话共享功能（#204899系列）、会话泄漏修复（#141172）、会话命名集中化（#103067）。
- **Hermes Agent**：长生命周期gateway中的每对话草稿剪枝（#164386）、会话状态损坏处理（#164361重连bug）。

**共同需求：** 可靠的会话生命周期管理，使会话状态在重启、重连和channel切换中存活，不丢失数据、不损坏状态。

### 4.3 跨平台稳定性（Windows为首要痛点）

**涉及项目：** QwenPaw、OpenClaw、Hermes Agent、ZeroClaw

Windows特有bug遍布整个生态系统：

| 项目 | Windows问题 |
|---|---|
| QwenPaw | 集成测试超时（#8993）、mypy失败（#9044）、安装挂起（#8987）、pre-commit失败（#9044）、浏览器检测误识别（#9076） |
| OpenClaw | 睡眠/唤醒WebSocket失败（#140010）、计划任务挂起（#140161）、Norton 360误报（#139468） |
| Hermes Agent | 桌面重连后落在错误profile上（#164361） |
| ZeroClaw | （受影响较小——daemon/server定位减少了桌面攻击面） |

**共同需求：** 完善的Windows CI覆盖，包含时间预算、平台隔离测试和Windows原生工具路径（测试中使用原生命令而非POSIX假设）。

### 4.4 CI/CD质量门禁

**涉及项目：** Hermes Agent、OpenClaw、ZeroClaw、QwenPaw

质量基础设施的收敛值得注意：

- **Hermes Agent**（#164080、#164081、#164086、#164096）：pre-push耗时缩减87%（18.3秒→约2秒），类型错误现在会阻止PR合并，TypeScript测试类型检查已加入。
- **OpenClaw**（#209923）：cross-spawn安全更新，修补3个Windows漏洞。
- **ZeroClaw**（#12688）：nextest v2.90.8标准化到全部8个CI workflow定义中。
- **QwenPaw**：pre-commit mypy失败在Windows上属于活跃bug。

**共同需求：** 快速、可靠的CI，在合并前捕获类型错误和安全漏洞，并具备平台矩阵覆盖。

### 4.5 长生命周期Agent内存与上下文管理

**涉及项目：** OpenClaw、Hermes Agent

两个项目独立应对内存溯源与会话压缩：

- **OpenClaw**：内存溯源将文件标记为不可信（#205456）、压缩策略问题、冷存储搜索局限性。
- **Hermes Agent**：关于Doc-Chain Substrate的RFC #143379（129条评论，所有项目中评论最多的issue）提出持久化记录、溯源追踪和压缩策略方案。

**共同需求：** 会话压缩后对话历史仍能保留溯源的架构，使Agent能够"重新读取"而非"依靠记忆"。

---

## 5. 差异化分析

### 功能重心

| 项目 | 核心差异化能力 | 次要关注点 |
|---|---|---|
| **OpenClaw** | 插件生态 + 多渠道（WhatsApp、Matrix、Telegram、Discord语音） | 移动端优先UX、会话协作 |
| **Hermes Agent** | LSP原生代码编辑（`ty` + `tsrs`）、桌面重构 | Skill创作、Docker沙箱隔离 |
| **ZeroClaw** | operator所有的安全模型、作用域凭证、Rust原生async | Daemon-gateway架构、紧急制动 |
| **QwenPaw** | 多渠道适配器（QQ、飞书、飞书位置） | Web仪表盘、企业平台集成 |
| **IronClaw** | 未知（无近期活动） | — |

### 目标用户

| 项目 | 主要用户 | 部署模式 |
|---|---|---|
| **OpenClaw** | 个人高级用户、多消息平台用户 | 桌面为主，移动端配合 |
| **Hermes Agent** | 开发者、技术用户 | 桌面优先配CLI |
| **ZeroClaw** | Operator、团队、安全敏感型组织 | Daemon/服务器配gateway |
| **QwenPaw** | 中国市场用户、企业团队 | Web + 桌面混合 |
| **IronClaw** | 未知 | 未知 |

### 技术架构

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| **并发模型** | 未披露 | 未披露 | Tokio async，task-local会话作用域 | 未披露 |
| **数据库** | SQLite（WAL模式）、PostgreSQL（chat notes） | 未披露 | 未披露 | SQLite（每对话独立DB，存在30倍膨胀问题） |
| **安全模型** | 按工具粒度的工具策略隔离 | 按命令粒度的私有输出隔离 | operator所有的凭证 + 作用域引用 | MCP描述净化 |
| **插件系统** | 成熟的目录体系 + 能力审批流程 | Skill创作框架 | operator托管的服务凭证 | Channel适配器插件 |
| **发布模式** | 双通道（stable + beta） | Canary + stable | 滚动发布 | Beta验证门控 |

---

## 6. 社区势能与成熟度

### 活跃度分层

| 层级 | 项目 | 证据 |
|---|---|---|
| **第一层——生态领导者** | OpenClaw | 10倍活动倍数、双发布通道、最大社区体量、成熟插件生态 |
| **第二层——活跃贡献者** | Hermes Agent、ZeroClaw | 每日50条PR、活跃RFC流程、成熟CI、系统性重构 |
| **第三层——稳定开发** | QwenPaw | 中等PR量（36/天）、beta发布周期、平台专项聚焦 |
| **第四层——休眠** | IronClaw | 零活动——需澄清 |

### 快速迭代信号

| 项目 | 快速迭代信号 |
|---|---|
| **OpenClaw** | 一天内发布2个版本，24小时合并323个PR，30+ PR待review |
| **ZeroClaw** | 六个PR协调推进session hub重构，活跃的安全修复，新的Perplexity集成 |
| **Hermes Agent** | 桌面重构于12月3日上线为默认分支，CI重构单Sprint完成 |

### 稳定化信号

| 项目 | 稳定化信号 |
|---|---|
| **OpenClaw** | 从功能开发转向打磨——UI重构、会话共享、插件安全（成熟功能正在细化） |
| **QwenPaw** | 预发布周期（v2.3.1-beta.2验证中）——暗示稳定版发布前的功能冻结 |
| **ZeroClaw** | 架构重构（session hub）可能标志核心API在初始设计之后的稳定化 |

### 成熟度评估

| 项目 | 代码质量 | 安全成熟度 | 文档 | 发布管理 |
|---|---|---|---|---|
| **OpenClaw** | 高（插件安全、sandbox） | 高（工具策略、私有输出） | 高 | **优秀**（双通道） |
| **Hermes Agent** | 高（CI类型检查、pre-push优化） | 中等 | 中等 | 良好（canary通道） |
| **ZeroClaw** | 高（Rust类型系统、async规范） | **非常高**（RUSTSEC公告、作用域凭证RFC） | 中等 | 良好（滚动发布） |
| **QwenPaw** | 中等（Windows测试覆盖缺口） | 中等（MCP净化） | 良好 | 中等（beta验证门控） |

---

## 7. 趋势信号

### 信号一：Operator模式正在成为主导的安全范式

**证据：** ZeroClaw的RFC #12422（17条评论）、OpenClaw的工具策略隔离、Hermes Agent的私有命令输出隔离，以及QwenPaw的MCP描述净化，全部指向同一模式——**将operator级凭证管理与Agent的知识面解耦**。模型不应知道密钥；operator应该授予作用域访问权限。这与企业在"即时"凭证发放和零信任访问方面的趋势一致。

**对开发者的启示：** 任何缺少operator托管凭证系统的AI Agent框架都将面临安全敏感型部署场景下的采用壁垒。这是2026–2027年的优先事项。

### 信号二：会话状态成为新的数据完整性战场

**证据：** SQLite WAL损坏（OpenClaw #207162）、session hub重构（ZeroClaw #13063–#13071）、每对话草稿孤立（Hermes Agent #134808、#156029）、历史cursor回归（QwenPaw #9071）——这些都代表了**会话状态持久化失效**。生态系统正在发现，AI Agent会话是有状态的工作负载，需要事务保证，而非仅追加的日志。

**对开发者的启示：** 会话状态管理值得给予与数据库事务同等的严谨性——WAL模式、ACID合规、检查点策略和显式回滚路径。

### 信号三：Windows成为新的"在我机器上能跑"问题

**证据：** 四个活跃项目均有Windows特有bug。根本原因包括文件路径中的POSIX假设、子进程行为差异、浏览器检测启发式、测试时间假设以及CI资源差异。

**对开发者的启示：** Windows不再是AI Agent工具的次要目标。随着这些工具从个人使用转向企业部署（Windows桌面在其中占主导），跨平台正确性必须成为CI的头等大事，而非"在我Linux上跑通了就行"的事后补救。

### 信号四：CLI优先设计正在制造渠道平权债务

**证据：** OpenClaw的心跳配置回归（#200224）、Hermes Agent的Skill review跳过非CLI渠道（#11332）、ZeroClaw的学习循环仅限CLI——这些都有同一个根因：**CLI是最初的设计面，其他渠道是后来添加的**。这些渠道现在存在行为差距，需要系统性审计。

**对开发者的启示：** Agent功能必须从设计之初就是渠道无关的。仅在CLI中可用的功能是不完整的功能。

### 信号五：CI质量门禁正在成为差异化因素

**证据：** Hermes Agent的pre-push耗时缩减87%并新增类型错误阻断（#164080）、ZeroClaw的nextest标准化（#12688）、OpenClaw的安全依赖更新（#209923）——这些都表明**成熟的CI是竞争优势**。缺少快速、全面CI门禁的项目，积累技术债务的速度会超过其解决速度。

**对开发者的启示：** 在CI质量基础设施（类型检查、安全扫描、性能回归检测）上的投入，其回报是复合的。

### 信号六：桌面重构浪潮正在进行

**证据：** Hermes Agent的桌面重构（#152168）于2026年12月3日上线为默认分支。OpenClaw的iPhone UI重构今日在beta通道发布。QwenPaw有持续的桌面伴侣工作。这表明生态整体认为**桌面UX值得大量投入**——在CLI优先开发数年之后。

**对开发者的启示：** AI Agent桌面客户端的UX期望正在上升。简单可用的UI不再具有竞争力；功能丰富、响应迅速、无障碍（减少动画选项）且支持多用户的界面正在成为基本要求。

---

*本报告汇总了OpenClaw、NousResearch/hermes-agent、ZeroClaw、QwenPaw及IronClaw截至2026-12-05的24小时GitHub活动数据。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. Let me carefully translate it while following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, links, numbers, dates verbatim
4. Keep technical identifiers in original form
5. Use natural technical Chinese register

Let me translate section by section:

Title: Hermes Agent 项目摘要 — 2026-12-05

Section 1: Today's Overview
Section 2: Releases
Section 3: Project Progress
Section 4: Community Hot Topics
Section 5: Bugs & Stability
Section 6: Feature Requests & Roadmap Signals
Section 7: User Feedback Summary
Section 8: Backlog Watch
Summary Table

Let me do this carefully, maintaining the technical register of a Chinese developer newsletter.
</think>


# Hermes Agent 项目摘要 — 2026-12-05

## 1. 今日概览

Hermes Agent（NousResearch/hermes-agent）今日保持**高活跃度**，过去 24 小时内共有 50 个 Issue 和 50 个 PR 更新。项目状态健康：26 个 PR 已合并或关闭，1 个新 Canary 版本已发布，Desktop 重新设计、Docker 沙箱管理、CI 基础设施及平台适配器等领域均有活跃开发。社区参与度很高——关于 Doc-Chain Substrate 网络的 RFC 产生了 129 条评论，是最高的活动信号。值得关注的修复包括：长期存在的 Scratch 文件夹修剪、Docker 孤儿卷清理，以及 Systemd 单元识别等问题。Desktop 重新设计（#152168）于两天前（12 月 3 日）上线为默认版本，当前已开放 Bug 追踪。

---

## 2. 版本发布

### Canary 版本：`canary.20261204T064749Z-v0.23.6`

| 字段 | 详情 |
|---|---|
| **版本号** | `v0.23.6+canary.20261204T064749Z` |
| **发布日期** | 2026 年 12 月 4 日 |
| **发布通道** | Canary（预发布测试） |
| **下载渠道** | macOS Apple Silicon DMG，可通过 Hermes Desktop 获取 |

**备注：**

- 这是一个 **Canary** 构建版本；发布说明中未提供变更日志摘要。
- 考虑到 12 月 4 日至 5 日期间合并了大量 PR（见第 3 节），此 Canary 版本可能已包含最近的 Desktop 重新设计合并及 `main` 分支的 CI 改进。
- 使用 Stable 通道的用户应关注 Canary 通道的回归信号，尤其是新默认的 Desktop 界面和 Profile 网关行为。
- **迁移说明：** 未明确记录；Canary 用户被视为测试者。

📎 Release: https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6

---

## 3. 项目进展

### 今日合并/关闭的 PR（共 26 个，总计 50 个）

| PR | 类型 | 组件 | 摘要 | 状态 |
|---|---|---|---|---|
| [#164395](https://github.com/NousResearch/hermes-agent/pull/164395) | Bug | Catalog | hermes-tag 重新固定到 v0.5.1，修复 Feishu/DingTalk 插件兼容性问题 | ✅ 已合并 |
| [#162852](https://github.com/NousResearch/hermes-agent/pull/162852) | Feature | LSP | Python 和 TypeScript 编辑由 `ty` 和 `tsrs` 检查，pyright/tsserver 作为备选 | ✅ 已合并 |
| [#164080](https://github.com/NousResearch/hermes-agent/pull/164080) | Test | CI | PR 必须通过新的生产级 `ty` 类型错误检查 | ✅ 已合并 |
| [#164081](https://github.com/NousResearch/hermes-agent/pull/164081) | Bug | TypeScript | ui-tui 测试类型检查已接入 CI；307 个历史错误已修复 | ✅ 已合并 |
| [#164086](https://github.com/NousResearch/hermes-agent/pull/164086) | Perf | Dev | Pre-push 检查耗时从 18.3 秒降至约 1.2–2.3 秒 | ✅ 已合并 |
| [#164096](https://github.com/NousResearch/hermes-agent/pull/164096) | CI | Timings | CI 增加按通道执行预算棘轮机制 | ✅ 已合并 |
| [#164155](https://github.com/NousResearch/hermes-agent/pull/164155) | Bug | Typing | 消除 hermes_cli/ 中的 invalid-explicit-return 和 invalid-assignment（36→0）| ✅ 已合并 |
| [#164115](https://github.com/NousResearch/hermes-agent/pull/164115) | Perf | Desktop | 纯 `.test.ts` 测试套件默认使用 ui-node；移除硬编码的 22 文件白名单 | ✅ 已合并 |
| [#134808](https://github.com/NousResearch/hermes-agent/pull/134808) | Bug | Desktop | Per-chat 新建草稿不会被死会话清理误删 | ✅ 已合并 |
| [#164389](https://github.com/NousResearch/hermes-agent/pull/164389) | CI | Auto-fix | 自动格式化修复（Bot squash 合并）| ✅ 已合并 |
| [#164388](https://github.com/NousResearch/hermes-agent/pull/164388) | CI | Auto-fix | 自动格式化修复（Bot squash 合并）| ✅ 已合并 |
| [#164380](https://github.com/NousResearch/hermes-agent/pull/164380) | CI | Auto-fix | 自动格式化修复（Bot squash 合并）| ✅ 已合并 |

**主要进展：**

- **CI 基础设施成熟化** — 四个 PR（#164080、#164081、#164086、#164096）大幅强化了开发流水线：新的 `ty` 类型错误现已阻断 PR，TypeScript 测试文件已接入类型检查，pre-push 性能下降约 87%。这是代码质量门禁的重大投入。

- **LSP 增强** — PR #162852 引入 `ty`（Tyr）和 `tsrs` 作为 Python/TypeScript 编辑的主要检查器，pyright/tsserver 作为备选。解决了长期以来类型检查器速度慢导致工具返回后才出答案的问题。

- **hermes-tag 插件修复** — PR #164395 解决了 hermes-tag v0.5.0 在加载 Feishu/DingTalk 插件版本时崩溃的问题。

### 值得关注的 Open PR（共 24 个）

| PR | 类型 | 组件 | 摘要 | 优先级 |
|---|---|---|---|---|
| [#164386](https://github.com/NousResearch/hermes-agent/pull/164386) | Bug | Gateway/Profiles | 长时间运行的网关中每个 Profile 每小时修剪一次 Scratch 文件夹 | **P2** |
| [#164387](https://github.com/NousResearch/hermes-agent/pull/164387) | Bug | Agent/Ollama | `model.ollama_num_ctx` 仅作用于本地运行时；切换模型时重新派生 | **P2** |
| [#164390](https://github.com/NousResearch/hermes-agent/pull/164390) | Bug | Gateway | 识别 systemd 单元而非猜测，以便准确测量关闭排空耗时 | **P2** |
| [#164382](https://github.com/NousResearch/hermes-agent/pull/164382) | Bug | Docker | Docker 沙箱容器不再遗留孤儿卷 | **P2** |
| [#164263](https://github.com/NousResearch/hermes-agent/pull/164263) | Bug | Desktop | 隐藏的聊天列表在访问其他页面后保持隐藏状态 | **P2** |
| [#149448](https://github.com/NousResearch/hermes-agent/pull/149448) | Bug | Desktop | 窗口更新后端保持诚实；可隐藏进度 | **P2** |
| [#144794](https://github.com/NousResearch/hermes-agent/pull/144794) | Bug | Desktop/Update | 更新阶段在卡顿时（非网速慢时）失败，不会无限挂起 | **P2** |
| [#79071](https://github.com/NousResearch/hermes-agent/pull/79071) | Feature | Desktop | 添加减少动效偏好（完整/精简）| **P3** |

---

## 4. 社区热点话题

### 按互动量排序的热门 Issue

| Issue | 标题 | 评论数 | 状态 | 主题 |
|---|---|---|---|---|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | RFC：Doc-Chain Substrate 网络 | **129** | Open | 架构、治理、压缩 |
| [#54572](https://github.com/NousResearch/hermes-agent/issues/54572) | patch 工具（替换模式）在 old_string 非精确匹配时可能编辑错误区域 | **15** | Open | 工具可靠性、文件编辑 |
| [#64131](https://github.com/NousResearch/hermes-agent/issues/64131) | 后台 Curator skill_manage 循环报告重复的 guard/schema 失败 | **9** | Closed | Skill 管理、后台处理 |
| [#71636](https://github.com/NousResearch/hermes-agent/issues/71636) | Signal 适配器 SSE 端点在 signal-cli-rest-api 0.100 中不存在 | **7** | Closed | 平台集成、消息投递 |
| [#75909](https://github.com/NousResearch/hermes-agent/issues/75909) | hermes-agent-skill-authoring 缺少分类指导 | **6** | Open | 文档、Skill 编写 |

### 热点分析：RFC #143379 — Doc-Chain Substrate 网络

此 RFC（129 条评论）是本期最重要的架构讨论。提案涵盖：

- **持久化记录** — 对话压缩后仍保持来源可追溯
- **重读语义** — Agent 无需用户重复提供信息
- **治理模型** — Doc-chain 的管理机制
- **压缩策略** — 长时间运行的 Substrate 的数据压缩方案

**核心诉求：** 用户和贡献者希望 Hermes 能更可靠地处理长期记忆和上下文管理。当前压缩模型会损失细节；Doc-Chain 提案旨在将对话历史打造为结构化、可查询的 Substrate，而非仅作为摘要产物。

**意义：** 此 RFC 预示着可能将对话历史从压缩摘要升级为第一公民的可查询数据，这是一个重大架构转变。

📎 RFC Issue: https://github.com/NousResearch/hermes-agent/issues/143379

---

## 5. Bug 与稳定性

### 活跃的 P2 Bug（高优先级）

| Issue | 标题 | 组件 | 主要风险 | 修复 PR？ |
|---|---|---|---|---|
| [#54572](https://github.com/NousResearch/hermes-agent/issues/54572) | patch 工具在 old_string 非精确匹配时编辑错误区域 | tools/file | **数据损坏风险** — 可能应用错误的代码编辑 | — |
| [#134896](https://github.com/NousResearch/hermes-agent/issues/134896) | Named profiles 的 Scratch 目录从不清理，无限增长 | cli/profiles | **磁盘耗尽** — 活跃的 named profiles 磁盘压力 | — |
| [#148451](https://github.com/NousResearch/hermes-agent/issues/148451) | Gateway 中 Scratch 清理每个进程仅运行一次，非按 Profile 运行 | gateway/profiles | **磁盘空间泄漏** — 长时间运行的网关 | [#164386](https://github.com/NousResearch/hermes-agent/pull/164386) ⏳ |
| [#156029](https://github.com/NousResearch/hermes-agent/issues/156029) | Desktop 未发送的草稿在密钥轮换后孤立，随后被清理 | desktop/sessions | **数据丢失** — 未发送消息丢失 | [#134808](https://github.com/NousResearch/hermes-agent/pull/134808) ✅ |
| [#164361](https://github.com/NousResearch/hermes-agent/issues/164361) | Desktop 重连后落在默认 Profile 存储上，收到 4001 not_found | desktop/connection | **聊天丢失** — 重连时数据丢失 | — |
| [#164320](https://github.com/NousResearch/hermes-agent/issues/164320) | Matrix 适配器忽略 homeserver 的 NO_PROXY | plugins/matrix | **代理绕过** — 流量泄漏到错误端点 | — |
| [#126748](https://github.com/NousResearch/hermes-agent/issues/126748) | 长时间的工作轮次被硬中断，提示"waiting for model response" | agent/desktop | **任务中断** — 工作流中途被中断 | — |
| [#146756](https://github.com/NousResearch/hermes-agent/issues/146756) | Codex -900k opt-in 在 >272K 上下文后停止自动扩容 | agent/provider | **上下文窗口回归** — 大模型场景 | — |
| [#164387](https://github.com/NousResearch/hermes-agent/pull/164387) | Ollama 上下文覆盖导致所有 hosted-provider 工具调用失败 | agent/ollama | **完全工具故障** — hosted providers 场景 | Open PR ✅ |

### Desktop 重新设计回归追踪

| Issue | 标题 | 评论数 | 影响范围 |
|---|---|---|---|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | Desktop 重新设计 — #152168 以来的 Bug、UX 问题、回归 | 1 | 多组件追踪 |

**说明：** Desktop 重新设计（#152168）于 2026 年 12 月 3 日上线为默认版本。Issue #163051 正在追踪回归问题。其他设计相关 Bug 包括：

- [#164224](https://github.com/NousResearch/hermes-agent/issues/164224) — "Release to collapse" 提示位置错误（已关闭 ✅）
- [#164206](https://github.com/NousResearch/hermes-agent/issues/164206) — Windows 上关闭后右侧面板开关位置过于靠内（已关闭 ✅）
- [#164219](https://github.com/NousResearch/hermes-agent/issues/164219) — 设置中"Advanced"面包屑看起来可点击但实际无操作（已关闭 ✅）

### 严重程度汇总

| 严重程度 | 数量 | 趋势 |
|---|---|---|
| P1（Critical）| 0 | — |
| P2（High）| 11 个活跃 | **偏高** — 磁盘/存储问题、数据丢失风险 |
| P3（Medium）| 9 个活跃 | 中等 |
| P4（Low）| 1 | — |

**稳定性评估：** P2 Bug 列表呈现**存储/资源管理问题**集群（Scratch 目录修剪 ×2、Docker 孤儿卷）+ **Desktop 会话管理**（近期重新设计的回归）。patch 工具 Bug（#54572，15 条评论，6 月起 Open）是无修复 PR 中风险最高的功能性 Bug，存在用户数据安全风险。

---

## 6. 功能需求与路线图信号

### 值得关注的开放功能需求

| Issue/PR | 标题 | 组件 | 互动量 | 可行性 |
|---|---|---|---|---|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | RFC：Doc-Chain Substrate 网络 | agent/compression | 129 条评论 | **高** — 架构 RFC，活跃讨论中 |
| [#75909](https://github.com/NousResearch/hermes-agent/issues/75909) | hermes-agent-skill-authoring 缺少分类指导 | tool/skills | 6 条评论 | 中等 — 文档缺口 |
| [#48404](https://github.com/NousResearch/hermes-agent/issues/48404) | 会话内原始/压缩视图切换 | desktop/tui | 1 条评论 | 低 — UI 便利性 |
| [#79071](https://github.com/NousResearch/hermes-agent/pull/79071) | 添加减少动效偏好 | desktop/settings | Open PR | **高** — PR 已开放，定义清晰 |

### 路线图信号分析

1. **Doc-Chain 架构（#143379）** — 129 条评论使此提案成为讨论最热烈的提议。它针对长期记忆、会话压缩保真度和治理问题。若通过合并，将是重大架构变革。

2. **Skill 编写指导（#75909）** — 解决用户创建 Skill 时缺乏命名规范指导的问题。这与用户定制 Hermes 的趋势一致——用户生成的 Skill 越来越多，flow 日志堆积。

3. **减少动效偏好（#79071）** — Open PR 表明此功能接近完成。解决低配置设备上的无障碍和性能问题。

4. **LSP 集成（#162852）** — 已合并；表明项目致力于用轻量级类型检查器提高代码编辑可靠性。

---

## 7. 用户反馈摘要

### 从 Issue 报告中提炼的痛点

| 痛点 | 频率 | 代表性 Issue |
|---|---|---|
| **Desktop 会话丢失** | 高 | 未发送草稿孤立（#156029）、重连时聊天丢失（#164361）、忙碌输入重复投递（#147368）|
| **存储管理** | 高 | Named profile Scratch 无限增长（#134896）、Gateway Scratch 从不复剪（#148451）、Docker 孤儿卷（#164382）|
| **平台适配器脆弱** | 中 | Signal SSE 端点缺失（#71636）、Matrix 代理绕过（#164320）、Feishu 旧 lark-oapi 崩溃（#97597）|
| **Patch 工具可靠性** | 中 | 模糊匹配编辑错误区域（#54572）— 用户数据面临风险 |
| **长时间轮次中断** | 中 | 模型响应超时硬中断活跃工作（#126748）|

### 正面信号

- **Desktop 重新设计**（#152168）于 12 月 3 日发布，表明 UI/UX 快速迭代。
- **CI 质量门禁**正在加强（#164080、#164081），表明项目成熟度和维护者对代码健康的投入。
- **hermes-tag 目录修复**（#164395）和 **Docker 卷清理**（#164382）表明对生态系统/插件问题的响应能力。

---

## 8. 待办事项追踪

### 需要维护者关注的长期待回复或高价值事项

| Issue | 标题 | 存在时长 | 评论数 | 优先级 | 关注原因 |
|---|---|---|---|---|---|
| [#54572](https://github.com/NousResearch/hermes-agent/issues/54572) | patch 工具区域编辑错误 | **约 5 个月**（6 月 29 日起）| 15 | P2 | 数据完整性风险；无修复 PR |
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | Doc-Chain RFC | 约 1.5 个月 | 129 | P4 | 需要架构评审/决策 |
| [#126748](https://github.com/NousResearch/hermes-agent/issues/126748) | 长时间轮次被硬中断 | 约 2 个月 | 3 | P2 | 用户工作流中断；需要分诊 |
| [#146756](https://github.com/NousResearch/hermes-agent/issues/146756) | Codex 上下文扩容在 >272K 后停止 | 约 1 个月 | 2 | P2 | Provider 特定回归 |
| [#75909](https://github.com/NousResearch/hermes-agent/issues/75909) | Skill 编写指导缺失 | 约 4 个月 | 6 | P3 | 影响用户 onboarding 的文档缺口 |
| [#22927](https://github.com/NousResearch/hermes-agent/issues/22927) | Kanban 任务竞态条件 | **约 7 个月**（5 月 10 日起）| 2 | P3 | Worker 分发竞态；参与度低但确实存在 Bug |

### 需要 PR 的待处理事项

| Issue | 标题 | 备注 |
|---|---|---|
| [#134896](https://github.com/NousResearch/hermes-agent/issues/134896) | Named profile Scratch 从不清理 | 无关联修复 PR；磁盘耗尽风险 |
| [#164361](https://github.com/NousResearch/hermes-agent/issues/164361) | Desktop 重连落在错误的 Profile 存储上 | 无关联修复 PR |
| [#164320](https://github.com/NousResearch/hermes-agent/issues/164320) | Matrix 适配器忽略 NO_PROXY | 无关联修复 PR；近期报告（12 月 4 日）|

---

## 汇总表

| 指标 | 数值 |
|---|---|
| 过去 24 小时更新的 Issue | 50（32 open，18 closed）|
| 过去 24 小时更新的 PR | 50（24 open，26 merged/closed）|
| 新版本发布 | 1（canary v0.23.6+20261204）|
| 活跃 P2 Bug | 11 |
| 今日合并的修复 PR | 12 |
| 待合并的修复 PR | 8 |
| 讨论最多的 Issue | #143379 — Doc-Chain RFC（129 条评论）|
| 评论最多的 Bug | #54572 — patch 工具区域不匹配（15 条评论）|
| 活跃回归追踪 | #163051 — Desktop 重新设计 Bug |

---

*本摘要数据来源：NousResearch/hermes-agent GitHub 数据，2026-12-05。所有 Issue/PR 链接均指向项目 GitHub 仓库。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate an English technical report about QwenPaw into Simplified Chinese. I need to:

1. Translate all the content into natural, fluent Simplified Chinese
2. Preserve all Markdown structure exactly (headings, tables, lists, etc.)
3. Keep URLs, issue/PR references, version tags, etc. as-is
4. Use natural technical Chinese appropriate for a Chinese developer newsletter
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: "QwenPaw Project Digest — 2026-12-05" → "QwenPaw 项目日报 — 2026-12-05"

Section 1: Today's Overview
- "QwenPaw (github.com/agentscope-ai/QwenPaw) is in an active pre-release cycle" → "QwenPaw (github.com/agentscope-ai/QwenPaw) 正在积极推进预发布周期"
- "with **v2.3.1-beta.2** currently under installation verification" → "**v2.3.1-beta.2** 当前正处于安装验证阶段"
- "The project shows high activity with 18 issues and 36 PRs updated in the last 24 hours" → "项目活跃度高，过去 24 小时内有 18 条 issue 和 36 条 PR 产生更新"
- "The focus today is heavily on **Windows compatibility**" → "今日重点集中在 **Windows 兼容性**"
- "**data integrity** (history cursor regressions, transcript store bloat ~30×)" → "**数据完整性**（历史游标回退、转录存储膨胀约 30 倍）"
- "Community contributions continue across multiple subsystems" → "社区贡献持续覆盖多个子系统"
- "with a notable enterprise integration proposal awaiting maintainer review" → "其中一项值得注意的是企业集成提案正等待维护者审阅"


- Section 2 covers release status, showing no new releases today with v2.3.1-beta.2 under installation verification and v2.3.0.post1 as the previous stable version. Section 3 documents merged and closed PRs from today, including a README screenshot refresh for v2.3.1b3 affecting docs, and an agent revisions change to the core/chats area. Section 4 begins listing PRs under active development.

The active development section includes a substantial QQ C2C streaming message feature in the channels area, media handling improvements for omitted content and tall screenshots, a refactoring of agent revisions using parent-chain with scroll/seen patches in core/chats, retry logic for statusless stream overload errors from SSE errors lacking HTTP status codes, Windows integration test improvements using native commands, probes allowing Windows legacy lifecycle completion, local pre-commit CI reproduction documentation, and Feishu location message parsing functionality.

The next set of changes focuses on provider configuration and documentation updates: recognizing `max_input_tokens` for OpenAI-compatible model discovery, and documenting PUT versus PATCH semantics for environment variable API behavior. Community engagement is strong, particularly around enterprise Platform-Worker implementation where a team has developed a production enterprise edition on top of QwenPaw and is seeking maintainer input on upstream contribution strategy and extension interface requirements. The QQ channel streaming support represents a major feature addition, while UI preferences remain under discussion. Bug reports include critical issues like a 400 error triggered by client-generated UUIDs causing intermittent chat blanking on version 2.3.1b2, and transcript store bloat where a 203 MB legacy history expands to 6.0 GB per-chat databases, representing approximately a 30× increase.

Additional validation errors occur in the agent2api provider when usage fields are null for token tracking, tool-only replies fail to execute and instead send as plain text, plugin hot-reload breaks tool availability for the current turn, Linux browser detection incorrectly identifies non-browser programs like kfmclient as Chromium, tool card layouts shift during execution causing content thrashing, and chat history pagination returns 400 errors for legacy IDs in the Platform Web App. Windows-specific issues include pre-commit mypy failures with 10 arg-type errors in local_sandbox.py, legacy plugin lifecycle integration tests exceeding subprocess deadlines, and installation script hangs when checking PyPI mirror connectivity.

For user-requested features, there's interest in isolating harness-generated files into a `.qwenpaw/` folder for improved project hygiene, and a request for cloud-hosted multi-user QwenPaw deployment that requires architectural decisions.

The next release will likely prioritize Windows CI/test stability given multiple blocking failures, fixing history API regressions around cursor validation and pagination, optimizing storage through transcript store bloat mitigation, and ensuring plugin hot-reload correctness to maintain tool availability after reloading. Pain points center on stability issues across Windows platforms including mypy failures and browser tool breakage, data migration problems with transcript store 30× bloat after upgrades and history pagination regressions, UI responsiveness concerns where some users prefer the legacy interface for better performance, and installation reliability issues on Tencent CVM due to PyPI mirror connectivity problems.

Enterprise teams have successfully deployed production environments on QwenPaw, there's active community contribution across channels like QQ and Feishu, plugins and core features, and the beta release cycle has operational automated verification gates in place. Several issues require maintainer attention after being inactive for more than three days—the PyPI mirror check hang on installation, Windows plugin lifecycle test timeout, and enterprise Platform-Worker review request—along with long-running PRs awaiting review including the QQ C2C streaming support at XXL size and media omission handling with tall screenshot preservation.
</think>


# QwenPaw 项目日报 — 2026-12-05

---

## 1. 今日概览

QwenPaw (github.com/agentscope-ai/QwenPaw) 正在积极推进预发布周期，**v2.3.1-beta.2** 当前正处于安装验证阶段。过去 24 小时内项目活跃度高，共产生 18 条 issue 和 36 条 PR 的更新。今日重点集中在 **Windows 兼容性**（集成测试超时、mypy 失败、插件生命周期问题）和 **数据完整性**（历史游标回退、转录存储膨胀约 30 倍）。社区贡献持续覆盖多个子系统——频道、插件、文档等，其中一项值得注意的是企业集成提案正等待维护者审阅。

---

## 2. 版本发布

**今日无新版本。**

- 最新候选版本：**v2.3.1-beta.2** 正在按照 [Issue #9045](https://github.com/agentscope-ai/QwenPaw/issues/9045) 进行安装验证
- 上一稳定版：v2.3.0.post1

---

## 3. 项目进展

### 今日合并/关闭的 PR
| PR | 描述 | 领域 |
|----|------|------|
| [#9066](https://github.com/agentscope-ai/QwenPaw/pull/9066) | 刷新 README 控制台聊天截图（v2.3.1b3） | docs |
| [#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067) | 将 agent 修订存储为共享字段与增量 | core/chats |

### 正在积极开发的 PR（值得关注的）
| PR | 描述 | 领域 |
|----|------|------|
| [#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409) | **QQ C2C 私信流式消息支持** — 对标飞书流式操作实现 | channels |
| [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) | 明确省略媒体时的行为并保留长截图 | media |
| [#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067) | Agent 修订重构为父链结构并携带 scroll/seen 补丁 | core/chats |
| [#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073) | 对无状态流式接口的过载错误进行重试（SSE 错误无 HTTP 状态码时） | providers |
| [#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074) | 在 Windows 集成测试中使用原生命令 | testing |
| [#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068) | 允许 Windows 传统生命周期探针完成执行 | testing |
| [#9072](https://github.com/agentscope-ai/QwenPaw/pull/9072) | 说明如何在本地复现 pre-commit CI | docs |
| [#9029](https://github.com/agentscope-ai/QwenPaw/pull/9029) | 将飞书位置消息解析为可读文本 | channels |
| [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) | 在 OpenAI 兼容模型的发现过程中识别 `max_input_tokens` | providers |
| [#9069](https://github.com/agentscope-ai/QwenPaw/pull/9069) | 文档化环境变量 API 行为（PUT vs PATCH 语义） | docs |

---

## 4. 社区热点话题

### 最活跃的讨论

| 话题 | Issue/PR | 评论数 | 分析 |
|------|----------|--------|------|
| **企业版 Platform-Worker 实现** | [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) | 5 | 某团队已在 QwenPaw 基础上开发了生产级企业版，希望就上游贡献策略、扩展接口需求和 PR 拆分方式获得维护者指导。 |
| **QQ 频道流式支持** | [#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409) | 活跃中 | 通过官方流式消息 API 为 QQ 私信添加流式回复功能；被标记为 `size/XL`，正在 review 中。 |
| **UI 偏好：传统 vs 新界面** | [#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521) | 5 | 用户请求提供 UI 开关以回退到旧版显示模式，认为旧版效率和响应性更好。 |

### 潜在需求信号
- **企业级扩展性**：多个团队希望在 QwenPaw 上构建应用，需要正式的扩展 API
- **跨平台一致性**：Windows 在测试、浏览器工具和插件生命周期方面与 Linux 存在显著差异
- **云端/多租户部署**：[#9059](https://github.com/agentscope-ai/QwenPaw/issues/9059) 中有组织级使用场景的需求

---

## 5. Bug 与稳定性

### 严重 Bug（高优先级）
| Issue | 描述 | 严重程度 | 对应修复 PR？ |
|-------|------|----------|---------------|
| [#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071) | **400 "Invalid history cursor"** — 客户端生成的 UUID 在 2.3.1b2 上导致聊天区域间歇性空白 | **高** | — |
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | **转录存储膨胀** — 203 MB 的旧版历史记录变为每个聊天 6.0 GB 的数据库（约 30 倍增长） | **高** | — |
| [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) | 当 usage 字段为 null 时，`input_tokens`/`output_tokens` 报 ValidationError（agent2api provider） | **高** | — |

### 中等优先级 Bug
| Issue | 描述 | 对应修复 PR？ |
|-------|------|---------------|
| [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) | 仅包含工具调用的回复（无文本）被发送为纯文本而非执行工具 | — |
| [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) | 插件热重载导致当前轮次后续无法使用该插件的工具 | — |
| [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076) | Linux 浏览器检测将非浏览器程序（如 kfmclient）误识别为 Chromium | — |
| [#9063](https://github.com/agentscope-ai/QwenPaw/issues/9063) | 工具卡片标题高度在执行过程中跳动，导致内容布局抖动 | — |
| [#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060) | 聊天历史分页在 Platform Web App 中对旧版 ID 返回 400 | — |

### 平台特定 Bug（Windows）
| Issue | 描述 |
|-------|------|
| [#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044) | pre-commit mypy 在 Windows 上失败（local_sandbox.py 中有 10 处 arg-type 错误） |
| [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) | 传统插件生命周期集成测试在 Windows 上超过子进程超时限制 |
| [#8987](https://github.com/agentscope-ai/QwenPaw/issues/8987) | 安装脚本在 PyPI 镜像连接检查时挂起 |

---

## 6. 需求与路线图信号

### 用户请求的功能
| Issue | 请求 | 可行性 |
|-------|------|--------|
| [#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) | 将 harness 生成的文件隔离到 `.qwenpaw/` 文件夹中 | 高——提升项目整洁度 |
| [#9059](https://github.com/agentscope-ai/QwenPaw/issues/9059) | 云托管的多用户 QwenPaw 部署方案 | 需架构层面决策 |
| [#9075](https://github.com/agentscope-ai/QwenPaw/issues/9075) | 说明附加到现有 CDP 浏览器时 avatar/guest 的行为 | 投入低，清晰度提升价值高 |
| [#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521) | 提供传统 UI 与新 UI 之间的切换开关 | 优先级低，鉴于 v2 UI 已有投入 |

### 预测下个版本重点
基于当前 issue 趋势，**v2.3.1** 可能聚焦：
1. **Windows CI/测试稳定性** — 多处阻塞性 Windows 特定故障
2. **历史 API 回归修复** — 游标验证和分页问题
3. **存储优化** — 转录存储膨胀治理
4. **插件热重载正确性** — 重载后工具可用性保障

---

## 7. 用户反馈摘要

### 痛点
| 主题 | 证据 |
|------|------|
| **Windows 稳定性** | 多名用户在 Windows 上遇到 mypy 失败、测试超时和浏览器工具失效 |
| **数据迁移问题** | 升级后转录存储膨胀 30 倍；历史分页回退 |
| **UI 响应性** | 部分用户偏好传统 UI，理由是性能和效率更佳 |
| **安装可靠性** | 在腾讯云 CVM 上因 PyPI 镜像连接检查导致安装程序挂起 |

### 正面信号
- 企业团队已成功在 QwenPaw 上构建生产部署（[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)）
- 社区贡献活跃，涵盖多频道（QQ、飞书）、插件和核心功能
- Beta 发布周期运转正常，具备自动化验证门控

---

## 8. 积压关注

### 需要维护者关注的 Issue（超过 3 天无活动）
| Issue | 距今 | 优先级 | 描述 |
|-------|------|--------|------|
| [#8987](https://github.com/agentscope-ai/QwenPaw/issues/8987) | 5 天 | 中 | 安装脚本在 PyPI 镜像检查时挂起 |
| [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) | 5 天 | 中 | Windows 插件生命周期测试超时 |
| [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) | 8 天 | 高 | 企业版 Platform-Worker 评审请求 |

### 长期处于 Review 中的 PR
| PR | 距今 | 规模 | 描述 |
|----|------|------|------|
| [#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409) | 约 11 天 | XL | QQ C2C 私信流式消息支持 |
| [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) | 约 9 天 | XXL | 媒体省略处理及长截图保留 |

---

**日报生成时间：** 2026-12-05  
**数据来源：** github.com/agentscope-ai/QwenPaw  
**统计窗口：** 过去 24 小时

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the content while preserving the Markdown structure
2. Keep URLs, issue/PR numbers, repository names, usernames, version tags, file paths, config identifiers as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output

Let me translate section by section:

Title: "ZeroClaw Project Digest — 2026-12-05"
→ ZeroClaw 项目日报 — 2026-12-05

Section 1: Today's Overview
Section 2: Releases
Section 3: Project Progress
Section 4: Community Hot Topics
Section 5: Bugs & Stability
Section 6: Feature Requests & Roadmap Signals
Section 7: User Feedback Summary
Section 8: Backlog Watch

Let me translate this carefully maintaining the technical register.

"ZeroClaw 项目日报 — 2026-12-05" = ZeroClaw Project Digest — 2026-12-05
"今日概览" = Today's Overview
"高开发活跃度" = high development velocity
"原生会话管理层的大规模重构" = large-scale refactoring of native session management
"Tokio 任务本地上下文跨越问题" = Tokio task-local boundary issues
"安全方面工作持续推进" = Security work continues strongly
"wasmtime 依赖更新" = wasmtime dependency update
"项目健康状况良好" = Project health is strong
"重构浪潮构成高风险变更窗口" = refactoring wave represents a high-risk change window

Let me work through each section carefully.
</think>


ZeroClaw 项目日报 — 2026-12-05

## 1. 今日概览

ZeroClaw 今天处于**高开发活跃度**状态，有 50 个 PR 和 20 个 Issues 发生更新。最核心的主题是对**原生会话管理的全面重构**——贡献者 NiuBlibing 提交了六个 PR，在 daemon、gateway、RPC 和 channel 各层引入共享的 `NativeSessionHub`，旨在修复会话执行上下文跨越 Tokio 任务本地边界的问题。安全方面工作持续强劲推进，包括强制紧急停机（第一阶段）、MCP 工具描述清理，以及更新 wasmtime 依赖以修复 17 条 RUSTSEC 告警。今天没有发布新版本。项目整体健康状况良好，但重构浪潮构成了高风险变更窗口，需要仔细 review。

---

## 2. 版本发布

**今天无新版本发布。** 项目在过去 24 小时内没有打标签的版本。

---

## 3. 项目进展

### 今天合并/关闭的 PR（共 3 个）

| # | 标题 | 领域 | 重要程度 |
|---|------|------|----------|
| [#12688](https://github.com/zeroclaw-labs/zeroclaw/pull/12688) | fix(ci): 在各 workflow 中统一 nextest 安装方式 | CI | ✅ **高价值** — 在全部 8 处安装点统一使用 nextest v2.90.8（Linux CI、macOS/Windows 定时测试、advisory 测试），替换手动下载解压方式。 |
| [#12802](https://github.com/zeroclaw-labs/zeroclaw/pull/12802) | fix: status 和 dashboard 按每个 agent 报告内存选择器而非实际后端 | gateway/api | 修复 S2 回归：`GET /api/status?agent=<alias>` 和 dashboard 原本会报告 `sqlite`，而实际全局使用的是 PostgreSQL。 |

### 今天推进中的主要开放 PR（重点项）

| # | 标题 | 规模 | 重要程度 |
|---|------|------|----------|
| [#13071](https://github.com/zeroclaw-labs/zeroclaw/pull/13071) | refactor(gateway): 用原生会话源隔离 HTTP turns | XL | 在 gateway 分发层用 `NativeSessionHub` 隔离 HTTP/SSE turns，在 detached HTTP worker 内部重新建立。 |
| [#13070](https://github.com/zeroclaw-labs/zeroclaw/pull/13070) | refactor(channels): 向 turns 传播原生会话源 | XL | 在 channel dispatcher 启动 detached lane workers 之前捕获 daemon 代的类型擦除原生会话源；为每个 channel turn 重新隔离作用域。 |
| [#13069](https://github.com/zeroclaw-labs/zeroclaw/pull/13069) | refactor(gateway): 用原生会话源隔离 WebSocket turns | XL | 在所有 WebSocket agent turns 上应用 `NativeSessionHub`；在会话 host 辅助对象背后保留任务本地的实现。 |
| [#13068](https://github.com/zeroclaw-labs/zeroclaw/pull/13068) | refactor(rpc): 将原生会话执行转移到 turn tasks 中 | XL | 跨 RPC turn task 边界传递已准入的 `EngineTurnInput` 和 `SessionExecutionPort`。 |
| [#13067](https://github.com/zeroclaw-labs/zeroclaw/pull/13067) | refactor(daemon): 在各入口工厂间共享原生会话源 | — | 在 daemon 代组合层面（即使没有 gateway 时也）创建原生会话 hub；注入到 RPC context 和受监管的 channels 中。 |
| [#13065](https://github.com/zeroclaw-labs/zeroclaw/pull/13065) | refactor(composition): 每个 daemon 代共享原生会话 hub | XL | 将 `NativeSessionHub` 添加到 daemon 代的共享入站组合中；让受监管/独立 gateway 使用同一个 hub。 |
| [#13064](https://github.com/zeroclaw-labs/zeroclaw/pull/13064) | refactor(runtime): 暴露 host 会话绑定 | — | 暴露 `Agent::set_session_execution` 绑定，允许受信任的 host 在 agent 构建后 attach/clear `SessionExecutionPort`。 |
| [#13063](https://github.com/zeroclaw-labs/zeroclaw/pull/13063) | refactor(runtime): 通过会话执行隔离 agent turns | XL | 向 `AgentBuilder`/`Agent` 添加可选的 `SessionExecutionPort` 绑定；隔离普通 turns，使 runtime 捕获完整跟随 turn 而不重复。 |
| [#13060](https://github.com/zeroclaw-labs/zeroclaw/pull/13060) | refactor(runtime): 保持工具轮次结构化 | — | 在整个 runtime 工具轮管道中保留助手工具调用、推理和工具结果为类型化的 `ConversationMessage` 值；移除 XML/提示词携带的载体。 |
| [#13061](https://github.com/zeroclaw-labs/zeroclaw/pull/13061) | feat(tools): 添加 Perplexity 作为可选网页搜索提供者 | XL | **新功能**：添加 Perplexity API 作为搜索提供者——在 `[web_search]` 下设置 `search_provider = "perplexity"`。贡献者为 Perplexity 员工。 |
| [#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) | fix(security)!: 在 daemon 中强制执行紧急停机（#9390 第一阶段） | XL | 让运行中的 daemon 成为紧急停机状态的所有者（`EstopAuthority`）；`zeroclaw estop` 命令现在真正生效。**可能破坏兼容性**，影响外部 estop 消费者。 |
| [#12950](https://github.com/zeroclaw-labs/zeroclaw/pull/12950) | fix(mcp): 对不受信任的 MCP 工具描述进行隔离、清理和边界限制 | 高 | 新增 `sanitize_mcp_tool_description_text` 和 `wrap_mcp_tool_description`，对外部 MCP 服务器的工具描述进行 secret 模式清除和 control 字符剥离。 |
| [#13066](https://github.com/zeroclaw-labs/zeroclaw/pull/13066) | fix(deps): 将 wasmtime 栈升级到 48.0.11，修复 17 条 RUSTSEC 告警 | XS | 修复 14 条 wasmtime + 3 条 wasmtime-wasi-http 告警，其中两条 CVSS 9.8。 |
| [#12992](https://github.com/zeroclaw-labs/zeroclaw/pull/12992) | fix(runtime): 在工具调用流边界处标准化空白符 | L | 修复 dashboard 实时气泡中提供商轮次边界处因模型生成的成对换行符导致的拼接伪影。 |
| [#13031](https://github.com/zeroclaw-labs/zeroclaw/pull/13031) | refactor(security): 将 external_content 从 sop::types 解耦 | M | 打破 zeroclaw-runtime 中的 `security → sop` 定向循环；引入通用 `ContentSafety`、`screen`、`frame_untrusted`、`scan_untrusted`、`sanitize_untrusted` 原语。 |
| [#13030](https://github.com/zeroclaw-labs/zeroclaw/pull/13030) | fix(install): 仅对 gateway 构建提供浏览器设置 | S | 不含 `gateway` feature 的源码安装现在只提供 CLI 快速入门。 |

---

## 4. 社区热点话题

### 讨论最多的 Issues（按评论数排序）

| # | 标题 | 评论数 | 👍 | 话题 | 重要程度 |
|---|-------|--------|----|-------|----------|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | RFC：操作员托管服务凭证的受限使用 | **17** | 0 | 身份与访问 | 🔥 **最热话题。** 操作员需要授权 agent 执行任务，但不希望将凭证暴露给模型、chat、skill 文本或工具。本 RFC 驱动多个下游功能（#12373、#12447、#12490）。安全模型设计讨论活跃。 |
| [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | [Bug]：Skill review 和 skill creation 在 channel、webhook 或 gateway（Web UI）turns 中从不运行 | **8** | 0 | agent 循环 | ⚠️ **长期未解。** 学习循环仅在 CLI/cron 中运行；Matrix、webhook 和 gateway Web UI channel 均被排除。P2/高风险。 |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | [Feature]：仅写 WebUI 凭证管理和受限 secret 引用 | **6** | 0 | 身份与访问 | 依赖 secret 后端/catalog 基础功能。开发暂停，等待维护者决定基础架构方案。 |
| [#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) | [Bug]：不完整的终端响应可能被报告为成功 | **5** | 0 | agent 循环 | 🔴 **P1/S1。** 提供商可能在 turn 结束时没有给出可信的最终答案，而 runtime 仍呈现成功状态。进行中。 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | [Tracker]：将 zeroclaw-runtime 拆分为更小的 crate | **4** | **1** | 架构 | 运行时 crate 拆分的路线图 epic。唯一一个获得正面反应的 issue。 |

**潜在需求分析：**
- **安全与凭证管理**是压倒性的首要关切——前 5 个最热话题中有 4 个涉及身份与访问、secret 引用或受限凭证。社区正在推动操作员可控、对模型不可见的凭证处理机制。
- **多通道一致性**是痛点——agent 在 CLI 与 Matrix/webhook/gateway 之间的行为不一致，特别是 skill 学习方面。
- **架构解耦**有需求——运行时 crate 拆分倡议（#12697）是唯一一个获得正向反馈的 issue，表明社区对模块化有诉求。

---

## 5. 缺陷与稳定性

### 按严重程度排序的活跃 Bug

| 严重程度 | # | 标题 | 状态 | 有修复 PR？ | 备注 |
|----------|---|-------|------|-------------|------|
| 🔴 **S1 / P1** | [#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) | 不完整的终端响应被报告为成功 | open，进行中 | 无 | Runtime/daemon；提供商可能在没有最终答案时退出；委托方错误报告成功。 |
| 🟠 **S2 / 高** | [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | Skill review/creation 在非 CLI 通道中被跳过 | open，已确认 | 无 | 学习循环仅在 CLI/cron 中运行；影响 Matrix、webhook、gateway。 |
| 🟠 **S2 / 高** | [#12619](https://github.com/zeroclaw-labs/zeroclaw/issues/12619) | 会话状态写入失败后保持 `running` 直到重启 | open | 无 | Gateway 写入会话 turn 状态但丢弃结果；Stop 无法清除。 |
| 🟠 **S2 / P2** | [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802) | Status/dashboard 报告 sqlite 而非实际 PostgreSQL | **已关闭** | ✅ 是（隐式） | 今天合并的 PR 修复。 |
| 🟠 **S2 / P2** | [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | config migrate 保留了 `channels` 和 `channels_config` 两者，加载失败 | open | 无 | V3→V4 迁移，两个根节点同时存在。 |
| 🟡 **S3 / 轻微** | [#12746](https://github.com/zeroclaw-labs/zeroclaw/issues/12746) | 页面重连后 chat 焦点丢失 | open | 无 | 操作员重连场景；在 #11661 范围之外。 |
| 🟡 **S3 / 轻微** | [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) | 首次加载失败后 Live Logs 保持为空，直到手动刷新 | open | 无 | Web dashboard；首次失败后不重试。 |
| 🟡 **S3 / 轻微** | [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956) | 尝试停止后留下的空 skill 目录永久阻止该 skill 名称使用 | open | 无 | 自 #12845 起；名称跳过逻辑未清理废弃目录。 |

**稳定性评估：** 8 个活跃 bug，2 个高严重程度（S1/S2）未修复。会话状态管理（#12619）和通道一致性（#11332）代表系统性问题。今天没有报告崩溃级别的 bug。

---

## 6. 功能请求与路线图信号

### 活跃的 RFC 与重大功能提案

| # | 标题 | 类型 | 评论数 | 优先级信号 |
|---|-------|------|----------|-----------------|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | RFC：操作员托管服务凭证的受限使用 | RFC | 17 | 🔥 **路线图关键** — 驱动安全层变更 |
| [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) | Remote Files 工具，具备原生 host 集成和受限凭证授权 | RFC | 2 | 高 — 可选 Rust 工具，带操作员注册的远程根目录 |
| [#12494](https://github.com/zeroclaw-labs/zeroclaw/issues/12494) | RFC：每个 agent 隔离的开发构建运行器 | RFC | 1 | 安全 — 在共享 agent 进程中执行不受信任代码 |
| [#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447) | Wazuh 调查工具，具备受限凭证和清理后的证据 | Feature | 1 | SIEM 集成，只读操作有边界限制 |
| [#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) | [Tracker] 实现 RFC #11027 的接收方自主会话消息传递 | Tracker | 2 | 同一别名 enrolled 会话之间的 agent-to-agent 原生消息传递 |
| [#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) | 在会话选择器中为每个对话显示简短主题摘要 | Feature | 1 | UX — 为会话识别生成主题标签 |
| [#10285](https://github.com/zeroclaw-labs/zeroclaw/issues/10285) | 允许从 ZeroCode 重命名会话 | Feature | 1 | UX — 从 TUI 设置有意义的会话名称 |
| [#11677](https://github.com/zeroclaw-labs/zeroclaw/issues/11677) | 外部审批后恢复的 SOP 运行没有记录起始 turn 的工具授权 | Feature | 1 | 需要澄清 SOP 恢复时的工具授权契约 |

**预计下版本的候选功能：**
1. **Perplexity 网页搜索提供者**（#13061）— 已合并，可能在下个版本
2. **Daemon 紧急停机强制执行**（#12797）— 第一阶段完成，可能在下个版本完成
3. **MCP 工具描述清理**（#12950）— 安全修复，可能近期合并
4. **受限凭证基础设施**（#12422、#12373）— 社区需求强烈，依赖维护者决策

### 路线图追踪

| # | 标题 | 目的 |
|---|-------|---------|
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | 将 zeroclaw-runtime 拆分为更小的 crate | 协调运行时 crate 分解的 epic 追踪器 |
| [#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) | 实现 RFC #11027 的接收方自主会话消息传递 | RFC #11027 原生消息传递实现的批次追踪器 |
| [#12319](https://github.com/zeroclaw-labs/zeroclaw/issues/12319) | 追踪原生 XMPP 的重复 crate 允许额度 | #11847 合入前的决策追踪器 |

---

## 7. 用户反馈摘要

### 从 Issues 中识别的痛点

| 痛点 | 证据 | 严重程度 |
|------|------|----------|
| **Agent 在不同通道间行为不一致** — skill 学习仅在 CLI 中生效 | [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332)（8 条评论，2 个月） | 🟠 高 |
| **凭证泄露风险** — 操作员不愿让 agent 处理服务凭证 | [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)（17 条评论，最活跃） | 🔴 严重 |
| **会话状态持久化失败** — gateway 可能卡在 `running` 状态 | [#12619](https://github.com/zeroclaw-labs/zeroclaw/issues/12619) | 🟠 高 |
| **配置迁移脆弱** — V3/V4 配置根混用导致静默失败 | [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | 🟠 高 |
| **不受信任的 MCP 工具描述** — 外部服务器可在描述中注入 secret | [#12950](https://github.com/zeroclaw-labs/zeroclaw/pull/12950)（修复 PR） | 🟡 已修复 |
| **Web UI UX 缺陷** — Live Logs 失败后不恢复，重连后 chat 焦点丢失 | [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958)、[#12746](https://github.com/zeroclaw-labs/zeroclaw/issues/12746) | 🟡 轻微 |

### 积极信号

- **活跃的外部贡献**：Perplexity 员工直接贡献了网页搜索提供者集成（#13061），表明生态正在增长。
- **安全意识强的开发**：多个并发安全举措（estop、MCP 清理、wasmtime 更新、凭证作用域）表明安全态势成熟。
- **重构纪律良好**：六个 PR 的会话源系列表明是系统性架构思考，而非快速修补。

---

## 8. 积压关注

### 长期未响应或过期的重点项目

| # | 存续时间 | 标题 | 优先级 | 风险 | 关注点 |
|---|---------|-------|--------|------|---------|
| [#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) | 约 **4.5 个月**（7 月 27 日起） | 不完整的终端响应被报告为成功 | P1 | 高 | S1 工作流阻塞项；仅 5 条评论；需要维护者 review |
| [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | 约 **2 个月**（10 月 1 日起） | Skill review/creation 在非 CLI 通道中被跳过 | P2 | 高 | 通道一致性问题；8 条评论但无修复 PR |
| [#12619](https://github.com/zeroclaw-labs/zeroclaw/issues/12619) | 约 **2 周**（11 月 21 日起） | 会话状态写入失败后保持 `running` 直到重启 | Bug | 高 | 会话卡在 running 状态；仅 1 条评论 |
| [#12319](https://github.com/zeroclaw-labs/zeroclaw/issues/12319) | 约 **3 周**（11 月 9 日起） | 追踪原生 XMPP 的重复 crate 允许额度 | Decision | 中 | 阻塞 #11847 合入；需要明确维护者决策 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | 约 **2 周**（11 月 23 日起） | 将 zeroclaw-runtime 拆分为更小的 crate | Epic | 中 | 活跃工作但需要协调；唯一一个有 👍 的 issue |

### 需要维护者关注的 PR

| # | 存续时间 | 标题 | 规模 | 阻塞项 |
|---|---------|-------|------|--------|
| [#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) | 约 1 周 | fix(security)!: 在 daemon 中强制执行紧急停机（第一阶段） | XL | 可能破坏兼容性 — 需要 review/合入决策 |
| [#13061](https://github.com/zeroclaw-labs/zeroclaw/pull/13061) | 1 天 | feat(tools): 添加 Perplexity 作为可选网页搜索提供者 | XL | 新功能 — 外部贡献者；需要 review |
| [#13063–#13071](https://github.com/zeroclaw-labs/zeroclaw/pulls?q=is%3Apr+is%3Aopen+NiuBlibing) | 今天 | 6 个 PR 重构原生会话 hub | XL（×6） | **高风险重构** — 需要跨全部 6 个 PR 协调 review |

**积压风险评估：** 2 个 P1/P2 bug 开放 2–4.5 个月无修复 PR 是最令人担忧的积压项。会话 hub 重构系列（#13063–#13071）因涉及面广和横切特性，是最紧迫的 immediate review 优先级。

---

*本日报数据来源：ZeroClaw（zeroclaw-labs/zeroclaw）GitHub 数据，日期 2026-12-05。数据范围：20 个 Issues，50 个 PRs。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*