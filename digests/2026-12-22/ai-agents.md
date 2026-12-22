# OpenClaw 生态日报 2026-12-22

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-22 03:28 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Translate all the text content while preserving the Markdown structure exactly
2. Keep URLs, numbers, dates, issue/PR references, usernames, version tags as-is
3. Use natural technical Chinese, the register of a Chinese developer newsletter
4. Output ONLY the translation - no preamble, no explanation, no markdown fences

Let me translate section by section:

Title: "OpenClaw Project Digest — 2026-12-22" → "OpenClaw 项目速报 — 2026-12-22"

Section 1: "Today's Overview" → "今日概览"

Then translate the content naturally...

Let me work through this carefully, maintaining the exact structure.
</think>


# OpenClaw 项目速报 — 2026-12-22

---

## 1. 今日概览

2026 年 12 月 22 日，OpenClaw 保持 **高强度活跃**，过去 24 小时内有 500 条 issue 和 500 条 PR 发生更新。合并了 431 个 pull request、关闭了 76 个 issue，合并节奏相当激进。今日发布了三个新版本——包括稳定版 v2026.12.17（241 次提交、199 个 PR、88 位贡献者）和一个扩展稳定版的网关 LTS（v2026.11.34）。社区参与度依然高涨，多个 P1 缺陷正在积极跟进，包括 Claude CLI 认证回归和消息投递问题。本期速报揭示项目在多渠道可靠性、会话状态管理和跨平台语音集成方面持续发力。

---

## 2. 版本发布

### v2026.12.18-beta.3
**Beta 版本**，聚焦韧性改进。

| 功能 | 详情 |
|---------|---------|
| **配额降级兜底** | 当模型配额耗尽时，兼容的备用模型从已记录的工具执行结果处恢复，避免重复已完成的工作，不丢失委托任务状态。（#227712, #227348）—— 感谢 @VACInc 和 @daniel-lxs |
| **网关重启处理** | 改进了网关重启后超时单次请求的恢复逻辑 |

**链接：** [版本说明](https://docs.openclaw.ai/releases/2026.12.18-beta.3) | [GitHub Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.3)

---

### v2026.12.17
**稳定版** —— 本周期内分量最重的更新。

| 指标 | 数值 |
|--------|-------|
| 提交次数 | 241 |
| Pull Request | 199 |
| 贡献者 | 88 |

**亮点：** 完整变更日志见版本说明和文档。本版包含 beta 通道的关键修复和新功能。

**链接：** [版本说明](https://docs.openclaw.ai/releases/2026.12.17) | [GitHub Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.17)

---

### v2026.11.34
**仅网关 `extended-stable` 版本**（相当于 LTS）。

| 属性 | 详情 |
|-----------|---------|
| 类型 | 仅网关 |
| 稳定级别 | 扩展稳定版（LTS） |
| 内容 | 11 月 2026 基线 + 关键安全更新、可靠性和性能修复、新模型支持 |

**链接：** [GitHub Release](https://github.com/openclaw/openclaw/releases/tag/v2026.11.34)

---

## 3. 项目进展

### 今日合并/关闭的 PR（431 个）

| PR | 作者 | 分类 | 影响范围 | 状态 |
|----|--------|----------|--------|--------|
| [#230005](https://github.com/openclaw/openclaw/pull/230005) | obviyus | gateway | 修复：保留的 continuation 导致已结束 caller 保持存活 | CLOSED |
| [#229984](https://github.com/openclaw/openclaw/pull/229984) | daniel-lxs | agents | 修复：Tool Search 批次限制处理 | CLOSED |
| [#229985](https://github.com/openclaw/openclaw/pull/229985) | daniel-lxs | core | 修复：定时任务失败路由至正确 webhook | CLOSED |
| [#229991](https://github.com/openclaw/openclaw/pull/229991) | joshavant | scripts | 修复：CI 拒绝 SQLite/mock 导出回归 | CLOSED |
| [#229836](https://github.com/openclaw/openclaw/pull/229836) | daniel-lxs | cli | 修复：网关启动日志未隐藏设置说明 | CLOSED |

### 待 review 的活跃 PR（重点选录）

| PR | 作者 | 规模 | 影响范围 | 描述 |
|----|--------|------|--------|-------------|
| [#229962](https://github.com/openclaw/openclaw/pull/229962) | roboclaw-bot | M | 用户体验摩擦 | 修复：在新建会话中查找并排序项目/最近文件夹 |
| [#229990](https://github.com/openclaw/openclaw/pull/229990) | Ade-hale | M | 会话状态 | 修复（cron）：在定时 agent turn 中展开显式 skill 引用 |
| [#229995](https://github.com/openclaw/openclaw/pull/229995) | daniel-lxs | M | 消息丢失 | 修复（tui）：Enter 后保留粘贴的图片并随下一条消息发送 |
| [#223276](https://github.com/openclaw/openclaw/pull/223276) | tideclaw-bot | M | 崩溃循环 | 修复：原地插件更新后保持 Codex 聊天可用 |
| [#229961](https://github.com/openclaw/openclaw/pull/229961) | jalehman | XL | 会话状态 | 修复：允许 OpenClaw ID v2 浏览器启动子会话 |
| [#229998](https://github.com/openclaw/openclaw/pull/229998) | VACInc | M | 用户体验摩擦 | 修复（tui）：在输入框上方展开表情建议 |
| [#229982](https://github.com/openclaw/openclaw/pull/229982) | shuisadev | S | 消息丢失 | 修复：使图片在运行中追问时对模型可见 |
| [#229299](https://github.com/openclaw/openclaw/pull/229299) | roboclaw-bot | XL | 用户体验摩擦 | 不要在 reload/聊天切换时重置实时 turn 计时器 |
| [#230000](https://github.com/openclaw/openclaw/pull/230000) | daniel-lxs | S | 用户体验摩擦 | 新增（knowledge）：为已连接插件建议 Scribe |

---

## 4. 社区热点话题

### 评论最多的 Issue（按评论数排序）

| # | Issue | 作者 | 评论数 | 优先级 | 核心主题 |
|---|-------|--------|----------|----------|-----------|
| [#167609](https://github.com/openclaw/openclaw/issues/167609) | Code Mode 将 guest-script TypeError 报告为 internal_error | potterdigital | 20 | P2 | **来宾脚本与宿主失败的区分** |
| [#158144](https://github.com/openclaw/openclaw/issues/158144) | 长生命周期会话被锁定在周限额 profile | Oldrich333 | 11 | P2 | **认证 profile  failover 失效** |
| [#202001](https://github.com/openclaw/openclaw/issues/202001) | Prompt 缓存因系统提示各段变更而失效 | BigDaddy-Dev | 11 | P2 | **缓存失效导致历史重写** |
| [#206030](https://github.com/openclaw/openclaw/issues/206030) | 迁移后回收无法排空转录本积压 | longerian | 9 | P1 | **迁移导致会话数据库降级**（已 CLOSED） |
| [#193355](https://github.com/openclaw/openclaw/issues/193355) | GPT-Live Mac Talk 以 ChatGPT 而非 agent 身份回答 | clawSean | 9 | P2 | **语音身份配置被忽略** |
| [#192088](https://github.com/openclaw/openclaw/issues/192088) | config.patch 缺少重启相关文档 | saftall | 9 | P2 | **网关意外重启行为** |

### 深层需求分析

**1. 错误透明性（#167609）**
用户需要明确区分内部错误和用户脚本故障。目前来宾 TypeError 与宿主失败无法区分，迫使人工排查。

**2. 智能认证 failover（#158144）**
长生命周期会话应在周限额用尽时自动切换到下一个可用认证 profile，而不是每轮都回落至模型默认值。

**3. Prompt 缓存可靠性（#202001）**
系统提示各段变更不必要地使缓存失效，导致性能下降和诊断困惑。用户希望在多轮对话中保持稳定的摘要值。

**4. 语音身份保持（#193355）**
GPT-Live Mac Talk 用户期望配置的 agent 身份得以保持，而不会被通用的 ChatGPT 响应覆盖。

---

## 5. Bug 与稳定性

### P0/P1 关键 Issue（活跃中）

| # | Issue | 严重级别 | 影响范围 | 状态 | 有修复 PR？ |
|---|-------|----------|--------|--------|---------|
| [#228360](https://github.com/openclaw/openclaw/issues/228360) | Claude CLI 在 2026.12.15-16 返回 third-party usage HTTP 400 | P1 | 认证提供商 | OPEN | 无 |
| [#156353](https://github.com/openclaw/openclaw/issues/156353) | 插件 reload 后聊天因转录本认领身份不匹配而失败 | P1 | 消息丢失、用户体验摩擦 | OPEN | 无 |
| [#213522](https://github.com/openclaw/openclaw/issues/213522) | WhatsApp 渠道每约 10 分钟断开（500 状态） | P1 | 消息丢失 | OPEN | 无 |
| [#117763](https://github.com/openclaw/openclaw/issues/117763) | reef：仅通知消息被过早确认 | P1 | 消息丢失 | OPEN | 无 |
| [#117770](https://github.com/openclaw/openclaw/issues/117770) | channels：持久化入口忽略 lane_key 导致消息丢失 | P1 | 消息丢失 | OPEN | 无 |
| [#226377](https://github.com/openclaw/openclaw/issues/226377) | WebChat 在繁忙 Codex 线程上重试 9 分钟 | P1 | 用户体验摩擦 | CLOSED | — |

### P2 值得关注 Bug（活跃中）

| # | Issue | 影响范围 | 时长 |
|---|-------|--------|-----|
| [#167609](https://github.com/openclaw/openclaw/issues/167609) | 来宾脚本 TypeError 与宿主失败无法区分 | 用户体验摩擦 | 约 74 天 |
| [#158144](https://github.com/openclaw/openclaw/issues/158144) | 会话被锁定在受限认证 profile | 会话状态、认证提供商 | 约 88 天 |
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | apply_patch 在部分失败时保留早期删除操作 | 数据丢失 | 约 142 天 |
| [#124390](https://github.com/openclaw/openclaw/issues/124390) | apply_patch 在 hunk 边界外重写字节 | 数据完整性 | 约 128 天 |
| [#216522](https://github.com/openclaw/openclaw/issues/216522) | 网关持续堆内存增长（约每小时 1 GiB） | 稳定性 | 约 13 天 |

### 回归预警

**#228360** — 在 2026.12.15 和 2026.12.16 版本上，全新 Claude CLI 会话因 HTTP 400 third-party usage 错误而失败。2026.11.1 版本正常工作。可能与 [#86761](https://github.com/openclaw/openclaw/issues/86761) 相关。

---

## 6. 需求提议与路线图信号

### 高参与度功能请求

| # | 请求 | 作者 | 评论数 | 影响范围 | 可能性 |
|---|---------|--------|----------|--------|------------|
| [#164954](https://github.com/openclaw/openclaw/issues/164954) | 语音通话范围的工具允许列表 + caller 身份传给 toolsBySender | saftall | 7 | 安全、用户体验 | 高 |
| [#200112](https://github.com/openclaw/openclaw/issues/200112) | 支持有界接受回执的小型 host 可恢复引导 | oshaughnessy-junior | 6 | 用户体验 | 中 |
| [#203793](https://github.com/openclaw/openclaw/issues/203793) | 在选择器中隐藏 model_not_found 的 picker 模型 | fionn77 | 5 | 用户体验摩擦 | 高 |
| [#198910](https://github.com/openclaw/openclaw/issues/198910) | 提供与发布版本匹配的离线迁移用合成示例 | oshaughnessy-junior | 5 | 其他 | 低 |

### 路线图信号分析

**语音通话工具作用域（#164954）** — 用户希望在使用电话时细粒度控制可用工具。当前 `realtime.toolPolicy` 枚举粒度过粗。这与企业安全需求方向一致。

**模型选择器清理（#203793）** — 用户对选择器中出现不可用模型感到沮丧。过滤不可用模型将显著减少摩擦。

**可恢复引导（#200112）** — 表明单 agent host 供应场景正在增长；用户需要更安全的可重复运行安装路径。

---

## 7. 用户反馈摘要

### 痛点

| 类别 | 证据 | 严重级别 |
|----------|----------|----------|
| **会话持久性** | 多个 issue（#156353、#158144、#206140）涉及 reload/turn 间的状态丢失 | 高 |
| **消息投递可靠性** | WhatsApp 断开（#213522）、Telegram 失败（#205113）、reef 仅通知丢失（#117763） | 高 |
| **认证 failover** | 会话困在受限 profile（#158144）、Claude CLI 回归（#228360） | 高 |
| **内存泄漏** | 网关堆内存增长（#216522）—— 报告约每小时 1 GiB | 中 |
| **CLI 用户体验** | 大剪贴板图片丢失（#229995）、表情建议遮挡输入（#229998） | 中 |
| **文档缺失** | config.patch 重启行为无文档（#192088） | 中 |

### 识别到的使用场景

- **语音集成**：macOS Talk（#193355）、Browser Talk（#203326）、Google realtime（#206188）
- **多渠道消息**：Matrix 投票（#229997）、飞书语音（#206791）、Telegram 直连（#205722）
- **定时自动化**：带 skill 引用的 cron（#229990）、webhook 投递（#229985）
- **跨平台**：Android/WearOS 实时通话（#218166）、iOS 文本换行（#203191）

### 满意度指标

- Beta 参与活跃（本周期 3 个版本）
- v2026.12.17 版本有 88 位贡献者
- 社区成员主动提交修复 PR（VACInc、daniel-lxs、Ade-hale）

---

## 8. 积压关注

### 长期未解决的重要 Issue（超过 60 天无定论）

| # | Issue | 时长 | 优先级 | 缺口 |
|---|-------|-----|----------|-----|
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | apply_patch 部分失败时保留已提交删除 | 142 天 | P0 | 需产品决策 |
| [#117763](https://github.com/openclaw/openclaw/issues/117763) | reef 仅通知消息被过早确认 | 142 天 | P1 | 需维护者 review |
| [#117770](https://github.com/openclaw/openclaw/issues/117770) | 持久化入口忽略 lane_key 导致消息丢失 | 142 天 | P1 | 需维护者 review |
| [#114893](https://github.com/openclaw/openclaw/issues/114893) | Cron webhook token 被发送至任意 delivery.to host | 147 天 | P2 | 安全，需安全 review |
| [#124390](https://github.com/openclaw/openclaw/issues/124390) | apply_patch 在 hunk 边界外重写字节 | 128 天 | P2 | 需维护者 review |
| [#97660](https://github.com/openclaw/openclaw/issues/97660) | secrets apply env scrub 删除未迁移凭证 | 176 天 | — | 需补充信息 |

### 需要维护者关注的 Issue

| # | Issue | 状态 | 阻塞项 |
|---|-------|--------|----------|
| [#153401](https://github.com/openclaw/openclaw/issues/153401) | 更新恢复需要手动干预 | P0 | 需安全 review、需补充信息 |
| [#216522](https://github.com/openclaw/openclaw/issues/216522) | 网关堆内存增长调查 | P2 | 需维护者 review |
| [#229961](https://github.com/openclaw/openclaw/pull/229961) | OpenClaw ID v2 浏览器子会话 | OPEN PR | CI 测试失败（既有） |

### 面临关闭风险的沉寂 Issue

| # | Issue | 最后更新 | 评论数 | 风险 |
|---|-------|--------------|----------|------|
| [#202001](https://github.com/openclaw/openclaw/issues/202001) | Prompt 缓存因各段变更而失效 | 2026-12-21 | 11 | 可能失去推进势头 |
| [#205501](https://github.com/openclaw/openclaw/issues/205501) | deep_research 错误被吞没 | 2026-12-21 | 8 | 需要现场复现 |
| [#206018](https://github.com/openclaw/openclaw/issues/206018) | 工作看板显示无卡片（尽管有 payload） | 2026-12-21 | 7 | 需要现场复现 |

---

## 汇总指标

| 指标 | 数值 |
|--------|-------|
| Issue 总数（过去 24h） | 500 |
| 开放/活跃 Issue | 424 |
| 已关闭 Issue | 76 |
| PR 总数（过去 24h） | 500 |
| 开放 PR | 69 |
| 已合并/关闭 PR | 431 |
| 新版本 | 3 |
| 活跃 P0/P1 Bug | 6 |
| 贡献者（v2026.12.17） | 88 |

---

*速报生成日期：2026-12-22。数据来源：OpenClaw GitHub 仓库。*

---

## 横向生态对比

<think>The user wants me to translate the technical report into Simplified Chinese. Let me go through it carefully and translate it while following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, numbers, dates, project names, issue references as-is
4. Use natural technical Chinese register

Let me translate section by section:

**Title and intro:**
"Personal AI Agent Ecosystem: Cross-Project Comparison Report"
Personal AI Agent 生态系统：跨项目对比报告

"Date: December 22, 2026"
日期：2026年12月22日

"Scope: OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw"
范围：OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

**Section 1:**
"Ecosystem Overview" = 生态系统概览
"The personal AI assistant and agent open-source ecosystem is in a high-velocity growth phase"
个人AI助手和Agent开源生态系统正处于高速增长阶段

"with all five monitored projects actively iterating."
五个被监测项目均在积极迭代中。

"OpenClaw leads in raw activity volume with 500 issues and 500 PRs updated in 24 hours"
OpenClaw以24小时内500个Issue和500个PR的更新量在活动规模上领先

"demonstrating industrial-scale development cadence suitable for production deployments."
展示了适合生产部署的工业级开发节奏。

"ZeroClaw and QwenPaw follow with 42–50 updates each"
ZeroClaw和QwenPaw紧随其后，各自42至50条更新

"emphasizing security-hardened credential scoping and production reliability respectively."


各自侧重安全加固的凭证隔离和生产可靠性。Hermes Agent维持着50条的中等更新节奏，桌面应用方向明确。IronClaw保持低调维护状态，社区活动稀少。跨项目来看，核心主题逐渐趋同：多渠道消息传递的可靠性、跨长对话的会话状态管理、跨平台一致性和运营商控制的安全边界。该生态系统正在从实验性Agent向企业级多租户部署框架演进。

OpenClaw以88位贡献者领先，QwenPaw和ZeroClaw活跃度相当，而Hermes Agent和IronClaw的贡献者基础较小。OpenClaw的每小时431个PR合并量远超任何对等项目，其三轨发布模式体现了最成熟的发布策略，拥有最广泛的贡献者基础和最成熟的会话状态模型。

多渠道覆盖范围从6个以上平台到桌面焦点不等，语音功能覆盖从多个渠道到仅本地文本转语音，ZeroClaw专注于安全凭证隔离，QwenPaw在SDK和MCP连接器方面具有优势，IronClaw则采用极简工具哲学。相比之下，OpenClaw在抽象层级上运作最高，将渠道、会话和工具作为一等公民，并通过内置可靠性机制处理这些问题。

会话状态可靠性成为最普遍的痛点，项目普遍采用确定性状态快照和代理级内存隔离等解决方案。跨平台一致性是另一个主要问题，所有项目都存在P1/P2优先级的平台特定缺陷，这些缺陷需要专门的测试基础设施。安全性和凭证管理也在快速成为主要差异化因素。

ZeroClaw以RFC驱动的凭证隔离领先，其他项目正在追赶运营商管理的权限模型。插件生态系统的成熟度因升级弹性而异，项目在处理依赖持久性和跨进程通信可靠性方面遇到困难。开发者应从一开始就设计凭证委派，同时会话可靠性作为第一用户痛点需要投资。

跨平台测试是竞争优势，插件升级需要接口版本控制，MCP连接器需要超时和重连逻辑。OpenClaw的431 PR合并速度在商业规模上也属例外，其三轨发布模式表明了成熟的发布工程。ZeroClaw的RFC流程和QwenPaw的大型重构都展示了各自的优势。

IronClaw缺乏活动表明其处于维护模式或专注于特定领域。跨项目功能趋同反映了需求的共同理解，Operator管理的凭证隔离、多Agent内存隔离和确定性会话快照都是核心需求。安全漏洞的主动披露表明了安全文化的成熟。上下文窗口管理、多渠道覆盖、语音集成和国际化支持都是生态系统中的关键发展领域。
</think>


Personal AI Agent 生态系统：跨项目对比报告

日期：2026年12月22日
范围：OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. 生态系统概览

个人AI助手和Agent开源生态系统正处于高速增长阶段，五个被监测项目均在积极迭代。**OpenClaw** 以24小时内500个Issue和500个PR的更新量在活动规模上领先，展示了适合生产部署的工业级开发节奏。**ZeroClaw** 和 **QwenPaw** 紧随其后，各自42至50条更新，分别侧重安全加固的凭证隔离和生产可靠性。**Hermes Agent** 维持中等但稳定的50条更新节奏，桌面应用方向明确。**IronClaw** 处于静默维护阶段，社区活动极少。整个生态系统中涌现出一致的主题：多渠道消息可靠性、跨长对话的会话状态管理、跨平台一致性以及运营商可控的安全边界。该生态系统正在从实验性Agent向企业级多租户部署框架演进。

---

## 2. 活动量对比

| 项目 | Issue（24h） | PR（24h） | Open Issue | Open PR | Release（24h） | 严重缺陷 | 贡献者（最新Release） | 活动层级 |
|---------|--------------|-----------|-------------|----------|----------------|---------------|-------------------------------|---------------|
| **OpenClaw** | 500 | 500 | 424 | 69 | 3 | 6（P0/P1） | 88 | 🚀 一级 — 超高活跃 |
| **ZeroClaw** | 42 | 50 | 15 | 31 | 0 | 3 S0已解决 | — | 🏃 二级 — 活跃 |
| **QwenPaw** | 29 | 50 | 26 | 29 | 0 | 3 critical | — | 🏃 二级 — 活跃 |
| **Hermes Agent** | 50 | 50 | 48 | 47 | 1 canary | 1（P1） | — | ⚡ 三级 — 中等 |
| **IronClaw** | 1 | 0 | 1 | 0 | 0 | 0 | — | 💤 四级 — 静默 |

**观察：**

- **OpenClaw** 在吞吐量上绝对领先（24小时合并431个PR），是任何对等项目的10倍，且维持三条并发发布线（stable、beta、LTS）。
- **ZeroClaw** 和 **QwenPaw** 保持健康的约50条PR节奏，每日合并19至21条。
- **Hermes Agent** 的Open项数量相对于已解决项较高，提示存在审查瓶颈或活跃开发管线。
- **IronClaw** 无开发活动，表明已成熟、维护者停更，或聚焦细分场景。

---

## 3. OpenClaw 的定位

### 相比对等项目的优势

| 维度 | OpenClaw | 对比 |
|-----------|----------|------------|
| **吞吐量** | 24h合并431个PR | 对等项目的10倍 |
| **发布节奏** | 3条并发轨道（stable/beta/LTS） | 最成熟的发布策略 |
| **贡献者规模** | 每次Release 88位贡献者 | 最大的单次Release贡献者数量 |
| **缺陷分级处理** | 6个活跃P0/P1缺陷，优先级清晰 | 全面的严重度分级体系 |
| **语音集成** | macOS Talk、Browser Talk、Google Realtime、Android/WearOS | 最广泛的语音渠道覆盖 |
| **多渠道** | Matrix、Telegram、飞书、WhatsApp、微信、Discord | 最广泛的平台覆盖 |
| **会话管理** | 长生命周期会话、上下文压缩、会话固定 | 最成熟的会话状态模型 |

### 技术路径差异

**OpenClaw** 以最高抽象层级运作，将渠道、会话和工具作为一等公民，并通过内置可靠性机制（配额回退、提示缓存、上下文压缩）处理。这与以下路径形成对比：

- **Hermes Agent** 的桌面优先方案，GUI层驱动架构决策
- **ZeroClaw** 以凭证隔离和运营商管理权限为核心的安全优先架构
- **QwenPaw** 以插件生态为中心，MCP连接和提供商集成主导
- **IronClaw** 面向团队部署的极简工具哲学

### 社区规模对比

OpenClaw每次Release的88位贡献者和每日500条活动记录使其处于明显更大的层级。ZeroClaw和QwenPaw活跃但社区较小（15至31条Open项），Hermes Agent中等活跃（47至48条Open项）。IronClaw近乎零活动使其社区规模对比无参考意义。

---

## 4. 共同技术聚焦领域

多个需求在项目中持续出现，表明生态系统层面的共同需求：

### A. 会话状态可靠性

| 项目 | 具体需求 |
|---------|---------------|
| **OpenClaw** | 有限配置文件的生命周期会话固定（#158144）、提示缓存失效（#202001）、压缩后会话卡死（#206030） |
| **Hermes Agent** | 压缩后助手工具调用超前于摘要（#141569）、分离会话回复路由（#172450）、上下文溢出后不可恢复死锁（#173101） |
| **QwenPaw** | CJK上下文紧凑触发计数不足（#9295）、后台任务通知误路由（#9412） |
| **ZeroClaw** | 知识图谱的Agent级归属（#9745）、跨Agent内存隔离（#13308） |

**跨项目信号：** 会话管理是最普遍的痛苦点。项目正在趋同于确定性状态快照、Agent级内存归属和有界上下文压缩策略。

### B. 跨平台一致性

| 项目 | 平台问题 |
|---------|----------------|
| **OpenClaw** | 2026.12.15–16期间Claude CLI 400错误、WhatsApp断连、Matrix/Telegram故障 |
| **Hermes Agent** | Linux TTS杂音（#161007）、macOS NFD文件名问题（#174360）、Windows PATH污染（#128397）、Windows会话创建失败（#9335） |
| **QwenPaw** | Docker运行时HTTP 401（#9390）、Windows PermissionError（#9335）、微信死循环（#9368）、移动端WebApp 503错误（#9362） |
| **ZeroClaw** | Discord/Matrix多消息丢失（#12998）、Signal媒体分割处理（#13470） |

**跨项目信号：** 跨平台缺陷主导P1/P2积压。平台特有的文件系统、网络和音频子系统问题需要专门的测试基础设施。

### C. 安全与凭证管理

| 项目 | 安全重点 |
|---------|----------------|
| **ZeroClaw** | RFC #12422（30条评论）：运营商管理的凭证隔离、WebDAV/SSH/浏览器作用域认证、多云保险库集成（#12482、#12481）、S0白名单绕过（#11058、#12118） |
| **OpenClaw** | 语音通话作用域工具白名单（#164954）、有限配置文件的会话固定（#158144）、config.patch重启行为（#192088） |
| **Hermes Agent** | MCP审批表单绕过（#172895）、环境变量清理黑名单缺失键（#173089） |
| **QwenPaw** | MCP凭证注入（#9390）、Shell子进程环境注入（#9341） |

**跨项目信号：** 安全正在迅速成为主要差异化因素。ZeroClaw以正式RFC驱动的凭证隔离领先；其他项目正在追赶运营商管理的权限模型。

### D. 插件/扩展生命周期

| 项目 | 插件挑战 |
|---------|----------------|
| **OpenClaw** | 插件重载后聊天失败（#156353原地更新后Codex聊天损坏（#223276） |
| **Hermes Agent** | 插件加载响应性（#174417）、桌面插件与看板Workers协同慢（#169433）、插件生命周期加固（#9397） |
| **QwenPaw** | 容器重建破坏插件依赖（#9283）、运行时升级后工作区重建（#9319）、MCP客户端永久禁用（#9310） |
| **IronClaw** | Context.dev原生搜索集成（#8182） |

**跨项目信号：** 插件生态正在成熟但在升级弹性、依赖持久化和跨进程通信可靠性方面遇到困难。

---

## 5. 差异化分析

### 功能聚焦对比

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw | IronClaw |
|-----------|----------|--------------|----------|---------|----------|
| **核心聚焦** | 多渠道可靠性 | 桌面UI/UX | 安全与凭证 | 生产可靠性 | 工具集成 |
| **会话模型** | 压缩长生命周期会话 | 会话分组与归档 | Agent级归属 | Token有界压缩触发 | — |
| **渠道覆盖** | 6+平台 | 桌面优先 | CLI/网关 | SDK + 渠道连接器 | — |
| **语音** | macOS Talk、Browser、<br>WearOS、Android | 朗读、TTS | — | 转录提供商 | — |
| **安全模型** | 认证配置Failover | MCP审批模式 | 运营商管理的<br>作用域凭证 | API Key注入 | 主机管理密钥 |
| **发布策略** | 3轨（stable/beta/LTS） | Canary通道 | Master分支 | Stable + canary | — |

### 目标用户画像

- **OpenClaw：** 需要跨语音、消息和桌面多渠道AI交互、配置开销最小化的高级用户和团队。
- **Hermes Agent：** 偏好GUI管理、本地执行的桌面优先用户，插件可扩展性强。
- **ZeroClaw：** 需要运营商控制凭证隔离、审计追踪和合规级权限边界的企业安全团队。
- **QwenPaw：** 将AI Agent集成到生产流水线、需要SDK可扩展性和MCP连接的开发者与部署工程师。
- **IronClaw：** 寻求简化工具配置、主机管理凭证的团队，适用于窄场景。

### 技术架构差异

| 方面 | OpenClaw | ZeroClaw | QwenPaw | Hermes Agent |
|--------|----------|----------|---------|--------------|
| **核心语言** | Python + Go | Rust + Python | Python | Python |
| **会话后端** | SQLite + 内存 | 本地Turso（草稿） | SQLite | SQLite |
| **渠道模型** | 内置适配器 | 渠道优先 | SDK连接器 | 适配器模式 |
| **安全层** | 认证配置Failover | 作用域凭证授权 | MCP审批表单 | 环境变量清理 |
| **内存模型** | 全局 + per-session | Agent级知识图谱 | Token有界压缩 | 技能目录 |
| **部署目标** | 自托管、单/多主机 | 自托管、运营商管理 | 自托管、生产 | 桌面/本地 |

---

## 6. 社区势能与成熟度

### 活动层级

| 层级 | 项目 | 速度画像 | 成熟度信号 |
|------|---------|------------------|----------------|
| **1 — 超高活跃** | OpenClaw | 500条/天、3个Release/天 | 成熟的多轨并发开发 |
| **2 — 活跃** | ZeroClaw、QwenPaw | 40–50条/天、19–21条合并/天 | 活跃开发、贡献者基础坚实 |
| **3 — 中等** | Hermes Agent | 50条/天、3条合并/天 | 审查瓶颈或刻意质量门控 |
| **4 — 静默** | IronClaw | <5条/天、0条合并/天 | 维护模式或细分聚焦 |

### 快速迭代项目

- **OpenClaw：** 24小时合并431个PR，即使按商业标准也极为突出。三轨发布模式（stable/beta/gateway-LTS）表明成熟的发布工程。
- **ZeroClaw：** 尽管绝对数量较低，但安全RFC流程（#12422，30条评论）展示了社区对架构决策的深度参与。
- **QwenPaw：** XXXL PR（#9398模型目录刷新、#9286会话消息统一）展示了承担大型重构的意愿。

### 趋于稳定项目

- **Hermes Agent：** Open项数量高（47至48条）相对于已解决项（3条），提示质量门控产生背压或正在向更大、更低频的发布过渡。
- **IronClaw：** 无开发活动表明核心目标已完成或维护者不可用。

---

## 7. 趋势信号

### AI Agent开发者须知

| 趋势 | 证据 | 影响 |
|-------|----------|-------------|
| **运营商管理的凭证隔离正在成为标配** | ZeroClaw RFC #12422（30条评论）、OpenClaw #164954、<br>Hermes Agent #172895 | 构建多租户或团队部署的开发者必须从第一天就设计凭证委托 |
| **会话可靠性是第一用户痛点** | 5个项目中4个报告会话状态缺陷为P0/P1 | 投资确定性会话快照、Agent级内存隔离和有界上下文压缩 |
| **插件生态需要升级弹性** | OpenClaw #156353、QwenPaw #9283、<br>Hermes Agent #9397 | 插件状态必须能承受主机运行时升级；使用依赖注入和接口版本控制 |
| **跨平台投入不足** | 所有项目均报告平台特有缺陷为P1/P2 | 自动化平台测试（Windows/macOS/Linux、移动端）是竞争优势 |
| **MCP连接需要可靠性加固** | QwenPaw #9310、OpenClaw #117763 | MCP stdio驱动需要超时处理、重连逻辑和优雅降级 |
| **语音集成正在扩展用例** | OpenClaw #193355、Hermes Agent #161007 | 语音优先交互产生新的UX需求（身份保持、TTS质量、平台API） |
| **大规模上下文窗口管理非易事** | QwenPaw #9295（349万Token）、<br>OpenClaw #202001、Hermes Agent #141569 | CJK/阿拉伯语Token计数、压缩触发和缓存失效需要精心工程 |
| **生产部署工具正在成熟** | ZeroClaw多云保险库（#12482）、<br>QwenPaw Docker运行时（#9390）、OpenClaw配额回退 | 主机侧资源管理、硬上限和Failover机制正在成为标准 |
| **国际化与本地化需求** | QwenPaw #9407（阿拉伯语）、OpenClaw多渠道 | 全球采用需要专门的国际化投入 |
| **安全漏洞正在被主动披露** | ZeroClaw S0绕过（#11058、#12118）、<br>Hermes Agent环境变量清理（#173089） | 安全优先设计和正式威胁建模对企业采用至关重要 |

### 生态系统成熟度指标

1. **正式RFC流程**（ZeroClaw #12422）标志着架构成熟和社区治理
2. **多轨发布**（OpenClaw stable/beta/LTS）表明成熟的发布工程
3. **安全漏洞披露**（ZeroClaw S0、Hermes Agent环境变量清理）显示了负责任的安全文化
4. **跨项目功能趋同**（凭证隔离、会话可靠性）表明对需求的共同理解

---

*本报告综合自2026年12月22日生成的五个项目摘要。数据来源为GitHub活动流：openclaw/openclaw、NousResearch/hermes-agent、nearai/ironclaw、agentscope-ai/QwenPaw、zeroclaw-labs/zeroclaw。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the markdown structure
2. Keep all technical terms, URLs, code references, issue numbers, version tags as-is
3. Use natural technical Chinese register
4. Output only the translation, no markdown fences, no preamble

Let me go through and translate section by section:

Title: "Hermes Agent Project Digest — December 22, 2026" → "Hermes Agent 项目日报 — 2026年12月22日"

Section 1: Today's Overview
- Translate the content about project velocity and activity
- Keep URLs and technical terms

Section 2: Releases
- Translate the release information
- Keep version numbers, dates, platform names

Section 3: Project Progress
- Translate PR summaries and tables
- Keep PR numbers, links, and technical terms

Section 4: Community Hot Topics
- Translate issue summaries
- Keep issue numbers, links

Section 5: Bugs & Stability
- Translate bug descriptions and tables
- Keep issue numbers, severity levels

Section 6: Feature Requests
- Translate feature descriptions
- Keep vote counts and links

Section 7: User Feedback
- Translate pain points and positive signals
- Keep issue references

Section 8: Backlog Watch
- Translate backlog items
- Keep issue numbers and dates

Let me do this carefully, maintaining the natural Chinese technical register.
</think>


# Hermes Agent 项目日报 — 2026年12月22日

## 1. 今日概览

Hermes Agent 今日开发活跃度较高，过去24小时内共有50个 issue 和50个 PR 产生更新，反映出项目在维护和功能开发方面持续发力。项目今日成功合并了3个 PR，其中包含一个关于暂停聊天恢复的 P1 级别修复，同时仍有47个新提交或更新中的 PR 处于待审状态。Canary 发布通道已推送 v1.0.8+canary.20261221，维持着快速迭代节奏。社区参与热度不减，热度最高的 issue 产生了10至18条评论，体现了用户对桌面端、网关层和 Agent 核心组件的高度关注。

---

## 2. 版本发布

### ✅ 新版本：v1.0.8+canary.20261221T065238Z

**发布日期：** 2026年12月21日  
**发布通道：** Canary（预发布测试）

本次 Canary 构建延续了项目在预发布稳定性方面的持续改进。可下载平台如下：

| 平台 | 架构 | 格式 |
|------|------|------|
| macOS | Apple Silicon（M系列芯片） | DMG |

发布说明中未提供详细变更日志。Canary 通道用户应留意桌面渲染、网关会话处理和 TTS 功能方面是否存在回归，基于近期合并的修复内容进行重点观察。

**仓库地址：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 3. 项目进展

### 今日合并/关闭的 PR（3个）

| PR | 类型 | 概述 | 状态 |
|----|------|------|------|
| [#174367](https://github.com/NousResearch/hermes-agent/pull/174367) | Bug（P1） | **修复暂停聊天恢复逻辑：** 在丢失轮次后暂停的聊天，现在仅在首次提醒时显示暂停通知，而非在每条新消息后重复发出暂停信号。解决了微信、Discord 和 Telegram 上机器人看起来像"死机"的问题。 | ✅ 已关闭 |
| [#174206](https://github.com/NousResearch/hermes-agent/pull/174206) | Bug（P2） | **流式重试冷却机制：** 监听的聊天不再在 Provider 返回502后不到一秒就立即重试——现在正确遵循60秒冷却策略，避免持续冲击已经降级的后端服务。 | ✅ 已关闭 |
| [#174241](https://github.com/NousResearch/hermes-agent/pull/174241) | 性能优化 | **减少磁盘写入：** 通过将两笔顺序写入合并为单次事务，消除了每次模型调用前多余的 SQLite 提交操作（每轮节省约8ms）。 | ✅ 已关闭 |

### 待审中的活跃 PR（47个 open/updated）

**网关与 Agent 核心：**
- [#174417](https://github.com/NousResearch/hermes-agent/pull/174417) — 插件加载响应性修复，针对被放弃的轮次
- [#174407](https://github.com/NousResearch/hermes-agent/pull/174407) — 桌面端/网关审批模式可见性改进
- [#174405](https://github.com/NousResearch/hermes-agent/pull/174405) — 质量门控现在在会话的终端后端执行（Docker/SSH）

**桌面应用：**
- [#174408](https://github.com/NousResearch/hermes-agent/pull/174408) — 在无 Git 环境下为桌面目录安装插件

**性能与效率：**
- [#174400](https://github.com/NousResearch/hermes-agent/pull/174400) — PM 每个进程仅扫描一次 site-packages 元数据（减少约15k次冗余读取）
- [#174401](https://github.com/NousResearch/hermes-agent/pull/174401) — OpenCode 辅助 base_url 在客户端构造前进行标准化
- [#174313](https://github.com/NousResearch/hermes-agent/pull/174313) — 本地运行时可选的 vram_gb 和 ram_gb 硬上限

**工具与连接器：**
- [#165733](https://github.com/NousResearch/hermes-agent/pull/165733) — 检查脚本的只读连接器调用
- [#173449](https://github.com/NousResearch/hermes-agent/pull/173449) — 损坏的附件破坏一轮对话时保留可用图片
- [#173455](https://github.com/NousResearch/hermes-agent/pull/173455) — 在密集窗口中通过标签/角色查找桌面控件

---

## 4. 社区热点话题

### 按互动量排序的热门 Issue

**#77253** — [桌面端代码块被误判为纯文本（18条评论）](https://github.com/NousResearch/hermes-agent/issues/77253)  
**严重程度：** P3 | **组件：** Desktop  
未标注语言标签、`text` 或 `yaml` 的代码块围栏不会被渲染——它们被 `isLikelyProseFence` 误分类。这影响了通过 Hermes Desktop 分享代码片段、配置文件或 YAML 文档的用户。

**#162911** — [桌面端重新设计移除了侧边栏分组/排序控件（13条评论）](https://github.com/NousResearch/hermes-agent/issues/162911)  
**严重程度：** P2 | **组件：** Desktop/Sessions  
Portal 风格侧边栏移除了经典设计中的分组/排序控件，并将每个 Agent 最多限制为3个可见聊天窗口。重度多 Agent 用户需要多次点击才能找到目标会话。

**#89662** — [功能：项目归档/恢复功能应在侧边栏 UI 中暴露（10条评论）](https://github.com/NousResearch/hermes-agent/issues/89662)  
**严重程度：** P3 | **组件：** Desktop  
`hermes` CLI 支持项目归档/恢复操作，但缺少 UI 入口。用户希望在桌面侧边栏中提供这些能力的操作入口。

**#30708** — [BlueBubbles 适配器重复处理消息（10条评论）](https://github.com/NousResearch/hermes-agent/issues/30708)  
**严重程度：** P2 | **组件：** Gateway  
BlueBubbles 适配器同时订阅 `new-message` 和 `updated-message` 事件，但从未对入站消息进行去重，导致每条消息被并行处理并创建重复会话。

**#44140** — [桌面端 GUI：自动滚动、侧边栏遮挡、自定义分组（8条评论）](https://github.com/NousResearch/hermes-agent/issues/44140)  
**严重程度：** P3 | **组件：** Desktop/Chat  
三个 UI 问题：(1) 流式响应期间聊天不自动滚动，(2) 右侧预览栏遮挡滚动条，(3) 缺少自定义会话分组功能。

### 用户需求深层分析

| 主题 | Issue 数量 | 用户诉求 |
|------|------------|----------|
| 桌面端 UI/UX 功能对等 | 4 | 从经典版迁移到 Portal 版的用户丢失了功能和可见性 |
| 代码/文本渲染准确性 | 2 | 技术用户对多样化内容类型的准确渲染需求强烈 |
| 会话管理能力 | 3 | 需要更好的多会话对话组织、分组和检索能力 |
| 平台可靠性 | 2 | 跨消息平台的消息处理确定性 |

---

## 5. Bug 与稳定性

### P1 — 严重（1个活跃）

| Issue | 标题 | 组件 | 状态 |
|-------|------|------|------|
| [#141569](https://github.com/NousResearch/hermes-agent/issues/141569) | 压缩后助手工具调用位于摘要之前 → 会话卡死 | Agent/Sessions | Open |

**影响：** 上下文压缩后，会话历史以助手工具调用而非用户轮次开头，导致会话永久卡死，重放语义被破坏。

### P2 — 高优先级（16个活跃）

| Issue | 标题 | 组件 | 备注 |
|-------|------|------|------|
| [#162911](https://github.com/NousResearch/hermes-agent/issues/162911) | Portal 侧边栏移除分组/排序控件 | Desktop | 13条评论 |
| [#30708](https://github.com/NousResearch/hermes-agent/issues/30708) | BlueBubbles 重复处理消息 | Gateway | 10条评论 |
| [#161007](https://github.com/NousResearch/hermes-agent/issues/161007) | Linux 上朗读时 TTS 产生杂音 | Desktop/TTS | 8条评论 |
| [#135623](https://github.com/NousResearch/hermes-agent/issues/135623) | 朗读功能在发送后重读上一条回复 | Desktop/TTS | 6条评论 |
| [#136619](https://github.com/NousResearch/hermes-agent/issues/136619) | 托管房间驱动忙轮询占满1个 CPU 核心 | Gateway/TUI | 7条评论 |
| [#173351](https://github.com/NousResearch/hermes-agent/issues/173351) | 压缩后写入拒绝被误报 | Agent/File | 6条评论 |
| [#169433](https://github.com/NousResearch/hermes-agent/issues/169433) | 看板 Worker 导致桌面端/插件响应慢 | CLI/Gateway | 5条评论 |
| [#173101](https://github.com/NousResearch/hermes-agent/issues/173101) | 上下文溢出错误无法恢复（死锁） | Agent | 4条评论 |
| [#128397](https://github.com/NousResearch/hermes-agent/issues/128397) | 测试套件永久修改 Windows 用户 PATH | CLI/Windows | 4条评论 |
| [#156185](https://github.com/NousResearch/hermes-agent/issues/156185) | Docker 网关多路复用配置文件问题 | CLI/Gateway | 3条评论 |
| [#174360](https://github.com/NousResearch/hermes-agent/issues/174360) | 连接器下载在 NFD 文件名上失败（macOS） | Tools | 3条评论 |
| [#174207](https://github.com/NousResearch/hermes-agent/issues/174207) | 移动端 iOS 缺失网页端消息 | Mobile | 3条评论 |
| [#172450](https://github.com/NousResearch/hermes-agent/issues/172450) | 分离会话的回复被路由到 Local 适配器 | Gateway | 2条评论 |
| [#169128](https://github.com/NousResearch/hermes-agent/issues/169128) | 网关崩溃掩盖 state.db 损坏 | Gateway | 2条评论 |

### 安全相关 Issue（P3）

| Issue | 标题 | 组件 |
|-------|------|------|
| [#172895](https://github.com/NousResearch/hermes-agent/issues/172895) | MCP 审批表单绕过 approvers_only 限制 | Agent/Tools/MCP |
| [#173089](https://github.com/NousResearch/hermes-agent/issues/173089) | 环境变量清理黑名单遗漏 MCP_OBSIDIAN_API_KEY、MS_GRAPH_* | Agent/Terminal |
| [#174218](https://github.com/NousResearch/hermes-agent/issues/174218) | 压缩后引用的工具结果文本被重新插入为用户消息 | Agent |

### 可用的修复 PR

多个 P2 Bug 已有对应的修复 PR 在审：
- [#174417](https://github.com/NousResearch/hermes-agent/pull/174417) — 插件加载响应性
- [#174407](https://github.com/NousResearch/hermes-agent/pull/174407) — 审批模式可见性
- [#174400](https://github.com/NousResearch/hermes-agent/pull/174400) — PM 性能优化
- [#173449](https://github.com/NousResearch/hermes-agent/pull/173449) — 视觉附件处理

---

## 6. 功能需求与路线图信号

### 高互动量的功能请求

| Issue | 标题 | 投票数 | 组件 |
|-------|------|--------|------|
| [#15602](https://github.com/NousResearch/hermes-agent/issues/15602) | Google Workspace 技能：多账号支持 | 👍 17 | Tools/Skills |
| [#77253](https://github.com/NousResearch/hermes-agent/issues/77253) | 桌面端代码块渲染改进 | 👍 5 | Desktop |
| [#44140](https://github.com/NousResearch/hermes-agent/issues/44140) | 自动滚动、侧边栏遮挡、自定义分组 | 👍 5 | Desktop |
| [#89662](https://github.com/NousResearch/hermes-agent/issues/89662) | 项目归档/恢复 UI 入口 | 👍 2 | Desktop |
| [#163539](https://github.com/NousResearch/hermes-agent/issues/163539) | 移动端滑动回复手势 | 👍 1 | Mobile |

### 今日落地的新功能

1. **每次运行的会话级指令**（[#154227](https://github.com/NousResearch/hermes-agent/pull/154227)）：`hermes -z` / `chat take --append-system-prompt` 允许脚本在不修改共享配置的情况下注入指令
2. **本地运行时资源硬上限**（[#174313](https://github.com/NousResearch/hermes-agent/pull/174313)）：为托管的 llama.cpp 运行时提供可选的 `vram_gb` 和 `ram_gb` 硬限制
3. **只读连接器调用**（[#165733](https://github.com/NousResearch/hermes-agent/pull/165733)）：检查脚本现在可以读取已连接应用而不触发模型

### 可能近期落地的功能

基于 Issue 互动量和现有 PR 情况：
- **桌面端代码渲染改进** — P3 Issue 产生18条评论，表明广泛需求
- **Google Workspace 多账号支持** — 17票，在功能请求中最高
- **侧边栏分组/排序控件** — 作为重新设计的 P2 级别回归问题，13条评论
- **移动端滑动回复** — 标准聊天 UX 模式，与移动优先竞品对齐

---

## 7. 用户反馈摘要

### 痛点

**1. 桌面端重新设计的功能回归**  
升级到 Portal 风格侧边栏的用户报告丢失了核心功能：分组/排序控件、每个 Agent 的聊天可见性限制，以及项目文件夹管理。这给拥有复杂多 Agent 工作流程的资深用户带来摩擦。（[#162911](https://github.com/NousResearch/hermes-agent/issues/162911)、[#164262](https://github.com/NousResearch/hermes-agent/issues/164262)）

**2. 跨平台一致性不足**  
- Linux TTS 产生间歇性音频杂音（[#161007](https://github.com/NousResearch/hermes-agent/issues/161007)）
- macOS NFD 文件名处理导致连接器下载失败（[#174360](https://github.com/NousResearch/hermes-agent/issues/174360)）
- Windows PATH 被测试套件污染（[#128397](https://github.com/NousResearch/hermes-agent/issues/128397)）

**3. 会话状态可靠性问题**  
多处关于压缩、分离会话和网关状态损坏的问题表明，长期运行的对话管理存在挑战。用户报告出现不可恢复的死锁和数据丢失。（[#173101](https://github.com/NousResearch/hermes-agent/issues/173101)、[#141569](https://github.com/NousResearch/hermes-agent/issues/141569)、[#169128](https://github.com/NousResearch/hermes-agent/issues/169128)）

**4. Windows 集成缺口**  
- uv 遮蔽冲突（[#101269](https://github.com/NousResearch/hermes-agent/issues/101269)）
- MSIX 版本路径在 Store 更新后过期（[#172497](https://github.com/NousResearch/hermes-agent/issues/172497)）
- ZFS 与 PM 安装不兼容（[#137036](https://github.com/NousResearch/hermes-agent/issues/137036)）

### 积极信号

- 活跃的开发节奏和规律的 Canary 版本发布
- 安全漏洞正在被发现和追踪（[#172895](https://github.com/NousResearch/hermes-agent/issues/172895)、[#173089](https://github.com/NousResearch/hermes-agent/issues/173089)）
- 性能优化持续落地（减少磁盘提交、元数据缓存）
- 功能请求得到认真的工程响应

---

## 8. 积压关注清单

### 需要维护者关注的长期待回复 Issue

| Issue | 存在时间 | 标题 | 优先级 | 缺口 |
|-------|----------|------|--------|------|
| [#15602](https://github.com/NousResearch/hermes-agent/issues/15602) | 约8个月 | Google Workspace 多账号支持 | P3 | 需要确定 OAuth 架构方案 |
| [#30708](https://github.com/NousResearch/hermes-agent/issues/30708) | 约7个月 | BlueBubbles 重复处理消息 | P2 | 入站去重逻辑缺失 |
| [#136619](https://github.com/NousResearch/hermes-agent/issues/136619) | 约2.5个月 | 托管房间忙轮询 | P2 | `_run_room_once` 中的唤醒乒乓问题 |
| [#137036](https://github.com/NousResearch/hermes-agent/issues/137036) | 约2.5个月 | ZFS `hermes pm install` 失败 | P2 | UV_LINK_MODE 无法透传 |
| [#101269](https://github.com/NousResearch/hermes-agent/issues/101269) | 约4个月 | uv 在 Windows 上逃逸 PM 存储 | P2 | 遮蔽用户安装的 uv |
| [#132780](https://github.com/NousResearch/hermes-agent/issues/132780) | 约2.5个月 | window_overrides 只增不减限制 | P3 | 操作员无法强制执行向下上下文上限 |

### 需要审核的陈旧 PR

| PR | 存在时间 | 标题 | 阻塞原因 |
|----|----------|------|----------|
| [#125998](https://github.com/NousResearch/hermes-agent/pull/125998) | 约3个月 | 每个会话的草稿通道 | 等待审核 |
| [#172234](https://github.com/NousResearch/hermes-agent/pull/172234) | 约4天 | 看板 Docker 工作区挂载 | Rebase 完成，等待合并 |

### 优先级建议

1. **P1 会话卡死问题** — [#141569](https://github.com/NousResearch/hermes-agent/issues/141569) 是数据完整性问题，可能导致用户对话内容不可恢复地损坏
2. **安全：环境变量清理** — [#173089](https://github.com/NousResearch/hermes-agent/issues/173089) 和 [#172895](https://github.com/NousResearch/hermes-agent/issues/172895) 应优先安排安全版本修复
3. **桌面端重新设计功能对等** — [#162911](https://github.com/NousResearch/hermes-agent/issues/162911) 代表已发布功能的回归，影响日常用户
4. **网关忙轮询** — [#136619](https://github.com/NousResearch/hermes-agent/issues/136619) 导致多房间部署时持续浪费 CPU 资源

---

*日报数据来源：Hermes Agent 仓库 2026年12月22日活动记录*  
*仓库地址：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to:
1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, project names, usernames, etc. as-is
4. Use natural technical Chinese register

Let me translate section by section:

Title and header - straightforward translation

1. Today's Overview - translate naturally, keeping technical terms
2. Releases - simple
3. Project Progress - tables with numbers stay, text translated
4. Community Hot Topics - translate the issue description naturally
5. Bugs & Stability - simple
6. Feature Requests & Roadmap Signals - translate predictions
7. User Feedback Summary - translate the themes and pain points
8. Backlog Watch - translate notes

Let me be careful with:
- "Context.dev" - keep as-is
- "#8182" - keep as-is
- URLs - keep as-is
- Repository name "nearai/ironclaw" - keep as-is
- Usernames like "MENGUEDAVES" - keep as-is
- emojis - keep as-is
- Tables - translate text, keep structure

Technical terms to consider:
- "PR" - could keep as "PR" since it's common in Chinese, or translate to "Pull Request"
- "issue" - could translate to "议题" or keep "issue"
- "release" - translate to "发布版本"
- "repository" - could keep or translate to "仓库"
- "open" (issue status) - translate to "开启" or "开放"
- "merged" - translate to "已合并"
- "dashboard" - not present here
- "maintainer" - translate to "维护者"
- "roadmap" - translate to "路线图"
- "community engagement" - translate to "社区互动" or "社区参与度"

Let me write the translation now:
</think>


# IronClaw 项目日报

**日期：** 2026-12-22  
**仓库：** [nearai/ironclaw](https://github.com/nearai/ironclaw)  
**制作方：** AI 分析师

---

## 一、今日概览

2026 年 12 月 22 日，IronClaw 项目活跃度保持在较低水平。过去 24 小时内仅有 1 个新提交的议题。没有任何 Pull Request 的开启、合并或关闭操作，亦无新版本发布。项目目前似乎处于安静的维护期。社区互动较少，当日新提交的议题未收到任何评论和反应。维护团队尚未对近期提交作出回应，可能正在处理年末事务或假期休整。

---

## 二、版本发布

过去 24 小时内无新版本发布。项目的发布流程似乎处于暂停状态。*（如需查看历史版本，请参阅 [Releases](https://github.com/nearai/ironclaw/releases)。）*

---

## 三、项目进展

| 指标 | 数量 |
|------|------|
| 新开 Pull Request | 0 |
| 合并/关闭 Pull Request | 0 |
| 新开议题 | 1 |
| 关闭议题 | 0 |

今日无代码贡献或合并的 Pull Request。唯一的传入议题是一个功能请求而非缺陷报告，表明用户当前更关注功能扩展而非问题反馈。

---

## 四、社区热点

### 活跃议题：原生 Context.dev 搜索集成

| 字段 | 详情 |
|------|------|
| **议题** | [#8182 – feat(extensions): 添加可选的原生 Context.dev 搜索，支持用户提供 API Key](https://github.com/nearai/ironclaw/issues/8182) |
| **状态** | 🟡 开启中 |
| **作者** | MENGUEDAVES |
| **创建时间** | 2026-12-21 |
| **反应** | 👍 0 |
| **评论** | 0 |

**请求概要：**  
作者提议将 Context.dev 网页搜索作为原生 IronClaw 工具添加一等支持。主要动机包括：

- **简化团队部署：** 单个原生工具即可让主持人处理 API Key 的审批和注入，降低团队环境的配置复杂度。
- **无需外部 MCP 服务器即可进行公开网页搜索：** 只需公开网页搜索的团队可以避免运行独立的 MCP 服务器基础设施。
- **与现有工具共存：** 该请求明确表示 Exa 应继续可用，与新的 Context.dev 集成并行存在。

**潜在需求：**  
该请求反映出对更灵活搜索架构的需求——在企业级密钥管理与易用性之间取得平衡。这体现了 AI 智能体工具领域的更广泛趋势：主持人希望能够细粒度控制启用哪些工具以及凭证如何注入，而非依赖逐用户或逐客户端的配置。

---

## 五、缺陷与稳定性

过去 24 小时内无缺陷、崩溃或回归问题报告。项目的稳定性状况保持平稳，无活跃事故迹象。

| 严重程度 | 数量 |
|----------|------|
| 严重 | 0 |
| 高 | 0 |
| 中 | 0 |
| 低 | 0 |

---

## 六、功能请求与路线图信号

基于今日活动，以下功能方向似乎正在浮现：

### Context.dev 原生集成（议题 #8182）

该请求符合 AI 智能体生态系统中更广泛的模式：**集中式工具供给与主持人控制的凭证管理**。若实现，将：

1. 减少用户运行独立 MCP 服务器以使用 Context.dev 的依赖。
2. 允许团队管理员在主持人层面注入 API Key。
3. 为不需要完整 Exa 功能集的团队提供更流畅的用户体验。

**预测：** 鉴于明确请求保留 Exa 选项，维护者可能将其视为附加功能而非替代方案。需待审查 API 兼容性和主持人端密钥注入的安全性后，方可确定是否纳入未来次版本或补丁版本。

---

## 七、用户反馈概要

今日的反馈来自单一用户提交。主要主题：

| 主题 | 证据 |
|------|------|
| **追求简化** | "对于只需公开网页搜索的团队，单个原生工具即可让主持人处理审批和密钥注入" |
| **企业级可用性** | 明确聚焦于团队部署场景和主持人管理的凭证 |
| **模块化工具理念** | 请求保留 Exa 作为选项，表明用户重视选择权 |

**已识别的痛点：**

- 当前工作流要求为 Context.dev 用户运行独立的 MCP 服务器
- 逐用户密钥配置在团队环境中负担繁重
- 尚无原生方式将 Context.dev 作为标准搜索工具与 Exa 并行提供

**满意度信号：**  
无不满意指标记录。该议题以积极的方式将请求定位为现有能力的增强。

---

## 八、积压待办关注

以下开放议题需要维护者关注：

| 议题 | 存续时间 | 状态 | 优先级信号 |
|------|----------|------|------------|
| [#8182](https://github.com/nearai/ironclaw/issues/8182) – 支持主持人管理的 API Key 的原生 Context.dev 搜索 | 1 天 | 开启中，无回应 | 🔴 社区互动度低（0 👍、0 评论），但用例清晰 |

**备注：**

- 这是过去 24 小时内唯一的开放议题，尚未收到社区反应或评论。
- 缺乏互动可能表明该功能请求处于早期可见阶段，或仅服务于特定细分用例（具有特定搜索需求的团队部署）。
- 建议维护者进行审阅，以确认收到该请求并评估其与路线图的对齐情况。

---

## 摘要表

| 类别 | 状态 |
|------|------|
| **版本发布** | ✅ 过去 24 小时内无发布 |
| **代码活动** | ⚠️ 无 Pull Request 合并或关闭 |
| **议题活动** | 🟡 1 个新功能请求（开启中） |
| **缺陷报告** | ✅ 无 |
| **社区互动** | ⚠️ 低（0 反应、0 评论） |
| **项目健康状况** | 🟢 稳定，活跃度低 |

---

*日报结束*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate an English technical project digest into Simplified Chinese. Let me carefully translate this while following the rules:

1. Output ONLY the translation. No preamble, no explanation, no markdown fences around the whole output.
2. Preserve the Markdown structure exactly: headings, tables (including column alignment rows), lists, blockquotes, bold/italic, horizontal rules, emoji.
3. Keep URLs, link targets, code spans, code blocks, numbers and dates verbatim.
4. Keep project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form — do not translate them.
5. Use natural technical Chinese, the register of a Chinese developer newsletter — not a literal word-for-word rendering.

Let me translate this carefully:

---

# QwenPaw 项目速报

**日期：** 2026-12-22  
**项目：** agentscope-ai/QwenPaw  
**仓库：** https://github.com/agentscope-ai/QwenPaw

---

## 1. 今日概览

2026年12月22日，QwenPaw 保持高开发活跃度，过去24小时内共有29个 issue 和50个 PR 更新。今日未发布新版本，但取得了显著进展，21个 PR 已合并/关闭。社区正积极修复多个关键 bug，包括影响 CJK 密集上下文的严重 token 计数问题（#9295）和后台任务通知错误路由问题（#9412）。项目还在处理插件生命周期管理、MCP 连接以及 Docker 运行时和移动端 Web App 访问相关的平台集成问题。整体健康评估：**活跃开发阶段，多个关键修复已进入审核流程**。

---

## 2. 版本发布

**今日无新版本发布。** 最新稳定版仍为 **v2.3.1**，Creator 插件 v2.1.1 正等待通过 PR #9356 合并。


---

## 3. 项目进展

### 本日合并/关闭的 PR

| PR | 标题 | 影响范围 |
|----|------|----------|
| [#8787](https://github.com/agentscope-ai/QwenPaw/pull/8787) | 向插件主题暴露语义颜色角色 | 插件主题可扩展性 |
| [#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933) | 修复 video_memory coerce root themes | 稳定性修复 |
| [#9219](https://github.com/agentscope-ai/QwenPaw/pull/9219) | 修复 WebSocket 升级时 HTTP 500 错误 | SDK 通道稳定性 |
| [#9102](https://github.com/agentscope-ai/QwenPaw/pull/9102) | 修复 runner_process stderr UTF-8 乱码 | Windows 插件日志 |
| [#9292](https://github.com/agentscope-ai/QwenPaw/pull/9292) | 修复备份计数导致工作区被归档 | 备份可靠性 |

### 审核中的重要 PR

| PR | 标题 | 规模 | 优先级 |
|----|------|------|--------|
| [#9398](https://github.com/agentscope-ai/QwenPaw/pull/9398) | 刷新内置模型目录，移除已停用模型 | XXXL | 高 |
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) | 统一控制台、渠道和后台任务的会话消息 | XXXL | 高 |
| [#9397](https://github.com/agentscope-ai/QwenPaw/pull/9397) | 强化前端插件生命周期和跨标签页安装 | XXXL | 高 |
| [#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356) | Creator 2.1.1 发布，包含切分感知规划 | XXL | 中 |
| [#8804](https://github.com/agentscope-ai/QwenPaw/pull/8804) | 加快启动后首次聊天响应 | L | 性能 |
| [#9313](https://github.com/agentscope-ai/QwenPaw/pull/9313) | 内存索引维护采用单次飞行模式 | M | 并发 |

### 今日新增 PR

- [#9416](https://github.com/agentscope-ai/QwenPaw/pull/9416) — `fix(app): 让任务通知唤醒轮次遵循正常审批解析` — 直接修复 issue #9412
- [#9415](https://github.com/agentscope-ai/QwenPaw/pull/9415) — `fix(agents): 当目标完成以滚动标题结束时保留答案`
- [#9414](https://github.com/agentscope-ai/QwenPaw/pull/9414) — `fix(tasks): 强化后台任务通知所有权和策略`
- [#9413](https://github.com/agentscope-ai/QwenPaw/pull/9413) — `fix(security): 不让技能扫描超时跳过检查`

---

## 4. 社区热点

### 最活跃的讨论

**1. Token 计数与上下文管理危机**（[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)）  
- **活跃度：** 9条评论，3.49M token 会话案例  
- **问题：** 三重上下文计量缺陷叠加导致无限增长；CJK token 计数低估导致压缩触发器失效  
- **影响：** 生产部署中连续68次请求失败  
- **相关：** 多智能体部署反馈（#9401）列举21个平台问题

**2. 插件依赖持久化**（[#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)，[#9319](https://github.com/agentscope-ai/QwenPaw/issues/9319)）  
- **活跃度：** 各4条评论，关联问题  
- **问题：** 容器重建擦除 `/app/venv`，导致 qwenpaw-creator 插件永久失败  
- **状态：** #9319 以变通方案关闭；#9283 仍待解决

**3. 移动端 Web App / 中继连接**（[#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362)，[#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366)）  
- **活跃度：** 各2-3条评论，1-3个 👍  
- **问题：** 认证后 WSS 握手返回 503 UNAVAILABLE；`_same_origin` 拒绝平台嵌入的控制台  
- **影响：** Desktop 2.3.1 上"添加到手机"功能失效

**4. 后台任务通知错误路由**（[#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412)）  
- **活跃度：** 3条评论，今日创建  
- **问题：** 通知可能路由到错误的会话、创建新聊天、强制跳过审批  
- **响应：** 修复 PR #9416 已提交

### 社区潜在需求分析

1. **生产环境可靠性：** 多个问题（#9295、#9335、#9390）源于生产部署场景，表明企业级采用正在增长
2. **跨平台一致性：** Windows 特定 bug（#9335、#9197）和 macOS 观察表明平台差异带来的挑战
3. **插件生态健康：** 依赖生命周期（#9283、#9397）和主题可扩展性（#8787）是主要关注领域
4. **提供商集成：** ChatGPT 订阅缓存（#9328）和模型回退（#9329）问题表明复杂多提供商场景

---

## 5. Bug 与稳定性

### 严重级别（影响生产）

| Issue | 标题 | 状态 | 修复 PR |
|-------|------|------|---------|
| [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | 压缩触发器低估 CJK 上下文（3.49M tokens） | OPEN | — |
| [#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412) | 后台任务通知路由到错误会话 | OPEN | [#9416](https://github.com/agentscope-ai/QwenPaw/pull/9416) |
| [#9390](https://github.com/agentscope-ai/QwenPaw/issues/9390) | Hub Docker 运行时子代理调用时 HTTP 401 | OPEN | — |

### 高优先级（功能损坏）

| Issue | 标题 | 状态 | 修复 PR |
|-------|------|------|---------|
| [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) | 中继 WSS 握手 503 UNAVAILABLE | OPEN | — |
| [#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310) | MCP stdio 首次连接超时后禁用客户端 | OPEN | [#9360](https://github.com/agentscope-ai/QwenPaw/pull/9360) |
| [#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328) | ChatGPT 订阅 0% prompt 缓存命中率 | OPEN | — |
| [#9335](https://github.com/agentscope-ai/QwenPaw/issues/9335) | Windows 会话创建 PermissionError | OPEN | — |
| [#9329](https://github.com/agentscope-ai/QwenPaw/issues/9329) | 达到 ChatGPT 限额时未触发模型回退 | OPEN | — |

### 中优先级（体验降级）

| Issue | 标题 | 状态 | 修复 PR |
|-------|------|------|---------|
| [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) | "添加到手机"二维码流程 403 源验证失败 | OPEN | — |
| [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | 微信轮询高频率循环 ~25 req/s | OPEN | — |
| [#9302](https://github.com/agentscope-ai/QwenPaw/issues/9302) | 旧版迁移追加预保留历史记录 | OPEN | — |
| [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | MCP GitHub 连接失败（503 inactive） | OPEN | — |

### 最近修复

- [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) — WebSocket 升级 HTTP 500（PR #9219 已合并）
- [#9102](https://github.com/agentscope-ai/QwenPaw/issues/9102) — runner_process UTF-8 stderr 乱码（PR #9102 已合并）
- [#9319](https://github.com/agentscope-ai/QwenPaw/issues/9319) — 运行时镜像升级后工作区重建（以变通方案关闭）

---

## 6. 功能需求与路线图信号

### 高优先级功能请求

| Issue | 标题 | 信号 |
|-------|------|------|
| [#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323) | 技能目录预算、诊断、按需加载 | 89个技能 = 22.6k 字符 > 工作区 prompts（15.2k）；明确的性能问题 |
| [#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085) | 定时任务会话 ID 下拉菜单显示对话名称 | 定时任务 UX 改进 |
| [#9267](https://github.com/agentscope-ai/QwenPaw/issues/9267) | 为 harness agents 提供会话级模型选择 | 多用户报告的模型作用域限制 |
| [#9341](https://github.com/agentscope-ai/QwenPaw/issues/9341) | 向 shell 子进程注入每轮上下文到环境变量 | 安全性/可观测性增强 |
| [#9411](https://github.com/agentscope-ai/QwenPaw/issues/9411) | 节流检查点自动 git gc | 防止资源耗尽 |

### 新功能提案

| Issue | 标题 | 贡献者 |
|-------|-----|--------|
| [#9408](https://github.com/agentscope-ai/QwenPaw/issues/9408) | 添加 Context.dev 作为 web_search 提供商 | MENGUEDAVIS |
| [#9407](https://github.com/agentscope-ai/QwenPaw/issues/9407) | 阿拉伯语（ar-EG）i18n 支持 | veyrion-dev |
| [#9406](https://github.com/agentscope-ai/QwenPaw/issues/9406) | 后续：清除 redact_url 云签名 URL 参数 | saurbhasinghk |

### 路线图指标

1. **插件系统成熟度：** PR #8787、#9397、#9406 表明插件主题和生命周期强化是战略优先项
2. **性能优化聚焦：** #8804（启动加速）和 #9313（内存索引单次飞行）表明正在进行性能优化冲刺
3. **模型目录维护：** #9398（XXXL 重构）清理停用模型并收紧元数据
4. **会话消息统一：** #9286（XXXL 进行中）旨在统一控制台、渠道和后台任务的行为

---

## 7. 用户反馈总结

### 关键痛点

**1. 生产环境可靠性担忧**  
- 多位用户报告会话失败和无限 token 增长（#9295、#9401）
- 部署失败导致长时间停机（观察到连续68次请求失败）
- Docker 运行时环境变量问题导致 401 错误（#9390）

**2. 插件生态脆弱性**  
- 容器重建破坏插件依赖（#9283）
- 插件状态跨版本升级无法保持（#9319）
- MCP 客户端连接失败或永久禁用（#9310、#9410）

**3. 跨平台不一致**  
- Windows 特定会话创建失败（#9335）
- Windows 文件路径处理问题（#9197）
- 微信渠道错误时高频循环（#9368）

### 正面信号

- 社区参与活跃：24小时内50个 PR 更新，表明贡献者活动健康
- 关键 bug 响应迅速：#9412 今日报告，修复 PR #9416 当日提交
- 国际化兴趣：社区提出阿拉伯语支持（#9407）
- 首次贡献者活跃：#9409（Context.dev 提供商）、#9292（备份修复）

### 满意度指标

- 多智能体部署用户投入大量时间反馈（#9401：21个平台问题 + 5个文档问题）
- 详细的问题报告，包含复现步骤和环境信息
- 用户主动分类和拆分跟踪问题

---

## 8. 待办事项监控

### 需要维护者关注的问题（超过3天无回应）

| Issue | 标题 | 时长 | 活动 |
|-------|------|------|------|
| [#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725) | /model 命令无法切换渠道中固定会话的模型 | 39天 | 1条评论 |
| [#9102](https://github.com/agentscope-ai/QwenPaw/issues/9102) | runner_process 插件工作进程无日志 | 16天 | 2条评论（已解决） |
| [#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085) | 定时任务会话 ID 下拉菜单 UX | 16天 | 2条评论 |
| [#9267](https://github.com/agentscope-ai/QwenPaw/issues/9267) | Codex 会话级模型选择 | 8天 | 2条评论 |
| [#9332](https://github.com/agentscope-ai/QwenPaw/issues/9332) | MCP 标签页 UI 未完成 | 5天 | 1条评论 |

### 长期未合并的 PR

| PR | 标题 | 时长 | 状态 |
|----|------|------|------|
| [#8434](https://github.com/agentscope-ai/QwenPaw/pull/8434) | 添加快速添加模型按钮（修复 #4036） | 约57天 | 审核中 |
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) | 统一会话消息（WIP） | 7天 | 进行中，活跃 |
| [#8804](https://github.com/agentscope-ai/QwenPaw/pull/8804) | 加快启动后首次聊天响应 | 34天 | 审核中 |

### 优先分类请求

1. **#9295** — 影响 CJK 部署的关键 token 计数 bug；需确认根本原因并给出预计时间
2. **#9323** — 规模化技能目录性能；功能请求有清晰数据但无维护者回应
3. **#9401** — 全面的多智能体反馈，包含21个子问题；请求分类或拆分为子 issue
4. **#9362/#9366** — 移动端 Web App 损坏；影响移动端访问功能

---

## 摘要统计

| 指标 | 数值 |
|------|------|
| 活跃 Issue（24小时） | 26 |
| 关闭 Issue（24小时） | 3 |
| 活跃 PR（24小时） | 29 |
| 合并/关闭 PR（24小时） | 21 |
| 新版本发布 | 0 |
| 关键 Bug | 3 |
| 高优先级修复 PR | 7 |
| 功能请求 | 9 |

**速报编制日期：** 2026-12-22  
**数据来源：** GitHub agentscope-ai/QwenPaw 活动信息流</think>



</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate it naturally while preserving the Markdown structure, tables, URLs, code references, and technical terminology. Let me go through it carefully.

Key things to preserve:
- Markdown structure (headings, tables, lists)
- URLs
- Issue/PR numbers and links
- Code blocks and inline code
- Project names, repository slugs
- Technical terms

I'll translate it into natural, fluent technical Chinese, appropriate for a Chinese developer newsletter audience.
</think>


# ZeroClaw 项目日报 — 2026-12-22

## 1. 今日概览

2026年12月22日，ZeroClaw 展现出强劲的开发势头，过去24小时内有42个 Issue 和50个 PR 发生更新。共关闭27个 Issue 和19个 PR，体现出高效的问题分流与代码合并能力。当前工作重心高度集中在**凭证作用域与安全**领域（RFC #12422 引发30条讨论），多个重要 PR 正推进运营商托管凭证、受限 SSH/WebDAV/浏览器认证以及多云密钥库集成。今日还修复了三个关键 S0 级安全漏洞，包括一处内存处理中的数据丢失风险以及一项白名单绕过漏洞。社区正在积极推进 V1/V2 Goal Mode 路线图，同时为微软2027年1月 TTS API 停用作准备。

---

## 2. 版本发布

**今日无新版本发布。** 项目在 master 分支上持续开发，过去24小时内未发布任何标签版本。

---

## 3. 项目进展

### 已合并/关闭的 PR（19个）

| PR | 描述 | 状态 |
|---|---|---|
| [#12948](https://github.com/zeroclaw-labs/zeroclaw/pull/12948) | 移除内存重排序旋钮的过时 inert-knob 警告 | CLOSED |
| [#13470](https://github.com/zeroclaw-labs/zeroclaw/pull/13470) | 在每别名防抖批次中保留分片媒体（修复 Signal 问题） | CLOSED |
| [#13573](https://github.com/zeroclaw-labs/zeroclaw/pull/13573) | 为会话/状态扩展计划持久化异常 | OPEN |
| [#13572](https://github.com/zeroclaw-labs/zeroclaw/pull/13572) | 使用 LLD 链接器进行 GNU 构建/测试（修复 mold 2.30 终止问题） | OPEN |

### 正在推进的重要 Open PR

| PR | 描述 | 规模 | 状态 |
|---|---|---|---|
| [#9745](https://github.com/zeroclaw-labs/zeroclaw/pull/9745) | 知识图谱的按代理归属与作用域隔离 | XL | OPEN（待维护者审核） |
| [#12695](https://github.com/zeroclaw-labs/zeroclaw/pull/12695) | 远程文件的受限 WebDAV 操作 | XL | OPEN |
| [#12659](https://github.com/zeroclaw-labs/zeroclaw/pull/12659) | SSH 作用域密码与 TOTP 认证至密钥库授权 | XL | OPEN |
| [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596) | 浏览器作用域用户名/密码与 TOTP 独立处理 | XL | OPEN |
| [#12482](https://github.com/zeroclaw-labs/zeroclaw/pull/12482) | 在外部云密钥库中配置目录凭证 | XL | OPEN |
| [#12481](https://github.com/zeroclaw-labs/zeroclaw/pull/12481) | 在 OpenBao 中配置受限目录凭证 | XL | OPEN |
| [#12517](https://github.com/zeroclaw-labs/zeroclaw/pull/12517) | 在 RFC 12422 下保留扩展目录待审状态 | XL | OPEN |
| [#11194](https://github.com/zeroclaw-labs/zeroclaw/pull/11194) | Microsoft Teams（Bot Framework）频道 | XL | OPEN |
| [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) | 本地 Turso 原生预览（新建存储专用） | XL | OPEN（草稿） |
| [#13496](https://github.com/zeroclaw-labs/zeroclaw/pull/13496) | 钉钉思考/完成情感反应 | L | OPEN |
| [#12198](https://github.com/zeroclaw-labs/zeroclaw/pull/12198) | 默认转录提供商回退机制 | L | OPEN |
| [#12442](https://github.com/zeroclaw-labs/zeroclaw/pull/12442) | 可选通知被拒收 Matrix 发送者的所有者 | L | OPEN |

---

## 4. 社区热点

### 按讨论热度排序的热门 Issue

1. **[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) — RFC：运营商托管出站凭证的受限使用**
   - **评论数：** 30 | **状态：** OPEN
   - **摘要：** 提出一种安全层，允许运营商授权代理执行服务任务，而不向模型、聊天或技能文本暴露底层凭证。
   - **底层需求：** 企业及注重安全的运营商需要凭证隔离——代理应通过运营商控制的授权访问外部服务（API、数据库），而非直接使用原始密钥，防止凭证意外泄露或滥用。

2. **[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) — 只写 WebUI 凭证管理与受限密钥引用**
   - **评论数：** 8 | **状态：** OPEN
   - **摘要：** 配套的 RFC 实现追踪 WebUI 凭证写操作和密钥引用作用域。
   - **底层需求：** 运营商需要一个界面来管理凭证而不向代理暴露，并需要受限引用机制防止凭证轮换破坏代理配置。

3. **[#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) — 支持原生主机集成的远程文件工具**
   - **评论数：** 7 | **状态：** OPEN
   - **摘要：** 可选的 Rust 原生远程文件工具，支持运营商注册的远程根目录和明确的代理文件操作授权。
   - **底层需求：** 代理需要受控访问远程文件系统（例如从 REPORTS 复制 PDF 到 REVIEW_INBOX），边界由运营商定义。

4. **[#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447) — 支持受限凭证的 Wazuh 调查工具**
   - **评论数：** 6 | **状态：** OPEN
   - **摘要：** 原生 Rust 集成 Wazuh SIEM，有边界的只读操作，可选告警触发路径。
   - **底层需求：** 安全运营团队希望代理能够调查 SIEM 告警，而不暴露 SIEM 凭证或提供修复能力。

5. **[#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) — 工作区文件与内存变更历史**
   - **评论数：** 6 | **状态：** OPEN（已接受）
   - **摘要：** 追踪代理对 `SOUL.md`、`AGENTS.md` 及工作区其他文件的自我修改，提供历史记录与审计轨迹。
   - **底层需求：** 随着代理演进自身行为和指令，运营商需要了解变更内容及时间——这对合规和调试尤为重要。

---

## 5. 缺陷与稳定性

### 今日修复的关键（S0）漏洞

| Issue | 严重级别 | 摘要 | 修复 PR |
|---|---|---|---|
| [#13308](https://github.com/zeroclaw-labs/zeroclaw/issues/13308) | **S0 — 数据丢失/安全** | `memory clear` 删除了另一代理的同名密钥内存 | — |
| [#11058](https://github.com/zeroclaw-labs/zeroclaw/issues/11058) | **S0 — 数据丢失/安全** | `allowed_commands` 条目使高风险命令免于 `block_high_risk_commands`，无提示执行且无日志 | 进行中 |
| [#12118](https://github.com/zeroclaw-labs/zeroclaw/issues/12118) | **S0 — 白名单绕过** | `cmd.exe` shell 方言将工作区写入的 `git.bat` 解析为白名单内的 `git` | — |

### 高优先级/关键时限

| Issue | 严重级别 | 摘要 | 截止日期 |
|---|---|---|---|
| [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) | 低→硬性失败 | OpenAI TTS 提供商回退至 `tts-1`，OpenAI 将于 **2027年1月6日** 关闭该端点 | 2027-01-06 |

### 中等/降级行为（S2）

| Issue | 摘要 |
|---|---|
| [#12492](https://github.com/zeroclaw-labs/zeroclaw/issues/12492) | 仪表板对话忽略运行时配置文件中 thinking 设置 |
| [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) | Piper TTS 向 Piper HTTP 服务器发送 OpenAI 风格请求 |
| [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) | 定时提醒声称已投递但未配置投递目标 |
| [#13540](https://github.com/zeroclaw-labs/zeroclaw/issues/13540) | 频道热重载丢失已解析的数据目录 |
| [#12998](https://github.com/zeroclaw-labs/zeroclaw/issues/12998) | Discord/Matrix 多消息模式丢失工具前叙述内容 |
| [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) | `memory reindex` 在 `memory clear` 后恢复已清除条目 |

---

## 6. 功能请求与路线图信号

### 正在推进的高影响力功能

| Issue/PR | 功能 | 优先级 | 备注 |
|---|---|---|---|
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) | **Goal Mode 实施路线图** | P2 | V1 & V2 已接受；V3 RFC 待定。追踪 #8303、#9702、#9703 |
| [#10969](https://github.com/zeroclaw-labs/zeroclaw/issues/10969) | **Cron/心跳调度的抖动窗口** | P2 | 防止相同 cron 表达式的代理同时触发 |
| [#11867](https://github.com/zeroclaw-labs/zeroclaw/issues/11867) | **任务级 SSH 复用与确定性清理** | — | 减少连接认证开销和速率限制 |
| [#13418](https://github.com/zeroclaw-labs/zeroclaw/issues/13418) | **简化的代理优先 WebUI 工作区** | — | 无需导航管理页面即可直接切换代理 |
| [#11674](https://github.com/zeroclaw-labs/zeroclaw/pull/11674) | **Tsubasa 自定义提供商标配** | Low | 新增 OpenAI 兼容提供商标配文档 |
| [#11751](https://github.com/zeroclaw-labs/zeroclaw/issues/11751) | **邮件频道：私有 CA 的 TLS CA 证书路径** | — | 进行中 |

### 预计下一版本主题
基于活跃的 RFC #12422、凭证作用域安全工作和已合并的基础设施（#12408 受限 HTTP、#12438 原生 SSH 代理），下一版本可能聚焦：
1. **运营商托管凭证作用域**（RFC 驱动，安全导向）
2. **受限远程文件操作**（WebDAV + SSH 集成）
3. **按代理的内存归属**（PR #9745）
4. **Microsoft Teams 频道正式版**（PR #11194）
5. **本地 Turso 内存后端**（PR #12784，征集设计反馈的草稿）

---

## 7. 用户反馈摘要

### 发现的痛点

| 主题 | 证据 | 影响 |
|---|---|---|
| **凭证安全** | RFC #12422（30条评论），多个作用域相关 PR | 高——没有运营商控制的凭证委托，企业无法采用 |
| **内存隔离** | S0 漏洞 #13308，按代理归属 PR #9745 | 关键——多代理部署中存在跨代理数据丢失风险 |
| **Shell 安全绕过** | S0 漏洞 #11058、#12118 | 关键——高风险命令可在无审批或无日志情况下执行 |
| **仪表板思考配置未生效** | 漏洞 #12492 | 中——启用原生思考的用户在 WebUI 中体验降级 |
| **定时提醒投递语义不清** | 漏洞 #13493 | 中——用户设置了提醒但未获知未配置投递目标 |
| **Ollama 超时默认值未生效** | 漏洞 #13207 | 中——小机器上的本地模型用户面临过早超时 |

### 满意度信号
- **WhatsApp 图片处理**（PR #11255）填补了长期缺口，与 Telegram 拉齐功能对等性
- **语音笔记 STT 回显**（PR #10932）为转录错误提供可见性
- **可配置确认反应**（PR #11753）提升运营商定制能力

---

## 8. 待办关注区

### 需要维护者关注的 Issue

| Issue | 存在时间 | 摘要 | 优先级 |
|---|---|---|---|
| [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) | 约9个月 | 工作区文件与内存变更历史（已接受，无 PR） | P2 |
| [#9745](https://github.com/zeroclaw-labs/zeroclaw/pull/9745) | 约4个月 | 知识图谱按代理作用域隔离（待维护者审核） | P1 |
| [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) | 约1个月 | 追踪 Python SSH 任务辅助工具的废弃（下沉等待分配者权限） | — |
| [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) | 约24天 | 本地 Turso 预览（草稿征集设计反馈） | — |

### 停滞的安全项目

| Issue | 摘要 | 风险 |
|---|---|---|
| [#11058](https://github.com/zeroclaw-labs/zeroclaw/issues/11058) | `allowed_commands` 绕过 `block_high_risk_commands` | 高（进行中） |
| [#12118](https://github.com/zeroclaw-labs/zeroclaw/issues/12118) | `cmd.exe` 白名单绕过 | 高（S0） |

---

*本日报基于 2026-12-22 ZeroClaw（zeroclaw-labs/zeroclaw）仓库活动数据生成。所有链接均指向该 GitHub 仓库。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*