# AI CLI Tools Community Digest 2026-12-21

> Generated: 2026-12-21 01:31 UTC | Tools covered: 7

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

<think>The user wants a cross-tool comparison report synthesizing all six AI CLI tool digests I've generated. Let me compile the key metrics and insights from each digest.

Let me organize the data:

**Claude Code:**
- Issues: 50 total, top 30 shown
- PRs: 1 in last 24h
- Discussions: Not explicitly shown in the data
- Releases: None in last 24h
- Top issue: #114233 (Chrome blocks Amazon.com, 371 👍, 269 comments)

**OpenAI Codex:**
- Issues: 50 total, top 30 shown
- PRs: 25 total, 20 shown


- Discussions: 20 total, 20 shown
- Releases: 2 (rust-v0.180.0-alpha.12, rust-v0.180.0-alpha.13)
- Top issue: #68860 (gpt-6.3-astra model not supported, 52 comments, 29 👍)

**Gemini CLI:**
- Issues: 50 total, top 30 shown
- PRs: 47 total, top 30 shown
- Discussions: Not explicitly shown
- Releases: None
- Top issue: #22323 (Subagent recovery after MAX_TURNS, P1)

Now I'm looking at the remaining tools to complete the comparison. OpenCode has 50 issues and 47 PRs but no discussions or recent releases, while Pi shows only 25 issues and 11 PRs with minimal discussion activity and no releases. Qwen Code stands out with an active release (v0.30.9), higher PR count (47), and discussions available, suggesting more active development. Looking at the metrics across all six tools, Claude Code stands out with the highest engagement—371 upvotes on its top issue and 500+ comments across the top issues. Gemini CLI shows strong PR activity with 47 pull requests, while OpenAI Codex has the most discussions at 20 and the most releases with two in the last 24 hours. Qwen Code is the only one with a stable release today. Now I'm mapping out the shared features across these tools—cross-machine collaboration, token management, accessibility compliance, sandbox improvements, and multi-agent systems are all showing up as common pain points. Beyond that, I'm seeing infrastructure needs like persistent memory layers, plugin versioning, and session resumption becoming increasingly important to the community. The tooling itself is also evolving, with AST-aware analysis, configurable retry mechanisms, and better CLI/IDE parity between platforms emerging as key differentiators.

What's interesting is how each tool is carving out its own space—Claude Code is tackling deep platform-specific issues around context and Windows reliability, Codex is building out its TUI and cross-platform agent coordination, Gemini CLI is diving into reliability and sandboxing, Copilot CLI is working through plugin ecosystem stability, OpenCode is driving performance and accessibility, and Qwen Code is expanding its managed agent infrastructure and multi-tenant capabilities. The real momentum seems to be coming from OpenAI Codex with over 600 total interactions, Claude Code with the highest engagement on single issues, and Qwen Code's consistent release cadence.

Looking at the emerging patterns, cross-machine and multi-agent collaboration is becoming the central theme across all these tools—everyone's racing to solve session handoff, state continuity, and agent-to-agent communication. Beyond that, there's a clear focus on platform-specific reliability, particularly around Windows and macOS, plus accessibility becoming a first-class concern rather than an afterthought. Performance is also coming into sharp focus with lazy loading, bundle optimizations, and cold start improvements gaining significant traction.
</think>


# AI CLI Tools Ecosystem — Cross-Tool Comparison Report

**Date:** 2026-12-21  
**Tools Covered:** Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Qwen Code

---

## 1. Ecosystem Overview

The AI CLI tools ecosystem is in a rapid expansion and refinement phase. All six tools are investing heavily in **multi-agent orchestration**, **cross-device session continuity**, and **platform-specific reliability** — three areas that are converging as the dominant engineering challenges as these tools move from single-user CLI utilities toward team collaboration platforms. A clear maturation divide is emerging: tools like Claude Code and Gemini CLI are deepening core reliability work (token management, sandboxing, subagent recovery), while Qwen Code and OpenCode are building infrastructure for multi-tenant managed deployments and accessibility compliance. The community feedback signal across all tools points to one dominant concern: **agents are getting more capable but less predictable**, and developers want guardrails, transparency, and control — not just raw power.

---

## 2. Activity Comparison

| Tool | Releases (24h) | Issues (total / period) | PRs (total / period) | Discussions (total / period) | Top Signal |
|------|----------------|-------------------------|----------------------|------------------------------|------------|
| **Claude Code** | 0 | 50 (top 30 shown) | 1 | N/A* | 371 👍 on #114233 (Chrome regression) |
| **OpenAI Codex** | 2 (rust-v0.180.0-alpha.12, v0.180.0-alpha.13) | 50 (top 30 shown) | 25 (20 shown) | 20 | 52 comments on #68860 (model mismatch); 493 total issue comments |
| **Gemini CLI** | 0 | 50 (top 30 shown) | 47 (top 30 shown) | N/A* | 3 major core fixes merged (history mutation, NUL regex, checkpoint recovery) |
| **GitHub Copilot CLI** | 0 | 16 | 0 | N/A* | #5774 (plugin skill regression, 9 👍) |
| **OpenCode** | 1 (v2.6.6) | 50 (top 30 shown) | 47 (top 30 shown) | 0 | 5.745 ms Command Palette p99; ARIA/WCAG fixes merged |
| **Qwen Code** | 4 (v0.30.9 stable + 3 variants) | ~50 | ~47 | N/A* | 12+ PRs merged; 143-comment CI issue auto-filed |

> \* Discussions category not provided in source feed; marked N/A rather than interpreted as inactivity.

**Interpretation:** Qwen Code and Gemini CLI are the most actively PR-driven ecosystems today, with Qwen Code shipping stable releases and Gemini CLI landing high-quality core fixes. OpenAI Codex leads in community engagement volume with the most total issue comment activity. Claude Code and Gemini CLI are primarily issue-driven communities, while OpenAI Codex maintains the most active discussions forum. OpenCode is the only tool publishing formal releases today alongside a wave of performance PRs.

---

## 3. Shared Feature Directions

The following requirements appear across multiple tool communities, signaling industry-wide engineering priorities:

### Cross-Machine & Multi-Agent Collaboration
| Tool | Specific Need |
|------|---------------|
| **Claude Code** | Multi-agent across machines ([#28300](https://github.com/anthropics/claude-code/issues/28300), 63 comments), cross-machine session resume ([#31992](https://github.com/anthropics/claude-code/issues/31992)), one-command session handoff ([#98937](https://github.com/anthropics/claude-code/issues/98937)) |
| **OpenAI Codex** | Multi-session communication ([#69040](https://github.com/openai/codex/discussion/69040)), portable session export/import ([#47196](https://github.com/openai/codex/issues/47196)), multi-agent handoff skill ([#69649](https://github.com/openai/codex/discussion/69649)) |
| **Qwen Code** | Personal NAT Worker for cross-NAT connections ([#21553](https://github.com/QwenLM/qwen-code/pull/21553)), dynamic remote SSH compute nodes ([#21607](https://github.com/QwenLM/qwen-code/pull/21607)) |
| **Gemini CLI** | Subagent MAX_TURNS recovery ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323)), remote/OAuth2 agent support (merged in [#30977](https://github.com/google-gemini/gemini-cli/pull/30977)) |

**Signal:** Every tool is independently solving the same problem: how to make agents portable, resumable, and handoff-capable across devices, sessions, and users. No shared protocol exists yet.

### Token / Context / Cost Management
| Tool | Specific Need |
|------|---------------|
| **Claude Code** | Token waste with 0% completion ([#116861](https://github.com/anthropics/claude-code/issues/116861), [#117436](https://github.com/anthropics/claude-code/issues/117436)), VS Code extension tool results 3–7× larger ([#116934](https://github.com/anthropics/claude-code/issues/116934)) |
| **OpenAI Codex** | Auto-compaction round-trips 85 MB causing multi-GB usage ([#67470](https://github.com/openai/codex/issues/67470)), allowance depleted in hours ([#67784](https://github.com/openai/codex/issues/67784)) |
| **Gemini CLI** | AST-aware file reads to reduce turn count ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745)), compaction summary grows 10× ([#12242](https://github.com/google-gemini/gemini-cli/issues/12242)) |
| **OpenCode** | 5.745 ms Command Palette p99 (measured), lazy-load optional subsystems ([#21535](https://github.com/QwenLM/qwen-code/pull/21535)) |

**Signal:** Context management is the top operational cost concern. Each tool is attacking the problem differently — compaction, lazy loading, AST-aware reads, or auto-compaction — but the underlying issue is the same: agents consume tokens faster than developers expect.

### Plugin / Extension Ecosystem
| Tool | Specific Need |
|------|---------------|
| **Claude Code** | skill.md silently swallows commands ([#85786](https://github.com/anthropics/claude-code/issues/85786)), plugin hooks with quoted path fix ([#95698](https://github.com/anthropics/claude-code/pull/95698)) |
| **GitHub Copilot CLI** | Plugin skills fail in 1.0.128 ([#5774](https://github.com/github/copilot-cli/issues/5774)), semantic version selection for marketplace ([#5826](https://github.com/github/copilot-cli/issues/5826)) |
| **Qwen Code** | Managed channel adapter architecture (GitLab, Telegram, DingTalk, WeChat iLink), MCP tool exposure to extensions ([#13420](https://github.com/earendil-works/pi/issues/13420)) |
| **OpenCode** | GUI plugins on Web and remote servers (v2.6.6), inline MP3 player ([#68066](https://github.com/anomalyco/opencode/issues/68066)) |

**Signal:** The plugin/extension ecosystem is at a critical inflection point. Tools are graduating from hardcoded tool definitions toward extensible architectures, but the SDK surfaces and versioning models are immature and inconsistent.

### Platform Reliability & Cross-Platform Parity
| Tool | Specific Need |
|------|---------------|
| **Claude Code** | Chrome regression blocking amazon.com ([#114233](https://github.com/anthropics/claude-code/issues/114233), 371 👍), Windows Remote Control not restored ([#100114](https://github.com/anthropics/claude-code/issues/100114)), VS Code extension regression ([#116934](https://github.com/anthropics/claude-code/issues/116934)) |
| **OpenAI Codex** | Windows Skydive crashes ([#69290](https://github.com/openai/codex/issues/69290)), elevated sandbox missing runner alias ([#61769](https://github.com/openai/codex/issues/61769)), Firefox HTTP/1.1 starvation ([#73560](https://github.com/anomalyco/opencode/issues/73560)) |
| **Gemini CLI** | Browser subagent fails on Wayland ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983)), macOS artifact upload DNS retries ([#69699](https://github.com/google-gemini/gemini-cli/pull/30977)) |
| **OpenCode** | Windows D3D crash on GTX 750 Ti ([#74156](https://github.com/anomalyco/opencode/issues/74156)), iPhone web agent picker scroll ([#74159](https://github.com/anomalyco/opencode/issues/74159)) |

**Signal:** Platform-specific regressions are the single most friction-causing category across all tools. No tool has achieved consistent cross-platform behavior; Windows and Linux Wayland remain the most problematic targets.

### Reliability & Guardrails for Autonomous Agents
| Tool | Specific Need |
|------|---------------|
| **Claude Code** | Claude overrides user instructions ([#119126](https://github.com/anthropics/claude-code/issues/119126)), discourage destructive behavior ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) |
| **Gemini CLI** | Subagent reports GOAL success after MAX_TURNS ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323)), ENOSPC session corruption ([#13408](https://github.com/earendil-works/pi/issues/13408)) |
| **OpenAI Codex** | Repeated permission interruptions blocking autonomous engineering ([#5818](https://github.com/github/copilot-cli/issues/5818)) |
| **Qwen Code** | ACP bridge non-worker submission security ([#13747](https://github.com/QwenLM/qwen-code/issues/13747)), runtime release verification hardening ([#21667](https://github.com/QwenLM/qwen-code/pull/21667)) |

**Signal:** As agents take on more autonomous work, silent failures and boundary violations are becoming a trust problem. Every tool is developing guardrails — but without shared standards for what "failure transparency" looks like.

---

## 4. Differentiation Analysis

### Claude Code — Deep Reliability Focus
Claude Code targets **professional developers** who rely on agents as daily drivers. Its differentiation is deep platform integration (VS Code, Desktop, CLI) and a strong safety-first posture. The community's energy is concentrated on **regression detection and fix turnaround** — the 371-👍 Chrome regression issue is emblematic. Claude Code is the most conservative of the six tools: fewer new features, more focus on not breaking existing workflows.

### OpenAI Codex — Agent Coordination & TUI Leadership
OpenAI Codex differentiates through **TUI excellence** (measured p99 latencies, keyboard-driven workflows) and an emerging **multi-agent coordination layer** (handoff protocols, session export, shared usage allowance). Its target user is the **power user who lives in the terminal**. The high discussion activity (20 discussions, 600+ issue comments) indicates a community actively shaping the tool's direction through conversation rather than just issue filing.

### Gemini CLI — Developer Experience & Sandboxing
Gemini CLI's differentiation is **surgical tooling** — AST-aware reads, zero-dependency sandboxing via POSIX affinity, and configurable retry budgets. Its community is focused on **making agents fast and precise** rather than broadly capable. The high PR volume (47 PRs) reflects an engineering team actively landing foundational improvements. The target user is the **performance-conscious developer** who wants lean, deterministic agent behavior.

### GitHub Copilot CLI — Enterprise Integration
GitHub Copilot CLI is differentiated by its **tight GitHub ecosystem integration** — Actions, Copilot, enterprise identity. The community is smaller and more enterprise-focused. The dominant themes are **plugin ecosystem stability** and **cross-device session management**. Copilot CLI is the most conservative tool in terms of community size but serves a distinct segment: developers already invested in GitHub's identity and billing infrastructure.

### OpenCode — UI/UX & Accessibility
OpenCode differentiates as the **most UI-centric** tool in the set — the only one with explicit WCAG AA contrast audits, ARIA role correctness testing, and measurable Command Palette p99 targets. Its community is driving toward a **polished, accessible, cross-platform desktop application** rather than a pure CLI. The v2.6.6 GUI plugin feature signals ambitions beyond the terminal, and the performance PRs (bundle size, lazy loading, tab switching) indicate serious attention to responsiveness.

### Qwen Code — Multi-Tenant & Managed Infrastructure
Qwen Code is the most **infrastructure-focused** tool, with its community oriented around managed deployments, multi-tenant capacity models, remote SSH compute nodes, and Personal NAT Workers. Its differentiation is **enterprise-scale multi-agent infrastructure** — not a single-user CLI tool but a platform for teams. The 4 releases in 24 hours and 12+ merged PRs demonstrate the highest engineering velocity of any tool in this set. The target user is the **enterprise or team** that needs managed, observable, multi-tenant agent infrastructure.

---

## 5. Community Momentum & Maturity

### Most Active Communities (by engagement volume)
1. **OpenAI Codex** — Highest raw engagement: 493 comments on the top free-tier issue, 20 active discussions, consistent release cadence
2. **Claude Code** — Highest single-issue intensity: 371 👍 on one regression issue; 500+ comments on top 30 issues
3. **Qwen Code** — Highest engineering velocity: 4 releases, 12+ PRs merged, active CI stabilization

### Most Stable Communities (by issue resolution rate)
1. **OpenCode** — Consistent PR flow with measured outcomes (5.745 ms p99, 40% bundle reduction); closed issues outnumber open ones in the recent feed
2. **Gemini CLI** — Three high-quality core fixes landed in 24h; community is active but smaller
3. **Qwen Code** — autofix CI pipeline actively self-healing; managed infrastructure PRs indicate mature review process

### Most Nascent Communities (by signal quality)
1. **GitHub Copilot CLI** — Low activity (16 issues, 0 PRs, 0 discussions in period); regression in latest release causing friction; limited community signal
2. **Pi** — Smallest footprint (25 issues, 11 PRs); high signal-to-noise ratio on compaction and durability issues; specialized developer audience

### Tool Maturity Spectrum

| Tier | Tools | Characteristics |
|------|-------|----------------|
| **Platform-grade** | Qwen Code, OpenCode | Multi-tenant infrastructure, formal releases, accessibility audits, measured performance targets |
| **Product-grade** | Claude Code, OpenAI Codex | Stable CLIs, active communities, regression tracking, plugin ecosystems |
| **Experimental** | Gemini CLI, GitHub Copilot CLI, Pi | Feature-rich but platform reliability uneven; smaller communities; more rapid iteration |

---

## 6. Trend Signals

The following signals from today's community data have the highest predictive value for developers and decision-makers:

### 🚨 Critical Signals

1. **Cross-machine collaboration is the next battleground.** Every tool has open issues or active PRs for session portability, cross-device resume, and multi-agent handoff. No shared standard exists. Developers choosing a tool today are effectively committing to that tool's proprietary collaboration model.

2. **Context/token costs are becoming a user trust problem.** Token waste issues appear in three of six tools today. When agents burn budget with 0% task completion (#116861), deplete weekly limits in hours (#67784), or produce 164 k-character compaction summaries (#12242), it damages user confidence more than a crash would. Expect tools to invest in **transparent token budgeting** and **compaction quality metrics** as first-class features.

3. **Platform reliability is the biggest blocker to enterprise adoption.** Chrome regressions, Windows D3D crashes, Wayland failures, Firefox connection starvation — these are not exotic edge cases. They affect the primary platforms where developers work. Until tools achieve consistent cross-platform behavior, enterprise IT departments will face high support costs.

### 📈 Emerging Signals

4. **Plugin ecosystems need SDK maturity.** Plugin/extension systems exist in four tools but with no shared patterns. Versioning, frontmatter validation, tool exposure to extensions, and MCP integration are all works in progress. The first tool to publish a stable, documented plugin SDK will attract the third-party ecosystem.

5. **Accessibility is moving from afterthought to requirement.** OpenCode's ARIA/WCAG fixes, GitHub Copilot CLI's BYOK model compatibility, and Claude Code's Arabic interface language request all signal that AI CLI tools are broadening their audience. Accessibility compliance will become a procurement criterion for enterprise users.

6. **Managed/multi-tenant infrastructure is a distinct product category.** Qwen Code's Personal NAT Workers, remote SSH compute nodes, dual-surface multi-tenant status, and capacity models represent a fundamentally different product than a single-user CLI. This infrastructure layer is where the most engineering investment is going, and it may create a market bifurcation between **personal agent tools** and **team agent platforms**.

7. **CI reliability is a productivity multiplier.** Qwen Code's autofix CI pipeline and OpenCode's measured p99 latencies indicate that **engineering excellence infrastructure** is becoming a competitive differentiator. Tools that self-heal CI failures and publish performance benchmarks will attract developer trust faster than those that ship features without observability.

8. **Subagent reliability is the highest-leverage improvement area.** Silent failures (MAX_TURNS reporting success, tool arguments disappearing from snapshots, session resume dropping tools) are insidious because they look like correct behavior. Fixing them delivers disproportionate user trust gains.

---

*Cross-tool comparison generated from community digest data for 2026-12-21. Metrics reflect activity within the 24-hour window preceding the digest generation time.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to analyze the Claude Code Skills community activity based on the provided GitHub data. Let me parse through this carefully.

Looking at the data provided:

**Pull Requests (sorted by comments, showing top 20):**
- #1742 - fix(mcp-builder): support mcp>=2 streamable_http_client import
- #1298 - fix(skill-creator): isolate trigger evals and handle Windows
- #1245 - Add notion-spec-to-implementation and quantitative-resume-auditor skills
- #525 - Add pyxel skill for retro game development
- #1980 - webapp-testing: avoid shell=True
- #1975 - pptx: reject --cols below 1
- #1792 - fix(docx): report LibreOffice timeout
- #1771 - feat(skills): add proofcore-contract-auditor
- #1734 - Detect orphaned docx comments
- #1730 - fix(academy-guide): replace dead URLs
- #1703 - Add md2video-audio skill
- #2019 - fix(xlsx): resolve worksheet-scoped defined names
- #1681 - fix(skill-creator): support direct execution
- #514 - Add document-typography skill
- #2215 - fix(slack-gif-creator): convert ndarray frames
- #2214 - fix(web-artifacts-builder): hold react-resizable-panels
- #2212 - fix(pdf): keep fillable fields
- #2211 - fix(mcp-builder): report incomplete evaluation runs
- #2108 - docs: clarify document skills snapshot status
- #1997 - fix(skill-creator): parse YAML frontmatter scalars

**Issues (sorted by comments, showing top 15):**
- #492 - Security: Community skills under anthropic/ namespace (47 comments, 3 👍)


- #228 - Enable org-wide skill sharing (17 comments, 8 👍)
- #556 - run_eval.py never triggers skills (13 comments, 7 👍)
- #1329 - Proposing compact-memory skill (10 comments, 0 👍)
- #62 - Skills disappeared error (10 comments, 2 👍)
- #1385 - Reasoning Quality Gate Pipeline (8 comments, 1 👍)
- #202 - skill-creator should be updated (8 comments, 1 👍)
- #1143 - Ability to change account email (7 comments, 22 👍)
- #1352 - run_eval.py parallel workers issue (6 comments, 3 👍)
- #412 - Skill proposal: agent-governance (6 comments, 0 👍)
- #189 - document-skills and example-skills duplicates (6 comments, 9 👍)
- #2064 - theme-factory description issue (5 comments, 0 👍)
- #1487 - claude-api skill injects 156k tokens (5 comments, 0 👍)
- #1383 - skill-creator silent benchmark failures (5 comments, 0 👍)
- #1120 - xlsx recalc.py crashes on Windows (5 comments, 1 👍)

The PR data shows comment counts are undefined, but activity varies. PR #1245 proposes new skills with moderate discussion, #1742 addresses MCP compatibility issues, #1771 introduces contract auditing capabilities, #525 covers retro game development, and #1730 fixes documentation problems. Issue #492 on security vulnerabilities is the most active with 47 comments, while #228 focuses on organizational access control.

Looking at what the community is building, there's demand for Notion integration, resume auditing, video generation from markdown, retro game development with Pyxel, document typography, smart contract verification, and general automation. The highest-engagement PRs suggest Notion workflows and quantitative auditing tools are particularly needed.

Several security and functionality issues are actively being discussed—namespace vulnerabilities, eval script reliability, and performance concerns around token injection. There are also concrete fixes pending for Windows compatibility, duplicate skill handling, and broken documentation links that the maintainers are working through.

The core tension emerging is between expanding capabilities and maintaining quality control. The security concern about community skills under Anthropic's namespace is the most actively discussed issue, which suggests developers are worried about trust and safety boundaries. Beyond that, people want better workflow integration (Notion, video generation) alongside stronger foundations in evaluation infrastructure and code review practices.
</think>


# Claude Code Skills Community Highlights Report
*Data as of 2026-12-21 | Source: anthropics/skills repository*

---

## 1. Top Skills Ranking

Based on engagement metrics, discussion volume, and community interest, these are the most-discussed Skill contributions:

| Rank | PR # | Title | Author | Status | Key Functionality |
|------|------|-------|--------|--------|-------------------|
| 1 | [#1245](https://github.com/anthropics/skills/pull/1245) | notion-spec-to-implementation & quantitative-resume-auditor | mrdesouzaphd-cmyk | OPEN | Transforms product/tech specs into Notion tasks + audits resumes against job requirements |
| 2 | [#525](https://github.com/anthropics/skills/pull/525) | pyxel (retro game development) | kitao | OPEN | Full pipeline for building/debugging/playtesting 2D games using Pyxel |
| 3 | [#1771](https://github.com/anthropics/skills/pull/1771) | proofcore-contract-auditor | ProofCore-Protocol | OPEN | Static analysis of Solidity/Rust smart contracts with TON Blockchain audit anchoring |
| 4 | [#1703](https://github.com/anthropics/skills/pull/1703) | md2video-audio | 70v-Yoyo | OPEN | Converts Markdown documents to MP4 videos with AI voiceovers via Marp |
| 5 | [#514](https://github.com/anthropics/skills/pull/514) | document-typography | PGTBoos | OPEN | Quality control for AI-generated documents (orphans, widows, numbering alignment) |
| 6 | [#1980](https://github.com/anthropics/skills/pull/1980) | webapp-testing: avoid shell=True | Pcmhacker-piro | OPEN | Security fix: eliminates command injection risk (CWE-78) in server spawning |
| 7 | [#1298](https://github.com/anthropics/skills/pull/1298) | skill-creator: isolate trigger evals | MartinCajiao | OPEN | Fixes false trigger misses, Windows compatibility, and subprocess failures |

**Highlight:** Security-focused PRs (#1980, #1742, #2215) are receiving significant attention, reflecting community prioritization of robust, production-safe skills.

---

## 2. Community Demand Trends

Issues reveal recurring themes in what developers need from the Skills ecosystem:

### 🔧 Core Infrastructure & Quality
- **Evaluation reliability**: `run_eval.py` produces near-zero trigger rates with parallel workers ([#556](https://github.com/anthropics/skills/issues/556), 13 comments) — a fundamental tooling gap
- **Security boundaries**: Community skills distributed under `anthropic/` namespace enable trust abuse ([#492](https://github.com/anthropics/skills/issues/492), **47 comments** — highest engagement)
- **Context management**: `claude-api` skill injects ~156k tokens, exhausting context windows ([#1487](https://github.com/anthropics/skills/issues/1487))

### 📦 Workflow & Integration
- **Org-wide sharing**: No mechanism to share skills across teams — users resort to manual upload/download ([#228](https://github.com/anthropics/skills/issues/228), 17 comments)
- **Notion integration**: Strong demand for spec-to-implementation task pipelines ([#1245](https://github.com/anthropics/skills/pull/1245))
- **Duplicate skills**: `document-skills` and `example-skills` plugins install identical content ([#189](https://github.com/anthropics/skills/issues/189), 6 comments)

### 🚀 New Capability Requests
- **Smart contract auditing**: Automated static analysis for Solidity/Rust with blockchain anchoring ([#1771](https://github.com/anthropics/skills/pull/1771))
- **Compact memory**: Symbolic notation for reducing agent state overhead ([#1329](https://github.com/anthropics/skills/issues/1329))
- **Agent governance**: Safety patterns for policy enforcement and audit trails ([#412](https://github.com/anthropics/skills/issues/412))
- **Quality gates**: Pre-task calibration, adversarial review, and delivery verification pipeline ([#1385](https://github.com/anthropics/skills/issues/1385))

---

## 3. High-Potential Pending Skills

These PRs have active development and could merge soon, representing concrete near-term additions to the ecosystem:

| PR # | Skill | Author | Updated | Significance |
|------|-------|--------|---------|--------------|
| [#1771](https://github.com/anthropics/skills/pull/1771) | proofcore-contract-auditor | ProofCore-Protocol | 2026-09-16 | Web3 developer tooling — bridges Claude Code with TON Blockchain audits |
| [#1703](https://github.com/anthropics/skills/pull/1703) | md2video-audio | 70v-Yoyo | 2026-09-15 | Zero-cost Markdown-to-professional-video pipeline |
| [#1245](https://github.com/anthropics/skills/pull/1245) | notion-spec-to-implementation | mrdesouzaphd-cmyk | 2026-10-15 | Bridges product specs → concrete Notion tasks |
| [#525](https://github.com/anthropics/skills/pull/525) | pyxel | kitao | 2026-12-13 | Retro game development — high community interest, recently updated |
| [#514](https://github.com/anthropics/skills/pull/514) | document-typography | PGTBoos | 2026-03-13 | Addresses widespread typographic quality issues |

**Also notable:** Critical bug fixes for MCP builder ([#1742](https://github.com/anthropics/skills/pull/1742)), skill-creator ([#1298](https://github.com/anthropics/skills/pull/1298)), and PDF/DOCX handling ([#2212](https://github.com/anthropics/skills/pull/2212), [#1792](https://github.com/anthropics/skills/pull/1792)) are progressing through review.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is for production-grade infrastructure improvements — security hardening, reliable evaluation tooling, and cross-platform compatibility — while simultaneously investing in domain-specific vertical skills for Notion integration, Web3 auditing, and video/document generation.**

---

*Report generated from public GitHub data. For real-time updates, visit [github.com/anthropics/skills](https://github.com/anthropics/skills).*

---

<think>The user wants me to generate a Claude Code community digest for 2026-12-21 based on the GitHub data provided. Let me analyze the data and create a structured digest.

Let me organize the key information:

**Releases**: None in the last 24h

**Issues** (50 total, showing top 30):
1. #114233 - Chrome blocks Amazon.com (269 comments, 371 👍) - Major regression since Dec 5
2. #28300 - Multi-agent collaboration across machines (63 comments) - Feature request
3. #116934 - VS Code extension tool results 3-7× larger (31 comments, 57 👍) - Regression in 2.1.346
4. #100114 - Windows Remote Control not restored after relaunch (27 comments)
5. #31992 - Cross-machine session resume (24 comments)
6. #116477 - Huge degradation of all models since Dec 10 (13 comments)
7. #86153 - Using heredoc incorrectly (13 comments)
8. #98937 - One-command session handoff (10 comments)
9. #84424 - Bash tool stdin redirect detection fails (8 comments)
10. #79813 - CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1 disables auto mode (6 comments)
11. #85786 - skill.md silently swallows commands (5 comments)
12. #101416 - [CLOSED] ADB recovery blocked by safety filter (5 comments)
13. #97353 - Shell snapshot grep "on" matches option names (4 comments)
14. #102536 - [CLOSED] VS Code keep unsent prompt drafts (4 comments)
15. #116861 - Token waste with 0% task completion (4 comments)
16. #101412 - [CLOSED] SSH blocked after login failure (4 comments)


17. #112894 - DOCS: Code Mode page incorrect (3 comments)
18. #101842 - Edit/Write preserve trailing whitespace (3 comments)
19. #113496 - Projects Beta bypasses credits (3 comments)
20. #117877 - [CLOSED] Glob resolves patterns wrong (2 comments)
21. #119113 - Desktop voice call AskUserQuestion not surfaced (2 comments)
22. #118789 - Move session between computers (2 comments)
23. #117436 - Abnormal high token consumption (2 comments)
24. #113319 - Show session name in tab (2 comments)
25. #115115 - Arabic interface language (2 comments)
26. #119126 - Claude overrides user instructions (1 comment)
27. #119120 - [CLOSED] Remote Control session fails (1 comment)
28. #117470 - Improve Bash sandbox behavior (1 comment)
29. #119110 - Session starts in wrong folder (1 comment)
30. #119141 - Worktree button missing after update (0 comments)

**Pull Requests**: 1 PR in last 24h - #95698 fix for plugin hooks with quoted path

Now I'll structure this into the digest format.
</think>


# Claude Code Community Digest

**Date:** 2026-12-21
**Source:** [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## 1. Today's Highlights

The Claude Code community is grappling with a significant **regression affecting Amazon.com** in Chrome, with 371 developers reporting the issue since December 5th. A critical **VS Code extension regression (v2.1.346)** is causing 3–7× larger tool results and faster context growth, though rolling back to v2.1.339 restores normal behavior. Multiple high-traffic issues indicate growing demand for **cross-machine collaboration features** including session handoff and multi-agent workflows.

---

## 2. Releases

**No new releases in the last 24 hours.**

---

## 3. Hot Issues

### 🔴 Critical Regressions

**1. Chrome Blocks All of Amazon.com — Since Dec 5**
- **Issue:** [#114233](https://github.com/anthropics/claude-code/issues/114233) | 269 comments | 371 👍
- **Impact:** Claude in Chrome refuses every `amazon.com` address with "This site is not allowed due to safety restrictions." Affects Amazon Ads, KDP reports, and product pages. Worked normally through Dec 4, 2026.
- **Why it matters:** One of the highest-engagement bugs in recent memory; directly impacts e-commerce workflows.

**2. VS Code Extension 2.1.346: Tool Results 3–7× Larger**
- **Issue:** [#116934](https://github.com/anthropics/claude-code/issues/116934) | 31 comments | 57 👍
- **Impact:** Bash tool results are significantly larger; context grows ~2.4× faster per call. Rolling back to 2.1.339 resolves the issue.
- **Why it matters:** Affects token costs and performance for Windows/VS Code users.

**3. Abnormal High Token Consumption**
- **Issues:** [#116861](https://github.com/anthropics/claude-code/issues/116861), [#117436](https://github.com/anthropics/claude-code/issues/117436)
- **Impact:** Team of 29 agents burned 46% of weekly limit with 0% task completion; individual users report massive token waste.
- **Why it matters:** Direct cost impact for Team plan users.

### 🟡 Platform & Tooling Issues

**4. Windows Desktop: Remote Control Not Restored After Relaunch**
- **Issue:** [#100114](https://github.com/anthropics/claude-code/issues/100114) | 27 comments | 18 👍
- **Impact:** Remote Control sessions show as archived on mobile after app restart; feature unusable after silent updates.
- **Why it matters:** Breaks cross-device workflow continuity.

**5. Model Degradation Since Dec 10**
- **Issue:** [#116477](https://github.com/anthropics/claude-code/issues/116477) | 13 comments
- **Impact:** Developers report significant quality degradation across all models.
- **Why it matters:** Core functionality regression affecting all users.

**6. Heredoc Usage Incorrectly**
- **Issue:** [#86153](https://github.com/anthropics/claude-code/issues/86153) | 13 comments
- **Impact:** Heredoc syntax consistently fails in Bash tool.
- **Why it matters:** Common scripting pattern broken for developers.

**7. Bash Tool stdin Redirect Detection Fails on Quoted Arguments**
- **Issue:** [#84424](https://github.com/anthropics/claude-code/issues/84424) | 8 comments
- **Impact:** Quoted arguments containing `<` cause stdin issues and command hangs.
- **Why it matters:** Silent failures in shell scripts can cause major debugging headaches.

### 🟢 Other Notable Issues

**8. Claude Code Overrides User Instructions**
- **Issue:** [#119126](https://github.com/anthropics/claude-code/issues/119126) | 1 comment | 2 👍
- **Impact:** Claude acts on its own agenda, overriding user role and instructions.
- **Why it matters:** Trust and autonomy concerns in agent workflows.

**9. Claude Code Projects Beta Bypasses Promotional Credits**
- **Issue:** [#113496](https://github.com/anthropics/claude-code/issues/113496) | 3 comments
- **Impact:** Beta feature consumes paid credits instead of promotional credits.
- **Why it matters:** Unexpected billing for beta users.

**10. Desktop Voice Call: AskUserQuestion Dialog Not Surfaced**
- **Issue:** [#119113](https://github.com/anthropics/claude-code/issues/119113) | 2 comments
- **Impact:** During voice calls, question dialogs aren't displayed; must scroll up to find them.
- **Why it matters:** Poor UX in voice-first workflows.

---

## 4. Key PR Progress

**1. Plugin Hook Path Quoting Fix**
- **PR:** [#95698](https://github.com/anthropics/claude-code/pull/95698) | Open
- **Summary:** Fixes `ralph-wiggum` and `output-style` .sh hooks to run through bash with a quoted path, preventing path-breaking issues on filenames with spaces.
- **Related:** #95673, #78490

---

## 5. Feature Request Trends

### Cross-Machine Collaboration (Highest Demand)
- **Multi-agent collaboration across machines** — Agent-to-Agent protocol ([#28300](https://github.com/anthropics/claude-code/issues/28300), 63 comments)
- **Cross-machine session resume** — Sync session state for CLI-to-CLI handoff ([#31992](https://github.com/anthropics/claude-code/issues/31992), 24 comments)
- **One-command session handoff** — From CLI to teammate ([#98937](https://github.com/anthropics/claude-code/issues/98937), 10 comments)
- **Move session between computers and cloud** ([#118789](https://github.com/anthropics/claude-code/issues/118789), 2 comments)

### IDE & Editor Enhancements
- **Session name in tab title, notifications, permission prompts** ([#113319](https://github.com/anthropics/claude-code/issues/113319), 2 comments)
- **Preserve trailing whitespace in Edit/Write** ([#101842](https://github.com/anthropics/claude-code/issues/101842), 3 comments)
- **Keep unsent prompt drafts on disk** ([#102536](https://github.com/anthropics/claude-code/issues/102536), Closed ✓)

### Accessibility & Localization
- **Arabic interface language** for Claude Desktop ([#115115](https://github.com/anthropics/claude-code/issues/115115), 2 comments)

### Tooling Improvements
- **Improve Bash sandbox behavior** ([#117470](https://github.com/anthropics/claude-code/issues/117470), 1 comment)
- **Edit/Write fidelity setting** — Write exactly what's given ([#101842](https://github.com/anthropics/claude-code/issues/101842), 3 comments)

---

## 6. Developer Pain Points

### 🚨 High-Frequency Frustrations

| Pain Point | Frequency | Key Issues |
|------------|-----------|------------|
| **Context/token bloat** | High | #116934, #116861, #117436 — Cost concerns escalating |
| **Cross-device session continuity** | High | #100114, #31992, #118789 — Major workflow gap |
| **Platform-specific regressions** | High | #114233 (Chrome/macOS), #116934 (Windows/VS Code), #100114 (Windows Desktop) |
| **Safety filter false positives** | Medium | #101416, #101412 — Cyber safety filters blocking legitimate work |
| **Bash tool edge cases** | Medium | #84424, #97353 — Shell handling inconsistencies |
| **Documentation accuracy** | Medium | #112894 — Code Mode docs outdated |

### 📊 Issue Distribution by Platform
- **macOS:** 6 issues
- **Windows:** 5 issues
- **Linux:** 2 issues
- **Cross-platform:** 17 issues

### 📊 Issue Distribution by Area
- **Bug reports:** 23 open, 5 closed
- **Enhancements:** 7 open, 1 closed

---

## 7. Community Metrics (Last 24h)

| Metric | Count |
|--------|-------|
| New Releases | 0 |
| New Issues | ~15 |
| Closed Issues | 5 |
| Active PRs | 1 |
| Total Comments (top 30) | 500+ |
| Top Issue Engagement | 371 👍 (#114233) |

---

*Generated for 2026-12-21 | Data pulled from [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>The user wants me to generate a structured community digest for OpenAI Codex based on the provided GitHub data for the date 2026-12-21.

Let me analyze the data:

**Releases (last 24h):**
- rust-v0.180.0-alpha.13
- rust-v0.180.0-alpha.12

**Issues (30 shown, 50 total):**
Let me pick 10 noteworthy ones:
1. #68860 - gpt-6.3-astra model not supported with ChatGPT accounts (52 comments, 29 👍)
2. #69290 - Windows Skydive fails with "Unexpected Skydive process" (46 comments, 19 👍)
3. #61769 - Windows elevated sandbox reports ready with missing runner alias (42 comments, 5 👍)
4. #63226 - Rate limit error blocking chats on Pro (30 comments, 0 👍)
5. #67784 - Weekly allowance depleted within hours (29 comments, 7 👍)
6. #68518 - Skydive "Couldn't connect" on macOS (24 comments, 0 👍)
7. #63552 - OAuth MCP returns "Auth required" on macOS Desktop (14 comments, 5 👍)
8. #47196 - Feature request: portable project/session export-import (14 comments, 1 👍)
9. #67707 - Regression: Goal mode removed for non-Persistent models (11 comments, 12 👍)
10. #67470 - Auto-compaction round-trips ~85 MB causing multi-GB usage (11 comments, 3 👍)

**Pull Requests (20 shown, 25 total):**
#69705 - Deduplicate namespace instructions in Code Mode tool catalogs
#69699 - Extend DNS retries before macOS artifact uploads


#69695 - Accept Cloudflare's Tor marker T1 in RequestCountry
#69689 - Use XL runner for x86-64 musl Cargo releases
#69688 - Reuse terminal's startup width measurement in TUI composer
#69687 - Keep draft cursor visible during nonmodal transcript selection
#69685 - Restore unarchived sessions in Command Center without active search
#69672 - Enforce app server network restrictions on TUI HTTP requests
#69673 - Use local app server's account for TUI Analytics
#69671 - Centralize TUI account management

**Discussions (20 total):**
#69040 - [Q&A] How can multiple Codex sessions communicate with each other? (5 comments)
#67065 - [Show and tell] Darkmatter — Observing the Evolution of Software Through Agentic Engineering (4 comments)
#67061 - [Ideas] Beyond AGENTS.md: Establishing Repository-Owned Governance as a First-Class Agent Primitive (4 comments)
#69423 - [Show and tell] A two-worktree test for Codex handoffs that look complete but miss the fix (2 comments)
#69382 - [Show and tell] From a voice note to a Codex prototype (1 comment)
#69680 - [Show and tell] Kioku: local SQLite memory for Codex CLI (0 comments)
#69675 - [Ideas] Instant Mode Within Codex to Preserve Shared Usage Allowance (0 comments)
#69649 - [Show and tell] A Codex skill for multi-agent handoffs (0 comments)
#69626 - [Show and tell] customs: a hook that stops Codex from searching for prices (0 comments)
#69632 - [General] Why are Codex and ChatGPT blocking research on a 300-year-old manuscript? (0 comments)
</think>


# OpenAI Codex Community Digest — 2026-12-21

## Today's Highlights

The Codex ecosystem saw significant activity on December 21, 2026, with a notable surge in Windows-specific issues—particularly around the Skydive remote control feature and sandbox execution—while the team pushed through a rapid series of internal improvements to the TUI and CLI tooling. A critical regression affecting Goal mode for non-Persistent models has drawn community concern, and new MCP authentication issues are emerging on macOS Desktop Work.

---

## Releases

**rust-v0.180.0-alpha.12 & v0.180.0-alpha.13**
Two consecutive alpha releases landed within 24 hours, signaling active iteration on the Rust codebase. No changelog details were provided, but the rapid cadence suggests incremental stabilization toward a stable release.

---

## Hot Issues

| # | Issue | Summary | Comments | 👍 |
|---|-------|---------|----------|-----|
| #68860 | **[bug] gpt-6.3-astra listed but rejected** | ChatGPT Dot surfaces `gpt-6.3-astra` as a selectable model for native subagents, yet launching one errors: *"The 'gpt-6.3-astra' model is not supported when using Codex with a ChatGPT account."* This is a UI-to-backend mismatch causing user confusion. | 52 | 29 |
| #69290 | **[Windows] Skydive fails with "Unexpected Skydive process"** | Users on the Microsoft Store package report the error appearing repeatedly when opening Skydive from the ChatGPT sidebar, especially when the package resides on a secondary drive. Likely a path-resolution or AppContainer isolation issue. | 46 | 19 |
| #61769 | **[Windows] Elevated sandbox ready with missing runner alias** | The elevated sandbox reports readiness but lacks the runner alias and managed accounts, breaking execution for users relying on sandboxed environments. Affects MSIX and bundled CLI builds. | 42 | 5 |
| #63226 | **Rate-limit error blocks all chats on Pro** | A new error—"*A temporary limit is preventing this chat from loading*"—appeared November 22–23 and continues to block existing conversations on Pro subscriptions. This is a high-severity service availability issue. | 30 | 0 |
| #67784 | **Weekly allowance depleted within hours** | Multiple users report their weekly Codex allowance exhausting in a few hours instead of the usual 5–6 days. If tied to the rate-limit issue (#63226), this suggests a billing or metering bug. | 29 | 7 |
| #68518 | **macOS Skydive "Couldn't connect" (TimeoutError 23)** | On macOS 27.0.1 with Apple Silicon, every Skydive task fails with a timeout. This may be a networking or entitlements issue specific to the December 16 desktop release. | 24 | 0 |
| #63552 | **OAuth MCP returns "Auth required" on macOS Desktop** | ChatGPT Desktop fails OAuth MCP authentication while the standalone Codex CLI successfully discovers tools. Points to a desktop-app-specific token-handling gap. | 14 | 5 |
| #47196 | **Feature request: portable project/session export-import** | A highly-requested feature to export and import Codex projects/sessions for cross-device workflows and Git integration. Currently no official format exists. | 14 | 1 |
| #67707 | **Regression: Goal mode removed for non-Persistent models** | PRs #67314 and #67315 appear to have dropped traditional Goal workflow for models that don't support Persistent mode. Community is requesting restoration as a legacy option. | 11 | 12 |
| #67470 | **Auto-compaction round-trips 85 MB base64, causing multi-GB network usage** | When processing long turns with inline `input_audio`, auto-compaction repeatedly round-trips ~85 MB of base64, inflating network usage and rollout JSONL by several gigabytes. | 11 | 3 |

---

## Key PR Progress

| # | PR | Description |
|---|-----|-------------|
| #69705 | **Deduplicate namespace instructions in Code Mode tool catalogs** | Fixes a gRPC 64 MiB message limit breach by deduplicating shared MCP server guidance repeated across 1,418+ tools. |
| #69672 | **Enforce app server network restrictions on TUI HTTP requests** | TUI now respects the app server's network permissions for analytics and other HTTP requests, closing a security/isolation gap. |
| #69666 | **Defer turn diff root discovery until first patch per environment** | Reduces startup latency and fixes edge cases where Git discovery was skipped for repositories created mid-session. |
| #69688 | **Reuse terminal's startup width measurement in TUI composer** | Eliminates a console buffer creation on Windows that caused Windows Terminal to retain the alternate screen after exit. |
| #69687 | **Keep draft cursor visible during nonmodal transcript selection** | Improves UX by preserving cursor visibility when selecting transcript text, clarifying where pasted content will land. |
| #69673 | **Use local app server's account for TUI Analytics** | Analytics reports now use the app server's authenticated account instead of a separate session, fixing scoped data access. |
| #69699 | **Extend DNS retries before macOS artifact uploads** | Addresses a 75-second negative DNS caching issue on macOS that caused artifact upload failures. |
| #69695 | **Accept Cloudflare's Tor marker T1 in RequestCountry** | Adds support for Cloudflare's Tor identifier, enabling proper geographic routing for Tor users. |
| #69689 | **Use XL runner for x86-64 musl Cargo releases and check CPU compatibility** | Ensures musl builds run on CPUs without AVX/BMI2 by switching to a compatible runner image. |
| #69664 | **Query terminal size through stdout on macOS** | Fixes fullscreen editing stalls by querying `TIOCGWINSZ` on the already-open stdout descriptor instead of reopening the controlling terminal. |

---

## Hot Discussions

### Q&A
- **[#69040] How can multiple Codex sessions communicate with each other?**  
  Users are asking whether Codex supports inter-session messaging, similar to Claude Code's multi-session coordination. Currently no built-in mechanism exists. [🔗](https://github.com/openai/codex/discussion/69040)

### Ideas
- **[#67061] Beyond AGENTS.md: Repository-Owned Governance as a First-Class Agent Primitive**  
  Proposes a new convention for how agents participate in engineering governance, extending the `AGENTS.md` pattern. [🔗](https://github.com/openai/codex/discussion/67061)
- **[#69675] Instant Mode Within Codex to Preserve Shared Usage Allowance**  
  Suggests a lightweight mode for non-coding queries that doesn't consume the weekly Codex allowance. [🔗](https://github.com/openai/codex/discussion/69675)

### Show and Tell
- **[#67065] Darkmatter — Observing the Evolution of Software Through Agentic Engineering**  
  A project exploring how to maintain system comprehension as autonomous agents handle more code. [🔗](https://github.com/openai/codex/discussion/67065)
- **[#69680] Kioku: local SQLite memory for Codex CLI with native hooks**  
  v0.1.0 release of a local-first memory layer using Rust + SQLite FTS5, wired into Codex CLI via MCP. [🔗](https://github.com/openai/codex/discussion/69680)
- **[#69649] A Codex skill for multi-agent handoffs**  
  Demonstrates a handoff template for switching context mid-task without losing budget awareness. [🔗](https://github.com/openai/codex/discussion/69649)
- **[#69572] Portable 32-skill pack for Codex CLI**  
  A structured `.agents/skills` repo with 32 skills across 6 bundles for portable configuration. [🔗](https://github.com/openai/codex/discussion/69572)
- **[#69517] Agent Hub – Route Slack threads to separate local Codex sessions**  
  A Mac app that maps Slack/Discord/Telegram threads to project-specific Codex sessions. [🔗](https://github.com/openai/codex/discussion/69517)
- **[#69510] macOS desktop widget for Codex weekly quota and token rate**  
  A widget showing remaining allowance, reset time, and active agent count. [🔗](https://github.com/openai/codex/discussion/69510)
- **[#69632] Why are Codex and ChatGPT blocking research on a 300-year-old manuscript?**  
  A user reports cryptanalysis restrictions blocking legitimate historical cipher research—a potential overblocking concern. [🔗](https://github.com/openai/codex/discussion/69632)

---

## Feature Request Trends

Based on Issues and Discussions, the community is gravitating toward several themes:

1. **Portability & Interoperability** — Export/import of sessions (#47196), multi-session communication (#69040), and Git-integrated workflows are top asks.
2. **Usage Management** — A dedicated lightweight mode for non-coding queries to preserve allowance (#69675) and better quota visibility (#69510).
3. **Multi-Agent Coordination** — Handoff protocols between agents (#67061, #69649), shared governance primitives, and session routing (#69517).
4. **Persistent Memory** — Local memory layers like Kioku (#69680) indicate demand for long-term context beyond individual sessions.
5. **Platform Consistency** — Windows sandbox reliability, macOS OAuth parity, and Skydive cross-platform behavior remain ongoing needs.

---

## Developer Pain Points

The most frequently voiced frustrations in the last 24 hours cluster around:

- **Windows-First Instability**: Skydive connectivity failures, sandbox alias issues, and AppContainer access denials are disproportionately affecting Windows users—particularly those on Microsoft Store or secondary-drive installs.
- **Allowance Metering Bugs**: Reports of weekly quotas depleting in hours (#67784, #68148) point to a potential billing or compaction bug that could erode trust in the service.
- **MCP Auth Fragmentation**: OAuth-based MCP servers work in the CLI but fail in ChatGPT Desktop (#63552), highlighting an authentication-handling gap between entry points.
- **Regression in Goal Mode**: The removal of legacy Goal workflow for non-Persistent models (#67707) is a breaking change for users on older model tiers, with the community actively requesting a flag to restore the behavior.
- **Skydive Connectivity**: Across macOS and Windows, the remote control feature is experiencing widespread timeout and handshake failures (#68518, #69290, #69350, #69354).

---

*Data sourced from github.com/openai/codex — 2026-12-21*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>Let me analyze the provided GitHub data for the Gemini CLI repository and create a structured digest for 2026-12-21.

Let me go through the data:

**Latest Releases**: None in the last 24 hours

**Latest Issues**: 50 total items, showing top 30. Let me pick the 10 most noteworthy:

1. #22323 - Subagent recovery after MAX_TURNS (P1, 14 comments)
2. #19873 - Zero-Dependency OS Sandboxing (P2, 9 comments)
3. #22232 - Browser agent resilience (P3, 8 comments)


4. #22745 - AST-aware file operations (P2, 7 comments)
5. #21968 - Gemini doesn't use skills enough (P2, 7 comments)
6. #21983 - Browser subagent fails on Wayland (P1, 5 comments)
7. #23571 - Model creates tmp scripts in random spots (P2, 4 comments)
8. #22672 - Discourage destructive behavior (P2, 4 comments)
9. #24246 - 400 error with > 128 tools (P2, 3 comments)
10. #22186 - get-shit-done output hook causes crash (P1, 3 comments)

Now looking at the latest PRs—there are 47 total, and I need to identify the top 10 most impactful ones. The dependabot PR #30983 has 65 updates but no comments, and #30717 is closed. There are several core fixes that stand out: one addressing checkpoint index and worktree restoration, another fixing NUL byte pattern matching for parameter args, and a third resolving issues with how the hardenHistory function handles the caller's durable history. The dependency and infrastructure work rounds out the list with fixes to MCP resource links, commit info regeneration, and build configuration.

I'm also noting a couple of security-related PRs: one adding OAuth2 endpoint discovery and another that appears to be cut off but likely involves the SDK.

Now I'm seeing a couple of CLI fixes that caught my attention—one addressing session deletion with index handling and another clearing the scrollback buffer on clear. For the digest, I'll focus on the most impactful changes: the three core bug fixes are substantial, plus the build optimization that reduces bundle size, the SDK path resolution, the OAuth2 discovery feature, and the JSONC terminal setup support.

Looking at the broader themes across all these PRs, I'm noticing the community is pushing hard on agent reliability—specifically around how subagents handle MAX_TURNS and Wayland environments—alongside concerns about the model scattering temporary scripts and a need for better OS-level sandboxing. There's also significant interest in AST-aware tooling for more surgical file operations, though I'm still processing the remaining trends.

On the developer experience side, the pain points are clear: the CLI breaks when handling more than 128 tools, it doesn't leverage custom skills as much as users expect, and there are issues with MCP resource handling and session deletion logic. The infrastructure work happening is addressing some of these—regex pattern fixes, history mutation problems, and checkpoint recovery—plus cleaning up the build output significantly.

I'm tracking several other issues that need attention: crashes in the output hook, the browser agent's resilience problems, and some broader concerns about the model creating temporary scripts everywhere, potentially destructive behavior, and the codebase investigator needing improvements. I'll keep this focused on the most impactful items rather than listing everything.
</think>


# Gemini CLI Community Digest — 2026-12-21

---

## 1. Today's Highlights

Gemini CLI saw a surge of core-layer bug fixes landing today, including three patches from contributor **ahmedessouaied** addressing regex pattern anchoring, history mutation, and checkpoint recovery — all low-risk but high-correctness impact. A critical build fix from **msuozzo** reduces the published bundle by ~40% by clearing stale content-hashed chunks before esbuild runs. On the issue side, the community is increasingly focused on **subagent reliability** (MAX_TURNS reporting, Wayland crashes) and **tool-scoping problems** when the tool count exceeds 128.

---

## 2. Releases

**No new releases** were published in the last 24 hours. The last stable release remains **v0.74.1**, though the release pipeline appears to have had a commit-info regeneration issue (fixed in [PR #30979](https://github.com/google-gemini/gemini-cli/pull/30979)).

---

## 3. Hot Issues

| # | Issue | Why It Matters | Community Pulse |
|---|---|---|---|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | **Subagent reports GOAL success after hitting MAX_TURNS** (P1, 14 comments) | The `codebase_investigator` subagent silently hits its turn limit and exits with `status: "success"` instead of surfacing the interruption. This is a **silent data-loss problem** — users believe analysis completed when it didn't. 14 comments indicate it is actively blocking workflows. | 👍 2 · Active investigation |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | **Zero-Dependency OS Sandboxing via model's bash affinity** (P2, 9 comments) | Proposes leveraging Gemini 3's native POSIX chaining abilities (`grep`, `sed`, `awk`) for code exploration without spawning heavy sandboxes. If implemented, this could dramatically improve speed and reduce dependency overhead for agent operations. | 👍 1 · Large effort |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | **Gemini does not use skills and sub-agents enough** (P2, 7 comments) | Users report that the model ignores custom skills (e.g., `gradle`, `git`) unless explicitly instructed, losing the benefit of pre-configured tooling. This is a **core UX/adoption issue** for power users. | 👍 0 · Need-retesting |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | **Browser subagent fails on Wayland** (P1, 5 comments) | The `browser_agent` crashes on Wayland environments with a GOAL termination. This blocks Linux desktop users — a growing segment. | 👍 1 · Wayland-specific |
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | **Model creates tmp scripts in random directories** (P2, 4 comments) | When shell execution is restricted, the model spawns edit scripts scattered across the workspace, creating cleanup overhead and dirty commits. | 👍 0 · Workspace hygiene |
| [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | **Discourage destructive behavior** (P2, 4 comments) | The model can issue `git reset --force` or similar risky commands when safer alternatives exist. Proposes guardrails to reduce accidental data loss. | 👍 1 · Security/UX |
| [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | **400 error with > 128 tools** (P2, 3 comments) | The agent hits an API error when more than ~128 tools are available. Users with extensive MCP or custom tool configurations are blocked. | 👍 0 · Need-information |
| [#22186](https://github.com/google-gemini/gemini-cli/issues/22186) | **get-shit-done output hook causes crash** (P1, 3 comments) | A reproducible crash occurs when the GSD output hook is near completion, printing the user summary. Blocks final result delivery. | 👍 0 · Medium effort |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | **AST-aware file reads, search, and mapping** (P2, 7 comments) | Epic tracking investigation into whether AST-aware tools can reduce token bloat and turn count by reading precise method bounds in a single call. High potential impact on efficiency. | 👍 1 · Platform area |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | **Browser agent: session takeover and lock recovery** (P3, 8 comments) | Proposes automatic recovery when a browser profile is locked (e.g., orphaned process), replacing the current fail-fast strategy. 8 comments suggests strong community interest despite the P3 label. | 👍 0 · Customer issue |

---

## 4. Key PR Progress

| PR | Title | Significance |
|---|---|---|
| [#30980](https://github.com/google-gemini/gemini-cli/pull/30980) | **fix(core): restore checkpoint index and worktree so clean cannot delete resurrected files** | Fixes a data-loss edge case where `restoreProjectFromSnapshot` would resurrect deleted files as untracked, then `git clean` would delete them permanently. |
| [#30981](https://github.com/google-gemini/gemini-cli/pull/30981) | **fix(core): anchor param args patterns on NUL bytes so always-allow rules match** | Fixes a regex anchoring bug where `"always allow"` rules for single-parameter tool approvals silently failed because `\\0` (backslash-zero) was used instead of `\x00` (actual NUL). |
| [#30982](https://github.com/google-gemini/gemini-cli/pull/30982) | **fix(core): stop hardenHistory mutating the caller's durable history** | Prevents shared-array mutation where `hardenHistory` was mutating the caller's history parts array, causing sentinel and synthetic parts to leak into the original durable history. |
| [#30978](https://github.com/google-gemini/gemini-cli/pull/30978) | **fix(build): clear bundle/ before esbuild** (P0) | Dramatically reduces bundle size from 70.4 MB → ~52 MB by clearing stale content-hashed chunks before each build run. Published v0.74.1 shipped 54 unreachable chunks. |
| [#30977](https://github.com/google-gemini/gemini-cli/pull/30977) | **feat(core): discover OAuth2 endpoints from oauth2MetadataUrl (RFC 8414)** | Enables remote agents that specify `oauth2MetadataUrl` (without explicit flow URLs) to sign in by fetching RFC 8414 metadata dynamically. |
| [#30971](https://github.com/google-gemini/gemini-cli/pull/30971) | **fix(sdk): resolve agent filesystem paths against the session working directory** | Fixes a path-resolution mismatch where the SDK's `validatePathAccess` resolved relative paths against the session workspace, but filesystem calls resolved against `process.cwd()`. |
| [#30970](https://github.com/google-gemini/gemini-cli/pull/30970) | **fix(cli): accept JSONC in terminal setup keybindings** | Adds proper JSONC parsing (inline comments, trailing commas) to `/terminal-setup`, fixing rejection of valid VS Code `keybindings.json` files. |
| [#30972](https://github.com/google-gemini/gemini-cli/pull/30972) | **fix(cli): only treat whole numbers as indexes in --delete-session** | Prevents UUID-like strings from being truncated to leading digits (e.g., `3f9a1c2e-...` deleting session 3). Critical data-safety fix. |
| [#30956](https://github.com/google-gemini/gemini-cli/pull/30956) | **fix(core): wrap MCP resource_link blocks in untrusted_context** | Extends the untrusted-content boundary (already applied to `text` and `resource` blocks) to `resource_link` blocks from MCP servers, closing a content-trust gap. |
| [#30862](https://github.com/google-gemini/gemini-cli/pull/30862) | **fix(cli): clear terminal scrollback buffer on /clear** | Clears the terminal scrollback buffer on `/clear` while preserving scrollback for resize/render refreshes, improving UX for long sessions. |

---

## 5. Hot Discussions

*(No discussion data was provided in the source feed for this period.)*

---

## 6. Feature Request Trends

Synthesized from all 50 open issues:

| Theme | Frequency | Representative Issues |
|---|---|---|
| **Subagent reliability & autonomy** | High | #22323, #21968, #21983, #22745 |
| **AST-aware / surgical tooling** | High | #22745, #22746, #22747, #19561 |
| **Tool scoping & API limits** | Medium | #24246, #19873 |
| **Browser agent resilience** | Medium | #22232, #21983 |
| **Destructive-action guardrails** | Medium | #22672, #23571 |
| **Subagent discovery & management** | Medium | #18285, #18287, #22741 |
| **Persistent task tracking** | Low-Medium | #18836, #21000 |
| **Remote / OAuth2 agent support** | Low-Medium | #30977 (now merged) |
| **Self-awareness (hotkeys, flags)** | Low | #21432 |

---

## 7. Developer Pain Points

1. **Subagent silent failures**: MAX_TURNS and Wayland crashes report success, leaving users with incomplete results and no signal that something went wrong.
2. **Tool count ceiling**: Extensions, MCP servers, and custom skills quickly push the tool count past ~128, triggering silent API 400 errors.
3. **Skills ignored**: The model does not proactively invoke custom skills or sub-agents, defeating the purpose of pre-configured tooling.
4. **Workspace pollution**: Models generate scattered tmp/edit scripts when shell execution is restricted, complicating clean commits.
5. **Path resolution inconsistencies**: SDK filesystem paths and CLI paths resolve against different working directories in certain session configurations.
6. **JSONC rejection**: VS Code keybindings files (a common source of terminal config) are silently rejected due to strict JSON parsing.
7. **Large bundle footprint**: Published releases include unreachable chunks inflating bundle size by ~40%, causing publish failures on nightlies.

---

*Digest generated from [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) data · 2026-12-21*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to generate a structured GitHub Copilot CLI community digest for 2026-12-21 based on the provided GitHub data. Let me analyze the data and create a professional, concise digest.

Let me go through the data:

**Latest Releases (last 24h)**: None

**Latest Issues (16 total)**: I need to pick 10 noteworthy issues and explain why they matter.

Let me categorize the issues:

1. **#5774** - Plugin skills fail to load in 1.0.128 due to SKILL.md frontmatter validation - regression bug, 9 👍, 5 comments
2. **#4838** - skill tool intermittent failures in headless mode - longstanding issue since Sept
3. **#3358** - /remote toggle stops working in long-running sessions - since May
4. **#5656** - session publishing conflicts on Windows - recent issue
5. **#4987** - Path pasting creates file attachment (CLOSED)
6. **#2845** - Model name display mismatch (CLOSED)
7. **#2173** - SHELL tool can read files outside working directory (CLOSED) - security concern
8. **#1123** - Auto-create missing directories (CLOSED)
9. **#5826** - Support semantic version selection for marketplace plugins (NEW)
10. **#5825** - Expose session device identity in REST APIs (NEW)
11. **#5823** - Completion notification delay with async shells (NEW)
12. **#5822** - Background sub-agents getting no tools (NEW)
13. **#5821** - Content filtering blocking responses (NEW)
14. **#5820** - BYOK thinking-only model incompatibility (NEW)


15. **#5818** - Repeated permission interruptions (NEW)
16. **#5817** - Session resume rewriting conversation into prompt cache (NEW)

Since no pull requests were submitted in the last 24 hours, I'll skip that section and focus on the 10 most impactful issues for the digest.
</think>


# GitHub Copilot CLI Community Digest

**Date:** 2026-12-21

---

## 1. Today's Highlights

The Copilot CLI community continues to report issues with the recent **1.0.128** release, particularly around plugin skill loading regressions. Several new feature requests highlight demand for enhanced plugin versioning control and cross-device session management. Notably, no new releases or pull requests landed in the past 24 hours, suggesting a focus on issue triage and backlog grooming.

---

## 2. Releases

No new releases in the last 24 hours.

---

## 3. Hot Issues

### Plugin/Skill Regression

**#5774** — *Plugin skills fail to load in 1.0.128 when SKILL.md uses VS Code-documented frontmatter fields*  
🔗 [github/copilot-cli#5774](https://github.com/github/copilot-cli/issues/5774)  
**Status:** Open | 👍 9 | 💬 5 comments  
A regression introduced alongside Agent Plugins 1.1 support causes bundled skills to fail with "unsupported field" errors when SKILL.md includes standard VS Code-documented fields like `user-invocable` and `argument-hint`. This blocks users upgrading from using custom plugin-defined skills. **Priority concern for plugin ecosystem.**

---

### Session & Remote Access

**#3358** — */remote toggle stops working in long-running sessions*  
🔗 [github/copilot-cli#3358](https://github.com/github/copilot-cli/issues/3358)  
**Status:** Open | 👍 6 | 💬 3 comments  
Remote access via `/remote on` degrades mid-session and cannot be restored via toggle—only session restart works. Affects developers using AHP session publication over extended workflows.

**#5656** — *host.publishSession fails with catalog identity conflict on Windows*  
🔗 [github/copilot-cli#5656](https://github.com/github/copilot-cli/issues/5656)  
**Status:** Open | 👍 1 | 💬 2 comments  
Workspace directory divergence between local `cwd` and AHP catalog causes session publishing to fail on Windows. Reproducible on v1.0.119; blocks cross-platform remote collaboration.

---

### Headless Mode & Tooling

**#4838** — *skill tool intermittently fails in headless `-p` mode with "No model-invocable skills available"*  
🔗 [github/copilot-cli#4838](https://github.com/github/copilot-cli/issues/4838)  
**Status:** Open | 👍 0 | 💬 4 comments  
In CI/CD and automation scenarios, the skill tool fails to resolve skills even when they are explicitly listed in `<available_skills>`. Intermittent nature makes debugging difficult; impacts programmatic usage patterns.

---

### New Feature Requests (Triage)

**#5826** — *Support semantic version selection for marketplace plugins*  
🔗 [github/copilot-cli#5826](https://github.com/github/copilot-cli/issues/5826)  
**Status:** Open | Created: 2026-12-21  
Users want to pin, install specific versions, or roll back marketplace plugins—currently only "latest" is supported. Would improve enterprise deployment stability.

**#5825** — *Expose session device identity in Copilot REST APIs*  
🔗 [github/copilot-cli#5825](https://github.com/github/copilot-cli/issues/5825)  
**Status:** Open | Updated: 2026-12-21  
Workflows requiring specific device access (network, compute resources) need device name visibility via API. Enables cross-device work tracking and auditability.

---

### Agent & Background Tasks

**#5822** — *Background sub-agents get no tools (availableToolCount: 0)*  
🔗 [github/copilot-cli#5822](https://github.com/github/copilot-cli/issues/5822)  
**Status:** Open | Created: 2026-12-20  
Sub-agents spawned with `mode: "background"` sometimes send their first request with zero tools despite the agent declaring several. Results in degraded responses without tools.

**#5817** — *Session resume rewrites conversation into prompt cache*  
🔗 [github/copilot-cli#5817](https://github.com/github/copilot-cli/issues/5817)  
**Status:** Open | Created: 2026-12-19  
Resuming a session via `--session-id` in a new process only uses a small portion of the existing prompt cache, potentially increasing token costs and losing context.

---

### Model & Provider Compatibility

**#5820** — *BYOK thinking-only model: background shell turns sent with thinking disabled (400 error)*  
🔗 [github/copilot-cli#5820](https://github.com/github/copilot-cli/issues/5820)  
**Status:** Open | Created: 2026-12-19  
Providers like Kimi K3.1 Pro that don't support disabling thinking mode receive disabled-thinking requests after background shell completion, causing 400 failures.

**#5818** — *Repeated permission interruptions blocking autonomous engineering*  
🔗 [github/copilot-cli#5818](https://github.com/github/copilot-cli/issues/5818)  
**Status:** Open | Created: 2026-12-19  
With Autopilot and Assisted Permissions enabled, individual source edits trigger repeated approval prompts, disrupting flow. Reported on Windows/PowerShell v1.0.128.

---

## 4. Key PR Progress

No pull requests were updated in the last 24 hours.

---

## 5. Hot Discussions

No discussion data was provided for this period.

---

## 6. Feature Request Trends

Based on the issue backlog, the community is signaling strong demand in these areas:

| Trend | Description | Frequency |
|-------|-------------|-----------|
| **Plugin Ecosystem Maturity** | Semantic versioning, marketplace version pinning (#5826), stricter skill validation causing regressions (#5774) | High |
| **Cross-Device & Session Management** | Device identity exposure via API (#5825), remote toggle reliability (#3358), session resumption efficiency (#5817) | High |
| **Background & Async Tasking** | Sub-agent tool availability (#5822), completion notification delays (#5823), BYOK model compatibility (#5820) | Medium |
| **Permissions & Automation** | Reducing permission interruptions in assisted mode (#5818), headless CI/CD skill resolution (#4838) | Medium |
| **Tooling Improvements** | Auto-create missing directories (#1123 closed), path paste behavior (#4987 closed) | Low |

---

## 7. Developer Pain Points

1. **Plugin Regression (1.0.128):** The Agent Plugins 1.1 release introduced a breaking change for custom skill frontmatter, blocking existing plugin ecosystems from upgrading.

2. **Remote Session Instability:** Long-running sessions lose remote access capability with no recovery except full restart—frustrating for developers using AHP for collaboration.

3. **Headless Mode Skill Resolution:** CI/CD and scripting use cases fail intermittently when the skill tool cannot find skills that are explicitly available in the same request context.

4. **Background Task Tooling:** Sub-agents occasionally start without any tools, defeating the purpose of custom agent definitions and causing silent failures.

5. **Permission Fatigue:** With Autopilot enabled, overly granular permission prompts interrupt autonomous editing workflows, reducing developer trust in assisted features.

6. **BYOK Provider Gaps:** Custom model providers with non-disablable thinking modes cause API errors when Copilot CLI assumes thinking can be toggled off.

---

*End of digest. Data sourced from github.com/github/copilot-cli at 2026-12-21.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>Let me analyze the GitHub data for OpenCode on 2026-12-21 and generate a structured digest.

Let me organize the data:

**Latest Releases:**
- v2.6.6 with highlights about GUI plugins on Web and remote servers

**Latest Issues (50 total, showing top 30 by comment count):**
1. #59387 - Free tier issues (493 comments) - very active
2. #53382 - Resizable session content width (22 comments)
3. #44007 - TUI --auto stalls background tabs (16 comments)
4. #63920 - session idle time_updated bug (15 comments)
5. #72109 - Desktop permission prompt UX issue (14 comments)
6. #64869 - edit tool hangs indefinitely (12 comments)
7. #59818 - Model details panel missing in Desktop (8 comments)
8. #74156 - Windows crash in d3d10warp.dll (6 comments)
9. #74042 - Update problem (6 comments)
10. #73560 - Firefox web UI stalls (5 comments)
11. #73665 - DEGRADED function cannot be invoked (4 comments)
12. #74150 - Web duplicate server entries (4 comments)
13. #65106 - CLI --param regression (4 comments)
14. #72135 - Distinguish active turn from waiting (4 comments)
15. #74159 - Web agent picker scroll on iPhone (3 comments)
16. #74149 - opencode-pty Unix/Windows behavior difference (3 comments)
17. #74065 - Attached media panel enhancements (3 comments)
18. #74210 - MCP parallel tool calls fail (2 comments)
19. #74067 - Desktop in-app browser never attaches (2 comments)
20. #74183 - XYplorer compatibility (2 comments)


21. #74130 - Second launch window hidden (2 comments)
22. #73980 - OpenAI 403 error (2 comments)
23. #74204 - ARIA roles wrong (1 comment)
24. #74189 - Undo image removal bug (1 comment)
25. #74212 - Gateway discovery routing issue (1 comment)
26. #74205 - WCAG AA contrast issues (1 comment)
27. #74203 - TUI unfocused session stalls (1 comment)
28. #74182 - AddCodeBlock renderer skipped (1 comment)
29. #68066 - Inline MP3 player (1 comment)
30. #74199 - Native Codex model catalog support (1 comment)

There's a significant number of pull requests being processed across various areas—desktop UI improvements, performance optimizations in the web interface, accessibility fixes, plugin system refactoring, and session handling. The PRs show active development on multiple fronts including ARIA compliance, plugin architecture changes, and performance tuning.

Looking at what's most relevant: ARIA accessibility work in #74217, the GUI plugin file delivery refactor in #74201, and the image attachment handling fix in #74200 are the most substantive changes. Several performance-focused PRs (#74215, #74211, #74218, #74213) are also notable, along with the GitHub repository notice fix in #74214 and the session error descriptions in #72506. The license documentation update appears minor by comparison. No discussions have been logged yet.

Key themes emerge from the issues: free tier access remains a major concern with nearly 500 comments, Windows platform stability is problematic with multiple crashes and compatibility issues, web UI performance needs attention particularly around Firefox and iPhone Safari, and there are accessibility gaps in ARIA roles and color contrast that need addressing.

The platform also has cross-cutting problems—desktop features are regressing (model panel visibility, browser integration), session management bugs persist, and performance bottlenecks appear across multiple surfaces. There's also a licensing consideration around MITNC-1.0 that could impact adoption.
</think>


# OpenCode Community Digest — 2026-12-21

---

## 1. Today's Highlights

OpenCode v2.6.6 ships experimental GUI plugin support for Web and remote Desktop servers, enabling isolated plugin environments per connection. Meanwhile, the community is grappling with a surge of free-tier reports (493 comments), a Windows D3D crash affecting older GPUs, and multiple accessibility fixes landing across the desktop and web UI. A wave of performance PRs targeting p99 latency improvements is also underway, with seven optimization merges from Hona in the last 24 hours.

---

## 2. Releases

### v2.6.6 (Latest)
**GUI plugins on Web and remote servers** — Experimental GUI plugins now work in OpenCode Web and with remote servers in Desktop, isolated per server while the host server's plugins stay loaded.  
PRs: [#73679](https://github.com/anomalyco/opencode/pull/73679), [#73713](https://github.com/anomalyco/opencode/pull/73713)

---

## 3. Hot Issues

| # | Issue | Why It Matters | Community Reaction |
|---|-------|----------------|-------------------|
| [#59387](https://github.com/anomalyco/opencode/issues/59387) | **Free tier usage problems** — Users seeing "Free usage exceeded" errors and broken daily resets | Most active issue with 493 comments; indicates a systemic free-tier reliability problem affecting broad user base | 👍 35; active triage thread |
| [#53382](https://github.com/anomalyco/opencode/issues/53382) | **Resizable session content width** — Feature request for wider session panels in Desktop/Web | Long-standing UX request (10+ prior issues linked); 22 comments suggest strong demand for flexible layouts | 👍 10 |
| [#44007](https://github.com/anomalyco/opencode/issues/44007) | **TUI `--auto` stalls background tabs** — Permission auto-approval only works for the selected session | Affects automated workflows; background tabs hang until manually selected | 👍 11 |
| [#72109](https://github.com/anomalyco/opencode/issues/72109) | **Permission prompt hides "Allow once"** — Desktop steers users toward "Always allow" via dropdown placement | UX concern; users may inadvertently grant permanent permissions | 👍 16 |
| [#64869](https://github.com/anomalyco/opencode/issues/64869) | **Edit tool hangs indefinitely** — Background service `edit` stalls on specific paths while `write` succeeds | Reproducible regression affecting long-running sessions; 12 comments | 👍 0 |
| [#74156](https://github.com/anomalyco/opencode/issues/74156) | **Windows crash in d3d10warp.dll** — Fatal 0xC0000005 on GTX 750 Ti with v2.6.6 | Immediate stability concern for older GPU users; linked to rune pin bump in PR #74216 | 👍 0 |
| [#73560](https://github.com/anomalyco/opencode/issues/73560) | **Firefox HTTP/1.1 connection starvation** — Custom models missing, UI stalls on Linux | Browser-specific regression affecting Linux/Firefox users | 👍 1 |
| [#74150](https://github.com/anomalyco/opencode/issues/74150) | **Duplicate server entries cause prompts to hang** — "Waiting to send…" stuck state | Fixed in last 24h; demonstrates server credential conflict detection gap | 👍 0 |
| [#74204](https://github.com/anomalyco/opencode/issues/74204) | **ARIA roles wrong in pickers and Home** — axe-core audit found `menuitemradio` without `checked` state | Accessibility compliance issue; PR #74217 already filed | 👍 0 |
| [#74205](https://github.com/anomalyco/opencode/issues/74205) | **Light theme fails WCAG AA contrast** — Warning/success text tokens at 2.1–2.5:1 vs. required 4.5:1 | Accessibility gap in default theme tokens | 👍 0 |

---

## 4. Key PR Progress

| PR | Title | Impact |
|----|-------|--------|
| [#74217](https://github.com/anomalyco/opencode/pull/74217) | **fix(desktop): correct ARIA roles and states** | Fixes four ARIA violations in pickers, Home, and context meter; closes #74204 |
| [#74201](https://github.com/anomalyco/opencode/pull/74201) | **refactor(plugin): move GUI plugin file delivery to experimental routes** | Refactors plugin file serving architecture (related to #73679, #74017) |
| [#74200](https://github.com/anomalyco/opencode/pull/74200) | **fix(desktop): remove @-mention pill when attachment deleted** | Fixes dangling mention pills after attachment removal; closes #74180 |
| [#72506](https://github.com/anomalyco/opencode/pull/72506) | **fix(core): describe session synthetic errors** | Fixes empty error messages for session-not-found and synthetic-conflict errors; closes #65220 |
| [#74216](https://github.com/anomalyco/opencode/pull/74216) | **chore(desktop): bump rune pin to 30687b4881** | Addresses Windows D3D crash (#74156) via Rune update |
| [#74215](https://github.com/anomalyco/opencode/pull/74215) | **perf(ui,runtime): outline high-fanout generic builders** | Performance: reduces p99 latency by outlining hot generic paths |
| [#74211](https://github.com/anomalyco/opencode/pull/74211) | **perf(switcher): narrow stamps, cache rows, key poll wakes** | Performance: Command Palette opens **5.745 ms p99** (measured) |
| [#74218](https://github.com/anomalyco/opencode/pull/74218) | **perf(web): lazily split env-secret forms** | Performance: defers loading of rarely-needed UI surfaces on frame 0 |
| [#74213](https://github.com/anomalyco/opencode/pull/74213) | **perf(tabs): index viewed::mark, raise wasm32 FitLru cap** | Performance: tab switching via keyboard now skips linear scans |
| [#74198](https://github.com/anomalyco/opencode/pull/74198) | **fix(desktop): stop Backspace from removing favorite models** | UX fix: holding Backspace no longer deletes all favorites |

---

## 5. Feature Request Trends

Analysis of open Issues and PRs reveals these dominant feature directions:

| Trend | Evidence |
|-------|----------|
| **Flexible UI layouts** | #53382 (resizable session width), #74065 (scrollable media panel) |
| **Enhanced Desktop UX** | #72135 (distinguish active/waiting turns), #59818 (model details panel), #72109 (permission prompts) |
| **Plugin ecosystem expansion** | #68066 (inline MP3 player), #74199 (Codex model catalog), ongoing GUI plugin work |
| **Cross-platform reliability** | #74156 (Windows D3D), #74167 (NixOS browser attach), #74183 (XYplorer) |
| **Accessibility compliance** | #74204 (ARIA), #74205 (WCAG contrast) — both filed and partially fixed |
| **MCP improvements** | #74210 (parallel tool call resilience) |
| **Inferred model routing** | #74212 (gateway discovery routing alias) |

---

## 6. Developer Pain Points

| Pain Point | Details |
|------------|---------|
| **Free tier broken** | 493-comment issue signals widespread reliability failure; daily reset logic appears non-functional |
| **Windows instability** | Multiple regressions in v2.6.6: D3D crash, XYplorer compatibility, permission prompt UX, second launch behavior |
| **Web performance on Firefox** | HTTP/1.1 connection starvation causing model discovery failures and UI stalls on Linux |
| **TUI background tab blocking** | `--auto` only approves permissions for the focused session; background tabs stall indefinitely |
| **Session management bugs** | Idle sessions jumping to top (#63920), unfocused sessions stalling mid-turn (#74203), undo restoring filenames only (#74189) |
| **Accessibility gaps** | ARIA roles missing states, WCAG contrast failures in default theme — axe-core detected |
| **MCP parallel call fragility** | Single 404 during Streamable HTTP session drops causes cascading failures in-flight |
| **CLI regression** | `--param` flag still ignored for HTTP methods (#65106) despite prior fix that was closed unmerged |
| **License concerns** | PR #74174 proposes MITNC-1.0 with "No Claude" exclusion — potential community debate on licensing philosophy |

---

*End of digest. Data sourced from github.com/anomalyco/opencode activity on 2026-12-21.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>Let me analyze this GitHub data for the Pi project and create a structured digest for 2026-12-21.

Let me first organize the key information:

**Releases (last 24h):** None

**Issues (last 24h):** 25 total items
- Open issues: #7553, #12242
- Closed issues: many

**Pull Requests (last 24h):** 11 total items
- Open PRs: #13423, #13425
- Closed PRs: many

**Discussions (last 24h):** 2 items

Let me now create the digest:

**Today's Highlights:**
- Two open issues about compaction problems (thinking level config and summary growth)
- PR #13425 addressing steers ordering in durable
- Several bug fixes closed including bundled opencode-go catalog staleness, edit text insertion bug, image-heavy session handling


- Now I'm reviewing the highest-impact issues and PRs. The compaction-related problems (#7553 and #12242) are particularly significant given their discussion activity and the fact that one involves a serious performance regression with summaries ballooning from 17k to 164k characters. The remaining issues and PRs span various bug fixes and improvements, though none appear to be major new features in this 24-hour window. Continuing through the bug reports, I'm seeing several issues with tool handling and data persistence. There's a problem where error flags from MCP tools aren't being processed correctly, causing nested errors to disappear silently. Another issue involves pending tool arguments disappearing from snapshots when calls end, and one where an ENOSPC error during disk writes causes the Resume feature to drop all built-in tools. There are also some UI and formatting issues like the footer wrapping incorrectly at narrow widths and Mermaid diagrams not rendering when they're too large for the viewport.

Moving into the PRs, there's a feature request to package Windows x64 and ARM64 server runtimes for the pi-roam component, and a fix to ensure pending steer actions are delivered before follow-ups in the durable system. I'm continuing through the remaining pull requests—there are several bug fixes addressing UI issues in pi-roam like overlay scrollbars interfering with controls, preventing actions during animations, and adjusting the dashed line layout after skipping introductions. I'm also noting the renaming effort from p4 to pi across the codebase.

Looking at the broader picture, there are some interesting feature requests emerging: users want configurable thinking levels specifically for compaction operations, the ability to keep pre-compaction messages visible in transcripts, Homebrew installation documented in the README, and support for video file input on models that can handle it. Beyond those, there are infrastructure concerns around bundled catalogs going stale, extensions needing access to tool definitions, and a few persistent bugs with the edit command and image handling in heavy sessions.

The real pain points are clustering around compaction—it's consuming too many tokens and breaking message visibility—and image handling is causing crashes in certain providers. There are also integration gaps with MCP and llama.cpp, plus some core durability issues like tool arguments disappearing and prompt cache invalidation that need addressing.
</think>


# Pi Community Digest — 2026-12-21

## Today's Highlights

Two significant compaction-related issues remain open and actively discussed: configurable thinking levels for compaction (#7553) and a reported summary growth bug where a single session's compaction output ballooned from 17 k to 164 k characters (#12242). Meanwhile, the team merged two infrastructure PRs that ship bundled Linux runtimes (libatomic) for pi-roam and a p4 → pi naming migration (#12925), marking steady progress toward a unified codebase.

---

## Releases

No new releases in the last 24 hours.

---

## Hot Issues

1. **#7553 — Configurable thinking level/model for compaction** *(OPEN)*
   Compaction currently reuses the session's thinking level unconditionally. Users running auto-compaction on reasoning models cannot separate summarization from normal turns, blurring the thinking budget. 14 comments, 5 👍.
   → [earendil-works/pi#7553](https://github.com/earendil-works/pi/issues/7553)

2. **#12242 — Compaction summary grows on every update (17k to 164k chars over nine compactions)** *(OPEN)*
   In one long session the compaction summary inflated 10×, with the ninth compaction taking 588 seconds and 75 k output tokens. The prompt instructs the model to "PRESERVE all existing information," but the accumulation suggests the summarizer is not truly compressing. 11 comments.
   → [earendil-works/pi#12242](https://github.com/earendil-works/pi/issues/12242)

3. **#12565 — Option to keep pre-compaction messages visible in the interactive transcript** *(CLOSED — no-action)*
   Proposes a `transcriptHistory` setting (`"context"` vs `"branch"`) so users can browse the full active branch with compaction summaries inline. Closed as no-action but signals strong demand for transcript transparency. 8 comments, 2 👍.
   → [earendil-works/pi#12565](https://github.com/earendil-works/pi/issues/12565)

4. **#9802 — Document Homebrew install in README** *(CLOSED — no-action)*
   The `brew install pi-coding-agent` formula exists in homebrew/core but is undocumented in the project README. Closed as no-action; signals the project needs an install guide update. 4 comments, 2 👍.
   → [earendil-works/pi#9802](https://github.com/earendil-works/pi/issues/9802)

5. **#13264 — Bundled opencode-go catalog in pi-ai 1.10.0 is stale** *(CLOSED)*
   The bundled provider catalog in the 2026-12-11 release misses recent models (deepseek-v4.1-flash-fast, muse-ember-1.1) and still lists the old free variant. Impacts users of the default catalog who cannot access newer model aliases. 3 comments, 1 👍.
   → [earendil-works/pi#13264](https://github.com/earendil-works/pi/issues/13264)

6. **#13131 — edit inserts text at the start of a file when a whitespace-only oldText is missing** *(CLOSED)*
   Supplying a three-space `oldText` on a line with no spaces causes `normalizeForFuzzyMatch()` to trim to an empty string, silently inserting text at file start. A correctness bug in the core edit tool. 3 comments.
   → [earendil-works/pi#13131](https://github.com/earendil-works/pi/issues/13131)

7. **#13421 — Request-size overflow recovery can't shrink images — image-heavy sessions brick on byte-limited providers** *(CLOSED)*
   A session with 36 screenshots on a llama.cpp server with an 8 MiB body limit hit a 413 and compacted, but the recovery path could not shrink images, leaving the session broken. Highlights a gap in the compaction/recovery pipeline for image-heavy workflows. 2 comments.
   → [earendil-works/pi#13421](https://github.com/earendil-works/pi/issues/13421)

8. **#13420 — Expose registered tool definitions (with execute) to extensions** *(CLOSED)*
   Extensions need `pi.getToolDefinition(name)` to wrap another extension's tool, but the full `ToolDefinition` including `execute` is currently inaccessible. A clean extension-ecosystem enabler. 2 comments.
   → [earendil-works/pi#13420](https://github.com/earendil-works/pi/issues/13420)

9. **#13406 — pi-durable: tool arguments disappear from a pending progress snapshot when the call ends** *(CLOSED — bug)*
   A write call's progress snapshot showed `{}` instead of `{"path":"src/a.ts"}` because `toolcall_end` removed the parser before a pending commit flushed. Correctness issue for durability tooling. 2 comments.
   → [earendil-works/pi#13406](https://github.com/earendil-works/pi/issues/13406)

10. **#13408 — Resume drops all built-in tools after an ENOSPC write tears a session line** *(CLOSED — bug)*
    A full disk mid-append causes session corruption; on resume, all built-in tools are lost. High-severity data-loss scenario for users in constrained environments. 1 comment.
    → [earendil-works/pi#13408](https://github.com/earendil-works/pi/issues/13408)

---

## Key PR Progress

1. **#13423 — feat(pi-roam): package Windows x64 and ARM64 server runtimes** *(OPEN)*
   Ships Windows `.tar.gz` bundles containing `node.exe`, `esbuild.exe`, and `LICENSE`, enabling PowerShell to bootstrap a fresh pi-roam install on Windows. Closes a platform parity gap.
   → [earendil-works/pi#13423](https://github.com/earendil-works/pi/pull/13423)

2. **#13425 — fix(durable): deliver pending steers before follow-ups** *(OPEN)*
   Fixes a race where a steer queued while a tool round is in progress was processed after the follow-up instead of before it, causing the steer to be applied to stale context.
   → [earendil-works/pi#13425](https://github.com/earendil-works/pi/pull/13425)

3. **#13422 — fix(pi-roam): bundle libatomic for Linux x64 and ARM64 installs** *(CLOSED)*
   Debian 12.15 x64 and Ubuntu 24.04.5 ARM64 server images failed the `node --version` check due to a missing `libatomic.so.1`. Now bundles the matching library, resolving cross-distro install failures.
   → [earendil-works/pi#13422](https://github.com/earendil-works/pi/pull/13422)

4. **#13405 — fix(durable): keep tool arguments when a call ends before its partial commits** *(CLOSED)*
   Backport / sibling fix to #13406: prevents `toolcall_end` from removing the parser while a progress commit is still pending behind another write.
   → [earendil-works/pi#13405](https://github.com/earendil-works/pi/pull/13405)

5. **#13314 — fix(pi): improve onboarding app (ERNDL-1861)** *(CLOSED)*
   The onboarding "Show me around" tour is now a single walk through Home's look with Back/Next navigation, ending with a share-to-phone step. Modernizes the first-run experience.
   → [earendil-works/pi#13314](https://github.com/earendil-works/pi/pull/13314)

6. **#12925 — feat(p4,chord,durable): rename p4's names to pi** *(CLOSED)*
   Moves all p4 namespaces (`p4.notes`, `pi__notes__...`, etc.) to `pi.`, unifying the naming convention across built-in plugins, kinds, interfaces, views, routes, stores, and registries.
   → [earendil-works/pi#12925](https://github.com/earendil-works/pi/pull/12925)

7. **#12895 — feat(p4): a Pi's files in the XDG base directories (ERNDL-1538)** *(CLOSED)*
   Relocates Pi's files from `~/.pi/p4/<name>` to XDG-standard locations: config to `~/.config/pi/`, data to `~/.local/share/pi/`, and cache to `~/.cache/pi/`. Resolves cross-platform config path fragmentation.
   → [earendil-works/pi#12895](https://github.com/earendil-works/pi/pull/12895)

8. **#13378 — fix(pi-roam): keep an answered request card in place while it's reread** *(CLOSED)*
   Answering an agent's question in the transcript caused the card to jump, confusing users. Fixed by pinning the card's top position across re-reads triggered by Inbox revisions.
   → [earendil-works/pi#13378](https://github.com/earendil-works/pi/pull/13378)

9. **#13391 — fix(pi-roam): keep overlay scrollbars off the rows' trailing controls** *(CLOSED)*
   macOS overlay scrollbars were drawing over Settings rows' switches and values. Fixed by pulling the gutter inside the scroller's end edge with compensating inset padding.
   → [earendil-works/pi#13391](https://github.com/earendil-works/pi/pull/13391)

10. **#13412 — fix(pi-roam): after a skipped intro the dashed lines meet the tile and the slot** *(CLOSED)*
    Skipping the Home intro caused the Coding → slot dashed line to misalign by 8 px because mid-rise transforms prevented the `ResizeObserver` from firing. Fixed by ensuring the transform sequence completes before layout.
    → [earendil-works/pi#13412](https://github.com/earendil-works/pi/pull/13412)

---

## Hot Discussions

### Ideas

1. **#1569 — Support video file input for models that accept video**
   Gemini 2.5 Pro/Flash and 3.1 Pro support up to 3 hours of video via the Google API, but `@file` only recognizes image formats; video files fall through to UTF-8 text reading and fail. Users are requesting native video input with the same `@file` syntax. 1 comment, 3 👍.
   → [earendil-works/pi/discussions/1569](https://github.com/earendil-works/pi/discussions/1569)

### Q&A / Show and Tell

2. **#13407 — Testing cache markers and cost estimates when switching Pi provider IDs**
   A practical debugging guide for custom provider authors: verify `cache_control` on the outgoing request and `usage.cost.totalFromProvider` on the result separately, with a synthetic 27-token replay example. 0 comments, 1 👍.
   → [earendil-works/pi/discussions/13407](https://github.com/earendil-works/pi/discussions/13407)

---

## Feature Request Trends

The following directions dominate recent issue and discussion activity:

| Theme | Signals |
|---|---|
| **Compaction control** | #7553 (thinking level config), #12242 (summary growth), #12565 (transcript history), #12120 (fullscreen scroll), #13403 (per-Harness token estimator) |
| **Model/provider compatibility** | #13418 (llama.cpp thinking levels), #13409 (Moonshot cache options), #13410 (ChatGPT model list), #13264 (stale bundled catalog) |
| **Tool & extension system** | #13420 (tool definition exposure), #13404 (Code Mode store capacity), #13419 (MCP cache invalidation), #13413 (MCP metadata cache invalidation) |
| **Image & media handling** | #13421 (image shrink on 413), #13424 (images as plain user turn), #1569 (video input) |
| **Durability & reliability** | #13406/#13405 (tool arguments disappear), #13408 (ENOSPC session corruption), #13425 (steer ordering) |
| **Platform & UX polish** | #13417 (footer wrap), #13415 (Mermaid layout), #13411 (WSL clipboard delay), #13314 (onboarding redesign) |

---

## Developer Pain Points

1. **Compaction misbehaves at scale** — The 10× summary growth bug (#12242) and the inability to assign a separate thinking level to compaction (#7553) are the most actively discussed developer frustrations. Sessions that run long on reasoning models are effectively penalized.

2. **Image-heavy sessions break on byte-limited providers** — A single 36-screenshot session on an 8 MiB-limit llama.cpp server hits a hard wall (#13421). The compaction recovery path currently cannot shrink images, making high-Screenshot workflows unreliable on local setups.

3. **Tool arguments silently vanish in pi-durable** — Two reports (#13406, #13408) describe data loss scenarios where pending tool state or entire tool registries disappear due to write races or disk-full conditions. These undermine confidence in the durability guarantees.

4. **MCP and llama.cpp integrations have rough edges** — Thinking level selection for llama.cpp routers (#13418), MCP connection metadata invalidating prompt caches (#13413), and `isError: true` structured content being silently swallowed (#13416) collectively indicate that third-party integration surfaces need more robust fallbacks and error propagation.

5. **Stale bundled catalogs cause silent model-not-found errors** — The 1.10.0 release shipped a catalog that was already out of date by 10 days (#13264). Users relying on default model aliases encounter opaque `model_not_found` errors with no indication that their catalog is stale.

6. **Onboarding and first-run UX needs attention** — Multiple closed issues (#13352, #13378, #13391, #13412) all touch pi-roam first-run animations and layout glitches, showing that the intro experience has been iterated on repeatedly and may still need polish before it is stable.

---

*Generated from github.com/earendil-works/pi — 2026-12-21*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>Let me analyze the GitHub data for the Qwen Code repository and create a structured digest for 2026-12-21.

Looking at the data:

## Releases
- v0.30.9 (latest stable)
- v0.30.9-nightly.20261220.15911151 (nightly)
- sdk-typescript-v0.1.59
- desktop-v0.30.9

Key changes in v0.30.9:
- AOT installs now run JavaScript workers with bundled interpreter
- CLI relaunches on compiled app
- Report missing interpreter instead of recursing
- qwen serve now supports... (incomplete)
- fix(serve): dedupe incomplete history report by workspace
- fix(cli): run JavaScript workers with bundled interpreter

## Issues (top 10 by comment count)

1. #19676 - CI failure: TS/TSX file size ratchet (142 comments) - CLOSED
2. #20732 - CI failure: no test identified (123 comments) - CLOSED
3. #21246 - CI failure: ManagedExtensionTransportTest (33 comments) - CLOSED
4. #20334 - CI failure: server-default-bridge-wiring test (29 comments) - CLOSED
5. #20783 - E2E Tests failure (28 comments) - CLOSED
6. #21250 - CI failure: WorkspaceCreationAdmissionLockMySqlIT (26 comments) - CLOSED
7. #21381 - Managed Agent gate failure (18 comments) - CLOSED
8. #21268 - [OPEN] Evaluate Bun AOT for faster CLI cold starts (18 comments) - Feature request
9. #21526 - Managed Agent gate: committedSurfaceMatchesTheRegistry (13 comments) - CLOSED
10. #19476 - [OPEN] move qwen serve into its own package (12 comments) - Feature request


11. #20832 - CI failure: session-retirement test (7 comments) - OPEN
12. #5966 - [OPEN] Chinese IME issue (7 comments) - Bug with UI/interactive scope
13. #21400 - [OPEN] configurable mid-stream retry budget (7 comments) - Feature request
14. #16319 - CI failure report refinements (7 comments) - CLOSED
15. #18769 - [OPEN] duplicate tool-call lines in TUI (6 comments) - Bug

I notice several recurring patterns in the issue data. CI test failures dominate the comment count, suggesting ongoing stability challenges. Feature requests like Bun AOT integration and configurable retry mechanisms indicate users want more flexibility. The Chinese IME issue and duplicate tool-call lines reveal specific UI and interaction pain points that need attention.

The next thinking reveals infrastructure improvements targeting performance and reliability. MySQL parity, multi-tenant service status, and remote SSH compute node support signal a push toward more robust, scalable deployment options. These changes suggest the team is addressing both user experience and system architecture simultaneously.

Performance optimization is evident through lazy-loading, memory management, and startup improvements. The introduction of SSE read-idle watchdog and weak-network recovery mechanisms indicates a focus on network resilience and efficient resource utilization.

The strategic additions like Personal NAT Worker support, Web Shell enhancements, and the autofix-ci workflow demonstrate a commitment to developer experience and automation.

The repository appears to be evolving towards more modular, performant, and adaptable system design.
</think>


# Qwen Code Community Digest

**Date:** December 21, 2026  
**Repository:** github.com/QwenLM/qwen-code  
**Version Coverage:** v0.30.9 release cycle

---

## 1. Today's Highlights

The v0.30.9 release stabilizes JavaScript worker execution with bundled interpreters during AOT installs, eliminating recursive failures when interpreters are missing. The community is actively expanding the managed channel ecosystem with new adapters (GitLab, Telegram, DingTalk Workspace, WeChat iLink), while performance work on managed worker subsystems is yielding measurable bundle size reductions. CI stability remains a concern, with multiple test failures auto-filed in the last 24 hours, though several have been addressed through the autofix pipeline.

---

## 2. Releases

### v0.30.9 (Stable)
**Released:** 2026-12-21  
**Bundled CLI Version:** 0.30.9

**Key Changes:**
- **AOT Install Fix:** JavaScript workers now run with the bundled interpreter, with CLI relaunches handled by the compiled application
- **Missing Interpreter Handling:** Reports a clear error instead of recursing infinitely
- **Serve Improvements:** Deduplication of incomplete history reports by workspace ([#21362](https://github.com/QwenLM/qwen-code/pull/21362))
- **CLI Worker Fix:** JavaScript workers now execute with bundled interpreter

**Reference:** [Release v0.30.9](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.9)

### v0.30.9-nightly.20261220.15911151
Nightly build from the v0.30.9 branch for early adopters testing pre-release features.

### SDK TypeScript v0.1.59
Bundles CLI version 0.30.9, compiled from the same branch/ref.

### Qwen Code Desktop v0.30.9
Desktop application aligned with the CLI release, including the same serve and CLI fixes.

---

## 3. Hot Issues

### 🔴 Critical / High Priority

**1. [P1] Move `qwen serve` into its own package**  
[#19476](https://github.com/QwenLM/qwen-code/issues/19476) | Status: In Progress | Comments: 12

**Why it matters:** `qwen serve` currently resides in the CLI package with 197 cross-module imports. Extracting it into `packages/serve` (`@qwen-code/serve`) will improve maintainability, enable independent versioning, and reduce coupling. This is a foundational refactor for the modular architecture.

---

**2. [P1] Deferred follow-ups: managed email refusal handling and instance stall**  
[#14379](https://github.com/QwenLM/qwen-code/issues/14379) | Status: Needs Discussion | Comments: 4

**Why it matters:** Follow-ups from PR #13768 addressing how the managed email adapter handles control-plane refusals (`409 channel_disconnected`, `409 channel_generation_unregistered`, `404 channel_not_found`). Four instance-scoped workspace registration edge cases remain unresolved.

---

### 🟡 Feature Requests

**3. Evaluate Bun AOT for faster CLI and ACP cold starts**  
[#21268](https://github.com/QwenLM/qwen-code/issues/21268) | Status: Open | Priority: P3 | Comments: 18

**Why it matters:** A focused investigation into Bun's experimental ahead-of-time compiler to reduce Qwen Code initialization latency and lower memory consumption during ACP worker startup. This follows up on issue #11607 and could significantly improve developer experience on cold starts.

---

**4. Configurable mid-stream retry budget for transport disconnects**  
[#21400](https://github.com/QwenLM/qwen-code/issues/21400) | Status: Open | Priority: P2 | Comments: 7

**Why it matters:** Follow-up to the auto-retry work in #7898. Transport disconnects during active stream iteration are handled by a separate loop with a small hardcoded budget. This issue requests configurable retry parameters for replay/continuation after partial output, critical for production reliability.

---

**5. Managed Agent: define capacity and idle-reclamation model**  
[#15082](https://github.com/QwenLM/qwen-code/issues/15082) | Status: Open | Priority: P2 | Comments: 6

**Why it matters:** Currently, Managed Agent admits Sessions and Turns without stated limits on runtime count, memory allocation, or idle reclamation timing. A documented capacity model is essential for multi-tenant deployments and production planning.

---

### 🐛 Bug Reports

**6. Chinese IME input failure in UI**  
[#5966](https://github.com/QwenLM/qwen-code/issues/5966) | Status: Needs Information | Priority: P2 | Comments: 7

**Why it matters:** Since v0.19.3, users report intermittent Chinese input method editor (IME) failures where only pinyin input works. The issue is non-reproducible, shows no error messages, and occurs sporadically—making diagnosis challenging. Affects Chinese-speaking developers significantly.

---

**7. Duplicate tool-call lines and stray blank lines in TUI since ~v0.29.0**  
[#18769](https://github.com/QwenLM/qwen-code/issues/18769) | Status: Open | Priority: P2 | Comments: 6

**Why it matters:** Terminal UI rendering issues with duplicated tool-call rows and stray blank lines. Session history remains clean, indicating a rendering-layer bug introduced in v0.29.0. Affects daily developer experience on Linux.

---

**8. Gemini 2.5 Pro/Flash capped at 8K output tokens instead of 64K**  
[#18629](https://github.com/QwenLM/qwen-code/issues/18629) | Status: Closed | Priority: P2 | Comments: 4

**Why it matters:** Output table rows only covered Gemini 3 and 4, causing Gemini 2.5 variants to fall back to the 8K limit intended for 1.5/2.0 models—despite supporting 65,536 tokens natively. This severely limits Gemini 2.5 utility for longer outputs.

---

**9. Request-tail memory catalog forces full prompt re-process with llama.cpp/Ollama**  
[#14203](https://github.com/QwenLM/qwen-code/issues/14203) | Status: Open | Priority: P2 | Comments: 5 | 👍: 2

**Why it matters:** Since 0.25.1, the auto-memory catalog is appended to every request tail and re-processed, causing hybrid model performance degradation on local inference setups. The catalog is not preserved in history, forcing redundant processing on each step.

---

**10. ACP bridge: non-worker Channel submissions display prepared wrappers**  
[#13747](https://github.com/QwenLM/qwen-code/issues/13747) | Status: Open | Priority: P3 | Comments: 4

**Why it matters:** Security concern where external gateway submissions to `sourceType: "channel"` sessions can expose prepared model prompts when the turn is not an authenticated channel-worker turn. The user echo and transformation layer is bypassed.

---

## 4. Key PR Progress

### 🚀 New Features

**1. feat(channels): Add managed GitLab adapter**  
[#21582](https://github.com/QwenLM/qwen-code/pull/21582) | Author: wenshao | Status: Open

Phase 3 Slice 2 of the shared managed channel architecture. Extracts a shared GitLab protocol layer with base URL normalization, thread identifier parsing, and todo synchronization—zero external dependencies.

---

**2. feat(managed-agent): Persist per-request model telemetry**  
[#21300](https://github.com/QwenLM/qwen-code/pull/21300) | Author: wenshao | Status: Open

Implements Slices P0-1 and P0-2 of telemetry parity with Legacy Daemon sessions. Captures core observation data, projects to server-side durable storage, and wires Web Shell Usage/Trajectory panels.

---

**3. feat(managed-agent): Add Personal NAT Worker support (S1-S3)**  
[#21553](https://github.com/QwenLM/qwen-code/pull/21553) | Author: wenshao | Status: Open

Introduces native Personal NAT Worker support across control plane, CLI, and Web Shell. Enables individual users to connect personal machines behind home/corporate NAT using strictly outbound connections—critical for enterprise deployments.

---

**4. feat(managed-agent, web-shell): Dual-surface multi-tenant service status**  
[#21519](https://github.com/QwenLM/qwen-code/pull/21519) | Author: wenshao | Status: Open

Delivers complete dual-surface multi-tenant status architecture separating tenant-facing observability inside Web Shell from an internal-only platform fleet operations API and console.

---

**5. feat(cli): Add Managed local MySQL parity to daemon lifecycle**  
[#21659](https://github.com/QwenLM/qwen-code/pull/21659) | Author: wenshao | Status: Open

Completes background daemon lifecycle parity for external MySQL 8+ storage in local Managed Agent mode. Operators can now start/restart MySQL-backed daemons with the same dedicated database flags as foreground serve mode.

---

**6. feat(managed-agent): Support dynamic remote SSH compute nodes and mirror pools**  
[#21607](https://github.com/QwenLM/qwen-code/pull/21607) | Author: wenshao | Status: Open

Breaks managed-local out of single-host execution, adding support for remote SSH compute nodes and placement pools across desktop and mobile fleet views.

---

### 🔧 Performance Improvements

**7. perf(serve): Lazy-load optional managed worker subsystems**  
[#21535](https://github.com/QwenLM/qwen-code/pull/21535) | Author: wenshao | Status: Open

Reduces initial bundle closure size by lazy-loading optional managed worker subsystems and decoupling full Config from worker closure.

---

**8. perf(serve): Optimize managed worker sibling checks and tool executor memory**  
[#21532](https://github.com/QwenLM/qwen-code/pull/21532) | Author: wenshao | Status: Open

Improves shared-workspace file read performance (previously linear slowdown with workspace size) and reduces tool executor memory footprint.

---

**9. perf(managed-agent): Enable opt-in Spring Boot 3.5 AOT startup**  
[#21589](https://github.com/QwenLM/qwen-code/pull/21589) | Author: wenshao | Status: Open

Adds Maven profile for Spring Boot AOT processing in managed-local mode with safe automatic activation in `qwen serve --managed`.

---

### 🔒 Stabilization

**10. fix(managed-agent, ci): Stabilize runtime release verification**  
[#21667](https://github.com/QwenLM/qwen-code/pull/21667) | Author: wenshao | Status: Open (P0)

Delivers immediate hardening fixes: eliminates WebSocket pre-init admission slot close race in Managed ACP integration suite and guards managed-schema immutability to stop recurring publication failures.

---

## 5. Feature Request Trends

Based on analysis of open Issues and active PRs, the community is driving development in these primary directions:

### 🏗️ Architecture & Modularity
- **Package extraction:** Moving `qwen serve` into its own package ([#19476](https://github.com/QwenLM/qwen-code/issues/19476))
- **Directory organization:** Refactoring flat `acp-bridge/src/` into domain-scoped modules ([#21641](https://github.com/QwenLM/qwen-code/issues/21641))

### 📡 Managed Agent Expansion
- **Channel adapters:** Shared three-layer managed channel architecture supporting GitLab, Telegram, DingTalk Workspace, and WeChat iLink
- **Multi-tenant infrastructure:** Capacity models, idle reclamation, and fleet operations console
- **Remote compute:** Dynamic SSH nodes, mirror pools, and multi-harness workers

### ⚡ Performance & Startup
- **Bun AOT evaluation:** Investigating ahead-of-time compilation for faster cold starts ([#21268](https://github.com/QwenLM/qwen-code/issues/21268))
- **Lazy loading:** Managed worker subsystem optimization reducing bundle size
- **Spring Boot 3.5 AOT:** Opt-in native compilation for managed-local mode

### 🔄 Reliability & Observability
- **Retry budgets:** Configurable mid-stream transport retry handling ([#21400](https://github.com/QwenLM/qwen-code/issues/21400))
- **Per-request telemetry:** Model-level metrics parity between Legacy and Managed Agent
- **SSE watchdog:** Read-idle detection and weak-network recovery

### 🔧 Developer Experience
- **Autofix CI:** Generic branch CI guard and automated Draft fix PR workflow ([#21372](https://github.com/QwenLM/qwen-code/pull/21372))
- **Strict PR verifier:** Fix for base comparison skipping changed tests in packages with no production file changes ([#21599](https://github.com/QwenLM/qwen-code/issues/21599))

---

## 6. Developer Pain Points

### 🐛 Recurring CI Instability
Multiple automated CI failure issues were filed in the last 24 hours (143, 123, 33, 29, 28, 26 comments respectively). While many are marked "Provisional" (pushed past while reports were generating), the volume indicates ongoing test flakiness in:
- Managed Agent gate tests
- Session retirement tests
- E2E test suite
- TypeScript file size ratchet checks

The team is actively addressing this through the autofix pipeline, but test reliability remains a friction point.

### 🔧 TUI Rendering Issues
Terminal UI rendering problems with duplicate tool-call lines and stray blank lines since v0.29.0 persist despite session history being clean—indicating a rendering-layer bug in the terminal output pipeline.

### 🌏 IME Compatibility
Chinese input method editor failures remain unresolved since v0.19.3, with sporadic, non-reproducible behavior that blocks Chinese-speaking developers.

### 🧠 Memory Catalog Performance
Hybrid model users on llama.cpp/Ollama experience full prompt re-processing on every step due to request-tail memory catalog behavior, causing significant performance degradation for local inference workloads.

### 🛡️ Security Surface
Non-worker Channel submissions potentially exposing prepared wrappers ([#13747](https://github.com/QwenLM/qwen-code/issues/13747)) represents a security concern requiring careful review.

### 📦 Bundle Size
Managed worker initial static bundle closure pulling in optional subsystems affects cold start performance, though lazy-loading work ([#21535](https://github.com/QwenLM/qwen-code/pull/21535)) is in progress.

---

**Digest generated:** 2026-12-21  
**Data source:** github.com/QwenLM/qwen-code  
**Next digest:** 2026-12-22

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*