# AI CLI Tools Community Digest 2026-12-27

> Generated: 2026-12-27 01:51 UTC | Tools covered: 7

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

<think>The user wants me to generate a cross-tool comparison report covering all the AI CLI tools that were discussed in the digests. Let me analyze the data from each tool and create a comprehensive comparison report.

Let me compile the key metrics from each digest:

1. **Claude Code (github.com/anthropics/claude-code)**
   - Issues: 50 total, no new in last 24h
   - PRs: 0 in last 24h
   - Discussions: Not provided (discussions data not shown)
   - Releases: None in last 24h
   - Community sentiment: Strong Windows platform concerns, security vs usability tension

2. **OpenAI Codex (github.com/openai/codex)**
   - Releases: 2 (rust-v0.181.0-alpha.23, rust-v0.181.0-alpha.24)
   - Issues: 50 total, top 10 with 7-25 comments
   - PRs: 17 merged in last 24h (all from copyberry[bot])
   - Discussions: Very active with Show & Tell, Q&A, Ideas
   - Community sentiment: Strong focus on rate limits, multi-session coordination, SDK improvements

3. **Gemini CLI (github.com/google-gemini/gemini-cli)**
   - Releases: None in last 24h
   - Issues: 50 total, various priorities (P1, P2, P3)
   - PRs: 16+ merged in last 24h
   - Discussions: Not provided
   - Community sentiment: Focus on agent reliability, context efficiency, sandboxing/security

4. **GitHub Copilot CLI (github.com/github/copilot-cli)**
   - Releases: None in last 24h
   - Issues: 13 issues total, 10 open
   - PRs: 0 in last 24h
   - Discussions: Not provided
   - Community sentiment: Windows platform issues, session management, UI/UX

5. **OpenCode (github.com/anomalyco/opencode)**
   - Releases: 1 (cli-rs-v0.1.0-preview.10)
   - Issues: 50 total
   - PRs: 11 merged in last 24h
   - Discussions: Very active
   - Community sentiment: Free tier issues, local model support, CLI parity

6. **Pi (github.com/earendil-works/pi)**
   - Releases: None in last 24h
   - Issues: 50 total
   - PRs: 3 merged in last 24h
   - Discussions: 1 active discussion
   - Community sentiment: Windows support, multimodal capabilities, platform quality

7. **Qwen Code (github.com/QwenLM/qwen-code)**
   - Releases: 4 (v0.32.0, v0.32.0-nightly, sdk-typescript-v0.1.62, desktop-v0.32.0)
   - Issues: 50 total with 315 comments on main CI failure
   - PRs: 10 merged in last 24h
   - Discussions: Not provided
   - Community sentiment: CI reliability issues, multi-agent orchestration, performance optimization

I need to map out which repos have discussions enabled versus those relying solely on issues and pull requests. Claude Code, Gemini CLI, and Copilot CLI don't show discussion activity, while Codex, OpenCode, and Pi have active discussion channels. Qwen Code also lacks visible discussions. This distinction matters for understanding community engagement patterns across the ecosystem.
</think>


# AI CLI Tools Ecosystem — Cross-Tool Comparison Report

## 2026-12-27

---

## 1. Ecosystem Overview

The AI CLI tools ecosystem continues to fragment and specialize across competing providers, with each tool carving out distinct niches in the developer workflow. The landscape today is defined by three broad forces: **platform parity gaps** (Windows and Linux TUI issues plague nearly every tool), **multi-agent orchestration demand** (evident across Codex, Gemini CLI, Qwen Code, and OpenCode), and **SDK maturity races** (OpenAI's 17-PR sprint, Qwen's kernel rewrite, and OpenCode's TypeScript-to-Rust migration all signal that SDK reliability is becoming a primary battleground). Meanwhile, **free-tier reliability** has emerged as a critical ecosystem-wide concern — both OpenAI Codex and OpenCode are handling community backlash over quota unpredictability that threatens developer trust. The tools that are shipping frequently (Qwen Code with 4 releases today, OpenAI Codex with 17 PRs) are also the ones with the highest community friction, suggesting that rapid iteration comes with integration risk.

---

## 2. Activity Comparison

| Tool | Releases (24h) | Issues (open/total) | PRs Merged (24h) | Discussions Activity | Community Channel Model |
|---|---|---|---|---|---|
| **Claude Code** | 0 | 50 total | 0 | *Data not surfaced* | Issues + Discussions, but today's digest excluded discussions |
| **OpenAI Codex** | 2 alpha | 50 total | **17** | Active (Ideas, Q&A, Show & Tell) | Full dual-channel |
| **Gemini CLI** | 0 | 50 total | **16** | *Data not surfaced* | Issues + Discussions, but today's digest excluded discussions |
| **GitHub Copilot CLI** | 0 | 10 / 13 total | 0 | *Data not surfaced* | Issues-primary; discussions rarely used |
| **OpenCode** | **1** | 50 total | **11** | Active (Ideas, Q&A, Show & Tell) | Full dual-channel |
| **Pi** | 0 | 50 total | **3** | 1 discussion | Issues + Discussions |
| **Qwen Code** | **4** | 50 total | **10** | *Data not surfaced* | Issues-primary; discussions rarely used |

**Key observations:**

- **Qwen Code** and **OpenCode** lead in release cadence today, signaling aggressive iteration toward stability milestones.
- **OpenAI Codex** dominates in PR throughput — 17 PRs in 24 hours, all from automated tooling, represents a structured engineering cadence that few competitors match.
- **GitHub Copilot CLI** and **Qwen Code** show minimal discussion activity, relying primarily on issues. This makes the issue tracker the **only** community signal for these tools, which can create bottleneck risk when critical bugs are buried under high-volume filings.
- **Claude Code**, **Gemini CLI**, and **GitHub Copilot CLI** show no releases or PRs in the past 24 hours, suggesting these teams may operate on longer release cycles or weekend slowdowns.

---

## 3. Shared Feature Directions

The following capabilities are being requested or actively developed across multiple tool communities, indicating industry-wide consensus on developer needs:

### Cross-Tool Feature Map

| Feature Direction | Tools Pursuing It | Specific Needs |
|---|---|---|
| **Multi-agent coordination & orchestration** | Codex, Gemini CLI, OpenCode, Qwen Code, Pi | Inter-session communication (Codex #69040), subagent parallel launches (Qwen Code #14410, Gemini CLI #21968), shared workspace agents (OpenCode #52297), independent personal spaces (Pi #13725) |
| **Multi-device / cross-platform session sync** | Claude Code, Codex, Copilot CLI, Qwen Code | Sidebar group synchronization (Claude Code #112743), thread locking across clients (Codex #44449), WSL session persistence (Copilot CLI #5854), ACP child session initialization (Qwen Code #22610) |
| **Local & BYOK model support** | OpenCode, Gemini CLI, Pi | llmman built-in provider (OpenCode #75350), zero-dependency OS sandboxing (Gemini CLI #19873), local model search/pull workflows (all three) |
| **Windows platform parity** | Claude Code, Gemini CLI, Copilot CLI, OpenCode, Pi | Scratchpad accumulation (Claude Code #113268), trusted folder hangs (Copilot CLI #5856), Windows session listing pager (OpenCode #73378), Wayland browser failures (Gemini CLI #21983), API key paste failure (OpenCode #9922) |
| **Cost & quota visibility** | Codex, Copilot CLI | Weekly quota reset predictability (Codex #68046, #68583), AI-credit usage in ACP protocol (Copilot CLI #4363) |
| **Context efficiency & memory management** | Claude Code, Gemini CLI, Qwen Code, OpenCode | Chunked compaction for long histories (Qwen Code #21805, Gemini CLI #19561), AST-aware file reads (Gemini CLI #22745), token budget management (OpenCode #76405) |
| **CLI ergonomics & parity** | Copilot CLI, OpenCode, Gemini CLI | Restoring `-m` root flag (OpenCode #56218), `--refresh` flag re-addition (OpenCode #53682), hook stdin documentation (Claude Code #96285), stats number formatting (OpenCode #76484) |
| **Plugin / extension extensibility** | Pi, Gemini CLI, OpenCode, Qwen Code | Tab menu contributions (Pi #13728), MCP server reliability (Gemini CLI #19873, OpenCode #5858), local plugin hot-reload fixes (OpenCode #60312), Personal Worker integration (Qwen Code #22632) |

---

## 4. Differentiation Analysis

### Target User & Use Case Focus

| Tool | Primary Persona | Core Differentiator |
|---|---|---|
| **Claude Code** | Enterprise developers, Anthropic ecosystem | Deep agentic capabilities, strong security posture (hard block on password typing), macOS desktop integration |
| **OpenAI Codex** | Pro developers, multi-agent teams | SDK maturity (Python + TypeScript), high release cadence, collaborative features (remote control, cloud browser) |
| **Gemini CLI** | Google ecosystem developers | Native Google AI integration, sandbox-first security model, AST-aware context tools |
| **GitHub Copilot CLI** | GitHub-centric developers | Tight GitHub integration, IDE-adjacent workflows, familiar GitHub CoPilot branding |
| **OpenCode** | Power users, self-hosters, cost-conscious developers | Provider agnosticism, free tier, Rust-based native client, llmman local model management |
| **Pi** | Researchers, multi-modal workflows | Video/audio prompt support, MCP extensibility, web-shell-based architecture |
| **Qwen Code** | Autonomous engineering teams, CI/CD pipelines | Managed agents, fault-gate testing, personal workers, high-throughput multi-agent orchestration |

### Technical Approach Divergence

- **Qwen Code** is the only tool with a **kernel rewrite** introducing Class-E session data extensions (paginated transcripts, turn indexes, rewind snapshots), positioning it for enterprise-grade session durability.
- **OpenCode** is the only tool actively migrating from TypeScript to **Rust** (opencode-native preview.10), betting on performance and binary distribution.
- **OpenAI Codex** differentiates through **SDK depth** — its Python and TypeScript SDKs now expose structured error classifications, tenant isolation testing, and dynamic tool registration, making it the most integration-friendly option.
- **Claude Code** maintains the most conservative stance on security, with hard blocks on password typing and RTL text support gaps that the community sees as limiting international adoption.
- **Gemini CLI** is the most research-oriented, with epic-level feature tracking (AST-aware reads, local subagent sprints) that signals a longer development horizon.

---

## 5. Community Momentum & Maturity

### Velocity Rankings

| Rank | Tool | Momentum Signal | Maturity Signal |
|---|---|---|---|
| 1 | **OpenAI Codex** | 17 PRs/day, 3+ discussions/day, active Ideas + Show & Tell | SDK stable and feature-rich; community building tooling (Collie, Tandem, Teleharness) |
| 2 | **Qwen Code** | 4 releases/day, 10 PRs/day, v0.32.0 breaking change shipped | Rapidly approaching stability; CI issues are the main drag |
| 3 | **OpenCode** | 1 release, 11 PRs/day, Rust migration in progress | Preview stage with active community contribution; high energy |
| 4 | **Gemini CLI** | 16 PRs/day, security-hardening CI fixes | Mature CLI with strong internal engineering velocity; community visible through issues |
| 5 | **Pi** | 3 PRs/day, 1 discussion/day | Niche but active; strong on extensibility and multimodal features |
| 6 | **Claude Code** | 0 releases/PRs today; issue-only model | Mature product with large install base; low-velocity updates suggest stability over churn |
| 7 | **GitHub Copilot CLI** | 0 releases/PRs, 13 issues, 10 open | Low community activity; issues are mostly bugs rather than feature discussions |

### Health Indicators

- **Codex, OpenCode, Pi**: Active dual-channel communities (Issues + Discussions). Community-built tooling emerging (multi-agent harnesses, web UIs). Signals healthy ecosystem growth.
- **Gemini CLI, Qwen Code**: Active but issues-centric. High engineering velocity but limited organic community discussion. Suggests a product-led rather than community-led development model.
- **Claude Code, Copilot CLI**: Low-velocity activity. Claude Code's issue volume (50) is primarily historical backlog; Copilot CLI's small issue count (13) may indicate either tight product control or community disengagement.

---

## 6. Trend Signals

The following signals emerge from today's community data and carry forward-looking implications for developers and decision-makers:

### 🚀 Emerging Trends

1. **Multi-Agent Native Architectures** — Every tool except Copilot CLI is building inter-session communication, subagent orchestration, or parallel launch capabilities. This is no longer aspirational; it's an active engineering track. Developers building agentic pipelines should prioritize tools with the most mature multi-agent primitives.

2. **SDK as a Product** — OpenAI Codex's 17-PR sprint focused almost entirely on SDK improvements (structured errors, tenant isolation, thread resumption, tool state preservation). The SDK is becoming the primary integration surface, not the CLI. Expect other providers to follow.

3. **Rust as the CLI Migration Target** — OpenCode's opencode-native and Codex's rust-v0.181.0-alpha releases signal that Rust is becoming the preferred implementation language for CLI performance-critical paths. TypeScript CLIs may face increasing scrutiny for cold-start latency.

4. **Windows is the New Frontier** — Across every tool, Windows-specific issues dominate bug reports: scratchpad accumulation, path handling, PowerShell compatibility, WSL integration, and API key dialog failures. The industry has largely solved macOS parity; Windows remains the uneven platform.

5. **Free Tier as a Loyalty Engine** — Both Codex and OpenCode are experiencing significant community backlash over quota unpredictability. The tools that resolve this with transparent, fixed reset schedules and visible credit tracking will build stronger developer loyalty than those that treat free tier as an afterthought.

6. **Context Efficiency is a First-Class Concern** — AST-aware reads, surgical code discovery, chunked compaction, and token budget management are all being requested across multiple tools. As context windows stabilize, efficiency optimization is becoming a competitive differentiator.

### ⚠️ Risk Signals

1. **CI Reliability Debt** — Qwen Code's Main CI failure issue has 315 comments. Claude Code's recent CI issues and Codex's E2E test failures indicate that rapid iteration is creating integration debt that threatens release confidence across multiple tools.

2. **Silent Failure Modes** — Multiple tools exhibit operations that appear to succeed but produce no results (Qwen Code's parallel subagent launches, Gemini CLI's workspace warnings, OpenCode's deny rule silently ignored). These are particularly dangerous in autonomous agent workflows.

3. **Plugin/Extension Hot-Reload Instability** — OpenCode's local plugin staleness bug and Gemini CLI's sandbox DEBUG flag inconsistency suggest that extensibility features are being added faster than reload mechanisms are being hardened.

4. **Session Resumability Gaps** — Across Claude Code, Copilot CLI, Gemini CLI, and Qwen Code, session resumption has edge cases where conversations become permanently unrecoverable. As developers build long-running autonomous workflows, this becomes a critical reliability risk.

---

*Report compiled from GitHub community data for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, and Qwen Code — 2026-12-27*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to analyze the Claude Code Skills community data from the GitHub repository and generate a highlights report. Let me analyze the data carefully.

Looking at the data:

**Top PRs (by comment/attention, showing top 20):**
1. #1742 - fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
2. #1298 - fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
3. #1245 - Add notion-spec-to-implementation and quantitative-resume-auditor skills
4. #525 - Add pyxel skill for retro game development
5. #2019 - fix(xlsx): resolve worksheet-scoped defined names and aliases in external_links_at_risk
6. #1980 - webapp-testing: avoid shell=True in with_server.py
7. #1975 - pptx: reject --cols below 1 in thumbnail.py
8. #1792 - fix(docx): report LibreOffice timeout as an error and verify the output
9. #1771 - feat(skills): add proofcore-contract-auditor for smart contract notarization
10. #1734 - Detect orphaned docx comments
11. #1730 - fix(academy-guide): replace dead academy.claude.com/resources URLs
12. #1703 - Add md2video-audio skill
13. #2215 - fix(slack-gif-creator): convert ndarray frames to RGB in add_frame
14. #2214 - fix(web-artifacts-builder): hold react-resizable-panels to major 3
15. #2212 - fix(pdf): keep fillable fields whose widgets are /Kids children
16. #2211 - fix(mcp-builder): report incomplete evaluation runs instead of scoring or crashing on them
17. #2045 - webapp-testing: stop orphaning dev servers (kill the process group)


18. #1977 - algorithmic-art: wrapAround() now wraps
19. #1681 - fix(skill-creator): support direct execution of package_skill.py and update usage paths
20. #514 - Add document-typography skill: typographic quality control for generated documents

**Top Issues (by comments):**
1. #492 - Security: Community skills distributed under anthropic/ namespace enable trust boundary abuse (48 comments, 3 👍)
2. #228 - Enable org-wide skill sharing in Claude.ai (17 comments, 8 👍)
3. #556 - run_eval.py: claude -p never triggers skills/commands (13 comments, 7 👍)
4. #1329 - Proposing a second skill: compact-memory (10 comments)
5. #62 - All my skills have disappeared (10 comments, 2 👍)
6. #1385 - [Proposal] Reasoning Quality Gate Pipeline (8 comments)
7. #202 - skill-creator should be updated to best practice (8 comments)
8. #1143 - [Feature Request] Ability to change account email address (7 comments, 22 👍)
9. #1352 - skill-creator: run_eval.py parallel workers cross-match skill UUIDs (6 comments)
10. #412 - Skill proposal: agent-governance (6 comments)
11. #189 - document-skills and example-skills plugins install identical content (6 comments)
12. #2064 - theme-factory: description lacks clarity on usage scenarios (5 comments)
13. #1487 - claude-api skill eagerly injects ~156k tokens (5 comments)
14. #1383 - skill-creator: silent benchmark failures (5 comments)
15. #1120 - xlsx recalc.py crashes on Windows (5 comments)

Now I need to identify which skills are generating the most discussion and activity. For the top PRs, I'll look for those with the most comments or engagement, starting with #1742 which addresses mcp>=2 streamable_http_client import support and custom headers. #2212 - fix(pdf): keep fillable fields whose widgets are /Kids children (5 PRs)

Looking at the skill categories emerging from these PRs, I see several distinct areas. There are bug fixes across multiple tools like xlsx, pptx, docx, and pdf that address specific technical issues. Several skills focus on improving developer experience—particularly around testing infrastructure and command evaluation. Some PRs add entirely new capabilities like contract auditing and markdown-to-video conversion. There's also security-related work appearing, such as addressing command injection risks in webapp-testing.

From the issues, I'm noticing some patterns in community concerns. There's a significant security issue flagged around trust boundaries in skills. Users are requesting organizational-level features like skill sharing, and there's an ongoing problem with command evaluation triggering that needs investigation.

The issues also reveal friction points: skills disappearing unexpectedly, duplicate content across plugins, and token consumption problems that need addressing. These suggest the community is actively testing and identifying gaps in both functionality and reliability.
</think>


# Claude Code Skills Community Highlights Report

**Data as of:** 2026-12-27  
**Source:** [anthropics/skills](https://github.com/anthropics/skills) (Official Claude Code Skills Repository)

---

## 1. Top Skills Ranking

The most-discussed pull requests represent a mix of critical bug fixes, security hardening, and feature additions. All listed PRs remain **OPEN** as of the data snapshot, indicating active community contribution with pending review/merge.

| Rank | PR | Title | Author | Key Functionality | Status |
|------|-----|-------|--------|-------------------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | `fix(mcp-builder)`: MCP≥2.0 client import & custom headers | Kuldeeep18 | Updates MCP client integration to support renamed `streamable_http_client` module and configurable HTTP headers via `create_mcp_http_client`. Critical for compatibility with MCP v2+ SDK. | **OPEN** |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) | `fix(skill-creator)`: isolate trigger evals, Windows support | MartinCajiao | Addresses false misses in skill trigger evaluation, subprocess pipe failures on Windows, and noise from unrelated tools. Prevents runtime failures from being incorrectly classified as non-triggers. | **OPEN** |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) | Add `notion-spec-to-implementation` and `quantitative-resume-auditor` skills | mrdesouzaphd-cmyk | Two new skills: (1) transforms product/tech specs into actionable Notion tasks, (2) provides quantitative audit of resume content for ATS optimization. | **OPEN** |
| 4 | [#525](https://github.com/anthropics/skills/pull/525) | Add `pyxel` skill for retro game development | kitao | Enables Claude Code to build, debug, and playtest retro games using [Pyxel](https://kitao.dev/pyxel/), covering pixel art, sprites, tilemaps, sound, and input timing. | **OPEN** |
| 5 | [#2019](https://github.com/anthropics/skills/pull/2019) | `fix(xlsx)`: worksheet-scoped defined names in external links | reginaldalfret | Fixes false negatives in external link detection where formulas reference links indirectly via worksheet-scoped defined names rather than workbook-level ones. | **OPEN** |
| 6 | [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing`: avoid `shell=True` (CWE-78) | Pcmhacker-piro | **Security fix.** Removes `subprocess.Popen(..., shell=True)` to prevent command injection vulnerabilities when spawning server commands. | **OPEN** |
| 7 | [#2215](https://github.com/anthropics/skills/pull/2215) | `fix(slack-gif-creator)`: ndarray frame RGB conversion | AdityaxDeore | Fixes `GIFBuilder.add_frame()` crash when passed numpy RGBA or greyscale arrays (not just PIL Images), adding proper RGB conversion. | **OPEN** |
| 8 | [#2214](https://github.com/anthropics/skills/pull/2214) | `fix(web-artifacts-builder)`: pin `react-resizable-panels` to v3 | AdityaxDeore | Prevents breaking changes from react-resizable-panels v4+ by pinning to major version 3, which exports the `PanelGroup` API used by the vendored component. | **OPEN** |

**Notable observation:** Multiple PRs from author **AdityaxDeore** (#2215, #2214, #2212, #2211) form a coordinated quality-improvement batch targeting PDF, GIF, and web-artifacts skills—suggesting a dedicated contributor focused on reliability hardening.

---

## 2. Community Demand Trends

Issues reveal the community's pain points and feature wishes. The most active discussions cluster around:

### Security & Trust
- **[#492](https://github.com/anthropics/skills/issues/492) — 48 comments** (highest-activity issue by far): Community skills distributed under `anthropic/` namespace create a **trust boundary vulnerability**. Users may unknowingly grant elevated permissions to community submissions believing them to be official. This is the single most-discussed topic in the entire dataset.

### Developer Experience & Tooling
- **Org-wide skill sharing** ([#228](https://github.com/anthropics/skills/issues/228), 17 comments): Request for built-in shared skill library instead of manual file distribution.
- **Trigger evaluation failures** ([#556](https://github.com/anthropics/skills/issues/556), 13 comments; [#1352](https://github.com/anthropics/skills/issues/1352), 6 comments): `run_eval.py` reports 0% trigger rates across all queries—skills never fire during automated testing.
- **Skill reliability** ([#1383](https://github.com/anthropics/skills/issues/1383), 5 comments): Documents 6 reproducible silent failures in `skill-creator`, including benchmark layout mismatches and broken Windows support.

### Content & Workflow Automation
- **New skill proposals**: Compact memory notation ([#1329](https://github.com/anthropics/skills/issues/1329)), agent governance patterns ([#412](https://github.com/anthropics/skills/issues/412)), reasoning quality gates ([#1385](https://github.com/anthropics/skills/issues/1385)).
- **Plugin conflicts** ([#189](https://github.com/anthropics/skills/issues/189), 6 comments): `document-skills` and `example-skills` install duplicate content, cluttering Claude Code's context.

### Platform & Infrastructure
- **Token exhaustion** ([#1487](https://github.com/anthropics/skills/issues/1487), 5 comments): `claude-api` skill injects ~156k tokens in a single call, exhausting context windows.
- **Windows compatibility** ([#1120](https://github.com/anthropics/skills/issues/1120), 5 comments): `xlsx/recalc.py` crashes on Windows due to `socket.AF_UNIX` inaccessibility.

---

## 3. High-Potential Pending Skills

These PRs represent **new or substantially enhanced skills** likely to land soon, based on PR maturity and breadth of functionality:

| PR | Skill | Author | Highlights | Readiness |
|----|-------|--------|------------|-----------|
| [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor` | ProofCore-Protocol | Static analysis for Solidity/Rust smart contracts + cryptographic audit proofs anchored to TON Blockchain via zero-storage Merkle protocol. Targets Web3 developers. | **Early-stage** (1 comment, 1 update) |
| [#1703](https://github.com/anthropics/skills/pull/1703) | `md2video-audio` | 70v-Yoyo | Zero-cost Markdown-to-MP4 pipeline using Marp for slides + realistic voiceovers. Targets content creators and documentation teams. | **Early-stage** (1 update) |
| [#1245](https://github.com/anthropics/skills/pull/1245) | `notion-spec-to-implementation` + `quantitative-resume-auditor` | mrdesouzaphd-cmyk | Dual-skill PR: spec-to-task breakdown for Notion + ATS-optimized resume scoring. Two distinct market segments served. | **Moderate activity** (updates through Oct 2026) |
| [#525](https://github.com/anthropics/skills/pull/525) | `pyxel` | kitao | Retro game development skill covering 2D games, pixel art, tilemaps, sound. Long-standing PR (since March 2026), actively updated through Dec 2026. | **Mature, likely near merge** |

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is for reliability hardening: security fixes (especially trust boundary issues), cross-platform compatibility (Windows), and reproducible skill trigger evaluation—indicating a maturation phase where adoption is outpacing foundational robustness.**

---

### Appendix: Quick Reference Links

| Category | Link |
|----------|------|
| Repository Home | https://github.com/anthropics/skills |
| Open Issues | https://github.com/anthropics/skills/issues?q=is%3Aissue+is%3Aopen |
| Open PRs | https://github.com/anthropics/skills/pulls?q=is%3Apr+is%3Aopen |
| Security Issue #492 | https://github.com/anthropics/skills/issues/492 |

*Report generated from GitHub data snapshot 2026-12-27.*

---

<think>Let me analyze this GitHub data for the Claude Code community digest for 2026-12-27.

Looking at the data:
- No new releases in the last 24h
- 50 total issues, showing top 30 by comment count
- 0 pull requests in the last 24h
- No discussion data provided

Let me organize the information:

**Key issues to highlight (picking 10 based on comment count, severity, and community interest):**

1. #120099 - "Resets disappeared" - macOS cost bug, 37 comments, 10 👍 - Very active, significant
2. #78160 - "Hard block on typing passwords breaks legitimate dev/test workflows" - 31 comments, 40 👍 - Major pain point, highly upvoted
3. #37183 - "RTL (Right-to-Left) text direction support" - 15 comments, 40 👍 - Accessibility feature request
4. #96018 - "`claude project mv` — one command to re-point a project's state" - 10 comments - Feature request
5. #96285 - "Hooks reference: say that hook stdin is UTF-8" - 8 comments - Documentation issue
6. #116582 - "Desktop (macOS): new chats start unlinked from this computer" - 6 comments - macOS desktop bug
7. #84297 - "Rows are repainted without erase-to-end-of-line" - 6 comments - Linux TUI bug
8. #84958 - CLOSED - bash-command stdout renders `&` as `&amp;` - 6 comments - Already closed
9. #113268 - "Windows: uncleaned %TEMP%\claude scratchpad" - 5 comments - Critical Windows bug
10. #112743 - "Sync sidebar groups, pins and manual order across desktop apps and mobile" - 5 comments - Enhancement

**Feature Request Trends:**


The community is pushing for multi-platform consistency, particularly around password handling in dev workflows, cross-device synchronization, and localization support. Developers want more robust project management capabilities, better accessibility features like RTL support, and improved cross-session messaging. There are also calls for better memory management and cleaner documentation on hooks and stdin handling.

Windows platform issues are creating significant friction, with scratchpad management problems causing system instability, file operations introducing unexpected renaming, and character encoding complications with Japanese text. Platform-specific reliability remains a critical concern.

No PRs or discussions were documented in the last 24 hours, so those sections need to be omitted from the summary.
</think>


# Claude Code Community Digest

**Date:** 2026-12-27
**Repository:** github.com/anthropics/claude-code

---

## Today's Highlights

The community continues to surface critical Windows platform issues, with a severe scratchpad cleanup bug potentially consuming 625 GB and causing system logon delays. The password-typing block for dev/test workflows remains a hot topic with 40+ upvotes, while RTL text direction support and a project-move command feature are generating significant discussion. No new releases or pull requests merged in the past 24 hours.

---

## Releases

No new releases in the last 24 hours.

---

## Hot Issues

### 1. **[Resets Disappeared** (macOS/Cost Bug)](https://github.com/anthropics/claude-code/issues/120099)
**38 comments | 10 👍**
A critical bug on macOS where user-initiated resets are disappearing, preventing developers from restarting sessions cleanly. This is particularly concerning for cost management workflows where session reset is essential.

### 2. **[Hard Block on Typing Passwords Breaks Dev/Test Workflows](https://github.com/anthropics/claude-code/issues/78160)
**31 comments | 40 👍**
Claude Code categorically refuses to type passwords even for documented test credentials on localhost. The community is demanding a permission-gated opt-in for trusted development environments. This has become a major friction point for developers testing authentication flows.

### 3. **[RTL (Right-to-Left) Text Direction Support](https://github.com/anthropics/claude-code/issues/37183)
**15 comments | 40 👍**
Accessibility enhancement request for VS Code users working with RTL languages (Arabic, Hebrew, Persian). Currently, Claude Code's TUI does not properly render RTL text, limiting adoption in key markets.

### 4. **[FEATURE: `claude project mv` — Project State Re-pointing](https://github.com/anthropics/claude-code/issues/96018)
**10 comments | 4 👍**
Feature request for a single command to relocate a project's state files (transcripts, memory, prompt history, session registry, profiles) after directory moves. Currently requires manual file migration, error-prone and time-consuming.

### 5. **[Documentation: Hook stdin UTF-8 Encoding](https://github.com/anthropics/claude-code/issues/96285)
**8 comments | 0 👍**
Missing documentation causing Python hook authors on Windows to silently corrupt non-ASCII input due to ANSI code page decoding. The fix requires clear documentation about UTF-8 encoding expectations for hook stdin.

### 6. **[Desktop (macOS): New Chats Unlinked from Computer](https://github.com/anthropics/claude-code/issues/116582)
**6 comments | 0 👍**
A regression where new desktop app chats on macOS start disconnected from the local machine, making the built-in browser unavailable until a folder is manually added.

### 7. **[Linux TUI: Rows Repainted Without Erase-to-End-of-Line](https://github.com/anthropics/claude-code/issues/84297)
**6 comments | 0 👍**
Terminal rendering bug on Linux where rows are rewritten with shorter content without clearing to end-of-line, corrupting output mid-paragraph and degrading the developer experience.

### 8. **[Windows Scratchpad: 625 GB / 3.9M Files in 2 Days](https://github.com/anthropics/claude-code/issues/113268)
**5 comments | 2 👍**
Critical Windows-only bug where the temp scratchpad directory accumulates millions of files (625 GB) within 48 hours, causing Windows logon to hang approximately 20 minutes at "Welcome." This is a severe system stability issue.

### 9. **[Sync Sidebar Groups Across Desktop and Mobile](https://github.com/anthropics/claude-code/issues/112743)
**5 comments | 5 👍**
Users with multiple devices cannot sync sidebar organization (custom groups, pins, manual order) between desktop apps and mobile. Mobile app also lacks reordering capabilities.

### 10. **[Windows Edit/Write Renames Files to Case in Path](https://github.com/anthropics/claude-code/issues/100987)
**4 comments | 0 👍**
On Windows, the case-insensitive-but-case-preserving filesystem causes Edit and Write tools to rename files when the provided path uses different letter casing than the existing file.

---

## Key PR Progress

No pull requests were merged or updated in the last 24 hours.

---

## Feature Request Trends

Analyzing the issue backlog reveals several dominant feature directions:

| Category | Frequency | Top Requests |
|----------|-----------|--------------|
| **Cross-Platform Parity** | High | Password typing opt-in, file handling consistency, bash tool encoding fixes |
| **Multi-Device Sync** | Medium | Sidebar groups, pins, session ordering across desktop and mobile |
| **Accessibility** | Medium | RTL text support, better internationalization |
| **Project Management** | Medium | Project move/relocate command, memory auto-cleanup |
| **Developer Experience** | Medium | Hook stdin documentation, clearer permission denial messages |
| **Platform Reliability** | High | Windows scratchpad cleanup, Japanese encoding, disk space management |

---

## Developer Pain Points

### Windows Platform Instability
Windows-specific issues dominate the bug reports, including:
- Scratchpad accumulation causing system-wide hangs (critical)
- File renaming on case-only changes
- CP932/UTF-8 encoding corruption in bash output
- 8.3 short name mangling in Write/Edit operations

### Security vs. Usability Tension
The hard block on password typing—while understandable—continues to frustrate developers working with legitimate test credentials on localhost. The community seeks a granular permission system rather than a blanket prohibition.

### Platform Fragmentation
Desktop apps on Windows, macOS, and iOS show inconsistent behavior around session linking, sidebar synchronization, and cross-session messaging. Users managing multiple devices report a fragmented experience.

### Documentation Gaps
Hook stdin encoding requirements and other technical details are undocumented, leading to silent failures—particularly for international developers using non-ASCII character sets.

---

*Generated: 2026-12-27 | Data source: github.com/anthropics/claude-code*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>Let me analyze the GitHub data provided and create a structured digest for the OpenAI Codex community for 2026-12-27.

Let me organize the data:

**Releases (last 24h):**
- rust-v0.181.0-alpha.24
- rust-v0.181.0-alpha.23

**Latest Issues (top 10 by comment count):**
1. #68583 - Bug: Shared ChatGPT/Codex weekly allowance decreases overnight (25 comments)
2. #67539 - Bug: Massive false-positive cybersecurity flags (25 comments)
3. #42587 - Enhancement: Add context-aware suggested next prompts to composer (23 comments)
4. #37754 - [CLOSED] Bug: TUI resume fails (18 comments)
5. #44449 - Bug: Remote Control threads lock issues (16 comments)
6. #67815 - Bug: Persistent mode on gpt-6.3-astra fails (15 comments)
7. #34376 - Bug: macOS sidebar hover/click freezes UI (13 comments)
8. #49754 - Bug: dot cloud browser Google Cloud Console blocked (9 comments)
9. #48739 - Bug: macOS Computer Use memory leak (~27 GiB) (7 comments)
10. #68046 - Enhancement: Stop unpredictable weekly quota resets (7 comments)

**Latest PRs (top 10):**
1. #71015 - Add Thread.queueContext() to TypeScript SDK
2. #71014 - Expose structured turn failures in Python SDK
3. #71013 - Register dynamic tools when TypeScript SDK resumes a thread
4. #71012 - Preserve turn error classifications in TypeScript SDK
5. #71011 - Keep TypeScript SDK cell requests pending across invalid wait calls


6. #71010 - Test tenant isolation on cold thread resume in Python SDK
7. #71006 - Show positive balances below one credit as `<1 credit` in /status
8. #71004 - Test partial title matching in Python SDK's thread_list
9. #71003 - Escape DEL in TOML config overrides generated by TypeScript SDK
10. #71002 - Fix server version parsing in Python SDK

I'll continue analyzing the additional pull requests, focusing on their technical implications and potential improvements to the Codex SDK ecosystem.

The next set of pull requests reveal continued refinement of SDK robustness, particularly in handling edge cases around thread management, error handling, and configuration parsing. These updates suggest a methodical approach to improving SDK reliability and developer experience across Python and TypeScript implementations.

The discussions demonstrate a vibrant community exploring advanced multi-agent collaboration, workflow optimization, and platform-specific implementation strategies. Developers are actively sharing innovative solutions for integrating Codex with various tools and platforms, indicating strong community engagement and knowledge sharing.

Key themes include autonomous engineering coordination, cross-session communication, and building flexible infrastructure to support complex development workflows. The discussions highlight creative approaches to addressing practical development challenges.

Specific implementation examples showcase emerging patterns like multi-agent coordination, read-only verification prompts, and independent agent frameworks. These innovations suggest a trend toward more sophisticated, context-aware development assistance tools.

Community projects like Collie demonstrate growing interest in distributed, self-hosted solutions that provide granular control and privacy for AI-assisted development environments.

I'll continue tracking how these collaborative tools evolve to support complex multi-agent software engineering scenarios.
</think>


# OpenAI Codex Community Digest

**Date:** 2026-12-27  
**Repository:** [openai/codex](https://github.com/openai/codex)

---

## Today's Highlights

The Codex SDK team shipped a significant batch of improvements to both Python and TypeScript SDKs, focusing on error handling robustness, thread resumption reliability, and configuration safety. On the issues front, rate-limit management continues to be a pain point—two separate issues (#68583, #68046) highlight users experiencing unpredictable quota depletion and demanding fixed reset schedules. Meanwhile, the community is actively building coordination tools, with Collie emerging as a popular open-source solution for managing multiple Codex sessions remotely.

---

## Releases

Two alpha releases of the Rust components dropped in the last 24 hours:

| Version | Notes |
|---|---|
| **0.181.0-alpha.24** | Rust SDK alpha update |
| **0.181.0-alpha.23** | Rust SDK alpha update |

These releases continue the rapid alpha cadence for the Rust foundation that powers the CLI and App Server.

---

## Hot Issues

### 1. [Weekly allowance depletes overnight with no active usage](https://github.com/openai/codex/issues/68583) — 🔥 25 comments
**Severity:** High | **Labels:** `bug`, `rate-limits`  
Reports that ChatGPT Plus shared quotas are draining unexpectedly, including during overnight idle periods and with explicitly selected free-tier models. Users suspect background processes or misattribution between GPT-6.2 Sol and free-tier usage. This is the highest-traffic issue and signals a potential billing or tracking bug that directly impacts paying customers.

### 2. [Massive false-positive cybersecurity flags](https://github.com/openai/codex/issues/67539) — 25 comments
**Severity:** High | **Labels:** `bug`, `CLI`, `app`, `safety-check`  
Pro users on Arch Linux report that safety checks are incorrectly blocking legitimate code operations, effectively halting productivity. The false-positive rate is significant enough to render the safety system counterproductive for some workflows.

### 3. [Add context-aware suggested next prompts to the composer](https://github.com/openai/codex/issues/42587) — 23 comments
**Severity:** Enhancement | **Labels:** `enhancement`, `TUI`, `CLI`  
A highly upvoted request (25 👍) to add intelligent "next step" suggestions after Codex completes a turn. The community sees this as a natural quality-of-life improvement for all Codex surfaces—CLI, App, and IDE extension.

### 4. [[CLOSED] TUI resume fails: list_turns is not supported yet](https://github.com/openai/codex/issues/37754) — 18 comments
**Severity:** Bug | **Labels:** `bug`, `TUI`, `CLI`, `app-server`  
This issue was **closed**, likely addressed. It prevented resuming existing TUI sessions because the `thread/resume` call invoked an unsupported `list_turns` method. Resolving this unblocks long-running session continuity.

### 5. [Remote Control threads lock in daemon; desktop fails with "already has an active writer"](https://github.com/openai/codex/issues/44449) — 16 comments
**Severity:** Bug | **Labels:** `bug`, `app`, `app-server`, `remote`  
Users running Remote Control encounter thread contention—the iOS app locks threads while the desktop client gets blocked. This is a multi-client synchronization issue affecting cross-device workflows.

### 6. [Persistent mode on gpt-6.3-astra: 84% of turns fail with "Request blocked"](https://github.com/openai/codex/issues/67815) — 15 comments
**Severity:** High | **Labels:** `bug`, `app`, `connectivity`  
Persistent mode is effectively non-functional on the latest gpt-6.3-astra model for Plus users, with an 84% failure rate. This undermines the core promise of persistent context-aware sessions.

### 7. [macOS Sidebar hover/click freezes UI for 3–10s in recursive FSEvents watcher teardown](https://github.com/openai/codex/issues/34376) — 13 comments
**Severity:** Bug | **Labels:** `bug`, `app`, `performance`  
A performance regression on macOS where sidebar interactions trigger a long freeze during FSEvents watcher cleanup. Affects productivity on Apple Silicon machines running large projects.

### 8. [dot cloud browser: Google Cloud Console returns "Site Unavailable"](https://github.com/openai/codex/issues/49754) — 9 comments
**Severity:** Bug | **Labels:** `bug`, `connectivity`, `browser`, `dots`  
The cloud-based browser mode cannot access Google Cloud Console, blocking an important developer workflow. Local Chrome works fine, indicating a cloud browser proxy or certificate issue.

### 9. [macOS Computer Use: ~27 GiB of WindowServer capture surfaces remain mapped after hours of RDP](https://github.com/openai/codex/issues/48739) — 7 comments
**Severity:** Bug | **Labels:** `bug`, `app`, `computer-use`, `performance`  
A significant memory leak in the Computer Use feature—WindowServer surfaces are not released after RDP sessions end, consuming ~27 GB of memory indefinitely. This is a resource management bug that degrades system stability.

### 10. [Stop unpredictable weekly quota resets and implement a fixed reset schedule](https://github.com/openai/codex/issues/68046) — 7 comments
**Severity:** Enhancement | **Labels:** `enhancement`, `rate-limits`, `app`  
Users are demanding transparency and predictability around quota resets. The current behavior—unannounced mid-week resets and variable windows—creates planning challenges, especially for users traveling or managing team allocations.

---

## Key PR Progress

The SDK team merged **17 PRs** in the last 24 hours, all from the `copyberry[bot]` automation:

### Python SDK Improvements

| PR | Description |
|---|---|
| [#71014](https://github.com/openai/codex/pull/71014) | **Structured turn failures** — `run()` now raises `TurnFailedError` (subclass of `CodexError`) with category and HTTP status, replacing opaque `RuntimeError` strings. |
| [#71010](https://github.com/openai/codex/pull/71010) | **Tenant isolation test** — Added integration test verifying that cold thread resume respects workspace boundaries and doesn't leak tenant context. |
| [#71004](https://github.com/openai/codex/pull/71004) | **Partial title matching in `thread_list`** — Enables fuzzy thread search, improving session discovery. |
| [#71002](https://github.com/openai/codex/pull/71002) | **Fixed server version parsing** — Strips platform/client suffixes before parsing `userAgent` to avoid corrupted version strings. |
| [#71001](https://github.com/openai/codex/pull/71001) | **Retry delays capped within `max_delay_s`** — Jitter is now applied before capping, ensuring backoff never exceeds configured limits. |
| [#71000](https://github.com/openai/codex/pull/71000) | **Recover missed final answers for late subscribers** — Late subscribers now get answers from the turn summary if the streamed response is blank. |
| [#70998](https://github.com/openai/codex/pull/70998) | **Wait for `turn/started` in turn control examples** — `steer()` and `interrupt()` examples now wait for the server to confirm the turn is active before sending. |

### TypeScript SDK Improvements

| PR | Description |
|---|---|
| [#71015](https://github.com/openai/codex/pull/71015) | **`Thread.queueContext()`** — Collect text for the next prompt without starting a turn; entries are prepended as blank-line-separated user text. |
| [#71013](https://github.com/openai/codex/pull/71013) | **Dynamic tool registration on thread resume** — Ensures the App Server knows which connection handles tool calls on resumed threads. |
| [#71012](https://github.com/openai/codex/pull/71012) | **Preserve turn error classifications** — Callers can now distinguish `unauthorized` vs. `usageLimitExceeded` without parsing exception text. |
| [#71011](https://github.com/openai/codex/pull/71011) | **Pending cell requests survive invalid `wait` calls** — Prevents dispatching duplicate tool requests when `JSON.parse` discards duplicate numeric keys. |
| [#71003](https://github.com/openai/codex/pull/71003) | **Escape DEL in TOML config overrides** — Encodes `U+007F` as `\u007f` to produce valid TOML output. |
| [#70987](https://github.com/openai/codex/pull/70987) | **Preserve App Server tool state across turns** — Code Mode cells, MCP state, and subagents survive turn boundaries, critical for interrupted retries. |
| [#70986](https://github.com/openai/codex/pull/70986) | **Preserve matching API keys for helpers and MCP servers** — `CODEX_API_KEY` is now selectively exported to avoid breaking unrelated commands. |
| [#70985](https://github.com/openai/codex/pull/70985) | **Launch App Server from caller's directory** — Ensures relative launcher paths resolve correctly and older servers persist project trust. |
| [#70984](https://github.com/openai/codex/pull/70984) | **Keep command sessions alive across turns** — Commands with session IDs no longer terminate between turns, preserving long-running processes. |

### CLI & UX

| PR | Description |
|---|---|
| [#71006](https://github.com/openai/codex/pull/71006) | **Show `<1 credit` instead of `0` for fractional balances** — `/status` now distinguishes 0.25 credits from empty, improving quota visibility. |
| [#70989](https://github.com/openai/codex/pull/70989) | **Reveal TUI sidebar folder in system file manager** — New `f` shortcut or folder footer action opens the listed folder in the OS file explorer. |

---

## Hot Discussions

### 💡 Ideas

- [**Hardening ideas for .codex/config.toml**](https://github.com/openai/codex/discussions/69161) — Proposes cross-tool config protection and content-hashed project trust for the TOML config file. Author verified existing `PROTECTED_METADATA_PATH_NAMES` protections and suggests extending them.

- [**Improving long-term project knowledge and user control in Codex**](https://github.com/openai/codex/discussions/70997) — Requests better retention of shared `AGENTS.md` context across sessions and more granular user control over Codex behavior.

### ❓ Q&A

- [**Build a reliable autonomous engineering team with Claude Code and OpenAI Codex?**](https://github.com/openai/codex/discussions/66591) — 40 comments (highest engagement). Author is architecting an AI Product Studio OS that coordinates both agents as a software engineering team. A rich thread on multi-agent orchestration strategies.

- [**How can multiple Codex sessions communicate with each other?**](https://github.com/openai/codex/discussions/69040) — 10 comments. Users note that Claude Code supports inter-session communication and are seeking equivalent Codex functionality for coordinating parallel agents.

- [**Official signature verification guidance for Codex CLI 0.180.0 legacy Sigstore bundles**](https://github.com/openai/codex/discussions/70898) — Enterprise supply-chain security question about publisher signature verification procedures.

### 🚀 Show and Tell

- [**Collie: Run multiple Codex sessions 24/7 on a home server, manage from your phone**](https://github.com/openai/codex/discussions/70106) — An open-source, self-hosted web UI for parallel multi-agent management. Gaining traction as a practical tool for developers running Codex across projects.

- [**Tandem: Several Codex sessions side by side, with one queue for approvals**](https://github.com/openai/codex/discussions/70871) — A desktop app that tiles multiple agent sessions (including Claude Code) in one window with unified permission/request handling.

- [**Teleharness: Self-hosted web UI & mobile PWA for running local Codex CLI sessions**](https://github.com/openai/codex/discussions/66922) — MIT-licensed Node.js project enabling remote monitoring and approval for long-running Codex CLI tasks from a phone.

- [**Agent Kanban: Follow one topic across Codex chats and choose reasoning effort for the next task**](https://github.com/openai/codex/discussions/70481) — A local board for tracking multi-chat conversations and selecting reasoning effort levels per task.

- [**Can a second writer start while Codex holds a checkpoint?**](https://github.com/openai/codex/discussions/70936) — Author built AI Change Guard to catch concurrent write conflicts before they happen, with Codex's help.

---

## Feature Request Trends

Across issues and discussions, the following themes dominate:

| Theme | Evidence | Priority |
|---|---|---|
| **Predictable rate limits & billing** | #68583, #68046, #70667, #70827 | 🔴 Critical |
| **Multi-session coordination** | #69040, #70106, #70871, #66591 | 🟠 High |
| **Cross-device session continuity** | #44449, #68363, #69341 | 🟠 High |
| **Context-aware composer suggestions** | #42587 | 🟡 Medium |
| **Persistent mode reliability** | #67815 | 🔴 Critical |
| **Memory/resource management** | #48739, #34376 | 🟠 High |
| **Remote/homed development workflows** | #66922, #70106, #70883 | 🟡 Medium |
| **Long-term project memory** | #70997 | 🟡 Medium |

---

## Developer Pain Points

1. **Quota unpredictability** — The single most recurring complaint. Users cannot plan work around their allowances because resets are inconsistent, attribution is confusing, and some see 4–9× faster depletion on newer models (#71008). The community is asking for a fixed weekly schedule, transparent attribution, and expiration-free rollover.

2. **False-positive safety checks** — Cybersecurity flags are blocking legitimate development work (#67539, #69962), causing frustration for power users who need sandboxed but unrestricted file system access.

3. **Cross-client thread contention** — Running Codex via CLI, desktop, and iOS simultaneously leads to locked threads, "active writer" conflicts, and inability to continue a conversation across devices (#44449, #69341).

4. **SDK error handling gaps** — Until today's PRs, Python and TypeScript SDKs collapsed server errors into opaque strings, making programmatic retry logic and user-facing error messages difficult to implement. The new `TurnFailedError` and error classification APIs address this directly.

5. **Persistent mode instability** — 84% failure rates on gpt-6.3-astra persistent mode (#67815) make the feature unreliable for production use cases that depend on long context windows.

6. **Resource leaks in Computer Use** — ~27 GiB memory leaks after RDP sessions (#48739) and FSEvents watcher freezes (#34376) indicate that macOS-specific performance work is needed.

---

*Generated from GitHub data for [openai/codex](https://github.com/openai/codex) — 2026-12-27*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>Let me analyze this GitHub data and create a structured digest for the Gemini CLI community on 2026-12-27.

Let me go through the data:

**Releases**: None in the last 24h

**Issues**: 50 total, showing top 30 by comment count
Key issues:
1. #22323 - Subagent recovery after MAX_TURNS reported as GOAL success (14 comments, P1)
2. #27368 - Latest chat session lost after using --resume (12 comments, P1)
3. #19873 - Zero-Dependency OS Sandboxing & Post-Execution Intent Routing (9 comments, P2)
4. #28826 - Workspace scan warns when projects.json.lock disappears (8 comments, P1)
5. #22232 - Browser agent resilience (8 comments, P3)
6. #22745 - AST-aware file reads, search, and mapping (7 comments, P2)
7. #21968 - Gemini doesn't use skills and sub-agents enough (7 comments, P2)
8. #28885 - Sandbox treats DEBUG=false and DEBUG=0 as enabled (6 comments)
9. #29232 - Enterprise complaint about Gemini CLI (5 comments, P3)
10. #21983 - Browser subagent fails in wayland (5 comments, P1)
11. #28894 - Mixed function-call model turns not recognized (4 comments, P2)
12. #23571 - Model creates tmp scripts in random spots (4 comments, P2)
13. #22672 - Agent should discourage destructive behavior (4 comments, P2)
14. #21000 - Native file tools for task tracker (4 comments, P3)
15. #29713 - list_directory silently omits files (3 comments)


16. #24246 - 400 error with > 128 tools (3 comments, P2)
17. #22186 - get-shit-done output hook causes crash (3 comments, P1)
18. #20195 - Local Subagent Sprint 1 (3 comments, P3)
19. #19561 - Tactful Extraction logic for token-frugal reads (3 comments, P3)
20. #30582 - /auth signout omits CLI-saved API key (2 comments)
21. #29729 - Separate agentic harness from LLM subscription (2 comments)
22. #29717 - google

I'm tracking several critical issues around tool limits and error handling. The 400 error when exceeding 128 tools appears to be a significant bottleneck for complex workflows. There are also stability concerns with the get-shit-done output hook and browser subagent failures on Wayland that need attention.

On the positive side, the local subagent sprint and token extraction improvements show progress in making the system more efficient. The API key handling during signout and the separation of agentic logic from the LLM subscription suggest ongoing refinements to the architecture. I see there are no discussion entries to categorize, so I can skip that section entirely. The data only contains releases, issues, and pull requests.

For the PR activity, I notice several important fixes merged recently. One handles model selection for gemini-3-pro-preview requests, another reads model metadata from the listing endpoint. Several fixes address workspace scanning issues like suppressing warnings for vanished subdirectories and gracefully handling compression failures. There's also work on routing unavailable models and hardening CI workflows to restrict patch access to collaborators. Additional fixes include null exit code handling in process output and bounds checking for concurrent session file reads.

Security and authentication improvements stand out—enforcing actor authorization before dispatching patches, exempting standard virtual device paths from untrusted context tracking, and clearing API keys on signout. The MCP protocol now preserves structured content in tool responses. A checkpoint naming fix helps users identify which restoration points to use. Security validation for Whisper model downloads using SHA-256 hashes has been implemented, and MCP resource link blocks are now wrapped in untrusted context. Minor fixes address environment variable handling in MCP operations.

Recent work also includes parsing git status and diff outputs separately in evaluation validation, plus preventing misclassification of LLM judge verdicts. The priority breakdown shows two P1 issues active—one about subagent recovery appearing as a successful goal, another about chat sessions being lost during resume operations.

The remaining P1 issues cover workspace scanning warnings and browser subagent failures on Wayland, with two additional P1 problems (crash from output hooks and mixed function-call recognition) appearing in older issues. P2 priorities focus on sandboxing approaches, AST-aware operations, and skills underutilization, while P3 centers on browser resilience and token efficiency through extraction strategies.
</think>


# Gemini CLI Community Digest — 2026-12-27

---

## 1. Today's Highlights

The Gemini CLI community remains active with a surge of pull request merges addressing core stability and security issues. Notably, two P1 bugs—one where subagent recovery after `MAX_TURNS` is misreported as `GOAL` success, and another where the latest chat session permanently disappears after `--resume`—are generating significant discussion (14 and 12 comments respectively). On the PR side, a security-hardening CI fix restricts the `/patch` trigger to collaborators, and a Whisper model download integrity check using SHA-256 verification was merged.

---

## 2. Releases

No new releases were published in the last 24 hours.

---

## 3. Hot Issues

### 1. [Subagent recovery after MAX_TURNS reported as GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323) — P1 · 14 comments
The `codebase_investigator` subagent incorrectly reports `status: "success"` with `Termination Reason: "GOAL"` even when it hits the maximum turn limit before completing analysis. This hides interruptions from users and makes it hard to trust task completion signals. Community members have flagged this as a critical reliability issue.

### 2. [Latest chat session lost from /chat list after --resume](https://github.com/google-gemini/gemini-cli/issues/27368) — P1 · 12 comments
Using `gemini --resume` causes the most recent chat session to permanently disappear from the `/chat` list on subsequent launches. Data appears lost or the session index is corrupted. Users report this is reproducible consistently, making it a serious data integrity concern.

### 3. [Zero-Dependency OS Sandboxing & Post-Execution Intent Routing](https://github.com/google-gemini/gemini-cli/issues/19873) — P2 · 9 comments
A large-scope proposal to leverage Gemini 3's native bash affinity through zero-dependency OS sandboxing and post-execution intent routing. The author argues this would make full use of the model's preferred POSIX tool-chaining capabilities without compromising user security. Community interest is high given its alignment with emerging agentic workflows.

### 4. [Workspace scan warns when projects.json.lock disappears normally](https://github.com/google-gemini/gemini-cli/issues/28826) — P1 · 8 comments
Gemini CLI v0.55.1 emits spurious filesystem warnings when its isolated home directory is also the directory being scanned as the project. A PR (#30772) has already been merged to suppress the `ENOENT` warning for transient subdirectories. **Fixed.**

### 5. [Browser agent resilience: automatic session takeover and lock recovery](https://github.com/google-gemini/gemini-cli/issues/22232) — P3 · 8 comments
The `browser_agent` employs a restrictive "fail-fast" strategy when encountering locked browser profiles. The request is to implement automatic session takeover and lock recovery for better robustness in persistent session mode.

### 6. [Assess the impact of AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745) — P2 · 7 comments
An epic tracking investigations into whether AST-aware tools can more precisely read method bounds, reduce turn counts from misaligned reads, and reduce token noise. This is part of a broader effort to optimize context usage.

### 7. [Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968) — P2 · 7 comments
An anecdotal but widely-discussed observation that Gemini CLI rarely invokes custom skills and sub-agents autonomously, even when tasks are highly relevant. Users must explicitly instruct the model to use them. This is a core UX and capability gap.

### 8. [Sandbox treats DEBUG=false and DEBUG=0 as enabled](https://github.com/google-gemini/gemini-cli/issues/28885) · 6 comments
Gemini CLI uses two different interpretations of the `DEBUG` environment variable—the CLI config checks for `true` or `1`, but the sandbox entrypoint checks for `'true'` or `'1'` as strings. This inconsistency can cause debug mode to activate unexpectedly.

### 9. [browser subagent fails in Wayland](https://github.com/google-gemini/gemini-cli/issues/21983) — P1 · 5 comments
The browser subagent fails entirely on Wayland display servers, terminating prematurely. This limits Gemini CLI's browser automation capabilities to X11-only environments.

### 10. [Mixed function-call model turns not recognized as tool turns](https://github.com/google-gemini/gemini-cli/issues/28894) — P2 · 4 comments
`isFunctionCall()` requires every part in a model turn to contain `functionCall`, missing valid mixed turns that combine a function call with a thought or other part. This can lead to incorrect turn classification and potentially skipped executions.

---

## 4. Key PR Progress

### 1. [#30788 — Preserve explicit gemini-3-pro-preview model request](https://github.com/google-gemini/gemini-cli/pull/30788) *(Closed)*
Fixed an issue where an explicit `--model gemini-3-pro-preview` request was silently rewritten to `gemini-3.1-pro-preview` during the 3.1 rollout. The upgrade now only applies to `auto`/`pro`/`auto-gemini-3` aliases, preserving explicit model selection.

### 2. [#30785 — Read models-metadata facts (describedby) from listing](https://github.com/google-gemini/gemini-cli/pull/30785) *(Closed)*
Reads `models-metadata` (`describedby`) facts from `/models` listing items and integrates them into `tokenLimits` and `ModelConfigService`, improving model metadata accuracy.

### 3. [#30772 — Suppress ENOENT warning for vanished subdirectories](https://github.com/google-gemini/gemini-cli/pull/30772) *(Closed)*
Fixes #28826. Only emits `debugLogger.warn` on `ENOENT` when at `rootPath` or for permission errors, preventing spurious warnings when transient subdirectories like `.gemini/projects.json.lock` disappear.

### 4. [#30768 — Graceful degradation when compression summarizer or verification fails](https://github.com/google-gemini/gemini-cli/pull/30768) *(Closed)*
Wraps the summarizer LLM call in `try/catch`, returning `CompressionStatus.COMPRESSION_FAILED` instead of aborting the user's entire turn on transient errors.

### 5. [#30795 — Skip unavailable models during plan routing](https://github.com/google-gemini/gemini-cli/pull/30795) *(Closed)*
Auto requests can now correctly switch to Flash after plan approval, even when Flash was initially marked unavailable. Plan routing now checks the model it actually selects in both phases.

### 6. [#30789 — Harden release-patch workflow: restrict /patch to collaborators](https://github.com/google-gemini/gemini-cli/pull/30789) *(Closed)*
Critical security fix: restricts the `/patch` trigger to repo collaborators and fixes a template-injection vulnerability in `.github/workflows/release-patch-0-from-comment.yml`.

### 7. [#30765 — Clear stored Gemini API key on /auth signout](https://github.com/google-gemini/gemini-cli/pull/30765) *(Closed)*
Fixes #30582. Ensures `/auth signout` clears both OAuth credentials and CLI-saved Gemini API keys, matching its documented behavior.

### 8. [#30769 — Exempt standard virtual device paths in untrustedContextTracker](https://github.com/google-gemini/gemini-cli/pull/30769) *(Closed)*
Prevents false-positive security confirmation prompts on standard POSIX virtual device paths like `/dev/null`, which were incorrectly flagged as high-risk patterns.

### 9. [#30949 — Verify Whisper model downloads using SHA-256](https://github.com/google-gemini/gemini-cli/pull/30949) *(Open)*
Improves security and integrity of Whisper model downloads by introducing SHA-256 checksum verification, ensuring downloaded models match expected hashes.

### 10. [#30956 — Wrap MCP resource_link blocks in untrusted_context](https://github.com/google-gemini/gemini-cli/pull/30956) *(Open)*
Wraps MCP `resource_link` content blocks in `wrapUntrusted(...)`, matching existing untrusted boundary protections applied to `text` and `resource` blocks.

---

## 5. Feature Request Trends

Analysis of issues and PRs reveals several dominant feature directions:

| Trend | Description | Evidence |
|---|---|---|
| **Agent Reliability & Recovery** | Improve subagent resilience, automatic recovery from failures, and accurate status reporting | #22323, #22232, #21968 |
| **Context Efficiency** | Reduce token bloat through AST-aware reads, surgical code discovery, and improved compression | #22745, #19561, #30768 |
| **Sandboxing & Security** | Zero-dependency OS sandboxing, secure model downloads, CI hardening | #19873, #30789, #30949 |
| **Session & State Management** | Robust chat session persistence, checkpoint naming, --resume integrity | #27368, #30961, #30582 |
| **Browser Automation** | Wayland support, session takeover, lock recovery | #21983, #22232 |
| **Extension & Tooling API** | In-process extension runtime for prompt input painting (Claude Code Mods contract) | #29970 |
| **Subagent Architecture** | Local subagent execution, trajectory visibility, evaluation strategy | #20195, #22601, #22598 |

---

## 6. Developer Pain Points

The following frustrations appear repeatedly across issues and PRs:

- **Spurious Warnings & False Positives**: Developers report unwanted filesystem warnings (#28826), incorrect security prompts (#30769), and debug mode misactivation (#28885).
- **Data Loss on --resume**: The `--resume` flag corrupts or loses the latest chat session, a blocker for iterative workflows (#27368).
- **Subagent Opacity**: Subagents report success prematurely (#22323), don't use available skills autonomously (#21968), and their trajectories are hard to inspect (#22598).
- **Mixed Turn Misclassification**: The `isFunctionCall()` logic misses valid mixed turns, causing potential tool execution skips (#28894).
- **Tmp Script Proliferation**: The model creates temporary scripts in random directories, complicating cleanup (#23571).
- **Model Selection Clashes**: Explicit model requests are silently rewritten, breaking reproducibility (#30788).
- **API Key Persistence**: `/auth signout` didn't clear API keys, causing credential confusion (#30582, #30765).
- **Browser Subagent Portability**: Complete failure on Wayland restricts cross-environment usage (#21983).

---

*End of digest. Data sourced from [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) on 2026-12-27.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>We need to generate a GitHub Copilot CLI community digest for 2026-12-27 based on the provided data. The user asks to generate a structured English digest with sections:

1. Today's Highlights
2. Releases
3. Hot Issues (pick 10 noteworthy issues, explain why they matter and community reaction)
4. Key PR Progress (pick 10 important PRs, but there are none in last 24h)
5. Hot Discussions (up to 10 noteworthy discussions, grouped by category; but no discussion data is provided, so omit)
6. Feature Request Trends
7. Developer Pain Points

We must note that there are no releases in last 24h, no PRs, no discussions. So we must omit those sections as appropriate.

We must pick 10 noteworthy issues from the list of 13. Provide explanation why they matter, community reaction (e.g., number of comments, thumbs up). Provide GitHub links for each.

List of issues:

1. #5782 [OPEN] [area:installation] Copilot CLI 1.0.128 fails to start with Intel Mac binary - 4 comments, 1 thumb up
2. #4363 [OPEN] [area:non-interactive] Support session cost and AI-credit usage in copilot --acp - 2 comments, 4 thumbs up
3. #5427 [CLOSED] [area:terminal-rendering] Concise transcript "N commands" groups render full untruncated command text when collapsed - 2 comments, 4 thumbs up
4. #5856 [OPEN] [area:permissions, area:platform-windows] Startup hangs when trustedFolders contains an unreachable path (Windows) - 2 comments, 0 thumbs up
5. #5735 [CLOSED] [area:sessions, area:models] Resumed sessions get stuck with HTTP 400 after Responses replay strips a required program item ID - 1 comment, 0 thumbs up
6. #5679 [CLOSED] [area:enterprise, area:platform-windows, area:tools] [Windows] PowerShell ConstrainedLanguage mode (WDAC/AppLocker): wrapper forces exitCode=1 on every succeeding command - 1 comment, 2 thumbs up
7. #5862 [OPEN] [triage] Agent não sai do lugar com o desenvolvimento - 0 comments, 0 thumbs up
8. #5861 [OPEN] [triage] The Issues Tab - 0 comments, 0 thumbs up
9. #5859 [OPEN] [triage] `/diff`: open the current file in an external editor and return to the review - 0 comments, 0 thumbs up
10. #5858 [OPEN] [area:mcp] Échec du démarrage des serveurs MCP avec Shared writer storage I/O failed - 0 comments, 0 thumbs up
11. #5855 [OPEN] [area:input-keyboard] Allow disabling or remapping the Ctrl+L (clear screen) shortcut - 0 comments, 0 thumbs up
12. #5854 [OPEN] [area:sessions, area:platform-windows] Copilot app: session on WSL remote host stays on "Thinking" and "Background" after the turn ends - 0 comments, 0 thumbs up
13. #5853 [OPEN] [area:sessions, area:platform-windows, area:tools] AHP session becomes non-resumable after copilot.toolOutputPersistenceFailed (os error 5) - 0 comments, 0 thumbs up

We need to pick 10 issues. Choose those that are open (most relevant), have more engagement, or significant impact. But we must also consider that the user wants a summary of the most noteworthy issues.

Open issues: #5782, #4363, #5856, #5862, #5861, #5859, #5858, #5855, #5854, #5853. That's exactly 10 open issues. #5855 is about Ctrl+L shortcut. #5854 about WSL. #5853 about session non-resumable. #5856 about startup hangs on Windows. #5858 about MCP server startup failure. #5859 about /diff feature. #5861 about Issues Tab missing. #5862 about agent stuck. #5782 about Intel Mac binary failure. #4363 about cost and credit usage.

Thus we have exactly 10 open issues, which is perfect.

Now we need to explain why they matter and community reaction. Provide GitHub links for each.

We must format as a structured digest.

Since there are no releases, we can state "No releases in the last 24 hours."

No PRs: we can state "No pull requests merged or opened in the last 24 hours."

No discussions: we omit.

Then we need "Feature Request Trends" based on the issues: likely many about Windows platform issues, session handling, UI/UX improvements (shortcuts, terminal rendering), enterprise security, cost tracking, etc.

"Developer Pain Points": recurring issues: startup hangs on unreachable trustedFolders, Windows path issues, PowerShell constrained language mode, session stuck, etc.

We should be concise and professional. Use bullet points, headings.

The date is 2026-12-27. Use present tense.

We need to ensure each issue has a link: format: https://github.com/github/copilot-cli/issues/<number>.

We should also maybe include labels.

We need to include the community reaction: number of comments and thumbs up.

We need to follow style guidelines: concise and professional.

We'll generate a digest.

Potential sections:

- Today's Highlights
- Releases (if any)
- Hot Issues (list of 10)
- Key PR Progress (none)
- Hot Discussions (omit)
- Feature Request Trends
- Developer Pain Points

Make sure to include the date.

Make sure to maintain readability.

Will produce in English.

Proceed.
</think>


## GitHub Copilot CLI Community Digest – 2026‑12‑27

### 1. Today’s Highlights
The past 24 h saw **no new releases** and **no pull‑request activity**, but the issue queue remained busy with **10 open tickets** spanning installation failures, platform‑specific crashes, UI/UX requests, and session‑management bugs. The most talked‑about problems are an Intel‑Mac startup crash, Windows Trusted‑Folder hangs, and a missing Ctrl‑L customisation option.

---

### 2. Releases
**No releases** were published in the last 24 hours. The latest stable release remains **1.0.128** (Intel‑Mac binary is currently under investigation – see Hot Issue #5782).

---

### 3. Hot Issues (last 24 h)

| # | Issue | Area | Why it matters | Community reaction |
|---|-------|------|----------------|--------------------|
| 1 | **#5782** – *Copilot CLI 1.0.128 fails to start with Intel Mac binary* | `installation` | Users on older Intel‑MacBooks (e.g., 2019 MBP) cannot launch the CLI at all due to a thread‑local storage error (`unsupported thread‑local, larger than 4 GB`). This is a **blocker for a non‑trivial segment of macOS users**. | 4 comments, 1 👍 |
| 2 | **#4363** – *Support session cost and AI‑credit usage in `copilot --acp`* | `non‑interactive` | The ACP protocol already exposes token counts but omits cost/credit data. Adding this would give teams visibility into usage spend, essential for budgeting in enterprise environments. | 2 comments, 4 👍 |
| 3 | **#5856** – *Startup hangs when `trustedFolders` contains an unreachable path (Windows)* | `permissions`, `platform-windows` | On Windows, if a trusted folder points to an offline NAS, the CLI freezes before any command runs. This breaks CI pipelines and remote workflows that rely on network‑mounted paths. | 2 comments, 0 👍 |
| 4 | **#5855** – *Allow disabling or remapping the Ctrl+L (clear screen) shortcut* | `input-keyboard` | Accidental Ctrl+L wipes the terminal, losing context. Users want a configurable binding to prevent accidental clears, especially in long interactive sessions. | 0 comments, 0 👍 |
| 5 | **#5854** – *WSL remote session stays “Thinking” and “Background” after turn ends* | `sessions`, `platform-windows` | When a Copilot session runs on a remote WSL host, the UI never leaves the “Thinking” state and the background chip persists, confusing users and cluttering the UI. | 0 comments, 0 👍 |
| 6 | **#5853** – *AHP session becomes non‑resumable after `copilot.toolOutputPersistenceFailed` (os error 5)* | `sessions`, `platform-windows`, `tools` | Tool‑output write failures cause sessions to become unresumable, losing conversation history. This is especially painful for long‑running tasks where continuity is critical. | 0 comments, 0 👍 |
| 7 | **#5859** – *`/diff` should open the current file in an external editor and return* | `triage` | The `/diff` command is great for reviewing changes, but developers often need to edit a file in their preferred editor without leaving Copilot. Adding an “open‑external” flow would streamline the review‑edit loop. | 0 comments, 0 👍 |
| 8 | **#5861** – *Issues Tab missing assigned issues* | `triage` | The CLI’s “Issues” tab does not surface issues assigned to the current user, forcing manual GitHub navigation. This undermines the “single‑pane‑of‑glass” promise of the CLI. | 0 comments, 0 👍 |
| 9 | **#5862** – *Agent gets stuck when building an Automate flow* (Portuguese) | `triage` | Users report the Copilot agent halts mid‑flow creation in Automate, never returning a result. The issue includes a complaint about credit loss, indicating a potential billing/UX gap. | 0 comments, 0 👍 |
| 10 | **#5858** – *MCP server startup fails with “Shared writer storage I/O failed”* | `area:mcp` | Model‑Context‑Protocol servers fail to start when the underlying storage encounters I/O errors, preventing integration with custom tools. | 0 comments, 0 👍 |

**Full links** (replace `<num>` with issue number):  
`https://github.com/github/copilot-cli/issues/<num>`

---

### 4. Key PR Progress
No pull requests were opened, updated, or merged in the last 24 hours.

---

### 5. Hot Discussions
*No discussion data was provided for this period – the section is omitted.*

---

### 6. Feature Request Trends
From today’s issue set, the dominant themes are:

| Theme | Evidence |
|-------|----------|
| **Platform‑specific stability on Windows** (trusted‑folder hangs, WSL session stalls, PowerShell ConstrainedLanguage compatibility) | Issues #5856, #5854, #5679, #5853 |
| **Cost & credit visibility** – users want real‑time AI‑credit consumption in ACP sessions | Issue #4363 |
| **UI/UX customisation** – shortcut rebinding (Ctrl+L), transcript rendering, external editor integration | Issues #5855, #5427, #5859 |
| **Session reliability** – resumability, error recovery for tool‑output persistence, handling of replay mismatches | Issues #5735, #5853, #5854 |
| **Enterprise & security constraints** – WDAC/AppLocker compatibility, constrained language mode, permission handling | Issue #5679, #5856 |

---

### 7. Developer Pain Points
1. **Startup crashes on legacy Intel Macs** – a binary incompatibility blocks a non‑trivial user base.  
2. **Unreachable trusted folders freeze the CLI on Windows** – CI pipelines and network‑mounted drives become unusable.  
3. **PowerShell ConstrainedLanguage blocks execution** – enterprise security policies cause silent exits or error code 1.  
4. **Session state loss** – tool‑output write failures make sessions non‑resumable, losing context.  
5. **Missing shortcut customisation** – accidental Ctrl+L wipes the terminal, with no way to disable or remap it.  
6. **Incomplete cost/credit reporting** – teams cannot track AI spend in interactive sessions, limiting budgeting.  
7. **MCP server startup reliability** – I/O errors on shared storage prevent custom tool integrations.  

These pain points indicate a strong demand for **cross‑platform robustness**, **greater observability (cost, errors)**, and **configurable UI/UX controls**. The community is actively filing issues, and the Copilot CLI team will need to prioritize fixes for the Intel‑Mac and Windows‑trusted‑folder bugs in upcoming releases.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>Let me analyze the GitHub data and create a structured digest for OpenCode community on 2026-12-27.

Let me organize the data:

**Releases:**
- cli-rs-v0.1.0-preview.10: opencode-native 0.1.0-preview.10 - New Rust-based terminal client

**Issues (top by comments):**
1. #59387 - Free tier issues (531 comments) - massive user frustration
2. #76221 - "Upstream response was not valid JSON" bug (16 comments) - CLOSED
3. #9922 - Can't paste API key on Windows/Ubuntu (15 comments) - CLOSED


4. #66110 - Session using wrong default model (13 comments)
5. #53682 - `opencode models --refresh` removed (10 comments)
6. #52297 - Inter session communication feature (9 comments)
7. #56218 - `-m` flag no longer works (9 comments)
8. #76457 - Perplexity Fast Search feature (6 comments) - CLOSED
9. #60312 - Local plugin stuck on stale load (5 comments)
10. #66522 - Media part causes session failure (5 comments)

Looking at the pull requests, I see several recent contributions addressing UI padding issues, Windows compatibility, and custom document handling.

The most impactful changes include a new `llmman` provider for local model management, fixes for DeepSeek prompt caching, and improvements to the Galician localization. There's also work on code mode batch processing, secret field handling, and ecosystem documentation.

I'm noticing that certain issues dominate the discussion—free tier complaints are by far the most active, followed by Windows API key pasting problems and JSON parsing bugs—while some of the closed PRs and issues suggest recent resolution of these pain points. I'm noticing a few more critical issues—plugin reload failures, media handling problems, and session interruptions on macOS—alongside some important fixes being merged, like the local tool input resolution and automation migration improvements. I'm organizing this into a structured summary with the most impactful issues, breaking them into categories like free tier concerns, platform-specific bugs, core functionality problems, CLI enhancements, and new feature requests.
</think>


# OpenCode Community Digest — 2026-12-27

---

## 1. Today's Highlights

The OpenCode project sees a notable wave of cross-platform bug fixes today, including several Rust-based CLI improvements targeting Windows session listing, stats number formatting, and Anthropic stream handling. A major new feature PR — **llmman**, a built-in local model search and pull provider — enters review, promising to simplify local LLM management directly within the TUI and Desktop settings UI. Meanwhile, the community's largest ongoing pain point remains the **free tier**, with Issue #59387 accumulating over 530 comments from users unable to access the service.

---

## 2. Releases

### opencode-native v0.1.0-preview.10
A new Rust-based terminal client for OpenCode, `opencode-native`, ships its tenth preview release. It replicates the familiar TUI experience using the same backend server bundled in the download. CI validates the full test suite on Linux and Windows; macOS coverage is noted as in-progress.
🔗 https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.10

---

## 3. Hot Issues

### 1. 🔴 Free tier service degradation — #59387
**531 comments · Open · 👍 38**

The single most-active issue on the entire repository. Users report `Free usage exceeded` errors, messages that never reset, and complete lockout from OpenCode Desktop. This is effectively the official umbrella ticket — the community is using it as a lightning rod for all free-tier failures. The volume signals a systemic availability or quota-management problem affecting a large portion of the user base.
🔗 https://github.com/anomalyco/opencode/issues/59387

### 2. "Upstream response was not valid JSON" crashes session — #76221
**16 comments · Closed · 👍 0**

During provider requests, OpenCode receives non-JSON upstream responses, raising a provider error with no HTTP status or body logged — making root-cause analysis impossible from logs alone. Closed, but the logging gap remains a concern.
🔗 https://github.com/anomalyco/opencode/issues/76221

### 3. API key paste broken on Windows & Ubuntu after /connect — #9922
**15 comments · Closed · 👍 4**

Ctrl+V, Ctrl+Shift+V, and right-click paste all fail in the API key field after running `/connect` on Windows and Ubuntu. No onboarding hints guide users. A longstanding UX friction point that has now been addressed.
🔗 https://github.com/anomalyco/opencode/issues/9922

### 4. New session uses wrong default model (opencode/big-pickle) — #66110
**13 comments · Open · 👍 5 · Reproduced**

On v2.4.1, a new session occasionally ignores the configured `model` and falls back to `opencode/big-pickle`, even though the title correctly reflects the configured `small_model`. This suggests a race condition between the model selection logic and the title-generation request.
🔗 https://github.com/anomalyco/opencode/issues/66110

### 5. `opencode models --refresh` flag removed in v2 — #53682
**10 comments · Open · 👍 11 · Reproduced**

The `--refresh` flag (and `--verbose`) documented for `opencode models` no longer works in v2 — the CLI only accepts `--standalone` and `--server`. Eleven upvotes make this one of the higher-significance CLI regressions.
🔗 https://github.com/anomalyco/opencode/issues/53682

### 6. `-m` / `--model` flag rejected on root command in v2 — #56218
**9 comments · Open · 👍 8**

In v1, `opencode -m provider/model` launched the TUI with a specific model. In v2 this is rejected as an unrecognized flag; the flag now only exists on subcommands, breaking existing workflows and muscle memory.
🔗 https://github.com/anomalyco/opencode/issues/56218

### 7. Inter-session communication feature request — #52297
**9 comments · Open · 👍 7**

Proposes chat and agent aliasing across sessions — one session calling or delegating to another. Reflects growing demand for multi-agent orchestration within the OpenCode environment.
🔗 https://github.com/anomalyco/opencode/issues/52297

### 8. Local plugin stuck on stale failed load after rebuild — #60312
**5 comments · Open · 👍 0 · Reproduced**

A TypeScript plugin rebuilt with `tsc` gets permanently stuck in a "failed to load" state with a `SyntaxError` referencing code that no longer exists on disk. Concurrent reloads across plugin locations appear to be the trigger.
🔗 https://github.com/anomalyco/opencode/issues/60312

### 9. Interrupted session retries in-flight LLM request indefinitely — #76138
**2 comments · Open · 👍 0 · Reproduced (simulated)**

When a session using a local OpenAI-compatible provider is interrupted mid-request, the session correctly marks as `"outcome":"interrupted"` in the database, but an orphaned retry loop continues indefinitely — a resource leak and UX hazard.
🔗 https://github.com/anomalyco/opencode/issues/76138

### 10. Nix desktop release builds fail due to stale cargoGit hashes — #72368
**3 comments · Open · 👍 0 · Reproduced**

Release tags ship `Cargo.lock` with git revisions not present in `nix/hashes.json`, causing Nix desktop builds to fall back to `lib.fakeHash` and fail with a fixed-output hash mismatch. This is a recurrence of a previously closed (as `not_planned`) issue, affecting Linux and Nix users.
🔗 https://github.com/anomalyco/opencode/issues/72368

---

## 4. Key PR Progress

| PR | Author | Type | Summary |
|---|---|---|---|
| **#75350** | ericcurtin | ✨ Feature | Adds **llmman** as a built-in local provider with model search and pull via `/pull-model` (TUI) and Settings → Models (Desktop). Closes #75310 and #75307. |
| **#76504** | qupe | 🐛 Fix | Makes composer prompt horizontal padding symmetric in the Rust desktop compositor. Closes #74290. |
| **#76503** | qupe | 🐛 Fix | Includes layout state in `DiffDocument.Version()` for custom diffs (`Diff.FromPatch` / `Diff.FromFiles`). Closes #76242. |
| **#76502** | daniel-amekpoagbe | ✨ Feature | Introduces write-only secret form fields for sensitive input. Prototype awaiting design feedback. |
| **#76500** | rekram1-node | ✨ Feature | Tightens Code Mode batching guidance so models combine known independent calls (including tool-result reads) more eagerly. |
| **#76497** | BeruCrypt02 | 🐛 Fix | Resolves local tool input references so a named string field no longer forces a freeform tool to expect an object. Closes #65640. |
| **#72715** | opencodejr[bot] | 🐛 Fix | Ensures a session's automations migrate with it when the session is moved to another project. Closes #72708. |
| **#76342** | dearlyzin | 🐛 Fix | Keeps DeepSeek system updates on the user-role wrapper to preserve its prompt cache (DeepSeek re-keys cache on standalone `role: "system"` messages). Closes #76312. |
| **#73378** | jimmyallinai | 🐛 Fix | Spawns the Windows session list pager from System32 to fix `too many arguments` errors in a TTY with `cmd.exe` as the shell. Closes #70357. |
| **#76493** / **#76484** | opencodejr[bot] / Rishav5505 | 🐛 Fix | Fixes `opencode stats` printing `1000k` instead of `1m` and `1000m` instead of `1b` for values near unit boundaries by picking/rounding the unit correctly. Closes #76483. |

**Also notable:**
- **#76494** enables HTTP/2 negotiation (via TLS ALPN, with automatic HTTP/1.1 fallback) on `opencode-ai`'s default `ReqwestTransport`.
- **#76491 / #76489** revert #75889 to restore HTTP/1.1 keep-alive for Anthropic Messages streams.
- **#76490** fixes GMT/UTC automation time parsing so times like `Mon, 01 Feb 2027 14:30:00 GMT` are scheduled correctly in non-UTC timezones.
- **#76487** ensures Code Mode tool signatures display properties alongside `anyOf`/`oneOf` groups that only list `required` fields.
- **#66581** adds complete Galician (`gl`) localization for v2.

---

## 5. Feature Request Trends

Aggregating signals from open issues and PRs, the community's most-requested capabilities cluster into four directions:

1. **Local & BYOK model infrastructure.** The llmman provider (#75350), NVIDIA BYOK image model fixes (#76486), and the `--pull-model` workflow signal strong demand for first-class local and self-hosted model support.

2. **CLI parity and ergonomics.** Restoring the `-m` / `--model` root flag (#56218), re-adding `--refresh` (#53682), and fixing stats output (#76483) all reflect frustration that v2 CLI deviates from v1 behavior without clear migration guidance.

3. **Multi-agent and inter-session orchestration.** The inter-session communication request (#52297) and subagent permission scoping (#63510) point toward growing appetite for OpenCode as a multi-agent coordination layer.

4. **Free-tier reliability and transparency.** The overwhelming volume on #59387 and the free-access indicator request (#76405) show users need both reliability improvements and visible quota/reset feedback in the UI.

---

## 6. Developer Pain Points

The most recurring frustrations in the past 24–48 hours center on:

- **Free tier unavailability** — the dominant theme; users are locked out with no clear reset ETA.
- **Broken Anthropic stream handling** — a regression (#76488) that dropped HTTP keep-alive was caught and reverted across both the TypeScript and Rust stacks within one day.
- **Windows-specific UX gaps** — paste failure in the API key dialog, pager spawning from wrong paths, and WSL port conflicts (port 49374 inside Windows reserved range) collectively signal under-tested Windows scenarios.
- **Plugin reload staleness** — TypeScript plugin hot-reload leaves sessions in a broken "failed to load" state, blocking developer iteration.
- **Nix build fragility** — stale Cargo.lock git hashes in release tags break reproducible builds, a repeat of a previously dismissed issue.
- **Model selection race conditions** — new sessions sometimes silently pick the wrong model, a subtle but impactful reliability issue for users with specific provider configurations.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>Let me analyze this GitHub data for the Pi project and create a structured digest for 2026-12-27.

Key observations:
1. No releases in the last 24h
2. 50 issues total, showing top 30
3. 3 PRs in last 24h
4. 1 discussion in last 24h

Let me organize this into the requested sections.
</think>


# Pi Community Digest — 2026-12-27

## Today's Highlights

The Pi community closes out the year with significant platform improvements across the CLI, Pi Roam, and authentication layers. Three PRs landed addressing session preservation for hibernating hosts, extension event handling, and browser history traversal—demonstrating continued investment in robustness. Meanwhile, the community surfaces critical Windows compatibility concerns and a new OAuth token leakage vulnerability that warrants immediate attention.

---

## Releases

No new releases in the last 24 hours.

---

## Hot Issues

### 1. [Windows Support Coordination Gap](https://github.com/earendil-works/pi/issues/7547) — Issue #7547
A long-running meta-issue (106 comments) flags that Windows users face fragmented, poorly documented setup paths. The author argues the project should clarify supported methods versus community-contributed workarounds to focus development energy effectively. **Community reaction**: High engagement from Windows developers; calls for official guidance.

### 2. [Video/Audio in Prompt RPC](https://github.com/earendil-works/pi/issues/3200) — Issue #3200
Requests extending the `prompt` RPC command to support video and audio alongside images, enabling multimodal model use (Gemma 4, GPT-4o). Currently only image input is supported. **Community reaction**: 13 👍; strong interest in multimodal workflows.

### 3. [ChatGPT OAuth 403 Error](https://github.com/earendil-works/pi/issues/10605) — Issue #10605
Users with ChatGPT Plus subscriptions encounter `subscription_sharing_user_not_eligible` errors when Pi attempts OAuth. Affects users who expect their personal subscriptions to work. **Community reaction**: 15 comments; users seeking workarounds.

### 4. [OpenRouter Session ID Missing on Compaction](https://github.com/earendil-works/pi/issues/10022) — Issue #10022
Compaction and branch-summary requests to OpenRouter omit `x-session-id`, causing session logs to show `session_id: null` and disabling sticky routing. **Community reaction**: 5 comments; impacts analytics and routing reliability.

### 5. [Pi Roam mcp.json: Headers & OAuth Support](https://github.com/earendil-works/pi/issues/13485) — Issue #13485
Requests declarative server configuration in Pi Roam's `mcp.json` with support for custom headers (including `!command` tokens) and fixed OAuth clients—aligning Roam's config with the CLI's capabilities. **Community reaction**: 7 comments; enables more flexible deployments.

### 6. [OpenAI Codex Sign-In: Wrong Model Listings](https://github.com/earendil-works/pi/issues/12466) — Issue #12466
ChatGPT OAuth uses a different model catalog than API keys, causing 36 of 47 listed models to fail on first request. **Community reaction**: 4 comments; user confusion around available models.

### 7. [JWT Decode Uses Raw `atob()`](https://github.com/earendil-works/pi/issues/12912) — Issue #12912
Two JWT helpers decode Base64URL UTF-8 payloads with `atob()` instead of proper UTF-8 decoding, potentially mishandling non-ASCII characters. **Status**: Closed.

### 8. [iOS PWA: Sign-In State Lost](https://github.com/earendil-works/pi/issues/13677) — Issue #13677
Pi Roam as an installed Home Screen web app (PWA) on iOS loses sign-in state, showing a signed-out screen without interactive controls. **Status**: Closed.

### 9. [Plugin Tab Menu Contributions](https://github.com/earendil-works/pi/issues/13728) — Issue #13728
Requests ability for Pi Roam plugins to add actions to pane tab menus (right-click and ⋯ menus), enabling richer document management. **Status**: Closed.

### 10. [Private Spaces & Messaging](https://github.com/earendil-works/pi/issues/13725) — Issue #13725
Proposes multi-user support: shared deployment with independent personal Pi instances, per-user conversation privacy by default, and messaging features. **Status**: Closed.

---

## Key PR Progress

### 1. [feat: preserve_session RPC Command](https://github.com/earendil-works/pi/pull/13737) — PR #13737
Adds `preserve_session` RPC command allowing hosts to hibernate idle conversations without extensions losing state. Enables clean hibernate/resume cycles for desktop/server integrations. **Status**: Closed.

### 2. [fix: emitUserBash Handler Continuation](https://github.com/earendil-works/pi/pull/13703) — PR #13703
Fixes extension handlers so that when a `{ operations }` result overrides execution, later `user_bash` handlers can still inspect the command and optionally provide a `{ result }` block. Previously, the first handler returned early. **Status**: Closed.

### 3. [fix: Browser History Traversal](https://github.com/earendil-works/pi/pull/13390) — PR #13390
Resolves a bug where an unanswered browser history traversal on mobile held every subsequent sheet and link, freezing the top bar (menu, account, tabs). **Status**: Closed.

---

## Hot Discussions

### Q&A
- **[Pi Roam Plugin API: Isolated One-Shot Agent](https://github.com/earendil-works/pi/discussions/13718)** — A developer evaluates running untrusted external chat messages through a fresh, tool-free one-shot agent rather than the main agent. Seeks guidance on supported APIs.

---

## Feature Request Trends

Analysis of recent issues reveals several convergent themes:

| Theme | Evidence |
|-------|----------|
| **Multimodal Input Expansion** | Video/audio support in prompts (#3200); handwriting pad for iPad (#13724) |
| **Enterprise/Multi-User** | Independent personal spaces (#13725); headers & OAuth in mcp.json (#13485) |
| **Plugin Extensibility** | Tab menu actions (#13728); McpSignInSource contributions (#13719) |
| **Platform Quality** | Windows documentation coordination (#7547); iPad keyboard handling (#13711); iOS PWA fixes (#13677) |
| **Provider Catalog Accuracy** | Model listing mismatches (#12466, #13706); Anthropic model discovery (#13733) |

---

## Developer Pain Points

1. **Windows Experience is Fragmented**: No clear documentation on supported Windows execution paths creates confusion and support burden.

2. **OAuth & Subscription Edge Cases**: ChatGPT Plus users encounter 403 errors due to subscription sharing restrictions and catalog mismatches.

3. **Session Tracking Gaps**: OpenRouter compaction requests lose session context, breaking analytics and routing.

4. **JWT/Auth Encoding Bugs**: Raw `atob()` usage risks mishandling UTF-8 payloads in authentication flows.

5. **iOS/iPadOS Platform Gaps**: PWA sign-in state loss, board stroke scrolling conflicts, and keyboard shortcut inconsistencies reduce mobile viability.

6. **Extension Event Chaining**: Prior PRs required fixes to ensure extension handlers chain correctly rather than short-circuiting.

---

*Generated 2026-12-27 · Source: [earendil-works/pi](https://github.com/earendil-works/pi)*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>Let me analyze the GitHub data provided and create a structured digest for Qwen Code community on 2026-12-27.

Key observations from the data:

**Releases (last 24h):**
1. v0.32.0 - Major release with breaking changes
2. v0.32.0-nightly.20261226.5f94f7f4 - Nightly build
3. sdk-typescript-v0.1.62 - SDK release bundling CLI v0.32.0
4. desktop-v0.32.0 - Desktop app v0.32.0

**Key Breaking Change:**
- Serve no longer copies Skills per turn and runs them from installed paths, preserving relative imports and normal discovery, permissions, and hooks (#22323)

**Latest Issues (top by comment count):**
1. #20732 - Main CI failed (315 comments) - OPEN
2. #20783 - E2E Tests failed (309 comments) - CLOSED
3. #17734 - Managed Agent loop verification failed (103 comments) - CLOSED
4. #21246 - Managed Agent gate failed (90 comments) - CLOSED
5. #21381 - Managed Agent gate failed (33 comments) - CLOSED
6. #21296 - HostedAutomationFaultGatesIT failed (23 comments) - CLOSED
7. #22449 - HostedAutomationSpringCrashIT failed (21 comments) - CLOSED
8. #15750 - Feature request about fault-gate cells (19 comments) - OPEN
9. #14674 - Hosted Session journal lease recovery follow-ups (16 comments) - CLOSED
10. #14410 - Subagents parallel batch launches silently produce no result (10 comments) - OPEN
11. #21805 - Feature request for chunked compaction (7 comments) - OPEN


12. #21506 - CI Release workspace test slowdowns (7 comments) - OPEN
13. #14392 - Tiered Java CI gates (6 comments) - CLOSED
14. #22357 - Recovery-blocked Turn can stay active indefinitely (5 comments) - CLOSED
15. #22491 - Performance feature for sub-second cold-start TTFT (5 comments) - OPEN
16. #15748 - Subagent background task notification issues (5 comments) - OPEN
17. #14184 - Web Shell Add Workspace dialog unusable on phones (5 comments) - OPEN

I notice the project is addressing multiple performance, testing, and user interface challenges. The issues span critical CI failures, feature enhancements, and interface usability problems. The team seems focused on resolving complex integration and testing scenarios while also improving user experience.

The recent pull requests demonstrate a strong emphasis on workflow automation and web shell improvements. Key initiatives include enhancing task management, workspace interactions, and diagnostic capabilities. The development team is actively expanding functionality across managed agents, web interfaces, and background task processing.

The latest PRs target sophisticated system enhancements like session data extensions, model pool configurations, and worker root management. These changes suggest a strategic approach to building more robust, flexible, and user-friendly development tools.
</think>


# Qwen Code Community Digest

## December 27, 2026

---

## Today's Highlights

The Qwen Code project released **v0.32.0** with a significant breaking change to the Serve component—Skills now run from installed paths instead of being copied per turn, preserving relative imports and discovery mechanisms. The community continues to grapple with CI reliability issues, with the Main CI failure tracking issue #20732 accumulating 315 comments as developers seek resolution. Multiple new features landed across the Web Shell, Managed Agent, and daemon components, including Personal Worker directory browsing integration and improved Goals management.

---

## Releases

### [v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0) — Major Release
**Breaking Change:** Serve no longer copies Skills per turn and runs them from installed paths, preserving relative imports and normal discovery, permissions, and hooks. ([#22323](https://github.com/QwenLM/qwen-code/issues/22323))

### [v0.32.0-nightly.20261226.5f94f7f4](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0-nightly.20261226.5f94f7f4) — Nightly Build

### [sdk-typescript-v0.1.62](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.62) — TypeScript SDK
Bundled CLI version: 0.32.0

### [desktop-v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.32.0) — Qwen Code Desktop
Includes CI gating improvements for credential-free integration tests and performance bounds on session archiving.

---

## Hot Issues

### 1. [Main CI Failure: Qwen Code CI — no test identified](https://github.com/QwenLM/qwen-code/issues/20732) — 315 comments
**Status:** OPEN | Priority: Unknown | **Why it matters:** This is the most active issue in the repository, indicating persistent CI instability affecting all development. The bot-generated issue shows provisional status pending newer push run verification.

### 2. [E2E Tests Failure — no test identified](https://github.com/QwenLM/qwen-code/issues/20783) — 309 comments
**Status:** CLOSED | **Why it matters:** End-to-end test failures impact release confidence. The high comment count suggests significant debugging effort was required.

### 3. [Managed Agent Loop Verification Failure](https://github.com/QwenLM/qwen-code/issues/17734) — 103 comments
**Status:** CLOSED | **Why it matters:** This regression in the Managed Agent's core loop verification could affect autonomous task execution reliability.

### 4. [Managed Agent Gate — concurrent409Retries Test Failure](https://github.com/QwenLM/qwen-code/issues/21246) — 90 comments
**Status:** CLOSED | **Why it matters:** A concurrency bug in `ManagedExtensionTransportTest` could cause race conditions in distributed scenarios.

### 5. [Subagent Parallel Batch Launches Silently Produce No Result](https://github.com/QwenLM/qwen-code/issues/14410) — 10 comments
**Status:** OPEN | Priority: P2 | **Why it matters:** A critical silent failure mode where parallel subagent launches produce no results, errors, or notifications. The `list_agents` command shows an empty roster afterward. Only single-agent launches work correctly.

### 6. [Chunked Compaction When History Exceeds Model Window](https://github.com/QwenLM/qwen-code/issues/21805) — 7 comments
**Status:** OPEN | Priority: P2 | **Why it matters:** Feature request for staged history compaction when the cold summary request exceeds the model's context window, preventing truncation issues.

### 7. [CI Release Workspace Test Slowdowns After Sharding](https://github.com/QwenLM/qwen-code/issues/21506) — 7 comments
**Status:** OPEN | Priority: P2 | **Why it matters:** After expanding Release Workspace Tests from 3 to 9 jobs, performance degraded significantly—the CLI 4/4 test step more than doubled in recent runs.

### 8. [Recovery-Blocked Turn Stays Active Indefinitely](https://github.com/QwenLM/qwen-code/issues/22357) — 5 comments
**Status:** CLOSED | **Why it matters:** A session can become permanently wedged when the model finishes streaming but no terminal Turn event arrives, with recovery attempts looping on the same journal cursor.

### 9. [ACP Child Never Receives Initialize Request on macOS](https://github.com/QwenLM/qwen-code/issues/22610) — 4 comments
**Status:** CLOSED | Priority: P1 | **Why it matters:** Desktop users on macOS ARM64 experience session load failures (504 timeout) when opening pinned sessions in non-primary workspaces, though CLI serve works correctly.

### 10. [Subagent Background Task Notification Only Appears on Top-Level Agent](https://github.com/QwenLM/qwen-code/issues/15748) — 5 comments
**Status:** OPEN | Priority: P2 | **Why it matters:** Background task completions notify only the top-level agent, causing unnecessary conversation wake-ups, confusion, or OOM crashes.

---

## Key PR Progress

### 1. [feat(web-shell): focus exact pending action from Managed inbox](https://github.com/QwenLM/qwen-code/pull/22673)
Opens Managed Gateway inbox items with exact request selection by session and action ID, refreshing even if the owner is already open.

### 2. [feat(managed-agent): Personal Worker directory browser](https://github.com/QwenLM/qwen-code/pull/22632)
Integrates Personal Worker devices into the workspace-creation dialog, allowing users to browse directories on paired devices and select from local or remote workers.

### 3. [feat(qwen,acp-protocol): Class-E session data extension methods](https://github.com/QwenLM/qwen-code/pull/22608)
Implements paginated transcripts, turn indexes, rewind snapshots, per-session statistics, and full session update replays from the new kernel.

### 4. [feat(inbox): ordered model pools and observe-mode maintenance](https://github.com/QwenLM/qwen-code/pull/22643)
Adds support for ordered model pools with deterministic fallback, observe-mode maintenance advice, and a Web Shell editor for configuration.

### 5. [feat(web-shell): improve Goals management and session controls](https://github.com/QwenLM/qwen-code/pull/22676)
Introduces status groups, search, workspace filtering, attention-first and budget-usage sorting, clearer goal cards, and actionable stop guidance.

### 6. [feat(worker,web-shell): worker roots/service CLI commands](https://github.com/QwenLM/qwen-code/pull/22634)
Adds `qwen worker roots list`, `add`, and `remove` commands, plus loopback SSH tunnel pairing guidance.

### 7. [feat(serve,sdk,web-shell): bounded daemon log viewer in Diagnostics](https://github.com/QwenLM/qwen-code/pull/21206)
New read-only, bounded daemon log tail viewer in the Web Shell Daemon Status Diagnostics view, backed by a dedicated endpoint.

### 8. [feat(managed-agent): trusted-local startup validation](https://github.com/QwenLM/qwen-code/pull/22672)
Adds opt-in `QWEN_MANAGED_AGENT_SECURITY_PROFILE=trusted-local` checks, permitting only literal loopback and excluding Channels and Worker Gateway.

### 9. [fix(daemon): persist per-session reasoning effort across restores](https://github.com/QwenLM/qwen-code/pull/22598)
Workspace daemon sessions now record explicit reasoning tier, with cold load/resume checking the selection against the restored model.

### 10. [feat(tasks): background shell waits and preserve outcomes across shutdown](https://github.com/QwenLM/qwen-code/pull/22147)
Distinguishes command exit, signal, and daemon shutdown scenarios, now showing "Signal 15" in task details.

---

## Feature Request Trends

Analysis of open issues and PRs reveals these dominant feature directions:

| Theme | Frequency | Examples |
|-------|-----------|----------|
| **Multi-Agent Orchestration** | High | Parallel subagent batch launches (#14410), background task notifications (#15748), tool publication capacity management (#14518) |
| **Performance Optimization** | High | Sub-second cold-start TTFT (#22491), CI test parallelization (#21506), chunked compaction (#21805) |
| **Web Shell UX** | High | Goals management (#22676), phone viewport issues (#14184), language switching before sign-in (#22674) |
| **Session Resilience** | Medium | Recovery-blocked turns (#22357), session store outage handling (#13413), journal lease recovery (#14674) |
| **Personal Workers** | Medium | Directory browsing (#22632), worker roots management (#22634), unified local/remote workspaces (#22633) |
| **Token Management** | Medium | Auto-compaction max_tokens bug (#21829), chunked compaction (#21805) |
| **CI/CD Improvements** | Medium | Tiered Java gates (#14392), test sharding optimization (#21506), credential-free releases (#18909) |

---

## Developer Pain Points

### 1. CI Reliability Crisis
The repository shows 6+ active CI failure tracking issues with hundreds of combined comments. Developers report:
- Tests failing with "no test identified" (hard to diagnose)
- Flaky E2E tests blocking merges
- Release workspace tests doubling in duration after sharding

### 2. Silent Failure Modes
Multiple critical bugs involve **silent failures**—operations that appear to succeed but produce no results:
- Parallel subagent batch launches (#14410)
- Deny rules added to settings.json are silently ignored (#22665)
- Cross-session messages resubmitted 1444 times with no backoff (#14409)

### 3. Session Wedge Conditions
Sessions becoming permanently stuck despite successful event push requests (#22357) or transient store outages (#13413) creates poor developer experience.

### 4. Token/Context Management Edge Cases
- Auto-compaction can result in `max_tokens=1` requests (#21829)
- Chunked compaction needed when history exceeds model window (#21805)

### 5. Desktop-Specific Issues
macOS ARM64 users experience session load timeouts in non-primary workspaces (#22610), while phone viewport users cannot use the Add Workspace dialog (#14184).

---

*Digest generated from github.com/QwenLM/qwen-code activity on 2026-12-27*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*