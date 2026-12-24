# OpenClaw 生态日报 2026-12-24

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-24 02:54 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Use natural technical Chinese register
4. Keep all URLs, numbers, code references, version tags, usernames etc. as-is
5. Keep issue/PR references and their link text as-is

Let me translate this carefully, section by section.

Let me work through this:

# OpenClaw Project Digest — 2026-12-24
→ OpenClaw 项目动态 — 2026-12-24

## 1. Today's Overview
→ 1. 今日概览

OpenClaw enters 2026-12-24 with extremely high activity: **500 issues** and **500 pull requests** were updated in the last 24 hours, with 176 PRs merged or closed and 2 new releases shipped.
→ OpenClaw 于 2026-12-24 进入今日工作，活跃度极高：过去 24 小时内有 **500 个 issue** 和 **500 个 pull request** 发生更新，其中 176 个 PR 已合并或关闭，并发布了 2 个新版本。

The project shows a healthy pipeline of contributions — contributors are actively landing fixes and features — but the issue backlog remains large, with 376 open/active issues.
→ 项目贡献管道运转良好——贡献者们正在积极地提交修复和新功能——但 issue 积压量仍然很大，当前有 376 个 open/active 状态的问题。


Notable today: several P0/P1 regressions surfaced around plugin loading performance and memory management, and a pair of new releases (v2026.12.19 stable + v2026.12.21-beta.2) landed with rollback safety improvements.
→ 今日值得注意：围绕插件加载性能和内存管理出现了若干 P0/P1 级回归问题，同时发布了两个新版本（v2026.12.19 稳定版 + v2026.12.21-beta.2），均包含回滚安全性的改进。

The community is actively engaging across bugs, UX friction, and new feature proposals.
→ 社区在缺陷修复、用户体验摩擦和新功能提案方面都非常活跃。

## 2. Releases
→ 2. 版本发布

### v2026.12.21-beta.2 — openclaw 2026.12.21-beta.2
### v2026.12.21-beta.2 — openclaw 2026.12.21-beta.2

**Key change:** If a failed upgrade rolls back after importing older chats, users can still read those chats on the previous version and keep them when retrying.
→ **关键变更：** 如果升级失败后在回滚过程中导入了较旧的聊天记录，用户仍可在上一版本中阅读这些聊天，并在重试时保留它们。

Related to [#230341](https://github.com/openclaw/openclaw/issues/230341) (thanks @daniel-lxs and @RomneyDa).
→ 相关 issue：[#230341](https://github.com/openclaw/openclaw/issues/230341)（感谢 @daniel-lxs 和 @RomneyDa）。

Automatic update cleanup and `openclaw update cleanup` now also handle this scenario.
→ 自动更新清理和 `openclaw update cleanup` 命令现在也能处理这一场景。

**URL:** https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.2
→ **链接：** https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.2

### v2026.12.19 — openclaw 2026.12.19 (stable)
### v2026.12.19 — openclaw 2026.12.19（稳定版）

**Stats:** 295 commits · 273 pull requests · 98 contributors
→ **数据：** 295 次提交 · 273 个 pull request · 98 位贡献者

A significant stable release with broad changes across the codebase.
→ 这是一个重要的稳定版本，涵盖整个代码库的广泛变更。

See full release notes at https://docs.openclaw.ai/releases/2026-12-19.
→ 完整发布说明请见 https://docs.openclaw.ai/releases/2026-12-19。

**URL:** https://github.com/openclaw/openclaw/releases/tag/v2026.12.19
→ **链接：** https://github.com/openclaw/openclaw/releases/tag/v2026.12.19

## 3. Project Progress
## 3. 项目进展

### Notable Merged / Closed PRs Today
→ 今日值得关注的已合并/已关闭 PR

| PR | Author | Summary | Area |
|----|--------|---------|------|
| [#231703](https://github.com/openclaw/openclaw/pull/231703) | @vincentkoc | Fix: wait for failure events before reloading chat | `app: web-ui` |
| [#231698](https://github.com/openclaw/openclaw/pull/231698) | @daniel-lxs | Fix: keep long pastes in place when replacing text in a chat draft | `app: web-ui` |
| [#231699](https://github.com/openclaw/openclaw/pull/231699) | @vyctorbrzezowski | Fix test: wait for blank tool call error before reopening chat | `app: web-ui` |
| [#228499](https://github.com/openclaw/openclaw/pull/228499) | @mushuiyu886 | Fix UI: reconcile durable draft baseline for dictation commits | `app: web-ui` |

### Open PRs Advancing Today (High Impact)
→ 今日推进中的 Open PR（高影响力）

| PR | Author | Summary | Impact |
|----|--------|---------|--------|
| [#230408](https://github.com/openclaw/openclaw/pull/230408) | @SunnyShu0925 | fix(models): point model-setup recovery at real controls when no provider connected | UX friction |
| [#231278](https://github.com/openclaw/openclaw/pull/231278) | @roboclaw-bot | fix: don't lose a finished command's result when its turn fails to start | Message loss |
| [#231444](https://github.com/openclaw/openclaw/pull/231444) | @daniel-lxs | feat: find related chats across languages with local embeddings in Labs | UX friction |
| [#231651](https://github.com/openclaw/openclaw/pull/231651) | @hannesrudolph | feat(knowledge): keep all-time chat learning caught up | Knowledge plugin |
| [#231503](https://github.com/openclaw/openclaw/pull/231503) | @Patrick-Erichsen | feat: show install card instead of letting agent auto-install plugins/skills | Security |
| [#231128](https://github.com/openclaw/openclaw/pull/231128) | @vyctorbrzezowski | fix: wait for a free Claude CLI session instead of failing the turn | Availability |
| [#231702](https://github.com/openclaw/openclaw/pull/231702) | @daniel-lxs | fix: speed up Gateway restarts with saved chats | UX friction |
| [#231697](https://github.com/openclaw/openclaw/pull/231697) | @daniel-lxs | fix(codex): reduce input tokens in chats with large MCP catalogs | UX friction |
| [#231639](https://github.com/openclaw/openclaw/pull/231639) | @stealthybear | fix(android): stop showing queued messages as failed | `app: android` |
| [#229935](https://github.com/openclaw/openclaw/pull/229935) | @zhangguiping-xydt | fix(buzz): isolate room archive and restore without dropping other room replies | Session state / message loss |
| [#222786](https://github.com/openclaw/openclaw/pull/222786) | @daniel-lxs | feat: keep chatting while a request runs in background | Feature ✨ showcase |

## 4. Community Hot Topics
## 4. 社区热点话题

### Most Active Issues (by comment count)
→ 评论最多的 Issue（按评论数排序）

| Issue | Title | Comments | Key Theme |
|-------|-------|----------|-----------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads scan full transcript before applying model-context limits | 39 | **P1 · Performance** — 231,865-event Telegram session incurs 19–25-second reads |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | Reduce Gateway startup memory on constrained ARM64 hosts | 36 | **P2 · Memory** — OOM before first model response on 1 GiB cgroup |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | Prompt-cache: five ways a persistent session rewrites its prefix (21.3M cache-write tokens measured) | 29 | **P2 · Cache inefficiency** — severe token waste on prefix rewriting |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update keeps Gateway stopped ~19 min during activating while host is idle | 28 | **P2 · UX friction** — downtime grows each release |
| [#157989](https://github.com/openclaw/openclaw/issues/157989) | Plugin source capture rewrites ~1.1–1.4 GB per CLI command and ~6.5 GB per Gateway start | 26 | **P1 · SSD wear** — byte-copy + SHA-256-hash of every plugin file per invocation |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads during agent runs recopy every package and dependency (2.5–11.7 s stalls) | 19 | **P1 · Performance regression** — synchronous main-thread plugin copy per agent run |

### Underlying Needs Revealed by Hot Topics
→ 热点话题揭示的深层需求

- **Persistent performance degradation**: Multiple issues (#157989, #211588, #181662) point to a pattern where plugin loading and Gateway startup have gotten progressively worse across recent releases, suggesting the plugin subsystem needs a caching/reuse architectural fix.
→ **持续的性能退化**：多个 issue（#157989、#211588、#181662）指向一个趋势——插件加载和 Gateway 启动在近几个版本中持续恶化，暗示插件子系统需要在缓存/复用层面做架构改进。

- **Large-session scalability**: Users with high-volume or long-lived sessions (Telegram, high-frequency agents) are hitting hard performance walls around context reading and prompt caching — the project needs to address O(n) full-transcript scans.
→ **大会话扩展性**：高频或长生命周期会话用户（Telegram、高频 agent）正在遭遇上下文读取和提示缓存的性能瓶颈——项目需要解决全量 transcript O(n) 扫描的问题。

- **Resource efficiency on constrained environments**: ARM64 IoT/edge hosts with limited RAM are a real deployment target; startup memory needs to be bounded.
→ **受限环境下的资源效率**：ARM64 IoT/边缘设备这类内存受限的部署场景是真实的用户场景，启动时的内存占用需要得到控制。

## 5. Bugs & Stability
## 5. 缺陷与稳定性

### P0 — Release Blockers / Critical
→ P0 — 发布阻断 / 严重级别

| Issue | Title | Severity | Status | Fix PR? |
|-------|-------|----------|--------|---------|
| [#214616](https://github.com/openclaw/openclaw/issues/214616) | Gateway self-kills on WAL sidecar identity mismatch; checkpoint zeroes three pages | P0 · crash-loop · data-loss | OPEN | No |
| [#167072](https://github.com/openclaw/openclaw/issues/167072) | Logged-out Tailscale node (NeedsLogin) aborts Gateway startup, restart-loops | P0 · crash-loop | OPEN | No |
| [#229458](https://github.com/openclaw/openclaw/issues/229458) | Onboarding: cancelling setup before model connected leaves partial config; rerun never offers onboarding | P0 · UX release blocker | OPEN | No |

### P1 — High Priority Bugs
→ P1 — 高优先级缺陷

| Issue | Title | Severity | Fix PR? |
|-------|-------|----------|---------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads scan full transcript (19–25 s) | P1 · UX friction | No |
| [#157989](https://github.com/openclaw/openclaw/issues/157989) | Plugin source capture writes 1.1–1.4 GB per CLI command, 6.5 GB per Gateway start | P1 · other | No |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads during agent runs recopy every package (2.5–11.7 s stalls) | P1 · crash-loop | No |
| [#125764](https://github.com/openclaw/openclaw/issues/125764) | Telegram adapter dead-letters outbound sends after single network failure attempt | P1 · message-loss | No |
| [#228360](https://github.com/openclaw/openclaw/issues/228360) | Claude CLI returns HTTP 400 third-party usage on 2026.12.15–16 | P1 · regression · auth-provider | No |
| [#185578](https://github.com/openclaw/openclaw/issues/185578) | Gateway heap floor only ratchets up — ~25 MiB/h until V8 cap aborts | P1 · crash-loop | **Closed** (2026-12-23) |

**Notable closed fix today:** Issue [#185578](https://github.com/openclaw/openclaw/issues/185578) (heap floor memory leak) was closed on 2026-12-23 — the fix appears to be included in recent releases.
→ **今日值得注意的已关闭修复：** Issue [#185578]（堆内存下限泄漏）已于 2026-12-23 关闭——相关修复似乎已包含在近期的版本中。

### P2 — Medium Priority Bugs
→ P2 — 中优先级缺陷

Key P2s include:
→ 主要 P2 问题包括：

- [#181662](https://github.com/openclaw/openclaw/issues/181662) — npm update ~19 min Gateway downtime during `activating`
→ [#181662](https://github.com/openclaw/openclaw/issues/181662) — npm update 在 `activating` 阶段导致 Gateway 停机约 19 分钟
- [#194285](https://github.com/openclaw/openclaw/issues/194285) — Control UI session list takes 4–10 s (sessions.list materializes all 10,000 rows)
→ [#194285](https://github.com/openclaw/openclaw/issues/194285) — Control UI 会话列表加载需要 4–10 秒（sessions.list 将全部 10,000 行数据物化）
- [#203484](https://github.com/openclaw/openclaw/issues/203484) — Telegram-channel completion delivery fails because session's stored `to` is its own session key
→ [#203484](https://github.com/openclaw/openclaw/issues/203484) — Telegram 频道的 completion 投递失败，原因是会话存储的 `to` 为自身的 session key
- [#231110](https://github.com/openclaw/openclaw/issues/231110) — Android Tailscale gateway entry stays disconnected for hours after restart
→ [#231110](https://github.com/openclaw/openclaw/issues/231110) — Android 重启后 Tailscale 网关入口保持断开状态长达数小时

## 6. Feature Requests & Roadmap Signals
## 6. 功能请求与路线图信号

### High-Signal Feature Requests (by engagement)
→ 高关注度功能请求（按参与度排序）

| Issue | Title | Theme | Signals |
|-------|-------|-------|---------|
| [#223244](https://github.com/openclaw/openclaw/issues/223244) | Show managed node runtime precedence in exact-tag update previews | UX · tool clarity | 7 👍 |
| [#216628](https://github.com/openclaw/openclaw/issues/216628) | A2A outbound message tool returns only a task id; peer reply never reaches sender | A2A protocol | 7 👍 |
| [#215404](https://github.com/openclaw/openclaw/issues/215404) | Identify which timer fired when a local model request times out | Observability | 7 👍 |
| [#202488](https://github.com/openclaw/openclaw/issues/202488) | Let agent ask for browser take-over from chat and resume when control released | UX · browser integration | 6 👍 |
| [#171201](https://github.com/openclaw/openclaw/issues/171201) | Tell plugins who resolved an approval (resolver identity on onResolution) | Security · plugin API | 6 👍 |

### Roadmap Signals from Open PRs
→ 从 Open PR 中看路线图信号

Several merged/in-flight PRs suggest active investment in:
→ 多个已合并和进行中的 PR 表明项目正在积极投入以下方向：

1. **Background task continuation** ([#222786](https://github.com/openclaw/openclaw/pull/222786) — ✨ showcase feature): Users can keep chatting while a request runs in the background — a major UX enhancement.
→ 1. **后台任务续接**（[#222786](https://github.com/openclaw/openclaw/pull/222786) — ✨ 展示性功能）：用户可以在请求运行于后台时继续聊天——这是一项重大的用户体验提升。

2. **Cross-language chat search** ([#231444](https://github.com/openclaw/openclaw/pull/231444)): Local embeddings in Labs enabling semantic search across languages — differentiates OpenClaw from commodity assistants.
→ 2. **跨语言聊天搜索**（[#231444](https://github.com/openclaw/openclaw/pull/231444)）：Labs 中的本地嵌入向量支持跨语言语义搜索——这使 OpenClaw 有别于通用型助手。

3. **Knowledge page versioning** ([#231471](https://github.com/openclaw/openclaw/pull/231471)): Restore earlier versions of Knowledge pages — addresses data recovery gaps.
→ 3. **知识页面版本控制**（[#231471](https://github.com/openclaw/openclaw/pull/231471)）：支持恢复知识页面的早期版本——填补了数据恢复层面的空白。

4. **Plugin install guardrail** ([#231503](https://github.com/openclaw/openclaw/pull/231503)): Show install card instead of auto-installing plugins/skills — security hardening for new-user experience.
→ 4. **插件安装安全护栏**（[#231503](https://github.com/openclaw/openclaw/pull/231503)）：显示安装确认卡片，而非自动安装插件/技能——为新用户体验加固安全防线。

5. **Claude CLI session pooling** ([#231128](https://github.com/openclaw/openclaw/pull/231128)): Wait for a free Claude CLI session instead of failing the turn — reduces user-facing errors under load.
→ 5. **Claude CLI 会话池化**（[#231128](https://github.com/openclaw/openclaw/pull/231128)）：等待空闲的 Claude CLI 会话，而非直接使 turn 失败——降低了高负载下的用户可见错误率。

## 7. User Feedback Summary
## 7. 用户反馈摘要

### Pain Points
→ 痛点

| Theme | Evidence | Severity |
|-------|----------|----------|
| **Plugin loading is painfully slow and wasteful** | #157989 (1.1–1.4 GB/CLI, 6.5 GB/Gateway start), #211588 (2.5–11.7 s stalls) | High — impacts all interactive use |
| **Memory unbounded on long-running Gateways** | #185578 (25 MiB/h leak, now closed), #192547 (OOM on ARM64) | High |
| **npm update downtime growing per release** | #181662 (~19 min on 2026.12.x) | High — degrading over time |
| **Telegram message loss under network failure** | #125764 — single attempt, silent dead-letter | High |
| **Control UI session list unusable at scale** | #194285 — 4–10 s load for 10,000 archived rows | Medium |
| **Onboarding leaves users in broken state** | #229458 — cancelled setup can't be retried | P0 UX blocker |
| **Mobile WebChat truncates long replies** | #225869 — `...(truncated)...` mid-sentence | Medium |

### Positive Signals
→ 正面信号

- **Rollback safety improving**: v2026.12.21-beta.2 addresses the failed-upgrade rollback scenario, acknowledging a real operational pain point.
→ **回滚安全性正在改善**：v2026.12.21-beta.2 解决了升级失败后的回滚场景问题，回应了真实的运维痛点。

- **Memory fix landed**: The heap floor leak (#185578) was closed, signaling responsiveness to a well-documented regression.
→ **内存泄漏修复已落地**：堆内存下限泄漏（#185578）已关闭，表明项目对有详尽记录的回归问题有所响应。

- **Background chat feature** ([#222786](https://github.com/openclaw/openclaw/pull/222786)) is in review as a showcase feature — users clearly want parallel task capability.
→ **后台聊天功能**（[#222786](https://github.com/openclaw/openclaw/pull/222786)）正在作为展示性功能接受评审——用户显然需要并行任务能力。

## 8. Backlog Watch
## 8. 待办积压关注

### Long-Unanswered Important Issues Needing Maintainer Attention
→ 需要维护者关注的长期待回复重要 Issue

| Issue | Title | Age | Comments | Risk |
|-------|-------|-----|----------|------|
| [#95506](https://github.com/openclaw/openclaw/issues/95506) | MCP runtimes duplicate stdio sessions for identical workspace/config | **~6 months** | 7 | Performance — multi-session MCP workloads are duplicating state |
| [#141156](https://github.com/openclaw/openclaw/issues/141156) | Workboard: expired claims still block all non-owner mutations | ~3.5 months | 7 | **Security** — expired-claim sweep missing from stable release |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | Prompt-cache: five ways session rewrites prefix (21.3M tokens) | ~3.5 months | 29 | **P2 but heavily commented** — cache inefficiency is a known pain point |
| [#125764](https://github.com/openclaw/openclaw/issues/125764) | Telegram adapter dead-letters after single network failure | ~4 months | 17 | Message loss — high-impact UX and reliability |
| [#157989](https://github.com/openclaw/openclaw/issues/157989) | Plugin source capture writes 1.1–1.4 GB per CLI command | ~3 months | 26 | SSD wear — P1 regression, no fix PR |
| [#171201](https://github.com/openclaw/openclaw/issues/171201) | Tell plugins who resolved an approval (resolver identity on onResolution) | ~2.5 months | 6 | Security API gap — needs product decision |
| [#194402](https://github.com/openclaw/openclaw/issues/194402) | Tool-call policy ctx: forward `toolOwnerPluginId` and `workspaceDir` | ~1.5 months | 7 | **Security** — policy matching by name only is a gap |

### Stale Issues Flagged for Triage
→ 标记待整理的过时 Issue

Many issues tagged `stale` with active discussion but no fix PR — notably:
→ 许多标记为 `stale` 的 issue 有活跃讨论但没有修复 PR——特别值得注意的有：

- [#194829](https://github.com/openclaw/openclaw/issues/194829) — Telegram transcript echoes fail conversation recording
→ [#194829](https://github.com/openclaw/openclaw/issues/194829) — Telegram 转录回显导致会话录制失败
- [#205354](https://github.com/openclaw/openclaw/issues/205354) — session corpus written as `.txt` but memory index reads `.md` (recallCount = 0)
→ [#205354](https://github.com/openclaw/openclaw/issues/205354) — 会话语料库以 `.txt` 写入，但记忆索引以 `.md` 读取（recallCount = 0）
- [#210995](https://github.com/openclaw/openclaw/issues/210995) — Gateway config hot-reload fails with Postgres state DB
→ [#210995](https://github.com/openclaw/openclaw/issues/210995) — Gateway 配置热重载在 Postgres 状态库下失败

---

*Digest generated from OpenClaw public GitHub data. All issue and PR links point to https://github.com/openclaw/openclaw.*
→ *本动态基于 OpenClaw 公开 GitHub 数据生成。所有 issue 和 PR 链接均指向 https://github.com/openclaw/openclaw。*

---

Now let me put together the complete translation.
</think>


# OpenClaw 项目动态 — 2026-12-24

## 1. 今日概览

OpenClaw 于 2026-12-24 进入今日工作，活跃度极高：过去 24 小时内有 **500 个 issue** 和 **500 个 pull request** 发生更新，其中 176 个 PR 已合并或关闭，并发布了 2 个新版本。

项目贡献管道运转良好——贡献者们正在积极地提交修复和新功能——但 issue 积压量仍然很大，当前有 376 个 open/active 状态的问题。今日值得注意：围绕插件加载性能和内存管理出现了若干 P0/P1 级回归问题，同时发布了两个新版本（v2026.12.19 稳定版 + v2026.12.21-beta.2），均包含回滚安全性的改进。社区在缺陷修复、用户体验摩擦和新功能提案方面都非常活跃。

---

## 2. 版本发布

### v2026.12.21-beta.2 — openclaw 2026.12.21-beta.2

**关键变更：** 如果升级失败后在回滚过程中导入了较旧的聊天记录，用户仍可在上一版本中阅读这些聊天，并在重试时保留它们。相关 issue：[#230341](https://github.com/openclaw/openclaw/issues/230341)（感谢 @daniel-lxs 和 @RomneyDa）。自动更新清理和 `openclaw update cleanup` 命令现在也能处理这一场景。

**链接：** https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.2

### v2026.12.19 — openclaw 2026.12.19（稳定版）

**数据：** 295 次提交 · 273 个 pull request · 98 位贡献者

这是一个重要的稳定版本，涵盖整个代码库的广泛变更。完整发布说明请见 https://docs.openclaw.ai/releases/2026-12-19。

**链接：** https://github.com/openclaw/openclaw/releases/tag/v2026.12.19

---

## 3. 项目进展

### 今日值得关注的已合并/已关闭 PR

| PR | 作者 | 摘要 | 领域 |
|----|--------|---------|------|
| [#231703](https://github.com/openclaw/openclaw/pull/231703) | @vincentkoc | 修复：在重载聊天前等待失败事件 | `app: web-ui` |
| [#231698](https://github.com/openclaw/openclaw/pull/231698) | @daniel-lxs | 修复：在替换聊天草稿中的文本时保留长粘贴内容 | `app: web-ui` |
| [#231699](https://github.com/openclaw/openclaw/pull/231699) | @vyctorbrzezowski | 修复测试：在重新打开聊天前等待空工具调用错误 | `app: web-ui` |
| [#228499](https://github.com/openclaw/openclaw/pull/228499) | @mushuiyu886 | 修复 UI：协调听写提交的持久化草稿基准 | `app: web-ui` |

### 今日推进中的 Open PR（高影响力）

| PR | 作者 | 摘要 | 影响 |
|----|--------|---------|--------|
| [#230408](https://github.com/openclaw/openclaw/pull/230408) | @SunnyShu0925 | fix(models)：未连接 provider 时将模型设置恢复指向真实控件 | 用户体验摩擦 |
| [#231278](https://github.com/openclaw/openclaw/pull/231278) | @roboclaw-bot | fix：命令执行完成后若其 turn 启动失败，不丢失命令结果 | 消息丢失 |
| [#231444](https://github.com/openclaw/openclaw/pull/231444) | @daniel-lxs | feat：在 Labs 中利用本地嵌入向量跨语言查找相关聊天 | 用户体验摩擦 |
| [#231651](https://github.com/openclaw/openclaw/pull/231651) | @hannesrudolph | feat(knowledge)：保持全量聊天学习的实时同步 | Knowledge 插件 |
| [#231503](https://github.com/openclaw/openclaw/pull/231503) | @Patrick-Erichsen | feat：显示安装卡片而非让 agent 自动安装插件/技能 | 安全 |
| [#231128](https://github.com/openclaw/openclaw/pull/231128) | @vyctorbrzezowski | fix：等待空闲的 Claude CLI 会话而非使 turn 失败 | 可用性 |
| [#231702](https://github.com/openclaw/openclaw/pull/231702) | @daniel-lxs | fix：通过已保存聊天加速 Gateway 重启 | 用户体验摩擦 |
| [#231697](https://github.com/openclaw/openclaw/pull/231697) | @daniel-lxs | fix(codex)：减少含大型 MCP 目录的聊天的输入 token 数 | 用户体验摩擦 |
| [#231639](https://github.com/openclaw/openclaw/pull/231639) | @stealthybear | fix(android)：停止将排队中的消息显示为失败 | `app: android` |
| [#229935](https://github.com/openclaw/openclaw/pull/229935) | @zhangguiping-xydt | fix(buzz)：隔离房间归档与恢复，不丢弃其他房间的回复 | 会话状态 / 消息丢失 |
| [#222786](https://github.com/openclaw/openclaw/pull/222786) | @daniel-lxs | feat：请求在后台运行时保持聊天响应 | 功能 ✨ 展示性功能 |

---

## 4. 社区热点话题

### 评论最多的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 核心主题 |
|-------|-------|----------|-----------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大会话上下文读取在应用模型上下文限制前会扫描完整 transcript | 39 | **P1 · 性能** — 231,865 条事件的 Telegram 会话导致 19–25 秒的读取耗时 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 降低 Gateway 在受限 ARM64 主机上的启动内存占用 | 36 | **P2 · 内存** — 在 1 GiB cgroup 中首次模型响应前即 OOM |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | 提示缓存：持久化会话重写其前缀的五种方式（测得 21.3M 缓存写入 token） | 29 | **P2 · 缓存低效** — 前缀重写导致严重 token 浪费 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update 在主机空闲时让 Gateway 在 `activating` 阶段停止约 19 分钟 | 28 | **P2 · 用户体验摩擦** — 停机时间随版本递增 |
| [#157989](https://github.com/openclaw/openclaw/issues/157989) | 插件源码抓取每次 CLI 命令写入约 1.1–1.4 GB，每次 Gateway 启动写入约 6.5 GB | 26 | **P1 · SSD 磨损** — 每次调用对每个插件文件做字节复制 + SHA-256 哈希 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Agent 运行期间加载插件会重新复制每个包和依赖（2.5–11.7 秒卡顿） | 19 | **P1 · 性能回归** — Agent 运行期间在主线程同步复制插件 |

### 热点话题揭示的深层需求

- **持续的性能退化**：多个 issue（#157989、#211588、#181662）指向一个趋势——插件加载和 Gateway 启动在近几个版本中持续恶化，暗示插件子系统需要在缓存/复用层面做架构改进。
- **大会话扩展性**：高频或长生命周期会话用户（Telegram、高频 agent）正在遭遇上下文读取和提示缓存的性能瓶颈——项目需要解决全量 transcript O(n) 扫描的问题。
- **受限环境下的资源效率**：ARM64 IoT/边缘设备这类内存受限的部署场景是真实的用户场景，启动时的内存占用需要得到控制。

---

## 5. 缺陷与稳定性

### P0 — 发布阻断 / 严重级别

| Issue | 标题 | 严重级别 | 状态 | 修复 PR？ |
|-------|-------|----------|--------|---------|
| [#214616](https://github.com/openclaw/openclaw/issues/214616) | Gateway 因 WAL sidecar 身份不匹配而自我终止；检查点清零三页数据 | P0 · crash-loop · 数据丢失 | OPEN | 无 |
| [#167072](https://github.com/openclaw/openclaw/issues/167072) | 已登出的 Tailscale 节点（NeedsLogin）导致 Gateway 启动中止并循环重启 | P0 · crash-loop | OPEN | 无 |
| [#229458](https://github.com/openclaw/openclaw/issues/229458) | Onboarding：模型连接前取消设置会留下不完整的配置；重新运行不提供 onboarding | P0 · UX 发布阻断 | OPEN | 无 |

### P1 — 高优先级缺陷

| Issue | 标题 | 严重级别 | 修复 PR？ |
|-------|-------|----------|---------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大会话上下文读取会扫描完整 transcript（19–25 秒） | P1 · 用户体验摩擦 | 无 |
| [#157989](https://github.com/openclaw/openclaw/issues/157989) | 插件源码抓取每次 CLI 命令写入 1.1–1.4 GB，每次 Gateway 启动写入 6.5 GB | P1 · 其他 | 无 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Agent 运行期间加载插件会重新复制每个包（2.5–11.7 秒卡顿） | P1 · crash-loop | 无 |
| [#125764](https://github.com/openclaw/openclaw/issues/125764) | Telegram 适配器在单次网络故障后即将出站消息死信化 | P1 · 消息丢失 | 无 |
| [#228360](https://github.com/openclaw/openclaw/issues/228360) | Claude CLI 在 2026.12.15–16 对第三方使用返回 HTTP 400 | P1 · 回归 · auth-provider | 无 |
| [#185578](https://github.com/openclaw/openclaw/issues/185578) | Gateway 堆内存下限只升不降——约 25 MiB/h 直到 V8 上限触发中止 | P1 · crash-loop | **已关闭**（2026-12-23） |

**今日值得注意的已关闭修复：** Issue [#185578](https://github.com/openclaw/openclaw/issues/185578)（堆内存下限泄漏）已于 2026-12-23 关闭——相关修复似乎已包含在近期的版本中。

### P2 — 中优先级缺陷

主要 P2 问题包括：
- [#181662](https://github.com/openclaw/openclaw/issues/181662) — npm update 在 `activating` 阶段导致 Gateway 停机约 19 分钟
- [#194285](https://github.com/openclaw/openclaw/issues/194285) — Control UI 会话列表加载需要 4–10 秒（sessions.list 将全部 10,000 行数据物化）
- [#203484](https://github.com/openclaw/openclaw/issues/203484) — Telegram 频道的 completion 投递失败，原因是会话存储的 `to` 为自身的 session key
- [#231110](https://github.com/openclaw/openclaw/issues/231110) — Android 重启后 Tailscale 网关入口保持断开状态长达数小时

---

## 6. 功能请求与路线图信号

### 高关注度功能请求（按参与度排序）

| Issue | 标题 | 主题 | 关注度 |
|-------|-------|-------|---------|
| [#223244](https://github.com/openclaw/openclaw/issues/223244) | 在精确版本更新预览中展示托管节点运行时优先级 | UX · 工具清晰度 | 7 👍 |
| [#216628](https://github.com/openclaw/openclaw/issues/216628) | A2A 出站消息工具仅返回 task id；对端回复无法到达发送方 | A2A 协议 | 7 👍 |
| [#215404](https://github.com/openclaw/openclaw/issues/215404) | 本地模型请求超时时标识哪个定时器触发了超时 | 可观测性 | 7 👍 |
| [#202488](https://github.com/openclaw/openclaw/issues/202488) | 允许 agent 从聊天中请求接管浏览器并在控制权释放时恢复 | UX · 浏览器集成 | 6 👍 |
| [#171201](https://github.com/openclaw/openclaw/issues/171201) | 告知插件谁解析了审批（在 onResolution 上传递 resolver 身份） | 安全 · 插件 API | 6 👍 |

### 从 Open PR 中看路线图信号

多个已合并和进行中的 PR 表明项目正在积极投入以下方向：

1. **后台任务续接**（[#222786](https://github.com/openclaw/openclaw/pull/222786) — ✨ 展示性功能）：用户可以在请求运行于后台时继续聊天——这是一项重大的用户体验提升。
2. **跨语言聊天搜索**（[#231444](https://github.com/openclaw/openclaw/pull/231444

---

## 横向生态对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the content while preserving the Markdown structure, tables, code, and technical terms. Let me translate this carefully, maintaining the technical register of a Chinese developer newsletter.

Let me go through the document section by section.

Key things to remember:
- Keep project names, repository slugs, version tags, issue numbers as-is
- Preserve all Markdown formatting
- Use natural technical Chinese
- Preserve URLs and code spans
- Tables must be preserved exactly

Let me translate:
</think>


# 跨项目对比报告：AI Agent 与个人 AI 助手生态系统

*截至 2026-12-24 — 基于公开 GitHub 活动数据*

---

## 1. 生态系统概览

个人 AI 助手与 Agent 开源生态系统正处于高速增长、格局分散的阶段。对四个活跃项目的调查显示：**一个项目处于休眠状态，两个处于激进功能扩展模式，另外两个则在处理重大版本发布后的稳定性债务**。在整个生态系统中，大家正在向一组共同的难题收敛——插件加载性能、长运行会话下的内存管理、跨渠道消息可靠性，以及面向用户的授权审批模型——但各项目采用了不同的架构理念，且处于不同的成熟阶段。发布节奏正在加速：四个项目中有两个在过去 48 小时内发布了版本。然而，激进的 PR 管道与缺陷修复吞吐量之间的差距，是一个系统性风险，决策者应密切关注。

---

## 2. 活动量对比

| 指标 | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|------|----------|-------------|----------|---------|----------|
| **Issue 更新（24h）** | **500** | **50** | 0 | **26** | **26** |
| Issue 开放/活跃 | 376 | 50 | — | 19 | 22 |
| Issue 已关闭（24h）** | 124 | 0 | — | 7 | 4 |
| **PR 更新（24h）** | **500** | **50** | 0 | **46** | **50** |
| PR 开放 | 324 | 40 | — | 27 | 42 |
| PR 已合并/关闭（24h）** | **176** | 10 | — | 19 | 8 |
| **新版本发布（48h）** | **2** | **2** | 0 | 0 | 0 |
| **版本重要程度** | Beta + stable | 重大版本（v1.1.0） | — | — | — |
| 版本统计 | 295 commits, 273 PRs, 98 contributors | ~9,880 commits, ~2,250 PRs, 850+ contributors | — | — | — |
| **关键缺陷（P0–S0）** | 3 | 0 | — | 0 | 2 |
| 高优先级缺陷（P1–S1）** | 6 | 0 | — | 2 | 3 |
| **预估健康评分** | 🟡 中高 | 🟢 高 | ⚫ 不活跃 | 🟡 中高 | 🟡 中高 |

> **健康评分方法论：** PR 关闭率、发布节奏、关键缺陷数量和 CI 状态综合加权。🟢 = 活跃度高且关键债务低。🟡 = 活跃但背负显著修复债务或存在回归。⚫ = 无活动。

**主要观察：**
- **OpenClaw** 和 **ZeroClaw** 的 PR/Issue 绝对数量最高，但 OpenClaw 的关闭率（500 个更新中有 176 个合并/关闭）表明其维护吞吐量更优。
- **Hermes Agent** 贡献者规模最大（850+），且刚刚发布了里程碑版本，是社区成熟度最高的项目。
- **IronClaw** 实际上处于不活跃状态，在确认前应视为无人维护。
- **QwenPaw** 缺陷修复率最高（19 个 PR 关闭 vs. 7 个 Issue 关闭），表明响应能力较强。

---

## 3. OpenClaw 的定位

### 相比竞品的优势

| 维度 | OpenClaw 的定位 |
|------|----------------|
| **缺陷响应速度** | 3 个 P0 缺陷开放但积极分诊中；24h 内合并 176 个 PR，表明吞吐量强劲 |
| **发布质量** | Beta/stable 双轨并行，最新版本内置回滚安全保障改进 |
| **社区参与深度** | 性能相关 Issue 平均 20–39 条评论（竞品仅 3–8 条）—— 技术讨论更深入 |
| **功能完备性** | 功能覆盖面最广：后台聊天、跨语言向量检索、插件安装防护、Claude CLI 会话池化 |
| **回归问题意识** | 堆内存下限泄漏（#185578）在文档化时间窗口内关闭；npm update 停机时间在各版本间有追踪记录 |

### 技术路线差异

| 方面 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|------|----------|-------------|---------|----------|
| **主要平台** | 网关中心化，CLI 优先 | 桌面端优先 | 多渠道，API 中心化 | 运行时中心化，守护进程优先 |
| **插件模型** | 自动安装 + PR 防护栏（#231503）| Bundle 迁移（D7b）| MCP + workspace tools | 通过 RPC 的插件 webhook |
| **会话模型** | 后台任务续接 | ACP 启动切换 | 结构化消息传递 | 异步 sessions_message |
| **记忆系统** | 全时聊天学习（#231651）| 知识页版本管理 | 带门控的自动记忆召回 | 向量/混合召回（PostgreSQL）|
| **发布理念** | Beta/stable 双轨 | 主版本号递增 | 增量稳定版 | v0.9.x 预发布版 |

### 社区规模对比

- **Hermes Agent**：~850+ 贡献者（遥遥领先，v1.1.0 发布）
- **OpenClaw**：~98 贡献者（v2026.12.19）
- **QwenPaw**：~50 贡献者（基于中等活动量估算）
- **ZeroClaw**：~20–30 贡献者（PR 量高但贡献者少）
- **IronClaw**：~5 贡献者（实际已不活跃）

OpenClaw 在贡献者数量上处于中游，但在 Issue 参与深度和发布频率上表现超出其体量。

---

## 4. 共同的技术聚焦领域

多个项目独立涌现出相同的需求，说明这些是真实的用户需求，也是整个生态系统共同面临的挑战：

### A. 插件 / 扩展加载性能

| 项目 | 具体问题 | 影响程度 |
|------|---------|---------|
| **OpenClaw** | 插件源码抓取每次 CLI 命令重写 1.1–1.4 GB，Gateway 启动时 6.5 GB（#157989）| SSD 寿命损耗，冷启动延迟 |
| **OpenClaw** | Agent 运行期间加载插件会重新复制每个包及其依赖（#211588）| 主线程卡顿 2.5–11.7 秒 |
| **OpenClaw** | npm update 导致 Gateway 在 `activating` 状态停止约 19 分钟（#181662）| 多版本渐进回归 |
| **ZeroClaw** | 桌面端插件在 Windows 上启动卡顿（#9272）| 已在近期 PR 中修复 |

**启示：** 整个生态系统的插件系统缺乏有效的缓存、去重和增量更新策略。这是一项架构层面的技术债务，四个活跃项目均存在。

### B. 长运行会话的内存与性能

| 项目 | 具体问题 | 影响程度 |
|------|---------|---------|
| **OpenClaw** | 大会话上下文读取在应用限制前扫描完整对话记录（#185111）| 含 231,865 条事件会话读取耗时 19–25 秒 |
| **OpenClaw** | Gateway 堆内存下限每小时上升约 25 MiB（#185578，已关闭）| 长时间运行后 V8 内存上限触发中止 |
| **OpenClaw** | Prompt 缓存：会话前缀有五种重写方式，测量到浪费的缓存写入令牌达 21.3M（#143017）| 缓存效率低下 |
| **ZeroClaw** | 会话记录重写时并发写入者导致行丢失（#13620）| S0 数据丢失 |
| **ZeroClaw** | 渠道轮次重新预填充整段对话——前缀缓存分歧（#13549）| 令牌浪费和延迟 |
| **QwenPaw** | 记忆写入模型每约 100ms 轮询一次 `/api/models`（#9256）| 无限加载 |

**启示：** 无界内存增长、O(n) 对话记录扫描、缓存失效效率低下——这些是普遍现象。每个项目都在独立地重新发现这些扩展性问题。

### C. 跨渠道可靠性与消息完整性

| 项目 | 具体问题 | 渠道 |
|------|---------|------|
| **OpenClaw** | Telegram 适配器单次网络故障后死信（#125764）| Telegram |
| **QwenPaw** | 微信轮询在 bot token 过期后持续循环——约 25 req/s 洪泛（#9368）| 微信 |
| **QwenPaw** | 后台任务通知指向错误会话，创建新聊天（#9412）| 全渠道 |
| **ZeroClaw** | 渠道启动时截断会话记录，覆盖追加的消息（#12279）| 全渠道 |
| **Hermes Agent** | Windows 桌面端无法通过 SSH 连接 Linux（#174927）| SSH |

**启示：** 多渠道部署暴露了状态管理和消息传递语义方面的缺陷，这些在单渠道使用场景下不会暴露。网络分区下的可靠性是一个普遍弱点。

### D. 审批 / 授权模型

| 项目 | 功能 | 实现方式 |
|------|------|---------|
| **OpenClaw** | 插件自动安装防护（#231503）| UI 确认卡片 |
| **OpenClaw** | 通知插件是谁做出了审批决定（#171201）| 钩子上传递决策者身份 |
| **Hermes Agent** | 审批提示将模型参数渲染为可执行标记（#12922，ZeroClaw 侧）| 安全顾虑 |
| **Hermes Agent** | 状态栏静默接受对管理员管理的审批的修改（#174366）| UI 反馈缺失 |
| **ZeroClaw** | 跨 Profile 的有界委托工作区工具执行（#13627）| 策略边界修复 |
| **ZeroClaw** | RPC 中稳定的拒绝原因标识符（#11289）| 授权可审计性 |

**启示：** 授权模型正从简单的开关式演进为细粒度、可审计、支持插件感知的新一代授权系统。这是整个生态系统中最成熟的共同演进方向。

### E. 跨语言与国际化

| 项目 | 功能 |
|------|------|
| **OpenClaw** | 跨语言查找相关聊天记录，使用本地向量（#231444）|
| **QwenPaw** | 按自身令牌系数估算 CJK 上下文（#9455）—— 今日已修复 |

**启示：** 国际部署正在推动 CJK 令牌估算准确性和跨语言语义搜索成为具体的产品需求，而非锦上添花的功能。

---

## 5. 差异化分析

### OpenClaw

- **目标用户：** 希望自托管个人 AI 助手、注重网关管理和 CLI 交互的高级用户和开发者
- **技术差异化：** 最先进的带防护栏的插件自动安装系统；后台聊天续接（#222786）是领先竞品的亮点功能；跨语言向量检索使其区别于同类产品
- **架构重点：** Stable/beta 双轨发布；回滚安全作为第一优先级；Claude CLI 会话池化保障高负载下的可用性
- **薄弱环节：** 插件加载在多版本间渐进性能回归；长会话下的内存管理问题尚未解决

### Hermes Agent

- **目标用户：** 桌面端优先用户；有自托管 Nous 实例需求的企业部署
- **技术差异化：** 贡献者社区最大（850+）；v1.1.0 "Marquee Release" 展示了成熟度和大众化功能；看板式任务管理集成
- **架构重点：** 桌面打包 + D7b 激活防护；更新交接至守护进程管理；跨平台支持（macOS/Windows/Linux/Android）
- **薄弱环节：** 发布后 P2 回归缺陷簇——更新工作流和多平台 SSH 连接问题

### QwenPaw

- **目标用户：** 多渠道运营商（微信、飞书/Lark、MCP 集成）；中文市场
- **技术差异化：** 内置多渠道路由；模型目录管理（252 个模型，31 个服务商）；结构化工具和媒体消息传递；SQLite 优先 + PostgreSQL 升级路径
- **架构重点：** 单体单进程设计；ACP（Agent Communication Protocol）为核心消息层；MCP 协议作为第一等公民
- **薄弱环节：** 记忆系统不可靠（召回丢失事实、存储错误答案）；MCP 连接状态管理问题；RESPONSE_SCOPE_LIMIT 路由驱逐缺陷影响长微信会话

### ZeroClaw

- **目标用户：** Rust 开发者；追求最小化、守护进程中心化运行的隐私优先用户
- **技术差异化：** Rust 运行时，目标是将各模块拆分为更小的 crate（#12697）；轮次前决策模型层 RFC（#13577）实现轻量级路由；Gemini 语音转语音代理作为语音渠道
- **架构重点：** 守护进程优先，CLI 经由守护进程路由；有界数值文件编辑无需重载；A2A 协议 + 流式 RFC（#11891）；ACP 生命周期加固
- **薄弱环节：** 连续两次 CI 安全扫描失败（14 个 RUSTSEC 告警）；2 个 S0 数据丢失缺陷；二进制大小逼近硬性限制 1% 上浮；AppImage Wayland 不兼容

### IronClaw

- **状态：** 休眠。报告期无任何活动。决策时视为无人维护。

---

## 6. 社区势能与成熟度

### 活跃度分级

| 级别 | 项目 | 证据 |
|------|------|------|
| **🚀 快速迭代** | OpenClaw, ZeroClaw | 日均 PR 更新分别达 500 和 50 个；修复吞吐量大；OpenClaw 48h 内发布 2+ 版本 |
| **📈 稳定增长** | Hermes Agent | 850+ 贡献者；重大 v1.1.0 发布；发布后稳定化阶段；日均合并 10 个 PR |
| **🔧 活跃维护** | QwenPaw | 日均 46 个 PR 更新；缺陷关闭率极高（19/26）；无新版本发布但增量改进活跃 |
| **⚫ 不活跃** | IronClaw | 零活动；无分诊、无发布 |

### 速度指标

| 项目 | PR 关闭率（24h）| 缺陷修复比 | 发布节奏 | 趋势 |
|------|--------------------|---------------|-----------------|------------|
| **OpenClaw** | 35%（176/500）| 高 — 内存泄漏 #185578 已关闭 | 每周多个版本 | 📈 加速中 |
| **Hermes Agent** | 20%（10/50）| 中 — v1.1.0 后回归缺陷浮出水面 | 里程碑式 | 📈 发布后激增 |
| **QwenPaw** | 41%（19/46）| 极高 — 19 个修复 vs 7 个新缺陷 | 稳定增量 | ➡️ 平稳 |
| **ZeroClaw** | 16%（8/50）| 低 — 2 个 S0 缺陷开放，CI 失败 | 偶发（v0.9.x）| ⚠️ 债务累积 |

### 成熟度信号

- **OpenClaw** 和 **Hermes Agent** 显示出最清晰的成熟度信号：回滚机制、双轨发布、贡献者认可、系统化变更日志文档。
- **QwenPaw** 在运营规范方面表现出成熟度（缺陷修复率、结构化发布、稳定分支管理），尽管贡献者基数较小。
- **ZeroClaw** 架构上雄心勃勃，但运营层面不够成熟：CI 失败、S0 数据丢失缺陷开放、二进制大小策略未解决、Rust 依赖债务问题持续增长。

---

## 7. 趋势信号

以下信号从跨项目社区反馈中浮现，对 AI Agent 开发者评估此生态系统具有参考价值：

### A. "插件加载" 是全生态系统的性能瓶颈

四个活跃项目中有三个独立报告了插件加载是主要的性能回归因素。社区正在发出信号：需要在**架构层面**建立插件缓存、增量更新和去重机制——而非一次性的 bug 修复。在新项目中构建 AI Agent 的开发者应从第一天起就规划缓存层。

### B. 网络分区下的多渠道可靠性是普遍缺口

Telegram、微信、飞书、SSH 和 WebSocket 渠道在网络不稳定时都存在消息丢失、静默重试循环或会话损坏等问题。生态系统目前**没有**共享的断路器、幂等投递和死信队列语义模式。这代表了一个明确的市场空白，也是一个潜在的开放贡献机会。

### C. 授权模型正在向插件感知的新一代审批系统收敛

每个项目都在独立地构建以下方向：（1）插件安装时的用户确认；（2）审批钩子中传递决策者身份；（3）RPC 中可审计的拒绝原因；（4）跨 Profile 策略执行。**Agent 授权模型**正成为继工具和插件访问之后的下一个第一优先级需求。

### D. 长会话可扩展性是首要的生产级阻塞项

完整对话记录扫描、无界堆内存增长、前缀缓存分歧、19–25 秒读取延迟——这些都是同一根本原因的不同症状：**架构设计时针对的是短对话，现在正被拥有持久会话的重度用户进行压力测试**。这是贡献者最高影响力的工作领域。

### E. 国际部署正在驱动具体的产品需求

OpenClaw（跨语言聊天搜索）和 QwenPaw（CJK 令牌估算）都独立构建了非英语用例的功能。这表明**西方中心的默认假设正在被打破**，国际部署是一个真实的生产级需求，而非未来规划。

### F. 轮次前智能是一个新兴模式

OpenClaw 的 Claude CLI 会话池化和 ZeroClaw 的轮次前决策模型层（#13577）都指向同一个方向：**在主模型调用之前增加一个轻量级、快速决策层**。这一模式降低延迟、节省 token 成本、实现更智能的路由。在未来 6–12 个月内很可能成为生态系统的标准模式。

### G. 基于 Rust 的项目面临依赖债务风险

ZeroClaw 连续两次 CI 运行中暴露 14 个 RUSTSEC 告警，揭示了基于 Rust 的 Agent 运行时特有的风险：**传递依赖的漏洞积累速度超过了维护者的修复速度**，特别是在功能迭代快、核心团队小的情况下。

---

## 技术决策者建议

| 受众 | 建议 |
|------|------|
| **选择技术基础的开发者** | CLI 优先选 OpenClaw；桌面端优先选 Hermes Agent；中文市场多渠道部署选 QwenPaw；Rust 中心化隐私优先选 ZeroClaw |
| **寻求影响力的贡献者** | 插件缓存、多渠道投递可靠性和长会话内存管理是全生态系统中杠杆效应最高的领域 |
| **企业评估者** | Hermes Agent 贡献者基数最大、发布流程最成熟；OpenClaw 回滚和更新安全机制最强；两者均背负中等程度的回归风险 |
| **研究人员** | 轮次前决策模型、授权框架和跨语言 Agent 记忆均为活跃研究领域，在多个项目中有具体实现可供参照 |

---

*本报告基于 OpenClaw（openclaw/openclaw）、Hermes Agent（nousresearch/hermes-agent）、IronClaw（nearai/ironclaw）、QwenPaw（agentscope-ai/QwenPaw）和 ZeroClaw（zeroclaw-labs/zeroclaw）的公开 GitHub 活动数据生成，截至 2026-12-24。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. Let me carefully translate each section while maintaining the Markdown structure, tables, and formatting.

Key points to remember:
1. Output ONLY the translation, no preamble or explanation
2. Preserve Markdown structure exactly
3. Keep URLs, issue/PR numbers, version tags, etc. as-is
4. Use natural technical Chinese register
5. Translate everything including table content, list items, etc.

Let me go through section by section:

**Title:** Hermes Agent 项目动态 — 2026-12-24

**Section 1:** 今日概览

**Section 2:** 发版动态

**Section 3:** 项目进展

**Section 4:** 社区热点

**Section 5:** Bug 与稳定性

**Section 6:** 功能需求与路线图信号

**Section 7:** 用户反馈汇总

**Section 8:** 待处理队列

**Summary Metrics:** 汇总指标

Let me translate each part carefully with proper Chinese technical terminology.
</think>


# Hermes Agent 项目动态 — 2026-12-24

## 1. 今日概览

Hermes Agent 在 2026 年 12 月 24 日处于高活跃状态，昨日发布了里程碑式版本 **v1.1.0 "The Marquee Release"**（12 月 23 日）后，**过去 24 小时内有 50 个 Issue 和 50 个 PR 更新**。该版本带来了约 9,880 次提交、约 2,250 个合并的 PR，以及 850+ 位贡献者。发版后的活动显示社区参与热情高涨，涉及 Windows、macOS 和 Android 平台的活跃 Bug 报告，同时有 10 个 PR 已合并/关闭，40 个新 PR 已提交。项目维护节奏健康，但有几个 P2 级别的回归问题（SSH 连接、会话管理、更新流程）需要及时处理。

---

## 2. 发版动态

### v1.1.0 — "The Marquee Release"
**发布日期：** 2026 年 12 月 23 日  
**标签：** `v1.1.0` | Canary: `canary.20261223T203905Z-v1.1.0`

| 指标 | 数值 |
|--------|-------|
| 自 v1.0.0 以来的提交数 | ~9,880 |
| 合并的 PR 数 | ~2,250 |
| 变更文件数 | ~12,850 |
| 新增/删除行数 | ~993,000 / ~435,000 |
| 关闭的 Issue 数 | ~810 |
| 贡献者数 | 850+ |

**版本范围：** 这是确立 Hermes 在 "Olympus canary" 分支上的重要里程碑版本。可通过官方资源列表下载 macOS（Apple Silicon DMG）及其他平台版本。发版说明中未指定破坏性变更或迁移说明。

---

## 3. 项目进展

### 已合并/关闭的 PR（过去 24 小时共 10 个）

以下 PR 推动了项目进展：

| PR | 标题 | 类型 |
|----|-------|------|
| #175560 | fix(approval): Hermes asks before forced git checkout or mirror push | Bug 修复 |
| #175530 | fix(cron): hold a fire refused while gateway drains instead of failing it | Bug 修复 |
| #174990 | feat(update): switch compatible isolated Webapp listeners without draining | 功能 |
| #175543 | feat(sdk): add remote worker placement, WebSocket, redaction seams | 功能 |
| #127158 | fix(computer-use): expose deterministic state verification | Bug 修复 |
| #171846 | fix(terminal): read truncated output without rerunning the command | Bug 修复 |
| #174208 | feat(desktop,bundle-migration): enforce D7b bundle activation guards | 功能 |
| #172005 | feat(cli): keep partial results when unattended jobs run out of time | 功能 |
| #175559 | plugin-catalog: add web-omniroute (OmniRoute web search + extract) | 插件 |
| #175558 | fix(agent): strip versioned /interactions suffix in normalize_gemini_base_url | Bug 修复 |

**主要主题：**
- **审批与安全加固** (#175560) — 为破坏性 git 操作添加确认提示
- **Cron 稳定性** (#175530) — 防止网关更新时的虚假失败记录
- **插件生态扩展** — 新增三个目录条目：web-omniroute、pcplace、UnoRouter
- **桌面打包改进** — D7b 包激活守卫机制，确保更新更安全

---

## 4. 社区热点

### 互动最活跃的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 主题 |
|-------|-------|----------|--------|
| [#174459](https://github.com/NousResearch/hermes-agent/issues/174459) | RFC: approval-gated file organization as a core capability | 3 | 功能设计 |
| [#174366](https://github.com/NousResearch/hermes-agent/issues/174366) | Status bar silently accepts changes to admin-managed approvals.mode | 3 | UI Bug |
| [#174932](https://github.com/NousResearch/hermes-agent/issues/174932) | ChatSessionList 20s poll has no hidden-tab guard | 3 | 性能 |
| [#174927](https://github.com/NousResearch/hermes-agent/issues/174927) | Windows Desktop cannot connect to Linux over SSH | 3 | 连接性 |
| [#174565](https://github.com/NousResearch/hermes-agent/issues/174565) | Hermes Mobile on Android rejects login_id after sign-in | 3 | 认证回归 |

### 深层需求分析

1. **文件管理自主性** (#174459): 用户希望 Hermes 能够主动整理非结构化文件（Downloads、Drive 等），同时通过审批门控确保安全 — 这表明社区对在安全边界内主动执行任务的 Agent 能力有明确需求。

2. **策略执行可见性** (#174366): 管理员需要在设置被锁定时获得 UI 反馈，而非静默拒绝。

3. **资源使用效率** (#174932): ChatSessionList 轮询导致不必要的重复渲染 — 社区正在积极审视性能问题。

4. **跨平台可靠性** (#174927, #174565): Windows 和 Android 上出现多个 SSH/认证回归问题，表明平台特定的边缘场景需要系统性测试覆盖。

---

## 5. Bug 与稳定性

### P2 Bug（高优先级）

| Issue | 标题 | 平台 | 状态 |
|-------|-------|----------|--------|
| [#174366](https://github.com/NousResearch/hermes-agent/issues/174366) | Status bar silently accepts changes to admin-managed approvals.mode | Linux | Open |
| [#174932](https://github.com/NousResearch/hermes-agent/issues/174932) | ChatSessionList 20s poll causes unnecessary re-renders | Web | Open |
| [#174927](https://github.com/NousResearch/hermes-agent/issues/174927) | Windows Desktop cannot connect to Linux over SSH | Windows | Open |
| [#174565](https://github.com/NousResearch/hermes-agent/issues/174565) | Android rejects login_id after self-hosted Nous sign-in | Android | Open |
| [#170628](https://github.com/NousResearch/hermes-agent/issues/170628) | Desktop Routines page shows empty on remote connection | Desktop | Open |
| [#174323](https://github.com/NousResearch/hermes-agent/issues/174323) | Expired gateway session leaves client in silent retry loop | macOS | Open |
| [#175293](https://github.com/NousResearch/hermes-agent/issues/175293) | Desktop update on macOS: app stays closed | macOS | Open |
| [#175243](https://github.com/NousResearch/hermes-agent/issues/175243) | Update restarts gateway as bare child process (regression) | macOS | Open |
| [#175127](https://github.com/NousResearch/hermes-agent/issues/175127) | Successful update leaves 6.9 GB of never-pruned caches | Windows | Open |

### P3 Bug

| Issue | 标题 | 是否有修复 PR |
|-------|-------|---------|
| [#175333](https://github.com/NousResearch/hermes-agent/issues/175333) | Failing Nix Build of Hermes Desktop | 否 |
| [#175300](https://github.com/NousResearch/hermes-agent/issues/175300) | Security: node-tar high advisories in lockfiles | 否 |

### 已合并的重要修复
- [#175560](https://github.com/NousResearch/hermes-agent/pull/175560) — 为 `git checkout -f` 和 `git push --mirror` 添加审批确认提示
- [#175530](https://github.com/NousResearch/hermes-agent/pull/175530) — 修复网关更新期间的 Cron 任务虚假失败问题

**稳定性提示：** 今日报告了 9 个 P2 Bug，主要集中在 Desktop 和更新流程。目前大多数问题尚无修复 PR。macOS 更新流程有两个相关回归（#175293、#175243），很可能可以一并解决。

---

## 6. 功能需求与路线图信号

### 高互动功能请求

| Issue | 标题 | 👍 | 领域 |
|-------|-------|---|--------|
| [#174145](https://github.com/NousResearch/hermes-agent/issues/174145) | Stream live worker log in Desktop kanban running task view | 1 | Desktop |
| [#174309](https://github.com/NousResearch/hermes-agent/issues/174309) | Restore chat sidebar layout | 1 | Desktop UI |
| [#174450](https://github.com/NousResearch/hermes-agent/issues/174450) | Let cron jobs be filed under a Project | 0 | Cron/Projects |
| [#174197](https://github.com/NousResearch/hermes-agent/issues/174197) | Kanban auto-decomposer over-fragments single-owner requests | 0 | Kanban |
| [#174635](https://github.com/NousResearch/hermes-agent/issues/174635) | Make all keybind actions searchable in Ctrl+K palette | 0 | Desktop UX |

### 预测的下一版本候选功能

基于 Issue 量和 P3 紧急程度：

1. **Desktop UX 打磨** — Ctrl+K 快捷命令搜索（#174635）、标记已读（#174105）、归档后跳转到下一会话（#174636）、侧边栏会话列表（#174309）构成明显的 UI 改进需求集群。

2. **插件 SDK 增强** — #175701 请求为 Desktop 插件提供推送/事件 API；#175543（已合并）已支持远程 Worker 部署 — SDK 完善是当前活跃主题。

3. **Kanban 改进** — 自动分解器的粒度控制（#174197）和实时日志流（#174145）表明 Kanban 正在吸引更多高级用户，他们需要更精细的控制能力。

4. **语音/音频设置** — 语音聊天的麦克风选择和增益控制（#174310）、语音确认开关（#174898）表明语音交互正在成为增长用例。

---

## 7. 用户反馈汇总

### 痛点

| 主题 | 证据 |
|-------|----------|
| **更新流程问题频发** | 多条报告（#175293、#175243、#175127）涉及 macOS/Windows 更新后应用无法启动、缓存未清理（约 7 GB）、或网关以非托管子进程运行 |
| **跨平台 SSH 脆弱性** | Windows→Linux SSH 连接失败；Android 认证回归 |
| **会话过期处理** | 静默重试循环持续数小时，无登录提示（#174323） |
| **性能浪费** | 轮询缺乏隐藏标签页保护，导致 20 秒周期的不必要重渲染（#174932） |
| **策略执行不透明** | UI 接受但静默拒绝管理员锁定的设置（#174366） |

### 正面信号

| 主题 | 证据 |
|-------|----------|
| **核心能力成熟度** | v1.1.0 版本展示了大规模协作能力（~10K 提交、850+ 贡献者） |
| **插件生态健康发展** | 24 小时内新增 4 个目录条目（web-omniroute、pcplace、agent-pay-plugin、UnoRouter） |
| **安全改进落地** | 破坏性 git 操作的审批门控（#175560）受到好评 |

### 不满指标
- "terrible design decision" (#174488) — 无法最小化的更新弹窗
- "chat focused ui" 搭配 "many other things...just broken" (#174309) — Desktop 应用仍需整体打磨
- 多次"无法搜索"投诉，涉及文件预览、Kanban 日志、快捷操作

---

## 8. 待处理队列

### 需要维护者关注的 Issue（超过 3 天无响应）

| Issue | 存在时长 | 标题 | 优先级 | 风险 |
|-------|-----|-------|----------|------|
| [#170628](https://github.com/NousResearch/hermes-agent/issues/170628) | ~9 天 | Desktop Routines page empty on remote connection | P2 | 阻塞用户 |
| [#174323](https://github.com/NousResearch/hermes-agent/issues/174323) | ~3 天 | Expired session silent retry loop | P2 | 安全/可用性 |
| [#175300](https://github.com/NousResearch/hermes-agent/issues/175300) | ~1 天 | Security advisories in lockfiles | P3 | 供应链安全 |
| [#175333](https://github.com/NousResearch/hermes-agent/issues/175333) | ~1 天 | Nix build failing | P3 | Linux 打包 |

### 待审核的 PR

| PR | 存在时长 | 标题 | 优先级 |
|----|-----|-------|----------|
| [#127158](https://github.com/NousResearch/hermes-agent/pull/127158) | ~86 天 | fix(computer-use): expose deterministic state verification | P2 |
| [#171846](https://github.com/NousResearch/hermes-agent/pull/171846) | ~7 天 | fix(terminal): read truncated output | P2 |
| [#172005](https://github.com/NousResearch/hermes-agent/pull/172005) | ~7 天 | feat(cli): keep partial results when unattended | P3 |
| [#175422](https://github.com/NousResearch/hermes-agent/pull/175422) | ~1 天 | JS kernel prototype | P3 |
| [#175424](https://github.com/NousResearch/hermes-agent/pull/175424) | ~1 天 | fix(desktop): play audio/video from Docker | P2 |

### 长期待审 PR 预警
**#127158** 自 2026 年 9 月 29 日开放至今已约 86 天 — 这是一个 P2 级别的 computer-use 确定性状态验证修复。建议优先处理或予以关闭。

---

## 汇总指标

| 类别 | 数量 |
|----------|-------|
| 更新的 Issue（24 小时） | 50 |
| 更新的 PR（24 小时） | 50 |
| 合并/关闭的 PR（24 小时） | 10 |
| 新版本发布 | 2 |
| 报告的 P2 Bug | 9 |
| 报告的 P3 Bug | 5 |
| 功能请求 | 20+ |
| 新增插件目录条目 | 4 |

**健康评估：** 项目处于发版后高活跃阶段。强大的提交速度（v1.1.0）与 9 个未解决的 P2 回归问题形成对比，主要集中在 Desktop 更新流程和跨平台连接方面。插件生态扩展态势良好。维护者需要重点关注更新流程 Bug 以及长期搁置的 #127158 PR。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate all the content while preserving the Markdown structure, tables, and formatting. Let me carefully translate this following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve all Markdown structure exactly
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths as-is
5. Use natural technical Chinese register

Let me translate section by section:

Title: "QwenPaw Project Digest — 2026-12-24" → "QwenPaw 项目日报 — 2026-12-24"

Let me go through each section carefully:

**Section 1: Today's Overview**
High development velocity → 高开发活跃度
demonstrates → 表现出
updated in the past 24 hours → 过去24小时内更新
Core focus areas include → 核心关注领域包括
multi-channel reliability → 多渠道可靠性
MCP protocol support → MCP 协议支持
substantial PRs → 重要 PR
under review → 审核中
targeting core runtime hardening → 聚焦核心运行时加固
session messaging unification → 会话消息统一

**Section 2: Releases**
No new releases today → 今日无新版本发布
remains at version → 仍处于版本
with beta channel at → 测试版通道为

**Section 3: Project Progress**
Merged/Closed PRs Today → 今日合并/关闭的 PR
Open PRs Under Review → 正在审核的开放 PR

**Tables:**
I need to translate the titles but keep IDs, numbers, and technical terms as-is.

Let me translate carefully throughout...

For table headers:
- PR → PR
- Title → 标题
- Impact → 影响程度


- Size → 规模
- Significance → 重要性
- Topic → 主题
- Comments → 评论数
- Likelihood of Inclusion → 纳入可能性
- Progress → 进度

**Section 4: Community Hot Topics**
Most Active Issues → 最活跃的议题
PRs Attracting Discussion → 引发讨论的 PR

**Section 5: Bugs & Stability**
Critical Severity → 严重级别
High Severity → 高优先级
Medium Severity → 中等优先级
Low Severity / Already Fixed → 低优先级/已修复

I'll continue translating the remaining sections systematically, focusing on technical accuracy and maintaining the original structure.

The project shows robust health with significant progress. The team closed 19 PRs and addressed 7 critical issues in the past 24 hours. Key development areas include WeChat channel improvements, MCP client fixes, and architectural updates. Community engagement remains strong, with high interaction around theme extension architecture. Critical attention is needed for the RESPONSE_SCOPE_LIMIT route eviction bug to ensure system stability.
</think>


# QwenPaw 项目日报 — 2026-12-24

## 1. 今日概览

QwenPaw 在 12 月 24 日展现出高开发活跃度，过去 24 小时内共有 26 个 issue 和 46 个 PR 发生更新。项目关闭了 7 个 issue 和 19 个 PR，同时保持 19 个开放 issue 和 27 个开放 PR。核心工作集中在桌面端启动稳定性、多渠道可靠性（尤其是微信）以及 MCP 协议支持的扩展。社区围绕多智能体部署、自动记忆召回控制以及模型选择灵活性展开了积极的讨论。今日未发布新版本，但有多项重要 PR 正在审核中，涵盖核心运行时加固和会话消息统一等方向。

---

## 2. 版本发布

**今日无新版本发布。** 项目当前稳定版为 v2.3.1，测试版通道为 v2.3.1-beta.3。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 标题 | 影响程度 |
|----|------|----------|
| [#9272](https://github.com/agentscope-ai/QwenPaw/pull/9272) | fix(desktop): reduce plugin startup stalls and recover initial workspace requests on Windows | **高** — 修复 Windows 桌面端多插件启动时的无响应问题 |
| [#9449](https://github.com/agentscope-ai/QwenPaw/pull/9449) | fix(channels): prevent WeChat polling loops on expired bot tokens | **中** — 修复微信 errcode=-14 且缺少 `ret` 字段时的紧密轮询循环（约 25 req/s） |
| [#9451](https://github.com/agentscope-ai/QwenPaw/pull/9451) | fix(chat): preserve reading position and complete messages across history pages | **中** — 改进回复时滚动行为的用户体验 |
| [#9422](https://github.com/agentscope-ai/QwenPaw/pull/9422) | fix(mcp): wait for connecting clients and report startup failures | **中** — 修复打开工具与权限时 MCP GitHub 502/503 错误 |
| [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224) | fix(agents): bracket IPv6 hosts in the agent API base URL | **低** — 独立部署时 IPv6 绑定的 RFC 3986 兼容性 |
| [#9210](https://github.com/agentscope-ai/QwenPaw/pull/9210) | fix(providers): recognize STRATA prompt-only context overflow 400s | **中** — 支持 STRATA 上下文溢出错误的滚动恢复 |
| [#9278](https://github.com/agentscope-ai/QwenPaw/pull/9278) | fix(backup): abort when workspace staging writes fail | **中** — 防止备份期间静默丢失数据 |
| [#9325](https://github.com/agentscope-ai/QwenPaw/pull/9325) | fix(channels): honor thinking visibility for raw completed replies | **中** — SIP worker 的 `show_thinking=false` 可见性设置生效 |

### 正在审核的开放 PR

| PR | 标题 | 规模 | 重要性 |
|----|------|------|--------------|
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) | feat(runtime): unify session messaging, steering and execution control | XXXL | **架构级** — 跨控制台、渠道和后台任务的统一消息协调 |
| [#9398](https://github.com/agentscope-ai/QwenPaw/pull/9398) | fix(providers): refresh built-in model catalogs | XXXL | **数据层面** — 252 个模型，31 个 provider 分片，移除已停用模型 |
| [#9458](https://github.com/agentscope-ai/QwenPaw/pull/9458) | fix(core): harden ACP lifecycle, AST shell governance, and multimodal capability resolution | XXL | **安全性/稳定性** — 多个 v2.3.x 修复，不含基准测试逻辑 |
| [#9456](https://github.com/agentscope-ai/QwenPaw/pull/9456) | feat(app): honor session model override on harness-backed turns | L | **功能** — harness 回合时每个对话的模型选择生效 |
| [#9455](https://github.com/agentscope-ai/QwenPaw/pull/9455) | fix(agents): estimate CJK context at its own token factor | M | **准确性** — 修正 CJK token 估算（之前低估） |
| [#9454](https://github.com/agentscope-ai/QwenPaw/pull/9454) | feat(agents): select a configured model per spawned subagent | M | **功能** — 每个子智能体独立选择模型（关联 #4901） |
| [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) | feat(security): flag disguised text and remote payloads in skills | M | **安全性** — 检测零宽字符和脚本下载 |

---

## 4. 社区热点话题

### 最活跃的 Issue

**1. [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) — 面向插件的主题扩展点** *(24 条评论)*
- **话题：** 允许插件覆盖控制台主题系统中的语义标记
- **当前状态：** 用户可以自定义调色板，但插件只有一个可配置项（`colorPrimary`）
- **潜在需求：** 插件作者希望获得更深入的主题控制，而非单一主色调覆盖

**2. [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) — 多智能体部署使用反馈** *(8 条评论)*
- **话题：** 21 个平台问题 + 5 个文档问题，来自数月的多智能体协作使用经验
- **贡献者：** zsea2000 请求分类或拆分为子 issue
- **潜在需求：** 涵盖媒体/上下文处理、记忆和运维方面的生产部署反馈

**3. [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) — MCP GitHub 连接错误** *(6 条评论)*
- **话题：** MCP GitHub 客户端显示 "saved but not active yet (status=inactive)"，尽管尝试了多种方法
- **状态：** 修复 PR [#9422](https://github.com/agentscope-ai/QwenPaw/pull/9422) 已合并
- **潜在需求：** 可靠的 MCP 服务器连接状态管理

**4. [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) — 自动记忆召回的阈值与预算控制** *(5 条评论)*
- **话题：** 触发自动记忆搜索没有阈值；注入没有 token 预算；链接展开始终开启
- **影响说明：** 一个两个字符的确认词会注入约 14K 字符的不相关记忆内容
- **潜在需求：** 可控的、有预算限制的自动记忆检索

**5. [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) — 远程 WSS 握手 503** *(5 条评论，3 👍 — 已关闭)*
- **话题：** 移动端 Web App Relay WSS 在成功完成平台认证后返回 503
- **状态：** 已关闭（可能在最新版本中已修复）

### 引发讨论的 PR

- [#9454](https://github.com/agentscope-ai/QwenPaw/pull/9454) — 每个子智能体独立选择模型（解决 #4901）
- [#9455](https://github.com/agentscope-ai/QwenPaw/pull/9455) — CJK token 估算修正
- [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) — 技能中混淆文本的安全标记

---

## 5. Bug 与稳定性

### 严重级别

| Issue | 描述 | 状态 | 修复 PR |
|-------|------|------|---------|
| [#8814](https://github.com/agentscope-ai/QwenPaw/issues/8814) | RESPONSE_SCOPE_LIMIT：活跃的响应路由永不驱逐，微信渠道在 128 处崩溃 | 开放 | — |
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | 如果 `transcript_catalog.db` 存在孤立行（缺少对应 DB 文件），工作区完全失败 | 开放 | — |

### 高优先级

| Issue | 描述 | 状态 | 修复 PR |
|-------|------|------|---------|
| [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | 记忆写入模型选择器每约 100ms 轮询一次 `/api/models`，永不完成加载 | 开放 | — |
| [#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412) | 后台任务通知指向错误的会话，创建新对话，强制审批失效 | 开放 | — |

### 中等优先级

| Issue | 描述 | 状态 | 修复情况 |
|-------|------|------|----------|
| [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | 微信 errcode=-14 导致紧密轮询循环（约 25 req/s），日志泛滥 | **已关闭** | [#9449](https://github.com/agentscope-ai/QwenPaw/pull/9449) 已合并 |
| [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | MCP GitHub 客户端保存后显示 "inactive" | **已关闭** | [#9422](https://github.com/agentscope-ai/QwenPaw/pull/9422) 已合并 |
| [#9447](https://github.com/agentscope-ai/QwenPaw/issues/9447) | 控制台 cron 提醒报告成功但从未出现在对话中 | 开放 | — |
| [#9457](https://github.com/agentscope-ai/QwenPaw/issues/9457) | 限制次数的重复计划在夏令时期间丢失最后运行记录 | 开放 | — |
| [#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435) | 工具配置中可能暴露敏感字段（api_key） | 开放 | — |
| [#9426](https://github.com/agentscope-ai/QwenPaw/issues/9426) | MCP UI 原始图标显示问题 | 开放 | — |

### 低优先级/已修复

| Issue | 描述 | 状态 |
|-------|------|------|
| [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) | 远程 WSS 握手 503 UNAVAILABLE | **已关闭** |
| [#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184) | 分阶段工作器失败后备份仍显示成功 | **已关闭**（在 [#9278](https://github.com/agentscope-ai/QwenPaw/pull/9278) 中修复） |
| [#9209](https://github.com/agentscope-ai/QwenPaw/issues/9209) | STRATA 上下文溢出 400 未被识别为溢出 | **已关闭**（在 [#9210](https://github.com/agentscope-ai/QwenPaw/pull/9210) 中修复） |
| [#9218](https://github.com/agentscope-ai/QwenPaw/issues/9218) | 独立部署 Agent 工具使用 ::1 主机构建无效 API URL | **已关闭**（在 [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224) 中修复） |
| [#7841](https://github.com/agentscope-ai/QwenPaw/issues/7841) | 桌面端控制台 UI 在后端就绪前加载 | **已关闭** |

---

## 6. 功能请求与路线图信号

### 高社区关注度功能

| Issue | 请求 | 评论数 | 纳入可能性 |
|-------|------|--------|------------------------|
| [#4901](https://github.com/agentscope-ai/QwenPaw/issues/4901) | 为派生的子智能体选择每个任务的模型 | 4 | **高** — PR [#9454](https://github.com/agentscope-ai/QwenPaw/pull/9454) 正在审核 |
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | 面向插件的语义标记覆盖层（主题系统） | 24 | **中** — 讨论活跃 |
| [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) | 自动记忆召回的阈值与预算控制 | 5 | **中** — 记录了清晰的用户需求 |
| [#9440](https://github.com/agentscope-ai/QwenPaw/issues/9440) | 现代化 HTTP MCP 客户端支持 MRTR（多轮工具请求） | 3 | **中** — 协议合规性 |
| [#9374](https://github.com/agentscope-ai/QwenPaw/issues/9374) | 流式回复的可选平滑/节奏式文本显示 | 2 | **低至中** — 锦上添花的 UX |
| [#9459](https://github.com/agentscope-ai/QwenPaw/issues/9459) | 为飞书/Lark 渠道启用 `channel.text_merge.v1` | 1 | **低** — 插件功能对等 |

### 推进中的 PR 功能

| PR | 功能 | 规模 | 进展 |
|----|------|------|----------|
| [#9456](https://github.com/agentscope-ai/QwenPaw/pull/9456) | harness 回合的会话模型覆盖 | L | 开放 |
| [#9454](https://github.com/agentscope-ai/QwenPaw/pull/9454) | 每个派生子智能体的模型选择 | M | 开放 |
| [#9420](https://github.com/agentscope-ai/QwenPaw/pull/9420) | 将模型绑定到显式技能命令（单回合生效） | M | 开放 |
| [#9421](https://github.com/agentscope-ai/QwenPaw/pull/9421) | 用 `/history compact` 解释压缩决策 | M | 开放 |
| [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) | 标记技能中混淆的文本和远程载荷 | M | 开放 |
| [#9158](https://github.com/agentscope-ai/QwenPaw/pull/9158) | 在 DashScope 目录中添加 qwen4-max | S | 开放 |

---

## 7. 用户反馈摘要

### 痛点

1. **多智能体部署复杂性** ([#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401))
   - 用户报告经过数月生产环境多智能体使用后遇到 21 个平台问题
   - 具体关注：内联 base64 图片在历史中持久化、音频附件处理、无预算控制的记忆注入
   - 用户诉求：分类、已知问题引用和正确使用指南

2. **微信渠道可靠性** ([#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368))
   - 会话超时错误导致紧密轮询循环
   - 日志泛滥但不触发二维码重新认证
   - **状态：** 在 [#9449](https://github.com/agentscope-ai/QwenPaw/pull/9449) 中已修复

3. **模型配置问题** ([#2312](https://github.com/agentscope-ai/QwenPaw/issues/2312))
   - 配置国家超算互联网 API 后无法聊天
   - 国内用户社区对国产 API 集成的关注

4. **记忆系统用户体验** ([#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361))
   - 自动记忆搜索在每条用户消息时触发，无阈值限制
   - 召回内容无 token 预算
   - 用户需要精细控制检索参数

### 正面信号

- 桌面端 Windows 启动改进 ([#9272](https://github.com/agentscope-ai/QwenPaw/pull/9272)) 获得积极反响
- MCP 客户端连接修复 ([#9422](https://github.com/agentscope-ai/QwenPaw/pull/9422)) 解决了长期的 502/503 混淆问题
- CJK token 估算修复 ([#9455](https://github.com/agentscope-ai/QwenPaw/pull/9455)) 提升了亚洲语言用户的准确性

---

## 8. 待办事项关注

### 需要维护者关注的长期待回复 Issue（>7 天无响应）

| Issue | 存在时间 | 话题 | 优先级 |
|-------|----------|------|----------|
| [#8814](https://github.com/agentscope-ai/QwenPaw/issues/8814) | 约 35 天 | RESPONSE_SCOPE_LIMIT 路由永不驱逐，渠道在 128 处崩溃 | **高** |
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | 约 12 天 | 工作区在孤立转录目录行时失败 | **高** |
| [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | 约 10 天 | 记忆模型选择器无限轮询循环 | **高** |
| [#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412) | 约 2 天 | 后台通知指向错误会话 | **中** |
| [#9406](https://github.com/agentscope-ai/QwenPaw/issues/9406) | 约 3 天 | 云端签名 URL 参数在 redact_url 后续操作后泄漏路径 | **中** |
| [#9447](https://github.com/agentscope-ai/QwenPaw/issues/9447) | 约 1 天 | Cron 提醒报告成功但消息从未出现 | **中** |
| [#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435) | 约 2 天 | 工具配置中敏感字段暴露 | **中** |

### 需要审核的陈旧 PR

| PR | 存在时间 | 话题 | 状态 |
|----|----------|------|------|
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) | 约 9 天 | 跨组件统一会话消息 | 开放，审核中 |
| [#9398](https://github.com/agentscope-ai/QwenPaw/pull/9398) | 约 3 天 | 刷新模型目录（252 个模型） | 开放，审核中 |

---

## 汇总指标

| 指标 | 数值 |
|------|------|
| 过去 24 小时更新的 Issue | 26 |
| 过去 24 小时更新的 PR | 46 |
| 关闭的 Issue | 7 |
| 合并/关闭的 PR | 19 |
| 开放的 Issue | 19 |
| 开放的 PR | 27 |
| 新版本发布 | 0 |
| 开放的严重 Bug | 2 |
| 需要关注的高优先级 Issue | 5+ |

**项目健康评估：** QwenPaw 展现出健康的开发活力，Bug 修复周转强劲（尤其是微信渠道和 MCP 客户端问题）。正在审核中的重要 PR（#9286、#9398、#9458）表明管道中正在推进重大的架构和数据更新。社区参与度高，主题扩展架构收到 24 条评论，多智能体部署反馈讨论活跃。建议优先关注 RESPONSE_SCOPE_LIMIT 路由驱逐 Bug（#8814），该问题影响长期运行的部署。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate an English technical report about ZeroClaw project into Simplified Chinese. Let me translate this carefully, maintaining all the formatting, tables, links, and technical terms while converting to natural technical Chinese.

Let me go through section by section:

1. Title: "ZeroClaw Project Digest — 2026-12-24"
2. Overview section
3. Releases section
4. Project Progress section with tables
5. Community Hot Topics
6. Bugs & Stability
7. Feature Requests & Roadmap
8. User Feedback Summary
9. Backlog Watch

I need to:
- Preserve all markdown structure exactly
- Keep URLs, issue/PR numbers, project names, file paths, API identifiers in original form
- Use natural technical Chinese register
- Not add any preamble or explanation
- Not use markdown fences around the output

Let me translate this now:
</think>


# ZeroClaw 项目日报 — 2026-12-24

## 1. 今日概览

12 月 24 日，ZeroClaw 在单体仓库中保持了极高的开发活跃度，共 26 个 issue 更新（22 个 open，4 个 closed），50 个 PR 更新（42 个 open，8 个 merged/closed）。项目持续推进多个高风险架构计划——包括 A2A 流式传输 RFC、pre-turn 决策层、以及多渠道扩展——同时处理多个被评为 S0/S1 的数据丢失和稳定性 bug。两次 CI 安全 advisory 扫描因累计的 RUSTSEC 建议而失败，表明依赖维护存在压力。总体而言，项目活跃度健康，但在并发交付大型重构与关键 bug 修复的过程中风险偏高。

---

## 2. 版本发布

**今日无新版本发布。** 项目自 v0.9.1 里程碑（issue #11580 中提及，该 issue 本身指出了该版本的大小限制问题）以来尚未发布新版本。

---

## 3. 项目进展

### 今日合并 / 关闭的 PR

| PR | 标题 | 分类 |
|----|-------|----------|
| [#13584](https://github.com/zeroclaw-labs/zeroclaw/pull/13584) | feat(agent): give safe recovery guidance after interrupted model output | Agent / Runtime |

**PR #13584** 在服务器瞬态错误导致模型输出在中间 chunk 处中断时，提供保守的安全恢复指导。这可以防止盲目重放潜在的工具侧副作用，并给用户可操作的指导而非通用的"请重试"提示。风险：中；改动量：S。

### 进行中的活跃 PR

| PR | 标题 | 改动量 | 风险 | 亮点 |
|----|-------|------|------|---------|
| [#13046](https://github.com/zeroclaw-labs/zeroclaw/pull/13046) | refactor(messages): carry structured tools and media to protocol edges | XL | 高 | 统一附件引用与类型化工具/reasoning 重放 |
| [#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) | feat(webchat): ACP startup cutover, switch dashboard to /acp | XL | 高 | 遗留 `/ws/chat` → ACP 传输迁移 |
| [#13356](https://github.com/zeroclaw-labs/zeroclaw/pull/13356) | feat(daemon): apply bounded numeric file edits without a reload | L | 高 | 受控守护进程的配置文件热重载 |
| [#10430](https://github.com/zeroclaw-labs/zeroclaw/pull/10430) | feat(channels): Gemini speech-to-speech broker (PR1: daemon-side core) | XL | 高 | 通过 Gemini Live 新增语音渠道 |
| [#11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322) | feat(gateway): forward plugin webhooks to core over RPC | XL | 高 | 插件生态可扩展性 |
| [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) | feat(tools): add async sessions_message | XL | 高 | 带投递 ID 的持久化异步消息投递 |
| [#10768](https://github.com/zeroclaw-labs/zeroclaw/pull/10768) | feat(channels): add Sendblue iMessage/SMS channel | XL | 高 | 跨平台 iMessage 访问（非 Apple 主机） |
| [#11289](https://github.com/zeroclaw-labs/zeroclaw/pull/11289) | feat(rpc): stable denial reason identifiers and localized selector denials | XL | 高 | 授权稳定性方面的外部贡献者工作 |
| [#13607](https://github.com/zeroclaw-labs/zeroclaw/pull/13607) | feat(channels/lark): persist inbound attachments to workspace | L | 高 | 飞书/Lark 文件持久化到 `lark_files/` |
| [#13508](https://github.com/zeroclaw-labs/zeroclaw/pull/13508) | feat(wechat): add opt-in mid-turn steering for iLink | XL | 高 | 微信会话内转向能力 |
| [#13432](https://github.com/zeroclaw-labs/zeroclaw/pull/13432) | feat(cli): route Telegram and Slack listener toggles through daemon | XS | 高 | V4 守护进程集成渠道控制 |
| [#13627](https://github.com/zeroclaw-labs/zeroclaw/pull/13627) | fix(kernel): run cross-profile bounded delegate's workspace tools under target policy | XL | 高 | 委托工具执行的安全边界修复 |
| [#13623](https://github.com/zeroclaw-labs/zeroclaw/pull/13623) | fix(gateway): keep rows appended to WebSocket and RPC Chat sessions | XL | 高 | 并发会话写入防数据丢失 |
| [#13626](https://github.com/zeroclaw-labs/zeroclaw/pull/13626) | fix(gateway,web): hide Codex usage button off native Codex routes | S | — | UI 条件渲染修复 |

**要点：** 今日最高优先级的修复中有三个（#13627、#13623、#13626）处理了关键正确性和安全问题。#13046 中 XL 规模的 refactor 是进行中最具架构意义的变更，涉及所有协议边缘的消息处理重构。

---

## 4. 社区热点

### 讨论量最高的 Issue（按评论数）

| Issue | 标题 | 评论数 | 状态 | 主题 |
|-------|-------|----------|--------|-------|
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | [Tracker]: 将 zeroclaw-runtime 拆分为更小的 crate | 8 | open | 架构 / 路线图 |
| [#7431](https://github.com/zeroclaw-labs/zeroclaw/issues/7431) | [Feature]: 为自然语言路由添加 turn 前工具启发式提示 | 7 | open | Agent 智能 |
| [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) | x86_64 Linux 发布版二进制文件比 64 MiB 上限小约 0.7 MB | 6 | open | 发布工程 |
| [#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) | SOP: 格式错误的 SOP.toml 被静默丢弃 | 6 | closed | 配置健壮性 |
| [#8858](https://github.com/zeroclaw-labs/zeroclaw/issues/8858) | [Tracker]: 审计代码库中的 drift surface | 4 | open | 代码卫生 |
| [#10757](https://github.com/zeroclaw-labs/zeroclaw/issues/10757) | 区分 agent-browser 可用性探测超时和缺失 CLI 错误 | 4 | closed | 诊断 |
| [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | RFC: 添加可选的 turn 前决策模型层用于路由 | 2 | open | **新增 — agent 智能** |

### 深层需求分析

1. **运行时模块化（#12697）：** 社区正在积极协调将 `zeroclaw-runtime` 拆分为更小 crate 的重大架构变更。这个拥有 8 条评论的 epic tracker 表明贡献者对可维护性和发布表面卫生有强烈关注——这说明单体架构已成为扩展瓶颈。

2. **Pre-turn 智能（#7431、#13577）：** 两个独立但相关联的提案都旨在主 LLM 调用之前添加轻量级决策层。#7431 侧重于 `send_via` 的路由请求检测，而 #13577 提议通用的配置驱动决策模型。两者共同表明社区对**更智能、更快速的路由**有需求——将简单决策从主模型中卸载。

3. **发布工程压力（#11580）：** 二进制文件距硬性 64 MiB 限制仅剩 1% 的余量。这已成为发布门槛，需要对余量空间做出策略决策——反映出分发包大小与功能丰富度之间的张力。

4. **配置校验缺口（#9786）：** 关于静默丢弃格式错误 SOP.toml 的已关闭 issue 凸显了一个 DX 问题：配置格式错误时运营商没有任何反馈。修复（隐含在关闭中）可能已在今日合并的代码中落地。

---

## 5. Bug 与稳定性

### 严重 / 数据丢失（S0–S1）

| Issue | 标题 | 严重程度 | 修复 PR | 状态 |
|-------|-------|----------|--------|--------|
| [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) | 会话 transcript 重写会丢失另一写入方追加的行 | **S0** | — | open |
| [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) | Slack、Discord、Lark 上的审批提示将模型生成的参数渲染为 markup | **S0 (?)** | — | open |
| [#13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591) | AppImage 在 Wayland 上启动失败（EGL_BAD_PARAMETER） | S1 | — | open |
| [#12279](https://github.com/zeroclaw-labs/zeroclaw/issues/12279) | 渠道启动时截断长 transcript，覆盖追加的消息 | S2（→S0?） | — | open |

**#13620** 是今日报告的最严重 bug：会话 transcript 的并发写入方（WebSocket、RPC、渠道 trim）会重写存储的行，导致其他连接的写入数据丢失。这直接催生了修复 PR [#13623](https://github.com/zeroclaw-labs/zeroclaw/pull/13623)（今日合并），该 PR 添加了基于游标的重构建检测。

**#12922** 被评估为可能 S0 级别，因为存在安全影响（模型生成的 markup 在未做清理的情况下被渲染到多个渠道的审批提示中），不过攻击面需要攻击者预先控制模型输入内容。

### 高优先级 / 降级行为（S2+）

| Issue | 标题 | 严重程度 | 相关修复 |
|-------|-------|----------|-------------|
| [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) | 渠道 turn 重新 prefill 整个对话 — prefix-cache 偏离 | S2 | — |
| [#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) | 记忆召回遗漏已保存的事实，却保存了错误答案，并保留两者 | S2 | — |
| [#13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612) | memory_recall 在 SQLite 上忽略按查询的 search_mode 覆盖 | S2 | — |
| [#10617](https://github.com/zeroclaw-labs/zeroclaw/issues/10617) | thinking display = "updates" 在 Claude Fable 5.1 上返回 400 | P1 / 高 | — |

### CI / 安全

| Issue | 标题 | 建议数 | 风险 |
|-------|-------|------------|------|
| [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) | CI: Advisory 扫描失败 — 2026-12-19 | RUSTSEC-2026-0691, -0692, -0693 | 高 |
| [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | CI: Advisory 扫描失败 — 2026-12-22 | RUSTSEC-2026-0691 至 -0704（10 个建议） | 高 |

连续两次 CI 运行触发了 cargo-deny 策略失败。相关建议似乎是 Rustsec 报告的传递依赖中的漏洞。**需要维护者采取行动**，在下次发布前更新或审计接受受影响的 crate。

---

## 6. 功能请求与路线图信号

### 高优先级进行中功能

| Issue | 标题 | 优先级 | 风险 | 可能进入 v0.10？ |
|-------|-------|----------|------|---------------|
| [#7431](https://github.com/zeroclaw-labs/zeroclaw/issues/7431) | Turn 前工具启发式提示用于路由 | P2 | 高 | 可能 |
| [#7951](https://github.com/zeroclaw-labs/zeroclaw/issues/7951) | 基于成本评估的本地/云端模型路由 | P2 | 高 | 大概率 |
| [#10634](https://github.com/zeroclaw-labs/zeroclaw/issues/10634) | 网络中断的 provider turn 恢复 | P2 | 高 | 大概率 |
| [#9687](https://github.com/zeroclaw-labs/zeroclaw/issues/9687) | SOP 引擎 — 操作员发起的运行中 SOP 暂停 | P2 | 高 | 可能 |
| [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | **可选的 turn 前决策模型层**（12 月 22 日新增） | — | — | 推测性 |
| [#13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) | PostgreSQL 记忆后端的向量和混合召回 | — | — | 推测性 |

### 值得注意的新增功能（12 月 22–24 日）

**#13577 — Pre-turn 决策模型层：** 该 RFC 提议在主模型调用之前添加一个快速、轻量级的决策模型来分类输入 turn 并发出结构化路由决策。该提议是配置驱动且可选加入的，暗示了一条通往更智能编排的保守路径。鉴于并行进行的 #7431 对 pre-turn 路由提示的工作，两者可能在未来某个里程碑中汇聚为一个统一的 pre-turn 智能层。

### 长期运行的 Epic

- **#12697**（运行时拆分）和 **#8858**（drift surface 审计）都是 tracker issue，表明跨越多个版本的持续技术债务和架构卫生工作正在进行。

---

## 7. 用户反馈摘要

### 报告的痛点

| 主题 | 证据 | 影响 |
|-------|----------|--------|
| **记忆不可靠** | #12607 — 召回给出错误答案并保留了两个版本 | 记忆系统信任度下降 |
| **渠道数据丢失** | #13620、#12279、#13549 — 并发写入和重新 prefill bug | 会话丢失消息 |
| **Wayland 不兼容** | #13591 — AppImage 在 Wayland 会话中启动失败 | 阻断 Linux 桌面用户 |
| **配置静默失败** | #9786（现已关闭）— 格式错误的 SOP 无诊断地被丢弃 | 运营商困惑，调试困难 |
| **搜索模式不一致** | #13612 — SQLite 忽略显式的 search_mode 覆盖 | 用户预期被违反 |
| **二进制大小压力** | #11580 — 二进制文件距硬性上限仅剩 1% | 发布风险 |

### 正面信号

- Issue #12697（运行时模块化）已吸引 8 条评论和协调的所有权归属——表明贡献者对重大重构有强烈共识。
- 多位外部贡献者（例如 #11289 的 IftekharUddin）正在推动高质量的安全和 RPC 工作。
- 已关闭的 issue #9786（SOP.toml 静默丢弃）展示了响应能力：该 bug 于 8 月 6 日提出，12 月 23 日更新，现已解决。

---

## 8. 待办事项关注清单

### 需要维护者关注的 Issue

| Issue | 标题 | 存在时长 | 缺口 |
|-------|-------|-----|-----|
| [#10617](https://github.com/zeroclaw-labs/zeroclaw/issues/10617) | thinking display = "updates" 在 Claude Fable 5.1 上返回 400 | 约 3.5 个月 | 无修复 PR；P1 / 高风险，阻断 beta 功能 |
| [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) | 发布二进制大小限制决策待定 | 约 2.5 个月 | 需要策略决策（提高限制？削减功能？） |
| [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) + [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | RUSTSEC advisory 失败阻塞发布 | 2–5 天 | cargo-deny 扫描失败；需要依赖更新或审计 |
| [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | Pre-turn 决策模型 RFC（12 月 22 日） | 2 天 | 需要维护者审查 / 接受信号 |

### 需要维护者关注的 PR

| PR | 标题 | 瓶颈 |
|----|-------|------------|
| [#13046](https://github.com/zeroclaw-labs/zeroclaw/pull/13046) | refactor(messages): carry structured tools and media to protocol edges | 需要审查（XL，架构级） |
| [#11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322) | feat(gateway): forward plugin webhooks to core over RPC | 需要审查（XL，多部分依赖） |
| [#10430](https://github.com/zeroclaw-labs/zeroclaw/pull/10430) | Gemini speech-to-speech broker 渠道 | 开放时间长；需要审查或移至 parking-lot 决策 |
| [#10768](https://github.com/zeroclaw-labs/zeroclaw/pull/10768) | Sendblue iMessage/SMS 渠道 | 开放时间长；需要审查或关闭 |
| [#13584](https://github.com/zeroclaw-labs/zeroclaw/pull/13584) | Safe recovery guidance（已合并） | 已确认合并 — 无需操作 |

---

*日报基于 ZeroClaw（zeroclaw-labs/zeroclaw）GitHub 2026-12-24 数据生成。所有 issue 和 PR 链接均指向 zeroclaw-labs/zeroclaw 仓库。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*