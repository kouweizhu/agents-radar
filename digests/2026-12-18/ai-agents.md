# OpenClaw 生态日报 2026-12-18

> Issues: 500 | PRs: 500 | 覆盖项目: 5 个 | 生成时间: 2026-12-18 01:41 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

<think>The user wants me to translate the technical report into Simplified Chinese. I need to:

1. Translate all the text content while keeping the Markdown structure
2. Keep URLs, code, numbers, usernames, issue numbers, etc. as-is
3. Use natural technical Chinese suitable for a Chinese developer newsletter
4. Output ONLY the translation, no preamble or explanation

Let me translate section by section:

**Title:**
OpenClaw 项目日报 — 2026-12-18

**Section 1 - Today's Overview:**
OpenClaw 在 2026-12-18 表现出极高的活跃度，过去 24 小时内有 500 个 issues 和 500 个 pull requests 更新。项目发布了一个新版本（v2026.12.15-beta.3），继续保持开发势头，有 44 位贡献者提交了 177 个 commits。社区积极参与，多个关键 bug 浮出水面，涉及内存管理、特定平台崩溃循环和会话状态完整性等问题。维护者响应积极，大量 PR 正在 review 中，但一些长期存在的高评论 issue 仍未解决。

**Section 2 - Releases:**
### v2026.12.15-beta.3
**发布于：** 2026-12-15

**亮点：**
- **修复了 Gateway 启动可靠性问题** — 解决了大会话存储场景下以及后台预热中断模型准备时的问题
- 修复了 issues #223582、#218343，以及相关 issue #218309
- 由 @steipete 提交，@SunnyShu0925、@vincentkoc、@alexph-dev 参与贡献

### v2026.12.14
**发布于：** 2026-12-14

**关键指标：**
- 177 个 commits
- 104 个 pull requests 合并


- 44 位贡献者

> **注：** 完整发布说明请访问 [https://docs.openclaw.ai/releases/20](https://docs.openclaw.ai/releases/20)

**Section 3 - Project Progress:**
### 今天合并/关闭的 PRs

| PR # | 标题 | 规模 | 影响范围 |
|------|-------|------|-------------|
| [#226534](https://github.com/openclaw/openclaw/pull/226534) | fix(ui): 让依赖检查验证 shell 内容样式 | XS | Web UI |
| [#226537](https://github.com/openclaw/openclaw/pull/226537) | fix: 在每个工具批次前恢复简短进度更新 | XS | UX |
| [#226493](https://github.com/openclaw/openclaw/pull/226493) | test(gateway): 验证 warm fallback prompt 和工具前缀 | S | Gateway |
| [#226492](https://github.com/openclaw/openclaw/pull/226492) | fix(agents-api): 在会话创建时转发 profile 引导 | S | 会话状态 |
| [#226479](https://github.com/openclaw/openclaw/pull/226479) | improve(cron): 跨页面测试隔夜开启和任务排序 | S | Cron |
| [#193752](https://github.com/openclaw/openclaw/pull/193752) | fix(agents): 通过故障转移保留可信的每日配额声明 | L | Auth Provider |

### 关键进展

**性能改进：**
- **[#226544](https://github.com/openclaw/openclaw/pull/226544)** — perf(sessions): 在每个列表目录中仅索引一次运行时选择 — 减少了大型会话列表中的重复目录检查
- **[#226538](https://github.com/openclaw/openclaw/pull/226538)** — fix(sessions): 限制转录工作池和保留的 SQLite 范围 — 限制会话转录工作线程保留的内存（MAX_RETAINED_HISTORY_DATABASES 从 64 降至 8）
- **[#215610](https://github.com/openclaw/openclaw/pull/215610)** — fix: 加速长对话时打开面板和切换标签页 — 解决 UI 停滞问题

**修复中的 Bug：**
- **[#226542](https://github.com/openclaw/openclaw/pull/226542)** — fix(cron): 允许预定检查使用恢复的 MCP 服务器（关闭 #218034）
- **[#226536](https://github.com/openclaw/openclaw/pull/226536)** — fix(cli): 仅为自己的配置密钥解析 MCP 服务器查找
- **[#226521](https://github.com/openclaw/openclaw/pull/226521)** — fix: 当无法读取草稿时打开新对话
- **[#226530](https://github.com/openclaw/openclaw/pull/226530)** — fix(exec): 允许 Mac 审批在节点命令超时前完成

**Section 4 - Community Hot Topics:**
### 按评论数排序的最活跃 Issues

**#1: [Gateway 状态数据库 WAL 自动检查点永不完成](https://github.com/openclaw/openclaw/issues/164294)** — 47 条评论
- **优先级：** P2 | **评级：** 🦐 金虾
- **摘要：** Gateway 的 `state/openclaw.sqlite` WAL 自动检查点自启动以来从未完成，被进程内读取器阻塞
- **影响：** 其他 — 数据库写入性能下降
- **状态：** clawsweeper:no-new-fix-pr, clawsweeper:needs-maintainer-review

**#2: [在受限 ARM64 主机上降低 Gateway 启动内存](https://github.com/openclaw/openclaw/issues/192547)** — 33 条评论
- **优先级：** P2 | **评级：** 🦪 银贝
- **摘要：** Gateway 在 1 GiB 内存限制下就绪，但在首次真实模型响应前内存耗尽
- **影响：** 崩溃循环
- **状态：** clawsweeper:needs-maintainer-review

**#3: [Prompt 缓存：持久会话重写前缀的五种方式](https://github.com/openclaw/openclaw/issues/143017)** — 27 条评论
- **优先级：** P2 | **评级：** 🦪 银贝
- **摘要：** 测得 21.3M 缓存写入令牌；从生产流量中实时复现
- **影响：** 其他
- **状态：** clawsweeper:no-new-fix-pr, clawsweeper:not-repro-on-main

**#4: [npm 更新使 Gateway 在激活期间停止约 19 分钟](https://github.com/openclaw/openclaw/issues/181662)** — 24 条评论
- **优先级：** P2 | **评级：** 🦪 银贝
- **摘要：** 每次发布停机时间递增；19 分钟激活阶段主机处于空闲状态
- **影响：** 崩溃循环
- **状态：** clawsweeper:no-new-fix-pr, clawsweeper:needs-maintainer-review

**#5: [出站队列：没有 CLI 检查/结算 unknown_after_send 条目](https://github.com/openclaw/openclaw/issues/183048)** — 19 条评论
- **优先级：** P2 | **评级：** 🦞 钻石龙虾
- **摘要：** Slack channel_not_found / 无持久标记导致失败投递停止重试
- **影响：** 消息丢失，UX 摩擦
- **状态：** clawsweeper:needs-product-decision, clawsweeper:source-repro

### 按互动数排序的热门 PRs

**[#226551](https://github.com/openclaw/openclaw/pull/226551)** — feat(agents): 添加智能源优先切换压缩 — XL 规模，会话状态和 auth-provider 影响

**[#226543](https://github.com/openclaw/openclaw/pull/226543)** — feat: 邀请成员并将工具节点连接到 OpenClaw ID v2 claw — XL 规模，会话状态和安全影响

**分析：** 社区高度关注**内存管理**和**启动可靠性**问题。WAL 检查点和 ARM64 内存问题表明存在影响生产部署的基础设施级问题。Prompt 缓存效率低下表明缓存层有优化空间。

**Section 5 - Bugs & Stability:**
### P0/P1 关键问题

| Issue | 标题 | 优先级 | 影响 | 评论 |
|-------|-------|----------|--------|----------|
| [#219387](https://github.com/openclaw/openclaw/issues/219387) | 2026.12.10 精简配置：每次后台使用刷新失败都替换共享工作器主机 | P1 | 消息丢失 | 13 |
| [#181120](https://github.com/openclaw/openclaw/issues/181120) | macOS Gateway 在关闭工作器 MessagePort 时主线程阻塞导致无响应 | P1 | 崩溃循环 | 13 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Agent 运行期间插件加载重新复制每个包和依赖（2.5–11.7 秒停滞） | P1 | 会话状态 | 11 |
| [#179698](https://github.com/openclaw/openclaw/issues/179698) | 自 2026.10.1 起，隔离的 cron 汇总被 usageFamilySessionIds 锁定 | P1 | 会话状态，崩溃循环 | 11 |
| [#215215](https://github.com/openclaw/openclaw/issues/215215) | Gateway 子进程在主线程在 Windows 上停滞后静默退出（exitCode=1） | P1 | 崩溃循环 | 8 |
| [#203979](https://github.com/openclaw/openclaw/issues/203979) | 2026.11.6 Telegram 私信频道阻塞长达 24 小时 | P1 | 消息丢失 | 9 |

### 主要回归问题

**Windows 性能回归**（[#171831](https://github.com/openclaw/openclaw/issues/171831)）：
- 自 2026.10.2 起启动从 55 秒退化至 320 秒（对比 2026.9.4）
- 事件循环每轮阻塞 112 秒
- `pluginState.register` 事务耗时 173 秒

**GitHub 发布 Schema 不匹配**（[#211218](https://github.com/openclaw/openclaw/issues/211218)）：
- 升级至 2026.12.1 后缺少 `verified_email_json` 列
- 两个独立的 `github_publish` 尝试受影响

**更新所有权检测**（[#213334](https://github.com/openclaw/openclaw/issues/213334)）：
- 迁移到托管版本的 npm 全局安装在 Windows 上被错误分类
- P0 回归，UX 发布阻塞

### 可用修复 PRs

| Issue | 修复 PR | 状态 |
|-------|--------|--------|
| Cron MCP 恢复 | [#226542](https://github.com/openclaw/openclaw/pull/226542) | Open |
| MCP 服务器查找安全 | [#226536](https://github.com/openclaw/openclaw/pull/226536) | 等待维护者 |
| Mac exec 超时 | [#226530](https://github.com/openclaw/openclaw/pull/226530) | 等待维护者 |
| Telegram 热重启 | [#213571](https://github.com/openclaw/openclaw/issues/213571) | **已关闭** |

**Section 6 - Feature Requests & Roadmap Signals:**
### 高价值功能请求（按互动数排序）

**内存与搜索：**
- **[#170997](https://github.com/openclaw/openclaw/issues/170997)** — 功能：memory FTS：添加 CJK 'bigram' 分词器 — 14 条评论
  - 当前 trigram 分词器对 2 字符中文查询返回 0 匹配
  - `unicode61` 也不对 CJK 连续文本进行分词

- **[#182143](https://github.com/openclaw/openclaw/issues/182143)** — Bug：memory 搜索 sqlite-vec KNN 为每个候选重新计算 vec_distance_cosine（650 向量索引上每次查询约 1 秒）— 12 条评论

**Agent 能力：**
- **[#151178](https://github.com/openclaw/openclaw/issues/151178)** — 功能：让 Active Memory 将升级决策委托给插件提供者 — 15 条评论

- **[#140213](https://github.com/openclaw/openclaw/issues/140213)** — 功能：允许多个策略别名解析为一个配置的模型 — 14 条评论
  - 当前提案和维护者决定已记录

**UI/UX：**
- **[#183966](https://github.com/openclaw/openclaw/issues/183966)** — 功能：Workboard 在会话菜单中恢复"添加到 Workboard" — 9 条评论

- **[#191203](https://github.com/openclaw/openclaw/issues/191203)** — 功能：Agent 的上下文反应反馈（RFC）— 9 条评论，1 个反应

**基础设施：**
- **[#181784](https://github.com/openclaw/openclaw/issues/181784)** — 功能：在 Gateway 重启时重用已验证的插件源捕获（内容寻址存储）— 10 条评论

### 预测下个版本优先级

基于 issue 量和互动模式：
1. **受限环境下的内存优化**（ARM64、Windows）
2. **会话状态完整性**修复（WAL 检查点、cron 汇总）
3. **跨平台性能一致性**（Windows 启动回归）
4. **MCP 可靠性**改进

**Section 7 - User Feedback Summary:**
### 痛点

**内存与资源限制：**
> "Gateway 在 1 GiB 内存限制下可以就绪，但在首次真实模型响应前耗尽内存。" — @vincentkoc

> "Agent 运行期间插件加载在 Gateway 主线程上重新复制每个包和依赖（2.5–11.7 秒停滞）" — @scarabone

**平台特定问题：**
> "Windows 11 Pro 上，启动从 55 秒退化至 320 秒" — @Rotocruz

> "macOS Gateway 间歇性无响应...关闭工作器 MessagePort 时主线程等待写锁" — @Marvinthebored

**更新与部署摩擦：**
> "`openclaw update` 在激活阶段使托管 Gateway 停止约 19 分钟，而主机处于空闲状态" — @g8nphvmmtj-ai

**数据完整性：**
> "在首次会话提交前死亡的运行会泄漏其 agent.run.started 记录" — @abacha

### 正面反馈信号

- Issue #116052（MCP OAuth 预注册客户端）收到 3 个反应 — 表明企业对认证支持需求强烈
- 44 位贡献者的活跃社区参与
- 多位 PR 作者持续参与（如 @vincentkoc、@hannesrudolph）

**Section 8 - Backlog Watch:**
### 长期未解决的关键问题

| Issue | 标题 | 时长 | 评论 | 状态 |
|-------|-------|-----|----------|--------|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) | Gateway 状态数据库 WAL 自动检查点永不完成 | 约 75 天 | 47 | 等待维护者 review |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | 在 ARM64 上降低 Gateway 启动内存 | 约 44 天 | 33 | 等待维护者 review |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | Prompt 缓存前缀重写问题 | 约 100 天 | 27 | main 上无法复现 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm 更新 19 分钟停机 | 约 56 天 | 24 | 等待维护者 review |
| [#127195](https://github.com/openclaw/openclaw/issues/127195) | 十六个调用点发出相同错误但无原因码 | 约 119 天 | 18 | 过时，需要产品决策 |

### 需要维护者关注的 PRs

| PR | 标题 | 规模 | 状态 |
|----|-------|------|--------|
| [#226379](https://github.com/openclaw/openclaw/pull/226379) | fix(agents): 在选定模型上强制原生聊天能力 | M | 👀 等待维护者 review |
| [#226173](https://github.com/openclaw/openclaw/pull/226173) | fix: 保存预定自动化时不触发不必要的事件 | S | 👀 等待维护者 review |
| [#226490](https://github.com/openclaw/openclaw/pull/226490) | fix(agents): 在字面模型 ID 上保留配置设置 | M | 👀 等待维护者 review |
| [#219005](https://github.com/openclaw/openclaw/pull/219005) | feat: 在一个频道上忘记群组聊天记忆 | M | ⏳ 等待维护者 |
| [#225456](https://github.com/openclaw/openclaw/pull/225456) | fix: 当定期报告移动频道时保持故障告警工作 | L | ⏳ 等待作者 |

### 需要整理的陈旧 Issues

- [#160494](https://github.com/openclaw/openclaw/issues/160494) — Cron 运行在准入时被拒绝（陈旧，80 天）
- [#194662](https://github.com/openclaw/openclaw/issues/194662) — 通知驱动的唤醒 inventing sender（陈旧，41 天）
- [#197374](https://github.com/openclaw/openclaw/issues/197374) — 长会话上的压缩静默降级（陈旧，37 天）

---

**日报生成日期：** 2026-12-18  
**数据来源：** GitHub OpenClaw 仓库活动（过去 24 小时）  
**下次更新：** 2026-12-19</think>



---

## 横向生态对比

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation
- No preamble, no explanation, no markdown fences
- Preserve Markdown structure exactly
- Keep URLs, code, numbers, dates, project names, etc. as-is
- Use natural technical Chinese

Let me translate this carefully, maintaining the technical register appropriate for a Chinese developer newsletter.

Key terms to translate consistently:
- "cross-project comparison report" - 跨项目对比报告
- "Personal AI Assistant & Agent" - 个人AI助手与Agent
- "Ecosystem" - 生态系统
- "health score" - 健康指数
- "merge-to-update ratio" - PR合并率 / 更新-合并比
- "approval bypass" - 审批绕过
- "context window" - 上下文窗口
- "session management" - 会话管理
- "cross-platform" - 跨平台
- "local model" - 本地模型
- "multi-agent" - 多Agent
- "shell guard" - shell防护
- "profile_gate" - profile门控
- "WAL checkpoint" - WAL检查点
- "scroll-based context" - 滚动式上下文
- "MCP" - 保持不变（MCP已是通用术语）
- "OIDC" - 保持不变
- "TTS" - 保持不变
- "TUI" - 保持不变
- "WebView" - 保持不变
- "llama.cpp" - 保持不变
- "MLX" - 保持不变
- "DPoT" - 保持不变
- "GPT-Live" - 保持不变


- "IronClaw" - 保持不变
- "ZeroClaw" - 保持不变
- "WebAssembly" - 保持不变
- "ADR-017" - 保持不变
- "S1/S2" - 保持不变
- "P1/P2" - 保持不变

Now I'll proceed with the full translation.
</think>


# Personal AI Assistant 与 Agent 开源生态系统 —— 跨项目对比报告

## 2026-12-18

---

## 1. 生态系统概览

截至 2026 年 12 月 18 日，GitHub 上的个人 AI 助手与 Agent 开源生态系统呈现**三级分化格局**：四个高迭代频率的项目（OpenClaw、Hermes Agent、QwenPaw、ZeroClaw）构成活跃集群，而 IronClaw 一个项目处于极低活跃状态，表明其代码库可能已成熟或开发停滞。在所有项目中，**内存管理、审批与安全边界、会话状态完整性以及跨平台可靠性**是主要的工程挑战。该生态系统正经历快速成熟期——"Agent 能不能跑"这一基础问题已被更难的问题所取代："Agent 能否在跨平台条件下可靠运行、能否在负载下维持会话状态、能否正确执行安全策略？" 各项目在架构选择上存在显著分歧（基于 Rust 的桌面客户端、Python/WebAssembly 技术栈、守护进程运行时设计），表明社区尚未收敛到主导范式，这为差异化竞争和整合留下了大量空间。

---

## 2. 活跃度对比

| 项目 | 24h 内更新的 Issue | 24h 内更新的 PR | 24h 内合并的 PR | 24h 内的 Release | 开放的 Issue | 开放的 PR | 健康指数 |
|---------|---------------------|-------------------|-------------------|-------------------|-------------|----------|-------------|
| **OpenClaw** | 500 | 500 | ~239（已关闭） | 2（v2026.12.14 + v2026.12.15-beta.3） | ~3,800 | ~700 | 🟢 高 |
| **Hermes Agent** | 50 | 50 | 3 | 1（canary v1.0.6） | ~2,900 | ~420 | 🟢 高 |
| **QwenPaw** | 25 | 32 | 0 | 0 | ~5,700 | ~1,100 | 🟡 中高 |
| **ZeroClaw** | 23 | 50 | 9 | 0 | ~3,400 | ~650 | 🟢 高 |
| **IronClaw** | 3 | 0 | 0 | 0 | ~1,200 | ~200 | 🔴 低 |

**分析：**

- **OpenClaw 以绝对活跃量领先一个数量级**，每天更新 500 条 Issue 和 500 条 PR —— 这一节奏与大规模分布式贡献者群体和广阔的功能覆盖面相符。
- **QwenPaw 的积压量最大**（5,700 条 Issue、1,100 条 PR），但**过去 24 小时零 PR 被合并**，表明处于审核瓶颈或集成密集期，工作在推进但尚未交付。
- **ZeroClaw 的 PR 合并率最高**（更新的 PR 中约 18% 被合并/关闭），说明相较于接收量，维护者的吞吐量更为强劲。
- **IronClaw 在 24 小时窗口内基本处于停滞状态** —— 更新了 3 条 Issue，零 PR 活动，零 Release。需要进一步调查，以判断项目是处于维护模式、1.0 后稳定期，还是已失去维护者关注。

---

## 3. OpenClaw 的市场定位

### 相比竞品的优势

OpenClaw 以原始活跃量、发布节奏和社区参与度**位居生态系统首位**。其相较于竞品的优势包括：

- **最高的发布频率**：在单个 24 小时内发出两个 Release（一个稳定版、一个 beta 版），展现出成熟的 CI/CD 流水线，以及维护团队对高频交付的信心。
- **最大的贡献者基数**：最新 Release 贡献者达 44 人 —— 几乎是 Hermes Agent、QwenPaw 或 ZeroClaw 平均每个 Release 贡献者数的 3 倍。
- **最广的功能覆盖面**：OpenClaw 覆盖网关、CLI、MCP、定时调度、会话记录管理以及多渠道集成，是对比中功能覆盖面最广的项目。
- **最积极的缺陷治理**：多个 P1/P2 缺陷已关联修复 PR，多条 PR 在提交后数小时内即被打上 "ready for maintainer look" 标签，维护者响应速度明显快于大多数竞品。

### 技术路线差异

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|-----------|----------|-------------|---------|----------|----------|
| **核心语言** | 多语言（Go 核心 + TypeScript UI） | Node.js / TypeScript 全栈 | Python / TypeScript | Rust | Rust |
| **桌面客户端** | WebView 架构 | 独立应用 | 独立应用 | 守护进程 + TUI | 守护进程架构 |
| **运行时模型** | 网关守护进程 + 工作线程池 | Agent 守护进程 + 生命周期钩子 | Python 守护进程 + 滚动上下文 | 模块化 Rust crate | 宿主机运行时 |
| **安全模型** | 审批策略、MCP 治理 | 审批绕过模式、委托密钥 | 工具截断防护 | OIDC 令牌刷新、ADR-017 | Shell 防护、profile_gate |
| **会话管理** | SQLite 记录工作线程池 | Bot Mode 捆绑会话 | 基于滚动 + 上下文压缩 | 会话存储 + 组合棘轮 | 状态数据库 + WAL |
| **更新机制** | npm 托管网关 | 桌面端自动更新 | 桌面端自动更新 | Scoop bucket、跨平台构建 | Shell 脚本驱动 |

OpenClaw 的 **Go 核心 + TypeScript UI 架构**使其与 Hermes Agent 和 QwenPaw（Node.js/TypeScript 全栈）以及 ZeroClaw 和 IronClaw（Rust 优先）形成差异。这一架构选择使 OpenClaw 能够在提供高性能网关守护进程的同时维持功能完备的 Web UI —— 在 Hermes Agent 的简洁性和 ZeroClaw 的性能优先设计之间取得了中间路线。

### 社区规模对比

OpenClaw 的约 3,800 条开放 Issue 和约 700 条开放 PR 代表了**最大的社区积压总量**，但 Issue 与 PR 的比例（约 5.4:1）优于 QwenPaw（约 5.2:1），表明维护者在积极将 Issue 转化为 PR，而非积累未解决的反馈。

---

## 4. 共性技术关注点

以下需求和挑战在**多个项目中均有体现**，代表了整个生态系统共同的工程优先级：

### 🔴 内存管理与上下文窗口控制

| 项目 | 证据 |
|---|---|
| **OpenClaw** | Issue #192547 — 网关在 1 GiB ARM64 宿主机上 OOM；Issue #143017 — prompt-cache 重写了 21.3M token；Issue #164294 — WAL 检查点永不完成 |
| **QwenPaw** | Issue #9295 — 3.49M token 会话，因压缩计数不足导致 68 次连续失败；Issue #8312 — 代码密集型会话的上下文控制失效 |
| **ZeroClaw** | UTF-16LE 日志破坏 Markdown 记忆列表（#13389） |

**共同需求：** 三个项目都在大规模场景下与内存和上下文窗口管理作斗争。整个社区亟需：更好的非拉丁文本压缩算法、有界内存预算与可预测的淘汰策略，以及不阻塞读端的 WAL/事务管理。OpenClaw 的记录工作线程池上限和 QwenPaw 的 `recall_history` 滚动修复，代表了针对同一根本问题的并行解决方案。

### 🔴 安全边界执行

| 项目 | 证据 |
|---|---|
| **OpenClaw** | Issue #183048 — 出站队列静默丢弃消息；Issue #164768（Hermes）— `-z` 模式绕过手动审批 |
| **IronClaw** | Issue #8181 — 单引号内反斜杠绕过 shell 防护；Issue #8180 — `profile_gate` 被默认值短路；Issue #8179 — 审批通过模型控制的布尔值强制执行 |
| **Hermes Agent** | Issue #164768 — `hermes -z` 自动审批危险命令；Issue #172223 — 委托密钥泄露至非预期来源 |
| **ZeroClaw** | ADR-017 OIDC 刷新授予设备会话（#12707） |

**共同需求：** 跨生态系统，**审批绕过漏洞是最常见的安全问题类型**。每个项目都独立发现：默认配置、快捷标志或模型提供的布尔值会禁用安全边界。生态系统需要一个共同的纵深防御模式：审批策略永远不应被默认值短路，审批执行应基于硬件认证或服务端校验，而非模型控制。IronClaw 同时出现三条安全漏洞，表明项目的安全模型正受到外部活跃审查。

### 🟠 跨平台可靠性

| 项目 | 证据 |
|---|---|
| **OpenClaw** | Issue #215215 — 网关子进程在 Windows 上静默退出（exitCode=1）；Issue #171831 — Windows 启动时间从 55s 退化至 320s |
| **QwenPaw** | Issue #9335 — Windows `chats.json` 竞态条件；Issue #9336 — macOS 上 exFAT 驱动器工作区失败 |
| **ZeroClaw** | Issue #13333 — 重试时跨平台构建拒绝同级归档（S1，已修复）；Issue #11839 — macOS 构建接近 180 分钟超时 |
| **Hermes Agent** | Issue #143657 — macOS 无头网关因 `launchctl` 错误失败 |

**共同需求：** 平台特定回归问题广泛存在。生态系统共享以下具体故障模式：Windows 事件循环阻塞、macOS launchctl 权限错误、exFAT 文件系统兼容性以及 CI 构建超时。各项目需要共享 CI 基础设施，或至少共享跨平台测试策略知识。ZeroClaw 独立的"跨平台构建"组件是对这一挑战最成熟的应对。

### 🟡 多渠道与集成可靠性

| 项目 | 证据 |
|---|---|
| **OpenClaw** | Issue #181662 — npm 更新阻塞网关 19 分钟；Issue #203979 — Telegram DM 通道阻塞长达 24 小时 |
| **Hermes Agent** | Issue #171466 — Desktop ↔ Mobile 读状态不同步；Issue #158390 — iOS Live Activity 卡在 "Thinking · 0 tools" |
| **ZeroClaw** | Issue #13284 — HTTP 请求响应时渠道插件未被轮询；Issue #13472 — Piper TTS 协议不匹配 |
| **QwenPaw** | Issue #6966 — Telegram `/new` 不轮换会话 ID |

**共同需求：** 多渠道集成（Telegram、Slack、Matrix、iOS、Desktop）面临：会话亲和性问题、健康检查误报以及渠道特定状态管理缺陷。每个项目都独立发现：渠道插件需要同时具备入站轮询和出站投递的可靠性保障。

### 🟢 UI/UX 质量与桌面端打磨

| 项目 | 证据 |
|---|---|
| **OpenClaw** | Issue #215610 — 长对话时 UI 卡顿；Issue #926537 — 请求 prompt-cache UI 反馈 |
| **Hermes Agent** | Issue #163051 — 桌面重设计缺陷追踪（12 月 2 日以来 10+ 回归）；Issue #8817（QwenPaw）— Web UI/UX 持续受到批评 |
| **QwenPaw** | Issue #9331 — 模型选择时设置页闪烁；Issue #9330 — `quoteResponse` 容器溢出；Issue #9327 — 中继节点有效 DPoT 后 WSS 503 |

**共同需求：** 桌面端和 Web UI 是用户可见性最高的功能面，也是用户不满最频繁的来源。生态系统共同挣扎于：路由变更时的会话状态持久化、设置 UI 闪烁以及代码/Markdown 渲染边界情况。桌面重设计（如 Hermes Agent 12 月 2 日的更新）引入的回归问题难以在发布前全部捕获。

---

## 5. 差异化分析

| 维度 | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|-----------|----------|-------------|---------|----------|----------|
| **主要目标用户** | 高级用户、开发者、运行自托管 Agent 的企业 | 追求开箱即用的普通消费者和开发者 | 开发者、研究者、本地模型爱好者 | 企业 DevOps、多 Agent 运营商 | 对安全敏感的部署场景、shell 集成工作流 |
| **核心功能重点** | 网关可靠性、MCP 生态、定时调度、会话记录管理 | 桌面优先 UX、语音模式、跨客户端同步 | 本地模型（MLX、llama.cpp）、滚动上下文、多技能高级用户 | 多 Agent 编排、Rust 性能、OIDC 安全 | Shell 安全、审批策略、受限宿主机部署 |
| **架构风格** | Go 守护进程 + TypeScript UI + 工作线程池 | Node.js + TypeScript，桌面应用 + 插件钩子 | Python 守护进程 + TypeScript UI，滚动上下文 | Rust 模块化 crate，守护进程 + TUI，组合棘轮 | Rust 宿主机运行时，shell 防护，profile_gate |
| **更新/发布节奏** | 极高（每天 2 个 Release） | 高（canary 每日） | 低（v2.3.1 stable，beta 推送少） | 中（聚焦 S1 修复） | 极低（疑似维护模式） |
| **本地化** | 多语言支持 | 新增土耳其语本地化（6,436 条字符串） | 提及中文 UI 相关问题 | 不突出 | 不突出 |
| **语音能力** | 非重点 | 已请求 GPT-Live 语音聊天 | 非重点 | Piper TTS（进行中） | 非重点 |
| **本地模型支持** | 通过 MCP 集成 | 非重点 | 核心特性（MLX、llama.cpp 托管引擎） | 通过 MCP | 通过 MCP |
| **安全成熟度** | 高（审批策略、MCP 治理） | 中（审批绕过正在修复中） | 中（工具截断防护、治理流水线） | 高（ADR-017、OIDC、守护进程持有授权） | 高（shell 防护、profile_gate）—— 但存在活跃漏洞 |
| **独特差异化点** | 基于 WAL 的会话记录工作线程池，支持 MCP 恢复的定时调度 | 跨客户端（Desktop ↔ Mobile）同步、语音模式 | 滚动上下文 + `recall_history`、本地托管模型 | Rust 性能、模块化 crate 架构、多 Agent Mission Control | Shell 防护 POSIX 合规、审批策略可组合性 |

**关键洞察：** 五个项目已经**通过面向不同细分市场实现了基本分化**，而非正面竞争。OpenClaw 占据可靠性/定时调度细分市场，QwenPaw 占据本地模型爱好者细分市场，ZeroClaw 面向企业多 Agent 编排，Hermes Agent 面向有语音需求的普通消费者，IronClaw 面向安全敏感的 shell 集成部署场景。这表明生态系统处于**按用例早期分化的阶段**，而非正面交锋。

---

## 6. 社区活力与成熟度

### 活跃度分层

| 层级 | 项目 | 特征 |
|------|----------|-------------------|
| **快速迭代** | OpenClaw、Hermes Agent | 每天 50–500 条 PR/Issue 更新；每周多个 Release；贡献者基数大；激进的功能开发 |
| **活跃开发** | QwenPaw、ZeroClaw | 每天 23–32 条更新；稳定的合并节奏；适度的贡献者基数；聚焦质量和稳定性 |
| **维护/停滞** | IronClaw | 每天 ≤3 条更新；零 PR 活动；安全漏洞未处理；疑似 1.0 后稳定期或失去维护者关注 |

### 快速迭代型项目

**OpenClaw** 在速度上遥遥领先，24 小时内发布 2 个 Release，贡献者达 44 人。项目面临的挑战是在庞大活动量下保持质量不倒退 —— Windows 启动时间退化（55s → 320s）和更新期间网关 19 分钟停机等问题表明，基础设施可靠性提升滞后于功能迭代速度。

**Hermes Agent** 正在快速迭代桌面 UI（12 月 2 日重设计）、语音能力（GPT-Live）和跨客户端同步。风险与 OpenClaw 相似：一次重大的 UI 重设计引入了 10+ 个回归问题，目前仍在分类治理中。项目的优势在于面向消费者的定位和广泛的插件生态。

### 趋于稳定型项目

**ZeroClaw** 呈现**从快速迭代向稳定期过渡的迹象**：PR 合并率最高（18%）、S1/S2 修复精准快速、持续进行架构重构（运行时 crate 拆分、OIDC ADR-017）。Rust 架构和模块化 crate 设计为其赢得了企业级市场青睐 —— 在稳定性优先于功能迭代的场景下具备优势。

**QwenPaw** 正处于**高质量风险期**：积压量在所有项目中最大（5,700 条 Issue、1,100 条 PR），24 小时内零 PR 合并，且多条关键上下文管理缺陷已持续数周。本地模型支持（MLX、llama.cpp）是重要的战略方向，但上下文控制失败（#9295、#8312）对其核心用例构成生存威胁。QwenPaw 需要将审核管道中的工作转化为已发布版本，在积压量侵蚀社区信心之前扭转局面。

### 成熟度评估

| 项目 | 阶段 | 证据 |
|---------|-------|----------|
| **OpenClaw** | 成熟，高速迭代 | 贡献者基数大、发布频繁、功能覆盖面广，但在基础设施领域存在回归风险 |
| **Hermes Agent** | 成长期，面向消费者 | UX 投入强、语音能力扩展中，但 UI 重设计质量控制有待提升 |
| **QwenPaw** | 中期迭代，质量风险 | 积压量最大、关键缺陷未解决、本地模型功能有前景但上下文管理必须先稳定 |
| **ZeroClaw** | 成熟化，面向企业 | PR 合并效率最高、Rust 架构、OIDC 安全、模块化 crate 设计 —— 稳定性优于功能迭代 |
| **IronClaw** | 停滞或维护 | PR 活动为零、三条安全漏洞未处理、疑似 1.0 后状态 —— 需要社区介入 |

---

## 7. 趋势信号

以下趋势从五个项目的社区反馈中提炼而来，为 AI Agent 开发者和决策者提供可操作的洞察：

### 1. 上下文管理是第一工程挑战
多个独立项目（OpenClaw、QwenPaw、ZeroClaw）正在**针对同一问题构建并行且不重叠的解决方案**：在长会话中管理有限的上下文窗口。解决方案包括滚动式历史记录（`recall_history`）、记录工作线程池、WAL 检查点、压缩算法以及令牌预算共享。**尚无主导模式出现**，社区正在积极探索。对开发者的启示：现在就在上下文管理基础设施上投入，这是每个项目都在流血的地方。

### 2. 审批与安全模型需要纵深防御
**多个项目同时发现审批绕过漏洞**（IronClaw、Hermes Agent、OpenClaw），表明当前"模型控制布尔值 + 默认启用自动审批"的模式根本上有缺陷。生态系统需要：服务端审批执行、无法被默认值短路的审批策略以及硬件认证或可信执行的权限流程。对开发者的启示：将审批系统视为安全关键代码路径，需要正式审查。

### 3. 跨平台可靠性仍是未解难题
Windows 启动回归、macOS 无头模式失败、exFAT 文件系统不兼容、平台特定竞态条件在**每个拥有跨平台桌面组件的项目中都有出现**。这表明问题根源是架构性的，而非偶发的 —— 桌面端 Agent 应用面临操作系统层面的挑战（事件循环阻塞、launchctl 权限、文件系统锁），单元测试无法捕获。对开发者的启示：在跨平台 CI 基础设施上投入，并评估桌面优先架构与守护进程/TUI 架构之间孰优孰劣。

### 4. 本地模型栈正在成为一等公民
QwenPaw 的托管 MLX 引擎（#8647）、llama.cpp GPU 控制（#8649）以及 OpenClaw 的 MCP 集成都在向**原生本地模型支持**演进。这一趋势由隐私需求、成本压缩和延迟优化驱动。对开发者的启示：通过 MCP 集成本地模型是新兴标准，率先提供流畅本地模型体验（自动更新、GPU 选型、会话持久化）的项目将赢得隐私敏感型企业市场。

### 5. 多 Agent 编排是一个正在成熟的领域
ZeroClaw 的 Mission Control、OpenClaw 的 MCP 恢复定时调度以及 Hermes Agent 的跨客户端同步都指向**多 Agent 部署**是下一个前沿。生态系统正在从"每用户一个 Agent"向"每用户多个 Agent，协同工作"过渡。对开发者的启示：会话亲和性、Agent 间消息传递（ZeroClaw 的 `sessions_message`）和多 Agent 可观测性是活跃投入领域。

### 6. 语音与实时能力是新兴需求
Hermes Agent 的 GPT-Live 语音请求（#150255）和 ZeroClaw 的 Piper TTS 集成（#13472）表明**语音和实时交互**是下一个主要功能战场。成本模式（API 按量计费 vs. 订阅制）是关键摩擦点。对开发者的启示：全双工流式语音是高价值的差异化特性，但商业模式需要捋顺。

### 7. Rust 在核心基础设施中的采用正在增长
ZeroClaw 的 Rust 优先架构和 IronClaw 的 Rust 宿主机运行时表明 **Rust 正在安全关键的 Agent 组件中获得吸引力**。Rust 的内存安全保证对审批执行、shell 防护和会话状态管理尤有价值。对开发者的启示：Agent 基础设施的 Rust 库（会话存储、审批策略、MCP 传输）是生态系统正在填补的空白。

---

*本跨项目对比报告数据来源于 openclaw/openclaw、NousResearch/hermes-agent、agentscope-ai/QwenPaw、zeroclaw-labs/zeroclaw 和 nearai/ironclaw 的 GitHub 数据，采集时间为 2026-12-18。活跃度指标反映截至 2026-12-18 00:00 UTC 的 24 小时窗口。*

---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to translate a technical report/digest from English to Simplified Chinese. I need to translate it naturally while preserving all the structure, technical terms, URLs, issue numbers, etc.

Let me translate this carefully, maintaining the technical register and natural Chinese expression.
</think>


# Hermes Agent 项目日报

## 2026 年 12 月 18 日

---

## 1. 今日概览

Hermes Agent 保持**高频开发节奏**，过去 24 小时内有 50 个 Issue 和 50 个 PR 发生更新。项目发布了 canary 版本 v1.0.6+canary.20261217T064500Z，并合并了 3 个面向桌面端改进的功能性 PR。社区围绕桌面端重新设计（Issue #163051，19 条评论）展开了积极讨论，同时发现了关键安全漏洞和跨客户端同步问题。总体来看，项目维护状态良好，多个 P2 级 bug 正在通过 PR 修复，但桌面端重新设计引入了回归问题，需要持续跟进。

---

## 2. 版本发布

### ✅ v1.0.6+canary.20261217T064500Z
**发布日期：** 2026 年 12 月 17 日

本次 canary 版本延续快速迭代节奏，提供以下平台的下载：
- **macOS Apple Silicon（M 系列）：** DMG 安装包

*该 canary 版本未标注破坏性变更或迁移说明。*

---

## 3. 项目进展

### 今日合并/关闭的 PR

| PR | 作者 | 类型 | 摘要 |
|---|---|---|---|
| [#85900](https://github.com/NousResearch/hermes-agent/pull/85900) | Dadmin88 | 功能 | 桌面端可搜索配置文件切换器 |
| [#88912](https://github.com/NousResearch/hermes-agent/pull/88912) | Dadmin88 | 功能 | 将持久化分组整合进 Bot Mode |
| [#93519](https://github.com/NousResearch/hermes-agent/pull/93519) | Dadmin88 | 功能 | Bot Mode 原生会话目标桥接 |

### 推进中的 Open PR（42 个活跃）

**稳定性与可靠性修复**（kshitijk4poor — 多 PR 并行）：
- [#171554](https://github.com/NousResearch/hermes-agent/pull/171554)：带待保存状态对账的托管 worker 交接机制
- [#172049](https://github.com/NousResearch/hermes-agent/pull/172049)：暂停中的队列在重启后保持持有状态
- [#172047](https://github.com/NousResearch/hermes-agent/pull/172047)：在处理器执行前记录持久化工具调用证据
- [#172048](https://github.com/NousResearch/hermes-agent/pull/172048)：持久化并行工具调用结果

**安全修复**：
- [#172223](https://github.com/NousResearch/hermes-agent/pull/172223)：修复委托密钥泄漏至非预期来源的问题
- [#172097](https://github.com/NousResearch/hermes-agent/pull/172097)：从安装进度日志中移除仓库 URL

**桌面端改进**：
- [#172221](https://github.com/NousResearch/hermes-agent/pull/172221)：支持侧边栏自定义 Agent 分区的拖拽排序
- [#171906](https://github.com/NousResearch/hermes-agent/pull/171906)：桌面端 UI 土耳其语本地化（6,436 条字符串）
- [#172219](https://github.com/NousResearch/hermes-agent/pull/172219)：修复迭代限制摘要——在 Anthropic 路由上保留工具/缓存信息

---

## 4. 社区热点话题

### 互动最频繁的讨论

**🔥 Issue #64231** — 插件生命周期事件目录与钩子分类体系（[33 条评论](https://github.com/NousResearch/hermes-agent/issues/64231)）
- *发起人：* teknium1 | *优先级：* P3，需决策
- **核心诉求：** 社区希望插件系统拥有统一规范的架构，而不是零散地往 `VALID_HOOKS` 追加条目。用户期望明确生命周期事件标准，并批量审查待合并的钩子相关 PR。
- **信号：** 对插件生态治理和可预期的扩展 API 有强烈需求。

**🔥 Issue #163051** — 桌面端重新设计缺陷追踪（[19 条评论](https://github.com/NousResearch/hermes-agent/issues/163051)）
- *发起人：* teknium1 | *创建时间：* 2026-12-02 | *优先级：* P2
- **核心诉求：** 用户在使用 12 月 2 日上线的重新设计（已设为默认）后遭遇大量回归问题。目前已追踪到 10 多个不同的 UX 问题，涉及会话处理、聊天设置持久化和代码渲染等多个方面。
- **信号：** 重大 UI 变更需要更充分的回归测试；社区重视核心工作流的稳定性。

**🔥 Issue #143657** — macOS 无头模式网关中止（[7 条评论](https://github.com/NousResearch/hermes-agent/issues/143657)）
- *发起人：* mariopi27 | *优先级：* P2
- **核心诉求：** 在无 GUI 会话的 macOS 服务器/守护进程环境中运行 Hermes 网关会因 `launchctl` 权限问题而失败，影响自动化和无值守工作流。
- **信号：** 企业级和自动化场景需要 macOS 无头模式支持。

---

## 5. 缺陷与稳定性

### 关键问题（P1/P2）

| Issue | 标题 | 严重程度 | 状态 | 是否有修复 PR？ |
|---|---|---|---|---|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | 桌面端重新设计引入的 bug/回归 | P2 | Open | — |
| [#171466](https://github.com/NousResearch/hermes-agent/issues/171466) | 跨客户端已读状态同步失效（桌面端 ↔ 移动端） | P2 | Open | — |
| [#164768](https://github.com/NousResearch/hermes-agent/issues/164768) | `hermes -z` 在手动模式下仍自动批准危险命令 | P2 | Open | — |
| [#145299](https://github.com/NousResearch/hermes-agent/issues/145299) | 新建聊天不保留推理强度设置 | P2 | Open | — |
| [#143657](https://github.com/NousResearch/hermes-agent/issues/143657) | macOS 无头模式：网关因 launchctl 错误失败 | P2 | Open | — |
| [#158390](https://github.com/NousResearch/hermes-agent/issues/158390) | iOS 实时活动卡在"思考中 · 0 工具" | P2 | Open | — |

### 安全问题

**Issue #164768** — `hermes -z` 绕过 `approvals.mode: manual` 配置：
- 在单次执行模式下，危险命令会绕过安全策略自动批准
- 社区要求默认拒绝行为（与 `chat -q` 保持一致）
- **建议：** 维护者应优先处理；存在安全配置错误风险

**Issue #172223** — 委托密钥泄漏：
- 当配置了 `delegation.base_url` 时，父 Agent 的 API 密钥会被发送到非预期的第三方 URL
- **状态：** 修复 PR [#172223](https://github.com/NousResearch/hermes-agent/pull/172223) 处于 Open 状态

### 桌面端重新设计回归汇总（来自 #163051）

12 月 2 日的重新设计引发了以下多类问题：
- 会话持久化和状态管理
- 聊天设置（模型、账号、推理强度）未能保留
- 代码块渲染（语言标签、特殊字符）
- 布局与面板行为

---

## 6. 功能请求与路线图信号

### 高需求功能

| Issue | 标题 | 👍 | 优先级 | 信号强度 |
|---|---|---|---|---|
| [#126292](https://github.com/NousResearch/hermes-agent/issues/126292) | 原生 Android & iOS 应用，支持实时语音 | 0 | P3 | **高** — 移动优先助手愿景 |
| [#150255](https://github.com/NousResearch/hermes-agent/issues/150255) | 通过 ChatGPT/Codex 订阅使用 GPT-Live 语音聊天 | 0 | P2 | **高** — 降低语音成本 |
| [#101910](https://github.com/NousResearch/hermes-agent/issues/101910) | 通用 before_final 钩子，支持检索/策略门控 | 1 | P3 | **中** — 企业级扩展性 |
| [#171360](https://github.com/NousResearch/hermes-agent/issues/171360) | ElevenLabs Realtime 支持配置 base URL | 0 | P2 | **中** — 自托管语音基础设施 |

### 路线图预测

基于 Issue 分布，近期优先事项可能为：
1. **桌面端稳定性** — 修复 #163051 中的回归问题
2. **移动端功能对齐** — iOS 实时活动修复、Android 自托管地址校验
3. **语音模式扩展** — 基于订阅的 GPT-Live、可配置的 ElevenLabs
4. **安全加固** — 批准绕过修复、委托密钥处理

---

## 7. 用户反馈摘要

### 痛点

**1. 重新设计后桌面端不稳定**
> "每行内容在上榜前都对照当前 `main` 分支做了校验。" — Issue #163051
- 用户反映 12 月 2 日 UI 更新后出现大量回归
- 会话状态、聊天设置和渲染均受影响

**2. macOS 无头部署失效**
> "launchctl print gui/<uid> 返回 125" — Issue #143657
- 服务器运维人员无法在 macOS 无头环境部署 Hermes
- v0.22.3–v0.22.5 均受影响；v0.22.2 可正常工作

**3. 跨平台状态不同步**
> "在桌面端标记为已读的会话在移动端仍显示未读" — Issue #171466
- 用户期望跨设备体验一致
- 已读状态未实时同步

**4. 语音模式使用门槛高**
> "GPT-Live 是唯一的全双工语音通道……只能通过 API 密钥付费使用" — Issue #150255
- 用户希望有订阅制语音选项（降低成本）
- 当前 $0.05/分钟 的 API 计费构成障碍

### 正面信号

- **土耳其语本地化合并**（#171906）—— 国际社区贡献得到认可
- **可搜索配置文件切换器**（#85900）—— UX 改进获好评
- **稳定性修复** —— worker 和会话在重启后的存活能力显著提升

---

## 8. 待处理队列观察

### 长期未响应的重要 Issue

| Issue | 存在时长 | 评论数 | 优先级 | 问题 |
|---|---|---|---|---|
| [#64231](https://github.com/NousResearch/hermes-agent/issues/64231) | 约 5 个月 | 33 | P3 | 插件架构需决策 |
| [#83624](https://github.com/NousResearch/hermes-agent/issues/83624) | 约 4 个月 | 7 | P3 | Kanban 阻塞关系误统计影响自动化 |
| [#101910](https://github.com/NousResearch/hermes-agent/issues/101910) | 约 3.5 个月 | 6 | P3 | 钩子扩展性受阻于决策层 |
| [#102517](https://github.com/NousResearch/hermes-agent/issues/102517) | 约 3.5 个月 | 1 | P2 | 402 响应带 Retry-After 导致无值守运行中止 |

### 需维护者关注的问题

| Issue | 标题 | 信号 |
|---|---|---|
| [#171399](https://github.com/NousResearch/hermes-agent/issues/171399) | Android 拒绝所有自托管地址 | 移动端连接回归 |
| [#170785](https://github.com/NousResearch/hermes-agent/issues/170785) | Skills Guard 对 Google chrome-extensions 误报 | 误拦截合法 Skills |
| [#168074](https://github.com/NousResearch/hermes-agent/issues/168074) | Qwen 系列模型报"对话过长"错误 | Ollama 本地模型兼容性 |

---

## 速览数据

| 指标 | 数值 |
|---|---|
| 活跃 Issue（24h） | 50 |
| 活跃 PR（24h） | 50 |
| 合并/关闭 PR（24h） | 8 |
| 新版本发布 | 1（canary） |
| Open 的 P2+ 级 Bug | 约 15 |
| 安全问题 | 2（其中 1 个已有修复 PR） |

---

*本日报基于 NousResearch/hermes-agent 2026-12-18 数据生成*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. Let me carefully translate this following the rules:

1. Output ONLY the translation - no preamble, no explanation, no markdown fences
2. Preserve the Markdown structure exactly
3. Keep URLs, code, numbers, dates verbatim
4. Keep project names, usernames, issue references as-is
5. Use natural technical Chinese register

Let me translate section by section:

Title: "IronClaw Project Digest" → "IronClaw 项目摘要"
Date: "2026-12-18" → keep as-is

Section 1: Today's Overview
- "IronClaw development activity on December 18th shows low velocity with zero pull requests merged or closed in the past 24 hours." → "12月18日的 IronClaw 开发活动显示活跃度较低，过去24小时内没有合并或关闭任何拉取请求。"
- "The issue queue received updates on three open tickets, all filed by contributor Tardfyou between December 14-17." → "问题队列收到了三个开放工单的更新，均由贡献者 Tardfyou 在12月14日至17日期间提交。"
- "Notably, all three active issues share a security-critical theme" → "值得注意的是，这三个活跃问题都涉及安全关键主题"
- "shell parsing edge cases" → "shell 解析边缘情况"
- "approval policy bypass vulnerabilities" → "审批策略绕过漏洞"
- "consent enforcement gaps in the host runtime" → "主机运行时中的同意执行缺口"
- "The project appears to be in a bug triage phase rather than active feature development" → "该项目似乎处于错误分类阶段，而非活跃的功能开发"
- "with maintainer responses pending on all reported issues" → "所有已报告的问题都在等待维护者回复"


- No new releases appeared in the last 24 hours, indicating a quiet period for the project. The release pipeline remains dormant, with no activity since the last published version.

The project shows minimal development momentum, with a focus on addressing existing issues rather than introducing new features. Maintainers are currently reviewing open tickets, with no imminent changes or updates on the horizon.

The current status reveals a concentration of open issues, all of which are security-related. These issues have been identified by a single contributor, suggesting a targeted approach to addressing potential vulnerabilities in the codebase.

The three active issues span different components of the system: shell parsing, approval policies, and host runtime consent mechanisms. Each issue represents a critical area of concern that requires careful examination and resolution by the development team.

The underlying need appears to be a comprehensive security audit, with contributors actively probing the system's approval gates and permission boundaries - fundamental elements for ensuring the integrity of an AI agent framework.

Each issue presents a unique security challenge. The backslash-in-single-quote parsing problem creates a critical vulnerability where shell guard mechanisms can be bypassed. The approval policy short-circuit introduces a high-risk scenario where default configurations might inadvertently permit unauthorized command execution. The consent mechanism relies on a model-supplied boolean, raising potential security and verification concerns.

No pull requests or patches currently exist to address these security-sensitive code paths, indicating a pressing need for maintainer review and strategic intervention.

The emerging feature needs suggest deeper architectural improvements are required to enhance system security and compliance. These needs span POSIX shell compliance, approval policy composition, and hardware-level consent verification - highlighting systemic gaps in the current security model.

User feedback reveals critical vulnerabilities across shell parsing, approval workflows, and onboarding processes. These pain points underscore the urgent need for robust, defense-in-depth mechanisms that prevent silent failures and unauthorized access.

The current issue landscape indicates a precarious security posture, with three unaddressed high-priority issues requiring immediate triage. With no maintainer responses and open tickets spanning multiple days, the system faces significant risk of potential exploitations.

Key vulnerabilities include shell command parsing inconsistencies, approval policy silent failures, and onboarding flow privilege escalation risks. These interconnected security concerns demand swift, coordinated intervention to mitigate potential system compromise.

I'll draft precise technical responses addressing each security weakness, prioritizing code path hardening and access control refinements.
</think>


# IronClaw 项目摘要

## 2026-12-18

---

### 1. 今日概览

12月18日的 IronClaw 开发活动显示**活跃度较低**，过去24小时内没有任何拉取请求被合并或关闭。问题队列收到了三个开放工单的更新，均由贡献者 **Tardfyou** 在12月14日至17日期间提交。值得注意的是，这三个活跃问题都围绕**安全关键主题**展开：shell 解析的边缘情况、审批策略绕过漏洞，以及主机运行时中的同意执行缺口。该项目目前似乎处于缺陷排查阶段，而非活跃的功能开发状态，所有已报告的问题都在等待维护者回复。

---

### 2. 版本发布

**过去24小时内无新版本发布**。发布流水线未见活动，距离上次发布版本后暂无更新。

---

### 3. 项目进展

| 指标 | 数量 |
|--------|-------|
| PR 合并/关闭数（24小时） | 0 |
| Issue 关闭数（24小时） | 0 |
| Issue 新建/更新数（24小时） | 3 |

**今日无拉取请求活动**。最近更新的三个问题表明这是社区发现的边缘用例缺陷，而非活跃的功能开发：

- **Issue #8181**：发现 `ShellQuote::Single` 处理中的 shell 解析不同步问题
- **Issue #8180**：发现审批策略评估中的短路问题
- **Issue #8179**：发现 `builtin.trace_commons.onboard` 中的同意执行缺口

这些问题的出现意味着项目重心正在加固现有安全边界，而非扩展功能。

---

### 4. 社区热点话题

所有三个活跃问题均由同一贡献者（**Tardfyou**）提交，且涉及 **shell guard、审批系统和主机运行时的安全敏感代码路径**。这一模式表明要么是正在进行专项安全审计，要么是发现了相互关联的架构层面的问题。

| Issue | 主题 | 优先级信号 |
|-------|-------|-----------------|
| [#8181](https://github.com/nearai/ironclaw/issues/8181) | Shell 转义解析与 POSIX 标准不同步 | ⚠️ 高（安全问题） |
| [#8180](https://github.com/nearai/ironclaw/issues/8180) | 审批策略通过 `profile_gate` 短路被绕过 | ⚠️ 高（安全问题） |
| [#8179](https://github.com/nearai/ironclaw/issues/8179) | 同意执行依赖于模型控制的布尔值 | ⚠️ 高（安全问题） |

**潜在需求**：来自同一贡献者的安全相关问题集中出现，表明 IronClaw 的安全模型正受到外部审查。社区似乎正在测试审批门控和权限边界——这些是 AI Agent 框架的核心信任基础设施。

---

### 5. Bug 与稳定性

所有三个报告的问题都带有**安全影响**，按潜在影响排序：

| 严重程度 | Issue | 描述 |
|----------|-------|-------------|
| **严重** | [#8181](https://github.com/nearai/ironclaw/issues/8181) | 单引号内反斜杠的解析与 POSIX 不同步，导致 shell guard 被绕过。诸如 `echo '\'; cat ~/.ssh/id_rsa` 这样的命令会被错误解析，返回 `None`（允许），而 POSIX `sh` 会终止单引号字符串。 |
| **高** | [#8180](https://github.com/nearai/ironclaw/issues/8180) | 默认的 `global_auto_approve = None` 在 `ApprovalPolicy` 评估之前就绕过了 `profile_gate`，导致本应被阻止的受配置文件限制的命令得以执行。 |
| **高** | [#8179](https://github.com/nearai/ironclaw/issues/8179) | `builtin.trace_commons.onboard` 声明了 `PermissionMode::Ask` 并包含4种副作用（Read/Write/Network/ExternalWrite），但仅通过模型提供的 `input.confirmed` 布尔值来执行同意——绕过了实际的用户同意确认。 |

**修复 PR**：这些问题目前均无相关修复 PR。所有三个问题都需要维护者审查和安全敏感的补丁。

---

### 6. 功能需求与路线图信号

过去24小时内未出现明确的**功能请求**。然而，三个报告的问题暗示了**隐性的功能需求**：

| 隐性需求 | 证据 |
|-----------------|----------|
| **严格的 POSIX shell 合规性** | Issue #8181 表明当前解析在边缘情况下与 POSIX 行为存在偏差 |
| **可组合的审批策略** | Issue #8180 显示 `global_auto_approve`、`profile_gate` 和 `ApprovalPolicy` 之间的交互需要更清晰的优先级规则 |
| **硬件证明的同意流程** | Issue #8179 表明系统需要服务端同意验证，而非信任模型提供的布尔值 |

**预测**：如果遵循安全优先的模式，下一个版本可能会优先解决这三个问题，然后再进行功能添加。预期将针对 `shell-core`、`approvals` 和 `host-runtime` 模块发布补丁。

---

### 7. 用户反馈摘要

基于 Issue 内容，浮现出以下**用户痛点**：

| 痛点 | 频率 | Issue 引用 |
|------------|-----------|-----------------|
| Shell 命令解析意外允许敏感操作 | 1（但严重） | [#8181](https://github.com/nearai/ironclaw/issues/8181) |
| 审批策略在默认值未更改时静默失效 | 1 | [#8180](https://github.com/nearai/ironclaw/issues/8180) |
| Onboarding 流程可以在无真正同意的情况下执行特权操作 | 1 | [#8179](https://github.com/nearai/ironclaw/issues/8179) |

**满意度信号**：过去24小时内未见正面反馈或用例庆祝内容。单一贡献者（Tardfyou）似乎正在对安全边界进行压力测试，而非庆祝系统能力。

**不满模式**：用户期望敏感操作有纵深防御。审批和同意系统似乎存在**隐藏的绕过路径**，违反了用户对安全默认值的期望。

---

### 8. 待办关注

以下问题保持**开放且未处理**状态，需要维护者关注：

| Issue | 存在时间 | 状态 | 优先级 |
|-------|-----|--------|----------|
| [#8181](https://github.com/nearai/ironclaw/issues/8181) | 4天 | 开放，0条评论 | **需要分诊** |
| [#8180](https://github.com/nearai/ironclaw/issues/8180) | 4天 | 开放，0条评论 | **需要分诊** |
| [#8179](https://github.com/nearai/ironclaw/issues/8179) | 4天 | 开放，0条评论 | **需要分诊** |

**所有三个问题都缺乏维护者响应**，尽管已开放4天。鉴于这些 Bug 的安全关键性质，建议及时审查。目前没有关联的 PR 作为修复方案。

---

*本摘要基于 [nearai/ironclaw](https://github.com/nearai/ironclaw) 的 GitHub 数据生成 | 时间范围：2026年12月17日 00:00 UTC 至 2026年12月18日 00:00 UTC*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to translate the English technical report into Simplified Chinese. I need to follow the rules:
- Output ONLY the translation
- Preserve the Markdown structure exactly
- Keep URLs, links, numbers, dates, code references, etc. as-is
- Use natural technical Chinese - not literal word-for-word

Let me translate this carefully, maintaining the tone and technical accuracy while making it read naturally in Chinese.

Let me go through section by section:

**Overview section:**
- "Overview" → "概览"
- "Latest Releases" → "最近发布"
- "Issues (25 total, showing key ones):" → "问题（25个总计，展示关键项）："
- Categories need translation

**Issues section:**
- Bug reports and feature requests need natural Chinese equivalents
- The context control failures, desktop UI issues, MCP driver problems

**PRs section:**
- "Open PRs" → "待处理 Pull Requests"

**Activity:**
- "No PRs were merged in the last 24 hours" → "过去24小时内无 PR 合并"
- "merge velocity" → "合并吞吐" or keep as "merge velocity"

Let me translate the whole thing now, maintaining all formatting.
</think>


# QwenPaw 项目日报 — 2026-12-18

## 1. 今日概览

QwenPaw（agentscope-ai/QwenPaw）在 2026 年 12 月 18 日呈现出高度活跃的社区态势：过去 24 小时内有 **25 个 issue 和 32 个 PR** 发生更新，新增版本发布数为 0，且 **32 个 PR 中无任何一条被合并或关闭**。所有 32 条追踪的 PR 均处于 `OPEN` 状态（大量处于 review 中），说明团队正处于密集的功能集成周期，但今日的工作尚未进入发版流程。Issue 关闭数较为保守——更新涉及的 25 个 issue 中仅 7 个被关闭——表明本轮以 Bug 排查和用户反馈为主。综合来看，项目在参与度上保持健康，但大量 PR 积压（规模从 S 到 XXXL 不等）且在统计窗口内零合并，需关注未来数日的合并吞吐走势。

---

## 2. 版本发布

**过去 24 小时内无新版本发布。** 最新稳定版仍处于 v2.3.x 系列（v2.3.1 为最近稳定版）。在部分 issue 中提及了 v2.3.1-beta.3 用于桌面端回归测试。

---

## 3. 项目进展

过去 24 小时内无 PR 被合并，但 **32 个 PR 收到更新**，意味着团队在积极推进 review 和迭代。以下是值得关注的工作进展：

| PR | 规模 | 领域 | 内容摘要 |
|---|---|---|---|
| [#8787](https://github.com/agentscope-ai/QwenPaw/pull/8787) | XXXL | plugins | 暴露语义色彩角色（semantic colour roles）并强化插件生命周期（#8071 后续） |
| [#9339](https://github.com/agentscope-ai/QwenPaw/pull/9339) | M | memory | 通过 `BaseMemoryManager._auto_search_result_budget()` 在 OpenViking 和 PowerContext 之间共享 recall 预算逻辑 — **今日新开** |
| [#9338](https://github.com/agentscope-ai/QwenPaw/pull/9338) | L | scroll | 在单轮对话内为长时间运行的工具链设置检查点，防止单次请求上下文溢出 — **今日新开** |
| [#9337](https://github.com/agentscope-ai/QwenPaw/pull/9337) | S | scroll | 修复 `recall_history`，使其跨 scroll 分页通过 call ID 恢复完整的工具调用参数 |
| [#9333](https://github.com/agentscope-ai/QwenPaw/pull/9333) | S | providers | 将会话亲和性（session affinity）按会话粒度隔离到 ChatGPT 订阅（关联 #9328） — **今日新开** |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | XXXL | local-models | 新增托管 MLX 引擎及运行时自动更新（基于 #8649 构建） |
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | XL | local-models | 新增 llama.cpp GPU 控制及运行时自动更新（review 中） |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | XL | console | 在 Console UI 中新增本地引擎、GPU 及自动更新控制项 |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | XXXL | harness | 在单次聊天中切换执行引擎（内置 agent、Codex、Claude Code） |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | XXXL | chats | 通过插件扩展系统支持可插拔的会话存储提供者 |
| [#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207) | XXXL | console | 完成后台任务生命周期管理，含所有权、发现机制和取消操作 |
| [#9149](https://github.com/agentscope-ai/QwenPaw/pull/9149) | XS | tools | 首次贡献者修复：历史重截断不应跳过被裁剪的行 |
| [#7871](https://github.com/agentscope-ai/QwenPaw/pull/7871) | — | tools | 防止字面 `<<<TRUNCATED>>>` 标记绕过输出截断 |
| [#7926](https://github.com/agentscope-ai/QwenPaw/pull/7926) | L | tools | 确保 `run_tool_batch` 内部调用遵循 governance/权限检查 |
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) | XL | providers | 为模型回退候选者增加冷却机制，避免反复请求已故障的模型 |

---

## 4. 社区热点话题

**按评论量排列的活跃讨论：**

1. **[#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312)** — `[bug] Context control failure causing task interruption` — 6 条评论 | 自 2026-10-18 起开放。`codemode-flash` 模型在 252,565 tokens 处（超过 251,904 窗口限制）触发上下文长度超出错误，且压缩机制未能容纳当前请求。这是一个 **持续未解决、已历时约 2 个月** 的问题，表明上下文压缩/折叠机制在高频 token 场景（如代码密集型会话）中存在边界情况。

2. **[#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259)** — `[Bug][Desktop] v2.3.1-beta.3 composer retains submitted text after sending` — 5 条评论 | 已关闭。回归问题：聊天输入框文本在会话路由切换后从 `localStorage` 中被恢复。这暴露了会话路由逻辑与输入框状态生命周期之间的协调缺陷。

3. **[#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439)** — `[Question] Plugin-based integration of external memory systems (e.g., Hindsight)` — 4 条评论 | 自 2026-05-16 起开放。用户呼吁对外部记忆/检索系统提供一等公民级的插件支持。历时 7 个月仍未解决，暗示这更多是一个路线图层面的决策，而非快速修复。

4. **[#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310)** — `[bug] MCP stdio driver: first-connection timeout permanently disables the client` — 3 条评论 | 开放中。配置为默认 agent 的 MCP 客户端即便在依赖已预装的情况下，仍在会话启动时注入失败。根本原因：初次超时后无自动重试/自愈机制。这是 MCP 工作流的 **可靠性隐患**。

5. **[#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328)** — `[Bug] ChatGPT subscription provider gets 0% prompt cache hits` — 2 条评论 | 开放中。Responses API 请求中未携带 `session-id` 请求头，导致 prompt 缓存完全失效、用量成本膨胀。PR [#9333](https://github.com/agentscope-ai/QwenPaw/pull/9333) 正在 review 中。

**上述讨论揭示的核心诉求：**
- **上下文管理可靠性** — 多个 issue（#9310、#9295、#8312）指向同一主题：上下文窗口管理系统（压缩、折叠、scroll、MCP 注入）在生产场景中存在脆弱的边界情况，导致任务失败。
- **Provider 可靠性** — ChatGPT 订阅处理（缓存、回退、会话亲和性）是反复出现的痛点，今日批次中就有三个相关 issue。
- **用户体验质量** — 桌面端 UI 回归（#9259）以及 #8817 中持续的 UI/UX 批评，表明前端打磨未能跟上后端能力增长。

---

## 5. Bug 与稳定性

按预估严重程度和影响范围排序：

### 🔴 严重

| Issue | 标题 | 严重程度 | 是否有修复 PR |
|---|---|---|---|
| [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | 压缩触发器对 CJK 密集型上下文多算 5–7 倍 — 会话膨胀至 3.49M tokens，连续失败 68 次 | **严重** — 生产部署级故障；压缩机制完全失效；v2.3.0.post1 已合入 #7965 媒体回收修复，但 token 增长仍未受控 | 暂无修复 PR |
| [#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310) | MCP stdio driver：首次连接超时后永久禁用客户端 | **严重** — MCP 工具在会话中静默缺失；无自动重试机制 | 暂无修复 PR |
| [#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312) | 上下文控制失效 / MODEL CONTEXT LENGTH EXCEEDED（codemode-flash） | **严重** — 历时 2+ 月未解决；阻断代码 agent 使用场景 | 暂无修复 PR |

### 🟠 高

| Issue | 标题 | 严重程度 | 是否有修复 PR |
|---|---|---|---|
| [#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328) | ChatGPT 订阅：prompt 缓存命中率 0%（缺失 session-id 请求头） | **高** — 成本膨胀；PR [#9333](https://github.com/agentscope-ai/QwenPaw/pull/9333) 正在 review | [#9333](https://github.com/agentscope-ai/QwenPaw/pull/9333) 待合并 |
| [#9329](https://github.com/agentscope-ai/QwenPaw/issues/9329) | ChatGPT 订阅共享限额达到时模型回退未触发 | **高** — 服务连续性缺口 | 暂无修复 PR |
| [#9336](https://github.com/agentscope-ai/QwenPaw/issues/9336) | v2.3.1 在 exFAT 分区上无法启动工作空间：数据库只读错误 | **高** — macOS 外置磁盘用户被阻断；v2.3.0.post1 的回归 | 暂无修复 PR |
| [#9335](https://github.com/agentscope-ai/QwenPaw/issues/9335) | Windows 创建会话偶发 PermissionError(13) — `chats.json` 写入时序竞争条件 | **高** — Windows 插件开发者受影响 | 暂无修复 PR |

### 🟡 中

| Issue | 标题 | 严重程度 | 是否有修复 PR |
|---|---|---|---|
| [#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148) | 重截断旧工具结果时跳过了部分行 | **中** — scroll 历史数据完整性问题 | [#9149](https://github.com/agentscope-ai/QwenPaw/pull/9149) 待合并（XS，首次贡献者） |
| [#6966](https://github.com/agentscope-ai/QwenPaw/issues/6966) | Telegram `/new` 未轮换会话 ID — 上下文无限增长 | **中** — 长期 Telegram 会话用户受影响 | 暂无修复 PR |
| [#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316) | Hub 2.3.0 调用 `/api/agents/backends` — 旧版运行时返回"Agent 'backends' not found" | **中** — Hub/运行时兼容性问题 | 暂无修复 PR |
| [#9327](https://github.com/agentscope-ai/QwenPaw/issues/9327) | 中继节点 WSS 端点在票据 + DPoP 验证通过后返回 HTTP 503 | **中** — 节点注册流程中断 | 暂无修复 PR |

### 🟢 低（UI/外观类）

- [#9331](https://github.com/agentscope-ai/QwenPaw/issues/9331) — 选择记忆写入模型时设置界面闪烁（v2.3.1）
- [#9330](https://github.com/agentscope-ai/QwenPaw/issues/9330) — `quoteResponse` 容器超出消息宽度；缺少 `box-sizing: border-box`
- [#9332](https://github.com/agentscope-ai/QwenPaw/issues/9332) — MCP 页签 UI 按钮不一致；MCP v1.0 控制项表述不清
- [#9314](https://github.com/agentscope-ai/QwenPaw/issues/9314) — SiliconFlow 新 API Key 在连接测试前即被拒绝

---

## 6. 需求提议与路线图信号

| Issue | 需求 | 信号解读 | 近期落地可能性 |
|---|---|---|---|
| [#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323) | 技能目录（1 级元数据）含预算统计、诊断 lint 和按需加载，以降低单轮上下文开销 | **高优先级信号** — 89 个已启用技能每轮注入约 22.6k 字符，超出整个工作空间 prompt 预算。这直接影响了多技能重度用户。 | 高 — 目标明确、范围可控 |
| [#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328) / [#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117) | Responses API 可恢复性（`previous_response_id` + `store`），避免重新发送完整对话历史 | 图像密集型迭代工作流中带宽/成本优化的强烈诉求 | 中 — 需要后端配合，PR #9333 是前置依赖 |
| [#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) | 将 harness 生成的文件隔离到 `.qwenpaw/` 目录 | 对将 QwenPaw 接入已有项目的开发者是 UX 改进 | 中 — 范围清晰 |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | 在聊天中切换执行引擎（Codex、Claude Code） | 重大 UX 扩展；PR 正在积极 review（XXXL） | 高 — 处于活跃开发阶段 |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | 可插拔会话存储提供者 | 支持 SQLite 替代方案；满足企业/隐私用例 | 高 — 处于活跃开发阶段 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | 托管 MLX 引擎 + 运行时自动更新 | 为隐私敏感用户提供 Apple Silicon GPU 支持 | 高 — 处于活跃开发阶段 |
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) | 官方移动端应用（最低 Android） | 社区长期诉求；1 个 👍 | 近期落地可能性低 — 暂无路线图信号 |
| [#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439) | 基于插件的外部记忆系统集成 | 历时 7 个月的需求；反映出对记忆抽象层的诉求 | 中 — 依赖插件架构成熟度 |

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 影响 |
|---|---|---|
| **上下文管理脆弱性** | #9295（3.49M tokens，68 次失败）、#8312（代码密集型会话压缩失效）、#9310（MCP 工具静默丢失） | **高** — 阻断生产部署；侵蚀用户对长时会话功能的信任 |
| **v2.3.1 的 UI/UX 回归** | #9259（输入框文本残留）、#9331（设置页闪烁）、#9330（溢出）、#8817（自 11 月起持续批评） | **中高** — 桌面端用户感受到质量下滑；中文用户对界面样式不统一有抱怨 |
| **Windows 可靠性问题** | #9335（`chats.json` 时序竞争）、#9336（exFAT 兼容性） | **中** — Windows 插件开发者被阻断；跨文件系统支持存在缺口 |
| **Provider 集成缺口** | #9328（缓存命中率 0%）、#9329（回退失效）、#9314（Key 校验误报） | **中** — ChatGPT 订阅用户面临成本/效率问题；SiliconFlow 用户无法保存新 Key |
| **Telegram 会话管理** | #6966（`/new` 未轮换会话 ID，上下文无限增长） | **中** — 长期 Telegram 用户受影响 |

### 使用场景与满意度信号

- **正面**：harness 工具（#9070）和插件系统（#8787）获得认可；托管本地模型功能（#8647–#8649）对隐私敏感用户有强吸引力。
- **中性/受挫**：多技能用户（#9323）正在触及严格的上下文上限；UI/UX 批评者（#8817）认为前端质量未能跟上后端能力增长。
- **跨平台隐患**：macOS exFAT 用户（#9336）、Windows 开发者（#9335）和 Linux/Docker 中继用户（#9327）均报告了 v2.3.1 中与平台相关的回归问题。

---

## 8. 积压关注清单

需要关注其重要性、长期未解决或存在停滞风险的 issue 或 PR：

| 项目 | 存在时长 | 状态 | 风险 |
|---|---|---|---|
| [#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312) — 上下文控制失效 | ~2 个月 | OPEN | **高风险** — 无修复 PR，核心使用场景受阻 |
| [#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439) — 外部记忆系统插件集成 | ~7 个月 | OPEN | **中风险** — 路线图层面尚未定夺 |
| [#6966](https://github.com/agentscope-ai/QwenPaw/issues/6966) — Telegram `/new` 会话 ID 不轮换 | ~4 个月 | CLOSED（无修复 PR 关联） | **有复开风险** — 关闭可能过于仓促 |
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) — 移动端应用诉求 | ~3 个月 | CLOSED（无时间表） | **社区不满风险** |
| [#7871](https://github.com/agentscope-ai/QwenPaw/pull/7871) — 截断绕过修复 | ~3 个月 | OPEN | **有停滞风险** — PR 自 9 月开放至今未合并 |
| [#7926](https://github.com/agentscope-ai/QwenPaw/pull/7926) — `run_tool_batch` 中 governance 绕过 | ~3 个月 | OPEN，Review 中 | **安全敏感** — governance 管道绕过问题亟待解决 |
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) — 模型回退冷却机制 | ~3 个月 | OPEN | **有停滞风险** — 设计方案清晰但未合并 |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) / [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) / [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) — 本地模型三件套 | ~6 周 | OPEN，依赖链 | **高价值但推进迟滞** — 三 PR 依赖链需协调合并 |
| [#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) — Web UI/UX 专项优化 | ~1 个月 | CLOSED（无修复 PR） | **社区摩擦风险** — Issue 被关闭但问题未解决，用户可能复开 |

---

*本日报数据来源：agentscope-ai/QwenPaw GitHub 仓库，数据快照时间 2026-12-18。所有 issue/PR 链接均指向该仓库。*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to translate this English technical report into Simplified Chinese. I need to translate it while:
1. Preserving the Markdown structure exactly
2. Keeping URLs, link targets, code spans, numbers, dates verbatim
3. Keeping project names, repository slugs, usernames, version tags, file paths and API/config identifiers in their original form
4. Using natural technical Chinese, the register of a Chinese developer newsletter

Let me translate section by section:

**Title and Date:**
"ZeroClaw Project Digest — 2026-12-18" → "ZeroClaw 项目摘要 — 2026-12-18"

**Section 1: Today's Overview**
High development velocity → 保持高开发速度
maintains → 保持
high activity → 活跃
distributed across → 分布在
large open backlog → 大量待处理事项
good throughput → 良好的吞吐量
healthy signal → 健康的发展信号
warrant close monitoring → 需要密切关注

Let me translate the whole document:
</think>


# ZeroClaw 项目摘要 — 2026-12-18

## 1. 今日概览

ZeroClaw 过去 24 小时内保持了**极高的开发活跃度**，共更新了 23 个 issue 和 50 个 PR。活动分布在核心运行时重构、多渠道功能和工具链改进等多个领域。今日未发布新版本。8 个 issue 和 9 个 PR 达成关闭状态，表明尽管待处理事项众多，团队仍保持了良好的吞吐量。项目在架构、安全和用户体验等维度均呈现出健康的发展信号，但 CI 和 MCP 工具链中的若干 S1/S2 级 bug 需要密切跟踪。

---

## 2. 版本发布

**今日无新版本**发布。

---

## 3. 项目进展

### 已合并/已关闭的 PR（9 个）

| PR | 作者 | 概要 |
|---|---|---|
| [#13421](https://github.com/zeroclaw-labs/zeroclaw/pull/13421) | tidux | **feat(tools):** 新增 `read_image` 工具，将本地图片置入模型视觉上下文（XL，高风险） |
| [#13455](https://github.com/zeroclaw-labs/zeroclaw/pull/13455) | JordanTheJet | **test(release):** 移除 Stable 工作流构建步骤外的校验和；测试推广串行执行 |
| [#13473](https://github.com/zeroclaw-labs/zeroclaw/pull/13473) | tidux | **refactor(runtime):** 将组合棘轮移至 kernel crate |
| [#13462](https://github.com/zeroclaw-labs/zeroclaw/pull/13462) | tidux | **feat(zerocode):** 添加共享 OIDC token 刷新和恢复处理 |
| [#13380](https://github.com/zeroclaw-labs/zeroclaw/pull/13380) | tidux | **feat(zerocode):** 优化 TUI 界面和响应式布局 |
| [#13277](https://github.com/zeroclaw-labs/zeroclaw/pull/13277) | Audacity88 | **docs(runtime):** 修订会话提示词和消息放置文档 |

### 已关闭的 Issue（8 个）

| Issue | 类型 | 概要 |
|---|---|---|
| [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) | Bug | **已修复** — Gemini 顶层工具参数被静默丢弃（S1） |
| [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) | Bug | **已修复** — 流式 HTTP MCP 传输将通知误读为响应 |
| [#13284](https://github.com/zeroclaw-labs/zeroclaw/issues/13284) | Feature | **已完成** — 渠道插件现在在 HTTP 请求应答时进行轮询 |
| [#13321](https://github.com/zeroclaw-labs/zeroclaw/issues/13321) | Cleanup | 移除未调用的 `SessionStore::insert_for_prompt` 包装器 |
| [#11943](https://github.com/zeroclaw-labs/zeroclaw/issues/11943) | CI | Docker 发布流程现在拒绝非 release-tag 的触发 |
| [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) | Bug | **已修复** — Scoop bucket 不再在重试旧版本时被降级（S2） |
| [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) | Bug | **已修复** — 跨平台构建重试不再拒绝来自成功兄弟目标的归档（S1） |
| [#13248](https://github.com/zeroclaw-labs/zeroclaw/issues/13248) | Bug | 日志写入器落后时，trace 事件不再被静默丢弃（S2） |

---

## 4. 社区热点

### 讨论最多的条目（按评论数排序）

| 条目 | 类型 | 评论数 | 主题 |
|---|---|---|---|
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | Issue | 7 | **Epic Tracker：** 将 `zeroclaw-runtime` 拆分为更小的 crate |
| [#11830](https://github.com/zeroclaw-labs/zeroclaw/issues/11830) | Issue | 3 | 移除 Stable 工作流测试中的完整文件摘要 |
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | Issue | 2 | 在 V4 中切换代理模型并实时更新设置 |
| [#11743](https://github.com/zeroclaw-labs/zeroclaw/issues/11743) | Issue | 2 | 在 Telegram/Slack 流式草稿中显示模型推理过程 |
| [#11839](https://github.com/zeroclaw-labs/zeroclaw/issues/11839) | Issue | 2 | macOS 通用桌面构建接近 180 分钟超时，阻塞发布流程 |

### 分析

**运行时 crate 拆分**（#12697）以 7 条评论占据讨论榜首，表明社区对模块化和更快编译时间的强烈诉求。**实时模型切换**（#13258）反映了用户对零停机配置变更的需求——这对于生产部署至关重要。**Telegram/Slack 推理可见性**（#11743）表明用户希望在 Matrix 渠道之外也能获得同等能力。macOS CI 超时问题（#11839）凸显了随着代码库增长，构建基础设施已成为痛点。

---

## 5. Bug 与稳定性

### 活跃 Bug（按严重程度排序）

| 严重程度 | Issue | 概要 | 状态 |
|---|---|---|---|
| **S1** | [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) | 跨平台构建重试拒绝来自成功兄弟目标的归档 | **已修复** |
| **S1** | [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) | Gemini 工具参数被静默丢弃 | **已修复** |
| **S2** | [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) | MCP 瞬时故障导致代理工具失效，需重启恢复；`/health` 仍显示健康 | 开放 |
| **S2** | [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) | UTF-16LE 日志导致 Markdown 记忆列表解析异常 |
| **S2** | [#13248](https://github.com/zeroclaw-labs/zeroclaw/issues/13248) | 日志队列满时 trace 事件被静默丢弃 | **已修复** |
| **S2** | [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) | 重试旧版本可能降级 Scoop bucket | **已修复** |
| **S2** | [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) | Piper TTS 向错误端点发送 OpenAI 风格请求 |

**重点关注：** Issue #12767 是 **MCP 韧性缺口**——启动时的瞬时 HTTP 429/503 或连接被拒错误会使代理降级，但不会触发健康检查。截至目前尚无修复 PR。

---

## 6. 功能请求与路线图信号

### 高影响力的开放功能

| Issue | 类别 | 概要 | 路线图标签 |
|---|---|---|---|
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | 架构 | 将 `zeroclaw-runtime` 拆分为更小的 crate | Epic Tracker |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | 安全 | 守护进程持有 OIDC 刷新令牌用于设备会话（ADR-017） | 高风险 |
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | 运行时 | 无需重启即可切换代理模型并更新 V4 设置 | v0.9.2 |
| [#11743](https://github.com/zeroclaw-labs/zeroclaw/issues/11743) | 渠道 | 在 Telegram/Slack 草稿中显示模型推理过程 | 功能对齐 |
| [#13413](https://github.com/zeroclaw-labs/zeroclaw/issues/13413) | 用户体验 | 改进 Mission Control 以支持多代理工作流 | 运维体验 |
| [#13415](https://github.com/zeroclaw-labs/zeroclaw/issues/13415) | 用户体验 | 从自然语言生成可编辑的代理人格 | 用户体验 |
| [#13418](https://github.com/zeroclaw-labs/zeroclaw/issues/13418) | 用户体验 | 简化的代理优先 WebUI 工作区 | 用户体验 |
| [#13279](https://github.com/zeroclaw-labs/zeroclaw/pull/13279) | Provider | Gemini 原生工具调用、思考签名、thinking、提示缓存 | XL PR |

### 下版本信号预测（v0.9.2）

实时模型切换 issue（#13258）明确标注目标版本为 **v0.9.2**，强烈暗示该版本将聚焦于**运行时可配置性**和 **Provider 能力提升**。ADR-017 OIDC 工作（#12707）和 `read_image` 工具（#13421）鉴于其完成度，也可能近期合入。

---

## 7. 用户反馈摘要

### 痛点

| 主题 | 证据 | 严重程度 |
|---|---|---|
| **配置变更时会话中断** | 在流式传输期间更改 Research 的模型会返回 `SESSION_BUSY`；守护进程重载会中断其他代理 | 高 |
| **编辑器功能受限** | 提示词编辑器"太小"，复杂提示的"编辑选项有限" | 中 |
| **配置字段截断** | 用户需离开工作流才能查看完整字段说明 | 中 |
| **跨平台构建脆弱性** | 重试某一目标会破坏无关目标；macOS 构建缓慢可能阻塞发布 | 高 |
| **MCP 韧性不足** | 启动时的瞬时故障导致静默降级 | 高 |

### 用例与满意度信号

- **正面：** `sessions_message` 和 `sessions_prompt` 工具（#12259、#12258）实现了复杂的代理间工作流
- **正面：** 每个代理独立的 `auto_recall` 开关（#13318）赋予运维人员细粒度的记忆控制能力
- **正面：** 私有 Web 应用聊天渠道 MVP（#13313）满足了端到端加密需求
- **需求：** 支持同时监控 4 个以上代理的自适应布局

---

## 8. 待处理事项观察

### 需要作者处理的 PR

| PR | 作者 | 风险 | 规模 | 概要 |
|---|---|---|---|---|
| [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) | Audacity88 | 高 | XL | 添加异步 `sessions_message` 投递 |
| [#12258](https://github.com/zeroclaw-labs/zeroclaw/pull/12258) | Audacity88 | 高 | XL | 添加同步 `sessions_prompt` 工具 |
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) | vadelma-agent | 高 | XL | 向可执行文件传递字面量参数，绕过 shell |
| [#13384](https://github.com/zeroclaw-labs/zeroclaw/pull/13384) | 8000cabbage | 高 | L | 使用渠道别名修复 WeChat CLI 登录 |
| [#11589](https://github.com/zeroclaw-labs/zeroclaw/pull/11589) | Audacity88 | 高 | XL | 让运维人员覆盖超限费用额度 |

### 停滞或无响应的条目

| 条目 | 存续时间 | 主题 |
|---|---|---|
| [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) | 21 天 | MCP 启动韧性 — 无修复 PR |
| [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) | 1 天 | Piper TTS 协议不匹配 |

### 需要维护者关注

- **#12767**（MCP 静默故障）：S2 级回归问题，尚无 PR；可靠性关键路径
- **#11839**（macOS 超时）：阻塞发布流程；需要 CI 优化
- **大型 XL PR**（#12259、#12258、#12744）待作者处理，阻塞重要的代理间功能

---

*本摘要基于 2026-12-18 的 GitHub 数据生成，数据来源：zeroclaw-labs/zeroclaw*

</details>

---
*本日报由 [agents-radar](https://github.com/kouweizhu/agents-radar) 自动生成。*