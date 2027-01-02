# OpenClaw 生态日报 2027-01-02

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2027-01-02 02:52 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. I need to:

1. Translate all the text content while keeping the structure intact
2. Preserve all markdown formatting, tables, headings, etc.
3. Keep technical terms, URLs, code references, issue numbers as-is
4. Use natural technical Chinese register

Let me go through section by section and translate it.

Key things to remember:
- Headings should be translated
- Tables need translation for content but keep structure
- Lists need translation
- Keep URLs, #numbers, version tags, usernames as-is
- Technical terms like "API", "GPU", "CLI" can stay in English or use commonly accepted Chinese equivalents
- Use Chinese punctuation (，。：；？！""『』) appropriately

Let me translate this carefully:

# OpenClaw Project Digest — 2027-01-02
→ OpenClaw 项目摘要 — 2027年1月2日

## 1. Today's Overview
→ 一、今日概览

OpenClaw maintains high activity with 500 Issues and 500 PRs updated in the last 24 hours.
→ OpenClaw 保持高活跃度，过去 24 小时内共有 500 条 Issues 和 500 条 PRs 更新。

The project released three versions in rapid succession (v2026.12.26, v2026.12.27, v2027.1.1-beta.1), indicating active development.
→ 项目连续发布了三个版本（v2026.12.26、v2026.12.27、v2027.1.1-beta.1），表明开发工作十分活跃。

Community engagement remains strong, though several critical P0/P1 bugs persist, including session state corruption risks and performance degradation in large sessions.
→ 社区参与度保持强劲，但仍有若干 P0/P1 级别的严重 bug 未解决，包括会话状态损坏风险和大会话性能下降问题。

Platform-specific issues (Windows startup stalls, Linux AppImage rendering, Android GPU crashes) suggest regression testing gaps.
→ 平台特定问题（Windows 启动卡顿、Linux AppImage 渲染问题、Android GPU 崩溃）表明回归测试存在覆盖缺口。


The maintainer team is actively processing PRs, with multiple security-sensitive and UX-friction fixes awaiting author response.
→ 维护团队正在积极处理 PRs，多个涉及安全敏感性和用户体验摩擦的修复方案正等待作者响应。

## 2. Releases
→ 二、版本发布

### v2027.1.1-beta.1
- **Key Change**: Paired device defaults now host chats by default on paired Macs and Linux machines.
→ **主要变更**：配对设备现在默认在配对的 Mac 和 Linux 机器上托管对话。

Users wanting command-only operation must set `nodeHost.workerRuns.enabled` to `false`.
→ 如需仅运行命令模式，用户必须将 `nodeHost.workerRuns.enabled` 设置为 `false`。

Applies to older pairings where this preference was not previously saved.
→ 此设置适用于之前未保存此偏好的旧配对。

- **Reference**: [#236341](https://github.com/openclaw/openclaw/issues/236341) — Thanks @obviyus
→ **参考**： [#236341](https://github.com/openclaw/openclaw/issues/236341) — 感谢 @obviyus

### v2026.12.27
- **Stats**: 101 commits · 95 pull requests · 71 contributors
→ **统计**：101 次提交 · 95 个 PR · 71 位贡献者

- **Details**: Release notes available at https://docs.openclaw.ai/releases/202
→ **详情**：发布说明见 https://docs.openclaw.ai/releases/202

### v2026.12.26
- **Stats**: 106 commits · 98 pull requests · 73 contributors
→ **统计**：106 次提交 · 98 个 PR · 73 位贡献者

- **Details**: Release notes available at https://docs.openclaw.ai/releases/202
→ **详情**：发布说明见 https://docs.openclaw.ai/releases/202

## 3. Project Progress
→ 三、项目进展

### Notable Merged/Closed PRs (2027-01-02)
→ 值得关注的合并/关闭 PR（2027-01-02）

| PR | Description | Impact |
|----|-------------|--------|
| [#238789](https://github.com/openclaw/openclaw/pull/238789) | iOS: Add "Send again" button for failed messages | UX friction |
| [#238543](https://github.com/openclaw/openclaw/pull/238543) | CLI: Stop empty MCP server name from selecting every server | Security/UX |
| [#238840](https://github.com/openclaw/openclaw/pull/238840) | PostgreSQL: Verify tool scores survive upgrades | Data integrity |
| [#238717](https://github.com/openclaw/openclaw/pull/238717) | CLI: Show retained agent when templates add runs out of space | UX friction |
| [#238857](https://github.com/openclaw/openclaw/pull/238857) | UI: Fix iOS theme generation export check failure | CI/CD |
| [#238759](https://github.com/openclaw/openclaw/pull/238759) | Keep quota-resume note in history for prompt cache survival | Session state |

| PR | 描述 | 影响 |
|----|------|------|
| [#238789](https://github.com/openclaw/openclaw/pull/238789) | iOS：添加"重新发送"按钮处理发送失败的消息 | 用户体验摩擦 |
| [#238543](https://github.com/openclaw/openclaw/pull/238543) | CLI：防止空的 MCP 服务器名称选中所有服务器 | 安全/用户体验 |
| [#238840](https://github.com/openclaw/openclaw/pull/238840) | PostgreSQL：验证工具评分在升级后是否保留 | 数据完整性 |
| [#238717](https://github.com/openclaw/openclaw/pull/238717) | CLI：当模板添加运行时超出空间限制时显示保留的代理 | 用户体验摩擦 |
| [#238857](https://github.com/openclaw/openclaw/pull/238857) | UI：修复 iOS 主题生成导出检查失败问题 | 持续集成/持续部署 |
| [#238759](https://github.com/openclaw/openclaw/pull/238759) | 在历史记录中保留配额恢复注释以确保提示缓存存活 | 会话状态 |

### Open PRs Under Review
→ 正在审核的开放 PR

| PR | Description | Status |
|----|-------------|--------|
| [#238614](https://github.com/openclaw/openclaw/pull/238614) | Keep private workspaces separate when sharing a sandbox | Security-sensitive, P1 |
| [#238812](https://github.com/openclaw/openclaw/pull/238812) | PostgreSQL: Route independent reads to separate reader endpoint | Compatibility, P2 |
| [#238306](https://github.com/openclaw/openclaw/pull/238306) | Keep saved chats private until current access is confirmed | Security, P1 |
| [#238816](https://github.com/openclaw/openclaw/pull/238816) | LINE: Use free reply token when message tool replies | Message delivery |
| [#238894](https://github.com/openclaw/openclaw/pull/238894) | Run slash commands sent alongside first message in channel | Session state |
| [#238895](https://github.com/openclaw/openclaw/pull/238895) | Use shared access check for restart messages | Security |

| PR | 描述 | 状态 |
|----|------|------|
| [#238614](https://github.com/openclaw/openclaw/pull/238614) | 共享沙箱时保持私有工作区隔离 | 安全敏感，P1 |
| [#238812](https://github.com/openclaw/openclaw/pull/238812) | PostgreSQL：将独立读取路由到单独的读取端点 | 兼容性，P2 |
| [#238306](https://github.com/openclaw/openclaw/pull/238306) | 在确认当前访问权限前保持已保存对话的私密性 | 安全，P1 |
| [#238816](https://github.com/openclaw/openclaw/pull/238816) | LINE：使用免费回复令牌响应消息工具 | 消息投递 |
| [#238894](https://github.com/openclaw/openclaw/pull/238894) | 执行与首条消息一起发送的斜杠命令 | 会话状态 |
| [#238895](https://github.com/openclaw/openclaw/pull/238895) | 对重启消息使用共享访问检查 | 安全 |

## 4. Community Hot Topics
→ 四、社区热点

### Most Active Issues (by comment count)
→ 互动最多的 Issue（按评论数排序）

1. **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — P1 Bug: Large-session context reads scan full transcript before applying model-context limits
   - 48 comments | Created 2026-10-26 | Last updated 2027-01-01
   - **Underlying need**: Performance optimization for retained sessions with 200k+ events; users experiencing 19-25 second snapshot reads

1. **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — P1 Bug：大型会话上下文读取在应用模型上下文限制前会扫描完整转录
   - 48 条评论 | 创建于 2026-10-26 | 最后更新于 2027-01-01
   - **核心诉求**：优化包含 200k+ 事件的保留会话性能；用户反馈快照读取耗时达 19-25 秒

2. **[#181662](https://github.com/openclaw/openclaw/issues/181662)** — P2 Bug: npm update keeps Gateway stopped ~19 min during activating
   - 36 comments | Created 2026-10-23 | Last updated 2027-01-01
   - **Underlying need**: Faster update cycles; production downtime during upgrades

2. **[#181662](https://github.com/openclaw/openclaw/issues/181662)** — P2 Bug：npm update 在激活期间使 Gateway 停止运行约 19 分钟
   - 36 条评论 | 创建于 2026-10-23 | 最后更新于 2027-01-01
   - **核心诉求**：缩短更新周期；减少升级时的生产环境停机时间

3. **[#211588](https://github.com/openclaw/openclaw/issues/211588)** — P1 Bug: Plugin loads recopy every package and dependency (2.5–11.7 s stalls)
   - 29 comments | Created 2026-12-03 | Last updated 2027-01-01
   - **Underlying need**: Plugin caching mechanism; agent run responsiveness

3. **[#211588](https://github.com/openclaw/openclaw/issues/211588)** — P1 Bug：插件加载时重新复制每个包和依赖项（卡顿 2.5–11.7 秒）
   - 29 条评论 | 创建于 2026-12-03 | 最后更新于 2027-01-01
   - **核心诉求**：建立插件缓存机制；提升代理运行的响应能力

4. **[#137110](https://github.com/openclaw/openclaw/issues/137110)** — P3 Feature: Telegram sendDice support
   - 17 comments | Created 2026-09-03 | Last updated 2027-01-01
   - **Underlying need**: Native Telegram integration parity; interactive bot experiences

4. **[#137110](https://github.com/openclaw/openclaw/issues/137110)** — P3 功能：支持 Telegram 发送骰子
   - 17 条评论 | 创建于 2026-09-03 | 最后更新于 2027-01-01
   - **核心诉求**：Telegram 原生集成功能对等；实现交互式机器人体验

5. **[#211784](https://github.com/openclaw/openclaw/issues/211784)** — P2 Bug: Cold transcript selection takes 5-130s per pass (SQL only)
   - 13 comments | Created 2026-12-03 | Last updated 2027-01-02
   - **Underlying need**: Database query optimization; multi-agent setup stability

5. **[#211784](https://github.com/openclaw/openclaw/issues/211784)** — P2 Bug：冷启动转录选择每次耗时 5-130 秒（仅限 SQL）
   - 13 条评论 | 创建于 2026-12-03 | 最后更新于 2027-01-02
   - **核心诉求**：数据库查询优化；多代理设置稳定性

## 5. Bugs & Stability
→ 五、缺陷与稳定性

### Critical (P0) — Active
→ 严重（P0）— 活跃中

| Issue | Title | Platform | Severity | Fix PR? |
|-------|-------|----------|----------|---------|
| [#164854](https://github.com/openclaw/openclaw/issues/164854) | Windows: prepared model runtime publication timed out | Windows | P0, UX release blocker | No |
| [#141443](https://github.com/openclaw/openclaw/issues/141443) | Linux AppImage 2026.8.2 shows blank/black window | Linux (Wayland) | Regression | No |
| [#238499](https://github.com/openclaw/openclaw/issues/238499) | GPU drivers crash when using OpenClaw UI with Ollama | Windows | Crash loop | No |
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | Multi-file apply_patch leaves earlier deletions committed | All | Data loss | No |
| [#155152](https://github.com/openclaw/openclaw/issues/155152) | Windows: enabling Slack causes severe Gateway startup stalls | Windows | Regression | No |

| Issue | 标题 | 平台 | 严重程度 | 是否有修复 PR？ |
|-------|------|------|----------|----------------|
| [#164854](https://github.com/openclaw/openclaw/issues/164854) | Windows：准备好的模型运行时发布超时 | Windows | P0，用户体验发布阻塞 | 无 |
| [#141443](https://github.com/openclaw/openclaw/issues/141443) | Linux AppImage 2026.8.2 显示空白/黑屏 | Linux (Wayland) | 回归问题 | 无 |
| [#238499](https://github.com/openclaw/openclaw/issues/238499) | 使用 OpenClaw UI 配合 Ollama 时 GPU 驱动崩溃 | Windows | 崩溃循环 | 无 |
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | 多文件 apply_patch 导致早期删除被提交 | 全平台 | 数据丢失 | 无 |
| [#155152](https://github.com/openclaw/openclaw/issues/155152) | Windows：启用 Slack 导致严重的 Gateway 启动卡顿 | Windows | 回归问题 | 无 |

### High Priority (P1) — Active
→ 高优先级（P1）— 活跃中

| Issue | Title | Impact | Fix PR? |
|-------|-------|--------|---------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads scan full transcript | UX friction | No |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads recopy every package during agent runs | Performance stall | No |
| [#164427](https://github.com/openclaw/openclaw/issues/164427) | cron.history-maintenance holds state-DB writer lock 9.35s | Crash loop | No |
| [#155627](https://github.com/openclaw/openclaw/issues/155627) | Local Codex context-worker timeout aborts Telegram turns | UX friction | No |
| [#150918](https://github.com/openclaw/openclaw/issues/150918) | Telegram DM messages held in ingress during running turn | Message loss | No |
| [#167280](https://github.com/openclaw/openclaw/issues/167280) | Session controller Stop on Codex turn stalls next turn for minutes | Session state | No |

| Issue | 标题 | 影响 | 是否有修复 PR？ |
|-------|------|------|----------------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大型会话上下文读取会扫描完整转录内容 | 用户体验摩擦 | 无 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 代理运行期间插件重新复制每个包 | 性能卡顿 | 无 |
| [#164427](https://github.com/openclaw/openclaw/issues/164427) | cron.history-maintenance 持有状态数据库写锁达 9.35 秒 | 崩溃循环 | 无 |
| [#155627](https://github.com/openclaw/openclaw/issues/155627) | 本地 Codex 上下文工作线程超时导致 Telegram 轮次中止 | 用户体验摩擦 | 无 |
| [#150918](https://github.com/openclaw/openclaw/issues/150918) | Telegram 私信消息在运行轮次期间被保留在入口处 | 消息丢失 | 无 |
| [#167280](https://github.com/openclaw/openclaw/issues/167280) | 会话控制器在 Codex 轮次停止时导致下一轮次卡顿数分钟 | 会话状态 | 无 |

### Notable Regression Pattern
→ 值得注意的回归问题模式

Multiple Windows-specific regressions reported (#164854, #155152, #238499) suggest regression testing coverage gaps for Windows environments.
→ 多起 Windows 特定回归问题被报告（#164854、#155152、#238499），表明 Windows 环境的回归测试覆盖存在缺口。

## 6. Feature Requests & Roadmap Signals
→ 六、功能需求与路线图信号

### High-Engagement Feature Requests
→ 高互动功能需求

| Issue | Title | Priority | Comments | Community Need |
|-------|-------|----------|----------|----------------|
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram sendDice support | P3 | 17 | Native bot interactions |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Durable owner-native execution provenance | P3 | 13 | Safe interruption recovery for Control Centre |
| [#211988](https://github.com/openclaw/openclaw/issues/211988) | LiteLLM plugin: transcribe inbound audio | P2 | 7 | Audio transcription via LiteLLM proxy |
| [#211568](https://github.com/openclaw/openclaw/issues/211568) | Durable Goal pursuit: recover autonomously | P2 | 7 | Autonomous recovery after run failures |
| [#209679](https://github.com/openclaw/openclaw/issues/209679) | Managed llama.cpp should use NVIDIA GPU on Linux | P2 | 7 | Local model performance (24x speed difference) |
| [#211030](https://github.com/openclaw/openclaw/issues/211030) | Codex runtime: cache ~30k-token start for subagents | P2 | 7 | Subagent startup performance |

| Issue | 标题 | 优先级 | 评论数 | 社区需求 |
|-------|------|--------|--------|----------|
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | 支持 Telegram 发送骰子 | P3 | 17 | 原生机器人交互 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | 持久化的所有者原生执行溯源 | P3 | 13 | 控制中心的安全中断恢复 |
| [#211988](https://github.com/openclaw/openclaw/issues/211988) | LiteLLM 插件：转录入站音频 | P2 | 7 | 通过 LiteLLM 代理进行音频转录 |
| [#211568](https://github.com/openclaw/openclaw/issues/211568) | 持久化目标追求：自主恢复 | P2 | 7 | 运行失败后自主恢复 |
| [#209679](https://github.com/openclaw/openclaw/issues/209679) | 托管 llama.cpp 应在 Linux 上使用 NVIDIA GPU | P2 | 7 | 本地模型性能（24 倍速度差异） |
| [#211030](https://github.com/openclaw/openclaw/issues/211030) | Codex 运行时：为子代理缓存约 30k token 的启动上下文 | P2 | 7 | 子代理启动性能 |

### Potential Next Release Indicators
→ 下一版本潜在方向指标

Based on active PRs and issue priorities:
→ 基于活跃 PR 和 Issue 优先级：

- **Likely near-term**: PostgreSQL read/write separation (#238812), LINE reply token optimization (#238816), iOS UX polish (#238789, #238836, #238839)
- **近期可能**：PostgreSQL 读写分离（#238812）、LINE 回复令牌优化（#238816）、iOS 用户体验打磨（#238789、#238836、#238839）

- **Security pending**: Private workspace isolation (#238614), saved chats access confirmation (#238306)
- **待处理安全项**：私有工作区隔离（#238614）、已保存对话访问确认（#238306）

- **Performance focus**: Session transcript optimization appears in multiple P1 issues
- **性能关注重点**：会话转录优化在多个 P1 Issue 中被提及

## 7. User Feedback Summary
→ 七、用户反馈摘要

### Persistent Pain Points
→ 持续存在的痛点

1. **Update Duration**: "npm update keeps Gateway stopped for ~19 minutes" (#181662) — Production deployment friction
   → **更新耗时**："npm update 使 Gateway 停止运行约 19 分钟"（#181662）— 生产部署摩擦

2. **Plugin Performance**: "Plugin loads recopy every package and dependency" (#211588) — Developer experience degradation
   → **插件性能**："插件加载时重新复制每个包和依赖项"（#211588）— 开发者体验下降

3. **Session Unbounded Growth**: "Main session transcript grows unbounded" (#216716) — Long-running agent stability
   → **会话无限增长**："主会话转录无限增长"（#216716）— 长时间运行代理稳定性

4. **Message Delivery Uncertainty**: Multiple issues on failed message delivery (#185085, #238789) — Reliability concerns
   → **消息投递不确定性**：多条关于消息投递失败的问题（#185085、#238789）— 可靠性问题

5. **Windows Instability**: Three P0/P0-adjacent issues affecting Windows (#164854, #155152, #238499) — Platform reliability
   → **Windows 不稳定性**：三条影响 Windows 的 P0/P0 相邻问题（#164854、#155152、#238499）— 平台可靠性

### User Satisfaction Signals
→ 用户满意度信号

- Community engagement remains high (500 issues/PRs activity in 24h)
- 社区参与度保持高水准（24 小时内有 500 条 Issues/PRs 活动）

- Contributors actively submitting PRs across platforms (iOS, Android, LINE, PostgreSQL)
- 贡献者积极在多平台提交 PR（iOS、Android、LINE、PostgreSQL）

- Issue reporters providing detailed reproduction steps and environment data
- Issue 报告者提供了详细的复现步骤和环境数据

## 8. Backlog Watch
→ 八、积压关注

### Issues Needing Maintainer Attention (No Fix PR, Stale or Waiting)
→ 需要维护者关注的 Issue（无修复 PR、陈旧或等待中）

| Issue | Title | Age | Status | Blocking |
|-------|-------|-----|--------|----------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads | ~68 days | ⏳ waiting on maintainer | P1 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update Gateway downtime | ~71 days | ⏳ waiting on maintainer | P2 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin package recopy | ~30 days | ⏳ waiting on maintainer | P1 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram sendDice | ~121 days | needs product decision | P3 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Durable execution provenance | ~71 days | needs product decision | P3 |
| [#164854](https://github.com/openclaw/openclaw/issues/164854) | Windows model runtime timeout | ~90 days | needs live repro | P0 |
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | apply_patch data loss | ~153 days | needs security review | P0 |

| Issue | 标题 | 持续时间 | 状态 | 阻塞级别 |
|-------|------|----------|------|----------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大型会话上下文读取 | 约 68 天 | ⏳ 等待维护者处理 | P1 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update 导致 Gateway 停机 | 约 71 天 | ⏳ 等待维护者处理 | P2 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | 插件包重新复制 | 约 30 天 | ⏳ 等待维护者处理 | P1 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram 发送骰子 | 约 121 天 | 需要产品决策 | P3 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | 持久化执行溯源 | 约 71 天 | 需要产品决策 | P3 |
| [#164854](https://github.com/openclaw/openclaw/issues/164854) | Windows 模型运行时超时 | 约 90 天 | 需要现场复现 | P0 |
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | apply_patch 数据丢失 | 约 153 天 | 需要安全审查 | P0 |

### Security Items Pending Review
→ 待审查的安全项目

| Issue | Title | Priority | Review Needed |
|-------|-------|----------|---------------|
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | apply_patch data corruption | P0 | Security review |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Execution provenance | P3 | Security review |
| [#133987](https://github.com/openclaw/openclaw/issues/133987) | GitHub Copilot models unavailable | P2 | Security review |

| Issue | 标题 | 优先级 | 需要审查 |
|-------|------|--------|----------|
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | apply_patch 数据损坏 | P0 | 安全审查 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | 执行溯源 | P3 | 安全审查 |
| [#133987](https://github.com/openclaw/openclaw/issues/133987) | GitHub Copilot 模型不可用 | P2 | 安全审查 |

### PRs Ready for Maintainer Review
→ 可供维护者审查的 PR

| PR | Title | Size | Rating |
|----|-------|------|--------|
| [#206134](https://github.com/openclaw/openclaw/pull/206134) | Report plugin approval timeout correctly | S | 🦞 diamond lobster |
| [#205767](https://github.com/openclaw/openclaw/pull/205767) | Show which agent's session blocked update | S | 🦐 gold shrimp |
| [#162144](https://github.com/openclaw/openclaw/pull/162144) | Name startup phase overruns | S | 🦐 gold shrimp |
| [#226440](https://github.com/openclaw/openclaw/pull/226440) | Keep known no-fast-mode models after plugin reload | L | 🐚 platinum hermit |

| PR | 标题 | 规模 | 评级 |
|----|------|------|------|
| [#206134](https://github.com/openclaw/openclaw/pull/206134) | 正确报告插件审批超时 | S | 🦞 钻石龙虾 |
| [#205767](https://github.com/openclaw/openclaw/pull/205767) | 显示哪个代理的会话阻塞了更新 | S | 🦐 金虾 |
| [#162144](https://github.com/openclaw/openclaw/pull/162144) | 命名启动阶段超时 | S | 🦐 金虾 |
| [#226440](https://github.com/openclaw/openclaw/pull/226440) | 在插件重新加载后保留已知的非快速模式模型 | L | 🐚 铂金寄居蟹 |

---

*Generated: 2027-01-02 | Data source: openclaw/openclaw GitHub repository*
→ *生成日期：2027年1月2日 | 数据来源：openclaw/openclaw GitHub 仓库*</think>



---

## 横向生态对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep all URLs, project names, PR/issue references, version tags, etc. as-is
4. Use natural technical Chinese register
5. Keep the exact formatting - tables, headings, lists, blockquotes, etc.

Let me translate section by section carefully, making sure to use proper Chinese technical terminology while keeping natural flow.

Key terms to translate consistently:
- "technical report" - 技术报告
- "ecosystem" - 生态系统
- "open-source" - 开源
- "activity" - 活动/活跃度
- "release cadence" - 发布节奏
- "security posture" - 安全态势
- "community" - 社区
- "contributors" - 贡献者
- "session state" - 会话状态
- "context management" - 上下文管理
- "plugin" - 插件
- "cross-channel" - 跨频道
- "multi-agent" - 多智能体
- "orchestration" - 编排
- "diagnostic" - 诊断
- "developer tooling" - 开发者工具
- "momentum" - 势头
- "maturity" - 成熟度
- "iteration" - 迭代
- "stabilization" - 稳定化
- "convergence" - 趋同/收敛
- "battleground" - 主战场
- "CLI-first" - 命令行优先
- "Desktop-first" - 桌面端优先
- "plugin caching" - 插件缓存
- "sandboxing" - 沙箱化


- "sandboxing" - 沙箱化
- "update mechanism" - 更新机制
- "containerized deployments" - 容器化部署
- "data loss" - 数据丢失
- "context bleed" - 上下文污染
- "per-job reasoning" - 按任务推理
- "token-budget compaction" - token预算压缩
- "session continuity" - 会话连续性
- "snapshot persistence" - 快照持久化
- "restart recovery" - 重启恢复
- "message delivery failures" - 消息投递失败
- "duplicate messages" - 重复消息
- "broken mentions" - mentions失效
- "ingress acknowledgment" - 入口确认
- "approval UX" - 审批UX
- "app distribution" - 应用分发
- "production deployment" - 生产部署

I'm compiling a comprehensive glossary of technical terminology spanning data integrity, session management, message handling, and deployment concepts to ensure consistent translation throughout the document.
</think>


# 跨项目生态系统报告 — AI 智能体与个人 AI 助手开源生态全景

**日期：** 2027-01-02 | **覆盖范围：** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. 生态系统概览

截至 2027 年初，个人 AI 助手与智能体开源生态正处于高速扩张阶段。**OpenClaw** 以绝对体量领先——单日 1,000 条合并 issue/PR 的更新量远超其他所有项目之和，反映出庞大的贡献者群体以及覆盖大量子系统的模块化代码库。**Hermes Agent** 和 **ZeroClaw** 保持强劲的次级活跃度（约 50–76 条/天），其中 Hermes 的发布节奏最为成熟（v1.1.3 稳定版，已合并 1,691 条 PR），ZeroClaw 则在多渠道集成（Telegram、WhatsApp、Mattermost、LINE）方面推进最为激进。**QwenPaw** 规模较小（约 17 条/天），但 PR 质量高、社区互动活跃。**IronClaw** 近期无任何活动，其维护状态令人担忧。纵观所有活跃项目，有三个主题贯穿始终：**会话状态完整性**、**跨渠道可靠性** 和 **安全加固**——这表明整个生态正在从"概念验证"阶段集体迈入生产级稳定性攻坚期。

---

## 2. 活跃度对比

| 指标 | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|--------|----------|--------------|----------|---------|----------|
| **Issue（24h）** | 500 | 50 | 0 | 5 | 26 |
| **PR（24h）** | 500 | 50 | 0 | 12 | 50 |
| **总活动项** | 1,000 | 100 | 0 | 17 | 76 |
| **今日发布** | 3 | 3（1 稳定版 + 2 canary） | 0 | 0 | 0 |
| **已合并/关闭 PR** | 未明确 | 5 | 0 | 1 | 5 |
| **开放 Issue** | 217 | 39 | 0 | 5 | 20 |
| **开放 PR** | 225 | 45 | 0 | 11 | 45 |
| **安全公告** | 0 条 | 0 条 | — | 0 条 | 1 条（RUSTSEC-2026-0752） |
| **P0–P1 缺陷开放数** | 11+ | 5 | 0 | 3 | 7+ |
| **近期贡献者规模** | 非常大 | 大型 | 不明 | 活跃 | 大型 |
| **活跃渠道/平台** | iOS、Android、Web、Gateway | Desktop、CLI、Cloud | 不明 | Runtime、CLI、Console | Telegram、WhatsApp、Mattermost、LINE、Web |
| **健康度评分（估算）** | 🟢 高（高活跃 + 安全关注） | 🟢 高（稳定版发布 + 活跃 review） | 🔴 未知（无活动） | 🟡 中等（精锐团队专注） | 🟢 高（高活跃 + 安全修复） |

**解读：** OpenClaw 的绝对体量是 Hermes 或 ZeroClaw 的 10 倍。QwenPaw 的较小规模并非劣势——反映出精益求精、高质量贡献的紧密社区。IronClaw 的不活跃是生态系统多样性的警示信号。

---

## 3. OpenClaw 的定位

### 相比竞品的优势

| 维度 | OpenClaw | 竞品对比 |
|-----------|----------|-----------------|
| **体量** | 1,000 条/24h — 生态系统领头羊 | 活跃度是 Hermes/ZeroClaw 的 10 倍 |
| **发布节奏** | 72 小时内 3 个版本（beta + 两个稳定版） | 快于 Hermes（月度发布）或 ZeroClaw |
| **安全态势** | 活跃的安全敏感 PR review，MCP 服务端加固 | ZeroClaw 同样活跃（已处理 13 项发现）；Hermes（13-CVE 审计） |
| **多平台覆盖** | iOS、Android、Web UI、Gateway、CLI | ZeroClaw 渠道更多；Hermes 桌面端最佳 |
| **会话管理深度** | 11+ 个 P0–P1 会话状态缺陷开放 | QwenPaw 有 2 个相关缺陷；Hermes 今天已解决 2 个 |
| **社区规模** | "非常大"的贡献者基数 | 高出一个数量级的最大规模 |

### 技术路线差异

| 方面 | OpenClaw | Hermes Agent | ZeroClaw |
|--------|----------|-------------|----------|
| **架构** | 模块化（core + gateway + UI） | 桌面端 + Cloud 一体化 | 多渠道 gateway 模式 |
| **存储** | SQLite（state-DB、会话记录） | Chat 数据库（约 618 个会话文件） | SQLite（按会话，daemon 管理） |
| **上下文管理** | 保留策略 + 模型上下文限制 | 主动压缩（计划恢复中） | Token 预算压缩（已移除，正在恢复） |
| **插件系统** | MCP + 原生插件，审批协议 | 插件审批 + GUI 弹窗 | Shell V1 审批策略追踪器 |
| **更新机制** | npm/Gateway（存在约 19 分钟停机问题） | 标准应用分发 | 标准应用分发 |
| **国际化** | i18n 持续扩展中 | i18n 持续扩展（今日有孟加拉语 PR） | 法语/日语/西班牙语/中文语料库 |

### 社区规模对比

OpenClaw 报告的"非常大"贡献者基数使其达到生态系统级别，可比肩主流开源框架。Hermes Agent 约 100 条/天、ZeroClaw 约 76 条/天，表明中大型社区规模。QwenPaw 约 17 条/天且 PR 高度聚焦，表明团队小而精。IronClaw 零活动是维护可持续性的反面案例。

---

## 4. 各项目共同的技术聚焦方向

以下需求正在多个项目中同步出现，代表了生态系统层面的真实需求：

### 会话状态与上下文完整性
- **受影响方：** OpenClaw（#185111、#164427、#167280）、Hermes Agent（#144581、#51089、#121378）、QwenPaw（#9602）
- **需求：** 在重启、压缩、中断时可靠保持会话状态。用户运行包含图片、工具结果和摘要的长时多轮会话——状态损坏是阻塞性问题。
- **注：** OpenClaw 表现最严重（apply_patch 中的数据丢失）；Hermes 今天解决了 2 个会话 bug，但仍有 3 个待处理。

### 定时任务可靠性
- **受影响方：** OpenClaw（#181662、#13522）、QwenPaw（#9600、#9605、#9607）、ZeroClaw（#13522）
- **需求：** Cron 定时调度需严格遵循用户指定的限制，失败时不卡死、不引发递归循环。生产运维人员依赖定时任务实现自动化。
- **注：** QwenPaw 修复路径最清晰（验证 PR 已合并/开放中）；OpenClaw 的 Gateway 更新期间停机是更广泛的部署问题。

### 插件/扩展的安全与性能
- **受影响方：** OpenClaw（#211588、#238614、#238306）、Hermes Agent（#9057、#9597）、ZeroClaw（#13945）
- **需求：** 插件审批流程需防止数据泄露，缓存机制避免重复加载包，权限范围需尊重用户意图。
- **注：** OpenClaw 三个安全敏感 PR 代表该类别中风险最高的工作。

### 跨渠道消息投递
- **受影响方：** OpenClaw（#150918、#155627）、Hermes Agent（#51282）、ZeroClaw（#10976、#9718、#12597）
- **需求：** 消息必须在渠道间可靠投递（Telegram、WhatsApp、LINE、Mattermost、ACP），包含正确的偏移量管理、去重和故障报告。渠道一致性是持续挑战。
- **注：** ZeroClaw 的多渠道足迹最复杂；OpenClaw 的 Telegram 问题最为严重。

### 多智能体与子智能体编排
- **受影响方：** OpenClaw（子智能体上下文复用）、Hermes Agent（异步委托）、ZeroClaw（Goal Mode）、QwenPaw（#9527 — 临时团队）
- **需求：** 运行多个智能体时无上下文污染，管理共享资源，提供智能体间通信原语。
- **注：** ZeroClaw 的"Goal Mode V1"（第 4/17 阶段）和 QwenPaw 的"临时智能体团队"代表了最前瞻的思考方向。

### 诊断与开发者工具
- **受影响方：** OpenClaw（Gateway 诊断）、Hermes Agent（#48689 — 误报）、QwenPaw（#9597 — 按需加载）
- **需求：** 运维人员需要可靠的自助诊断工具，不能报告过期漏洞或虚假的 API Key 故障。

---

## 5. 差异化分析

### 功能聚焦

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|--------------|---------|----------|
| **核心定位** | 配对设备生态、跨平台消息 | 桌面端 AI 体验、会话连续性 | CLI 优先智能体运行时 | 多渠道社交集成 |
| **差异化功能** | 配对设备默认值（默认 mac/Linux 主机） | 带生成式答案卡片的丰富桌面 UI | 按任务推理控制（`thinking_level`） | 实时模型切换（今日合并） |
| **上下文策略** | 保留策略 + 模型上下文限制 | 主动压缩（恢复 token 预算中） | 按会话记录 | Token 预算压缩（已移除，恢复中） |
| **渠道集成** | Telegram、LINE | 桌面端原生、CLI | CLI/Runtime 仅 | WhatsApp、Telegram、Mattermost、LINE、ACP、Web |
| **平台覆盖** | iOS、Android、Web UI、Gateway | macOS、Windows、Linux Desktop | Runtime（跨平台） | Desktop（跨平台） |
| **差异化架构** | 以 Gateway 为中心的 MCP 协议 | SOP（标准操作规程）crate 分拆 | 工具导向运行时 | 多渠道 daemon + 有界文件更新 |

### 目标用户

| 项目 | 主要用户 | 次要用户 |
|---------|-------------|-----------|
| **OpenClaw** | 拥有配对设备生态的高级用户；跨桌面和移动端运行智能体的开发者 | 需要多设备协同的企业团队 |
| **Hermes Agent** | 追求无缝 AI 交互的桌面端优先用户；Cloud 订阅用户 | 通过 MCP 集成的开发者 |
| **QwenPaw** | CLI 高级用户和自动化工程师 | 构建 Cron 驱动智能体工作流的开发者 |
| **ZeroClaw** | 社交媒体社区运营人员；多渠道操作人员 | 想要跨平台消息智能体的开发者 |

### 技术架构差异

| 方面 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|--------------|---------|----------|
| **设计理念** | 设备配对 + 消息中枢 | 一体化桌面体验 | 模块化运行时 + CLI | 多渠道 gateway |
| **状态持久化** | 按会话 SQLite + 保留策略 | Chat 数据库 + 按会话记录 | 按会话 SQLite（约 618 个） | 按会话 SQLite + daemon 管理 |
| **插件模型** | MCP + 原生插件含审批协议 | MCP + GUI 审批弹窗 | 工具注册 + MCP（计划中） | Shell V1 审批策略 |
| **更新机制** | npm/Gateway 约 19 分钟停机 | 标准应用分发 | Runtime 自更新 | 应用分发 |
| **安全方案** | 共享访问检查、沙箱保护 | 沙箱保护（已处理 13 项发现） | JSON Pointer 验证、RPC 防护 | RUSTSEC 感知（今日标记 1 条公告） |

---

## 6. 社区势头与成熟度

### 活跃度层级

| 层级 | 项目 | 特征 |
|------|---------|------------------|
| **第一层 — 生态系统领导者** | **OpenClaw** | 1,000 条/天；数十个功能同步推进；安全敏感 PR；500 条 issue 开放积压；快速发布节奏 |
| **第二层 — 快速迭代** | **Hermes Agent**、**ZeroClaw** | 50–100 条/天；稳定发布节奏；大型贡献者基础；安全审计进行中；主要功能以堆叠 PR 形式推进 |
| **第三层 — 聚焦迭代** | **QwenPaw** | 约 17 条/天；精锐团队；PR 质量高；缺陷快速闭环；5 条 open issue 均在积极处理中 |
| **第四层 — 风险/停滞** | **IronClaw** | 无活动；维护状态不明；生态系统风险 |

### 快速迭代 vs 趋于稳定的项目

| 项目 | 阶段 | 证据 |
|---------|-------|----------|
| **OpenClaw** | 🚀 快速迭代 | 72 小时内 3 个版本；11+ 个 P0–P1 缺陷开放；海量 PR 吞吐量；每周新功能发版 |
| **ZeroClaw** | 🚀 快速迭代 | Goal Mode（第 4/17 阶段）、SOP 分拆、实时模型切换、45 条 open PR |
| **Hermes Agent** | 🔄 过渡期 | v1.1.3 稳定版发布；1,691 条 PR 合并；安全审计进行中；P0–P1 缺陷较少 |
| **QwenPaw** | 🎯 聚焦迭代 | 小团队质量优先；Cron 修复快速跟进；按任务推理功能走向成熟 |
| **IronClaw** | ⚠️ 未知 | 无近期活动；维护状态未确认 |

---

## 7. 趋势信号

基于所有活跃项目社区反馈，以下信号值得 AI 智能体开发者和决策者关注：

### 1. 会话连续性是第一生产需求
每个项目都有 open 的会话状态缺陷。用户正在运行包含多图、多工具结果、多摘要的长时多轮智能体工作流，上下文丢失是不可接受的。**上下文管理已成为新的可靠性基准。** 率先交付可靠压缩、快照持久化和重启恢复的项目将拥有显著的竞争优势。

### 2. 安全不再是可选项 — 而是基本要求
OpenClaw、Hermes Agent 和 ZeroClaw 都有处于 review 中的安全敏感 PR。OpenClaw 携带最高风险缺陷（apply_patch 中的数据丢失；共享访问检查绕过）。Hermes 已完成 13 项发现的安全审计。ZeroClaw 有一条活跃的 RUSTSEC 公告。**集成这些框架的开发者应将安全审查视为生产部署前的必要环节。**

### 3. 多渠道已成基本配置，可靠性才是差异化所在
ZeroClaw 的多渠道集成（Telegram、WhatsApp、Mattermost、LINE）正在成为普遍预期。然而，消息投递失败、重复消息和 mentions 失效表明，**跨渠道可靠性在整个生态中仍是未解决的难题。** 运维人员需要的是投递确认，而不仅仅是入口确认。

### 4. 子智能体与多智能体编排正成为重要主题
OpenClaw（子智能体上下文复用）、ZeroClaw（Goal Mode）、Hermes Agent（异步委托）和 QwenPaw（临时团队）都在独立探索多智能体编排模式。这种趋同表明 **智能体间通信与共享上下文管理将是 2027 年的下一个主要功能主战场。**

### 5. CLI 优先到 Desktop 优先的梯度是真实存在的
QwenPaw 面向 CLI 优先的高级用户；Hermes Agent 面向 Desktop 优先的消费者。OpenClaw 和 ZeroClaw 两者兼顾。这一梯度表明 **生态正在分裂为开发者中心化与终端用户中心化两种智能体体验**，各具独特的 UX、部署和集成需求。

### 6. 插件系统正在走向成熟但风险依存
插件加载卡死（OpenClaw）、过期工具句柄警告（Hermes）和 MCP 权限问题（ZeroClaw）表明插件生态的增长速度超过了安全与性能保障措施。**插件缓存、沙箱化和审批 UX 是所有项目的共同未满足需求。**

### 7. 更新机制需要重新思考
OpenClaw 的 npm 更新期间 Gateway 停机约 19 分钟是生产部署风险，影响企业运维人员。这种模式——更新机制比应用本身更慢、更具破坏性——可能推动运维人员转向容器化部署或 Hermes 式的应用分发模式。

---

*本跨项目分析基于 2027-01-02 OpenClaw、Hermes Agent、IronClaw、QwenPaw 和 ZeroClaw 的 GitHub 活动数据综合整理。除非另有说明，所有指标均反映最近 24 小时内的活动情况。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all text content while preserving the structure exactly
2. Keep URLs, issue numbers, version tags, etc. as-is
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: "Hermes Agent Project Digest" → "Hermes Agent 项目简报"
Date: "January 2, 2027" → "2027年1月2日"

Section 1: "Today's Overview" → "今日概览"
Section 2: "Releases" → "版本发布"
Section 3: "Project Progress" → "项目进展"
Section 4: "Community Hot Topics" → "社区热点"
Section 5: "Bugs & Stability" → "缺陷与稳定性"
Section 6: "Feature Requests & Roadmap Signals" → "功能需求与路线图信号"
Section 7: "User Feedback Summary" → "用户反馈总结"
Section 8: "Backlog Watch" → "待办事项关注"

I need to translate all the content while maintaining the technical register and preserving all formatting, tables, links, and code references.

Let me go through this carefully:
</think>


# Hermes Agent 项目简报

## 2027年1月2日

---

## 1. 今日概览

Hermes Agent 以强劲的开发势头进入2027年，**v1.1.3** 已于1月1日发布——这是一次补丁版本，整合了自 v1.1.2 以来的 1,691 个 PR，覆盖所有分发渠道。过去24小时活动频繁，50个 issue 和 50个 PR 有更新，显示维护和功能开发均处于活跃状态。项目健康度良好：5个 PR 已合并/关闭，11个 issue 已解决，同时仍有39个 issue 和45个 PR 处于活跃状态。缺陷修复（多处标记为 P1-P2 严重级别）、性能优化和功能新增的组合，表明项目在平衡稳定性与持续演进。

---

## 2. 版本发布

### v1.1.3（2027年1月1日发布）
**发布地址：** [NousResearch/hermes-agent Releases](https://github.com/NousResearch/hermes-agent/releases)

**关键信息：**
- **类型：** 补丁版本
- **范围：** 自 v1.1.2 以来合并了 1,691 个 PR
- **已更新分发渠道：**
  - 桌面应用（macOS .dmg/.zip、Windows 安装包、Linux AppImage）
  - Microsoft Store 应用
  - CLI
  - Docker 镜像
  - Hermes Cloud

**本次发布无破坏性变更或迁移说明。**

### Canary 构建
今日还发布了两个 canary 构建：
- `canary.20270101T192859Z-v1.1.3`
- `canary.20270101T064715Z-v1.1.2`

---

## 3. 项目进展

### 已合并/关闭的 PR（5个）

| PR | 描述 | 组件 |
|----|------|------|
| [#121378](https://github.com/NousResearch/hermes-agent/pull/121378) | 原地压缩未结束插件上下文引擎的会话 | 压缩 |
| [#51089](https://github.com/NousResearch/hermes-agent/issues/51089) | 会话恢复丢失进行中的工具循环或压缩状态 | 会话 |
| [#51282](https://github.com/NousResearch/hermes-agent/issues/51282) | Discord DM 语音消息 TTS 自动回复修复 | 网关/语音 |
| [#51046](https://github.com/NousResearch/hermes-agent/issues/51046) | Telegram BotCommand 菜单描述的 i18n 支持 | 消息 |
| [#171521](https://github.com/NousResearch/hermes-agent/issues/171521) | 状态栏硬件项仅显示多 GPU 主机上的第一个 GPU | CLI |

### 推进中的活跃 PR（重点项）

| PR | 描述 | 影响 |
|----|------|------|
| [#181818](https://github.com/NousResearch/hermes-agent/pull/181818) | **桌面端 SSH 清理修复** — 停止遗留孤儿 SSH 进程并防止快速重连循环 | 关键桌面端 |
| [#175684](https://github.com/NousResearch/hermes-agent/pull/175684) | **持久化回滚机制** — 对格式错误数据优雅降级并返回 `AuthorityRefusal` | 安全/稳定性 |
| [#173532](https://github.com/NousResearch/hermes-agent/pull/173532) | **更新重启时保留沙箱** — 修复 desktop-electron 审计报告的13项安全发现 | 安全 |
| [#181831](https://github.com/NousResearch/hermes-agent/pull/181831) | **Cron 报告截断处理** — 将安全过滤器截断的报告保留为不完整状态 | 可靠性 |
| [#176833](https://github.com/NousResearch/hermes-agent/pull/176833) | **性能：惰性沙箱流** — 冷启动探测快12.3倍 | 性能 |
| [#181724](https://github.com/NousResearch/hermes-agent/pull/181724) | **Linux 版 Hermes Light 中添加/移除本地代理** | 桌面端/Linux |
| [#153378](https://github.com/NousResearch/hermes-agent/pull/153378) | **MCP `${latest:<glob>}` 解析** — 版本无关的服务器路径 | 工具/MCP |

---

## 4. 社区热点

### 按讨论热度排序的活跃 Issue

| # | Issue | 评论数 | 主题 |
|---|-------|--------|------|
| [#48689](https://github.com/NousResearch/hermes-agent/issues/48689) | `hermes doctor` 报告过期的 npm 漏洞并误报 gemini API 密钥无效 | 7 | 诊断可靠性 |
| [#144581](https://github.com/NousResearch/hermes-agent/issues/144581) | 原地压缩在重载后破坏图像轮次用户行 | 7 | 会话数据完整性 |
| [#175511](https://github.com/NousResearch/hermes-agent/issues/175511) | 压缩摘要引用导致工具结果被丢弃 | 6 | 上下文压缩逻辑 |
| [#181529](https://github.com/NousResearch/hermes-agent/issues/181529) | 桌面端第一方生成式 UI（富答案卡片） | 5 | UI 增强 |
| [#51079](https://github.com/NousResearch/hermes-agent/issues/51079) | 通过 IPC 向运行中会话发送消息的 CLI 命令 | 2 👍 | 开发者工具 |

### 潜在需求分析

**1. 会话完整性（Issue #48689、#144581、#175511）**
压缩和会话相关问题的聚集表明，用户重度依赖包含复杂上下文（图像、工具结果、摘要）的长时间对话。用户需要在重启和压缩后对会话状态持久化有足够信心。

**2. 桌面端富 UI（Issue #181529）**
用户请求类似 ChatGPT 的交互式答案卡片，反映了对信息密度和可读性的需求提升。这是一个重要的 UX 差异化请求。

**3. 跨平台 IPC（Issue #51079）**
开发者高级用户希望将 Hermes 与外部脚本和工具集成，暗示其被用作自动化中心，而不仅仅是一个聊天机器人。

---

## 5. 缺陷与稳定性

### 严重/高优先级缺陷（P1-P2）

| 优先级 | Issue | 组件 | 状态 | 修复 PR |
|--------|-------|------|------|---------|
| **P2** | [#48689](https://github.com/NousResearch/hermes-agent/issues/48689) | CLI/认证 | Open | — |
| **P2** | [#144581](https://github.com/NousResearch/hermes-agent/issues/144581) | 会话/压缩 | **已关闭** | [#121378](https://github.com/NousResearch/hermes-agent/pull/121378) |
| **P2** | [#167667](https://github.com/NousResearch/hermes-agent/issues/167667) | 提供商/计费 | Open | — |
| **P2** | [#51184](https://github.com/NousResearch/hermes-agent/issues/51184) | 网关/定时任务 | Open | — |
| **P2** | [#51132](https://github.com/NousResearch/hermes-agent/issues/51132) | 工具/Windows | Open | — |

### 值得关注的缺陷报告

**今日新发：**
- [#181857](https://github.com/NousResearch/hermes-agent/issues/181857) **桌面端语音聊天回声打断** — 链式语音模式在麦克风接收到扬声器声音时切断回复；临时解决方案是降低麦克风增益。确认需要声学反馈检测。

**高影响未解决问题：**
- [#167667](https://github.com/NousResearch/hermes-agent/issues/167667) **Prompt 缓存保活重放发送更短的提示词** — 导致通过 OpenRouter 使用 Claude 时重复缓存写入，可能增加成本和延迟。
- [#51184](https://github.com/NousResearch/hermes-agent/issues/51184) **LINE 适配器误报送达** — 定时任务报告成功但消息实际无法发送。
- [#51132](https://github.com/NousResearch/hermes-agent/issues/51132) **Windows computer_use 拒绝启动应用** — Agent 错误地声称"无法直接启动应用"。

### 稳定性风险
- 多处问题标记了会话状态风险（`sweeper:risk-session-state`）
- 识别到多条消息送达风险（`sweeper:risk-message-delivery`）
- 混合范围问题表明系统复杂度在增长

---

## 6. 功能需求与路线图信号

### 高关注度功能请求

| # | 请求 | 投票 | 组件 | 可能性 |
|---|------|------|------|--------|
| [#181529](https://github.com/NousResearch/hermes-agent/issues/181529) | 生成式 UI / 富答案卡片 | 5条评论 | 桌面端 | 高 |
| [#51318](https://github.com/NousResearch/hermes-agent/issues/51318) | RTL/Bidi 基于多数的检测 + 手动切换 | 3条评论 | 桌面端 | 中 |
| [#51250](https://github.com/NousResearch/hermes-agent/issues/51250) | 记忆审批的 GUI 弹窗 | 3条评论，1 👍 | 桌面端 | 中 |
| [#57664](https://github.com/NousResearch/hermes-agent/issues/57664) | 网关按主题的模型覆盖 | 3条评论，1 👍 | 网关 | 中 |
| [#78786](https://github.com/NousResearch/hermes-agent/issues/78786) | Telegram 商业账号管理 | 2条评论 | Telegram | 中 |
| [#181659](https://github.com/NousResearch/hermes-agent/pull/181659) | OpenRouter strict: false 支持可选工具输入 | 1条评论 | OpenRouter | 合并中 |
| [#180375](https://github.com/NousResearch/hermes-agent/issues/180375) | 自动驾驶模式下的多网关单窗口 | 1条评论 | 桌面端 | 低-中 |

### 预测下一版本优先级

基于 PR 活动量和 issue 参与度，近期可能的工作包括：
1. **桌面端打磨** — SSH 清理、聊天数据库恢复引导、安全过滤器 UX
2. **MCP 改进** — 版本无关的服务器解析正在推进中
3. **会话可靠性** — 持久化回滚和压缩修复表明会话稳定性工作仍在进行
4. **跨平台一致性** — Telegram/Discord 送达修复和审批协议工作

---

## 7. 用户反馈总结

### 痛点

| 痛点 | 频率 | 证据 |
|------|------|------|
| **重启/中断后会话状态丢失** | 高 | Issue #51089（已关闭）、#144581（已关闭）、#88362 |
| **诊断工具给出误报** | 中 | Issue #48689（过期漏洞、错误的 API 密钥检查） |
| **桌面端语音回声** | 新增/活跃 | Issue #181857 |
| **多 GPU 可见性受限** | 中 | Issue #171521（已关闭但问题仍存在） |
| **Windows 应用启动失败** | 中 | Issue #51132 |

### 暴露的使用场景

1. **多网关管理** — 用户运行多个 Hermes 实例，需要更好的窗口/会话切换（#180375）
2. **集群管理** — 企业用户需要跨配置文件的代理就绪检查（#51338）
3. **插件密集型工作流** — 记忆审批 UX 需要与工具审批的 GUI 保持一致（#51250）
4. **RTL 语言支持** — 阿拉伯语用户受到文本方向启发式算法的影响（#51318）

### 满意度信号
- 全平台积极开发（macOS、Windows、Linux、桌面端）
- i18n 扩展（新孟加拉语翻译 PR #51306）
- 安全审计发现正在积极修复（#173532）

---

## 8. 待办事项关注

### 需要维护者关注的长期待回复重要 Issue

| # | Issue | 存在时间 | 优先级 | 差距 |
|---|-------|----------|--------|------|
| [#51338](https://github.com/NousResearch/hermes-agent/issues/51338) | 集群级代理就绪检查 | 6个月+ | P3 | 需要确定范围 |
| [#51291](https://github.com/NousResearch/hermes-agent/issues/51291) | 跨平台类型化审批协议 | 6个月+ | P3 | 需要设计决策 |
| [#51318](https://github.com/NousResearch/hermes-agent/issues/51318) | RTL/Bidi 文本方向检测 | 6个月+ | P3 | 需要决策 |
| [#57664](https://github.com/NousResearch/hermes-agent/issues/57664) | 按主题的模型覆盖 | 6个月+ | P3 | 需要决策 |
| [#51317](https://github.com/NousResearch/hermes-agent/pull/51317) | 使缓存的终端环境失效 | 6个月+ | P2 | 需要 review |
| [#60031](https://github.com/NousResearch/hermes-agent/pull/60031) | 流式指数退避重试 | 6个月+ | P2 | 需要 review |

### 需要处理的陈旧 PR

| # | PR | 存在时间 | 描述 | 阻塞 |
|---|-----|----------|------|------|
| [#60031](https://github.com/NousResearch/hermes-agent/pull/60031) | 流式重试/退避修复 | 6个月 | P2，优先级-4 | 流式稳定性 |
| [#51310](https://github.com/NousResearch/hermes-agent/pull/51310) | 异步委托状态写入器 | 6个月 | P3，优先级-1 | 委托仪表板 |
| [#156495](https://github.com/NousResearch/hermes-agent/pull/156495) | MCP 应用专属工具排除 | 2个月+ | P3，安全 | 工具 schema 正确性 |
| [#51317](https://github.com/NousResearch/hermes-agent/pull/51317) | 终端环境缓存失效 | 6个月 | P2 | 运行时一致性 |

---

## 汇总指标

| 指标 | 数值 |
|------|------|
| 活跃 Issue | 39 |
| 已关闭 Issue（24小时） | 11 |
| 开放 PR | 45 |
| 已合并/关闭 PR | 5 |
| 新版本 | 1（v1.1.3）+ 2个 canary |
| 严重缺陷（P1-P2） | 8个未解决 |
| 功能请求（P3） | 12+ 个活跃 |

---

*简报生成日期：2027年1月2日。数据来源：NousResearch/hermes-agent GitHub 活动。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:
1. Translate all the English text to Simplified Chinese
2. Keep all formatting (headings, tables, lists, etc.)
3. Keep all URLs, links, numbers, code references, etc. as-is
4. Use natural technical Chinese register
5. Output ONLY the translation, no preamble or explanation
6. No markdown fences around the whole output

Let me carefully translate this:

**1. Today's Overview**
Today's Overview → 今日概览

"QwenPaw shows high development activity on January 2nd with 12 PRs updated and 5 issues active in the last 24 hours." → "2027年1月2日，QwenPaw 开发活跃度高，过去24小时内有12个 PR 更新、5个 issues 处于活跃状态。"

"The project is primarily focused on bug fixing and stability improvements, particularly around cron job scheduling, UI component stability, and session management." → "项目主要聚焦于缺陷修复和稳定性改进，尤其是 cron 作业调度、UI 组件稳定性和会话管理方面。"

"No new releases were published today." → "今日未发布新版本。"

"The latest release remains v2.3.1.post1 (2026-12-25)." → "最新版本仍为 v2.3.1.post1（2026年12月25日）。"

"No new releases were published today. The latest release remains v2.3.1.post1 (2026-12-25)." → "今日未发布新版本，最新版本仍为 v2.3.1.post1（2026年12月25日）。"

"Community contributors are actively addressing several interrelated bugs—particularly around the cron update functionality where --repeat-count was being silently discarded—suggesting a coordinated effort to improve reliability before the next release." → "社区贡献者正在积极解决多个关联的 bug，尤其是 cron 更新功能中 --repeat-count 被静默丢弃的问题，表明团队正在为下一版本发布前协同提升可靠性。"


"代码审查正在进行中，尚未进行最终合并，今日只有1个已关闭的 PR（可能已合并）。"

---

**2. Releases**
今日未发布新版本，最新版本仍为 v2.3.1.post1（2026年12月25日）。

**3. Project Progress**

The merged PR #9605 addresses a critical cron bug by requiring explicit --repeat-end-type count validation, preventing silent data loss during job updates. The fix validates the merged schedule before making PUT requests and preserves valid partial updates. Additionally, PR #9606 is being prepared to further address cron update handling. 核心问题集中在三个方面：cron调度的可靠性（多个PR处理同一问题）、UI稳定性（焦点丢失、自动刷新）以及Shell工具的改进。此外还有运行时启动和会话/转录处理的相关修复正在进行中。

社区热点主要集中在三个活跃的issues上。Feature请求获得了最高评论数，表明对架构演进的需求强烈。用户报告了宿主前端的输入焦点丢失问题，根源在于重新渲染过程中的JS文件处理。Cron相关的bug涉及重复计数在更新时被无声丢弃，这个严重问题影响了主版本。

会话隔离缺陷导致recall_history工具无法跨会话检索，而中文用户的反馈指向了一个需要快速解决的UI问题。

团队动态方面，Feature请求引发了架构讨论热潮，宿主前端的焦点丢失问题已通过修复PR得到解决，cron重复计数缺陷也已通过合并的修复得到处理。会话隔离bug需要进一步分类，自动刷新问题则尚未提出修复方案。关键问题集中在几个高优先级缺陷上。

cron的重复计数在主版本和v2.3.1.post1版本中被无声丢弃，导致定时任务进入无限循环，这是一个严重问题。运行时挂起发生在后台启动完成前提交聊天时，虽然已有修复PR但规模较大。question_modal中的输入焦点丢失问题已通过修复PR得到解决。此外还有recall历史功能的跨会话搜索问题。

控制台在消息发送和流式传输过程中出现不规律的自动刷新，Shell工具在1 MiB处截断命令输出，导致关键错误信息丢失。

新功能方面，动态团队组装而非固定组织结构的提案获得了较多关注。

根据PR活动和issue模式，下一版本可能专注于稳定性修复（cron验证、运行时初始化、UI稳定性）、每作业推理控制功能以及shell工具的输出处理改进。

控制台的性能优化也在进行中。

用户反馈显示几个痛点：cron可靠性问题导致企业用户无法信任定时任务，UI输入不稳定迫使频繁手动操作，跨会话搜索与文档描述不符，Shell输出截断丢失关键错误信息。

使用场景涵盖定时任务管理、多会话工作流和多代理协作。

积极的一面是快速的问题响应（#9604当天就有修复PR）和活跃的社区贡献（今日有5位首次贡献者），尽管存在bug，但开发者参与度仍然很高。

待处理的issue中，#9527需要架构讨论，#9598和#9602还没有修复PR。长期运行的项目包括#8476的每作业推理控制（约65天）和#8770的运行时启动修复（约47天）。建议优先审查这两个项目。

现在需要将整篇文档翻译成中文，保持所有格式和代码引用不变，使用自然的技术术语表达。
</think>


# QwenPaw 项目日报 — 2027-01-02

---

## 1. 今日概览

2027年1月2日，QwenPaw 开发活跃度高，过去24小时内有 **12 个 PR 更新**、**5 个 issues 处于活跃状态**。项目主要聚焦于缺陷修复和稳定性改进，尤其是 cron 作业调度、UI 组件稳定性和会话管理方面。今日未发布新版本。社区贡献者正在积极解决多个关联的 bug——尤其是 cron 更新功能中 `--repeat-count` 被静默丢弃的问题——表明团队正在为下一版本发布前协同提升可靠性。今日未见合并的 PR（1 个 closed，可能已合并），说明代码审查正在进行而非最终定稿。

---

## 2. 版本发布

**今日无新版本发布**。最新版本仍为 **v2.3.1.post1**（2026年12月25日）。

---

## 3. 项目进展

### 已合并/已关闭的 PR（1 项）
| PR | 作者 | 描述 |
|----|--------|-------------|
| [#9605](https://github.com/agentscope-ai/QwenPaw/pull/9605) | 2002yang | fix(cli): reject repeat limits cron update would silently drop — 通过要求 `--repeat-end-type count` 来修复 cron `--repeat-count` 验证问题 |

### 审核中的开放 PR（11 项）
| PR | 作者 | 规模 | 描述 |
|----|--------|------|-------------|
| [#9607](https://github.com/agentscope-ai/QwenPaw/pull/9607) | yy666261 | M | fix(cli): validate repeat limits during cron updates — 在 PUT 请求前验证合并后的调度计划，保留有效的部分更新 |
| [#9606](https://github.com/agentscope-ai/QwenPaw/pull/9606) | M47E1 | L | fix(console): stabilize custom tool renderer component references — 修复 #9604 中输入框失焦问题 |
| [#9603](https://github.com/agentscope-ai/QwenPaw/pull/9603) | kozure | L | fix(shell): bounded, ordered, exit-coded command output — 解决 1 MiB 捕获限制导致的截断问题 |
| [#9601](https://github.com/agentscope-ai/QwenPaw/pull/9601) | lcq225 | M | fix(creator/json_pointer): reject non-RFC 6901 array indices |
| [#9597](https://github.com/agentscope-ai/QwenPaw/pull/9597) | kaiyue-ai | M | perf(tools): load run_tool_batch syntax and examples on demand |
| [#9557](https://github.com/agentscope-ai/QwenPaw/pull/9557) | shadowabi | M | perf(console): cache session timestamp formatter and memoize the switch menu |
| [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | jerry1993-tech | XL | fix(runtime): reject chats until background startup completes |
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | jerry1993-tech | L | feat(jobs): add thinking_level to JobRuntimeSpec for per-job reasoning control |
| [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) | Jiayze | S | fix(cli): publish the bound port before standalone app startup |
| [#9229](https://github.com/agentscope-ai/QwenPaw/pull/9229) | Jiayze | M | fix(console): keep MCP tool permissions open while saving |
| [#9057](https://github.com/agentscope-ai/QwenPaw/pull/9057) | Jiayze | M | fix(plugins): warn when stale tool handles are rejected |

**主要主题：**
- **Cron 可靠性**：两个 PR（#9605 已合并、#9607 开放中）解决调度作业更新中的静默数据丢失问题
- **UI 稳定性**：焦点修复（#9606）和性能优化（#9557、#9597）
- **Shell 工具健壮性**：有界输出处理（#9603）
- **运行时初始化**：防止启动期间的挂起（#8770）

---

## 4. 社区热点

### 评论最多的活跃 Issues

| Issue | 作者 | 评论数 | 摘要 |
|-------|--------|----------|---------|
| [#9527](https://github.com/agentscope-ai/QwenPaw/issues/9527) | djj532 | 3 | **[Feature] Support Task- and Phase-Driven Ephemeral Agent Teams** — 提议用动态任务驱动型团队取代静态组织架构角色定义。评论数最高，表明社区对架构演进有强烈兴趣。 |
| [#9604](https://github.com/agentscope-ai/QwenPaw/issues/9604) | One-sixth | 2 | **[Bug] QwenPaw宿主前端 bug：question_modal 输入时编辑框随机失焦** — 中文用户反馈文本输入时 5–15 秒随机失焦；根本原因已定位到 `console/assets/index-D9pgOvV5.js` 的重新渲染。修复 PR #9606 已开放。 |
| [#9600](https://github.com/agentscope-ai/QwenPaw/issues/9600) | yy666261 | 2 | **[Bug] cron update silently drops --repeat-count** — 确认影响 `main` 和 `v2.3.1.post1` 的 bug；静默将有界调度转为无界。相关 PR：#9605（已合并）和 #9607（开放中）。 |
| [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602) | yAass2468 | 1 | **[Bug] per-session transcript 后 recall_history 无法跨会话检索** — 会话隔离 bug：`recall_history` 仅搜索当前会话而非文档所述的所有会话。与声明行为相悖。 |
| [#9598](https://github.com/agentscope-ai/QwenPaw/issues/9598) | josec403 | 1 | **[Feature] Console web UI randomly auto-refreshes** — 在发送消息/流式传输期间出现不规律自动刷新。全新环境复现。 |

**潜在需求分析：**
- **架构灵活性**：#9527 表明用户需要比固定角色层级更动态的智能体编排方式
- **调度可靠性**：cron bug 表明依赖调度作业的企业用户需要更强的验证机制
- **UI 可预期性**：多个 UI bug 表明 Web 控制台需要更严格的稳定性测试

---

## 5. Bug 与稳定性

### 严重问题（高优先级）

| Issue/PR | 类型 | 描述 | 状态 |
|----------|------|-------------|--------|
| [#9600](https://github.com/agentscope-ai/QwenPaw/issues/9600) / [#9605](https://github.com/agentscope-ai/QwenPaw/pull/9605) | 严重 | cron `--repeat-count` 被静默丢弃 → 调度作业进入无限循环 | 修复已合并 |
| [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | 严重 | 启动前提交聊天时运行时挂起 | PR 开放中（规模/XL） |
| [#9604](https://github.com/agentscope-ai/QwenPaw/issues/9604) / [#9606](https://github.com/agentscope-ai/QwenPaw/pull/9606) | 中等 | question_modal 中随机输入失焦 | 修复 PR 开放中 |

### 中等问题

| Issue/PR | 类型 | 描述 | 状态 |
|----------|------|-------------|--------|
| [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602) | 中等 | `recall_history` 仅搜索当前会话数据库而非所有会话 | 开放中，需分类 |
| [#9598](https://github.com/agentscope-ai/QwenPaw/issues/9598) | 中等 | 流式传输期间 UI 随机自动刷新 | 开放中 |
| [#9603](https://github.com/agentscope-ai/QwenPaw/pull/9603) | 中等 | Shell 工具在 1 MiB 处截断命令输出（丢失 traceback/错误信息） | PR 开放中 |

**稳定性评估：** 项目有 3 个确认的严重 bug（2 个已有修复合并/开放中），表明正在积极修复。cron 调度问题对生产部署尤为值得关注。

---

## 6. 功能请求与路线图信号

### 活跃中的功能请求

| Issue | 作者 | 摘要 | 社区关注度 |
|-------|--------|---------|-------------------|
| [#9527](https://github.com/agentscope-ai/QwenPaw/issues/9527) | djj532 | Task- and Phase-Driven Ephemeral Agent Teams — 动态团队组建而非静态组织架构 | 高（3 条评论） |
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | jerry1993-tech | cron 作业的 per-job `thinking_level` 控制 | PR 审核中 |

**路线图预测：**
根据 PR 活动和问题模式，下一版本可能聚焦于：
1. **稳定性修复** — cron 验证、运行时初始化、UI 稳定性
2. **Per-job 推理预算** — `thinking_level` 特性（#8476）看起来接近可合并状态
3. **Shell 工具改进** — 有界输出处理以获得更好的错误可见性
4. **性能优化** — 按需加载（#9597）和控制台记忆化（#9557）

临时智能体团队提案（#9527）代表了一个可能影响未来版本的重要架构方向，但需要大量设计工作。

---

## 7. 用户反馈摘要

### 痛点报告

| 类别 | Issue | 用户影响 |
|----------|-------|-------------|
| **Cron 可靠性** | `--repeat-count` 被静默丢弃 | 企业用户无法信任调度作业终止；存在失控作业风险 |
| **UI 输入稳定性** | 文本输入失焦 | 用户体验差；每 5–15 秒被迫手动重新点击 |
| **跨会话搜索** | `recall_history` 仅限当前会话 | 与文档描述不符；破坏依赖历史搜索的工作流 |
| **输出截断** | Shell 工具在 1 MiB 处切断 | 关键调试信息（traceback）丢失 |

### 观察到的使用场景

- **调度作业管理**：用户高度依赖 cron 功能进行生产自动化
- **多会话工作流**：用户维护约 618 个会话数据库，表明复杂的长期运行项目
- **插件生态**：MCP 工具权限管理显示活跃的插件集成

**满意度指标：** 活跃的社区贡献（今日注意到 5 位首次贡献者）表明尽管存在 bug，开发者参与度依然很高。#9604 的快速响应（当日即有修复 PR #9606）表明维护响应性强。

---

## 8. 待办事项关注

### 需要维护者关注的问题（>3 天无 PR）

| Issue | 存在时间 | 摘要 | 优先级 |
|-------|-----|---------|----------|
| [#9527](https://github.com/agentscope-ai/QwenPaw/issues/9527) | 5 天 | Task- and Phase-Driven Ephemeral Agent Teams — 需要架构讨论 | 高（功能方向） |
| [#9598](https://github.com/agentscope-ai/QwenPaw/issues/9598) | 1 天 | UI 自动刷新 — 尚无修复 PR | 中 |
| [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602) | 1 天 | recall_history 跨会话 bug — 尚无修复 PR | 中 |

### 长期运行的 PR

| PR | 存在时间 | 状态 | 备注 |
|----|-----|--------|-------|
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | 约65天 | 开放中 | Per-job reasoning control；等待审核 |
| [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | 约47天 | 开放中 | 运行时启动修复；需要最终审核 |

**建议行动：** 优先审核 #8770（影响用户体验的运行时挂起）和 #8476（接近就绪的特性）。

---

*日报数据来源：agentscope-ai/QwenPaw GitHub 仓库，2027年1月2日*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this English technical report about the ZeroClaw project into Simplified Chinese. I need to:

1. Translate the content while preserving the Markdown structure
2. Keep URLs, code references, issue numbers, etc. as-is
3. Use natural technical Chinese register
4. Output ONLY the translation with no preamble or explanation

Let me translate section by section:

## 1. Today's Overview
- High engineering velocity → 高工程吞吐量/高开发活跃度
- demonstrations → 表现出
- velocity → 活跃度
- 50 PR updates and 26 issue updates → 50 个 PR 更新，26 个 Issue 更新
- No new releases today → 今天无新版本发布
- A new security advisory (RUSTSEC-2026-0752) was flagged by CI → CI 标记了一条新的安全告警 (RUSTSEC-2026-0752)
- several high-severity bugs remain open → 多个高危缺陷仍处于开放状态
- regression stabilization → 回归稳定性保障
- ongoing feature development → 持续的功能开发

Let me continue translating the rest...
</think>


# ZeroClaw 项目日报 — 2027-01-02

## 1. 今日概览

ZeroClaw 在过去 24 小时内继续保持高开发活跃度，共产生 **50 次 PR 更新**和 **26 次 Issue 更新**。项目在频道接入（Telegram、WhatsApp、Mattermost）、Web 控制台、运行时和配置子系统等方面均表现出强劲的开发势头。值得注意的是，**今天合并/关闭了 5 个 PR**，其中包括 Telegram 语音消息处理和 macOS CLI 签名修复。今天未发布新版本，之前已打包的主要功能（Live 模型切换、SOP 抽取、Goal Mode 第 4 轮迭代）目前在 `master` 分支上暂存。CI 标记了**一条新的安全告警（RUSTSEC-2026-0752）**，同时仍有多个高危缺陷处于开放状态——这表明团队在持续推进功能开发的同时，也在优先处理回归稳定性问题。

---

## 2. 版本发布

**今天无新版本发布。** 最新已发布的版本仍为此前打包的版本。当前项目处于活跃的预发布开发阶段，重大功能（Live 模型切换、SOP 抽取、Goal Mode 第 4 轮迭代）已在 `master` 分支就绪待发。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 作者 | 描述 | 规模 |
|----|------|------|------|
| [#13954](https://github.com/zeroclaw-labs/zeroclaw/pull/13954) | JordanTheJet | **fix(release): pass macOS CLI requirements inline to codesign** — 修复了 `codesign -R` 参数解析问题，通过 `=` 为需求参数加前缀；防止 CLI 将策略文本误认为文件路径 | XS |
| [#12597](https://github.com/zeroclaw-labs/zeroclaw/issues/12597) | Safal-Ghimire | **[Bug]: Telegram 频道在语音消息转录失败后停止接收消息** — 通过相关修复确保转录失败时 offset 仍能正常推进 | — |

### 活跃开发中的 PR（开放状态）

**跨领域架构重构：**
- [#13665](https://github.com/zeroclaw-labs/zeroclaw/pull/13665) — **refactor(sop): extract crates/zeroclaw-sop from zeroclaw-runtime** (JordanTheJet, size:L) — 继续推进 crate 拆分计划，将 SOP 引擎/审批/触发器和日历模块从 runtime 中迁出
- [#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881) — **feat(goal): account for provider attempts across Goal execution** (vrurg, size:XL, stacked) — Goal Mode V1 第 4 轮迭代（共 17 轮），已同步最新上游分支

**Web 控制台与用户体验：**
- [#13912](https://github.com/zeroclaw-labs/zeroclaw/pull/13912) — **feat(web): separate chat model choices from agent defaults** (JordanTheJet, size:XL) — 支持运维人员在不覆盖 agent 默认配置的前提下测试 provider 配置
- [#13940](https://github.com/zeroclaw-labs/zeroclaw/pull/13940) — **refactor(web): consolidate shared styles and simplify Tailwind classes** (yanchenko, size:XL)
- [#13949](https://github.com/zeroclaw-labs/zeroclaw/pull/13949) — **fix(web): close ComboBox menus after selection** (yanchenko, size:S)
- [#13951](https://github.com/zeroclaw-labs/zeroclaw/pull/13951) — **fix(web): restore missing dashboard translations** (yanchenko, size:S)
- [#13952](https://github.com/zeroclaw-labs/zeroclaw/pull/13952) — **fix(ci): avoid duplicate dashboard test runs** (yanchenko, size:XS)

**频道功能改进：**
- [#13956](https://github.com/zeroclaw-labs/zeroclaw/pull/13956) — **refactor(telegram): extract text formatting and chunking** (yanchenko) — 模块化 Markdown 到 HTML 的转换逻辑及消息分块逻辑
- [#13955](https://github.com/zeroclaw-labs/zeroclaw/pull/13955) — **fix(channels): read ClawdTalk dial response from Telnyx data envelope** (kstanghere, size:S)
- [#13944](https://github.com/zeroclaw-labs/zeroclaw/pull/13944) — **feat(channels): default replies to partial streaming** (atheerium, size:XS) — `StreamMode` 现在默认使用 `Partial` 模式以支持草稿可编辑
- [#13953](https://github.com/zeroclaw-labs/zeroclaw/pull/13953) — **fix(channels): keep original casing of link-enricher titles** (pgqihere, size:XS)
- [#13947](https://github.com/zeroclaw-labs/zeroclaw/pull/13947) — **fix(channels/git): parse Gitea releases with created_at and published_at** (pgqihere, size:XS)

**运行时与配置：**
- [#13387](https://github.com/zeroclaw-labs/zeroclaw/pull/13387) — **feat(daemon): expand bounded V4 file updates** (JordanTheJet, size:XL)
- [#13349](https://github.com/zeroclaw-labs/zeroclaw/pull/13349) — **fix(rpc): apply provider profile edits between turns** (JordanTheJet, size:XL)
- [#13778](https://github.com/zeroclaw-labs/zeroclaw/pull/13778) — **fix(runtime): refuse removed provider profile instead of using agent's key** (JordanTheJet, size:L)
- [#13950](https://github.com/zeroclaw-labs/zeroclaw/pull/13950) — **fix(memory): don't split datasheet chunks on # lines inside code fences** (pgqihere, size:XS)
- [#13945](https://github.com/zeroclaw-labs/zeroclaw/pull/13945) — **fix(plugins): report failed recovery finish after remove refusals** (atheerium, size:S)
- [#13943](https://github.com/zeroclaw-labs/zeroclaw/pull/13943) — **fix(config): percent-decode SOCKS5 proxy credentials for WebSockets** (pgqihere, size:XS)

**工具与 Provider：**
- [#13789](https://github.com/zeroclaw-labs/zeroclaw/pull/13789) — **feat(tools): add Seltz web search provider** (matteopietra, size:L) — 新增 Seltz 作为可选的 `web_search_tool` provider

---

## 4. 社区热门话题

### 讨论最活跃的议题

**1. [RFC: 运算符托管出站凭证的 scoped 使用方案](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** — 33 条评论
- **状态：** 开放 | **标签：** `needs-maintainer-review`, `type:rfc`, `topic:identity-access`
- **作者：** CastelloBrancoTecnologia | 创建于：2026-11-14
- **信号：** 社区对凭证委托的安全架构表现出强烈关注。运算符希望在不向模型、对话或技能文本暴露底层凭证的前提下授权 agent。这是一个重大的安全模型变更，需要维护者最终确认。

**2. [恢复基于 token 预算的主动上下文压缩](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)** — 8 条评论
- **状态：** 开放 | **标签：** `priority:p1`, `status:in-progress`
- **作者：** danieliyahu1 | 创建于：2026-09-11
- **信号：** 用户反馈上下文压缩功能在 v0.8.5 中被移除，目前仅保留基于消息数量的裁剪。基于 token 预算的压缩功能缺失，导致长对话场景下行为退化。

**3. [移除或实现失效的 context/history 配置项](https://github.com/zeroclaw-labs/zeroclaw/issues/10781)** — 8 条评论
- **状态：** 开放 | **标签：** `priority:p2`, `status:in-progress`
- **作者：** danieliyahu1 | 创建于：2026-09-11
- **信号：** 多项配置项（`context_compression.*`、`keep_recent`、`collapse_tool_results`、`keep_tool_context_turns`）处于失效状态——用户设置了这些参数但得不到预期行为。社区要求要么实现功能，要么移除这些配置项。

**4. [WhatsApp Web @提及双向失效](https://github.com/zeroclaw-labs/zeroclaw/issues/10976)** — 7 条评论
- **状态：** 开放 | **标签：** `priority:p2`, `channel:whatsapp`
- **作者：** coderbuzz | 创建于：2026-09-19
- **信号：** 持续影响群组使用体验的频道级 bug。入站 @提及显示为裸露的 JID 数字；出站 @提及缺少 `mentionedJid`。与 [#12598](https://github.com/zeroclaw-labs/zeroclaw/issues/12598) 中 WhatsApp 引用回复功能请求相关。

**5. [cron_run 缺少递归/自调用防护](https://github.com/zeroclaw-labs/zeroclaw/issues/13522)** — 6 条评论（已关闭）
- **状态：** 已关闭 | **标签：** `risk:medium`
- **作者：** ikelvingo | 创建于：2026-12-19
- **信号：** 真实案例：每日 prompt cron 任务在 agent 可以调用 `cron_add`/`cron_update`/`cron_run` 且没有深度限制时触发了无限循环。

**6. [持久化 ACP 回合失败记录（daemon RPC 路径）](https://github.com/zeroclaw-labs/zeroclaw/issues/10673)** — 6 条评论
- **状态：** 开放 | **标签：** `priority:p1`, `risk:medium`, `channel:acp`
- **作者：** Audacity88 | 创建于：2026-09-07
- **信号：** 延续 #9333/#9378 的工作；Code 面板功能因此受阻。这是一个长期运行的跨代码路径持久化 bug 的最后一个环节。

---

## 5. 缺陷与稳定性

按严重程度和时效排序：

| 严重级别 | Issue | 描述 | 对应修复 PR |
|----------|-------|------|-------------|
| **S1** | [#9859](https://github.com/zeroclaw-labs/zeroclaw/issues/9859) | **distroless release 镜像缺少 `sh` 导致 webhook 失效** — `runtime.shell` 失败；`/webhook` 返回 LLM 请求错误 | 暂无 |
| **S1** | [#12597](https://github.com/zeroclaw-labs/zeroclaw/issues/12597) | **语音消息转录失败后 Telegram 频道停止接收消息** — offset 始终不推进，后续消息全部卡住 | 已合并 |
| **S1** | [#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) | **daemon RPC 路径上 ACP 回合失败记录的持久化（ZeroCode）** — Code 面板用户的工作流受阻 | 暂无 |
| **S2** | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | **缺少基于 token 预算的主动上下文压缩** — 长会话场景下行为退化 | 进行中 |
| **S2** | [#13522](https://github.com/zeroclaw-labs/zeroclaw/issues/13522) | **cron_run 缺少递归/自调用防护** — 已报告真实无限循环案例 | 已关闭 |
| **S2** | [#13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) | **远程配置变更无法重载 daemon** — 错误引用了不存在的 `zeroclaw reload` 命令 | 暂无 |
| **S2** | [#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718) | **Telegram 在模型同时输出 tool_call 和 content 时发送重复消息** | 已合并 |
| **S3** | [#10976](https://github.com/zeroclaw-labs/zeroclaw/issues/10976) | **WhatsApp @提及入站/出站均失效** | 暂无 |
| **S3** | [#12483](https://github.com/zeroclaw-labs/zeroclaw/issues/12483) | **Windows CI 测试 `a_stopped_gateway_releases_its_port_before_its_drain_ends` 持续失败** | 暂无 |

### 安全告警

**⚠️ [RUSTSEC-2026-0752 已标记](https://github.com/zeroclaw-labs/zeroclaw/issues/13934)** — CI 漏洞扫描于 2027-01-01 触发。高风险。RUSTSEC 完整告警详情待发布；项目团队已通过 `github-actions[bot]` 收到通知。

---

## 6. 特性请求与路线图信号

### 高优先级特性开发进展

| 特性 | Issue/PR | 作者 | 优先级 | 状态 |
|------|----------|------|--------|------|
| V4 上 Live 模型切换 | [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) / [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336) | JordanTheJet | — | 已合并 |
| Shell V1 审批策略 | [#10339](https://github.com/zeroclaw-labs/zeroclaw/issues/10339) | Audacity88 | P1 | 追踪 issue 已建立 |
| ACP 会话的 Memory 连续性 | [#10570](https://github.com/zeroclaw-labs/zeroclaw/issues/10570) | Audacity88 | P2 | 追踪 issue 已建立 |
| 会话级 Prompt 附件 | [#10405](https://github.com/zeroclaw-labs/zeroclaw/issues/10405) | Audacity88 | P2 | 追踪 issue 已建立 |
| Seltz 网络搜索 Provider | [#13789](https://github.com/zeroclaw-labs/zeroclaw/pull/13789) | matteopietra | — | PR 开放中 |

### 今日新建的特性请求

- **[#13946](https://github.com/zeroclaw-labs/zeroclaw/issues/13946)** — **Web 端聊天会话选择器隐藏了频道接入的会话（Telegram、Slack 等）** — 配对后用户无法从 Web 控制台切换到 Telegram 会话
- **[#13942](https://github.com/zeroclaw-labs/zeroclaw/issues/13942)** — **为 CodingCliExecutor 添加可选的远程 KVM microVM 后端（ChronoVM）** — 硬件隔离的 Linux 6.12 执行环境，无需本地 Docker 守护进程
- **[#13266](https://github.com/zeroclaw-labs/zeroclaw/issues/13266)** — **在 Mattermost 频道中下载并转发文件附件** — 用户希望 agent 能够访问 Mattermost 频道中的文件附件

### 近期可能的推进目标

基于活跃 PR 和追踪 issue 的进展态势：
1. **Goal Mode V1 完成**（当前第 4/17 轮迭代）
2. **SOP crate 抽取**（持续推进 crate 拆分计划）
3. **Web 控制台模型选择器分离**
4. **失效配置项的处理**（实现或移除）

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 严重程度 |
|------|------|----------|
| **频道可靠性** | WhatsApp @提及自 9 月起失效；Telegram 重复消息和语音消息卡顿导致用户可感知的服务中断 | 高 |
| **配置混乱** | 多个配置项失效导致用户误解；上下文压缩自 v0.8.5 起缺失 | 中 |
| **Windows CI 不稳定** | 持续测试失败削弱了跨平台支持的信心 | 中 |
| **文档缺口** | stability-tiers 页面缺失；法语/日语/西班牙语/中文翻译遗留条目 | 低 |
| **远程配置限制** | SSH 无法远程重载 daemon；必须本地访问 | 中 |

### 正面信号

- **Live 模型切换已合并** — JordanTheJet 的社区请求表明用户对无需重启的运行时灵活性有强烈需求
- **新增 Web 流式响应默认配置**（`Partial` 模式）— 用户将在生成过程中看到可编辑的草稿，提升感知响应速度
- **第三方集成势头向好** — Seltz 网络搜索 Provider、ClawdTalk Telnyx 修复、Mattermost 文件转发请求表明生态持续扩展

---

## 8. 积压事项关注

需要维护者关注但近期无活动或无修复 PR 的 Issue：

| Issue | 存在时长 | 优先级 | 待解决项 |
|-------|---------|--------|----------|
| [#9859](https://github.com/zeroclaw-labs/zeroclaw/issues/9859) — distroless 缺少 `sh` | 约 5 个月 | P1 | 无 PR；webhook 功能受阻 |
| [#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) — ACP 回合持久化（daemon RPC） | 约 4 个月 | P1 | 无 PR；ZeroCode Code 面板受阻 |
| [#10339](https://github.com/zeroclaw-labs/zeroclaw/issues/10339) — Shell V1 审批策略追踪 | 约 5 个月 | P1 | 实现追踪已建立；需要协调多个 PR |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) — token 预算压缩 | 约 4 个月 | P1 | 进行中但尚未提交 PR |
| [#10976](https://github.com/zeroclaw-labs/zeroclaw/issues/10976) — WhatsApp @提及 | 约 3.5 个月 | P2 | 无 PR；影响群组使用体验 |
| [#12483](https://github.com/zeroclaw-labs/zeroclaw/issues/12483) — Windows CI 失败 | 约 1.5 个月 | S3 | 无 PR；持续回归 |
| [#12078](https://github.com/zeroclaw-labs/zeroclaw/issues/12078) — 文档翻译遗留条目 | 约 2 个月 | Good first issue | 4 种语言共 177 个待处理条目 |

---

*本日报基于 ZeroClaw（zeroclaw-labs/zeroclaw）2027-01-02 的 GitHub 活动数据生成。数据来源为 GitHub Issue/PR 元数据。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*