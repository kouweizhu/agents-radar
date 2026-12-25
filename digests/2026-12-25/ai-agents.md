# OpenClaw 生态日报 2026-12-25

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-25 02:44 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Output ONLY the translation, no preamble or explanation
2. Preserve all Markdown structure exactly
3. Keep URLs, links, numbers, dates, code references as-is
4. Keep project names, slugs, usernames, version tags, file paths unchanged
5. Use natural technical Chinese, appropriate for a Chinese developer newsletter

Let me translate section by section carefully:

Title and date stay the same format.

Section 1 - Overview: Translate narrative text, keep numbers and key terms
Section 2 - Releases: Keep version numbers, translate descriptions
Section 3 - Project Progress: Keep PR numbers and links, translate descriptions
Section 4 - Hot Topics: Keep issue numbers, translate titles and descriptions
Section 5 - Bugs: Keep issue numbers, translate titles
Section 6 - Feature Requests: Keep PR numbers, translate descriptions
Section 7 - User Feedback: Translate pain points and positive signals
Section 8 - Backlog Watch: Keep issue numbers, translate titles

Let me translate now:

---

# OpenClaw 项目简报 — 2026-12-25

---

## 1. 今日概览

OpenClaw 保持高度活跃，过去 24 小时内共有 **500 个 issue 和 500 个 PR 更新**，表明社区持续参与其中。Issue 中 400 个保持开放/活跃状态，100 个已关闭；184 个 PR 已合并或关闭。项目发布了 **v2026.12.20**（171 次提交、156 个 PR、67 位贡献者），同时推出了 beta 版 **v2026.12.21-beta.3**，标志着稳定性和功能方面的持续推进。关键的回归问题——尤其是 Gateway 在捕获外部插件时出现阻塞以及内存管理问题——仍然是讨论最热烈的话题，同时多个涉及安全敏感的 PR 正在等待 review。

---

## 2. 版本更新

### v2026.12.20（稳定版）
- **提交数：** 171 | **PR 数：** 156 | **贡献者：** 67
- 完整更新日志见 [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/20)

### v2026.12.21-beta.3（Beta）
- **Shell 授权：** 现在绑定到运行中的程序和脚本，扩大覆盖范围至独立分配和算

术循环（[#230695](https://github.com/openclaw/openclaw/issues/230695)、[#230699](https://github.com/openclaw/openclaw/issues/230699)、[#230900](https://github.com/openclaw/openclaw/issues/230900)）— 感谢 @joshavant 和 @eleqtrizit
- **只读请求：** 在 Gateway 重启后保持只读状态，改进了持久化机制
- 此版本无破坏性变更

---

## 3. 项目进展

### 今日合并/关闭的 PR
| PR | 描述 | 影响 |
|----|------|------|
| [#228097](https://github.com/openclaw/openclaw/pull/228097) | 发布每次冷存储分离计数并确认 | Session 状态 |
| [#232434](https://github.com/openclaw/openclaw/pull/232434) | 确保放大后的手机上仍可访问确认和过滤器 | 用户体验 |
| [#228133](https://github.com/openclaw/openclaw/pull/228133) | 在自动化和运行历史搜索中折叠希腊语词末 sigma | 用户体验 |
| [#227725](https://github.com/openclaw/openclaw/pull/227725) | 截断字符串时保留代理对（语音通话） | 用户体验 |

### 推进中的活跃 PR
- [#232177](https://github.com/openclaw/openclaw/pull/232177) — **修复

(sqlite)：防止 Gateway 关闭时写入过期 WAL** — 解决重启时的数据库损坏问题
- [#232123](https://github.com/openclaw/openclaw/pull/232123) — 停止在历史记录中发送 Claude 推理签名和空步骤
- [#231786](https://github.com/openclaw/openclaw/pull/231786) — **功能：追踪 Gateway 请求至 PostgreSQL 语句** — 重大可观测性改进
- [#232208](https://github.com/openclaw/openclaw/pull/232208) — **修复(exec)：用你批准的

文件和参数运行 shell 命令** — 涉及安全

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 优先级 | 核心主题 |
|-------|------|--------|--------|----------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | 捕获大型外部插件时 Gateway 阻塞数分钟（2026.9.6 回归） | 94 | **P0** | 性能回归 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | 短期记忆保留每晚清除已召回的条目 | 37 | P2 | 内存管理 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update 在激活期间让 Gateway 停止约 19 分钟 | 29 | P2 | CLI 稳定性 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Agent 运行期间插件加载每次都重新复制包 | 20 | P1 | 性能 |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | Android 通知体验改进：会话感知提醒、来源标签 | 20 | P2 | 用户体验（已拒绝） |

### 分析
**深层需求：** 社区高度关注近期版本中出现的**性能回归**问题。#160959（Gateway 捕获外部插件时阻塞数分钟）影响了使用外部插件的高级用户。内存管理（#150635、#159596）和插件加载性能（#211588）表明用户已触及扩展限制。#181662 突出了 Linux 系统上的安装和更新摩擦。

## 5. Bug 与稳定性

### 严重级别（P0-P1）
| Issue | 标题 | 严重程度 | 修复 PR |
|-------|------|----------|---------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | 捕获大型外部插件时 Gateway 阻塞数分钟 | 🦞 Diamond lobster | — |
| [#167280](https://github.com/openclaw/openclaw/issues/167280) | 会话控制器：Codex 回合上的 Stop 导致下一回合停滞数分钟 | 🦞 Diamond lobster | — |
| [#159799](https://github.com/openclaw/openclaw/issues/159799) | 字节上限历史合

水化导致转录窗口滑动、前缀缓存失效 | 🦞 Diamond lobster | — |

### 值得关注的 Bug
| Issue | 标题 | 影响 | 状态 |
|-------|------|------|------|
| [#182143](https://github.com/openclaw/openclaw/issues/182143) | 内存搜索 sqlite-vec KNN 为每个候选重新计算 vec_distance_cosine（每次查询约 1 秒） | 性能 | 开放 |
| [#163107](https://github.com/openclaw/openclaw/issues/163107) | HEIC 上的 view_image 失败，每次尝试泄漏 250–400 MB RSS | 内存泄漏 | 开放 |
| [#165663](https://github.com/openclaw/openclaw/issues/165663) | Gateway 生成的 worker 未被清理 → 高 CPU/RSS | 资源泄漏 | 开放 |
| [#223154](https://github.com/openclaw/openclaw/issues/223154) | Mattermost 私有频道自动化投递使用已归档频道会话 | 回归 | 已关闭 |

### 回归通知
- **#223154**（Mattermost 投递到已归档频道会话）已在 **v2026.12.11** 修复并关闭

---

## 6. 功能需求与路线图信号

### 高兴趣需求
| Issue | 标题 | 评论数 | 信号 |
|-------|------|--------|------|
| [#140213](https://github.com/openclaw/openclaw/issues/140213) | 允许多个策略别名解析到同一配置模型 | 15 | 运维灵活性 |
| [#216628](https://github.com/openclaw/openclaw/issues/216628) | A2A 出站消息工具仅返回任务 id；对方的回复无法送达发送方 | 8 | Agent 互操作 |

|
| [#231444](https://github.com/openclaw/openclaw/pull/231444) | 在 Labs 中通过本地模型按语义查找聊天（PR） | — | 语义搜索 |

### 新兴功能
- **语义聊天搜索**（#231444）：用户可以按语义而非关键词查找聊天——解决了长期存在的用户体验缺口
- **安装期间的桌面控制**（#232214）：在入门流程中提供测试和启用 Gateway 桌面控制的选项
- **PostgreSQL 追踪**（#231786）：启用数据库级可观测性以进行性能调试

### 近期可能的优先事项
1. 插件加载性能修复（多个 P1/P2 issue）
2. Session/维护存储边界改进
3. 多 agent 工作流的 A2A 协议增强

## 7. 用户反馈摘要

### 痛点
- **Linux 更新摩擦：** `npm update` 导致激活期间 Gateway 停机 19 分钟（[#181662](https://github.com/openclaw/openclaw/issues/181662)）
- **Android 连接：** Tailscale/Serve gateway 条目在短暂重启后数小时保持断开状态（[#231110](https://github.com/openclaw/openclaw/issues/231110)）
- **会话状态泄漏：** 长时间运行的会话出现上下文滑动、前缀缓存失效和内存压力（[#159799](https://github.com/openclaw/openclaw/issues/159799)）
- **Worker 清理：** Codex 应用服务器生成的 worker 未被清理，导致资源争用（[#165663](https://github.com/openclaw/openclaw/issues/165663)）

### 积极信号
- Beta 版中 Shell 授权改进表明对安全反馈的响应性（[#230695](https://github.com/openclaw/openclaw/issues/230695)）
- 重启后保持只读请求状态解决了可靠性问题
- Active Memory 功能尽管存在边缘案例问题，仍继续获得采用

## 8. 待办事项观察

### 长期未响应的重要 Issue（无 PR，需维护者介入）

维护者需要关注那些长时间未被响应的关键问题，这些涉及内存管理和稳定性修复。

### 缺乏修复路径的陈旧 Issue
| Issue | 标题 | 存在时间 | 备注 |
|-------|------|----------|------|
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | Android 通知体验改进 | ~3.5 个月 | **提案已拒绝** |
| [#103067](https://github.com/openclaw/openclaw/issues/103067) | 集中管理聊天会话命名 | ~5 个月 | 需产品决策 |
| [#179685](https://github.com/openclaw/openclaw/issues/179685) | IMAP 持久处理交接 | ~2 个月 | 已关闭 |

---

*生成日期：2026-12-25 | 数据来源：[OpenClaw GitHub](https://github.com/openclaw/openclaw)*</think>



---

## 横向生态对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese. Let me translate it carefully, maintaining all the formatting, tables, code references, and using natural technical Chinese.
</think>


# 个人 AI 助手与 Agent 开源生态
## 跨项目对比报告 — 2026-12-25

---

## 1. 生态总览

个人 AI 助手与 Agent 开源生态正处于高速增长阶段，所有被追踪的项目均展现出活跃的开发势头和问题响应能力。**OpenClaw** 以绝对活动量领先，每日更新 500 条 Issue 和 500 条 PR，随后是 **Hermes Agent**、**QwenPaw** 和 **ZeroClaw**，各自日均处理 50 条 PR —— 这是持续性贡献者参与度的有力信号。**IronClaw** 近期无任何活动，可能处于休眠状态。整个生态中，**安全加固**（沙箱隔离、依赖漏洞、权限模型）、**多平台可靠性**（Windows、macOS、Linux、WSL2）和**企业级就绪**（mTLS、审计追踪、细粒度权限）正在成为共同的技术关注点。该生态反映出一个日趋成熟的市场：各项目正从功能竞争转向可靠性和安全性的差异化竞争。

---

## 2. 活动量对比

| 项目 | Issue 更新 (24h) | 开放 / 已关闭 | PR 更新 (24h) | 开放 / 已合并 | 发版 (24h) | 健康评估 |
|---------|---------------------|---------------|-------------------|---------------|----------------|-------------------|
| **OpenClaw** | 500 | 400 / 100 | 500 | 316 / 184 | 2 (v2026.12.20, beta) | 🟡 中等风险 — 高速迭代，但存在 3 个月以上的 P0 待处理积压 |
| **Hermes Agent** | 50 | 48 / 2 | 50 | 31 / 19 | 3 (v1.1.1 + 2 个 canary) | 🟢 强劲 — 单次发版合并 45 条 PR，安全补丁响应积极 |
| **IronClaw** | 0 | — | 0 | — | 0 | 🔴 休眠 — 24 小时内无任何活动 |
| **QwenPaw** | 25 | 8 / 17 | 50 | 32 / 18 | 0 | 🟢 健康 — PR 吞吐量大，问题关闭活跃，新功能开发中 |
| **ZeroClaw** | 19 | 15 / 4 | 50 | 45 / 5 | 0 | 🟡 活跃 — 安全导向，v0.9.2 筹备中 |

**说明：**

- 活动指标反映过去 24 小时内 GitHub 上被更新的条目，而非总量
- "发版"仅统计正式稳定版；canary/nightly build 单独注明
- 健康评分综合考量迭代速度、缺陷严重级积压和社区响应表现

---

## 3. OpenClaw 的定位

### 相比同行的优势

| 维度 | OpenClaw | 对比 |
|-----------|----------|------------|
| **社区规模** | 最近一次发版 67 位贡献者，约 400 个活跃 open Issue | 最大贡献者池；Hermes Agent（~19 位 PR 审阅者）、QwenPaw（~5-10）、ZeroClaw（~8-12） |
| **发布节奏** | 24 小时内 2 个版本，含 stable + beta | 与 Hermes Agent 持平（3 个）；领先于 QwenPaw（0）和 ZeroClaw（0） |
| **功能广度** | Gateway、shell 审批、只读请求、recall、插件系统 | 平台覆盖范围最广；涵盖 agent 控制、记忆、多通道 |
| **缺陷多样性** | 跨平台（Linux、macOS、Android、Gateway、CLI） | 比任何同行都更宽的平台矩阵 |

### 技术路线差异

- **架构**：OpenClaw 作为**参考实现**，以 Gateway 为核心设计，与 QwenPaw 的容器原生路线和 ZeroClaw 的 Rust 运行时分离策略形成对比
- **安全模型**：Shell 审批与程序+脚本签名绑定（Hermes Agent 和 ZeroClaw 均独立推进类似的紧急制动和沙箱功能）
- **记忆策略**：OpenClaw 采用分层 recall（短期 + 长期）；ZeroClaw 使用数据库与 MEMORY.md 分离；QwenPaw 采用基于 skill 的记忆系统
- **扩展模型**：OpenClaw 强调插件生态和外部插件捕获；Hermes Agent 提供插件目录和 workflow v2.9.5；ZeroClaw 使用基于 TOML 定义的 skill 架构

### 社区规模对比

OpenClaw 掌握每次发版周期中最大的贡献者池（67 位贡献者、171 次提交、156 条 PR，仅 v2026.12.20）。这一规模带来：
- 更快的迭代，但协调开销更高
- 社区反馈中暴露的使用场景更加多样化
- 维护者审阅压力风险上升（多个 P0 缺陷已存在约 3 个月）

---

## 4. 共同技术聚焦领域

跨项目来看，以下几个需求正在成为共同优先事项：

### A. 安全加固（所有项目）

| 项目 | 安全重点 | 证据 |
|---------|---------------|----------|
| **OpenClaw** | Shell 审批契约、只读请求持久化 | v2026.12.21-beta.3 发版说明 |
| **Hermes Agent** | mTLS 支持、skills-hub 对外部标识符采用 fail-closed、parse5 GHSA 补丁（4 条并发 PR） | PR #158068、#117925、#176128 |
| **ZeroClaw** | S0 安全缺陷：委托沙箱隔离、seatbelt profile 正则、逐 skill 权限 | Issue #12302、#12137、#5775 |
| **QwenPaw** | Skill 混淆与 payload 检测、沙箱进程/内存上限 | PR #9453、#9478 |

**共同需求**：在 skill/plugin/agent 层面实现细粒度权限模型，而非全局开关。每个项目都在独立探索相同的架构需求。

### B. 多平台可靠性（OpenClaw、Hermes Agent、ZeroClaw、QwenPaw）

| 平台 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|----------|----------|-------------|---------|----------|
| Windows | npm update 19 分钟阻塞，文件路径损坏 | PATH 冲突、MSIX 通知问题、VC runtime DLL 缺失 | send_file_to_user Windows 文件损坏 | — |
| macOS | Android 通知（被拒绝） | Node PATH 污染、gateway 服务 Node 版本不匹配 | — | Seatbelt 沙箱正则转义错误 |
| Linux | — | — | 模型选择器 UI 循环 | 二进制大小上限（0.7 MB，低于 64 MiB） |
| WSL2 | — | Bot Screen 误报导致 desktop stopped | — | — |

**共同需求**：覆盖 OS × Shell × 部署类型的完整 CI/CD 测试矩阵。四个活跃项目均在待处理积压中积累了平台特定缺陷。

### C. 企业级就绪（Hermes Agent、ZeroClaw）

| 功能 | Hermes Agent | ZeroClaw |
|---------|-------------|----------|
| mTLS 客户端证书 | #158068（进行中） | — |
| 审计追踪/日志 | — | 画布帧持久化跨重启数据丢失 S0（#13620） |
| 紧急制动守护进程 | — | #12797 第一阶段已合并，#9390 进行中 |
| 细粒度权限 | — | #5775 逐 skill 安全（P2，8 个月积压） |

**共同需求**：具备可验证执行边界和审计能力的合规就绪部署。

### D. 记忆与上下文管理（OpenClaw、ZeroClaw、QwenPaw）

| 问题 | OpenClaw | ZeroClaw | QwenPaw |
|---------|----------|----------|---------|
| 记忆隔离 | 短期 recall 每夜驱逐条目（#150635） | 数据库记忆 vs MEMORY.md 边界不清（#13686） | 记忆写入模型选择器循环（#9256） |
| 会话持久化 | Gateway 在大型插件上阻塞（#160959） | 画布帧跨重启持久化（#11428） | 统一聊天与运行恢复（#9425） |
| 上下文边界 | — | 启动时 transcript 上限（#12279） | 孤儿 DB 行导致工作区启动失败（#9215） |

**共同需求**：可预测的记忆预算、跨重启的会话连续性，以及对临时上下文与持久化上下文的清晰用户界面区分。

---

## 5. 差异化分析

### 功能聚焦对比

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|-------------|---------|----------|
| **核心优势** | 以 Gateway 为中心的 agent 编排 | 桌面+移动跨平台 | 容器原生的开发者工具链 | Rust 优先的安全运行时 |
| **主要接口** | Gateway 守护进程、shell、CLI | 桌面应用、移动端、TUI | Web 控制台、MCP Hub | 守护进程、CLI、Web 控制面板 |
| **目标用户** | 高级用户、自托管部署 | 桌面为中心的 AI 用户、移动端 | Docker/流水线开发者 | 安全意识运维人员、企业 |
| **Agent 模型** | 带 recall 分层的多模型架构 | Provider 抽象（Claude、Gemini 等） | 带 skill 系统的多 Provider | V4 agent 支持模型切换 |
| **扩展模型** | 外部插件 + Gateway 捕获 | 插件目录 + workflow v2.9.5 | TOML 定义的 skills | 通过 argv 声明的 skills |
| **独特差异化** | A2A 多 agent 协议、recall 分层 | mTLS 企业支持、跨平台桌面 | MCP Hub 集成、Docker 工作流 | Seatbelt 沙箱（macOS）、有限委托 |

### 技术架构差异

| 方面 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|-------------|---------|----------|
| **语言** | Python 为主 | Node.js + Web 技术栈 | Python | Rust（zeroclaw-runtime） |
| **存储** | SQLite + Gateway store | SQLite + workspace 文件 | transcript_catalog.db | 结构化数据库 + MEMORY.md |
| **编排** | 带 MCP bridge 的 Gateway 守护进程 | 桌面优先，远程 gateway 可选 | 容器隔离的 agent worker | 带 V4 agent 协议的守护进程 |
| **发版模式** | Beta + stable 双轨 | Stable + canary 每日 | 滚动发布，稀疏 | 里程碑驱动（v0.9.2） |
| **CI/CD 成熟度** | 高 — 日处理 500 PR 能力 | 高 — 24 小时内 3 次发版 | 中 — 发布稀疏 | 中 — 里程碑驱动 |

---

## 6. 社区动能与成熟度

### 活动层级

**第一梯队 — 高速迭代（500+ 更新/天）**
- **OpenClaw**：500 条 Issue + 500 条 PR/天。贡献者规模庞大，但 P0 缺陷已存在 3 个月以上，表明安全关键审阅环节存在压力。

**第二梯队 — 活跃开发（50 更新/天）**
- **Hermes Agent**：50 条 Issue + 50 条 PR/天。健康度与活动量比最佳——单次发版合并 45 条 PR，安全补丁响应积极，首次贡献者引导（ykakade 的首批 PR）。对社区反馈响应迅速。
- **QwenPaw**：25 条 Issue + 50 条 PR/天。PR 吞吐量大，问题关闭纪律强（24 小时内解决 17 个 Issue）。大型功能 PR 进行中（#9425，XXXL）。
- **ZeroClaw**：19 条 Issue + 50 条 PR/天。PR 管道大量积压在 open 状态（45 open，5 closed），表明审阅瓶颈或有意向 v0.9.2 集中合并。

**第三梯队 — 休眠**
- **IronClaw**：24 小时内无活动。可能已停止维护或处于深度冻结状态。

### 成熟度指标

| 指标 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|-------------|---------|----------|
| 发布节奏 | 每周+ | 每日（canary）+ 每两周 | 滚动发布，稀疏 | 里程碑驱动（约每月） |
| 安全响应 | 被动（3 个月以上 P0 积压） | 主动（4 条并发 advisory PR） | 被动（skill 扫描器新建） | 主动（S0-S2 严重级分诊） |
| 依赖管理 | 标准 | 高（audit 过滤器、parse5 快速通道） | 中等 | 中等 |
| 待办管理 | 承压（3 个月 P0 积压） | 健康（响应式合并） | 中等（~65 天 PR 陈旧） | 中等（epic 追踪活跃） |
| 首次贡献者 | 高（每版本 67 位贡献者） | 活跃（ykakade onboarding） | 中等 | 低 |

---

## 7. 趋势信号

以下模式从跨项目社区反馈中浮现，对 AI agent 开发者和决策者具有参考价值：

### A. 安全已成为基本门槛
每个项目都在独立投入沙箱、权限模型和依赖漏洞管理。**逐 skill/逐 plugin 权限控制**在多个项目中同步出现，表明整个生态认识到 agent 与外部工具、文件系统、网络交互时需要细粒度访问控制。在此平台上构建的开发者和组织应预期更严格的安全模型，并应显式声明 skill/plugin 的资源需求。

### B. 多平台可靠性存在系统性缺口
四个活跃项目都携带涵盖 Windows、macOS、Linux 和 WSL2 的平台特定缺陷。累积证据表明**跨平台测试基础设施建设是整个生态的共同短板**。在异构环境中部署 agent 的组织，应为平台特定配置和监控预留预算。

### C. 企业级就绪正在兴起
Hermes Agent 的 mTLS 支持（#158068）、ZeroClaw 的紧急制动守护进程（#12797）以及 OpenClaw 的 shell 审批契约，共同指向**生产/部署需求**正在成为差异化因素，这在早期版本中是不存在的。接下来的 6-12 个月，审计日志、RBAC、合规导出等企业级特性可能成为关键竞争维度。

### D. 记忆与上下文预算已成普遍痛点
会话 transcript 完整性、记忆驱逐策略和上下文边界出现在所有项目中。这反映出**agent 长期任务与确定性资源消耗之间的根本矛盾**。开发者应规划明确的上下文窗口管理策略，而非依赖隐式截断。

### E. MCP（Model Context Protocol）采用正在加速
QwenPaw 的 MCP Hub、OpenClaw 的 Gateway 插件捕获以及 Hermes Agent 的 MCP 服务器 OAuth 改进，均表明 **MCP 正在成为 agent 工具集成的标准中间层**。整个生态正在向 MCP 收敛，类似于 npm/yarn 成为 JavaScript 包管理标准的历程。

### F. 桌面作为一等部署目标
Hermes Agent 和 OpenClaw 均大力投资桌面部署体验（Hermes Agent：macOS/Windows/Linux 桌面；OpenClaw：Android 通知、Gateway 桌面控制）。这表明**个人 AI 助手正越来越被视为持久化桌面应用**，而非仅仅是 CLI 工具或 Web 服务。

### G. Rust 正在向安全关键组件渗透
ZeroClaw 基于 Rust 的运行时和沙箱（Seatbelt profile 强制执行）表明，**Rust 正在 agent 运行时中获得关注**，尤其在内存安全不可妥协的场景中。这与行业向内存安全语言迁移的趋势一致。

---

*本报告基于 OpenClaw、Hermes Agent、IronClaw、QwenPaw 和 ZeroClaw 的 2026-12-25 社区摘要数据生成。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this technical report about the Hermes Agent project into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve all Markdown structure exactly
3. Keep URLs, code, numbers, dates, version tags, etc. verbatim
4. Use natural technical Chinese appropriate for a Chinese developer newsletter

Let me carefully translate this, paying attention to technical terminology and maintaining the exact formatting.
</think>


# Hermes Agent 项目日报 — 2026-12-25

---

## 1. 今日概览

圣诞节的 Hermès Agent 依然保持高活跃度，过去 24 小时内有 **50 个 Issue 和 50 个 PR 更新**，并发布了 **三个新版本**（v1.1.1 稳定版及两个 canary 构建）。今日合并了 19 个 PR——这是自 v1.1.0 以来单日合并量最大的一波——共收录了 45 个 PR，覆盖全部分发渠道。

当前 Issue 待处理量大（48 个 open），但分诊质量较高，P1/P2 标注一致。工作的重点集中在 **桌面端稳定性**（会话路由、启动契约、UI 面板渲染）、**依赖加固**（parse5 安全补丁、终端 cwd 处理）和 **平台可靠性**（Windows MSIX 通知、macOS 网关 Node 路径解析）。

---

## 2. 版本发布

### v1.1.1 — 稳定补丁版本
**发布日期：** 2026 年 12 月 24 日

> **补丁版本。** 修复了 Hermes 移动端 App 连接 v1.1.0 网关时的登录问题。收录了自 v1.1.0 以来合并的 **45 个 PR**，覆盖全部分发渠道。

| 渠道 | 安装包 |
|---|---|
| macOS | `.dmg`、`.zip`（Apple Silicon） |
| Windows | 安装程序 |
| Linux | AppImage |

**影响范围：** 使用 Hermes 移动端 App（连接 v1.1.0 网关）的用户此前无法认证，现已修复。版本说明在提供的数据中似有截断，但涉及范围（45 个 PR）表明内部改进广泛。

| 链接 | [NousResearch/hermes-agent Release v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1) |

---

### Canary 构建（2026 年 12 月 24 日）
今日发布两个 canary 构建，均基于 v1.1.1：

| 构建 ID | 说明 |
|---|---|
| `canary.20261224T205128Z-v1.1.1` | v1.1.1 的后期 canary 构建 |
| `canary.20261224T064601Z-v1.1.0` | 基于 v1.1.0 的早期 canary |

这表明主分支和 v1.1.0 分支的夜间 CI 流水线均在正常执行。

---

## 3. 项目进展

### 已合并 / 已关闭的 PR（19 个，重要项）

| PR | 描述 | 状态 |
|---|---|---|
| **#117925** | `fix(skills-hub): fail closed on foreign identifiers; allow singular reference/support dir` — 在当前 main 分支重建，弃用自定义解析器，改用可信的 `GitHubSource.fetch()` | ✅ 已关闭 |
| **#176107** | `fix(tui-gateway): keep stderr diagnostics alive when the peer closes` — 避免 TUI 父进程退出时触发 `ValueError: I/O operation on closed file` | 🟡 Open |
| **#176117** | `fix(desktop): restore the four-value launch-options contract` — 通过恢复向后兼容的 4 元组解包修复 #125852 | 🟡 Open |
| **#176127** | `fix(gateway): macOS app's gateway service uses the app's Node, not one an old install left` — 避免 git 安装残留的 Node 污染 macOS App 的 PATH | 🟡 Open |
| **#176121** | `perf(files): skip full-tree hidden probes on broad search roots` — **在大范围搜索场景下约 10 倍性能提升**；避免在每次首页内容搜索后触发隐藏文件扫描 | 🟡 Open |
| **#176124** | Bug fix: 修改 MCP server 的 OAuth 客户端密钥后，现在会保持用户登录状态并自动重连 | 🟡 Open |
| **#176119** | 桌面端和浏览器终端面板不再错误地冒充启动 Hermes 的外层终端 | 🟡 Open |

### 依赖安全补丁（4 个 PR 进行中）

| PR | 漏洞 | 严重程度 | 措施 |
|---|---|---|---|
| **#176128** | `parse5 < 8.1.1` — GHSA-wp8c-jm64-5g84（连续低位代理引发 RangeError） | **高危** | 更新 workspace、docs、photon sidecar 的 lock 文件 |
| **#174465** | 同上 parse5 漏洞 | 高危 | 更新 `jsdom` 和 `hast-util-from-html` 的 parse5 版本 |
| **#174375** | 同上 parse5 漏洞（Dependabot） | 高危 | 更新 docs app 的 parse5 及 `hast-util-raw` |
| **#176000** | 三个审计过滤器（GHSA-wp8c-…、GHSA-g3hv-…、GHSA-c859-…） | 多级别 | 刷新 `pnpm-lock.yaml`，移除 override |
| **#175090** | 终端 cwd 控制行处理 + 依赖漏洞 | 安全 | 加固 cwd 处理，修复漏洞 |

### 功能推进

| PR | 功能 | 说明 |
|---|---|---|
| **#158068** | **mTLS（双向 TLS）支持** | 在 `config.yaml` 中新增 `agent.mtls` 配置块；为模型端点和需要 mTLS 的远程 MCP server 启用客户端证书。移植自 #22479。 |
| **#146695** | **Draft-07 元组工具 Schema** | 使用 `items: [int, int]` 的 MCP/插件工具不再导致 Claude 和 Kimi 返回 400。移植自 #63674。 |
| **#176129** | **Codex 提示缓存路由** | 恢复 helper 调用和摘要的路由头；修复压缩时的会话标识符丢失问题。 |
| **#176113** | **插件会话导航** | 允许插件通过 `host.openSession(id, { focus: 'approval', requestId })` 聚焦特定待审批项。 |
| **#170602** | **hermes-workflows v2.9.5** | 更新 plugin catalog 对最新 workflow 版本的 pin。 |

---

## 4. 社区热点

### 讨论最活跃的 Issue（按评论数）

| # | Issue | 评论数 | 主题 |
|---|---|---|---|
| **#125852** | [`_desktop_launch_options()` 返回签名发生破坏性变更，导致 Omarchy 的封装器崩溃](https://github.com/NousResearch/hermes-agent/issues/125852) | **9** | **外部 API 契约违约** — 第 5 个返回值被添加到了外部启动器（Omarchy 4.0.0.alpha 已硬编码 4 元组解包）之后。修复 PR #176117 已提交。 |
| **#175915** | [升级后聊天面板黑屏](https://github.com/NousResearch/hermes-agent/issues/175915) | **7** | **UI 回归** — 仪表盘渲染 bug，截图可见；由近期升级触发。影响 Web App 聊天面板。 |
| **#55134** | [Bedrock Converse：图片工具结果被扁平化为 base64，模型无法看到](https://github.com/NousResearch/hermes-agent/issues/55134) | **7** | **Bedrock provider 缺陷** — 多模态工具结果被 JSON-dump 成文本而非结构化数据；模型看不到图片。 |
| **#18809** | [`os.walk(followlinks=True)` 可能在循环符号链接上死循环](https://github.com/NousResearch/hermes-agent/issues/18809) | **7** | **可靠性 / 死循环风险** — `iter_skill_index_files()` 缺少循环检测。今日已关闭（已修复）。 |
| **#128527** | [Bot Screen 错误报告桌面已停止（WSL2 进程创建时间漂移）](https://github.com/NousResearch/hermes-agent/issues/128527) | **6** | **WSL2 PID 重用误判** — `create_time()` 漂移导致存活的桌面被标记为已停止。 |

**分析：** 置顶 Issue（#125852）凸显了一个反复出现的模式：**外部生态系统兼容性**。Hermes Agent 正被下游发行版（Omarchy）嵌入，其启动器消费内部 API 时没有版本保护。Bedrock 图片问题（#55134）反映了多模态工作负载需求的增长。WSL2 问题（#128527）表明需要跨 Windows+WSL 边界的更鲁棒的进程身份验证。

### 关注度最高的 PR（按近期热度）

| PR | 描述 | 主题 |
|---|---|---|
| **#176117** | 恢复 4 值 `launch_options` 契约 | 桌面端生态系统兼容性（关联 #125852） |
| **#176121** | 在大范围搜索根上跳过全树隐藏探测 | 性能（声称 10 倍提升） |
| **#158068** | MCP 端点和 MCP server 的 mTLS 支持 | 企业级 / 安全功能 |
| **#176107** | TUI 对等端关闭时保持 stderr 诊断存活 | 可靠性 / 诊断 |

---

## 5. Bug 与稳定性

**按严重程度排序（P2 = 高，P3 = 中）：**

| 严重程度 | 数量 | 关键项 |
|---|---|---|
| **P1** | 0 | 本日无 |
| **P2** | ~25 | 见下文 |
| **P3** | ~10 | 见下文 |

### P2 Bug（高优先级）

| # | Bug | 组件 | 状态 | 修复 PR |
|---|---|---|---|---|
| **#125852** | `_desktop_launch_options()` 4 元组契约被破坏 → 外部启动器崩溃 | CLI / Desktop | Open | **#176117** |
| **#175915** | 升级后聊天面板黑屏 | Dashboard / Webapp | Open | — |
| **#55134** | Bedrock：图片工具结果被扁平化为 base64，模型不可见 | Agent / Bedrock | Open | — |
| **#128527** | Bot Screen 在 WSL2 上误报"桌面已停止" | Tools / Bot Desktop | Open | — |
| **#153962** | 本地 Ollama 模型通过 Hermes 发出格式错误的工具调用（直连 API 正常） | Agent / Tools / Ollama | Open | — |
| **#160037** | `/stop` 遗漏了 detach 和异步接纳之间的后台 `delegate_task` 子任务 | Agent / Tools / Delegate | Open | — |
| **#153394** | 桌面 Bot Mode 标签页在切换连接后卡住"Wrong backend"错误 | Desktop / Sessions | Open | — |
| **#171703** | `@session:` 链接到其他网关的会话时失败，报"无法解析会话所有者" | Desktop / Sessions | Open | — |
| **#127688** | Bot Screen 启动器调用了网关 PATH 中不相关的 `od` → Xauthority cookie 为空 | Tools / Bot Desktop | Open | — |
| **#175725** | Windows 更新：网关重启失败时不重试；待处理的重启在仪表盘中不可见 | CLI / Desktop / Windows | Open | — |
| **#157962** | Windows：较旧的 `MSVCP140.dll` 导致网关崩溃（0xC0000005）；需要分阶段引入 VC 运行时 | Desktop / Windows | Open | — |
| **#154900** | 桌面端更新在"正在准备 Node 依赖"阶段卡住数小时 — `@electron/get` 忽略代理设置 | CLI / Windows | Open | — |
| **#17978** | 内部工具缺少统一的代理支持（httpx/requests/Chrome 均不遵守环境变量代理） | Tools / Browser / Web / MCP / Vision / TTS | Open | — |

### 值得关注的 P3 Bug

| # | Bug | 组件 |
|---|---|---|
| **#18809** | 循环符号链接导致 `os.walk` 死循环 | Agent / Skills |
| **#146807** | `/stop` 取消了异步子 agent 但完成通知重启了被取消的任务 | Gateway / Delegate / Feishu |
| **#69732** | ACP stdio 文件工具在 Windows 上死锁 — 缺少 `stdin=DEVNULL` | ACP / Tools / File / Windows |
| **#164688** | Anthropic `credits_required` 计费问题被报告为限速，默默回退 | Agent / Anthropic / 计费 |
| **#166534** | 桌面端轮次时长页脚显示 88:33（实际约 22 秒）（过时 origin + 缺少小时字段） | Desktop / Chat |

**稳定性评估：** 代码库当前处于 **中等稳定性压力** 下。25+ 个 open 的 P2 bug 包含多个平台特定回归（Windows MSIX、macOS Node 路径解析、WSL2 进程追踪）和一组不断增长的跨平台集成问题（Ollama 本地模型、Bedrock 多模态、Feishu 委托）。依赖安全补丁（#176128、#174465、#174375）正在快速推进，这是积极信号。

---

## 6. 需求与路线图信号

### 用户需求（按互动量排序）

| # | 需求 | 评论数 | 赞同 | 组件 |
|---|---|---|---|---|
| **#82952** | **审批 UX**：在批准危险操作前显示完整格式化的命令和统一 diff | 2 | 0 | CLI / TUI / Desktop |
| **#17978** | **统一代理支持**：所有内部工具（httpx、requests、Chromium、MCP、Vision、TTS）均遵循环境变量代理 | 2 | 👍 3 | Tools（跨组件） |
| **#171828** | Windows MSIX 通知应打开相关会话，而非仅重新启动 App | 2 | 👍 1 | Desktop / Windows / Shell |

### 今日合并的功能 PR

| PR | 功能 | 重要性 |
|---|---|---|
| **#158068** | **mTLS 客户端证书支持** | 对私有模型端点和安全 MCP server 的企业级部署意义重大 |
| **#146695** | **Draft-07 元组工具 Schema** | 扩大 MCP 和插件工具 schema 的兼容范围，避免 API 拒绝 |
| **#176129** | **Codex 提示缓存路由** | 改善 OpenAI Codex helper 调用和摘要的压缩与会话处理 |
| **#176113** | **插件会话导航与审批聚焦** | 改善插件到 UI 的审批流程集成 |

### 路线图信号分析

结合 Issue 和 PR 数据，趋势研判如下：

1. **企业级 / 安全加固** 正在加速（mTLS、依赖漏洞修复、OAuth 密钥轮换、终端 cwd 处理）。可能是 v1.2 的主题方向。
2. **桌面端多网关 / 多会话** 可靠性已被确认为痛点（#153394、#171703、#176113）。预计下个 Sprint 会话所有权和跨网关路由将得到改进。
3. **本地 / 离线 AI**（Ollama，#153962）仍是重点用例，但目前 **被 P2 bug 阻塞**。预计下个 Sprint 优先处理。
4. **代理支持**（#17978，3 个 👍）按赞同数是需求最强的增强项，尽管只有 2 条评论——表明存在大量沉默需求。
5. **审批 UX**（#82952）有清晰的用户需求（见详细问题描述），且规格完善。

---

## 7. 用户反馈摘要

### 痛点（来自 Issue 报告）

| 主题 | 证据 | 频率 |
|---|---|---|
| **Windows 可靠性** | MSIX 通知不打开会话（#171828），更新卡住数小时（#154900），旧 DLL 导致网关崩溃（#157962），WSL2 误判（#128527），`od` PATH 冲突（#127688） | 高 — 5+ 个独立问题 |
| **桌面端会话管理** | 跨网关会话链接失败（#171703），Bot Mode 标签卡住错误（#153394），轮次时长显示错误（#166534），插件面板 UI bug（#172602） | 高 — 4+ 个独立问题 |
| **本地模型集成** | Ollama 格式错误的工具调用阻止完全本地化的 agent 使用（#153962）—— 被描述为"核心用例"（隐私优先、离线、无需 API key） | 对特定用户群至关重要 |
| **更新体验** | Windows 更新在网关宕机时不重试，且仪表盘无可见提示（#175725）；PATH 配置在非默认 shell 下失败（#154769） | 中 |
| **工具可靠性** | Bedrock 图片结果不可见（#55134），符号链接死循环（#18809），ACP 文件工具在 Windows 上死锁（#69732），代理失败静默丢弃请求（#17978） | 中高 |

### 正面信号

- **发布节奏健康**：24 小时内 3 个版本，展示了活跃的 CI/CD 和快速迭代能力。
- **安全响应及时**：4 个并发 PR 处理 parse5 漏洞（高危），表明安全实践成熟。
- **社区参与积极**：Issue 报告附有截图、日志、版本号等详细复现信息，说明用户群活跃且专业。
- **mTLS 功能**（#158068）直接响应了私有端点访问的企业级需求。

---

## 8. 积压关注

值得重视、长期未解决或存在被忽视风险的 Issue 或 PR：

| # | 条目 | 存在时间 | 状态 | 风险 |
|---|---|---|---|---|
| **#17978** | 统一代理支持（所有内部工具） | 约 8 个月（2026 年 4 月起） | Open | 3 个赞同但仅 2 条评论——可能分诊不足。影响所有需要代理的环境。 |
| **#55134** | Bedrock 图片工具结果被扁平化 | 约 6 个月（2026 年 6 月起） | Open | 阻塞 Bedrock 上的多模态工具使用。当前无修复 PR。 |
| **#153962** | Ollama 格式错误的工具调用 | 约 1.5 个月 | Open | 阻塞"完全本地化"这一核心用例。当前无可见的修复 PR。 |
| **#158068** | mTLS 支持 | 约 1 个月（2026 年 11 月起） | Open | 大型功能；需在 v1.2 前优先 review。 |
| **#128527** | WSL2 Bot Screen 误判 | 约 3 个月 | Open | 影响日益增长的 Windows + WSL2 + Linux 开发用户群体。 |
| **#154900** | 桌面端更新卡住数小时 | 约 1.5 个月 | Open | Windows 更新 UX 差；静默挂起数小时无进度。 |
| **#125852** | 4 元组契约被破坏 | 约 3 个月 | Open | 修复 PR #176117 已就绪——需要 review 并合并。 |
| **#158943** | 启动时 venv 同步丢失 `hermes pm install --extra` 的 extras | 约 1 个月 | Open | 影响使用自定义 extras 的 Docker/生产部署。 |
| **#160037** | `/stop` 与后台 delegate 任务之间的竞态 | 约 1 个月 | Open | 子任务生命周期逻辑 bug；可能导致数据丢失或僵尸进程。 |
| **#162079** | 任务库：仅摘要完成时 `result` 为 NULL；归档任务无法回填 | 约 1 个月 | Open | 任务归档的数据完整性问题。 |

### 维护风险项

- **依赖债务**：workspace、docs、photon sidecar 的多个 lockfile 需要同步更新 parse5——这表明多包协调复杂，未来可能出现漏洞修复延迟。
- **平台碎片化**：平台特定 bug 数量多（Windows：5+，macOS：1，WSL2：1），说明测试覆盖在 OS × 部署类型 × Shell 矩阵上存在盲区。
- **外部 API 漂移**：Issue #125852 表明内部函数签名实际上已成为嵌入式/分发部署的公共 API。建立正式的内部 API 稳定性策略将减少此类回归。

---

*日报基于 2026-12-25 的 Hermes Agent（NousResearch/hermes-agent）活动数据生成。所有 GitHub 链接均指向 `NousResearch/hermes-agent` 仓库。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Use natural technical Chinese
4. Keep project names, URLs, usernames, version tags, etc. in their original form

Let me translate this carefully, maintaining the technical accuracy and natural Chinese flow.

Key things to translate:
- Headings
- Tables (including column headers and content)
- List items
- Paragraphs
- Keep code/numbers/URLs/mentions as-is
- Use appropriate Chinese punctuation

Let me go through section by section:

1. Title and date
2. Section 1: Today's Overview
3. Section 2: Releases
4. Section 3: Project Progress
5. Section 4: Community Hot Topics
6. Section 5: Bugs & Stability
7. Section 6: Feature Requests & Roadmap Signals
8. Section 7: User Feedback Summary
9. Section 8: Backlog Watch
10. Footer

I need to use Chinese punctuation style (，。：；？！"") and maintain the technical register.
</think>


# QwenPaw 项目日报 — 2026-12-25

---

## 一、今日概览

12 月 25 日，QwenPaw 开发活跃度较高，过去 24 小时内共有 25 个 Issue 和 50 个 PR 发生更新。项目解决了 17 个 Issue，合并/关闭了 18 个 PR，表明当前处于积极的缺陷修复和功能开发阶段。今日未发布新版本，但一个大型新功能 PR（#9425）正在积极开发中，将引入可选的统一对话界面及运行恢复机制。社区参与度高，Feature 讨论（#8071、#8808）和关键稳定性修复持续推进。整体来看，项目状态健康，维护者积极审查和合并来自前端（Console）、后端、安全及系统层面的贡献。

---

## 二、版本发布

**今日无新版本**发布。

当前最新稳定版本仍为 **v2.3.1**。建议用户关注 [releases 页面](https://github.com/agentscope-ai/QwenPaw/releases) 以获取后续更新。

---

## 三、项目进展

### 今日合并/关闭的 PR

| PR | 作者 | 描述 | 状态 |
|---|---|---|---|
| [#9462](https://github.com/agentscope-ai/QwenPaw/pull/9462) | JasonleeQAQ | fix(console): 在回放存储中检测 turn 元数据之后的 response 事件 | Closed |
| [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213) | Hanaroku152 | docs(agents): 指南——并行前台委托 | Closed |

### 正在开发中的重要 Open PR

| PR | 作者 | 规模 | 描述 |
|---|---|---|---|
| [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | zhaozhuang521 | XXXL | **feat(console): 添加可选的统一对话界面，支持运行恢复和按会话的工具隔离** — Console 界面重大重构，支持跨 Agent 切换、页面刷新和断线重连时会话持久化 |
| [#9479](https://github.com/agentscope-ai/QwenPaw/pull/9479) | AGImentu | XS | fix(console): 打开分页对话历史时避免 1 像素跳动 |
| [#9414](https://github.com/agentscope-ai/QwenPaw/pull/9414) | weweeeeee | XL | fix(tasks): 强化后台任务通知的所有权与策略执行 |
| [#9478](https://github.com/agentscope-ai/QwenPaw/pull/9478) | ykakade | L | feat(sandbox): 在 Linux 上强制执行进程数和内存上限 |
| [#9477](https://github.com/agentscope-ai/QwenPaw/pull/9477) | ykakade | M | fix(agents): 保持派生 Worker 使用选定的模型 |
| [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) | yan-debuger | M | feat(security): 在 Skill 中识别伪装文本和远程载荷 |
| [#9476](https://github.com/agentscope-ai/QwenPaw/pull/9476) | AGImentu | S | fix(console): 切换对话时保持模型触发器稳定 |
| [#9475](https://github.com/agentscope-ai/QwenPaw/pull/9475) | AGImentu | XS | fix(console): 重新选择对话时避免复用已中止的请求 |
| [#9477](https://github.com/agentscope-ai/QwenPaw/pull/9477) | ykakade | M | fix(agents): 保持派生 Worker 使用选定的模型 |
| [#9339](https://github.com/agentscope-ai/QwenPaw/pull/9339) | xypang33-sketch | L | refactor(memory): 在 OpenViking 和 PowerContext 之间共享召回预算逻辑 |

**重点推进方向：**

- **Console UI**：多个修复聚焦于滚动行为、对话切换稳定性和回放事件处理
- **安全**：新增 Skill 扫描器，可检测混淆和远程载荷攻击（#9453）
- **资源管理**：Linux 沙盒现可强制执行 `max_processes` 和 `max_memory_mb` 限制（#9478）
- **后台任务**：强化通知所有权，防止误发告警（#9414）

---

## 四、社区热点话题

### 活跃度最高的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 类型 |
|---|---|---|---|
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | 面向插件的主题扩展点（语义 Token 覆盖层） | 26 | Feature |
| [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | 创建 MCP 服务连接 GitHub 仓库全都报错 | 7 | Bug |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 容器重建会清除 qwenpaw-creator 插件的依赖 | 6 | Bug |
| [#8891](https://github.com/agentscope-ai/QwenPaw/issues/8891) | 内置 Provider：context 表缺少 glm-5.3/5.4 | 4 | Bug |
| [#9426](https://github.com/agentscope-ai/QwenPaw/issues/9426) | MCP 界面原始图标这是 BUG 吗？ | 4 | Bug |

### 深层需求分析

1. **插件主题定制化（#8071）**：插件开发者希望在 `colorPrimary` 之外获得更深入的主题控制能力。这反映出对更灵活的主题扩展 API 的需求，与 Roadmap 中"更轻量、更易于扩展"的目标（#8808）相呼应。

2. **MCP 集成稳定性（#9410、#9283）**：MCP（Model Context Protocol）连接到 GitHub 以及容器重建引发的问题表明 MCP 采用率在增长，但集成仍有脆弱之处。社区需要更稳健的 MCP 生命周期管理方案。

3. **Roadmap 可见性（#8808）**：《QwenPaw 变得更轻量、更易于扩展》帖子获得 2 个 👍，表明社区对模块化架构的关注。这可能影响近期功能优先级排序。

---

## 五、缺陷与稳定性

### 高优先级缺陷（近期已关闭）

| Issue | 严重程度 | 描述 | 修复状态 |
|---|---|---|---|
| [#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100) | **高** | send_file_to_user 在 Windows 上失败 — `\\?\` 前缀损坏，传入的是暂存目录而非文件本身 | Closed |
| [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | **高** | 记忆写入模型选择器以约 100ms 间隔循环请求 `/api/models`，永远无法完成加载 | Closed |
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | **高** | 若 `transcript_catalog.db` 存在孤立行，Workspace 启动完全失败 | Closed |
| [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | **中** | 微信插件会话超时后形成紧密循环（约 25 req/s），日志暴涨 | Closed |
| [#8948](https://github.com/agentscope-ai/QwenPaw/issues/8948) | **中** | 单独的 `~` 被解析为删除线分隔符；数字范围（如 `600~1500 t/s`）会被加上删除线 | Closed（#9465 仍 open） |
| [#9378](https://github.com/agentscope-ai/QwenPaw/issues/9378) | **中** | 记忆模型选择器 UI 反复闪烁（Docker 部署环境） | Closed |
| [#9169](https://github.com/agentscope-ai/QwenPaw/issues/9169) | **中** | 折叠推理块后，在历史记录重载时导致视口不受控制地跳转 | Closed |

### 仍在追踪的 Bug 报告

| Issue | 严重程度 | 描述 |
|---|---|---|
| [#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) | **高** | MODEL_QUOTA_EXCEEDED 错误阻止使用——今日报告 |
| [#9464](https://github.com/agentscope-ai/QwenPaw/issues/9464) | **中** | QwenPaw Desktop 可能遗漏启动后加载的前端插件 |
| [#9465](https://github.com/agentscope-ai/QwenPaw/issues/9465) | **中** | Tilde（`~`）仍被当作删除线分隔符处理（#8948 关闭后的回归） |
| [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | **中** | MCP GitHub 服务器连接失败，返回 503 inactive 状态 |

**稳定性评估**：项目今日关闭了 17 个 Issue，其中许多为用户报告的 Bug。Windows 文件传输（#9100）和 Workspace 启动失败（#9215）等关键问题已解决。Tilde 解析 Bug 似乎出现了回归（#9465 vs #8948），需维护者关注。

---

## 六、功能需求与 Roadmap 信号

### 正在追踪的功能需求

| Issue | 描述 | 受影响组件 | 优先级信号 |
|---|---|---|---|
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | 面向插件的主题扩展点，支持语义 Token 覆盖 | Console、Plugins | 26 条评论 |
| [#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373) | 为 Skill 池数据列表添加排序按钮 | Console、Skills | 3 条评论 |
| [#8808](https://github.com/agentscope-ai/QwenPaw/issues/8808) | **Roadmap**：QwenPaw 更轻量、更易于扩展——非核心模块 → 插件化 | 架构 | 2 个 👍 |

### 下一版本的预期重点方向

基于当前活跃的 PR 和 Issue，以下领域可能在近期受到重点关注：

1. **统一对话界面**（#9425）— Console 重大重构，支持会话恢复
2. **资源上限控制**（#9478）— Linux 沙盒安全/多租户隔离
3. **MCP 可靠性**（#9410、#8445）— 改进 MCP 服务器连接处理
4. **插件主题 API**（#8071）— 第三方主题的可扩展性支持
5. **Skill 安全扫描**（#9453）— 检测 Skill 定义中的混淆和远程载荷

---

## 七、用户反馈摘要

### 反馈痛点

| 类别 | Issue | 用户影响 |
|---|---|---|
| **MCP 集成** | GitHub MCP 连接失败（#9410） | 影响工作效率；用户无法连接 GitHub 工具 |
| **容器持久化** | 容器重建后插件依赖被清除（#9283） | qwenpaw-creator 插件永久失效；需手动重新安装 |
| **UI 响应性** | 记忆模型选择器循环请求（#9256、#9378） | UI 无法使用；无法选择模型 |
| **文件传输（Windows）** | send_file_to_user 路径损坏（#9100） | Windows 文件传输失败；用户无法接收输出 |
| **对话渲染** | Tilde（`~`）被渲染为删除线（#8948、#9465） | `600~1500 t/s` 等数字范围显示异常 |
| **定时提醒** | 定时消息报告成功但实际未发送（#9447） | 用户错过时效性通知 |

### 正面信号

- **维护活跃**：24 小时内合并/关闭 18 个 PR，表明维护响应及时
- **功能投入**：大型 PR #9425 体现了对用户体验改进的持续投资
- **安全关注**：新版 Skill 扫描器（#9453）回应了社区安全诉求
- **文档完善**：PR #9213 新增并行前台委托指南

---

## 八、积压关注清单

### 需要维护者关注的问题

| Issue | 存在时长 | 状态 | 描述 | 建议 |
|---|---|---|---|---|
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | 约 85 天 | Open | 面向插件的主题扩展点 | 高价值功能；26 条评论表明强烈需求 |
| [#8808](https://github.com/agentscope-ai/QwenPaw/issues/8808) | 约 37 天 | Open | Roadmap：更轻量/更易扩展的 QwenPaw | 战略方向；需官方回应 |
| [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | 4 天 | Open | MCP GitHub 连接错误 | 活跃用户阻塞点；MCP 是关键集成点 |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 10 天 | Open | 容器重建清除插件依赖 | 影响 Docker 用户；qwenpaw-creator 捆绑插件受波及 |
| [#9464](https://github.com/agentscope-ai/QwenPaw/issues/9464) | 1 天 | Open | Desktop 可能遗漏延迟加载的前端插件 | 回归问题；仅影响 QwenPaw Desktop |
| [#9465](https://github.com/agentscope-ai/QwenPaw/issues/9465) | 1 天 | Open | Tilde 解析回归（#8948 的重复） | Bug 已关闭但问题仍存在；需澄清 |

### 需要审查的积压 PR

| PR | 存在时长 | 描述 | 建议 |
|---|---|---|---|
| [#8389](https://github.com/agentscope-ai/QwenPaw/pull/8389) | 约 65 天 | fix(app): 在运行时读取 QWENPAW_CORS_ORIGINS | M 规模 PR；环境变量处理修复 |
| [#8384](https://github.com/agentscope-ai/QwenPaw/pull/8384) | 约 65 天 | fix(hub): 支持 Hub 在容器中运行时访问 Docker 运行时 | Docker-in-Docker 场景；影响 Hub 部署 |
| [#8445](https://github.com/agentscope-ai/QwenPaw/pull/8445) | 约 60 天 | fix(mcp): 支持显式指定旧版 Streamable HTTP 模式 | MCP 兼容性；正在开发中 |
| [#8995](https://github.com/agentscope-ai/QwenPaw/pull/8995) | 约 25 天 | fix(install): 限制静默 PyPI 连接检查 | 安装可靠性；Under Review |
| [#7211](https://github.com/agentscope-ai/QwenPaw/pull/7211) | 约 127 天 | fix(runtime): 防止注入的上下文持久化 | 积压较久；首次贡献者；待人工审查 |

**优先处理建议：**

1. **澄清 #9465 与 #8948 的关系** — Tilde Bug 已关闭但似乎出现回归，用户感到困惑
2. **审查 #8389、#8384** — 约 65 天的 PR 阻塞了环境和 Docker 改进
3. **推进 #8071** — 插件主题化有 26 条评论，需求强烈
4. **确认 #8808 Roadmap** — 社区寻求扩展性方向的指引

---

*日报基于 2026-12-25 QwenPaw GitHub 活动数据生成。数据来源：agentscope-ai/QwenPaw。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this GitHub project digest from English to Simplified Chinese. Let me carefully translate this while following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code references as-is
4. Use natural technical Chinese register
5. Keep project names, slugs, usernames, version tags, file paths in original form

Let me translate section by section.

Key technical terms to consider:
- "release" - 发布版本
- "PR" / "pull request" - PR (keep as PR, common in Chinese tech)
- "issues" - Issue (keep as Issue in Chinese tech context)
- "milestone" - 里程碑
- "sandbox/sandboxing" - 沙箱
- "session transcript" - 会话记录/会话转录
- "daemon" - 守护进程
- "model switching" - 模型切换
- "transport" - 传输层/传输协议
- "schema" - schema（保留）
- "stack trace" - 堆栈跟踪
- "thread safety" - 线程安全
- "memory" - 内存
- "dashboard" - 控制台/仪表盘
- "webchat" - 网页聊天
- "channel" - 频道/通道
- "webhook" - webhook
- "framework" - 框架
- "plugin" - 插件
- "agent" - Agent（智能体，常见）
- "toolchain" - 工具链
- "scope" - 作用域
- "merge" - 合并
- "review" - 评审
- "CI" - CI（持续集成）
- "bug" - bug（缺陷）
- "feature request" - 功能请求
- "epic" - epic（大功能）
- "tracker" - 追踪器


- "cutover" - 切换
- "hydration" - 状态恢复
- "compile times" - 编译时间
- "binary size" - 二进制大小
- "data loss" - 数据丢失
- "workflow" - 工作流
- "backlog" - 待办列表

Now I'll translate the full document section by section, maintaining the exact structure and formatting.
</think>


# ZeroClaw 项目日报 — 2026-12-25

---

## 1. 今日概览

ZeroClaw 保持极高的开发活跃度，过去 24 小时内有 **50 个 PR 和 19 个 Issue 发生更新**。其中两个 PR 已合并（Canvas 帧持久化、ACP 网页聊天传输切换），同时项目正在修复多个安全级别的缺陷，包括会话记录并发写入可能导致 S0 级数据丢失的问题，以及影响 macOS 用户的 S1 级沙箱配置错误。社区正在积极完善 v0.9.2 版本，实时模型切换和安全加固是核心目标。今日无新版本发布。

---

## 2. 发布动态

**今日无新版本发布。**

项目持续推进 v0.9.2（里程碑 #35），该版本包含实时模型切换（#13336）、紧急停止守护进程强制执行（#12797）以及 ACP 传输层切换。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 作者 | 概要 |
|----|--------|---------|
| [#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) | ztripez | **feat(webchat)**：完成 ACP 启动切换；通过 `acp_webchat_cutover = true` 配置项将控制台传输从 `/ws/chat` 切换至 `/acp` |
| [#11428](https://github.com/zeroclaw-labs/zeroclaw/pull/11428) | mov-xound-glitch | **feat(canvas)**：在守护进程重启后保留每个 Canvas 的当前帧（此前仅存于内存） |

### 正在推进的 v0.9.2 相关 PR

| PR | 作者 | 重点 |
|----|--------|-------|
| [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336) | JordanTheJet | **fix(rpc)**：支持在不阻塞当前轮次的情况下切换 V4 Agent 模型 |
| [#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) | joalvaradon | **fix(security)**：在守护进程中强制执行紧急停止（#9390 第一阶段） |
| [#13605](https://github.com/zeroclaw-labs/zeroclaw/pull/13605) | joalvaradon | **fix(channels)**：保留状态恢复期间并发写入的记录追加 |

### 小型修复已合并

| PR | 作者 | 概要 |
|----|--------|---------|
| [#13689](https://github.com/zeroclaw-labs/zeroclaw/pull/13689) | pgqihere | 拒绝非数组类型的 `microsoft365` 日历参与人字段 |
| [#13684](https://github.com/zeroclaw-labs/zeroclaw/pull/13684) | pgqihere | 拒绝非布尔类型的 `git_forge pull.create draft` 参数 |
| [#13687](https://github.com/zeroclaw-labs/zeroclaw/pull/13687) | vadelma-agent | 重写 `oneOf`/`allOf` 以兼容 Gemini schema |
| [#13688](https://github.com/zeroclaw-labs/zeroclaw/pull/13688) | runshouse | 新增 Magic Hour MCP 媒体生成示例 |

---

## 4. 社区热点话题

### 互动最活跃的 Issue（按评论数和参与度）

**1. [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)** — 追踪：拆分 zeroclaw-runtime 为更小的 crate  
**9 条评论** | 作者：JordanTheJet | 创建于 2026-11-23  
> 协调 `crates/zeroclaw-runtime` 架构拆分的 epic 追踪器。记录待决事项和 PR 分工。  
> **核心诉求：** 当前单体 runtime crate 导致耦合严重、编译时间过长、模块化程度不足。社区期望更清晰的 crate 架构以提升可维护性和可扩展性。

**2. [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580)** — x86_64 Linux 二进制文件超出 64 MiB 发布上限约 0.7 MB  
**7 条评论** | 作者：IftekharUddin | P1，高风险  
> 需要在下次发布前决定：提高硬限制还是压缩二进制体积。  
> **核心诉求：** 发布流程可靠性；贡献者需要明确的头部空间策略。

**3. [#9872](https://github.com/zeroclaw-labs/zeroclaw/issues/9872)** — 受限委托写入了委托方的工作区  
**6 条评论** | 作者：rawlink | P1，安全，进行中  
> 当 Agent A 以 `mode = "bounded"` 模式委托给 Agent B 时，B 的文件系统操作会落到 A 的工作区而非 B 自己的工作区。  
> **核心诉求：** 多 Agent 委托工作流中的沙箱正确性。

**4. [#5775](https://github.com/zeroclaw-labs/zeroclaw/issues/5775)** — 按技能粒度的安全权限  
**5 条评论** | 作者：perlowjanv | P2，高风险  
> 当前全局的 `allow_scripts`/`allowed_commands` 标志对所有技能无差别授权。  
> **核心诉求：** 在不同信任级别的技能之间实现细粒度的安全隔离。

**5. [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)** — 在 V4 上实时切换 Agent 模型  
**2 条评论** | 作者：JordanTheJet | 目标 v0.9.2  
> 支持在不重启守护进程的情况下运行时切换每个 Agent 的模型。  
> **核心诉求：** 运维方希望在不停机的情况下动态分配资源和进行 A/B 测试。

### 讨论最活跃的 PR（按讨论量）

**1. [#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797)** — 在守护进程中强制执行紧急停止（第一阶段）  
**规模：XL** | 等待维护者评审 | 风险：高  
> 将运行中的守护进程设为 `EstopAuthority`；`zeroclaw estop` 命令现在能真正停止执行。

**2. [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336)** — 在轮次之间切换 V4 Agent 模型  
**规模：XL** | 风险：高 | v0.9.2 候选  
> 协调 provider 锁释放与轮次准入，以实现安全的并发模型切换。

**3. [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744)** — 向技能可执行文件传递字面量参数，不经过 shell  
**规模：XL** | 等待作者操作 | 风险：高  
> 允许在 `SKILL.toml` 中声明 `argv`，绕过 shell 解释以提升安全敏感型技能的安全性。

---

## 5. 缺陷与稳定性

### S0 级 — 数据丢失 / 安全风险

| Issue | 组件 | 概要 | 修复 PR |
|-------|-----------|---------|--------|
| [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) | channel | 会话记录在并发写入时发生行丢失（WebSocket、RPC Chat、channel 修剪） | — |
| [#12302](https://github.com/zeroclaw-labs/zeroclaw/issues/12302) | tools | 跨 Profile 受限委托丢失了调用者的 `forbidden_paths`、`allowed_roots`、OS 沙箱设置 | — |

### S1 级 — 工作流阻塞

| Issue | 组件 | 概要 | 修复 PR |
|-------|-----------|---------|--------|
| [#12137](https://github.com/zeroclaw-labs/zeroclaw/issues/12137) | security/sandbox | Seatbelt profile 中"用户主目录点文件"规则的转义错误（`\\.`）；macOS 下 `~/.cargo`、`~/.nvm`、`~/.pyenv` 下的工具链报"Operation not permitted" | — |
| [#9901](https://github.com/zeroclaw-labs/zeroclaw/issues/9901) *（已关闭）* | runtime/daemon | 未知的 SOP 步骤标记被静默当作正文处理；验证仍通过 | — |

### S2 级 — 功能降级

| Issue | 组件 | 概要 | 修复 PR |
|-------|-----------|---------|--------|
| [#9872](https://github.com/zeroclaw-labs/zeroclaw/issues/9872) | security/sandbox | 受限委托的目标写入了委托方的工作区 | — |
| [#13632](https://github.com/zeroclaw-labs/zeroclaw/issues/13632) | channel | 启用回复限速后 Bot 忽略私信 | — |
| [#13522](https://github.com/zeroclaw-labs/zeroclaw/issues/13522) | tools | `cron_run` 缺少递归/自调用防护，在 prompt-cron 执行时存在风险 | — |
| [#12279](https://github.com/zeroclaw-labs/zeroclaw/issues/12279) | channel | Channel 启动时截断早期读取的长记录，覆盖并发追加的内容 | [#13605](https://github.com/zeroclaw-labs/zeroclaw/pull/13605) |
| [#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683) | web dashboard | WebUI 将 `chat_template_kwargs` 保存为 TOML 字符串而非结构化对象 | — |
| [#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663) | web dashboard | 控制台会话列表保留空白会话（从未使用/已清空），起因于 #10412 | — |

### S3 级 — 轻微问题

| Issue | 组件 | 概要 |
|-------|-----------|---------|
| [#13673](https://github.com/zeroclaw-labs/zeroclaw/issues/13673) | tools | `tool_search` 将停用词（"the"、"a"）计入关键词；返回错误的工具 |
| [#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663) | web dashboard | 见上方 S2 |

---

## 6. 功能请求与路线图信号

### 高优先级功能请求

**1. [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)** — 在 V4 上实时切换 Agent 模型  
**目标：v0.9.2** | 相关 PR：[#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336)  
支持在不重启守护进程的情况下运行时切换每个 Agent 的模型。满足运维方动态资源分配的需求。

**2. [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)** — 拆分 zeroclaw-runtime 为更小的 crate  
**路线图 epic** | 9 条评论  
架构重构以减少耦合、提升编译速度。社区正在积极协调推进。

**3. [#13558](https://github.com/zeroclaw-labs/zeroclaw/issues/13558)** — 新增 Exa 作为搜索 Provider  
**作者：winsphinx** | 创建于 2026-12-21  
目前已有 17 个 Provider；Exa 在 Agent 搜索场景中应用广泛。此前的 #1975/#2065 曾提议同时引入 Exa 和 Tavily。

**4. [#13686](https://github.com/zeroclaw-labs/zeroclaw/issues/13686)** — 减少 Database Memory 与 MEMORY.md 之间的歧义  
**作者：PennyWafel** | 创建于 2026-12-25（今日）  
提议更清晰的命名规范，以及对工作区文件的自动注入系统提示词行为提供控制选项。

**5. [#5775](https://github.com/zeroclaw-labs/zeroclaw/issues/5775)** — 按技能粒度的安全权限  
**P2，高风险** | 5 条评论  
按技能而非全局设置 `allow_scripts` 和 `allowed_commands`。

### 近期可能纳入的功能

根据活跃 PR 和 Issue 态势，v0.9.2+ 预计包含：
- V4 实时模型切换（[#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336)）
- 紧急停止守护进程集成（[#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797)）
- ACP 网页聊天传输（[#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) — 已合并）
- 跨重启的 Canvas 持久化（[#11428](https://github.com/zeroclaw-labs/zeroclaw/pull/11428) — 已合并）
- Exa 搜索 Provider（[#13558](https://github.com/zeroclaw-labs/zeroclaw/issues/13558)）

---

## 7. 用户反馈摘要

### 已确认的痛点

| 主题 | 证据 | 严重程度 |
|-------|----------|----------|
| **macOS 上沙箱失效** | Issue [#12137](https://github.com/zeroclaw-labs/zeroclaw/issues/12137)：正则表达式转义错误导致 `~/.cargo`、`~/.nvm`、`~/.pyenv` 无法访问 | S1 — 工作流阻塞 |
| **多 Agent 委托沙箱不隔离** | Issue [#9872](https://github.com/zeroclaw-labs/zeroclaw/issues/9872)：bounded 模式未隔离工作区 | S2 — 安全风险 |
| **会话数据丢失风险** | Issue [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620)：并发写入导致记录行相互覆盖 | S0 — 数据丢失 |
| **技能权限粒度过粗** | Issue [#5775](https://github.com/zeroclaw-labs/zeroclaw/issues/5775)：为一个技能启用 `python3` 即暴露所有技能 | P2 — 安全架构 |
| **发布二进制接近大小上限** | Issue [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580)：距离 64 MiB 上限仅剩 1%；发布门控存在风险 | P1 — CI 可靠性 |

### 新兴需求

- **自定义记忆系统控制**：用户希望更清晰地区分数据库记忆和 `MEMORY.md`，并能控制哪些文件注入系统提示词（[#13686](https://github.com/zeroclaw-labs/zeroclaw/issues/13686)）
- **限速模式破坏私信响应**：启用限速后 Bot 忽略私信（[#13632](https://github.com/zeroclaw-labs/zeroclaw/issues/13632)）
- **Cron 递归无防护**：Agent 可通过 cron 工具无深度限制地递归调用自身（[#13522](https://github.com/zeroclaw-labs/zeroclaw/issues/13522)）

### 积极信号

- 17+ 个网页搜索 Provider 的活跃维护体现了广泛的集成雄心
- Canvas 持久化和 ACP 传输切换（今日合并）反映了用户对有状态、生产级工作流的需求
- 对 microsoft365、git_forge、jira、pushover 等工具的小型类型校验修复响应迅速，表明缺陷处理机制运转良好

---

## 8. 待办事项关注

### 需要维护者关注的 Issue

| Issue | 存在时间 | 优先级 | 概要 |
|-------|-----|----------|---------|
| [#5775](https://github.com/zeroclaw-labs/zeroclaw/issues/5775) | 约 8 个月 | P2，高风险 | 按技能安全权限 — 5 条评论，尚无 PR |
| [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) | 约 2.5 个月 | P1 | 二进制大小上限决策 — 7 条评论，阻塞 v0.9.1 发布 |
| [#12302](https://github.com/zeroclaw-labs/zeroclaw/issues/12302) | 约 1.5 个月 | S0 | 委托丢失沙箱设置 — 1 条评论，需要安全评审 |
| [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) | 约 2 天 | S0 | 并发记录写入数据丢失 — 刚刚报告 |

### 阻塞或停滞的 PR

| PR | 存在时间 | 状态 | 概要 |
|----|-----|--------|---------|
| [#11413](https://github.com/zeroclaw-labs/zeroclaw/pull/11413) | 约 3 个月 | 阻塞中 | 拒绝文件系统 channel 中的相对路径 — 依赖 #11405/#11406/#11394 |
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) | 约 1 个月 | 等待作者操作 | 不经过 shell 传递字面量技能参数 — XL 规模，等待修订 |
| [#12478](https://github.com/zeroclaw-labs/zeroclaw/pull/12478) | 约 1.5 个月 | — | Anthropic fallback 重试计数 — XL 规模，风险：高 |

### 长期运行的 Epic

- **Runtime crate 拆分**（[#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)）：协调工作进行中，尚未关联子 PR
- **紧急停止强制执行**（[#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)）：第一阶段已合并（[#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797)）；后续阶段待推进

---

*本日报基于 2026-12-25 前 24 小时的数据为 zeroclaw-labs/zeroclaw 项目生成。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*