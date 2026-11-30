# OpenClaw 生态日报 2026-11-30

> Issues: 357 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-11-30 03:40 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the text while preserving the Markdown structure exactly
2. Keep URLs, numbers, dates, issue numbers, usernames, version tags, etc. as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me go through the document section by section and translate it.

Key terms to translate:
- OpenClaw Project Digest → OpenClaw 项目摘要
- Today's Overview → 今日概览
- Releases → 版本更新
- Project Progress → 项目进展
- Community Hot Topics → 社区热点话题
- Bugs & Stability → 缺陷与稳定性
- Feature Requests & Roadmap Signals → 功能需求与路线图信号
- User Feedback Summary → 用户反馈摘要
- Backlog Watch → 积压工作关注
- Summary Metrics → 摘要指标

Let me translate the entire document carefully:

---

# OpenClaw 项目摘要 — 2026-11-30

---

## 1. 今日概览

OpenClaw 保持了极高的开发活跃度，过去 24 小时内有 **357 个 issue** 和 **500 个 PR** 更新，反映出这是一个高度活跃的仓库。发版流程运转正常，**v2026.11.12** 版本（122 次提交，89 个 PR，38 位贡献者）已发布，同时还有 **v2026.12.1-beta.2** 预览版。社区参与度依然强劲，最活跃的讨论集中在更新机制、内存管理和会话状态处理。整体项目健康状况稳定，但需要重点关注 Gateway 在受限环境和 macOS 环境下的稳定性问题。

---

## 2. 版本更新

### v2026.11.12 — 稳定版
- **Commits:** 122
- **Pull Requests:** 89 个已合并
- **Contributors:** 38


- **Status:** 生产就绪

发布说明和变更日志请访问 [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/202)。

### v2026.12.1-beta.2 — Beta 预览版
**亮点:**
- **邮箱安全加固：** 触发器现在要求经过身份验证的发送者邮箱必须与白名单地址匹配（[#206758](https://github.com/openclaw/openclaw/issues/206758)） — 感谢 @daniel-lxs
- **工具结果恢复：** 当工具调用结果在聊天中被截断时，现在会保留完整的执行上下文而不是丢失数据

（[#206880](https://github.com/openclaw/openclaw/issues/206880)，[#201795](https://github.com/openclaw/openclaw/issues/201795)）

---

## 3. 项目进展

### 本次合并/关闭的 PR
| PR | Description | Impact |
|----|-------------|--------|
| [#208754](https://github.com/openclaw/openclaw/pull/208754) | Fix false critical memory alerts from file cache in Linux containers | Stability |
| [#208658](https://github.com/openclaw/openclaw/pull/208658) | Avoid false Gateway memory alerts from Linux file cache | Stability |
| [#208244](https://github.com/openclaw/openclaw/pull/208244) | Let plugin tools see recorded origin of Control UI turn (Codex) | Auth Provider |
| [#208719](https://github.com/openclaw/openclaw/pull/208719) | Follow Claude's MCP startup sequence in scheduled message tests | Testing |
| [#208734](https://github.com/openclaw/openclaw/pull/208734) | Keep argument-error launcher fix at format 4 | Update Path |
| [#208755](https://github.com/openclaw/openclaw/pull/208755) | Agent --json waits for yielded turn's follow-up through Gateway | CLI UX |
| [#196559](https://github.com/openclaw/openclaw/pull/196559) | Fix MCP runtime idle run context ([#194334](https://github.com/openclaw/openclaw/issues/194334)) | Stability |

### 等待维护者审核的开放 PR
| PR | Description | Priority | Risk |
|----|-------------|----------|------|
| [#208597](https://github.com/openclaw/openclaw/pull/208597) | fix(doctor): leave explicitly disabled macOS Gateways stopped | P2 | Compatibility |
| [#208747](https://github.com/openclaw/openclaw/pull/208747) | Report what the requesting Browser panel displayed | P2 | — |
| [#208562](https://github.com/openclaw/openclaw/pull/208562) | Open task progress settings at card preferences | P2 | — |
| [#208691](https://github.com/openclaw/openclaw/pull/208691) | Keep Claude quota tied to selected account | P2 | Compatibility |
| [#208546](https://github.com/openclaw/openclaw/pull/208546) | Update npm installs inside unrelated Git repository | P2 | — |

---

## 4. 社区热点话题

### 讨论最活跃的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 优先级 | 主题 |
|-------|-------|---------|---------|-------|
| [#204775](https://github.com/openclaw/openclaw/issues/204775) | 设计：prepared-release 更新机制（状态、所有权、计划） | **100** | P2 | 更新机制设计 |
| [#178359](https://github.com/openclaw/openclaw/issues/178359) | `doctor --fix --non-interactive` 空闲 15+ 分钟，无输出 | 35 | P1 | CLI 稳定性 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 降低受限 ARM64 主机上的 Gateway 启动内存占用 | 30 | P2 | 资源效率 |
| [#203442](https://github.com/openclaw/openclaw/issues/203442) | 更新激活时 Doctor 插件准备出错 | 17 | P1 | 更新/激活回归 |
| [#190307](https://github.com/openclaw/openclaw/issues/190307) | Gateway 重启后 Agent 永久处于"降级"状态 | 15 | P1 | 会话状态恢复 |
| [#202518](https://github.com/openclaw/openclaw/issues/202518) | claude-cli run 在 sessions_spawn + sessions_yield 后永不关闭 | 11 | **P0** | 会话生命周期 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL inode 替换 → B-tree 损坏和 SIGKILL | 10 | **P0** | 数据完整性 |

### 热点分析

**更新机制不确定性（#204775，100 条评论）：** 社区最关注的是 prepared-release 更新系统设计。用户需要了解更新状态、所有权归属和计划安排——这表明当前的更新流程缺乏透明度或可预测性。

**受限硬件上的 Gateway 稳定性（#192547）：** 配备 1 GiB 内存限制的 ARM64 主机上，Gateway 准备就绪后在首次模型响应前就会 OOM。这凸显了用户将应用部署在资源受限的边缘设备时面临的扩展问题。

**会话状态恢复（#190307，#202518）：** 多个 issue 都涉及 Gateway 重启后 Agent 处于降级状态的问题，修复需要完全执行 `doctor --fix`。P0 问题 #202518 表明会话在 spawn+yield 操作后无法正常关闭。

---

## 5. 缺陷与稳定性

### 严重（

P0）— 需要立即处理

| Issue | 标题 | 严重性 | 状态 |
|-------|-------|---------|------|
| [#202518](https://github.com/openclaw/openclaw/issues/202518) | claude-cli run 在 sessions_spawn + sessions_yield 后永不关闭 | 崩溃循环、用户体验阻碍 | 待处理 |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL 副本 inode 被替换 → B-tree 损坏 | 数据丢失、崩溃循环 | 待处理 |
| [#201472](https://github.com/openclaw/openclaw/issues/201472) | 进程命名空间中的死锁 Gateway 导致维护阻塞 | 用户体验阻碍 | 待处理 |

多个关键问题需要立即处理。会话生命周期存在严重缺陷，数据库层面有数据完整性风险，还有维护阻塞问题影响系统可用性。

同时需要解决更新失败的情况——包括 npm 安装中的 19 分钟 Gateway 停机时间、Doctor 激活错误，以及单核主机的内存占用问题。

CLI 性能下降 35 倍也需优化，特别是涉及大型会话上下文读取时。Gateway 重启后代理会降级，Codex 原生补全无法唤醒挂起的父会话，这些都影响用户体验。此外还有内存警报误报和 MCP 空闲驱逐的已知修复。

功能方面需要实现可执行的检查点和有界让步机制来支持前台 WebChat 运行，以及 CJK 分词器的 bigram 支持来改进中文搜索。

同时要考虑 Cron 作业的 --until 和 --max-runs 选项、Exec 审批卡对挂载点的警告，以及 Android Auto 支持的拒绝决定和 Perplexity Agent API 工具的关闭状态。

用户反馈集中在更新不稳定性（19 分钟 Gateway 停机和激活失败）、内存回归（单核主机增长 2.5 倍、堆内存只增不减）、macOS 应用问题（捆绑 Gateway 卡在旧版本）和 SQLite 可靠性（WAL 在活动 Gateway 下损坏、冻结和锁定失败持续两个月）。CLI 性能也是一个痛点，当配置存在插件密钥时速度下降 35 倍。Beta v2026.12.1-beta.2 的邮箱发件人匹配修复和工具结果恢复获得社区积极贡献。

Linux 容器内存修复解决了文件缓存误报关键警报这一常见痛点，MCP 空闲驱逐修复解决了长期存在的孤立进程问题。积压工作中有些重要问题长期未得到回应，包括 CLI 帮助在插件密钥配置下变慢 35 倍、卡住会话恢复丢弃 blocked_tool_call 分类、检查点/有界让步功能特性，以及 Gateway/SQLite 在 2026.8→2026.9 的回归问题。

插件元数据快照每次都重新扫描整个目录树导致 58 秒启动时间。安全方面需要审查设备访问相关问题和 MEMORY.md/USER.md 在溯源标记为不受信任后的重新信任机制。超过 30 天无活动的陈旧问题包括 Android Auto 支持（已拒绝）和 Perplexity Agent API 工具（已关闭），以及其他需要决定是否关闭的 P2/P3 问题。

## 8. 摘要指标

| 指标 | 数值 |
|--------|-------|
| **总 Issue（24小时）** | 357 (199 开放, 158 关闭) |
| **总 PR（24小时）** | 500 (211 开放, 289 合并/关闭) |
| **新发布版本** | 2 (v2026.11.12 稳定版, v2026.12.1-beta.2) |
| **严重（P0）Issue** | 6 个待处理 |
| **高优先级（P1）Issue** | ~15 个待处理 |
| **今日活跃贡献者** | 38+ (发布版), 持续增长 |
| **社区参与度** | 头部 issue 获 100 条评论 (#204775) |

---

*生成时间: 2026-11-30 | 数据来源: github.com/openclaw/openclaw*</think>



---

## 横向生态对比

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate the content while keeping the Markdown structure intact
2. Keep all URLs, project names, issue numbers, etc. in their original form
3. Use natural technical Chinese, suitable for a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me translate section by section, maintaining the formatting:

Title: "Personal AI Assistant & Agent Open-Source Ecosystem" → "个人 AI 助手与 Agent 开源生态"
"Cross-Project Comparison Report" → "跨项目对比报告"

Let me work through this carefully, maintaining the technical register in Chinese.
</think>


# 个人 AI 助手与 Agent 开源生态

## 跨项目对比报告 — 2026-11-30

---

## 1. 生态系统概览

个人 AI 助手与 Agent 开源生态在五个追踪项目中呈现出健康但不平衡的发展态势。OpenClaw 以每日 500+ 条 PR 的更新量遥遥领先，已确立为 AI Agent 架构的参考实现。Hermes Agent 和 ZeroClaw 各自保持强劲的贡献者活跃度，日均 50 条 PR，而 QwenPaw 专注于 bug 修复并呈现首次贡献者增长。IronClaw 进入不活跃期，近期无任何活动。整个生态共同关注相似的工程挑战——内存管理、会话生命周期、安全治理和多平台兼容性——但在目标用例上有所分化，涵盖企业部署（ZeroClaw）、消费级桌面（OpenClaw）和研究平台（Hermes Agent）。跨项目信号分析揭示了对 MCP 连接性、OIDC 认证和运行时隔离的集中投入，表明生态正在向共享架构模式收敛，同时在实现质量和用户体验成熟度上展开竞争。

---

## 2. 活动量对比

| 项目 | Issues（24小时） | PRs（24小时） | Releases（24小时） | 健康评分 | 活跃层级 |
|---------|-------------|-----------|----------------|--------------|---------------|
| **OpenClaw** | 357（199 open） | 500（211 open，289 closed） | **2**（stable + beta） | 🟡 稳定，存在 P0 积压 | **层级 1 — 高吞吐量** |
| **Hermes Agent** | 50（34 open） | 50（38 open，12 closed） | **2**（canary） | 🟢 活跃 | **层级 2 — 活跃开发** |
| **ZeroClaw** | 12（11 open） | 50（44 open，6 closed） | **0** | 🔴 高风险（安全问题） | **层级 2 — 安全优先** |
| **QwenPaw** | 25（20 open） | 28（20 open，8 closed） | **0** | 🟡 bug 密集型 | **层级 2 — 稳定化中** |
| **IronClaw** | 0 | 0 | **0** | ⚫ 不活跃 | **层级 3 — 休眠** |

**评分方法：** 健康度综合考虑关键问题与修复 PR 的比例、安全债务和发布频率。活跃层级反映经仓库成熟度标准化后的 PR 吞吐量。

---

## 3. OpenClaw 的定位

### 相对同类项目的优势

OpenClaw 在绝对开发量上保持压倒性领先——PR 活跃度是第二活跃项目的 **10 倍**——同时保持稳定的发布节奏。项目的成熟度体现在其完善的文档（目标恢复、预发布工作流）、成熟的 CLI 语义以及覆盖桌面、移动端和 Web 的多渠道部署模式。

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|-----------|----------|--------------|----------|---------|
| 发布节奏 | ✅ Stable + beta 双轨 | ⚠️ 仅 Canary | ❌ 无 | ❌ 无 |
| 安全加固 PR（24小时） | 0 | 2 | 3 | 0 |
| 关键问题积压 | 6 P0 | 2 P1 | 1 S1 | 3 High |
| 首次贡献者（24小时） | 未追踪 | 0 | 0 | **4** |
| 内存后端选项 | SQLite、Postgres、MariaDB | 专有 | SQLite、Postgres、MariaDB、Turso | 专有 |

### 技术方案差异化

OpenClaw 的架构以 **Gateway 守护进程** 为核心，负责代理生命周期管理，这与 Hermes Agent 的单体架构和 ZeroClaw 的无状态请求模型形成对比。Gateway 模式提供了会话连续性和后台任务支持，但也引入了本期 P1 issue 中记录稳定性问题。OpenClaw 的预发布更新机制在生态中是独一无二的，能够实现受控的灰度发布，但代价是增加复杂性（反映在 #204775 的百条讨论中）。

### 社区规模对比

OpenClaw 每日 357 条 issue / 500 条 PR 的更新量反映其社区规模是同类项目的 **8–40 倍**，最新版本有 38+ 位贡献者参与。这一规模支撑了快速迭代，但也带来了文档维护和新手入门的压力。Hermes Agent 较小的社区便于更深入的代码审查（堆叠式 PR 链、20 天安全审查周期），而 ZeroClaw 极高的 PR 与 issue 比例（50:12）表明核心团队在推进功能，但外部验证有限。

---

## 4. 共享技术聚焦领域

跨所有活跃项目的分析揭示了 **六个趋同的工程需求**，这些需求来自社区反馈：

### A. 安全治理与访问控制
**项目：** OpenClaw（#205007）、ZeroClaw（#9390、#9802、#12799）、QwenPaw（#8973、#8972）

| 项目 | 安全问题 | 严重级别 |
|---------|---------------|----------|
| ZeroClaw | 紧急停止仅在 CLI 层强制，运行时未执行 | P1 |
| ZeroClaw | `forbidden_paths` 可被 MCP 工具参数绕过 | S2 |
| OpenClaw | 设备接管漏洞已报告 | P2 |
| QwenPaw | 工具调用路径跳过治理检查 | Security |
| QwenPaw | 治理规则匹配文本而非实际行为 | Security |

**启示：** 生态缺乏统一的安全契约模型。各项目正在独立发现 Agent 行为需要多层强制执行（提示词层 → 工具调用层 → 运行时路径层 → 外部通道层）。

### B. 内存管理与多后端支持
**项目：** OpenClaw（#170997）、Hermes Agent（#106919）、ZeroClaw（#12807、#12784）、QwenPaw（#8134）

ZeroClaw 以最先进的多后端策略领先（SQLite、Postgres、MariaDB 生产就绪；Turso 草案阶段），而 OpenClaw 提供 SQLite 和 Postgres。两个项目都处理了 CJK 分词问题，Hermes Agent 用户请求对自主整合行为的显式控制。这一趋同表明市场对 **可移植内存后端** 有需求，支持自托管和云原生部署。

### C. 运行时与会话稳定性
**项目：** OpenClaw（#190307、#178359、#202518）、ZeroClaw（#12570）、Hermes Agent（#178441）、QwenPaw（#8977）

Gateway/守护进程稳定性是 OpenClaw、ZeroClaw 和 Hermes Agent 的首要可靠性问题。共享的故障模式包括：

- **重启时会话状态损坏**（OpenClaw #190307，Hermes Agent #178441）
- **资源压力下启动挂起**（ZeroClaw #12570）
- **非交互式运行挂起**（OpenClaw #178359）
- **流式 UI 冻结**（QwenPaw #8977）

### D. MCP 连接与工具发现
**项目：** OpenClaw、QwenPaw、ZeroClaw

MCP stdio 运行时和资源路由出现在三个项目的 PR 队列中。ZeroClaw 针对 Qwen MP4 视频输入的 MCP 资源路由的双 PR（#12578、#12579）代表了最具体的功能工作。OpenClaw 的 MCP 空闲驱逐修复（#196559）解决了一个常见的可靠性问题。QwenPaw 的企查查连接器请求（#8975）表明 MCP 生态系统需求正在扩展。

### E. Windows 兼容性
**项目：** OpenClaw（#124306）、QwenPaw（#8967、#8968、#8970）

两个项目都记录了 Windows 特定的故障：

- 环境变量列表场景下 shell 命令截断（OpenClaw #124306，QwenPaw #156436）
- ACP/Shell 测试不兼容（QwenPaw #8968、#8970）
- 日期格式和图像处理回归（QwenPaw #8967）
- 外部链接按钮失效（QwenPaw #8978）

### F. OIDC 与认证基础设施
**项目：** OpenClaw、ZeroClaw、Hermes Agent

ZeroClaw 的 ADR-017 实现（OIDC 刷新授权状态机，#12805）最为先进，但 OpenClaw 和 Hermes Agent 都有认证相关问题（OpenClaw 邮件发送方验证，Hermes Agent 提供商重排序）。生态似乎正在向企业 SSO 集成的 OIDC/device-code 流程标准化。

---

## 5. 差异化分析

### 功能聚焦

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|-----------|----------|--------------|----------|---------|
| **核心定位** | 多渠道消费级/桌面应用 | 研究型 Agent 平台 | 企业级安全 | 创作者应用开发 |
| **CLI vs GUI** | 均衡，CLI 优先 | GUI 主导 | Gateway 优先 | WebUI 优先 |
| **内存后端** | SQLite/Postgres | 专有 | 多后端 | 专有 |
| **插件生态** | Codex、npm | 目录制 | 作用域凭证 | MCP 连接器 |
| **发布模式** | Stable + beta 双轨 | Canary 滚动 | v1.0 预发布 | 发布后稳定化 |

### 目标用户

- **OpenClaw：** 希望自托管个人助手并具备多渠道（Telegram、iMessage、Discord）集成能力的高级用户、开发者和企业
- **Hermes Agent：** 需要结构化提供商路由功能构建 Agent 工作流的研究者和开发者
- **ZeroClaw：** 对安全治理、合规审计和多租户隔离有严格要求的企业
- **QwenPaw：** 需要子 Agent spawn、代码执行和定时任务功能构建创作者应用的开发者

### 技术架构

**OpenClaw 的 Gateway 守护进程** 提供了持续的会话体验，代价是内存开销（在受限主机上增加 2.5 倍）。**ZeroClaw 的无状态请求模型** 优先考虑水平扩展和安全隔离，但需要在内存后端中显式管理状态。**Hermes Agent 的单体架构** 简化了部署但限制了插件灵活性。**QwenPaw 的 WebUI 中心设计** 优先考虑可访问性而非程序化控制。

---

## 6. 社区活力与成熟度

### 活跃层级

| 层级 | 项目 | 特征 |
|------|----------|------------------|
| **快速迭代** | OpenClaw | 500+ PR/天，稳定发布，大型贡献者社区，成熟的文档体系 |
| **活跃开发** | Hermes Agent、ZeroClaw | 50 PR/天，功能导向，核心团队规模较小，安全密集型 |
| **稳定化中** | QwenPaw | 28 PR/天，bug 修复主导，首次贡献者增长，发布后优化阶段 |
| **休眠** | IronClaw | 无活动，可能是归档候选 |

### 活力指标

**OpenClaw** 展现出最健康的活力：稳定的正式版本发布、社区驱动的 RFC 流程（#204775，100 条讨论），以及多渠道用户基础。然而，6 个 P0 问题积压表明存在技术债务积累。

**Hermes Agent** 展示了深思熟虑的架构演进：Provider 重构（#160201）、密钥存储基础设施堆叠（三条 PR 跨越 20 天）、以及特性标志管理的能力（macOS computer_use）。较慢的节奏反映了更高的代码审查标准。

**ZeroClaw** 将活力集中在安全领域：RUSTSEC 补丁（#12811）、OIDC 状态机实现（#12805）以及紧急停止 RFC（#9802）。S1 守护进程挂起（#12570）如未解决将威胁活力。

**QwenPaw** 呈现增长信号：单日 4 条首次贡献者 PR、虚拟滚动完成（#3915）以及积极的 Windows 兼容性排查。大量 bug（3 个关键问题无修复 PR）表明需要稳定化阶段后再进行功能扩展。

---

## 7. 趋势信号

### 给 AI Agent 开发者的建议

1. **Gateway/运行时架构权衡至关重要**
   Gateway 守护进程模式（OpenClaw）提供了用户体验连续性，但造成了启动、内存和重启可靠性挑战。开发者应设计显式状态恢复路径，并为受限环境避免单体 Gateway 架构。

2. **多后端内存正在成为标准**
   ZeroClaw 的四后端策略（SQLite/Postgres/MariaDB/Turso）表明单后端设计将面临用户摩擦。预计对可插拔存储适配器的便携式内存后端需求将增长。

3. **安全治理需要多层强制执行**
   跨项目的安全问题揭示了单层强制执行（仅提示词层或仅工具层）是不够的。实现者应设计深度防御，包括运行时路径验证、MCP 参数验证和外部通道范围控制。

4. **MCP 生态系统扩展加速**
   QwenPaw 的企查查连接器请求、ZeroClaw 的 MP4 资源路由以及 OpenClaw 的 MCP 空闲驱逐修复表明 MCP 正在成为标准集成层。在 MCP 工具发现和资源路由上的投入将产生广泛的兼容性收益。

5. **Windows 是二等公民**
   OpenClaw 和 QwenPaw 中记录的 Windows 故障表明整个生态的 Windows CI 覆盖不足。针对 Windows 用户的开发者应预期需要投入平台特定的测试基础设施。

6. **OIDC/Device-Code 认证是企业级的基础配置**
   ZeroClaw 的 ADR-017 实现和 OpenClaw 的邮件发送方验证表明企业用户期望 SSO 集成。缺少 OIDC 支持的项目将面临企业采用障碍。

### 价值主张总结

| 项目 | 最佳场景 | 注意事项 |
|---------|----------|---------|
| **OpenClaw** | 自托管多渠道个人助手 | 受限硬件上的 Gateway 稳定性 |
| **Hermes Agent** | 研究和提供商路由实验 | 仅 Canary 发布，稳定性较低 |
| **ZeroClaw** | 严格安全要求的企业场景 | v1.0 预发布，S1 稳定性问题活跃 |
| **QwenPaw** | 创作者应用和子 Agent 开发 | Bug 密集，发布后稳定化阶段 |

---

*报告数据来源：OpenClaw、Hermes Agent、IronClaw、QwenPaw 和 ZeroClaw 的 GitHub 活动数据 — 2026-11-30*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the technical report from English to Simplified Chinese. I need to:

1. Translate all the text content to Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, blockquotes, etc.)
3. Keep URLs, links, code spans, numbers, dates, version tags, file paths as-is
4. Keep project names, repository slugs, usernames, issue/PR references unchanged
5. Use natural technical Chinese register

Let me go through and translate section by section, making sure to preserve formatting and use appropriate technical Chinese terminology.

Key terms to translate consistently:
- "Project Digest" → 项目简报
- "Releases" → 版本发布
- "Overview" → 概览
- "Project Progress" → 项目进展
- "Community Hot Topics" → 社区热点
- "Bugs & Stability" → 问题与稳定性
- "Feature Requests & Roadmap Signals" → 功能请求与路线图信号
- "User Feedback Summary" → 用户反馈摘要
- "Backlog Watch" → 待办关注
- "Summary Metrics" → 摘要指标

Let me translate this carefully.
</think>


# Hermes Agent 项目简报

**日期：** 2026年11月30日  
**仓库：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. 今日概览

Hermes Agent 在过去24小时内保持了强劲的开发节奏，共更新了50个 issue 和50个 PR。项目于11月29日发布了两个 canary 版本（v0.23.5），持续快速迭代。社区参与度高，34个 open issue 和38个 open PR 表明协作活跃。值得注意的是，安全相关修复受到重点关注，特别是配置文件克隆、版本探测和压缩处理方面。密钥库基础设施持续完善，多个关联 PR 正在推进审查。

---

## 2. 版本发布

### v0.23.5 版本（Canary）

**发布日期：** 2026年11月29日  
**标签：** `canary.20261129T161541Z-v0.23.5`、`canary.20261129T064533Z-v0.23.5`

今日发布了两个 Hermes Agent v0.23.5 的滚动构建版本。这些均为预发布版本，发布说明中未提供正式变更日志。用户可通过 DMG 包下载 macOS（Apple Silicon）版本的 Hermes Desktop 二进制文件。

> **注意：** Canary 版本为预发布构建；生产环境部署请查阅稳定版发布文档。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 描述 | 状态 |
|----|------|------|
| [#160201](https://github.com/NousResearch/hermes-agent/pull/160201) | 重构(providers)：解耦 Gemini 核心边界并整合捆绑式 provider 插件 | CLOSED |
| [#159595](https://github.com/NousResearch/hermes-agent/pull/159595) | 目录：mediarag 0.1.23 升级 | CLOSED |
| [#21000](https://github.com/NousResearch/hermes-agent/pull/21000) | 特性(feishu)：通过 Card JSON 2.0 实现完整 Markdown 渲染 | CLOSED |
| [#160232](https://github.com/NousResearch/hermes-agent/pull/160232) | 修复(gateway)：启动时等待延迟分配的 webapp.host 地址 | CLOSED |

**重要进展：**

- **Provider 架构重构 (#160201)：** 对 Gemini provider 代码进行重大内部重构，解耦核心逻辑，整合 provider 插件接口。此举提升了可维护性，并为未来插件扩展性奠定基础。

- **飞书集成 (#21000)：** 飞书平台消息现已支持完整 Markdown 渲染，通过 Card JSON 2.0 原生支持表格、标题、代码块和引用块。

- **Gateway 启动稳定性 (#160232)：** 修复了网关初始化时因 webapp.host 延迟赋值导致的竞态条件问题。

### 正在审查的 Open PR

| PR | 描述 | 优先级 |
|----|------|--------|
| [#156503](https://github.com/NousResearch/hermes-agent/pull/156503) + [#156779](https://github.com/NousResearch/hermes-agent/pull/156779) | 密钥库路由基础设施（关联 PR） | P3 |
| [#152354](https://github.com/NousResearch/hermes-agent/pull/152354) | 密钥库端口基础 | P3 |
| [#158450](https://github.com/NousResearch/hermes-agent/pull/158450) | 配置文件重命名未重置路由接收方 bot | P2 |
| [#159387](https://github.com/NousResearch/hermes-agent/pull/159387) | 端点拒绝角色化轮次时的压缩重试扁平化 | P2 |
| [#161673](https://github.com/NousResearch/hermes-agent/pull/161673) | 停止版本探测的惰性获取 | P2 |
| [#161672](https://github.com/NousResearch/hermes-agent/pull/161672) | Browser-harness 升级以兼容 Python 3.14 | P2 |
| [#161675](https://github.com/NousResearch/hermes-agent/pull/161675) | 安全：配置文件克隆不得继承源配置的命令白名单 | P3 |

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

1. **[#133421](https://github.com/NousResearch/hermes-agent/issues/133421)** — 浏览器会话守卫错误拒绝获得焦点的聊天面板（14条评论）
   - **组件：** Desktop、Gateway
   - **严重程度：** P2
   - **根因：** Desktop 浏览器前台守卫将请求与主聊天窗口对比，而非当前焦点聊天窗口，错误地拒绝了有效的前台会话。
   - **用户影响：** 用户在切换聊天面板时遇到意外的会话拒绝。

2. **[#86421](https://github.com/NousResearch/hermes-agent/issues/86421)** — 压缩：重新注入 skill 内容（11条评论）
   - **组件：** Agent、Skills
   - **严重程度：** P2
   - **讨论：** 关于会话压缩期间如何处理 skill 内容的长期设计讨论，可在陈旧标记时重新注入 skill 或阻塞。
   - **意义：** 涉及核心 skill 加载和上下文压缩管道。

3. **[#106919](https://github.com/NousResearch/hermes-agent/issues/106919)** — 非值守记忆合并的用户主动选择加入（9条评论）
   - **组件：** Agent、Tools（Memory）
   - **严重程度：** P3
   - **请求：** 用户主动选择加入自主记忆合并，同时保持非值守替换/审批作为默认行为。
   - **用户需求：** 高级用户希望控制后台记忆管理。

4. **[#156436](https://github.com/NousResearch/hermes-agent/issues/156436)** — Windows MSYS bash 8192-wchar 截断问题（7条评论）
   - **组件：** CLI、Terminal、File tools
   - **严重程度：** P1
   - **平台：** Windows（MSYS/Git-for-Windows）
   - **问题：** 每个命令的包装脚本在配置文件声明大量 `key_env` 名称时超出截断限制，导致 bash 语法错误。

5. **[#161484](https://github.com/NousResearch/hermes-agent/issues/161484)** — Owner 准入身份检查拒绝 LCM EnvironmentFile 单元（4条评论）
   - **组件：** CLI、Gateway
   - **领域：** 认证
   - **问题：** 部署 owner 准入子系统后出现集群部署失败；看板工作器因身份验证被确定性拒绝。

### 关注度最高的 PR（按优先级/讨论量）

| PR | 重点领域 | 要点 |
|----|----------|------|
| [#156503](https://github.com/NousResearch/hermes-agent/pull/156503) | 密钥基础设施 | 统一所有读写操作的密钥库路由 |
| [#161675](https://github.com/NousResearch/hermes-agent/pull/161675) | 安全修复 | 防止配置文件克隆时继承命令白名单 |
| [#159387](https://github.com/NousResearch/hermes-agent/pull/159387) | 压缩 | 角色化轮次被拒绝时的重试机制 |

---

## 5. 问题与稳定性

### 关键及高优先级问题

| Issue | 标题 | 严重程度 | 状态 | 修复 PR |
|-------|------|----------|------|---------|
| [#156436](https://github.com/NousResearch/hermes-agent/issues/156436) | Windows MSYS bash 大量 key_env 名称导致的截断问题 | **P1** | OPEN | — |
| [#159527](https://github.com/NousResearch/hermes-agent/issues/159527) | 容器启动：stranded gateway_state 导致自动启动永久失效 | **P1** | OPEN | — |
| [#133421](https://github.com/NousResearch/hermes-agent/issues/133421) | 浏览器会话守卫拒绝获得焦点的聊天面板 | **P2** | OPEN | — |
| [#158450](https://github.com/NousResearch/hermes-agent/pull/158450) | 配置文件重命名未重置路由接收方 bot | **P2** | PR OPEN | Yes |
| [#159387](https://github.com/NousResearch/hermes-agent/pull/159387) | 压缩重试扁平化摘要 | **P2** | PR OPEN | Yes |
| [#161673](https://github.com/NousResearch/hermes-agent/pull/161673) | 版本探测惰性获取导致磁盘填满 | **P2** | PR OPEN | Yes |
| [#161672](https://github.com/NousResearch/hermes-agent/pull/161672) | Browser-harness Python 3.14 兼容性修复 | **P2** | PR OPEN | Yes |

### 中低优先级问题

| Issue | 标题 | 严重程度 | 状态 | 备注 |
|-------|------|----------|------|------|
| [#161409](https://github.com/NousResearch/hermes-agent/issues/161409) | Gateway 从错误的卷创建 Docker 沙箱 | P3 | OPEN | 影响配置文件隔离 |
| [#161632](https://github.com/NousResearch/hermes-agent/issues/161632) | Nix 安装无法惰性安装 keychain extra | P3 | OPEN | 安装路径问题 |
| [#123193](https://github.com/NousResearch/hermes-agent/issues/123193) | 插件守卫正则交替触发误报 | P3 | OPEN | 阻止合法插件 |
| [#145011](https://github.com/NousResearch/hermes-agent/issues/145011) | SSH 重连产生空闲终端，完整重写 .hermes | P2 | OPEN | 性能回归 |

### 近期修复（今日关闭）

- **#147798：** 启用 dashboard.turn_isolation 时跳过进程内 agent 预热
- **#161664：** 网关看门狗在磁盘压力下以退出码75退出（异步 fsync 问题）
- **#155933：** 从侧边栏文件夹创建会话时保留多列布局
- **#156363：** 防止边界切割推理折叠中的重复回复

**稳定性评估：** 项目展示了活跃的问题管理，仍有多个 P1/P2 问题待解决，特别是 Windows 兼容性和容器启动边缘情况。多个修复 PR 正在审查中，预计将及时解决。

---

## 6. 功能请求与路线图信号

### 值得关注的功能请求

| Issue | 请求 | 优先级 | 信号 |
|-------|------|--------|------|
| [#106919](https://github.com/NousResearch/hermes-agent/issues/106919) | 非值守记忆合并的用户主动选择加入 | P3 | 记忆管理精细化趋势 |
| [#130532](https://github.com/NousResearch/hermes-agent/issues/130532) | Skill 写入的大小预算（机械上限 + 尾部信号） | P3 | 自我改进审查强化 |
| [#135411](https://github.com/NousResearch/hermes-agent/issues/135411) | execute_code 工具的可配置沙箱白名单 | P3 | MCP 工具/代码模式集成 |
| [#141263](https://github.com/NousResearch/hermes-agent/issues/141263) | 可折叠的侧边栏插件导航行 | P3 | 无障碍/可用性关注 |
| [#160908](https://github.com/NousResearch/hermes-agent/issues/160908) | 看板通知统一投递契约 | P2 | 通知系列设计整合 |
| [#156361](https://github.com/NousResearch/hermes-agent/issues/156361) | fallback_providers 中逐条 `for_models` glob 选择器 | P2 | Provider 灵活性增强 |

### 开发中的功能（Open PR）

| PR | 功能 | 影响 |
|----|------|------|
| [#144836](https://github.com/NousResearch/hermes-agent/pull/144836) | 插件后台审查目标注册 | 扩展插件的记忆/skill 存储能力 |
| [#156503](https://github.com/NousResearch/hermes-agent/pull/156503) | 统一密钥库路由 | 集中式凭证管理 |
| [#157223](https://github.com/NousResearch/hermes-agent/pull/157223) | `gateway.client_only` 模式 | 远程主 Desktop 主机支持 |
| [#158254](https://github.com/NousResearch/hermes-agent/pull/158254) | Desktop 编辑器中的结构化大纲自动格式化 | 增强写作体验 |
| [#158255](https://github.com/NousResearch/hermes-agent/pull/158255) | 服务器持久化的跨机器布局保存/恢复 | 多设备工作空间连续性 |

**路线图信号：** 功能管线重点强调：
1. **安全加固**（密钥库、配置隔离、插件守卫）
2. **多实例支持**（仅客户端模式、跨机器布局）
3. **平台扩展**（MCP 集成、飞书 Markdown）
4. **可用性改进**（可折叠 UI、结构化格式）

---

## 7. 用户反馈摘要

### 用户反馈痛点

| 类别 | 问题 | 用户影响 |
|------|------|----------|
| **会话管理** | 浏览器守卫拒绝有效前台会话 (#133421) | 用户无法正确切换聊天面板 |
| **Windows 兼容性** | MSYS bash 截断破坏终端工具 (#156436) | 大量 key_env 声明的 Windows 用户无法使用终端/文件工具 |
| **配置文件克隆安全** | 命令白名单被复制到克隆体 (#161675) | 安全边界违反；运维人员的永久审批被克隆所有者继承 |
| **Nix 安装** | keychain extra 无法访问 (#161632) | Nix 管理的安装无法使用密钥库存储，需手动覆盖 |
| **SSH 性能** | 重连开销大，完整重写 .hermes (#145011) | 远程 SSH 用户在 32MB+ Hermes 树结构下体验缓慢重连 |

### 正面反馈信号

- **插件生态增长：** mediarag 更名为 bibliotheque (#161677) 表明插件维护活跃
- **Gateway 稳定性：** 启动顺序改进 (#160232) 解决了已知竞态条件
- **飞书集成：** 完整 Markdown 支持 (#21000) 改善了非英语市场可用性

### 未满足的用户需求

1. **记忆管理透明度：** 用户要求对自主合并有明确控制权 (#106919)
2. **Skill 写入边界：** Skill 文件增长缺乏机械限制 (#130532)
3. **沙箱灵活性：** MCP 工具无法从 execute_code 沙箱调用 (#135411)
4. **多列持久化：** Desktop 布局未在会话/文件夹间保留 (#155933)

---

## 8. 待办关注

### 需要维护者关注的问题（超过7天无活动或陈旧）

| Issue | 标题 | 时长 | 状态 | 备注 |
|-------|------|------|------|------|
| [#86421](https://github.com/NousResearch/hermes-agent/issues/86421) | 压缩 skill 重新注入 | 约107天 | OPEN | 高影响力设计决策待定；涉及核心管道 |
| [#106919](https://github.com/NousResearch/hermes-agent/issues/106919) | 非值守记忆合并选择加入 | 约82天 | OPEN | 待决策；影响记忆工具行为 |
| [#123193](https://github.com/NousResearch/hermes-agent/issues/123193) | 插件守卫正则误报 | 约66天 | OPEN | 阻止合法插件；需守卫规则细化 |
| [#130532](https://github.com/NousResearch/hermes-agent/issues/130532) | Skill 大小预算 | 约60天 | OPEN | 自我改进审查强化 |
| [#141263](https://github.com/NousResearch/hermes-agent/issues/141263) | 可折叠侧边栏插件行 | 约43天 | OPEN | 无障碍请求 |
| [#144836](https://github.com/NousResearch/hermes-agent/pull/144836) | 插件后台审查目标 | 约35天 | PR OPEN | RFC #143428 实现 |

### 等待审查的 PR

| PR | 标题 | 时长 | 阻塞 |
|----|------|------|------|
| [#152354](https://github.com/NousResearch/hermes-agent/pull/152354) | 密钥库端口 | 约20天 | 关联 PR #156503、#156779 |
| [#156503](https://github.com/NousResearch/hermes-agent/pull/156503) | 密钥库路由 | 约14天 | 核心密钥基础设施 |
| [#156779](https://github.com/NousResearch/hermes-agent/pull/156779) | 远程密钥库 | 约13天 | 高级部署场景 |
| [#144836](https://github.com/NousResearch/hermes-agent/pull/144836) | 插件后台审查目标 | 约35天 | 插件扩展性 |

### 长期讨论线程

- **压缩管道 (#86421)：** 107天的 skill 重新注入策略讨论显示了复杂性。该问题涉及 skill 加载和上下文压缩的交互，需要仔细的架构决策。

- **密钥库基础设施 (#152354 → #156503 → #156779)：** 三个关联 PR 跨越约20天，表明安全关键变更的审查过程严谨。

---

## 摘要指标

| 指标 | 数值 |
|------|------|
| 过去24小时更新的 Issue 总数 | 50 |
| Open/活跃 Issue | 34 |
| 已关闭 Issue | 16 |
| 过去24小时更新的 PR 总数 | 50 |
| Open PR | 38 |
| 已合并/关闭 PR | 12 |
| 新版本发布 | 2（v0.23.5 canary） |
| P1 问题（关键） | 2 |
| P2 问题（高） | 8 |
| 安全修复（PR） | 2 |

---

*生成日期：2026年11月30日*  
*数据来源：NousResearch/hermes-agent GitHub 仓库*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all headings, text, table content
2. Preserve all formatting - tables, lists, bold, code blocks, URLs, numbers, etc.
3. Keep technical terms, project names, version numbers, issue references as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: QwenPaw 项目日报 — 2026-11-30

Section 1: 今日概览
- Keep the numbers and facts
- Translate descriptions naturally

Section 2: 发版情况
- Translate headers and descriptions
- Keep version numbers

Section 3: 项目进展
- Tables need careful translation
- Keep PR numbers, links

Section 4: 社区热点
- Translate discussion summaries

Section 5: BUG 与稳定性
- Tables with Chinese descriptions

Section 6: 功能需求与路线图信号
- Feature request descriptions

Section 7: 用户反馈
- Pain points and satisfaction signals

Section 8: 待处理项
- Backlog items

Let me do the translation now, making sure to use proper technical Chinese terminology.
</think>


# QwenPaw 项目日报 — 2026-11-30

## 1. 今日概览

QwenPaw 今日保持高开发活跃度，过去 24 小时内有 25 个 issue 和 28 个 PR 有更新，但未发布新版本。项目当前重点关注多个组件的稳定性问题——尤其是 Console UI（流式输出卡顿、波浪号解析）、Creator App（恢复预算、工具包隔离）以及平台层面的问题（定时任务 API 错误、模型发现）。社区参与度保持强劲，今日有 7 个 PR 关闭/合并，其中包含多个首次贡献者提交的修复，覆盖了长期存在的 bug。Bug 待处理列表较长，目前有 20+ 个 open 状态 issue，表明维护者需要在 Windows 兼容性、内存管理、治理/安全功能等方面进行优先级排序。

## 2. 发版情况

**过去 24 小时内无新版本发布**。最新稳定版本仍为 **v2.3.0-post1**（在 issue #8977 中提及），预览版 v2.3.1b1 和 b2 已发布。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 标题 | 状态 | 影响 |
|----|------|------|------|
| [#8958](https://github.com/agentscope-ai/QwenPaw/pull/8958) | fix(e2e): 分页聊天历史中每个 prompt 对应其回复 | Closed | 聊天历史分页正确性 |
| [#7413](https://github.com/agentscope-ai/QwenPaw/pull/7413) | fix(runtime): 流式生成器关闭时保留状态 | Closed | 中断期间的运行时稳定性 |

### 评审中的活跃 PR（值得关注的）

| PR | 作者 | 规模 | 描述 |
|----|------|------|------|
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) | yaozy2020 | XXXL | **feat(console): 支持运行时 base-path 部署** — 支持 `QWENPAW_BASE_PATH` 以适配反向代理前缀 |
| [#8588](https://github.com/agentscope-ai/QwenPaw/pull/8588) | xypang33-sketch | XXL | fix(memory): OpenViking 后续清理、兼容性及关闭修复 |
| [#8859](https://github.com/agentscope-ai/QwenPaw/pull/8859) | zhaozhuang521 | XXXL | fix(console): 明确确认与审批交互逻辑 |

### 首次贡献者的 PR

- [#8965](https://github.com/agentscope-ai/QwenPaw/pull/8965) — fix(crons): 修复定时动作的默认工作区问题（修复 #8960）
- [#8966](https://github.com/agentscope-ai/QwenPaw/pull/8966) — fix(code-mode): 隔离子轮次中的执行工具包上下文
- [#8961](https://github.com/agentscope-ai/QwenPaw/pull/8961) — fix(console): Markdown 删除线需双波浪号
- [#8944](https://github.com/agentscope-ai/QwenPaw/pull/8944) — fix(loop): ToolCallBudgetGate 每个工具调用只计数一次

**进展摘要：** 今日活动以 bug 修复为主，涵盖 UI 渲染问题（波浪号解析、流式输出卡顿）、API 可靠性（定时任务端点、模型发现）以及循环控制逻辑（ToolCallBudgetGate、恢复预算）。

---

## 4. 社区热点

### 评论量最高的讨论

1. **[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) — 企业版 Platform-Worker 实现评审** (3 条评论)
   - **主题：** 基于 QwenPaw 构建的企业版寻求上游集成指导
   - **意义：** 表明企业级采用；维护者需要提供扩展接口路线图
   - **潜在需求：** 清晰的的企业扩展贡献路径、模块化架构指导

2. **[#8134](https://github.com/agentscope-ai/QwenPaw/issues/8134) — 聊天历史与上下文窗口关联问题** (11 条评论，已关闭)
   - **主题：** 用户反馈聊天历史消失；怀疑上下文窗口管理影响持久化
   - **结论：** 已关闭；表明用户对会话管理与上下文管理的概念存在持续混淆
   - **潜在需求：** 加强用户教育，理解上下文窗口限制与存储的区别

3. **[#8956](https://github.com/agentscope-ai/QwenPaw/issues/8956) — Creator App 测试自 #8785 以来失败** (4 条评论)
   - **主题：** 共享恢复预算导致强制步骤重新运行额外的 provider 调用
   - **关联 PR：** [#8957](https://github.com/agentscope-ai/QwenPaw/pull/8957) 尝试修复
   - **潜在需求：** 在不耗尽预算的情况下实现健壮的恢复机制

4. **[#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915) — Console WebUI 虚拟滚动** (4 条评论，已关闭)
   - **主题：** 2026 年 4 月的功能请求，现已实现
   - **潜在需求：** 长对话历史的性能优化

### 功能请求关注度

- **[#8975](https://github.com/agentscope-ai/QwenPaw/issues/8975)** — Qichacha MCP 连接器，支持 OAuth（2 条评论）
- **[#8938](https://github.com/agentscope-ai/QwenPaw/issues/8938)** — Composer 迁移至富文本编辑器（Lexical）问题（1 条评论）

---

## 5. BUG 与稳定性

### 严重 BUG（活跃中）

| # | 问题 | 严重度 | 修复 PR | 状态 |
|---|------|--------|---------|------|
| 1 | [#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977) Console 聊天 UI 流式输出时卡顿 — 别名闭包重复计算 | **高** | 无 | Open |
| 2 | [#8971](https://github.com/agentscope-ai/QwenPaw/issues/8971) 获取 Models 失败（Desktop v2.3.0-post1） | **高** | 无 | Open |
| 3 | [#8960](https://github.com/agentscope-ai/QwenPaw/issues/8960) Cron API 返回 500 — 拼写错误 `mam._workspaces` | **高** | [#8965](https://github.com/agentscope-ai/QwenPaw/pull/8965) | 评审中 |
| 4 | [#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) 子 agent 生成时泄露父级的 `_execution_toolkit`（Code Mode） | **中** | [#8966](https://github.com/agentscope-ai/QwenPaw/pull/8966) | 评审中 |
| 5 | [#8962](https://github.com/agentscope-ai/QwenPaw/issues/8962) QQ 频道重连监督进程永久退出 | **中** | [#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963) | 评审中 |
| 6 | [#8943](https://github.com/agentscope-ai/QwenPaw/issues/8943) ToolCallBudgetGate 每次迭代双重计数 | **中** | [#8944](https://github.com/agentscope-ai/QwenPaw/pull/8944) | 评审中 |

### 今日修复合并的 BUG

| # | 问题 | 修复 PR |
|---|------|---------|
| [#8980](https://github.com/agentscope-ai/QwenPaw/issues/8980) | 定时任务流式模式未显示实时输出 | —（刚关闭） |
| [#8948](https://github.com/agentscope-ai/QwenPaw/issues/8948) | 单个 `~` 被解析为删除线分隔符 | [#8961](https://github.com/agentscope-ai/QwenPaw/pull/8961) |
| [#7410](https://github.com/agentscope-ai/QwenPaw/issues/7410) | 异步生成器关闭时运行时状态丢失 | [#7413](https://github.com/agentscope-ai/QwenPaw/pull/7413) |

### 回归/Windows 兼容性问题

- [#8970](https://github.com/agentscope-ai/QwenPaw/issues/8970) — Windows Shell 测试中使用 POSIX 命令
- [#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968) — Windows ACP stdin-close 测试挂起
- [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967) — Windows Desktop 中文日期格式、图片粘贴截断、Markdown 表格裁剪
- [#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978) — Desktop 外部链接按钮不可用

### 安全/治理 BUG

- [#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) — 治理规则按字面文本匹配，而非实际行为
- [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972) — 多个工具调用路径跳过治理检查（run_tool_batch、MCP、spawn_subagent）

---

## 6. 功能需求与路线图信号

### 用户请求且有社区支持的特性

| # | 功能 | 👍 | 分析 |
|---|------|----|------|
| [#8975](https://github.com/agentscope-ai/QwenPaw/issues/8975) | Qichacha MCP 连接器，支持 OAuth | 0 | 第三方集成；契合 MCP 生态扩展趋势 |
| [#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915) | Console WebUI 虚拟滚动 | 1 | **已完成** — 表明大规模 UI 性能有需求 |
| [#8938](https://github.com/agentscope-ai/QwenPaw/issues/8938) | Composer 使用富文本编辑器（Lexical） | 0 | 表明对增强消息编辑功能有需求 |

### 路线图信号

1. **运行时 Base-Path 部署** ([#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719), XXXL) — 企业/反向代理特性评审中
2. **企业版 Platform-Worker 架构** ([#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)) — 企业用户寻求集成路径
3. **MCP 生态扩展** — 多个 MCP 相关 issue/PR 表明持续投入 MCP 连接性

**预测下一版本优先级：**
- 流式 UI 和定时任务功能的稳定性修复
- Windows 兼容性改进
- 可能完成 base-path 部署功能

---

## 7. 用户反馈摘要

### 痛点

| 类别 | 证据 | 用户影响 |
|------|------|----------|
| **流式输出性能** | #8977 — UI 冻结数十秒 | 严重用户体验下降；生产力损失 |
| **模型发现失败** | #8971 — Desktop 版 Models 不加载 | 阻塞基本功能 |
| **聊天持久化困惑** | #8134 — 历史记录"消失" | 用户信任/满意度；可能是文档缺口 |
| **定时任务 UX** | #8980 — 流式模式未按预期工作 | 功能静默失败 |
| **Windows 体验** | #8967, #8970, #8968 | Windows 支持碎片化 |
| **外部链接** | #8978 — 按钮不可用 | 导航中断 |

### 正面信号

- 虚拟滚动功能 (#3915) 实现后正面关闭
- 企业用户 (#8959) 承诺走上游贡献路径
- 多个首次贡献者提交高质量 PR
- 今日关闭 8 个 PR，表明评审吞吐量活跃

### 涌现的使用场景

1. **企业部署** — Platform-Worker 架构支撑组织级使用
2. **Creator App 开发** — 子 agent 生成、代码模式执行
3. **MCP 集成** — Qichacha、OAuth 流程、工具发现

---

## 8. 待处理项监控

### 需要维护者关注的问题（超过 7 天无更新）

| # | 问题 | 时长 | 优先级 | 关注点 |
|---|------|------|--------|--------|
| [#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915) | WebUI 虚拟滚动 | 约 7 个月 | 已解决 | 已关闭，但表明功能周期较长 |
| [#3923](https://github.com/agentscope-ai/QwenPaw/issues/3923) | Chat API 无分页 → 1GB 内存 | 约 7 个月 | 已解决 | 与 #3915 相关 |
| [#7410](https://github.com/agentscope-ai/QwenPaw/issues/7410) | 运行时状态保留 | 约 3 个月 | 已解决 | 刚合并 |
| [#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) | 治理规则绕过 | 1 天 | **安全** | 需要安全评审 |
| [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972) | 工具调用治理缺口 | 1 天 | **安全** | 需要安全评审 |
| [#8981](https://github.com/agentscope-ai/QwenPaw/issues/8981) | MCP Driver 命名空间冲突 | 当天 | 中 | 静默失败 |

### 需要评审的陈旧 PR

| PR | 标题 | 时长 | 阻塞因素 |
|----|------|------|----------|
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) | 运行时 base-path 部署 | 17 天 | 评审中（XXXL 规模） |
| [#8588](https://github.com/agentscope-ai/QwenPaw/pull/8588) | OpenViking 清理 | 25 天 | 评审中 |
| [#8859](https://github.com/agentscope-ai/QwenPaw/pull/8859) | Console 确认/审批 | 7 天 | 评审中 |

### 长期主题

1. **Windows 兼容性** — 多个反复出现的 Windows 特定 bug 表明需要专门的 CI 覆盖
2. **内存管理** — 聊天历史分页/虚拟滚动已处理，需持续监控
3. **治理/安全** — 今日新增两个安全相关 issue；维护者应优先评审

---

## 快速统计

| 指标 | 数值 |
|------|------|
| Issue 更新（24h） | 25（20 open, 5 closed） |
| PR 更新（24h） | 28（20 open, 8 merged/closed） |
| 新版本发布 | 0 |
| 首次贡献者 PR | 4 |
| 安全相关 issue | 2 |
| 无修复 PR 的严重 bug | 2 |

---

*日报数据来源：agentscope-ai/QwenPaw GitHub 仓库，2026-11-30*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate a GitHub project digest from English to Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

## 1. Today's Overview

ZeroClaw 在过去 24 小时内保持高强度的开发节奏，共 **50 个 PR 更新** 和 **12 个 Issue 触及**，但**未发布新版本**。项目在多个方向上积极加强安全防护——3 个合并/关闭的 PR 涉及安全修复（RUSTSEC 补丁、OIDC 刷新令牌、密钥写入强制），同时有 11 个新 Issue 或活跃 Issue 被打开。一个关键的 S1 级别 bug 导致守护进程启动时挂起，同时伴随着多个 P1 安全问题跟踪紧急停止（emergency-stop）执行。多后端内存支持（MariaDB、Turso）和提供商增强（Qwen 视频输入、Codex 工作区保留）也在同步推进。整体健康状态为**活跃但高风险**，安全和稳定性工作争夺着开发资源。

## 2. Releases

**过去 24 小时内未发布新版本**。项目仍处于预 v1.0.0 阶段，进度在 [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) 中追踪。

## 3. Project Progress

### Merged/Closed PRs (3 of 6 closed items)
| PR | Title | Category |
|----|-------|----------|


| [#12805](https://github.com/zeroclaw-labs/zeroclaw/pull/12805) | feat(oidc): redeem refresh grants through a versioned state machine | Security / Auth |
| [#12811](https://github.com/zeroclaw-labs/zeroclaw/pull/12811) | fix(deps): patch curve25519-dalek for RUSTSEC-2026-0620 | Dependency / Security |
| [#12028](https://github.com/zeroclaw-labs/zeroclaw/pull/12028) | test(session): cover multiline Unicode JSONL framing | Testing |

### Notable Open PRs (44 active)
- **Qwen MP4 video support**: [#12578](https://github.com/zeroclaw-labs/zeroclaw/pull/12578) + [#12579](https://github.com/zeroclaw-labs/zeroclaw/pull/12579) — dual PRs enabling MP4 video input via MCP resources and provider streaming paths
- **macOS computer_use tool**: [#12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776) — opt-in feature-flagged built-in for agent desktop interaction
- **MariaDB backend**: [#12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) — adding MariaDB/MySQL as opt-in memory backend with keyword recall
- **Turso preview**: [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) — draft PR exploring local Turso integration
- **Gateway security hardening**: [#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792) — admin locality, Gmail webhook fail-closed, rate-limiter capacity, WebAuthn isolation
- **UI injection hardening**: [#12798](https://github.com/zeroclaw-labs/zeroclaw/pull/12798) — removes shell injection vector in zerocode editor, hardens Canvas CSP
- **Scoped HTTP credentials**: [#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) — write-only encrypted credential management bound to HTTPS origins

## 4. Community Hot Topics

### Most Active Issues by Discussion Volume

The most engaged discussions center on two critical emergency-stop issues — [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) about CLI-only enforcement versus runtime behavior, and [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) proposing complete enforcement across in-flight operations. Additional concerns include daemon startup hangs from accumulated temp files ([#12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570)), v1.0.0 planning ([#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)), unpatched third-party vulnerabilities ([#12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158)), and sensitivity threshold directionality ([#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067)). The emergency-stop gap dominates the conversation, with the RFC specifically addressing in-flight operation enforcement.

### Severity Rankings (Open Issues)

| Severity | Issue | Summary | Fix PR? |
|----------|-------|---------|---------|
| **S1** | [#12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570) | Daemon hangs at startup when log directory holds millions of `runtime-trace.tmp.*` files from failed rolling trims | None |
| **S2** | [#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799) | `forbidden_paths` and `workspace_only` do not apply to MCP tool arguments | None |
| **S2** | [#12802](https://://github.com/zeroclaw-labs/zeroclaw/issues/12802) | Status/dashboard report per-agent memory selector instead of effective backend | None |
| **S3** | [#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) | `untrusted_guard_sensitivity` moves prompt guard and leak detector in opposite directions | None |
| **S?** | [#12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810) | Cron `delivery.to` accepts any recipient outside peer groups | None |

### Closed Bug
- [#12719](https://github.com/zeroclaw-labs/zeroclaw/issues/12719) — macOS test timing window failure (200ms race condition) — **acknowledged but not resolved**

**Assessment:** The S1 daemon hang ([#12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570)) is the most urgent stability concern. Multiple S2 bugs involve configuration enforcement gaps. No fix PRs exist for any open bugs, indicating maintainer bandwidth constraints.

## 5. Feature Requests & Roadmap Signals

### Active Feature Proposals

| Issue | Title |需求信号 | Viability |
|-------|-------|---------|-----------|
| [#12709](https://github.com/zeroclaw-labs/zeroclaw/issues/12709) | Add native local Turso as opt-in memory backend | Draft PR [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) exists | High — concrete implementation started |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | Daemon-held OIDC refresh grants (ADR-017) | Slice 2b merged (#12805), more slices pending | High — active development |
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | Roadmap to v1.0.0 | Epic tracker created | Authoritative guidance |

**Predicted near-term inclusions:**
1. **OIDC refresh grant completion** — ADR-017 tracking indicates multi-slice implementation
2. **MariaDB backend** (#12807) — PR open, tests in progress
3. **Qwen MP4 video** (#12578, #12579) — large dual-PRs likely nearing review

## 6. User Feedback Summary

### Pain Points Identified

| Theme | Evidence | Impact |
|-------|----------|--------|
| **Path security gaps** | [#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799) — MCP tools bypass `forbidden_paths` | High — unauthorized file access risk |
| **Memory backend opacity** | [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802) — status API lies about backend selection | Medium — operational confusion |
| **Startup reliability** | [#12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570) — log file accumulation blocks daemon | Critical — blocks entire workflow |
| **Cron delivery validation** | [#12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810) — no recipient scope enforcement | Medium — unintended message delivery |
| **Third-party security audit** | [#12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158) — 10 vulnerabilities reported | High — external validation of security debt |

### Satisfaction Signals
- Roadmap tracker [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) received the digest's only 👍 reaction, suggesting users appreciate transparent v1.0.0 planning
- Multiple contributors actively filing PRs across security, memory, and provider domains

## 7. Backlog Watch

### Issues Requiring Maintainer Attention (>7 days inactive or blocked)

| Issue | Title | Age | Status | Blocker |
|-------|-------|-----|--------|---------|
| [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) | Emergency stop CLI-only (P1) | ~127 days | Open, no-stale | Active discussion but no fix PR |
| [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) | RFC: Complete emergency-stop enforcement | ~115 days | Blocked | Waiting on #9390 resolution |
| [#12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158) | 10 unpatched security vulnerabilities | ~30 days | Open | External report, no maintainer response |
| [#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) | untrusted_guard_sensitivity config bug | ~34 days | Open | Low priority but unresolved |

The emergency stop gap has persisted since July 2026 without a fix, representing a critical security vulnerability that the community continues to flag. Looking at the overall picture: 12 issues touched in 24 hours with 50 PR updates, no new releases, 2 security fixes merged, 1 critical bug still open, and 2 P1 issues in the backlog. The project's security debt is substantial.
</think>


# ZeroClaw 项目日报 — 2026-11-30

## 1. 今日概览

ZeroClaw 在过去 24 小时内保持高强度开发节奏，共 **50 个 PR 更新** 和 **12 个 Issue 触及**，但**未发布新版本**。项目在多个方向上积极加强安全防护——3 个合并/关闭的 PR 涉及安全修复（RUSTSEC 补丁、OIDC 刷新令牌、密钥写入强制），同时有 11 个新 Issue 或活跃 Issue 被打开。一个关键的 S1 级别 bug 导致守护进程启动时挂起，同时伴随着多个 P1 安全问题跟踪紧急停止（emergency-stop）执行。多后端内存支持（MariaDB、Turso）和提供商增强（Qwen 视频输入、Codex 工作区保留）也在同步推进。整体健康状态为**活跃但高风险**，安全和稳定性工作争夺着开发资源。

---

## 2. 版本发布

**过去 24 小时内未发布新版本**。项目仍处于预 v1.0.0 阶段，进度在 [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) 中追踪。

---

## 3. 项目进展

### 已合并/关闭的 PR（3 / 6 个关闭项）
| PR | 标题 | 类别 |
|----|------|------|
| [#12805](https://github.com/zeroclaw-labs/zeroclaw/pull/12805) | feat(oidc): 通过版本化状态机兑现刷新令牌 | 安全 / 认证 |
| [#12811](https://github.com/zeroclaw-labs/zeroclaw/pull/12811) | fix(deps): 为 RUSTSEC-2026-0620 修补 curve25519-dalek | 依赖 / 安全 |
| [#12028](https://github.com/zeroclaw-labs/zeroclaw/pull/12028) | test(session): 覆盖多行 Unicode JSONL 帧解析 | 测试 |

**关键进展：**
- **OIDC 刷新令牌状态机**（#12805）— ADR-017 实现第 2b 阶段，支持设备绑定会话的守护进程持有刷新令牌
- **RUSTSEC-2026-0620 已修补**（#12811）— 关键加密依赖从 5.0.0 更新至 5.1.0
- **JSONL Unicode 回归覆盖**（#12028）— 改善了测试套件对 Unicode 的容错能力

### 重点开放 PR（44 个活跃）
- **Qwen MP4 视频支持**：[#12578](https://github.com/zeroclaw-labs/zeroclaw/pull/12578) + [#12579](https://github.com/zeroclaw-labs/zeroclaw/pull/12805) — 成对 PR，通过 MCP 资源和提供商流式路径启用 MP4 视频输入
- **macOS computer_use 工具**：[#12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776) — 可选的功能开关内置工具，用于 Agent 桌面交互
- **MariaDB 后端**：[#12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) — 添加 MariaDB/MySQL 作为可选内存后端，支持关键词召回
- **Turso 预览**：[#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) — 探索本地 Turso 集成的 Draft PR
- **网关安全加固**：[#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792) — 管理员地域隔离、Gmail webhook 故障关闭、限流器容量、WebAuthn 隔离
- **UI 注入加固**：[#12798](https://github.com/zeroclaw-labs/zeroclaw/pull/12798) — 消除 zerocode 编辑器中的命令注入向量，强化 Canvas CSP
- **作用域 HTTP 凭证**：[#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) — 仅可写的加密凭证管理，绑定至 HTTPS 来源

---

## 4. 社区热点话题

### 按讨论量排序的活跃 Issue

| Issue | 标题 | 评论数 | 核心主题 |
|-------|------|--------|----------|
| [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) | 紧急停止仅限 CLI；运行时路径不读取该配置 | **6** | 安全契约违约 |
| [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) | RFC：完善飞行中/网络操作的紧急停止执行 | **4** | 安全设计演进 |
| [#12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570) | 守护进程因数百万泄漏临时文件而在启动时挂起 | **3** | 稳定性 / 资源管理 |
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | v1.0.0 路线图 | **2**（+ 👍1）| 项目方向 |
| [#12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158) | 安全审计：10 个未修补漏洞 | **2** | 第三方安全审计 |
| [#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) | untrusted_guard_sensitivity 使守卫和泄漏检测器向相反方向移动 | **2** | 配置行为不一致 |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | 守护进程持有的 OIDC 刷新令牌（ADR-017） | **1** | 认证实现跟踪 |

**分析：** 紧急停止安全契约问题占据讨论主导地位，两个关联 Issue（#9390、#9802）收到的评论最多。社区成员正在推动将目前仅存在于 CLI 路径的安全机制扩展到运行时。路线图跟踪器（#12712）获得了唯一的 👍 反应，表明用户对透明化的 v1.0.0 规划表示认可。

---

## 5. Bug 与稳定性

### 按严重程度排序（开放 Issue）

| 严重程度 | Issue | 摘要 | 修复 PR？ |
|----------|-------|------|-----------|
| **S1** | [#12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570) | 日志目录中存在数百万个 `runtime-trace.tmp.*` 文件时守护进程启动挂起 | 无 |
| **S2** | [#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799) | `forbidden_paths` 和 `workspace_only` 不适用于 MCP 工具参数 | 无 |
| **S2** | [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802) | 状态/仪表盘报告每个 Agent 的内存选择器而非实际后端 | 无 |
| **S3** | [#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) | `untrusted_guard_sensitivity` 使提示词守卫和泄漏检测器向相反方向移动 | 无 |
| **S?** | [#12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810) | Cron `delivery.to` 接受同组外的任何收件人 | 无 |

### 已关闭的 Bug
- [#12719](https://github.com/zeroclaw-labs/zeroclaw/issues/12719) — macOS 测试时序窗口失败（200ms 竞态条件）— **已确认但未解决**

**评估：** S1 守护进程挂起（#12570）是最紧迫的稳定性问题。多个 S2 bug 涉及配置强制执行缺口。所有开放 bug 均无修复 PR，表明维护者带宽不足。

---

## 6. 功能请求与路线图信号

### 活跃功能提案

| Issue | 标题 | 需求信号 | 可行性 |
|-------|------|---------|--------|
| [#12709](https://github.com/zeroclaw-labs/zeroclaw/issues/12709) | 添加本地 Turso 作为可选内存后端 | Draft PR [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) 已存在 | 高 — 具体实现已启动 |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | 守护进程持有的 OIDC 刷新令牌（ADR-017） | Slice 2b 已合并（#12805），更多切片待完成 | 高 — 活跃开发中 |
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | v1.0.0 路线图 | Epic 跟踪器已创建 | 权威指导 |

**预测近期纳入项：**
1. **OIDC 刷新令牌完成** — ADR-017 跟踪表明多切片实现
2. **MariaDB 后端**（#12807）— PR 已打开，测试进行中
3. **Qwen MP4 视频**（#12578、#12579）— 大型成对 PR 可能即将进入评审

---

## 7. 用户反馈摘要

### 痛点识别

| 主题 | 证据 | 影响 |
|------|------|------|
| **路径安全缺口** | [#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799) — MCP 工具绕过 `forbidden_paths` | 高 — 未授权文件访问风险 |
| **内存后端不透明** | [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802) — 状态 API 谎报后端选择 | 中 — 运营困惑 |
| **启动可靠性** | [#12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570) — 日志文件积累阻塞守护进程 | 严重 — 阻塞整个工作流 |
| **Cron 投递验证** | [#12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810) — 无收件人范围强制 | 中 — 非预期消息投递 |
| **第三方安全审计** | [#12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158) — 报告 10 个漏洞 | 高 — 安全债务的外部验证 |

### 满意度信号
- 路线图跟踪器 [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) 收到了日报中唯一的 👍 反应，表明用户认可透明的 v1.0.0 规划
- 多位贡献者积极在安全、内存和提供商领域提交 PR

---

## 8. 积压关注

### 需要维护者关注的问题（超过 7 天不活跃或被阻塞）

| Issue | 标题 | 时长 | 状态 | 阻塞原因 |
|-------|------|------|------|----------|
| [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) | 紧急停止仅限 CLI（P1） | ~127 天 | 开放，未标记过时 | 活跃讨论但无修复 PR |
| [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) | RFC：完善紧急停止执行 | ~115 天 | 被阻塞 | 等待 #9390 解决 |
| [#12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158) | 10 个未修补安全漏洞 | ~30 天 | 开放 | 外部报告，维护者未响应 |
| [#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) | untrusted_guard_sensitivity 配置 bug | ~34 天 | 开放 | 低优先级但未解决 |

**历史最久的 P1：** Issue [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)（紧急停止缺口）自 2026 年 7 月开放至今无修复，代表一个持续被社区关注的重要安全契约缺口。

---

## 摘要表

| 指标 | 数值 |
|------|------|
| Issue 更新（24h） | 12（11 个开放，1 个关闭） |
| PR 更新（24h） | 50（44 个开放，6 个关闭/合并） |
| 新版本发布 | 0 |
| 最活跃 Issue | [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)（6 条评论） |
| 关键 bug | 1（S1：[#12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570)） |
| 已合并安全修复 | 2（[#12805](https://github.com/zeroclaw-labs/zeroclaw/pull/12805)、[#12811](https://github.com/zeroclaw-labs/zeroclaw/pull/12811)） |
| 积压 P1 问题 | 2（[#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)、[#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802)） |

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*