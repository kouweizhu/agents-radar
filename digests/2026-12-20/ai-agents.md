# OpenClaw 生态日报 2026-12-20

> Issues: 390 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-20 01:22 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the English text to Simplified Chinese
2. Preserve the exact Markdown structure (headings, tables, lists, blockquotes, etc.)
3. Keep URLs, link targets, code spans, numbers, dates, issue/PR references verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Use natural technical Chinese register
6. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate this carefully section by section.
</think>


# OpenClaw 项目日报 — 2026-12-20

---

## 1. 今日概览

OpenClaw 过去 24 小时活动量极高，共处理了 **390 个 issue** 和 **500 个 pull request**，反映出贡献者群体的高度活跃。本日发布了两个新版本 — **v2026.12.16**（稳定版，包含 288 次提交、239 个 PR、66 位贡献者）和 **v2026.12.18-beta.2**（Beta 版，支持 Gemini Helium）。项目在多渠道（Telegram、WhatsApp、Matrix）、多 agent 运行时（ACP、Codex、Claude Code）以及多平台目标（iOS、macOS、Windows、Linux）上均展现出强劲的发展势头。然而，仍有数个 **P0/P1 级别的 bug** 处于开放状态——尤其涉及会话状态损坏、macOS/Windows 平台特定回归以及升级/降级流程中的静默数据丢失路径——表明稳定性加固是本轮冲刺的主导主题。

---

## 2. 发布版本

### v2026.12.16（稳定版）

| 指标 | 数值 |
|---|---|
| 提交数 | 288 |
| PR 数 | 239 |
| 贡献者数 | 66 |

这是本轮迭代的主要稳定版本。完整发布说明请查阅 [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases)。使用 `latest`（2026.12.15）或 `extended-stable`（2026.11.33）通道的运维人员应查阅更新日志，了解行为变更。

---

### v2026.12.18-beta.2（Beta 版）

**亮点：**

- **Gemini Helium 支持** — 可使用 Google API Key 或 Google AI Ultra 计划选择 `google/gemini-helium`，支持从 `minimal` 到 `xhigh` 的多级思考强度。（[#227424](https://github.com/openclaw/openclaw/issues/227424)）— 感谢 @obviyus。
- **NemoChonk Nano 和 Flash 预览版** — OpenClaw 现已识别这些 Mistral 5 名称变体及其相关能力。

---

## 3. 项目进展

### 已合并/已关闭的 PR（今日）

| PR | 变更 | 影响 | 状态 |
|---|---|---|---|
| [#228461](https://github.com/openclaw/openclaw/pull/228461) | `fix(ci)`：在恢复会话工作区后检查后续工作 | CI 可靠性提升 | **已合并** |
| [#216990](https://github.com/openclaw/openclaw/pull/216990) | `fix(state)`：升级裁剪时跳过 SQLite sidecar 文件和运维方 `.bak` 文件 | 数据丢失防护；关闭 [#216984](https://github.com/openclaw/openclaw/issues/216984) | **已合并** |
| [#228439](https://github.com/openclaw/openclaw/pull/228439) | `fix(state)`：仅裁剪 OpenClaw 命名的恢复镜像 | 防止意外删除运维方备份 | **已合并** |
| [#228457](https://github.com/openclaw/openclaw/pull/228457) | `test`：移除已废弃的 SDK barrel guard | 内部清理 | **已合并** |
| [#228454](https://github.com/openclaw/openclaw/pull/228454) | `fix(ui)`：在刷新时保留设备文件夹输入项 | 环境清单页面的 UX 摩擦 | **已合并** |
| [#220081](https://github.com/openclaw/openclaw/pull/220081) | `improve(ios)`：在行内命名运行中的通话时显示箭头 | iOS UX 清晰度提升；关闭 [#220080](https://github.com/openclaw/openclaw/issues/220080) | **已合并** |
| [#223152](https://github.com/openclaw/openclaw/pull/223152) | `fix(memory-lancedb)`：清除依赖检查中未使用的导出 | CI 清理 | **已合并** |

### 推进中的活跃 PR

| PR | 变更 | 规模 | 优先级 | 等待方 |
|---|---|---|---|---|
| [#228473](https://github.com/openclaw/openclaw/pull/228473) | `feat`：在设置 > 模型拉取卡片中搜索 llmman 模型 | L | P2 | — |
| [#228350](https://github.com/openclaw/openclaw/pull/228350) | `feat`：允许受信任的协调者随你的 profile 发送 worker 修订版本 | M | P2 | 等待维护者审核 |
| [#228453](https://github.com/openclaw/openclaw/pull/228453) | `fix`：不要破坏 Telegram 中的 Markdown 列表、引用和表格 | XL | P2 | 等待维护者审核 |
| [#228470](https://github.com/openclaw/openclaw/pull/228470) | `fix(sessions)`：使线程目录查询在 SQLite 和 PostgreSQL 间可移植 | M | P1 | — |
| [#228468](https://github.com/openclaw/openclaw/pull/228468) | `fix(sessions)`：避免长转录内容进入存储 worker 堆 | M | P1 | — |
| [#228458](https://github.com/openclaw/openclaw/pull/228458) | `fix(agents)`：当提供商复用 ID 时保持回放工具调用 ID 稳定 | S | P2 | — |
| [#227655](https://github.com/openclaw/openclaw/pull/227655) | `feat`：添加原生 Mistral Vibe 聊天运行时 | XL | P2 | 等待维护者审核 |
| [#228074](https://github.com/openclaw/openclaw/pull/228074) | 对 ACP agent 自有工具触发 `after_tool_call` | XL | P2 | 等待作者 |
| [#228465](https://github.com/openclaw/openclaw/pull/228465) | `fix`：默认对 Gemini 4 Neon 和 Hydrogen 使用高思考模式 | S | P2 | — |

**值得注意：** 两个针对会话状态内存安全的 **P1 修复**正在进行中——一个防止长转录导致 OOM 崩溃（[#228468](https://github.com/openclaw/openclaw/pull/228468)），一个确保线程目录查询的跨数据库可移植性（[#228470](https://github.com/openclaw/openclaw/pull/228470)）。

---

## 4. 社区热点话题

### 评论数最多的 Issue（按评论数排序）

| # | Issue | 评论数 | 优先级 | 主题 |
|---|---|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Bug：大型会话上下文读取在应用模型上下文限制前扫描完整转录 | **34** | P1 | 性能/会话状态 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | Bug：npm update 在激活期间保持 Gateway 停止约 19 分钟 | **26** | P2 | 更新/部署 |
| [#209231](https://github.com/openclaw/openclaw/issues/209231) | Feature：在文档页面显示其适用的 OpenClaw 版本 | **24** | P2 | 文档 UX |
| [#225703](https://github.com/openclaw/openclaw/issues/225703) | 为编译后的 CI worker 恢复源依赖证据 | **24** | P3 | CI/工具链 |
| [#150238](https://github.com/openclaw/openclaw/issues/150238) | Feature：为 Skill Workshop 添加超大会话的支持上下文预算/跳过策略 | **22** | P2 | 上下文管理 |

**潜在需求分析：**

- **#185111（34 条评论）** — 这是流量最高的 issue，揭示了一个系统性性能问题：大型 Telegram 会话（231,865 条事件）导致 19–25 秒的上下文快照读取。多个用户可能在生产环境中遇到此问题。核心需求是**有界上下文访问**——系统不得对无界历史记录进行线性扫描。
- **#181662（26 条评论）** — 跨版本累积的更新耗时回归。每个版本都使 `npm update` 期间的 Gateway 停机时间增加。社区需要一个**可靠、快速的更新路径**，不要让 Gateway 不可访问长达 19 分钟。
- **#209231（24 条评论）** — 运维人员不清楚文档页面适用于哪个 OpenClaw 版本，因为文档是从 `main` 分支构建的。这是一个**信任和 onboarding** 问题：新用户无法确定文档是否与他们的安装版本匹配。
- **#150238（22 条评论）** — Skill Workshop 有意复用前台会话的模型上下文，但当该会话变得"极大"时没有防护栏。需求是**在规模化场景下保持可预测的行为**，确保学习/缓存工作流稳定运行。

---

## 5. Bug 与稳定性

### P0 — 发布阻断/严重级别

| # | Bug | 平台 | 影响 | 有修复 PR 吗？ |
|---|---|---|---|---|
| [#146791](https://github.com/openclaw/openclaw/issues/146791) | iOS 2026.9.2 连接后从不发布 APNs 中继注册 | iOS App Store | 推送通知失效；UX 发布阻断 | 无 |
| [#213783](https://github.com/openclaw/openclaw/issues/213783) | Windows：通过 Sign in with ChatGPT 重新授权失败，报 `invalid_authorize_client` | Windows | ChatGPT profile 认证断开 | 无 |
| [#159660](https://github.com/openclaw/openclaw/issues/159660) | 从已认证的 Control UI 提供自助浏览器引导/配对链接 | 全平台 | 浏览器无 host-CLI 配对；UX 发布阻断 | 无 |
| [#228040](https://github.com/openclaw/openclaw/issues/228040) | macOS 应用 Reload 未在 Gateway 更新后清除过时的 WKWebView 缓存 | macOS | 模板加载失败，报"导入模块脚本失败" | 无 |

### P1 — 高严重性

| # | Bug | 影响 | 有修复 PR 吗？ |
|---|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大型会话上下文读取扫描完整转录（19–25 秒卡顿） | 会话状态、UX 摩擦 | 无 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Agent 运行期间加载插件时重复复制每个包（2.5–11.7 秒卡顿） | 崩溃循环、UX 摩擦 | 无 |
| [#133296](https://github.com/openclaw/openclaw/issues/133296) | Secrets 应用将共享 auth-profile 引用路由到 agent store | 安全、auth-provider | 无 |
| [#214687](https://github.com/openclaw/openclaw/issues/214687) | Codex harness 线程在 `openclaw update` 重启后保持锁定 | 会话状态、崩溃循环 | 无 |
| [#227551](https://github.com/openclaw/openclaw/issues/227551) | 2026.12.15：per-agent `tools.deny` 不再移除 MCP 工具 | 安全 | 无 |
| [#227608](https://github.com/openclaw/openclaw/issues/227608) | `update recover` 拒绝 macOS 用户拥有的符号链接不可变安装 | 崩溃循环 | 无（已关闭，无 PR） |

### P2 — 值得注意的回归/行为 Bug

| # | Bug | 渠道/区域 | 有修复 PR 吗？ |
|---|---|---|---|
| [#228218](https://github.com/openclaw/openclaw/issues/228218) | 更新重启等待 `prepared-models` 导致 325 秒关闭期限耗尽 | 更新/关闭 | 无 |
| [#216984](https://github.com/openclaw/openclaw/issues/216984) | 2026.12.3 → 2026.12.6 版本试用回滚：只读 worker 报 SQLite 错误（退出码 78） | 升级/状态 | 有 — [#216990](https://github.com/openclaw/openclaw/pull/216990) **已合并** |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) | GitHub 发布失败：2026.12.1 升级后缺少 `verified_email_json` 列 | GitHub/模式 | 无 |
| [#177989](https://github.com/openclaw/openclaw/issues/177989) | Kimi Code 频繁重复工具调用并过度轮询后台进程 | 回归 | 无 |
| [#214264](https://github.com/openclaw/openclaw/issues/214264) | 深度梦境整合在 60 秒超时后静默回退到追加模式 | Memory | 无 |

**评估：** P0 列表集中在**平台特定回归**（iOS 推送、Windows 认证、macOS 缓存、浏览器配对）——这一模式表明多平台测试覆盖率可能需要扩展。P1 列表主要由**会话状态和上下文管理**问题主导，与 #185111 的高评论流量一致。今日合并了两个状态相关修复 PR（[#216990](https://github.com/openclaw/openclaw/pull/216990)、[#228439](https://github.com/openclaw/openclaw/pull/228439)），提供了增量改善。

---

## 6. 特性请求与路线图信号

### 高参与度特性请求

| # | 请求 | 评论数 | 优先级 | 近中期合并可能性 |
|---|---|---|---|---|
| [#150238](https://github.com/openclaw/openclaw/issues/150238) | 超大会话的 Skill Workshop 支持上下文预算/跳过策略 | 22 | P2 | 中 — 有关联 PR，需产品决策 |
| [#209231](https://github.com/openclaw/openclaw/issues/209231) | 在文档页面显示其适用的 OpenClaw 版本 | 24 | P2 | 高 — 简单的文档变更，需求明确 |
| [#209246](https://github.com/openclaw/openclaw/issues/209246) | 让支持音频的回复模型听到入站语音消息 | 4（+ 👍1） | P2 | 中 — 重提 #172501，需产品决策 |
| [#91676](https://github.com/openclaw/openclaw/issues/91676) | 可选的 `skills.workshop.allowSandboxedAgents`，向沙箱化 agent 暴露 skill_workshop 工具 | 13（+ 👍2） | P2 | 中 — 需安全评审 |
| [#195187](https://github.com/openclaw/openclaw/issues/195187) | 在模型回退前遍历符合条件的 profile 直到明确耗尽订阅 | 7 | P2 | 中 — 明确的计费/弹性需求 |
| [#164965](https://github.com/openclaw/openclaw/issues/164965) | 语音通话：通话语言设置（经典通话始终使用 en-US） | 11 | P2 | 中 — 国际化需求 |

### 推进中的特性 PR

| PR | 特性 | 规模 | 值得注意 |
|---|---|---|---|
| [#228473](https://github.com/openclaw/openclaw/pull/228473) | 在设置 > 模型拉取卡片中搜索 llmman 模型 | L | 替换 #223393 |
| [#227655](https://github.com/openclaw/openclaw/pull/227655) | 原生 Mistral Vibe 聊天运行时（`@openclaw/vibe`） | XL | 支持中途修正；已标注兼容性风险 |
| [#228350](https://github.com/openclaw/openclaw/pull/228350) | 允许受信任的协调者随你的 profile 发送 worker 修订版本 | M | 安全影响（`--dangerously` 标志） |
| [#197572](https://github.com/openclaw/openclaw/pull/197572) | Rapid-MLX 本地聊天和记忆嵌入支持 | XL | 本地模型生态扩展 |

**路线图信号：** 特性队列显示出对以下方向的强烈需求：**(1) 多语言语音通话**、**(2) 本地/离线模型支持**（Rapid-MLX、Ollama、llmman）、**(3) 大规模场景下的精细化上下文与会话管理**，以及 **(4) 跨渠道国际化**。Mistral Vibe 运行时新增表明正在推进与现有 ACP agent 实现**原生运行时能力对齐**。

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 严重性 |
|---|---|---|
| **更新缓慢** | `npm update` 导致 Gateway 停机 19 分钟（[#181662](https://github.com/openclaw/openclaw/issues/181662)，26 条评论） | 高 |
| **大型会话卡顿** | 231,865 条事件的 Telegram 会话读取耗时 19–25 秒（[#185111](https://github.com/openclaw/openclaw/issues/185111)，34 条评论） | 严重 |
| **Telegram 格式损坏** | 群聊中 Markdown 列表、表格和引用已损坏超过 3 周（[#228453](https://github.com/openclaw/openclaw/pull/228453)） | 高 |
| **升级数据丢失风险** | 升级裁剪期间意外删除 SQLite sidecar 文件和运维方备份（[#216990](https://github.com/openclaw/openclaw/pull/216990) — **已修复**） | 高 |
| **文档版本混淆** | 用户无法判断文档是否适用于其安装版本（[#209231](https://github.com/openclaw/openclaw/issues/209231)，24 条评论） | 中 |
| **Windows 认证断开** | Windows 11 上 Sign in with ChatGPT 重新授权失败（[#213783](https://github.com/openclaw/openclaw/issues/213783)） | 严重 |
| **macOS 缓存过期** | Gateway 更新后未清除 WKWebView 缓存，导致模板加载失败（[#228040](https://github.com/openclaw/openclaw/issues/228040)） | 严重 |

### 正面信号

- **插件生态系统增长** — llmman 集成（[#228473](https://github.com/openclaw/openclaw/pull/228473)）、Rapid-MLX（[#197572](https://github.com/openclaw/openclaw/pull/197572)）和 Mistral Vibe（[#227655](https://github.com/openclaw/openclaw/pull/227655)）显示出强劲的第三方运行时兴趣。
- **CI/测试基础设施** — 多个 PR 改善了沙箱隔离、CI 稳定性和测试可靠性（[#228462](https://github.com/openclaw/openclaw/pull/228462)、[#228456](https://github.com/openclaw/openclaw/pull/228456)、[#228457](https://github.com/openclaw/openclaw/pull/228457)），表明内部工程处于健康状态。
- **安全响应能力** — 多个安全标签 issue 正在被积极追踪（[#133296](https://github.com/openclaw/openclaw/issues/133296)、[#227551](https://github.com/openclaw/openclaw/issues/227551)、[#91676](https://github.com/openclaw/openclaw/issues/91676)）。

---

## 8. 积压事项监控

### 长期未处理的重要 Issue

| # | Issue | 存在时间 | 评论数 | 优先级 | 状态 | 关注点 |
|---|---|---|---|---|---|---|
| [#90299](https://github.com/openclaw/openclaw/issues/90299) | Agent Teams 子 agent 完成报告"交付输出时丢失活动执行上下文" | 约 6 个月 | 5（+ 👍2） | P2 | 陈旧 | 静默失败模式 |
| [#91676](https://github.com/openclaw/openclaw/issues/91676) | 可选的 `skills.workshop.allowSandboxedAgents` | 约 6 个月 | 13（+ 👍2） | P2 | 陈旧，需安全评审 | 安全面扩展 |
| [#159660](https://github.com/openclaw/openclaw/issues/159660) | 从 Control UI 提供自助浏览器配对链接 | 约 3 个月 | 4 | **P0** | — | 无 workaround；UX 发布阻断 |
| [#164241](https://github.com/openclaw/openclaw/issues/164241) | 让渡的子 agent 完成交接在请求方宣布中止后仍处于待处理状态 | 约 2.5 个月 | 6 | P2 | 陈旧 | 静默挂起 |
| [#167341](https://github.com/openclaw/openclaw/issues/167341) | 让运维方覆盖分类模型请求失败的用户可见文案 | 约 2.5 个月 | 12 | P2 | 陈旧，需产品决策 | 运维方定制化 |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) | Gateway 启动的运行无法声明 reply 为可选；NO_REPLY 被替换为回退文本 | 约 1.5 个月 | 14 | P2 | 陈旧 | 行为回归 |
| [#196105](https://github.com/openclaw/openclaw/issues/196105) | 后轮次内存维护继承已完成前台工作范围 | 约 1.5 个月 | 5 | P2 | 陈旧 | 内存损坏风险 |
| [#198514](https://github.com/openclaw/openclaw/issues/198514) | `update cleanup` 从不回收通过 `openclaw update` 以外方式升级的安装中的启动前迁移备份 | 约 1 个月 | 6 | P2 | 陈旧 | 磁盘空间泄漏 |

### 需要维护者关注的 PR

| PR | 变更 | 规模 | 优先级 | 状态 | 存在时间 |
|---|---|---|---|---|---|
| [#228350](https://github.com/openclaw/openclaw/pull/228350) | 允许受信任的协调者随你的 profile 发送 worker 修订版本 | M | P2 | 👀 等待维护者查看 | 1 天 |
| [#228453](https://github.com/openclaw/openclaw/pull/228453) | 不要破坏 Telegram 中的 Markdown 列表、引用和表格 | XL | P2 | ⏳ 等待维护者 | 1 天 |
| [#228074](https://github.com/openclaw/openclaw/pull/228074) | 对 ACP agent 自有工具触发 `after_tool_call` | XL | P2 | ⏳ 等待作者 | 1 天 |
| [#227655](https://github.com/openclaw/openclaw/pull/227655) | 添加原生 Mistral Vibe 聊天运行时 | XL | P2 | ⏳ 等待维护者 | 1 天 |

**积压风险：** 多个 P2 issue 已陈旧 1–6 个月且**无关联修复 PR**。最值得关注的是 [#90299](https://github.com/openclaw/openclaw/issues/90299)（Agent Teams 静默失败，6 个月）和 [#91676](https://github.com/openclaw/openclaw/issues/91676)（沙箱化 agent 技能访问，6 个月，安全敏感）。这些可能已被降低优先级，或需要维护者做出明确的关闭决定。

---

*日报基于 2026-12-20 的 OpenClaw GitHub 数据生成。所有 issue 和 PR 链接指向 `https://github.com/openclaw/openclaw`.*

---

## 横向生态对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese, maintaining all the Markdown structure, tables, formatting, etc. Let me translate it carefully, keeping technical terms in their English form where appropriate, using natural Chinese technical register.

Let me go through section by section.
</think>


# 跨项目对比报告——个人 AI 助手生态

## 2026-12-20

---

## 1. 生态全景

个人 AI 助手与 Agent 开源生态正处于**高速扩张阶段**，四个活跃项目在单个 24 小时内合计处理了超过 500 条 issue 和 600 条 pull request。整个领域正沿着两条轴线分化：**运行时架构**（OpenClaw 和 ZeroClaw 追求多运行时兼容，而 QwenPaw 和 Hermes Agent 更倾向于专用 harness 设计）和**部署拓扑**（ZeroClaw 明确面向无第三方依赖的自托管私有部署，OpenClaw 则在自托管与托管云通道之间取得平衡）。所有项目的共同技术主题是**规模化下的稳定性**——随着这些工具从实验性走向生产环境，会话持久性、上下文计量精确度和通道可靠性成为主要摩擦点。

---

## 2. 活动量对比

| 指标 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Issue 更新量（24h）** | 390 | 50 | 11 | 50 |
| **Issue 关闭量（24h）** | 135 | 1 | 3 | 30 |
| **PR 更新量（24h）** | 500 | 50 | 16 | 50 |
| **PR 合并/关闭量（24h）** | 257 | 29 | 7 | 14 |
| **新版本发布（24h）** | **2** | **1** | 0 | 0 |
| **版本发布节奏** | 快速 — stable + beta 双轨 | Canary 滚动发布 | 缓慢 | 缓慢 |
| **最活跃 issue** | #185111（34 条评论） | #163051（22 条评论） | #9295（4 条评论） | #12422（27 条评论） |
| **核心痛点** | 平台级回归（P0/P1） | 桌面端重构引发的 18+ 项回归 | CJK 上下文膨胀问题 | 凭证作用域问题 |
| **安全类 issue** | 3+ 条（活跃中） | 1 条（mTLS 请求） | 暂无明显发现 | 3+ 条（RFC + bug 报告） |
| **健康度评分** | 🟢 高 — 关闭率高 | 🟡 中 — 关闭 1 条 vs 开放 49 条 | 🟡 中 — 体量小，关闭快 | 🟡 中 — 关闭率良好，长尾 bug |

---

## 3. OpenClaw 的定位

### 相比同行的优势

OpenClaw 是**活动体量上的绝对领导者**，每日处理的 issue 和 PR 数量接近任何同类项目的 4–5 倍。这并非噪音——包含 239 个 PR 和 66 位贡献者的 288-commit 稳定版发布，证明其拥有**成熟的分布式贡献模式**，目前没有任何同类项目能与之匹敌。关键差异化点如下：

| 优势 | 佐证 |
|---|---|
| **多通道覆盖广度** | Telegram、WhatsApp、Matrix、iOS、macOS、Windows、Linux、浏览器——均有平台级回归跟踪 |
| **多运行时支持** | ACP、Codex、Claude Code、Mistral Vibe——并行运行，非互斥选择 |
| **发布工程规范** | Stable + beta 双轨，48 小时内 2 个版本，changelog 驱动 |
| **社区参与深度** | 单个会话性能 issue 获得 34 条评论——信号密度高于任何同类项目 |

### 技术路径差异

OpenClaw 在 **Gateway（后台守护进程）与 Control UI（前台客户端）分离架构**上与同类项目走出了不同路线。这一设计使 Agent 可以在无 GUI 的情况下无人值守运行、接收推送更新，并在无需浏览器标签的情况下管理长时间会话——ZeroClaw 正在将其作为功能目标来追赶（私有 webapp 通道 PR）。Hermes Agent 和 QwenPaw 均将 Agent 运行时嵌入 Desktop/WebUI shell，虽然简化了初始配置，但带来了升级摩擦，并迫使配置变更需要重启 GUI。

### 社区规模对比

| 项目 | 活跃 PR | 近期合并 | 贡献者（最新版本） | 分级 |
|---|---|---|---|---|
| **OpenClaw** | ~243 | 257（24h） | **66**（v2026.12.16） | 🟢 一级 — 生产级规模 |
| **Hermes Agent** | 21 | 29（24h） | ~12（估算） | 🟡 二级 — 活跃开发中 |
| **ZeroClaw** | 36 | 14（24h） | ~8（估算） | 🟡 二级 — 活跃开发中 |
| **QwenPaw** | ~16 | 7（24h） | ~5（估算） | 🟡 二级 — 聚焦功能迭代 |

OpenClaw 的贡献者规模（66 人）约为同期同类项目的 **5–10 倍**，表明该项目历史更长、治理模式更开放，或功能集对外部贡献者更具吸引力。

---

## 4. 共性技术关注点

多个需求正在不同项目中独立出现，标志着**生态级技术需求的真实存在**：

### A. 上下文预算管理与 Token 计量

| 项目 | 佐证 | 具体需求 |
|---|---|---|
| **OpenClaw** | #185111（34 条评论）：231,865 条事件的 Telegram 会话因全量历史扫描导致 19–25 秒读取 | 有界上下文访问；停止对无界历史的线性扫描 |
| **QwenPaw** | #9295（4 条评论）：CJK token 低估 → 3.49 M token 会话 → 连续 68 次请求失败 | 可靠的多语言 token 估算；自动压缩触发机制 |
| **ZeroClaw** | 已关闭 #11420：SQLite 后端在每条消息时重写 `created_at` | 压缩/重写场景下的会话状态完整性 |

**跨项目信号：** 三个项目都遇到了会话持久性上限问题。随着用户以数天/数周、数千条消息的规模运行 Agent，上下文管理已成为本生态**排名第一的可靠性瓶颈**。目前尚无项目具备经过生产验证的解决方案。

### B. 通道可靠性与多平台一致性

| 项目 | 佐证 | 具体需求 |
|---|---|---|
| **OpenClaw** | 4 个 P0 级别平台通道 bug（iOS APNs、Windows 认证、macOS 缓存、浏览器配对） | 平台级集成测试；升级安全的缓存失效机制 |
| **Hermes Agent** | 桌面端重构 → 18 项回归；移动端语音在 Android 和 iOS 上均损坏 | UI 回归测试套件；移动端平台一致性 |
| **ZeroClaw** | #11608：Telegram 监听器在网络故障时卡死；#9940：cron 投递通道无法解析 | 通道韧性（重连、退避、断路器） |

**跨项目信号：** 多通道部署暴露了单元测试无法覆盖的平台级边缘场景。所有项目都在 Telegram 可靠性上遇到困难，表明 Telegram Bot API 的轮询/webhook 模型存在需要专项加固的特定故障模式。

### C. 流式输出 UX 打磨

| 项目 | 佐证 | 具体需求 |
|---|---|---|
| **OpenClaw** | PR #228468：将长会话记录排除在 storage worker 堆外；流式 UI 一致性 | 内存高效流式处理；流畅文本渲染 |
| **QwenPaw** | #9375：平滑底部跟随滚动；#9374：节奏化文本渐现 | 流式 UX 精调——感知质量 |
| **ZeroClaw** | PR #12992：规范化工具调用流接缝处的空白符；PR #13247：多消息投递逻辑 | 流式拼接正确性 |

**跨项目信号：** 流式输出正从一项新特性演变为用户的基本预期。用户会将这些工具与 ChatGPT 的流畅 token 渲染进行对比，差距现已可察觉。三个活跃项目正在同步投入流式 UX 改进。

### D. Agent 凭证安全架构

| 项目 | 佐证 | 具体需求 |
|---|---|---|
| **OpenClaw** | #133296：Secrets apply routes 在 agent store 中共享 auth-profile 引用；#227551：每个 agent 的 `tools.deny` 可被绕过 | 凭证与模型上下文的隔离；工具 deny-list 执行 |
| **ZeroClaw** | #12422（27 条评论 RFC）：操作员管理的出站凭证作用域化；#12373：WebUI 只写凭证管理 | 操作员控制的凭证作用域化；凭证永不进入模型上下文 |
| **Hermes Agent** | #171307（4 👍）：mTLS 客户端证书 + 用户安装的 CA 信任链 | 企业级自托管部署的 TLS/证书支持 |

**跨项目信号：** 这是跨项目成熟度最高的共性收敛。所有三个活跃项目都已识别出现行凭证模型的**结构性安全风险**——即 API 密钥与 Agent 模型上下文运行在同一运行时中。ZeroClaw RFC 的深度（#12422，27 条评论）表明这已是一个待实现的架构解法，OpenClaw 的对应 bug（#133296）则说明同类担忧在整个生态中普遍存在。

### E. 私有/离线部署能力

| 项目 | 佐证 |
|---|---|
| **OpenClaw** | ACP（Agent Communication Protocol）、自托管 Gateway、核心运行时零第三方依赖 |
| **Hermes Agent** | #171307：mTLS + 用户安装 CA 实现自托管 HTTPS；插件目录支持自托管选项 |
| **ZeroClaw** | **信号最强**：4 个 PR（#13313–#13316）实现自托管私有 webapp 聊天通道，含 PWA 支持、有界历史保留、零外部依赖 |

**跨项目信号：** 企业和隐私敏感型部署细分市场正在增长。ZeroClaw"零第三方依赖"的立场是最明确的表达，但所有项目实际上都在向这一方向构建。这很可能同样由凭证作用域 RFC 所代表的那类尾部风险驱动：组织无法将专有数据放入由外部服务控制的模型上下文窗口中。

---

## 5. 差异化分析

### 功能侧重点对比

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **核心范式** | Agent + 多通道 Hub | Agent + 插件市场 | Agent + 记忆优先检索 | Agent + 自托管安全 |
| **UI 策略** | Gateway/Control UI 分离；通道无关 | 桌面端优先 + 插件可扩展性 | 控制台/webapp 为主 | 私有 webapp（开发中） |
| **运行时多样性** | 最高——ACP、Codex、Claude Code、Mistral Vibe、Gemini Helium | 以 Codex 为核心 + 插件运行时 | Codex/Claude Code harness 切换（开发中） | Agent 运行时无关（聚焦通道/路由） |
| **通道覆盖** | 最广（8+ 通道） | 桌面端 + 移动端 + Telegram | 控制台 + webapp + 微信 | Telegram + Matrix + Forgejo（Git 通道） |
| **记忆后端** | 多后端并行；主动整合中 | 插件化（MemPalace 等） | ReMe（检索 + 记忆）系统 | Lucid 退役 → SQLite 稳定化 |
| **差异化能力** | 多 harness 并行执行 | 插件目录 + Initial D 主题 | Reranker 模型中心（#8472） | 凭证作用域 RFC + 私有 webapp 通道 |
| **目标用户** | 高级用户、自托管者、多账号运营者 | 期望在 Agent 框架之上构建插件生态的开发者 | 需要记忆优先 Agent 工作流的团队 | 注重安全合规的企业、自托管者 |

### 目标用户分叉

四个项目在**品类**上趋同（个人 AI Agent），但在**用户画像**上存在显著差异：

- **OpenClaw** 最具通用性：服务于单用户高级用户（Control UI）、团队运营者（ACP 多 Agent）和企业用户（PostgreSQL 后端）。其广度即是护城河。
- **Hermes Agent** 面向**开发者可扩展性用户群**——他们希望在 Agent 框架之上构建而非配置一个预置 Agent。
- **QwenPaw** 面向**记忆密集型工作流**——其 Reranker 模型中心、ReMe 系统和上下文计量关注点表明，目标用户是希望 Agent 从长期交互历史中学习和引用的用户。
- **ZeroClaw** 面向**企业自托管用户群**——无法使用云服务、需要凭证隔离以满足合规要求、期望完全可审计且无第三方数据流的部署的组织。

---

## 6. 社区活力与技术成熟度

### 活跃度分级

| 分级 | 项目 | 特征 |
|---|---|---|
| **🟢 一级：规模化** | OpenClaw | 日均约 500 条 PR/issue，版本贡献者 66 人，stable + beta 双轨，18 个月以上的 issue 积压持续维护中 |
| **🟡 二级：活跃中** | Hermes Agent、ZeroClaw | 日均约 50 条 PR/issue，5–12 位贡献者，canary 或无发布节奏，大功能正在推进（Rust 重写、私有 webapp） |
| **🟡 二级：聚焦型** | QwenPaw | 日均约 27 条更新，5 位贡献者，专注高影响力 bug 修复，体量小但意图清晰 | 
| **⚪ 三级：休眠** | IronClaw | 观察期内无任何活动 |

### 增长势能评估

| 项目 | 速度 | 趋势 | 风险 |
|---|---|---|---|
| **OpenClaw** | 高 + 稳定 | 🟢 加速中——功能迭代提速，beta 计划为风险容忍型发布提供空间 | 范围过大带来的回归风险 |
| **Hermes Agent** | 中等 | 🟡 平台期——桌面端重构引入回归；Rust 重写（#172721）中积蓄势能 | 桌面端回归债务 |
| **QwenPaw** | 中等 + 关闭快 | 🟢 加速中——小团队高关闭率，聚焦高影响力 bug | 贡献者集中度风险 |
| **ZeroClaw** | 中等 | 🟡 稳健——安全 RFC 体现架构成熟度；webapp 通道 PR 体现功能聚焦 | 长尾 bug 积压（Telegram 卡死、cron 投递） |

---

## 7. 趋势信号

### 信号一：从聊天机器人到生产级 Agent
**来源：** OpenClaw（#185111、#181662）、ZeroClaw（#9940、#5607）、QwenPaw（#9295）

用户正在以无人值守、长时间运行的场景运行这些 Agent——cron 作业、自主任务、多日会话。这催生了**会话持久性需求**（有界上下文、高效压缩、崩溃恢复），这些在 chatbot 时代并非设计约束。生态正在共同发现：**生产级 Agent 的可靠性需要解决 chatbot UX 设计中所忽视的问题**。

### 信号二：凭证安全是一等需求
**来源：** OpenClaw（#133296、#227551）、ZeroClaw（#12422、#12373）、Hermes Agent（#171307）

ZeroClaw 的凭证作用域 RFC（27 条评论）是整个生态共同需求的最成熟表述。随着 Agent 获得对用户账户（邮箱、日历、GitHub、支付系统）的工具访问权限，当前"API 密钥与模型上下文运行在同一运行时"的模式是一种**结构性风险**。预计这将在 12 个月内成为企业采用的**基本门槛要求**。

### 信号三：多平台测试债是全生态的共同瓶颈
**来源：** OpenClaw（4 个 P0 平台 bug）、Hermes Agent（18 项桌面端回归，移动端语音损坏）、ZeroClaw（Telegram 卡死、Windows 特异性问题）

每个向主平台（通常是 macOS/Linux 桌面端）以外扩展的项目都会遭遇**平台特异性回归激增**。这表明生态需要共享的测试基础设施——自动化的平台一致性检查、通道特异性回归套件——目前尚无单一项目在内部构建。

### 信号四：私有/离线部署细分市场正在崛起
**来源：** ZeroClaw（私有 webapp、零第三方）、Hermes Agent（mTLS/证书支持）、OpenClaw（Gateway-first 架构）

一个独特的用户群体希望**零第三方数据流**——无遥测、无云依赖、无外部服务。这既是隐私偏好，也是合规要求（GDPR、SOC 2、空气隔离环境）。ZeroClaw 的明确定位是最清晰的市场信号；Hermes Agent 的 mTLS 请求表明即使对未明确面向空气隔离使用的项目也有企业级需求。

### 信号五：流式输出 UX 从新特性走向基本预期
**来源：** QwenPaw（#9375、#9374）、OpenClaw（#228468）、ZeroClaw（#12992、#13247）

用户现在将 Agent 流式输出与 ChatGPT 的流畅渲染进行对比。早期实现中可以接受的分段行输出行为现已变成**UX 退化**。三个活跃项目正在同步投入流式打磨，预计在未来 2–3 个发布周期内将围绕共享最佳实践形成收敛。

### 信号六：Rust 重写是技术可信度的信号
**来源：** Hermes Agent（#172721——17 个 crate 的纯 Rust 重写）、OpenClaw（Rust 工具链、SQLite/Cargo 生态）

Hermes Agent 决定用 Rust 重写，传递了**长期技术野心**——Rust 提供的内存安全、性能和跨编译支持是 Python/TypeScript 栈在守护进程类工作负载中难以匹配的。OpenClaw 基于 Rust 的 Gateway（贯穿其代码库）表明这已在生产环境中得到验证。预计随着更多项目触及 Python/Node 的扩展天花板，将有更多项目宣布 Rust 迁移计划。

---

*本跨项目对比报告基于 2026-12-20 各项目摘要合成。数据来源：OpenClaw（openclaw/openclaw）、Hermes Agent（NousResearch/hermes-agent）、QwenPaw（agentscope-ai/QwenPaw）、ZeroClaw（zeroclaw-labs/zeroclaw）。IronClaw 在观察期内无活动。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to:
1. Translate all the text content
2. Keep all Markdown structure (headings, tables, lists, blockquotes, etc.)
3. Keep URLs, usernames, issue numbers, version tags, etc. in their original form
4. Use natural technical Chinese register
5. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me go through and translate section by section, maintaining the exact structure.
</think>


# Hermes Agent 项目摘要 — 2026-12-20

---

## 1. 今日概览

Hermes Agent 今日保持高度活跃，过去 24 小时内共有 50 个 Issue 和 50 个 PR 产生更新，社区参与度持续强劲。项目于 12 月 19 日发布了 **canary build v1.0.7**，而 Issue 看板仍以未关闭项为主（50 个中有 49 个处于开启状态）。当前最紧迫的问题是 **Desktop 重构引发的回归缺陷**集中爆发，涉及多个相关 Issue 进行追踪，同时移动端平台问题持续影响 Android 和 iOS 的语音消息功能。社区 PR 活跃度良好，今日共有 29 个 PR 被合并/关闭，涵盖性能优化、Bug 修复及新功能开发，包括纯 Rust 重写计划。

---

## 2. 版本发布

### 最新版本：`canary.20261219T064340Z-v1.0.7`

| 字段 | 值 |
|-------|-------|
| **版本号** | v1.0.7+canary.20261219T064340Z |
| **发布日期** | 2026 年 12 月 19 日 |
| **类型** | Canary（预发布版） |
| **平台** | macOS Apple Silicon（DMG），其他构建版本可用 |

> ⚠️ **注意：** 此为 Canary 版本，未提供变更日志详情。使用稳定版发布渠道的用户无需迁移。

📎 [Release #173xxx](https://github.com/NousResearch/hermes-agent/releases) · [下载资源](https://hermes-assets.nousresearch.com)

---

## 3. 项目进展

### 今日合并/关闭的 PR（共 29 个）

| PR | 作者 | 类别 | 摘要 |
|----|--------|----------|---------|
| #172146 | davidpgil | chore(catalog) | 将 hermes-stage 升级至 1.3.4（睡眠状态个人资料标签指示器、唤醒后个人资料修复） |
| — | — | various | 多项内部重构和依赖更新 |

### 今日推进中的活跃 PR（21 个开启）

| PR | 作者 | 优先级 | 摘要 |
|----|--------|----------|---------|
| #165628 | boeingchoco | P2 | **perf(tools):** `search_files` 优化 — 列表耗时从 5.1s 降至 0.7s |
| #168675 | boeingchoco | P2 | **perf(dashboard):** 按请求跨频道卡片共享网关状态 |
| #166700 | boeingchoco | P2 | **fix(cli):** 在横幅中显示网关会话的 MCP 服务器 |
| #166701 | boeingchoco | P2 | **fix(agent):** OpenRouter 目录获取失败后执行退避 |
| #166699 | boeingchoco | P2 | **perf(terminal):** 命令退出时唤醒等待循环而非下次轮询 |
| #173416 | pswong661-eng | P3 | chore(plugin-catalog): 将 global-business-culture 升级至 1.1.0 |
| #170773 | duongnguyentungg55-lang | P3 | 新增自定义 Agent 配置模板 |
| #171008 | freedom-kode | P3 | plugin-catalog: 新增 hermes-mempalace（通过 MCP 的 MemPalace 记忆提供者） |
| #172239 | pswong661-eng | P3 | Initial D 粉丝团 — 7 款可选 Desktop 主题 |
| #173414 | davidpgil | P3 | chore(catalog): 将 hermes-stage 升级至 1.6.4 |
| #168134 | dr3007 | P3 | feat(bots): 为 Bot 界面提供插件屏幕提供者 |
| **#172721** | awops | P3 | **feat(rust):** Hermes Agent 纯 Rust 重写（17 个 crate 重构） |
| #173401 | teknium1 | P3 | docs(skills): 使用活跃个人资料进行 Actual 和 Reddit 配置 |
| #170564 | medking82 | P3 | chore(catalog): 将 Hermes Toolbox 更新至 5.6.0 |
| #173264 | BearHuddleston | P2 | fix(desktop): 去重未绑定的乐观提示 |
| #171235 | PatrickJDoyle | P3 | Hermes 实时卡片 — 跨 App、Desktop、Telegram 的可交互实时卡片 |
| #173412 | BearHuddleston | P3 | feat(update): 只读存储状态兼容性预检 |
| #173411 | medking82 | P3 | feat(plugins): 新增 `summary_route` 钩子用于压缩摘要模型 |
| #173075 | ZYZ666-RGB | P3 | fix(codex): 保留流式 function_call 参数 |

### 值得关注的进展

- **性能改进：** @boeingchoco 的多个 PR 聚焦高影响慢路径 — 文件搜索、仪表盘状态加载、终端响应速度。
- **Rust 重写里程碑：** PR #172721 代表一项重大架构工作，在 17 个 crate 中全面重写 Hermes。
- **Desktop 去重修复：** PR #173264 解决了影响刷新、平铺和工具视图的乐观提示重复问题。

📎 [所有开启中的 PR](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+is%3Aopen+updated%3A%3E%3D2026-12-19) · [今日合并的 PR](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+is%3Amerged+updated%3A%3E%3D2026-12-19)

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 作者 | 评论数 | 👍 | 优先级 | 主题 |
|-------|--------|----------|----|----------|-------|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | teknium1 | **22** | 4 | P2 | **Desktop 重构 Bug/UX 追踪** — 自 #152168 合并（2026-12-02）以来的 18 个回归缺陷追踪 |
| [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) | OliverBokan | **11** | 3 | P2 | Android 语音消息作为普通文件附件发送，从未经过 STT 处理 |
| [#145705](https://github.com/NousResearch/hermes-agent/issues/145705) | elimadent | **9** | 1 | P2 | 侧边栏缓存被每次 WAL 写入失效（0.6s → 60s 重建） |
| [#89662](https://github.com/NousResearch/hermes-agent/issues/89662) | dklangst-sys | **8** | 2 | P3 | 在 Desktop 侧边栏 UI 中暴露项目归档/恢复功能 |
| [#154823](https://github.com/NousResearch/hermes-agent/issues/154823) | ElGordito | **8** | 0 | P2 | 浏览器预览在平铺布局中使用本地个人资料时失败 |

### 评论参与度最高的 PR

| PR | 作者 | 摘要 |
|----|--------|---------|
| #172721 | awops | 纯 Rust 重写 — 社区对 Rust 迁移高度关注 |
| #171235 | PatrickJDoyle | Hermes 实时卡片功能 |
| #165628 | boeingchoco | search_files 性能修复 |

### 深层需求分析

1. **Desktop 重构后的稳定性：** #163051 追踪器汇集了 18+ 个回归缺陷，表明近期 UI 改造（#152168）引入了显著的用户痛点。社区需要更快的回归缺陷修复或回滚方案。

2. **移动端平台对等性：** Android（#171166）和 iOS（#171326）两端的语音消息缺陷并存，暗示移动端语音功能需要专门的平台测试。用户期望原生应用级别的语音交互体验。

3. **活跃安装实例的性能：** #145705 的 WAL/缓存失效问题影响使用多会话高强度工作流的核心用户群体。

4. **CLI 功能向 GUI 的对齐：** 归档/恢复（#89662）是用户请求的 UI 入口功能，对应的 CLI 功能已存在但 Desktop 端无法访问 — 这突显了 Desktop 应用与 CLI 之间持续存在的功能差距。

---

## 5. Bug 与稳定性

### 今日报告的新增/关键 Bug

| Issue | 严重级别 | 组件 | 描述 | 是否有修复 PR |
|-------|----------|-----------|-------------|---------|
| [#172606](https://github.com/NousResearch/hermes-agent/issues/172606) | **P2** | Desktop, Webapp | 移动端 Webapp 每条消息重复发送两次（延迟的第二次发送） | — |
| [#170860](https://github.com/NousResearch/hermes-agent/issues/170860) | **P2** | Desktop, Chat | 后台审查中断或 WebSocket 重连后，渲染的消息在会话中途消失 | — |
| [#172230](https://github.com/NousResearch/hermes-agent/issues/172230) | **P2** | Desktop, Chat | 较长用户消息首次 token 输出前挂起约 3 分钟，随后被静默丢弃 | — |
| [#172074](https://github.com/NousResearch/hermes-agent/issues/172074) | **P2** | Desktop, TUI-Gateway | 后台进程心跳通知无法唤醒空闲的桌面端 Agent（Windows） | — |
| [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) | **P2** | Gateway, TTS | Android 语音消息以文件附件形式到达，从未经过 STT 处理 | — |
| [#157091](https://github.com/NousResearch/hermes-agent/issues/157091) | **P2** | Agent | 加密推理回放导致自定义聊天补全路由返回 HTTP 400 | — |
| [#173342](https://github.com/NousResearch/hermes-agent/issues/173342) | **P2** | Gateway, Webapp | Webapp 无分页 — 仅加载最新的 500 条消息 | — |
| [#173356](https://github.com/NousResearch/hermes-agent/issues/173356) | **P2** | CLI, TUI-Gateway | `gateway attach --start --json` 在负载下阻塞且无输出 | — |

### Desktop 重构回归追踪

**Issue [#163051](https://github.com/NousResearch/hermes-agent/issues/163051)** — 共追踪 18 个回归缺陷，包括：
- 会话持久化问题
- Shell 集成问题
- 设置传递 Bug
- 相比经典 Desktop 的 UX 回归

### 稳定性风险

- **回归缺陷增速过快：** 24 小时内新增 50 个开启 Issue 仅关闭 1 个，Issue 解决速度明显滞后于新报告的产生速度。
- **Windows 专属 Bug：** 多个 P2 级问题仅在 Windows 平台出现（#172074、#172230、#173005），表明 Windows 测试覆盖存在缺口。
- **移动端语音技术栈：** 两大平台持续出现 TTS/STT 流水线问题，暗示存在架构复杂性或平台特有边界情况。

---

## 6. 功能请求与路线图信号

### 高参与度功能请求

| Issue | 作者 | 👍 | 优先级 | 请求 |
|-------|--------|----|----------|-------|
| [#171307](https://github.com/NousResearch/hermes-agent/issues/171307) | Axilee | **4** | P2 | **[移动端 Android] mTLS 客户端证书 + 用户安装 CA 信任** — 用于自托管 HTTPS |
| [#89662](https://github.com/NousResearch/hermes-agent/issues/89662) | dklangst-sys | **2** | P3 | Desktop 侧边栏 UI 提供项目归档/恢复功能（CLI 端已实现） |
| [#151893](https://github.com/NousResearch/hermes-agent/issues/151893) | bs111 | **0** | P3 | 原生 mTLS/客户端证书支持（自定义提供者） |
| [#171349](https://github.com/NousResearch/hermes-agent/issues/171349) | nuonrg | **0** | P3 | 将 `::followups` 指令渲染为移动端原生快捷按钮 |
| [#173357](https://github.com/NousResearch/hermes-agent/issues/173357) | abduljawada | **0** | P3 | 使 `ty` 子进程超时时间可配置 |
| [#173387](https://github.com/NousResearch/hermes-agent/issues/173387) | thibvw | **0** | P2 | Google Workspace 日历工具 — 支持次级日历目标 |

### 安全功能请求

**Issue [#173053](https://github.com/NousResearch/hermes-agent/issues/173053)** — 审批系统增强：
- 一次性、参数绑定的确认机制
- 敏感工具调用的完整操作预览
- 解决 Google Workspace 插件审批缺口

### 预测的下一版本候选功能

基于 PR 活跃度和 Issue 参与度，近期可能纳入的内容：

1. **Desktop 去重修复**（#173264）— PR 已就绪，目标 HADESK-540
2. **状态兼容性预检**（#173412）— HACORE-893 第一阶段，安全升级特性
3. **活跃个人资料修复**（#173401）— 文档修正，风险低
4. **Hermes 实时卡片**（#171235）— 跨平台可交互卡片
5. **mTLS 支持**（#171307、#151893）— 不断增长的自我托管部署社区有此需求

📎 [所有功能请求](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+is%3Aopen+label%3Atype%2Ffeature)

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 情绪 |
|-------|----------|-----------|
| **Desktop 稳定性** | #163051（22 条评论，18 个回归缺陷） | ⚠️ 用户强烈不满；自 12 月 2 日重构以来持续报告 UX 回归 |
| **移动端语音功能损坏** | #171166、#171326 | ⚠️ 用户无法在移动端使用语音 — 核心功能故障 |
| **Windows 会话可靠性** | #172074、#172230、#172606 | ⚠️ 后台进程和长消息在 Windows 上静默失败 |
| **Webapp 缺少分页** | #173342 | ⚠️ 用户无法访问超过 500 条的聊天历史 |
| **活跃安装的性能** | #145705 | ⚠️ 侧边栏持续重建，在高强度使用中降低体验 |

### 正面信号

| 主题 | 证据 | 情绪 |
|-------|----------|-----------|
| **CLI 功能强大** | 归档/恢复功能存在，插件生态蓬勃发展 | ✅ 核心 CLI 功能丰富 |
| **Rust 重写引发关注** | #172721 吸引大量关注 | ✅ 社区对性能/能力演进感兴趣 |
| **插件生态增长** | 新增插件：MemPalace、Initial D 主题、Hermes Toolbox 5.6.0 | ✅ 活跃的第三方贡献 |
| **性能 PR 响应积极** | #165628（5.1s→0.7s）、#168675、#166699 | ✅ 开发者对性能报告响应迅速 |

### 浮现出的使用场景

- **自托管企业部署** — mTLS/证书支持请求表明企业级采用正在增长
- **多个人资料 Matrix 用户** — macOS matrix extra 问题（#131425）影响拥有 4 个以上个人资料的用户
- **自治 Agent 任务** — 无人值守操作可靠性（#82304）是真实的生产使用场景
- **跨平台一致性** — 用户期望 Desktop、Mobile 和 Webapp 之间的功能对等

---

## 8. 积压关注区

### 长期未响应的重要 Issue

| Issue | 存在时长 | 作者 | 优先级 | 描述 | 状态 |
|-------|-----|--------|----------|-------------|--------|
| [#82304](https://github.com/NousResearch/hermes-agent/issues/82304) | 约 4 个月 | tilllt | P2 | 无人值守自治任务缺乏资源生命周期管理 — 静默故障链导致 GPU 和工作丢失 | 开启中，4 条评论 |
| [#131425](https://github.com/NousResearch/hermes-agent/issues/131425) | 约 2.5 个月 | didiermortier | P2 | macOS matrix extra 仅限 Linux — Matrix 每次更新后停止运行 | 开启中，6 条评论 |
| [#145705](https://github.com/NousResearch/hermes-agent/issues/145705) | 约 2 个月 | elimadent | P2 | 侧边栏缓存被 WAL 写入失效（性能回归） | 开启中，9 条评论 |
| [#148425](https://github.com/NousResearch/hermes-agent/issues/148425) | 约 7 周 | TheFakeAccaunt | P2 | Desktop 浏览器面板无法读取 iframe/frame 内容 | 开启中，2 条评论 |

### 需要维护者关注的 Issue

| Issue | 存在时长 | 优先级 | 描述 |
|-------|-----|----------|-------------|
| [#161347](https://github.com/NousResearch/hermes-agent/issues/161347) | 3 周 | P2 | Bot 委托期间的上下文压缩重新激活了过期的任务 |
| [#142223](https://github.com/NousResearch/hermes-agent/issues/142223) | 2 个月 | P2 | 视频 schema 目录强制完整插件重新发现 |
| [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) | 4 天 | P2 | Android 语音消息绕过 STT — 影响移动端核心功能 |
| [#172212](https://github.com/NousResearch/hermes-agent/issues/172212) | 2 天 | P2 | 移动端会话列表显示 97% 的定时任务行，淹没真实聊天 |

### 需要 Review 的陈旧 PR

| PR | 存在时长 | 优先级 | 描述 |
|----|-----|----------|-------------|
| #165628 | 13 天 | P2 | search_files 性能修复（可审查） |
| #166699 | 11 天 | P2 | 终端等待循环优化（可审查） |
| #172721 | 2 天 | P3 | Rust 重写（需要架构 review） |

---

## 汇总指标

| 指标 | 数值 |
|--------|-------|
| **Issue 更新（24h）** | 50 |
| **开启中的 Issue** | 49 |
| **PR 更新（24h）** | 50 |
| **开启中的 PR** | 21 |
| **合并/关闭的 PR** | 29 |
| **新版本发布** | 1（canary v1.0.7） |
| **评论最多的 Issue** | #163051（22 条评论）— Desktop 重构追踪 |
| **最活跃的 PR 主题** | 性能优化（boeingchoco 的系列 PR） |
| **用户最高需求** | Desktop 稳定性 + 移动端语音可靠性 |
| **安全重点方向** | mTLS/客户端证书支持 |

---

*摘要生成时间：2026-12-20 · 数据来源：NousResearch/hermes-agent GitHub*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the entire content while preserving the markdown structure, tables, formatting, and keeping technical terms like project names, URLs, code references, etc. in their original form.

Let me translate this carefully:

Title: QwenPaw Project Digest — 2026-12-20

Let me go through section by section and translate to natural technical Chinese.
</think>


# QwenPaw 项目日报 — 2026-12-20

## 1. 今日概览

QwenPaw 今日保持**高开发活跃度**，过去 24 小时内共 27 项更新（11 条 issues + 16 个 PRs）。项目正积极修复稳定性问题——多个与 ReMe（记忆与检索）系统相关的 bug 已浮出水面，其中部分已合入或处于 review 中。功能开发方面持续推进，包括会话内切换执行 Harness、完善的背景任务生命周期以及 reranker 模型中心等重要特性。社区也在推动 Console 流式输出体验和 Web 界面布局的体验优化。今日未发布新版本，但多个 PR 已合并。

---

## 2. 版本发布

今日无新版本发布。最近的稳定版本仍为 **v2.3.1**（多处 issue 和 PR 中引用）。**v2.3.0.post1** 包含此前的媒体回收修复（#7965）。

---

## 3. 项目进展

### 今日合并的 PRs

| PR | 描述 | 状态 |
|---|---|---|
| [#9372](https://github.com/agentscope-ai/QwenPaw/pull/9372) | 修复 ReMeLight 中记忆模型选择器的不稳定性 | 已合并 |
| [#9296](https://github.com/agentscope-ai/QwenPaw/pull/9296) | 修复发送消息后输入框未清空的问题 | 已合并 |
| [#8846](https://github.com/agentscope-ai/QwenPaw/pull/8846) | 补充环境变量 merge/replace/reset 语义文档 | 已合并 |
| [#4180](https://github.com/agentscope-ai/QwenPaw/pull/4180) | 渠道模块中 MD5 替换为 SHA-256 | 已合并（review 中） |
| [#4179](https://github.com/agentscope-ai/QwenPaw/pull/4179) | 阻塞式文件操作替换为异步 I/O | 已合并（review 中） |
| [#4178](https://github.com/agentscope-ai/QwenPaw/pull/4178) | Console 渠道支持本地音频文件 | 已合并（review 中） |
| [#4177](https://github.com/agentscope-ai/QwenPaw/pull/4177) | tag_parser.py 补充单元测试 | 已合并（review 中） |

**重要进展：** ReMeLight 记忆模型选择器循环 bug（#9256）的修复以两个竞争 PR（#9372、#9343）的形式出现，#9372 已合入。该问题解决了约每 100ms 刷新一次列表的 UX 关键问题。

### 正在 Review 的 PRs

| PR | 描述 | 规模 |
|---|---|---|
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | 会话内切换执行 Harness（Codex / Claude Code） | XXXL |
| [#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207) | 完整的背景任务生命周期与持久化 | XXXL |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | 新增 reranker 模型中心 + 多查询精度验证 | XXXL |
| [#9343](https://github.com/agentscope-ai/QwenPaw/pull/9343) | 记忆模型选择器重载循环的替代修复方案 | XS |
| [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | 背景服务未完成启动前拒绝会话请求 | XL |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | 会话响应中透出模型 fallback 元数据 | M |
| [#9370](https://github.com/agentscope-ai/QwenPaw/pull/9370) | 容忍 OpenAI 响应中的 null token usage 字段 | M |
| [#9371](https://github.com/agentscope-ai/QwenPaw/pull/9371) | 被阻断的故事在重试前等待用户输入 | S |
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | JobRuntimeSpec 新增 thinking_level 字段，支持按任务控制 | L |

---

## 4. 社区热点话题

### 互动最活跃的 Issues（按评论数排序）

1. **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)** — Bug：紧凑触发器对 CJK 密集上下文存在 5–7 倍的低估 *(4 条评论)*
   - **严重程度：Critical。** 42 条消息的会话膨胀至 3.49M prompt tokens（模型窗口的 13 倍），导致 68 次连续请求失败，每次超时 120s。
   - **根本原因：** 三重上下文计量缺陷叠加；#7965 的媒体回收修复无效，因为紧凑触发器阈值对 CJK 文本存在计算错误。
   - **潜在需求：** 多语言内容的鲁棒 token 估算；受限的上下文增长。

2. **[#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373)** — Feature：为技能池数据列表添加排序按钮 *(2 条评论)*
   - **潜在需求：** 大型技能库部署场景下的可用性提升。

3. **[#9367](https://github.com/agentscope-ai/QwenPaw/issues/9367)** — Enhancement：Web 界面三栏布局 *(2 条评论，已关闭)*
   - **潜在需求：** 用户期望类 OCTOP 的专业三栏布局（侧边栏 → 会话列表 → 聊天详情）。

### 流式输出 UX：两个并行 Feature Request

- **[#9375](https://github.com/agentscope-ai/QwenPaw/issues/9375)** — 流式传输时底部自动跟随滚动
- **[#9374](https://github.com/agentscope-ai/QwenPaw/issues/9374)** — 流式回复可选的平滑渐进式文本展示

这两条相互独立的 request 表明**用户对 Console 流式输出体验的打磨有强烈需求**。输出卡顿（一次性涌入 1–2 行）是反复出现的痛点。

---

## 5. Bug 与稳定性

| 优先级 | Issue | 描述 | 已有修复？ |
|---|---|---|---|
| **🔴 Critical** | [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | CJK 上下文低估 → token 无限制增长 → 服务不可用 | 尚无 Fix PR |
| **🔴 Critical** | [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) | 禁用 provider / model 导致会话级覆盖失效 → 会话中断 | 尚无 Fix PR |
| **🟠 High** | [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | 记忆模型选择器以 ~100ms 间隔循环请求 `/api/models` | 已合入 [#9372](https://github.com/agentscope-ai/QwenPaw/pull/9372) |
| **🟠 High** | [#9378](https://github.com/agentscope-ai/QwenPaw/issues/9378) | 记忆模型选项列表快速闪烁 | 尚无 Fix PR（与 #9256 相关） |
| **🟠 High** | [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | 微信插件轮询紧密循环（约 25 req/s），QR code 从不重新认证 | 尚无 Fix PR |
| **🟠 High** | [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) | 嵌入式 Console 中添加到手机的 QR 流程返回 403 "Invalid request origin" | 尚无 Fix PR |
| **🟡 Medium** | [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | 半初始化的运行时接受了会话 → 静默挂起 | PR 正在 review |
| **🟡 Medium** | [#9370](https://github.com/agentscope-ai/QwenPaw/pull/9370) | null token usage 字段导致 ModelCallEndEvent 崩溃 | PR 正在 review |
| **🟡 Medium** | [#9376](https://github.com/agentscope-ai/QwenPaw/issues/9376) | 决策压缩从不丢弃证据（已关闭，待复审） | 需要重新评估 |

**回归风险提示：** Issue #9377 表明模型/provider 失效时没有优雅降级处理——任何禁用曾用 provider 的用户都可能受影响。

---

## 6. Feature Request 与路线图信号

| 需求 | Issue / PR | 用户价值 | 近期纳入可能性 |
|---|---|---|---|
| 执行 Harness 切换（Codex、Claude Code） | [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | 高 — 实现多 Agent 工作流 | **高**（大型 PR，活跃 review 中） |
| Web 三栏布局 | [#9367](https://github.com/agentscope-ai/QwenPaw/issues/9367) | 中 — 与竞品 UX 对齐 | 中 |
| Reranker 模型中心 | [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | 高 — 精准记忆检索 | **高**（XXXL PR，活跃 review 中） |
| 流式输出平滑滚动 | [#9375](https://github.com/agentscope-ai/QwenPaw/issues/9375) | 中 — 感知质量提升 | 中 |
| 流式输出渐进式文字展示 | [#9374](https://github.com/agentscope-ai/QwenPaw/issues/9374) | 低 — 视觉打磨 | 低 |
| 技能池排序 | [#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373) | 低 — 小众场景可用性 | 低–中 |
| 按任务粒度的 thinking_level | [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | 中 — 定时任务精细控制 | 中 |
| 模型 fallback 元数据可见性 | [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | 中 — 可观测性 | 中（PR 正在 review） |

**路线图信号：** harness 切换（#9165）、reranker 模型中心（#8472）和背景任务生命周期（#9207）的组合表明，项目近期正在向**多 Agent 编排**和**生产级可靠性**特性方向推进。

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 严重程度 |
|---|---|---|
| **记忆模型选择器不稳定** | Report #9256、#9378 — 列表闪烁、快速重载 | 高（阻塞 UX） |
| **CJK 场景下上下文爆炸** | #9295 — 生产故障，3.49M token 会话 | Critical（可靠性） |
| **微信插件容错能力不足** | #9368 — 紧密轮询，无 QR 重认证机制 | 高（稳定性） |
| **会话级模型覆盖失效** | #9377 — 禁用 provider 后会话中断 | 高（可靠性） |
| **流式输出体验粗糙** | #9374、#9375 — 卡顿、非平滑输出 | 中（感知质量） |
| **Web 布局受限** | #9367 — 用户期望三栏布局 | 中（竞品对比） |
| **Bug 反馈流程繁琐** | #9378 评论 — "反馈个问题还要填一大堆内容，还都得是英文，真烦" | 低（流程） |

### 正面信号

- 用户积极将 QwenPaw 与竞品对标（#9367 中提到 OCTOP），说明产品市场认可度在提升。
- 社区贡献者持续提交安全修复（#4180 MD5→SHA-256）、异步 I/O 改进（#4179）和测试覆盖率提升（#4177）。
- 首次贡献者保持活跃——至少有 4 个新贡献者的 PR 正在 review 中。

---

## 8. 待处理事项追踪

以下事项需要维护者关注：

| 事项 | 存续时间 | 状态 | 所需行动 |
|---|---|---|---|
| [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) — CJK 上下文低估 | 5 天 | Open，4 条评论 | **需优先修复** — 导致生产故障 |
| [#9376](https://github.com/agentscope-ai/QwenPaw/issues/9376) — 决策压缩从不丢弃证据 | 1 天 | 已关闭（待复审） | 需要重新评估 — 决策模型措辞问题未解决 |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) — Harness 切换 | 11 天 | Open，XXXL | 大型特性 — 需要 review 人力投入 |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) — Reranker 模型中心 | 约 53 天 | Open，XXXL | 长周期进行中；需最终 review 或明确关闭 |
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) — 按任务设置 thinking_level | 约 53 天 | Open，L | 需 review 或明确路线图对齐 |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) — 模型 fallback 元数据 | 约 42 天 | Open，M | 可观测性特性 — overdue 待 review |
| [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) — 微信紧密轮询循环 | 1 天 | Open | 用户迁移到微信渠道前需修复 |
| [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) — QR 流程 403 回归 | 1 天 | Open | v2.3.1 中的回归 — 需修复 |

**总结：** 待处理的关键事项集中在：(1) 影响生产部署的 CJK token 爆炸问题，(2) 多个 ReMeLight 记忆选择器回归问题，(3) 微信渠道稳定性问题。项目在问题发现后的修复跟进上表现良好（例如 #9378 报告当天 #9372 即合入），但在回归区域的上游检测/预防机制上需要加强。

---

*日报数据来源：QwenPaw GitHub 2026-12-20 活动记录，源自 agentscope-ai/QwenPaw 仓库。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate a technical report from English to Simplified Chinese. Let me analyze the content carefully and translate it while following all the rules specified.

Key rules:
1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly - headings, tables, lists, etc.
3. Keep URLs, link targets, code spans, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in their original form
5. Issue/PR references like #12345 and their link text stay as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter — not literal word-for-word

Let me translate this carefully:

Title: "ZeroClaw Project Digest — 2026-12-20"
→ "ZeroClaw 项目摘要 — 2026-12-20"

Let me go through section by section:

---

## 1. Today's Overview

ZeroClaw shows high development velocity with 50 issues and 50 PRs updated in the last 24 hours. No new releases shipped today, but the project closed 30 issues and 14 PRs, indicating active maintenance and feature progression. The focus is heavily on security hardening—particularly around credential scoping and channel-level access control—alongside a major push to ship the private webapp chat channel (PWA-enabled, markdown-supported, with bounded history). Several P1/P2 bugs remain open in the Telegram listener, cron delivery, and MCP credential handling subsystems, suggesting the team is prioritizing new capability work over legacy bug resolution.

→ ## 1. 今日概览

ZeroClaw 显示出极高的开发活跃度，过去 24 小时内共有 50 个 issue 和 50 个 PR 获得更新。今日虽然没有新版本发布，但项目关闭了 30 个 issue 和 14 个 PR，表明维护工作和功能推进都在积极进行。当前的工作重心是安全加固——尤其是凭证作用域管理和通道级访问控制——同时也在大力推进私有 WebApp 聊天频道的交付（PWA 支持、Markdown 渲染、历史记录限额）。

仍有多个 P1/P2 级 bug 处于开放状态，涉及 Telegram listener、cron 投递和 MCP 凭证处理等子系统，说明团队在功能开发和遗留 bug 修复之间选择了前者。

---

## 2. Releases

**No new releases today.**

The project shows no release activity. The pending v0.9.1 appears to be accumulating fixes (see #9644 retirement of Lucid backend, #12320 RUSTSEC security fix) but has not yet been tagged.

→ ## 2. 版本发布

**今日无新版本。**

项目未出现版本发布活动。即将发布的 v0.9.1 似乎正在积累修复（见 #9644 Lucid 后端退役、#12320 RUSTSEC 安全修复），但尚未打标签。

---

## 3. Project Progress

### Merged / Closed PRs (Recent)

→ ### 已合并/已关闭的 PR（近期）

The project shows no release activity. The pending v0.9.1 appears to be accumulating fixes (see #9644 retirement of Lucid backend, #12320 RUSTSEC security fix) but has not yet been tagged.

→ ## 2. 版本发布

**今日无新版本。**

项目未出现版本发布活动。即将发布的 v0.9.1 正在积累各项修复（参见 #9644 Lucid 后端退役、#12320 RUSTSEC 安全修复），但尚未正式打标签。

---

## 3. 项目进展

### 已合并/已关闭的 PR（近期）

| PR | Title | Status |
|----|-------|--------|
| [#12578](https://github.com/zeroclaw-labs/zeroclaw/pull/12578) | feat(providers): support Qwen MP4 video-file input | CLOSED |
| [#13310](https://github.com/zeroclaw-labs/zeroclaw/pull/13310) | fix(memory): prevent SQLite from silently overwriting superseded memories | CLOSED |

### Open PRs Advancing

→ ### 推进中的开放 PR

| PR | Title | Status |
|----|-------|--------|
| [#12578](https://github.com/zeroclaw-labs/zeroclaw/pull/12578) | feat(providers): 支持 Qwen MP4 视频文件输入 | 已关闭 |
| [#13310](https://github.com/zeroclaw-labs/zeroclaw/pull/13310) | fix(memory): 防止 SQLite 静默覆盖已失效的记忆 | 已关闭 |

### 推进中的开放 PR

- **[#12992](https://github.com/zeroclaw-labs/zeroclaw/pull/12992)** — `fix(runtime): normalize whitespace at tool-call stream seams` — addressing dashboard live-bubble rendering artifacts when concatenating provider rounds.
- **[#13247](https://github.com/zeroclaw-labs/zeroclaw/pull/13247)** — `fix(channels): deliver pre-tool narration in multi-message mode` — fixes Discord/Matrix paragraph confirmation logic that was breaking on single newlines.
- **[#13481](https://github.com/zeroclaw-labs/zeroclaw/pull/13481)** — `fix(providers): apply Anthropic profile effort on bridge turns` — follow-up to #12059 ensuring thinking budgets apply to internal Claude bridge requests.
- **[#13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125)** — `feat(providers): send the turn's thinking level as reasoning effort` — extends OpenAI-style providers to receive per-turn reasoning effort instead of a fixed provider-level setting.
- **[#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)** — `feat(runtime): pick the thinking level from request difficulty` — introduces `thinking.auto` mode that selects low/medium/high based on query complexity.
- **[#13523](https://github.com/zeroclaw-labs/zeroclaw/pull/13523)** — `feat(tools): add X-Pplx-Integration header to Perplexity search requests` — integration identification header for Perplexity API compliance.

- **[#12992](https://github.com/zeroclaw-labs/zeroclaw/pull/12992)** — `fix(runtime): normalize whitespace at tool-call stream seams` — 解决仪表板实时气泡在拼接多个 provider 轮次时的渲染异常问题。
- **[#13247](https://github.com/zeroclaw-labs/zeroclaw/pull/13247)** — `fix(channels): deliver pre-tool narration in multi-message mode` — 修复 Discord/Matrix 在单个换行符场景下段落确认逻辑失效的问题。
- **[#13481](https://github.com/zeroclaw-labs/zeroclaw/pull/13481)** — `fix(providers): apply Anthropic profile effort on bridge turns` — 继 #12059 后，确保 thinking 预算同样适用于内部 Claude bridge 请求。
- **[#13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125)** — `feat(providers): send the turn's thinking level as reasoning effort` — 将 OpenAI 风格 provider 扩展为支持按轮次传入 reasoning effort，而非固定的 provider 级配置。
- **[#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)** — `feat(runtime): pick the thinking level from request difficulty` — 引入 `thinking.auto` 模式，根据查询复杂度自动选择 low/medium/high。
- **[#13523](https://github.com/zeroclaw-labs/zeroclaw/pull/13523)** — `feat(tools): add X-Pplx-Integration header to Perplexity search requests` — 为 Perplexity API 请求添加集成标识头，以满足 API 合规要求。

### Major Web Chat Channel PRs (all open, size:XL)

### 大型 Web 聊天频道 PR 群（全部开放，size:XL）

- **[#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313)** — MVP private webapp chat channel (self-hosted, no third-party dependency).
- **[#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330)** — PWA capability (service worker, installable icon).
- **[#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316)** — Bounded chat history retention (default 24 h, range 1 h–7 d).
- **[#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/13315)** — Markdown rendering (safe subset: bold, italic, code, lists).

- **[#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313)** — MVP 私有 WebApp 聊天频道（自托管，不依赖第三方）。
- **[#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330)** — PWA 能力（Service Worker、可安装图标）。
- **[#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316)** — 有界聊天历史保留（默认 24 小时，范围 1 小时–7 天）。
- **[#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/13315)** — Markdown 渲染（安全子集：加粗、斜体、代码、列表）。

---

## 4. Community Hot Topics

## 4. 社区热点

### Most Active Issues (by comment count)

### 讨论最活跃的 Issue（按评论数排序）

| Issue | Title | Comments | Status |
|-------|-------|----------|--------|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | RFC: Scoped use of operator-managed outbound credentials | **27** | OPEN |
| [#11420](https://github.com/zeroclaw-labs/zeroclaw/issues/11420) | Bug: SQLite session backend rewrites `created_at` of every message | **10** | CLOSED |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | Feature: Write-only WebUI credential management and scoped secret references | **8** | OPEN |
| [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) | RFC: Remote Files tool with native host integration | **7** | OPEN |
| [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) | Feature: add deterministic precondition gates to cron jobs | **7** | OPEN |

**Analysis:**

**分析：**

- **#12422** is the standout discussion thread—27 comments on scoped operator-managed outbound credentials signals strong community demand for a security architecture change. The RFC proposes allowing operators to authorize agent tasks against services *without* disclosing credentials to the model or chat layer. This is a foundational security feature likely targeted for the next minor release.
- **#12373** (8 comments) is the WebUI companion to #12422, covering the operator-facing UI for secret management and scoped grants—a paired effort indicating the security work spans backend and frontend.
- **#12690** (Remote Files tool, 7 comments) reflects user demand for an opt-in Rust-native file operations tool with operator-controlled scoped access to named remote roots, suggesting users want tighter security boundaries around agent file I/O.
- **#5607** (precondition gates for cron, 7 comments) has been open since April 2026 and shows sustained interest in deterministic job control—operators want the ability to gate cron execution with external scripts returning defined exit codes.

- **#12422** 是最突出的讨论线索——27 条评论围绕"运维人员托管凭证的受限使用"这一主题，表明社区对安全架构变更有强烈需求。该 RFC 提议允许运维人员授权智能体任务访问外部服务，*同时*不向模型层或聊天层暴露凭证信息。这是一项基础安全功能，很可能列入下一 minor 版本。
- **#12373**（8 条评论）是 #12422 的 WebUI 配套 Issue，涵盖面向运维人员的密钥管理和受限授权 UI——两项并行工作表明安全改造覆盖了后端和前端。
- **#12690**（Remote Files 工具，7 条评论）反映出用户对可选的 Rust 原生文件操作工具的需求，访问权限由运维人员通过具名远程根目录控制——说明用户希望在智能体文件 I/O 场景中建立更严格的安全边界。
- **#5607**（cron 前置条件门控，7 条评论）自 2026 年 4 月开放至今持续受到关注，说明运维人员对确定性任务控制有明确需求——他们希望能够通过外部脚本的返回值来控制 cron 任务的执行。

### Security Discussion Highlight

### 安全讨论亮点

- **#11913** — Telegram command menu exposed to all users — is the only issue with a 👍 reaction (1), indicating community awareness of a public-facing security gap where `setMyCommands` applies bot-wide without `scope` restrictions.

- **#11913** — Telegram 命令菜单对所有用户可见 — 是唯一一个获得 👍 反应的 issue（1 个），表明社区已意识到这一公开安全问题：`setMyCommands` 在 bot 范围内生效，但缺乏 `scope` 限制。

---

## 5. Bugs & Stability

## 5. Bug 与稳定性

Ranked by severity (S1 = workflow blocked, S2 = degraded, S3 = minor):

按严重程度排序（S1 = 工作流阻塞，S2 = 功能降级，S3 = 轻微）：

### S1 — Workflow Blocked (Critical)

### S1 — 工作流阻塞（严重）

| Issue | Title | Status | Fix PR? |
|-------|-------|--------|---------|
| [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) | Telegram listener can wedge forever on a blackholed request | OPEN | No |
| [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | MCP stdio servers inherit daemon's full environment, including provider keys | CLOSED | No PR visible |
| [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) | turn-context tells agents to use a cron delivery channel that cannot resolve | OPEN | No |
| [#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) | Security job fails on every build: RUSTSEC-2026-0459 | CLOSED | Implied in v0.9.1 |
| [#12773](https://github.com/zeroclaw-labs/zeroclaw/issues/12773) | Quickstart cannot configure Lark/Feishu credentials | CLOSED | — |
| [#11866](https://github.com/zeroclaw-labs/zeroclaw/issues/11866) | Loop detector executes blocked repeats and loses partial task closeout | CLOSED | — |

| Issue | Title | Status | Fix PR? |
|-------|-------|--------|---------|
| [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) | Telegram listener 遇到黑洞请求时会无限挂起 | 开放 | 无 |
| [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | MCP stdio 服务器继承守护进程完整环境变量，包括 provider 密钥 | 已关闭 | 未见 PR |
| [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) | turn-context 指示智能体使用无法解析的 cron 投递通道 | 开放 | 无 |
| [#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) | 安全任务每次构建均失败：RUSTSEC-2026-0459 | 已关闭 | v0.9.1 中隐含修复 |
| [#12773](https://github.com/zeroclaw-labs/zeroclaw/issues/12773) | Quickstart 无法配置 Lark/飞书凭证 | 已关闭 | — |
| [#11866](https://github.com/zeroclaw-labs/zeroclaw/issues/11866) | 循环检测器执行被阻止的重复操作并丢失部分任务收尾 | 已关闭 | — |

### S2 — Degraded Behavior

### S2 — 功能降级

| Issue | Title | Status | Fix PR? |
|-------|-------|--------|---------|
| [#11420](https://github.com/zeroclaw-labs/zeroclaw/issues/11420) | SQLite session backend rewrites `created_at` of every message | CLOSED | — |
| [#12005](https://github.com/zeroclaw-labs/zeroclaw/issues/12005) | PowerShell dialect rejects any command with bare `@` | CLOSED | — |
| [#11917](https://github.com/zeroclaw-labs/zeroclaw/issues/11917) | Web chat receives no cron results until first reply | OPEN | No |
| [#12492](https://github.com/zeroclaw-labs/zeroclaw/issues/12492) | Dashboard chats ignore runtime profile's thinking settings | OPEN | No |
| [#11913](https://github.com/zeroclaw-labs/zeroclaw/issues/11913) | Telegram command menu exposed to all users | OPEN | No |
| [#12288](https://github.com/zeroclaw-labs/zeroclaw/issues/12288) | "Discard all" retains form drafts that later Save persists | CLOSED | — |
| [#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) | Forgejo Git channel silently drops mentions in PR conversation comments | CLOSED | — |
| [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) | `zeroclaw migrate openclaw` imports memory under agent named `default` | CLOSED | — |

| Issue | Title | Status | Fix PR? |
|-------|-------|--------|---------|
| [#11420](https://github.com/zeroclaw-labs/zeroclaw/issues/11420) | SQLite 会话后端覆盖所有消息的 `created_at` 时间戳 | 已关闭 | — |
| [#12005](https://github.com/zeroclaw-labs/zeroclaw/issues/12005) | PowerShell 方言拒绝任何包含裸 `@` 的命令 | 已关闭 | — |
| [#11917](https://github.com/zeroclaw-labs/zeroclaw/issues/11917) | Web 聊天在首次回复前收不到 cron 结果 | 开放 | 无 |
| [#12492](https://github.com/zeroclaw-labs/zeroclaw/issues/12492) | Dashboard 聊天忽略运行时配置的 thinking 设置 | 开放 | 无 |
| [#11913](https://github.com/zeroclaw-labs/zeroclaw/issues/11913) | Telegram 命令菜单对所有用户可见 | 开放 | 无 |
| [#12288](https://github.com/zeroclaw-labs/zeroclaw/issues/12288) | "Discard all" 保留表单草稿，后续 Save 会持久化 | 已关闭 | — |
| [#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) | Forgejo Git 频道静默丢弃 PR 对话评论中的 @ 提及 | 已关闭 | — |
| [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) | `zeroclaw migrate openclaw` 将记忆导入名为 `default` 的智能体下 | 已关闭 | — |

**Notable:** The Telegram listener wedge issue (#11608, S1) has no assigned fix, leaving production deployments vulnerable to indefinite hangs on network path drops.

**注意：** Telegram listener 挂起问题（#11608，S1 级）尚无分配修复，生产环境面临网络路径中断导致无限等待的风险。

---

## 6. Feature Requests & Roadmap Signals

## 6. 功能需求与路线图信号

### High-Engagement Feature Requests

### 高互动性功能需求

| Issue | Title | Signals | Likely Target |
|-------|-------|---------|---------------|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | Scoped operator-managed outbound credentials (RFC) | 27 comments, security focus | v0.10.0 |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | Write-only WebUI credential management | 8 comments, paired with #12422 | v0.10.0 |
| [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) | Remote Files tool with scoped credential grants | 7 comments, RFC stage | Future |
| [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) | Deterministic precondition gates for cron jobs | 7 comments, long-lived | v0.10.x |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) | Merge split inbound messages (per-channel debounce) | 6 comments, Signal/attachment issue | Near-term |
| [#11577](https://github.com/zeroclaw-labs/zeroclaw/issues/11577) | Run subagent on operator-declared model route | Size:XL, high complexity | Future |
| [#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345) | Optional IANA timezone for SOP cron triggers | 1 comment, small scope | Near-term |

| Issue | Title | Signals | Likely Target |
|-------|-------|---------|---------------|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | 运维人员托管凭证的受限使用（RFC） | 27 条评论，安全主题 | v0.10.0 |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | 只写 WebUI 凭证管理 | 8 条评论，与 #12422 配套 | v0.10.0 |
| [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) | 带受限凭证授权的 Remote Files 工具 | 7 条评论，RFC 阶段 | 远期 |
| [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) | Cron 任务的确定性前置条件门控 | 7 条评论，长期开放 | v0.10.x |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) | 合并分拆的入站消息（按通道去重） | 6 条评论，Signal/附件相关 | 近期 |
| [#11577](https://github.com/zeroclaw-labs/zeroclaw/issues/11577) | 在运维人员声明的模型路由上运行子智能体 | Size:XL，高复杂度 | 远期 |
| [#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345) | SOP cron 触发器支持可选 IANA 时区 | 1 条评论，小范围 | 近期 |

### Roadmap Signals

### 路线图信号

1. **Security-first architecture:** The twin RFCs (#12422 + #12373) on credential scoping suggest the next major theme is operator-controlled secret boundaries—keeping credentials out of model context windows entirely.
2. **Private webapp channel as next feature drop:** Four PRs (#13313–#13316) represent a coordinated, nearly-ready feature cluster (chat + PWA + history + markdown), likely the v0.9.1 or v0.9.2 headline feature.
3. **Adaptive thinking:** PRs #13124 and #13125 together enable dynamic reasoning effort selection, potentially reducing cost for simple queries.
4. **Cron extraction:** #10546 (extract cron into `zeroclaw-cron` crate) remains in-progress, indicating continued architectural decomposition.

1. **安全优先架构：** #12422 与 #12373 两个 RFC 均聚焦凭证作用域，表明下一阶段的主要主题是建立运维人员可控的密钥边界——将凭证完全排除在模型上下文窗口之外。
2. **私有 WebApp 频道作为下一功能亮点：** 四个 PR（#13313–#13316）构成一个协调推进、接近就绪的功能群（聊天 + PWA + 历史 + Markdown），很可能成为 v0.9.1 或 v0.9.2 的主打功能。
3. **自适应 thinking：** #13124 和 #13125 两个 PR 共同实现动态 reasoning effort 选配，有望降低简单查询的成本。
4. **Cron 抽取：** #10546（将 cron 抽取为独立的 `zeroclaw-cron` crate）仍在推进中，表明架构拆分工作持续进行。

---

## 7. User Feedback Summary

## 7. 用户反馈摘要

### Pain Points Identified from Issue Reports

### 从 Issue 报告提炼的痛点

| Theme | Evidence | Impact |
|-------|----------|--------|
| **Telegram instability** | #11608 (listener wedge), #11913 (command menu exposure) | Users on Telegram face reliability and security gaps |
| **Web chat immaturity** | #11917 (no live events), #12492 (thinking settings ignored) | Dashboard users experience degraded feature parity with CLI |
| **Credential security gaps** | #12143 (MCP env leakage), #12422 (RFC) | Operators are concerned about credential disclosure to third-party code and model context |
| **Cron reliability** | #9940 (broken delivery channel), #5607 (precondition gates) | Scheduled automation users lack deterministic control |
| **Memory backend confusion** | #9644 (Lucid retirement), #13310 (SQLite overwrites) | Users on legacy backends risk data loss; migration path exists |
| **SQLite session precision loss** | #11420 (per-message timestamps overwritten) | Applications relying on fine-grained timing lose data fidelity |

| Theme | Evidence | Impact |
|-------|----------|--------|
| **Telegram 不稳定** | #11608（listener 挂起）、#11913（命令菜单暴露） | Telegram 用户面临可靠性和安全风险 |
| **Web 聊天功能不成熟** | #11917（无实时事件）、#12492（thinking 设置被忽略） | Dashboard 用户体验到的功能完备度低于 CLI |
| **凭证安全缺口** | #12143（MCP 环境泄漏）、#12422（RFC） | 运维人员担心凭证泄露给第三方代码和模型上下文 |
| **Cron 可靠性不足** | #9940（投递通道失效）、#5607（前置条件门控） | 定时自动化用户缺乏确定性控制手段 |
| **记忆后端混乱** | #9644（Lucid 退役）、#13310（SQLite 覆盖） | 使用旧版后端的用户面临数据丢失风险；存在迁移路径 |
| **SQLite 会话精度损失** | #11420（每条消息时间戳被覆盖） | 依赖细粒度时序的应用丢失数据准确性 |

### Satisfaction Signals

### 满意度信号

- The closure of #9644 (Lucid backend retirement) and #13310 (SQLite overwrite fix) indicate the memory subsystem is stabilizing.
- Qwen MP4 video support (#12578) and Perplexity integration (#13523) show providers expanding, likely satisfying multimodal and search use cases.
- The webapp channel PRs suggest strong internal conviction that self-hosted web chat fills a genuine gap.

- #9644（Lucid 后端退役）和 #13310（SQLite 覆盖修复）的关闭表明记忆子系统正在趋于稳定。
- Qwen MP4 视频支持（#12578）和 Perplexity 集成（#13523）表明 provider 在扩展，有望满足多模态和搜索场景的需求。
- WebApp 聊天频道的一系列 PR 表明团队内部确信自托管 Web 聊天确实填补了一项需求空白。

---

## 8. Backlog Watch

## 8. 待办事项关注

Issues or PRs that are important, long-unanswered, or blocking significant features:

以下列出重要、长期无回应或正在阻塞重大功能的问题/PR：

| Item | Title | Age | Concern |
|------|-------|-----|---------|
| [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) | Deterministic precondition gates for cron jobs | ~8 months | High-value, low-complexity feature stalling |
| [#11577](https://github.com/zeroclaw-labs/zeroclaw/pull/11577) | Run subagent on operator-declared model route (size:XL) | ~2.5 months | Large feature with no clear review timeline |
| [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) | Telegram listener wedge (S1, no fix PR) | ~2.5 months | Unresolved production reliability issue |
| [#11913](https://github.com/zeroclaw-labs/zeroclaw/issues/11913) | Telegram command menu security gap | ~2 months | Public-facing security misconfiguration |
| [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) | Cron delivery channel unresolvable | ~4.5 months | Scheduled automation broken for affected users |
| [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | MCP credential env leakage (S1) | ~2 months | Security disclosure to third-party tools |
| [#11911](https://github.com/zeroclaw-labs/zeroclaw/pull/11911) | Preserve completed tool results + bounded recovery | ~2 months | Large PR (size:XL) with no comments, unclear status |
| [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) | Persistent session prompt attachments | ~4 months | Size:XL, multi-subsystem feature with heavy label coverage |

| Item | Title | Age | Concern |
|------|-------|-----|---------|
| [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) | Cron 任务的确定性前置条件门控 | 约 8 个月 | 高价值、低复杂度的功能停滞不前 |
| [#11577](https://github.com/zeroclaw-labs/zeroclaw/pull/11577) | 在运维人员声明的模型路由上运行子智能体（size:XL） | 约 2.5 个月 | 大型功能无明确审查时间表 |
| [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) | Telegram listener 挂起（S1 级，无修复 PR） | 约 2.5 个月 | 未解决的生产环境可靠性问题 |
| [#11913](https://github.com/zeroclaw-labs/zeroclaw/issues/11913) | Telegram 命令菜单安全缺口 | 约 2 个月 | 对外暴露的安全配置问题 |
| [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) | Cron 投递通道无法解析 | 约 4.5 个月 | 受影响用户的定时自动化功能失效 |
| [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | MCP 凭证环境泄漏（S1 级） | 约 2 个月 | 凭证泄露给第三方工具 |
| [#11911](https://github.com/zeroclaw-labs/zeroclaw/pull/11911) | 保留已完成的工具结果 + 有界恢复 | 约 2 个月 | 大型 PR（size:XL），无评论，状态不明 |
| [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) | 持久会话提示附件 | 约 4 个月 | Size:XL，跨多子系统，覆盖大量标签 |

**Recommendation:** The Telegram-related issues (#11608, #11913) and MCP credential leakage (#12143) warrant maintainer priority given their security and reliability implications. The cron delivery channel bug (#9940) has been open since August 2026 with no resolution path visible.

**建议：** 鉴于 Telegram 相关问题（#11608、#11913）和 MCP 凭证泄漏（#12143）的安全与可靠性影响，建议维护者优先处理。Cron 投递通道 bug（#9940）自 2026 年 8 月开放至今尚无明确的解决路径。

---

*Digest generated from ZeroClaw (zeroclaw-labs/zeroclaw) activity on 2026-12-20. All issue and PR links reference `https://github.com/zeroclaw-labs/zeroclaw`.*

---

*本摘要基于 ZeroClaw（zeroclaw-labs/zeroclaw）2026-12-20 的活动数据生成。所有 issue 和 PR 链接均指向 `https://github.com/zeroclaw-labs/zeroclaw`。*

---

Now let me verify the translation one more time to make sure everything is correct:

1. ✅ Title and section headings are preserved
2. ✅ Tables are translated but maintain the same structure
3. ✅ Issue/PR references (#XXXXX) remain unchanged
4. ✅ URLs are preserved
5. ✅ Code spans like `created_at`, `thinking.auto`, `setMyCommands`, `scope`, `zeroclaw migrate openclaw` are preserved
6. ✅ Version tags like v0.9.1, v0.10.0 are preserved
7. ✅ Repository slugs like zeroclaw-labs/zeroclaw are preserved
8. ✅ The translation reads naturally in Chinese technical register
9. ✅ Markdown structure is preserved exactly

The translation is complete and ready to output.
</think>


ZeroClaw 项目摘要 — 2026-12-20

---

## 1. 今日概览

ZeroClaw 显示出极高的开发活跃度，过去 24 小时内共有 50 个 issue 和 50 个 PR 获得更新。今日虽然没有新版本发布，但项目关闭了 30 个 issue 和 14 个 PR，表明维护工作和功能推进都在积极进行。当前的工作重心是安全加固——尤其是凭证作用域管理和通道级访问控制——同时也在大力推进私有 WebApp 聊天频道的交付（PWA 支持、Markdown 渲染、历史记录限额）。仍有多个 P1/P2 级 bug 处于开放状态，涉及 Telegram listener、cron 投递和 MCP 凭证处理等子系统，说明团队在功能开发和遗留 bug 修复之间选择了前者。

---

## 2. 版本发布

**今日无新版本。**

项目未出现版本发布活动。即将发布的 v0.9.1 正在积累各项修复（参见 #9644 Lucid 后端退役、#12320 RUSTSEC 安全修复），但尚未正式打标签。

---

## 3. 项目进展

### 已合并/已关闭的 PR（近期）

| PR | Title | Status |
|----|-------|--------|
| [#12578](https://github.com/zeroclaw-labs/zeroclaw/pull/12578) | feat(providers): 支持 Qwen MP4 视频文件输入 | 已关闭 |
| [#13310](https://github.com/zeroclaw-labs/zeroclaw/pull/13310) | fix(memory): 防止 SQLite 静默覆盖已失效的记忆 | 已关闭 |

### 推进中的开放 PR

- **[#12992](https://github.com/zeroclaw-labs/zeroclaw/pull/12992)** — `fix(runtime): normalize whitespace at tool-call stream seams` — 解决仪表板实时气泡在拼接多个 provider 轮次时的渲染异常问题。
- **[#13247](https://github.com/zeroclaw-labs/zeroclaw/pull/13247)** — `fix(channels): deliver pre-tool narration in multi-message mode` — 修复 Discord/Matrix 在单个换行符场景下段落确认逻辑失效的问题。
- **[#13481](https://github.com/zeroclaw-labs/zeroclaw/pull/13481)** — `fix(providers): apply Anthropic profile effort on bridge turns` — 继 #12059 后，确保 thinking 预算同样适用于内部 Claude bridge 请求。
- **[#13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125)** — `feat(providers): send the turn's thinking level as reasoning effort` — 将 OpenAI 风格 provider 扩展为支持按轮次传入 reasoning effort，而非固定的 provider 级配置。
- **[#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)** — `feat(runtime): pick the thinking level from request difficulty` — 引入 `thinking.auto` 模式，根据查询复杂度自动选择 low/medium/high。
- **[#13523](https://github.com/zeroclaw-labs/zeroclaw/pull/13523)** — `feat(tools): add X-Pplx-Integration header to Perplexity search requests` — 为 Perplexity API 请求添加集成标识头，以满足 API 合规要求。

### 大型 Web 聊天频道 PR 群（全部开放，size:XL）

- **[#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313)** — MVP 私有 WebApp 聊天频道（自托管，不依赖第三方）。
- **[#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330)** — PWA 能力（Service Worker、可安装图标）。
- **[#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316)** — 有界聊天历史保留（默认 24 小时，范围 1 小时–7 天）。
- **[#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/133

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*