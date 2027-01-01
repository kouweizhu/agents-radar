# OpenClaw 生态日报 2027-01-01

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2027-01-01 03:08 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate the content to natural, fluent Simplified Chinese
2. Preserve all Markdown structure exactly
3. Keep all URLs, project names, slugs, usernames, version tags, etc. in their original form
4. Use the technical register appropriate for a Chinese developer newsletter
5. Output ONLY the translation, no preamble or explanation

Let me carefully translate this piece by piece, maintaining the technical terminology and formatting.
</think>


# OpenClaw 项目简报 — 2027-01-01

## 1. 今日概览

OpenClaw 保持了极高的开发活跃度，**过去 24 小时内有 500 个 issue 和 500 个 PR 发生更新**。项目在 gateway、CLI 以及多平台目标（Android、iOS、web-ui）上均呈现积极态势。当前有三个版本在册，其中包含一个 gateway 专属的 `extended-stable` LTS 对等版本。社区围绕 cron 调度、会话状态管理和 worker 清理等关键议题展开了热烈讨论，维护者队列中有多项 PR 待审，拉取请求吞吐量健康。

---

## 2. 版本发布

### v2026.12.25
**189 次提交 · 170 个 Pull Request · 77 位贡献者**

| 类别 | 详情 |
|----------|---------|
| 平台 | 通用版本 |
| 链接 | [发布说明](https://docs.openclaw.ai/releases/2026.12.25) |

### v2026.11.36
**Gateway 专属 `extended-stable`（LTS 对等）版本**

- 包含 2026 年 11 月底的 OpenClaw 版本
- 包含关键安全更新
- 稳定性和性能修复
- 新增模型支持功能
- 推荐用于需要稳定性保障的生产环境部署

### v2026.12.24
- 回滚改进：升级失败时保留聊天记录并恢复 `HEARTBEAT.md`
- 知识页面所有者现在可以比较并恢复早期版本
- 相关 issue：[#230670](https://github.com/openclaw/openclaw/issues/230670)、[#214099](https://github.com/openclaw/openclaw/issues/214099)

---

## 3. 项目进展

### 今日合并/关闭的重要 PR

| PR | 作者 | 领域 | 摘要 |
|----|--------|------|---------|
| [#238130](https://github.com/openclaw/openclaw/pull/238130) | obviyus | scripts | 通知插件作者旧版 SDK 移除已推迟 |
| [#238138](https://github.com/openclaw/openclaw/pull/238138) | daniel-lxs | knowledge | 修复知识页保存失败（"引用未描述相同的保留来源"） |

### 推进中的 PR（开放、高活跃度）

| PR | 规模 | 作者 | 领域 | 摘要 | 状态 |
|----|------|--------|------|--------|--------|
| [#236742](https://github.com/openclaw/openclaw/pull/236742) | XL | daniel-lxs | docs | **停止在外来内容外包裹模型警告** — 移除网页、搜索结果、PDF、MCP 结果和频道元数据的 `<<<EXTERNAL_UNTRUSTED>>>` 标记 | ⏳ 等待作者 |
| [#236300](https://github.com/openclaw/openclaw/pull/236300) | XL | JasonBuildAI | streaming | **保持长流式回复的响应性** — 修复文本过滤器激活时的二次流式传输失败 | ⏳ 等待作者 |
| [#227229](https://github.com/openclaw/openclaw/pull/227229) | XL | KimGLee | acp | **在子代理 yield 后投递父级回复** — 修复网桥未能发送父回复时的消息投递 | ⏳ 等待作者 |
| [#235939](https://github.com/openclaw/openclaw/pull/235939) | XL | joshavant | exec | **运行命令时保留已批准的包装器** — macOS 沙箱/锁获取安全修复 | ⏳ 等待作者 |
| [#231132](https://github.com/openclaw/openclaw/pull/231132) | S | Alix-007 | gateway | **在代理运行无法启动时保留重写后的 WebChat 错误** | 👀 等待维护者介入 |

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 作者 | 评论数 | 优先级 | 摘要 | 链接 |
|-------|--------|----------|----------|---------|------|
| #130257 | geekforlife | 23 | P2 | **任务账本未记录委托 ACP 运行的 token** — 父轮次显示 $0.04，而子轮次 $14.14 无归属 | [Issue #130257](https://github.com/openclaw/openclaw/issues/130257) |
| #130247 | geekforlife | 22 | P3 | **Cron 任务无法结束：缺少 --until/--max-runs 标志** — 调度器无结束条件 | [Issue #130247](https://github.com/openclaw/openclaw/issues/130247) |
| #160494 | abacha | 20 | P2 | **会话轮换时 cron 运行在准入阶段被拒绝** — 每次重试都重新进入相同的拒绝状态 | [Issue #160494](https://github.com/openclaw/openclaw/issues/160494) |
| #161158 | Angelojiang11 | 19 | P2 | **`gateway restart` 报告失败但退出码为 0** — 60 秒就绪预算硬编码，无法配置 | [Issue #161158](https://github.com/openclaw/openclaw/issues/161158) |
| #232621 | kitiyeung | 15 | P1 | **A2A 任务在代理等待后台命令时丢失最终回复** — 影响范围：消息丢失 | [Issue #232621](https://github.com/openclaw/openclaw/issues/232621) |

### 潜在需求分析

1. **委托运行成本核算**：用户需要在父子代理层级（ACP 架构）中获得准确的 token/成本归属
2. **Cron 生命周期控制**：企业用户需要带终止条件的有限 cron 任务执行
3. **会话轮换可靠性**：计划任务必须在会话 ID 变更时优雅存活
4. **Gateway 重启透明度**：运维人员需要准确的退出码和可配置的健康检查
5. **A2A 协议保真度**：多代理通信必须在后台命令等待期间保留最终回复

---

## 5. Bug 与稳定性

### 关键/高严重级别（P1）

| Issue | 作者 | 严重性 | 影响范围 | 摘要 | 修复 PR |
|-------|--------|----------|--------|---------|--------|
| #232621 | kitiyeung | P1 | 消息丢失 | **A2A 任务在 sessions_yield 时丢失最终回复** | [#227229](https://github.com/openclaw/openclaw/pull/227229) |
| #162636 | lolaopenclaw | P1 | 崩溃循环 | **Gateway 关闭命中 325 秒超时** — spawn-broker worker 永不退出 | — |

### 存在活跃修复 PR 的 P2 问题

| Issue | 修复 PR | 摘要 |
|-------|--------|---------|
| [#161158](https://github.com/openclaw/openclaw/issues/161158) | — | `gateway restart` 退出码问题 |
| [#232509](https://github.com/openclaw/openclaw/issues/232509) | — | Claude Code 运行时将回复隐藏为"思考中" |
| [#213066](https://github.com/openclaw/openclaw/issues/213066) | — | 嵌套 Gateway 禁用了父级的 LaunchAgent |

### 回归监控

- **Worker 清理**：[#165663](https://github.com/openclaw/openclaw/issues/165663) — Gateway 生成的 worker 未被清理 → CPU/RSS 持续攀升，SQLite 锁竞争
- **Discord 运行时**：[#155411](https://github.com/openclaw/openclaw/issues/155411) — Windows 上 JSON 输出前有长达数秒的延迟

---

## 6. 功能请求与路线图信号

### 值得关注的功能请求

| Issue | 作者 | 优先级 | 摘要 | 可能性 |
|-------|--------|----------|---------|------------|
| [#183094](https://github.com/openclaw/openclaw/issues/183094) | etzelm | P2 | **更快的 `backup create --verify`** — 16 GB 归档需 25 分钟，期间 Gateway 完全不可用 | 高 |
| [#197878](https://github.com/openclaw/openclaw/issues/197878) | fatherkam | P3 | **Control UI 中的安全会话快捷键**（Cmd+[/]/Ctrl+[/]） | 中 |
| [#209649](https://github.com/openclaw/openclaw/issues/209649) | — | — | **单对话框中的模型提供商发现**（受阻于 [#223940](https://github.com/openclaw/openclaw/pull/223940)） | 高 |

### 路线图指标

PR 活动暗示了以下即将关注的领域：

- **Android UX 改进**：多个 PR（#237681、#237682、#237680、#237678、#237596）表明 Android UI 正在大幅更新
- **流式传输可靠性**：针对二次流式传输的大规模修复（#236300）
- **外来内容处理**：移除不受信任包装器以改善模型上下文（#236742）
- **插件 SDK 稳定性**：推迟 SDK 移除表明迁移规划谨慎

---

## 7. 用户反馈摘要

### 持续痛点

| 类别 | 示例 | Issue |
|----------|---------|-------|
| **成本归属** | "父轮次 $0.04 vs 子轮次 $14.14" — 委托运行无法追踪 | [#130257](https://github.com/openclaw/openclaw/issues/130257) |
| **Cron 限制** | "没有 until / max-runs / expire 标志" — 无法限定计划任务 | [#130247](https://github.com/openclaw/openclaw/issues/130247) |
| **内存增长** | "17 天内 79,127 条活跃转录事件" — 按轮次 hydrate 拖累性能 | [#209573](https://github.com/openclaw/openclaw/issues/209573) |
| **备份耗时** | "16 GB 归档需 23 至 25 分钟，期间 Gateway 完全不可用" | [#183094](https://github.com/openclaw/openclaw/issues/183094) |

### 正面反馈信号

- v2026.12.24 中的回滚改进获得社区感谢：[@RomneyDa](https://github.com/RomneyDa)、[@daniel-lxs](https://github.com/daniel-lxs)、[@BObereder](https://github.com/BObereder)、[@obviyus](https://github.com/obviyus)
- 知识页面版本比较功能受到管理文档的用户好评

---

## 8. 待处理清单监控

### 需要维护者关注的长期待回复 Issue

| Issue | 等待时长 | 评论数 | 状态 | 摘要 |
|-------|-----|----------|--------|---------|
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | 约 5 个月 | 23 | 开放 | ACP 任务账本 token 追踪 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | 约 5 个月 | 22 | 开放 | Cron 任务结束条件 |
| [#160494](https://github.com/openclaw/openclaw/issues/160494) | 约 4 个月 | 20 | 开放 | 会话轮换导致 cron 拒绝 |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) | 约 4 个月 | 19 | 已关闭 | Gateway 重启退出码 |
| [#165663](https://github.com/openclaw/openclaw/issues/165663) | 约 3 个月 | 12 | 已关闭 | Worker 清理 |

### 待审核 PR

| PR | 作者 | 规模 | 领域 | 摘要 |
|----|--------|------|------|---------|
| [#231132](https://github.com/openclaw/openclaw/pull/231132) | Alix-007 | S | gateway | WebChat 错误保留 |
| [#238139](https://github.com/openclaw/openclaw/pull/238139) | vincentkoc | M | web-ui | Chat 中的 Node-only 路径辅助函数 |
| [#238151](https://github.com/openclaw/openclaw/pull/238151) | vyctorbrzezowski | XS | scripts | Boat runner 上的 Mantis 测试 |
| [#238149](https://github.com/openclaw/openclaw/pull/238149) | roboclaw-bot | S | agents | 插件元数据缓存 |
| [#192877](https://github.com/openclaw/openclaw/pull/192877) | 651juan | S | agents | 实用模型辅助函数的 401 修复 |

---

*简报基于 2027-01-01 OpenClaw 仓库活动生成。数据来源于 GitHub API，通过 OpenClaw issue/PR 元数据获取。*

---

## 横向生态对比

<think>The user wants me to translate the English technical report into Simplified Chinese. The rules specify:
- Output ONLY the translation, no preamble, no explanation, no markdown fences
- Preserve the Markdown structure exactly
- Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
- Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
- Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate this carefully, maintaining all the structure and technical accuracy while making it read naturally in Chinese.

I need to be careful about:
1. Technical terms - some should be kept in English (like AI, API, CI, etc.)
2. Project names stay as-is (OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw)
3. Preserve all markdown formatting
4. Make it flow naturally in Chinese technical writing style
5. Translate comments and implications naturally

Let me go through section by section:

Title: "Personal AI Assistant & Agent Open-Source Ecosystem Report"
翻译：个人 AI 助手与 Agent 开源生态系统报告

Date: January 1, 2027 → 2027年1月1日

Let me translate the whole document now.
</think>


# 个人 AI 助手与 Agent 开源生态系统报告

**报告日期：** 2027年1月1日  
**覆盖范围：** OpenClaw、Hermes Agent、IronClaw、QwenPaw、ZeroClaw

---

## 1. 生态系统概览

2027年初，个人 AI 助手与 Agent 开源生态系统呈现成熟但高度分化的格局。五个追踪项目中，**四个**处于活跃开发状态，其中 **OpenClaw** 以绝对速度领先（24小时内500个 issue/PR），**Hermes Agent** 和 **ZeroClaw** 保持相当但更为稳健的活跃度。生态系统在几个架构模式上趋于收敛——多 Agent 任务编排、会话状态持久化、上下文窗口优化——但在平台目标、安全模型和企业就绪程度上存在明显分化。一个值得注意的空白：**IronClaw** 零活动，疑似归档或社区休眠状态，需持续关注生态系统整合动向。

---

## 2. 活跃度对比

| 项目 | Issue（24小时） | PR（24小时） | Release（24小时） | 健康指标 | 活跃层级 |
|---------|-------------|-----------|----------------|-----------------|---------------|
| **OpenClaw** | 500 | 500 | 3（含 LTS） | 🔥 高活跃 | Tier 1 — 大规模活跃 |
| **Hermes Agent** | 50 | 50 | 1（canary） | ✅ 健康 | Tier 2 — 活跃 |
| **IronClaw** | 0 | 0 | 0 | ⚠️ 休眠 | Tier 4 — 沉寂 |
| **QwenPaw** | 12 | 19 | 0 | ✅ 健康 | Tier 3 — 中等 |
| **ZeroClaw** | 50 | 50 | 0（release 待发） | ⚠️ 混合 | Tier 2 — 活跃（安全债务） |

**关键观察：**

- **OpenClaw** 以10倍于 Hermes/ZeroClaw、40倍于 QwenPaw 的速度运转，最近一次 release 贡献者达77人，远超同类项目常见的3–8人
- **QwenPaw** 的 PR 与 Issue 比最佳（19个 PR vs. 12个 Issue），表明其开发以功能驱动为主，而非 bug 修复内耗
- **ZeroClaw** 在大力推进功能开发的同时存在安全债务（RUSTSEC advisory），企业级采用需谨慎评估
- **IronClaw** 实质上已停止运作，建议持续监控其是否即将废弃或社区交接

---

## 3. OpenClaw 的定位

### 相比同类项目的优势

| 维度 | OpenClaw | 同类对比 |
|-----------|----------|----------------|
| **吞吐量** | 每日500个 issue/PR | 是 Hermes/ZeroClaw 的10倍；是 QwenPaw 的40倍 |
| **发布节奏** | 24小时内3个 release，含 LTS | 仅 Hermes 以 canary build 模式追平 |
| **LTS/稳定性** | `extended-stable` gateway-only release | ZeroClaw（v0.9.x）、Hermes（仅有 canary）——均无正式 LTS |
| **覆盖范围** | 全平台对等（Android、iOS、web-ui、gateway、CLI） | QwenPaw 主攻 AgentScope Platform；ZeroClaw 主打自托管 |
| **社区规模** | 每个 release 周期77位贡献者 | 同类项目通常每次大型 PR 仅3–8人 |

### 技术路线差异

- **OpenClaw** 的重心是**横向平台覆盖**（四个 UI 目标 + gateway + CLI），将移动端和桌面端视为一等公民
- **Hermes Agent** 专注**平台垂直深度**（Feishu 插件生态、Kanban 多 Agent 工作流）
- **ZeroClaw** 采取**安全加固自托管**路线，配备正式审批策略和审计追踪
- **QwenPaw** 聚焦**provider 抽象**（内置 provider、模型发现 API）

### 社区规模对比

OpenClaw 每个 release 周期贡献者达77人，远超同类项目常规水平，暗示其要么拥有更大的付费/维护团队，要么开源吸引力更强，要么贡献者 onboarding 体系更完善。这一规模使其得以推行横向平台策略的同时保持发布速度。

---

## 4. 共同技术焦点

跨项目分析揭示了收敛的技术需求，代表了生态系统的集体技术挑战：

### A. 会话状态与上下文管理

| 项目 | 具体需求 |
|---------|---------------|
| **OpenClaw** | Session slug 查询失败、session 轮换导致 cron 任务中断、ACP 层级委托中的 parent/child token 归属 |
| **Hermes Agent** | Memory provider 在 Gateway session 中缺失 `cwd`、Kanban worker 在上下文压缩时崩溃 |
| **QwenPaw** | NFS 挂载工作区上 session 切换延迟达5–13秒、批量历史 fork 优化 |
| **ZeroClaw** | 系统提示词预算未强制执行、技能静默丢弃、会话转录并发写入数据丢失 |

**跨领域需求：** 在分布式/多进程架构中实现持久化、快速且语义一致的会话状态。每个项目都在处理上下文边界管理问题。

### B. 多 Agent 编排与 Worker 可靠性

| 项目 | 具体需求 |
|---------|---------------|
| **OpenClaw** | 委托 ACP 运行的任务账本追踪、gateway 派生 worker 的清理 |
| **Hermes Agent** | Kanban worker 在 finalize 阶段长任务时硬性失败、压缩竞态条件 |
| **QwenPaw** | Plan 模式 + 子 agent 性能缓慢（30个 worker 的任务耗时122分钟） |
| **ZeroClaw** | ACP 轮次在 daemon RPC 路径上的持久化、cron 递归保护 |

**跨领域需求：** 生产级多 Agent 任务执行，具备资源有界、失败隔离、重试安全的保障。

### C. 上下文窗口与 Token 效率

| 项目 | 具体需求 |
|---------|---------------|
| **OpenClaw** | 文本过滤器激活时二次方增长的流式传输失败、长文本流式响应延迟 |
| **Hermes Agent** | 技能索引注入每次调用约800 token；请求语义检索能力 |
| **QwenPaw** | 通过按需 schema 加载降低 `run_tool_batch` 提示词开销 |
| **ZeroClaw** | 系统提示词预算默认无限制（静默丢弃技能）、历史修剪配置不生效 |

**跨领域需求：** 主动式上下文窗口管理，提供用户可见的预算控制和平稳降级策略。

### D. 平台稳定性

| 项目 | 具体需求 |
|---------|---------------|
| **OpenClaw** | Windows 上 Discord 运行时检查缓慢、gateway 重启退出码异常 |
| **Hermes Agent** | Windows 上 Kanban 僵尸进程、macOS iTerm2 Shift+Enter 换行失效 |
| **QwenPaw** | Windows 混用 UTF-8/CP936 编码、AppContainer ACE 意外影响其他应用 |
| **ZeroClaw** | Windows Qdrant 测试失败、shell 白名单通过等价命令形式绕过 |

**跨领域需求：** 跨平台一致性，尤其 Windows——编码、沙箱、进程管理问题集中爆发。

---

## 5. 差异化分析

| 项目 | 核心定位 | 目标用户 | 架构理念 |
|---------|--------------|-------------|------------------------|
| **OpenClaw** | 横向平台对等、ACP 多 Agent 协议、知识协作功能 | 大众消费者 + 开发者；移动优先 | 四 UI 目标的 full-stack 单仓 |
| **Hermes Agent** | Kanban 任务编排、Feishu/企业集成、MCP 一致性 | 团队、企业（飞书/Lark 用户） | 以插件为核心，围绕 Kanban 抽象 |
| **QwenPaw** | Provider 抽象、AgentScope Platform 部署、语音对话 | 开发者 + 托管平台运营商 | Provider 驱动，以平台为部署目标 |
| **ZeroClaw** | 安全加固、审批策略、自托管部署 | 安全敏感的自托管用户、企业 | 安全优先，配正式策略执行 |
| **IronClaw** | 未知（已休眠） | — | — |

**战略定位：**

- **OpenClaw** 以广度和消费者可及性竞争
- **Hermes Agent** 和 **ZeroClaw** 以互补角度切入企业/组织工作流（协作 vs. 安全）
- **QwenPaw** 占据开发者平台细分市场，以 provider 灵活性为卖点
- 四个活跃项目共同覆盖了从消费级到企业自托管的完整谱系，表明生态系统健康而非正面直接竞争

---

## 6. 社区势能与成熟度

### 活跃度分层

| 层级 | 项目 | 特征 |
|------|---------|----------------|
| **1 — 快速迭代** | **OpenClaw** | 每日500个 issue/PR；同时3个 release；大规模贡献者团队；追逐功能广度和平台对等 |
| **2 — 活跃开发** | **Hermes Agent**, **ZeroClaw** | 每日50个 issue/PR；大量 PR 队列；推进重大功能（Kanban V1、Goal Mode V1）；ZeroClaw 存在安全债务 |
| **3 — 中等活跃** | **QwenPaw** | 每日12–19项；质量导向的 PR 工作；Windows 兼容性和 provider 扩展 |
| **4 — 沉寂** | **IronClaw** | 零活动；疑似归档或无人维护 |

### 稳定化信号

- **Hermes Agent** 正在接近功能稳定：Feishu 插件成熟（多个 PR 已合并）、Kanban 可靠性工作进入收尾阶段、MCP 一致性已加入 CI
- **ZeroClaw** 处于架构中期：Goal Mode V1 共17个切片，约3个月后12个完成，仍为 draft 状态；安全功能表明处于生产前加固期
- **OpenClaw** 尚无稳定化信号；高速度表明持续快速演进

### 风险指标

- **ZeroClaw**：RUSTSEC advisory（2026-0691至0704）未处理——企业用户生产部署应推迟
- **IronClaw**：完全无活动是依赖安全漏洞和社区放弃的警示信号
- **QwenPaw**：平台部署故障（Issue #9596）影响 AgentScope Platform 用户，表明部署流水线风险

---

## 7. 趋势信号

以下模式从跨项目社区反馈中浮现，代表 AI Agent 开发者的可操作情报：

### A. 隐私保护搜索需求明确

**信号：** ZeroClaw 上 SearXNG 请求有8条评论；DuckDuckGo 验证码处理失败跨越多个项目  
**含义：** 自主 Agent 部署需要自托管搜索替代方案。运营商不愿意依赖引入速率限制或验证码阻断的第三方搜索 API。  
**机会：** 将 SearXNG、Searxng 或私有搜索后端作为一等 provider 集成。

### B. 企业多 Agent 工作流已是生产关键

**信号：** Kanban 可靠性（Hermes）、ACP 委托账目（OpenClaw）、cron 递归保护（ZeroClaw）、子 agent 编排性能（QwenPaw）  
**含义：** 多 Agent 任务编排已从实验阶段进入运维阶段。用户正在运行30个 worker 的 Kanban 面板，向专家委托子任务。基础设施必须支持有界执行、失败隔离和成本归因。  
**机会：** 标准化多 Agent 协议，内置遥测、超时管理和委托透明度。

### C. 上下文管理是首要稳定性瓶颈

**信号：** 四个活跃项目共7个以上独立的上下文/压缩/session 问题  
**含义：** 上下文窗口管理——而非模型能力——是生产部署的限制因素。静默失败（ZeroClaw 的技能丢弃、Hermes 的 memory CWD 缺失）侵蚀信任。  
**机会：** 标准化上下文预算 API，提供可观测阈值、平缓降级和用户可配置策略。

### D. Windows 是服务不足的平台

**信号：** 编码 bug（QwenPaw）、沙箱 ACE 继承意外影响无关应用（QwenPaw）、僵尸进程（Hermes）、Qdrant 测试失败（ZeroClaw）、iTerm2 问题（Hermes）、gateway 重启退出码（OpenClaw）  
**含义：** Windows 代表了大量服务不足的用户群。跨平台抽象在 OS/沙箱/进程层面存在漏洞。  
**机会：** 投资 Windows 优先 CI、专门的 Windows 沙箱测试和平台一致性文档。

### E. 配置系统需要审计和简化

**信号：** ZeroClaw 存在失效配置项；OpenClaw 存在"需要决策"问题指向配置僵化；用户对无效设置感到困惑  
**含义：** 配置系统积累了死代码，侵蚀操作员信任。  
**机会：** 执行配置审计，将废弃配置项标记为错误，并为破坏性变更提供迁移指南。

### F. Provider 生态扩展是竞争护城河

**信号：** QwenPaw 新增 AI API 和 Voight provider；Hermes 新增 MCP 一致性；OpenClaw 新增 provider 发现功能  
**含义：** 模型 provider 抽象是关键差异化因素。拥有更广泛 provider 支持的项目更能吸引拥有多样化 API 访问需求的用户。  
**机会：** 投资 provider 发现 API、标准化 provider 元数据 schema 和自动降级链。

---

## 技术决策者建议

| 受众 | 建议 |
|----------|----------------|
| **企业采用者** | 生产部署前等待 ZeroClaw 解决 RUSTSEC advisory；飞书集成工作流考虑 Hermes Agent |
| **消费者产品团队** | OpenClaw 的平台一致性和发布节奏使其成为多端部署的最强候选 |
| **自托管运营商** | ZeroClaw 提供最安全加固的架构，但需持续关注 advisory 处理进度 |
| **AI Agent 开发者** | 跨项目在上下文管理、多 Agent 编排、Windows 稳定性上的收敛表明这些在一个项目中已解决的问题尚未被其他项目解决——建议以 OpenClaw 的 ACP 协议和 Hermes Agent 的 Kanban 模式为基准 |
| **插件/扩展作者** | Hermes Agent 的飞书生态和 QwenPaw 的 provider 模型代表最活跃的扩展面 |

---

*本报告基于2027-01-01五个项目的社区摘要数据编制。活动指标反映 GitHub API 数据的24小时滚动窗口。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:
1. Translate all the English text to Simplified Chinese
2. Keep all URLs, code references, issue/PR numbers, usernames, etc. as-is
3. Preserve all formatting (headings, tables, lists, etc.)
4. Use natural technical Chinese register

Let me go through this section by section and translate it.
</think>


# Hermes Agent 项目动态

**日期：** 2027年1月1日
**仓库：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. 今日概览

新年第一天，Hermes Agent 项目保持高强度的开发节奏，过去24小时内有50个 issue 和50个 PR 获得更新。项目刚刚发布了 v1.1.2-canary（2026年12月31日），标志着 1.1.x 发布线持续推进。当前的开发重点包括提升 Kanban worker 稳定性、内存管理优化以及跨平台桌面客户端修复。社区对 gateway 配置灵活性、MCP 服务器集成和飞书平台增强功能表现出浓厚兴趣。总体项目状态健康，bug 分类和功能开发在 agent、CLI 和 desktop 组件上均保持活跃。

---

## 2. 发布动态

### v1.1.2+canary.20261231T064742Z

**发布日期：** 2026年12月31日
**类型：** Canary 版本

最新 canary 构建包含 macOS Apple Silicon（DMG）格式的 Hermes Desktop 安装包。发布说明中未提供详细变更日志，但发布时序表明正在向 1.1.2 稳定版推进。

**下载链接：**

| 平台 | 架构 | 产物 |
|------|------|------|
| macOS | Apple Silicon（M系列） | [DMG](https://hermes-assets.nousresearch.com/) |

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 作者 | 摘要 | 领域 |
|----|------|------|------|
| [#107794](https://github.com/NousResearch/hermes-agent/pull/107794) | qaz8545355 | 飞书卡片正文优化 + elapsed/model 页脚（可选自动卡片） | 飞书插件 |
| [#172621](https://github.com/NousResearch/hermes-agent/pull/172621) | teknium1 | Nous 配额耗尽时的辅助调用现在遵循聊天的备份设置 | 计费/辅助 |
| [#97865](https://github.com/NousResearch/hermes-agent/pull/97865) | Xiaochengzi2048 | 飞书交互卡片回复模式，通过 PATCH API 实现流式推送 | 飞书插件 |
| [#141162](https://github.com/NousResearch/hermes-agent/pull/141162) | bigbearcool | 可选的原生对话卡片和交互式提示词 | 飞书插件 |
| [#141129](https://github.com/NousResearch/hermes-agent/issues/141129) | unimax-io | （已关闭）飞书卡片处理器现在可以访问表单提交数据 | 飞书插件 |
| [#35057](https://github.com/NousResearch/hermes-agent/issues/35057) | maxonliu | （已关闭）macOS iTerm2 Shift+Enter 在 prompt_toolkit CLI 中插入换行符 | CLI |
| [#82926](https://github.com/NousResearch/hermes-agent/issues/82926) | Audrey-cn | （已关闭）飞书引用 CardKit v2 卡片现已可访问 | 飞书插件 |
| [#122649](https://github.com/NousResearch/hermes-agent/issues/122649) | ThreeBigBoy | （已关闭）飞书审批卡片按钮点击响应 | 飞书插件 |

**重要进展：**
- **飞书平台成熟度提升：** 多个飞书/Lark 集成 PR 合并，包括交互卡片、表单处理和流式推送支持
- **计费可靠性：** 修复确保 Nous 计划耗尽时辅助调用遵循与主聊天相同的备用设置
- **CLI 可用性：** iTerm2 多行输入功能现已正常工作

---

## 4. 社区热点话题

### 活跃度最高的 Issue（按评论数排序）

| Issue | 作者 | 评论数 | 话题 |
|-------|------|--------|------|
| [#35121](https://github.com/NousResearch/hermes-agent/issues/35121) | EndeavorYen | 9 | 内存配额超限被标记为可重试；需要修复为不可重试 |
| [#179190](https://github.com/NousResearch/hermes-agent/issues/179190) | rdna3-forge | 7 | Kanban worker 长运行时在 finalize 阶段崩溃（压缩竞态） |
| [#35057](https://github.com/NousResearch/hermes-agent/issues/35057) | maxonliu | 5 | macOS iTerm2 Shift+Enter 提交而非换行（🔒 已修复） |
| [#144869](https://github.com/NousResearch/hermes-agent/issues/144869) | leobrizolladev | 5 | Gateway/Desktop 会话中内存提供程序缺少 `cwd` |
| [#162556](https://github.com/NousResearch/hermes-agent/issues/162556) | RecursiveRabbit | 4 | read_file 将 EACCES 报告为瞬态沙箱故障 |

### 活跃度最高的 PR（按社区互动量排序）

| PR | 作者 | 摘要 | 关注领域 |
|----|------|------|----------|
| [#181149](https://github.com/NousResearch/hermes-agent/pull/181149) | Fourfire-lee | 修复 auth scheme 字符串被分割后的 token 脱敏问题 | 🔒 安全 |
| [#181158](https://github.com/NousResearch/hermes-agent/pull/181158) | rdna3-forge | 将 Kanban worker 排除在预压缩机制之外 | 稳定性 |
| [#154765](https://github.com/NousResearch/hermes-agent/pull/154765) | teknium1 | 终端命令超时后可继续运行（可选配置） | CLI 灵活性 |
| [#131078](https://github.com/NousResearch/hermes-agent/pull/131078) | teknium1 | MCP 登录修复；仅支持 Basic 的客户端密钥现已可用 | MCP 集成 |
| [#161286](https://github.com/NousResearch/hermes-agent/pull/161286) | iamhenry | 在流式 STT 查找前加载插件 | TTS/语音 |

### 社区底层需求分析

**1. Kanban 可靠性：** 多个 issue（#179190、#181158）指出长时运行的 Kanban worker 任务在上下文压缩阈值附近崩溃。社区需要生产环境稳定的多 agent 任务执行能力。

**2. 内存管理：** #35121 和 #144869 表明内存系统存在配额处理和工作目录传递方面的缺陷，影响 agent 在不同界面间的一致性表现。

**3. MCP 集成成熟度：** PR #131078 引入 MCP 合规性套件支持，表明 MCP 服务器集成是高级用户的核心用例。

**4. 跨平台桌面一致性：** 影响 Windows 阿拉伯语界面（#178877）、macOS Desktop 审批（#178501）和模型选择器截断（#35115）的问题表明桌面客户端需要平台专项优化。

---

## 5. Bug 与稳定性

### 高优先级 Bug

| Issue | 严重性 | 状态 | 摘要 | 修复 PR |
|-------|--------|------|------|---------|
| [#179190](https://github.com/NousResearch/hermes-agent/issues/179190) | **P2** | 开放 | Kanban worker 长运行时在 finalize 阶段硬性失败（exit 1，崩溃循环） | [#181158](https://github.com/NousResearch/hermes-agent/pull/181158) 已提交 |
| [#162556](https://github.com/NousResearch/hermes-agent/issues/162556) | **P2** | 开放 | read_file 将 EACCES 报告为瞬态故障，并伪造 file_size: 0 | 暂无 |
| [#167260](https://github.com/NousResearch/hermes-agent/issues/167260) | **P2** | 开放 | ACP gateway 模式下，编辑器 MCP 服务器在 session/new 与首次提示之间重连 | 暂无 |
| [#178178](https://github.com/NousResearch/hermes-agent/issues/178178) | **P2** | 开放 | Desktop 无法启动（gateway v2026.8.19 或更早版本，报"Gateway starting (deadline)"） | 暂无 |
| [#61923](https://github.com/NousResearch/hermes-agent/issues/61923) | **P3** | 开放 | Windows：Kanban worker 任务完成后僵尸进程持续存在 | 暂无 |

### 安全问题

| Issue/PR | 类型 | 摘要 |
|----------|------|------|
| [#181149](https://github.com/NousResearch/hermes-agent/pull/181149) | 🔒 修复 | auth scheme 字符串被分割后的 token 未在日志中脱敏 |

### 稳定性隐患

- **上下文压缩竞态：** Issue #179190 描述了 Kanban worker 在超过上下文压缩阈值后于 finalize 时崩溃，导致 exit 1 和崩溃循环。PR #181158 旨在将 Kanban worker 排除在预压缩机制之外。

- **Gateway 配置僵化：** Issue #159567 报告修改沙箱设置需要完全重启 gateway，影响所有在线聊天。被标记为「需要决策」，估算工作量较大。

- **内存提供程序 CWD 缺失：** Issue #144869 显示内存提供程序在 Gateway/Desktop 会话中未收到工作目录，而 TUI 会话则正常工作——这是一个一致性回退。

---

## 6. 功能需求与路线图信号

### 高价值功能请求

| Issue | 作者 | 评论数 | 请求 | 路线图信号 |
|-------|------|--------|------|------------|
| [#34977](https://github.com/NousResearch/hermes-agent/issues/34977) | roylo | 3 | 按看板覆盖 `kanban.orchestrator_profile` | 多租户 Kanban |
| [#34782](https://github.com/NousResearch/hermes-agent/issues/34782) | alain-san | 2 | 全局自改进技能需要原生归属地 | 技能架构 |
| [#34823](https://github.com/NousResearch/hermes-agent/issues/34823) | dermiesner | 2 | 语义化/按消息粒度的技能检索（当前仅匹配首条消息） | 技能效率 |
| [#34745](https://github.com/NousResearch/hermes-agent/issues/34745) | johntika | 2 | 分页内存 + 关键词搜索（Memory Pages） | 记忆系统 |
| [#154765](https://github.com/NousResearch/hermes-agent/pull/154765) | teknium1 | — | 终端命令超时后可继续运行（可选配置 `background_on_timeout`） | CLI 韧性 |

### 预测下一版本优先级

基于 issue 聚集情况和 PR 活跃度：

1. **Kanban 稳定性修复** — 压缩竞态（#179190/#181158）已接近解决，可能目标 1.1.2 稳定版
2. **飞书平台优化** — 多个 PR 合并表明飞书投入持续
3. **MCP 合规性** — PR #131078 将官方 MCP 合规套件引入 CI，标志着 MCP 生态支持改进
4. **桌面多平台修复** — 模型选择器布局、审批流程和阿拉伯语界面问题表明桌面客户端是关注重点

---

## 7. 用户反馈摘要

### 痛点

| 类别 | Issue | 用户反馈 |
|------|-------|----------|
| **内存丢失** | #35121 | 配额超限时内存工具反复失败；同一轮次产生重复的完全相同的失败警告 |
| **Kanban 崩溃** | #179190 | 长时运行的 worker 任务在 finalize 时死亡，导致崩溃循环耗尽重试预算 |
| **配置僵化** | #159567 | 每次沙箱设置变更都需完全重启 gateway，所有在线聊天被中断 |
| **MCP 重连** | #167260 | 编辑器 MCP 服务器在会话创建和首次提示之间重连，破坏单次使用令牌 |
| **视觉缓存冲突** | #62574 | LMCache KV 缓存冲突导致幻觉——当不同图片的问题文本完全相同时 |

### 正面反馈信号

- **iTerm2 修复（🔒）：** Issue #35057 已关闭——社区感谢 Shift+Enter 换行修复（5条评论，3个 👍）
- **飞书改进：** 多个 PR 合并了卡片优化、表单处理和流式推送，表明平台投入受到认可
- **计费修复：** PR #172621 确保辅助调用遵循用户的备用设置，防止意外费用转移

### 浮现的用例

- **多看板 Kanban：** 用户希望在单实例中按项目配置不同看板的编排器配置
- **语义技能检索：** 当前完整技能索引注入每次调用消耗约 800 tokens；用户请求语义匹配
- **后台终端任务：** 用户希望长时间运行的命令（构建、测试）在超时时继续运行而非被杀死

---

## 8. 积压关注清单

### 长期未回应的重要 Issue

| Issue | 存在时间 | 评论数 | 优先级 | 问题 |
|-------|---------|--------|--------|------|
| [#62574](https://github.com/NousResearch/hermes-agent/issues/62574) | 约6个月 | 1 | P3 | LMCache KV 冲突导致视觉幻觉——需要调查 |
| [#61923](https://github.com/NousResearch/hermes-agent/issues/61923) | 约6个月 | 1 | P3 | Windows Kanban worker 僵尸进程——架构缺陷 |
| [#54780](https://github.com/NousResearch/hermes-agent/issues/54780) | 约6个月 | 1 | P3 | 计费客户端读取响应体无上限——潜在 DoS 向量 |
| [#34823](https://github.com/NousResearch/hermes-agent/issues/34823) | 约7个月 | 2 | P3 | 语义技能检索仅匹配首条消息——长会话效率低下 |
| [#34782](https://github.com/NousResearch/hermes-agent/issues/34782) | 约7个月 | 2 | P3 | 全局自改进技能没有原生归属地——架构缺口 |

### 待审查/合并的 PR

| PR | 等待时间 | 摘要 | 阻塞项 |
|----|----------|------|--------|
| [#131078](https://github.com/NousResearch/hermes-agent/pull/131078) | 约3个月 | MCP 登录修复 + 合规套件 CI | 已设置 ci-reviewed 标签 |
| [#154765](https://github.com/NousResearch/hermes-agent/pull/154765) | 约1.5个月 | 终端 background_on_timeout 可选配置 | 需要维护者决策 |
| [#165619](https://github.com/NousResearch/hermes-agent/pull/165619) | 约1个月 | claude-code 技能权限/hooks/MCP 修复 | 积极开发中 |

### 需要维护者关注的事项

1. **Issue #159567**（Gateway 配置僵化）— 被标记为 `needs-decision`、`effort-large`，影响所有修改沙箱设置的用户
2. **Issue #162241**（nous_cloud 环境文本错误）— 记录了错误的 `/opt/data` 持久化声明；影响托管用户
3. **Issue #165607**（上下文长度自动检测在 llama-swap 后端失败）— 导致回退到 256K 而非正确检测

---

**动态报告生成时间：** 2027年1月1日
**数据来源：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) GitHub API（过去24小时）

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation. No preamble, no explanation, no markdown fences.
- Preserve the Markdown structure exactly.
- Keep URLs, numbers, dates, code references, etc. verbatim.
- Use natural technical Chinese register.

Let me translate this carefully, maintaining the structure and making it read naturally in Chinese.
</think>


# QwenPaw 项目日报 — 2027-01-01

---

## 1. 今日概览

QwenPaw 在新的一年里保持了**极高的开发活跃度**：过去 24 小时内有 12 个 issue 和 19 个 pull request 获得更新，表明项目正处于积极的维护和功能开发阶段。今日未发布新版本，但大量 PR 正在推进中——其中包括针对 Windows 编码问题、网络挂载工作区性能优化以及新 provider 集成的修复。项目呈现出健康的社区参与度，首次贡献者既提交了 bug 修复也提交了功能增强。

---

## 2. 发布动态

过去 24 小时**无新版本**发布。

---

## 3. 项目进展

### 已合并/关闭的 PR
| PR | 标题 | 规模 | 状态 |
|----|------|------|------|
| #9436 | feat(skill-pool): 按名称或更新时间对技能排序 | L | CLOSED |

该 PR 为技能池工具栏增加了排序下拉框，支持按**名称**或**最后更新时间**对技能排序，并可切换升序/降序方向。

### 推进中的开放 PR
| PR | 标题 | 要点 |
|----|------|------|
| [#9595](https://github.com/agentscope-ai/QwenPaw/pull/9595) | fix(providers): 保持共享的 Anthropic 客户端直到在飞请求排空 | 修复并发/流式场景下 `AsyncAnthropic` 客户端生命周期 bug |
| [#9594](https://github.com/agentscope-ai/QwenPaw/pull/9594) | fix(shell): 解码混合编码输出并移除 ANSI 转义序列 | 解决 Windows 平台 UTF-8/CP936 编码损坏问题 |
| [#9593](https://github.com/agentscope-ai/QwenPaw/pull/9593) | fix(tools): 在紧凑批处理中省略附件后的中间文本 | 修复 `run_tool_batch(last_only=True)` 输出顺序问题 |
| [#9591](https://github.com/agentscope-ai/QwenPaw/pull/9591) | fix(sandbox): 阻止在敏感 Windows 系统目录上设置可继承的 AppContainer 授权 | 解决 #9579；修复 ACE 继承导致无关应用受影响的问题 |
| [#9588](https://github.com/agentscope-ai/QwenPaw/pull/9588) | feat(providers): 将 AI API (aiapi.network) 添加为内置 provider | 新增 provider，含三个模型目录并支持模型发现 |
| [#9589](https://github.com/agentscope-ai/QwenPaw/pull/9589) | feat(providers): 将 Voight 添加为内置 provider | OpenAI 兼容网关，支持 Qwen、GLM、Mistral、Muse 模型 |
| [#9583](https://github.com/agentscope-ai/QwenPaw/pull/9583) | perf(chats): 批量查询历史分叉能力 | 消除会话历史操作的 N+1 查询 |
| [#9585](https://github.com/agentscope-ai/QwenPaw/pull/9585) | feat(runtime): 通过会话消息路由订阅和委托工作 | 扩展 #9286 以支持多源事件订阅 |
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | feat(console): 添加全双工语音聊天与 Agent 转交功能 | 将语音通话集成到 Console 聊天界面 |

---

## 4. 社区热点话题

### 评论最多的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 类型 | 分析 |
|-------|------|--------|------|------|
| [#9596](https://github.com/agentscope-ai/QwenPaw/issues/9596) | Console 无法启动 — ChunkLoadError，资源返回 404 | 3 | Bug | 平台部署问题；用户无法访问已部署实例 |
| [#9586](https://github.com/agentscope-ai/QwenPaw/issues/9586) | execute_shell_command 对混合 UTF-8/CP936 输出解码错误 | 2 | Bug | Windows 专属编码故障，影响中文环境 |
| [#9587](https://github.com/agentscope-ai/QwenPaw/issues/9587) | 建议统一使用 85% 质量的 WebP 截图替代无损 PNG | 2 | Feature | 强有力的数据支撑：体积缩减 67.7%；符合存储/带宽优化趋势 |
| [#9579](https://github.com/agentscope-ai/QwenPaw/issues/9579) | 只读挂载的 ACE 导致无关的 Chromium/Electron 应用受损 | 2 | Bug | Windows 用户目录挂载的安全/sandbox 问题 |
| [#9580](https://github.com/agentscope-ai/QwenPaw/issues/9580) | Plan 模式 + 子 Agent 运行缓慢 | 2 | Question | 用户报告 30 个 worker 执行 122 分钟任务；严重的用户体验问题 |
| [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) | QwenPaw Runtime 通用远程工具执行能力 | 2 | Proposal | 企业级架构提案；在 #8959 基础上构建 |

### 社区核心诉求
- **Windows 平台可靠性**：三个 issue（#9586、#9579、#9596）均指向 Windows 平台问题，表明该操作系统用户基数较大
- **性能优化**：#9580（子 Agent 执行缓慢）和 #9582（会话切换耗时 5-13 秒）反映出大规模部署场景下的扩展性痛点
- **企业级功能**：#9143 和 #9130 表明企业用户正在寻求更高级的多租户/runtime 能力

---

## 5. Bug 与稳定性

### 活跃中的 Bug（按潜在影响排序）

| 优先级 | Issue | 标题 | 是否有对应修复 PR |
|--------|-------|------|-------------------|
| 🔴 高 | [#9596](https://github.com/agentscope-ai/QwenPaw/issues/9596) | AgentScope 平台上 Console 无法启动（ChunkLoadError, 404） | 无 |
| 🔴 高 | [#9579](https://github.com/agentscope-ai/QwenPaw/issues/9579) | 只读挂载 ACE 导致无关 Chromium/Electron 应用受损 | 有 — [#9591](https://github.com/agentscope-ai/QwenPaw/pull/9591) |
| 🟡 中 | [#9586](https://github.com/agentscope-ai/QwenPaw/issues/9586) | Windows 上 shell 命令编码损坏（CP936/UTF-8 混用） | 有 — [#9594](https://github.com/agentscope-ai/QwenPaw/pull/9594) |
| 🟡 中 | [#9592](https://github.com/agentscope-ai/QwenPaw/issues/9592) | run_tool_batch(last_only=True) 在附件后返回中间文本 | 有 — [#9593](https://github.com/agentscope-ai/QwenPaw/pull/9593) |
| 🟡 中 | [#9582](https://github.com/agentscope-ai/QwenPaw/issues/9582) | NFS 挂载工作区上会话切换耗时 5–13 秒 | 有 — [#9583](https://github.com/agentscope-ai/QwenPaw/pull/9583) |

### 回归/需关注的问题
- AppContainer ACE 问题（#9579）是之前 #5829、#5931、#7943、#8018 修复的**回归**，说明 Windows sandbox 隔离逻辑较为复杂
- 近期发布版本未发现新的回归问题

---

## 6. 功能请求与路线图信号

### 高参与度功能请求

| Issue | 标题 | 需求信号 | 纳入可能性 |
|-------|------|----------|-----------|
| [#9587](https://github.com/agentscope-ai/QwenPaw/issues/9587) | 统一使用 85% 质量 WebP 截图替代 PNG | 数据充分（体积缩减 67.7%），理由清晰 | 高 — 收益明确 |
| [#9590](https://github.com/agentscope-ai/QwenPaw/issues/9590) | 会话删除后继续删除文件 15 天 | 恢复 v2.3-previous 行为；支持可配置的保留期 | 中 — 行为变更 |
| [#9584](https://github.com/agentscope-ai/QwenPaw/issues/9584) | 按需加载工具 schema，为委托任务提供最小上下文 | 架构改进；支持专业化分工 | 高 — 与 #9578 方向一致 |
| [#9578](https://github.com/agentscope-ai/QwenPaw/issues/9578) | 通过按需加载扩展示例降低 run_tool_batch 提示词开销 | 性能和上下文窗口优化 | 高 — 与 #9584 互补 |
| [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) | 通用远程工具执行能力 | 企业实现已存在 | 中 — 需要评审 |

### 路线图启示
- **上下文效率**：多个 issue（#9584、#9578）表明团队正在优化 token/上下文使用，可能在为下一版本做准备
- **企业功能开源**：#9143 和 #9130 说明企业级功能正在向开源版本迁移
- **Provider 生态扩展**：今日新增两个 provider（AI API、Voight），表明生态系统持续增长

---

## 7. 用户反馈摘要

### 反馈的痛点

| 类别 | Issue | 用户描述 |
|------|-------|----------|
| **平台部署** | #9596 | "Console 启动不了，UI 里看不到版本信息" — 已部署实例显示"Running"但资源返回 404 |
| **性能** | #9580 | 30 个 worker 执行 122 分钟任务；"写入 32.1 分钟，审查 38.9 分钟，两次修订 X 分钟" — 子 Agent 编排开销大 |
| **性能** | #9582 | "小型/中型工作区会话切换约 5 秒，大型约 10-13 秒，历史记录完整加载约 28 秒"（托管 NFS 工作区） |
| **Windows 兼容性** | #9586 | "当捕获的输出流同时包含 UTF-8 和 CP936 行时会出现乱码" |
| **平台稳定性** | #9579 | 用户目录继承的 AppContainer SID 导致无关的 Chromium/Electron 应用受损 |

### 典型使用场景
- **企业多用户**：团队通过 Hub 共享 Runtimes（#9130）
- **定时自动化**：Cron 任务支持自定义 thinking_level（#8626）
- **语音交互**：全双工语音聊天与 Agent 转交（#9417）
- **委托工作**：专用 Agent 需要最小上下文（#9584）

### 满意度指标
- 首次贡献者（RichardoMrMu、deepa-wagent、Dxin02、OPCI-2208-IVL、AskySoulace、Seenfinity、RahifMansoor）积极提交 PR — 贡献者生态健康
- 企业功能向开源版迁移表明核心能力已历经生产环境验证

---

## 8. 待处理队列关注

### 需要维护者关注的问题

| Issue | 存续时间 | 标题 | 状态 |
|-------|----------|------|------|
| [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) | 约 24 天 | QwenPaw Runtime 通用远程工具执行能力 | 2 条评论，等待评审 |
| [#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130) | 约 24 天 | 将共享空间迁移至 Hub 团队 Runtime | 2 条评论，等待评审 |
| [#8020](https://github.com/agentscope-ai/QwenPaw/issues/8020) | 约 94 天 | feat(providers): 为模型回退候选添加冷却时间 | 开放 PR，评审中 |

### 停滞或需要评审的 PR

| PR | 存续时间 | 标题 | 规模 | 备注 |
|----|----------|------|------|------|
| [#8480](https://github.com/agentscope-ai/QwenPaw/pull/8480) | 约 65 天 | fix(channels): 在引用回复中路由控制命令 | M | 影响飞书、QQ、微信、企业微信、钉钉、OneBot、元宝 |
| [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626) | 约 54 天 | feat(crons): 支持按任务覆盖 thinking_level | M | 对定时流水线场景有用 |
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) | 约 94 天 | feat(providers): 为模型回退添加冷却机制 | XXXL | 规模较大；解决速率限制容错问题 |

### 建议
维护者应优先评审：
1. **#9596** — 平台部署阻断性问题（高用户影响）
2. **#9143/#9130** — 企业功能开源（战略价值）
3. **#8020** — 模型回退冷却机制（解决生产可靠性问题）

---

*日报基于 2027-01-01 QwenPaw 仓库活动数据生成。数据来源：GitHub issues 和 pull requests。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Use natural technical Chinese
4. Keep project names, repo slugs, usernames, version tags, etc. as-is
5. Keep URLs, numbers, dates verbatim

Let me translate section by section:

Title: "ZeroClaw Project Digest — 2027-01-01" → "ZeroClaw 项目摘要 — 2027-01-01"

Let me work through this carefully, maintaining the technical register of a Chinese developer newsletter.
</think>


# ZeroClaw 项目摘要 — 2027-01-01

## 1. 今日概览

ZeroClaw 在进入新的一年之际保持高节奏，**过去24小时内有50个 issue 和50个 PR 发生更新**，涵盖整个 monorepo。项目正在积极准备 **v0.9.2 release**（PR #13917），表明在迈向 v1.0.0 路线图（Issue #12712）的道路上持续推进。关键安全修复正在进行中，包括 shell 允许名单绕过和 OTP/门控机制的故障修复。社区深度参与 Goal Mode V1 的实现，目前已进入第17个切片的第12个切片，暗示一个重要的功能里程碑即将到来。今日尚未发布新版本，但 release PR 已打开并准备合并。

---

## 2. Releases

**今日无新版本发布。** Release PR 等待合并：

| PR | 版本 | 摘要 |
|----|---------|---------|
| [#13917](https://github.com/zeroclaw-labs/zeroclaw/pull/13917) | v0.9.2 | 版本号更新，v0.9.1 以来的变更日志 |

---

## 3. 项目进度

### 已合并/关闭（过去24小时）

近期关闭了五个 issue，表明相关工作已完成：

- **[#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891)** — 在运行时准入和路由过程中传递通道溯源（功能增强、安全）
- **[#8766](https://github.com/zeroclaw-labs/zeroclaw/issues/8766)** — 为首次运行设置添加用户行为 E2E 覆盖（P1，快速启动）
- **[#9511](https://github.com/zeroclaw-labs/zeroclaw/issues/9511)** — 将 diff 感知的 Semgrep 发现以 PR advisory 形式展示（CI、安全）
- **[#10659](https://github.com/zeroclaw-labs/zeroclaw/issues/10659)** — 修复预算超限的 Code turn 在会话恢复后丢失进度的问题（bug，P1）
- **[#13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761)** — 添加 MySQL 8 官方支持（功能，内存后端）

### 推进关键功能的活跃 PR

| PR | 主题 | 规模 | 关键变更 |
|----|-------|------|------------|
| [#13861](https://github.com/zeroclaw-labs/zeroclaw/pull/13861) | 会话审批与恢复栈 | XL | Matrix 审批适配器集成，类型化/反应式审批持久化 |
| [#13917](https://github.com/zeroclaw-labs/zeroclaw/pull/13917) | Release v0.9.2 | S | 版本号更新，变更日志 |
| [#13911](https://github.com/zeroclaw-labs/zeroclaw/pull/13911) | Shell 审批安全修复 | M | 停止从 shell 参数读取审批；在派发时验证调用 ID 和命令 |
| [#13910](https://github.com/zeroclaw-labs/zeroclaw/pull/13910) | ACP 终端事件 | XL | 区分终端事件与模型输出 |
| [#13922](https://github.com/zeroclaw-labs/zeroclaw/pull/13922) | Telegram typing 刷新修复 | S | 将 typing 刷新限定到各自的聊天 |
| [#13052](https://github.com/zeroclaw-labs/zeroclaw/pull/13052) | 本地语言代理别名 | XL | 支持 `审核助手` 等别名并做冲突检测 |
| [#13918](https://github.com/zeroclaw-labs/zeroclaw/pull/13918) | Windows Qdrant 测试修复 | S | 解决 Windows 上的 WSAEWOULDBLOCK 和栈溢出失败 |

**Goal Mode V1 切片（第7–12片，共17片）：** PR [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884)–[#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) 正在积极推进，覆盖会话绑定的 Goal 命令、前台 turn 边界、策略变更围栏、工具结果配对、状态本地化及生命周期文档。

---

## 4. 社区热点话题

### 讨论最多的 Issue

| # | 标题 | 评论数 | 链接 | 主题 |
|---|-------|---------|------|-------|
| #12712 | 迈向 v1.0.0 的路线图 | 9 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | 路线图透明度；用户希望了解发布时间线和优先级 |
| #5316 | SearXNG 配置 + 网络搜索失败恢复 | 8 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) | 注重隐私的搜索，DuckDuckGo 的 CAPTCHA 处理 |
| #10891 | 运行时通道溯源传递 | 7 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) | 安全架构：消息溯源契约 |
| #10781 | 惰性的 context/history 配置项 | 7 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | 配置死代码；用户被不生效的设置困惑 |
| #10673 | 在守护进程 RPC 路径上持久化失败的 ACP turn | 5 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) | ZeroCode 代码面板可靠性 |

**分析：** 社区的关注点集中在三个方面：（1）**配置清晰度** — 用户对不生效的配置选项感到沮丧，白费配置精力；（2）**隐私与搜索可靠性** — 对 SearXNG 作为 DuckDuckGo 替代方案有强烈需求；（3）**路线图透明度** — v1.0.0 追踪器（#12712）是讨论最多的条目，表明用户希望了解项目的发展方向。

---

## 5. Bug 与稳定性

Bug 按严重程度排序（S0 = 数据丢失/安全风险，S1 = 工作流阻塞，S2 = 降级行为）。

### 严重（S0–S1）— 需要立即处理

| 严重度 | # | 标题 | 风险 | 链接 |
|----------|---|-------|------|------|
| **S0** | #13848 | Shell 工具允许名单绕过 — 等价命令形式绕过检查 | 高 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) |
| **S0** | #13620 | 会话转录重写在并发写入时丢失行 | 高 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) |
| **S1** | #10673 | 在守护进程 RPC 路径上持久化失败的 ACP turn | 中 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) |
| **S1** | #10659 | 预算超限的 Code turn 在恢复后丢失可见进度 | 高 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10659) *（已关闭，需确认是否修复）* |

### 高优先级（P1）Bug

| # | 标题 | 风险 | 链接 |
|---|-------|------|------|
| #11908 | 系统提示词大小预算未强制执行（默认无限制） | 中 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/11908) |
| #13331 | OTP gated_actions、emergency-stop 不生效 | 高 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) |

### 值得关注的 Bug（S2–S3）

| # | 标题 | 链接 |
|---|-------|------|
| #13786 | 当 max_system_prompt_chars 超限时技能被静默丢弃 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) |
| #13549 | 通道 turn 在每条消息时重新预填充整个对话 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) |
| #13830 | 仪表盘 Sessions 标签页在通道 turn 后不刷新 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13830) |
| #13898 | 远程配置变更无法重载守护进程 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) |
| #13522 | cron_run 在 prompt-cron 执行期间缺少递归保护 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13522) |

**已存在修复 PR：**
- Shell 审批安全（[#13911](https://github.com/zeroclaw-labs/zeroclaw/pull/13911)）
- ACP 终端事件处理（[#13910](https://github.com/zeroclaw-labs/zeroclaw/pull/13910)）

---

## 6. 功能请求与路线图信号

### 高影响力功能请求

| # | 标题 | 优先级 | 链接 | 展望 |
|---|-------|----------|------|---------|---------|
| #5316 | SearXNG 注重隐私的搜索 + CAPTCHA 检测 | P2 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) | 可能近期纳入；8条评论，讨论活跃 |
| #11956 | Microsoft MXC 沙箱后端（原生 Windows） | P2 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/11956) | 扩展 Windows 支持体系 |
| #13577 | 预-turn 决策模型层用于路由 | — | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | 新型路由架构；可选加入设计 |
| #13585 | PostgreSQL 内存后端的向量/混合召回 | — | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) | 提升内存语义搜索能力 |
| #13452 | 仪表盘聊天代码块添加复制按钮 | S3 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13452) | 小幅 UX 提升，易于实现 |

### 活跃追踪器（实现批次）

| # | 标题 | 聚焦领域 |
|---|-------|------------|
| #12712 | 迈向 v1.0.0 的路线图 | 发布顺序和日期的主追踪器 |
| #10339 | Shell V1 审批策略实现 | 安全策略执行 |
| #10405 | 会话范围的提示词附件 | 提示词变更、审批、生命周期 |
| #10570 | ACP 会话的内存连续性 | 持久化聊天会话 |
| #12669 | Gemini provider 现代化 | 从已停用的 Gemini CLI/Code Assist OAuth 迁移 |

---

## 7. 用户反馈摘要

### 从 Issue 中识别出的痛点

1. **配置困惑：** 用户设置了 `history_pruning.keep_recent`、`collapse_tool_results`、`context_compression.*` 期盼降低 token 使用量，但没有任何效果（Issue [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781)、[#12396](https://github.com/zeroclaw-labs/zeroclaw/issues/12396)）。这侵蚀了对配置系统的信任。

2. **系统提示词预算默认值不安全：** 默认 `max_system_prompt_chars = 0`（无限制）在启用全部工具时会导致技能被静默丢弃（Issue [#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908)、[#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)）。用户经历代理行为降级却没有明确的错误提示。

3. **安全控制未按文档所述工作：** OTP `gated_actions`、`tool-freeze`、`domain-block` 和 `forbidden_commands` 静默失效（Issue [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331)）。依赖这些功能进行沙箱化的用户实际上未受保护。

4. **远程配置工作流损坏：** 通过 SSH/CLI 修改配置无法重载守护进程；错误信息指向不存在的 `zeroclaw reload` 命令（Issue [#13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898)）。

5. **搜索可靠性：** 当前的 DuckDuckGo 集成缺少 CAPTCHA 处理，导致自主代理在执行网络搜索任务时静默失败（Issue [#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)）。

### 正面信号

- **首次运行设置覆盖：** 首次运行的 E2E 测试（Issue [#8766](https://github.com/zeroclaw-labs/zeroclaw/issues/8766) 已关闭）表明新用户体验有所改善。
- **本地语言别名：** 支持 `审核助手` 类别名（PR [#13052](https://github.com/zeroclaw-labs/zeroclaw/pull/13052)）满足了国际用户的需求。
- **MySQL 8 官方支持：** 已关闭的功能请求（#13761）表明数据库兼容性进一步扩展。

---

## 8. 积压待办关注

### 需要维护者关注的长期待回复或停滞 Issue

| # | 标题 | 时长 | 链接 | 问题 |
|---|-------|-----|------|---------|
| #5316 | SearXNG + 网络搜索恢复 | 约9个月 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) | 社区高度关注（8条评论）；是否停滞？ |
| #10781 | 惰性的 context/history 配置项 | 约4个月 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | 用户困惑；需要决策：实现还是移除 |
| #11956 | Microsoft MXC 沙箱后端 | 约3个月 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/11956) | Windows 企业用例；无回应 |
| #13577 | 预-turn 决策模型层 | 约10天 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | 架构提案；需要 RFC 评审 |

### 需要解决的依赖/安全告警

| # | 标题 | 链接 |
|---|-------|------|
| #13586 | Advisory scan 失败 — 2026-12-22（RUSTSEC-2026-0691 至 0704） | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) |
| #13509 | Advisory scan 失败 — 2026-12-19（RUSTSEC-2026-0691 至 0693） | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) |

**建议行动：** 紧急处理 RUSTSEC advisory；多条高危 Rust 安全 advisory 悬而未决。

### 需要评审的大型 Draft PR

| # | 标题 | 规模 | 时长 | 链接 |
|---|-------|------|-----|------|
| #11889 | Goal Mode V1 — 第12片（文档：生命周期与所有权） | XL | 约3个月 | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) |
| #11888 | Goal Mode V1 — 第11片（测试：跨表面一致性） | XL | 约3个月 | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/11888) |
| #11887 | Goal Mode V1 — 第10片（本地化状态、任务总数） | XL | 约3个月 | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/11887) |

**洞察：** Goal Mode V1 系列已处于 draft 状态约3个月（第7–12片，共17片）。需要维护者评审和合并协调以交付这一重大功能。

---

*本摘要基于过去24小时内 zeroclaw-labs/zeroclaw 的 GitHub issue 和 PR 活动数据生成，时间戳：2027-01-01。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*