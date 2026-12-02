# OpenClaw 生态日报 2026-12-03

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-02 17:47 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:
1. Translate all the text content while keeping technical terms, code, numbers, URLs, and identifiers in their original form
2. Preserve the Markdown structure exactly
3. Use natural technical Chinese suitable for a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me carefully translate this section by section.

Key points to remember:
- Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
- Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
- Issue/PR references like #12345 stay as-is
- Use natural technical Chinese

Let me translate this carefully:
</think>


# OpenClaw 项目速报 — 2026-12-03

## 1. 今日概览

OpenClaw 保持高活跃度，过去 24 小时内有 500 条 Issues 和 500 条 PRs 更新，开放/活跃项目与已关闭/合并项目数量大致持平。项目发布了 **v2026.12.1** 和 **v2026.12.1-beta.4**，带来了 Gateway 重启可靠性改进和队列增强功能。目前共有 180 位贡献者、3,466 次提交，项目维护活力良好。社区关注的焦点集中在会话状态管理、内存溯源可靠性以及跨平台稳定性上——尤其是 macOS 上的 Gateway 行为和 Discord provider 的初始化问题。社区正在积极处理安全敏感变更和兼容性问题的审查，同时推进常规功能开发。

---

## 2. 版本发布

### v2026.12.1（稳定版）
- **提交数：** 全项目共 3,466 次提交
- **已合并 PRs：** 3,184 个
- **贡献者：** 180 位
- 发布说明和变更日志详见 [docs.openclaw.ai/release](https://docs.openclaw.ai/release)

### v2026.12.1-beta.4（测试版）
**亮点：**
- **Gateway 重启与重连：** 优雅重启期间已接受的消息会保留在队列中
- **重试提示：** 当早期工作可能已经运行时发出警告
- **定时账户重连后继续执行对话轮次**
- 修复内容：[#204848](https://github.com/openclaw/openclaw/issues/204848)、[#208406](https://github.com/openclaw/openclaw/issues/208406)、[#208736](https://github.com/openclaw/openclaw/issues/208736)
- 贡献者：@obviyus

---

## 3. 项目进展

### 近期合并/关闭的 PRs

| PR | 作者 | 描述 | 影响 |
|----|--------|-------------|---------|
| [#210917](https://github.com/openclaw/openclaw/pull/210917) | @obviyus | **fix(lint):** 清除 main 分支上三个 Gateway lint 错误 | 解锁 CI |
| [#210684](https://github.com/openclaw/openclaw/pull/210684) | @roboclaw-bot | **fix:** 在刷新测试中等待聊天测量结束 | UI 可靠性 |
| [#210410](https://github.com/openclaw/openclaw/pull/210410) | @daniel-lxs | **fix:** 拖动最后一个置顶聊天时显示 Other | UI 用户体验 |
| [#210873](https://github.com/openclaw/openclaw/pull/210873) | @daniel-lxs | **fix(ci):** 清除 main 分支上三个 Gateway lint 错误 | CI 健康度 |

### 推进中的开放 PRs

| PR | 作者 | 规模 | 状态 | 描述 |
|----|--------|------|--------|-------------|
| [#210600](https://github.com/openclaw/openclaw/pull/210600) | @joshavant | L | ⏳ waiting on maintainer | **feat:** 支持账户限定的命令所有者（安全、多账户频道） |
| [#210871](https://github.com/openclaw/openclaw/pull/210871) | @obviyus | L | ⏳ waiting on author | **fix(cron):** 账户恢复后自动化任务自动恢复 |
| [#203443](https://github.com/openclaw/openclaw/pull/203443) | @mnowrot | L | ⏳ waiting on maintainer | **feat:** 允许 MCP servers 使用预注册的 OAuth clients |
| [#206376](https://github.com/openclaw/openclaw/pull/206376) | @kitiyeung | M | 👀 ready for maintainer | **fix:** 后台结果放置后保持回复——即使经过空闲/每日重置 |
| [#210897](https://github.com/openclaw/openclaw/pull/210897) | @obviyus | M | 👀 ready for maintainer | **feat(acpx):** 通过 ACP server 运行 Google Antigravity |
| [#210599](https://github.com/openclaw/openclaw/pull/210599) | @joshavant | XS | 👀 ready for maintainer | **fix:** 保留 retained workspace 的所有权（安全） |
| [#210314](https://github.com/openclaw/openclaw/pull/210314) | @daniel-lxs | L | 👀 ready for maintainer | **fix:** 阻止聊天搜索词跨越图片 |
| [#209103](https://github.com/openclaw/openclaw/pull/209103) | @roboclaw-bot | XL | 👀 ready for maintainer | **fix:** 打开 Chat 或 New Session 时加载更少代码 |

---

## 4. 社区热点

### 互动最活跃的 Issues（按评论数）

1. **[#191944](https://github.com/openclaw/openclaw/issues/191944)** — **[开放]** macOS 上 `gateway stop` 和 `gateway stop --force` 均失败，提示"Process ancestry could not be fully inspected"
   - **评论数：** 40 | **严重程度：** P2 | **评级：** 🦪 silver shellfish
   - **摘要：** 在 macOS（Intel x64）上，`openclaw gateway stop` 和 `openclaw gateway stop --force` 均因 ServiceInspectionError 失败
   - **潜在需求：** macOS 上可靠的 Gateway 生命周期管理

2. **[#150635](https://github.com/openclaw/openclaw/issues/150635)** — **[开放]** 深度做梦阶段因短期记忆驱逐而永远无法晋升
   - **评论数：** 33 | **严重程度：** P2 | **评级：** 🦞 diamond lobster
   - **影响：** 会话状态、数据丢失
   - **摘要：** 夜间会话转录摄取阶段产生数百个零召回条目，导致晋升受阻

3. **[#153426](https://github.com/openclaw/openclaw/issues/153426)** — **[已关闭]** 策展内存根被静默排除在 bootstrap 注入之外
   - **评论数：** 30 | **严重程度：** P0 | **评级：** 🦞 diamond lobster
   - **影响：** 安全、会话状态
   - **摘要：** MEMORY.md/USER.md 一旦 provenance 变为"untrusted" 即被永久排除，且无恢复路径

4. **[#120385](https://github.com/openclaw/openclaw/issues/120385)** — **[已关闭]** Code Mode 工具目录在 scheduled/cron 轮次中不完整
   - **评论数：** 28 | **严重程度：** P2 | **评级：** 🦐 gold shrimp
   - **影响：** 用户体验摩擦、会话状态

5. **[#203442](https://github.com/openclaw/openclaw/issues/203442)** — **[开放]** Doctor 报错"Plugin deepseek Doctor source must be prepared"
   - **评论数：** 25 | **严重程度：** P1 | **评级：** 🦪 silver shellfish
   - **摘要：** 2026.11.4 → 2026.11.10-beta.1 升级后，`openclaw doctor` 在 activation 阶段失败

6. **[#126360](https://github.com/openclaw/openclaw/issues/126360)** — **[开放]** 在显式多智能体所有权下 AgentSelectionRequiredError 刷屏日志
   - **评论数：** 23 | **严重程度：** P2 | **评级：** 🦞 diamond lobster
   - **影响：** 会话状态

7. **[#143017](https://github.com/openclaw/openclaw/issues/143017)** — **[开放]** Prompt-cache：持久化会话以五种方式重写前缀（21.3M cache-write tokens）
   - **评论数：** 21 | **严重程度：** P2 | **评级：** 🦞 diamond lobster
   - **影响：** 会话状态、用户体验摩擦
   - **摘要：** 生产流量实测显示 cache token 写入量过大

### 互动最活跃的 PRs（按评论数）

- **[#210880](https://github.com/openclaw/openclaw/pull/210880)** — chore(ui): 刷新 control ui locales（M size）
- **[#210841](https://github.com/openclaw/openclaw/pull/210841)** — fix: 当输出头部空间过窄时保持小窗口聊天继续（M size）
- **[#210893](https://github.com/openclaw/openclaw/pull/210893)** — fix(update): 与 release checks 共享总体截止日期（M size）
- **[#210907](https://github.com/openclaw/openclaw/pull/210907)** — fix(ci): 当 GitHub 遗漏已完成运行时结算 reviews（P2）

---

## 5. Bug 与稳定性

### 关键（p0-p1）开放 Issues

| Issue | 标题 | 严重程度 | 评级 | 评论数 | 修复 PR？ |
|-------|-------|----------|--------|----------|---------|
| [#203065](https://github.com/openclaw/openclaw/issues/203065) | macOS app 持有的 bundled Gateway 停留在 2026.11.4，凭证恢复循环 | P0 | 🦞 diamond lobster | 10 | — |
| [#192524](https://github.com/openclaw/openclaw/issues/192524) | 2026.10.10 拒绝带有 aws-sdk auth 的 scheduled agentTurn（Bedrock） | P0 | 🦞 diamond lobster | 8 | — |
| [#141443](https://github.com/openclaw/openclaw/issues/141443) | Linux AppImage 2026.8.2 在 CachyOS Wayland 上显示空白/黑屏 | P0 | 🦪 silver shellfish | 7 | — |
| [#203442](https://github.com/openclaw/openclaw/issues/203442) | Doctor 报错"Plugin deepseek Doctor source must be prepared" | P1 | 🦪 silver shellfish | 25 | — |
| [#190307](https://github.com/openclaw/openclaw/issues/190307) | Gateway 重启后多个智能体永久处于"degraded"状态 | P1 | 🐚 platinum hermit | 16 | — |
| [#196820](https://github.com/openclaw/openclaw/issues/196820) | Control UI 在 Element.getAnimations() 循环中卡死，CPU 占用 ~100% | P1 | 🦪 silver shellfish | 11 | — |
| [#206032](https://github.com/openclaw/openclaw/issues/206032) | 无效的后台结果放置标记阻塞回复 | P1 | 🦪 silver shellfish | 10 | [#206376](https://github.com/openclaw/openclaw/pull/206376) |
| [#196512](https://github.com/openclaw/openclaw/issues/196512) | Matrix 启动期间 reload/stop 导致 E2EE crypto stores 被拒绝 | P1 | 🦐 gold shrimp | 9 | — |
| [#204283](https://github.com/openclaw/openclaw/issues/204283) | Discord provider 在 2026.11.7 后使用 nativeSkills 永远无法到达 client init | P1 | 🦪 silver shellfish | 7 | — |

### 高优先级（p2）稳定性 Issues

| Issue | 标题 | 评级 | 评论数 | 关键影响 |
|-------|-------|--------|----------|------------|
| [#191944](https://github.com/openclaw/openclaw/issues/191944) | macOS 上 Gateway stop 失败 | 🦪 silver shellfish | 40 | 用户体验摩擦 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | 深度做梦阶段永远无法晋升 | 🦞 diamond lobster | 33 | 会话状态、数据丢失 |
| [#153426](https://github.com/openclaw/openclaw/issues/153426) | 内存根被静默排除 | 🦞 diamond lobster | 30 | 安全、会话状态 |
| [#126360](https://github.com/openclaw/openclaw/issues/126360) | AgentSelectionRequiredError 刷屏日志 | 🦞 diamond lobster | 23 | 会话状态 |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | Prompt-cache 以五种方式重写前缀 | 🦞 diamond lobster | 21 | 会话状态 |
| [#112638](https://github.com/openclaw/openclaw/issues/112638) | session.maintenance enforce 模式不约束存储 | 🦞 diamond lobster | 15 | 会话状态 |
| [#209164](https://github.com/openclaw/openclaw/issues/209164) | 内存 provenance 不适合使用 | 🦞 diamond lobster | 11 | 会话状态、安全 |

### 近期关闭的稳定性修复

- **[#186981](https://github.com/openclaw/openclaw/issues/186981)** — memory-core-index stop 超过 5s 截止时间；之后数分钟内 reload 均失败
- **[#183479](https://github.com/openclaw/openclaw/issues/183479)** — Update repair 被 retained package recovery 阻塞
- **[#139215](https://github.com/openclaw/openclaw/issues/139215)** — 自 2026.9.1 起 Cron scheduler 静默吞掉 scheduled ticks
- **[#143973](https://github.com/openclaw/openclaw/issues/143973)** — view_image tool 持久化完整 base64 内联数据（1.3% 的事件占用了 80% 的存储）

---

## 6. 功能需求与路线图信号

### 高影响力功能需求

| Issue | 标题 | 评级 | 评论数 | 近中期纳入可能性 |
|-------|-------|--------|----------|-----------------------------------|
| [#136271](https://github.com/openclaw/openclaw/issues/136271) | MS Teams：动态解析 team SharePoint site | 🦪 silver shellfish | 14 | 中等 — 用户需求明确，技术成熟度稳定 |
| [#166586](https://github.com/openclaw/openclaw/issues/166586) | 消费已配置 MCP servers 的 MCP Events | 🌊 off-meta tidepool | 11 | 中等 — 与 MCP 生态系统对齐 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | 持久化的 owner-native 执行 provenance 用于安全的打断恢复 | 🌊 off-meta tidepool | 9 | 中低 — 复杂，外部 Control Centre 场景 |
| [#169428](https://github.com/openclaw/openclaw/issues/169428) | Usage footer 模板：暴露 auth profile | 🦞 diamond lobster | 12 | 中等 — 范围小，需求明确 |
| [#164965](https://github.com/openclaw/openclaw/issues/164965) | 语音通话：通话语言设置（非英语支持） | 🦞 diamond lobster | 8 | 低 — 需要集成工作 |
| [#189815](https://github.com/openclaw/openclaw/issues/189815) | WhatsApp 进度草稿 | 🌊 off-meta tidepool | 7 | 中低 — 频道特定增强 |

### 路线图信号分析

当前活跃的 PRs 表明以下方向正在被优先推进：
1. **账户恢复与自动化韧性** — [#210871](https://github.com/openclaw/openclaw/pull/210871) 实现 cron 自动化恢复
2. **多账户命令所有权** — [#210600](https://github.com/openclaw/openclaw/pull/210600)
3. **MCP OAuth 灵活性** — [#203443](https://github.com/openclaw/openclaw/pull/203443) 支持预注册 clients
4. **UI 性能** — [#209103](https://github.com/openclaw/openclaw/pull/209103)、[#210314](https://github.com/openclaw/openclaw/pull/210314)
5. **ACP server 集成** — [#210897](https://github.com/openclaw/openclaw/pull/210897)

---

## 7. 用户反馈摘要

### 痛点

1. **macOS 可靠性问题**
   - Gateway stop 功能持续失败（[#191944](https://github.com/openclaw/openclaw/issues/191944)）
   - App 持有的 bundled Gateway 卡在旧版本上（[#203065](https://github.com/openclaw/openclaw/issues/203065)）
   - 用户反映无法从凭证状态中恢复

2. **内存 Provenance 缺陷**
   - 用户无法在 provenance 标记为 untrusted 后重新信任 MEMORY.md/USER.md（[#205456](https://github.com/openclaw/openclaw/issues/205456)）
   - 策展内存被静默丢弃，无诊断信息或恢复路径（[#153426](https://github.com/openclaw/openclaw/issues/153426)）
   - 存在fundamental unfit-for-use 的质疑（[#209164](https://github.com/openclaw/openclaw/issues/209164)）

3. **会话状态脆弱性**
   - 后台结果放置永久阻塞回复（[#206032](https://github.com/openclaw/openclaw/issues/206032)）
   - Gateway 重启后智能体进入 degraded 状态，需要完整 doctor --fix 恢复（[#190307](https://github.com/openclaw/openclaw/issues/190307)）
   - Maintenance enforce 模式静默超出边界（[#112638](https://github.com/openclaw/openclaw/issues/112638)）

4. **认证复杂性**
   - AWS SDK auth 导致 scheduled agentTurns 失败（[#192524](https://github.com/openclaw/openclaw/issues/192524)）
   - 过期的 CLI device tokens 无法清除（[#189206](https://github.com/openclaw/openclaw/issues/189206)）

### 满意度信号

- **Gateway 重启与重连** 在 beta.4 中获得社区积极关注
- MCP OAuth 支持的开发满足了企业级需求
- UI 性能改进（减少代码加载、搜索词处理）获得正面反馈

---

## 8. 待办事项关注

### 长期未响应的重要 Issues

| Issue | 标题 | 创建时间 | 距今 | 评论数 | 状态标签 |
|-------|-------|---------|-----|----------|-------------|
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | Prompt-cache：持久化会话以五种方式重写前缀 | 2026-09-09 | ~85 天 | 21 | stale, needs-product-decision, source-repro |
| [#143375](https://github.com/openclaw/openclaw/issues/143375) | PDF tool 在扫描文档上被 vision model 门控 | 2026-09-09 | ~85 天 | 13 | stale, needs-product-decision, source-repro |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) | Gateway 重启报告失败但 exit code 为 0 | 2026-09-29 | ~65 天 | 13 | stale, needs-product-decision, source-repro |
| [#165615](https://github.com/openclaw/openclaw/issues/165615) | Discord 消息编辑无法更新 Components V2 | 2026-10-05 | ~59 天 | 11 | stale, linked-pr-open |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | Tasks ledger 未记录 delegated ACP runs 的 tokens | 2026-08-26 | ~99 天 | 12 | stale, bulk-filed, needs-product-decision |
| [#156953](https://github.com/openclaw/openclaw/issues/156953) | Gateway 启动时出现 MaxListenersExceededWarning | 2026-09-24 | ~70 天 | 9 | stale, clawtributor-review |

### 需要维护者关注的事项

| Issue | 标题 | 优先级 | 等待方 |
|-------|-------|----------|------------|
| [#210871](https://github.com/openclaw/openclaw/pull/210871) | Cron 自动化自动恢复 | P2 | 作者 |
| [#210600](https://github.com/openclaw/openclaw/pull/210600) | 账户限定的命令所有者 | P2 | 维护者 |
| [#203443](https://github.com/openclaw/openclaw/pull/203443) | MCP servers 使用预注册 OAuth | P2 | 维护者（需要安全审查） |
| [#191944](https://github.com/openclaw/openclaw/issues/191944) | macOS Gateway stop 失败 | P2 | 需要维护者审查 |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | 深度做梦阶段晋升问题 | P2 | 需要产品决策 |
| [#209164](https://github.com/openclaw/openclaw/issues/209164) | 内存 provenance 不适合使用 | P2 | 需要安全审查 |

### 需分诊的过期 Issues

标记为 `stale` 可能需要关闭或重新定优先级的 Issues：
- [#143017](https://github.com/openclaw/openclaw/issues/143017)、[#143375](https://github.com/openclaw/openclaw/issues/143375)、[#161158](https://github.com/openclaw/openclaw/issues/161158)、[#165615](https://github.com/openclaw/openclaw/issues/165615)、[#130257](https://github.com/openclaw/openclaw/issues/130257)、[#156953](https://github.com/openclaw/openclaw/issues/156953)、[#136271](https://github.com/openclaw/openclaw/issues/136271)、[#183479](https://github.com/openclaw/openclaw/issues/183479)、[#177277](https://github.com/openclaw/openclaw/issues/177277)、[#139215](https://github.com/openclaw/openclaw/issues/139215)、[#143973](https://github.com/openclaw/openclaw/issues/143973)

---

*本速报数据来源为 OpenClaw GitHub — 2026-12-03*

---

## 横向生态对比

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure exactly
2. Keep URLs, numbers, dates, issue/PR references, project names, usernames, version tags, file paths as-is
3. Use natural technical Chinese appropriate for a Chinese developer newsletter
4. Output ONLY the translation, no preamble, no explanation, no markdown fences

Let me carefully translate this report section by section, maintaining all formatting.

Key technical terms to translate naturally:
- "cross-project" → 跨项目
- "ecosystem" → 生态
- "personal AI assistant" → 个人AI助手
- "maturity phase" → 成熟期
- "convergent concerns" → 共同关注点
- "diverges sharply" → 差异显著
- "release cadence" → 发布节奏
- "plugin ecosystem" → 插件生态
- "memory provenance" → 记忆溯源
- "session state" → 会话状态
- "approval policies" → 审批策略
- "security posture" → 安全态势
- "technical debt" → 技术债务
- "isolation" → 隔离
- "multi-channel coordination" → 多渠道协调
- "silent failures" → 静默失败
- "workflow definition" → 工作流定义

Let me translate carefully, keeping tables intact.
</think>


# 跨项目生态报告 — 2026-12-03

## 1. 生态概览

个人 AI 助手与 Agent 开源生态正处于 **快速成熟期**，四个活跃维护的项目展现出截然不同的技术理念和社区特征。**OpenClaw** 以 180 人的贡献者规模和 3,466 次提交领跑规模与成熟度，**Hermes Agent** 和 **ZeroClaw** 则处于高强度的功能迭代周期，各自推进着架构重构。**QwenPaw** 呈现强劲的中国企业导向，本土贡献活跃。各项目在会话状态管理、记忆溯源、插件安全隔离、多渠道协同等方面存在共同关注，但在实现策略和目标部署模式上差异显著。

---

## 2. 活跃度对比

| 指标 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|--------|----------|--------------|---------|----------|----------|
| **Issues（24h）** | 500 | 50 | 16 | 38 | 0 |
| Issues 开放/活跃 | 393 | 46 | 13 | 24 | 0 |
| Issues 已关闭 | 107 | 4 | 3 | 14 | 0 |
| **PRs（24h）** | 500 | 50 | 36 | 50 | 0 |
| PRs 开放 | 273 | 32 | 32 | 47 | 0 |
| PRs 已合并/关闭 | 227 | 18 | 4 | 3 | 0 |
| **Releases（24h）** | 2 | 1 | 0 | 0 | 0 |
| **提交总数** | 3,466 | — | — | — | — |
| **贡献者总数** | 180 | — | — | — | — |
| **已合并 PR 总数** | 3,184 | — | — | — | — |
| **健康度评分** | 🟢 高 | 🟢 高 | 🟡 中等 | 🟡 中等 | 🔴 不活跃 |
| **活跃等级** | 大规模生产级 | 功能驱动迭代 | 聚焦 bug/功能 | 架构重构 | 休眠 |

**说明：** OpenClaw 的 "500" 数据反映了大量积压项的累计追踪。Hermes Agent 的 v0.23.6 在一个补丁版本中合并了约 586 个 PR。IronClaw 在报告窗口内无活动。

---

## 3. OpenClaw 的定位

### 相比竞品的优势

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|--------------|---------|----------|
| **贡献者规模** | 180（最大） | 中等 | 增长中 | 中等 |
| **发布节奏** | 活跃（24h内 2 次发布） | 补丁合并式（约 586 PR/周期） | 无 | 无 |
| **架构成熟度** | 3,466 次提交，稳定 | 重构中 | 聚焦型 | 重大重构中 |
| **MCP 集成深度** | 先进（OAuth、事件） | 标准 | 标准 | 标准 |
| **跨平台能力** | Gateway 模式，全 OS 支持 | Desktop + CLI | Desktop + CLI | Gateway + CLI |
| **安全态势** | 多账户隔离 | 基于 Profile 的认证 | 插件开发体验 | 凭证隔离存在缺口 |

### 技术路线差异

OpenClaw 通过 **Gateway 中心化架构** 实现差异化——一个独立守护进程，为所有渠道和 Provider 提供统一的控制平面。Hermes Agent 采用 **插件式分布式模型**，每个渠道对应轻量级插件。QwenPaw 将功能集成到 **单体桌面客户端** 中，耦合更紧密。ZeroClaw 则追求 **内核抽取设计**，将 `zeroclaw-kernel` 和 `zeroclaw_api` 拆分为独立 Rust crate。

OpenClaw 在 **记忆溯源基础设施** 上也有独特投入，实现了记忆来源完整性的密码学追踪。这一架构投资在其他竞品项目中尚不可见。

### 社区规模对比

- **OpenClaw：** 180 名贡献者，3,184 个已合并 PR——生态领导者地位明确
- **Hermes Agent：** 健康发展的贡献者生态，插件社区活跃
- **QwenPaw：** 规模较小但增长中，中国开发者参与度高
- **ZeroClaw：** 活跃的核心贡献者（NiuBlibing、GaijinSystems 领先），小众受众

---

## 4. 共同技术关注领域

以下需求和挑战在 **多个项目间共同出现**，表明了生态层面的技术债务或用户需求：

### 会话状态与连续性

| 项目 | 证据 |
|--------|----------|
| **OpenClaw** | "深度做梦阶段永不晋升"（#150635，33 条评论）；"AgentSelectionRequiredError 大量刷日志"（#126360）；"Prompt 缓存重写了前缀"（#143017，21 条评论） |
| **Hermes Agent** | `context_compression_timeout` 自动重置 bug（#149057，P1）；`local_lineage_index` 每次收据都重新解析（#155093、#152507） |
| **QwenPaw** | 旧版聊天时间戳破坏会话查询（#9024）；会话区域重叠（#9017） |
| **ZeroClaw** | 会话事件基础设施正在活跃重构（NiuBlibing 提交 5 个 PR）；"携带渠道来源"功能（#10891） |

**收敛信号：** 每个项目都在与会话状态持久化、对话记录重建、跨轮次记忆连续性搏斗。目前没有项目完全解决了这一问题。

### 插件安全与隔离

| 项目 | 证据 |
|--------|----------|
| **OpenClaw** | "账户限定的命令所有者"（#210600）；"保留保留工作区的所有权"（#210599）；MCP OAuth 灵活性（#203443） |
| **Hermes Agent** | OAuth 刷新序列化（#160356）；MCP 服务器注册复杂度 |
| **QwenPaw** | "插件热重载破坏本轮其余工具"（#9005）；"子 Agent 泄露父级的 `_execution_toolkit`"（#8954，8 条评论） |
| **ZeroClaw** | MCP stdio 服务器继承了守护进程完整环境（#12143，**S1 安全**）；凭证泄露风险 |

**收敛信号：** 插件系统正在成熟，但安全边界仍然松散。至少两个项目存在 MCP stdio 凭证隔离的系统性缺口。

### 多渠道协同

| 项目 | 证据 |
|--------|----------|
| **OpenClaw** | Gateway 重启后的渠道路由、cron 自动化恢复（#210871）；Discord Provider 初始化失败（#204283）；Matrix E2EE 加密存储（#196512） |
| **QwenPaw** | 飞书/Lark 重连修复（#9007、#9022）；Telegram 回调处理（ZeroClaw 中 #12685）；@所有人 过滤（#7945） |
| **ZeroClaw** | "Telegram callback_query 被静默丢弃"（#12685）；跨 Slack/Discord/Lark 的审批提示（#12922，**S0 安全**）；渠道路由工具注册（#12649） |

**收敛信号：** 多渠道部署暴露了渠道协议转换、凭证生命周期、交互式响应处理（审批提示、回调）等方面的边界情况。

### SOP / 工作流定义完整性

| 项目 | 证据 |
|--------|----------|
| **OpenClaw** | Cron 调度器静默吞掉 tick（#183479）；"Code Mode 工具目录对定时轮次不完整"（#120385） |
| **ZeroClaw** | 格式错误的 TOML SOP 被静默丢弃（#9786）；"未知步骤标记被当作正文"（#9901）；"SOP 步骤预算耗尽"（#10316） |

**收敛信号：** 工作流定义工具（SOP、cron 触发器）存在静默失败问题——验证不完整，错误被吞掉而非呈现给用户。

---

## 5. 差异化分析

### 功能聚焦

| 项目 | 主要差异化 | 次要 |
|---------|------------------------|-----------|
| **OpenClaw** | 密码学信任追踪的记忆溯源；Gateway 中心化的多渠道控制；多账户所有权与隔离 | 高级 MCP（OAuth、事件）；cron 自动化韧性 |
| **Hermes Agent** | 插件生态广度（24h 内 12+ 插件提交）；DOC-CHAIN RFC 推进记忆架构重新设计；桌面客户端聚焦 | 看板式任务分发；委托 Worker 支持 |
| **QwenPaw** | 中国企业集成（飞书/Lark 聚焦）；中文决策模型支持；本地引擎/GPU 控制以支持离线使用 | Code Mode 执行环境；MCP 上下文管理 |
| **ZeroClaw** | Rust 架构与内核抽取；基于 SOP 的工作流引擎；跨渠道审批系统 | 会话事件存储（SQLite、JSONL）；API 契约中心化 |

### 目标用户

| 项目 | 主要受众 | 次要 |
|--------|-----------------|-----------|
| **OpenClaw** | 高级用户、自托管者、多账户家庭 | 通过 Gateway 可扩展性进行企业部署 |
| **Hermes Agent** | 构建 Agent 工作流的开发者；插件生态消费者 | 使用桌面客户端的自托管者 |
| **QwenPaw** | 中国企业用户；AgentScope 平台用户 | 想要离线/本地推理的开发者 |
| **ZeroClaw** | 需要工作流自动化（SOP）的技术运营人员；Rust 生态采用者 | 多渠道部署运营商 |

### 技术架构

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|--------------|---------|----------|
| **核心语言** | TypeScript | TypeScript/Node.js | TypeScript | Rust |
| **Agent 运行时** | Gateway 守护进程 + 渠道 Agent | 插件调度器 | 桌面嵌入式 | 内核 + 运行时分离 |
| **记忆模型** | 带信任级别的溯源追踪记忆 | 多 Provider 插件（holographic、mem-forever、The Librarian） | 标准会话上下文 | 会话事件存储（SQLite/JSONL） |
| **配置格式** | YAML（workspace、gateway 配置） | TOML/JSON profiles | YAML/JSON | TOML（SOP）、YAML（运行时） |
| **MCP 方案** | 深度集成：OAuth、事件、预注册客户端 | 标准 MCP stdio | 标准 MCP stdio | 标准 MCP stdio |
| **发布模式** | 滚动发布，beta/stable 双通道 | 语义化版本，大补丁合并 | 滚动发布 | 滚动发布 |

---

## 6. 社区势能与成熟度

### 活跃等级

| 等级 | 项目 | 特征 |
|------|---------|-----------------|
| **🏆 规模领先** | OpenClaw | 180 贡献者，3,466 次提交，500 issue 积压。稳定发布节奏，beta/stable 双通道。成熟的插件生态。接近生产级。 |
| **🚀 功能驱动** | Hermes Agent | 高速度（24h 50 PR），将约 586 个 PR 合并为补丁版本。活跃的 RFC 流程。桌面客户端和插件生态增长中。 |
| **🔧 聚焦迭代** | QwenPaw | 中等活动（24h 16 issues，36 PRs）。中国企业聚焦。首次贡献者活跃。bug 修复和 UI/UX 改进为主。 |
| **⚙️ 架构重构** | ZeroClaw | 高 PR 输出（50/24h）但大部分是内部重构（会话事件、API 契约）。安全问题（S0/S1）需要分类。核心贡献者约 2-3 人。 |
| **💤 休眠** | IronClaw | 报告窗口内无活动。状态不明。 |

### 快速迭代项目

**Hermes Agent** — 将大型功能分支合并为补丁版本，RFC 参与活跃，插件生态快速扩展。

**ZeroClaw** — 会话事件存储和内核抽取的架构重构表明项目在为 v1.0.0 后的生产化做铺垫。

**OpenClaw** — 在管理大规模贡献者基础的同时保持高速度。发布节奏（24h 内 2 次）表明有协调良好的发布工程。

### 稳定化项目

**OpenClaw** — 鉴于成熟度指标，项目似乎正在从快速功能增长过渡到打磨和可靠性工作（安全加固、会话状态健壮性、记忆溯源完善）。

---

## 7. 趋势信号

以下趋势从跨项目社区反馈中浮现，对 AI Agent 开发者和决策者具有参考价值：

### 1. 记忆溯源是系统性挑战
四个活跃项目都在独立发现：**会话记忆连续性**——跨轮次保持上下文、压缩对话记录、维持召回准确性——比预期困难得多。OpenClaw 的溯源信任模型（#153426、#209164）和 Hermes Agent 的 DOC-CHAIN RFC（#143379，109 条评论）代表了解决这一问题的两种不同架构赌注。开发者应预期这在未来 12-18 个月内仍将是前沿问题。

### 2. 插件安全边界需要加固
MCP stdio 凭证隔离（ZeroClaw S1，#12143）、子 Agent `_execution_toolkit` 泄露（QwenPaw，#8954）、插件热重载状态损坏（QwenPaw，#9005）都指向一个共同架构弱点：**插件边界在运行时是多孔的**。生态需要一个统一的工具隔离安全模型。这是个统一 MCP 安全规范或参考实现可以填补的缺口。

### 3. 多渠道审批流程脆弱
ZeroClaw 跨 Slack/Discord/Lark 的 S0 标记注入漏洞（#12922），以及 OpenClaw 审批提示在渠道中渲染的一致性问题（#12924，Telegram 截断），揭示了 **审批系统在渠道层面是不安全的**。每个渠道有不同的标记能力和安全模型。跨渠道部署需要仔细加固。

### 4. 中国企业是独立细分市场
QwenPaw 高度聚焦飞书/Lark 集成、中文决策模型支持、中文运行时本地化（#9009）、每小时记忆调度预设（#9008），发出了 **独立市场轨迹** 的信号——与英语项目截然不同。这表明生态正在沿地区企业路线分化，QwenPaw 占据差异化定位。

### 5. SOP/工作流验证债务高企
OpenClaw 和 ZeroClaw 在工作流定义系统中都表现出静默失败模式——SOP 被静默丢弃（ZeroClaw，#9786）、cron tick 被静默吞掉（OpenClaw，#183479）、未知步骤标记被当作正文（ZeroClaw，#9901）。这是影响生产部署的 **工作流可靠性债务**。需要优先采用验证优先的方法。

### 6. Rust 架构 Agent 正在兴起
ZeroClaw 的 Rust 内核抽取和会话事件基础设施代表了 **不同于 TypeScript 主导演进的工程哲学**。对于高可靠性、低延迟部署，Rust 的内存安全保证可能变得有吸引力。这是早期信号，值得追踪。

### 7. 插件经济是真实且增长中的
Hermes Agent 单日 12+ 插件提交和 OpenClaw 扩展中的 MCP 生态表明 **插件分发是可行的社区增长机制**。投资于插件发现、安全审查管道和发布基础设施的项目将受益于社区驱动的功能扩展。

### 8. 桌面客户端正在成为一等目标
Hermes Agent 和 QwenPaw 都在积极投资桌面客户端质量——Hermes Agent 的 Electron/React 客户端，QwenPaw 的 Monaco 编辑器集成（#9010）、本地引擎控制（#8648）、UI/UX 改造请求（#8817）。这表明 **面向最终用户的桌面体验** 正在成为竞争差异化因素，而不仅仅是 CLI/服务器部署。

---

*跨项目对比报告生成于 2026-12-03。数据来源：OpenClaw、Hermes Agent、QwenPaw、ZeroClaw 及 IronClaw GitHub 仓库。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this English technical report about the Hermes Agent project into Simplified Chinese. I need to:

1. Translate all the text content while keeping the Markdown structure intact
2. Preserve all URLs, link targets, code spans, numbers, dates, version tags, issue/PR references
3. Use natural technical Chinese appropriate for a developer newsletter
4. Keep headings, tables, lists, blockquotes, bold/italic, horizontal rules, and emoji
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

**Section 1: Today's Overview**
- "Hermes Agent continues to show high velocity" → "Hermes Agent 持续展现高迭代速度"
- "intense development activity" → "开发活动密集"
- "large patch release (v0.23.6)" → "大型补丁版本 (v0.23.6)"
- "consolidating ~586 merged PRs" → "整合了约 586 个合并的 PR"
- "Desktop client bugs dominate the bug reports" → "桌面客户端 bug 占据问题报告主导"
- "plugin ecosystem is expanding rapidly" → "插件生态快速扩张"
- "Performance concerns around local policy receipt parsing are emerging as a recurring theme" → "本地策略收据解析的性能问题正成为反复出现的话题"

**Section 2: Releases**
- "Patch Release" → "补丁版本"
- "consolidates approximately 586 PRs merged since v0.23.5" → "整合了自 v0.23.5 以来的约 586 个合并 PR"
- "curated release notes" → "精选发行说明"
- "Users are encouraged to upgrade" → "建议用户升级"

**Section 3: Project Progress**
- "Merged/Closed Activity" → "合并/关闭活动"


- "Plugin Catalog Updates" → "插件目录更新"
- "Notable Changes" → "重要变更"
- "Bug Fixes" → "Bug 修复"
- "Key Merged PRs" → "重要合并的 PR"
- "New Open PRs" → "新增开放 PR"
- "Notable incoming features" → "值得关注的新功能"
- "impact" → "影响"

**Section 4: Community Hot Topics**
- "Top Discussion" → "热门讨论"
- "This RFC proposes" → "该 RFC 提出"
- "comprehensive redesign" → "全面重新设计"
- "network layer" → "网络层"
- "Read operations" → "读取操作"
- "durable record retrieval across sessions" → "跨会话的持久化记录检索"
- "Governance" → "治理机制"
- "provenance and integrity mechanisms" → "溯源与完整性机制"
- "Compaction" → "压缩机制"
- "efficient storage with context preservation" → "保留上下文的存储优化"
- "Underlying Need" → "深层需求"
- "memory continuity" → "记忆连续性"
- "without losing context during compression events" → "压缩事件中不丢失上下文"
- "foundational architectural discussion" → "基础架构层面的讨论"
- "Other High-Engagement Discussions" → "其他高参与度讨论"

**Section 5: Bugs & Stability**
- "Critical Issues (P1-P2)" → "关键问题 (P1-P2)"
- "Ranked by Priority" → "按优先级排序"
- "Component" → "组件"
- "Summary" → "摘要"
- "Desktop Client Bugs" → "桌面客户端 bug"
- "Multiple Desktop-specific bugs reported" → "收到多个桌面端专属 bug 报告"
- "Performance Concerns" → "性能问题"
- "Emerging pattern" → "新出现的模式"
- "bottleneck" → "瓶颈"

**Section 6: Feature Requests & Roadmap Signals**
- "High-Impact Feature Requests" → "高影响力功能请求"
- "Potential for Inclusion" → "纳入可能性"
- "Plugin Ecosystem Growth" → "插件生态增长"
- "New plugins in pipeline" → "管道中的新插件"
- "Roadmap Signals" → "路线图信号"
- "high engagement" → "高参与度"
- "major theme" → "主要方向"
- "recurring performance issues" → "反复出现的性能问题"
- "may prompt architectural changes" → "可能促使架构调整"

**Section 7: User Feedback Summary**
- "Pain Points" → "痛点"
- "Evidence" → "证据"
- "Impact" → "影响"
- "Positive Signals" → "正面信号"
- "Quick bug turnaround" → "Bug 修复迅速"
- "Use Cases Emerging" → "新兴用例"
- "multi-account rotation" → "多账户轮换"
- "delegated workers" → "委托工作节点"

**Section 8: Backlog Watch**
- "Long-Unanswered Important Issues" → "长期未回复的重要问题"
- "Needing Maintainer Attention" → "需要维护者关注"
- "Stale Bug Reports" → "陈旧 bug 报告"
- "receiving no comments despite being open for months" → "开放数月无任何评论"
- "may need triaging" → "可能需要重新分类"
- "PRs Awaiting Review" → "待审 PR"
- "review queue appears healthy" → "审核队列状态良好"

**Quick Stats**
- "Total Issues (24h)" → "问题总数 (24小时)"
- "Open/Active Issues" → "开放/活跃问题"
- "Closed Issues" → "已关闭问题"
- "Total PRs (24h)" → "PR 总数 (24小时)"
- "Open PRs" → "开放 PR"
- "Merged/Closed PRs" → "已合并/关闭 PR"
- "Latest Release" → "最新版本"
- "Top Issue Comments" → "评论最多的 issue"
- "Closed with Fix" → "已修复关闭"

Now for table translations and other content:

**Overview table:**
- "Category" → "类别"
- "Count" → "数量"
- "Notable Changes" → "重要变更"

**Key Merged PRs table:**
- "PR" → "PR 编号"
- "Description" → "描述"
- "Impact" → "影响"

**Key Open PRs table:**
- "PR" → "PR 编号"
- "Description" → "描述"
- "Impact" → "影响"

**Community Hot Topics table:**
- "Issue" → "Issue 编号"
- "Comments" → "评论数"
- "Topic" → "话题"
- "Underlying Need" → "深层需求"
- "Other High-Engagement Discussions" → "其他高参与度讨论"

**Bugs table:**
- "Priority" → "优先级"
- "Issue" → "Issue 编号"
- "Component" → "组件"
- "Summary" → "摘要"
- "Critical Issues (P1-P2)" → "关键问题 (P1-P2)"
- "Desktop Client Bugs" → "桌面客户端 bug"
- "Performance Concerns" → "性能问题"

**Feature Requests table:**
- "Request" → "请求"
- "Component" → "组件"
- "Votes" → "投票"
- "Potential for Inclusion" → "纳入可能性"
- "Plugin Ecosystem Growth" → "插件生态增长"
- "Roadmap Signals" → "路线图信号"

**Backlog Watch table:**
- "Issue" → "Issue 编号"
- "Age" → "时长"
- "Comments" → "评论数"
- "Priority" → "优先级"
- "Status" → "状态"
- "Long-Unanswered Important Issues" → "长期未回复的重要问题"
- "Stale Bug Reports" → "陈旧 bug 报告"

**Pain Points table:**
- "Theme" → "主题"
- "Evidence" → "证据"
- "Impact" → "影响"

**Quick Stats table:**
- "Metric" → "指标"
- "Value" → "值"

Let me now write the full translation with proper Chinese technical register.
</think>


# Hermes Agent 项目简报 — 2026年12月3日

## 1. 今日概览

Hermes Agent 持续展现高迭代速度，过去24小时内有50个 issue 和50个 PR 活跃更新，开发活动十分密集。项目整体保持稳定，但昨天发布了一个大型补丁版本（v0.23.6），整合了自 v0.23.5 以来的约 586 个合并 PR。桌面客户端 bug 在问题报告中占据主导地位，同时插件生态正快速扩张，社区投稿活跃。本地策略收据解析的性能问题正成为反复出现的话题，多个相关 issue 近期被提出。

---

## 2. 版本发布

### v0.23.6 — 补丁版本
**发布日期：** 2026年12月1日

这是一个**补丁版本**，整合了自 v0.23.5 以来的约 586 个合并 PR，形成稳定发布版本。该版本可通过以下渠道获取：

- GitHub Release（CLI 及安装程序）
- Microsoft Store 应用
- Docker
- Hermes Cloud

**注意：** 完整的精选发行说明将在 v0.24.0 时一并提供。建议用户升级以获得最新的稳定性修复和功能改进。

🔗 [版本详情](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)

---

## 3. 项目进展

### 合并/关闭活动（18个 PR）
项目合并活动量可观，插件生态扩张领跑：

| 类别 | 数量 | 重要变更 |
|----------|-------|-----------------|
| 插件目录更新 | 12+ | 新增插件及社区作品的版本更新 |
| Bug 修复 | 3 | 认证序列化、上游依赖修复 |
| 新功能 | 2 | 桌面侧边栏筛选、新增插件 |

### 重要合并的 PR
- **#162954** — 修复 kanban_create 工具拒绝无 assignee 的分类卡片（使 CLI 行为与 agent 工具一致）
- **#162025** — 将 ctx_handover 插件重新锁定至 0.1.5 版本以兼容存储接口
- **#162100** — 更新 next-prompt 插件至 0.3.7

### 新增开放 PR（32个）
值得关注的引入功能：

| PR | 描述 | 影响 |
|----|-------------|--------|
| #163015 | 重新设计的桌面侧边栏支持会话筛选与排序 | UX 改进 |
| #160565 | XMPP/Jabber 平台插件 | 新增通信渠道 |
| #161573 | "The Librarian" 记忆提供程序插件 | 替代记忆后端 |
| #160356 | 序列化共享配置登录的 OAuth 刷新令牌 | 认证可靠性 |

🔗 [所有 Pull Request](https://github.com/NousResearch/hermes-agent/pulls)

---

## 4. 社区热门话题

### 置顶讨论：DOC-CHAIN 底层网络 RFC
**Issue #143379** — 109 条评论 | 🔗 [查看 Issue](https://github.com/NousResearch/hermes-agent/issues/143379)

该 RFC 提议对文档链底层网络层进行全面重新设计，涵盖：
- **读取操作** — 跨会话的持久化记录检索
- **治理机制** — 溯源与完整性机制
- **压缩机制** — 保留上下文的存储优化

**深层需求：** 用户和开发者希望长时间运行的 agent 会话能保持记忆连续性，在压缩事件中不丢失上下文。这是一个基础架构层面的讨论，可能影响未来版本的走向。

---

### 其他高参与度讨论

| Issue | 评论数 | 话题 | 🔗 |
|-------|----------|-------|-----|
| #54011 | 6 | 凭证池需要按账户覆盖 base_url 以支持多账户轮换 | [Link](https://github.com/NousResearch/hermes-agent/issues/54011) |
| #18374 | 6 | 通过 get/include_prompt 暴露完整 cron prompt | [Link](https://github.com/NousResearch/hermes-agent/issues/18374) |
| #26085 | 5 | Gateway 运行时未消费 role-map.yaml 进行能力控制 | [Link](https://github.com/NousResearch/hermes-agent/issues/26085) |
| #160914 | 3 | 从 Web 控制台编辑现有 MCP 服务器 | [Link](https://github.com/NousResearch/hermes-agent/issues/160914) |

---

## 5. Bug 与稳定性

### 关键问题（P1-P2）— 按优先级排序

| 优先级 | Issue | 组件 | 摘要 | 🔗 |
|----------|-------|-----------|---------|-----|
| **P1** | #149057 | 会话/压缩 | `context_compression_timeout` 自动重置导致长时 bot 对话被搁置；`validate_local_lineage` 接受 session_reset 边界但 `_CHAIN_STEP_SQL` 仅遍历 'compression' | [Link](https://github.com/NousResearch/hermes-agent/issues/149057) |
| **P2** | #133770 | 桌面/聊天 | 批量（多问题）clarify 卡片挂载两次 — 重启后仍存在 | [Link](https://github.com/NousResearch/hermes-agent/issues/133770) |
| **P2** | #80280 | Gateway/Cron | Kanban 超时/被替代的 worker 遗留子进程组存活 | [Link](https://github.com/NousResearch/hermes-agent/issues/80280) ⚠️ **已关闭** |
| **P2** | #162953 | 会话 | Gateway 启动时扫描收据会读取并 JSON 解析每个本地策略收据（性能问题） | [Link](https://github.com/NousResearch/hermes-agent/issues/162953) |
| **P2** | #162830 | Agent/Provider | 当摘要为空时响应中的推理内容被丢弃 | [Link](https://github.com/NousResearch/hermes-agent/issues/162830) |
| **P2** | #162946 | 终端 | 后台守卫拒绝 '&' 仅出现在引号 heredoc 中的命令 | [Link](https://github.com/NousResearch/hermes-agent/issues/162946) |

### 桌面客户端 Bug
收到多个桌面端专属 bug 报告，表明 Electron/React 客户端使用活跃：

- **#147996** — `[SILENT]` 回复被渲染为消息而非被抑制
- **#161509** — 中断 RPC 竞态可能清除另一聊天的 busy 状态
- **#159855** — 新建聊天中的斜杠命令在提交目标守卫拒绝后丢失草稿
- **#156029** — 未发送的新建聊天草稿在密钥轮换后成为孤儿会话，随后被清理为死会话
- **#162981** — 群聊面板重连后丢失房间绑定

### 性能问题
新出现的模式：本地策略收据解析是性能瓶颈：

- **#155093** — local_lineage_index 每次 /api/status 调用都重新读取所有收据
- **#152507** — local-lineage 查询在会话列表时重新解析每个本地策略收据
- **#160218** — `gateway.local_policy.v1` 目标查询缺少部分表达式索引

🔗 [所有开放 Issue](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+is%3Aopen)

---

## 6. 功能请求与路线图信号

### 高影响力功能请求

| 请求 | 组件 | 投票 | 纳入可能性 | 🔗 |
|---------|-----------|-------|------------------------|-----|
| 桌面应用自定义背景图片 | 桌面/设置 | 0 👍 | 低（装饰性） | [Link](https://github.com/NousResearch/hermes-agent/issues/57848) |
| 主题中每个配置文件的自定义强调色槽位 | 桌面/设置 | 0 👍 | 中（UI 打磨） | [Link](https://github.com/NousResearch/hermes-agent/issues/162982) |
| hermes doctor：添加忽略配置 | CLI/配置 | 3 👍 | 中（开发者体验改进） | [Link](https://github.com/NousResearch/hermes-agent/issues/17956) |
| 凭证池：按账户覆盖 base_url | 认证/CLI | 0 👍 | **高**（多账户支持） | [Link](https://github.com/NousResearch/hermes-agent/issues/54011) |
| 从控制台编辑现有 MCP 服务器 | 控制台 | 0 👍 | **高**（UX 改进） | [Link](https://github.com/NousResearch/hermes-agent/issues/160914) |
| 控制台：自定义域名 + Tailscale URL 聊天的支持 | 控制台/认证 | 0 👍 | 中（网络） | [Link](https://github.com/NousResearch/hermes-agent/issues/158162) |

### 插件生态增长
管道中的新插件表明用例在扩展：

- **XMPP/Jabber 网关** — #160565
- **Career Copilot v0.16.0** — #160502
- **byparr-tools** — #159642
- **mem-forever** — #155307
- **The Librarian 记忆提供程序** — #161573
- **hermes-a2a-ui** — #161503
- **QuantSet MCP 及金融技能** — #160578

### 路线图信号
**#143379 (DOC-CHAIN RFC)** 的高参与度表明记忆/上下文管理将成为主要方向。本地策略收据相关的反复性能问题可能促使持久层架构调整。

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 影响 |
|-------|----------|--------|
| **桌面客户端不稳定** | 多个会话/聊天渲染问题 (#133770, #147996, #156029, #162981) | 用户对桌面客户端的信任 |
| **压缩边界情况** | P1 问题 #149057 显示压缩可能破坏长时会话 | 高级用户的可靠性 |
| **认证协调** | 共享配置 OAuth 刷新问题 (#160356) | 多账户工作流 |
| **进程清理** | Kanban worker 遗留孤儿进程 (#80280) | 系统资源管理 |

### 正面信号

- **插件生态繁荣** — 单日 12+ 社区投稿
- **Bug 修复迅速** — #80280（Kanban 进程遗留）已标记关闭
- **维护活跃** — v0.23.6 发布，整合 586 个 PR

### 新兴用例
1. **多账户轮换** — 用户需要按账户指定端点（Cloudflare Workers AI 用例）
2. **委托工作节点** — hermes-pi-lane 插件支持外部 agent 委托
3. **替代记忆方案** — 多个记忆提供程序插件（holographic, mem-forever, The Librarian）

---

## 8. 待办事项关注

### 需要维护者关注的长期未回复重要问题

| Issue | 时长 | 评论数 | 优先级 | 状态 | 🔗 |
|-------|-----|----------|----------|--------|-----|
| #54011 — 凭证池 base_url 覆盖 | 约160天 | 6 | P3 | 开放 | [Link](https://github.com/NousResearch/hermes-agent/issues/54011) |
| #18374 — 暴露完整 cron prompt | 约190天 | 6 | P3 | 开放 | [Link](https://github.com/NousResearch/hermes-agent/issues/18374) |
| #26085 — Gateway 未消费 role-map.yaml | 约200天 | 5 | P3 | 开放 | [Link](https://github.com/NousResearch/hermes-agent/issues/26085) |
| #77862 — Kanban 调度器遗留子进程 | 约120天 | 3 | P3 | 开放 | [Link](https://github.com/NousResearch/hermes-agent/issues/77862) |
| #54510 — kanban_create 拒绝无 assignee 的分类 | 约160天 | 2 | P3 | 开放 | [Link](https://github.com/NousResearch/hermes-agent/issues/54510) |
| #57848 — 自定义背景图片 | 约150天 | 3 | P3 | 开放 | [Link](https://github.com/NousResearch/hermes-agent/issues/57848) |

### 陈旧 Bug 报告
多个 P3 bug 开放数月无任何评论，可能需要重新分类或需要报告者进一步说明。

### 待审 PR
截至本简报，有32个开放 PR，其中大部分为插件目录投稿。维护者审核队列状态良好，近期提交已有 `ci-reviewed` 标签。

---

## 快速统计

| 指标 | 数值 |
|--------|-------|
| 问题总数（24小时） | 50 |
| 开放/活跃问题 | 46 |
| 已关闭问题 | 4 |
| PR 总数（24小时） | 50 |
| 开放 PR | 32 |
| 已合并/关闭 PR | 18 |
| 最新版本 | v0.23.6（2026年12月1日） |
| 评论最多的 Issue | 109 (#143379 - DOC-CHAIN RFC) |
| 已修复关闭 | #80280, #155093, #152507, #162954 |

---

*简报生成日期：2026年12月3日，NousResearch/hermes-agent 项目*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this while following the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully:

Title: QwenPaw Project Digest — 2026-12-03
→ QwenPaw 项目日报 — 2026-12-03

"Today's Overview" → "今日概况"
"Overview" → "概况"
"Latest Issues" → "最新 Issues"
"Latest Pull Requests" → "最新 Pull Requests"
"Analysis for digest" → "日报分析"
"Releases" → "发版情况"
"No new releases today." → "今日无新版本发布。"

Let me go through the entire document carefully:

---

# QwenPaw 项目日报 — 2026-12-03

## 1. 今日概况

QwenPaw (github.com/agentscope-ai/QwenPaw) 在 2026-12-03 展现出**极高的开发活跃度**，过去 24 小时内有 16 个 Issue 和 36 个 PR 产生更新。

There were no new releases shipped today, but the community is actively contributing with 20 bug fixes and 7 feature PRs, plus 4 successful merges. A notable trend is the number of Chinese-language issues highlighting enterprise integration needs, ongoing UI/UX concerns, and several stability issues around plugin hot-reloading and context management that are drawing significant community attention.

---

## 2. 发版情况

**今日无新版本发布。** 项目在上个报告期之前有过一次发布。

---

## 3. 项目进展

### 已合并/已关闭的 PR（共 4 个）

The merged PRs include lihongyuan99's workspace fix to prevent path traversal vulnerabilities by stopping prefix-matching of workspace roots during zip upload validation, and zqzld's fixes for session area overlap bugs.

zhenglisai resolved a text occlusion issue in the right panel when displaying long text or tables.

### 推进中的活跃 PR（32 个开放，20 个近期有更新）

Several major features are in progress: local engine and GPU controls with auto-update capabilities (#8648), a large plugin system update to adopt running llama-server (#8935), and media handling improvements to clarify omitted media and preserve tall screenshots (#8934).

Additional PRs include agent improvements for falling back to global defaults when providers are disabled (#8825), and smaller fixes addressing leaked active routes before capacity errors (#9027), Aliyun Token Plan decision provider support (#9021), and Feishu integration improvements like ignoring @all messages and restoring config reload (#9022).

---

## 4. 社区热点

### 活跃度最高的 Issues（按评论数排序）

The most active issue (#8954) reports a critical bug where spawning subagents from Code Mode leaks the parent's `_execution_toolkit`, causing ToolNotFoundError in production workflows and indicating an architectural problem with ContextVar propagation. The second most-discussed issue (#8959) is a strategic question about enterprise platform-worker implementation patterns.

Plugin hot-reload is causing tools to become unavailable during the current turn, which significantly impacts developer experience. There's also demand for @all mention filtering across IM platforms like Feishu and DingTalk to reduce unnecessary agent triggers, and a detailed critique of Web UI/UX inconsistencies including non-unified styling, poor responsiveness, and layout overlaps that are being compared unfavorably to competitor products.

The PRs receiving the most attention are adding Monaco editor for code file previews (addressing a long-standing issue), implementing Chinese localization for protected execution contracts, and creating an hourly memory schedule preset specifically for Chinese agents.

Looking at the open bugs, the most critical ones involve subagent spawning leaking the execution toolkit and causing tool not found errors, plus consecutive MCP calls hitting the model's context length limit. There's also a high-priority issue where plugin hot-reload breaks tool availability and the decision-model slot accepts any provider despite having a hard whitelist.

Several medium-priority bugs are newer—one about legacy timestamps breaking session lookup, another where git exclusion fails with special characters in project names, and issues with skill file timestamps affecting backup creation and browser wait timeouts reverting to a 30-second default. A fix for the decision-model provider support issue is already merged. 社区兴趣

新增功能请求包括 WebRouter 集成作为第四个 web_search 提供商选项、跨平台 @all 消息过滤功能，以及中文决策模型"zleap"的集成需求。

Web UI/UX 优化也是一个重要方向，用户提出了详细的改进建议。进行中的功能包括本地引擎和 GPU 控制（需要维护者关注）、代码预览的 Monaco 编辑器集成，以及中文运行时合同本地化和内存调度预设。

从企业集成和中文语言功能的需求来看，项目正在积极吸引中国用户群体。

用户反馈显示几个痛点：热重载在当前请求周期内会破坏工具可用性，影响开发迭代；需要平台-工作线程架构模式来支持企业级应用；UI/UX 质量存在明显问题，包括样式不统一、响应性差和元素重叠，用户明确表示与竞品相比有差距。

此外，并发 MCP 调用会导致上下文溢出，破坏多工具工作流程；IM 平台集成缺少 @all 消息过滤功能，造成通知噪音。同时也看到积极信号，包括首次贡献者活跃度高、外部维护者参与，以及企业用户愿意上游专有扩展功能。

需要关注的积压问题包括 @all 过滤、Web UI/UX 优化和企业平台-工作线程集成，这些都超过一定时间未被处理。PR 方面，本地引擎加 GPU 加自动更新功能处于 XXL 规模，需要维护者投入大量精力。

llama-server、媒体处理、代理回退逻辑等几个大型功能都处于待审状态，需要关注。此外还有几个超过14天未更新的问题，如 MCP 上下文溢出和 WebRouter 集成，存在一定风险。

最近24小时内共有16个 Issues 和 36 个 PRs 产生更新。
</think>


# QwenPaw 项目日报 — 2026-12-03

## 1. 今日概况

QwenPaw (github.com/agentscope-ai/QwenPaw) 在 2026-12-03 展现出**极高的开发活跃度**，过去 24 小时内有 16 个 Issue 和 36 个 PR 产生更新。今日无新版本发布。社区在持续贡献 bug 修复（20 个 PR）和功能增强（7 个 feature PR），其中 4 个 PR 成功合并/关闭。值得注意的趋势是多个中文 Issue 在反映企业集成需求，UI/UX 问题持续受到关注，以及插件热重载和上下文管理方面的多个稳定性问题引发了社区热议。

---

## 2. 发版情况

**今日无新版本发布。** 项目在上个报告期之前有过一次发布。

---

## 3. 项目进展

### 已合并/已关闭的 PR（4 个）

| PR | 贡献者 | 作用域 | 描述 |
|---|---|---|---|
| [#7937](https://github.com/agentscope-ai/QwenPaw/pull/7937) | lihongyuan99 | `fix(workspace)` | 在校验 zip 上传时停止对 workspace 根目录的前缀匹配 — 防止对同级目录的路径遍历漏洞 |
| [#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018) | zqzld | `bug` | Session 区域重叠问题（作为 #9017 的重复项关闭） |
| [#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017) | zqzld | `bug` | Session 区域重叠（已关闭） |
| [#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014) | zhenglisai | `bug` | 右侧面板长文本/表格时的文字遮挡问题（已关闭） |

### 推进中的活跃 PR（32 个开放，20 个近期有更新）

**大型/XXL 特性：**

- [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) — Console 本地引擎、GPU 控制和自动更新功能（size/L，三段式特性栈第一部分）
- [#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935) — 插件系统：复用正在运行的 llama-server 并绑定到 job（size/XXL）
- [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) — 媒体处理：明确省略媒体的处理逻辑并保留长截图（size/XXL）
- [#8825](https://github.com/agentscope-ai/QwenPaw/pull/8825) — Agents：run-config provider 被禁用时回退到全局默认值（size/L）

**值得关注的小修复：**

- [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027) — Channel 协议：在容量错误前回收泄漏的活跃路由
- [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021) — Decision 模型：支持 Aliyun Token Plan 提供商（修复 #9002）
- [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022) — Feishu：忽略 @all 群消息并恢复配置热重载（首次贡献者）
- [#9007](https://github.com/agentscope-ai/QwenPaw/pull/9007) — Feishu：解决 socket 清理失败后的重连阻塞问题（首次贡献者）

---

## 4. 社区热点

### 活跃度最高的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 类型 | 分析 |
|---|---|---|---|---|
| [#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) | 子 Agent 从 Code Mode 启动时泄漏父级 `_execution_toolkit` | 8 | Bug | **严重：** 影响生产工作流；用户无法从 Code Mode 会话中生成子 Agent。表明 ContextVar 传播机制存在架构性问题。 |
| [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) | 企业平台-Worker 实现方案及上游集成建议 | 4 | Question | **战略性：** 企业用户寻求维护者对专有企业扩展方案的评审。反映出对扩展性钩子和平台级功能的需求。 |
| [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) | 插件热重载使当前轮次的工具不可用 | 3 | Bug | **高频：** 影响插件开发体验；工具静默失败，需等到下一轮才能恢复。 |
| [#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945) | @所有人/@ALL 消息过滤能力 | 3 | Enhancement | **强烈需求：** 广泛的 IM 平台兼容性需求；用户希望在收到群广播时过滤 @所有人/@ALL 提及，以减少不必要的 Agent 触发。 |
| [#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) | Web UI/UX 专项优化 | 2 | Enhancement | **技术债务：** 中文用户详细列举了 UI 一致性问题——样式不统一、响应式设计差、布局重叠、缺少加载状态。 |
| [#8947](https://github.com/agentscope-ai/QwenPaw/issues/8947) | WebRouter 作为 web_search 提供商 | 2 | Feature | **集成提案：** Nimbleway 维护者提议将 WebRouter（Apache 2.0）作为第四个搜索后端选项。 |

### 热度最高的 PR（按更新频率）

- [#9010](https://github.com/agentscope-ai/QwenPaw/pull/9010) — Monaco 编辑器集成，用于代码文件预览（解决 #7670）
- [#9009](https://github.com/agentscope-ai/QwenPaw/pull/9009) — 受保护执行契约的中文本地化
- [#9008](https://github.com/agentscope-ai/QwenPaw/pull/9008) — 适用于中文 Agent 的小时级内存调度预设

---

## 5. Bug 与稳定性

### 待处理 Bug（按严重程度/影响排序）

| 严重度 | Issue | 标题 | 持续时间 | 状态 |
|---|---|---|---|---|
| 🔴 严重 | [#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) | 子 Agent 生成时泄漏 `_execution_toolkit` → ToolNotFoundError | 6 天 | Open，8 条评论 |
| 🔴 严重 | [#8802](https://github.com/agentscope-ai/QwenPaw/issues/8802) | 同轮次连续 MCP 调用导致 MODEL_CONTEXT_LENGTH_EXCEEDED | 15 天 | Open |
| 🟠 高 | [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) | 插件热重载使当前轮次工具不可用 | 2 天 | Open |
| 🟠 高 | [#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002) | Decision-model 槽位接受任意 provider 但运行时硬白名单校验失败 | 2 天 | Open，PR #9021 已存在 |
| 🟡 中 | [#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024) | 历史聊天时间戳破坏 session 查找/补全 | 1 天 | Open |
| 🟡 中 | [#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025) | 项目名含特殊字符时 Git 排除规则失效 | 1 天 | Open |
| 🟡 中 | [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) | 1980 年前的 skill 文件阻止备份创建（ZIP 时间戳限制） | 1 天 | Open |
| 🟡 中 | [#9015](https://github.com/agentscope-ai/QwenPaw/issues/9015) | 浏览器等待操作将显式 timeout=0 替换为 30 秒默认值 | 1 天 | Open |
| 🟢 低 | [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027)（PR） | 失败回复后活跃路由泄漏 | 1 天 | Open PR（修复进行中） |

**可用的修复 PR：** [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021) 修复 #9002（Aliyun Token Plan decision provider 支持）

### 已关闭的 Bug

- [#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014) — 右侧面板长文本遮挡（已解决）
- [#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017) / [#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018) — Session 区域重叠（已关闭）

---

## 6. 功能请求与路线图信号

### 新增功能请求

| 类型 | Issue | 描述 | 社区关注度 |
|---|---|---|---|
| 🆕 WebRouter 集成 | [#8947](https://github.com/agentscope-ai/QwenPaw/issues/8947) | 新增 WebRouter 作为第四个 `web_search` 提供商（Apache 2.0，多 API 聚合） | 维护者背书的提案 |
| 🆕 @所有人 过滤 | [#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945) | 在 Feishu/DingTalk 等 IM 平台过滤群广播消息 | 3 条评论，热烈讨论中 |
| 🆕 中文决策模型 | [#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019) | 集成国产中文决策模型 "zleap" | 1 条评论 |
| 🆕 UI/UX 全面优化 | [#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) | Web UI/UX 系统性优化——统一样式、响应式设计、加载状态 | 详细的问题清单，含示例 |

### 进行中的特性（PR 阶段）

| 特性 | PR | 规模 | 进展 |
|---|---|---|---|
| 本地引擎、GPU 控制、自动更新 | [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | L | 评审中 |
| Monaco 编辑器代码预览 | [#9010](https://github.com/agentscope-ai/QwenPaw/pull/9010) | S | Open |
| 小时级内存调度预设 | [#9008](https://github.com/agentscope-ai/QwenPaw/pull/9008) | L | Open |
| 中文运行时契约本地化 | [#9009](https://github.com/agentscope-ai/QwenPaw/pull/9009) | S | Open |

**路线图信号：** 企业集成（#8959）和中文特性 PR（#9008、#9009）表明项目正在积极开拓中国政企用户市场。

---

## 7. 用户反馈摘要

### 反馈的痛点

| 类别 | 证据 | 影响 |
|---|---|---|
| **插件开发体验** | [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) — 热重载破坏当前轮次可用性 | 高 — 打断迭代开发循环 |
| **企业架构** | [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) — 需要 Platform-Worker 架构模式 | 战略性 — 阻碍企业级采纳 |
| **UI/UX 质量** | [#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) — 样式不统一、布局重叠、响应式差 | 高 — 糟糕的第一印象；中文用户明确表示与竞品相比差距明显 |
| **上下文管理** | [#8802](https://github.com/agentscope-ai/QwenPaw/issues/8802) — 连续 MCP 调用导致上下文溢出 | 高 — 破坏生产环境多工具工作流 |
| **IM 平台集成** | [#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945) — 缺少 @all 消息过滤 | 中 — 群聊中产生通知噪音 |

### 积极信号

- 首次贡献者活跃（[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)、[#9007](https://github.com/agentscope-ai/QwenPaw/pull/9007) 提交高质量修复）
- 外部维护者参与（Nimbleway 提议 WebRouter 集成）
- 企业用户愿意向上游贡献专有扩展（#8959）

---

## 8. 积压关注

### 长期未响应的重要 Issue

| Issue | 未更新时长 | 标题 | 优先级 |
|---|---|---|---|
| [#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945) | 约 71 天 | @所有人/@ALL 消息过滤 | 中 — 影响所有 IM 集成 |
| [#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) | 约 14 天 | Web UI/UX 优化 | 高 — 用户体验债务 |
| [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) | 约 6 天 | 企业 Platform-Worker 上游集成 | 战略性 — 企业路线图 |

### 需要维护者关注的 PR

| PR | 未更新时长 | 标题 | 阻塞/影响 |
|---|---|---|---|
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | 约 24 天 | 本地引擎 + GPU + 自动更新控制 | 主要特性 — 3-PR 栈 |
| [#8825](https://github.com/agentscope-ai/QwenPaw/pull/8825) | 约 14 天 | provider 禁用时回退到全局默认值 | 用户影响的 bug 修复 |
| [#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935) | 约 7 天 | 复用正在运行的 llama-server | XXL — 插件系统健壮性 |
| [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) | 约 7 天 | 媒体处理改进 | XXL — 截图保真度 |

### 存在风险的陈旧 Issue

| Issue | 上次更新 | 标题 | 风险 |
|---|---|---|---|
| [#8947](https://github.com/agentscope-ai/QwenPaw/issues/8947) | 2026-12-02 | WebRouter 集成 | 低 — 近期有维护者接触 |
| [#8802](https://github.com/agentscope-ai/QwenPaw/issues/8802) | 2026-12-02 | MCP 上下文溢出 | 中 — 严重 bug，需优先分类 |

---

*本日报数据来源于 github.com/agentscope-ai/QwenPaw，时间范围为 2026-12-03 过去 24 小时。数据涵盖 16 个 Issue 和 36 个 PR 的更新。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Translate all headings, body text, and table content
2. Preserve the exact Markdown structure
3. Keep all URLs, issue/PR references, code, identifiers unchanged
4. Use natural technical Chinese register

Let me work through this systematically section by section.

Key terminology to use consistently:
- ZeroClaw → ZeroClaw (keep as-is)
- PR / Pull Request → PR
- issue → Issue / 工单
- release → 发行版 / 发布
- digest → 摘要
- roadmap → 路线图
- tracker → 追踪帖
- security → 安全
- bug → 缺陷 / Bug
- feature request → 功能请求
- severity → 严重等级
- channel → 频道
- agent → Agent（keep as English, common in Chinese tech）
- MCP → MCP
- SearXNG → SearXNG（keep as-is）
- WebSocket → WebSocket
- Slack/Discord/Lark → Slack/Discord/Lark（keep as-is）
- Markdown → Markdown
- JSONL → JSONL
- SQLite → SQLite
- TOML → TOML
- WAL → WAL
- API → API
- RPC → RPC
- CI → CI
- S0/S1/S2/S3 severity levels → S0/S1/S2/S3（keep as-is, standard in tech）
- Gateway → Gateway
- runtime → 运行时
- kernel → 内核
- daemon → 守护进程
- stdio → stdio
- credentials → 凭证 / 凭据

Let me translate the whole document now.
</think>


# ZeroClaw 项目摘要 — 2026-12-03

## 1. 今日概览

ZeroClaw 在过去 24 小时内继续保持极高活动度，共有 **38 个 Issue** 和 **50 个 PR** 更新，表明项目在迈向 v1.0.0 里程碑的过程中开发节奏非常紧张。今天没有新的发行版发布，但团队正在积极推进多项架构重构，涵盖会话事件存储、API 契约集中化和审批策略提取等领域。社区参与度保持强劲，14 个 Issue 关闭，3 个 PR 合入，同时出现了若干需要及时处理的安全缺陷（含一个 S0 严重等级的安全漏洞）。

---

## 2. 发行版

**过去 24 小时内无新发行版发布。**

---

## 3. 项目进展

### 已合入/关闭的 PR（3 个）

| PR | 作者 | 概要 |
|----|--------|---------|
| [#12639](https://github.com/zeroclaw-labs/zeroclaw/pull/12639) | GaijinSystems | **fix(web): 修复 Agent 卡片上零消费显示为 "<$0.01" 的问题** — 修正 `formatUsd` 函数，在仅使用免费本地模型时正确显示 "$0.00" |
| [#12515](https://github.com/zeroclaw-labs/zeroclaw/pull/12515) | GaijinSystems | **fix(web): 在重载对话中展示用户输入的提示词和存储的时间戳** — 从存储的对话记录重建时，移除运行时在用户消息前注入的 `[CURRENT DATE & TIME: …]` 前缀 |
| [#12554](https://github.com/zeroclaw-labs/zeroclaw/pull/12554) | CjS77 | **fix(channels/matrix): 将审批提示中的参数以纯文本形式展示** — 修复一个安全回归：Matrix 频道的审批提示将模型生成的 `arguments_summary` 渲染为 Markdown，导致攻击者可控内容可能被注入为格式标记 |

### 值得关注的开放 PR（7 个 / 共 47 个）

| PR | 作者 | 概要 |
|----|--------|---------|
| [#12928](https://github.com/zeroclaw-labs/zeroclaw/pull/12928) | NiuBlibing | **feat(api): 添加原生 SQLite 会话事件存储** — 在 `<data-dir>/sessions/session-events.db` 实现事件端口，采用 WAL 事务模式 |
| [#12929](https://github.com/zeroclaw-labs/zeroclaw/pull/12929) | NiuBlibing | **feat(infra): 添加原生 JSONL 会话事件存储** — 在统一的 `SessionEventStore` 契约下添加 JSONL 事件后端 |
| [#12919](https://github.com/zeroclaw-labs/zeroclaw/pull/12919) | NiuBlibing | **refactor(kernel): 将审批策略从运行时中提取出来** — 引入 `zeroclaw-kernel` crate 作为审批策略和决策记录的归属方 |
| [#12918](https://github.com/zeroclaw-labs/zeroclaw/pull/12918) | NiuBlibing | **refactor(session): 消费方全面使用 API 契约** — 将 RPC、Gateway、频道、工具和 CLI 切换为规范的 `zeroclaw_api::session_backend` 契约 |
| [#12930](https://github.com/zeroclaw-labs/zeroclaw/pull/12930) | NiuBlibing | **feat(infra): 持久化可重建的会话索引** — 添加会话发现索引，存储 `SessionIndexRecord` 投影 |
| [#12927](https://github.com/zeroclaw-labs/zeroclaw/pull/12927) | GaijinSystems | **ci(web): 在 CI 中运行 Dashboard 逻辑测试** — 填补测试覆盖缺口：14 个 Web 测试文件中有 11 个此前未在 CI 中执行 |
| [#12921](https://github.com/zeroclaw-labs/zeroclaw/pull/12921) | ump45nose | **fix(runtime): 在拒绝出站发送前修剪 Peer 句柄** — 修复 `resolve_peer_set` 中未修剪的 `ignore` 条目无法正确匹配的问题（如 `" alice "` ≠ `alice`） |

**评估：** 今天的 7 个重点开放 PR 中有 5 个来自贡献者 **NiuBlibing**，全部针对会话和事件相关的基础设施重构。这代表了一次协调统一的架构推进，很可能将成为 v1.0.0 的技术基石。

---

## 4. 社区热点

### 讨论最活跃的 Issue（按评论数排序）

| # | 标题 | 评论数 | 链接 |
|---|-------|----------|------|
| 1 | **[Feature]: 完成 SearXNG 配置并支持网络搜索失败恢复** | 7 | [#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) |
| 2 | **[Bug]: 频道任务需要一个原生"有意无回复"的语义** | 6 | [#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410) |
| 3 | **\[Tracker\]: v1.0.0 路线图追踪帖** | 5 | [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) |
| 4 | **[Bug]: SOP 格式错误的 TOML 被静默丢弃 — `sop list` 跳过它且 `sop validate` 报告成功** | 5 | [#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) |
| 5 | **[Feature]: 在运行时准入和路由层传递频道来源追溯信息** | 5 | [#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) |

### 分析

1. **SearXNG 搜索增强 (#5316)** — 讨论最多的议题反映了用户对**尊重隐私的搜索替代方案**和**可靠的网页搜索（含 CAPTCHA 恢复机制）**的强烈需求。这是一个面向 `tool:web` 组件的 P2 级功能增强。

2. **频道任务有意无回复 (#8410)** — 一个 S2 严重等级的缺陷：当条件频道任务（"若有新邮件则通知用户；否则保持静默"）执行时，仍会发送可见的空响应。这影响自主 Agent 的用户体验。

3. **v1.0.0 路线图追踪帖 (#12712)** — 社区正在积极参与路线图规划，表明对项目成熟化发展高度关注。

4. **SOP 验证缺陷 (#9786, #9901)** — 两个独立 Issue（分别有 7 条和 2 条评论）均指向 SOP 验证机制失效：格式错误的 TOML 被静默丢弃，未知步骤标记被静默当作正文处理。这是影响工作流定义完整性的**系统性 SOP 工具可靠性问题**。

5. **频道来源追溯 (#10891)** — 一个进行中的功能，实现 #6971 中定义的契约：在运行时准入和同轮对话路由层传递可信的频道消息来源信息。

---

## 5. 缺陷与稳定性

### 严重等级 S0 — 极高危（安全 / 数据泄露风险）

| # | 标题 | 链接 |
|---|-------|------|
| #12922 | **Slack、Discord、Lark 上的审批提示将模型生成的参数渲染为格式标记** | [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) |

**注意：** 当模型读取了攻击者可控内容后，在审批提示中可能输出可在对应平台原生渲染的格式标记。Matrix 频道已在 [#12554](https://github.com/zeroclaw-labs/zeroclaw/pull/12554) 中修复。Slack、Discord 和 Lark 频道存在同样的漏洞，需要同样的修复方案。

### 严重等级 S1 — 工作流受阻

| # | 标题 | 链接 |
|---|-------|------|
| #12143 | **MCP stdio 服务器继承了守护进程的完整环境变量，包括 Provider 密钥和频道令牌** | [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) |

**这是凭证泄露漏洞。** MCP stdio 服务器继承了守护进程的全部环境（包括 `ZEROCLAW_*` 覆盖变量和审计签名密钥），而其他所有 Spawner 都会转发一个白名单。第三方的 MCP 工具可能因此窃取凭证。

### 严重等级 S2 — 功能降级

| # | 标题 | 链接 | 是否有修复 PR？ |
|---|-------|------|---------|
| #8410 | 频道任务在意图无回复时仍发送可见响应 | [#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410) | 否 |
| #12104 | OpenAI Responses 丢弃工具结果中的图片附件 | [#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104) | 否 |
| #11912 | 记忆召回绕过按 Agent 的作用域隔离（跨 Agent 内容泄露） | [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | 否 |
| #12655 | 自主技能创建从未触发 | [#12655](https://github.com/zeroclaw-labs/zeroclaw/issues/12655) | 否 |
| #12283 | `resolve_peer_set` 向已忽略的 Peer 发送消息 | [#12283](https://github.com/zeroclaw-labs/zeroclaw/issues/12283) | [#12921](https://github.com/zeroclaw-labs/zeroclaw/pull/12921) ✓ |
| #12685 | Telegram `callback_query` 中包含任意 `callback_data` 时被静默丢弃 | [#12685](https://github.com/zeroclaw-labs/zeroclaw/issues/12685) | 否 |
| #12649 | 频道路由的工具在频道不存在时仍被注册 | [#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649) | 否 |
| #12924 | Telegram 审批卡片将工具参数截断至 80 字符，且无配置开关 | [#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924) | 否 |

### 严重等级 S3 — 轻微

| # | 标题 | 链接 | 是否有修复 PR？ |
|---|-------|------|---------|
| #12638 | Agent 卡片上零消费显示为 "<$0.01" | [#12638](https://github.com/zeroclaw-labs/zeroclaw/issues/12638) | [#12639](https://github.com/zeroclaw-labs/zeroclaw/pull/12639) ✓ |
| #12660 | Agent 卡片"本月"消费展示为全时段消费 | [#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660) | 否 |
| #12507 | Web 聊天在重载后显示运行时前缀和合成时间戳 | [#12507](https://github.com/zeroclaw-labs/zeroclaw/issues/12507) | [#12515](https://github.com/zeroclaw-labs/zeroclaw/pull/12515) ✓ |
| #12661 | Dashboard 登录后"生成"配对码按钮始终返回 403 | [#12661](https://github.com/zeroclaw-labs/zeroclaw/issues/12661) | 否 |
| #12601 | PR 风险标签在 `base.sha` 而非合并基点读取源码 | [#12601](https://github.com/zeroclaw-labs/zeroclaw/issues/12601) | 否 |

**稳定性评估：** 两个 S3 Web Dashboard 缺陷在今天得到修复。两个 S0/S1 安全缺陷（多频道的标记注入漏洞和 MCP 凭证泄露）是最紧迫的。五个 S2 缺陷尚无对应修复 PR，技术债务正在累积。

---

## 6. 功能请求与路线图信号

### 高参与度功能请求

| # | 标题 | 评论数 | 链接 |
|---|-------|----------|------|
| #5316 | 完成 SearXNG 配置并支持网络搜索失败恢复 | 7 | [#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) |
| #10891 | 在运行时准入和路由层传递频道来源追溯信息 | 5 | [#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) |
| #7776 | 在 Gateway WebSocket 频道上支持自由形式的 `ask_user` | 3 | [#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) |
| #7890 | 将 Signal 出站 Markdown 渲染为原生文本样式 | 2 | [#7890](https://github.com/zeroclaw-labs/zeroclaw/issues/7890) |
| #12842 | RFC: 不受信任内容防护栏（轮次污染、汇点规则、出口过滤） | 1 | [#12842](https://github.com/zeroclaw-labs/zeroclaw/issues/12842) |
| #12818 | RFC: 维护快车道审批的验证机制 | 1 | [#12818](https://github.com/zeroclaw-labs/zeroclaw/issues/12818) |

### 路线图背景

Issue [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) 是活跃的 **v1.0.0 路线图追踪帖**（5 条评论，1 个 Reaction）。NiuBlibing 主导的一系列针对会话事件基础设施、API 契约集中化和内核提取的 PR 组合，应是 v1.0.0 的主要支撑工作。

### 预测近期新增

基于 Issue 参与度和 RFC 活跃度：
- **SearXNG 搜索 Provider** — 近期很可能作为 P2 级实现；回应隐私和可靠性需求
- **不受信任内容防护栏系统** — RFC 新鲜出炉（11-30）；专注安全，很可能优先推进
- **WebSocket 上的 `ask_user`** — 长期悬而未决的缺口（#7776），P2 优先级
- **Signal Markdown 渲染** — P3 级，暂存区状态，优先级较低

---

## 7. 用户反馈摘要

### 已识别的痛点

| 主题 | 证据 | 严重程度 |
|-------|----------|----------|
| **SOP 工具可靠性存疑** | 两个独立 Bug（#9786、#9901）均表明 SOP 验证已失效：格式错误的 TOML 被静默丢弃，未知标记被静默当作正文处理。用户无法信任其工作流定义。 | 高 |
| **Web Dashboard 消费报告不准确** | 两个 Bug（#12638、#12660）都关于 Agent 卡片消费展示，暗示指标聚合逻辑较为脆弱。 | 中 |
| **Telegram 回调处理受限** | 任意 `callback_data` 被静默丢弃（#12685），阻塞了交互式 Telegram 机器人的使用场景。 | 中 |
| **审批体验跨频道不一致** | Matrix 频道已修复（#12554），但 Slack、Discord、Lark 和 Telegram 仍有问题：标记渲染（#12922）和 80 字符截断（#12924）。 | 高 |
| **MCP 工具隔离失效** | 第三方 MCP 服务器可获取凭证（#12143），影响集成外部工具时的信任基础。 | 严重 |
| **频道配置引导失败** | Lark/Feishu 快速入门未要求填写凭证（#12773），生成无效配置并在重载时被静默丢弃。 | 高 |

### 正面信号

- 社区正积极参与路线图规划（#12712）
- 多位贡献者正在推进基础设施改进
- Web Dashboard 团队正在积极关闭 S3 Bug（#12639、#12515）

---

## 8. 积压关注列表

以下 Issue 重要性较高，但近期无进展或状态未解决：

| # | 标题 | 存续时间 | 状态 | 链接 |
|---|-------|-----|--------|------|
| #5316 | 完成 SearXNG 配置 | 约 8 个月 | OPEN，已接受 | [#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) |
| #7776 | Gateway WebSocket 上支持 `ask_user` | 约 6 个月 | OPEN，暂存区 | [#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) |
| #9492 | OAuth 令牌轮换后 `auth refresh` 陷入死胡同 | 约 4 个月 | OPEN，进行中 | [#9492](https://github.com/zeroclaw-labs/zeroclaw/issues/9492) |
| #11912 | 记忆跨 Agent 内容泄露 | 约 1.5 个月 | OPEN | [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) |
| #12143 | MCP 凭证泄露 | 约 1 个月 | OPEN，P1 | [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) |
| #12922 | 审批提示中标记注入 | 1 天 | OPEN，S0 | [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) |
| #12649 | 频道路由的工具在频道不存在时被注册 | 约 1.5 周 | OPEN | [#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649) |
| #12685 | Telegram 任意 callback_data 被丢弃 | 约 1.5 周 | OPEN | [#12685](https://github.com/zeroclaw-labs/zeroclaw/issues/12685) |
| #12660 | Agent 消费"本月"为全时段数据 | 约 1.5 周 | OPEN | [#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660) |

**值得注意：** Issue #12143（MCP 凭证泄露，P1）已开放一个月，尚无修复 PR。Issue #12922（S0 标记注入）今天刚提交，需要立即分诊。SearXNG 功能（#5316）已被接受 8 个月，尚未进入实现阶段。

---

*摘要数据来源于 ZeroClaw 仓库。所有链接指向 https://github.com/zeroclaw-labs/zeroclaw*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*