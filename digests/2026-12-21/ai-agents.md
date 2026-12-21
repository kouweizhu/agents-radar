# OpenClaw 生态日报 2026-12-21

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-21 01:31 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate this entire technical report from English to Simplified Chinese. I need to:

1. Translate all the text content while preserving the Markdown structure
2. Keep all URLs, issue/PR numbers, usernames, file paths, version tags as-is
3. Use natural technical Chinese register
4. Output ONLY the translation with no preamble or explanation
5. No markdown fences around the whole output

Let me carefully translate this section by section, maintaining the exact structure.

Key terms to handle:
- "Project Digest" - 项目摘要/项目概览
- "Releases" - 发布动态
- "Project Progress" - 项目进展
- "Community Hot Topics" - 社区热点
- "Bugs & Stability" - 缺陷与稳定性
- "Feature Requests & Roadmap Signals" - 功能请求与路线图信号
- "User Feedback Summary" - 用户反馈摘要
- "Backlog Watch" - 积压事项关注
- "Summary Assessment" - 总结评估

Technical terms:
- PR (Pull Request) - 保持 PR 或译为拉取请求
- Issue - 问题/工单
- Gateway - 网关
- Control UI - 控制界面
- Plugin - 插件
- WebSocket - 保持
- ARM64 - 保持
- Raspberry Pi - 树莓派
- MCP - 保持 (Model Context Protocol)
- OAuth - 保持
- DeepSeek - 保持
- ProxyAPI - 保持
- OpenClaw ID - 保持

Let me translate this carefully maintaining all formatting.
</think>


# OpenClaw 项目摘要 — 2026-12-21

## 1. 今日概览

OpenClaw 保持高频率的开发节奏，过去 24 小时内有 **500 个 issue 和 500 个 PR** 更新，体现了积极的维护状态和社区参与度。今日无新版本发布。项目整体呈现出健康的 open/closed 比例（issue 约 57% 处于 open 状态，PR 约 58% 处于 open 状态），说明工单分流和解决流程运转良好。当前重点方向包括：受限环境下的内存优化、跨平台稳定性修复（Windows/macOS/Android/iOS）以及控制界面（Control UI）的用户体验改进。今日有多个安全相关功能取得进展，包括 WebSocket 认证和远程访问升级路径。

---

## 2. 发布动态

**今日无新版本** 发布。项目维持在上一个稳定版本。

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 标题 | 状态 |
|----|------|------|
| [#229125](https://github.com/openclaw/openclaw/pull/229125) | fix: 清除登录后浏览器面板中的过时错误 | CLOSED |
| [#229134](https://github.com/openclaw/openclaw/pull/229134) | improve(ui): 减少长菜单中每次按键的工作量 | CLOSED |
| [#229094](https://github.com/openclaw/openclaw/pull/229094) | fix(memory): 遗忘包含 /sessions/ 链接的导入消息 | CLOSED |
| [#229133](https://github.com/openclaw/openclaw/pull/229133) | fix: 工作树清理推迟到工作区合并完成 | CLOSED |

### 今日新提交/推进中的重要 PR

| PR | 作者 | 领域 | 摘要 |
|----|------|------|------|
| [#229154](https://github.com/openclaw/openclaw/pull/229154) | obviyus | control-ui | 跨冷连接和配置刷新竞态场景保持 app_open 时序 |
| [#229145](https://github.com/openclaw/openclaw/pull/229145) | steipete | agents | 启用压缩时避免回复前重复加载聊天历史 |
| [#229144](https://github.com/openclaw/openclaw/pull/229144) | roboclaw-bot | web-ui | 设备报告同名时分开显示已连接设备 |
| [#229153](https://github.com/openclaw/openclaw/pull/229153) | daniel-lxs | plugins | 关闭仅空闲模式时恢复等待中的周期性自动化 |
| [#228534](https://github.com/openclaw/openclaw/pull/228534) | indra622 | web-ui | 流式回复结束时保持可见、聊天内容原地不动 |
| [#228382](https://github.com/openclaw/openclaw/pull/228382) | hannesrudolph | chat | 通过同一模型输入路径发送音频文件和麦克风片段 |
| [#228979](https://github.com/openclaw/openclaw/pull/228979) | jalehman | gateway | 升级 OpenClaw ID 远程访问时不改变 claw 地址 |
| [#228982](https://github.com/openclaw/openclaw/pull/228982) | jalehman | gateway | 从控制界面设置或升级远程访问而不丢失地址 |
| [#229142](https://github.com/openclaw/openclaw/pull/229142) | brettdaman | gateway | 允许 WebSocket 客户端在首条消息中用受保护密钥认证 |

---

## 4. 社区热点

### 互动最活跃的 Issue（按评论数排序）

| Issue | 标题 | 评论数 | 优先级 | 核心主题 |
|-------|------|--------|--------|----------|
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 降低受限 ARM64 主机上网关启动时的内存占用 | 36 | P2 | **内存优化** — 网关在 1 GiB ARM64 限制下首次模型响应前崩溃 |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | 大会话上下文读取在应用限制前扫描完整对话记录 | 35 | P1 | **性能问题** — Telegram 会话含 231,865 条事件时读取耗时 19–25 秒 |
| [#209231](https://github.com/openclaw/openclaw/issues/209231) | 系统提示词错误地将 docs.openclaw.ai 描述为已安装文档的镜像 | 34 | P2 | **文档不一致** — 智能体阅读的文档包含其版本不支持的设置项 |
| [#50093](https://github.com/openclaw/openclaw/issues/50093) | WhatsApp：重新连接后补充错过的消息 | 23 | P1 | **消息可靠性** — 断线窗口期间静默丢失消息 |

### 深层需求分析

1. **资源受限环境部署**：Issue #192547 反映了在 ARM64 硬件（树莓派、边缘设备）上自托管 AI 智能体的增长需求。1 GiB 内存上限对爱好者和物联网用例而言是阻塞性问题。

2. **长会话性能**：Issue #185111 揭示了会话持久化场景下的扩展挑战。高频聊天工作流用户（如 Telegram 机器人）需要 O(1) 的上下文访问，而非 O(n) 的全量扫描。

3. **文档完整性**：Issue #209231 暴露了版本门控文档交付的缺口。使用稳定版本的用户不应接触到尚未发布的功能文档。

4. **多平台可靠性**：WhatsApp 消息补充（#50093，23 条评论）强调了对跨消息渠道的离线/重连处理的迫切需求。

---

## 5. 缺陷与稳定性

### 严重/高优先级缺陷

| Issue | 标题 | 严重程度 | 影响范围 | 修复 PR? |
|-------|------|----------|----------|----------|
| [#169844](https://github.com/openclaw/openclaw/issues/169844) | Windows 控制界面上网关更新卡在"激活中" | P0 | 崩溃循环、网关不可用 | 无 |
| [#140085](https://github.com/openclaw/openclaw/issues/140085) | ask_user 工具消息无法送达 Telegram，会话无限挂起 | P0 | 消息丢失、无限挂起 | 无 |
| [#138409](https://github.com/openclaw/openclaw/issues/138409) | 插件更新期间 gateway-active-work 死锁 | P0 | 崩溃循环 | 无 |
| [#159373](https://github.com/openclaw/openclaw/issues/159373) | 主线程堆每增长 ~0.35 GiB/h — 每 12–15 小时需重启 | P2 | 崩溃循环 | 无 |

### 值得关注的行为缺陷

| Issue | 标题 | 严重程度 | 平台 | 备注 |
|-------|------|----------|------|------|
| [#153044](https://github.com/openclaw/openclaw/issues/153044) | macOS 对话模式每次启动仅接受一轮交互 | P1 | macOS | 首次交换后音频采集失效 |
| [#200610](https://github.com/openclaw/openclaw/issues/200610) | Windows 保留的更新器运行时无法删除（路径超出 MAX_PATH） | P2 | Windows | 卸载程序留下残留文件 |
| [#198373](https://github.com/openclaw/openclaw/issues/198373) | 通过 OpenAI 兼容路由使用时提示缓存命中率跌至 ~1%（回归） | P2 | 回归问题 | DeepSeek 经 ProxyAPI 缓存读取失效 |
| [#200095](https://github.com/openclaw/openclaw/issues/200095) | Android 新建对话创建嵌套会话、拒绝置顶 | P2 | Android | 重度用户遭遇 UX 摩擦 |

### 安全敏感问题

| Issue | 标题 | 严重程度 | 类型 |
|-------|------|----------|------|
| [#228483](https://github.com/openclaw/openclaw/issues/228483) | 配置了 tools.fs.workspaceOnly 的智能体被引导访问被禁路径的文档 | P2 | 安全/UX |
| [#228500](https://github.com/openclaw/openclaw/issues/228500) | 启用了只读权限的沙箱智能体无法阅读已安装文档 | P2 | 安全/UX |
| [#116052](https://github.com/openclaw/openclaw/issues/116052) | MCP OAuth：支持无需动态客户端注册的预注册客户端 | P2 | 认证提供者 |

---

## 6. 功能请求与路线图信号

### 高互动功能请求

| Issue | 标题 | 评论数 | 优先级 | 近期实现可能性 |
|-------|------|--------|--------|----------------|
| [#50093](https://github.com/openclaw/openclaw/issues/50093) | WhatsApp 重新连接后补充错过的消息 | 23 | P1 | **高** — 关键可靠性缺口 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram sendDice 支持消息工具 | 15 | P3 | 中等 — 小众场景增值功能 |
| [#159858](https://github.com/openclaw/openclaw/issues/159858) | 让空闲工作进程隔离体在小主机上释放内存 | 11 | P1 | **高** — 解决 #192547 根因 |
| [#167341](https://github.com/openclaw/openclaw/issues/167341) | 允许运维人员覆盖分类模型请求失败的用户可见文案 | 13 | P2 | 中等 — 定制化需求 |
| [#72591](https://github.com/openclaw/openclaw/issues/72591) | 智能体级 MCP 服务器作用域隔离 | 8 | P2 | **高** — 解决进程膨胀问题（12 个智能体 × 10 个服务器 = 120 个进程） |
| [#194186](https://github.com/openclaw/openclaw/issues/194186) | 语音通话插件的 Asterisk 提供商 | 6 | P3 | 中等 — 社区贡献待决策 |

### 路线图信号

- **内存优化**：#192547、#159858、#159373 等 issue 聚集表明，受限主机的内存管理是当前核心痛点。预计近期将推进工作进程隔离体生命周期优化和 V8 堆调优工作。
- **远程访问 V2**：PR #228979 和 #228982 表明 OpenClaw ID v2 迁移路径正在积极开发中。
- **移动端任务桌面化**：PR #211093（Android）和 #211092（iOS）暗示移动端任务导向工作流即将改进。
- **音频集成**：PR #228382（WAV/MP3 通过模型输入路径）推进了语音优先交互功能。

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 情绪 |
|------|------|------|
| **Windows 更新失败** | #169844、#199617、#200610 反复出现 | 强烈负面 — 用户网关无法正常使用 |
| **macOS 卸载清理不彻底** | #199697：Finder 项目达 8.29M+，无法删除 | 强烈负面 — 卸载后系统处于损坏状态 |
| **WhatsApp 消息丢失** | #50093：重新连接期间静默丢失消息 | 负面 — 监控工作流可靠性受损 |
| **长会话响应迟缓** | #185111：大型 Telegram 会话读取耗时 19–25 秒 | 负面 — 阻塞高容量使用场景 |
| **Android 导航异常** | #200095：嵌套会话、置顶被拒绝 | 中度不满 — 重度用户遭遇 UX 摩擦 |

### 正面信号

| 主题 | 证据 |
|------|------|
| **CLI/Doctor 修复能力** | PR #158723（修复外部管理的运行时状态）表明运维人员需要自助修复能力 |
| **提示缓存（正常工作状态下）** | Issue #198373 是回归问题；缓存正常工作时用户满意度良好 |
| **跨平台 CLI 功能对齐** | 多个 Linux 特定问题（distrobox、ARM64）表明 Linux 用户群体活跃 |

---

## 8. 积压事项关注

### 长期未响应的重要 Issue

| Issue | 标题 | 时长 | 评论数 | 优先级 | 状态 |
|-------|------|------|--------|--------|------|
| [#50093](https://github.com/openclaw/openclaw/issues/50093) | WhatsApp 重新连接后补充错过的消息 | 约 9 个月 | 23 | P1 | 开放，需产品决策 |
| [#72591](https://github.com/openclaw/openclaw/issues/72591) | 智能体级 MCP 服务器作用域隔离 | 约 8 个月 | 8 | P2 | 开放，需产品决策 |
| [#116052](https://github.com/openclaw/openclaw/issues/116052) | MCP OAuth 预注册客户端支持 | 约 5 个月 | 12 | P2 | 开放，需安全评审 |
| [#159858](https://github.com/openclaw/openclaw/issues/159858) | 空闲工作进程内存释放 | 约 3 个月 | 11 | P1 | 开放，需产品决策 |
| [#196505](https://github.com/openclaw/openclaw/issues/196505) | 内存索引中止而非重试 | 约 6 周 | 15 | P2 | 过时，需补充信息 |

### 待维护者评审的 PR

| PR | 标题 | 规模 | 优先级 | 状态 |
|----|------|------|--------|------|
| [#158723](https://github.com/openclaw/openclaw/pull/158723) | feat(doctor): 修复外部管理的运行时状态 | XL | P2 | ⏳ 待作者跟进 |
| [#228870](https://github.com/openclaw/openclaw/pull/228870) | fix(slack): 在重用的私信线程上下文中保留 bot 根节点 | XS | P2 | ⏳ 待作者跟进 |
| [#198882](https://github.com/openclaw/openclaw/pull/198882) | fix(deps): 移除捆绑 npm 中的有漏洞 undici | XS | P2 | 👀 可供维护者审阅 |

### 安全评审阻塞问题

| Issue | 标题 | 阻塞原因 |
|-------|------|----------|
| [#130251](https://github.com/openclaw/openclaw/issues/130251) | allow-always argv 绑定，每次脚本编辑后重新提示 | 需安全评审 |
| [#194402](https://github.com/openclaw/openclaw/issues/194402) | 将 toolOwnerPluginId 和 workspaceDir 转发至插件策略 | 需安全评审 |

---

## 总结评估

OpenClaw 展现出健康的开源项目指标：高 issue/PR 吞吐量、多平台覆盖以及积极的安全功能开发。主要稳定性问题集中在 **Windows 更新流程** 和 **受限硬件内存管理** 两个领域——这两个方向的针对性修复将显著提升用户体验。积压清单中有多个 P0/P1 问题搁置数月，值得维护者优先处理，尤其是 WhatsApp 消息可靠性和空闲工作进程内存优化。安全敏感功能（WebSocket 认证、远程访问 v2）正在推进，表明开发管线成熟度良好。

---

## 横向生态对比

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this, following the rules:
- Output ONLY the translation, no preamble or explanation
- Preserve the Markdown structure exactly
- Keep URLs, code spans, numbers, dates, version tags, issue/PR references verbatim
- Keep project names, repository slugs, usernames as-is
- Use natural technical Chinese register

Let me translate section by section carefully.

Title and header: "Personal AI Assistant & Agent Open-Source Ecosystem: Cross-Project Comparison Report" → "个人AI助手与Agent开源生态：跨项目对比报告"


Now I'm working through the table of contents, translating each section heading while preserving the exact hierarchy and structure. 我在处理表格中不同项目的技术规格数据，确保每行的内容和对应的项目信息都准确对应。 继续查看表格中的数据，包括WebSocket认证、远程访问v2等功能，然后按平台、发布周期、安全功能、Bug修复效率等维度对比这些工具的差异。

现在看到OpenClaw采用网关集中式架构配合控制界面，而Hermes Agent则基于桌面优先的设计，强调可插拔的扩展性。

ZeroClaw使用守护进程模式并依赖RFC驱动开发，QwenPaw则是网页优先配合频道集成的架构——这些不同的设计哲学反映了各自的技术栈选择。

现在转向内存管理和受限主机优化的话题，这个议题在OpenClaw的网关启动场景中很重要。

OpenClaw在ARM64设备上处理内存问题，包括空闲工作进程释放和堆增长问题，而QwenPaw则在长期记忆归档中处理引用计数，还有OpenClaw的内存索引重试机制以及Hermes Agent中缓存签名导致每次轮次重建的问题。

现在看到所有处理持久会话的项目都在向基于TTL的归档、隔离池和V8堆优化模式靠拢。接下来是跨平台稳定性的话题，涵盖Windows和macOS平台的问题，包括OpenClaw在Windows上的更新挂起、卸载时的路径限制和网关启动内存问题。

Hermes Agent在两个平台上都面临文件操作和启动时的问题，比如macOS上的主远程启动本地网关，而ZeroClaw则遇到了Windows上的端口绑定和权限问题。

现在看到跨平台稳定性仍然是各项目的主要痛点，Windows尤其棘手，多个项目都在独立处理平台特有的问题，但目前还没有任何项目能在Windows上完全兼容。接下来是安全与身份访问的强化工作。

现在转向安全功能的状态跟踪，包括ZeroClaw的凭证管理RFC和多个项目中的OAuth、令牌绑定和WebSocket认证实现，显示出整个生态正在向通用模式靠拢但仍有分散。

接下来看到多渠道消息可靠性的需求，特别是OpenClaw的WhatsApp消息重新同步和大型会话处理的性能问题。

现在转向QwenPaw、ZeroClaw和Hermes Agent在不同平台上的消息处理缺陷——包括微信的轮询频率问题、信号消息合并、以及各个平台特有的集成缺陷。这些都指向一个共同的架构挑战：处理持久连接、离线状态和重新连接的复杂性。最后表格总结了各项目在功能、安全性和维护者响应速度上的对比。 继续处理项目比较表，补充各平台的发布模型信息，包括OpenClaw的集中式网关架构、Hermes Agent的Rust重写进展、ZeroClaw的设计优先方法，以及QwenPaw的网页优先方案。

现在转向社区活跃度的分层分析，从快速迭代的OpenClaw到适度活跃的QwenPaw，再到完全沉寂的IronClaw，每个层级反映了不同的开发速度和社区参与度。

接下来看快速迭代项目的指标信号，包括OpenClaw的日关闭率、Hermes Agent的定期发布节奏、QwenPaw的维护者主导贡献模式，以及ZeroClaw面临的PR积压问题——这些指标共同揭示了各项目的维护健康状况。

同时，稳定性信号表明Hermes Agent正在进行Rust重写、ZeroClaw采用RFC驱动开发，而OpenClaw没有新版本发布——这些都是项目成熟度的重要标志。

现在看到七个关键趋势正在塑造技术格局：内存管理已成为首要工程挑战，所有活跃项目都在应对持久会话与受限部署目标的矛盾；Windows平台的可靠性问题持续存在，每个项目都遇到了Windows特有的缺陷。

安全架构虽然有收敛迹象但仍然分散，各项目独立重复实现相同的安全模式；多渠道可靠性是整个生态系统的共同弱点，跨平台的消息传递问题普遍存在；Rust正成为战略性的重写目标，Hermes Agent的Rust迁移将为整个生态系统提供宝贵的性能参考；分布式调度需要架构层面的投入。

此外，桌面重设计存在高回归风险，Hermes Agent的12月重设计已经产生了23个后续bug报告，而其他项目似乎从这一经验中汲取了教训。

现在我需要补充关键项目的健康指标表格，涵盖开放PR积压、关键bug数量、安全问题、设计文档和响应速度等方面，这样才能完整呈现各项目的实际状态。 Looking at the technical architecture differences between the four tools, I'm seeing that OpenClaw uses a centralized gateway with Python and a Control UI, Hermes Agent is moving from Python to Rust with a desktop-first plugin architecture, ZeroClaw takes a daemon-based approach with an ACP transport endpoint and RFC-driven design, and QwenPaw is web-centric with a console and Hub runtime. The release models vary significantly—OpenClaw uses periodic rollups, Hermes Agent follows semantic versioning with canary builds, while ZeroClaw and QwenPaw are on prior-cycle models. Now examining community metrics like OpenClaw's 500 issues daily.

Now I'm looking at the velocity metrics across the ecosystem: OpenClaw has rapid iteration with a fast bug closure rate, Hermes Agent maintains an active development cycle with regular releases, QwenPaw shows moderate activity driven primarily by maintainer Jack4A, and IronClaw appears dormant. I'm also tracking specific indicators like OpenClaw's 43% daily issue closure rate, Hermes Agent's December 19 v1.0.8 release, and the bottleneck where maintainer-driven work dominates QwenPaw's pull request volume.
</think>


# 个人AI助手与Agent开源生态：跨项目对比报告

**日期：** 2026-12-21 | **范围：** OpenClaw · Hermes Agent · ZeroClaw · QwenPaw

---

## 1. 生态总览

截至2026年12月21日，个人AI助手与Agent开源生态呈现出一个成熟但高度碎片化的格局。四个追踪项目 — OpenClaw、Hermes Agent、ZeroClaw和QwenPaw — 共同服务于自托管、本地优先和多渠道AI Agent市场，但各自追求截然不同的架构理念和用户定位。OpenClaw凭借活动量级一骑绝尘，每日处理的问题和PR更新量比第二名高出10倍。Hermes Agent保持着最严格的发布节奏，两天前刚发布了v1.0.8。ZeroClaw专注于企业级身份访问架构，并通过活跃的RFC流程推动设计演进。QwenPaw则在控制台交互体验和微信渠道深度上领先。IronClaw无任何活动记录，项目可能已归档或处于迁移状态。生态中的共同关注点 — 受限主机的内存优化、多平台稳定性、安全加固、调度可靠性 — 揭示了所有自托管Agent运行时面临的共性工程挑战。

---

## 2. 活动量对比

| 指标 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw | IronClaw |
|--------|----------|-------------|----------|---------|----------|
| **问题更新（24h）** | 500 | 50 | 33 | 15 | 0 |
| 问题开启/活跃 | 287 | — | 15 | 13 | — |
| 问题已关闭 | 213 | — | 18 | 2 | — |
| **PR更新（24h）** | 500 | 50 | 50 | 10 | 0 |
| PR开启 | 289 | — | 47 | 9 | — |
| PR已合并/关闭 | 211 | — | 3 | 1 | — |
| **发布（24h）** | 0 | 1（v1.0.8） | 0 | 0 | 0 |
| **最近发布** | 上个周期 | 2026年12月19日 | 上个周期 | 上个周期 | 未知 |
| **健康度评分** | 🔥🔥🔥🔥🔥 | 🔥🔥🔥🔥 | 🔥🔥🔥 | 🔥🔥 | ⬜ 无活动 |
| **活跃层级** | 第1层 — 极高 | 第2层 — 活跃 | 第2层 — 活跃 | 第3层 — 中等 | 第4层 — 停滞 |

*健康度评分综合反映近期活动密度、开放PR/Issue比率和发布节奏。OpenClaw的体量（500/500）远超所有竞品。*

---

## 3. OpenClaw的定位

### 相比竞品的优势

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|-----------|----------|-------------|----------|---------|
| **社区规模** | 遥遥领先（500/天更新） | 较大（50/天） | 中等（33–50/天） | 小型（15/天） |
| **平台覆盖广度** | Windows、macOS、Android、iOS、Linux、ARM64 | macOS、Windows、iOS、Android、Linux | Linux、macOS、Windows | Linux、Windows、微信（移动端） |
| **发布纪律** | 定期汇总 | 活跃（12月19日 v1.0.8） | 上个周期 | 上个周期 |
| **安全特性** | WebSocket认证密钥、远程访问v2 | OAuth Profile支持 | 身份访问RFC、令牌绑定 | 凭证作用域写入 |
| **Bug修复速度** | 高（24小时内关闭50%的问题） | 中等 | 低（24小时内仅关闭9%的问题） | 低（24小时内仅关闭13%的问题） |

### 技术路径差异

- **OpenClaw** 将跨平台对等和自托管部署（ARM64、1 GiB内存目标）作为首要目标。其控制台界面（Control UI）提供跨所有平台统一的网关管理体验。
- **Hermes Agent** 正处于纯Rust重写（#172721）的中期执行阶段，战略赌注在于性能与可移植性，代价是放弃Python生态的便利性。
- **ZeroClaw** 大力投入**RFC驱动架构**：其身份访问RFC（#12422）获得29条评论，是整个生态中讨论最热烈的单个Issue，表明该团队以设计优先文化换取短期速度、换取长期正确性。
- **QwenPaw** 聚焦于**控制台交互体验打磨**和**微信优先**多渠道集成，面向中文运维人员和移动端密集型工作流。

---

## 4. 共性技术关注领域

以下需求在两个或以上项目中同时出现，表明整个生态面临真正共同的工程挑战：

### 内存管理与受限主机优化

| 项目 | 具体需求 |
|---------|--------------|
| **OpenClaw** | 网关在1 GiB ARM64主机上启动崩溃（#192547）；闲置Worker内存释放（#159858）；每小时0.35 GiB堆增长（#159373） |
| **QwenPaw** | 长期记忆的引用计数归档（#8882）；过期条目累积无TTL或衰减机制 |
| **OpenClaw** | 内存索引以abort替代重试（#196505） |
| **Hermes Agent** | 缓存签名哈希导致每轮次重建（#159167） |

**信号：** 所有处理持久会话的项目都面临内存生命周期挑战。可以预期生态将逐步收敛到基于TTL的归档、Worker隔离池和V8/堆调优模式。

### 跨平台稳定性（Windows与macOS）

| 项目 | Windows问题 | macOS问题 |
|---------|---------------|----------|
| **OpenClaw** | 更新在"激活中"卡住（#169844）；卸载时超出MAX_PATH（#200610）；ARM64网关启动内存问题（#192547） | 残留更新程序运行时清理不彻底（#199697）：Finder项达829万条 |
| **Hermes Agent** | `write_file` stat/fstat st_ctime_ns不匹配（#126622）；Store构建验证（#172752 — 已修复）；安装脚本卡死、幽灵残留窗口（#173839） | 远程主控每次启动都启动本地网关（#151519）；macOS Talk模式每次启动仅接受一轮（#153044） |
| **ZeroClaw** | 端口绑定僵尸进程（#8800）；Windows上缺少forbidden_paths（#12124）；热重载丢失数据目录（#13540） | — |
| **QwenPaw** | SQLite在exFAT上DBMOVED（#9383）；特殊字符路径处理（#9289） | — |

**信号：** Windows是整个生态中问题最多的平台，多个项目独立出现平台特有的回归问题。目前没有任何项目实现了完整的Windows对等。

### 安全与身份访问加固

| 项目 | 特性 | 状态 |
|---------|---------|--------|
| **ZeroClaw** | 操作员托管凭证作用域RFC（#12422） | 29条评论 — 生态中最高 |
| **ZeroClaw** | 网关配对令牌绑定到花名册用户（#11286） | Open，`needs-author-action` |
| **ZeroClaw** | 设备会话的OIDC刷新授权（#12707） | ADR-017跟踪中 |
| **OpenClaw** | 首次消息中携带受保护密钥的WebSocket认证（#229142） | PR待合并 |
| **OpenClaw** | 远程访问v2迁移路径（#228979、#228982） | PR待合并 |
| **Hermes Agent** | Anthropic OAuth Profile支持（#9420） | 可信贡献者PR，已停滞 |
| **QwenPaw** | 只写WebUI凭证管理（#12373） | 依赖ZeroClaw的RFC |

**信号：** 安全加固是全生态的收敛优先项。ZeroClaw的RFC流程最为成熟；其他项目正在独立实现类似模式（OAuth Profile、令牌绑定、WebSocket认证）。整个生态若能形成Agent凭证作用域的跨项目标准，将使所有参与者受益。

### 调度与Cron可靠性

| 项目 | 问题 |
|---------|-------|
| **OpenClaw** | 网关每轮次重建缓存的AIAgent（#159167） |
| **ZeroClaw** | Cron调度器等待整个到期批次（#12489）；Cron投递渠道解析bug（#9940）；提醒投递无目标地址（#13493）；HEARTBEAT_OK原文发送（#13521）；Cron抖动RFC（#10969） |
| **Hermes Agent** | Cron更新白名单（#67660）；快捷命令失败上报（#57296） |
| **QwenPaw** | 后台Fork在取消时丢失提交响应（#9384）；延迟工具缓存失效（#11703） |

**信号：** Cron和定时派发可靠性是反复出现的痛点，抖动、批处理和投递确认是常见故障模式。

### 多渠道消息可靠性

| 项目 | 渠道 | 具体需求 |
|---------|---------|---------------|
| **OpenClaw** | WhatsApp | 重连后补发遗漏消息（#50093）—— 开放9个月，P1 |
| **OpenClaw** | Telegram | 大会话上下文读取全量扫描历史记录（#185111）：231K事件会话耗时19–25秒 |
| **QwenPaw** | 微信 | 会话超时后紧轮询（约25 req/s）（#9368） |
| **ZeroClaw** | 微信 | 心跳原文发送HEARTBEAT_OK（#13521） |
| **ZeroClaw** | Signal | 可靠合并拆分入站消息（#11553） |
| **Hermes Agent** | Telegram | Bitwarden浏览器保险库集成（#108316） |

**信号：** 多渠道可靠性 — 特别是重连处理、消息补发和会话状态持久化 — 是所有支持消息平台项目的共同架构挑战。

---

## 5. 差异化分析

### 特性聚焦

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|-----------|----------|-------------|----------|---------|
| **核心优势** | 跨平台Agent运行时+网关管理 | 桌面重设计和插件生态 | 身份访问和企业安全 | 控制台体验和微信集成 |
| **独特差异化** | 1 GiB ARM64主机内存优化；首次消息WebSocket认证 | 纯Rust重写（#172721）；Radiance Fleet插件目录 | RFC驱动的身份访问架构；29条评论的安全RFC | 记忆写入模型选择器；Skydive风格实时Computer Use提案 |
| **目标用户** | 自托管爱好者、边缘部署者、跨平台运维人员 | 桌面优先的高阶用户、企业IT | 严格凭证治理的企业运维人员 | 移动端优先的中文运维人员、微信重度用户 |
| **架构风格** | 网关中心化，Control UI驱动 | 桌面中心化，插件接缝可扩展 | 守护进程中心化，RFC驱动 | Web中心化，渠道集成 |

### 技术架构差异

| 方面 | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|--------|----------|-------------|----------|---------|
| **主要语言** | Python（推测） | Python → Rust（进行中） | Python（推测） | Python（推测） |
| **网关模型** | 集中式网关+Control UI | 桌面本地+远程配对 | ACP传输+/acp端点 | Web控制台+Hub运行时 |
| **记忆模型** | 持久会话含遗忘/导入；长期记忆归档（进行中） | 会话转录+压缩 | 工作区/记忆变更历史（RFC） | 引用计数归档（提案中） |
| **插件系统** | MCP服务器，工具化 | Radiance Fleet目录，插件接缝 | 工具化+凭证作用域 | 技能导入+Remote MCP |
| **发布模型** | 定期汇总（周期未指定） | v1.0.x含金丝雀构建 | 上个周期（无近期发布） | 上个周期（无近期发布） |

---

## 6. 社区活力与成熟度

### 活跃层级

| 层级 | 项目 | 速度 | 特征 |
|------|---------|----------|------------------|
| **1 — 快速迭代** | **OpenClaw** | 500 issues + 500 PRs/天 | 超级活跃社区；快速Bug关闭；平台覆盖广；质量稀释风险 |
| **2 — 活跃开发** | **Hermes Agent**、**ZeroClaw** | 33–50 issues + 50 PRs/天 | 健康贡献者基础；可观的积压；发布节奏不一；维护者响应速度是关键变量 |
| **3 — 中等活跃** | **QwenPaw** | 15 issues + 10 PRs/天 | 较小社区；聚焦特性开发；维护者响应积极（Jack4A主导6个PR）；贡献集中度风险 |
| **4 — 停滞** | **IronClaw** | 0/0 | 未检测到活动；项目可能已归档或处于过渡期 |

### 快速迭代信号

| 项目 | 信号 | 证据 |
|---------|-----------|----------|
| **OpenClaw** | 日关闭率43% | 24小时内213个关闭 vs 287个开启 |
| **Hermes Agent** | 12月19日发布含416个PR汇总 | v1.0.8含精筛变更日志 |
| **QwenPaw** | 维护者主导大部分PR | Jack4A贡献了10个活跃PR中的6个 |
| **ZeroClaw** | 开放PR量大但关闭率低（6%） | 24小时内3个关闭 vs 47个开启；作者操作瓶颈 |

### 稳定化信号

| 项目 | 信号 | 证据 |
|---------|-----------|----------|
| **Hermes Agent** | v1.0.8发布；Rust重写进行中 | 架构投资表明从特性速度转向技术债务化解 |
| **ZeroClaw** | 身份访问RFC驱动开发 | 设计优先文化表明以成熟度换取原始特性速度 |
| **OpenClaw** | 今日无新发布 | 暗示下一轮汇总前的积累期 |

---

## 7. 趋势信号

以下趋势从跨项目社区反馈中提炼，对AI Agent开发者和技术决策者具有参考价值：

### 趋势1：内存管理成为一等公民
四个活跃项目都在与内存生命周期搏斗 — 不仅限于OOM崩溃，还包括内存索引稳定性、归档TTL、Worker隔离池和V8堆调优。驱动力是**持久长会话用例**与**受限部署目标**（1 GiB ARM64、边缘设备、移动端）的交汇。在这些运行时之上构建的开发者在规划时应将内存压力作为主要故障模式，并预留可配置的内存预算。

### 趋势2：Windows是不可靠平台
每个活跃项目都报告了Windows平台特有的Bug，而macOS或Linux上无等价问题。问题涵盖文件操作回归（stat/fstat不匹配）、安装程序失败（MAX_PATH限制、Store验证）到运行时不稳定（端口绑定僵尸进程）。实现可靠Windows对等的项目将赢得目前被排除在自托管部署之外的企业用户和公司用户。

### 趋势3：安全架构在收敛但仍然碎片化
生态独立地重新发明了类似的模式：作用域凭证、OAuth Profile、令牌绑定、WebSocket认证和不透明密钥引用。ZeroClaw的RFC流程（#12422）最为成熟，但底层需求 — 操作员在不暴露凭证的情况下委托给Agent — 是普遍存在的。跨项目的Agent凭证作用域标准将使整个生态受益。

### 趋势4：多渠道可靠性是共同的阿喀琉斯之踵
WhatsApp补发、微信紧轮询、Signal消息拆分和Telegram会话超时都指向同一个根本问题：**持久连接和离线/重连处理比想象中难得多**。在此问题上取得可靠突破的项目将在消息平台集成市场上占据显著优势。

### 趋势5：Rust是战略性重写目标
Hermes Agent的纯Rust重写（#172721，17个crate）是整个生态中唯一的全语言迁移。如果成功，将为AI Agent运行时的Python到Rust性能权衡提供基准数据 — 这些信息对所有四个项目乃至更广泛的开发者社区都有价值。

### 趋势6：Cron和调度需要架构投入
分布式调度涉及抖动、批处理、投递确认和多渠道派发，在整个生态中持续被欠设计。Issue从3个月前的Bug到最近才报告的回归，表明调度被视为核心Agent功能的附属而非关键可靠性支柱。

### 趋势7：桌面重设计携带高回归风险
Hermes Agent的12月2日桌面重设计（#152168）已产生23个后续Bug报告（#163051），证实Agent仪表板的大型UI改革是高风险事件。其他项目未见等价规模的改革努力，表明它们可能正在从Hermes Agent的经验中汲取教训。

---

## 附录：关键项目健康度指标

| 项目 | 开放PR积压 | P0/P1 Bug | 安全问题 | RFC/设计文档 | 维护者响应度 |
|---------|----------------|-----------|-----------------|-----------------|--------------------------|
| **OpenClaw** | ~289个开放 | 3个P0活跃 | WebSocket认证进行中；沙箱Agent文档缺口 | 无可见 | 高（关闭率50%） |
| **Hermes Agent** | ~50个开放 | 2个P1（Windows、iOS交接） | Slack媒体限制修复已合并 | 无可见 | 高（发布节奏） |
| **ZeroClaw** | 47个开放 | 2个S1活跃 | 令牌绑定、MCP投毒 | 1个活跃RFC（#12422，29条评论） | 中等（作者操作瓶颈） |
| **QwenPaw** | 9个开放 | 1个High（微信紧轮询） | 无严重级别开放 | 无可见 | 高（维护者驱动） |
| **IronClaw** | — | — | — | — | **未检测到** |

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. Let me translate it carefully, following all the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, links, numbers, dates verbatim
4. Keep project names, repository slugs, usernames, version tags, file paths, API/config identifiers in original form
5. Keep issue/PR references as-is
6. Use natural technical Chinese register

Let me translate this section by section:

Title: Hermes Agent Project Digest — 2026-12-21
→ Hermes Agent 项目日报 — 2026-12-21

Section 1: Today's Overview
→ 今日概览

Section 2: Releases
→ 版本发布

Section 3: Project Progress
→ 项目进展

Section 4: Community Hot Topics
→ 社区热点

Section 5: Bugs & Stability
→ Bug 与稳定性

Section 6: Feature Requests & Roadmap Signals
→ 功能需求与路线图信号

Section 7: User Feedback Summary
→ 用户反馈摘要

Section 8: Backlog Watch
→ 待办事项关注

Let me translate carefully, making sure to use natural Chinese technical register.
</think>


# Hermes Agent 项目日报 — 2026-12-21

## 1. 今日概览

Hermes Agent 在过去 24 小时内继续保持高开发活跃度，共更新了 50 个 issues 和 50 个 PRs。12 月 19 日发布了 **v1.0.8**，整合了自 v1.0.7 以来跨 CLI、桌面应用、Microsoft Store、Docker 和 Hermes Cloud 的 416 个合并 PR。社区参与度依然高涨，桌面端重设计追踪帖（#163051）以 23 条评论成为讨论中心，用户纷纷报告近期 UI 大改引入的回归问题。平台特定问题——尤其是 Windows、macOS 和移动端集成方面——占据了 bug 清单的主导地位，而 Rust 重写（#172721）和插件扩展性相关功能工作则预示着长期架构演进方向。

---

## 2. 版本发布

### v1.0.8（2026 年 12 月 19 日）
- **涵盖范围：** 补丁汇总，整合自 v1.0.7 以来的 416 个合并 PR
- **涉及组件：** CLI、桌面应用、Microsoft Store、Docker、Hermes Cloud
- **注：** 完整精选发布说明延至 v1.1.0

### Canary 版本（2026 年 12 月 20 日）

| 构建 | 版本 | 日期 |
|------|------|------|
| `canary.20261220T080916Z-v1.0.8` | v1.0.8+canary | 2026-12-20 |
| `canary.20261220T064359Z-v1.0.7` | v1.0.7+canary | 2026-12-20 |

macOS（M 系列芯片 DMG）及其他平台版本可通过 [Hermes releases](https://github.com/NousResearch/hermes-agent/releases) 下载。

---

## 3. 项目进展

### 今日值得关注的合并/关闭 PR

| PR | 类型 | 组件 | 概述 |
|----|------|------|------|
| [#172752](https://github.com/NousResearch/hermes-agent/pull/172752) 🔴 P1 | Bug 修复 | Windows Store | `hermes verify` 现可正确处理锁定的应用文件夹；npm/node/git 调用正常 |
| [#173697](https://github.com/NousResearch/hermes-agent/pull/173697) 🟡 P2 | Bug 修复 | Memory | 匹配重复编辑的重新加载次数/预算以及单一补丁 |
| [#173750](https://github.com/NousResearch/hermes-agent/pull/173750) 🟡 P2 | Bug 修复 | Computer Use | CLI 重试时若首次提示未发送则保留开场画面 |
| [#173876](https://github.com/NousResearch/hermes-agent/pull/173876) 🟢 P3 | Bug 修复 | Slack | 超过媒体限制的文件在下载前跳过；防止 OOM |
| [#173875](https://github.com/NousResearch/hermes-agent/pull/173875) 🟢 P3 | Bug 修复 | Gateway | API 服务在 `/api/jobs` 创建/编辑时拒绝未知 job 字段 |
| [#173679](https://github.com/NousResearch/hermes-agent/pull/173679) 🟢 P3 | 功能 | Desktop | Composer `keydown` 插件接缝 + 插入模式光标 |
| [#159813](https://github.com/NousResearch/hermes-agent/pull/159813) 🟢 P3 | 功能 | Desktop | 终端：支持 Cmd/Ctrl+点击输出中的文件路径直接打开 |
| [#173877](https://github.com/NousResearch/hermes-agent/pull/173877) 🟢 P3 | 功能 | Catalog | 新增 Radiance Fleet 插件，适用于 Hermes Desktop |
| [#173873](https://github.com/NousResearch/hermes-agent/pull/173873) 🟢 P3 | 功能 | Plugin Catalog | 新增 vw-exec 0.2.1（Vaultwarden/Bitwarden 密码集成） |

### 活跃功能分支

- **[#172721](https://github.com/NousResearch/hermes-agent/pull/172721)：** 纯 Rust 重写（17-crate）——"Hermes 用氧化（Rust）的翅膀换掉了 Python 的 GIL。" 已同步上游 `f3effc8d8ca2`。

---

## 4. 社区热点

### 互动量最高的 Issues（按评论数排序）

| Issue | 评论 | 👍 | 话题 | 链接 |
|-------|------|-----|------|------|
| #163051 | 23 | 4 | 桌面端重设计 bug 追踪（#152168 以来的回归问题） | [Issue](https://github.com/NousResearch/hermes-agent/issues/163051) |
| #171167 | 22 | 9 | iOS GPT-Live 配合 ChatGPT：音频正常但无法切换至 Agent | [Issue](https://github.com/NousResearch/hermes-agent/issues/171167) |
| #126622 | 16 | 0 | Windows `write_file` 永久失败（stat/fstat st_ctime_ns 不匹配） | [Issue](https://github.com/NousResearch/hermes-agent/issues/126622) |
| #151519 | 11 | 3 | macOS Desktop：远程主节点仍会启动本地网关 | [Issue](https://github.com/NousResearch/hermes-agent/issues/151519) |
| #171199 | 8 | 1 | 移动端侧边栏/通知/收件箱与桌面端不一致 | [Issue](https://github.com/NousResearch/hermes-agent/issues/171199) |

**分析：** 桌面端重设计（#163051）是社区反馈最集中的问题——用户正在积极整理 12 月 2 日 UI 大改以来出现的各类回归。iOS 切换 bug（#171167，9 个 👍）暴露了 Hermes 移动端与 ChatGPT 登录流程之间的关键集成缺口。Windows 文件操作（#126622）自首次报告已过去三个月仍未修复，暗示平台特定测试存在盲区。

---

## 5. Bug 与稳定性

### 严重/高优先级（P1–P2）

| 严重度 | Issue | 组件 | 概述 | 修复 PR？ |
|--------|-------|------|------|----------|
| 🔴 P1 | [#172752](https://github.com/NousResearch/hermes-agent/pull/172752) *（已关闭）* | Windows Store | `hermes verify` 在锁定 Store 文件夹时报错 | ✅ 已合并 |
| 🟡 P2 | [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) | iOS Mobile | GPT-Live 音频正常但无法切换至 Agent；会话属性无效 | — |
| 🟡 P2 | [#126622](https://github.com/NousResearch/hermes-agent/issues/126622) | Windows File | `write_file` 在 Windows 上永久拒绝写入（stat/fstat 不匹配） | — |
| 🟡 P2 | [#151519](https://github.com/NousResearch/hermes-agent/issues/151519) | Desktop/macOS | 远程主节点每次启动都会启动本地网关 | — |
| 🟡 P2 | [#173554](https://github.com/NousResearch/hermes-agent/issues/173554) | CLI | 仅获取元数据的操作却拉取了完整会话记录 | — |
| 🟡 P2 | [#159167](https://github.com/NousResearch/hermes-agent/issues/159167) | Gateway | 缓存签名哈希 token source 表示，导致每轮都重建 | — |
| 🟡 P2 | [#166022](https://github.com/NousResearch/hermes-agent/issues/166022) | Billing | 套餐用量限制耗尽时需要可选择的降级方案 | — |

### 中等优先级（P3）

| Issue | 组件 | 概述 |
|-------|------|------|
| [#164734](https://github.com/NousResearch/hermes-agent/issues/164734) | iOS Mobile | Hermes Mobile beta 在 iPad Pro 12.9"（第五代）上卡死；被看门狗杀掉 |
| [#173687](https://github.com/NousResearch/hermes-agent/issues/173687) | iOS Mobile | 已解锁的回复仍显示"新活动"；发送测试时显示预览 |
| [#173782](https://github.com/NousResearch/hermes-agent/issues/173782) | Desktop | 侧边栏"+"按钮创建重复空白标签页而非复用草稿 |
| [#173816](https://github.com/NousResearch/hermes-agent/issues/173816) | Desktop | 实时语音提示仅识别英文提问/问候语 |
| [#173839](https://github.com/NousResearch/hermes-agent/issues/173839) | Windows Desktop | 安装脚本卡住、幽灵残留窗口、要求 3.1 GB MSIX 空间 |

**稳定性评估：** P2 级 bug 积压集中在桌面端（会话管理、网关生命周期）和移动端集成领域。Windows `write_file` 问题自 9 月开放至今无修复 PR，暗示可能存在复杂的平台特定回归。

---

## 6. 功能需求与路线图信号

### 高互动功能请求

| Issue | 组件 | 请求 | 纳入可能性 |
|-------|------|------|-----------|
| [#166022](https://github.com/NousResearch/hermes-agent/issues/166022) | Billing | 套餐用量窗口耗尽时可选择降级 | 中——解决真实订阅痛点 |
| [#108316](https://github.com/NousResearch/hermes-agent/issues/108316) | Auth | Telegram 会话中解锁 Bitwarden 浏览器密码库 | 中——安全用例 |
| [#173210](https://github.com/NousResearch/hermes-agent/issues/173210) | Gateway | 嵌入式用户空间 tailnet 节点（tsnet），无需系统 Tailscale 即可远程访问 | 高——服务企业 VPN 用户 |
| [#173814](https://github.com/NousResearch/hermes-agent/issues/173814) | Desktop | 选择额外的 Bot 屏幕而不替换托管桌面 | 高——多显示器工作流 |
| [#136691](https://github.com/NousResearch/hermes-agent/issues/136691) | PDF Skill | 表格列可选 `col_widths` 字段 | 低——小众用例 |

**路线图信号：** tsnet 功能（#173210）和多显示器 Bot 屏幕（#173814）与企业/自托管场景需求契合。Rust 重写（#172721）表明性能和可移植性是 2027 年的战略重点。

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 影响 |
|------|------|------|
| **桌面端重设计回归** | #163051 上 23 条评论；用户主动整理 bug 清单 | 用户不愿更新；依赖手动工作区 |
| **iOS/Android 移动端碎片化** | 多个问题：切换失败、通知配对、iPad 卡死 | 移动优先用户体验不稳定 |
| **Windows 平台缺口** | 文件操作、Store 构建、安装脚本问题 | Windows 用户遭遇阻塞性 bug |
| **跨平台设置不一致** | 桌面端与移动端侧边栏/通知不同步（#171199） | 多设备用户感到困惑 |
| **账单灵活性** | 周/月限额耗尽无降级方案（#166022） | 订阅用户工作流中断 |

### 正面信号

- v1.0.8 整合 416 个 PR，展现健康迭代速度
- 插件生态持续增长（新增 Radiance Fleet、vw-exec）
- Rust 重写进展（#172721）表明长期技术投入

---

## 8. 待办事项关注

### 长期无响应或停滞的 Issues

| Issue | 时长 | 评论 | 优先级 | 状态 | 隐患 |
|-------|------|------|--------|------|------|
| [#126622](https://github.com/NousResearch/hermes-agent/issues/126622) | 约 3 个月 | 16 | P2 | 开放中 | Windows `write_file` 回归，自 9 月起无修复 PR |
| [#57296](https://github.com/NousResearch/hermes-agent/pull/57296) | 约 5 个月 | — | P2 | 开放中 | 快速命令失败上报；需维护者审核 |
| [#67660](https://github.com/NousResearch/hermes-agent/pull/67660) | 约 5 个月 | — | P2 | 开放中 | Cron 更新字段白名单；以干净分支重新打开 |
| [#74361](https://github.com/NousResearch/hermes-agent/issues/74361) | 约 5 个月 | 2 | P3 | 开放中 | 看板阻塞重复歧义；需决策 |
| [#108316](https://github.com/NousResearch/hermes-agent/issues/108316) | 约 3.5 个月 | 6 | P3 | 开放中 | Telegram 的 Bitwarden 密码库；安全边界问题 |

### 需要维护者关注的事项

1. **Windows `write_file` 回归** — 自 9 月开放，无 assignee 或修复尝试记录
2. **快速命令失败上报**（#57296）——P2 优先级搁置 5 个月
3. **iOS 切换 bug**（#171167）——22 条评论，9 个 👍；影响核心移动端用例
4. **远程网关/本地网关冲突**（#151519）——macOS 特定问题，但阻碍高级用户使用

---

*日报数据基于 2026-12-21 的 Hermes Agent 仓库活动。数据来源：NousResearch/hermes-agent。*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the entire technical report from English to Simplified Chinese. Let me carefully translate this while following all the rules:

1. Output ONLY the translation, no preamble or explanation
2. Preserve the Markdown structure exactly
3. Keep URLs, code, numbers, dates, usernames, project names verbatim
4. Use natural technical Chinese register

Let me translate section by section:

**Title**: QwenPaw 项目日报 — 2026-12-21

**Section 1**: Today's Overview
- High development velocity → 高开发活跃度
- active community engagement → 社区活跃参与
- UI/UX regressions → UI/UX 退化
- user friction → 用户困扰
- model picker flicker → 模型选择器闪烁
- repeated API requests → 重复 API 请求
- maintainer → 维护者
- upstream responsiveness → 上游响应速度
- patch → 补丁

**Section 2**: Releases
- None → 无
- stable users → 稳定版用户
- beta → 测试版

**Section 3**: Project Progress - I need to translate the table carefully, keeping all PR numbers, URLs, usernames as-is

**Section 4**: Community Hot Topics - Most-Discussed Issues table

**Section 5**: Bugs & Stability Assessment

**Section 6**: Feature Requests & Roadmap Signals

**Section 7**: User Feedback Summary

**Section 8**: Backlog Watch

Let me now write the full translation in natural technical Chinese:

---

# QwenPaw 项目日报 — 2026-12-21

## 1. 今日概览

QwenPaw 于 2026-12-21 展现出**高开发活跃度**，过去 24 小时内有 15 个 issue 和 10 个 pull request 更新——表明社区参与度非常高。

The project appears stable overall, though **UI/UX regressions in the Console** are creating user friction: model picker flicker and repeated API requests affect core interaction workflows. Notably, maintainer **Jack4A** is driving significant bugfix contributions (6 PRs), suggesting strong upstream responsiveness. The absence of new releases indicates the team is accumulating fixes for a near-term patch or v2.3.2.

项目整体表现稳定，但 **Console 中的 UI/UX 退化**正造成用户体验问题：模型选择器闪烁和重复 API 请求影响核心交互流程。值得注意的是，维护者 **Jack4A** 推动了多个重要 bug 修复（6 个 PR），表明上游响应迅速。没有新版本发布表明团队正在积累修复，为近期补丁或 v2.3.2 做准备。

---

## 2. 版本发布

**无。** 过去 24 小时内无新版本发布。项目仍维持 2.3.1 稳定版；相关 issue (#9384) 中提及了一个 beta 版本 (v2.3.2b1)。

---

## 3. 项目进展

| PR | 作者 | 类型 | 状态 | 概述 |
|---|---|---|---|---|
| [#9392](https://github.com/agentscope-ai/QwenPaw/pull/9392) | zhijianma | fix(console) | Open | **消除模型选择器闪烁及重复请求** — 修复选择记忆写入模型时加载指示器循环问题 |
| [#9386](https://github.com/agentscope-ai/QwenPaw/pull/9386) | Jack4A | fix(agents) | Open | 保留取消时的后台分支响应 — 确保 HTTP 409 或调用方取消不会导致工作孤立 |
| [#9389](https://github.com/agentscope-ai/QwenPaw/pull/9389) | Jack4A | fix(models) | Open | 让被阻止的对话继承智能体默认配置 — 为损坏的会话提供显式的 `/model inherit` 恢复命令 |
| [#9388](https://github.com/agentscope-ai/QwenPaw/pull/9388) | Jack4A | fix(mission) | Open | 保持 worker 隔离并在验证前合并 — 修复分支切换和新文件遗漏问题 |
| [#9387](https://github.com/agentscope-ai/QwenPaw/pull/9387) | Jack4A | fix(agents) | Open | 分发前拒绝非字符串批量任务 — 防止验证绕过时出现兄弟任务泄露 |
| [#9380](https://github.com/agentscope-ai/QwenPaw/pull/9380) | Jack4A | fix(plugins) | Open | 明确 pip 前置条件 (≥26.2.2) — 在所有五种语言的 README 中补充说明 |
| [#9383](https://github.com/agentscope-ai/QwenPaw/pull/9383) | sugar5727 | fix(chats) | Open | 在 exFAT 上安全初始化新 SQLite 数据库 — 处理首次写入后 inode 变更导致的 `SQLITE_READONLY_DBMOVED` 问题 |
| [#8804](https://github.com/agentscope-ai/QwenPaw/pull/8804) | jinglinpeng | perf(startup) | Open | **加快启动后首次聊天响应** — 延迟加载 Anthropic/Gemini/Playwright；更高效地处理健康检查探针和 Console 静态资源 |
| [#9381](https://github.com/agentscope-ai/QwenPaw/pull/9381) | Jack4A | fix(files) | Open | 保留附件路径中的特殊字符 — 修复目录包含 `#`、`?` 或 `%20` 时的 404 预览和错误路径问题 |
| [#7054](https://github.com/agentscope-ai/QwenPaw/pull/7054) | cillins | feat(chrome) | 审核中 | 支持 LAN/网络浏览器的远程桥接端点 — 解除仅限本地回环的原生消息约束 |

**今日合并/关闭：** PR #7054 已进入"审核中"状态，但在 24 小时窗口内未确认合并。

---

## 4. 社区热点

### 讨论最多的问题

| Issue | 作者 | 评论数 | 概述 |
|---|---|---|---|
| [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | tanbopiao | 7 | **长期记忆的引用计数归档** — 过期条目堆积，无 TTL 或衰减机制，与"永不遗忘"承诺相悖 |
| [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) | TerebiSAMA | 4 | **会话级模型覆盖失效导致对话崩溃** — 提供商禁用后锁定保存的模型选择；用户需手动在 Console 中重新选择 |
| [#9289](https://github.com/agentscope-ai/QwenPaw/issues/9289) | yaozy2020 | 3 | **Console 上传时附件路径中的特殊字符丢失** — 父目录包含 `#`、`?` 和字面 `%20` 时文件引用损坏 |
| [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | Mason-dev-git | 2 (+1 👍) | **微信插件轮询死循环（约 25 req/s）** — `errcode=-14`（会话超时）引发请求风暴且永不触发二维码重新认证 |

### 深层需求分析

- **记忆架构升级**：Issue #8882 揭示了一个系统性问题——长期记忆缺乏生命周期管理。用户期待的是智能遗忘/归档机制，而非无限累积。这与 PR #9389（模型继承）在解决会话持久状态问题方面方向一致。
- **微信可靠性**：轮询 bug (#9368) 获得 1 个点赞，暗示实际部署中存在痛点。死循环行为浪费资源，且表明会话过期时缺少错误恢复机制。
- **跨平台一致性**：Feature request #8710（按对话绑定会话）表明微信特定的工作流限制正在阻碍多渠道推广。

---

## 5. Bug 与稳定性

| 严重程度 | Issue/PR | 概述 | 已有修复？ |
|---|---|---|---|
| **高** | [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | 微信插件死循环（约 25 req/s）+ 日志洪泛 | 无 |
| **高** | [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) | 提供商禁用导致对话模型选择失效 | PR [#9389](https://github.com/agentscope-ai/QwenPaw/pull/9389) 已开 |
| **高** | [#9378](https://github.com/agentscope-ai/QwenPaw/issues/9378) | 设置 > 记忆模型选择器闪烁/循环 | PR [#9392](https://github.com/agentscope-ai/QwenPaw/pull/9392) 已开 |
| **高** | [#9331](https://github.com/agentscope-ai/QwenPaw/issues/9331) | 记忆设置中模型选项显示闪烁 | PR [#9392](https://github.com/agentscope-ai/QwenPaw/pull/9392) 已开 |
| **中** | [#9289](https://github.com/agentscope-ai/QwenPaw/issues/9289) | 附件路径中的 `#`、`?`、`%20` 导致丢失 | PR [#9381](https://github.com/agentscope-ai/QwenPaw/pull/9381) 已开 |
| **中** | [#9390](https://github.com/agentscope-ai/QwenPaw/issues/9390) | Hub Docker 运行时子智能体调用返回 HTTP 401 | 无 |
| **中** | [#9384](https://github.com/agentscope-ai/QwenPaw/issues/9384) | 取消时后台分支丢失提交响应 | PR [#9386](https://github.com/agentscope-ai/QwenPaw/pull/9386) 已开 |
| **中** | [#9383](https://github.com/agentscope-ai/QwenPaw/pull/9383) (PR) | exFAT 卷上 SQLite `DBMOVED` 错误 | PR 已开 |
| **低** | [#9379](https://github.com/agentscope-ai/QwenPaw/issues/9379) | 源码安装缺少 pip ≥26.2.2 | PR [#9380](https://github.com/agentscope-ai/QwenPaw/pull/9380) 已开 |

**稳定性评估**：两个 Console UI bug（#9378、#9331）被独立报告，表明当前稳定版（2.3.1）存在退化。两者均已由 PR #9392 解决，应优先合并。

---

## 6. 功能需求与路线图信号

| Issue | 作者 | 类别 | 概述 |
|---|---|---|---|
| [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | tanbopiao | 增强 | **长期记忆的引用计数归档** — 基于 TTL、衰减和状态进行归档，而非直接删除 |
| [#8710](https://github.com/agentscope-ai/QwenPaw/issues/8710) | willingning-coder | 功能 | **按对话绑定会话** — 在消息渠道中轮换会话的 `/chats`、`/switch` 和 `/new` 命令 |
| [#9391](https://github.com/agentscope-ai/QwenPaw/issues/9391) | provecart | 文档 | 购物/预订智能体使用 skill import + Remote MCP 的事务一致性示例 |
| [#9382](https://github.com/agentscope-ai/QwenPaw/issues/9382) | Jack4A | 功能 | **类 Skydive 的实时 Computer Use** — 增量操作、持续屏幕捕获、语音指导，面向 Win/Mac/Linux |
| [#9385](https://github.com/agentscope-ai/QwenPaw/issues/9385) | pluginmd | 文档 | 配合 `api.example.com` 占位符的零认证 Remote MCP 示例 |
| [#7054](https://github.com/agentscope-ai/QwenPaw/pull/7054) | cillins | 功能 | LAN/网络浏览器的远程 Chrome 桥接端点 |

### 路线图预测

**记忆归档系统**（#8882）是影响最大的功能需求，与架构需求高度契合（目前没有 TTL 机制）。很可能是内部优先事项。**Computer Use** 提案（#9382）瞄准高级自动化场景；若合并，将使 QwenPaw 与 OpenAI 的 Operator 及类似工具竞争。**按对话绑定会话**（#8710）解决了多渠道部署的核心工作流缺口，可能出现在 v2.4 中。

---

## 7. 用户反馈摘要

| 来源 | Issue | 痛点 |
|---|---|---|
| 中文用户 | [#8745](https://github.com/agentscope-ai/QwenPaw/issues/8745)（已关闭） | **PawApp 移动端会话隔离**误导用户以为移动端/网页端共享状态；输入法遮挡聊天；发送按钮报错 |
| 中文用户 | [#9378](https://github.com/agentscope-ai/QwenPaw/issues/9378) | 设置界面闪烁迫使用户录屏举证；docker 部署也无法幸免 |
| 微信企业用户 | [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | 生产环境部署以 25 req/s 的速度洪泛日志；会话超时后无法通过二维码重新认证恢复 |
| 开发者 | [#9384](https://github.com/agentscope-ai/QwenPaw/issues/9384) | 后台分支取消后丢失提交响应；导致被拒绝的工作处于待处理状态 |
| 企业运维 | [#9390](https://github.com/agentscope-ai/QwenPaw/issues/9390) | Hub Docker 运行时缺少 `QWENPAW_RUNTIME_API_URL` 导致子智能体报 HTTP 401 |

**满意度信号**：外部贡献者（cillins、sugar5727、provecart、pluginmd）提交功能贡献，以及已关闭的 bug 修复（#8745），暗示问题响应及时。

**不满信号**：UI 闪烁问题重复报告（#9331、#9378）表明当前稳定版发布前的测试不够充分。微信插件不稳定（#9368）可能威胁企业级采用。

---

## 8. 待处理事项关注

| Issue | 时长 | 作者 | 优先级 | 关注原因 |
|---|---|---|---|---|
| [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | 约 27 天 | tanbopiao | 高 | 核心承诺（"永不遗忘"）被证伪；7 条评论但维护者尚未回应 |
| [#7571](https://github.com/agentscope-ai/QwenPaw/issues/7571) | 11 月 24 日被引用 | — | 高 | 与 #8882 存在相同根因的历史问题；8 条评论 |
| [#8710](https://github.com/agentscope-ai/QwenPaw/issues/8710) | 约 38 天 | willingning-coder | 中 | 多渠道会话管理缺口；仅 2 条评论 |
| [#8745](https://github.com/agentscope-ai/QwenPaw/issues/8745) | 约 37 天 | feng183043996 | 中 | 移动端 UX 问题已关闭但未明确解决 |
| [#7054](https://github.com/agentscope-ai/QwenPaw/pull/7054) | 约 128 天 | cillins | 中 | 远程 Chrome 桥接自 8 月起在"审核中"状态停滞 |

**维护者行动项**：
1. **分诊 #8882** — 指定里程碑或提供架构指导；7 条评论无回应表明存在缺口。
2. **合并或关闭 #7054** — 4 个月的待审 PR 有导致贡献者流失的风险。
3. **确认 #8745 的解决状态** — 关闭时未关联 PR 或明确说明会让报告者的问题悬而未决。

---

*日报数据采集自 2026-12-21 的 GitHub 数据。所有链接指向 `https://github.com/agentscope-ai/QwenPaw`。
</think>


# QwenPaw 项目日报 — 2026-12-21

## 1. 今日概览

QwenPaw 于 2026-12-21 展现出**高开发活跃度**，过去 24 小时内有 15 个 issue 和 10 个 pull request 更新——表明社区参与度非常高。项目整体表现稳定，但 **Console 中的 UI/UX 退化**正造成用户体验问题：模型选择器闪烁和重复 API 请求影响核心交互流程。值得注意的是，维护者 **Jack4A** 推动了多个重要 bug 修复（6 个 PR），表明上游响应迅速。没有新版本发布表明团队正在积累修复，为近期补丁或 v2.3.2 做准备。

---

## 2. 版本发布

**无。** 过去 24 小时内无新版本发布。项目仍维持 2.3.1 稳定版；相关 issue (#9384) 中提及了一个 beta 版本 (v2.3.2b1)。

---

## 3. 项目进展

| PR | 作者 | 类型 | 状态 | 概述 |
|---|---|---|---|---|
| [#9392](https://github.com/agentscope-ai/QwenPaw/pull/9392) | zhijianma | fix(console) | Open | **消除模型选择器闪烁及重复请求** — 修复选择记忆写入模型时加载指示器循环问题 |
| [#9386](https://github.com/agentscope-ai/QwenPaw/pull/9386) | Jack4A | fix(agents) | Open | 保留取消时的后台分支响应 — 确保 HTTP 409 或调用方取消不会导致工作孤立 |
| [#9389](https://github.com/agentscope-ai/QwenPaw/pull/9389) | Jack4A | fix(models) | Open | 让被阻止的对话继承智能体默认配置 — 为损坏的会话提供显式的 `/model inherit` 恢复命令 |
| [#9388](https://github.com/agentscope-ai/QwenPaw/pull/9388) | Jack4A | fix(mission) | Open | 保持 worker 隔离并在验证前合并 — 修复分支切换和新文件遗漏问题 |
| [#9387](https://github.com/agentscope-ai/QwenPaw/pull/9387) | Jack4A | fix(agents) | Open | 分发前拒绝非字符串批量任务 — 防止验证绕过时出现兄弟任务泄露 |
| [#9380](https://github.com/agentscope-ai/QwenPaw/pull/9380) | Jack4A | fix(plugins) | Open | 明确 pip 前置条件 (≥26.2.2) — 在所有五种语言的 README 中补充说明 |
| [#9383](https://github.com/agentscope-ai/QwenPaw/pull/9383) | sugar5727 | fix(chats) | Open | 在 exFAT 上安全初始化新 SQLite 数据库 — 处理首次写入后 inode 变更导致的 `SQLITE_READONLY_DBMOVED` 问题 |
| [#8804](https://github.com/agentscope-ai/QwenPaw/pull/8804) | jinglinpeng | perf(startup) | Open | **加快启动后首次聊天响应** — 延迟加载 Anthropic/Gemini/Playwright；更高效地处理健康检查探针和 Console 静态资源 |
| [#9381](https://github.com/agentscope-ai/QwenPaw/pull/9381) | Jack4A | fix(files) | Open | 保留附件路径中的特殊字符 — 修复目录包含 `#`、`?` 或 `%20` 时的 404 预览和错误路径问题 |
| [#7054](https://github.com/agentscope-ai/QwenPaw/pull/7054) | cillins | feat(chrome) | Under Review | 支持 LAN/网络浏览器的远程桥接端点 — 解除仅限本地回环的原生消息约束 |

**今日合并/关闭：** PR #7054 已进入"Under Review"状态，但在 24 小时窗口内未确认合并。

---

## 4. 社区热点

### 讨论最多的问题

| Issue | 作者 | 评论数 | 概述 |
|---|---|---|---|
| [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | tanbopiao | 7 | **长期记忆的引用计数归档** — 过期条目堆积，无 TTL 或衰减机制，与"永不遗忘"承诺相悖 |
| [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) | TerebiSAMA | 4 | **会话级模型覆盖失效导致对话崩溃** — 提供商禁用后锁定保存的模型选择；用户需手动在 Console 中重新选择 |
| [#9289](https://github.com/agentscope-ai/QwenPaw/issues/9289) | yaozy2020 | 3 | **Console 上传时附件路径中的特殊字符丢失** — 父目录包含 `#`、`?` 和字面 `%20` 时文件引用损坏 |
| [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | Mason-dev-git | 2 (+1 👍) | **微信插件轮询死循环（约 25 req/s）** — `errcode=-14`（会话超时）引发请求风暴且永不触发二维码重新认证 |

### 深层需求分析

- **记忆架构升级**：Issue #8882 揭示了一个系统性问题——长期记忆缺乏生命周期管理。用户期待的是智能遗忘/归档机制，而非无限累积。这与 PR #9389（模型继承）在解决会话持久状态问题方面方向一致。
- **微信可靠性**：轮询 bug (#9368) 获得 1 个点赞，暗示实际部署中存在痛点。死循环行为浪费资源，且表明会话过期时缺少错误恢复机制。
- **跨平台一致性**：Feature request #8710（按对话绑定会话）表明微信特定的工作流限制正在阻碍多渠道推广。

---

## 5. Bug 与稳定性

| 严重程度 | Issue/PR | 概述 | 已有修复？ |
|---|---|---|---|
| **高** | [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | 微信插件死循环（约 25 req/s）+ 日志洪泛 | 无 |
| **高** | [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) | 提供商禁用导致对话模型选择失效 | PR [#9389](https://github.com/agentscope-ai/QwenPaw/pull/9389) 已开 |
| **高** | [#9378](https://github.com/agentscope-ai/QwenPaw/issues/9378) | 设置 > 记忆模型选择器闪烁/循环 | PR [#9392](https://github.com/agentscope-ai/QwenPaw/pull/9392) 已开 |
| **高** | [#9331](https://github.com/agentscope-ai/QwenPaw/issues/9331) | 记忆设置中模型选项显示闪烁 | PR [#9392](https://github.com/agentscope-ai/QwenPaw/pull/9392) 已开 |
| **中** | [#9289](https://github.com/agentscope-ai/QwenPaw/issues/9289) | 附件路径中的 `#`、`?`、`%20` 导致丢失 | PR [#9381](https://github.com/agentscope-ai/QwenPaw/pull/9381) 已开 |
| **中** | [#9390](https://github.com/agentscope-ai/QwenPaw/issues/9390) | Hub Docker 运行时子智能体调用返回 HTTP 401 | 无 |
| **中** | [#9384](https://github.com/agentscope-ai/QwenPaw/issues/9384) | 取消时后台分支丢失提交响应 | PR [#9386](https://github.com/agentscope-ai/QwenPaw/pull/9386) 已开 |
| **中** | [#9383](https://github.com/agentscope-ai/QwenPaw/pull/9383) (PR) | exFAT 卷上 SQLite `DBMOVED` 错误 | PR 已开 |
| **低** | [#9379](https://github.com/agentscope-ai/QwenPaw/issues/9379) | 源码安装缺少 pip ≥26.2.2 | PR [#9380](https://github.com/agentscope-ai/QwenPaw/pull/9380) 已开 |

**稳定性评估**：两个 Console UI bug（#9378、#9331）被独立报告，表明当前稳定版（2.3.1）存在退化。两者均已由 PR #9392 解决，应优先合并。

---

## 6. 功能需求与路线图信号

| Issue | 作者 | 类别 | 概述 |
|---|---|---|---|
| [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | tanbopiao | 增强 | **长期记忆的引用计数归档** — 基于 TTL、衰减和状态进行归档，而非直接删除 |
| [#8710](https://github.com/agentscope-ai/QwenPaw/issues/8710) | willingning-coder | 功能 | **按对话绑定会话** — 在消息渠道中轮换会话的 `/chats`、`/switch` 和 `/new` 命令 |
| [#9391](https://github.com/agentscope-ai/QwenPaw/issues/9391) | provecart | 文档 | 购物/预订智能体使用 skill import + Remote MCP 的事务一致性示例 |
| [#9382](https://github.com/agentscope-ai/QwenPaw/issues/9382) | Jack4A | 功能 | **类 Skydive 的实时 Computer Use** — 增量操作、持续屏幕捕获、语音指导，面向 Win/Mac/Linux |
| [#9385](https://github.com/agentscope-ai/QwenPaw/issues/9385) | pluginmd | 文档 | 配合 `api.example.com` 占位符的零认证 Remote MCP 示例 |
| [#7054](https://github.com/agentscope-ai/QwenPaw/pull/7054) | cillins | 功能 | LAN/网络浏览器的远程 Chrome 桥接端点 |

### 路线图预测

**记忆归档系统**（#8882）是影响最大的功能需求，与架构需求高度契合（目前没有 TTL 机制）。很可能是内部优先事项。**Computer Use** 提案（#9382）瞄准高级自动化场景；若合并，将使 QwenPaw 与 OpenAI 的 Operator 及类似工具竞争。**按对话绑定会话**（#8710）解决了多渠道部署的核心工作流缺口，可能出现在 v2.4。

---

## 7. 用户反馈摘要

| 来源 | Issue | 痛点 |
|---|---|---|
| 中文用户 | [#8745](https://github.com/agentscope-ai/QwenPaw/issues/8745)（已关闭） | **PawApp 移动端会话隔离**误导用户以为移动端/网页端共享状态；输入法遮挡聊天；发送按钮报错 |
| 中文用户 | [#9378](https://github.com/agentscope-ai/QwenPaw/issues/9378) | 设置界面闪烁迫使用户录屏举证；docker 部署也无法幸免 |
| 微信企业用户 | [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | 生产环境部署以 25 req/s 的速度洪泛日志；会话超时后无法通过二维码重新认证恢复 |
| 开发者 | [#9384](https://github.com/agentscope-ai/QwenPaw/issues/9384) | 后台分支取消后丢失提交响应；导致被拒绝的工作处于待处理状态 |
| 企业运维 | [#9390](https://github.com/agentscope-ai/QwenPaw/issues/9390) | Hub Docker 运行时缺少 `QWENPAW_RUNTIME_API_URL` 导致子智能体报 HTTP 401 |

**满意度信号**：外部贡献者（cillins、sugar5727、provecart、pluginmd）提交功能贡献，以及已关闭的 bug 修复（#8745），暗示问题响应及时。

**不满信号**：UI 闪烁问题重复报告（#9331、#9378）表明当前稳定版发布前的测试不够充分。微信插件不稳定（#9368）可能威胁企业级采用。

---

## 8. 待处理事项关注

| Issue | 时长 | 作者 | 优先级 | 关注原因 |
|---|---|---|---|---|
| [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | 约 27 天 | tanbopiao | 高 | 核心承诺（"永不遗忘"）被证伪；7 条评论但维护者尚未回应 |
| [#7571](https://github.com/agentscope-ai/QwenPaw/issues/7571) | 11 月 24 日被引用 | — | 高 | 与 #8882 存在相同根因的历史问题；8 条评论 |
| [#8710](https://github.com/agentscope-ai/QwenPaw/issues/8710) | 约 38 天 | willingning-coder | 中 | 多渠道会话管理缺口；仅 2 条评论 |
| [#8745](https://github.com/agentscope-ai/QwenPaw/issues/8745) | 约 37 天 | feng183043996 | 中 | 移动端 UX 问题已关闭但未明确解决 |
| [#7054](https://github.com/agentscope-ai/QwenPaw/pull/7054) | 约 128 天 | cillins | 中 | 远程 Chrome 桥接自 8 月起在"Under Review"状态停滞 |

**维护者行动项**：
1. **分诊 #8882** — 指定里程碑或提供架构指导；7 条评论无回应表明存在缺口。
2. **合并或关闭 #7054** — 4 个月的待审 PR 有导致贡献者流失的风险。
3. **确认 #8745 的解决状态** — 关闭时未关联 PR 或明确说明会让报告者的问题悬而未决。

---

*日报数据采集自 2026-12-21 的 GitHub 数据。所有链接指向 `https://github.com/agentscope-ai/QwenPaw`。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this English technical report about ZeroClaw into Simplified Chinese. I need to translate it while maintaining all the formatting, structure, and technical accuracy. Let me translate section by section.

Key things to remember:
1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve Markdown structure exactly
3. Keep URLs, numbers, dates, code references verbatim
4. Keep project names, repo slugs, usernames as-is
5. Use natural technical Chinese register

Let me translate this carefully:

## 1. Today's Overview
Today's section...

Let me go through it systematically.
</think>


# ZeroClaw 项目日报 — 2026-12-21

## 1. 今日概览

ZeroClaw 今日活跃度较高，过去 24 小时内共有 33 个 issue 和 50 个 PR 产生更新，但未发布新版本。项目在安全加固（identity-access RFC、OIDC 刷新令牌追踪、配对令牌绑定）方面持续推进。值得关注的是，data directory 丢失问题（channel 热重载回归问题）已在当日通过 PR #13542 修复，表明项目具备主动的回归检测能力。积压工作仍然较重，47 个 PR 处于开放状态，但从本窗口关闭的 issue 数量来看，维护者的响应速度保持在健康水平。

---

## 2. Releases

**今日无新版本发布。** 发布流水线在过去 24 小时内未产生版本标签或 CHANGELOG 条目。

---

## 3. 项目进展

### 今日合并/关闭的 PR（3 个已合并/关闭）
本窗口内无显示 "merged" 状态的 PR。以下近期 PR 已关闭或处于进行中状态：

| PR | 标题 | 领域 |
|----|------|------|
| [#13542](https://github.com/zeroclaw-labs/zeroclaw/pull/13542) | fix(channels): 热重载时保留数据目录 | channel/core (XS) |
| [#13541](https://github.com/zeroclaw-labs/zeroclaw/pull/13541) | fix(delegate): 隐藏不支持的运行时模型切换 | runtime (S) |
| [#13537](https://github.com/zeroclaw-labs/zeroclaw/pull/13537) | docs(runtime): 建议为调度分发抖动添加放置异常 | runtime (XS) |

### 值得关注的推进中的开放 PR
- **[#13529](https://github.com/zeroclaw-labs/zeroclaw/pull/13529)** — `feat(gemini)`: 添加 Interactions API 和按用户配额 DPoP 路由（规模：XL，风险：高）
- **[#12844](https://github.com/zeroclaw-labs/zeroclaw/pull/12844)** — `feat(tools)`: 添加可选的 Codex 后端用于网络搜索（规模：XL，风险：高）
- **[#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654)** — `feat(webchat)`: 接入 ACP 启动切换并将仪表盘传输迁移至 /acp（规模：XL，风险：高）
- **[#10698](https://github.com/zeroclaw-labs/zeroclaw/pull/10698)** — `feat(web)`: 添加引导式 cron 调度编辑器（规模：L，风险：中）
- **[#12742](https://github.com/zeroclaw-labs/zeroclaw/pull/12742)** — `feat(providers)`: 添加 TrustedRouter 模型提供商（规模：M，风险：中）
- **[#13528](https://github.com/zeroclaw-labs/zeroclaw/pull/13528)** — `feat(tools)`: 将 Context.dev 作为可选的无密钥网络搜索提供商（规模：M，风险：中）

---

## 4. 社区热点话题

### 活跃度最高的 Issue（按评论数）

1. **[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** — RFC：范围限定的操作员托管出站凭证使用  
   **评论数：29 | 状态：OPEN | 标签：** `type:rfc`, `topic:identity-access`, `needs-maintainer-review`  
   *核心诉求：* 运营商需要授权代理任务访问外部服务，但不希望凭证暴露给模型或聊天记录。这是一个基础安全架构提案，将解锁多个其他 identity-access 功能。

2. **[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)** — 写权限 WebUI 凭证管理与作用域限定的密钥引用  
   **评论数：8 | 状态：OPEN | 标签：** `enhancement`, `web`, `topic:identity-access`  
   *核心诉求：* 基于 Web 的运营商需要一个 UI 来管理密钥，无需直接访问文件，并支持工具权限的不透明文件引用。

3. **[#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553)** — 可靠地合并分拆的入站消息（按频道去重和附件保留批次）  
   **评论数：7 | 状态：CLOSED | 标签：** `enhancement`, `channel:core`, `status:accepted`  
   *核心诉求：* Signal 等频道会将用户操作拆分为多条消息；现有的全局去重机制会丢弃附件。用户期望统一的消息处理方式。

4. **[#12181](https://github.com/zeroclaw-labs/zeroclaw/issues/12181)** — Web 托管文档上传（第二阶段 Web 切片）  
   **评论数：6 | 状态：OPEN | 标签：** `enhancement`, `web`  
   *核心诉求：* 仪表盘用户希望通过 WebUI 上传文件，通过不透明的 `FileId` 引用存储的附件，而非原始路径。

5. **[#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672)** — Workspace 文件和内存变更历史  
   **评论数：5 | 状态：OPEN | 标签：** `enhancement`, `memory`, `security`, `priority:p2`, `risk:high`  
   *核心诉求：* 由于 ZeroClaw 鼓励代理自我修改（`SOUL.md`、`AGENTS.md`），用户希望对变更进行可审计的历史记录，以防止意外数据丢失。

6. **[#10969](https://github.com/zeroclaw-labs/zeroclaw/issues/10969)** — 为 cron 和心跳分发添加抖动窗口  
   **评论数：5 | 状态：OPEN | 标签：** `enhancement`, `cron`, `priority:p2`, `status:accepted`  
   *核心诉求：* Cron 表达式集中在整点时刻（`:00:00`），导致代理同时触发。添加抖动可分散负载。

### 活跃度最高的 PR（按评论数；数据未定义，根据范围推断）

1. **[#11879](https://github.com/zeroclaw-labs/zeroclaw/pull/11879)** — Goal V1 提案 2/12：休眠配置和命令语法（规模：XL，风险：高）
2. **[#9420](https://github.com/zeroclaw-labs/zeroclaw/pull/9420)** — Anthropic OAuth profile 支持（规模：XL，风险：高，`trusted contributor`）
3. **[#11286](https://github.com/zeroclaw-labs/zeroclaw/pull/11286)** — 将网关配对令牌绑定到花名册用户（规模：XL，风险：高，`topic:identity-access`）

---

## 5. Bug 与稳定性

### 按严重程度排序的 Bug

| 严重程度 | Issue | 标题 | 链接 | 是否有修复 PR？ |
|----------|-------|-------|------|-----------------|
| **S1** | #10807 | 单次恢复失败导致 MCP 连接永久中毒 | [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) | 否 |
| **S1** | #11608 | Telegram 监听器在请求进入黑洞时永久卡死 | [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) | 否 |
| **S2** | #9940 | turn-context 指示代理使用无法解析的 cron 投递频道 | [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) | 否 |
| **S2** | #8800 | Windows：被杀死的进程留下端口绑定，新守护进程启动失败 | [#8800](https://github.com/zeroclaw-labs/zeroclaw/issues/8800) | 否 |
| **S2** | #12489 | cron 调度器等待整个到期批次；一个长任务延迟所有其他任务 | [#12489](https://github.com/zeroclaw-labs/zeroclaw/issues/12489) | 否 |
| **S2** | #13540 | Channel 热重载丢失已解析的 data directory | [#13540](https://github.com/zeroclaw-labs/zeroclaw/issues/13540) | **是 [#13542](https://github.com/zeroclaw-labs/zeroclaw/pull/13542)** |
| **S2** | #12124 | Windows 的 default forbidden_paths 遗漏了 Unix 默认配置保护的密钥文件 | [#12124](https://github.com/zeroclaw-labs/zeroclaw/issues/12124) | 否 |
| **S2** | #13390 | `memory list` 读取 `data_dir` 而非显示代理在 workspace 中存储的内容 | [#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390) | 否 |
| **S2** | #13521 | HEARTBEAT_OK 被直接发送到微信心跳和 prompt-cron 投递中 | [#13521](https://github.com/zeroclaw-labs/zeroclaw/issues/13521) | 否 |
| **S2** | #13493 | ZeroClaw 表示定时提醒将到达聊天但实际没有投递目的地 | [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) | 否 |
| **S3** | #11703 | 通过 tool_search 激活延迟工具会导致提示缓存失效 | [#11703](https://github.com/zeroclaw-labs/zeroclaw/issues/11703) | 否 |

### 关键观察
- **#13540/#13542** 是本窗口内唯一有同日修复 PR 的 bug，表明项目具备主动的回归测试能力。
- **S1 bug**（#10807、#11608）仍未解决 — MCP 连接中毒和 Telegram 监听器卡死都是阻断工作流的问题。
- **Windows 稳定性**是反复出现的主题：端口绑定僵尸进程（#8800）、缺失的 forbidden_paths（#12124）、热重载数据丢失（#13540）。
- 多个 S2 bug 影响 **cron/调度** 可靠性（#9940、#12489、#13493、#13521）。

---

## 6. 功能请求与路线图信号

### 高影响力功能工作

| 功能 | Issue/PR | 链接 | 信号 |
|---------|----------|------|---------|
| **作用域限定的操作员托管凭证** | #12422 (RFC) | [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | 29 条评论；identity-access 路线图的基础；阻塞 #12373 |
| **WebUI 凭证管理** | #12373 | [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | 依赖密钥后端/目录；等待 RFC #12422 |
| **Goal V1（休眠配置 + 命令语法）** | #11879 | [#11879](https://github.com/zeroclaw-labs/zeroclaw/pull/11879) | 多部分提案（2/12）；大型架构变更；维护者追踪 |
| **设备会话的 OIDC 刷新授权** | #12707 (追踪器) | [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | ADR-017 实施追踪器；守护进程持有的刷新令牌 |
| **ACP webchat 切换** | #12654 | [#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) | /acp 传输的最后一层；重要的网关变更 |
| **Workspace/内存变更历史** | #3672 | [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) | 安全与审计需求；长期未解决（自 2026 年 3 月开放至今） |
| **引导式 cron 编辑器** | #10698 | [#10698](https://github.com/zeroclaw-labs/zeroclaw/pull/10698) | 调度器的 UX 改进；保留高级调度配置 |
| **Throng 0.6.0 验证** | #13531 | [#13531](https://github.com/zeroclaw-labs/zeroclaw/pull/13531) | 虚假完成声明减少 82%；基准测试证据 |
| **Context.dev 无密钥搜索** | #13528 | [#13528](https://github.com/zeroclaw-labs/zeroclaw/pull/13528) | 无凭证网络搜索；运营商便利性 |
| **Cron 对话绑定** | #11441 | [#11441](https://github.com/zeroclaw-labs/zeroclaw/pull/11441) | RFC #6954 后续；修复提醒上下文丢失 |

### 路线图预测
基于评论密度、依赖链和维护者标签：

1. **Identity-access 功能集群**（#12422、#12373、#11286、#12707）高度相互依赖，考虑到 29 条评论的 RFC 规模，这可能是近期优先事项。
2. **ACP 传输切换**（#12654）似乎接近合并（最后阶段，标志 `[gateway].acp_webchat_cutover` 明确）。
3. **Codex 网络搜索**（#12844）和 **Context.dev**（#13528）表明网络搜索后端正在多元化。
4. **Cron 抖动**（#10969、#13537）已有被接受的 RFC 和文档 PR，表明实现可能即将到来。
5. **Workspace 历史**（#3672）长期存在；如果安全加固趋势持续，可能获得更多关注。

---

## 7. 用户反馈摘要

### 痛点

| 痛点 | 证据 | Issue |
|------------|----------|-------|
| **凭证暴露风险** | 作用域限定的操作员托管凭证 RFC 已提交；WebUI 请求 | [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422), [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) |
| **Cron 可靠性** | 提醒在无投递目的地时静默失败；需要抖动；批处理延迟所有任务 | [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493), [#10969](https://github.com/zeroclaw-labs/zeroclaw/issues/10969), [#12489](https://github.com/zeroclaw-labs/zeroclaw/issues/12489) |
| **Windows 不稳定** | 端口绑定僵尸进程、缺失的 forbidden_paths、热重载数据丢失 | [#8800](https://github.com/zeroclaw-labs/zeroclaw/issues/8800), [#12124](https://github.com/zeroclaw-labs/zeroclaw/issues/12124), [#13540](https://github.com/zeroclaw-labs/zeroclaw/issues/13540) |
| **MCP 健壮性** | 单次恢复失败导致连接永久中毒 | [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) |
| **内存后端困惑** | `memory list` 读取错误目录；每日日志以 UTF-16LE 编码失败 | [#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390), [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) |
| **Telegram 可靠性** | 监听器可能永久卡死；媒体字幕在回复中缺失 | [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608), [#12197](https://github.com/zeroclaw-labs/zeroclaw/pull/12197) |

### 满意度信号
- **Throng 0.6.0 集成**（#13531）显示出可衡量的质量提升（虚假完成减少 82%）。
- **Matrix 线程作用域历史**（#8541）已关闭，表明 Matrix 用户的功能交付获得认可。
- **邮件入站附件存储**（#11745）正在进行中，解决了记录在案的行为缺陷。

---

## 8. 积压事项关注

### 需要维护者关注的 Issue

| Issue | 标题 | 存在时间 | 链接 | 备注 |
|-------|-------|-----|------|-------|
| **#3672** | Workspace 文件和内存变更历史 | 约 9 个月 | [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) | 高风险安全/审计需求；priority:p2；仍为 OPEN |
| **#10807** | MCP 连接单次失败后永久中毒 | 约 3 个月 | [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) | S1 严重程度；进行中但未修复 |
| **#9940** | Cron 投递频道解析 bug | 约 4 个月 | [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) | P1，高风险；仍为 OPEN |
| **#10600** | 停止为从未实际发生的出站发送报告成功 | 约 3.5 个月 | [#10600](https://github.com/zeroclaw-labs/zeroclaw/pull/10600) | 仍为 OPEN；`needs-author-action` |
| **#11286** | 将网关配对令牌绑定到花名册用户 | 约 3 个月 | [#11286](https://github.com/zeroclaw-labs/zeroclaw/pull/11286) | `needs-author-action`；安全关键 |
| **#11301** | 共享持久的 committed-rename 恢复 | 约 3 个月 | [#11301](https://github.com/zeroclaw-labs/zeroclaw/pull/11301) | P1；`needs-author-action`；CLI/RPC/网关对齐 |
| **#9746** | 按代理的所有权作用域隔离 | 约 4.5 个月 | [#9746](https://github.com/zeroclaw-labs/zeroclaw/pull/9746) | P1；`needs-author-action`；session tools + Discord |

### 长期未合并的待审 PR

| PR | 标题 | 规模 | 链接 | 阻塞项 |
|----|-------|------|------|----------|
| **#9420** | Anthropic OAuth profiles | XL | [#9420](https://github.com/zeroclaw-labs/zeroclaw/pull/9420) | 已集成但未合并；`trusted contributor` |
| **#11441** | 将 cron 作业绑定到对话 | XL | [#11441](https://github.com/zeroclaw-labs/zeroclaw/pull/11441) | 依赖 #11438、#11440（已合并） |
| **#11879** | Goal V1 休眠配置 | XL | [#11879](https://github.com/zeroclaw-labs/zeroclaw/pull/11879) | 2/12 提案；范围大 |
| **#12654** | ACP 切换 | XL | [#12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) | 最后阶段；看起来已准备好合并 |

### 积压风险总结
- **6 个 PR 标记为 `needs-author-action`**，表明贡献者响应速度可能是瓶颈。
- **4 个以上 P1 issue** 仍处于开放状态，其中多个带有高风险标签。
- **Identity-access 功能集群**（#12422 → #12373 → #12707 → #11286）形成依赖链，如果 RFC #12422 被接受，将可能解锁大量功能工作。

---

*日报数据来源：[zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) GitHub 数据 — 2026-12-21。*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*