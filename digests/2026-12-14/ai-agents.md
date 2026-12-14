# OpenClaw 生态日报 2026-12-14

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-14 10:09 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate this English technical report about OpenClaw into Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure exactly
2. Keep URLs, version tags, issue/PR numbers, code spans, etc. as-is
3. Use natural technical Chinese appropriate for a developer newsletter
4. Output ONLY the translation with no preamble or explanation

Let me carefully translate this section by section.

Key terms I need to handle consistently:
- "Release" → 发布版本/版本
- "issue" → 问题/议题
- "PR" → PR/拉取请求
- "merge" → 合并
- "branch" → 分支
- "Gateway" → Gateway（保持英文）
- "plugin" → 插件
- "session" → 会话
- "channel" → 频道
- "automations" → 自动化任务
- "backend" → 后端
- "frontend" → 前端
- "compiler/compilation" → 编译
- "runtime" → 运行时
- "stale" → 陈旧/失活
- "blocking" → 阻塞
- "review" → 评审
- "LGTM" → 评审通过
- "P0/P1/P2/P3" → P0/P1/P2/P3（保持英文标注）
- "Critical/High" → 严重/高
- "feature request" → 功能请求/功能建议
- "regression" → 回归
- "hot topic" → 热点
- "backlog" → 待办积压/积压
- "roadmap" → 路线图

Let me translate section by section:
</think>


# OpenClaw 项目日报 — 2026-12-14

## 1. 今日概览

OpenClaw 保持着极高的活跃度，过去 24 小时内有 500 个 issue 和 500 个 PR 产生更新，开放/活跃与已关闭/合并的工作量大致各占一半。本日发布了两个新版本——一个是增强了持久化推理功能的 beta 版，另一个是 Gateway 的 extended-stable（等同于 LTS）版本——展现了持续的交付节奏。社区正在积极排查跨平台会话状态回归问题，尤其关注大型会话的冷启动转录性能以及 Windows 更新验证失败的问题。PR 活动显示重点在跨平台稳定性、多智能体会话管理以及频道集成（Telegram、Matrix、WhatsApp）方面。

---

## 2. 版本发布

### v2026.12.12-beta.3
**仓库：** [openclaw/openclaw Release v2026.12.12-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12-beta.3)

**重点更新：**
- **持久化推理改进：** GPT-6.3 Astra 聊天现在在开关持久化推理功能时能保持上下文连续性，在重新打开压缩会话时能恢复截止时间，并在压缩后向原始响应交付已完成的工具结果。

### v2026.11.33
**仓库：** [openclaw/openclaw Release v2026.11.33](https://github.com/openclaw/openclaw/releases/tag/v2026.11.33)

**重点更新：**
- 仅 Gateway 的 `extended-stable` 版本（当前等同于 LTS）
- 包含 2026 年 11 月底基准版本及关键安全更新、可靠性/性能修复和新模型支持
- 推荐给追求稳定性而非最新功能的用户

---

## 3. 项目进展

### 今日合并/关闭的 PR（重点）

| PR | 描述 | 领域 |
|----|------|------|
| [#219384](https://github.com/openclaw/openclaw/pull/219384) | 当节点轮次启动后台命令时交付智能体回答 | Gateway，智能体 |
| [#217338](https://github.com/openclaw/openclaw/pull/217338) | 修复 PostgreSQL 端口验证对缺少 `memory_index_chunks_vec` 的智能体架构的错误拒绝 | 回归修复 |
| [#221883](https://github.com/openclaw/openclaw/pull/221883) | 修复 GPT-6.3 Astra 预算压缩时 CodexApiError 导致的失败 | 会话状态 |

### 正在开发中的 PR（按规模排序）

| PR | 描述 | 规模 | 状态 |
|----|------|------|------|
| [#222218](https://github.com/openclaw/openclaw/pull/222218) | 重构内存模块：移除内置 Dreaming，保留手动会话导入 | XL | 等待作者处理 |
| [#221756](https://github.com/openclaw/openclaw/pull/221756) | 让绑定组在 run=true 时回答请求 | XL | 需要提供证明 |
| [#214437](https://github.com/openclaw/openclaw/pull/214437) | 将逐步执行技能移至后台运行 | XL | 等待作者处理 |
| [#218786](https://github.com/openclaw/openclaw/pull/218786) | 让频道所有者恢复自动化任务，说明被阻止的提示编辑 | XL | 等待作者处理 |
| [#219857](https://github.com/openclaw/openclaw/pull/219857) | 使用自有 llmman 服务器转录音频消息 | XL | 需要提供证明 |

**主要方向：**
- 多智能体会话隔离和后台执行
- 跨平台（Windows/macOS/Linux）更新可靠性
- 频道送达保证（Telegram、Matrix、WhatsApp、Discord）
- 内存插件重构和去重

---

## 4. 社区热点

### 最活跃的 Issue（按评论数排序）

1. **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — 大型会话上下文读取在应用模型上下文限制前扫描完整转录记录
   - **评论数：** 23 | **严重程度：** P1 | **评级：** 🦞 Diamond Lobster
   - **需求：** 需要对 200k+ 事件的会话进行性能优化；19-25 秒的读取时间表明存在 O(n) 扫描，需要 O(1) 查找

2. **[#114414](https://github.com/openclaw/openclaw/issues/114414)** — 例行 TODO 清理
   - **评论数：** 22 | **优先级：** P3
   - **需求：** 日常维护跟踪；逾期项目包括 SDK 上下文别名清理和插件注册表审查

3. **[#166641](https://github.com/openclaw/openclaw/issues/166641)** — web_fetch 冷启动后备方案同步捕获无关插件
   - **评论数：** 15 | **严重程度：** P1 | **评级：** 🦞 Diamond Lobster
   - **需求：** 需要异步插件加载以防止后备方案解析期间 Gateway 存活检查卡顿

4. **[#199617](https://github.com/openclaw/openclaw/issues/199617)** — Windows 计划任务上的更新验证失败
   - **评论数：** 15 | **严重程度：** P2 | **评级：** 🦐 Gold Shrimp
   - **需求：** 需要跨边界情况稳健的 Windows 安装程序验证

5. **[#137110](https://github.com/openclaw/openclaw/issues/137110)** — Telegram sendDice 支持
   - **评论数：** 14 | **优先级：** P3 | **评级：** 🦞 Diamond Lobster
   - **需求：** 通过 Telegram API 实现原生动画骰子（目前发送静态表情符号）

### 最活跃的 PR（按互动量排序）

| PR | 描述 | 评论数 | 状态 |
|----|------|--------|------|
| [#221541](https://github.com/openclaw/openclaw/pull/221541) | 让旧版 Linux 配置服务在更新后继续工作 | 高 | 等待作者处理 |
| [#218786](https://github.com/openclaw/openclaw/pull/218786) | 频道所有者自动化任务恢复 | 高 | 等待作者处理 |
| [#214437](https://github.com/openclaw/openclaw/pull/214437) | 后台技能执行 | 高 | 等待作者处理 |

---

## 5. Bug 与稳定性

### 严重级别（P0）— 需要立即处理

| Issue | 描述 | 平台 | 修复 PR？ |
|-------|------|------|-----------|
| [#203134](https://github.com/openclaw/openclaw/issues/203134) | 会话卡死在"SQLite 会话条目在生命周期 upsert 前已变更" | WhatsApp | 无 |
| [#206824](https://github.com/openclaw/openclaw/issues/206824) | iOS 应用在 iPhone 迁移后无法恢复凭证 | iOS | 无 |
| [#161253](https://github.com/openclaw/openclaw/issues/161253) | 压缩前内存刷新写入所选项目目录 | 安全 | 无 |

### 高优先级（P1）— 崩溃/性能问题

| Issue | 描述 | 平台 | 修复 PR？ |
|-------|------|------|-----------|
| [#211784](https://github.com/openclaw/openclaw/issues/211784) | 冷启动转录选择每次通过需要 5-130 秒（仅 SQL） | 全平台 | 无 |
| [#217697](https://github.com/openclaw/openclaw/issues/217697) | 重复的 models.list RPC 导致 Gateway 主线程卡顿（1048 秒内共 1094 次卡顿） | Gateway | 无 |
| [#213334](https://github.com/openclaw/openclaw/issues/213334) | npm 全局安装在 Windows 上的更新所有权检测失败 | Windows | 无 |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大型会话上下文读取扫描完整转录记录（操作耗时 19-25 秒） | 全平台 | 无 |
| [#217338](https://github.com/openclaw/openclaw/issues/217338) | PostgreSQL 验证拒绝缺少 memory_index_chunks_vec 的架构 | PostgreSQL | [#217338](https://github.com/openclaw/openclaw/pull/217338) ✅ 已合并 |

### 值得关注的功能回归

| Issue | 描述 | 首次发现时间 | 状态 |
|-------|------|--------------|------|
| [#154104](https://github.com/openclaw/openclaw/issues/154104) | Matrix E2EE 空闲状态下 Gateway：CPU 约 50%，每分钟写入 52 MB | 2026.9.5 | 待处理 |
| [#142783](https://github.com/openclaw/openclaw/issues/142783) | 多智能体迁移后插件钩子停止分发 | 迁移后 | 待处理 |
| [#212292](https://github.com/openclaw/openclaw/issues/212292) | CLI 后端将运行时上下文作为用户消息文本传递 | 近期 | 待处理 |

---

## 6. 功能请求与路线图信号

### 高影响力请求（按社区互动量排序）

| Issue | 描述 | 评论数 | 近期实现可能性 |
|-------|------|--------|---------------|
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram sendDice 动画骰子支持 | 14 | 中等 — API 映射明确 |
| [#217241](https://github.com/openclaw/openclaw/issues/217241) | 智能体完成后原生 iOS 推送通知 | 4 | 高 — PR [#217810](https://github.com/openclaw/openclaw/pull/217810) 进行中 |
| [#173184](https://github.com/openclaw/openclaw/issues/173184) | trajectory_runtime_events 的配置驱动保留策略 | 5 | 中等 — 安全敏感，需要设计 |
| [#202178](https://github.com/openclaw/openclaw/issues/202178) | 查看消息后关闭浏览器通知 | 4 | 中等 — UX 优化 |
| [#219857](https://github.com/openclaw/openclaw/pull/219857) | 使用自有 llmman 服务器转录音频消息 | PR 活跃中 | 高 — PR 积极开发中 |

### 平台专属功能请求

| 平台 | 请求 | Issue |
|------|------|-------|
| **iOS** | 从主屏幕打开聊天/语音听写 | [#217810](https://github.com/openclaw/openclaw/pull/217810) |
| **Android** | 修复输入框芯片显示原始模型 ID | [#195456](https://github.com/openclaw/openclaw/issues/195456) |
| **Windows** | 处理更新程序运行时的 MAX_PATH 超限 | [#200610](https://github.com/openclaw/openclaw/issues/200610) |
| **全平台** | 在配置重置时保留/保护自定义工作区 | [#222219](https://github.com/openclaw/openclaw/issues/222219) |

---

## 7. 用户反馈摘要

### 持续痛点

1. **Windows 更新可靠性**
   - 多名用户报告更新验证失败、回滚（退出码 78）和清理不完整
   - MAX_PATH 限制导致运行时目录遗留孤岛
   - 计划任务验证间歇性失败
   - *受影响用户：* Windows 生产环境部署

2. **大型会话性能**
   - 拥有 200k+ 事件会话的用户经历 19-130 秒的读取操作
   - 冷启动转录选择产生 5-130 秒的阻塞 SQL 查询
   - Matrix E2EE 账户导致空闲 CPU 占用（约 50%）和磁盘写入（每分钟 52 MB）
   - *受影响用户：* 长期运行或高容量对话的高级用户

3. **跨平台不一致**
   - Android 输入框芯片显示原始模型 ID
   - macOS 上标签页可见时 WindowServer CPU 飙升
   - iOS 设备迁移后凭证恢复失败
   - Home Assistant OS 安装状态是临时的
   - *受影响用户：* 多平台用户

4. **会话状态损坏**
   - SQLite 生命周期 upsert 卡死需要重启 Gateway
   - 后台命令结果丢失或发送两次
   - MCP 工具调用失去原始操作关联
   - *受影响用户：* 自动化密集的工作流

### 正面反馈信号

- v2026.12.12-beta.3 中的持久化推理改进解决了长期存在的上下文保持需求
- extended-stable 版本模式为生产环境提供了可预测的升级路径
- 活跃的 PR 管道正在解决频道送达保证问题（Telegram、Matrix、WhatsApp）

---

## 8. 积压关注

### 需要维护者关注的问题（超过 14 天无行动）

| Issue | 时长 | 描述 | 优先级 |
|-------|------|------|--------|
| [#123136](https://github.com/openclaw/openclaw/issues/123136) | 约 4 个月 | Beta 阻断问题：插件版本漂移 | P1 |
| [#143980](https://github.com/openclaw/openclaw/issues/143980) | 约 3 个月 | Docker 沙箱环境中 taskSuggestions.accept 失败 | P2 |
| [#141254](https://github.com/openclaw/openclaw/issues/141254) | 约 3 个月 | Android 新建聊天在归档标签下失败 | P2 |
| [#138918](https://github.com/openclaw/openclaw/issues/138918) | 约 3 个月 | macOS WindowServer CPU 飙升（已关闭，可能需要重新评估） | P2 |
| [#173184](https://github.com/openclaw/openclaw/issues/173184) | 约 2 个月 | trajectory_runtime_events 的配置驱动保留策略 | P2（安全） |

### 需要评审的停滞 PR

| PR | 时长 | 描述 | 状态 |
|----|------|------|------|
| [#218281](https://github.com/openclaw/openclaw/pull/218281) | 3 天 | 在原始操作上保留已保存的 MCP 工具调用 | 等待作者处理 |
| [#214596](https://github.com/openclaw/openclaw/pull/214596) | 7 天 | 防止并发浏览器会话劫持隐式标签页 | 需要提供证明 |
| [#182681](https://github.com/openclaw/openclaw/pull/182681) | 约 7 周 | 保持 Android 语音回复在所选对话中 | 准备就绪等待维护者 |

### 长期技术债务

| 项目 | 描述 | 影响 |
|------|------|------|
| 冷存储搜索排除 | sessions_search 无法访问归档转录记录 | 用户体验摩擦、数据可发现性 |
| reasoning_effort 映射缺口 | Mistral GLM 5.4 和 DeepSeek V4.1 Flash 缺少推理强度控制 | 模型支持不完整 |
| npm 更新后重启提示 | 仅 Node 的 systemd 主机跳过重启通知 | 更新完整性 |

---

*日报基于 OpenClaw GitHub 数据生成。所有链接指向 https://github.com/openclaw/openclaw*

---

## 横向生态对比

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate it naturally while preserving all formatting, tables, code blocks, URLs, issue references, project names, etc.

Let me go through the report and translate it carefully, maintaining the structure and technical accuracy.

Key terms to translate consistently:
- "open-source ecosystem" → 开源生态
- "cross-project" → 跨项目
- "activity comparison" → 活跃度对比
- "session reliability" → 会话可靠性
- "MCP integration" → MCP 集成
- "security governance" → 安全治理
- "memory systems" → 记忆系统
- "release cadence" → 发版节奏
- "CI quality" → CI 质量
- "community momentum" → 社区势能
- etc.

I'll keep all project names, repository slugs, version numbers, issue numbers, etc. in English.

Let me translate section by section.
</think>


# 个人 AI 助手与 Agent 开源生态 — 跨项目报告

## 1. 生态概览

截至 2026 年 12 月，个人 AI 助手与 Agent 开源生态正处于**高速度、多方向扩张阶段**。五个主要项目 — OpenClaw、OpenClaw（再次提及）、Hermes Agent、IronClaw、QwenPaw 和 ZeroClaw — 共同代表了开源领域最活跃的几个自主 Agent 集群，目标覆盖跨渠道自主执行（Telegram、Matrix、WhatsApp、Discord）、管理长时会话、与外部工具集成（MCP）以及在桌面、移动端和自托管网关等多平台运行的场景。整个生态呈现出明显的**两极分化**：**成熟的生产级平台**（OpenClaw、ZeroClaw）每日处理数千条活跃 Issue 和数百个 PR，而**早期阶段或安全审计阶段的项目**（IronClaw）仍有关键架构缺陷待发现。所有项目共同的技术主线是：长时工作负载下的会话可靠性、跨平台部署一致性、MCP 集成加固，以及治理与安全管控 — 这表明整个生态已经超越了功能堆砌阶段，正在直面大规模部署自主 Agent 的工程运维挑战。

---

## 2. 活跃度对比

| 项目 | 24h 内更新的 Issue | 开放 Issue | 24h 内更新的 PR | 开放 PR | 今日 Releases | 发版健康状态 | 活跃度层级 |
|---------|:---------------------:|:-----------:|:-----------------:|:--------:|:--------------:|----------------|:-------------:|
| **OpenClaw** | 500 | 290 | 500 | 245 | 2 | ✅ 稳定（beta + LTS） | 🔴 一级 — 超高活跃 |
| **Hermes Agent** | 50 | 47 | 50 | 49 | 1 | ⚠️ Canary CI 失败 | 🟡 二级 — 高活跃 |
| **IronClaw** | 3 | 3 | 0 | 0 | 0 | 🔴 无 Release | 🟢 四级 — 极低活跃 |
| **QwenPaw** | 34 | 24 | 32 | 26 | 0 | ✅ 准备中（v2.3.1 备注更新） | 🟡 二级 — 活跃 |
| **ZeroClaw** | 31 | 30 | 50 | 49 | 1 | ✅ 重大版本（v0.9.1） | 🟡 二级 — 活跃 |

**分析：**

- **OpenClaw 在原始吞吐量上遥遥领先**，24 小时内处理的 Issue 和 PR 数量是任何同类项目的 10 倍以上。500/500 的更新频率对于开源项目而言极为罕见。
- **ZeroClaw 和 Hermes Agent** 的 PR 活跃度几乎持平（均约 50 个 PR/天），但 ZeroClaw 发布了重大版本，而 Hermes Agent 的 Canary 构建触发了 5 个 CI 失败。
- **IronClaw** 处于**安全审计冰冻期**，零代码贡献，3 个未分诊的严重安全漏洞。
- **QwenPaw** 的合并率最为健康（32 个更新的 PR 中合并了 6 个），表明其代码审查吞吐量强劲，尽管绝对数量较低。

---

## 3. OpenClaw 的定位

### 相比同类项目的优势

| 维度 | OpenClaw | 同类项目范围 |
|-----------|----------|------------|
| **Issue 解决速度** | 24 小时内关闭 210 个 Issue | IronClaw：0；Hermes：3；QwenPaw：10；ZeroClaw：1 |
| **发版节奏** | 每日 2 个 Release（beta + LTS） | 仅 ZeroClaw（1 个重大版本）频率相近 |
| **社区规模信号** | 245 个开放 PR，表明贡献者基数庞大 | Hermes：49；ZeroClaw：49；IronClaw：0 |
| **安全态势** | 多个 P0/P1 跟踪中；回归测试活跃 | IronClaw：3 个未分诊 S 级问题 |
| **LTS 模式** | 支持安全补丁回溯的扩展稳定版 | 生态中独一无二 |

### 技术路线的差异化

OpenClaw 采用**完全开放的插件生态**模式，架构上明确鼓励第三方渠道集成（Telegram、Matrix、WhatsApp、Discord、Nostr）以及带版本漂移检测的插件注册表。相比之下：

- **Hermes Agent** 专注于语音集成（GPT-Live、TTS）以及桌面优先的用户体验
- **ZeroClaw** 强调 Rust 守护进程架构和多方提供者 OIDC 凭证绑定，以及跨平台构建工具链
- **QwenPaw** 聚焦记忆与检索系统（PowerContext、重排模型中心），支持可插拔的会话存储
- **IronClaw** 目前处于低活跃度的安全修复阶段

OpenClaw 的**持久化推理**功能（跨压缩上下文保持、截止时间恢复）比同类方案更为先进。其**会话状态管理**支持 PostgreSQL 和 SQLite 双路径，并具备压缩生命周期处理能力，从架构深度上领先于 Hermes Agent 或 QwenPaw 目前的文档描述。

### 社区规模对比

基于开放 PR 数量和 Issue 评论密度，各项目活跃贡献者社区规模大致如下：

| 项目 | 预估活跃贡献者 | 社区健康度 |
|---------|:-----------------------------:|:----------------:|
| **OpenClaw** | 200+ | ✅ 非常高 |
| **ZeroClaw** | 77（来自 v0.9.1 Release 说明） | ✅ 高 |
| **Hermes Agent** | 30–50 | ✅ 良好 |
| **QwenPaw** | 20–40 | ✅ 良好 |
| **IronClaw** | 5–10 | ⚠️ 低 |

---

## 4. 各项目共同的技术焦点

以下需求在多个项目中独立出现，表明这些是整个生态共同面临的工程挑战：

### A. 长时工作负载下的会话可靠性

| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | 大会话上下文读取耗时 19–25 秒（#185111）；冷启动转录本选择 5–130 秒（#211784）；SQLite 生命周期错误导致会话卡死（#203134） |
| **Hermes Agent** | 远程客户端在新对话后乱序渲染回复（#158293）；压缩后重新插入用户轮次导致重复（#169434） |
| **QwenPaw** | 工作区启动时因孤儿行失败（#9215）；达到迭代上限后会话永久卡住（#9257 — 已修复） |
| **ZeroClaw** | 自动保存的 CLI 输入在达到召回上限时覆盖匹配记忆（#13182）；并行委托工作器在渠道超时后继续运行（#13324） |

**共同需求：** 所有项目都在发现，自主会话管理在规模上（20 万+ 事件、多 Agent 树形结构、跨重启压缩）远比单轮交互困难。工程上的共同需求是 **O(1) 会话查找、事务性压缩保证和幂等状态恢复**。

### B. MCP 集成加固

| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | 多 Agent 迁移后插件钩子停止分发（#142783）；web_fetch 冷启动回退阻塞网关主线程（#166641） |
| **Hermes Agent** | MCP 懒加载失效 — 尽管配置如此，服务器仍会急切启动（#127942）；多路复用网关为每个 Profile 启动单独的 stdio 服务器（#151748） |
| **ZeroClaw** | MCP stdio 服务器继承了整个守护进程环境，包括 API 密钥（#12143 — S1 级） |
| **QwenPaw** | MCP 工具调用丢失原始操作关联；screensize 无上限时触发 API 限流（#133596） |

**共同需求：** MCP 正在成为通用工具集成层，但所有项目都在与同样的问题搏斗：**凭证隔离、懒加载生命周期、并发控制以及输出关联**。整个生态目前缺乏一个规范的 MCP 服务器生命周期管理器。

### C. 安全治理与授权管控

| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | 压缩前内存刷新写入任意目录（#161253 — 安全漏洞）；四个审批/安全设置被绕过（#9243 类似问题见于 IronClaw） |
| **IronClaw** | MCP 凭证泄露（#12143）；紧急停止仅 CLI 可用（#9390）；OTP 门控 gated_actions 失效（#13331） |
| **ZeroClaw** | 安全管控失效（#13331）；设备 OIDC 授权未绑定到提供者实例（#13286 — 刚修复） |
| **QwenPaw** | Tool Guard 和治理规则失效（#9243 类似问题）；denied_tools、agent.json 安全配置、policy.yaml 全部失效 |

**共同需求：** 随着 Agent 获得工具访问权限和文件系统权限，**深度防御式授权**（而非仅配置开关）正在成为刚性需求。所有项目都在发现，声明在配置文件中的安全设置并不会自动在运行时生效。

### D. 跨平台一致性

| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | Windows 更新校验失败（#213334）；macOS WindowServer CPU 飙升；Android 作曲器芯片显示原始模型 ID |
| **Hermes Agent** | 桌面端始终置顶 Bug；macOS 上未检测到 FFmpeg；computer_use 在 Linux COSMIC 上激活 Orca 屏幕阅读器 |
| **QwenPaw** | Windows AppContainer 沙箱 NUL 设备错误；zh-CN ANSI 代码页解码问题；HDD 更新耗时 1.5 小时 |
| **ZeroClaw** | 跨平台构建重试逻辑拒绝来自成功兄弟目标的归档（#13333） |

**共同需求：** 自主 Agent 越来越多地被期望运行在 Windows、macOS、Linux、Android 和 iOS 上，但每个平台都有独特的约束（沙箱化、路径限制、进程模型、更新机制）。目前没有项目在所有功能上实现了**跨平台对等**。

### E. 记忆与检索系统

| 项目 | 证据 |
|---------|----------|
| **OpenClaw** | 持久化推理、压缩、trajectory_runtime_events 保留策略 |
| **Hermes Agent** | 桌面重新设计影响记忆管理；研究报告生成 |
| **QwenPaw** | PowerContext 预备上下文、Artifact API、重排模型中心、可插拔会话存储 |
| **ZeroClaw** | 自动保存输入召回槽位管理、MCP 凭证作用域限定到记忆 |

**共同需求：** 长时程 Agent 需要**可配置检索策略的持久化记忆**（重排、摘要、压缩阈值、跨会话连续性）。各项目的架构方案各异（PostgreSQL vs. SQLite，向量式 vs. 关键词，压缩优先 vs. 检索优先），但底层需求是相同的。

---

## 5. 差异化分析

### 功能聚焦

| 项目 | 核心差异化 | 次要聚焦 |
|---------|----------------------|-----------------|
| **OpenClaw** | 插件生态 + 渠道集成（10+ 渠道） | 持久化推理、多 Agent 会话管理 |
| **Hermes Agent** | 语音集成（GPT-Live、TTS、live-voice 默认开启） | 桌面 UX 重新设计、Nous Portal 集成 |
| **IronClaw** | 紧急停止 + 安全加固（当前处于审计阶段） | Shell 命令执行安全 |
| **QwenPaw** | 记忆/检索系统（重排、PowerContext） | 多 Agent 自动化（看板、SDLC） |
| **ZeroClaw** | Rust 守护进程 + 多提供者 OIDC | 跨平台构建工具链、ZeroCode 轮次转向 |

### 目标用户

| 项目 | 主要用户画像 | 部署模式 |
|---------|----------------|-----------------|
| **OpenClaw** | 高级用户、开发者、管理多个 Agent 的自托管者 | 自托管网关、桌面应用 |
| **Hermes Agent** | 希望拥有桌面 AI 伴侣的个人用户 | 桌面应用、Nous Portal |
| **IronClaw** | 安全意识强的操作者、审计人员 | 自托管、CLI 优先 |
| **QwenPaw** | 构建多 Agent 工作流的开发者 | 自托管网关、Web 应用 |
| **ZeroClaw** | 需要守护进程级可靠性的企业/高级用户 | 自托管守护进程、CLI |

### 技术架构

| 维度 | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|-----------|:--------:|:------------:|:--------:|:-------:|:--------:|
| **语言** | Python/JS | Python | Rust | Python | Rust |
| **插件模式** | 开放注册表，带版本管理 | 捆绑式 | 内嵌式 | 捆绑 + 外部 | 守护进程级 |
| **会话存储** | SQLite + PostgreSQL | 网关管理 | 待定 | 可插拔（进行中） | 守护进程状态 |
| **发版模式** | Beta + LTS | Canary | 无 | 语义化 | 语义化 + 重大版 |
| **CI 质量** | ✅ 稳定 | ⚠️ CI 失败 | 🔴 无 | ✅ 稳定 | ✅ 稳定 |
| **安全态势** | 多个 P0 跟踪中 | 桌面 UX 聚焦 | 🔴 未分诊 S1/S2 | 安全管控失效 | 安全管控失效 |

---

## 6. 社区势能与成熟度

### 活跃度层级

**一级 — 超高活跃（OpenClaw）**
OpenClaw 在 24 小时内处理的 Issue 和 PR 活跃量，超过了大多数开源项目一周的水平。双轨发版节奏（beta + 扩展稳定版）和 245 个开放 PR 表明，其**贡献者速度已接近软件公司的工程输出量**。主要风险在于总线因子（Bus Factor）和审查积压，而非贡献者数量不足。

**二级 — 高活跃（Hermes Agent、QwenPaw、ZeroClaw）**
三个项目都处于活跃开发循环中，每日 30–50 次 PR/Issue 更新并定期发版。Hermes Agent 的**语音集成聚焦**和桌面 UX 工作将其与另外两者区分开来。ZeroClaw 的 **Rust 架构和 OIDC 凭证工作**在架构差异化上最为突出。QwenPaw 的**记忆系统大修**是三级中风险最高、潜在回报最大的功能。

**四级 — 极低活跃（IronClaw）**
零代码活动加上三个未分诊的严重安全漏洞，使 IronClaw 处于暂停状态。这未必是负面信号 — 可能正处在**安全修复冲刺期**，最终将推出加固版本。但截至 2026-12-14，该项目未产出可用代码。

### 快速迭代 vs. 稳步稳定

| 项目 | 轨迹 | 信号 |
|---------|------------|--------|
| **OpenClaw** | ⚖️ 趋于稳定 | 已有 LTS（扩展稳定版）、回归跟踪活跃、P0/P1 分诊机制到位 |
| **Hermes Agent** | 📈 快速迭代 | 桌面重新设计进行中（#163051），语音功能每日发布 |
| **QwenPaw** | 📈 快速迭代 | 记忆系统大修（XXXL PR），v2.3.1 即将发布，多个 S2 Bug 开放 |
| **ZeroClaw** | 📈 快速迭代 | v0.9.1 重大版本发布（533 个提交），OIDC 绑定刚完成，朝 v1.0.0 迈进 |
| **IronClaw** | 📉 停滞 | 无 PR 活动，安全漏洞占主导 |

---

## 7. AI Agent 开发者的趋势信号

### 信号一：自主 Agent 的运维挑战尚未解决
生态中每个项目都在与相同核心问题搏斗：**长时会话性能衰减、会话边界情况损坏、压缩正确性**。OpenClaw、Hermes Agent、QwenPaw 和 ZeroClaw 都有相似严重程度的独立会话状态 Bug（会话卡死、乱序渲染、压缩重复），这表明这是自主 Agent 设计中**真正未解决的问题**，而非项目特定 Bug。

**启示：** 基于这些平台构建的开发者应规划会话恢复机制，避免对 Agent 重启时的事务性保证做任何假设。

### 信号二：MCP 正在成为通用工具层，但凭证隔离在所有项目中均已失效
MCP 集成现已出现在五个项目中的四个，但**凭证隔离**（ZeroClaw 的 S1 泄露 Bug）和**懒加载正确性**（Hermes Agent 的 TTL Bug）是共同的故障模式。生态需要一个共享的 MCP 生命周期管理模式。

**启示：** 集成 MCP 服务器的团队应实现环境白名单机制，而非依赖守护进程继承，并应明确测试懒加载行为。

### 信号三：安全管控是声明式的，而非强制执行的
在 IronClaw、OpenClaw、QwenPaw 和 ZeroClaw 中，安全设置（紧急停止、工具守卫、审批策略、禁止命令）在配置中声明但未在运行时执行。这是一个**系统性模式**，而非孤立 Bug。

**启示：** 任何这些平台的生产部署都应将安全配置视为不可信，直至经过独立验证，并应实施外部强制执行（网络级限制、seccomp 配置、容器化隔离）。

### 信号四：语音集成是下一个竞争焦点
Hermes Agent 的 GPT-Live 集成（#169675）、TTS 停止竞态条件修复以及推送通知功能表明，**语音优先交互**正在成为差异化竞争要素。目前没有其他项目有专门的语音流水线功能。

**启示：** 下一波 Agent 功能将可能围绕持续语音交互、实时音频流和口语响应质量展开 — 这些领域目前只有 Hermes Agent 在独自探索。

### 信号五：跨平台对等仍然遥不可及
Windows 路径限制、macOS 沙箱化、Android UI 不一致以及 Linux 桌面集成问题在所有项目中持续存在。没有项目在所有功能上实现了真正的跨平台对等。

**启示：** 以多平台部署为目标的团队应预期次要平台存在 20–30% 的功能差距，并为此分配平台专项 QA 资源。

### 信号六：记忆系统正在经历架构大修
QwenPaw 的 PowerContext + 重排大修、OpenClaw 的持久化推理、ZeroClaw 的召回槽位管理以及 Hermes Agent 的研究报告生成，都代表了对 Agent 长期记忆的**独立实现** — 各有不同的权衡（向量式 vs. 关键词式、压缩优先 vs. 检索优先、摘要式 vs. 原始式）。

**启示：** 记忆架构是生态中创新最活跃的领域。开发者在评估各平台时应仔细比较记忆策略，因为各项目的架构方案将显著分化。

---

*本报告基于 2026-12-14 五个项目的社区动态数据汇总。所有 GitHub 链接指向各项目仓库。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this entire English technical report into Simplified Chinese. Let me translate it carefully, following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates, code, etc. verbatim
4. Keep project names, usernames, version tags, etc. as-is
5. Use natural technical Chinese - not literal word-for-word

Let me translate section by section:

Title: "Hermes Agent Project Digest — 2026-12-14"
→ "Hermes Agent 项目摘要 — 2026-12-14"

Section 1: "Today's Overview"
→ "今日概览"

Let me translate all sections carefully, maintaining the technical register.
</think>


# Hermes Agent 项目摘要 — 2026-12-14

## 1. 今日概览

Hermes Agent 在 2026 年 12 月 14 日处于**高强度活动状态**，过去 24 小时内有 50 个 issue 和 50 个 PR 产生更新。今日发布了新的 canary 版本（`v1.0.3+canary.20261214T070524Z`），但此前一天的 canary 版本（`canary.20261213T065224Z-v1.0.3`）在 CI 中出现 5 个失败任务，被标记为红色。项目在 Desktop、Gateway 和 agent 工具链等模块保持活跃，目前有 47 个 open issue 和 44 个 open PR，表明开发势头强劲。当前重点关注 Desktop 重设计的后续问题、MCP 懒加载缺陷，以及 TTS/语音集成的改进。

---

## 2. 版本发布

### ✅ 今日新版本

**canary.20261214T070524Z-v1.0.3** — 2026 年 12 月 14 日发布

| 产物 | 操作系统 | 架构 |
|-------|-----|--------------|
| DMG | macOS | Apple Silicon（M 系列芯片） |

📦 [Release 页面](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261214T070524Z-v1.0.3)

> ⚠️ **注意：** 前一个 canary 版本（`canary.20261213T065224Z-v1.0.3`）CI 最终状态为 **5 个红色任务**，相关追踪见 [Issue #163973](https://github.com/NousResearch/hermes-agent/issues/163973)。本次发布未附带迁移说明或 breaking change 文档。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 作者 | 描述 |
|-----|--------|-------------|
| [#169675](https://github.com/NousResearch/hermes-agent/pull/169675) | teknium1 | **feat(voice):** Nous Portal 上线 GPT-Live，Nous 登录后语音默认切换为 live-voice |

### 推进中的重要 PR

| PR | 作者 | 类别 | 概要 |
|-----|--------|----------|---------|
| [#169734](https://github.com/NousResearch/hermes-agent/pull/169734) | kshitijk4poor | Feature | SSH 机器命名作为 agent 设备 + `hermes machines` CLI |
| [#169751](https://github.com/NousResearch/hermes-agent/pull/169751) | teknium1 | Bug Fix | Agent 停止等待前检查进程完成接收方 |
| [#169753](https://github.com/NousResearch/hermes-agent/pull/169753) | arafatamim | Feature | 插件导航行在 rail 中展示告警圆点/计数 |
| [#169744](https://github.com/NousResearch/hermes-agent/pull/169744) | teknium1 | Feature | Budget 插件将整个子 agent 树计入同一限额 |
| [#169743](https://github.com/NousResearch/hermes-agent/pull/169743) | teknium1 | Feature | 研究报告导出为 Word/PDF，内链可用 |
| [#169747](https://github.com/NousResearch/hermes-agent/pull/169747) | teknium1 | Bug Fix | Desktop 收到畸形消息时不崩溃 workspace |
| [#169746](https://github.com/NousResearch/hermes-agent/pull/169746) | kshitijk4poor | Refactor | Profile owner、ProfileState 枚举、carry() 上下文传播 |
| [#169748](https://github.com/NousResearch/hermes-agent/pull/169748) | longsizhuo | Chore | 将 OpenInvest 社区插件升级至 0.37.1 |
| [#161084](https://github.com/NousResearch/hermes-agent/pull/161084) | libaoliang34 | Feature | Keycloak OIDC 登录 + 每次请求的 MCP 凭证路由 |
| [#148077](https://github.com/NousResearch/hermes-agent/pull/148077) | phon-t | Bug Fix | YAML 读写加锁，防止并发写入冲突 |
| [#168095](https://github.com/NousResearch/hermes-agent/pull/168095) | dbalanco | Bug Fix | 让内存压力分类感知 swap 状态 |
| [#148070](https://github.com/NousResearch/hermes-agent/pull/148070) | phon-t | Bug Fix | 解析 tool_describe 中的带前缀名称 |

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 作者 | 优先级 | 评论数 | 概要 |
|-------|--------|------|----------|---------|
| [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) | github-actions[bot] | P3 | **47** | Canary 版本 `canary.20261213T065224Z-v1.0.3` CI 失败，5 个红色任务 — 自动追踪 |
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | teknium1 | P2 | **14** | **Desktop 重设计追踪：** 自 #152168 以来的 bug、UX 问题及回归 |
| [#127942](https://github.com/NousResearch/hermes-agent/issues/127942) | TunaTung | P2 | **14** | MCP `lazy: true` 未生效 — SDK 默认 ttlMs=0 导致缓存条目立即过期 |
| [#144570](https://github.com/NousResearch/hermes-agent/issues/144570) | biondogs | P2 | **11** | Kanban review 泳道在 profile 缺少 sdlc-review skill 时崩溃 worker |
| [#168875](https://github.com/NousResearch/hermes-agent/issues/168875) | milolethbridge | P2 | **10** | GPT-Live 追加被拒绝 — 需要 `session/delegation.context.append` 链路 |
| [#155582](https://github.com/NousResearch/hermes-agent/issues/155582) | trikiman | P2 | **10** | Gateway 恢复循环对已退役 session 无限重试 |

**分析：** #163051 Desktop 重设计追踪帖是当前 UI 稳定化工作的核心协调点。MCP 懒加载问题（#127942）是一个影响服务端资源效率的基础性缺陷。Kanban skill 崩溃（#144570）影响 SDLC 工作流。GPT-Live 集成（#168875）反映出用户对 ChatGPT 订阅语音功能的强烈需求。

---

## 5. Bug 与稳定性

### P1/P2 级 Bug（按优先级排序）

| 优先级 | Issue | 组件 | 概要 | 修复 PR？ |
|----------|-------|-----------|---------|---------|
| **P2** | [#127942](https://github.com/NousResearch/hermes-agent/issues/127942) | tools/mcp | MCP 懒加载失效 — 尽管配置了 lazy:true，服务器仍预启动 | — |
| **P2** | [#155582](https://github.com/NousResearch/hermes-agent/issues/155582) | gateway | 恢复循环对已退役 session 无限重试，日志暴增 | — |
| **P2** | [#168875](https://github.com/NousResearch/hermes-agent/issues/168875) | tools/tts | ChatGPT 订阅的 GPT-Live 追加被拒绝 | — |
| **P2** | [#139219](https://github.com/NousResearch/hermes-agent/issues/139219) | gateway/tools | `roster.json` 连接归属飘移；bot_peers 缺失导致工具层盲区 | — |
| **P2** | [#144570](https://github.com/NousResearch/hermes-agent/issues/144570) | gateway/cron | Kanban review 在缺少 sdlc-review bundle 时崩溃 worker | — |
| **P2** | [#158293](https://github.com/NousResearch/hermes-agent/issues/158293) | desktop | 远端客户端在新消息到达后乱序渲染历史回复 | — |
| **P2** | [#159217](https://github.com/NousResearch/hermes-agent/issues/159217) | cli | `--version` 和启动横幅显示过期的发布日期 | — |
| **P2** | [#151748](https://github.com/NousResearch/hermes-agent/issues/151748) | tools/mcp | 多路复用 gateway 为每个 profile 各自启动独立的 stdio server | — |
| **P2** | [#133596](https://github.com/NousResearch/hermes-agent/issues/133596) | agent/tools | 截图无大小上限，触发 Claude DirectSDK API 限额错误 | — |
| **P2** | [#168365](https://github.com/NousResearch/hermes-agent/issues/168365) | agent | Codex Responses 静默丢弃 `input_audio`（2026-12-14 已关闭） | — |
| **P2** | [#168349](https://github.com/NousResearch/hermes-agent/issues/168349) | desktop/gateway | 从 profile 侧边栏新建 session 时创建在默认 profile 中 | — |
| **P2** | [#169728](https://github.com/NousResearch/hermes-agent/issues/169728) | desktop/tools | Linux COSMIC 上 computer_use 激活 Orca 屏幕阅读器 | — |
| **P2** | [#169434](https://github.com/NousResearch/hermes-agent/issues/169434) | desktop | 压缩操作将用户消息重复插入为两条 | — |
| **P2** | [#169469](https://github.com/NousResearch/hermes-agent/issues/169469) | tts | TTS 停止请求存在时间窗口，语音无法及时中断 | — |
| **P2** | [#159239](https://github.com/NousResearch/hermes-agent/issues/159239) | gateway | 手动 /compress 阻塞其他 session 的 session.resume | — |

### 回归警报

**Issue [#163051](https://github.com/NousResearch/hermes-agent/issues/163051)** — Desktop 重设计追踪帖记录了自 2026-12-02 PR #152168 合并后引入的 **14 条 bug/UX 回归反馈**。活跃追踪状态表明稳定化工作仍在持续推进。

---

## 6. 功能需求与路线图信号

### 高关注度功能请求

| Issue | 作者 | 👍 | 概要 |
|-------|--------|-----|---------|
| [#149740](https://github.com/NousResearch/hermes-agent/issues/149740) | alexandre-leng | 0 | **官方 Firefox + Chrome 扩展**，Hermes 驱动用户真实浏览器，按站点授权权限 |
| [#154352](https://github.com/NousResearch/hermes-agent/issues/154352) | hiwinterhere | 0 | 自定义 OpenAI 兼容 providers 应声明每个模型的 reasoning-effort 上限 |
| [#146631](https://github.com/NousResearch/hermes-agent/issues/146631) | intellectronica | 2 | 在不使用 computer_use 时允许隐藏 Desktop Bot Screen 首屏 |
| [#169352](https://github.com/NousResearch/hermes-agent/issues/169352) | JRUHF77 | 0 | 允许用户配置语音回复长度上限（目前硬编码为 60 词） |

### 推进中的功能（Open PR）

- **SSH 机器定向**（[#169734](https://github.com/NousResearch/hermes-agent/pull/169734)）— Agent 可指定命名过的 SSH 机器
- **Budget 插件树状计数**（[#169744](https://github.com/NousResearch/hermes-agent/pull/169744)）— 子 agent 成本汇总至父限额
- **Keycloak OIDC + MCP 路由**（[#161084](https://github.com/NousResearch/hermes-agent/pull/161084)）— 多租户 RBAC MCP 服务器
- **研究报告导出**（[#169743](https://github.com/NousResearch/hermes-agent/pull/169743)）— Word/PDF 格式，内链可用

**路线图信号：** 浏览器扩展集成（#149740）与"agent 应能做我所能做之事"的产品理念一脉相承。语音个性化（回复长度上限）回应了伴随式/细分场景的定制需求。

---

## 7. 用户反馈摘要

### 痛点

| 领域 | Issue | 用户影响 |
|------|-------|-------------|
| **Desktop UX** | [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | 重设计后的回归问题影响日常工作流 |
| **MCP 懒加载** | [#127942](https://github.com/NousResearch/hermes-agent/issues/127942) | 资源浪费 — 服务器被不必要地预启动 |
| **Gateway 恢复** | [#155582](https://github.com/NousResearch/hermes-agent/issues/155582) | 日志暴增，session 不稳定 |
| **发布日期 Bug** | [#159217](https://github.com/NousResearch/hermes-agent/issues/159217) | 版本混淆 — 用户看到的发布日期有误 |
| **TTS 停止竞态** | [#169469](https://github.com/NousResearch/hermes-agent/issues/169469) | 用户取消后语音仍在继续 |
| **邮件回复主题** | [#143299](https://github.com/NousResearch/hermes-agent/issues/143299) | 邮件线程断裂 |

### 正向信号

- **Feature #169675**（Nous Portal 上线 GPT-Live）表明团队积极响应语音集成需求
- **研究报告导出改进**（#169743）直接解决文档生成质量问题
- **Desktop 崩溃韧性**（#169747）使 UI 在收到畸形消息时不产生灾难性故障

---

## 8. 积压关注

### 需要维护者关注的长期待回复 / 失活 Issue

| Issue | 存续时间 | 优先级 | 概要 | 最新活动 |
|-------|-----|------|---------|---------------|
| [#102850](https://github.com/NousResearch/hermes-agent/issues/102850) | 约 3.5 个月 | P3 | Desktop "此机器" 显示远端 backend 资源而非客户端资源 | 2026-12-14 |
| [#143299](https://github.com/NousResearch/hermes-agent/issues/143299) | 约 2 个月 | P2 | 邮件回复使用错误主题（取发送者的最新邮件而非被回复的邮件） | 2026-12-14 |
| [#148102](https://github.com/NousResearch/hermes-agent/issues/148102) | 约 6 周 | P2 | Webapp 聊天在启动 profile 范围内丢失 gateway attach | 2026-12-14 |
| [#144328](https://github.com/NousResearch/hermes-agent/issues/144328) | 约 7 周 | P2 | Catalog 获取在 gzip 编码响应时静默失败 | 2026-12-14 |
| [#59998](https://github.com/NousResearch/hermes-agent/issues/59998) | 约 5 个月 | P3 | `hermes update` 不验证已移除的依赖是否存在安全漏洞 | 2026-12-14 |

### 待 Review 的 PR

| PR | 存续时间 | 类别 | 概要 |
|----|-----|----------|---------|
| [#161084](https://github.com/NousResearch/hermes-agent/pull/161084) | 约 2 周 | Feature | Keycloak OIDC + MCP 凭证路由（企业级关键功能） |
| [#148077](https://github.com/NousResearch/hermes-agent/pull/148077) | 约 6 周 | Bug Fix | YAML 并发写入加锁 |
| [#152941](https://github.com/NousResearch/hermes-agent/pull/152941) | 约 5 周 | Docs/Fix | 分离式重启环境、profile 覆盖、telegram 日志 |

---

## 快速参考链接

| 资源 | 链接 |
|----------|-----|
| 代码仓库 | https://github.com/NousResearch/hermes-agent |
| 今日版本 | https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261214T070524Z-v1.0.3 |
| Issue 追踪 | https://github.com/NousResearch/hermes-agent/issues |
| PR 列表 | https://github.com/NousResearch/hermes-agent/pulls |
| Desktop 重设计追踪 | https://github.com/NousResearch/hermes-agent/issues/163051 |

---

*摘要数据来源：GitHub 活动数据 — 2026-12-14*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>The user wants me to translate the IronClaw Project Digest from English to Simplified Chinese. I need to:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates, project names, repository slugs, usernames, file paths as-is
4. Use natural technical Chinese register

Let me translate this carefully:

---

# IronClaw 项目日报 — 2026-12-14

---

## 1. 今日概览

IronClaw (nearai/ironclaw) 今日开发活动较为沉寂，**合并代码量为零**，**无新版本发布**。然而，项目收到了**三份安全专项漏洞报告**，均来自同一贡献者 Tardfyou，均指向同一提交 `b0b999d9`。三份报告均为**授权与输入验证漏洞**（CWE-636、CWE-862、CWE-863），可能影响生产环境部署。目前这些问题均处于开放状态且尚无评论，等待维护者进行分类。三份 issue 均无 PR 活动，可能意味着周末效应或节前的代码冻结期。

---

## 2. 版本发布

**今日无新版本发布。** 项目在本周期内暂无最新版本 tag。建议用户继续使用当前可用版本，或从源码构建。

---

## 3. 项目进展

| 指标 | 数量 |
|---|---|
| 合并/关闭的 PR | 0 |
| 关闭的 Issue | 0 |
| 推送的提交 | 0 |

**今日无合并的 Pull Request。** 这打破了每日小额修复的典型模式，表明维护者可能减少了参与，或者正处于有意

的稳定期。今日无任何功能推进或缺陷修复。

---

## 4. 社区热点

今日所有活跃 issue 都有一个共同主题：**授权绕过与安全配置缺陷**。三份报告均由同一贡献者提交，并指向相同的提交，表明可能正在进行系统性的安全审计。

| Issue | 标题 | 作者 | CWE | 链接 |
|---|---|---|---|---|
| #8181 | shell_core.rs 中单引号反斜杠转义不匹配 | Tardfyou | CWE-636, CWE-863 | [查看 Issue](https://github.com/nearai/ironclaw/issues/8181) |
| #8180 | global_auto_approve 覆盖 ApprovalPolicy 和 OrgPolicyConstraints | Tardfyou | CWE-636, CWE-863 | [查看 Issue](https://github.com/nearai/ironclaw/issues/8180) |
| #8179 | builtin.trace_commons.onboard 绕过审批门控 | Tardfyou | CWE-862 | [查看 Issue](https://github.com/nearai/ironclaw/issues/8179) |

**核心问题：** 这些报告共同表明 IronClaw 的审批和执行沙箱机制存在多层防御缺口。在多租户或企业环境中部署 IronClaw 时，可能面临策略执行失效的风险。

---

## 5. 缺陷与稳定性

今日报告了三

个安全级别缺陷，均为授权绕过性质，**严重程度为高**：

| 严重程度 | Issue | 描述 | 受影响文件 | 是否有修复 PR？ |
|---|---|---|---|---|
| 🔴 高 | #8181 | Shell 引号处理在单引号内错误处理反斜杠，违反 POSIX 语义 | `shell_core.rs:306-314,418,448` | 无 |
| 🔴 高 | #8180 | `global_auto_approve` 默认为 `true`，绕过 `ApprovalPolicy` 和 `OrgPolicyConstraints` | `auto_approve.rs:43,96-102`, `profile_gate.rs:391-399` | 无 |
| 🔴 高 | #8179 | `builtin.trace_commons.onboard` 整个绕过审批门控 | `builtin_capability_policy.toml:50-60`, `trace_commons.rs:81-109,516-563` | 无 |

**稳定性说明：** 今日无崩溃报告或回归缺陷。然而，这三个未修复的安全问题若被利用将对生产稳定性构成风险。维护者尚未确认这些问题（每个 issue 0 条评论）。

---

## 6. 功能需求与路线图信号

**今日无功能请求。** 项目活动流完全被安全缺陷报告占据，没有关于功能增强或用户面改进的信号。这可能表明社区当前专注于强化现有代码库，而非扩展功能。

---

## 7. 用户反馈摘要

今日用户反馈仅以**安全漏洞披露**形式出现，来自贡献者 Tardfyou：

- **痛点 1 — 授权绕过风险：** IronClaw 审批系统的多个层级可被配置默认值或豁免列表绕过，暴露出强化执

行机制的必要性。
- **痛点 2 — Shell 解析正确性：** Shell 执行模块偏离 POSIX 行为，可能导致意外命令执行或注入漏洞。
- **满意度指标：** 这些问题目前零评论，表明**尚无社区讨论或验证**，但详细的 CWE 标签和代码引用意味着报告质量专业。

**今日无积极用户反馈、功能赞誉或用例分享。**

---

## 8. 待办事项监控

这三个问题**均为新提交（创建和更新时间均为 2026-12-14）**，暂不符合待办标准。但其**无评论、未分配状态**值得注意：

| Issue | 持续时间 | 状态 | 优先级信号 |
|---|---|---|---|
| #8181 | < 1 天 | 开放，0 条评论 | 🔴 高（安全） |
| #8180 | < 1 天 | 开放，0 条评论 | 🔴 高（安全） |
| #8179 | < 1 天 | 开放，0 条评论 | 🔴 高（安全） |

**需要维护者处理：** 这三个安全问题均涉及关键授权缺陷，需要立即进行分类、CVSS 评分和补丁开发。今日无 PR 活动意味着当前代码库没有开发者投入。

---

*日报结束 — 2026-12-14 为 nearai/ironclaw 生成*
</think>


# IronClaw 项目日报 — 2026-12-14

---

## 1. 今日概览

IronClaw (nearai/ironclaw) 今日开发活动较为沉寂，**合并代码量为零**，**无新版本发布**。然而，项目收到了**三份安全专项漏洞报告**，均来自同一贡献者 Tardfyou，均指向同一提交 `b0b999d9`。三份报告均为**授权与输入验证漏洞**（CWE-636、CWE-862、CWE-863），可能影响生产环境部署。目前这些问题均处于开放状态且尚无评论，等待维护者进行分类。三份 issue 均无 PR 活动，可能意味着周末效应或节前的代码冻结期。

---

## 2. 版本发布

**今日无新版本发布。** 项目在本周期内暂无最新版本 tag。建议用户继续使用当前可用版本，或从源码构建。

---

## 3. 项目进展

| 指标 | 数量 |
|---|---|
| 合并/关闭的 PR | 0 |
| 关闭的 Issue | 0 |
| 推送的提交 | 0 |

**今日无合并的 Pull Request。** 这打破了每日小额修复的典型模式，表明维护者可能减少了参与，或者正处于有意的稳定期。今日无任何功能推进或缺陷修复落地。

---

## 4. 社区热点

今日所有活跃 issue 都有一个共同主题：**授权绕过与安全配置缺陷**。三份报告均由同一贡献者提交，并指向相同的提交，表明可能正在进行系统性的安全审计。

| Issue | 标题 | 作者 | CWE | 链接 |
|---|---|---|---|---|
| #8181 | shell_core.rs 中单引号反斜杠转义不匹配 | Tardfyou | CWE-636, CWE-863 | [查看 Issue](https://github.com/nearai/ironclaw/issues/8181) |
| #8180 | global_auto_approve 覆盖 ApprovalPolicy 与 OrgPolicyConstraints | Tardfyou | CWE-636, CWE-863 | [查看 Issue](https://github.com/nearai/ironclaw/issues/8180) |
| #8179 | builtin.trace_commons.onboard 从审批门控中豁免 | Tardfyou | CWE-862 | [查看 Issue](https://github.com/nearai/ironclaw/issues/8179) |

**核心诉求：** 这些报告共同表明 IronClaw 的审批和执行沙箱机制在纵深防御设计上存在缺口。在多租户或企业环境中部署 IronClaw 时，可能面临策略执行失效的风险。

---

## 5. 缺陷与稳定性

今日报告了三个安全级别缺陷，均为授权绕过性质，**严重程度为高**：

| 严重程度 | Issue | 描述 | 受影响文件 | 是否有修复 PR？ |
|---|---|---|---|---|
| 🔴 高 | #8181 | Shell 引号处理在单引号内错误处理反斜杠，违反 POSIX 语义 | `shell_core.rs:306-314,418,448` | 无 |
| 🔴 高 | #8180 | `global_auto_approve` 默认为 `true`，绕过 `ApprovalPolicy` 和 `OrgPolicyConstraints` | `auto_approve.rs:43,96-102`, `profile_gate.rs:391-399` | 无 |
| 🔴 高 | #8179 | `builtin.trace_commons.onboard` 整体豁免于审批门控之外 | `builtin_capability_policy.toml:50-60`, `trace_commons.rs:81-109,516-563` | 无 |

**稳定性说明：** 今日无崩溃报告或回归缺陷。然而，这三个未修复的安全问题若被利用将对生产稳定性构成风险。维护者尚未对这些报告作出回应（每个 issue 0 条评论）。

---

## 6. 功能需求与路线图信号

**今日无功能请求。** 项目活动流完全被安全缺陷报告占据，未见关于功能增强或用户面改进的信号。这可能表明社区当前专注于强化现有代码库，而非扩展功能边界。

---

## 7. 用户反馈摘要

今日用户反馈仅以**安全漏洞披露**形式出现，来自贡献者 Tardfyou：

- **痛点一：授权绕过风险。** IronClaw 审批系统的多个层级可被配置默认值或豁免列表绕过，提示其策略执行机制需要更健壮的防御设计。
- **痛点二：Shell 解析正确性。** Shell 执行模块偏离 POSIX 行为，可能导致意外命令执行或注入漏洞。
- **满意度指标：** 零评论状态表明**尚无社区讨论或验证**，但详细的 CWE 标签和代码引用意味着报告质量专业、可靠。

**今日无积极用户反馈、功能赞誉或用例分享。**

---

## 8. 待办事项监控

上述三个问题**均为新提交（创建和更新时间均为 2026-12-14）**，尚不构成积压项。但其**零评论、未认领状态**值得警惕：

| Issue | 持续时间 | 状态 | 优先级信号 |
|---|---|---|---|
| #8181 | < 1 天 | 开放，0 条评论 | 🔴 高（安全） |
| #8180 | < 1 天 | 开放，0 条评论 | 🔴 高（安全） |
| #8179 | < 1 天 | 开放，0 条评论 | 🔴 高（安全） |

**维护者行动建议：** 三个安全漏洞均指向关键授权缺陷，建议立即进行分类确认、CVSS 评分和补丁开发。今日无 PR 活动意味着当前代码库没有开发者带宽投入。

---

*日报终 — 2026-12-14 为 nearai/ironclaw 生成*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to translate the entire content while preserving the Markdown structure, tables, formatting, and technical terms. Let me translate this carefully.
</think>


# QwenPaw 项目日报 — 2026年12月14日

## 1. 今日概览

QwenPaw (agentscope-ai/QwenPaw) 在2026年12月14日表现出**高开发活跃度**，过去24小时内有34个 issue 和32个 PR 获得更新。其中 issue 有24个处于开放/活跃状态，10个已关闭；PR 方面26个开放，6个已合并/关闭。**今日无新版本发布**，但 PR #9262 更新了 v2.3.1 的发布说明，暗示该版本可能即将发布或刚刚完成。当前项目处于活跃的 bug 修复期，多个安全相关问题和桌面端回归问题正在审查中，同时内存、重排序和会话存储插件等功能开发也在持续推进。社区活跃度较高，多个讨论帖积累了较多评论，表明问题排查和功能讨论正在进行。

---

## 2. 版本发布

**今日无新版本发布。**

PR [#9262](https://github.com/agentscope-ai/QwenPaw/pull/9262) 完成了 v2.3.1 的发布说明更新，暗示该版本可能即将发布或刚刚完成。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 标题 | 规模 | 备注 |
|----|------|------|------|
| [#9262](https://github.com/agentscope-ai/QwenPaw/pull/9262) | chore: update the release notes for v2.3.1 | S | 发布准备工作 |
| [#9263](https://github.com/agentscope-ai/QwenPaw/pull/9263) | fix(agents): keep a session usable after a persisted hint block breaks Msg validation | M | 修复 #9257 |
| [#9261](https://github.com/agentscope-ai/QwenPaw/pull/9261) | fix(console): load the memory model picker once per open | S | 修复 #9256 |
| [#9258](https://github.com/agentscope-ai/QwenPaw/issues/9258) | [Bug][Console] v2.3.1-beta.3 composer keeps submitted text until response arrives | — | 已关闭（回归自 #9033） |

### 正在审查的活跃 PR

| PR | 标题 | 规模 | 领域 |
|----|------|------|------|
| [#8804](https://github.com/agentscope-ai/QwenPaw/pull/8804) | perf(startup): speed up the first chat reply after launch | L | 性能 |
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) | feat(memory): support PowerContext prepared context and Artifact APIs | XXXL | 内存系统 |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | feat(memory): add reranker model center with service test, multi-query precision history | XXXL | 内存检索 |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | feat(chats): support pluggable session storage | XXL | 架构 |
| [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) | fix(channels): scope channel config reloads and relax runtime SHA checks | XXXL | 频道稳定性 |
| [#9228](https://github.com/agentscope-ai/QwenPaw/pull/9228) | fix(channels): avoid duplicate Date on WebSocket upgrades | S | WebSocket 可靠性 |
| [#8467](https://github.com/agentscope-ai/QwenPaw/pull/8467) | chore(deps): bumping version of agentscope to 2.0.11 | M | 依赖更新 |
| [#8786](https://github.com/agentscope-ai/QwenPaw/pull/8786) | chore(deps): bump reme-ai to 0.4.2.3 | XS | 依赖更新 |

**关键进展：**
- **会话稳定性**：迭代上限后 Msg 验证失败导致的会话损坏问题已通过 #9263 修复
- **内存选择器**：修复了模型选择器中的无限轮询循环 (#9261)
- **大型功能推进中**：重排序模型中心、可插拔会话存储和 PowerContext API 支持均处于积极审查中

---

## 4. 社区热点话题

### 评论最多的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 状态 |
|-------|------|--------|------|
| [#7660](https://github.com/agentscope-ai/QwenPaw/issues/7660) | Installation failed | 4 | 已关闭 |
| [#4182](https://github.com/agentscope-ai/QwenPaw/issues/4182) | Desktop: cannot set default agent | 3 | 已关闭 |
| [#8560](https://github.com/agentscope-ai/QwenPaw/issues/8560) | Desktop window forced always-on-top in 2.3.0-beta.2 | 3 | 已关闭 |
| [#6775](https://github.com/agentscope-ai/QwenPaw/issues/6775) | Malware Bytes found Trojan Loader (false positive) | 3 | 已关闭 |
| [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) | StreamIdleTimeoutError terminates turn without retry | 3 | 开放 |
| [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) | QQ channel: attachment download silent failure | 3 | 开放 |
| [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) | ValidationError on input_tokens/output_tokens when usage fields null | 3 | 开放 |
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | Workspace startup fails if transcript_catalog.db has orphan rows | 3 | 开放 |
| [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) | Make scroll continuation-summary model configurable | 3 | 开放 |

### 热点话题分析

1. **安装与配置障碍**：Issue #7660（安装失败）积累了4条评论，说明新用户在入门阶段仍面临摩擦。桌面端代理选择问题（#4182）表明配置流程较为复杂。

2. **高负载下的可靠性**：流式空闲超时（#9125）和会话持久化问题（#9215、#9257）表明系统在长会话和流式响应边界情况下存在不足。

3. **功能定制需求**：可配置摘要模型请求（#9231）获得3条评论，表明用户希望对内存摘要行为拥有更多控制权。

4. **误报引发的安全担忧**：Issue #6775（杀毒软件误报）凸显了打包的 Python 应用被杀毒软件启发式算法标记的持续挑战。

---

## 5. Bug 与稳定性

### 严重 Bug（按严重程度排序）

| 严重程度 | Issue | 标题 | 修复 PR？ |
|----------|-------|------|-----------|
| 🔴 严重 | [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) | 四个安全设置无效：cron 任务绕过治理、denied_tools、agent.json security、policy.yaml 失效 | 无 |
| 🔴 严重 | [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) | Tool Guard 和治理规则失效：HIGH 级别结果被覆盖、自定义规则遗漏 append_file | 无 |
| 🔴 严重 | [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) | 100次迭代上限后会话永久卡住：UNNOWN_AGENT_ERROR | **#9263 已合并** |
| 🔴 高 | [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) | StreamIdleTimeoutError 在部分输出后终止回合，无重试 | 无 |
| 🔴 高 | [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) | QQ 频道：附件下载静默失败（零日志） | 无 |
| 🔴 高 | [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) | agent2api provider 的 usage 字段为 null 时抛出 ValidationError | 无 |
| 🟡 中等 | [#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195) | IterationGate 在迭代限制处跳过最终摘要 | 无 |
| 🟡 中等 | [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) | SiliconFlow provider 拒绝官方 pk- API 密钥（硬编码为 sk-） | 无 |
| 🟡 中等 | [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) | 桌面端 composer 回归：发送后保留已提交文本 | **#9260 开放中** |
| 🟡 中等 | [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | 内存模型选择器每约100ms 循环调用 /api/models | **#9261 已合并** |
| 🟢 低 | [#9255](https://github.com/agentscope-ai/QwenPaw/issues/9255) | Windows AppContainer 沙箱：NUL 设备和命名管道导致错误 | **#9255 开放中** |
| 🟢 低 | [#9254](https://github.com/agentscope-ai/QwenPaw/issues/9254) | 中文 Windows 上 CheckNetIsolation 输出未使用 ANSI 代码页解码 | **#9254 开放中** |

**关键稳定性问题：**
- **安全治理绕过**（#9243、#9244）是首要关注点——多个安全控制静默失效
- QQ 频道（#9172）中的**静默失败**导致用户体验差，缺乏诊断信息
- 迭代限制后的**会话损坏**问题已通过 #9263 修复

---

## 6. 功能请求与路线图信号

### 值得注意的功能请求

| Issue | 标题 | 组件 | 评论数 |
|-------|------|------|--------|
| [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) | Make scroll continuation-summary model configurable | Memory | 3 |
| [#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236) | Offline image edit tool (resize, crop, rotate, convert, compress) | Workspace | 2 |
| [#4086](https://github.com/agentscope-ai/QwenPaw/issues/4086) | Scheduled automatic backups | Backup | 2 |

### 正在审查的功能 PR

| PR | 标题 | 规模 | 影响 |
|----|------|------|------|
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) | Support PowerContext prepared context and Artifact APIs | XXXL | 重大内存升级 |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | Add reranker model center with multi-query verification | XXXL | 检索精度 |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | Support pluggable session storage | XXL | 架构可扩展性 |

**预测下一版本重点：**
1. 内存系统升级（PowerContext + 重排序）可能面向 v2.4.0
2. 可插拔会话存储（#9154）是一项重大架构变更
3. 桌面端回归修复很可能触发 v2.3.1 补丁版本发布

---

## 7. 用户反馈摘要

### 痛点

| 类别 | 证据 | 影响 |
|------|------|------|
| **更新性能** | [#6380](https://github.com/agentscope-ai/QwenPaw/issues/6380)：HDD 用户反映更新耗时约1.5小时 | 高——更新期间阻塞使用 |
| **安装障碍** | [#7660](https://github.com/agentscope-ai/QwenPaw/issues/7660)：安装失败 | 高——阻塞入门流程 |
| **桌面可靠性** | [#8560](https://github.com/agentscope-ai/QwenPaw/issues/8560)：置顶窗口破坏全屏应用；[#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831)：macOS 上检测不到 FFmpeg | 中——影响日常桌面使用 |
| **静默失败** | [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172)：QQ 附件失败但零日志 | 高——用户信任受损，无调试路径 |
| **安全误报** | [#6775](https://github.com/agentscope-ai/QwenPaw/issues/6775)：AV 误报为恶意软件 | 中——用户因恐惧而卸载 |

### 正面信号

- 用户在问题中表达感谢（#6775 中写道"PS: I love your work"）
- 社区参与活跃，问题排查帖有4条评论
- 多位首次贡献者提交 PR（#9254、#9255）

---

## 8. 待办事项关注

### 长期未响应的重要 Issue

| Issue | 标题 | 存在时间 | 状态 | 关注原因 |
|-------|------|----------|------|----------|
| [#4086](https://github.com/agentscope-ai/QwenPaw/issues/4086) | Scheduled automatic backups | 7个月以上 | 已关闭 | 功能请求，无实施时间表 |
| [#4182](https://github.com/agentscope-ai/QwenPaw/issues/4182) | Desktop cannot set default agent | 7个月以上 | 已关闭 | 变通方案不明确；可能仍未修复 |
| [#6380](https://github.com/agentscope-ai/QwenPaw/issues/6380) | Update process HDD-unfriendly | 5个月 | 已关闭 | 无增量更新具体计划 |
| [#6775](https://github.com/agentscope-ai/QwenPaw/issues/6775) | AV false positive concern | 4个月以上 | 已关闭 | 需要与用户沟通签名/代码签名事宜 |

### 需要维护者关注的 PR

| PR | 标题 | 存在时间 | 状态 | 备注 |
|----|------|----------|------|------|
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) | PowerContext prepared context and Artifact APIs | 约2个月 | 审查中 | XXXL 规模，范围很大 |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | Reranker model center | 约2个月 | 审查中 | XXXL 规模，阻塞内存精度改进 |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | Pluggable session storage | 约1周 | 审查中 | XXL 规模，架构变更 |

### 急需关注

| Issue | 标题 | 严重程度 | 原因 |
|-------|------|----------|------|
| [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) | 安全设置绕过 | 🔴 严重 | 四项安全控制失效 |
| [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) | 治理规则失效 | 🔴 严重 | Tool Guard 未阻止危险操作 |
| [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) | 流式超时无重试 | 🔴 高 | 长输出存在数据丢失风险 |

---

## 综合评估

| 指标 | 状态 |
|------|------|
| **活跃度** | ✅ 高（34个 issue，32个 PR 更新） |
| **发布节奏** | ⚠️ 今日无发布；v2.3.1 即将发布 |
| **Bug 修复** | ✅ 良好（6个 PR 关闭，关键会话修复已合并） |
| **安全态势** | 🔴 令人担忧（两个严重安全绕过问题开放中） |
| **功能开发** | ✅ 活跃（3个主要功能正在审查） |
| **社区参与** | ✅ 健康（多评论讨论帖，首次贡献者） |

**建议监控：** 安全问题 #9243 和 #9244 需要维护者立即响应。#9172 中的静默失败模式表明错误处理框架存在系统性日志缺口，应予解决。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:

1. Translate all the text content to Simplified Chinese
2. Keep all Markdown structure intact (headings, tables, lists, etc.)
3. Preserve URLs, numbers, dates, code references, issue/PR numbers, version tags
4. Use natural technical Chinese appropriate for a developer newsletter
5. Output ONLY the translation, no preamble or explanation

Let me carefully translate this report section by section.
</think>


# ZeroClaw 项目动态 — 2026年12月14日

---

## 1. 今日概览

2026年12月14日，ZeroClaw 保持高强度开发节奏，过去24小时内共有 **31个 issue 和 50个 PR** 有所更新。项目正稳步迈向 v1.0.0，[路线图追踪 issue (#12712)](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) 持续活跃，多项架构重构工作也在推进中。刚刚发布的 **v0.9.1** 带来了大量新能力（533次提交、77位贡献者），但围绕 emergency-stop 强制执行和凭证处理的安全问题仍未解决，社区对此关注度较高。

---

## 2. 版本发布

### ✅ v0.9.1 今日发布

**亮点：**
- **ZeroCode 转向控制** — Agent 现在可以动态引导对话流程
- **Telegram 群组信任机制** — 增强的群聊支持，含信任指标
- **8个新的模型和网页搜索 provider** — 扩展 provider 生态
- **533次提交，来自77位贡献者** — 迄今最大规模的发布周期
- **安全修复：** 修补了 [GHSA-c465-588p-7gpc](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-c465-588p-7gpc)（shell 路径检查漏洞）

**迁移说明：** 无破坏性变更。从 v0.9.0 升级的用户请查阅[更新日志](https://github.com/zeroclaw-labs/zeroclaw/releases/tag/v0.9.1)了解新 provider 配置方式。

---

## 3. 项目进展

### 已合并/关闭的 PR（1个）

| PR | 描述 | 风险 |
|----|------|------|
| [#13286](https://github.com/zeroclaw-labs/zeroclaw/pull/13286) | 将设备 OIDC 授权绑定到 provider 实例 | 🔴 高 |

**分析：** 这条安全相关的 OIDC 授权绑定 PR（规模：XL）完成了审查流程，标志着 daemon 持有设备刷新工作的第5个里程碑。当 provider 绑定发生变化时，现在可以安全地废弃旧授权。

### 推进中的重要 PR

| PR | 描述 | 规模 |
|----|------|------|
| [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336) | V4 agent 在对话轮次间切换模型 | XL |
| [#13317](https://github.com/zeroclaw-labs/zeroclaw/pull/13317) | 修复内存问题：自动保存的输入不占用召回槽位 | M |
| [#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121) | 将消息文本合并到外发媒体的 caption 中（Telegram/WhatsApp） | L |
| [#13362](https://github.com/zeroclaw-labs/zeroclaw/pull/13362) | 播报 listener 实际服务的协议（TLS 修复） | XS |
| [#13363](https://github.com/zeroclaw-labs/zeroclaw/pull/13363) | 探测模型 provider 时传递别名 URI | XS |
| [#13366](https://github.com/zeroclaw-labs/zeroclaw/pull/13366) | 正确使用配置的 Bedrock timeout_secs | S |
| [#13365](https://github.com/zeroclaw-labs/zeroclaw/pull/13365) | 正确使用配置的 Azure OpenAI timeout_secs | S |
| [#13359](https://github.com/zeroclaw-labs/zeroclaw/pull/13359) | 投递通道离线期间发送的 Nostr 私信 | L |

---

## 4. 社区热点

### 评论最多的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 话题 |
|-------|------|--------|------|
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | 仅写入的 WebUI 凭证管理 | 8 | 🔐 安全/身份 |
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | v1.0.0 路线图追踪 | 8 | 📋 规划 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | 将 zeroclaw-runtime 拆分为更小的 crate | 7 | 🏗️ 架构 |
| [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) | Emergency stop 仅限 CLI | 7 | ⚠️ 安全/严重 |
| [#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505) | 追踪替换 unmaintained 的 chrono/chrono-tz | 6 | 📦 依赖 |
| [#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447) | 带作用域凭证的 Wazuh 调查工具 | 6 | 🔍 SIEM 集成 |
| [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) | RFC：全面强制执行 emergency-stop | 5 | ⚠️ 安全 |

**需求分析：**

1. **凭证管理 (#12373)：** 社区正在推动建立正式的只写凭证系统，支持作用域 secret 引用——这表明生产环境部署需要更严格的 secret 管理规范。

2. **架构现代化 (#12697)：** 拆分单体 `zeroclaw-runtime` crate 反映出对更好可维护性的需求，以及对细粒度依赖管理的期望。

3. **依赖健康度 (#12505)：** 主动追踪 RUSTSEC-2026-0543（chrono）和 RUSTSEC-2026-0555（chrono-tz）表明团队正在主动处理无人维护的 Rust 依赖问题。

4. **SIEM 集成 (#12447)：** Wazuh 功能请求（含作用域凭证）表明企业用户希望 ZeroClaw 充当安全运营平台，而非仅仅是一个 Agent 工具。

---

## 5. Bug 与稳定性

### 严重程度 S1 — 阻断工作流

| Issue | 标题 | 状态 |
|-------|------|------|
| [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | MCP stdio 服务器继承整个 daemon 环境，包含 API 密钥 | 🔴 开放 |
| [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) | Cross-Platform Build 重试时会丢弃已成功构建的同层 target 产物 | 🔴 开放 |

**关键安全问题 (#12143)：** MCP stdio 服务器接收到完整的 daemon 环境变量，包括 `ZEROCLAW_*` provider 覆盖变量、channel token 和审计签名密钥。而其他所有 spawner 都会清空环境并转发白名单。**尚未提交修复 PR。**

### 严重程度 S2 — 功能降级

| Issue | 标题 | 修复 PR |
|-------|------|---------|
| [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) | OTP gated_actions、emergency-stop、domain-block、forbidden_commands 均不生效 | — |
| [#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332) | Stable 在 notes 输出缺失时仍发布仅验证版本 | — |
| [#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) | 并行 delegate worker 在 channel turn 超时后继续运行 | — |
| [#13319](https://github.com/zeroclaw-labs/zeroclaw/issues/13319) | OTel LLM 指标包含高基数 per-call 属性 | — |
| [#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) | Forgejo Git channel 静默丢弃 PR 评论中的 @mention | — |
| [#13182](https://github.com/zeroclaw-labs/zeroclaw/issues/13182) | 自动保存的 CLI 输入在召回限制为1时替换匹配的记忆 | — |

### 回归风险提示

**Issue [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331)：** 四个有文档记录的安全控制机制（OTP gated_actions、emergency-stop tool-freeze、domain-block、forbidden_commands）已失效。考虑到 [emergency-stop RFC (#9802)](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) 的工作正在进行，此问题尤为令人担忧。

---

## 6. 功能请求与路线图信号

### v0.9.2 高影响力候选功能

| Issue | 标题 | 投票 | 优先级 |
|-------|------|------|--------|
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | 在 V4 v0.9.2 中切换 agent 模型并实时更新设置 | 0 👍 | P1（进行中） |
| [#13287](https://github.com/zeroclaw-labs/zeroclaw/issues/13287) | 可选：掩盖 provider 请求中的个人身份号码 | 0 👍 | 增强 |
| [#12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891) | 按 agent 选择关闭自动记忆召回 | 1 👍 | 功能 |
| [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) | image_gen 的 OpenAI 兼容图像端点 | 0 👍 | 增强 |
| [#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345) | SOP cron 触发器的可选 IANA 时区 | 0 👍 | 功能 |

**预测：** 基于 PR [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336) 已针对 v0.9.2，**实时模型切换**已确认进入下一版本。随着企业采用率增长，隐私相关功能（#13287 个人身份号码掩盖）正在获得更多关注。

### 架构路线图指标

- **ZeroCode 转向控制**（v0.9.1 已发布）预示更深层次的 Agent 自主能力
- **Wazuh 集成 (#12447)** 表明对企业 SIEM 用例的投入
- **多 provider 扩展**（v0.9.1 新增8个 provider）证实了 provider 多样化战略

---

## 7. 用户反馈摘要

### 从 Issue 中识别出的痛点

| 主题 | 证据 | 严重程度 |
|------|------|----------|
| **记忆召回干扰** | [#13182](https://github.com/zeroclaw-labs/zeroclaw/issues/13182)：自动保存的输入占用召回槽位 | S2 |
| **Provider 配置缺陷** | [#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361)：自定义 URI anthropic 别名在模型刷新时失败 | Bug |
| **Channel 可靠性** | [#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305)：Forgejo @mention 被静默丢弃 | S2 |
| **构建工具问题** | [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333)：Cross-Platform Build 重试逻辑有缺陷 | S1 |
| **发布自动化缺陷** | [#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332)：发布了仅验证版本 | S2 |

### 积极信号

- **v0.9.1 发布质量：** 一个周期内533次提交和77位贡献者表明社区健康度良好
- **安全投入：** 主动的 OIDC 授权绑定（#13286）和 emergency-stop 工作表明安全意识成熟
- **Provider 对等性：** Bedrock 和 Azure OpenAI 超时配置修复（#13366、#13365）表明团队关注云 provider 细节

---

## 8. 积压关注清单

### 需要维护者关注的问题

| Issue | 标题 | 存在时间 | 状态 | 关注点 |
|-------|------|----------|------|--------|
| [#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) | Emergency stop 仅限 CLI 状态文件 | 141 天 | 开放，高风险 | 自2026年7月起的安全缺口 |
| [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) | RFC：全面强制执行 emergency-stop | 130 天 | 阻塞中 | 与 #9390 相关 |
| [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | MCP 向第三方代码泄露凭证 | 45 天 | S1 | 尚未提交修复 PR |
| [#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505) | chrono/chrono-tz 替换 | 28 天 | 追踪中 | RUSTSEC  advisory 待处理 |
| [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) | 安全控制不生效 | 1 天 | S2 | 新发但关键 |

### 需要评审的长期未合并 PR

| PR | 标题 | 存在时间 | 状态 |
|----|------|----------|------|
| [#11187](https://github.com/zeroclaw-labs/zeroclaw/pull/11187) | 在应用层构建 DefaultCapabilities | 80 天 | 需要作者行动 |
| [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) | 添加持久化 session prompt 附件 | 110 天 | 积极开发中 |
| [#11999](https://github.com/zeroclaw-labs/zeroclaw/pull/11999) | Dependabot: bump actions-all group | 53 天 | 需要维护者评审 |

---

## 汇总表

| 指标 | 数值 |
|------|------|
| 活跃 Issue（24h） | 31 |
| 活跃 PR（24h） | 50 |
| 新版本 | v0.9.1 ✅ |
| S1 Bug | 2 🔴 |
| S2 Bug | 6 🟡 |
| 开放的安全问题 | 4 |
| 贡献者数量（本次发布） | 77 |

---

*数据来源：ZeroClaw 仓库 • [github.com/zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*