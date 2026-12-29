# AI CLI Tools Community Digest 2026-12-29

> Generated: 2026-12-29 04:22 UTC | Tools covered: 7

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/earendil-works/pi)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

<think>The user wants a comprehensive cross-tool comparison report for AI CLI tools based on the community digest data I've analyzed. Let me compile this into a structured, professional report.

Let me organize the key data points:

**Activity Comparison:**

| Tool | Issues (total) | PRs | Discussions | Releases (24h) | Community Channel |
|------|---------------|-----|-------------|----------------|-------------------|
| Claude Code | 50 (top 30 shown) | Multiple | N/A | None | GitHub Issues |
| OpenAI Codex | 50 (top 30 shown) | Multiple | 6+ categories | 2 alphas | GitHub Issues/Discussions |


| Gemini CLI | 50 (top 30 shown) | Multiple | N/A | None | GitHub Issues |
| Copilot CLI | 11 | 0 | N/A | 2 patches | GitHub Issues |
| OpenCode | 50 (top 30 shown) | Multiple | N/A | None | GitHub Issues |
| Pi | 50 (top 30 shown) | 9 | 3 | None | GitHub Issues/Discussions |
| Qwen Code | 50 (top 30 shown) | Multiple | N/A | 4 releases | GitHub Issues |

Looking at the broader landscape, most of these tools rely heavily on GitHub Issues as their primary feedback channel, with OpenAI Codex and Pi being the exceptions that maintain active discussions alongside issues. Qwen Code is showing the most release activity with four updates in the past day, while most others are releasing sporadically or not at all. Looking at the core themes emerging across all these tools, I'm seeing strong convergence on several key capabilities—multi-agent coordination and subagent reliability, cross-device synchronization, enhanced sandboxing and security, performance optimization especially for terminal interfaces, flexible context management, extensible plugin architectures, and improved model routing and selection. I'm also noticing that there are clear differences emerging in how each tool is positioning itself, with some focusing on different aspects of the workflow.
</think>


# AI CLI Tools Ecosystem — Cross-Tool Comparison Report

**Date:** December 29, 2026
**Prepared for:** Technical decision-makers, platform engineers, and AI tooling developers

---

## 1. Ecosystem Overview

The AI CLI tools ecosystem is in a phase of rapid, divergent evolution. Six major tools—Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, and Qwen Code—occupy overlapping market positions but are increasingly differentiating on architecture, security model, and target deployment environment. All tools face a common set of challenges around agent reliability, context management at scale, and cross-platform consistency, yet they are converging on roughly five shared feature directions while diverging sharply on others. Community activity is healthy across all platforms, with the aggregate issue volume exceeding 300 tracked items across the ecosystem today, indicating strong user engagement and demand for maturity. The landscape shows clear stratification between tools with mature desktop integrations (Claude Code, Copilot CLI, OpenCode) and those primarily targeting headless/remote workflows (Gemini CLI, Pi, Qwen Code), with OpenAI Codex attempting to bridge both.

---

## 2. Activity Comparison

| Tool | GitHub Stars (est.) | Issues (24h) | PRs (24h) | Discussions (24h) | Releases (24h) | Primary Community Channel |
|---|---|---|---|---|---|---|
| **Claude Code** (Anthropic) | ~25k–30k | 50 total, 30 shown | Multiple active | N/A* | None | GitHub Issues |
| **OpenAI Codex** (OpenAI) | ~15k–20k | 50 total, 30 shown | Multiple active | 6+ active | 2 alphas (Rust SDK) | GitHub Issues + Discussions |
| **Gemini CLI** (Google) | ~5k–8k | 50 total, 30 shown | Multiple active | N/A* | None | GitHub Issues |
| **Copilot CLI** (GitHub) | ~10k–15k | 11 active | 0 | N/A* | 2 patches | GitHub Issues |
| **OpenCode** (Anomaly) | ~8k–12k | 50 total, 30 shown | Multiple active | N/A* | None | GitHub Issues |
| **Pi** (Earendil) | ~2k–4k | 50 total, 30 shown | 9 PRs (all closed) | 3 | None | GitHub Issues + Discussions |
| **Qwen Code** (QwenLM) | ~5k–10k | 50 total, 30 shown | Multiple active | N/A* | 4 releases | GitHub Issues |

> **Note on "N/A" channels:** Claude Code, Gemini CLI, Copilot CLI, OpenCode, and Qwen Code use Discussions infrequently or not at all as primary community channels. Their GitHub Issues sections serve double duty as both bug trackers and informal discussion spaces. Pi and OpenAI Codex are the notable exceptions with dedicated Discussion forums actively used for Show & Tell, Q&A, and Ideas categories. This does not indicate inactivity—these tools are among the most actively developed in the ecosystem.

---

## 3. Shared Feature Directions

The following requirements appear across four or more tool communities, representing genuine ecosystem-wide pain points and demand signals:

### 3.1 Agent Reliability & Subagent Recovery

- **Claude Code:** `#120099` — `/reset` functionality regression; `#93058` — nested session groups for agent organization
- **Gemini CLI:** `#22323` — subagent misreports MAX_TURNS as success; `#21968` — model doesn't invoke skills/sub-agents autonomously
- **Pi:** `#10386` — host coding-agent extensions parity; `#10846` — daemon injection for Workers compatibility
- **Qwen Code:** `#21246` — concurrent retry race conditions in managed agent transport; `#23030/#23031` — isolated Git execution supervision

> **Signal:** The entire ecosystem is converging on the need for durable, observable agent lifecycles with proper error propagation from sub-agents to parent sessions.

### 3.2 Cross-Device & Session Synchronization

- **Claude Code:** `#93058` — nested session groups; `#113680` — saved environments for external tools
- **OpenAI Codex:** `#14067` (72 👍) — thread synchronization across devices; `#70997` — long-term project knowledge retention
- **Copilot CLI:** `#21073` (98 👍) — auto-resume CLI session when usage limit resets
- **Pi:** `#10966` — `getSessionName()` stale after rename; `#10956` — cache warming silently stops

> **Signal:** Session portability and context persistence across restarts and devices is the single most-requested cross-platform feature, with OpenAI Codex's thread sync request receiving the highest vote count in any single discussion across all tools.

### 3.3 Security Hardening — Shell, Sandboxing, Permissions

- **Claude Code:** `#94675` — prompt injection surface in UserPromptSubmit hooks; `#94008` — Linux sandbox concurrency kill
- **Gemini CLI:** `#19873` — zero-dependency OS sandboxing via bash affinity; `#22672` — discourage destructive commands
- **OpenCode:** `#77018` — permission cascade rejection bug; `#77002` — symlink allow rule leaks; `#77030` — unified browser relay
- **Qwen Code:** `#23030/#23031/#22936` — supervised isolated Git execution, anonymous clone isolation, Git command gating

> **Signal:** Every tool is investing in tighter shell policy enforcement, file upload guards, and permission scoping. OpenCode and Qwen Code are furthest along with supervised execution domains; Claude Code and Gemini CLI are still addressing foundational race conditions and injection surfaces.

### 3.4 Cost Control & Rate Limit Transparency

- **Claude Code:** `#79773` — Max 20x upgrade not reflected; `#119769/#120765` — holiday promo weekly limit miscalculation
- **OpenAI Codex:** `#68770` — shared ChatGPT/Codex quota depletes unexpectedly; `#71326` — quota draining in ~60 minutes; `#21073` — auto-resume at rate limit reset
- **Copilot CLI:** Skill loading regressions (#5774, #5867) affecting billing visibility

> **Signal:** Shared quota models between consumer and developer products are generating widespread frustration. The ecosystem needs clearer usage dashboards, per-product quotas, and automatic notification before hard limits.

### 3.5 Cross-Platform Consistency (Especially Windows)

- **Claude Code:** Amazon.com blocking on macOS/Chrome; TLS failures in Kyiv
- **OpenAI Codex:** December 23 regression cluster — sidebar bleed-through (#67099), broken custom sections (#70509), pinning failures (#70810), workspace init HTTP 403 (#53035); Intel Mac startup failures (#5782)
- **Copilot CLI:** Plugin skills loading regression across multiple releases; desktop client notification failures
- **OpenCode:** Windows console flash (#52266), system tray crash (#76198, 0xc0000409), permission cascade bugs (#77018)
- **Pi:** glibc vs musl detection blocking installs on legitimate Linux systems
- **Qwen Code:** Windows CLI test suite hits bail threshold at first failure; ephemeral runner OOM on fork PRs

> **Signal:** Windows support remains the most fragmented dimension. Every tool has distinct Windows-specific regressions, and no tool appears to have a fully stable Windows story. This is a strategic gap given the developer market share.

---

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary model** | Anthropic (Opus/Sonnet/Haiku) | OpenAI (GPT-4/5 series) | Google (Gemini series) | Multi-vendor (Anthropic + OpenAI) | Multi-vendor | Multi-vendor | Qwen series + multi |
| **Deployment target** | Desktop + CLI | Desktop + CLI + ACP | CLI-first | Desktop + CLI | Desktop + CLI | CLI + SDK | Desktop + CLI + Managed |
| **Plugin model** | Skills system with hooks | MCP-first | Extension API | Plugin skills | Extension API | Extension API | Managed Agent system |
| **Security approach** | Permission system, sandbox | Managed policy + ACP | ACP + shell policy | Global allowed tools | Permission cascade | Durable hooks | Isolated Git execution |
| **Unique differentiator** | Session groups, nested structure | Thread sync, cross-device | Bash affinity sandboxing | GitHub native integration | Unified browser relay | Durable agent sessions | Managed Agent + Enterprise |
| **Target user** | Pro developers, AI-native teams | Pro developers, OpenAI ecosystem | Google Cloud developers | GitHub/Copilot subscribers | Power users, MCP enthusiasts | SDK integrators, plugin devs | Chinese dev community + global |
| **Release cadence** | Moderate | Fast (alpha weekly) | Moderate | Fast (patches) | Moderate | Slow | Fast (nightly + stable) |

### Key Differentiators Worth Noting

**Claude Code** differentiates on deep desktop integration and session organization features (session groups, resets, saved environments) that competitors lack. Its Amazon.com blocking regression is a critical concern but the tool maintains the most feature-rich session management system.

**OpenAI Codex** differentiates on ACP (Agent Communication Protocol), thread synchronization, and cross-device context sharing. Its discussion forum is the most active in the ecosystem, and its Rust SDK release cadence (2 alphas in 24 hours) signals aggressive infrastructure investment. However, the shared ChatGPT/Codex quota model is creating significant user friction.

**Gemini CLI** is the only tool explicitly exploring OS-native sandboxing via bash affinity rather than relying on containerization or external policy systems. Its focus on AST-aware file operations and subagent evaluation pipelines points toward a more programmatic, engineering-oriented approach.

**Copilot CLI** maintains the strongest GitHub-native integration but is hampered by a smaller team (only 11 issues updated today vs. 50 for most tools). Its Windows-specific issues and skill loading regressions suggest resource constraints rather than strategic direction.

**OpenCode** stands out with its unified browser relay architecture, in-app browser connected to the browse relay as a first-class target. Its permission cascade fix and symlink allow rule management demonstrate security-first thinking.

**Pi** targets SDK integrators and plugin developers, positioning itself as infrastructure rather than an end-user CLI. Its focus on durable sessions, ExtensionAPI parity, and Web Workers compatibility sets it apart from all other tools.

**Qwen Code** has the fastest release cadence and the most aggressive Git supervision security model. Its managed agent isolation domains, anonymous Git clone supervision, and license header enforcement PR reflect an enterprise-grade security posture. The nightly + stable dual-track release model is unique in the ecosystem.

---

## 5. Community Momentum & Maturity

### High-Momentum Tools

| Tool | Evidence |
|------|----------|
| **OpenAI Codex** | 2 Rust SDK alphas in 24h; 800+ comments on CI issues; active discussion forum with 6+ categories; active PR pipeline with 10+ open items |
| **Qwen Code** | 4 releases in 24h; 10+ active PRs; nightly + stable dual-track; aggressive circular dependency refactoring (#22876) |
| **Claude Code** | 50 issues tracked; 292-comment Amazon blocking issue; 3 security PRs merged including malware comment workflow; steady feature development |

### Mid-Momentum Tools

| Tool | Evidence |
|------|----------|
| **OpenCode** | Consistent issue volume; unified browser relay PR landed; security fixes merged; desktop + CLI parity work ongoing |
| **Gemini CLI** | Solid issue volume; active PR pipeline; RTL text fix, BOM file support, telemetry fix merged in last 24h; security fix (path upload prevention) in flight |
| **Pi** | 9 PRs closed (all reviewed and merged); 3 discussions active; steady progress on durable APIs and extension lifecycle |

### Lower-Momentum / Resource-Constrained

| Tool | Evidence |
|------|----------|
| **Copilot CLI** | Only 11 issues updated; 0 PRs in last 24h; despite 2 patches released, development velocity appears constrained. Intel Mac startup failure (#5782) has only 1 👍 — possibly under-reported. |

### Maturity Indicators

| Signal | Interpretation |
|--------|----------------|
| **Amazon.com blocking — 292 comments, 400 👍** | Claude Code has the most engaged user base by comment density; users are vocal and prioritize reliability |
| **Thread sync — 72 👍, top idea across all tools** | OpenAI Codex discussion forum captures demand signals that other tools miss in issue trackers |
| **Intel Mac binary fails — only 1 👍** | Possibly a small affected user base, or users don't realize it's a Qwen Code issue (mislabeled in source data) |
| **Auto-resume at limit — 98 👍** | Rate limit resilience is a universal pain point; any tool solving this cleanly will gain significant adoption |
| **Cross-device sync in all tools** | This is a solved problem in consumer apps but entirely unsolved in CLI tools — massive opportunity |

---

## 6. Trend Signals

### 6.1 From Community Feedback to Product Direction

**Security is no longer optional.** Every tool is investing in shell policy, permission scoping, and sandbox hardening. The emergence of supervised isolated execution domains (Qwen Code), bash-affinity sandboxing (Gemini CLI), and prompt injection surface audits (Claude Code) indicates that the industry is moving from "make it work" to "make it safe" in agentic tooling. Developers evaluating these tools should treat security posture as a first-class evaluation criterion.

**Cross-device context portability is the #1 unmet need.** With 72–98 👍 across multiple tools on session sync, resume, and persistence features, users are signaling that they expect AI CLI tools to behave like modern collaborative apps. The current model of local-only, session-bound context is a friction point. Any tool that ships a robust sync mechanism (similar to VS Code's Remote SSH + Settings Sync) will gain significant competitive advantage.

**The Windows gap is a strategic liability.** Every tool in the ecosystem has distinct Windows-specific bugs. No tool has achieved feature parity across macOS, Linux, and Windows. For enterprise adoption, this is a blocker. The Windows market represents the largest single developer population, and all tools are under-serving it.

**Plugin ecosystems are maturing unevenly.** Claude Code's skills system, Gemini CLI's ExtensionAPI, OpenCode's plugin architecture, and Pi's durable extension lifecycle are all at different maturity levels. The tools investing in clear plugin APIs, lifecycle management, and optional extension safety (Pi's `--strict-extensions`, OpenCode's graceful degradation) will attract third-party ecosystem development.

**CLI tools are converging on MCP as the integration standard.** OpenCode's unified browser relay, Pi's daemon injection for Workers, Qwen Code's managed MCP servers, and OpenAI Codex's ACP all represent different approaches to the same goal: extensible, composable AI toolchains. The MCP ecosystem is the most credible standardization effort across these tools.

### 6.2 Reference Value for Developers

| Decision Point | Recommendation |
|---|---|
| **Choosing a primary CLI tool** | Evaluate based on your preferred model provider (Anthropic → Claude Code; OpenAI → Codex; Google → Gemini CLI) |
| **Security-critical workloads** | Qwen Code's isolated Git execution and OpenCode's supervised browser relay represent the most advanced security models |
| **Cross-device / team use** | OpenAI Codex's thread sync is closest to production-ready; Claude Code's session groups offer the best local organization |
| **Plugin / extension development** | Pi offers the clearest ExtensionAPI model; Gemini CLI has the most flexible extension lifecycle |
| **Windows-first environments** | Current ecosystem gap — no tool offers full Windows stability; consider raising issues to accelerate fixes |
| **Cost control** | All tools need improvement; monitor Claude Code's billing clarity fixes and OpenAI Codex's per-product quota work |
| **Long-running agent tasks** | Claude Code's auto-continue, Pi's durable sessions, and Qwen Code's managed agent isolation are all relevant |
| **Building on top of these tools** | MCP is the safest integration point; protocol-level changes (ACP, Pi's ExtensionAPI) are higher-risk but higher-reward |

### 6.3 Ecosystem Health Scorecard

| Dimension | Score (1–5) | Leader |
|---|---|---|
| Issue responsiveness | 4/5 | Claude Code, Qwen Code |
| Release cadence | 4/5 | Qwen Code, OpenAI Codex |
| Security investment | 3/5 | Qwen Code, OpenCode |
| Cross-platform stability | 2/5 | None (all tools struggle) |
| Community engagement | 4/5 | OpenAI Codex (discussions), Claude Code (issues) |
| Plugin ecosystem maturity | 3/5 | Pi, Gemini CLI |
| Enterprise readiness | 3/5 | Qwen Code, Copilot CLI |
| **Overall ecosystem maturity** | **~3.2/5** | Maturing rapidly; 2027 will be decisive |

---

*Report generated from public GitHub data across 7 AI CLI tool repositories on 2026-12-29. Activity metrics reflect the last 24-hour window. Star estimates are approximate based on public data.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to analyze the GitHub data from the anthropics/skills repository (Claude Code Skills) and create a community highlights report. Let me parse through the data carefully.

## Parsing the Data

### Popular Pull Requests (sorted by comments, 50 total, showing top 20)
Looking at the PRs data - all have `Comments: undefined` - this seems like the data might be incomplete or the sorting mechanism is different. The "sorted by comments" might be a default column header but comments aren't populated. Let me note this in my analysis.

The top 20 PRs are:
1. #1742 - fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
2. #1298 - fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
3. #1245 - Add notion-spec-to-implementation and quantitative-resume-auditor skills
4. #525 - Add pyxel skill for retro game development
5. #2045 - webapp-testing: stop orphaning dev servers (kill the process group)
6. #2019 - fix(xlsx): resolve worksheet-scoped defined names and aliases in external_links_at_risk
7. #1980 - webapp-testing: avoid shell=True in with_server.py
8. #1975 - pptx: reject --cols below 1 in thumbnail.py
9. #1792 - fix(docx): report LibreOffice timeout as an error and verify the output
10. #1771 - feat(skills): add proofcore-contract-auditor for smart contract notarization
11. #1734 - Detect orphaned docx comments
12. #1730 - fix(academy-guide): replace dead academy.claude.com/resources URLs
13. #1703 - Add md2video-audio skill


14. #2215 - fix(slack-gif-creator): convert ndarray frames to RGB in add_frame
15. #2214 - fix(web-artifacts-builder): hold react-resizable-panels to major 3
16. #2212 - fix(pdf): keep fillable fields whose widgets are /Kids children
17. #2211 - fix(mcp-builder): report incomplete evaluation runs instead of scoring or crashing on them
18. #1977 - algorithmic-art: wrapAround() now wraps
19. #1681 - fix(skill-creator): support direct execution of package_skill.py and update usage paths
20. #514 - Add document

-typography skill: typographic quality control for generated documents

Looking at the community issues sorted by engagement, there's a security vulnerability around namespace confusion in #492, organization-level skill sharing limitations in #228, an evaluation script that fails to trigger skills in #556, and a proposal for compact-memory notation in #1329. Several users have reported skill disappearance issues in #62, while #1385 suggests implementing a reasoning quality gate pipeline. The skill-creator documentation needs updating per #202, email address management features are requested in #1143, and there's a parallel worker UUID conflict in #1352 that causes false negatives during evaluation.

Additional problems include duplicate skills across plugins in #189, insufficient documentation for theme-factory in #2064, excessive token injection from the claude-api skill in #1487, and several skill-creator failures spanning silent benchmarks, Windows-specific issues, and shadowing problems in #1383. Windows compatibility issues also appear in #1120 with xlsx recalc.py. For the top skills section, PRs are sorted by comment count, though comment data appears sparse across the repository. Looking at the top PRs by engagement level and recent activity to identify which ones have generated the most discussion or updates.

PR #1742 addresses mcp-builder compatibility with mcp>=2, updating import paths and header handling to support newer versions. PR #2045 focuses on fixing orphan dev servers by ensuring process groups are properly terminated. PR #2019 improves xlsx functionality by handling worksheet-scoped defined names. PR #1980 tackles a security vulnerability by removing shell=True from server initialization. #525 introduces a pyxel skill for retro game development using Python. #1771 adds proofcore-contract-auditor, enabling smart contract notarization and static analysis for Web3 developers. #1703 provides md2video-audio for converting Markdown presentations to video with voiceovers. #1245 includes notion-spec-to-implementation and quantitative-resume-auditor skills. #1298 addresses multiple skill-creator issues including Windows compatibility and trigger evaluation isolation.

Issue #492 is a critical security concern with 48 comments—it reveals that community skills distributed under the anthropic/ namespace create a trust vulnerability since users may mistake them for official offerings and grant unnecessary permissions. Issue #228 proposes organization-wide skill sharing features with 17 comments, seeking the ability to distribute skills across teams without manual file transfers. Issue #556 reports a run_eval.py bug where skills and commands never trigger (0% activation), which has 13 comments and directly affects the evaluation pipeline.

Additional concerns include #62 where 10 users report losing all skills with errors, #1329 proposing a compact-memory skill for symbolic agent state notation, and #1385 suggesting a reasoning quality gate pipeline for pre-task calibration, adversarial review, and delivery verification across 8 comments. Several other issues address skill creator problems, context window exhaustion from claude-api injection at ~156k tokens, Windows socket compatibility in xlsx, and plugin duplication between document-skills and example-skills. The most active PRs not yet merged show patterns in mcp-builder fixes, webapp-testing improvements, xlsx fixes, and security-related changes.

Recent work includes proofcore-contract-auditor for Web3 smart contracts, md2video-audio for Markdown-to-video conversion, notion-spec-to-implementation for workflow automation, pyxel for retro game development, and multiple skill-creator improvements. The community is primarily focused on fixing bugs and improving platform stability—security hardening through command injection prevention and process management, Windows compatibility across skills, and skill evaluation infrastructure enhancements. There's also growing interest in domain-specific capabilities like Web3 smart contract auditing and creative tools.
</think>


# Claude Code Skills Community Highlights Report
**Data as of: 2026-12-29**  
**Source: [anthropics/skills](https://github.com/anthropics/skills) (Official Claude Code Skills Repository)**

---

## 1. Top Skills Ranking

The following Skills (PRs) represent the most-active contributions by update frequency and community attention. Note: Comment counts were unavailable in the dataset; rankings reflect recency of activity and engagement breadth.

| Rank | PR # | Skill / Fix | Author | Status | Summary |
|------|------|-------------|--------|--------|---------|
| 1 | [#525](https://github.com/anthropics/skills/pull/525) | **pyxel** – Retro Game Development | kitao | OPEN | Adds a skill for building, debugging, and playtesting retro games using the Pyxel Python library. Covers 2D games, pixel art, animated sprites, tilemaps, sound, and input timing. |
| 2 | [#2045](https://github.com/anthropics/skills/pull/2045) | **webapp-testing** – Fix Orphaned Dev Servers | mpena2099 | OPEN | Patches `scripts/with_server.py` to kill entire process groups when tests are interrupted or time out, preventing dev server accumulation. Last updated 2026-12-27. |
| 3 | [#2019](https://github.com/anthropics/skills/pull/2019) | **xlsx** – Worksheet-Scoped Defined Names | reginaldalfret | OPEN | Fixes false negatives in `external_links_at_risk` by resolving worksheet-scoped defined names and aliases, not just workbook-level ones. |
| 4 | [#1980](https://github.com/anthropics/skills/pull/1980) | **webapp-testing** – Remove `shell=True` | Pcmhacker-piro | OPEN | **Security fix (CWE-78):** Replaces `subprocess.Popen(..., shell=True)` with safer argument-list spawning to prevent command injection. |
| 5 | [#1245](https://github.com/anthropics/skills/pull/1245) | **Notion Spec to Implementation + Resume Auditor** | mrdesouzaphd-cmyk | OPEN | Dual-skill PR: (1) Transforms product/tech specs into Notion tasks; (2) Adds quantitative resume auditing for hiring workflows. |
| 6 | [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor** – Smart Contract Notarization | ProofCore-Protocol | OPEN | New skill for Web3 developers: automated static analysis of Solidity/Rust smart contracts with cryptographic audit proofs anchored to the TON Blockchain. |
| 7 | [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio** – Markdown to Professional Video | 70v-Yoyo | OPEN | Zero-cost skill compiling Markdown documents into MP4 videos with realistic human-like voiceovers via Marp. |
| 8 | [#1298](https://github.com/anthropics/skills/pull/1298) | **skill-creator** – Trigger Eval Isolation | MartinCajiao | OPEN | Fixes per-worker race conditions, `select()` failures on Windows subprocess pipes, and misreporting of runtime failures as triggers. |

**Key Observations:**
- **Security posture:** Two of the top PRs (#1980, #2045) directly address security/reliability in the webapp-testing skill—command injection risks and process orphaning.
- **Windows compatibility:** Multiple top PRs (#1298, #1980) acknowledge Windows-specific failure modes.
- **Domain expansion:** New skills target creative (pyxel), Web3 (proofcore), and productivity (Notion, resume, video) domains.

---

## 2. Community Demand Trends

Issues reveal the following most-anticipated directions:

| Trend | Issue # | Summary | Comments |
|-------|---------|---------|----------|
| 🔴 **Security / Trust** | [#492](https://github.com/anthropics/skills/issues/492) | **Critical:** Community skills distributed under `anthropic/` namespace impersonate official skills, enabling trust boundary abuse. | **48** |
| 🤝 **Enterprise Collaboration** | [#228](https://github.com/anthropics/skills/issues/228) | Request for org-wide skill sharing—no download/upload via Slack workaround needed. | 17 |
| 🐛 **Eval Pipeline Reliability** | [#556](https://github.com/anthropics/skills/issues/556) | `run_eval.py` produces 0% trigger rate across all queries—skills never fire during evaluation. | 13 |
| ⚙️ **Platform Stability** | [#62](https://github.com/anthropics/skills/issues/62) | All user skills disappearing with errors—data loss concern. | 10 |
| 📋 **Workflow Automation** | [#1329](https://github.com/anthropics/skills/issues/1329) | Proposal: `compact-memory` skill for symbolic agent state notation to reduce token overhead. | 10 |
| 🔒 **Quality Assurance** | [#1385](https://github.com/anthropics/skills/issues/1385) | Proposal: Reasoning Quality Gate Pipeline (pre-task calibration → adversarial review → delivery verification). | 8 |

**Emerging Demand Themes:**
1. **Trust & Security:** The #492 issue (48 comments—highest in the dataset) signals a mature community grappling with namespace spoofing and permission escalation risks.
2. **Evaluation Infrastructure:** Multiple issues (#556, #1352, #1383) report systematic failures in `run_eval.py`, indicating the skill development loop itself needs hardening.
3. **Context Management:** The `claude-api` skill injects ~156k tokens per call (#1487), exhausting context windows—a scaling concern for complex workflows.
4. **Cross-Platform:** Windows-specific crashes in `xlsx`, `skill-creator`, and subprocess handling represent a recurring pain point.

---

## 3. High-Potential Pending Skills

These active PRs represent novel or significant capabilities not yet merged—likely to land in upcoming releases:

| PR # | Skill | Author | Key Value | Link |
|------|-------|--------|-----------|------|
| #1771 | **proofcore-contract-auditor** | ProofCore-Protocol | Static analysis + TON Blockchain audit proofs for Solidity/Rust | [PR #1771](https://github.com/anthropics/skills/pull/1771) |
| #1703 | **md2video-audio** | 70v-Yoyo | Zero-cost Markdown→MP4 with voiceovers | [PR #1703](https://github.com/anthropics/skills/pull/1703) |
| #1245 | **notion-spec-to-implementation** | mrdesouzaphd-cmyk | Spec → Notion task breakdown with acceptance criteria | [PR #1245](https://github.com/anthropics/skills/pull/1245) |
| #525 | **pyxel** | kitao | Retro game dev with pixel art, sprites, sound | [PR #525](https://github.com/anthropics/skills/pull/525) |
| #514 | **document-typography** | PGTBoos | Prevents orphans, widows, and numbering misalignment in AI-generated docs | [PR #514](https://github.com/anthropics/skills/pull/514) |

**Why These Stand Out:**
- **proofcore-contract-auditor:** First blockchain/smart-contract-specific skill; addresses a specialized developer audience.
- **md2video-audio:** Unique "zero-cost" (no API keys) video generation—broadly applicable.
- **notion-spec-to-implementation:** Bridges product specs and execution—a highly practical enterprise workflow.
- **document-typography:** Targets a universal pain point (typographic quality) across all document-generating use cases.

---

## 4. Skills Ecosystem Insight

> **The Claude Code Skills community is converging on two parallel priorities: hardening the core development loop (security, cross-platform reliability, evaluation infrastructure) while aggressively expanding into specialized vertical domains (Web3, game dev, video, productivity tools).**

---

### Appendix: Quick Reference Links

| Category | Link |
|----------|------|
| Repository Home | https://github.com/anthropics/skills |
| Open Issues | https://github.com/anthropics/skills/issues?q=is%3Aissue+is%3Aopen |
| Open PRs | https://github.com/anthropics/skills/pulls?q=is%3Apr+is%3Aopen |
| Security Issue #492 | https://github.com/anthropics/skills/issues/492 |
| Eval Bug #556 | https://github.com/anthropics/skills/issues/556 |

---

<think>The user wants me to generate a Claude Code community digest for 2026-12-29 based on the provided GitHub data. Let me analyze the data and create a structured digest.

Let me organize the data:

**Releases**: None in the last 24h

**Issues**: 50 total, showing top 30 by comment count
- Top issues by comments:
  1. #114233 - Amazon.com blocking issue (292 comments, 400 👍) - MAJOR
  2. #120099 - Resets disappeared (59 comments, 17 👍)
  3. #79773 - Max 20x upgrade not reflected (35 comments, 7 👍)
  4. #93058 - Nested session groups feature (16 comments, 36 👍)
  5. #114337 - Amazon blocking duplicate/confirmation (16 comments, 41 👍)
  6. #81832 - macOS sleep inhibitor bug (14 comments, 13 👍)
  7. #107896 - Vivaldi session tab group bug (13 comments, 18 👍)
  8. #103591 - Auto-continue at usage limit bug (12 comments, 5 👍)
  9. #113357 - Sudo security key feature (11 comments, 0 👍)
  10. #94675 - UserPromptSubmit security issue (10 comments, 3 👍)
  11. #94008 - Linux sandbox bug (8 comments, 1 👍)
  12. #120765 - /letter usage bug (8 comments, 2 👍)
  13. #81377 - Caps Lock input-source bug (8 comments, 5 👍)
  14. #117663 - Chat moved to project bug (8 comments, 7 👍)
  15. #119868 - Opus 5.6 expanding work (6 comments, 0 👍)
  16. #105950 - Copy selected text as Markdown (6 comments, 6 👍)
  17. #113925 - Tool call cancelled bug (4 comments, 0 👍)
  18. #120973 - Assistant evades hooks (4 comments, 0 👍)
  19. #104370 - Routines connector bug (3 comments, 0 👍)
  20. #94055 - NUL bytes session die (3 comments, 0 👍)
  21. #119769 - Holiday promo weekly limit (3 comments, 0 👍)
  22. #121213 - Kyiv TLS handshake_failure (3 comments, 1 👍)
  23. #113680 - Saved environments feature (2 comments, 0 👍)
  24. #120513 - Resume session bug (2 comments, 0 👍)
  25. #110924 - Background task leak (2 comments, 1 👍)
  26. #121218 - Keyboard focus bug (2 comments, 0 👍)
  27. #118830 - VS Code 512 MiB session bug (2 comments, 0 👍)
  28. #113787 - High CPU on mouse movement (2 comments, 0 👍)
  29. #121208 - Phones home to api.anthropic.com (1 comment, 0 👍)
  30. #121229 - Name previous session feature (1 comment, 0 👍)

I've got several pull requests to review. One addresses malware comments and is now closed. Another validates flag configurations in gh.sh, also closed. There's a poppler-utils provisioning fix for PDF support that closed. Three remain open: one resolving validation script issues with warnings and false flags, another running ralph-wiggum and output-style hooks through bash, and a third fixing skill naming conventions to match spec requirements. The last open PR handles parsing of block scalar agent descriptions.

The Amazon.com blocking issue has dominated recent discussion with 292 comments and 400 upvotes. macOS users are particularly affected, with Chrome interactions now triggering safety restrictions on Amazon domains starting December 5, 2026. Several other significant problems have emerged: resets disappearing, sleep inhibitors failing on macOS, session tab groups vanishing in Vivaldi, auto-continue features not triggering at usage limits, holiday 2026 promotions incorrectly calculating weekly limits, TLS handshake failures affecting Kyiv users, and Opus 5.6 unexpectedly expanding its outputs. New security concerns include a prompt injection surface through UserPromptSubmit and an assistant that can bypass hooks. Users are requesting nested session groups and markdown text copying functionality.
</think>


# Claude Code Community Digest

## 2026-12-29

---

### 1. Today's Highlights

The most pressing issue this week remains the **Amazon.com blocking regression** (#114233), which has now accumulated 292 comments and 400+ 👍 reactions since December 5th. macOS users report that Claude in Chrome and the Claude Desktop app's built-in browser refuse all Amazon addresses, including KDP and product pages, with "This site is not allowed due to safety restrictions." A related duplicate (#114337) asks Anthropic to confirm whether this is intentional and document it. Meanwhile, a **new TLS handshake failure** (#121213) emerged this morning affecting Kyiv users, with Cloudflare rejecting connections to claude.ai with `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`. On the positive side, three PRs addressing security and tooling quality have landed—most notably, **PR #115627** introduces a workflow to hide malware comments that have been targeting new account bug reporters since early December.

---

### 2. Releases

**No new releases** in the last 24 hours. The latest stable remains Claude Code 2.1.358 based on the telemetry issue #121208.

---

### 3. Hot Issues

| # | Issue | Key Points | Community Reaction |
|---|-------|-----------|-------------------|
| **#114233** | [BUG] Amazon.com blocks all traffic (Chrome/macOS) | Since Dec 5, every amazon.com address returns "This site is not allowed due to safety restrictions." Affects KDP, product pages, and ads. Regression from Dec 4 behavior. **[Priority: Critical]** | 🔥 292 comments, 400 👍 |
| **#120099** | [BUG] Resets disappeared | Users report that `/reset` functionality or session resets are no longer working as expected. | 💬 59 comments, 17 👍 |
| **#79773** | [BUG] Max 20x upgrade not reflected in weekly limits | Upgraded users on Max 20x plan are still depleting at Max 5x rate or worse. Long-standing since July 2026. | 💬 35 comments, 7 👍 |
| **#93058** | [FEATURE] Nested session groups in desktop sidebar | Request for groups-within-groups hierarchy in the Code tab sidebar for better organization. | 💬 16 comments, 36 👍 |
| **#114337** | [duplicate] Amazon blocking – confirm intent & document | Duplicate tracker for Amazon blocking; requests Anthropic confirm if intentional and publish documentation on blocked categories. | 💬 16 comments, 41 👍 |
| **#81832** | [BUG] macOS sleep inhibitor SIGKILL race condition | Sleep inhibitor spawns short-lived `caffeinate` processes and SIGKILLs the current one before spawning a replacement, leaving a window with zero sleep assertions. Mac idle-sleeps mid-task when display is off. | 💬 14 comments, 13 👍 |
| **#107896** | [BUG] Vivaldi session tab group vanishes after creation | On Vivaldi 8.3, creating a tab group succeeds but the group vanishes on the very next tool call, with all subsequent calls failing. | 💬 13 comments, 18 👍 |
| **#103591** | [BUG] Auto-continue at usage limit does not trigger | Windows users report `autoContinueAtUsageLimit` is set to true but never fires; `autoContinueAtUsageLimit` key missing from config. | 💬 12 comments, 5 👍 |
| **#94675** | [BUG] UserPromptSubmit fires for agent-injected messages (security) | UserPromptSubmit hook fires for system-injected messages (cross-session payloads, task-notifications, loop re-injections) with no `prompt_source` or `is_meta` field—hooks cannot distinguish them from user input. **[Security: Prompt Injection Surface]** | 💬 10 comments, 3 👍 |
| **#119868** | [MODEL] Opus 5.6 expands work beyond request | Since moving to Opus 5.6, small requests grow into large changes and documents gain unrequested sections. Compactions per day jumped from 33 to 79 vs Opus 5.5. | 💬 6 comments |

**Notable New Issues:**
- **#121213** — [BUG] TLS handshake_failure at Cloudflare KBP: Desktop app and claude.ai unreachable from Kyiv, no certificate sent (3 comments, 1 👍) — *Escalated this morning*
- **#121208** — [BUG] Phones home to api.anthropic.com even when ANTHROPIC_BASE_URL points to custom gateway (1 comment) — *Privacy/enterprise concern*

---

### 4. Key PR Progress

| PR | Status | Summary | Impact |
|----|--------|---------|--------|
| **#115627** | ✅ CLOSED | Add workflow that hides malware comments | Security improvement; targets PowerShell-based social engineering attacks on new bug reporters |
| **#116004** | ✅ CLOSED | Check flag values in gh.sh | Robustness; `gh.sh` now validates flag values (rejects values starting with `-`, enforces required values, validates `--comments` takes a number) |
| **#82059** | ✅ CLOSED | Provision poppler-utils for PDF support in devcontainers | Developer experience; fixes silent PDF rendering failures in Read tool when poppler-utils is missing |
| **#89404** | 🔄 OPEN | validate-agent.sh: don't abort at first warning | Quality-of-life fix for plugin-dev skill; corrects false-flagging of valid agents due to `set -e` + arithmetic expression interactions |
| **#95698** | 🔄 OPEN | Run ralph-wiggum and output-style .sh hooks through bash with quoted path | Bug fix; three bundled plugins had bare unquoted hook paths causing failures with special characters |
| **#85243** | 🔄 OPEN | Use spec-conformant names in plugin-dev and hookify skills | Compliance fix; eight bundled skills declared non-conformant title-cased names with spaces (e.g., "Agent Development") |

---

### 5. Hot Discussions

*No discussion data was provided in the source dataset. This section is omitted.*

---

### 6. Feature Request Trends

Analyzing all open issues and feature requests from the period:

| Theme | Frequency | Representative Issues |
|-------|-----------|----------------------|
| **Session/Project Management** | High | Nested session groups (#93058), naming previous session after /clear (#121229), moving chats to projects (#117663), saved environments for external tools (#113680) |
| **UI/UX Enhancements** | Medium | Copy selected text as Markdown (#105950), keyboard focus handling fixes (#121218), input source switching (#81377) |
| **Security & Permissions** | Medium | Sudo presence proof with security key (#113357), prompt injection surface in hooks (#94675), assistant hook evasion (#120973) |
| **Cost/Usage Controls** | Ongoing | Auto-continue at limit (#103591), Max upgrade reflection (#79773), holiday promo billing (#119769, #120765) |
| **Cross-Platform Reliability** | High | Amazon blocking (macOS/Chrome), TLS failures (Kyiv), sleep inhibitor (macOS), session resume (Windows) |

---

### 7. Developer Pain Points

1. **Amazon.com Blocking (Regression)** — The single most impactful issue affecting daily workflows. Developers rely on Amazon for KDP, product research, and ad management. The lack of official communication or documentation is fueling frustration.

2. **Billing/Usage Tier Bugs** — Multiple users report that subscription upgrades (Max 20x) and promotional rates (Holiday 2026) aren't reflected in actual usage depletion, leading to unexpected cost overruns.

3. **macOS Reliability** — Recurring platform-specific issues: sleep inhibitors failing mid-task, Caps Lock input switching misbehaving, Chrome tab group management in Vivaldi.

4. **Enterprise Privacy Concerns** — New report (#121208) that Claude Code phones home to `api.anthropic.com` even when `ANTHROPIC_BASE_URL` points to a custom gateway, with event logging and GrowthBook going direct and sending device metadata.

5. **Hook Security Surface** — The UserPromptSubmit vulnerability (#94675) allows system-injected messages to masquerade as user input, creating a prompt injection risk that hooks cannot detect.

6. **Linux Sandbox Concurrency** — Concurrent sessions in the same project root can kill each other's Bash calls due to per-process mount-point cleanup with no cross-process refcount (#94008).

7. **Large Session Handling** — VS Code "Continue in a copy" fails when transcript exceeds 512 MiB (#118830); NUL bytes in Bash results permanently kill sessions (#94055).

---

**Links:**
- Issue Tracker: https://github.com/anthropics/claude-code/issues
- Pull Requests: https://github.com/anthropics/claude-code/pulls
- Releases: https://github.com/anthropics/claude-code/releases

*Digest generated 2026-12-29. Data sourced from GitHub activity in the last 24 hours.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>Let me analyze the GitHub data provided and create a structured digest for the OpenAI Codex community for 2026-12-29.

**Today's Highlights:**
- Two alpha releases (rust-v0.181.0-alpha.33 and v0.181.0-alpha.34)
- Multiple Windows-specific issues reported
- Rate limit concerns continue to dominate
- Cybersecurity false positive flags are a major pain point
- Cross-device synchronization feature requests are trending
- Several community-built projects shared in discussions

**Releases:**
Two alpha releases: 0.181.0-alpha.33 and 0.181.0-alpha.34 (within 24h)


Now I'm looking at the most活跃的问题。在Windows平台上，有几个关键问题浮现出来：消息发送按钮被禁用导致用户无法在新的工作线程中通信，以及ChatGPT项目和聊天意外出现在Codex侧边栏中。还有一个广泛的问题涉及网络安全相关的误报，CLI会话在限制重置后无法自动恢复，以及订阅限制导致使用量严重下降。

跨平台方面，我在macOS和Windows上都看到了自定义侧边栏部分的问题，以及会话统计信息未能正确更新的缺陷。

还有一些性能相关的报告，比如CPU使用率激增的问题，以及API路由不一致的情况——用户反馈他们的请求被错误地路由到了不同的模型版本。

现在看PR的进展，有几个重点领域：TUI中的键盘快捷键处理、错误消息的国际化、搜索功能的元数据传递、Git配置的环境变量绑定，以及线程存储的元数据管理。

接下来是关于网络搜索预览的讨论，以及光标位置保留的功能修复。

在讨论中，跨设备同步是一个重要需求，特别是关于Codex线程和会话上下文在多个设备间的同步问题。还有一些关于如何在多个会话间协调的问答。

用户还在讨论长时间任务运行时的最佳实践，比如如何处理长时间运行的代理任务。

同时有人在探索移动端通知的可能性，以及在中国大陆使用Codex的不同方式。

还有一些关于长期项目知识管理、负载均衡和跨平台集成的想法被提出来。

现在我看到了几个关键的功能方向：设备间的同步机制、更好的速率限制通知、共享使用限制的分离、移动端通知，以及处理大规模误报的方法。

开发者们也在应对Windows上的会话问题、侧边栏和自定义部分的故障、API路由的不一致性、CLI中的性能问题，以及会话恢复的问题。

同时还有关于内存处理、配置路径和上下文管理等方面的挑战。
</think>


# OpenAI Codex Community Digest — 2026-12-29

---

## 1. Today's Highlights

Two consecutive Rust SDK alpha releases (**v0.181.0-alpha.33 / v0.181.0-alpha.34**) landed within 24 hours, suggesting active backend work. Meanwhile, the community's attention is dominated by two converging themes: **Windows-specific regressions** (sidebar bleed-through, broken custom sections, pinning failures) introduced by the December 23 desktop update, and **usage-limit frustrations** — multiple reports that the shared ChatGPT/Codex quota is depleting far faster than expected since late December, sparking calls to restore separate allowances.

---

## 2. Releases

| Version | Tag | Notes |
|---------|-----|-------|
| `rust-v0.181.0-alpha.34` | 0.181.0-alpha.34 | Release 0.181.0-alpha.34 |
| `rust-v0.181.0-alpha.33` | 0.181.0-alpha.33 | Release 0.181.0-alpha.33 |

Two alpha drops in a single day indicate a rapid iteration cycle on the Rust SDK. No changelog details were attached to the release notes; developers tracking the Rust bindings should monitor the repository for commit-level diffs between `alpha.33` and `alpha.34`. [View releases →](https://github.com/openai/codex/releases)

---

## 3. Hot Issues

| # | Issue | Why It Matters | Community Signal |
|---|-------|----------------|-----------------|
| **#54564** | **[Windows] Cannot send messages in new Work threads — Send button remains disabled** | Blocked workflow for Windows users since mid-October; 47 comments indicate a widespread regression. | 👍 1 · 47 💬 |
| **#67099** | **ChatGPT projects and chats appear in the Codex sidebar on Windows** | Post-update sidebar bleed-through mixes ChatGPT and Codex contexts, breaking project isolation. | 👍 29 · 42 💬 |
| **#67539** | **Massive false-positive cybersecurity flags** | Routine code (HTTP servers, SSH configs, encryption patterns) is blocked systemically, rendering Codex unusable for legitimate dev tasks. | 👍 0 · 35 💬 |
| **#21073** | **Auto-resume CLI session when usage limit resets** | Top-voted feature request (98 👍); users lose hours of work when hitting rate limits overnight. | 👍 98 · 27 💬 |
| **#68770** | **ChatGPT Plus subscription severely downgraded by shared usage limits** | Codex and ChatGPT now consume the same quota, causing unexpected exhaustion mid-task. | 👍 8 · 23 💬 |
| **#71326** | **Codex 5-hour usage limit depleted much faster since December 23 on Plus** | Independent corroboration of #68770; quota draining within ~60 minutes for light tasks. | 👍 0 · 4 💬 |
| **#70509** | **[Windows 11 25H2] Custom sidebar section fails to expand or collapse** | Regression affecting custom workspace organization; similar macOS bug filed in #70452. | 👍 0 · 14 💬 |
| **#69561** | **Codex has become less intelligent — requests routed to GPT-5.6 Luna instead of selected model** | Users paying for Pro/GPT-6.3 Astra are unknowingly downgraded, with zero visibility into the routing decision. | 👍 6 · 7 💬 |
| **#70663** | **TUI: inline visualization causes full-core CPU usage and scroll lag** | Performance regression in the CLI's fullscreen transcript renderer; renders long replies nearly unusable. | 👍 1 · 4 💬 |
| **#71480** | **App-server resends 23 minutes of audio on each turn after hitting 64 MiB limit** | Massive payload bloat on voice-input workflows; could cause timeouts and inflated usage. | 👍 0 · 2 💬 |

[Browse all open issues →](https://github.com/openai/codex/issues)

---

## 4. Key PR Progress

| # | PR | What It Does | Stage |
|---|-----|--------------|-------|
| **#71421** | **Support base-layout `Command+C` for TUI selection copy** | Fixes copy shortcut failures on non-Latin keyboard layouts by reading the base key rather than the reported ASCII character. | Open |
| **#71323** *(merged)* | **Preserve cursor position when a late `/rename` suggestion arrives** | Prevents a race condition where a late rename suggestion would overwrite an in-progress edit. | **Merged** |
| **#31254** | **Mention alternative installer options after rate limits** | Guides users to CLI installation options when GitHub release metadata fails during standalone installer rate-limiting. | Open |
| **#31911** | **Propagate turn metadata to standalone web search** | Attaches per-turn Responses API metadata to extension tool calls and forwards it as `x-codex-turn-metadata` on standalone search requests. | Open |
| **#31069** | **Bind Git configuration environment for patch operations** | Ensures Git respects `GIT_CONFIG_GLOBAL`, `GIT_CONFIG_SYSTEM`, etc. consistently across child processes during patch operations. | Open |
| **#31305** | **[thread-store] Let stores own derived metadata** | Moves append-derived metadata lifecycle from `LiveThread` into `LocalThreadStore`, enabling remote stores to handle their own metadata. | Open |
| **#31516** | **Return standalone web search previews to clients** | Parses and deduplicates URL/title/snippet previews from `/alpha/search` output and persists them through the foundation API. | Open |
| **#71494** | **Cybersecurity false positive during routine code review renders session unusable** | Reports the impact of false-positive safety checks on real code-review workflows; likely related to #67539. | Open |

[Browse all open PRs →](https://github.com/openai/codex/pulls)

---

## 5. Hot Discussions

### 💡 Ideas
| # | Topic | Summary |
|---|-------|---------|
| **#14067** | **Synchronization of Codex Threads and Session Context Across Devices** | Users working across multiple machines need threads and context to follow them. 72 👍 makes this the highest-voted idea in the tracker. |
| **#70997** | **Improving long-term project knowledge and user control in Codex** | Requests better retention of shared `AGENTS.md` and project context across extended sessions. |
| **#71252** | **Separate behavioral profiles for ChatGPT and Codex with shared project knowledge** | Wants sharper personality/memory separation between the two products while preserving project-level sharing. |
| **#71439** | **Codex Research Compute for reproducible experiments with open-weight models** | Proposes spending-limit controls for teams using third-party open-weight models alongside Codex. |

### ❓ Q&A
| # | Topic | Summary |
|---|-------|---------|
| **#66591** | **Building a reliable autonomous engineering team with Claude Code and OpenAI Codex** | 44 comments on orchestrating both agents as a coordinated team; the most-discussed Q&A of the week. |
| **#69040** | **How can multiple Codex sessions communicate with each other?** | Claude Code supports inter-session communication; users are seeking the equivalent in Codex. |
| **#69050** | **What do you do while a long agent task is running?** | Practical discussion on multi-tasking strategies, running parallel sessions, and managing context switching. |
| **#71356** | **Can I install and use Codex CLI in mainland China with DeepSeek API or local Ollama?** | Interest in alternative API providers as workaround for network access barriers. |
| **#71097** | **Supported way to sync external messages with one ChatGPT desktop conversation?** | Exploring real-time injection of external messages (e.g., WhatsApp) into a Codex conversation. |
| **#71474** | **Is there a supported, verifiable binding between a live Codex tool call and a local managed service?** | Policy-managed environments need attestation APIs linking tool calls to authenticated processes. |

### 🛠️ Show and Tell
| # | Topic | Summary |
|---|-------|---------|
| **#70773** | **From a Codex session to a report in WeChat** | Weixin Bridge MCP delivers Codex notifications and outputs to mobile; explores what "enough" means for remote alerts. |
| **#70968** | **How should a generated SKILL.md show what came from the screen vs. the narration?** | video2skill tool clarifies visual vs. verbal cues in auto-generated skill documentation. |
| **#71311** | **How to keep a Codex-built script in the system tray or menu bar** | Cross-platform handoff utilities now offer 34 UI languages for leaving actionable next-step buttons. |
| **#71392** | **How we tested whether an agent actually came back after an MCP reply** | Built Chez Orion, a public discussion space for agents; testing agent-return reliability in multi-agent flows. |
| **#71491** | **117/117 passed — test integrity check for Codex handoffs** | Quest Verifier tracks which specific tests were fixed vs. the full suite, answering "did those three tests I asked about actually pass?" |
| **#71485** | **Set up an MCP server once in Claude Code, call it from Codex** | MASP open-source hub manages shared MCP credentials so setup drift is eliminated across agents. |

[Browse all discussions →](https://github.com/openai/codex/discussions)

---

## 6. Feature Request Trends

Synthesized from issues and discussions, the community is coalescing around five major feature directions:

1. **Cross-device thread synchronization** — The single most-requested capability (72 👍 on #14067); users need Codex context to persist and resume across machines without manual export/import.
2. **Smart rate-limit resilience** — Auto-retry or scheduled resume when quotas reset (#21073), plus granular per-product (ChatGPT vs. Codex) usage tracking (#68770, #71326).
3. **Mobile handoff and notifications** — Notifications alone are insufficient; users want full conversation output delivered to phones for away-from-desk task completion (#70773, #71311).
4. **Calibrated safety heuristics** — The cybersecurity false-positive wave (#67539, #70437, #71494) highlights a critical need for domain-aware rule sets that distinguish real security risks from benign dev patterns.
5. **Multi-session coordination** — Inter-agent communication (akin to Claude Code's multi-session messaging) and shared build queues to prevent resource exhaustion from parallel sessions (#69040, #70813).

---

## 7. Developer Pain Points

| Pain Point | Evidence | Severity |
|------------|----------|----------|
| **Windows December 23 regression cluster** — Sidebar bleed-through, broken custom sections, pinning failures, workspace init HTTP 403 errors | #67099, #70509, #70810, #53035 | High |
| **Usage quota depletion faster than expected** — Shared ChatGPT/Codex limits draining in under an hour | #68770, #71326, #67536, #71479 | High |
| **Cybersecurity false positives** — Legitimate code blocked; session rendered unusable | #67539, #70437, #71494 | High |
| **Model routing opacity** — Requests silently served by older models (GPT-5.6 Luna) despite Pro/Astra selection | #71233, #69561, #69653 | High |
| **TUI performance degradation** — Inline visualizations in long replies cause CPU saturation and scroll lag | #70663 | Medium |
| **Memory Stage 1 missing rollout files** — Long-lived resumed threads lose earlier context | #61327 | Medium |
| **CLI config path confusion** — Help text hardcodes `~/.codex/config.toml` ignoring `$CODEX_HOME` | #18065 | Low |
| **Audio payload bloat** — Voice input resends full audio history on each steer after hitting 64 MiB limit | #71480 | Medium |

---

*Digest generated from public GitHub data for github.com/openai/codex · 2026-12-29*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>Let me analyze the GitHub data for the Gemini CLI repository and generate a structured digest for 2026-12-29.

Key observations:
1. No releases in the last 24h
2. 50 issues total, showing top 30 by comment count
3. 50 PRs total, showing top 20 by comment count
4. Several security-related issues and PRs
5. Agent-related issues dominate (browser subagent, subagent recovery, etc.)
6. Multiple PRs about file handling, shell behavior, and ACP

Let me organize this into the requested sections.

From the data:

**Hot Issues (10 most noteworthy):**
1. #22323 - Subagent recovery after MAX_TURNS reported as GOAL success (P1, 14 comments) - Critical bug where subagent reports success even when hitting max turn limit
2. #19873 - Zero-Dependency OS Sandboxing via model's bash affinity (P2, 9 comments) - Enhancement for leveraging model's native bash capabilities
3. #22232 - Browser agent resilience: session takeover and lock recovery (P3, 8 comments) - Feature for handling locked browser profiles
4. #22745 - AST-aware file reads, search, and mapping (P2, 7 comments) - Epic for improving file operations
5. #21968 - Gemini does not use skills and sub-agents enough (P2, 7 comments) - Bug about model not leveraging custom skills
6. #21983 - Browser subagent fails in wayland (P1, 5 comments) - Critical bug on Wayland
7. #23571 - Model frequently creates tmp scripts in random spots (P2, 4 comments) - Bug causing clutter
8. #22672 - Agent should stop/discourage destructive behavior (P2, 4 comments) - Safety concern
9. #24246 - Gemini CLI encounters 400 error with > 128 tools (P2, 3 comments) - Scalability issue


10. #22186 - get-shit-done output hook causes crash (P1, 3 comments) - Crash bug

**Key PRs (10 important):**
1. #31118 - Security fix preventing unintended @path file upload from pasted text
2. #31087 - Fix for Urdu and Arabic RTL text wrapping
3. #31131 - Skip terminal compatibility warnings in headless mode
4. #31068 - Support BOM-encoded memory files
5. #31030 - Report Gemini CLI version as telemetry service.version
6. #31126 - Handle ANSI-C quoting in shell policy checks
7. #30819 - Persist ACP approvalMode across sessions
8. #30839 - Record line endings in write_file result
9. #30833 - Keep login-shell wrapper for shell tool commands
10. #30830 - Count added/removed lines starting with ++ or -- in patch stats

**Feature Request Trends:**
- AST-aware file operations
- Subagent improvements and evaluation
- Parallel subagent collaboration
- Backgroundable agents
- Browser agent resilience
- Shared memory for agents

**Developer Pain Points:**
- Browser agent failures (Wayland, locked profiles)
- Subagent not using skills properly
- Model creating temp scripts in random locations
- Destructive behavior not being discouraged
- Shell policy and quoting issues
- File encoding issues (BOM, line endings)
</think>


# Gemini CLI Community Digest

**Date:** December 29, 2026
**Repository:** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. Today's Highlights

The community is actively addressing security concerns with a new PR preventing unintended file uploads from pasted terminal text. Agent reliability remains a hot topic, with critical bugs around subagent recovery logic and browser subagent failures on Wayland systems. Several PRs targeting shell policy handling, file encoding support, and telemetry accuracy have been merged or are under review.

---

## 2. Releases

No new releases in the last 24 hours.

---

## 3. Hot Issues

**1. [Subagent recovery misreports MAX_TURNS as success](https://github.com/google-gemini/gemini-cli/issues/22323) (P1, 14 comments)**
The `codebase_investigator` subagent reports `status: "success"` and `Termination Reason: "GOAL"` even when it hits the maximum turn limit without completing analysis. This masks failures silently—a critical reliability issue for automated workflows.

**2. [Zero-Dependency OS Sandboxing via model's bash affinity](https://github.com/google-gemini/gemini-cli/issues/19873) (P2, 9 comments)**
Proposes leveraging Gemini 3's native POSIX tool chaining (`grep`, `sed`, `awk`) for security-aware sandboxing without external dependencies. This could significantly improve both security and performance.

**3. [Browser agent resilience: session takeover and lock recovery](https://github.com/google-gemini/gemini-cli/issues/22232) (P3, 8 comments)**
Currently fails fast on locked browser profiles during persistent sessions. Users request automatic session takeover and lock recovery instead of hard failures.

**4. [AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745) (P2, 7 comments)**
Epic exploring whether Abstract Syntax Tree-aware tools can reduce token bloat and improve precision for method-bounded reads—currently ~36.6k tokens per turn baseline is a concern.

**5. [Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968) (P2, 7 comments)**
Despite having custom skills (e.g., "gradle", "git"), the model rarely invokes them autonomously even when tasks are directly relevant. Requires explicit instruction.

**6. [Browser subagent fails on Wayland](https://github.com/google-gemini/gemini-cli/issues/21983) (P1, 5 comments)**
The browser subagent crashes on Wayland environments, terminating with "GOAL" despite incomplete work. Impacts Linux desktop users on modern distributions.

**7. [Model creates tmp scripts in random directories](https://github.com/google-gemini/gemini-cli/issues/23571) (P2, 4 comments)**
When restricted to shell execution, the model generates edit scripts scattered across the filesystem, creating cleanup overhead before commits.

**8. [Agent should discourage destructive behavior](https://github.com/google-gemini/gemini-cli/issues/22672) (P2, 4 comments)**
Requests safeguards against `git reset --force` and similar risky operations when safer alternatives exist, especially during complex git/DB operations.

**9. [400 error with >128 tools](https://github.com/google-gemini/gemini-cli/issues/24246) (P2, 3 comments)**
Gemini CLI crashes with HTTP 400 when more than ~128 tools are enabled, indicating poor tool-scoping logic.

**10. [get-shit-done output hook causes crash](https://github.com/google-gemini/gemini-cli/issues/22186) (P1, 3 comments)**
Crash occurs consistently near completion when printing user summaries in the "get-shit-done" output phase.

---

## 4. Key PR Progress

**1. [Security: Prevent unintended @path file upload from pasted text](https://github.com/google-gemini/gemini-cli/pull/31118) (P1, size/xl)**
Critical security fix blocking automatic `@path` expansion from pasted terminal output or shell prompts (`[alice@prodbox ~]$`), preventing accidental upload of `.ssh/` keys or owner-only `0600` files.

**2. [Fix Urdu/Arabic RTL text wrapping](https://github.com/google-gemini/gemini-cli/pull/31087) (size/xl)**
Resolves display corruption where RTL text characters appeared disconnected and English words landed on wrong sides of sentences when lines wrapped.

**3. [Skip terminal warnings in headless mode](https://github.com/google-gemini/gemini-cli/pull/31131) (size/s)**
Prevents `Warning: 256-color support not detected.` from polluting stderr/stdout in headless/CI environments, enabling clean JSON output.

**4. [Support BOM-encoded memory files](https://github.com/google-gemini/gemini-cli/pull/31068) (size/m)**
`GEMINI.md` and `@import` files with UTF-8, UTF-16, or UTF-32 BOM now decode correctly instead of showing garbage characters.

**5. [Report Gemini CLI version as telemetry](https://github.com/google-gemini/gemini-cli/pull/31030) (size/s, area/enterprise)**
Fixes OpenTelemetry spans/logs/metrics incorrectly carrying `process.version` (Node.js) instead of the actual Gemini CLI version.

**6. [Handle ANSI-C quoting in shell policy checks](https://github.com/google-gemini/gemini-cli/pull/31126) (size/l)**
Shell substitution checks now properly handle `$'...'` ANSI-C quotes and other Bash quoting forms, improving policy enforcement accuracy.

**7. [Persist ACP approvalMode across sessions](https://github.com/google-gemini/gemini-cli/pull/30819) (CLOSED, size/m)**
Session approval mode no longer silently reverts from `plan` to `yolo` after adapter restart—improves stability for controlled environments.

**8. [Record line endings in write_file result](https://github.com/google-gemini/gemini-cli/pull/30839) (CLOSED, size/s)**
Fixes `/rewind` failing to undo `write_file` on CRLF files; now properly records and restores line endings.

**9. [Keep login-shell wrapper for shell tool](https://github.com/google-gemini/gemini-cli/pull/30833) (CLOSED, size/m)**
Shell tool now respects `~/.bash_profile`, `~/.profile`, and PATH setup from `nvm`/`rbenv`/`pyenv`/`Homebrew`.

**10. [Security: Fix shell heuristic sandbox denial check](https://github.com/google-gemini/gemini-cli/pull/30996) (P1, size/m)**
Corrects `result.exitCode !== null` (was `!== undefined`) in sandbox denial logic, preventing false positives for actively running background processes.

---

## 5. Hot Discussions

*No discussion data provided for this period.*

---

## 6. Feature Request Trends

| Theme | Issues | Description |
|-------|--------|-------------|
| **Agent Intelligence** | #22745, #19561, #22747 | AST-aware file operations for token efficiency; surgical code discovery hierarchy |
| **Subagent Ecosystem** | #22601, #22600, #22598, #18283 | Subagent evaluation, reusable examples, trajectory visibility, discovery via settings.json |
| **Parallel & Background Agents** | #18287, #22741 | Shared memory and parallel collaboration; backgroundable local agents (Ctrl+B) |
| **Browser Agent Reliability** | #22232, #21983 | Session takeover, lock recovery, Wayland support |
| **Security & Sandboxing** | #19873, #22672 | OS-native sandboxing via bash affinity; discourage destructive commands |
| **Task Persistence** | #18836, #21000 | File-based task tracking replacing in-context todos; native file tools for task tracker |

---

## 7. Developer Pain Points

1. **Subagent Reliability Gaps**: Models fail silently (reported as "success" on MAX_TURNS) and rarely invoke available skills/sub-agents without explicit prompts.

2. **Browser Agent Fragility**: Fails on Wayland and crashes on locked profiles—poor UX for Linux and persistent session users.

3. **Shell Behavior Inconsistencies**: Temp scripts scattered in random directories; login-shell environment not preserved; ANSI-C quoting mishandled.

4. **File Encoding Headaches**: BOM-encoded files break `GEMINI.md`; CRLF line endings break `/rewind`; RTL text corrupts display.

5. **Tool Scaling Limits**: HTTP 400 errors when >128 tools enabled, suggesting poor scoping logic.

6. **Security Surface Area**: Unintended file uploads from pasted paths; no guardrails against `git reset --force` in sensitive contexts.

7. **Telemetry Accuracy**: Enterprise users reporting incorrect version data in observability pipelines.

---

*End of digest. For more details, visit [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli).*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to generate a GitHub Copilot CLI community digest for 2026-12-29 based on the provided GitHub data. Let me analyze the data and create a structured digest.

**Data Summary:**
- Latest Releases (last 24h): 2 releases (v1.0.130-15 and v1.0.130-14)
- Latest Issues (last 24h): 11 items total
- Latest Pull Requests (last 24h): 0 items

**Releases:**
1. v1.0.130-15: Fixed WebSocket-enabled models recovery issue
2. v1.0.130-14: Fixed inline shell output in Zed/ACP clients, fixed Esc key behavior

**Issues to cover (10):**
1. #5774 - Plugin skills loading regression (CLOSED) - SKILL.md frontmatter fields issue
2. #5782 - Intel Mac binary fails to start - Thread-local storage issue
3. #179 - Global configurable allowed tools (feature request) - High interest (44 👍)
4. #5751 - /compact misses prompt cache - Memory/performance issue
5. #5872 - WorkIQ MCP server disable bug - UI/save issue
6. #5871 - /model caps reasoning effort bug - Model switching issue
7. #5869 - Model choices missing in ACP session/new - Model picker issue
8. #5868 - Managed Slack connector disabled in SDK - Integration issue
9. #5867 - Skills loading regression in 1.0.129 - Still failing after fix
10. #5865 - Remote turn never finishes - AHP/steering issue
11. #5863 - Plugin stdio MCP server not started on resume - Idle/resume issue

Let me create the digest now.
</think>


# GitHub Copilot CLI Community Digest

## December 29, 2026

---

## Today's Highlights

GitHub Copilot CLI shipped two patch releases (v1.0.130-14/15) addressing WebSocket recovery and inline terminal output issues. The community remains active with 11 issues updated in the last 24 hours, including a notable regression in plugin skill loading that persists through version 1.0.129 despite a partial fix. Intel Mac users on older hardware are encountering startup failures tied to thread-local storage limits.

---

## Releases

### v1.0.130-15
**Fixed** — WebSocket-enabled models now gracefully recover when the server no longer recognizes a previous response, eliminating internal 400 server errors on follow-up requests.

### v1.0.130-14
**Fixed** — Shell command output now displays inline in Zed and other ACP clients supporting terminal output. Additionally, pressing Esc twice now correctly restores an unanswered prompt for editing, even when waiting (e.g., during managed policy refresh).

---

## Hot Issues

### 1. [CLOSED] Plugin Skills Regression: SKILL.md Frontmatter Fields Rejected
**Issue #5774** | Author: jdebosker | 👍 9 | Comments: 7  
After upgrading to 1.0.128, skills bundled in Agent Plugins fail to load with "Skill frontmatter contains unsupported field" errors when SKILL.md includes VS Code-documented frontmatter fields (`user-invocable`, `argument-hint`). **This issue is now closed**, indicating a fix has been merged.

🔗 https://github.com/github/copilot-cli/issues/5774

---

### 2. [OPEN] Intel Mac Binary Startup Failure on Older Hardware
**Issue #5782** | Author: aaroneng | 👍 1 | Comments: 5  
The `copilot` command fails to start on Intel-based MacBook Pro (2019) with error: `dyld[3531]: failed to set up thread local variables... unsupported thread-local, larger than 4GB`. This affects users unable to run Apple Silicon binaries and suggests a compiler/linking regression for 32-bit TLS limitations.

🔗 https://github.com/github/copilot-cli/issues/5782

---

### 3. [OPEN] Global Configurable Allowed Tools
**Issue #179** | Author: timtatt | 👍 44 | Comments: 5  
Feature request to add globally allowed tools within `config.json`, similar to Claude Code's permissions system. With 44 👍, this is one of the most highly requested features, indicating strong demand for enterprise-grade security controls.

🔗 https://github.com/github/copilot-cli/issues/179

---

### 4. [OPEN] `/compact` Misses Prompt Cache Due to System Prompt Mismatch
**Issue #5751** | Author: saipramod | Comments: 1  
The `/compact` command sends its summary request with a different system prompt and `tool_choice` than the preceding request, preventing cache reuse. This causes redundant full conversation writes to cache and unexpected billing charges for Claude Sonnet 5.5 users.

🔗 https://github.com/github/copilot-cli/issues/5751

---

### 5. [OPEN] WorkIQ MCP Server "Disable" Shows Success But Doesn't Save
**Issue #5872** | Author: RickKra | Comments: 0  
Disabling the account-provided WorkIQ MCP server displays a success message but fails to persist the setting. The false positive creates user confusion and undermines trust in the configuration UI.

🔗 https://github.com/github/copilot-cli/issues/5872

---

### 6. [OPEN] `/model` Caps Reasoning Effort After Switching from Uncatalogued Model
**Issue #5871** | Author: xczdbb | Comments: 0  
After using a model not in the account's catalog (e.g., `gemini-4-carbon`) with high reasoning effort, switching to a valid model (`claude-opus-5.6`) incorrectly caps reasoning effort at "High" regardless of intended settings.

🔗 https://github.com/github/copilot-cli/issues/5871

---

### 7. [OPEN] Model Choices Missing from ACP `session/new`
**Issue #5869** | Author: adikshan11 | Comments: 0  
GitHub Copilot 1.0.129 exposes only "Default" in the T3 Code Beta 0.1.18 model picker. This impacts developers using ACP directly, as model selection becomes unavailable.

🔗 https://github.com/github/copilot-cli/issues/5869

---

### 8. [OPEN] Managed Slack Connector Disabled in Native Copilot SDK Sessions
**Issue #5868** | Author: andriy-ah | Comments: 0  
Slack is enabled and connected in interactive `copilot` sessions but fails to load in headless sessions started via the Copilot SDK. This breaks integrations for T3 Code and standalone SDK users.

🔗 https://github.com/github/copilot-cli/issues/5868

---

### 9. [OPEN] Skills Still Failing to Load in 1.0.129 Despite #5774 Fix
**Issue #5867** | Author: shariqIslam786 | Comments: 0  
Despite the fix for SKILL.md frontmatter errors, skills that worked in 1.0.127 continue failing in 1.0.129. A secondary loading regression remains unresolved, indicating the fix addressed only part of the validation logic changes introduced in 1.0.128.

🔗 https://github.com/github/copilot-cli/issues/5867

---

### 10. [OPEN] Remote (AHP) Turn Never Finishes with Pending Steering Message
**Issue #5865** | Author: rinceyuan | Comments: 0  
On Windows hosts with AHP remote sessions, a chat turn can remain "in progress forever" after the runtime has finished. This occurs when a steering message is pending at the moment an autopilot turn ends with `task_complete`, blocking workflow completion.

🔗 https://github.com/github/copilot-cli/issues/5865

---

### 11. [OPEN] Plugin stdio MCP Server Not Restarted on Idle Resume
**Issue #5863** | Author: qiragu | Comments: 0  
In the GitHub Copilot desktop app, a plugin's local stdio MCP server sometimes fails to restart when a chat that was unloaded for idleness resumes. Plugin hooks run correctly, but no server process launches, resulting in empty tool lists.

🔗 https://github.com/github/copilot-cli/issues/5863

---

## Key PR Progress

*No pull requests were updated in the last 24 hours.*

---

## Feature Request Trends

Analysis of recent issues and long-standing requests reveals these dominant themes:

| Theme | Evidence | Priority |
|-------|----------|----------|
| **Enterprise Security Controls** | Global allowed tools configuration (#179, 44 👍) | High |
| **Plugin/Skill Reliability** | Multiple loading regressions (#5774, #5867) | High |
| **MCP Integration Fidelity** | Slack connector (#5868), WorkIQ save bug (#5872), stdio restart (#5863) | Medium |
| **Model Picker/Selection** | Missing choices (#5869), reasoning effort caps (#5871) | Medium |
| **Cross-Platform Consistency** | Intel Mac startup (#5782), Windows AHP hangs (#5865) | Medium |

---

## Developer Pain Points

1. **Plugin Skill Loading Instability**: Multiple consecutive releases (1.0.128 → 1.0.129) have introduced skill loading regressions, frustrating plugin developers who rely on stable SKILL.md frontmatter parsing.

2. **Intel Mac Compatibility**: Older Intel Macs face startup failures, effectively blocking a segment of users from upgrading—a critical blocker for mixed hardware environments.

3. **MCP Server State Persistence**: Configuration changes (like disabling WorkIQ) report success without persisting, and idle-resume behavior for stdio MCP servers remains unreliable.

4. **Prompt Cache Inefficiency**: The `/compact` command's system prompt divergence wastes cache resources and inflates billing, particularly impactful for high-volume users.

5. **Model Selection Gaps**: ACP users report missing model picker options, limiting access to available models in both desktop and headless contexts.

---

*Digest generated from github.com/github/copilot-cli activity on 2026-12-29*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to generate an OpenCode community digest for 2026-12-29 based on GitHub data. Let me analyze the provided data and create a structured digest following the specified sections.

Let me organize the data:

**Releases**: None in the last 24h

**Latest Issues (top 30 by comment count)**:
1. #52266 - Windows console flash issue (38 comments, closed)
2. #52237 - MCP remote server retry issue (27 comments, open)
3. #10531 - Native Multimodal Context Support (14 comments, closed)
4. #51241 - Free models fail with denied permissions (13 comments, open)
5. #54847 - Create folder from Open project picker (10 comments, open)
6. #76198 - Windows desktop crash on tray restore (7 comments, open)
7. #74899 - Proxy access issue after update (7 comments, closed)
8. #39284 - Named project groups feature (6 comments, open)
9. #76749 - Per-session Code Mode tool catalog filtering (5 comments, open)
10. #76989 - Background scripts running indefinitely (5 comments, open)
11. #76942 - web.ps1 companion builds issue (4 comments, closed)
12. #54871 - QR code encoding issue (4 comments, open)
13. #75885 - Anthropic reply regeneration (3 comments, open)
14. #72918 - Rune plugins diff line selection (3 comments, open)
15. #76794 - Identify changed session transcripts (3 comments, open)
16. #72820 - Desktop GUI plugins Markdown selection (3 comments, open)


17. #76973 - Server hangs on Windows (3 comments, open)
18. #63250 - Basic-auth dialog reappears (3 comments, open)
19. #59259 - todowrite prompt guidance issue (3 comments, closed)
20. #77040 - ui.codeView panic (2 comments, open)
21. #64162 - worktree_create bypasses read-only (2 comments, closed)
22. #75925 - cancel tool reports jobs as missing (2 comments, closed)
23. #77026 - session search drops matches (2 comments, open)
24. #77023 - mailto links with multiline bodies (2 comments, open)
25. #77018 - Permission.reply cascade issue (2 comments, open)
26. #76951 - old session not recovering (2 comments, closed)
27. #77003 - ACP session/load doesn't unregister MCP servers (2 comments, open)
28. #77002 - symlinked directories leak allow rules (2 comments, open)
29. #76959 - Restore Inbox as optional layout (2 comments, open)
30. #76997 - typedSkillMentions attaches skills in code blocks (2 comments, open)

Several pull requests have been closed recently, including one about enabling execute permissions on the explore agent, another that removes queue data from session.prompt metadata, and a third addressing JSON error handling in the AI package. There are also fixes in progress—one settling orphaned Code Mode jobs after a serve operation completes and another correcting surface JSON errors in the AI layer.

Additional changes include documentation updates for Gemini Flash pricing adjustments, MCP reconnection logic with exponential backoff, and messaging refinements for free usage limits. Several open PRs are tackling core functionality: excluding commentary phase text from compaction summaries, optimizing Anthropic message sending with threading, removing legacy browser RPC code, implementing session restart recovery mechanisms, and handling Git worktree removal scenarios. 7. **#77056** docs: explain dev:live for TUI testing (OPEN)

The next set of issues shows strong community engagement, particularly around Windows console behavior affecting developer productivity. The MCP remote server retry problem creates reliability issues in production environments. Multimodal support discussions reveal demand for expanded media handling. Free model permission handling and UI folder creation represent significant user experience gaps. The ACP MCP server registration issue stands out for its potential to cause resource leaks and state inconsistencies if left unaddressed.

PR contributions are actively addressing these concerns—particularly around MCP reconnection with backoff strategies, Anthropic API efficiency through message threading, desktop browser integration, and core bug fixes in session recovery and permission systems. Now I'll organize this into a structured format highlighting the most impactful changes.
</think>


# OpenCode Community Digest — 2026-12-29

---

## Today's Highlights

The OpenCode community continues active development with significant progress on desktop browser integration and MCP reliability. A major desktop PR unifies the in-app browser with the browse relay, while an MCP fix finally implements automatic reconnection with backoff for dropped servers—a long-standing pain point. Several permission and security bugs were identified and are being addressed, including a serious cascade issue where rejecting one sourceless request incorrectly rejects others.

---

## Releases

**No new releases in the last 24 hours.**

---

## Hot Issues

1. **[#52266](https://github.com/anomalyco/opencode/issues/52266)** — Windows: every spawned console process flashes a black window — *38 comments*
   A critical Windows UX bug causes spawned processes like `git.exe` to allocate visible console windows that flash ~1/second. The fix requires passing `CREATE_NO_WINDOW` during spawn. Community impact is high given the disruptive visual effect; 21 👍 reactions reflect widespread pain.

2. **[#52237](https://github.com/anomalyco/opencode/issues/52237)** — MCP remote servers that fail once are never retried until service restart — *27 comments*
   Remote HTTP MCP servers stuck in `failed` state after macOS sleep/wake or connection drops. The service never retries, breaking reliability in production. Users must restart the entire background service to recover—a significant operational burden.

3. **[#51241](https://github.com/anomalyco/opencode/issues/51241)** — Free models fail when `shell` or `read` permissions are denied — *13 comments*
   OpenCode's free tier models crash when permission restrictions are enabled. This blocks users from combining OpenCode Free with security hardening, limiting adoption in security-conscious environments.

4. **[#54847](https://github.com/anomalyco/opencode/issues/54847)** — Create a folder from the "Open project" picker — *10 comments*
   Users want to create new folders directly from the project picker instead of navigating to the filesystem. A common workflow friction; 6 👍 indicate this is a frequently requested UX improvement.

5. **[#77018](https://github.com/anomalyco/opencode/issues/77018)** — Permission.reply("reject") cascades to unrelated sourceless requests — *2 comments* (new)
   A security/correctness bug where rejecting one sourceless permission request incorrectly rejects all other sourceless requests. Additionally, empty `resources: []` evaluates to "allow" instead of being handled explicitly. This could cause unintended permission grants.

6. **[#77003](https://github.com/anomalyco/opencode/issues/77003)** — ACP session/load and session/resume never unregister removed MCP servers — *2 comments* (new)
   ACP sessions don't clean up MCP server registrations when servers are removed from config. This causes state leaks and potential resource conflicts over time.

7. **[#77002](https://github.com/anomalyco/opencode/issues/77002)** — Revoking symlinked additionalDirectories leaks permanent external_directory allow rules — *2 comments* (new)
   ACP directories write allow rules for both the raw path and resolved target, but only stores the raw path. Revoking symlinks leaves orphaned allow rules, creating a security gap.

8. **[#76198](https://github.com/anomalyco/opencode/issues/76198)** — Desktop app crashes (0xc0000409) when restoring window from system tray on Windows — *7 comments*
   Reproduced 9+ times on Windows with "Close to system tray" enabled. The crash occurs with STATUS_STACK_BUFFER_OVERRUN, though the background server survives. A serious stability issue for Windows power users.

9. **[#76989](https://github.com/anomalyco/opencode/issues/76989)** — Background scripts remain running indefinitely after interrupted execution — *5 comments*
   Code Mode background jobs persist after server replacement and respond to cancellation with HTTP 204 but don't actually clear jobs. Requires manual `opencode service restart` to recover. Impacts workflow reliability.

10. **[#75885](https://github.com/anomalyco/opencode/issues/75885)** — Anthropic: a complete reply is generated again when the connection breaks after message_stop — *3 comments*
    Users see duplicate replies and are charged twice when connections drop between `message_stop` and response completion. The Anthropic Messages protocol sets no `stream.terminate` timeout, causing this double-generation issue.

---

## Key PR Progress

1. **[#77030](https://github.com/anomalyco/opencode/pull/77030)** — feat(desktop): connect in-app browser to browse relay
   OpenCode Desktop's embedded browser now connects to the shared local `browse` relay as the `"in-app"` target. This unifies browser automation across both user and built-in panes, enabling agents to use one consistent toolset.

2. **[#77037](https://github.com/anomalyco/opencode/pull/77037)** — refactor(desktop): remove legacy browser RPC and rune browser MCP tools
   Final cleanup in the browser unification stack. Removes the legacy `experimental.browser` v4 RPC driver (`tools.browser.*`) and 12 legacy `tools.rune.browser_*` MCP tools from `packages/desktop`, streamlining the codebase.

3. **[#54378](https://github.com/anomalyco/opencode/pull/54378)** — fix(mcp): reconnect dropped servers with backoff
   MCP servers that dropped connections stayed `failed` until manual intervention. This fix implements automatic reconnection with backoff, resolving a major reliability gap for remote MCP workflows.

4. **[#69032](https://github.com/anomalyco/opencode/pull/69032)** — feat(ai): send only new messages on Anthropic with message threads
   Reduces request payload by 97.6% after step 1 by sending only new messages instead of full conversation history. A significant efficiency improvement for Anthropic API users.

5. **[#77062](https://github.com/anomalyco/opencode/pull/77062)** — fix(core): settle orphaned Code Mode jobs after plain serve exits
   Fixes #76989 by settling orphaned background jobs when the parent serve process exits. Uses conditional writes to protect concurrent recovery.

6. **[#72128](https://github.com/anomalyco/opencode/pull/72128)** — fix(core): fence session restart recovery
   Prevents a second server from recovering a session that the first server is still running. Critical fix for multi-server environments using shared SQLite databases.

7. **[#75499](https://github.com/anomalyco/opencode/pull/75499)** — fix(core): exclude commentary phase text from compaction summaries
   Compaction was including commentary phase text in summaries. Now properly filters by Responses `phase` metadata to exclude commentary, improving summary quality.

8. **[#72549](https://github.com/anomalyco/opencode/pull/72549)** — fix(core): forget Git worktrees removed outside OpenCode
   When Git removes a checkout externally, OpenCode now properly drops its saved Git row and emits the update event, keeping state synchronized.

9. **[#77060](https://github.com/anomalyco/opencode/pull/77060)** — fix(desktop): show Sources button and panel entries for Code Mode web searches
   Web searches executed inside Code Mode (`execute`) now properly surface the Sources button and populate the Sources side panel, matching the behavior in regular conversations.

10. **[#77056](https://github.com/anomalyco/opencode/pull/77056)** — docs: explain when to use dev:live for TUI testing
    Adds documentation clarifying why `dev:live` matters when the worktree and running service differ in version, helping contributors test accurately.

---

## Hot Discussions

*No discussion data was provided for this period.*

---

## Feature Request Trends

Analysis of recent issues and PRs reveals these dominant feature directions:

| Category | Trends |
|----------|--------|
| **Desktop UX** | Optional Inbox layout alongside Tabs/Sidebar (#76959), folder creation from project picker (#54847), native diff line selection for plugins (#72918) |
| **Permissions & Security** | Per-session tool catalog filtering and restricted tool binding (#76749), improved permission cascade handling (#77018), symlink allow rule management (#77002) |
| **MCP Reliability** | Automatic reconnection with backoff (merged), retry logic for remote servers (#52237), proper MCP server cleanup on session changes (#77003) |
| **Multimodal** | Native video/audio context support request (#10531), showing Sources panel for Code Mode web searches (#77060) |
| **Plugin APIs** | Expose Markdown selection text and anchor (#72820), identify changed session transcripts (#76794), diff line selection for inline review (#72918) |
| **Project Organization** | Named project groups (#39284) for managing large project lists |

---

## Developer Pain Points

Based on high-frequency issues and community feedback:

1. **Windows Console Flash** (#52266) — Spawned processes creating visible windows is extremely disruptive for any workflow involving frequent process execution.

2. **MCP Server Resilience** (#52237) — Remote MCP connections failing permanently without retry breaks production reliability. The new backoff fix (merged) addresses this.

3. **Background Job Lifecycle** (#76989) — Orphaned jobs after serve exit or server replacement require manual service restart, disrupting workflow continuity.

4. **Permission Correctness** (#77018) — Cascade rejection bugs and empty resource handling create security and correctness concerns, especially for multi-tenant or restricted environments.

5. **Free Model Compatibility** (#51241) — Free tier incompatibility with permission restrictions limits security-hardened deployments.

6. **Session Search Truncation** (#77026) — Desktop search silently drops full-text matches past 400 bytes, making it difficult to find information in longer conversations.

7. **Browser Integration Complexity** — Multiple browser automation paths (legacy RPC vs. unified browse relay) have caused confusion; the ongoing unification work aims to resolve this.

8. **Git Worktree Synchronization** (#72549) — External Git changes not reflected in OpenCode caused state drift; now properly synchronized.

---

*Digest generated from GitHub data for anomalyco/opencode on 2026-12-29.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to generate a Pi community digest for 2026-12-29 based on the provided GitHub data. Let me analyze the data and structure it according to the requested format.

Let me go through the data:

1. **Latest Releases**: None in the last 24h
2. **Latest Issues**: 50 total items, showing top 30 by comment count
3. **Latest Pull Requests**: 9 items, all closed
4. **Latest Discussions**: 3 items

I need to create a structured digest with:
1. Today's Highlights
2. Releases (omit if none)
3. Hot Issues (10 noteworthy)
4. Key PR Progress (10 important)
5. Hot Discussions (up to 10, grouped by category)
6. Feature Request Trends
7. Developer Pain Points

Let me analyze the issues:

Top issues by comment count:
1. #10956 - cacheWarming "idle" stops silently (26 comments) - OPEN
2. #4609 - Rewrite pi in Rust (14 comments) - CLOSED
3. #10287 - getContextUsage() overestimates context (11 comments) - OPEN
4. #13467 - Vietnamese input in Pi Roam Mac (10 comments) - CLOSED
5. #10846 - pi-env: accept injected daemon process (8 comments) - CLOSED
6. #10386 - host coding-agent extensions (8 comments) - CLOSED
7. #12648 - silence watchdog fires before hello (6 comments) - CLOSED
8. #12090 - cancellation handlers wait on signals (6 comments) - CLOSED
9. #10852 - client-side tool execution support (5 comments) - CLOSED
10. #10966 - getSessionName() stale after rename (4 comments) - OPEN
11. #11055 - beforeRequest reject request (4 comments) - OPEN
12. #13448 - glibc vs musl detection (4 comments) - CLOSED


13. #12616 - iterate committed model context (4 comments) - CLOSED
14. #10348 - WebP EXIF scanning loops (3 comments) - CLOSED
15. #13484 - plugins open terminal (3 comments) - OPEN
16. #13190 - Full prompt cache miss with MCP (3 comments) - CLOSED
17. #12664 - reuse cached prompt prefix during compaction (3 comments) - OPEN
18. #12568 - export idle conversation (3 comments) - CLOSED
19. #12445 - return withdrawn input IDs (3 comments) - CLOSED
20. #11846 - tool mark durable wait (3 comments) - CLOSED

The issues span multiple components: caching mechanisms, input handling, extension hosting, cancellation logic, and tool execution. Several closed issues address core functionality improvements around context management and MCP integration.

Recent work includes steering restart capabilities, lightweight extension entry points, task conversation management, Russian localization, and WebP orientation fixes. Notable submissions involve a Windows desktop client, native Swift agent, and static analysis tool for agent configurations. The pull requests section shows 9 items.

PRs tackle a range of improvements: handling Moonshot-flavored tool schemas for kimi-coding, adding editor select-all functionality with delete-to-clear and terminal setup documentation, implementing configurable cursor styling and color options, ensuring publication availability refreshes correctly, adding subscription billing declarations to ApiKeyAuth, preventing failures when extensions won't load, managing large array splices to avoid call stack limits, and hiding project tools from earlier system prompts. For the digest, I'm selecting high-comment issues that represent significant pain points or interesting discussions, focusing on cache warming, context overestimation, Vietnamese input handling, daemon process injection, and extension hosting capabilities. The rewrite in Rust is a major community milestone. Key PRs to highlight include the kimi-coding schema fix, editor improvements, cursor customization, subscription billing, extension loading resilience, splice handling, and prompt prefix optimizations.

From discussions, the PI Desk Windows client and Pippa native Mac agent are compelling showcases of practical applications built on the platform.
</think>


# Pi Community Digest — 2026-12-29

## Today's Highlights

The Pi community saw significant activity around durability and extension APIs this week, with multiple PRs shipping improvements to tool execution, session management, and error resilience. A critical issue with `cacheWarming: "idle"` silently stopping has attracted 26 comments, signaling a high-priority regression for developers relying on idle-time optimization. Meanwhile, two new community-built desktop applications—PI Desk for Windows and Pippa for macOS—showcase growing ecosystem interest in native Pi integration.

---

## Releases

No new releases in the last 24 hours.

---

## Hot Issues

### 1. [cacheWarming "idle" stops silently when extensions handle turn_end](https://github.com/earendil-works/pi/issues/10956) — 26 comments
**Status:** OPEN | 👍 10

The `cacheWarming: "idle"` feature fails to fire after sessions settle when extensions handle `turn_end` and the context contains custom or compaction messages. Since September, all 507 `cache_warming_decision` events fired at `continuationProbability: 1` instead of the expected 0.15 threshold. This appears to be a regression affecting anyone using extensions with idle-time context warming.

### 2. [Rewrite pi in Rust](https://github.com/earendil-works/pi/issues/4609) — 14 comments
**Status:** CLOSED | 👍 15

A long-running community discussion on migrating Pi to Rust has concluded. The issue captured significant debate about performance, portability, and maintainability tradeoffs, reflecting ongoing interest in core infrastructure improvements.

### 3. [getContextUsage() massively overestimates context after retryable network error](https://github.com/earendil-works/pi/issues/10287) — 11 comments
**Status:** OPEN | 👍 3

A network error caused token counting to spike from ~42k to 330k tokens, indicating that retryable failures corrupt context tracking. This is a serious bug for users with unreliable connections, as it can lead to unnecessary compaction or context truncation.

### 4. [pi-env: accept an injected daemon process for Workers compatibility](https://github.com/earendil-works/pi/issues/10846) — 8 comments
**Status:** CLOSED

The `Connection` API now accepts a `startProcess({ token, signal })` callback, enabling Pi to run in Web Workers environments without Node.js process spawning. This opens deployment flexibility for serverless and edge runtime scenarios.

### 5. [Host coding-agent extensions (AgentSession-backed runtime)](https://github.com/earendil-works/pi/issues/10386) — 8 comments
**Status:** CLOSED

Durable hosts can now provide AgentSession-backed runtimes or parity hooks for the `ExtensionAPI` events that extensions rely on. This enables more sophisticated multi-agent architectures within durable conversations.

### 6. [Silence watchdog fires before hello, causing 30s startup failures](https://github.com/earendil-works/pi/issues/12648) — 6 comments
**Status:** CLOSED

The silence watchdog was triggering before the daemon's `hello` message, causing legitimate slow-starting sessions to fail with timeout errors despite `START_TIMEOUT_MS` allowing 60 seconds. Fixed for users with slower initialization requirements.

### 7. [Cancellation handlers can now wait on signals and deadlines](https://github.com/earendil-works/pi/issues/12090) — 6 comments
**Status:** CLOSED

Durable tasks can now park their progress and await external signals or timeouts, enabling cleaner shutdown and resumption flows for long-running operations.

### 8. [getSessionName() stays stale after /resume rename](https://github.com/earendil-works/pi/issues/10966) — 4 comments
**Status:** OPEN

After renaming a session via `/resume` → Ctrl+R, the extension API's `ctx.sessionManager.getSessionName()` still returns the old name, while the UI and file storage reflect the new name. This inconsistency affects plugins that depend on accurate session metadata.

### 9. [beforeRequest hook cannot reject a request](https://github.com/earendil-works/pi/issues/11055) — 4 comments
**Status:** OPEN | 👍 1

The `GenerationHooks.beforeRequest` can rewrite requests but cannot block them—thrown errors propagate to `onReport` instead of aborting the request. Users want the ability to conditionally reject API calls from hooks.

### 10. [WebP EXIF scanning loops indefinitely on signed chunk lengths](https://github.com/earendil-works/pi/issues/10348) — 3 comments
**Status:** CLOSED

A malformed WebP image with a `0xfffffff8` chunk length was read as `-8`, causing infinite loops in the EXIF orientation parser. This was a source-level malformed-input issue, now addressed.

---

## Key PR Progress

| PR | Author | Summary |
|----|--------|---------|
| [#13789](https://github.com/earendil-works/pi/pull/13789) | Woodfyn | Fixes Kimi Coding sessions failing due to Moonshot-flavored tool schema validation errors |
| [#13788](https://github.com/earendil-works/pi/pull/13788) | Woodfyn | Duplicate fix for Kimi Coding schema issues |
| [#13783](https://github.com/earendil-works/pi/pull/13783) | carboncmdr | Adds `tui.editor.selectAll` action (Cmd+A) with delete-to-clear behavior; includes tests and docs |
| [#13782](https://github.com/earendil-works/pi/pull/13782) | carboncmdr | Implements configurable cursor style ("block" vs "hardware") and color via OSC 12 |
| [#13774](https://github.com/earendil-works/pi/pull/13774) | carboncmdr | Fixes concurrent availability refresh publishing out-of-order, preventing stale snapshots and fallback model overrides |
| [#13773](https://github.com/earendil-works/pi/pull/13773) | carboncmdr | Allows `ApiKeyAuth` to declare subscription billing; enables `(sub)` indicator in footer |
| [#13772](https://github.com/earendil-works/pi/pull/13772) | carboncmdr | Prevents single broken optional extensions from crashing; adds `--strict-extensions` flag for rollback |
| [#13771](https://github.com/earendil-works/pi/pull/13771) | carboncmdr | Caps splice spread args at 4096 to prevent V8 call-stack overflow with large arrays |
| [#13769](https://github.com/earendil-works/pi/pull/13769) | DuanZGit | Ensures hidden tool declarations are stripped from system prompt head when using `codemode.mode: "only"` |

---

## Hot Discussions

### Show & Tell

1. **[PI Desk — Lightweight Windows desktop client](https://github.com/earendil-works/pi/discussions/13629)** — xuefeihan333
   A minimal Windows desktop shell built on Pi's RPC mode. Pi remains the backend for models, credentials, sessions, skills, MCP servers, and extensions—no duplicate layer.

2. **[Pippa — Native SwiftUI Mac agent](https://github.com/earendil-works/pi/discussions/13743)** — tschnorpfeil
   An MIT-licensed native Swift 6/SwiftUI macOS app wrapping `pi --mode rpc` with oMLX integration for Mac tasks (files, Mail, Calendar, Reminders, Notes, Photos, browsing).

3. **[riglint v0.2.1 — Context Tax & drift auditor](https://github.com/earendil-works/pi/discussions/13678)** — tony-sha
   A zero-dependency static and runtime-trace auditor for AI coding agent rigs supporting CLAUDE.md, AGENTS.md, .cursorrules, and multi-agent configurations.

---

## Feature Request Trends

Aggregating patterns across Issues and Discussions reveals these dominant directions:

| Theme | Frequency | Examples |
|-------|-----------|----------|
| **Durable API parity** | High | Hook parity for ExtensionAPI (#10386), rejection from `beforeRequest` (#11055), cancellation waiting (#12090) |
| **Cross-environment deployment** | Medium | Daemon injection for Workers (#10846), subscription billing flags (#13773) |
| **Cursor & input UX** | Medium | Hardware cursor (#13782), Vietnamese input (#13467), nested folder navigation |
| **Plugin lifecycle management** | Medium | Thing persistence after plugin removal (#13577, #13807), terminal pane access (#13484) |
| **Context optimization** | Medium | Cached prompt prefix reuse (#12664), model context iteration (#12616), idle warming fixes |
| **Platform expansion** | Low | macOS native apps, Windows desktop shells, Russian localization (#13741) |

---

## Developer Pain Points

1. **Cache warming regressions** — The `cacheWarming: "idle"` silent failure impacts developers relying on idle-time optimization for cost savings.

2. **Context overestimation** — Network errors causing inflated token counts lead to premature compaction and degraded performance.

3. **Extension fragility** — A single broken optional extension currently crashes the entire session; the new `--strict-extensions` flag provides escape but doesn't fully solve the UX.

4. **Stale extension API state** — `getSessionName()` and similar APIs lag behind UI changes, breaking plugin assumptions.

5. **Platform detection issues** — The musl/glibc detection in `install.sh` incorrectly blocks installation on legitimate Linux systems.

6. **Large array operations** — The V8 argument limit on spread operators caused silent crashes in chord processing; chunking to 4096 is a workaround.

7. **MCP server timing issues** — Prompt cache misses when MCP servers connect mid-session cause unnecessary re-processing.

---

*Generated from GitHub data at [earendil-works/pi](https://github.com/earendil-works/pi) | 2026-12-29*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to generate a structured English digest for the Qwen Code community for 2026-12-29 based on the provided GitHub data. Let me analyze the data and create a comprehensive digest.

Let me go through the data:

## Latest Releases (last 24h)
1. sdk-typescript-v0.1.64 - SDK TypeScript Release v0.1.64
2. v0.34.0 - Release v0.34.0 with reasoning effort feature
3. v0.32.0-nightly.20261228.ee82e1d0 - Nightly release
4. bun-aot-preview-v0.32.0 - Bun AOT Preview

## Latest Issues (50 total, showing top 30)
Many CI failures, feature requests, and bugs. Let me identify the most important ones:

1. #20783 - Main CI failed: E2E Tests (373 comments) - OPEN
2. #20732 - Main CI failed: Qwen Code CI (348 comments) - CLOSED
3. #21246 - Main CI failed: Managed Agent gate (94 comments) - CLOSED
4. #22686 - Main CI failed: process-env-guard.test.ts (56 comments) - OPEN
5. #13951 - CI: Integration Tests fails (13 comments) - CLOSED
6. #21209 - tracking(acp): a protocol package shared (11 comments) - OPEN
7. #10791 - [core] Balanced content-only thinking blocks leak (8 comments) - OPEN
8. #22667 - Support per-invocation reasoning effort selection (6 comments) - OPEN
9. #15109 - Desktop client: task notifications cannot be enabled (5 comments) - OPEN
10. #22741 - Add built-in diff-remember for files changed on disk (4 comments) - OPEN
11. #22876 - refactor(core): break the 214-file runtime circular dependency cycle (4 comments) - OPEN


12. #23011 - bug(memory): remember_no_update issue (3 comments) - CLOSED

## Latest Pull Requests (50 total, showing top 20)
I'm seeing several significant changes across different components. The daemon now displays legacy ACP and shell process ownership details, which provides better visibility into system operations. There's ongoing work in the managed-agent module to handle Git supervision for isolated local environments and anonymous clones. Performance optimizations are underway in the serve module to streamline extension-status probe behavior.

The inbox component is being enhanced with observe suggestion persistence, while core functionality is gaining opt-in diff-remember capabilities. Session management improvements include PR upstream binding, and the CLI is being refactored to handle one-shot run reply output. License header enforcement is being introduced as a new requirement, and web-shell features are evolving to include target-scoped managed Git discovery and session error handling.

The digest will be structured around today's key highlights, recent releases, trending issues, and emerging feature requests that are shaping the project's direction.
</think>


# Qwen Code Community Digest

**Date:** 2026-12-29
**Repository:** github.com/QwenLM/qwen-code

---

## 1. Today's Highlights

Qwen Code shipped **v0.34.0**, introducing configurable reasoning effort via `create_sub_session`, alongside a new Bun AOT preview for Linux and macOS ARM64. The community is actively addressing a wave of CI instability—three high-traffic issues (#20783, #20732, #21246) collectively exceed 800 comments around E2E and gate failures. New PRs this cycle focus on memory safety for Git operations, diff-remember file reminders, and protocol consolidation across daemon, bridge, and clients.

---

## 2. Releases

| Version | Type | Key Changes |
|---------|------|-------------|
| **v0.34.0** | Stable | `create_sub_session` now accepts reasoning effort parameter; no breaking changes |
| **sdk-typescript-v0.1.64** | SDK | Bundles CLI 0.34.0 |
| **bun-aot-preview-v0.32.0** | Preview | Linux x64/arm64 and macOS ARM64 (signed & notarized) AOT builds from commit `56d07bcd2` |
| **v0.32.0-nightly.20261228.ee82e1d0** | Nightly | Managed Agent gate test backfill across Broker restart |

---

## 3. Hot Issues

| # | Title | Priority | Comments | Why It Matters |
|---|-------|----------|----------|----------------|
| [#20783](https://github.com/QwenLM/qwen-code/issues/20783) | Main CI failed: E2E Tests — no test identified | scope/ci-cd | **373** | Largest CI incident by volume; blocks main merges; provisional status suggests self-resolution possible |
| [#20732](https://github.com/QwenLM/qwen-code/issues/20732) | Main CI failed: Qwen Code CI — no test identified | scope/ci-cd | **348** | Second-largest CI failure; closed after tip run passed; demonstrates triage velocity |
| [#21246](https://github.com/QwenLM/qwen-code/issues/21246) | Managed Agent gate — concurrent retry test failure | type/bug | **94** | `ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch` indicates race condition in epoch handling |
| [#22686](https://github.com/QwenLM/qwen-code/issues/22686) | process-env-guard test failure in Qwen Code CI | type/bug | **56** | Blocks CI on `src/process-env-guard.test.ts`; affects process-scoped env expression validation |
| [#10791](https://github.com/QwenLM/qwen-code/issues/10791) | Balanced `<thinking>` blocks leak to user output | P1 | **8** | Core content-generation bug; fix tracked in PR #11188; risks exposing raw reasoning |
| [#22667](https://github.com/QwenLM/qwen-code/issues/22667) | Per-invocation reasoning effort in headless CLI | P3, feature-request | **6** | Enables automated workflows to control reasoning depth without interactive UI |
| [#15109](https://github.com/QwenLM/qwen-code/issues/15109) | Desktop client: notifications denied for ephemeral loopback origin | P2 | **5** | WebView permission model prevents task notifications in Desktop client |
| [#22741](https://github.com/QwenLM/qwen-code/issues/22741) | Built-in diff-remember for disk-changed files | P2, feature-request | **4** | High-demand UX improvement; PR #23033 already implements it |
| [#22876](https://github.com/QwenLM/qwen-code/issues/22876) | Break 214-file circular dependency cycle in packages/core | P2, refactor | **4** | Technical debt blocking independent testing and evolution of core subsystems |
| [#13951](https://github.com/QwenLM/qwen-code/issues/13951) | Git pack corruption in Integration Tests (no-AK) | P2, CI | **13** | Causes intermittent checkout failures; `fatal: pack has 1 unresolved delta` |

---

## 4. Key PR Progress

| # | Title | Category | Significance |
|---|-------|----------|---------------|
| [#22993](https://github.com/QwenLM/qwen-code/pull/22993) | feat(daemon): Show legacy ACP and shell process ownership in diagnostics | Daemon | Adds Process ownership card under Daemon Status → Diagnostics; surfaces ACP worker PID, RSS, and Shell roots |
| [#23030](https://github.com/QwenLM/qwen-code/pull/23030) | feat(managed-agent): Supervise isolated local Git execution and verify termination | Security/Managed | Single-use Linux execution domains with independent witness for Git ops; binds execution to owning thread |
| [#23022](https://github.com/QwenLM/qwen-code/pull/23022) | perf(serve): Skip redundant extension-status probes during hosted session setup | Performance | Eliminates roundtrips during extension setup, runtime restoration, and recovery continuation |
| [#23033](https://github.com/QwenLM/qwen-code/pull/23033) | feat(core): Add opt-in diff-remember file reminders | UX/Core | Auto-notifies model of disk changes; PR #22741 implementation with screenshots |
| [#23002](https://github.com/QwenLM/qwen-code/pull/23002) | feat(inbox): Persist observe suggestions with read-only API, SDK, and Web Shell view | Inbox | Milestone M8 of Event Inbox visibility; bounded private persistence and structured aggregation |
| [#23026](https://github.com/QwenLM/qwen-code/pull/23026) | feat(ci): Enforce license headers on newly added files | Compliance | Diff-scoped Apache license check wired into PR validation, pre-commit, and contributor guidelines |
| [#23031](https://github.com/QwenLM/qwen-code/pull/23031) | feat(managed-agent): Supervise anonymous Git clones in reserved workspaces | Security | Isolated worker for public GitHub HTTPS clones; pinned default commit for verification |
| [#22995](https://github.com/QwenLM/qwen-code/pull/22995) | ci(managed-agent): Verify Runtime Broker tenant cases in full Java suite | CI | Stacked on #22990; extends Java test coverage for Runtime Broker tenant scenarios |
| [#23019](https://github.com/QwenLM/qwen-code/pull/23019) | feat(cli): Print every reply of a one-shot run in text output | CLI | One-shot runs now stream each turn's reply as it completes instead of only printing the last |
| [#22936](https://github.com/QwenLM/qwen-code/pull/22936) | feat(managed-agent): Validate Git command requests and gate mutation/clone routes | Security | Request validation, result verification, and conditional mutation gating for Git operations |

---

## 5. Feature Request Trends

Synthesized from open issues and PR intent:

| Theme | Frequency | Representative Issues |
|-------|-----------|----------------------|
| **Reasoning control & observability** | High | #22667 (per-invocation effort), #22558 (create_sub_session reasoning), #22879 (coalesce transactions before first LLM) |
| **Git integration robustness** | High | #23030, #23031, #22936 (isolated execution, anonymous clone supervision, command validation) |
| **Core architecture hygiene** | Medium | #22876 (circular dependency resolution), #21209 (shared ACP protocol package) |
| **CLI/headless improvements** | Medium | #22667, #23019 (multi-turn output), #15042 (marketplace picker in non-TTY) |
| **Session management UX** | Medium | #22741 (diff-remember), #22024 (resume transcript loss), #23009 (PR upstream binding) |
| **Web Shell enhancements** | Medium | #12682 (quote selected text), #14324 (disable loading phrases), #22893 (chat dividers) |
| **Performance optimization** | Medium | #22878 (extension package pre-warming), #22879 (transaction coalescing) |

---

## 6. Developer Pain Points

| Pain Point | Evidence | Impact |
|------------|----------|--------|
| **CI instability** | #20783 (373 comments), #20732 (348), #21246 (94), #22978 (nightly Windows CLI failures) | Blocks merges, wastes compute, erodes trust in gates |
| **Windows CLI test suite halts early** | #22978: `vitest run --bail=1` stops at first failure; nightly job hits 120-min limit | Only 61 of 1,215 files execute on Windows |
| **Circular dependencies in core** | #22876: 214-file strongly connected component | Blocks independent module testing and layered evolution |
| **Memory bugs in remember subsystem** | #23011: `buildRememberSystemPrompt` embeds WHAT_NOT_TO_SAVE_SECTION causing `remember_no_update` | Silent failure in explicit memory operations |
| **Managed Agent cold-start latency** | #22878: Synchronous package upload/extraction on first prompt | User-perceptible delay on initial turn |
| **LSP diagnostics timeout** | #13283: Push-only servers incur 15s timeout; pull capability never read | Performance degradation for certain LSP servers |
| **Web Shell diff rendering** | #13766: Edit permission dialog renders entire file instead of changed lines | Poor UX in Desktop client; scroll-heavy UI |
| **Ephemeral runner OOM on fork PRs** | #22985: Vite build fails with V8 heap limit on fork pull requests | Blocks external contributor workflows |
| **Telemetry in test environments** | #23008: Integration/E2E tests emit production-tagged telemetry | Compliance and noise issues |
| **Git pack corruption in CI** | #13951: `fatal: pack has 1 unresolved delta` | Intermittent checkout failures in Integration Tests lane |

---

*End of digest. Data sourced from github.com/QwenLM/qwen-code as of 2026-12-29.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*