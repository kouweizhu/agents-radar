# AI CLI Tools Community Digest 2026-12-05

> Generated: 2026-12-05 03:47 UTC | Tools covered: 7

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

<think>The user wants me to generate a cross-tool comparison report based on the community digests I just created for all seven AI CLI tools. Let me synthesize the data and create a comprehensive comparison report.

Let me analyze the data for each tool:

1. **Claude Code** (github.com/anthropics/claude-code)
- Issues: 50 total, showing top 30
- PRs: 0 in last 24h
- Discussions: None in data
- Releases: v2.1.337 - plugin install, mod UI improvements
- Active community: Yes, high engagement

2. **OpenAI Codex** (github.com/openai/codex)


- Issues: Shows top issues by comment count
- PRs: 10+ PRs merged/updated
- Discussions: 5 discussions
- Releases: 13 alpha releases in 48h
- Active community: Very active

3. **Gemini CLI** (github.com/google-gemini/gemini-cli)
- Issues: 50 total, showing top 30
- PRs: 32 total, 20 shown
- Discussions: None in data
- Releases: v0.73.0-nightly.20261205
- Active community: Yes

4. **GitHub Copilot CLI** (github.com/github) - still gathering the remaining tool data to complete the comparison.
</think>


# AI CLI Tools Ecosystem — Cross-Tool Comparison Report

**Date:** 2026-12-05  
**Scope:** Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Pi · Qwen Code

---

## 1. Ecosystem Overview

The AI CLI tooling landscape on this date reflects a sector in high-velocity refinement rather than paradigm shifts. Six of seven tools shipped releases or significant PR merges, with OpenAI Codex alone publishing 13 alpha releases in 48 hours. The dominant themes are convergence: every tool is independently solving for subagent reliability, multi-account/auth parity, Windows platform gaps, and token-efficiency through smarter file/tool scoping. The differentiation battleground has shifted from raw model capability to workflow ergonomics—session recovery, cross-context continuity, permission model UX, and plugin ecosystems are now the primary competitive axes. Community engagement is healthy but uneven: some repos maintain high-volume issue discussion while others rely on PR velocity and discussions as primary channels.

---

## 2. Activity Comparison

| Tool | Issues (active/total) | PRs (last 24h) | Discussions | Releases (last 24h) | Community Channel Mode |
|------|----------------------|----------------|-------------|---------------------|------------------------|
| **Claude Code** | 50 / — | 0 | None reported | v2.1.337 | Issues-centric; discussions sparse |
| **OpenAI Codex** | — / — | 10+ merged | 5 active | 13 alpha releases | PR-driven; discussions active |
| **Gemini CLI** | 50 / — | 32 total | None reported | v0.73.0-nightly | Issues + PRs both high-volume |
| **Copilot CLI** | 45 / — | 1 merged | None reported | 3 releases (v1.0.121–122-1) | Releases-driven cadence |
| **OpenCode** | 50 / — | ~15+ in flight | 0 | v2.4.5 | Issues + PRs both active |
| **Pi** | 46 / — | ~15+ in flight | 1 active | None | Issues + PRs balanced |
| **Qwen Code** | — / — | ~10+ in flight | 0 | v0.29.4-nightly | PR-driven; CI failures dominate issues |

> **Note on "N/A" vs. "None reported":** Several repos have disabled the traditional Issues or PRs trackers upstream and route all community interaction through Discussions. On today's data, all seven tools maintained active Issues and PRs channels, so no "N/A" designations apply for this period.

---

## 3. Shared Feature Directions

The following requirements surface across three or more tool communities, indicating genuine ecosystem-wide pain points:

### Authentication & Identity Modernization

| Tool | Evidence |
|------|----------|
| Claude Code | #84862 — Passkey/WebAuthn sign-in (253 👍, 57 comments) |
| Copilot CLI | #5611 — Microsoft Entra keyboard input broken on macOS; #4378 — GHEC data residency failures |
| Gemini CLI | `workspaceIndependent` MCP flag; auth config propagation |
| OpenCode | #48991 — Configurable model fallback; #59387 — free tier auth/usage failures |

**Cross-tool signal:** Every tool is grappling with authentication complexity. Multi-account workflows, passkey adoption, and session-scoped credential scopes are universal asks. The distinction is urgency: Claude Code users have mobilized 250+ votes behind passkeys, while others address auth tangentially through bug fixes.

### Subagent & Multi-Agent Reliability

| Tool | Evidence |
|------|----------|
| Claude Code | #113588 — Side sessions blocked from `.claude/` writes; #89785 — multi-account support |
| Gemini CLI | #22323 — Subagent reports GOAL on MAX_TURNS; #21968 — model doesn't invoke skills autonomously |
| Copilot CLI | #105099 — Trusted sessions for nested child sessions; session archive/restore (#3518, 12 👍) |
| OpenCode | #27110 — Parallel subagent concurrency cap (45 👍, most-upvoted feature request) |
| Qwen Code | Managed Agent gate failures across 28+ tests; parked handoff stabilization |

**Cross-tool signal:** Subagents are now first-class, but reliability is inconsistent. The three core problems are: (1) recovery misreporting (hitting limits but showing success), (2) permission propagation across nested sessions, and (3) unbounded parallelism exhausting resources. The feature request for configurable subagent concurrency in OpenCode (45 👍) is likely representative of demand across all tools.

### Windows Platform Parity

| Tool | Evidence |
|------|----------|
| Claude Code | #113588, #102613, #82886 — regressions in permissions, window drag, TUI mouse selection |
| Codex | #62722 — Relaunch fails; #35940 — sandbox leaks lsass; #34061 — disk usage from subagents |
| Gemini CLI | #30516 — Image paste fix for WSLg; CRLF normalization; node-pty multi-stage Docker build |
| Copilot CLI | #4683 — PowerShell ConstrainedLanguage errors; #4468 — extension-host process leaks |
| OpenCode | ripgrep permission suppression; request queue stall serialization |
| Pi | #9129 — bash timeout orphans; #12749 — MCP stdio servers never reaped on Windows |
| Qwen Code | #19131 — pull_request_target workflow failures; Managed Agent gate instability |

**Cross-tool signal:** Windows represents the most fragmented platform experience across the ecosystem. Each tool has distinct but overlapping Windows failures: process lifecycle leaks, permission model conflicts, terminal rendering differences, and CI/CD integration gaps. This is the single most consistent cross-tool pain point.

### Token Efficiency & Context Management

| Tool | Evidence |
|------|----------|
| Claude Code | Mod pane scroll optimization; clickable file paths reduce redundant navigation |
| Gemini CLI | #19561 — Tactful Extraction for token-frugal reads; AST-aware file reads investigation |
| OpenCode | Omit skill descriptions from model-facing catalogs (stable default); compact web search instructions |
| Qwen Code | #13113 — 256 MiB transcript ceiling; O(N²) file_history_snapshot growth |

**Cross-tool signal:** Token economy is now a first-class engineering concern. Tools are converging on surgical file reading (AST-aware, method-bounded), prompt hygiene (stripping descriptions, compact hints), and transcript lifecycle management (archival, compaction, hard limits).

### Plugin & Extension Ecosystem

| Tool | Evidence |
|------|----------|
| Claude Code | `/plugin install <git address>` — direct git repo installation |
| Gemini CLI | #20079 — Symlink agents not recognized; MCP server reconnection resilience |
| Copilot CLI | HTTPS ZIP plugin installation with SHA-256 verification; OTel provenance for plugins |
| OpenCode | V2 TUI composer inaccessible to plugins; MCP tool visibility in web UI |

**Cross-tool signal:** Plugin installation UX is maturing (git URLs, ZIP archives, version verification), but plugin integration into core UI/APIs lags. The plugin API surface for accessing internal state (TUI composer, MCP tool inputs/outputs) is a recurring gap.

---

## 4. Differentiation Analysis

| Axis | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|------|-------------|-------------|-----------|------------|----------|-----|-----------|
| **Primary differentiator** | Anthropic model integration + mod system | SDK breadth + enterprise hosting | Google model ecosystem + MCP-first | GitHub integration + org policies | OSS neutrality + broad provider support | Developer ergonomics + CLI-first | Alibaba/Qwen model support + E2E testing |
| **Target user** | Developers preferring Anthropic models; plugin authors | Enterprise teams needing hosted + local options | Google Cloud users; MCP-native workflows | GitHub Enterprise organizations | Provider-agnostic developers; OSS contributors | CLI power users; terminal-centric workflows | Teams using Qwen/Alibaba cloud; E2E validation workflows |
| **Subagent approach** | Side sessions with shared context | Managed Agent with fault gates | Codebase Investigator subagent; skill invocation | Extension-host subprocess model | Experimental concurrency cap | Durable runtime; AgentSession-backed | Managed Agent with fault tolerance testing |
| **Auth model** | Account-scoped with multi-account demand | Per-provider with Guardian policy enforcement | API key + MCP server auth | Org-level with Entra/SAML | Model fallback + free tier issues | Extension lifecycle auth hooks | GitHub OAuth + provider tokens |
| **Plugin ecosystem** | Mods with TUI/Markdown/UI APIs | Agent Plugins 1.0 with `.instructions.md` | Skill discovery + MCP server registry | Marketplace ZIP + OTel plugin tracing | V1 plugin compatibility gap | Extension re-registration lifecycle | Managed external Workspace Skills |
| **Release cadence** | Stable releases; moderate velocity | 13 alpha releases/48h (sprint mode) | Nightly-focused; v0.73 milestone | 3 releases/24h (fast patch cycle) | Stable + nightly | Release cadence unclear | Nightly + CI-driven stability issues |

**Key differentiators in depth:**

**Claude Code** differentiates primarily through its mod system—allowing developers to extend the CLI with custom UI, prompts, and keyboard handlers. The community's focus on passkeys and multi-account support signals a power-user audience that values security and identity flexibility. The Desktop app generates disproportionate issue volume, suggesting a split between CLI-native and GUI-native users with different pain profiles.

**OpenAI Codex** is the most enterprise-oriented, with Guardian policy enforcement, MCP server lifecycle management, and approval workflows for protected operations. The 13-alpha-release sprint suggests a team in heavy feature integration mode. The browser use upgrade (0.3.0 with iframe handling) signals investment in web automation workflows.

**Gemini CLI** is the most MCP-native—every feature seems designed through the lens of MCP server integration (workspaceIndependent flags, before/after tool hooks with tool_call_id, per-thread search backend selection). The codebase investigator subagent and AST-aware file reads investigation indicate investment in code understanding rather than just code generation.

**Copilot CLI** differentiates through GitHub organization integration—enterprise admin policies, managed settings, data residency support for GHEC. The 3-release cadence in 24 hours (v1.0.121–122-1) shows a reactive patch model. The plugin system with OTel provenance enables enterprise observability requirements.

**OpenCode** occupies the provider-neutral OSS niche. Its most distinctive features are the experimental subagent concurrency cap (responding to community demand), TUI composer extensibility (a developer-facing API gap), and cross-platform parity work. The 440-comment free tier issue (#59387) indicates significant free/light user base with distinct concerns.

**Pi** is the most developer-ergonomics-focused, with its Rust session scanner, chord process locking for macOS/BSD, and granular control over MCP server lifecycle. The managed settings feature (admin-controlled system-wide config) bridges personal and enterprise use cases. The CLI-first design philosophy manifests in minimal GUI dependencies.

**Qwen Code** differentiates through Alibaba/Qwen model integration and a heavy investment in automated testing infrastructure (Managed Agent fault gates, E2E test suites). The CI reliability crisis (Managed Agent gate failures across 28+ tests) is both a pain point and evidence of ambitious automated validation goals. The E2E testing focus suggests a target audience of teams doing large-scale code generation with high reliability requirements.

---

## 5. Community Momentum & Maturity

### High-Momentum Repositories

**OpenAI Codex** — 13 alpha releases in 48 hours, 10+ PRs merged, 5 active discussions, and broad feature diversity (MCP, TUI, Docker, OTel, enterprise BYOK). This is the fastest-iterating repository by release count. The discussion ecosystem is also the most active, with community-built tools (DDK mesh, Memlayer, Siftelo) emerging organically.

**Gemini CLI** — 32 PRs total with significant architectural work (Docker multi-stage build, AST-aware tooling investigation, WSL2 clipboard fix). The codebase investigator subagent and schemaToType fixes suggest deep investment in code understanding capabilities.

**Qwen Code** — Despite CI instability, 10+ PRs in flight covering multi-agent collaboration, provider expansion, and performance optimization. The managed agent fault gate testing framework is unique in the ecosystem.

### Stable- cadence Repositories

**Claude Code** — No PRs in the last 24 hours but a stable release (v2.1.337) with meaningful features. Community engagement is concentrated in issues (253 👍 for passkeys) rather than discussions or rapid PR churn. Suggests a more mature, stable-release-oriented development model.

**Copilot CLI** — Three releases in 24 hours with a reactive patch model. The CI-driven issue generation (automated "Main CI failed" issues) indicates heavy automation but relatively focused feature development around authentication, MCP, and terminal rendering.

### Community Depth Comparison

| Tool | Issue engagement | PR diversity | Discussion ecosystem | Unique community signals |
|------|-----------------|--------------|---------------------|--------------------------|
| **Claude Code** | Highest single-issue vote (253 👍) | Low (0 PRs) | Sparse | Passkey demand; Desktop app focus |
| **OpenAI Codex** | Balanced across issues/discussions | High | Rich (DDK, Memlayer, Siftelo) | Multi-agent mesh; handoff fidelity |
| **Gemini CLI** | High PR-driven | Very high | Sparse | AST-aware tooling; MCP-first design |
| **Copilot CLI** | Moderate | Very low (1 PR) | Sparse | Org policy; managed settings |
| **OpenCode** | High (45 👍 subagent cap) | High | Sparse | OSS neutrality; free tier concerns |
| **Pi** | Moderate | High | 1 discussion | Developer ergonomics; Windows parity |
| **Qwen Code** | CI-failure dominated | High | Sparse | E2E testing; Alibaba ecosystem |

---

## 6. Trend Signals

### 1. Multi-Agent Orchestration Is Table Stakes — Reliability Isn't There Yet

Every tool has introduced subagents or parallel session capabilities, but the reliability infrastructure is immature across the board. Subagents misreport success on MAX_TURNS (Gemini CLI), side sessions lose write permissions (Claude Code), and parallel subagents exhaust resources (OpenCode). The community is asking for: concurrency caps, recovery semantics, and permission propagation across agent hierarchies. **Developers integrating multi-agent workflows should expect to encounter edge cases and build their own guardrails until this stabilizes.**

### 2. Windows Is the New "Works on Linux" Problem

Six of seven tools exhibit significant Windows-specific issues: process leaks, permission conflicts, TTY/ConPTY rendering, CRLF handling, and sandbox lifecycle bugs. This mirrors the historical Linux-on-Windows friction from Docker and WSL adoption. **Teams standardizing on Windows development environments should evaluate tool support carefully—the Windows experience is materially behind macOS/Linux parity across all seven tools.**

### 3. Plugin Ecosystems Are Maturing but API Surfaces Lag

Plugin installation UX is converging (git URLs, ZIP archives, version verification), but the extension APIs into core UI and workflow components are inconsistent. Claude Code's mod system, Gemini CLI's MCP hooks, Copilot CLI's OTel plugin tracing, and OpenCode's inaccessible TUI composer all represent the same underlying gap: **plugin authors cannot reach deep enough into the host application's state to build truly integrated experiences.**

### 4. Token Economy Is a First-Class Engineering Concern

The shift from "context window as unlimited resource" to "token-efficient workflows as a feature" is evident across all tools. AST-aware file reading (Gemini CLI), skill description stripping (OpenCode), compact search instructions (OpenCode), and transcript archival/compaction (Qwen Code, Copilot CLI) all reflect the same economic reality. **Developers should expect tools to increasingly optimize token usage as a competitive differentiator, with features like "tactful extraction" and surgical file reads becoming standard.**

### 5. Enterprise Authentication Is a Bottleneck

The convergence of multi-account support requests (Claude Code), Entra auth bugs (Copilot CLI), GHEC data residency failures (Copilot CLI), and free tier instability (OpenCode) indicates that authentication infrastructure is the current limiting factor for enterprise adoption. Passkey/WebAuthn support, multi-account session management, and org-level policy propagation are the top requests. **Enterprise buyers evaluating these tools should treat authentication parity as a critical evaluation criterion—the current state varies widely and affects daily usability.**

### 6. Community-Built Coordination Layers Are Emerging

The OpenAI Codex ecosystem has produced DDK (peer-to-peer task handoff), Memlayer (cross-session evidence tracking), and Siftelo (Git-aware project handoff verification) as independent community projects. This pattern—where the tool's limitations generate community solutions—suggests **genuine demand for multi-session, long-running, collaborative workflows that no single tool currently satisfies natively.**

---

*Cross-tool analysis synthesized from GitHub community data for 2026-12-05. Individual tool digests should be consulted for repo-specific details.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to analyze the Claude Code Skills community data from the official anthropics/skills repository as of 2026-12-05. They want a professional technical report with specific sections covering:

1. Top Skills Ranking - most-discussed PRs by comments
2. Community Demand Trends - from Issues
3. High-Potential Pending Skills - active PRs not yet merged
4. Skills Ecosystem Insight - one-sentence summary

Let me analyze the data:

**Most-discussed PRs (sorted by comments - but wait, all show "undefined" for comments)**

Looking at the PR data, I notice all PRs have "Comments: undefined" which is interesting. However, I should analyze them by their engagement level - looking at the summary content, recency, and activity patterns.

Let me identify the top PRs by engagement/attention:

1. **#1742** - fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
   - Kuldeeep18 | Created: 2026-09-08 | Updated: 2026-10-08
   - Addresses breaking changes in MCP 2.0.0 API

2. **#1298** - fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
   - MartinCajiao | Created: 2026-06-10 | Updated: 2026-09-16
   - Cross-platform trigger evaluation fixes

3. **#1245** - Add notion-spec-to-implementation and quantitative-resume-auditor skills
   - mrdesouzaphd-cmyk | Created: 2026-06-02 | Updated: 2026-10-15
   - Two new skills for Notion integration and resume auditing

4. **#1980** - webapp-testing: avoid shell=True in with_server.py
   - Pcmhacker-piro | Created: 2026-10-06 | Updated: 2026-11-01
   - Security fix (CWE-78 command injection)

5. **#1792** - fix(docx): report LibreOffice timeout as an error and verify the output
   - TINGyu123644 | Created: 2026-09-19 | Updated: 2026-11-01
   - Better error handling for docx processing

6. **#1771** - feat(skills): add proofcore-contract-auditor for smart contract notarization
   - ProofCore-Protocol | Created: 2026-09-15 | Updated: 2026-09-16
   - Blockchain/smart contract auditing capability

7. **#1730** - fix(academy-guide): replace dead academy.claude.com/resources URLs
   - GISWLH | Created: 2026-09-06 | Updated: 2026-12-02
   - URL maintenance fix

8. **#1703** - Add md2video-audio skill
   - 70v-Yoyo | Created: 2026-09-01 | Updated: 2026-09-15
   - Markdown to video conversion with audio

9. **#525** - Add pyxel skill for retro game development
   - kitao | Created: 2026-03-05 | Updated: 2026-11-01
   - Pyxel game engine integration

10. **#2019** - fix(xlsx): resolve worksheet-scoped defined names and aliases
    - reginaldalfret | Created: 2026-10-14 | Updated: 2026-11-03
    - Spreadsheet formula resolution improvements

Looking at the issues data, I can see several key themes emerging. The highest-impact issue is #492 about security vulnerabilities with skills under the anthropic/ namespace creating trust boundary problems. There are also requests for organization-wide skill sharing capabilities and documentation improvements. The remaining issues focus on specific skill functionality gaps like evaluation trigger detection and YAML parsing edge cases.

The most-requested skills include those for reasoning quality validation, compact memory handling, and agent governance frameworks. These suggest users want better control over skill behavior and more sophisticated tooling for agent workflows. #525 - pyxel (retro game dev, longest running)
- #514 - document-typography

Looking at the most active discussions, the security concern in issue #492 has generated 46 comments with notable disagreement about namespace conventions. The other major discussions center on skill sharing limitations and evaluation trigger reliability. The most-requested capabilities involve org-wide sharing infrastructure and improved trigger detection for evaluation scenarios.
</think>


# Claude Code Skills Community Highlights Report

**Repository:** [anthropics/skills](https://github.com/anthropics/skills)  
**Data Snapshot:** 2026-12-05  
**Analysis Scope:** Top 20 PRs by engagement, Top 15 Issues by comments

---

## 1. Top Skills Ranking

The following PRs represent the most active Skill development discussions. All are currently **OPEN**, indicating ongoing community contribution and review cycles.

| PR | Skill/Component | Author | Status | Key Focus |
|----|----------------|--------|--------|-----------|
| [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing` | Pcmhacker-piro | OPEN | **Security fix (CWE-78)**: Eliminates `shell=True` command injection risk in `with_server.py`. Critical hardening for test infrastructure. |
| [#2019](https://github.com/anthropics/skills/pull/2019) | `xlsx` | reginaldalfret | OPEN | **Formula resolution**: Fixes false negatives in external link detection for worksheet-scoped defined names and aliases. |
| [#1792](https://github.com/anthropics/skills/pull/1792) | `docx` | TINGyu123644 | OPEN | **Error handling**: Reports LibreOffice timeout as error and validates output DOCX for revision marks. |
| [#1730](https://github.com/anthropics/skills/pull/1730) | `academy-guide` | GISWLH | OPEN | **URL maintenance**: Replaces 2 hard-404 documentation URLs with canonical Academy library links (verified HTTP 200). |
| [#1742](https://github.com/anthropics/skills/pull/1742) | `mcp-builder` | Kuldeeep18 | OPEN | **MCP 2.0 compatibility**: Adapts to renamed `streamable_http_client` module and updated header configuration API. |
| [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor` | ProofCore-Protocol | OPEN | **Web3 tooling**: New skill for Solidity/Rust smart contract static analysis with TON Blockchain audit anchoring. |
| [#1703](https://github.com/anthropics/skills/pull/1703) | `md2video-audio` | 70v-Yoyo | OPEN | **Content conversion**: Zero-cost Markdown-to-MP4 pipeline with Marp slides and TTS voiceovers. |
| [#525](https://github.com/anthropics/skills/pull/525) | `pyxel` | kitao | OPEN | **Retro game dev**: Skill for creating/debugging Pyxel games with headless input-driven runs and frame inspection. |

**Notable Pattern:** 6 of 8 top PRs are bug fixes vs. 2 new feature proposals. The ecosystem shows strong emphasis on reliability and security hardening.

---

## 2. Community Demand Trends

Issue discussions reveal concentrated demand in three areas:

### Security & Trust (#492 — 46 comments, highest engagement)
**Issue:** [Community skills under `anthropic/` namespace enable trust boundary abuse](https://github.com/anthropics/skills/issues/492)  
Users may grant elevated permissions to community skills believing they are official. This represents the most active community debate in the dataset.

### Platform Infrastructure
- **Org-wide skill sharing** ([#228](https://github.com/anthropics/skills/issues/228), 17 comments): Direct sharing links and shared library requested.
- **Account management** ([#1143](https://github.com/anthropics/skills/issues/1143), 7 comments, 21 👍): Email change capability for workspace continuity.
- **Plugin deduplication** ([#189](https://github.com/anthropics/skills/issues/189), 6 comments): `document-skills` and `example-skills` install identical content.

### Developer Experience
- **Trigger evaluation reliability** ([#556](https://github.com/anthropics/skills/issues/556), 13 comments): `run_eval.py` achieves 0% trigger rate—evaluation framework itself broken.
- **Parallel worker UUID collisions** ([#1352](https://github.com/anthropics/skills/issues/1352), 6 comments): Systematic false negatives with `--num-workers > 1`.
- **Context window exhaustion** ([#1487](https://github.com/anthropics/skills/issues/1487), 5 comments): `claude-api` skill injects ~156k tokens in single call.

### Proposed New Skill Directions
- **Reasoning Quality Gate Pipeline** ([#1385](https://github.com/anthropics/skills/issues/1385), 8 comments): Pre-task calibration → adversarial review → delivery verification.
- **Compact-memory** ([#1329](https://github.com/anthropics/skills/issues/1329), 10 comments): Symbolic notation for persistent agent state.
- **Agent-governance** ([#412](https://github.com/anthropics/skills/issues/412), 6 comments): Policy enforcement, threat detection, trust scoring.

---

## 3. High-Potential Pending Skills

These active PRs represent novel capabilities likely to merge soon based on recency and specificity:

| PR | Skill | Author | Est. Value | Link |
|----|-------|--------|------------|------|
| `proofcore-contract-auditor` | Smart contract static analysis + TON blockchain notarization | ProofCore-Protocol | Web3/DeFi niche | [#1771](https://github.com/anthropics/skills/pull/1771) |
| `md2video-audio` | Markdown → MP4 with TTS voiceovers | 70v-Yoyo | Content creators | [#1703](https://github.com/anthropics/skills/pull/1703) |
| `pyxel` | Retro game development framework | kitao | Game devs, education | [#525](https://github.com/anthropics/skills/pull/525) |
| `notion-spec-to-implementation` | Spec → Notion task breakdown | mrdesouzaphd-cmyk | Project management | [#1245](https://github.com/anthropics/skills/pull/1245) |
| `quantitative-resume-auditor` | Resume scoring/analysis | mrdesouzaphd-cmyk | HR/recruiting | [#1245](https://github.com/anthropics/skills/pull/1245) |
| `scnet-hpc` | HPC cluster SSH/Slurm workflows | lql341 | HPC/Academic | [#1615](https://github.com/anthropics/skills/pull/1615) |

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is for reliability hardening and evaluation tooling**—with 46 comments on a security namespace trust issue and critical bugs in trigger evaluation (`run_eval.py` 0% success rate) indicating that foundational skill infrastructure robustness is the ecosystem's primary pain point, ahead of new capability requests.

---

*Report generated from public GitHub data. All linked issues/PRs are accessible at https://github.com/anthropics/skills.*

---

<think>The user wants me to generate a Claude Code community digest for 2026-12-05 based on the provided GitHub data. Let me analyze the data and create a structured digest.

Looking at the data:

1. **Latest Releases**: v2.1.337 - with changes to mod panes, key handling, progress spinners, clickable file paths, and new plugin install command

2. **Latest Issues**: 50 total items, showing top 30 by comment count. I need to pick 10 noteworthy ones.

3. **Latest Pull Requests**: 0 items in last 24h

4. **Discussions**: None provided

Let me structure this properly:

**Releases**:
- v2.1.337: Added overflowY scroll for mod panes, unbound chords in ui.key, spinner for running Progress, clickable file paths in mod Markdown, and new `/plugin install <git address>` command

**Hot Issues** (picking 10 most impactful):
1. #84862 - Passkey (WebAuthn) sign-in - 57 comments, 253 👍 - Major auth enhancement
2. #89785 - Multi-account support - 15 comments - Very important for power users
3. #93471 - Alt/AltGr key issue on Linux - 11 comments - Usability issue
4. #20536 - bypassPermissions not working in VS Code - 11 comments - Security/permissions issue
5. #62804 - Code block displaying as inline - 10 comments - UI bug
6. #113588 - Side sessions can't write to .claude/ - 6 comments, regression
7. #111239 - Activity panel not staying pinned - 6 comments
8. #102613 - Window drag fails on macOS - 6 comments
9. #105099 - Trusted sessions setting request - 6 comments
10. #82886 - Fullscreen TUI disables mouse selection - 6 comments


11. #89223 - WSL image paste fails - 6 comments
12. #91523 - Orphaned find.exe processes - 6 comments
13. #108098 - AskUserQuestion hides assistant text - 5 comments
14. #102392 - Projects don't follow account switch - 5 comments
15. #113251 - Chrome extension token stuck - 5 comments
16. #101654 - Chrome extension permission popup fires repeatedly - 5 comments
17. #113919 - Linux ppc64 big-endian request - 4 comments
18. #94536 - Reply opens popup without dictation - 4 comments
19. #79655 - Chrome on WSL support - 4 comments
20. #112943 - Plugin pane tab not closing - 3 comments
21. #111027 - Auto-updater reinstalls same version - 3 comments
22. #108145 - Voice call when session blocked - 3 comments
23. #93677 - Cowork domain allowlist issue - 3 comments
24. #99530 - Minimize task chips request - 3 comments
25. #113257 - Read-aloud missing in Projects - 2 comments
26. #113677 - Artifact comment wake regression - 2 comments
27. #100743 - Remote control sessions archived - 2 comments
28. #110539 - Cost/claude-code-web bug - 1 comment
29. #114135 - False positive cybersecurity flag - 1 comment

Feature requests cluster around multi-account support (#89785), account switching, and UI/UX improvements like task chip minimization (#99530). Several issues address platform-specific problems: WSL image handling (#89223), macOS window interactions (#102613), and Chrome extension permission loops (#101654, #113251). Performance concerns include orphaned processes (#91523) and auto-updater bugs (#111027). Auth enhancements focus on passkey support (#84862) and voice-based notifications (#108145).

The release introduces mod pane customization options, plugin installation from git repositories, and UI refinements. Desktop applications show concentrated activity around session management (#113588, #111239), with multi-account workflows gaining attention (#89785, #102392). Several regression issues need prioritization, particularly around clipboard operations in WSL and window behavior on macOS.

There's strong demand for passkey authentication across platforms, multi-account switching capabilities, and trusted session handling. Platform coverage gaps exist—Linux ppc64 support hasn't been addressed, and WSL integration needs work. Regression testing appears insufficient given the number of platform-specific bugs surfacing.
</think>


# Claude Code Community Digest

## December 5, 2026

---

## Today's Highlights

Claude Code v2.1.337 ships with a new `/plugin install <git address>` command, enabling direct installation of plugins from git repositories via SSH, HTTPS, or shorthand owner/repo syntax. The release also includes UI refinements for mod development (scrollable panes, clickable file paths, progress spinners) and keyboard chord improvements. Meanwhile, the community continues to push for passkey authentication and multi-account support, with the passkey feature request now sitting at 253 👍 after four months of discussion.

---

## Releases

### v2.1.337
**Released:** December 5, 2026

| Component | Change |
|-----------|--------|
| **Terminal** | New `/plugin install <git address>` command — supports `git@`, `https://`, and `owner/repo` formats |
| **Mod UI** | Added `overflowY="scroll"` for pane containers |
| **UI API** | Unbound chords in `ui.key` |
| **Progress** | Spinner now shown for running `Progress` indicators |
| **Markdown** | File paths in mod Markdown content are now clickable |

**Full Changelog:** https://github.com/anthropics/claude-code/releases/tag/v2.1.337

---

## Hot Issues

### 1. [FEATURE] Passkey (WebAuthn) sign-in for Claude accounts
**#84862** · `enhancement, area:auth` · 57 comments · 253 👍 · [Open](https://github.com/anthropics/claude-code/issues/84862)

> **Why it matters:** This is the highest-voted open issue in the repository. Users want passwordless authentication via passkeys across every Claude Code surface (CLI, Desktop, VS Code extension, Chrome extension). The community sees this as a critical security and usability upgrade, especially for multi-account users who currently juggle multiple credentials.

---

### 2. [FEATURE] Multi-account support and account switching
**#89785** · `enhancement, area:tui, area:auth` · 15 comments · 19 👍 · [Open](https://github.com/anthropics/claude-code/issues/89785)

> **Why it matters:** Power users working across personal, work, and client accounts need seamless switching without repeated re-authentication. This is compounded by issue #102392 noting that the new Projects (beta) feature doesn't sync across accounts, making multi-account workflows even more cumbersome.

---

### 3. [BUG] Alt/AltGr key auto-shows hidden menu bar on Linux Desktop
**#93471** · `invalid` · 11 comments · 4 👍 · [Open](https://github.com/anthropics/claude-code/issues/93471)

> **Why it matters:** On Linux, the Alt/AltGr key (commonly used for IME toggling in non-Latin languages) conflicts with Claude Desktop's hidden menu bar behavior. This is a significant accessibility and internationalization issue affecting users who rely on alternative keyboard layouts.

---

### 4. [BUG] bypassPermissions mode not working in VS Code extension
**#20536** · `bug, has repro, platform:windows, platform:linux, area:security, area:ide, platform:vscode, area:permissions` · 11 comments · 21 👍 · [Closed](https://github.com/anthropics/claude-code/issues/20536)

> **Why it matters:** Users relying on configured `bypassPermissions` for automated workflows are blocked when using the VS Code extension. Every command triggers permission prompts, breaking CI/CD and scripting use cases. The security implications of a permission bypass mechanism failing silently warrant close attention.

---

### 5. [BUG] Code Block Snippet displaying as Inline Code in chat
**#62804** · `bug, platform:macos, area:ide, platform:vscode, area:ui` · 10 comments · 11 👍 · [Closed](https://github.com/anthropics/claude-code/issues/62804)

> **Why it matters:** A rendering bug causing code blocks to display as inline text degrades the readability of technical conversations, especially when sharing diffs or multi-line code samples.

---

### 6. [BUG] Desktop app: side sessions can no longer Write/Edit anything under `.claude/`
**#113588** · `bug, has repro, platform:windows, regression, area:permissions, area:desktop` · 6 comments · 4 👍 · [Open](https://github.com/anthropics/claude-code/issues/113588)

> **Why it matters:** This is a fresh regression from version 18.19841.1 that breaks session management features. Side sessions are now blocked from writing to seat occupancy files and other `.claude/` internals, indicating an overzealous permission enforcement change.

---

### 7. [Desktop] Activity panel no longer stays pinned with split pane open
**#111239** · `bug, platform:macos, regression, area:desktop` · 6 comments · 15 👍 · [Open](https://github.com/anthropics/claude-code/issues/111239)

> **Why it matters:** Users who rely on the Activity panel (Session Rail) alongside chat transcripts are losing this workflow. The regression particularly impacts users with narrow transcript widths who depend on the pinned view for session navigation.

---

### 8. [BUG] Desktop (macOS): dragging window by top bar often fails
**#102613** · `bug, platform:macos, area:desktop` · 6 comments · 1 👍 · [Open](https://github.com/anthropics/claude-code/issues/102613)

> **Why it matters:** A basic window interaction regression on macOS. The drag failure is inconsistent but frequent, with native apps dragging reliably on the same machine, indicating a Claude Desktop-specific issue.

---

### 9. [FEATURE] Trusted sessions: bypass Allow dialog for nested child sessions
**#105099** · `enhancement, platform:macos, area:permissions, area:desktop` · 6 comments · 15 👍 · [Open](https://github.com/anthropics/claude-code/issues/105099)

> **Why it matters:** Users running automated or chained session workflows need to eliminate permission friction. This feature would enable a "trusted sessions" mode similar to SSH agent forwarding—trusting specific session types to spawn children without interactive prompts.

---

### 10. [Bug] Fullscreen TUI renderer disables mouse text selection
**#82886** · `bug, platform:windows, area:tui` · 6 comments · 7 👍 · [Open](https://github.com/anthropics/claude-code/issues/82886)

> **Why it matters:** On Windows, enabling fullscreen TUI mode breaks mouse-based text selection, which conflicts with clickable prompt features. This undermines workflows that rely on terminal text interaction, particularly in Windows Terminal environments.

---

## Key PR Progress

*No pull requests were merged or opened in the last 24 hours.*

---

## Feature Request Trends

Analyzing the current issue queue reveals several concentrated feature themes:

| Theme | Representative Issues | Demand Signal |
|-------|----------------------|---------------|
| **Authentication & Identity** | #84862 (Passkey/WebAuthn), #89785 (Multi-account), #102392 (Projects sync) | ~300 combined 👍 |
| **Session Management** | #105099 (Trusted sessions), #108145 (Voice alerts on block) | Strong interest |
| **Platform Expansion** | #113919 (Linux ppc64), #79655 (Chrome on WSL), #89223 (WSLg image paste) | Niche but vocal |
| **UI/UX Refinements** | #99530 (Minimizable task chips), #82886 (TUI mouse selection) | Ongoing |
| **Accessibility** | #113257 (Read-aloud in Projects), #93471 (IME/AltGr on Linux) | Critical for affected users |

---

## Developer Pain Points

The issue activity highlights recurring friction for Claude Code power users:

### 1. Authentication Fatigue
Multiple issues stem from auth complexity: token scope mismatches (#113251), OAuth 403 errors on Windows (#93967), and the overarching demand for passkey support (#84862). Users want modern, seamless authentication that doesn't interrupt focused work.

### 2. Regression Velocity
At least **4 active regressions** were reported this cycle:
- `.claude/` write permissions broken for side sessions (#113588)
- Activity panel pinning regressed (#111239)
- Artifact comment wake not arming in 2.1.334 (#113677)
- Window drag failures on macOS (#102613)

### 3. Desktop App Instability
The Desktop app generates disproportionate issue volume across:
- Window management (#102613, #100743)
- Split pane behavior (#111239)
- Auto-updater loops (#111027)
- Permission enforcement (#113588)

### 4. Cross-Platform Gaps
WSL/WSLg workflows remain problematic with:
- Image paste failures (BMP vs PNG path handling) (#89223)
- Chrome extension support still incomplete (#79655)
- Domain allowlist inconsistencies in Cowork mode (#93677)

### 5. Permission Prompt Overload
The combination of #20536 (bypassPermissions failure), #105099 (trusted sessions request), and #101654 (repeated permission popups in Chrome) indicates that the current permission model creates friction for automated and advanced workflows.

---

*Data sourced from [anthropics/claude-code](https://github.com/anthropics/claude-code) · Generated 2026-12-05*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>Let me analyze the GitHub data and create a structured digest for the OpenAI Codex community.

Let me organize the data:

**Releases:**
- rust-v0.176.0-alpha.14 through rust-v0.176.0-alpha.2 - these are all alpha releases in the 0.176.0 series

**Top Issues (by comment count):**
1. #62722 - Windows Quick relaunch fails (38 comments)
2. #62975 - Windows permissions selector issue (37 comments)
3. #29922 - Feature: monitor tool for background events (26 comments)
4. #34061 - Insane disk usage from subagents (25 comments)


5. #35940 - Windows sandbox leaks logon sessions (23 comments)
6. #62442 - GPT-6.2 Astra missing from usage breakdown (17 comments)
7. #59686 - Feature: reconcile MCP dispatch after UNKNOWN outcome (17 comments)
8. #25431 - Expose spellchecking settings [CLOSED] (17 comments)
9. #34871 - Arabic RTL text rendering on Windows [CLOSED] (11 comments)
10. #48894 - Sign-in failed: workspace routing discovery timed out (11 comments)

Now looking at the most active pull requests and discussions to understand what's getting the most engagement from the community. Looking at the rest of the PRs merged recently, I see several focused on improving the CLI experience and infrastructure—like making skill descriptions optional by default, refining how web search instructions are presented, and enabling colons in metric tag values. There are also some backend improvements around plugin support and Guardian message handling. On the discussion side, I'm noticing some interesting community projects like a peer-to-peer handoff system and cross-session evidence tracking that show how developers are extending the platform.

Now I'm identifying the key patterns across all this activity—Windows platform issues are dominating the bug reports, particularly around session management and permissions, while the community is pushing for better background task handling and infrastructure refinements.
</think>


# OpenAI Codex Community Digest — 2026-12-05

---

## 1. Today's Highlights

The Codex Rust SDK surged through 13 alpha releases (v0.176.0-alpha.2 through v0.176.0-alpha.14) in the last 24 hours, signaling a fast-moving sprint toward a stable milestone. On the desktop side, Windows regressions dominate community attention — particularly around quick relaunch failures and sandbox permission flows — while several merged PRs landed polished improvements to TUI status lines, Guardian reporting, and model-prompt hygiene.

---

## 2. Releases

**Rust SDK — v0.176.0-alpha.2 through v0.176.0-alpha.14 (13 releases, 2026-12-04/05)**

A rapid-fire sequence of alpha releases in the v0.176.0 branch landed across the last 48 hours. No individual release notes were attached to these tags, but the cadence suggests active integration of recent PR merges (see §4). No stable channel updates were recorded.

- [github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.14)

---

## 3. Hot Issues

### 🔴 High Priority / High Engagement

**#62722 — [Windows] Quick relaunch fails with "Connection for host ID local not found"**
*38 comments · 10 👍 · Open · Platform: Windows*
A regression introduced in the Microsoft Store package (build 26.1117.31558) causes Codex to fail relaunching when a local session was active. Multiple affected users report needing a full app restart, disrupting workflow. The issue is actively trending with 38 comments — the highest in this window.
🔗 [Issue #62722](https://github.com/openai/codex/issues/62722)

**#62975 — [Windows][ChatGPT Desktop/Work] Permissions selector disappears after first message; Work home forces Cloud/TPP with no Local option**
*37 comments · 15 👍 · Open · Platform: Windows 11 Home*
Users on Windows 11 Home are blocked from using Local mode after sending their first message in a session, because the permissions picker silently vanishes. 15 👍 makes this one of the most liked open issues. Affects core subscription tiers (ChatGPT Pro).
🔗 [Issue #62975](https://github.com/openai/codex/issues/62975)

**#34061 — Insane Codex Disk Usage from Subagents**
*25 comments · 6 👍 · Open · Platform: macOS*
Subagent sessions are consuming disproportionate disk space — the reporter's Codex doctor report shows multi-GB rollover files accumulating on a lightly used machine. This is a resource-leak issue that threatens long-running session viability.
🔗 [Issue #34061](https://github.com/openai/codex/issues/34061)

**#35940 — Windows: `codex sandbox` leaks one logon session per invocation (lsass grows until reboot)**
*23 comments · 4 👍 · Open · Platform: Windows 11 Pro*
Every `codex sandbox` invocation spawns an interactive Windows logon session that is never cleaned up, causing the lsass.exe process to grow indefinitely. Affects codex-cli 0.144.3 and 0.146.0. A serious production stability concern on Windows CI/developer machines.
🔗 [Issue #35940](https://github.com/openai/codex/issues/35940)

**#29922 — Feature: an agent-callable `monitor` tool that wakes Codex on background events (logs, files, builds, CI)**
*26 comments · 12 👍 · Open · CLI & Desktop*
This is the highest-engagement feature request in the window (12 👍, 26 comments). The core ask: Codex currently sits idle between turns and cannot react to file changes, log events, or CI pipeline signals. A `monitor` tool would enable event-driven, non-polling reactivity — a significant architectural enhancement.
🔗 [Issue #29922](https://github.com/openai/codex/issues/29922)

**#48894 — Sign-in failed: workspace routing discovery timed out**
*11 comments · 12 👍 · Open · Platform: Ubuntu*
A regression affecting Linux desktop users causes sign-in to fail with a routing discovery timeout. Multiple versions (including stable) are affected. High 👍 count indicates broad Linux community impact.
🔗 [Issue #48894](https://github.com/openai/codex/issues/48894)

### 🟡 Notable / Recurring Patterns

**#62442 — GPT-6.2 Astra missing from the desktop Codex usage breakdown**
*17 comments · 1 👍 · Open · Platform: macOS*
The usage dashboard in Codex Desktop omits the GPT-6.2 Astra model from its billing breakdown, making it impossible for users to track spend against their quota. Affects ChatGPT Work subscribers.
🔗 [Issue #62442](https://github.com/openai/codex/issues/62442)

**#59686 — Feature: reconcile original MCP dispatch and one-shot Guardian approval after an UNKNOWN outcome**
*17 comments · 0 👍 · Open · CLI*
When a protected one-shot MCP write completes in a way that cannot be observed, Codex/Guardian may reject subsequent actions because the earlier approval was already consumed. This feature request seeks an explicit retry or reconciliation path for the UNKNOWN state.
🔗 [Issue #59686](https://github.com/openai/codex/issues/59686)

**#22860 — Codex Desktop on macOS flickers generated text while response is in progress**
*9 comments · 6 👍 · Open · Platform: macOS*
Assistant text in the macOS desktop app visually refreshes/re-renders during streaming, creating an uncomfortable reading experience. Despite moderate comment count, 6 👍 signals real user frustration.
🔗 [Issue #22860](https://github.com/openai/codex/issues/22860)

**#29370 — Blocked goal does not transition back to active when user resumes and agent continues work**
*5 comments · 4 👍 · Open · App*
A goal that was manually blocked by a user remains visually and programmatically blocked even after the user resolves the blocker and explicitly resumes. The UI footer continues to show "Goal blocked" and the Resume goal control misbehaves.
🔗 [Issue #29370](https://github.com/openai/codex/issues/29370)

---

## 4. Key PR Progress

| # | PR Title | Impact |
|---|---|---|
| **#65817** | Include file-backed tool audio transcripts in Guardian context | Guardian review logs will now capture transcripts from file-backed audio tool outputs, closing a reporting blind spot. |
| **#65816** | Show staged Cloud model selections in the TUI status line | TUI status line now reflects the staged model and reasoning effort immediately, plus updates the terminal title and status-line JSON. |
| **#65815** | Let app-server clients choose a web search backend per thread | New experimental `useSearchMcp` parameter on `thread/start`, `thread/resume`, and `thread/fork` gives clients fine-grained control over search routing. |
| **#65812** | Omit skill descriptions from model-facing catalogs by default | Makes `omit_skill_descriptions` stable and enabled by default, reducing prompt payload size by stripping descriptions while keeping names and file paths. |
| **#65811** | Default to compact standalone web search instructions | Streamlines the `web.run` description for non-selected models, reducing token overhead while retaining full hints for explicitly selected models. |
| **#65810** | Allow approved inference providers with managed gateway enrollment | Administrators can now offer third-party inference providers alongside an enrolled managed gateway for policy delivery — unblocks enterprise BYOK deployments. |
| **#65808** | Move TUI transcript history edits into `ThreadView` | Refactors TUI state management: selected conversation widget, transcript, scrollback, and presentation state now live in a single `ThreadView`, reducing top-level coupling. |
| **#65807** | Preserve client turn IDs in lifecycle events and history | Turn lifecycle records now carry the caller-supplied `client_turn_id`, enabling reliable matching of recorded turns to originating requests after recovery. |
| **#65786** | Support long Git paths in Windows plugin checkouts | Passes `-c core.longpaths=true` on Windows Git invocations, fixing plugin repository checkouts that fail under `CODEX_HOME` due to Windows `MAX_PATH` limits. |
| **#65782** | Allow colons in metric tag values | Model identifiers like `provider:model:rev` (with colons) are now accepted in metric tags, enabling full model qualification in session telemetry. |

---

## 5. Hot Discussions

### 💡 Ideas

**#65704 — Preserve the bottom "Worked for" completion timestamp in Codex CLI across updates**
*0 comments · 1 👍 · Author: Shero7777777-cpu*
Requests that the elapsed work duration and completion timestamp (e.g., `Worked for 54s • 12:47`) printed at the end of Codex CLI output be preserved as a stable UI element across version upgrades. Currently it may be lost or reformatted.
🔗 [Discussion #65704](https://github.com/openai/codex/discussions/65704)

### 🛠️ Show and Tell

**#64655 — DDK Session Mesh: peer-to-peer task handoff and review across Codex sessions**
*2 comments · 1 👍 · Author: qdxiao*
A third-party framework, DDK, enables existing Codex sessions to delegate tasks recursively to peers and review results one level at a time. A human assigns a goal to one session; that session picks suited peers for subtasks and passes only relevant context. Represents an emerging pattern for multi-agent coordination.
🔗 [Discussion #64655](https://github.com/openai/codex/discussions/64655)

**#63534 — Memlayer v0.4.0-beta.1 adds cross-session source evidence for Codex**
*1 comment · 1 👍 · Author: chilayt*
Memlayer v0.4.0-beta.1 ships an evidence workflow for Codex and stdio MCP clients. When a question spans multiple past conversations, Memlayer retrieves original source excerpts with references; the agent selects relevant evidence. Notable as a community-built memory/retrieval layer on top of Codex.
🔗 [Discussion #63534](https://github.com/openai/codex/discussions/63534)

**#65732 — Siftelo — Checking project handoffs against Git before resuming work**
*0 comments · 1 👍 · Author: MdAbdurRazzaq*
Siftelo is a free, open-source CLI that checks Markdown project handoffs against Git repository state to flag outdated information when switching between AI coding agents. Built in collaboration with Codex, it addresses the handoff fidelity problem in long-running projects.
🔗 [Discussion #65732](https://github.com/openai/codex/discussions/65732)

**#65702 — 2026 Codex year in numbers and charts**
*0 comments · 1 👍 · Author: 4thwithme*
A community analytics piece from showoffer.tech offering month-by-month Codex activity charts and year-over-year comparisons — useful community signal for adoption trends.
🔗 [Discussion #65702](https://github.com/openai/codex/discussions/65702)

---

## 6. Feature Request Trends

Aggregating signals from Issues and Discussions, the following feature directions are most actively requested by the community:

| Trend | Evidence | Priority |
|---|---|---|
| **Background event monitoring** (`monitor` tool) | Issue #29922 (26 comments, 12 👍) — event-driven Codex without polling | 🔴 High |
| **Windows stability & session hygiene** | Issues #62722, #62975, #35940, #34061 — session leaks, relaunch failures, permissions UI regressions | 🔴 High |
| **Per-thread search backend selection** | PR #65815 landed; user-facing exposure and documentation still needed | 🟡 Medium |
| **MCP one-shot approval recovery** | Issue #59686 — need retry/reconciliation path for unknown MCP outcomes | 🟡 Medium |
| **Cross-session memory & evidence** | Discussions #64655, #63534 — community-built tools for session interop and source referencing | 🟡 Medium |
| **Project/cloud workspace first-class grouping** | Issue #58364 — unified Cloud/Local project sidebar with icons and named grouping | 🟡 Medium |
| **Skills in slash menu** | Issue #63957 — show enabled local and project skills in the `/` autocomplete menu | 🟢 Emerging |
| **Usage transparency / billing breakdown** | Issue #62442 — missing model from usage dashboard hurts subscription trust | 🟢 Emerging |

---

## 7. Developer Pain Points

The most consistent frustrations expressed across the last 24 hours of issues, PRs, and discussions cluster around four themes:

1. **Windows sandbox and session lifecycle** — The `codex sandbox` command leaks Windows logon sessions (lsass growth), quick relaunch fails with "Connection for host ID local not found," and the permissions selector disappears after the first message. These are reliability regressions impacting daily workflow.

2. **Subagent resource consumption** — Disk usage from subagents is described as "insane" (#34061), and model context inheritance across subagent sessions can exhaust usage quotas far earlier than expected (#64133). Long-running multi-agent sessions lack adequate resource guardrails.

3. **Linux desktop parity gaps** — Sign-in failures due to workspace routing discovery timeouts on Ubuntu (#48894) indicate that the Linux desktop experience is lagging behind macOS/Windows in stability.

4. **Cross-session continuity and handoffs** — Community tools like Siftelo and DDK exist precisely because Codex lacks built-in mechanisms for reliable project handoffs, cross-session context sharing, and Git-aware state verification. Developers managing long-running projects or multi-agent workflows are cobbling together their own solutions.

---

*Digest generated from github.com/openai/codex public data · 2026-12-05*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>Let me analyze this GitHub data and create a structured digest for the Gemini CLI community.

Looking at the data:
1. **Latest Releases**: v0.73.0-nightly.20261205.g8ba1fdb29 was released
2. **Latest Issues**: 50 total issues, showing top 30 by comment count
3. **Latest Pull Requests**: 32 total PRs, showing top 20 by comment count

Let me structure this properly:

**1. Today's Highlights**
- New nightly release v0.73.0
- Docker refactoring for multi-stage Node 22 runtime
- Dependency updates across the workspace

**2. Releases**
- v0.73.0-nightly.20261205.g8ba1fdb29 with Docker refactor and dependency updates

**3. Hot Issues** - Pick 10 from the 30 shown
Key issues to highlight:
1. #22323 - Subagent recovery bug (P1, 14 comments)
2. #21409 - Generalist agent hangs (P1, 8 comments)
3. #21968 - Gemini doesn't use skills/sub-agents enough (P2, 7 comments)
4. #22745 - AST-aware file reads investigation (P2, 7 comments)
5. #22267 - Browser Agent ignores settings.json (P2, 5 comments)
6. #24246 - 400 error with > 128 tools (P2, 3 comments)
7. #22186 - get-shit-done output hook crash (P1, 3 comments)
8. #21983 - Browser subagent fails in wayland (P1, 4 comments)
9. #20079 - Symlink not recognized as agent (P2, 5 comments)


10. #19561 - Tactful Extraction for token-frugal reads (P3, 2 comments)

**4. Key PR Progress** - Pick 10 from the 20 shown
1. #29859 - Show executing subagent tool calls in task tree (CLOSED)
2. #30630 - Version bump to 0.73.0
3. #30629 - Tag superseded sandbox images
4. #30628 - npm dependencies bump (65 updates)
5. #30526 - Allow remote tarballs for npm 12
6. #30491 - Include tool_call_id in BeforeTool hook
7. #30489 - Normalize CRLF line endings for diffs
8. #30496 - Preserve history when checkpoint restore fails
9. #30490 - Pass config to getDisplayString in Footer
10. #30516 - Fix image paste on WSL2
11. #30535 - Support /skill-name in non-interactive mode
12. #30609 - Propagate non-ENOENT errors during session deletion
13. #30601 - Docker refactor for multi-stage build (CLOSED)

**5. Hot Discussions** - No discussion data provided, so I'll skip this section.

**6. Feature Request Trends**
Key themes emerging from the issue tracker and pull requests:
- AST-aware tools for file operations and codebase analysis
- Improved subagent resilience and tool call visibility
- Enhanced configuration and hook systems
- Platform-specific fixes for Windows and WSL environments

**7. Developer Pain Points**
The most pressing issues revolve around agent reliability, particularly subagent recovery after failures and generalist agent hangs. Configuration inconsistencies persist, with Browser Agent not respecting settings.json properly. Symlink handling for agent definitions needs improvement, and the codebase investigator's effectiveness remains limited. Token management continues to be a concern, alongside persistent tool limitations that trigger errors when exceeding 128 tools.
</think>


# Gemini CLI Community Digest — 2026-12-05

---

## 1. Today's Highlights

The **v0.73.0-nightly.20261205** release ships a major Docker refactor that ships a bundled CLI on a clean multi-stage Node 22 runtime, eliminating workspace tarballs and reducing container footprint. Meanwhile, the community is actively addressing critical agent reliability issues—including subagent recovery after MAX_TURNS and generalist agent hangs—while dependency maintenance continues with 65+ npm updates.

---

## 2. Releases

| Version | Summary |
|---------|---------|
| **v0.73.0-nightly.20261205.g8ba1fdb29** | Ships a 3-stage Dockerfile that bundles the self-contained esbuild artifact with prebuilt `@lydell/node-pty` native module instead of workspace tarballs. Also includes workspace dependency updates and sandbox runtime pins. [[#30630](https://github.com/google-gemini/gemini-cli/pull/30630)] [[#30601](https://github.com/google-gemini/gemini-cli/pull/30601)] |

---

## 3. Hot Issues

| # | Issue | Priority | Comments | Why It Matters |
|---|-------|----------|----------|----------------|
| #22323 | [Subagent recovery after MAX_TURNS reported as GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323) | P1 | 14 | The `codebase_investigator` subagent reports `status: "success"` and `Termination Reason: "GOAL"` even when it hit maximum turns before completing analysis. This masks failures and leads to silent data loss. |
| #21409 | [Generalist agent hangs](https://github.com/google-gemini/gemini-cli/issues/21409) | P1 | 8 | When Gemini CLI defers to the generalist agent, it hangs indefinitely—even for trivial operations like folder creation. Workaround exists but impacts usability. |
| #19873 | [Zero-Dependency OS Sandboxing & Post-Execution Intent Routing](https://github.com/google-gemini/gemini-cli/issues/19873) | P2 | 9 | Proposes leveraging Gemini 3's native bash affinity to reduce dependencies while improving security and UX through smarter OS sandboxing. |
| #21968 | [Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968) | P2 | 7 | Despite having custom skills (e.g., `gradle`, `git`), the model rarely invokes them autonomously, requiring explicit user instructions. |
| #22745 | [AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745) | P2 | 7 | Epic investigating whether AST-aware tools can reduce turn counts, token noise, and improve precision for method-bounded reads and codebase navigation. |
| #22267 | [Browser Agent ignores settings.json overrides](https://github.com/google-gemini/gemini-cli/issues/22267) | P2 | 5 | The Browser Agent completely ignores configuration overrides (e.g., `maxTurns`) from global or project-level `settings.json`. |
| #24246 | [400 error with > 128 tools](https://github.com/google-gemini/gemini-cli/issues/24246) | P2 | 3 | Gemini CLI throws a 400 error when more than ~128 tools are available, lacking smart tool scoping. |
| #22186 | [get-shit-done output hook causes crash](https://github.com/google-gemini/gemini-cli/issues/22186) | P1 | 3 | Crash occurs during final summary printing in the get-shit-done output hook, reproducible across sessions. |
| #21983 | [Browser subagent fails in Wayland](https://github.com/google-gemini/gemini-cli/issues/21983) | P1 | 4 | Browser subagent fails on Wayland environments with `Termination Reason: GOAL` despite incomplete execution. |
| #20079 | [Symlink agents not recognized](https://github.com/google-gemini/gemini-cli/issues/20079) | P2 | 5 | `~/.gemini/agents/filename.md` symlinks are not recognized as subagents, limiting flexibility for agent management. |

---

## 4. Key PR Progress

| # | PR | Status | Size | Summary |
|---|-----|--------|------|---------|
| #29859 | [Show executing subagent tool calls in task tree](https://github.com/google-gemini/gemini-cli/pull/29859) | ✅ Closed | S | Fixes subagent tool calls disappearing from the task tree during execution by retaining `executing` status for non-root scheduler updates. |
| #30601 | [Docker: ship bundled CLI on clean multi-stage Node 22 runtime](https://github.com/google-gemini/gemini-cli/pull/30601) | ✅ Closed | M | Refactors Dockerfile into 3 stages, shipping the esbuild bundle with prebuilt `node-pty` instead of full `node_modules`. |
| #30628 | [npm-dependencies bump: 65 updates](https://github.com/google-gemini/gemini-cli/pull/30628) | Open | XL | Major dependency refresh including `simple-git`, `@octokit/rest`, and `@vitest` packages. |
| #30516 | [Fix image paste on WSL2 (WSLg clipboard + BMP fallback)](https://github.com/google-gemini/gemini-cli/pull/30516) | Open | L | Fixes `Alt+V` image pasting failures on WSL2 Ubuntu by detecting WSLg via `/mnt/wslg` and adding BMP format fallback. **Seeking contributors.** |
| #30535 | [Support /skill-name in non-interactive mode](https://github.com/google-gemini/gemini-cli/pull/30535) | Open | L | Enables `/skill-name` activation in non-interactive mode with optional task arguments, completing the skill activation feature gap. **Seeking contributors.** |
| #30491 | [Include tool_call_id in BeforeTool and AfterTool hooks](https://github.com/google-gemini/gemini-cli/pull/30491) | Open | S | Adds `tool_call_id` to hook inputs, enabling reliable before/after event pairing instead of relying on arrival order. |
| #30489 | [Normalize CRLF line endings in write_file diffs](https://github.com/google-gemini/gemini-cli/pull/30489) | Open | M | Fixes diff computation on Windows by normalizing `\r\n` to `\n` while preserving raw content for line ending detection. |
| #30496 | [Preserve history when checkpoint restore fails](https://github.com/google-gemini/gemini-cli/pull/30496) | Open | M | Prevents CLI replay after checkpoint restoration failures, keeping current UI and model history intact. |
| #30609 | [Propagate non-ENOENT errors during session deletion](https://github.com/google-gemini/gemini-cli/pull/30609) | Open | M | Fixes silent failures when deleting sessions with `EACCES`/`EPERM` errors by properly propagating them. |
| #30594 | [Update workspace dependencies and sandbox runtime pins](https://github.com/google-gemini/gemini-cli/pull/30594) | ✅ Closed | M | Synchronizes `package-lock.json`, workspace overrides, and `NOTICES.txt` for consistency. |

---

## 5. Hot Discussions

*No discussion data provided in this data source.*

---

## 6. Feature Request Trends

The following themes emerge as the most-requested improvements across issues:

| Theme | Description | Key Issues |
|-------|-------------|------------|
| **AST-Aware Tooling** | Replace naive file reads and grep with AST-based analysis for surgical, token-efficient operations | #22745, #22746, #22747, #19561 |
| **Subagent Reliability** | Improve subagent recovery, invocation awareness, and trajectory visibility | #22323, #21968, #22598, #21763 |
| **Browser Agent Enhancements** | Add session takeover, lock recovery, and settings.json compliance | #22232, #22267, #21983 |
| **Skill & Subagent Discovery** | Enable symlink-based agents, local agent backgrounds, and settings.json discovery | #20079, #22741, #18285 |
| **Token Efficiency** | Reduce context bloat via "Tactful Extraction" and smarter tool scoping | #19561, #24246 |
| **OS & Platform Compatibility** | Improve WSL2, Wayland, and cross-platform clipboard/file handling | #30516, #21983 |

---

## 7. Developer Pain Points

The community's most recurring frustrations center on:

1. **Agent Reliability**: Subagent recovery misreporting (hitting MAX_TURNS but showing GOAL success), generalist agent hangs, and browser subagent failures on non-X11 platforms.

2. **Configuration Gaps**: The Browser Agent ignores `settings.json` overrides, and symlinked agent files aren't recognized—limiting customization.

3. **Tool Scope Management**: 400 errors when >128 tools are in scope, and the model creating temporary scripts in random directories instead of a designated workspace.

4. **Token Waste**: Large file reads "firehose" context (~36.6k baseline tokens/turn), with no surgical extraction for method-bounded reads.

5. **Build & Dependency Friction**: npm 12 remote tarball restrictions and CRLF line ending issues on Windows causing CI failures.

---

*Digest generated from [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) data dated 2026-12-05.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to generate a GitHub Copilot CLI community digest for 2026-12-05 based on the provided GitHub data. Let me analyze the data and structure it according to the requested format.

**Data Analysis:**

1. **Releases (last 24h):**
- v1.0.122-1: Added organization allow-all mode with sandbox enforcement, Browser Use 0.3.0 update
- v1.0.122-0: Added workspaceIndependent for MCP config, COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES setting
- v1.0.121: Added transparentBackground setting, HTTPS ZIP plugin installation, follow-up questions display

2. **Issues (45 total, showing 30):**
Key issues to highlight:
- #92: /ask mode request (9 comments, 10 👍) - HIGH
- #5440: Agent Plugins .instructions.md files ignored (7 comments, 2 👍)
- #5611: Microsoft Entra sign-in ignores keyboard input on OSX (6 comments)
- #5577: Remote CLI session switch hangs with memory leak (6 comments, 1 👍) - CLOSED
- #4683: PowerShell ConstrainedLanguage mode errors (5 comments)
- #3518: Unarchive/restore archived sessions (5 comments, 12 👍) - HIGH
- #4907: MCP reconnect notifications flood (5 comments) - CLOSED
- #2644: Shift+Arrow text selection support (5 comments, 3 👍)
- #4378: GHEC data residency MCP registry fails (3 comments)
- #5034: Hide verbose MCP notifications (3 comments) - CLOSED
- #4260: Desktop app ignores askUser: false (2 comments)
- #5531: Auto-collapse "Thought for..." blocks (2 comments)


- #3365: Session auto-rename broken (2 comments) - CLOSED
- #2129: Loop/Scheduled commands feature (2 comments, 1 👍) - CLOSED
- #4468: Extension-host processes not released (1 comment)
- #5549: Resume/suspend session tools (1 comment, 1 👍)
- #5675: Auto-compaction thrashing (1 comment)
- #5629: /model and /mcp changes across /clear (1 comment)
- #5658: OTel provenance for plugins (1 comment)
- #5659: OTel MCP server transport info (1 comment)

I'm tracking the remaining issues, focusing on those with minimal engagement but potentially significant technical implications. The auto-compaction thrashing and session management challenges appear to be nuanced problems that might require deeper investigation. The OpenTelemetry (OTel) related issues suggest ongoing refinements in telemetry and plugin management processes.

The pull requests list is notably sparse, with only one recent PR addressing dependency updates. This indicates a period of relative stability in the project's dependency management and build infrastructure.

Key focus areas emerging include session management complexity, Model Context Protocol (MCP) integration challenges, terminal rendering nuances, and authentication intricacies across different platforms.

Enterprise environments, particularly Windows, are experiencing specific constraints around PowerShell configurations. Cross-session context preservation and memory management remain persistent technical challenges. Plugin and observability configurations are also receiving targeted attention for enhanced system reliability.
</think>


# GitHub Copilot CLI Community Digest

## 2026-12-05

---

## Today's Highlights

The Copilot CLI team shipped three releases in the past 24 hours, headlined by **v1.0.122-1** which introduces a new organization-level allow-all mode with mandatory sandbox enforcement and a major **Browser Use 0.3.0** upgrade with improved iframe and screenshot handling. Community engagement remains high with 45 active issues, while a critical session management issue (#5577) regarding remote CLI hangs with memory leaks has been closed after investigation.

---

## Releases

### v1.0.122-1 (2026-12-04)
**Added:**
- Organizations can now enable an allow-all mode exclusively with mandatory sandbox enforcement, while external tools remain separately authorized

**Improved:**
- Browser Use updated to 0.3.0 with browser profile names included in prompts, more reliable iframe and screenshot handling, and fixed back/forward navigation issues

### v1.0.122-0 (2026-12-04)
**Added:**
- New `workspaceIndependent: true` flag in MCP configuration to make tools from eligible local MCP servers available faster across workspaces
- `COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES` environment variable to enable size-based rollover for local OpenTelemetry exports (archives are never auto-deleted)

### v1.0.121 (2026-12-04)
**Added:**
- `transparentBackground` setting in `/settings` to preserve terminal background and transparency when using the GitHub theme
- Ability to install marketplace plugins from HTTPS ZIP archives with optional SHA-256 verification
- Display of follow-up questions that previously failed to appear

---

## Hot Issues

### 1. [/ask mode for question-only interactions](https://github.com/github/copilot-cli/issues/92)
**Author:** jcubic | **Comments:** 9 | **👍:** 10

Users request a `/ask` command that queries the LLM without triggering code edits or terminal commands. Currently, Copilot always operates in Agent mode, making it difficult to get answers without side effects. This is the highest-engagement open feature request.

### 2. [Agent Plugins 1.0 `.instructions.md` and `applyTo` frontmatter silently ignored](https://github.com/github/copilot-cli/issues/5440)
**Author:** jdeboscker | **Comments:** 7 | **👍:** 2

When packaging plugins using the Agent Plugins 1.0.0 format, Copilot CLI silently ignores `.instructions.md` files and `applyTo` frontmatter in `com.github.copilot/rules/`. This breaks plugin-based rule enforcement for custom workflows.

### 3. [Microsoft Entra sign-in window ignores keyboard input on macOS](https://github.com/github/copilot-cli/issues/5611)
**Author:** rmarable-inventivapharma | **Comments:** 6 | **👍:** 0

A critical auth bug affecting macOS users: the Microsoft "Sign in" window opened via `/login` with Entra organization auth does not accept keyboard input or paste commands. Users cannot type credentials, severely impacting enterprise authentication flows.

### 4. [Remote CLI session switch hangs with memory leak and auth log storm](https://github.com/github/copilot-cli/issues/5577)
**Author:** haroldrandom | **Comments:** 6 | **👍:** 1 | **Status:** CLOSED

Switching from local CLI to a remote Copilot CLI session on another machine caused unresponsiveness, continued memory growth until the local machine became unusable, and generated excessive auth-change logs. **This issue has been closed** — likely addressed in recent releases.

### 5. [PowerShell ConstrainedLanguage mode emits spurious errors](https://github.com/github/copilot-cli/issues/4683)
**Author:** Lerri-Cofannos | **Comments:** 5 | **👍:** 1

On Windows machines with AppLocker or WDAC-enforced PowerShell ConstrainedLanguage mode (common in enterprise environments), every shell command emits `$host.SetShouldExit()` errors. This creates noisy output that degrades the developer experience in managed enterprise settings.

### 6. [Ability to unarchive/restore archived project sessions](https://github.com/github/copilot-cli/issues/3518)
**Author:** tjegbejimba | **Comments:** 5 | **👍:** 12

Users need a way to recover accidentally archived long-running sessions that served as orchestrators with accumulated context and spawned child sessions. The lack of an unarchive feature creates significant workflow disruption and potential data loss.

### 7. [MCP reconnect notifications flood conversation history](https://github.com/github/copilot-cli/issues/4907)
**Author:** grantborthwick | **Comments:** 5 | **👍:** 0 | **Status:** CLOSED

Long-running sessions repeatedly appended MCP lifecycle messages to conversations, including "is taking longer than expected to connect" and "connected" notifications. Returning after idle periods required scrolling through excessive noise. **Now closed** — the `mcp.showStatusNotifications` setting was added.

### 8. [Shift+Arrow and Ctrl+A text selection not supported in prompt input](https://github.com/github/copilot-cli/issues/2644)
**Author:** mu88 | **Comments:** 5 | **👍:** 3

The Copilot CLI input line lacks standard GUI-style text selection shortcuts. Shift+Arrow keys are ignored or move the cursor instead of selecting text. This is a basic usability gap compared to standard terminal emulators.

### 9. [Cloud agent MCP registry policy fetch fails on GHEC data residency](https://github.com/github/copilot-cli/issues/4378)
**Author:** CynthiaLuijkx | **Comments:** 3 | **👍:** 0

On GitHub Enterprise Cloud with data residency enabled, user-configured MCP servers are silently dropped from cloud agent sessions. Only platform defaults (`github-mcp-server`, `playwright`) reach the model, breaking enterprise MCP integrations.

### 10. [Extension-host processes never released with `--server --stdio` on Windows](https://github.com/github/copilot-cli/issues/4468)
**Author:** bghgary | **Comments:** 1 | **👍:** 0

When `copilot.exe` runs as a long-lived server (how the Windows desktop app hosts it), each session spawns four extension-host child processes that are never terminated when the session ends. These accumulate at 4 per session, causing resource leaks.

---

## Key PR Progress

| PR | Author | Description | Status |
|----|--------|-------------|--------|
| [#5680](https://github.com/github/copilot-cli/pull/5680) | dependabot[bot] | Bumps debian base image from `a72b443` to `8aa5a7b` in `/container` | CLOSED |

*Note: Only one PR was updated in the last 24 hours. The PR focused on Docker dependency maintenance.*

---

## Feature Request Trends

Analysis of open issues reveals these dominant feature directions:

### 1. **Session Management Enhancements**
The community strongly wants:
- Unarchive/restore capability for accidentally archived sessions (#3518, 12 👍)
- Resume/suspend session tools (#5549)
- Keep `/model` and `/mcp` changes across `/clear` (#5629)
- Restore sessions from git worktrees (#5683)

### 2. **MCP (Model Context Protocol) Improvements**
- Workspace-independent MCP server availability (#5440 fix in v1.0.122-0)
- OTel provenance tracking for plugins, hooks, and MCP configs (#5658, #5659)
- MCP server transport details in telemetry (#5659)
- Suppress verbose MCP notifications (addressed with new setting)

### 3. **Terminal & UI Experience**
- Auto-collapse "Thought for..." blocks after reasoning completes (#5531)
- Transparent background terminal support (shipped in v1.0.121)
- Standard text selection shortcuts in prompt input (#2644)
- Clearer single-select vs. multi-select field distinction (#5087)

### 4. **Enterprise & Security**
- PowerShell ConstrainedLanguage mode compatibility (#4683, #5679)
- Azure BYOK provider improvements (#5677)
- GHEC data residency MCP registry support (#4378)

### 5. **Agent Capabilities**
- `/ask` mode for non-editing question interactions (#92)
- Loop/scheduled commands for long-running monitoring (#2129)
- OTel token accounting that includes subagent usage (#5650)

---

## Developer Pain Points

### 🔴 Critical Issues

1. **macOS Microsoft Entra Authentication Broken (#5611)**
   - Enterprise users cannot authenticate via their organization
   - Keyboard input and paste completely non-functional in sign-in window

2. **Windows Desktop App Resource Leak (#4468)**
   - Extension-host processes accumulate indefinitely
   - Each session spawns 4 orphaned processes

3. **PowerShell ConstrainedLanguage Mode Errors (#4683, #5679)**
   - Every command fails with `$host.SetShouldExit()` errors
   - Affects all enterprise Windows environments with AppLocker/WDAC

### 🟡 Recurring Frustrations

4. **Session Loss Risk (#3518)**
   - No unarchive capability for accidentally archived sessions
   - Long-running orchestrator sessions with accumulated context are lost

5. **MCP Configuration Complexity (#5440, #4378)**
   - Plugin rules silently ignored
   - Cloud agent drops user MCP servers on GHEC with data residency

6. **Memory & Performance Issues (#5577, #5675)**
   - Remote session switches cause memory leaks
   - Auto-compaction thrashes with large static context

7. **Context Preservation Across Commands (#5629)**
   - `/model` and `/mcp` changes lost after `/clear`
   - No way to set session-scoped preferences without affecting global settings

8. **Plugin Installation UX (#5680)**
   - HTTPS ZIP plugin installation is new but lacks streamlined workflow
   - SHA-256 verification is optional, creating security inconsistency

---

**End of Digest** | Generated 2026-12-05 | Data source: [github.com/github/copilot-cli](https://github.com/github/copilot-cli)

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to generate a community digest for OpenCode based on the provided GitHub data. Let me analyze the data and create a structured digest following the specified format.

Let me go through the data:

1. **Latest Releases**: v2.4.5 was released with MCP server improvements
2. **Latest Issues**: 50 items total, showing top 30 by comment count
3. **Latest Pull Requests**: 50 items total, showing top 20 by comment count

I need to create:
1. Today's Highlights
2. Releases
3. Hot Issues (10)
4. Key PR Progress (10)
5. Hot Discussions (if any - none provided)
6. Feature Request Trends
7. Developer Pain Points

Let me identify the most important items:

**Hot Issues (by comment count/importance):**
1. #59387 - Free tier issues (440 comments) - very important, many users affected
2. #51209 - Expose V2 TUI composer to plugins (16 comments)
3. #27110 - Setting to limit max parallel subagents (15 comments)
4. #55699 - Session scroll position lost (11 comments)
5. #51868 - Chinese locale translation errors (8 comments)
6. #53914 - ACP streaming issues (8 comments)
7. #68312 - Clipboard paste on prompt revert (6 comments)
8. #7990 - Mobile web experience (6 comments)
9. #48991 - Configurable model fallback (6 comments)
10. #68237 - Caps Lock keyboard shortcut bug (5 comments)

**Key PRs:**
1. #67100 - Windows storage writes, JSONL interop, ConPTY startup
2. #68422 - Suppress ripgrep permission errors
3. #68421 - Stringify request queue stall logs
4. #67537 - Keep guarded plugins on package reuse


5. #67535 - Show every file in multi-file edit permission
6. #67156 - Drop NUL bytes before provider request
7. #68420 - Serialize request queue stall snapshot
8. #65846 - Scope plugin event streams
9. #65828 - Explain MCP server lifecycle
10. #66039 - Windows taskbar progress setting
11. #68413 - Show OpenCode Go usage
12. #68410 - Infer scheme for bare --server host
13. #66752 - Follow config symlink at runtime
14. #68416 - Unmount off-screen transcript rows
15. #68415 - Experimental cap on parallel subagents
16. #68414 - Validate branches with git rules
17. #68374 - Add Tear restart models for durable Code Mode

These changes cover UI/UX improvements, core functionality fixes, and new experimental features. Now I'll compile this into a structured digest format.
</think>


# OpenCode Community Digest — 2026-12-05

---

## 1. Today's Highlights

The v2.4.5 release brings critical resilience improvements to MCP server handling, ensuring tools remain available during connection drops. The community is actively addressing Windows-specific issues, with 5 new PRs focused on desktop fixes including permission error suppression, request queue logging, and branch validation. Free tier problems continue to dominate discussion with 440+ comments, prompting ongoing investigation into usage limits and reset behaviors.

---

## 2. Releases

### v2.4.5
**MCP Servers Survive Dropped Connections**

When an MCP server disconnects, its tools now stay available and reconnect automatically on the next call. New sessions initialize with each server's saved tool list rather than waiting for connection completion.

- **PR:** [#67926](https://github.com/anomalyco/opencode/pull/67926)

---

## 3. Hot Issues

### 1. [Free tier problems remain unresolved](https://github.com/anomalyco/opencode/issues/59387)
**440 comments** | Author: neriousy

The primary tracking issue for free tier failures reports persistent problems: "Free usage exceeded" messages, reset timers that never trigger, and desktop version errors. Despite high engagement (32 👍), the issue remains open with active investigation ongoing.

### 2. [V2 TUI composer inaccessible to plugins](https://github.com/anomalyco/opencode/issues/51209)
**16 comments** | Author: luxass | 👍 9

V1 plugins could append text to the TUI composer via `client.tui.appendPrompt()`, but V2 lacks equivalent API exposure. Plugin developers cannot extend composer functionality without internal access.

### 3. [No control over parallel subagent count](https://github.com/anomalyco/opencode/issues/27110)
**15 comments** | Author: Kangaroux | 👍 45

Local model users face context/memory constraints when parallel subagents spawn unbounded. The most-upvoted feature request requests a configurable limit to prevent resource exhaustion.

### 4. [Session scroll position lost on switch](https://github.com/anomalyco/opencode/issues/55699)
**11 comments** | Author: renzhizhang2003 | 👍 8

Windows users report that switching between sessions and returning drops the timeline to the bottom instead of restoring the previous scroll position. Affects workflow continuity in long conversations.

### 5. [Chinese locale contains machine-translation errors](https://github.com/anomalyco/opencode/issues/51868)
**8 comments** | Author: CHIMO23333

93 of 1,828 English catalog keys lack Chinese translations, causing English fallback. Additionally, entries like 壳牌, 出口, and 个贝壳 appear to be direct machine translations requiring human review.

### 6. [ACP streaming terminates prematurely](https://github.com/anomalyco/opencode/issues/53914)
**8 comments** | Author: danyel117

Registered long-running commands submit multiple execution cycles, but ACP ends streaming before cycles complete. The protocol should continue until the command fully returns.

### 7. [Revert prompt pastes clipboard contents](https://github.com/anomalyco/opencode/issues/68312)
**6 comments** | Author: otto9due

Clicking "revert" on a prompt triggers automatic clipboard paste—sometimes multiple times—rather than restoring the previous prompt state. Security and UX concern.

### 8. [Mobile web experience degraded](https://github.com/anomalyco/opencode/issues/7990)
**6 comments** | Author: Indosaram | 👍 1

Horizontal scroll layout, bottom gaps after refresh, and scroll-to-top behavior on project open create poor mobile UX. Issue spans web platform.

### 9. [Configurable model fallback on errors](https://github.com/anomalyco/opencode/issues/48991)
**6 comments** | Author: AndyS77 | 👍 4

Users request automatic fallback to alternative models on transient errors or timeouts. Supersedes earlier proposals and incorporates lessons from previous implementation attempts.

### 10. [Caps Lock triggers Ctrl+Shift shortcuts](https://github.com/anomalyco/opencode/issues/68237)
**5 comments** | Author: zovdev

In the web UI, enabling Caps Lock causes `Ctrl+<key>` to fire `Ctrl+Shift+<key>` shortcuts (e.g., Ctrl+A toggles auto-accept permissions). Keyboard input handling bug on Windows.

---

## 4. Key PR Progress

| PR | Description | Status |
|----|-------------|--------|
| [#68415](https://github.com/anomalyco/opencode/pull/68415) | **Experimental cap on parallel subagents** — Adds `experimental.subagent_concurrency` setting to limit concurrent subagent count, addressing high-demand feature #27110 | Open |
| [#68414](https://github.com/anomalyco/opencode/pull/68414) | **Validate branches with git check-ref-format** — `validateBranch` now mirrors `git check-ref-format` rules, rejecting invalid names like `topic/`, `topic.`, `topic//child`, `topic.lock` | Open |
| [#68422](https://github.com/anomalyco/opencode/pull/68422) | **Suppress ripgrep glob/find permission errors** — Suppresses Windows `Access is denied` errors when scanning protected directories | Open |
| [#68421](https://github.com/anomalyco/opencode/pull/68421) | **Stringify request queue stall logs** — Fixes `[object Object]` in desktop logs by properly serializing stall snapshots | Open |
| [#68416](https://github.com/anomalyco/opencode/pull/68416) | **Unmount off-screen transcript rows** — Optimizes transcript rendering by unmounting rows outside viewport on resize | Open |
| [#68412](https://github.com/anomalyco/opencode/pull/68412) | **List Close terminal in command palette** — Makes `terminal.close` accessible from the command palette (was hidden) | Open |
| [#68410](https://github.com/anomalyco/opencode/pull/68410) | **Infer scheme for bare `--server` host** — Fixes misleading "Could not reach server" error when using `opencode --server example.com` without scheme | Open |
| [#68413](https://github.com/anomalyco/opencode/pull/68413) | **Show OpenCode Go usage in Settings** — Adds `/usage` display behind `go_usage` dev flag for local/dev builds | Open |
| [#66039](https://github.com/anomalyco/opencode/pull/66039) | **Windows taskbar progress setting** — Adds General setting to disable taskbar progress indicator (defaults to on) | Open |
| [#67100](https://github.com/anomalyco/opencode/pull/67100) | **Stabilize Windows storage writes, JSONL interop, ConPTY** — Contributor PR fixing multiple Windows-specific issues | Open |

---

## 5. Feature Request Trends

Analysis of recent issues and PRs reveals these recurring themes:

| Theme | Frequency | Notable Issues |
|-------|-----------|----------------|
| **Concurrency control** | High | Parallel subagent limits, session resource management |
| **Localization** | Medium | Chinese translations, locale completeness, RTL support |
| **Platform parity** | Medium | Windows/SSH/mobile inconsistencies, keyboard handling |
| **Plugin/MCP extensibility** | Medium | TUI composer access, tool visibility in web UI |
| **Resilience & fallbacks** | Medium | Model fallback on errors, connection recovery |
| **UI/UX polish** | Medium | Scroll persistence, terminal controls, markdown rendering |

---

## 6. Developer Pain Points

1. **Free tier unpredictability**: Users report usage limits triggering incorrectly and resets failing to occur, causing unexpected interruptions in development workflows.

2. **Windows platform gaps**: Multiple issues—ConPTY startup, permission errors on system directories, request queue logging, branch validation—indicate ongoing Windows-specific technical debt.

3. **MCP tool transparency**: Plugin and MCP tool calls cannot be expanded in the web UI, hiding input/output and making debugging difficult.

4. **Scroll position amnesia**: Session switching loses reading position, forcing developers to manually re-navigate long conversation histories.

5. **Clipboard interference**: Prompt revert actions unexpectedly paste clipboard contents, creating potential data leakage and workflow disruption.

6. **SSH rendering degradation**: TUI becomes unreadable over certain SSH connections (macOS→Linux), affecting remote development workflows.

---

*Generated: 2026-12-05 | Data source: github.com/anomalyco/opencode*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to generate a Pi community digest for 2026-12-05 based on GitHub data provided. Let me analyze the data and create a structured digest following the requested format.

Let me go through the data:

**Latest Releases (last 24h)**: None

**Latest Issues (updated in last 24h)**: 46 items total, showing top 30 by comment count

Key issues to highlight:
1. #7547 - Windows usage questions (101 comments) - very active, about running Pi on Windows
2. #10956 - cacheWarming "idle" stops silently (20 comments) - important bug
3. #8829 - wrapUIPromptContext copying bug (8 comments) - bug with class instances
4. #9815 - Mistral API Retry-After header bug (8 comments) - CLOSED
5. #11273 - Cannot copy from pi in devcontainer (7 comments) - CLOSED
6. #10386 - Durable: host coding-agent extensions (7 comments)
7. #9129 - Windows bash timeout orphan processes (6 comments)
8. #10015 - bash truncation notice bug (5 comments)
9. #10740 - schemaToType incorrect with JSON Schema draft 2020-12 (4 comments)
10. #12306 - pi-durable hold restored work (3 comments)
11. #12733 - Periodic typing stalls in Herdr (3 comments) - CLOSED
12. #12815 - durable retry classifier bug (3 comments) - CLOSED
13. #12713 - MCP server changes lost on re-register (2 comments)
14. #12835 - undici pinned to 8.12.4 security issue (2 comments) - CLOSED
15. #12834 - same undici issue (2 comments) - CLOSED


16. #11217 - Windows zoom with Ctrl+Scroll (2 comments) - CLOSED
17. #12807 - registerProvider triggers full refresh (2 comments)
18. #12832 - TUI paste marker bug (2 comments) - CLOSED
19. #12828 - StoreStorage.open fails (2 comments) - CLOSED
20. #12826 - pi auth check invalid_state (2 comments) - CLOSED
21. #12208 - JSON mode exit code bug (2 comments)
22. #12823 - SDK example request (2 comments) - CLOSED
23. #12746 - Bedrock adapter ignores options.fetch (2 comments) - CLOSED
24. #12749 - MCP stdio servers not reaped on Windows (2 comments)
25. #12748 - ModelRuntime per-request hook (2 comments) - CLOSED
26. #12747 - llama.cpp extension export (2 comments) - CLOSED
27. #12741 - npm run check fails (2 comments) - CLOSED
28. #12745 - ModelRuntime accept models config in memory (2 comments) - CLOSED
29. #12739 - Invalid JSON in keybindings.json (2 comments) - CLOSED
30. #12816 - Desktop version white screen (2 comments) - CLOSED

Recent PR activity shows multiple fixes across coding-agent and chord modules. The coding-agent team addressed a regression in emitBoundary, while chord resolved process lock issues on macOS and BSD systems. Additional fixes target tsconfig mapping in examples, keybindings parsing warnings, and project autoload configuration. There's also a pending review on a coding-agent PR for session length optimization.

Ongoing work includes Google AI Ultra plan integration, managed settings for administrators, and a new feature for restoring Pi from backups. The codemode team is addressing a $ref handling bug, while the ai module rejected custom fetch in the Bedrock adapter. A fresh discussion (#12829) highlights Pi's year-end metrics for 2026.
</think>


# Pi Community Digest

**Date:** 2026-12-05
**Source:** github.com/earendil-works/pi

---

## Today's Highlights

The community shows strong engagement with Windows compatibility being a central theme—Issue #7547 has accumulated 101 comments discussing Windows usage patterns and challenges. A notable security concern emerged with two duplicate issues (#12834, #12835) reporting that `undici` is pinned to version 8.12.4 with 13 unfixed advisories, both now closed. The development team merged several quick fixes addressing type-checking failures, configuration parsing warnings, and Bedrock adapter fetch handling.

---

## Releases

No new releases in the last 24 hours.

---

## Hot Issues

| # | Title | Comments | Status | Why It Matters |
|---|-------|----------|--------|----------------|
| [#7547](https://github.com/earendil-works/pi/issues/7547) | [Windows] How do you use Pi on windows? | 101 | OPEN | Most-active issue; community seeking clarity on Windows support matrix and where to focus development effort |
| [#10956](https://github.com/earendil-works/pi/issues/10956) | cacheWarming "idle" stops silently | 20 | OPEN | Critical idle warm functionality broken when extensions handle `turn_end` with custom/compaction messages; 507 affected events logged |
| [#8829](https://github.com/earendil-works/pi/issues/8829) | wrapUIPromptContext loses ui prototype methods | 8 | OPEN | Spread operator breaks class-instance UIs; affects SDK extensibility for non-plain-object UI implementations |
| [#9129](https://github.com/earendil-works/pi/issues/9129) | Windows bash timeout leaves orphaned processes | 6 | OPEN | `taskkill` on MSYS2 bash fails to terminate pipeline stages; creates resource leaks on Windows CI/CD |
| [#10015](https://github.com/earendil-works/pi/issues/10015) | bash truncation notice reports 0B for >50KB lines | 5 | OPEN | Incorrect truncation reporting for large output lines ending in newlines; affects debugging and output validation |
| [#10740](https://github.com/earendil-works/pi/issues/10740) | schemaToType incorrect with prefixItems/items | 4 | OPEN | JSON Schema draft 2020-12 tuple handling produces `Array<never>` incorrectly; breaks MCP tool type generation |
| [#10386](https://github.com/earendil-works/pi/issues/10386) | Durable: host coding-agent extensions | 4 | OPEN | Feature request for AgentSession-backed Durable runtime or ExtensionAPI hook parity; enables deeper IDE integration |
| [#12713](https://github.com/earendil-works/pi/issues/12713) | MCP server changes lost on extension re-register | 2 | OPEN | User-disabled MCP servers re-enable when extensions re-register (e.g., OAuth token rotation); poor UX for configuration |
| [#12749](https://github.com/earendil-works/pi/issues/12749) | MCP stdio servers never reaped on Windows | 2 | OPEN | Force-closing pi host leaves MCP servers running; `close()` never fires and `killProcessTree` insufficient on Windows |
| [#12208](https://github.com/earendil-works/pi/issues/12208) | JSON mode exits 0 on agent error | 2 | OPEN | Inconsistent exit codes between text and JSON modes; JSON mode should return non-zero on `error` stopReason |

---

## Key PR Progress

| # | Title | Author | Status | Summary |
|---|-------|--------|--------|---------|
| [#12837](https://github.com/earendil-works/pi/pull/12837) | fix(coding-agent): cut per-turn work that grows with session length | autopeasant | OPEN | Optimizes `emitBoundary()` to avoid duplicate `SessionManager` creation; addresses O(n) growth on long sessions |
| [#12831](https://github.com/earendil-works/pi/pull/12831) | feat(coding-agent): add managed settings for administrators | metrue | OPEN | System-wide settings via `/Library/Application Support/pi/settings.json` and MDM plist; admins can enforce configurations |
| [#12825](https://github.com/earendil-works/pi/pull/12825) | feat(p4): restore Pi from backup through onboarding | cristinaponcela | OPEN | Enables fresh Pi installation to restore from backup during first-run wizard |
| [#12814](https://github.com/earendil-works/pi/pull/12814) | fix(codemode): preserve sibling properties beside $ref | igrigorik | OPEN | Fixes silent field hiding in TypeScript declarations for MCP tools under JSON Schema draft 2020-12 |
| [#12635](https://github.com/earendil-works/pi/pull/12635) | fix(chord,p3): process locks on macOS/BSDs are kernel locks | christianklotz | OPEN | Migrates socket-file locks to `flock()`; prevents stale lock files after signal termination |
| [#12614](https://github.com/earendil-works/pi/pull/12614) | Google AI Ultra plan | davidbrai | OPEN | Adds support for Google AI Ultra pricing tier |
| [#12822](https://github.com/earendil-works/pi/pull/12822) | fix(ai): reject custom fetch in Bedrock adapter | robopipi[bot] | CLOSED | Properly errors when `StreamOptions.fetch` is passed to Bedrock adapter instead of silently ignoring |
| [#12819](https://github.com/earendil-works/pi/pull/12819) | fix(coding-agent): map pi-mcp/config-schema in examples tsconfig | robopipi[bot] | CLOSED | Fixes `npm run check` failure by adding missing path mapping to examples tsconfig |
| [#12818](https://github.com/earendil-works/pi/pull/12818) | fix(coding-agent): warn when keybindings.json cannot be parsed | robopipi[bot] | CLOSED | Adds startup warning for malformed `keybindings.json` (previously silent failure); aligns with `settings.json` behavior |
| [#12817](https://github.com/earendil-works/pi/pull/12817) | fix(coding-agent): don't install autoload:false deltas over global packages | robopipi[bot] | CLOSED | Prevents duplicate package installation when project declares `autoload: false` matching global package |

---

## Hot Discussions

### Show and Tell

| # | Title | Comments | Key Takeaway |
|---|-------|----------|--------------|
| [#12829](https://github.com/earendil-works/pi/discussions/12829) | 2026 Pi year in numbers and charts | 0 | External analytics firm (showoffer.tech) shares monthly and year-over-year Pi usage statistics as a new-year thank-you to the community |

---

## Feature Request Trends

Analysis of open issues and PRs reveals these dominant feature directions:

1. **Windows First-Class Support** — Multiple issues highlight Windows-specific bugs (bash timeout orphans, MCP stdio reaping, zoom controls, process termination). The community is actively mapping the Windows usage landscape to prioritize fixes.

2. **Durable/Agent Runtime Extensions** — Strong interest in hosting coding-agent extensions within pi-durable (#10386), holding restored work (#12306), and granular retry control (#12815).

3. **Security Patching** — The undici pinning issue (#12834/#12835) underscores need for faster dependency update cycles and automated CVE scanning.

4. **Provider/Model Runtime Flexibility** — Requests for per-request hooks (#12748), in-memory models config (#12745), managed settings (#12831), and better bare model ID handling (#12826).

5. **JSON Schema 2020-12 Completeness** — codemode's `schemaToType` and sibling property handling (#10740, #12814) need alignment with latest draft spec for accurate MCP tool generation.

6. **Configuration Robustness** — Silent failures in JSON parsing (keybindings.json, models.json) being addressed; requests for clearer error messaging and validation.

---

## Developer Pain Points

1. **Silent Failures** — Configuration files with invalid JSON (keybindings.json, models.json) fail silently, leaving developers confused about why settings don't apply.

2. **Windows Process Management** — Bash timeouts and MCP servers don't terminate properly on Windows; `killProcessTree` insufficient for MSYS2 pipeline stages.

3. **Extension Lifecycle Bugs** — MCP server user preferences reset on re-registration (#12713); cache warming stops working with extension involvement (#10956).

4. **Memory/Performance on Long Sessions** — `emitBoundary()` work grows linearly with session length (#12837); the community is tracking down cumulative overhead.

5. **Dependency Security Lag** — Exact pins like `undici@8.12.4` miss 13 fixed advisories; fresh installs resolve vulnerable versions.

6. **Cross-Platform Lock Behavior** — Socket-file locks on macOS/BSD leave stale files after crashes; being migrated to kernel-level `flock()`.

7. **Schema Generation Accuracy** — JSON Schema draft 2020-12 tuple types and combinator handling produce incorrect TypeScript types, breaking MCP tool calls.

---

*Digest generated from GitHub data for 2026-12-05. For real-time updates, visit [earendil-works/pi](https://github.com/earendil-works/pi).*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>Let me analyze this GitHub data for the Qwen Code repository and create a structured digest for 2026-12-05.

Let me organize the key information:

**Releases:**
- v0.29.4-nightly.20261204.dc0f3308 - with docs and managed-agent fixes

**Top Issues (by comment count):**
1. #14724 (546 comments) - Main CI failed: Managed Agent gate
2. #18342 (229 comments) - Main CI failed: E2E Tests
3. #18258 (169 comments) - Managed Agent gate failures
4. #18264 (84 comments) - Qwen Code CI failure
5. #16672 (57 comments) - Managed Agent gate failures
6. #18269 (48 comments) - HostedHookCancelFaultGatesIT failure
7. #14104 (22 comments) - SDK Java failures
8. #18781 (20 comments) - SessionRecoveryInitialStateTest failure
9. #16091 (20 comments) - bun-pty test failure
10. #18352 (19 comments) - JdbcRuntimeBrokerMySqlIT failure

**P1/P2 Issues:**
- #13113 (P1) - Session becomes unopenable due to 256 MiB limit
- #18489 (P1) - v0.28.7 worktree retention freezes event loop
- #19192 (P1) - WebShell marks shell tool as failed
- #19131 (P1) - pull_request_target workflow fails
- #18724 (P2) - PR #15924 review request
- #19175 (P2) - Managed external Workspace Skill missing endpoint
- #18776 (P3) - Agent Collaboration feature request
- #16332 (P3) - OCI Generative AI provider request


- #19159 - Lint & Static follow-ups from #18991

I'm examining the recent pull requests, focusing on their primary objectives and technical implications. The PRs span multiple areas of improvement, including test stabilization, CI performance, documentation, and feature enhancements. Each PR targets specific technical challenges and represents potential improvements to the Qwen Code project's infrastructure and functionality.

The critical performance and UI issues demand immediate attention. Event loop freezing, workflow failures, and WebShell's shell tool marking problems require swift resolution. The session unopenability due to 256 MiB limitations presents a significant architectural constraint that needs careful engineering approach.

The CI failures across Managed Agent and E2E tests suggest systemic reliability challenges. These widespread test failures could indicate underlying integration or dependency management problems that might compromise the project's overall stability and developer experience.

Feature requests like Oracle Cloud Infrastructure integration and multi-agent collaboration demonstrate expanding user requirements. The ongoing lint and static follow-up work (#19159) indicates a commitment to maintaining code quality and consistent development standards.

Notable documentation and enhancement PRs are progressing through code review, targeting web-shell interactions, markdown handling, and build process refinements. These incremental improvements contribute to the project's technical depth and developer usability.

The latest nightly release introduces targeted fixes in documentation and managed agent components, suggesting continued iterative development and responsiveness to community feedback.
</think>


# Qwen Code Community Digest

**Date:** 2026-12-05  
**Repository:** github.com/QwenLM/qwen-code

---

## Today's Highlights

The Qwen Code project is experiencing elevated CI instability, with the Managed Agent gate repeatedly failing across dozens of test scenarios—particularly around fault tolerance, session recovery, and MySQL integrations. A critical P1 issue (#13113) surfaced: sessions exceeding 256 MiB transcript files become permanently unopenable due to a hardcoded index limit. The community is actively shipping performance improvements for CI linting and worktree retention, with the latest nightly release (v0.29.4-nightly.20261204) landing documentation and managed-agent fixes.

---

## Releases

### v0.29.4-nightly.20261204.dc0f3308
**Release Notes:** This nightly build incorporates a documentation update marking the Rust session scanner design as implemented (PR #19117) and a fix to the managed-agent activation flow. These changes improve the onboarding experience for new contributors and resolve an edge case where certain activation scenarios were silently skipped.

**Commit:** `dc0f3308`  
**Notable Changes:**
- **docs(design):** Rust session scanner design officially marked as implemented by @wenshao
- **fix(managed-agent):** Resolved activation skip behavior in edge-case scenarios

---

## Hot Issues

### 1. #14724 — Main CI failed: Managed Agent gate — no test identified (546 comments)
**Status:** CLOSED | **Priority:** — | **Author:** qwen-code-dev-bot  
**Link:** https://github.com/QwenLM/qwen-code/issues/14724

The highest-traffic issue tracks a recurring CI failure pattern where the Managed Agent gate fails without identifying a specific test. Community members have documented multiple failure markers and are working with maintainers to improve test identification in the gate pipeline.

### 2. #18342 — Main CI failed: E2E Tests — no test identified (229 comments)
**Status:** CLOSED | **Scope:** CI/CD | **Author:** github-actions[bot]  
**Link:** https://github.com/QwenLM/qwen-code/issues/18342

This automated issue reports End-to-End test failures with provisional resolution—main advanced past the failing head while the report was being prepared. The failure highlights ongoing CI reliability challenges.

### 3. #18258 — Managed Agent gate failures (169 comments)
**Status:** OPEN | **Scope:** CI/CD | **Author:** github-actions[bot]  
**Link:** https://github.com/QwenLM/qwen-code/issues/18258

Reports 28+ test failures in `HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySql` and related fault gate scenarios. This suggests systemic instability in the managed agent's fault tolerance mechanisms, particularly under MySQL 8.4 configurations.

### 4. #13113 — Session becomes unopenable: "Transcript snapshot is too large to index" (13 comments)
**Status:** OPEN | **Priority:** P1 | **Category:** Core | **Author:** Lookus84  
**Link:** https://github.com/QwenLM/qwen-code/issues/13113

**Critical Issue:** Long-running sessions touching many files grow their `.jsonl` transcript without bound, eventually exceeding a hardcoded 256 MiB index limit. From that point, the session cannot be opened at all—every `POST /session/:id/load` fails with a transcript snapshot error. The quadratic growth behavior in `file_history_snapshot` and the hardcoded limit represent a significant architectural constraint that needs urgent resolution.

### 5. #18489 — v0.28.7 worktree retention freezes event loop for 6-8 min (5 comments)
**Status:** OPEN | **Priority:** P1 | **Category:** Performance | **Author:** wenshao  
**Link:** https://github.com/QwenLM/qwen-code/issues/18489

**Critical Issue:** Upgrading a long-running multi-workspace `qwen serve` daemon (23 registered workspaces) to v0.28.7 introduced repeated 6–8 minute full event-loop freezes, starving `/health` and all other routes. The root cause is O(N²) behavior from `regularFiles.includes` on 300k-file `.qwen` snapshots combined with 30-second timers. This is a severe production-impacting regression.

### 6. #18397 — Daily dependency CVE audit failed (10 comments)
**Status:** OPEN | **Scope:** CI/CD | **Author:** github-actions[bot]  
**Link:** https://github.com/QwenLM/qwen-code/issues/18397

The automated CVE audit workflow is failing, potentially indicating a new high-severity vulnerability or npm audit endpoint unavailability. This represents a security governance risk that needs prompt investigation.

### 7. #19131 — Every pull_request_target workflow fails at startup (4 comments)
**Status:** CLOSED | **Priority:** P1 | **Scope:** GitHub Actions | **Author:** wenshao  
**Link:** https://github.com/QwenLM/qwen-code/issues/19131

**Critical Issue:** Every `pull_request_target` workflow in the repository failed at startup for hours, blocking all automated review and approval processes repo-wide. The runs never created jobs, leaving no logs to diagnose. This severely impacted the development velocity.

### 8. #19192 — WebShell marks a shell tool as failed when approval resolves before tool result (3 comments)
**Status:** OPEN | **Priority:** P1 | **Scope:** Web Shell | **Author:** yiliang114  
**Link:** https://github.com/QwenLM/qwen-code/issues/19192

When a user approves a shell command in an embedded WebShell session, the tool card immediately shows "Execution failed" even though the runtime later records success. This race condition creates a misleading UX that undermines trust in the approval workflow.

### 9. #19175 — Managed external Workspace Skill missing endpoint configuration (4 comments)
**Status:** OPEN | **Priority:** P2 | **Scope:** Extensions | **Author:** yiliang114  
**Link:** https://github.com/QwenLM/qwen-code/issues/19175

A packaged Skill loaded in a Linux Managed Agent external Workspace cannot run a read-only SQL probe due to missing `BFF_ENDPOINT` configuration. This gap in host settings handoff prevents Skills from discovering data sources.

### 10. #16332 — feat(providers): Oracle Cloud Infrastructure (OCI) Generative AI provider preset (8 comments)
**Status:** OPEN | **Priority:** P3 | **Category:** Integration | **Author:** fede-kamel  
**Link:** https://github.com/QwenLM/qwen-code/issues/16332

Community request to add a built-in provider preset for OCI Generative AI, following the Tier 1 process in CONTRIBUTING.md. This would expand the platform's cloud provider coverage and reduce friction for OCI users.

---

## Key PR Progress

### 1. #19212 — test(managed-agent): stabilize parked handoff and journal restore gates
**Author:** yiliang114 | **Status:** OPEN  
**Link:** https://github.com/QwenLM/qwen-code/pull/19212

Synchronizes the parked approval fixture with the durable placement release before replacing its Harness. Improves test reliability for journal recovery scenarios by allowing independent reads of committed transactions while maintaining uniqueness checks within each page.

### 2. #19176 — feat(managed-agent): support approvalMode for extension subagents
**Author:** doudouOUC | **Status:** CLOSED  
**Link:** https://github.com/QwenLM/qwen-code/pull/19176

Adds Managed Agent support for the optional `approvalMode` frontmatter field on extension subagents, building on the shared extension permission policy foundation from #19169. Extension subagents can now declare any approval mode recognized by the platform.

### 3. #19214 — perf(ci): parallelize the shellcheck lane with bounded xargs -P
**Author:** yiliang114 | **Status:** OPEN  
**Link:** https://github.com/QwenLM/qwen-code/pull/19214

Parallelizes the `Run shellcheck` lane (item 2 of #19159) by changing the invocation in `scripts/lint.js` from single-batch `xargs shellcheck` to `xargs -P <jobs> -n 1 shellcheck`, where `jobs = min(availableParallelism(), 8)`. The `-n 1` flag is critical for proper load distribution.

### 4. #19152 — feat(providers): add MiniMax-M4 to the MiniMax preset
**Author:** SaladDay | **Status:** OPEN  
**Link:** https://github.com/QwenLM/qwen-code/pull/19152

Lists `MiniMax-M4` first in the built-in MiniMax provider preset with a 1,000,000-token context window and 131,072-token curated output limit. Supports text, image, and video input, treating it like the M3 family in context-window tables and modality fallbacks.

### 5. #19134 — fix(web-shell): isolate Arabic thresholds, arbitrate slow-routes table, pin untested arms
**Author:** wenshao | **Status:** OPEN  
**Link:** https://github.com/QwenLM/qwen-code/pull/19134

Closes seven non-blocking review deferrals from the overload diagnostics work (#19110). Fixes four families of issues including Arabic thresholds reading backwards and missing assertion coverage in untested code paths.

### 6. #18858 — feat(verify-pr): add host-orchestrated bwrap backend for trusted-shared-kernel rounds
**Author:** wenshao | **Status:** OPEN  
**Link:** https://github.com/QwenLM/qwen-code/pull/18858

Adds an opt-in, host-orchestrated Bubblewrap (`bwrap`) lightweight sandbox backend for `/verify-pr` rounds classified as `trusted-shared-kernel` on Linux hosts. Provides an alternative to container-based isolation for controlled verification scenarios.

### 7. #19156 — fix(cli): avoid npm startup for standalone update checks
**Author:** qq2514568380 | **Status:** OPEN  
**Link:** https://github.com/QwenLM/qwen-code/pull/19156

Standalone Node installs now use direct npm registry lookup, avoiding npm CLI startup overhead within the five-second update check budget. npm-managed installs continue using npm CLI. Resolves performance concern #18983.

### 8. #17276 — fix(web-shell): show the copy menu when selection boundary lands on row chrome
**Author:** 4ekuct25 | **Status:** OPEN  
**Link:** https://github.com/QwenLM/qwen-code/pull/17276

Fixes an edge case where the Web Shell copy menu (Copy plain text / Copy Markdown) is suppressed when the outer selection boundary lands on row chrome, even though the whole line is visually selected. `getReplySelectionRange` now clamps the boundary to the body edge.

### 9. #19209 — docs(web-fetch): clarify when Markdown is returned directly, and show fetching through an MCP server
**Author:** yogev-nimble | **Status:** OPEN  
**Link:** https://github.com/QwenLM/qwen-code/pull/19209

Clarifies when `web_fetch` returns Markdown directly versus when it asks the fast model to answer the prompt. Documents the format callers request versus the content type the server actually returns, improving developer understanding of the API contract.

### 10. #19206 — fix(build): keep Rust helper sources out of the published package
**Author:** yiliang114 | **Status:** CLOSED  
**Link:** https://github.com/QwenLM/qwen-code/pull/19206

Prevents committed Rust source for the session-scan helper from being included in the published npm package. The fix removes unnecessary `.rs` sources from the distribution bundle, reducing package size and improving security posture.

---

## Feature Request Trends

Based on issue and PR analysis, the community is driving development in these directions:

| Trend | Description | Evidence |
|-------|-------------|----------|
| **Multi-Provider Expansion** | Adding support for new AI providers (OCI Generative AI, MiniMax-M4) | #16332, #19152 |
| **Multi-Agent Collaboration** | Showing remote sessions in native sub-session indicators | #18776 |
| **Performance Optimization** | Reducing CI time (parallelized linting), fixing O(N²) bottlenecks | #19159, #18489 |
| **Transcript Scalability** | Addressing 256 MiB session limits and quadratic growth | #13113, #18913 |
| **Extension Framework** | Approval modes for extension subagents, workspace skill configuration | #19176, #19175 |
| **Security Sandboxing** | Host-orchestrated bwrap backend for PR verification | #18858 |
| **UI Polish** | Copy menu visibility, floating todo panels in split view, Live Voice composer variants | #17276, #16612, #19182 |

---

## Developer Pain Points

1. **CI Reliability Crisis:** The Managed Agent gate fails persistently across dozens of test scenarios, with multiple issues tracking failures in fault tolerance, session recovery, and database integration tests. Developers lose trust in the test suite and face delays in validating changes.

2. **Event Loop Freezes (v0.28.7 Regression):** The worktree retention feature in v0.28.7 causes 6–8 minute freezes on large multi-workspace setups, rendering the daemon unresponsive. This is a severe production-impacting regression.

3. **256 MiB Session Ceiling:** Long-running sessions become permanently unopenable once transcripts exceed 256 MiB, with the hardcoded index limit and quadratic growth behavior in file_history_snapshot creating a systemic bottleneck.

4. **Webhook Workflow Failures:** The `pull_request_target` workflow failing at startup blocks all automated review and approval, severely impacting development velocity across the entire contributor community.

5. **Approval Race Conditions:** WebShell incorrectly marks shell tools as failed when approval resolves before tool execution completes, creating misleading UX that undermines confidence in the security model.

6. **Dependency CVE Audit Instability:** Automated security audits fail intermittently, potentially masking real vulnerabilities and creating noise that desensitizes the team to security alerts.

7. **Extension Skill Configuration Gaps:** Managed external Workspace Skills cannot discover data sources due to missing endpoint configuration handoff, limiting the practical utility of the extension framework.

---

*Digest generated from GitHub data for github.com/QwenLM/qwen-code on 2026-12-05*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*