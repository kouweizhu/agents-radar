# OpenClaw 生态日报 2026-12-10

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-10 10:42 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation, no preamble or explanation
- Preserve Markdown structure exactly
- Keep technical terms, URLs, issue numbers, etc. as-is
- Use natural technical Chinese register

Let me translate section by section carefully.

# OpenClaw 项目速报 — 2026-12-10

---

## 1. 今日概览

OpenClaw 保持高度活跃，过去 24 小时内共有 500 条 Issues 和 500 条 PR 更新。项目发布了两个版本（v2026.12.7 稳定版和 v2026.12.9-beta.2），最新稳定版包含 209 次提交和 50 位贡献者，继续保持快速迭代节奏。社区参与度很高，但 Issue 列表反映出持续存在的稳定性问题——多个围绕 Gateway 启动阻塞、内存占用和 SQLite 数据库锁定的 P0 回归问题正在积极讨论中。从协作角度看项目状态健康，但高密度的崩溃循环和性能问题表明 Gateway 核心正承受持续压力。

## 2. 版本发布

### v2026.12.9-beta.2
**发布日期：** 2026-12-09

| 修复 | 描述 | Issue/PR |
|-----|------|----------|
| Git 重装 | 从分支重新安装时保留未推送的提交 | [#216574](https://github.com/openclaw/openclaw/issues/216574), [#216559](https://github.com/openclaw/openclaw/issues/216559) — 感谢 @RomneyDa 和 @daniel-lxs |
| 包更新 | 若系统服务无法启动新版 Gateway 则回滚到上一版本 | [#215144](https://github.com/openclaw/openclaw/issues/215144) — 感谢 @obviyus |
| 备份 | 改进了备份功能 | — |

### v2026.12.7
**发布日期：** 2026-12-07 | **统计：** 209 次提交 · 178 个 Pull Request · 50 位贡献者

该稳定版包含完整的更新日志，发布说明详见 [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/202)。

## 3. 项目进展

### 今日合并/关闭的 PR（2 条）

| PR | 作者 | 摘要 |
|----|------|------|
| [#217581](https://github.com/openclaw/openclaw/pull/217581) | steipete | **fix(ai):** 释放 OpenAI 延续比较中的副本 — 解决了在长生命周期 OpenAI Responses 对话中比较缓存对象通过回放历史仍然可达导致的内存保留问题 |
| [#217537](https://github.com/openclaw/openclaw/pull/217537) | obviyus | **fix(google):** 恢复 plan 认证和临时请求失败 — 区分移除的 Gemini 权限与禁用的客户端访问；防止当另一个登录无法提供帮助时给出通用登录指导 |

### 值得关注的开放 PR（按影响度筛选）

| PR | 作者 | 规模 | 关注领域 | 状态 |
|----|------|------|----------|------|
| [#217426](https://github.com/openclaw/openclaw/pull/217426) | joshavant | XL | **feat(gateway):** 添加可选的 bridge87 身份升级（为现有 OpenClaw ID 所有者提供后量子签名密钥）| 开放中，安全性敏感 |
| [#216242](https://github.com/openclaw/openclaw/pull/216242) | roboclaw-bot | XL | **fix:** 无需替换 API 访问即可连接 Claude 订阅 | 等待维护者审核，安全性敏感 |
| [#217519](https://github.com/openclaw/openclaw/pull/217519) | obviyus | L | **fix:** OAuth 登录即将过期前发出警告 | 等待作者响应，安全性敏感 |
| [#217351](https://github.com/openclaw/openclaw/pull/217351) | obviyus | M | **feat(ui):** 在编辑器中显示提示缓存倒计时 | 进行中 |
| [#215772](https://github.com/openclaw/openclaw/pull/215772) | roboclaw-bot | XL | **fix:** 将中断的对话听写恢复为草稿 | 等待维护者审核 |
| [#216303](https://github.com/openclaw/openclaw/pull/216303) | daniel-lxs | XL | **fix(ios):** 在旧版冲突后保持 Watch 消息发送 | 等待维护者审核 |
| [#216488](https://github.com/openclaw/openclaw/pull/216488) | roboclaw-bot | S | **fix:** 在 Doctor 刷新安装根目录后恢复 Windows Gateway | 等待维护者审核 |

## 4. 社区热点

按过去 24 小时评论活跃度排序：

| Issue | 评论数 | 主题 | 链接 |
|-------|--------|------|------|
| #160959 | 90 | **Gateway 在加载大型外部插件时阻塞数分钟**（2026.9.6 回归问题）— 启动时和模型运行时事件循环阻塞导致模型重新发布 | [Issue #160959](https://github.com/openclaw/openclaw/issues/160959) |
| #178359 | 38 | **doctor --fix --non-interactive 空闲 15+ 分钟** macOS 上无任何输出，永远无法到达数据库修复阶段 | [Issue #178359](https://github.com/openclaw/openclaw/issues/178359) |
| #192547 | 32 | **降低受限 ARM64 主机上的 Gateway 启动内存占用** — Gateway 在 1 GiB 以下可 Ready，但首次模型响应前即 OOM | [Issue #192547](https://github.com/openclaw/openclaw/issues/192547) |
| #168955 | 25 | **2026.10.1 中的启动回归** — `ready` 从约 410s 延长至约 1030s（Windows）；sidecars.control-ui-assets 阻塞 477s | [Issue #168955](https://github.com/openclaw/openclaw/issues/168955) |
| #187900 | 22 | **doctor 在 Linux 启动时无限挂起**（所有模式包括 --lint、PTY 和非交互式） | [Issue #187900](https://github.com/openclaw/openclaw/issues/187900) |
| #205456 | 21 | **MEMORY.md/USER.md 重新信任** — 2026.11.10 后内存溯源将文件标记为不可信，且无恢复路径 | [Issue #205456](https://github.com/openclaw/openclaw/issues/205456) |
| #209164 | 20 | **内存溯源静默移除 USER.md 和 MEMORY.md** — 隔离变更，而非文件 | [Issue #209164](https://github.com/openclaw/openclaw/issues/209164) |
| #152981 | 20 | **Gateway 启动在 sidecars.model-runtime 处挂起约 17 分钟** | [Issue #152981](https://github.com/openclaw/openclaw/issues/152981) |

**核心诉求：** 热点问题集中体现在 **Gateway 启动性能和可靠性**（跨 Windows、macOS、Linux、ARM64 平台）。受限硬件用户和拥有大量插件/依赖树的受影响最重。`doctor` 命令的挂起和缓慢操作揭示了修复/维护工具的系统性问题。内存溯源和信任管理是日益增长的关注点，与此相关的多个问题正在被讨论。

## 5. Bug 与稳定性

### P0 — 严重级别（崩溃循环、用户体验版本阻断器）

| Issue | 摘要 | 平台 | 链接 |
|-------|------|------|------|
| #160959 | Gateway 在加载大型外部插件时阻塞数分钟 | 全平台 | [Issue #160959](https://github.com/openclaw/openclaw/issues/160959) |
| #152981 | Gateway 启动在 sidecars.model-runtime 处挂起约 17 分钟，超时 | Windows | [Issue #152981](https://github.com/openclaw/openclaw/issues/152981) |
| #162211 | 启动时阻塞事件循环 40–200s；健康监控误读停滞为断连 → 重启循环 | macOS | [Issue #162211](https://github.com/openclaw/openclaw/issues/162211) |
| #141413 | macOS 应用在使用 SecretRef 的本地 Gateway 时缺少 token | macOS | [Issue #141413](https://github.com/openclaw/openclaw/issues/141413) |
| #148307 | 代理 DB 出现 `database is locked`，当会话回收超过 5s 繁忙超时时（464 MB DB，页面利用率 100%） | Windows | [Issue #148789](https://github.com/openclaw/openclaw/issues/148789) |
| #203134 | 运行结束数分钟后会话仍卡在"SQLite 会话条目在生命周期 upsert 前已变更" | 全平台 | [Issue #203134](https://github.com/openclaw/openclaw/issues/203134) |
| #140085 | `ask_user` 工具无法投递到 Telegram；会话无限期挂起 | Telegram | [Issue #140085](https://github.com/openclaw/openclaw/issues/140085) |
| #195030 | claude-cli 对话在进程内 Gateway 重启后卡死 | 全平台 | [Issue #195030](https://github.com/openclaw/openclaw/issues/195030) |
| #214279 | macOS 应用启动后无菜单栏图标/窗口；启动中止于待处理的 Gateway 更新试用 | macOS | [Issue #214279](https://github.com/openclaw/openclaw/issues/214279) |

### P1 — 高优先级

| Issue | 摘要 | 链接 |
|-------|------|------|
| #178359 | macOS 上 `doctor --fix --non-interactive` 空闲 15+ 分钟 | [Issue #178359](https://github.com/openclaw/openclaw/issues/178359) |
| #187900 | Linux 上 `doctor` 启动时无限挂起（所有模式） | [Issue #187900](https://github.com/openclaw/openclaw/issues/187900) |
| #181432 | 基础 RSS 内存过高（约 1.9 GB），2026.10.5 中 SQLite 事务超时 | [Issue #181432](https://github.com/openclaw/openclaw/issues/181432) |
| #182369 | Gateway RSS 离线状态下每小时增长约 0.1 GiB，直到重启 | Linux | [Issue #182369](https://github.com/openclaw/openclaw/issues/182369) |
| #148789 | 模型降级链在 harness 级会话失败时耗尽每个候选项 | 全平台 | [Issue #148789](https://github.com/openclaw/openclaw/issues/148789) |
| #183802 | 代理 SQLite 事务完成停滞 35–61s（短回调） | Linux | [Issue #183802](https://github.com/openclaw/openclaw/issues/183802) |
| #211784 | 2026.12.1 中冷启动转录选择每轮耗时 5–130s | 全平台 | [Issue #211784](https://github.com/openclaw/openclaw/issues/211784) |

**修复中的 PR：** [#216488](https://github.com/openclaw/openclaw/pull/216488)（Windows Gateway 恢复）、[#217581](https://github.com/openclaw/openclaw/pull/217581)（OpenAI 延续副本 — 已合并）、[#217537](https://github.com/openclaw/openclaw/pull/217537)（Google plan 认证恢复 — 已合并）

## 6. 功能请求与路线图信号

| Issue | 投票 | 主题 | 链接 |
|-------|------|------|------|
| #6615 | 8 👍 | **为 exec-approvals 添加黑名单支持** — 补充现有的"允许除 X 以外的所有操作"策略白名单 | [Issue #6615](https://github.com/openclaw/openclaw/issues/6615) |
| #76493 | 6 👍 | **允许在 `mcp.servers[].env` schema 中使用 SecretRef 对象** — 目前仅支持 `string|number|boolean`；使用 secret 间接引用的运营商遭遇硬拒绝 | [Issue #76493](https://github.com/openclaw/openclaw/issues/76493) |
| #217189 | — | **按角色或人员配置和预览模型目录** — 管理员需要 UI 来设置按角色的模型策略 | [Issue #217189](https://github.com/openclaw/openclaw/issues/217189) |
| #159858 | — | **让空闲的 worker 隔离区在小主机上释放内存** — 稳态下约 650 MB V8 堆保持驻留 | [Issue #159858](https://github.com/openclaw/openclaw/issues/159858) |
| #209747 | — | **MCP 服务器级污点控制** — 允许运营商设置服务器结果是否污染 turn，使自运行服务器不会隔离 MEMORY.md/USER.md | [Issue #209747](https://github.com/openclaw/openclaw/issues/209747) |
| #210901 | 1 👍 | **允许非所有者主体写入可信策划记忆** — 定时任务和代理服务设置目前无法写入可信的 MEMORY.md/USER.md | [Issue #210901](https://github.com/openclaw/openclaw/issues/210901) |
| #84865 | 1 👍 | **用户切换的模型降级链** — 手动切换模型会完全禁用降级，导致提供商中断时会话死锁 | [Issue #84865](https://github.com/openclaw/openclaw/issues/84865) |
| #137110 | — | **消息工具支持 Telegram sendDice** | [Issue #137110](https://github.com/openclaw/openclaw/issues/137110) |
| #143387 | 1 👍 | **Android 通知体验优化** — 会话感知提醒、来源标签、跨设

备抑制（状态：仅提案，暂不推进） | [Issue #143387](https://github.com/openclaw/openclaw/issues/143387) |

**路线图信号：** 安全和密钥管理（SecretRef、exec-approvals 黑名单、MCP 服务器污点控制）是反复出现的主题。受限主机的内存管理和多租户/基于角色的模型目录灵活性是用户驱动的优先项。

## 7. 用户反馈摘要

### 痛点

**Gateway 启动与稳定性（主要主题）**
- ARM64、Windows 和 macOS 用户均报告 Gateway 启动阻塞事件循环 40s 到 17 分钟不等，经常升级为重启循环或完全无法 Ready
- 受限主机（1 GiB 限制）的内存消耗不足——首次模型响应前即 OOM
- `doctor` 命令的 `--fix` 模式无限挂起或耗时 15+ 分钟无输出，无法完成修复

**数据库与会话状态**
- SQLite 数据库锁定和事务超时（最长 61s）导致会话卡死和消息丢失
- 大型数据库（464 MB，页面利用率 100%）在回收期间耗尽 5s 繁忙超时
- 冷启动转录选择操作每轮耗时 5–130 秒

**内存溯源与信任**
- 升级到 2026.11.10+ 后，MEMORY.md 和 USER.md 被标记为不可信，且无受支持的恢复路径
- 非所有者主体和定时任务无法写入可信的策划记忆
- 内存索引在代理调用 `memory_search` 前不会启动

**频道集成**
- `ask_user` 工具无法投递到 Telegram；会话无限期挂起
- iOS Watch 消息在副本冲突后发送失败

**macOS 专属问题**
- 原生应用启动后无任何 UI（无菜单栏、窗口或 Dock 图标）
- 控制 UI "新窗口"/"新标签"因弹出错误而失败
- Google AI Ultra 计划的 OAuth 登录被阻止（应用未验证）

### 满意/积极信号
- v2026.12.9-beta.2 的 Git 重装修复保留了未推送的提交，解决了开发者工作流痛点
- 提示缓存倒计时 UI（[#217351](https://github.com/openclaw/openclaw/pull/217351)）解决了用户关心的可见性问题
- 中断的对话听写恢复和 Google plan 认证的恢复改进受到好评

## 8. 积压关注

需要维护者关注的问题（陈旧、需要产品决策或长期讨论后无修复 PR）：

| Issue | 存续时间 | 优先级 | 主题 | 等待方 | 链接 |
|-------|----------|--------|------|--------|------|
| #138409 | 约 3 个月 | P0 | `gateway-active-work` 排水控制器会话阻塞 → 插件更新时死锁 | 产品决策 | [Issue #138409](https://github.com/openclaw/openclaw/issues/138409) |
| #143387 | 约 3 个月 | P2 | Android 通知体验优化（仅提案，团队暂不推进） | 产品决策 | [Issue #143387](https://github.com/openclaw/openclaw/issues/143387) |
| #144336 | 约 3 个月 | P1 | 延迟配置重载重启（SIGUSR1）关闭失败："无法重置全局单例生命周期状态" | 维护者审查 | [Issue #144336](https://github.com/openclaw/openclaw/issues/144336) |
| #152981 | 约 2.5 个月 | P0 | Gateway 启动在 sidecars.model-runtime 处挂起约 17 分钟（回归） | 维护者审查 | [Issue #152981](https://github.com/openclaw/openclaw/issues/152981) |
| #160959 | 约 2.5 个月 | P0 | Gateway 在加载大型外部插件时阻塞数分钟（2026.9.6 回归） | 维护者审查 | [Issue #160959](https://github.com/openclaw/openclaw/issues/160959) |
| #162211 | 约 2.5 个月 | P0 | 启动时阻塞事件循环 40–200s → 重启循环 | 维护者审查 | [Issue #162211](https://github.com/openclaw/openclaw/issues/162211) |
| #168955 | 约 2 个月 | P2 | 2026.10.1 启动回归：Windows 上从约 410s 延长至约 1030s | 维护者审查 | [Issue #168955](https://github.com/openclaw/openclaw/issues/168955) |
| #194164 | 约 1 个月 | P2 | Gateway 启动后内存索引未启动 | 维护者审查 | [Issue #194164](https://github.com/openclaw/openclaw/issues/194164) |
| #203134 | 约 3 周 | P0 | SQLite 错误后会话保持卡死；仅完整 Gateway 重启可清除 | 维护者审查 | [Issue #203134](https://github.com/openclaw/openclaw/issues/203134) |
| #210913 | 约 1 周 | P0 | Google AI Ultra OAuth 被阻止（应用未验证 / 测试模式） | 已有修复 PR | [Issue #210913](https://github.com/openclaw/openclaw/issues/210913) |
| #213965 | 约 4 天 | P2 | 工作板工具不遵守会话可见性 | 等待作者 | [PR #213965](https://github.com/openclaw/openclaw/pull/213965) |
| #214279 | 约 4 天 | P0 | macOS 应用：启动后无 UI | 维护者审查 | [Issue #214279](https://github.com/openclaw/openclaw/issues/214279) |

**总结：** 积压中包含 8+ 个 P0/P1 问题，涵盖 Gateway 启动可靠性、数据库稳定性和平台特定崩溃。其中多个问题已存续 2–3 个月仍无修复 PR，表明维护团队承受持续压力。大量问题标记为 `needs-maintainer-review` 或 `needs-product-decision`，表明在分诊和处理最严重 bug 方面存在资源约束。

---

*速报为 OpenClaw（github.com/openclaw/openclaw）生成 — 2026-12-10*</think>



---

## 横向生态对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to output only the translation, preserving all Markdown structure exactly as-is. Let me translate this carefully, maintaining technical accuracy and natural Chinese expression.

Let me go through section by section:

1. Title and header info
2. Section 1: Ecosystem Overview
3. Section 2: Activity Comparison (table)
4. Section 3: OpenClaw's Position
5. Section 4: Shared Technical Focus Areas
6. Section 5: Differentiation Analysis (table)
7. Section 6: Community Momentum & Maturity
8. Section 7: Trend Signals

I need to be careful with:
- Technical terms (Gateway, Runtime, SQLite, SSRF, etc.)
- Project names and identifiers
- Numbers and dates
- URLs and references
- Tables with alignment rows
- Emoji indicators (⚠️ ✅)
- Code blocks and inline code

Let me translate this now, making it read naturally in Chinese.
</think>


# 跨项目对比报告：个人 AI 助手与 Agent 开源生态

**报告日期：** 2026年12月10日
**分析项目：** OpenClaw、Hermes Agent、IronClaw、QwenPaw、ZeroClaw

---

## 1. 生态概览

2026年末的个人 AI 助手与 Agent 开源生态呈现明显的成熟度与活跃度分层。**OpenClaw** 和 **Hermes Agent** 是主导型项目，日活跃更新量达数百次，贡献者社区庞大，而 **QwenPaw** 和 **ZeroClaw** 则以可观的速度专注于多平台支持与 Rust 可靠性建设。**IronClaw** 显示出潜在维护停滞迹象，引发了对企业主导型开源项目可持续性的治理思考。纵观所有项目，通用主题清晰可见：Gateway/Runtime 稳定性、数据库可靠性（尤其是高负载下的 SQLite）、Windows 平台一致性，以及工具执行与密钥管理相关的安全加固。整个生态正在共同应对 Agent 中断恢复能力、记忆溯源与信任模型、以及多渠道/多 Provider 编排的复杂性等挑战。

---

## 2. 活跃度对比

| 指标 | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|------|----------|--------------|----------|---------|----------|
| **Issue 更新（24h）** | 500 | 50 | 2 | 32 | 35 |
| **PR 更新（24h）** | 500 | 50 | 1 | 42 | 50 |
| **新版本发布（24h）** | 2 | 2（1个 CI 失败） | 0 | 0 | 0 |
| **P0/P1 开放 Issue** | 9+ | 1 | 0 | 3 | 3 |
| **安全问题** | 1 | 1 | 0 | 1 | 2 |
| **社区热点话题** | 8 条 | 5 条 | 1 条 | 5 条 | 7 条 |
| **健康度评分** | ⚠️ 黄色 | ✅ 健康 | ⚠️ 红色警戒 | ✅ 健康 | ⚠️ 黄色 |
| **最近发布** | <24小时前 | <24小时前（canary） | 72天前 | 未明确 | 未明确 |
| **架构** | Go（核心） | Python/TypeScript | Go | Python/TypeScript | Rust |

---

## 3. OpenClaw 的定位

### 相比竞品的优势

| 维度 | OpenClaw 的优势 |
|------|-----------------|
| **规模** | 日活跃度是竞品的10倍（500条 issue/PR vs. 32–50条）；按体量计算社区最大 |
| **发布节奏** | 最成熟的发布流水线，带 beta → stable 晋升门控；今日已发布两个版本 |
| **缺陷分级** | 最结构化的 Issue 追踪体系，明确的 P0–P3 严重等级与回归追踪机制 |
| **企业特性** | SecretRef、MCP 服务污点控制、exec-approval 黑名单 —— 直接响应运维安全需求 |

### 技术路径差异

OpenClaw 的 **Go 语言核心**（对比 Hermes Agent 和 QwenPaw 的 Python/TypeScript，以及 ZeroClaw 的 Rust）赋予了其不同的技术定位：

- **Hermes Agent / QwenPaw** 采用 Python/TypeScript，以快速迭代和贴近 ML 从业者社区为目标
- **ZeroClaw** 使用 Rust 实现内存安全与性能优化，面向资源受限的部署场景
- **OpenClaw** 的 Go 实现提供了强大的跨平台工具链、基于 goroutine 的 Gateway 事件循环并发支持，以及单一二进制文件的便捷部署体验

OpenClaw 的 **单体核心 Gateway 设计** 与 ZeroClaw 向小型化 crates 架构重构（#12697）以及 Hermes Agent 插件化 `memagent` 方案形成了鲜明对比。

### 社区规模对比

OpenClaw 在绝对贡献者数量上领先（上次发布有50位贡献者参与，相比竞品团队规模更小）。然而 Hermes Agent 以更少的社区成员维持了极高的人均产出效率 —— 日均50条 PR/issue 更新来自一支更集中的团队。

---

## 4. 共同的技术聚焦领域

以下需求在多个项目中同时出现，表明了整个生态共同面临的技术挑战：

### Agent 可靠性与中断处理

| 项目 | Issue | 描述 |
|------|-------|------|
| OpenClaw | #8794 | 中断运行中的 Agent 会抹除上下文中的工具调用和推理过程 |
| Hermes Agent | #187900 | Agent 在计划宣布阶段卡住而不执行动作 |
| QwenPaw | #9126 | steer 续接会与工具调用共享 `cur_iter`，耗尽迭代配额 |
| **共性** | — | 所有项目都在 Agent 中断时的状态持久化上挣扎，尚无统一模式 |

### 高负载下的数据库可靠性

| 项目 | Issue | 描述 |
|------|-------|------|
| OpenClaw | #148307、#203134 | SQLite 报 "database is locked" 以及会话卡死在事务超时 |
| QwenPaw | #9184 | 暂存 worker 失败时备份仍会成功 |
| ZeroClaw | #10073 | StoragePolicy::Rolling 在持续事件量下出现回归 |
| Hermes Agent | — | 会话卡死与状态恢复问题 |
| **共性** | — | SQLite 的 busy timeout 与事务语义无法满足生产级 Agent 工作负载需求 |

### Windows 平台一致性

| 项目 | Issue | 领域 |
|------|-------|------|
| OpenClaw | #168955 | 启动回归：Windows 上约410秒 → 约1030秒 |
| QwenPaw | #9189、#9100 | 路径损坏（`\\?\` → `/?/`）导致文件投递失败 |
| QwenPaw | #9178 | 单元测试需要符号链接权限（WinError 1314） |
| Hermes Agent | — | Windows MSIX CLI 暴露问题、Bundled Git 访问被拒 |
| **共性** | — | Windows 路径处理、符号链接权限与启动性能仍是全生态的痛点 |

### 安全加固

| 项目 | 特性/Issue | 领域 |
|------|------------|------|
| OpenClaw | #6615、#76493 | exec-approval 黑名单、MCP 环境中的 SecretRef |
| Hermes Agent | #107646 | 可选的私有 URL 白名单（SSRF 防护） |
| ZeroClaw | #12126 | 工作区检查前的 Windows UNC 路径规范化 |
| QwenPaw | #9190 | 出站 shell 脚本审批加固 |
| **共性** | — | 工具执行安全、SSRF 防护与密钥管理是全生态的共同优先项 |

### 记忆与信任模型

| 项目 | Issue | 描述 |
|------|-------|------|
| OpenClaw | #205456、#209164 | 记忆溯源静默隔离 MEMORY.md 和 USER.md |
| Hermes Agent | DOC-CHAIN RFC（#143379） | 跨会话持久化记录与溯源 |
| ZeroClaw | #13172 | OpenClaw 记忆导入时使用了错误的 Agent 名称 |
| QwenPaw | #9154 | 可插拔会话存储 |
| **共性** | — | 长期记忆持久化、溯源追踪与多 Agent 信任边界仍是未解决的生态级挑战 |

---

## 5. 差异化分析

| 维度 | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|------|----------|--------------|----------|---------|----------|
| **主要语言** | Go | Python/TypeScript | Go | Python/TypeScript | Rust |
| **目标用户** | 企业运维、自托管用户 | 开发者、研究者 | 自托管用户（NEAR 生态） | 开发者、中文用户群体 | 自托管用户、Rust 爱好者 |
| **核心差异化** | 最成熟的 Gateway 架构；最大的生态规模 | 快速迭代；DOC-CHAIN 架构 RFC | NEAR 协议集成 | Windows 优先；Creator 平台 | 内存安全；性能 |
| **渠道支持** | Telegram、Desktop、iOS、Android | Desktop、Android（Firebase） | — | Desktop、多渠道 | Slack、Teams、WhatsApp、Telegram |
| **安全模型** | SecretRef、污点控制、黑名单 | 私有 URL 白名单、OIDC 双重解码修复 | — | Shell 脚本审批、技能扫描 | 工作区沙箱、路径规范化 |
| **记忆架构** | 基于溯源的隔离机制 | DOC-CHAIN（提议中） | — | 可插拔存储 | 本地 LLM 缓存（逐步废弃） |
| **发布模式** | Beta → Stable 晋升 | Canary → Stable | 偶发 | 持续集成 | 持续集成 |
| **治理模式** | 社区驱动 | Nous Research 主导 | ⚠️ 不确定（NEAR.com） | AgentScope AI 主导 | zeroclaw-labs |

**核心差异化要点：**

- **OpenClaw** 是唯一拥有结构化 P0–P3 严重等级与回归追踪的项目，适合企业级 SLA 管理
- **Hermes Agent** 是唯一推进正式 DOC-CHAIN 架构的项目 —— 一种本质上不同的记忆范式，旨在实现持久化、治理化的记录
- **ZeroClaw** 的 Rust 实现提供了最强的内存安全保障，且是唯一积极推进 Microsoft Teams 集成的项目
- **QwenPaw** 独特定位中文 Windows 用户群体，解决特定的 UX 问题（日期格式、内容截断）
- **IronClaw** 是唯一没有活跃渠道支持的项目，暗示其聚焦面较窄，专注于核心运行时

---

## 6. 社区动力与成熟度

### 活跃度分层

| 层级 | 项目 | 特征 |
|------|------|------|
| **第一层 — 快速迭代** | OpenClaw、Hermes Agent | 日更新500条，多版本/周发布，贡献者群体庞大，结构化发布流水线 |
| **第二层 — 活跃开发** | QwenPaw、ZeroClaw | 日更新30–50条，持续集成，功能开发导向，平台扩展中 |
| **第三层 — 不确定/停滞** | IronClaw | 日更新<5条，治理存疑，72天无发布，91天无提交 |

### 快速迭代中的项目

**OpenClaw** 和 **Hermes Agent** 展现出最快的迭代速度。OpenClaw 日均500条 issue 流转代表了最高的原始活跃度，而 Hermes Agent 以更小的团队规模实现日均50条更新，表明其人均贡献效率极高。

### 趋于稳定中的项目

**QwenPaw** 和 **ZeroClaw** 似乎正处于稳定化阶段 —— 两者都在推进企业级特性的同时积极处理积累的缺陷（尤其是 Windows 平台问题）。今日关闭缺陷与开放缺陷的高比例（QwenPaw 为 9/32，ZeroClaw 为 6/50）表明正在进行积极的技术债务清理。

### 值得关注的项目

**IronClaw** 是唯一一个显示维护停滞迹象的项目。Issue #8177 直接质疑 NEAR.com 的投入意愿，加上91天的提交空白期和72天内无任何发布，暗示资源可能已重新分配或项目已被放弃。这一模式对于评估企业主导型开源项目具有警示意义。

---

## 7. 趋势信号

以下从社区反馈中提取的信号，代表了对 AI Agent 开发者具有广泛影响的行业趋势：

### 趋势一：Gateway 可靠性是生产部署的头号阻碍

在所有五个项目中，Gateway/Runtime 启动、事件循环阻塞与会话状态管理占据了 P0/P1 issue 的主导地位。**对开发者的启示：** 生产部署需要对启动顺序、数据库 busy timeout 和事件循环响应性给予额外关注。当前生态缺乏优雅降级的标准模式。

### 趋势二：SQLite 在 Agent 工作负载下正在触及瓶颈

多个项目（OpenClaw、Hermes Agent、QwenPaw、ZeroClaw）均报告了 SQLite 事务超时、busy timeout 耗尽和高并发下会话卡死的问题。**对开发者的启示：** 在高并发 Agent 部署场景下，考虑可插拔存储后端（如 QwenPaw 在 #9154 中正在实现的那样）或迁移至更健壮的数据库。

### 趋势三：Windows 作为一等平台仍被低估投入

尽管 Windows 是占据主导地位的桌面操作系统，所有项目都报告了 Windows 专属问题：路径处理缺陷、符号链接权限要求、启动性能回归以及 UI 渲染不一致。**对开发者的启示：** Windows 部署需要额外的验证；不要假设跨平台兼容性是理所当然的。

### 趋势四：安全正在成为一等特性

各项目的 Feature Request 中，对以下安全能力的需求持续增长：

- SSRF 防护（私有 URL 白名单）
- 密钥管理（SecretRef、MCP 服务污点控制）
- 工具执行审批系统（黑名单、shell 脚本加固）
- 技能/附件沙箱化

**对开发者的启示：** 安全应当从设计之初就纳入考量，而非事后打补丁。ZeroClaw #8880 中 "CRITICAL 问题时警告模式继续执行" 的反模式代表了常见的失效路径。

### 趋势五：Agent 记忆与信任模型尚无定论

整个生态在 Agent 应如何维护长期记忆、处理溯源以及跨会话/跨工具管理信任方面尚未形成共识。OpenClaw 采用基于隔离的溯源机制，Hermes Agent 提议 DOC-CHAIN，QwenPaw 支持可插拔存储。**对开发者的启示：** 这一领域的架构决策将产生长期影响；请务必仔细评估各项目的记忆模型设计。

### 趋势六：企业特性正成为差异化要素

SecretRef 管理、基于角色的模型目录、exec-approval 黑名单和多租户部署等功能正在各项目中涌现。**对开发者的启示：** 如果面向企业用例，应优先选择具备成熟运维友好特性的项目，而非仅有用户端助理功能的产品。

### 趋势七：多渠道一致性仍未实现

每个项目在消息渠道（Telegram、Slack、WhatsApp、Teams）的处理上参差不齐。@提及、话题隔离和投递保证在不同渠道间差异显著。**对开发者的启示：** 多渠道部署需要对每个渠道逐一验证；不要假设功能一致性。

---

*本报告基于五个项目2026-12-10的社区摘要数据整理。指标数据反映24小时活动窗口。健康度评分基于活跃量、缺陷严重等级、发布节奏和治理信号的方向性评估。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me carefully translate it following the rules:
- Output ONLY the translation, no preamble or explanation
- Preserve the Markdown structure exactly
- Keep URLs, link targets, code spans, numbers, dates verbatim
- Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
- Use natural technical Chinese, like a Chinese developer newsletter

Let me translate section by section:
</think>


# Hermes Agent 项目日报

## 2026-12-10

---

## 1. 今日概览

Hermes Agent 今天呈现**高活动度**，过去 24 小时内共有 50 个 issue 和 50 个 PR 有更新，反映出围绕 v1.0.0 里程碑的密集开发。项目今天发布了两个 canary 构建版本，但后者（`canary.20261210T065530Z-v1.0.0`）在 CI 中遭遇失败，8 个 job 变红，系统自动创建了 issue 追踪。社区参与度依然高涨，尤其是围绕 DOC-CHAIN 架构 RFC 的讨论（142 条评论）。Windows 和 Desktop 平台的稳定性问题是 bug 队列的主旋律，同时团队在并行任务委托、内存管理和身份验证改进等功能上持续推进。

---

## 2. 版本发布

### Release: canary.20261210T022429Z-v1.0.0 ✅
**状态：** 成功发布  
**日期：** 2026 年 12 月 10 日  
**下载：** macOS Apple Silicon DMG，以及其他平台二进制文件

### Release: canary.20261210T065530Z-v1.0.0 ❌
**状态：** CI 失败 — 8 个红色 job  
**日期：** 2026 年 12 月 10 日  
**Issue：** [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) — 由 `track-canary-red` 工作流自动追踪

> **迁移注意事项：** 两个版本均为 v1.0.0 的 canary 构建。使用旧版 stable 的用户应等待下一个成功的 canary 或 stable 版本再升级。失败的 canary 会自动阻止其晋升为 stable。

---

## 3. 项目进展

### 近期合并/关闭的 PR

| PR | 类型 | 描述 | 状态 |
|----|------|-------------|--------|
| [#107646](https://github.com/NousResearch/hermes-agent/pull/107646) | 功能 | **Selective private-URL allowlist** — 通过 `security.allowed_private_ips` 实现（SSRF 防护） | 已合并 ✅ |
| [#167356](https://github.com/NousResearch/hermes-agent/pull/167356) | 功能 | **Independent group assignments** — 房间成员并行执行任务并汇报结果 | 已合并 ✅ |
| [#167058](https://github.com/NousResearch/hermes-agent/pull/167058) | Bug 修复 | **Profile root 路径解析** — 修复 HERMES_HOME 路径中 `..` 的正确解析 | 已合并 ✅ |

### 今日推进中的开放 PR

| PR | 优先级 | 领域 | 描述 |
|----|----------|------|-------------|
| [#167388](https://github.com/NousResearch/hermes-agent/pull/167388) | P3 | Gateway | Room host 分配，并行收集工作结果（替代 #167356） |
| [#167342](https://github.com/NousResearch/hermes-agent/pull/167342) | P2 | Agent/Terminal | 无头运行：停止重复调用循环，使用更轻量的 gateway 启动 |
| [#167386](https://github.com/NousResearch/hermes-agent/pull/167386) | P3 | 代码健康 | AST/规则处理**提速 3.3 倍至 9.1 倍**，批量 git I/O 优化 |
| [#167365](https://github.com/NousResearch/hermes-agent/pull/167365) | P2 | Anthropic | 设备切换时保留静态 cache 前缀 |
| [#166456](https://github.com/NousResearch/hermes-agent/pull/166456) | P2 | 计费 | 将 `budget_exceeded` (422) 归类为计费错误，触发凭证轮换 |
| [#166855](https://github.com/NousResearch/hermes-agent/pull/166855) | P3 | 插件 | **新增 `memagent` 插件** — 长周期项目的内存管理子 agent |
| [#167370](https://github.com/NousResearch/hermes-agent/pull/167370) | P2 | Agent | 仅在主请求成功时重置 rate-limit 退避（恢复时不重置） |
| [#167380](https://github.com/NousResearch/hermes-agent/pull/167380) | P2 | 插件 | 允许在命名插件更新时使用 `--yes` 参数（非交互式脚本） |
| [#167364](https://github.com/NousResearch/hermes-agent/pull/167364) | P2 | Sessions/ACP | 延迟 editor MCP 发现直到会话首次响应 |
| [#167377](https://github.com/NousResearch/hermes-agent/pull/167377) | P2 | Gateway | 允许本地会话执行 `/usage reset` |
| [#167375](https://github.com/NousResearch/hermes-agent/pull/167375) | P2 | TUI-Gateway | Desktop 聊天时保持 turn 隔离开启 |
| [#167376](https://github.com/NousResearch/hermes-agent/pull/167376) | P2 | Desktop | 窗口失焦时暂停定时轮询 |

---

## 4. 社区热点话题

### 讨论最活跃的 Issue

**1. [RFC: DOC-CHAIN SUBSTRATE'S NETWORK](https://github.com/NousResearch/hermes-agent/issues/143379) — 142 条评论**  
*作者：c0wb0yp0tat0 | 创建于：2026-10-23 | 更新于：2026-12-10*

这一重大架构提案旨在解决三个相互关联的问题：
- **持久化记录** — 跨会话压缩仍能保留来源信息
- **治理机制** — doc-chain 网络的治理方案
- **压缩策略** — 控制存储增长的机制

*深层需求：* 用户和开发者希望获得长期记忆持久化能力，无需手动维护 `PROJECT_MEMORY.md`。RFC 提出一种自动化、带溯源追踪的文档链，跨会话保持一致。

---

**2. [Canary release FAILED: canary.20261210T065530Z-v1.0.0](https://github.com/NousResearch/hermes-agent/issues/163973) — 46 条评论**  
*作者：github-actions[bot] | 创建于：2026-12-04*

对失败 CI 构建的自动追踪。社区正在监控修复进展。

*深层需求：* 透明的 CI/CD 状态和快速的 hotfix 部署机制。

---

**3. [Android Firebase tester limit reached](https://github.com/NousResearch/hermes-agent/issues/147269) — 21 条评论，4 👍**  
*作者：Nukewire | 创建于：2026-10-31*

公开的 Android beta 加入链接已满员；Firebase App Distribution 已达到 250 名测试者的上限。

*深层需求：* 扩大 beta 测试容量或转向分阶段发布。

---

**4. [hermes update takes 6+ minutes](https://github.com/NousResearch/hermes-agent/issues/102540) — 13 条评论，3 👍**  
*作者：eabase | 创建于：2026-09-03*

更新过程异常缓慢（通常约 1 分钟，现在需要 6+ 分钟）。插件耗时分析显示 `@rolldown/plugin-babel` 占据了 91% 的构建时间。

*深层需求：* 更快的更新周期，特别是对 power user 和 CI 环境。

---

**5. [Stall-guard English-only limitation](https://github.com/NousResearch/hermes-agent/issues/105163) — 12 条评论**  
*作者：aikenmilk21 | 创建于：2026-09-07*

`trailing_continue_intent()` 的正则表达式仅匹配英语短语（`"let me now"`, `"I'll now"` 等），导致非英语 agent 的防卡死功能失效。

*深层需求：* 核心 agent 安全机制需要国际化。

---

## 5. Bug 与稳定性

### 严重级别（P1）— 1 项

| Issue | 描述 | 链接 |
|-------|-------------|------|
| Desktop transcript 崩溃 | 消息以位置为 key，部分回复和隐藏的临时答案导致渲染器重复卸载崩溃 | [#167358](https://github.com/NousResearch/hermes-agent/issues/167358) |

### 高优先级（P2）— 12 项待处理

| Issue | 领域 | 描述 | 对应 PR？ |
|-------|------|-------------|---------|
| Windows MSIX CLI 暴露问题 | Windows | Store 更新后 `expose_cli` 失败；包内目录为只读无法 mkdir | — |
| Desktop 总是运行本地 Hermes | Desktop | 无法关闭；即使用户配置了远程 primary 也会启动本地 runtime | — |
| Windows Git 访问被拒 | Windows | 打包的 Git 在安装插件时无法启动 | — |
| Agent 任务中途卡死 | Agent | Agent 在宣布计划后就结束 turn 而非开始执行；ack guard 失效 | [#167188](https://github.com/NousResearch/hermes-agent/issues/167188) |
| Rate-limit 退避重置 bug | Agent/Gateway | 退避计数器每个 turn 都重置；指数退避无法累积 | [#167370](https://github.com/NousResearch/hermes-agent/pull/167370) ⏳ |
| ACP sessions 丢失 Codex 模型 | ACP/Sessions | 账户绑定的模型在 1 小时缓存 TTL 后消失 | [#167382](https://github.com/NousResearch/hermes-agent/issues/167382) |
| 更新前备份被跳过 | CLI | 归档实际已完成但备份仍标记为不完整 | [#156874](https://github.com/NousResearch/hermes-agent/issues/156874) |
| Hermes 更新异常缓慢 | CLI/Desktop | 更新耗时超过 6 分钟；无有效提示信息 | — |
| Session owner 提示过时 | Desktop | 过时的 hints 导致 remote-primary 桌面仍启动本地 runtime | [#145154](https://github.com/NousResearch/hermes-agent/issues/145154) |
| Transcript 重复/乱序 | Desktop | 流式传输中出现重复行；turn 稳定后恢复正常 | [#162028](https://github.com/NousResearch/hermes-agent/issues/162028) |
| Windows Desktop Market Git 重试 | Windows | 当外部 Python 无法启动打包的 Git 时重试失败 | [#167385](https://github.com/NousResearch/hermes-agent/issues/167385) |

### 值得关注的 P3 Bug

| Issue | 领域 | 描述 |
|-------|------|-------------|
| [#131660](https://github.com/NousResearch/hermes-agent/issues/131660) | Windows/插件 | 插件同步时 `os.replace` 在 config.yaml 上导致 `[WinError 5] Access is denied` |
| [#144128](https://github.com/NousResearch/hermes-agent/issues/144128) | Desktop/流式传输 | Assistant 回复渲染两次（存储中只有一份） |
| [#144255](https://github.com/NousResearch/hermes-agent/issues/144255) | macOS/Gateway | TCC 将工具树归属于系统脚本解释器的 osascript |
| [#164766](https://github.com/NousResearch/hermes-agent/issues/164766) | Docker | cgroup 探测忽略 `docker_network: false`，可能拉取镜像 |

---

## 6. 功能请求与路线图信号

### 高关注度的功能请求

| 请求 | 领域 | 投票 | 描述 | 链接 |
|---------|------|-------|-------------|------|
| 聊天书签 | Desktop | 1 👍 | 保存并快速回到重要消息，无需滚动 | [#106155](https://github.com/NousResearch/hermes-agent/issues/106155) |
| 可配置的后备稳定性 | Agent/Sessions | — | 保持备用 provider 不变，避免每个 turn 都重新探测主 provider | [#71520](https://github.com/NousResearch/hermes-agent/issues/71520) |
| 同步 providers 到已有 profile | CLI/Profiles | — | 新 provider 应从 default profile 传播；在 profile 创建时让用户选择 | [#167363](https://github.com/NousResearch/hermes-agent/issues/167363) |
| /status 显示推理投入程度 | Gateway | — | 显示当前推理投入等级（none/minimal/low/medium/high/xhigh） | [#167383](https://github.com/NousResearch/hermes-agent/issues/167383) |
| Model 后备通知只提示一次 | Agent | — | 每个冷却周期只公告一次备用模型，而非每个 turn 都重复 | [#160777](https://github.com/NousResearch/hermes-agent/issues/160777) |

### 开发中的功能

PR 队列显示以下功能正在积极开发：
- **并行委托**（`memagent` 插件、room host 分配）
- **内存管理**（长周期项目的专用子 agent）
- **安全加固**（private-URL allowlist、OIDC 双重解码修复）
- **Desktop UX 改进**（轮询暂停、turn 隔离、MCP 发现时机）

---

## 7. 用户反馈汇总

### 痛点

1. **更新体验恶化** — 用户反映更新时间从约 1 分钟膨胀到 6+ 分钟。CLI 在慢速插件操作期间不提供有意义的进度提示。（Issue [#102540](https://github.com/NousResearch/hermes-agent/issues/102540)）

2. **Windows 平台缺口** — 多个并发问题影响 Windows 用户：
   - 打包的 Git 在安装插件时无法启动
   - MSIX 包内为只读目录，Store 更新时 CLI 暴露功能失效
   - 插件同步时 config.yaml 上的 `os.replace` 竞态条件
   
3. **非英语 agent 功能受限** — 防卡死机制仅支持英语，创建了国际用户的显著功能缺口。（Issue [#105163](https://github.com/NousResearch/hermes-agent/issues/105163)）

4. **Android Beta 容量问题** — Firebase 测试者上限（250 人）阻止新 Android beta 参与者加入。（Issue [#147269](https://github.com/NousResearch/hermes-agent/issues/147269)）

### 正面信号

- 安全功能（private-URL allowlist）合并后获得社区好评
- 内存子 agent 插件（`memagent`）解决了长周期项目一致性的公认需求
- 代码健康工具提速（3.3 倍至 9.1 倍）表明对开发者体验的关注

---

## 8. 待办事项追踪

### 长期未解决的重要 Issue

| Issue | 时长 | 评论数 | 优先级 | 描述 |
|-------|-----|----------|----------|-------------|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | ~48 天 | 142 | Security/Agent | **DOC-CHAIN SUBSTRATE RFC** — 持久化记录的重大架构提案；需要维护者审阅并给出方向 |
| [#144255](https://github.com/NousResearch/hermes-agent/issues/144255) | ~46 天 | 1 | Security | **macOS TCC 绕过** — osascript 属性归属引发安全边界问题 |
| [#164766](https://github.com/NousResearch/hermes-agent/issues/164766) | 5 天 | 1 | Security | **Docker 网络隔离** — cgroup 探测可能绕过设置拉取镜像 |
| [#71520](https://github.com/NousResearch/hermes-agent/issues/71520) | ~138 天 | 2 | Feature | **后备稳定性** — 无法选择保持备用 provider 而不重新探测 |
| [#92819](https://github.com/NousResearch/hermes-agent/issues/92819) | ~109 天 | 3 | P3 | **systemd 时序误判** — .scope 向上遍历产生错误的 unit 检测 |

### 需要维护者关注的 Issue

| Issue | 时长 | 优先级 | 描述 |
|-------|-----|----------|-------------|
| [#102540](https://github.com/NousResearch/hermes-agent/issues/102540) | ~98 天 | P2 | 更新缓慢 — 用户提供的性能分析数据等待分析 |
| [#105163](https://github.com/NousResearch/hermes-agent/issues/105163) | ~94 天 | P2 | i18n 缺口 — 仅英语的 stall guard；贡献者修复可行性较高 |
| [#147269](https://github.com/NousResearch/hermes-agent/issues/147269) | ~40 天 | P3 | Firebase 上限 — beta 扩展需要业务/基础设施决策 |

---

*日报数据来源：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) GitHub 数据 | 2026-12-10*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese while preserving all formatting, tables, URLs, code, etc. I need to output ONLY the translation with no preamble or explanation.

Let me translate this carefully, maintaining the technical register and natural Chinese expression.

Key elements to translate:
1. Title: "IronClaw Project Digest"
2. All headings
3. Tables with their content
4. Lists
5. Blockquotes
6. Bold/italic text
7. URLs and references
8. Emoji
9. Technical terms

Let me work through this section by section.

Title and date:
"IronClaw 项目日报" (Project Digest sounds better as 日报 for daily, or 项目简报)
"日期：2026年12月10日"
"仓库：nearai/ironclaw"

Section 1 "Today's Overview":
- "IronClaw shows minimal activity" → "IronClaw 今日活动较少"
- "minimal activity" → "活动稀少/活跃度低"
- "No new releases" → "今日无新版本发布"
- "significant community concern" → "引发社区广泛关注"
- "potential maintenance stall" → "疑似维护停滞"
- "The project appears to be in a potential maintenance stall" → "项目疑似处于维护停滞状态"
- "Active development focus appears limited to" → "当前开发重点仅集中于"

Section 2 "Releases":
- "No new releases today" → "今日无新版本发布"
- "The last release remains" → "最新版本仍为"
- "which was 72 days ago" → "发布于72天前"

Section 3 "Project Progress":
- "Key Advancements" → "关键进展"
- "Closed" → "已关闭"
- "Open" → "待合并/开放"


- "Simplify installers" → "简化安装脚本"
- "enable MiniMax model discovery in settings" → "修复 MiniMax 模型发现功能"
- "The project accepted a proposal" → "项目接受了该提案"
- "improves installation reliability" → "提升了安装可靠性"

Section 4 "Community Hot Topics":
- "Did NEAR.com Kill the opensource maintenance of ironclaw?" → "NEAR.com 是否已停止维护 IronClaw 开源项目？"
- "Summary" → "概述"
- "Last commit on main" → "主分支最近一次提交"
- "days ago" → "天前"
- "Last release" → "最近一次发布"
- "This issue is a critical community alarm" → "该 issue 是社区发出的重要警示信号"
- "governance and sustainability concerns" → "治理与可持续发展问题"
- "Extended commit silence" → "提交活动长期停滞"
- "Unclear PR merge cadence" → "PR 合并频率不明确"
- "Community sentiment" → "社区情绪"

Section 5 "Bugs & Stability":
- "Bug Details" → "缺陷详情"
- "MiniMax Provider UI Bug" → "MiniMax 供应商 UI 缺陷"
- "usability regression" → "可用性回退"
- "Severity Assessment" → "严重程度评估"
- "cosmetic/configuration" → "界面/配置类"
- "No critical stability issues" → "无严重稳定性问题"

Section 6 "Feature Requests & Roadmap Signals":
- "Roadmap Signal" → "路线图信号"
- "installer reliability" → "安装脚本可靠性"
- "improving onboarding" → "改善新用户体验"
- "predicted next-version features" → "预测后续版本功能"

Section 7 "User Feedback Summary":
- "Pain Points Identified" → "已识别的痛点"
- "Maintenance Uncertainty" → "维护不确定性"
- "Satisfaction Signals" → "正面反馈信号"
- "Dissatisfaction Signals" → "负面反馈信号"
- "Governance opacity" → "治理不透明"
- "Extended silence" → "长期沉默"
- "contributor burnout" → "贡献者倦怠"
- "resource reallocation" → "资源重新分配"

Section 8 "Backlog Watch":
- "Maintainer Attention Required" → "需要维护者关注"
- "critical governance question" → "重大治理问题"
- "official response" → "官方回应"
- "community trust" → "社区信任"
- "Historical Backlog" → "历史积压"
- "periodic backlog sweep" → "定期清理积压工作"

Summary Table:
- "Most Active Topic" → "最活跃话题"
- "Critical Action Needed" → "需要采取的关键行动"
- "Project Health Score" → "项目健康评分"
- "Amber" → "黄色预警"
- "activity low, community concerned" → "活跃度低，社区担忧"

Need to handle table formatting carefully, particularly the column alignment markers like `|:----|` and `|:------|` which are critical for Markdown rendering in Chinese.
</think>


# IronClaw 项目日报

**日期：** 2026年12月10日  
**仓库：** [nearai/ironclaw](https://github.com/nearai/ironclaw)

---

## 1. 今日概览

IronClaw 在2026年12月10日的活动**较为稀少**，过去24小时内仅更新了2个 issue 和1个 pull request。项目近期未发布新版本，最近一次提交至 `main` 分支的时间为2026年9月10日——距今已有91天。一个值得关注的现象是：Issue #8177 直接质疑 NEAR.com 是否已停止对 IronClaw 开源项目的维护工作。项目目前疑似处于**维护停滞状态**，当前开发重点仅集中于一个关于 MiniMax 模型发现的微小 bug 修复（PR #8178）。

---

## 2. 版本发布

**今日无新版本发布。**

最新版本仍为 `ironclaw-v1.4.1`（2026年9月29日），距今已过去72天。今日无变更日志或迁移说明。

---

## 3. 项目进展

| 类型 | ID | 标题 | 状态 | 作者 |
|------|-----|-------|--------|--------|
| Issue | [#365](https://github.com/nearai/ironclaw/issues/365) | 简化安装脚本 | ✅ 已关闭 | insign |
| PR | [#8178](https://github.com/nearai/ironclaw/pull/8178) | fix(llm): 在设置中启用 MiniMax 模型发现功能 | 🔓 待合并 | octo-patch |

**关键进展：**

- **Issue #365 已关闭：** 项目接受了关于更新 README.md 和安装脚本的提案，采用基于 Cloudflare 的 `https://install.cat` 安装服务。此举提升了安装流程的可靠性。

- **PR #8178 已提交：** 修复了 MiniMax 供应商模型发现功能的一个 bug。之前的设置页面在注册表显示发现功能不可用时，会隐藏"获取模型"控件，但 MiniMax 提供了 OpenAI 兼容的模型列表，IronClaw 已能通过内置适配器处理该接口。

---

## 4. 社区热点

### 🔥 Issue #8177: "NEAR.com 是否已停止维护 IronClaw 开源项目？"
**链接：** [nearai/ironclaw#8177](https://github.com/nearai/ironclaw/issues/8177)  
**状态：** 开放 | **评论：** 0 | **反应：** 0

**作者提供的证据汇总：**
| 信号 | 数值 |
|--------|-------|
| `main` 分支最近一次提交 | 2026-09-10（91天前） |
| 最近一次发布 | `ironclaw-v1.4.1`，2026-09-29（72天前） |
| PR 合并时间窗口 | 2026-06-10 → 2026-09-10（历史窗口） |

**分析：** 该 issue 是社区发出的**重要警示信号**，涉及治理与可持续发展问题。作者列举了可观察到的迹象，表明维护者可能处于不活跃状态：
- 提交活动长期停滞（91天）
- 超过72天无版本发布
- PR 合并频率不明确

背后的核心诉求是**透明度**：社区成员希望确认：
1. 项目是否仍在积极维护
2. NEAR.com 是否已将资源从开源项目转移
3. 社区是否应期待未来更新，或是否应该 fork 维护

**社区情绪：** 焦虑；等待官方回应。

---

## 5. Bug 与稳定性

| 严重程度 | ID | 标题 | 是否有修复 |
|----------|-----|-------|----------------|
| 低 | [#8178](https://github.com/nearai/ironclaw/pull/8178) | 设置中 MiniMax 模型发现功能被禁用 | ✅ PR 待合并 |

**Bug 详情：**
- **MiniMax 供应商 UI Bug：** 设置界面对内置 MiniMax 供应商错误地隐藏了"获取模型"控件。这是一个**可用性回退**——用户无法通过界面发现可用的 MiniMax 模型，尽管后端适配器已存在。
- **修复方案：** PR #8178 通过修正注册表广播检查逻辑来启用模型发现功能。
- **严重程度评估：** **低**（界面/配置类问题，未报告崩溃）

**今日无严重稳定性问题或回退报告。**

---

## 6. 功能需求与路线图信号

| ID | 标题 | 涉及范围 | 社区态度 |
|----|-------|---------|-----------|
| [#365](https://github.com/nearai/ironclaw/issues/365) | 简化安装脚本 | 安装、文档 | ✅ 已接受 |

**路线图信号：** Issue #365 被接受并关闭，说明维护团队仍在审阅和处理社区贡献，即使整体开发节奏有所放缓。团队对**安装脚本可靠性**的关注表明，提升新用户入门体验是当前的优先事项。

**预测后续版本功能（若有）：**
- 采用 Cloudflare 托管的 `install.cat` 改进安装基础设施
- MiniMax 供应商体验优化（取决于 PR #8178 是否合并）

---

## 7. 用户反馈汇总

### 已识别的痛点

| 主题 | 来源 | 详情 |
|-------|--------|---------|
| **维护不确定性** | Issue #8177 | 用户观察到提交稀疏、发布间隔长；对项目可持续性产生质疑 |
| **安装脚本可靠性** | Issue #365 | 旧版安装脚本依赖不稳定的/CDN 依赖源 |
| **模型发现用户体验** | PR #8178 | MiniMax 用户无法通过设置界面发现模型 |

### 正面反馈信号
- 社区贡献（安装脚本更新）**被接纳并合并**，表明维护者对高质量贡献保持响应。

### 负面反馈信号
- **治理不透明：** 缺乏关于项目方向或维护状态的官方沟通。
- **长期沉默：** 91天无提交引发对贡献者倦怠或资源重新分配的担忧。

---

## 8. 积压工作关注

| ID | 标题 | 存在时长 | 优先级 | 状态 |
|----|-------|-----|----------|--------|
| [#8177](https://github.com/nearai/ironclaw/issues/8177) | NEAR.com 是否已停止维护 IronClaw 开源项目？ | 今日新增 | 🔴 紧急 | 开放，0条评论 |
| [#8178](https://github.com/nearai/ironclaw/pull/8178) | fix(llm): 启用设置中 MiniMax 模型发现功能 | 今日新增 | 🟡 中等 | 开放 |
| [#365](https://github.com/nearai/ironclaw/issues/365) | 简化安装脚本 | 约294天 | 🟢 低 | 已关闭 |

### 需要维护者关注的事项

1. **Issue #8177** — 一个涉及**重大治理问题**的疑问，需要**官方回应**。沉默可能导致贡献者失去动力，加速社区分裂。

2. **PR #8178** — 一个低风险的 bug 修复，等待审阅/合并。在低活跃期间主动合并小修复有助于维护社区信任。

3. **历史积压** — 91天的提交空白可能意味着存在未合并的社区 PR 或待审阅的 Issue。建议进行定期积压清理。

---

## 汇总表

| 指标 | 数值 |
|--------|-------|
| 过去24小时更新的 Issue | 2 |
| 过去24小时更新的 PR | 1 |
| 新版本发布数 | 0 |
| 最活跃话题 | 维护可持续性（#8177） |
| 需要采取的关键行动 | 官方回应治理疑问 |
| 项目健康评分 | ⚠️ 黄色预警（活跃度低，社区担忧） |

---

*本日报数据来源为 nearai/ironclaw GitHub 仓库。所有链接均指向 https://github.com/nearai/ironclaw。*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate all the content while preserving the Markdown structure exactly, keeping URLs and code references intact, and using natural technical Chinese.

Let me go through the document and translate it:

1. Title and header
2. Today's Overview section
3. Releases section
4. Project Progress section with tables
5. Community Hot Topics section
6. Bugs & Stability section with tables
7. Platform-Specific Issues
8. Feature Requests & Roadmap Signals with table
9. User Feedback Summary
10. Backlog Watch section with tables

I need to maintain:
- Heading hierarchy
- Tables (including alignment rows)
- Lists (bulleted and numbered)
- Bold text
- URLs and links
- Code spans (# numbers, etc.)
- Horizontal rules
- Emoji

Technical terms to translate appropriately:
- "merged/closed" → "已合并/已关闭"
- "under review" → "审核中"
- "Open" → "开放" or "待处理"
- "Security" → "安全"
- "Bug" → "缺陷"
- "Feature" → "功能"
- Various severity levels

Let me do this translation:
</think>


# QwenPaw 项目日报 — 2026-12-10

## 1. 今日概览

QwenPaw 今日保持了较高的开发活跃度，过去 24 小时内共更新了 32 个 Issue 和 42 个 PR。今日无新版本发布。项目在缺陷修复方面表现活跃，尤其集中在 Windows 平台兼容性（路径处理、符号链接权限）、Channel 配置热重载稳定性及备份操作等方面。值得注意的是，今日有 9 个 Issue 关闭，其中包括多个长期存在的问题，同时有 13 个 PR 达到合并/关闭状态。社区正积极参与远程工具执行、团队 Runtime 等企业级功能提案的讨论。

## 2. 版本发布

**今日无新版本发布。** 项目上一次发布为 QwenPaw Creator 2.1.0 筹备阶段（PR #9192），目前正在审核中，包含视频副本和网关媒体功能。

## 3. 项目进展

### 今日合并/关闭的 PR
- **[#9110]** [refactor(website): 从 Vite SPA 迁移到 Next.js 静态导出](https://github.com/agentscope-ai/QwenPaw/pull/9110) — 将基础设施从 Vite + react-router 迁移到 Next.js App Router，配合 `output: "export"` 以支持 GitHub Pages 部署。迁移已完成并关闭。

### 推进中的活跃 PR
| PR | 规模 | 描述 | 状态 |
|----|------|-------------|--------|
| [#9187](https://github.com/agentscope-ai/QwenPaw/pull/9187) | XL | fix(chat): 稳定化消息导航和引导时间戳 | 待处理 |
| [#9192](https://github.com/agentscope-ai/QwenPaw/pull/9192) | XXXL | feat(creator): 发布 2.1.0 包含视频副本和网关媒体 | 待处理 |
| [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) | XXXL | fix(channels): 限制 Channel 配置重载范围并放宽运行时 SHA 校验 | 待处理 |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | XXL | feat(chats): 支持可插拔的会话存储 | 审核中 |
| [#9185](https://github.com/agentscope-ai/QwenPaw/pull/9185) | M | feat(acp): 报告每轮 token 使用量 | 待处理 |
| [#9189](https://github.com/agentscope-ai/QwenPaw/pull/9189) | XS | fix(console): 为上传的附件返回标准 Windows 路径 | 待处理 |
| [#9190](https://github.com/agentscope-ai/QwenPaw/pull/9190) | M | fix(security): 修复出站 Shell 脚本审批 | 待处理 |
| [#9186](https://github.com/agentscope-ai/QwenPaw/pull/9186) | XS | fix(agents): 将 video_not_available 403 识别为视频回退 | 待处理 |
| [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) | S | fix(providers): 在 OpenAI 兼容模型发现中识别 max_input_tokens | 待处理 |
| [#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052) | L | fix(providers): 恢复跨 delta 块切分的流式工具调用 | 待处理 |

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

1. **[#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126)** — **[缺陷：已关闭]** 引导继续执行与工具调用共享 `cur_iter`，导致迭代预算提前耗尽。作者：li8380 | 5 条评论
   - *深层需求：* 正确计算引导消息继续执行与标准工具执行的迭代配额。

2. **[#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979)** — **[缺陷：已关闭]** chats.json 中无注册的会话；会话文件未被处理。作者：kevin-t_tang | 5 条评论
   - *深层需求：* 可靠的会话持久化和恢复机制。

3. **[#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)** — **[开放]** Agent 在执行前过度探索，消耗免费模型配额。作者：fangrenzsf-creator | 2 条评论
   - *深层需求：* 用户对 Agent 行为模式的控制；免费套餐用户的成本管理。

4. **[#8880](https://github.com/agentscope-ai/QwenPaw/issues/8880)** — **[安全：开放]** Skill-scan "warn" 模式在发现 CRITICAL 问题时仍继续执行；扫描超时未正确拦截。作者：tanbopiao | 2 条评论
   - *深层需求：* Skill 安装的安全性加固；关键漏洞的正确阻断。

5. **[#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191)** — **[功能：开放]** MCP 工具与权限控制面板的 UX 优化。作者：BorisPolonsky | 1 条评论
   - *深层需求：* 改善多工具权限管理界面，减少重复导航操作。

### 重点企业功能提案
- **[#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)** — QwenPaw Runtime 的远程工具执行能力
- **[#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)** — 将共享空间能力迁移至 Hub 团队 Runtime

## 5. 缺陷与稳定性

### 严重/高优先级缺陷

| # | 问题 | 严重度 | 平台 | 修复 PR | 状态 |
|---|-------|----------|----------|--------|--------|
| #9184 | 暂存 worker 写入工作区文件失败后备份仍显示成功 | **高** | 全平台 | — | 开放 |
| #9100 | send_file_to_user 在 Windows 上失败；路径损坏（`\\?\` → `/?/`） | **高** | Windows | — | 开放 |
| #9183 | 仅视频回退机制遗漏 403 `video_not_available` → 会话卡死 | **高** | 全平台 | [#9186](https://github.com/agentscope-ai/QwenPaw/pull/9186) | 修复 PR 已开 |
| #9137 | Channel 投递失败后会丢弃同一会话的后续请求 | **高** | 全平台 | — | 开放 |
| #9180 | 恢复的工具调用全部获得 id `text_call_0`；首个之后的调用被丢弃 | **高** | 全平台 | [#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052) | 修复 PR 已开 |
| #9099 | Channel 配置变更后的优雅重载失败；必须重启 | **中** | 全平台 | [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) | 修复 PR 已开 |

### 平台特定问题

**Windows：**
- [#9178](https://github.com/agentscope-ai/QwenPaw/issues/9178) — 单元测试需要符号链接权限（WinError 1314）
- [#9176](https://github.com/agentscope-ai/QwenPaw/issues/9176) — mypy 在关闭时父 PID 收窄失败
- [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967) — 中文日期格式、粘贴图片截断、宽表格裁剪

**今日已修复（已关闭）：**
- [#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126) — 迭代预算耗尽缺陷
- [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) — chats.json 注册问题
- [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) — Channel 配置热重载失败
- [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) — 备份中 1980 年前时间戳处理

## 6. 功能需求与路线图信号

### 用户请求的功能

| # | 标题 | 类别 | 信号 | 潜在路线图 |
|---|-------|----------|---------|-------------------|
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) | "直接执行"模式防止执行前探索 | Agent 行为 | 高用户影响；配额担忧 | 可能新增 Agent 模式模板 |
| [#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191) | MCP 工具面板 UX 优化 | UI/UX | 明确用户痛点 | 近期迭代 |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | 可插拔的会话存储 | 扩展性 | 审核中 | 很可能下个版本 |
| [#9185](https://github.com/agentscope-ai/QwenPaw/pull/9185) | 每轮 token 使用量报告 | 可观测性 | 核心功能 | 近期 |
| [#8628](https://github.com/agentscope-ai/QwenPaw/issues/8628) | 聊天响应中的模型回退元数据 | 可观测性 | 首次贡献者 | 近期 |
| [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) | 远程工具执行能力 | 企业版 | 衍生自 #8959 | 未来企业路线 |
| [#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130) | Hub 团队 Runtime | 企业版 | 衍生自 #8959 | 未来企业路线 |
| [#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) | 增强 Skill 扫描器抵御提示注入 | 安全 | 积极开发中 | 近期安全加固 |

### 进行中的安全功能
- **[#9190](https://github.com/agentscope-ai/QwenPaw/pull/9190)** — fix(security): 修复出站 Shell 脚本审批（M，今日新开）

## 7. 用户反馈摘要

### 痛点

**Agent 行为与成本管理：**
用户反映 Agent 在执行简单命令前进行大量预先探索（25+ 步），导致免费套餐 API 配额被消耗。有用户指出这造成了限流错误（429）和任务执行失败。用户正在请求明确的"直接执行"模式或配置选项以阻止不想要的探索行为。

**Windows 平台兼容性问题：**
Windows 用户面临多重问题：
- 路径处理缺陷导致文件投递失败
- 符号链接权限要求阻塞 CI/测试执行
- 国际化日期格式和内容截断导致的 UI 渲染问题
- 桌面安装超时后显示"UNKNOWN_AGENT"错误

**可靠性问题：**
- 备份操作在 worker 失败后可能静默成功
- Channel 投递失败会级联丢弃后续请求
- 会话恢复问题，chats.json 未正确注册

### 满意度信号

- 活跃的社区参与，每日 32+ 个 Issue/PR 更新
- 多位首次贡献者提交 PR（如 #9186、#8628）
- 企业用户积极参与架构增强提案（远程执行、团队 Runtime）
- 网站迁移到 Next.js 表明基础设施现代化

## 8. 待办关注

### 需要维护者关注的 Issue

| # | 时长 | 标题 | 优先级 | 备注 |
|---|-----|-------|----------|-------|
| [#8880](https://github.com/agentscope-ai/QwenPaw/issues/8880) | 16 天 | 安全：warn 模式在 CRITICAL 问题时仍继续执行 | **安全** | 尚无修复 PR |
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) | 2 天 | Agent 在预先探索阶段消耗免费配额 | 高 | 讨论活跃 |
| [#9137](https://github.com/agentscope-ai/QwenPaw/issues/9137) | 2 天 | Channel 投递失败后丢弃后续请求 | 高 | 尚无修复 PR |
| [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) | 1 天 | QQ Channel 附件静默失败 | 中 | 安全/日志问题 |
| [#9173](https://github.com/agentscope-ai/QwenPaw/issues/9173) | 1 天 | 工具调用/折叠步骤 UI 不一致 | 低 | UI 打磨 |

### 长期未解决的问题
- **[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)**（企业架构）— 衍生出子问题 [#9143](#9143)、[#9130](#9130)
- **[#6321](https://github.com/agentscope-ai/QwenPaw/issues/6321)** — 在 #9119 中被提及；用户建议重新启用以支持直接执行模式

### 待审核的 PR
| # | 规模 | 描述 | 等待时长 |
|---|------|-------------|---------------|
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | XXL | feat(chats): 支持可插拔的会话存储 | 2 天 |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | M | feat(providers): 添加模型回退元数据 | 32 天 |

---

*数据来源：agentscope-ai/QwenPaw GitHub 数据，2026-12-10*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me go through it carefully and translate it while following all the rules provided.

Let me translate this section by section.
</think>


# ZeroClaw 项目日报 — 2026-12-10

## 1. 今日概览

ZeroClaw 保持了较高的开发活跃度，过去 24 小时内共有 35 个 issue 和 50 个 PR 有更新。今日有 6 个 PR 被合并/关闭，主要涉及 lint 重构和 bug 修复。项目在多个子系统（channels、gateway、runtime、providers）均呈现健康活跃状态，但有几个安全相关的 bug（P1 级）以及新的 CI 漏洞扫描告警需要立即关注。今日无新版本发布。

---

## 2. 版本发布

**无** — 过去 24 小时内无新版本发布。

---

## 3. 项目进展

### 今日合并/关闭的 PR（6 个）

| PR | 描述 | 影响 |
|----|------|------|
| [#13232](https://github.com/zeroclaw-labs/zeroclaw/pull/13232) | refactor(lint): 在 zeroclaw-tools 中要求为 `#[expect]` 提供理由 | 代码质量 |
| [#13231](https://github.com/zeroclaw-labs/zeroclaw/pull/13231) | refactor(lint): 在 zeroclaw-config 中要求为 `#[expect]` 提供理由 | 代码质量 |
| [#13191](https://github.com/zeroclaw-labs/zeroclaw/pull/13191) | refactor(lint): 在 zeroclaw-gateway 中要求为 `#[expect]` 提供理由 | 代码质量 |
| [#12043](https://github.com/zeroclaw-labs/zeroclaw/pull/12043) | fix(tool:file): glob_search 在工作区外静默丢弃已授权的匹配结果 | Bug 修复 |
| [#13088](https://github.com/zeroclaw-labs/zeroclaw/pull/13088) | feat(Telegram): 仅按话题（topic）设置 trusted_groups | 功能新增 |
| [#12932](https://github.com/zeroclaw-labs/zeroclaw/pull/12932) | fix(config): 响应性测试在多线程 Tokio 运行时中对环境产生副作用 | 测试修复 |

### 值得关注的新进展 Open PR

- **[#11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322)** — `feat(gateway): 通过 RPC 将插件 webhooks 转发至核心` (XL, 高风险, 需要作者操作)
- **[#12612](https://github.com/zeroclaw-labs/zeroclaw/pull/12612)** — `feat(memory)!: 废弃本地 LLM 响应缓存` (XL, 破坏性变更)
- **[#11194](https://github.com/zeroclaw-labs/zeroclaw/pull/11194)** — `feat(channels): 新增 Microsoft Teams（Bot Framework）渠道` (XL, 高风险)
- **[#13183](https://github.com/zeroclaw-labs/zeroclaw/pull/13183)** — `fix(migration): 将 OpenClaw 记忆导入到配置的 agent`
- **[#13174](https://github.com/zeroclaw-labs/zeroclaw/pull/13174)** — `feat(gateway): 为 Dashboard 对话生成话题标题` (XL)
- **[#13236](https://github.com/zeroclaw-labs/zeroclaw/pull/13236)** — `fix(tools): 对所有 web_search 提供商的响应体做长度限制`

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 状态 |
|-------|------|--------|------|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | **【Bug】: agent 工作中途停止会抹除工具调用和思考过程** | 7 | Open, P1 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | **【追踪】: 将 zeroclaw-runtime 拆分为更小的 crates** | 6 | Open |
| [#10073](https://github.com/zeroclaw-labs/zeroclaw/issues/10073) | 废弃 StoragePolicy::Rolling；将行数上限合并至 Rotating | 6 | 进行中 |
| [#10976](https://github.com/zeroclaw-labs/zeroclaw/issues/10976) | WhatsApp mentions 双端均已损坏（入站/出站） | 6 | Open, P2 |
| [#11696](https://github.com/zeroclaw-labs/zeroclaw/issues/11696) | **perf(runtime): 每轮都从磁盘重建系统提示词** | 3 | 已关闭 |
| [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) | Slack Socket Mode：缺少客户端存活检测（观察到 28 小时离线） | 2 | Open |

### 深层需求分析

1. **Agent 可靠性与上下文完整性** — Issue #8794（7 条评论）揭示了一个关键的工作流问题：在 agent 执行中途停止会导致工具调用和推理过程从上下文中消失。用户需要确保工作进度不会丢失。

2. **Monorepo 重构** — Runtime crate 拆分追踪器（#12697）反映了社区对更好代码组织和更快编译速度的诉求——这是贡献者的痛点。

3. **多平台消息一致性** — WhatsApp mentions 在双向均失效（#10976），说明各渠道的行为存在不一致。

4. **性能回退意识** — `StoragePolicy::Rolling` 在持续大量事件下出现回退（#10073），表明生产环境部署面临扩展压力。

---

## 5. Bug 与稳定性

### 严重级别（P1 / S1）— 需要立即处理

| Issue | 标题 | 严重性 | 风险 | 链接 |
|-------|------|--------|------|------|
| #12126 | **安全漏洞**: 出站附件标记在 workspace 检查前对路径做了规范化（Windows UNC → 凭证泄露） | S1 | 高 | [Issue #12126](https://github.com/zeroclaw-labs/zeroclaw/issues/12126) |
| #8794 | agent 工作中途停止会将工具调用和思考过程从上下文中抹除 | S1 | 高 | [Issue #8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) |

### 高优先级（P2）

| Issue | 标题 | 严重性 | 链接 |
|-------|------|--------|------|
| #13133 | Slack Socket Mode：缺少存活检测（观察到 28 小时静默离线） | S3 | [Issue #13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) |
| #13172 | `zeroclaw migrate openclaw` 将记忆导入到了错误的 agent 名称下 | S2 | [Issue #13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) |
| #13152 | V2 配置 `[channels_config]` 在迁移时丢失渠道 | S2 | [Issue #13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) |
| #13175 | Dashboard 懒加载资源遗漏了 `gateway.path_prefix` | S2 | [Issue #13175](https://github.com/zeroclaw-labs/zeroclaw/issues/13175) |
| #13207 | Ollama：未设置 `timeout_secs` 时在 120s 处截断（600s 默认值未生效） | S3 | [Issue #13207](https://github.com/zeroclaw-labs/zeroclaw/issues/13207) |

### CI / 安全告警

- **[#13233](https://github.com/zeroclaw-labs/zeroclaw/issues/13233)** — CI 漏洞扫描失败: RUSTSEC-2026-0665, RUSTSEC-2026-0666, RUSTSEC-2026-0667, RUSTSEC-2026-0668, RUSTSEC-2026-0669（0 条评论, Open, 高风险）
- **[#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505)** — 追踪替换已停止维护的 chrono 和 chrono-tz 依赖（RUSTSEC-2026-0543, RUSTSEC-2026-0555）

### 已提交修复的 PR

- [#13183](https://github.com/zeroclaw-labs/zeroclaw/pull/13183) — 修复 #13172（OpenClaw 记忆导入问题）
- [#13185](https://github.com/zeroclaw-labs/zeroclaw/pull/13185) — 修复 #10976（WhatsApp mentionedJid）

---

## 6. 功能需求与路线图信号

### 重大功能进展中

| Issue/PR | 标题 | 优先级 | 备注 |
|----------|-------|--------|------|
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) | **【追踪】Goal Mode 实施路线图** | P2 | 主要 agent 能力；跨 V1/V2/V3 追踪 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | **【追踪】将 zeroclaw-runtime 拆分为更小的 crates** | — | 架构优化；社区关注度高 |
| [#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) | **【追踪】实现接收端可选的会话消息机制（RFC #11027）** | P2 | Agent 间通信 |
| [#11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322) | 通过 RPC 将插件 webhooks 转发至核心 | 高 | 插件生态扩展 |
| [#11194](https://github.com/zeroclaw-labs/zeroclaw/pull/11194) | 新增 Microsoft Teams（Bot Framework）渠道 | 高 | 平台扩展 |
| [#12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899) | 支持通过链接启动新的 Web 对话（`/agent/<alias>/new`） | P3 | UX 改进 |
| [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) | 为 `image_gen` 提供 OpenAI 兼容的图片端点 | — | 自托管图片生成支持 |

### 下个版本信号预测

- **Goal Mode V1/V2** — 活跃开发中（#12995, #13092），暗示即将合入
- **Teams 渠道** — 大型 PR（#11194）正在 review 中；很可能出现在下一个小版本
- **内存响应缓存废弃** — 破坏性变更 PR（#12612）表明即将进行 API 清理
- **Lint 规范化** — 在各 crate 中滚动推行 `#[expect]` 必须附带理由，表明代码质量将成为重点

---

## 7. 用户反馈摘要

### 痛点

1. **Agent 中断行为** — 用户反馈在 agent 中途停止时会丢失完整的工作上下文（#8794）。这破坏了用户对工作流的信任。

2. **WhatsApp 集成脆弱性** — 双向 mentions 均不工作，削弱了群聊的可用性（#10976）。

3. **Slack 可靠性** — Socket 连接断开后 28 小时内无检测（#13133），表明生产环境缺少监控机制。

4. **配置迁移失败** — 迁移时渠道丢失（#13152）和 schema 路径打印问题（#13192）说明新用户引导存在摩擦。

5. **存储性能** — `StoragePolicy::Rolling` 在高负载下出现回退（#10073），说明重度用户面临扩展瓶颈。

### 正面信号

- **Telegram 话题隔离** — PR #13088 已发布，仅按话题设置 trusted groups，满足了安全敏感型企业用户的需求。
- **glob_search 修复** — 已授权文件匹配结果被静默丢弃的问题（#12043）已修复，提升了沙箱可靠性。
- **Teams 渠道开发中** — 社区对 Microsoft Teams 支持的需求正在被积极响应。

---

## 8. 待处理积压关注

### 长期未解决的重要事项

| Issue | 标题 | 积压时长 | 评论数 | 状态 |
|-------|------|----------|--------|------|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Agent 工作中途上下文丢失 | 约 5 个月（2026-07-07） | 7 | Open, P1, 已确认 |
| [#8828](https://github.com/zeroclaw-labs/zeroclaw/issues/8828) | 将 Canvas 嵌入为侧边栏 | 约 5 个月（2026-07-08） | 1 | 搁置区 |
| [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | Azure OpenAI 基于身份认证 | 约 6 个月（2026-06-07） | 3 | 已确认, P2 |
| [#9336](https://github.com/zeroclaw-labs/zeroclaw/issues/9336) | 在 Web Dashboard 中渲染 TodoWrite 计划事件 | 约 5 个月（2026-07-24） | 1 | 停车场 |
| [#7875](https://github.com/zeroclaw-labs/zeroclaw/issues/7875) | RunPod/ComfyUI 图片生成 Provider | 约 6 个月（2026-06-17） | 3 | 停车场 |
| [#12035](https://github.com/zeroclaw-labs/zeroclaw/issues/12035) | knowledge_bundles 被验证但从未被消费 | 约 1.5 个月 | 1 | Open |

### 需要维护者关注的 PR

| PR | 标题 | 规模 | 阻塞原因 | 链接 |
|----|-------|------|----------|------|
| #11322 | 通过 RPC 将插件 webhooks 转发至核心 | XL | 需要作者操作 | [PR #11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322) |
| #11320 | 通过核心 RPC 分发插件 webhooks | XL | 需要作者操作 | [PR #11320](https://github.com/zeroclaw-labs/zeroclaw/pull/11320) |
| #11319 | 在核心入口处引入插件 webhook 准入 | XL | 需要维护者 review | [PR #11319](https://github.com/zeroclaw-labs/zeroclaw/pull/11319) |
| #13185 | 为出站 @phone mentions 附加 mentionedJid | S | 需要作者操作 | [PR #13185](https://github.com/zeroclaw-labs/zeroclaw/pull/13185) |
| #13150 | 仅在设置 vision 时包装 provider | M | 堆叠在 #12612 上 | [PR #13150](https://github.com/zeroclaw-labs/zeroclaw/pull/13150) |

### 需要紧急 review 的安全事项

- **#13233** — CI 漏洞扫描失败，涉及 5 个新的 RUSTSEC 告警（RUSTSEC-2026-0665 至 0669）
- **#12126** — 在 workspace 检查前对 Windows UNC 路径进行规范化（凭证泄露风险）

---

*生成时间: 2026-12-10 | 数据窗口: 过去 24 小时 | 数据来源: zeroclaw-labs/zeroclaw*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*