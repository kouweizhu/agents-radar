# OpenClaw 生态日报 2026-12-04

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-03 21:44 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:

1. Translate all the text content while preserving the exact Markdown structure
2. Keep URLs, numbers, issue/PR references, usernames, version tags, file paths, and API identifiers as-is
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output only the translation with no additional commentary or markdown fences

Let me go through the document section by section and translate it carefully.

The document contains:
- Headings (## style)
- Tables with alignment rows
- Lists (| for table cells)
- Bold/italic text
- Horizontal rules (---)
- Blockquotes (>)
- Emoji
- URLs
- Code-like references like #12345

I'll translate the content while keeping all structural elements intact.

Let me translate section by section:

## 1. Today's Overview
"OpenClaw maintains extremely high activity with 500 Issues and 500 PRs updated in the past 24 hours." - This is the overview sentence

"OpenClaw 在过去 24 小时内有 500 条 Issues 和 500 条 PRs 更新，保持着极高的活跃度。"

Let me continue translating each section...

## 2. Releases
"v2026.12.2 — Released 2026-12-03"
"**Tag:** `v2026.12.2` (`8c9b2cb0`)" - Keep as-is for code formatting

"**Highlights:**"
"**Highlights:**" - 亮点

"In-place updates on tight disks - No longer requires a full copy of state during updates, eliminating disk-space failures on constrained systems"
"紧凑磁盘原地更新 - 更新过程中不再需要完整的状态副本，避免了空间受限系统的更新失败"

"Plugin advisory finalization - Plugin advisories can no longer stall update finalization"


"插件公告最终化 - 插件公告不再会阻塞更新最终化流程"

"Service-account installs - Safe ownership guidance now provided during service installation"
"服务账户安装 - 服务安装时现已提供安全的所有权指导"

## 3. Project Progress
"PRs Merged/Closed Today (218 total)"
"今日合并/关闭的 PRs（共 218 条）"

**Bug Fixes:**
**Bug 修复：**

I need to continue translating the tables and remaining content systematically. The key challenge is maintaining technical accuracy while making it read naturally in Chinese, especially for developer-oriented terminology.

For the table data, I'll translate the descriptions while keeping technical terms and identifiers in their original form. For example:
- "Keep your place when editing a queued chat message" → "编辑排队聊天消息时保持位置"
- "Bound Codex harness tool error text once" → "限制 Codex 工具错误文本一次"
- "sessions.delete orphan cleanup" → "sessions.delete 孤立清理"

The key issues to flag include session management problems where subagents lose final answers and session deletion returns inconsistent states, notification wake issues with senders being invented, and performance concerns on ARM64 systems alongside prompt-cache efficiency wasting significant tokens.

Channel integration shows Telegram dead-lettering after network failures and requireMention not gating bare slash commands. The recent v2026.12.2 release successfully addresses persistent update disk-space problems, with visible active maintenance across more than 50 open PRs and plugin catalog improvements merged through ClawHub.

For long-unanswered issues spanning months, I need to track which ones are stale versus those requiring product decisions. Critical cases include SQLite corruption needing source reproduction, prompt-cache rewriting problems affecting 21.3M tokens, and recall retention issues with nightly entry evictions. A P0 gateway blocking issue needs maintainer review, while others like the chat session naming centralization and exec approval warnings are stale and awaiting product decisions. Android notification quality of life improvements around session-aware alerts are flagged as not currently being pursued. 维护者决定
- **#181791** - 外部控制中心的安全中断恢复能力（企业级特性，针对长时间运行的代理工作）
- **#140213** - 模型策略别名机制，提供模型选择的灵活性（维护者正在评估）

**未解决问题：**
- **#103067** - 集中化聊天会话命名，定义子代理会话生命周期（需产品决策）
- **#124306** - 执行审批卡片未警告挂载点风险（需维护者审查）
- **#143206** - 梦境运行记录正常但未重试（已关闭）
- **#127195** - 十六个调用点发出相同的"启动工作中被修改"错误（需产品决策）

**待追踪：**
- **#143387** - Android通知质量：会话感知提醒（暂不推进）
- **#150635** - 短期召回保留每夜逐出条目（需产品决策）
- **#160959** - 网关因大插件阻塞数分钟（需维护者审查）
- **#162026** - Dia中标签页共享挂起（已关闭）

**标记为过期的项目：**
- **#164065** - Telegram requireMention（已关闭）
- **#194664** - Codex保护延续阻止所有后续操作（P0）
- **#137177** - @wecom/wecom-openclaw-plugin无法安装（P0）
- **#167406** - Windows MSIX 2026.9.900.0：Codex启用的网关启动饥饿主线程（P0）
- **#125764** - Telegram适配器：网络失败的出站发送在单次尝试后进入死信（P0，16条评论）
- **#154812** - 网关：V8堆外运行失控RSS导致OOM（P1）
- **#131768** - Android Talk在代理使用工具时丢弃实时会话（P1）
- **#181662** - npm更新在激活期间保持网关停止约19分钟（P1）
- **#194655** - 更新以state-migrated-no-rollback结束（P1）

**稳定性问题：**
- **#126821** - SQLite腐化在重建的原始DB上15-24小时内复发（WSL2，P0）
- **#134993** - 网关固定一个CPU核心（文件系统发现中的忙等待，P1）
- **#154104** - 4个Matrix E2EE账户的空闲网关：约50% CPU和约52 MB/分钟写入（P2）

需要维护者关注的长期未回复问题：
- **#103067** - 集中化聊天会话命名；定义子代理会话生命周期（14条评论，陈旧，需产品决策）
- **#124306** - 执行审批卡片未警告挂载点（13条评论，陈旧，需维护者审查）
- **#126821** - SQLite腐化在重建的原始DB上复发（P0，需源复现）
- **#127195** - 十六个调用点发出相同的"启动工作中被修改"错误（16条评论，陈旧，需产品决策）
- **#143017** - 提示缓存以五种方式重写前缀（21.3M令牌，P2，需产品决策）
- **#143387** - Android通知QoL：会话感知提醒（14条评论，陈旧，仅提案（不推进））
- **#150635** - 短期召回保留每夜逐出条目（33条评论，P2，需产品决策）
- **#160959** - 网关因大插件阻塞数分钟（89条评论，P0，需维护者审查）

标记为陈旧需审查的过期问题（超过30天无活动）：
- **#164065** - Telegram requireMention（已关闭）
- **#162026** - Dia中标签页共享挂起（已关闭）
- **#143206** - 梦境运行记录正常但未重试（已关闭）
- 跨越2-4个月无活动的多个P2问题

### 关键PR状态：
**已合并/关闭的PR（今日218条）：**
- **#211745** - 编辑排队聊天消息时保持位置（UX摩擦）
- **#211727** - Codex工具错误文本限制一次（代理兼容性）
- **#211761** - 在主分支上完成2026.12.2版本（发布协调）
- **#201468** - macOS启动提醒凭证恢复步骤（UX发布阻塞）
- **#160719** - sessions.delete孤立清理（会话状态）

**待审查的PR：**
- **#209992** - 将网关日志级别变更应用到SQLite工作进程（XL，UX摩擦）
- **#210125** - 限制代理重试循环中已选择工具的重复操作（XL，兼容性）
- **#210956** - 从已安装代理登录agy CLI（ACPX）（XL，兼容性）
- **#203443** - 允许MCP服务器使用预注册的OAuth客户端（XL，安全审查待定）
- **#211764** - 模型服务器发送llama.cpp计时时报告使用情况（S）
- **#211746** - 仅信任来自本地stdio服务器的openWorldHint:false（S，安全边界）
- **#211765** - 解释本地模型何时仅返回推理（S）
- **#211748** - 特性：为minimax提供商添加MiniMax-M4（S，新模型）

### 社区参与亮点：
- **#204775** - 设计：prepared-release更新（110条评论）- v2026.12.2发布功能的核心设计文档
- **#164294** - 网关状态DB WAL自动检查点永不完成（45条评论）- SQLite竞争问题
- **#192547** - 减少受限ARM64主机上网关启动内存（31条评论）- ARM64设备用户影响
- **#196199** - 本地Codex助手补全无法恢复父级（23条评论）- 多代理工作流程中断

### 版本发布详情：
**v2026.12.2** - 2026-12-03发布
- 解决了磁盘空间受限系统的原地更新问题
- 插件公告不再阻塞更新最终化
- 服务安装时提供安全的所有权指导

### 稳定性问题：
- P0问题：网关阻塞、Codex保护延续、SQLite腐化
- P1问题：OOM、npm更新、代理完成丢失
- P2问题：Telegram集成、UI渲染、记忆保留

### 待处理决策：
- 会话命名集中化
- 执行审批警告
- 提示缓存优化
- 短期召回保留策略

### 过期问题：
- Dia标签页共享
- Telegram requireMention
- 梦境运行重试逻辑

---

从 2026-12-04 的 GitHub 活动数据生成。当日 24 小时内共有 500 条 Issues 和 500 条 PRs 更新。

需要维持极高的活跃度，同时确保关键问题得到及时处理。更新过程不再需要完整状态副本，避免了磁盘空间受限系统的失败。插件公告不再阻塞更新最终化，服务安装时提供所有权指导。维护者需重点关注网关阻塞、Codex 保护延续和 SQLite 腐化等 P0 问题，以及内存溢出和更新失败等 P1 问题。长期未回复的问题需要产品决策或维护者审查，特别是会话管理、UI 渲染和通知质量等方面。 链接
- **#126821** [P0]: SQLite 腐化在原始重建 DB 上 15-24 小时内复发（WSL2）— 14 条评论
- **#134993** [P1]: 网关固定一个 CPU 核心（文件系统发现忙等待）— 13 条评论
- **#154104** [P2]: 4 个 Matrix E2EE 账户空闲网关：约 50% CPU 和约 52 MB/分钟写入 — 10 条评论

## 8. Backlog Watch

### Long-Unanswered Important Issues Needing Maintainer Attention

| Issue | Age | Title | Comments | Status |
|-------|-----|-------|----------|--------|
| [#103067](https://github.com/openclaw/openclaw/issues/103067) | ~5 months | Centralize chat-session naming; define subagent session lifetime | 14 | stale, needs product decision |
| [#124306](https://github.com/openclaw/openclaw/issues/124306) | ~4 months | Exec approval card doesn't warn about mount points | 13 | stale, needs maintainer review |
| [#126821](https://github.com/openclaw/openclaw/issues/126821) | ~4 months | SQLite corruption recurs on pristine rebuilt DBs | 14 | P0, needs source-repro |
| [#127195](https://github.com/openclaw/openclaw/issues/127195) | ~4 months | Sixteen call sites emit identical "changed while starting work" error | 16 | stale, needs product decision |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | ~3 months | Prompt-cache rewrites prefix five ways (21.3M tokens) | 23 | P2, needs product decision |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | ~3 months | Android notification QoL: session-aware alerts | 14 | stale, proposal only (not pursuing) |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | ~2.5 months | Short-term recall retention evicts entries nightly | 33 | P2, needs product decision |
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | ~2 months | Gateway blocks for minutes with large plugins | 89 | P0, needs maintainer review |

### Stale Issues Flagged for Review

Issues tagged `stale` for >30 days that remain open without recent activity:
- [#164065](https://github.com/openclaw/openclaw/issues/164065) — Telegram requireMention (closed)
- [#162026](https://github.com/openclaw/openclaw/issues/162026) — Tab sharing hangs in Dia (closed)
- [#143206](https://github.com/openclaw/openclaw/issues/143206) — Dreaming run records OK without retry (closed)
- Multiple P2 issues spanning 2-4 months of inactivity

---

*Digest generated from OpenClaw GitHub activity on 2026-12-04. Data reflects 500 Issues and 500 PRs updated in the 24-hour period.*

---

The issue tracker shows several P0 and P2 priority items requiring immediate attention. The SQLite corruption issue needs source reproduction to diagnose, while the gateway blocking problem with large plugins has accumulated significant community discussion. The prompt-cache rewriting issue is particularly concerning given the 21.3M token scope. These items need prioritization in the next sprint cycle. 失

**通知和唤醒行为：**
- 通知驱动的唤醒会伪造发送者（#194662，15条评论）
- 语音通话在实时告别音频完成前挂断（#155271，9条评论）

**性能和内存问题：**
- ARM64启动时内存耗尽（#192547，31条评论）
- 提示缓存效率低下浪费2100万token（#143017，23条评论）
- 内存搜索超时但CLI正常（#128140，14条评论）

**平台集成问题：**
- Telegram单次网络故障后进入死信队列（#125764，16条评论）
- Telegram的requireMention未拦截裸斜杠命令（#164065，11条评论 — 已关闭）

**修复进展：**
- v2026.12.2解决了长期存在的磁盘空间更新问题
- 50多个PR处于活跃维护状态
- ClawHub插件目录改进已合并（#211752）

**长期未解决的问题：**
- 子代理完成后丢失最终答案（#155119，15条评论）
- 会话删除返回不一致状态（#160719，13条评论）
- Webchat继续处理陈旧上下文导致重复答案（#177210，10条评论） 我正在检查长期待处理的重要问题，这些问题需要维护者注意。包括聊天会话命名集中化和子代理会话生命周期定义、执行审批卡片警告挂载点、SQLite腐化复发等问题。某些问题处于停滞状态，需要产品决策或维护者审查。

网关因大插件阻塞数分钟的问题也需关注。还要标记超过30天无活动的陈旧问题供审查，如Telegram中的requireMention和Tab共享挂起等问题。

最后总结这个摘要由OpenClaw GitHub在2026年12月4日的活动数据生成，反映了过去24小时内500个问题和500个PR的更新情况。
</think>


OpenClaw 项目摘要 — 2026-12-04

---

## 1. 今日概览

OpenClaw 在过去 24 小时内有 500 条 Issues 和 500 条 PRs 更新，保持着极高的活跃度。项目刚刚发布了 **v2026.12.2**，解决了磁盘空间受限系统上的原地更新问题以及服务账户安装问题。社区参与度保持强劲，今日有 14 条 Issues 被关闭，另有大量 PRs 等待跨 web-ui、gateway 和 agent 子系统的评审。Issue 待处理队列中共有 412 条开放/活跃项目，社区讨论热度最高的话题集中在更新系统设计、插件捕获性能回退和内存管理等方面。

---

## 2. 版本发布

### v2026.12.2 — 发布于 2026-12-03
**Tag:** `v2026.12.2`（`8c9b2cb0`）

**核心变更：**
- **紧凑磁盘原地更新：** 更新过程中不再需要完整的状态副本，避免了空间受限系统上的磁盘空间不足导致的更新失败
- **插件公告最终化：** 插件公告不再会阻塞更新最终化流程
- **服务账户安装：** 服务安装时现已提供安全的所有权指导

**相关链接：**
- Release PR：[#211761](https://github.com/openclaw/openclaw/pull/211761)
- 追踪更新设计的 Issue：[#204775](https://github.com/openclaw/openclaw/issues/204775)

---

## 3. 项目进展

### 今日合并/关闭的 PRs（共 218 条）

**Bug 修复：**

| PR | 描述 | 影响 |
|----|------|------|
| [#211745](https://github.com/openclaw/openclaw/pull/211745) | 编辑排队聊天消息时保持位置 | UX 摩擦（web-ui） |
| [#211727](https://github.com/openclaw/openclaw/pull/211727) | 将 Codex harness 工具错误文本限制一次 | 兼容性（agents, codex） |
| [#211761](https://github.com/openclaw/openclaw/pull/211761) | 在 main 分支上完成 2026.12.2 版本 | 发布协调 |
| [#201468](https://github.com/openclaw/openclaw/issues/201468) | macOS 启动提醒凭证恢复步骤 | UX 发布阻塞 |
| [#160719](https://github.com/openclaw/openclaw/issues/160719) | sessions.delete 孤立清理 | 会话状态 |

**待审查的重要 PRs：**

| PR | 描述 | 规模 | 风险 |
|----|------|------|------|
| [#209992](https://github.com/openclaw/openclaw/pull/209992) | 将 Gateway 日志级别变更应用到 SQLite workers | XL | UX 摩擦 |
| [#210125](https://github.com/openclaw/openclaw/pull/210125) | 限制代理重试循环中已选工具的重复操作 | XL | 兼容性、消息投递 |
| [#210956](https://github.com/openclaw/openclaw/pull/210956) | 从已安装代理登录 agy CLI（ACPX） | XL | 兼容性、auth-provider |
| [#203443](https://github.com/openclaw/openclaw/pull/203443) | 允许 MCP servers 使用预注册的 OAuth clients | XL | auth-provider、安全审查待定 |
| [#211764](https://github.com/openclaw/openclaw/pull/211764) | 模型服务器发送 llama.cpp 计时时报告 usage | S | — |
| [#211746](https://github.com/openclaw/openclaw/pull/211746) | 仅信任来自本地 stdio servers 的 openWorldHint:false | S | 安全边界 |
| [#211765](https://github.com/openclaw/openclaw/pull/211765) | 说明本地模型何时仅返回 reasoning | S | — |

---

## 4. 社区热点

### 互动最活跃的讨论

**#204775 — 设计：prepared-release 更新** [110 条评论] 🔥
- **作者：** obviyus | 创建于：2026-11-24
- **摘要：** 追踪 OpenClaw 更新路径的设计与当前状态，包括已落地的功能、当前更新机制以及待完成事项
- **链接：** https://github.com/openclaw/openclaw/issues/204775
- **分析：** 这是 v2026.12.2 发布功能的设计主干。高互动量表明社区对更新系统可靠性高度关注。

**#160959 — Gateway 在捕获大型外部插件时阻塞数分钟** [89 条评论] 🔥
- **作者：** obviyus | 创建于：2026-09-29 | P0
- **摘要：** 自 2026.9.6 落地插件生成捕获以来，Gateway 在启动时和运行时重新发布大型插件时会阻塞事件循环数分钟
- **链接：** https://github.com/openclaw/openclaw/issues/160959
- **分析：** 影响拥有大型插件依赖树的用户的严重回退。尚无修复 PR。

**#164294 — Gateway 状态 DB WAL 自动检查点永不完成** [45 条评论]
- **作者：** zhangyong-le | 创建于：2026-10-03 | P2
- **摘要：** WAL 检查点被进程内读取器阻塞，自启动以来从未完成
- **链接：** https://github.com/openclaw/openclaw/issues/164294
- **分析：** 表明可能存在影响状态持久化可靠性的 SQLite 竞争问题。

**#192547 — 减少受限 ARM64 主机上的 Gateway 启动内存** [31 条评论]
- **作者：** vincentkoc | 创建于：2026-11-04 | P2
- **摘要：** Gateway 在 1 GiB 内存限制下就绪，但在首次模型响应前耗尽内存
- **链接：** https://github.com/openclaw/openclaw/issues/192547
- **分析：** 使用 ARM64 设备（Raspberry Pi、边缘设备）的用户受影响显著。

**#196199 — 原生 Codex 助手补全无法恢复父级** [23 条评论]
- **作者：** aatreya | 创建于：2026-11-09 | P1
- **摘要：** 自 2026.10.10 以来的回退：委托给 Codex 助手失败，暂停目标并锁定用户
- **链接：** https://github.com/openclaw/openclaw/issues/196199
- **分析：** 中断多代理工作流；尚无修复 PR。

**#143017 — Prompt-cache：持久会话以五种方式重写前缀** [23 条评论]
- **作者：** abacha | 创建于：2026-09-09 | P2
- **摘要：** 测量到 21.3M cache-write tokens；持久会话重写前缀的五种场景
- **链接：** https://github.com/openclaw/openclaw/issues/143017
- **分析：** 导致不必要 token 使用和成本浪费的主要缓存效率问题。

---

## 5. Bug 与稳定性

### 严重（Critical，P0）— 活跃中

| Issue | 标题 | 评论数 | 修复 PR？ | 影响 |
|-------|------|--------|-----------|------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway 在捕获大型外部插件时阻塞数分钟 | 89 | ❌ | 崩溃循环 |
| [#194664](https://github.com/openclaw/openclaw/issues/194664) | Codex 保护延续阻止所有后续操作 | 11 | ❌ | UX 发布阻塞 |
| [#137177](https://github.com/openclaw/openclaw/issues/137177) | @wecom/wecom-openclaw-plugin 无法再安装 | 11 | ❌ | UX 发布阻塞 |
| [#167406](https://github.com/openclaw/openclaw/issues/167406) | Windows MSIX 2026.9.900.0：Codex 启用的 Gateway 启动饿死主线程 | 10 | ❌ | UX 发布阻塞 |
| [#125764](https://github.com/openclaw/openclaw/issues/125764) | Telegram 适配器：网络失败的出站发送在单次尝试后进入死信队列 | 16 | ❌ | 消息丢失 |

### 高优先级（P1）— 活跃中

| Issue | 标题 | 评论数 | 修复 PR？ | 影响 |
|-------|------|--------|-----------|------|
| [#196199](https://github.com/openclaw/openclaw/issues/196199) | Codex 助手补全无法恢复父级（回退） | 23 | ❌ | 会话状态、消息丢失 |
| [#154812](https://github.com/openclaw/openclaw/issues/154812) | Gateway：V8 堆外运行失控 RSS 导致 OOM | 18 | ❌ | 崩溃循环 |
| [#131768](https://github.com/openclaw/openclaw/issues/131768) | Android Talk 在代理使用工具时丢弃实时会话 | 12 | ❌ | 会话状态、消息丢失 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update 在 activating 期间保持 Gateway 停止约 19 分钟 | 13 | ❌ | 崩溃循环 |
| [#194655](https://github.com/openclaw/openclaw/issues/194655) | Update 以 state-migrated-no-rollback 结束 | 9 | ❌ | 崩溃循环 |

### 值得关注的稳定性问题

- **#126821** [P0]：SQLite 腐化在重建的原始 DB 上 15-24 小时内复发（WSL2）— 14 条评论
- **#134993** [P1]：Gateway 固定一个 CPU 核心（文件系统发现忙等待）— 13 条评论
- **#154104** [P2]：4 个 Matrix E2EE 账户的空闲 Gateway：约 50% CPU 和约 52 MB/分钟写入 — 10 条评论

---

## 6. 需求与路线图信号

### 高互动量的功能请求

**#150238 — 为技能工坊体验评审添加支持的 context budget / skip policy** [18 条评论]
- **作者：** AS76 | 创建于：2026-09-16 | 👍 1
- **链接：** https://github.com/openclaw/openclaw/issues/150238
- **摘要：** 当前台会话变得极大时请求保护机制
- **进入下一版本的可能性：** 中等 — 解决了长会话场景下的实际问题

**#136271 — msteams：动态解析团队 SharePoint 站点** [14 条评论]
- **作者：** a-tokyo | 创建于：2026-09-02
- **链接：** https://github.com/openclaw/openclaw/issues/136271
- **摘要：** 允许自动解析团队 SharePoint 站点用于频道文件上传

**#181791 — 安全的持久化 owner-native 执行溯源用于中断恢复** [9 条评论]
- **作者：** spikewillcrows | 创建于：2026-10-23
- **链接：** https://github.com/openclaw/openclaw/issues/181791
- **摘要：** 外部控制中心能力，支持保守的中断恢复
- **分析：** 针对长时间运行代理工作的战略性企业功能

**#140213 — 允许多个策略别名解析到一个配置的模型** [11 条评论]
- **作者：** oshaughnessy-junior | 创建于：2026-09-06
- **链接：** https://github.com/openclaw/openclaw/issues/140213
- **摘要：** 模型策略别名机制，提供模型选择的灵活性
- **状态：** 维护者决策进行中

**#211748**（PR）— feat(minimax)：将 MiniMax-M4 添加到 provider catalog
- **作者：** Hansen1018 | 创建于：2026-12-03
- **链接：** https://github.com/openclaw/openclaw/pull/211748
- **摘要：** 新模型支持：MiniMax-M4（1M token 上下文，多模态）
- **分析：** 表明提供商生态持续扩展

---

## 7. 用户反馈摘要

### 痛点识别

**会话状态管理：**
- 子代理完成后丢失最终答案（`#155119`，15 条评论）
- sessions.delete 返回不一致状态（`#160719`，13 条评论）
- Webchat 继续操作陈旧上下文产生重复答案（`#177210`，10 条评论）

**通知与唤醒行为：**
- 通知驱动的唤醒伪造发送者（`#194662`，15 条评论）
- 语音通话在实时告别音频完成前挂断（`#155271`，9 条评论）

**内存与性能：**
- ARM64 启动内存耗尽（`#192547`，31 条评论）
- Prompt-cache 效率低下浪费 21.3M tokens（`#143017`，23 条评论）
- 内存搜索超时但 CLI 正常（`#128140`，14 条评论）

**渠道集成：**
- Telegram 单次网络故障后进入死信队列（`#125764`，16 条评论）
- Telegram requireMention 未拦截裸斜杠命令（`#164065`，11 条评论 — 已关闭）

### 正面信号

- v2026.12.2 发布解决了长期存在的更新磁盘空间问题
- 50+ 开放 PRs 可见活跃维护
- ClawHub 插件目录改进已合并（`#211752`）

---

## 8. 待办关注

### 需要维护者关注的长期未回复重要问题

| Issue | 存在时间 | 标题 | 评论数 | 状态 |
|-------|----------|------|--------|------|
| [#103067](https://github.com/openclaw/openclaw/issues/103067) | 约 5 个月 | 集中化聊天会话命名；定义子代理会话生命周期 | 14 | stale，需产品决策 |
| [#124306](https://github.com/openclaw/openclaw/issues/124306) | 约 4 个月 | Exec approval card 未警告挂载点 | 13 | stale，需维护者审查 |
| [#126821](https://github.com/openclaw/openclaw/issues/126821) | 约 4 个月 | SQLite 腐化在重建的原始 DB 上复发 | 14 | P0，需 source-repro |
| [#127195](https://github.com/openclaw/openclaw/issues/127195) | 约 4 个月 | 十六个调用点发出相同的"启动工作中被修改"错误 | 16 | stale，需产品决策 |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | 约 3 个月 | Prompt-cache 以五种方式重写前缀（21.3M tokens） | 23 | P2，需产品决策 |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | 约 3 个月 | Android 通知 QoL：会话感知提醒 | 14 | stale，仅提案（不推进） |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | 约 2.5 个月 | 短期召回保留每夜逐出条目 | 33 | P2，需产品决策 |
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | 约 2 个月 | Gateway 因大插件阻塞数分钟 | 89 | P0，需维护者审查 |

### 标记为 stale 待审查的问题

超过 30 天无活动仍开放的 Issue：
- [#164065](https://github.com/openclaw/openclaw/issues/164065) — Telegram requireMention（已关闭）
- [#162026](https://github.com/openclaw/openclaw/issues/162026) — Tab sharing hangs in Dia（已关闭）
- [#143206](https://github.com/openclaw/openclaw/issues/143206) — Dreaming run records OK without retry（已关闭）
- 跨越 2-4 个月无活动的多个 P2 问题

---

*本摘要基于 OpenClaw GitHub 2026-12-04 的活动数据。数据反映过去 24 小时内的 500 条 Issues 和 500 条 PRs 更新。*

---

## 横向生态对比

<think>The user wants me to translate this English technical report into Simplified Chinese. They have very specific rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Issue/PR references like #12345 and their link text stay as-is.
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

So I need to translate this report into natural technical Simplified Chinese, preserving all markdown formatting exactly. Let me go through it section by section.

Title: "Cross-Project Comparison Report: AI Agent & Personal AI Assistant Open-Source Ecosystem"
- 跨项目对比报告：AI Agent 与个人 AI 助手开源生态

Section 1: Ecosystem Overview
Let me translate this naturally...

The body says:
"The personal AI assistant and agent open-source ecosystem is in a high-velocity growth phase, with all four active projects demonstrating substantial commit activity and community engagement."

个人 AI 助手与 Agent 开源生态正处于高速增长期，四个活跃项目均展现出可观的代码贡献与社区活跃度。

"OpenClaw dominates by sheer volume—10x the issue and PR activity of peers—positioning it as the de facto reference implementation in this space."

OpenClaw 以绝对体量占据主导地位——Issues 和 PR 活跃度是其他项目的十倍——已成为该领域事实上的参考实现。


"The remaining projects occupy distinct niches: Hermes Agent focuses on multi-agent coordination with strong CLI and cron primitives; QwenPaw emphasizes multi-channel chat integration with local model support; and ZeroClaw prioritizes security hardening and voice-native architectures."

其余项目各据细分赛道：Hermes Agent 聚焦多 Agent 协调，主打 CLI 与定时任务能力；QwenPaw 强调多渠道聊天集成与本地模型支持；ZeroClaw 则侧重安全加固与语音原生架构。

"Across all projects, critical technical themes converge: reliability under memory pressure, secure inter-agent isolation, multi-channel protocol robustness, and the challenge of integrating local/edge inference."

所有项目在关键技术议题上殊途同归：内存压力下的可靠性、安全的 Agent 间隔离、多渠道协议健壮性，以及本地/边缘推理的集成挑战。

"No single project has achieved feature parity across all dimensions, leaving the ecosystem complementary rather than directly competitive."

目前没有任何一个项目在各个维度上实现功能对等，生态呈现互补格局而非直接竞争。

Now looking at activity metrics across projects. OpenClaw significantly outpaces its peers in activity volume—tracking 500 issues and PRs updated daily compared to 50 each for the next most active projects. This suggests it has a larger contributor base and broader scope of reported issues.

QwenPaw, ZeroClaw, and Hermes Agent all maintain roughly similar activity levels around 26-50 items updated daily, though with notably lower release frequency. IronClaw shows no activity, indicating it's either abandoned or a lower priority project. The health assessment appears to be evaluating closed-to-open ratios and other project vitality indicators. 我注意到健康评分基于闭合与开放项目的比例、关键未修复漏洞的存在以及 CI 管道状态来推断。OpenClaw 的每日大量活跃数据反映了其庞大的社区规模和广泛的功能范围。ZeroClaw 的低 PR 合并率（5/50）相对于 45 个开放 PR 表明存在积压瓶颈。

现在考虑 OpenClaw 的优势，特别是在规模方面。OpenClaw 的每日活跃度指标——500 个问题更新和 500 个 PR——远超其他项目，这表明它拥有最大的贡献者社区、最活跃的问题追踪器和最广泛的真实部署场景。

在集成覆盖范围上，OpenClaw 支持最多的渠道（Matrix、Telegram、Teams、WeChat、WhatsApp、Feishu），并且 ClawHub 插件目录已经成熟，相比之下 Hermes Agent 的插件系统仍在发展中。

OpenClaw 的生产级原地更新系统（v2026.12.2）也是其关键优势，这是其他项目所缺乏的功能，对无人值守部署至关重要。

此外，OpenClaw 在持久会话上下文缓存、子 Agent 协调和 Codex 集成等功能上也更加成熟。

在架构上，OpenClaw 采用单体的网关守护进程和嵌入式状态管理，而 Hermes Agent 则采用模块化的 CLI 优先设计，QwenPaw 使用提供者抽象的模型层，ZeroClaw 则通过 Rust 原生安全原语实现差异化。

单体的方式简化了单二进制部署但将复杂性集中在一个进程中，而模块化的设计则在部署简便性和运维灵活性之间做出权衡。

OpenClaw 的活跃 Issues 数量是 Hermes、ZeroClaw 和 QwenPaw 总和的四倍，峰值讨论线程达 110 条，相比之下 Hermes 为 15 条、ZeroClaw 为 7 条、QwenPaw 为 4 条，且保持着多版本每周的发布节奏，这种发布频率的差异进一步扩大了领先优势。

这种活跃度创造了网络效应——更多的用户报告问题、更多的贡献者提交 PR、更多的插件涌现——使 OpenClaw 成为新进入者的首选。

跨项目来看，内存和资源约束是所有项目面临的共同挑战，OpenClaw 在 ARM64 启动时出现 OOM、提示缓存效率低下；Hermes Agent 的空闲网关 CPU 和内存浪费；QwenPaw 的 NAS 性能下降；ZeroClaw 的跨 Agent 内存泄漏。

渠道协议可靠性同样是个普遍问题，OpenClaw 的 Telegram 死信、WhatsApp 重连；Hermes Agent 的 Telegram 重连、Windows 平台故障；QwenPaw 的飞书 WebSocket 轮换失败、chats.json 损坏；ZeroClaw 的配置迁移脆弱性，这些都表明多渠道可靠性在所有项目中都未得到解决。本地推理方面，QwenPaw 正在开发 llama.cpp GPU 控制和 MLX 引擎，ZeroClaw 也在推进本地 Turso 预览。

多 Agent 协调同样存在挑战，OpenClaw 的子 Agent 完成丢失、Codex 助手失败；Hermes Agent 的 MCP 每轮元数据传播；ZeroClaw 的目标模式路线图，这些协调原语在所有地方都处于初级阶段。安全加固方面，OpenClaw 需要设计更新系统，ZeroClaw 有 S1 安全漏洞，ZeroClaw 在安全态势上领先，其他项目则落后。

CLI 和自动化工具方面，Hermes Agent 的 CLI 原语很强，QwenPaw 需要清理 CLI 和管理配置，ZeroClaw 有 Antigravity CLI，所有项目都在构建无头使用的 CLI 工具。桌面应用质量方面，Hermes Agent 和 QwenPaw 都在与桌面 UX 挣扎，OpenClaw 没有桌面产品。

从功能重点来看，OpenClaw 作为通用 Agent 平台，通过插件目录、持久会话和 Codex 集成的优势来区分，但面临网关单体的复杂性。Hermes Agent 面向 CLI 优先的开发者，强调多 Agent 编排、自动化工作流和仪表板监控，但桌面稳定性有待改进。QwenPaw 针对中国平台团队，提供飞书/微信/飞书渠道和本地模型支持，但生产可靠性和安全态势较弱。ZeroClaw 则专注于安全敏感部署和语音优先场景，通过 Rust 安全原语、实时语音主机和 OIDC 刷新授权来差异化，但 PR 审查存在瓶颈，贡献者基础较小。

从用户定位来看，OpenClaw 适合需要广泛平台覆盖、高频更新和丰富插件生态的企业用户和高级用户；Hermes Agent 面向熟悉 CLI 工具、优先考虑多 Agent 编排和自动化工作流的开发者；QwenPaw 针对已有中国平台存在并希望自托管或使用本地模型、基础设施开销最小的团队；ZeroClaw 则面向安全敏感的部署，尤其是语音优先用例。

在技术架构上，OpenClaw 的单片网关简化了部署但限制了运维灵活性；Hermes Agent 的模块化设计提供了可组合性但增加了跨组件 bug 的风险；QwenPaw 的提供者抽象支持多模型但导致上下文窗口处理不一致；ZeroClaw 的 Rust 原生栈提供内存安全和性能但功能开发速度较慢。社区活力方面，OpenClaw 处于主导地位，其企业级发布规范和活跃的问题生命周期远超其他项目。

其他三个项目虽然 PR 量相似但合并率较低，表明功能扩展受到审查带宽的限制；IronClaw 已停滞。快速迭代的信号包括 OpenClaw 每周发布、QwenPaw 的 Beta 发布节奏和本地模型功能开发、Hermes Agent 的 MCP 协议 v2 迁移和 Cloudflare Workers AI 支持，以及 ZeroClaw 的大规模功能 PR 和安全修复。

稳定性方面，所有四个项目都处于功能扩展阶段，ZeroClaw 的 PR 积压反映出严格的质量门槛或审查能力不足。内存管理已成为普遍的性能瓶颈——每个项目都面临内存消耗、启动时间和缓存效率的挑战——这正在成为边缘设备部署中的竞争优势。

多渠道可靠性仍未得到解决，每个有渠道集成的项目都存在连接管理失败、会话损坏和消息静默丢失的问题，这需要标准化的重连机制、幂等性和断路器模式来解决。本地推理正在加速发展，QwenPaw、ZeroClaw 和 Hermes Agent 都投入了资源进行 llama.cpp、MLX 和本地模型发现等功能的开发。

用户对成本控制、数据主权和延迟降低的需求推动了这些举措，尤其是在 API 受限的地区。Agent 隔离已成为安全前沿问题，ZeroClaw 和 OpenClaw 都暴露了内存隔离和访问范围绕过的漏洞，随着多租户和多 Agent 部署的扩展，这将成为生产环境的关键要求。

桌面重新设计带来了高风险，OpenClaw 和 Hermes Agent 都在经历由主要用户体验改造引发的级联回归，这表明在 Agent UI 系统中进行大规模重构会导致不稳定性，削弱功能优势。工具调用失败也成为了普遍的用户体验反模式，QwenPaw 的工具仅回复和 OpenClaw 的 Agent 选择错误都反映了当 Agent 产生模糊或空输出时，用户无法获得可操作的反馈。

改进错误可见性是跨项目的机会。配置迁移的边缘情况也在造成部署摩擦，ZeroClaw、QwenPaw 和 OpenClaw 都报告了升级期间的模式迁移、配置别名和状态损坏问题，这表明在快速发布周期中维护向后兼容性的复杂性被低估了。

中国平台集成是一个独立的市场细分领域，QwenPaw 对飞书和微信的关注、对 zleap 模型集成的请求，以及 OpenClaw 现有的飞书支持，都表明在中国平台上部署 Agent 的开发者社区正在形成。

语音优先架构也正在成为独特的垂直领域，ZeroClaw 的实时语音主机渠道、语音卫星路线图和 CrispASR 集成代表了与语音交互的核心设计哲学，这在其他项目中是缺失的。

企业级功能正在加速发展，OIDC 刷新授权、仅写凭证管理、每代理内存范围和 MCP OAuth 客户端等功能都在出现，这些都表明企业采购需求正在进入开源代理生态系统。

这份跨项目分析基于 2026-12-04 的 GitHub 活动数据汇总。IronClaw 因零活动被排除在比较之外。
</think>


# 跨项目对比报告：AI Agent 与个人 AI 助手开源生态

## 1. 生态概览

个人 AI 助手与 Agent 开源生态正处于高速增长期，四个活跃项目均展现出可观的代码贡献与社区活跃度。OpenClaw 以绝对体量占据主导地位——Issues 和 PR 活跃度是其他项目的十倍——已成为该领域事实上的参考实现。其余项目各据细分赛道：Hermes Agent 聚焦多 Agent 协调，主打 CLI 与定时任务能力；QwenPaw 强调多渠道聊天集成与本地模型支持；ZeroClaw 则侧重安全加固与语音原生架构。跨项目来看，关键技术议题殊途同归：内存压力下的可靠性、Agent 间安全隔离、多渠道协议健壮性，以及本地/边缘推理的集成挑战。目前没有任何一个项目在各个维度上实现功能对等，生态呈现互补格局而非直接竞争。

---

## 2. 活跃度对比

| 项目 | 24小时内更新的 Issues | 开放/活跃 Issues | 24小时内更新的 PRs | 开放 PRs | 24小时内 Releases | 健康评分 |
|---------|---------------------|-------------------|------------------|----------|----------------|--------------|
| **OpenClaw** | 500 | 412 | 500 | 282 | 1 (v2026.12.2) | 🟢 健康 |
| **Hermes Agent** | 50 | 45 | 50 | 30 | 0 | 🟡 中等 |
| **QwenPaw** | 26 | 21 | 50 | 38 | 1 (v2.3.1-beta.2) | 🟡 中等 |
| **ZeroClaw** | 29 | 25 | 50 | 45 | 0 | 🟡 中等 |
| IronClaw | 0 | — | 0 | — | 0 | ⚪ 静默 |

**备注：** 健康评分根据闭合/开放项比率、关键未修复 Bug 存在情况及 CI 流水线状态综合推断。OpenClaw 日均 500 条活跃数据反映了其庞大的社区规模与广阔的功能覆盖面。ZeroClaw 的 PR 合并率偏低（50 条中仅合并 5 条），虽开放 PR 达 45 条，表明存在积压瓶颈。

---

## 3. OpenClaw 的市场定位

### 相对优势

OpenClaw 在绝对活跃度上占据压倒性优势——日均 500 条 Issues 与 500 条 PRs 的更新量，是其他最大规模项目（各 50 条）的十倍。这一体量意味着：最庞大的贡献者社区、最活跃的 Issue 追踪体系，以及最广泛的真实部署场景覆盖。核心优势包括：

- **集成广度：** 覆盖最多渠道（Matrix、Telegram、Teams、WeChat、WhatsApp、Feishu），且无单一主导平台依赖
- **插件生态：** ClawHub 目录成熟，具备第三方插件发现机制，而 Hermes Agent 的插件体系尚处萌芽阶段
- **更新基础设施：** v2026.12.2 发版证明其具备生产级的原地更新能力，这是其他项目所不具备的——对于无头部署场景尤为关键
- **功能成熟度：** 持久会话上下文缓存、子 Agent 协调、Codex 集成等功能均领先于同类实现

### 技术路线差异

OpenClaw 采用单体网关守护进程加嵌入式状态管理，与其他项目路线迥异：Hermes Agent 走模块化 CLI 优先路线，QwenPaw 采用 Provider 抽象的模型层，ZeroClaw 则通过 Rust 原生安全原语与语音优先设计形成差异。单体路线简化了单二进制部署，但将复杂度集中于单一进程；模块化路线以部署复杂度换取运维灵活性。

### 社区规模对比

OpenClaw 的社区体量领先各竞品一个数量级，证据如下：
- 活跃 Issues 数量是 Hermes / ZeroClaw / QwenPaw 三者之和的 4 倍
- 峰值讨论帖含 110 条评论（对比 Hermes 的 15 条、ZeroClaw 的 7 条、QwenPaw 的 4 条）
- 发版节奏为每周多次稳定发布，而竞品则稀疏或仅限 Beta 阶段

这一差距产生了网络效应：更多用户提交 Bug 报告 → 更多贡献者提交 PR → 更多插件涌现，使 OpenClaw 成为新入场者的默认选项。

---

## 4. 共同技术聚焦方向

多个需求在各项目中一致浮现，揭示了生态层面的共性技术挑战：

### 跨项目共性需求

| 聚焦方向 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | 具体诉求 |
|------------|----------|--------------|---------|----------|---------------|
| **内存与资源约束** | ARM64 启动 OOM (#192547)、Prompt Cache 低效 (#143017, 21.3M tokens) | 空闲 Gateway CPU/内存浪费 (#154104, #154812) | NAS 性能下降 (#9056) | 跨 Agent 内存泄漏 (#11912) | 四方均在实际部署约束下与内存管理搏斗 |
| **渠道协议可靠性** | Telegram 死信 (#125764)、WhatsApp 重连 (#163178) | Telegram 重连 (#134993)、Windows 平台故障 | 飞书 WebSocket 轮换失败 (#8991)、chats.json 损坏 | 配置迁移脆弱性 (#12944, #12943) | 多渠道可靠性尚无通用解法 |
| **本地/边缘推理** | — | — | llama.cpp GPU 控制 (#8649)、MLX 引擎 (#8647) | 本地 Turso 预览 (#12784) | QwenPaw 与 ZeroClaw 均在投入自托管推理 |
| **多 Agent 协调** | 子 Agent 完成结果丢失 (#155119)、Codex Helper 失败 (#196199) | MCP 每轮元数据传播 (#64890) | — | Goal Mode 路线图 (#10341) | 协调原语在各项目均处于初级阶段 |
| **安全加固** | 更新系统设计 (#204775) | — | — | S1 安全漏洞 (#11912, #12138, #12320) | ZeroClaw 安全态势领先，其余项目滞后 |
| **CLI/自动化工具** | — | CLI 原语成熟 | CLI 清理 (#9031)、配置管理 | Antigravity CLI (#11076) | 各项目均在构建无头场景 CLI 工具 |
| **桌面应用质量** | — | Windows 桌面回归缺陷 (#162911, #163640) | 桌面外部链接 (#8978)、加密错误 (#9035) | — | Hermes 与 QwenPaw 桌面 UX 均面临挑战 |

---

## 5. 差异化分析

### 功能聚焦

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|--------------|---------|----------|
| **核心定位** | 通用 Agent 平台 | 多 Agent CLI 编排 | 多渠道聊天集成 | 语音优先安全 Agent |
| **核心优势** | 生态广度、更新可靠性 | Cron/自动化、MCP 可扩展性 | 本地模型支持、渠道多样性 | 安全、语音架构 |
| **差异化特征** | 插件目录、持久会话、Codex 集成 | 子 Agent 委托、Dashboard、MCP OAuth | 飞书/微信/飞书渠道、本地推理 | Rust 安全原语、Realtime 语音宿主、OIDC 刷新授权 |
| **短板** | 网关单体复杂度 | 桌面稳定性、Windows 支持 | 生产可靠性、安全态势 | PR 审查瓶颈、贡献者基础薄弱 |

### 目标用户

- **OpenClaw：** 需要广泛平台覆盖、高频迭代与丰富插件生态的企业级用户与资深玩家，适合有专职运维能力的团队。
- **Hermes Agent：** 熟悉 CLI 工具、优先考虑多 Agent 编排、自动化工作流与 Dashboard 监控的开发者与运维人员。
- **QwenPaw：** 在中国平台（飞书、微信）已有存在、且对自托管或本地模型部署有兴趣、最小化基础设施开销的团队。
- **ZeroClaw：** 安全敏感型部署，尤其是语音优先场景，Agent 级隔离与 Rust 级别内存安全为刚需。

### 技术架构

OpenClaw 的单体网关提供部署简便性但牺牲了运维灵活性；Hermes Agent 的模块化设计带来可组合性但增加了跨组件 Bug 表面积；QwenPaw 的 Provider 抽象层便于多模型支持，却导致上下文窗口处理不一致；ZeroClaw 的 Rust 原生技术栈提供内存安全与性能优势，但功能迭代速度较慢。

---

## 6. 社区势能与成熟度

### 活跃度分层

**第一梯队——绝对主导：** OpenClaw 以 10 倍于竞品的吞吐量运行，具备企业级发布规范与活跃的 Issue 生命周期（日均闭合约 88 条 Issues、合并约 218 条 PRs）。成熟度高，技术债存在但管理积极。

**第二梯队——活跃开发中：** Hermes Agent、QwenPaw、ZeroClaw 的 PR 量均维持在日均 50 条左右，合并率偏低（日均 5–20 条），表明开发势能在，但受制于评审带宽或战略优先级。三者均处于功能扩张期。

**第三梯队——停滞：** IronClaw 在追踪周期内零活动，可能已废弃、归档或并入其他项目。

### 快速迭代信号

- **OpenClaw：** 每周稳定发版，回归缺陷管理积极，桌面 Portal 重构引发级联 Bug 修复
- **QwenPaw：** Beta 发版节奏，本地模型功能持续开发，视频_memory 插件 Bug 快速清理
- **Hermes Agent：** MCP 协议 v2 迁移进行中，Cloudflare Workers AI Provider 刚合入，桌面重构回归缺陷处理中
- **ZeroClaw：** 大型功能 PR（>1000 行）处于 Review 中，安全修复阻塞下版本发布，语音架构长期演进

### 趋稳信号

目前没有任何项目呈现明确的稳定化迹象，四者均处于功能扩张阶段。ZeroClaw 的 PR 积压（45 条开放，24 小时内仅合并 5 条）表明要么质量门槛严格，要么评审能力受限。

---

## 7. 趋势信号

以下模式跨项目浮现，对 AI Agent 开发者与决策者具有重要参考价值：

### 基础设施趋势

**1. 内存管理成为普遍瓶颈。** 四个项目均报告了内存占用、受限硬件上启动时长与缓存效率问题。随着 Agent 部署向边缘设备（ARM64 NAS、树莓派、移动端）延伸，内存占用优化正在成为竞争分水岭。

**2. 多渠道可靠性悬而未决。** 所有具备渠道集成的项目均报告了连接管理失败、会话损坏与消息静默丢失。这不是边缘问题——影响 Telegram、WhatsApp、飞书、微信、Matrix 全平台的生产部署。生态亟需标准化的重连机制、幂等性保障与断路器模式。

**3. 本地推理正在蓄力。** QwenPaw（llama.cpp、MLX）、ZeroClaw（Turso 本地）、Hermes Agent（本地模型发现）均在投入自托管推理。这反映了开发者对成本控制、数据主权与延迟降低的需求——在 API 受限地区尤为突出。

**4. Agent 隔离是安全前沿。** ZeroClaw 的 S1 级跨 Agent 内存泄漏（#11912）与 OpenClaw 的内存召回域绕过（#11912）表明，逐 Agent 隔离尚未得到可靠实现。随着多租户与多 Agent 部署增长，这将成为生产级关键需求。

### 用户体验与工作流趋势

**5. 桌面重构是高危操作。** OpenClaw 与 Hermes Agent 均因近期桌面 Portal 重构引发了级联回归。这揭示了一个警示信号：在 Agent UI 系统中实施大规模 UX 改造，其引发的不稳定性会抵消功能收益。

**6. 工具调用静默失败是广泛的用户体验反模式。** QwenPaw 的工具独reply 不执行（#9004）与 OpenClaw 的 Agent 选择错误泛滥（#126360）表明：当 Agent 输出模糊或空结果时，用户得不到可操作的反馈。跨项目改进错误可见性是一个共同机会。

**7. 配置迁移边缘场景制造部署摩擦。** ZeroClaw、QwenPaw 与 OpenClaw 均报告了升级期间的 Schema 迁移、配置别名与状态损坏问题。在快速迭代周期中维护向后兼容性，其复杂度被系统性低估了。

### 市场信号

**8. 中国平台集成是一个独立赛道。** QwenPaw 专注飞书/微信集成、zleap 模型集成请求（#9019）与 OpenClaw 已有的飞书支持，共同指向一个在中国平台部署 Agent 的庞大开发者群体——与西方 Slack/Teams/Matrix 生态有显著区别。

**9. 语音优先架构正在形成独立垂直赛道。** ZeroClaw 的 Realtime 语音宿主渠道（#7943）、语音卫星路线图（#7944）与 CrispASR 集成，代表了一套连贯的语音原生设计哲学，在其他项目中未见对应。这将 ZeroClaw 定位于实体助手 / IoT 语音 Agent 市场。

**10. 企业级功能正在加速涌入。** OIDC 刷新授权（ZeroClaw）、只写凭证管理（ZeroClaw）、逐 Agent 内存域作用域与 MCP OAuth 客户端（Hermes），共同表明企业采购需求正在渗透开源 Agent 生态。

---

*跨项目分析基于 2026-12-04 的 GitHub 活动数据汇总。IronClaw 因零活动未纳入比较。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me go through the entire document and translate it while following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences around the whole output
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 stay as-is
6. Use natural technical Chinese

Let me translate section by section carefully.

**Overview:**
- Issues updated in last 24h: 50 (open/active: 45, closed: 5)
- PRs updated in last 24h: 50 (open: 30, merged/closed: 20)
- New releases: 0

过去 24 小时内共更新 50 条 issue（其中 open/active: 45，closed: 5）和 50 条 PR（其中 open: 30，merged/closed: 20），反映出项目保持高度活跃。今日无新版本发布，但有 20 条 PR 已合并/关闭，交付效率稳定。

Wait, I need to keep the exact Markdown structure. Let me re-read the instructions.

"Translate the following English technical report into Simplified Chinese."

And the rules say:
- Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
- Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
- Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
- Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.


- Issue/PR references like #12345 and their link text stay as-is.
- Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Now I'll translate the full document. The structure includes a header with the project name and date, followed by sections for Today's Overview (no new releases today, but 20 PRs merged/closed), Project Progress (detailed PR status in tables), Community Hot Topics (active issues by engagement level), and other sections. I need to maintain the exact formatting while converting to natural technical Chinese. 继续列出最近的修复，包括Mermaid图表渲染问题的解决和对话启动时间戳的新功能。在PR方面，已经完成了Cloudflare Workers AI提供商的集成和仪表板改进，以及看板视图的性能优化（通过content-visibility处理）。

随后完成了多个MCP自动协议更新、代理会话重置修复和Hermes Mesh插件目录的添加。同时改进了UI测试隔离，修正了Desktop中Oswald Regular字体的显示，并正在处理Telegram、cron任务和模型路由器的多个修复。Desktop端的看板视图优化也在继续进行中。 继续处理Telegram的转发和引用问题，同时优化看板卡片的样式计算和MCP认证模块的重构。还在添加新的插件目录支持，恢复内存读取功能，并处理多个Telegram相关的改进以支持多帖子转发和引用检测。 Cron 任务页面的排序下拉菜单已合并，Desktop 概览和右侧面板现支持实时 Bot Computer Screen 显示，项目被统一整合到概览中。Desktop 样式方面修复了 Oswald Regular 400 的显示问题，Gateway 测试确保 HERMES_HOME 保持可重定向，Mermaid 图表渲染也已解决。

会话启动时间戳现在能正确反映重置边界（通过 opt-in 标志）。正在进行的 PR 包括 MCP 协议自动升级到 SDK v2、策略提取和废弃警告，以及 Kanban 视图通过 content-visibility 跳过屏幕外卡片的样式重算。

此外还有 MCP 认证模块的统一重构，将 5 个模块合并为 2 个，删除了 7 个遗留模块。代理会话在重置时停止继承提示开始日期，Telegram 改进了多帖子转发处理，确保 DM/论坛主题根不被视为引用回复。

内存读取操作也已恢复，Desktop 测试通过禁用隔离和启用随机化将 CPU 使用率降低了 7 倍，JavaScript 工作区类型检查切换到 tsrs 后耗时从 44.4 秒降至 1.1 秒。社区热点中，终端工具的布尔参数问题收到了 15 条评论，Windows 桌面应用的票据桥接器也有关注。

包管理器更新命令出现 HTTP 404 错误，看板调度器的 macOS 工作进程标识存在精确相等性问题，网关关闭时的辅助进程退出触发了系统级崩溃断路器，而 WhatsApp 桥接器在重新连接后会话容易损坏。

需要分析的根本问题包括验证器的鲁棒性缺陷（用户期望布尔标志能原生工作，但验证器的类型强制转换不匹配）、Windows 桌面稳定性需求（平台特定故障模式需要专门的集成测试）、MCP 协议成熟度（企业采用增长时需要 MCP 服务器关联请求与发起用户和运行）、包管理器的原子更新行为（暂态错误处理和部分应用支持），以及多平台工作进程管理的跨平台差距。 P2 级严重问题需要关注，包括终端工具中布尔参数被拒绝、Desktop/Windows 票据桥接器杀死 Python 辅助进程、pm update node 命令返回 HTTP 404 错误，以及 macOS 辅助进程指纹精确相等性导致的重复问题。

此外还有网关关闭时辅助进程退出触发系统崩溃断路器、secure_parent_dir() 忽略 HERMES_HOME_MODE 导致凭据写入重新锁定、WhatsApp 桥接器重新连接后会话损坏等安全问题。

Desktop 分组/排序控件消失、Windows MSIX 网关自动启动失败、15-25 秒周期性冻结等用户体验问题也在持续出现。目前正在处理 Telegram 多帖子转发合并、DM/论坛主题根不作为引用回复、内存读取操作恢复、Cron 机器人和模型路由器等问题。

Desktop 重设计产生了大量回归问题，包括分组/排序控件缺失、编辑代理对话框在高级展开时宽度翻倍、菜单行高度不均、追踪器重设计 bug/UX 问题。功能请求方面，MCP 工具需要支持每运行元数据传播以满足企业审计和访问控制需求，卡片间依赖关系可视化也在推进中。

近期优先事项集中在 Windows Desktop 稳定性、MCP 协议 v2 迁移、包管理器的原子更新行为以及 Desktop 重设计回归修复上。用户反馈指出 Windows 体验存在多个问题，包括 MSIX 安装无法自动启动网关、Desktop 定期冻结、票据桥接器计时器行为异常，以及 Windows 上的文件工具路径验证缺失。

此外还发现跨平台一致性问题，如 macOS Kanban 辅助进程误识别、进程传输缓存过期误分类、SSH 同步恢复删除的技能，以及核心可靠性问题包括终端布尔参数验证拒绝有效输入、检查点存储对活动项目无限增长、WhatsApp 会话损坏导致重连循环，以及消息来源聊天的压缩失败。Desktop 重设计也带来了一些问题。

分组/排序控件被移除、会话颜色更改不重新绘制、编辑代理对话框在展开高级选项时布局中断、菜单行大小不一致。另一方面，Mermaid 图表渲染修复得到了积极响应，Cloudflare Workers AI 提供商增加扩大了模型选项，Desktop 实时 Bot Computer Screen 获得强烈采用。积压工作中有些长期未解决或停滞的 issue 需要维护者关注。

MCP 每运行元数据传播功能具有很高的企业价值但仍未得到 PR 实现，网关关闭触发崩溃断路器问题在根因分析上停滞，检查点存储对活动项目永不修剪的问题需要分类和指派负责人，WhatsApp 会话损坏问题需要上游协调或变通方案，而文件工具对 /dev/zero 和 /etc/hosts 的 Windows 拒绝处理虽然是 P4 但具有安全相关性。

正在等待审查的 PR 包括 MCP SDK v2 翻转与策略提取功能已完成但需要批准，以及 MCP 认证统一重构清理了 7 个模块。

内存读取操作恢复已停滞约 1.5 个月。

这份摘录总结了我们 Hermes Agent 项目在 2026 年 12 月 4 日的活动情况。
</think>


# Hermes Agent 项目动态 — 2026-12-04

## 1. 今日概览

过去 24 小时内，Hermes Agent 项目共更新了 50 条 issue 和 50 条 PR，开发活动保持高度活跃。尽管今日未发布新版本，但有 20 条 PR 已合并/关闭，交付效率稳定。社区当前的工作重心在稳定性改进上——P2 严重级别的问题最为集中，涵盖终端工具、桌面应用、网关会话以及平台集成（Telegram、WhatsApp、Windows MSIX）等方面。鉴于昨日 #152168 已将 portal shell 设为默认，桌面重设计相关的回归问题在近期 issue 中占据主导。

---

## 2. 版本发布

**今日无新版本发布。** 最近一次版本发布活动早于本报告周期。

---

## 3. 项目进展

### 已合并/关闭的 PR（20 条）

| PR | 组件 | 摘要 | 状态 |
|----|-----------|---------|--------|
| [#108691](https://github.com/NousResearch/hermes-agent/pull/108691) | providers | **Cloudflare Workers AI** 作为一类模型提供商接入，支持 OpenAI 兼容的聊天补全 | Merged |
| [#32066](https://github.com/NousResearch/hermes-agent/pull/32066) | dashboard | Cron 任务页面新增排序下拉菜单 | Merged |
| [#163412](https://github.com/NousResearch/hermes-agent/pull/163412) | desktop | Overview 和右侧面板新增实时 Bot Computer Screen；Items 统一整合至 Overview（HADESK-194, HADESK-311） | Merged |
| [#163644](https://github.com/NousResearch/hermes-agent/pull/163644) | desktop | 修复 Oswald Regular 400 显示标题（HADESK-332） | Merged |
| [#95793](https://github.com/NousResearch/hermes-agent/pull/95793) | gateway | 测试修复：HERMES_HOME 保持可重定向 | Merged |
| [#40493](https://github.com/NousResearch/hermes-agent/issues/40493) | desktop | **聊天助手响应中的 Mermaid 图表渲染**问题已修复 | Closed |
| [#154196](https://github.com/NousResearch/hermes-agent/issues/154196) | agent | /new 对话起始日期反映重置边界（opt-in 标志） | Closed |

### 推进中的开放 PR

| PR | 组件 | 摘要 | 优先级 |
|----|-----------|---------|---------|
| [#163702](https://github.com/NousResearch/hermes-agent/pull/163702) | MCP | 自动切换协议至 SDK v2 server/discover-first；策略提取；废弃 timing knob 警告 | P3 |
| [#163687](https://github.com/NousResearch/hermes-agent/pull/163687) | desktop-kanban | 通过 content-visibility 跳过屏幕外卡片的样式重算 | P2 |
| [#163698](https://github.com/NousResearch/hermes-agent/pull/163698) | MCP | 统一 auth 至 tools/mcp/auth；5 模块合并为 2；删除 7 个遗留模块 | P3 |
| [#137927](https://github.com/NousResearch/hermes-agent/pull/137927) | agent | 会话重置时停止 prompt 起始日期继承 | P3 |
| [#163720](https://github.com/NousResearch/hermes-agent/pull/163720) | telegram | 多帖子转发突发消息合并为一次响应 | P2 |
| [#163654](https://github.com/NousResearch/hermes-agent/pull/163654) | telegram | 不将 DM/论坛主题根视为引用回复 | P2 |
| [#141876](https://github.com/NousResearch/hermes-agent/pull/141876) | memory | 恢复 read 操作（14 行回退代码） | P2 |
| [#163667](https://github.com/NousResearch/hermes-agent/pull/163667) | desktop | Vitest UI 以 isolate:false + shuffle 模式运行；CPU 占用降低 7 倍 | P3 |
| [#163570](https://github.com/NousResearch/hermes-agent/pull/163570) | perf | JS 工作区类型检查切换至 tsrs；耗时从 44.4s 降至 1.1s | P3 |

---

## 4. 社区热点

### 按互动量排序的最活跃 Issue

| Issue | 标题 | 评论数 | 反应 | 链接 |
|-------|-------|----------|-----------|------|
| #123345 | 终端工具：`notify=true`（布尔值）被验证器拒绝 | **15** | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/123345) |
| #151351 | 【Bug】【Desktop】【Windows】工单桥接器的计时器杀死 python 辅助进程 | **11** | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/151351) |
| #64890 | 特性：POST /v1/runs 的每次运行元数据传播至 MCP tools/call | **10** | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/64890) |
| #134029 | `hermes pm update node` 失败：pin 解析 HTTP 404 | **9** | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/134029) |
| #135344 | Kanban 调度器 pid_recycled 精确相等导致 macOS 工作进程重复 | **7** | 👍1 | [Issue](https://github.com/NousResearch/hermes-agent/issues/135344) |
| #62457 | Gateway-shutdown 辅助进程退出触发系统性崩溃断路器 | **6** | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/62457) |
| #133577 | secure_parent_dir() 忽略 HERMES_HOME_MODE——凭据写入重新锁定 | **6** | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/133577) |
| #163178 | WhatsApp 桥接器重连后会话静默损坏 | **5** | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/163178) |

### 深层需求分析

1. **验证器健壮性**（#123345）：用户期望布尔标志在工具调用中能够原生工作，验证器的类型强制转换不一致表明 agent 层和工具层的 schema 需要对齐。

2. **Windows 桌面稳定性**（#151351, #154335, #163475）：Windows 特定的故障模式（MSIX 打包、进程生命周期、UI 卡顿）表明该平台需要专门的集成测试。

3. **MCP 协议成熟度**（#64890）：每次运行元数据传播的功能请求反映出企业级用户正在增长——MCP 服务器需要审计追踪和用户归属功能。

4. **包管理器可靠性**（#134029, #151164）：全有或全无的更新行为和 HTTP 404 漂移表明 pin 解析系统需要暂态错误处理和部分应用支持。

5. **多平台工作进程管理**（#135344）：macOS pid_recycled bug 揭示了进程指纹识别在跨平台场景下的不足——Linux 的 /proc 文件系统在其他操作系统上不存在这一问题。

---

## 5. Bug 与稳定性

### P2 Bug（最高严重级别——活跃中）

| Issue | 组件 | 摘要 | 有修复 PR 吗？ |
|-------|-----------|---------|---------|
| [#123345](https://github.com/NousResearch/hermes-agent/issues/123345) | tools/terminal | 布尔型 `notify=true` 被验证器拒绝 | — |
| [#151351](https://github.com/NousResearch/hermes-agent/issues/151351) | desktop/Windows | 工单桥接器的 10s/30s 计时器杀死 python 辅助进程 | — |
| [#134029](https://github.com/NousResearch/hermes-agent/issues/134029) | cli | `pm update node` HTTP 404——node 26.10.0 的 lock/mirror 漂移 | — |
| [#135344](https://github.com/NousResearch/hermes-agent/issues/135344) | cron | macOS 工作进程指纹精确相等导致重复 | — |
| [#62457](https://github.com/NousResearch/hermes-agent/issues/62457) | cron | Gateway-shutdown 退出触发崩溃断路器，failure_limit=1 | — |
| [#133577](https://github.com/NousResearch/hermes-agent/issues/133577) | cli/auth | secure_parent_dir() 忽略 HERMES_HOME_MODE——回归问题 | — |
| [#163178](https://github.com/NousResearch/hermes-agent/issues/163178) | gateway/WhatsApp | 重连后会话静默损坏（Bad MAC 循环） | — |
| [#162911](https://github.com/NousResearch/hermes-agent/issues/162911) | desktop | Portal 侧边栏丢失分组/排序控件；3 聊上限 | — |
| [#154335](https://github.com/NousResearch/hermes-agent/issues/154335) | desktop/Windows | MSIX 网关自动启动静默失败（无包标识） | — |
| [#163475](https://github.com/NousResearch/hermes-agent/issues/163475) | desktop/Windows | 每隔几分钟出现 15–25 秒卡顿（CreateProcess 阻塞） | — |
| [#163178](https://github.com/NousResearch/hermes-agent/issues/163178) | gateway | WhatsApp 桥接器重连后会话损坏 | — |

### 正在修复中的重要 PR

- **#163720**（P2）：Telegram 多帖子转发突发消息合并为一次响应
- **#163654**（P2）：Telegram DM/论坛主题根不作为引用回复
- **#141876**（P2）：memory read 操作恢复
- **#163716**（P2）：Bot 聊天投递时 Cron bot 命名问题
- **#163687**（P2）：Kanban 屏幕外卡片样式重算跳过

### 回归问题

**桌面重设计（#152168）正在引发一波回归问题：**
- [#162911](https://github.com/NousResearch/hermes-agent/issues/162911)：分组/排序控件消失，3 聊上限
- [#163640](https://github.com/NousResearch/hermes-agent/issues/163640)：编辑 Agent 对话框在"高级"展开时宽度翻倍
- [#162942](https://github.com/NousResearch/hermes-agent/issues/162942)：菜单行高度不一致（子触发项、复选框项缺少尺寸设置）
- [#163051](https://github.com/NousResearch/hermes-agent/issues/163051)：重设计 bug/UX 问题追踪

---

## 6. 功能请求与路线图信号

### 活跃中的功能请求

| Issue | 组件 | 请求 | 社区关注度 |
|-------|-----------|---------|-------------------|
| #64890 | MCP | 将每次运行元数据从 POST /v1/runs 传播至 MCP tools/call 请求 | 10 条评论 |
| #152998 | kanban | 在卡片之间绘制依赖边 | 1 条评论 |

### 分析

- **MCP 可扩展性**（#64890）是互动量最高的功能请求。随着企业用户采用 Hermes，MCP 服务器需要将请求与原始用户/运行进行关联以支持审计、计费和访问控制，这一点日益重要。该请求可能预示着企业级采用的增长。

- **Kanban 依赖可视化**（#152998）显示依赖边数据已在 board payload 中可用，特性实现正在推进中。

- **插件生态增长**：新 PR 将 Hermes Mesh（#163055）和 Tapline（#163557）添加至插件目录，表明第三方集成生态保持健康发展。

### 预测的近期优先级

1. Windows Desktop 稳定性修复（MSIX、进程生命周期、UI 卡顿）
2. MCP 协议 v2 迁移完成（#163702）
3. 包管理器原子更新行为（#151164）
4. 桌面重设计回归清理

---

## 7. 用户反馈摘要

### 痛点

**Windows 体验下降：**
- MSIX 安装无法自动启动网关（#154335）
- Desktop 周期性出现 15–25 秒卡顿（#163475）
- 工单桥接器计时器行为与预期不符（#151351）
- Windows 上文件工具路径验证缺失（#121662）

**跨平台一致性问题：**
- macOS kanban 工作进程被误识别为已回收（#135344）
- 进程传输缓存过期被误分类（#163323）
- SSH sync_back 恢复已删除的 skills（#140024）

**核心可靠性：**
- 终端布尔参数验证拒绝有效输入（#123345）
- 活动项目的 checkpoint 存储无限增长（2.85 GiB，未回收任何空间）（#122551）
- WhatsApp 会话损坏产生重连循环（#163178）
- 消息来源聊天的压缩失败（#144422）

**桌面重设计带来的摩擦：**
- 分组/排序控件被移除（#162911）
- 会话颜色变更不重新绘制，需重新挂载（#141434）
- 编辑 Agent 对话框在高级选项展开时布局错乱（#163640）
- 菜单行尺寸不一致（#162942）

### 正面信号

- Mermaid 图表渲染修复（#40493）已关闭——积极响应
- Cloudflare Workers AI 提供商接入（#108691）已合并——扩展了模型选项
- Desktop 实时 Bot Computer Screen（#163412）已合并——特性采用强劲

---

## 8. 待处理积压

### 需要维护者关注的长期待回复或停滞 Issue

| Issue | 存在时间 | 组件 | 摘要 | 缺口 |
|-------|-----|-----------|---------|-----|
| #64890 | 约 5 个月 | MCP | 每次运行元数据传播——企业价值高，10 条评论，无 PR | 需要批准或分阶段 RFC |
| #62457 | 约 5 个月 | cron | Gateway-shutdown 触发崩溃断路器——6 条评论 | 根因分析停滞 |
| #122551 | 约 3 个月 | cli | 活动项目的 checkpoint 存储永不清理（2.85 GiB） | 需要分类/负责人分配 |
| #163178 | 2 天 | gateway/WhatsApp | 重连后会话损坏——上游（Baileys）涉及 | 需要上游协调或变通方案 |
| #121662 | 约 3 个月 | tools/file | Windows 上未拒绝 `/dev/zero` 和 `/etc/hosts` | P4 但涉及安全 |

### 等待 Review 的 PR

| PR | 存在时间 | 组件 | 摘要 | 阻塞情况 |
|----|-----|-----------|---------|----------|
| #163702 | 1 天 | MCP | SDK v2 切换、策略提取、废弃 knob 警告 | 特性已完成 |
| #163698 | 1 天 | MCP | auth 统一，删除 7 个模块 | 清理式重构 |
| #141876 | 约 1.5 个月 | memory | read 操作恢复 | 长期停滞 |

---

**本动态报告基于 2026-12-04 NousResearch/hermes-agent 的活动数据生成。**

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate this entire English technical report into Simplified Chinese. Let me go through it carefully and translate it while following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Use natural technical Chinese

Let me translate section by section:

Title: "QwenPaw Project Digest — 2026-12-04"
→ "QwenPaw 项目摘要 — 2026-12-04"

Section 1: "Today's Overview"
→ "今日概览"

Section 2: "Releases"
→ "版本发布"

Section 3: "Project Progress"
→ "项目进展"

Section 4: "Community Hot Topics"
→ "社区热点"

Section 5: "Bugs & Stability"
→ "缺陷与稳定性"

Section 6: "Feature Requests & Roadmap Signals"
→ "功能请求与路线图信号"

Section 7: "User Feedback Summary"
→ "用户反馈摘要"

Section 8: "Backlog Watch"
→ "积压关注"

Summary Table
→ "摘要表格"

Let me now translate the full content:
</think>


# QwenPaw 项目摘要 — 2026-12-04

## 1. 今日概览

过去 24 小时内，QwenPaw 保持强劲的开发活跃度，共更新了 26 个 issue 和 50 个 PR。项目发布了 **v2.3.1-beta.2**，修复了关键的 RPC 和控制台问题。社区参与度高涨，12 个 PR 已合并/关闭，多个插件系统、控制台 UI 和频道协议的 bug 正在修复中。项目整体健康，多个子系统均有活跃维护，但视频_memory 插件仍有多个历史遗留 bug 待清理。

---

## 2. 版本发布

### v2.3.1-beta.2 (Beta)
**发布页面：** https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.2

**本次更新内容：**
| PR | 作者 | 描述 |
|----|--------|-------------|
| [#8818](https://github.com/agentscope-ai/QwenPaw/pull/8818) | @pcbeingused33 | fix(plugins): 记录 RPC 请求处理器中的未处理错误 |
| [#8862](https://github.com/agentscope-ai/QwenPaw/pull/8862) | @zhaozhuang521 | fix(console): 防止工具配置刷新循环 |

**评估：** 这是一个以稳定性为导向的 beta 版本，包含两个针对性修复。预计无破坏性变更。RPC 错误日志改进将有助于生产环境调试。

---

## 3. 项目进展

### 已合并/关闭的 PR（过去 24 小时共 12 个）
合并活动表明多领域维护工作正在积极推进：

| PR | 规模 | 领域 | 概要 |
|----|------|------|---------|
| [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) | S | providers | 在 OpenAI 兼容模型发现中识别 `max_input_tokens`（修复 [#8890](https://github.com/agentscope-ai/QwenPaw/issues/8890)） |
| [#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933) | XS | video_memory | 在 `merged_graph_payload` 中将根主题强制转为 str 并保护 null 值（修复 [#8931](https://github.com/agentscope-ai/QwenPaw/issues/8931)） |
| [#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932) | XS | video_memory | 将折叠的短尾段落上限限制为 `max_scene_sec`（修复 [#8930](https://github.com/agentscope-ai/QwenPaw/issues/8930)） |
| [#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917) | S | video_memory | 在 `extract_json` 中扫描最长有效 JSON |
| [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915) | S | creator | 在 `_find_balanced_json` 中验证平衡的 JSON 候选项 |
| [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027) | S | channel-protocol | 在容量错误前回收泄漏的活跃路由 |
| [#9055](https://github.com/agentscope-ai/QwenPaw/pull/9055) | XS | channels | 在句子边界处分隔长行 |
| [#9054](https://github.com/agentscope-ai/QwenPaw/pull/9054) | XS | envs | 尊重持久化的 `QWENPAW_CORS_ORIGINS` |
| [#8615](https://github.com/agentscope-ai/QwenPaw/pull/8615) | XS | providers | 识别网关 context-overflow 的 400 错误 |
| [#9031](https://github.com/agentscope-ai/QwenPaw/pull/9031) | XS | cli | 修复 CLI 清理探针超时问题 |
| [#9033](https://github.com/agentscope-ai/QwenPaw/pull/9033) | S | console | 保护侧边栏会话切换和过时的提交 |
| [#9057](https://github.com/agentscope-ai/QwenPaw/pull/9057) | S | plugins | 在过时工具句柄被拒绝时发出警告 |

**主要进展：**
- **Provider 可靠性：** 修复了上下文窗口检测和 OpenAI 兼容网关的溢出处理
- **Channel 稳定性：** 解决了可能导致长时间运行后容量耗尽的路由泄漏问题
- **视频创作：** 修复了多个 video_memory bug，处理 JSON 解析和分段边界情况
- **插件系统：** 改进了过时工具处理诊断

### 正在评审中的显著 Open PR
| PR | 规模 | 功能 | 状态 |
|----|------|---------|--------|
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) | XXXL | PowerContext 准备上下文和 Artifact API | 评审中 |
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | L | llama.cpp GPU 控制 + 自动更新 | 评审中 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | XXL | 托管 MLX 引擎 + 自动更新 | Open |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | XL | 控制台 GPU 和自动更新控制 | Open |

---

## 4. 社区热点

### 最活跃的 Issue（按讨论/评论数排序）

| Issue | 类型 | 标题 | 评论数 | 趋势 |
|-------|------|-------|----------|-------|
| [#8956](https://github.com/agentscope-ai/QwenPaw/issues/8956) | Bug | Creator App Tests 自 #8785 以来持续失败：共享恢复预算重新运行插件的终端强制步骤 | 4 | ✅ 已关闭 |
| [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) | Bug | chats.json 没有注册的聊天；会话文件未被修改 | 3 | 🔴 Open |
| [#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019) | Feature | 能否接入国产决策模型zleap | 3 | 🔴 Open |
| [#8844](https://github.com/agentscope-ai/QwenPaw/issues/8844) | Bug | 控制台消息列表无法键盘聚焦 | 3 | ✅ 已关闭 |
| [#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) | Question | 当前版本越来越卡了（NAS 性能下降） | 2 | 🔴 Open |
| [#8890](https://github.com/agentscope-ai/QwenPaw/issues/8890) | Bug | OpenAI 兼容发现忽略 `max_input_tokens` | 2 | 🔴 Open |
| [#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025) | Bug | 任务报告 Git 排除在包含模式字符的字面项目名下失效 | 2 | 🔴 Open |
| [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) | Bug | 工具调用无附带文本时被发送为纯文本 | 2 | 🔴 Open |
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) | Bug | 飞书通道在服务端轮换长连接后彻底失联 | 2 | 🔴 Open |

### 深层需求分析

1. **国际/东方市场集成（#9019）：** 请求集成国产决策模型"zleap"，表明对非西方 AI provider 的需求不断增长。这与 QwenPaw 现有的 DashScope/Qwen 支持相一致。

2. **平台可靠性（#8979, #8991）：** 会话持久化和通道重连问题表明生产部署场景下可靠性至关重要。飞书长连接行为（静默 14 分钟后失败）对企业用户尤其令人担忧。

3. **可访问性/用户体验（#8844, #9056）：** 键盘导航缺陷和资源受限设备（NAS）上的性能问题，凸显了更好的可访问性和资源优化的需求。

4. **模型 Provider 兼容性（#8890）：** `max_input_tokens` 发现问题影响了使用自定义 OpenAI 兼容 provider 的用户，指向 provider 抽象层的缺口。

---

## 5. 缺陷与稳定性

### 高严重性缺陷

| Issue | 严重性 | 标题 | 已有修复？ |
|-------|----------|-------|----------------|
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) | 🔴 高 | 飞书通道断连：静默 14 分钟无重连，所有回复均报 `CHANNEL_NOT_CONNECTED` | 暂无 |
| [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) | 🔴 高 | 无文本内容的工具调用被发送为纯文本而非执行 | 暂无 |
| [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027) | 🔴 高 | (PR) 失败回复后活跃路由泄漏 → 容量耗尽 | ✅ PR #9027 已合并 |

### 中等严重性缺陷

| Issue | 严重性 | 标题 | 已有修复？ |
|-------|----------|-------|----------------|
| [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) | 🟡 中 | chats.json 没有注册的聊天 | 暂无 |
| [#8890](https://github.com/agentscope-ai/QwenPaw/issues/8890) | 🟡 中 | OpenAI 兼容 `max_input_tokens` 被忽略 | ✅ PR #8974 已合并 |
| [#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978) | 🟡 中 | 桌面端外部链接按钮无法工作（`window.open` 未迁移） | 暂无 |
| [#9035](https://github.com/agentscope-ai/QwenPaw/issues/9035) | 🟡 中 | 纯 HTTP 控制台：`crypto.randomUUID` 错误阻止消息发送 | 暂无 |
| [#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025) | 🟡 中 | 项目名含特殊字符时 Git 排除失效 | 暂无 |
| [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) | 🟡 中 | 1980 年前的技能文件阻止备份创建 | 暂无 |

### 低严重性/边界情况

| Issue | 严重性 | 标题 | 已有修复？ |
|-------|----------|-------|----------------|
| [#8906](https://github.com/agentscope-ai/QwenPaw/issues/8906) | 🟢 低 | `_first_text_in_list()` 在前导空文本块时返回空字符串 | 暂无 |
| [#8908](https://github.com/agentscope-ai/QwenPaw/issues/8908) | 🟢 低 | `web_grounding as_list()` 将 null 关键字转为字符串 "None" | 暂无 |
| [#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044) | 🟢 低 | pre-commit mypy 在 Windows 上失败（10 个 arg-type 错误） | 暂无 |

### 稳定性总结
项目有 **1 个未修复的高危 bug**（飞书断连）和 **1 个高危功能回归**（工具调用静默失败）。合并的 PR #9027 解决了潜在的容量耗尽漏洞。通道协议可靠性是需要关注的领域。

---

## 6. 功能请求与路线图信号

### 新功能请求（过去 24 小时）

| Issue | 标题 | 可行性 | 社区影响 |
|-------|-------|-----------|------------------|
| [#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019) | 接入国产决策模型zleap | 高（与现有 DashScope 集成类似） | 中 |
| [#9039](https://github.com/agentscope-ai/QwenPaw/issues/9039) | tool_results offloader 缓存定期清理 | 高（用例明确） | 高 |
| [#9038](https://github.com/agentscope-ai/QwenPaw/issues/9038) | 使浏览器截图输出目录可配置 + TTL 清理 | 高（明确的部署需求） | 中 |
| [#9043](https://github.com/agentscope-ai/QwenPaw/issues/9043) | PPT SKILL缺少限制导致其他PPT退出 | 中（LibreOffice 依赖问题） | 中 |

### 路线图相关 PR

以下大型 PR 暗示了本地模型领域即将推出的功能：

| PR | 功能 | 规模 | 进度 |
|----|---------|------|----------|
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) + [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) + [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | 本地 GPU 模型支持（llama.cpp、MLX）带自动更新 | XL-XXL | 堆叠中，评审中 |
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) | PowerContext 准备上下文和 Artifact API | XXXL | 评审中 |
| [#8610](https://github.com/agentscope-ai/QwenPaw/pull/8610) | 紧凑型工具调用显示格式 | L | Open |
| [#7880](https://github.com/agentscope-ai/QwenPaw/pull/7880) | 仅升级工具策略钩子 | XL | 待评审 |

**预计下一版本功能：**
- 带 GPU 控制的本地模型支持（高置信度）
- 改进的工具调用 UI 格式（中-高置信度）
- 带 TTL 的增强缓存管理（中置信度）

---

## 7. 用户反馈摘要

### 发现的痛点

1. **性能下降（#9056）：** 用户报告 NAS 部署越来越慢，可能是功能膨胀和内存消耗导致的。"当前版本越来越卡了，在nas运行操作非常不顺畅" — 表明需要进行资源分析。

2. **生产可靠性（#8991）：** 企业用户在飞书集成中遇到静默失败，无告警或自动恢复机制。

3. **工具调用执行（#9004）：** 生成无文本工具调用的 Agent 静默失败，导致用户困惑，因为没有发生任何操作。

4. **外部链接处理（#8978）：** 桌面应用用户无法打开外部链接（如插件发布），表明从 `window.open` 到 `openExternalLink` 的迁移不完整。

5. **HTTP 控制台问题（#9035）：** 在纯 HTTP 上运行控制台的用户遇到 `crypto.randomUUID` 错误，阻止操作。

### 观察到的使用场景

- **NAS/家庭服务器部署：** 在网络附加存储上运行 QwenPaw 的高级用户
- **企业聊天集成：** 用于团队协作的飞书/Lark 频道部署
- **本地模型实验：** 对 llama.cpp 和 Apple Silicon MLX 支持日益增长的兴趣
- **内容创作：** 用于多媒体工作流的视频 memory 和 creator 插件使用

### 满意度信号

- Issue #8844（键盘导航）快速关闭，表明维护响应积极
- 多个 video_memory bug 修复表明插件质量改进正在推进
- PowerContext 集成 PR（#8376）显示了复杂的企业功能需求

---

## 8. 积压关注

### 需要维护者关注的 Issue

| Issue | 时长 | 优先级 | 标题 | 最近更新 |
|-------|-----|----------|-------|-------------|
| [#8890](https://github.com/agentscope-ai/QwenPaw/issues/8890) | 10 天 | 🟡 中 | OpenAI 兼容发现忽略 `max_input_tokens` | 2026-12-03 | ✅ 在 #8974 中修复 |
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) | 4 天 | 🔴 高 | 飞书通道静默断连（14 分钟） | 2026-12-03 | 需要分类 |
| [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) | 3 天 | 🔴 高 | 仅工具回复未被执行 | 2026-12-03 | 需要分类 |
| [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) | 4 天 | 🟡 中 | chats.json 注册失败 | 2026-12-03 | 需要分类 |
| [#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019) | 2 天 | 🟢 低 | 国产模型集成请求 | 2026-12-03 | 需要回复 |
| [#9043](https://github.com/agentscope-ai/QwenPaw/issues/9043) | 1 天 | 🟡 中 | PPT 技能干扰其他实例 | 2026-12-03 | 需要分类 |

### 需要评审的停滞 PR

| PR | 时长 | 规模 | 功能 | 阻塞原因 |
|----|-----|------|---------|------------|
| [#7880](https://github.com/agentscope-ai/QwenPaw/pull/7880) | 约 74 天 | XL | 仅升级工具策略钩子 | 待评审 |
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) | 约 43 天 | XXXL | PowerContext 内存 + Artifact API | 评审中 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | 约 25 天 | XXL | 托管 MLX 引擎 | 堆叠在 #8649 上 |

### 技术债务指标

1. **video_memory 插件：** 6+ 个 issue（#8914、#8916、#8930、#8931、#8904、#8910）在 2 天内由同一报告者提交，表明需要进行系统审查

2. **Windows 兼容性（#9044）：** pre-commit mypy 在 Windows 上失败，表明跨平台贡献者的 CI 存在缺口

3. **Provider 抽象不一致：** 不同 provider 处理上下文窗口的方式不同（max_tokens vs max_input_tokens）

---

## 摘要表格

| 指标 | 数值 |
|--------|-------|
| 总 Issue（过去 24 小时） | 26（21 open，5 closed） |
| 总 PR（过去 24 小时） | 50（38 open，12 merged/closed） |
| 新版本发布 | 1（v2.3.1-beta.2） |
| 高危缺陷 | 2 个未修复 |
| 中危缺陷 | 6 个（1 个已修复） |
| 功能请求 | 4 个 |
| 进行中的大型 PR | 4 个（本地模型功能） |

**整体健康状况：** 🟡 **中等** — 开发活跃，PR 吞吐量良好，但通道可靠性和工具执行的关键缺陷需要关注。本地模型功能集似乎接近合并就绪状态。

---

*摘要基于 agentscope-ai/QwenPaw 的 GitHub 数据生成，日期为 2026-12-04*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this while following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese - not literal word-for-word

Let me translate section by section:

---

# ZeroClaw Project Digest — 2026-12-04

# ZeroClaw 项目简报 — 2026-12-04

## 1. Today's Overview

## 一、今日概览

ZeroClaw maintains a very high velocity today with **29 issues and 50 PRs updated** in the last 24 hours, signaling intense development activity. No new releases shipped, but the project is actively working through a **critical S1 security regression**: the CI `Security` job is blocked on every build due to `RUSTSEC-2026-0459` (libsqlite3-sys 0.38.2, bundled SQLite 3.53.2). A fix PR (#12322) is open and updating. Meanwhile, 4 issues closed and 5 PRs reached merged/closed state, indicating steady progress on the backlog. Overall health is **good with one urgent blocker** that the team is actively addressing.

ZeroClaw 今天保持了极高的活跃度——过去 24 小时内有 **29 个 issue 和 50 个 PR 进行了更新**，表明开发正处于密集推进阶段。本日无新版本发布，但项目正在积极应对一个 **S1 级别的安全回归问题**：CI 的 `Security` 任务因 `RUSTSEC-2026-0459`（libsqlite3-sys 0.38.2，捆绑的 SQLite 3.53.2）而无法通过，每次构建都会失败。修复 PR（#12322）已提交并持续更新中。同时，4 个 issue 已关闭，5 个 PR 已合并/关闭，说明积压工作正在稳步推进。整体状态评估为 **"良好，但存在一个亟待解决的阻塞问题"**，团队正在全力处理。

---

## 2. Releases

## 二、版本发布

**No new releases today.** The project is tracking toward v0.9.1 (per issue #12320 in-progress tag), with the SQLite security upgrade being the primary release gate.

**本日无新版本发布。** 项目正推进 v0.9.1 版本（根据 issue #12320 的 in-progress 标签），SQLite 安全升级是本次发布的主要关卡。

---

## 3. Project Progress

## 三、项目进展

### Merged / Closed (last 24h)

### 已合并 / 已关闭（过去 24 小时）

| # | Item | Outcome |
|---|------|---------|
| #11658 | Web chat input focus bug | **Closed** — S3 minor UX fix |
| #12350 | Telegram CI test hang | **Closed** — S3 test timeout issue |
| #12941 | Config V1/V3 detection with IRC/Twitch/WATI alias | **Closed** — S2 degraded behavior fix |
| #12889 | `resolve_peer_set` doesn't trim ignore entries | **Closed** — S3 minor bug |
| — | 5 PRs reached merged/closed state | Pull requests advancing |

| # | 条目 | 结果 |
|---|------|---------|
| #11658 | Web 聊天输入框焦点缺失 bug | **已关闭** — S3 轻微 UX 修复 |
| #12350 | Telegram CI 测试挂起 | **已关闭** — S3 测试超时问题 |
| #12941 | 配置 V1/V3 检测与 IRC/Twitch/WATI 别名冲突 | **已关闭** — S2 降级行为修复 |
| #12889 | `resolve_peer_set` 未对 ignore 条目进行修剪 | **已关闭** — S3 小问题 |
| — | 5 个 PR 已合并/关闭 | Pull request 持续推进 |

### Notable PRs Advancing

### 值得关注的推进中 PR

| PR | Title | Size | Status |
|----|-------|------|--------|
| [#12987](https://github.com/zeroclaw-labs/zeroclaw/pull/12987) | Capture compatible content and partial tools | S | Open |
| [#12985](https://github.com/zeroclaw-labs/zeroclaw/pull/12985) | Retain complete Gemini output and usage | S | Open |
| [#12986](https://github.com/zeroclaw-labs/zeroclaw/pull/12986) | OIDC refresh-grant hand-off groundwork | S | Open (risk:high) |
| [#12844](https://github.com/zeroclaw-labs/zeroclaw/pull/12844) | Opt-in Codex backend for web search | XL | Open (risk:high) |
| [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) | Preview native local Turso for fresh stores | XL | Draft |
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) | Pass literal arguments to skill executables without shell | XL | Open |
| [#12742](https://github.com/zeroclaw-labs/zeroclaw/pull/12742) | Add TrustedRouter model provider | M | Open |
| [#12779](https://github.com/zeroclaw-labs/zeroclaw/pull/12779) | Validate on-disk config before admin reload | M | Open |
| [#12775](https://github.com/zeroclaw-labs/zeroclaw/pull/12775) | Guard SQLite embedding repairs against concurrent edits | S | Open |
| [#12782](https://github.com/zeroclaw-labs/zeroclaw/pull/12782) | Enforce owner-scoped supersession for named agents | M | Open |
| [#12404](https://github.com/zeroclaw-labs/zeroclaw/pull/12404) | Telegram: hand replied-to documents as files | L | Open |
| [#12322](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) | **Upgrade bundled SQLite (RUSTSEC-2026-0459)** | S | Open (risk:high) |
| [#12371](https://github.com/zeroclaw-labs/zeroclaw/pull/12371) | Process Telegram edited_message updates | L | Open |
| [#11601](https://github.com/zeroclaw-labs/zeroclaw/pull/11601) | Classify Telegram transcription failures & bound retries | XL | Open (risk:high) |
| [#12271](https://github.com/zeroclaw-labs/zeroclaw/pull/12271) | Route external peers to explicit destination | XL | Open |
| [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596) | Independent browser username/password & TOTP access | XL | Open |
| [#11076](https://github.com/zeroclaw-labs/zeroclaw/pull/11076) | Add agy_cli coding-CLI tool for Antigravity CLI | XL | Open |
| [#12691](https://github.com/zeroclaw-labs/zeroclaw/pull/12691) | Show Codex subscription usage in web chat | XL | Open |

| PR | 标题 | 规模 | 状态 |
|----|-------|------|--------|
| [#12987](https://github.com/zeroclaw-labs/zeroclaw/pull/12987) | 捕获兼容内容与部分工具 | S | Open |
| [#12985](https://github.com/zeroclaw-labs/zeroclaw/pull/12985) | 保留完整的 Gemini 输出与用量 | S | Open |
| [#12986](https://github.com/zeroclaw-labs/zeroclaw/pull/12986) | OIDC 刷新授权交接准备工作 | S | Open（风险：高） |
| [#12844](https://github.com/zeroclaw-labs/zeroclaw/pull/12844) | 可选的 Codex 网络搜索后端 | XL | Open（风险：高） |
| [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) | 预览本地 Turso 原生支持 | XL | Draft |
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) | 向技能可执行文件传递字面参数（绕过 shell） | XL | Open |
| [#12742](https://github.com/zeroclaw-labs/zeroclaw/pull/12742) | 添加 TrustedRouter 模型提供商 | M | Open |
| [#12779](https://github.com/zeroclaw-labs/zeroclaw/pull/12779) | 管理员重载前验证磁盘配置 | M | Open |
| [#12775](https://github.com/zeroclaw-labs/zeroclaw/pull/12775) | 防止并发编辑破坏 SQLite 向量修复 | S | Open |
| [#12782](https://github.com/zeroclaw-labs/zeroclaw/pull/12782) | 对命名代理强制所有者作用域覆盖 | M | Open |
| [#12404](https://github.com/zeroclaw-labs/zeroclaw/pull/12404) | Telegram：将回复的文档作为文件处理 | L | Open |
| [#12322](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) | **升级捆绑的 SQLite（RUSTSEC-2026-0459）** | S | Open（风险：高） |
| [#12371](https://github.com/zeroclaw-labs/zeroclaw/pull/12371) | 处理 Telegram edited_message 更新 | L | Open |
| [#11601](https://github.com/zeroclaw-labs/zeroclaw/pull/11601) | 对 Telegram 转录失败进行分类并限制重试 | XL | Open（风险：高） |
| [#12271](https://github.com/zeroclaw-labs/zeroclaw/pull/12271) | 将外部对等节点路由至显式目标 | XL | Open |
| [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596) | 独立的浏览器用户名/密码与 TOTP 访问 | XL | Open |
| [#11076](https://github.com/zeroclaw-labs/zeroclaw/pull/11076) | 添加 agy_cli coding-CLI 工具（Antigravity CLI） | XL | Open |
| [#12691](https://github.com/zeroclaw-labs/zeroclaw/pull/12691) | 在 Web 聊天中展示 Codex 订阅用量 | XL | Open |

---

## 4. Community Hot Topics

## 四、社区热点

### Most Active Issues (by comments)

### 讨论最活跃的 Issue（按评论数）

| # | Title | Comments | Category | Analysis |
|---|-------|----------|----------|----------|
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) | Realtime voice-host channel (backend-agnostic WS client) | **7** | Feature / Voice | Strong interest in a unified voice architecture separating audio (mic, VAD, ASR, TTS) from the LLM brain via text + control-event contract. CrispASR reference, Wyoming-aligned. Active since June 2026. |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | Write-only WebUI credential management & scoped secret references | **5** | Feature / Security | Operator-only credential catalog with write-only creation and controlled references. Draft PR #12402 covers TLS bindings. |
| [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | **Memory recall cross-agent content leak** | **4** | Bug / Security | **Critical** — shared memory store content can leak across agent isolation boundaries. Per-agent scoping exists in `zeroclaw-memory` but the runtime injection path bypasses it. |
| [#7944](https://github.com/zeroclaw-labs/zeroclaw/issues/7944) | Voice satellite (ESP32/smartphone/PWA) | **3** | Feature / Voice | Satellite device tracking for physical voice assistants. Depends on #7943. |
| [#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) | **Security CI fails on every build (RUSTSEC-2026-0459)** | **3** | Bug / Security | **S1 blocker** — `Security` job fails on every CI run, blocking all PR merges. Fix PR #12322 is open. |
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) | Goal Mode implementation roadmap | **2** | Tracker | Coordinates V1/V2/V3 Goal Mode across accepted decisions. |
| [#10406](https://github.com/zeroclaw-labs/zeroclaw/issues/10406) | Gemini speech-to-speech broker channel | **2** | Tracker | Bounded implementation tracker for Gemini Live broker channel. |

| # | 标题 | 评论数 | 类别 | 分析 |
|---|-------|----------|----------|----------|
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) | 实时语音主机频道（后端无关的 WebSocket 客户端） | **7** | 功能 / 语音 | 社区对统一语音架构有强烈兴趣，通过文本+控制事件契约将音频层（麦克风、VAD、ASR、TTS）与 LLM 大脑分离。参考了 CrispASR，与 Wyoming 协议对齐。2026 年 6 月起持续活跃。 |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | WebUI 只写凭证管理与作用域化密钥引用 | **5** | 功能 / 安全 | 仅管理员可见的凭证目录，支持只写创建和受控引用。Draft PR #12402 覆盖了 TLS 绑定部分。 |
| [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | **记忆召回的跨 Agent 内容泄露** | **4** | Bug / 安全 | **严重** — 共享记忆存储的内容可能泄露至 Agent 隔离边界之外。`zeroclaw-memory` 中已有 Agent 级作用域机制，但运行时注入路径绕过了该机制。 |
| [#7944](https://github.com/zeroclaw-labs/zeroclaw/issues/7944) | 语音卫星设备（ESP32/手机/PWA） | **3** | 功能 / 语音 | 物理语音助手卫星设备追踪。依赖于 #7943。 |
| [#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) | **Security CI 每次构建都失败（RUSTSEC-2026-0459）** | **3** | Bug / 安全 | **S1 阻塞** — `Security` 任务在每次 CI 运行时都失败，阻止所有 PR 合并。修复 PR #12322 已提交。 |
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) | Goal Mode 实现路线图 | **2** | Tracker | 协调各已接受决策下的 V1/V2/V3 Goal Mode。 |
| [#10406](https://github.com/zeroclaw-labs/zeroclaw/issues/10406) | Gemini 语音到语音经纪人频道 | **2** | Tracker | Gemini Live 经纪人频道的有界实现追踪器。 |

### Most Active PRs (by engagement footprint)

### 参与度最高的 PR（按影响力）

The highest-visibility PRs are the **XL-sized feature stacks**: `#12596` (independent browser credential scopes), `#12691` (Codex usage panel), `#12844` (Codex web search backend), `#12784` (local Turso preview), `#12744` (shell-less skill arguments), and `#11076` (Antigravity CLI integration). These represent substantial feature investments across the provider, tool, and web layers.

最受关注的 PR 是 **XL 规模的功能模块**：`#12596`（独立的浏览器凭证作用域）、`#12691`（Codex 用量面板）、`#12844`（Codex 网络搜索后端）、`#12784`（本地 Turso 预览）、`#12744`（无 shell 技能参数传递）、以及 `#11076`（Antigravity CLI 集成）。这些代表了跨越提供商层、工具层和 Web 层的重大功能投入。

---

## 5. Bugs & Stability

## 五、Bug 与稳定性

Ranked by severity, active bugs reported today:

按严重程度排序的活跃 Bug：

| Severity | # | Title | Status | Fix PR? |
|----------|---|-------|--------|---------|
| **S1** | [#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) | Security CI fails every build — RUSTSEC-2026-0459 | Open, in-progress | [#12322](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) |
| **S1** | [#12138](https://github.com/zeroclaw-labs/zeroclaw/issues/12138) | Login shell runs `~/.zshenv` before every command — allowlist bypass + persistence | Open | — |
| **S1** | [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | Memory recall bypasses per-agent scoping (cross-agent content leak) | Open | — |
| **S2** | [#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924) | Telegram approval card truncates tool args to 80 chars, no config knob | Open | — |
| **S2** | [#12815](https://github.com/zeroclaw-labs/zeroclaw/issues/12815) | Tool loop drops model call usage when channel turn stops externally | Open | — |
| **S2** | [#12606](https://github.com/zeroclaw-labs/zeroclaw/issues/12606) | `a2a.client.peers` cannot be set via config set/patch | Open | — |
| **S2** | [#12045](https://github.com/zeroclaw-labs/zeroclaw/issues/12045) | Response bodies buffered whole before size cap (link_enricher, WeChat, multimodal) | Open | — |
| **S2** | [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | Config migrate keeps both `channels` and `channels_config`, fails to load | Open | — |
| **S2** | [#12941](https://github.com/zeroclaw-labs/zeroclaw/issues/12941) | Config with no schema_version misread as V1 with IRC/Twitch/WATI alias | **Closed** | — |
| **S3** | [#11658](https://github.com/zeroclaw-labs/zeroclaw/issues/11658) | Web chat input doesn't regain focus after reply | **Closed** | — |
| **S3** | [#12350](https://github.com/zeroclaw-labs/zeroclaw/issues/12350) | Telegram CI tests hang until 30-min timeout | **Closed** | — |
| **S3** | [#12889](https://github.com/zeroclaw-labs/zeroclaw/issues/12889) | `resolve_peer_set` doesn't trim padded `ignore` entries | **Closed** | — |
| **S3** | [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) | Empty channel section creates broken default alias | Open | — |
| **S3** | [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956) | Empty skill directory blocks that skill name permanently | Open | — |
| **S3** | [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) | Live Logs stays empty after failed first page until manual refresh | Open | — |
| **S3** | [#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649) | Channel-routed tools registered when channel doesn't exist | Open | — |
| **S3** | [#12685](https://github.com/zeroclaw-labs/zeroclaw/issues/12685) | Telegram callback_query with arbitrary data silently dropped | Open | — |

| 严重程度 | # | 标题 | 状态 | 修复 PR？ |
|----------|---|-------|--------|---------|
| **S1** | [#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) | Security CI 每次构建都失败 — RUSTSEC-2026-0459 | Open，进行中 | [#12322](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) |
| **S1** | [#12138](https://github.com/zeroclaw-labs/zeroclaw/issues/12138) | 登录 shell 每次命令前都执行 `~/.zshenv` — 白名单绕过 + 持久化 | Open | — |
| **S1** | [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | 记忆召回绕过 Agent 级作用域（跨 Agent 内容泄露） | Open | — |
| **S2** | [#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924) | Telegram 审批卡片将工具参数截断至 80 字符，无配置项 | Open | — |
| **S2** | [#12815](https://github.com/zeroclaw-labs/zeroclaw/issues/12815) | 工具循环在外部屋代理停止时丢弃模型调用用量 | Open | — |
| **S2** | [#12606](https://github.com/zeroclaw-labs/zeroclaw/issues/12606) | `a2a.client.peers` 无法通过 config set/patch 设置 | Open | — |
| **S2** | [#12045](https://github.com/zeroclaw-labs/zeroclaw/issues/12045) | 响应体在大小限制前整体缓冲（link_enricher、微信、多模态） | Open | — |
| **S2** | [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | 配置迁移保留 `channels` 和 `channels_config` 两者，导致加载失败 | Open | — |
| **S2** | [#12941](https://github.com/zeroclaw-labs/zeroclaw/issues/12941) | 无 schema_version 的配置被误读为带 IRC/Twitch/WATI 别名的 V1 | **已关闭** | — |
| **S3** | [#11658](https://github.com/zeroclaw-labs/zeroclaw/issues/11658) | Web 聊天输入框在回复后未恢复焦点 | **已关闭** | — |
| **S3** | [#12350](https://github.com/zeroclaw-labs/zeroclaw/issues/12350) | Telegram CI 测试挂起直到 30 分钟超时 | **已关闭** | — |
| **S3** | [#12889](https://github.com/zeroclaw-labs/zeroclaw/issues/12889) | `resolve_peer_set` 未对填充的 `ignore` 条目进行修剪 | **已关闭** | — |
| **S3** | [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) | 空频道段创建了损坏的默认别名 | Open | — |
| **S3** | [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956) | 空技能目录永久阻塞该技能名称 | Open | — |
| **S3** | [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) | 首次页面加载失败后实时日志保持空白，直到手动刷新 | Open | — |
| **S3** | [#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649) | 频道路由工具在频道不存在时仍被注册 | Open | — |
| **S3** | [#12685](https://github.com/zeroclaw-labs/zeroclaw/issues/12685) | Telegram callback_query 携带任意数据被静默丢弃 | Open | — |

**Key stability signals:** Three S1 bugs remain open — two security-related (memory cross-agent leak, zshenv allowlist bypass) and one CI infrastructure (SQLite advisory). The SQLite issue has a clear fix path (PR #12322). The other two S1 issues need maintainer attention. Notably, 3 S3 bugs closed today, showing cleanup velocity.

**关键稳定性信号：** 三个 S1 Bug 仍未解决——其中两个涉及安全（记忆跨 Agent 泄露、zshenv 白名单绕过），一个涉及 CI 基础设施（SQLite 警告）。SQLite 问题有明确的修复路径（PR #12322）。另外两个 S1 问题需要维护者关注。值得注意的是，今天有 3 个 S3 Bug 关闭，说明清理速度良好。

---

## 6. Feature Requests & Roadmap Signals

## 六、功能请求与路线图信号

### High-Interest Features

### 高需求功能

| # | Title | Priority | Analysis |
|---|-------|----------|----------|
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) | Realtime voice-host channel (WS client) | p2 | Long-running feature with active engagement. Positions ZeroClaw as a backend-agnostic voice brain. Likely candidate for near-term implementation given community interest. |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | Write-only WebUI credential management | p2 | Addresses operator security needs. Draft PR #12402 covers TLS bindings subset. |
| [#12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891) | Per-agent switch to turn off automatic memory recall | — | Simple config addition `[agents.<alias>.memory] auto_recall`. Straightforward to implement. |
| [#12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899) | Start web chat from link (`/agent/<alias>/new`) | — | UX improvement for browser search integration. |
| [#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) | Topic summary for each conversation in session picker | — | UI polish enhancing conversation navigation. |
| [#12969](https://github.com/zeroclaw-labs/zeroclaw/issues/12969) | Clarify memory backend labels for inert per-agent selectors | — | UI/UX clarity fix. |
| [#12939](https://github.com/zeroclaw-labs/zeroclaw/issues/12939) | Retire unused gateway voice duplex protocol and Vad trait | — | Cleanup/dead code removal. Low risk, good hygiene. |
| [#12960](https://github.com/zeroclaw-labs/zeroclaw/issues/12960) | Test CLI reserved plugin names match tool factory refusal | — | Quality assurance task for plugin system. |

| # | 标题 | 优先级 | 分析 |
|---|-------|----------|----------|
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) | 实时语音主机频道（WebSocket 客户端） | p2 | 长期活跃的功能。定位 ZeroClaw 为后端无关的语音大脑。考虑到社区兴趣，可能成为近期实现的目标。 |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | WebUI 只写凭证管理 | p2 | 满足运维安全需求。Draft PR #12402 覆盖了 TLS 绑定子集。 |
| [#12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891) | Agent 级开关：关闭自动记忆召回 | — | 简单的配置项添加 `[agents.<alias>.memory] auto_recall`。实现难度低。 |
| [#12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899) | 从链接启动 Web 聊天（`/agent/<alias>/new`） | — | 改进浏览器搜索集成的 UX。 |
| [#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) | 会话选择器中每个对话显示话题摘要 | — | 提升对话导航体验的 UI 优化。 |
| [#12969](https://github.com/zeroclaw-labs/zeroclaw/issues/12969) | 明确记忆后端标签中惰性 Agent 选择器的语义 | — | UI/UX 澄清修复。 |
| [#12939](https://github.com/zeroclaw-labs/zeroclaw/issues/12939) | 移除未使用的网关语音双工协议和 Vad trait | — | 清理/死代码移除。低风险，良好的代码卫生习惯。 |
| [#12960](https://github.com/zeroclaw-labs/zeroclaw/issues/12960) | 测试 CLI 保留插件名与工具工厂拒绝行为一致 | — | 插件系统质量保证任务。 |

### Roadmap Trackers

### 路线图追踪

| # | Title | Scope |
|---|-------|-------|
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) | Goal Mode implementation roadmap | V1/V2/V3 batching |
| [#10406](https://github.com/zeroclaw-labs/zeroclaw/issues/10406) | Gemini speech-to-speech broker channel | Accepted RFC #8780 |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | Daemon-held OIDC refresh grants (ADR-017) | Identity/access security |

| # | 标题 | 范围 |
|---|-------|-------|
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) | Goal Mode 实现路线图 | V1/V2/V3 批处理 |
| [#10406](https://github.com/zeroclaw-labs/zeroclaw/issues/10406) | Gemini 语音到语音经纪人频道 | 已接受 RFC #8780 |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | 守护进程持有的 OIDC 刷新授权（ADR-017） | 身份/访问安全 |

**Prediction:** Given the active CI blocker (#12320) and the v0.9.1 in-progress tag, the next release is likely a security patch. Voice-host channel (#7943) and credential management (#12373) are strong candidates for a near-term feature release given sustained community interest.

**预测：** 考虑到当前的 CI 阻塞问题（#12320）和 v0.9.1 的 in-progress 标签，下一个版本很可能是安全补丁。语音主机频道（#7943）和凭证管理（#12373）凭借持续的社区关注度，是近期功能发布的强有力候选。

---

## 7. User Feedback Summary

## 七、用户反馈摘要

### Pain Points Reported

### 用户痛点

1. **Memory isolation failure** (#11912) — Users relying on per-agent memory scoping are experiencing cross-agent content leakage. This undermines trust in multi-tenant/multi-agent deployments.
2. **Telegram UX gaps** — Tool argument truncation at 80 chars (#12924) and silently dropped callback queries (#12685) frustrate supervised workflow users.
3. **Config migration fragility** — Multiple config issues (#12944, #12941, #12943) indicate that schema migration edge cases are causing user friction during upgrades.
4. **Shell sandboxing concerns** — The `~/.zshenv` sourcing issue (#12138) is a serious security concern for users running with `workspace_only = false` or `level = "full"`.
5. **Web UI polish gaps** — Focus restoration (#11658, now closed), live log refresh (#12958), and session identification (#12968) indicate web dashboard refinement needs.
6. **Memory recall always-on** — Users want per-agent control over automatic memory injection (#12891), suggesting the current default behavior isn't universal.

1. **记忆隔离失效**（#11912）——依赖 Agent 级记忆作用域的用户正经历跨 Agent 内容泄露。这损害了多租户/多 Agent 部署的信任基础。
2. **Telegram UX 缺陷** ——工具参数被截断至 80 字符（#12924）以及静默丢弃的 callback query（#12685）令监督工作流用户感到沮丧。
3. **配置迁移脆弱** ——多个配置问题（#12944、#12941、#12943）表明架构迁移的边界情况在升级时给用户造成了摩擦。
4. **Shell 沙箱问题** ——`~/.zshenv` 溯源问题（#12138）对使用 `workspace_only = false` 或 `level = "full"` 的用户构成严重安全隐患。
5. **Web UI 打磨不足** ——焦点恢复（#11658，已关闭）、实时日志刷新（#12958）和会话标识（#12968）表明 Web 控制台需要改进。
6. **记忆召回默认开启** ——用户希望对自动记忆注入进行 Agent 级控制（#12891），说明当前默认行为并非通用需求。

### Positive Signals

### 正面信号

- Telegram edited message support (#12371) and replied-to document handling (#12404) address real workflow needs.
- Skills passing literal arguments without shell (#12744) directly addresses security-conscious user demands.
- Independent browser credential scopes (#12596) shows the project listens to fine-grained security requests.
- The local Turso preview (#12784) suggests interest in self-hosted options.

- Telegram edited message 支持（#12371）和回复文档处理（#12404）解决了真实的工作流需求。
- 技能绕过 shell 传递字面参数（#12744）直接响应了安全意识用户的需求。
- 独立的浏览器凭证作用域（#12596）表明项目在倾听细粒度的安全请求。
- 本地 Turso 预览（#12784）表明用户对自托管方案有兴趣。

---

## 8. Backlog Watch

## 八、积压关注

Issues and PRs that need maintainer attention:

需要维护者关注的 Issue 和 PR：

| # | Title | Age | Priority | Concern |
|---|-------|-----|----------|---------|
| [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | Memory cross-agent content leak | ~44 days | S1 | No fix PR exists; needs security review |
| [#12138](https://github.com/zeroclaw-labs/zeroclaw/issues/12138) | Login shell zshenv allowlist bypass | ~34 days | S1 | No fix PR; security team attention needed |
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) | Realtime voice-host channel | ~169 days | p2 | Long-running feature; needs architectural decision |
| [#7944](https://github.com/zeroclaw-labs/zeroclaw/issues/7944) | Voice satellite | ~169 days | p3 | Dependent on #7943; parking lot status |
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) | Goal Mode roadmap tracker | ~101 days | Tracker | Needs coordinated implementation push |
| [#11076](https://github.com/zeroclaw-labs/zeroclaw/pull/11076) | Antigravity CLI tool | ~72 days | XL | Large PR; needs review bandwidth |
| [#11601](https://github.com/zeroclaw-labs/zeroclaw/pull/11601) | Telegram transcription failures | ~58 days | XL, risk:high | Large PR with security implications |
| [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596) | Independent browser credential scopes | ~15 days | XL | Stacked on 3 other PRs; review complexity high |
| [#12691](https://github.com/zeroclaw-labs/zeroclaw/pull/12691) | Codex usage panel | ~11 days | XL | Depends on #12641 (merged); incremental |
| [#12784](https://github.com/zeroclaw-labs/zeroclaw/issues/12784) | Local Turso preview | ~6 days | Draft | Design feedback requested; needs direction |

| # | 标题 | 存在时间 | 优先级 | 关注点 |
|---|-------|-----|----------|---------|
| [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | 记忆跨 Agent 内容泄露 | ~44 天 | S1 | 无修复 PR；需要安全审查 |
| [#12138](https://github.com/zeroclaw-labs/zeroclaw/issues/12138) | 登录 shell zsh</think>



</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*