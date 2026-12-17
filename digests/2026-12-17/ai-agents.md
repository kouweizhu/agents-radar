# OpenClaw 生态日报 2026-12-17

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-17 02:44 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate an English technical report about OpenClaw project into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code spans, etc. verbatim
4. Keep project names, usernames, version tags, etc. in original form
5. Use natural technical Chinese - not literal word-for-word

Let me translate section by section:

---

# OpenClaw 项目动态 — 2026-12-17

## 1. 今日概览

OpenClaw 保持高活跃度，过去 24 小时内有 500 个 Issue 和 500 个 Pull Request 更新，开/闭状态大致各占一半。项目发布了两个版本——**v2026.12.15-beta.2** 和 **v2026.12.13**——改进了投递重试行为和定时任务结果回传功能。社区在稳定性（内存约束、崩溃循环）、平台特定问题（macOS、Windows、ARM64）和用户体验优化（无痕草稿、命令拒绝备注）方面表现活跃。仍有 4 个 P0/P1 问题待解决，可能影响发布就绪状态，且已有多个修复 PR 正在审核中。

---

## 2. 版本发布

### v2026.12.15-beta.2
**投递与调度改进**

- **投递重试协调**：当投递检查仍在重试中时，OpenClaw 现在会等待重试结果返回，而不是发送重复的回复。感谢 @etzelm。（Issue #201525）
- **命名会话中的定时任务**：在命名会话中运行的定时任务，现在会将结果和失败告警发送回创建该任务的原始会话。

### v2026.12.13
**完整发布 — 162 次提交 · 121 个 Pull Request · 49 位贡献者**


- 发布说明和变更日志可通过官方文档获取双语版本。
- 表明本周期社区的跨功能贡献显著。

---

## 3. 项目进展

### 已合并/关闭的活跃项（过去 24 小时）

| PR | 描述 | 影响 |
|----|------|------|
| [#225502](https://github.com/openclaw/openclaw/pull/225502) | **improve(ci):** 加快时间元数据收集 | CI 效率 |
| [#225497](https://github.com/openclaw/openclaw/pull/225497) | **refactor(agents):** 简化 CLI 运行准备测试 | 测试可维护性 |
| [#225467](https://github.com/openclaw/openclaw/pull/225467) | **refactor(codex):** 重用线程生命周期测试设置 | 测试可维护性 |
| [#223426](https://github.com/openclaw/openclaw/pull/223426) | **fix(release):** 在仅构建发布中跳过未使用的验证器资源 | 构建性能 |

### 正在推进功能/修复的活跃开放 PR

| PR | 描述 | 状态 | 风险 |
|----|------|------|------|
| [#225417](https://github.com/openclaw/openclaw/pull/225417) | **fix(harness):** 在 Codex/Copilot 中保留 `yieldExecWakeArmed` 和 `yieldMessageWaitRegistered` | 开放中，规模 S | — |
| [#225501](https://github.com/openclaw/openclaw/pull/225501) | **feat(qa):** 为已settled的worker交接添加Chaos Claw覆盖 | 开放中，规模 XL | — |
| [#225267](https://github.com/openclaw/openclaw/pull/225267) | **fix(cli):** 允许owner无admin权限运行/编辑自动化任务 | 等待作者 | 兼容性 |
| [#225499](https://github.com/openclaw/openclaw/pull/225499) | **perf(workers):** 避免重复序列化待上传的skill | 开放中，规模 S | — |
| [#225488](https://github.com/openclaw/openclaw/pull/225488) | **fix(amazon-bedrock-mantle):** 在5.5行保持Claude 5.5的价格 | 等待审核 | — |
| [#225377](https://github.com/openclaw/openclaw/pull/225377) | **fix:** 让定时自动化在同一步发布并获取结果 | 等待审核 | — |
| [#225429](https://github.com/openclaw/openclaw/pull/225429) | **feat:** 在保存的SSH机器上运行命令，在聊天中显示名称 | 等待审核 | 安全性敏感 |
| [#225505](https://github.com/openclaw/openclaw/pull/225505) | **fix:** 在运行中的聊天中应用指令变更而不丢失prompt缓存 | 开放中，规模 XL | 会话状态 |
| [#225450](https://github.com/openclaw/openclaw/pull/225450) | **feat:** 在批准/拒绝命令时添加备注 | 等待审核 | 安全性敏感 |

---

## 4. 社区热点话题

### 评论数最多的Issue

| Issue | 标题 | 评论数 | 优先级 | 关键主题 |
|-------|------|--------|--------|----------|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) | Gateway state DB WAL auto-checkpoint never completes | 47 | P2 | **数据完整性 / 稳定性** |
| [#191944](https://github.com/openclaw/openclaw/issues/191944) | Gateway stop/stop --force fail on macOS | 41 | P2 | **平台：macOS** |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | Short-term recall retention evicts entries nightly | 36 | P2 | **内存 / 深度记忆阶段** |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | Reduce Gateway startup memory on ARM64 | 33 | P2 | **资源约束** |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update keeps Gateway stopped ~19 min | 23 | P2 | **更新体验 / 停机时间** |

### 需求分析

**1. WAL 检查点阻塞 (#164294)** — SQLite WAL 自动检查点在 `state/openclaw.sqlite` 上长期被阻塞，表明会话状态持久化在负载下可能比较脆弱。社区需要在生产环境中对数据库层的可靠性建立信心。

**2. macOS 平台稳定性 (#191944, #181120)** — 两个独立的 macOS 特定问题（进程溯源检查失败、主线程在 MessagePort 关闭时阻塞），表明平台特定的线程/进程管理存在缺陷。Apple Silicon 和 Intel Mac 均受影响。

**3. 内存效率 (#192547, #211588)** — 强烈信号表明 OpenClaw 在受限环境（ARM64、1 GiB 限制）下的内存占用存在问题。Agent 运行期间的插件加载会增加 2.5–11.7 秒的延迟，使问题更加严重。

**4. Cron 和定时任务 (#181662, #179698, #217654)** — Cron 任务生命周期的多个问题：激活延迟长、会话固定阻止磁盘回收、周期性通告的投递时间问题。这是一个成熟但仍在演进的子系统。

---

## 5. Bug 与稳定性

### P0 Issue（发布阻塞）

| Issue | 标题 | 严重性 | 平台 | 状态 |
|-------|------|--------|------|------|
| [#169844](https://github.com/openclaw/openclaw/issues/169844) | Control UI Gateway update hangs on Windows at "Activating" | **P0** | Windows | ux-release-blocker |
| [#213334](https://github.com/openclaw/openclaw/issues/213334) | Update ownership detection fails for npm global → managed releases | **P0** | Windows | 回归 |
| [#180508](https://github.com/openclaw/openclaw/issues/180508) | Inbound AVIF images not normalized like HEIC | **P0** | 全部 | ux-release-blocker |

### P1 Issue（高优先级）

| Issue | 标题 | 严重性 | 影响 | 修复 PR? |
|-------|------|--------|------|----------|
| [#181120](https://github.com/openclaw/openclaw/issues/181120) | macOS Gateway unresponsive, main thread blocked on MessagePort | P1 | Crash-loop | 无 |
| [#179698](https://github.com/openclaw/openclaw/issues/179698) | Isolated cron rollovers pinned by usageFamilySessionIds | P1 | Session-state, data-loss | 无 |
| [#219387](https://github.com/openclaw/openclaw/issues/219387) | Background usage-refresh failures replace worker host | P1 | Message-loss | 无 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads recopy every package on Gateway main thread | P1 | Crash-loop | 无 |

### 报告的回归问题

- **Windows 更新回归 (#213334)**: 从 npm 全局安装迁移到托管版本后，升级后被错误分类为非托管。
- **Discord Components V2 (#165615)**（已关闭）：消息编辑无法更新 Components V2 卡片；Discord 拒绝 IS_COMPONENTS_V2 上的内容。
- **macOS 空闲技能刷新 (#192496)**（已关闭）：尽管有 PR #170341，2026.10.10 仍在 19-20 个 agent 处重新进入。
- **模型验证失败 (#182467)**（已关闭）：在 project-parent 会话中 `sessions_spawn` 验证模型失败。

### 平台特定崩溃

| 平台 | Issue | 症状 |
|------|-------|------|
| **macOS** | #181120 | Gateway 无响应，主线程在 MessagePort 上阻塞 |
| **Windows** | #169844 | Gateway 更新在"Activating"处挂起 |
| **Windows** | #171831 | 2026.10.2 性能相比 2026.9.4 下降 |
| **ARM64** | #192547 | 首次模型响应前启动 OOM |
| **Linux** | #182369 | Gateway RSS 离堆增长约 0.1 GiB/h |

---

## 6. 功能需求与路线图信号

### 高参与度功能需求

| Issue | 标题 | 评论数 | 优先级 | 近期纳入可能性 |
|-------|------|--------|--------|----------------|
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | Enforceable checkpoints and bounded yields for foreground WebChat runs | 18 | P2 | **高** — 直接解决用户体验摩擦 |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) | Allow multiple policy aliases to resolve to one configured model | 14 | P3 | 中等 — 策略抽象 |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) | Let Active Memory delegate escalation decisions to a plugin provider | 14 | P2 | 中等 — 插件生态 |
| [#179685](https://github.com/openclaw/openclaw/issues/179685) | IMAP durable processing handoff and inspectable per-message outcomes | 12 | P2 | 中等 — 可靠性扩展 |
| [#167341](https://github.com/openclaw/openclaw/issues/167341) | Let operators override user-facing copy for classified model-request failures | 11 | P2 | **高** — 运营商的快速改进 |
| [#59149](https://github.com/openclaw/openclaw/issues/59149) | Per-agent agentToAgent and session visibility scoping | 12 | P2 | 中等 — 多agent部署需求 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Durable owner-native execution provenance for safe interruption recovery | 10 | P3 | 低 — 外部 Control Centre 重点 |
| [#184803](https://github.com/openclaw/openclaw/issues/184803) (closed) | Option to turn off/replace spoken task receipt on agent-consult calls | 14 | P3 | 已实现 |

### 路线图信号分析

**强烈的近期信号：**
1. **检查点/让步策略 (#138990)** — 解决长时间运行 agent 的用户体验问题；与新的"批准/拒绝命令时添加备注" PR (#225450) 模式一致，改善 agent-操作员通信。
2. **面向操作员的错误文案 (#167341)** — 操作员体验的快速改进；复杂性低。
3. **SSH 机器命令集成 (#225429)** — 活跃 PR 表明基础设施管理功能正在积极开发中。

**中期信号：**
- 多模型策略别名和 Active Memory 委托表明团队正在投资灵活的部署配置。
- IMAP 持久化交接表明邮件集成是可靠性导向用户的优先事项。

---

## 7. 用户反馈摘要

### 痛点（反复出现的主题）

| 主题 | 证据 | 严重性 |
|------|------|--------|
| **内存约束** | #192547 (ARM64), #182369 (RSS增长), #211588 (插件加载) | 高 |
| **平台稳定性** | macOS: #191944, #181120; Windows: #169844, #171831, #213334 | 高 |
| **更新/停机摩擦** | #181662 (19分钟停机), #191855 (虚假EACCES) | 中-高 |
| **Cron 可靠性** | #179698 (磁盘回收), #217654 (投递时间) | 中 |
| **会话状态脆弱性** | #150635 (recall保留), #177210 (陈旧上下文), #172031 (投影失效) | 中 |
| **消息/投递丢失** | #183048 (Slack unknown_after_send), #219387 (worker主机替换) | 中 |

### 令人满意的用例

- **Talk 实时通话**：社区关闭了 #184803（语音收据切换）——表明活跃的实时语音使用。
- **Knowledge 插件**：在整合调度 (#224448) 和冷recall覆盖 (#225495) 上积极开发。
- **多渠道部署**：Discord、Telegram、iMessage、WhatsApp、Matrix 集成在 issue 中均有体现——多样化的渠道生态系统投入生产使用。
- **CLI 可扩展性**：多个 PR 改进自动化所有权 (#225267, #225290) 和 CLI 运行钩子 (#225498)。

### 不满意指标

- **Windows 更新体验**：多个 P0/P1 Windows 问题表明对更新/安装体验的挫败感。
- **磁盘预算永不回收 (#179698)**：用户无法管理存储增长尽管有配置。
- **AVIF 处理 (#180508)**：用户期望现代图片格式支持却遇到发布阻塞级别的严重性。

---

## 8. 待办事项关注

### 长期未回复的重要Issue

| Issue | 标题 | 存在时间 | 评论数 | 状态 | 需要的行动 |
|-------|------|----------|--------|------|------------|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) | WAL auto-checkpoint never completes | ~75 天 | 47 | Open, needs-maintainer-review | **需要维护者调查** |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | Recall retention evicts entries nightly | ~91 天 | 36 | Open, source-repro | 维护者审查 |
| [#165663](https://github.com/openclaw/openclaw/issues/165663) | Gateway workers not cleaned up | ~73 天 | 10 | Open, needs-info | 需要更多诊断 |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | Enforceable checkpoints for WebChat | ~103 天 | 18 | Open, needs-product-decision | **需要产品决策** |
| [#59149](https://github.com/openclaw/openclaw/issues/59149) | Per-agent visibility scoping | ~260 天 | 12 | Open, needs-product-decision | **需要产品决策** |

### 需要维护者决策的Issue

| Issue | 标题 | 主题 | 阻塞 |
|-------|------|------|------|
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | Tasks ledger no cost attribution for delegated ACP runs | 成本追踪 | 功能清晰度 |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Cron jobs cannot end: no --until / --max-runs | 调度器 | 功能范围 |
| [#167609](https://github.com/openclaw/openclaw/issues/167609) | Code Mode TypeErrors indistinguishable from host failures | 错误分类 | UX设计 |
| [#184894](https://github.com/openclaw/openclaw/issues/184894) | Codebase audit lower-severity findings | 安全 | 审计审查 |

### 停滞/等待操作的PR

| PR | 标题 | 状态 | 瓶颈 |
|----|------|------|------|
| [#225267](https://github.com/openclaw/openclaw/pull/225267) | Let owners run/edit automations without admin | 等待作者 | 标记了兼容性风险 |
| [#225377](https://github.com/openclaw/openclaw/pull/225377) | Scheduled automations publish and get result in same turn | 等待审核 | — |
| [#225429](https://github.com/openclaw/openclaw/pull/225429) | Run command on saved SSH machine | 等待审核 | 安全性敏感 |
| [#225450](https://github.com/openclaw/openclaw/pull/225450) | Add note when approving/denying command | 等待审核 | 安全性敏感 |

---

## 总览评估

| 维度 | 状态 | 备注 |
|------|------|------|
| **版本发布** | ✅ 健康 | 48小时内发布两个版本，改进有意义 |
| **活跃度** | ✅ 高 | 24小时内更新500个Issue + 500个PR |
| **Bug 待办** | ⚠️ 令人担忧 | 4个P0/P1问题开放，包括2个ux-release-blocker |
| **平台质量** | ⚠️ 需要关注 | macOS和Windows有活跃的崩溃循环 |
| **内存/性能** | ⚠️ 需要关注 | ARM64和受限环境问题 |
| **社区参与** | ✅ 强 | 49位贡献者，活跃讨论 |
| **维护者响应** | ⚠️ 部分积压 | 多个长期运行的issue需要决策 |

**推荐关注领域：**
1. 优先解决 Windows 更新挂起 (#169844) 和 AVIF 规范化 (#180508) 以确保发布稳定性。
2. 解决 macOS Gateway 无响应 (#181120) — 活跃的崩溃循环。
3. 调查 WAL 检查点阻塞 (#164294) — 数据完整性问题。
4. 降低插件加载开销 (#211588) — 影响 ARM64 可用性。</think>



---

## 横向生态对比

<think>The user wants me to translate the entire English technical report into Simplified Chinese, following the rules provided. Let me translate it carefully, maintaining the structure, tables, and technical terminology while converting to natural Chinese technical writing.

Let me work through this section by section.

Key things to remember:
- Keep URLs, repo slugs, version tags, issue numbers as-is
- Preserve markdown structure
- Use natural technical Chinese register
- Keep headings, tables, lists, etc.

Let me translate this carefully.
</think>


# 个人 AI 助手与 Agent 开源生态：跨项目对比报告

**日期：** 2026-12-17  
**范围：** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. 生态全景

个人 AI 助手与 Agent 开源生态正处于**高速演进、架构分化**阶段。在过去 24 小时内，五个活跃项目合计处理了超过 600 条 issue 和 640 条 pull request —— 这一数据表明该领域正从概念验证转向生产级、多终端部署。整个生态的核心矛盾高度一致：**记忆可靠性 vs. 上下文额度限制**、**平台稳定性**（尤其是 macOS 和 Windows）、**多渠道/多模态覆盖**，以及**用户对 Agent 可中断性和数据所有权的信任**。尚无任何项目形成主导架构；相反，生态正沿着两条路径分化：**以 Hub 为中心的 CLI 平台**（OpenClaw、QwenPaw、ZeroClaw）追求扩展性与自托管能力，与**桌面原生客户端**（Hermes Agent）追求 UI 体验与开箱即用性。IronClaw 处于频谱的另一端 —— 社区活跃度最低，聚焦于记忆可插拔架构，而非功能广度。

---

## 2. 活跃度对比

| 项目 | Issue（24h） | PR（24h） | Release（24h） | 活跃等级 | 健康评分 |
|---|---|---|---|---|---|
| **OpenClaw** | 500（256 open / 244 closed） | 500（272 open / 228 merged） | **2**（v2026.12.13、v2026.12.15-beta.2） | 🔴 极高 | ⚠️ 堪忧 |
| **Hermes Agent** | 50（49 open / 1 closed） | 50（26 open / 24 merged） | **4**（v1.0.5、v1.0.6、2 个 canary） | 🟠 高 | ✅ 健康但紧张 |
| **QwenPaw** | 31（21 open / 10 closed） | 41（24 open / 17 merged） | 0 | 🟠 高 | ⚠️ 缺陷密集 |
| **ZeroClaw** | 21（20 open / 1 closed） | 50（45 open / 5 merged） | 0 | 🟠 高 | ⚠️ 存在严重缺陷 |
| **IronClaw** | 1（1 open / 0 closed） | 0（0 open / 0 merged） | 0 | 🟡 低 | 🟡 中等 |

**关键观察：**

- **OpenClaw** 的体量领先同类一个数量级，活跃程度堪比主流开源基础设施项目。这既反映了其成熟度，也体现了庞大的贡献者基数（单次发布周期内 49 位贡献者）。
- **QwenPaw** 和 **ZeroClaw** 均呈现 PR 积压严重的特征（45–24 个 open PR，对比 5–17 个 merged），说明**合入瓶颈**或贡献者提交速度超过了代码审查能力。
- **IronClaw** 社区活动实际处于休眠状态，仅有一项追踪事项（通过 MCP 实现可插拔记忆）处于 draft 阶段，短期内不具备竞争力。
- **Hermes Agent** 在活跃度与发布节奏上最为健康（4 个 Release，24 个 merged PR），体现了良好的迭代管控能力。

---

## 3. OpenClaw 的定位

### 相比同行的优势

| 维度 | OpenClaw 的定位 | 同类对比 |
|-----------|---------------------|-----------------|
| **贡献者规模** | 单次发布周期 49 位贡献者 | 最近的追赶者：Hermes Agent（活跃但核心团队更小） |
| **发布节奏** | 48 小时内 2 个 Release | 仅 Hermes Agent 匹敌，24 小时内 4 个 Release |
| **平台覆盖** | macOS、Windows、Linux、ARM64 均有关注 | QwenPaw 主打 Desktop/Hub；Hermes Agent 主打 Desktop/移动端 |
| **渠道生态** | Discord、Telegram、iMessage、WhatsApp、Matrix、Signal、SMS | QwenPaw 和 ZeroClaw 渠道集成更少 |
| **文档体系** | 双格式发布说明（docs.openclaw.ai） | 同行中文档实践最成熟 |
| **企业级信号** | Gateway 多租户、命名会话、所有权模型 | ZeroClaw 和 Hermes Agent 企业功能尚在萌芽 |

### 技术路线差异

OpenClaw 通过**Gateway 中心化、多租户架构**实现差异化，由一个常驻的 Gateway 进程统一管理所有 Agent 会话、渠道连接和定时任务。这与以下路线形成对比：

- **Hermes Agent** 的桌面原生方案，每个 Profile 运行独立的 Gateway 实例，导致 15+ Profile 场景下的 GIL 饥饿问题。
- **QwenPaw** 的 Hub 与运行时分离架构，配合 Docker 化部署和独立的 Console UI 层。
- **ZeroClaw** 的 Goal 框架驱动架构，具有显式任务隔离和沙箱化工具执行机制。
- **IronClaw** 的提供者驱动记忆抽象，与 OpenClaw 路线恰好相反 —— IronClaw 将记忆外部化，OpenClaw 将其内化到 Gateway 中。

### 社区规模

OpenClaw 拥有最大的绝对社区体量：日均 500 条 issue/PR 更新，单次发布周期 49 位贡献者，社区报告的缺陷和功能请求数量最高。这既是优势（生态丰富、问题发现快），也是压力（同时存在 4 个 P0/P1 阻塞级问题）。

---

## 4. 共同技术焦点

以下需求在**三个或以上项目**中独立出现，表明这些是整个生态共同面临的技术挑战：

### 记忆与上下文管理

| 项目 | 具体问题 | 优先级 |
|---------|----------------|----------|
| **OpenClaw** | 短期召回项每夜被清除（#150635） | P2 |
| **OpenClaw** | WAL 自动检查点永不完成 → 数据完整性风险（#164294） | P2 |
| **QwenPaw** | 基于引用计数的长期记忆归档，支持 TTL/衰减（#8882） | 功能需求 |
| **QwenPaw** | CJK Token 低估 → 上下文膨胀（5–7 倍放大系数，#9295） | 🔴 严重 |
| **QwenPaw** | Compact 触发器对 CJK 密集上下文低估（#9295） | 🔴 严重 |
| **QwenPaw** | 记忆索引维护需单次并发控制（#9313） | 中 |
| **ZeroClaw** | `memory clear` 清空 SQLite 但 `memory reindex` 恢复条目（#13379） | S2 |
| **ZeroClaw** | Qdrant 更新竞态 → 数据丢失（#13377） | **S0** |
| **IronClaw** | 通过 MCP 实现可插拔记忆架构（#7664） | 增强 |

**规律：** 每个具备记忆子系统的项目都在独立应对同一组根本矛盾：**如何在无限长对话中管理有限的上下文额度**、**如何确保记忆操作的原子性与可恢复性**、**如何准确处理多语言 Token 计数**。这是整个生态最关键的技术债务。

### 平台稳定性（macOS 与 Windows）

| 项目 | 平台 | 问题 |
|---------|----------|-------|
| **OpenClaw** | macOS | Gateway 无响应，主线程阻塞（#181120） |
| **OpenClaw** | macOS | Gateway stop/stop --force 失败（#191944） |
| **OpenClaw** | Windows | 所有权检测回退（#213334） |
| **OpenClaw** | Windows | Gateway 更新卡在"激活中"（#169844） |
| **Hermes Agent** | macOS | 15+ Profile 场景下事件循环 GIL 饥饿（#153727） |
| **QwenPaw** | Windows | 同步调用冻结事件循环（#7363）—— **已修复** |
| **QwenPaw** | Windows | WebView2 崩溃，冷启动卡顿 11 秒（#8115）—— **已修复** |

**规律：** macOS 是整个生态中平台问题最集中的系统，线程/GIL 问题（Hermes Agent）与进程生命周期问题（OpenClaw）均未解决。Windows 问题集中在更新和冷启动场景，QwenPaw 已率先攻克。这意味着 macOS 特定工具链（Apple Silicon 线程模型、进程祖先检查）是整个生态的共同短板。

### Agent 可中断性与任务安全性

| 项目 | 问题 |
|---------|-------|
| **OpenClaw** | 更新期间隐身草稿不可恢复（#225028） |
| **ZeroClaw** | 中途停止 Agent 会抹除工具调用和思考过程（#8794）—— 5 个月以上未解决 |
| **QwenPaw** | 轮次启动时发送消息弹出"no_active_turn"提示，无引导降级（#9303） |
| **OpenClaw** | 前台 WebChat 运行的强制检查点与有限让出机制（#138990） |
| **ZeroClaw** | Goal 框架隔离强制执行（提案 8–9/12 进行中） |

**规律：** 安全地中断、检查和恢复 Agent 工作是所有项目的共同需求，目前尚无项目完全解决。ZeroClaw 的 Goal 框架代表了最结构化的方案，而 OpenClaw 将其列为 P2 增强需求追踪。

### 多模型与 Provider 抽象

| 项目 | 需求 |
|---------|------|
| **OpenClaw** | 策略别名支持多模型（#140213），项目父级会话模型验证失败（#182467） |
| **QwenPaw** | DeepSeek V4 Flash 支持（1M Token 窗口，#7794）—— **已合并** |
| **QwenPaw** | SiliconFlow `pk-` API Key 格式支持（#9269）—— 修复待合并 |
| **QwenPaw** | OpenAI Responses API 续传以节省带宽恢复会话（#9117） |
| **ZeroClaw** | Gemini 顶层工具参数静默丢弃（#13458）—— S1 缺陷 |
| **Hermes Agent** | MiniMax M4 自适应思维强度参数从未发送；模型缺失于视觉元数据缓存（#171419） |

**规律：** 多 Provider 部署已是常态而非例外。每个项目都面临模型特定的行为差异（Gemini 参数嵌套、SiliconFlow Key 格式、MiniMax effort 参数），需要 Provider 特定的适配代码。**整个生态亟需一份共享的模型兼容性矩阵。**

---

## 5. 差异化分析

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|-----------|----------|--------------|---------|----------|----------|
| **主要界面** | Gateway + Web UI | 桌面原生 | CLI + Hub + Console | CLI + Web 仪表盘 | 核心库 |
| **目标用户** | 自托管用户、企业、运维团队 | 终端用户桌面 | DevOps、企业 | 开发者、资深用户 | 插件开发者 |
| **架构** | Gateway 中心化、多租户、渠道聚合 | Profile 隔离、桌面原生 | Hub/运行时分离、Docker 化 | Goal 框架驱动、沙箱工具 | 提供者驱动记忆抽象 |
| **核心差异点** | 命名会话、定时任务、多渠道 | 移动推送、多 Profile、Slack 优先 | 本地模型支持（llama.cpp）、Hub 编排 | Goal/任务隔离、OIDC 守护 Token | 通过 MCP 可插拔记忆 |
| **成熟度** | 成熟，存在回归问题 | 成长中，桌面重构阵痛 | 成长中，Hub 升级回归 | 早期，架构功能为主 | 萌芽 |
| **移动端支持** | 通过渠道实现 | Hermes Mobile + GPT-Live | 有限 | 无 | 无 |
| **企业级信号** | 所有权模型、管理员控制、命名会话 | Team Gateway、中继模式 | Docker + GPU 直通、Hub | OIDC Token 刷新、守护态授权 | 暂无 |

**核心洞察：** 整个生态正沿着**部署模式**轴线分化。OpenClaw、QwenPaw 和 ZeroClaw 面向 **服务端/自托管** 部署，界面以 CLI 和 Web 为主。Hermes Agent 面向 **桌面优先、用户自有** 部署。IronClaw 并非面向终端用户的产品——它是一个供其他系统调用的架构组件。

---

## 6. 社区活力与成熟度

### 活跃度层级

**🔴 第一层级 — 高速迭代、大规模**  
`OpenClaw` — 日均 500 条 issue/PR。成熟代码库伴随活跃回归缺陷。贡献者规模庞大。发布频繁。项目整体健康但承受复杂度压力。

**🟠 第二层级 — 活跃开发、功能驱动**  
`Hermes Agent` — 50/50 活跃度配比。发布节奏强劲（每天 4 个 Release）。桌面重构工作进行中。移动端客户端开发中。社区在 PR 层面的参与度高。

`QwenPaw` — 31/41 活跃度。大量 PR 积压（24 个 open），说明审查能力存在瓶颈。Hub 2.3.0 升级引发的多项回归需要处理。桌面冷启动修复刚合并。

`ZeroClaw` — 21/50 活跃度。45 个 open PR 对比 5 个 merged —— 合入瓶颈严重。Goal 框架、Hindsight 记忆和 OIDC 安全功能并行开发中。架构野心高但社区审查带宽有限。

**🟡 第三层级 — 规划 / 萌芽**  
`IronClaw` — 1 条 issue，0 条 PR。无活跃开发。项目处于可插拔记忆架构规划阶段。短期内不具备竞争产品属性。

### 稳定期 vs. 迭代期项目

| 项目 | 阶段 | 证据 |
|---------|-------|---------|
| **Hermes Agent** | **趋于稳定** | 活跃回归追踪（#163051），专注缺陷修复，桌面重构自 2026-12-02 起处于审查中 |
| **QwenPaw** | **承压迭代** | PR 队列庞大，Hub 2.3.0 回归，新发现严重缺陷（CJK Token 计数） |
| **OpenClaw** | **迭代中** | 48 小时内 2 个 Release，4 个 P0/P1 阻塞项，但维护者节奏保持高频 |
| **ZeroClaw** | **架构建设期** | Goal 框架提案（8–9/12）、Hindsight 记忆、OIDC —— 大型功能并行推进 |
| **IronClaw** | **规划中** | 单一追踪 issue，无活跃代码开发 |

---

## 7. 趋势信号

以下信号从跨项目社区反馈中提炼，对 AI Agent 开发者评估整个生态具有参考价值：

### 7.1 记忆架构是核心战场

每个项目都在独立解决同一个问题：**如何在有限上下文窗口内维持 Agent 在任意长对话中的记忆**。尚无共享方案。OpenClaw 采用 recall/retention 机制，QwenPaw 正通过 Hindsight 实现 TTL/衰减，ZeroClaw 构建 category/namespace 隔离，IronClaw 设计基于 MCP 的可插拔提供者接口。**基于这些系统进行开发的团队应预见，随着记忆架构走向成熟，API 将发生重大变更。** 通过 MCP（Model Context Protocol）实现互操作正成为潜在收敛点 —— IronClaw 通过 MCP 绑定记忆的方案若被采纳，可能成为标准模式。

### 7.2 桌面客户端快速成熟，但 macOS 是最薄弱环节

Hermes Agent 和 QwenPaw 均存在尚未解决的 macOS 特定稳定性问题（GIL 饥饿、进程生命周期故障）。这表明 macOS 桌面客户端界面是跨平台目标中技术难度最大的，**在此领域投入的团队应预留平台特定工程资源。** Windows 桌面稳定性改善更快（QwenPaw 的冷启动和 WebView 问题已解决）。

### 7.3 企业级功能正在收敛

以下企业级能力在多个项目中独立出现，说明它们已是市场需求而非差异化卖点：

- **OIDC/OAuth Token 管理** — OpenClaw（所有权模型）、ZeroClaw（OIDC 守护 Token，#13462）、Hermes Agent（Team Gateway 中继）
- **多租户 / 多 Profile 隔离** — Hermes Agent（15+ Profile 场景）、OpenClaw（命名会话）、QwenPaw（Hub 多 Agent）
- **CLI 级管理员控制** — OpenClaw（所有者可在非管理员身份下运行/编辑自动化任务）、ZeroClaw（Shell 策略、沙箱工具）
- **审计/溯源链** — OpenClaw（使用日志、定时任务结果报告）、ZeroClaw（Goal 框架执行溯源）

**面向企业部署的开发者应将这些能力视为基本要求。**

### 7.4 多语言上下文管理存在系统性缺陷

QwenPaw 的 CJK Token 低估问题（#9295）—— 42 条消息的会话因 CJK 文本 5–7 倍放大系数而膨胀至 3.49M Token —— 是整个生态系统性缺陷的典型症状。Token 计数库普遍低估 CJK、泰语、阿拉伯语和韩语字符序列。**这一缺陷在不同程度上影响了所有项目**（OpenClaw 的 compact 触发器、ZeroClaw 的上下文压缩）。在非英语市场部署的项目应针对目标语言验证 Token 计数准确性。

### 7.5 Hub/编排层升级路径风险较高

QwenPaw 的 Hub 2.3.0 升级引发了 3 个同时回归（GPU 配置拒绝、后端目录 404、运行时工作区重建）。这种模式 —— 编排层升级破坏现有部署 —— 是此类架构的常见风险。ZeroClaw 的运行时解耦工作（PR #13422）和 OpenClaw 的 Gateway 更新处理问题均属此类风险范畴。**生产环境使用这些工具的组织应维护冻结的 Release 版本，并在预发环境测试 Hub 升级。**

### 7.6 Agent 可中断性缺口

尚无项目完全解决安全保留状态的 Agent 中断问题。随着 Agent 被部署在需要人工监督的生产工作流中，能够中断、检查、修改并恢复 Agent 任务而不丢失工作成果变得越来越关键。ZeroClaw 的 Goal 框架配合显式任务隔离（提案 8–9/12）是针对此问题最成熟的方案，但尚未完成。**这是整个生态中尚未解决、价值最高的 UX 问题，也是差异化的重大机遇。**

### 7.7 移动端正在成为新兴层级

Hermes Agent 是唯一拥有专属移动端客户端的项目（Hermes Mobile iOS、GPT-Live 集成）。QwenPaw 有社区移动端需求（#7976）但无活跃开发。OpenClaw 通过渠道集成（Signal、SMS、WhatsApp）覆盖移动端。**将移动端作为一级部署平面的竞争格局尚未形成**，但 Hermes Agent 在此方向的活跃度（Tailscale Serve 推送通知、iOS App Store/TestFlight 双轨分发）表明，移动端将成为下一个竞争维度。

---

*报告数据基于 2026-12-17 社区摘要，涵盖五个个人 AI 助手与 Agent 开源项目的 GitHub 数据。活跃度指标反映截至 2026-12-17 的 24 小时窗口内 GitHub issue 和 pull request 的更新情况。健康度评估基于缺陷严重等级、发布节奏和维护者响应模式。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me analyze the content carefully and produce a natural Chinese translation that follows the rules provided.

Key rules:
1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly - headings, tables, lists, blockquotes, bold/italic, horizontal rules, emoji
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
5. Keep issue/PR references like #12345 and their link text as-is
6. Use natural technical Chinese, the register of a Chinese developer newsletter - not literal word-for-word

Let me translate section by section:

Title: Hermes Agent Project Digest — 2026-12-17
-> Hermes Agent 项目日报 — 2026-12-17

1. Today's Overview
-> 今日概览

"Hermes Agent is experiencing **high-velocity development** on December 17, 2026, with 50 issues and 50 PRs updated in the last 24 hours — a pace indicating an active sprint toward the v1.1.0 milestone. Four releases dropped today (v1.0.5, v1.0.6, and two canary builds), and 24 PRs were merged or closed. The community is deeply engaged around Desktop UX regressions from the recent redesign, macOS GIL performance issues in the multiplexed gateway, and multi-profile management edge cases. Overall project health is **positive but intense** — the release cadence is fast, bug volume is elevated (especially P2s), and the maintainers are actively merging fixes and features in parallel."


-> 2026年12月17日，Hermes Agent 正处于**高强度开发期**，过去24小时内有50个 issue 和50个 PR 处于活跃状态——这一节奏表明项目正在积极冲刺 v1.1.0 里程碑。今日共发布四个版本（v1.0.5、v1.0.6 及两个 canary build），合并或关闭了24个 PR。社区围绕近期重新设计带来的 Desktop UX 回归问题、macOS 多路网关的 GIL 性能瓶颈，以及多 profile 管理的边界情况展开了深入讨论。总体而言，项目状态为**积极但紧张**——发布节奏快，bug 数量居高不下（尤其是 P2 级别），维护者们在并行推进修复和新功能的合并。

接下来需要发布四个版本，合并或关闭24个 PR。社区重点关注的是 Desktop UX 回归、macOS GIL 性能问题和多 profile 管理的边界情况。整体来看，项目状态积极但压力较大——发布节奏快、bug 数量多、维护者并行推进工作。 v1.0.5 补丁版本包含自 v1.0.4 以来合并的358个 PR，涵盖 CLI、桌面应用、微软商店、Docker 和 Hermes Cloud。详细发布说明将在 v1.1.0 中提供。

两个 canary build 分别对应不同的版本，其中 `canary.20261216T232433Z-v1.0.6` 与 v1.0.6 捆绑发布，而 `canary.20261216T064443Z-v1.0.4` 则是 v1.0.5 之前的预览版本。

v1.0.5 和 v1.0.6 都未引入破坏性变更，v1.0.4 或更早版本的用户应升级到这两个版本以获得 358 个 PR 的汇总更新以及推送通知问题的修复。

**合并/关闭的 PR（24个总计）**

Slack 生命周期反应现已可配置，默认确认表情符号从 `:eyes:` 改为 `:robot_face:`。

CodeQL #2648 已修复，profile ID 中尾随换行符现被拒绝以防止命令注入。

自动修复了来自 `hermes-seaeye[bot]` 的 lint/format PR（自动合并）。

添加了 **looprunner** 插件——用于仓库的自主 QA 循环运行器。

**推进中的开放 PR（26个开放）**

| PR | 类型 | 优先级 | 摘要 |
|---|---|---|---|
| [#171463](https://github.com/NousResearch/hermes-agent/pull/171463) | 功能 | P3 | 停在 `[y/N]` 提示的 PTY 后台任务现已唤醒 agent，不再卡住（灵感来自 Muse Code） |
| [#171464](https://github.com/NousResearch/hermes-agent/pull/171464) | 缺陷修复 | — | `read_file` 在重新读取循环中不再将变更内容误报为未变更 |
| [#171432](https://github.com/NousResearch/hermes-agent/pull/171432) | 缺陷修复 | P2 | Desktop 会话记录不再在运行时布局调整期间冻结 |
| [#171393](https://github.com/NousResearch/hermes-agent/pull/171393) | 功能 | P3 | Desktop 定时任务历史记录在定时运行和手动触发重叠时标记为"来自本次运行" |
| [#171354](https://github.com/NousResearch/hermes-agent/pull/171354) | 功能 | P3 | 在 Desktop 设置中跨 agent 导入 memory/assistant 偏好设置 |
| [#171461](https://github.com/NousResearch/hermes-agent/pull/171461) | 维护 | — | `google` 插件从 1.1.0 更新至 1.1.1，修复了会话过期问题 |
| [#171239](https://github.com/NousResearch/hermes-agent/pull/171239) | 功能 | P3 | WhatsApp 桥接现已支持消息互动 |
| [#154605](https://github.com/NousResearch/hermes-agent/pull/154605) | 缺陷修复 | P2 | Desktop 和 Ink TUI 中排队消息的编辑/引导控制已恢复 |
| [#170898](https://github.com/NousResearch/hermes-agent/pull/170898) | 功能 | P3 | Desktop 项目说明对话框现显示适用的规则及文件优先级 |
| [#168906](https://github.com/NousResearch/hermes-agent/pull/168906) | 插件 | P3 | 插件目录新增 **ContactDrive** CRM |
| [#171084](https://github.com/NousResearch/hermes-agent/pull/171084) | 安全 | P3 | A2A card RPC 路径及租户现已绑定对端来源（防止重定向导致的令牌泄露） |
| [#171421](https://github.com/NousResearch/hermes-agent/pull/171421) | 功能 | P3 | 子 agent 批量排队无需提升并发限制；Desktop 显示队列深度 |
| [#171455](https://github.com/NousResearch/hermes-agent/pull/171455) | 安全/缺陷修复 | P3 | Kanban 工作树目标在 `.worktrees` 为符号链接时基于词法仓库定位 |
| [#171452](https://github.com/NousResearch/hermes-agent/pull/171452) | 缺陷修复 | P3 | Desktop profile 删除在主连接为远程时保留在本地设备 |
| [#171407](https://github.com/NousResearch/hermes-agent/pull/171407) | 缺陷修复 | P2 | Telegram `ProxyError` 现已归类为 `UNSENT`（与其他网络错误处理一致） |
| [#171456](https://github.com/NousResearch/hermes-agent/pull/171456) | 维护 | P3 | `while` 插件目录更新至 1.2.0 |

## 4. 社区热议

按评论数排序的最活跃 Issue：

| Issue | 评论数 | 👍 | 优先级 | 主题 |
|---|---|---|---|---|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | **19** | 4 | P2 | **Desktop 重新设计追踪器** — 自 #152168（2026-12-02 合并）以来的 bug、UX 问题及回归 |
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) | **13** | 0 | P2 | macOS 上 15 个 profile 的 **GIL 饥饿网关事件循环**；导致 watchdog 退出和 30s 会话恢复超时 |
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) | **7** | 0 | P3 | iOS GPT-Live 集成问题：音频功能正常但 agent 交接失败 |
| [#46337](https://github.com/NousResearch/hermes-agent/issues/46337) | **6** | 0 | P3 | 界面功能需求：Desktop 设置中支持自定义本地 STT/TTS 和媒体生成提供商 |
| [#141822](https://github.com/NousResearch/hermes-agent/issues/141822) | **6** | 0 | P2 | Discord 上的消息处理问题：内部后台唤醒导致人类消息饥饿 |

社区讨论焦点集中在三个主要问题上：#163051 关于 Desktop 重新设计的回归最受关注（19 条评论），#153727 涉及 macOS 上多 profile 的性能问题，而 #46337 反映了用户对 STT/TTS 自定义功能的需求。

对于活跃的 PR，#171463 处理 PTY 交互式提示的优雅处理，#171464 修复 `read_file` 重新读取循环，#171432 解决 Desktop 脚本冻结问题。

P2 级别的 bug 中包括 #153727 的 GIL 饥饿事件循环导致 macOS 上 15 个 profile 出现 watchdog 退出和超时。

#141822 在 Discord 上的人类消息饥饿问题源于内部唤醒，深度限制重新排队时会丢弃消息。#168807 在 25 个已停放 profile 下 `gateway attach --start` 等待 67 秒死线后报告 `starting`，导致负载约 10。#167855 的 `hermes update` 在单个挂起的 git 探测时中止，缺少重试或备用方案。#159035 的 Ark 防篡改警报在 v0.23.3 更新后无限循环，尽管 `.env` 中存在密钥。

#120250 跨机器 bot DMs 在过期后仍报告"可能已投递"。#171454 中当 `<repo>/.worktrees` 是符号链接时 Kanban 工作树卡片永不调度，由 [#171455](https://github.com/NousResearch/hermes-agent/pull/171455) 修复。删除最后一个 Bot-Mode profile 时静默移除所有剩余 Bot 聊天的 `message_agent`。iOS Hermes Mobile 通过 Tailscale Serve 连接自托管网关时超时，但 Safari 正常。Bot relay 云端 agent 回复永不返回发送方网关。Skills hub bundle 在 SKILL.md 链接到普通目录时丢弃（符号链接保护误报）。MiniMax M4 自适应思考的 `output_config` 配置未正确应用。

Android Mobile 首次打开时显示所有对话为未读，约 5–10 个早期对话保持未读状态。App Store 安装后 iOS 推送通知重复投递。

已解决的 bug 包括 Desktop 共享网关连接问题和 Telegram `ProxyError` 状态分类。

稳定性方面存在 14+ 个 P2 缺陷，其中大多数缺乏修复 PR。Desktop 重新设计回归、GIL 饥饿和已停放 profile 处理构成主要风险。移动端（iOS 和 Android）出现多个 P2 问题，表明 1.0 发布后移动端用户活动增加。

功能请求中，自定义本地 STT/TTS 和媒体生成器界面需求较高。

此外，移动端听写按钮、CarPlay 集成和移动端使用仪表板等功能也在考虑中。内存提供者需要公开 `call_mcp` 接口以支持更大规模的子 agent 批量排队。

根据 PR 队列和 issue 趋势预测，下一版本可能包含子 agent 批量排队、Desktop 项目说明界面、跨 agent 内存导入、WhatsApp 互动和后台 PTY 提示处理等功能。

**痛点**主要集中在 Desktop 重新设计的 19 个回归问题、macOS 多 profile 性能以及 SSH 工作区限制上。

此外还有 Android 未读状态混淆、`hermes update` 的网络脆弱性等用户反馈。v1.0.5 的 358 个 PR 汇总获得积极评价，ContactDrive CRM 插件和 looprunner QA 自动化插件的生态系统也在不断增长，安全修复也在主动推进。

维护者需要关注一些长期未解决或高影响的问题，比如 GIL 饥饿和 15 profile 场景下的 macOS 性能问题已经讨论了约 36 天，Discord 上人类消息饥饿问题持续了约 58 天，Ark 防篡改警报自 v0.23.3 更新后出现循环。

跨机器 DMs 在过期后仍被报告为已投递，成本跟踪忽略了缺少 'pricing' 键的响应，CLI 启动需要 6-10 秒才能运行任何命令，可信仓库的链接 git 工作树中项目技能加载失败，这些都是悬而未决的技术债务。

iOS companion 应用需要 CarPlay 支持，Desktop 中自定义 STT/TTS/媒体提供商的 UI 界面长期缺失。最紧迫的 P2 问题涉及信任/技能加载架构和跨机器消息语义，需要在下一版本中优先处理。维护者应该重点关注 CLI 启动延迟、GIL 饥饿和 Discord 消息饥饿问题，这些直接影响核心可靠性和用户体验。

今日摘要：2026-12-17 的 NousResearch/hermes-agent 活动报告中所有 GitHub 链接均指向主仓库。
</think>


# Hermes Agent 项目日报 — 2026-12-17

---

## 1. 今日概览

2026年12月17日，Hermes Agent 正处于**高强度开发期**，过去24小时内有50个 issue 和50个 PR 处于活跃状态——这一节奏表明项目正在积极冲刺 v1.1.0 里程碑。今日共发布四个版本（v1.0.5、v1.0.6 及两个 canary build），合并或关闭了24个 PR。社区围绕近期重新设计带来的 Desktop UX 回归问题、macOS 多路网关的 GIL 性能瓶颈，以及多 profile 管理的边界情况展开了深入讨论。总体而言，项目状态为**积极但紧张**——发布节奏快，bug 数量居高不下（尤其是 P2 级别），维护者们在并行推进修复和新功能的合并。

---

## 2. 版本发布

### v1.0.6 — Hermes Agent（2026-12-16）
> 完整发布说明见 [Release #171463-series](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.6)

**主要变更：**
- **Hermes Cloud 移动端推送通知**：修复了配对成功后 Team Gateway 推送通知断连的问题。重启 gateway 不再丢失中继模式下的通知状态。
- **提供 Canary Build**：`canary.20261216T232433Z-v1.0.6` 已发布，供尝鲜用户使用。

### v1.0.5 — Hermes Agent（2026-12-16）
> [Release v1.0.5](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.5)

**主要变更：**
- **汇总补丁**：纳入自 v1.0.4 以来合并的 **358 个 PR**，涵盖 CLI、Desktop 应用、Microsoft Store、Docker 和 Hermes Cloud。
- 完整版发布说明顺延至 v1.1.0。

### Canary Build

| Build | 日期 | 说明 |
|---|---|---|
| `canary.20261216T232433Z-v1.0.6` | 2026-12-16 | 随 v1.0.6 捆绑发布 |
| `canary.20261216T064443Z-v1.0.4` | 2026-12-16 | v1.0.5 之前的 canary 版本 |

**迁移说明：** v1.0.5 和 v1.0.6 均未引入破坏性变更。v1.0.4 及更早版本的用户建议升级，以获取 358-PR 汇总补丁及推送通知修复。

---

## 3. 项目进度

### 已合并 / 关闭的 PR（24个）

| PR | 类型 | 范围 | 摘要 |
|---|---|---|---|
| [#171457](https://github.com/NousResearch/hermes-agent/pull/171457) | 功能 | Slack | Slack 生命周期交互现在可配置；默认确认表情从 `:eyes:` 改为 `:robot_face:` |
| [#171341](https://github.com/NousResearch/hermes-agent/pull/171341) | 安全 | Profiles | 修复 CodeQL #2648 — 拒绝 profile ID 中末尾的换行符，防止命令注入 |
| [#171453](https://github.com/NousResearch/hermes-agent/pull/171453) | 维护 | JS/格式化 | `hermes-seaeye[bot]` 自动修复 lint/format PR（自动合并） |
| [#152525](https://github.com/NousResearch/hermes-agent/pull/152525) | 功能 | 插件/Terminal | 新增 **looprunner** 插件 — 仓库级自主 QA 循环运行器 |

### 推进中的开放 PR（26个开放）

| PR | 类型 | 优先级 | 摘要 |
|---|---|---|---|
| [#171463](https://github.com/NousResearch/hermes-agent/pull/171463) | 功能 | P3 | 停在 `[y/N]` 提示的 PTY 后台任务现已唤醒 agent，不再卡住（灵感来自 Muse Code） |
| [#171464](https://github.com/NousResearch/hermes-agent/pull/171464) | Bug 修复 | — | `read_file` 在重新读取循环中不再将变更内容误报为未变更 |
| [#171432](https://github.com/NousResearch/hermes-agent/pull/171432) | Bug 修复 | P2 | Desktop 会话记录不再在运行时布局调整期间冻结 |
| [#171393](https://github.com/NousResearch/hermes-agent/pull/171393) | 功能 | P3 | Desktop 定时任务历史记录在定时运行和手动触发重叠时标记为"来自本次运行" |
| [#171354](https://github.com/NousResearch/hermes-agent/pull/171354) | 功能 | P3 | 在 Desktop 设置中跨 agent 导入 memory/assistant 偏好设置 |
| [#171461](https://github.com/NousResearch/hermes-agent/pull/171461) | 维护 | — | `google` 插件从 1.1.0 升级至 1.1.1（修复会话过期问题） |
| [#171239](https://github.com/NousResearch/hermes-agent/pull/171239) | 功能 | P3 | WhatsApp 桥接现已支持消息互动反应 |
| [#154605](https://github.com/NousResearch/hermes-agent/pull/154605) | Bug 修复 | P2 | Desktop 和 Ink TUI 中排队消息的编辑/引导控制已恢复 |
| [#170898](https://github.com/NousResearch/hermes-agent/pull/170898) | 功能 | P3 | Desktop 项目说明对话框现显示适用的规则及文件优先级 |
| [#168906](https://github.com/NousResearch/hermes-agent/pull/168906) | 插件 | P3 | 插件目录新增 **ContactDrive** CRM |
| [#171084](https://github.com/NousResearch/hermes-agent/pull/171084) | 安全 | P3 | A2A card RPC 路径及租户现已绑定对端来源（防止重定向导致的令牌泄露） |
| [#171421](https://github.com/NousResearch/hermes-agent/pull/171421) | 功能 | P3 | 子 agent 批量排队无需提升并发限制；Desktop 显示队列深度 |
| [#171455](https://github.com/NousResearch/hermes-agent/pull/171455) | 安全/Bug 修复 | P3 | Kanban 工作树目标在 `.worktrees` 为符号链接时基于词法仓库定位 |
| [#171452](https://github.com/NousResearch/hermes-agent/pull/171452) | Bug 修复 | P3 | Desktop profile 删除在主连接为远程时保留在本地设备 |
| [#171407](https://github.com/NousResearch/hermes-agent/pull/171407) | Bug 修复 | P2 | Telegram `ProxyError` 现已归类为 `UNSENT`（与其他网络错误处理一致） |
| [#171456](https://github.com/NousResearch/hermes-agent/pull/171456) | 维护 | P3 | `while` 插件目录更新至 1.2.0 |

---

## 4. 社区热议

### 评论最多的 Issue（按评论数排序）

| Issue | 评论 | 👍 | 优先级 | 主题 |
|---|---|---|---|---|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | **19** | 4 | P2 | **Desktop 重新设计追踪器** — 自 #152168（2026-12-02 合并）以来的 bug、UX 问题及回归 |
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) | **13** | 0 | P2 | macOS 上 15 个 profile 的 **GIL 饥饿网关事件循环**；导致 watchdog 退出和 30s 会话恢复超时 |
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) | **7** | 0 | P3 | iOS GPT-Live 配合 ChatGPT 登录：音频正常但 agent 交接失败 |
| [#46337](https://github.com/NousResearch/hermes-agent/issues/46337) | **6** | 0 | P3 | 功能请求：Desktop 设置中支持自定义本地 STT/TTS 及媒体生成提供商 |
| [#141822](https://github.com/NousResearch/hermes-agent/issues/141822) | **6** | 0 | P2 | Discord 上人类消息在内部后台唤醒后饥饿；深度限制重新排队会丢弃消息 |

**热议分析：**
- **#163051（Desktop 重新设计回归）** 是社区最关心的问题——12月2日的 Desktop 重新设计引入了多个回归，用户追踪的评论已达19条并获得4个 👍，说明影响面广泛。该 issue 持续更新，是 Desktop 层面的重大质量风险。
- **#153727（GIL 饥饿）** 表明 macOS 上多 profile 用户遭遇了性能回归。详细的技战术分析（69–84% GIL 时间、watchdog 退出代码 75）表明这已影响到专业工作流。
- **#46337（自定义 STT/TTS UI）** 反映了用户对本地 AI 提供商灵活配置的需求——用户希望在不使用 CLI 变通方案的情况下配置自托管语音和媒体生成服务。

### 最活跃的 PR

| PR | 评论 | 主题 |
|---|---|---|
| [#171463](https://github.com/NousResearch/hermes-agent/pull/171463) | — | PTY 交互式提示现已优雅处理 |
| [#171464](https://github.com/NousResearch/hermes-agent/pull/171464) | — | `read_file` 重新读取循环修复 |
| [#171432](https://github.com/NousResearch/hermes-agent/pull/171432) | — | Desktop 会话记录滚动冻结修复 |

---

## 5. Bug 与稳定性

### P2 Bug（高优先级 — 仍在处理中）

| Issue | 组件 | 严重程度 | 摘要 | 有修复 PR？ |
|---|---|---|---|---|
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) | Gateway，macOS | P2 | 15 个 profile 导致 GIL 饥饿事件循环 → watchdog 退出，30s 超时 | 无 |
| [#141822](https://github.com/NousResearch/hermes-agent/issues/141822) | Gateway，Discord | P2 | 人类消息在内部唤醒后饥饿；深度限制重新排队会丢弃消息 | 无 |
| [#168807](https://github.com/NousResearch/hermes-agent/issues/168807) | CLI，Gateway | P2 | `gateway attach --start` 对已停放的 profile 等待67s死线后报告 `starting`；25个已停放 profile 下负载≈10 | 无 |
| [#167855](https://github.com/NousResearch/hermes-agent/issues/167855) | CLI | P2 | `hermes update` 在单个挂起的 git 探测时中止；无重试，无降级 | 无 |
| [#159035](https://github.com/NousResearch/hermes-agent/issues/159035) | CLI，插件 | P2 | Ark 防篡改警报在 v0.23.3 更新后无限循环，尽管 `.env` 中已有密钥 | 无 |
| [#120250](https://github.com/NousResearch/hermes-agent/issues/120250) | Tools | P2 | 跨机器 bot DM 在过期后仍报告"可能已投递" | 无 |
| [#171454](https://github.com/NousResearch/hermes-agent/issues/171454) | CLI，Cron | P2 | Kanban 工作树卡片在 `<repo>/.worktrees` 为符号链接时永不调度 | [有（#171455）](https://github.com/NousResearch/hermes-agent/pull/171455) |
| [#162927](https://github.com/NousResearch/hermes-agent/issues/162927) | Tools，Profiles | P2 | 删除最后一个 Bot-Mode profile 后静默移除所有剩余 Bot 聊天的 `message_agent` | 无 |
| [#171269](https://github.com/NousResearch/hermes-agent/issues/171269) | Mobile，Auth | P2 | iOS Hermes Mobile 通过 Tailscale Serve 连接自托管网关时超时（Safari 正常） | 无 |
| [#171284](https://github.com/NousResearch/hermes-agent/issues/171284) | Desktop，Tools | P2 | Bot 中继：云端 agent 回复永不返回发送方网关 | 无 |
| [#170964](https://github.com/NousResearch/hermes-agent/issues/170964) | Tools，Skills | P2 | Skills hub bundle 在 SKILL.md 链接到普通目录时被丢弃（符号链接保护误报） | 无 |
| [#171419](https://github.com/NousResearch/hermes-agent/issues/171419) | Agent，Config | P2 | MiniMax M4：自适应思考 `output_config.effort` 从未发送；模型缺失于视觉元数据缓存 | 无 |
| [#171430](https://github.com/NousResearch/hermes-agent/issues/171430) | Mobile | P2 | Android Mobile 首次打开时所有对话均显示未读；5–10个早期对话永久保持未读 | 无 |
| [#171171](https://github.com/NousResearch/hermes-agent/issues/171171) | Mobile | P2 | iOS 推送通知在 App Store 安装覆盖 TestFlight 后重复投递 | 无 |

### 已落地的修复

| Issue | 摘要 | PR |
|---|---|---|
| [#170703](https://github.com/NousResearch/hermes-agent/issues/170703) | Desktop 中已停放辅助 profile 破坏共享网关连接 | 已关闭 |
| [#171407](https://github.com/NousResearch/hermes-agent/issues/171407) | Telegram `ProxyError` 归类为 UNSENT | [#171407](https://github.com/NousResearch/hermes-agent/pull/171407)（开放中） |
| [#171432](https://github.com/NousResearch/hermes-agent/issues/171432) | Desktop 会话记录冻结修复 | [#171432](https://github.com/NousResearch/hermes-agent/pull/171432)（开放中） |

**稳定性评估：** Bug 数量处于**高位**——14+ 个 P2 bug 开放，仅有一个（符号链接工作树调度）有现成的修复 PR 待合入。Desktop 重新设计回归（#163051）、macOS GIL 饥饿（#153727）和已停放 profile 处理（#168807）是最具系统性的风险。Mobile（iOS 和 Android）今日有多条 P2 bug 提交，表明 1.0 发布后移动端用户活跃度明显上升。

---

## 6. 功能请求与路线图信号

### 重点功能请求

| Issue | 👍 | 优先级 | 摘要 | 路线图信号 |
|---|---|---|---|---|
| [#46337](https://github.com/NousResearch/hermes-agent/issues/46337) | 0 | P3 | **Desktop 设置中支持自定义本地 STT/TTS 及媒体生成提供商 UI** | 用户需求强烈；v0.16.0 重新设计后 Settings UX 存在缺口 |
| [#167877](https://github.com/NousResearch/hermes-agent/issues/167877) | 0 | P3 | **移动端听写按钮** — 后台录音后转写至输入框 | iOS 语音 UX 改进；填补第三方键盘听写留下的空白 |
| [#103504](https://github.com/NousResearch/hermes-agent/issues/103504) | 1 | P3 | **iOS companion 应用支持 CarPlay**（基于语音的对话应用） | iOS 26.4 已支持此功能；与 Apple 新 API 时间线对齐，请及时跟进 |
| [#171458](https://github.com/NousResearch/hermes-agent/issues/171458) | 0 | P3 | **移动端用量面板** — 按提供商展示 24h/7d/30d 的 token/费用 | 移动端可观测性缺口；与现有 CLI `hermes insights` 形成互补 |
| [#152373](https://github.com/NousResearch/hermes-agent/issues/152373) | 1 | P2 | **内存提供方需要公开 `call_mcp`** — 暴露可移植 MCP 服务器读取接口 | 插件生态扩展性；解决 MCP 集成缺口 |
| [#171421](https://github.com/NousResearch/hermes-agent/pull/171421) | 0 | P3 | **更大规模的子 agent 批量排队** — 无需提升并发限制 | PR 已在推进中——预计下次发布合入 |

**路线图预测：** 根据 PR 队列和 issue 趋势，下一个版本（预计 v1.1.0）将包含：子 agent 批量排队、Desktop 项目说明 UI、跨 agent 内存导入、WhatsApp 互动反应、后台 PTY 提示处理，以及 google 插件 1.1.1 修复。CarPlay 和移动端听写请求表明移动优先的使用模式正在增长，可能在未来的移动端专项发布中得到响应。

---

## 7. 用户反馈摘要

### 痛点

1. **Desktop 重新设计回归（#163051）：** 用户正在积极追踪12月2日重新设计带来的19个独立回归——滚动行为、会话管理和设置导航均受影响。社区参与度高（19条评论，持续更新），表明这是当前用户最大的痛点。

2. **macOS 多 Profile 性能（#153727）：** 运行15+个 profile 的用户遭遇网关 watchdog 崩溃和30秒会话恢复超时。这是专业/多租户工作流的阻塞问题。

3. **SSH 工作区局限性（#171404）：** SSH 工作区 profile 无法预览聊天附件（`/api/fs/download` 对 `<profile home>/attachments/` 中的文件返回404）。影响远程团队工作流。

4. **移动端已读状态混乱（#171430）：** Android 用户首次打开时所有对话均标记为未读，5–10个早期对话永久保持未读。损害移动端用户对同步机制的信任。

5. **`hermes update` 网络脆弱性（#167855）：** 单个挂起的 git 探测导致整个更新中止，无重试或降级方案，在网络不稳定时造成更新失败。

### 满意度信号

- **v1.0.5 汇总补丁（358个 PR）** 作为跨 CLI、Desktop、Docker 和 Cloud 的综合补丁广受好评。
- **ContactDrive CRM 插件**的加入和 **looprunner** QA 自动化插件标志着第三方生态持续增长。
- 安全修复（CodeQL #2648、A2A 来源绑定）在主动推进。

---

## 8. 待办事项关注

### 需要维护者关注的长期待处理 / 高影响 Issue

| Issue | 存在时间 | 优先级 | 摘要 | 状态 |
|---|---|---|---|---|
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) | 约36天 | P2 | macOS 上15个 profile 导致 GIL 饥饿 | 开放中；需要根因分析 |
| [#141822](https://github.com/NousResearch/hermes-agent/issues/141822) | 约58天 | P2 | Discord 上人类消息在内部唤醒后饥饿 | 开放中；队列设计问题 |
| [#159035](https://github.com/NousResearch/hermes-agent/issues/159035) | 约25天 | P2 | Ark 防篡改警报在 v0.23.3 更新后无限循环 | 开放中；v0.23.0→v0.23.3 回归 |
| [#120250](https://github.com/NousResearch/hermes-agent/issues/120250) | 约85天 | P2 | 跨机器 DM 在过期后仍报告可能已投递 | 开放中；消息投递语义问题 |
| [#136583](https://github.com/NousResearch/hermes-agent/issues/136583) | 约67天 | P2 | 成本追踪忽略缺少 'pricing' 键的 `/models` 响应 | 开放中；计费可观测性缺口 |
| [#158047](https://github.com/NousResearch/hermes-agent/issues/158047) | 约27天 | P2 | CLI 启动在运行任何命令前耗时6–10秒 | 开放中；`hermes_bootstrap` 导入开销 |
| [#99566](https://github.com/NousResearch/hermes-agent/issues/99566) | 约108天 | P2 | 可信仓库的链接 git 工作树中项目技能不加载 | 开放中；信任身份不匹配 |
| [#103504](https://github.com/NousResearch/hermes-agent/issues/103504) | 约103天 | P3 | iOS companion 应用支持 CarPlay | 开放中；等待 iOS 26.4 API 时间线 |
| [#46337](https://github.com/NousResearch/hermes-agent/issues/46337) | 约186天 | P3 | Desktop 设置中支持自定义 STT/TTS/媒体提供商 UI | 开放中；长期 Settings 缺口 |

**待办评估：** 最早一批 P2 bug（95–108天）涉及核心信任/技能加载和跨机器消息语义——这些是架构层面的问题，不是快速修复能解决的。CLI 启动延迟（#158047，27天）和 GIL 饥饿（#153727，36天）属于性能回归，在提出修复方案前可能需要大量性能分析。建议维护者优先审视 #153727、#158047 和 #141822，因为它们影响核心可靠性和用户体验。

---

*日报基于 2026-12-17 NousResearch/hermes-agent 活动生成。所有 GitHub 链接均指向主仓库。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>The user wants me to translate the entire English technical report into Simplified Chinese. I need to translate all 8 sections while:
1. Preserving all Markdown structure
2. Keeping URLs, links, code references, numbers as-is
3. Using natural technical Chinese register
4. Not adding any preamble or explanation
5. No markdown fences around the whole output

Let me translate section by section:

Title and date: Keep as-is format, translate descriptive text

Section 1: Overview - translate the narrative portions
Section 2: Releases - simple, translate
Section 3: Project Progress - translate commentary
Section 4: Community Hot Topics - translate analysis and descriptions
Section 5: Bugs & Stability - translate
Section 6: Feature Requests & Roadmap Signals - translate analysis and predictions
Section 7: User Feedback Summary - translate all text in tables and descriptions
Section 8: Backlog Watch - translate descriptions

Let me do this carefully:
</think>


# IronClaw 项目日报

**日期：** 2026-12-17  
**仓库：** [nearai/ironclaw](https://github.com/nearai/ironclaw)

---

## 1. 今日概览

2026年12月17日，IronClaw 的活跃度处于较低水平。过去24小时内仅有 **1个开放 issues** 获得更新，**PR 活动为零**，无新版本发布。项目当前的核心工作仍集中在可插拔内存架构上，Issue #7664 正在追踪通过 MCP（Model Context Protocol）集成外部内存提供者的进展。较低的活跃度指标表明项目目前处于规划/稳定阶段，而非功能开发的活跃期。

---

## 2. 版本发布

过去24小时内 **无新版本发布**。

---

## 3. 项目进展

| 指标 | 数量 |
|--------|-------|
| PR 已合并/关闭（24h） | 0 |
| PR 新开（24h） | 0 |
| Issues 已关闭（24h） | 0 |

**评估：** 今日无代码合并。项目可能正在为即将推出的可插拔内存功能集进行评审和规划。

---

## 4. 社区热点

### 最活跃的 Issue

| # | 标题 | 作者 | 评论数 | 反应 | 状态 |
|---|-------|--------|----------|-----------|--------|
| [#7664](https://github.com/nearai/ironclaw/issues/7664) | Pluggable memory over MCP: wire the provider, land Mnesis as first consumer, publish the contract | serrrfirat | 3 | 0 👍 | 🟢 OPEN |

**分析：** 该 issue 代表了一项重要的架构增强，旨在使 IronClaw 的内存系统具备外部可配置能力。主要交付内容包括：

1. **`ironclaw_memory_mcp`**（PR #7661 - Draft）：将 IronClaw 内存映射到 MCP 接口的 Provider crate
2. **首个消费者：** 与 [Mnesis Core](https://github.com/neo-sky/mnesis-core) 的集成
3. **契约发布：** 为未来的内存提供者制定标准化接口

**底层需求：** 用户和开发者希望在会话间灵活存储和检索 AI 代理的记忆/上下文，期望从单体式存储转向可插拔的、可能是分布式的内存后端。

---

## 5. 缺陷与稳定性

过去24小时内 **无缺陷报告**。无崩溃报告或回归问题表明代码库健康状况良好。

---

## 6. 功能需求与路线图信号

### 活跃的功能需求

**Issue #7664 - 可插拔内存系统**  
*优先级指标：* 增强功能（架构级别）  
*路线图信号：* 🔴 高优先级（自2026年8月起追踪，现已激活）

**预测的后续步骤：**
- 合并 `ironclaw_memory_mcp` provider crate（PR #7661）
- Mnesis Core 集成测试
- 契约/API 文档发布
- 可能纳入下一个次版本发布

---

## 7. 用户反馈摘要

基于 issue 追踪模式和功能讨论：

| 主题 | 信号 | 解读 |
|-------|--------|----------------|
| **可扩展性** | 对可插拔架构有强烈兴趣 | 用户希望超越内置内存实现进行定制 |
| **外部集成** | Mnesis Core 合作 | 社区验证 MCP 方法用于内存的可行性 |
| **文档需求** | 契约发布待定 | 第三方提供者需要清晰的 API 契约 |

**已识别的痛点：**
- 当前内存系统可能耦合度过高，限制了部署灵活性
- 缺乏替代存储后端的标准化接口

---

## 8. 待办事项关注

### 需要维护者关注的问题

| Issue | 存在时间 | 状态 | 优先级 | 备注 |
|-------|-----|--------|----------|-------|
| [#7664](https://github.com/nearai/ironclaw/issues/7664) | ~126 天 | OPEN | 增强功能 | 追踪可插拔内存；等待 PR #7661 评审 |

**建议：** 优先评审 draft PR #7661 以推进可插拔内存计划。此阻塞项已处于 draft 状态，代表了重要的架构改进。

---

## 汇总指标

| 类别 | 数值 |
|----------|-------|
| 活跃 Issues（24h） | 1 |
| 已合并 PRs（24h） | 0 |
| 新版本发布 | 0 |
| 开放 Issues（总计） | 1 |
| 开放 PRs（总计） | 0 |

**项目健康度：** 🟡 中等 — 短期活跃度较低，但有意义的架构工作正在进行中。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate a technical report from English to Simplified Chinese. Let me analyze the content carefully:

1. This is a GitHub project digest for "QwenPaw" (agentscope-ai/QwenPaw)
2. It's dated 2026-12-17
3. It contains:
   - An overview of the day's activity
   - Release information
   - Project progress (merged and open PRs)
   - Community hot topics (most-discussed issues and PRs)
   - Bugs & stability section
   - Feature requests & roadmap signals
   - User feedback summary
   - Backlog watch section

Key rules:
- Output ONLY the translation, no preamble or explanation
- Preserve Markdown structure exactly (headings, tables, lists, etc.)
- Keep URLs, link targets, code spans, code blocks, numbers, dates verbatim
- Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
- Keep issue/PR references like #12345 as-is
- Use natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

Title: QwenPaw Project Digest — 2026-12-17
→ QwenPaw 项目日报 — 2026-12-17

I need to be careful with:
- Technical terms that have established Chinese translations
- Project-specific terminology
- Table formatting
- Emoji preservation
- Code references

Let me go through this systematically.
</think>


# QwenPaw 项目日报 — 2026-12-17

## 1. 今日概览

QwenPaw 在 2026-12-17 保持了极高的开发活跃度，过去 24 小时内更新了 **31 个 issue 和 41 个 PR**——这种激增表明要么是针对性的 bug 修复冲刺，要么是季度末的稳定化冲刺。**本日无新版本**发布，但 **17 个 PR** 进入合并/关闭状态，其中多项修复了桌面客户端和记忆子系统中长期存在的稳定性问题。社区参与度依然强劲，出现了多位首次贡献者，以及涉及 channels、console、providers 和 plugins 的跨组件 PR。项目整体健康，但承压明显：积压的 bug 中有部分从八月就存在至今仍在修复中，且多个 Hub 2.3.0 升级回归问题浮出水面，表明近期的发版兼容性工作仍在成熟过程中。

## 2. 版本发布

**本日无新版本**发布。当前最新的稳定版本仍为 **v2.3.1**（Docker 镜像 `agentscope/qwenpaw:v2.3.1`）。**2.3.0.post1** 版本仍显示升级路径回归问题（见 §5）。

## 3. 项目进展

以下 PR 今日有所推进或已关闭：

| PR | 作者 | 描述 | 影响 |
|----|--------|-------------|--------|
| [#8398](https://github.com/agentscope-ai/QwenPaw/pull/8398) 🔒 已合并 | jinglinpeng | `fix(desktop)`：加速冷启动，恢复冻结的 WebView | **高** — 解决 #8115（11秒启动页卡死、WebView2 崩溃） |
| [#7794](https://github.com/agentscope-ai/QwenPaw/pull/7794) 🔒 已合并 | lorenzozanee | `feat(providers)`：添加 DeepSeek V4 Flash 能力（1M token 上下文） | 功能 — 新模型支持 |
| [#7795](https://github.com/agentscope-ai/QwenPaw/pull/7795) 🔒 已合并 | lorenzozanee | `fix(skills)`：扩展多 Agent 协作触发关键词 | 用户体验 — 技能选择更精准 |
| [#9266](https://github.com/agentscope-ai/QwenPaw/pull/9266) 🔒 已合并 | pulkitchowdry | `fix(plugins)`：防止 `register()` 修改已解析的 manifest | **Bug** — 插件重装/更新失败 |
| [#9307](https://github.com/agentscope-ai/QwenPaw/pull/9307) 📝 开放 | Leirunlin | `feat(local-models)`：升级 llama.cpp 至 v1.1.1，支持 Flash/Piccolo | 性能 — 包含 Metal 修复 |
| [#9306](https://github.com/agentscope-ai/QwenPaw/pull/9306) 📝 开放 | hongxicheng | `fix(channels)`：跨 RPC 分类出站目标错误 | **关键** — 修复无限重试循环 |
| [#9309](https://github.com/agentscope-ai/QwenPaw/pull/9309) 📝 开放 | hongxicheng | `fix(channels)`：可重放的出站目标 + `prepare_replay` | **关键** — 配合 #9306 |
| [#9325](https://github.com/agentscope-ai/QwenPaw/pull/9325) 📝 开放 | Minyaun | `fix(channels)`：对原始完成回复遵守 thinking 可见性 | **Bug** — SIP worker 曾将推理内容读作语音 |
| [#9324](https://github.com/agentscope-ai/QwenPaw/pull/9324) 📝 开放 | zhangkom | `fix(console)`：容忍旧版后端 catalog 响应 | **Hub 兼容性** — 修复 #9316 |
| [#9322](https://github.com/agentscope-ai/QwenPaw/pull/9322) 📝 开放 | lumpen-mya | `fix(cli)`：在更新端口检查前验证 QwenPaw 身份 | **Bug** — 误报端口冲突 |
| [#9313](https://github.com/agentscope-ai/QwenPaw/pull/9313) 📝 开放 | BeiMu-new | `fix(memory)`：使记忆索引维护变为 single-flight | 并发 — 防止双重重索引 |
| [#9308](https://github.com/agentscope-ai/QwenPaw/pull/9308) 📝 开放 | zhangkom | `fix(chats)`：保留旧版转录迁移顺序 | 数据完整性 — 修复 #9302 |
| [#9305](https://github.com/agentscope-ai/QwenPaw/pull/9305) 📝 开放 | jinglinpeng | `fix(console)`：启动时按就绪顺序加载插件 | **Bug** — 冷启动时插件面板空白 |
| [#9269](https://github.com/agentscope-ai/QwenPaw/pull/9269) 📝 开放 | Minyaun | `fix(providers)`：接受 SiliconFlow `pk-` 格式 API 密钥 | **Bug** — 新密钥格式被拒绝 |

**值得注意**：PR #9306 和 #9309 构成 Issue #9216（出站错误分类错误导致无限重试循环和消息无法重放）的两阶段修复——两者均处于开放状态，且看起来已接近可合并状态。桌面冷启动修复（#8398）关闭具有重要意义，考虑到 #8115 的严重程度和持续时间。

## 4. 社区热点

### 讨论最多的 Issue

1. **[#7363](https://github.com/agentscope-ai/QwenPaw/issues/7363)** — **同步调用冻结事件循环；超时永不触发**（7 条评论，已关闭）  
   *根本原因*：Windows 桌面端异步事件循环中的同步阻塞，导致 118–135 秒的启动卡顿和消息发送冻结。今日已关闭——可能由 #8398 解决。

2. **[#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882)** — **长期记忆的引用计数归档**（4 条评论，开放）  
   *信号*：用户反映 Agent"总是忘记"重要信息，而过时条目堆积。精炼的长期记忆缺乏 TTL、引用追踪和衰减机制。这是一个路线图级别的记忆架构提案，与 README 中"永不遗忘"承诺相关。

3. **[#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)** — **将 harness 生成的文件隔离到 `.qwenpaw/` 目录**（3 条评论，开放）  
   *信号*：QwenPaw harness 在项目根目录洒落内部文件；用户希望工作区干净隔离。常见的开发者体验诉求。

4. **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)** — **压缩触发器对 CJK 密集上下文少算了 5–7 倍**（2 条评论，开放）  
   *信号*：一个 42 条消息的会话膨胀到 349 万 token（超出模型上下文 13 倍），因 CJK 文本 token 计数缺陷导致 68 次连续请求失败。对非英语部署场景影响严重。

### 讨论最多的 PR

- **[#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207)** — `feat(console)`：完成后台任务生命周期（XXXL 规模，审查中 6 天）  
  这是一个将模块级任务字典替换为持久化任务对象的大型架构 PR——预计将稳定控制台中所有后台作业管理。

- **[#9082](https://github.com/agentscope-ai/QwenPaw/pull/9082)** — `feat(console)`：添加欢迎页外观设置页（审查中）  
  来自 #8732 的用户自定义需求；标志着在 onboarding/UI 打磨上的投入。

**透露的深层需求**：(a) 长会话场景下的记忆可靠性和上下文管理，尤其是多语言；(b) 桌面端启动性能和 WebView 稳定性；(c) 项目卫生整洁（harness 文件隔离、插件状态管理）；(d) Hub 升级路径的健壮性。

## 5. Bug 与稳定性

按用户影响范围和严重程度排序：

| 严重度 | Issue | 描述 | 修复 PR | 状态 |
|----------|-------|-------------|--------|--------|
| 🔴 严重 | [#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216) | 出站错误分类错误 → 无限重试循环；停放消息无法重放 | [#9306](https://github.com/agentscope-ai/QwenPaw/pull/9306), [#9309](https://github.com/agentscope-ai/QwenPaw/pull/9309) | 开放 |
| 🔴 严重 | [#7363](https://github.com/agentscope-ai/QwenPaw/issues/7363) | 同步调用冻结事件循环（Windows 桌面）；超时失效 | [#8398](https://github.com/agentscope-ai/QwenPaw/pull/8398) | **已合并** |
| 🔴 严重 | [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | CJK token 少算 → 上下文膨胀 → 68 次连续请求失败 | 无 | 开放 |
| 🟠 高 | [#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310) | MCP stdio 首次连接超时后永久禁用客户端（无自动重试） | 无 | 开放 |
| 🟠 高 | [#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316) | Hub 2.3.0 console 调用 `/api/agents/backends`；旧版运行时返回 404 | [#9324](https://github.com/agentscope-ai/QwenPaw/pull/9324) | 开放 |
| 🟠 高 | [#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318) | 2.3.0 拒绝 hub.yaml 中的 `runtime.docker.gpu`，移除 GPU 直通 | 无 | 开放 |
| 🟠 高 | [#9319](https://github.com/agentscope-ai/QwenPaw/issues/9319) | 升级运行时镜像后重建 `workspace/plugin_runtime`，PawApps 失败 | 无 | 开放 |
| 🟠 高 | [#9320](https://github.com/agentscope-ai/QwenPaw/issues/9320) | `qwenpaw update` 硬编码端口 8088 探测 → 误报；uv venv 缺少 pip | [#9322](https://github.com/agentscope-ai/QwenPaw/pull/9322) | 开放 |
| 🟠 高 | [#9265](https://github.com/agentscope-ai/QwenPaw/issues/9265) | 插件重装/更新失败，工具含 `config_fields` 时报 `DEPENDENCY_ORIGIN_INVALID` | [#9266](https://github.com/agentscope-ai/QwenPaw/pull/9266) | **已合并** |
| 🟡 中 | [#9302](https://github.com/agentscope-ai/QwenPaw/issues/9302) | 旧版迁移在近期消息之后追加保留期前的历史 → 对话看起来结束于数周前 | [#9308](https://github.com/agentscope-ai/QwenPaw/pull/9308) | 开放 |
| 🟡 中 | [#7841](https://github.com/agentscope-ai/QwenPaw/issues/7841) | 桌面端 Console 在后端就绪前渲染 → 模型/插件面板空白 | [#9305](https://github.com/agentscope-ai/QwenPaw/pull/9305) | 开放 |
| 🟡 中 | [#9314](https://github.com/agentscope-ai/QwenPaw/issues/9314) | SiliconFlow 新版 `pk-` API 密钥在连接测试前被拒绝为无效 | [#9269](https://github.com/agentscope-ai/QwenPaw/pull/9269) | 开放 |
| 🟡 中 | [#9303](https://github.com/agentscope-ai/QwenPaw/issues/9303) | 回合启动期间发送消息 → 原始"no_active_turn"提示；无引导回退 | 无 | 开放 |
| 🟡 中 | [#9325](https://github.com/agentscope-ai/QwenPaw/issues/9325) | SIP 通道在 `show_thinking=false` 时仍说出思考内容 | [#9325](https://github.com/agentscope-ai/QwenPaw/pull/9325) | 开放 |

**总结**：2 个严重 Bug 本日已合并/修复；3 个严重/open 中；7 个高严重度问题活跃，其中 4 个已有开放修复 PR。Hub 2.3.0 升级路径正在产生多个回归问题（GPU 配置、后端 catalog、运行时 workspace 重建），表明兼容性测试存在缺口。

## 6. 功能需求与路线图信号

| 需求 | Issue | 评论数 | 可行性 |
|---------|-------|----------|-----------|
| **长期记忆引用计数归档**，含 TTL 和衰减 | [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | 4 | **高** — 直接兑现 README 承诺；与 #7571 相关 |
| **官方移动端应用**（至少 Android） | [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) | 3 | 中 — 社区需求存在；需要专职维护 |
| **OpenAI Responses API 续传**（节省带宽的会话恢复） | [#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117) | 2 | **高** — 解决图片密集型工作流的真实带宽问题 |
| **技能目录预算/诊断及按需加载** | [#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323) | 1 | **高** — 89 个技能 → 每回合 22.6k catalog 开销；可量化 |
| **欢迎页外观设置页**（自定义问候语/描述） | #8732 → [#9082](https://github.com/agentscope-ai/QwenPaw/pull/9082) | — | **进行中** |
| **Harness 文件隔离**到 `.qwenpaw/` | [#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) | 3 | 中 — 开发者体验；实现简单 |
| **基于插件的外部记忆系统集成** | [#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439) | 2 | 低至中 — 需要架构决策 |

**预判**：技能目录预算系统（#9323）和 Responses API 续传（#9117）有望成为近期目标，考虑到其可衡量的性能影响。记忆归档（#8882）是更深的架构变更，可能出现在 v2.4.x 路线图中。

## 7. 用户反馈摘要

**痛点：**
- **桌面冷启动体验差**：用户反馈 11–25 秒卡顿、WebView2 崩溃、后端完全初始化前 UI 降级（#7363、#8115、#7841 中有多条报告）。#8398 合并应能解决此问题；需要用户测试验证。
- **Hub 2.3.0 升级破坏现有配置**：多位用户在运行时升级后遇到 `runtime.docker.gpu` 拒绝、后端 catalog 404 和 PawApp 失败（#9316、#9318、#9319）。这表明 Hub 配置层缺少向后兼容性测试。
- **CJK 上下文计量存在缺陷**：一位用户因 CJK 文本 token 少算问题连续丢失 68 次请求（#9295）——影响所有非拉丁语系用户的系统性故障。
- **MCP 客户端首次连接失败后静默**：一次 MCP 连接失败后永久禁用客户端且无自动重试（#9310），破坏多 MCP 工作流。

**正面信号：**
- QwenPaw harness 整体评价良好（#9070 作者表示"我非常喜欢使用 QwenPaw harness"）
- 新增 DeepSeek V4 Flash 支持（#7794），1M token 上下文，满足企业长上下文需求
- 多 Agent 协作技能触发器优化（#7795）——首轮技能发现更精准
- 社区新贡献者（#9266）成功修复了插件 manifest 变更问题

**观察到的使用场景：**
- DevOps 工作流，跨 4 个 provider 的 12 模型降级链
- 大规模图像迭代与多轮修正（#9117 的带宽驱动因素）
- SIP 语音通道部署（TTS、实时语音）
- 企业 Hub 部署，Docker 配置器和 GPU 直通
- Terraform CLI 自动化

## 8. 积压追踪

缺少近期活动或维护者关注的重要 Issue 或 PR：

| 条目 | 时长 | Issue/PR | 问题 | 建议 |
|------|-----|----------|---------|----------------|
| 记忆"遗忘"问题 | 7 个月 | [#7571](https://github.com/agentscope-ai/QwenPaw/issues/7571)（#8882 中引用） | 用户反馈 Agent 丢失重要上下文；根本原因是精炼记忆缺少 TTL/衰减机制 | 需要给出路线图信号；#8882 是架构提案 |
| 全量备份极慢 | 7 个月 | [#4678](https://github.com/agentscope-ai/QwenPaw/issues/4678)（仍开放） | 800MB+ 数据耗时数分钟；已识别并行化机会但从未处理 | 应打 `help wanted` 标签或指定负责人 |
| 外部记忆插件集成 | 约 7 个月 | [#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439) | 第三方记忆系统钩子的架构问题；未获回应 | 需要维护者做出决定/回复 |
| CJK token 少算 | 新 | [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | 对非英语部署影响严重；尚无修复 PR；全局影响压缩触发 | 高优先级；可能是分词器配置一行代码的问题 |
| MCP 客户端无自动重试 | 约 1 个月 | [#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310) | 单次失败永久禁用客户端；影响多 MCP 配置 | 需要指定负责人 |
| Hub GPU 配置回归 | 1 天 | [#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318) | 2.3.0 升级后现有 GPU 直通失效；无修复 PR | 近期发版引入的回归；需要热修复 |
| `pull_request_target` CI 失败 | 约 11 天 | [#9095](https://github.com/agentscope-ai/QwenPaw/issues/9095) | 所有 PR 工作流启动时失败，`startup_failure`，0 个任务运行；分支保护无法生效 | 影响所有贡献者；未见修复 PR |

**注意**：Issue #9095（`pull_request_target` 工作流失败）对项目健康影响尤为严重——它阻断了所有外部贡献者的 CI 检查运行。如果不解决，将压制社区参与。Issue [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976)（移动端应用）开放 3 个月未获路线图回应，可能影响用户预期。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this technical report about ZeroClaw project into Simplified Chinese. Let me carefully translate it while following the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, code references as-is
4. Keep project names, repo slugs, usernames, version tags, file paths in original form
5. Use natural technical Chinese register

Let me translate section by section:

Title: "ZeroClaw Project Digest — 2026-12-17"
Translation: "ZeroClaw 项目简报 — 2026-12-17"

Let me go through each section carefully.
</think>


# ZeroClaw 项目简报 — 2026-12-17

## 1. 今日概览

ZeroClaw 过去 24 小时内保持高开发活跃度，共处理 50 个 PR 更新和 21 个 issue。过去一天无新版本发布。项目正积极推进多项大型功能，包括私有 webapp 聊天频道、带定时保留策略的 Hindsight 记忆系统，以及持续改进中的 Goal 框架（当前提案进度 9/12）。安全相关工作占比较大，OIDC 令牌刷新处理和守护进程持有刷新授权正在推进中。记忆子系统的 bug 修复最为活跃，当前有三个并行修复正在处理 SQLite 和 Qdrant 后端的数据完整性问题。

---

## 2. 版本发布

**无。** 过去 24 小时内无新版本发布。

---

## 3. 项目进展

### 本日合并/关闭的 PR

| PR | 标题 | 状态 |
|----|------|------|
| [#13422](https://github.com/zeroclaw-labs/zeroclaw/pull/13422) | refactor(runtime): decouple skills from agent and core tools | **已关闭** |
| [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) | feat(runtime): opt-in turn-end summary compaction | **已关闭** |

**PR #13422**（2026-12-17 合并）：成功将四个 skill 工具实现（`read_skill.rs`、`skill_http.rs`、`skill_manage.rs`、`skill_tool.rs`）迁移至 `crates/zeroclaw-runtime/src/skills/tools/` 目录下，同时保持向后兼容的公开重导出。此解耦提升了运行时的模块化程度，减少了跨 crate 依赖。

**PR #13123**（2026-12-17 合并）：添加了可选的轮次末摘要压缩功能——当一轮输入达到上下文预算的 `context_compression.threshold_ratio` 时，最早的完整轮次会被摘要而非直接丢弃，从而保留了对话的连续性。

### 推进中的重要开放 PR

| PR | 标题 | 规模 | 关键领域 |
|----|------|------|----------|
| [#13462](https://github.com/zeroclaw-labs/zeroclaw/pull/13462) | feat(zerocode): add shared OIDC token refresh and resume handling | XL | 安全/认证 |
| [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) | feat(sessions): add persistent session prompt attachments | XL | 核心/Sessions |
| [#13369](https://github.com/zeroclaw-labs/zeroclaw/pull/13369) | feat(memory): add Hindsight with standalone, scheduled retention | XL | 记忆 |
| [#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313) | feat(channels): add private webapp chat channel (MVP) | XL | 频道 |
| [#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330) | feat(channels): add PWA capability to the web chat | XL | 频道 |
| [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399) | fix(memory): prevent reindex from restoring cleared SQLite memories | M | 记忆 |
| [#13393](https://github.com/zeroclaw-labs/zeroclaw/pull/13393) | fix(memory): allow in-place SQLite updates at category/namespace limits | M | 记忆 |
| [#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121) | feat(channels): fold message text into outbound media captions | L | 频道 |

**PR #13462**（2026-12-17 开启）：在 `WssRoute` 和 `RpcClient` 上引入单一共享可刷新令牌源（`AuthTokenSource`），将首次连接、重连、直接探测、主动刷新和会话中恢复统一为单一规范源。这是 OIDC 设备会话的关键安全增强。

**PR #13313、#13330、#13316、#13315**：协同系列，添加私有 webapp 聊天频道及 PWA 安装支持、可配置的历史保留策略（默认 24 小时，范围 1 小时至 7 天），以及 Agent 回复的 Markdown 渲染。

**PR #13369**：实现 Hindsight 记忆后端，包含隔离的 agent/principal 存储区、召回、反思和标准记忆工具，在配置的时段内通过专用 SQLite 队列执行定时提取。

---

## 4. 社区热点话题

### 评论最活跃的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 优先级 | 领域 |
|-------|------|--------|--------|------|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | [Bug]: stopping agent mid-work erases tool calls and thinking from context | 10 | P1 | 运行时 |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | Restore proactive token-budget context compaction | 6 | P1 | 架构 |
| [#11553](https://github.com/zerocclaw-labs/zeroclaw/issues/11553) | [Feature]: Merge split inbound messages reliably | 4 | P2 | 架构 |
| [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) | [Feature]: OpenAI-compatible images endpoint for `image_gen` | 3 | — | 工具 |
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | [Feature]: Switch agent models and update live settings on V4 | 2 | — | 配置 |

**分析：**

**#8794**（自 2026-07-07 起开放）持续是讨论最多的 issue，表明 web 仪表板的停止行为存在持续性问题。用户反馈在中断 agent 任务时，工具调用和推理过程会从上下文中完全消失，使得该步骤看起来从未发生。核心需求是可靠的任务中断并完整保存状态——这是交互式 AI agent 的核心用户体验预期。

**#10780** 追踪的是 v0.8.5 移除 `context_compression` 后导致的前摄式 token 预算驱动上下文压缩功能丢失。社区正在推动恢复这一能力，该功能直接影响长时间对话的质量和成本管理。这是一起影响大规模用户的高风险架构回退。

**#11553** 解决多消息分片传递问题（尤其是来自 Signal 的消息），需要在各频道实现去抖动逻辑，保留所有附件而非仅保留首条消息的附件。这反映了真实多平台部署场景中的挑战。

---

## 5. Bug 与稳定性

### 关键 Bug（S0–S1）

| Issue | 标题 | 严重级别 | 存在时间 | 状态 |
|-------|------|----------|----------|------|
| [#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) | Qdrant memory update deletes old note before writing new one | **S0** | 3 天 | 开放 |
| [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) | Gemini top-level tool arguments silently discarded | **S1** | 1 天 | 开放 |
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Stopping agent mid-work erases tool calls and thinking | **S1** | 5+ 个月 | 开放 |
| [#13259](https://github.com/zeroclaw-labs/zeroclaw/issues/13259) | `zeroclaw` shell tool uses `~/.zeroclaw` instead of agent's config dir | **S2** | 6 天 | 开放 |

**#13377 — S0 数据丢失风险：** Qdrant 后端在写入前执行删除操作，造成竞态条件，失败的写入会导致数据永久丢失。标记为 S0（数据丢失/安全风险），需要立即处理。**目前尚无修复 PR。**

**#13458 — S1 工作流阻塞：** 使用 Gemini provider 且以 prompt 方式调用工具时，返回在顶层而非嵌套在 `arguments` 下的工具参数会被静默丢弃，导致工具执行完全失败。**目前尚无修复 PR。**

### 修复中的值得关注的 Bug

| PR | 标题 | 修复的问题 |
|----|------|------------|
| [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399) | fix(memory): prevent reindex from restoring cleared SQLite memories | [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) |
| [#13393](https://github.com/zeroclaw-labs/zeroclaw/pull/13393) | fix(memory): allow in-place SQLite updates at category/namespace limits | [#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) |

**PR #13399** 修复了一个 bug：`memory clear --yes` 报告成功后清空了数据库，但随后执行的 `memory reindex` 会从旧快照中恢复已清除的条目——违背了用户明确的清除意图。

**PR #13393** 修复了配额执行问题：当类别或命名空间达到条目上限后，对现有键的原地更新会被错误地拒绝。

### 其他活跃的 Bug 报告

| Issue | 标题 | 严重级别 | 涉及组件 |
|-------|------|----------|----------|
| [#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) | Concurrent memory stores can exceed `max_entries_per_category` | S2 | 记忆 |
| [#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390) | Markdown memory backend reads wrong `data_dir` | S2 | 记忆 |
| [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) | UTF-16LE daily log breaks Markdown memory list | S2 | 记忆 |
| [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) | `memory clear` empties SQLite but `memory reindex` restores entries | S2 | 记忆 |
| [#13259](https://github.com/zeroclaw-labs/zeroclaw/issues/13259) | Shell tool uses wrong config dir for `zeroclaw` commands | S2 | 工具 |
| [#13154](https://github.com/zeroclaw-labs/zeroclaw/issues/13154) | Shell policy refuses quoted heredocs with special characters | S2 | 安全/沙箱 |
| [#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) | PairingDialog caps at 6 digits while policy defaults to 32 | S2 | Web |
| [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) | Retrying older release can downgrade Scoop bucket | S2 | CI |

---

## 6. 功能请求与路线图信号

### 高优先级功能请求

| Issue | 标题 | 优先级 | 信号 |
|-------|------|--------|------|
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | Restore proactive token-budget context compaction | P1 | 社区诉求，v0.8.5 回退 |
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | Switch agent models and update live settings on V4 | — | v0.9.2 目标，schema V4 |
| [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) | OpenAI-compatible images endpoint for `image_gen` | — | 自托管图片服务支持 |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) | Merge split inbound messages reliably | P2 | Signal 频道分片问题 |
| [#13452](https://github.com/zeroclaw-labs/zeroclaw/issues/13452) | Add copy button to code blocks in dashboard chat | — | 仪表板 UX 改进 |

### 路线图对齐的 PR（审核中）

| PR | 标题 | 路线图阶段 |
|----|------|------------|
| [#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886) | feat(goal): enforce tool pairing and foreground child fences | Goal V1 提案 9/12 |
| [#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885) | feat(goal): fence live policy cutovers | Goal V1 提案 8/12 |
| [#13371](https://github.com/zeroclaw-labs/zeroclaw/pull/13371) | feat(goal): pause on ask_user and let ZeroCode users select answer | Goal V1 集成 |
| [#13373](https://github.com/zeroclaw-labs/zeroclaw/pull/13373) | fix(goal): give worker turns ordinary session context | Goal V1 集成 |
| [#13092](https://github.com/zeroclaw-labs/zeroclaw/pull/13092) | fix(goal): collect small post-publication fixes | Goal V1 清理 |
| [#12995](https://github.com/zeroclaw-labs/zeroclaw/pull/12995) | feat(goal): edit objectives and start paused | Goal V1 目标 |

**下版本（v0.9.2）预测：** 预计 Goal 框架将有重大进展（提案 8-9/12 可能落地），支持运行时模型切换，可能包含新 webapp 聊天频道的 MVP。鉴于其 P1 优先级和活跃追踪状态，上下文压缩恢复功能可能被打包一并发布。

---

## 7. 用户反馈摘要

### 从 Issue 中识别的痛点

**Agent 中断可靠性（#8794）：** 用户反映在任务中途停止 agent 后，工作进度完全丢失——工具调用和推理过程被擦除而非保留。这削弱了对停止机制的信任，也为交互式调试或任务管理带来糟糕的体验。

**记忆后端脆弱性：** 多份报告（#13377、#13379、#13390、#13389、#13412）指出记忆子系统的原子性、路径解析、编码处理和配额执行存在粗糙边缘。依赖记忆实现持久上下文的用户报告了意外数据丢失或行为不一致的情况。

**Shell 工具配置隔离（#13259）：** 使用自定义 `--config-dir` 运行 ZeroClaw 时，`shell` 工具执行 `zeroclaw` 命令并不遵循此配置，而是回退到 `~/.zeroclaw`。这破坏了多租户或沙箱化部署。

**仪表板配对 UX（#12783）：** Web 仪表板的 PairingDialog 即使默认配对策略发放 32 位字母数字验证码，也显示"6 位验证码"占位文本并强制 `maxLength={6}`，造成用户困惑。

### 正面信号

- PR #13313-#13330 系列活跃，表明社区对支持 PWA 的自托管私有聊天选项有强烈需求。
- PR #13123（轮次末摘要压缩）成功合并，解决了长时间对话处理方面的长期诉求。
- Goal 框架持续吸引大量贡献，表明社区对其长期架构的投入。

---

## 8. 积压待办关注

### 需要维护者关注的长期待办 Issue

| Issue | 标题 | 存在时间 | 评论数 | 差距 |
|-------|------|----------|--------|------|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Stopping agent mid-work erases context | 5+ 个月 | 10 | 目前未看到清晰的解决路径 |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | Restore proactive token-budget context compaction | 3+ 个月 | 6 | 进行中但尚无 PR |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | Tracker: Daemon-held OIDC refresh grants (ADR-017) | 22 天 | 1 | PR #13462 正在解决 |

### 需要审核的停滞 PR

| PR | 标题 | 存在时间 | 状态 |
|----|------|----------|------|
| [#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886) | feat(goal): enforce tool pairing and foreground child fences | 约 2 个月 | Draft |
| [#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885) | feat(goal): fence live policy cutovers | 约 2 个月 | Draft |
| [#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) | docs(goal): document lifecycle and component ownership | 约 2 个月 | Draft |
| [#11888](https://github.com/zeroclaw-labs/zeroclaw/pull/11888) | test(goal): cover cross-surface Goal conformance | 约 2 个月 | Draft |

### 待确认的任务

| Issue | 标题 | 目的 |
|-------|------|------|
| [#11830](https://github.com/zeroclaw-labs/zeroclaw/issues/11830) | drop the whole-file digest of Stable workflow | 架构测试清理 |
| [#11829](https://github.com/zeroclaw-labs/zeroclaw/issues/11829) | confirm plugins run in notarized macOS desktop app | macOS 桌面兼容性 |
| [#11943](https://github.com/zeroclaw-labs/zeroclaw/issues/11943) | refuse Docker Publish dispatch to non-release tags | CI 安全强化 |

---

*本简报基于 ZeroClaw 项目数据（zeroclaw-labs/zeroclaw）生成，日期为 2026-12-17。所有 issue 和 PR 链接均指向项目 GitHub 仓库。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*